# API 参考

OpenFang 在守护进程运行时，会提供 REST API、WebSocket 端点和 SSE 流式接口。默认监听地址为 `http://127.0.0.1:4200`。

所有响应都包含安全头（CSP、X-Frame-Options、X-Content-Type-Options、HSTS），并受到基于 GCRA 的成本感知限流器保护，该限流器具有基于 IP 的令牌桶跟踪和自动清理过期条目的功能。OpenFang 实施了 16 种安全机制，包括 Merkle 审计追踪、污点跟踪、WASM 双重计量、Ed25519 清单签名、SSRF 防护、子进程沙箱和密钥归零。

## 目录

- [认证](#认证)
- [智能体端点](#智能体端点)
- [工作流端点](#工作流端点)
- [触发器端点](#触发器端点)
- [记忆端点](#记忆端点)
- [渠道端点](#渠道端点)
- [模板端点](#模板端点)
- [系统端点](#系统端点)
- [模型目录端点](#模型目录端点)
- [提供商配置端点](#提供商配置端点)
- [技能与市场端点](#技能与市场端点)
- [ClawHub 端点](#clawhub-端点)
- [MCP 与 A2A 协议端点](#mcp-与-a2a-协议端点)
- [审计与安全端点](#审计与安全端点)
- [使用量与分析端点](#使用量与分析端点)
- [迁移端点](#迁移端点)
- [会话管理端点](#会话管理端点)
- [WebSocket 协议](#websocket-协议)
- [SSE 流式传输](#sse-流式传输)
- [兼容 OpenAI 的 API](#兼容-openai-的-api)
- [错误响应](#错误响应)

---

## 认证

当在 `config.toml` 中配置了 API 密钥时，所有端点（`/api/health` 和 `/` 除外）都需要 Bearer 令牌：

```
Authorization: Bearer <你的-api-密钥>
```

### 设置 API 密钥

添加到 `~/.openfang/config.toml`：

```toml
api_key = "你的-秘密-api-密钥"
```

### 无认证

如果 `api_key` 为空或未设置，则无需认证即可访问 API。在此模式下，CORS 仅限于 localhost 来源。

### 公共端点（无需认证）

- `GET /api/health`
- `GET /` (WebChat 界面)

---

## 智能体端点

### GET /api/agents

列出所有正在运行的智能体。

**响应** `200 OK`：

```json
[
  {
    "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "name": "hello-world",
    "state": "Running",
    "created_at": "2025-01-15T10:30:00Z",
    "model_provider": "groq",
    "model_name": "llama-3.3-70b-versatile"
  }
]
```

### GET /api/agents/{id}

返回单个智能体的详细信息。

**响应** `200 OK`：

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "name": "hello-world",
  "state": "Running",
  "created_at": "2025-01-15T10:30:00Z",
  "session_id": "s1b2c3d4-...",
  "model": {
    "provider": "groq",
    "model": "llama-3.3-70b-versatile"
  },
  "capabilities": {
    "tools": ["file_read", "file_list", "web_fetch"],
    "network": []
  },
  "description": "一个友好的问候智能体",
  "tags": []
}
```

### POST /api/agents

根据 TOML 清单生成一个新的智能体。

**请求体** (JSON)：

```json
{
  "manifest_toml": "name = \"my-agent\"\nversion = \"0.1.0\"\ndescription = \"测试智能体\"\nauthor = \"me\"\nmodule = \"builtin:chat\"\n\n[model]\nprovider = \"groq\"\nmodel = \"llama-3.3-70b-versatile\"\n\n[capabilities]\ntools = [\"file_read\", \"web_fetch\"]\nmemory_read = [\"*\"]\nmemory_write = [\"self.*\"]\n"
}
```

**响应** `201 Created`：

```json
{
  "agent_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "name": "my-agent"
}
```

### PUT /api/agents/{id}/update

在运行时更新智能体的配置。

**请求体**：

```json
{
  "description": "更新后的描述",
  "system_prompt": "你是一个专业助手。",
  "tags": ["updated", "v2"]
}
```

**响应** `200 OK`：

```json
{
  "status": "updated",
  "agent_id": "a1b2c3d4-..."
}
```

### PUT /api/agents/{id}/mode

设置智能体的操作模式。`Stable` 模式会固定当前模型并冻结技能注册表。`Normal` 模式恢复默认行为。

**请求体**：

```json
{
  "mode": "Stable"
}
```

**响应** `200 OK`：

```json
{
  "status": "updated",
  "mode": "Stable",
  "agent_id": "a1b2c3d4-..."
}
```

### POST /api/agents/{id}/message

向智能体发送消息并接收完整响应。

**请求体**：

```json
{
  "message": "当前目录下有哪些文件？"
}
```

**响应** `200 OK`：

```json
{
  "response": "以下是当前目录下的文件：\n- Cargo.toml\n- README.md\n...",
  "input_tokens": 142,
  "output_tokens": 87,
  "iterations": 1
}
```

### GET /api/agents/{id}/session

返回智能体的对话历史。

**响应** `200 OK`：

```json
{
  "session_id": "s1b2c3d4-...",
  "agent_id": "a1b2c3d4-...",
  "message_count": 4,
  "context_window_tokens": 1250,
  "messages": [
    {
      "role": "User",
      "content": "你好"
    },
    {
      "role": "Assistant",
      "content": "你好！有什么可以帮你的吗？"
    }
  ]
}
```

### DELETE /api/agents/{id}

终止智能体并将其从注册表中移除。

**响应** `200 OK`：

```json
{
  "status": "killed",
  "agent_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

---

## 工作流端点

### GET /api/workflows

列出所有已注册的工作流。

**响应** `200 OK`：

```json
[
  {
    "id": "w1b2c3d4-...",
    "name": "code-review-pipeline",
    "description": "自动化代码审查工作流",
    "steps": 3,
    "created_at": "2025-01-15T10:30:00Z"
  }
]
```

### POST /api/workflows

创建新的工作流定义。

**请求体** (JSON)：

```json
{
  "name": "code-review-pipeline",
  "description": "使用多个智能体审查代码更改",
  "steps": [
    {
      "name": "analyze",
      "agent_name": "coder",
      "prompt": "分析此代码以查找潜在问题：{{input}}",
      "mode": "sequential",
      "timeout_secs": 120,
      "error_mode": "fail",
      "output_var": "analysis"
    },
    {
      "name": "security-check",
      "agent_name": "security-auditor",
      "prompt": "审查此代码分析是否存在安全漏洞：{{analysis}}",
      "mode": "sequential",
      "timeout_secs": 120,
      "error_mode": "skip"
    },
    {
      "name": "summarize",
      "agent_name": "writer",
      "prompt": "根据以下内容撰写一份简洁的代码审查摘要：{{analysis}}",
      "mode": "sequential",
      "timeout_secs": 60,
      "error_mode": "fail"
    }
  ]
}
```

**步骤配置选项：**

| 字段 | 类型 | 描述 |
|-------|------|-------------|
| `name` | 字符串 | 步骤名称 |
| `agent_id` | 字符串 | 智能体 UUID (使用此项或 `agent_name`) |
| `agent_name` | 字符串 | 智能体名称 (使用此项或 `agent_id`) |
| `prompt` | 字符串 | 包含 `{{input}}` 和 `{{output_var}}` 占位符的提示模板 |
| `mode` | 字符串 | `"sequential"`, `"fan_out"`, `"collect"`, `"conditional"`, `"loop"` |
| `timeout_secs` | 整数 | 每步超时时间（默认：120） |
| `error_mode` | 字符串 | `"fail"`, `"skip"`, `"retry"` |
| `max_retries` | 整数 | 用于 `"retry"` 错误模式（默认：3） |
| `output_var` | 字符串 | 存储输出供后续步骤使用的变量名 |
| `condition` | 字符串 | 用于 `"conditional"` 模式 |
| `max_iterations` | 整数 | 用于 `"loop"` 模式（默认：5） |
| `until` | 字符串 | 用于 `"loop"` 模式：停止条件 |

**响应** `201 Created`：

```json
{
  "workflow_id": "w1b2c3d4-..."
}
```

### POST /api/workflows/{id}/run

执行工作流。

**请求体**：

```json
{
  "input": "审查这个拉取请求：..."
}
```

**响应** `200 OK`：

```json
{
  "run_id": "r1b2c3d4-...",
  "output": "代码审查摘要：\n- 未发现关键问题\n...",
  "status": "completed"
}
```

### GET /api/workflows/{id}/runs

列出工作流的执行历史。

**响应** `200 OK`：

```json
[
  {
    "id": "r1b2c3d4-...",
    "workflow_name": "code-review-pipeline",
    "state": "Completed",
    "steps_completed": 3,
    "started_at": "2025-01-15T10:30:00Z",
    "completed_at": "2025-01-15T10:32:15Z"
  }
]
```

---

## 触发器端点

### GET /api/triggers

列出所有触发器。可选择按智能体过滤。

**查询参数：**
- `agent_id` (可选)：按智能体 UUID 过滤

**响应** `200 OK`：

```json
[
  {
    "id": "t1b2c3d4-...",
    "agent_id": "a1b2c3d4-...",
    "pattern": {"lifecycle": {}},
    "prompt_template": "事件：{{event}}",
    "enabled": true,
    "fire_count": 5,
    "max_fires": 0,
    "created_at": "2025-01-15T10:30:00Z"
  }
]
```

### POST /api/triggers

创建新的事件触发器。

**请求体**：

```json
{
  "agent_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "pattern": {
    "agent_spawned": {
      "name_pattern": "*"
    }
  },
  "prompt_template": "一个新智能体已生成：{{event}}。审查其能力。",
  "max_fires": 0
}
```

**支持的模式类型：**

| 模式 | 描述 |
|---------|-------------|
| `{"lifecycle": {}}` | 所有生命周期事件 |
| `{"agent_spawned": {"name_pattern": "*"}}` | 智能体生成事件 |
| `{"agent_terminated": {}}` | 智能体终止事件 |
| `{"all": {}}` | 所有事件 |

**响应** `201 Created`：

```json
{
  "trigger_id": "t1b2c3d4-...",
  "agent_id": "a1b2c3d4-..."
}
```

### PUT /api/triggers/{id}

更新现有触发器的配置。

**请求体**：

```json
{
  "prompt_template": "更新后的模板：{{event}}",
  "enabled": false,
  "max_fires": 10
}
```

**响应** `200 OK`：

```json
{
  "status": "updated",
  "trigger_id": "t1b2c3d4-..."
}
```

### DELETE /api/triggers/{id}

移除触发器。

**响应** `200 OK`：

```json
{
  "status": "removed",
  "trigger_id": "t1b2c3d4-..."
}
```

---

## 记忆端点

### GET /api/memory/agents/{id}/kv

列出智能体的所有键值对。

**响应** `200 OK`：

```json
{
  "kv_pairs": [
    {"key": "preferences", "value": {"theme": "dark"}},
    {"key": "state", "value": {"step": 3}}
  ]
}
```

### GET /api/memory/agents/{id}/kv/{key}

获取特定的键值对。

**响应** `200 OK`：

```json
{
  "key": "preferences",
  "value": {"theme": "dark"}
}
```

**响应** `404 Not Found` (键不存在)：

```json
{
  "error": "未找到键 'preferences'"
}
```

### PUT /api/memory/agents/{id}/kv/{key}

设置键值对。创建或覆盖。

**请求体**：

```json
{
  "value": {"theme": "dark", "language": "en"}
}
```

**响应** `200 OK`：

```json
{
  "status": "stored",
  "key": "preferences"
}
```

### DELETE /api/memory/agents/{id}/kv/{key}

删除键值对。

**响应** `200 OK`：

```json
{
  "status": "deleted",
  "key": "preferences"
}
```

---

## 渠道端点

### GET /api/channels

列出已配置的渠道适配器及其状态。支持 40 种渠道适配器，包括 Telegram、Discord、Slack、WhatsApp、Matrix、Email、Teams、Mattermost、IRC、Google Chat、Twitch、Rocket.Chat、Zulip、XMPP、LINE、Viber、Messenger、Reddit、Mastodon、Bluesky 等。

**响应** `200 OK`：

```json
{
  "channels": [
    {
      "name": "telegram",
      "enabled": true,
      "has_token": true
    },
    {
      "name": "discord",
      "enabled": true,
      "has_token": false
    }
  ],
  "total": 2
}
```

---

## 模板端点

### GET /api/templates

从智能体目录列出可用的智能体模板。

**响应** `200 OK`：

```json
{
  "templates": [
    {
      "name": "hello-world",
      "description": "一个友好的问候智能体",
      "path": "/home/user/.openfang/agents/hello-world/agent.toml"
    },
    {
      "name": "coder",
      "description": "专业编码助手",
      "path": "/home/user/.openfang/agents/coder/agent.toml"
    }
  ],
  "total": 30
}
```

### GET /api/templates/{name}

获取特定模板的清单和原始 TOML。

**响应** `200 OK`：

```json
{
  "name": "hello-world",
  "manifest": {
    "name": "hello-world",
    "description": "一个友好的问候智能体",
    "module": "builtin:chat",
    "tags": [],
    "model": {
      "provider": "groq",
      "model": "llama-3.3-70b-versatile"
    },
    "capabilities": {
      "tools": ["file_read", "file_list", "web_fetch"],
      "network": []
    }
  },
  "manifest_toml": "name = \"hello-world\"\nversion = \"0.1.0\"\n..."
}
```

---

## 系统端点

### GET /api/health

公开的健康检查。无需认证。返回系统状态的删节子集（无数据库或智能体数量详情）。

**响应** `200 OK`：

```json
{
  "status": "ok",
  "uptime_seconds": 3600,
  "panic_count": 0,
  "restart_count": 0
}
```

当所有系统正常时，`status` 字段为 `"ok"`，当数据库无法访问时为 `"degraded"`。

### GET /api/health/detail

包含所有依赖状态的完整健康检查。需要认证。与公开的 `/api/health` 不同，此端点包含数据库连接性和智能体计数。

**响应** `200 OK`：

```json
{
  "status": "ok",
  "uptime_seconds": 3600,
  "panic_count": 0,
  "restart_count": 0,
  "agent_count": 3,
  "database": "connected",
  "config_warnings": []
}
```

### GET /api/status

包含所有智能体的详细内核状态。

**响应** `200 OK`：

```json
{
  "status": "running",
  "agent_count": 2,
  "data_dir": "/home/user/.openfang/data",
  "default_provider": "groq",
  "default_model": "llama-3.3-70b-versatile",
  "uptime_seconds": 3600,
  "agents": [
    {
      "id": "a1b2c3d4-...",
      "name": "hello-world",
      "state": "Running",
      "created_at": "2025-01-15T10:30:00Z",
      "model_provider": "groq",
      "model_name": "llama-3.3-70b-versatile"
    }
  ]
}
```

### GET /api/version

构建和版本信息。

**响应** `200 OK`：

```json
{
  "name": "openfang",
  "version": "0.1.0",
  "build_date": "2025-01-15",
  "git_sha": "abc1234",
  "rust_version": "1.82.0",
  "platform": "linux",
  "arch": "x86_64"
}
```

### POST /api/shutdown

启动优雅关闭。智能体状态将保存到 SQLite，以便下次启动时恢复。

**响应** `200 OK`：

```json
{
  "status": "shutting_down"
}
```

### GET /api/profiles

列出可用的智能体配置文件（针对常见用例的预定义配置）。

**响应** `200 OK`：

```json
{
  "profiles": [
    {
      "name": "coder",
      "tier": "smart",
      "description": "专业编码助手"
    },
    {
      "name": "researcher",
      "tier": "frontier",
      "description": "深度研究与分析"
    }
  ]
}
```

### GET /api/tools

列出智能体可以使用的所有可用工具。

**响应** `200 OK`：

```json
{
  "tools": [
    "file_read",
    "file_write",
    "file_list",
    "web_fetch",
    "web_search",
    "shell_exec",
    "kv_get",
    "kv_set",
    "agent_call"
  ],
  "total": 23
}
```

### GET /api/config

检索当前内核配置（密钥已编辑）。

**响应** `200 OK`：

```json
{
  "data_dir": "/home/user/.openfang/data",
  "default_provider": "groq",
  "default_model": "llama-3.3-70b-versatile",
  "listen_addr": "127.0.0.1:4200",
  "api_key_set": true,
  "channels_configured": 2,
  "mcp_servers": 1
}
```

### GET /api/peers

列出 OFP（OpenFang 协议）对等节点及其连接状态。

**响应** `200 OK`：

```json
{
  "peers": [
    {
      "node_id": "peer-1",
      "address": "192.168.1.100:4000",
      "state": "connected",
      "authenticated": true,
      "last_seen": "2025-01-15T10:30:00Z"
    }
  ]
}
```

### GET /api/sessions

列出所有智能体中的活动会话。

**响应** `200 OK`：

```json
{
  "sessions": [
    {
      "id": "s1b2c3d4-...",
      "agent_id": "a1b2c3d4-...",
      "agent_name": "coder",
      "message_count": 12,
      "created_at": "2025-01-15T10:30:00Z"
    }
  ]
}
```

### DELETE /api/sessions/{id}

删除特定会话及其对话历史。

**响应** `200 OK`：

```json
{
  "status": "deleted",
  "session_id": "s1b2c3d4-..."
}
```

---

## 模型目录端点

OpenFang 维护一个内置目录，包含来自 20 个提供商的 51 多个模型。这些端点允许您浏览可用模型、检查提供商认证状态以及解析模型别名。

### GET /api/models

列出完整的模型目录。返回所有已知模型及其提供商、层级、上下文窗口和定价信息。

**响应** `200 OK`：

```json
{
  "models": [
    {
      "id": "claude-sonnet-4-20250514",
      "provider": "anthropic",
      "display_name": "Claude Sonnet 4",
      "tier": "frontier",
      "context_window": 200000,
      "input_cost_per_1m": 3.0,
      "output_cost_per_1m": 15.0,
      "supports_tools": true,
      "supports_vision": true,
      "supports_streaming": true
    },
    {
      "id": "gemini-2.5-flash",
      "provider": "gemini",
      "display_name": "Gemini 2.5 Flash",
      "tier": "smart",
      "context_window": 1048576,
      "input_cost_per_1m": 0.15,
      "output_cost_per_1m": 0.6,
      "supports_tools": true,
      "supports_vision": true,
      "supports_streaming": true
    }
  ],
  "total": 51
}
```

### GET /api/models/{id}

获取特定模型的详细信息。

**响应** `200 OK`：

```json
{
  "id": "llama-3.3-70b-versatile",
  "provider": "groq",
  "display_name": "Llama 3.3 70B",
  "tier": "fast",
  "context_window": 131072,
  "input_cost_per_1m": 0.59,
  "output_cost_per_1m": 0.79,
  "supports_tools": true,
  "supports_vision": false,
  "supports_streaming": true
}
```

**响应** `404 Not Found`：

```json
{
  "error": "目录中未找到模型 'unknown-model'"
}
```

### GET /api/models/aliases

列出所有模型别名。别名提供解析为完整模型 ID 的短名称（例如，`sonnet` 解析为 `claude-sonnet-4-20250514`）。

**响应** `200 OK`：

```json
{
  "aliases": {
    "sonnet": "claude-sonnet-4-20250514",
    "opus": "claude-opus-4-20250514",
    "haiku": "claude-3-5-haiku-20241022",
    "flash": "gemini-2.5-flash",
    "gpt4": "gpt-4o",
    "llama": "llama-3.3-70b-versatile",
    "deepseek": "deepseek-chat",
    "grok": "grok-2",
    "jamba": "jamba-1.5-large"
  },
  "total": 23
}
```

### GET /api/providers

列出所有已知的 LLM 提供商及其认证状态。认证状态通过检查环境变量是否存在来检测（从不读取秘密值）。

**响应** `200 OK`：

```json
{
  "providers": [
    {
      "name": "anthropic",
      "display_name": "Anthropic",
      "auth_status": "configured",
      "env_var": "ANTHROPIC_API_KEY",
      "base_url": "https://api.anthropic.com",
      "model_count": 3
    },
    {
      "name": "groq",
      "display_name": "Groq",
      "auth_status": "configured",
      "env_var": "GROQ_API_KEY",
      "base_url": "https://api.groq.com/openai",
      "model_count": 4
    },
    {
      "name": "ollama",
      "display_name": "Ollama",
      "auth_status": "no_key_needed",
      "base_url": "http://localhost:11434",
      "model_count": 0
    }
  ],
  "total": 20
}
```

---

## 提供商配置端点

在运行时管理 LLM 提供商 API 密钥，无需编辑配置文件或重启守护进程。

### POST /api/providers/{name}/key

为提供商设置 API 密钥。密钥安全存储并立即生效。

**请求体**：

```json
{
  "api_key": "sk-..."
}
```

**响应** `200 OK`：

```json
{
  "status": "configured",
  "provider": "anthropic"
}
```

### DELETE /api/providers/{name}/key

移除提供商的 API 密钥。使用此提供商的智能体将回退到 FallbackDriver 或失败。

**响应** `200 OK`：

```json
{
  "status": "removed",
  "provider": "anthropic"
}
```

### POST /api/providers/{name}/test

通过进行最小 API 调用来测试提供商连接性。验证配置的 API 密钥是否有效以及提供商端点是否可达。

**响应** `200 OK`：

```json
{
  "status": "ok",
  "provider": "anthropic",
  "latency_ms": 245,
  "model_tested": "claude-sonnet-4-20250514"
}
```

**响应** `401 Unauthorized`：

```json
{
  "status": "failed",
  "provider": "anthropic",
  "error": "无效的 API 密钥"
}
```

---

## 技能与市场端点

管理技能注册表。技能通过 Python、Node.js、WASM 或仅提示模块扩展智能体能力。所有技能安装都经过 SHA256 验证和提示注入扫描。

### GET /api/skills

列出所有已安装的技能。

**响应** `200 OK`：

```json
{
  "skills": [
    {
      "name": "github",
      "version": "1.0.0",
      "runtime": "prompt_only",
      "description": "用于议题、PR 和仓库的 GitHub 集成",
      "bundled": true
    },
    {
      "name": "docker",
      "version": "1.0.0",
      "runtime": "prompt_only",
      "description": "Docker 容器管理",
      "bundled": true
    }
  ],
  "total": 60
}
```

### POST /api/skills/install

从本地路径或 URL 安装技能。安装前会验证技能清单（SHA256 校验和）并扫描提示注入。

**请求体**：

```json
{
  "source": "/path/to/skill",
  "verify": true
}
```

**响应** `201 Created`：

```json
{
  "status": "installed",
  "skill": "my-custom-skill",
  "version": "1.0.0"
}
```

### POST /api/skills/uninstall

移除已安装的技能。捆绑技能无法卸载。

**请求体**：

```json
{
  "name": "my-custom-skill"
}
```

**响应** `200 OK`：

```json
{
  "status": "uninstalled",
  "skill": "my-custom-skill"
}
```

### POST /api/skills/create

从模板创建新技能。

**请求体**：

```json
{
  "name": "my-skill",
  "runtime": "python",
  "description": "一个自定义技能"
}
```

**响应** `201 Created`：

```json
{
  "status": "created",
  "skill": "my-skill",
  "path": "/home/user/.openfang/skills/my-skill"
}
```

### GET /api/marketplace/search

在 FangHub 市场上搜索社区技能。

**查询参数：**
- `q` (必需)：搜索查询字符串
- `page` (可选)：页码（默认：1）

**响应** `200 OK`：

```json
{
  "results": [
    {
      "name": "weather-api",
      "author": "community",
      "description": "实时天气数据集成",
      "downloads": 1250,
      "version": "2.1.0"
    }
  ],
  "total": 1,
  "page": 1
}
```

---

## ClawHub 端点

从 ClawHub（OpenClaw 生态系统兼容性）浏览和安装技能。所有安装都经过完整的安全流程：SHA256 验证、SKILL.md 安全扫描和信任边界执行。

### GET /api/clawhub/search

在 ClawHub 中搜索兼容技能。

**查询参数：**
- `q` (必需)：搜索查询

**响应** `200 OK`：

```json
{
  "results": [
    {
      "slug": "data-pipeline",
      "name": "Data Pipeline",
      "description": "ETL 数据管道自动化",
      "author": "clawhub-community",
      "version": "1.2.0"
    }
  ],
  "total": 1
}
```

### GET /api/clawhub/browse

浏览 ClawHub 分类。

**查询参数：**
- `category` (可选)：按分类过滤
- `page` (可选)：页码（默认：1）

**响应** `200 OK`：

```json
{
  "skills": [
    {
      "slug": "data-pipeline",
      "name": "Data Pipeline",
      "category": "data",
      "description": "ETL 数据管道自动化"
    }
  ],
  "total": 15,
  "page": 1
}
```

### GET /api/clawhub/skill/{slug}

获取特定 ClawHub 技能的详细信息。

**响应** `200 OK`：

```json
{
  "slug": "data-pipeline",
  "name": "Data Pipeline",
  "description": "ETL 数据管道自动化",
  "author": "clawhub-community",
  "version": "1.2.0",
  "runtime": "python",
  "readme": "# 数据管道\n\n自动化 ETL...",
  "sha256": "a1b2c3d4..."
}
```

### POST /api/clawhub/install

从 ClawHub 安装技能。下载、验证 SHA256 校验和、扫描提示注入，并自动将 SKILL.md 格式转换为 OpenFang skill.toml。

**请求体**：

```json
{
  "slug": "data-pipeline"
}
```

**响应** `201 Created`：

```json
{
  "status": "installed",
  "skill": "data-pipeline",
  "version": "1.2.0",
  "converted_from": "SKILL.md"
}
```

---

## MCP 与 A2A 协议端点

OpenFang 同时支持用于工具互操作的模型上下文协议（MCP）和用于跨系统智能体通信的智能体间（A2A）协议。

### GET /api/mcp/servers

列出已配置和已连接的 MCP 服务器及其可用工具。

**响应** `200 OK`：

```json
{
  "servers": [
    {
      "name": "filesystem",
      "transport": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem"],
      "connected": true,
      "tools": [
        {
          "name": "mcp_filesystem_read_file",
          "description": "从文件系统读取文件"
        },
        {
          "name": "mcp_filesystem_write_file",
          "description": "将内容写入文件"
        }
      ]
    }
  ],
  "total": 1
}
```

### POST /mcp

MCP HTTP 传输端点。接受 JSON-RPC 2.0 请求，并通过 MCP 协议向外部客户端暴露 OpenFang 工具。

**请求体** (JSON-RPC 2.0)：

```json
{
  "jsonrpc": "2.0",
  "method": "tools/list",
  "id": 1
}
```

**响应** `200 OK`：

```json
{
  "jsonrpc": "2.0",
  "result": {
    "tools": [
      {
        "name": "file_read",
        "description": "读取文件内容",
        "inputSchema": {
          "type": "object",
          "properties": {
            "path": {"type": "string"}
          }
        }
      }
    ]
  },
  "id": 1
}
```

### GET /.well-known/agent.json

A2A 智能体卡发现端点。返回服务器的 A2A 智能体卡，描述其能力、支持的协议和可用智能体。

**响应** `200 OK`：

```json
{
  "name": "OpenFang",
  "description": "OpenFang 智能体操作系统",
  "url": "http://127.0.0.1:4200",
  "version": "0.1.0",
  "capabilities": {
    "streaming": true,
    "pushNotifications": false
  },
  "skills": [
    {
      "id": "chat",
      "name": "聊天",
      "description": "与任何智能体进行通用聊天"
    }
  ]
}
```

### GET /a2a/agents

列出通过 A2A 协议可用的智能体。

**响应** `200 OK`：

```json
{
  "agents": [
    {
      "id": "a1b2c3d4-...",
      "name": "coder",
      "description": "专业编码助手",
      "skills": ["code-review", "debugging", "refactoring"]
    }
  ]
}
```

### POST /a2a/tasks/send

通过 A2A 协议向智能体发送任务。遵循 Google A2A 规范进行智能体间任务委派。

**请求体**：

```json
{
  "agent_id": "a1b2c3d4-...",
  "message": {
    "role": "user",
    "parts": [
      {"text": "审查此代码是否存在安全问题"}
    ]
  }
}
```

**响应** `200 OK`：

```json
{
  "task_id": "task-1234-...",
  "status": "completed",
  "result": {
    "role": "agent",
    "parts": [
      {"text": "我发现 2 个潜在安全问题..."}
    ]
  }
}
```

### GET /a2a/tasks/{id}

获取 A2A 任务的状态和结果。

**响应** `200 OK`：

```json
{
  "task_id": "task-1234-...",
  "status": "completed",
  "created_at": "2025-01-15T10:30:00Z",
  "completed_at": "2025-01-15T10:30:05Z",
  "result": {
    "role": "agent",
    "parts": [
      {"text": "分析完成..."}
    ]
  }
}
```

### POST /a2a/tasks/{id}/cancel

取消正在运行的 A2A 任务。

**响应** `200 OK`：

```json
{
  "task_id": "task-1234-...",
  "status": "cancelled"
}
```

---

## 审计与安全端点

OpenFang 为所有安全相关操作维护一个 Merkle 哈希链审计追踪。这些端点允许检查和验证审计日志的完整性。

### GET /api/audit/recent

检索最近的审计日志条目。

**查询参数：**
- `limit` (可选)：要返回的条目数（默认：50，最大：500）

**响应** `200 OK`：

```json
{
  "entries": [
    {
      "id": 1042,
      "timestamp": "2025-01-15T10:30:00Z",
      "event_type": "agent_spawned",
      "agent_id": "a1b2c3d4-...",
      "details": "智能体 'coder' 使用模型 groq/llama-3.3-70b-versatile 生成",
      "hash": "a1b2c3d4e5f6...",
      "prev_hash": "f6e5d4c3b2a1..."
    }
  ],
  "total": 1042
}
```

### GET /api/audit/verify

验证 Merkle 哈希链审计追踪的完整性。遍历整个链并报告任何断开的链接。

**响应** `200 OK`：

```json
{
  "status": "valid",
  "chain_length": 1042,
  "first_entry": "2025-01-10T08:00:00Z",
  "last_entry": "2025-01-15T10:30:00Z"
}
```

**响应** `200 OK` (链已断开)：

```json
{
  "status": "broken",
  "chain_length": 1042,
  "break_at": 847,
  "error": "条目 847 处哈希不匹配"
}
```

### GET /api/security

安全状态概览，显示所有 16 种安全系统的状态。

**响应** `200 OK`：

```json
{
  "security_systems": {
    "merkle_audit_trail": "active",
    "taint_tracking": "active",
    "wasm_dual_metering": "active",
    "security_headers": "active",
    "health_redaction": "active",
    "subprocess_sandbox": "active",
    "manifest_signing": "active",
    "gcra_rate_limiter": "active",
    "secret_zeroization": "active",
    "path_traversal_prevention": "active",
    "ssrf_protection": "active",
    "capability_inheritance_validation": "active",
    "ofp_hmac_auth": "active",
    "prompt_injection_scanning": "active",
    "loop_guard": "active",
    "session_repair": "active"
  },
  "total_systems": 16,
  "all_active": true
}
```

---

## 使用量与分析端点

跟踪所有智能体的令牌使用量、成本和模型利用率。由计量引擎驱动，并根据模型目录估算成本。

### GET /api/usage

获取总体使用量统计。

**查询参数：**
- `period` (可选)：时间段 (`hour`， `day`, `week`， `month`；默认：`day`)

**响应** `200 OK`：

```json
{
  "period": "day",
  "total_input_tokens": 125000,
  "total_output_tokens": 87000,
  "total_cost_usd": 0.42,
  "request_count": 156,
  "active_agents": 5
}
```

### GET /api/usage/summary

获取包含配额信息的高级使用量摘要。

**响应** `200 OK`：

```json
{
  "today": {
    "input_tokens": 125000,
    "output_tokens": 87000,
    "cost_usd": 0.42,
    "requests": 156
  },
  "quota": {
    "hourly_token_limit": 1000000,
    "hourly_tokens_used": 45000,
    "hourly_reset_at": "2025-01-15T11:00:00Z"
  }
}
```

### GET /api/usage/by-model

获取按模型细分的使用量。

**响应** `200 OK`：

```json
{
  "models": [
    {
      "model": "llama-3.3-70b-versatile",
      "provider": "groq",
      "input_tokens": 80000,
      "output_tokens": 55000,
      "cost_usd": 0.09,
      "request_count": 120
    },
    {
      "model": "gemini-2.5-flash",
      "provider": "gemini",
      "input_tokens": 45000,
      "output_tokens": 32000,
      "cost_usd": 0.33,
      "request_count": 36
    }
  ]
}
```

---

## 迁移端点

从 OpenClaw 或其他智能体框架导入数据。迁移引擎处理 YAML 到 TOML 清单的转换、SKILL.md 解析和会话历史导入。

### GET /api/migrate/detect

在系统上自动检测迁移源。扫描常见位置以查找 OpenClaw 安装、配置文件和智能体数据。

**响应** `200 OK`：

```json
{
  "sources": [
    {
      "type": "openclaw",
      "path": "/home/user/.openclaw",
      "version": "2.1.0",
      "agents_found": 12,
      "skills_found": 8
    }
  ]
}
```

### POST /api/migrate/scan

扫描特定路径以查找可导入数据。

**请求体**：

```json
{
  "path": "/home/user/.openclaw"
}
```

**响应** `200 OK`：

```json
{
  "agents": [
    {
      "name": "my-agent",
      "format": "yaml",
      "convertible": true
    }
  ],
  "skills": [
    {
      "name": "custom-skill",
      "format": "SKILL.md",
      "convertible": true
    }
  ],
  "sessions": 45
}
```

### POST /api/migrate

运行迁移。转换清单、导入技能，并可选择导入会话历史。

**请求体**：

```json
{
  "source": "/home/user/.openclaw",
  "import_agents": true,
  "import_skills": true,
  "import_sessions": false
}
```

**响应** `200 OK`：

```json
{
  "status": "completed",
  "agents_imported": 12,
  "skills_imported": 8,
  "sessions_imported": 0,
  "warnings": [
    "技能 'legacy-plugin' 使用了不支持的运行时 'ruby'，已跳过"
  ]
}
```

---

## 会话管理端点

### POST /api/agents/{id}/session/reset

重置智能体的会话，清除所有对话历史。

**响应** `200 OK`：

```json
{
  "status": "reset",
  "agent_id": "a1b2c3d4-...",
  "new_session_id": "s5e6f7g8-..."
}
```

### POST /api/agents/{id}/session/compact

触发基于 LLM 的会话压缩。智能体的对话由 LLM 汇总，只保留最近的消息加上生成的摘要。

**响应** `200 OK`：

```json
{
  "status": "compacted",
  "message": "会话已压缩：80 条消息已汇总，保留 20 条"
}
```

**响应** `200 OK` (无需压缩)：

```json
{
  "status": "ok",
  "message": "会话无需压缩（低于阈值）"
}
```

### POST /api/agents/{id}/stop

取消智能体当前的 LLM 运行。中止任何正在进行的生成。

**响应** `200 OK`：

```json
{
  "status": "stopped",
  "message": "智能体运行已取消"
}
```

### PUT /api/agents/{id}/model

在运行时切换智能体的 LLM 模型。

**请求体**：

```json
{
  "model": "claude-sonnet-4-20250514"
}
```

**响应** `200 OK`：

```json
{
  "status": "updated",
  "model": "claude-sonnet-4-20250514"
}
```

---

## WebSocket 协议

### 连接

```
GET /api/agents/{id}/ws
```

升级为 WebSocket 连接，用于与智能体进行实时双向聊天。如果智能体 ID 无效，则返回 `400`；如果智能体不存在，则返回 `404`。

### 消息格式

所有消息均为 JSON 编码的字符串。

### 客户端到服务器

**发送消息：**

```json
{
  "type": "message",
  "content": "今天天气怎么样？"
}
```

纯文本（非 JSON）也被接受，并视为一条消息。

**聊天命令**（作为以 `/` 为前缀的消息发送）：

| 命令 | 描述 |
|---------|-------------|
| `/new` | 开始新会话（清除历史） |
| `/compact` | 触发 LLM 会话压缩 |
| `/model <名称>` | 切换智能体的模型 |
| `/stop` | 取消当前 LLM 运行 |
| `/usage` | 显示令牌使用量和成本 |
| `/think` | 切换扩展思考模式 |
| `/models` | 列出可用模型 |
| `/providers` | 列出 LLM 提供商和认证状态 |

**Ping：**

```json
{
  "type": "ping"
}
```

### 服务器到客户端

**连接确认**（连接后立即发送）：

```json
{
  "type": "connected",
  "agent_id": "a1b2c3d4-..."
}
```

**思考指示器**（当智能体开始处理时发送）：

```json
{
  "type": "thinking"
}
```

**文本增量**（流式令牌，在 LLM 生成输出时发送）：

```json
{
  "type": "text_delta",
  "content": "今天天气"
}
```

**工具使用开始**（当智能体调用工具时发送）：

```json
{
  "type": "tool_start",
  "tool": "web_fetch"
}
```

**完整响应**（当智能体完成时发送，包含最终的聚合响应）：

```json
{
  "type": "response",
  "content": "今天天气晴朗，最高气温 72 华氏度。",
  "input_tokens": 245,
  "output_tokens": 32,
  "iterations": 2,
  "cost_usd": 0.0012
}
```

**错误：**

```json
{
  "type": "error",
  "content": "未找到智能体"
}
```

**智能体列表更新**（每 5 秒发送一次，包含当前智能体状态）：

```json
{
  "type": "agents_updated",
  "agents": [
    {
      "id": "a1b2c3d4-...",
      "name": "hello-world",
      "state": "Running",
      "model_provider": "groq",
      "model_name": "llama-3.3-70b-versatile"
    }
  ]
}
```

**Pong**（对 ping 的响应）：

```json
{
  "type": "pong"
}
```

### 连接生命周期

1. 客户端连接到 `ws://host:port/api/agents/{id}/ws`。
2. 服务器发送 `{"type": "connected"}`。
3. 客户端发送 `{"type": "message", "content": "..."}`。
4. 服务器发送 `{"type": "thinking"}`，然后是零个或多个 `{"type": "text_delta"}` 事件，最后是 `{"type": "response"}`。
5. 服务器每 5 秒定期发送 `{"type": "agents_updated"}`。
6. 客户端发送 Close 帧或断开连接以结束会话。

---

## SSE 流式传输

### POST /api/agents/{id}/message/stream

发送消息并接收响应作为服务器发送事件流。这实现了逐令牌的实时流式传输。

**请求体** (JSON)：

```json
{
  "message": "解释量子计算"
}
```

**SSE 事件流：**

```
event: chunk
data: {"content":"量子","done":false}

event: chunk
data: {"content":" 计算是","done":false}

event: chunk
data: {"content":"一种类型","done":false}

event: tool_use
data: {"tool":"web_search"}

event: tool_result
data: {"tool":"web_search","input":{"query":"量子计算基础"}}

event: done
data: {"done":true,"usage":{"input_tokens":150,"output_tokens":340}}
```

### SSE 事件类型

| 事件名称 | 描述 |
|------------|-------------|
| `chunk` | 来自 LLM 的文本增量。`"done": false` 表示还有更多令牌。 |
| `tool_use` | 智能体正在调用工具。包含工具名称。 |
| `tool_result` | 工具调用已完成。包含工具名称和输入。 |
| `done` | 最终事件。包含 `"done": true` 和令牌使用统计。 |

---

## 兼容 OpenAI 的 API

OpenFang 提供兼容 OpenAI 的 API，以便与支持 OpenAI API 格式的工具（Cursor、Continue、Open WebUI 等）无缝集成。

### POST /v1/chat/completions

使用 OpenAI 消息格式发送聊天补全请求。

**请求体**：

```json
{
  "model": "openfang:coder",
  "messages": [
    {"role": "system", "content": "你是一个乐于助人的助手。"},
    {"role": "user", "content": "你好！"}
  ],
  "stream": false,
  "temperature": 0.7,
  "max_tokens": 1024
}
```

**模型解析**（`model` 字段映射到 OpenFang 智能体）：

| 格式 | 示例 | 行为 |
|--------|---------|----------|
| `openfang:<名称>` | `openfang:coder` | 按名称查找智能体 |
| UUID | `a1b2c3d4-...` | 按 ID 查找智能体 |
| 纯字符串 | `coder` | 尝试作为智能体名称 |
| 任何其他 | `gpt-4o` | 回退到第一个注册的智能体 |

**图像支持** --- 消息可以包含图像内容部分：

```json
{
  "model": "openfang:analyst",
  "messages": [
    {
      "role": "user",
      "content": [
        {"type": "text", "text": "描述这张图片"},
        {"type": "image_url", "image_url": {"url": "data:image/png;base64,iVBOR..."}}
      ]
    }
  ]
}
```

**响应（非流式）** `200 OK`：

```json
{
  "id": "chatcmpl-a1b2c3d4-...",
  "object": "chat.completion",
  "created": 1708617600,
  "model": "coder",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "你好！今天我能帮你什么？"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 25,
    "completion_tokens": 12,
    "total_tokens": 37
  }
}
```

**流式传输** --- 设置 `"stream": true` 以获取 SSE：

```
data: {"id":"chatcmpl-...","object":"chat.completion.chunk","choices":[{"index":0,"delta":{"role":"assistant","content":"你好"},"finish_reason":null}]}

data: {"id":"chatcmpl-...","object":"chat.completion.chunk","choices":[{"index":0,"delta":{"content":"！"},"finish_reason":null}]}

data: {"id":"chatcmpl-...","object":"chat.completion.chunk","choices":[{"index":0,"delta":{},"finish_reason":"stop"}],"usage":{"prompt_tokens":25,"completion_tokens":12,"total_tokens":37}}

data: [DONE]
```

### GET /v1/models

以 OpenAI 格式列出可用模型（智能体）。

**响应** `200 OK`：

```json
{
  "object": "list",
  "data": [
    {
      "id": "openfang:coder",
      "object": "model",
      "created": 1708617600,
      "owned_by": "openfang"
    },
    {
      "id": "openfang:researcher",
      "object": "model",
      "created": 1708617600,
      "owned_by": "openfang"
    }
  ]
}
```

---

## 错误响应

所有错误响应都使用一致的 JSON 格式：

```json
{
  "error": "出错的描述"
}
```

### HTTP 状态码

| 代码 | 含义 |
|------|---------|
| `200` | 成功 |
| `201` | 已创建（生成智能体、创建工作流、创建触发器、安装技能） |
| `400` | 错误请求（无效 UUID、缺少必填字段、格式错误的 TOML/JSON） |
| `401` | 未授权（缺少或无效的 `Authorization: Bearer` 头） |
| `404` | 未找到（智能体、工作流、触发器、模板、模型、技能或 KV 键不存在） |
| `429` | 请求过多（超出 GCRA 速率限制） |
| `500` | 内部服务器错误（智能体循环失败、数据库错误、驱动错误） |

### 请求 ID

每个响应都包含一个 `x-request-id` 头，带有用于跟踪的 UUID：

```
x-request-id: 550e8400-e29b-41d4-a716-446655440000
```

在报告问题或在日志中关联请求时使用此值。

### 安全头

每个响应都包含安全头：

| 头 | 值 |
|--------|-------|
| `Content-Security-Policy` | `default-src 'self'`（带有适当指令） |
| `X-Frame-Options` | `DENY` |
| `X-Content-Type-Options` | `nosniff` |
| `Strict-Transport-Security` | `max-age=63072000; includeSubDomains` |
| `X-Request-Id` | 每个请求唯一的 UUID |

### 速率限制

GCRA（通用信元速率算法）限流器提供成本感知的令牌桶速率限制，具有基于 IP 的跟踪和自动清理过期条目的功能。不同的端点消耗不同的令牌成本（例如，`/api/agents/{id}/message` 比 `/api/health` 成本更高）。超过限制时，服务器返回 `429 Too Many Requests`：

```
HTTP/1.1 429 Too Many Requests
Retry-After: 60

{"error": "超出速率限制"}
```

`Retry-After` 头指示窗口持续时间（秒）。

---

## 端点摘要

**总共 76 个端点**，分布在 15 个组中。

| 方法 | 路径 | 描述 |
|--------|------|-------------|
| **系统** | | |
| GET | `/` | WebChat 界面 |
| GET | `/api/health` | 健康检查（无需认证，已编辑） |
| GET | `/api/health/detail` | 完整健康检查（需要认证） |
| GET | `/api/status` | 内核状态 |
| GET | `/api/version` | 版本信息 |
| POST | `/api/shutdown` | 优雅关闭 |
| GET | `/api/profiles` | 列出智能体配置文件 |
| GET | `/api/tools` | 列出可用工具 |
| GET | `/api/config` | 配置（密钥已编辑） |
| GET | `/api/peers` | 列出 OFP 对等节点 |
| **智能体** | | |
| GET | `/api/agents` | 列出智能体 |
| POST | `/api/agents` | 生成智能体 |
| GET | `/api/agents/{id}` | 获取智能体详情 |
| PUT | `/api/agents/{id}/update` | 更新智能体配置 |
| PUT | `/api/agents/{id}/mode` | 设置智能体模式（稳定/正常） |
| DELETE | `/api/agents/{id}` | 终止智能体 |
| POST | `/api/agents/{id}/message` | 发送消息（阻塞式） |
| POST | `/api/agents/{id}/message/stream` | 发送消息（SSE 流） |
| GET | `/api/agents/{id}/session` | 获取对话历史 |
| GET | `/api/agents/{id}/ws` | WebSocket 聊天 |
| POST | `/api/agents/{id}/session/reset` | 重置会话 |
| POST | `/api/agents/{id}/session/compact` | 基于 LLM 的压缩 |
| POST | `/api/agents/{id}/stop` | 取消当前运行 |
| PUT | `/api/agents/{id}/model` | 切换模型 |
| **工作流** | | |
| GET | `/api/workflows` | 列出工作流 |
| POST | `/api/workflows` | 创建工作流 |
| POST | `/api/workflows/{id}/run` | 运行工作流 |
| GET | `/api/workflows/{id}/runs` | 列出工作流运行 |
| **触发器** | | |
| GET | `/api/triggers` | 列出触发器 |
| POST | `/api/triggers` | 创建触发器 |
| PUT | `/api/triggers/{id}` | 更新触发器 |
| DELETE | `/api/triggers/{id}` | 删除触发器 |
| **记忆** | | |
| GET | `/api/memory/agents/{id}/kv` | 列出 KV 对 |
| GET | `/api/memory/agents/{id}/kv/{key}` | 获取 KV 值 |
| PUT | `/api/memory/agents/{id}/kv/{key}` | 设置 KV 值 |
| DELETE | `/api/memory/agents/{id}/kv/{key}` | 删除 KV 值 |
| **渠道** | | |
| GET | `/api/channels` | 列出渠道（40 个适配器） |
| **模板** | | |
| GET | `/api/templates` | 列出模板 |
| GET | `/api/templates/{name}` | 获取模板 |
| **会话** | | |
| GET | `/api/sessions` | 列出会话 |
| DELETE | `/api/sessions/{id}` | 删除会话 |
| **模型目录** | | |
| GET | `/api/models` | 完整模型目录（51+ 模型） |
| GET | `/api/models/{id}` | 模型详情 |
| GET | `/api/models/aliases` | 列出 23 个模型别名 |
| GET | `/api/providers` | 提供商列表及认证状态 |
| **提供商配置** | | |
| POST | `/api/providers/{name}/key` | 设置提供商 API 密钥 |
| DELETE | `/api/providers/{name}/key` | 移除提供商 API 密钥 |
| POST | `/api/providers/{name}/test` | 测试提供商连接性 |
| **技能与市场** | | |
| GET | `/api/skills` | 列出已安装技能（60 个捆绑） |
| POST | `/api/skills/install` | 安装技能 |
| POST | `/api/skills/uninstall` | 卸载技能 |
| POST | `/api/skills/create` | 创建新技能 |
| GET | `/api/marketplace/search` | 搜索 FangHub |
| **ClawHub** | | |
| GET | `/api/clawhub/search` | 搜索 ClawHub |
| GET | `/api/clawhub/browse` | 浏览 ClawHub |
| GET | `/api/clawhub/skill/{slug}` | 技能详情 |
| POST | `/api/clawhub/install` | 从 ClawHub 安装 |
| **MCP 与 A2A** | | |
| GET | `/api/mcp/servers` | MCP 服务器连接 |
| POST | `/mcp` | MCP HTTP 传输（JSON-RPC 2.0） |
| GET | `/.well-known/agent.json` | A2A 智能体卡 |
| GET | `/a2a/agents` | A2A 智能体列表 |
| POST | `/a2a/tasks/send` | 发送 A2A 任务 |
| GET | `/a2a/tasks/{id}` | 获取 A2A 任务状态 |
| POST | `/a2a/tasks/{id}/cancel` | 取消 A2A 任务 |
| **审计与安全** | | |
| GET | `/api/audit/recent` | 最近的审计日志 |
| GET | `/api/audit/verify` | 验证 Merkle 链完整性 |
| GET | `/api/security` | 安全状态（16 种系统） |
| **使用量与分析** | | |
| GET | `/api/usage` | 使用量统计 |
| GET | `/api/usage/summary` | 包含配额的使用量摘要 |
| GET | `/api/usage/by-model` | 按模型细分使用量 |
| **迁移** | | |
| GET | `/api/migrate/detect` | 检测迁移源 |
| POST | `/api/migrate/scan` | 扫描可导入数据 |
| POST | `/api/migrate` | 运行迁移 |
| **兼容 OpenAI** | | |
| POST | `/v1/chat/completions` | 兼容 OpenAI 的聊天 |
| GET | `/v1/models` | 兼容 OpenAI 的模型列表 |