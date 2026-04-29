# 01_struct — 应用结构 / 模块边界（Step 01 更新）

## 分层总览（静态）

```mermaid
flowchart TB
  subgraph UI["sources/UI"]
    VC[ViewControllers / Swift UI]
    RW[RootWindow / 导航根]
  end
  subgraph AF["sources/appframework"]
    APPFW[AppFramework 聚合]
  end
  subgraph MOD["sources/module"]
    ACC[account / user]
    COMM[order / cart / Shop / Veg]
    ROUTE[LocalGloberRouter]
    PAY[AppPayCore / zhPay]
    OTHER[content / device / message / ...]
  end
  subgraph CM["sources/common"]
    CORE[PGDCore + PGDInjector]
    UTIL[Utilities / 网络图片基础库]
  end
  subgraph CFG["sources/config + localFiles"]
    CFGN[AppSettings / Config]
    LOC[本地资源文件]
  end
  UI --> CORE
  AF --> CORE
  MOD --> CORE
  MOD --> UTIL
  CFG --> MOD
```

## 与磁盘一致的 `sources/` 顶层

| 目录 | 一句话 |
|------|--------|
| `appframework/` | 应用级框架与第三方能力开关聚合（如神策注册入口经 `AppFramework`）。 |
| `common/` | 横切：冷启动 `PGDCore`、注入、工具、图片/刷新/微信等封装；详见 [MODULE-INVENTORY-full.md](../tasks/step-01/artifacts/MODULE-INVENTORY-full.md) 第三节。 |
| `config/` | 全局配置与 `AppSettings` 等。 |
| `localFiles/` | 当前以打包资源为主（如 PNG），无业务源码子树。 |
| `module/` | 业务域主战场；子域 **全量清单** 见下节引用。 |
| `UI/` | 界面、主导航、Swift 桥与业务页面实现。 |

## 模块边界（`module/`）

业务按子目录划分：**账号/用户**（`account`、`user`）、**地址**（`address`）、**订单与售后**（`order`）、**购物车与门店/果蔬服务**（`cart`、`ShopService`、`VegetablesService`、`store`）、**内容与发现**（`content`、`Find`）、**消息与推送协同**（`message`）、**设备**（`device`）、**系统配置**（`systemConfigure`）、**路由**（`LocalGloberRouter`）、**支付**（`AppPayCore`、`zhPay`）、**通信**（`communicator`）、**商品模型**（`product`）、**YYModel 基类**（`PGDYYModel`）、以及 **`BusinessProxyBridge`**（`module/` 根级文件，对接 `ProxyService`）。  
**完整一行一目录/根级桥接文件表**（含代表符号与证据路径）：[`docs/tasks/step-01/artifacts/MODULE-INVENTORY-full.md`](../tasks/step-01/artifacts/MODULE-INVENTORY-full.md) 第二节。

与 SPEC §C.2 示例列表不一致处已记入：[`docs/tasks/step-01/artifacts/SPEC-DELTA-step01.md`](../tasks/step-01/artifacts/SPEC-DELTA-step01.md)。

## 已知横切（按分类索引）

| 主题 | 文档锚点 |
|------|----------|
| 语言与混编、Pods、Workspace | [TECH-HIGHLIGHTS-step01.md §依赖管理 / §语言与混编](../tasks/step-01/artifacts/TECH-HIGHLIGHTS-step01.md#依赖管理) |
| App 入口、RootWindow、无 SceneDelegate | [TECH-HIGHLIGHTS-step01.md §应用结构](../tasks/step-01/artifacts/TECH-HIGHLIGHTS-step01.md#应用结构) |
| PGDCore 注入、路由、BusinessProxyBridge | [TECH-HIGHLIGHTS-step01.md §模块化与解耦](../tasks/step-01/artifacts/TECH-HIGHLIGHTS-step01.md#模块化与解耦) |
| 推送、埋点、地图、WebView、安全启动 | [TECH-HIGHLIGHTS-step01.md §横切能力](../tasks/step-01/artifacts/TECH-HIGHLIGHTS-step01.md#横切能力) |
| Extension、多工程 | [TECH-HIGHLIGHTS-step01.md §扩展与多Target](../tasks/step-01/artifacts/TECH-HIGHLIGHTS-step01.md#扩展与多Target) |
| Bugly、[CP]、Bitcode、架构字段 | [TECH-HIGHLIGHTS-step01.md §构建与脚本](../tasks/step-01/artifacts/TECH-HIGHLIGHTS-step01.md#构建与脚本) |

## Workspace 与盘外工程

- [`WORKSPACE-OFFWORKSPACE-step01.md`](../tasks/step-01/artifacts/WORKSPACE-OFFWORKSPACE-step01.md)

## 简历素材源

- [`RESUME-EVIDENCE-MATRIX-step01.md`](../tasks/step-01/artifacts/RESUME-EVIDENCE-MATRIX-step01.md)

---

*本文件嵌入 Step 01 模块枚举结论；流程级序列留待 `10_flow_*.md`（Step 02+）。*
