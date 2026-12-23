# ADR-0003: 状态、额度历史与至少一次投递

- 状态：Accepted (retrospective)
- 日期：2026-12-23
- 范围：持久化
- 依据：`internal/state/state.go`、`internal/history/history.go`、`internal/app/app.go`（`FlushPending`、`runCycle`）、`docs/alert-noise-plan.md` 第 4 节、`docs/ops-quota-plan.md` 4.3「额度历史」
- 关联：ADR-0001、ADR-0002、ADR-0005

## 背景

sidecar 要在重启后避免重复告警、识别额度重置、保留未发送的告警，并为将来的速度预测积累历史。它又必须足够简单：单副本、单写者、无数据库、状态文件不能含密钥。

## 决策

1. **`state.json` 是最小本地记忆，不是历史库。** 内容只包括：凭证评估记录、每个通知渠道的 outbox、结构化待处理项、免打扰队列、每渠道最后有效数据时间、OMC 中断开始时间。文件里不得出现凭证、cookie、邮箱、管理密钥或上游原文；凭证身份使用不可逆的 opaque `Credential.Key`。
2. **原子写入。** `FileStore.Save` 先写同目录临时文件、`fsync`、再 `rename` 覆盖；崩溃不会留下半份 JSON。启动时对 `STATE_PATH` 目录做创建/写/删探针，不可写直接 fatal，避免进程看似运行却每轮保存失败、无限重复启动摘要。
3. **向后兼容靠加字段。** 没有版本号；读取用普通 `json.Unmarshal`，未知字段忽略、缺失字段取零值。旧状态文件（没有 `pending_items`、`channel_tracks`、`quiet_queue`、`omc_outage_since`）可直接加载。损坏文件返回空状态并带错误，但进程继续启动。
4. **outbox 至少一次。** 告警先按渠道写进 `State.Pending`，只有 `Notifier.Notify` 成功后才清空；发送失败保留到下一轮，启动时再尝试一次。发送超时 10 秒且使用 `context.WithoutCancel`，关闭流程不会中断已经在途的发送。
5. **摘要不走 outbox。** 定时汇总和免打扰结束合并消息是"信息性"消息：错过一份会被下一份取代，因此 `dispatch` 直接发送，不排队、不重试。告警则必须不丢。
6. **待处理项生命周期。** 稳定 ID = `hash(kind + credential key 或 provider + scope)`；重复观察不重置 `Since`/`NotifiedAt`；解决后置 `resolved` 并保留 7 天后清理；重启后同一问题不会重复推送。
7. **额度历史是冻结契约。** `/data/history/quota-YYYY-MM-DD.jsonl`，每成功采集的每个凭证每个窗口一行；字段顺序和名称（`ts/key/provider/alias/window/window_seconds/used_percent/reset_at/scope/source`）不得重命名、重排或改义。只记录 `OK` 且有 `used_percent` 的窗口；`source` 目前恒为 `active`。按 `TZ_NAME` 的日界分文件，启动与跨天时删除超过 `QUOTA_HISTORY_RETENTION` 的整天文件，不碰其它文件。

## 后果

- 崩溃或发送成功后、清空 outbox 前重启，可能重复投递一次；这是有意的取舍（不丢优先于不重）。
- 状态文件不能多进程写，也不能用多个副本共享同一卷；否则 outbox 与凭证记录会互相覆盖。
- 历史读者必须容忍缺字段与 nullable 的 `used_percent`/`reset_at`；预测功能不得要求历史里每一行都有数字。
- 状态结构只做加法；改变已有字段语义需要新 ADR，并考虑旧文件兼容。

## 未决与边界

- 冷却/限流 episode 只存在内存中，重启后计时归零；这是为避免为分钟级信号扩展状态结构的有意选择。
- 额度历史目前只有主动采集（`source=active`）；被动信号/OMC 观测时间语义若变化，需要新增 source 并遵守冻结字段。
- `pending_items` 的 7 天保留只针对已解决项；未解决项会一直保留，这是待处理语义，不是泄漏。
