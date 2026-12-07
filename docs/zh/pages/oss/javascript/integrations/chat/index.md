<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Chat model integrations | https://docs.langchain.com/oss/javascript/integrations/chat/index -->

# 聊天模型集成

使用 LangChain JavaScript 与聊天模型集成。

[Chat models](/oss/javascript/langchain/models) 是使用 [messages](/oss/javascript/langchain/messages) 序列作为输入并返回消息作为输出（与纯文本相反）的语言模型（较旧的模型不遵循聊天模型接口，而是使用将字符串作为输入并返回字符串作为输出的接口。这些模型通常不包含前缀“Chat”在其名称中或包含“LLM”作为后缀。）。

## 安装和使用

> [!提示]
>
> 参见[this section for general instructions on installing LangChain packages](/oss/javascript/langchain/install)。

> [手风琴] OpenAI
>
> 安装：
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm install @langchain/openai @langchain/core
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/openai @langchain/core
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm add @langchain/openai @langchain/core
> ```
>
> 添加环境变量：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> OPENAI_API_KEY=your-api-key
> ```
>
> 实例化模型：
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { ChatOpenAI } from "@langchain/openai";
>
> const model = new ChatOpenAI({ model: "gpt-5.4-mini" });
> ```
>
> ```javascript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> await model.invoke("Hello, world!")
> ```

> [手风琴] Anthropic
>
> 安装：
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm i @langchain/anthropic @langchain/core
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/anthropic @langchain/core
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm add @langchain/anthropic @langchain/core
> ```
>
> 添加环境变量：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> ANTHROPIC_API_KEY=your-api-key
> ```
>
> 实例化模型：
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { ChatAnthropic } from "@langchain/anthropic";
>
> const model = new ChatAnthropic({
> model: "claude-sonnet-4-6",
> temperature: 0
> });
> ```
>
> ```javascript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> await model.invoke("Hello, world!")
> ```

