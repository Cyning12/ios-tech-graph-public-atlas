# 10_flow_payment — 主 App 支付相关与 AppPayControlEngine 边界（静态）

> **说明**：均为 **静态推断**（主工程 `AppPayCore`/`zhPay`、桥接、`project.pbxproj`、workspace、子工程 `AppPayControlEngine` 头段），**未运行 App**、未完整阅读子工程全部源码。

## 1. 边界说明

| 单元 | 角色（静态） | 证据 |
|------|----------------|------|
| `sources/module/AppPayCore/` | 主 App 内支付编排：`PGDAppPayCore` 调微信/支付宝/招行等前置注册与 `BusinessProxyBridge` 同步/异步支付接口 | `PagodaBuy/PagodaBuy/sources/module/AppPayCore/PGDAppPayCore.m` |
| `sources/module/zhPay/` | 招行一网通 **H5/App 跳转** 辅助（`UIViewController+ZhPay`：`netPayApp:`、`CHECK_INSTALL_URL`） | `PagodaBuy/PagodaBuy/sources/module/zhPay/UIViewController+ZhPay.m` |
| `AppPayControlEngine` **工程** | 独立 Xcode 工程，产物为 `AppPayControlEngine.framework`；源码侧可见 `PayControlEngine`、`PrePayReq` 等；**CocoaPods** 在根 `PodFile` 有 `target 'AppPayControlEngine'` | `AppPayControlEngine/AppPayControlEngine.xcodeproj/project.pbxproj`、`PodFile` L61–62 |
| Workspace | 工作区并列引用主工程与该子工程 | `PagodaBuy.xcworkspace/contents.xcworkspacedata` |
| 主工程链接 | PagodaBuy target 编译 `PGDAppPayCore.m`，Frameworks 组含 `AppPayControlEngine.framework` 引用项 | `PagodaBuy/PagodaBuy.xcodeproj/project.pbxproj`（见下表行） |

主 App 业务代码中 **直接** 使用 `PayControlEngine` 的示例（与 `PGDAppPayCore` 并存）：`VegPayHelper.m`、`PGDGroupBuyOrderDetailController.m` 内 `[[PayControlEngine sharedInstance] pay:...]`（静态检索命中）。

## 2. 主序列（概念序 + 证据）

| 序号 | 步骤 | 文件路径 + 符号/方法 |
|------|------|----------------------|
| P1 | 下单支付入口之一：`PGDAppPayCore` 在支付前注册微信/支付宝 SDK | `PagodaBuy/PagodaBuy/sources/module/AppPayCore/PGDAppPayCore.m`：`+payOrder:type:walletAmount:complation:callback:` 内 `registerWxSDK` / `registerAliSDK` |
| P2 | 同步中台访问：构建 `MessageReq` 经 `BusinessProxyBridge` | 同上文件：`buildSyncAccessBusinessProxy:` / `buildAsyncRequest:` 多处 |
| P3 | 招行相关：主工程引入 `<CMBSDK/CMBApi.h>`（与一网通能力同文件并存） | `PagodaBuy/PagodaBuy/sources/module/AppPayCore/PGDAppPayCore.m` L13 |
| P4 | 招行 App 跳转：`UIViewController+ZhPay` | `PagodaBuy/PagodaBuy/sources/module/zhPay/UIViewController+ZhPay.m`：`-netPayApp:` |
| P5 | 买菜支付助手委托 `PayControlEngine` | `PagodaBuy/PagodaBuy/sources/UI/Vegetables/VegCartPage/VegPayHelper/VegPayHelper.m` L281–286 |
| P6 | 团购订单详情同样委托 `PayControlEngine` | `PagodaBuy/PagodaBuy/sources/UI/GroupBuy/PGDGroupBuyOrderDetailController.m` L876、L881 |
| P7 | 子工程对外头：`PayControlEngine`、`AppPayControlEngine` umbrella | `AppPayControlEngine/AppPayControlEngine.xcodeproj/project.pbxproj` `PBXBuildFile` 段 |
| P8 | 子工程链接 `ProxyService.framework` / `Social.framework` | 同上 `project.pbxproj` L19–20（摘录行号以执行日文件为准） |

