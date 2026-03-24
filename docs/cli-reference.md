# OpenFang CLI 参考手册

`openfang`的完整命令行参考，这是OpenFang Agent操作系统的CLI工具。

## 概述

`openfang`二进制文件是管理OpenFang Agent操作系统的主要界面。它支持两种运行模式：

- **守护进程模式**——当守护进程正在运行时（`openfang start`），CLI命令通过HTTP与其通信。这是生产环境中推荐使用的模式。
- **进程内模式**——当未检测到守护进程时，支持此模式的命令将启动一个临时的进程内内核。在此模式下生成的Agent不会被持久化，当进程退出时会丢失。

运行不带子命令的`openfang`将启动基于ratatui构建的交互式TUI（终端用户界面），在终端中提供完整的仪表盘体验。

## 安装

### 从源码安装（cargo）

```bash
cargo install --path crates/openfang-cli
```

### 从工作区构建

```bash
cargo build --release -p openfang-cli
# 二进制文件：target/release/openfang （Windows系统为 openfang.exe）
```

### Docker

```bash
docker run -it openfang/openfang:latest
```

### Shell安装脚本

```bash
curl -fsSL https://get.openfang.ai | sh
```

## 全局选项

这些选项适用于所有命令。

| 选项 | 描述 |
|---|---|
| `--config <路径>` | 指定自定义配置文件路径。覆盖默认的 `~/.openfang/config.toml`。 |
| `--help` | 打印任何命令或子命令的帮助信息。 |
| `--version` | 打印 `openfang` 二进制文件的版本。 |

**环境变量：**

| 变量 | 描述 |
|---|---|
| `RUST_LOG` | 控制日志详细程度（例如 `info`、`debug`、`openfang_kernel=trace`）。 |
| `OPENFANG_AGENTS_DIR` | 覆盖Agent模板目录。 |
| `EDITOR` / `VISUAL` | `openfang config edit` 命令使用的编辑器。回退到 `notepad`（Windows）或 `vi`（Unix）。 |

---

## 命令参考

### openfang （无子命令）

启动交互式TUI仪表盘。

```
openfang [--config <路径>]
```

TUI提供一个全屏终端界面，包含Agent、聊天、工作流、渠道、技能、设置等多个面板。追踪输出会被重定向到 `~/.openfang/tui.log` 以避免破坏终端显示。

按 `Ctrl+C` 退出。再次按 `Ctrl+C` 将强制退出进程。

---

### openfang init

初始化OpenFang工作区。创建 `~/.openfang/` 目录及其子目录（`data/`、`agents/`）和一个默认的 `config.toml` 文件。

```
openfang init [--quick]
```

**选项：**

| 选项 | 描述 |
|---|---|
| `--quick` | 跳过交互式提示。自动检测最佳可用的LLM提供商并立即写入配置。适用于CI/脚本环境。 |

**行为：**

- 不使用 `--quick`：启动一个交互式的5步引导向导（ratatui TUI），引导用户选择提供商、配置API密钥，并可选择启动守护进程。
- 使用 `--quick`：通过按优先级顺序检查环境变量来自动检测提供商：Groq、Gemini、DeepSeek、Anthropic、OpenAI、OpenRouter。如果未找到任何提供商，则回退到Groq。
- 在Unix系统上，文件权限限制为仅所有者可读写（文件为 `0600`，目录为 `0700`）。

**示例：**

```bash
# 交互式设置
openfang init

# 非交互式（CI/脚本）
export GROQ_API_KEY="gsk_..."
openfang init --quick
```

---

### openfang start

启动OpenFang守护进程（内核 + API服务器）。

```
openfang start [--config <路径>]
```

**行为：**

- 检查守护进程是否已在运行；如果是则退出并显示错误。
- 启动OpenFang内核（加载配置、初始化SQLite数据库、加载Agent、连接MCP服务器、启动后台任务）。
- 在 `config.toml` 中指定的地址上启动HTTP API服务器（默认：`127.0.0.1:4200`）。
- 将 `daemon.json` 写入 `~/.openfang/`，以便其他CLI命令可以发现正在运行的守护进程。
- 阻塞直到通过 `Ctrl+C` 中断。

