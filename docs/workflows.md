# 工作流引擎指南

## 概述

OpenFang工作流引擎支持多步骤智能体管道——一种任务编排序列，其中每个步骤将工作路由到特定智能体，且上一个步骤的输出作为下一个步骤的输入。工作流允许您通过简单、单一用途的智能体组合出复杂行为，而无需编写任何Rust代码。

在以下场景中使用工作流：

- 在处理管道中串联多个智能体（例如，研究→撰写→评审）
- 将工作并行分发到多个智能体并收集结果
- 根据先前步骤的输出进行条件分支执行
- 循环迭代某个步骤直到满足质量标准
- 构建可重现、可审计的多智能体流程，可通过API或CLI触发

实现代码位于 `openfang-kernel/src/workflow.rs` 中。工作流引擎通过闭包与内核解耦——它从不直接拥有或引用内核，因此可以独立测试。

---

## 核心类型

| Rust类型 | 描述 |
|---|---|
| `WorkflowId(Uuid)` | 工作流定义的唯一标识符 |
| `WorkflowRunId(Uuid)` | 运行中工作流实例的唯一标识符 |
| `Workflow` | 包含一系列 `WorkflowStep` 条目的命名定义 |
| `WorkflowStep` | 单个步骤：智能体引用、提示模板、模式、超时、错误处理 |
| `WorkflowRun` | 运行中的实例：跟踪状态、步骤结果、最终输出、时间戳 |
| `WorkflowRunState` | 枚举：`Pending`（等待中）、`Running`（运行中）、`Completed`（已完成）、`Failed`（失败） |
| `StepResult` | 单步结果：智能体信息、输出文本、令牌计数、耗时 |
| `WorkflowEngine` | 引擎本身：在 `Arc<RwLock<HashMap>>` 中存储定义并运行 |

---

## 工作流定义

工作流通过REST API以JSON格式注册。顶层结构为：

```json
{
  "name": "my-pipeline",
  "description": "描述工作流的用途",
  "steps": [ ... ]
}
```

对应的Rust结构体为：

```rust
pub struct Workflow {
    pub id: WorkflowId,            // 创建时自动分配
    pub name: String,              // 人类可读的名称
    pub description: String,       // 工作流用途描述
    pub steps: Vec<WorkflowStep>,  // 有序的步骤列表
    pub created_at: DateTime<Utc>, // 创建时自动分配
}
```

---

## 步骤配置

`steps` 数组中的每个步骤包含以下字段：

| JSON字段 | Rust字段 | 类型 | 默认值 | 描述 |
|---|---|---|---|---|
| `name` | `name` | `String` | `"step"` | 用于日志和显示的步骤名称 |
| `agent_name` | `agent` | `StepAgent::ByName` | -- | 通过名称引用智能体（首个匹配）。与 `agent_id` 互斥 |
| `agent_id` | `agent` | `StepAgent::ById` | -- | 通过UUID引用智能体。与 `agent_name` 互斥 |
| `prompt` | `prompt_template` | `String` | `"{{input}}"` | 包含变量占位符的提示模板 |
| `mode` | `mode` | `StepMode` | `"sequential"` | 执行模式（见下文） |
| `timeout_secs` | `timeout_secs` | `u64` | `120` | 步骤超时前的最大秒数 |
| `error_mode` | `error_mode` | `ErrorMode` | `"fail"` | 错误处理方式（见下文） |
| `max_retries` | （位于 `ErrorMode::Retry` 内部） | `u32` | `3` | 当 `error_mode` 为 `"retry"` 时的重试次数 |
| `output_var` | `output_var` | `Option<String>` | `null` | 若设置，将此步骤的输出存储在命名变量中以供后续引用 |
| `condition` | （位于 `StepMode::Conditional` 内部） | `String` | `""` | 在前一输出中匹配的子字符串（不区分大小写） |
| `max_iterations` | （位于 `StepMode::Loop` 内部） | `u32` | `5` | 强制终止前的最大循环迭代次数 |
| `until` | （位于 `StepMode::Loop` 内部） | `String` | `""` | 用于终止循环的输出中子字符串匹配（不区分大小写） |

### 智能体解析

