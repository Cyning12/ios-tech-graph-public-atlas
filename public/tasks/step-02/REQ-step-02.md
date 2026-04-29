# REQ-step-02 — 需求文档（架构线 · 主流程静态图谱）

## 0. 元信息

| 项 | 内容 |
|----|------|
| Step ID | 02 |
| 依赖 | Step 01：`DONE-step-01.md`、`VERIFY-step-01.md` 结论区为 **通过**（或人类裁定的 **带缺陷通过** 且本步 REQ 未禁止继续）；真源 `docs/spec/SPEC-iOS-Legacy-00-Overview.md`、`docs/_tech_graph/99_spec.md`、`99_mermaid_protocol.md` |
| 本步主题 | 将 **启动**、**账号/登录**、**支付** 三条主链从「骨架/一节话」扩展为 **可引用、可核查** 的流程文档（**静态推断**，不运行 App） |
| 约束 | **禁止**运行 App / 模拟器 / 真机；**禁止**抓包；**禁止**编造无文件或无法 `rg`/打开佐证的类名、方法名或调用序；**禁止**修改 `Pods/` 内第三方源码（读除外）；**禁止**修改主工程业务源码（`PagodaBuy/PagodaBuy/sources/**/*.m`、`*.mm`、`*.h`） |
| 允许修改/新增路径 | `docs/_tech_graph/10_flow_launch.md`、`docs/_tech_graph/10_flow_account.md`、`docs/_tech_graph/10_flow_payment.md`、`docs/_tech_graph/00_main.md`（**仅**「流程索引」类段落增量，不得改写 SPEC 已锁定的工程事实句）；`docs/tasks/step-02/artifacts/*`；若与 SPEC 工程事实冲突，仅允许新增 `docs/tasks/step-02/artifacts/SPEC-DELTA-step02.md` 记录差异与修订建议（**不直接改** `SPEC-iOS-Legacy-00-Overview.md` 正文） |

## 1. 背景与目标

Step 01 已完成模块全量盘点、亮点与简历矩阵基底；`01_struct.md` 明确 **流程级序列** 留待 `10_flow_*`。本步聚焦 **架构线** 下的三条用户旅程相关 **技术主链**（与 `DONE-step-01.md` §4 建议一致），产出供后续 Step 引用、与 SPEC §C 互补的流程正文：

1. **冷启动与首屏**：从 `main` 到 `RootWindow` / 初始 `rootViewController` 的调用与关键副作用（与 SPEC §C.1 对齐并细化到文件级证据）。
2. **账号与登录**：会话建立、登录态相关管理类型与一键登录等 **有证据的** 入口（不追求覆盖全部业务页面）。
3. **支付**：主 App 内支付相关模块与子工程（如 `AppPayControlEngine`）边界的 **静态** 调用/依赖关系说明。

**非目标**：不在本步重写 `01_struct.md` 主体、不补齐 Step 01「待 Step 02 符号级确认」的全量 common 扫描、不产出新的完整模块清单表（仍以 Step 01 `MODULE-INVENTORY-full.md` 为准）。

## 2. 交付物清单（必须全部满足）

路径相对仓库根：

| ID | 路径 | 说明 |
|----|------|------|
| D1 | `docs/_tech_graph/10_flow_launch.md` | **替换**现有骨架为定稿级正文（见 §3.1） |
| D2 | `docs/_tech_graph/10_flow_account.md` | **新建**（见 §3.2） |
| D3 | `docs/_tech_graph/10_flow_payment.md` | **新建**（见 §3.3） |
| D4 | `docs/tasks/step-02/artifacts/CROSS-REF-SPEC-step02.md` | SPEC 章节锚 ↔ 本步 D1–D3 文件内标题/锚点（见 §3.4） |
| D5 | `docs/tasks/step-02/artifacts/SPEC-DELTA-step02.md` | **条件**：仅当执行中发现与 SPEC **工程或入口链事实** 冲突时 **必须** 新建并逐条列差异；无冲突则 **不** 产生该文件，并在 `DONE-step-02.md` 中写明「未产生 SPEC-DELTA」 |

执行 Agent 另须产出 `DONE-step-02.md`（从 `docs/tasks/step-01/DONE-step-01.template.md` 复制并改名或等价结构），不在上表重复。

**索引更新（必须）**：在 `docs/_tech_graph/00_main.md` 增加固定小节 **「流程文档（Step 02）」**，内含指向 D1–D3 的 Markdown 链接各一行；**不得**删除或改写该文件既有「仓库入口」事实句，仅允许追加小节与必要的状态一句（如「流程子图见下表」）。

## 3. 各交付物内容规格

### 3.1 `10_flow_launch.md`（D1）

须包含：

