# MCP与A2A集成指南

OpenFang实现了**模型上下文协议(MCP)**和**代理间协议(A2A)**，实现了与外部工具、IDE和其他代理框架的深度互操作。

---

## 目录

- [第一部分：MCP（模型上下文协议）](#第一部分mcp模型上下文协议)
  - [概述](#mcp概述)
  - [MCP客户端——连接外部服务器](#mcp客户端)
  - [MCP服务器——通过MCP暴露OpenFang](#mcp服务器)
  - [配置示例](#mcp配置示例)
  - [API端点](#mcp-api端点)
- [第二部分：A2A（代理间协议）](#第二部分a2a代理间协议)
  - [概述](#a2a概述)
  - [代理卡片](#代理卡片)
  - [A2A服务器](#a2a服务器)
  - [A2A客户端](#a2a客户端)
  - [任务生命周期](#任务生命周期)
  - [API端点](#a2a-api端点)
  - [配置](#a2a配置)
- [安全性](#安全性)

---

## 第一部分：MCP（模型上下文协议）

### MCP概述

模型上下文协议（MCP）是一种基于JSON-RPC 2.0的协议，用于标准化LLM应用发现和调用工具的方式。OpenFang支持双向MCP：

- **作为客户端**：OpenFang连接到外部MCP服务器（GitHub、文件系统、数据库、Puppeteer等），并将其工具提供给所有代理使用。
- **作为服务器**：OpenFang将其自身代理作为MCP工具暴露，使Cursor、VS Code和Claude Desktop等IDE可以直接调用OpenFang代理。

OpenFang实现了MCP协议版本`2024-11-05`。

**源代码文件：**
- 客户端：`crates/openfang-runtime/src/mcp.rs`
- 服务器处理器：`crates/openfang-runtime/src/mcp_server.rs`
- CLI服务器：`crates/openfang-cli/src/mcp.rs`
- 配置类型：`crates/openfang-types/src/config.rs`（`McpServerConfigEntry`， `McpTransportEntry`）

---

### MCP客户端

MCP客户端（`openfang-runtime`中的`McpConnection`）允许OpenFang连接到任何兼容MCP的服务器，并使用其工具，如同内置工具一样。

#### 配置

MCP服务器在`config.toml`中使用`[[mcp_servers]]`数组配置：

```toml
[[mcp_servers]]
name = "github"
timeout_secs = 30
env = ["GITHUB_PERSONAL_ACCESS_TOKEN"]

[mcp_servers.transport]
type = "stdio"
command = "npx"
args = ["-y", "@modelcontextprotocol/server-github"]
```

每个条目映射到一个`McpServerConfigEntry`结构体：

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `name` | `String` | 必需 | 显示名称，用于工具命名空间 |
| `transport` | `McpTransportEntry` | 必需 | 连接方式（stdio或SSE） |
| `timeout_secs` | `u64` | `30` | JSON-RPC请求超时时间 |
| `env` | `Vec<String>` | `[]` | 传递给子进程的环境变量 |

#### 传输类型

OpenFang支持两种MCP传输方式，由`McpTransport`定义：

**Stdio**——启动子进程并通过标准输入/输出进行通信，使用换行符分隔的JSON-RPC：

```toml
[mcp_servers.transport]
type = "stdio"
command = "npx"
args = ["-y", "@modelcontextprotocol/server-github"]
```

**SSE**——连接到远程HTTP端点并通过POST发送JSON-RPC：

```toml
[mcp_servers.transport]
type = "sse"
url = "https://mcp.example.com/api"
```

#### 工具命名空间

从MCP服务器发现的所有工具都使用`mcp_{服务器}_{工具}`的模式进行命名，以防止与内置工具或其他服务器的工具冲突。名称会转换为小写，连字符替换为下划线。

示例：
- 服务器`github`，工具`create_issue`变为`mcp_github_create_issue`
- 服务器`my-server`，工具`do_thing`变为`mcp_my_server_do_thing`

辅助函数（从`openfang_runtime::mcp`导出）：
- `format_mcp_tool_name(server, tool)`——构建带命名空间的名称
- `is_mcp_tool(name)`——检查工具名称是否以`mcp_`开头
- `extract_mcp_server(tool_name)`——从带命名空间的工具中提取服务器名称

#### 内核启动时自动连接

当内核启动时（`start_background_agents()`），它会检查`config.mcp_servers`。如果配置了任何服务器，它会生成一个后台任务调用`connect_mcp_servers()`。此方法：

1. 遍历配置中的每个`McpServerConfigEntry`
2. 将配置级别的`McpTransportEntry`转换为运行时的`McpTransport`
3. 调用`McpConnection::connect()`，该函数：
   - 启动子进程（stdio）或创建HTTP客户端（SSE）
   - 发送带有客户端信息的`initialize`握手
   - 发送`notifications/initialized`通知
   - 调用`tools/list`发现所有可用工具
   - 使用`mcp_{服务器}_{工具}`为每个工具添加命名空间
4. 将发现的`ToolDefinition`条目缓存到`kernel.mcp_tools`中
5. 将活动的`McpConnection`存储在`kernel.mcp_connections`中

连接后，内核会记录可用的MCP工具总数。

#### 工具发现与列表

MCP工具通过`available_tools()`合并到代理的可用工具集中：

```
内置工具（23个）+ 技能工具 + MCP工具 = 完整工具列表
```

当代理在其循环中调用MCP工具时，工具运行器会识别`mcp_`前缀，找到相应的`McpConnection`，去除命名空间前缀，并将`tools/call`请求转发到外部MCP服务器。

#### 连接生命周期

`McpConnection`结构体管理连接的生命周期：

```rust
pub struct McpConnection {
    config: McpServerConfig,
    tools: Vec<ToolDefinition>,
    transport: McpTransportHandle,  // Stdio或SSE
    next_id: u64,                   // JSON-RPC请求计数器
}
```

当连接被丢弃时，stdio子进程会通过`Drop`自动终止：

```rust
impl Drop for McpConnection {
    fn drop(&mut self) {
        if let McpTransportHandle::Stdio { ref mut child, .. } = self.transport {
            let _ = child.start_kill();
        }
    }
}
```

---

### MCP服务器

OpenFang也可以充当MCP服务器，将其代理作为可调用工具暴露给外部MCP客户端。

#### 工作原理

每个OpenFang代理都成为一个名为`openfang_agent_{名称}`的MCP工具（连字符替换为下划线）。该工具接受一个`message`字符串参数，并返回代理的响应。

例如，名为`code-reviewer`的代理变为MCP工具`openfang_agent_code_reviewer`。

#### CLI：`openfang mcp`

运行MCP服务器的主要方式是使用`openfang mcp`命令，它会启动一个基于stdio的MCP服务器：

```bash
openfang mcp
```

此命令：
1. 检查OpenFang守护进程是否正在运行（通过`find_daemon()`）
2. 如果找到，将所有工具调用通过其HTTP API代理到守护进程
3. 如果没有守护进程运行，则作为后备启动进程内内核
4. 从标准输入读取Content-Length帧格式的JSON-RPC消息
5. 向标准输出写入Content-Length帧格式的JSON-RPC响应

MCP服务器使用`McpBackend`，支持两种模式：
- `McpBackend::Daemon`——通过HTTP将请求转发到运行中的OpenFang守护进程
- `McpBackend::InProcess`——当没有可用的守护进程时启动完整内核

#### HTTP MCP端点

OpenFang还在`POST /mcp`上通过HTTP暴露MCP端点。与仅暴露代理的stdio服务器不同，HTTP端点暴露完整的工具集（内置工具+技能+MCP工具），并通过内核的`execute_tool()`管道执行工具。这意味着HTTP MCP端点支持：

- 所有23个内置工具（file_read， web_fetch等）
- 所有已安装的技能工具
- 所有已连接的MCP服务器工具

#### 支持的JSON-RPC方法

| 方法 | 描述 |
|--------|-------------|
| `initialize` | 握手；返回服务器能力和信息 |
| `notifications/initialized` | 客户端确认；无响应 |
| `tools/list` | 返回所有可用工具的名称、描述和输入模式 |
| `tools/call` | 执行工具并返回结果 |

未知方法会返回`-32601`（方法未找到）错误。

#### 协议详情

**消息帧格式**（stdio模式）：

```
Content-Length: 123\r\n
\r\n
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}
```

消息大小限制为10 MB（`MAX_MCP_MESSAGE_SIZE`）。超大的消息会被排空并拒绝。

**初始化握手：**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "capabilities": {},
    "clientInfo": { "name": "cursor", "version": "1.0" }
  }
}
```

响应：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2024-11-05",
    "capabilities": { "tools": {} },
    "serverInfo": { "name": "openfang", "version": "0.1.0" }
  }
}
```

**工具调用：**

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "openfang_agent_code_reviewer",
    "arguments": {
      "message": "Review this Python function for security issues..."
    }
  }
}
```

响应：

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [{
      "type": "text",
      "text": "I found 3 potential security issues..."
    }]
  }
}
```

#### 从IDE连接

**Cursor / VS Code（带MCP扩展）：**

添加到MCP配置文件（例如，`.cursor/mcp.json`或VS Code MCP设置）：

```json
{
  "mcpServers": {
    "openfang": {
      "command": "openfang",
      "args": ["mcp"]
    }
  }
}
```

**Claude Desktop：**

添加到`claude_desktop_config.json`：

```json
{
  "mcpServers": {
    "openfang": {
      "command": "openfang",
      "args": ["mcp"],
      "env": {}
    }
  }
}
```

配置完成后，所有OpenFang代理都会作为工具出现在IDE中。例如，您可以要求Claude Desktop"使用openfang代码审查代理审查此文件"。

---

### MCP配置示例

#### GitHub服务器（文件+问题+PR工具）

```toml
[[mcp_servers]]
name = "github"
timeout_secs = 30
env = ["GITHUB_PERSONAL_ACCESS_TOKEN"]

[mcp_servers.transport]
type = "stdio"
command = "npx"
args = ["-y", "@modelcontextprotocol/server-github"]
```

#### 文件系统服务器

```toml
[[mcp_servers]]
name = "filesystem"
timeout_secs = 10
env = []

[mcp_servers.transport]
type = "stdio"
command = "npx"
args = ["-y", "@modelcontextprotocol/server-filesystem", "/home/user/projects"]
```

#### PostgreSQL服务器

```toml
[[mcp_servers]]
name = "postgres"
timeout_secs = 30
env = ["DATABASE_URL"]

[mcp_servers.transport]
type = "stdio"
command = "npx"
args = ["-y", "@modelcontextprotocol/server-postgres"]
```

#### Puppeteer（浏览器自动化）

```toml
[[mcp_servers]]
name = "puppeteer"
timeout_secs = 60

[mcp_servers.transport]
type = "stdio"
command = "npx"
args = ["-y", "@modelcontextprotocol/server-puppeteer"]
```

#### 远程SSE服务器

```toml
[[mcp_servers]]
name = "remote-tools"
timeout_secs = 30

[mcp_servers.transport]
type = "sse"
url = "https://tools.example.com/mcp"
```

#### 多服务器配置

```toml
[[mcp_servers]]
name = "github"
env = ["GITHUB_PERSONAL_ACCESS_TOKEN"]
[mcp_servers.transport]
type = "stdio"
command = "npx"
args = ["-y", "@modelcontextprotocol/server-github"]

[[mcp_servers]]
name = "filesystem"
[mcp_servers.transport]
type = "stdio"
command = "npx"
args = ["-y", "@modelcontextprotocol/server-filesystem", "/home/user/projects"]

[[mcp_servers]]
name = "postgres"
env = ["DATABASE_URL"]
[mcp_servers.transport]
type = "stdio"
command = "npx"
args = ["-y", "@modelcontextprotocol/server-postgres"]
```

---

### MCP API端点

| 方法 | 路径 | 描述 |
|--------|------|-------------|
| `GET` | `/api/mcp/servers` | 列出已配置和已连接的MCP服务器及其工具 |
| `POST` | `/mcp` | 通过HTTP处理MCP JSON-RPC请求（完整工具执行） |

**GET /api/mcp/servers**响应：

```json
{
  "configured": [
    {
      "name": "github",
      "transport": { "type": "stdio", "command": "npx", "args": [...] },
      "timeout_secs": 30,
      "env": ["GITHUB_PERSONAL_ACCESS_TOKEN"]
    }
  ],
  "connected": [
    {
      "name": "github",
      "tools_count": 12,
      "tools": [
        { "name": "mcp_github_create_issue", "description": "[MCP:github] 创建GitHub问题" },
        { "name": "mcp_github_search_repos", "description": "[MCP:github] 搜索仓库" }
      ],
      "connected": true
    }
  ]
}
```

---

## 第二部分：A2A（代理间协议）

### A2A概述

代理间协议（A2A）最初由Google制定，实现了跨框架代理的互操作性。它允许使用不同框架构建的代理发现彼此的能力并交换任务。

OpenFang实现双向A2A：

- **作为服务器**：发布描述每个代理能力的代理卡片，接受任务提交，并跟踪任务生命周期。
- **作为客户端**：在启动时发现外部A2A代理，向其发送任务，并轮询结果。

**源代码文件：**
- 协议类型和逻辑：`crates/openfang-runtime/src/a2a.rs`
- API路由：`crates/openfang-api/src/routes.rs`
- 配置类型：`crates/openfang-types/src/config.rs`（`A2aConfig`， `ExternalAgent`）

---

### 代理卡片

代理卡片是一个JSON文档，描述代理的身份、能力和支持的交互模式。根据A2A规范，它在知名路径`/.well-known/agent.json`上提供。

`AgentCard`结构体：

```rust
pub struct AgentCard {
    pub name: String,
    pub description: String,
    pub url: String,                         // 端点URL（例如，"http://host/a2a"）
    pub version: String,                     // 协议版本
    pub capabilities: AgentCapabilities,
    pub skills: Vec<AgentSkill>,             // A2A技能描述符
    pub default_input_modes: Vec<String>,    // 例如，["text"]
    pub default_output_modes: Vec<String>,   // 例如，["text"]
}
```

**AgentCapabilities：**

```rust
pub struct AgentCapabilities {
    pub streaming: bool,                 // true —— OpenFang支持流式传输
    pub push_notifications: bool,        // false —— 当前未实现
    pub state_transition_history: bool,  // true —— 任务状态历史可用
}
```

**AgentSkill**（与OpenFang技能不同——这些是A2A能力描述符）：

```rust
pub struct AgentSkill {
    pub id: String,           // 匹配OpenFang工具名称
    pub name: String,         // 人类可读（下划线替换为空格）
    pub description: String,
    pub tags: Vec<String>,
    pub examples: Vec<String>,
}
```

代理卡片通过`build_agent_card()`从OpenFang代理清单构建。代理能力列表中的每个工具都成为一个A2A技能描述符。示例卡片：

```json
{
  "name": "code-reviewer",
  "description": "审查代码中的错误、安全问题和风格",
  "url": "http://127.0.0.1:50051/a2a",
  "version": "0.1.0",
  "capabilities": {
    "streaming": true,
    "pushNotifications": false,
    "stateTransitionHistory": true
  },
  "skills": [
    {
      "id": "file_read",
      "name": "file read",
      "description": "可以使用file_read工具",
      "tags": ["tool"],
      "examples": []
    }
  ],
  "defaultInputModes": ["text"],
  "defaultOutputModes": ["text"]
}
```

---

### A2A服务器

OpenFang通过REST API提供A2A请求。服务器端实现包括：

1. **在`/.well-known/agent.json`发布代理卡片**
2. **在`/a2a/agents`列出代理**
3. **通过`A2aTaskStore`进行任务提交和跟踪**

#### A2aTaskStore

`A2aTaskStore`是一个内存中的有界存储，用于跟踪A2A任务生命周期：

```rust
pub struct A2aTaskStore {
    tasks: Mutex<HashMap<String, A2aTask>>,
    max_tasks: usize,  // 默认：1000
}
```

关键特性：
- **有界**：当存储达到`max_tasks`时，它会逐出最旧的已完成/失败/取消的任务（FIFO）
- **线程安全**：使用`Mutex<HashMap>`进行并发访问
- **内核字段**：存储为`kernel.a2a_task_store`

`A2aTaskStore`的方法：
- `insert(task)`——添加新任务，如果达到容量则逐出旧任务
- `get(task_id)`——通过ID检索任务
- `update_status(task_id, status)`——更改任务状态
- `complete(task_id, response, artifacts)`——标记为已完成并附带响应
- `fail(task_id, error_message)`——标记为失败并附带错误信息
- `cancel(task_id)`——标记为已取消

#### 任务提交流程

当调用`POST /a2a/tasks/send`时：

1. 从A2A请求格式中提取消息文本（类型为"text"的部分）
2. 查找目标代理（目前使用第一个注册的代理）
3. 创建状态为`Working`的`A2aTask`并插入任务存储
4. 通过`kernel.send_message()`将消息发送给代理
5. 成功时：用代理的响应完成任务
6. 失败时：用错误信息标记任务失败
7. 返回最终任务状态

---

### A2A客户端

`A2aClient`结构体发现并与外部A2A代理交互：

```rust
pub struct A2aClient {
    client: reqwest::Client,  // 30秒超时
}
```

**方法：**

- `discover(url)`——获取`{url}/.well-known/agent.json`并解析代理卡片
- `send_task(url, message, session_id)`——发送JSON-RPC任务提交
- `get_task(url, task_id)`——轮询任务状态

#### 启动时自动发现

当内核启动且A2A已启用并配置了外部代理时，它会生成一个后台任务调用`discover_external_agents()`。此函数：

1. 创建`A2aClient`
2. 遍历每个配置的`ExternalAgent`
3. 从`{url}/.well-known/agent.json`获取每个代理的卡片
4. 记录成功发现的信息（名称、URL、技能数量）
5. 将发现的`(name, AgentCard)`对存储在`kernel.a2a_external_agents`中

失败的发现会记录为警告，但不会阻止启动。

#### 向外部代理发送任务

```rust
let client = A2aClient::new();
let task = client.send_task(
    "https://other-agent.example.com/a2a",
    "分析此数据集中的异常",
    Some("session-123"),
).await?;
println!("任务 {}：{:?}", task.id, task.status);
```

客户端发送JSON-RPC请求：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tasks/send",
  "params": {
    "message": {
      "role": "user",
      "parts": [{ "type": "text", "text": "分析此数据集中的异常..." }]
    },
    "sessionId": "session-123"
  }
}
```

---

### 任务生命周期

`A2aTask`跟踪跨代理交互的完整生命周期：

```rust
pub struct A2aTask {
    pub id: String,
    pub session_id: Option<String>,
    pub status: A2aTaskStatus,
    pub messages: Vec<A2aMessage>,
    pub artifacts: Vec<A2aArtifact>,
}
```

#### 任务状态

| 状态 | 描述 |
|--------|-------------|
| `Submitted` | 任务已接收但尚未开始 |
| `Working` | 代理正在积极处理任务 |
| `InputRequired` | 代理需要调用者提供更多信息 |
| `Completed` | 任务成功完成 |
| `Cancelled` | 调用者已取消任务 |
| `Failed` | 任务遇到错误 |

#### 消息格式

消息使用A2A特定格式，包含类型化的内容部分：

```rust
pub struct A2aMessage {
    pub role: String,          // "user"或"agent"
    pub parts: Vec<A2aPart>,
}

pub enum A2aPart {
    Text { text: String },
    File { name: String, mime_type: String, data: String },  // base64
    Data { mime_type: String, data: serde_json::Value },
}
```

#### 产物

任务可以生成产物（文件、结构化数据）以及消息：

```rust
pub struct A2aArtifact {
    pub name: String,
    pub parts: Vec<A2aPart>,
}
```

---

### A2A API端点

| 方法 | 路径 | 认证 | 描述 |
|--------|------|------|-------------|
| `GET` | `/.well-known/agent.json` | 公开 | 主要代理的代理卡片 |
| `GET` | `/a2a/agents` | 公开 | 列出所有代理卡片 |
| `POST` | `/a2a/tasks/send` | 公开 | 向代理提交任务 |
| `GET` | `/a2a/tasks/{id}` | 公开 | 获取任务状态和消息 |
| `POST` | `/a2a/tasks/{id}/cancel` | 公开 | 取消运行中的任务 |

#### GET /.well-known/agent.json

返回第一个注册代理的代理卡片。如果没有代理启动，返回占位卡片。

#### GET /a2a/agents

将所有注册代理作为代理卡片列出：

```json
{
  "agents": [
    {
      "name": "code-reviewer",
      "description": "审查代码中的错误和安全问题",
      "url": "http://127.0.0.1:50051/a2a",
      "version": "0.1.0",
      "capabilities": { "streaming": true, "pushNotifications": false, "stateTransitionHistory": true },
      "skills": [...],
      "defaultInputModes": ["text"],
      "defaultOutputModes": ["text"]
    }
  ],
  "total": 1
}
```

#### POST /a2a/tasks/send

提交任务。请求体遵循JSON-RPC 2.0格式：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tasks/send",
  "params": {
    "message": {
      "role": "user",
      "parts": [{ "type": "text", "text": "审查此代码的安全问题" }]
    },
    "sessionId": "optional-session-id"
  }
}
```

响应（已完成的任务）：

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "sessionId": "optional-session-id",
  "status": "completed",
  "messages": [
    {
      "role": "user",
      "parts": [{ "type": "text", "text": "审查此代码的安全问题" }]
    },
    {
      "role": "agent",
      "parts": [{ "type": "text", "text": "我发现了2个潜在问题..." }]
    }
  ],
  "artifacts": []
}
```

#### GET /a2a/tasks/{id}

轮询任务状态。如果任务未找到或已被逐出，返回`404`。

#### POST /a2a/tasks/{id}/cancel

取消运行中的任务。将其状态设置为`Cancelled`。如果任务未找到，返回`404`。

---

### A2A配置

A2A在`config.toml`的`[a2a]`部分配置：

```toml
[a2a]
enabled = true
listen_path = "/a2a"

[[a2a.external_agents]]
name = "research-agent"
url = "https://research.example.com"

[[a2a.external_agents]]
name = "data-analyst"
url = "https://data.example.com"
```

`A2aConfig`结构体：

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `enabled` | `bool` | `false` | A2A端点是否激活 |
| `listen_path` | `String` | `"/a2a"` | A2A端点的基本路径 |
| `external_agents` | `Vec<ExternalAgent>` | `[]` | 启动时要发现的外部代理 |

每个`ExternalAgent`：

| 字段 | 类型 | 描述 |
|-------|------|-------------|
| `name` | `String` | 此外部代理的显示名称 |
| `url` | `String` | 代理卡片发布的基本URL |

如果`a2a`为`None`（配置中不存在），所有A2A功能都将被禁用。A2A端点始终注册在路由器中，但发现和任务存储功能需要`enabled = true`。

---

## 安全性

### MCP安全性

**子进程沙箱**：Stdio MCP服务器使用`env_clear()`运行——子进程环境被完全清除。只有明确列入白名单的环境变量（在`env`字段中列出）和`PATH`会被传递。这防止了向不受信任的MCP服务器进程泄露秘密。

**路径遍历防护**：stdio MCP服务器的命令路径会进行验证，拒绝包含`..`的序列。

**SSRF防护**：SSE传输URL会检查已知元数据端点（169.254.169.254， metadata.google）以防止SSRF攻击。

**请求超时**：所有MCP请求都有可配置的超时时间（默认30秒），防止连接挂起。

**消息大小限制**：stdio MCP服务器强制执行10 MB的最大消息大小，防止内存耗尽攻击。超大的消息会被排空并拒绝。

### A2A安全性

**速率限制**：A2A端点与所有其他API端点一样，经过相同的GCRA速率限制器。

**API认证**：当在内核配置中设置了`api_key`时，所有API端点（包括A2A）都需要`Authorization: Bearer <key>`头。例外的是`/.well-known/agent.json`和健康检查端点，它们通常是公开的。

**任务存储边界**：`A2aTaskStore`是有界的（默认1000个任务），对已完成/失败/取消的任务进行FIFO逐出，防止因任务累积导致内存耗尽。

**外部代理发现**：`A2aClient`使用30秒超时，并发送`User-Agent: OpenFang/0.1 A2A`头。失败的发现会被记录，但不会阻止内核启动。

### 内核级防护

MCP和A2A工具执行都流经与所有其他工具调用相同的安全管道：
- 基于能力的访问控制（代理只能获得其授权的工具）
- 工具结果截断（50K字符硬限制）
- 全局60秒工具执行超时
- 循环防护检测（阻止重复的工具调用模式）
- 工具间数据流的污点跟踪