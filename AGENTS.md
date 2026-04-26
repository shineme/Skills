# 项目协作指引

## 长期记忆优先
- 所有开发、修改、优化、重构类通用改动请求，先使用 `.agents/skills/code/change-governor/SKILL.md` 的规则。
- 开始分析前，优先读取：
  - `docs/codebase-tree.md`
  - `docs/project-feature-code-map.md`
  - `docs/changelog/` 中最近或最相关的记录
- 有现成项目记忆时，不要默认全量重扫仓库；只在记忆不足时做最小必要扫描。

## 初始化流程
- 当用户输入 `初始化` 或以 `初始化` 开头提出需求时，优先使用 `.agents/skills/code/initialize-project/SKILL.md`。
- 初始化前先读 `docs/changelog/`，理解近期结构变化和历史决策。
- 初始化时优先增量刷新 `docs/codebase-tree.md` 与 `docs/project-feature-code-map.md`，不要每次都从零重建。

## 修复流程
- 当用户输入 `修复` 或以 `修复` 开头提出需求时，优先使用 `.agents/skills/code/fix-project/SKILL.md`。
- 修复分析前，先检查以下文件是否存在：
  - `docs/codebase-tree.md`
  - `docs/project-feature-code-map.md`
- 如果缺失，先询问用户是否创建，再继续修复分析。
- 修复分析时必须梳理主流程和关键分叉路线，不要只看线性主干。

## KIRO 规划流程
- 当用户输入 `spec`、`KIRO`、`做 spec`、`spec规划`、`需求文档`、`设计文档`、`任务拆解` 等规划意图时，优先使用 `.agents/skills/code/project-kiro-workflow/SKILL.md`。
- 当前项目已经内化 KIRO 规则，不依赖全局 skill 才能理解 spec 结构。
- `.kiro/specs/{spec_name}/` 下的标准文件包括：
  - `requirements.md` 或 `bugfix.md`
  - `design.md`
  - `tasks.md`
  - `.config.kiro`

## 项目内 superpowers
- 当前项目已在 `.agents/skills/superpowers/` 内安装一套本地 `superpowers` skill。
- 涉及计划、调试、TDD、执行、验证、收尾时，优先使用项目内 `superpowers`，不要默认依赖用户目录下的全局版本。
- 如果后续需要定制 `superpowers` 行为，应优先修改项目内副本。
- 推荐调用链：
  - 规划: `writing-plans`
  - 根因排查: `systematic-debugging`
  - 开始实现: `test-driven-development`
  - 按计划执行: `executing-plans`
  - 完成前验证: `verification-before-completion`
- 上述 `superpowers` 在本项目中默认都要先读取：
  - `docs/codebase-tree.md`
  - `docs/project-feature-code-map.md`
  - `docs/changelog/` 最近或相关记录

## KIRO 分流规则
- 只有在用户已经确认“要开始实际修改代码”时，才询问：
  - `是否使用 KIRO 流程开始这次修改？`
- 如果用户确认：
  - 新功能或改造类任务进入 `.agents/skills/code/project-kiro-workflow/SKILL.md`
  - 修复类任务先经 `fix-project` 分析，再进入 `.agents/skills/code/project-kiro-workflow/SKILL.md`
- 如果用户拒绝：
  - 直接进入代码修改
- 如果用户只要分析，不要强行进入 KIRO。

## 记忆同步规则
- 只要发生代码、结构、功能定位、协作规则或初始化文档的变化，结束后都要检查是否需要同步：
  - `docs/codebase-tree.md`
  - `docs/project-feature-code-map.md`
  - `docs/changelog/YYYY-MM-DD.md`
- 当天 changelog 已存在时，追加记录，不重复创建同日期文件。
- changelog 至少写清楚：
  - 改了什么
  - 更新了什么
  - 涉及哪些文件或模块
  - 修改目的是什么

## 当前仓库背景
- 当前仓库用于存放本地 Codex skill、KIRO spec 和项目级记忆文档。
- 当前的核心能力包括：
  - 初始化项目记忆
  - 修复分析与分叉路径梳理
  - 长期记忆优先与 KIRO 改动分流
  - 项目内化的 KIRO spec 工作流
  - 项目内化的 superpowers 工程方法库

## 维护规则
- 项目结构发生明显变化后，及时更新文档。
- 有新的协作说明时，优先合并有价值内容，不要直接覆盖旧上下文。
