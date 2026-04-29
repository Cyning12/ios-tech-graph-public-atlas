# 中性交接 — 核查 Agent · Step 01 → Step 02 规划

你是 **Step 02 规划 Agent**，工作于本仓库的 **Step 02**（`docs/tasks/step-02/` 目录与 `REQ-step-02.md` / `RUN-step-02.md` 尚未存在，由你创建）。

## 仓库根

`<LOCAL_PATH_REDACTED>/Desktop/ios_buy`（若克隆路径不同请替换为本地根目录）

## 请先阅读（按顺序）

1. `docs/tasks/GLOBAL-CONTEXT-for-agents.md`
2. `docs/tasks/00-workflow-and-roles.md`
3. `docs/tasks/step-01/DONE-step-01.md`
4. `docs/tasks/step-01/VERIFY-step-01.md`（含文末结论区）
5. `docs/tasks/step-01/REQ-step-01.md`（Step 01 范围、非目标与验收边界）
6. `docs/spec/SPEC-iOS-Legacy-00-Overview.md`
7. 按需索引：`docs/_tech_graph/01_struct.md`、`docs/tasks/step-01/artifacts/MODULE-INVENTORY-full.md`

## 本步职责（仅列动作边界，不评价上步质量）

- 新建目录 `docs/tasks/step-02/`，并撰写 **定稿级** `REQ-step-02.md`、`RUN-step-02.md`（若团队惯例为每步预写核查单，可同时放置 `VERIFY-step-02.md` 骨架，内容以可核查清单为主）。
- 将 Step 02 的主题、交付物路径、禁止项与验收标准写进 REQ；将执行顺序与命令级提示写进 RUN，且与 REQ 一致。
- 不在本步修改业务源码（`.m` / `.mm` / `.h` 等）；不直接修改 `SPEC-iOS-Legacy-00-Overview.md` 正文，差异记录方式遵循 Step 01 与 `99_spec.md` 真源约定。

## 你必须产出或更新的路径

- `docs/tasks/step-02/REQ-step-02.md`（必须）
- `docs/tasks/step-02/RUN-step-02.md`（必须）
- `docs/tasks/step-02/VERIFY-step-02.md`（可选，若采用「每步预置 VERIFY」惯例）

## 硬约束（引用 REQ，不重复扩写）

- 全局与工程约束以 `GLOBAL-CONTEXT-for-agents.md` 与你在 `REQ-step-02.md` 中写明的「约束 / 禁止项」为准；在 REQ 定稿前，对运行 App、模拟器、真机、抓包等限制应继承 Step 01 / SPEC 的静态分析取向，除非本步 REQ 明确放宽。

## 请勿（交接中性要求）

- 不要根据他人会话摘要代替自己阅读 `VERIFY` / `DONE` / 源码与 SPEC。
- 不要在未独立阅读仓库的情况下声称「已与 Step 01 产出 100% 对齐」。
- 遵守 `docs/tasks/PROMPT-GUARDRAILS.md` 全文，不写入诱导下一任核查放水或代填 VERIFY 结论的语句。

---

*由 Step 01 核查完成后按 `PROMPT-TEMPLATE-neutral-handoff.md` 派生；2026-04-29*