每个步骤必须且只能指定 `agent_name` 或 `agent_id` 中的一个。`StepAgent` 枚举定义为：

```rust
pub enum StepAgent {
    ById { id: String },    // 现有智能体的UUID
    ByName { name: String }, // 名称匹配（具有此名称的第一个智能体）
}
```

如果在执行时无法解析智能体，工作流将失败并显示错误信息 `"Agent not found for step '<name>'"`。

---

## 步骤模式

`mode` 字段控制步骤相对于工作流中其他步骤的执行方式。

### 顺序模式（默认）

```json
{ "mode": "sequential" }
```

该步骤在前一步骤完成后运行。前一步骤的输出成为此步骤的 `{{input}}`。当省略 `mode` 时，此为默认模式。

### 分发模式

```json
{ "mode": "fan_out" }
```

分发步骤**并行**运行。引擎收集所有连续的 `fan_out` 步骤，并使用 `futures::future::join_all` 同时启动它们。所有分发步骤接收相同的 `{{input}}`——即分发组前最后运行的步骤的输出。

如果任何分发步骤失败或超时，整个工作流将立即失败。

### 收集模式

```json
{ "mode": "collect" }
```

`collect` 步骤收集先前分发组的所有输出。它**不执行智能体**——这是一个**仅处理数据**的步骤，将所有累积输出用分隔符 `"\n\n---\n\n"` 连接，并将结果设置为后续步骤的 `{{input}}`。

典型的分发/收集模式：

```
步骤1: fan_out  -->  并行运行
步骤2: fan_out  -->  并行运行
步骤3: collect  -->  合并步骤1和2的输出
步骤4: sequential --> 接收合并后的输出作为 {{input}}
```

### 条件模式

```json
{ "mode": "conditional", "condition": "ERROR" }
```

仅当前一步骤的输出**包含** `condition` 子字符串时（通过 `to_lowercase().contains()` 进行不区分大小写比较），该步骤才执行。如果条件不满足，该步骤被完全跳过，`{{input}}` 保持不变。

当条件满足时，该步骤像顺序步骤一样执行。

### 循环模式

```json
{ "mode": "loop", "max_iterations": 5, "until": "APPROVED" }
```

该步骤最多重复 `max_iterations` 次。每次迭代后，引擎检查输出是否**包含** `until` 子字符串（不区分大小写）。如果找到，则提前终止循环。

每次迭代将其输出反馈为下一次迭代的 `{{input}}`。步骤结果以 `"refine (iter 1)"`、`"refine (iter 2)"` 等形式记录。

如果始终未满足 `until` 条件，循环将精确运行 `max_iterations` 次，并使用最后一次迭代的输出继续执行下一步。

---

## 变量替换

提示模板支持两种变量引用：

### `{{input}}` —— 前一步骤的输出

始终可用。包含紧邻的前一步骤的输出（对于第一步，包含工作流的初始输入）。

### `{{variable_name}}` —— 命名变量

当某个步骤设置了 `"output_var": "my_var"` 时，其输出将存储在变量映射中，键为 `my_var`。任何后续步骤都可以在其提示模板中使用 `{{my_var}}` 引用该变量。

展开逻辑（来自 `WorkflowEngine::expand_variables`）：

```rust
fn expand_variables(template: &str, input: &str, vars: &HashMap<String, String>) -> String {
    let mut result = template.replace("{{input}}", input);
    for (key, value) in vars {
        result = result.replace(&format!("{{{{{key}}}}}"), value);
    }
    result
}
```

变量在整个工作流运行期间持续存在。后续步骤可通过使用相同的 `output_var` 名称来覆盖变量。

**示例**：一个三步工作流，其中步骤3引用了步骤1和步骤2的输出：

```json
{
  "steps": [
    { "name": "research", "output_var": "research_output", "prompt": "研究内容：{{input}}" },
    { "name": "outline",  "output_var": "outline_output",  "prompt": "基于以下内容创建大纲：{{input}}" },
    { "name": "combine",  "prompt": "撰写文章。\n研究内容：{{research_output}}\n大纲：{{outline_output}}" }
  ]
}
```

---

## 错误处理

每个步骤都有 `error_mode` 字段，用于控制步骤失败或超时时的行为。

