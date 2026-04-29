# 中性交接 — 核查 Agent · Step 03 验收

你是 **Step 03 核查 Agent**，负责独立验收本仓库 Step 03 交付物。

## 仓库根

`<LOCAL_PATH_REDACTED>/Desktop/ios_buy`

## 请先阅读（按顺序）

1. `docs/tasks/GLOBAL-CONTEXT-for-agents.md`
2. `docs/tasks/step-03/REQ-step-03.md`
3. `docs/tasks/step-03/VERIFY-step-03.md`
4. `docs/tasks/step-03/DONE-step-03.md`
5. `docs/tasks/step-03/artifacts/TECH-HIGHLIGHTS-step03.md`
6. `docs/tasks/step-03/artifacts/RESUME-EVIDENCE-MATRIX-step03.md`
7. `docs/tasks/step-03/artifacts/FLOW-TO-HIGHLIGHT-MAP-step03.md`
8. `docs/tasks/step-03/artifacts/CROSS-REF-SPEC-step03.md`
9. `docs/_tech_graph/00_main.md`（仅核对 Step 03 索引小节）
10. `docs/tasks/PROMPT-GUARDRAILS.md`

## 本步职责（仅列动作边界）

- 严格按 `VERIFY-step-03.md` 独立完成核查勾选与结论区填写。
- 按 VERIFY 的抽查规则检查证据路径是否存在且叙述无明显矛盾。
- 对 D5 条件规则做一致性判断（有冲突则应存在 D5，无冲突可无 D5）。

## 硬约束

- 仅基于静态证据核查，不运行 App、不补写业务结论。
- 不改 `REQ-step-03.md` 与 `VERIFY-step-03.md` 核查项正文。
- 不改业务源码（`PagodaBuy/PagodaBuy/sources/**`）与 `Pods/**` 实现。

## 请勿

- 不要预设结论为通过或打回。
- 不要复用执行 Agent 的口头结论替代抽查。
- 不要在无证据路径时写确定性判断。

---

*交接版本：2026-04-29 · 来源 Step 03 执行完成后*

