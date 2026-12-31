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
> **虽然这些 LangChain 类支持指定的高级功能**，但您可能需要参考特定于提供商的文档来了解哪些托管模型或后端支持该功能。|型号|流 | [Tool calling](/oss/python/langchain/tools) | [Structured output](/oss/python/langchain/structured-output/) | [Multimodal](/oss/python/langchain/messages#multimodal) |下载 |
| :- | :- | :- | :- | :- | :- |
| [⟦T0⟧](/oss/python/integrations/chat/azure_chat_openai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T146⟧](https://pypi.org/project/langchain-openai/) |
| [⟦T1⟧](/oss/python/integrations/chat/openai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T147⟧](https://pypi.org/project/langchain-openai/) |
| [⟦T2⟧](/oss/python/integrations/chat/google_vertex_ai)（已弃用）| ✅ | ✅ | ✅ | ✅ | [  ⟦T148⟧](https://pypi.org/project/langchain-google-vertexai/) |
| [⟦T3⟧](/oss/python/integrations/chat/anthropic) | ✅ | ✅ | ✅ | ✅ | [  ⟦T149⟧](https://pypi.org/project/langchain-anthropic/) |
| [⟦T4⟧](/oss/python/integrations/chat/google_generative_ai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T150⟧](https://pypi.org/project/langchain-google-genai/) |
| [⟦T5⟧](/oss/python/integrations/chat/ollama) | ✅ | ✅ | ✅ | ✅ | [  ⟦T151⟧](https://pypi.org/project/langchain-ollama/) |
| [⟦T6⟧](/oss/python/integrations/chat/groq) | ✅ | ✅ | ✅ | ✅ | [  ⟦T152⟧](https://pypi.org/project/langchain-groq/) |
| [⟦T7⟧](/oss/python/integrations/chat/litellm) | ✅ | ✅ | ✅ | ✅ | [  ⟦T153⟧](https://pypi.org/project/langchain-litellm/) |
| [⟦T8⟧](/oss/python/integrations/chat/mistralai) | ✅ | ✅ | ✅ | ❌ | [  ⟦T154⟧](https://pypi.org/project/langchain-mistralai/) |
| [⟦T9⟧](/oss/python/integrations/chat/xai) | ✅ | ✅ | ✅ | ❌ | [  ⟦T155⟧](https://pypi.org/project/langchain-xai/) |
| [⟦T10⟧](/oss/python/integrations/chat/cohere) | | | | | [  ⟦T156⟧](https://pypi.org/project/langchain-cohere/) |
| [⟦T11⟧](/oss/python/integrations/chat/openrouter) | ✅ | ✅ | ✅ | ✅ | [  ⟦T157⟧](https://pypi.org/project/langchain-openrouter/) |
| [⟦T12⟧](/oss/python/integrations/chat/huggingface) | ❌ | ✅ | ✅ | ✅ | [  ⟦T158⟧](https://pypi.org/project/langchain-huggingface/) |
| [⟦T13⟧](/oss/python/integrations/chat/deepseek) | ✅ | ✅ | ✅ | ❌ | [  ⟦T159⟧](https://pypi.org/project/langchain-deepseek/) |
| [⟦T14⟧](/oss/python/integrations/chat/nvidia_ai_endpoints) | ✅ | ✅ | ✅ | ✅ | [  ⟦T160⟧](https://pypi.org/project/langchain-nvidia-ai-endpoints/) |
| [⟦T15⟧](/oss/python/integrations/chat/databricks) | ✅ | ✅ | ✅ | ❌ | [  ⟦T161⟧](https://pypi.org/project/databricks-langchain/) |
| [⟦T16⟧](/oss/python/integrations/chat/together) | ✅ | ✅ | ✅ | ✅ | [  ⟦T162⟧](https://pypi.org/project/langchain-together/) |
| [⟦T17⟧](/oss/python/integrations/chat/amazon_nova) | ✅ | ✅ | ✅ | | [  ⟦T163⟧](https://pypi.org/project/langchain-amazon-nova/) |

有关更多选项，请参阅下面的[full list of chat model integrations](#all-chat-models)。

## 路由器和代理

路由器和代理使您可以通过单个 API 和凭证访问多个提供商的模型。它们可以简化计费，让您在不改变集成的情况下在模型之间切换，并提供自动回退等功能。|供应商|整合 |描述 |
| - | - | - |
| [OpenRouter](https://openrouter.ai/) | [⟦T18⟧](/oss/python/integrations/chat/openrouter) |统一访问OpenAI、Anthropic、Google、Meta 等模型 |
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
| [⟦T28⟧](/oss/python/integrations/chat/azure_chat_openai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T164⟧](https://pypi.org/project/langchain-openai/) |
| [⟦T29⟧](/oss/python/integrations/chat/openai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T165⟧](https://pypi.org/project/langchain-openai/) |
| [⟦T30⟧](/oss/python/integrations/chat/vllm) | | | | | [  ⟦T166⟧](https://pypi.org/project/langchain-openai/) |
| [⟦T31⟧](/oss/python/integrations/chat/google_anthropic_vertex) | | | | | [  ⟦T167⟧](https://pypi.org/project/langchain-google-vertexai/) |
| [⟦T32⟧](/oss/python/integrations/chat/google_vertex_ai)（已弃用）| ✅ | ✅ | ✅ | ✅ | [  ⟦T168⟧](https://pypi.org/project/langchain-google-vertexai/) |
| [⟦T33⟧](/oss/python/integrations/chat/anthropic) | ✅ | ✅ | ✅ | ✅ | [  ⟦T169⟧](https://pypi.org/project/langchain-anthropic/) |
| [⟦T34⟧](/oss/python/integrations/chat/anthropic_functions) | | | | | [  ⟦T170⟧](https://pypi.org/project/langchain-anthropic/) |
| [⟦T35⟧](/oss/python/integrations/chat/google_generative_ai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T171⟧](https://pypi.org/project/langchain-google-genai/) |
| [⟦T36⟧](/oss/python/integrations/chat/bedrock) | ✅ | ✅ | ✅ | ✅ | [  ⟦T172⟧](https://pypi.org/project/langchain-aws/) |
| [⟦T37⟧](/oss/python/integrations/chat/ollama) | ✅ | ✅ | ✅ | ✅ | [  ⟦T173⟧](https://pypi.org/project/langchain-ollama/) |
| [⟦T38⟧](/oss/python/integrations/chat/groq) | ✅ | ✅ | ✅ | ✅ | [  ⟦T174⟧](https://pypi.org/project/langchain-groq/) |
| [⟦T39⟧](/oss/python/integrations/chat/litellm) | ✅ | ✅ | ✅ | ✅ | [  ⟦T175⟧](https://pypi.org/project/langchain-litellm/) |
| [⟦T40⟧](/oss/python/integrations/chat/mistralai) | ✅ | ✅ | ✅ | ❌ | [  ⟦T176⟧](https://pypi.org/project/langchain-mistralai/) |
| [⟦T41⟧](/oss/python/integrations/chat/xai) | ✅ | ✅ | ✅ | ❌ | [  ⟦T177⟧](https://pypi.org/project/langchain-xai/) |
| [⟦T42⟧](/oss/python/integrations/chat/fireworks) | ✅ | ✅ | ✅ | ✅ | [  ⟦T178⟧](https://pypi.org/project/langchain-fireworks/) |
| [⟦T43⟧](/oss/python/integrations/chat/cohere) | | | | | [  ⟦T179⟧](https://pypi.org/project/langchain-cohere/) |
| [⟦T44⟧](/oss/python/integrations/chat/openrouter) | ✅ | ✅ | ✅ | ✅ | [  ⟦T180⟧](https://pypi.org/project/langchain-openrouter/) |
| [⟦T45⟧](/oss/python/integrations/chat/huggingface) | ❌ | ✅ | ✅ | ✅ | [  ⟦T181⟧](https://pypi.org/project/langchain-huggingface/) |
| [⟦T46⟧](/oss/python/integrations/chat/deepseek) | ✅ | ✅ | ✅ | ❌ | [  ⟦T182⟧](https://pypi.org/project/langchain-deepseek/) |
| [⟦T47⟧](/oss/python/integrations/chat/azure_ai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T183⟧](https://pypi.org/project/langchain-azure-ai/) |
| [⟦T48⟧](/oss/python/integrations/chat/nvidia_ai_endpoints) | ✅ | ✅ | ✅ | ✅ | [  ⟦T184⟧](https://pypi.org/project/langchain-nvidia-ai-endpoints/) |
| [⟦T49⟧](/oss/python/integrations/chat/databricks) | ✅ | ✅ | ✅ | ❌ | [  ⟦T185⟧](https://pypi.org/project/databricks-langchain/) |
| [⟦T50⟧](/oss/python/integrations/chat/perplexity) | ✅ | ❌ | ✅ | ❌ | [  ⟦T186⟧](https://pypi.org/project/langchain-perplexity/) |
| [⟦T51⟧](/oss/python/integrations/chat/ibm_watsonx) | ✅ | ✅ | ✅ | ✅ | [  ⟦T187⟧](https://pypi.org/project/langchain-ibm/) |
| [⟦T52⟧](/oss/python/integrations/chat/cerebras) | ✅ | ✅ | ✅ | ❌ | [  ⟦T188⟧](https://pypi.org/project/langchain-cerebras/) |
| [⟦T53⟧](/oss/python/integrations/chat/baseten) | | | | | [  ⟦T189⟧](https://pypi.org/project/langchain-baseten/) |
| [⟦T54⟧](/oss/python/integrations/chat/together) | ✅ | ✅ | ✅ | ✅ | [  ⟦T190⟧](https://pypi.org/project/langchain-together/) |
| [⟦T55⟧](/oss/python/integrations/chat/upstage) | | | | | [  ⟦T191⟧](https://pypi.org/project/langchain-upstage/) |
| [⟦T56⟧](/oss/python/integrations/chat/oci_generative_ai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T192⟧](https://pypi.org/project/langchain-oci/) |
| [⟦T57⟧](/oss/python/integrations/chat/oci_data_science) | ✅ | | | | [  ⟦T193⟧](https://pypi.org/project/langchain-oci/) |
| [⟦T58⟧](/oss/python/integrations/chat/qwen) | ✅ | ✅ | ✅ | ✅ | [  ⟦T194⟧](https://pypi.org/project/langchain-qwq/) || [⟦T59⟧](/oss/python/integrations/chat/qwq) | ✅ | ✅ | ✅ | ✅ | [  ⟦T195⟧](https://pypi.org/project/langchain-qwq/) |
| [⟦T60⟧](/oss/python/integrations/chat/sambanova) | ✅ | ✅ | ✅ | ✅ | [  ⟦T196⟧](https://pypi.org/project/langchain-sambanova/) |
| [⟦T61⟧](https://github.com/cloudflare/langchain-cloudflare) | ❌ | ✅ | ✅ | ❌ | [  ⟦T197⟧](https://pypi.org/project/langchain-cloudflare/) |
| [⟦T62⟧](https://guide.ncloud-docs.com/docs/clovastudio-dev-langchain) | ✅ | ✅ | ✅ | ✅ | [  ⟦T198⟧](https://pypi.org/project/langchain-naver/) |
| [⟦T63⟧](https://docs.donkey-kit.dev/frameworks/langgraph) | ✅ | ✅ | | | [  ⟦T199⟧](https://pypi.org/project/donkey-kit/) |
| [⟦T64⟧](https://github.com/ArcadiaLin/langchain-moonshot) | ✅ | ✅ | ✅ | ✅ | [  ⟦T200⟧](https://pypi.org/project/langchain-moonshot/)​​ |
| [⟦T65⟧](https://github.com/nebius/langchain-nebius) | ✅ | ✅ | ✅ | ✅ | [  ⟦T201⟧](https://pypi.org/project/langchain-nebius/) |
| [⟦T66⟧](https://dev.writer.com/home/introduction) | ✅ | ✅ | ✅ | ❌ | [  ⟦T202⟧](https://pypi.org/project/langchain-writer/) |
| [⟦T67⟧](https://github.com/ykoh42/exaone-integrations/tree/main/packages/langchain-exaone-py) | ✅ | ✅ | ✅ | ❌ | [  ⟦T203⟧](https://pypi.org/project/langchain-exaone/) |
| [⟦T68⟧](https://github.com/AceDataCloud/LangChain) | ✅ | ✅ | | | [  ⟦T204⟧](https://pypi.org/project/langchain-acedatacloud/) |
| [⟦T69⟧](https://docs.ai21.com/home) | ✅ | ✅ | ✅ | ❌ | [  ⟦T205⟧](https://pypi.org/project/langchain-ai21/) |
| [⟦T70⟧](/oss/python/integrations/chat/amazon_nova) | ✅ | ✅ | ✅ | | [  ⟦T206⟧](https://pypi.org/project/langchain-amazon-nova/) |
| [⟦T71⟧](https://docs.digitalocean.com/products/ai-platform/) | | | | | [  ⟦T207⟧](https://pypi.org/project/langchain-gradient/) |
| [⟦T72⟧](https://haryai.com/en/docs/api) | ✅ | ✅ | ✅ | | [  ⟦T208⟧](https://pypi.org/project/langchain-haryai/) |
| [⟦T73⟧](https://github.com/Straitly-ai/langchain-straitly#readme) | ✅ | ✅ | ✅ | | [  ⟦T209⟧](https://pypi.org/project/langchain-straitly/) |
| [⟦T74⟧](https://github.com/domondi1/inferrail/blob/main/docs/recipes/agent-run-budget.md?ref=langchain-docs#langchain) | ✅ | ✅ | ✅ | ❌ | [  ⟦T210⟧](https://pypi.org/project/inferrail/) |
| [⟦T75⟧](https://docs.aimlapi.com/) | ✅ | ✅ | ✅ | ✅ | [  ⟦T211⟧](https://pypi.org/project/langchain-aimlapi/) |
| [⟦T76⟧](https://docs.otari.ai/guides/integrations/langchain) | ✅ | ✅ | ✅ | | [  ⟦T212⟧](https://pypi.org/project/langchain-otari/) |
| [⟦T77⟧](https://docs.runpod.io/overview) | | | | | [  ⟦T213⟧](https://pypi.org/project/langchain-runpod/) |
| [⟦T78⟧](https://github.com/verda-cloud/langchain-verda/blob/main/README.md) | ✅ | ✅ | ✅ | ✅ | [  ⟦T214⟧](https://pypi.org/project/langchain-verda/) |
| [⟦T79⟧](https://hubris.pro/docs/integrations/langchain) | ✅ | ✅ | ✅ | ✅ | [  ⟦T215⟧](https://pypi.org/project/langchain-hubris/) |
| [⟦T80⟧](https://interfaze.ai/docs) | ✅ | ✅ | ✅ | ✅ | [  ⟦T216⟧](https://pypi.org/project/interfaze-langchain/) |
| [⟦T81⟧](/oss/python/integrations/chat/crusoe) | ✅ | ✅ | ✅ | ❌ | [  ⟦T217⟧](https://pypi.org/project/langchain-crusoe/) |
| [⟦T82⟧](https://docs.contextual.ai/) | ❌ | ❌ | ❌ | ❌ | [  ⟦T218⟧](https://pypi.org/project/langchain-contextual/) |
| [⟦T83⟧](https://github.com/staccDOTsol/langchain-openzoo) | ✅ | ✅ | ✅ | ✅ | [  ⟦T219⟧](https://pypi.org/project/langchain-openzoo/) |
| [⟦T84⟧](https://docs.empiriolabs.ai) | ✅ | ✅ | ✅ | ✅ | [  ⟦T220⟧](https://pypi.org/project/langchain-empiriolabs/) |
| [⟦T85⟧](https://api.topxai.xyz/docs/use-topxai-with-langchain) | ✅ | ✅ | ✅ | ✅ | [  ⟦T221⟧](https://pypi.org/project/langchain-topxai/) |
| [⟦T86⟧](https://docs.doubleword.ai/inference-api/intro-to-doubleword-inference) | ✅ | ✅ | ✅ | ❌ | [  ⟦T222⟧](https://pypi.org/project/langchain-doubleword/) |
| [⟦T87⟧](https://github.com/trymorse/langchain-morse#readme) | ✅ | ✅ | ✅ | ✅ | [  ⟦T223⟧](https://pypi.org/project/langchain-morse/) |
| [⟦T88⟧](https://github.com/diffbot/langchain-diffbot#chatdiffbot) | ✅ | ❌ | ❌ | ❌ | [  ⟦T224⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T89⟧](https://docs.apimart.ai/en/integrations/dev-tool/langchain) | ✅ | ✅ | ✅ | | [  ⟦T225⟧](https://pypi.org/project/langchain-apimart/) |
| [⟦T90⟧](https://github.com/predictionguard/langchain-predictionguard) | | | | | [  ⟦T226⟧](https://pypi.org/project/langchain-predictionguard/) |
| [⟦T91⟧](https://github.com/YunSongMax/langchain-quickrouter#readme) | ✅ | ✅ | ✅ | | [  ⟦T227⟧](https://pypi.org/project/langchain-quickrouter/) |
| [⟦T92⟧](https://github.com/Chang-Hai/lowrefusal-integrations/tree/main/langchain) | ✅ | ✅ | ✅ | | [  ⟦T228⟧](https://pypi.org/project/langchain-lowrefusal/) || [⟦T93⟧](https://github.com/Sandeep85Das/langchain-meragpt) | ✅ | ❌ | ❌ | ❌ | [  ⟦T229⟧](https://pypi.org/project/langchain-meragpt/) |
| [⟦T94⟧](https://github.com/atmorouterdev/langchain-atmorouter) | ✅ | ✅ | ✅ | | [  ⟦T230⟧](https://pypi.org/project/langchain-atmorouter/) |
| [⟦T95⟧](https://github.com/Obscurify-ai/langchain-obscurify) | ✅ | ✅ | ✅ | | [  ⟦T231⟧](https://pypi.org/project/langchain-obscurify/) |
| [⟦T96⟧](https://github.com/featherless-ai-integrations/langchain-featherless-ai) | ✅ | ❌ | ❌ | ❌ | [  ⟦T232⟧](https://pypi.org/project/langchain-featherless-ai/) |
| [⟦T97⟧](https://sovereigneg.com/docs/langchain) | ✅ | ✅ | ✅ | | [  ⟦T233⟧](https://pypi.org/project/langchain-sovereigneg/) |
| [⟦T98⟧](https://gitlab.com/bitkaio/langchain/kserve-provider) | ✅ | ✅ | ✅ | ✅ | [  ⟦T234⟧](https://pypi.org/project/langchain-kserve/) |
| [⟦T99⟧](https://github.com/kineticadb/langchain-kinetica) | | | | | [  ⟦T235⟧](https://pypi.org/project/langchain-kinetica/) |
| [⟦T100⟧](https://app.brainiall.com/docs) | | | | | [  ⟦T236⟧](https://pypi.org/project/langchain-brainiall/) |
| [⟦T101⟧](https://docs.sarvam.ai/api/integration/langchain) | ✅ | ✅ | ✅ | ❌ | [  ⟦T237⟧](https://pypi.org/project/langchain-sarvamcloud/) |
| [⟦T102⟧](https://github.com/lunary-ai/langchain-abso) | | | | | [  ⟦T238⟧](https://pypi.org/project/langchain-abso/) |
| [⟦T103⟧](https://yutori.com) | | | | | [  ⟦T239⟧](https://pypi.org/project/langchain-yutori/) |
| [⟦T104⟧](https://www.runcrate.ai/docs/sdks/langchain?utm_source=langchain\&utm_medium=directory\&utm_campaign=integrations) | ✅ | ✅ | ✅ | | [  ⟦T240⟧](https://pypi.org/project/langchain-runcrate/) |
| [⟦T105⟧](https://recallmem.dev/guides/langchain) | | | | | [  ⟦T241⟧](https://pypi.org/project/langchain-recall/) |
| [⟦T106⟧](https://github.com/TheSongg/langchain-xinference) | ✅ | ✅ | ✅ | ❌ | [  ⟦T242⟧](https://pypi.org/project/langchain-xinference/) |
| [⟦T107⟧](https://github.com/rajanshxrma/langchain-apple-foundation-models) | ✅ | ✅ | ✅ | ❌ | [  ⟦T243⟧](https://pypi.org/project/langchain-apple-foundation-models/) |
| [⟦T108⟧](https://github.com/modelscope/langchain-modelscope) | | | | | [  ⟦T244⟧](https://pypi.org/project/langchain-modelscope-integration/) |
| [⟦T109⟧](https://agenticspendguard.dev) | | | | | [  ⟦T245⟧](https://pypi.org/project/spendguard-sdk/) |
| [⟦T110⟧](https://github.com/OutrunAIAPI/langchain-outrun#readme) | ✅ | ✅ | ✅ | | [  ⟦T246⟧](https://pypi.org/project/langchain-outrun/) |
| [⟦T111⟧](https://docs.flex.ai/inference-api/agents/langchain) | ✅ | ✅ | ✅ | ✅ | [  ⟦T247⟧](https://pypi.org/project/langchain-flexai/) |
| [⟦T112⟧](https://github.com/weare-linkrra/linkrra-synap/tree/main/langchain-linkrra#readme) | ✅ | ✅ | ✅ | | [  ⟦T248⟧](https://pypi.org/project/langchain-linkrra/) |
| [⟦T113⟧](https://docs.apertis.ai/api/sdks/langchain/) | ✅ | ✅ | ✅ | ✅ | [  ⟦T249⟧](https://pypi.org/project/langchain-apertis/) |
| [⟦T114⟧](https://github.com/pipeshift-org/langchain-pipeshift) | ✅ | ❌ | ❌ | ✅ | [  ⟦T250⟧](https://pypi.org/project/langchain-pipeshift/) |
| [⟦T115⟧](https://github.com/dhruvil-codes/langchain-gmi#readme) | ✅ | ✅ | ✅ | | [  ⟦T251⟧](https://pypi.org/project/langchain-gmi/) |
| [⟦T116⟧](https://heabsy.com/integrations/langchain) | ✅ | ✅ | ✅ | ✅ | [  ⟦T252⟧](https://pypi.org/project/langchain-heabsy/) |
| [⟦T117⟧](https://github.com/Aribk7/langchain-revana#readme) | ✅ | ✅ | ✅ | | [  ⟦T253⟧](https://pypi.org/project/langchain-revana/) |
| [⟦T118⟧](https://leanroute.dev/docs/integrations/langchain) | ✅ | ✅ | ✅ | | [  ⟦T254⟧](https://pypi.org/project/langchain-leanroute/) |
| [⟦T119⟧](https://github.com/danielpolok/langchain-model-router) | ✅ | ✅ | ✅ | | [  ⟦T255⟧](https://pypi.org/project/langchain-model-router/) |
| [⟦T120⟧](https://github.com/kris-holy/langchain-keln#readme) | ✅ | ✅ | ✅ | | [  ⟦T256⟧](https://pypi.org/project/langchain-keln/) |
| [⟦T121⟧](https://github.com/optiq-bot/langchain-optiq) | ✅ | ✅ | ✅ | | [  ⟦T257⟧](https://pypi.org/project/langchain-optiq/) |
| [⟦T122⟧](https://github.com/StudioPlatforms/aistupidlevel-sdk/blob/main/langchain-python/README.md) | ✅ | ✅ | ✅ | ❌ | [  ⟦T258⟧](https://pypi.org/project/langchain-aistupidlevel/) |
| [⟦T123⟧](https://github.com/kosa8ai/langchain-llamay#readme) | ✅ | ✅ | ✅ | ❌ | [  ⟦T259⟧](https://pypi.org/project/langchain-llamay/) |
| [⟦T124⟧](https://github.com/protagolabs/langchain-netmind) | ✅ | ✅ | ✅ | ❌ | [  ⟦T260⟧](https://pypi.org/project/langchain-netmind/) |
| [⟦T125⟧](https://github.com/greennode-ai/langchain-greennode) | ✅ | ✅ | ✅ | ✅ | [  ⟦T261⟧](https://pypi.org/project/langchain-greennode/) |
| [⟦T126⟧](https://thalam.ai/docs) | ✅ | ✅ | ✅ | ✅ | [  ⟦T262⟧](https://pypi.org/project/langchain-thalam/) |
| [⟦T127⟧](https://github.com/kalibr-ai/langchain-kalibr) | | | | | [  ⟦T263⟧](https://pypi.org/project/langchain-kalibr/) || [⟦T128⟧](https://developers.telnyx.com/docs/inference/models) | ✅ | ✅ | ✅ | ❌ | [  ⟦T264⟧](https://pypi.org/project/langchain-telnyx/) |
| [⟦T129⟧](https://github.com/benfaircloth/langchain-seekrflow) | ✅ | ✅ | ✅ | ❌ | [  ⟦T265⟧](https://pypi.org/project/langchain-seekrflow/) |
| [⟦T130⟧](https://neuralwatt.com) | ✅ | ✅ | ✅ | ❌ | [  ⟦T266⟧](https://pypi.org/project/langchain-neuralwatt/) |
| [⟦T131⟧](https://github.com/MetatechID/langchain-nodehelix/blob/main/README.md) | ✅ | ✅ | ✅ | | [  ⟦T267⟧](https://pypi.org/project/langchain-nodehelix/) |
| [⟦T132⟧](https://nodecode.ai/docs/cyber-langchain) | ✅ | ✅ | ✅ | | [  ⟦T268⟧](https://pypi.org/project/langchain-nodecode/) |
| [⟦T133⟧](https://www.qubrid.com/docs/langchain) | ✅ | ✅ | ✅ | | [  ⟦T269⟧](https://pypi.org/project/langchain-qubrid/) |
| [⟦T134⟧](https://github.com/yanstd888/langchain-supertoken) | ✅ | ✅ | | | [  ⟦T270⟧](https://pypi.org/project/langchain-supertoken/) |
| [⟦T135⟧](https://beatapi.io/docs) | ✅ | ✅ | ✅ | | [  ⟦T271⟧](https://pypi.org/project/beatapi-langchain/) |
| [⟦T136⟧](https://docs.1claw.xyz) | ✅ | ✅ | ✅ | ❌ |不适用 |
| [⟦T137⟧](https://www.api-route.com/docs/overview) | | | | |不适用 |
| [⟦T138⟧](https://auxen.ai) | ✅ | ✅ | ✅ | ❌ |不适用 |
| [⟦T139⟧](https://cheaperinference.com/docs) | ✅ | ✅ | ✅ | ✅ |不适用 |
| [⟦T140⟧](https://gptzzz.ai/docs/) | ✅ | ✅ | ✅ | ✅ |不适用 |
| [⟦T141⟧](https://hop-base.com/en/docs) | ✅ | ✅ | ✅ | ✅ |不适用 |
| [⟦T142⟧](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-rest-api) | ✅ | ✅ | ✅ | ❌ |不适用 |
| [⟦T143⟧](https://synthorai.io/docs/) | | | | |不适用 |
| [⟦T144⟧](https://tokenmix.ai/docs) | ✅ | ✅ | ✅ | ❌ |不适用 |
| [⟦T145⟧](https://www.tuningengines.com/) | ✅ | ✅ | ✅ | ❌ |不适用 |

> [!注意]
>
> 如果您想贡献集成，请参阅[Contributing integrations](/oss/python/contributing#add-a-new-integration)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/chat/index.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。