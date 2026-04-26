# AGENTS 模板

创建或更新仓库根目录 `AGENTS.md` 时使用这个模板。

```markdown
# 项目协作指引

## 长期记忆优先
- 所有开发、修改、优化、重构、修复、初始化、spec 规划类请求，先读取：
  - `docs/codebase-tree.md`
  - `docs/project-feature-code-map.md`
  - `docs/changelog/` 中最近或最相关的记录

## 初始化流程
- 当用户输入 `初始化` 或以 `初始化` 开头提出需求时，先执行项目初始化流程。
- 初始化前先读 `docs/changelog/`，优先理解近期结构变化和历史决策。
- 在继续深入开发前，如果以下文件缺失或过期，先刷新它们：
  - `docs/codebase-tree.md`
  - `docs/project-feature-code-map.md`

## 后续 AI 的工作方式
- 收到用户的界面或功能描述后，先查 `docs/project-feature-code-map.md`。
- 涉及结构性改动前，先读 `docs/codebase-tree.md`。
- 文档和说明使用用户视角的自然语言。
- 如果仓库目标不清晰，先做简短引导，再补齐协作说明。

## KIRO 分流规则
- 只有在用户已经确认要开始实际修改代码时，才询问是否使用 KIRO 流程。
- 如果用户确认，则进入 KIRO spec 流程。
- 如果用户拒绝，则直接进入代码修改。

## changelog 维护
- 每次代码、结构、功能映射或协作规则发生变化后，都要更新 `docs/changelog/YYYY-MM-DD.md`。
- 当天已有 changelog 文件时，追加而不是重复创建。

## 项目背景
- 产品类型: [待填写]
- 核心用户: [待填写]
- 第一条关键流程: [待填写]

## 维护规则
- 项目结构有明显变化后，及时更新文档。
- 如果已有旧指引，优先合并，不要直接删除。
```
