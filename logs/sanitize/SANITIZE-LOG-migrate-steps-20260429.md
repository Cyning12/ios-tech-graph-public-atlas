# SANITIZE LOG - migrate steps to public

## 时间

- 2026-04-29

## 涉及的“已完成步骤”迁移范围

- 源目录：`docs/tasks/step-01` → 目标：`public/tasks/step-01`
- 源目录：`docs/tasks/step-02` → 目标：`public/tasks/step-02`
- 源目录：`docs/tasks/step-03` → 目标：`public/tasks/step-03`

同时迁移到 `public/_tech_graph/` 的骨架/流程文件（非 SPEC 正文）：

- `docs/_tech_graph/00_main.md`
- `docs/_tech_graph/00_main.ai.md`
- `docs/_tech_graph/01_struct.md`
- `docs/_tech_graph/02_version.md`
- `docs/_tech_graph/10_flow_launch.md`
- `docs/_tech_graph/10_flow_account.md`
- `docs/_tech_graph/10_flow_payment.md`
- `docs/_tech_graph/99_mermaid_protocol.md`
- `docs/_tech_graph/99_spec.md`

## 脱敏/替换策略（尽量保留语义）

- `BW47TX29FH` → `<TEAM_ID_REDACTED>`
- `DEVELOPMENT_TEAM = <value>` → `DEVELOPMENT_TEAM = <TEAM_ID_REDACTED>`
- `com.pagoda.buy` 与 `com.pagoda.*` → `com.example.app`
- `'/Users/<...>/'` 形成本地绝对路径 → `<LOCAL_PATH_REDACTED>/`
- 若出现疑似 `key/appId/appid/token/secret/password` 的 key/value 形式，则仅将“值”替换为 `<REDACTED>`

## 扫描验证（用于“可作为标注”的前置条件）

对 `docs-publish-kit/public/` 中的 Markdown 做了关键词扫描（命中则应回改，但本次未发现高敏感值命中）：

- `BW47TX29FH`
- `DEVELOPMENT_TEAM =`
- `com.pagoda.buy`
- 本地绝对路径：`/Users/`

## 本次输出结论

- `public/` 目录可用于对外发布（前提仍建议你在创建远端仓后再跑一次同类扫描作为最终签入前检查）。

