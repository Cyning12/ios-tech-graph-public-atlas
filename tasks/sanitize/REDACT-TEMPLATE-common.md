# 公用脱敏模板（common）

> 目的：把“需要脱敏什么、怎么脱敏、怎么记录”固定成一份可复用模板，便于批量产出 `public/` 内容。

---

## 1) 输入与输出约定

### 输入

- 源文档路径（相对路径即可）：`docs/...`
- 目标文件路径（写入 public 的相对路径）：`public/...`

### 输出

- 脱敏后的目标文件：写入 `public/` 对应路径
- 脱敏日志：追加到 `logs/sanitize/`（建议按日期或任务编号命名）
- commit 历史归档：写入 `logs/git-history/`（如果需要）

---

## 2) 脱敏替换映射（优先级从高到低）

> 原则：尽量保留语义结构（章节、表格字段、方法链路），只替换“可识别的敏感值”。

1. 组织/证书相关标识
   - `DEVELOPMENT_TEAM` / Team ID -> `<TEAM_ID_REDACTED>`
2. 应用命名空间
   - `com.xxx.xxx`（Bundle ID/域名命名空间）-> `com.example.app`
3. 凭证类内容（key/token/password/secret/appid 等）
   - `key` / `token` / `password` / `secret` / `appid` / `AppID` -> `<REDACTED>`
4. 可推断敏感的脚本参数/固定字符串
   - 对出现“疑似密钥/疑似硬编码凭证”的字段做 `<REDACTED>` 处理

---

## 3) 内容级规则（防止“语义破坏”）

1. 不要删除章节，只做替换或标注占位符
2. 不要把“静态推断”改成“运行已验证”
3. 不要把“import 存在”伪装成“调用已确认”
4. 不要新增不存在的类名/方法名/路径

---

## 4) 日志记录模板（必须结构化）

在 `logs/sanitize/` 新建一条日志文件，或追加一段记录，内容建议包含：

1. `源仓相对路径`：`docs/...`
2. `目标 public 相对路径`：`public/...`
3. `触发脱敏规则（列表）`：例如 `TeamID` / `BundleID` / `REDACTED token` / `script params`
4. `替换摘要`：列出替换到的占位符类型（不需要写出原始敏感值）
5. `脱敏后自检`：关键词扫描命中为 0（或列出命中项并说明已修复）

---

## 5) 自检关键词清单（建议执行两遍）

- `<TEAM_ID_REDACTED>`
- `DEVELOPMENT_TEAM`
- `com.`（Bundle ID 域名命名空间）
- `token` / `key` / `password` / `secret` / `appid`（不区分大小写）
- `Bugly`（如果包含脚本配置位：确认没有可用 key/value）

---

## 6) 失败回滚建议

- 若 public 中仍命中疑似敏感值：回到源文件定位触发点
- 优先做“值替换”为 `<REDACTED>`，保留结构
- 重新输出 public 并更新日志记录
