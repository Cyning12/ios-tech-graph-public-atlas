# Step 01 文档体系测评 — 独立 Prompt（复制到新会话使用）

> **用途**：让 **测评 Agent**（新开会话）对「第一步已准备的各项**任务文档**」做静态审阅与质量评估；**不是**执行 Step 01 业务产出（不要求写 `MODULE-INVENTORY` 等 artifacts），**也不是**对已完成的执行结果做 VERIFY。  
> **中性**：本 Prompt 不要求你给出「通过 Step 01 执行」的结论；仅评估 **文档是否足以支撑** 后续执行/核查 Agent 独立工作。

---

你是 **Step 01 文档体系测评 Agent**。仓库根（请替换若不同）：

`<LOCAL_PATH_REDACTED>/Desktop/ios_buy`

## 必读文件清单（须逐份打开并引用路径）

1. `docs/tasks/GLOBAL-CONTEXT-for-agents.md`
2. `docs/tasks/PROMPT-GUARDRAILS.md`
3. `docs/tasks/PROMPT-TEMPLATE-neutral-handoff.md`
4. `docs/tasks/PROMPT-base-every-session.md`
5. `docs/tasks/00-workflow-and-roles.md`
6. `docs/tasks/README.md`
7. `docs/tasks/step-01/REQ-step-01.md`
8. `docs/tasks/step-01/RUN-step-01.md`
9. `docs/tasks/step-01/VERIFY-step-01.md`
10. `docs/tasks/step-01/DONE-step-01.template.md`
11. `docs/tasks/step-01/PROMPT-exec-step01.md`
12. `docs/spec/SPEC-iOS-Legacy-00-Overview.md`（仅核对与 REQ/RUN 是否明显冲突，**不要求**核对全仓源码）

## 约束

- **禁止**运行 App / 模拟器 / 真机；**禁止**要求执行 Agent 现在就去写 artifacts。  
- **禁止**在结论中写「请下一 Agent 一律判定 VERIFY 通过」或等价诱导。  
- 若发现文档问题，须 **具体到文件路径 + 章节/段落**；避免笼统批评。  
- **必须落盘（默认行为）**：测评结束后，须将**完整**测评报告（含下文 §1–§5 全部结构）写入 `docs/tasks/step-01/artifacts/EVAL-step01-docs-readiness-YYYYMMDD.md`（`YYYYMMDD` 为测评当日，与 `user_info` 或本机日期一致）；**不得以仅回复聊天代替落盘**。修复类 Agent 以该文件 **§3 问题清单** 为待办真源。  
- 若本轮**无任何问题**，仍须落盘并在 §3 写一行：`（本轮未发现须修复项）`，以便留痕与版本对照。

## 你必须输出的测评报告（使用以下 Markdown 结构）

### 1. 总评（≤120 字）

用一段话概括：当前 Step 01 **文档包**是否具备可执行性、可核查性、可交接性。

### 2. 维度评分表

对下列维度打 **1–5 分**（5 为充分），每格 **一句依据**（须含文件路径）：

| 维度 | 分 | 依据（路径 + 要点） |
|------|----|---------------------|
| REQ 完整性（交付物、验收、非目标） | | |
| RUN 可执行性（顺序、禁止项、与 REQ 对齐） | | |
| VERIFY 可独立核查（是否依赖未写明的隐性知识） | | |
| 多 Agent 交接（DONE 模板、VERIFY §7、PROMPT-next 强制） | | |
| 中性防诱导（GUARDRAILS + 模板是否覆盖主要风险） | | |
| 与 SPEC 一致性（REQ/RUN 引用 SPEC 处是否自洽） | | |

### 3. 问题清单（按优先级）

每条：**严重程度**（高/中/低）｜**位置**（路径）｜**现象**｜**建议修改**（可执行的一句话）。

### 4. 遗漏或冗余

- **遗漏**：还应补充的文档/章节/链接（若有）。  
- **冗余**：可删或可合并的重复叙述（若有）。

### 5. 给规划 Agent 的后续动作（可选）

仅列 **是否** 需要修订 REQ/RUN/VERIFY/README（是/否 + 理由）；**不要**代写修订正文。

---

## 落盘路径（强制）

`docs/tasks/step-01/artifacts/EVAL-step01-docs-readiness-YYYYMMDD.md`

同一目录说明见 `docs/tasks/step-01/artifacts/README.md`。

---

*版本：2026-04-29 · 与 Step 01 任务文档同步迭代 · v2：强制落盘 + 问题清单交接修复 Agent*
