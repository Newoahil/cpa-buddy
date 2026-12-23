---
type: operations
title: 告警、汇总与免打扰
description: 解释 evaluate 产生的告警类型、actionable 推送策略、待处理项、免打扰、汇总发送条件、限流冷却巡检、bootstrap 与 legacy 回退。
tags: [alerting, notifications, policy, quiet-hours, summary, cooldown]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-23T09:32:07.096Z
sources:
  - id: openwiki-source-a009d602e55f848ea26930dd
    resource: repo://internal/app/app.go
  - id: openwiki-source-a8910515ddd14810ad43f5c1
    resource: repo://internal/config/config.go
  - id: openwiki-source-710f4fa36a26074922d8643b
    resource: repo://internal/cooldown/cooldown.go
  - id: openwiki-source-d1b2d7c8e522ae156faecaae
    resource: repo://internal/notify/feishu/feishu.go
  - id: openwiki-source-3c884316f549f7beeb806f12
    resource: repo://internal/notify/policy/analyze.go
  - id: openwiki-source-a05802a8fc4b6929eef4d8bf
    resource: repo://internal/notify/policy/policy.go
  - id: openwiki-source-dbbebbdc88070e2ca1344c6c
    resource: repo://internal/notify/policy/tight.go
  - id: openwiki-source-712ffc21a7a28e5e83408e13
    resource: repo://internal/notify/render/card.go
  - id: openwiki-source-7a97d508819dcc00eb757e08
    resource: repo://internal/notify/render/render.go
generated: { by: "claude-code", at: "2026-12-23T09:32:07.096Z" }
---

# 告警、汇总与免打扰

cpa-buddy 的告警分成两层：`internal/evaluate` 负责"发生了什么"，`internal/notify/policy` 负责"是否值得现在打扰人"。取舍与已知偏差见 [ADR-0005](../../docs/adr/0005-actionable-alert-policy.md) 和 `docs/alert-noise-plan.md`。

> `docs/alert-noise-plan.md` 正文状态仍写"待实现"，但功能已由 PR #3 合入。以当前代码和该文档第 8.1 节的"已接受偏差"为准。

## evaluate 产生的告警

evaluate 是纯函数，按凭证的额度、凭证健康、数据新鲜度三个维度判定，可能产生：

| 告警 kind | 触发 | actionable 模式下去处 |
| --- | --- | --- |
| `quota_threshold` | 任一窗口越过 notice/warn 线 | 丢弃（只更新状态/汇总） |
| `quota_exhausted` | 任一窗口达到 urgent/100% | 丢弃（单账号用尽不再即时推送） |
| `credential_invalid` | 401/认证拒绝、token 刷新失败、Ollama cookie 失效 | **即时推送** + 待处理项 |
| `suspect_anomaly` | 连续超时/异常达到阈值 | 丢弃（持续则升级为 monitor_down） |
| `stale_data` | 连续失败达到 stale 阈值 | 丢弃（持续则升级为 monitor_down） |
| `recovered` | 额度/凭证/数据恢复 | 丢弃 |
| `quota_reset` | 检测到额度重置 | 丢弃 |
| `bootstrap_summary` | 首次评估，确认部署成功 | **即时推送**（免打扰例外） |
| `rate_limited` / `rate_limit_cleared` | 冷却巡检的长冷却开始/结束 | 丢弃（legacy 才推送） |

`credential_invalid` 的即时告警由 policy 从 evaluate 告警中挑选或补建；其余即时告警（`channel_unavailable`、`monitor_down`）由 policy 根据报告计算。

## actionable 模式的即时推送

`ALERT_MODE=actionable`（默认）只即时推送需要人动手的事：

1. **`credential_invalid`**：一个已启用账号明确失效。每个账号一个待处理项，建议动作是重新 OAuth（Ollama 是更新 cookie）。
2. **`channel_unavailable`**：某渠道所有已启用账号都不可用，且最早恢复时间晚于 `CHANNEL_UNAVAILABLE_AFTER`（默认 30m）。
   - "不可用"指账号级窗口用尽、账号级冷却、或凭证失效；
   - 只有模型级/分组级窗口用尽不算；
   - 已禁用账号不计入渠道；全部禁用不推送（这是人为操作）；
   - 仅因凭证失效导致的渠道不可用不另推，避免与逐账号 `credential_invalid` 重复。
3. **`monitor_down`**：某渠道超过 `MONITOR_DOWN_AFTER`（默认 30m）没有任何有效数据。
   - 计时基准按优先级取持久化的 `last_valid`、`first_seen`、最新 snapshot 的 `LastSuccessAt`；
   - 必须有非认证失败证据；单纯凭证失效走 `credential_invalid`；
   - collector 整体失败（provider `Error`、零快照）也算渠道故障；
   - 全部禁用或未配置不算；
   - OMC 回退中断期间不算 `monitor_down`（由 `omc_outage` 单独处理）；
   - 一次故障只推一次，恢复后关闭，再次发生再推。
4. **`bootstrap_summary`**：启动成功确认，一次性，不受免打扰影响。

`omc_outage` 只在超过 `OMC_OUTAGE_PENDING_AFTER`（默认 2h）后作为待处理项，不即时推送。

