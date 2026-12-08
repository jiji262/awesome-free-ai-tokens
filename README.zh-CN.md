# Awesome Free AI Tokens（免费 AI Token 与 API 额度精选导航）

<div align="center">

**精选、定期核验的免费 AI API Token、大模型推理免费层、Agent/RAG 接口、编程工具与多模态免费资源合集。**

[English](README.md) | **简体中文**

[![最后核验](https://img.shields.io/badge/%E6%9C%80%E5%90%8E%E6%A0%B8%E9%AA%8C-2026--12-brightgreen)](#)
[![欢迎 PR](https://img.shields.io/badge/PRs-welcome-blue)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

> [!IMPORTANT]
> **使用前必读：**
> - **免费网页聊天 ≠ 免费 API。** 消费级对话产品与开发者开放平台通常是两套独立的计费体系。
> - **一次性试用金 ≠ 永久免费层。** 使用前请务必确认有效期、是否需要绑卡以及用完后是否会自动转按量付费。
> - **数据隐私提醒。** 多数免费 API 层可能将输入/输出用于产品改进或模型训练（除非官方明确声明零数据留存 ZDR），请勿传入机密或敏感信息。
> - **严格筛选。** 本仓库主动过滤了非官方逆向代理、共享/泄露 Key、已失效站点及已过期活动。下列信息均基于 **2026 年 12 月** 公开文档核对，实际额度请以各厂商控制台实时展示为准。

---

## 目录

- [按场景快速选型](#按场景快速选型)
- [1. 海外免费大模型 API](#1-海外免费大模型-api)
  - [1.1 长期免费层 / 周期刷新额度](#11-长期免费层--周期刷新额度)
  - [1.2 大额注册赠金 / 试用额度](#12-大额注册赠金--试用额度)
  - [1.3 免注册 / 前端免密钥 / 社区聚合网关](#13-免注册--前端免密钥--社区聚合网关)
- [2. 国内直连免费大模型 API](#2-国内直连免费大模型-api)
- [3. AI Agent、联网搜索、RAG 与语音 API](#3-ai-agent联网搜索rag-与语音-api)
  - [3.1 联网搜索、网页抓取与文档解析](#31-联网搜索网页抓取与文档解析)
  - [3.2 向量嵌入（Embedding）与重排（Rerank）](#32-向量嵌入embedding与重排rerank)
  - [3.3 语音识别（STT）与语音合成（TTS）](#33-语音识别stt与语音合成tts)
- [4. 免费 AI 视频、图像与音乐生成](#4-免费-ai-视频图像与音乐生成)
  - [4.1 AI 视频生成（API 与网页端）](#41-ai-视频生成api-与网页端)
  - [4.2 AI 图像与音乐生成](#42-ai-图像与音乐生成)
- [5. 免费 AI 编程 Agent、IDE 与算力](#5-免费-ai-编程-agentide-与算力)
  - [5.1 AI 编程 IDE 与命令行 Agent](#51-ai-编程-ide-与命令行-agent)
  - [5.2 本地推理、免费 GPU 与云端开发沙盒](#52-本地推理免费-gpu-与云端开发沙盒)
- [6. 官方免费网页对话与研究工具](#6-官方免费网页对话与研究工具)
- [7. 附：付费会员容易忽略的隐藏 API / 云赠金](#7-附付费会员容易忽略的隐藏-api--云赠金)
- [8. 大模型榜单与独立评测](#8-大模型榜单与独立评测)
- [9. 快速上手（OpenAI 兼容接口配置）](#9-快速上手openai-兼容接口配置)
- [10. 已失效政策、常见误区与安全清单](#10-已失效政策常见误区与安全清单)
- [友情链接](#友情链接)
- [参与贡献](#参与贡献)

---

## 按场景快速选型

| 你的目标 | 优先推荐 | 核心注意事项 |
|---|---|---|
| **零成本调用主流海外大模型 API** | [Google AI Studio](#11-长期免费层--周期刷新额度)、[OpenRouter `:free`](#11-长期免费层--周期刷新额度) | 免费层输入可能用于模型改进；注意各模型实时限速 |
| **极低延迟、高速吐字推理** | [GroqCloud](#11-长期免费层--周期刷新额度)、[SambaNova Cloud](#11-长期免费层--周期刷新额度)、[Cerebras](#12-大额注册赠金--试用额度) | 单次 TPM/RPD 限制偏紧；Cerebras 试用金需绑支付方式 |
| **大额度批处理与开源模型测试** | [Dahl Inference](#12-大额注册赠金--试用额度)、[AMD Token Factory](#2-国内直连免费大模型-api) | 模型随算力轮换，以 `/v1/models` 实时列表与重置规则为准 |
| **国内网络直连、稳定开发测试** | [魔搭 ModelScope](#2-国内直连免费大模型-api)、[智谱 BigModel](#2-国内直连免费大模型-api)、[硅基流动](#2-国内直连免费大模型-api)、[阿里云百炼](#2-国内直连免费大模型-api) | 试用额度平台务必开启“免费额度用完即停”防扣费 |
| **Agent 联网搜索、抓取与 PDF 解析** | [Tavily](#31-联网搜索网页抓取与文档解析)、[Exa](#31-联网搜索网页抓取与文档解析)、[Jina AI](#31-联网搜索网页抓取与文档解析)、[Firecrawl](#31-联网搜索网页抓取与文档解析)、[LlamaParse](#31-联网搜索网页抓取与文档解析) | 不同搜索深度/解析模式消耗的积分倍率不同 |
| **零成本 AI 编程工作流** | [OpenCode](#51-ai-编程-ide-与命令行-agent)、[Google Antigravity](#51-ai-编程-ide-与命令行-agent)、[GitHub Copilot Free](#51-ai-编程-ide-与命令行-agent)、[Ollama](#52-本地推理免费-gpu-与云端开发沙盒) | 免费 Agent 额度通常按周或按月限额，可配合本地模型兜底 |
| **免费 AI 视频生成 API** | [智谱 CogVideoX-Flash](#41-ai-视频生成api-与网页端)、[阿里云 HappyHorse 1.1](#41-ai-视频生成api-与网页端)、[Runware Startup](#41-ai-视频生成api-与网页端) | 免费视频接口存在并发、地域或创业申请门槛 |

---

## 1. 海外免费大模型 API

下列绝大多数服务商均提供 **OpenAI 兼容接口**（`/v1/chat/completions`），只需替换 `base_url`、`api_key` 和模型 ID 即可直接接入 Cherry Studio、OpenCode、Cline、Continue、LangChain、Dify 等客户端和框架。

### 1.1 长期免费层 / 周期刷新额度

| 平台 | 免费额度与限制 | 代表免费模型 | 是否需绑卡 | OpenAI 兼容 | 说明与官方来源 |
|---|---|---|---|---|---|
| **[Google AI Studio (Gemini API)](https://aistudio.google.com/)** | $0 免费层；按项目维度限制 RPM/TPM/RPD（太平洋时间午夜重置） | Gemini Flash / Flash-Lite 系列、Gemini 4 Hydrogen、Gemma、Embedding | 否 | 是（兼容端点） | 绑定 Google Cloud 结算后会转为付费层；EEA/英国/瑞士以外地区的免费层数据可能用于改进产品。[定价文档](https://ai.google.dev/gemini-api/docs/pricing) |
| **[OpenRouter](https://openrouter.ai/models?max_price=0)** | 免费模型 20 RPM、50 次/日（账户累计购买 ≥ $10 额度后可提至 1,000 次/日） | 带 `:free` 后缀的轮换开源/免费模型（Llama、Qwen、DeepSeek、GLM 等） | 否 | 是（`https://openrouter.ai/api/v1`） | 模型 ID 必须带 `:free`；失败请求也可能计入日限额；上游隐私策略因模型而异。[定价文档](https://openrouter.ai/pricing) |
| **[GroqCloud](https://console.groq.com/)** | 按模型划分 Free Plan 限额（如 ~30 RPM、1,000 RPD，TPM 较紧） | `openai/gpt-oss-*`、Llama、Qwen、Whisper 语音识别 | 否 | 是（`https://api.groq.com/openai/v1`） | 自研 LPU 芯片推理极快；单次输入报文和 TPM 上限较严格，适合短上下文低延迟场景。[限速文档](https://console.groq.com/docs/rate-limits) |
| **[Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/)** | **每天 10,000 Neurons**（UTC 00:00 重置） | Llama、Qwen、Gemma、Embedding、Whisper、Flux | 否 | 是 | 计量单位是 Neurons，**不是**每天 1 万次请求；部分模型单次上下文偏小，长文需切分。[定价文档](https://developers.cloudflare.com/workers-ai/platform/pricing/) |
| **[NVIDIA NIM (API Catalog)](https://build.nvidia.com/)** | 开发者免费原型试用额度（默认约 40 RPM，以实际为准） | Nemotron、MiniMax Flash、GLM Flash、Llama、Qwen 等开源模型 | 否 | 是（`https://integrate.api.nvidia.com/v1`） | 仅限开发评估与原型验证，不可用于生产；部分地区注册可能需要手机号短信验证。 |
| **[Mistral AI (La Plateforme)](https://console.mistral.ai/)** | 免费/实验档（Free / Experiment Tier），动态限速 | Mistral 开源权重与 Codestral 评估模型 | 否（需手机验证） | 是（`https://api.mistral.ai/v1`） | 免费实验层可能将数据用于模型训练；具体可用路由请以控制台 Limits 页面为准。[官方文档](https://docs.mistral.ai/) |
| **[SambaNova Cloud](https://cloud.sambanova.ai/)** | 未绑卡账号自动归入 Free Tier（较低的 RPM/RPD/TPD 测试上限） | Llama、Qwen、DeepSeek 等开源模型 | 否 | 是（`https://api.sambanova.ai/v1`） | RDU 专用硬件，吞吐速度极快，适合快速测试模型输出质量。[官方文档](https://docs.sambanova.ai/) |
| **[Cohere Evaluation API](https://dashboard.cohere.com/)** | Evaluation Key 免费测试，**每月合计 1,000 次调用** | Command、Embed、Rerank | 否 | 支持 v2 / 兼容 | 多语言 Embedding 与 Rerank 效果优秀，适合检索评估，非生产免费。[限速文档](https://docs.cohere.com/v2/docs/rate-limits) |
| **[Runcrate](https://runcrate.ai/)** | **每周重置**的免费推理额度 | 面向代码与对话的开源模型（DeepSeek、GLM、Qwen Flash 系列） | 否（需满 30 天 GitHub 账号） | 是 | 专为开源模型与编程 Agent 优化；Google 登录需 0 元绑卡验证，GitHub 登录免卡。 |
| **[OpenCode Console (Zen)](https://opencode.ai/)** | 约 10 款轮换编程模型输入/输出/缓存均为 **$0** | 轮换免费编程模型（如 DeepSeek Flash、HY4 Flash、Nemotron VL 等） | 否 | 是 | 集成在 OpenCode 终端内（`/connect`）；部分免费模型无零留存保障，传私有代码前请看模型隐私标注。 |

### 1.2 大额注册赠金 / 试用额度

| 平台 | 免费额度 / 试用政策 | 代表模型 | 是否需绑卡 | OpenAI 兼容 | 注意事项与官方来源 |
|---|---|---|---|---|---|
| **[Dahl Inference](https://inference.dahl.global/)** | 注册直接赠送 **1 亿（100M）Token** | 去中心化算力轮换开源模型（DeepSeek V4 Flash、GLM Flash、MiniMax 等，见 `/v1/models`） | 否 | 是 | 账号基于**唯一指纹（Fingerprint）**登录，务必妥善保存（丢失无法找回）；新建 API Key 初始额度为 0，需手动从 1 亿池中分配；注意不活跃过期规则（如 7 天无请求）。 |
| **[Cerebras Inference](https://cloud.cerebras.ai/)** | 一次性 **$5 试用金**（激活后 30 天有效） | 高速 Llama、Qwen 开源模型 | **是** | 是（`https://api.cerebras.ai/v1`） | 晶圆级芯片极速推理；需绑定有效支付方式，用完不会自动扣费，非永久免费。[定价文档](https://www.cerebras.ai/pricing) |

### 1.3 免注册 / 前端免密钥 / 社区聚合网关

> [!WARNING]
> 适合快速 Demo、个人脚本和学习体验；模型列表、限速与稳定性会动态变化，切勿依赖其承载生产业务。

| 平台 | 使用方式与额度 | 代表模型 | 是否需注册 | 说明 |
|---|---|---|---|---|
| **[Pollinations.ai](https://pollinations.ai/)** | 生图接口免 Key 不限量；文本/多模态提供入门 Pollen 积分 | Flux（生图）、多款轮换文本/多模态模型 | 生图免注册 / 文本可选 | 极简 URL/REST 调用，零门槛原型开发神器。 |
| **[Puter.js](https://developer.puter.com/)** | 前端 JS SDK，采用“用户自付（User-Pays）”模式，开发者零 API Key、零后端账单 | OpenAI、Claude、Gemini、DeepSeek、xAI | 开发者免计费 | 非常适合纯前端 AI Web 应用，终端用户登录 Puter 即可分摊算力成本。[文档](https://docs.puter.com/) |
| **[UncloseAI](https://uncloseai.com/)** | 免注册、OpenAI 兼容的公益开源接口 | Hermes、Qwen Coder、TTS 语音 | 否 | 社区驱动的开源算力项目，适合本地实验与脚本测试。 |
| **[LLM7.io](https://llm7.io/)** | 统一聚合网关，提供轮换的免费开源/轻量模型 | 轮换开源及轻量模型 | 可选 / API Key | 端点：`https://api.llm7.io/v1`；具体免费型号会随时变动。 |
| **[AnyAPI.ai](https://anyapi.ai/)** | 多模型统一路由，提供免费入门额度 | Llama、Qwen、Gemma、Mistral、DeepSeek 等 | 是 | 实时 RPM/RPD 上限与免费模型清单请以控制台为准。 |

---

## 2. 国内直连免费大模型 API

国内网络可直接访问，大部分提供 OpenAI 兼容端点；国内云厂商账号通常需要实名认证。

| 平台 | 免费额度与政策 | 代表模型 | 限制与避坑提示 | 官方入口与文档 |
|---|---|---|---|---|
| **[AMD Radeon Cloud Token Factory](https://developer.amd.com.cn/radeon/tokenfactory)** | **每日自动刷新免费额度**（免绑卡，约合数百万 Token/日） | DeepSeek V4 Flash、Qwen Flash、GLM 及多模态视觉模型 | 同时兼容 OpenAI 与 Anthropic 格式（`https://developer.amd.com.cn/radeon/api/v1`，`rc-` 密钥）；支持常见社交账号登录 | [官网入口](https://developer.amd.com.cn/radeon/tokenfactory) |
| **[魔搭社区 ModelScope](https://modelscope.cn/)** | **每日 2,000 次免费 API 调用**（旗舰/深度推理模型有单独日上限） | Qwen、DeepSeek、GLM、Flux / Qwen-Image 等 | 需绑定阿里云账号；OpenAI 兼容（`https://api-inference.modelscope.cn/v1/`）及部分 Anthropic 兼容；定位开发学习，不建议高并发生产 | [魔搭官网](https://modelscope.cn/) |
| **[智谱 AI（BigModel / Z.ai）](https://open.bigmodel.cn/)** | 指定 Flash 模型 **永久 $0 免费** | `glm-4.7-flash`（200K 上下文）、`glm-4.5-flash`、`glm-4.6v-flash` / `glm-4v-flash`（视觉）、`cogvideox-flash`（视频） | 仅限并发数。**注意**：较新的 GLM-5.x Flash 属于低价付费模型，并非永久免费。国际站：[Z.ai](https://z.ai/)（`https://api.z.ai/api/paas/v4`） | [定价文档](https://docs.bigmodel.cn/cn/guide/start/pricing) |
| **[硅基流动 SiliconFlow](https://cloud.siliconflow.cn/)** | 指定开源与向量模型 **长期免费** + 新用户注册体验额度 | `BAAI/bge-m3`、`tencent/Hunyuan-MT-7B` 及部分中小参数开源模型 | 免费资格**精确到具体模型 ID**（同名 `Pro/` 版本通常收费），调用前务必核对实时价格表 | [价格表](https://siliconflow.cn/pricing) |
| **[阿里云百炼 Model Studio](https://bailian.console.aliyun.com/)** | 新人开通通常**每个模型赠送 100 万 Token**（覆盖数十款模型），**90 天有效** | 通义千问 Qwen 系列、DeepSeek 及第三方合作模型 | 国内站限**华北 2（北京）**地域；国际站（[Model Studio 国际站](https://modelstudio.console.alibabacloud.com/)）为新加坡地域。**务必开启“免费额度用完即停”**防自动扣费 | [新人免费额度规则](https://help.aliyun.com/zh/model-studio/new-free-quota) |
| **[火山引擎方舟（豆包大模型）](https://console.volcengine.com/ark)** | 实名认证并参与指定计划可享 **每日刷新免费额度**（常见每日 200 万+ Token） | 豆包系列及托管开源模型 | 需在控制台手动开通/加入协作或体验计划，注意对话数据可能按协议用于模型优化 | [控制台](https://console.volcengine.com/ark) |
| **[腾讯云混元（Hunyuan）](https://cloud.tencent.com/product/hunyuan)** | 新人包：**100 万通用 Token + 100 万 Embedding Token**（有效期 **1 年**） | 混元文本及向量模型 | 有效期在主流云厂商中较长；多模态与 Lite 模型实时活动以控制台为准 | [产品主页](https://cloud.tencent.com/product/hunyuan) |
| **[微信小程序成长计划 / CloudBase](https://mp.weixin.qq.com/)** | **10 亿 Token + 10 万张生图资源包**（领取后 **6 个月有效**） | 云开发支持的对话与生图模型 | **二期报名截至 2026-12-31**。仅限符合条件的微信小程序及云开发服务端调用，不可作通用外部后端 API | [官方活动文档](https://docs.cloudbase.net/ai/ai-inspire-plan) |
| **[百度智能云千帆](https://qianfan.cloud.baidu.com/)** | 指定模型**每款 100 万 Token**（3 个月有效）+ 部分轻量模型免费 | ERNIE-Speed 等预置模型 | 各模型免费额度相互独立，需完成实名认证 | [控制台](https://qianfan.cloud.baidu.com/) |
| **[讯飞星火](https://xinghuo.xfyun.cn/)** | 新人/开发者认证提供各档位测试包（常见每型号 20 万+ Token） | 星火 Ultra / Max / Pro / Lite | 适合中文文本、语音场景效果评测与原型验证 | [开放平台](https://xinghuo.xfyun.cn/) |

---

## 3. AI Agent、联网搜索、RAG 与语音 API

搭建真正的 AI Agent 除了对话 Token，还需要联网检索、网页抓取、文档解析、向量重排和语音接口。

### 3.1 联网搜索、网页抓取与文档解析

| 平台 | 免费额度 | 是否需绑卡 | 核心能力与说明 | 官方文档 |
|---|---|---|---|---|
| **[Tavily](https://tavily.com/)** | **每月 1,000 积分**（按月重置，不结转） | 否 | 专为 AI Agent 打造的 Search / Extract / Map / Crawl（基础搜索 1 积分，高级 2 积分） | [Tavily Docs](https://docs.tavily.com/) |
| **[Exa](https://exa.ai/)** | **每月 $10 周期额度**（约 2,500 次 Lite 搜索）+ $10 新人引导赠金 | 否 | 语义神经搜索引擎，直接返回干净正文和高亮片段给大模型 | [Exa Pricing](https://exa.ai/pricing) |
| **[Jina AI](https://jina.ai/)** | 免费 Key 送 **1,000 万 Token**（Reader 500 RPM / Search 100 RPM）+ 免 Key `r.jina.ai`（20 RPM） | 否 | 任意网页一键转 Markdown，含搜索、Embedding 与 Rerank（免费额度限非商用评估） | [Jina Reader](https://jina.ai/reader/) |
| **[Firecrawl](https://www.firecrawl.dev/)** | **每月 1,000 积分**（普通抓取/爬取 1 积分/页） | 否 | 自动处理 JS 渲染与反爬，输出 LLM 友好的 Markdown 或结构化 JSON | [Firecrawl Pricing](https://www.firecrawl.dev/pricing) |
| **[LlamaParse](https://cloud.llamaindex.ai/)** | **每月 10,000 积分**（Fast 模式约解析 1 万页） | 否 | 复杂 PDF、表格、PPT 精准结构化解析（按模式每页消耗 1–25 积分） | [LlamaCloud](https://cloud.llamaindex.ai/) |

### 3.2 向量嵌入（Embedding）与重排（Rerank）

| 平台 | 免费额度 | 是否需绑卡 | 说明 |
|---|---|---|---|
| **[Voyage AI](https://www.voyageai.com/)** | 各系列模型提供大额一次性试用 Token | 否（试用阶段） | 检索榜单头部 Embedding / Rerank 模型；无月度永久免费层，用完转按量付费 |
| **[Google Gemini Embeddings](https://ai.google.dev/gemini-api/docs/pricing)** | 包含在 Google AI Studio 免费层内 | 否 | 多语言向量化，支持限速免费调用 |
| **[硅基流动（`BAAI/bge-m3`）](https://siliconflow.cn/pricing)** | 价格表标注免费的开源向量/重排模型 | 否 | 国内直连速度快，调用前核对实时免费列表 |
| **[Cohere Embed & Rerank](https://docs.cohere.com/v2/docs/rate-limits)** | Evaluation Key 共享每月 1,000 次调用 | 否 | 适合混合检索重排管道的效果验证 |
| **[Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/)** | 共享每日 10,000 Neurons | 否 | BGE 等向量模型 Neurons 消耗极低，适合边缘 RAG |

### 3.3 语音识别（STT）与语音合成（TTS）

| 平台 | 免费额度 | 是否需绑卡 | 说明 |
|---|---|---|---|
| **[Deepgram](https://deepgram.com/)** | **注册即送 $200 永不过期积分** | 否 | 支持 Nova 语音识别与 Aura 语音合成，可覆盖数万分钟音频（一次性赠金） |
| **[AssemblyAI](https://www.assemblyai.com/)** | **最高 $50 免费转写额度** | 否 | 高精度离线及实时流式语音转文字试用 |
| **[ElevenLabs](https://elevenlabs.io/)** | **每月 10,000 字符**（约 10 分钟音频） | 否 | 按月刷新；免费版仅限非商用评估且需署名 |
| **[Groq Whisper](https://console.groq.com/)** | Free Plan 限速调用 | 否 | 极速 Whisper large-v3 / turbo 语音转写，OpenAI 兼容音频端点 |

---

## 4. 免费 AI 视频、图像与音乐生成

> [!NOTE]
> 各平台的积分（Credits）并非统一计价单位，无法跨平台直接对比；实际消耗取决于模型、分辨率、时长和音频选项。商业使用前请确认水印与版权条款。

### 4.1 AI 视频生成（API 与网页端）

| 平台 | 形态 | 免费额度 | 关键限制与说明 | 官方来源 |
|---|---|---|---|---|
| **[智谱 CogVideoX-Flash](https://open.bigmodel.cn/)** | **API** | 官方永久免费视频模型（`cogvideox-flash`） | 支持文生视频、图生视频，国内直连；并发与速率以控制台为准 | [模型文档](https://docs.bigmodel.cn/cn/guide/models/free/cogvideox-flash) |
| **[阿里云百炼 HappyHorse 1.1](https://bailian.console.aliyun.com/)** | **API** | 文生/图生/参考生视频各 **10 秒免费**（`happyhorse-1.1-*`） | 仅限华北 2（北京）地域，90 天有效；失败任务不扣费 | [定价文档](https://help.aliyun.com/zh/model-studio/model-pricing) |
| **[Runware Startup Program](https://runware.ai/startup-program)** | **API** | 申请制，最高 **$1,000 永不过期 Credits** | 需真实 AI 产品/MVP、企业域名邮箱及人工审核，非注册即送 | [申请入口](https://runware.ai/startup-program) |
| **[Replicate Try for Free](https://replicate.com/collections/try-for-free)** | **API / 网页** | 指定视频模型限量免费试跑 | 含 `minimax/video-01`、`luma/reframe-video` 等；用完试跑次数需买 Credits | [专题合集](https://replicate.com/collections/try-for-free) |
| **[Google Flow](https://labs.google/fx/tools/flow)** | 网页 | **每天 50 Flow Credits**（免订阅） | 支持 Veo Lite / Omni Flash；每日不结转；有地区限制且高峰期可能暂停 | [帮助文档](https://support.google.com/flow/answer/16526234) |
| **[Google Vids](https://vids.google.com/)** | 网页 | 个人账号 **每月 60 秒 AI 视频** + 6 次 Avatar + 50 积分 | 仅限符合条件的个人 Google 账号与支持地区 | [帮助文档](https://support.google.com/docs/answer/15609411) |
| **[Dreamina](https://dreamina.capcut.com/ai-tool/home)** | 网页 | 每日免费积分（美国免费账号 **120/天**，各地区不同） | Seedance 系列模型；图片与视频共用每日积分 | [积分说明](https://dreamina.capcut.com/ai-image/dreamina-daily-credits-for-image-and-video) |
| **[PixVerse](https://app.pixverse.ai/)** | 网页 | 60 初始 + **每日 30–60 积分**（UTC 00:00 清零） | 最高 540p、带水印；单条消耗超 60 积分会跳过免费日积分 | [帮助中心](https://pixverse.ai/en/help-center/credits) |
| **[HeyGen](https://www.heygen.com/)** | 网页 | **每月最多 3 条数字人视频**（不同地区 1–3 条） | 单条最长 1 分钟、带水印；适合口播、讲解与多语言数字人 | [定价页](https://www.heygen.com/pricing) |
| **[Runway](https://runway.com/)** | 网页 | **一次性 125 Credits** + 5GB 素材空间 | 用完不刷新、带水印；适合一次性体验评估 | [免费计划](https://help.runwayml.com/hc/en-us/articles/50404627334547-Free-plan-details) |
| **[Adobe Firefly](https://firefly.adobe.com/)** | 网页 | 限量免费图片/视频/音频生成 | 官方未公布统一视频条数，以账号实时显示为准 | [计划说明](https://www.adobe.com/products/firefly/plans.html) |
| **[Pika](https://pika.art/)** | 网页 | 每月约 80 免费积分 | 导出带水印，适合短视频特效与动效测试 | [官网](https://pika.art/) |

### 4.2 AI 图像与音乐生成

| 平台 | 类型 | 免费额度 | 是否需注册 | 说明 |
|---|---|---|---|---|
| **[Pollinations.ai](https://pollinations.ai/)** | 图像（API / 网页） | Flux 模型不限量生图 | 否 | 免 Key URL/REST 调用，开箱即用 |
| **[Vheer](https://vheer.com/)** | 图像（网页） | 不限量、无水印 | 否 | 浏览器直接生成，适合快速出图 |
| **[Microsoft Designer（图像创建器）](https://designer.microsoft.com/image-creator)** | 图像（网页） | 免费生成（个人非商用） | 是 | 依托 OpenAI / 微软图像模型 |
| **[Ideogram](https://ideogram.ai/)** | 图像（网页） | 每周约 10 积分（约 40 张图） | 是 | 海报文字排版渲染能力极强 |
| **[Leonardo.ai](https://leonardo.ai/)** | 图像（网页） | 每日刷新免费 Token | 是 | 内置多款 Flux 及风格化微调模型 |
| **[Krea.ai](https://www.krea.ai/)** | 图像（网页） | 每日限量免费生成（带水印） | 是 | 实时画布与 Flux/SD 系列模型 |
| **[Suno](https://suno.com/)** | 音乐（网页） | **每天 50 积分**（约 10 首歌/天） | 是 | 免费版仅限非商业用途 |
| **[Udio](https://www.udio.com/)** | 音乐（网页） | **每天 10 积分** | 是 | 高音质 AI 音乐生成，免费版限非商用 |
| **[Stable Audio](https://www.stableaudio.com/)** | 音乐 / 音效（网页） | 每月限量短音频生成 | 是 | 适合音效素材与纯音乐配乐 |

---

## 5. 免费 AI 编程 Agent、IDE 与算力

### 5.1 AI 编程 IDE 与命令行 Agent

| 工具 | 形态 | 免费层核心权益 | 限制与说明 |
|---|---|---|---|
| **[OpenCode](https://opencode.ai/)** | 终端 Agent（MIT 开源） | 100% 开源；支持 75+ 模型商、BYOK、本地 Ollama，并内置 **OpenCode Console** 轮换免费模型 | 搭配免费 API 或本地模型实现零订阅编程的首选 CLI |
| **[Google Antigravity](https://antigravity.google.com/)** | Agentic IDE / CLI | **$0 个人免费版**：不限次 Tab 补全、不限次 Command、按周刷新的 Agent 模型额度 | 免费版为周刷新周期（订阅 Google AI Pro/Ultra 可获得更快刷新与 Remote Agents） |
| **[GitHub Copilot](https://github.com/features/copilot/plans)** | IDE 插件 / CLI | **Copilot Free**：每月 2,000 次代码补全 + 有限 AI Credits | 认证学生（[教育包](https://education.github.com/pack)）、教师及热门开源维护者可免费升级 Copilot Student / Pro |
| **[Kiro (AWS)](https://kiro.dev/)** | 规范驱动 AI IDE | **每月 50 免费积分**（永久免费档） | **Kiro Students**：合资格高校认证学生可享 1 年每月 1,000 积分 |
| **[Trae](https://www.trae.ai/)** | AI 原生 IDE | Free 档含有限月度 Auto 模式对话与约 5,000 次代码补全 | 标准队列速度，Free 档不支持手动切换模型 |
| **[Cursor](https://www.cursor.com/)** | AI 代码编辑器 | **Hobby（$0）**：有限月度 Tab 补全及慢速队列模型请求 | 偏向评估体验，高频开发会较快耗尽额度 |
| **[Devin Desktop（原 Windsurf）](https://cognition.ai/)** | AI IDE / Agent 工作台 | Free 档含不限次 Tab 补全与有限 Agent 额度 | Cognition 旗下品牌升级版本，基础补全体验良好 |
| **[Atlassian Rovo Dev](https://www.atlassian.com/software/rovo-dev)** | 研发 Agent | **每用户每月 350 积分**（站点级 Free 档） | 需搭配合资格的 Jira / Confluence 计划启用 |
| **[WorkBuddy](https://www.workbuddy.cn/)** | AI 编程与云工作台 | 国内版：每月 500 基础积分 + 5,000 次补全 + 5GB 资料库/应用托管；国际版（[workbuddy.ai](https://www.workbuddy.ai/)）活跃任务最高 1,000 积分/月 | 同账号与 CodeBuddy 共享积分 |
| **[Cline](https://github.com/cline/cline)** / **[Roo Code](https://github.com/RooCodeInc/Roo-Code)** / **[Aider](https://aider.chat/)** | 开源 BYOK 插件/CLI | 100% 免费开源客户端 | 可直接接入第 1、2 节任意 OpenAI 兼容免费 API 或本地 Ollama |

### 5.2 本地推理、免费 GPU 与云端开发沙盒

| 平台 | 免费资源 | 适用场景 |
|---|---|---|
| **[Ollama](https://ollama.com/)** | 本地运行 **100% 免费不限量**（`http://localhost:11434/v1`） | Apple Silicon / NVIDIA / AMD 显卡本地私有部署开源大模型（注：Ollama Cloud 远程 `:cloud` 模型为按量付费/有限入门额度） |
| **[Google Colab](https://colab.research.google.com/)** | 免费 GPU / TPU Notebook 运行时（动态时长限制） | 模型原型验证、轻量微调、开源项目运行 |
| **[Kaggle Notebooks](https://www.kaggle.com/code)** | 认证账号每周约 **30 小时免费 GPU**（T4/P100）+ TPU 配额 | 非常慷慨的每周算力池，适合训练、评测与推理实验 |
| **[GitHub Codespaces](https://github.com/codespaces)** | 个人免费档 **每月 120 核小时** + 15GB 存储（双核约 60 小时） | 云端开发环境（注意：非 GPU 算力，用完及时关停实例） |
| **[GitHub Actions](https://docs.github.com/en/billing/reference/product-usage-included)** | 私有仓库每月 **$12 计算额度** + 公开仓库免费标准运行器 | CI/CD、定时 AI 自动化工作流与评测流水线 |
| **[GitHub Student Developer Pack](https://education.github.com/pack)** | 认证学生专属合作福利包 | 覆盖 Copilot、云服务体验金与各类开发工具 |

---

## 6. 官方免费网页对话与研究工具

仅收录**官方正版**高可用平台，不收录第三方共享 Cookie 或逆向镜像站。

| 平台 | 是否需注册 | 免费亮点与限额 |
|---|---|---|
| **[LMArena (Chatbot Arena)](https://lmarena.ai/)** | 否 | 免费对比评测 40+ 款国内外旗舰及开源大模型 |
| **[Perplexity](https://www.perplexity.ai/)** | 可选 | 不限量基础 AI 搜索 + 每日限量 Pro 深度搜索 |
| **[ChatGPT](https://chatgpt.com/)** | 可选 | 官方免费对话层 + 最多 3 个活跃的 [定时任务（Tasks）](https://chatgpt.com/tasks) |
| **[Google Gemini](https://gemini.google.com/)** | 可选 | 官方多模态对话、Canvas 与限量 Deep Research |
| **[NotebookLM](https://notebooklm.google.com/)** | 是 | **免费 100 个笔记本**（每个 50 个来源），支持论文/PDF/视频生成摘要、播客音频与幻灯片 |
| **[Claude](https://claude.ai/)** | 是 | 官方免费额度，按系统负载动态提供 5 小时滚动刷新窗口 |
| **[DeepSeek](https://chat.deepseek.com/)** | 是 | 官方免费体验 DeepSeek 对话、深度思考与联网搜索 |
| **[Kimi](https://kimi.com/)** | 可选 | 官方长文档解析、联网搜索与推理对话 |
| **[Mistral Le Chat](https://chat.mistral.ai/)** | 可选 | 响应极快的欧洲旗舰对话助手；免注册可试用，登录额度更高 |
| **[Grok](https://grok.com/)** | 可选 | 官方免费额度，按 2 小时滑动窗口重置 |
| **[Microsoft Copilot](https://copilot.microsoft.com/)** | 可选 | 官方免费对话 + 每日限量生图 |
| **[Meta AI](https://www.meta.ai/)** | 是 | 官方 Llama 系列对话与生图（受地区限制） |
| **[Hugging Face Spaces](https://huggingface.co/spaces)** | 可选 | 数万个社区托管的免费 AI 演示应用（文本、图像、语音、视频） |
| **[Poe](https://poe.com/)** | 是 | 每日刷新免费积分，一站式体验多厂商模型 |
| **[Yupp](https://yupp.ai/)** | 是 | 通过对不同模型输出打分反馈赚取免费使用积分 |
| **[豆包（Doubao）](https://www.doubao.com/)** | 是 | 国内免费对话与办公助手；豆包工作端不定期提供签到与低倍率活动（以端内规则为准） |

---

## 7. 附：付费会员容易忽略的隐藏 API / 云赠金

以下权益**不属于 0 元免费层**，但如果你已订阅对应会员，千万别浪费附带的开发者额度：

| 订阅计划 | 附带开发者 / 云端权益 | 官方文档 |
|---|---|---|
| **ChatGPT Pro / Business** | 合资格 Pro（$100/$200/$500 档）每账单周期附赠等额 **OpenAI API Credits**（付费满 7 天在 Settings → Billing 绑定组织领取，周期末清零，不支持 Codex API Key）；Business 按席位池化月上限 $500。Plus/Pro 另含 **ChatGPT Sites** 应用托管（单站数据库最高 10GB）。 | [OpenAI 官方说明](https://help.openai.com/en/articles/20001626-api-credits-benefit-for-eligible-chatgpt-subscriptions) |
| **Google AI Pro / Ultra** | **Google AI Pro**：每月 $10 Google Cloud / GenAI 开发赠金、200 Colab CCU、每月 1,000 Flow 积分、NotebookLM Pro（500 笔记本）。**Ultra 5x / 20x**：每月 $40 / $100 开发赠金及更高 Antigravity 额度。 | [Google 开发者福利](https://developers.google.com/profile/help/benefits?hl=en) |

---

## 8. 大模型榜单与独立评测

结合独立榜单挑选最适合自己任务的免费模型：

| 榜单 | 评测维度 |
|---|---|
| **[LMArena Leaderboard](https://lmarena.ai/leaderboard)** | 全球众包盲测 Elo 排名（对话、编程、视觉、搜索） |
| **[Artificial Analysis](https://artificialanalysis.ai/)** | 独立综合智力、吞吐速度（tok/s）、首字延迟与性价比对比 |
| **[OpenRouter Rankings](https://openrouter.ai/rankings)** | 真实开发者调用量排行（按编程、写作等场景细分） |
| **[LiveBench](https://livebench.ai/)** | 按月更新的抗污染客观基准测试（推理、代码、数学、数据分析） |
| **[Open LLM Leaderboard](https://huggingface.co/spaces/HuggingFaceH4/open_llm_leaderboard)** | 数千款开源权重模型的跨领域综合评测 |
| **[MTEB Leaderboard](https://huggingface.co/spaces/mteb/leaderboard)** | 100+ 语言文本向量（Embedding）与检索能力权威榜单 |

---

## 9. 快速上手（OpenAI 兼容接口配置）

第 1、2 节绝大多数厂商都支持标准 OpenAI SDK，只需替换 `base_url`、`api_key` 和 `model` 即可无缝切换：

### cURL 示例（OpenRouter 免费模型）

```bash
export API_KEY="你的官方API密钥"
export BASE_URL="https://openrouter.ai/api/v1"
export MODEL_ID="替换为当前在线的:free模型ID" # 查看 https://openrouter.ai/models?max_price=0

curl "$BASE_URL/chat/completions" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d "{
    \"model\": \"$MODEL_ID\",
    \"messages\": [{\"role\": \"user\", \"content\": \"你好，请做个简短自我介绍\"}]
  }"
```

### Python 示例（通用 OpenAI SDK）

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["FREE_AI_API_KEY"],
    base_url=os.environ.get("FREE_AI_BASE_URL", "https://api.groq.com/openai/v1"),
)

resp = client.chat.completions.create(
    model=os.environ["FREE_AI_MODEL"],
    messages=[{"role": "user", "content": "用两句话解释什么是 REST API。"}],
)
print(resp.choices[0].message.content)
```

**常用 `BASE_URL` 速查：**
- **OpenRouter**：`https://openrouter.ai/api/v1`
- **GroqCloud**：`https://api.groq.com/openai/v1`
- **NVIDIA NIM**：`https://integrate.api.nvidia.com/v1`
- **SambaNova**：`https://api.sambanova.ai/v1`
- **Mistral**：`https://api.mistral.ai/v1`
- **魔搭 ModelScope**：`https://api-inference.modelscope.cn/v1/`
- **AMD Token Factory**：`https://developer.amd.com.cn/radeon/api/v1`
- **智谱 Z.ai**：`https://api.z.ai/api/paas/v4`
- **本地 Ollama**：`http://localhost:11434/v1`

---

## 10. 已失效政策、常见误区与安全清单

### 已停用或已变更的旧政策（谨防过时教程误导）

- **GitHub Models API（已于 2026-07-30 全面停用）**：官方已下线模型目录、免费推理接口、Playground 及 BYOK，请勿再按旧文章接入。
- **Hugging Face Inference Providers（Free 免费层）**：普通 Free 账号已无每月 $0.10 赠送积分（现为 $0；$2/月仅限付费 PRO 订阅）。
- **Chutes.ai**：已取消免费层，需最低充值解锁接口。
- **Gemini CLI / Qwen Code 个人免费 OAuth 通道**：无付费个人 OAuth 免费策略已收紧/退场，建议改用 Google Antigravity 免费档、自带免费 API Key 或本地 Ollama。
- **无普适注册赠金的厂商**：OpenAI API、Anthropic API、DeepSeek 官方 API、Moonshot/Kimi API、xAI Grok API 均**不保证**所有新账号必送免费体验金，一切以个人控制台账单页为准。
- **智谱 GLM-5.x Flash**：永久免费的官方 Flash 模型为 `glm-4.7-flash`、`glm-4.6v-flash` 等指定型号；新一代 GLM-5.x Flash 为低价付费模型。
- **Cloudflare Workers AI“每天 1 万次请求”**：属于误传，官方免费计量单位为 **10,000 Neurons/日**，实际可调用次数取决于模型大小和上下文长度。

### 安全与成本避坑清单

1. **严禁泄露密钥**：使用环境变量与 `.gitignore` 管理 Key，绝不在代码仓库、前端代码、Issue 或截图中明文粘贴 API Key。
2. **开启额度硬上限**：对阿里云百炼等带试用额度的云平台，务必勾选“免费额度用完即停”并设置消费预警，避免死循环产生意外账单。
3. **保护隐私数据**：未明确标注零数据留存（ZDR）的免费接口，一律假定输入可能被记录或用于训练，切勿发送商业机密、代码密钥和个人隐私。
4. **远离野鸡代理站**：不要向非官方逆向网站或陌生工具交出主账号 Cookie、长期 Refresh Token 或高权限 API Key。
5. **做好限流容错**：面对 `429 Too Many Requests` 使用指数退避重试与多厂商回退，切勿将免费层作为生产环境 SLA 依赖。

---

## 友情链接

- **[LINUX DO](https://linux.do/)** — 活跃的开发者与 AI 技术交流社区，聚焦开源工具、AI 资源与实用经验分享。

## 参与贡献

如果你发现了新的官方免费额度、政策调整或已失效条目，非常欢迎提交 Pull Request 或 Issue！提交前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 开源许可

本项目采用 [MIT License](LICENSE) 开源。本仓库仅作公开信息整理与导航，不托管、不销售、不分发任何 API Key。
