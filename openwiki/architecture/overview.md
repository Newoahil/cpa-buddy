---
type: architecture
title: 系统架构与边界
description: 说明 cpa-buddy 作为 CPA 只读 sidecar 的系统上下文、组件职责、依赖方向、单副本/单写者约束和扩展接缝。
tags: [architecture, boundaries, sidecar, read-only, components]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-23T09:54:24.567Z
sources:
  - id: openwiki-source-13f6bab6b4560e8c4cffcaa1
    resource: repo://cmd/cpa-manager/main.go
  - id: openwiki-source-b79fbbd921df689b4bbdc82f
    resource: repo://docker-compose.yml
  - id: openwiki-source-c3d41833016f16adda6e4c78
    resource: repo://docs/adr/0001-read-only-sidecar-boundary.md
  - id: openwiki-source-2557450ce33d036bdbbbab61
    resource: repo://internal/cpa/client.go
  - id: openwiki-source-abf087312c290a2462c6fe67
    resource: repo://internal/domain/ports.go
  - id: openwiki-source-6bf331fbef356296417a2d24
    resource: repo://internal/domain/types.go
  - id: openwiki-source-d1b2d7c8e522ae156faecaae
    resource: repo://internal/notify/feishu/feishu.go
  - id: openwiki-source-25d160048ee9ff00812e1c82
    resource: repo://internal/notify/webhook/webhook.go
  - id: openwiki-source-04df3322ec2dc26efbad1e6f
    resource: repo://internal/state/state.go
  - id: openwiki-source-6dbe79f2b1613ac94797fd56
    resource: repo://internal/web/web.go
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "claude-code", at: "2026-12-23T09:32:07.096Z" }
---

# 系统架构与边界

## 系统上下文

cpa-buddy（仓库名 CPA-Manager，Dokploy 服务名 `cpa-buddy`）是部署在 CLI Proxy API（CPA）旁边的额度观察与通知 sidecar。它读取 CPA 管理的账号额度、CPA 自身的冷却数据和可选的 Ollama Cloud 账户，判断额度风险与凭证健康，向飞书群和/或 webhook 推送告警与汇总，并提供一个只读状态页。

```text
                 ┌────────────── 飞书群 / webhook / 浏览器 ──────────────┐
                 │        告警、汇总、@Bot 查询、只读状态页                 │
                 └───────────────▲───────────────────────────────────────┘
                                 │
┌────────────────────────────────┴──────────────────────────────────────┐
│ cpa-buddy                                                             │
│  collect ──► evaluate ──► policy ──► state/outbox ──► notify/render   │
│     │            ▲                                    │               │
│     │            └──────── state.json ◄───────────────┘               │
│     └── history/*.jsonl                                               │
└───────┬───────────────────────┬───────────────────────┬───────────────┘
        │ 管理 API（只读）        │ 只读 MCP              │ 网页抓取
        ▼                       ▼                       ▼
      CPA (v0/v8)             OMC (quota_list)        Ollama Cloud
        │
        └── 代发额度查询（可能触发 CPA 内部 OAuth 刷新）
```

README 明确写着"尚未生产联调"：源码支持与合成测试不代表所有部署、fork 或上游端点都可用。

## 组件职责

| 包/入口 | 责任 | 关键边界 |
| --- | --- | --- |
| `cmd/cpa-manager` | 组合根：配置、client、store、engine、collectors、app、notifiers、HTTP、scheduler | 配置非法或状态目录不可写时 fatal；CPA 不可达不退出 |
| `internal/collect` | 按 provider 族采集 snapshot；CPA/OMC 回退与 Ollama | 只做 I/O 与失败归类，不判定告警 |
| `internal/cpa` | CPA v0/v8 管理 API、版本协商、退避、凭证列表、额度代发 | 只读；不改凭证状态；不读 usage queue |
| `internal/quota` | 四家供应商额度请求 builder 与 parser | 纯函数，无 IO，不接受 token |
| `internal/omc` | OMC Streamable HTTP MCP 最小客户端 | 只调用 `quota_list`，key 只进 Authorization 头 |
| `internal/ollama` | Ollama Cloud 设置页抓取 | 非官方、易碎；cookie 绝不外泄 |
| `internal/evaluate` | 把 snapshot + 历史 state 变成 Report/Alert | 纯函数，不做 IO，不写日志 |
| `internal/notify/policy` | 推送分类：立即/待处理/丢弃 | 不改变 evaluate 判定 |
| `internal/state` | `state.json` 原子读写、outbox、待处理项、渠道计时 | 单写者；文件不含密钥 |
| `internal/history` | append-only 额度历史 JSONL | 字段顺序冻结；只记成功窗口 |
| `internal/notify/render` | 文本与飞书卡片渲染 | 纯渲染；不泄露 Secrets |
| `internal/notify/feishu` | 飞书长连接、推送、@Bot 查询、卡片回调 | 单副本；只读查询 |
| `internal/notify/webhook` | 通用 webhook 交付 | 白名单 DTO，非 2xx 视为失败 |
| `internal/web` | 只读状态页与 JSON API | 无登录、无写接口、无上游调用 |
| `internal/cooldown` | 限流冷却巡检 | 只读凭证列表；episode 仅在内存 |
| `internal/schedule` | 每日汇总触发 | 固定本地墙钟，不管节假日 |

