---
name: "model-config-opencode"
description: "在 OpenCode CLI 中配置自定义/第三方 AI 模型的专属 Skill。通过 opencode.json 的 provider 段（@ai-sdk/openai-compatible + baseURL）接入 DeepSeek/Kimi/智谱GLM/通义千问/Ollama 等。通常由 model-config 总入口路由调用；当用户明确要在 OpenCode 里换模型/接入第三方 API 时也可直接触发。"
---

# OpenCode 自定义模型配置（子 Skill）

本 Skill 负责在 **OpenCode** 中配置自定义/第三方模型。属于 `model-config` 技能集合，共享厂商数据库 `../model-config/references/providers.md`。

---

## 核心机制 ✅ 官方

OpenCode 基于 AI SDK 与 Models.dev，通过 **JSON 配置文件**定义 provider，使用 **OpenAI 兼容协议**。连接任何 OpenAI 兼容 API 用 `@ai-sdk/openai-compatible` 包。

---

## 主动引导流程

### 第 1 轮——确认厂商 + 是否内置
> 你想在 OpenCode 里接入哪家模型？（DeepSeek / Kimi / 智谱GLM / 通义千问 / Ollama 等）

- **内置厂商**（DeepSeek、Moonshot/Kimi、Qwen、OpenRouter、智谱 Z.AI）→ 优先建议 `/connect` + `/models`，无需手写
- **自定义端点 / 本地 / 代理 / 未内置** → 手写 provider 块

### 第 2 轮——确认 Key 与场景
> 你有该厂商的 API Key 吗？是用官方端点还是自定义/本地端点？

### 第 3 轮——输出 JSON 配置或 /connect 指引

---

## 配置文件位置 ✅ 官方

JSON / JSONC 格式（支持注释），顶部带 `$schema`：

| 作用域 | 路径 |
|--------|------|
| 全局 | `~/.config/opencode/opencode.json` |
| 项目 | `<项目根>/opencode.json`（优先级更高） |
| 自定义 | `OPENCODE_CONFIG` 环境变量指定 |

凭据（`/connect` 添加的 Key）存于 `~/.local/share/opencode/auth.json`。

---

## 内置 provider 优先用 `/connect` ✅ 官方

以下厂商已被 OpenCode 内置，通常只需 `opencode auth login` 或 `/connect` 输入 Key、再 `/models` 选择，**无需手写配置**：
- DeepSeek、Moonshot/Kimi、Qwen、OpenRouter、智谱 Z.AI（含 Coding Plan）

**仅在自定义端点 / 本地服务 / 代理 / 厂商未内置时才需手写 provider 块。**

---

## 自定义 provider 核心字段 ✅ 官方

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "<provider-id>": {
      "npm": "@ai-sdk/openai-compatible",   // OpenAI 兼容统一用此包
      "name": "<显示名称>",
      "options": {
        "baseURL": "<API 端点>",
        "apiKey": "{env:YOUR_API_KEY}"       // 推荐用环境变量插值，避免明文
      },
      "models": {
        "<model-id>": { "name": "<模型显示名>" }   // model-id 须匹配 /v1/models 返回
      }
    }
  }
}
```

---

## 各厂商完整 JSON 示例

> 完整端点见 `../model-config/references/providers.md`。

**DeepSeek：**
```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "deepseek": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "DeepSeek",
      "options": {
        "baseURL": "https://api.deepseek.com",
        "apiKey": "{env:DEEPSEEK_API_KEY}"
      },
      "models": {
        "deepseek-chat": { "name": "DeepSeek Chat" },
        "deepseek-reasoner": { "name": "DeepSeek Reasoner" }
      }
    }
  }
}
```

**智谱 GLM（✅ 官方，Coding Plan 专属端点）：**
```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "zhipu": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Zhipu GLM",
      "options": {
        "baseURL": "https://open.bigmodel.cn/api/coding/paas/v4",
        "apiKey": "{env:ZHIPUAI_API_KEY}"
      },
      "models": { "glm-4.6": { "name": "GLM-4.6" } }
    }
  }
}
```
> ⚠️ GLM Coding Plan 必须用专属端点 `.../api/coding/paas/v4`，非通用端点。

**Ollama 本地（无需 apiKey）：**
```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (local)",
      "options": { "baseURL": "http://localhost:11434/v1" },
      "models": {
        "qwen2.5-coder:7b": { "name": "Qwen2.5 Coder 7B" },
        "llama3.1:8b": { "name": "Llama 3.1 8B" }
      }
    }
  }
}
```

---

## 模型引用与默认模型 ✅ 官方

- 统一 ID 格式：`provider_id/model_id`（如 `deepseek/deepseek-chat`）
- 根级 `model` 字段设默认模型；`small_model` 设轻量任务模型
- 模型加载优先级：`--model` 命令行 > 配置 `model` 字段 > 上次使用 > 首个可用

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "deepseek/deepseek-chat",
  "small_model": "ollama/qwen2.5-coder:7b"
}
```

运行时：TUI 内 `/models` 选模型，`/connect` 加凭据。

---

## 自动搜索（厂商不在数据库）

```
1. WebSearch "{厂商名} OpenAI compatible API base url models 2026"
2. WebFetch 官方文档，提取 baseURL、模型 ID（须匹配 /v1/models）
3. 套用上面 provider 块模板输出，标注置信度
```

---

## 注意事项

- 优先用 `/connect`，仅自定义场景手写
- API Key 用 `{env:VAR}` 环境变量插值，不写明文进可能提交 git 的配置
- `model_id` 须与厂商 `GET /v1/models` 返回的 id 一致
- 国产厂商模型名迭代快，上线前核对官方控制台