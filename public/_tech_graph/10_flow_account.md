# 10_flow_account — 账号、登录态与一键登录相关（静态流程）

> **说明**：结论均为 **静态推断**（阅读 `PGDCore`、`UserManager`、`AccountManager`、`AppFramework`、`BusinessProxyBridge` 等），**未运行 App**；不声称各登录 UI 变体已全部覆盖。

## 1. 范围

- **覆盖**：`PGDCore` 注入完成后对 `AccountManager` / `UserManager` 的注册；`UserManager` 的会话恢复与验证码/一键登录 API 封装；`AccountManager` 经 `BusinessProxyBridge` 的中台请求；`AppFramework` 内创蓝 SDK（一键登录）初始化入口及 **已检索到** 的调用方。
- **不覆盖**：全部登录页 VC 变体、H5 登录页、第三方账号体系的完整枚举。

## 2. 主序列（有序）

| 序号 | 步骤 | 文件路径 + 符号/方法 |
|------|------|----------------------|
| A1 | 注入完成后将账号/用户模块挂到业务消息分发 | `PagodaBuy/PagodaBuy/sources/common/PGDCore/PGDCore.m`：`-didInjected` 内 `registerMessageDispathWithModuleName:AccountManagerModule` / `UserManagerModule` |
| A2 | 首屏引导阶段拉起 `AppFramework` 初始化链 | `PagodaBuy/PagodaBuy/sources/UI/main/GuidePageViewController.m`：`-[AppFramework initAppFrameworkCompletion:]` |
| A3 | 网络可达且代理资源加载成功后恢复本地用户与会话头 | `PagodaBuy/PagodaBuy/sources/appframework/AppFramework.m`：`-[AppFramework initAppFrameworkCompletion:]` 内 `[self.userManager initUserInfo]` |
| A4 | 从本地 DAO 读用户；空则清 `userToken` 请求头；否则刷新并带 token | `PagodaBuy/PagodaBuy/sources/module/user/UserManager.m`：`-initUserInfo`（`BusinessProxy` 头、`queryUserInfoSuccess:` 等） |
| A5 | 验证码登录：组装 EMS 请求并经桥转发 | `PagodaBuy/PagodaBuy/sources/module/user/UserManager.m`：`-loginName:validateCode:success:fail:` → `[BusinessProxyBridge buildAsyncRequest:...]` |
| A6 | 一键登录：以 `loginToken` 调 `oneClickLoginPath` | `PagodaBuy/PagodaBuy/sources/module/user/UserManager.m`：`-oneKeyLogin:success:fail:` |
| A7 | 账号域发票等能力走异步桥 | `PagodaBuy/PagodaBuy/sources/module/account/AccountManager.m`：多处 `[BusinessProxyBridge buildAsyncRequest:...]`（示例：`addInvoiceWithPGDInvoiceDetail:`） |
| A8 | 创蓝 SDK 初始化（注释写明在一键登录时启动） | `PagodaBuy/PagodaBuy/sources/appframework/AppFramework.m`：`-registerShanYanSDK:`（`CLShanYanSDKManager initWithAppId: <REDACTED>:`） |
| A9 | **调用证据**：主框架在适当时机注册闪验 | `PagodaBuy/PagodaBuy/sources/UI/main/MainViewController.m` L777：`[self.appFramework registerShanYanSDK:^{...}]` |

## 3. 与子工程 / 桥接边界（静态）

- `BusinessProxyBridge` 头文件 `#import <ProxyService/ProxyService.h>`，对外 API 为同步/异步构建 `MessageReq` 的封装，见 `PagodaBuy/PagodaBuy/sources/module/BusinessProxyBridge.h`。
- **未**在本文件展开 `ProxyService` 子工程内部实现；仅记录主 App 侧 **import 与调用点**。

## 4. Mermaid（账号与桥）

```mermaid
flowchart TD
  mod_pgd_di["mod_pgd_di PGDCore didInjected"] -->|"calls"| mod_msg["mod_msg BusinessMessageDispath register account user"]
  ui_guide["ui_guide GuidePageViewController"] -->|"calls"| app_fw_init["app_fw_init AppFramework initAppFrameworkCompletion"]
  app_fw_init -->|"async"| app_fw_net["app_fw_net reachability loadProxyResServer"]
  app_fw_net -->|"calls"| mod_um_init["mod_um_init UserManager initUserInfo"]
  mod_um_init -->|"reads"| mod_um_dao["mod_um_dao UserDAO local user"]
  mod_um_login["mod_um_login UserManager loginName oneKeyLogin"] -->|"calls"| bridge_bp["bridge_bp BusinessProxyBridge buildAsyncRequest"]
  app_fw_shanyan["app_fw_shanyan AppFramework registerShanYanSDK"] -->|"depends"| pod_clsy["pod_clsy CL_ShanYanSDK vendored"]
  ui_main["ui_main MainViewController"] -->|"calls"| app_fw_shanyan
```

| 边 | 类型 | 证据路径 |
|----|------|----------|
| PGDCore → 消息分发注册 | calls | `PGDCore.m` L57–58 |
| Guide → initAppFrameworkCompletion | calls | `GuidePageViewController.m` L213 附近 |
| initAppFrameworkCompletion → initUserInfo | calls | `AppFramework.m` L102–107 |
| UserManager → BusinessProxyBridge | calls | `UserManager.m` L1052、L1091 |
| AppFramework → CL SDK | depends | `AppFramework.m` L149–162 |
| MainViewController → registerShanYanSDK | calls | `MainViewController.m` L777 |

## 5. 证据表

| 步骤序号 | 叙述 | 证据路径 |
|----------|------|----------|
| A1 | 账号/用户模块挂接业务消息 | `PagodaBuy/PagodaBuy/sources/common/PGDCore/PGDCore.m` |
| A2 | 引导页触发框架初始化 | `PagodaBuy/PagodaBuy/sources/UI/main/GuidePageViewController.m` |
| A3 | 初始化链末尾 `initUserInfo` | `PagodaBuy/PagodaBuy/sources/appframework/AppFramework.m` |
| A4 | 本地用户与请求头 | `PagodaBuy/PagodaBuy/sources/module/user/UserManager.m` |
| A5 | 验证码登录走桥 | `PagodaBuy/PagodaBuy/sources/module/user/UserManager.m` |
| A6 | 一键登录走桥 | `PagodaBuy/PagodaBuy/sources/module/user/UserManager.m` |
| A7 | 账号管理走桥 | `PagodaBuy/PagodaBuy/sources/module/account/AccountManager.m` |
| A8 | 闪验 SDK 初始化实现 | `PagodaBuy/PagodaBuy/sources/appframework/AppFramework.m` |

## 6. 一键登录 SDK 置信度

| 项 | 置信度 | 说明 |
|----|--------|------|
| `AppDelegate.mm` `#import <CL_ShanYanSDK/CL_ShanYanSDK.h>` | **低（对「是否冷启动即初始化」）** | 有 import；`didFinishLaunching` 片段未见直接调用 `CLShanYanSDKManager`，与 SPEC §B.9「Podfile 未列、vendored」一致。 |
| `AppFramework` / `MainViewController` 对 `registerShanYanSDK` | **高** | 存在明确方法体与调用方路径（见上表）。 |

---

*交叉索引：`docs/tasks/step-02/artifacts/CROSS-REF-SPEC-step02.md`。*
