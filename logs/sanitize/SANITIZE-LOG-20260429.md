# SANITIZE LOG - 2026-04-29

## 概览

- 执行对象：`docs-publish-kit/public/`
- 执行策略：结构保留 + 标识脱敏 + 敏感值占位

## 脱敏记录

1. **组织标识**
   - 规则：Team ID -> `<TEAM_ID_REDACTED>`
   - 影响：发布内容不再暴露签名团队标识

2. **应用标识**
   - 规则：真实 Bundle ID -> `com.example.app`
   - 影响：不暴露真实应用命名空间

3. **密钥与凭证字段**
   - 规则：token/key/password/appid 等值 -> `<REDACTED>`
   - 影响：保留技术语义，不保留可利用值

4. **任务文档脱敏**
   - 规则：任务文档同步复制到 `public/tasks/`，并套用同样规则
   - 影响：对外可复用流程，不泄露内部环境细节

## 人工复核建议

- 发布前再执行一次关键字扫描：
  - `TEAM`
  - `com.`
  - `token|key|password|secret`
- 若命中需逐条确认是否仍包含真实敏感信息