### 失败模式（默认）

```json
{ "error_mode": "fail" }
```

工作流立即中止。运行状态设置为 `Failed`，记录错误消息，并设置 `completed_at`。错误消息格式为 `"Step '<name>' failed: <error>"` 或 `"Step '<name>' timed out after <N>s"`。

### 跳过模式

```json
{ "error_mode": "skip" }
```

步骤在出错或超时时被静默跳过。记录警告，但工作流继续执行。下一步的 `{{input}}` 保持不变（保留跳过步骤之前的值）。被跳过的步骤不会记录 `StepResult`。

### 重试模式

```json
{ "error_mode": "retry", "max_retries": 3 }
```

初始尝试后，步骤最多重试 `max_retries` 次（因此 `max_retries: 3` 意味着最多总共4次尝试：1次初始尝试 + 3次重试）。每次尝试独立享有完整的 `timeout_secs` 预算。如果所有尝试均失败，工作流将中止并显示错误信息 `"Step '<name>' failed after <N> retries: <last_error>"`。

### 超时行为

每个步骤执行都包装在 `tokio::time::timeout(Duration::from_secs(step.timeout_secs), ...)` 中。默认超时时间为120秒。超时被视为错误，并根据步骤的 `error_mode` 进行处理。

对于分发步骤，每个并行步骤独立享有自己的超时。

---

## 示例

### 示例1：代码审查管道

一个顺序管道，代码经过分析、审查并生成总结报告。

```json
{
  "name": "code-review-pipeline",
  "description": "分析代码，审查问题，生成总结报告",
  "steps": [
    {
      "name": "analyze",
      "agent_name": "code-reviewer",
      "prompt": "分析以下代码中的错误、风格问题和安全漏洞：\n\n{{input}}",
      "mode": "sequential",
      "timeout_secs": 180,
      "error_mode": "fail",
      "output_var": "analysis"
    },
    {
      "name": "security-check",
      "agent_name": "security-auditor",
      "prompt": "审查此代码分析中的安全问题。标记任何关键问题：\n\n{{analysis}}",
      "mode": "sequential",
      "timeout_secs": 120,
      "error_mode": "retry",
      "max_retries": 2,
      "output_var": "security_review"
    },
    {
      "name": "summary",
      "agent_name": "writer",
      "prompt": "撰写简洁的代码审查总结。\n\n代码分析：\n{{analysis}}\n\n安全审查：\n{{security_review}}",
      "mode": "sequential",
      "timeout_secs": 60,
      "error_mode": "fail"
    }
  ]
}
```

### 示例2：研究与撰写文章

研究主题，创建大纲，撰写文章——并带有条件事实核查步骤。

```json
{
  "name": "research-and-write",
  "description": "研究主题，创建大纲，撰写文章，可选事实核查",
  "steps": [
    {
      "name": "research",
      "agent_name": "researcher",
      "prompt": "深入研究以下主题。尽可能引用来源：\n\n{{input}}",
      "mode": "sequential",
      "timeout_secs": 300,
      "error_mode": "retry",
      "max_retries": 1,
      "output_var": "research"
    },
    {
      "name": "outline",
      "agent_name": "planner",
      "prompt": "基于此研究创建详细文章大纲：\n\n{{research}}",
      "mode": "sequential",
      "timeout_secs": 60,
      "output_var": "outline"
    },
    {
      "name": "write",
      "agent_name": "writer",
      "prompt": "撰写完整文章。\n\n大纲：\n{{outline}}\n\n研究内容：\n{{research}}",
      "mode": "sequential",
      "timeout_secs": 300,
      "output_var": "article"
    },
    {
      "name": "fact-check",
      "agent_name": "analyst",
      "prompt": "事实核查此文章，并标记需要验证的声明：\n\n{{article}}",
      "mode": "conditional",
      "condition": "claim",
      "timeout_secs": 120,
      "error_mode": "skip"
    }
  ]
}
```

事实核查步骤仅在文章包含单词"claim"（不区分大小写）时运行。如果事实核查智能体失败，工作流将继续进行，文章保持原样。

### 示例3：多智能体头脑风暴（分发+收集）

