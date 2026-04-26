# 代码树模板

用于生成 `docs/codebase-tree.md`。

````markdown
# 代码树总览

## 项目概览
- 项目名称: [项目名称]
- 主要技术栈: [语言/框架]
- 包管理器: [npm/yarn/pnpm/composer 等]
- 入口文件: [主要入口文件]

## 顶层目录树
```text
[project-root]/
├── [main source folder]/
│   ├── [pages or routes]
│   ├── [components]
│   ├── [services or api]
│   ├── [state or store]
│   └── [styles]
├── docs/
│   └── changelog/
├── [public or assets]
└── [key config files]
```

## 重点目录说明
- `[path]`: [目录职责]
- `[path]`: [目录职责]
- `[path]`: [目录职责]

## 关键入口
- 路由或页面入口: `[path]`
- 通用 UI 入口: `[path]`
- 数据层入口: `[path]`
- 全局状态入口: `[path]`

## 更新说明
- 初始化或刷新前，先读取 `docs/changelog/` 最近记录。
- 当目录结构或架构发生明显变化时，及时更新此文档。
````