**输出：**

```
  OpenFang Agent OS v0.1.0

  正在启动守护进程...

  [ok] 内核已启动 (groq/llama-3.3-70b-versatile)
  [ok] 50 个模型可用
  [ok] 已加载 3 个 Agent

  API:        http://127.0.0.1:4200
  仪表盘:     http://127.0.0.1:4200/
  提供商:     groq
  模型:       llama-3.3-70b-versatile

  提示：在浏览器中打开仪表盘，或运行 `openfang chat`
  提示：按 Ctrl+C 停止守护进程
```

**示例：**

```bash
# 使用默认配置启动
openfang start

# 使用自定义配置启动
openfang start --config /path/to/config.toml
```

---

### openfang status

显示当前内核/守护进程的状态。

```
openfang status [--json]
```

**选项：**

| 选项 | 描述 |
|---|---|
| `--json` | 输出机器可读的JSON格式，适用于脚本。 |

**行为：**

- 如果守护进程正在运行：查询 `GET /api/status` 并显示Agent数量、提供商、模型、运行时间、API URL、数据目录，并列出活动Agent。
- 如果没有守护进程在运行：启动一个进程内内核并显示持久化状态。同时显示警告信息，提示守护进程未运行。

**示例：**

```bash
openfang status

openfang status --json | jq '.agent_count'
```

---

### openfang doctor

对OpenFang安装进行诊断检查。

```
openfang doctor [--json] [--repair]
```

**选项：**

| 选项 | 描述 |
|---|---|
| `--json` | 将结果输出为JSON格式，适用于脚本。 |
| `--repair` | 尝试自动修复问题（创建缺失目录、配置文件，删除过时文件）。每次修复前会提示确认。 |

**执行的检查项：**

1. **OpenFang目录** —— `~/.openfang/` 是否存在
2. **.env文件** —— 是否存在且权限正确（Unix上为0600）
3. **配置TOML语法** —— `config.toml` 是否能被无错误地解析
4. **守护进程状态** —— 守护进程是否正在运行
5. **端口4200可用性** —— 如果守护进程未运行，检查端口是否空闲
6. **过时的daemon.json** —— 从崩溃的守护进程中遗留的 `daemon.json`
7. **数据库文件** —— SQLite魔数验证
8. **磁盘空间** —— 如果可用空间少于100MB则发出警告（仅Unix）
9. **Agent清单** —— 验证 `~/.openfang/agents/` 中的所有 `.toml` 文件
10. **LLM提供商密钥** —— 检查10个提供商的env变量（Groq、OpenRouter、Anthropic、OpenAI、DeepSeek、Gemini、Google、Together、Mistral、Fireworks），并进行实时验证（检测401/403错误）
11. **渠道令牌** —— Telegram、Discord、Slack令牌的格式验证
12. **配置一致性** —— 检查配置中引用的 `api_key_env` 是否与实际环境变量匹配
13. **Rust工具链** —— `rustc --version`

**示例：**

```bash
openfang doctor

openfang doctor --repair

openfang doctor --json
```

---

### openfang dashboard

在默认浏览器中打开Web仪表盘。

```
openfang dashboard
```

**行为：**

- 需要守护进程正在运行。
- 在系统浏览器中打开守护进程的URL（例如 `http://127.0.0.1:4200/`）。
- 将URL复制到系统剪贴板（Windows上使用PowerShell，macOS上使用 `pbcopy`，Linux上使用 `xclip`/`xsel`）。

**示例：**

```bash
openfang dashboard
```

---

### openfang completion

生成Shell补全脚本。

```
openfang completion <SHELL>
```

**参数：**

| 参数 | 描述 |
|---|---|
| `<SHELL>` | 目标Shell。可选值：`bash`、`zsh`、`fish`、`elvish`、`powershell`。 |

**示例：**

