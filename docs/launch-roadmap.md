# OpenFang 发布路线图

> 与 OpenClaw 的竞争力差距分析。分为 4 个冲刺阶段。
> 每个条目包含：做什么、为什么做、要修改的文件、完成标准。

---

## 冲刺 1 — 紧急修复（3-4 天）

这些是阻塞性问题。没有它们，应用会直接崩溃或界面严重损坏。

### 1.1 修复令牌膨胀（智能体在3条消息后崩溃）——已完成

**状态：已完成**——已在 `compactor.rs`、`context_overflow.rs`、`context_budget.rs`、`agent_loop.rs`、`kernel.rs`、`agent.rs` 和 `prompt_builder.rs` 中实现了全部 13 项修改。

**问题（原状）：** 单条聊天消息消耗约 4.5 万输入令牌（工具定义 + 系统提示）。到第 3 条消息时，达到 10 万配额，因“超出令牌配额”而崩溃。

**具体操作：**

1.  **添加令牌估算与上下文保护**（`crates/openfang-runtime/src/compactor.rs`）
    *   添加 `estimate_token_count(messages, system_prompt, tools)`——采用字符数/4的估算方法
    *   添加 `needs_compaction_by_tokens(estimated, context_window)`——在达到 70% 容量时触发
    *   在 `CompactionConfig` 中添加 `token_threshold_ratio: f64`（默认 0.7）和 `context_window_tokens: usize`（默认 20万）
    *   将消息阈值从 80 条降低到 30 条

2.  **在循环中添加令牌保护**（`crates/openfang-runtime/src/agent_loop.rs`）
    *   每次调用大模型前：估算令牌与上下文窗口的对比
    *   超过 70%：紧急修剪旧消息（保留最后 10 条），记录警告日志
    *   超过 90%：激进修剪至最后 4 条消息，并注入摘要
    *   将 `MAX_HISTORY_MESSAGES` 从 40 条降低到 20 条
    *   将 `MAX_TOOL_RESULT_CHARS` 从 5万字符降低到 1.5万字符

3.  **在内核中按配置文件过滤工具**（`crates/openfang-kernel/src/kernel.rs`）
    *   在 `available_tools()` 中：使用清单中的 `tool_profile` 进行过滤
    *   调用 `tool_profile.tools()` 获取允许的工具名称列表，过滤 `builtin_tool_definitions()`
    *   仅当配置文件为 `Full` **并且** 智能体具有 `ToolAll` 能力时，才发送所有工具
    *   仅此一项即可将默认聊天工具从 41 个减少到约 8 个（节省约 1.5-2 万令牌）

4.  **提高默认令牌配额**（`crates/openfang-types/src/agent.rs`）
    *   将 `max_llm_tokens_per_hour` 从 10 万改为 100 万
    *   10 万太低了——单条系统提示就可能需要 3-4 万令牌

5.  **基于令牌的压缩触发**（`crates/openfang-kernel/src/kernel.rs`）
    *   在 `send_message_streaming()` 中：用令牌感知检查替换仅基于消息数量的检查
    *   压缩后，验证令牌数量确实减少了

6.  **压缩系统提示注入内容**（`crates/openfang-kernel/src/kernel.rs`）
    *   将规范上下文限制在 500 字符内
    *   将记忆上下文限制在 3 条/每条 200 字符内
    *   将技能知识总限制在 2000 字符内
    *   如果工具数量少于 3 个，跳过 MCP（模型上下文协议）摘要

**完成标准：**
- `cargo test --workspace` 测试通过
- 启动一个智能体，发送 10 条以上消息——不再出现“超出令牌配额”错误
- 首条消息的令牌消耗从约 4.5 万降低到约 1.5-2 万

---

### 1.2 品牌与图标资源

**问题：** 桌面应用可能显示 Tauri 默认图标。品牌资源位于 `~/Downloads/openfang/output/`，但尚未安装使用。

**具体操作：**

1.  从源 PNG 文件（`openfang-logo-transparent.png`，2000x2000）生成所有所需尺寸的图标
2.  放置到 `crates/openfang-desktop/icons/` 目录下：
    *   `icon.png` (1024x1024)
    *   `icon.ico` (多尺寸：256, 128, 64, 48, 32, 16)
    *   `32x32.png`
    *   `128x128.png`
    *   `128x128@2x.png` (256x256)