> [手风琴] 谷歌双子座
>
> 安装：
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm install @langchain/google @langchain/core
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/google @langchain/core
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm add @langchain/google @langchain/core
> ```
>
> 添加环境变量：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> GOOGLE_API_KEY=your-api-key
> ```
>
> 实例化模型：
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { ChatGoogle } from "@langchain/google";
>
> const model = new ChatGoogle("gemini-4-hydrogen");
> ```
>
> ```javascript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> await model.invoke("Hello, world!")
> ```

> [手风琴] MistralAI
>
> 安装：
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm install @langchain/mistralai @langchain/core
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/mistralai @langchain/core
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm add @langchain/mistralai @langchain/core
> ```
>
> 添加环境变量：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> MISTRAL_API_KEY=your-api-key
> ```
>
> 实例化模型：
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { ChatMistralAI } from "@langchain/mistralai";
>
> const model = new ChatMistralAI({
> model: "mistral-large-latest",
> temperature: 0
> });
> ```
>
> ```javascript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> await model.invoke("Hello, world!")
> ```> [手风琴] Groq
>
> 安装：
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm install @langchain/groq @langchain/core
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/groq @langchain/core
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm add @langchain/groq @langchain/core
> ```
>
> 添加环境变量：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> GROQ_API_KEY=your-api-key
> ```
>
> 实例化模型：
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { ChatGroq } from "@langchain/groq";
>
> const model = new ChatGroq({
> model: "openai/gpt-oss-120b",
> temperature: 0
> });
> ```
>
> ```javascript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> await model.invoke("Hello, world!")
> ```

## 特色型号

> [!注意]
>
> **虽然这些 LangChain 类支持指定的高级功能**，但您可能需要参考特定于提供商的文档以了解哪些托管模型或后端支持该功能。

|型号|流 | [Tool Calling](/oss/javascript/langchain/tools/) | [⟦T30⟧](/oss/javascript/langchain/models#structured-output) | [⟦T31⟧](/oss/javascript/langchain/messages#multimodal) |下载 |
| :- | :- | :- | :- | :- | :- |
| [⟦T32⟧](/oss/javascript/integrations/chat/openai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T88⟧](https://www.npmjs.com/package/@langchain/openai) |
| [⟦T33⟧](/oss/javascript/integrations/chat/anthropic) | ✅ | ✅ | ✅ | ✅ | [  ⟦T89⟧](https://www.npmjs.com/package/@langchain/anthropic) |
| [⟦T34⟧](/oss/javascript/integrations/chat/bedrock_converse) | ✅ | ✅ | ✅ | ✅ | [  ⟦T90⟧](https://www.npmjs.com/package/@langchain/aws) |
| [⟦T35⟧](/oss/javascript/integrations/chat/google) | ✅ | ✅ | ✅ | ✅ | [  ⟦T91⟧](https://www.npmjs.com/package/@langchain/google) |
| [⟦T36⟧](/oss/javascript/integrations/chat/ollama) | ✅ | ✅ | ✅ | ✅ | [  ⟦T92⟧](https://www.npmjs.com/package/@langchain/ollama) |
| [⟦T37⟧](/oss/javascript/integrations/chat/groq) | ✅ | ✅ | ✅ | ❌ | [  ⟦T93⟧](https://www.npmjs.com/package/@langchain/groq) |
| [⟦T38⟧](/oss/javascript/integrations/chat/mistral) | ✅ | ✅ | ✅ | ✅ | [  ⟦T94⟧](https://www.npmjs.com/package/@langchain/mistralai) |
| [⟦T39⟧](/oss/javascript/integrations/chat/xai) | ✅ | ✅ | ✅ | ❌ | [  ⟦T95⟧](https://www.npmjs.com/package/@langchain/xai) |
| [⟦T40⟧](/oss/javascript/integrations/chat/cohere) | ✅ | ✅ | ✅ | ❌ | [  ⟦T96⟧](https://www.npmjs.com/package/@langchain/cohere) |
| [⟦T41⟧](/oss/javascript/integrations/chat/cloudflare_workersai) | ✅ | ❌ | ❌ | ✅ | [  ⟦T97⟧](https://www.npmjs.com/package/@langchain/cloudflare) |
| [⟦T42⟧](/oss/javascript/integrations/chat/fireworks) | ✅ | ✅ | ✅ | ❌ | [  ⟦T98⟧](https://www.npmjs.com/package/@langchain/fireworks) |
| [⟦T43⟧](/oss/javascript/integrations/chat/togetherai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T99⟧](https://www.npmjs.com/package/@langchain/together-ai) |
| [⟦T44⟧](/oss/javascript/integrations/chat/perplexity) | ✅ | ❌ | ✅ | ❌ | [  ⟦T100⟧](https://www.npmjs.com/package/@langchain/perplexity) |

有关更多选项，请参阅下面的[full list of chat model integrations](#all-chat-models)。

## 路由器和代理路由器和代理使您可以通过单个 API 和凭证访问来自多个提供商的模型。它们可以简化计费，让您在不改变集成的情况下在模型之间切换，并提供自动回退等功能。

|供应商|整合 |描述 |
| - | - | - |
| [OpenRouter](https://openrouter.ai/) | [⟦T45⟧](/oss/javascript/integrations/chat/openrouter) |统一访问来自OpenAI、Anthropic、Google、Meta 等的模型 |

## 聊天完成 API

某些模型提供商提供与 OpenAI（旧版）[Chat Completions API](https://platform.openai.com/docs/guides/completions) 兼容的端点。在这种情况下，您可以使用 [⟦T46⟧](/oss/javascript/integrations/chat/openai) 和自定义 `base_url` 连接到这些端点。请注意，`ChatOpenAI` 可能不完全支持基于聊天完成 API 构建的功能；在这种情况下，请考虑使用特定于提供者的类（如果可用）。

## 所有聊天模型|型号|流 | [Tool Calling](/oss/javascript/langchain/tools/) | [⟦T49⟧](/oss/javascript/langchain/models#structured-output) | [⟦T50⟧](/oss/javascript/langchain/messages#multimodal) |下载 |
| :- | :- | :- | :- | :- | :- |
| [⟦T51⟧](/oss/javascript/integrations/chat/azure) | ✅ | ✅ | ✅ | ✅ | [  ⟦T101⟧](https://www.npmjs.com/package/@langchain/openai) |
| [⟦T52⟧](/oss/javascript/integrations/chat/openai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T102⟧](https://www.npmjs.com/package/@langchain/openai) |
| [⟦T53⟧](/oss/javascript/integrations/chat/anthropic) | ✅ | ✅ | ✅ | ✅ | [  ⟦T103⟧](https://www.npmjs.com/package/@langchain/anthropic) |
| [⟦T54⟧](/oss/javascript/integrations/chat/bedrock_converse) | ✅ | ✅ | ✅ | ✅ | [  ⟦T104⟧](https://www.npmjs.com/package/@langchain/aws) |
| [⟦T55⟧](/oss/javascript/integrations/chat/google_generative_ai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T105⟧](https://www.npmjs.com/package/@langchain/google-genai) |
| [⟦T56⟧](/oss/javascript/integrations/chat/google_vertex_ai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T106⟧](https://www.npmjs.com/package/@langchain/google-vertexai) |
| [⟦T57⟧](/oss/javascript/integrations/chat/google) | ✅ | ✅ | ✅ | ✅ | [  ⟦T107⟧](https://www.npmjs.com/package/@langchain/google) |
| [⟦T58⟧](/oss/javascript/integrations/chat/ollama) | ✅ | ✅ | ✅ | ✅ | [  ⟦T108⟧](https://www.npmjs.com/package/@langchain/ollama) |
| [⟦T59⟧](/oss/javascript/integrations/chat/groq) | ✅ | ✅ | ✅ | ❌ | [  ⟦T109⟧](https://www.npmjs.com/package/@langchain/groq) |
| [⟦T60⟧](/oss/javascript/integrations/chat/mistral) | ✅ | ✅ | ✅ | ✅ | [  ⟦T110⟧](https://www.npmjs.com/package/@langchain/mistralai) |
| [⟦T61⟧](/oss/javascript/integrations/chat/xai) | ✅ | ✅ | ✅ | ❌ | [  ⟦T111⟧](https://www.npmjs.com/package/@langchain/xai) |
| [⟦T62⟧](/oss/javascript/integrations/chat/cohere) | ✅ | ✅ | ✅ | ❌ | [  ⟦T112⟧](https://www.npmjs.com/package/@langchain/cohere) |
| [⟦T63⟧](/oss/javascript/integrations/chat/openrouter) | ✅ | ✅ | ✅ | ✅ | [  ⟦T113⟧](https://www.npmjs.com/package/@langchain/openrouter) |
| [⟦T64⟧](/oss/javascript/integrations/chat/deepseek) | ✅ | ✅ | ✅ | ❌ | [  ⟦T114⟧](https://www.npmjs.com/package/@langchain/deepseek) |
| [⟦T65⟧](/oss/javascript/integrations/chat/cerebras) | ✅ | ✅ | ✅ | ❌ | [  ⟦T115⟧](https://www.npmjs.com/package/@langchain/cerebras) |
| [⟦T66⟧](/oss/javascript/integrations/chat/cloudflare_workersai) | ✅ | ❌ | ❌ | ✅ | [  ⟦T116⟧](https://www.npmjs.com/package/@langchain/cloudflare) |
| [⟦T67⟧](/oss/javascript/integrations/chat/baidu_qianfan) | | | | | [  ⟦T117⟧](https://www.npmjs.com/package/@langchain/baidu-qianfan) |
| [⟦T68⟧](/oss/javascript/integrations/chat/fireworks) | ✅ | ✅ | ✅ | ❌ | [  ⟦T118⟧](https://www.npmjs.com/package/@langchain/fireworks) |
| [⟦T69⟧](/oss/javascript/integrations/chat/togetherai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T119⟧](https://www.npmjs.com/package/@langchain/together-ai) |
| [⟦T70⟧](/oss/javascript/integrations/chat/ibm) | ✅ | ✅ | ✅ | ✅ | [  ⟦T120⟧](https://www.npmjs.com/package/@langchain/ibm) |
| [⟦T71⟧](/oss/javascript/integrations/chat/perplexity) | ✅ | ❌ | ✅ | ❌ | [  ⟦T121⟧](https://www.npmjs.com/package/@langchain/perplexity) |
| [⟦T72⟧](https://github.com/ykoh42/exaone-integrations/tree/main/packages/langchain-exaone-ts) | ✅ | ✅ | ✅ | ❌ | [  ⟦T122⟧](https://www.npmjs.com/package/langchain-exaone) |
| [⟦T73⟧](https://github.com/ykoh42/web-llm-adapters/blob/main/packages/langchain-web-llm/README.md) | ✅ | ✅ | ✅ | | [  ⟦T123⟧](https://www.npmjs.com/package/langchain-web-llm) |
| [⟦T74⟧](/oss/javascript/integrations/chat/yandex) | | | | | [  ⟦T124⟧](https://www.npmjs.com/package/@langchain/yandex) |
| [⟦T75⟧](https://github.com/profullstack/langchain-c0mpute#readme) | ✅ | ✅ | ❌ | ❌ | [  ⟦T125⟧](https://www.npmjs.com/package/@profullstack/langchain-c0mpute) |
| [⟦T76⟧](https://github.com/terracore-kr/belcore-integrations#langchainjs) | | ❌ | ❌ | | [  ⟦T126⟧](https://www.npmjs.com/package/@belcore/langchain) |
| [⟦T77⟧](https://interfaze.ai/docs) | ✅ | ✅ | ✅ | ✅ | [  ⟦T127⟧](https://www.npmjs.com/package/@interfaze-ai/langchain) |
| [⟦T78⟧](https://github.com/diffbot/langchain-diffbot-typescript) | ✅ | ❌ | | | [  ⟦T128⟧](https://www.npmjs.com/package/@diffbot/langchain) |
| [⟦T79⟧](https://leanroute.dev/docs/integrations/langchain) | ✅ | ✅ | ✅ | | [  ⟦T129⟧](https://www.npmjs.com/package/@leanroute/langchain) |
| [⟦T80⟧](https://github.com/Obscurify-ai/langchain-obscurify) | ✅ | ✅ | ✅ | | [  ⟦T130⟧](https://www.npmjs.com/package/@obscurify/langchain) |
| [⟦T81⟧](https://docs.empiriolabs.ai/integrations#langchain) | ✅ | ✅ | ✅ | ✅ | [  ⟦T131⟧](https://www.npmjs.com/package/@empiriolabs/langchain) || [⟦T82⟧](https://gitlab.com/bitkaio/langchain/kserve-provider) | ✅ | ✅ | ✅ | ✅ | [  ⟦T132⟧](https://www.npmjs.com/package/@bitkaio/langchain-kserve) |
| [⟦T83⟧](https://scx.ai/) | ✅ | ✅ | ✅ | ✅ | [  ⟦T133⟧](https://www.npmjs.com/package/@scx-ai/langchain) |
| [⟦T84⟧](https://recallmem.dev/guides/langchain) | | | | | [  ⟦T134⟧](https://www.npmjs.com/package/@recall-memory/langchain) |
| [⟦T85⟧](https://auxen.ai) | ✅ | ✅ | ✅ | ❌ |不适用 |
| [⟦T86⟧](/oss/javascript/integrations/chat/fake) | | | | |不适用 |
| [⟦T87⟧](https://www.tuningengines.com/) | ✅ | ✅ | ✅ | ❌ |不适用 |

> [!注意]
>
> 如果您想贡献集成，请参阅[Contributing integrations](/oss/javascript/contributing#add-a-new-integration)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/chat/index.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。