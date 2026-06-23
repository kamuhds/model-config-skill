# 厂商配置数据库（60+ 厂商）

> 本文件为「model-config」技能集合的共享厂商数据库，由 TRAE / Claude Code / Codex / OpenCode 四个子 Skill 共用。
> 数据已验证至 **2026-06**。模型名迭代较快，上线前建议核对厂商官方控制台。
>
> **端点说明：**
> - **OpenAI 端点**：用于 TRAE / Codex / OpenCode（OpenAI 兼容协议，多以 `/v1` 结尾）
> - **Anthropic 端点**：用于 Claude Code（Anthropic Messages 协议，多以 `/anthropic` 结尾）

---

## 一、国际主流厂商

| # | 厂商 | OpenAI 端点 | Anthropic 端点 | 最新旗舰模型 | 上下文 | 认证 |
|---|------|------------|---------------|-------------|--------|------|
| 1 | **OpenAI** | `https://api.openai.com/v1` | — | gpt-4o, gpt-4.1, o4-mini | 128K~1M | Bearer |
| 2 | **Anthropic** | — | `https://api.anthropic.com/v1` | claude-fable-5-20250609, claude-opus-4.8, claude-sonnet-4.6 | 200K | x-api-key |
| 3 | **Google Gemini** | `https://generativelanguage.googleapis.com/v1beta` | — | gemini-2.5-pro, gemini-2.5-flash | 1M | ?key= 参数 |
| 4 | **Mistral AI** | `https://api.mistral.ai/v1` | — | pixtral-large-latest, mistral-medium-3.5 | 128K | Bearer |
| 5 | **Cohere** | `https://api.cohere.ai/v1` | — | command-r-plus, command-a | 128K | Bearer |
| 6 | **AI21 Labs** | `https://api.ai21.com/studio/v1` | — | jamba-1.5-large, jamba-1.5-mini | 256K | Bearer |
| 7 | **Together AI** | `https://api.together.xyz/v1` | — | DeepSeek-V4, Llama-3.3-70B, Qwen3.5 | 131K~1M | Bearer |
| 8 | **Groq** | `https://api.groq.com/openai/v1` | — | llama-3.3-70b-versatile, gpt-oss-120b | 131K | Bearer |
| 9 | **Fireworks AI** | `https://api.fireworks.ai/inference/v1` | — | accounts/fireworks/models/f1, kimi-k2-instruct | 因模型而异 | Bearer |
| 10 | **xAI (Grok)** | `https://api.x.ai/v1` | — | grok-4.3, grok-4-heavy, grok-build | 1M | Bearer |
| 11 | **Perplexity** | `https://api.perplexity.ai` | — | sonar-deep-research, sonar-reasoning-pro | 128K | Bearer |
| 12 | **Replicate** | `https://api.replicate.com/v1` | — | meta/llama-3.1-405b | 因模型而异 | Bearer |
| 13 | **HuggingFace** | `https://api-inference.huggingface.co/v1` | — | meta-llama/Meta-Llama-3.1-405B | 因模型而异 | Bearer |
| 14 | **Cerebras** | `https://api.cerebras.ai/v1` | — | llama3.1-70b, llama3.1-8b | 8K~131K | Bearer |
| 15 | **SambaNova** | `https://api.sambanova.ai/v1` | — | Meta-Llama-3.1-405B, DeepSeek-V3 | 128K | Bearer |
| 16 | **NVIDIA NIM** | `https://integrate.api.nvidia.com/v1` | — | DeepSeek-V3.2, Kimi-K2.5, MiniMax-M2.7, GLM-5.1（免费托管） | 128K | Bearer |
| 17 | **Cloudflare Workers AI** | `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai` | — | @cf/meta/llama-3.1-70b | 8K | CF Token |
| 18 | **Voyage AI** | `https://api.voyageai.com/v1` | — | voyage-3, voyage-code-3 (Embedding) | 32K | Bearer |
| 19 | **Jina AI** | `https://api.jina.ai/v1` | — | jina-embeddings-v3, jina-reranker-v2 | 8K | Bearer |
| 20 | **Writer.com** | `https://api.writer.com/v1` | — | palmyra-x-004, palmyra-med-70b | 128K | Bearer |
| 21 | **Upstage AI** | `https://api.upstage.ai/v1/solar` | — | solar-pro, solar-mini | 32K | Bearer |
| 22 | **Nous Research** | `https://api.nousresearch.com/v1` | — | nous-hermes-2-mixtral | 32K | Bearer |
| 23 | **Stability AI** | `https://api.stability.ai/v1` | — | stable-diffusion-xl（图像） | — | Bearer |

---

## 二、中国厂商