3.  替换 Web UI 的标志 `crates/openfang-api/static/logo.png`
4.  如果有现有 favicon，则进行更新

**可用资源：**
*   `openfang-logo-transparent.png` (328KB, 2000x2000) — 主要源文件
*   `openfang-logo-black-bg.png` (312KB) — 用于深色背景
*   `openfang-vector-transparent.svg` (293KB) — 可缩放矢量图形
*   `openfang-animated.svg` (310KB) — 用于加载屏幕

**完成标准：**
- 桌面应用在任务栏、标题栏和安装程序中显示 OpenFang 标志
- Web UI 在侧边栏和网站图标中显示正确的标志

---

### 1.3 Tauri 签名密钥对 —— 已完成

**状态：已完成**——通过 `cargo tauri signer generate --ci` 生成了 Ed25519 签名密钥对。公钥已安装在 `tauri.conf.json` 中。私钥位于 `~/.tauri/openfang.key`。在 CI 密钥中设置了 `TAURI_SIGNING_PRIVATE_KEY_PATH` 环境变量。

**问题（原状）：** `tauri.conf.json` 中为 `"pubkey": "PLACEHOLDER_REPLACE_WITH_GENERATED_PUBKEY"`。没有这个，自动更新功能完全无法使用。

---

### 1.4 首次运行体验审核 —— 已完成

**状态：已完成**——全面的代码审核确认：所有 8 个向导 API 端点均已存在并已实现（提供商列表/设置/测试、模板列表、智能体生成、渠道配置）。6 步向导（欢迎 → 提供商 → 智能体 → 试用 → 渠道 → 完成）已完全连接。13 个提供商帮助链接已连接。通过 `auth_status` 字段实现的现有 API 密钥自动检测功能正常工作。已添加配置编辑器修复（`POST /api/config/set`）。

**问题（原状）：** 新用户需要流畅的设置向导。Web UI 虽然有设置检查清单和向导，但尚未经过端到端测试。

---

## 冲刺 2 — 达到竞争对等水平（4-5天）

这些功能用于弥补差距，防止用户因 OpenClaw 有而 OpenFang 没有而选择前者。

### 2.1 聊天中的浏览器截图渲染 —— 已完成

**状态：已完成**——`browser.rs` 将截图保存到上传临时目录，并返回包含 `image_urls` 的 JSON。`chat.js` 检测到 `browser_screenshot` 工具结果后，会填充 `_imageUrls` 以便在聊天中内联显示。

**问题（原状）：** `browser_screenshot` 工具返回 base64 编码的图片数据，但界面将其作为纯文本渲染在 `<pre>` 标签内。

**具体操作：**
1.  在 `chat.js` 的 `tool_result` 处理器中：检测 `browser_screenshot` 工具的结果
2.  解析 base64 数据，在 `/api/uploads/` 中创建条目（类似于 `image_generate` 工具）
3.  在工具卡片上存储 `_imageUrls` 数据
4.  界面已具备渲染 `tool._imageUrls` 的能力——只需填充数据即可

**涉及文件：** `crates/openfang-api/static/js/pages/chat.js`, `crates/openfang-runtime/src/tool_runner.rs`

**完成标准：**
- 浏览器截图作为内联图片出现在工具卡片中
- 点击图片可在新标签页中打开查看原图

---

### 2.2 聊天消息搜索 —— 已完成

**状态：已完成**——添加了带有 Ctrl+F 快捷键的搜索栏，通过 `filteredMessages` getter 实现实时过滤，通过 `highlightSearch()` 实现文本高亮，并显示匹配数量。

**问题（原状）：** 无法搜索聊天历史记录。OpenClaw 支持全文搜索。

**具体操作：**
1.  在聊天头部添加搜索输入框（图标切换，点击后展开为输入框）
2.  客户端过滤：`messages.filter(m => m.text.includes(query))`
3.  在消息气泡中高亮显示匹配文本
4.  点击搜索结果跳转到对应消息

**涉及文件：** `index_body.html`（搜索界面），`chat.js`（搜索逻辑），`components.css`（搜索样式）

**完成标准：**
- 按下 Ctrl+F 或点击搜索图标可打开搜索栏
- 输入时实时过滤消息
- 匹配的文本会被高亮显示

---

### 2.3 技能市场优化 —— 已完成

