---
name: "model-config-codex"
description: "在 OpenAI Codex CLI 中配置自定义/第三方 AI 模型的专属 Skill。通过 ~/.codex/config.toml 定义 model_providers（DeepSeek/Kimi/智谱GLM/通义千问/Ollama 等 OpenAI 兼容服务）。通常由 model-config 总入口路由调用；当用户明确要在 Codex 里换模型/接入第三方 API 时也可直接触发。"
---

# Codex CLI 自定义模型配置（子 Skill）

本 Skill 负责在 **OpenAI Codex CLI** 中配置自定义/第三方模型。属于 `model-config` 技能集合，共享厂商数据库 `../model-config/references/providers.md`。

---

## 核心机制 ✅ 官方

Codex 通过 **TOML 配置文件**定义 model_provider，使用 **OpenAI 协议**（Chat Completions 或 Responses）。第三方厂商用其 `/v1` 端点。

---

## 主动引导流程

### 第 1 轮——确认厂商
> 你想在 Codex 里接入哪家模型？（DeepSeek / Kimi / 智谱GLM / 通义千问 / Ollama 本地等）

### 第 2 轮——确认 Key
> 你有该厂商的 API Key 吗？（本地 Ollama 无需 Key）

### 第 3 轮——输出 TOML 配置
给出 config.toml 配置块 + 环境变量设置 + 选用方式。

---

## 配置文件位置 ✅ 官方

TOML 格式，路径由 `CODEX_HOME` 决定，默认 `~/.codex`：

| 平台 | 路径 |
|------|------|
| Linux/macOS | `~/.codex/config.toml` |
| Windows | `%USERPROFILE%\.codex\config.toml` |

优先级（高→低）：命令行参数 > `--profile` > `config.toml` 根级值 > 内置默认。

---

## 自定义 provider 核心字段 ✅ 官方

| 字段 | 必填 | 说明 |
|------|------|------|
| `name` | 建议 | UI 显示名称 |
| `base_url` | ✅ | API 基础地址（chat 模式自动追加 `/chat/completions`） |
| `env_key` | 条件 | 存放 API Key 的**环境变量名**（非明文），本地 Ollama 可省略 |
| `wire_api` | 建议 | `"chat"` 或 `"responses"`，**省略默认 `"chat"`** |
| `query_params` | 可选 | URL 查询参数（Azure 必填 `api-version`） |
| `http_headers` / `env_http_headers` | 可选 | 额外 HTTP 头 |

> ⚠️ **最易踩坑**：第三方厂商（DeepSeek/Kimi/GLM/Qwen/Ollama）几乎都只支持 `wire_api="chat"`；`responses` 是 OpenAI 官方协议，第三方一般不支持，写错必报错。

---

## 各厂商完整 TOML 示例

> 完整端点见 `../model-config/references/providers.md`。

**DeepSeek：**
```toml
model = "deepseek-chat"
model_provider = "deepseek"

[model_providers.deepseek]
name = "DeepSeek"
base_url = "https://api.deepseek.com/v1"
env_key = "DEEPSEEK_API_KEY"
wire_api = "chat"
```

**Kimi / Moonshot：**
```toml
model = "kimi-k2.6"
model_provider = "moonshot"

[model_providers.moonshot]
name = "Moonshot Kimi"
base_url = "https://api.moonshot.cn/v1"
env_key = "MOONSHOT_API_KEY"
wire_api = "chat"
```

**智谱 GLM：**
```toml
model = "glm-4.6"
model_provider = "zhipu"

[model_providers.zhipu]
name = "Zhipu GLM"
base_url = "https://open.bigmodel.cn/api/paas/v4"
env_key = "ZHIPUAI_API_KEY"
wire_api = "chat"
```

**通义千问（DashScope 兼容模式）：**
```toml
model = "qwen3-coder-plus"
model_provider = "qwen"

[model_providers.qwen]
name = "Qwen DashScope"
base_url = "https://dashscope.aliyuncs.com/compatible-mode/v1"
env_key = "DASHSCOPE_API_KEY"
wire_api = "chat"
```

**Ollama 本地（✅ 官方示例，无需鉴权）：**
```toml
model = "qwen2.5-coder:32b"
model_provider = "ollama"

[model_providers.ollama]
name = "Ollama"
base_url = "http://localhost:11434/v1"
# 本地无需 env_key；wire_api 省略默认 chat
```

**Azure OpenAI（必须带 query_params）：**
```toml
[model_providers.azure]
name = "Azure"
base_url = "https://YOUR_PROJECT.openai.azure.com/openai"
env_key = "AZURE_OPENAI_API_KEY"
query_params = { api-version = "2025-04-01-preview" }
```

---

## 多套配置切换（Profiles）✅ 官方

```toml
profile = "ds"

[model_providers.deepseek]
name = "DeepSeek"
base_url = "https://api.deepseek.com/v1"
env_key = "DEEPSEEK_API_KEY"
wire_api = "chat"

[profiles.ds]
model = "deepseek-chat"
model_provider = "deepseek"

[profiles.kimi]
model = "kimi-k2.6"
model_provider = "moonshot"
```

运行时切换：
```bash
codex --profile ds        # 用 DeepSeek
codex --profile kimi      # 用 Kimi
```

---

## 命令行临时覆盖 ✅ 官方

```bash
codex -c model_provider=deepseek -c model=deepseek-chat
```
> 值用 TOML 格式（`{a = 1}` 非 JSON）。首次接入新 provider 建议先用 `-c` 临时测试跑通再写入文件。

---

## 设置环境变量

```powershell
# Windows 当前会话
$env:DEEPSEEK_API_KEY = "sk-xxxxxxxx"
# Windows 永久
[Environment]::SetEnvironmentVariable("DEEPSEEK_API_KEY", "sk-xxxxxxxx", "User")
```
```bash
# Linux/macOS
export DEEPSEEK_API_KEY="sk-xxxxxxxx"
```

---

## 自动搜索（厂商不在数据库）

```
1. WebSearch "{厂商名} OpenAI compatible API base url models 2026"
2. WebFetch 官方文档，提取 /v1 端点、模型 ID、确认支持 chat 还是 responses
3. 套用上面 TOML 模板输出，标注置信度
```

---

## 注意事项

- ⚠️ `model_providers` 等敏感配置建议放**用户级** `~/.codex/config.toml`，项目级可能受限
- 切换 `model_provider` 时通常要同时改 `model`
- 国产厂商模型名迭代快，上线前核对官方控制台