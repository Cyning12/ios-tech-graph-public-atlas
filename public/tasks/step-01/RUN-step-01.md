# RUN-step-01 — 执行任务文档（供执行 Agent 严格按序操作）

## 0. 身份与输入

- **你是**：执行 Agent（新会话；**不要**依赖未粘贴进上下文的旧对话）。
- **必读**：
  1. `docs/tasks/step-01/REQ-step-01.md`（全文）
  2. `docs/spec/SPEC-iOS-Legacy-00-Overview.md`（至少 A–F + 附录 Z）
  3. `docs/_tech_graph/01_struct.md`（当前内容）
  4. `docs/tasks/GLOBAL-CONTEXT-for-agents.md`（与 `PROMPT-exec-step01.md` 对齐）
- **工具**：只读搜索/列举为主；`Write`/`StrReplace` 仅用于 REQ 允许的路径。

## 1. 执行顺序（不可跳步）

### Phase A — 枚举与快照（先事实后文字）

1. 列出 `PagodaBuy/PagodaBuy/sources/` 一级子目录 → 保存为个人笔记（**写入** `MODULE-INVENTORY-full.md` 时可引用）。
2. 列出 `PagodaBuy/PagodaBuy/sources/module/` 全部一级子目录 → 同上。
3. 列出 `PagodaBuy/PagodaBuy/sources/common/` 全部直接子项（文件或目录）→ 同上。
4. 读取 `PagodaBuy.xcworkspace/contents.xcworkspacedata`，提取所有 `FileRef` 的 `.xcodeproj` 路径。
5. 仓库根下列出 **存在** 且含 `.xcodeproj` 的目录（可用 `find . -name "*.xcodeproj" -maxdepth 4`），与步骤 4 做差集 → 填入 `WORKSPACE-OFFWORKSPACE-step01.md` 表 B。

### Phase B — 模块表（D2）

6. 编写 `docs/tasks/step-01/artifacts/MODULE-INVENTORY-full.md`：
   - 严格使用 REQ §3.1 表头。
   - 分三节：`sources/` 一级、`module/` 一级、`common/` 一级展开。
   - 代表符号：对每个 `module` 子域至少 `rg` 一个 `@interface` 或主要 `*Manager.*` / `*Service.*` 文件名，写入「代表符号」列；若 `rg` 无结果，写「待 Step 02」并给出该域下任意 `.m` 路径。

### Phase C — 技术亮点（D3）

7. 阅读 `PodFile`、`Podfile.lock` 头部 PODS 列表（不必全文），结合 `project.pbxproj` 中 **已读过的** `SWIFT_VERSION`、`ENABLE_BITCODE`、`EXCLUDED_ARCHS`、`ShellScript` 关键词（Bugly/Pods）写入亮点表。
8. 对「模块化」类亮点：打开 `PagodaBuy/PagodaBuy/sources/common/PGDCore/PGDCore.m`、路由目录 `sources/module/LocalGloberRouter/` 列表、`BusinessProxyBridge`（在 `sources/module/` 下以实际存在的 `*.h`/`*.m` 文件名为准）是否存在 → 各写 **至少 1 行** 有路径证据的表项。
9. 对「横切」：`AppDelegate.mm` 前 120 行 imports 与关键调用各映射到亮点表（每条路径）。

### Phase D — 简历矩阵（D4）

10. 从 D3 表中 **抽取** 可对外关键词，合并重复，生成 **≥25 行** 的 `RESUME-EVIDENCE-MATRIX-step01.md`；不得出现无路径行。
11. 「对外表述级别」：凡涉及 Bugly App ID、固定 key、Team ID 等，标 `需负责人确认`，简历句 **不写** 具体密钥。

### Phase E — 交叉引用与 SPEC Delta（D5、可选 D-spec）

12. 编写 `CROSS-REF-SPEC-step01.md`：SPEC 每一主节（A–G）至少一行对应。
13. 若发现 SPEC 与 `pbxproj`/`PodFile` 冲突：创建 `artifacts/SPEC-DELTA-step01.md` 列：SPEC 原文摘要 | 实际证据路径 | 建议修订句。

### Phase F — 更新图谱（D1）

14. 更新 `docs/_tech_graph/01_struct.md`：满足 REQ §3.6（小图 + 边界 + 链接）。

### Phase G — 完成与 Git（可选）

15. 复制 `docs/tasks/step-01/DONE-step-01.template.md` → `docs/tasks/step-01/DONE-step-01.md`，填写所有 `[ ]` 与占位符。
16. **不**修改 `VERIFY-step-01.md` 的核查项正文（留给核查 Agent）；可在 `DONE` 中附「执行自测」勾选供核查参考。
17. 若用户要求提交：仅提交 `docs/` 下本 Step 相关变更；commit message 建议 `docs(tasks): complete step-01 architecture and evidence artifacts`。

## 2. 输出自检（执行 Agent 在写 DONE 前完成）

- [ ] D1–D6 文件均可从仓库根相对路径打开。
- [ ] `MODULE-INVENTORY` 含全部 `module/` 子目录名（与磁盘一致）。
- [ ] 无「猜测写成事实」句；不确定用「未验证」「待 Step 02」。
- [ ] 未修改 REQ/RUN 本文。

## 3. 交接包（写入 DONE 第二节）

必须包含：

- 本步产出文件列表（路径列表）。
- **下一步建议**：Step 02 应基于 `MODULE-INVENTORY-full.md` 选 2–3 条主业务流程（启动 / 登录 / 支付）展开 `10_flow_*.md`（仅建议，不执行）。
- **给核查 Agent**：指出你认为最易错的三处（供重点抽查）。

## 4. 禁止行为清单

- 不运行 `xcodebuild`（除非用户环境明确要求且用户授权；默认 **不运行**）。
- 不 `pod install`。
- 不编造不存在的文件路径（每个路径执行前 `test -f` 或 Read 一次为佳）。

---

*版本：2026-04-29 · 对齐 REQ-step-01 v1.1（§0 GLOBAL；Phase C §8 桥接文件以磁盘为准）*
