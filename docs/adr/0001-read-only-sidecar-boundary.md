# ADR-0001: 只读 sidecar 边界与单副本/单写者约束

- 状态：Accepted (retrospective)
- 日期：2026-12-23
- 范围：架构边界
- 依据：`README.md`「行为边界与验证」、`internal/domain/ports.go`、`internal/app/app.go`（包注释与锁顺序）、`internal/web/web.go`（包注释）、`internal/notify/feishu/feishu.go`（包注释）、`docker-compose.yml`、`docs/v1.0-delivery-contract.md` 第 6 节
- 关联：ADR-0002、ADR-0003、ADR-0007

## 背景

CPA Manager（部署服务名 `cpa-buddy`）是运行中的 CLI Proxy API（CPA）旁边的监控 sidecar。它需要读取 CPA 的凭证列表与额度，向飞书、webhook 和只读状态页输出告警与容量建议，但不应成为第二个会改变 CPA 状态的运维入口。

历史实现（`docs/v1.0-delivery-contract.md`）已经把"只读"和"单副本"作为基本约束；当前代码继续遵守，并在 web、Feishu、collector 的包注释中重复声明。

## 决策

1. **对 CPA 只读。** sidecar 不调用凭证启停、token 刷新、额度重置、配置修改、插件/probe 安装等写接口；不下载原始凭证；不读取会消费记录的 usage queue；不猜测或写回 CPA 配置。
2. **明确承认唯一的间接副作用。** 通过 CPA 管理 API 代发额度查询可能触发 CPA 内部的 OAuth 刷新（旧 fork 与 v8 的刷新能力不同），插件也可能有自身行为。因此不承诺"零副作用"，而是把这条写进 README 与兼容性文档。
3. **单副本、单写者。** `state.json` 与 outbox 只允许一个进程写；Feishu 长连接是集群投递（cluster delivery），多副本会把回复和按钮事件随机分到不持有最新报告的实例。`docker-compose.yml` 固定 `replicas: 1`。
4. **输出层只做投影。** 状态页、webhook 和 Feishu 卡片都不直接序列化 domain 结构，而是经过显式白名单 DTO；`Credential.AuthIndex` 标记为 `json:"-"`，凭证只显示别名/掩码短 ID，`Snapshot.Err`、`status_message`、cookie/token/管理密钥不落地、不渲染。
5. **额度采集只由调度器触发。** `runCycle` 是唯一的额度采集路径；`@Bot` 查询和状态页只读 `LastReport`。冷却巡检是独立的轻量循环，只读 CPA 凭证列表，不采集额度。已移除手动"刷新额度"按钮，旧卡片上的 `refresh_quota` 回调只返回"按钮已移除"的提示。

## 后果

- 需要新增任何 CPA 写操作（禁停/刷新/升级/回滚）时，必须新建 ADR，设计授权、审计与去重；不能在本架构上直接加按钮。
- 不能水平扩容。状态卷、飞书长连接和 outbox 都要求单实例；滚动更新期间可能出现短暂不可用或重复投递。
- 状态页 `/`、`/api/status`、`/healthz` 无登录。它们只暴露只读的低敏数据；任何写操作或敏感数据都必须另建受保护入口。
- 只读边界不等于"上游零影响"：额度查询仍可能刷新 OAuth，因此采集频率与回退间隔本身是架构约束（见 ADR-0002/0006）。
- `Unavailable=true` 是 CPA 的运行状态标记，不等于 sidecar 判定的失效；`Disabled=true` 的凭证不采集、不请求、不刷新。

## 未决与边界

- `docs/v1.0-delivery-contract.md` 记录的"卡片回调对任何会话有效、无人员授权"仍然成立。当前回调只有 `noop` 与已移除的刷新提示，风险有限；将来加写操作前必须先补授权模型。
- 屏蔽分组（`QUOTA_IGNORED_GROUPS`）只在渲染层过滤，不影响判断、状态与快速轮询逻辑；若未来在判断层使用，需要新的 ADR 说明范围。
