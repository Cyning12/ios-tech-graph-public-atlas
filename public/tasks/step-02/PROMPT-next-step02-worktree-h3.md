# 下一任：Step 02 工作区与 H3 复检 / 人类裁定

> **状态**：`VERIFY-step-02.md` 已修订 H3 判定（交付物路径限定 diff）且 §6 结论为 **通过**。若你仅需继续开发，可忽略本页；若团队仍要求整仓干净后再归档 Step 02，再按下列职责处理。

你是 **人类仓库维护者或再核查 Agent**，工作于本仓库 **Step 02 验收闭环**（与并行业务改动边界相关）。

## 仓库根

`<LOCAL_PATH_REDACTED>/Desktop/ios_buy`（以你本机克隆路径为准）

## 请先阅读（按顺序）

1. `docs/tasks/GLOBAL-CONTEXT-for-agents.md`
2. `docs/tasks/step-02/REQ-step-02.md`（约束 / 禁止项）
3. `docs/tasks/step-02/VERIFY-step-02.md`（全文，尤其 §1 H3 与 §6 结论区）
4. `docs/tasks/step-02/DONE-step-02.md`

## 本步职责（仅列动作边界）

- 依据 `VERIFY-step-02.md` §6 当前结论，处理 **H3** 与「文档-only 期望」的关系：通过 stash/分支/拆分提交等方式使 `git diff`（相对你认定的基线）能反映 **仅 Step 02 文档变更**，或在工作流文档中留下 **人类裁定** 说明为何并行改动不构成 Step 02 违约。
- 若仅复检：在 `VERIFY-step-02.md` 结论区按独立核验更新 H3 与总体结论（须自行执行 `git diff`，不得沿用他人摘要）。

## 你必须产出或更新的路径

- 视裁定：`VERIFY-step-02.md` 结论区（更新日期与结论）；或仓库内等效的审查记录（与团队规范一致即可）。

## 硬约束

- 见 `REQ-step-02.md` 中「约束 / 禁止项」：未获 REQ 允许不得运行 App；不得为凑 H3 而删除他人合法未提交工作。

## 请勿

- 见 `docs/tasks/PROMPT-GUARDRAILS.md`：不得代填未复验的勾选、不得预设「H3 必过」。

---

*交接版本：2026-04-29 · 随 VERIFY-step-02 §7 引用*
