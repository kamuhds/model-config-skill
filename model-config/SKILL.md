---
name: "model-config"
description: "自定义 AI 模型配置总入口。引导用户选择编程工具（TRAE / Claude Code / Codex / OpenCode），再路由到对应的专属配置 Skill。内置 60+ 厂商数据库，支持主动引导和自动搜索新厂商 API 文档。当用户提到配置自定义模型、添加模型、接入第三方 API、更换模型时触发。"
---

# 自定义 AI 模型配置助手（总入口）

本 Skill 是「自定义模型配置」技能集合的**统一入口与路由器**。它负责确认用户使用的工具，然后调用对应工具的专属 Skill 完成配置。

---

## 🧭 技能集合架构

```
model-config（总入口·本 Skill）
├── 询问用户用哪个工具
├── 路由 → model-config-trae          （TRAE IDE）
├── 路由 → model-config-claude-code   （Claude Code CLI）
├── 路由 → model-config-codex         （Codex CLI）
└── 路由 → model-config-opencode      （OpenCode CLI）

共享资源：references/providers.md（60+ 厂商数据库，四工具子 Skill 共用）
```

| 子 Skill | 适用工具 | 配置方式 | 协议 |
|----------|---------|---------|------|
| `model-config-trae` | TRAE IDE | 图形设置界面 | OpenAI 兼容 |
| `model-config-claude-code` | Claude Code | 环境变量 / settings.json | Anthropic Messages |
| `model-config-codex` | Codex CLI | `~/.codex/config.toml` | OpenAI Chat/Responses |
| `model-config-opencode` | OpenCode | `opencode.json` | OpenAI 兼容 (AI SDK) |

---

## ⚡ 核心执行流程（必须遵循）

### 第 1 步：确认工具（路由的关键）

激活本 Skill 后，**立即用以下开场白询问用户**，不要跳过：

> 我来帮你配置自定义 AI 模型。请问你要在哪个工具里配置？
> 1️⃣ **TRAE**（IDE 图形界面）
> 2️⃣ **Claude Code**（Anthropic 官方 CLI）
> 3️⃣ **Codex CLI**（OpenAI 开源 Agent）
> 4️⃣ **OpenCode**（开源 Agent）

### 第 2 步：路由到对应子 Skill

根据用户回答，**立即调用对应的子 Skill**，由它接管后续配置流程：

| 用户回答 | 调用的 Skill |
|---------|-------------|
| TRAE / 1 / IDE | `model-config-trae` |
| Claude Code / 2 / claude | `model-config-claude-code` |
| Codex / 3 | `model-config-codex` |
| OpenCode / 4 | `model-config-opencode` |
| 多个工具 / 不确定 | 先逐个询问，按优先级依次路由 |

> 路由时调用方式：使用 `Skill` 工具加载对应子 Skill（例如 `model-config-trae`），随后按该 Skill 的引导流程执行。

### 第 3 步：交由子 Skill 完成

子 Skill 会负责：确认厂商 → 确认 API Key → 查询厂商数据库（`references/providers.md`）→ 输出该工具的标准配置 → 生成配置指南。

---

## 📚 共享厂商数据库

所有子 Skill 共用同一份厂商数据库，位于本 Skill 目录下：

**`references/providers.md`** —— 60+ 厂商的 Base URL、最新模型、上下文窗口、认证方式（含 OpenAI 端点与 Anthropic 端点两套）。

各子 Skill 在需要厂商信息时，应读取该文件以保证数据一致、避免重复维护。

---

## 🔍 自动搜索（厂商不在数据库中）

当用户要接入的厂商不在 `references/providers.md` 中时，无论哪个子 Skill，都按统一流程搜索：

```
第 1 步：WebSearch "{厂商名} API documentation 2026"
第 2 步：WebSearch "{厂商名} OpenAI compatible endpoint base url models"
第 3 步：（若为 Claude Code）WebSearch "{厂商名} Anthropic compatible endpoint"
第 4 步：WebFetch 官方文档，提取 Base URL、模型 ID、上下文窗口、认证方式
第 5 步：判断协议兼容性：
        - 有 OpenAI /v1 端点 → 适用于 TRAE / Codex / OpenCode
        - 有 Anthropic 端点 → 适用于 Claude Code
第 6 步：输出配置，标注置信度（✅ 官方 / ⚠️ 推断 / ❓ 未找到）
第 7 步：（可选）询问用户是否将新厂商补充进 references/providers.md
```

---

## 执行原则

1. **本 Skill 只负责路由**：不直接输出具体配置，确认工具后立即转交子 Skill
2. **先问工具再问厂商**：工具决定了配置方式与协议，必须最先确认
3. **数据库统一**：所有厂商信息以 `references/providers.md` 为准
4. **主动引导不啰嗦**：每轮只问 1-2 个问题
5. **标注来源**：搜索到的信息标注置信度

---

## 快速触发词

- "配置自定义模型" / "添加自定义模型"
- "接入 xxx 模型 / API"
- "更换 / 切换 AI 模型"
- "怎么用 xxx 的模型"
- 任意工具名（TRAE / Claude Code / Codex / OpenCode）+ 模型/API/配置