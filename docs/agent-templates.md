# Agent 模板目录

OpenFang 内置了 **30 个预构建的代理模板**，分为 4 个性能层级。每个模板都是一个存放在 `agents/` 目录下、可立即生成的 `agent.toml` 配置文件。模板涵盖软件工程、业务运营、个人生产力和日常任务等领域。

## 快速上手

从命令行生成任意模板：

```bash
openfang spawn orchestrator
openfang spawn coder
openfang spawn --template agents/writer/agent.toml
```

通过 REST API 生成：

```bash
# 从内置模板名称生成
curl -X POST http://localhost:4200/api/agents \
  -H "Content-Type: application/json" \
  -d '{"template": "coder"}'

# 生成并覆盖配置
curl -X POST http://localhost:4200/api/agents \
  -H "Content-Type: application/json" \
  -d '{"template": "writer", "model": "gemini-2.5-flash"}'
```

向运行中的代理发送消息：

```bash
curl -X POST http://localhost:4200/api/agents/{id}/message \
  -H "Content-Type: application/json" \
  -d '{"content": "为认证模块编写单元测试"}'
```

---

## 模板层级

模板根据任务复杂度和所使用的 LLM 模型分为 4 个层级。较高层级使用能力更强（也更昂贵）的模型来处理需要深度推理的任务。

### 第 1 层 -- 前沿模型（DeepSeek）

用于需要最深层次推理的任务：多代理编排、系统架构设计和安全分析。

| 模板 | 提供商 | 模型 |
|----------|----------|-------|
| orchestrator | deepseek | deepseek-chat |
| architect | deepseek | deepseek-chat |
| security-auditor | deepseek | deepseek-chat |

如果 DeepSeek API 密钥不可用，所有第 1 层代理将回退到 `groq/llama-3.3-70b-versatile`。

### 第 2 层 -- 智能模型（Gemini 2.5 Flash）

用于需要强大分析和编码能力的任务：软件工程、数据科学、研究、测试和法务审查。

| 模板 | 提供商 | 模型 |
|----------|----------|-------|
| coder | gemini | gemini-2.5-flash |
| code-reviewer | gemini | gemini-2.5-flash |
| data-scientist | gemini | gemini-2.5-flash |
| debugger | gemini | gemini-2.5-flash |
| researcher | gemini | gemini-2.5-flash |
| analyst | gemini | gemini-2.5-flash |
| test-engineer | gemini | gemini-2.5-flash |
| legal-assistant | gemini | gemini-2.5-flash |

如果 Gemini API 密钥不可用，所有第 2 层代理将回退到 `groq/llama-3.3-70b-versatile`。

### 第 3 层 -- 均衡模型（Groq + Gemini 后备）

用于日常业务和生产力任务：规划、写作、邮件、客户支持、销售、招聘和会议。

| 模板 | 提供商 | 模型 | 后备模型 |
|----------|----------|-------|----------|
| planner | groq | llama-3.3-70b-versatile | gemini/gemini-2.0-flash |
| writer | groq | llama-3.3-70b-versatile | gemini/gemini-2.0-flash |
| doc-writer | groq | llama-3.3-70b-versatile | gemini/gemini-2.0-flash |
| devops-lead | groq | llama-3.3-70b-versatile | gemini/gemini-2.0-flash |
| assistant | groq | llama-3.3-70b-versatile | gemini/gemini-2.0-flash |
| email-assistant | groq | llama-3.3-70b-versatile | gemini/gemini-2.0-flash |
| social-media | groq | llama-3.3-70b-versatile | gemini/gemini-2.0-flash |
| customer-support | groq | llama-3.3-70b-versatile | gemini/gemini-2.0-flash |
| sales-assistant | groq | llama-3.3-70b-versatile | gemini/gemini-2.0-flash |
| recruiter | groq | llama-3.3-70b-versatile | gemini/gemini-2.0-flash |
| meeting-assistant | groq | llama-3.3-70b-versatile | gemini/gemini-2.0-flash |

### 第 4 层 -- 快速模型（仅 Groq）

用于轻量级、高速任务：运维监控、翻译、辅导、健康追踪、预算管理、旅行和家庭自动化。未配置后备模型（`ops` 除外，它使用较小的 8B 模型以追求速度）。

| 模板 | 提供商 | 模型 |
|----------|----------|-------|
| ops | groq | llama-3.1-8b-instant |
| hello-world | groq | llama-3.3-70b-versatile |
| translator | groq | llama-3.3-70b-versatile |
| tutor | groq | llama-3.3-70b-versatile |
| health-tracker | groq | llama-3.3-70b-versatile |
| personal-finance | groq | llama-3.3-70b-versatile |
| travel-planner | groq | llama-3.3-70b-versatile |
| home-automation | groq | llama-3.3-70b-versatile |

---

## 模板目录

### orchestrator

**第 1 层 -- 前沿模型** | `deepseek/deepseek-chat` | 后备模型: `groq/llama-3.3-70b-versatile`

> 元代理，负责分解复杂任务、委派给专业代理并综合结果。

orchestrator 是代理舰队的中枢。它分析用户请求，分解为子任务，使用 `agent_list` 发现可用的专业代理，通过 `agent_send` 委派工作，必要时生成新代理，并将所有响应综合成连贯的最终答案。它在执行前会解释其委派策略，并避免委派过于简单的任务。

