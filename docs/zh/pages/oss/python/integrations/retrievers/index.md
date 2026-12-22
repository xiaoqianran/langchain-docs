<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Retriever integrations | https://docs.langchain.com/oss/python/integrations/retrievers/index -->

# 检索器集成

使用 LangChain Python 与检索器集成。

[retriever](/oss/python/deepagents/retrieval#building-blocks) 是一个根据非结构化查询返回文档的接口。
它比矢量存储更通用。
检索器不需要能够存储文档，只需返回（或检索）它们即可。
检索器可以从向量存储中创建，但也足够广泛以包含其他来源。

检索器接受字符串查询作为输入，并返回 [⟦T0⟧](https://reference.langchain.com/python/langchain-core/documents/base/Document) 对象列表作为输出。

请注意，所有 [vector stores](/oss/python/integrations/vectorstores) 都可以转换为检索器。请参阅矢量存储 [integration docs](/oss/python/integrations/vectorstores/) 了解可用的矢量存储。
此页面列出了通过子类化 BaseRetriever 实现的自定义检索器。

集成组件
箭头显示了典型的检索流程。突出显示的组件是本页所涵盖的组件。

### 典型检索流程

### 代理能力

### 执行和状态

## 自备文件

以下检索器允许您索引和搜索自定义文档语料库。|猎犬 |自托管 |云产品|套餐 |
| - | - | - | - |
| [⟦T1⟧](/oss/python/integrations/retrievers/bedrock) | ❌ | ✅ | [⟦T2⟧](https://reference.langchain.com/python/langchain-aws/retrievers/bedrock/AmazonKnowledgeBasesRetriever) |
| [⟦T3⟧](/oss/python/integrations/retrievers/azure_ai_search) | ❌ | ✅ | [⟦T4⟧](https://reference.langchain.com/python/langchain-azure-ai) |
| [⟦T5⟧](/oss/python/integrations/retrievers/elasticsearch_retriever) | ✅ | ✅ | [⟦T6⟧](https://reference.langchain.com/python/langchain-elasticsearch/retrievers/ElasticsearchRetriever) |
| [⟦T7⟧](/oss/python/integrations/retrievers/mongodb_atlas) | ❌ | ✅ | [⟦T8⟧](https://reference.langchain.com/python/langchain-mongodb/retrievers/MongoDBAtlasHybridSearchRetriever) |
| [⟦T9⟧](https://memstate.ai/docs/integrations/langchain) | ❌ | ✅ | [⟦T10⟧](https://pypi.org/project/langchain-memstate/) |
| [⟦T11⟧](https://mengram.io/docs) | ✅ | ✅ | [⟦T12⟧](https://pypi.org/project/langchain-mengram/) |
| [⟦T13⟧](/oss/python/integrations/retrievers/nvidia) | ✅ | ❌ | [⟦T14⟧](https://reference.langchain.com/python/langchain-nvidia-ai-endpoints/retrievers/NVIDIARAGRetriever) |
| [⟦T15⟧](/oss/python/integrations/retrievers/google_vertex_ai_search) | ❌ | ✅ | [⟦T16⟧](https://reference.langchain.com/python/langchain-google-community/vertex_ai_search/VertexAISearchRetriever) |

## 外部索引

以下检索器将搜索外部索引（例如，根据互联网数据或类似数据构建）。

|猎犬 |来源 |套餐 |
| - | - | - |
| [⟦T17⟧](https://docs.apify.com/integrations/langchain) |通过[Apify RAG Web Browser](https://apify.com/apify/rag-web-browser)互联网搜索| [⟦T18⟧](https://pypi.org/project/langchain-apify/) |
| [⟦T19⟧](https://github.com/diffbot/langchain-diffbot#quickstart--knowledge-graph-retriever) |通过 Diffbot 知识图进行实体搜索 | [⟦T20⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T21⟧](https://github.com/diffbot/langchain-diffbot#web-search) |通过 Diffbot Web Search API 进行互联网搜索 | [⟦T22⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T23⟧](/oss/python/integrations/retrievers/parallel) |通过[Parallel Search API](https://docs.parallel.ai/search/search-quickstart)互联网搜索| [⟦T24⟧](https://reference.langchain.com/python/langchain-parallel/retrievers/ParallelSearchRetriever) |
| [⟦T25⟧](/oss/python/integrations/retrievers/perplexity_search) |通过[Perplexity Search API](https://docs.perplexity.ai/docs/search/quickstart)互联网搜索| [⟦T26⟧](https://reference.langchain.com/python/langchain-perplexity/retrievers/PerplexitySearchRetriever) |
| [⟦T27⟧](https://you.com/docs/integrations/langchain) |网络搜索| [⟦T28⟧](https://pypi.org/project/langchain-youdotcom/) |

## 所有猎犬|猎犬 |自托管 |云产品|套餐 |下载 |
| :- | :- | :- | :- | :- |
| [⟦T29⟧](/oss/python/integrations/retrievers/google_drive)​​ | | | [⟦T30⟧](https://pypi.org/project/langchain-google-community/) | [  ⟦T253⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T31⟧](/oss/python/integrations/retrievers/google_vertex_ai_search) | ❌ | ✅ | [⟦T32⟧](https://reference.langchain.com/python/langchain-google-community/vertex_ai_search/VertexAISearchRetriever) | [  ⟦T254⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T33⟧](/oss/python/integrations/retrievers/bedrock) | ❌ | ✅ | [⟦T34⟧](https://reference.langchain.com/python/langchain-aws/retrievers/bedrock/AmazonKnowledgeBasesRetriever) | [  ⟦T255⟧](https://pypi.org/project/langchain-aws/) |
| [⟦T35⟧](/oss/python/integrations/retrievers/mongodb_atlas) | | | [⟦T36⟧](https://pypi.org/project/langchain-mongodb/) | [  ⟦T256⟧](https://pypi.org/project/langchain-mongodb/) |
| [⟦T37⟧](/oss/python/integrations/retrievers/cohere) | | | [⟦T38⟧](https://pypi.org/project/langchain-cohere/) | [  ⟦T257⟧](https://pypi.org/project/langchain-cohere/) |
| [⟦T39⟧](/oss/python/integrations/retrievers/cohere-reranker) | | | [⟦T40⟧](https://pypi.org/project/langchain-cohere/) | [  ⟦T258⟧](https://pypi.org/project/langchain-cohere/) |
| [⟦T41⟧](/oss/python/integrations/retrievers/azure_ai_search) | ❌ | ✅ | [⟦T42⟧](https://pypi.org/project/langchain-azure-ai/) | [  ⟦T259⟧](https://pypi.org/project/langchain-azure-ai/) |
| [⟦T43⟧](/oss/python/integrations/retrievers/nvidia) | ✅ | ❌ | [⟦T44⟧](https://reference.langchain.com/python/langchain-nvidia-ai-endpoints/retrievers/NVIDIARAGRetriever) | [  ⟦T260⟧](https://pypi.org/project/langchain-nvidia-ai-endpoints/) |
| [⟦T45⟧](/oss/python/integrations/retrievers/pinecone_rerank) | | | [⟦T46⟧](https://pypi.org/project/langchain-pinecone/) | [  ⟦T261⟧](https://pypi.org/project/langchain-pinecone/) |
| [⟦T47⟧](/oss/python/integrations/retrievers/perplexity_search) | ❌ | ✅ | [⟦T48⟧](https://reference.langchain.com/python/langchain-perplexity/retrievers/PerplexitySearchRetriever) | [  ⟦T262⟧](https://pypi.org/project/langchain-perplexity/) |
| [⟦T49⟧](/oss/python/integrations/retrievers/ibm_watsonx_ranker) | | | [⟦T50⟧](https://reference.langchain.com/python/langchain-ibm) | [  ⟦T263⟧](https://pypi.org/project/langchain-ibm/) |
| [⟦T51⟧](/oss/python/integrations/retrievers/graph_rag) | | | [⟦T52⟧](https://pypi.org/project/langchain-graph-retriever/) | [  ⟦T264⟧](https://pypi.org/project/langchain-graph-retriever/) |
| [⟦T53⟧](/oss/python/integrations/retrievers/elasticsearch_retriever) | ✅ | ✅ | [⟦T54⟧](https://reference.langchain.com/python/langchain-elasticsearch/retrievers/ElasticsearchRetriever) | [  ⟦T265⟧](https://pypi.org/project/langchain-elasticsearch/) |
| [⟦T55⟧](/oss/python/integrations/retrievers/parallel) | ❌ | ✅ | [⟦T56⟧](https://reference.langchain.com/python/langchain-parallel/retrievers/ParallelSearchRetriever) | [  ⟦T266⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T57⟧](https://docs.apify.com/integrations/langchain) | | | [⟦T58⟧](https://pypi.org/project/langchain-apify/) | [  ⟦T267⟧](https://pypi.org/project/langchain-apify/) |
| [⟦T59⟧](https://docs.getsemantica.ai/integrations/langchain) | ✅ | ❌ | [⟦T60⟧](https://pypi.org/project/semantica/) | [  ⟦T268⟧](https://pypi.org/project/semantica/) |
| [⟦T61⟧](https://wikivectors.com/docs/frameworks) | | | [⟦T62⟧](https://pypi.org/project/wikivectors/) | [  ⟦T269⟧](https://pypi.org/project/wikivectors/) |
| [⟦T63⟧](https://giulioder.github.io/RE-call/integrations.html) | ✅ | ❌ | [⟦T64⟧](https://pypi.org/project/recall-rag/) | [  ⟦T270⟧](https://pypi.org/project/recall-rag/) |
| [⟦T65⟧](/oss/python/integrations/retrievers/ragatouille) | | | [⟦T66⟧](https://pypi.org/project/ragatouille/) | [  ⟦T271⟧](https://pypi.org/project/ragatouille/) |
| [⟦T67⟧](https://pypi.org/project/langchain-hana/) | | | [⟦T68⟧](https://pypi.org/project/langchain-hana/) | [  ⟦T272⟧](https://pypi.org/project/langchain-hana/) |
| [⟦T69⟧](https://github.com/skynetcmd/m3-memory/blob/main/docs/integrations/LANGCHAIN.md) | ✅ | ❌ | [⟦T70⟧](https://pypi.org/project/m3-memory/) | [  ⟦T273⟧](https://pypi.org/project/m3-memory/) |
| [⟦T71⟧](https://github.com/wiiiktor/chopper_demo/tree/main/integrations/chopper-rag) | | | [⟦T72⟧](https://pypi.org/project/chopper-rag/) | [  ⟦T274⟧](https://pypi.org/project/chopper-rag/) |
| [⟦T73⟧](https://github.com/ClickHouse/loom/blob/v1.3.0-rc.1/docs/features/integrations/frameworks.md#langchain) | ✅ | | [⟦T74⟧](https://pypi.org/project/clickhouse-loom/) | [  ⟦T275⟧](https://pypi.org/project/clickhouse-loom/) |
| [⟦T75⟧](https://github.com/ClickHouse/loom/blob/v1.3.0-rc.1/docs/features/integrations/frameworks.md#langchain) | ✅ | | [⟦T76⟧](https://pypi.org/project/clickhouse-loom/) | [  ⟦T276⟧](https://pypi.org/project/clickhouse-loom/) |
| [⟦T77⟧](https://docs.tokenfactory.nebius.com/quickstart) | | | [⟦T78⟧](https://pypi.org/project/langchain-nebius/) | [  ⟦T277⟧](https://pypi.org/project/langchain-nebius/) |
| [⟦T79⟧](https://cortexdb.ai/docs/integrations/langchain?utm_source=langchain\&utm_medium=organic\&utm_campaign=G07) | | | [⟦T80⟧](https://pypi.org/project/cortexdbai/) | [  ⟦T278⟧](https://pypi.org/project/cortexdbai/) |
| [⟦T81⟧](https://specstream.ai/docs/langchain) | | | [⟦T82⟧](https://pypi.org/project/langchain-specstream/) | [  ⟦T279⟧](https://pypi.org/project/langchain-specstream/) |
| [⟦T83⟧](https://github.com/Thanatos9404/llmslim/blob/main/docs/integrations/LANGCHAIN.md) | ✅ | ❌ | [⟦T84⟧](https://pypi.org/project/llmslim/) | [  ⟦T280⟧](https://pypi.org/project/llmslim/) |
| [⟦T85⟧](https://github.com/LinkupPlatform/langchain-linkup) | | | [⟦T86⟧](https://pypi.org/project/langchain-linkup/) | [  ⟦T281⟧](https://pypi.org/project/langchain-linkup/) |
| [⟦T87⟧](https://github.com/singlestore-labs/langchain-singlestore/) | ✅ | ✅ | [⟦T88⟧](https://pypi.org/project/langchain-singlestore/) | [  ⟦T282⟧](https://pypi.org/project/langchain-singlestore/) |
| [⟦T89⟧](https://github.com/A79-ai/ampup-memory/tree/main/clients/sdk/python#langchain-retriever-and-tools) | | | [⟦T90⟧](https://pypi.org/project/ampup-memory/) | [  ⟦T283⟧](https://pypi.org/project/ampup-memory/) || [⟦T91⟧](/oss/python/integrations/retrievers/box) | | | [⟦T92⟧](https://pypi.org/project/langchain-box/) | [  ⟦T284⟧](https://pypi.org/project/langchain-box/) |
| [⟦T93⟧](https://github.com/diffbot/langchain-diffbot#quickstart--knowledge-graph-retriever) | | | [⟦T94⟧](https://pypi.org/project/langchain-diffbot/) | [  ⟦T285⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T95⟧](https://github.com/diffbot/langchain-diffbot#web-search) | | | [⟦T96⟧](https://pypi.org/project/langchain-diffbot/) | [  ⟦T286⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T97⟧](https://foxnose.net/docs/integrations/langchain) | ❌ | ✅ | [⟦T98⟧](https://pypi.org/project/langchain-foxnose/) | [  ⟦T287⟧](https://pypi.org/project/langchain-foxnose/) |
| [⟦T99⟧](https://github.com/unibaseio/membase/tree/main/integrations/langchain#readme) | | ✅ | [⟦T100⟧](https://pypi.org/project/langchain-membase/) | [  ⟦T288⟧](https://pypi.org/project/langchain-membase/) |
| [⟦T101⟧](https://docs.nimbleway.com/integrations/connectors/langchain) | | | [⟦T102⟧](https://pypi.org/project/langchain-nimble/) | [  ⟦T289⟧](https://pypi.org/project/langchain-nimble/) |
| [⟦T103⟧](https://docs.nimbleway.com/integrations/connectors/langchain) | | | [⟦T104⟧](https://pypi.org/project/langchain-nimble/) | [  ⟦T290⟧](https://pypi.org/project/langchain-nimble/) |
| [⟦T105⟧](https://docs.otari.ai/guides/integrations/langchain#rerank-retrieved-documents) | | | [⟦T106⟧](https://pypi.org/project/langchain-otari/) | [  ⟦T291⟧](https://pypi.org/project/langchain-otari/) |
| [⟦T107⟧](https://docs.otari.ai/guides/integrations/langchain#retrieve-snippets-and-load-pages) | | | [⟦T108⟧](https://pypi.org/project/langchain-otari/) | [  ⟦T292⟧](https://pypi.org/project/langchain-otari/) |
| [⟦T109⟧](https://docs.permit.io/) | | | [⟦T110⟧](https://pypi.org/project/langchain-permit/) | [  ⟦T293⟧](https://pypi.org/project/langchain-permit/) |
| [⟦T111⟧](https://maximem.ai) | | | [⟦T112⟧](https://pypi.org/project/maximem-synap-langchain/) | [  ⟦T294⟧](https://pypi.org/project/maximem-synap-langchain/) |
| [⟦T113⟧](https://you.com/docs/integrations/langchain) | ❌ | ✅ | [⟦T114⟧](https://pypi.org/project/langchain-youdotcom/) | [  ⟦T295⟧](https://pypi.org/project/langchain-youdotcom/) |
| [⟦T115⟧](https://github.com/tonydzi/langchain-sqlite-graph-memory#readme) | | | [⟦T116⟧](https://pypi.org/project/langchain-sqlite-graph-memory/) | [  ⟦T296⟧](https://pypi.org/project/langchain-sqlite-graph-memory/) |
| [⟦T117⟧](https://github.com/SecAI-Lab/RAGDefender/blob/main/docs/integrations.md#langchain) | | | [⟦T118⟧](https://pypi.org/project/ragdefender/) | [  ⟦T297⟧](https://pypi.org/project/ragdefender/) |
| [⟦T119⟧](https://github.com/Yarmoluk/langchain-ckg) | | | [⟦T120⟧](https://pypi.org/project/langchain-ckg/) | [  ⟦T298⟧](https://pypi.org/project/langchain-ckg/) |
| [⟦T121⟧](https://sourcey.com/docs/guides/guide-langchain-retriever) | | | [⟦T122⟧](https://pypi.org/project/langchain-sourcey/) | [  ⟦T299⟧](https://pypi.org/project/langchain-sourcey/) |
| [⟦T123⟧](https://github.com/authzed/langchain-spicedb) | | | [⟦T124⟧](https://pypi.org/project/langchain-spicedb/) | [  ⟦T300⟧](https://pypi.org/project/langchain-spicedb/) |
| [⟦T125⟧](https://docs.contextual.ai/) | | | [⟦T126⟧](https://pypi.org/project/langchain-contextual/) | [  ⟦T301⟧](https://pypi.org/project/langchain-contextual/) |
| [⟦T127⟧](https://harny.ai/integrations/langchain) | | | [⟦T128⟧](https://pypi.org/project/langchain-harny/) | [  ⟦T302⟧](https://pypi.org/project/langchain-harny/) |
| [⟦T129⟧](https://docs.valyu.ai/overview) | | | [⟦T130⟧](https://pypi.org/project/langchain-valyu/) | [  ⟦T303⟧](https://pypi.org/project/langchain-valyu/) |
| [⟦T131⟧](https://docs.threatrecall.ai/how-to/integrate-with-langchain/) | | | [⟦T132⟧](https://pypi.org/project/zettelforge/) | [  ⟦T304⟧](https://pypi.org/project/zettelforge/) |
| [⟦T133⟧](https://docs.dappier.com/) | | | [⟦T134⟧](https://pypi.org/project/langchain-dappier/) | [  ⟦T305⟧](https://pypi.org/project/langchain-dappier/) |
| [⟦T135⟧](https://replylayer.ai/docs/guides/langchain) | ❌ | ✅ | [⟦T136⟧](https://pypi.org/project/langchain-replylayer/) | [  ⟦T306⟧](https://pypi.org/project/langchain-replylayer/) |
| [⟦T137⟧](https://docs.hydrafetch.com) | | | [⟦T138⟧](https://pypi.org/project/langchain-hydrafetch/) | [  ⟦T307⟧](https://pypi.org/project/langchain-hydrafetch/) |
| [⟦T139⟧](https://blopus.ai/docs/) | | | [⟦T140⟧](https://pypi.org/project/langchain-blopus/) | [  ⟦T308⟧](https://pypi.org/project/langchain-blopus/) |
| [⟦T141⟧](https://github.com/PranavMotarwar/langchain-raglineage/blob/main/README.md) | | | [⟦T142⟧](https://pypi.org/project/langchain-raglineage/) | [  ⟦T309⟧](https://pypi.org/project/langchain-raglineage/) |
| [⟦T143⟧](https://github.com/Veroq-ai/polaris-sdks/tree/main/python/langchain_polaris) | | | [⟦T144⟧](https://pypi.org/project/langchain-polaris/) | [  ⟦T310⟧](https://pypi.org/project/langchain-polaris/) |
| [⟦T145⟧](https://github.com/urraf/langchain-youtube#readme) | | | [⟦T146⟧](https://pypi.org/project/langchain-youtube/) | [  ⟦T311⟧](https://pypi.org/project/langchain-youtube/) |
| [⟦T147⟧](https://github.com/urraf/langchain-youtube#readme) | | | [⟦T148⟧](https://pypi.org/project/langchain-youtube/) | [  ⟦T312⟧](https://pypi.org/project/langchain-youtube/) |
| [⟦T149⟧](https://github.com/urraf/langchain-youtube#readme) | | | [⟦T150⟧](https://pypi.org/project/langchain-youtube/) | [  ⟦T313⟧](https://pypi.org/project/langchain-youtube/) |
| [⟦T151⟧](https://github.com/urraf/langchain-youtube#readme) | | | [⟦T152⟧](https://pypi.org/project/langchain-youtube/) | [  ⟦T314⟧](https://pypi.org/project/langchain-youtube/) |
| [⟦T153⟧](https://github.com/urraf/langchain-youtube#readme) | | | [⟦T154⟧](https://pypi.org/project/langchain-youtube/) | [  ⟦T315⟧](https://pypi.org/project/langchain-youtube/) |
| [⟦T155⟧](https://github.com/kineticadb/langchain-kinetica) | | | [⟦T156⟧](https://pypi.org/project/langchain-kinetica/) | [  ⟦T316⟧](https://pypi.org/project/langchain-kinetica/) |
| [⟦T157⟧](https://github.com/SpaceFrontiers/machinelibrary-integrations/tree/main/python/langchain-machinelibrary) | | | [⟦T158⟧](https://pypi.org/project/langchain-machinelibrary/) | [  ⟦T317⟧](https://pypi.org/project/langchain-machinelibrary/) |
| [⟦T159⟧](https://axiora.dev/docs) | ❌ | ✅ | [⟦T160⟧](https://pypi.org/project/langchain-axiora/) | [  ⟦T318⟧](https://pypi.org/project/langchain-axiora/) || [⟦T161⟧](https://getalchemystai.com/docs) | ❌ | ✅ | [⟦T162⟧](https://pypi.org/project/alchemyst-langchain/) | [  ⟦T319⟧](https://pypi.org/project/alchemyst-langchain/) |
| [⟦T163⟧](https://mengram.io/docs) | ✅ | ✅ | [⟦T164⟧](https://pypi.org/project/langchain-mengram/) | [  ⟦T320⟧](https://pypi.org/project/langchain-mengram/) |
| [⟦T165⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Retriever.md#alfrescoretriever) | ✅ | ❌ | [⟦T166⟧](https://pypi.org/project/langchain-opendma/) | [  ⟦T321⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T167⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Retriever.md#documentumretriever) | ✅ | ❌ | [⟦T168⟧](https://pypi.org/project/langchain-opendma/) | [  ⟦T322⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T169⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Retriever.md#filenetp8retriever) | ✅ | ❌ | [⟦T170⟧](https://pypi.org/project/langchain-opendma/) | [  ⟦T323⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T171⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Retriever.md#onbaseretriever) | ✅ | ❌ | [⟦T172⟧](https://pypi.org/project/langchain-opendma/) | [  ⟦T324⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T173⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Retriever.md) | ✅ | ❌ | [⟦T174⟧](https://pypi.org/project/langchain-opendma/) | [  ⟦T325⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T175⟧](https://memstate.ai/docs/integrations/langchain) | ❌ | ✅ | [⟦T176⟧](https://pypi.org/project/langchain-memstate/) | [  ⟦T326⟧](https://pypi.org/project/langchain-memstate/) |
| [⟦T177⟧](/oss/python/integrations/retrievers/egnyte) | | | [⟦T178⟧](https://pypi.org/project/egnyte-langchain-connector/) | [  ⟦T327⟧](https://pypi.org/project/egnyte-langchain-connector/) |
| [⟦T179⟧](https://docs.kapa.ai/retrieval/frameworks/langchain) | | | [⟦T180⟧](https://pypi.org/project/langchain-kapa-ai/) | [  ⟦T328⟧](https://pypi.org/project/langchain-kapa-ai/) |
| [⟦T181⟧](https://github.com/pastdotdev/langchain-pastdotdev#use-pastdev-as-a-retriever) | | | [⟦T182⟧](https://pypi.org/project/langchain-pastdotdev/) | [  ⟦T329⟧](https://pypi.org/project/langchain-pastdotdev/) |
| [⟦T183⟧](https://alphai.io/developers#langchain) | | | [⟦T184⟧](https://pypi.org/project/langchain-alphai/) | [  ⟦T330⟧](https://pypi.org/project/langchain-alphai/) |
| [⟦T185⟧](https://recallmem.dev/guides/langchain) | ✅ | ✅ | [⟦T186⟧](https://pypi.org/project/langchain-recall/) | [  ⟦T331⟧](https://pypi.org/project/langchain-recall/) |
| [⟦T187⟧](https://www.high-snr.com/docs.html) | ❌ | ✅ | [⟦T188⟧](https://pypi.org/project/langchain-highsnr/) | [  ⟦T332⟧](https://pypi.org/project/langchain-highsnr/) |
| [⟦T189⟧](https://github.com/priya-sundaram-dev/whoosh/tree/main/integrations/langchain-whoosh#readme) | ✅ | ❌ | [⟦T190⟧](https://pypi.org/project/langchain-whoosh/) | [  ⟦T333⟧](https://pypi.org/project/langchain-whoosh/) |
| [⟦T191⟧](https://coalent.ai/docs) | ✅ | ❌ | [⟦T192⟧](https://pypi.org/project/langchain-coalent/) | [  ⟦T334⟧](https://pypi.org/project/langchain-coalent/) |
| [⟦T193⟧](https://smabbler.gitbook.io/smabbler/api-rag/smabblers-api-rag) | | | [⟦T194⟧](https://pypi.org/project/langchain-galaxia-retriever/) | [  ⟦T335⟧](https://pypi.org/project/langchain-galaxia-retriever/) |
| [⟦T195⟧](https://docs.igpt.ai/docs/sdks/langchain#igpt-search-retriever) | | | [⟦T196⟧](https://pypi.org/project/langchain-igpt/) | [  ⟦T336⟧](https://pypi.org/project/langchain-igpt/) |
| [⟦T197⟧](https://github.com/meetdewey/langchain-dewey) | ❌ | ✅ | [⟦T198⟧](https://pypi.org/project/langchain-dewey/) | [  ⟦T337⟧](https://pypi.org/project/langchain-dewey/) |
| [⟦T199⟧](https://github.com/agentmail-to/langchain-agentmail) | | | [⟦T200⟧](https://pypi.org/project/langchain-agentmail/) | [  ⟦T338⟧](https://pypi.org/project/langchain-agentmail/) |
| [⟦T201⟧](https://github.com/ashishsinha1602/langchain-schemagate#readme) | | | [⟦T202⟧](https://pypi.org/project/langchain-schemagate/) | [  ⟦T339⟧](https://pypi.org/project/langchain-schemagate/) |
| [⟦T203⟧](https://j1c.github.io/langchain-arxiv-retriever) | | | [⟦T204⟧](https://pypi.org/project/langchain-arxiv-retriever/) | [  ⟦T340⟧](https://pypi.org/project/langchain-arxiv-retriever/) |
| [⟦T205⟧](https://docs.vectorize.io/rag-pipelines/retrieval-endpoint#access-tokens) | | | [⟦T206⟧](https://pypi.org/project/langchain-vectorize/) | [  ⟦T341⟧](https://pypi.org/project/langchain-vectorize/) |
| [⟦T207⟧](https://docs.cognee.ai/) | | | [⟦T208⟧](https://pypi.org/project/langchain-cognee/) | [  ⟦T342⟧](https://pypi.org/project/langchain-cognee/) |
| [⟦T209⟧](https://github.com/urraf/langchain-stackoverflow#readme) | | | [⟦T210⟧](https://pypi.org/project/langchain-stackoverflow/) | [  ⟦T343⟧](https://pypi.org/project/langchain-stackoverflow/) |
| [⟦T211⟧](https://github.com/urraf/langchain-stackoverflow#readme) | | | [⟦T212⟧](https://pypi.org/project/langchain-stackoverflow/) | [  ⟦T344⟧](https://pypi.org/project/langchain-stackoverflow/) |
| [⟦T213⟧](https://pypi.org/project/langchain-hugging-bay/0.1.0/) | | | [⟦T214⟧](https://pypi.org/project/langchain-hugging-bay/) | [  ⟦T345⟧](https://pypi.org/project/langchain-hugging-bay/) |
| [⟦T215⟧](https://quanticdata.io/docs/) | | | [⟦T216⟧](https://pypi.org/project/langchain-quanticdata/) | [  ⟦T346⟧](https://pypi.org/project/langchain-quanticdata/) |
| [⟦T217⟧](https://github.com/Keirolabs-API/langchain-keiro) | ❌ | ✅ | [⟦T218⟧](https://pypi.org/project/langchain-keiro/) | [  ⟦T347⟧](https://pypi.org/project/langchain-keiro/) |
| [⟦T219⟧](https://github.com/urraf/langchain-playstore#readme) | | | [⟦T220⟧](https://pypi.org/project/langchain-playstore/) | [  ⟦T348⟧](https://pypi.org/project/langchain-playstore/) |
| [⟦T221⟧](https://github.com/urraf/langchain-playstore#readme) | | | [⟦T222⟧](https://pypi.org/project/langchain-playstore/) | [  ⟦T349⟧](https://pypi.org/project/langchain-playstore/) |
| [⟦T223⟧](https://github.com/urraf/langchain-reddit#readme) | | | [⟦T224⟧](https://pypi.org/project/langchain-reddit/) | [  ⟦T350⟧](https://pypi.org/project/langchain-reddit/) |
| [⟦T225⟧](https://github.com/urraf/langchain-reddit#readme) | | | [⟦T226⟧](https://pypi.org/project/langchain-reddit/) | [  ⟦T351⟧](https://pypi.org/project/langchain-reddit/) |
| [⟦T227⟧](https://github.com/urraf/langchain-reddit#readme) | | | [⟦T228⟧](https://pypi.org/project/langchain-reddit/) | [  ⟦T352⟧](https://pypi.org/project/langchain-reddit/) || [⟦T229⟧](https://github.com/Xylos-Labs/langchain-agent-memory-mini#retriever) | ✅ | ❌ | [⟦T230⟧](https://pypi.org/project/langchain-agent-memory-mini/) | [  ⟦T353⟧](https://pypi.org/project/langchain-agent-memory-mini/) |
| [⟦T231⟧](https://github.com/urraf/langchain-hackernews#readme) | | | [⟦T232⟧](https://pypi.org/project/langchain-hackernews/) | [  ⟦T354⟧](https://pypi.org/project/langchain-hackernews/) |
| [⟦T233⟧](https://github.com/urraf/langchain-hackernews#readme) | | | [⟦T234⟧](https://pypi.org/project/langchain-hackernews/) | [  ⟦T355⟧](https://pypi.org/project/langchain-hackernews/) |
| [⟦T235⟧](https://github.com/urraf/langchain-hackernews#readme) | | | [⟦T236⟧](https://pypi.org/project/langchain-hackernews/) | [  ⟦T356⟧](https://pypi.org/project/langchain-hackernews/) |
| [⟦T237⟧](https://docs.cala.ai) | ❌ | ✅ | [⟦T238⟧](https://pypi.org/project/langchain-cala/) | [  ⟦T357⟧](https://pypi.org/project/langchain-cala/) |
| [⟦T239⟧](https://github.com/jfouret/langchain-imap) | | | [⟦T240⟧](https://pypi.org/project/langchain-imap/) | [  ⟦T358⟧](https://pypi.org/project/langchain-imap/) |
| [⟦T241⟧](https://greennode.ai/) | | | [⟦T242⟧](https://pypi.org/project/langchain-greennode/) | [  ⟦T359⟧](https://pypi.org/project/langchain-greennode/) |
| [⟦T243⟧](https://engram.ai/) | | | [⟦T244⟧](https://pypi.org/project/langchain-engram/) | [  ⟦T360⟧](https://pypi.org/project/langchain-engram/) |
| [⟦T245⟧](https://perigon.io/docs/api/intro) | | | [⟦T246⟧](https://pypi.org/project/langchain-perigon/) | [  ⟦T361⟧](https://pypi.org/project/langchain-perigon/) |
| [⟦T247⟧](https://github.com/TimBMK/langchain-zotero-retriever) | | | [⟦T248⟧](https://pypi.org/project/langchain-zotero-retriever/) | [  ⟦T362⟧](https://pypi.org/project/langchain-zotero-retriever/) |
| [⟦T249⟧](https://mnemoverse.com/docs/api/langchain) | | | [⟦T250⟧](https://pypi.org/project/langchain-mnemoverse/) | [  ⟦T363⟧](https://pypi.org/project/langchain-mnemoverse/) |
| [⟦T251⟧](https://github.com/nullure/langchain-openmemory) | | | [⟦T252⟧](https://pypi.org/project/langchain-openmemory/) | [  ⟦T364⟧](https://pypi.org/project/langchain-openmemory/) |

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/retrievers/index.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。