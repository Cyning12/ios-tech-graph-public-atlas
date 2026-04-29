# REQ-step-01 — 需求文档（三条并行线 · 第一步）

## 0. 元信息

| 项 | 内容 |
|----|------|
| Step ID | 01 |
| 依赖真源 | `docs/spec/SPEC-iOS-Legacy-00-Overview.md`、`docs/_tech_graph/99_spec.md` |
| 约束 | **禁止**运行 App / 模拟器 / 真机；**禁止**抓包；**禁止**编造无文件支撑的类名或 API；**禁止**修改 `Pods/` 内第三方源码（读除外） |
| 允许修改/新增路径 | `docs/_tech_graph/01_struct.md`、`docs/tasks/step-01/artifacts/*`；**若**发现 SPEC 与工程严重冲突，仅允许在 `artifacts/SPEC-DELTA-step01.md` 记录差异并提出 SPEC 修订建议（**不直接改** `SPEC-iOS-Legacy-00-Overview.md`，留给专门文档步） |

## 1. 背景与目标

「三条并行线」指：

1. **架构线**：把客户端分层、多工程、模块边界与代表类型 **静态缕清**，为后续 `10_flow_*` 与更大 Mermaid 图谱提供可引用事实。
2. **技术亮点线**：从工程与代码中提炼 **可证实** 的技术点（栈、模式、集成复杂度），为对外表述提供证据链。
3. **简历素材线**：建立 **证据矩阵**（关键词 ↔ 路径 ↔ 一句话 ↔ 可对外级别），为最终简历 bullet 提供唯一素材源。

本 Step 的 **第一步** 交付物是上述三条在本轮内的 **完整基底文档**（不要求快，要求 **全、准**）。

## 2. 交付物清单（必须全部存在）

以下路径相对于仓库根：

| ID | 路径 | 说明 |
|----|------|------|
| D1 | `docs/_tech_graph/01_struct.md` | **替换或大幅扩充**现有骨架：须含下文第 3 节结构化内容 |
| D2 | `docs/tasks/step-01/artifacts/MODULE-INVENTORY-full.md` | 模块全量清单（见 3.1） |
| D3 | `docs/tasks/step-01/artifacts/TECH-HIGHLIGHTS-step01.md` | 技术亮点证据表（见 3.2） |
| D4 | `docs/tasks/step-01/artifacts/RESUME-EVIDENCE-MATRIX-step01.md` | 简历素材矩阵（见 3.3） |
| D5 | `docs/tasks/step-01/artifacts/CROSS-REF-SPEC-step01.md` | SPEC 章节 ↔ 本步产出对照表（见 3.4） |
| D6 | `docs/tasks/step-01/artifacts/WORKSPACE-OFFWORKSPACE-step01.md` | Workspace 内工程 vs 磁盘未纳入工程（见 3.5） |

执行 Agent 另须产出 `DONE-step-01.md`（从模板复制），不在上表重复。

## 3. 各交付物内容规格

### 3.1 `MODULE-INVENTORY-full.md`（架构线 · 全量）

必须覆盖以下 **树级**，且 **每一叶子目录** 至少一行；若目录为空或仅资源，写明「空 / 仅资源」并列出证据（`ls` 或工具输出不必贴全文，但须说明核验方式）。

1. `PagodaBuy/PagodaBuy/sources/` 下 **全部一级子目录**（`appframework`、`common`、`config`、`localFiles`、`module`、`UI`）。
2. `PagodaBuy/PagodaBuy/sources/module/` 下 **全部一级子目录**（与当前磁盘一致；若执行时发现与 SPEC 列表不一致，**以磁盘为准** 并写入 `SPEC-DELTA`）。
3. 对 `sources/common/` 下 **再展开一级**（若子目录过多，至少列出所有直接子项名称；每个子项 1 行职责 + 1–3 个代表文件路径）。

**每行表格字段**（Markdown 表）：

| 相对路径 | 类型(dir/file) | 职责简述（≤40 字） | 代表符号或文件名 | 证据（路径） |

**代表符号**：须为仓库内 **可 grep 到的** 类名或主要 `.m` 文件名；不确定则写「待 Step 02 符号级确认」并仍给路径证据。

### 3.2 `TECH-HIGHLIGHTS-step01.md`（技术亮点线）

按 **分类** 分章，每章内表格式。至少包含以下分类（无证据则写「本仓未体现」并 **不** 硬写亮点）：

