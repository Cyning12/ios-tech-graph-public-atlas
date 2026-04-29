# Mermaid 协议（iOS 适配，精简版）

本文件对齐「人类可读流程图」与「AI/工具可解析图」双轨时的**最小约定**；完整全库流程图留在 Phase 2。

## 1. 节点 ID

- 使用稳定前缀：`app_`、`mod_`、`pod_`、`sys_`（示例：`app_AppDelegate`、`mod_PGDCore`）。
- 同一符号在全仓图谱中 ID **唯一**。

## 2. 边（关系）类型标记

在 Mermaid 边文本或 companion 表（`*.ai.md`）中标注下列之一：

| 标记 | 含义 |
|------|------|
| `calls` | 直接消息发送 / 函数调用 |
| `creates` | 分配并作为 owner/root |
| `reads` | 读配置 / 读 plist / 读 UserDefaults |
| `depends` | 编译或运行时链接依赖（Pod、framework、.a） |
| `may_exit` | 可能终止进程（如 `exit`） |
| `async` | 异步回调、通知、block 后续 |

## 3. 与 SPEC 的链接

每条边或每个节点在维护时注明：`证据: <文件路径>` 或 `SPEC: SPEC-iOS-Legacy-00-Overview.md#章节`。

## 4. 范围

- 本协议**不**定义业务状态机全集；仅约束 Phase 2 子流程图（如 `10_flow_launch.md`）的可解析性与可追溯性。
