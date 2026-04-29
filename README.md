# ios-tech-graph-public-atlas

这是一个“AI 技术图谱发布模板”。你可以把它当作一个管道：把现有仓库里的技术考古资料，整理成结构化文档，并做必要的脱敏后发布到一个独立的公开仓库中。

## 核心思想（面向路人）

本项目主要利用 AI 技术考古（例如阅读源码/工程配置、整理推断链），把：

1. **考古过程**（AI 怎么一步步做判断、用到哪些证据）
2. **AI 输出结果**（形成的流程图、要点总结、可追溯的结构化结论）

完整记录下来。最终这些文档会交给其它 LLM/读者快速理解并继续沿着证据链做二次分析，而不是把信息“口述式”散落在聊天记录里。

## 目录结构

- `public/`：可公开内容（脱敏后）
- `tasks/`：脱敏任务说明
- `logs/`：脱敏记录与 commit 历史归档

## 建议发布流程

1. 先检查 `logs/sanitize/` 的脱敏记录。
2. 仅将 `public/` 与必要说明文件推送到远端。
3. 远端仓库建议命名：`ios-tech-graph-public-atlas`。

## 远端初始化命令（你创建远端后本地执行）

```bash
cd docs-publish-kit
git init
git add .
git commit -m "chore(init): create public docs publish kit"
git branch -M main
git remote add origin <your-new-repo-url>
git push -u origin main
```
