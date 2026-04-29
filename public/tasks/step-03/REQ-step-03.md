# REQ-step-03 — 需求文档（技术亮点线 + 简历素材线 · 与 Step 02 衔接）

## 0. 元信息

| 项 | 内容 |
|----|------|
| Step ID | 03 |
| 依赖 | Step 02：`docs/tasks/step-02/DONE-step-02.md`、`docs/tasks/step-02/VERIFY-step-02.md` 结论区为 **通过**；真源 `docs/spec/SPEC-iOS-Legacy-00-Overview.md`、`docs/_tech_graph/99_spec.md` |
| 本步主题 | 将 Step 01 的亮点/简历基底，与 Step 02 三条流程文档证据合并，形成 **可对外复用** 的技术证据包 |
| 约束 | **禁止**运行 App / 模拟器 / 真机；**禁止**抓包；**禁止**编造无路径证据的结论；**禁止**修改 `Pods/` 第三方源码；**禁止**修改业务源码（`PagodaBuy/PagodaBuy/sources/**/*.m`、`*.mm`、`*.h`） |
| 允许修改/新增路径 | `docs/tasks/step-03/**`、`docs/tasks/step-03/artifacts/**`；允许对 `docs/_tech_graph/00_main.md` **仅追加**「Step 03 证据索引」小节（不得改写既有工程事实句）；若发现与 SPEC 冲突，仅允许新增 `docs/tasks/step-03/artifacts/SPEC-DELTA-step03.md` 记录差异（不直接改 SPEC 正文） |

## 1. 背景与目标

Step 02 已交付三条流程文档（启动 / 账号 / 支付）并通过核查，当前缺口是：  
- 技术亮点材料尚未系统吸收 Step 02 新增流程证据；  
- 简历素材矩阵仍以 Step 01 基底为主，缺少「流程级链路」的可复用描述；  
- 尚未形成一份面向后续对外整理的统一证据索引。

本步目标是在 **纯静态证据** 前提下，完成「亮点升级 + 简历矩阵升级 + 证据索引」三件套，且所有新增描述都能回溯到仓库路径。

## 2. 交付物清单（必须全部满足）

路径相对仓库根：

| ID | 路径 | 说明 |
|----|------|------|
| D1 | `docs/tasks/step-03/artifacts/TECH-HIGHLIGHTS-step03.md` | 基于 Step 01 亮点表升级，强制引入 Step 02 流程证据（见 §3.1） |
| D2 | `docs/tasks/step-03/artifacts/RESUME-EVIDENCE-MATRIX-step03.md` | 升级版简历素材矩阵（见 §3.2） |
| D3 | `docs/tasks/step-03/artifacts/FLOW-TO-HIGHLIGHT-MAP-step03.md` | Step 02 流程证据到亮点/关键词的映射表（见 §3.3） |
| D4 | `docs/tasks/step-03/artifacts/CROSS-REF-SPEC-step03.md` | SPEC 锚点与 D1–D3 的对应关系（见 §3.4） |
| D5 | `docs/tasks/step-03/artifacts/SPEC-DELTA-step03.md` | 条件产出：发现工程事实冲突时必须生成（见 §3.5） |

执行 Agent 另须产出 `docs/tasks/step-03/DONE-step-03.md`（结构可沿用既有 DONE 模板），不在上表重复。

**索引更新（必须）**：在 `docs/_tech_graph/00_main.md` 追加固定小节 **「Step 03 证据索引」**，包含 D1–D3 的 Markdown 链接；仅允许追加，不得改写原有章节事实。

## 3. 各交付物内容规格

### 3.1 `TECH-HIGHLIGHTS-step03.md`（D1）

必须包含：

- 文档头声明：`结论均为静态推断，未运行 App`。
- 表格字段固定为：  
  `亮点陈述（客观） | 分类 | 证据类型 | 证据路径 | 与 Step 02 流程关联 | 置信度(高/中/低) | 备注`
- 数据行不少于 **20** 行。
- 其中不少于 **8** 行必须直接引用 Step 02 三份流程文档中的证据路径（路径仍需回指源码或工程文件）。
- 若某条仅有 import 无调用链，置信度必须标 `低` 并写明原因。

### 3.2 `RESUME-EVIDENCE-MATRIX-step03.md`（D2）

表头固定：

`关键词（英文或中英） | 能力域 | 证据路径（1–3 个） | 一句话事实（≤50 字） | 对外表述级别 | 对应流程链路 | 备注`

要求：

- 数据行不少于 **30** 行。
- 至少覆盖以下能力域中的 **4 类**：架构设计、模块解耦、支付链路、账号链路、工程化、稳定性/风险意识。
- 不允许出现无证据路径的数据行。
- 涉及密钥、ID、内部地址等敏感信息的行，`对外表述级别` 必须为 `需负责人确认`。

### 3.3 `FLOW-TO-HIGHLIGHT-MAP-step03.md`（D3）

要求：

- 表头固定：  
  `流程文档节/标题 | 流程证据路径 | 归纳亮点 | 可复用关键词 | 对应 D1 行号或锚点 | 对应 D2 行号或锚点`
- 数据行不少于 **12** 行。
- 三个流程文档均需覆盖（`10_flow_launch.md`、`10_flow_account.md`、`10_flow_payment.md` 各至少 3 行）。
- 允许写「未知，待验证」，但不得把未知写成已验证事实。

### 3.4 `CROSS-REF-SPEC-step03.md`（D4）

两列表：`SPEC-iOS-Legacy-00-Overview.md` 章节锚 ↔ D1/D2/D3 的补充位置。  
至少 **8** 行（可包含「无」对应行）。

### 3.5 `SPEC-DELTA-step03.md`（D5，条件）

仅当 D1–D3 中出现与 SPEC 工程事实冲突时生成，表头建议：

`SPEC 原文锚点 | 当前静态证据路径 | 差异说明 | 建议修订句`

若无冲突：不生成该文件，并在 `DONE-step-03.md` 明确写「未产生 SPEC-DELTA-step03」。

## 4. 验收标准（核查 Agent 据此判定）

1. **存在性**：D1–D4 存在；`00_main.md` 存在「Step 03 证据索引」小节与 D1–D3 链接。  
2. **数量与覆盖**：D1 ≥20 行、D2 ≥30 行、D3 ≥12 行；D3 覆盖三条流程文档。  
3. **证据真实性**：核查 Agent 随机抽查 D1–D3 共 10 条路径，若 **≥3** 条不存在或与叙述明显矛盾 → 打回。  
4. **诚实性**：不得出现「运行时已确认」「真机验证通过」等未执行行为描述；不得出现无证据营销用语。  
5. **范围**：不得修改业务源码、`Pods/` 第三方实现、SPEC 正文；仅允许文档范围内变更。  
6. **Delta 规则**：存在事实冲突但未产出 D5 → 打回；无冲突且无 D5 → 通过本项。

## 5. 非目标（本 Step 不做）

- 不新增业务流程图正文（`10_flow_*.md` 的主体本步不重写）。
- 不运行任何构建、单测、UI 测试、抓包验证。
- 不做简历终稿润色（本步仅产出证据级素材）。
- 不直接修改 `docs/spec/SPEC-iOS-Legacy-00-Overview.md` 正文。

## 6. 批准

本 REQ 默认已批准；若需调整范围，由规划 Agent 更新版本尾注。

---

*版本：2026-04-29 · Step 03 v1.0*
