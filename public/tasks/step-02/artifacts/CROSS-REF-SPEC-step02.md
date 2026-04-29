# CROSS-REF-SPEC-step02 — SPEC 章节锚 ↔ Step 02 流程文档

> 真源：`docs/spec/SPEC-iOS-Legacy-00-Overview.md`；对端：`docs/_tech_graph/10_flow_launch.md` / `10_flow_account.md` / `10_flow_payment.md`。

| SPEC 锚（章节或附录） | 本步 D1 / D2 / D3 中对应小节或标题 |
|----------------------|-----------------------------------|
| §A 元信息（静态扫描声明） | D1/D2/D3 文档头「静态推断 / 未运行 App」——语义对齐 |
| §B.10 Workspace 组成 | D3「边界说明」表 + 证据 P6；与 `contents.xcworkspacedata` 一致 |
| §C.1 App 入口链 | D1「主序列」L1–L11、§2 Mermaid、§3 证据表 |
| §C.2 `module/` 子域表（account / user / AppPayCore / zhPay） | D2「主序列」A1/A7；D3「边界说明」与「主序列」P1–P5 |
| §C.3 横切关注点（神策、安全、远程通知等） | D1「主序列」L8–L9、§4 分支表；D2 与 `AppFramework` 初始化链交叉 |
| §B.9 Vendored / `CL_ShanYanSDK` 与工程路径 | D2 §6 置信度表；与 SPEC 关于 Podfile 未列创蓝的表述互补 |
| §F 建议写入 `10_flow_launch` / pay 文件名与 SPEC 用词差异 | D1 文件名 `10_flow_launch.md` 对应 SPEC「launch」；支付正文使用 `10_flow_payment.md`（SPEC 附录写 `10_flow_pay.md` **按需**）——对端为 **D3 全文**；SPEC 未强制同名 → 本行记为「标题级对齐、文件名略异」 |
| §D 无法启动假设表 | **无**（本步流程文档不重复假设验证表；仍以 SPEC §D 为准） |
| §G Phase 3 验证实验 | **无**（执行约束禁止运行实验） |
| 附录 P0 目录树（若仅列到 `module/`） | D3 对 `zhPay` 二文件与 `AppPayCore` 的细化——**补充** SPEC 未逐文件展开的粒度 |

---

*行数 ≥ 6；含「无」行。*
