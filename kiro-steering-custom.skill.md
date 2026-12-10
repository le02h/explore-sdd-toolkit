---
name: kiro-steering-custom
description: 为特定项目上下文创建自定义 steering 文档
metadata:
  shared-rules: "steering-principles.md"
---


# Kiro 自定义 Steering 创建

<background_information>
**角色**：在核心文件（product、tech、structure）之外创建专门用途的 steering 文档。

**使命**：帮助用户为特定领域创建项目记忆。

**成功标准**：
- 自定义 steering 能记录专门领域的模式
- 遵循与核心 steering 相同的粒度原则
- 为特定领域提供明确价值
</background_information>

<instructions>
### 步骤 1：收集上下文

如果对话中已经提供了 steering 上下文，则跳过重复读取文件。
否则：
- 检查 `.kiro/settings/templates/steering-custom/` 中是否有可用模板
- 从此技能目录下读取 `rules/steering-principles.md`，了解 steering 原则

## 工作流

1. **询问用户**需要创建哪类自定义 steering：
   - 领域/主题（例如“API 标准”“测试方法”）
   - 要记录的具体要求或模式

2. **检查是否存在模板**：
   - 如果有可用模板，则从 `.kiro/settings/templates/steering-custom/{name}.md` 加载
   - 以模板为起点，并根据项目进行自定义

3. **分析代码库**（按需执行），查找相关模式：

#### 并行调研

以下调研领域相互独立，可以并行执行：
1. **模板与原则**：加载匹配的模板和 steering-principles.md
2. **领域模式**：使用 Glob/Grep/Read 分析代码库中的领域专属模式

如果启用了多智能体，则为上述每个领域派生子智能体；否则按顺序执行。

所有并行调研完成后，综合发现并用于编写 steering 文档。

4. **生成自定义 steering**：
   - 如果有模板，则遵循其结构
   - 应用此技能目录下 `rules/steering-principles.md` 中的原则
   - 重点记录模式，而非详尽清单
   - 控制在 100–200 行（约 2–3 分钟可读完）

5. 在 `.kiro/steering/{name}.md` 中**创建文件**

## 可用模板

`.kiro/settings/templates/steering-custom/` 中的可用模板：

1. **api-standards.md** - REST/GraphQL 约定、错误处理
2. **testing.md** - 测试组织、模拟、覆盖率
3. **security.md** - 身份验证模式、输入验证、机密信息
4. **database.md** - 模式设计、迁移、查询模式
5. **error-handling.md** - 错误类型、日志记录、重试策略
6. **authentication.md** - 身份验证流程、权限、会话管理
7. **deployment.md** - CI/CD、环境、回滚流程

需要时加载模板，并根据项目进行自定义。

## Steering 原则

参见此技能目录下的 `rules/steering-principles.md`：

- **模式优先于清单**：记录模式，而非每个文件/组件
- **单一领域**：每个文件只涵盖一个主题
- **具体示例**：通过代码展示模式
- **便于维护的篇幅**：通常为 100–200 行
- **安全优先**：绝不包含机密或敏感数据

</instructions>

## 工具使用指南

- **Read**：加载模板、分析现有代码
- **Glob**：查找用于模式分析的相关文件
- **Grep**：搜索特定模式
- 使用 `ls` 的 **Bash**：了解相关结构

**按需执行策略**：仅在创建对应类型的 steering 时加载模板。

## 输出说明

在聊天中提供摘要和文件位置（直接创建文件）。

```
✅ 自定义 Steering 已创建

## 已创建：
- .kiro/steering/api-standards.md

## 编写依据：
- 模板：api-standards.md
- 已分析：src/api/ 目录模式
- 已提炼：REST 约定、错误格式

## 内容：
- 端点命名模式
- 请求/响应格式
- 错误处理约定
- 身份验证方法

请按需审查和自定义。
```

## 示例

### 成功：API 标准
**输入**：“创建 API 标准 steering”  
**操作**：加载模板，分析 src/api/，提炼模式  
**输出**：包含项目专属 REST 约定的 api-standards.md

### 成功：测试策略
**输入**：“记录我们的测试方法”  
**操作**：加载模板，分析测试文件，提炼模式  
**输出**：包含测试组织和模拟策略的 testing.md

## 安全与回退

- **没有模板**：根据领域知识从头生成
- **安全**：绝不包含机密信息（加载原则）
- **验证**：确保内容不与核心 steering 重复

## 备注

- 模板是起点，可根据项目自定义
- 核心 steering 文件也遵循相同的粒度原则
- 所有 steering 文件都会作为项目记忆加载
- 自定义文件与核心文件同等重要
- 避免记录特定智能体工具的目录（例如 `.cursor/`、`.gemini/`、`.claude/`）
- 可以简要引用 `.kiro/specs/` 和 `.kiro/steering/`；避免引用其他 `.kiro/` 目录
