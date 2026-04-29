# WORKSPACE-OFFWORKSPACE-step01

依据：`PagodaBuy.xcworkspace/contents.xcworkspacedata`（仓库根）  
磁盘枚举：`find . -name "*.xcodeproj" -maxdepth 5`（2026-04-29，仓库根 `<LOCAL_PATH_REDACTED>/Desktop/ios_buy`）

## 表 A — Workspace 引用的 `.xcodeproj`

| Workspace 内 `FileRef` 路径 | productName（静态读取） |
|----------------------------|-------------------------|
| `LoggerManager/LoggerManager.xcodeproj` | LoggerManager（framework）、LoggerManagerTests（见 `LoggerManager/LoggerManager.xcodeproj/project.pbxproj` PBXNativeTarget） |
| `PagodaBuy/PagodaBuy.xcodeproj` | PagodaBuy、NotificationService、PagodaBuyTests（见 `docs/spec/SPEC-iOS-Legacy-00-Overview.md` §B.4；本步未逐段摘录 pbxproj） |
| `AppPayControlEngine/AppPayControlEngine.xcodeproj` | 待读（子工程 pbxproj 未在本步全文展开） |
| `Social/Social.xcodeproj` | 待读 |
| `ProxyService/ProxyService.xcodeproj` | 待读 |
| `Pods/Pods.xcodeproj` | 多 Pod 子 target（聚合工程，无单一 productName） |

## 表 B — 磁盘存在含 `.xcodeproj`、但未列入上述 Workspace 的路径

| 路径 | 说明 |
|------|------|
| `AppMessageEngine/AppMessageEngine.xcodeproj` | 独立子工程目录存在；`contents.xcworkspacedata` 无 `FileRef` |
| `WebApp/` | 本环境 `find` 未发现 `.xcodeproj`（可能为 H5/资源目录）；**未**纳入 workspace |

> 注：`find -maxdepth 5` 命中列表与 workspace 差集仅余 `AppMessageEngine`（其余均在表 A）。
