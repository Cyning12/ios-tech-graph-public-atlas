# RUN-step-02 — 执行说明（与 REQ-step-02.md 对齐）

## 0. 角色与输入

- **你是**：Step 02 **执行** Agent（新会话；不依赖他步聊天全文）。
- **必读顺序**：
  1. `docs/tasks/GLOBAL-CONTEXT-for-agents.md`
  2. `docs/tasks/step-02/REQ-step-02.md`（全文，尤其 §2–§4）
  3. `docs/spec/SPEC-iOS-Legacy-00-Overview.md`（至少 §A、§B 与 §C.1；涉及账号/支付时再跳读 §C 相关表）
  4. `docs/tasks/step-01/DONE-step-01.md` §3–§4（已知缺口，避免重复踩坑）
  5. `docs/_tech_graph/99_mermaid_protocol.md`
  6. 按需：`docs/_tech_graph/01_struct.md`、`docs/tasks/step-01/artifacts/MODULE-INVENTORY-full.md`、`docs/tasks/step-01/artifacts/TECH-HIGHLIGHTS-step01.md`（仅作索引与关键词线索）

## 1. 建议执行顺序（与 REQ ID 对应）

| 顺序 | 动作 | 产出 |
|------|------|------|
| 1 | 打开现有 `docs/_tech_graph/10_flow_launch.md`，对照 `SPEC` §C.1 与源码 `PagodaBuy/PagodaBuy/main.m`、`AppDelegate.mm`、`sources/common/` 下与 `PGDCore` 相关文件、`sources/UI/main/RootWindow.m`（及 SPEC 已列首屏 VC），拉 **有序** 调用链 | D1 草稿 |
| 2 | `rg -n "PGDCore|RootWindow|AppDelegate|didFinishLaunching"` 于 `PagodaBuy/PagodaBuy/sources` 内收敛边界；为 D1 证据表逐行填路径 | D1 定稿 |
| 3 | 检索 `AccountManager|UserManager|ShanYan|CL_ShanYan|登录`（按实际命中调整关键词），阅读 **命中文件** 片段，抽象 **6+** 步有路径的账号/登录链 | D2 |
| 4 | 检索 `AppPayCore|PGDAppPayCore|zhPay|AppPayControlEngine`，阅读主工程内桥接/封装；读 `PagodaBuy.xcworkspace/contents.xcworkspacedata` 与主 `project.pbxproj` 中与 `AppPayControlEngine` 相关段 | D3 |
| 5 | 编写 `docs/tasks/step-02/artifacts/CROSS-REF-SPEC-step02.md`（SPEC 节 ↔ D1–D3 标题） | D4 |
| 6 | 若发现 SPEC 与源码/工程文件 **事实冲突**，新建 `artifacts/SPEC-DELTA-step02.md`；否则跳过并在 DONE 说明 | D5 条件 |
| 7 | 编辑 `docs/_tech_graph/00_main.md`：在文尾或「下一工作」之前追加 **「流程文档（Step 02）」** 小节，链到三个 `10_flow_*.md` | REQ 索引要求 |
| 8 | 为三份 flow 各补 **1** 个符合 `99_mermaid_protocol.md` 的 Mermaid 图；全文检索 **禁止用语**（与 REQ §4.3 一致） | 质量自检 |
| 9 | 新建 `docs/tasks/step-02/DONE-step-02.md`（模板见 `docs/tasks/step-01/DONE-step-01.template.md`），交付物索引表与 REQ §2 对齐；列明是否产生 D5 | DONE |

## 2. 命令级提示（示例，可替换为等价 IDE 操作）

```bash
# 仓库根执行；仅静态检索
rg -n "application:didFinishLaunchingWithOptions:|PGDCore|RootWindow" PagodaBuy/PagodaBuy --glob "*.{m,mm,h}"
rg -n "AccountManager|UserManager" PagodaBuy/PagodaBuy/sources/module
rg -n "AppPay|zhPay|AppPayControlEngine" PagodaBuy/PagodaBuy/sources PagodaBuy/PagodaBuy.xcodeproj/project.pbxproj
```

## 3. Mermaid 与篇幅

- 单文件 Mermaid **源码**建议 **≤80 行**；过长则拆「主图 + 附录小图」。
- 边或表须能回答：「这条边凭什么？」→ 对应证据路径。

## 4. 完成后

- 核查 Agent将依据 `docs/tasks/step-02/VERIFY-step-02.md` 验收；执行 Agent **不** 修改 `VERIFY-step-02.md` 结论区。
- 定稿后由执行或流程负责人在本目录新增 `PROMPT-next-verify-step02.md`（或按 `00-workflow-and-roles.md` 命名约定），遵守 `docs/tasks/PROMPT-GUARDRAILS.md`。

---

*版本：2026-04-29 · 与 REQ-step-02 v1.0 同步*
