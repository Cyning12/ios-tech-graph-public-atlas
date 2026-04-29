# CROSS-REF-SPEC-step01 — SPEC 章节 ↔ Step 01 产出对照

主 SPEC：`docs/spec/SPEC-iOS-Legacy-00-Overview.md`

| SPEC 章节锚 | 本 Step 补充/细化位置 | 说明 |
|-------------|----------------------|------|
| §A 元信息 | `WORKSPACE-OFFWORKSPACE-step01.md`；`DONE-step-01.md` §1 | 对齐扫描日期与 workspace 路径事实；不重复 SPEC 表格 |
| §B 工程与构建 | `TECH-HIGHLIGHTS-step01.md` §依赖管理、§构建与脚本；`RESUME-EVIDENCE-MATRIX-step01.md` 构建/Bitcode/Bugly 行 | 以 pbxproj/Podfile 路径复核 SPEC B.1–B.11 |
| §C 运行时架构 | `MODULE-INVENTORY-full.md` §1–2；`docs/_tech_graph/01_struct.md` 分层图 | 细化 `sources/module/` 全量子域（含 SPEC 未单列目录，见 SPEC-DELTA） |
| §C.3 横切 | `TECH-HIGHLIGHTS-step01.md` §横切能力 | 与 AppDelegate import/调用逐项对表 |
| §D 假设表 | 无 | 本 Step 不新增运行时假设，仍以 SPEC 为准 |
| §E 非范围 | 无 | 诚实性约束在 DONE 与矩阵对外级别体现 |
| §F 后续图谱接口 | `docs/_tech_graph/01_struct.md` 全文 | 落实 SPEC 建议的 `01_struct` 更新项（边界+链接） |
| §G Phase 3 验证 | 无 | 未执行，保持 SPEC 原文 |
| 附录 P0 / Z | `MODULE-INVENTORY-full.md`；`WORKSPACE-OFFWORKSPACE-step01.md` | P0 目录树与 workspace 成员以本步枚举核对；附录 Z 入口链在矩阵中可逐条打开 |
