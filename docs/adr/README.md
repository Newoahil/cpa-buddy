# 架构决策记录（ADR）

本目录记录 cpa-buddy 的架构决策及其取舍。

本仓库此前没有 `docs/adr/`。本组 ADR 于 2026-12-23 依据当前代码、`README.md`、`.env.example`、`docker-compose.yml`、`docs/` 下的设计文档，以及已合并的 PR #1、#2、#3 **逆向补齐**。状态统一标为 `Accepted (retrospective)`：它们描述"现在为什么是这样"，不是当时的会议记录，也不代表所有细节都经过线上验证。

## 状态取值

| 状态 | 含义 |
| --- | --- |
| `Proposed` | 提议中，尚未成为实现约束 |
| `Accepted` | 已生效，代码与文档应遵守 |
| `Accepted (retrospective)` | 依据既有实现逆向补齐的已生效决策 |
| `Superseded by ADR-NNNN` | 已被后续 ADR 取代；保留原文供追溯 |
| `Deprecated` | 仍在代码中，但不再推荐，等待移除 |
| `Rejected` | 考虑过但未采用 |

## 编号与模板

- 编号四位递增，文件名 `NNNN-short-kebab-title.md`，标题使用中文。
- 新增 ADR 时复制下面模板，并在本文件索引表中登记；改变既有决策时新增 ADR 并标注 `Supersedes`，不要直接改写历史结论。
- 每个 ADR 至少写清：背景、决策、后果、依据。依据优先指向代码符号或稳定的文档锚点，避免只写行号。

```markdown
# ADR-NNNN: 标题

- 状态：Proposed
- 日期：YYYY-MM-DD
- 范围：架构边界 | 数据流 | 持久化 | 外部依赖 | 部署运行 | 告警策略
- 依据：文件/符号/PR
- 关联：ADR-XXXX

## 背景

## 决策

## 后果

## 未决与边界
```

## 索引

| ADR | 标题 | 范围 | 状态 |
| --- | --- | --- | --- |
| [0001](0001-read-only-sidecar-boundary.md) | 只读 sidecar 边界与单副本/单写者约束 | 架构边界 | Accepted (retrospective) |
| [0002](0002-scheduler-driven-layered-flow.md) | 分层与调度驱动的采集数据流 | 数据流 | Accepted (retrospective) |
| [0003](0003-state-history-and-delivery.md) | 状态、额度历史与至少一次投递 | 持久化 | Accepted (retrospective) |
| [0004](0004-external-dependency-contracts.md) | 外部依赖与兼容契约 | 外部依赖 | Accepted (retrospective) |
| [0005](0005-actionable-alert-policy.md) | 可执行告警策略与 legacy 回退 | 告警策略 | Accepted (retrospective) |
| [0006](0006-omc-quota-source-and-fallback.md) | OMC 额度来源与直接 CPA 回退 | 数据流/外部依赖 | Accepted (retrospective) |
| [0007](0007-deployment-and-runtime-topology.md) | 部署与运行拓扑 | 部署运行 | Accepted (retrospective) |

## 与 OpenWiki 的分工

- **ADR** 记录"为什么这样选"：边界、取舍、被接受的偏差、回退开关。
- **OpenWiki**（`openwiki/`）记录"系统现在如何运作"：代码入口、控制流、数据形状、配置项、操作步骤和测试入口。
- 代码行为变化先更新 OpenWiki；决策变化才新增或取代 ADR。两边互相链接，避免复制整段实现细节。

OpenWiki 由 `.github/workflows/openwiki-update.yml` 定时更新（`openwiki code --update`）。本次治理前仓库没有 `openwiki/` 基线，也没有 `AGENTS.md`；本次已初始化 `openwiki/quickstart.md` 与核心页，OpenWiki 同时生成了 `AGENTS.md`（仅 OpenWiki 说明块）和上述工作流。定时工作流何时首次成功运行仍需在 GitHub 上确认。

## 本仓文档现状与权威顺序

阅读或修改时按以下顺序判断"当前事实"：

1. **代码与测试**：最终事实来源。`go vet ./...`、`go test -race ./...` 必须通过。
2. **`README.md`**：面向使用者的当前行为与配置说明；与代码冲突时以代码为准并修 README。
3. **`docs/adr/`（本目录）**：已接受的架构边界与取舍。
4. **`docs/compatibility-sources.md`**：外部管理 API / 额度端点的来源锚点与冻结 parser 契约。
5. **`docs/alert-noise-plan.md`**：降噪设计。正文状态仍写"待实现"，但功能已由 PR #3 合入；第 8.1 节的三条"已接受偏差"是当前实现的一部分。以该节和代码为准。
6. **`docs/ops-quota-plan.md`**：v2.0 路线图。只有"额度历史"第 1 步已随 PR #1 落地；分档调度、预测、cpamp、审批、审计等仍未实现。不要把它当作现状说明。
7. **`docs/v1.0-delivery-contract.md`**：写于 `9bec082` 的历史交付快照。手动刷新按钮、`master` 分支、全局快速轮询、日报每次必发等描述已被后续提交改变；其中第 7 节的已知缺陷不一定仍然成立，引用前必须对照当前代码。
8. **`docs/card-prototype.html`**：视觉原型，不是接口契约。

## 治理基线缺口

工单要求"按 AGENTS.md 与 ADR-0021 执行"，治理前仓库中：

- 没有 `AGENTS.md`；本次 OpenWiki 初始化只生成了其中的 OpenWiki 说明块，尚无完整的代理协作/验证约定；
- 没有编号为 `ADR-0021` 的文件，也没有任何既有 ADR；
- 没有 `openwiki/` 基线（只有本次生成的定时更新工作流）。

因此本目录先建立**本仓最小 ADR 约定**，并初始化 OpenWiki。若个人仓标准（AGENTS.md / ADR-0021）随后落地，应：

1. 把本组 ADR 映射到标准编号或保留并注明等价关系；
2. 在 AGENTS.md 中写明代理协作、文档记忆与验证命令；
3. 更新本索引与 OpenWiki 的 `quickstart`，避免两套规则并存。
