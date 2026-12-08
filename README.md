# Awesome Free AI Tokens

<div align="center">

**A curated, verified directory of free AI API tokens, LLM inference tiers, RAG/Agent APIs, coding assistants, and multimodal platforms.**

**English** | [简体中文](README.zh-CN.md)

[![Last Verified](https://img.shields.io/badge/Last%20Verified-2026--12-brightgreen)](#)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-blue)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

> [!IMPORTANT]
> **Read before using:**
> - **Free Web Chat ≠ Free API.** Consumer chat plans and developer API billing are separate systems.
> - **One-Time Trial Credits ≠ Permanent Free Tier.** Always check expiration windows, card requirements, and auto-billing switches.
> - **Privacy Warning.** Free API tiers often log prompts or use inputs for model improvement unless Zero Data Retention (ZDR) is explicitly stated. Never send confidential data to unverified free tiers.
> - **Curated & Filtered.** Unofficial reverse proxies, shared/leaked keys, dead endpoints, and expired promotions are intentionally excluded. All entries below are verified against public documentation as of **December 2026**; live quotas remain subject to provider changes.

---

## Table of Contents

- [Quick Selector](#quick-selector)
- [1. Global Free LLM APIs](#1-global-free-llm-apis)
  - [1.1 Permanent & Recurring Free Tiers](#11-permanent--recurring-free-tiers)
  - [1.2 Generous Signup Grants & Trial Credits](#12-generous-signup-grants--trial-credits)
  - [1.3 Keyless, Frontend & Community Gateways](#13-keyless-frontend--community-gateways)
- [2. China Domestic Free LLM APIs](#2-china-domestic-free-llm-apis)
- [3. AI Agent, Search, RAG & Speech APIs](#3-ai-agent-search-rag--speech-apis)
  - [3.1 Web Search, Crawling & Document Parsing](#31-web-search-crawling--document-parsing)
  - [3.2 Embeddings & Reranking](#32-embeddings--reranking)
  - [3.3 Speech-to-Text (STT) & Text-to-Speech (TTS)](#33-speech-to-text-stt--text-to-speech-tts)
- [4. Free AI Video, Image & Music Generation](#4-free-ai-video-image--music-generation)
  - [4.1 Video Generation (API & Web)](#41-video-generation-api--web)
  - [4.2 Image & Music Generation](#42-image--music-generation)
- [5. Free AI Coding Agents, IDEs & Compute](#5-free-ai-coding-agents-ides--compute)
  - [5.1 AI IDEs & CLI Coding Agents](#51-ai-ides--cli-coding-agents)
  - [5.2 Local Inference, Free GPUs & Dev Sandboxes](#52-local-inference-free-gpus--dev-sandboxes)
- [6. Official Free Web Chat & Research Tools](#6-official-free-web-chat--research-tools)
- [7. Bonus: Subscription-Bundled API & Cloud Credits](#7-bonus-subscription-bundled-api--cloud-credits)
- [8. Model Leaderboards & Benchmarks](#8-model-leaderboards--benchmarks)
- [9. Quick Start (OpenAI-Compatible Setup)](#9-quick-start-openai-compatible-setup)
- [10. Retired Services, Common Myths & Safety Checklist](#10-retired-services-common-myths--safety-checklist)
- [Friends & Community](#friends--community)
- [Contributing](#contributing)

---

## Quick Selector

| Your Goal | Recommended Starting Points | Key Caveat |
|---|---|---|
| **Best all-around free LLM API** | [Google AI Studio](#11-permanent--recurring-free-tiers), [OpenRouter `:free`](#11-permanent--recurring-free-tiers) | Free prompts may be used for training; check per-model limits |
| **Ultra-low-latency inference** | [GroqCloud](#11-permanent--recurring-free-tiers), [SambaNova Cloud](#11-permanent--recurring-free-tiers), [Cerebras](#12-generous-signup-grants--trial-credits) | Tight TPM/RPD caps; Cerebras trial requires a payment method |
| **High-volume batch prototyping** | [Dahl Inference](#12-generous-signup-grants--trial-credits), [AMD Token Factory](#2-china-domestic-free-llm-apis) | Models rotate; check `/v1/models` and inactivity/daily reset rules |
| **Direct access in Mainland China** | [ModelScope](#2-china-domestic-free-llm-apis), [Zhipu BigModel](#2-china-domestic-free-llm-apis), [SiliconFlow](#2-china-domestic-free-llm-apis), [Alibaba Cloud Bailian](#2-china-domestic-free-llm-apis) | Enable spend caps / stop-on-exhaustion for trial quotas |
| **RAG, Search & Web Extraction** | [Tavily](#31-web-search-crawling--document-parsing), [Exa](#31-web-search-crawling--document-parsing), [Jina AI](#31-web-search-crawling--document-parsing), [Firecrawl](#31-web-search-crawling--document-parsing), [LlamaParse](#31-web-search-crawling--document-parsing) | Credit consumption varies by search depth / parsing mode |
| **Zero-cost AI coding setup** | [OpenCode](#51-ai-ides--cli-coding-agents), [Google Antigravity](#51-ai-ides--cli-coding-agents), [GitHub Copilot Free](#51-ai-ides--cli-coding-agents), [Ollama](#52-local-inference-free-gpus--dev-sandboxes) | Free agent tiers enforce weekly or monthly rate caps |
| **Free AI Video API** | [Zhipu CogVideoX-Flash](#41-video-generation-api--web), [Alibaba HappyHorse 1.1](#41-video-generation-api--web), [Runware Startup](#41-video-generation-api--web) | Free video APIs have concurrency, region, or application limits |

---

## 1. Global Free LLM APIs

Most providers below expose an **OpenAI-compatible** `/v1/chat/completions` endpoint, making them drop-in compatible with SDKs and clients (Cherry Studio, OpenCode, Cline, Continue, LangChain, Dify, etc.).

### 1.1 Permanent & Recurring Free Tiers

| Provider | Free Quota & Limits | Notable Free Models | Card Required | OpenAI-Compatible | Notes & Official Docs |
|---|---|---|---|---|---|
| **[Google AI Studio (Gemini API)](https://aistudio.google.com/)** | $0 free tier; per-project RPM/TPM/RPD caps (reset midnight PT) | Gemini Flash / Flash-Lite series, Gemini 4 Hydrogen, Gemma, Embeddings | No | Yes (compat endpoint) | Linking Cloud Billing moves project to paid tier. Free-tier data may improve Google products outside EEA/UK/CH. [Pricing](https://ai.google.dev/gemini-api/docs/pricing) |
| **[OpenRouter](https://openrouter.ai/models?max_price=0)** | 20 RPM, 50 RPD free (boosted to 1,000 RPD after $10 one-time credit purchase) | Rotating roster of `:free` models (Llama, Qwen, DeepSeek, GLM, Gemma, etc.) | No | Yes (`https://openrouter.ai/api/v1`) | Must append `:free` model ID. Failed requests may count toward RPD; upstream privacy varies by model. [Pricing](https://openrouter.ai/pricing) |
| **[GroqCloud](https://console.groq.com/)** | Model-specific free plan limits (e.g., ~30 RPM, 1,000 RPD, strict TPM caps) | `openai/gpt-oss-*`, Llama, Qwen, Whisper STT | No | Yes (`https://api.groq.com/openai/v1`) | Ultra-fast LPU inference; tight input/TPM caps make it best for short-context, low-latency tasks. [Rate Limits](https://console.groq.com/docs/rate-limits) |
| **[Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/)** | **10,000 Neurons/day** (resets UTC 00:00) | Llama, Qwen, Gemma, Embeddings, Whisper, Flux | No | Yes | Billed in Neurons, *not* fixed requests/day; some models have smaller default context windows. [Pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/) |
| **[NVIDIA NIM (API Catalog)](https://build.nvidia.com/)** | Free developer prototyping rate limits (~40 RPM typical) | Nemotron, MiniMax Flash, GLM Flash, Llama, Qwen & more | No | Yes (`https://integrate.api.nvidia.com/v1`) | Prototyping/evaluation only (not for production). SMS/phone verification may be required depending on region. |
| **[Mistral AI (La Plateforme)](https://console.mistral.ai/)** | Free / Experiment tier with dynamic rate limits | Mistral open-weight & Codestral evaluation models | No (phone verify) | Yes (`https://api.mistral.ai/v1`) | Free tier may opt prompts into model training; check workspace Admin/Limits for active routes. [Docs](https://docs.mistral.ai/) |
| **[SambaNova Cloud](https://cloud.sambanova.ai/)** | Automatic Free Tier without billing card (low RPM/RPD/TPD testing caps) | Open-weight Llama, Qwen, DeepSeek variants | No | Yes (`https://api.sambanova.ai/v1`) | Very high token generation speed on RDU hardware; intended for quality evaluation. [Docs](https://docs.sambanova.ai/) |
| **[Cohere Evaluation API](https://dashboard.cohere.com/)** | **1,000 calls/month** total across Evaluation Key | Command, Embed, Rerank | No | Via v2 / Compat | Strong choice for multilingual Embeddings and Rerank prototyping; non-production use. [Rate Limits](https://docs.cohere.com/v2/docs/rate-limits) |
| **[Runcrate](https://runcrate.ai/)** | Weekly resetting free inference allowance | Open coding & chat models (DeepSeek, GLM, Qwen Flash variants) | No (with 30d+ GitHub account) | Yes | Geared toward open models and coding agents; Google sign-up requires zero-dollar card check. |
| **[OpenCode Console (Zen)](https://opencode.ai/)** | $0 input/output/cache on rotating coding models (~10 models) | Rotating free coding models (e.g., DeepSeek Flash, HY4 Flash, Nemotron VL) | No | Yes | Built into OpenCode CLI (`/connect`). Check per-model Zero Data Retention (ZDR) badges before sending private code. |

### 1.2 Generous Signup Grants & Trial Credits

| Provider | Grant / Trial Offer | Notable Models | Card Required | OpenAI-Compatible | Caveats & Official Docs |
|---|---|---|---|---|---|
| **[Dahl Inference](https://inference.dahl.global/)** | **100M free tokens** upon registration | Rotating open models (DeepSeek V4 Flash, GLM Flash, MiniMax, etc.; check `/v1/models`) | No | Yes | Decentralized compute. Uses **account fingerprint** login (save it—unrecoverable if lost). New keys start at 0 tokens: manually allocate from your 100M pool. Check inactivity expiry (e.g., 7 days). |
| **[Cerebras Inference](https://cloud.cerebras.ai/)** | **$5 one-time promotional credit** (valid 30 days) | High-speed Llama, Qwen open weights | **Yes** | Yes (`https://api.cerebras.ai/v1`) | Wafer-scale ultra-fast inference. Requires a valid payment method; no auto-charge after credits expire, not permanently free. [Pricing](https://www.cerebras.ai/pricing) |

### 1.3 Keyless, Frontend & Community Gateways

> [!WARNING]
> Best suited for rapid demos, personal scripts, and learning. Availability, rate limits, and model rosters fluctuate without SLA.

| Platform | How It Works / Quota | Notable Models | Signup Required | Notes |
|---|---|---|---|---|
| **[Pollinations.ai](https://pollinations.ai/)** | Unlimited keyless image API; entry-level "Pollen" credits for text/multimodal | Flux (image), rotating text/multimodal models | No (image) / Optional (text) | Simple URL/REST calls; great for zero-friction prototyping. |
| **[Puter.js](https://developer.puter.com/)** | Client-side JS library using a "User-Pays" model (zero developer API keys or backend) | OpenAI, Claude, Gemini, DeepSeek, xAI | No developer billing | Ideal for pure frontend web apps where end users cover compute through Puter accounts. [Docs](https://docs.puter.com/) |
| **[UncloseAI](https://uncloseai.com/)** | Zero-signup OpenAI-compatible public endpoints | Hermes, Qwen Coder, TTS | No | Community-hosted open-source initiative for experimentation. |
| **[LLM7.io](https://llm7.io/)** | Unified gateway with rotating free-tier open models | Rotating open-weight & compact models | Optional / API Key | Endpoint: `https://api.llm7.io/v1`. Free model availability changes frequently. |
| **[AnyAPI.ai](https://anyapi.ai/)** | Unified multi-model router with free entry tier | Llama, Qwen, Gemma, Mistral, DeepSeek, etc. | Yes | Check live console for current RPM/RPD caps and eligible free models. |

---

## 2. China Domestic Free LLM APIs

Accessible directly from Mainland China without a proxy; most require real-name verification (实名认证) for domestic accounts and offer OpenAI-compatible endpoints.

| Provider | Free Quota & Policy | Notable Models | Verification / Limits | Official Portal & Docs |
|---|---|---|---|---|
| **[AMD Radeon Cloud Token Factory](https://developer.amd.com.cn/radeon/tokenfactory)** | **Daily resetting free quota** (millions of tokens/day equivalent), no card | DeepSeek V4 Flash, Qwen Flash, GLM & vision models | OpenAI & Anthropic compatible (`https://developer.amd.com.cn/radeon/api/v1`, `rc-` key); supports social logins | [Portal](https://developer.amd.com.cn/radeon/tokenfactory) |
| **[ModelScope (魔搭社区)](https://modelscope.cn/)** | **2,000 free API calls/day** (capped per flagship model) | Qwen, DeepSeek, GLM, Flux / Qwen-Image | Requires binding Aliyun account; OpenAI (`https://api-inference.modelscope.cn/v1/`) & partial Anthropic compat; dev/test only | [ModelScope](https://modelscope.cn/) |
| **[Zhipu AI (智谱 BigModel / Z.ai)](https://open.bigmodel.cn/)** | **Permanently $0** on designated Flash models | `glm-4.7-flash` (200K), `glm-4.5-flash`, `glm-4.6v-flash` / `glm-4v-flash` (vision), `cogvideox-flash` (video) | Concurrency-limited. Note: newer GLM-5.x Flash models are low-cost paid, not permanently free. International portal: [Z.ai](https://z.ai/) (`https://api.z.ai/api/paas/v4`) | [Pricing](https://docs.bigmodel.cn/cn/guide/start/pricing) |
| **[SiliconFlow (硅基流动)](https://cloud.siliconflow.cn/)** | Selected open models & embeddings **permanently free** + new-user starter credits | `BAAI/bge-m3`, `tencent/Hunyuan-MT-7B`, select compact Qwen/DeepSeek/GLM open weights | Free status is **per exact model ID** (Pro variants are paid); verify on live pricing page before calling | [Pricing](https://siliconflow.cn/pricing) |
| **[Alibaba Cloud Model Studio (阿里云百炼)](https://bailian.console.aliyun.com/)** | **~1M free tokens per eligible model** (tens of models), valid **90 days** | Qwen series, DeepSeek, partner models | CN site: Beijing region (`cn-beijing`) only; Intl site ([Model Studio Global](https://modelstudio.console.alibabacloud.com/)): Singapore region. **Enable "Stop when free quota exhausted"** to avoid auto-billing | [Free Quota Docs](https://help.aliyun.com/zh/model-studio/new-free-quota) |
| **[Volcengine Ark (火山引擎方舟)](https://console.volcengine.com/ark)** | **Daily refreshing free quota** (typically 2M+ tokens/day for eligible programs) | Doubao & hosted open models | Requires real-name verification & opting into eligible experience/collaboration plan in console; review data-optimization terms | [Console](https://console.volcengine.com/ark) |
| **[Tencent Cloud Hunyuan (腾讯云混元)](https://cloud.tencent.com/product/hunyuan)** | Starter pack: **1M text + 1M embedding tokens** (1-year validity) | Hunyuan series & embeddings | Long validity period; check TokenHub/console for active promos | [Hunyuan](https://cloud.tencent.com/product/hunyuan) |
| **[WeChat Mini Program Growth Plan / CloudBase](https://mp.weixin.qq.com/)** | **1B tokens + 100K image generations** (valid 6 months) | CloudBase-supported LLM & image models | **Phase 2 open until 2026-12-31.** Strictly limited to eligible WeChat Mini Programs & CloudBase server calls (not a general external API) | [Program Docs](https://docs.cloudbase.net/ai/ai-inspire-plan) |
| **[Baidu Qianfan (百度智能云千帆)](https://qianfan.cloud.baidu.com/)** | **1M tokens per eligible model** (valid 90 days) + select free lightweight models | ERNIE-Speed & selected catalog models | Per-model independent quotas; requires real-name verification | [Console](https://qianfan.cloud.baidu.com/) |
| **[iFlytek Spark (讯飞星火)](https://xinghuo.xfyun.cn/)** | Starter test token packs per model tier (~200K+ tokens) | Spark Ultra / Max / Pro / Lite | Good for quick evaluation and Chinese speech/text workflows | [Open Platform](https://xinghuo.xfyun.cn/) |

---

## 3. AI Agent, Search, RAG & Speech APIs

Building real AI agents requires more than chat tokens—here are the top official free tiers for search, web scraping, PDF parsing, embeddings, and speech.

### 3.1 Web Search, Crawling & Document Parsing

| Provider | Free Tier & Quota | Card Required | Best For | Official Docs |
|---|---|---|---|---|
| **[Tavily](https://tavily.com/)** | **1,000 API credits/month** (resets monthly, non-rollover) | No | Agent-ready web search, extract, map & crawl (1 credit basic, 2 credits advanced) | [Tavily Docs](https://docs.tavily.com/) |
| **[Exa](https://exa.ai/)** | **$10 recurring monthly credits** (~2,500 Lite searches) + $10 onboarding bonus | No | Semantic/neural search returning clean text & highlights for LLMs | [Exa Pricing](https://exa.ai/pricing) |
| **[Jina AI](https://jina.ai/)** | **10M free tokens** (free API key: 500 RPM Reader, 100 RPM Search) + keyless `r.jina.ai` (20 RPM) | No | Converting any URL to clean LLM-ready Markdown, web search, embeddings & reranking (free tokens are non-commercial) | [Jina Reader](https://jina.ai/reader/) |
| **[Firecrawl](https://www.firecrawl.dev/)** | **1,000 free credits/month** (1 credit/page scrape or crawl) | No | JS-rendered web scraping & site crawling directly into Markdown or structured JSON | [Firecrawl Pricing](https://www.firecrawl.dev/pricing) |
| **[LlamaParse](https://cloud.llamaindex.ai/)** | **10,000 free credits/month** (~10,000 pages in Fast mode) | No | Parsing complex PDFs, tables, charts, and slides into RAG-ready Markdown (1–25 credits/page depending on mode) | [LlamaCloud](https://cloud.llamaindex.ai/) |

### 3.2 Embeddings & Reranking

| Provider | Free Quota | Card Required | Notes |
|---|---|---|---|
| **[Voyage AI](https://www.voyageai.com/)** | Generous one-time trial token grants per model series | No (for trial) | Top-ranked retrieval embeddings & rerankers; switches to Pay-As-You-Go once trial tokens are used. |
| **[Google Gemini Embeddings](https://ai.google.dev/gemini-api/docs/pricing)** | Included in Google AI Studio free tier | No | Multilingual embeddings with free rate-limited access. |
| **[SiliconFlow (`BAAI/bge-m3`)](https://siliconflow.cn/pricing)** | Permanently free on listed open embedding/rerank models | No | Fast direct access from China; check live model pricing table. |
| **[Cohere Embed & Rerank](https://docs.cohere.com/v2/docs/rate-limits)** | Shared 1,000 calls/month via Evaluation Key | No | Great for testing hybrid search reranking pipelines. |
| **[Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/)** | Shared 10,000 Neurons/day | No | Very low Neuron cost for BGE embeddings at the edge. |

### 3.3 Speech-to-Text (STT) & Text-to-Speech (TTS)

| Provider | Free Quota | Card Required | Capabilities & Limits |
|---|---|---|---|
| **[Deepgram](https://deepgram.com/)** | **$200 non-expiring signup credits** | No | Nova STT & Aura TTS; covers tens of thousands of audio minutes (one-time grant, not monthly). |
| **[AssemblyAI](https://www.assemblyai.com/)** | **Up to $50 free credits** | No | High-accuracy pre-recorded & real-time streaming speech-to-text trial. |
| **[ElevenLabs](https://elevenlabs.io/)** | **10,000 characters/month** (~10 min audio) | No | Recurring monthly TTS; non-commercial evaluation only, attribution required. |
| **[Groq Whisper](https://console.groq.com/)** | Free plan rate-limited calls | No | Ultra-fast Whisper large-v3 / turbo transcription via OpenAI-compatible audio endpoint. |

---

## 4. Free AI Video, Image & Music Generation

> [!NOTE]
> Credits are **not** comparable across platforms—consumption depends on model, resolution, duration, and audio. Always check watermark and commercial-use policies.

### 4.1 Video Generation (API & Web)

| Platform | Access | Free Quota | Key Limits & Notes | Official Docs |
|---|---|---|---|---|
| **[Zhipu CogVideoX-Flash](https://open.bigmodel.cn/)** | **API** | Official $0 free video model (`cogvideox-flash`) | Supports text-to-video & image-to-video; CN direct; rate limits per console | [Model Docs](https://docs.bigmodel.cn/cn/guide/models/free/cogvideox-flash) |
| **[Alibaba Cloud HappyHorse 1.1](https://bailian.console.aliyun.com/)** | **API** | 10s free each for t2v, i2v, r2v (`happyhorse-1.1-*`) | Beijing region (`cn-beijing`) only; 90-day validity; failed jobs not billed | [Pricing](https://help.aliyun.com/zh/model-studio/model-pricing) |
| **[Runware Startup Program](https://runware.ai/startup-program)** | **API** | Apply for up to **$1,000 non-expiring credits** | Application-based (not instant): requires real MVP, company domain email & review | [Program](https://runware.ai/startup-program) |
| **[Replicate Try for Free](https://replicate.com/collections/try-for-free)** | **API / Web** | Limited free trial runs on select video models | Includes models like `minimax/video-01`, `luma/reframe-video`; finite trial runs | [Collection](https://replicate.com/collections/try-for-free) |
| **[Google Flow](https://labs.google/fx/tools/flow)** | Web | **50 Flow credits/day** (no subscription needed) | Supports Veo Lite / Omni Flash; non-rollover; region-restricted; peak-hour pauses possible | [Help](https://support.google.com/flow/answer/16526234) |
| **[Google Vids](https://vids.google.com/)** | Web | **60s/month AI video clips** + 6 AI Avatars + 50 AI credits/mo | Eligible personal Google accounts; availability varies by region | [Help](https://support.google.com/docs/answer/15609411) |
| **[Dreamina](https://dreamina.capcut.com/ai-tool/home)** | Web | Daily free credits (**120/day** for US accounts; varies by region) | Seedance models; shared between image & video | [Credits FAQ](https://dreamina.capcut.com/ai-image/dreamina-daily-credits-for-image-and-video) |
| **[PixVerse](https://app.pixverse.ai/)** | Web | 60 initial + **30–60 daily free credits** (resets UTC 00:00) | 540p max, watermarked; jobs >60 credits skip daily free pool | [Help Center](https://pixverse.ai/en/help-center/credits) |
| **[HeyGen](https://www.heygen.com/)** | Web | **Up to 3 AI avatar videos/month** (1–3 by region) | Max 1 min/video, watermarked; specialized for talking-head / presenter videos | [Pricing](https://www.heygen.com/pricing) |
| **[Runway](https://runway.com/)** | Web | **125 one-time credits** + 5GB storage | Non-refreshing, watermarked; good for one-time evaluation | [Free Plan](https://help.runwayml.com/hc/en-us/articles/50404627334547-Free-plan-details) |
| **[Adobe Firefly](https://firefly.adobe.com/)** | Web | Limited free image/video/audio generations | Exact free counts vary by account & region | [Plans](https://www.adobe.com/products/firefly/plans.html) |
| **[Pika](https://pika.art/)** | Web | ~80 monthly free credits | Watermarked output; short clips & effects | [Pika](https://pika.art/) |

### 4.2 Image & Music Generation

| Platform | Category | Free Quota | Signup Required | Notes |
|---|---|---|---|---|
| **[Pollinations.ai](https://pollinations.ai/)** | Image (API & Web) | Unlimited Flux image generation | No | Keyless REST/URL generation; zero friction |
| **[Vheer](https://vheer.com/)** | Image (Web) | Unlimited, no watermark | No | Fast browser-based image generator |
| **[Microsoft Designer (Image Creator)](https://designer.microsoft.com/image-creator)** | Image (Web) | Free generations (personal use) | Yes | Powered by OpenAI / Microsoft image models |
| **[Ideogram](https://ideogram.ai/)** | Image (Web) | ~10 credits/week (~40 images) | Yes | Best-in-class text rendering inside images |
| **[Leonardo.ai](https://leonardo.ai/)** | Image (Web) | Daily refreshing free tokens | Yes | Wide range of Flux & proprietary fine-tuned styles |
| **[Krea.ai](https://www.krea.ai/)** | Image (Web) | Daily free generations (watermarked) | Yes | Real-time canvas & Flux/SD models |
| **[Suno](https://suno.com/)** | Music (Web) | **50 credits/day** (~10 songs/day) | Yes | Non-commercial use on free plan |
| **[Udio](https://www.udio.com/)** | Music (Web) | **10 credits/day** | Yes | High-fidelity AI music generation; non-commercial free tier |
| **[Stable Audio](https://www.stableaudio.com/)** | Music / SFX (Web) | Monthly free short clips | Yes | Great for sound effects and instrumental tracks |

---

## 5. Free AI Coding Agents, IDEs & Compute

### 5.1 AI IDEs & CLI Coding Agents

| Tool | Type | Free Tier Details | Key Limits & Notes |
|---|---|---|---|
| **[OpenCode](https://opencode.ai/)** | CLI Agent (MIT) | 100% open-source; 75+ providers, BYOK, local Ollama + **OpenCode Console** rotating free models | Best open-source terminal agent for pairing with free APIs or local models |
| **[Google Antigravity](https://antigravity.google.com/)** | Agentic IDE / CLI | **$0 Individual Free tier**: unlimited Tab completions, unlimited Commands, weekly-refreshing agent quotas | Weekly quota window (upgrading to Google AI Pro/Ultra unlocks faster rolling refreshes & Remote Agents) |
| **[GitHub Copilot](https://github.com/features/copilot/plans)** | IDE Extension / CLI | **Copilot Free**: 2,000 completions/mo + limited AI credits | Verified students ([Education Pack](https://education.github.com/pack)), teachers & popular OSS maintainers qualify for free Student/Pro tiers |
| **[Kiro (AWS)](https://kiro.dev/)** | Spec-Driven IDE | **50 free credits/month** perpetual free tier | **Kiro Students**: 1,000 credits/mo for 1 year at eligible universities |
| **[Trae](https://www.trae.ai/)** | AI-Native IDE | Free plan with Auto-mode quota & ~5,000 completions/mo | Standard queue; no manual model switching on Free tier |
| **[Cursor](https://www.cursor.com/)** | AI Code Editor | **Hobby ($0)**: limited monthly Tab completions & slow-queue model requests | Evaluation-oriented tier; heavy daily use exhausts quota quickly |
| **[Devin Desktop (formerly Windsurf)](https://cognition.ai/)** | AI IDE / Agent Hub | Free tier with unlimited Tab completions & limited agent quotas | Rebranded under Cognition; good baseline autocomplete |
| **[Atlassian Rovo Dev](https://www.atlassian.com/software/rovo-dev)** | Dev Agent | **350 credits/user/month** (site-level free tier) | Requires activation alongside eligible Jira/Confluence plans |
| **[WorkBuddy](https://www.workbuddy.cn/)** | AI Coding & Workspace | CN: 500 base credits/mo + 5,000 completions + 5GB/app hosting; Global ([workbuddy.ai](https://www.workbuddy.ai/)): up to 1,000 credits/mo via daily active bonuses | Shares credits with CodeBuddy on the same account |
| **[Cline](https://github.com/cline/cline)** / **[Roo Code](https://github.com/RooCodeInc/Roo-Code)** / **[Aider](https://aider.chat/)** | Open-Source BYOK Agents | 100% free open-source extensions & CLI | Plug in any free OpenAI-compatible API from Sections 1–2 or local Ollama |

### 5.2 Local Inference, Free GPUs & Dev Sandboxes

| Platform | Free Quota | Best For |
|---|---|---|
| **[Ollama](https://ollama.com/)** | Unlimited local inference (`http://localhost:11434/v1`) | Zero-cost, 100% private local LLMs on Apple Silicon / NVIDIA / AMD GPUs (note: Ollama Cloud `:cloud` remote models are pay-as-you-go / limited starter credits) |
| **[Google Colab](https://colab.research.google.com/)** | Free GPU / TPU notebook runtimes (dynamic session limits) | Prototyping, fine-tuning small models, running open-source inference notebooks |
| **[Kaggle Notebooks](https://www.kaggle.com/code)** | **~30 hours/week free GPU** (T4/P100) + TPU quota | Verified phone account required; generous weekly compute for training & evals |
| **[GitHub Codespaces](https://github.com/codespaces)** | **120 core-hours/month** + 15GB storage (Free personal tier) | Cloud dev environments (60 hrs/mo on 2-core machines); not a GPU host |
| **[GitHub Actions](https://docs.github.com/en/billing/reference/product-usage-included)** | **$12/month** compute allowance (private repos) + free public-repo runners | CI/CD, scheduled AI agent workflows, automated benchmarks |
| **[GitHub Student Developer Pack](https://education.github.com/pack)** | Verified student partner bundle | Free Copilot, cloud credits, domain & developer tooling |

---

## 6. Official Free Web Chat & Research Tools

Verified **official** platforms only—no third-party cookie-sharing proxies.

| Platform | Signup Required | Highlights & Free Limits |
|---|---|---|
| **[LMArena (Chatbot Arena)](https://lmarena.ai/)** | No | Free side-by-side access to 40+ frontier & open models for evaluation |
| **[Perplexity](https://www.perplexity.ai/)** | Optional | Unlimited basic AI web search + limited daily Pro searches |
| **[ChatGPT](https://chatgpt.com/)** | Optional | Official free tier + up to 3 active [Scheduled Tasks](https://chatgpt.com/tasks) |
| **[Google Gemini](https://gemini.google.com/)** | Optional | Official Gemini web/mobile chat, Canvas & limited Deep Research |
| **[NotebookLM](https://notebooklm.google.com/)** | Yes | **100 free notebooks** (50 sources each) for papers/PDFs/videos → summaries, podcasts, slides |
| **[Claude](https://claude.ai/)** | Yes | Official free access with demand-based rolling 5-hour usage windows |
| **[DeepSeek Chat](https://chat.deepseek.com/)** | Yes | Free official access to DeepSeek chat & reasoning models with web search |
| **[Kimi](https://kimi.com/)** | Optional | Long-context file analysis, search & reasoning |
| **[Mistral Le Chat](https://chat.mistral.ai/)** | Optional | Fast European frontier chat; no-signup trial + higher signed-in limits |
| **[Grok](https://grok.com/)** | Optional | Free access with rolling 2-hour rate windows |
| **[Microsoft Copilot](https://copilot.microsoft.com/)** | Optional | Free web chat + limited daily image creation |
| **[Meta AI](https://www.meta.ai/)** | Yes | Official Llama chat & image generation (region-dependent) |
| **[Hugging Face Spaces](https://huggingface.co/spaces)** | Optional | Thousands of free community-hosted AI demos (LLM, vision, TTS, video) |
| **[Poe](https://poe.com/)** | Yes | Daily refreshing free points across multiple model families |
| **[Yupp](https://yupp.ai/)** | Yes | Compare side-by-side AI responses to earn free usage credits |
| **[Doubao (豆包)](https://www.doubao.com/)** | Yes | Free Chinese consumer AI chat; Doubao Work offers periodic check-in & low-multiplier promos |

---

## 7. Bonus: Subscription-Bundled API & Cloud Credits

These are **not** $0 free tiers—they are frequently overlooked developer credits already included with paid consumer subscriptions.

| Subscription | Included Developer / Cloud Perks | Official Docs |
|---|---|---|
| **ChatGPT Pro / Business** | Eligible Pro tiers ($100/$200/$500) receive matching monthly **OpenAI API credits** (claimed via Settings → Billing after 7 days; resets each cycle, not usable for Codex API keys). Business pools up to $500/mo. Plus/Pro also include **ChatGPT Sites** app hosting (up to 10GB DB per site). | [OpenAI Help](https://help.openai.com/en/articles/20001626-api-credits-benefit-for-eligible-chatgpt-subscriptions) |
| **Google AI Pro / Ultra** | **Google AI Pro**: $10/mo Google Cloud / GenAI developer credit, 200 Colab CCU, 1,000 monthly Flow credits, NotebookLM Pro (500 notebooks). **Ultra 5x / 20x**: $40 / $100 monthly developer credits + higher Antigravity limits. | [Developer Benefits](https://developers.google.com/profile/help/benefits?hl=en) |

---

## 8. Model Leaderboards & Benchmarks

Use independent benchmarks to pick the best free model for your task:

| Leaderboard | Focus |
|---|---|
| **[LMArena Leaderboard](https://lmarena.ai/leaderboard)** | Crowdsourced blind human preference Elo rankings (Chat, Coding, Vision, Search) |
| **[Artificial Analysis](https://artificialanalysis.ai/)** | Independent intelligence, output speed (tokens/sec), latency & price benchmarks |
| **[OpenRouter Rankings](https://openrouter.ai/rankings)** | Real-world developer usage rankings by category (Programming, Roleplay, etc.) |
| **[LiveBench](https://livebench.ai/)** | Contamination-free monthly-updated objective benchmarks (Reasoning, Coding, Math, Data) |
| **[Open LLM Leaderboard](https://huggingface.co/spaces/HuggingFaceH4/open_llm_leaderboard)** | Cross-domain evaluations across thousands of open-weight models |
| **[MTEB Leaderboard](https://huggingface.co/spaces/mteb/leaderboard)** | Multilingual text embedding & retrieval benchmarks (100+ languages) |

---

## 9. Quick Start (OpenAI-Compatible Setup)

Almost every LLM provider listed in Sections 1 and 2 works with the standard OpenAI SDK—just swap `base_url`, `api_key`, and `model`:

### cURL Example (OpenRouter Free Model)

```bash
export API_KEY="your-official-api-key"
export BASE_URL="https://openrouter.ai/api/v1"
export MODEL_ID="REPLACE_WITH_LIVE_FREE_MODEL_ID" # e.g., check https://openrouter.ai/models?max_price=0

curl "$BASE_URL/chat/completions" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d "{
    \"model\": \"$MODEL_ID\",
    \"messages\": [{\"role\": \"user\", \"content\": \"Hello!\"}]
  }"
```

### Python Example (Universal OpenAI SDK)

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["FREE_AI_API_KEY"],
    base_url=os.environ.get("FREE_AI_BASE_URL", "https://api.groq.com/openai/v1"),
)

resp = client.chat.completions.create(
    model=os.environ["FREE_AI_MODEL"],
    messages=[{"role": "user", "content": "Explain REST APIs in 2 sentences."}],
)
print(resp.choices[0].message.content)
```

**Common `BASE_URL` Reference:**
- **OpenRouter**: `https://openrouter.ai/api/v1`
- **GroqCloud**: `https://api.groq.com/openai/v1`
- **NVIDIA NIM**: `https://integrate.api.nvidia.com/v1`
- **SambaNova**: `https://api.sambanova.ai/v1`
- **Mistral**: `https://api.mistral.ai/v1`
- **ModelScope**: `https://api-inference.modelscope.cn/v1/`
- **AMD Token Factory**: `https://developer.amd.com.cn/radeon/api/v1`
- **Zhipu Z.ai**: `https://api.z.ai/api/paas/v4`
- **Local Ollama**: `http://localhost:11434/v1`

---

## 10. Retired Services, Common Myths & Safety Checklist

### Retired or Changed Policies (Outdated Info You'll Still See Online)

- **GitHub Models API — RETIRED (2026-07-30):** GitHub officially sunsetted the GitHub Models catalog, free inference API, Playground, and BYOK. Do not follow legacy tutorials targeting it.
- **Hugging Face Inference Providers (Free):** Free accounts receive **$0/month** in Inference Provider credits (the older $0.10/month free credit was removed; $2/month is for paid PRO subscribers).
- **Chutes.ai:** No longer provides a free tier; requires a minimum deposit top-up.
- **Gemini CLI / Qwen Code unpaid OAuth tiers:** Unpaid personal OAuth quotas have been tightened or sunsetted; use Google Antigravity's $0 plan, BYOK free API keys, or local Ollama instead.
- **No Guaranteed Signup Free Credits:** OpenAI API, Anthropic API, DeepSeek API, Moonshot/Kimi API, and xAI Grok API do **not** offer universal guaranteed free signup credits—always verify your own console billing page.
- **Zhipu GLM-5.x Flash:** While older `glm-4.7-flash` / `glm-4.6v-flash` models are permanently free, newer GLM-5.x Flash models are low-cost paid models.
- **Cloudflare Workers AI "10,000 requests/day":** Myth—the free unit is **10,000 Neurons/day**, and actual request counts depend heavily on model size and token volume.

### Safety & Cost Checklist

1. **Never expose keys:** Store keys in environment variables (`.env` in `.gitignore`), never in commits, frontend bundles, issues, or screenshots.
2. **Enable hard spend caps:** On cloud platforms with trial credits (e.g., Alibaba Cloud Bailian's "Stop when free quota exhausted"), explicitly disable auto pay-as-you-go rollover.
3. **Protect sensitive data:** Assume free-tier prompts are logged or used for training unless the provider explicitly guarantees Zero Data Retention (ZDR).
4. **Skip shady proxies:** Never paste your primary account cookies, OAuth tokens, or API keys into unofficial reverse-proxy websites.
5. **Handle `429` gracefully:** Implement exponential backoff and fallback providers; never rely on free tiers for production SLAs.

---

## Friends & Community

- **[LINUX DO](https://linux.do/)** — An active developer & AI enthusiast community sharing tech discussions, open-source tools, and AI resources.

## Contributing

Found a newly launched official free tier, a quota change, or a retired endpoint? Contributions are very welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a Pull Request or Issue.

## License

This project is licensed under the [MIT License](LICENSE). This repository is an informational directory only—it does not host, sell, or distribute API keys.
