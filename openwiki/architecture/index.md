# 文件

- [采集到通知的关键数据流](data-flow.md) - 追踪一轮调度采集从 collectors、evaluate、policy、state/outbox 到 notifier 的端到端路径，以及失败归因、单飞与锁顺序。
- [系统架构与边界](overview.md) - 说明 cpa-buddy 作为 CPA 只读 sidecar 的系统上下文、组件职责、依赖方向、单副本/单写者约束和扩展接缝。
- [状态、额度历史与投递语义](state-and-delivery.md) - 解释 state.json 的数据形状、原子写入与兼容策略、outbox 至少一次投递、待处理项/免打扰/渠道计时，以及额度历史 JSONL 的冻结契约。
