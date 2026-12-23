---
type: architecture
title: 采集到通知的关键数据流
description: 追踪一轮调度采集从 collectors、evaluate、policy、state/outbox 到 notifier 的端到端路径，以及失败归因、单飞与锁顺序。
tags: [data-flow, collection, evaluation, notification, state, concurrency]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-23T09:54:24.567Z
sources:
  - id: openwiki-source-a009d602e55f848ea26930dd
    resource: repo://internal/app/app.go
  - id: openwiki-source-9419c1c1c83a871ca316a01a
    resource: repo://internal/collect/collect.go
  - id: openwiki-source-abf087312c290a2462c6fe67
    resource: repo://internal/domain/ports.go
  - id: openwiki-source-a05802a8fc4b6929eef4d8bf
    resource: repo://internal/notify/policy/policy.go
generated: { by: "claude-code", at: "2026-12-23T09:32:07.096Z" }
---

# 采集到通知的关键数据流

本文描述 cpa-buddy 当前实现的一轮完整数据流。相关决策背景见 [ADR-0002](../../docs/adr/0002-scheduler-driven-layered-flow.md) 与 [ADR-0003](../../docs/adr/0003-state-history-and-delivery.md)。

## 总览

```text
scheduler / startup
      │
      ▼
  runCycle（单飞）
      │  collect: CPA 或 OMC(+CPA 回退) / Ollama（并发）
      ▼
  []QuotaSnapshot + collector failures
      │
      ├──► history.Append（成功采集，JSONL）
      ▼
  evaluate.Evaluate（纯函数：state + snapshots → Report + []Alert + 下一份 state 骨架）
      │
      ▼
  policy.Evaluate（actionable / legacy：立即推送 / 待处理项 / 丢弃）
      │
      ▼
  state.Save（凭证记录、pending_items、channel_tracks、quiet_queue、outbox）
      │
      ▼
  FlushPending → Notifier（Feishu / webhook）
```

查询面（`@Bot`、状态页）不在这条链路里：它们只读 `App.LastReport()` 缓存。

## 启动与调度

`cmd/cpa-manager/main.go` 负责组合根装配：配置、CPA client、state store、evaluate engine、collectors、App、notifiers、HTTP server 与 scheduler。`App.RunPoll` 启动后立即执行一轮 `runCycle`，之后按 `nextPollWait` 循环；`SendSummary` 也通过 `runCycle` 取数，而不是读旧报告（除非本轮失败，才带 `Degraded` 标记回退到上一轮）。

`nextPollWait` 的规则：

- 默认 `POLL_INTERVAL`（15m）。
- 处于 OMC 直接 CPA 回退时，强制使用常规间隔，避免回退把上游查询变密。
- 只有 `ALERT_MODE=legacy` 才保留“任一窗口达到 notice 阈值就切 `FAST_POLL_INTERVAL`”；`actionable` 模式不再快速轮询。

## 单轮 `runCycle`