- **文档头**：一句说明「结论均为 **静态推断**，未运行 App」（与 SPEC 元信息一致）。
- **主序列**：以 **有序列表或表格** 给出从 `main.m` → `AppDelegate` → `PGDCore`（含 `load` 及与启动相关的公开入口）→ `RootWindow` / 首屏 VC 的 **主要步骤**；步骤粒度到 **文件路径 + 符号或方法名**（符号须可在仓库内检索到或引用 SPEC/Step 01 已列证据）。
- **Mermaid**：至少 **1** 个 `flowchart` 或 `sequenceDiagram`，节点数 **不少于 8**、**不多于 40**；节点 ID 与边标注遵循 `docs/_tech_graph/99_mermaid_protocol.md`（含 `calls` / `creates` / `reads` / `depends` / `async` 等之一于边说明或配套表）。
- **证据表**：独立表格「步骤序号 / 叙述 / 证据路径」**不少于 8 行**。
- **分支（可选但推荐）**：若有 `ifdef`、远程通知注册、神策等 **静态可读** 分支，用「条件 / 证据路径 / 说明」表列出；不确定写「未知，待验证」并 **不** 虚构默认分支已执行。

### 3.2 `10_flow_account.md`（D2）

须包含：

- 文档头同 D1（静态推断声明）。
- **范围句**：明确本文件覆盖「登录态、账号管理、与登录强相关的第三方封装入口」中 **已能在仓库内定位到** 的部分；明确 **不** 声称覆盖全部 UI 登录页变体。
- **主序列 + 证据表**：**不少于 6** 个有证据路径的步骤或节点；必须至少出现以下能力域中的 **两类**（每类至少 1 个证据路径）：`sources/module/account`、`sources/module/user`、与一键登录相关的 **有 import 或调用证据的** 源码路径（若仅有 import 未见调用，置信度标 **低** 并说明，与 Step 01 诚实性一致）。
- **Mermaid**：至少 **1** 个图，节点数 **5–35**；遵守 `99_mermaid_protocol.md`。
- **与子工程边界**：若涉及 `ProxyService` / `BusinessProxyBridge`，仅写 **静态** 依赖或桥接文件路径，不运行子工程。

### 3.3 `10_flow_payment.md`（D3）

须包含：

- 文档头同 D1。
- **边界说明**：主 App 内 `AppPayCore`、`zhPay`（或 REQ 执行日磁盘上实际目录名，以 `sources/module/` 为准）与 workspace 中 `AppPayControlEngine` **工程** 的关系：**静态** 描述（pbxproj 依赖、`#import`、桥接头），**不** 要求读完子工程全部源码。
- **主序列 + 证据表**：**不少于 6** 行证据；至少 **2** 行证据来自 `project.pbxproj` 或 workspace 文件（若与子工程链接相关）。
- **Mermaid**：至少 **1** 个图（可为依赖图），节点数 **5–30**。

### 3.4 `CROSS-REF-SPEC-step02.md`（D4）

两列表：`SPEC-iOS-Legacy-00-Overview.md` 章节锚（标题或节号）↔ `D1`/`D2`/`D3` 中 **哪一节或标题** 补充或细化；SPEC 中无对应则写「无」。**至少 6 行**（含「无」行可计行）。

## 4. 验收标准（核查 Agent 据此判定）

1. **存在性与形式**：D1–D4 路径存在；`00_main.md` 含 **「流程文档（Step 02）」** 小节及三链接；D1 非空骨架（须含 Mermaid + 证据表 + 静态声明）。
2. **证据覆盖率**：在 D1–D3 合并统计，「证据表」或图中 **标注了仓库相对路径** 的条目数 **≥ 20**；且 D1–D3 各自证据表（或图注）**均不少于** §3 规定的下限行数/节点数。**必须打回**：任一文缺少要求的 Mermaid 或证据行数下限；或 **≥3** 条证据路径经核查 `Read`/`ls` **不存在**。
3. **诚实性**：无 **无依据** 的「已验证运行时行为」表述（未跑 App 则不得写「运行时已确认」类措辞）；禁止与 Step 01 相同的无依据营销用语（「首创」「业界领先」「自研框架」等）除非代码注释明确。
4. **范围**：未修改业务源码与 `Pods/` 第三方实现、未直接改 SPEC 正文 → 通过项；若仅修正 `docs/` 内错别字允许，须在 `DONE` 声明。
5. **SPEC-DELTA（D5）**：有冲突未记录即改 D1–D3 中工程事实句与 SPEC 矛盾且未产出 D5 → **打回**；无冲突且无 D5 文件 → 不触发本项失败。

## 5. 非目标（本 Step 不做）

- 不运行单元测试/UI 测试；不抓包；不性能剖析。
- 不写 `10_flow_*.md` 以外的完整业务域流程全集（如订单全生命周期、购物车全分支）。
- 不强制读完 `AppPayControlEngine` / `Social` / `ProxyService` 全部源码；不强制补齐 WORKSPACE 表「待读」的 `productName`（执行 Agent 可 **自愿** 静态补读一行并写入 flow 或 DONE，非验收条件）。
- 不更新 `SPEC-iOS-Legacy-00-Overview.md` 正文（仅允许 D5 建议 + D4 交叉引用）。

## 6. 批准

本 REQ 默认 **已批准**；变更范围须更新本文件版本尾注。

---

*版本：2026-04-29 · Step 02 v1.0*
