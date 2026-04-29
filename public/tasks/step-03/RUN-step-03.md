# RUN-step-03 — 执行说明（与 REQ-step-03.md 对齐）

## 0. 角色与输入

- **你是**：Step 03 执行 Agent（新会话；不依赖历史聊天）。
- **必读顺序**：
  1. `docs/tasks/GLOBAL-CONTEXT-for-agents.md`
  2. `docs/tasks/step-03/REQ-step-03.md`（全文，尤其 §2–§4）
  3. `docs/tasks/step-02/VERIFY-step-02.md`（重点看 §6 结论区）
  4. `docs/tasks/step-02/DONE-step-02.md`
  5. `docs/_tech_graph/10_flow_launch.md`、`docs/_tech_graph/10_flow_account.md`、`docs/_tech_graph/10_flow_payment.md`
  6. `docs/tasks/step-01/artifacts/TECH-HIGHLIGHTS-step01.md`、`docs/tasks/step-01/artifacts/RESUME-EVIDENCE-MATRIX-step01.md`
  7. `docs/spec/SPEC-iOS-Legacy-00-Overview.md`（按需对照）

## 1. 建议执行顺序（与 REQ ID 对应）

| 顺序 | 动作 | 产出 |
|------|------|------|
| 1 | 汇总 Step 02 三份流程文档中的「步骤叙述 + 证据路径」为个人草表，先不写结论 | D1/D3 草稿 |
| 2 | 对草表中的核心路径抽样复读源码/工程文件（仅静态），剔除不确定路径 | D1 证据基线 |
| 3 | 在 `docs/tasks/step-03/artifacts/TECH-HIGHLIGHTS-step03.md` 写入亮点表，标注流程关联与置信度 | D1 定稿 |
| 4 | 由 D1 抽取关键词，生成 `RESUME-EVIDENCE-MATRIX-step03.md`，补齐能力域覆盖与对外级别 | D2 定稿 |
| 5 | 编写 `FLOW-TO-HIGHLIGHT-MAP-step03.md`，建立流程节到亮点/关键词的映射与回链 | D3 定稿 |
| 6 | 编写 `CROSS-REF-SPEC-step03.md`，记录 SPEC 锚点与 D1–D3 的补充关系 | D4 |
| 7 | 仅当发现工程事实冲突时，新建 `SPEC-DELTA-step03.md`；否则在 DONE 说明未产生 | D5 条件 |
| 8 | 追加 `docs/_tech_graph/00_main.md` 的「Step 03 证据索引」小节（仅追加 D1–D3 链接） | 索引更新 |
| 9 | 新建 `docs/tasks/step-03/DONE-step-03.md`，记录交付清单、风险与下一任 Prompt 路径 | DONE |

## 2. 质量红线

- 不得写「运行时已确认」「真机验证」类措辞。
- 不得把「import 存在」等同于「调用链已确认」；无法确认必须写低置信度或未知。
- 不得出现无证据路径的数据行。
- 不得修改 `PagodaBuy/PagodaBuy/sources/**` 与 `Pods/**` 的实现代码。

## 3. 自检清单（写 DONE 前完成）

- [ ] D1–D4 文件均存在，且表头符合 REQ 约束。
- [ ] D1 行数不少于 20，D2 行数不少于 30，D3 行数不少于 12。
- [ ] D3 覆盖三条流程文档，各至少 3 行。
- [ ] `00_main.md` 已追加「Step 03 证据索引」且仅为增量。
- [ ] 如未产出 D5，DONE 中已明确写明「未发现冲突，未产生 D5」。

## 4. 完成后

- 核查 Agent 将依据 `docs/tasks/step-03/VERIFY-step-03.md` 验收；执行 Agent 不修改 VERIFY 核查项正文。
- 必须新增 `docs/tasks/step-03/PROMPT-next-verify-step03.md`（或等价命名）供下一任核查 Agent 使用，内容遵守 `docs/tasks/PROMPT-GUARDRAILS.md`。

---

*版本：2026-04-29 · Step 03 v1.0*