## 3. Mermaid（依赖与调用方向）

```mermaid
flowchart LR
  mod_paycore["mod_paycore PGDAppPayCore"] -->|"calls"| mod_appfw["mod_appfw AppFramework registerWx Ali"]
  mod_paycore -->|"calls"| bridge_bp["bridge_bp BusinessProxyBridge"]
  mod_zhpay["mod_zhpay UIViewController+ZhPay"] -->|"calls"| sys_url["sys_url UIApplication openURL"]
  ui_vegpay["ui_vegpay VegPayHelper"] -->|"calls"| eng_pay["eng_pay PayControlEngine sharedInstance"]
  ui_group["ui_group PGDGroupBuyOrderDetailController"] -->|"calls"| eng_pay
  eng_pay -->|"depends"| fw_engine["fw_engine AppPayControlEngine.framework"]
  fw_engine -->|"depends"| fw_proxy["fw_proxy ProxyService.framework"]
  fw_engine -->|"depends"| fw_social["fw_social Social.framework"]
```

| 边 | 类型 | 证据路径 |
|----|------|----------|
| PGDAppPayCore → AppFramework | calls | `PGDAppPayCore.m` L63–64 |
| PGDAppPayCore → BusinessProxyBridge | calls | `PGDAppPayCore.m` 多处 `buildSync`/`buildAsync` |
| VegPayHelper → PayControlEngine | calls | `VegPayHelper.m` L281–286 |
| AppPayControlEngine → Proxy/Social | depends | `AppPayControlEngine/.../project.pbxproj` |

## 4. 证据表

| 步骤序号 | 叙述 | 证据路径 |
|----------|------|----------|
| P1 | 主 App 支付核心实现文件 | `PagodaBuy/PagodaBuy/sources/module/AppPayCore/PGDAppPayCore.m` |
| P2 | 招行 SDK import | `PagodaBuy/PagodaBuy/sources/module/AppPayCore/PGDAppPayCore.m` |
| P3 | 招行 URL 跳转封装 | `PagodaBuy/PagodaBuy/sources/module/zhPay/UIViewController+ZhPay.m` |
| P4 | 使用 `PayControlEngine` 的 UI 路径 | `PagodaBuy/PagodaBuy/sources/UI/Vegetables/VegCartPage/VegPayHelper/VegPayHelper.m` |
| P5 | 同上（团购） | `PagodaBuy/PagodaBuy/sources/UI/GroupBuy/PGDGroupBuyOrderDetailController.m` |
| P6 | Workspace 并列子工程 | `PagodaBuy.xcworkspace/contents.xcworkspacedata` |
| P7 | 主工程包含 `PGDAppPayCore.m` 编译单元 | `PagodaBuy/PagodaBuy.xcodeproj/project.pbxproj`（`PGDAppPayCore.m in Sources`） |
| P8 | 主工程 Frameworks 引用 `AppPayControlEngine.framework` | `PagodaBuy/PagodaBuy.xcodeproj/project.pbxproj`（`AppPayControlEngine.framework` `PBXFileReference`） |

> **注**：`project.pbxproj` 中 `AppPayControlEngine.framework` 的 `path` 可能指向本机 DerivedData（工程文件历史遗留）；**链接关系**仍以 `PBXBuildFile` / `Frameworks` 组为准，不代表当前磁盘该绝对路径必存在。

## 5. 响应模型与子工程头

- `PagodaBuy/PagodaBuy/sources/module/AppPayCore/Responses/PGDAppPayModel.h` 含 `#import <ProxyService/ProxyService.h>`，表明支付响应模型与 **ProxyService** 类型体系对齐（静态 import 证据）。

---

*交叉索引：`docs/tasks/step-02/artifacts/CROSS-REF-SPEC-step02.md`。*
