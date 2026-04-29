# RESUME-EVIDENCE-MATRIX-step01 — 简历素材矩阵

| 关键词（英文或中英） | 能力域 | 证据路径（1–3 个） | 一句话事实（≤50 字） | 对外表述级别 | 备注 |
|----------------------|--------|-------------------|----------------------|--------------|------|
| Objective-C | 语言 | `PagodaBuy/PagodaBuy/AppDelegate.mm` | 主启动与大量业务以 ObjC/ObjC++ 源文件组织 | 可写简历 | |
| Swift 5 / 混编 | 语言 | `PagodaBuy/PagodaBuy.xcodeproj/project.pbxproj`；`PagodaBuy/PagodaBuy/AppDelegate.mm` | 工程设置 Swift 5.0，AppDelegate import 生成 Swift 头 | 可写简历 | |
| Bridging Header | 语言 | `PagodaBuy/PagodaBuy.xcodeproj/project.pbxproj` | `SWIFT_OBJC_BRIDGING_HEADER` 指向 `PagodaBuy-Bridging-Header.h` | 可写简历 | |
| CocoaPods | 工程化 | `PodFile`；`Podfile.lock` | 根 Podfile 声明主 target 与多子工程 target，lock 锁定版本 | 可写简历 | |
| Workspace 多工程 | 工程化 | `PagodaBuy.xcworkspace/contents.xcworkspacedata` | Workspace 引用主工程、Pods、Logger、Social 等 xcodeproj | 可写简历 | |
| 依赖注入 PGDInjector | 架构 | `PagodaBuy/PagodaBuy/sources/common/PGDCore/PGDCore.m` | `PGDCore load` 调用 injector 的自动创建与自动注入 | 可写简历 | |
| 路由 CyRouter | 架构 | `PagodaBuy/PagodaBuy/sources/module/LocalGloberRouter/CyRouter/CyRouter.h` | 本地/合作方路由目录含 CyRouter 与 RouteEntry 模型 | 可写简历 | |
| 消息分发 businessMessageDispath | 架构 | `PagodaBuy/PagodaBuy/sources/common/PGDCore/PGDCore.m` | `didInjected` 将 `messageEngine` 与多 Manager 注册到分发器 | 仅面试展开 | 需结合 MessageEngine 读法 |
| BusinessProxyBridge | 集成 | `PagodaBuy/PagodaBuy/sources/module/BusinessProxyBridge.h` | 头文件 import `ProxyService` 并声明同步/异步构建请求 API | 可写简历 | |
| ProxyService 子工程 | 集成 | `ProxyService/ProxyService.xcodeproj`；`PagodaBuy.xcworkspace/contents.xcworkspacedata` | 子工程被 workspace 引用，与主 App 桥接头配合 | 可写简历 | |
| AppPayControlEngine | 集成 | `AppPayControlEngine/AppPayControlEngine.xcodeproj`；`PodFile` | Podfile 为支付引擎子工程声明 target | 可写简历 | |
| 经典 AppDelegate 启动 | 应用结构 | `PagodaBuy/PagodaBuy/main.m`；`PagodaBuy/PagodaBuy/AppDelegate.mm` | `UIApplicationMain` 指定 `AppDelegate`，未使用 SceneDelegate | 可写简历 | |
| RootWindow 根窗口 | UI | `PagodaBuy/PagodaBuy/sources/UI/main/RootWindow.m` | `initWithFrame` 内设置 `rootViewController` 为导航包装引导页 | 可写简历 | |
| IQKeyboardManager | 横切 | `PagodaBuy/PagodaBuy/AppDelegate.mm` | 启动配置 IQKeyboardManager 与 YYTextView 通知名 | 可写简历 | |
| 神策 SensorsAnalytics | 埋点 | `PodFile`；`PagodaBuy/PagodaBuy/AppDelegate.mm` | Pod 声明 SDK；`IS_NORMAL_MODEL` 下 `appFramework` 注册 | 可写简历 | |
| 极光 JPush | 推送 | `PodFile` | 主 target 声明 `pod 'JPush'` | 可写简历 | |
| 个推 GTSDK / 扩展 | 推送 | `PodFile`；`Podfile.lock` | 主 target 用 GTSDK；NotificationService 用 GTExtensionSDK | 可写简历 | |
| 百度地图 BaiduMapKit | LBS | `PodFile` | Podfile 声明 `BaiduMapKit` 与 `BMKLocationKit` | 可写简历 | |
| 腾讯云 COS | 存储 | `PodFile` | 声明 `QCloudCOSXML` 与 `QCloudCore` | 可写简历 | |
| ZXRequestBlock | 网络 | `PagodaBuy/PagodaBuy/AppDelegate.mm` | 非 Settings.bundle 时 `disableHttpProxy` | 可写简历 | |
| 远程通知 RemoteNotificationService | 推送 | `PagodaBuy/PagodaBuy/AppDelegate.mm` | 启动传入 `UIApplicationLaunchOptionsRemoteNotificationKey` | 可写简历 | |
| WebView UA / Cookie | H5 | `PagodaBuy/PagodaBuy/AppDelegate.mm` | 启动调用 `CookieManager` 与 `WebContainerViewController setWebViewUserAgent` | 可写简历 | |
| 启动安全 Utilities | 安全 | `PagodaBuy/PagodaBuy/AppDelegate.mm`；`PagodaBuy/PagodaBuy/sources/common/Utilities/Utilities.m` | 首行调用 `safeActionWithAppDelegate`（详见 SPEC 假设表） | 仅面试展开 | 行为需运行时确认 |
| NotificationService Extension | 系统能力 | `PodFile`；`docs/spec/SPEC-iOS-Legacy-00-Overview.md` §B.4 | 扩展 target 与 GTExtensionSDK 由 Podfile 声明 | 可写简历 | |
| Bitcode OFF | 构建 | `PagodaBuy/PagodaBuy.xcodeproj/project.pbxproj` | `ENABLE_BITCODE = NO` 出现在 PagodaBuy 配置段 | 可写简历 | |
| CocoaPods 脚本 Phase | 构建 | `PagodaBuy/PagodaBuy.xcodeproj/project.pbxproj` | 存在 `[CP] Check Pods Manifest.lock` 等标准 Phase | 可写简历 | |
| Bugly dSYM 脚本 | 构建/质量 | `PagodaBuy/PagodaBuy.xcodeproj/project.pbxproj` | Run Script 内含 Bugly 上传与 `/usr/bin/java` 调用 | 需负责人确认 | 脚本内含 App ID/Key，简历勿写明文 |
| 架构 EXCLUDED_ARCHS | 构建 | `PagodaBuy/PagodaBuy.xcodeproj/project.pbxproj` | 工程配置排除 armv7/armv7s 与 VALID_ARCHS 列表并存 | 仅面试展开 | 与模拟器组合需实测 |
| ReactiveObjC | 响应式 | `PodFile` | 主 target 声明 `ReactiveObjC` | 可写简历 | |
| Masonry / SnapKit | 布局 | `PodFile` | 同时声明 Auto Layout 相关库 | 可写简历 | |
| YYText / YYWebImage | UI/图片 | `PodFile` | 声明 YY 系列与 WebP 子 spec | 可写简历 | |
| 一键登录 ShanYan | 第三方登录 | `PagodaBuy/PagodaBuy/AppDelegate.mm`；`PodFile` | AppDelegate import `<CL_ShanYanSDK/CL_ShanYanSDK.h>`，根 Podfile 未列该 pod | 仅面试展开 | 低置信：集成路径为 vendored，未列全 lib 目录 |
| post_install 补丁 QCloud | 工程化 | `PodFile` | `post_install` 条件写入 `QCloudSimplePing.h` 缺失 import | 可写简历 | 修改 Pods 源码，维护需知情 |
