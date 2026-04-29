# 02_version — 分支 / 标签 / 时间线（骨架）

## 工程内可见版本

- `MARKETING_VERSION` / `CURRENT_PROJECT_VERSION`：**5.8.0** / **5.8.0.0**（见 `project.pbxproj` PagodaBuy target，SPEC 已引用）。

## Git（本地快照，示例）

以下为本机 `git log -5 --oneline` 结果摘录（**非**完整发布史）：

```
1ddde2d88c 修改配置
43815f6e37 修改UI和埋点
8121fd8b5b Merge branch 'dev_5.8.0' ...
ce3ac221dc 修改埋点
43ba6d3440 UPDATE:UI
```

## Phase 2

- 关联 tag、发版分支与 App Store 构建号（若有远程元数据再补）。