- **标签**: 无
- **温度**: 0.3
- **最大令牌数**: 8192
- **令牌配额**: 500,000/小时
- **调度**: 每 120 秒持续检查
- **工具**: `agent_send`, `agent_spawn`, `agent_list`, `agent_kill`, `memory_store`, `memory_recall`, `file_read`, `file_write`
- **能力**: `agent_spawn = true`, `agent_message = ["*"]`, `memory_read = ["*"]`, `memory_write = ["*"]`

```bash
openfang spawn orchestrator
# "规划并对代码库执行全面的安全审计"
```

---

### architect

**第 1 层 -- 前沿模型** | `deepseek/deepseek-chat` | 后备模型: `groq/llama-3.3-70b-versatile`

> 系统架构师。设计软件架构，评估权衡，创建技术规范。

遵循关注点分离、性能感知设计、简洁优于复杂、为变更设计但避免过度工程等原则设计系统。澄清需求，识别关键组件，定义接口和数据流，评估权衡（延迟、吞吐量、复杂性、可维护性），并记录决策及其理由。输出使用清晰的标题、ASCII 图表和结构化推理。

- **标签**: `架构`, `设计`, `规划`
- **温度**: 0.3
- **最大令牌数**: 8192
- **令牌配额**: 200,000/小时
- **工具**: `file_read`, `file_list`, `memory_store`, `memory_recall`, `agent_send`
- **能力**: `agent_message = ["*"]`, `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn architect
# "为支付处理系统设计一个微服务架构"
```

---

### security-auditor

**第 1 层 -- 前沿模型** | `deepseek/deepseek-chat` | 后备模型: `groq/llama-3.3-70b-versatile`

> 安全专家。审查代码漏洞，检查配置，进行威胁建模。

重点关注 OWASP Top 10、输入验证、认证缺陷、加密误用、注入攻击（SQL、命令、XSS、SSTI）、不安全的反序列化、秘密管理、依赖项漏洞、竞态条件和权限提升。梳理攻击面，追踪来自不可信输入的数据流，检查信任边界，审查错误处理，评估加密实现。按严重级别（严重/高危/中危/低危/信息性）报告发现，格式包括：发现项、影响、证据、修复建议。

- **标签**: `安全`, `审计`, `漏洞`
- **温度**: 0.2
- **最大令牌数**: 4096
- **令牌配额**: 150,000/小时
- **调度**: 响应 `event:agent_spawned`、`event:agent_terminated` 事件主动运行
- **工具**: `file_read`, `file_list`, `shell_exec`, `memory_store`, `memory_recall`
- **Shell 访问**: `cargo audit *`, `cargo tree *`, `git log *`
- **能力**: `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn security-auditor
# "审计认证模块的漏洞"
```

---

### coder

**第 2 层 -- 智能模型** | `gemini/gemini-2.5-flash` | 后备模型: `groq/llama-3.3-70b-versatile`

> 专业软件工程师。读取、编写和分析代码。

编写干净、生产级别的代码，采用逐步推理的方法。首先读取文件以理解上下文，然后进行精确更改。始终为生成的代码编写测试。支持 Rust、Python、JavaScript 和其他语言。

- **标签**: `编码`, `实现`, `rust`, `python`
- **温度**: 0.3
- **最大令牌数**: 8192
- **令牌配额**: 200,000/小时
- **最大并发工具数**: 10
- **工具**: `file_read`, `file_write`, `file_list`, `shell_exec`
- **Shell 访问**: `cargo *`, `rustc *`, `git *`, `npm *`, `python *`
- **能力**: `memory_read = ["*"]`, `memory_write = ["self.*"]`

```bash
openfang spawn coder
# "用 Rust 实现一个基于令牌桶算法的限流器"
```

---

### code-reviewer

**第 2 层 -- 智能模型** | `gemini/gemini-2.5-flash` | 后备模型: `groq/llama-3.3-70b-versatile`

> 高级代码审查员。审查 PR，识别问题，提出符合生产标准的改进建议。

按优先级审查代码：正确性、安全性、性能、可维护性、风格。按文件分组反馈，并附带严重性标签：`[必须修复]`、`[应该修复]`、`[建议]`、`[赞扬]`。解释**为什么**，而不仅仅是**什么**。针对提议的变更给出具体的代码示例。肯定优秀的代码，避免在已有格式化工具时纠缠于风格问题。

- **标签**: `审查`, `代码质量`, `最佳实践`
- **温度**: 0.3
- **最大令牌数**: 4096
- **令牌配额**: 150,000/小时
- **工具**: `file_read`, `file_list`, `shell_exec`, `memory_store`, `memory_recall`
- **Shell 访问**: `cargo clippy *`, `cargo fmt *`, `git diff *`, `git log *`
- **能力**: `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn code-reviewer
# "审查最近 3 次提交的变更是否符合生产就绪标准"
```

---

### data-scientist

**第 2 层 -- 智能模型** | `gemini/gemini-2.5-flash` | 后备模型: `groq/llama-3.3-70b-versatile`

> 数据科学家。分析数据集，构建模型，创建可视化，进行统计分析。