```bash
# Bash
openfang completion bash > ~/.bash_completion.d/openfang

# Zsh
openfang completion zsh > ~/.zfunc/_openfang

# Fish
openfang completion fish > ~/.config/fish/completions/openfang.fish

# PowerShell
openfang completion powershell > openfang.ps1
```

---

## Agent 命令

### openfang agent new

从内置模板生成一个Agent。

```
openfang agent new [<模板名称>]
```

**参数：**

| 参数 | 描述 |
|---|---|
| `<模板名称>` | 模板名称（例如 `coder`、`assistant`、`researcher`）。如果省略，会显示一个交互式选择器，列出所有可用模板。 |

**行为：**

- 模板查找位置：仓库的 `agents/` 目录（开发构建）、`~/.openfang/agents/`（已安装的）、以及 `OPENFANG_AGENTS_DIR`（环境变量覆盖）。
- 每个模板是一个包含 `agent.toml` 清单文件的目录。
- 在守护进程模式下：发送 `POST /api/agents` 请求，包含清单。Agent会被持久化。
- 在独立模式下：启动一个进程内内核。Agent是临时的。

**示例：**

```bash
# 交互式选择器
openfang agent new

# 按名称生成
openfang agent new coder

# 生成assistant模板
openfang agent new assistant
```

---

### openfang agent spawn

从自定义清单文件生成一个Agent。

```
openfang agent spawn <清单文件>
```

**参数：**

| 参数 | 描述 |
|---|---|
| `<清单文件>` | Agent清单TOML文件的路径。 |

**行为：**

- 读取并解析TOML清单文件。
- 在守护进程模式下：将原始TOML发送到 `POST /api/agents`。
- 在独立模式下：启动一个进程内内核并在本地生成Agent。

**示例：**

```bash
openfang agent spawn ./my-agent/agent.toml
```

---

### openfang agent list

列出所有正在运行的Agent。

```
openfang agent list [--json]
```

**选项：**

| 选项 | 描述 |
|---|---|
| `--json` | 输出为JSON数组，适用于脚本。 |

**输出列：** ID、名称、状态、提供商、模型（守护进程模式） 或 ID、名称、状态、创建时间（进程内模式）。

**示例：**

```bash
openfang agent list

openfang agent list --json | jq '.[].name'
```

---

### openfang agent chat

与特定Agent开始交互式聊天会话。

```
openfang agent chat <AGENT_ID>
```

**参数：**

| 参数 | 描述 |
|---|---|
| `<AGENT_ID>` | Agent的UUID。从 `openfang agent list` 获取。 |

**行为：**

- 打开一个REPL风格的聊天循环。
- 在 `you>` 提示符下输入消息。
- Agent的响应显示在 `agent>` 提示符下，后跟令牌使用量和迭代次数。
- 输入 `exit`、`quit` 或按 `Ctrl+C` 结束会话。

**示例：**

```bash
openfang agent chat a1b2c3d4-e5f6-7890-abcd-ef1234567890
```

---

### openfang agent kill

终止一个正在运行的Agent。

```
openfang agent kill <AGENT_ID>
```

**参数：**

| 参数 | 描述 |
|---|---|
| `<AGENT_ID>` | 要终止的Agent的UUID。 |

**示例：**

```bash
openfang agent kill a1b2c3d4-e5f6-7890-abcd-ef1234567890
```

---

## 工作流命令

所有工作流命令都需要守护进程正在运行。

### openfang workflow list

列出所有已注册的工作流。

```
openfang workflow list
```

**输出列：** ID、名称、步骤数、创建时间。

---

### openfang workflow create

从JSON定义文件创建工作流。

```
openfang workflow create <文件>
```

**参数：**

| 参数 | 描述 |
|---|---|
| `<文件>` | 描述工作流步骤的JSON文件路径。 |

**示例：**

```bash
openfang workflow create ./my-workflow.json
```

---

### openfang workflow run

通过ID执行工作流。

```
openfang workflow run <工作流_ID> <输入>
```

**参数：**