三个智能体并行头脑风暴，然后第四个智能体综合他们的想法。

```json
{
  "name": "brainstorm",
  "description": "三智能体并行头脑风暴，然后综合",
  "steps": [
    {
      "name": "creative-ideas",
      "agent_name": "writer",
      "prompt": "为以下主题头脑风暴5个创意想法：{{input}}",
      "mode": "fan_out",
      "timeout_secs": 60,
      "output_var": "creative"
    },
    {
      "name": "technical-ideas",
      "agent_name": "architect",
      "prompt": "为以下主题头脑风暴5个技术上可行的想法：{{input}}",
      "mode": "fan_out",
      "timeout_secs": 60,
      "output_var": "technical"
    },
    {
      "name": "business-ideas",
      "agent_name": "analyst",
      "prompt": "为以下主题头脑风暴5个具有强大商业潜力的想法：{{input}}",
      "mode": "fan_out",
      "timeout_secs": 60,
      "output_var": "business"
    },
    {
      "name": "gather",
      "agent_name": "planner",
      "prompt": "unused",
      "mode": "collect"
    },
    {
      "name": "synthesize",
      "agent_name": "orchestrator",
      "prompt": "您收到了来自三个视角的头脑风暴结果。将它们综合为前5个可操作的想法，按影响力排序：\n\n{{input}}",
      "mode": "sequential",
      "timeout_secs": 120
    }
  ]
}
```

三个分发步骤并行运行。`collect` 步骤用 `---` 分隔符合并它们的输出。`synthesize` 步骤接收合并后的输出。

### 示例4：迭代优化（循环）

智能体优化草稿直到满足质量标准。

```json
{
  "name": "iterative-refinement",
  "description": "优化文档直到获得批准或达到最大迭代次数",
  "steps": [
    {
      "name": "first-draft",
      "agent_name": "writer",
      "prompt": "撰写关于以下内容的首稿：{{input}}",
      "mode": "sequential",
      "timeout_secs": 120,
      "output_var": "draft"
    },
    {
      "name": "review-and-refine",
      "agent_name": "code-reviewer",
      "prompt": "审查此草稿。如果符合质量标准，请在回复开头回复APPROVED。否则，提供具体反馈和修订版本：\n\n{{input}}",
      "mode": "loop",
      "max_iterations": 4,
      "until": "APPROVED",
      "timeout_secs": 180,
      "error_mode": "retry",
      "max_retries": 1
    }
  ]
}
```

循环最多运行评审员4次。每次迭代接收上一次迭代的输出作为 `{{input}}`。一旦评审员在响应中包含"APPROVED"，循环提前终止。

---

## 触发器引擎

触发器引擎（`openfang-kernel/src/triggers.rs`）提供事件驱动的自动化功能。触发器监听内核的事件总线，并在匹配事件到达时自动向智能体发送消息。

### 核心类型

| Rust类型 | 描述 |
|---|---|
| `TriggerId(Uuid)` | 触发器的唯一标识符 |
| `Trigger` | 已注册的触发器：智能体、模式、提示模板、触发次数、限制 |
| `TriggerPattern` | 定义要匹配哪些事件的枚举 |
| `TriggerEngine` | 引擎：基于 `DashMap` 的并发存储，带有智能体到触发器的索引 |

### 触发器定义

```rust
pub struct Trigger {
    pub id: TriggerId,
    pub agent_id: AgentId,         // 接收消息的智能体
    pub pattern: TriggerPattern,   // 要匹配的事件
    pub prompt_template: String,   // 带有 {{event}} 占位符的模板
    pub enabled: bool,             // 可启用/禁用
    pub created_at: DateTime<Utc>,
    pub fire_count: u64,           // 已触发次数
    pub max_fires: u64,            // 0 = 无限制
}
```

### 事件模式

`TriggerPattern` 枚举支持9种匹配模式：

