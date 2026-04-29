# VERIFY-step-01 — 结果核查单（供核查 Agent 使用）

## 0. 身份与输入

- **你是**：核查 Agent（**新会话**；不依赖执行 Agent 对话全文）。
- **必读**：
  1. `docs/tasks/step-01/REQ-step-01.md` §2–§4
  2. `docs/tasks/step-01/DONE-step-01.md`（须已由执行 Agent 生成）
  3. `docs/tasks/step-01/artifacts/` 下 D2–D6 全部文件
  4. `docs/_tech_graph/01_struct.md`（D1）

## 1. 形式检查

| 序号 | 检查项 | 通过 | 失败说明 |
|------|--------|------|----------|
| V1 | `DONE-step-01.md` 存在且含「交付物索引」表 | ☐ | |
| V2 | D2–D6 文件均存在（D1 为更新后的 `01_struct.md`） | ☐ | |
| V3 | `MODULE-INVENTORY-full.md` 含三节结构（sources 一级 / module 一级 / common 一级） | ☐ | |

## 2. 完整性检查（架构线）

| 序号 | 检查项 | 通过 | 失败说明 |
|------|--------|------|----------|
| C1 | `module/` 下磁盘一级子目录与 D2 表 **逐一对应**，无遗漏 | ☐ | 列出遗漏名： |
| C2 | `sources/` 一级子目录与 D2 第一节 **逐一对应**，无遗漏 | ☐ | |
| C3 | `PagodaBuy/PagodaBuy/sources/common/` 下 **直接子项**（文件或目录）与 D2 **第三节**（`common/` 一级展开）表行 **逐一对应**，无遗漏 | ☐ | 列出遗漏名： |

**操作方法**：核查 Agent 自行对 `sources/`、`module/`、`common/` 分别执行 `ls` 或等价列举，与 D2 各节表比对；三节 **同一套** 比对原则；**不得**仅信任执行 Agent 自述。

## 3. 证据链检查（亮点 + 简历线）

| 序号 | 检查项 | 通过 | 失败说明 |
|------|--------|------|----------|
| E1 | `TECH-HIGHLIGHTS-step01.md` 随机 **5** 行（由核查 Agent 自行指定行号或 id），逐条 `Read` 或 `rg` 验证证据路径存在且内容与「亮点陈述」不矛盾 | ☐ | 失败行号/路径： |
| E2 | `RESUME-EVIDENCE-MATRIX-step01.md` 行数 **≥25** | ☐ | 实际行数： |
| E3 | `RESUME-EVIDENCE-MATRIX-step01.md` 中带至少一条仓库内 **可打开** 证据路径的数据行占比 **≥95%**（表头与纯分隔行不计）；无路径数据行 **累计 >5 行** 或路径覆盖率 **低于 95%**（二者取严）→ **打回** | ☐ | 无路径行数 / 占比： |
| E4 | `TECH-HIGHLIGHTS-step01.md` 数据行（表体，表头与纯分隔行不计）中至少一条 **可打开** 证据路径的行占比 **≥95%**；判定标尺与 **E3** 相同（无路径数据行累计 **>5** 或路径覆盖率 **低于 95%** 取严 → **打回**），与 REQ §4.2 对 TECH 全表要求一致 | ☐ | 无路径行数 / 占比： |

## 4. 诚实性与安全

| 序号 | 检查项 | 通过 | 失败说明 |
|------|--------|------|----------|
| H1 | 全文检索 `TECH-HIGHLIGHTS` + 矩阵文件中禁止用语：「首创」「业界领先」「自研框架」（除非证据路径中有明确注释写自研） | ☐ | 命中片段： |
| H2 | 简历草稿句若含具体密钥/密码/Token 明文 → **打回** | ☐ | |

## 5. 交叉引用与 workspace

| 序号 | 检查项 | 通过 | 失败说明 |
|------|--------|------|----------|
| X1 | `CROSS-REF-SPEC-step01.md` 覆盖 SPEC 主节 A–G 每节至少一行 | ☐ | |
| X2 | `WORKSPACE-OFFWORKSPACE-step01.md` 表 A 与 `contents.xcworkspacedata` 一致 | ☐ | |

## 6. 结论区（核查 Agent 填写）

**核查日期**：2026-04-29

**总体结论**：`通过`

**打回条件触发项**（若有，列序号：C1/C2/C3/E3/E4/H1…）：无（V1–V3、C1–C3、E1–E4、H1–H2、X1–X2 均满足）

**给 Step 02 规划 Agent 的一句话**：可立项 Step 02；建议执行 Agent 在 Step 02 前按需补读子工程 `productName`（DONE 已记「待读」），不改变本步通过结论。

## 7. 下一任 Agent 专用中性 Prompt（核查结束后强制）

- 须新建 **`PROMPT-next-*.md`**（与本文同目录或 `artifacts/`），使用 `docs/tasks/PROMPT-TEMPLATE-neutral-handoff.md`，并遵守 `docs/tasks/PROMPT-GUARDRAILS.md`。  
- **通过**时典型命名：`PROMPT-next-plan-step02.md`（致规划 Agent 起草 Step 02 REQ/RUN）或 `PROMPT-next-exec-step02.md`（若 REQ 已存在则致执行）。  
- **打回**时典型命名：`PROMPT-next-exec-step01-rework.md`；**不得**在 Prompt 中写「请执行 Agent 承认已通过」类诱导句。  
- 下一任 **须先读** `docs/tasks/GLOBAL-CONTEXT-for-agents.md`。  
- 在本节末尾 **另起一行** 写：`下一任 Prompt 路径：<实际路径>`

下一任 Prompt 路径：`docs/tasks/step-01/PROMPT-next-plan-step02.md`

---

### 打回量化定义（与 REQ 对齐）

- 触发 **打回**：C1/C2/**C3** 任一失败；**E3/E4** 任一失败；H1/H2 失败；或 E1 随机 5 条中 **≥2** 条证据不成立。
- **漏洞较多但可修补**：仅 E1 中 1 条失败、且 C1/C2/C3 与 E3/E4 与 H 全通过 → 结论可写 **「带缺陷通过」**，必须在结论区列出 **必须修补清单**；是否接受由 **人类** 决定，默认仍建议执行 Agent 修补后再 Step 02。

---

*版本：2026-04-29 · v1.1：C3、E4 与 REQ §4 对齐；E3 表述与 §4.2 量化一致*