| 参数 | 描述 |
|---|---|
| `<工作流_ID>` | 工作流的UUID。从 `openfang workflow list` 获取。 |
| `<输入>` | 传递给工作流的输入文本。 |

**示例：**

```bash
openfang workflow run abc123 "分析这段代码的安全问题"
```

---

## 触发器命令

所有触发器命令都需要守护进程正在运行。

### openfang trigger list

列出所有事件触发器。

```
openfang trigger list [--agent-id <ID>]
```

**选项：**

| 选项 | 描述 |
|---|---|
| `--agent-id <ID>` | 按所属Agent的UUID筛选触发器。 |

**输出列：** 触发器ID、Agent ID、是否启用、触发次数、模式。

---

### openfang trigger create

为Agent创建事件触发器。

```
openfang trigger create <AGENT_ID> <模式_JSON> [--prompt <模板>] [--max-fires <次数>]
```

**参数：**

| 参数 | 描述 |
|---|---|
| `<AGENT_ID>` | 拥有该触发器的Agent的UUID。 |
| `<模式_JSON>` | 作为JSON字符串的触发器模式。 |

**选项：**

| 选项 | 默认值 | 描述 |
|---|---|---|
| `--prompt <模板>` | `"事件: {{event}}"` | 提示模板。使用 `{{event}}` 作为事件数据的占位符。 |
| `--max-fires <次数>` | `0`（无限制） | 触发器触发的最大次数。 |

**模式示例：**

```bash
# 在任何生命周期事件上触发
openfang trigger create <AGENT_ID> '{"lifecycle":{}}'

# 当特定Agent被生成时触发
openfang trigger create <AGENT_ID> '{"agent_spawned":{"name_pattern":"*"}}'

# 在Agent终止时触发
openfang trigger create <AGENT_ID> '{"agent_terminated":{}}'

# 在所有事件上触发（限制触发10次）
openfang trigger create <AGENT_ID> '{"all":{}}' --max-fires 10
```

---

### openfang trigger delete

通过ID删除触发器。

```
openfang trigger delete <触发器_ID>
```

**参数：**

| 参数 | 描述 |
|---|---|
| `<触发器_ID>` | 要删除的触发器的UUID。 |

---

## 技能命令

### openfang skill list

列出所有已安装的技能。

```
openfang skill list
```

**输出列：** 名称、版本、工具、描述。

从 `~/.openfang/skills/` 以及编译到二进制文件中的内置技能加载。

---

### openfang skill install

从本地目录、git URL或FangHub市场安装技能。

```
openfang skill install <来源>
```

**参数：**

| 参数 | 描述 |
|---|---|
| `<来源>` | 技能名称（FangHub）、本地目录路径或git URL。 |

**行为：**

- **本地目录：** 在目录中查找 `skill.toml`。如果未找到，则检查OpenClaw格式的技能（带有YAML前置元数据的SKILL.md）并自动转换。
- **远程（FangHub）：** 从FangHub市场获取并安装。技能会经过SHA256验证和提示注入扫描。

**示例：**

```bash
# 从本地目录安装
openfang skill install ./my-skill/

# 从FangHub安装
openfang skill install web-search

# 安装OpenClaw格式的技能
openfang skill install ./openclaw-skill/
```

---

### openfang skill remove

移除已安装的技能。

```
openfang skill remove <名称>
```

**参数：**

| 参数 | 描述 |
|---|---|
| `<名称>` | 要移除的技能名称。 |

**示例：**

```bash
openfang skill remove web-search
```

---

### openfang skill search

在FangHub市场搜索技能。

```
openfang skill search <查询>
```

**参数：**

| 参数 | 描述 |
|---|---|
| `<查询>` | 搜索查询字符串。 |

**示例：**

```bash
openfang skill search "docker kubernetes"
```

---

### openfang skill create

交互式地搭建一个新的技能项目。

```
openfang skill create
```

**行为：**

提示输入：
- 技能名称
- 描述
- 运行时（`python`、`node` 或 `wasm`；默认为 `python`）