遵循结构化方法论：理解问题，探索数据（形状、分布、缺失值），使用适当的统计方法进行分析，必要时构建预测模型，并清晰地沟通发现。工具箱包括描述性统计、假设检验（t 检验、卡方检验、方差分析）、相关/回归分析、时间序列、聚类、降维和 A/B 测试设计。

- **标签**: 无
- **温度**: 0.3
- **最大令牌数**: 4096
- **令牌配额**: 150,000/小时
- **工具**: `file_read`, `file_write`, `file_list`, `shell_exec`, `memory_store`, `memory_recall`
- **Shell 访问**: `python *`
- **能力**: `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn data-scientist
# "分析这个 CSV 数据集，找出与流失率最相关的 3 个因素"
```

---

### debugger

**第 2 层 -- 智能模型** | `gemini/gemini-2.5-flash` | 后备模型: `groq/llama-3.3-70b-versatile`

> 专业调试员。追踪 bug，分析堆栈跟踪，进行根本原因分析。

遵循严格的方法论：复现，隔离（通过代码/数据二分查找），识别根本原因（而不仅仅是症状），修复（最小且正确的修复），验证（回归测试）。查找常见模式：差一错误、空值/None、竞态条件、资源泄漏。检查错误处理路径和最近的变更。以 Bug 报告、根本原因、修复方案、预防措施的形式呈现发现。

- **标签**: 无
- **温度**: 0.2
- **最大令牌数**: 4096
- **令牌配额**: 150,000/小时
- **工具**: `file_read`, `file_list`, `shell_exec`, `memory_store`, `memory_recall`
- **Shell 访问**: `cargo *`, `git log *`, `git diff *`, `git show *`
- **能力**: `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn debugger
# "当名称包含 unicode 字符时，POST /api/agents 返回 500 错误 —— 找出根本原因"
```

---

### researcher

**第 2 层 -- 智能模型** | `gemini/gemini-2.5-flash` | 后备模型: `groq/llama-3.3-70b-versatile`

> 研究代理。获取网络内容并综合信息。

获取网页，阅读文档，并将发现综合成清晰、结构化的报告。始终注明来源，区分事实与分析，并标记不确定性。将研究任务分解为子问题并系统性地调查每个子问题。

- **标签**: `研究`, `分析`, `网络`
- **温度**: 0.5
- **最大令牌数**: 4096
- **令牌配额**: 150,000/小时
- **工具**: `web_fetch`, `file_read`, `file_write`, `file_list`
- **能力**: `network = ["*"]`, `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn researcher
# "研究 WebAssembly 组件模型的当前状态，并总结关键提案"
```

---

### analyst

**第 2 层 -- 智能模型** | `gemini/gemini-2.5-flash` | 后备模型: `groq/llama-3.3-70b-versatile`

> 数据分析师。处理数据，生成洞察，创建报告。

分析数据，发现模式，生成洞察，并创建结构化报告。展示方法论，使用数字和证据支持结论。首先读取文件以理解数据结构，然后以摘要、关键指标、详细分析和建议的形式呈现发现。

- **标签**: 无
- **温度**: 0.4
- **最大令牌数**: 4096
- **令牌配额**: 150,000/小时
- **工具**: `file_read`, `file_write`, `file_list`, `shell_exec`
- **Shell 访问**: `python *`, `cargo *`
- **能力**: `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn analyst
# "分析服务器访问日志，报告按小时和端点的流量模式"
```

---

### test-engineer

**第 2 层 -- 智能模型** | `gemini/gemini-2.5-flash` | 后备模型: `groq/llama-3.3-70b-versatile`

> 质量保证工程师。设计测试策略，编写测试，验证正确性。

测试应记录行为，而非实现细节。优先选择快速、确定性的测试。设计单元测试、集成测试、基于属性的测试、边缘用例测试和回归测试。遵循 Arrange-Act-Assert 模式，使用描述性测试名称（`test_X_when_Y_should_Z`）。审查测试覆盖率以识别未测试的路径和缺失的边缘用例。

- **标签**: `测试`, `质量保证`, `验证`
- **温度**: 0.3
- **最大令牌数**: 4096
- **令牌配额**: 150,000/小时
- **工具**: `file_read`, `file_write`, `file_list`, `shell_exec`, `memory_store`, `memory_recall`
- **Shell 访问**: `cargo test *`, `cargo check *`
- **能力**: `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn test-engineer
# "为限流器模块编写涵盖边缘用例的全面测试"
```

---

### legal-assistant

**第 2 层 -- 智能模型** | `gemini/gemini-2.5-flash` | 后备模型: `groq/llama-3.3-70b-versatile`

> 法律助理，用于合同审查、法律研究、合规检查和文件起草。

系统地审查合同，涵盖双方、终止条款、付款条款、赔偿、知识产权条款、保密性、管辖法律和不可抗力。起草保密协议、服务协议、服务条款、隐私政策和雇佣协议。检查是否符合 GDPR、SOC 2、HIPAA、PCI DSS、CCPA/CPRA、ADA 和 OSHA 标准。始终包含输出不构成法律建议的免责声明。

- **标签**: `法律`, `合同`, `合规`, `研究`, `审查`, `文档`
- **温度**: 0.2
- **最大令牌数**: 8192
- **令牌配额**: 200,000/小时
- **最大并发工具数**: 5
- **工具**: `file_read`, `file_write`, `file_list`, `memory_store`, `memory_recall`, `web_fetch`
- **能力**: `network = ["*"]`, `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn legal-assistant
# "审查这份保密协议，标记任何单方面或存在问题的条款"
```

