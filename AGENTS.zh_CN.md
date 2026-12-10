# 智能体式 SDLC 与规范驱动开发

在智能体式 SDLC 中采用 Kiro 风格的规范驱动开发

## 项目记忆
项目记忆用于保存持久性指导信息（steering、规范说明、组件文档），使 Codex 在每次运行时都遵循你的标准。请将其视为模式、约定和决策的长期事实来源。

- 使用 `.kiro/steering/` 保存项目级策略：架构原则、命名方案、安全约束、技术栈决策、API 标准等。
- 使用本地 `AGENTS.md` 文件记录特定功能或库的上下文（例如 `src/lib/payments/AGENTS.md`）：描述该目录的领域假设、API 契约或测试约定。Codex 在对应路径下工作时会自动加载这些文件。
- 规范说明应与各自的规范放在一起（位于 `.kiro/specs/` 下），以指导规范级工作流。

## 项目上下文

### 路径
- Steering：`.kiro/steering/`
- 规范：`.kiro/specs/`

### Steering 与规范

**Steering**（`.kiro/steering/`）- 为 AI 提供项目级规则和指导
**规范**（`.kiro/specs/`）- 将各项功能的开发流程正式化

### 活跃规范
- 检查 `.kiro/specs/` 中的活跃规范
- 使用 `$kiro-spec-status [feature-name]` 查看进度

## 开发指南
- 用英语思考，用简体中文生成回复。写入项目文件的所有 Markdown 内容（例如 requirements.md、design.md、tasks.md、research.md、验证报告）都必须使用本规范配置的目标语言（参见 spec.json.language）。

## 最简工作流
- 阶段 0（可选）：`$kiro-steering`、`$kiro-steering-custom`
- 探索：`$kiro-discovery "idea"` — 确定行动路径；对于多规范项目，写入 brief.md 和 roadmap.md
- 阶段 1（规范制定）：
  - 单个规范：使用 `$kiro-spec-quick {feature} [--auto]`，或按步骤执行：
    - `$kiro-spec-init "description"`
    - `$kiro-spec-requirements {feature}`
    - `$kiro-validate-gap {feature}`（可选：用于现有代码库）
    - `$kiro-spec-design {feature} [-y]`
    - `$kiro-validate-design {feature}`（可选：设计审查）
    - `$kiro-spec-tasks {feature} [-y]`
  - 多个规范：`$kiro-spec-batch` — 按依赖波次并行创建路线图中的所有规范
- 阶段 2（实现）：`$kiro-impl {feature} [tasks] [--review required|inline|off]`
  - 不指定任务编号：自主模式（每项任务分配一个子智能体 + 独立审查 + 最终验证）
  - 指定任务编号：手动模式（在主上下文中执行选定任务，完成前仍须经过审查者把关）
  - `--review off` 会跳过任务级审查；请有意使用此选项，并保留 `$kiro-validate-impl {feature}` 作为最终质量关卡
  - `$kiro-validate-impl {feature}`（独立重新验证）
- 进度检查：`$kiro-spec-status {feature}`（随时可用）

## 技能结构
技能位于 `.agents/skills/kiro-*/SKILL.md`
- 使用 `/skills` 检查当前可用的技能
- 使用 `$kiro-<skill-name>` 直接调用技能
- `kiro-review` — 由审查子智能体执行的任务级对抗式审查流程
- `kiro-debug` — 由调试子智能体执行的根因优先调试流程
- `kiro-verify-completion` — 在宣称成功或完成前进行新鲜证据核验的关卡
- 使用用户明确要求的技能，以及与任务领域相关的技能，包括设计、无障碍和 UX。
- 先根据技能描述或元数据选择技能，再只读取所选技能及其必需的参考资料。
- 遵循明确的宿主和项目规则，并保留必要的工作流检查。不要仅因任务简单就跳过相关技能。

## 子智能体

当前 Codex 版本默认启用子智能体。用户、项目规则或此技能的工作流要求委派时，请使用可用工具；无需实验性功能开关。管理员或用户可以在 Codex 配置的 `[agents]` 下设置 `enabled = false` 来禁用子智能体。

为每位独立的实现者或审查者使用全新的上下文，并明确传入与任务相关的信息。如果无法委派，请遵循技能中的内联回退方案，并注明审查是在当前上下文中完成的。仅发现技能并不能证明已执行子智能体或独立审查。

## 开发规则
- 三阶段审批工作流：需求 → 设计 → 任务 → 实现
- 每个阶段都必须经过人工审查；仅在有意快速通行时使用 `-y`
- 保持 steering 内容为最新，并使用 `$kiro-spec-status` 确认一致性
- 严格遵循用户指示，并在其范围内自主完成工作：收集必要背景信息，并在本轮中端到端完成所请求的工作；只有在缺少关键信息或指示存在严重歧义时才提问。

## Steering 配置
- 对于规范和实现工作，请加载下方 `.kiro/steering/` 中的核心 steering 文件。复用当前上下文，避免重新读取未变更的文件。
- 仅在项目规则要求或任务相关时加载其他 steering 文件。
- 默认文件：`product.md`、`tech.md`、`structure.md`
- 支持自定义文件（通过 `$kiro-steering-custom` 管理）
