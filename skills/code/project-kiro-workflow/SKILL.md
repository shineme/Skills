---
name: project-kiro-workflow
description: 当用户消息包含 spec、KIRO、做 spec、spec规划、需求文档、设计文档、任务拆解、bugfix spec 等规划意图时使用。严格按 Kiro 规范在 .kiro/specs/{spec_name}/ 产出 requirements.md、design.md、tasks.md 或 bugfix.md，并遵守阶段顺序与任务格式约束。
---

# 项目内 KIRO 工作流

这是当前项目内化后的 KIRO 规格规划 skill。它负责把规划流程固定到仓库内，不再依赖全局 skill 才能理解 KIRO 的约束。

## 触发条件

当用户请求中出现以下表达时启用：

- `spec`
- `KIRO`
- `做 spec`
- `spec规划`
- `创建 spec`
- `需求文档`
- `设计文档`
- `任务拆解`
- `bugfix spec`
- `先出需求设计任务文档`

## 强约束

1. 输出目录固定为：`.kiro/specs/{spec_name}/`
2. 文档文件名固定为：
   - `requirements.md`（feature 场景）
   - `bugfix.md`（bugfix 场景）
   - `design.md`
   - `tasks.md`
3. 首次创建文档时必须写入 `.config.kiro`，至少包含：
   - `specId`
   - `workflowType` (`requirements-first` / `design-first`)
   - `specType` (`feature` / `bugfix`)
4. 阶段顺序必须严格执行，不能跳过前置：
   - feature + requirements-first：`requirements.md -> design.md -> tasks.md`
   - feature + design-first：`design.md -> requirements.md -> tasks.md`
   - bugfix：`bugfix.md -> design.md -> tasks.md`
5. 生成 `tasks.md` 前，必须确认前置文档存在且非空。
6. 当前项目默认语言为中文，所有对用户的说明优先使用中文。

## 执行流程

1. 判断当前任务是 `feature` 还是 `bugfix`。
2. 如果是 `feature`：
   - 确认工作流是 `requirements-first` 还是 `design-first`
3. 生成 `spec_name`：
   - 推荐 kebab-case
   - 名称尽量反映具体目标，不要过泛
4. 创建 `.kiro/specs/{spec_name}/.config.kiro`
5. 按工作流顺序逐步生成或更新文档，不合并阶段。
6. 每完成一个阶段，都给出简短审阅结论和下一步提示。
7. 如果规划目标最终会进入代码修改，规划完成后由改动总控流程接手。

## feature 路线要求

### requirements.md

每个需求必须包含：

- `### Requirement N: 标题`
- `**User Story:** ...`
- `#### Acceptance Criteria`

验收标准要求：

- 优先使用 EARS 风格
- 推荐使用 `WHEN / IF / WHILE / WHERE + SHALL`
- 避免把实现细节、库版本、具体路径、算法细节写进需求

### design.md

至少包含以下章节：

- Overview
- Architecture 或 Workflow
- Components
- Data Models
- Error Handling
- Testing Strategy

设计要求：

- 推荐用 Mermaid 表达关键流程
- correctness property 尽量能回溯到 acceptance criteria

### tasks.md

任务格式必须为 Markdown checkbox：

- `- [ ] 1.1 任务标题`
- 子任务：`  - [ ] 1.1.1 子任务标题`

任务状态语义：

- `[ ]` 未开始
- `[-]` 进行中
- `[~]` 已排队
- `[x]` 已完成

## bugfix 路线要求

当任务是缺陷修复规划时：

1. 先写 `bugfix.md`
2. 再写 `design.md`
3. 最后写 `tasks.md`

`bugfix.md` 至少要说明：

- 现象
- 影响范围
- 复现条件
- 根因假设
- 修复目标
- 验收标准

## 与当前项目工作流的衔接

- 如果用户只是说“修复”，优先由 `fix-project` 做问题分析。
- 如果用户确认要走正式规划，再进入本 KIRO skill。
- 如果用户已经确认要开始实际改代码，改动前应由 `change-governor` 先问：
  - `是否使用 KIRO 流程开始这次修改？`
- 用户确认后，再进入本 skill。

## 与 taskStatus 的兼容要求

如果后续执行器会读取任务状态，必须传“完整任务文本”，不能只传编号。

- 正确：`1.1 建立 changelog 增量刷新机制`
- 错误：`1.1`

## 用户沟通规范

1. 用中文说明当前阶段已完成什么。
2. 不暴露内部编排细节。
3. 每次只聚焦当前文档与下一步，不一次性铺开全部实现。
