# ADR-0004: 外部依赖与兼容契约

- 状态：Accepted (retrospective)
- 日期：2026-12-23
- 范围：外部依赖
- 依据：`internal/cpa/client.go`、`internal/cpa/credentials.go`、`internal/cpa/capabilities.go`、`internal/quota/`、`internal/omc/omc.go`、`internal/ollama/client.go`、`internal/notify/feishu/`、`internal/notify/webhook/webhook.go`、`docs/compatibility-sources.md`、`README.md`
- 关联：ADR-0001、ADR-0002、ADR-0006

## 背景

cpa-buddy 同时面对多种不稳定契约：CPA 旧 fork 的 v0 管理 API、官方 v8 管理 API、四家供应商的私有额度端点、OMC 的只读 MCP、Ollama 的网页抓取，以及飞书和通用 webhook。官方文档会演进，额度端点不是公开 API，线上可用性无法由源码支持推导。

## 决策

### CPA 管理 API

1. 支持 `auto`、`v0`、`v8` 三档。`auto` 先请求 v8 凭证列表（`?page=1&page_size=100`，探测响应复用为第一页），必须得到有效 `files` 数组；**仅 v8 404** 才尝试 v0 `auth-files`。401/403、超时、429、5xx、HTML、缺失/null files 都不降级。显式 v0/v8 不探测另一版本。
2. v8 列表最多 1000 页、每页最多 100 条，检查重复页、重复 handle 与分页一致性；v0 单次读取。空 `files` 合法；`files:[{}]` 或身份字段类型错误不锁定版本。失败不会发布半份凭证上下文。
3. 所有管理 HTTP 请求共用串行 gate（等待上限 30 秒）；list/capability 共享 flight 有 5 分钟整体上限；`CPA_TIMEOUT` 只约束单次 HTTP，不含 gate 排队。仅管理鉴权 401/403 使用全局负缓存，至少退避 5 分钟；list/capability 的连接错误、429、5xx 各自退避，从 30 秒指数增长到最多 15 分钟，不短路 quota/proxy。调用者取消/截止不写入负缓存。
4. capability 成功与失败都按本次凭证列表 generation 缓存；下一次成功 List 才失效，失败 List 不失效。旧 generation 的在途 capability flight 完成后才允许新 flight。
5. v0 的 `auto` 走管理代理 `POST /v0/management/api-call`。v8 的 `auto` 严格读取 `credentials/quota/providers`，结合凭证的 quota 能力元数据/既有 probe 选择 normalized；确认无实现时才预先选择 provider proxy（`/v8/management/requests/api-call`）。能力查询不可用或结构错误会显式报告，用户可强制 `proxy` 排障。
6. normalized v8 的 `QuotaGroup/QuotaBucket` 没有明确 account/model scope：合法数值保留为 snapshot，但每个窗口标记 `scope=unknown`、空 `scope_id`；可显示窗口用量与范围未知告警，不能据此判定全账号耗尽或建议停用整个凭证。一次 normalized 501/502 不触发代理重试或切回 v0。
7. 上游语义：401 表示凭证拒绝；403 权限原因未知、429 限流、5xx 都按 transport 处理，不武断认定额度耗尽或凭证过期。外层管理 200 不代表上游成功，必须解包 `status_code` 和字符串 `body`。零是有效测量，缺失/null 不是零，越界 fraction 不截断为耗尽。

### 四家供应商的额度端点

- 固定端点与 parser 契约见 `docs/compatibility-sources.md`：Codex `chatgpt.com/backend-api/wham/usage`（需要 account ID 与固定 UA）、Claude `api.anthropic.com/api/oauth/usage`、Gemini CLI `cloudcode-pa.googleapis.com/v1internal:retrieveUserQuota`、Antigravity current/legacy 两个 daily-cloudcode 端点。
- `internal/quota` 是纯 builder/parser：只依赖标准库和 `internal/domain`，不做网络/文件 IO，不接受 token；只允许 Authorization 头包含 `Bearer $TOKEN$`；缺少或冲突的 account/project 上下文返回 `ErrMissingContext`，未知 provider/profile 返回 `ErrUnsupported`；不做端点回退、默认项目、凭证下载或猜测。
- 上下文来源：Codex 从凭证列表的 sanitized claims 取 account ID；Gemini CLI 需要 `project_id` 或已核实的 `email (project)`；Antigravity 需要显式 project 元数据或 `CPA_CONTEXT_OVERRIDES_JSON`。覆盖只能补齐/确认现有值，不能掩盖冲突；Key 必须是已存在、可寻址账号的唯一 opaque Key。
- 旧版 Google OAuth（`provider="gemini"`、`account_type="oauth"`）只在 v0 列表归一为 `gemini-cli`；`api_key` 或缺少 OAuth 标记不改分类。

### 其它外部系统

- **OMC**：只读 MCP（JSON-RPC over HTTP POST，`initialize` → `notifications/initialized` → `tools/call`，协议 `2025-03-26`），优先 `structuredContent`，回退 `content[0].text`；只使用 `quota_list`；bearer key 只进 Authorization 头。详见 ADR-0006。
- **Ollama**：非官方网页抓取，`https://ollama.com/settings` + `__Secure-session` cookie；任何 HTML 改版都可能静默破坏 parser，失败降级为不可用 snapshot，不猜数字。只在显式配置 `OLLAMA_ACCOUNTS_JSON` 时启用。
- **飞书**：自建应用长连接（无需公网回调），outbound 发到 `FEISHU_CHAT_ID`；完整卡被拒时自动改发简版卡；只处理 `noop` 与已移除刷新按钮的回调；任何群成员都可做只读查询。单应用 50 条长连接上限，事件集群投递，因此必须单副本。
- **Webhook**：POST 白名单 DTO，非 2xx 视为失败并保留在 outbox；不直接序列化 domain 结构。

## 后果

- 兼容性判断必须集中在 `internal/cpa` / `internal/quota` / `internal/omc` / `internal/ollama`，不得扩散到 evaluate/render。
- 端点或文档变化时，先更新 `docs/compatibility-sources.md` 的来源锚点和合成 fixture，再改代码；测试全部使用 httptest/合成契约，不访问真实账号。
- 部署前仍需人工确认：路由、OAuth scopes、账户/项目绑定、token 刷新能力、插件 capability/schema、代理策略、上游端点与 UA 接受情况。源码支持不等于线上成功。
- 任何新增外部依赖都要评估：是否需要新配置、密钥如何注入、失败如何归因、是否会成为新的单点。

## 未决与边界

- README 明确"尚未生产联调"：本 ADR 不声称任何端点已在线上验证。
- v8 normalized 的 scope 未知限制是保守选择，不是临时 bug；放宽前需要真实数据与新的 ADR。
- `CARD_CHARTS_ENABLED` 在 `.env.example` 中仍写 `true`，而代码默认与 compose 默认是 `false`；以代码/compose 为准，文档漂移已记录在 ADR 索引。
