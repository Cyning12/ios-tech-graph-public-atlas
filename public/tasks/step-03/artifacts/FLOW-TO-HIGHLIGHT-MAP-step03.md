# FLOW-TO-HIGHLIGHT-MAP-step03 — 流程证据到亮点/关键词映射

| 流程文档节/标题 | 流程证据路径 | 归纳亮点 | 可复用关键词 | 对应 D1 行号或锚点 | 对应 D2 行号或锚点 |
|---|---|---|---|---|---|
| `10_flow_launch.md` 主序列 L1-L3 | `PagodaBuy/PagodaBuy/main.m`；`PagodaBuy/PagodaBuy/AppDelegate.mm` | 冷启动入口链清晰、职责边界明确 | `App Launch Pipeline` | H01 | App Launch Pipeline |
| `10_flow_launch.md` 主序列 L4 | `PagodaBuy/PagodaBuy/sources/common/Utilities/Utilities.m` | 启动早期安全校验与可观测风险点 | `Startup Guard` | H02 | Startup Guard |
| `10_flow_launch.md` 主序列 L5-L7 | `PagodaBuy/PagodaBuy/sources/common/PGDCore/PGDCore.m`；`PagodaBuy/PagodaBuy/sources/common/PGDInjector/PGDInjector.m` | 核心装配由注入器统一驱动 | `Dependency Injection` | H03 | Dependency Injection |
| `10_flow_launch.md` 主序列 L10-L11 | `PagodaBuy/PagodaBuy/sources/UI/main/RootWindow.m` | 首屏装配收敛到 RootWindow | `RootWindow Composition` | H05 | RootWindow Composition |
| `10_flow_account.md` A1 | `PagodaBuy/PagodaBuy/sources/common/PGDCore/PGDCore.m` | 账号模块在注入后统一注册 | `Account Message Wiring` | H07 | Account Message Wiring |
| `10_flow_account.md` A3-A4 | `PagodaBuy/PagodaBuy/sources/appframework/AppFramework.m`；`PagodaBuy/PagodaBuy/sources/module/user/UserManager.m` | 登录态恢复与请求头治理闭环 | `Session Restore` | H08-H09 | Session Restore |
| `10_flow_account.md` A5-A7 | `PagodaBuy/PagodaBuy/sources/module/user/UserManager.m`；`PagodaBuy/PagodaBuy/sources/module/account/AccountManager.m` | 账号域请求走桥接抽象 | `BusinessProxy Abstraction` | H10-H12 | SMS Login Bridge / Account Domain Bridge |
| `10_flow_account.md` §6 置信度 | `PagodaBuy/PagodaBuy/AppDelegate.mm` | 仅 import 不外推调用链，置信度下调 | `Import-only Risk Flag` | H14 | Import-only Risk Flag |
| `10_flow_payment.md` P1-P2 | `PagodaBuy/PagodaBuy/sources/module/AppPayCore/PGDAppPayCore.m` | 支付核心编排与渠道前置注册 | `Pay Orchestration` | H15 | Pay Orchestration |
| `10_flow_payment.md` P4 | `PagodaBuy/PagodaBuy/sources/module/zhPay/UIViewController+ZhPay.m` | 招行支付能力以分类封装 | `CMB Payment Helper` | H16 | CMB Payment Helper |
| `10_flow_payment.md` P5-P6 | `PagodaBuy/PagodaBuy/sources/UI/Vegetables/VegCartPage/VegPayHelper/VegPayHelper.m`；`PagodaBuy/PagodaBuy/sources/UI/GroupBuy/PGDGroupBuyOrderDetailController.m` | 支付引擎在多业务场景复用 | `PayControlEngine Usage` | H17 | PayControlEngine Usage |
| `10_flow_payment.md` P6-P8 | `PagodaBuy/PagodaBuy.xcodeproj/project.xcworkspace/contents.xcworkspacedata`；`AppPayControlEngine/AppPayControlEngine.xcodeproj/project.pbxproj`；`PodFile` | 多工程支付链路具备 workspace/pbxproj/pod 三重证据 | `Workspace Config Evidence` | H18-H20 | Workspace Config Evidence / Pod Target Split |

