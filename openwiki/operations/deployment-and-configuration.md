---
type: operations
title: 部署与配置
description: 说明镜像与运行用户、Compose/Dokploy 网络和卷、单副本、环境变量分组与默认值、启动失败策略、HTTP 与日志，以及本地验证命令。
tags: [deployment, configuration, docker, dokploy, operations, health]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-23T09:32:07.096Z
sources:
  - id: openwiki-source-6d4b4e707b8d60b6ccfa3425
    resource: repo://.github/workflows/openwiki-update.yml
  - id: openwiki-source-13f6bab6b4560e8c4cffcaa1
    resource: repo://cmd/cpa-manager/main.go
  - id: openwiki-source-b79fbbd921df689b4bbdc82f
    resource: repo://docker-compose.yml
  - id: openwiki-source-bb1ebe868e35e9e500714501
    resource: repo://Dockerfile
  - id: openwiki-source-a8910515ddd14810ad43f5c1
    resource: repo://internal/config/config.go
  - id: openwiki-source-9d7cf07d4eb3654ca4c49f4f
    resource: repo://internal/logfile/logfile.go
  - id: openwiki-source-6dbe79f2b1613ac94797fd56
    resource: repo://internal/web/web.go
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "claude-code", at: "2026-12-23T09:32:07.096Z" }
---

# 部署与配置

部署取舍见 [ADR-0007](../../docs/adr/0007-deployment-and-runtime-topology.md)。目标环境是 Dokploy 上的单实例 sidecar，配置全部来自环境变量。

## 镜像与运行用户

- 构建阶段 `golang:1.24`，`CGO_ENABLED=0`、`-trimpath`、`-ldflags "-s -w"` 生成静态二进制。
- 运行阶段 `gcr.io/distroless/static-debian12:nonroot`，`USER nonroot:nonroot`（uid/gid 65532）。
- 构建阶段创建 `/data` 并 `chown 65532:65532`，运行阶段 `COPY --chown` 保留；`VOLUME ["/data"]`。
- 程序嵌入 `time/tzdata`，因此 `Asia/Shanghai` 在无 tzdata 的镜像中可解析。
- 许可证与第三方声明在 `/usr/share/licenses/cpa-manager/`。

## Compose / Dokploy

`docker-compose.yml` 的关键约束：

- `restart: unless-stopped`；
- `deploy.replicas: 1`（状态单写 + 飞书长连接集群投递）；
- 状态卷是 named volume `cpa-manager-state:/data`（Dokploy 备份只覆盖 named volume）；
- 同时加入默认网络和外部 `dokploy-network`，通过服务名访问 CPA，管理端口不暴露公网；
- `STATE_PATH=/data/state.json`、`HTTP_ADDR=":8080"` 写死；
- 所有其它配置从环境变量注入，secrets 由 Dokploy secrets 提供。

默认 `CPA_BASE_URL=http://cpa:8317` 只是示例；旧 fork 可能是 `http://cli-proxy-api:8318`，必须在部署环境核实服务名、端口和管理 API 是否启用。

## 配置加载与校验

`internal/config.Load` 从环境读取配置，`validate()` 聚合所有错误；任何非法值都使启动失败（`main` 记录 fatal 并 `exit 1`），不会静默回退默认值。主要校验：