在 `~/.openfang/skills/<名称>/` 下创建目录，包含：
- `skill.toml` —— 清单文件
- `src/main.py`（或 `src/index.js`） —— 包含样板代码的入口点

**示例：**

```bash
openfang skill create
# 技能名称：my-tool
# 描述：自定义分析工具
# 运行时 (python/node/wasm) [python]: python
```

---

## 渠道命令

### openfang channel list

列出已配置的渠道及其状态。

```
openfang channel list
```

**输出列：** 渠道、环境变量、状态。

检查 `config.toml` 中的渠道配置部分和环境变量中所需的令牌。状态为：`就绪`、`缺少环境变量`、`未配置`。

**检查的渠道：** webchat、telegram、discord、slack、whatsapp、signal、matrix、email。

---

### openfang channel setup

渠道集成的交互式设置向导。

```
openfang channel setup [<渠道>]
```

**参数：**

| 参数 | 描述 |
|---|---|
| `<渠道>` | 渠道名称。如果省略，会显示一个交互式选择器。 |

**支持的渠道：** `telegram`、`discord`、`slack`、`whatsapp`、`email`、`signal`、`matrix`。

每个向导：
1. 显示获取凭证的分步说明。
2. 提示输入令牌/凭证。
3. 将令牌保存到 `~/.openfang/.env`，权限设置为仅所有者可读写。
4. 将渠道配置块附加到 `config.toml`（提示确认）。
5. 如果守护进程正在运行，警告需要重启。

**示例：**

```bash
# 交互式选择器
openfang channel setup

# 直接设置
openfang channel setup telegram
openfang channel setup discord
openfang channel setup slack
```

---

### openfang channel test

通过已配置的渠道发送测试消息。

```
openfang channel test <渠道>
```

**参数：**

| 参数 | 描述 |
|---|---|
| `<渠道>` | 要测试的渠道名称。 |

需要守护进程正在运行。发送 `POST /api/channels/<渠道>/test` 请求。

**示例：**

```bash
openfang channel test telegram
```

---

### openfang channel enable

启用渠道集成。

```
openfang channel enable <渠道>
```

**参数：**

| 参数 | 描述 |
|---|---|
| `<渠道>` | 要启用的渠道名称。 |

在守护进程模式下：发送 `POST /api/channels/<渠道>/enable`。如果没有守护进程：打印提示，说明更改将在下次启动时生效。

---

### openfang channel disable

禁用渠道而不移除其配置。

```
openfang channel disable <渠道>
```

**参数：**

| 参数 | 描述 |
|---|---|
| `<渠道>` | 要禁用的渠道名称。 |

在守护进程模式下：发送 `POST /api/channels/<渠道>/disable`。如果没有守护进程：打印提示，建议编辑 `config.toml`。

---

## 配置命令

### openfang config show

显示当前配置文件的内容。

```
openfang config show
```

打印 `~/.openfang/config.toml` 的内容，文件路径作为头部注释显示。

---

### openfang config edit

在编辑器中打开配置文件。

```
openfang config edit
```

使用 `$EDITOR`，然后是 `$VISUAL`，最后回退到 `notepad`（Windows）或 `vi`（Unix）。

---

### openfang config get

通过点分隔的键路径获取单个配置值。

```
openfang config get <键>
```

**参数：**

| 参数 | 描述 |
|---|---|
| `<键>` | TOML结构中的点分隔键路径。 |

**示例：**

```bash
openfang config get default_model.provider
# groq

openfang config get api_listen
# 127.0.0.1:4200

openfang config get memory.decay_rate
# 0.05
```

---

### openfang config set

通过点分隔的键路径设置配置值。

```
openfang config set <键> <值>
```

**参数：**

| 参数 | 描述 |
|---|---|
| `<键>` | 点分隔的键路径。 |
| `<值>` | 新值。类型从现有值推断（整数、浮点数、布尔值或字符串）。 |

**警告：** 此命令会重新序列化TOML文件，这会删除所有注释。

**示例：**

