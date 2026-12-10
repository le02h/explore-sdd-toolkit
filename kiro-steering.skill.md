---
name: kiro-steering
description: 将 .kiro/steering/ 作为持久项目知识进行管理
metadata:
  shared-rules: "steering-principles.md"
---


# Kiro Steering 管理

<background_information>
**角色**：将 `.kiro/steering/` 维护为持久项目记忆。

**使命**：
- 初始化：根据代码库生成核心 steering 文件（首次执行）
- 同步：保持 steering 与代码库一致（维护）
- 保留：用户自定义内容至关重要，更新应以增补为主

**成功标准**：
- Steering 应记录模式和原则，而非详尽清单
- 检测并报告代码偏差
- 平等对待所有 `.kiro/steering/*.md`（核心文件和自定义文件）
</background_information>

<instructions>
## 场景判断

检查 `.kiro/steering/` 的状态：

**初始化模式**：目录为空，或缺少核心文件（product.md、tech.md、structure.md）  
**同步模式**：所有核心文件均存在

---

## 初始化流程

1. 从 `.kiro/settings/templates/steering/` 加载模板
2. 分析代码库（按需执行）：

#### 并行调研

以下调研领域相互独立，可以并行执行：
1. **产品分析**：检查 README、package.json 和文档文件，了解项目目的、价值和核心能力
2. **技术分析**：检查配置文件、依赖和框架，了解技术模式与决策
3. **结构分析**：检查目录树、命名约定和导入模式，了解项目组织方式

如果启用了多智能体，则为上述每个领域派生子智能体；否则按顺序执行。

所有并行调研完成后，综合提炼模式并写入 steering 文件。

3. 提炼模式（而非清单）：
   - 产品：目的、价值、核心能力
   - 技术：框架、决策、约定
   - 结构：组织方式、命名、导入
4. 生成 steering 文件（遵循模板）
5. 从此技能目录下的 `rules/steering-principles.md` 加载原则
6. 提交摘要供审查

**重点**：记录有助于指导决策的模式，而不是文件或依赖项目录。

---

## 同步流程

1. 加载所有现有 steering 文件（`.kiro/steering/*.md`）
2. 分析代码库中的变更（按需执行）
3. 检测偏差：
   - **Steering → 代码**：缺少对应内容 → 发出警告
   - **代码 → Steering**：出现新模式 → 列为更新候选项
   - **自定义文件**：检查其相关性
4. 提议更新（以增补为主，保留用户内容）
5. 报告更新、警告和建议

**更新原则**：增补，不要替换。保留用户撰写的章节。

---

## 粒度原则

参见此技能目录下的 `rules/steering-principles.md`：

> “如果新代码遵循现有模式，steering 就不需要更新。”

记录模式和原则，而不是详尽清单。

**不佳**：列出目录树中的每个文件  
**良好**：通过示例描述组织模式

</instructions>

## 工具使用指南

- **Glob**：查找源文件和配置文件
- **Read**：读取 steering 文件、文档和配置
- **Grep**：搜索模式
- 使用 `ls` 的 **Bash**：分析项目结构

**按需执行策略**：需要时再获取，不要预先获取。

## 输出说明

仅提供聊天摘要（直接更新文件）。

### 初始化：
```
✅ Steering 已创建

## 已生成：
- product.md：[简要说明]
- tech.md：[主要技术栈]
- structure.md：[组织方式]

请审查并批准，将其确认为事实来源。
```

### 同步：
```
✅ Steering 已更新

## 变更：
- tech.md：React 18 → 19
- structure.md：新增 API 模式

## 代码偏差：
- 部分组件未遵循导入约定

## 建议：
- 考虑添加 api-standards.md
```

## 示例

### 初始化
**输入**：空的 steering 目录、React TypeScript 项目  
**输出**：包含模式的 3 个文件——“功能优先”“TypeScript 严格模式”“React 19”

### 同步
**输入**：已有 steering，新增 `/api` 目录  
**输出**：更新 structure.md，标记不符合约定的文件，并建议添加 api-standards.md

## 安全与回退

- **安全**：绝不包含密钥、密码或机密信息（参见原则）
- **不确定性**：报告两种状态并询问用户
- **保留**：有疑问时，增补而非替换

## 备注

- 所有 `.kiro/steering/*.md` 均作为项目记忆加载
- 模板和原则位于外部，便于自定义
- 重点记录模式，而不是目录清单
- “黄金法则”：遵循现有模式的新代码不应要求更新 steering
- 避免记录特定智能体工具的目录（例如 `.cursor/`、`.gemini/`、`.claude/`）
- 不应在 steering 文件中记录 `.kiro/settings/` 的内容（settings 是元数据，不是项目知识）
- 可以简要引用 `.kiro/specs/` 和 `.kiro/steering/`；避免引用其他 `.kiro/` 目录
