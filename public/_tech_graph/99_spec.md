# 技术图谱规约（iOS 仓）

## 真源

- **叙事与事实真源**：`docs/spec/SPEC-iOS-Legacy-00-Overview.md`（及后续 SPEC 编号文档）。
- **分步执行与多 Agent 交接**：`docs/tasks/`（见 `docs/tasks/00-workflow-and-roles.md`）；大规模结构补全建议按 Step 01 的 REQ/RUN 产出后再回填本目录图谱。
- **图谱文件职责**：本目录文件只承载结构、流程与索引，**不重复** SPEC 中已锁定的工程事实；若冲突以 SPEC + 源码 + `project.pbxproj` 为准。

## 更新约定

1. 修改启动链、依赖、Bundle ID、部署版本等 **工程事实** 时，**先改 SPEC**，再更新 `00_main` / `10_flow_*` 中的引用句。
2. 流程图（Mermaid）若需给自动化代理消费，同步维护 `99_mermaid_protocol.md` 与可选 `00_main.ai.md`。
3. 任何「运行时行为」结论须标注 **已验证**（Xcode/设备）或 **静态推断**。

## 目录索引

| 文件 | 状态 |
|------|------|
| `00_main.md` | 骨架：待填主模块索引 |
| `01_struct.md` | 骨架：待填模块边界 |
| `02_version.md` | 骨架：待填分支/版本时间线 |
| `10_flow_launch.md` | 骨架：待填启动子流程 |
| `99_mermaid_protocol.md` | 边标记与 AI 协议子集 |
| `99_spec.md` | 本文件 |