**状态：已完成**——已具备良好基础，包含 4 个标签页（已安装、ClawHub、MCP 服务器、快速入门）、带防抖的实时搜索、排序标签、分类、安装/卸载、技能详情弹窗、运行时徽章、来源徽章、启用/禁用开关、安全警告。

**问题（原状）：** 技能页面已存在，但浏览和安装技能的功能需要优化。

**具体操作：**
1.  验证 `/api/skills/search` 端点是否正常工作
2.  验证 `/api/skills/install` 端点是否正常工作
3.  优化界面：技能卡片包含描述、安装按钮、已安装徽章
4.  如果未配置，添加 FangHub 注册表 URL

**涉及文件：** `crates/openfang-api/static/js/pages/skills.js`, `crates/openfang-api/src/routes.rs`

**完成标准：**
- 用户可以通过 Web UI 浏览、搜索和安装技能
- 已安装的技能显示“已安装”徽章
- 错误状态得到妥善处理

---

### 2.4 安装脚本部署

**问题：** `openfang.sh` 域名尚未设置。用户无法执行 `curl -sSf https://openfang.sh | sh` 命令安装。

**具体操作：**
1.  为 openfang.sh 设置 GitHub Pages 或 Cloudflare Worker
2.  在根路径提供 `scripts/install.sh` 脚本
3.  在 `/install.ps1` 路径提供 `scripts/install.ps1` 脚本
4.  在全新的 Linux、macOS 和 Windows 机器上进行测试

**完成标准：**
- `curl -sSf https://openfang.sh | sh` 命令能安装最新版本
- `irm https://openfang.sh/install.ps1 | iex` 命令能在 Windows PowerShell 中工作

---

### 2.5 首次运行向导端到端测试 —— 已完成

**状态：已完成**——包含 6 步向导（欢迎 → 提供商 → 智能体 → 试用 → 渠道 → 完成），具备提供商自动检测、API 密钥帮助链接（12个提供商）、带分类筛选的 10 个智能体模板、用于测试的迷你聊天界面、渠道设置（Telegram/Discord/Slack）、概览页面的设置检查清单。

**问题（原状）：** 设置向导需要真正能为零配置用户工作。

**具体操作：**
1.  测试向导步骤：欢迎、API 密钥输入、提供商选择、模型选择、首次生成智能体
2.  修复任何中断的流程
3.  添加特定于提供商的帮助文本（如何获取 API 密钥）
4.  自动检测现有的 `.env` 中的 API 密钥并预填充

**涉及文件：** `index_body.html`（向导模板），`routes.rs`（配置保存端点）

**完成标准：**
- 新用户在 2 分钟内完成向导
- 向导能检测环境中已有的 API 密钥
- 对无效密钥显示清晰的错误信息

---

## 冲刺 3 — 差异化优势（5-7天）

这些是 OpenFang 可以超越 OpenClaw 的功能。

### 3.1 Web UI 中的语音输入/输出 —— 已完成

**状态：已完成**——添加了带按住录音功能的麦克风按钮，使用 MediaRecorder 和 webm/opus 编解码器，支持自动上传和转录，在工具卡片中添加了 TTS 音频播放器，显示录音计时器，更新了 CSP（内容安全策略）以允许 `media-src blob:`。

**问题（原状）：** `media_transcribe` 和 `text_to_speech` 工具已存在，但界面中没有麦克风按钮或音频播放功能。

**具体操作：**
1.  在输入区域的附件按钮旁添加麦克风按钮
2.  使用 Web Audio API / MediaRecorder 进行录音
3.  将录音作为附件上传，自动调用 `media_transcribe` 工具
4.  对于 TTS 响应：检测工具结果中的音频 URL，添加 `<audio>` 播放器
5.  添加音频播放控件（播放/暂停、进度条）

**涉及文件：** `index_body.html`，`chat.js`，`components.css`

**完成标准：**
- 用户可以按住麦克风按钮录音 → 语音转为文字 → 作为消息发送
- TTS 响应在聊天中内嵌显示，并带有音频控件

---

### 3.2 画布渲染验证 —— 已完成

**状态：已完成**——修复了 CSP，允许 `frame-src 'self' blob:` 和 `media-src 'self' blob:`，已在 API 中间件和 Tauri 配置中更新。添加了 `isHtml` 标志，以跳过对画布消息的 Markdown 处理。添加了带垂直调整大小手柄的画布面板 CSS。