- `CPA_API_VERSION` ∈ auto/v0/v8；`CPA_QUOTA_STRATEGY` ∈ auto/normalized/proxy；`ANTIGRAVITY_QUOTA_PROFILE` ∈ current/legacy；
- `CPA_BASE_URL`、`CPA_MANAGEMENT_KEY` 必填；
- `QUOTA_SOURCE` ∈ cpa/omc；`omc` 时 `OMC_MCP_URL`（绝对 http/https）、`OMC_MCP_KEY` 必填，`OMC_FALLBACK_AFTER >= 1`；
- `POLL_INTERVAL >= 1m`；`FAST_POLL_INTERVAL` 为 0 或 >= 1m；
- `ALERT_MODE` ∈ actionable/legacy；`SUMMARY_TIGHT_REMAINING` 0..100；
- `COOLDOWN_POLL_INTERVAL` 为 0 或 >= 15s；
- 阈值满足 `0 <= notice <= warn <= urgent <= 100`；
- `FEISHU_ENABLED=true` 时 app id/secret/chat id 必填；
- Ollama 账号必须有 name + secure_session，名字不能重复；
- `SUMMARY_TIMES` 每项是 `HH:MM`；
- `QUIET_HOURS` 是 `HH:MM-HH:MM` 或空（空=关闭；首尾相同视为关闭）。

### 关键默认值

| 配置 | 代码默认 | Compose 默认 | 说明 |
| --- | --- | --- | --- |
| `CPA_BASE_URL` | `http://cpa:8317` | 由环境提供 | 示例值，需核实 |
| `CPA_TIMEOUT` | `20s` | `20s` | 单次 HTTP 预算，不含 gate 排队 |
| `CPA_API_VERSION` | `auto` | `auto` | 先 v8，仅 404 降级 v0 |
| `CPA_QUOTA_STRATEGY` | `auto` | `auto` | v8 capability 选择 normalized/proxy |
| `QUOTA_SOURCE` | `cpa` | `cpa` | `omc` 时读 OMC |
| `OMC_FALLBACK_AFTER` | `3` | `3` | 连续失败后回退直连 CPA |
| `POLL_INTERVAL` | `15m` | `15m` | 最小 1m |
| `FAST_POLL_INTERVAL` | `3m` | `3m` | 仅 legacy 模式使用 |
| `QUOTA_THRESHOLD_NOTICE/WARN/URGENT` | `90/95/100` | `80/90/100` | **见下方漂移说明** |
| `STALE_AFTER_FAILURES` | `2` | `2` | 连续失败后 stale |
| `ANOMALY_CONSECUTIVE` | `3` | `3` | 疑似异常阈值 |
| `ANOMALY_WINDOW` | `5m` | `5m` | 请求样本窗口 |
| `ANOMALY_FAILURE_RATE` | `0.2` | `0.2` | 失败率阈值 |
| `ANOMALY_MIN_REQUESTS` | `5` | `5` | 最小样本 |
| `COOLDOWN_POLL_INTERVAL` | `60s` | `60s` | 0 关闭；否则 >=15s |
| `COOLDOWN_ALERT_AFTER` | `30m` | `30m` | 超过 CPA 退避上限才告警 |
| `ALERT_MODE` | `actionable` | `actionable` | `legacy` 回退 |
| `CHANNEL_UNAVAILABLE_AFTER` | `30m` | `30m` | 渠道不可用阈值 |
| `MONITOR_DOWN_AFTER` | `30m` | `30m` | 监控停摆阈值 |
| `OMC_OUTAGE_PENDING_AFTER` | `2h` | `2h` | 只进待处理 |
| `QUIET_HOURS` | `23:00-08:00` | `23:00-08:00` | 空=关闭 |
| `SUMMARY_TIGHT_REMAINING` | `20` | `20` | 汇总紧张阈值 |
| `QUOTA_HISTORY_DIR` | `<STATE_PATH 目录>/history` | `/data/history` | append-only JSONL |
| `QUOTA_HISTORY_RETENTION` | `2160h` | `2160h` | 90 天 |
| `SUMMARY_TIMES` | `10:00,17:00` | `10:00,17:00` | 每日墙钟 |
| `TZ_NAME` | `Asia/Shanghai` | `Asia/Shanghai` | 日界/免打扰时区 |
| `TONE` | `casual` | `casual` | 文案语气 |
| `QUOTA_IGNORED_GROUPS` | `Claude and GPT models` | 同左 | 只在渲染层过滤 |
| `CARD_CHARTS_ENABLED` | `false` | `false` | 图表默认关闭 |
| `STATE_PATH` | `/data/state.json` | `/data/state.json` | 单写者 |
| `HTTP_ADDR` | `:8080` | `:8080` | 状态页/健康检查 |
| `FEISHU_ENABLED` | `false` | `false` | 启用时校验三项必填 |
| `WEBHOOK_URL` | 空 | 空 | 空=不启用 |