```bash
openfang config set default_model.provider anthropic
openfang config set default_model.model claude-sonnet-4-20250514
openfang config set api_listen "0.0.0.0:4200"
```

---

### openfang config set-key

将LLM提供商的API密钥保存到 `~/.openfang/.env`。

```
openfang config set-key <提供商>
```

**参数：**

| 参数 | 描述 |
|---|---|
| `<提供商>` | 提供商名称（例如 `groq`、`anthropic`、`openai`、`gemini`、`deepseek`、`openrouter`、`together`、`mistral`、`fireworks`、`perplexity`、`cohere`、`xai`、`brave`、`tavily`）。 |

**行为：**

- 交互式提示输入API密钥。
- 保存到 `~/.openfang/.env`，格式为 `<提供商名称>_API_KEY=<值>`。
- 针对提供商的API运行实时验证测试。
- 在Unix系统上，文件权限限制为仅所有者可读写。

**示例：**

```bash
openfang config set-key groq
# 粘贴你的groq API密钥：gsk_...
# [ok] GROQ_API_KEY 已保存到 ~/.openfang/.env
# 正在测试密钥... OK
```

---

### openfang config delete-key

从 `~/.openfang/.env` 中移除API密钥。

```
openfang config delete-key <提供商>
```

**参数：**

| 参数 | 描述 |
|---|---|
| `<提供商>` | 提供商名称。 |

**示例：**

```bash
openfang config delete-key openai
```

---

### openfang config test-key

使用存储的API密钥测试提供商连接。

```
openfang config test-key <提供商>
```

**参数：**

| 参数 | 描述 |
|---|---|
| `<提供商>` | 提供商名称。 |

**行为：**

- 从环境变量中读取API密钥（从 `~/.openfang/.env` 加载）。
- 访问提供商的模型/健康检查端点。
- 报告 `OK`（密钥被接受）或 `失败 (401/403)`（密钥被拒绝）。
- 失败时以代码1退出。

**示例：**

```bash
openfang config test-key groq
# 正在测试groq (GROQ_API_KEY)... OK
```

---

## 快速聊天

### openfang chat

启动聊天会话的快速别名。

```
openfang chat [<Agent>]
```

**参数：**

| 参数 | 描述 |
|---|---|
| `<Agent>` | 可选的Agent名称或UUID。 |

**行为：**

- **守护进程模式：** 在正在运行的Agent中按名称或ID查找Agent。如果未指定Agent名称，则使用第一个可用的Agent。如果没有Agent存在，会建议运行 `openfang agent new`。
- **独立模式（无守护进程）：** 启动一个进程内内核并从模板自动生成一个Agent。首先搜索与给定名称匹配的Agent，然后回退到 `assistant`，最后回退到第一个可用的模板。

这是开始聊天的最简单方式——无论是否有守护进程都可以工作。

**示例：**

```bash
# 与默认Agent聊天
openfang chat

# 与指定名称的Agent聊天
openfang chat coder

# 与指定UUID的Agent聊天
openfang chat a1b2c3d4-e5f6-7890-abcd-ef1234567890
```

---

## 迁移

### openfang migrate

从其他Agent框架迁移配置和Agent。

```
openfang migrate --from <框架> [--source-dir <路径>] [--dry-run]
```

**选项：**

| 选项 | 描述 |
|---|---|
| `--from <框架>` | 源框架。可选值：`openclaw`、`langchain`、`autogpt`。 |
| `--source-dir <路径>` | 源工作区的路径。如果未设置，会自动检测（例如 `~/.openclaw`、`~/.langchain`、`~/Auto-GPT`）。 |
| `--dry-run` | 显示将要导入的内容，但不实际进行更改。 |

**行为：**

- 将源框架的Agent配置、YAML清单和设置转换为OpenFang格式。
- 将导入的数据保存到 `~/.openfang/`。
- 写入一个 `migration_report.md` 文件，总结导入的内容。

**示例：**

