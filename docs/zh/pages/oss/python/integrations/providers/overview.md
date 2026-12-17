<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: LangChain Python integrations | https://docs.langchain.com/oss/python/integrations/providers/overview -->

# LangChain Python 集成

使用 LangChain Python 与提供商集成。

LangChain 提供了一个广泛的生态系统，包含 1000 多个跨聊天和嵌入模型、工具和工具包、文档加载器、矢量存储等的集成。

**提供商**是托管 AI 模型并通过 API 公开它们的公司或平台（例如，OpenAI、Anthropic、Google）。许多提供商都有一个专用的 `langchain-<provider>` 包，它实现了一个或多个 LangChain 的标准接口（聊天模型、嵌入模型、向量存储等），无论底层提供商如何，都可以为您提供一致的 API。安装软件包、选择型号名称并交换提供程序，而无需更改代码。

> [卡][Chat models](/oss/python/integrations/chat)

> [卡][Embedding models](/oss/python/integrations/embeddings)

> [卡][Tools and toolkits](/oss/python/integrations/tools)

> [卡][Middleware](/oss/python/integrations/middleware)

> [卡][Checkpointers](/oss/python/integrations/checkpointers)

> [卡][Sandboxes](/oss/python/integrations/sandboxes)

要查看按组件类型划分的集成的完整列表，请参阅侧栏中的类别。

> [!提示]
>
> 有关提供程序和模型如何在 LangChain 中工作的概念性概述，包括如何查找模型名称、立即使用新模型以及使用路由器，请参阅 [Providers and models](/oss/python/concepts/providers-and-models)。

