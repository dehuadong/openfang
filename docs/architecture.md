# OpenFang 架构

本文档描述了 OpenFang 的内部架构，这是一个用 Rust 构建的开源 Agent 操作系统。内容涵盖 crate 结构、内核启动序列、Agent 生命周期、内存底层、LLM 驱动抽象、基于能力的安全模型、OFP 线路协议、安全加固堆栈、通道与技能系统，以及 Agent 稳定性子系统。

## 目录

- [Crate 结构](#crate-结构)
- [内核启动序列](#内核启动序列)
- [Agent 生命周期](#agent-生命周期)
- [Agent 循环稳定性](#agent-循环稳定性)
- [内存底层](#内存底层)
- [LLM 驱动抽象](#llm-驱动抽象)
- [模型目录](#模型目录)
- [基于能力的安全模型](#基于能力的安全模型)
- [安全加固](#安全加固)
- [通道系统](#通道系统)
- [技能系统](#技能系统)
- [MCP 与 A2A 协议](#mcp-与-a2a-协议)
- [线路协议 (OFP)](#线路协议-ofp)
- [桌面应用程序](#桌面应用程序)
- [子系统关系图](#子系统关系图)

---

## Crate 结构

OpenFang 组织为一个 Cargo 工作区，包含 14 个 crate（13 个代码 crate + xtask）。依赖关系向下流动（下层 crate 不依赖于其上层的任何内容）。

```
openfang-cli            CLI 接口，守护进程自动检测，MCP 服务器
    |
openfang-desktop        Tauri 2.0 桌面应用（WebView + 系统托盘）
    |
openfang-api            REST/WS/SSE API 服务器 (Axum 0.8)，76 个端点
    |
openfang-kernel         内核：组装所有子系统、工作流引擎、RBAC、计量
    |
    +-- openfang-runtime    Agent 循环，3 个 LLM 驱动，23 个工具，WASM 沙箱，MCP，A2A
    +-- openfang-channels   40 个通道适配器，桥接器，格式化器，限流器
    +-- openfang-wire       基于 HMAC-SHA256 认证的 OFP 点对点网络
    +-- openfang-migrate    迁移引擎（OpenClaw YAML -> TOML）
    +-- openfang-skills     60 个捆绑技能，FangHub 市场，ClawHub 客户端
    |
openfang-memory         SQLite 内存底层，会话，语义搜索，用量追踪
    |
openfang-types          共享类型：Agent、能力、事件、内存、消息、工具、配置、
                        污点、清单签名、模型目录、MCP/A2A 配置、Web 配置
```

### Crate 职责

| Crate | 描述 |
|-------|------|
| **openfang-types** | 所有 crate 使用的核心类型定义。定义了 `AgentManifest`、`AgentId`、`Capability`、`Event`、`ToolDefinition`、`KernelConfig`、`OpenFangError`、污点追踪（`TaintLabel`、`TaintSet`）、Ed25519 清单签名、模型目录类型（`ModelCatalogEntry`、`ProviderInfo`、`ModelTier`）、工具兼容性映射（21 个 OpenClaw 到 OpenFang 的映射）、MCP/A2A 配置类型以及 Web 配置类型。所有配置结构体均使用 `#[serde(default)]` 以实现前向兼容的 TOML 解析。 |
| **openfang-memory** | 基于 SQLite 的内存底层（schema v5）。使用 `Arc<Mutex<Connection>>` 配合 `spawn_blocking` 实现异步桥接。提供结构化 KV 存储、带向量嵌入的语义搜索、知识图谱（实体和关系）、会话管理、任务板、用量事件持久化（`usage_events` 表，`UsageStore`），以及用于跨通道内存的规范化会话。包含五个 schema 版本：V1 核心、V2 协作、V3 嵌入、V4 用量、V5 规范化会话。 |
| **openfang-runtime** | Agent 执行引擎。包含 Agent 循环（`run_agent_loop`、`run_agent_loop_streaming`）、3 个原生 LLM 驱动（Anthropic、Gemini、兼容 20 个提供商的 OpenAI 兼容驱动）、23 个内置工具、WASM 沙箱（Wasmtime，配备燃料+纪元双计量）、MCP 客户端/服务器（基于 stdio/SSE 的 JSON-RPC 2.0）、A2A 协议（AgentCard、任务管理）、搜索引擎（4 个提供商：Tavily/Brave/Perplexity/DuckDuckGo）、带 SSRF 保护的网页抓取、循环防护（基于 SHA256 的工具循环检测）、会话修复（历史验证）、LLM 会话压缩器（块感知）、Merkle 哈希链审计追踪以及嵌入驱动。定义了 `KernelHandle` trait，支持无循环 crate 依赖的跨 Agent 工具调用。 |
| **openfang-kernel** | 中央协调器。`OpenFangKernel` 组装所有子系统：`AgentRegistry`、`AgentScheduler`、`CapabilityManager`、`EventBus`、`Supervisor`、`WorkflowEngine`、`TriggerEngine`、`BackgroundExecutor`、`WasmSandbox`、`ModelCatalog`、`MeteringEngine`、`ModelRouter`、`AuthManager`（RBAC）、`HeartbeatMonitor`、`SetupWizard`、`SkillRegistry`、MCP 连接和 `WebToolsContext`。实现了用于跨 Agent 操作的 `KernelHandle`。处理 Agent 的生成/终止、消息分发、工作流执行、触发器评估、能力继承验证以及带状态持久化的优雅关闭。 |
| **openfang-api** | 基于 Axum 0.8 构建的 HTTP API 服务器，提供 76 个端点。包含用于 agents、workflows、triggers、memory、channels、templates、models、providers、skills、ClawHub、MCP、health、status、version 和 shutdown 的路由。WebSocket 处理器支持实时 Agent 聊天与流式传输。SSE 端点用于流式响应。兼容 OpenAI 的端点（`POST /v1/chat/completions`、`GET /v1/models`）。A2A 端点（`/.well-known/agent.json`、`/a2a/*`）。中间件：Bearer token 认证、请求 ID 注入、结构化请求日志、GCRA 限流器（成本感知）、安全头（CSP、X-Frame-Options 等）、健康端点信息脱敏。 |
| **openfang-channels** | 包含 40 个适配器的通道桥接层。每个适配器实现 `ChannelAdapter` trait。包括：Telegram、Discord、Slack、WhatsApp、Signal、Matrix、Email、SMS、Webhook、Teams、Mattermost、IRC、Google Chat、Twitch、Rocket.Chat、Zulip、XMPP、LINE、Viber、Messenger、Reddit、Mastodon、Bluesky、Feishu、Revolt、Nextcloud、Guilded、Keybase、Threema、Nostr、Webex、Pumble、Flock、Twist、Mumble、DingTalk、Discourse、Gitter、Ntfy、Gotify、LinkedIn。特性：用于消息路由的 `AgentRouter`、用于生命周期协调的 `BridgeManager`、`ChannelRateLimiter`（基于每个用户的 DashMap 追踪）、`formatter.rs`（Markdown 到 TelegramHTML/SlackMrkdwn/PlainText 的转换）、`ChannelOverrides`（模型/系统提示/私信策略/群组策略/限流/线程/输出格式）、私信/群组策略实施。 |
| **openfang-wire** | 用于点对点 Agent 通信的 OpenFang 协议（OFP）。基于 TCP 的 JSON 帧消息，采用 HMAC-SHA256 双向认证（随机数 + 通过 `subtle` 实现的常量时间验证）。`PeerNode` 监听连接并管理对等节点。`PeerRegistry` 追踪已知的远程节点及其 Agent。 |
| **openfang-cli** | 基于 Clap 的 CLI。支持所有命令：`init`、`start`、`status`、`doctor`、`agent spawn/list/chat/kill`、`workflow list/create/run`、`trigger list/create/delete`、`migrate`、`skill install/list/remove/search/create`、`channel list/setup/test/enable/disable`、`config show/edit`、`chat`、`mcp`。守护进程自动检测：检查 `~/.openfang/daemon.json` 和健康 ping；如果守护进程运行则使用 HTTP，否则回退到启动进程内内核。内置 MCP 服务器模式。 |
| **openfang-desktop** | Tauri 2.0 原生桌面应用程序。在进程内启动内核，在后台线程上运行 axum 服务器，并将 WebView 指向 `http://127.0.0.1:{random_port}`。特性：系统托盘（显示/浏览器/状态/退出）、单实例强制、桌面通知、关闭时隐藏到托盘。IPC 命令：`get_port`、`get_status`。通过 `#[cfg(desktop)]` 保护，支持移动端就绪。 |
| **openfang-migrate** | 迁移引擎。支持 OpenClaw（`~/.openclaw/`）。将 YAML 配置转换为 TOML，映射工具名称，映射提供商名称，导入 Agent 清单，复制内存文件，转换通道配置。生成包含导入项、跳过项和警告的 `MigrationReport`。 |
| **openfang-skills** | 用于可插拔工具包的技能系统。包含 60 个通过 `include_str!()` 编译的捆绑技能。技能由 `skill.toml` 和 Python/WASM/Node.js/仅提示词代码组成。`SkillManifest` 定义元数据、运行时配置、提供的工具和要求。`SkillRegistry` 管理已安装和捆绑的技能。`FangHubClient` 连接到 FangHub 市场。`ClawHubClient` 连接到 clawhub.ai 以进行跨生态系统技能发现。`SKILL.md` 解析器用于 OpenClaw 兼容性（YAML 前置元数据 + Markdown 正文）。`SkillVerifier` 具有 SHA256 验证。提示注入扫描器（`scan_prompt_content()`）检测覆盖尝试、数据外泄和 shell 引用。 |
| **xtask** | 构建自动化任务（cargo-xtask 模式）。 |

---

## 内核启动序列

当调用 `OpenFangKernel::boot_with_config()` 时（由守护进程或 CLI/桌面应用在进程内调用），执行以下序列：

```
1. 加载配置
   - 读取 ~/.openfang/config.toml（或指定路径）
   - 应用 #[serde(default)] 默认值以填充缺失字段
   - 验证配置并记录警告（如缺失 API 密钥等）

2. 创建数据目录
   - 确保 ~/.openfang/data/ 目录存在

3. 初始化内存底层
   - 打开 SQLite 数据库（openfang.db）
   - 运行 schema 迁移（至 v5）
   - 设置内存衰减率

4. 初始化 LLM 驱动
   - 从环境变量读取 API 密钥
   - 为配置的提供商创建驱动
   - 验证驱动配置

5. 初始化模型目录
   - 构建 ModelCatalog，包含 51 个内置模型、20+ 个别名、20 个提供商
   - 运行 detect_auth() 检查环境变量是否存在（绝不读取密钥本身）
   - 存储为 kernel.model_catalog

6. 初始化计量引擎
   - 创建带有成本目录的 MeteringEngine（20+ 个模型系列）
   - 连接到模型目录作为定价源

7. 初始化模型路由器
   - 创建带有 TaskComplexity 评分的 ModelRouter
   - 验证配置的模型并解析别名

8. 初始化核心子系统
   - AgentRegistry（基于 DashMap 的并发 Agent 存储）
   - CapabilityManager（基于 DashMap 的能力授予）
   - EventBus（异步广播通道）
   - AgentScheduler（每个 Agent 的配额追踪，每小时窗口重置）
   - Supervisor（健康监控，恐慌/重启计数器）
   - WorkflowEngine（工作流注册和执行，运行上限 200）
   - TriggerEngine（事件模式匹配）
   - BackgroundExecutor（连续/周期性 Agent 循环）
   - WasmSandbox（Wasmtime 引擎，燃料+纪元双计量）

9. 初始化 RBAC 认证管理器
   - 创建带有 UserRole 层次结构的 AuthManager
   - 设置通道身份解析

10. 初始化技能注册表
    - 通过 parse_bundled() 加载 60 个捆绑技能
    - 从磁盘加载用户安装的技能
    - 将技能工具接入 tool_runner 的备用链
    - 将仅提示词技能上下文注入系统提示

11. 初始化 Web 工具上下文
    - 创建 WebSearchEngine（4 提供商级联：Tavily->Brave->Perplexity->DDG）
    - 创建 WebFetchEngine（受 SSRF 保护）
    - 打包为 WebToolsContext

12. 恢复持久化的 Agent
    - 从 SQLite 加载所有 Agent
    - 在内存中重新注册（registry、capabilities、scheduler）
    - 设置状态为 Running

13. 发布 KernelStarted 事件

14. 返回内核实例
```

当守护进程将内核包装在 `Arc` 中时，会执行额外步骤：

```
15. 设置自身句柄（用于触发器调度的弱 Arc 引用）

16. 连接到 MCP 服务器
    - 后台连接到配置的 MCP 服务器（stdio/SSE）
    - 将工具命名空间化为 mcp_{server}_{tool}
    - 将连接存储在 kernel.mcp_connections 中

17. 启动心跳监控器
    - 用于 Agent 健康检查的后台 tokio 任务
    - 在异常时发布 HealthCheckFailed 事件

18. 启动后台 Agent 循环（连续、周期性、主动）
```

---

## Agent 生命周期

### 状态

```
    生成                    消息/周期                    终止
      |                         |                         |
      v                         v                         v
  [运行中] <------------> [运行中] ---------> [已终止]
      |                                              ^
      |          关闭                                 |
      +----------> [已暂停] -------------------------+
                      |          重启/恢复
                      +------> [运行中]
```

- **运行中**: Agent 处于活动状态，可以接收消息。
- **已暂停**: Agent 已暂停（例如在守护进程关闭期间）。持久化到 SQLite，以便下次启动时恢复。
- **已终止**: Agent 已被终止。从注册表和持久化存储中移除。

### 生成流程

1. 生成新的 `AgentId`（UUID v4）和 `SessionId`。
2. 在内存底层中创建会话。
3. 解析清单并提取能力。
4. 验证能力继承（`validate_capability_inheritance()` 防止权限提升）。
5. 通过 `CapabilityManager` 授予能力。
6. 向 `AgentScheduler` 注册（配额追踪）。
7. 创建 `AgentEntry` 并在 `AgentRegistry` 中注册。
8. 通过 `memory.save_agent()` 持久化到 SQLite。
9. 如果 Agent 有父级，更新父级的子级列表。
10. 注册主动触发器（如果调度模式为 `Proactive`）。
11. 发布 `Lifecycle::Spawned` 事件并评估触发器。

### 消息流程

1. **RBAC 检查**：`AuthManager` 解析通道身份并检查用户角色权限。
2. **通道策略检查**：`ChannelBridgeHandle.authorize_channel_user()` 执行私信/群组策略。
3. **配额检查**：`AgentScheduler` 验证 Agent 未超过其每小时 token 限额。
4. **条目查找**：从注册表中获取 `AgentEntry`。
5. **模块分发**：基于 `manifest.module`：
   - `builtin:chat` 或无法识别：LLM Agent 循环
   - `wasm:path/to/module.wasm`：WASM 沙箱执行
   - `python:path/to/script.py`：Python 子进程执行（env_clear() + 选择性变量）
6. **LLM Agent 循环**（针对 `builtin:chat`）：
   a. 从内存加载或创建会话。
   b. 将规范化上下文摘要（跨通道内存）加载到系统提示中。
   c. 将稳定性指南附加到系统提示。
   d. 解析 LLM 驱动（按 Agent 覆盖或内核默认）。
   e. 收集可用工具（按能力过滤 + 技能工具 + MCP 工具）。
   f. 初始化循环防护（工具循环检测）。
   g. 运行会话修复（验证并修复消息历史）。
   h. 运行迭代循环：向 LLM 发送消息，执行工具调用，累积结果。
   i. 如果超过阈值，自动压缩会话（块感知压缩）。
   j. 将更新后的会话和规范化会话保存回内存。
7. **成本估算**：`MeteringEngine.estimate_cost_with_catalog()` 以美元计算成本。
8. **记录用量**：使用 token 计数更新配额追踪；持久化用量事件。
9. **返回结果**：`AgentLoopResult`，包含响应文本、token 使用量、迭代次数和 `cost_usd`。

### 终止流程

1. 检查调用者是否具有 `AgentKill(target_name)` 能力。
2. 从 `AgentRegistry` 中移除。
3. 通过 `BackgroundExecutor` 停止后台循环。
4. 从 `AgentScheduler` 注销。
5. 撤销所有能力。
6. 从 `EventBus` 取消订阅。
7. 移除触发器。
8. 从持久化存储（SQLite）中移除。

---

## Agent 循环稳定性

Agent 循环包含多个加固层，以防止失控行为：

### 循环防护

`LoopGuard` 检测到 Agent 反复调用相同参数的同个工具时进行干预。使用 `(tool_name, params)` 的 SHA256 哈希来识别重复。

- **警告阈值**（默认 3）：记录警告并向 LLM 注入提示。
- **阻断阈值**（默认 5）：拒绝工具调用并向 LLM 返回错误。
- **熔断器**（默认 30）：完全终止 Agent 循环。

通过 `LoopGuardConfig` 配置。

### 会话修复

`validate_and_repair()` 在每个 Agent 循环迭代前运行，确保消息历史的一致性：

- 丢弃孤立的 `ToolResult` 消息（无匹配的 `ToolUse`）。
- 移除空消息。
- 合并连续的同角色消息。

### 工具结果截断

`truncate_tool_result()` 对工具输出强制实施 50,000 字符的硬性上限。截断的结果包含显示原始大小的标记。

### 工具超时

所有工具执行都包装在通用的 60 秒 `tokio::time::timeout` 中。超出此限制的工具将向 LLM 返回超时错误，而不是无限期挂起。

### 最大延续次数

`MAX_CONTINUATIONS = 3` 防止无限的“请继续”循环。在 3 次继续尝试后，Agent 返回其部分响应，而不是请求另一轮。

### Agent 间调用深度限制

`MAX_AGENT_CALL_DEPTH = 5` 通过工具运行器中的 `tokio::task_local!` 强制执行。防止无界的递归 Agent 间调用。

### 稳定性指南

`STABILITY_GUIDELINES` 会附加到每个 Agent 的系统提示中。其中包含 LLM 遵循的防循环和防重试行为规则，以避免退化模式。

### 块感知压缩

会话压缩器处理所有内容块类型（文本、工具使用、工具结果、图像），而非假设纯文本消息。当会话超过配置的阈值（默认为上下文窗口的 80%）时，自动压缩触发，保留最近的消息（默认为 20 条）。

---

## 内存底层

内存底层（`openfang-memory`）提供六个存储层：

### 1. 结构化 KV 存储

基于 SQLite 的每个 Agent 键值存储。键为字符串，值为 JSON。由 `memory_store` 和 `memory_recall` 工具使用。

一个共享的内存命名空间（固定的 Agent ID `00000000-...01`）支持跨 Agent 数据共享。

```
agent_id | key         | value
---------|-------------|------------------
uuid-a   | preferences | {"theme": "dark"}
uuid-b   | state       | {"step": 3}
shared   | project     | {"name": "foo"}
```

### 2. 语义搜索

用于基于相似度的内存检索的向量嵌入。文档使用配置的嵌入驱动进行嵌入，并与向量一起存储。查询在搜索时嵌入，并通过余弦相似度进行匹配。

### 3. 知识图谱

用于结构化知识的实体-关系存储。Agent 可以存储实体（带类型和属性）以及它们之间的关系。支持图遍历查询。

### 4. 会话管理器

对话历史存储。每个 Agent 都有一个包含其消息历史（用户、助手、工具使用、工具结果、图像）的会话。会话跟踪上下文窗口 token 计数。会话持久化到 SQLite，并在内核重启时恢复。

### 5. 任务板

用于多 Agent 协作的共享任务队列：
- `task_post`：创建包含标题、描述和可选分配人的任务。
- `task_claim`：认领下一个可用任务。
- `task_complete`：完成任务并标记结果。
- `task_list`：按状态（待处理、已认领、已完成）列出任务。

### 6. 用量和规范化会话

- **用量追踪**：`usage_events` 表持久化每个 Agent 的 token 计数、成本估算和模型用量。`UsageStore` 提供查询和聚合 API。
- **规范化会话**：跨通道内存。`CanonicalSession` 跨多个通道追踪用户的对话上下文。压缩产生摘要，注入系统提示。存储在 `canonical_sessions` 表中（schema v5）。

### SQLite 架构

所有内存操作通过 `Arc<Mutex<Connection>>` 进行，并使用 Tokio 的 `spawn_blocking` 实现异步桥接。这确保了线程安全，而无需异步 SQLite 驱动。Schema 迁移通过五个版本自动运行。

---

## LLM 驱动抽象

`LlmDriver` trait（`openfang-runtime`）为所有 LLM 提供商提供统一接口：

```rust
#[async_trait]
pub trait LlmDriver: Send + Sync {
    async fn send_message(
        &self,
        model: &str,
        system_prompt: &str,
        messages: &[Message],
        tools: &[ToolDefinition],
    ) -> Result<LlmResponse, OpenFangError>;

    async fn send_message_streaming(
        &self,
        model: &str,
        system_prompt: &str,
        messages: &[Message],
        tools: &[ToolDefinition],
        tx: mpsc::Sender<StreamEvent>,
    ) -> Result<LlmResponse, OpenFangError>;

    fn key_required(&self) -> bool;
}
```

### 提供商架构

三种原生驱动实现覆盖了拥有 51 个模型的 20 个提供商：

1. **AnthropicDriver**：原生 Anthropic Messages API。处理 Claude 特定功能（包括图像的内容块、工具使用块、流式 delta）。支持带有媒体类型验证和 5MB 上限的 `ContentBlock::Image`。

2. **GeminiDriver**：原生 Google Gemini API（v1beta）。使用 `x-goog-api-key` 认证、`systemInstruction`、`functionDeclarations`、`streamGenerateContent?alt=sse`。将 Gemini 函数调用响应映射到统一的 `ToolUse` 停止原因。

3. **OpenAiCompatDriver**：兼容 OpenAI 的 Chat Completions API。适用于任何实现 OpenAI API 格式的提供商。可按提供商配置不同的基础 URL。覆盖 18+ 个提供商，包括 OpenAI、DeepSeek、Groq、Mistral、Together 以及本地运行器。

### 提供商配置

| 提供商 | 驱动 | 基础 URL | 是否需要密钥 |
|--------|------|----------|--------------|
| `anthropic` | Anthropic | `https://api.anthropic.com` | 是 |
| `gemini` | Gemini | `https://generativelanguage.googleapis.com` | 是 |
| `openai` | OpenAI-compat | `https://api.openai.com` | 是 |
| `deepseek` | OpenAI-compat | `https://api.deepseek.com` | 是 |
| `groq` | OpenAI-compat | `https://api.groq.com/openai` | 是 |
| `openrouter` | OpenAI-compat | `https://openrouter.ai/api` | 是 |
| `mistral` | OpenAI-compat | `https://api.mistral.ai` | 是 |
| `together` | OpenAI-compat | `https://api.together.xyz` | 是 |
| `fireworks` | OpenAI-compat | `https://api.fireworks.ai/inference` | 是 |
| `perplexity` | OpenAI-compat | `https://api.perplexity.ai` | 是 |
| `cohere` | OpenAI-compat | `https://api.cohere.ai` | 是 |
| `ai21` | OpenAI-compat | `https://api.ai21.com` | 是 |
| `cerebras` | OpenAI-compat | `https://api.cerebras.ai` | 是 |
| `sambanova` | OpenAI-compat | `https://api.sambanova.ai` | 是 |
| `huggingface` | OpenAI-compat | `https://api-inference.huggingface.co` | 是 |
| `xai` | OpenAI-compat | `https://api.x.ai` | 是 |
| `replicate` | OpenAI-compat | `https://api.replicate.com` | 是 |
| `ollama` | OpenAI-compat | `http://localhost:11434` | 否 |
| `vllm` | OpenAI-compat | `http://localhost:8000` | 否 |
| `lmstudio` | OpenAI-compat | `http://localhost:1234` | 否 |

### 按 Agent 的驱动解析

每个 Agent 可以覆盖内核的默认提供商：

```toml
[model]
provider = "openai"                   # 与内核默认不同
model = "gpt-4o"
api_key_env = "OPENAI_API_KEY"        # 自定义密钥环境变量
base_url = "https://custom.api.com"   # 可选的自定义端点
```

为 Agent 解析驱动时：
1. 如果 Agent 使用与内核默认相同的提供商（且没有自定义密钥/URL），则重用内核的共享驱动实例。
2. 否则，为该 Agent 创建专用驱动。

### 重试和限流

LLM 调用对限流（429）和过载（529）响应使用指数退避重试。重试逻辑内置于驱动层。所有 API 密钥字段使用 `Zeroizing<String>` 以在释放时自动擦除内存。

---

## 模型目录

`ModelCatalog`（`openfang-runtime/src/model_catalog.rs`）提供所有已知模型、提供商和别名的注册表。

### 目录内容

- **51 个内置模型**，跨越 20+ 个模型系列（Claude、GPT、Gemini、DeepSeek、Llama、Mixtral、Command、Jamba、Grok 等）
- **20+ 个别名**，方便使用（例如 `claude` -> `claude-sonnet-4-20250514`、`grok` -> `grok-2`）
- **20 个提供商**，带有认证状态检测

### 类型

- `ModelCatalogEntry`：模型 ID、显示名称、提供商、层级、上下文窗口、成本费率。
- `ProviderInfo`：提供商名称、驱动类型、基础 URL、密钥环境变量、认证状态。
- `ModelTier`：前沿、智能、均衡、快速（映射到成本和能力层级）。
- `AuthStatus`：已检测、未检测（基于环境变量存在性，不读取密钥本身）。

### 集成点

- **计量**：`estimate_cost_with_catalog()` 使用目录条目作为定价源。
- **路由器**：`ModelRouter.validate_models()` 和 `resolve_aliases()` 引用目录。
- **API**：4 个端点（`/api/models`、`/api/models/{id}`、`/api/models/aliases`、`/api/providers`）。
- **通道**：通过 `ChannelBridgeHandle` 提供 `/models` 和 `/providers` 聊天命令。

---

## 基于能力的安全模型

每个 Agent 操作都需经过能力检查。能力在 Agent 清单中声明，并在运行时强制执行。

### 能力类型

```rust
pub enum Capability {
    // 工具访问
    ToolInvoke(String),       // 访问特定工具（例如 "file_read"）
    ToolAll,                  // 访问所有工具

    // 内存访问
    MemoryRead(String),       // 读取范围（例如 "*"、"self.*"）
    MemoryWrite(String),      // 写入范围

    // 网络访问
    NetConnect(String),       // 连接到主机（例如 "api.example.com"、"*"）

    // Agent 操作
    AgentSpawn,               // 可以生成新 Agent
    AgentMessage(String),     // 可以向匹配模式的 Agent 发送消息
    AgentKill(String),        // 可以终止匹配模式的 Agent

    // Shell 访问
    ShellExec(String),        // 可以执行匹配模式的 shell 命令

    // OFP 网络
    OfpDiscover,              // 可以发现远程对等节点
    OfpConnect(String),       // 可以连接到特定对等节点
    OfpAdvertise,             // 可以向对等节点广播
}
```

### 能力继承验证

`validate_capability_inheritance()` 防止 Agent 生成子 Agent 时的权限提升。子 Agent 永远不能获得其父 Agent 未持有的能力。这在授予任何能力之前的生成时强制执行。

### 清单声明

```toml
[capabilities]
tools = ["file_read", "file_list", "web_fetch"]
memory_read = ["*"]
memory_write = ["self.*"]
network = ["api.anthropic.com"]
shell = []
agent_spawn = false
agent_message = ["coder", "researcher"]
agent_kill = []
ofp_discover = false
ofp_connect = []
```

### 实施流程

```
工具调用请求
    |
    v
CapabilityManager.check(agent_id, ToolInvoke("file_read"))
    |
    +-- 已授予 --> 验证路径（遍历检查）--> 执行工具
    |
    +-- 被拒绝 --> 向 LLM 返回"权限被拒绝"错误
```

`CapabilityManager` 使用 `DashMap<AgentId, Vec<Capability>>` 实现无锁并发访问。能力在生成时授予（经过继承验证后），在终止时撤销。

工具运行器还通过在将工具列表传递给 LLM 之前对其进行过滤来强制执行能力。如果 LLM 幻觉出 Agent 授权列表之外的工具名称，工具运行器会以权限错误拒绝它。

---

## 安全加固

OpenFang 实现了 16 个安全系统，组织为关键修复和最先进的防御措施：

### 路径遍历防护

WASM 主机函数中的 `safe_resolve_path()` 和 `safe_resolve_parent()` 可防止目录遍历攻击。`tool_runner.rs`（`validate_path`）中的路径验证保护文件工具。能力检查在路径解析之前运行（先拒绝，后验证）。

### 子进程隔离

`subprocess_sandbox.rs` 为 Python/Node 技能运行时提供安全的执行环境。所有子进程调用使用 `cmd.env_clear()`，后跟选择性环境变量注入，防止密钥泄露。

### SSRF 防护

`is_ssrf_target()` 和 `is_private_ip()` 阻止对私有 IP 和云元数据端点（169.254.169.254 等）的请求。检查 DNS 解析以防止 DNS 重绑定攻击。应用于 `host_net_fetch` 和 `web_fetch.rs`。

### WASM 双计量

WASM 沙箱同时使用 Wasmtime 燃料计量（指令计数）和纪元中断（通过看门狗线程的挂钟超时）。这可以防止 CPU 密集型和耗时型的失控模块。

### Merkle 审计追踪

`audit.rs` 实现 Merkle 哈希链，其中每个审计条目包含前一个条目的哈希。这为所有 Agent 操作提供了防篡改日志。

### 信息流污点追踪

`taint.rs`（`openfang-types`）实现污点标签和污点集。来自外部源的数据携带污点标签，这些标签通过操作传播，从而实现信息流分析。

### Ed25519 清单签名

`manifest_signing.rs` 为 Agent 清单提供 Ed25519 数字签名。确保清单的完整性和真实性。

### OFP HMAC-SHA256 双向认证

线路协议认证在双方握手时使用 `hmac_sign(secret, nonce + node_id)`。随机数防止重放攻击。通过 `subtle` crate 进行常量时间验证可防止时序攻击。

### 安全头中间件

所有 API 响应都包含 CSP、X-Frame-Options、X-Content-Type-Options、X-XSS-Protection、Referrer-Policy 和 Permissions-Policy 头。

### GCRA 限流器

具有成本感知令牌桶的通用信元速率算法。基于每个 IP 的追踪，带有过期条目清理。可配置突发和持续速率。

### 健康端点信息脱敏

公共健康端点（`/api/health`）返回最少状态信息。详细健康信息（`/api/health/detail`）需要认证，并显示数据库统计、Agent 计数和子系统状态。

### 提示注入扫描器

技能 crate 中的 `scan_prompt_content()` 检测技能内容中的覆盖尝试、数据外泄模式和 shell 引用。应用于所有捆绑和已安装的技能，以及 SKILL.md 自动转换。

### 密钥零化

所有 LLM 驱动 API 密钥字段使用 `zeroize` crate 的 `Zeroizing<String>`。当驱动被释放时，密钥会自动从内存中擦除。配置结构体的 `Debug` 实现会脱敏密钥字段。

### 仅本地回退

当未配置 API 密钥时，系统回退到仅本地模式，防止未经认证的端点意外暴露。

### 循环防护和会话修复

见上文 [Agent 循环稳定性](#agent-循环稳定性)。

### 安全依赖项

`sha2`、`hmac`、`hex`、`subtle`、`ed25519-dalek`、`rand`、`zeroize`、`governor`

---

## 通道系统

通道系统（`openfang-channels`）提供 40 个用于消息平台集成的适配器。

### 适配器列表

| 批次 | 通道 |
|------|------|
| **首批 (15)** | Telegram, Discord, Slack, WhatsApp, Signal, Matrix, Email, SMS, Webhook, Teams, Mattermost, IRC, Google Chat, Twitch, Rocket.Chat |
| **第二批 (8)** | Zulip, XMPP, LINE, Viber, Messenger, Reddit, Mastodon, Bluesky |
| **第三批 (8)** | Feishu, Revolt, Nextcloud, Guilded, Keybase, Threema, Nostr, Webex |
| **第四批 (9)** | Pumble, Flock, Twist, Mumble, DingTalk, Discourse, Gitter, Ntfy, Gotify, LinkedIn |

### 通道特性

- **通道覆盖**：每个通道的配置可覆盖模型、系统提示、私信策略、群组策略、限流、线程和输出格式。
- **私信/群组策略**：`DmPolicy` 和 `GroupPolicy` 枚举强制规定谁可以在私信与群组聊天中与 Agent 交互。
- **格式化器**：`formatter.rs` 将 Markdown 转换为平台特定格式（TelegramHTML、SlackMrkdwn、PlainText）。
- **限流器**：`ChannelRateLimiter` 通过基于每个用户的 DashMap 追踪防止消息洪泛。
- **线程**：`send_in_thread()` trait 方法适用于支持线程对话的平台。
- **聊天命令**：`/models`、`/providers`、`/new`、`/compact`、`/model`、`/stop`、`/usage`、`/think` 由 `ChannelBridgeHandle` 处理。

---

## 技能系统

技能系统（`openfang-skills`）提供 60 个捆绑技能，并支持外部技能安装。

### 技能类型

- **Python**：在子进程沙箱中执行的 Python 脚本。
- **Node.js**：Node.js 脚本（OpenClaw 兼容性）。
- **WASM**：在 WASM 沙箱中执行的 WebAssembly 模块。
- **仅提示词**：无需代码执行，将上下文注入 LLM 系统提示的技能。

### 捆绑技能 (60)

通过 `bundled.rs` 中的 `include_str!()` 编译到二进制文件中。分三个层级：

- **第一层 (8)**：github、docker、web-search、code-reviewer、sql-analyst、git-expert、sysadmin、writing-coach
- **第二层 (6)**：kubernetes、terraform、aws、jira、data-analyst、api-tester
- **第三层 (6)**：pdf-reader、slack-tools、notion、sentry、mongodb、regex-expert
- **加上扩展阶段添加的 40 个额外技能**

### 安全流水线

所有技能在激活前都经过安全流水线：

1. **SHA256 验证**（`SkillVerifier`）：确保技能内容与其声明的哈希匹配。
2. **提示注入扫描**（`scan_prompt_content()`）：检测技能提示和描述中的恶意模式。
3. **信任边界标记**：技能注入的系统提示上下文用信任边界标记包裹。
4. **子进程 env_clear()**：技能代码执行使用环境隔离。

### 生态系统桥接

- **FangHub**：原生 OpenFang 市场（`FangHubClient`）。
- **ClawHub**：跨生态系统兼容性（`ClawHubClient` 连接到 clawhub.ai）。
- **SKILL.md 解析器**：自动将 OpenClaw SKILL.md 格式（YAML 前置元数据 + Markdown 正文）转换为 `skill.toml`。
- **工具兼容**：`tool_compat.rs` 中包含 21 个 OpenClaw 到 OpenFang 的工具名称映射。

---

## MCP 与 A2A 协议

### 模型上下文协议 (MCP)

OpenFang 同时实现了 MCP 客户端和服务器：

- **MCP 客户端**（`mcp.rs`）：基于 stdio 或 SSE 传输的 JSON-RPC 2.0。连接到外部 MCP 服务器。工具被命名空间化为 `mcp_{server}_{tool}` 以防止冲突。在 `start_background_agents()` 中进行后台连接。
- **MCP 服务器**（`mcp_server.rs`）：通过 MCP 协议公开 OpenFang 的 23 个内置工具。使外部工具能够将 OpenFang 用作工具提供商。
- **配置**：`KernelConfig.mcp_servers`（`McpServerConfigEntry` 的 Vec，包含名称、命令、参数、环境变量、传输方式）。
- **API**：`/api/mcp/servers` 返回已配置和已连接的服务器及其工具列表。

### Agent 间通信协议 (A2A)

Google 的 A2A 协议，用于跨系统 Agent 通信：

- **A2A 服务器**（`a2a.rs`）：在 `/.well-known/agent.json` 发布 `AgentCard`。处理任务生命周期（发送、获取、取消）。
- **A2A 客户端**（`a2a.rs`）：发现并与远程兼容 A2A 的 Agent 通信。
- **端点**：`/.well-known/agent.json`、`/a2a/agents`、`/a2a/tasks/send`、`/a2a/tasks/{id}`、`/a2a/tasks/{id}/cancel`。
- **配置**：`KernelConfig.a2a`（可选的 `A2aConfig`）。

---

## 线路协议 (OFP)

OpenFang 协议（OFP）支持跨机器的点对点 Agent 通信。

### 架构

```
机器 A                            机器 B
+-----------+                      +-----------+
| PeerNode  | ---TCP (JSON)------> | PeerNode  |
| port 4200 | <---TCP (JSON)------ | port 4200 |
+-----------+                      +-----------+
| PeerRegistry |                   | PeerRegistry |
| - 已知对等节点 |                  | - 已知对等节点 |
| - 远程 Agent  |                  | - 远程 Agent  |
+---------------+                  +---------------+
```

### HMAC-SHA256 双向认证

在交换任何协议消息之前，双方对等节点进行认证：

1. 发起方发送 `{nonce, node_id, hmac_sign(shared_secret, nonce + node_id)}`。
2. 响应方使用常量时间比较验证 HMAC（`subtle` crate）。
3. 响应方发送自己的 `{nonce, node_id, hmac}` 挑战。
4. 发起方验证。
5. 双方成功后，连接建立。

通过 `config.toml` 中的 `PeerConfig.shared_secret`（必需）和 `NetworkConfig.shared_secret` 配置。

### 协议消息

所有消息均为 JSON 帧（基于 TCP 的换行符分隔 JSON）：

```
WireMessage {
    id: UUID,
    sender: PeerId,
    payload: WireRequest | WireResponse
}
```

**请求类型：**
- `Discover` -- 请求对等节点信息和 Agent 列表
- `Advertise` -- 向对等节点宣布本地 Agent
- `RouteMessage` -- 向远程 Agent 发送消息
- `Ping` -- 心跳保持

**响应类型：**
- `DiscoverResponse` -- 对等节点信息和 Agent 列表
- `RouteResponse` -- Agent 对路由消息的响应
- `Pong` -- 心跳保持响应

### PeerRegistry

追踪所有已知对等节点及其广播的 Agent：

```rust
pub struct PeerEntry {
    pub id: PeerId,
    pub addr: SocketAddr,
    pub agents: Vec<RemoteAgent>,
    pub last_seen: Instant,
}

pub struct RemoteAgent {
    pub agent_id: String,
    pub name: String,
    pub description: String,
    pub tags: Vec<String>,
}
```

### 能力门控

OFP 操作需要特定能力：
- `OfpDiscover` -- 发送发现请求所需
- `OfpConnect(addr)` -- 连接到特定对等节点所需
- `OfpAdvertise` -- 向对等节点广播 Agent 所需

---

## 桌面应用程序

桌面应用程序（`openfang-desktop`）将完整的 OpenFang 栈包装在原生 Tauri 2.0 应用程序中。

### 架构

```
+-------------------------------------------+
| Tauri 2.0 Shell                           |
| +---------------------------------------+ |
| | WebView (WebKit/WebView2)             | |
| | -> http://127.0.0.1:{random_port}     | |
| +---------------------------------------+ |
| +---------------------------------------+ |
| | 系统托盘                               | |
| | 显示 | 浏览器 | 状态 | 退出             | |
| +---------------------------------------+ |
| +---------------------------------------+ |
| | 后台线程                               | |
| | +- 自有 Tokio 运行时                   | |
| |    +- OpenFangKernel (进程内)          | |
| |    +- Axum Server (build_router())    | |
| |    +- ServerHandle { port, shutdown } | |
| +---------------------------------------+ |
+-------------------------------------------+
```

### 特性

- **进程内内核**：无需单独的守护进程。内核在应用程序进程内启动。
- **随机端口**：避免端口冲突。端口通过 IPC 命令 `get_port` 通信。
- **系统托盘**：显示窗口、在浏览器中打开、状态指示器、退出。双击显示。
- **单实例**：`tauri-plugin-single-instance` 防止多个应用程序实例。
- **通知**：`tauri-plugin-notification` 用于桌面提醒。
- **隐藏到托盘**：关闭窗口时隐藏到托盘而非退出（桌面平台）。
- **移动端就绪**：`#[cfg(desktop)]` 保护托盘和单实例；`#[cfg_attr(mobile, tauri::mobile_entry_point)]`。

---

## 子系统关系图

```
+-------------------------------------------------------------------+
|                         openfang-cli                                |
|  [init] [start] [agent] [workflow] [trigger] [skill] [channel]     |
|  [migrate] [config] [chat] [status] [doctor] [mcp]                 |
+-------------------------------------------------------------------+
         |                    |
         | (HTTP/守护进程)     | (进程内)
         v                    v
+-------------------------------------------------------------------+
|                         openfang-api                                |
|  +-------------+  +----------+  +--------+  +------------------+   |
|  | REST 路由   |  | WS 聊天  |  | SSE    |  | OpenAI /v1/      |   |
|  | (76 端点)   |  +----------+  +--------+  +------------------+   |
|  +-------------+  +------------------+  +-----------------------+   |
|  | 认证+RBAC   |  | 安全头           |  | GCRA 限流器          |   |
|  +-------------+  +------------------+  +-----------------------+   |
|  +---------------------+  +------------------------------------+   |
|  | A2A 端点            |  | 健康端点信息脱敏                    |   |
|  +---------------------+  +------------------------------------+   |
+-------------------------------------------------------------------+
         |
         v
+-------------------------------------------------------------------+
|                       openfang-kernel                               |
|  +----------------+  +------------------+  +-------------------+   |
|  | AgentRegistry  |  | AgentScheduler   |  | CapabilityManager |   |
|  | (DashMap)      |  | (配额+计量)      |  | (DashMap+继承)    |   |
|  +----------------+  +------------------+  +-------------------+   |
|  +----------------+  +------------------+  +-------------------+   |
|  | EventBus       |  | Supervisor       |  | AuthManager       |   |
|  | (广播)         |  | (健康监控)       |  | (RBAC 多用户)     |   |
|  +----------------+  +------------------+  +-------------------+   |
|  +----------------+  +------------------+  +-------------------+   |
|  | WorkflowEngine |  | TriggerEngine    |  | BackgroundExec    |   |
|  | (流水线)       |  | (事件模式)       |  | (连续/定时)       |   |
|  +----------------+  +------------------+  +-------------------+   |
|  +----------------+  +------------------+  +-------------------+   |
|  | ModelCatalog   |  | MeteringEngine   |  | ModelRouter       |   |
|  | (51 模型)      |  | (成本追踪)       |  | (自动选择)        |   |
|  +----------------+  +------------------+  +-------------------+   |
|  +----------------+  +------------------+  +-------------------+   |
|  | HeartbeatMon   |  | SetupWizard      |  | SkillRegistry     |   |
|  | (Agent 健康)   |  | (自然语言设置)   |  | (60 捆绑)         |   |
|  +----------------+  +------------------+  +-------------------+   |
|  +----------------+  +------------------+                          |
|  | MCP 连接       |  | WebToolsContext  |                          |
|  | (stdio/SSE)   |  | (搜索+抓取)      |                          |
|  +----------------+  +------------------+                          |
+-------------------------------------------------------------------+
         |
    +----+-------------------+------------------+---------+
    |                        |                   |         |
    v                        v                   v         v
+------------------+  +--------------+  +--------+  +-----------+
| openfang-runtime |  | openfang-    |  | open-  |  | openfang- |
|                  |  | channels     |  | fang-  |  | skills    |
|                  |  |              |  | wire   |  |           |
| +------------+   |  | +----------+|  |        |  | +-------+ |
| | Agent 循环 |   |  | | 40 个通道 ||  | +----+ |  | |60 捆绑| |
| | +循环防护  |   |  | | 适配器   ||  | |OFP | |  | |技能   | |
| | +会话修复  |   |  | +----------+|  | |HMAC| |  | +-------+ |
| +------------+   |  | +----------+|  | +----+ |  | +-------+ |
| +------------+   |  | |格式化器   ||  | +----+ |  | |FangHub| |
| | 3 个 LLM 驱动|   |  | |限流器    ||  | |对等| |  | |ClawHub| |
| | (20 个提供商)|   |  | |私信/群组 ||  | |节点 | |  | +-------+ |
| +------------+   |  | +----------+|  | |注册表| |  | +-------+ |
| +------------+   |  | +----------+|  | +----+ |  | |验证   | |
| | 23 个工具   |   |  | |Agent路由 |               | |注入   | |
| +------------+   |  | +----------+|               | |扫描   | |
| +------------+   |  +--------------+              | +-------+ |
| | WASM 沙箱  |   |                                +-----------+
| | (双计量)   |   |
| +------------+   |
| +------------+   |
| | MCP 客户端 |   |
| | MCP 服务器 |   |
| +------------+   |
| +------------+   |
| | A2A 协议   |   |
| +------------+   |
| +------------+   |
| | 网页搜索   |   |  4 引擎：Tavily/Brave/Perplexity/DDG
| | 网页抓取   |   |  SSRF 保护 + TTL 缓存
| +------------+   |
| +------------+   |
| | 审计追踪   |   |  Merkle 哈希链
| | 压缩器     |   |  块感知会话压缩
| +------------+   |
| +------------+   |
| | KernelHandl|   |  (trait 定义于此，
| | (trait)    |   |   由内核实现)
| +------------+   |
+------------------+
         |
         v
+------------------+
| openfang-memory  |
| +------------+   |
| | KV 存储    |   |  每个 Agent + 共享命名空间
| +------------+   |
| +------------+   |
| | 语义搜索   |   |  向量嵌入 + 余弦相似度
| +------------+   |
| +------------+   |
| | 知识图谱   |   |  实体-关系图
| |            |   |
| +------------+   |
| +------------+   |
| | 会话       |   |  对话历史 + token 追踪
| +------------+   |
| +------------+   |
| | 任务板     |   |  用于协作的共享任务队列
| +------------+   |
| +------------+   |
| | 用量存储   |   |  token 计数、成本、模型用量
| +------------+   |
| +------------+   |
| | 规范化     |   |  跨通道会话内存
| | 会话       |   |
| +------------+   |
| +------------+   |
| | SQLite v5  |   |  Arc<Mutex<Connection>> + spawn_blocking
| +------------+   |
+------------------+
         |
         v
+------------------+
| openfang-types   |
| Agent、能力      |
| 事件、内存       |
| 消息、工具       |
| 配置、错误       |
| 污点、签名       |
| 模型目录         |
| MCP/A2A 配置     |
| Web 配置         |
+------------------+
```