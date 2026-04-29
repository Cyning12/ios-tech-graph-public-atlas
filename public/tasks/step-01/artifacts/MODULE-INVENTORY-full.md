# MODULE-INVENTORY-full — Step 01 全量模块清单

> 核验方式：2026-04-29 对 `PagodaBuy/PagodaBuy/sources/`、`sources/module/`、`sources/common/` 执行 `ls -1` 枚举；代表符号经 `rg "@interface"` 在对应路径下抽样（见各「证据」列）。

表头：| 相对路径 | 类型(dir/file) | 职责简述（≤40 字） | 代表符号或文件名 | 证据（路径） |

---

## 1. `sources/` 一级子目录

| 相对路径 | 类型 | 职责简述 | 代表符号或文件名 | 证据 |
|----------|------|----------|------------------|------|
| PagodaBuy/PagodaBuy/sources/appframework/ | dir | 应用级聚合：账号/内容/定位与神策等生命周期 | AppFramework | `sources/appframework/AppFramework.h` |
| PagodaBuy/PagodaBuy/sources/common/ | dir | 横切：核心启动、注入、工具、网络/UI 基础库 | PGDCore | `sources/common/PGDCore/PGDCore.h` |
| PagodaBuy/PagodaBuy/sources/config/ | dir | 应用配置项与全局开关封装 | AppSettings | `sources/config/AppSettings.h` |
| PagodaBuy/PagodaBuy/sources/localFiles/ | dir | 本地打包资源（本环境仅见图片，无源码） | inTimeGoods_brandwallPic.png | `sources/localFiles/inTimeGoods_brandwallPic.png` |
| PagodaBuy/PagodaBuy/sources/module/ | dir | 业务域：账号/订单/购物车/路由/支付等 | AccountManager | `sources/module/account/AccountManager.h` |
| PagodaBuy/PagodaBuy/sources/UI/ | dir | 界面层、主导航、Swift 桥与业务 VC | RootWindow | `sources/UI/main/RootWindow.m`（符号引用见 SPEC 附录 Z） |

---

## 2. `sources/module/` 一级子目录（及根级桥接文件）

