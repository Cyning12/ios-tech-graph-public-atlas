# SPEC-DELTA-step01 — SPEC 与磁盘/工程差异记录

> 不修改 SPEC 正文；供后续「文档步」修订索引。

| SPEC 原文摘要 | 实际证据路径 | 建议修订句 |
|---------------|--------------|------------|
| `docs/spec/SPEC-iOS-Legacy-00-Overview.md` §C.2「`module/` 下子域」枚举含 account、address、…、zhPay **等**，示例列表未列全 | `PagodaBuy/PagodaBuy/sources/module/` 下 `ls -1`（2026-04-29）存在 **`hintMsg`、`index`、`PGDYYModel`、`public`、`resourceLoader`、`store`** 等目录，且存在根级 **`BusinessProxyBridge.h/.m`**（文件非子目录） | 在 §C.2 表格或附表中补全与磁盘一致的子目录清单，并注明 `BusinessProxyBridge` 为 `module/` 根级文件对 |
| 附录 P0.1 目录树列 `WebApp/` 未说明是否含 xcodeproj | 本步 `find . -name "*.xcodeproj" -maxdepth 5` **未**发现 `WebApp` 下工程 | 附录可标注「WebApp 当前无 xcodeproj（以 find 为准）」或改为实际结构说明 |
