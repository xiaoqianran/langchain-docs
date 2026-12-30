<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Checkpointer integrations | https://docs.langchain.com/oss/python/integrations/checkpointers/index -->

# 检查点集成

与检查点后端集成以实现 LangGraph 持久性。

检查点在LangGraph中启用[persistence](/oss/python/langgraph/persistence)，允许代理在交互中保存和恢复状态。

要为自定义存储后端实现您自己的检查点，请参阅[Build a custom checkpointer](/oss/python/langgraph/checkpointers#build-a-custom-checkpointer)。

集成组件
箭头显示了典型的检索流程。突出显示的组件是本页所涵盖的组件。

### 典型检索流程

### 代理能力

### 执行和状态

|整合 |下载 |
| :-| :-|
| [⟦T0⟧](https://reference.langchain.com/python/langgraph.checkpoint/memory/InMemorySaver) | [  ⟦T25⟧](https://pypi.org/project/langgraph-checkpoint/) |
| [⟦T1⟧](https://reference.langchain.com/python/langgraph.checkpoint.postgres/PostgresSaver) | [  ⟦T26⟧](https://pypi.org/project/langgraph-checkpoint-postgres/) |
| [⟦T2⟧](https://reference.langchain.com/python/langgraph.checkpoint.sqlite/SqliteSaver) | [  ⟦T27⟧](https://pypi.org/project/langgraph-checkpoint-sqlite/) |
| [⟦T3⟧](https://github.com/redis-developer/langgraph-redis) | [  ⟦T28⟧](https://pypi.org/project/langgraph-checkpoint-redis/) |
| [⟦T4⟧](/oss/python/integrations/memory/mongodb-short-term-memory) | [  ⟦T29⟧](https://pypi.org/project/langgraph-checkpoint-mongodb/) |
| [⟦T5⟧](https://github.com/langchain-ai/langchain-aws/tree/main/libs/langgraph-checkpoint-aws) | [  ⟦T30⟧](https://pypi.org/project/langgraph-checkpoint-aws/) |
| [⟦T6⟧](https://github.com/langchain-ai/langchain-aws/tree/main/libs/langgraph-checkpoint-aws) | [  ⟦T31⟧](https://pypi.org/project/langgraph-checkpoint-aws/) |
| [⟦T7⟧](https://github.com/langchain-ai/langchain-aws/tree/main/libs/langgraph-checkpoint-aws) | [  ⟦T32⟧](https://pypi.org/project/langgraph-checkpoint-aws/) |
| [⟦T8⟧](https://skamalj.github.io/agentstate-reducer/langgraph/firestore/) | [  ⟦T33⟧](https://pypi.org/project/langgraph-checkpoint-firestore/) |
| [⟦T9⟧](https://github.com/langchain-ai/langchain-azure/tree/main/libs/azure-cosmosdb) | [  ⟦T34⟧](https://pypi.org/project/langchain-azure-cosmosdb/) |
| [⟦T10⟧](https://skamalj.github.io/agentstate-reducer/langgraph/cosmosdb/) | [  ⟦T35⟧](https://pypi.org/project/langgraph-checkpoint-cosmosdb/) |
| [⟦T11⟧](https://skamalj.github.io/agentstate-reducer/langgraph/dynamodb/) | [  ⟦T36⟧](https://pypi.org/project/langgraph-dynamodb-checkpoint/) |
| [⟦T12⟧](https://docs.olivia-db.com/latest/framework-adapters/) | [  ⟦T37⟧](https://pypi.org/project/oliviadb-langgraph/) |
| [⟦T13⟧](https://davidallada.github.io/open-postgres-checkpointer/) | [  ⟦T38⟧](https://pypi.org/project/open-postgres-checkpointer/) |
| [⟦T14⟧](/oss/python/integrations/providers/cockroachdb#langgraph-checkpointer) | [  ⟦T39⟧](https://pypi.org/project/langchain-cockroachdb/) |
| [⟦T15⟧](https://github.com/Sud0x67/lg-flink-state-saver/blob/main/README.en.md) | [  ⟦T40⟧](https://pypi.org/project/lg-flink-state-saver/) |
| [⟦T16⟧](https://polign.com/docs/integrations/langgraph) | [  ⟦T41⟧](https://pypi.org/project/recall-langgraph/) |
| [⟦T17⟧](/oss/python/integrations/providers/aerospike#langgraph-checkpointer) | [  ⟦T42⟧](https://pypi.org/project/langgraph-checkpoint-aerospike/) |
| [⟦T18⟧](https://www.singlestore.com/docs/) | [  ⟦T43⟧](https://pypi.org/project/langgraph-singlestore/) |
| [⟦T19⟧](https://pypi.org/project/langgraph-checkpoint-gridgain/) | [  ⟦T44⟧](https://pypi.org/project/langgraph-checkpoint-gridgain/) |
| [⟦T20⟧](https://www.tigrisdata.com/docs/) | [  ⟦T45⟧](https://pypi.org/project/langgraph-checkpoint-tigris/) |
| [⟦T21⟧](https://github.com/Tghez/langgraph-checkpoint-supabase) | [  ⟦T46⟧](https://pypi.org/project/langgraph-checkpoint-supabase/) |
| [⟦T22⟧](https://docs.scylladb.com) | [  ⟦T47⟧](https://pypi.org/project/langgraph-checkpoint-scylladb/) |
| [⟦T23⟧](https://dancenitra.github.io/inspeximus/) | [  ⟦T48⟧](https://pypi.org/project/langgraph-checkpoint-inspeximus/) |
| [⟦T24⟧](https://typedb.com/docs) | [  ⟦T49⟧](https://pypi.org/project/langgraph-checkpoint-typedb/) |

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/checkpointers/index.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。