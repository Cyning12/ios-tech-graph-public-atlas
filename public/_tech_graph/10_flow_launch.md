# 10_flow_launch — 冷启动与首屏（静态流程）

> **说明**：本节结论均为 **静态推断**（阅读 `main.m`、`AppDelegate.mm`、`PGDCore` / `PGDInjector`、`RootWindow.m` 等），**未运行 App**、未连接模拟器/真机；不声称已确认运行时分支是否命中。

## 1. 主序列（有序）

| 序号 | 步骤（叙述） | 文件路径 + 符号/方法 |
|------|----------------|----------------------|
| L1 | 进程入口；`RELEASE` 下可调用反调试 `ptrace` | `PagodaBuy/PagodaBuy/main.m`：`main`、`disable_gdb` |
| L2 | 创建运行循环并将 `AppDelegate` 作为 delegate 类交给系统 | `PagodaBuy/PagodaBuy/main.m`：`UIApplicationMain(..., NSStringFromClass([AppDelegate class]))` |
| L3 | 启动回调入口 | `PagodaBuy/PagodaBuy/AppDelegate.mm`：`- application:didFinishLaunchingWithOptions:` |
| L4 | 越狱 / Mach-O / 描述文件 Team ID 校验，失败路径 **可能** `exit(0)` | `PagodaBuy/PagodaBuy/sources/common/Utilities/Utilities.m`：`+safeActionWithAppDelegate:`（`AppDelegate` 首行调用） |
| L5 | 取得单例并执行核心装载 | `PagodaBuy/PagodaBuy/AppDelegate.mm`：`[PGDCore shared]`、`-[PGDCore load]` |
| L6 | 属性扫描：`AutoCreate` 实例化、`AutoInject` 注入，末尾触发 `didInjected` | `PagodaBuy/PagodaBuy/sources/common/PGDInjector/PGDInjector.m`：`-executeAutoCreateOn:`、`-executeAutoInjectOn:`（末尾 `[target didInjected]`） |
| L7 | 注入完成后：双 Router 互注册、推送/设备/Message 绑定、`RESTFULPARAM` 与业务消息分发注册（含 `accountManager` / `userManager`） | `PagodaBuy/PagodaBuy/sources/common/PGDCore/PGDCore.m`：`-didInjected` |
| L8 | Debug 清理、HUD、键盘管理、日志级别、Cookie、UA、远程通知启动参数等副作用 | `PagodaBuy/PagodaBuy/AppDelegate.mm`：`didFinishLaunchingWithOptions:` 内多段调用 |
| L9 | 条件编译宏 `IS_NORMAL_MODEL` 为真时注册神策（与 `launchOptions` 绑定） | `PagodaBuy/PagodaBuy/AppDelegate.mm`：`-[AppFramework registersensorsAnalyticsSDKWithOptions:]` |
| L10 | 创建主 `UIWindow` 并 `makeKeyAndVisible` | `PagodaBuy/PagodaBuy/AppDelegate.mm`：`[[RootWindow alloc] initWithFrame:...]` |
| L11 | 首屏：`RootWindow` 以 `MyNavViewController` 包一层 `GuidePageViewController` | `PagodaBuy/PagodaBuy/sources/UI/main/RootWindow.m`：`-initWithFrame:` |
| L12 | 后续业务 SDK 与用户会话恢复在引导页路径中触发（非 `didFinishLaunching` 同步尾部） | `PagodaBuy/PagodaBuy/sources/UI/main/GuidePageViewController.m` L213：`[self.appFramework initAppFrameworkCompletion:...]` |

## 2. Mermaid（启动主链）

边标注采用 `docs/_tech_graph/99_mermaid_protocol.md` 约定。

```mermaid
flowchart TD
  app_main["app_main main()"] -->|"calls"| app_uiapp["app_uiapp UIApplicationMain"]
  app_uiapp -->|"creates"| app_delegate["app_delegate AppDelegate"]
  app_delegate -->|"calls"| util_safe["util_safe Utilities safeActionWithAppDelegate"]
  util_safe -->|"may_exit"| sys_exit["sys_exit 进程可能终止"]
  app_delegate -->|"calls"| mod_core_load["mod_core_load PGDCore load"]
  mod_core_load -->|"calls"| mod_inj_create["mod_inj_create PGDInjector executeAutoCreateOn"]
  mod_inj_create -->|"calls"| mod_inj_inject["mod_inj_inject PGDInjector executeAutoInjectOn"]
  mod_inj_inject -->|"calls"| mod_core_di["mod_core_di PGDCore didInjected"]
  app_delegate -->|"calls"| app_debug["app_debug PGBDebugService HUD 键盘等"]
  app_delegate -->|"reads"| app_launchopt["app_launchopt launchOptions 存 PGDCore"]
  app_delegate -->|"calls"| app_sensors["app_sensors AppFramework registersensorsAnalyticsSDKWithOptions 条件"]
  app_delegate -->|"creates"| app_rootwin["app_rootwin RootWindow initWithFrame"]
  app_rootwin -->|"creates"| app_nav["app_nav MyNavViewController + GuidePageViewController"]
```

