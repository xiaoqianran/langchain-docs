<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: AWS (Amazon) integrations | https://docs.langchain.com/oss/python/integrations/providers/aws -->

# AWS（亚马逊）集成

使用 LangChain Python 与 AWS (Amazon) 集成。

本页面涵盖了 LangChain 与 [Amazon Web Services (AWS)](https://aws.amazon.com/) 平台的所有集成。

## 聊天模型

### 基岩地幔

[AWS Bedrock Mantle API](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-responses-api.html#bedrock-mantle-responses)通过OpenAI和Anthropic消息协议公开模型。 `ChatOpenAIMantle` 和 `ChatAnthropicMantle` 是访问这些模型的推荐接口。

这两个类都通过 `bedrock_api_key` 参数或 `AWS_BEARER_TOKEN_BEDROCK` 环境变量接受 Bedrock API 密钥。当两者都不可用时，两者都会从标准 AWS 凭证派生短期 API 密钥并透明地刷新它们。

`ChatOpenAIMantle`继承自`BaseChatOpenAI`。有关使用示例和功能，请参阅相应的[Responses API docs](/oss/python/integrations/chat/openai#responses-api)。有关支持的型号，请参阅[AWS Mantle OpenAI-compatible API docs](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-responses-api.html#bedrock-mantle-responses)。

`ChatAnthropicMantle`继承自`ChatAnthropic`，并以Mantle上的Anthropic消息端点为目标。有关使用示例和功能，请参阅 [⟦T46⟧](/oss/python/integrations/chat/anthropic) 文档。有关支持的型号，请参阅[AWS Mantle Anthropic API docs](https://docs.aws.amazon.com/bedrock/latest/userguide/model-parameters-anthropic-claude-messages.html)。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain_aws import ChatOpenAIMantle, ChatAnthropicMantle

openai_model = ChatOpenAIMantle(
    model="openai.gpt-5.6-luna",
    region_name="us-east-1",
)

anthropic_model = ChatAnthropicMantle(
    model="anthropic.claude-opus-5-5",
    region_name="us-east-1",
)
```

###基岩匡威> [Amazon Bedrock](https://aws.amazon.com/bedrock/) 是一项完全托管的服务，提供多种选择
> 来自领先人工智能公司的高性能基础模型 (FM)，如`AI21 Labs`、`Anthropic`、`Cohere`、
> 通过单个 API 实现`Meta`、`OpenAI`、`Stability AI` 和 `Amazon`。由于 `Amazon Bedrock` 是
> 无服务器，您无需管理任何基础设施，即可安全地集成和部署
> 使用您已经熟悉的 AWS 服务将生成式 AI 功能集成到您的应用程序中。

AWS Bedrock 维护 [Converse API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html)
为基岩模型提供统一的对话界面。你可以看到所有的列表
[models that are supported here](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html)。

请参阅[usage example](/oss/python/integrations/chat/bedrock)。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain_aws import ChatBedrockConverse
```

## 嵌入模型

### 基岩

请参阅[usage example](/oss/python/integrations/embeddings/bedrock)。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain_aws import BedrockEmbeddings
```

## 向量存储

### 亚马逊 DynamoDB

[Amazon DynamoDB](https://aws.amazon.com/dynamodb/)是一个完全托管的NoSQL数据库。使用 DynamoDBVectorStore 将文档存储为 DynamoDB 项目，并使用 DynamoDB 矢量索引对其进行查询，因此操作数据和检索共享一张表。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain_aws.vectorstores import DynamoDBVectorStore
```

### 亚马逊内存数据库

[Amazon MemoryDB](https://aws.amazon.com/memorydb/) 是一种持久的内存数据库服务，可提供超快的性能。 MemoryDB 与流行的开源数据存储 Redis OSS 兼容，
使您能够使用当今已使用的相同灵活且友好的 Redis OSS API 和命令快速构建应用程序。InMemoryVectorStore 类提供了一个向量存储来与 Amazon MemoryDB 连接。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain_aws.vectorstores.inmemorydb import InMemoryVectorStore

vds = InMemoryVectorStore.from_documents(
            chunks,
            embeddings,
            redis_url="rediss://cluster_endpoint:6379/ssl=True ssl_cert_reqs=none",
            vector_schema=vector_schema,
            index_name=INDEX_NAME,
        )
```

请参阅[usage example](/oss/python/integrations/vectorstores/memorydb)。

### 亚马逊 S3 向量

[Amazon S3 Vectors](https://aws.amazon.com/s3/features/vectors/) 是云对象存储，原生支持存储和查询向量。使用 AmazonS3Vectors 在 S3 矢量存储桶中存储和查询嵌入，无需预置基础设施。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain_aws.vectorstores import AmazonS3Vectors
```

请参阅[usage example](/oss/python/integrations/vectorstores/s3_vectors)。

### 瓦尔基

[Valkey](https://valkey.io/)是一个开源的高性能键/值数据存储，支持缓存、消息队列等工作负载，并且可以充当主数据库。使用ValkeyVectorStore与[Amazon ElastiCache for Valkey](https://aws.amazon.com/elasticache/)或[Amazon MemoryDB for Valkey](https://aws.amazon.com/memorydb/)连接。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain_aws.vectorstores import ValkeyVectorStore
```

请参阅[usage example](/oss/python/integrations/vectorstores/valkey)。

## 猎犬

### Amazon Bedrock（知识库）

> [Knowledge bases for Amazon Bedrock](https://aws.amazon.com/bedrock/knowledge-bases/) 是
> `Amazon Web Services` (`AWS`) 产品可让您使用自己的设备快速构建 RAG 应用程序
> 用于定制基础模型响应的私有数据。

我们需要安装`langchain-aws`库。

```bash pip theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pip install langchain-aws
```

```bash uv theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
uv add langchain-aws
```

请参阅[usage example](/oss/python/integrations/retrievers/bedrock)。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain_aws import AmazonKnowledgeBasesRetriever
```

## 工具

### Amazon Bedrock AgentCore 浏览器

> [Amazon Bedrock AgentCore Browser](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/browser-tool.html)
> 使代理能够通过托管 Chrome 浏览器与网页交互，以实现导航、内容提取和 Web 自动化。

```bash pip theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pip install langchain-aws bedrock-agentcore playwright beautifulsoup4
```

```bash uv theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
uv add langchain-aws bedrock-agentcore playwright beautifulsoup4
```

请参阅[usage example](/oss/python/integrations/tools/bedrock_agentcore_browser)。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain_aws.tools import create_browser_toolkit

# Create toolkit
toolkit, browser_tools = create_browser_toolkit(region="us-west-2")

# Use with an agent
agent = create_agent(model=llm, tools=browser_tools)
result = await agent.ainvoke(
    {"messages": [{"role": "user", "content": "Go to example.com and get the heading"}]},
    config={"configurable": {"thread_id": "session-1"}}
)

# Cleanup when done
await toolkit.cleanup()
```

### Amazon Bedrock AgentCore 代码解释器> [Amazon Bedrock AgentCore Code Interpreter](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/code-interpreter-tool.html)
> 使代理能够在安全的托管沙箱环境中执行 Python、JavaScript 和 TypeScript 代码，以进行计算、数据分析和可视化。

```bash pip theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pip install langchain-aws bedrock-agentcore
```

```bash uv theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
uv add langchain-aws bedrock-agentcore
```

请参阅[usage example](/oss/python/integrations/tools/bedrock_agentcore_code_interpreter)。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain_aws.tools import create_code_interpreter_toolkit

# Create toolkit (async)
toolkit, code_tools = await create_code_interpreter_toolkit(region="us-west-2")

# Use with an agent
agent = create_agent(model=llm, tools=code_tools)
result = await agent.ainvoke(
    {"messages": [{"role": "user", "content": "Calculate factorial of 10"}]},
    config={"configurable": {"thread_id": "session-1"}}
)

# Cleanup when done
await toolkit.cleanup()
```

### Amazon Bedrock AgentCore 网络搜索

[Amazon Bedrock AgentCore Web Search](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/web-search-api.html) 为代理提供来自网络的最新信息，以及每个结果的源 URL，并使用您的 AWS 凭证而不是搜索 API 密钥进行身份验证。默认情况下，该工具包直接调用 Web 搜索 API。

```bash pip theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pip install langchain-aws bedrock-agentcore
```

```bash uv theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
uv add langchain-aws bedrock-agentcore
```

请参阅[usage example](/oss/python/integrations/tools/bedrock_agentcore_web_search)。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain_aws.tools import create_web_search_toolkit

# The factory is synchronous. With no gateway argument, it calls the Web Search API.
toolkit, tools = create_web_search_toolkit(region="us-east-1")

try:
    agent = create_agent(model=llm, tools=tools)
    result = agent.invoke(
        {"messages": [{"role": "user", "content": "What changed in the most recent boto3 release?"}]}
    )
finally:
    toolkit.close()
```

## 中间件

> [卡][Prompt caching](/oss/python/integrations/middleware/aws#prompt-caching)
>
> 在 Amazon Bedrock 上缓存重复的提示前缀。

> [卡] [AgentCore Payments](/oss/python/integrations/middleware/bedrock_agentcore_payments)
>
> 让代理支付 x402 和 MPP 付费 API。

> [卡][AgentCore Payments checkout](/oss/python/integrations/middleware/bedrock_agentcore_payments_checkout)
>
> 在买家批准的情况下让代理商接受银行卡付款（测试版）。

## 沙箱

> [卡][AgentCoreSandbox](/oss/python/integrations/sandboxes/aws)
>
> 适用于 Deepagent 的 Amazon Bedrock AgentCore 代码解释器沙箱后端。

## 图表

### 亚马逊海王星

> [Amazon Neptune](https://aws.amazon.com/neptune/)
> 是一个高性能图形分析和无服务器数据库，具有卓越的可扩展性和可用性。

对于下面的 Cypher 和 SPARQL 集成，我们需要安装 `langchain-aws` 库。

```bash pip theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pip install langchain-aws
```

```bash uv theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
uv add langchain-aws
```

### 亚马逊海王星与密码

请参阅[usage example](/oss/python/integrations/graphs/amazon_neptune_open_cypher)。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain_aws.graphs import NeptuneGraph
from langchain_aws.graphs import NeptuneAnalyticsGraph
from langchain_aws.chains import create_neptune_opencypher_qa_chain
```

### Amazon neptune 与 SPARQL

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain_aws.graphs import NeptuneRdfGraph
from langchain_aws.chains import create_neptune_sparql_qa_chain
```

## 内存### Amazon Bedrock AgentCore 内存

> [Amazon Bedrock AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)提供
> LangGraph 代理的托管持久性，通过自动扩展和高可用性实现跨会话的对话历史记录和状态管理。

```bash pip theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pip install langgraph-checkpoint-aws
```

```bash uv theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
uv add langgraph-checkpoint-aws
```

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langgraph_checkpoint_aws import AgentCoreMemorySaver

# Create checkpointer
checkpointer = AgentCoreMemorySaver(
    memory_id="your-memory-id",
    region_name="us-west-2"
)

# Use with LangGraph
graph = workflow.compile(checkpointer=checkpointer)

# Invoke with thread_id and actor_id for conversation persistence
config = {
    "configurable": {
        "thread_id": "user-123",
        "actor_id": "my-agent"  # Required for AgentCore
    }
}
result = graph.invoke({"messages": []}, config)
```

主要特点：

* 托管基础架构，无需设置数据库
* 自动缩放和高可用性
* 通过`actor_id`隔离支持多代理
* 静态和传输中加密

### Amazon Bedrock AgentCore 内存存储

> [Amazon Bedrock AgentCore Memory Store](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)提供
> 具有LangGraph代理语义搜索功能的长期记忆，能够跨会话存储和检索用户偏好、事实和提取的记忆。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langgraph_checkpoint_aws import AgentCoreMemoryStore

# Initialize store for long-term memories
store = AgentCoreMemoryStore(memory_id="your-memory-id", region_name="us-west-2")

# Use in a pre-model hook to save and retrieve memories
def pre_model_hook(state, config, *, store):
    actor_id = config["configurable"]["actor_id"]
    thread_id = config["configurable"]["thread_id"]
    namespace = (actor_id, thread_id)

    # Save a message
    store.put(namespace, str(uuid.uuid4()), {"message": msg})

    # Search for relevant memories
    results = store.search(("preferences", actor_id), query="user preferences", limit=5)
    return {"model_input_messages": state["messages"]}
```

## 链条

### Amazon Comprehend 审核链

> [Amazon Comprehend](https://aws.amazon.com/comprehend/) 是一项自然语言处理 (NLP) 服务，
> 使用机器学习来发现文本中有价值的见解和联系。

我们需要安装`boto3`和`nltk`库。

```bash pip theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pip install boto3 nltk
```

```bash uv theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
uv add boto3 nltk
```

> [!警告]
>
> `langchain-experimental` 包不再维护。从 `langchain_experimental` 导入的示例可能已过时或已损坏。谨慎使用。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain_experimental.comprehend_moderation import AmazonComprehendModerationChain
```

## 运行时

### Amazon Bedrock AgentCore 运行时> [Amazon Bedrock AgentCore Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html)提供
> LangGraph 代理的托管、无服务器执行，具有内置可观察性、自动扩展以及与其他 AgentCore 服务的无缝集成。

部署使用两个单独安装的包：`bedrock-agentcore` Python SDK（将已编译的图形包装在运行时入口点中）和 AgentCore CLI（将项目打包并部署）。

安装SDK：

```bash pip theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pip install bedrock-agentcore
```

```bash uv theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
uv add bedrock-agentcore
```

将编译后的图表包装在入口点中：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from bedrock_agentcore.runtime import BedrockAgentCoreApp

app = BedrockAgentCoreApp()


@app.entrypoint
def agent_invocation(payload, context):
    prompt = payload["prompt"]
    if not isinstance(prompt, str):
        raise ValueError("prompt must be a string")

    # graph is your compiled LangGraph application
    result = graph.invoke({"messages": [{"role": "user", "content": prompt}]})
    return {"result": result["messages"][-1].content}


if __name__ == "__main__":
    app.run()
```

安装 AgentCore CLI，它作为 npm 包提供：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npm install -g @aws/agentcore
```

> [!注意]
>
> AgentCore CLI 需要 Node.js 20.12 或更高版本，其 Python 项目需要 [uv](https://docs.astral.sh/uv/)。如果 Python `agentcore` 命令已在您的 `PATH` 上，它会隐藏 npm 命令，因为两者使用相同的命令名称。卸载 Python 命令，然后打开新终端。

从LangChain模板创建一个项目，然后部署并调用代理：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# Create a project
agentcore create --name MyAgent --template agent-python-langchain
cd MyAgent

# Run the agent locally
agentcore dev

# Deploy to AgentCore Runtime
agentcore deploy

# Invoke the deployed agent
agentcore invoke --runtime agent --payload '{"prompt": "Hello"}'
```

`agent-python-langchain` 模板在 `app/agent/` 中搭建了一个使用 [create_agent](https://reference.langchain.com/python/langchain/agents/factory/create_agent) 构建的图表，以及`pyproject.toml` 和`agentcore/` 下的 CDK 项目。

要部署您自己编写的入口点，请向项目添加一个空的 Python 运行时：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
agentcore add runtime --name MyAgent --language python
```将入口点放在 `app/MyAgent/main.py` 中，旁边有一个 `pyproject.toml`，然后运行 ​​`agentcore deploy`。 CLI 读取您的代码并在每个 `dev`、`build` 和 `deploy` 上更新 `agentcore/agentcore.json`。

有关更多信息，请参阅[Get started with the AgentCore CLI](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-get-started-cli.html)。

`agent-python-langchain` 模板已经声明了跟踪所需的依赖项。对于您自己的入口点，`pyproject.toml` 必须声明 AWS Distro for OpenTelemetry (ADOT)，因为 AgentCore Runtime 在 `opentelemetry-instrument` 下启动入口点。还添加 LangChain 仪器以在 [CloudWatch generative AI observability](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-configure.html) 中渲染迹线：

```toml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
[project]
dependencies = [
    "aws-opentelemetry-distro>=0.18.0",
    "opentelemetry-instrumentation-langchain>=0.55.0",
]
```

ADOT 在启动时发现检测器，因此代理不需要检测代码。 CLI 管理的部署已在 `opentelemetry-instrument` 下运行入口点。要在本地重现该内容，请运行：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
opentelemetry-instrument python main.py
```

有关更多信息，请参阅[Set up LangGraph telemetry for AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/supported-frameworks-langgraph.html)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/providers/aws.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。