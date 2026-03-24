# 频道适配器

OpenFang通过**40个频道适配器**连接各类消息平台，让用户能够通过所有主流通讯平台与智能体进行交互。适配器覆盖了消费级通讯、企业协作、社交媒体、社区平台、隐私协议和通用网络钩子等多个领域。

所有适配器共享一个共同的基础架构：通过`watch::channel`实现优雅关闭、连接失败时采用指数退避重试、使用`Zeroizing<String>`保护密钥安全、自动分割消息以适应平台限制、支持每个频道的模型/提示词覆盖、私聊/群组策略控制、用户级限流以及输出格式转换（Markdown、TelegramHTML、SlackMrkdwn、纯文本）。

## 目录

- [全部40个频道](#全部40个频道)
- [频道配置](#频道配置)
- [频道覆盖设置](#频道覆盖设置)
- [格式化器、限流器和策略](#格式化器限流器和策略)
- [Telegram](#telegram)
- [Discord](#discord)
- [Slack](#slack)
- [WhatsApp](#whatsapp)
- [Signal](#signal)
- [Matrix](#matrix)
- [电子邮件](#电子邮件)
- [内置网页聊天](#内置网页聊天)
- [智能体路由](#智能体路由)
- [编写自定义适配器](#编写自定义适配器)

---

## 全部40个频道

### 核心频道 (7个)

| 频道 | 协议 | 环境变量 | 频道类型变体 |
|---------|----------|----------|---------------------|
| Telegram | 机器人API长轮询 | `TELEGRAM_BOT_TOKEN` | `Telegram` |
| Discord | Gateway WebSocket v10 | `DISCORD_BOT_TOKEN` | `Discord` |
| Slack | Socket模式WebSocket | `SLACK_BOT_TOKEN`, `SLACK_APP_TOKEN` | `Slack` |
| WhatsApp | 云API网络钩子 | `WA_ACCESS_TOKEN`, `WA_PHONE_ID`, `WA_VERIFY_TOKEN` | `WhatsApp` |
| Signal | signal-cli REST/JSON-RPC | _(系统服务)_ | `Signal` |
| Matrix | 客户端-服务器API `/sync` | `MATRIX_TOKEN` | `Matrix` |
| 电子邮件 | IMAP + SMTP | `EMAIL_PASSWORD` | `Email` |

### 企业频道 (8个)

| 频道 | 协议 | 环境变量 | 频道类型变体 |
|---------|----------|----------|---------------------|
| Microsoft Teams | Bot Framework v3 网络钩子 + OAuth2 | `TEAMS_APP_ID`, `TEAMS_APP_SECRET` | `Teams` |
| Mattermost | WebSocket + REST v4 | `MATTERMOST_TOKEN`, `MATTERMOST_URL` | `Mattermost` |
| Google Chat | 服务账号网络钩子 | `GOOGLE_CHAT_SA_KEY`, `GOOGLE_CHAT_SPACE` | `Custom("google_chat")` |
| Webex | Bot SDK WebSocket | `WEBEX_BOT_TOKEN` | `Custom("webex")` |
| 飞书 / Lark | 开放平台网络钩子 | `FEISHU_APP_ID`, `FEISHU_APP_SECRET` | `Custom("feishu")` |
| Rocket.Chat | REST轮询 | `ROCKETCHAT_TOKEN`, `ROCKETCHAT_URL` | `Custom("rocketchat")` |
| Zulip | 事件队列长轮询 | `ZULIP_EMAIL`, `ZULIP_API_KEY`, `ZULIP_URL` | `Custom("zulip")` |
| XMPP | XMPP协议（框架） | `XMPP_JID`, `XMPP_PASSWORD`, `XMPP_SERVER` | `Custom("xmpp")` |

### 社交媒体 (8个)

| 频道 | 协议 | 环境变量 | 频道类型变体 |
|---------|----------|----------|---------------------|
| LINE | 消息API网络钩子 | `LINE_CHANNEL_SECRET`, `LINE_CHANNEL_TOKEN` | `Custom("line")` |
| Viber | 机器人API网络钩子 | `VIBER_AUTH_TOKEN` | `Custom("viber")` |
| Facebook Messenger | 平台API网络钩子 | `MESSENGER_PAGE_TOKEN`, `MESSENGER_VERIFY_TOKEN` | `Custom("messenger")` |
| Mastodon | 流式API WebSocket | `MASTODON_TOKEN`, `MASTODON_INSTANCE` | `Custom("mastodon")` |
| Bluesky | AT协议 WebSocket | `BLUESKY_HANDLE`, `BLUESKY_APP_PASSWORD` | `Custom("bluesky")` |
| Reddit | OAuth2轮询 | `REDDIT_CLIENT_ID`, `REDDIT_CLIENT_SECRET`, `REDDIT_USERNAME`, `REDDIT_PASSWORD` | `Custom("reddit")` |
| LinkedIn | 消息API轮询 | `LINKEDIN_ACCESS_TOKEN` | `Custom("linkedin")` |
| Twitch | IRC网关 | `TWITCH_TOKEN`, `TWITCH_CHANNEL` | `Custom("twitch")` |

### 社区平台 (6个)

| 频道 | 协议 | 环境变量 | 频道类型变体 |
|---------|----------|----------|---------------------|
| IRC | 原始TCP PRIVMSG | `IRC_SERVER`, `IRC_NICK`, `IRC_PASSWORD` | `Custom("irc")` |
| Guilded | WebSocket | `GUILDED_BOT_TOKEN` | `Custom("guilded")` |
| Revolt | WebSocket | `REVOLT_BOT_TOKEN` | `Custom("revolt")` |
| Keybase | 机器人API轮询 | `KEYBASE_USERNAME`, `KEYBASE_PAPERKEY` | `Custom("keybase")` |
| Discourse | REST轮询 | `DISCOURSE_API_KEY`, `DISCOURSE_URL` | `Custom("discourse")` |
| Gitter | 流式API | `GITTER_TOKEN` | `Custom("gitter")` |

### 自托管 (1个)

| 频道 | 协议 | 环境变量 | 频道类型变体 |
|---------|----------|----------|---------------------|
| Nextcloud Talk | REST轮询 | `NEXTCLOUD_TOKEN`, `NEXTCLOUD_URL` | `Custom("nextcloud")` |

### 隐私优先 (3个)

| 频道 | 协议 | 环境变量 | 频道类型变体 |
|---------|----------|----------|---------------------|
| Threema | 网关API网络钩子 | `THREEMA_ID`, `THREEMA_SECRET` | `Custom("threema")` |
| Nostr | NIP-01中继WebSocket | `NOSTR_PRIVATE_KEY`, `NOSTR_RELAY` | `Custom("nostr")` |
| Mumble | TCP文本协议 | `MUMBLE_SERVER`, `MUMBLE_USERNAME`, `MUMBLE_PASSWORD` | `Custom("mumble")` |

### 工作场所 (4个)

| 频道 | 协议 | 环境变量 | 频道类型变体 |
|---------|----------|----------|---------------------|
| Pumble | 网络钩子 | `PUMBLE_WEBHOOK_URL`, `PUMBLE_TOKEN` | `Custom("pumble")` |
| Flock | 网络钩子 | `FLOCK_TOKEN` | `Custom("flock")` |
| Twist | API v3轮询 | `TWIST_TOKEN` | `Custom("twist")` |
| 钉钉 | 机器人API网络钩子 | `DINGTALK_TOKEN`, `DINGTALK_SECRET` | `Custom("dingtalk")` |

### 通知服务 (2个)

| 频道 | 协议 | 环境变量 | 频道类型变体 |
|---------|----------|----------|---------------------|
| ntfy | SSE发布/订阅 | `NTFY_TOPIC`, `NTFY_SERVER` | `Custom("ntfy")` |
| Gotify | WebSocket | `GOTIFY_TOKEN`, `GOTIFY_URL` | `Custom("gotify")` |

### 集成工具 (1个)

| 频道 | 协议 | 环境变量 | 频道类型变体 |
|---------|----------|----------|---------------------|
| Webhook | 通用HTTP + HMAC-SHA256 | `WEBHOOK_URL`, `WEBHOOK_SECRET` | `Custom("webhook")` |

---

## 频道配置

所有频道配置都存放在`~/.openfang/config.toml`文件的`[channels]`部分下。每个频道都是一个子段落：

```toml
[channels.telegram]
bot_token_env = "TELEGRAM_BOT_TOKEN"
default_agent = "assistant"
allowed_users = ["123456789"]

[channels.discord]
bot_token_env = "DISCORD_BOT_TOKEN"
default_agent = "coder"

[channels.slack]
bot_token_env = "SLACK_BOT_TOKEN"
app_token_env = "SLACK_APP_TOKEN"
default_agent = "ops"

# 企业示例
[channels.teams]
app_id_env = "TEAMS_APP_ID"
app_secret_env = "TEAMS_APP_SECRET"
default_agent = "ops"

# 社交媒体示例
[channels.mastodon]
token_env = "MASTODON_TOKEN"
instance = "https://mastodon.social"
default_agent = "social-media"
```

### 通用配置字段

- `bot_token_env` / `token_env` -- 存放机器人/访问令牌的环境变量名称。OpenFang在启动时从该环境变量读取令牌。所有密钥都作为`Zeroizing<String>`存储，在释放时会从内存中清除。
- `default_agent` -- 当没有特定路由规则时，接收消息的智能体名称（或ID）。
- `allowed_users` -- 可选，允许交互的平台用户ID列表。为空表示允许所有用户。
- `overrides` -- 可选，每个频道的覆盖行为设置（详见下面的[频道覆盖设置](#频道覆盖设置)）。

### 环境变量参考（核心频道）

| 频道 | 必需的环境变量 |
|---------|-------------------|
| Telegram | `TELEGRAM_BOT_TOKEN` |
| Discord | `DISCORD_BOT_TOKEN` |
| Slack | `SLACK_BOT_TOKEN`, `SLACK_APP_TOKEN` |
| WhatsApp | `WA_ACCESS_TOKEN`, `WA_PHONE_ID`, `WA_VERIFY_TOKEN` |
| Matrix | `MATRIX_TOKEN` |
| 电子邮件 | `EMAIL_PASSWORD` |

其他所有频道的环境变量请参考上方[全部40个频道](#全部40个频道)表格。

---

## 频道覆盖设置

每个频道适配器都支持`ChannelOverrides`（频道覆盖设置），允许您在不修改智能体清单的情况下，自定义每个频道的具体行为。在`config.toml`中添加`[channels.<频道名>.overrides]`部分即可：

```toml
[channels.telegram.overrides]
model = "gemini-2.5-flash"
system_prompt = "你是一个简洁的Telegram助手。回复请控制在200字以内。"
dm_policy = "respond"
group_policy = "mention_only"
rate_limit_per_user = 10
threading = true
output_format = "telegram_html"
usage_footer = "compact"
```

### 覆盖字段说明

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|-------------|
| `model` | `Option<String>` | 智能体默认值 | 为此频道覆盖使用的LLM模型。 |
| `system_prompt` | `Option<String>` | 智能体默认值 | 为此频道覆盖使用的系统提示词。 |
| `dm_policy` | `DmPolicy` | `Respond` | 如何处理私聊消息。 |
| `group_policy` | `GroupPolicy` | `MentionOnly` | 如何处理群组/频道消息。 |
| `rate_limit_per_user` | `u32` | `0`（无限制） | 每个用户每分钟最多可发送的消息条数。 |
| `threading` | `bool` | `false` | 是否将回复作为线程回复发送（在支持的平台上）。 |
| `output_format` | `Option<OutputFormat>` | `Markdown` | 此频道使用的输出格式。 |
| `usage_footer` | `Option<UsageFooterMode>` | 无 | 是否在回复中附加令牌使用量的脚注。 |

---

## 格式化器、限流器和策略

### 输出格式化器

`formatter`模块（`openfang-channels/src/formatter.rs`）负责将LLM输出的Markdown内容转换为各平台的原生格式：

| 输出格式 | 目标平台 | 说明 |
|-------------|--------|-------------|
| `Markdown` | 标准Markdown | 默认格式；原样传递。 |
| `TelegramHtml` | Telegram HTML子集 | 将`**粗体**`转换为`<b>`，将`` `代码` ``转换为`<code>`等。 |
| `SlackMrkdwn` | Slack mrkdwn格式 | 将`**粗体**`转换为`*粗体*`，将链接转换为`<url\|文本>`等。 |
| `PlainText` | 纯文本 | 移除所有格式。 |

### 用户级限流器

`ChannelRateLimiter`（`openfang-channels/src/rate_limiter.rs`）使用`DashMap`来跟踪每个用户的消息计数。当频道的覆盖设置中配置了`rate_limit_per_user`时，限流器会强制执行每分钟N条消息的滑动窗口限制。超限的消息将被礼貌地拒绝。

### 私聊策略

控制适配器如何处理私聊消息：

| 私聊策略 | 行为 |
|----------|----------|
| `Respond` | 回复所有私聊（默认）。 |
| `AllowedOnly` | 仅回复`allowed_users`列表中的用户的私聊。 |
| `Ignore` | 静默忽略所有私聊。 |

### 群组策略

控制适配器如何处理群聊、频道和房间中的消息：

| 群组策略 | 行为 |
|-------------|----------|
| `All` | 回复群组中的每一条消息。 |
| `MentionOnly` | 仅在机器人被@提及（或@提到机器人名称）时回复（默认）。 |
| `CommandsOnly` | 仅回复以`/`开头的命令消息。 |
| `Ignore` | 静默忽略所有群组消息。 |

策略的强制执行发生在`dispatch_message()`函数中，在消息到达智能体处理循环之前。这意味着被忽略的消息不会消耗任何LLM令牌。

---

## Telegram

### 前置条件

- 一个Telegram机器人令牌（从[@BotFather](https://t.me/botfather)获取）

### 设置步骤

1. 打开Telegram，向`@BotFather`发送消息。
2. 发送`/newbot`命令，并按照提示创建一个新机器人。
3. 复制得到的机器人令牌。
4. 设置环境变量：

```bash
export TELEGRAM_BOT_TOKEN=123456789:ABCdefGHIjklMNOpqrsTUVwxyz
```

5. 添加到配置文件：

```toml
[channels.telegram]
bot_token_env = "TELEGRAM_BOT_TOKEN"
default_agent = "assistant"
# 可选：限制为特定的Telegram用户ID
# allowed_users = ["123456789"]

[channels.telegram.overrides]
# 可选：使用Telegram原生HTML格式
# output_format = "telegram_html"
# group_policy = "mention_only"
```

6. 重启守护进程：

```bash
openfang start
```

### 工作原理

Telegram适配器使用`getUpdates` API进行长轮询。它每隔几秒轮询一次，超时时间为30秒。当API调用失败时，会应用指数退避策略（从1秒开始，最多到60秒）。通过`watch::channel`协调关闭过程。

来自授权用户的消息会被转换为`ChannelMessage`事件，并路由到配置的智能体。回复通过`sendMessage` API发送。如果回复过长，会自动使用共享的`split_message()`工具将其分割成多条消息，以遵守Telegram的4096字符限制。

### 交互式设置

```bash
openfang channel setup telegram
```

此命令会引导您以交互方式完成设置过程。

---

## Discord

### 前置条件

- 一个Discord应用和机器人（从[Discord开发者门户](https://discord.com/developers/applications)创建）

### 设置步骤

1. 访问[Discord开发者门户](https://discord.com/developers/applications)。
2. 点击"New Application"并为其命名。
3. 进入**Bot**部分，点击"Add Bot"。
4. 复制机器人令牌。
5. 在**特权网关意图**下，启用：
   - **Message Content Intent**（需要读取消息内容）
6. 进入**OAuth2 > URL生成器**：
   - 选择作用域：`bot`
   - 选择权限：`发送消息`、`阅读消息历史`
   - 复制生成的URL并打开，以将机器人邀请到您的服务器。
7. 设置环境变量：

```bash
export DISCORD_BOT_TOKEN=MTIzNDU2Nzg5.ABCDEF.ghijklmnop
```

8. 添加到配置文件：

```toml
[channels.discord]
bot_token_env = "DISCORD_BOT_TOKEN"
default_agent = "coder"
```

9. 重启守护进程。

### 工作原理

Discord适配器通过WebSocket（v10）连接到Discord网关。它监听`MESSAGE_CREATE`事件，并将消息路由到配置的智能体。回复通过REST API的`channels/{id}/messages`端点发送。

适配器会自动处理网关重连、心跳和会话恢复。

---

## Slack

### 前置条件

- 一个启用了Socket模式的Slack应用

### 设置步骤

1. 访问[Slack API](https://api.slack.com/apps)，点击"Create New App" > "From Scratch"。
2. 启用**Socket模式**（设置 > Socket Mode）：
   - 生成一个应用级令牌，作用域包含`connections:write`。
   - 复制该令牌（以`xapp-...`开头）。
3. 进入**OAuth & Permissions**，添加机器人令牌作用域：
   - `chat:write`
   - `app_mentions:read`
   - `im:history`
   - `im:read`
   - `im:write`
4. 将应用安装到您的工作区。
5. 复制机器人用户OAuth令牌（以`xoxb-...`开头）。
6. 设置环境变量：

```bash
export SLACK_APP_TOKEN=xapp-1-...
export SLACK_BOT_TOKEN=xoxb-...
```

7. 添加到配置文件：

```toml
[channels.slack]
bot_token_env = "SLACK_BOT_TOKEN"
app_token_env = "SLACK_APP_TOKEN"
default_agent = "ops"

[channels.slack.overrides]
# 可选：使用Slack原生mrkdwn格式
# output_format = "slack_mrkdwn"
# threading = true
```

8. 重启守护进程。

### 工作原理

Slack适配器使用Socket模式，该模式与Slack服务器建立WebSocket连接。这避免了对外部网络钩子URL的需求。适配器接收事件（应用提及、私聊消息）并路由到配置的智能体。回复通过`chat.postMessage` Web API发送。当`threading = true`时，回复会通过`thread_ts`参数发送到消息所在线程。

---

## WhatsApp

### 前置条件

- 一个拥有WhatsApp云API访问权限的Meta商业账号

### 设置步骤

1. 访问[Meta for Developers](https://developers.facebook.com/)。
2. 创建一个商业应用。
3. 添加WhatsApp产品。
4. 设置一个测试电话号码（或使用正式号码）。
5. 复制以下信息：
   - 电话号码ID
   - 永久访问令牌
   - 选择一个验证令牌（任意字符串）
6. 设置环境变量：

```bash
export WA_PHONE_ID=123456789012345
export WA_ACCESS_TOKEN=EAABs...
export WA_VERIFY_TOKEN=my-secret-verify-token
```

7. 添加到配置文件：

```toml
[channels.whatsapp]
mode = "cloud_api"
phone_number_id_env = "WA_PHONE_ID"
access_token_env = "WA_ACCESS_TOKEN"
verify_token_env = "WA_VERIFY_TOKEN"
webhook_port = 8443
default_agent = "assistant"
```

8. 在Meta仪表板中设置一个网络钩子，指向您服务器的公网URL：
   - URL：`https://您的域名.com:8443/webhook/whatsapp`
   - 验证令牌：您上面选择的值
   - 订阅：`messages`

9. 重启守护进程。

### 工作原理

WhatsApp适配器运行一个HTTP服务器（使用配置的`webhook_port`端口），用于接收来自WhatsApp云API的传入网络钩子。它处理网络钩子验证（GET请求）和消息接收（POST请求）。回复通过云API的`messages`端点发送。

---

## Signal

### 前置条件

- Signal CLI已安装并与一个电话号码关联

### 设置步骤

1. 安装[signal-cli](https://github.com/AsamK/signal-cli)。
2. 注册或关联一个电话号码。
3. 添加到配置文件：

```toml
[channels.signal]
signal_cli_path = "/usr/local/bin/signal-cli"
phone_number = "+1234567890"
default_agent = "assistant"
```

4. 重启守护进程。

### 工作原理

Signal适配器以守护模式将`signal-cli`作为子进程启动，并通过JSON-RPC与其通信。传入的消息从signal-cli的输出流中读取，并路由到配置的智能体。

---

## Matrix

### 前置条件

- 一个Matrix家服务器账号及访问令牌

### 设置步骤

1. 在您的Matrix家服务器上创建一个机器人账号。
2. 生成一个访问令牌。
3. 设置环境变量：

```bash
export MATRIX_TOKEN=syt_...
```

4. 添加到配置文件：

```toml
[channels.matrix]
homeserver_url = "https://matrix.org"
access_token_env = "MATRIX_TOKEN"
user_id = "@openfang-bot:matrix.org"
default_agent = "assistant"
```

5. 将机器人邀请到您希望它监控的房间。
6. 重启守护进程。

### 工作原理

Matrix适配器使用Matrix客户端-服务器API。它通过长轮询（带超时的`/sync`）与家服务器同步，并处理来自已加入房间的新消息。回复通过`/rooms/{roomId}/send`端点发送。

---

## 电子邮件

### 前置条件

- 一个支持IMAP和SMTP访问的电子邮件账户

### 设置步骤

1. 对于Gmail，创建一个[应用专用密码](https://myaccount.google.com/apppasswords)。
2. 设置环境变量：

```bash
export EMAIL_PASSWORD=abcd-efgh-ijkl-mnop
```

3. 添加到配置文件：

```toml
[channels.email]
imap_host = "imap.gmail.com"
imap_port = 993
smtp_host = "smtp.gmail.com"
smtp_port = 587
username = "you@gmail.com"
password_env = "EMAIL_PASSWORD"
poll_interval = 30
default_agent = "email-assistant"
```

4. 重启守护进程。

### 工作原理

电子邮件适配器按照配置的间隔轮询IMAP收件箱。新邮件被解析（主题+正文）后，路由到配置的智能体。回复通过SMTP作为回复邮件发送，保留邮件主题的线程信息。

---

## 内置网页聊天

网页聊天界面内置于守护进程中，无需配置。当守护进程运行时，访问：

```
http://127.0.0.1:4200/
```

功能特点：
- 通过WebSocket实现实时聊天
- 流式响应（逐字返回）
- 智能体选择（在运行的智能体间切换）
- 显示令牌使用量
- 本地主机访问无需认证（受CORS保护）

---

## 智能体路由

`AgentRouter`决定哪個智能体接收传入的消息。路由逻辑如下：

1. **基于频道的默认设置**：每个频道配置都有一个`default_agent`字段。来自该频道的消息将发送给这个默认智能体。
2. **用户-智能体绑定**：如果某个用户之前（通过命令或配置）与特定智能体关联，那么来自该用户的消息将被路由到这个智能体。
3. **命令前缀切换**：用户可以通过在聊天中发送类似`/agent coder`的命令来切换智能体。后续消息将被路由到"coder"智能体。
4. **后备规则**：如果没有适用的路由规则，消息将被发送到第一个可用的智能体。

---

## 编写自定义适配器

要为新的消息平台添加支持，需要实现`ChannelAdapter`特征。该特征定义在`crates/openfang-channels/src/types.rs`文件中。

### ChannelAdapter 特征定义

```rust
pub trait ChannelAdapter: Send + Sync {
    /// 此适配器的人类可读名称。
    fn name(&self) -> &str;

    /// 此适配器处理的频道类型。
    fn channel_type(&self) -> ChannelType;

    /// 开始接收消息。返回一个传入消息的流。
    async fn start(
        &self,
    ) -> Result<Pin<Box<dyn Stream<Item = ChannelMessage> + Send>>, Box<dyn std::error::Error>>;

    /// 在此频道上向用户发送回复。
    async fn send(
        &self,
        user: &ChannelUser,
        content: ChannelContent,
    ) -> Result<(), Box<dyn std::error::Error>>;

    /// 发送“正在输入”指示器（可选，默认无操作）。
    async fn send_typing(&self, _user: &ChannelUser) -> Result<(), Box<dyn std::error::Error>> {
        Ok(())
    }

    /// 停止适配器并清理资源。
    async fn stop(&self) -> Result<(), Box<dyn std::error::Error>>;

    /// 获取此适配器的当前健康状态（可选，默认返回已断开）。
    fn status(&self) -> ChannelStatus {
        ChannelStatus::default()
    }

    /// 在线程中发送回复（可选，默认回退到`send()`）。
    async fn send_in_thread(
        &self,
        user: &ChannelUser,
        content: ChannelContent,
        _thread_id: &str,
    ) -> Result<(), Box<dyn std::error::Error>> {
        self.send(user, content).await
    }
}
```

### 1. 定义您的适配器

在`crates/openfang-channels/src/myplatform.rs`文件中创建：

```rust
use crate::types::{
    ChannelAdapter, ChannelContent, ChannelMessage, ChannelStatus, ChannelType, ChannelUser,
};
use futures::stream::{self, Stream};
use std::pin::Pin;
use tokio::sync::watch;
use zeroize::Zeroizing;

pub struct MyPlatformAdapter {
    token: Zeroizing<String>,
    client: reqwest::Client,
    shutdown: watch::Receiver<bool>,
}

impl MyPlatformAdapter {
    pub fn new(token: String, shutdown: watch::Receiver<bool>) -> Self {
        Self {
            token: Zeroizing::new(token),
            client: reqwest::Client::new(),
            shutdown,
        }
    }
}

impl ChannelAdapter for MyPlatformAdapter {
    fn name(&self) -> &str {
        "MyPlatform"
    }

    fn channel_type(&self) -> ChannelType {
        ChannelType::Custom("myplatform".to_string())
    }

    async fn start(
        &self,
    ) -> Result<Pin<Box<dyn Stream<Item = ChannelMessage> + Send>>, Box<dyn std::error::Error>> {
        // 返回一个生成 ChannelMessage 项的流。
        // 使用 self.shutdown 来检测守护进程何时停止。
        // 在连接失败时应用指数退避。
        let stream = stream::empty(); // 替换为您的轮询/WebSocket逻辑
        Ok(Box::pin(stream))
    }

    async fn send(
        &self,
        user: &ChannelUser,
        content: ChannelContent,
    ) -> Result<(), Box<dyn std::error::Error>> {
        // 将回复发送回平台。
        // 如果平台有消息长度限制，请使用 split_message() 工具。
        // 使用 self.client 和 self.token 调用平台的API。
        Ok(())
    }

    async fn stop(&self) -> Result<(), Box<dyn std::error::Error>> {
        // 清理关闭：关闭连接，停止轮询。
        Ok(())
    }

    fn status(&self) -> ChannelStatus {
        ChannelStatus::default()
    }
}
```

**新适配器的关键点：**
- 对于频道类型，使用`ChannelType::Custom("myplatform".to_string())`。只有9个最常见的频道有命名的`ChannelType`变体（`Telegram`、`WhatsApp`、`Slack`、`Discord`、`Signal`、`Matrix`、`Email`、`Teams`、`Mattermost`）。所有其他频道都使用`Custom(String)`。
- 将密钥包装在`Zeroizing<String>`中，以便在释放时从内存中清除。
- 接受一个`watch::Receiver<bool>`，用于与守护进程协调关闭。
- 在连接失败时使用指数退避来增强弹性。
- 对于有消息长度限制的平台，使用共享的`split_message(text, max_len)`工具函数。

### 2. 注册模块

在`crates/openfang-channels/src/lib.rs`文件中：

```rust
pub mod myplatform;
```

### 3. 将其接入桥接器

在`crates/openfang-api/src/channel_bridge.rs`文件中，在现有适配器旁边为您的适配器添加初始化逻辑。

### 4. 添加配置支持

在`openfang-types`中，添加一个配置结构体：

```rust
#[derive(Debug, Clone, Default, Serialize, Deserialize)]
pub struct MyPlatformConfig {
    pub token_env: String,
    pub default_agent: Option<String>,
    #[serde(default)]
    pub overrides: ChannelOverrides,
}
```

将其添加到`ChannelsConfig`结构体和`config.toml`的解析逻辑中。`overrides`字段为您的频道提供了对模型/提示词覆盖、私聊/群组策略、限流、线程化和输出格式选择的自动支持。

### 5. 添加CLI设置向导

在`crates/openfang-cli/src/main.rs`文件中，为`cmd_channel_setup`命令添加一个分支，为您的平台提供逐步指导。

### 6. 测试

编写集成测试。可以使用`ChannelMessage`类型模拟传入消息，而无需连接到真实平台。