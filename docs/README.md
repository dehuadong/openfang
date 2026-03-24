# OpenFang 文档

欢迎阅读 OpenFang 文档。OpenFang 是开源的智能体操作系统——通过单一二进制文件集成 14 个 Rust 组件包、40 个通信通道、60 项功能技能、20 家 LLM 服务商、76 个 API 端点及 16 套安全系统。

---

## 快速开始

| 指南 | 描述 |
|-------|-------------|
| [新手指南](getting-started.md) | 安装部署、创建首个智能体、开启初次对话 |
| [配置指南](configuration.md) | 完整 `config.toml` 配置手册（含全部字段说明） |
| [命令行参考](cli-reference.md) | 全部命令及子命令示例详解 |
| [故障排查](troubleshooting.md) | 常见问题解答与诊断方案 |

## 核心概念

| 指南 | 描述 |
|-------|-------------|
| [系统架构](architecture.md) | 12 组件包结构、内核启动、智能体生命周期、记忆存储层 |
| [智能体模板](agent-templates.md) | 4 个性能层级共 30 个预置智能体 |
| [工作流](workflows.md) | 支持分支、扇出、循环与触发的多智能体管道 |
| [安全机制](security.md) | 16 套纵深防御安全体系 |

## 集成服务

| 指南 | 描述 |
|-------|-------------|
| [通道适配器](channel-adapters.md) | 40 个消息通道——配置指南与自定义适配器开发 |
| [LLM 服务商](providers.md) | 20 家服务商、51 种模型、23 个别名——配置与模型路由 |
| [功能技能](skill-development.md) | 60 项内置技能、自定义技能开发、FangHub 应用市场 |
| [MCP 与 A2A](mcp-a2a.md) | 模型上下文协议与智能体间协议集成 |

## 参考手册

| 指南 | 描述 |
|-------|-------------|
| [API 参考](api-reference.md) | 76 个 REST/WS/SSE 端点及请求响应示例 |
| [桌面应用](desktop.md) | Tauri 2.0 原生应用——构建指南与架构解析 |

## 发布与运维

| 指南 | 描述 |
|-------|-------------|
| [生产环境清单](production-checklist.md) | v0.1.0 版本发布前全流程检查——签名密钥、密钥管理、验证机制 |

## 扩展资源

| 资源 | 描述 |
|----------|-------------|
| [贡献指南](../CONTRIBUTING.md) | 开发环境配置、代码规范、提交要求 |
| [迁移指南](../MIGRATION.md) | 从 OpenClaw/LangChain/AutoGPT 迁移 |
| [安全政策](../SECURITY.md) | 安全策略与漏洞报告流程 |
| [更新日志](../CHANGELOG.md) | 版本说明与历史记录 |

---

## 速查手册

### 30 秒快速启动

```bash
export GROQ_API_KEY="您的密钥"
openfang init && openfang start
# 访问 http://127.0.0.1:4200
```

### 核心数据指标

| 指标 | 数量 |
|--------|-------|
| 组件包 | 14 |
| 智能体模板 | 30 |
| 消息通道 | 40 |
| 内置技能 | 60 |
| 内置工具 | 38 |
| LLM 服务商 | 20 |
| 模型目录 | 51 |
| 模型别名 | 23 |
| API 端点 | 76 |
| 安全系统 | 16 |
| 测试用例 | 967 |

### 关键路径

| 路径 | 描述 |
|------|-------------|
| `~/.openfang/config.toml` | 主配置文件 |
| `~/.openfang/data/openfang.db` | SQLite 数据库 |
| `~/.openfang/skills/` | 技能安装目录 |
| `~/.openfang/daemon.json` | 守护进程信息文件 |
| `agents/` | 智能体模板清单目录 |

### 核心环境变量

| 变量 | 服务商 |
|----------|----------|
| `ANTHROPIC_API_KEY` | Anthropic (Claude) |
| `OPENAI_API_KEY` | OpenAI (GPT-4o) |
| `GEMINI_API_KEY` | Google Gemini |
| `GROQ_API_KEY` | Groq (高速 Llama/Mixtral) |
| `DEEPSEEK_API_KEY` | DeepSeek |
| `XAI_API_KEY` | xAI (Grok) |

仅需配置任一服务商密钥即可开始使用。Groq 提供免费使用额度。