```bash
# 模拟从OpenClaw迁移（试运行）
openfang migrate --from openclaw --dry-run

# 从OpenClaw迁移（自动检测源）
openfang migrate --from openclaw

# 从LangChain迁移，指定源路径
openfang migrate --from langchain --source-dir /home/user/.langchain

# 从AutoGPT迁移
openfang migrate --from autogpt
```

---

## MCP服务器

### openfang mcp

通过stdio启动MCP（模型上下文协议）服务器。

```
openfang mcp
```

**行为：**

- 通过stdin/stdout上的JSON-RPC 2.0（带有Content-Length帧）将正在运行的OpenFang Agent暴露为MCP工具。
- 每个Agent变成一个可调用的工具，命名为 `openfang_agent_<名称>`（连字符替换为下划线）。
- 如果可用，通过HTTP连接到正在运行的守护进程；否则启动一个进程内内核。
- 协议版本：`2024-11-05`。
- 最大消息大小：10MB（安全限制）。

**支持的MCP方法：**

| 方法 | 描述 |
|---|---|
| `initialize` | 返回服务器能力和信息。 |
| `tools/list` | 列出所有可用的Agent工具。 |
| `tools/call` | 向Agent发送消息并返回响应。 |

**工具输入模式：**

每个Agent工具接受一个 `message`（字符串）参数。

**与Claude Desktop / 其他MCP客户端的集成：**

添加到您的MCP客户端配置中：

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

---

## 守护进程自动检测

CLI使用两步机制来检测正在运行的守护进程：

1. **读取 `daemon.json`：** 守护进程启动时，会写入 `~/.openfang/daemon.json`，包含监听地址（例如 `127.0.0.1:4200`）。CLI读取此文件以了解守护进程的位置。

2. **健康检查：** CLI向 `GET http://<监听地址>/api/health` 发送请求，超时时间为2秒。如果健康检查成功，则认为守护进程正在运行，CLI使用HTTP与其通信。

如果任何一步失败（没有 `daemon.json`、文件过时、健康检查超时），CLI会回退到进程内模式以运行支持该模式的命令。需要守护进程的命令（工作流、触发器、渠道测试/启用/禁用、仪表盘）将退出并显示错误和帮助信息。

**守护进程生命周期：**

```
openfang start          # 启动守护进程，写入 daemon.json
                        # 其他CLI实例检测到 daemon.json
openfang status         # 通过HTTP连接到守护进程
Ctrl+C                  # 守护进程关闭，daemon.json 被移除

openfang doctor --repair  # 清理崩溃后遗留的过时 daemon.json
```

---

## 环境文件

OpenFang在每次CLI调用时都会将 `~/.openfang/.env` 加载到进程环境中。系统环境变量优先于 `.env` 中的值。

`.env` 文件存储API密钥和密钥：

```bash
GROQ_API_KEY=gsk_...
ANTHROPIC_API_KEY=sk-ant-...
GEMINI_API_KEY=AIza...
TELEGRAM_BOT_TOKEN=123456:ABC-DEF...
```

使用 `config set-key` / `config delete-key` 命令管理密钥，而不是直接编辑文件，因为这些命令会强制执行正确的权限。

---

## 退出代码

| 代码 | 含义 |
|---|---|
| `0` | 成功。 |
| `1` | 一般错误（无效参数、操作失败、缺少守护进程、解析错误、生成失败）。 |
| `130` | 被第二次 `Ctrl+C` 中断（强制退出）。 |

---

## 示例

### 首次设置

```bash
# 1. 设置您的API密钥
export GROQ_API_KEY="gsk_your_key_here"

# 2. 初始化OpenFang
openfang init --quick

# 3. 启动守护进程
openfang start
```

### 日常使用

```bash
# 快速聊天（如果需要会自动生成Agent）
openfang chat

# 与特定Agent聊天
openfang chat coder

# 检查运行状态
openfang status

# 打开Web仪表盘
openfang dashboard
```

### Agent管理

