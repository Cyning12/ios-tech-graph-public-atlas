# 00_main — 技术图谱主索引（骨架）

> 状态：**骨架**。详细模块与流程见 Phase 2；事实真源见 `docs/spec/SPEC-iOS-Legacy-00-Overview.md`。

## 仓库入口

- **工作区**：`PagodaBuy.xcworkspace`（含 `Pods`、`Social`、`ProxyService` 等子工程引用，见 SPEC）。
- **主应用工程**：`PagodaBuy/PagodaBuy.xcodeproj`，源码主目录 `PagodaBuy/PagodaBuy/sources/`。

## 流程文档（Step 02）

流程子图见下表（静态推断，证据见各文内表格与 SPEC 交叉引用）。

- [启动与首屏 — `10_flow_launch.md`](./10_flow_launch.md)
- [账号与登录 — `10_flow_account.md`](./10_flow_account.md)
- [支付与子工程边界 — `10_flow_payment.md`](./10_flow_payment.md)

## 下一工作（Phase 2）

- 填充各业务域到 `01_struct.md` 的交叉引用。
- 将启动链展开为 `10_flow_launch.md`（引用 `main.m` → `AppDelegate.mm` → `PGDCore` → `RootWindow`）。

## Step 03 证据索引

- [技术亮点（Step 03） — `TECH-HIGHLIGHTS-step03.md`](../tasks/step-03/artifacts/TECH-HIGHLIGHTS-step03.md)
- [简历素材矩阵（Step 03） — `RESUME-EVIDENCE-MATRIX-step03.md`](../tasks/step-03/artifacts/RESUME-EVIDENCE-MATRIX-step03.md)
- [流程到亮点映射（Step 03） — `FLOW-TO-HIGHLIGHT-MAP-step03.md`](../tasks/step-03/artifacts/FLOW-TO-HIGHLIGHT-MAP-step03.md)