1. **单飞。** `beginRun` 在 `runMu` 下检查是否有在途采集；有则等待其 `done` 并复用 `snaps/failures`，不会发起第二次上游请求。
2. **并发采集。** `App.collect` 对每个 `domain.Collector` 起一个 goroutine，等待全部返回。collector 级错误进入 `collectFailure` 列表；单凭证错误已经由 collector 写进该 snapshot 的 `OK=false`/`Failure`/`Err`，不会让整批失败。
3. **历史。** 只有单飞 runner 在本轮成功后调用 `history.Append`；`history.Writer` 不是并发安全的，因此绝不能由并发 cycle 调用。
4. **评估。** 在 `persistMu` 内加载上一份 state，调用 `evaluate.Evaluate(prev, snaps, now)`。引擎不做 IO、不写日志、只使用传入的 `now`，输出 `Report`、`[]Alert` 和下一份 state 骨架。
5. **报告修饰。** `decorateReport` 给 snapshot 标注 `LastSuccessAt`/`Stale`，并把 collector 级失败写成 provider 级 `Error` 与 `Degraded`；不会覆盖引擎已经给出的结论。
6. **策略分类。** `policy.Evaluate` 读取报告、告警、上一轮待处理项、`channel_tracks` 和免打扰状态，输出 `Immediate`、`Items`、`Opened/Resolved`、`Dropped`。它不改变 evaluate 的判定。
7. **持久化与入队。** 更新 `PendingItems`、`ChannelTracks`、`OMCOutageSince`，清理过期的已解决项；免打扰期间把即时告警放进 `QuietQueue`，否则写入各渠道 outbox。所有状态变更通过 `store.Save` 原子落盘。
8. **投递。** outbox 的读取-发送-清空-保存在 `persistMu` → `outboxMu` 内串行完成；`runCycle` 在调用 `FlushPending` 前已释放自己的临界区，但 `FlushPending` 内部仍持有两把锁，单次渠道发送预算 10 秒。定时汇总与免打扰结束的合并消息用 `dispatch` 直接发送，不走 outbox；bootstrap 在普通情况下随告警入 outbox，只有免打扰期间才由 `dispatch` 直接发送。

## 失败归因

- **collector 整体失败**：例如 CPA 凭证列表不可达（`collect.ErrControlPlane`）或 Ollama 整体不可用。返回 error → `collectFailure` → `Report.Degraded=true`，对应 provider 的 `ProviderReport.Error` 被设置；已有凭证按 state 中的上次成功时间老化，不会凭空消失。
- **单凭证失败**：401 → 凭证失效；403/429/5xx/超时 → transport，不判定额度耗尽；解析失败 → parse；能力不支持 → unsupported，保留旧证据并标记 stale。失败不会把额度维度清零。
- **调用者取消**：只有 `ctx.Err() != nil` 才中止本轮，因为没有可信读数；collector 自己的 HTTP 超时属于上游失败，写入报告而不是中止。

## 并发与锁顺序

锁顺序是硬约束：

```text
persistMu  →  outboxMu
```

`runCycle`、`queueAlerts`、`FlushPending` 都必须按这个顺序。`persistMu` 串行化“评估 + 持久化”，`outboxMu` 串行化“读 outbox - 发送 - 清空 - 保存”。如果反过来，cycle 可能在 Flush 清空后把旧 outbox 写回，造成重复投递。网络发送在所有锁之外执行，单个渠道发送预算 10 秒。

## 读者路径

- 状态页 `/`、`/api/status` 调用 `App.LastReport()`；没有报告时返回 `available=false`，不会触发采集。
- 飞书 `@Bot` 查询同样只读 `LastReport`，用 `Message.Freshness` 标注数据时间；没有手动刷新按钮。
- `LastReport` 由 `runCycle` 在评估后 `setLast`，并受 `reportMu` 保护。

## 扩展接缝

- 新数据源：实现 `domain.Collector`，在 `collect.Build` 中注册，并在 `app.providersByCollector` 登记它负责的 provider，否则 collector 级失败无法归因。
- 新周期信号：仿照 cooldown，写独立循环，用 `enqueueAlerts` 进入同一 outbox；在 `domain` 增加 `AlertKind`，并在 policy 中决定它的去处。
- 新卡片：在 `internal/notify/render` 新建文件，按 `Message.Kind`/`Actionable` 分支；不要改 `blocks.go`/`alertnotice.go` 的行系统。
- 新外部依赖：先更新 [外部依赖与兼容契约](../integrations/external-dependencies.md) 和 `docs/compatibility-sources.md`。

## 相关页面

- [系统架构与边界](overview.md)
- [状态、额度历史与投递语义](state-and-delivery.md)
- [告警、汇总与免打扰](../operations/alerting.md)
- [外部依赖与兼容契约](../integrations/external-dependencies.md)
