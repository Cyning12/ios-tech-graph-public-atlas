# VERIFY-step-02 — 结果核查单（供核查 Agent 使用）

## 0. 身份与输入

- **你是**：核查 Agent（**新会话**；不依赖执行 Agent 对话全文）。
- **必读**：
  1. `docs/tasks/step-02/REQ-step-02.md` §2–§5
  2. `docs/tasks/step-02/DONE-step-02.md`（须已由执行 Agent 生成）
  3. `docs/_tech_graph/10_flow_launch.md`、`10_flow_account.md`、`10_flow_payment.md`
  4. `docs/_tech_graph/00_main.md`（仅核对「流程文档（Step 02）」小节）
  5. `docs/tasks/step-02/artifacts/CROSS-REF-SPEC-step02.md`
  6. 若 `DONE` 声明已产出：`docs/tasks/step-02/artifacts/SPEC-DELTA-step02.md`

## 1. 形式检查

| 序号 | 检查项 | 通过 | 失败说明 |
|------|--------|------|----------|
| V1 | `DONE-step-02.md` 存在且含「交付物索引」表（或等价清单），与 REQ §2 一致 | ☑ | |
| V2 | D1–D4 文件均存在；`00_main.md` 含「流程文档（Step 02）」及三链接 | ☑ | |
| V3 | D1–D3 各文件首段或元位置有 **静态推断 / 未运行 App** 类声明 | ☑ | |
| V4 | D1–D3 各含 **至少 1** 个 Mermaid 代码块 | ☑ | |
| V5 | 若存在 `SPEC-DELTA-step02.md`，则 `DONE` 中须提及；若不存在，则 `DONE` 须写明未产生原因 | ☑ | `SPEC-DELTA` 不存在；`DONE-step-02.md` D5 已说明未产生理由 |

## 2. 结构与证据（架构线）

| 序号 | 检查项 | 通过 | 失败说明 |
|------|--------|------|----------|
| S1 | D1：证据表（或等价「步骤—路径」表）**≥8** 行；Mermaid 节点数在 **8–40**（核查员可数节点或按 REQ 文字下限判断） | ☑ | 证据表 10 行；Mermaid `flowchart TD` 约 14 节点 |
| S2 | D2：证据表 **≥6** 行；Mermaid 节点数 **5–35**；且涉及 `account`/`user`/登录证据中 **至少两类**（见 REQ §3.2） | ☑ | 证据表 8 行；Mermaid 约 12 节点；含 account / user / 一键登录（`MainViewController`→`registerShanYanSDK`） |
| S3 | D3：证据表 **≥6** 行，其中 **≥2** 行证据来自 `project.pbxproj` 或 `contents.xcworkspacedata`（路径在表中显式写出） | ☑ | P6 workspace；P7/P8 主工程 `project.pbxproj` |
| S4 | D1–D3 合并：带路径的证据条目 **≥20**（核查员可抽样计数方法：三文件证据表行数相加，去重可选） | ☑ | 实际计数：10 + 8 + 8 = 26 |
| S5 | `CROSS-REF-SPEC-step02.md` **≥6** 行数据（表体），且覆盖 SPEC 中与本步相关的锚（允许「无」对应行） | ☑ | 表体 10 行（含「无」行） |

## 3. 证据真实性抽查

| 序号 | 检查项 | 通过 | 失败说明 |
|------|--------|------|----------|
| E1 | 从 D1–D3 证据表中 **自行抽取 6** 条不同文件路径（勿使用执行 Agent 指定的行号），用 `Read` 或 `ls` 验证路径存在且与叙述 **无明显矛盾** | ☑ | **复检二（2026-04-29）** 另抽 6 条均存在：`PGDInjector.m`、`PGDCore.m`、`GuidePageViewController.m`、`AccountManager.m`、`PGDAppPayCore.m`、`PodFile`（仓库根） |
| E2 | 若 **≥3** 条 E1 路径不存在或叙述严重矛盾 → 触发打回（与 REQ §4.2 对齐） | ☑ | |

## 4. 诚实性与范围

