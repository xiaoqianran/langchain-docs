<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Chat model integrations | https://docs.langchain.com/oss/python/integrations/chat/index -->

# 聊天模型集成

使用 LangChain Python 与聊天模型集成。

[Chat models](/oss/python/langchain/models) 是使用 [messages](/oss/python/langchain/messages) 序列作为输入并返回消息作为输出的语言模型（与传统的明文 LLM 不同）（较旧的模型不遵循聊天模型接口，而是使用将字符串作为输入并返回字符串作为输出的接口。这些模型通常不包含前缀“Chat”在其名称中或包含“LLM”作为后缀。）。

集成组件
箭头显示了典型的检索流程。突出显示的组件是本页所涵盖的组件。

### 典型检索流程

### 代理能力

### 执行和状态

## 特色型号

> [!注意]
>
> **虽然这些 LangChain 类支持指定的高级功能**，但您可能需要参考特定于提供商的文档以了解哪些托管模型或后端支持该功能。|型号|流 | [Tool calling](/oss/python/langchain/tools) | [Structured output](/oss/python/langchain/structured-output/) | [Multimodal](/oss/python/langchain/messages#multimodal) |下载 |
| :- | :- | :- | :- | :- | :- |
| [⟦T0⟧](/oss/python/integrations/chat/azure_chat_openai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T141⟧](https://pypi.org/project/langchain-openai/) |
| [⟦T1⟧](/oss/python/integrations/chat/openai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T142⟧](https://pypi.org/project/langchain-openai/) |
| [⟦T2⟧](/oss/python/integrations/chat/google_vertex_ai)（已弃用）| ✅ | ✅ | ✅ | ✅ | [  ⟦T143⟧](https://pypi.org/project/langchain-google-vertexai/) |
| [⟦T3⟧](/oss/python/integrations/chat/anthropic) | ✅ | ✅ | ✅ | ✅ | [  ⟦T144⟧](https://pypi.org/project/langchain-anthropic/) |
| [⟦T4⟧](/oss/python/integrations/chat/google_generative_ai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T145⟧](https://pypi.org/project/langchain-google-genai/) |
| [⟦T5⟧](/oss/python/integrations/chat/ollama) | ✅ | ✅ | ✅ | ✅ | [  ⟦T146⟧](https://pypi.org/project/langchain-ollama/) |
| [⟦T6⟧](/oss/python/integrations/chat/groq) | ✅ | ✅ | ✅ | ✅ | [  ⟦T147⟧](https://pypi.org/project/langchain-groq/) |
| [⟦T7⟧](/oss/python/integrations/chat/litellm) | ✅ | ✅ | ✅ | ✅ | [  ⟦T148⟧](https://pypi.org/project/langchain-litellm/) |
| [⟦T8⟧](/oss/python/integrations/chat/mistralai) | ✅ | ✅ | ✅ | ❌ | [  ⟦T149⟧](https://pypi.org/project/langchain-mistralai/) |
| [⟦T9⟧](/oss/python/integrations/chat/xai) | ✅ | ✅ | ✅ | ❌ | [  ⟦T150⟧](https://pypi.org/project/langchain-xai/) |
| [⟦T10⟧](/oss/python/integrations/chat/cohere) | | | | | [  ⟦T151⟧](https://pypi.org/project/langchain-cohere/) |
| [⟦T11⟧](/oss/python/integrations/chat/huggingface) | ❌ | ✅ | ✅ | ✅ | [  ⟦T152⟧](https://pypi.org/project/langchain-huggingface/) |
| [⟦T12⟧](/oss/python/integrations/chat/openrouter) | ✅ | ✅ | ✅ | ✅ | [  ⟦T153⟧](https://pypi.org/project/langchain-openrouter/) |
| [⟦T13⟧](/oss/python/integrations/chat/deepseek) | ✅ | ✅ | ✅ | ❌ | [  ⟦T154⟧](https://pypi.org/project/langchain-deepseek/) |
| [⟦T14⟧](/oss/python/integrations/chat/nvidia_ai_endpoints) | ✅ | ✅ | ✅ | ✅ | [  ⟦T155⟧](https://pypi.org/project/langchain-nvidia-ai-endpoints/) |
| [⟦T15⟧](/oss/python/integrations/chat/databricks) | ✅ | ✅ | ✅ | ❌ | [  ⟦T156⟧](https://pypi.org/project/databricks-langchain/) |
| [⟦T16⟧](/oss/python/integrations/chat/together) | ✅ | ✅ | ✅ | ✅ | [  ⟦T157⟧](https://pypi.org/project/langchain-together/) |
| [⟦T17⟧](/oss/python/integrations/chat/amazon_nova) | ✅ | ✅ | ✅ | | [  ⟦T158⟧](https://pypi.org/project/langchain-amazon-nova/) |

有关更多选项，请参阅下面的[full list of chat model integrations](#all-chat-models)。

## 路由器和代理

路由器和代理使您可以通过单个 API 和凭证访问多个提供商的模型。它们可以简化计费，让您在不改变集成的情况下在模型之间切换，并提供自动回退等功能。|供应商|整合|描述 |
| - | - | - |
| [OpenRouter](https://openrouter.ai/) | [⟦T18⟧](/oss/python/integrations/chat/openrouter) |统一访问来自OpenAI、Anthropic、Google、Meta 等的模型 |
| [LiteLLM](https://www.litellm.ai/) | [⟦T19⟧](/oss/python/integrations/chat/litellm) | OpenAI、Anthropic、Azure、Hugging Face 等的统一接口，具有路由和回退功能 |
| [Vercel AI Gateway](https://vercel.com/docs/ai-gateway) | [⟦T20⟧](/oss/python/integrations/chat/vercel-ai-gateway) |统一访问来自OpenAI、Anthropic、Google 等的模型，并提供提供商回退和支出跟踪 |

## 聊天完成 API

某些模型提供商提供与 OpenAI 的 [Chat Completions API](https://platform.openai.com/docs/api-reference/chat) 兼容的端点。在这种情况下，您可以将 [⟦T21⟧](/oss/python/integrations/chat/openai) 与自定义 `base_url` 结合使用来连接到这些端点以实现基本聊天功能。

> [!警告]
>
> `ChatOpenAI` 仅针对 [official OpenAI API specifications](https://github.com/openai/openai-openapi)。来自第三方提供商的非标准响应字段（例如，`reasoning_content`、`reasoning`、`reasoning_details`）**不会提取或保留**。当您需要访问非标准功能时，请使用特定于提供商的包。
>
> 例如，OpenRouter 有专用的 LangChain 集成。设置和使用请参阅[⟦T27⟧ guide](/oss/python/integrations/chat/openrouter)。

## 所有聊天模型|型号|流 | [Tool calling](/oss/python/langchain/tools) | [Structured output](/oss/python/langchain/structured-output/) | [Multimodal](/oss/python/langchain/messages#multimodal) |下载 |
| :- | :- | :- | :- | :- | :- |
| [⟦T28⟧](/oss/python/integrations/chat/azure_chat_openai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T159⟧](https://pypi.org/project/langchain-openai/) |
| [⟦T29⟧](/oss/python/integrations/chat/openai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T160⟧](https://pypi.org/project/langchain-openai/) |
| [⟦T30⟧](/oss/python/integrations/chat/vllm) | | | | | [  ⟦T161⟧](https://pypi.org/project/langchain-openai/) |
| [⟦T31⟧](/oss/python/integrations/chat/google_anthropic_vertex) | | | | | [  ⟦T162⟧](https://pypi.org/project/langchain-google-vertexai/) |
| [⟦T32⟧](/oss/python/integrations/chat/google_vertex_ai)（已弃用）| ✅ | ✅ | ✅ | ✅ | [  ⟦T163⟧](https://pypi.org/project/langchain-google-vertexai/) |
| [⟦T33⟧](/oss/python/integrations/chat/anthropic) | ✅ | ✅ | ✅ | ✅ | [  ⟦T164⟧](https://pypi.org/project/langchain-anthropic/) |
| [⟦T34⟧](/oss/python/integrations/chat/anthropic_functions) | | | | | [  ⟦T165⟧](https://pypi.org/project/langchain-anthropic/) |
| [⟦T35⟧](/oss/python/integrations/chat/google_generative_ai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T166⟧](https://pypi.org/project/langchain-google-genai/) |
| [⟦T36⟧](/oss/python/integrations/chat/bedrock) | ✅ | ✅ | ✅ | ✅ | [  ⟦T167⟧](https://pypi.org/project/langchain-aws/) |
| [⟦T37⟧](/oss/python/integrations/chat/ollama) | ✅ | ✅ | ✅ | ✅ | [  ⟦T168⟧](https://pypi.org/project/langchain-ollama/) |
| [⟦T38⟧](/oss/python/integrations/chat/groq) | ✅ | ✅ | ✅ | ✅ | [  ⟦T169⟧](https://pypi.org/project/langchain-groq/) |
| [⟦T39⟧](/oss/python/integrations/chat/litellm) | ✅ | ✅ | ✅ | ✅ | [  ⟦T170⟧](https://pypi.org/project/langchain-litellm/) |
| [⟦T40⟧](/oss/python/integrations/chat/mistralai) | ✅ | ✅ | ✅ | ❌ | [  ⟦T171⟧](https://pypi.org/project/langchain-mistralai/) |
| [⟦T41⟧](/oss/python/integrations/chat/xai) | ✅ | ✅ | ✅ | ❌ | [  ⟦T172⟧](https://pypi.org/project/langchain-xai/) |
| [⟦T42⟧](/oss/python/integrations/chat/fireworks) | ✅ | ✅ | ✅ | ✅ | [  ⟦T173⟧](https://pypi.org/project/langchain-fireworks/) |
| [⟦T43⟧](/oss/python/integrations/chat/cohere) | | | | | [  ⟦T174⟧](https://pypi.org/project/langchain-cohere/) |
| [⟦T44⟧](/oss/python/integrations/chat/huggingface) | ❌ | ✅ | ✅ | ✅ | [  ⟦T175⟧](https://pypi.org/project/langchain-huggingface/) |
| [⟦T45⟧](/oss/python/integrations/chat/openrouter) | ✅ | ✅ | ✅ | ✅ | [  ⟦T176⟧](https://pypi.org/project/langchain-openrouter/) |
| [⟦T46⟧](/oss/python/integrations/chat/deepseek) | ✅ | ✅ | ✅ | ❌ | [  ⟦T177⟧](https://pypi.org/project/langchain-deepseek/) |
| [⟦T47⟧](/oss/python/integrations/chat/azure_ai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T178⟧](https://pypi.org/project/langchain-azure-ai/) |
| [⟦T48⟧](/oss/python/integrations/chat/nvidia_ai_endpoints) | ✅ | ✅ | ✅ | ✅ | [  ⟦T179⟧](https://pypi.org/project/langchain-nvidia-ai-endpoints/) |
| [⟦T49⟧](/oss/python/integrations/chat/databricks) | ✅ | ✅ | ✅ | ❌ | [  ⟦T180⟧](https://pypi.org/project/databricks-langchain/) |
| [⟦T50⟧](/oss/python/integrations/chat/perplexity) | ✅ | ❌ | ✅ | ❌ | [  ⟦T181⟧](https://pypi.org/project/langchain-perplexity/) |
| [⟦T51⟧](/oss/python/integrations/chat/ibm_watsonx) | ✅ | ✅ | ✅ | ✅ | [  ⟦T182⟧](https://pypi.org/project/langchain-ibm/) |
| [⟦T52⟧](/oss/python/integrations/chat/cerebras) | ✅ | ✅ | ✅ | ❌ | [  ⟦T183⟧](https://pypi.org/project/langchain-cerebras/) |
| [⟦T53⟧](/oss/python/integrations/chat/baseten) | | | | | [  ⟦T184⟧](https://pypi.org/project/langchain-baseten/) |
| [⟦T54⟧](/oss/python/integrations/chat/together) | ✅ | ✅ | ✅ | ✅ | [  ⟦T185⟧](https://pypi.org/project/langchain-together/) |
| [⟦T55⟧](/oss/python/integrations/chat/upstage) | | | | | [  ⟦T186⟧](https://pypi.org/project/langchain-upstage/) |
| [⟦T56⟧](/oss/python/integrations/chat/qwen) | ✅ | ✅ | ✅ | ✅ | [  ⟦T187⟧](https://pypi.org/project/langchain-qwq/) |
| [⟦T57⟧](/oss/python/integrations/chat/qwq) | ✅ | ✅ | ✅ | ✅ | [  ⟦T188⟧](https://pypi.org/project/langchain-qwq/) |
| [⟦T58⟧](/oss/python/integrations/chat/oci_generative_ai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T189⟧](https://pypi.org/project/langchain-oci/) || [⟦T59⟧](/oss/python/integrations/chat/oci_data_science) | ✅ | | | | [  ⟦T190⟧](https://pypi.org/project/langchain-oci/) |
| [⟦T60⟧](/oss/python/integrations/chat/sambanova) | ✅ | ✅ | ✅ | ✅ | [  ⟦T191⟧](https://pypi.org/project/langchain-sambanova/) |
| [⟦T61⟧](https://github.com/cloudflare/langchain-cloudflare) | ❌ | ✅ | ✅ | ❌ | [  ⟦T192⟧](https://pypi.org/project/langchain-cloudflare/) |
| [⟦T62⟧](https://guide.ncloud-docs.com/docs/clovastudio-dev-langchain) | ✅ | ✅ | ✅ | ✅ | [  ⟦T193⟧](https://pypi.org/project/langchain-naver/) |
| [⟦T63⟧](https://github.com/nebius/langchain-nebius) | ✅ | ✅ | ✅ | ✅ | [  ⟦T194⟧](https://pypi.org/project/langchain-nebius/) |
| [⟦T64⟧](https://docs.donkey-kit.dev/frameworks/langgraph) | ✅ | ✅ | | | [  ⟦T195⟧](https://pypi.org/project/donkey-kit/) |
| [⟦T65⟧](https://github.com/ArcadiaLin/langchain-moonshot) | ✅ | ✅ | ✅ | ✅ | [  ⟦T196⟧](https://pypi.org/project/langchain-moonshot/) |
| [⟦T66⟧](https://github.com/ykoh42/exaone-integrations/tree/main/packages/langchain-exaone-py) | ✅ | ✅ | ✅ | ❌ | [  ⟦T197⟧](https://pypi.org/project/langchain-exaone/) |
| [⟦T67⟧](https://dev.writer.com/home/introduction) | ✅ | ✅ | ✅ | ❌ | [  ⟦T198⟧](https://pypi.org/project/langchain-writer/) |
| [⟦T68⟧](https://github.com/AceDataCloud/LangChain) | ✅ | ✅ | | | [  ⟦T199⟧](https://pypi.org/project/langchain-acedatacloud/) |
| [⟦T69⟧](https://docs.ai21.com/home) | ✅ | ✅ | ✅ | ❌ | [  ⟦T200⟧](https://pypi.org/project/langchain-ai21/)​​ |
| [⟦T70⟧](https://docs.digitalocean.com/products/ai-platform/) | | | | | [  ⟦T201⟧](https://pypi.org/project/langchain-gradient/) |
| [⟦T71⟧](https://github.com/Straitly-ai/langchain-straitly#readme) | ✅ | ✅ | ✅ | | [  ⟦T202⟧](https://pypi.org/project/langchain-straitly/) |
| [⟦T72⟧](https://github.com/domondi1/inferrail/blob/main/docs/recipes/agent-run-budget.md?ref=langchain-docs#langchain) | ✅ | ✅ | ✅ | ❌ | [  ⟦T203⟧](https://pypi.org/project/inferrail/) |
| [⟦T73⟧](/oss/python/integrations/chat/amazon_nova) | ✅ | ✅ | ✅ | | [  ⟦T204⟧](https://pypi.org/project/langchain-amazon-nova/) |
| [⟦T74⟧](https://github.com/diffbot/langchain-diffbot#chatdiffbot) | ✅ | ❌ | ❌ | ❌ | [  ⟦T205⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T75⟧](https://sovereigneg.com/docs/langchain) | ✅ | ✅ | ✅ | | [  ⟦T206⟧](https://pypi.org/project/langchain-sovereigneg/) |
| [⟦T76⟧](https://haryai.com/en/docs/api) | ✅ | ✅ | ✅ | | [  ⟦T207⟧](https://pypi.org/project/langchain-haryai/) |
| [⟦T77⟧](https://hubris.pro/docs/integrations/langchain) | ✅ | ✅ | ✅ | ✅ | [  ⟦T208⟧](https://pypi.org/project/langchain-hubris/) |
| [⟦T78⟧](https://interfaze.ai/docs) | ✅ | ✅ | ✅ | ✅ | [  ⟦T209⟧](https://pypi.org/project/interfaze-langchain/) |
| [⟦T79⟧](/oss/python/integrations/chat/crusoe) | ✅ | ✅ | ✅ | ❌ | [  ⟦T210⟧](https://pypi.org/project/langchain-crusoe/) |
| [⟦T80⟧](https://docs.empiriolabs.ai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T211⟧](https://pypi.org/project/langchain-empiriolabs/) |
| [⟦T81⟧](https://docs.contextual.ai/) | ❌ | ❌ | ❌ | ❌ | [  ⟦T212⟧](https://pypi.org/project/langchain-contextual/) |
| [⟦T82⟧](https://api.topxai.xyz/docs/use-topxai-with-langchain) | ✅ | ✅ | ✅ | ✅ | [  ⟦T213⟧](https://pypi.org/project/langchain-topxai/) |
| [⟦T83⟧](https://github.com/Obscurify-ai/langchain-obscurify) | ✅ | ✅ | ✅ | | [  ⟦T214⟧](https://pypi.org/project/langchain-obscurify/) |
| [⟦T84⟧](https://github.com/Sandeep85Das/langchain-meragpt) | ✅ | ❌ | ❌ | ❌ | [  ⟦T215⟧](https://pypi.org/project/langchain-meragpt/) |
| [⟦T85⟧](https://docs.doubleword.ai/inference-api/intro-to-doubleword-inference) | ✅ | ✅ | ✅ | ❌ | [  ⟦T216⟧](https://pypi.org/project/langchain-doubleword/) |
| [⟦T86⟧](https://github.com/predictionguard/langchain-predictionguard) | | | | | [  ⟦T217⟧](https://pypi.org/project/langchain-predictionguard/) |
| [⟦T87⟧](https://github.com/trymorse/langchain-morse#readme) | ✅ | ✅ | ✅ | ✅ | [  ⟦T218⟧](https://pypi.org/project/langchain-morse/) |
| [⟦T88⟧](https://docs.aimlapi.com/) | ✅ | ✅ | ✅ | ✅ | [  ⟦T219⟧](https://pypi.org/project/langchain-aimlapi/) |
| [⟦T89⟧](https://docs.apimart.ai/en/integrations/dev-tool/langchain) | ✅ | ✅ | ✅ | | [  ⟦T220⟧](https://pypi.org/project/langchain-apimart/) |
| [⟦T90⟧](https://github.com/YunSongMax/langchain-quickrouter#readme) | ✅ | ✅ | ✅ | | [  ⟦T221⟧](https://pypi.org/project/langchain-quickrouter/) |
| [⟦T91⟧](https://gitlab.com/bitkaio/langchain/kserve-provider) | ✅ | ✅ | ✅ | ✅ | [  ⟦T222⟧](https://pypi.org/project/langchain-kserve/) |
| [⟦T92⟧](https://github.com/Chang-Hai/lowrefusal-integrations/tree/main/langchain) | ✅ | ✅ | ✅ | | [  ⟦T223⟧](https://pypi.org/project/langchain-lowrefusal/) || [⟦T93⟧](https://github.com/featherless-ai-integrations/langchain-featherless-ai) | ✅ | ❌ | ❌ | ❌ | [  ⟦T224⟧](https://pypi.org/project/langchain-featherless-ai/) |
| [⟦T94⟧](https://github.com/kineticadb/langchain-kinetica) | | | | | [  ⟦T225⟧](https://pypi.org/project/langchain-kinetica/) |
| [⟦T95⟧](https://github.com/OutrunAIAPI/langchain-outrun#readme) | ✅ | ✅ | ✅ | | [  ⟦T226⟧](https://pypi.org/project/langchain-outrun/) |
| [⟦T96⟧](https://www.runcrate.ai/docs/sdks/langchain?utm_source=langchain\&utm_medium=directory\&utm_campaign=integrations) | ✅ | ✅ | ✅ | | [  ⟦T227⟧](https://pypi.org/project/langchain-runcrate/) |
| [⟦T97⟧](https://docs.sarvam.ai/api/integration/langchain) | ✅ | ✅ | ✅ | ❌ | [  ⟦T228⟧](https://pypi.org/project/langchain-sarvamcloud/) |
| [⟦T98⟧](https://app.brainiall.com/docs) | | | | | [  ⟦T229⟧](https://pypi.org/project/langchain-brainiall/) |
| [⟦T99⟧](https://github.com/dhruvil-codes/langchain-gmi#readme) | ✅ | ✅ | ✅ | | [  ⟦T230⟧](https://pypi.org/project/langchain-gmi/) |
| [⟦T100⟧](https://yutori.com) | | | | | [  ⟦T231⟧](https://pypi.org/project/langchain-yutori/) |
| [⟦T101⟧](https://github.com/rajanshxrma/langchain-apple-foundation-models) | ✅ | ✅ | ✅ | ❌ | [  ⟦T232⟧](https://pypi.org/project/langchain-apple-foundation-models/) |
| [⟦T102⟧](https://github.com/lunary-ai/langchain-abso) | | | | | [  ⟦T233⟧](https://pypi.org/project/langchain-abso/) |
| [⟦T103⟧](https://github.com/atmorouterdev/langchain-atmorouter) | ✅ | ✅ | ✅ | | [  ⟦T234⟧](https://pypi.org/project/langchain-atmorouter/) |
| [⟦T104⟧](https://recallmem.dev/guides/langchain) | | | | | [  ⟦T235⟧](https://pypi.org/project/langchain-recall/) |
| [⟦T105⟧](https://github.com/TheSongg/langchain-xinference) | ✅ | ✅ | ✅ | ❌ | [  ⟦T236⟧](https://pypi.org/project/langchain-xinference/) |
| [⟦T106⟧](https://docs.runpod.io/overview) | | | | | [  ⟦T237⟧](https://pypi.org/project/langchain-runpod/) |
| [⟦T107⟧](https://github.com/weare-linkrra/linkrra-synap/tree/main/langchain-linkrra#readme) | ✅ | ✅ | ✅ | | [  ⟦T238⟧](https://pypi.org/project/langchain-linkrra/) |
| [⟦T108⟧](https://github.com/kris-holy/langchain-keln#readme) | ✅ | ✅ | ✅ | | [  ⟦T239⟧](https://pypi.org/project/langchain-keln/) |
| [⟦T109⟧](https://github.com/modelscope/langchain-modelscope) | | | | | [  ⟦T240⟧](https://pypi.org/project/langchain-modelscope-integration/) |
| [⟦T110⟧](https://docs.flex.ai/inference-api/agents/langchain) | ✅ | ✅ | ✅ | ✅ | [  ⟦T241⟧](https://pypi.org/project/langchain-flexai/) |
| [⟦T111⟧](https://heabsy.com/integrations/langchain) | ✅ | ✅ | ✅ | ✅ | [  ⟦T242⟧](https://pypi.org/project/langchain-heabsy/) |
| [⟦T112⟧](https://leanroute.dev/docs/integrations/langchain) | ✅ | ✅ | ✅ | | [  ⟦T243⟧](https://pypi.org/project/langchain-leanroute/) |
| [⟦T113⟧](https://github.com/danielpolok/langchain-model-router) | ✅ | ✅ | ✅ | | [  ⟦T244⟧](https://pypi.org/project/langchain-model-router/) |
| [⟦T114⟧](https://docs.apertis.ai/api/sdks/langchain/) | ✅ | ✅ | ✅ | ✅ | [  ⟦T245⟧](https://pypi.org/project/langchain-apertis/) |
| [⟦T115⟧](https://github.com/Aribk7/langchain-revana#readme) | ✅ | ✅ | ✅ | | [  ⟦T246⟧](https://pypi.org/project/langchain-revana/) |
| [⟦T116⟧](https://github.com/optiq-bot/langchain-optiq) | ✅ | ✅ | ✅ | | [  ⟦T247⟧](https://pypi.org/project/langchain-optiq/) |
| [⟦T117⟧](https://github.com/StudioPlatforms/aistupidlevel-sdk/blob/main/langchain-python/README.md) | ✅ | ✅ | ✅ | ❌ | [  ⟦T248⟧](https://pypi.org/project/langchain-aistupidlevel/) |
| [⟦T118⟧](https://github.com/pipeshift-org/langchain-pipeshift) | ✅ | ❌ | ❌ | ✅ | [  ⟦T249⟧](https://pypi.org/project/langchain-pipeshift/) |
| [⟦T119⟧](https://github.com/kosa8ai/langchain-llamay#readme) | ✅ | ✅ | ✅ | ❌ | [  ⟦T250⟧](https://pypi.org/project/langchain-llamay/) |
| [⟦T120⟧](https://thalam.ai/docs) | ✅ | ✅ | ✅ | ✅ | [  ⟦T251⟧](https://pypi.org/project/langchain-thalam/) |
| [⟦T121⟧](https://agenticspendguard.dev) | | | | | [  ⟦T252⟧](https://pypi.org/project/spendguard-sdk/) |
| [⟦T122⟧](https://github.com/protagolabs/langchain-netmind) | ✅ | ✅ | ✅ | ❌ | [  ⟦T253⟧](https://pypi.org/project/langchain-netmind/) |
| [⟦T123⟧](https://github.com/greennode-ai/langchain-greennode) | ✅ | ✅ | ✅ | ✅ | [  ⟦T254⟧](https://pypi.org/project/langchain-greennode/) |
| [⟦T124⟧](https://github.com/staccDOTsol/langchain-openzoo) | ✅ | ✅ | ✅ | ✅ | [  ⟦T255⟧](https://pypi.org/project/langchain-openzoo/) |
| [⟦T125⟧](https://developers.telnyx.com/docs/inference/models) | ✅ | ✅ | ✅ | ❌ | [  ⟦T256⟧](https://pypi.org/project/langchain-telnyx/) |
| [⟦T126⟧](https://github.com/benfaircloth/langchain-seekrflow) | ✅ | ✅ | ✅ | ❌ | [  ⟦T257⟧](https://pypi.org/project/langchain-seekrflow/) |
| [⟦T127⟧](https://github.com/kalibr-ai/langchain-kalibr) | | | | | [  ⟦T258⟧](https://pypi.org/project/langchain-kalibr/) || [⟦T128⟧](https://neuralwatt.com) | ✅ | ✅ | ✅ | ❌ | [  ⟦T259⟧](https://pypi.org/project/langchain-neuralwatt/) |
| [⟦T129⟧](https://github.com/verda-cloud/langchain-verda/blob/main/README.md) | ✅ | ✅ | ✅ | ✅ | [  ⟦T260⟧](https://pypi.org/project/langchain-verda/) |
| [⟦T130⟧](https://docs.otari.ai/guides/integrations/langchain) | ✅ | ✅ | ✅ | | [  ⟦T261⟧](https://pypi.org/project/langchain-otari/) |
| [⟦T131⟧](https://docs.1claw.xyz) | ✅ | ✅ | ✅ | ❌ |不适用 |
| [⟦T132⟧](https://www.api-route.com/docs/overview) | | | | |不适用 |
| [⟦T133⟧](https://auxen.ai) | ✅ | ✅ | ✅ | ❌ |不适用 |
| [⟦T134⟧](https://cheaperinference.com/docs) | ✅ | ✅ | ✅ | ✅ |不适用 |
| [⟦T135⟧](https://gptzzz.ai/docs/) | ✅ | ✅ | ✅ | ✅ |不适用 |
| [⟦T136⟧](https://hop-base.com/en/docs) | ✅ | ✅ | ✅ | ✅ |不适用 |
| [⟦T137⟧](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-rest-api) | ✅ | ✅ | ✅ | ❌ |不适用 |
| [⟦T138⟧](https://synthorai.io/docs/) | | | | |不适用 |
| [⟦T139⟧](https://tokenmix.ai/docs) | ✅ | ✅ | ✅ | ❌ |不适用 |
| [⟦T140⟧](https://www.tuningengines.com/) | ✅ | ✅ | ✅ | ❌ |不适用 |

> [!注意]
>
> 如果您想贡献集成，请参阅[Contributing integrations](/oss/python/contributing#add-a-new-integration)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/chat/index.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。