---
type: integration
title: 外部依赖与兼容契约
description: 汇总 CPA v0/v8 管理 API、四家供应商额度端点、OMC 只读 MCP、Ollama 网页抓取、飞书和 webhook 的契约、失败归因、退避与密钥边界。
tags: [integration, cpa, quota, omc, ollama, feishu, webhook, compatibility]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-23T09:32:07.096Z
sources:
  - id: openwiki-source-2b78a5f1f029725c7fdb0da0
    resource: repo://internal/cpa/capabilities.go
  - id: openwiki-source-2557450ce33d036bdbbbab61
    resource: repo://internal/cpa/client.go
  - id: openwiki-source-a2be9b2b19de6d7b6846bd62
    resource: repo://internal/cpa/credentials.go
  - id: openwiki-source-17fba39d446a69cb954c9dcb
    resource: repo://internal/cpa/overrides.go
  - id: openwiki-source-d1b2d7c8e522ae156faecaae
    resource: repo://internal/notify/feishu/feishu.go
  - id: openwiki-source-9029c25a26cd082f3adac2c0
    resource: repo://internal/notify/feishu/handler.go
  - id: openwiki-source-25d160048ee9ff00812e1c82
    resource: repo://internal/notify/webhook/webhook.go
  - id: openwiki-source-0295b7dfd63ab3825c04bba1
    resource: repo://internal/ollama/client.go
  - id: openwiki-source-ac1459a06e4cf01b352e927f
    resource: repo://internal/omc/omc.go
  - id: openwiki-source-fb51359bb8215aedb533b013
    resource: repo://internal/quota/quota.go
generated: { by: "claude-code", at: "2026-12-23T09:32:07.096Z" }
---

# 外部依赖与兼容契约

本文描述 cpa-buddy 依赖的外部系统、代码入口和失败语义。决策取舍见 [ADR-0004](../../docs/adr/0004-external-dependency-contracts.md)；来源锚点以 `docs/compatibility-sources.md` 为准。

> 本仓库明确标注**尚未生产联调**。所有测试均使用合成 fixture / `httptest`，不访问真实账号；源码支持不等于线上可用性保证。

## CPA 管理 API

| 传输 | 凭证列表 | 通用上游代理 |
| --- | --- | --- |
| 旧 fork / v0 | `GET /v0/management/auth-files` | `POST /v0/management/api-call` |
| 官方 v8 | `GET /v8/management/credentials?page=1&page_size=100` | `POST /v8/management/requests/api-call` |

### 版本协商

- `CPA_API_VERSION` 可为 `auto`、`v0`、`v8`。
- `auto` 先按 v8 请求凭证列表；**只有 v8 返回 404** 才尝试 v0。401/403、超时、429、5xx、HTML、缺失/null `files` 都不降级。
- 显式 `v0`/`v8` 不探测另一版本。
- v8 列表最多 1000 页、每页最多 100 条；检查重复页、重复 handle、分页序号/总数一致性。v0 单次读取。
- 空 `files` 是合法结果；`files:[{}]` 或身份字段类型错误不会锁定版本。任一步失败都不发布半份凭证上下文。

### 串行 gate、flight 与退避

- 所有管理 HTTP 请求共用一个串行 gate，等待上限 30 秒；`CPA_TIMEOUT` 只约束单次 HTTP，不包含 gate 排队。
- list 与 capability 共享 flight，各有固定 5 分钟整体上限（含排队、版本协商、分页）。
- **仅管理鉴权 401/403** 使用全局负缓存，至少退避 5 分钟；list/capability 的连接错误、429、5xx 各自从 30 秒指数退避到最多 15 分钟，不短路 quota/proxy。
- 调用者 context 取消/截止不写入任何负缓存。
- capability 成功与失败都按本次凭证列表 generation 缓存；下一次成功 List 使其失效，失败 List 不失效。

### 额度策略

