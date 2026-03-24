# 生产发布检查清单

在标记 `v0.1.0` 版本并交付给用户之前必须完成的所有事项。项目按依赖关系排序——请自上而下逐一完成。

---

## 1. 生成 Tauri 签名密钥对

**状态：** 阻塞性——没有此步骤，自动更新将无法工作。用户将永远无法收到更新。

Tauri 更新器需要 Ed25519 密钥对。私钥用于签署每个发布包，公钥嵌入到应用二进制文件中，以便验证更新。

```bash
# 安装 Tauri CLI（如果尚未安装）
cargo install tauri-cli --locked

# 生成密钥对
cargo tauri signer generate -w ~/.tauri/openfang.key
```

该命令将输出：

```
您的公钥已成功生成：
dW50cnVzdGVkIGNvb...  <-- 复制此内容

您的私钥已保存至：~/.tauri/openfang.key
```

保存好这两个值。步骤 2 和 3 中需要用到它们。

---

## 2. 在 `tauri.conf.json` 中设置公钥

**状态：** 阻塞性——构建前必须替换占位符。

打开 `crates/openfang-desktop/tauri.conf.json` 并替换：

```json
"pubkey": "请替换为生成的公钥占位符"
```

替换为步骤 1 中生成的实际公钥字符串：

```json
"pubkey": "dW50cnVzdGVkIGNvb..."
```

---

## 3. 添加 GitHub 仓库密钥

**状态：** 阻塞性——缺少这些密钥，CI/CD 发布流程将失败。

进入 **GitHub 仓库 → Settings → Secrets and variables → Actions → New repository secret** 并添加：

| 密钥名称 | 值 | 是否必需 |
|---|---|---|
| `TAURI_SIGNING_PRIVATE_KEY` | `~/.tauri/openfang.key` 文件的内容 | 是 |
| `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | 生成密钥时设置的密码（或空字符串） | 是 |

### 可选——macOS 代码签名

没有这些，macOS 用户会看到"来自未识别开发者的应用"警告。需要 Apple 开发者账户（每年 99 美元）。

| 密钥名称 | 值 |
|---|---|
| `APPLE_CERTIFICATE` | Base64 编码的 `.p12` 证书文件 |
| `APPLE_CERTIFICATE_PASSWORD` | .p12 文件的密码 |
| `APPLE_SIGNING_IDENTITY` | 例如 `开发者 ID 应用程序：您的姓名 (团队ID)` |
| `APPLE_ID` | 您的 Apple ID 邮箱 |
| `APPLE_PASSWORD` | 来自 appleid.apple.com 的应用专用密码 |
| `APPLE_TEAM_ID` | 您的 10 字符团队 ID |

生成 base64 证书：
```bash
base64 -i Certificates.p12 | pbcopy
```

### 可选——Windows 代码签名

没有此项，Windows SmartScreen 可能会警告用户。需要 EV 代码签名证书。

在 `tauri.conf.json` 的 `bundle.windows` 下设置 `certificateThumbprint`，并在 CI 中将证书添加到 Windows 运行器。

---

## 4. 创建图标资源

**状态：** 验证——图标可能是占位符。

以下图标文件必须存在于 `crates/openfang-desktop/icons/` 目录中：

| 文件 | 尺寸 | 用途 |
|---|---|---|
| `icon.png` | 1024x1024 | 源图标，用于生成 macOS .icns |
| `icon.ico` | 多尺寸 | Windows 任务栏、安装程序 |
| `32x32.png` | 32x32 | 系统托盘、小尺寸场景 |
| `128x128.png` | 128x128 | 应用程序列表 |
| `128x128@2x.png` | 256x256 | 高DPI/视网膜显示屏 |

验证它们是真正的品牌图标（而非 Tauri 默认图标）。从单个源 SVG 生成：

```bash
# 使用 ImageMagick
convert icon.svg -resize 1024x1024 icon.png
convert icon.svg -resize 32x32 32x32.png
convert icon.svg -resize 128x128 128x128.png
convert icon.svg -resize 256x256 128x128@2x.png
convert icon.svg -resize 256x256 -define icon:auto-resize=256,128,64,48,32,16 icon.ico
```

---

## 5. 设置 `openfang.sh` 域名

**状态：** 对安装脚本而言是阻塞性——用户运行 `curl -sSf https://openfang.sh | sh`。

选项：
- **GitHub Pages**：将 `openfang.sh` 指向一个 GitHub Pages 站点，该站点将 `/` 重定向到 `scripts/install.sh`，将 `/install.ps1` 重定向到仓库最新发布的 `scripts/install.ps1`。
- **Cloudflare Workers / Vercel**：提供安装脚本，并设置正确的 `Content-Type: text/plain` 头。
- **GitHub 原始文件重定向**：使用 `openfang.sh` 作为 CNAME 指向 `raw.githubusercontent.com/RightNow-AI/openfang/main/scripts/install.sh`（不太可靠）。

安装脚本引用：
- `https://openfang.sh` → 提供 `scripts/install.sh`
- `https://openfang.sh/install.ps1` → 提供 `scripts/install.ps1`

在域名设置完成前，用户可通过以下方式安装：
```bash
curl -sSf https://raw.githubusercontent.com/RightNow-AI/openfang/main/scripts/install.sh | sh
```