| 模式 | JSON | 描述 |
|---|---|---|
| `All` | `"all"` | 匹配每个事件（通配符） |
| `Lifecycle` | `"lifecycle"` | 匹配任何生命周期事件（生成、启动、终止等） |
| `AgentSpawned` | `{"agent_spawned": {"name_pattern": "coder"}}` | 当具有包含 `name_pattern` 名称的智能体被生成时匹配。使用 `"*"` 匹配任何智能体 |
| `AgentTerminated` | `"agent_terminated"` | 当任何智能体终止或崩溃时匹配 |
| `System` | `"system"` | 匹配任何系统事件（健康检查、配额警告等） |
| `SystemKeyword` | `{"system_keyword": {"keyword": "quota"}}` | 匹配调试表示中包含关键字的系统事件（不区分大小写） |
| `MemoryUpdate` | `"memory_update"` | 匹配任何内存更改事件 |
| `MemoryKeyPattern` | `{"memory_key_pattern": {"key_pattern": "config"}}` | 匹配键包含 `key_pattern` 的内存更新。使用 `"*"` 匹配任何键 |
| `ContentMatch` | `{"content_match": {"substring": "error"}}` | 匹配任何人类可读描述中包含子字符串的事件（不区分大小写） |

### 模式匹配详情

`matches_pattern` 函数确定每个模式的评估方式：

- **`All`**：始终返回 `true`
- **`Lifecycle`**：检查 `EventPayload::Lifecycle(_)`
- **`AgentSpawned`**：检查 `LifecycleEvent::Spawned`，且 `name.contains(name_pattern)` 或 `name_pattern == "*"`
- **`AgentTerminated`**：检查 `LifecycleEvent::Terminated` 或 `LifecycleEvent::Crashed`
- **`System`**：检查 `EventPayload::System(_)`
- **`SystemKeyword`**：通过 `Debug` trait 格式化系统事件，转为小写，检查是否 `contains(keyword)`
- **`MemoryUpdate`**：检查 `EventPayload::MemoryUpdate(_)`
- **`MemoryKeyPattern`**：检查 `delta.key.contains(key_pattern)` 或 `key_pattern == "*"`
- **`ContentMatch`**：使用 `describe_event()` 函数生成人类可读字符串，然后检查是否 `contains(substring)`（不区分大小写）

### 提示模板和 `{{event}}`

当触发器触发时，引擎将 `prompt_template` 中的 `{{event}}` 替换为人类可读的事件描述。`describe_event()` 函数生成的字符串如：

- `"Agent 'coder' (id: <uuid>) was spawned"`（智能体'coder'（ID：<uuid>）已生成）
- `"Agent <uuid> terminated: shutdown requested"`（智能体<uuid>终止：请求关闭）
- `"Agent <uuid> crashed: out of memory"`（智能体<uuid>崩溃：内存不足）
- `"Kernel started"`（内核已启动）
- `"Quota warning: agent <uuid>, tokens at 85.0%"`（配额警告：智能体<uuid>，令牌使用量85.0%）
- `"Health check failed: agent <uuid>, unresponsive for 30s"`（健康检查失败：智能体<uuid>，30秒无响应）
- `"Memory Created on key 'config' for agent <uuid>"`（为智能体<uuid>在键'config'上创建了内存）
- `"Tool 'web_search' succeeded (450ms): ..."`（工具'web_search'成功（450毫秒）：...）

### 最大触发次数和自动禁用

当 `max_fires` 设置为大于0的值时，一旦 `fire_count >= max_fires`，触发器会自动禁用自身（设置 `enabled = false`）。将 `max_fires` 设置为0意味着触发器无限期触发。

### 触发器使用场景

**监控智能体健康：**
```json
{
  "agent_id": "<ops-agent-uuid>",
  "pattern": {"content_match": {"substring": "health check failed"}},
  "prompt_template": "告警：{{event}}。调查并报告所有智能体的状态。",
  "max_fires": 0
}
```

**响应新智能体生成：**
```json
{
  "agent_id": "<orchestrator-uuid>",
  "pattern": {"agent_spawned": {"name_pattern": "*"}},
  "prompt_template": "刚刚创建了新智能体：{{event}}。更新编队名单。",
  "max_fires": 0
}
```

**一次性配额告警：**
```json
{
  "agent_id": "<admin-agent-uuid>",
  "pattern": {"system_keyword": {"keyword": "quota"}},
  "prompt_template": "检测到配额事件：{{event}}。建议采取纠正措施。",
  "max_fires": 1
}
```

