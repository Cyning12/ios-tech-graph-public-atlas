# RESUME-EVIDENCE-MATRIX-step03 — 简历素材矩阵（流程证据版）

| 关键词（英文或中英） | 能力域 | 证据路径（1–3 个） | 一句话事实（≤50 字） | 对外表述级别 | 对应流程链路 | 备注 |
|---|---|---|---|---|---|---|
| App Launch Pipeline | 架构设计 | `PagodaBuy/PagodaBuy/main.m`；`PagodaBuy/PagodaBuy/AppDelegate.mm` | 启动链以 `UIApplicationMain -> AppDelegate` 组织 | 可写简历 | 启动 L1-L3 | 静态结论 |
| Startup Guard | 稳定性/风险意识 | `PagodaBuy/PagodaBuy/sources/common/Utilities/Utilities.m` | 启动早期有安全校验并存在退出分支 | 仅面试展开 | 启动 L4 | 行为命中需运行时验证 |
| PGDCore Loader | 架构设计 | `PagodaBuy/PagodaBuy/sources/common/PGDCore/PGDCore.m` | 启动主链由 `PGDCore load` 进入模块装配 | 可写简历 | 启动 L5-L7 |  |
| Dependency Injection | 模块解耦 | `PagodaBuy/PagodaBuy/sources/common/PGDInjector/PGDInjector.m` | 自动创建/注入与 `didInjected` 回调形成注入闭环 | 可写简历 | 启动 L6-L7 |  |
| Router Registration | 模块解耦 | `PagodaBuy/PagodaBuy/sources/common/PGDCore/PGDCore.m` | 注入后集中注册路由与消息分发 | 可写简历 | 启动 L7 |  |
| RootWindow Composition | 架构设计 | `PagodaBuy/PagodaBuy/sources/UI/main/RootWindow.m` | 根窗口统一组装导航与引导页入口 | 可写简历 | 启动 L10-L11 |  |
| GuidePage Bootstrap | 架构设计 | `PagodaBuy/PagodaBuy/sources/UI/main/GuidePageViewController.m` | 引导页触发框架初始化而非在启动函数尾部硬塞 | 仅面试展开 | 启动 L12/账号 A2 |  |
| Account Message Wiring | 账号链路 | `PagodaBuy/PagodaBuy/sources/common/PGDCore/PGDCore.m` | 账号/用户模块在注入完成后接入分发器 | 可写简历 | 账号 A1 |  |
| Session Restore | 账号链路 | `PagodaBuy/PagodaBuy/sources/appframework/AppFramework.m` | 网络可达后初始化用户会话并恢复登录态 | 可写简历 | 账号 A3 |  |
| User Token Header | 账号链路 | `PagodaBuy/PagodaBuy/sources/module/user/UserManager.m` | 按本地用户状态维护 `userToken` 请求头 | 可写简历 | 账号 A4 |  |
| SMS Login Bridge | 账号链路 | `PagodaBuy/PagodaBuy/sources/module/user/UserManager.m`；`PagodaBuy/PagodaBuy/sources/module/BusinessProxyBridge.h` | 验证码登录请求通过桥接层异步发出 | 可写简历 | 账号 A5 |  |
| One-click Login Token | 账号链路 | `PagodaBuy/PagodaBuy/sources/module/user/UserManager.m` | 一键登录以 `loginToken` 访问专用接口路径 | 可写简历 | 账号 A6 |  |
| Account Domain Bridge | 模块解耦 | `PagodaBuy/PagodaBuy/sources/module/account/AccountManager.m` | 账号域能力统一通过桥接构建请求 | 可写简历 | 账号 A7 |  |
| CL_ShanYanSDK Init | 工程化 | `PagodaBuy/PagodaBuy/sources/appframework/AppFramework.m` | 一键登录 SDK 初始化封装在框架层方法中 | 仅面试展开 | 账号 A8 |  |
| ShanYan Call Site | 账号链路 | `PagodaBuy/PagodaBuy/sources/UI/main/MainViewController.m` | 主界面存在调用 `registerShanYanSDK` 的证据 | 可写简历 | 账号 A9 |  |
| Import-only Risk Flag | 稳定性/风险意识 | `PagodaBuy/PagodaBuy/AppDelegate.mm` | 仅 import 无完整调用链时显式降置信度 | 可写简历 | 账号 §6 | 证据表达规范 |
| Pay Orchestration | 支付链路 | `PagodaBuy/PagodaBuy/sources/module/AppPayCore/PGDAppPayCore.m` | 支付核心统一编排多支付渠道前置能力 | 可写简历 | 支付 P1-P2 |  |
| CMB Payment Helper | 支付链路 | `PagodaBuy/PagodaBuy/sources/module/zhPay/UIViewController+ZhPay.m` | 招行支付能力由分类封装跳转行为 | 可写简历 | 支付 P4 |  |
| PayControlEngine Usage | 支付链路 | `PagodaBuy/PagodaBuy/sources/UI/Vegetables/VegCartPage/VegPayHelper/VegPayHelper.m`；`PagodaBuy/PagodaBuy/sources/UI/GroupBuy/PGDGroupBuyOrderDetailController.m` | 两条业务线直接调用 `PayControlEngine` | 可写简历 | 支付 P5-P6 |  |
| Workspace Config Evidence | 工程化 | `PagodaBuy/PagodaBuy.xcodeproj/project.xcworkspace/contents.xcworkspacedata` | 工程工作区配置文件可定位且可读取 | 可写简历 | 支付 P6/跨流程 |  |
| Pay Engine Dependency Evidence | 工程化 | `AppPayControlEngine/AppPayControlEngine.xcodeproj/project.pbxproj` | 支付子工程 `pbxproj` 含关键 framework 依赖 | 可写简历 | 支付 P7-P8 |  |
| Pod Target Split | 工程化 | `PodFile` | PodFile 对支付引擎声明独立 target | 可写简历 | 支付 边界说明 |  |
| Classic AppDelegate Lifecycle | 架构设计 | `docs/spec/SPEC-iOS-Legacy-00-Overview.md` | SPEC 归档经典 `AppDelegate + window` 生命周期 | 可写简历 | 启动链总览 | 需与源码互证 |
| BusinessProxy Abstraction | 模块解耦 | `PagodaBuy/PagodaBuy/sources/module/BusinessProxyBridge.h` | 主 App 与代理子工程通过桥接类型隔离 | 可写简历 | 账号 A5/A7，支付 P2 |  |
| Remote Notification Option | 工程化 | `PagodaBuy/PagodaBuy/AppDelegate.mm` | 启动阶段注入远程通知启动参数 | 可写简历 | 启动 L8 |  |
| Web Cookie/UA Init | 工程化 | `PagodaBuy/PagodaBuy/AppDelegate.mm` | 启动链初始化 Cookie 与 WebView UA | 可写简历 | 启动 L8 |  |
| Analytics Conditional Gate | 稳定性/风险意识 | `PagodaBuy/PagodaBuy/AppDelegate.mm` | 分析 SDK 受宏条件控制，非无条件执行 | 可写简历 | 启动 L9 |  |
| Team ID in Code Sign Check | 稳定性/风险意识 | `PagodaBuy/PagodaBuy/sources/common/Utilities/Utilities.m`；`docs/spec/SPEC-iOS-Legacy-00-Overview.md` | 安全校验含 Team ID 比对逻辑 | 需负责人确认 | 启动 L4 | 涉及内部标识 |
| Bugly dSYM Script | 工程化 | `docs/spec/SPEC-iOS-Legacy-00-Overview.md` | SPEC 已记录构建阶段存在 Bugly 符号上传脚本 | 需负责人确认 | 跨流程支撑 | 脚本含敏感配置位 |
| Cross-Flow Evidence Indexing | 架构设计 | `docs/tasks/step-03/artifacts/FLOW-TO-HIGHLIGHT-MAP-step03.md` | 流程证据可反查到亮点与简历素材 | 可写简历 | 启动/账号/支付 | Step03 新增产物能力 |

