<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Streaming behavior changes | https://docs.langchain.com/langsmith/streaming-behavior-changes -->

# 流媒体行为改变

Agent Server、LangGraph 和 LangChain 中的流修复会更改应用程序接收的内容、每个人的注意情况以及包含该内容的第一个版本。

最新版本的[Agent Server](/langsmith/agent-server)、[LangGraph](/oss/python/langgraph/overview)和[LangChain](/oss/python/langchain/overview)修复了运行流、线程流和流模式中的错误。其中一些修复会更改应用程序接收的内容，即使应用程序本身没有更改。使用此页面可了解升级后流看起来不同的原因。每个条目都说明了更改的内容、谁注意到了以及发生更改的第一个版本。每个新版本都会在此页面添加其更改。

> [!注意]
>
> 代理服务器条目命名包含更改的第一个稳定版本。该版本的候选版本也有它，从 rc1 开始，例如 v0.19.0rc1。一旦使用该包版本或更高版本，LangGraph 和 LangChain 条目将适用于图形在本地或代理服务器上运行的任何位置。

## 代理服务器

这些更改会影响运行列出的代理服务器版本或更高版本的每个部署。对于版本中的每个更改，请参阅 [Agent Server changelog](/langsmith/agent-server-changelog)。

### 运行流以 `end` 事件结束运行流现在以 `end` 事件结束。其数据保存运行 ID 和运行的最终状态。对于无状态运行，状态为 `success`（运行在中断处停止时也是如此）、`error`、`timeout`、`interrupted`（已取消）或`rollback`。 `POST /threads/{thread_id}/runs/stream`、`POST /runs/stream`、`GET /threads/{thread_id}/runs/{run_id}/stream` 都发送。线程流则不然。

