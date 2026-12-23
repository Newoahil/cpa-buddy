# ADR-0002: 分层与调度驱动的采集数据流

- 状态：Accepted (retrospective)
- 日期：2026-12-23
- 范围：数据流
- 依据：`cmd/cpa-manager/main.go`、`internal/app/app.go`（包注释、`runCycle`、`collect`、锁顺序）、`internal/domain/ports.go`、`internal/evaluate/evaluate.go`（包注释）、`internal/notify/policy/policy.go`（包注释）、PR #1（移除手动刷新）
- 关联：ADR-0001、ADR-0003、ADR-0005、ADR-0007

## 背景

早期版本允许通过飞书卡片按钮按需刷新，结果一次按钮风暴会放大成多次上游额度请求。当前版本把采集收敛为单一调度循环，并把"判断"和"推送分类"拆成两层，避免修改判定规则时误伤通知行为。

## 决策

1. **组合根集中装配。** `cmd/cpa-manager/main.go` 读取配置、创建 CPA client、state store、evaluate engine、collectors、app、notifiers、HTTP server 和 scheduler。任何组件错误都在启动时显式失败（状态目录不可写、配置非法、history 目录不可建），不静默降级。
2. **额度采集只发生在 `runCycle`。** 启动后立即跑一轮，之后按 `POLL_INTERVAL` 循环；`SendSummary` 也通过 `runCycle` 取数。`@Bot` 查询、状态页和卡片回调都只读 `LastReport`，不触发 scrape。冷却巡检是另一条独立循环，只轮询 CPA 凭证列表，不采集额度。
3. **单飞采集。** `beginRun`/`finishRun` 保证同一时刻只有一轮采集；并发调用者等待并复用同一结果，而不是再打一次上游。
4. **分层与依赖方向。**
   - `internal/collect`：I/O，按 provider 族实现 `domain.Collector`；单个凭证失败留在 snapshot 的 `OK`/`Failure`/`Err` 中，collector 级失败才返回 error。
   - `internal/evaluate`：纯函数式判定，不做 IO、不写日志、只从参数取时间；把 snapshot + 历史 state 变成 `Report`、`[]Alert` 和下一份 state 骨架。
   - `internal/notify/policy`：在 evaluate 之后分类"立即推送 / 待处理项 / 丢弃"，不改变判定结论；`legacy` 模式原样透传。
   - `internal/state`：唯一持久化层；`internal/history` 是独立的 append-only 历史。
   - `internal/notify/render` + `feishu`/`webhook`：纯渲染与投递。
   - `internal/web`：只读投影。
5. **锁顺序固定为 `persistMu` → `outboxMu`。** 评估、状态保存和 outbox 事务都按此顺序。`FlushPending` 在持有这两把锁时完成"读取-发送-清空-保存"整个事务，单次渠道发送预算 10 秒；`runCycle` 在调用它之前已释放自己的临界区。注释明确警告：改这里必须保持顺序，否则并发 cycle 与 FlushPending 会重复投递或丢告警。
6. **失败语义。** collector 失败不会中止 cycle：报告标记 `Degraded`，对应 provider 记 `Error`，已有凭证按 freshness 规则老化。只有调用者 context 被取消才中止本轮（没有可信读数）。
7. **扩展接缝。** 新数据源实现 `domain.Collector` 并在 `providersByCollector` 登记 provider；新周期信号参照 cooldown 的独立循环 + `enqueueAlerts`；新告警类型加 `AlertKind`、标题/文案和卡片分支。

## 后果

- 查询延迟与上游负载解耦：用户查询永远不打上游，代价是可能看到缓存（界面必须标注新鲜度，不能把缓存说成实时）。
- 采集频率成为显式运维参数；`actionable` 模式不再因 90% 阈值切换到 3 分钟快速轮询（只有 `legacy` 保留），因为阈值本身不再即时推送。
- 评估层可以高密度表驱动测试；修改推送策略不需要重跑判定规则。
- 新增外部数据源必须遵守"单轮采集、单写 state、失败归因到 provider"的约定，否则会破坏 outbox 与锁顺序。

## 未决与边界

- 当前没有按账号分档的自适应调度；`docs/ops-quota-plan.md` 的第 1 期分档/预算/被动信号仍是路线图。
- 采集是"全量每轮"模型（CPA/OMC 源 + 可选 Ollama），没有 lastSnapshotByKey 合并缓存；报告只反映本轮成功返回的 snapshot，失败凭证靠 state 中的上次成功时间和 stale 规则表达。
