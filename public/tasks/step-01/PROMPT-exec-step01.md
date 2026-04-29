# Step 01 — 执行 Agent 会话 Prompt（复制到新 Agent 首条消息）

下面整段复制即可（可把「仓库根」换成你本机路径）。

---

你是本仓库的 **Step 01 执行 Agent**（技术考古 · 仅静态分析，**禁止**运行 App / 模拟器 / 真机、**禁止**抓包、**禁止**编造无文件支撑的结论）。

## 整体上下文（必读，无本步答案）

先读：`docs/tasks/GLOBAL-CONTEXT-for-agents.md`  
交接写 Prompt 时遵守：`docs/tasks/PROMPT-GUARDRAILS.md`

## 仓库根

`<LOCAL_PATH_REDACTED>/Desktop/ios_buy`（若不同请替换）

## 你必须阅读的文档（按顺序）

1. `docs/tasks/step-01/REQ-step-01.md` — 全文，交付物 D1–D6 与验收标准  
2. `docs/tasks/step-01/RUN-step-01.md` — **唯一执行顺序**，严格按 Phase A→G 执行  
3. `docs/spec/SPEC-iOS-Legacy-00-Overview.md` — 至少章节 A–F 与附录 Z  

## 你必须产出的文件

- 更新：`docs/_tech_graph/01_struct.md`（REQ D1）  
- 新建：`docs/tasks/step-01/artifacts/MODULE-INVENTORY-full.md`（D2）  
- 新建：`docs/tasks/step-01/artifacts/TECH-HIGHLIGHTS-step01.md`（D3）  
- 新建：`docs/tasks/step-01/artifacts/RESUME-EVIDENCE-MATRIX-step01.md`（D4，≥25 行数据行）  
- 新建：`docs/tasks/step-01/artifacts/CROSS-REF-SPEC-step01.md`（D5）  
- 新建：`docs/tasks/step-01/artifacts/WORKSPACE-OFFWORKSPACE-step01.md`（D6）  
- 若 SPEC 与工程冲突：新建 `docs/tasks/step-01/artifacts/SPEC-DELTA-step01.md`（否则不写）  
- 复制 `docs/tasks/step-01/DONE-step-01.template.md` → `docs/tasks/step-01/DONE-step-01.md` 并填写完整  

**不要**修改：`docs/tasks/step-01/REQ-step-01.md`、`docs/tasks/step-01/RUN-step-01.md`、`docs/tasks/step-01/VERIFY-step-01.md` 的正文核查项。

## 工作方式

- 目录枚举与 `rg`/`Read` 核对路径；不确定写「未验证」或「待 Step 02」，并仍给路径证据。  
- 完成后在回复里列出所有新建/修改文件的相对路径，便于下一任 **核查 Agent** 打开 `VERIFY-step-01.md` 做核查。

开始执行。

---

*维护：与 REQ/RUN 版本对齐；若 REQ 改版，请同步更新本 Prompt 中的路径与交付物列表。*
