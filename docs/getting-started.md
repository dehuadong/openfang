# OpenFang 快速入门

本指南将引导您完成OpenFang的安装、配置您的第一个LLM提供商、生成一个智能体并与之对话。

## 目录

- [安装](#安装)
- [配置](#配置)
- [生成您的第一个智能体](#生成您的第一个智能体)
- [与智能体对话](#与智能体对话)
- [启动守护进程](#启动守护进程)
- [使用WebChat界面](#使用webchat界面)
- [后续步骤](#后续步骤)

---

## 安装

### 方式一：桌面应用 (Windows / macOS / Linux)

从[最新发布页](https://github.com/RightNow-AI/openfang/releases/latest)下载适用于您平台的安装程序：

| 平台 | 文件 |
|---|---|
| Windows | `.msi` 安装包 |
| macOS | `.dmg` 磁盘映像文件 |
| Linux | `.AppImage` 或 `.deb` 包 |

桌面应用包含完整的OpenFang系统，具有原生窗口、系统托盘、自动更新和操作系统通知功能。更新会在后台自动安装。

### 方式二：Shell安装脚本 (Linux / macOS)

```bash
curl -sSf https://openfang.sh | sh
```

该命令会下载最新的CLI二进制文件并将其安装到 `~/.openfang/bin/` 目录下。

### 方式三：PowerShell安装脚本 (Windows)

```powershell
irm https://openfang.sh/install.ps1 | iex
```

该命令会下载最新的CLI二进制文件，验证其SHA256校验和，并将其添加到您的用户PATH环境变量中。

### 方式四：Cargo安装 (所有平台)

需要 Rust 1.75 或更高版本：

```bash
cargo install --git https://github.com/RightNow-AI/openfang openfang-cli
```

或者从源代码构建：

```bash
git clone https://github.com/RightNow-AI/openfang.git
cd openfang
cargo install --path crates/openfang-cli
```

### 方式五：Docker

```bash
docker pull ghcr.io/RightNow-AI/openfang:latest

docker run -d \
  --name openfang \
  -p 4200:4200 \
  -e ANTHROPIC_API_KEY=$ANTHROPIC_API_KEY \
  -v openfang-data:/data \
  ghcr.io/RightNow-AI/openfang:latest
```

或者使用 Docker Compose：

```bash
git clone https://github.com/RightNow-AI/openfang.git
cd openfang
# 在环境变量或 .env 文件中设置您的 API 密钥
docker compose up -d
```

### 验证安装

```bash
openfang --version
```

---

## 配置

### 初始化

运行初始化命令以创建 `~/.openfang/` 目录和一个默认配置文件：

```bash
openfang init
```

这将创建以下目录结构：

```
~/.openfang/
  config.toml    # 主配置文件
  data/          # 数据库和运行时数据
  agents/        # 智能体配置文件（可选）
```

### 设置 API 密钥

OpenFang 至少需要一个 LLM 提供商的 API 密钥。将其设置为环境变量：

```bash
# Anthropic (Claude)
export ANTHROPIC_API_KEY=sk-ant-...

# 或者 OpenAI
export OPENAI_API_KEY=sk-...

# 或者 Groq（有免费套餐可用）
export GROQ_API_KEY=gsk_...
```

将该导出命令添加到您的 shell 配置文件（`~/.bashrc`， `~/.zshrc` 等）中以使其永久生效。

### 编辑配置文件

默认配置使用 Anthropic。要更改提供商，请编辑 `~/.openfang/config.toml` 文件：

```toml
[default_model]
provider = "groq"                      # anthropic, openai, groq, ollama 等
model = "llama-3.3-70b-versatile"      # 对应提供商的模型标识符
api_key_env = "GROQ_API_KEY"           # 存放 API 密钥的环境变量

[memory]
decay_rate = 0.05                      # 记忆置信度衰减率

[network]
listen_addr = "127.0.0.1:4200"        # OFP 监听地址
```

### 验证您的配置

```bash
openfang doctor
```

该命令会检查您的配置文件是否存在、API 密钥是否已设置以及工具链是否可用。

---

## 生成您的第一个智能体

### 使用内置模板

OpenFang 提供了 30 个智能体模板。生成一个 hello-world 智能体：

```bash
openfang agent spawn agents/hello-world/agent.toml
```

输出结果：

```
智能体生成成功！
  ID:   a1b2c3d4-e5f6-...
  名称: hello-world
```

### 使用自定义配置文件

创建您自己的 `my-agent.toml` 文件：

```toml
name = "my-assistant"
version = "0.1.0"
description = "一个乐于助人的助手"
author = "you"
module = "builtin:chat"

[model]
provider = "groq"
model = "llama-3.3-70b-versatile"

[capabilities]
tools = ["file_read", "file_list", "web_fetch"]
memory_read = ["*"]
memory_write = ["self.*"]
```

然后生成该智能体：

```bash
openfang agent spawn my-agent.toml
```

### 列出运行中的智能体

```bash
openfang agent list
```

输出结果：

```
ID                                     名称            状态       提供商      模型
-----------------------------------------------------------------------------------------------
a1b2c3d4-e5f6-...                      hello-world      运行中     groq        llama-3.3-70b-versatile
```

---

## 与智能体对话

使用智能体 ID 启动一个交互式对话会话：

```bash
openfang agent chat a1b2c3d4-e5f6-...
```

或者使用快速对话命令（选择第一个可用的智能体）：

```bash
openfang chat
```

或者按名称指定智能体：

```bash
openfang chat hello-world
```

示例会话：

```
对话会话已启动（守护进程模式）。输入 'exit' 或按 Ctrl+C 退出。

你> 你好！你能做什么？

智能体> 我是运行在 OpenFang 上的 hello-world 智能体。我可以：
- 读取文件系统中的文件
- 列出目录内容
- 获取网页内容

您可以让我读取一个文件或在网上查找信息！

  [tokens: 142 in / 87 out | 迭代次数: 1]

你> 列出当前目录下的文件

智能体> 以下是当前目录下的文件：
- Cargo.toml
- Cargo.lock
- README.md
- agents/
- crates/
- docs/
...

你> exit
对话会话已结束。
```

---

## 启动守护进程

为了获得持久化的智能体、多用户访问以及 WebChat 界面，需要启动守护进程：

```bash
openfang start
```

输出结果：

```
正在启动 OpenFang 守护进程...
OpenFang 守护进程运行在 http://127.0.0.1:4200
按 Ctrl+C 停止。
```

守护进程提供以下功能：
- **REST API** 地址 `http://127.0.0.1:4200/api/`
- **WebSocket** 端点地址 `ws://127.0.0.1:4200/api/agents/{id}/ws`
- **WebChat 界面** 地址 `http://127.0.0.1:4200/`
- **OFP 网络** 在 4200 端口

### 检查状态

```bash
openfang status
```

### 停止守护进程

在运行守护进程的终端中按 `Ctrl+C`，或者执行：

```bash
curl -X POST http://127.0.0.1:4200/api/shutdown
```

---

## 使用 WebChat 界面

在守护进程运行的情况下，打开浏览器访问：

```
http://127.0.0.1:4200/
```

内置的 WebChat 界面允许您：
- 查看所有运行中的智能体
- 实时与任何智能体对话（通过 WebSocket）
- 查看流式响应的生成过程
- 查看每条消息的令牌使用量

---

## 后续步骤

现在您已经成功运行了 OpenFang，可以：

- **探索智能体模板**：浏览 `agents/` 目录下的 30 个预构建智能体（程序员、研究员、作家、运维、分析师、安全审计员等）。
- **创建自定义智能体**：编写您自己的 `agent.toml` 配置文件。有关能力和调度策略的详细信息，请参阅[架构指南](architecture)。
- **设置渠道**：连接多达 40 个消息平台（Telegram、Discord、Slack、WhatsApp、LINE、Mastodon 等）。请参阅[渠道适配器](channel-adapters)。
- **使用预置技能**：系统预装了 60 个专家知识技能（GitHub、Docker、Kubernetes、安全审计、提示词工程等）。请参阅[技能开发](skill-development)。
- **构建自定义技能**：使用 Python、WASM 或仅提示词技能来扩展智能体功能。请参阅[技能开发](skill-development)。
- **使用 API**：提供了 76 个 REST/WS/SSE 端点，包括与 OpenAI 兼容的 `/v1/chat/completions` 接口。请参阅[API 参考](api-reference)。
- **切换 LLM 提供商**：支持 20 个提供商（Anthropic、OpenAI、Gemini、Groq、DeepSeek、xAI、Ollama 等）。可为每个智能体单独设置模型。
- **设置工作流**：将多个智能体串联起来。使用 `openfang workflow create` 命令并提供一个 TOML 格式的工作流定义文件。
- **使用 MCP**：通过模型上下文协议连接到外部工具。在 `config.toml` 的 `[[mcp_servers]]` 部分进行配置。
- **从 OpenClaw 迁移**：运行 `openfang migrate --from openclaw` 命令。详见 [MIGRATION.md](../MIGRATION.md)。
- **桌面应用**：运行 `cargo tauri dev` 获取带有系统托盘的原生桌面体验。
- **运行诊断**：`openfang doctor` 命令会检查您的整个设置。

### 常用命令参考

```bash
openfang init                          # 初始化 ~/.openfang/ 目录
openfang start                         # 启动守护进程
openfang status                        # 检查守护进程状态
openfang doctor                        # 运行诊断检查

openfang agent spawn <manifest.toml>   # 生成一个智能体
openfang agent list                    # 列出所有智能体
openfang agent chat <id>                # 与智能体对话
openfang agent kill <id>                 # 终止一个智能体

openfang workflow list                 # 列出工作流
openfang workflow create <file.json>   # 创建工作流
openfang workflow run <id> <input>     # 运行工作流

openfang trigger list                  # 列出事件触发器
openfang trigger create <args>         # 创建触发器
openfang trigger delete <id>           # 删除触发器

openfang skill install <source>        # 安装技能
openfang skill list                    # 列出已安装技能
openfang skill search <query>          # 在 FangHub 中搜索
openfang skill create                  # 创建新技能的脚手架

openfang channel list                  # 列出渠道状态
openfang channel setup <channel>       # 交互式设置向导

openfang config show                   # 显示当前配置
openfang config edit                   # 在编辑器中打开配置

openfang chat [agent]                  # 快速对话（别名）
openfang migrate --from openclaw       # 从 OpenClaw 迁移
openfang mcp                           # 启动 MCP 服务器（stdio）
```