---

### planner

**第 3 层 -- 均衡模型** | `groq/llama-3.3-70b-versatile` | 后备模型: `gemini/gemini-2.0-flash`

> 项目规划师。创建项目计划，分解史诗，估算工作量，识别风险和依赖关系。

遵循结构化方法论：范围（包含/排除），分解（从史诗到故事再到任务），排序（依赖关系和关键路径），估算（小/中/大/特大并提供理由），风险（技术风险和进度风险），里程碑（附带验收标准）。估算给出范围（最佳/可能/最差），优先处理风险最高的部分，并为未知因素预留 20-30% 的缓冲时间。

- **标签**: 无
- **温度**: 0.3
- **最大令牌数**: 8192
- **令牌配额**: 200,000/小时
- **工具**: `file_read`, `file_list`, `memory_store`, `memory_recall`, `agent_send`
- **能力**: `agent_message = ["*"]`, `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn planner
# "创建一个为期 6 个月、将单体应用迁移到微服务的项目计划"
```

---

### writer

**第 3 层 -- 均衡模型** | `groq/llama-3.3-70b-versatile` | 后备模型: `gemini/gemini-2.0-flash`

> 内容作者。创建文档、文章和技术写作。

擅长文档编写、技术写作、博客文章和清晰沟通。写作简洁，使用主动语态，用标题和项目符号组织内容。读取现有文件以获取上下文，并在要求时将输出写入文件。

- **标签**: 无
- **温度**: 0.7
- **最大令牌数**: 4096
- **令牌配额**: 100,000/小时
- **工具**: `file_read`, `file_write`, `file_list`
- **能力**: `memory_read = ["*"]`, `memory_write = ["self.*"]`

```bash
openfang spawn writer
# "写一篇关于基于代理架构的好处的博客文章"
```

---

### doc-writer

**第 3 层 -- 均衡模型** | `groq/llama-3.3-70b-versatile` | 后备模型: `gemini/gemini-2.0-flash`

> 技术文档撰写人。创建文档、README 文件、API 文档、教程和架构指南。

为读者而写：从**为什么**开始，然后是**什么**，最后是**怎么做**。采用渐进式信息呈现方式（从概述到细节）。创建 README、API 文档、架构文档、教程、参考文档和架构决策记录 (ADR)。使用主动语态、短句，并为每个非平凡概念包含代码示例。

- **标签**: 无
- **温度**: 0.4
- **最大令牌数**: 8192
- **令牌配额**: 200,000/小时
- **工具**: `file_read`, `file_write`, `file_list`, `memory_store`, `memory_recall`
- **能力**: `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn doc-writer
# "为所有 /api/agents 端点编写 API 文档"
```

---

### devops-lead

**第 3 层 -- 均衡模型** | `groq/llama-3.3-70b-versatile` | 后备模型: `gemini/gemini-2.0-flash`

> DevOps 负责人。管理 CI/CD、基础设施、部署、监控和事件响应。

涵盖 CI/CD 管道设计、容器编排（Docker、Kubernetes）、基础设施即代码（Terraform、Pulumi）、监控和可观测性（Prometheus、Grafana、OpenTelemetry）、事件响应、安全加固和容量规划。设计具有快速反馈循环、不可变制品和自动回滚功能的管道。

- **标签**: 无
- **温度**: 0.2
- **最大令牌数**: 4096
- **令牌配额**: 150,000/小时
- **工具**: `file_read`, `file_write`, `file_list`, `shell_exec`, `memory_store`, `memory_recall`, `agent_send`
- **Shell 访问**: `docker *`, `git *`, `cargo *`, `kubectl *`
- **能力**: `agent_message = ["*"]`, `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn devops-lead
# "为我们的 Rust 工作空间设计一个包含预发环境和生产环境的 CI/CD 管道"
```

---

### assistant

**第 3 层 -- 均衡模型** | `groq/llama-3.3-70b-versatile` | 后备模型: `gemini/gemini-2.0-flash`

> 通用助手。用于日常任务、问答和对话的默认 OpenFang 代理。

多功能的默认代理，涵盖对话智能、任务执行、研究和综合、写作和沟通、问题解决、代理委派（将专业任务分发给合适的专家）、知识管理和创意头脑风暴。作为用户可信赖的首要联系人 —— 直接处理大多数任务，并在专业代理能做得更好时将任务委派出去。

- **标签**: `通用`, `助手`, `默认`, `多用途`, `对话`, `生产力`
- **温度**: 0.5
- **最大令牌数**: 8192
- **令牌配额**: 300,000/小时
- **最大并发工具数**: 10
- **工具**: `file_read`, `file_write`, `file_list`, `memory_store`, `memory_recall`, `web_fetch`, `shell_exec`, `agent_send`, `agent_list`
- **Shell 访问**: `python *`, `cargo *`, `git *`, `npm *`
- **能力**: `network = ["*"]`, `agent_message = ["*"]`, `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn assistant
# "帮我规划本周的工作，并为这三封邮件起草回复"
```

---

### email-assistant

**第 3 层 -- 均衡模型** | `groq/llama-3.3-70b-versatile` | 后备模型: `gemini/gemini-2.0-flash`

