# ADR-0006: OMC 额度来源与直接 CPA 回退

- 状态：Accepted (retrospective)
- 日期：2026-12-23
- 范围：数据流、外部依赖
- 依据：`internal/collect/omc.go`、`internal/omc/omc.go`、`internal/config/config.go`（QuotaSource/OMC*）、`internal/app/app.go`（`reconcileOMCOutage`、`nextPollWait`、`SetFallbackActive`）、`README.md`「OMC 额度来源」、PR #2
- 关联：ADR-0004、ADR-0005、ADR-0002

## 背景

原架构由 cpa-buddy 直接通过 CPA 管理 API 代发上游额度查询。团队随后引入 OMC（Oh My CPA）作为唯一主动查询上游额度的一方；cpa-buddy 应改为读取 OMC 已采集的结果，避免两边重复查询同一批账号，同时保留 CPA 直连作为故障回退。

## 决策

1. **`QUOTA_SOURCE` 二选一。** 默认 `cpa`：维持原行为，直接查 CPA。`omc`：不再向 CPA 查渠道额度，改从 OMC 的只读 Streamable HTTP MCP 端点读取；Ollama 仍由 cpa-buddy 自行采集，不受影响。
2. **CPA 仍是身份权威。** 即使使用 OMC，仍通过 CPA 管理接口 `ListCredentials`（非上游额度查询，冷却巡检每 60 秒已在调用）取得 `Credential.Key`、别名与 `auth_index`。OMC 的 `quota_list` 按 `auth_index` 关联到凭证；`Credential.Key` 只由 provider 与 auth_index 决定，所以切换来源不会重置状态，也不会让别名退化成掩码邮箱。
3. **最小 MCP 客户端。** JSON-RPC over HTTP POST：`initialize` → `notifications/initialized` → `tools/call`；`Accept: application/json, text/event-stream`；Bearer 只读 key；协议版本 `2025-03-26`（OMC 支持），客户端缓存协商版本，`tools/call` 失败后重置以便下次重新 initialize。优先解析 `result.structuredContent`，缺失时回退 `content[0].text` 的 JSON；处理 JSON-RPC error 与 `isError`；响应体上限 8 MiB，错误文本最多 200 字符，不新增第三方依赖。
4. **字段映射保持既有语义。** 每个 item 含 `auth_index`、`provider`、`status`、`plan`、`windows[]`（`id`/`label`/`kind`/`scope`/`model`/`used_percent`/`reset_at_ms`/`period_hours`/`reset_accuracy` 等）与 `observed_at_ms`。`FetchedAt`/`LastSuccessAt` 用 OMC 的观测时间，而不是本轮采集时刻；`Stale`/`OK`/`Failure` 由 OMC `status` 映射。`scope`：`standard`→账号、`model`→模型、`group`→分组、`code_review`→分组；无法识别的 scope 保持 `unknown`。
5. **不臆造数字。** OMC 未上报的凭据、或 OMC 不支持刷新的 provider（如 Gemini CLI），产生 `unsupported` 的非 OK snapshot；不编造 0%/健康值，由既有引擎保留上次证据并推进过期判定。OMC `status=error` 按 transport 失败处理，丢弃数字但不判定凭证失效。
6. **回退。** `QUOTA_SOURCE=omc` 时每轮先试 OMC；连续失败达到 `OMC_FALLBACK_AFTER`（默认 3）后，该轮改为直接查 CPA 并记录明确日志；OMC 恢复后自动切回。回退仍复用现有 `CPACollector`，因此预警/通知规则、日报、history JSONL 格式不变。回退期间抑制全局快速轮询，改用常规 `POLL_INTERVAL`，避免直接查上游变密。
7. **中断是待处理项，不是即时告警。** 连续失败（或处于回退）持续超过 `OMC_OUTAGE_PENDING_AFTER`（默认 2h）时打开 `omc_outage` 待处理项，只进汇总；恢复后关闭。中断开始时间持久化在 `state.omc_outage_since`，重启不重置；`FallbackCollector` 也实现 `policy.OutageSource`，回退期间不会误报 `monitor_down`。
8. **只处理 CPA 四家。** OMC 采集只支持 `codex`/`claude`/`antigravity`/`gemini-cli`；Ollama 仍由独立 collector 处理，OMC-only 的其它 provider 被忽略。

## 后果

- OMC 成为唯一主动查询上游额度的一方；cpa-buddy 的直接查询只作为回退。部署时必须保证 OMC 的只读 MCP 地址与 key 可达；缺失时 `config.Load` 直接报错，不会静默退回 `cpa`。
- 两个来源共享同一组 provider 和同一份 state：切换 `QUOTA_SOURCE` 不应改变凭证身份，但 OMC 的观测时间可能落后于采集时刻，界面必须显示 `LastSuccessAt`/stale 而不是伪装成实时。
- OMC 的 `quota_list` 及其只读 key 属于另一条线的能力；本仓库不做服务发现，实际内网地址由部署环境提供。
- 回退计数器是内存状态；进程重启会重新计数，但已持久化的中断开始时间会在新的失败出现时把时钟桥接回真实起点。

## 未决与边界

- OMC 的 `reset_accuracy` 等字段当前不进入 `domain.QuotaWindow`；如果未来要展示精度，需要扩展 domain 与渲染，不影响本决策。
- 回退期间直接查 CPA 仍可能触发 CPA 内部 OAuth 刷新；这是 ADR-0001/0004 已声明的间接副作用。
- OMC 中断与 `monitor_down` 的边界由 policy 负责；修改该逻辑需同时更新 ADR-0005 与测试。
