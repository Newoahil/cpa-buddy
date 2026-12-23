---
type: architecture
title: 状态、额度历史与投递语义
description: 解释 state.json 的数据形状、原子写入与兼容策略、outbox 至少一次投递、待处理项/免打扰/渠道计时，以及额度历史 JSONL 的冻结契约。
tags: [state, persistence, outbox, delivery, history, restart]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-23T09:54:24.567Z
sources:
  - id: openwiki-source-13f6bab6b4560e8c4cffcaa1
    resource: repo://cmd/cpa-manager/main.go
  - id: openwiki-source-a009d602e55f848ea26930dd
    resource: repo://internal/app/app.go
  - id: openwiki-source-710f4fa36a26074922d8643b
    resource: repo://internal/cooldown/cooldown.go
  - id: openwiki-source-9039aaf01cd17f7275c9874a
    resource: repo://internal/history/history.go
  - id: openwiki-source-a05802a8fc4b6929eef4d8bf
    resource: repo://internal/notify/policy/policy.go
  - id: openwiki-source-04df3322ec2dc26efbad1e6f
    resource: repo://internal/state/state.go
generated: { by: "claude-code", at: "2026-12-23T09:32:07.096Z" }
---

# 状态、额度历史与投递语义

cpa-buddy 没有数据库。它依靠一个 `/data/state.json`（运行记忆）和一个 `/data/history/` 目录（append-only 额度历史）在重启后保持行为连续。设计取舍见 [ADR-0003](../../docs/adr/0003-state-history-and-delivery.md)。

## `state.json`

默认路径 `/data/state.json`，由 `STATE_PATH` 覆盖。它是**最小本地记忆，不是历史库**，必须保持无密钥：不出现凭证、cookie、邮箱、管理密钥或上游原文；凭证身份是 opaque `Credential.Key`。

| 字段 | 作用 |
| --- | --- |
| `bootstrapped` | 是否已发送过启动摘要，避免每次重启重复 bootstrap |
| `updated_at` | 最近保存时间 |
| `credentials` | 每个凭证的评估记录：quota level、credential health、freshness、连续失败数、scope 记录、rejection 等 |
| `pending` | 按 notifier 渠道名分组的告警 outbox |
| `pending_items` | 结构化待处理项（open/resolved），用于汇总与重启后不重推 |
| `quiet_queue` | 免打扰期间暂存的即时告警，重启不丢 |
| `channel_tracks` | 每个 provider 的 `first_seen` / `last_valid`，支撑 `monitor_down` |
| `omc_outage_since` | 当前 OMC 中断开始时间，跨重启计时 |

`CredentialRecord` 把三个维度拆开存储：额度（`QuotaLevel`）、凭证健康（`CredentialHealth`）、数据新鲜度（`Freshness`），最终由 `Project()` 投影成对外的 `CredentialState`。这样一次网络故障不会抹掉"账号已接近上限"的事实，一次额度恢复也不会自动证明凭证有效。

### 原子写入

`FileStore.Save` 的步骤是：同目录创建临时文件 → 写入 JSON → `Sync` → `Close` → `Rename` 覆盖目标。崩溃不会留下半份 JSON；最坏情况是保留上一份完整状态。启动时还会对 `STATE_PATH` 目录做写探针，不可写直接 fatal，避免进程持续运行却每轮保存失败。

### 兼容策略

- 没有版本号，也没有显式迁移。
- 读取用普通 `json.Unmarshal`：未知字段忽略，缺失字段取零值；旧文件（没有 `pending_items`、`channel_tracks`、`quiet_queue`、`omc_outage_since`）可直接加载。
- 文件缺失或为空是首次启动的正常情况，返回空状态且无错误。
- 文件损坏返回空状态并带 error；调用方记录日志但进程继续启动。
- 结构只做加法；改变既有字段语义需要新 ADR 和兼容方案。

## Outbox：至少一次投递

告警与摘要的投递语义不同：

- **告警**：先按渠道写入 `state.pending[channel]`，再尝试发送；只有 `Notifier.Notify` 成功后才 `ClearPending`。发送失败保留到下一轮，启动时再尝试一次。因此是**至少一次**：崩溃窗口可能重复投递，但不会丢。
- **摘要/免打扰合并**：定时汇总与免打扰结束合并消息用 `dispatch` 直接发送，不排队也不重试；错过一份摘要会被下一份取代。`bootstrap_summary` 在普通情况下随告警进入 outbox，只有免打扰期间才由 `dispatch` 直接发送。