---

## API端点

### 工作流端点

#### `POST /api/workflows` —— 创建工作流

注册新的工作流定义。

**请求体：**
```json
{
  "name": "my-pipeline",
  "description": "工作流的描述",
  "steps": [
    {
      "name": "step-1",
      "agent_name": "researcher",
      "prompt": "研究内容：{{input}}",
      "mode": "sequential",
      "timeout_secs": 120,
      "error_mode": "fail",
      "output_var": "research"
    }
  ]
}
```

**响应（201 Created）：**
```json
{ "workflow_id": "<uuid>" }
```

#### `GET /api/workflows` —— 列出所有工作流

返回已注册工作流摘要的数组。

**响应（200 OK）：**
```json
[
  {
    "id": "<uuid>",
    "name": "my-pipeline",
    "description": "工作流的描述",
    "steps": 3,
    "created_at": "2026-01-15T10:30:00Z"
  }
]
```

#### `POST /api/workflows/:id/run` —— 执行工作流

启动同步工作流执行。该调用会阻塞直到工作流完成或失败。

**请求体：**
```json
{ "input": "第一步的初始输入文本" }
```

**响应（200 OK）：**
```json
{
  "run_id": "<uuid>",
  "output": "最后一步的最终输出",
  "status": "completed"
}
```

**响应（500 Internal Server Error）：**
```json
{ "error": "Workflow execution failed" }
```

#### `GET /api/workflows/:id/runs` —— 列出工作流运行

返回所有工作流运行（当前实现中不按工作流ID过滤）。

**响应（200 OK）：**
```json
[
  {
    "id": "<uuid>",
    "workflow_name": "my-pipeline",
    "state": "completed",
    "steps_completed": 3,
    "started_at": "2026-01-15T10:30:00Z",
    "completed_at": "2026-01-15T10:32:15Z"
  }
]
```

### 触发器端点

#### `POST /api/triggers` —— 创建触发器

为智能体注册新的事件触发器。

**请求体：**
```json
{
  "agent_id": "<agent-uuid>",
  "pattern": "lifecycle",
  "prompt_template": "发生生命周期事件：{{event}}",
  "max_fires": 0
}
```

**响应（201 Created）：**
```json
{
  "trigger_id": "<uuid>",
  "agent_id": "<agent-uuid>"
}
```

#### `GET /api/triggers` —— 列出所有触发器

可选按智能体过滤：`GET /api/triggers?agent_id=<uuid>`

**响应（200 OK）：**
```json
[
  {
    "id": "<uuid>",
    "agent_id": "<agent-uuid>",
    "pattern": "lifecycle",
    "prompt_template": "事件：{{event}}",
    "enabled": true,
    "fire_count": 5,
    "max_fires": 0,
    "created_at": "2026-01-15T10:00:00Z"
  }
]
```

#### `PUT /api/triggers/:id` —— 启用/禁用触发器

切换触发器的启用状态。

**请求体：**
```json
{ "enabled": false }
```

**响应（200 OK）：**
```json
{ "status": "updated", "trigger_id": "<uuid>", "enabled": false }
```

#### `DELETE /api/triggers/:id` —— 删除触发器

**响应（200 OK）：**
```json
{ "status": "removed", "trigger_id": "<uuid>" }
```

**响应（404 Not Found）：**
```json
{ "error": "Trigger not found" }
```

---

## CLI命令

所有工作流和触发器CLI命令都需要运行中的OpenFang守护进程。

### 工作流命令

```
openfang workflow list
```
列出所有已注册的工作流，包括其ID、名称、步骤数和创建日期。

```
openfang workflow create <file>
```
从JSON文件创建工作流。文件应包含与 `POST /api/workflows` 请求体相同的JSON结构。

```
openfang workflow run <workflow_id> <input>
```
通过UUID执行工作流，并给定输入文本。阻塞直到完成并打印输出。

### 触发器命令

```
openfang trigger list [--agent-id <uuid>]
```
列出所有已注册的触发器。可选择按智能体ID过滤。

```
openfang trigger create <agent_id> <pattern_json> [--prompt <template>] [--max-fires <n>]
```
为指定智能体创建触发器。`pattern_json` 参数是描述模式的JSON字符串。

