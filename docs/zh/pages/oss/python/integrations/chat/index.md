<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Chat model integrations | https://docs.langchain.com/oss/python/integrations/chat/index -->

# Chat model integrations

Integrate with chat models using LangChain Python.

[Chat models](/oss/python/langchain/models) 是使用 [messages](/oss/python/langchain/messages) 序列作为输入并返回消息作为输出的语言模型（与传统的明文 LLM 相对）（较旧的模型不遵循聊天模型接口，而是使用将字符串作为输入并返回字符串作为输出的接口。这些模型通常不包含前缀“Chat”在其名称中或包含“LLM”作为后缀。）。

Integration components
Arrows show a typical retrieval flow. The highlighted component is the one this page covers.

### Typical retrieval flow

### Agent capabilities

### Execution and state

## Featured models

> [!注意]
>
> **虽然这些 LangChain 类支持指定的高级功能**，但您可能需要参考特定于提供商的文档来了解哪些托管模型或后端支持该功能。|型号|流 | [Tool calling](/oss/python/langchain/tools) | [Structured output](/oss/python/langchain/structured-output/) | [Multimodal](/oss/python/langchain/messages#multimodal) |下载 |
| :-| :-| :-| :-| :-| :-|
| [⟦T0⟧](/oss/python/integrations/chat/azure_chat_openai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T145⟧](https://pypi.org/project/langchain-openai/) |
| [⟦T1⟧](/oss/python/integrations/chat/openai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T146⟧](https://pypi.org/project/langchain-openai/) |
| [⟦T2⟧](/oss/python/integrations/chat/google_vertex_ai)（已弃用）| ✅ | ✅ | ✅ | ✅ | [  ⟦T147⟧](https://pypi.org/project/langchain-google-vertexai/) |
| [⟦T3⟧](/oss/python/integrations/chat/anthropic) | ✅ | ✅ | ✅ | ✅ | [  ⟦T148⟧](https://pypi.org/project/langchain-anthropic/) |
| [⟦T4⟧](/oss/python/integrations/chat/google_generative_ai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T149⟧](https://pypi.org/project/langchain-google-genai/) |
| [⟦T5⟧](/oss/python/integrations/chat/ollama) | ✅ | ✅ | ✅ | ✅ | [  ⟦T150⟧](https://pypi.org/project/langchain-ollama/) |
| [⟦T6⟧](/oss/python/integrations/chat/groq) | ✅ | ✅ | ✅ | ✅ | [  ⟦T151⟧](https://pypi.org/project/langchain-groq/) |
| [⟦T7⟧](/oss/python/integrations/chat/litellm) | ✅ | ✅ | ✅ | ✅ | [  ⟦T152⟧](https://pypi.org/project/langchain-litellm/) |
| [⟦T8⟧](/oss/python/integrations/chat/mistralai) | ✅ | ✅ | ✅ | ❌ | [  ⟦T153⟧](https://pypi.org/project/langchain-mistralai/) |
| [⟦T9⟧](/oss/python/integrations/chat/xai) | ✅ | ✅ | ✅ | ❌ | [  ⟦T154⟧](https://pypi.org/project/langchain-xai/) |
| [⟦T10⟧](/oss/python/integrations/chat/cohere) | | | | | [  ⟦T155⟧](https://pypi.org/project/langchain-cohere/) |
| [⟦T11⟧](/oss/python/integrations/chat/openrouter) | ✅ | ✅ | ✅ | ✅ | [  ⟦T156⟧](https://pypi.org/project/langchain-openrouter/) |
| [⟦T12⟧](/oss/python/integrations/chat/huggingface) | ❌ | ✅ | ✅ | ✅ | [  ⟦T157⟧](https://pypi.org/project/langchain-huggingface/) |
| [⟦T13⟧](/oss/python/integrations/chat/deepseek) | ✅ | ✅ | ✅ | ❌ | [  ⟦T158⟧](https://pypi.org/project/langchain-deepseek/) |
| [⟦T14⟧](/oss/python/integrations/chat/nvidia_ai_endpoints) | ✅ | ✅ | ✅ | ✅ | [  ⟦T159⟧](https://pypi.org/project/langchain-nvidia-ai-endpoints/) |
| [⟦T15⟧](/oss/python/integrations/chat/databricks) | ✅ | ✅ | ✅ | ❌ | [  ⟦T160⟧](https://pypi.org/project/databricks-langchain/) |
| [⟦T16⟧](/oss/python/integrations/chat/together) | ✅ | ✅ | ✅ | ✅ | [  ⟦T161⟧](https://pypi.org/project/langchain-together/) |
| [⟦T17⟧](/oss/python/integrations/chat/amazon_nova) | ✅ | ✅ | ✅ | | [  ⟦T162⟧](https://pypi.org/project/langchain-amazon-nova/) |

有关更多选项，请参阅下面的[full list of chat model integrations](#all-chat-models)。

## Routers & proxies

路由器和代理使您可以通过单个 API 和凭证访问来自多个提供商的模型。它们可以简化计费，让您在不改变集成的情况下在模型之间切换，并提供自动回退等功能。|供应商|整合 |描述 |
| - | - | - |
| [OpenRouter](https://openrouter.ai/) | [⟦T18⟧](/oss/python/integrations/chat/openrouter) |统一访问来自OpenAI、Anthropic、Google、Meta 等的模型 |
| [LiteLLM](https://www.litellm.ai/) | [⟦T19⟧](/oss/python/integrations/chat/litellm) | OpenAI、Anthropic、Azure、Hugging Face 等的统一接口，具有路由和回退功能 |
| [Vercel AI Gateway](https://vercel.com/docs/ai-gateway) | [⟦T20⟧](/oss/python/integrations/chat/vercel-ai-gateway) |统一访问来自OpenAI、Anthropic、Google 等的模型，并提供提供商回退和支出跟踪 |

## Chat Completions API

某些模型提供商提供与 OpenAI 的 [Chat Completions API](https://platform.openai.com/docs/api-reference/chat) 兼容的端点。在这种情况下，您可以将 [⟦T21⟧](/oss/python/integrations/chat/openai) 与自定义 `base_url` 结合使用来连接到这些端点以实现基本聊天功能。

> [!警告]
>
> `ChatOpenAI` 仅针对 [official OpenAI API specifications](https://github.com/openai/openai-openapi)。来自第三方提供商的非标准响应字段（例如，`reasoning_content`、`reasoning`、`reasoning_details`）**不会提取或保留**。当您需要访问非标准功能时，请使用特定于提供商的包。
>
> 例如，OpenRouter 有专用的 LangChain 集成。设置和使用请参阅[⟦T27⟧ guide](/oss/python/integrations/chat/openrouter)。

## All chat models|型号|流 | [Tool calling](/oss/python/langchain/tools) | [Structured output](/oss/python/langchain/structured-output/) | [Multimodal](/oss/python/langchain/messages#multimodal) |下载 |
| :-| :-| :-| :-| :-| :-|
| [⟦T28⟧](/oss/python/integrations/chat/azure_chat_openai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T163⟧](https://pypi.org/project/langchain-openai/) |
| [⟦T29⟧](/oss/python/integrations/chat/openai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T164⟧](https://pypi.org/project/langchain-openai/) |
| [⟦T30⟧](/oss/python/integrations/chat/vllm) | | | | | [  ⟦T165⟧](https://pypi.org/project/langchain-openai/) |
| [⟦T31⟧](/oss/python/integrations/chat/google_anthropic_vertex) | | | | | [  ⟦T166⟧](https://pypi.org/project/langchain-google-vertexai/) |
| [⟦T32⟧](/oss/python/integrations/chat/google_vertex_ai)（已弃用）| ✅ | ✅ | ✅ | ✅ | [  ⟦T167⟧](https://pypi.org/project/langchain-google-vertexai/) |
| [⟦T33⟧](/oss/python/integrations/chat/anthropic) | ✅ | ✅ | ✅ | ✅ | [  ⟦T168⟧](https://pypi.org/project/langchain-anthropic/) |
| [⟦T34⟧](/oss/python/integrations/chat/anthropic_functions) | | | | | [  ⟦T169⟧](https://pypi.org/project/langchain-anthropic/) |
| [⟦T35⟧](/oss/python/integrations/chat/google_generative_ai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T170⟧](https://pypi.org/project/langchain-google-genai/) |
| [⟦T36⟧](/oss/python/integrations/chat/bedrock) | ✅ | ✅ | ✅ | ✅ | [  ⟦T171⟧](https://pypi.org/project/langchain-aws/) |
| [⟦T37⟧](/oss/python/integrations/chat/ollama) | ✅ | ✅ | ✅ | ✅ | [  ⟦T172⟧](https://pypi.org/project/langchain-ollama/) |
| [⟦T38⟧](/oss/python/integrations/chat/groq) | ✅ | ✅ | ✅ | ✅ | [  ⟦T173⟧](https://pypi.org/project/langchain-groq/) |
| [⟦T39⟧](/oss/python/integrations/chat/litellm) | ✅ | ✅ | ✅ | ✅ | [  ⟦T174⟧](https://pypi.org/project/langchain-litellm/) |
| [⟦T40⟧](/oss/python/integrations/chat/mistralai) | ✅ | ✅ | ✅ | ❌ | [  ⟦T175⟧](https://pypi.org/project/langchain-mistralai/) |
| [⟦T41⟧](/oss/python/integrations/chat/xai) | ✅ | ✅ | ✅ | ❌ | [  ⟦T176⟧](https://pypi.org/project/langchain-xai/) |
| [⟦T42⟧](/oss/python/integrations/chat/fireworks) | ✅ | ✅ | ✅ | ✅ | [  ⟦T177⟧](https://pypi.org/project/langchain-fireworks/) |
| [⟦T43⟧](/oss/python/integrations/chat/cohere) | | | | | [  ⟦T178⟧](https://pypi.org/project/langchain-cohere/) |
| [⟦T44⟧](/oss/python/integrations/chat/openrouter) | ✅ | ✅ | ✅ | ✅ | [  ⟦T179⟧](https://pypi.org/project/langchain-openrouter/) |
| [⟦T45⟧](/oss/python/integrations/chat/huggingface) | ❌ | ✅ | ✅ | ✅ | [  ⟦T180⟧](https://pypi.org/project/langchain-huggingface/) |
| [⟦T46⟧](/oss/python/integrations/chat/deepseek) | ✅ | ✅ | ✅ | ❌ | [  ⟦T181⟧](https://pypi.org/project/langchain-deepseek/) |
| [⟦T47⟧](/oss/python/integrations/chat/azure_ai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T182⟧](https://pypi.org/project/langchain-azure-ai/) |
| [⟦T48⟧](/oss/python/integrations/chat/nvidia_ai_endpoints) | ✅ | ✅ | ✅ | ✅ | [  ⟦T183⟧](https://pypi.org/project/langchain-nvidia-ai-endpoints/) |
| [⟦T49⟧](/oss/python/integrations/chat/databricks) | ✅ | ✅ | ✅ | ❌ | [  ⟦T184⟧](https://pypi.org/project/databricks-langchain/) |
| [⟦T50⟧](/oss/python/integrations/chat/perplexity) | ✅ | ❌ | ✅ | ❌ | [  ⟦T185⟧](https://pypi.org/project/langchain-perplexity/) |
| [⟦T51⟧](/oss/python/integrations/chat/ibm_watsonx) | ✅ | ✅ | ✅ | ✅ | [  ⟦T186⟧](https://pypi.org/project/langchain-ibm/) |
| [⟦T52⟧](/oss/python/integrations/chat/cerebras) | ✅ | ✅ | ✅ | ❌ | [  ⟦T187⟧](https://pypi.org/project/langchain-cerebras/) |
| [⟦T53⟧](/oss/python/integrations/chat/baseten) | | | | | [  ⟦T188⟧](https://pypi.org/project/langchain-baseten/) |
| [⟦T54⟧](/oss/python/integrations/chat/together) | ✅ | ✅ | ✅ | ✅ | [  ⟦T189⟧](https://pypi.org/project/langchain-together/) |
| [⟦T55⟧](/oss/python/integrations/chat/upstage) | | | | | [  ⟦T190⟧](https://pypi.org/project/langchain-upstage/) |
| [⟦T56⟧](/oss/python/integrations/chat/oci_generative_ai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T191⟧](https://pypi.org/project/langchain-oci/) |
| [⟦T57⟧](/oss/python/integrations/chat/oci_data_science) | ✅ | | | | [  ⟦T192⟧](https://pypi.org/project/langchain-oci/) |
| [⟦T58⟧](/oss/python/integrations/chat/qwen) | ✅ | ✅ | ✅ | ✅ | [  ⟦T193⟧](https://pypi.org/project/langchain-qwq/) || [⟦T59⟧](/oss/python/integrations/chat/qwq) | ✅ | ✅ | ✅ | ✅ | [  ⟦T194⟧](https://pypi.org/project/langchain-qwq/) |
| [⟦T60⟧](/oss/python/integrations/chat/sambanova) | ✅ | ✅ | ✅ | ✅ | [  ⟦T195⟧](https://pypi.org/project/langchain-sambanova/) |
| [⟦T61⟧](https://github.com/cloudflare/langchain-cloudflare) | ❌ | ✅ | ✅ | ❌ | [  ⟦T196⟧](https://pypi.org/project/langchain-cloudflare/) |
| [⟦T62⟧](https://guide.ncloud-docs.com/docs/clovastudio-dev-langchain) | ✅ | ✅ | ✅ | ✅ | [  ⟦T197⟧](https://pypi.org/project/langchain-naver/) |
| [⟦T63⟧](https://docs.donkey-kit.dev/frameworks/langgraph) | ✅ | ✅ | | | [  ⟦T198⟧](https://pypi.org/project/donkey-kit/) |
| [⟦T64⟧](https://github.com/ArcadiaLin/langchain-moonshot) | ✅ | ✅ | ✅ | ✅ | [  ⟦T199⟧](https://pypi.org/project/langchain-moonshot/) |
| [⟦T65⟧](https://github.com/nebius/langchain-nebius) | ✅ | ✅ | ✅ | ✅ | [  ⟦T200⟧](https://pypi.org/project/langchain-nebius/)​​ |
| [⟦T66⟧](https://dev.writer.com/home/introduction) | ✅ | ✅ | ✅ | ❌ | [  ⟦T201⟧](https://pypi.org/project/langchain-writer/) |
| [⟦T67⟧](https://github.com/ykoh42/exaone-integrations/tree/main/packages/langchain-exaone-py) | ✅ | ✅ | ✅ | ❌ | [  ⟦T202⟧](https://pypi.org/project/langchain-exaone/) |
| [⟦T68⟧](https://github.com/AceDataCloud/LangChain) | ✅ | ✅ | | | [  ⟦T203⟧](https://pypi.org/project/langchain-acedatacloud/) |
| [⟦T69⟧](https://docs.ai21.com/home) | ✅ | ✅ | ✅ | ❌ | [  ⟦T204⟧](https://pypi.org/project/langchain-ai21/) |
| [⟦T70⟧](/oss/python/integrations/chat/amazon_nova) | ✅ | ✅ | ✅ | | [  ⟦T205⟧](https://pypi.org/project/langchain-amazon-nova/) |
| [⟦T71⟧](https://docs.digitalocean.com/products/ai-platform/) | | | | | [  ⟦T206⟧](https://pypi.org/project/langchain-gradient/) |
| [⟦T72⟧](https://haryai.com/en/docs/api) | ✅ | ✅ | ✅ | | [  ⟦T207⟧](https://pypi.org/project/langchain-haryai/) |
| [⟦T73⟧](https://github.com/Straitly-ai/langchain-straitly#readme) | ✅ | ✅ | ✅ | | [  ⟦T208⟧](https://pypi.org/project/langchain-straitly/) |
| [⟦T74⟧](https://github.com/domondi1/inferrail/blob/main/docs/recipes/agent-run-budget.md?ref=langchain-docs#langchain) | ✅ | ✅ | ✅ | ❌ | [  ⟦T209⟧](https://pypi.org/project/inferrail/) |
| [⟦T75⟧](https://docs.aimlapi.com/) | ✅ | ✅ | ✅ | ✅ | [  ⟦T210⟧](https://pypi.org/project/langchain-aimlapi/) |
| [⟦T76⟧](https://docs.otari.ai/guides/integrations/langchain) | ✅ | ✅ | ✅ | | [  ⟦T211⟧](https://pypi.org/project/langchain-otari/) |
| [⟦T77⟧](https://docs.runpod.io/overview) | | | | | [  ⟦T212⟧](https://pypi.org/project/langchain-runpod/) |
| [⟦T78⟧](https://github.com/verda-cloud/langchain-verda/blob/main/README.md) | ✅ | ✅ | ✅ | ✅ | [  ⟦T213⟧](https://pypi.org/project/langchain-verda/) |
| [⟦T79⟧](https://hubris.pro/docs/integrations/langchain) | ✅ | ✅ | ✅ | ✅ | [  ⟦T214⟧](https://pypi.org/project/langchain-hubris/) |
| [⟦T80⟧](https://interfaze.ai/docs) | ✅ | ✅ | ✅ | ✅ | [  ⟦T215⟧](https://pypi.org/project/interfaze-langchain/) |
| [⟦T81⟧](/oss/python/integrations/chat/crusoe) | ✅ | ✅ | ✅ | ❌ | [  ⟦T216⟧](https://pypi.org/project/langchain-crusoe/) |
| [⟦T82⟧](https://docs.contextual.ai/) | ❌ | ❌ | ❌ | ❌ | [  ⟦T217⟧](https://pypi.org/project/langchain-contextual/) |
| [⟦T83⟧](https://github.com/staccDOTsol/langchain-openzoo) | ✅ | ✅ | ✅ | ✅ | [  ⟦T218⟧](https://pypi.org/project/langchain-openzoo/) |
| [⟦T84⟧](https://docs.empiriolabs.ai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T219⟧](https://pypi.org/project/langchain-empiriolabs/) |
| [⟦T85⟧](https://api.topxai.xyz/docs/use-topxai-with-langchain) | ✅ | ✅ | ✅ | ✅ | [  ⟦T220⟧](https://pypi.org/project/langchain-topxai/) |
| [⟦T86⟧](https://docs.doubleword.ai/inference-api/intro-to-doubleword-inference) | ✅ | ✅ | ✅ | ❌ | [  ⟦T221⟧](https://pypi.org/project/langchain-doubleword/) |
| [⟦T87⟧](https://github.com/trymorse/langchain-morse#readme) | ✅ | ✅ | ✅ | ✅ | [  ⟦T222⟧](https://pypi.org/project/langchain-morse/) |
| [⟦T88⟧](https://github.com/diffbot/langchain-diffbot#chatdiffbot) | ✅ | ❌ | ❌ | ❌ | [  ⟦T223⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T89⟧](https://docs.apimart.ai/en/integrations/dev-tool/langchain) | ✅ | ✅ | ✅ | | [  ⟦T224⟧](https://pypi.org/project/langchain-apimart/) |
| [⟦T90⟧](https://github.com/predictionguard/langchain-predictionguard) | | | | | [  ⟦T225⟧](https://pypi.org/project/langchain-predictionguard/) |
| [⟦T91⟧](https://github.com/YunSongMax/langchain-quickrouter#readme) | ✅ | ✅ | ✅ | | [  ⟦T226⟧](https://pypi.org/project/langchain-quickrouter/) |
| [⟦T92⟧](https://github.com/Chang-Hai/lowrefusal-integrations/tree/main/langchain) | ✅ | ✅ | ✅ | | [  ⟦T227⟧](https://pypi.org/project/langchain-lowrefusal/) || [⟦T93⟧](https://github.com/Sandeep85Das/langchain-meragpt) | ✅ | ❌ | ❌ | ❌ | [  ⟦T228⟧](https://pypi.org/project/langchain-meragpt/) |
| [⟦T94⟧](https://github.com/atmorouterdev/langchain-atmorouter) | ✅ | ✅ | ✅ | | [  ⟦T229⟧](https://pypi.org/project/langchain-atmorouter/) |
| [⟦T95⟧](https://github.com/Obscurify-ai/langchain-obscurify) | ✅ | ✅ | ✅ | | [  ⟦T230⟧](https://pypi.org/project/langchain-obscurify/) |
| [⟦T96⟧](https://github.com/featherless-ai-integrations/langchain-featherless-ai) | ✅ | ❌ | ❌ | ❌ | [  ⟦T231⟧](https://pypi.org/project/langchain-featherless-ai/) |
| [⟦T97⟧](https://sovereigneg.com/docs/langchain) | ✅ | ✅ | ✅ | | [  ⟦T232⟧](https://pypi.org/project/langchain-sovereigneg/) |
| [⟦T98⟧](https://gitlab.com/bitkaio/langchain/kserve-provider) | ✅ | ✅ | ✅ | ✅ | [  ⟦T233⟧](https://pypi.org/project/langchain-kserve/) |
| [⟦T99⟧](https://github.com/kineticadb/langchain-kinetica) | | | | | [  ⟦T234⟧](https://pypi.org/project/langchain-kinetica/) |
| [⟦T100⟧](https://app.brainiall.com/docs) | | | | | [  ⟦T235⟧](https://pypi.org/project/langchain-brainiall/) |
| [⟦T101⟧](https://docs.sarvam.ai/api/integration/langchain) | ✅ | ✅ | ✅ | ❌ | [  ⟦T236⟧](https://pypi.org/project/langchain-sarvamcloud/) |
| [⟦T102⟧](https://github.com/lunary-ai/langchain-abso) | | | | | [  ⟦T237⟧](https://pypi.org/project/langchain-abso/) |
| [⟦T103⟧](https://yutori.com) | | | | | [  ⟦T238⟧](https://pypi.org/project/langchain-yutori/) |
| [⟦T104⟧](https://www.runcrate.ai/docs/sdks/langchain?utm_source=langchain\&utm_medium=directory\&utm_campaign=integrations) | ✅ | ✅ | ✅ | | [  ⟦T239⟧](https://pypi.org/project/langchain-runcrate/) |
| [⟦T105⟧](https://recallmem.dev/guides/langchain) | | | | | [  ⟦T240⟧](https://pypi.org/project/langchain-recall/) |
| [⟦T106⟧](https://github.com/TheSongg/langchain-xinference) | ✅ | ✅ | ✅ | ❌ | [  ⟦T241⟧](https://pypi.org/project/langchain-xinference/) |
| [⟦T107⟧](https://github.com/rajanshxrma/langchain-apple-foundation-models) | ✅ | ✅ | ✅ | ❌ | [  ⟦T242⟧](https://pypi.org/project/langchain-apple-foundation-models/) |
| [⟦T108⟧](https://github.com/modelscope/langchain-modelscope) | | | | | [  ⟦T243⟧](https://pypi.org/project/langchain-modelscope-integration/) |
| [⟦T109⟧](https://agenticspendguard.dev) | | | | | [  ⟦T244⟧](https://pypi.org/project/spendguard-sdk/) |
| [⟦T110⟧](https://github.com/OutrunAIAPI/langchain-outrun#readme) | ✅ | ✅ | ✅ | | [  ⟦T245⟧](https://pypi.org/project/langchain-outrun/) |
| [⟦T111⟧](https://docs.flex.ai/inference-api/agents/langchain) | ✅ | ✅ | ✅ | ✅ | [  ⟦T246⟧](https://pypi.org/project/langchain-flexai/) |
| [⟦T112⟧](https://github.com/weare-linkrra/linkrra-synap/tree/main/langchain-linkrra#readme) | ✅ | ✅ | ✅ | | [  ⟦T247⟧](https://pypi.org/project/langchain-linkrra/) |
| [⟦T113⟧](https://docs.apertis.ai/api/sdks/langchain/) | ✅ | ✅ | ✅ | ✅ | [  ⟦T248⟧](https://pypi.org/project/langchain-apertis/) |
| [⟦T114⟧](https://github.com/pipeshift-org/langchain-pipeshift) | ✅ | ❌ | ❌ | ✅ | [  ⟦T249⟧](https://pypi.org/project/langchain-pipeshift/) |
| [⟦T115⟧](https://github.com/dhruvil-codes/langchain-gmi#readme) | ✅ | ✅ | ✅ | | [  ⟦T250⟧](https://pypi.org/project/langchain-gmi/) |
| [⟦T116⟧](https://heabsy.com/integrations/langchain) | ✅ | ✅ | ✅ | ✅ | [  ⟦T251⟧](https://pypi.org/project/langchain-heabsy/) |
| [⟦T117⟧](https://github.com/Aribk7/langchain-revana#readme) | ✅ | ✅ | ✅ | | [  ⟦T252⟧](https://pypi.org/project/langchain-revana/) |
| [⟦T118⟧](https://leanroute.dev/docs/integrations/langchain) | ✅ | ✅ | ✅ | | [  ⟦T253⟧](https://pypi.org/project/langchain-leanroute/) |
| [⟦T119⟧](https://github.com/danielpolok/langchain-model-router) | ✅ | ✅ | ✅ | | [  ⟦T254⟧](https://pypi.org/project/langchain-model-router/) |
| [⟦T120⟧](https://github.com/kris-holy/langchain-keln#readme) | ✅ | ✅ | ✅ | | [  ⟦T255⟧](https://pypi.org/project/langchain-keln/) |
| [⟦T121⟧](https://github.com/optiq-bot/langchain-optiq) | ✅ | ✅ | ✅ | | [  ⟦T256⟧](https://pypi.org/project/langchain-optiq/) |
| [⟦T122⟧](https://github.com/StudioPlatforms/aistupidlevel-sdk/blob/main/langchain-python/README.md) | ✅ | ✅ | ✅ | ❌ | [  ⟦T257⟧](https://pypi.org/project/langchain-aistupidlevel/) |
| [⟦T123⟧](https://github.com/kosa8ai/langchain-llamay#readme) | ✅ | ✅ | ✅ | ❌ | [  ⟦T258⟧](https://pypi.org/project/langchain-llamay/) |
| [⟦T124⟧](https://github.com/protagolabs/langchain-netmind) | ✅ | ✅ | ✅ | ❌ | [  ⟦T259⟧](https://pypi.org/project/langchain-netmind/) |
| [⟦T125⟧](https://github.com/greennode-ai/langchain-greennode) | ✅ | ✅ | ✅ | ✅ | [  ⟦T260⟧](https://pypi.org/project/langchain-greennode/) |
| [⟦T126⟧](https://thalam.ai/docs) | ✅ | ✅ | ✅ | ✅ | [  ⟦T261⟧](https://pypi.org/project/langchain-thalam/) |
| [⟦T127⟧](https://github.com/kalibr-ai/langchain-kalibr) | | | | | [  ⟦T262⟧](https://pypi.org/project/langchain-kalibr/) || [⟦T128⟧](https://developers.telnyx.com/docs/inference/models) | ✅ | ✅ | ✅ | ❌ | [  ⟦T263⟧](https://pypi.org/project/langchain-telnyx/) |
| [⟦T129⟧](https://github.com/benfaircloth/langchain-seekrflow) | ✅ | ✅ | ✅ | ❌ | [  ⟦T264⟧](https://pypi.org/project/langchain-seekrflow/) |
| [⟦T130⟧](https://neuralwatt.com) | ✅ | ✅ | ✅ | ❌ | [  ⟦T265⟧](https://pypi.org/project/langchain-neuralwatt/) |
| [⟦T131⟧](https://nodecode.ai/docs/cyber-langchain) | ✅ | ✅ | ✅ | | [  ⟦T266⟧](https://pypi.org/project/langchain-nodecode/) |
| [⟦T132⟧](https://www.qubrid.com/docs/langchain) | ✅ | ✅ | ✅ | | [  ⟦T267⟧](https://pypi.org/project/langchain-qubrid/) |
| [⟦T133⟧](https://github.com/yanstd888/langchain-supertoken) | ✅ | ✅ | | | [  ⟦T268⟧](https://pypi.org/project/langchain-supertoken/) |
| [⟦T134⟧](https://beatapi.io/docs) | ✅ | ✅ | ✅ | | [  ⟦T269⟧](https://pypi.org/project/beatapi-langchain/) |
| [⟦T135⟧](https://docs.1claw.xyz) | ✅ | ✅ | ✅ | ❌ |不适用 |
| [⟦T136⟧](https://www.api-route.com/docs/overview) | | | | |不适用 |
| [⟦T137⟧](https://auxen.ai) | ✅ | ✅ | ✅ | ❌ |不适用 |
| [⟦T138⟧](https://cheaperinference.com/docs) | ✅ | ✅ | ✅ | ✅ |不适用 |
| [⟦T139⟧](https://gptzzz.ai/docs/) | ✅ | ✅ | ✅ | ✅ |不适用 |
| [⟦T140⟧](https://hop-base.com/en/docs) | ✅ | ✅ | ✅ | ✅ |不适用 |
| [⟦T141⟧](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-rest-api) | ✅ | ✅ | ✅ | ❌ |不适用 |
| [⟦T142⟧](https://synthorai.io/docs/) | | | | |不适用 |
| [⟦T143⟧](https://tokenmix.ai/docs) | ✅ | ✅ | ✅ | ❌ |不适用 |
| [⟦T144⟧](https://www.tuningengines.com/) | ✅ | ✅ | ✅ | ❌ |不适用 |

> [!注意]
>
> If you'd like to contribute an integration, see [Contributing integrations](/oss/python/contributing#add-a-new-integration).

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/chat/index.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。