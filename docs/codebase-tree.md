# 代码树总览

## 项目概览
- 项目名称: `skills`
- 主要技术栈: Markdown 配置型技能仓库 + KIRO Spec 文档
- 包管理器: 无固定包管理器，当前以文档和 skill 目录为主
- 入口文件: `README.md`、`AGENTS.md`、`.agents/skills/code/*/SKILL.md`、`.agents/skills/superpowers/*/SKILL.md`、`.kiro/specs/project-memory-and-change-governor/*`

## 顶层目录树

```text
skills/
├── .agents/
│   └── skills/
│       ├── code/
│           ├── change-governor/
│           │   ├── SKILL.md
│           │   └── references/
│           ├── fix-project/
│           │   ├── SKILL.md
│           │   └── references/
│           ├── initialize-project/
│           │   ├── SKILL.md
│           │   └── references/
│           └── project-kiro-workflow/
│               └── SKILL.md
│       └── superpowers/
│           ├── brainstorming/
│           ├── dispatching-parallel-agents/
│           ├── executing-plans/
│           ├── finishing-a-development-branch/
│           ├── receiving-code-review/
│           ├── requesting-code-review/
│           ├── subagent-driven-development/
│           ├── systematic-debugging/
│           ├── test-driven-development/
│           ├── using-git-worktrees/
│           ├── using-superpowers/
│           ├── verification-before-completion/
│           ├── writing-plans/
│           └── writing-skills/
├── .kiro/
│   └── specs/
│       └── project-memory-and-change-governor/
│           ├── .config.kiro
│           ├── requirements.md
│           ├── design.md
│           └── tasks.md
├── docs/
│   ├── changelog/
│   ├── codebase-tree.md
│   └── project-feature-code-map.md
├── AGENTS.md
└── README.md
```

## 重点目录说明
- `.agents/skills/code/`: 项目级 Codex skill 主目录，存放初始化、修复、改动总控等能力。
- `.agents/skills/code/project-kiro-workflow/`: 项目内化的 KIRO 规划 skill，负责本地 spec 流程。
- `.agents/skills/superpowers/`: 项目内化的 superpowers 工程方法库，负责计划、调试、测试、验证、收尾等通用工程能力。
- `.kiro/specs/project-memory-and-change-governor/`: 当前长期记忆模块与改动总控流程的 KIRO 规格文档。
- `docs/`: 项目外部记忆层，保存代码树、功能映射和 changelog。
- `docs/changelog/`: 以日期分文件的变更记录目录，供初始化和后续分析优先读取。
- `README.md`: 面向 GitHub 的仓库说明文档，用于公开介绍整体设计与使用方式。

## 关键入口
- 协作总入口: `AGENTS.md`
- GitHub 说明入口: `README.md`
- 改动治理入口: `.agents/skills/code/change-governor/SKILL.md`
- 初始化入口: `.agents/skills/code/initialize-project/SKILL.md`
- 修复入口: `.agents/skills/code/fix-project/SKILL.md`
- KIRO 规划入口: `.agents/skills/code/project-kiro-workflow/SKILL.md`
- 工程方法入口: `.agents/skills/superpowers/`
- 规划入口: `.kiro/specs/project-memory-and-change-governor/requirements.md`

## 更新说明
- 2026-04-27: 已从占位状态刷新为真实仓库结构，并纳入 changelog 目录。
- 2026-04-27: 已将 `superpowers` skill 集项目内化到 `.agents/skills/superpowers/`。
- 2026-04-27: 已新增 `README.md` 作为 GitHub 发布说明入口。
