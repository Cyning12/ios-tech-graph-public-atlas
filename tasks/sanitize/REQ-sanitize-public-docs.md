# REQ-sanitize-public-docs

## 目标

将源仓 `docs/` 中目标文档做脱敏后产出到 `docs-publish-kit/public/`，并记录脱敏变更日志。

## 目标文档范围

- `docs/_tech_graph/*.md`
- `docs/tasks/step-03/REQ-step-03.md`
- 脱敏任务自身文档（本文件）也需要复制到 `public/`（同样脱敏）

## 脱敏规则

1. 将真实组织标识替换为占位符：
   - `DEVELOPMENT_TEAM` / Team ID -> `<TEAM_ID_REDACTED>`
2. 将真实 Bundle ID 替换为占位符：
   - `com.xxx.xxx` -> `com.example.app`
3. 将密钥、token、脚本参数等改为占位符：
   - key/token/password/appid -> `<REDACTED>`
4. 路径脱敏：
   - 保留相对路径结构，不暴露本机私有目录
5. 语义保持：
   - 保留技术流程、模块关系、方法链路描述
   - 不改变结论层级（静态推断仍保持静态推断）

## 输出要求

- 所有脱敏产物写入 `docs-publish-kit/public/`
- 脱敏记录写入 `docs-publish-kit/logs/sanitize/`
- commit 历史归档写入 `docs-publish-kit/logs/git-history/`

## 验收

- `public/` 中无真实 Team ID / Bundle ID / key/token 明文
- 关键流程图谱仍可阅读、可追踪
- 日志可追溯每项脱敏动作