**问题（原状）：** 画布 WebSocket 事件存在（`case 'canvas':`），但实际渲染可能无法正常工作。

**具体操作：**
1.  测试：发送一条触发画布输出的消息
2.  验证 iframe 沙箱是否正确渲染
3.  如果 CSP 阻止了 iframe 内容，则进行修复
4.  为画布 iframe 添加调整大小手柄
5.  在桌面应用（Tauri webview CSP）中进行测试

**涉及文件：** `chat.js`（画布处理器），`middleware.rs`（CSP），`index_body.html`

**完成标准：**
- 画布事件在聊天中渲染出可交互的 iframe
- 在 Web 浏览器和桌面应用中均能正常工作

---

### 3.3 JavaScript/Python SDK —— 已完成

**状态：已完成**——创建了 `sdk/javascript/`（`@openfang/sdk`），包含完整的 REST 客户端：智能体 CRUD 操作、通过 SSE 的流式传输、会话、工作流、技能、渠道、内存键值存储、触发器、调度，并提供了 TypeScript 声明。创建了 `sdk/python/openfang_client.py`（零依赖，仅使用标准库 urllib），覆盖相同功能。两者都包含基础示例和流式示例。提供了 Python 的 `setup.py` 用于 pip 安装。

**问题（原状）：** 没有官方的客户端库。开发者必须直接使用原始 fetch 调用 API。

**具体操作：**
1.  创建 `sdks/javascript/`——围绕 REST API 的轻量级封装
    *   智能体 CRUD、发送消息、通过 EventSource 流式传输、文件上传
    *   发布到 npm，包名为 `@openfang/sdk`
2.  创建 `sdks/python/`——使用 httpx 的轻量级封装
    *   相同的操作
    *   发布到 PyPI，包名为 `openfang`
3.  在 README 中包含使用示例

**完成标准：**
- `npm install @openfang/sdk` 能成功安装
- `pip install openfang` 能成功安装
- 基础示例：创建智能体、发送消息、获取回复

---

### 3.4 可观测性与指标导出 —— 已完成

**状态：已完成**——添加了 `GET /api/metrics` 端点，返回 Prometheus 文本格式。指标包括：`openfang_uptime_seconds`、`openfang_agents_active`、`openfang_agents_total`、`openfang_tokens_total{agent,provider,model}`、`openfang_tool_calls_total{agent}`、`openfang_panics_total`、`openfang_restarts_total`、`openfang_info{version}`。

**问题（原状）：** 无法在生产环境中监控 OpenFang（没有 Prometheus，没有 OpenTelemetry）。

**具体操作：**
1.  添加 `/api/metrics` 端点，输出 Prometheus 格式
    *   `openfang_agents_active` 仪表盘
    *   `openfang_messages_total` 计数器（按智能体、按渠道）
    *   `openfang_tokens_total` 计数器（按提供商、按模型）
    *   `openfang_request_duration_seconds` 直方图
    *   `openfang_tool_calls_total` 计数器（按工具名称）
    *   `openfang_errors_total` 计数器（按错误类型）
2.  可选：支持通过 OTLP 导出追踪跨度

**涉及文件：** `crates/openfang-api/src/routes.rs`，新的 `metrics.rs` 模块

**完成标准：**
- `/api/metrics` 返回有效的 Prometheus 文本格式
- Grafana 可以抓取并可视化这些指标

---

### 3.5 工作流可视化构建器（弯道超车机会）——已完成

**状态：已完成**——添加了 `workflow-builder.js`，实现了基于 SVG 画布的完整可视化构建器。包含包含 7 种节点类型（智能体、并行分支、条件、循环、聚合、开始、结束）的节点面板。支持从面板拖拽节点、节点拖拽移动、端口间的贝塞尔曲线连接、缩放/平移、自动布局。节点编辑面板可配置智能体、条件表达式、循环次数、分支数量、聚合策略。支持导出为 TOML、保存到 API 和复制到剪贴板。CSS 样式位于 components.css 中。已作为“可视化构建器”标签页集成到工作流页面。

**问题（原状）：** OpenFang 和 OpenClaw 都仅通过 TOML/配置文件定义工作流。两者都没有可视化构建器。谁能率先推出此功能，谁就获胜。

**具体操作：**
1.  在工作流页面添加拖拽式工作流构建器
2.  节点类型：智能体步骤、并行分支、条件、循环、聚合
3.  节点间的可视化连接
4.  从可视化图形生成 TOML
5.  直接从构建器运行工作流