| 序号 | 检查项 | 通过 | 失败说明 |
|------|--------|------|----------|
| H1 | 全文检索（D1–D3 + D4）：REQ §4.3 禁止用语；命中无代码依据 → **打回** | ☑ | 未命中「首创」「业界领先」「自研框架」等 |
| H2 | D1–D3 不得出现「运行时已确认」「真机验证」等未跑 App 即声称已验证的措辞（允许「静态推断」「未运行 App」） | ☑ | |
| H3 | **本 Step 交付物路径集合**内，相对认定基线（通常为 `HEAD`）的变更 **不得** 包含 `PagodaBuy/PagodaBuy/sources/**` 或 `Pods/**`（即：Step 02 产出目录下无业务/Pods 文件被误改入）。**工作区他处**相对同一基线的并行未提交变更 **不单独**构成本项失败——与 REQ「执行 Agent 不得修改业务源码 / `Pods/` 实现」对齐的是 **本 Step 名义 diff**，而非整仓是否干净。建议命令：`git diff --name-only HEAD -- docs/_tech_graph/ docs/tasks/step-02/`（再目视确认无上述前缀）。未跟踪（`??`）仅含 `docs/tasks/step-02/**` 与 `docs/_tech_graph/10_flow_account.md` 等亦属本 Step 文档交付。 | ☑ | 限定路径 diff 仅含 `docs/_tech_graph/00_main.md`、`docs/_tech_graph/10_flow_launch.md`；`step-02/` 与 `10_flow_account`/`10_flow_payment` 为新增文档路径，无 `sources`/`Pods` |

## 5. SPEC 与 Delta

| 序号 | 检查项 | 通过 | 失败说明 |
|------|--------|------|----------|
| X1 | 若 D1–D3 陈述的工程事实与 SPEC **明显冲突**，须存在 `SPEC-DELTA-step02.md` 记录；否则在结论区说明「无此类冲突」 | ☑ | 无此类冲突（未见 D5 且交叉引用与 SPEC 为补充关系） |
| X2 | 未直接修改 `docs/spec/SPEC-iOS-Legacy-00-Overview.md` 正文（抽查 `git diff` 或文件历史以仓库为准） | ☑ | `git diff HEAD -- docs/spec/SPEC-iOS-Legacy-00-Overview.md` 为空 |

## 6. 结论区（核查 Agent 填写）

**核查日期**：2026-04-29（H3 判定修订后 **第二次全新独立核查**，同日）

**总体结论**：`通过`

**打回或缺陷触发项**（列序号：S1/S2/…/E2/H1…）：—

**必须修补清单**（若「带缺陷通过」）：—

**复检摘要（本轮）**：已重跑 `git diff --name-only HEAD -- docs/_tech_graph/ docs/tasks/step-02/`（仅 `00_main.md`、`10_flow_launch.md`；`10_flow_account`/`10_flow_payment` 与 `docs/tasks/step-02/**` 为未跟踪新增，无 `sources`/`Pods` 前缀）；H1/H2 全文检索 D1–D4 无命中；X2 SPEC diff 为空；S1–S5 与首轮计数一致（D1 证据表 10 行 / Mermaid 14 节点；D2 表 8 行 / 图 12 节点；D3 表 8 行含 P6–P8；S4=26；CROSS-REF 表体 10 行）。

**给 Step 03 规划或人类的一句话**（可选）：Step 02 交付物（`docs/_tech_graph/10_flow_*.md`、`00_main` 索引、`docs/tasks/step-02/**`）与 REQ 一致；H3 以 **交付物路径限定 `git diff`** 为准通过。工作区其他目录相对 `HEAD` 的并行改动请与 Step 02 **分提交/分 PR** 管理，避免误用全仓 diff 误判本 Step。

## 7. 下一任 Agent 专用中性 Prompt（核查结束后强制）

- 须新建 **`PROMPT-next-*.md`**，使用 `docs/tasks/PROMPT-TEMPLATE-neutral-handoff.md`，并遵守 `docs/tasks/PROMPT-GUARDRAILS.md`。  
- 下一任 **须先读** `docs/tasks/GLOBAL-CONTEXT-for-agents.md`。  
- 在本节末尾 **另起一行** 写：`下一任 Prompt 路径：<实际路径>`

下一任 Prompt 路径：`docs/tasks/step-02/PROMPT-next-plan-step03.md`

---

### 打回量化定义（与 REQ §4 对齐）

- **打回**：S1/S2/S3/S4/S5 任一失败；E2 失败；H1/H2/H3 失败；X1/X2 失败。（H3 判定见 §4 表内说明：以 Step 02 交付物路径限定 `git diff`，非整仓无脏文件。）  
- **带缺陷通过**：仅 E1 中 **1** 条路径问题且其余全过，或仅表格笔误且证据总量仍满足 S4；须列 **必须修补清单** 并由 **人类** 裁定是否放行。

---

*版本：2026-04-29 · Step 02 v1.0*