- `CPA_QUOTA_STRATEGY=auto`：
  - v0 一律走管理代理；
  - v8 先读 `GET /v8/management/credentials/quota/providers`，结合凭证的 `supports_quota`/`quota_probe`/`quota_provider` 元数据，选择 `normalized`；确认无实现时才预先选择 provider `proxy`。
- `normalized` 调用 `POST /v8/management/credentials/quota/fetch`；`proxy` 调用 `/requests/api-call`（v8）或 `/api-call`（v0）。
- 能力查询不可用或结构错误会显式报告，用户可强制 `proxy` 排障。
- 一次 normalized 501/502 不会触发代理重试或切回 v0。

### 失败归因

- 外层管理 200 不代表上游成功：代理响应必须解包 `status_code`、`header` 和字符串 `body`，再按**上游**状态解析。
- 上游 401 → `FailureAuth`（凭证拒绝）；403 → transport（权限原因未知，不判失效）；429/408/5xx/超时/网络 → transport；解析问题 → parse；能力不支持 → unsupported。
- 零是有效测量；缺失/null 不是零；越界 fraction 不截断为耗尽。
- 错误信息不含响应体摘录；`snap.Code` 只放状态码或可展示的 CPA 错误标识。

## 四家供应商的额度端点

`internal/quota` 是纯 builder/parser：只依赖标准库和 `internal/domain`，不做网络或文件 IO，不接受 token；只有 Authorization 头允许出现 `Bearer $TOKEN$`。缺少/冲突的 account/project 上下文返回 `ErrMissingContext`，未知 provider/profile 返回 `ErrUnsupported`。

| Provider | 固定请求 | 关键 schema |
| --- | --- | --- |
| Codex | GET `https://chatgpt.com/backend-api/wham/usage`，需要 `Chatgpt-Account-Id` 与固定 UA | `rate_limit.primary_window` 必需，`used_percent` 0..100 |
| Claude | GET `https://api.anthropic.com/api/oauth/usage`，`anthropic-beta: oauth-2025-04-20` | 已知命名窗口的 `utilization`；Fable/Fable 5 `weekly_scoped` 的 `percent` |
| Gemini CLI | POST `https://cloudcode-pa.googleapis.com/v1internal:retrieveUserQuota`，JSON `{project}` | `buckets[].modelId/tokenType/remainingFraction/resetTime` |
| Antigravity current | POST `https://daily-cloudcode-pa.googleapis.com/v1internal:retrieveUserQuotaSummary`，JSON `{project}` | `groups[].buckets[].remainingFraction/resetTime` |
| Antigravity legacy | POST `https://daily-cloudcode-pa.googleapis.com/v1internal:fetchAvailableModels`，JSON `{project}` | `models[id].quotaInfo.remainingFraction/resetTime` |

上下文来源与安全规则：

- Codex account ID 来自凭证列表的 sanitized claims（`id_token.chatgpt_account_id` 或明确等价的元数据字段），绝不下载原始凭证。
- Gemini CLI 需要 `project_id`，或已核实的旧版 `account` 末尾 `email (project)` 格式；Antigravity 需要显式 project 元数据或 `CPA_CONTEXT_OVERRIDES_JSON`。
- 覆盖 Key 必须是已存在、可寻址账号的唯一 opaque Key；值只允许非空 `account_id`/`project_id`，拒绝未知字段、重复 JSON key、控制字符与 `$TOKEN$`。
- 旧版 Google OAuth 只在 v0 列表且 `account_type=oauth` 时把 `gemini` 归一为 `gemini-cli`；`api_key` 或缺少 OAuth 标记不改分类。
- 这些额度端点是私有/非官方上游协议，前端锚点可能变化；源码支持不构成兼容性承诺。

## OMC 只读 MCP

`internal/omc` 是 Streamable HTTP MCP 的最小客户端：

