# TECH-HIGHLIGHTS-step01 — 技术亮点（证据表）

> 分类锚点供 `01_struct.md` 引用：`#语言与混编` `#依赖管理` `#应用结构` `#模块化与解耦` `#横切能力` `#扩展与多Target` `#构建与脚本`

---

## 语言与混编 {#语言与混编}

| 亮点陈述（客观） | 分类 | 证据类型 | 证据路径 | 可写入简历的草稿句（可选） | 置信度 |
|------------------|------|----------|----------|---------------------------|--------|
| 主工程同时编译 `.m` / `.mm` / `.swift` | 语言与混编 | pbxproj | `PagodaBuy/PagodaBuy.xcodeproj/project.pbxproj`（PBXBuildFile 段含 `.swift` / `.mm`） | 老栈 ObjC 与 Swift 5 混编交付业务模块 | 高 |
| Swift 5.0 + ObjC 桥接头 | 语言与混编 | pbxproj | `PagodaBuy/PagodaBuy.xcodeproj/project.pbxproj`（`SWIFT_VERSION = 5.0`、`SWIFT_OBJC_BRIDGING_HEADER`） | 通过 Bridging Header 渐进引入 Swift | 高 |
| `AppDelegate` 为 `.mm` 并 import 生成 Swift 头 | 语言与混编 | 源码 | `PagodaBuy/PagodaBuy/AppDelegate.mm`（`#import "PagodaBuy-Swift.h"`） | 启动链 ObjC++ 侧消费 Swift 模块 | 高 |

---

## 依赖管理 {#依赖管理}

| 亮点陈述（客观） | 分类 | 证据类型 | 证据路径 | 可写入简历的草稿句（可选） | 置信度 |
|------------------|------|----------|----------|---------------------------|--------|
| CocoaPods 1.14.3 锁定多业务 Pod | 依赖管理 | Podfile.lock | `Podfile.lock` 末尾 `COCOAPODS: 1.14.3` | 使用 CocoaPods 管理十余个第三方库版本 | 高 |
| 主 target 声明地图、神策、极光、COS 等 | 依赖管理 | PodFile | `PodFile`（`BaiduMapKit`、`SensorsAnalyticsSDK`、`JPush`、`QCloudCOSXML` 等） | Podfile 分层声明地图/埋点/推送/云存储依赖 | 高 |
| 多子工程 target（Social / Proxy / 支付引擎）与主仓同 workspace | 依赖管理 | PodFile + workspace | `PodFile`（`ProxyService`、`AppPayControlEngine`、`Social`）；`PagodaBuy.xcworkspace/contents.xcworkspacedata` | 单仓多 Xcode 工程由 workspace 聚合 | 高 |
| 一键登录 `CL_ShanYanSDK` 在源码 import，根 Podfile 未声明 | 依赖管理 | 源码 + PodFile | `PagodaBuy/PagodaBuy/AppDelegate.mm`；`PodFile`（无该 pod 名） | 部分 SDK 以 vendored/framework 路径集成，与 Pod 并存 | 高 |
| `post_install` 对 QCloudCore 头文件打补丁 | 依赖管理 | PodFile | `PodFile` 第 78–91 行 `post_install` | 用 CocoaPods hook 修复上游头文件缺失 import | 高 |

---

## 应用结构 {#应用结构}

| 亮点陈述（客观） | 分类 | 证据类型 | 证据路径 | 可写入简历的草稿句（可选） | 置信度 |
|------------------|------|----------|----------|---------------------------|--------|
| 经典 `UIApplicationMain` + `AppDelegate` 入口 | 应用结构 | 源码 | `PagodaBuy/PagodaBuy/main.m` | 非 SceneDelegate 的经典 Application 生命周期 | 高 |
| 冷启动创建 `RootWindow` 并 `makeKeyAndVisible` | 应用结构 | 源码 | `PagodaBuy/PagodaBuy/AppDelegate.mm` | 在 `didFinishLaunching` 内装配根窗口 | 高 |
| 根窗口链：`MyNavViewController` → `GuidePageViewController` | 应用结构 | 源码 + SPEC | `PagodaBuy/PagodaBuy/sources/UI/main/RootWindow.m`；`docs/spec/SPEC-iOS-Legacy-00-Overview.md` 附录 Z | 首屏由自定义 `RootWindow` 与导航控制器装配 | 高 |
| 全仓 `PagodaBuy/` 下无 `SceneDelegate` / `UIApplicationSceneManifest` 字符串（SPEC 已记） | 应用结构 | SPEC | `docs/spec/SPEC-iOS-Legacy-00-Overview.md` §C.1 / 附录 Z | 未采用 UIScene 委托模式（文档化静态结论） | 中 |

---

## 模块化与解耦 {#模块化与解耦}

