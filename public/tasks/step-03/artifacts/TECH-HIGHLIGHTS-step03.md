# TECH-HIGHLIGHTS-step03 — 技术亮点（流程证据增强版）

> 结论均为静态推断，未运行 App。

| 亮点陈述（客观） | 分类 | 证据类型 | 证据路径 | 与 Step 02 流程关联 | 置信度(高/中/低) | 备注 |
|---|---|---|---|---|---|---|
| H01 启动入口由 `main` 明确交给 `AppDelegate` | 架构设计 | 源码 | `PagodaBuy/PagodaBuy/main.m` | `10_flow_launch.md` 主序列 L1-L3 | 高 | 冷启动主链起点 |
| H02 启动早期存在安全校验并含条件 `exit(0)` 路径 | 稳定性/风险意识 | 源码 | `PagodaBuy/PagodaBuy/sources/common/Utilities/Utilities.m` | `10_flow_launch.md` 主序列 L4 | 高 | 风险识别点，不等同运行时必触发 |
| H03 `PGDCore load` 触发自动创建/注入并回调 `didInjected` | 模块解耦 | 源码 | `PagodaBuy/PagodaBuy/sources/common/PGDCore/PGDCore.m`；`PagodaBuy/PagodaBuy/sources/common/PGDInjector/PGDInjector.m` | `10_flow_launch.md` 主序列 L5-L7 | 高 | 启动装配集中化 |
| H04 注入后统一注册 Router 与业务消息分发 | 模块解耦 | 源码 | `PagodaBuy/PagodaBuy/sources/common/PGDCore/PGDCore.m` | `10_flow_launch.md` 主序列 L7 | 高 | 路由与消息绑定在同一阶段 |
| H05 根窗口由 `RootWindow` 组装导航与引导页 | 架构设计 | 源码 | `PagodaBuy/PagodaBuy/sources/UI/main/RootWindow.m` | `10_flow_launch.md` 主序列 L10-L11 | 高 | 首屏装配可追溯 |
| H06 引导页在后续链路触发 `AppFramework` 初始化 | 账号链路 | 源码 | `PagodaBuy/PagodaBuy/sources/UI/main/GuidePageViewController.m` | `10_flow_launch.md` 主序列 L12；`10_flow_account.md` A2 | 高 | 启动与账号链路衔接点 |
| H07 账号/用户模块在 `didInjected` 后纳入消息分发 | 账号链路 | 源码 | `PagodaBuy/PagodaBuy/sources/common/PGDCore/PGDCore.m` | `10_flow_account.md` A1 | 高 | 账号域模块接入证据 |
| H08 会话恢复逻辑在 `initAppFrameworkCompletion` 中触发 | 账号链路 | 源码 | `PagodaBuy/PagodaBuy/sources/appframework/AppFramework.m` | `10_flow_account.md` A3 | 高 | 依赖网络可达与资源加载 |
| H09 `UserManager initUserInfo` 按本地用户状态更新请求头 | 账号链路 | 源码 | `PagodaBuy/PagodaBuy/sources/module/user/UserManager.m` | `10_flow_account.md` A4 | 高 | 会话头治理点 |
| H10 验证码登录通过 `BusinessProxyBridge` 异步请求 | 账号链路 | 源码 | `PagodaBuy/PagodaBuy/sources/module/user/UserManager.m`；`PagodaBuy/PagodaBuy/sources/module/BusinessProxyBridge.h` | `10_flow_account.md` A5 | 高 | 账号请求桥接化 |
| H11 一键登录使用 `loginToken` 调 `oneClickLoginPath` | 账号链路 | 源码 | `PagodaBuy/PagodaBuy/sources/module/user/UserManager.m` | `10_flow_account.md` A6 | 高 | 登录形态可区分 |
| H12 账号域功能（如发票）统一走 `BusinessProxyBridge` | 模块解耦 | 源码 | `PagodaBuy/PagodaBuy/sources/module/account/AccountManager.m` | `10_flow_account.md` A7 | 高 | 业务接口抽象一致 |
| H13 一键登录 SDK 初始化入口在 `AppFramework`，调用点在主界面 | 工程化 | 源码 | `PagodaBuy/PagodaBuy/sources/appframework/AppFramework.m`；`PagodaBuy/PagodaBuy/sources/UI/main/MainViewController.m` | `10_flow_account.md` A8-A9 | 高 | 方法体与调用点均可定位 |
| H14 `AppDelegate` 对闪验仅见 import，不能单独证明冷启动即初始化 | 稳定性/风险意识 | 源码 | `PagodaBuy/PagodaBuy/AppDelegate.mm` | `10_flow_account.md` §6 | 低 | 仅 import 无完整调用链 |
| H15 支付入口 `PGDAppPayCore` 内含微信/支付宝注册与支付请求编排 | 支付链路 | 源码 | `PagodaBuy/PagodaBuy/sources/module/AppPayCore/PGDAppPayCore.m` | `10_flow_payment.md` P1-P2 | 高 | 支付核心编排点 |
| H16 招行支付能力由 `zhPay` 分类封装 URL 跳转 | 支付链路 | 源码 | `PagodaBuy/PagodaBuy/sources/module/zhPay/UIViewController+ZhPay.m` | `10_flow_payment.md` P4 | 高 | H5/App 跳转辅助 |
| H17 多个 UI 业务点直接委托 `PayControlEngine` | 支付链路 | 源码 | `PagodaBuy/PagodaBuy/sources/UI/Vegetables/VegCartPage/VegPayHelper/VegPayHelper.m`；`PagodaBuy/PagodaBuy/sources/UI/GroupBuy/PGDGroupBuyOrderDetailController.m` | `10_flow_payment.md` P5-P6 | 高 | 调用分布在至少两个场景 |
| H18 工程级 workspace 文件可见主工程工作区配置 | 工程化 | 工程文件 | `PagodaBuy/PagodaBuy.xcodeproj/project.xcworkspace/contents.xcworkspacedata` | `10_flow_payment.md` P6 | 高 | 工作区配置证据 |
| H19 支付子工程 `pbxproj` 明确包含 `ProxyService.framework` / `Social.framework` 依赖 | 工程化 | 工程文件 | `AppPayControlEngine/AppPayControlEngine.xcodeproj/project.pbxproj` | `10_flow_payment.md` P7-P8 | 高 | 子工程依赖关系可见 |
| H20 `PodFile` 为 `AppPayControlEngine` 声明独立 target | 工程化 | PodFile | `PodFile` | `10_flow_payment.md` 边界说明 | 高 | 与 workspace/pbxproj 形成三点互证 |