- JSON-RPC over HTTP POST：`initialize` → `notifications/initialized` → `tools/call`。
- `Accept: application/json, text/event-stream`；Bearer 只读 key 只放 Authorization 头。
- 协议版本 `2025-03-26`；客户端缓存协商版本，`tools/call` 失败后重置，下次重新 initialize。
- 优先解析 `result.structuredContent`，缺失时回退 `content[0].text` 的 JSON；处理 JSON-RPC error 与 `isError`。
- 只调用 `quota_list`；响应体上限 8 MiB，错误文本最多 200 字符。
- 空 items + nil error 是"OMC 没有可报告数据"，不是调用失败。

来源切换、身份关联与回退见 [ADR-0006](../../docs/adr/0006-omc-quota-source-and-fallback.md)。

## Ollama 网页抓取

- 非官方集成：请求 `https://ollama.com/settings`，带 `__Secure-session` cookie，解析 5h/7d 窗口。
- 只在显式配置 `OLLAMA_ACCOUNTS_JSON` 时启用；未配置时完全不访问 Ollama。
- 任何 HTML 改版都可能静默破坏 parser；失败降级为不可用 snapshot，不猜数字。
- cookie 是高价值密钥：不日志、不渲染、不写入 snapshot/state。
- parser 改编自第三方项目，许可与来源见 `THIRD_PARTY_NOTICES.md` 与 `internal/ollama` 包注释。

## 飞书

- 自建应用 + 长连接，无需公网回调 URL；出站消息发到 `FEISHU_CHAT_ID`。
- 单应用最多 50 条并发长连接，且事件是**集群投递**（只投给其中一个连接），因此必须单副本。
- 完整卡片被飞书拒绝时，自动改发简版卡（无 chart、无 `collapsible_panel`、无 `table`）。
- `@Bot` 群聊需 @，私聊不需要；只读查询，读 `LastReport`，没有手动刷新。
- 卡片回调只识别 `noop` 和已移除的 `refresh_quota`（提示按钮已移除）；没有写操作。
- 任何群成员都能查询；没有本地权限校验。将来加写操作前必须先补授权模型。

## Webhook

- 向固定 URL `POST` 白名单 JSON，不直接序列化 `domain.Message`。
- 非 2xx 视为失败；告警留在 outbox 等下一轮重试，摘要直接发送不重试。
- payload 只包含标题、kind、正文、生成时间、degraded/notes、provider 摘要和告警摘要；不包含 snapshot、Credential 内部字段或 `Err` 原文。

## 密钥边界

| 密钥 | 位置 | 规则 |
| --- | --- | --- |
| `CPA_MANAGEMENT_KEY` | 环境变量 | 只进 Authorization；不日志、不渲染、不落盘 |
| `OMC_MCP_KEY` | 环境变量 | 只进 Authorization；错误只报设置名 |
| `FEISHU_APP_SECRET` | 环境变量 | 只用于 SDK；不渲染 |
| Ollama `__Secure-session` | 环境变量 | 只进请求头；不进入 snapshot/state/日志 |
| 凭证 `auth_index` | CPA 列表 | 只作内部传输字段；`Credential.Key` 是 hash 后的 opaque 值 |

## 验证与测试

- 单元/契约测试全部使用 `httptest` 和合成 fixture；没有真实账号或线上请求。
- `internal/quota`、`internal/cpa`、`internal/omc`、`internal/ollama` 各自有 parser/transport 测试；ISO/scope/override 还有专门的回归测试。
- 调试卡片：`GALLERY_OUT=<文件> go test ./internal/notify/render -run TestCardGallery` 生成 HTML 预览。
- 回归入口：`go vet ./...`、`go test -race ./...`。

## 相关页面

- [采集到通知的关键数据流](../architecture/data-flow.md)
- [状态、额度历史与投递语义](../architecture/state-and-delivery.md)
- [部署与配置](../operations/deployment-and-configuration.md)
- [告警、汇总与免打扰](../operations/alerting.md)
- [ADR-0004：外部依赖与兼容契约](../../docs/adr/0004-external-dependency-contracts.md)