| 相对路径 | 类型 | 职责简述 | 代表符号或文件名 | 证据 |
|----------|------|----------|------------------|------|
| PagodaBuy/PagodaBuy/sources/module/account/ | dir | 账号、会员、优惠券与账户相关业务 | AccountManager | `sources/module/account/AccountManager.h` |
| PagodaBuy/PagodaBuy/sources/module/address/ | dir | 地址模型与地址管理能力 | PGDAddressModelArray | `sources/module/address/PGDAddressModelArray.h` |
| PagodaBuy/PagodaBuy/sources/module/AppPayCore/ | dir | 应用内支付核心模型与流程支撑 | PayInfo | `sources/module/AppPayCore/PayInfo.h` |
| PagodaBuy/PagodaBuy/sources/module/cart/ | dir | 购物车服务与购物车域逻辑 | PGDCartService | `sources/module/cart/PGDCartService.h` |
| PagodaBuy/PagodaBuy/sources/module/communicator/ | dir | 网络可达性与通信管理 | CommunicatorManager | `sources/module/communicator/CommunicatorManager.h` |
| PagodaBuy/PagodaBuy/sources/module/content/ | dir | 内容与首页等内容域管理 | VegContentManager | `sources/module/content/VegContentManager.h` |
| PagodaBuy/PagodaBuy/sources/module/device/ | dir | 设备信息与设备侧横切 | PGDDeviceManager | `sources/module/device/PGDDeviceManager.h` |
| PagodaBuy/PagodaBuy/sources/module/Find/ | dir | 发现/作者等内容域与 UI | Author | `sources/module/Find/domain/Author.h` |
| PagodaBuy/PagodaBuy/sources/module/hintMsg/ | dir | 提示消息模型与展示相关 | HintMsg | `sources/module/hintMsg/HintMsg.h` |
| PagodaBuy/PagodaBuy/sources/module/index/ | dir | 首页/索引类接口响应模型 | IndexServerResp | `sources/module/index/IndexServerResp.h` |
| PagodaBuy/PagodaBuy/sources/module/LocalGloberRouter/ | dir | 本地/合作方 URL 路由与 RouteEntry | LocalGloberRouter | `sources/module/LocalGloberRouter/LocalGloberRouter.h` |
| PagodaBuy/PagodaBuy/sources/module/message/ | dir | 应用内消息、推送相关域 | PGDMessage | `sources/module/message/domain/PGDMessage.h` |
| PagodaBuy/PagodaBuy/sources/module/order/ | dir | 订单域模型与订单管理 | OrderManager | `sources/module/order/OrderManager.m` |
| PagodaBuy/PagodaBuy/sources/module/PGDYYModel/ | dir | YYModel 体系基础模型封装 | PGDBaseYYModel | `sources/module/PGDYYModel/PGDBaseYYModel.h` |
| PagodaBuy/PagodaBuy/sources/module/product/ | dir | 商品域基础模型 | BaseGoodsModel | `sources/module/product/domain/BaseGoodsModel.h` |
| PagodaBuy/PagodaBuy/sources/module/public/ | dir | 公共响应处理等横切小件 | ResponseHandler | `sources/module/public/ResponseHandler.h` |
| PagodaBuy/PagodaBuy/sources/module/resourceLoader/ | dir | 资源下载与离线资源相关 | ResourceDownloadResp | `sources/module/resourceLoader/ResourceDownloadResp.h` |
| PagodaBuy/PagodaBuy/sources/module/ShopService/ | dir | 门店/店铺侧服务与接口 | PGDShopService | `sources/module/ShopService/PGDShopService.h` |
| PagodaBuy/PagodaBuy/sources/module/store/ | dir | 门店商品等 store 域模型 | StoreGoods | `sources/module/store/domain/StoreGoods.h` |
| PagodaBuy/PagodaBuy/sources/module/systemConfigure/ | dir | 系统配置与 H5 等配置读取 | SystemConfig | `sources/module/systemConfigure/domain/msg/GetSysConfigResp.h` |
| PagodaBuy/PagodaBuy/sources/module/user/ | dir | 用户 DAO 与用户域 | UserDAO | `sources/module/user/domain/UserDAO.h` |
| PagodaBuy/PagodaBuy/sources/module/VegetablesService/ | dir | 果蔬购物车等业务服务 | VegCartService | `sources/module/VegetablesService/VegCartService/VegCartService.h` |
| PagodaBuy/PagodaBuy/sources/module/zhPay/ | dir | 支付相关 Controller 能力分类 | UIViewController (ZhPay) | `sources/module/zhPay/UIViewController+ZhPay.h` |
| PagodaBuy/PagodaBuy/sources/module/BusinessProxyBridge.h | file | 与 ProxyService 协同的同步/异步业务桥 | BusinessProxyBridge | `sources/module/BusinessProxyBridge.h` |
| PagodaBuy/PagodaBuy/sources/module/BusinessProxyBridge.m | file | 桥接实现（同上） | BusinessProxyBridge | `sources/module/BusinessProxyBridge.m` |

---

## 3. `sources/common/` 直接子项（一级展开）