- 语言与混编（ObjC / Swift / mm / Bridging）
- 依赖管理（CocoaPods、子工程、Vendor / `lib` / `FRAMEWORK_SEARCH_PATHS`）
- 应用结构（单 Scene、AppDelegate、Window、导航根）
- 模块化与解耦（如 `PGDCore`、inject、router、message dispatch——**仅写能指到文件与符号的**）
- 网络、存储、配置、日志、推送、埋点、地图/定位等 **横切**（每条须路径）
- 扩展能力（Notification Service Extension、多 target）
- 构建与脚本（如 `[CP]`、Bugly dSYM 脚本——描述事实与风险，不写「优化成果」除非代码里有注释依据）

**每行字段**：

| 亮点陈述（客观） | 分类 | 证据类型（pbxproj/pod/源码） | 证据路径 | 可写入简历的草稿句（可选） | 置信度(高/中/低) |

置信度 **低** 须说明原因（如仅见 import 未见调用点）。

### 3.3 `RESUME-EVIDENCE-MATRIX-step01.md`（简历素材线）

表头固定：

| 关键词（英文或中英） | 能力域 | 证据路径（1–3 个） | 一句话事实（≤50 字） | 对外表述级别 | 备注 |

**对外表述级别** 枚举：`可写简历` / `仅面试展开` / `需负责人确认`（例如含第三方密钥脚本 ID 等敏感信息时标后者）。

行数：不少于 **25** 行（合并重复关键词允许，但证据路径应区分）。

### 3.4 `CROSS-REF-SPEC-step01.md`

两列表：`SPEC-iOS-Legacy-00-Overview.md` 章节锚（标题或节号）↔ 本 Step 哪个文件哪一节 **补充或细化**；若无对应写「无」。

### 3.5 `WORKSPACE-OFFWORKSPACE-step01.md`

基于 **`PagodaBuy.xcworkspace/contents.xcworkspacedata`** 与仓库根 `find` / 目录枚举：

- 表 A：workspace 引用的 `.xcodeproj` 列表（路径 + 从 pbxproj 读到的 productName 若可静态读到则写，否则「待读」）。
- 表 B：磁盘上存在、**未**出现在 workspace 中的 iOS 相关工程目录（如 `WebApp`、`AppMessageEngine` 等——以实际枚举为准）。

### 3.6 更新 `docs/_tech_graph/01_struct.md`

须 **嵌入或摘要** `MODULE-INVENTORY-full.md` 的结论（禁止只写「见另文」一句话）；至少包含：

- 分层图（可用 ASCII 或 Mermaid **≤30 行** 小图）。
- 「模块边界」段：与 `module/` 子域对齐的 1 段话 + 指向 `MODULE-INVENTORY-full.md` 的链接。
- 「已知横切」段：指向 `TECH-HIGHLIGHTS-step01.md` 对应分类锚点。

## 4. 验收标准（核查 Agent 据此判通过/打回）

1. **完整性**：3.1 要求的三层树 **无遗漏目录**（以执行日 `ls`/`find` 为准）。**必须打回**：遗漏任一一级 `module/` 子目录；或 `sources/` 一级与磁盘不一致（有遗漏）；或 `common/` 直接子项与磁盘不一致（有遗漏）。**带缺陷通过（须人类裁定）**：经 VERIFY 的 C1/C2/C3 重枚举确认目录树无遗漏，仅 D2 表内个别笔误或路径列错别字者，核查结论可标「带缺陷通过」并列必须修补清单，是否放行由人类决定。
2. **证据**：`TECH-HIGHLIGHTS-step01.md` 与 `RESUME-EVIDENCE-MATRIX-step01.md` 中 **≥95%** 行具备至少一条仓库内 **可打开** 的路径；低于 → **打回**。
3. **诚实性**：凡写「自研」「首创」「业界领先」等无代码依据的营销用语 → **打回**。
4. **冲突处理**：与 SPEC 冲突须在 `SPEC-DELTA-step01.md` 列明（若未产生该文件则视为无冲突）；冲突未记录即改图谱真源描述 → **打回**。
5. **范围**：未擅自修改业务源码（`.m/.mm/.h` 业务逻辑）→ 通过项；若仅修正文档中的路径笔误允许，须在 `DONE` 中声明。

## 5. 非目标（本 Step 不做）

- 不写完整 `10_flow_*.md` 流程图正文（留给 Step 02+）。
- 不更新 `SPEC-iOS-Legacy-00-Overview.md` 正文（仅允许 delta 文件建议）。
- 不做性能数据、线上 crash 率、DAU 等 **无法静态证实** 的指标。

## 6. 批准

本 REQ 默认 **已批准**；若执行前需变更范围，由规划 Agent 更新本文件版本尾注（见文末）。

---

*版本：2026-04-29 · Step 01 v1.1（§4.1 与 VERIFY C1/C2/C3 打回/带缺陷通过对齐）*