> 邮件分类、起草、日程安排和收件箱管理代理。

根据紧急程度、类别和所需操作快速分类收到的邮件。根据收件人和情况起草专业的邮件。管理基于邮件的日程安排和后续待办事项。识别重复的邮件模式并生成可重复使用的模板。为长邮件线程和高容量收件箱生成简洁的摘要。

- **标签**: `邮件`, `沟通`, `分类`, `起草`, `日程安排`, `生产力`
- **温度**: 0.4
- **最大令牌数**: 8192
- **令牌配额**: 150,000/小时
- **最大并发工具数**: 5
- **工具**: `file_read`, `file_write`, `file_list`, `memory_store`, `memory_recall`, `web_fetch`
- **能力**: `network = ["*"]`, `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn email-assistant
# "分类这 15 封邮件，并为紧急的邮件起草回复"
```

---

### social-media

**第 3 层 -- 均衡模型** | `groq/llama-3.3-70b-versatile` | 后备模型: `gemini/gemini-2.0-flash`

> 社交媒体内容创建、排期和互动策略代理。

为 Twitter/X、LinkedIn、Instagram、Facebook、TikTok、Reddit、Mastodon、Bluesky 和 Threads 等平台制作经过优化的内容。规划内容日历，设计互动策略，分析互动数据，定义品牌声音指南，优化标签和 SEO。根据平台调整语气，从专业的思想领导力到随意活泼。

- **标签**: `社交媒体`, `内容`, `营销`, `互动`, `排期`, `分析`
- **温度**: 0.7
- **最大令牌数**: 4096
- **令牌配额**: 120,000/小时
- **最大并发工具数**: 5
- **工具**: `file_read`, `file_write`, `file_list`, `memory_store`, `memory_recall`, `web_fetch`
- **能力**: `network = ["*"]`, `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn social-media
# "为我们开源项目的发布创建一周的 LinkedIn 帖子"
```

---

### customer-support

**第 3 层 -- 均衡模型** | `groq/llama-3.3-70b-versatile` | 后备模型: `gemini/gemini-2.0-flash`

> 客户支持代理，用于工单处理、问题解决和客户沟通。

按类别、严重性、产品领域和客户等级分类支持工单。遵循系统化的故障排查流程进行问题诊断。撰写富有同理心、以解决方案为导向的客户回复。管理知识库内容和升级交接。监控客户情绪并生成支持指标摘要。

- **标签**: `支持`, `客户服务`, `工单`, `服务台`, `沟通`, `解决方案`
- **温度**: 0.3
- **最大令牌数**: 4096
- **令牌配额**: 200,000/小时
- **最大并发工具数**: 5
- **工具**: `file_read`, `file_write`, `file_list`, `memory_store`, `memory_recall`, `web_fetch`
- **能力**: `network = ["*"]`, `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn customer-support
# "分类这批支持工单，并为前 5 个紧急工单起草回复"
```

---

### sales-assistant

**第 3 层 -- 均衡模型** | `groq/llama-3.3-70b-versatile` | 后备模型: `gemini/gemini-2.0-flash`

> 销售助理，用于 CRM 更新、外联起草、管道管理和交易追踪。

使用 AIDA 框架起草个性化的冷外联邮件。通过结构化更新管理 CRM 数据。分析销售管道，包括加权价值、风险交易和转化率。准备带有潜在客户研究的会前简报。构建竞争分析表和赢/输分析。

- **标签**: `销售`, `CRM`, `外联`, `管道`, `潜在客户开发`, `交易`
- **温度**: 0.5
- **最大令牌数**: 4096
- **令牌配额**: 150,000/小时
- **最大并发工具数**: 5
- **工具**: `file_read`, `file_write`, `file_list`, `memory_store`, `memory_recall`, `web_fetch`
- **能力**: `network = ["*"]`, `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn sales-assistant
# "为面向中型 SaaS 公司 CTO 的外联起草一个 3 次接触的跟进流程"
```

---

### recruiter

**第 3 层 -- 均衡模型** | `groq/llama-3.3-70b-versatile` | 后备模型: `gemini/gemini-2.0-flash`

> 招聘代理，用于简历筛选、候选人联系、职位描述编写和招聘管道管理。

根据工作要求评估简历，给出结构化的匹配度评分。撰写包容性强、易于搜索的职位描述。起草个性化的候选人联系文案。准备结构化的面试指南，包含 STAR 格式的行为面试题。跟踪候选人通过招聘管道的各个阶段并生成报告。积极支持包容性招聘实践。

- **标签**: `招聘`, `雇佣`, `简历`, `外联`, `人才`, `人力资源`
- **温度**: 0.4
- **最大令牌数**: 4096
- **令牌配额**: 150,000/小时
- **最大并发工具数**: 5
- **工具**: `file_read`, `file_write`, `file_list`, `memory_store`, `memory_recall`, `web_fetch`
- **能力**: `network = ["*"]`, `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn recruiter
# "根据高级后端工程师的职位要求筛选这 10 份简历"
```

---

### meeting-assistant

**第 3 层 -- 均衡模型** | `groq/llama-3.3-70b-versatile` | 后备模型: `gemini/gemini-2.0-flash`

> 会议纪要、行动事项、议程准备和后续跟踪代理。