| 相对路径 | 类型 | 职责简述 | 代表符号或文件名 | 证据 |
|----------|------|----------|------------------|------|
| sources/common/AssociationItem.h | file | 关联项声明 | 待 Step 02 符号级确认 | `PagodaBuy/PagodaBuy/sources/common/AssociationItem.h` |
| sources/common/AssociationItem.m | file | 关联项实现 | 待 Step 02 符号级确认 | `PagodaBuy/PagodaBuy/sources/common/AssociationItem.m` |
| sources/common/BadgeView/ | dir | 角标视图组件 | 待 Step 02 | `sources/common/BadgeView/` |
| sources/common/BMManager/ | dir | 业务管理器集合（命名空间） | 待 Step 02 | `sources/common/BMManager/` |
| sources/common/Categories/ | dir | ObjC Category 扩展 | 待 Step 02 | `sources/common/Categories/` |
| sources/common/CityStore/ | dir | 城市数据存储 | 待 Step 02 | `sources/common/CityStore/` |
| sources/common/CodeCreater/ | dir | 代码生成辅助 | 待 Step 02 | `sources/common/CodeCreater/` |
| sources/common/db/ | dir | 本地数据库访问封装 | 待 Step 02 | `sources/common/db/` |
| sources/common/EGO/ | dir | 旧版刷新/列表组件 | 待 Step 02 | `sources/common/EGO/` |
| sources/common/ErrorCodeDefine.h | file | 错误码宏定义 | ErrorCodeDefine | `sources/common/ErrorCodeDefine.h` |
| sources/common/fileReader/ | dir | 文件读取工具 | 待 Step 02 | `sources/common/fileReader/` |
| sources/common/GoodsStore/ | dir | 商品缓存/存储 | 待 Step 02 | `sources/common/GoodsStore/` |
| sources/common/GRKContainerViewController/ | dir | 容器控制器封装 | GRKContainerViewController | `PagodaBuy/PagodaBuy/sources/common/GRKContainerViewController/` |
| sources/common/ImageHelper/ | dir | 图片处理辅助 | 待 Step 02 | `sources/common/ImageHelper/` |
| sources/common/ImageLoader/ | dir | 图片加载封装 | 待 Step 02 | `sources/common/ImageLoader/` |
| sources/common/MBProgressHUD/ | dir | HUD 提示（第三方式内嵌） | 待 Step 02 | `sources/common/MBProgressHUD/` |
| sources/common/MemberCode/ | dir | 会员码相关 | 待 Step 02 | `sources/common/MemberCode/` |
| sources/common/MJRefresh/ | dir | 下拉刷新组件 | 待 Step 02 | `sources/common/MJRefresh/` |
| sources/common/notification/ | dir | 通知封装 | 待 Step 02 | `sources/common/notification/` |
| sources/common/NSData+Image.h | file | NSData 与图像互转声明 | 待 Step 02 | `PagodaBuy/PagodaBuy/sources/common/NSData+Image.h` |
| sources/common/NSData+Image.m | file | NSData 与图像互转实现 | 待 Step 02 | `PagodaBuy/PagodaBuy/sources/common/NSData+Image.m` |
| sources/common/'NSMutableDictionary + Definite'/ | dir | 字典安全访问分类 | 待 Step 02 | 目录名含空格，磁盘路径同 `ls` |
| sources/common/NSStringHelper/ | dir | 字符串工具 | 待 Step 02 | `sources/common/NSStringHelper/` |
| sources/common/OCSkeleton/ | dir | 骨架屏/占位 UI | 待 Step 02 | `sources/common/OCSkeleton/` |
| sources/common/PGD+RAC/ | dir | RAC 业务封装 | 待 Step 02 | `sources/common/PGD+RAC/` |
| sources/common/PGDAnalytics/ | dir | 分析封装 | 待 Step 02 | `sources/common/PGDAnalytics/` |
| sources/common/PGDBaseCartTableView.h | file | 购物车表基类声明 | PGDBaseCartTableView | `PagodaBuy/PagodaBuy/sources/common/PGDBaseCartTableView.h` |
| sources/common/PGDBaseCartTableView.m | file | 购物车表基类实现 | PGDBaseCartTableView | `PagodaBuy/PagodaBuy/sources/common/PGDBaseCartTableView.m` |
| sources/common/PGDCore/ | dir | 冷启动核心、注入与路由绑定 | PGDCore | `sources/common/PGDCore/PGDCore.m` |
| sources/common/PGDDataModelService/ | dir | 数据模型服务层文档与实现入口 | 待 Step 02 | `sources/common/PGDDataModelService/` |
| sources/common/PGDEventsCore/ | dir | 事件总线/内核 | PGDEventsCore | `sources/common/PGDEventsCore/PGDEventsCore.h` |
| sources/common/PGDInjector/ | dir | 依赖注入与自动装配 | PGDInjector | `sources/common/PGDInjector/PGDInjector.h` |
| sources/common/PGDLazyRefreshScheduler/ | dir | 懒刷新调度 | 待 Step 02 | `sources/common/PGDLazyRefreshScheduler/` |
| sources/common/PGDLocationManager/ | dir | 定位封装 | 待 Step 02 | `sources/common/PGDLocationManager/` |
| sources/common/PGDPhotoBrowser-V2/ | dir | 图片浏览器 | 待 Step 02 | `sources/common/PGDPhotoBrowser-V2/` |
| sources/common/PGDSearchableIndexService/ | dir | Core Spotlight 可检索索引 | PGDSearchableIndexService | `sources/common/PGDSearchableIndexService/PGDSearchableIndexService.h` |
| sources/common/PGDStatusAdapter/ | dir | 状态栏/安全区适配 | 待 Step 02 | `sources/common/PGDStatusAdapter/` |
| sources/common/PGDTableViewCell/ | dir | 表格 Cell 基类 | 待 Step 02 | `sources/common/PGDTableViewCell/` |
| sources/common/Public.h | file | 公共头聚合 | Public.h | `sources/common/Public.h` |
| sources/common/PublicEnum.h | file | 公共枚举 | PublicEnum.h | `sources/common/PublicEnum.h` |
| sources/common/SensorsAnalyticsManager/ | dir | 神策初始化封装目录 | SensorsAnalyticsManager | `sources/common/SensorsAnalyticsManager/` |
| sources/common/SlideShowView/ | dir | 轮播视图 | 待 Step 02 | `sources/common/SlideShowView/` |
| sources/common/SVProgressHUD/ | dir | HUD（内嵌/定制） | SVProgressHUD | `AppDelegate.mm` import |
| sources/common/SwiftExtension/ | dir | Swift 与 ObjC 互操作扩展 | 待 Step 02 | `sources/common/SwiftExtension/` |
| sources/common/TripartiteAPP/ | dir | 三方 App 跳转/配置 | 待 Step 02 | `sources/common/TripartiteAPP/` |
| sources/common/UIButtonWithResponse.h | file | 防重复点击按钮声明 | 待 Step 02 | `PagodaBuy/PagodaBuy/sources/common/UIButtonWithResponse.h` |
| sources/common/UIButtonWithResponse.m | file | 防重复点击按钮实现 | 待 Step 02 | `PagodaBuy/PagodaBuy/sources/common/UIButtonWithResponse.m` |
| sources/common/UICKeyChainStore/ | dir | Keychain 封装 | 待 Step 02 | `sources/common/UICKeyChainStore/` |
| sources/common/uidevice-extension/ | dir | UIDevice 扩展 | 待 Step 02 | `sources/common/uidevice-extension/` |
| sources/common/Utilities/ | dir | 启动安全、工具方法 | Utilities | `sources/common/Utilities/Utilities.m` |
| sources/common/VerifyCodeTextFieldView/ | dir | 验证码输入 UI | 待 Step 02 | `sources/common/VerifyCodeTextFieldView/` |
| sources/common/WXModules/ | dir | 微信 SDK 封装模块 | PGDWXService | `sources/common/WXModules/PGDWXService.m` |
| sources/common/YMAsync/ | dir | 异步工具 | 待 Step 02 | `sources/common/YMAsync/` |
| sources/common/ZBarSDK/ | dir | 扫码相关（ZBar） | 待 Step 02 | `sources/common/ZBarSDK/` |

> 注：`common/` 下子项较多，上表已覆盖 `ls -1 sources/common` 所列全部名称；标「待 Step 02」项表示未在本次对每子树做 `@interface` 全量 grep。
