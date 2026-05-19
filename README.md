# Claude Code 接入 DeepSeek V4 并在 VS Code 中使用指南

一站式部署指南，帮你从零开始在 VS Code 中使用 Claude Code + DeepSeek V4。

## 涵盖内容

| 步骤 | 说明 |
|------|------|
| Node.js 环境 | 安装与版本管理（nvm） |
| Git 配置 | 安装 + 用户信息设置 |
| cc-switch | 模型提供商一键切换工具 |
| Claude Code | Anthropic 官方 CLI 安装 |
| DeepSeek V4 接入 | API Key 获取 + 两种配置方式 |
| VS Code 集成 | 终端使用 + 扩展推荐 |

## 快速开始

```bash
# 1. 安装前置依赖
node -v   # ≥ v18
git --version

# 2. 安装 cc-switch（模型切换工具）
npm install -g cc-switch

# 3. 安装 Claude Code
npm install -g @anthropic-ai/claude-code

# 4. 切换到 DeepSeek
cc-switch deepseek
# 按提示输入 DeepSeek API Key

# 5. 开始使用
claude
```

## 模型选择

| 模型 ID | 实际模型 | 适用场景 |
|---------|----------|----------|
| `deepseek-chat` | DeepSeek-V3 | 日常编码（速度快、成本低） |
| `deepseek-reasoner` | DeepSeek-R1 | 复杂重构 / 深度推理 |

## 常见问题

| 现象 | 原因 | 解决 |
|------|------|------|
| `claude: command not found` | npm 全局路径不在 PATH | 重启终端或检查 npm prefix |
| `401 Unauthorized` | API Key 无效 | 重新生成 DeepSeek Key |
| `404 Not Found` | BASE_URL 错误 | 确认为 `https://api.deepseek.com` |
| 中文乱码 | Windows CMD 编码 | 换用 PowerShell 7+ 或 Windows Terminal |

## 许可

MIT License
