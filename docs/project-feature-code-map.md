# 项目功能-代码映射

## 项目概览
- 技术栈: Markdown skill 文档 + KIRO spec + 项目记忆文档
- 架构模式: Skill-driven workflow + repository memory layer
- 状态管理: 以 `AGENTS.md`、skill 文档和 `docs/` 外部记忆为主
- 样式方案: 无 UI 样式系统，本仓库以流程和文档为核心
- 构建工具: 暂无
- 包管理器: 暂无

## 功能映射

### 指令能力 - 项目初始化

**用户描述方式**:
- 主要: "初始化", "初始化项目", "建立代码树", "生成功能映射"
- 别名: "项目启动", "初始化文档", "建立项目记忆"

**代码位置**:
- 主文件: `.agents/skills/code/initialize-project/SKILL.md` - 初始化流程定义
- 模板: `.agents/skills/code/initialize-project/references/codebase-tree-template.md` - 代码树模板
- 模板: `.agents/skills/code/initialize-project/references/feature-code-map-template.md` - 功能映射模板

**视觉标识**:
- 外观: 无 UI，表现为用户输入“初始化”后的工作流
- 文本: "初始化", "代码树", "功能映射", "AGENTS.md"

**修改指引**:
- 修改初始化流程: 编辑 `.agents/skills/code/initialize-project/SKILL.md`
- 修改输出模板: 编辑 `initialize-project/references/` 下对应模板
- 修改协作引导: 编辑 `AGENTS.md`

---

### 指令能力 - 项目修复

**用户描述方式**:
- 主要: "修复", "排查问题", "分析问题", "给出修复建议"
- 别名: "修 bug", "问题定位", "运行流程分析", "分叉路径分析"

**代码位置**:
- 主文件: `.agents/skills/code/fix-project/SKILL.md` - 修复分析流程定义
- 模板: `.agents/skills/code/fix-project/references/runtime-flow-analysis-template.md` - 运行流程图模板
- 模板: `.agents/skills/code/fix-project/references/fix-recommendations-template.md` - 修复建议模板

**视觉标识**:
- 外观: 无 UI，表现为用户输入“修复”后的分析与建议工作流
- 文本: "修复", "运行流程图", "分叉路径", "待验证"

**修改指引**:
- 修改修复流程: 编辑 `.agents/skills/code/fix-project/SKILL.md`
- 修改输出模板: 编辑 `fix-project/references/` 下对应模板

---

### 指令能力 - 长期记忆与改动总控

**用户描述方式**:
- 主要: "开发", "修改", "优化", "重构", "开始改代码"
- 别名: "新增功能", "直接改", "开始实现", "动代码"

**代码位置**:
- 主文件: `.agents/skills/code/change-governor/SKILL.md` - 改动总控与长期记忆规则
- 协作入口: `AGENTS.md` - 仓库级工作流约定
- 模板: `.agents/skills/code/change-governor/references/changelog-entry-template.md` - changelog 记录模板

**视觉标识**:
- 外观: 无 UI，表现为改动前先读项目记忆、再进入专用 skill 或直接修改的工作流
- 文本: "是否使用 KIRO 流程开始这次修改？", "changelog", "项目记忆"

**修改指引**:
- 修改总控规则: 编辑 `.agents/skills/code/change-governor/SKILL.md`
- 修改仓库级约束: 编辑 `AGENTS.md`
- 修改 changelog 模板: 编辑 `change-governor/references/changelog-entry-template.md`

---

### 规划能力 - KIRO 规格管理

**用户描述方式**:
- 主要: "做 spec", "KIRO", "规划需求", "设计文档", "任务拆解"
- 别名: "requirements", "design", "tasks", "规格文档"

**代码位置**:
- 主文件: `.agents/skills/code/project-kiro-workflow/SKILL.md` - 项目内化的 KIRO 规划 skill
- 主文件: `.kiro/specs/project-memory-and-change-governor/requirements.md` - 需求定义
- 设计文档: `.kiro/specs/project-memory-and-change-governor/design.md`
- 任务清单: `.kiro/specs/project-memory-and-change-governor/tasks.md`

**视觉标识**:
- 外观: 无 UI，表现为按 requirements/design/tasks 顺序推进的规划流
- 文本: "requirements-first", "design.md", "tasks.md"

**修改指引**:
- 修改 KIRO skill 规则: 编辑 `.agents/skills/code/project-kiro-workflow/SKILL.md`
- 修改需求: 编辑 `requirements.md`
- 修改设计: 编辑 `design.md`
- 修改任务: 编辑 `tasks.md`

---

### 工程方法能力 - 项目内 superpowers

**用户描述方式**:
- 主要: "计划", "调试", "TDD", "验证", "收尾", "代码审查"
- 别名: "writing plans", "systematic debugging", "verification", "test driven development", "superpowers"

**代码位置**:
- 主目录: `.agents/skills/superpowers/` - 项目内化的 superpowers skill 集
- 计划类: `.agents/skills/superpowers/writing-plans/SKILL.md`
- 调试类: `.agents/skills/superpowers/systematic-debugging/SKILL.md`
- 测试类: `.agents/skills/superpowers/test-driven-development/SKILL.md`
- 验证类: `.agents/skills/superpowers/verification-before-completion/SKILL.md`

**视觉标识**:
- 外观: 无 UI，表现为在执行复杂工程任务时调用项目内 superpowers 方法库
- 文本: "writing-plans", "systematic-debugging", "test-driven-development", "verification-before-completion"

**修改指引**:
- 修改项目内 superpowers: 编辑 `.agents/skills/superpowers/` 下对应 skill
- 对比或升级全局版本: 先核对项目内副本，再决定是否同步更新
- 修改长期记忆联动规则: 优先修改 `writing-plans`、`systematic-debugging`、`test-driven-development`、`executing-plans`、`verification-before-completion`

---

### 文档能力 - GitHub 仓库说明

**用户描述方式**:
- 主要: "README", "GitHub 说明", "仓库介绍", "发布文档"
- 别名: "项目首页", "开源说明", "仓库文档"

**代码位置**:
- 主文件: `README.md` - 面向 GitHub 的仓库说明文档
- 协作入口: `AGENTS.md` - 面向项目内 AI 的协作规则
- 记忆文档: `docs/codebase-tree.md`、`docs/project-feature-code-map.md` - README 编写时的事实来源

**视觉标识**:
- 外观: GitHub 仓库首页展示文档
- 文本: "Skills", "长期记忆", "KIRO", "superpowers", "changelog"

**修改指引**:
- 修改公开介绍: 编辑 `README.md`
- 修改内部规则: 编辑 `AGENTS.md`
- 如果 README 的结构说明变更，记得同步更新代码树与 changelog
