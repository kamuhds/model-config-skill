# model-config-skill

> 一套用于在主流编程工具中配置自定义 / 第三方 AI 模型的 **Skill 集合**。
> 内置 60+ 厂商配置数据库，支持主动引导、自动搜索厂商 API 文档，并为 **TRAE / Claude Code / Codex / OpenCode** 四大工具生成标准配置指南。

---

## ✨ 这是什么

`model-config-skill` 是一个模块化的技能集合。你**只需调用一个总入口 Skill `model-config`**，它会先询问你要在哪个工具里配置模型，然后自动路由到对应工具的专属 Skill 帮你完成配置。

核心能力：

- 🗂️ **60+ 厂商数据库** —— OpenAI、Anthropic、DeepSeek、智谱 GLM、通义千问、Kimi、豆包、Ollama 等，含 OpenAI 端点与 Anthropic 端点两套。
- 🧭 **主动引导配置** —— 逐轮询问工具 → 厂商 → API Key，再输出可直接复制的配置。
- 🛠️ **四大工具支持** —— TRAE（图形界面）、Claude Code（环境变量/settings.json）、Codex（TOML）、OpenCode（JSON）。
- 🔍 **自动更新模型清单** —— 厂商不在库中时，自动搜索官方 API 文档，提取基础网址、模型 ID、上下文窗口等并标注置信度。

---

## 📦 目录结构

```
model-config-skill/
├── model-config/                     # 总入口（路由器）——用户只需调用这一个
│   ├── SKILL.md
│   └── references/
│       └── providers.md              # 共享厂商数据库（61 家，四工具共用）
├── model-config-trae/                # TRAE IDE 图形界面配置
│   └── SKILL.md
├── model-config-claude-code/         # Claude Code（Anthropic 协议）
│   └── SKILL.md
├── model-config-codex/               # Codex CLI（TOML 配置）
│   └── SKILL.md
└── model-config-opencode/            # OpenCode（JSON 配置）
    └── SKILL.md
```

---

## 🚀 安装

将本仓库的各 Skill 目录放入你的 Skill 加载路径（以 TRAE 为例，放到工作区的 `.trae/skills/` 下）：

```bash
# 克隆仓库
git clone https://github.com/<your-username>/model-config-skill.git

# 将 5 个 skill 目录复制到 .trae/skills/
cp -r model-config-skill/model-config* <你的项目>/.trae/skills/
```

> 复制时请保留 `model-config/references/providers.md`，四个子 Skill 都依赖这份共享数据库。

最终应得到：

```
<你的项目>/.trae/skills/
├── model-config/
│   └── references/providers.md
├── model-config-trae/
├── model-config-claude-code/
├── model-config-codex/
└── model-config-opencode/
```

---

## 💡 如何使用

### 标准流程

1. **触发总入口**：对助手说「帮我配置自定义模型」「添加一个 AI 模型」等。
2. **选择工具**：助手会问你要在哪个工具里配置：

   > 1️⃣ TRAE　2️⃣ Claude Code　3️⃣ Codex CLI　4️⃣ OpenCode

3. **告知厂商与 Key**：回答要接入的厂商（如 DeepSeek），以及是否已有 API Key。
4. **获取配置**：助手输出该「工具 × 厂商」组合的精确配置，复制即可用。

### 使用示例

```
你：帮我配置自定义模型
助手：请问你要在哪个工具里配置？1️⃣ TRAE 2️⃣ Claude Code 3️⃣ Codex 4️⃣ OpenCode

你：Claude Code，想用 DeepSeek
助手：（路由到 model-config-claude-code）你有 DeepSeek 的 API Key 吗？用的是 Windows 还是 macOS/Linux？

你：有 key，Windows
助手：在 PowerShell 中执行：
     $env:ANTHROPIC_BASE_URL="https://api.deepseek.com/anthropic"
     $env:ANTHROPIC_AUTH_TOKEN="<你的 Key>"
     $env:ANTHROPIC_MODEL="deepseek-v4-pro"
     claude
```

### 也可以直接调用子 Skill

如果你很清楚自己用哪个工具，可以跳过总入口，直接调用对应子 Skill，例如 `model-config-codex`。

---

## 🔌 各工具配置方式速览

| 工具 | 配置方式 | 配置文件 / 入口 | 兼容协议 | 端点 |
|------|---------|----------------|---------|------|
| **TRAE** | 图形界面 | 设置 → AI 模型 → 添加自定义模型 | OpenAI 兼容 | `/v1` |
| **Claude Code** | 环境变量 / settings.json | `~/.claude/settings.json` | Anthropic Messages | `/anthropic` |
| **Codex CLI** | TOML | `~/.codex/config.toml` | OpenAI Chat/Responses | `/v1` |
| **OpenCode** | JSON | `~/.config/opencode/opencode.json` | OpenAI 兼容 (AI SDK) | `/v1` |

> ⚠️ **关键**：同一厂商在不同工具里的 Base URL 不同。TRAE / Codex / OpenCode 用 OpenAI 的 `/v1` 端点；Claude Code 用厂商的 `/anthropic` 端点。详见 `model-config/references/providers.md`。

---

## 🗂️ 厂商数据库

`model-config/references/providers.md` 收录 61 家厂商，分五类：

- **国际主流**：OpenAI、Anthropic、Gemini、Mistral、Groq、xAI、Perplexity、NVIDIA NIM 等
- **中国厂商**：DeepSeek、智谱 GLM、通义千问、Kimi、豆包、文心、混元、MiniMax 等
- **开源/本地**：Ollama、LM Studio、vLLM、LocalAI、llama.cpp 等
- **聚合平台**：OpenRouter、Azure OpenAI、Amazon Bedrock、DeepInfra 等
- **垂直/专用**：IBM watsonx、Writer、HyperCLOVA 等

每条记录包含：OpenAI 端点、Anthropic 端点、最新旗舰模型、上下文窗口、认证方式。

---

## 🔍 自动更新模型清单

当你要接入的厂商不在数据库中时，Skill 会自动：

1. `WebSearch` 搜索厂商官方 API 文档（2026 最新）
2. `WebFetch` 抓取文档，提取 **基础网址、模型 ID、上下文窗口、认证方式**
3. 判断协议兼容性（OpenAI `/v1` → TRAE/Codex/OpenCode；Anthropic → Claude Code）
4. 输出配置并标注置信度（✅ 官方 / ⚠️ 推断）
5. 可选：将新厂商补充进 `providers.md`

---

## 📝 维护与贡献

- 厂商数据更新：编辑 `model-config/references/providers.md`，按现有表格格式新增条目，并标注数据来源与置信度。
- 模型名迭代较快（如 GLM 5.x、DeepSeek V4、Kimi K2.6），上线前建议核对厂商官方控制台。
- 欢迎提交 PR 补充新厂商或修正端点 / 模型信息。

---

## 📄 License

MIT