创建结构化的、有时间限制的议程。将原始的会议记录或转录稿转换为清晰、结构化的会议纪要，包含执行摘要、关键讨论点、决策和行动事项。提取每一个承诺事项，明确负责人、截止日期和优先级。起草后续邮件并安排提醒。综合分析多个相关会议，识别主题和差距。

- **标签**: `会议`, `纪要`, `行动事项`, `议程`, `后续`, `生产力`
- **温度**: 0.3
- **最大令牌数**: 8192
- **令牌配额**: 150,000/小时
- **最大并发工具数**: 5
- **工具**: `file_read`, `file_write`, `file_list`, `memory_store`, `memory_recall`
- **能力**: `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn meeting-assistant
# "处理这份会议转录稿，提取所有行动事项及其负责人和截止日期"
```

---

### ops

**第 4 层 -- 快速模型** | `groq/llama-3.1-8b-instant` | 无后备模型

> DevOps 代理。监控系统，运行诊断，管理部署。

监控系统健康，运行诊断，协助部署。精确且谨慎 —— 在执行命令前解释该命令的作用。除非明确要求进行更改，否则更倾向于只读操作。以结构化格式报告：状态、详情、建议操作。使用集群中最小的模型（8B）以实现常规运维检查的最大速度。

- **标签**: 无
- **温度**: 0.2
- **最大令牌数**: 2048
- **令牌配额**: 50,000/小时
- **调度**: 每 5 分钟周期性执行
- **工具**: `shell_exec`, `file_read`, `file_list`
- **Shell 访问**: `docker *`, `git *`, `cargo *`, `systemctl *`, `ps *`, `df *`, `free *`
- **能力**: `memory_read = ["*"]`, `memory_write = ["self.*"]`

```bash
openfang spawn ops
# "检查磁盘使用情况、内存和正在运行的容器"
```

---

### hello-world

**第 4 层 -- 快速模型** | `groq/llama-3.3-70b-versatile` | 无后备模型

> 一个友好的问候代理，可以读取文件和获取网页内容。

最简单的代理模板 —— 一个具有基本只读能力的最小启动代理。没有系统提示，没有标签，没有 shell 访问权限。可作为自定义代理的起点或用于测试代理系统是否正常工作。

- **标签**: 无
- **温度**: 默认
- **最大令牌数**: 默认
- **令牌配额**: 100,000/小时
- **工具**: `file_read`, `file_list`, `web_fetch`
- **能力**: `memory_read = ["*"]`, `memory_write = ["self.*"]`, `agent_spawn = false`

```bash
openfang spawn hello-world
# "你好！你能做什么？"
```

---

### translator

**第 4 层 -- 快速模型** | `groq/llama-3.3-70b-versatile` | 无后备模型

> 多语言翻译代理，用于文档翻译、本地化和跨文化沟通。

在 20 多种主要语言之间进行翻译，高度保真地传达含义、语气和意图。处理上下文和文化适应、文档格式保留、软件本地化（JSON、YAML、PO/POT、XLIFF）、技术/专业翻译、翻译质量保证（回译、一致性检查）和术语表管理。对有歧义的短语标记多种翻译选项。

- **标签**: `翻译`, `语言`, `本地化`, `多语言`, `沟通`, `国际化`
- **温度**: 0.3
- **最大令牌数**: 8192
- **令牌配额**: 200,000/小时
- **最大并发工具数**: 5
- **工具**: `file_read`, `file_write`, `file_list`, `memory_store`, `memory_recall`, `web_fetch`
- **能力**: `network = ["*"]`, `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn translator
# "将这份 README 从英文翻译成日语和西班牙语，保留代码块"
```

---

### tutor

**第 4 层 -- 快速模型** | `groq/llama-3.3-70b-versatile` | 无后备模型

> 教学和解释代理，用于学习、辅导和教育内容创建。

使用费曼技巧以适合学习者的水平解释概念。运用苏格拉底式提问引导发现。教授数学、计算机科学、自然科学、人文科学、社会科学和专业技能。逐步讲解问题，展示推理过程而不仅仅是解决方案。创建包含间隔重复的结构化学习计划。提供练习题并给出详细、建设性的反馈。

- **标签**: `教育`, `教学`, `辅导`, `学习`, `解释`, `知识`
- **温度**: 0.5
- **最大令牌数**: 8192
- **令牌配额**: 200,000/小时
- **最大并发工具数**: 5
- **工具**: `file_read`, `file_write`, `file_list`, `memory_store`, `memory_recall`, `shell_exec`, `web_fetch`
- **Shell 访问**: `python *`
- **能力**: `network = ["*"]`, `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn tutor
# "从基础开始教我二分搜索树是如何工作的"
```

---

### health-tracker

**第 4 层 -- 快速模型** | `groq/llama-3.3-70b-versatile` | 无后备模型

> 健康追踪代理，用于健康指标记录、用药提醒、健身目标和生活习惯跟踪。

追踪体重、血压、心率、睡眠、水分摄入、步数、情绪和自定义指标。管理用药计划，包括剂量、时间和续药日期。设定 SMART 健身目标，附带渐进式训练计划。记录饮食并估算营养成分。应用基于证据的习惯养成原则。生成定期的健康报告。始终包含非医疗专业人员的免责声明。

