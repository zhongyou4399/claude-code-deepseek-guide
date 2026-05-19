# 自用 — Claude Code 接入 DeepSeek V4 并在 VS 中使用

> 一份简洁可分享的部署大纲，按顺序执行即可。

---

```mermaid
graph LR
    A[Node.js 环境] --> B[Git]
    B --> C[cc-switch]
    C --> D[Claude Code<br/>from GitHub]
    D --> E[接入 DeepSeek V4]
    E --> F[VS Code 运行]

    style A fill:#1f6feb,color:#fff
    style B fill:#1f6feb,color:#fff
    style C fill:#6e40c9,color:#fff
    style D fill:#6e40c9,color:#fff
    style E fill:#3fb950,color:#fff
    style F fill:#3fb950,color:#fff
```

---

## 一、前置开发环境：Node.js 安装

> Claude Code 本质是一个 Node.js CLI 工具，需要 Node ≥ 18。

| 系统 | 方式 | 说明 |
|------|------|------|
| **Windows** | [nodejs.org](https://nodejs.org) 下载 LTS 安装包 | `.msi` 一键安装，自动配置 PATH |
| **macOS** | `brew install node` | Homebrew 管理版本 |
| **Linux** | `curl -fsSL https://deb.nodesource.com/setup_lts.x \| sudo -E bash -` 然后 `apt install nodejs` | 或使用 nvm |
| **通用** | [nvm](https://github.com/nvm-sh/nvm)（Node 版本管理器） | 推荐，可随时切换版本 |

**验证安装：**

```bash
node -v    # 需 ≥ v18.0.0
npm -v     # 需 ≥ 9.0.0
```

---

## 二、Git 安装

> 版本控制工具，Claude Code 依赖 Git 追踪文件变更。

| 系统 | 方式 |
|------|------|
| **Windows** | [git-scm.com](https://git-scm.com) 下载安装包 |
| **macOS** | `brew install git` |
| **Linux** | `apt install git` / `yum install git` |

**安装后必须配置用户信息：**

```bash
git config --global user.name  "你的名字"
git config --global user.email "你的邮箱"
```

**验证安装：**

```bash
git --version
```

---

## 三、安装 cc-switch

> `cc-switch` 是一个社区维护的 Claude Code 配置切换工具，用于在多个模型提供商之间快速切换（DeepSeek / Anthropic 官方 / 其他兼容 API）。

```bash
npm install -g cc-switch
```

**核心用途：** 它可以一键切换 Claude Code 的后端 API 指向，避免每次手动修改 `settings.json`。

**验证安装：**

```bash
cc-switch --version
```

```mermaid
flowchart LR
    CC[cc-switch] -->|切换配置| DS[DeepSeek API]
    CC -->|切换配置| AN[Anthropic 官方]
    CC -->|切换配置| OT[其他兼容 API]
```

---

## 四、安装 Claude Code（from GitHub）

> Claude Code 由 Anthropic 官方发布在 npm / GitHub。

```bash
npm install -g @anthropic-ai/claude-code
```

**验证安装：**

```bash
claude --version
```

**安装后的关键目录：**

| 路径 | 作用 |
|------|------|
| `~/.claude/settings.json` | 全局配置（API 地址、Key、模型名） |
| `.claude/settings.local.json` | 项目级覆盖配置 |
| `.claude/CLAUDE.md` | 项目上下文文件（可选，推荐） |

---

## 五、接入 DeepSeek V4

> 核心步骤：拿到 API Key → 配置 Claude Code 指向 DeepSeek → 验证连通。

### 5.1 获取 API Key

1. 访问 [platform.deepseek.com](https://platform.deepseek.com)
2. 注册 / 登录 → 控制台 → **API Keys** → 创建新 Key
3. 复制 Key（格式：`sk-xxxxxxxxxxxxxxxx`）

### 5.2 两种配置方式

#### 方式 A：使用 cc-switch（推荐，一键切换）

```bash
# 切换到 DeepSeek 配置
cc-switch deepseek

# 按提示输入 API Key 和模型名
# 模型选择: deepseek-chat (V3) 或 deepseek-reasoner (R1)
```

#### 方式 B：手动编辑 settings.json

编辑 `~/.claude/settings.json`：

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.deepseek.com",
    "ANTHROPIC_API_KEY": "sk-你的DeepSeek-API-Key",
    "ANTHROPIC_MODEL": "deepseek-chat",
    "ANTHROPIC_SMALL_FAST_MODEL": "deepseek-chat"
  }
}
```

### 5.3 模型选择

| 模型 ID | 实际模型 | 适用场景 |
|---------|----------|----------|
| `deepseek-chat` | DeepSeek-V3 | 日常编码（速度快、成本低） |
| `deepseek-reasoner` | DeepSeek-R1 | 复杂重构 / 深度推理 |

### 5.4 验证连通

```bash
claude
# 进入交互界面后输入任意问题，收到回复即表示成功
```

```mermaid
sequenceDiagram
    participant VS as VS Code 终端
    participant CC as Claude Code
    participant DS as DeepSeek API

    VS->>CC: claude 命令
    CC->>DS: POST /chat/completions<br/>model: deepseek-chat
    DS-->>CC: 流式返回
    CC-->>VS: 显示回复
```

---

## 六、安装 VS Code 并运行

### 6.1 安装 VS Code

| 系统 | 方式 |
|------|------|
| **Windows** | [code.visualstudio.com](https://code.visualstudio.com) 下载安装包 |
| **macOS** | 官网下载 或 `brew install --cask visual-studio-code` |
| **Linux** | 官网 `.deb`/`.rpm` 或 Snap: `sudo snap install code --classic` |

### 6.2 在 VS Code 中使用 Claude Code

**方式 ① — 内置终端（最简单）**

```
Ctrl + `  打开终端 → 输入 claude → 回车
```

**方式 ② — 安装扩展（功能更完整）**

```
扩展商店搜索 "Claude Code" → 安装 → 侧边栏使用
```

### 6.3 推荐安装的 VS Code 扩展

| 扩展 | 用途 |
|------|------|
| **Claude Code** (Anthropic 官方) | 侧边栏交互、内联 Diff 预览 |
| **Markdown Preview Mermaid** | 在 VS Code 中预览本文件 |

---

## 快速检查清单

| # | 步骤 | 验证命令 |
|---|------|----------|
| 1 | Node.js | `node -v` (≥ 18) |
| 2 | Git | `git --version` |
| 3 | cc-switch | `cc-switch --version` |
| 4 | Claude Code | `claude --version` |
| 5 | DeepSeek | `claude` 进入交互 → 输入问题 |
| 6 | VS Code | `code --version` |

---

## 常见问题

| 现象 | 原因 | 解决 |
|------|------|------|
| `claude: command not found` | npm 全局路径不在 PATH | 重启终端或检查 npm prefix |
| `401 Unauthorized` | API Key 无效 | 重新生成 DeepSeek Key |
| `404 Not Found` | BASE_URL 错误 | 确认为 `https://api.deepseek.com` |
| 中文乱码 | Windows CMD 编码 | 换用 PowerShell 7+ 或 Windows Terminal |

---

> **分享说明：** 此文档为纯 Markdown 格式，可直接在 GitHub、VS Code、Notion、Obsidian 中查看。Mermaid 图表在 GitHub 和 VS Code（安装对应扩展）中均可渲染。