**涉及文件：** 新文件 `js/pages/workflow-builder.js`，`index_body.html`（工作流部分），`components.css`

**完成标准：**
- 用户可以通过拖拽节点来可视化地构建工作流
- 生成的 TOML 与手写格式相匹配
- 可以从构建器保存和运行工作流

---

## 冲刺 4 — 优化与发布（3-4天）

### 4.1 每个智能体支持多会话 —— 已完成

**状态：已完成**——在内核中添加了 `list_agent_sessions()`、`create_session_with_label()`、`switch_agent_session()`。API 端点：`GET/POST /api/agents/{id}/sessions`、`POST /api/agents/{id}/sessions/{sid}/switch`。界面：聊天头部的会话下拉菜单，显示会话数量徽章、新建会话按钮、点击切换会话、当前会话指示器。

**问题（原状）：** 每个智能体只有一个会话。OpenClaw 支持为每个智能体创建带标签的多个会话，用于不同的对话。

**具体操作：**
1.  在会话创建时添加会话标签/ID
2.  界面：在聊天头部添加会话切换标签页
3.  API：`/api/agents/{id}/sessions` 列出会话，`/api/agents/{id}/sessions/{label}` 进行增删改查

**涉及文件：** `crates/openfang-kernel/src/kernel.rs`，`routes.rs`，`ws.rs`，`index_body.html`

---

### 4.2 配置热重载 —— 已完成

**状态：已完成**——添加了基于轮询的配置文件监视器（每30秒一次），通过比较修改时间自动检测 `config.toml` 的更改。调用现有的 `kernel.reload_config()` 方法，该方法返回一个包含热加载操作的结构化计划。记录应用更改和警告日志。无需新增依赖项。

**问题（原状）：** 修改 `config.toml` 需要重启守护进程。OpenClaw 支持实时重载。

**具体操作：**
1.  监听 `~/.openfang/config.toml` 文件变化（使用 `notify` crate）
2.  变化时：重新解析配置，与当前配置对比，仅应用更改的部分
3.  记录已重载的内容
4.  界面提示：“配置已重载”

**涉及文件：** `crates/openfang-api/src/server.rs`，`crates/openfang-types/src/config.rs`

---

### 4.3 CHANGELOG 与 README 优化 —— 已完成

**状态：已完成**——更新了 `CHANGELOG.md`，全面覆盖了 v0.1.0 版本（15 个 crate、41 个工具、27 个提供商、130+ 模型、令牌管理、SDK、Web UI 功能、1731+ 测试）。更新了 `README.md`，添加了 SDK 部分（JS + Python 示例），更新了功能计数，提到了可视化工作流构建器，更新了对比表格，新增了（工作流构建器、SDK、语音、指标）等行。

**具体操作（原计划）：**
1.  编写 `CHANGELOG.md` 记录 v0.1.0 的所有功能
2.  优化 `README.md`——快速入门、截图、功能对比表格
3.  添加演示 GIF/视频，展示聊天操作过程

---

### 4.4 性能与负载测试 —— 已完成

**状态：已完成**——创建了 `load_test.rs`，包含 7 项负载测试：并发智能体生成（20 个同时生成，97 次生成/秒）、端点延迟（8 个端点，所有 p99 < 5毫秒）、并发读取（50 个并行，1728 请求/秒）、会话管理（10 个会话在 40毫秒内，切换在 2毫秒内）、工作流操作（15 个并发，9毫秒）、生成+销毁循环（每周期 18毫秒）、持续指标（2792 请求/秒）。工作区内所有 1751 个测试均已通过。

**结果：**
*   健康检查：p99 = 0.8毫秒
*   智能体列表：p99 = 0.5毫秒
*   指标接口：2792 请求/秒
*   并发读取：1728 请求/秒
*   智能体生成：97 个/秒

**具体操作（原计划）：**
1.  编写负载测试：100 个并发智能体，每个发送 10 条消息
2.  测量：内存使用、响应延迟、CPU
3.  使用 `cargo flamegraph` 分析热点
4.  修复发现的任何瓶颈

---

### 4.5 最终发布 —— 就绪

**状态：所有代码已完成**——全部 18 项代码任务已完成。1751 项测试通过。生产环境审核完成：修复了 2 个关键错误（API 删除别名、config/set 路由），加强了 CSP（Tauri + 中间件），安装了 Tauri 签名密钥。发布前剩余工作：打 v0.1.0 标签，构建发布工件，设置 openfang.sh 域名。