## 不再即时推送的事件

90%/95%、单个账号用尽、单个账号限流/解除、刷新/恢复、短暂采集失败与数据陈旧都不再即时推送。未解决的问题以"待处理项"进入定时汇总；短暂的抖动不推。`rate_limited`/`rate_limit_cleared` 在 actionable 模式的 `enqueueAlerts` 中被过滤。

## 待处理项

pending item 记录 `kind`、`provider`、`cred_key`（渠道级为空）、`alias`、`since`、`last_seen`、`action`、`status`、`notified_at`。稳定 ID 由 `kind + credential key 或 provider + scope` 哈希得到：

- 同一问题持续存在时只更新 `last_seen`，不重置 `since`，也不重复推送；
- 解决后标记 `resolved`，保留 7 天供页面/汇总回看；
- 缺失证据（provider/credential 不在报告中）不算恢复，项保持 open；
- 重启后同一 ID 不会重新推送。

当前没有"处理"按钮，也不开放给 agent；`docs/ops-quota-plan.md` 中的审批/agent 接管仍是路线图。

## 免打扰

`QUIET_HOURS`（默认 `23:00-08:00`，按 `TZ_NAME`，支持跨午夜，空值关闭）：

- 窗口内所有即时告警先写入持久化的 `quiet_queue`，不发送；
- 窗口结束时只合并**仍未解决**的事件；全部自愈则不发；
- 窗口内的定时汇总直接跳过；
- `bootstrap_summary` 例外，照发。

## 定时汇总

`SUMMARY_TIMES`（默认 `10:00,17:00`）触发，每天都会到点，但 actionable 模式只在满足任一条件时发送：

1. 存在未解决的待处理项；
2. 存在"渠道紧张"：某渠道可用账号中最好的账号，在任一账号级窗口的剩余比例低于 `SUMMARY_TIGHT_REMAINING`（默认 20%）。

汇总卡片由 `ActionableCard` 视图模型渲染：标题颜色取最高级别的待处理项（或紧张渠道的橙色）、一句结论、待处理列表、紧张渠道、各账号明细。没有独立"查询"按钮，复用现有 CPA 链接。

legacy 模式的汇总每次都发，并附带短期限流 tally（`Report.RateLimits`）；actionable 汇总不包含该统计块。

## 限流冷却巡检

`internal/cooldown` 独立循环，默认每 `COOLDOWN_POLL_INTERVAL=60s` 只读取 CPA 凭证列表（不请求额度/上游），把每个"凭证 + scope + 模型"的冷却视为一个 episode：

- CPA 日常 429/5xx 的短冷却（不超过自身 30 分钟退避）**不推送**，只累计次数与最长时长，随旧版日报发出后清零；
- 只有 CPA 给出的恢复时间晚于 `COOLDOWN_ALERT_AFTER`（默认 30m）才发一次 `rate_limited`（渲染为"额度用满"）；
- 已告警 episode 结束时发一次 `rate_limit_cleared`；
- episode 只在内存中，重启重新计时；重启期间结束的 episode 不会补发 cleared；
- 被禁用或删除的凭证不参与；`status_message` 永不读取。

actionable 模式下冷却告警被 policy 过滤；legacy 模式才推送。

## legacy 回退

`ALERT_MODE=legacy` 时：

- policy 完全透传，所有 evaluate 告警立即推送；
- 不创建待处理项，不启用免打扰；
- 恢复旧的快速轮询（达到 notice 阈值切 `FAST_POLL_INTERVAL`）；
- 汇总每次发送，并带限流 tally。

它是排障回退开关，不是长期并行模式；新功能必须确认回退时仍可工作。

## 已接受偏差与已知风险

`docs/alert-noise-plan.md` §8.1 确认了三处偏差：

1. `bootstrap_summary` 在免打扰期间照发；
2. 汇总卡片没有独立"查询"按钮，复用 CPA 链接；
3. 仅因凭证失效导致的渠道整体不可用不另推 `channel_unavailable`。

已知风险（未修复）：`QUOTA_IGNORED_GROUPS` 只在渲染层过滤。如果一批告警全部属于被屏蔽分组，过滤后 `Alerts` 为空，现有 notifier 没有"原消息有告警、过滤后为空就不发"的保护，可能渲染成一张全量额度卡。引用 `docs/v1.0-delivery-contract.md` 第 7 节已知缺陷 1。

## 测试入口

- `internal/notify/policy` 有表驱动的 legacy/actionable、渠道不可用、monitor_down、OMC 中断、待处理项 ID 稳定性测试。
- `internal/app` 有 actionable、免打扰、outbox、OMC 中断相关测试。
- `internal/cooldown` 有 episode 计时、长冷却告警、tally 测试。
- 回归：`go test -race ./...`。

## 相关页面

- [采集到通知的关键数据流](../architecture/data-flow.md)
- [状态、额度历史与投递语义](../architecture/state-and-delivery.md)
- [部署与配置](deployment-and-configuration.md)
- [ADR-0005：可执行告警策略与 legacy 回退](../../docs/adr/0005-actionable-alert-policy.md)