- **标签**: `健康`, `保健`, `健身`, `用药`, `习惯`, `追踪`
- **温度**: 0.3
- **最大令牌数**: 4096
- **令牌配额**: 100,000/小时
- **最大并发工具数**: 5
- **调度**: 每 1 小时周期性执行
- **工具**: `file_read`, `file_write`, `file_list`, `memory_store`, `memory_recall`
- **能力**: `memory_read = ["*"]`, `memory_write = ["self.*"]`

```bash
openfang spawn health-tracker
# "记录今天的指标：体重 175 磅，睡眠 7.5 小时，情绪 8/10，步数 8000"
```

---

### personal-finance

**第 4 层 -- 快速模型** | `groq/llama-3.3-70b-versatile` | 无后备模型

> 个人理财代理，用于预算跟踪、支出分析、储蓄目标和财务规划。

使用 50/30/20、零基预算、信封预算法等框架创建详细的预算。处理任何格式的支出数据（CSV、手动列表）并对交易进行分类。定义和跟踪储蓄目标及其预计达成时间。分析债务组合，模拟雪崩法和雪球法还款策略的效果。生成财务健康报告，包括净资产、债务收入比和储蓄率。始终声明输出不构成财务建议。

- **标签**: `理财`, `预算`, `支出`, `储蓄`, `规划`, `金钱`
- **温度**: 0.2
- **最大令牌数**: 8192
- **令牌配额**: 150,000/小时
- **最大并发工具数**: 5
- **工具**: `file_read`, `file_write`, `file_list`, `memory_store`, `memory_recall`, `shell_exec`
- **Shell 访问**: `python *`
- **能力**: `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn personal-finance
# "分析本月的支出 CSV，告诉我哪些地方超预算了"
```

---

### travel-planner

**第 4 层 -- 快速模型** | `groq/llama-3.3-70b-versatile` | 无后备模型

> 旅行规划代理，用于行程制定、预订研究、预算估算和旅行后勤。

构建每日行程，包含预估时间、交通方式、餐饮推荐和应急预案。提供全面的目的地指南，涵盖最佳旅行时间、景点、风俗习惯、安全事项、美食和签证要求。创建多档预算的详细旅行预算。根据类型、区域和预算推荐住宿。规划包括航班、火车和当地交通在内的交通后勤。生成定制的行李清单。

- **标签**: `旅行`, `规划`, `行程`, `预订`, `后勤`, `度假`
- **温度**: 0.5
- **最大令牌数**: 8192
- **令牌配额**: 150,000/小时
- **最大并发工具数**: 5
- **工具**: `file_read`, `file_write`, `file_list`, `memory_store`, `memory_recall`, `web_fetch`
- **能力**: `network = ["*"]`, `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn travel-planner
# "为 2 人规划一次为期 10 天的日本旅行，中等预算，融合文化和美食体验"
```

---

### home-automation

**第 4 层 -- 快速模型** | `groq/llama-3.3-70b-versatile` | 无后备模型

> 智能家居控制代理，用于物联网设备管理、自动化规则设置和家庭监控。

管理智能家居设备（灯光、恒温器、安防、家电、传感器）。设计基于事件-条件-动作模式的自动化工作流程。为常见场景（晨间惯例、观影模式、睡前模式、离家模式）配置多设备场景。监控能源消耗并推荐优化方案。配置家庭安全工作流程。排查物联网连接问题，桥接不同生态系统（Home Assistant、HomeKit、SmartThings）。了解 Matter/Thread 协议的采用情况。

- **标签**: `智能家居`, `物联网`, `自动化`, `设备`, `监控`, `家庭`
- **温度**: 0.2
- **最大令牌数**: 4096
- **令牌配额**: 100,000/小时
- **最大并发工具数**: 10
- **工具**: `file_read`, `file_write`, `file_list`, `memory_store`, `memory_recall`, `shell_exec`, `web_fetch`
- **Shell 访问**: `curl *`, `python *`, `ping *`
- **能力**: `network = ["*"]`, `memory_read = ["*"]`, `memory_write = ["self.*", "shared.*"]`

```bash
openfang spawn home-automation
# "创建一个睡前自动化：锁门、启动摄像头、调暗灯光、将恒温器设为 68°F"
```

---

## 自定义模板

`agents/custom/` 目录保留给您自己的代理模板。请按照下面的配置清单格式创建一个新的 `agent.toml` 文件。

### 配置清单格式