默认值：
- `--prompt`：`"Event: {{event}}"`
- `--max-fires`：`0`（无限制）

示例：
```bash
# 监控所有生命周期事件
openfang trigger create <agent-id> '"lifecycle"' --prompt "生命周期事件：{{event}}"

# 监控特定智能体的生成
openfang trigger create <agent-id> '{"agent_spawned":{"name_pattern":"coder"}}' --max-fires 1

# 监控包含"error"的内容
openfang trigger create <agent-id> '{"content_match":{"substring":"error"}}'
```

```
openfang trigger delete <trigger_id>
```
通过UUID删除触发器。

---

## 执行限制

### 运行记录驱逐上限

工作流引擎最多保留**200**条工作流运行记录（`WorkflowEngine::MAX_RETAINED_RUNS`）。创建新运行后超过此限制时，最旧的**已完成**或**失败**运行将被驱逐（按 `started_at` 排序）。状态为 `Pending`（等待中）或 `Running`（运行中）的运行永远不会被驱逐。

### 步骤超时

每个步骤都有可配置的 `timeout_secs`（默认：120秒）。超时通过 `tokio::time::timeout` 强制执行，每次尝试独立计时——重试模式为每次尝试提供全新的超时预算。分发步骤各自独立拥有自己的超时。

### 循环迭代上限

循环步骤受 `max_iterations` 限制（API中默认为5）。即使从未满足 `until` 条件，引擎也不会执行超过此次数的迭代。

### 每小时令牌配额

`AgentScheduler`（位于 `openfang-kernel/src/scheduler.rs`）通过 `UsageTracker` 跟踪每个智能体的令牌使用情况，使用滚动1小时窗口。如果智能体超过其 `ResourceQuota.max_llm_tokens_per_hour`，调度器返回 `OpenFangError::QuotaExceeded`。窗口在3600秒后自动重置。此配额适用于所有智能体交互，包括由工作流调用的交互。

---

## 工作流数据流图

```
                    输入
                      |
                      v
              +---------------+
              |   步骤1       |  模式：顺序
              |   智能体：A   |
              +-------+-------+
                      | 输出 -> 步骤2的 {{input}}
                      |          -> 如果设置了 output_var，则存入 variables["var1"]
                      v
              +---------------+
              |   步骤2       |  模式：分发
              |   智能体：B   |---+
              +---------------+   |
              +---------------+   |  并行执行
              |   步骤3       |   |  （所有步骤接收相同 {{input}}）
              |   智能体：C   |---+
              +---------------+   |
                      |           |
                      v           v
              +---------------+
              |   步骤4       |  模式：收集
              |  （无智能体） |  用 "---" 连接所有输出
              +-------+-------+
                      | 合并后的输出 -> {{input}}
                      v
              +---------------+
              |   步骤5       |  模式：条件 { condition: "issue" }
              |   智能体：D   |  （如果 {{input}} 不包含 "issue" 则跳过）
              +-------+-------+
                      |
                      v
              +---------------+
              |   步骤6       |  模式：循环 { max_iterations: 3, until: "DONE" }
              |   智能体：E   |  重复，将输出反馈为 {{input}}
              +-------+-------+
                      |
                      v
                 最终输出
```

---

## 内部架构说明

- `WorkflowEngine` 与 `OpenFangKernel` 解耦。`execute_run` 方法接受两个闭包：`agent_resolver`（将 `StepAgent` 解析为 `AgentId` 和名称）和 `send_message`（向智能体发送提示并返回输出和令牌计数）。这种设计使引擎可以在没有实时内核的情况下进行测试。
- 所有状态保存在 `Arc<RwLock<HashMap>>` 中，允许并发读取和串行写入。
- `TriggerEngine` 使用 `DashMap` 实现无锁并发访问，并带有 `agent_triggers` 索引，用于高效的按智能体触发器查找。
- 分发并行性使用 `futures::future::join_all`——连续组中的所有分发步骤同时启动。
- 触发器的 `evaluate` 方法在检查模式时对 `DashMap` 使用 `iter_mut()` 原子地递增触发次数，防止竞态条件。