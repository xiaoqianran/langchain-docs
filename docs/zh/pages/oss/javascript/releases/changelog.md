<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Changelog | https://docs.langchain.com/oss/javascript/releases/changelog -->

# 变更日志

我们的 JavaScript/TypeScript 包的更新和改进日志

**订阅**：我们的变更日志包括一个 [RSS feed](https://docs.langchain.com/oss/javascript/releases/changelog/rss.xml)，可以与 [Slack](https://slack.com/help/articles/218688467-Add-RSS-feeds-to-Slack)、[email](https://zapier.com/apps/email/integrations/rss/1441/send-new-rss-feed-entries-via-email)、Discord 机器人（如 [Readybot](https://readybot.io/) 或 [RSS Feeds to Discord Bot](https://rss.app/en/bots/rssfeeds-discord-bot)）以及其他订阅工具集成。

**2026 年 12 月 12 日**

## `@langchain/langgraph` v1.8.0

* **[Event streaming deprecated](/oss/javascript/migrate/event-streaming)**：`streamEvents({ version: "v3" })`、`RemoteGraph.streamEvents({ version: "v3" })`、流转换器（`compile({ transformers })` 和 `withConfig({ streamTransformers })`）和 `@langchain/langgraph/stream` 入口点已弃用。他们继续与 `@deprecated` JSDoc 合作；进程中的第一个进程内或 `RemoteGraph` v3 调用会记录警告。优先使用 `graph.stream()` 和 `streamMode`，并使用 `config.writer` 写入自定义数据。 `RemoteGraph` 事件流在1.9.0中被删除；进程内事件流在 2.0 中被删除。 ([langgraphjs#3582](https://github.com/langchain-ai/langgraphjs/pull/3582))

**2026 年 11 月 17 日**

## `deepagents` v1.17.0* **[Delta message storage](/oss/javascript/deepagents/going-to-production#durability)**：`createDeepAgent` 现在将对话消息存储为每步增量，并每 50 次更新生成完整快照（与 Python Deep Agents 匹配），而不是将整个对话复制到每个检查点。在 `MemorySaver` 上运行 100 步使用 4.0 MB 而不是 112.4 MB，并且每步运行速度快 5.5 倍。现有线程继续原地不动。自定义 `stateSchema` 保留增量通道，除非它声明 `messages` 本身。由规范定义的子代理仍然存储完整副本，而作为子代理的 `runnable` 传递的深度代理则存储增量。现在，删除 ID 不在状态中的消息将被忽略，而不是抛出。 Postgres 用户应将 `@langchain/langgraph-checkpoint-postgres` 升级到 1.1.3 或更高版本。对于 SQLite，请使用 `@langchain/langgraph-checkpoint-sqlite` 1.1.0 或更高版本，以便并行工具结果按调用顺序重新加载。 `@langchain/langgraph-checkpoint`同行底线升至`^1.2.0`。 Deepagents保存线程后，只有当`@langchain/langgraph`保持在1.5.1或更高版本时，降级才是安全的；早期版本将这些线程视为没有消息。* **[Async subagent run streaming](/oss/javascript/deepagents/async-subagents)**：由同一部署上的异步子代理工具启动的运行现在流式传输 `values`、`updates`、`messages-tuple` 和 `custom` 事件，并启用 `streamSubgraphs` 和 `streamResumable`。加入这些运行之一的应用程序会逐个令牌地查看回复，包括来自子图的回复，并且可以重播它们错过的事件。具有远程 `url` 的子代理保留其服务器的默认设置。

**2026 年 11 月 11 日**

## `@langchain/core` v1.4.0

`@langchain/core` 1.4 增加了决策模型，`langchain` 1.6.5 增加了决策驱动中间件。

* **决策 API**：`@langchain/core/decisions` 引入了 `BaseDecisionModel`，用于有关文本、消息和结构化状态的类型化概率答案。问题支持二元判断 (`noul`)、分类选择 (`choice`)、序数分数 (`score`) 和边界框 (`box`)。答案是根据您提出的问题输入的。 ([langchainjs#12178](https://github.com/langchain-ai/langchainjs/pull/12178))
* **决策驱动的中间件（测试版）**：`modelRouterMiddleware` 根据您配置的选择和指令为每次运行选择一个模型。 `autoModeMiddleware` 对配置的工具调用进行分类，并阻止那些它认为有风险的调用。这些中间件的版本之前已在 `@langchain/typesafe` 中发布。他们现在需要通过 `classifier` 建立一个明确的决策模型。 ([langchainjs#12183](https://github.com/langchain-ai/langchainjs/pull/12183))* **TypeSafe 0.1**：`TypeSafeClassifier` 实现决策 API 并添加图像输入和 `box` 答案。不推荐使用其 `@langchain/typesafe/middleware` 导出：使用 `classifier: new TypeSafeClassifier()` 从 `langchain` 导入。有关使用和迁移详细信息，请参阅[TypeSafe integration guide](/oss/javascript/integrations/providers/typesafe)。

**2026 年 11 月 5 日**

## `@langchain/langgraph` v1.7.0

* **每个中断 ID**：任务中的每个 `interrupt()` 都有自己的 ID（命名空间哈希加上答案计数）。任务中的第一个问题保留其原始 ID。较旧的检查点仍会恢复：当恢复映射没有下一个中断的条目时，将使用第一个 ID。通过其重试策略重试的节点会重用该任务的答案，而不是再次询问。 ([langgraphjs#3221](https://github.com/langchain-ai/langgraphjs/pull/3221))
* **并行中断和虚假恢复**：一次引发多个中断的任务现在保留所有中断（以前只保存最后一个）。虚假恢复值（例如 `Command({ resume: false })`）现在达到 `interrupt()`，而不是抛出 `EmptyInputError`。 ([langgraphjs#3211](https://github.com/langchain-ai/langgraphjs/pull/3211))

**2026 年 10 月 28 日**

## `langchain` v1.6.0* **`OpenAIDecisions`（测试版）**：`@langchain/openai` 为键入的 `predicate`、`choice` 和 `score` 问题添加了 `OpenAIDecisions` 可运行程序。 ([langchainjs#11930](https://github.com/langchain-ai/langchainjs/pull/11930))
* **决策驱动的中间件（测试版）**：`openAIModelRouterMiddleware` 每次运行时都会从配置的选项和指令中选择一个模型。 `openAIAutoModeMiddleware` 对配置的工具调用进行分类，并阻止那些它认为有风险的调用。两者都采用`OpenAIDecisions`兼容的分类器。后续版本将这些概括为 `modelRouterMiddleware` 和 `autoModeMiddleware`（请参阅上面的 2026 年 11 月 11 日条目）。 ([langchainjs#11930](https://github.com/langchain-ai/langchainjs/pull/11930))

**2026 年 10 月 22 日**

## `@langchain/core` v1.3.0

在 [event streaming](/oss/javascript/langchain/event-streaming) 中，工具调用参数现在作为 `tool-call-delta` 事件进行流式传输。每个事件仅携带参数的新部分，就像 `text-delta` 对于文本一样。早期版本发送了 `block-delta` 事件，重复了迄今为止的所有参数。

### 在服务器之前升级客户端

早于以下版本的客户端不处理`tool-call-delta`。例如，早期版本的 `@langchain/react` 可以停止更新 `useMessages` 视图。 [Agent Server](/langsmith/agent-server) 不加修改地传递事件，因此服务器上的包版本决定客户端接收哪些事件。1. 在每个读取流的客户端中，将`@langchain/react`、`@langchain/vue`、`@langchain/svelte`或`@langchain/angular`升级到1.2.6或更高版本。
2. 将服务器上的`@langchain/core`升级到1.3.0或更高版本。还要升级服务器使用的每个提供程序包，因为早期版本仍然发送 `block-delta`：
   * `@langchain/openai` 至 1.7.0 或更高版本
   * `@langchain/anthropic` 至 1.6.0 或更高版本
   * `@langchain/aws` 至 1.5.0 或更高版本
   * `@langchain/xai` 至 1.5.0 或更高版本

升级 `langchain`、`deepagents` 或提供程序包可以引入 `@langchain/core` 1.3.0。要阻止服务器直到升级每个客户端，请将 `@langchain/core` 固定到 `package.json` 中的 `<1.3.0`。步骤 2 中的提供程序版本需要 `@langchain/core` 1.3.0，因此在引脚就位时无法安装它们。

**2026 年 10 月 15 日**

## `langchain` v1.5.18

`humanInTheLoopMiddleware` 现在可以在每次工具调用时暂停一次。设置`interruptMode: "per_call"`，每个门控调用都会引发自己的中断，您可以通过中断 ID 应答该中断。批处理模式仍然是默认的。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
humanInTheLoopMiddleware({ interruptOn: {...}, interruptMode: "per_call" });
```

### 特点* **键入答案**：每个中断都带有一个`response_schema`，列出调用允许的决策，因此客户端可以从模式构建其形式。参见[Read the response schema](/oss/javascript/langchain/human-in-the-loop#read-the-response-schema)。
* **保存前检查**：LangGraph在保存之前拒绝无效答案，因此您可以更正它并再次回答相同的中断。参见[Correct an invalid answer](/oss/javascript/langchain/human-in-the-loop#correct-an-invalid-answer)。
* **编辑保留在被调用的工具上**：`edit`无法切换工具，并且其参数将根据工具自己的架构进行检查。
* **`respond`无处不在**：`interruptOn: { tool: true }`现在允许在两种模式下做出每个决定，包括`respond`，就像在Python中一样。

对新代理使用每次呼叫模式。 LangChain 计划在下一个主要版本中将其设为默认值。请参阅[Pause once per tool call](/oss/javascript/langchain/human-in-the-loop#pause-once-per-tool-call) 和[human-in-the-loop overview](/oss/javascript/concepts/human-in-the-loop)。

**2026 年 6 月 18 日**

## `langchain` v1.5.0

* **[Subagent streams](/oss/javascript/langchain/frontend/overview)**：`createAgent` v3 在 `run.subagents` 上运行公开工具分派的嵌套代理 (`createAgent({ name })`)，如键入的 `SubagentRunStream` 句柄，具有 `name`、`cause`，范围为 `messages` / `toolCalls`和`output`。 ([langchainjs#11062](https://github.com/langchain-ai/langchainjs/pull/11062))

**2026 年 3 月 24 日**

## `deepagents` v1.9.0-alpha.0

`deepagents` v1.9.0 的 Alpha 版本。

* **[Async subagents](/oss/javascript/deepagents/async-subagents)**：Deep Agents可以启动非阻塞后台任务，因此用户可以在子代理同时工作的同时继续与代理交互。子代理需要[LangSmith Deployment](/langsmith/deploy-overview)。* **[Backend](/oss/javascript/deepagents/backends) 协议 v2**：我们引入了新的 v2 后端协议 (`BackendProtocolV2`)，并对 Deep Agents 后端接口进行了向后兼容的更改。主要变化：
  * **结构化结果类型**：所有方法现在都返回结构化 `Result` 对象（例如，`ReadResult`、`LsResult`、`GrepResult`、`GlobResult`），并通过 `error` 字段进行一致的错误处理，而不是返回原始值或引发异常。
  * **多模式文件支持**：`read()` 返回带有 `.content` 字段的 `ReadResult`，而不是纯字符串。对于二进制文件（图像、PDF、音频、视频），完整的原始 `Uint8Array` 内容通过 `readRaw()` 返回，使代理能够在本地处理多模式文件。
  * **简化方法名称**：`lsInfo` -> `ls`、`grepRaw` -> `grep`、`globInfo` -> `glob`。
  * **向后兼容**：现有的 v1 后端可以使用 `adaptBackendProtocol` 适应 v2 接口。 v1 接口（`BackendProtocolV1`、`SandboxBackendProtocolV1`）已弃用，但为了兼容性而保留。

**2026 年 1 月 14 日**

## v1.1.0

### `@langchain/langgraph`

引入 **StateSchema** - 一种更干净、与库无关的方式来定义图形状态，可与任何 [Standard Schema](https://github.com/standard-schema/standard-schema) 兼容的验证库一起使用。

### 标准 JSON 模式支持LangGraph 现在支持[Standard JSON Schema](https://standardschema.dev/json-schema)，这是由 Zod 4、Valibot、ArkType 和其他模式库实现的开放规范。这意味着您可以使用您喜欢的验证库而无需锁定：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { z } from "zod"; // or valibot, arktype, etc.
import { StateSchema, ReducedValue, MessagesValue } from "@langchain/langgraph";

const AgentState = new StateSchema({
  messages: MessagesValue,
  currentStep: z.string(),
  count: z.number().default(0),
  history: new ReducedValue(
    z.array(z.string()).default(() => []),
    {
      inputSchema: z.string(),
      reducer: (current, next) => [...current, next],
    }
  ),
});

// Type-safe state and update types
type State = typeof AgentState.State;
type Update = typeof AgentState.Update;

const graph = new StateGraph(AgentState)
  .addNode("agent", (state) => ({ count: state.count + 1 }))
  .addEdge(START, "agent")
  .addEdge("agent", END)
  .compile();
```

### 新状态值原语

* **ReducedValue**：使用自定义缩减器定义字段以累积值。支持类型安全减速器输入的单独输入和输出模式。
* **UntrackedValue**：定义执行期间存在但从未设置检查点的瞬态状态 - 对于数据库连接、缓存或仅运行时配置有用。
* **MessagesValue**：使用标准消息缩减器预先构建的 `ReducedValue` 用于聊天消息。

### 类型助手导出

用于在图形生成器外部键入函数的新导出类型实用程序：

* `GraphNode<Schema, Nodes?, Config?>` - 具有完整推理的类型节点函数
* `ConditionalEdgeRouter<Schema, Nodes?>` - 类型条件边缘路由器

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
// Type standalone node functions
const myNode: GraphNode<typeof AgentState> = (state, config) => {
  return { count: state.count + 1 };
};

// Use schema type helpers directly
const processState = (state: typeof AgentState.State) => {
  console.log(state.count);
};
```

现有的 `Annotation` 和基于 zod 的 API 继续保持不变 - `StateSchema` 对于那些喜欢模式优先定义的人来说是一个额外的选项。

> [卡][Learn more about StateSchema](/oss/javascript/langgraph/graph-api#schema)
>
> 请参阅使用 StateSchema、ReducedValue 和 UntrackedValue 定义图形状态的完整文档。> [卡][Learn about type utilities](/oss/javascript/langgraph/graph-api#type-utilities)
>
> 使用 GraphNode 和 ConditionalEdgeRouter 在图形生成器之外键入函数。

**2025 年 12 月 12 日**

## v1.2.0

### `langchain`

* [Structured output](/oss/javascript/langchain/structured-output)：添加了使用`providerStrategy`进行结构化输出时手动设置`strict`模式的功能。

### `@langchain/openai`

* **新的提供商内置工具：** 支持由提供商在服务器端执行的文件搜索、网页搜索、代码解释器、图像生成、计算机使用、shell 和 MCP 连接器工具。请参阅 [Server-side tool use](/oss/javascript/langchain/tools#server-side-tool-use) 和 [OpenAI](/oss/javascript/integrations/chat/openai) 聊天集成。
* **内容审核：** `ChatOpenAI` 上的新 `moderateContent` 选项用于检测和处理不安全内容。
* 优选 GPT-5.2 Pro 模型的响应 API。

## v1.3.0

### `@langchain/anthropic`

* **新的提供商内置工具：** 支持提供商在服务器端执行的文本编辑器、Web 获取、计算机使用、工具搜索和 MCP 工具集工具。请参阅 [Server-side tool use](/oss/javascript/langchain/tools#server-side-tool-use) 和 [Anthropic](/oss/javascript/integrations/chat/anthropic) 聊天集成。
* 外露式 `ChatAnthropicInput` 型可提高类型安全性。

## v1.1.0

### `@langchain/ollama`

* **本机结构化输出：** 通过 `withStructuredOutput` 添加了对本机结构化输出的支持。
* 支持自定义`baseUrl`配置。

## v1.0.0

### `@langchain/community`* Jira 文档加载器更新为使用 v3 API。
* LanceDB：添加了`similaritySearch()`和`similaritySearchWithScore()`支持。
* Elasticsearch 混合搜索支持。
* 新`GoogleCalendarDeleteTool`。
* 针对 LlamaCppEmbeddings、PrismaVectorStore、IBM WatsonX 的各种错误修复以及安全性改进。

### 其他包

* **@langchain/xai：** 本机实时搜索支持。
* **@langchain/tavily:** 添加了 Tavily 的研究端点。
* **@langchain/mongodb:** 新的 MongoDB LLM 缓存。
* **@langchain/mcp-adapters:** 添加了 `onConnectionError` 选项。
* **@langchain/google-common:** `withStructuredOutput` 中的`jsonSchema` 方法支持。
* **@langchain/core:** 安全修复、美人鱼图中更好的子图嵌套、运行 ID 的 UUID7。

**2025 年 11 月 25 日**

## v1.1.0* [Model profiles](/oss/javascript/langchain/models#model-profiles)：聊天模型现在通过`.profile` getter 公开支持的特性和功能。这些数据来源于[models.dev](https://models.dev)，一个提供模型能力数据的开源项目。
* [Model retry middleware](/oss/javascript/langchain/middleware/built-in#model-retry)：新的中间件，用于通过可配置的指数退避自动重试失败的模型调用，从而提高代理可靠性。
* [Content moderation middleware](/oss/javascript/langchain/middleware/built-in#provider-specific-middleware)：OpenAI 内容审核中间件，用于检测和处理代理交互中的不安全内容。支持检查用户输入、模型输出和工具结果。
* [Summarization middleware](/oss/javascript/langchain/middleware/built-in#summarization)：更新为支持使用模型配置文件进行上下文感知摘要的灵活触发点。
* [Structured output](/oss/javascript/langchain/structured-output)：现在可以从模型配置文件推断`ProviderStrategy` 支持（本机结构化输出）。
* [⟦T159⟧ for ⟦T160⟧](/oss/javascript/langchain/middleware/custom#dynamic-prompt)：支持将`SystemMessage`实例直接传递给`createAgent`的`systemPrompt`参数，以及用于扩展系统消息的新`concat`方法。启用缓存控制和结构化内容块等高级功能。
* [Dynamic system prompt middleware](/oss/javascript/langchain/short-term-memory)：`dynamicSystemPromptMiddleware` 的返回值现在纯粹是累加的。当返回[⟦T166⟧](https://reference.langchain.com/javascript/langchain-core/messages/SystemMessage)或`string`时，它们会与现有的系统消息合并而不是替换它们，从而更容易组合多个修改提示的中间件。* **兼容性改进：** 修复了结构化输出和工具模式中 Zod v4 验证错误的错误处理，确保正确显示详细的错误消息。

**2025 年 10 月 20 日**

## v1.0.0

### `langchain`

* [Release notes](/oss/javascript/releases/langchain-v1)
* [Migration guide](/oss/javascript/migrate/langchain-v1)

### `langgraph`

* [Release notes](/oss/javascript/releases/langgraph-v1)
* [Migration guide](/oss/javascript/migrate/langgraph-v1)

如果您遇到任何问题或有反馈，请[open an issue](https://github.com/langchain-ai/docs/issues/new?template=01-langchain.yml)以便我们改进。要查看 v0.x 文档，[go to the archived content](https://github.com/langchain-ai/langchainjs/tree/v0.3/docs/core_docs/docs)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/releases/changelog.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。