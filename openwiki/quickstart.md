---
type: guide
title: 快速上手
description: 为维护者提供仓库定位、核心术语、构建与测试命令，以及按任务路由到架构、数据流、集成、部署和告警专题页的入口。
tags: [quickstart, onboarding, build, test, navigation]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-23T09:32:07.096Z
sources:
  - id: openwiki-source-6d4b4e707b8d60b6ccfa3425
    resource: repo://.github/workflows/openwiki-update.yml
  - id: openwiki-source-13f6bab6b4560e8c4cffcaa1
    resource: repo://cmd/cpa-manager/main.go
  - id: openwiki-source-ad966d6b0a022a609a8c370f
    resource: repo://docs/adr/README.md
  - id: openwiki-source-9b6543778c749193cbe3b2ed
    resource: repo://docs/alert-noise-plan.md
  - id: openwiki-source-0db889e1fdd0048e75124160
    resource: repo://docs/ops-quota-plan.md
  - id: openwiki-source-7bd911fdd3026b7b031a01e3
    resource: repo://go.mod
  - id: openwiki-source-9039aaf01cd17f7275c9874a
    resource: repo://internal/history/history.go
  - id: openwiki-source-a05802a8fc4b6929eef4d8bf
    resource: repo://internal/notify/policy/policy.go
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "claude-code", at: "2026-12-23T09:32:07.096Z" }
---

# 快速上手

cpa-buddy（仓库名 CPA-Manager）是一个 Go 1.24 编写的 CPA 额度观察与通知 sidecar：读取 CPA 管理的账号额度、冷却数据和可选 Ollama Cloud 账户，判断风险与健康状态，向飞书/webhook 推送告警和汇总，并提供只读状态页。入口是 `cmd/cpa-manager`。

> README 明确标注**尚未生产联调**。源码支持与合成测试不等于所有 fork、版本或上游端点在线可用。

## 按任务找页面

| 你要做什么 | 先读 |
| --- | --- |
| 理解系统边界、组件职责、为什么单副本 | [系统架构与边界](architecture/overview.md) |
| 跟踪一轮采集如何变成告警 | [采集到通知的关键数据流](architecture/data-flow.md) |
| 修改 state.json / outbox / 额度历史 | [状态、额度历史与投递语义](architecture/state-and-delivery.md) |
| 接入或排查 CPA、OMC、Ollama、飞书、webhook | [外部依赖与兼容契约](integrations/external-dependencies.md) |
| 部署、改环境变量、看健康与日志 | [部署与配置](operations/deployment-and-configuration.md) |
| 调整推送规则、免打扰、汇总 | [告警、汇总与免打扰](operations/alerting.md) |
| 查某项架构决策的理由与偏差 | [ADR 索引](../docs/adr/README.md) |

## 核心术语

| 术语 | 含义 |
| --- | --- |
| CPA | CLI Proxy API，被监控的代理服务；cpa-buddy 通过其 v0/v8 管理 API 读取数据 |
| OMC | Oh My CPA；`QUOTA_SOURCE=omc` 时 cpa-buddy 从它的只读 MCP 读取已采集额度 |
| snapshot | 一个凭证一次采集的结果，含 `Windows`、`OK`、`Failure`、`Err` |
| window / scope | 额度窗口及其适用范围（账号/模型/分组/未知）；模型级用尽不等于账号不可用 |
| `Credential.Key` | 由 provider + auth_index 派生的 opaque 身份，持久化与去重都用它；`auth_index` 本身不落盘 |
| Report | 一轮评估后的完整视图；查询面只读它，不再打上游 |
| pending item | 结构化"需要人处理"的记录，随汇总展示，解决后自动关闭 |
| actionable / legacy | 默认的降噪推送模式 / 行为等价的回退开关 |
| bootstrap | 首次评估发送的部署成功确认 |

## 构建与验证

```sh
go mod download
go vet ./...
go test -race ./...
CGO_ENABLED=0 go build -mod=readonly -trimpath -o ./bin/cpa-manager ./cmd/cpa-manager
```

- 仓库**没有测试 CI**；只有 `.github/workflows/openwiki-update.yml` 每天/手动更新 OpenWiki。合并前必须自己跑 `go vet` 与 `go test -race`。
- 测试全部使用合成 fixture / `httptest`，不需要真实账号或线上服务。
- 卡片预览：`GALLERY_OUT=/tmp/cards.html go test ./internal/notify/render -run TestCardGallery`。
- 镜像：`docker build --build-arg REVISION="$(git rev-parse HEAD)" -t cpa-manager:local .`。

## 源码地图

| 目录 | 内容 |
| --- | --- |
| `cmd/cpa-manager` | 组合根：配置、装配、启动、CPA 可达性 watcher |
| `internal/collect` | CPA / OMC(+回退) / Ollama collectors |
| `internal/cpa` | v0/v8 管理 API、协商、退避、凭证列表、额度代发 |
| `internal/quota` | 四家供应商额度请求 builder 与 parser（纯函数） |
| `internal/omc` | OMC 只读 MCP 客户端 |
| `internal/ollama` | Ollama 网页抓取 |
| `internal/evaluate` | 额度/凭证/新鲜度判定，输出 Report + Alerts |
| `internal/notify/policy` | 立即推送 / 待处理 / 丢弃分类 |
| `internal/state` | `state.json`、outbox、待处理项、渠道计时 |
| `internal/history` | 额度历史 JSONL |
| `internal/notify/render` | 文本与飞书卡片渲染 |
| `internal/notify/feishu` / `webhook` | 通知渠道 |
| `internal/web` | 只读状态页与 JSON API |
| `internal/cooldown` | 限流冷却巡检 |
| `internal/schedule` | 每日汇总触发 |
| `internal/calendar` | 中国工作日/节假日上下文 |
| `docs/adr` | 架构决策记录（本仓 2026-12-23 逆向补齐） |
| `openwiki` | 本知识库；由 MCP 生命周期与定时工作流维护 |

## 文档可信度

- `README.md`：当前用户可见行为与部署说明。
- `docs/adr/`：已接受的决策与取舍。
- `docs/compatibility-sources.md`：外部契约的来源锚点。
- `docs/alert-noise-plan.md`：正文状态"待实现"已过时，功能由 PR #3 合入；以代码与第 8.1 节为准。
- `docs/ops-quota-plan.md`：v2.0 路线图；只有额度历史第 1 步已实现，分档调度、预测、cpamp、审批、审计均未实现。
- `docs/v1.0-delivery-contract.md`：`9bec082` 的历史快照；手动刷新按钮、`master` 分支、每次必发日报等描述已被后续提交改变。

## 修改后的最小检查

1. 改代码：至少跑 `gofmt`、`go vet ./...`、`go test -race ./...`。
2. 改决策/边界：新增或取代 `docs/adr/` 中的 ADR，并更新索引。
3. 改系统行为：更新对应 OpenWiki 页面；如果改了公开接口或数据形状，同时更新 `README.md` / `docs/compatibility-sources.md`。
4. 不要把 `state.json` 的字段语义、`history` 的字段顺序、`app.go` 的锁顺序当作可随意重构的实现细节。

## 相关页面

- [系统架构与边界](architecture/overview.md)
- [采集到通知的关键数据流](architecture/data-flow.md)
- [部署与配置](operations/deployment-and-configuration.md)
- [告警、汇总与免打扰](operations/alerting.md)
- [ADR 索引](../docs/adr/README.md)
