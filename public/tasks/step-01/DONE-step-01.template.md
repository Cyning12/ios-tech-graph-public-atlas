# DONE-step-01 — 任务完成总结（模板）

> **使用说明**：执行 Agent 完成后，复制本文件为同目录 `DONE-step-01.md`，删除本说明段，填满所有占位。

## 1. 执行摘要

| 项 | 内容 |
|----|------|
| 执行 Agent 会话标识 | （可选：日期 / 模型 / 会话备注） |
| 实际耗时（估计） | |
| 涉及 Git commit | （若有，写 hash；若无写「未提交」） |

**一句话总结**：（本步达成了什么）

## 2. 交付物索引（必须与 REQ 一致）

| REQ ID | 路径 | 状态（完成/部分/跳过） | 备注 |
|--------|------|------------------------|------|
| D1 | `docs/_tech_graph/01_struct.md` | | |
| D2 | `docs/tasks/step-01/artifacts/MODULE-INVENTORY-full.md` | | |
| D3 | `docs/tasks/step-01/artifacts/TECH-HIGHLIGHTS-step01.md` | | |
| D4 | `docs/tasks/step-01/artifacts/RESUME-EVIDENCE-MATRIX-step01.md` | | |
| D5 | `docs/tasks/step-01/artifacts/CROSS-REF-SPEC-step01.md` | | |
| D6 | `docs/tasks/step-01/artifacts/WORKSPACE-OFFWORKSPACE-step01.md` | | |
| — | `docs/tasks/step-01/artifacts/SPEC-DELTA-step01.md` | 无则写 N/A | |

## 3. 已知缺口与风险（诚实）

- （列出未覆盖、需 Step 02 补的内容）
- （列出静态无法确认、需负责人或运行时验证的项）

## 4. 对下一步（Step 02）的交接

**建议 Step 02 目标**：（例如：选定流程 + 写 `10_flow_launch.md` 正文 + 边证据）

**Step 02 执行 Agent 必读输入**：

1. `docs/tasks/step-01/DONE-step-01.md`（本文档定稿版）
2. `docs/tasks/step-01/artifacts/MODULE-INVENTORY-full.md`
3. `VERIFY-step-01.md` 结论（通过后）

**可选中间产物路径**：（若 Step 02 可直接消费某表，写路径）

## 5. 给核查 Agent 的重点抽查建议

1. （最易错点）
2. 
3. 

## 6. 执行自测（非正式 VERIFY）

- [ ] 已对照 REQ §4 自检
- [ ] 所有 artifacts 路径在仓库中存在

## 7. 下一任 Agent 专用中性 Prompt（强制）

- **须新建文件**（勿仅写在本 `DONE` 文末一段）：路径与命名示例  
  - 下一棒为 **核查 Agent**：`docs/tasks/step-01/PROMPT-next-verify-step01.md`  
  - 若本步被打回、下一棒仍为执行 Agent：`docs/tasks/step-01/PROMPT-next-exec-step01-rework.md`  
- **写法**：从 `docs/tasks/PROMPT-TEMPLATE-neutral-handoff.md` 复制后填空；并令下一任 **首读** `docs/tasks/GLOBAL-CONTEXT-for-agents.md`。  
- **禁止**：见 `docs/tasks/PROMPT-GUARDRAILS.md`（不得预设 VERIFY 结论、不得代填勾选、不得压力诱导通过）。  
- **本 `DONE` 中仅写一行**：`下一任 Prompt 路径：<实际路径>`

---

*模板版本：2026-04-29*
