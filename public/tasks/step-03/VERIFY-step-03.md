# VERIFY-step-03 — 结果核查单（供核查 Agent 使用）

## 0. 身份与输入

- **你是**：核查 Agent（新会话；不依赖执行 Agent 历史对话）。
- **必读**：
  1. `docs/tasks/step-03/REQ-step-03.md` §2–§5
  2. `docs/tasks/step-03/DONE-step-03.md`（若执行已完成）
  3. `docs/tasks/step-03/artifacts/TECH-HIGHLIGHTS-step03.md`
  4. `docs/tasks/step-03/artifacts/RESUME-EVIDENCE-MATRIX-step03.md`
  5. `docs/tasks/step-03/artifacts/FLOW-TO-HIGHLIGHT-MAP-step03.md`
  6. `docs/tasks/step-03/artifacts/CROSS-REF-SPEC-step03.md`
  7. `docs/_tech_graph/00_main.md`（仅核对「Step 03 证据索引」小节）
  8. 若执行 Agent 声明已产出：`docs/tasks/step-03/artifacts/SPEC-DELTA-step03.md`

## 1. 形式检查

| 序号 | 检查项 | 通过 | 失败说明 |
|------|--------|------|----------|
| V1 | `DONE-step-03.md` 存在且含交付物索引（或等价清单） | ☑ | |
| V2 | D1–D4 文件存在；`00_main.md` 存在「Step 03 证据索引」及 D1–D3 链接 | ☑ | |
| V3 | D1 文档头含「静态推断，未运行 App」类声明 | ☑ | |
| V4 | D5 条件判断与 DONE 一致：有冲突则有 D5，无冲突则 DONE 明确说明未产生 | ☑ | |

## 2. 数量与覆盖检查

| 序号 | 检查项 | 通过 | 失败说明 |
|------|--------|------|----------|
| S1 | D1 数据行数 ≥20，且字段完整（含流程关联与置信度列） | ☑ | 实际行数：20 |
| S2 | D2 数据行数 ≥30，且无空证据路径行 | ☑ | 实际行数：30 |
| S3 | D3 数据行数 ≥12，且三份流程文档均覆盖（各≥3行） | ☑ | 实际分布：launch 4 / account 4 / payment 4 |
| S4 | D1 中与 Step 02 流程直接关联的数据行 ≥8 | ☑ | 实际行数：20 |
| S5 | D4 数据行数 ≥8（可含「无」） | ☑ | 实际行数：9 |

## 3. 证据真实性抽查

| 序号 | 检查项 | 通过 | 失败说明 |
|------|--------|------|----------|
| E1 | 在 D1–D3 中随机抽查共 10 条证据路径，路径可打开且与叙述不矛盾 | ☑ | 本轮抽查 10/10 可达（含 `...project.xcworkspace/contents.xcworkspacedata`、`...AppPayControlEngine.xcodeproj/project.pbxproj`） |
| E2 | 若 E1 中不存在或严重矛盾条目数 ≥3，则判定打回 | ☑ | 抽查失败条目=0，未触发打回 |
| E3 | D3 的流程映射回链（到 D1/D2）可定位，不是空引用 | ☑ | |

## 4. 诚实性与范围

| 序号 | 检查项 | 通过 | 失败说明 |
|------|--------|------|----------|
| H1 | D1–D4 未出现「运行时已确认」「真机验证」等未执行表述 | ☑ | 命中片段：无 |
| H2 | D1–D4 未出现无依据营销用语（如首创、业界领先、自研框架） | ☑ | 命中片段：无 |
| H3 | 本 Step 交付路径的 diff 未包含 `PagodaBuy/PagodaBuy/sources/**` 或 `Pods/**` 实现变更 | ☑ | 仅 docs 目录变更 |
| H4 | 未直接修改 `docs/spec/SPEC-iOS-Legacy-00-Overview.md` 正文 | ☑ | |

## 5. SPEC 与 Delta

| 序号 | 检查项 | 通过 | 失败说明 |
|------|--------|------|----------|
| X1 | 若发现与 SPEC 工程事实冲突，已存在 D5 并逐条记录 | ☑ | 本次未判定 SPEC 工程事实冲突 |
| X2 | 若未发现冲突，D5 可不存在且 DONE 有明确说明 | ☑ | DONE 已声明未产生 D5 |

## 6. 结论区（核查 Agent 填写）

**核查日期**：2026-04-29

**总体结论**：`通过`

**打回触发项**（列序号）：—

**必须修补清单**（若带缺陷通过）：—

**给下一步规划或人类的一句话**（可选）：可进入下一步规划，建议保持工程路径写法与仓库实际结构一致。

## 7. 下一任 Agent 专用中性 Prompt（核查结束后强制）

- 须新建 `PROMPT-next-*.md`，使用 `docs/tasks/PROMPT-TEMPLATE-neutral-handoff.md` 并遵守 `docs/tasks/PROMPT-GUARDRAILS.md`。  
- 下一任须先读 `docs/tasks/GLOBAL-CONTEXT-for-agents.md`。  
- 在本节末尾另起一行写：`下一任 Prompt 路径：<实际路径>`

下一任 Prompt 路径：`docs/tasks/step-03/PROMPT-next-exec-step03.md`

---

### 打回量化定义（与 REQ 对齐）

- **打回**：V2 失败；S1/S2/S3/S4/S5 任一失败；E2 失败；H1/H2/H3/H4 任一失败；X1 失败。  
- **带缺陷通过**：仅 E1 中 1 条路径问题且其余项通过；需列必须修补清单并由人类裁定是否放行。

---

*版本：2026-04-29 · Step 03 v1.0*