`NOTIFY_CPA_PAGE_URL`、`NOTIFY_TITLE`、`NOTIFY_TITLE_<KIND>` 不在 `config.Load` 中，由 `internal/notify/render` 直接读取环境变量。

### 已知文档漂移

- **阈值默认值**：`internal/config/config.go` 的内建默认是 `90/95/100`，而 `README.md`、`.env.example`、`docker-compose.yml` 写的是 `80/90/100`。按 compose 部署时环境变量显式注入 80/90/100，所以实际生效的是 80/90/100；直接运行二进制且不设这些变量时才是 90/95/100。引用"默认值"时必须说明是哪种运行方式。
- **`CARD_CHARTS_ENABLED`**：`.env.example` 写 `true`，代码与 compose 默认 `false`；以代码/compose 为准。
- **`OMC_OUTAGE_PENDING_AFTER` 注释**：`.env.example` 仍写"保留直到 feat/omc-quota-source 合入"，但该功能已合入并接线。
- **`FAST_POLL_INTERVAL` 注释**：`.env.example` 描述为"超过提醒线时改用短间隔"，但 actionable 模式不再使用它；只有 legacy 模式保留。

## 启动、健康与失败

启动顺序：

1. 读取并校验配置；失败 fatal。
2. 对 `STATE_PATH` 目录做写探针；不可写 fatal。
3. 创建 history writer；目录不可建 fatal。
4. 启动 CPA 可达性 watcher：**CPA 不可达不退出**，30s 起、最长 15m 指数退避，401/403 固定 5m，避免触发 CPA 的 IP 封禁。
5. 启动采集循环、summary scheduler、HTTP server；Feishu bot / webhook 可选。

HTTP 面：

| 路径 | 行为 |
| --- | --- |
| `/` | 只读 HTML 状态页；无登录、无写操作 |
| `/api/status` | 白名单 JSON；首轮前返回 `available=false` |
| `/healthz` | 永远 200 + `ok`，只表示进程存活 |

`/healthz` **不是** CPA 可达性或采集就绪探针。要看数据状态，请读 `/api/status` 的 `available`、`degraded`、provider/credential 字段。

日志：

- stdout 始终写 JSON 日志；
- `LOG_DIR` 默认 `<STATE_PATH 目录>/logs`，追加 `cpa-manager.log`，按 `LOG_FILE_MAX_MB`（10）和 `LOG_FILE_KEEP`（10）轮转；
- `LOG_DIR=off` 只写 stdout；
- 日志只含脱敏字段，不含 secrets 或上游原文。

## 本地验证与发布

仓库没有测试 CI，只有 `.github/workflows/openwiki-update.yml`（每日/手动的文档更新）。合并前应在本地或流水线执行：

```sh
go vet ./...
go test -race ./...
CGO_ENABLED=0 go build -mod=readonly -trimpath -o ./bin/cpa-manager ./cmd/cpa-manager
docker build --build-arg REVISION="$(git rev-parse HEAD)" -t cpa-manager:local .
```

镜像发布时应记录 digest、Go 版本和源码 revision；不要把 `unknown` revision 的本机构建当作已绑定源码的正式制品。

## 相关页面

- [快速上手](../quickstart.md)
- [系统架构与边界](../architecture/overview.md)
- [外部依赖与兼容契约](../integrations/external-dependencies.md)
- [告警、汇总与免打扰](alerting.md)
- [ADR-0007：部署与运行拓扑](../../docs/adr/0007-deployment-and-runtime-topology.md)
