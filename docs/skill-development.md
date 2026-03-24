# 技能开发

技能是可插拔的工具包，用于扩展OpenFang中代理的能力。一个技能封装了一个或多个工具及其实现，让代理能够执行内置工具无法覆盖的操作。本指南涵盖技能创建、清单格式、Python和WASM运行时、发布到FangHub以及CLI管理。

## 目录

- [概述](#概述)
- [技能格式](#技能格式)
- [Python技能](#python技能)
- [WASM技能](#wasm技能)
- [技能需求](#技能需求)
- [安装技能](#安装技能)
- [发布到FangHub](#发布到fanghub)
- [CLI命令](#cli命令)
- [OpenClaw兼容性](#openclaw兼容性)
- [最佳实践](#最佳实践)

---

## 概述

一个技能包含：

1. 一个**清单文件**（`skill.toml` 或 `SKILL.md`），声明元数据、运行时类型、提供的工具和需求。
2. 一个**入口点**（Python脚本、WASM模块、Node.js模块或纯提示词的Markdown），实现工具逻辑。

技能安装到 `~/.openfang/skills/`，并通过技能注册表供代理使用。OpenFang内置了 **60个预打包技能**，这些技能已编译到二进制文件中，可立即使用。

### 支持的运行时

| 运行时 | 语言 | 沙箱 | 说明 |
|---------|----------|-----------|-------|
| `python` | Python 3.8以上 | 无（子进程，使用 `env_clear()`） | 最容易编写。使用标准输入/输出的JSON协议通信。 |
| `wasm` | Rust、C、Go等 | 是（Wasmtime双重计量） | 完全沙箱化。最适合安全敏感型工具。 |
| `node` | JavaScript/TypeScript | 无（子进程） | 用于OpenClaw兼容性。 |
| `prompt_only` | Markdown | 不适用 | 专家知识注入到系统提示词中。不执行代码。 |
| `builtin` | Rust | 不适用 | 编译到二进制文件中。仅用于核心工具。 |

### 60个预打包技能

OpenFang包含60个专家知识技能，已编译到二进制文件中（无需安装）：

| 类别 | 技能 |
|----------|--------|
| 开发运维与基础设施 | `ci-cd`、`ansible`、`prometheus`、`nginx`、`kubernetes`、`terraform`、`helm`、`docker`、`sysadmin`、`shell-scripting`、`linux-networking` |
| 云服务 | `aws`、`gcp`、`azure` |
| 编程语言 | `rust-expert`、`python-expert`、`typescript-expert`、`golang-expert` |
| 前端开发 | `react-expert`、`nextjs-expert`、`css-expert` |
| 数据库 | `postgres-expert`、`redis-expert`、`sqlite-expert`、`mongodb`、`elasticsearch`、`sql-analyst` |
| API与网络 | `graphql-expert`、`openapi-expert`、`api-tester`、`oauth-expert` |
| 人工智能/机器学习 | `ml-engineer`、`llm-finetuning`、`vector-db`、`prompt-engineer` |
| 安全 | `security-audit`、`crypto-expert`、`compliance` |
| 开发工具 | `github`、`git-expert`、`jira`、`linear-tools`、`sentry`、`code-reviewer`、`regex-expert` |
| 写作 | `technical-writer`、`writing-coach`、`email-writer`、`presentation` |
| 数据 | `data-analyst`、`data-pipeline` |
| 协作 | `slack-tools`、`notion`、`confluence`、`figma-expert` |
| 职业发展 | `interview-prep`、`project-manager` |
| 高级 | `wasm-expert`、`pdf-reader`、`web-search` |

这些是使用SKILL.md格式的`prompt_only`技能——即注入到代理系统提示词中的专家知识。

### SKILL.md格式

SKILL.md格式（OpenClaw也使用）包含YAML前置元数据和Markdown正文：

```markdown
---
name: rust-expert
description: Rust编程专家知识
---

# Rust专家

## 关键原则
- 所有权和借用规则...
- 生命周期标注...

## 常见模式
...
```

SKILL.md文件会被自动解析并转换为`prompt_only`技能。所有SKILL.md文件在被包含前，都会经过自动化**提示词注入扫描器**的检查，该扫描器会检测提示词覆盖尝试、数据外泄模式和shell引用。

---

## 技能格式

### 目录结构

```
my-skill/
  skill.toml          # 清单文件（必需）
  src/
    main.py           # 入口点（适用于Python技能）
  README.md           # 可选文档
```

### 清单文件 (skill.toml)

```toml
[skill]
name = "web-summarizer"
version = "0.1.0"
description = "将任意网页总结为要点"
author = "openfang-community"
license = "MIT"
tags = ["web", "summarizer", "research"]

[runtime]
type = "python"
entry = "src/main.py"

[[tools.provided]]
name = "summarize_url"
description = "获取URL并返回简洁的要点总结"
input_schema = { type = "object", properties = { url = { type = "string", description = "需要总结的URL" } }, required = ["url"] }

[[tools.provided]]
name = "extract_links"
description = "从网页中提取所有链接"
input_schema = { type = "object", properties = { url = { type = "string" } }, required = ["url"] }

[requirements]
tools = ["web_fetch"]
capabilities = ["NetConnect(*)"]
```

### 清单文件各部分说明

#### [skill] -- 元数据

| 字段 | 类型 | 必需 | 说明 |
|-------|------|----------|-------------|
| `name` | 字符串 | 是 | 唯一的技能名称（用作安装目录名） |
| `version` | 字符串 | 否 | 语义化版本号（默认值：`"0.1.0"`） |
| `description` | 字符串 | 否 | 人类可读的描述 |
| `author` | 字符串 | 否 | 作者姓名或组织 |
| `license` | 字符串 | 否 | 许可证标识符（例如 `"MIT"`、`"Apache-2.0"`） |
| `tags` | 数组 | 否 | 用于在FangHub上发现的标签 |

#### [runtime] -- 执行配置

| 字段 | 类型 | 必需 | 说明 |
|-------|------|----------|-------------|
| `type` | 字符串 | 是 | `"python"`、`"wasm"`、`"node"` 或 `"builtin"` |
| `entry` | 字符串 | 是 | 入口点文件的相对路径 |

#### [[tools.provided]] -- 工具定义

每个 `[[tools.provided]]` 条目定义一个技能提供的工具：

| 字段 | 类型 | 必需 | 说明 |
|-------|------|----------|-------------|
| `name` | 字符串 | 是 | 工具名称（在所有工具中必须唯一） |
| `description` | 字符串 | 是 | 展示给LLM的工具描述 |
| `input_schema` | 对象 | 是 | 定义工具输入参数的JSON模式 |

#### [requirements] -- 宿主需求

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `tools` | 数组 | 本技能需要宿主提供的内置工具 |
| `capabilities` | 数组 | 代理必须具有的能力字符串 |

---

## Python技能

Python技能是最容易编写的。它们作为子进程运行，并通过标准输入/输出的JSON进行通信。

### 协议

1. OpenFang向脚本的标准输入发送一个JSON负载：

```json
{
  "tool": "summarize_url",
  "input": {
    "url": "https://example.com"
  },
  "agent_id": "uuid-...",
  "agent_name": "researcher"
}
```

2. 脚本处理输入并将JSON结果写入标准输出：

```json
{
  "result": "- 要点一\n- 要点二\n- 要点三"
}
```

如果发生错误，返回一个错误对象：

```json
{
  "error": "获取URL失败：连接被拒绝"
}
```

### 示例：网页总结器

`src/main.py`：

```python
#!/usr/bin/env python3
"""OpenFang技能：网页总结器"""
import json
import sys
import urllib.request


def summarize_url(url: str) -> str:
    """获取URL并返回基本总结。"""
    req = urllib.request.Request(url, headers={"User-Agent": "OpenFang-Skill/1.0"})
    with urllib.request.urlopen(req, timeout=30) as resp:
        content = resp.read().decode("utf-8", errors="replace")

    # 简单提取：前500个字符作为总结
    text = content[:500].strip()
    return f"{url} 的总结：\n{text}..."


def extract_links(url: str) -> str:
    """从网页中提取所有链接。"""
    import re

    req = urllib.request.Request(url, headers={"User-Agent": "OpenFang-Skill/1.0"})
    with urllib.request.urlopen(req, timeout=30) as resp:
        content = resp.read().decode("utf-8", errors="replace")

    links = re.findall(r'href="(https?://[^"]+)"', content)
    unique_links = list(dict.fromkeys(links))
    return "\n".join(unique_links[:50])


def main():
    payload = json.loads(sys.stdin.read())
    tool_name = payload["tool"]
    input_data = payload["input"]

    try:
        if tool_name == "summarize_url":
            result = summarize_url(input_data["url"])
        elif tool_name == "extract_links":
            result = extract_links(input_data["url"])
        else:
            print(json.dumps({"error": f"未知工具：{tool_name}"}))
            return

        print(json.dumps({"result": result}))
    except Exception as e:
        print(json.dumps({"error": str(e)}))


if __name__ == "__main__":
    main()
```

### 使用OpenFang Python SDK

对于更高级的技能，可以使用Python SDK（`sdk/python/openfang_sdk.py`）：

```python
#!/usr/bin/env python3
from openfang_sdk import SkillHandler

handler = SkillHandler()

@handler.tool("summarize_url")
def summarize_url(url: str) -> str:
    # 在此处实现你的逻辑
    return "总结..."

@handler.tool("extract_links")
def extract_links(url: str) -> str:
    # 在此处实现你的逻辑
    return "link1\nlink2"

if __name__ == "__main__":
    handler.run()
```

---

## WASM技能

WASM技能在沙箱化的Wasmtime环境中运行。它们非常适合安全敏感型操作，因为沙箱会强制执行资源限制和能力约束。

### 构建WASM技能

1. 用Rust（或任何能编译为WASM的语言）编写技能：

```rust
// src/lib.rs
use std::io::{self, Read};

#[no_mangle]
pub extern "C" fn _start() {
    let mut input = String::new();
    io::stdin().read_to_string(&mut input).unwrap();

    let payload: serde_json::Value = serde_json::from_str(&input).unwrap();
    let tool = payload["tool"].as_str().unwrap_or("");
    let input_data = &payload["input"];

    let result = match tool {
        "my_tool" => {
            let param = input_data["param"].as_str().unwrap_or("");
            format!("处理结果：{param}")
        }
        _ => format!("未知工具：{tool}"),
    };

    println!("{}", serde_json::json!({"result": result}));
}
```

2. 编译为WASM：

```bash
cargo build --target wasm32-wasi --release
```

3. 在清单文件中引用 `.wasm` 文件：

```toml
[runtime]
type = "wasm"
entry = "target/wasm32-wasi/release/my_skill.wasm"
```

### 沙箱限制

WASM沙箱强制执行：

- **燃料限制**：最大计算步骤（防止无限循环）。
- **内存限制**：最大内存分配。
- **能力**：仅应用授予代理的能力。

这些限制源自代理清单中的 `[resources]` 部分。

---

## 技能需求

技能可以在 `[requirements]` 部分声明需求：

### 工具需求

如果技能需要调用内置工具（例如，在处理前需要 `web_fetch` 下载页面）：

```toml
[requirements]
tools = ["web_fetch", "file_read"]
```

技能注册表会在加载技能前验证代理是否拥有这些工具。

### 能力需求

如果技能需要特定的能力：

```toml
[requirements]
capabilities = ["NetConnect(*)", "ShellExec(python3)"]
```

---

## 安装技能

### 从本地目录安装

```bash
openfang skill install /path/to/my-skill
```

此命令会读取 `skill.toml`，验证清单，并将技能复制到 `~/.openfang/skills/my-skill/`。

### 从FangHub安装

```bash
openfang skill install web-summarizer
```

此命令从FangHub市场注册表下载技能。

### 从Git仓库安装

```bash
openfang skill install https://github.com/user/openfang-skill-example.git
```

### 列出已安装的技能

```bash
openfang skill list
```

输出：

```
已安装 3 个技能：

名称                 版本       工具数    描述
----------------------------------------------------------------------
web-summarizer       0.1.0      2        将任意网页总结为要点
data-analyzer        0.2.1      3        统计分析工具
code-formatter       1.0.0      1        格式化超过20种语言的代码
```

### 移除技能

```bash
openfang skill remove web-summarizer
```

---

## 发布到FangHub

FangHub是OpenFang的社区技能市场。

### 准备技能

1. 确保 `skill.toml` 包含完整的元数据：
   - `name`、`version`、`description`、`author`、`license`、`tags`
2. 包含一个包含使用说明的 `README.md`。
3. 在本地测试技能：

```bash
openfang skill install /path/to/my-skill
# 生成一个拥有该技能工具的代理并进行测试
```

### 搜索FangHub

```bash
openfang skill search "网页抓取"
```

输出：

```
匹配"网页抓取"的技能：

  web-summarizer (42星)
    将任意网页总结为要点
    https://fanghub.dev/skills/web-summarizer

  page-scraper (28星)
    从网页中提取结构化数据
    https://fanghub.dev/skills/page-scraper
```

### 发布

发布到FangHub将可通过以下命令进行：

```bash
openfang skill publish
```

此命令会验证清单、打包技能并将其上传到FangHub注册表。

---

## CLI命令

### 完整的技能命令参考

```bash
# 安装技能（本地目录、FangHub名称或Git URL）
openfang skill install <源>

# 列出所有已安装的技能
openfang skill list

# 移除已安装的技能
openfang skill remove <名称>

# 在FangHub上搜索技能
openfang skill search <查询>

# 创建新的技能脚手架（交互式）
openfang skill create
```

### 创建技能脚手架

```bash
openfang skill create
```

此交互式命令会提示输入：
- 技能名称
- 描述
- 运行时类型（python/node/wasm）

它会生成：

```
~/.openfang/skills/my-skill/
  skill.toml        # 预填充的清单文件
  src/
    main.py         # 起始入口点（适用于Python）
```

生成的入口点包含一个可工作的模板，该模板从标准输入读取JSON并向标准输出写入JSON。

### 在代理清单中使用技能

在代理清单的 `skills` 字段中引用技能：

```toml
name = "my-assistant"
version = "0.1.0"
description = "具有额外技能的助手"
author = "openfang"
module = "builtin:chat"
skills = ["web-summarizer", "data-analyzer"]

[model]
provider = "groq"
model = "llama-3.3-70b-versatile"

[capabilities]
tools = ["file_read", "web_fetch", "summarize_url"]
memory_read = ["*"]
memory_write = ["self.*"]
```

内核会在代理生成时加载技能工具和提示词，并将其与代理的基础能力合并。

---

## OpenClaw兼容性

OpenFang可以安装和运行OpenClaw格式的技能。技能安装器会自动检测OpenClaw技能（通过查找 `package.json` 和 `index.ts`/`index.js`）并进行转换。

### 自动转换

```bash
openfang skill install /path/to/openclaw-skill
```

如果目录包含OpenClaw风格的技能（Node.js包），OpenFang会：

1. 检测OpenClaw格式。
2. 从 `package.json` 生成 `skill.toml` 清单文件。
3. 将工具名称映射到OpenFang的约定。
4. 将技能复制到OpenFang技能目录。

### 手动转换

如果自动转换不生效，可以手动创建 `skill.toml`：

```toml
[skill]
name = "my-openclaw-skill"
version = "1.0.0"
description = "从OpenClaw转换而来"

[runtime]
type = "node"
entry = "index.js"

[[tools.provided]]
name = "my_tool"
description = "工具描述"
input_schema = { type = "object", properties = { input = { type = "string" } }, required = ["input"] }
```

将此文件与现有的 `index.js`/`index.ts` 放在一起，然后安装：

```bash
openfang skill install /path/to/skill-directory
```

通过 `openfang migrate --from openclaw` 导入的技能也会被扫描并在迁移报告中报告，同时提供手动重新安装的说明。

---

## 最佳实践

1. **保持技能聚焦**——一个技能应该做好一件事。
2. **声明最少需求**——只请求技能实际需要的工具和能力。
3. **使用描述性的工具名称**——LLM会读取工具名称和描述来决定何时使用它。
4. **提供清晰的输入模式**——为每个参数包含描述，以便LLM知道该传递什么。
5. **优雅地处理错误**——始终返回JSON错误对象，而不是崩溃。
6. **谨慎进行版本控制**——使用语义化版本控制；破坏性变更需要升级主版本号。
7. **使用多个代理进行测试**——验证你的技能是否适用于不同的代理模板和提供商。
8. **包含README文档**——记录设置步骤、依赖项和示例用法。