| # | 厂商 | OpenAI 端点 | Anthropic 端点 | 最新旗舰模型 | 上下文 | 认证 |
|---|------|------------|---------------|-------------|--------|------|
| 24 | **DeepSeek 深度求索** | `https://api.deepseek.com/v1` | `https://api.deepseek.com/anthropic` | deepseek-v4-pro, deepseek-v4-flash | 1M | Bearer |
| 25 | **智谱AI (GLM)** | `https://open.bigmodel.cn/api/paas/v4`（Coding Plan: `/api/coding/paas/v4`） | `https://open.bigmodel.cn/api/anthropic` | glm-5.1, glm-5, glm-4.7, glm-4.6 | 198K | Bearer |
| 26 | **阿里百炼 (通义千问)** | `https://dashscope.aliyuncs.com/compatible-mode/v1` | 百炼控制台「Claude Code 接入」页查询 | qwen3.7-max, qwen3.7-plus, qwen-coder-plus | 1M | Bearer |
| 27 | **月之暗面 (Kimi/国内)** | `https://api.moonshot.cn/v1` | `https://api.moonshot.cn/anthropic` | kimi-k2.6 | 256K | Bearer |
| 28 | **月之暗面 (Kimi/海外)** | `https://api.moonshot.ai/v1` | `https://api.moonshot.ai/anthropic` | kimi-k2.6 | 256K | Bearer |
| 29 | **字节豆包 (火山引擎)** | `https://ark.cn-beijing.volces.com/api/v3` | `https://ark.cn-beijing.volces.com/api/compatible` | doubao-seed-2.0-pro, doubao-seed-code | 128K | Bearer |
| 30 | **百度千帆 (文心)** | `https://qianfan.baidubce.com` | — | ernie-5.1, ernie-4.0-turbo | 128K | OAuth 2.0 (AK/SK) |
| 31 | **腾讯混元** | `https://api.hunyuan.cloud.tencent.com/v1` | — | hunyuan-pro, hunyuan-standard | 32K | Bearer |
| 32 | **讯飞星火** | `https://spark-api-open.xf-yun.com/v1` | — | spark-v4.0, spark-pro | 8K | Bearer |
| 33 | **MiniMax** | `https://api.minimax.io/v1` | — | MiniMax-M3 | 1M | Bearer |
| 34 | **百川智能** | `https://api.baichuan-ai.com/v1` | — | baichuan4, baichuan3-turbo | 32K | Bearer |
| 35 | **零一万物 (Yi)** | `https://api.lingyiwanwu.com/v1` | — | yi-large, yi-lightning | 32K | Bearer |
| 36 | **阶跃星辰 (Stepfun)** | `https://api.stepfun.com/v1` | — | step-2, step-1-flash, step-1v | 256K | Bearer |
| 37 | **商汤日日新** | `https://api.sensenova.cn/v1/llm/chat-completions` | — | sensechat-5, sensechat-turbo | 128K | Bearer |
| 38 | **昆仑万维 (Skywork)** | `https://api.skywork.cn/v1` | — | skywork-pro, skywork-lite | 32K | Bearer |
| 39 | **面壁智能** | `https://api.modelbest.cn/v1` | — | cpm-bee-10b | 8K | Bearer |
| 40 | **硅基流动 (SiliconFlow)** | `https://api.siliconflow.cn/v1` | — | Qwen/Qwen2.5-72B, deepseek-ai/DeepSeek-V3 | 128K | Bearer |
| 41 | **无问芯穹** | `https://api.infinigence.com/v1` | — | qwen2.5-72b, deepseek-v3 | 128K | Bearer |
| 42 | **潞晨云 (Novita AI)** | `https://api.novita.ai/v3/openai` | — | meta-llama/llama-3.1-405b | 因模型而异 | Bearer |

---

## 三、开源/本地部署

| # | 方案 | OpenAI 端点 | 说明 | 上下文 |
|---|------|------------|------|--------|
| 43 | **Ollama** | `http://localhost:11434/v1` | 最流行本地工具，支持 llama3.1/qwen2.5/deepseek-r1 | 根据模型 |
| 44 | **LM Studio** | `http://localhost:1234/v1` | 图形化本地模型管理器，支持 GGUF | 根据模型 |
| 45 | **LocalAI** | `http://localhost:8080/v1` | OpenAI 兼容本地推理服务 | 根据模型 |
| 46 | **vLLM** | `http://localhost:8000/v1` | 高性能开源推理引擎 | 根据模型 |
| 47 | **TGI** | `http://localhost:8080/v1` | HuggingFace 推理服务 | 根据模型 |
| 48 | **llama.cpp server** | `http://localhost:8080/v1` | 轻量 GGUF 推理服务器 | 根据模型 |
| 49 | **GPT4All** | `http://localhost:4891/v1` | 消费级本地 AI 工具 | 根据模型 |

