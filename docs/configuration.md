# OpenFang 配置参考

`config.toml` 完整参考，涵盖 OpenFang 代理操作系统中所有可配置字段。

---

## 目录

- [概述](#概述)
- [最小配置](#最小配置)
- [完整示例](#完整示例)
- [配置项参考](#配置项参考)
  - [顶级字段](#顶级字段)
  - [\[default\_model\]](#default_model)
  - [\[memory\]](#memory)
  - [\[network\]](#network)
  - [\[web\]](#web)
  - [\[channels\]](#channels)
  - [\[\[mcp\_servers\]\]](#mcp_servers)
  - [\[a2a\]](#a2a)
  - [\[\[fallback\_providers\]\]](#fallback_providers)
  - [\[\[users\]\]](#users)
  - [渠道覆盖配置](#渠道覆盖配置)
- [环境变量](#环境变量)
- [验证规则](#验证规则)

---

## 概述

OpenFang 从单个 TOML 文件读取配置：

```
~/.openfang/config.toml
```

在 Windows 系统上，`~` 解析为 `C:\Users\<用户名>`。如果无法确定用户主目录，则使用系统临时目录作为备选。

**关键行为说明：**

- 配置中的每个结构体都使用了 `#[serde(default)]` 属性，这意味着**所有字段都是可选的**。省略的字段将使用文档中说明的默认值。
- 渠道配置部分（`[channels.telegram]`、`[channels.discord]` 等）是 `Option<T>` 类型——当省略该部分时，对应的渠道适配器将被**禁用**。包含该部分配置头（即使是空的）则会启用该适配器并使用默认值。
- 敏感信息**从不直接存储在 config.toml 中**。像 `api_key_env` 和 `bot_token_env` 这样的字段存储的是包含实际密钥的**环境变量名称**。这可以防止在版本控制系统中意外泄露。
- 敏感字段（如 `api_key`、`shared_secret`）会在调试输出和日志中自动被遮蔽。

---

## 最小配置

最简单的可用配置只需要将 LLM 提供商的 API 密钥设置为环境变量。即使完全没有配置文件，OpenFang 也会使用 Anthropic 作为默认提供商启动：

```toml
# ~/.openfang/config.toml
# 最小配置：如果想使用非默认模型，只需覆盖模型即可。
# 在环境中设置 ANTHROPIC_API_KEY。

[default_model]
provider = "anthropic"
model = "claude-sonnet-4-20250514"
api_key_env = "ANTHROPIC_API_KEY"
```

或者使用本地 Ollama 实例（无需 API 密钥）：

```toml
[default_model]
provider = "ollama"
model = "llama3.2:latest"
base_url = "http://localhost:11434"
api_key_env = ""
```

---

## 完整示例

```toml
# ============================================================
# OpenFang 代理操作系统 -- 完整配置参考
# ============================================================

# --- 顶级字段 ---
home_dir = "~/.openfang"             # OpenFang 主目录
data_dir = "~/.openfang/data"        # SQLite 数据库和数据文件存放目录
log_level = "info"                   # trace | debug | info | warn | error
api_listen = "127.0.0.1:50051"      # HTTP/WebSocket API 服务绑定地址
network_enabled = false              # 是否启用 OFP 点对点网络
api_key = ""                         # API 访问令牌（Bearer token）（空值表示无需认证）
mode = "default"                     # stable | default | dev
language = "en"                       # CLI 及系统消息的语言区域设置
usage_footer = "full"                # off | tokens | cost | full

# --- 默认 LLM 提供商 ---
[default_model]
provider = "anthropic"
model = "claude-sonnet-4-20250514"
api_key_env = "ANTHROPIC_API_KEY"
# base_url = "https://api.anthropic.com"  # 可选覆盖

# --- 备用提供商列表 ---
[[fallback_providers]]
provider = "ollama"
model = "llama3.2:latest"
api_key_env = ""
# base_url = "http://localhost:11434"  # 如果省略，则使用目录中的默认地址

[[fallback_providers]]
provider = "groq"
model = "llama-3.3-70b-versatile"
api_key_env = "GROQ_API_KEY"

# --- 记忆系统配置 ---
[memory]
# sqlite_path = "~/.openfang/data/openfang.db"  # 如果省略，则自动解析
embedding_model = "all-MiniLM-L6-v2"
consolidation_threshold = 10000
decay_rate = 0.1

# --- 网络配置（OFP 有线协议）---
[network]
listen_addresses = ["/ip4/0.0.0.0/tcp/0"]
bootstrap_peers = []
mdns_enabled = true
max_peers = 50
shared_secret = ""                   # 当 network_enabled = true 时必须设置

# --- 网络工具配置 ---
[web]
search_provider = "auto"             # auto | brave | tavily | perplexity | duckduckgo
cache_ttl_minutes = 15

[web.brave]
api_key_env = "BRAVE_API_KEY"
max_results = 5
country = ""
search_lang = ""
freshness = ""

[web.tavily]
api_key_env = "TAVILY_API_KEY"
search_depth = "basic"               # basic | advanced
max_results = 5
include_answer = true

[web.perplexity]
api_key_env = "PERPLEXITY_API_KEY"
model = "sonar"

[web.fetch]
max_chars = 50000
max_response_bytes = 10485760        # 10 MB
timeout_secs = 30
readability = true

# --- MCP 服务器配置 ---
[[mcp_servers]]
name = "filesystem"
timeout_secs = 30
env = []
[mcp_servers.transport]
type = "stdio"
command = "npx"
args = ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"]

[[mcp_servers]]
name = "remote-tools"
timeout_secs = 60
env = ["REMOTE_API_KEY"]
[mcp_servers.transport]
type = "sse"
url = "https://mcp.example.com/events"

# --- A2A 协议配置 ---
[a2a]
enabled = false
listen_path = "/a2a"

[[a2a.external_agents]]
name = "research-agent"
url = "https://agent.example.com/.well-known/agent.json"

# --- RBAC 用户配置 ---
[[users]]
name = "Alice"
role = "owner"                       # owner | admin | user | viewer
api_key_hash = ""
[users.channel_bindings]
telegram = "123456"
discord = "987654321"

[[users]]
name = "Bob"
role = "user"
[users.channel_bindings]
slack = "U0123ABCDEF"

# --- 渠道适配器配置 ---
# （下方"渠道配置"部分涵盖了全部 40 种适配器）

[channels.telegram]
bot_token_env = "TELEGRAM_BOT_TOKEN"
allowed_users = []
# default_agent = "assistant"
poll_interval_secs = 1

[channels.discord]
bot_token_env = "DISCORD_BOT_TOKEN"
allowed_guilds = []
intents = 33280

[channels.slack]
app_token_env = "SLACK_APP_TOKEN"
bot_token_env = "SLACK_BOT_TOKEN"
allowed_channels = []
```

---

## 配置项参考

### 顶级字段

这些字段位于 `config.toml` 的根层级（不在任何 `[section]` 内）。

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `home_dir` | 路径 | `~/.openfang` | OpenFang 主目录，用于存放配置、代理和技能。 |
| `data_dir` | 路径 | `~/.openfang/data` | SQLite 数据库和持久化数据的存储目录。 |
| `log_level` | 字符串 | `"info"` | 日志详细级别。可选值：`trace`、`debug`、`info`、`warn`、`error`。 |
| `api_listen` | 字符串 | `"127.0.0.1:50051"` | HTTP/WebSocket/SSE API 服务器的绑定地址。 |
| `network_enabled` | 布尔值 | `false` | 是否启用 OFP 点对点网络层。 |
| `api_key` | 字符串 | `""` (空) | API 认证密钥。设置后，除 `/api/health` 外的所有端点都需要携带 `Authorization: Bearer <密钥>` 头。空值表示无认证（仅限本地开发）。 |
| `mode` | 字符串 | `"default"` | 内核运行模式，详见下表。 |
| `language` | 字符串 | `"en"` | CLI 输出和系统消息的语言/区域代码。 |
| `usage_footer` | 字符串 | `"full"` | 控制附加到响应中的用量信息，详见下表。 |

**`mode` 可选值：**

| 值 | 行为 |
|-------|----------|
| `stable` | 保守模式：不自动更新、模型版本固定、技能注册表冻结。使用 `FallbackDriver`。 |
| `default` | 平衡模式：标准操作。 |
| `dev` | 开发者模式：启用实验性功能。 |

**`usage_footer` 可选值：**

| 值 | 行为 |
|-------|----------|
| `off` | 不显示用量信息。 |
| `tokens` | 仅显示令牌数量。 |
| `cost` | 仅显示预估成本。 |
| `full` | 同时显示令牌数量和预估成本（默认）。 |

---

### `[default_model]`

配置当代理未指定自有模型时使用的主要 LLM 提供商。

```toml
[default_model]
provider = "anthropic"
model = "claude-sonnet-4-20250514"
api_key_env = "ANTHROPIC_API_KEY"
# base_url = "https://api.anthropic.com"
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `provider` | 字符串 | `"anthropic"` | 提供商名称。支持：`anthropic`、`gemini`、`openai`、`groq`、`openrouter`、`deepseek`、`together`、`mistral`、`fireworks`、`ollama`、`vllm`、`lmstudio`、`perplexity`、`cohere`、`ai21`、`cerebras`、`sambanova`、`huggingface`、`xai`、`replicate`。 |
| `model` | 字符串 | `"claude-sonnet-4-20250514"` | 模型标识符。像 `sonnet`、`haiku`、`gpt-4o`、`gemini-flash` 这样的别名会被模型目录解析为具体模型。 |
| `api_key_env` | 字符串 | `"ANTHROPIC_API_KEY"` | 存储 API 密钥的环境变量名称。实际密钥在运行时从此环境变量读取，从不存储在配置文件中。 |
| `base_url` | 字符串或 null | `null` | 覆盖 API 的基础 URL。用于代理或自托管端点。当为 `null` 时，使用模型目录中该提供商的默认 URL。 |

---

### `[memory]`

配置基于 SQLite 的记忆底层，包括向量嵌入和记忆衰减。

```toml
[memory]
# sqlite_path = "/自定义路径/openfang.db"
embedding_model = "all-MiniLM-L6-v2"
consolidation_threshold = 10000
decay_rate = 0.1
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `sqlite_path` | 路径或 null | `null` | SQLite 数据库文件的显式路径。当为 `null` 时，默认为 `{data_dir}/openfang.db`。 |
| `embedding_model` | 字符串 | `"all-MiniLM-L6-v2"` | 用于生成语义记忆搜索所需向量嵌入的模型名称。 |
| `consolidation_threshold` | 无符号64位整数 | `10000` | 存储的记忆数量达到此阈值时，触发自动整理，合并和清理旧条目。 |
| `decay_rate` | 32位浮点数 | `0.1` | 记忆置信度的衰减率。`0.0` = 无衰减（记忆永不消逝），`1.0` = 激进衰减。取值在 0.0 到 1.0 之间。 |

---

### `[network]`

配置使用 HMAC-SHA256 双向认证的 OFP（OpenFang 协议）点对点网络层。

```toml
[network]
listen_addresses = ["/ip4/0.0.0.0/tcp/0"]
bootstrap_peers = []
mdns_enabled = true
max_peers = 50
shared_secret = "my-cluster-secret"
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `listen_addresses` | 字符串列表 | `["/ip4/0.0.0.0/tcp/0"]` | libp2p 的多地址监听列表。端口 `0` 表示自动分配。 |
| `bootstrap_peers` | 字符串列表 | `[]` | 用于 DHT 发现的引导节点的多地址列表。 |
| `mdns_enabled` | 布尔值 | `true` | 是否启用 mDNS 进行本地网络中的自动对等发现。 |
| `max_peers` | 无符号32位整数 | `50` | 最大同时连接的对等节点数。 |
| `shared_secret` | 字符串 | `""` (空) | 用于 OFP HMAC-SHA256 双向认证的预共享密钥。当 `network_enabled = true` 时**必须设置**。通信双方必须使用相同的密钥。该值在日志中会被遮蔽。 |

---

### `[web]`

配置代理工具使用的网络搜索和网页获取功能。

```toml
[web]
search_provider = "auto"
cache_ttl_minutes = 15
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `search_provider` | 字符串 | `"auto"` | 使用的搜索引擎，可选值见下表。 |
| `cache_ttl_minutes` | 无符号64位整数 | `15` | 搜索结果/抓取结果的缓存时长（分钟）。`0` = 禁用缓存。 |

**`search_provider` 可选值：**

| 值 | 描述 |
|-------|-------------|
| `auto` | 级联回退：根据可用 API 密钥，依次尝试 Tavily、Brave、Perplexity，最后是 DuckDuckGo。 |
| `brave` | Brave 搜索引擎 API。需要 `BRAVE_API_KEY`。 |
| `tavily` | Tavily AI 原生搜索。需要 `TAVILY_API_KEY`。 |
| `perplexity` | Perplexity AI 搜索。需要 `PERPLEXITY_API_KEY`。 |
| `duckduckgo` | DuckDuckGo HTML 抓取搜索。无需 API 密钥。 |

#### `[web.brave]`

```toml
[web.brave]
api_key_env = "BRAVE_API_KEY"
max_results = 5
country = ""
search_lang = ""
freshness = ""
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `api_key_env` | 字符串 | `"BRAVE_API_KEY"` | 存储 Brave Search API 密钥的环境变量名称。 |
| `max_results` | usize | `5` | 返回的最大搜索结果数量。 |
| `country` | 字符串 | `""` | 用于本地化结果的国家代码（如 `"US"`、`"GB"`）。空值表示不筛选。 |
| `search_lang` | 字符串 | `""` | 语言代码（如 `"en"`、`"fr"`）。空值表示不筛选。 |
| `freshness` | 字符串 | `""` | 时效性筛选。`"pd"` = 过去一天，`"pw"` = 过去一周，`"pm"` = 过去一月。空值表示不筛选。 |

#### `[web.tavily]`

```toml
[web.tavily]
api_key_env = "TAVILY_API_KEY"
search_depth = "basic"
max_results = 5
include_answer = true
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `api_key_env` | 字符串 | `"TAVILY_API_KEY"` | 存储 Tavily API 密钥的环境变量名称。 |
| `search_depth` | 字符串 | `"basic"` | 搜索深度：`"basic"` 快速获取结果，`"advanced"` 进行更深入分析。 |
| `max_results` | usize | `5` | 返回的最大搜索结果数量。 |
| `include_answer` | 布尔值 | `true` | 是否在结果中包含 Tavily 生成的 AI 回答摘要。 |

#### `[web.perplexity]`

```toml
[web.perplexity]
api_key_env = "PERPLEXITY_API_KEY"
model = "sonar"
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `api_key_env` | 字符串 | `"PERPLEXITY_API_KEY"` | 存储 Perplexity API 密钥的环境变量名称。 |
| `model` | 字符串 | `"sonar"` | 用于搜索查询的 Perplexity 模型。 |

#### `[web.fetch]`

```toml
[web.fetch]
max_chars = 50000
max_response_bytes = 10485760
timeout_secs = 30
readability = true
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `max_chars` | usize | `50000` | 抓取内容中返回的最大字符数。超出此限制的内容将被截断。 |
| `max_response_bytes` | usize | `10485760` (10 MB) | HTTP 响应体的最大字节数。 |
| `timeout_secs` | 无符号64位整数 | `30` | HTTP 请求超时时间（秒）。 |
| `readability` | 布尔值 | `true` | 是否启用 HTML 到 Markdown 的可读性提取。启用后，抓取的 HTML 会被转换为清晰的 Markdown 格式。 |

---

### `[channels]`

所有 40 种渠道适配器都在 `[channels.<名称>]` 下配置。每个渠道都是 `Option<T>` 类型——省略该部分将完全禁用该适配器。包含该部分配置头（即使是空的）则会启用它并使用默认值。

每个渠道配置都包含一个可选的 `default_agent` 字段（用于指定将消息路由到的代理名称）和一个 `overrides` 子表（详见[渠道覆盖配置](#渠道覆盖配置)）。

#### `[channels.telegram]`

```toml
[channels.telegram]
bot_token_env = "TELEGRAM_BOT_TOKEN"
allowed_users = []
# default_agent = "assistant"
poll_interval_secs = 1
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `bot_token_env` | 字符串 | `"TELEGRAM_BOT_TOKEN"` | 存储 Telegram Bot API 令牌的环境变量名称。 |
| `allowed_users` | 64位整数列表 | `[]` | 允许与之交互的 Telegram 用户 ID。空列表表示允许所有用户。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |
| `poll_interval_secs` | 无符号64位整数 | `1` | 长轮询间隔（秒）。 |

#### `[channels.discord]`

```toml
[channels.discord]
bot_token_env = "DISCORD_BOT_TOKEN"
allowed_guilds = []
# default_agent = "assistant"
intents = 33280
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `bot_token_env` | 字符串 | `"DISCORD_BOT_TOKEN"` | 存储 Discord 机器人令牌的环境变量名称。 |
| `allowed_guilds` | 无符号64位整数列表 | `[]` | 允许的服务器（Guild）ID。空列表表示允许所有服务器。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |
| `intents` | 无符号64位整数 | `33280` | 网关意图位掩码。默认值 = `GUILD_MESSAGES \| MESSAGE_CONTENT`。 |

#### `[channels.slack]`

```toml
[channels.slack]
app_token_env = "SLACK_APP_TOKEN"
bot_token_env = "SLACK_BOT_TOKEN"
allowed_channels = []
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `app_token_env` | 字符串 | `"SLACK_APP_TOKEN"` | 存储 Slack Socket 模式应用级令牌（`xapp-`）的环境变量名称。 |
| `bot_token_env` | 字符串 | `"SLACK_BOT_TOKEN"` | 存储 Slack REST API 机器人令牌（`xoxb-`）的环境变量名称。 |
| `allowed_channels` | 字符串列表 | `[]` | 允许的频道 ID。空列表表示允许所有频道。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.whatsapp]`

```toml
[channels.whatsapp]
access_token_env = "WHATSAPP_ACCESS_TOKEN"
verify_token_env = "WHATSAPP_VERIFY_TOKEN"
phone_number_id = ""
webhook_port = 8443
allowed_users = []
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `access_token_env` | 字符串 | `"WHATSAPP_ACCESS_TOKEN"` | 存储 WhatsApp Cloud API 访问令牌的环境变量名称。 |
| `verify_token_env` | 字符串 | `"WHATSAPP_VERIFY_TOKEN"` | 存储 webhook 验证令牌的环境变量名称。 |
| `phone_number_id` | 字符串 | `""` | WhatsApp Business 电话号码 ID。 |
| `webhook_port` | 无符号16位整数 | `8443` | 监听传入 webhook 回调的端口。 |
| `allowed_users` | 字符串列表 | `[]` | 允许的手机号码。空列表表示允许所有。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.signal]`

```toml
[channels.signal]
api_url = "http://localhost:8080"
phone_number = ""
allowed_users = []
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `api_url` | 字符串 | `"http://localhost:8080"` | signal-cli REST API 的 URL。 |
| `phone_number` | 字符串 | `""` | 机器人注册的电话号码。 |
| `allowed_users` | 字符串列表 | `[]` | 允许的电话号码。空列表表示允许所有。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.matrix]`

```toml
[channels.matrix]
homeserver_url = "https://matrix.org"
user_id = "@openfang:matrix.org"
access_token_env = "MATRIX_ACCESS_TOKEN"
allowed_rooms = []
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `homeserver_url` | 字符串 | `"https://matrix.org"` | Matrix 家庭服务器 URL。 |
| `user_id` | 字符串 | `""` | 机器人用户 ID（例如 `"@openfang:matrix.org"`）。 |
| `access_token_env` | 字符串 | `"MATRIX_ACCESS_TOKEN"` | 存储 Matrix 访问令牌的环境变量名称。 |
| `allowed_rooms` | 字符串列表 | `[]` | 监听的房间 ID。空列表表示监听所有已加入的房间。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.email]`

```toml
[channels.email]
imap_host = "imap.gmail.com"
imap_port = 993
smtp_host = "smtp.gmail.com"
smtp_port = 587
username = "bot@example.com"
password_env = "EMAIL_PASSWORD"
poll_interval_secs = 30
folders = ["INBOX"]
allowed_senders = []
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `imap_host` | 字符串 | `""` | IMAP 服务器主机名。 |
| `imap_port` | 无符号16位整数 | `993` | IMAP 服务器端口（TLS 使用 993）。 |
| `smtp_host` | 字符串 | `""` | SMTP 服务器主机名。 |
| `smtp_port` | 无符号16位整数 | `587` | SMTP 服务器端口（STARTTLS 使用 587）。 |
| `username` | 字符串 | `""` | 用于 IMAP 和 SMTP 的邮箱地址。 |
| `password_env` | 字符串 | `"EMAIL_PASSWORD"` | 存储邮箱密码或应用专用密码的环境变量名称。 |
| `poll_interval_secs` | 无符号64位整数 | `30` | IMAP 轮询间隔（秒）。 |
| `folders` | 字符串列表 | `["INBOX"]` | 需要监控的 IMAP 文件夹。 |
| `allowed_senders` | 字符串列表 | `[]` | 只处理来自这些发件人的邮件。空列表表示处理所有。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.teams]`

```toml
[channels.teams]
app_id = ""
app_password_env = "TEAMS_APP_PASSWORD"
webhook_port = 3978
allowed_tenants = []
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `app_id` | 字符串 | `""` | Azure Bot 应用 ID。 |
| `app_password_env` | 字符串 | `"TEAMS_APP_PASSWORD"` | 存储 Azure Bot Framework 应用密码的环境变量名称。 |
| `webhook_port` | 无符号16位整数 | `3978` | Bot Framework 传入 webhook 的端口。 |
| `allowed_tenants` | 字符串列表 | `[]` | 允许的 Azure AD 租户 ID。空列表表示允许所有。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.mattermost]`

```toml
[channels.mattermost]
server_url = "https://mattermost.example.com"
token_env = "MATTERMOST_TOKEN"
allowed_channels = []
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `server_url` | 字符串 | `""` | Mattermost 服务器 URL。 |
| `token_env` | 字符串 | `"MATTERMOST_TOKEN"` | 存储 Mattermost 机器人令牌的环境变量名称。 |
| `allowed_channels` | 字符串列表 | `[]` | 监听的频道 ID。空列表表示监听所有。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.irc]`

```toml
[channels.irc]
server = "irc.libera.chat"
port = 6667
nick = "openfang"
# password_env = "IRC_PASSWORD"
channels = ["#openfang"]
use_tls = false
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `server` | 字符串 | `"irc.libera.chat"` | IRC 服务器主机名。 |
| `port` | 无符号16位整数 | `6667` | IRC 服务器端口。 |
| `nick` | 字符串 | `"openfang"` | 机器人昵称。 |
| `password_env` | 字符串或 null | `null` | 存储服务器密码的环境变量名称（可选）。 |
| `channels` | 字符串列表 | `[]` | 要加入的 IRC 频道（例如 `["#openfang", "#general"]`）。 |
| `use_tls` | 布尔值 | `false` | 是否对连接使用 TLS。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.google_chat]`

```toml
[channels.google_chat]
service_account_env = "GOOGLE_CHAT_SERVICE_ACCOUNT"
space_ids = []
webhook_port = 8444
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `service_account_env` | 字符串 | `"GOOGLE_CHAT_SERVICE_ACCOUNT"` | 存储服务账号 JSON 密钥的环境变量名称。 |
| `space_ids` | 字符串列表 | `[]` | 监听的 Google Chat 空间 ID。 |
| `webhook_port` | 无符号16位整数 | `8444` | 传入 webhook 的端口。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.twitch]`

```toml
[channels.twitch]
oauth_token_env = "TWITCH_OAUTH_TOKEN"
channels = ["mychannel"]
nick = "openfang"
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `oauth_token_env` | 字符串 | `"TWITCH_OAUTH_TOKEN"` | 存储 Twitch OAuth 令牌的环境变量名称。 |
| `channels` | 字符串列表 | `[]` | 要加入的 Twitch 频道（不加 `#` 前缀）。 |
| `nick` | 字符串 | `"openfang"` | 机器人在 Twitch 聊天中的昵称。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.rocketchat]`

```toml
[channels.rocketchat]
server_url = "https://rocketchat.example.com"
token_env = "ROCKETCHAT_TOKEN"
user_id = ""
allowed_channels = []
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `server_url` | 字符串 | `""` | Rocket.Chat 服务器 URL。 |
| `token_env` | 字符串 | `"ROCKETCHAT_TOKEN"` | 存储 Rocket.Chat 认证令牌的环境变量名称。 |
| `user_id` | 字符串 | `""` | 机器人用户 ID。 |
| `allowed_channels` | 字符串列表 | `[]` | 监听的频道 ID。空列表表示监听所有。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.zulip]`

```toml
[channels.zulip]
server_url = "https://zulip.example.com"
bot_email = "bot@zulip.example.com"
api_key_env = "ZULIP_API_KEY"
streams = []
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `server_url` | 字符串 | `""` | Zulip 服务器 URL。 |
| `bot_email` | 字符串 | `""` | 在 Zulip 中注册的机器人邮箱地址。 |
| `api_key_env` | 字符串 | `"ZULIP_API_KEY"` | 存储 Zulip API 密钥的环境变量名称。 |
| `streams` | 字符串列表 | `[]` | 监听的流名称。空列表表示监听所有。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.xmpp]`

```toml
[channels.xmpp]
jid = "bot@jabber.org"
password_env = "XMPP_PASSWORD"
server = ""
port = 5222
rooms = []
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `jid` | 字符串 | `""` | XMPP JID（例如 `"bot@jabber.org"`）。 |
| `password_env` | 字符串 | `"XMPP_PASSWORD"` | 存储 XMPP 密码的环境变量名称。 |
| `server` | 字符串 | `""` | XMPP 服务器主机名。如果为空，则默认为 JID 的域名部分。 |
| `port` | 无符号16位整数 | `5222` | XMPP 服务器端口。 |
| `rooms` | 字符串列表 | `[]` | 要加入的 MUC（多用户聊天）房间。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.line]`

```toml
[channels.line]
channel_secret_env = "LINE_CHANNEL_SECRET"
access_token_env = "LINE_CHANNEL_ACCESS_TOKEN"
webhook_port = 8450
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `channel_secret_env` | 字符串 | `"LINE_CHANNEL_SECRET"` | 存储 LINE 渠道密文的环境变量名称。 |
| `access_token_env` | 字符串 | `"LINE_CHANNEL_ACCESS_TOKEN"` | 存储 LINE 渠道访问令牌的环境变量名称。 |
| `webhook_port` | 无符号16位整数 | `8450` | 传入 webhook 的端口。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.viber]`

```toml
[channels.viber]
auth_token_env = "VIBER_AUTH_TOKEN"
webhook_url = ""
webhook_port = 8451
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `auth_token_env` | 字符串 | `"VIBER_AUTH_TOKEN"` | 存储 Viber Bot 认证令牌的环境变量名称。 |
| `webhook_url` | 字符串 | `""` | Viber webhook 端点的公网 URL。 |
| `webhook_port` | 无符号16位整数 | `8451` | 传入 webhook 的端口。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.messenger]`

```toml
[channels.messenger]
page_token_env = "MESSENGER_PAGE_TOKEN"
verify_token_env = "MESSENGER_VERIFY_TOKEN"
webhook_port = 8452
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `page_token_env` | 字符串 | `"MESSENGER_PAGE_TOKEN"` | 存储 Facebook 主页访问令牌的环境变量名称。 |
| `verify_token_env` | 字符串 | `"MESSENGER_VERIFY_TOKEN"` | 存储 webhook 验证令牌的环境变量名称。 |
| `webhook_port` | 无符号16位整数 | `8452` | 传入 webhook 的端口。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.reddit]`

```toml
[channels.reddit]
client_id = ""
client_secret_env = "REDDIT_CLIENT_SECRET"
username = ""
password_env = "REDDIT_PASSWORD"
subreddits = []
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `client_id` | 字符串 | `""` | Reddit 应用客户端 ID。 |
| `client_secret_env` | 字符串 | `"REDDIT_CLIENT_SECRET"` | 存储 Reddit 客户端密文的环境变量名称。 |
| `username` | 字符串 | `""` | Reddit 机器人用户名。 |
| `password_env` | 字符串 | `"REDDIT_PASSWORD"` | 存储 Reddit 机器人密码的环境变量名称。 |
| `subreddits` | 字符串列表 | `[]` | 需要监控的子版块名称。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.mastodon]`

```toml
[channels.mastodon]
instance_url = "https://mastodon.social"
access_token_env = "MASTODON_ACCESS_TOKEN"
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `instance_url` | 字符串 | `""` | Mastodon 实例 URL（例如 `"https://mastodon.social"`）。 |
| `access_token_env` | 字符串 | `"MASTODON_ACCESS_TOKEN"` | 存储 Mastodon 访问令牌的环境变量名称。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.bluesky]`

```toml
[channels.bluesky]
identifier = "mybot.bsky.social"
app_password_env = "BLUESKY_APP_PASSWORD"
service_url = "https://bsky.social"
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `identifier` | 字符串 | `""` | Bluesky 用户名或 DID。 |
| `app_password_env` | 字符串 | `"BLUESKY_APP_PASSWORD"` | 存储 Bluesky 应用密码的环境变量名称。 |
| `service_url` | 字符串 | `"https://bsky.social"` | PDS（个人数据服务器）URL。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.feishu]`

```toml
[channels.feishu]
app_id = ""
app_secret_env = "FEISHU_APP_SECRET"
webhook_port = 8453
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `app_id` | 字符串 | `""` | 飞书/Lark 应用 ID。 |
| `app_secret_env` | 字符串 | `"FEISHU_APP_SECRET"` | 存储飞书应用密文的环境变量名称。 |
| `webhook_port` | 无符号16位整数 | `8453` | 传入 webhook 的端口。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.revolt]`

```toml
[channels.revolt]
bot_token_env = "REVOLT_BOT_TOKEN"
api_url = "https://api.revolt.chat"
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `bot_token_env` | 字符串 | `"REVOLT_BOT_TOKEN"` | 存储 Revolt 机器人令牌的环境变量名称。 |
| `api_url` | 字符串 | `"https://api.revolt.chat"` | Revolt API 基础 URL。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.nextcloud]`

```toml
[channels.nextcloud]
server_url = "https://nextcloud.example.com"
token_env = "NEXTCLOUD_TOKEN"
allowed_rooms = []
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `server_url` | 字符串 | `""` | Nextcloud 服务器 URL。 |
| `token_env` | 字符串 | `"NEXTCLOUD_TOKEN"` | 存储 Nextcloud Talk 认证令牌的环境变量名称。 |
| `allowed_rooms` | 字符串列表 | `[]` | 监听的房间令牌。空列表表示监听所有。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.guilded]`

```toml
[channels.guilded]
bot_token_env = "GUILDED_BOT_TOKEN"
server_ids = []
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `bot_token_env` | 字符串 | `"GUILDED_BOT_TOKEN"` | 存储 Guilded 机器人令牌的环境变量名称。 |
| `server_ids` | 字符串列表 | `[]` | 监听的服务器 ID。空列表表示监听所有。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.keybase]`

```toml
[channels.keybase]
username = ""
paperkey_env = "KEYBASE_PAPERKEY"
allowed_teams = []
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `username` | 字符串 | `""` | Keybase 用户名。 |
| `paperkey_env` | 字符串 | `"KEYBASE_PAPERKEY"` | 存储 Keybase 纸质密钥的环境变量名称。 |
| `allowed_teams` | 字符串列表 | `[]` | 监听的团队名称。空列表表示监听所有私信。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.threema]`

```toml
[channels.threema]
threema_id = ""
secret_env = "THREEMA_SECRET"
webhook_port = 8454
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `threema_id` | 字符串 | `""` | Threema Gateway ID。 |
| `secret_env` | 字符串 | `"THREEMA_SECRET"` | 存储 Threema API 密文的环境变量名称。 |
| `webhook_port` | 无符号16位整数 | `8454` | 传入 webhook 的端口。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.nostr]`

```toml
[channels.nostr]
private_key_env = "NOSTR_PRIVATE_KEY"
relays = ["wss://relay.damus.io"]
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `private_key_env` | 字符串 | `"NOSTR_PRIVATE_KEY"` | 存储 Nostr 私钥（nsec 或十六进制格式）的环境变量名称。 |
| `relays` | 字符串列表 | `["wss://relay.damus.io"]` | 要连接的 Nostr 中继 WebSocket URL。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.webex]`

```toml
[channels.webex]
bot_token_env = "WEBEX_BOT_TOKEN"
allowed_rooms = []
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `bot_token_env` | 字符串 | `"WEBEX_BOT_TOKEN"` | 存储 Webex 机器人令牌的环境变量名称。 |
| `allowed_rooms` | 字符串列表 | `[]` | 监听的房间 ID。空列表表示监听所有。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.pumble]`

```toml
[channels.pumble]
bot_token_env = "PUMBLE_BOT_TOKEN"
webhook_port = 8455
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `bot_token_env` | 字符串 | `"PUMBLE_BOT_TOKEN"` | 存储 Pumble 机器人令牌的环境变量名称。 |
| `webhook_port` | 无符号16位整数 | `8455` | 传入 webhook 的端口。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.flock]`

```toml
[channels.flock]
bot_token_env = "FLOCK_BOT_TOKEN"
webhook_port = 8456
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `bot_token_env` | 字符串 | `"FLOCK_BOT_TOKEN"` | 存储 Flock 机器人令牌的环境变量名称。 |
| `webhook_port` | 无符号16位整数 | `8456` | 传入 webhook 的端口。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.twist]`

```toml
[channels.twist]
token_env = "TWIST_TOKEN"
workspace_id = ""
allowed_channels = []
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `token_env` | 字符串 | `"TWIST_TOKEN"` | 存储 Twist API 令牌的环境变量名称。 |
| `workspace_id` | 字符串 | `""` | Twist 工作空间 ID。 |
| `allowed_channels` | 字符串列表 | `[]` | 监听的频道 ID。空列表表示监听所有。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.mumble]`

```toml
[channels.mumble]
host = "mumble.example.com"
port = 64738
username = "openfang"
password_env = "MUMBLE_PASSWORD"
channel = ""
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `host` | 字符串 | `""` | Mumble 服务器主机名。 |
| `port` | 无符号16位整数 | `64738` | Mumble 服务器端口。 |
| `username` | 字符串 | `"openfang"` | 机器人在 Mumble 中的用户名。 |
| `password_env` | 字符串 | `"MUMBLE_PASSWORD"` | 存储 Mumble 服务器密码的环境变量名称。 |
| `channel` | 字符串 | `""` | 要加入的 Mumble 频道。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.dingtalk]`

```toml
[channels.dingtalk]
access_token_env = "DINGTALK_ACCESS_TOKEN"
secret_env = "DINGTALK_SECRET"
webhook_port = 8457
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `access_token_env` | 字符串 | `"DINGTALK_ACCESS_TOKEN"` | 存储钉钉 webhook 访问令牌的环境变量名称。 |
| `secret_env` | 字符串 | `"DINGTALK_SECRET"` | 存储钉钉签名密文的环境变量名称。 |
| `webhook_port` | 无符号16位整数 | `8457` | 传入 webhook 的端口。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.discourse]`

```toml
[channels.discourse]
base_url = "https://forum.example.com"
api_key_env = "DISCOURSE_API_KEY"
api_username = "system"
categories = []
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `base_url` | 字符串 | `""` | Discourse 论坛基础 URL。 |
| `api_key_env` | 字符串 | `"DISCOURSE_API_KEY"` | 存储 Discourse API 密钥的环境变量名称。 |
| `api_username` | 字符串 | `"system"` | Discourse API 用户名。 |
| `categories` | 字符串列表 | `[]` | 需要监控的分类别名。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.gitter]`

```toml
[channels.gitter]
token_env = "GITTER_TOKEN"
room_id = ""
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `token_env` | 字符串 | `"GITTER_TOKEN"` | 存储 Gitter 认证令牌的环境变量名称。 |
| `room_id` | 字符串 | `""` | 监听的 Gitter 房间 ID。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.ntfy]`

```toml
[channels.ntfy]
server_url = "https://ntfy.sh"
topic = "my-agent-topic"
token_env = "NTFY_TOKEN"
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `server_url` | 字符串 | `"https://ntfy.sh"` | ntfy 服务器 URL。可以自托管。 |
| `topic` | 字符串 | `""` | 要订阅/发布的主题。 |
| `token_env` | 字符串 | `"NTFY_TOKEN"` | 存储认证令牌的环境变量名称。公共主题可选。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.gotify]`

```toml
[channels.gotify]
server_url = "https://gotify.example.com"
app_token_env = "GOTIFY_APP_TOKEN"
client_token_env = "GOTIFY_CLIENT_TOKEN"
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `server_url` | 字符串 | `""` | Gotify 服务器 URL。 |
| `app_token_env` | 字符串 | `"GOTIFY_APP_TOKEN"` | 存储 Gotify 应用令牌（用于发送消息）的环境变量名称。 |
| `client_token_env` | 字符串 | `"GOTIFY_CLIENT_TOKEN"` | 存储 Gotify 客户端令牌（用于通过 WebSocket 接收消息）的环境变量名称。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.webhook]`

```toml
[channels.webhook]
secret_env = "WEBHOOK_SECRET"
listen_port = 8460
# callback_url = "https://example.com/webhook"
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `secret_env` | 字符串 | `"WEBHOOK_SECRET"` | 存储 HMAC 签名密文（用于验证传入 webhook）的环境变量名称。 |
| `listen_port` | 无符号16位整数 | `8460` | 监听传入 webhook 请求的端口。 |
| `callback_url` | 字符串或 null | `null` | 用于 POST 发送传出消息的 URL。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

