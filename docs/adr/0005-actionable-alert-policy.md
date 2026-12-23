# ADR-0005: 可执行告警策略与 legacy 回退

- 状态：Accepted (retrospective)
- 日期：2026-12-23
- 范围：告警策略
- 依据：`internal/notify/policy/policy.go`、`internal/notify/policy/analyze.go`、`internal/notify/policy/tight.go`、`internal/app/app.go`（`runCycle`、`sendActionableSummary`、`enqueueAlerts`）、`internal/config/config.go`（AlertMode/QuietHours）、`docs/alert-noise-plan.md`（尤其第 8.1 节）、PR #3
- 关联：ADR-0002、ADR-0003、ADR-0006

## 背景

旧的即时推送把 90%/95% 阈值、单个账号用尽、刷新/恢复、短暂陈旧都发给同一个群，真正的待办（凭证失效、渠道整体不可用、监控停摆）反而被淹没。降噪方案经逐条确认后由 PR #3 实现：evaluate 仍负责判定，推送前新增 policy 层分类。

## 决策

1. **判定与推送分离。** evaluate 继续产生完整 `[]Alert`（阈值、耗尽、失效、疑似、陈旧、恢复、重置等），policy 只决定去处，不改变判定。这样回退 `legacy` 时行为可完全还原。
2. **`ALERT_MODE=actionable`（默认）即时推送只保留需要人动手的事件：**
   - `credential_invalid`：凭证失效；
   - `channel_unavailable`：某渠道所有**已启用**账号不可用，且最早恢复时间晚于 `CHANNEL_UNAVAILABLE_AFTER`（默认 30m）；
   - `monitor_down`：某渠道超过 `MONITOR_DOWN_AFTER`（默认 30m）没有任何有效数据；一次故障只推一次。
   - `bootstrap_summary` 是部署成功确认，不受免打扰影响，单独放行。
   - `omc_outage` 只作为待处理项，从不即时推送。
3. **其余事件不即时推送：** 90%/95%、单账号用尽、单账号限流/解除、刷新/恢复、短暂陈旧与采集失败（除非升级为 monitor_down）都被丢弃或转为待处理项；`rate_limited`/`rate_limit_cleared` 在 actionable 模式下被 `enqueueAlerts` 过滤。
4. **结构化待处理项。** 未解决的问题写入 `state.pending_items`，随汇总展示；解决后自动关闭并保留 7 天；稳定 ID 保证重启不重推。当前只做存储和展示，不开放给 agent，也没有处理按钮。
5. **免打扰。** `QUIET_HOURS`（默认 `23:00-08:00`，可跨午夜，按 `TZ_NAME`）期间所有即时告警先入持久化队列；结束时只合并**仍未解决**的事件，全部自愈则不发。免打扰期间跳过定时汇总。`bootstrap_summary` 是例外。
6. **汇总发送条件。** 定时汇总（`SUMMARY_TIMES`）在 actionable 模式下仅当存在未解决待处理项，或存在"渠道紧张"（可用账号中最好的账号在任一账号级窗口剩余低于 `SUMMARY_TIGHT_REMAINING`，默认 20%）时发送；否则跳过。
7. **Legacy 回退。** `ALERT_MODE=legacy` 时 policy 完全透传：所有 evaluate 告警即时推送，不创建待处理项，免打扰不生效，快速轮询保留，汇总每次发送。它是排障回退开关，不是长期并行模式。
8. **已知接受偏差（`docs/alert-noise-plan.md` §8.1）：**
   - `bootstrap_summary` 在免打扰期间照发；
   - 汇总卡片没有独立"查询"按钮，复用现有 CPA 链接；
   - 仅因凭证失效导致的渠道整体不可用不另推 `channel_unavailable`，由每个账号的 `credential_invalid` 覆盖。

## 后果

- 用户不再收到阈值即时提醒；日常判断依赖定时汇总与 `@Bot`/状态页查询。这是"只推需要动手的事"的直接代价。
- 告警数量下降后，`monitor_down` 与 `channel_unavailable` 的计时准确性变得关键；它们依赖持久化的 `channel_tracks` 和 OMC 中断开始时间，重启不重置。
- policy 的判定必须可表驱动测试；新增告警类型时，要同时决定它在 actionable 模式的去处（立即/待处理/丢弃），否则会默认被丢弃。
- `legacy` 必须与新代码路径保持等价，任何新功能都要考虑回退时是否仍可工作。

## 未决与边界

- 预测耗尽提醒、周报、按级别分群、审批按钮均未实现（见 `docs/ops-quota-plan.md`）。
- `QUOTA_IGNORED_GROUPS` 仍只在渲染层过滤；若一批告警全部被过滤，现有代码没有"过滤后为空就不发"的保护，可能渲染成一张全量额度卡（`docs/v1.0-delivery-contract.md` 第 7 节已知缺陷 1）。这是当前风险，不是本 ADR 的决策。