---

## 6. 验证 Dockerfile 构建

**状态：** 验证——Dockerfile 必须能生成可工作的镜像。

```bash
docker build -t openfang:local .
docker run --rm openfang:local --version
docker run --rm -p 4200:4200 -v openfang-data:/data openfang:local start
```

确认：
- 二进制文件运行并打印版本号
- `start` 命令启动内核和 API 服务器
- 端口 4200 可访问
- `/data` 卷在容器重启后数据持久化

---

## 7. 本地验证安装脚本

**状态：** 发布前验证。

### Linux/macOS
```bash
# 针对真实的 GitHub 发布版本测试（在第一个标签之后）
bash scripts/install.sh

# 或仅测试语法
bash -n scripts/install.sh
shellcheck scripts/install.sh
```

### Windows (PowerShell)
```powershell
# 针对真实的 GitHub 发布版本测试（在第一个标签之后）
powershell -ExecutionPolicy Bypass -File scripts/install.ps1

# 或仅检查语法
pwsh -NoProfile -Command "Get-Content scripts/install.ps1 | Out-Null"
```

### Docker 冒烟测试
```bash
docker build -f scripts/docker/install-smoke.Dockerfile .
```

---

## 8. 编写 v0.1.0 版本的 CHANGELOG.md

**状态：** 验证——确认它涵盖了所有已发布的功能。

发布工作流程会在每个 GitHub 发布的正文中包含指向 `CHANGELOG.md` 的链接。确保该文件存在于仓库根目录，并涵盖：

- 所有 14 个 crate 及其功能
- 关键特性：40 个通道、60 项技能、20 个提供商、51 个模型
- 安全系统（9 项 SOTA + 7 个关键修复）
- 带有自动更新功能的桌面应用
- 从 OpenClaw 的迁移路径
- Docker 和 CLI 安装选项

---

## 9. 首次发布——打标签并推送

完成步骤 1-8 后：

```bash
# 确保各处版本号一致
grep '"version"' crates/openfang-desktop/tauri.conf.json
grep '^version' Cargo.toml

# 提交任何最终更改
git add -A
git commit -m "chore: 准备 v0.1.0 版本发布"

# 打标签并推送
git tag v0.1.0
git push origin main --tags
```

这将触发发布工作流程，该流程会：
1. 为 4 个目标平台构建桌面安装程序（Linux、macOS x86、macOS ARM、Windows）
2. 为自动更新器生成已签名的 `latest.json`
3. 为 5 个目标平台构建 CLI 二进制文件
4. 构建并推送多架构 Docker 镜像
5. 创建包含所有构件的 GitHub Release

---

## 10. 发布后验证

发布工作流程完成后（约 15-30 分钟）：

### GitHub 发布页面
- [ ] `.msi` 和 `.exe` 文件存在（Windows 桌面）
- [ ] `.dmg` 文件存在（macOS 桌面）
- [ ] `.AppImage` 和 `.deb` 文件存在（Linux 桌面）
- [ ] `latest.json` 文件存在（自动更新器清单）
- [ ] CLI `.tar.gz` 压缩包存在（5 个目标平台）
- [ ] CLI `.zip` 文件存在（Windows）
- [ ] 每个 CLI 压缩包对应的 SHA256 校验和文件存在

### 自动更新器清单
访问：`https://github.com/RightNow-AI/openfang/releases/latest/download/latest.json`

- [ ] JSON 格式有效
- [ ] 包含 `signature` 字段（非空字符串）
- [ ] 包含所有平台的下载 URL
- [ ] 版本号与标签一致

### Docker 镜像
```bash
docker pull ghcr.io/RightNow-AI/openfang:latest
docker pull ghcr.io/RightNow-AI/openfang:0.1.0

# 验证两种架构
docker run --rm ghcr.io/RightNow-AI/openfang:latest --version
```

### 桌面应用自动更新测试（使用 v0.1.1）
1. 从发布版本安装 v0.1.0
2. 标记 v0.1.1 并推送
3. 等待发布工作流程完成
4. 打开 v0.1.0 应用——10 秒后应会：
   - 显示"OpenFang 正在更新..."通知
   - 下载并安装 v0.1.1
   - 自动重启至 v0.1.1 版本
5. 右键点击托盘图标 → "检查更新" → 应显示"已是最新版本"

### 安装脚本
```bash
# Linux/macOS
curl -sSf https://openfang.sh | sh
openfang --version  # 应打印 v0.1.0

# Windows PowerShell
irm https://openfang.sh/install.ps1 | iex
openfang --version
```

---

## 快速参考——依赖关系

```
步骤 1 (生成密钥) ──┬──> 步骤 2 (配置中的公钥)
                   └──> 步骤 3 (GitHub 密钥)
                          │
步骤 4 (图标) ──────────┤
步骤 5 (域名) ─────────┤
步骤 6 (Dockerfile) ─────┤
步骤 7 (安装脚本) ─────┤
步骤 8 (更新日志) ──────┘
                          │
                          v
                  步骤 9 (打标签 + 推送)
                          │
                          v
                  步骤 10 (验证)
```

步骤 4-8 可以并行进行。步骤 1-3 是顺序依赖的，必须首先完成。