`FlushPending` 在 `persistMu` → `outboxMu` 内完成"读-发送-清空-保存"整个事务：它在持有两把锁时调用 `Notifier.Notify`，单次渠道发送预算 10 秒，并使用 `context.WithoutCancel` 让关闭流程不打断已经在途的发送。`runCycle` 在调用 `FlushPending` 前已释放自己的临界区。免打扰期间 `RunPoll` 启动时不会 flush，避免把暂存告警提前放出。

## 待处理项

`PendingItem` 是"需要人处理"的结构化记录：`kind`、`provider`、`cred_key`（渠道级为空）、`alias`、`since`、`last_seen`、`action`、`status`、`notified_at`、`resolved_at`。

- **稳定 ID**：`hash(kind + credential key 或 provider + scope)`；重启后同一问题不会重新推送。
- 重复观察只更新 `last_seen`，不重置 `since`/`notified_at`。
- 解决后置 `resolved`，保留 7 天后由 `PruneResolved` 清理；未解决项一直保留。
- 当前只做存储与汇总展示，不开放给 agent，也没有处理按钮。

## 免打扰队列

`quiet_queue` 保存免打扰期间本应即时推送的告警。窗口结束时，policy 只保留仍对应 open 待处理项的事件，合并成一条 `quiet_digest`；全部自愈则不发。队列随 state 持久化，重启不丢。`bootstrap_summary` 是例外：它不进入免打扰队列，免打扰内也直接发送；普通情况下则随其它告警进入 outbox。

## 渠道计时与 OMC 中断

- `channel_tracks[provider]` 记录 `first_seen`（首次出现在报告中，即使从未成功）和 `last_valid`（最近一次有已启用账号产生有效读数）。`monitor_down` 按 `last_valid` 计时；从未成功过的渠道从 `first_seen` 计时；全部禁用或未配置不算。重启不重置。
- `omc_outage_since` 由 app 在每轮 `reconcileOMCOutage` 中与 `FallbackCollector` 的实时状态合并：如果中断早于本进程启动，会桥接回持久化的真实起点，避免重启重置 `OMC_OUTAGE_PENDING_AFTER` 时钟。`FallbackCollector` 的连续失败计数本身只在内存中。

## 额度历史

`internal/history` 写 `/data/history/quota-YYYY-MM-DD.jsonl`，按 `TZ_NAME` 的日界分文件，默认保留 `QUOTA_HISTORY_RETENTION=2160h`（90 天）。启动与跨天时只删除过期的整天文件，不碰目录中的其它文件。

**字段顺序是冻结契约**，供将来的速度预测读取：

```json
{"ts":"...","key":"opaque-key","provider":"codex","alias":"main",
 "window":"账号 · 周窗口","window_seconds":604800,
 "used_percent":42.5,"reset_at":"...","scope":"account","source":"active"}
```

规则：

- 每个成功采集的每个凭证每个窗口一行。
- 只记录 `OK=true` 且 `used_percent` 非 nil 的窗口；失败没有可信数字。
- `used_percent` 与 `reset_at` 是 nullable；字段顺序、名称、含义不得重命名、重排或改变。
- `source` 目前恒为 `active`；字段预留用于将来的被动信号区分。
- writer 非并发安全，只由单飞采集 runner 调用。

## 重启后会怎样

| 场景 | 行为 |
| --- | --- |
| 有待发告警 | 启动时先 flush（免打扰除外）；发送成功才清空 |
| 未解决待处理项 | 保留，汇总继续展示；不会重复即时推送 |
| 已解决待处理项 | 保留 7 天后清理 |
| 免打扰暂存 | 从 `quiet_queue` 恢复，窗口结束再合并 |
| 冷却/限流 episode | 只存内存，重启重新计时；重启期间结束的 episode 不会补发 cleared |
| OMC 中断 | 已持久化的开始时间会在新失败出现时桥接，计时不重置 |
| 额度历史 | 已在磁盘；启动时按保留期清理过期整天文件 |

## 相关页面

- [采集到通知的关键数据流](data-flow.md)
- [告警、汇总与免打扰](../operations/alerting.md)
- [部署与配置](../operations/deployment-and-configuration.md)
- [ADR-0003：状态、额度历史与至少一次投递](../../docs/adr/0003-state-history-and-delivery.md)