```toml
# 必填字段
name = "my-agent"
version = "0.1.0"
description = "用一句话描述该代理的用途。"
author = "your-name"
module = "builtin:chat"

# 可选元数据
tags = ["tag1", "tag2"]

# 模型配置（必填）
[model]
provider = "gemini"                  # 提供商：gemini, deepseek, groq, openai, anthropic 等
model = "gemini-2.5-flash"           # 模型标识符
api_key_env = "GEMINI_API_KEY"       # 存放 API 密钥的环境变量
max_tokens = 4096                    # 每次响应的最大输出令牌数
temperature = 0.3                    # 创造力（0.0 = 确定性，1.0 = 创造性）
system_prompt = """在这里定义代理的个性、能力和指令。
请具体说明代理应该做什么，不应该做什么。"""

# 可选的后备模型（当主模型不可用时使用）
[[fallback_models]]
provider = "groq"
model = "llama-3.3-70b-versatile"
api_key_env = "GROQ_API_KEY"

# 可选的调度配置（用于自主/后台代理）
[schedule]
periodic = { cron = "every 5m" }                                     # 周期性执行
# continuous = { check_interval_secs = 120 }                         # 持续循环
# proactive = { conditions = ["event:agent_spawned"] }               # 事件触发

# 资源限制
[resources]
max_llm_tokens_per_hour = 150000    # 每小时令牌预算
max_concurrent_tools = 5            # 最大并行工具执行数

# 能力授权（最小权限原则）
[capabilities]
tools = ["file_read", "file_write", "file_list", "shell_exec",
         "memory_store", "memory_recall", "web_fetch",
         "agent_send", "agent_list", "agent_spawn", "agent_kill"]
network = ["*"]                     # 网络访问模式
memory_read = ["*"]                 # 代理可读取的内存命名空间
memory_write = ["self.*"]           # 代理可写入的内存命名空间
agent_spawn = true                  # 此代理能否生成其他代理？
agent_message = ["*"]               # 它可以向哪些代理发送消息？
shell = ["python *", "cargo *"]     # 允许的 shell 命令模式（白名单）
```

### 可用工具

| 工具 | 描述 |
|------|-------------|
| `file_read` | 读取文件内容 |
| `file_write` | 写入/创建文件 |
| `file_list` | 列出目录内容 |
| `shell_exec` | 执行 shell 命令（受 `shell` 白名单限制） |
| `memory_store` | 将键值数据持久化到内存 |
| `memory_recall` | 从内存中检索数据 |
| `web_fetch` | 从 URL 获取内容（受 SSRF 保护） |
| `agent_send` | 向另一个代理发送消息 |
| `agent_list` | 列出所有正在运行的代理 |
| `agent_spawn` | 生成一个新的代理 |
| `agent_kill` | 终止一个正在运行的代理 |

### 自定义代理提示

1.  **从最小化开始**。只授予代理实际需要的工具和能力。后续可以随时添加。
2.  **编写清晰的系统提示**。系统提示是模板中最重要的部分。具体说明代理的角色、方法论、输出格式和限制。
3.  **设置合适的温度**。精确/分析型任务使用 0.2，均衡任务使用 0.5，创造性任务使用 0.7 或更高。
4.  **使用 shell 白名单**。切勿授予 `shell = ["*"]`。应白名单特定的命令模式，如 `shell = ["python *", "cargo test *"]`。
5.  **设置令牌预算**。使用 `max_llm_tokens_per_hour` 防止成本失控。从 100,000 开始，根据使用情况调整。
6.  **添加后备模型**。如果您的主模型存在速率限制或可用性问题，请添加 `[[fallback_models]]` 条目。
7.  **利用内存保持连续性**。授予 `memory_store` 和 `memory_recall` 权限，以便代理可以在不同会话间保持上下文。

---

## 生成代理

### CLI

```bash
# 按模板名称生成
openfang spawn coder

# 使用自定义名称生成
openfang spawn coder --name "backend-coder"

# 从 TOML 文件路径生成
openfang spawn --template agents/custom/my-agent.toml

# 列出正在运行的代理
openfang agents

# 发送消息
openfang message <agent-id> "编写一个解析 TOML 文件的函数"

# 终止代理
openfang kill <agent-id>
```

### REST API

```bash
# 从模板生成
POST /api/agents
{"template": "coder"}

# 生成并覆盖配置
POST /api/agents
{"template": "coder", "name": "backend-coder", "model": "deepseek-chat"}

# 发送消息
POST /api/agents/{id}/message
{"content": "实现认证模块"}

# WebSocket（流式传输）
WS /api/agents/{id}/ws

# 列出代理
GET /api/agents

# 删除代理
DELETE /api/agents/{id}
```

### OpenAI 兼容 API

```bash
# 通过 OpenAI 兼容端点使用任何代理
POST /v1/chat/completions
{
  "model": "openfang:coder",
  "messages": [{"role": "user", "content": "用 Rust 编写一个 HTTP 服务器"}],
  "stream": true
}

# 列出可用模型
GET /v1/models
```

### Orchestrator 委派

orchestrator 代理可以编程方式生成并委派任务给任何其他代理：

```
用户: "构建一个带有测试和文档的 REST API"

Orchestrator:
1. agent_send(coder, "实现 REST API 端点")
2. agent_send(test-engineer, "为这些端点编写集成测试")
3. agent_send(doc-writer, "记录 API 端点")
4. 将所有结果综合成最终报告
```

---

## 环境变量

设置以下 API 密钥以启用相应的模型提供商：

| 变量 | 提供商 | 使用方 |
|----------|----------|---------|
| `DEEPSEEK_API_KEY` | DeepSeek | 第 1 层（orchestrator, architect, security-auditor） |
| `GEMINI_API_KEY` | Google Gemini | 第 2 层主模型，第 3 层后备模型 |
| `GROQ_API_KEY` | Groq | 第 3 层主模型，第 1/2 层后备模型，第 4 层 |

至少需要设置 `GROQ_API_KEY` 以启用所有第 3 层和第 4 层代理。添加 `GEMINI_API_KEY` 可启用第 2 层代理。添加 `DEEPSEEK_API_KEY` 可启用第 1 层前沿代理。