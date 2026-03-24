# 故障排除与常见问题解答

关于OpenFang的常见问题、诊断方法和常见疑问解答。

## 目录

- [快速诊断](#快速诊断)
- [安装问题](#安装问题)
- [配置问题](#配置问题)
- [大语言模型提供商问题](#大语言模型提供商问题)
- [渠道问题](#渠道问题)
- [智能体问题](#智能体问题)
- [API问题](#api问题)
- [桌面应用问题](#桌面应用问题)
- [性能问题](#性能问题)
- [常见问题解答](#常见问题解答)

---

## 快速诊断

运行内置诊断工具：

```bash
openfang doctor
```

该工具将检查：
- 配置文件是否存在且为有效的TOML格式
- 环境变量中是否设置了API密钥
- 数据库是否可访问
- 守护进程状态（运行中或已停止）
- 端口可用性
- 工具依赖项（Python、signal-cli等）

### 检查守护进程状态

```bash
openfang status
```

### 通过API检查健康状态

```bash
curl http://127.0.0.1:4200/api/health
curl http://127.0.0.1:4200/api/health/detail  # 需要认证
```

### 查看日志

OpenFang使用`tracing`进行结构化日志记录。通过环境变量设置日志级别：

```bash
RUST_LOG=info openfang start          # 默认级别
RUST_LOG=debug openfang start         # 详细级别
RUST_LOG=openfang=debug openfang start  # 仅OpenFang调试信息，依赖项为info级别
```

---

## 安装问题

### `cargo install`因编译错误而失败

**原因**：Rust工具链版本过旧或缺少系统依赖项。

**解决方法**：
```bash
rustup update stable
rustup default stable
rustc --version  # 需要1.75或更高版本
```

在Linux系统上，可能还需要安装：
```bash
# Debian/Ubuntu
sudo apt install pkg-config libssl-dev libsqlite3-dev

# Fedora
sudo dnf install openssl-devel sqlite-devel
```

### 安装后找不到`openfang`命令

**解决方法**：确保`~/.cargo/bin`已添加到PATH环境变量中：
```bash
export PATH="$HOME/.cargo/bin:$PATH"
# 添加到~/.bashrc或~/.zshshrc以永久生效
```

### Docker容器无法启动

**常见原因**：
- 未提供API密钥：`docker run -e GROQ_API_KEY=... ghcr.io/RightNow-AI/openfang`
- 端口已被占用：更改端口映射 `-p 3001:4200`
- 卷挂载权限被拒绝：检查目录权限

---

## 配置问题

### "找不到配置文件"

**解决方法**：运行`openfang init`创建默认配置：
```bash
openfang init
```

该命令将在`~/.openfang/config.toml`创建包含合理默认值的配置文件。

### 启动时出现"缺少API密钥"警告

**原因**：环境中未找到大语言模型提供商的API密钥。

**解决方法**：至少设置一个提供商的密钥：
```bash
export GROQ_API_KEY="gsk_..."     # Groq（提供免费套餐）
# 或
export ANTHROPIC_API_KEY="sk-ant-..."
# 或
export OPENAI_API_KEY="sk-..."
```

添加到shell配置文件中以跨会话永久生效。

### 配置验证错误

手动运行验证：
```bash
openfang config show
```

常见问题：
- TOML语法格式错误（使用TOML验证器检查）
- 端口号无效（必须在1-65535之间）
- 渠道配置中缺少必填字段

### "端口已被占用"

**解决方法**：在配置中更改端口或终止占用端口的进程：
```bash
# 更改API端口
# 在config.toml中：
# [api]
# listen_addr = "127.0.0.1:3001"

# 或查找并终止占用端口的进程
# Linux/macOS：
lsof -i :4200
# Windows：
netstat -aon | findstr :4200
```

---

## 大语言模型提供商问题

### "认证失败" / 401错误

**原因**：
- 未设置API密钥或密钥错误
- API密钥已过期或被撤销
- 使用了错误的环境变量名称

**解决方法**：验证您的密钥：
```bash
# 检查环境变量是否已设置
echo $GROQ_API_KEY

# 测试提供商连接
curl http://127.0.0.1:4200/api/providers/groq/test -X POST
```

### "达到速率限制" / 429错误

**原因**：向大语言模型提供商发送了过多请求。

**解决方法**：
- 驱动程序会自动使用指数退避策略重试
- 在智能体能力中减少`max_llm_tokens_per_hour`（每小时最大令牌数）
- 切换到速率限制更高的提供商
- 使用模型路由功能配合多个提供商

### 响应缓慢

**可能原因**：
- 提供商API延迟（可尝试使用Groq获取快速推理）
- 上下文窗口过大（使用`/compact`命令压缩会话）
- 工具链过于复杂（检查响应中的迭代次数）

**解决方法**：为简单智能体使用按智能体模型覆盖功能，以使用更快的模型：
```toml
[model]
provider = "groq"
model = "llama-3.1-8b-instant"  # 快速、小型模型
```

### "找不到模型"

**解决方法**：查看可用的模型列表：
```bash
curl http://127.0.0.1:4200/api/models
```

或使用模型别名：
```toml
[model]
model = "llama"  # llama-3.3-70b-versatile的别名
```

查看完整的别名列表：
```bash
curl http://127.0.0.1:4200/api/models/aliases
```

### Ollama/本地模型无法连接

**解决方法**：确保本地服务器正在运行：
```bash
# Ollama
ollama serve  # 默认地址：http://localhost:11434

# vLLM
python -m vllm.entrypoints.openai.api_server --model ...

# LM Studio
# 从LM Studio界面启动，启用API服务器
```

---

## 渠道问题

### Telegram机器人无响应

**检查清单**：
1. 机器人令牌是否正确：`echo $TELEGRAM_BOT_TOKEN`
2. 机器人已启动（在Telegram中发送`/start`命令）
3. 如果设置了`allowed_users`，您的Telegram用户ID是否在列表中
4. 检查日志中是否有"Telegram适配器"相关消息

### Discord机器人离线

**检查清单**：
1. 机器人令牌是否正确
2. 在Discord开发者门户中已启用**消息内容意图**
3. 机器人已被邀请到服务器并具有正确的权限
4. 检查日志中的网关连接状态

### Slack机器人无法接收消息

**检查清单**：
1. 已同时设置`SLACK_BOT_TOKEN`（xoxb-格式）和`SLACK_APP_TOKEN`（xapp-格式）
2. 在Slack应用设置中已启用Socket模式
3. 机器人已添加到需要监控的频道
4. 所需权限范围：`chat:write`、`app_mentions:read`、`im:history`、`im:read`、`im:write`

### 基于Webhook的渠道（WhatsApp、LINE、Viber等）

**检查清单**：
1. 服务器可公开访问（或使用ngrok等隧道工具）
2. 在平台管理后台正确配置了Webhook URL
3. Webhook端口已开放且未被防火墙阻止
4. 验证配置中的令牌与平台管理后台的令牌是否匹配

### "渠道适配器启动失败"

**常见原因**：
- 缺少或无效的令牌
- 端口已被占用（针对基于Webhook的渠道）
- 网络连接问题

查看日志以获取具体错误信息：
```bash
RUST_LOG=openfang_channels=debug openfang start
```

---

## 智能体问题

### 智能体陷入循环

**原因**：智能体反复调用相同的工具并使用相同的参数。

**自动保护机制**：OpenFang内置了循环防护功能：
- **警告**：连续3次相同的工具调用
- **阻止**：连续5次相同的工具调用
- **熔断**：累计30次被阻止的调用（将停止该智能体）

**手动解决**：取消智能体的当前运行：
```bash
curl -X POST http://127.0.0.1:4200/api/agents/{id}/stop
```

或通过聊天命令：`/stop`

### 智能体上下文不足

**原因**：对话历史过长，超出了模型的上下文窗口限制。

**解决方法**：压缩会话：
```bash
curl -X POST http://127.0.0.1:4200/api/agents/{id}/session/compact
```

或通过聊天命令：`/compact`

当会话达到阈值时，默认会启用自动压缩功能（可在`[compaction]`配置中调整）。

### 智能体未使用工具

**原因**：智能体的能力配置中未授予工具使用权限。

**解决方法**：检查智能体的清单文件：
```toml
[capabilities]
tools = ["file_read", "web_fetch", "shell_exec"]  # 必须列出每个工具
# 或
# tools = ["*"]  # 授予所有工具权限（请谨慎使用）
```

### 智能体响应中出现"权限被拒绝"错误

**原因**：智能体尝试使用其能力范围之外的工具或访问其能力范围之外的资源。

**解决方法**：在智能体清单中添加所需的能力。常见能力包括：
- `tools = [...]`：工具访问权限
- `network = ["*"]`：网络访问权限
- `memory_write = ["self.*"]`：内存写入权限
- `shell = ["*"]`：Shell命令执行权限（请谨慎使用）

### 智能体生成失败

**检查项**：
1. TOML清单文件是否有效：`openfang agent spawn --dry-run manifest.toml`
2. 大语言模型提供商是否已配置且密钥有效
3. 清单中指定的模型是否存在于模型目录中

---

## API问题

### 401未授权

**原因**：需要API密钥但未提供。

**解决方法**：在请求中包含Bearer令牌：
```bash
curl -H "Authorization: Bearer your-api-key" http://127.0.0.1:4200/api/agents
```

### 429请求过多

**原因**：触发了GCRA速率限制器。

**解决方法**：等待`Retry-After`（重试等待时间）指定的时间，或在配置中提高速率限制：
```toml
[api]
rate_limit_per_second = 20  # 如有需要可增大此值
```

### 浏览器中出现CORS错误

**原因**：尝试从不同源访问API。

**解决方法**：在CORS配置中添加您的源地址：
```toml
[api]
cors_origins = ["http://localhost:5173", "https://your-app.com"]
```

### WebSocket连接断开

**可能原因**：
- 空闲超时（请定期发送心跳包）
- 网络中断（会自动重新连接）
- 智能体崩溃（检查日志）

**客户端解决方法**：实现带有指数退避策略的重连逻辑。

### 与OpenAI兼容的API无法与我的工具配合使用

**检查清单**：
1. 使用`POST /v1/chat/completions`端点（而非`/api/agents/{id}/message`）
2. 将模型设置为`openfang:agent-name`格式（例如`openfang:coder`）
3. 流式响应：设置`"stream": true`以获取SSE响应
4. 图片：使用`image_url`，格式为`data:image/png;base64,...`

---

## 桌面应用问题

### 应用无法启动

**检查清单**：
1. 同一时间只能运行一个实例（强制单实例运行）
2. 检查守护进程是否已在同一端口上运行
3. 尝试删除`~/.openfang/daemon.json`并重启应用

### 应用显示白屏/空白屏幕

**原因**：内嵌的API服务器尚未启动。

**解决方法**：等待几秒钟。如果问题持续存在，检查日志中是否有服务器启动错误信息。

### 系统托盘图标缺失

**平台特定问题**：
- **Linux**：需要系统托盘支持（例如GNOME桌面需要`libappindicator`）
- **macOS**：应可正常显示
- **Windows**：检查通知区域设置，可能需要显示隐藏图标

---

## 性能问题

### 内存占用过高

**优化建议**：
- 减少同时运行的智能体数量
- 对长时间运行的智能体使用会话压缩功能
- 对于简单任务，使用较小模型（如使用Llama 8B而非70B模型）
- 清理旧会话：`DELETE /api/sessions/{id}`

### 启动速度慢

**正常启动时间**：内核启动小于200毫秒，包含渠道适配器启动约1-2秒。

如果启动速度更慢：
- 检查数据库大小（`~/.openfang/data/openfang.db`）
- 减少启用的渠道数量
- 检查网络连接（MCP服务器连接在启动时建立）

### CPU占用率过高

**可能原因**：
- WASM沙箱执行（受燃料限制，应能自行终止）
- 多个智能体同时运行
- 渠道适配器重新连接（使用指数退避策略）

---

## 常见问题解答

### 如何切换默认的大语言模型提供商？

编辑`~/.openfang/config.toml`文件：
```toml
[default_model]
provider = "groq"
model = "llama-3.3-70b-versatile"
api_key_env = "GROQ_API_KEY"
```

### 可以同时使用多个提供商吗？

可以。每个智能体可以通过其清单文件中的`[model]`部分使用不同的提供商。内核会为每个独特的提供商配置创建专用的驱动程序。

### 如何添加新渠道？

1. 在`~/.openfang/config.toml`的`[channels]`部分添加渠道配置
2. 设置所需的环境变量（令牌、密钥等）
3. 重启守护进程

### 如何更新OpenFang？

```bash
# 从源码更新
cd openfang && git pull && cargo install --path crates/openfang-cli

# Docker更新
docker pull ghcr.io/RightNow-AI/openfang:latest
```

### 智能体之间可以相互通信吗？

可以。智能体可以使用`agent_send`、`agent_spawn`、`agent_find`和`agent_list`等工具进行通信。编排器模板专门设计用于多智能体任务委派。

### 我的数据会被发送到云端吗？

只有大语言模型API调用会发送到提供商的服务器。所有智能体数据、记忆、会话和配置都本地存储在SQLite数据库中（`~/.openfang/data/openfang.db`）。OFP线路协议使用HMAC-SHA256双向认证进行P2P通信。

### 如何备份我的数据？

备份以下文件：
- `~/.openfang/config.toml`（配置文件）
- `~/.openfang/data/openfang.db`（所有智能体数据、记忆、会话）
- `~/.openfang/skills/`（已安装的技能）

### 如何完全重置所有内容？

```bash
rm -rf ~/.openfang
openfang init  # 重新开始
```

### 可以在没有网络连接的情况下运行OpenFang吗？

可以，如果您使用本地大语言模型提供商：
- **Ollama**：`ollama serve` + `ollama pull llama3.2`
- **vLLM**：自托管模型服务器
- **LM Studio**：基于图形界面的本地模型运行器

在配置中设置提供商：
```toml
[default_model]
provider = "ollama"
model = "llama3.2"
```

### OpenFang和OpenClaw有什么区别？

| 方面 | OpenFang | OpenClaw |
|--------|----------|----------|
| 编程语言 | Rust | Python |
| 渠道数量 | 40个 | 38个 |
| 技能数量 | 60个 | 57个 |
| 提供商数量 | 20个 | 3个 |
| 安全系统 | 16个 | 基于配置 |
| 二进制文件大小 | 约30 MB | 约200 MB |
| 启动时间 | 小于200毫秒 | 约3秒 |

OpenFang可以导入OpenClaw的配置：`openfang migrate --from openclaw`

### 如何报告错误或请求新功能？

- 报告错误：在GitHub上创建Issue
- 安全问题：请参阅[SECURITY.md](../SECURITY.md)了解负责任的披露流程
- 请求功能：在GitHub上发起讨论或创建Pull Request

### 系统要求是什么？

| 资源 | 最低要求 | 推荐配置 |
|----------|---------|-------------|
| 内存 | 128 MB | 512 MB |
| 磁盘空间 | 50 MB（二进制文件） | 500 MB（含数据） |
| CPU | 任意x86_64/ARM64架构 | 2核或更多 |
| 操作系统 | Linux、macOS、Windows | 任意 |
| Rust版本 | 1.75或更高（仅编译时需要） | 最新稳定版 |

### 如何为特定模块启用调试日志？

```bash
RUST_LOG=openfang_runtime=debug,openfang_channels=info openfang start
```

### 可以将OpenFang作为库使用吗？

可以。每个crate都可以独立使用：
```toml
[dependencies]
openfang-runtime = { path = "crates/openfang-runtime" }
openfang-memory = { path = "crates/openfang-memory" }
```

`openfang-kernel`crate整合了所有组件，但您也可以使用独立的crate进行自定义集成开发。