| 边 | 类型 | 证据路径 |
|----|------|----------|
| main → UIApplicationMain | calls | `PagodaBuy/PagodaBuy/main.m` |
| UIApplicationMain → AppDelegate | creates（系统） | 同上 + `AppDelegate.mm` |
| AppDelegate → safeAction | calls | `AppDelegate.mm` L59、`Utilities.m` L106 |
| safeAction → exit | may_exit | `Utilities.m` L106–113 |
| AppDelegate → PGDCore load | calls | `AppDelegate.mm` L60–61、`PGDCore.m` L41–44 |
| load → injector | calls | `PGDCore.m`、`PGDInjector.m` L30–124 |
| executeAutoInjectOn → didInjected | calls | `PGDInjector.m` L124 |
| didInjected 内容 | calls / depends | `PGDCore.m` L46–67 |
| RootWindow 首屏 | creates | `RootWindow.m` L30–35 |

## 3. 证据表（步骤 ↔ 路径）

| 步骤序号 | 叙述 | 证据路径 |
|----------|------|----------|
| 1 | `main` 入口与 `AppDelegate` 类名 | `PagodaBuy/PagodaBuy/main.m` |
| 2 | `didFinishLaunchingWithOptions:` 为启动主逻辑 | `PagodaBuy/PagodaBuy/AppDelegate.mm` |
| 3 | 安全校验与 `exit` | `PagodaBuy/PagodaBuy/sources/common/Utilities/Utilities.m` |
| 4 | `PGDCore` 单例与 `load` | `PagodaBuy/PagodaBuy/sources/common/PGDCore/PGDCore.m` |
| 5 | 注入器自动创建/注入与 `didInjected` 收尾 | `PagodaBuy/PagodaBuy/sources/common/PGDInjector/PGDInjector.m` |
| 6 | 路由与消息模块绑定 | `PagodaBuy/PagodaBuy/sources/common/PGDCore/PGDCore.m` `-didInjected` |
| 7 | 远程通知启动参数 | `PagodaBuy/PagodaBuy/AppDelegate.mm` L86 |
| 8 | 神策注册（宏条件） | `PagodaBuy/PagodaBuy/AppDelegate.mm` L89–91 |
| 9 | `RootWindow` 与首屏 VC | `PagodaBuy/PagodaBuy/sources/UI/main/RootWindow.m` |
| 10 | `willFinishLaunching` 注册终止通知 | `PagodaBuy/PagodaBuy/AppDelegate.mm` L112–118 |

## 4. 静态可读分支（条件 / 证据 / 说明）

| 条件 | 证据路径 | 说明 |
|------|----------|------|
| `#ifdef RELEASE` 时 `disable_gdb()` | `PagodaBuy/PagodaBuy/main.m` L25–26 | 仅 Release 配置编译进产物；Debug 行为以实际 `xcconfig` 为准。 |
| `IS_NORMAL_MODEL` 为真才调用神策注册 | `PagodaBuy/PagodaBuy/AppDelegate.mm` L89–91 | 宏定义未在本文件展开；以工程预编译头/宏真源为准。 |
| `SystemConfigHelper isExistingSettingBundle` 为假时禁用 HTTP 代理 | `PagodaBuy/PagodaBuy/AppDelegate.mm` L103–106 | 与 `ZXRequestBlock` 联用；**未验证** Settings.bundle 在运行包内是否必存在。 |
| `NSUserDefaultsBool(PGBDebugCenterSwitch)` 为三击手势挂调试入口 | `PagodaBuy/PagodaBuy/sources/UI/main/RootWindow.m` L36–38 | 首屏窗口级调试入口，与业务引导并行。 |

---

*与 `docs/spec/SPEC-iOS-Legacy-00-Overview.md` §C.1 对齐；细节增量见 `docs/tasks/step-02/artifacts/CROSS-REF-SPEC-step02.md`。*