## 只读边界

cpa-buddy 不调用任何会改变 CPA 状态的接口：不禁停/启用凭证、不刷新 token、不重置额度、不修改配置、不安装插件/probe、不下载原始凭证、不读取会消费记录的 usage queue。状态页是 write-free 的；飞书回调只有 `noop` 和已移除的刷新按钮提示。

唯一的间接副作用是额度查询可能触发 CPA 内部的 OAuth 刷新（不同 CPA 版本/fork 能力不同），插件也可能有自身行为。因此边界表述是"不主动改变 CPA 状态"，而不是"请求零副作用"。

`Disabled=true` 的凭证不采集、不请求、不刷新；`Unavailable=true` 只是 CPA 的运行标记，仍然保留探测，不能被解释为 disabled。

## 单副本与单写者

三个约束共同要求 `replicas: 1`：

1. `state.json` 与 outbox 只允许一个进程写，否则会互相覆盖或重复投递。
2. 飞书长连接是集群投递，不是广播；多副本会让回复和回调随机落到不持有最新报告的实例。
3. 额度历史 writer 不是并发安全的，只由单飞采集循环调用。

水平扩容不是当前架构支持的运维动作。

## 输出投影与密钥边界

- 状态页与 `/api/status` 通过显式白名单 DTO 投影报告；`domain` 结构从不直接序列化，`Credential.AuthIndex` 是 `json:"-"`。
- webhook 同样使用独立的白名单 payload，不直接把 `domain.Message` 发出去。
- 飞书卡片只显示别名/掩码短 ID；`Snapshot.Err`、CPA `status_message`、cookie、token、管理密钥都不渲染、不写入状态文件、不写日志。
- 状态页 `/`、`/api/status`、`/healthz` 没有登录。它们只承载低敏只读数据；任何写操作或敏感数据都需要另建受保护入口。

## 组合根与启动

`main.run` 先加载并校验配置，然后探测 `STATE_PATH` 目录可写（不可写直接 fatal），再装配 client、store、engine、collectors、app、history、notifiers、HTTP server 和 scheduler。CPA 可达性由独立 watcher 探测：不可达时进程以降级状态继续运行并指数退避，避免 `restart:unless-stopped` 循环触发 CPA 的认证失败 IP 封禁。

## 扩展接缝

- **新数据源**：实现 `domain.Collector`，在 `collect.Build` 注册，并在 `app.providersByCollector` 登记 provider。
- **新周期信号**：独立循环 + `enqueueAlerts`，复用 outbox 的至少一次投递。
- **新告警类型**：增加 `domain.AlertKind`，并在 policy 中决定立即/待处理/丢弃，在 render 中补标题与文案。
- **新通知渠道**：实现 `domain.Notifier`，在组合根注册；outbox 按 `Notifier.Name()` 分渠道。
- **新卡片**：在 `internal/notify/render` 新建文件，按 `Message.Kind`/`Message.Actionable` 分支。

## 相关页面

- [采集到通知的关键数据流](data-flow.md)
- [状态、额度历史与投递语义](state-and-delivery.md)
- [外部依赖与兼容契约](../integrations/external-dependencies.md)
- [部署与配置](../operations/deployment-and-configuration.md)
- [ADR-0001：只读 sidecar 边界](../../docs/adr/0001-read-only-sidecar-boundary.md)