#### `[channels.linkedin]`

```toml
[channels.linkedin]
access_token_env = "LINKEDIN_ACCESS_TOKEN"
organization_id = ""
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `access_token_env` | 字符串 | `"LINKEDIN_ACCESS_TOKEN"` | 存储 LinkedIn OAuth2 访问令牌的环境变量名称。 |
| `organization_id` | 字符串 | `""` | 用于消息功能的 LinkedIn 组织 ID。 |
| `default_agent` | 字符串或 null | `null` | 用于路由消息的代理名称。 |

---

### `[[mcp_servers]]`

MCP（模型上下文协议）服务器连接，用于提供外部工具集成。每个条目都是一个独立的 `[[mcp_servers]]` 数组元素。

```toml
[[mcp_servers]]
name = "filesystem"
timeout_secs = 30
env = []

[mcp_servers.transport]
type = "stdio"
command = "npx"
args = ["-y", "@modelcontextprotocol/server-filesystem", "/home/user/docs"]
```

```toml
[[mcp_servers]]
name = "remote-api"
timeout_secs = 60
env = ["GITHUB_PERSONAL_ACCESS_TOKEN"]

[mcp_servers.transport]
type = "sse"
url = "https://mcp.example.com/sse"
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `name` | 字符串 | *必需* | 此 MCP 服务器的显示名称。工具将按 `mcp_{名称}_{工具}` 的格式进行命名空间隔离。 |
| `timeout_secs` | 无符号64位整数 | `30` | 请求超时时间（秒）。 |
| `env` | 字符串列表 | `[]` | 需要传递给予进程的环境变量名称列表（仅限 stdio 传输方式）。 |

