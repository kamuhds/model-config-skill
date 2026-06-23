---
name: "model-config-claude-code"
description: "在 Claude Code CLI 中配置自定义/第三方 AI 模型的专属 Skill。通过环境变量或 settings.json 把 Claude Code 指向 Anthropic 兼容端点（DeepSeek/Kimi/智谱GLM/通义千问等）。通常由 model-config 总入口路由调用；当用户明确要在 Claude Code 里换模型/接入第三方 API 时也可直接触发。"
---

# Claude Code 自定义模型配置（子 Skill）

本 Skill 负责在 **Claude Code** 中配置自定义/第三方模型。属于 `model-config` 技能集合，共享厂商数据库 `../model-config/references/providers.md`。

---

## 核心机制 ✅ 官方

Claude Code 通过 **Anthropic Messages API** 协议（`/v1/messages`）通信。只要第三方厂商提供「Anthropic 兼容端点」，用环境变量重定向即可，无需改代码。

> ⚠️ 与其他工具的关键差异：Claude Code 需要厂商的 **`/anthropic` 端点**，而非 OpenAI 的 `/v1` 端点。

---

## 主动引导流程

### 第 1 轮——确认厂商
> 你想在 Claude Code 里接入哪家模型？（DeepSeek / Kimi / 智谱GLM / 通义千问 等需提供 Anthropic 兼容端点）

### 第 2 轮——确认 Key + 系统
> 你有该厂商的 API Key 吗？你用的是 Windows / macOS / Linux？

### 第 3 轮——输出配置
给出环境变量或 settings.json 两种方式。

---

## 关键环境变量 ✅ 官方

| 环境变量 | 作用 |
|----------|------|
| `ANTHROPIC_BASE_URL` | 覆盖 API 端点，指向第三方/代理 |
| `ANTHROPIC_AUTH_TOKEN` | 认证 Token（自动加 `Bearer ` 前缀），第三方常用 |
| `ANTHROPIC_API_KEY` | 作为 `x-api-key` 头发送 |
| `ANTHROPIC_MODEL` | 主模型名称 |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | Opus 别名映射的实际模型 |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | Sonnet 别名映射的实际模型 |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | Haiku 别名映射的小模型（替代已弃用的 `ANTHROPIC_SMALL_FAST_MODEL`） |
| `CLAUDE_CODE_SUBAGENT_MODEL` | 子代理使用的模型 |
| `API_TIMEOUT_MS` | 超时毫秒（第三方慢时设大，常用 `3000000`） |

> ⚠️ `ANTHROPIC_SMALL_FAST_MODEL` 已被官方标注 **DEPRECATED**，改用 `ANTHROPIC_DEFAULT_HAIKU_MODEL`。

---

## 配置文件位置与优先级 ✅ 官方

| 作用域 | 路径 |
|--------|------|
| 用户级 | `~/.claude/settings.json`（Windows: `%USERPROFILE%\.claude\settings.json`） |
| 项目级 | `<项目根>/.claude/settings.json` |
| 本地级 | `<项目根>/.claude/settings.local.json`（不进 git） |
| 企业托管 | Windows: `C:\Program Files\ClaudeCode\managed-settings.json` |

优先级（高→低）：Managed > 命令行 > Local > Project > User。环境变量优先于 settings 字段。

---

## settings.json 配置（推荐方式）

环境变量写在 `env` 键下：

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.deepseek.com/anthropic",
    "ANTHROPIC_AUTH_TOKEN": "<你的 DeepSeek API Key>",
    "ANTHROPIC_MODEL": "deepseek-v4-pro",
    "API_TIMEOUT_MS": "3000000"
  }
}
```

---

## 各厂商 Anthropic 端点对照

> 完整数据见 `../model-config/references/providers.md`。

| 厂商 | `ANTHROPIC_BASE_URL` | 推荐模型 | 置信度 |
|------|----------------------|---------|--------|
| DeepSeek | `https://api.deepseek.com/anthropic` | deepseek-v4-pro, deepseek-v4-flash | ✅ 官方 |
| Kimi (国内) | `https://api.moonshot.cn/anthropic` | kimi-k2.6 | ✅ 官方 |
| Kimi (海外) | `https://api.moonshot.ai/anthropic` | kimi-k2.6 | ✅ 官方 |
| 智谱 GLM | `https://open.bigmodel.cn/api/anthropic` | glm-4.6 / glm-5.1（需 Coding Plan） | ⚠️ 平台+社区 |
| 通义千问 | 阿里云百炼控制台「Claude Code 接入」页查询 | qwen3-coder-plus | ⚠️ 需核对 |

---

## 完整示例

**DeepSeek（✅ 官方，Windows PowerShell）：**
```powershell
$env:ANTHROPIC_BASE_URL="https://api.deepseek.com/anthropic"
$env:ANTHROPIC_AUTH_TOKEN="<你的 DeepSeek API Key>"
$env:ANTHROPIC_MODEL="deepseek-v4-pro"
$env:ANTHROPIC_DEFAULT_OPUS_MODEL="deepseek-v4-pro"
$env:ANTHROPIC_DEFAULT_SONNET_MODEL="deepseek-v4-pro"
$env:ANTHROPIC_DEFAULT_HAIKU_MODEL="deepseek-v4-flash"
claude
```

**Kimi（✅ 官方，macOS/Linux）：**
```bash
export ANTHROPIC_BASE_URL=https://api.moonshot.cn/anthropic
export ANTHROPIC_AUTH_TOKEN=${YOUR_MOONSHOT_API_KEY}
export ANTHROPIC_MODEL=kimi-k2.6
export ENABLE_TOOL_SEARCH=false
claude
```

**Windows 永久设置环境变量：**
```powershell
[Environment]::SetEnvironmentVariable("ANTHROPIC_BASE_URL", "https://api.deepseek.com/anthropic", "User")
[Environment]::SetEnvironmentVariable("ANTHROPIC_AUTH_TOKEN", "sk-你的密钥", "User")
```

---

## 安装与验证 ✅ 官方

```bash
npm install -g @anthropic-ai/claude-code   # 安装
claude --version                            # 验证版本
claude                                       # 启动
# 会话内 /status 查看当前模型与端点；claude doctor 排查
```

---

## 自动搜索（厂商不在数据库）

```
1. WebSearch "{厂商名} Anthropic compatible endpoint claude code 2026"
2. WebFetch 官方文档，确认 /anthropic 端点 + 模型名 + 认证方式
3. 找不到 Anthropic 端点 → 告知用户需通过 OpenAI→Anthropic 兼容代理
4. 输出配置，标注置信度
```

---

## 第三方对接注意事项

- 指向非官方主机时 MCP tool search 默认禁用；Kimi 官方建议 `ENABLE_TOOL_SEARCH=false`
- 第三方端点功能不完全等同官方 Claude（`cache_control`、image 类型可能被忽略）
- 网络慢时增大 `API_TIMEOUT_MS`
- 国产厂商模型名迭代快（GLM 5.x、DeepSeek V4、Kimi K2.6），上线前核对官方控制台