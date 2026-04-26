---
name: initialize-project
description: 当用户输入“初始化”、以“初始化”开头提出需求，或希望生成 docs/codebase-tree.md、docs/project-feature-code-map.md、AGENTS.md 这类项目初始化文档时使用。初始化前先读取 docs/changelog/，完成后同步写入当日 changelog。
---

# 项目初始化

为当前代码仓库建立一份 AI 友好的项目地图，让后续需求可以从自然语言快速定位到准确代码位置。

## 触发场景

- 当用户消息只有 `初始化` 时触发。
- 当用户消息以 `初始化` 开头，或明确要求初始化项目、生成代码树、功能映射、`AGENTS.md` 时也应触发。

## 产出文件

- `docs/codebase-tree.md`
- `docs/project-feature-code-map.md`
- `AGENTS.md`
- `docs/changelog/YYYY-MM-DD.md`

## 执行流程

1. 先读取 `docs/changelog/` 中最近的记录，理解近期结构变化和历史决策。
2. 再扫描仓库：技术栈、包管理器、入口文件、路由或页面、可复用组件、服务层、状态管理、样式方案、关键配置文件。
3. 优先做增量刷新：先基于已有 `docs/codebase-tree.md` 和 `docs/project-feature-code-map.md` 更新，而不是默认全量重写。
4. 按照 [codebase-tree-template.md](references/codebase-tree-template.md) 生成或刷新 `docs/codebase-tree.md`。
5. 按照 [feature-code-map-template.md](references/feature-code-map-template.md) 生成或刷新 `docs/project-feature-code-map.md`。
6. 按照 [agents-template.md](references/agents-template.md) 创建或更新根目录 `AGENTS.md`。
7. 在 `docs/changelog/YYYY-MM-DD.md` 中补写或追加当天初始化相关变更。
8. 全程使用用户视角的自然语言，优先写“登录按钮”“商品收藏”“搜索框”这类功能名，不要只写技术术语。
9. 如果仓库内容很少，或者产品目标仍然模糊，先做简短引导，再定稿 `AGENTS.md`。

## 初始化引导

当用户只输入 `初始化` 时，先扫描仓库，再根据情况二选一：

- 如果仓库结构已经足够明确，直接生成初始化文档。
- 如果仓库过空或目标不明确，只补问最少必要信息。

补问时一次只问一个短问题，除非用户明确要求清单式引导。优先围绕这三点：

- 这个项目是做什么产品或工具的
- 第一批核心用户是谁
- 第一条最重要的可见功能流程是什么

## 质量要求

- 用户可见功能必须映射到具体文件。
- 为每个功能补充别名和自然语言关键词，方便后续按描述检索。
- 优先写准确文件路径；条件允许时补充行号或区域说明。
- `AGENTS.md` 保持短小、可执行、便于后续 AI 直接照做。
- 项目结构有明显变化后，要同步刷新这些文档。
- 初始化完成后，要补写或追加当日 changelog。

## 注意事项

- 如果仓库里已经有 `AGENTS.md`，优先合并有价值内容，不要粗暴覆盖。
- 除非用户额外要求，否则只维护这三个核心产出文件。
- 主 `SKILL.md` 保持精简，真正生成文档时再读取参考模板。
- 如果已有 changelog，先读最近记录再决定哪些部分需要增量刷新。