**传输方式变体**（基于 `type` 的标签联合）：

| `type` | 字段 | 描述 |
|--------|--------|-------------|
| `stdio` | `command`（字符串），`args`（字符串列表，默认 `[]`） | 启动子进程，通过 stdin/stdout 进行 JSON-RPC 通信。 |
| `sse` | `url`（字符串） | 连接到 HTTP Server-Sent Events 端点。 |

---

### `[a2a]`

Agent-to-Agent 协议配置，用于实现 OpenFang 实例间的代理间通信。

```toml
[a2a]
enabled = true
listen_path = "/a2a"

[[a2a.external_agents]]
name = "research-agent"
url = "https://agent.example.com/.well-known/agent.json"

[[a2a.external_agents]]
name = "code-reviewer"
url = "https://reviewer.example.com/.well-known/agent.json"
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `enabled` | 布尔值 | `false` | 是否启用 A2A 协议。 |
| `listen_path` | 字符串 | `"/a2a"` | A2A 端点的 URL 路径前缀。 |
| `external_agents` | 对象列表 | `[]` | 要发现并与之交互的外部 A2A 代理。 |

**`external_agents` 条目字段：**

| 字段 | 类型 | 描述 |
|-------|------|-------------|
| `name` | 字符串 | 外部代理的显示名称。 |
| `url` | 字符串 | 代理卡片端点 URL（通常是 `/.well-known/agent.json`）。 |

---

### `[[fallback_providers]]`

备用提供商链。当主要 LLM 提供商（`[default_model]`）失败时，会按顺序尝试这些备用提供商。

```toml
[[fallback_providers]]
provider = "ollama"
model = "llama3.2:latest"
api_key_env = ""
# base_url = "http://localhost:11434"