## 热门提供商|供应商|套餐 |下载 |最新版本 | JS/TS 支持（LangChain TypeScript 版本中是否存在等效版本​​。单击复选标记可访问相应的包。） |
| :- | :- | :- | :- | :- |
| [OpenAI](/oss/python/integrations/providers/openai/) | [⟦T1⟧](https://reference.langchain.com/python/langchain-openai) | [⟦T46⟧](https://pypi.org/project/langchain-openai/) | [⟦T47⟧](https://pypi.org/project/langchain-openai/) | [✅](https://www.npmjs.com/package/@langchain/openai) |
| [Google (Gemini Enterprise Agent Platform)](/oss/python/integrations/providers/google) | [⟦T2⟧](https://reference.langchain.com/python/langchain-google-vertexai) | [⟦T48⟧](https://pypi.org/project/langchain-google-vertexai/) | [⟦T49⟧](https://pypi.org/project/langchain-google-vertexai/) | [✅](https://www.npmjs.com/package/@langchain/google-vertexai) |
| [Anthropic (Claude)](/oss/python/integrations/providers/anthropic/) | [⟦T3⟧](https://reference.langchain.com/python/langchain-anthropic) | [⟦T50⟧](https://pypi.org/project/langchain-anthropic/) | [⟦T51⟧](https://pypi.org/project/langchain-anthropic/) | [✅](https://www.npmjs.com/package/@langchain/anthropic) |
| [Google (GenAI)](/oss/python/integrations/providers/google) | [⟦T4⟧](https://reference.langchain.com/python/langchain-google-genai) | [⟦T52⟧](https://pypi.org/project/langchain-google-genai/) | [⟦T53⟧](https://pypi.org/project/langchain-google-genai/) | [✅](https://www.npmjs.com/package/@langchain/google-genai) |
| [AWS](/oss/python/integrations/providers/aws/) | [⟦T5⟧](https://reference.langchain.com/python/langchain-aws) | [⟦T54⟧](https://pypi.org/project/langchain-aws/) | [⟦T55⟧](https://pypi.org/project/langchain-aws/) | [✅](https://www.npmjs.com/package/@langchain/aws) |
| [Ollama](/oss/python/integrations/providers/ollama/) | [⟦T6⟧](https://reference.langchain.com/python/langchain-ollama) | [⟦T56⟧](https://pypi.org/project/langchain-ollama/) | [⟦T57⟧](https://pypi.org/project/langchain-ollama/) | [✅](https://www.npmjs.com/package/@langchain/ollama) |
| [Groq](/oss/python/integrations/providers/groq/) | [⟦T7⟧](https://reference.langchain.com/python/langchain-groq) | [⟦T58⟧](https://pypi.org/project/langchain-groq/) | [⟦T59⟧](https://pypi.org/project/langchain-groq/) | [✅](https://www.npmjs.com/package/@langchain/groq) |
| [MistralAI](/oss/python/integrations/providers/mistralai/) | [⟦T8⟧](https://reference.langchain.com/python/langchain-mistralai) | [⟦T60⟧](https://pypi.org/project/langchain-mistralai/) | [⟦T61⟧](https://pypi.org/project/langchain-mistralai/) | [✅](https://www.npmjs.com/package/@langchain/mistralai) |
| [Qdrant](/oss/python/integrations/providers/qdrant/) | [⟦T9⟧](https://reference.langchain.com/python/langchain-qdrant) | [⟦T62⟧](https://pypi.org/project/langchain-qdrant/) | [⟦T63⟧](https://pypi.org/project/langchain-qdrant/) | [✅](https://www.npmjs.com/package/@langchain/qdrant) |
| [xAI (Grok)](/oss/python/integrations/providers/xai/) | [⟦T10⟧](https://reference.langchain.com/python/langchain-xai) | [⟦T64⟧](https://pypi.org/project/langchain-xai/) | [⟦T65⟧](https://pypi.org/project/langchain-xai/) | [✅](https://www.npmjs.com/package/@langchain/xai) |
| [MongoDB](/oss/python/integrations/providers/mongodb_atlas) | [⟦T11⟧](https://reference.langchain.com/python/langchain-mongodb) | [⟦T66⟧](https://pypi.org/project/langchain-mongodb/) | [⟦T67⟧](https://pypi.org/project/langchain-mongodb/) | [✅](https://www.npmjs.com/package/@langchain/mongodb) |
| [LiteLLM](/oss/python/integrations/providers/litellm/) | [⟦T12⟧](https://reference.langchain.com/python/langchain-litellm) | [⟦T68⟧](https://pypi.org/project/langchain-litellm/) | [⟦T69⟧](https://pypi.org/project/langchain-litellm/) |不适用 |
| [Fireworks](/oss/python/integrations/providers/fireworks/) | [⟦T13⟧](https://reference.langchain.com/python/langchain-fireworks) | [⟦T70⟧](https://pypi.org/project/langchain-fireworks/) | [⟦T71⟧](https://pypi.org/project/langchain-fireworks/) | [✅](https://www.npmjs.com/package/@langchain/community) |
| [Cohere](/oss/python/integrations/providers/cohere/) | [⟦T14⟧](https://reference.langchain.com/python/langchain-cohere) | [⟦T72⟧](https://pypi.org/project/langchain-cohere/) | [⟦T73⟧](https://pypi.org/project/langchain-cohere/) | [✅](https://www.npmjs.com/package/@langchain/cohere) |
| [Tavily](/oss/python/integrations/providers/tavily/) | [⟦T15⟧](https://reference.langchain.com/python/langchain-tavily) | [⟦T74⟧](https://pypi.org/project/langchain-tavily/) | [⟦T75⟧](https://pypi.org/project/langchain-tavily/) | [✅](https://www.npmjs.com/package/@langchain/tavily) |
| [Huggingface](/oss/python/integrations/providers/huggingface/) | [⟦T16⟧](https://reference.langchain.com/python/langchain-huggingface) | [⟦T76⟧](https://pypi.org/project/langchain-huggingface/) | [⟦T77⟧](https://pypi.org/project/langchain-huggingface/) | [✅](https://www.npmjs.com/package/@langchain/community) |
| [OpenRouter](/oss/python/integrations/providers/openrouter/) | [⟦T17⟧](https://reference.langchain.com/python/langchain-openrouter) | [⟦T78⟧](https://pypi.org/project/langchain-openrouter/) | [⟦T79⟧](https://pypi.org/project/langchain-openrouter/) | ❌ |
| [Chroma](/oss/python/integrations/providers/chroma/) | [⟦T18⟧](https://reference.langchain.com/python/langchain-chroma) | [⟦T80⟧](https://pypi.org/project/langchain-chroma/) | [⟦T81⟧](https://pypi.org/project/langchain-chroma/) | [✅](https://www.npmjs.com/package/@langchain/community) |
| [DeepSeek](/oss/python/integrations/providers/deepseek/) | [⟦T19⟧](https://reference.langchain.com/python/langchain-deepseek) | [⟦T82⟧](https://pypi.org/project/langchain-deepseek/) | [⟦T83⟧](https://pypi.org/project/langchain-deepseek/) | [✅](https://www.npmjs.com/package/@langchain/deepseek) |
| [Azure AI](/oss/python/integrations/providers/azure_ai) | [⟦T20⟧](https://reference.langchain.com/python/langchain-azure-ai) | [⟦T84⟧](https://pypi.org/project/langchain-azure-ai/) | [⟦T85⟧](https://pypi.org/project/langchain-azure-ai/) | [✅](https://www.npmjs.com/package/@langchain/openai) |
| [Nvidia AI Endpoints](/oss/python/integrations/providers/nvidia) | [⟦T21⟧](https://reference.langchain.com/python/langchain-nvidia-ai-endpoints) | [⟦T86⟧](https://pypi.org/project/langchain-nvidia-ai-endpoints/) | [⟦T87⟧](https://pypi.org/project/langchain-nvidia-ai-endpoints/) | ❌ || [Pinecone](/oss/python/integrations/providers/pinecone/) | [⟦T22⟧](https://reference.langchain.com/python/langchain-pinecone) | [⟦T88⟧](https://pypi.org/project/langchain-pinecone/) | [⟦T89⟧](https://pypi.org/project/langchain-pinecone/) | [✅](https://www.npmjs.com/package/@langchain/pinecone) |
| [Databricks](/oss/python/integrations/providers/databricks/) | [⟦T23⟧](https://pypi.org/project/databricks-langchain/) | [⟦T90⟧](https://pypi.org/project/databricks-langchain/) | [⟦T91⟧](https://pypi.org/project/databricks-langchain/) | [✅](https://www.npmjs.com/package/@langchain/community) |
| [Perplexity](/oss/python/integrations/providers/perplexity/) | [⟦T24⟧](https://reference.langchain.com/python/langchain-perplexity) | [⟦T92⟧](https://pypi.org/project/langchain-perplexity/) | [⟦T93⟧](https://pypi.org/project/langchain-perplexity/) | [✅](https://www.npmjs.com/package/@langchain/community) |
| [IBM](/oss/python/integrations/providers/ibm/) | [⟦T25⟧](https://reference.langchain.com/python/langchain-ibm) | [⟦T94⟧](https://pypi.org/project/langchain-ibm/) | [⟦T95⟧](https://pypi.org/project/langchain-ibm/) | [✅](https://www.npmjs.com/package/@langchain/ibm) |
| [Milvus](/oss/python/integrations/providers/milvus/) | [⟦T26⟧](https://reference.langchain.com/python/langchain-milvus) | [⟦T96⟧](https://pypi.org/project/langchain-milvus/) | [⟦T97⟧](https://pypi.org/project/langchain-milvus/) | [✅](https://www.npmjs.com/package/@langchain/community) |
| [DataStax Astra DB](/oss/python/integrations/providers/astradb/) | [⟦T27⟧](https://reference.langchain.com/python/langchain-astradb) | [⟦T98⟧](https://pypi.org/project/langchain-astradb/) | [⟦T99⟧](https://pypi.org/project/langchain-astradb/) | [✅](https://www.npmjs.com/package/@langchain/community) |
| [Elasticsearch](/oss/python/integrations/providers/elasticsearch/) | [⟦T28⟧](https://reference.langchain.com/python/langchain-elasticsearch) | [⟦T100⟧](https://pypi.org/project/langchain-elasticsearch/) | [⟦T101⟧](https://pypi.org/project/langchain-elasticsearch/) | [✅](https://www.npmjs.com/package/@langchain/community) |
| [Redis](/oss/python/integrations/providers/redis/) | [⟦T29⟧](https://reference.langchain.com/python/langchain-redis) | [⟦T102⟧](https://pypi.org/project/langchain-redis/) | [⟦T103⟧](https://pypi.org/project/langchain-redis/) | [✅](https://www.npmjs.com/package/@langchain/redis) |
| [Together](/oss/python/integrations/providers/together/) | [⟦T30⟧](https://reference.langchain.com/python/langchain-together) | [⟦T104⟧](https://pypi.org/project/langchain-together/) | [⟦T105⟧](https://pypi.org/project/langchain-together/) | [✅](https://www.npmjs.com/package/@langchain/community) |
| [SAP HANA Cloud](/oss/python/integrations/providers/sap) | [⟦T31⟧](https://pypi.org/project/langchain-hana/) | [⟦T106⟧](https://pypi.org/project/langchain-hana/) | [⟦T107⟧](https://pypi.org/project/langchain-hana/) | [✅](https://www.npmjs.com/package/@sap/hana-langchain) |
| [MCP Toolbox (Google)](/oss/python/integrations/providers/toolbox/) | [⟦T32⟧](https://pypi.org/project/toolbox-langchain/) | [⟦T108⟧](https://pypi.org/project/toolbox-langchain/) | [⟦T109⟧](https://pypi.org/project/toolbox-langchain/) | ❌ |
| [MXC (Microsoft)](/oss/python/integrations/providers/microsoft) | [⟦T33⟧](https://reference.langchain.com/python/langchain-mxc) | [⟦T110⟧](https://pypi.org/project/langchain-mxc/) | [⟦T111⟧](https://pypi.org/project/langchain-mxc/) |不适用 |
| [Google (Community)](/oss/python/integrations/providers/google) | [⟦T34⟧](https://reference.langchain.com/python/langchain-google-community) | [⟦T112⟧](https://pypi.org/project/langchain-google-community/) | [⟦T113⟧](https://pypi.org/project/langchain-google-community/) | ❌ |
| [OpenInference](/oss/python/integrations/callbacks/openinference) | [⟦T35⟧](https://pypi.org/project/openinference-instrumentation-langchain/) | [⟦T114⟧](https://pypi.org/project/openinference-instrumentation-langchain/) | [⟦T115⟧](https://pypi.org/project/openinference-instrumentation-langchain/) | [✅](https://www.npmjs.com/package/@arizeai/openinference-instrumentation-langchain) |
| [Confident AI](https://www.confident-ai.com/docs/integrations/third-party/langchain) | [⟦T36⟧](https://pypi.org/project/confident-trace/) | [⟦T116⟧](https://pypi.org/project/confident-trace/) | [⟦T117⟧](https://pypi.org/project/confident-trace/) |不适用 |
| [VoyageAI](/oss/python/integrations/providers/voyageai/) | [⟦T37⟧](https://pypi.org/project/langchain-voyageai/) | [⟦T118⟧](https://pypi.org/project/langchain-voyageai/) | [⟦T119⟧](https://pypi.org/project/langchain-voyageai/) | ❌ |
| [Weaviate](/oss/python/integrations/providers/weaviate/) | [⟦T38⟧](https://reference.langchain.com/python/langchain-weaviate) | [⟦T120⟧](https://pypi.org/project/langchain-weaviate/) | [⟦T121⟧](https://pypi.org/project/langchain-weaviate/) | [✅](https://www.npmjs.com/package/@langchain/weaviate) |
| [Neo4J](/oss/python/integrations/providers/neo4j/) | [⟦T39⟧](https://reference.langchain.com/python/langchain-neo4j) | [⟦T122⟧](https://pypi.org/project/langchain-neo4j/) | [⟦T123⟧](https://pypi.org/project/langchain-neo4j/) | [✅](https://www.npmjs.com/package/@langchain/community) |
| [Graph RAG](/oss/python/integrations/providers/graph_rag) | [⟦T40⟧](https://pypi.org/project/langchain-graph-retriever/) | [⟦T124⟧](https://pypi.org/project/langchain-graph-retriever/) | [⟦T125⟧](https://pypi.org/project/langchain-graph-retriever/) | ❌ |
| [Oracle AI Vector Search](/oss/python/integrations/providers/oracleai) | [⟦T41⟧](https://pypi.org/project/langchain-oracledb/) | [⟦T126⟧](https://pypi.org/project/langchain-oracledb/) | [⟦T127⟧](https://pypi.org/project/langchain-oracledb/) | [✅](https://www.npmjs.com/package/@oracle/langchain-oracledb) |
| [Cerebras](/oss/python/integrations/providers/cerebras/) | [⟦T42⟧](https://reference.langchain.com/python/langchain-cerebras) | [⟦T128⟧](https://pypi.org/project/langchain-cerebras/) | [⟦T129⟧](https://pypi.org/project/langchain-cerebras/) | [✅](https://www.npmjs.com/package/@langchain/cerebras) |
| [Unstructured](/oss/python/integrations/providers/unstructured/) | [⟦T43⟧](https://reference.langchain.com/python/langchain-unstructured) | [⟦T130⟧](https://pypi.org/project/langchain-unstructured/) | [⟦T131⟧](https://pypi.org/project/langchain-unstructured/) | [✅](https://www.npmjs.com/package/@langchain/community) |
| [Exa](/oss/python/integrations/providers/exa_search) | [⟦T44⟧](https://reference.langchain.com/python/langchain-exa) | [⟦T132⟧](https://pypi.org/project/langchain-exa/) | [⟦T133⟧](https://pypi.org/project/langchain-exa/) | [✅](https://www.npmjs.com/package/@langchain/exa) |
| [OpenVikingStore](/oss/python/integrations/stores/openviking) | [⟦T45⟧](https://pypi.org/project/langchain-openviking/) | [⟦T134⟧](https://pypi.org/project/langchain-openviking/) | [⟦T135⟧](https://pypi.org/project/langchain-openviking/) |不适用 |

## 所有提供商

[See all providers](/oss/python/integrations/providers/all_providers) 或使用搜索字段搜索提供商。> [!注意]
>
> 如果您想贡献集成，请参阅 [contributing guide](/oss/python/contributing)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/overview.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。