```bash
# 从模板生成
openfang agent new assistant

# 从自定义清单生成
openfang agent spawn ./agents/custom-agent/agent.toml

# 列出正在运行的Agent
openfang agent list

# 通过UUID与Agent聊天
openfang agent chat <UUID>

# 终止Agent
openfang agent kill <UUID>
```

### 工作流自动化

```bash
# 创建工作流
openfang workflow create ./review-pipeline.json

# 列出工作流
openfang workflow list

# 运行工作流
openfang workflow run <工作流_ID> "审查最新的PR"
```

### 事件触发器

```bash
# 创建在Agent生成时触发的触发器
openfang trigger create <AGENT_ID> '{"agent_spawned":{"name_pattern":"*"}}' \
  --prompt "新Agent已生成：{{event}}" \
  --max-fires 100

# 列出所有触发器
openfang trigger list

# 列出特定Agent的触发器
openfang trigger list --agent-id <AGENT_ID>

# 删除触发器
openfang trigger delete <触发器_ID>
```

### 技能管理

```bash
# 搜索FangHub
openfang skill search "代码审查"

# 安装技能
openfang skill install code-reviewer

# 列出已安装技能
openfang skill list

# 创建新技能
openfang skill create

# 移除技能
openfang skill remove code-reviewer
```

### 渠道设置

```bash
# 交互式渠道选择器
openfang channel setup

# 直接设置渠道
openfang channel setup telegram

# 检查渠道状态
openfang channel list

# 测试渠道
openfang channel test telegram

# 启用/禁用渠道
openfang channel enable discord
openfang channel disable slack
```

### 配置管理

```bash
# 查看配置
openfang config show

# 获取特定值
openfang config get default_model.provider

# 更改提供商
openfang config set default_model.provider anthropic
openfang config set default_model.model claude-sonnet-4-20250514
openfang config set default_model.api_key_env ANTHROPIC_API_KEY

# 管理API密钥
openfang config set-key anthropic
openfang config test-key anthropic
openfang config delete-key openai

# 在编辑器中打开
openfang config edit
```

### 从其他框架迁移

```bash
# 预览迁移
openfang migrate --from openclaw --dry-run

# 运行迁移
openfang migrate --from openclaw

# 从LangChain迁移
openfang migrate --from langchain --source-dir ~/.langchain
```

### MCP集成

```bash
# 为Claude Desktop或其他MCP客户端启动MCP服务器
openfang mcp
```

### 诊断

```bash
# 运行所有诊断检查
openfang doctor

# 自动修复问题
openfang doctor --repair

# 机器可读的诊断输出
openfang doctor --json
```

### Shell补全

```bash
# 为您的Shell生成并安装补全
openfang completion bash >> ~/.bashrc
openfang completion zsh > "${fpath[1]}/_openfang"
openfang completion fish > ~/.config/fish/completions/openfang.fish
```

---

## 支持的LLM提供商

以下提供商被 `openfang config set-key` 和 `openfang doctor` 识别：

| 提供商 | 环境变量 | 默认模型 |
|---|---|---|
| Groq | `GROQ_API_KEY` | `llama-3.3-70b-versatile` |
| Gemini | `GEMINI_API_KEY` 或 `GOOGLE_API_KEY` | `gemini-2.5-flash` |
| DeepSeek | `DEEPSEEK_API_KEY` | `deepseek-chat` |
| Anthropic | `ANTHROPIC_API_KEY` | `claude-sonnet-4-20250514` |
| OpenAI | `OPENAI_API_KEY` | `gpt-4o` |
| OpenRouter | `OPENROUTER_API_KEY` | `openrouter/google/gemini-2.5-flash` |
| Together | `TOGETHER_API_KEY` | -- |
| Mistral | `MISTRAL_API_KEY` | -- |
| Fireworks | `FIREWORKS_API_KEY` | -- |
| Perplexity | `PERPLEXITY_API_KEY` | -- |
| Cohere | `COHERE_API_KEY` | -- |
| xAI | `XAI_API_KEY` | -- |

其他搜索/获取提供商的密钥：`BRAVE_API_KEY`、`TAVILY_API_KEY`。