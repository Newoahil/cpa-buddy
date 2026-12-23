# ADR-0007: 部署与运行拓扑

- 状态：Accepted (retrospective)
- 日期：2026-12-23
- 范围：部署运行
- 依据：`Dockerfile`、`docker-compose.yml`、`.env.example`、`cmd/cpa-manager/main.go`、`internal/config/config.go`、`internal/web/web.go`、`internal/logfile/logfile.go`、`README.md`「部署」
- 关联：ADR-0001、ADR-0004、ADR-0006

## 背景

目标环境是 Dokploy 上的单实例 sidecar，与既有 CPA 服务共享内部网络。运维者需要可重复构建、最小权限运行、状态可持久、日志可追溯，并且配置错误在启动时暴露。

## 决策

1. **构建与镜像。** 多阶段构建：`golang:1.24` 编译静态二进制（`CGO_ENABLED=0`、`-trimpath`、`-ldflags "-s -w"`），运行阶段使用 `gcr.io/distroless/static-debian12:nonroot`。镜像内置 `time/tzdata`，因此 scratch/distroless 也能解析 `Asia/Shanghai`。许可证与第三方声明复制到 `/usr/share/licenses/cpa-manager/`。
2. **非 root 与 `/data`。** 构建阶段创建 `/data` 并 `chown 65532:65532`，运行阶段 `COPY --chown` 保留所有权；`VOLUME ["/data"]`。named volume 首次初始化时继承该所有权，非 root 进程才能写状态与历史。
3. **单副本。** `docker-compose.yml` 固定 `deploy.replicas: 1`，`restart: unless-stopped`；状态文件/outbox 单写者，Feishu 长连接集群投递。禁止水平扩容。
4. **网络。** compose 同时加入默认网络和外部 `dokploy-network`，通过服务名访问 CPA；CPA 管理端口不暴露公网。默认 `CPA_BASE_URL=http://cpa:8317` 只是示例，旧 fork 可能是 `http://cli-proxy-api:8318`，必须按实际部署核实。
5. **配置只来自环境变量。** `internal/config.Load` 读取所有配置并校验；非法值返回错误，`main` 记录 fatal 并 `exit 1`，不会静默回退默认值。密钥（`CPA_MANAGEMENT_KEY`、`OMC_MCP_KEY`、Feishu secret、Ollama cookie）由 Dokploy secrets 注入，不提交仓库、不落盘、不渲染。
6. **启动顺序与失败策略。**
   - 先读配置；失败即退出。
   - 对 `STATE_PATH` 所在目录执行创建/写/删探针；不可写直接 fatal（否则进程会持续运行却每轮保存失败）。
   - 创建 history writer；目录不可建则 fatal。
   - 启动 CPA 可达性 watcher：**不因 CPA 不可达而退出**，避免 `restart:unless-stopped` 循环触发 CPA 的认证失败 IP 封禁；watcher 以 30s 起、最长 15m 指数退避，401/403 固定 5m。
   - 启动采集循环、汇总 scheduler、HTTP server；Feishu bot 与 webhook 可选，未配置不影响 watcher。
7. **HTTP 面。** `HTTP_ADDR=:8080`，路由 `/`（只读 HTML）、`/api/status`（白名单 JSON）、`/healthz`（纯文本 `ok`）。没有登录、没有写接口。`/healthz` 只表示进程存活，**不表示 CPA 可达或采集成功**；就绪/健康要看 `/api/status` 的 `available`/`degraded` 与报告内容。
8. **日志。** 始终写 stdout（JSON），并按 `LOG_DIR`（默认 `<STATE_PATH 目录>/logs`）额外写 `cpa-manager.log`，按 `LOG_FILE_MAX_MB`（10）和 `LOG_FILE_KEEP`（10）轮转；`LOG_DIR=off` 关闭。日志只包含脱敏字段。
9. **定时汇总。** `schedule.Scheduler` 按 `TZ_NAME` 的本地墙钟在 `SUMMARY_TIMES`（默认 `10:00,17:00`）触发，周末与节假日也触发；是否真正发送由告警策略决定（ADR-0005）。

## 后果

- 改配置必须重新部署/重启；没有运行时配置热加载。
- 备份必须覆盖 `/data` named volume（`state.json`、`history/`、`logs/`）；volume 丢失意味着重复告警、待处理项与历史丢失。
- 单副本意味着更新期间有短暂中断；滚动/蓝绿部署不适用。
- `/healthz` 不能用作上游就绪探针；把它接到 CPA 可用性告警会产生假阳性。
- 镜像中的基础镜像标签会变化；发布时应记录 digest、Go 版本与源码 revision，不能把 `unknown` revision 当作已绑定源码的正式制品。

## 未决与边界

- 仓库当前只有 `.github/workflows/openwiki-update.yml`（文档更新），**没有测试 CI**。合并前的验证仍依赖本地/流水线执行 `go vet ./...` 与 `go test -race ./...`。
- `docs/ops-quota-plan.md` 计划中的 `cpa-buddy-dev` 环境、独立飞书应用、审计与升级 agent 均未部署；本 ADR 只描述当前单服务拓扑。
- `.env.example` 中 `CARD_CHARTS_ENABLED=true` 与代码/compose 默认 `false` 不一致；以代码与 compose 为准，属于待修的文档漂移。