> Ollama/本地服务本地无需 API Key。注意 base_url 是 `http://localhost:11434/v1`（勿写成 host 重复的错误格式）。

---

## 四、代理商/聚合平台

| # | 厂商 | OpenAI 端点 | 关键模型 | 说明 |
|---|------|------------|---------|------|
| 50 | **OpenRouter** | `https://openrouter.ai/api/v1` | `provider/model` 格式，聚合 200+ | 免费 200 请求/天 |
| 51 | **Azure OpenAI** | `https://{resource}.openai.azure.com/openai/deployments/{deployment}` | gpt-4o, gpt-4-turbo | 需 api-version 查询参数 |
| 52 | **Amazon Bedrock** | `https://bedrock-runtime.{region}.amazonaws.com` | claude-3, llama-3.1 | AWS 托管 |
| 53 | **DeepInfra** | `https://api.deepinfra.com/v1/openai` | Llama-3.1-405B | 性价比高 |
| 54 | **Hyperbolic** | `https://api.hyperbolic.xyz/v1` | Llama-3.1-405B, DeepSeek-V3 | 免费额度 |
| 55 | **Anyscale** | `https://api.endpoints.anyscale.com/v1` | Llama-3.1-405B | — |
| 56 | **AIProxy** | `https://api.aiproxy.io/v1` | gpt-4o, claude-3-opus, gemini-pro | 国内中转 |

---

## 五、垂直/专用/其他

| # | 厂商 | OpenAI 端点 | 代表模型 | 说明 |
|---|------|------------|---------|------|
| 57 | **IBM watsonx** | `https://{region}.ml.cloud.ibm.com/ml/v1` | granite-3-8b, llama-3.1 | 企业级 |
| 58 | **Snowflake Arctic** | `https://api.snowflake.com/api/v2` | snowflake-arctic-instruct | 数据仓库集成 |
| 59 | **Naver HyperCLOVA** | `https://clovastudio.apigw.ntruss.com/v1` | hcx-003, hcx-dash | 韩国 |
| 60 | **OpenCSG** | `https://opencsg.com/v1` | 开源模型托管 | 因模型而异 |
| 61 | **Google Vertex AI** | `https://{region}-aiplatform.googleapis.com/v1` | gemini-2.5-pro, gemini-2.5-flash | OAuth 2.0 |

---

## 六、按需求场景速查

| 需求 | 首选 | 备选 |
|------|------|------|
| 写代码最强 | Claude Fable 5 / DeepSeek V4 Pro | Qwen Coder Plus / Grok Build |
| 通用对话最强 | GPT-4.1 / Claude Sonnet 4.6 | Qwen3.7-max / Gemini 2.5 Pro |
| 长文档处理 (1M) | DeepSeek V4 / Qwen3.7 / Gemini 2.5 Pro | MiniMax M3 / Kimi K2.6 (256K) |
| 省钱/免费 | DeepSeek V4 Flash / Qwen3.6-flash | 硅基流动 / NVIDIA NIM 免费 |
| 国内访问稳定 | DeepSeek / 通义千问 / 智谱 / Kimi | 硅基流动 / AIProxy 中转 |
| 本地离线 | Ollama + qwen2.5 / deepseek-r1 | LM Studio / vLLM |
| 多模型切换 | OpenRouter (200+ 模型) | DeepInfra / SiliconFlow |

---

## 七、特殊认证/格式说明

| 厂商 | 特殊性 | 说明 |
|------|--------|------|
| **Anthropic** | 非 OpenAI 格式 | 用 `x-api-key` 头 + `anthropic-version` 头 |
| **Google Gemini** | 参数认证 | API Key 通过 `?key=` 查询参数传递 |
| **百度千帆** | OAuth 2.0 | 用 API Key + Secret Key 换 access_token |
| **Azure OpenAI** | 自定义端点 | URL 含 resource + deployment 名，需 api-version |
| **OpenRouter** | 模型名带前缀 | 模型 ID 格式 `provider/model-name` |
| **智谱 GLM Coding Plan** | 专属端点 | OpenCode 须用 `/api/coding/paas/v4` |
| **Kimi 国内/海外** | 端点区分 | 国内 `.cn`，海外 `.ai` |

---

## 维护说明（自动更新）

当通过自动搜索确认了新厂商/新模型的官方信息后，可按上表格式补充进对应分类，并在表头日期标注更新时间。新增条目需标注置信度来源（✅ 官方文档 / ⚠️ 社区推断）。