| 亮点陈述（客观） | 分类 | 证据类型 | 证据路径 | 可写入简历的草稿句（可选） | 置信度 |
|------------------|------|----------|----------|---------------------------|--------|
| `PGDCore` 使用 `PGDInjector` 执行 `executeAutoCreate` / `executeAutoInject` | 模块化与解耦 | 源码 | `PagodaBuy/PagodaBuy/sources/common/PGDCore/PGDCore.m` | 启动阶段集中依赖注入装配 | 高 |
| `didInjected` 注册多 scheme 路由并绑定 `messageEngine` 等 | 模块化与解耦 | 源码 | `PagodaBuy/PagodaBuy/sources/common/PGDCore/PGDCore.m` | 路由 scheme 互注册与消息引擎绑定在同一生命周期 | 高 |
| 本地路由实现：`CyRouter` / `RouteEntry` / `LocalGloberRouter` | 模块化与解耦 | 源码 | `PagodaBuy/PagodaBuy/sources/module/LocalGloberRouter/CyRouter/CyRouter.h`；`RouteEntry.h`；`LocalGloberRouter.h` | 维护本地 URL 路由表与入口组件 | 高 |
| `BusinessProxyBridge` 依赖 `ProxyService` 协议类型 | 模块化与解耦 | 源码 | `PagodaBuy/PagodaBuy/sources/module/BusinessProxyBridge.h` | 主 App 通过桥接类型调用子工程 Proxy 抽象 | 高 |

---

## 横切能力 {#横切能力}

| 亮点陈述（客观） | 分类 | 证据类型 | 证据路径 | 可写入简历的草稿句（可选） | 置信度 |
|------------------|------|----------|----------|---------------------------|--------|
| 启动早期 `Utilities safeActionWithAppDelegate`（安全/越狱等） | 横切 | 源码 | `PagodaBuy/PagodaBuy/AppDelegate.mm`；`PagodaBuy/PagodaBuy/sources/common/Utilities/Utilities.m` | 启动首段接入安全自检（详见 SPEC 假设表） | 高 |
| IQKeyboardManager + YYTextView 通知注册 | 横切 | 源码 | `PagodaBuy/PagodaBuy/AppDelegate.mm` | 全局键盘管理与富文本编辑联动 | 高 |
| `RemoteNotificationService` 配置推送启动参数 | 横切 | 源码 | `PagodaBuy/PagodaBuy/AppDelegate.mm` | 冷启动注入远程通知 options | 高 |
| `CookieManager` / `WebContainerViewController` UA | 横切 | 源码 | `PagodaBuy/PagodaBuy/AppDelegate.mm` | WebView Cookie 与用户代理由启动链初始化 | 高 |
| `ZXRequestBlock` 与 `SystemConfigHelper` 分支控制代理 | 横切 | 源码 | `PagodaBuy/PagodaBuy/AppDelegate.mm` | 非 Settings.bundle 环境下关闭 HTTP 代理 | 高 |
| 条件编译下神策注册 | 横切 | 源码 | `PagodaBuy/PagodaBuy/AppDelegate.mm`（`IS_NORMAL_MODEL`） | 正式包路径注册神策 SDK | 中 |
| 工程内集成百度地图相关 Pod | 横切 | PodFile | `PodFile`（`BaiduMapKit`、`BMKLocationKit`） | 地图与定位能力由 Pod 引入 | 高 |
| 腾讯云 COS Pod | 横切 | PodFile | `PodFile`（`QCloudCOSXML`） | 对象存储上传走 QCloud 官方 Pod | 高 |

---

## 扩展与多 Target {#扩展与多Target}

| 亮点陈述（客观） | 分类 | 证据类型 | 证据路径 | 可写入简历的草稿句（可选） | 置信度 |
|------------------|------|----------|----------|---------------------------|--------|
| `NotificationService` target 使用 GTExtensionSDK（Podfile） | 扩展与多 Target | PodFile | `PodFile` 第 72–76 行 | 通知服务扩展单独最低平台与 Pod 依赖 | 高 |
| Workspace 含 Pods 与多个业务子工程 | 扩展与多 Target | workspace | `PagodaBuy.xcworkspace/contents.xcworkspacedata` | Workspace 聚合主 App、子工程与 Pods | 高 |

---

## 构建与脚本 {#构建与脚本}

| 亮点陈述（客观） | 分类 | 证据类型 | 证据路径 | 可写入简历的草稿句（可选） | 置信度 |
|------------------|------|----------|----------|---------------------------|--------|
| 主 target 含 `[CP] Check Pods Manifest.lock` 与 `[CP] Copy Pods Resources` | 构建与脚本 | pbxproj | `PagodaBuy/PagodaBuy.xcodeproj/project.pbxproj`（检索 `[CP]`） | 标准 CocoaPods 编译期校验与资源拷贝 | 高 |
| `ENABLE_BITCODE = NO` | 构建与脚本 | pbxproj | `PagodaBuy/PagodaBuy.xcodeproj/project.pbxproj` | Bitcode 已关闭，适配当前分发链 | 高 |
| 工程级 `EXCLUDED_ARCHS` 排除 armv7/armv7s，与 `VALID_ARCHS` 并存 | 构建与脚本 | pbxproj | `PagodaBuy/PagodaBuy.xcodeproj/project.pbxproj` | 架构裁剪与多架构列表并存（需按 Xcode 版本验证构建） | 高 |
| Bugly dSYM 上传 Run Script（含 `java`、curl、固定占位符式配置） | 构建与脚本 | pbxproj | `PagodaBuy/PagodaBuy.xcodeproj/project.pbxproj`（`shellScript` 内含 `Bugly`/`buglySymboliOS.jar`） | 构建末尾上传符号表，依赖本机 Java 与 jar | 高 |

> **风险说明**：Bugly 脚本内含 **硬编码 App ID/Key**（工程静态事实）；对外文档或简历应 **不写** 具体密钥，由负责人决定是否脱敏或改环境变量（见简历矩阵「需负责人确认」）。
