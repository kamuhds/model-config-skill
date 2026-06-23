---
name: "model-config-trae"
description: "在 TRAE IDE 中配置自定义 AI 模型的专属 Skill。通过图形设置界面添加 OpenAI 兼容模型，主动引导用户填写 Base URL、模型 ID、API Key。通常由 model-config 总入口路由调用；当用户明确要在 TRAE 中配置/添加自定义模型时也可直接触发。"
---

# TRAE 自定义模型配置（子 Skill）

本 Skill 负责在 **TRAE IDE** 中配置自定义 AI 模型。属于 `model-config` 技能集合，共享厂商数据库 `../model-config/references/providers.md`。

---

## 核心机制

TRAE 是 IDE，通过**图形设置界面**添加自定义模型，使用 **OpenAI 兼容协议**。无需改配置文件，填入 Base URL + Model ID + API Key 即可。

---

## 主动引导流程

### 第 1 轮——确认厂商
> 你想在 TRAE 里接入哪家厂商的模型？（如 DeepSeek / 通义千问 / Kimi / OpenAI / Ollama 本地等）

- 用户不确定时，按场景推荐（见下方「场景推荐表」）
- 厂商在数据库中 → 直接取 OpenAI 端点
- 厂商不在数据库 → 进入「自动搜索」

### 第 2 轮——确认 API Key
> 你是否已有该厂商的 API Key？没有的话我告诉你去哪里申请。

### 第 3 轮——输出配置
给出 TRAE 配置参数并引导填入界面。

---

## 配置步骤（输出给用户）

1. 打开 TRAE → **设置 (Settings)** → **AI 模型 (Models)**
2. 点击 **「添加自定义模型 / Add Custom Model」**
3. 填入以下字段：

| 字段 | 值 | 示例 |
|------|-----|------|
| 服务商 / Provider | 厂商名或 Custom | DeepSeek |
| Base URL | OpenAI 兼容端点 | `https://api.deepseek.com/v1` |
| API Key | 你的密钥 | `sk-xxxxxxxx` |
| 模型 ID / Model | 模型标识符 | `deepseek-v4-pro` |

4. 保存 → 发送一条测试消息验证连通

---

## 常用厂商 TRAE 配置（OpenAI 端点）

> 完整 60+ 厂商见 `../model-config/references/providers.md`，以下为高频厂商。

| 厂商 | Base URL | 推荐模型 |
|------|----------|---------|
| DeepSeek | `https://api.deepseek.com/v1` | deepseek-v4-pro, deepseek-v4-flash |
| Kimi (国内) | `https://api.moonshot.cn/v1` | kimi-k2.6 |
| 智谱 GLM | `https://open.bigmodel.cn/api/paas/v4` | glm-5.1, glm-4.6 |
| 通义千问 | `https://dashscope.aliyuncs.com/compatible-mode/v1` | qwen3.7-max, qwen-coder-plus |
| 字节豆包 | `https://ark.cn-beijing.volces.com/api/v3` | doubao-seed-2.0-pro |
| OpenAI | `https://api.openai.com/v1` | gpt-4.1, gpt-4o |
| Ollama 本地 | `http://localhost:11434/v1` | qwen2.5-coder, deepseek-r1 |
| OpenRouter | `https://openrouter.ai/api/v1` | `provider/model` 格式 |

---

## 场景推荐表

| 用户需求 | 推荐 |
|---------|------|
| 写代码最强 | DeepSeek V4 Pro / Qwen Coder Plus |
| 通用最强 | GPT-4.1 / Qwen3.7-max |
| 省钱/免费 | DeepSeek V4 Flash / 硅基流动 / NVIDIA NIM |
| 国产稳定 | DeepSeek / 通义千问 / 智谱 / Kimi |
| 长文档 1M | DeepSeek V4 / Qwen3.7 / Gemini 2.5 Pro |
| 本地离线 | Ollama + qwen2.5 / deepseek-r1 |

---

## 自动搜索（厂商不在数据库）

```
1. WebSearch "{厂商名} API documentation OpenAI compatible 2026"
2. WebFetch 官方文档，提取 Base URL（/v1 端点）、模型 ID、上下文窗口
3. 输出配置，标注置信度（✅官方 / ⚠️推断）
4. 询问用户是否补充进 references/providers.md
```

---

## 提示

- TRAE 走 OpenAI 兼容格式，**不需要** Anthropic 端点
- Anthropic 官方模型若 TRAE 仅支持 OpenAI 格式，需通过兼容代理
- 国产厂商模型名迭代快，上线前核对官方控制台
- 验证失败：401/403 → Key 问题；404 → 模型 ID 或 URL 拼写错误