* **谁注意到了**：直接或通过 SDK 读取运行流块的代码在最后接收到另一个块，事件为 `end`。 Python SDK 的 `version="v2"` 流格式将其排除在外。将最后一个块作为运行结果或检查最后一个块是否是`error`事件的代码需要跳过`end`。
* **首次发布**：代理服务器 v0.19.0。 [JS development server](/langsmith/cli#dev) 从`@langchain/langgraph-cli` 1.6.0 发送`end`。

### 结束运行的连接报告其结果在运行结束后加入运行或在运行开始前等待运行取消的客户端现在可以了解运行是如何结束的。这适用于取消的运行，以及仍然是线程最新的失败或超时运行。然后，运行流连接以与实时连接获取相同的 `error` 事件结束。 `/join` 和 `/wait` 路由会将该错误返回为 `__error__`，在挂起的运行中使用 `wait=true` 取消也是如此。取消运行的错误是`UserInterrupt`。之前，连接流在没有事件的情况下关闭，并且 `/join` 返回已取消运行的部分值。等待运行取消而挂起返回`{}`。

* **谁注意到**：加入或等待可能已经结束的运行的应用程序，例如在运行期间重新加载其页面的客户端。成功读取空流或空结果的代码现在会在这些运行中出现错误。
* **首次发布**：代理服务器 v0.19.0。

### 线程流宣布已应答的中断有些运行以映射 [interrupt IDs to resume values](/oss/python/langgraph/interrupts#handling-multiple-interrupts) 的 `Command` 恢复。对于这些运行，线程流现在在运行的 `metadata` 事件之后立即发送 `interrupts` 事件。它的数据保存运行 ID，并且在 `answered` 下，包含运行答案的中断 ID。监视该线程的其他客户端可以使用它来停止显示这些中断。线程流以默认的`run_modes`模式和`lifecycle`模式发送。运行流和连接从不携带它。

* **谁注意到**：读取 [thread streams](/langsmith/streaming#stream-a-thread) 并在他们不知道的事件名称上引发错误的客户端。
* **首次发布**：代理服务器 v0.19.0。

### 值和更新遵循输出模式

对于 JS 图表以及 `stream_mode` 包括 [⟦T31⟧](/langsmith/streaming#stream-events)、`values` 和 `updates` 的 Python 运行，事件现在仅携带图表输出模式中的键。对于 JS 图，`/runs/wait` 也仅返回这些键。在 `events` 流中，根图的 `on_chain_end` 输出也遵循输出模式。 Python 在没有 `events` 的情况下运行已经以这种方式工作，并且线程的状态保持不变。* **谁注意到**：从这些事件或`/runs/wait`读取输出模式之外的状态键的应用程序。相反，从线程的状态中读取这些键。其输出模式遗漏 `messages` 的 JS 图也会停止在 `messages` 流模式下获取 `messages/complete`。它的代币仍然以`messages/partial`的形式到达。
* **首次发布**：代理服务器 v0.19.0。

### Redis 保存每次运行的流事件

部署现在将每次运行的流事件存储在 Redis 中[⟦T43⟧](/langsmith/env-var-cloud#resumable_stream_ttl_seconds)，默认情况下为 120 秒。之前，只有使用 `stream_resumable=True` 创建的运行才会保留其事件，除非 [⟦T45⟧](/langsmith/env-var-cloud#ff_optimized_streaming) 设置为 `true`。客户端现在可以使用 `Last-Event-ID` 重新加入任何运行，并且使用 `Last-Event-ID: -` 打开的线程流会重播仍在该窗口中的每个运行。

* **谁注意到了**：[resume streams](/langsmith/streaming#resume-from-last-event) 现在获取未创建为可恢复的运行事件的应用程序。自托管部署需要更多 Redis 内存来处理这些事件。要确定其尺寸，请参阅[Size Redis memory for streaming](/langsmith/agent-server-scale#size-redis-memory-for-streaming)。
* **首次发布**：代理服务器 v0.19.0。

### 运行连接拒绝格式错误的 `Last-Event-ID`带有格式错误的 `Last-Event-ID` 标头的运行连接 `GET /threads/{thread_id}/runs/{run_id}/stream` 现在会得到 422 响应，就像线程流已经做的那样。之前，连接以 200 响应进行应答，并以 `error` 事件结束其流。当针对客户端的事件可能丢失时，运行联接和线程流还会发送 `gap` 事件。例如，比最旧的存储事件早的`Last-Event-ID`将获得一个。

* **谁注意到**：使用存储或手动构建的 `Last-Event-ID` 恢复运行流的客户端。现在，格式错误的 ID 会导致请求失败，而不是流失败。
* **首次发布**：代理服务器 v0.19.0。

### Redis 切割的流结束且没有错误事件

当 Redis 删除运行或线程流读取的连接时，服务器现在会结束响应，而不会发生 `error` 事件。然后LangGraph SDK 重新与`Last-Event-ID` 连接。线程流现在发送一个 `Location` 标头，因此它们也会重新连接。以前，这样的流以 `error` 事件结束，而运行继续进行，或者使用 Redis Pub/Sub，在事件丢失的情况下继续运行。* **谁注意到**：在没有 SDK 的情况下读取 SSE 响应的客户端，需要自行重新连接。通过 Redis Pub/Sub 读取流的部署，其中 [⟦T60⟧](/langsmith/env-var-cloud#ff_optimized_streaming) 设置为 `false`，并使用 Amazon ElastiCache 和 [IAM authentication](/langsmith/configure-iam-auth)。 ElastiCache 在 12 小时后关闭这些连接，因此它们打开的线程流每 12 小时结束并重新连接。基于 Starlette 的 `BaseHTTPMiddleware` 构建的 [custom middleware](/langsmith/custom-middleware) 部署仍会发送 `error` 事件。
* **首次发布**：代理服务器 v0.19.0。

### 超时运行以错误事件结束

超过 [⟦T64⟧](/langsmith/env-var-cloud#bg_job_timeout_secs) 的运行现在以与失败运行相同的 `error` 事件结束其流，并带有 `TimeoutError`。之前，它的流结束就像运行成功一样。

* **谁注意到**：运行达到后台运行超时（默认情况下为 24 小时）的应用程序。他们的客户现在在这些运行中收到错误。
* **首次发布**：代理服务器 v0.18.0。

## LangGraph

### 任务令牌流作为调用图自己的流在 Python 中，来自 [⟦T69⟧](/oss/python/langgraph/functional-api#task) 内部调用的模型或工具的 `messages` 和 `tools` 事件现在属于调用任务的图。它们在没有 `subgraphs=True` 的情况下进行流式传输，因此功能 API 代理的 `messages` 流携带其令牌。使用`subgraphs=True`，它们的命名空间从调用节点的命名空间（例如`("workflow:<task_id>",)`）移动到其图自己的命名空间（位于根的`()`）。

* **谁注意到**：流式传输其节点或入口点调用任务的图表的应用程序，以及按命名空间路由 `messages` 或 `tools` 事件的应用程序。之前，这些事件仅通过调用节点的命名空间下的`subgraphs=True`到达。
* **首次发布**：`langgraph` 1.2.19。

### LangGraph.js 事件携带其图的命名空间

在 LangGraph.js 中，`messages` 和 `tools` 事件现在携带运行它们的图的命名空间。它们不再以发出调用的节点段结束。根令牌具有命名空间 `[]`，而不是诸如 `["model:<task_id>"]` 之类的命名空间。打开子图后，代理服务器将它们作为`messages`事件而不是`messages|model:<task_id>`进行流式传输。如果没有`subgraphs: true`，来自子图内部的事件将不再流动，尽管子图节点返回的消息在节点结束时仍然完整地流动。来自`task()`内部调用的模型或工具的事件作为调用图自己的流。* **谁注意到**：具有 JS 图的应用程序读取 `messages` 或 `tools` 事件的命名空间或事件名称。在流式传输时显示子图令牌的应用程序现在在开始运行时需要 `streamSubgraphs: true`，就像它们已经对 Python 图表所做的那样。
* **首次发布**：`@langchain/langgraph` 1.6.0。

## LangChain

### 中间件模型调用留下消息和事件流

[⟦T91⟧](/oss/python/langchain/middleware/built-in#summarization)、[⟦T92⟧](/oss/python/langchain/middleware/built-in#llm-tool-selector)和[⟦T93⟧](/oss/python/langchain/middleware/built-in#llm-tool-emulator)调用自己的模型来编写摘要、选择工具或模拟工具结果。这些调用现在被标记为[⟦T94⟧](/oss/python/langgraph/streaming#omit-messages-from-the-stream)，因此它们的令牌不再显示在`stream_mode="messages"`中，就像代理编写它们一样。代理服务器现在还将标记为 `nostream` 的运行从 `events` 流模式中保留，就像 `messages` 模式已经做的那样。对于 JS 图，它对 `langsmith:nostream` 执行相同的操作。当您直接调用它时，调用仍然出现在 LangSmith 跟踪中，以及 `astream_events` 中。* **谁注意到**：显示这些令牌的聊天 UI 以及从流中读取它们的应用程序，例如显示正在进行的摘要步骤。在代理服务器上，流式传输 `events` 的应用程序也不再看到自己的标记为 `nostream` 的调用。自 `langchain` npm 包 1.5.6 以来，LangChain.js 已将这些调用保留在 `messages` 流中。 JS 开发服务器从 `@langchain/langgraph-cli` 1.8.0 开始将它们排除在 `events` 流模式之外。
* **首次发布**：`langchain` 1.4.10 用于`messages` 流模式，代理服务器 v0.18.0 用于`events` 流模式。

## JS 开发服务器

### 在队列中等待的繁忙线程上运行

在 JS 开发服务器上，从 `npx @langchain/langgraph-cli dev` 开始，在繁忙线程上创建的运行现在在队列中等待。这适用于请求未设置 `multitask_strategy` 且与代理服务器上的 [⟦T112⟧](/langsmith/double-texting#enqueue-default) 默认值匹配的情况。之前，服务器拒绝运行并返回 422 响应。

* **谁注意到**：本地应用程序和测试在线程仍在运行另一个线程时创建一个运行。要保持旧行为，请将 `multitask_strategy` 设置为 `reject`。
* **首次发布**：`@langchain/langgraph-cli` 1.5.7，运行`@langchain/langgraph-api` 1.5.7。

## 另请参阅

* [Streaming API](/langsmith/streaming)
* [Agent Server changelog](/langsmith/agent-server-changelog)
* [LangGraph streaming](/oss/python/langgraph/streaming)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/streaming-behavior-changes.mdx) 或[file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。