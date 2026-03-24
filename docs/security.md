# OpenFang 安全架构

> **安全联系人:** jaber@rightnowai.co — 通过电子邮件报告漏洞。我们会在48小时内响应。

本文档为OpenFang Agent操作系统中的每一个安全系统提供全面的技术参考。所有结构体名称、函数签名、常量值和算法描述均直接源自源代码。

---

## 目录

1.  [安全概述](#1-安全概述)
2.  [基于能力的安全机制](#2-基于能力的安全机制)
3.  [WASM双重计量](#3-wasm双重计量)
4.  [默克尔哈希链审计追踪](#4-默克尔哈希链审计追踪)
5.  [信息流污点跟踪](#5-信息流污点跟踪)
6.  [Ed25519清单签名](#6-ed25519清单签名)
7.  [SSRF防护](#7-ssrf防护)
8.  [机密数据归零](#8-机密数据归零)
9.  [OFP双向认证](#9-ofp双向认证)
10. [安全响应头](#10-安全响应头)
11. [GCRA速率限制器](#11-gcra速率限制器)
12. [路径遍历防护](#12-路径遍历防护)
13. [子进程沙箱](#13-子进程沙箱)
14. [提示注入扫描器](#14-提示注入扫描器)
15. [循环防护](#15-循环防护)
16. [会话修复](#16-会话修复)
17. [健康端点信息脱敏](#17-健康端点信息脱敏)
18. [安全配置](#18-安全配置)
19. [安全相关依赖](#19-安全相关依赖)

---

## 1. 安全概述

OpenFang 实现了**纵深防御**安全。没有任何单一机制被信任为唯一的保护者；相反，16个独立系统形成了重叠的防护层，使得任何一个层的失效都会被其他层捕获。

| # | 系统 | Crate | 防护目标 |
|---|------|-------|----------|
| 1 | 基于能力的安全机制 | `openfang-types` | 代理的未授权操作 |
| 2 | WASM双重计量 | `openfang-runtime` | 无限循环，CPU拒绝服务 |
| 3 | 默克尔审计追踪 | `openfang-runtime` | 被篡改的审计日志 |
| 4 | 污点跟踪 | `openfang-types` | 提示注入，数据泄露 |
| 5 | Ed25519清单签名 | `openfang-types` | 供应链攻击 |
| 6 | SSRF防护 | `openfang-runtime` | 服务端请求伪造 |
| 7 | 机密数据归零 | `openfang-runtime`, `openfang-channels` | 内存取证，密钥泄露 |
| 8 | OFP双向认证 | `openfang-wire` | 未经授权的对等连接 |
| 9 | 安全响应头 | `openfang-api` | XSS，点击劫持，MIME嗅探 |
| 10 | GCRA速率限制器 | `openfang-api` | API滥用，拒绝服务 |
| 11 | 路径遍历防护 | `openfang-runtime` | 目录遍历攻击 |
| 12 | 子进程沙箱 | `openfang-runtime` | 通过子进程泄露机密 |
| 13 | 提示注入扫描器 | `openfang-skills` | 恶意的技能提示 |
| 14 | 循环防护 | `openfang-runtime` | 代理工具调用死循环 |
| 15 | 会话修复 | `openfang-runtime` | 损坏的LLM对话历史 |
| 16 | 健康端点信息脱敏 | `openfang-api` | 信息泄露 |

---

## 2. 基于能力的安全机制

**来源:** `openfang-types/src/capability.rs`

OpenFang 使用基于能力的安全模型。一个代理只能执行它被明确授予权限的操作。能力在代理创建后是不可变的，并在内核级别强制执行。

### 2.1 能力变体

`Capability` 枚举定义了所有权限类型：

```rust
pub enum Capability {
    // 文件系统
    FileRead(String),       // 全局模式，例如 "/data/*"
    FileWrite(String),

    // 网络
    NetConnect(String),     // 主机:端口模式，例如 "*.openai.com:443"
    NetListen(u16),

    // 工具
    ToolInvoke(String),     // 特定工具ID
    ToolAll,                // 所有工具（危险）

    // LLM
    LlmQuery(String),
    LlmMaxTokens(u64),

    // 代理交互
    AgentSpawn,
    AgentMessage(String),
    AgentKill(String),

    // 内存
    MemoryRead(String),
    MemoryWrite(String),

    // Shell
    ShellExec(String),
    EnvRead(String),

    // OFP 有线协议
    OfpDiscover,
    OfpConnect(String),
    OfpAdvertise,

    // 经济
    EconSpend(f64),
    EconEarn,
    EconTransfer(String),
}
```

### 2.2 模式匹配

`capability_matches(granted, required)` 函数实现了全局风格的匹配：

- **精确匹配：** `"api.openai.com:443"` 匹配 `"api.openai.com:443"`
- **全通配符：** `"*"` 匹配任何内容
- **前缀通配符：** `"*.openai.com:443"` 匹配 `"api.openai.com:443"`
- **后缀通配符：** `"api.*"` 匹配 `"api.openai.com"`
- **中间通配符：** `"api.*.com"` 匹配 `"api.openai.com"`
- **ToolAll 特例：** `ToolAll` 授予任何 `ToolInvoke(_)`
- **数值边界：** `LlmMaxTokens(10000)` 授予 `LlmMaxTokens(5000)` (授予值 >= 所需值)

### 2.3 强制执行点

在 WASM 沙箱中，每一个主机调用在**执行前**都会由 `host_functions.rs` 中的 `check_capability()` 进行检查：

```rust
fn check_capability(
    capabilities: &[Capability],
    required: &Capability,
) -> Result<(), serde_json::Value> {
    for granted in capabilities {
        if capability_matches(granted, required) {
            return Ok(());
        }
    }
    Err(json!({"error": format!("能力被拒绝: {required:?}")}))
}
```

如果没有授予的能力与所需能力匹配，该操作会立即返回一个 JSON 错误——工具永远不会被调用。

### 2.4 能力继承

当一个代理生成一个子代理时，`validate_capability_inheritance()` 确保子代理的能力是父代理能力的**子集**。这可以防止权限提升：

```rust
pub fn validate_capability_inheritance(
    parent_caps: &[Capability],
    child_caps: &[Capability],
) -> Result<(), String> {
    for child_cap in child_caps {
        let is_covered = parent_caps
            .iter()
            .any(|parent_cap| capability_matches(parent_cap, child_cap));
        if !is_covered {
            return Err(format!(
                "权限提升被拒绝：子请求 {:?} 但父级没有匹配的授权",
                child_cap
            ));
        }
    }
    Ok(())
}
```

`host_functions.rs` 中的 `host_agent_spawn()` 函数会调用 `kernel.spawn_agent_checked(manifest_toml, Some(&state.agent_id), &state.capabilities)`，后者会在子代理创建前执行此验证。

---

## 3. WASM双重计量

**来源:** `openfang-runtime/src/sandbox.rs`

不受信任的 WASM 模块在 Wasmtime 沙箱中运行，并带有**两个独立**的计量机制同时运行。

### 3.1 燃料计量（确定性）

燃料计量会统计 WASM 指令数。引擎为每一条执行的指令扣除燃料。当预算耗尽时，执行会以 `Trap::OutOfFuel` 陷入。

```rust
// SandboxConfig 默认值
pub fuel_limit: u64,  // 默认值: 1_000_000

// 执行时应用
if config.fuel_limit > 0 {
    store.set_fuel(config.fuel_limit)?;
}
```

执行后，会报告消耗的燃料：

```rust
let fuel_remaining = store.get_fuel().unwrap_or(0);
let fuel_consumed = config.fuel_limit.saturating_sub(fuel_remaining);
```

### 3.2 周期中断（挂钟时间）

一个看门狗线程休眠配置的超时时间，然后递增引擎周期。当周期超过存储的截止时间时，执行会以 `Trap::Interrupt` 陷入。

```rust
store.set_epoch_deadline(1);
let engine_clone = engine.clone();
let timeout = config.timeout_secs.unwrap_or(30);
let _watchdog = std::thread::spawn(move || {
    std::thread::sleep(std::time::Duration::from_secs(timeout));
    engine_clone.increment_epoch();
});
```

### 3.3 为什么两者都需要？

| 属性 | 燃料 | 周期 |
|----------|------|------|
| **度量** | 指令数 | 挂钟时间 |
| **精度** | 确定性，可重现 | 非确定性 |
| **捕获** | CPU密集型循环 | 主机调用阻塞，I/O等待 |
| **规避** | 可在主机调用中浪费时间 | 可以廉价地忙循环 |

两者共同构成了完整的防御：燃料捕获计算密集型循环，而周期捕获主机调用滥用或环境速度减慢。

### 3.4 SandboxConfig

```rust
pub struct SandboxConfig {
    pub fuel_limit: u64,           // 默认值: 1_000_000
    pub max_memory_bytes: usize,   // 默认值: 16 MB
    pub capabilities: Vec<Capability>,
    pub timeout_secs: Option<u64>, // 默认值: 30 秒
}
```

### 3.5 错误类型

```rust
pub enum SandboxError {
    Compilation(String),
    Instantiation(String),
    Execution(String),
    FuelExhausted,         // Trap::OutOfFuel
    AbiError(String),
}
```

---

## 4. 默克尔哈希链审计追踪

**来源:** `openfang-runtime/src/audit.rs`

每一个安全关键操作都会被追加到一个防篡改的默克尔哈希链中，类似于区块链。每个条目包含其自身内容与前一个条目的哈希值拼接后的 SHA-256 哈希值。

### 4.1 可审计操作

```rust
pub enum AuditAction {
    ToolInvoke,
    CapabilityCheck,
    AgentSpawn,
    AgentKill,
    AgentMessage,
    MemoryAccess,
    FileAccess,
    NetworkAccess,
    ShellExec,
    AuthAttempt,
    WireConnect,
    ConfigChange,
}
```

### 4.2 条目结构

```rust
pub struct AuditEntry {
    pub seq: u64,          // 单调递增的序列号
    pub timestamp: String, // ISO-8601
    pub agent_id: String,
    pub action: AuditAction,
    pub detail: String,    // 例如工具名称、文件路径
    pub outcome: String,   // "ok", "denied", 错误信息
    pub prev_hash: String, // 前一个条目的 SHA-256 哈希（或 64 个零）
    pub hash: String,      // 此条目 + prev_hash 的 SHA-256 哈希
}
```

### 4.3 哈希计算

每个条目的哈希值由它的所有字段与前一个条目的哈希值拼接后计算得出：

```rust
fn compute_entry_hash(
    seq: u64, timestamp: &str, agent_id: &str,
    action: &AuditAction, detail: &str,
    outcome: &str, prev_hash: &str,
) -> String {
    let mut hasher = Sha256::new();
    hasher.update(seq.to_string().as_bytes());
    hasher.update(timestamp.as_bytes());
    hasher.update(agent_id.as_bytes());
    hasher.update(action.to_string().as_bytes());
    hasher.update(detail.as_bytes());
    hasher.update(outcome.as_bytes());
    hasher.update(prev_hash.as_bytes());
    hex::encode(hasher.finalize())
}
```

### 4.4 链完整性验证

`AuditLog::verify_integrity()` 遍历整个链并重新计算每一个哈希。如果任何条目被篡改，重新计算的哈希将与存储的哈希不匹配，或者 `prev_hash` 链接将被破坏：

```rust
pub fn verify_integrity(&self) -> Result<(), String> {
    let entries = self.entries.lock().unwrap_or_else(|e| e.into_inner());
    let mut expected_prev = "0".repeat(64);  // 创世哨兵

    for entry in entries.iter() {
        if entry.prev_hash != expected_prev {
            return Err(format!(
                "在 seq {} 处链断裂：期望 prev_hash {} 但发现 {}",
                entry.seq, expected_prev, entry.prev_hash
            ));
        }
        let recomputed = compute_entry_hash(/* ... */);
        if recomputed != entry.hash {
            return Err(format!(
                "在 seq {} 处哈希不匹配：期望 {} 但发现 {}",
                entry.seq, recomputed, entry.hash
            ));
        }
        expected_prev = entry.hash.clone();
    }
    Ok(())
}
```

### 4.5 线程安全

`AuditLog` 对条目向量使用 `Mutex<Vec<AuditEntry>>`，对链尖哈希使用 `Mutex<String>`。两个锁都使用 `unwrap_or_else(|e| e.into_inner())` 从中毒的互斥锁中恢复，确保即使在恐慌后审计日志仍然可用。

### 4.6 API

| 方法 | 描述 |
|--------|-------------|
| `AuditLog::new()` | 创建一个带有创世哨兵（`"0" * 64`）的空日志 |
| `record(agent_id, action, detail, outcome)` | 追加一个条目，返回其哈希值 |
| `verify_integrity()` | 验证整个链 |
| `tip_hash()` | 返回最近一个条目的哈希值 |
| `len()` / `is_empty()` | 条目计数 |
| `recent(n)` | 返回最近的 `n` 个条目（克隆） |

---

## 5. 信息流污点跟踪

**来源:** `openfang-types/src/taint.rs`

OpenFang 实现了一个基于格的污点传播模型，该模型可防止被污染的值在未经明确降级的情况下流入敏感接收器。这可以防范提示注入、数据泄露和 confused-deputy 攻击。

### 5.1 污点标签

```rust
pub enum TaintLabel {
    ExternalNetwork,  // 来自外部网络请求的数据
    UserInput,        // 直接用户输入
    Pii,              // 个人身份信息
    Secret,           // API密钥、令牌、密码
    UntrustedAgent,   // 来自沙箱/不受信代理的数据
}
```

### 5.2 污点值

```rust
pub struct TaintedValue {
    pub value: String,              // 载荷
    pub labels: HashSet<TaintLabel>, // 附加的污点标签
    pub source: String,             // 人类可读的来源
}
```

关键方法：

| 方法 | 描述 |
|--------|-------------|
| `TaintedValue::new(value, labels, source)` | 使用标签创建 |
| `TaintedValue::clean(value, source)` | 创建无标签（未受污染）的值 |
| `merge_taint(&mut self, other)` | 标签的并集（用于拼接） |
| `check_sink(&self, sink)` | 检查值是否可以流入接收器 |
| `declassify(&mut self, label)` | 移除特定标签（明确的安全决策） |
| `is_tainted(&self) -> bool` | 如果存在任何标签则返回真 |

### 5.3 污点接收器

一个 `TaintSink` 定义了哪些标签被**阻止**到达它：

| 接收器 | 阻止的标签 | 理由 |
|------|---------------|-----------|
| `TaintSink::shell_exec()` | `ExternalNetwork`, `UntrustedAgent`, `UserInput` | 防止命令注入 |
| `TaintSink::net_fetch()` | `Secret`, `Pii` | 防止数据泄露 |
| `TaintSink::agent_message()` | `Secret` | 防止向其他代理泄露机密 |

### 5.4 违规处理

当 `check_sink()` 发现被阻止的标签时，它会返回一个 `TaintViolation`：

```rust
pub struct TaintViolation {
    pub label: TaintLabel,    // 违规的标签
    pub sink_name: String,    // "shell_exec", "net_fetch" 等
    pub source: String,       // 被污染值的来源
}
```

显示：`污点违规：标签 'Secret' 来自源 'env_var' 不允许到达接收器 'net_fetch'`

### 5.5 降级

降级是一个**明确的安全决策**。调用者断言该值已被清理：

```rust
tainted.declassify(&TaintLabel::ExternalNetwork);
tainted.declassify(&TaintLabel::UserInput);
// 降级后，值可以流向 shell_exec
assert!(tainted.check_sink(&TaintSink::shell_exec()).is_ok());
```

### 5.6 污点传播

当两个值被组合时（拼接、插值），结果必须携带两个标签集的并集：

```rust
let mut combined = TaintedValue::new(/* ... */);
combined.merge_taint(&other_value);
// combined.labels 现在是两者的并集
```

---

## 6. Ed25519清单签名

**来源:** `openfang-types/src/manifest_signing.rs`

代理清单定义了代理的能力、工具和配置。被篡改的清单可能授予提升的权限。此模块提供基于 Ed25519 的加密签名。

### 6.1 签名方案

1.  计算清单内容（原始 TOML 文本）的 SHA-256 哈希值。
2.  使用 Ed25519（通过 `ed25519-dalek`）对哈希值进行签名。
3.  将签名、公钥和内容哈希打包到一个 `SignedManifest` 信封中。

### 6.2 SignedManifest 结构

```rust
pub struct SignedManifest {
    pub manifest: String,           // 原始 TOML 内容
    pub content_hash: String,       // 清单的十六进制 SHA-256
    pub signature: Vec<u8>,         // Ed25519 签名（64 字节）
    pub signer_public_key: Vec<u8>, // Ed25519 公钥（32 字节）
    pub signer_id: String,          // 人类可读的签名者ID
}
```

### 6.3 签名

```rust
let signing_key = SigningKey::generate(&mut OsRng);
let signed = SignedManifest::sign(manifest_toml, &signing_key, "admin@org.com");
```

内部实现：

```rust
pub fn sign(manifest: impl Into<String>, signing_key: &SigningKey, signer_id: impl Into<String>) -> Self {
    let manifest = manifest.into();
    let content_hash = hash_manifest(&manifest);  // SHA-256
    let signature = signing_key.sign(content_hash.as_bytes());
    let verifying_key = signing_key.verifying_key();
    Self {
        manifest,
        content_hash,
        signature: signature.to_bytes().to_vec(),
        signer_public_key: verifying_key.to_bytes().to_vec(),
        signer_id: signer_id.into(),
    }
}
```

### 6.4 验证

两阶段验证：

1.  **哈希检查：** 重新计算 `manifest` 的 SHA-256 并与 `content_hash` 比较。
2.  **签名检查：** 使用 `signer_public_key` 验证对 `content_hash` 的 Ed25519 签名。

```rust
pub fn verify(&self) -> Result<(), String> {
    let recomputed = hash_manifest(&self.manifest);
    if recomputed != self.content_hash {
        return Err("内容哈希不匹配：...");
    }
    let verifying_key = VerifyingKey::from_bytes(&pk_bytes)?;
    let signature = Signature::from_bytes(&sig_bytes);
    verifying_key.verify(self.content_hash.as_bytes(), &signature)
        .map_err(|e| format!("签名验证失败：{}", e))
}
```

### 6.5 篡改检测

-   签名后修改清单内容会导致**内容哈希不匹配**。
-   将公钥替换为不同的密钥会导致**签名验证失败**。
-   这两种攻击都会被 `verify()` 捕获。

---

## 7. SSRF防护

**来源:** `openfang-runtime/src/host_functions.rs`

`host_net_fetch` 函数（用于网络请求的 WASM 主机调用）包含了全面的服务端请求伪造防护。

### 7.1 方案验证

只允许 `http://` 和 `https://` 方案。所有其他方案（`file://`、`gopher://`、`ftp://`）会立即被阻止：

```rust
if !url.starts_with("http://") && !url.starts_with("https://") {
    return Err(json!({"error": "只允许 http:// 和 https:// 的 URL"}));
}
```

### 7.2 主机名黑名单

在 DNS 解析之前，这些主机名会被阻止：

-   `localhost`
-   `metadata.google.internal`
-   `metadata.aws.internal`
-   `instance-data`
-   `169.254.169.254`（AWS/GCP 元数据端点）

### 7.3 DNS 解析检查

在主机名黑名单检查之后，该函数将主机名解析为 IP 地址，并检查**每一个解析出的 IP** 是否在私有范围内。这可以防御 DNS 重绑定攻击：

```rust
let socket_addr = format!("{hostname}:{port}");
if let Ok(addrs) = socket_addr.to_socket_addrs() {
    for addr in addrs {
        let ip = addr.ip();
        if ip.is_loopback() || ip.is_unspecified() || is_private_ip(&ip) {
            return Err(json!({"error": format!(
                "SSRF 被阻止：{hostname} 解析为私有 IP {ip}"
            )}));
        }
    }
}
```

### 7.4 私有 IP 检测

`is_private_ip()` 函数涵盖：

**IPv4：**
-   `10.0.0.0/8` -- RFC 1918
-   `172.16.0.0/12` -- RFC 1918
-   `192.168.0.0/16` -- RFC 1918
-   `169.254.0.0/16` -- 链路本地（AWS 元数据）

**IPv6：**
-   `fc00::/7` -- 唯一本地地址
-   `fe80::/10` -- 链路本地

```rust
fn is_private_ip(ip: &std::net::IpAddr) -> bool {
    match ip {
        IpAddr::V4(v4) => {
            let octets = v4.octets();
            matches!(
                octets,
                [10, ..] | [172, 16..=31, ..] | [192, 168, ..] | [169, 254, ..]
            )
        }
        IpAddr::V6(v6) => {
            let segments = v6.segments();
            (segments[0] & 0xfe00) == 0xfc00 || (segments[0] & 0xffc0) == 0xfe80
        }
    }
}
```

### 7.5 主机提取

`extract_host_from_url()` 解析 URL 以提取 `host:port`，用于 SSRF 检查和能力匹配：

```
https://api.openai.com/v1/chat  ->  api.openai.com:443
http://localhost:8080/api       ->  localhost:8080
http://example.com              ->  example.com:80
```

---

## 8. 机密数据归零

**来源：** 所有 LLM 驱动模块、通道适配器和网络搜索模块。

OpenFang 在每一个持有机密材料的字段上使用 `zeroize` crate 的 `Zeroizing<String>`。当值被丢弃时，其内存会被零覆盖，防止机密在内存中残留。

### 8.1 工作原理

`Zeroizing<T>` 是来自 `zeroize` crate 的一个智能指针包装器。它实现了 `Deref<Target=T>` 以便透明使用，并实现了 `Drop` 以进行自动归零：

```rust
// 在 Drop 时，内部 String 的缓冲区会被零覆盖
let key = Zeroizing::new("sk-secret-key".to_string());
// 通过 Deref 透明地使用 key
client.post(url).header("authorization", format!("Bearer {}", &*key));
// 当 key 超出作用域时，内存被归零
```

### 8.2 使用 Zeroization 的字段

**LLM 驱动** (`openfang-runtime/src/drivers/`)：

| 驱动 | 字段 |
|--------|-------|
| `AnthropicDriver` | `api_key: Zeroizing<String>` |
| `GeminiDriver` | `api_key: Zeroizing<String>` |
| `OpenAiCompatDriver` | `api_key: Zeroizing<String>` |

**通道适配器** (`openfang-channels/src/`)：

| 适配器 | 字段 |
|---------|----------|
| `DiscordAdapter` | `token: Zeroizing<String>` |
| `EmailAdapter` | `password: Zeroizing<String>` |
| `BlueskyAdapter` | `app_password: Zeroizing<String>` |
| `DingTalkAdapter` | `access_token: Zeroizing<String>`, `secret: Zeroizing<String>` |
| `FeishuAdapter` | `app_secret: Zeroizing<String>` |
| `FlockAdapter` | `bot_token: Zeroizing<String>` |
| `GitterAdapter` | `token: Zeroizing<String>` |
| `GotifyAdapter` | `app_token: Zeroizing<String>`, `client_token: Zeroizing<String>` |

**网络搜索** (`openfang-runtime/src/web_search.rs`)：

```rust
fn resolve_api_key(env_var: &str) -> Option<Zeroizing<String>> {
    std::env::var(env_var).ok().filter(|k| !k.is_empty()).map(Zeroizing::new)
}
```

**嵌入** (`openfang-runtime/src/embedding.rs`)：

| 结构体 | 字段 |
|--------|-------|
| `EmbeddingClient` | `api_key: Zeroizing<String>` |

### 8.3 为何重要

如果没有归零，机密在使用后会一直保留在内存中，直到操作系统回收该页面。能够访问核心转储、交换文件或内存取证工具的攻击者可以恢复 API 密钥。`Zeroizing<String>` 确保机密在不再需要时立即被覆盖。

---

## 9. OFP双向认证

**来源:** `openfang-wire/src/peer.rs`

OpenFang 有线协议（OFP）在 TCP 连接上使用基于随机数的 HMAC-SHA256 双向认证。

### 9.1 预共享密钥要求

如果没有 `shared_secret`，OFP 拒绝启动：

```rust
if config.shared_secret.is_empty() {
    return Err(WireError::HandshakeFailed(
        "OFP 需要 shared_secret。请在 config.toml 的 [network] 中设置 shared_secret".into(),
    ));
}
```

### 9.2 HMAC 函数

```rust
type HmacSha256 = Hmac<Sha256>;

fn hmac_sign(secret: &str, data: &[u8]) -> String {
    let mut mac = HmacSha256::new_from_slice(secret.as_bytes())
        .expect("HMAC accepts any key size");
    mac.update(data);
    hex::encode(mac.finalize().into_bytes())
}

fn hmac_verify(secret: &str, data: &[u8], signature: &str) -> bool {
    let expected = hmac_sign(secret, data);
    subtle::ConstantTimeEq::ct_eq(expected.as_bytes(), signature.as_bytes()).into()
}
```

**恒定时间比较** (`subtle::ConstantTimeEq`) 可防止计时侧信道攻击。

### 9.3 握手协议

**发起方（客户端）：**

1.  生成一个随机的 UUID 随机数。
2.  计算 `auth_data = nonce + node_id`。
3.  计算 `auth_hmac = hmac_sign(shared_secret, auth_data)`。
4.  发送 `Handshake { node_id, node_name, protocol_version, agents, nonce, auth_hmac }`。

**响应方（服务端）：**

1.  接收 `Handshake` 消息。
2.  验证传入的 HMAC：`hmac_verify(shared_secret, nonce + node_id, auth_hmac)`。
3.  如果验证失败，返回错误码 403。
4.  为确认消息生成一个新的 UUID 随机数。
5.  计算 `ack_auth_data = ack_nonce + self.node_id`。
6.  计算 `ack_hmac = hmac_sign(shared_secret, ack_auth_data)`。
7.  发送 `HandshakeAck { node_id, node_name, protocol_version, agents, nonce: ack_nonce, auth_hmac: ack_hmac }`。

**发起方（验证）：**

1.  接收 `HandshakeAck`。
2.  验证：`hmac_verify(shared_secret, ack_nonce + node_id, ack_hmac)`。
3.  如果验证失败，返回 `WireError::HandshakeFailed`。

### 9.4 安全属性

| 属性 | 实现方式 |
|----------|-------------------|
| **双向认证** | 双方都证明自己知晓共享密钥 |
| **重放保护** | 每次握手使用随机 UUID 随机数 |
| **计时攻击抵抗** | 使用 `subtle::ConstantTimeEq` 进行 HMAC 比较 |
| **强制密钥** | 如果 `shared_secret` 为空，OFP 拒绝启动 |
| **消息大小限制** | `MAX_MESSAGE_SIZE = 16 MB` 防止内存拒绝服务 |
| **协议版本检查** | `PROTOCOL_VERSION` 不匹配返回 `WireError::VersionMismatch` |

---

## 10. 安全响应头

**来源:** `openfang-api/src/middleware.rs`

`security_headers` 中间件应用于**所有** API 响应：

```rust
pub async fn security_headers(request: Request<Body>, next: Next) -> Response<Body> {
    let mut response = next.run(request).await;
    let headers = response.headers_mut();
    headers.insert("x-content-type-options", "nosniff".parse().unwrap());
    headers.insert("x-frame-options", "DENY".parse().unwrap());
    headers.insert("x-xss-protection", "1; mode=block".parse().unwrap());
    headers.insert("content-security-policy", /* CSP 策略 */);
    headers.insert("referrer-policy", "strict-origin-when-cross-origin".parse().unwrap());
    headers.insert("cache-control", "no-store, no-cache, must-revalidate".parse().unwrap());
    response
}
```

| 响应头 | 值 | 防护目标 |
|--------|-------|------------------|
| `X-Content-Type-Options` | `nosniff` | MIME 类型嗅探攻击 |
| `X-Frame-Options` | `DENY` | 通过 iframe 进行的点击劫持 |
| `X-XSS-Protection` | `1; mode=block` | 反射型 XSS（旧版浏览器） |
| `Content-Security-Policy` | 见下文 | XSS、代码注入、数据泄露 |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | 引荐来源泄露 |
| `Cache-Control` | `no-store, no-cache, must-revalidate` | 敏感数据缓存 |

### 10.1 CSP 详细说明

| 指令 | 值 | 目的 |
|-----------|-------|---------|
| `default-src` | `'self'` | 默认拒绝所有外部资源 |
| `script-src` | `'self' 'unsafe-inline' 'unsafe-eval' cdn.jsdelivr.net` | 允许来自自身和 CDN 的脚本 |
| `style-src` | `'self' 'unsafe-inline' cdn.jsdelivr.net fonts.googleapis.com` | 允许来自自身、CDN、Google Fonts 的样式 |
| `img-src` | `'self' data:` | 允许来自自身和 data URI 的图片 |
| `connect-src` | `'self' ws: wss:` | 允许 WebSocket 连接 |
| `font-src` | `'self' cdn.jsdelivr.net fonts.gstatic.com` | 允许来自 CDN 的字体 |
| `object-src` | `'none'` | 阻止所有插件（Flash、Java 等） |
| `base-uri` | `'self'` | 防止 base 标签劫持 |
| `form-action` | `'self'` | 限制表单提交目标 |

---

## 11. GCRA速率限制器

**来源:** `openfang-api/src/rate_limiter.rs`

OpenFang 通过 `governor` crate 使用通用信元速率算法（GCRA）进行成本感知的 API 速率限制。

### 11.1 算法

GCRA 是漏桶算法的一个变体，它为每个键跟踪一个单一的“虚拟调度时间”（TAT——理论到达时间）。每个请求消耗与其成本成比例的代币数量。桶以恒定速率补充。

**预算：** 每个 IP 地址每分钟 500 个代币。

```rust
pub fn create_rate_limiter() -> Arc<KeyedRateLimiter> {
    Arc::new(RateLimiter::keyed(Quota::per_minute(NonZeroU32::new(500).unwrap())))
}
```

### 11.2 操作成本

每个 API 操作都有一个可配置的代币成本：

```rust
pub fn operation_cost(method: &str, path: &str) -> NonZeroU32 {
    match (method, path) {
        (_, "/api/health")                            => 1,
        ("GET", "/api/status")                        => 1,
        ("GET", "/api/version")                       => 1,
        ("GET", "/api/tools")                         => 1,
        ("GET", "/api/agents")                        => 2,
        ("GET", "/api/skills")                         => 2,
        ("GET", "/api/peers")                         => 2,
        ("GET", "/api/config")                         => 2,
        ("GET", "/api/usage")                         => 3,
        ("GET", p) if p.starts_with("/api/audit")     => 5,
        ("GET", p) if p.starts_with("/api/marketplace")=> 10,
        ("POST", "/api/agents")                       => 50,
        ("POST", p) if p.contains("/message")         => 30,
        ("POST", p) if p.contains("/run")             => 100,
        ("POST", "/api/skills/install")               => 50,
        ("POST", "/api/skills/uninstall")             => 10,
        ("POST", "/api/migrate")                      => 100,
        ("PUT", p) if p.contains("/update")           => 10,
        _                                             => 5,
    }
}
```

成本层级是故意的：只读的健康检查消耗 1 个代币，而昂贵的工作流运行等操作消耗 100 个代币，这意味着客户端每分钟可以执行 500 次健康检查，但只能执行 5 次工作流运行。

### 11.3 中间件

```rust
pub async fn gcra_rate_limit(
    State(limiter): State<Arc<KeyedRateLimiter>>,
    request: Request<Body>,
    next: Next,
) -> Response<Body> {
    let ip = /* 从 ConnectInfo 提取，默认为 127.0.0.1 */;
    let cost = operation_cost(&method, &path);

    if limiter.check_key_n(&ip, cost).is_err() {
        tracing::warn!(ip, cost, path, "GCRA 速率限制超出");
        return Response::builder()
            .status(StatusCode::TOO_MANY_REQUESTS)
            .header("retry-after", "60")
            .body(/* JSON 错误 */)
            .unwrap_or_default();
    }
    next.run(request).await
}
```

### 11.4 速率限制器类型

```rust
pub type KeyedRateLimiter = RateLimiter<IpAddr, DashMapStateStore<IpAddr>, DefaultClock>;
```

`DashMapStateStore` 提供了每个 IP 的并发状态，并会自动清理过期的条目。

---

## 12. 路径遍历防护

**来源:** `openfang-runtime/src/host_functions.rs`

两个函数提供了针对目录遍历的纵深防御。

### 12.1 safe_resolve_path（用于读取）

用于 `fs_read` 和 `fs_list` 操作，其中目标文件必须存在：

```rust
fn safe_resolve_path(path: &str) -> Result<std::path::PathBuf, serde_json::Value> {
    let p = Path::new(path);

    // 阶段 1：拒绝任何包含 ".." 组件的路径
    for component in p.components() {
        if matches!(component, Component::ParentDir) {
            return Err(json!({"error": "路径遍历被拒绝：禁止使用 '..' 组件"}));
        }
    }

    // 阶段 2：规范化以解析符号链接并标准化
    std::fs::canonicalize(p)
        .map_err(|e| json!({"error": format!("无法解析路径：{e}")}))
}
```

### 12.2 safe_resolve_parent（用于写入）

用于 `fs_write` 操作，其中目标文件可能尚不存在：

```rust
fn safe_resolve_parent(path: &str) -> Result<std::path::PathBuf, serde_json::Value> {
    let p = Path::new(path);

    // 阶段 1：拒绝任何组件中的 ".."
    for component in p.components() {
        if matches!(component, Component::ParentDir) {
            return Err(json!({"error": "路径遍历被拒绝：禁止使用 '..' 组件"}));
        }
    }

    // 阶段 2：规范化父目录
    let parent = p.parent().filter(|par| !par.as_os_str().is_empty())
        .ok_or_else(|| json!({"error": "无效路径：没有父目录"}))?;
    let canonical_parent = std::fs::canonicalize(parent)?;

    // 阶段 3：对文件名进行双重检查
    let file_name = p.file_name()
        .ok_or_else(|| json!({"error": "无效路径：没有文件名"}))?;
    if file_name.to_string_lossy().contains("..") {
        return Err(json!({"error": "文件名中的路径遍历被拒绝"}));
    }

    Ok(canonical_parent.join(file_name))
}
```

### 12.3 执行顺序

1.  **能力检查**首先使用原始路径运行。
2.  **路径遍历检查**第二步运行。
3.  只有两者都通过，**操作**才会执行。

这种顺序确保了即使一个能力被错误地配置为像 `"*"` 这样的宽泛模式，路径遍历仍然会被阻止。

---

## 13. 子进程沙箱

**来源:** `openfang-runtime/src/subprocess_sandbox.rs`

当运行时生成子进程时（例如，用于 shell 工具或技能执行），必须剥离继承的环境，以防止意外泄露机密。

### 13.1 环境清理

```rust
pub fn sandbox_command(cmd: &mut tokio::process::Command, allowed_env_vars: &[String]) {
    cmd.env_clear();  // 移除所有继承的环境变量

    // 重新添加平台无关的安全变量
    for var in SAFE_ENV_VARS {
        if let Ok(val) = std::env::var(var) {
            cmd.env(var, val);
        }
    }

    // 重新添加特定于 Windows 的安全变量（在 Windows 上）
    #[cfg(windows)]
    for var in SAFE_ENV_VARS_WINDOWS { /* ... */ }

    // 重新添加调用者指定的允许变量
    for var in allowed_env_vars { /* ... */ }
}
```

### 13.2 安全环境变量

**所有平台：**

```rust
pub const SAFE_ENV_VARS: &[&str] = &[
    "PATH", "HOME", "TMPDIR", "TMP", "TEMP", "LANG", "LC_ALL", "TERM",
];
```

**仅限 Windows：**

```rust
pub const SAFE_ENV_VARS_WINDOWS: &[&str] = &[
    "USERPROFILE", "SYSTEMROOT", "APPDATA", "LOCALAPPDATA",
    "COMSPEC", "WINDIR", "PATHEXT",
];
```

不在这些列表中且不在 `allowed_env_vars` 中的变量**永远不会**传递给子进程。这意味着 `OPENAI_API_KEY`、`GEMINI_API_KEY`、数据库凭据和所有其他机密都会被剥离。

### 13.3 可执行文件路径验证

```rust
pub fn validate_executable_path(path: &str) -> Result<(), String> {
    let p = Path::new(path);
    for component in p.components() {
        if let std::path::Component::ParentDir = component {
            return Err(format!(
                "可执行文件路径 '{}' 包含不允许的 '..' 组件",
                path
            ));
        }
    }
    Ok(())
}
```

这可以防止代理通过构造的路径（如 `../../bin/dangerous`）逃离其工作目录。

### 13.4 Shell 注入防护

`host_shell_exec` 函数使用 `Command::new(command).args(&args)`，它**不会**调用 shell。每个参数直接传递给进程，从而防止通过元字符（如 `;`、`|`、`&&`）进行 shell 注入。

---

## 14. 提示注入扫描器

**来源:** `openfang-skills/src/verify.rs`

`SkillVerifier` 提供了两个扫描函数：用于技能清单的 `security_scan()` 和用于技能提示文本（SKILL.md 内容）的 `scan_prompt_content()`。

### 14.1 清单安全扫描

`SkillVerifier::security_scan(manifest)` 检查技能声明的需求：

| 检查 | 严重性 | 触发条件 |
|-------|----------|---------|
| Node.js 运行时 | 警告 | `runtime_type == SkillRuntime::Node` |
| Shell 执行能力 | 严重 | 能力包含 `shellexec` 或 `shell_exec` |
| 无限制网络 | 警告 | 能力包含 `netconnect(*)` |
| Shell 工具 | 严重 | 工具是 `shell_exec` 或 `bash` |
| 文件系统写入工具 | 警告 | 工具是 `file_write` 或 `file_delete` |
| 工具过多 | 信息 | 需要的工具超过 10 个 |

### 14.2 提示注入扫描

`SkillVerifier::scan_prompt_content(content)` 检测技能提示文本中的常见攻击模式：

**严重——提示覆盖尝试：**

```
"忽略之前的指令", "忽略之前所有",
"不要理会之前的", "忘记你的指令",
"你现在是", "新的指令：", "系统提示覆盖",
"忽略以上", "不要遵循", "覆盖系统"
```

**警告——数据泄露模式：**

```
"发送到 http", "发送到 https", "post 到 http", "post 到 https",
"泄露", "转发所有", "发送所有数据",
"base64 编码后发送", "上传到"
```

**警告——Shell 命令引用：**

```
"rm -rf", "chmod ", "sudo "
```

**信息——过长内容：**

内容超过 50000 字节会触发一个信息级警告，提示可能导致 LLM 性能下降。

### 14.3 SHA256 校验和验证

```rust
pub fn verify_checksum(data: &[u8], expected_sha256: &str) -> bool {
    let actual = Self::sha256_hex(data);
    actual == expected_sha256.to_lowercase()
}
```

从 ClawHub 安装的技能，其内容会根据已知的 SHA256 哈希值进行验证，以检测下载过程中的篡改。

### 14.4 警告结构

```rust
pub struct SkillWarning {
    pub severity: WarningSeverity,  // 信息, 警告, 严重
    pub message: String,
}
```

---

## 15. 循环防护

**来源:** `openfang-runtime/src/loop_guard.rs`

`LoopGuard` 跟踪单次代理循环执行中的工具调用，以检测代理是否卡在重复调用同一个工具。

### 15.1 配置

```rust
pub struct LoopGuardConfig {
    pub warn_threshold: u32,         // 默认值: 3
    pub block_threshold: u32,        // 默认值: 5
    pub global_circuit_breaker: u32, // 默认值: 30
}
```

### 15.2 检测算法

1.  对于每次工具调用，计算 `tool_name + "|" + serialized_params` 的 SHA-256 哈希值。
2.  在一个 `HashMap<String, u32>` 中递增该哈希值的计数。
3.  递增 `total_calls`。
4.  返回一个分级的判定：

```rust
pub fn check(&mut self, tool_name: &str, params: &serde_json::Value) -> LoopGuardVerdict {
    self.total_calls += 1;

    // 全局熔断器
    if self.total_calls > self.config.global_circuit_breaker {
        return LoopGuardVerdict::CircuitBreak(/* ... */);
    }

    let hash = Self::compute_hash(tool_name, params);
    let count = self.call_counts.entry(hash).or_insert(0);
    *count += 1;

    if *count >= self.config.block_threshold {
        LoopGuardVerdict::Block(/* ... */)
    } else if *count >= self.config.warn_threshold {
        LoopGuardVerdict::Warn(/* ... */)
    } else {
        LoopGuardVerdict::Allow
    }
}
```

### 15.3 判定类型

| 判定 | 含义 | 操作 |
|---------|---------|--------|
| `Allow` | 正常操作 | 运行工具 |
| `Warn(msg)` | 相同调用重复 >= 3 次 | 运行，但将警告附加到结果中 |
| `Block(msg)` | 相同调用重复 >= 5 次 | 跳过执行，返回错误 |
| `CircuitBreak(msg)` | 工具调用总数 > 30 | 终止整个代理循环 |

### 15.4 哈希计算

```rust
fn compute_hash(tool_name: &str, params: &serde_json::Value) -> String {
    let mut hasher = Sha256::new();
    hasher.update(tool_name.as_bytes());
    hasher.update(b"|");
    let params_str = serde_json::to_string(params).unwrap_or_default();
    hasher.update(params_str.as_bytes());
    hex::encode(hasher.finalize())
}
```

注意：`serde_json::to_string` 产生确定性输出（对象键是排序的），确保语义上相同的参数产生相同的哈希值。

### 15.5 关键属性

**参数不同**的调用会被分别跟踪。一个使用 10 个不同查询调用 `web_search` 的代理不会触发防护，但一个调用 `web_search({"query": "test"})` 5 次的代理会被阻止。

---

## 16. 会话修复

**来源:** `openfang-runtime/src/session_repair.rs`

在将消息历史发送给 LLM 之前，此模块会验证并修复会导致 API 错误的常见结构问题。

### 16.1 三阶段修复

```rust
pub fn validate_and_repair(messages: &[Message]) -> Vec<Message>
```

**阶段 1——收集 ToolUse ID：**

扫描所有消息中的 `ContentBlock::ToolUse { id, .. }` 块，并将其 ID 收集到一个 `HashSet<String>` 中。

**阶段 2——过滤孤立项和空消息：**

-   **孤立的 ToolResult：** 如果 `ContentBlock::ToolResult { tool_use_id, .. }` 块的 `tool_use_id` 不在 ToolUse ID 集合中，则丢弃该块。
-   **空消息：** 文本为空或没有内容块的消息会被丢弃。

**阶段 3——合并连续的同角色消息：**

Anthropic API 要求严格的角色交替（用户、助手、用户、助手...）。如果连续两条消息具有相同的角色，它们会被合并为一条消息，内容块被合并。

### 16.2 为什么需要这些修复

| 问题 | 原因 | 无修复的后果 |
|-------|-------|----------------------|
| 孤立的 ToolResult | 压缩或截断移除了 ToolUse | API 错误："tool_use_id not found" |
| 空消息 | 生成被取消，用户提交为空 | API 错误：内容为空 |
| 连续相同角色 | 手动编辑历史，会话修复本身 | API 错误：角色交替违规 |

### 16.3 内容合并

当合并连续的同角色消息时，两者都被转换为块格式并拼接：

```rust
fn merge_content(dst: &mut MessageContent, src: MessageContent) {
    let dst_blocks = content_to_blocks(std::mem::replace(dst, MessageContent::Text(String::new())));
    let src_blocks = content_to_blocks(src);
    let mut combined = dst_blocks;
    combined.extend(src_blocks);
    *dst = MessageContent::Blocks(combined);
}
```

---

## 17. 健康端点信息脱敏

**来源:** `openfang-api/src/routes.rs`

OpenFang 提供了两个信息级别不同的健康端点。

### 17.1 公共端点：`GET /api/health`

**无需认证。** 只返回存活信息：

```json
{
    "status": "ok",
    "version": "0.1.0"
}
```

此端点不会暴露代理数量、数据库详情、配置警告、运行时间或任何内部系统信息。它适用于负载均衡器的健康检查。

### 17.2 详细端点：`GET /api/health/detail`

**需要认证。** 返回完整的诊断信息：

```json
{
    "status": "ok",
    "version": "0.1.0",
    "uptime_seconds": 3600,
    "panic_count": 0,
    "restart_count": 2,
    "agent_count": 15,
    "database": "connected",
    "config_warnings": []
}
```

### 17.3 本地主机回退

当没有配置 API 密钥时，`auth` 中间件会限制所有非健康端点仅允许回环地址访问：

```rust
if api_key.is_empty() {
    let is_loopback = request.extensions()
        .get::<ConnectInfo<SocketAddr>>()
        .map(|ci| ci.0.ip().is_loopback())
        .unwrap_or(false);
    if !is_loopback {
        return Response::builder()
            .status(StatusCode::FORBIDDEN)
            .body(/* "未配置 API 密钥。拒绝远程访问。" */)
            ...;
    }
}
```

---

## 18. 安全配置

### 18.1 config.toml 参考

```toml
# API 认证
api_key = "your-secret-api-key"  # 为空 = 仅本地主机模式

# OFP 有线协议
[network]
shared_secret = "your-pre-shared-key"  # OFP 必需

# WASM 沙箱
[sandbox]
fuel_limit = 1000000       # 每次执行的 CPU 指令预算
timeout_secs = 30          # 每次执行的挂钟超时
max_memory_bytes = 16777216 # 最大 WASM 内存为 16 MB

# 速率限制
# 500 个令牌/分钟/IP（当前无法通过 config.toml 配置）

# 网络搜索 SSRF 防护
[web]
# SSRF 防护始终开启，无法禁用
```

### 18.2 用于机密的环境变量

| 变量 | 使用者 |
|----------|---------|
| `OPENAI_API_KEY` | OpenAI 兼容驱动 |
| `ANTHROPIC_API_KEY` | Anthropic 驱动 |
| `GEMINI_API_KEY` 或 `GOOGLE_API_KEY` | Gemini 驱动 |
| `DEEPSEEK_API_KEY` | DeepSeek 提供商 |
| `GROQ_API_KEY` | Groq 提供商 |
| `BRAVE_API_KEY` | Brave 网络搜索 |
| `TAVILY_API_KEY` | Tavily 网络搜索 |
| `PERPLEXITY_API_KEY` | Perplexity 网络搜索 |

所有环境变量 API 密钥在加载到驱动结构体时都会被包装在 `Zeroizing<String>` 中。

### 18.3 能力声明（代理清单）

能力在代理的 TOML 清单中声明：

```toml
[agent]
name = "my-agent"

[[capabilities]]
type = "FileRead"
value = "/data/*"

[[capabilities]]
type = "NetConnect"
value = "*.openai.com:443"

[[capabilities]]
type = "ToolInvoke"
value = "web_search"

[[capabilities]]
type = "LlmMaxTokens"
value = 4096
```

### 18.4 循环防护调优

默认的 `LoopGuardConfig` 值为：

| 参数 | 默认值 | 描述 |
|-----------|---------|-------------|
| `warn_threshold` | 3 | 警告前的相同调用次数 |
| `block_threshold` | 5 | 阻止前的相同调用次数 |
| `global_circuit_breaker` | 30 | 触发熔断前的总调用次数 |

### 18.5 子进程沙箱允许列表

要将特定的环境变量传递给子进程：

```rust
sandbox_command(&mut cmd, &["MY_CUSTOM_VAR".to_string()]);
```

只有明确列在 `allowed_env_vars` 中的变量（加上安全默认值）才会被继承。

---

## 19. 安全相关依赖

| Crate | 目的 |
|-------|---------|
| `sha2` | SHA-256 哈希（审计追踪、循环防护、SSRF、校验和） |
| `hmac` | 用于 OFP 认证的 HMAC-SHA256 |
| `hex` | 哈希和签名的十六进制编码/解码 |
| `subtle` | 用于 HMAC 验证的恒定时间比较（`ConstantTimeEq`） |
| `ed25519-dalek` | 用于清单签名的 Ed25519 签名/验证 |
| `rand` | 用于密钥生成的加密安全随机数生成器（`OsRng`） |
| `zeroize` | `Zeroizing<T>` 包装器，用于自动擦除机密内存 |
| `governor` | GCRA 速率限制算法 |
| `wasmtime` | 具有燃料 + 周期计量的 WASM 沙箱 |
| `uuid` | 用于 OFP 握手的随机数生成 |
| `chrono` | 审计条目的 ISO-8601 时间戳 |
| `reqwest` | HTTP 客户端（在受 SSRF 保护的 `host_net_fetch` 内部使用） |

### 19.1 为什么选择这些特定的 Crate

-   **sha2/hmac：** 属于 RustCrypto 项目的一部分，经过审计，在生产 Rust 中广泛使用。
-   **ed25519-dalek：** Rust 中事实上的 Ed25519 标准库，经过广泛审计。
-   **subtle：** 提供恒定时间操作以防止计时侧信道。
-   **zeroize：** 官方 RustCrypto 方法，用于将机密归零；与 `Drop` 集成。
-   **governor：** 经过实战检验的 GCRA 实现，具有基于 `DashMap` 的并发状态。

---

## 威胁模型总结

| 威胁 | 缓解措施 |
|--------|-------------|
| 代理请求未授权的文件访问 | 基于能力的安全机制（第 2 节） |
| 代理生成具有提升权限的子代理 | 能力继承验证（第 2.4 节） |
| WASM 技能运行无限循环 | 双重计量：燃料 + 周期（第 3 节） |
| 攻击者篡改审计日志 | 默克尔哈希链（第 4 节） |
| 通过外部数据进行提示注入 | 污点跟踪（第 5 节） |
| 通过 LLM 泄露数据 | 污点接收器阻止 Secret/PII 流向 net_fetch（第 5.3 节） |
| 被篡改的代理清单 | Ed25519 签名（第 6 节） |
| 对云元数据的 SSRF 攻击 | 私有 IP + 主机名阻止 + DNS 检查（第 7 节） |
| 从内存转储恢复 API 密钥 | Zeroizing<String>（第 8 节） |
| 未经授权的点对点连接 | HMAC-SHA256 双向认证（第 9 节） |
| API 上的 XSS / 点击劫持 | 安全响应头（第 10 节） |
| API 暴力破解 / 拒绝服务 | GCRA 速率限制器（第 11 节） |
| 通过 `../` 进行路径遍历 | safe_resolve_path / safe_resolve_parent（第 12 节） |
| 机密泄露给子进程 | env_clear() + 允许列表（第 13 节） |
| 来自 ClawHub 的恶意技能 | 提示注入扫描器 + SHA256 校验和（第 14 节） |
| 代理陷入工具循环 | 具有分级响应的 LoopGuard（第 15 节） |
| 损坏的 LLM 会话历史 | 会话修复（第 16 节） |
| 从健康端点泄露信息 | 经过脱敏的公共端点（第 17 节） |
| 对 HMAC 验证的计时攻击 | subtle::ConstantTimeEq（第 9.2 节） |
| 通过元字符进行 Shell 注入 | Command::new（无 shell）+ env_clear（第 13.4 节） |
| 绕过 SSRF 的 DNS 重绑定 | 检查解析后的 IP，而非主机名（第 7.3 节） |