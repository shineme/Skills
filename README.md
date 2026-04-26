# Skills

一个面向 Codex 的项目级技能仓库，用来把「初始化项目记忆」「修复分析」「KIRO 规划」「工程方法库」整合到同一个可长期维护的工作流里。

这个仓库的目标不是只放几个 `SKILL.md`，而是建立一套可复用的项目协作系统：

- 让 AI 优先读取仓库内记忆，而不是每次都全量重扫代码
- 把初始化、修复、规划、执行、验证串成闭环
- 把 `KIRO` 和 `superpowers` 项目内化，避免强依赖全局 skill
- 把变更历史沉淀到 `docs/changelog/`，降低上下文丢失和 token 浪费

## 核心能力

### 1. 长期记忆层

仓库内置一层项目记忆，供后续所有改动类请求优先读取：

- `docs/codebase-tree.md`
- `docs/project-feature-code-map.md`
- `docs/changelog/YYYY-MM-DD.md`

这套设计的核心思路是：

1. 优先复用已有上下文
2. 只做最小必要扫描
3. 每次改动后同步回写记忆

### 2. 初始化工作流

本地 skill：

- `.agents/skills/code/initialize-project/`

作用：

- 初始化项目记忆
- 生成代码树
- 生成功能映射
- 更新 `AGENTS.md`
- 初始化或追加当日 changelog

触发示例：

- `初始化`
- `初始化项目`
- `建立代码树`

### 3. 修复工作流

本地 skill：

- `.agents/skills/code/fix-project/`

作用：

- 分析运行流程
- 梳理关键分叉路径
- 输出修复建议
- 在必要时接入 KIRO 规划或直接进入修复

触发示例：

- `修复`
- `排查问题`
- `分析这个 bug`

### 4. 改动总控

本地 skill：

- `.agents/skills/code/change-governor/`

作用：

- 作为通用改动请求的前置治理入口
- 先读取项目记忆，再决定进入哪个专用 skill
- 在真正开始改代码前询问是否走 KIRO
- 在不同阶段分发到项目内 `superpowers`

触发示例：

- `开发一个新功能`
- `修改这个流程`
- `优化这块逻辑`
- `开始改代码`

### 5. 项目内 KIRO 工作流

本地 skill：

- `.agents/skills/code/project-kiro-workflow/`

作用：

- 把 KIRO spec 规则项目内化
- 不再依赖全局 skill 才能理解 spec 结构
- 支持 feature / bugfix 路线
- 固定输出到 `.kiro/specs/{spec_name}/`

支持文件：

- `requirements.md`
- `bugfix.md`
- `design.md`
- `tasks.md`
- `.config.kiro`

触发示例：

- `做 spec`
- `KIRO`
- `需求文档`
- `任务拆解`

### 6. 项目内 superpowers

本地目录：

- `.agents/skills/superpowers/`

当前已项目内化的能力包括：

- `writing-plans`
- `systematic-debugging`
- `test-driven-development`
- `executing-plans`
- `verification-before-completion`
- 以及其他通用工程 skill

这些项目内 `superpowers` 已经和长期记忆层打通，默认会先读取：

- `docs/codebase-tree.md`
- `docs/project-feature-code-map.md`
- `docs/changelog/`

## 仓库结构

```text
skills/
├── .agents/
│   └── skills/
│       ├── code/
│       │   ├── change-governor/
│       │   ├── fix-project/
│       │   ├── initialize-project/
│       │   └── project-kiro-workflow/
│       └── superpowers/
├── .kiro/
│   └── specs/
├── docs/
│   ├── changelog/
│   ├── codebase-tree.md
│   └── project-feature-code-map.md
├── AGENTS.md
└── README.md
```

## 推荐使用方式

### 场景 1：第一次接手项目

输入：

```text
初始化
```

预期行为：

- 读取最近 changelog
- 扫描项目结构
- 建立或刷新 `codebase-tree`
- 建立或刷新 `feature-code-map`
- 更新 `AGENTS.md`
- 记录当日 changelog

### 场景 2：排查问题

输入：

```text
修复
```

预期行为：

- 检查 `codebase-tree` / `feature-code-map`
- 缺失时先询问是否补齐
- 输出运行流程和分叉路径分析
- 给出修复建议
- 如果要开始改代码，再询问是否走 KIRO

### 场景 3：正式规划

输入：

```text
做 spec
```

预期行为：

- 进入项目内 KIRO 工作流
- 在 `.kiro/specs/{spec_name}/` 下生成标准文档
- 按 requirements/design/tasks 顺序推进

### 场景 4：直接进入工程执行

输入：

```text
开发一个新功能
```

预期行为：

- 由 `change-governor` 先读取长期记忆
- 判断是否要进入 KIRO
- 再分发到项目内 `superpowers`
- 任务完成后同步回写记忆和 changelog

## 设计原则

### 记忆优先

不要默认每次都全量重扫代码。  
优先从仓库内记忆层恢复上下文。

### 专用 skill 负责专用意图

- 初始化交给 `initialize-project`
- 修复交给 `fix-project`
- spec/KIRO 交给 `project-kiro-workflow`
- 通用改动治理交给 `change-governor`

### 工程方法内化

`superpowers` 不只作为全局方法库存在，而是被复制到项目内，并且允许项目级定制。

### 变更可追溯

每次重要变更都要写入：

- `docs/changelog/YYYY-MM-DD.md`

避免“代码变了，但为什么变、什么时候变、影响哪里”无人知晓。

## 适合什么项目

这套仓库特别适合：

- 长期维护的代码项目
- 需要频繁和 AI 协作的仓库
- 希望降低上下文漂移和 token 浪费的团队
- 希望把规划、调试、执行、验证串起来的工作流型项目

## 后续可扩展方向

- 给长期记忆层增加“过期/刷新判定”
- 为不同语言或框架增加专用 skill
- 给 changelog 增加更细的时间段格式
- 把更多 `superpowers` 做项目级适配

## License / Usage

如果你准备把这个仓库公开到 GitHub，建议补充：

- 许可证
- 适用平台说明
- 是否允许他人二次定制和分发

如果你愿意，我下一步可以继续帮你补：

1. `LICENSE`
2. GitHub 版徽章和目录锚点
3. README 的英文版或中英双语版
