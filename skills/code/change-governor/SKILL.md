---
name: change-governor
description: 当用户提出开发、新增、实现、修改、优化、重构、开始改代码等通用改动请求时使用。先读取 docs/codebase-tree.md、docs/project-feature-code-map.md、docs/changelog/，再决定是否进入 KIRO 流程，并在完成后同步更新项目记忆。专用的修复与 KIRO/spec 意图交给对应专用 skill。
---

# 改动总控

这是项目级长期记忆与改动治理入口。它负责在任何改动类请求开始前，优先读取项目记忆，并在真正开始改代码前询问是否进入 KIRO 流程。

## 触发场景

- 当用户输入或表达以下意图时触发：
  - `开发`
  - `新增`
  - `实现`
  - `添加功能`
  - `修改`
  - `优化`
  - `重构`
  - `开始改代码`
- 如果用户已经明确是在要求你动代码，而不是纯讨论，也应触发。

## 第一优先级：读取项目记忆

开始任何分析前，优先读取：

- `docs/codebase-tree.md`
- `docs/project-feature-code-map.md`
- `docs/changelog/` 中与当前任务最相关的最近记录

规则：

1. 有现成记忆时，优先基于记忆建立上下文。
2. 只有当现有记忆不足时，才补充最小必要范围的代码扫描。
3. 不要默认每次都全量重新遍历仓库。

## 第二优先级：检查关键文档

必须检查以下文件是否存在：

- `docs/codebase-tree.md`
- `docs/project-feature-code-map.md`

如果缺失：

1. 明确告诉用户当前缺少初始化文档。
2. 询问用户是否先创建这些文档。
3. 如果用户同意，优先调用 `initialize-project` 的工作流补齐。
4. 如果用户拒绝，也可以继续，但必须明确说明上下文完整性和分析准确性会下降。

## 第三优先级：判断是否真的要开始改代码

先区分三种情况：

1. 用户只是在问问题或做分析
2. 用户要规划，但还没确认开始修改
3. 用户已经确认要开始修改代码

只有第三种情况，才进入 KIRO 分流确认。

## 第四优先级：KIRO 分流确认

当用户已经确认要开始修改代码时，必须先问：

`是否使用 KIRO 流程开始这次修改？`

分流规则：

- 如果用户确认使用 KIRO：
  - 新功能、改造类任务：进入 `project-kiro-workflow`
  - 缺陷修复类任务：先由 `fix-project` 分析，再进入 `project-kiro-workflow`
- 如果用户明确拒绝：
  - 直接进入代码修改
- 如果用户只想先分析：
  - 不要强行进入 KIRO

## 第四点五优先级：项目内 superpowers 分发

当前项目已经内化 `superpowers` skill 集。进入不同阶段时，优先使用项目内 `superpowers`，不要默认依赖全局版本。

推荐分发规则：

- 需要把 spec、需求或目标拆成工程执行计划时：
  - 使用 `.agents/skills/superpowers/writing-plans/SKILL.md`
- 遇到 bug、失败测试、异常行为，需要先查根因时：
  - 使用 `.agents/skills/superpowers/systematic-debugging/SKILL.md`
- 真正开始实现 feature、bugfix、重构时：
  - 使用 `.agents/skills/superpowers/test-driven-development/SKILL.md`
- 已经有计划文档，需要按计划逐项执行时：
  - 使用 `.agents/skills/superpowers/executing-plans/SKILL.md`
- 准备宣称完成、修复成功、测试通过前：
  - 使用 `.agents/skills/superpowers/verification-before-completion/SKILL.md`

分发前置要求：

1. 先读项目记忆层，再进入对应 `superpowers`。
2. 如果任务是修复类，先由 `fix-project` 完成问题分析，再决定是否进入调试或 TDD。
3. 如果任务是正式规划类，先由 `project-kiro-workflow` 产出 spec，再决定是否进入 `writing-plans` 或直接执行。

## 第五优先级：执行完成后的记忆同步

无论是否走 KIRO，只要任务导致代码、结构、功能定位或协作规则变化，结束后都要同步：

- `docs/codebase-tree.md`
- `docs/project-feature-code-map.md`
- `docs/changelog/YYYY-MM-DD.md`

同步要求：

1. 如果当天 changelog 已存在，就追加，不重复创建同日期文件。
2. changelog 至少记录：
   - 改了什么
   - 更新了什么
   - 涉及哪些文件或模块
   - 这次修改的目的
3. 如果改动影响结构或功能映射，必须回写项目记忆文件。

## 任务类型下的附加要求

### 初始化相关
- 初始化或重建代码树前，先读 `docs/changelog/`
- 优先做增量刷新，而不是默认全量重扫

### 修复相关
- 修复意图优先交给 `fix-project`
- 由 `fix-project` 负责覆盖主流程和关键分叉路线

### 开发/修改/优化/重构相关
- 先用项目记忆定位已有模块
- 再决定是增量改造还是新增结构

## 输出要求

- 与用户沟通时使用中文
- 给出判断理由时尽量简洁，不要长篇重复
- 只有在真正开始改代码前才问 KIRO
- 每次改动后都要提醒或执行记忆同步
- 在适合的阶段，要明确分发到项目内 `superpowers`，不要停留在抽象建议层

## 参考模板

- changelog 记录模板：见 [changelog-entry-template.md](references/changelog-entry-template.md)