[[fallback_providers]]
provider = "groq"
model = "llama-3.3-70b-versatile"
api_key_env = "GROQ_API_KEY"
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `provider` | 字符串 | `""` | 提供商名称（例如 `"ollama"`、`"groq"`、`"openai"`）。 |
| `model` | 字符串 | `""` | 此提供商的模型标识符。 |
| `api_key_env` | 字符串 | `""` | 存储 API 密钥的环境变量名称。对于本地提供商（ollama、vllm、lmstudio）可留空。 |
| `base_url` | 字符串或 null | `null` | 基础 URL 覆盖。如果为 null，则使用目录中的默认值。 |

---

### `[[users]]`

RBAC 多用户配置。可以为用户分配角色，并将其绑定到不同渠道的平台身份。

```toml
[[users]]
name = "Alice"
role = "owner"
api_key_hash = "sha256_hash_of_api_key"

[users.channel_bindings]
telegram = "123456"
discord = "987654321"
slack = "U0ABCDEFG"
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `name` | 字符串 | *必需* | 用户显示名称。 |
| `role` | 字符串 | `"user"` | 用户在 RBAC 层级中的角色。 |
| `channel_bindings` | 字符串到字符串的映射 | `{}` | 将渠道平台名称映射到平台特定的用户 ID，用于跨渠道绑定此用户身份。 |
| `api_key_hash` | 字符串或 null | `null` | 用户个人 API 密钥的 SHA256 哈希值，用于认证的 API 访问。 |

**角色层级**（权限从高到低）：

| 角色 | 描述 |
|------|-------------|
| `owner` | 完全管理权限。可以管理所有代理、用户和配置。 |
| `admin` | 可以管理代理和大多数设置。无法修改所有者账户。 |
| `user` | 可以与代理交互。管理能力有限。 |
| `viewer` | 只读访问权限。可以查看代理响应，但无法发送消息。 |

---

### 渠道覆盖配置

每个渠道适配器都支持一个 `[channels.<名称>.overrides]` 子表，用于自定义每个渠道的代理行为。

```toml
[channels.telegram.overrides]
model = "claude-haiku-4-5-20251001"
system_prompt = "你是一个简洁的 Telegram 助手。"
dm_policy = "respond"
group_policy = "mention_only"
rate_limit_per_user = 10
threading = true
output_format = "telegram_html"
usage_footer = "tokens"
```

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `model` | 字符串或 null | `null` | 此渠道的模型覆盖。为 null 时使用代理的默认模型。 |
| `system_prompt` | 字符串或 null | `null` | 此渠道的系统提示词覆盖。 |
| `dm_policy` | 字符串 | `"respond"` | 机器人处理私信的策略，详见下表。 |
| `group_policy` | 字符串 | `"mention_only"` | 机器人处理群组消息的策略，详见下表。 |
| `rate_limit_per_user` | 无符号32位整数 | `0` | 每个用户每分钟的最大消息数。`0` = 无限制。 |
| `threading` | 布尔值 | `false` | 是否启用线程回复（在平台支持的情况下）。 |
| `output_format` | 字符串或 null | `null` | 覆盖输出格式，详见下表。 |
| `usage_footer` | 字符串或 null | `null` | 为此渠道覆盖用量页脚模式。可选值：`off`、`tokens`、`cost`、`full`。 |

**`dm_policy` 可选值：**

| 值 | 描述 |
|-------|-------------|
| `respond` | 回复所有私信（默认）。 |
| `allowed_only` | 仅回复允许列表中的用户的私信。 |
| `ignore` | 忽略所有私信。 |

**`group_policy` 可选值：**

| 值 | 描述 |
|-------|-------------|
| `all` | 回复群聊中的所有消息。 |
| `mention_only` | 仅在机器人被 @提及 时回复（默认）。 |
| `commands_only` | 仅回复以斜杠开头的命令消息。 |
| `ignore` | 忽略所有群组消息。 |

**`output_format` 可选值：**

| 值 | 描述 |
|-------|-------------|
| `markdown` | 标准 Markdown 格式（默认）。 |
| `telegram_html` | Telegram HTML 子集（`<b>`、`<i>`、`<code>` 等）。 |
| `slack_mrkdwn` | Slack mrkdwn 格式（`*粗体*`、`_斜体_`、`` `代码` ``）。 |
| `plain_text` | 无格式标记的纯文本。 |

---

## 环境变量

配置文件中引用的所有环境变量的完整表格。这些变量并非由配置文件本身读取——它们是在运行时由内核和渠道适配器读取的。

### LLM 提供商密钥

| 变量名 | 使用方 | 描述 |
|----------|---------|-------------|
| `ANTHROPIC_API_KEY` | `[default_model]` | Anthropic API 密钥（Claude 模型）。 |
| `GEMINI_API_KEY` | Gemini 驱动 | Google Gemini API 密钥。别名：`GOOGLE_API_KEY`。 |
| `OPENAI_API_KEY` | OpenAI 兼容驱动 | OpenAI API 密钥。 |
| `GROQ_API_KEY` | Groq 提供商 | Groq API 密钥（快速 Llama 推理）。 |
| `DEEPSEEK_API_KEY` | DeepSeek 提供商 | DeepSeek API 密钥。 |
| `PERPLEXITY_API_KEY` | Perplexity 提供商 / 网络搜索 | Perplexity API 密钥。 |
| `OPENROUTER_API_KEY` | OpenRouter 提供商 | OpenRouter API 密钥。 |
| `TOGETHER_API_KEY` | Together AI 提供商 | Together AI API 密钥。 |
| `MISTRAL_API_KEY` | Mistral 提供商 | Mistral AI API 密钥。 |
| `FIREWORKS_API_KEY` | Fireworks 提供商 | Fireworks AI API 密钥。 |
| `COHERE_API_KEY` | Cohere 提供商 | Cohere API 密钥。 |
| `AI21_API_KEY` | AI21 提供商 | AI21 Labs API 密钥。 |
| `CEREBRAS_API_KEY` | Cerebras 提供商 | Cerebras API 密钥。 |
| `SAMBANOVA_API_KEY` | SambaNova 提供商 | SambaNova API 密钥。 |
| `HUGGINGFACE_API_KEY` | Hugging Face 提供商 | Hugging Face Inference API 密钥。 |
| `XAI_API_KEY` | xAI 提供商 | xAI（Grok）API 密钥。 |
| `REPLICATE_API_KEY` | Replicate 提供商 | Replicate API 密钥。 |

### 网络搜索密钥

| 变量名 | 使用方 | 描述 |
|----------|---------|-------------|
| `BRAVE_API_KEY` | `[web.brave]` | Brave Search API 密钥。 |
| `TAVILY_API_KEY` | `[web.tavily]` | Tavily Search API 密钥。 |
| `PERPLEXITY_API_KEY` | `[web.perplexity]` | Perplexity Search API 密钥（与 LLM 提供商共享）。 |

### 渠道令牌

| 变量名 | 渠道 | 描述 |
|----------|---------|-------------|
| `TELEGRAM_BOT_TOKEN` | Telegram | 来自 @BotFather 的机器人 API 令牌。 |
| `DISCORD_BOT_TOKEN` | Discord | Discord 机器人令牌。 |
| `SLACK_APP_TOKEN` | Slack | Slack Socket 模式的应用级令牌（`xapp-`）。 |
| `SLACK_BOT_TOKEN` | Slack | Slack REST API 的机器人令牌（`xoxb-`）。 |
| `WHATSAPP_ACCESS_TOKEN` | WhatsApp | WhatsApp Cloud API 访问令牌。 |
| `WHATSAPP_VERIFY_TOKEN` | WhatsApp | Webhook 验证令牌。 |
| `MATRIX_ACCESS_TOKEN` | Matrix | Matrix 家庭服务器访问令牌。 |
| `EMAIL_PASSWORD` | Email | 邮箱账户密码或应用专用密码。 |
| `TEAMS_APP_PASSWORD` | Teams | Azure Bot Framework 应用密码。 |
| `MATTERMOST_TOKEN` | Mattermost | Mattermost 机器人令牌。 |
| `TWITCH_OAUTH_TOKEN` | Twitch | Twitch OAuth 令牌。 |
| `ROCKETCHAT_TOKEN` | Rocket.Chat | Rocket.Chat 认证令牌。 |
| `ZULIP_API_KEY` | Zulip | Zulip 机器人 API 密钥。 |
| `XMPP_PASSWORD` | XMPP | XMPP 账户密码。 |
| `GOOGLE_CHAT_SERVICE_ACCOUNT` | Google Chat | 服务账号 JSON 密钥。 |
| `LINE_CHANNEL_SECRET` | LINE | LINE 渠道密文。 |
| `LINE_CHANNEL_ACCESS_TOKEN` | LINE | LINE 渠道访问令牌。 |
| `VIBER_AUTH_TOKEN` | Viber | Viber 机器人认证令牌。 |
| `MESSENGER_PAGE_TOKEN` | Messenger | Facebook 主页访问令牌。 |
| `MESSENGER_VERIFY_TOKEN` | Messenger | Webhook 验证令牌。 |
| `REDDIT_CLIENT_SECRET` | Reddit | Reddit 应用客户端密文。 |
| `REDDIT_PASSWORD` | Reddit | Reddit 机器人账户密码。 |
| `MASTODON_ACCESS_TOKEN` | Mastodon | Mastodon 访问令牌。 |
| `BLUESKY_APP_PASSWORD` | Bluesky | Bluesky 应用密码。 |
| `FEISHU_APP_SECRET` | Feishu | 飞书/Lark 应用密文。 |
| `REVOLT_BOT_TOKEN` | Revolt | Revolt 机器人令牌。 |
| `NEXTCLOUD_TOKEN` | Nextcloud | Nextcloud Talk 认证令牌。 |
| `GUILDED_BOT_TOKEN` | Guilded | Guilded 机器人令牌。 |
| `KEYBASE_PAPERKEY` | Keybase | Keybase 纸质密钥。 |
| `THREEMA_SECRET` | Threema | Threema Gateway API 密文。 |
| `NOSTR_PRIVATE_KEY` | Nostr | Nostr 私钥（nsec 或十六进制格式）。 |
| `WEBEX_BOT_TOKEN` | Webex | Webex 机器人令牌。 |
| `PUMBLE_BOT_TOKEN` | Pumble | Pumble 机器人令牌。 |
| `FLOCK_BOT_TOKEN` | Flock | Flock 机器人令牌。 |
| `TWIST_TOKEN` | Twist | Twist API 令牌。 |
| `MUMBLE_PASSWORD` | Mumble | Mumble 服务器密码。 |
| `DINGTALK_ACCESS_TOKEN` | DingTalk | 钉钉 webhook 访问令牌。 |
| `DINGTALK_SECRET` | DingTalk | 钉钉签名密文。 |
| `DISCOURSE_API_KEY` | Discourse | Discourse API 密钥。 |
| `GITTER_TOKEN` | Gitter | Gitter 认证令牌。 |
| `NTFY_TOKEN` | ntfy | ntfy 认证令牌（公共主题可选）。 |
| `GOTIFY_APP_TOKEN` | Gotify | Gotify 应用令牌（发送）。 |
| `GOTIFY_CLIENT_TOKEN` | Gotify | Gotify 客户端令牌（接收）。 |
| `WEBHOOK_SECRET` | Webhook | 用于 webhook 验证的 HMAC 签名密文。 |
| `LINKEDIN_ACCESS_TOKEN` | LinkedIn | LinkedIn OAuth2 访问令牌。 |

---

## 验证规则

`KernelConfig::validate()` 在启动时运行，并返回一个**警告**列表（非致命）。内核仍会启动，但会记录每条警告。

### 验证内容

对于每个**已启用的渠道**（即其配置部分存在于 TOML 文件中），验证器会检查相应的环境变量是否已设置且非空：

| 渠道 | 检查的环境变量 |
|---------|-----------------|
| Telegram | `bot_token_env` |
| Discord | `bot_token_env` |
| Slack | `app_token_env`、`bot_token_env`（两者均检查） |
| WhatsApp | `access_token_env` |
| Matrix | `access_token_env` |
| Email | `password_env` |
| Teams | `app_password_env` |
| Mattermost | `token_env` |
| Zulip | `api_key_env` |
| Twitch | `oauth_token_env` |
| Rocket.Chat | `token_env` |
| Google Chat | `service_account_env` |
| XMPP | `password_env` |
| LINE | `access_token_env` |
| Viber | `auth_token_env` |
| Messenger | `page_token_env` |
| Reddit | `client_secret_env` |
| Mastodon | `access_token_env` |
| Bluesky | `app_password_env` |
| Feishu | `app_secret_env` |
| Revolt | `bot_token_env` |
| Nextcloud | `token_env` |
| Guilded | `bot_token_env` |
| Keybase | `paperkey_env` |
| Threema | `secret_env` |
| Nostr | `private_key_env` |
| Webex | `bot_token_env` |
| Pumble | `bot_token_env` |
| Flock | `bot_token_env` |
| Twist | `token_env` |
| Mumble | `password_env` |
| DingTalk | `access_token_env` |
| Discourse | `api_key_env` |
| Gitter | `token_env` |
| ntfy | `token_env`（仅在 `token_env` 非空时检查；公共主题无需认证） |
| Gotify | `app_token_env` |
| Webhook | `secret_env` |
| LinkedIn | `access_token_env` |

对于**网络搜索提供商**，验证器会检查：

| 提供商 | 检查的环境变量 |
|----------|----------------|
| `brave` | `web.brave.api_key_env` |
| `tavily` | `web.tavily.api_key_env` |
| `perplexity` | `web.perplexity.api_key_env` |
| `duckduckgo` | （不检查——无需 API 密钥） |
| `auto` | （不检查——级联回退会处理缺失密钥的情况） |

### 不验证的内容

- `[default_model]` 中的 `api_key_env` 不会被 `validate()` 检查。缺失 LLM 密钥会在首次使用相应驱动时导致运行时错误。
- `[network]` 中的 `shared_secret` 不会与 `network_enabled` 进行关联验证。如果启用了网络但密钥为空，认证将在连接时失败。
- MCP 服务器配置在加载配置时不会验证。连接错误会在后台 MCP 连接阶段暴露。
- 代理清单有其独立的验证流程。

---

## 相关配置

某些子系统有自己的配置，虽然不属于 `config.toml` 的一部分，但也值得注意：

### 会话压缩（运行时）

通过 `CompactionConfig` 在内部配置（目前未在 `config.toml` 中暴露）：

| 字段 | 默认值 | 描述 |
|-------|---------|-------------|
| `threshold` | `80` | 当会话消息数超过此值时触发压缩。 |
| `keep_recent` | `20` | 压缩后保留的最近消息数量（原文）。 |
| `max_summary_tokens` | `1024` | 压缩消息的 LLM 摘要最大令牌数。 |

### WASM 沙箱（运行时）

通过 `SandboxConfig` 在内部配置（目前未在 `config.toml` 中暴露）：

| 字段 | 默认值 | 描述 |
|-------|---------|-------------|
| `fuel_limit` | `1000000` | 最大 CPU 指令预算。`0` = 无限制。 |
| `max_memory_bytes` | `16777216` (16 MB) | 最大 WASM 线性内存。 |
| `timeout_secs` | `null`（30 秒备选） | 基于周期的中断的挂钟超时时间。 |

### 模型路由（每个代理清单）

在代理清单中通过 `ModelRoutingConfig` 配置：

| 字段 | 默认值 | 描述 |
|-------|---------|-------------|
| `simple_model` | `"claude-haiku-4-5-20251001"` | 用于简单查询的模型。 |
| `medium_model` | `"claude-sonnet-4-20250514"` | 用于中等复杂度查询的模型。 |
| `complex_model` | `"claude-sonnet-4-20250514"` | 用于复杂查询的模型。 |
| `simple_threshold` | `100` | 查询被归类为简单的令牌数阈值（低于此值）。 |
| `complex_threshold` | `500` | 查询被归类为复杂的令牌数阈值（高于此值）。 |

### 自主运行护栏（每个代理清单）

在代理清单中通过 `AutonomousConfig` 配置：

| 字段 | 默认值 | 描述 |
|-------|---------|-------------|
| `quiet_hours` | `null` | 静默时段的 Cron 表达式（在此窗口内代理暂停运行）。 |
| `max_iterations` | `50` | 每次调用的最大工具使用迭代次数。 |
| `max_restarts` | `10` | 永久停止前的最大自动重启次数。 |
| `heartbeat_interval_secs` | `30` | 心跳健康检查的间隔秒数。 |
| `heartbeat_channel` | `null` | 发送心跳状态的目标渠道（例如 `"telegram"`）。 |