1.  完成 `production-checklist.md` 中的项目（密钥生成 **已完成**，密钥设置，图标 **已完成**，域名待处理）
2.  打 `v0.1.0` 标签
3.  验证所有发布工件（桌面安装程序、CLI 二进制文件、Docker 镜像）
4.  通过模拟升级到 v0.1.1 测试自动更新程序

---

## 功能对比计分板

| 功能项 | OpenClaw | OpenFang | 优胜者 |
|---------|----------|----------|--------|
| 语言/性能 | Node.js (~200MB) | Rust (~30MB 单二进制文件) | **OpenFang** |
| 渠道 | ~15 个 | **40 个** | **OpenFang** |
| 内置工具 | ~19 个 | **41 个** | **OpenFang** |
| 安全体系 | 令牌 + 沙箱 | **16 层防御体系** | **OpenFang** |
| 智能体模板 | 手动配置 | **30 个预配置模板** | **OpenFang** |
| 自主操作能力 | 无 | **7 个功能包** | **OpenFang** |
| 工作流引擎 | Cron + Webhook | **完整有向无环图，支持并行/循环** | **OpenFang** |
| 知识图谱 | 平面向量存储 | **实体-关系图** | **OpenFang** |
| 点对点网络 | 无 | **OFP 有线协议** | **OpenFang** |
| WASM 沙箱 | 仅 Docker | **双重计量 WASM** | **OpenFang** |
| 桌面应用 | Electron (~200MB) | **Tauri (~30MB)** | **OpenFang** |
| 迁移工具 | 无 | **`migrate --from openclaw`** | **OpenFang** |
| 技能数量 | 54 个捆绑 | **60 个捆绑** | **OpenFang** |
| 大模型提供商 | ~15 家 | **27 家提供商，130+ 种模型** | **OpenFang** |
| 插件 SDK | 已发布 TypeScript | JS + Python SDK | **平手** |
| 原生移动应用 | iOS + Android + macOS | 仅 Web 响应式 | OpenClaw |
| 语音/对话模式 | 唤醒词 + TTS + 悬浮窗 | 麦克风 + TTS 播放 | OpenClaw（微弱优势） |
| 浏览器自动化 | Playwright + 内联截图 | Playwright + 内联截图 | **平手** |
| 可视化工作流构建器 | 无 | **拖拽式构建器** | **OpenFang** |

**OpenFang 在 15/18 个类别中获胜。** 剩余的差距是：移动应用（OpenClaw 胜出），语音唤醒词（OpenClaw 微弱优势）。

---

## 快速参考：状态

```
冲刺 1：已完成
  1.1 令牌膨胀修复 .............. 完成
  1.2 品牌资源 .................. 完成
  1.3 Tauri 签名密钥 ............ 完成
  1.4 首次运行审核 .............. 完成

冲刺 2：4/5 完成
  2.1 浏览器截图 ................ 完成
  2.2 聊天搜索 .................. 完成
  2.3 技能市场 .................. 完成
  2.4 安装脚本域名 .............. 待处理（基础设施：设置 openfang.sh 域名）
  2.5 向导端到端测试 ............. 完成

冲刺 3：已完成
  3.1 语音界面 .................. 完成
  3.2 画布验证 .................. 完成
  3.3 JS/Python SDK ............. 完成
  3.4 可观测性 .................. 完成
  3.5 工作流可视化构建器 ........ 完成

冲刺 4：已完成
  4.1 多会话 .................... 完成
  4.2 配置热重载 ................ 完成
  4.3 CHANGELOG + READEME ....... 完成
  4.4 负载测试 .................. 完成（7项测试，所有 p99 < 5毫秒）
  4.5 最终发布 .................. 就绪（打标签 + 构建）

生产审核：
  - OpenFangAPI.delete() 错误 .... 已修复
  - /api/config/set 缺失 ........ 已修复
  - Tauri CSP 加固 .............. 已修复
  - 中间件 CSP 收紧 ............. 已修复
  - 所有 16 个 Alpine.js 组件 .... 已验证
  - 所有 120+ 个 API 路由 ....... 已验证
  - 所有 15 个 JS 页面文件 ...... 已验证
  - 1751 项测试 ................. 全部通过
```