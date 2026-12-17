<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Changelog | https://docs.langchain.com/oss/python/releases/changelog -->

# 变更日志

Python 包的更新和改进日志

**订阅**：我们的变更日志包括一个 [RSS feed](https://docs.langchain.com/oss/python/releases/changelog/rss.xml)，可以与 [Slack](https://slack.com/help/articles/218688467-Add-RSS-feeds-to-Slack)、[email](https://zapier.com/apps/email/integrations/rss/1441/send-new-rss-feed-entries-via-email)、Discord 机器人（如 [Readybot](https://readybot.io/) 或 [RSS Feeds to Discord Bot](https://rss.app/en/bots/rssfeeds-discord-bot)）以及其他订阅工具集成。

**2026 年 12 月 15 日**

## `langchain` v1.7.0

* **[PIIMiddleware output redaction before streaming](/oss/python/langchain/middleware/built-in#pii-detection)**：使用 `apply_to_output=True`，`PIIMiddleware` 在将模型回复写入状态或由 `stream()` 发出之前对其进行编辑。代币不再流动；回复作为一条消息到达。 Traces 和 `astream_events` v1/v2 仍然可以看到原始回复。早期版本在模型调用后编辑了代理状态，但保持 `stream()` 输出不变。
* **[Deprecated agent v3 event streaming hooks](/oss/python/migrate/event-streaming)**：`create_agent`和`AgentMiddleware.transformers`上的`transformers`参数已弃用，并将在2.0.0中删除。 `internal_call_metadata()` 和 `InternalCallTransformer` 已弃用，并将在 1.8.0 中删除。这些 API 仅适用于 `stream_events(version="v3")`，它本身已被弃用。使用`get_stream_writer()`写入自定义数据并使用`stream_mode="custom"`读取。
* **中间件跟踪输入性能**：当中间件跟踪策略省略输入 (`omit_payload`) 时，代理会跳过为跨度准备这些输入，从而减少中间件密集型代理的开销。

**2026 年 12 月 10 日**

## `langchain` v1.6.0* **[Tool search (beta)](/oss/python/langchain/middleware/built-in#tool-search)**：`ToolSearchMiddleware` 让代理按需发现工具，而不是预先发送每个工具模式。在客户端上使用关键字或嵌入搜索，或在支持的 Anthropic 和 OpenAI 型号上使用本机搜索。
* **[Selective model fallback](/oss/python/langchain/middleware/built-in#model-fallback)**：将`ModelFallbackMiddleware`中的`fallback_on`设置为异常类型或谓词。不匹配的异常会传播，而无需尝试其他模型。
* **[MCP timeouts and recovery](/oss/python/langchain/mcp/tools#errors)**：由 `MCPAdapter` 创建的客户端每个请求使用五分钟超时。工具调用超时和断开的连接以错误 `ToolMessage`s 的形式到达模型，而不是结束运行。

**2026 年 12 月 8 日**

## `langgraph` v1.3.0

* **需要 Python 3.11 或更高版本**：`langgraph` 1.3 删除了 Python 3.10 支持，匹配 `langchain-core` 1.8。在升级此包之前先升级 Python。 ([#9977](https://github.com/langchain-ai/langgraph/pull/9977))
* **无id输入消息的稳定id**：当`configurable["run_id"]`是UUID时，没有id（或`""`）的根图输入消息将获得从运行id、通道和索引派生的确定性`uuid5`。服务器无需读取检查点即可找到这些消息。配置中的跟踪`run_id`未使用。如果没有 UUID `configurable["run_id"]`，或者当派生 id 已在线程上时，id 保持随机状态。 ([#9991](https://github.com/langchain-ai/langgraph/pull/9991))

**2026 年 11 月 11 日**

## `langchain` v1.5.0LangChain 1.5 添加了决策模型和决策驱动中间件。本条目还重点介绍了自 LangChain 1.4.0 以来核心和集成包的最新改进。

* **需要 Python 3.11 或更高版本**：`langchain` 1.5 和 `langchain-core` 1.8 删除 Python 3.10 支持。在升级这些包之前先升级 Python。
* **决策 API**：`langchain_core.decisions` 引入了 `BaseDecisionModel`，用于有关文本、消息和结构化状态的类型化概率答案。问题支持二元判断 (`Noul`)、分类选择 (`Choice`)、序数分数 (`Score`) 和边界框 (`Box`)。 ([langchain#41765](https://github.com/langchain-ai/langchain/pull/41765))
* **决策驱动的中间件（测试版）**：`ModelRouterMiddleware` 根据您配置的选择和指令为每次运行选择一个模型。 `AutoModeMiddleware` 对配置的工具调用进行分类，并阻止那些它认为有风险的调用。这些中间件的版本之前已在 `langchain-typesafe` 中发布。他们现在需要通过 `classifier=` 建立一个明确的决策模型。 ([langchain#41766](https://github.com/langchain-ai/langchain/pull/41766))
* **TypeSafe 0.1**：`TypeSafeClassifier` 实现决策 API 并添加图像输入和 `Box` 答案。不推荐使用其实验性中间件导入：将 `langchain.agents.middleware` 与 `classifier=TypeSafeClassifier()` 一起使用。有关使用和迁移详细信息，请参阅[TypeSafe integration guide](/oss/python/integrations/providers/typesafe)。* **一致的拒绝处理**：OpenAI 和 Anthropic 拒绝使用标准 `refusal` 内容块。参见[Handle a model refusal](/oss/python/langchain/models#handle-a-model-refusal)。
* **摘要改进**：`SummarizationMiddleware`接受单独的模型或通过`summarizer=`自定义可调用。
* **对话中更新**：支持的型号接受 [Anthropic system and tool updates](/oss/python/integrations/chat/anthropic#mid-conversation-system-messages)、[OpenAI Responses tool additions](/oss/python/integrations/chat/openai#add-tools-mid-conversation) 和 [OpenAI reasoning-effort changes](/oss/python/integrations/chat/openai#changing-reasoning-effort-mid-conversation)，无需重新启动对话。

**2026 年 10 月 22 日**

## `langchain-core` v1.7.0

在 [event streaming](/oss/python/langchain/event-streaming) 中，工具调用参数现在作为 `tool-call-delta` 事件进行流式传输。每个事件仅携带参数的新部分，就像 `text-delta` 对于文本所做的那样。早期版本发送了 `block-delta` 事件，重复了迄今为止的所有参数。

### 在服务器之前升级客户端

早于以下版本的客户端不处理`tool-call-delta`。例如，早期版本的 `@langchain/react` 可以停止更新 `useMessages` 视图。 [Agent Server](/langsmith/agent-server) 不变地传递事件，因此服务器上的 `langchain-core` 版本决定客户端接收哪些事件。

1. 升级每个读取流的客户端：
   * 在 JavaScript 中，将 `@langchain/react`、`@langchain/vue`、`@langchain/svelte` 或 `@langchain/angular` 升级到 1.2.6 或更高版本。
   * 在Python中，将`langchain-core`升级到1.6.13或更高版本。 `langgraph-sdk` 使用它来读取流。
2. 将服务器上的`langchain-core`升级到1.7.0或更高版本，以及`langchain` 1.4.7或更高版本。`langchain` 和 `deepagents` 接受任何 `langchain-core` 1.x，因此升级任一版本都可以引入 1.7.0。要阻止服务器直到升级每个客户端，请固定`langchain-core<1.7.0`。

### 重大变更

从 `langchain-core` 1.6.13 开始，迭代 `message.tool_calls` 仅生成每个工具调用参数的新部分，以及调用的 `id` 和 `name`。早期版本给出了迄今为止的所有论点。调用的块连接到其完整参数中，并且 `message.tool_calls.get()` 仍然返回已解析的工具调用。

**2026 年 10 月 14 日**

## `langchain` v1.4.6

`HumanInTheLoopMiddleware` 现在可以在每次工具调用时暂停一次。设置`interrupt_mode="per_call"`，每个门控调用都会引发自己的中断，您可以通过中断 ID 应答该中断。批处理模式仍然是默认的。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
HumanInTheLoopMiddleware(interrupt_on={...}, interrupt_mode="per_call")
```

### 特点

* **键入答案**：每个中断都带有一个`response_schema`，列出调用允许的决策，因此客户端可以从模式构建其形式。参见[Read the response schema](/oss/python/langchain/human-in-the-loop#read-the-response-schema)。
* **保存前检查**：LangGraph在保存之前拒绝无效答案，因此您可以更正它并再次回答相同的中断。参见[Correct an invalid answer](/oss/python/langchain/human-in-the-loop#correct-an-invalid-answer)。
* **编辑保留在被调用的工具上**：`edit`无法切换工具，并且其参数会根据工具自己的架构进行检查。对新代理使用每次呼叫模式。 LangChain 计划在下一个主要版本中将其设为默认值。请参阅 [Pause once per tool call](/oss/python/langchain/human-in-the-loop#pause-once-per-tool-call) 和 [human-in-the-loop overview](/oss/python/concepts/human-in-the-loop)。

**2026 年 9 月 1 日**

## `langchain` v1.4.0

MCP 支持现在在 `langchain.mcp` 命名空间中的 LangChain 内提供，构建于 [FastMCP](https://gofastmcp.com) 之上。它取代了独立的 `langchain-mcp-adapters` 包。使用 `mcp` 额外安装：

```bash pip theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pip install "langchain[mcp]"
```

```bash uv theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
uv add "langchain[mcp]"
```

> [!注意]
>
> `langchain.mcp` 命名空间处于测试阶段。从它导入会产生 `LangChainBetaWarning`。

### 特点

* **一个适配器，任何传输**：`MCPAdapter`从其目标推断传输——URL、stdio上的本地脚本、进程内服务器、[multiple servers](/oss/python/langchain/mcp/connections#multiple-servers)的`MCPConfig`字典或预构建的`fastmcp.Client`。 `await adapter.list_tools()` 返回为 `create_agent` 准备的 LangChain 工具。请参阅[MCP overview](/oss/python/langchain/mcp)。
* **中断驱动的启发**：当服务器在调用中请求输入时，`MCPAdapter` 将问题显示为 LangGraph `interrupt()`，因此人类会回答并继续运行。参见[Elicitation](/oss/python/langchain/mcp/tools#elicitation)。
* **通过 FastMCP 进行身份验证**：不记名令牌、具有动态客户端注册的完整 OAuth 2.1 或任何 `httpx.Auth`，包括部署中的 [per-user authentication](/oss/python/langchain/mcp/auth#per-user-authentication)。参见[Authentication](/oss/python/langchain/mcp/auth)。
* **更丰富的工具元数据**：每个工具在其元数据的 `mcp` 命名空间下都带有其 MCP 出处，包括诸如 `destructive_hint` 代表 [gating destructive tools behind approval](/oss/python/langchain/mcp/tools#human-in-the-loop) 的注释。参见[Tool metadata](/oss/python/langchain/mcp/tools#tool-metadata)。

### 迁移从`langchain-mcp-adapters`搬来？ `MultiServerMCPClient` 已被 `MCPAdapter` 取代，并且多个功能已更改或删除。请参阅[migration guide](/oss/python/migrate/langchain-mcp-adapters)。

**2026 年 7 月 24 日**

## `deepagents` v0.7.0

默认情况下，更精简、更可配置的线束。在默认代理轮流中，输入令牌下降 **65%** (5,395 → 1,895)，根据我们的 [revamped evaluation suite](https://www.langchain.com/blog/how-we-benchmark-deep-agents) 进行验证，没有质量回归。

### 优化

* **默认情况下的精益提示**：编写的基本提示以空内容开头，并且工具使用散文已删除重复的工具模式。与默认代理的工具模式隔离，总描述标记下降 **43%** (4,005 → 2,302)；结合空基本提示和选择加入待办事项，默认代理回合的输入令牌下降 **65%** (5,395 → 1,895)。工具行为未改变。 ([#4859](https://github.com/langchain-ai/deepagents/pull/4859)、[#4979](https://github.com/langchain-ai/deepagents/pull/4979)、[#5009](https://github.com/langchain-ai/deepagents/pull/5009))

### 特点* **[Override a default middleware instance](/oss/python/deepagents/customization#middleware)**：`.name` 与内置函数匹配的 `middleware=`（或子代理 `middleware`）实例现在会就地替换默认值，而不是在重复时出错。例如，传递您自己的 `SummarizationMiddleware(...)` 来更改令牌触发器或摘要模型，而无需禁用内置默认值。 ([#4251](https://github.com/langchain-ai/deepagents/pull/4251))
* **文件系统工具**：新的[⟦T109⟧](/oss/python/deepagents/tools#built-in-harness-tools)工具删除文件或递归删除目录（[#3659](https://github.com/langchain-ai/deepagents/pull/3659)，[#3851](https://github.com/langchain-ai/deepagents/pull/3851)）； `write_file` 现在覆盖现有文件而不是出错 ([#4109](https://github.com/langchain-ai/deepagents/pull/4109))； `FilesystemMiddleware` 接受 [tool allowlist](/oss/python/deepagents/overview#virtual-filesystem-access) 以仅公开选定的内置工具（[#4325](https://github.com/langchain-ai/deepagents/pull/4325)、[#4698](https://github.com/langchain-ai/deepagents/pull/4698)）；并且读取和搜索针对开放模型进行了调整 - 分页`read_file`报告总行和剩余行以及下一个`offset`（[#4540](https://github.com/langchain-ai/deepagents/pull/4540)），`grep`/`glob`返回带有`truncated`标志的部分结果，而不是挂在大树上（[#4063](https://github.com/langchain-ai/deepagents/pull/4063)），并且`grep` 通过流式输出和可选上下文行（[#4570](https://github.com/langchain-ai/deepagents/pull/4570)、[#4706](https://github.com/langchain-ai/deepagents/pull/4706)）获得 1,000 场比赛上限。
* **更多提示缓存支持**：通过 `deepagents[aws]` 额外 ([#4108](https://github.com/langchain-ai/deepagents/issues/4108)) 进行基岩提示缓存，以及自动 Fireworks 提示缓存会话亲和性 ([#4598](https://github.com/langchain-ai/deepagents/pull/4598))。
* **NVIDIA 支持**：内置 Nemotron 3 Ultra 线束配置文件以及 NIM 应用程序来源归属。 （[#4192](https://github.com/langchain-ai/deepagents/pull/4192)、[#4455](https://github.com/langchain-ai/deepagents/pull/4455)）

### 重大变更* **规划待办事项是可选的**：默认情况下，`create_deep_agent`不再包含`TodoListMiddleware`，因此`write_todos`工具、`todos`状态通道和待办事项规划提示将不存在，除非使用`middleware=[TodoListMiddleware()]`恢复。 （OpenAI Codex 线束配置文件仍会自动选择加入。）([#4929](https://github.com/langchain-ai/deepagents/pull/4929))
* **删除后端兼容性垫片**：传递具体的 `BackendProtocol` 实例而不是工厂，使用显式 `namespace` 配置 `StoreBackend`，并使用当前的 `ls` / `glob` / `grep` / `ReadResult` API。删除的符号包括 `BackendFactory`、`BACKEND_TYPES`、`FileFormat` 和 `Unset`。新文件存储字符串`FileData.content`；较旧的 `list[str]` 内容保持可读并在下次写入时进行转换。 ([#4541](https://github.com/langchain-ai/deepagents/pull/4541))
* **输出格式更改**：空 `ls` / `glob` 输出现在为 `No files found` 而不是 `[]`，并且 `read_file` 不再呈现固定宽度的 `cat -n` 样式装订线 — 更新原始工具输出的任何解析器。 ([#4561](https://github.com/langchain-ai/deepagents/pull/4561))

将以下提示复制到您的 AI 编码助手中，以迁移这些重大更改的代码库：

将 deepagents 代码库从 v0.6.x 迁移到 v0.7。

将此代码库从 `deepagents` v0.6.x 迁移到 v0.7 以考虑以下重大更改：1. `create_deep_agent`不再默认包含`TodoListMiddleware`。如果此代码库依赖于`write_todos`工具、`todos`状态通道或待办事项计划提示，请通过从`langchain.agents.middleware`（不是`deepagents`）导入`TodoListMiddleware`并将其传递给`create_deep_agent`来恢复它：

   ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   from langchain.agents.middleware import TodoListMiddleware
   from deepagents import create_deep_agent

   agent = create_deep_agent(middleware=[TodoListMiddleware()])
   ```

2. 后端兼容性垫片已删除：`BackendFactory`、`BACKEND_TYPES`、`FileFormat` 和 `Unset` 不再存在。用具体的 `BackendProtocol` 实例替换任何后端工厂，并向每个 `StoreBackend` 配置添加显式 `namespace`：

   ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   from deepagents import create_deep_agent
   from deepagents.backends import StoreBackend

   # Before (v0.6.x): factory callable, and StoreBackend with no explicit namespace
   agent = create_deep_agent(backend=lambda rt: StoreBackend())  # [!code --]

   # After (v0.7): concrete backend instance with an explicit namespace
   agent = create_deep_agent(backend=StoreBackend(namespace=lambda rt: (rt.server_info.user.identity,)))  # [!code ++]
   ```

   还更新调用以使用当前的 `ls`、`glob`、`grep` 和 `ReadResult` API。

3. 工具输出格式已更改：空的`ls` / `glob` 输出现在是字符串`No files found`，而不是`[]`，并且`read_file`不再渲染固定宽度的`cat -n`样式行号装订线。更新解析这些工具输出的任何代码。

在代码库中搜索已删除符号的用法以及依赖于旧输出格式的解析逻辑，应用必要的更改，并标记任何需要手动检查的内容。

**2026 年 5 月 12 日**

## `deepagents` v0.6.0* **[⟦T170⟧](/oss/python/deepagents/interpreters)**：（实验性）`deepagents` 现在支持通过作用域 QuickJS 运行时执行代码和编程工具调用。
* 支持`stream_events` / `astream_events` 中的`version="v3"`。详情请参阅[event streaming](/oss/python/deepagents/event-streaming)指南。
* **[⟦T175⟧](/oss/python/langgraph/pregel#deltachannel)（测试版）** ([blog](https://www.langchain.com/blog/delta-channels-evolving-agent-runtime))：Deep Agents​​ 现在使用 `DeltaChannel` 作为消息历史记录和代理文件。不是将完整的累积值重新序列化到每个检查点中，而是仅存储在每个步骤中写入的增量增量 - 随着线程变长，检查点大小保持较小。

> [!警告]
>
> **线程持久化后，不支持从 v0.6.0 回滚。** Deep Agents v0.6.0 将持久化消息历史记录和代理文件更改为 `DeltaChannel`，它以早期版本无法读取的新格式写入检查点。降级到早期的Deep Agents版本会将这些通道切换回非增量通道，使现有的增量检查点无法读取并导致状态重建不完整或不正确。如果需要回滚，请在降级之前使用[delta-channel-dump recovery script](https://github.com/langchain-ai/langgraph/tree/main/examples/delta-channel-dump)迁移受影响的线程，或丢弃它们。更一般地说，避免在增量和非增量表示之间切换持久通道。参见[Version compatibility and channel changes](/oss/python/langgraph/pregel#version-compatibility-and-rollbacks)。* **[Harness profiles](/oss/python/deepagents/profiles)**：注册每个提供商或每个模型的配置包 (`HarnessProfile`)，当选择模型时，`create_deep_agent` 自动应用 - 系统提示调整、工具覆盖、中间件更改和子代理默认值 - 无需修改调用站点。
* **[⟦T180⟧](/oss/python/deepagents/backends#contexthubbackend)** ([blog](https://www.langchain.com/blog/introducing-context-hub))：由 LangSmith Hub 支持的新文件系统后端。代理文件（技能、记忆和其他持久上下文）存储为 Hub 提交，为您提供每次写入的版本历史记录和 LangSmith 原生持久性，而无需配置单独的 LangGraph 存储。

**2026 年 5 月 12 日**

## `langchain` v1.3.0

此版本在 `stream_events` / `astream_events` 中为 `langchain` 代理添加了对 `version="v3"` 的支持。详情请参阅[event streaming](/oss/python/langchain/event-streaming)指南。

**2026 年 5 月 12 日**

## `langgraph` v1.2.0

此版本增加了对节点执行的更细粒度的控制（超时、错误恢复和正常关闭）、一种可减少长时间运行线程的检查点开销的新通道类型，以及具有类型化、每通道投影的新的以内容块为中心的流 API (v3)。* **[⟦T187⟧](/oss/python/langgraph/pregel#deltachannel)（测试版）**：一种新的通道类型，仅存储每一步的增量增量，而不是重新序列化完整的累积值。对于随着时间的推移而变大的通道最有用，例如长时间运行的线程中的消息列表。使用`snapshot_frequency=K`每K步写入一个完整快照并限制读取延迟。

* **[Per-node timeouts](/oss/python/langgraph/fault-tolerance#timeouts)**：将 `timeout=` 传递给 [⟦T190⟧](https://reference.langchain.com/python/langgraph/graph/state/StateGraph/add_node) 以限制单次尝试可以运行的时间。设置硬挂钟限制 (`run_timeout`)、进度重置的空闲限制 (`idle_timeout`)，或通过 [⟦T193⟧](https://reference.langchain.com/python/langgraph/types/TimeoutPolicy) 设置两者。当限制触发时，LangGraph提高[⟦T194⟧](https://reference.langchain.com/python/langgraph/errors/NodeTimeoutError)，清除该尝试的写入，并交给重试策略。仅限异步节点。

* **[Node-level error handlers](/oss/python/langgraph/fault-tolerance#error-handling)**：将 `error_handler=` 传递给 [⟦T196⟧](https://reference.langchain.com/python/langgraph/graph/state/StateGraph/add_node) 以在所有重试次数耗尽后运行恢复功能。处理程序接收类型化的 [⟦T197⟧](https://reference.langchain.com/python/langgraph/errors/NodeError) 并可以返回 [⟦T198⟧](https://reference.langchain.com/python/langgraph/types/Command) 来更新状态并路由到不同的节点，这对于 Saga/补偿模式很有用。

* **[Graceful shutdown](/oss/python/langgraph/fault-tolerance#graceful-shutdown)**：当前超级步完成后，协同停止正在进行的运行，并保存可恢复的检查点。创建一个[⟦T199⟧](https://reference.langchain.com/python/langgraph/runtime/RunControl)并从任何线程调用`request_drain()`；运行会引发`GraphDrained`，并且可以稍后使用相同的配置恢复。* **新的事件流 API（测试版）**：将 `version="v3"` 传递到 `stream_events()` / `astream_events()`，以实现以内容块为中心的协议，具有类型化、每通道投影（`run.values`、`run.messages`、`run.lifecycle`、`run.subgraphs`）以及选择加入用于更新、自定义事件、检查点、任务和调试的转换器。每次 LLM 调用，`run.messages` 都会生成一个 `ChatModelStream`，其中包含用于文本、推理、工具调用和使用的类型化子投影。 `version="v1"` 和 `version="v2"` 不变。

超时和错误处理程序仅适用于 Python；重试策略在 Python 和 TypeScript 中继续有效。

**2026 年 4 月 7 日**

## `deepagents` v0.5.0

* **[Async subagents](/oss/python/deepagents/async-subagents)**：Deep Agents可以启动非阻塞后台任务，因此用户可以在子代理同时工作的同时继续与代理交互。子代理需要[LangSmith Deployment](/langsmith/deploy-overview)。

* **多模式支持**：除了图像之外，`read_file` 工具现在还支持 PDF、音频和视频文件。

* **后端更改**：我们对 Deep Agents [backend protocol](https://github.com/langchain-ai/deepagents/blob/main/libs/deepagents/deepagents/backends/protocol.py) 进行了向后兼容的更改：
  * 更新了[State and Store backends](/oss/python/deepagents/backends)中存储的文件格式以支持二进制文件。
  * 改进了从后端到工具的错误传播。
  * 您现在可以直接实例化`StateBackend()`和`StoreBackend()`。不推荐使用工厂指定（例如，`backend=(lambda rt: StateBackend(rt))`）。* **Anthropic 提示缓存改进**：我们进行了一些改进，以提高 Anthropic 型号的提示缓存性能。

**2026 年 3 月 10 日**

## `langgraph` v1.1.0

* **类型安全流 (`version="v2"`)**：将 `version="v2"` 传递到 `stream()` / `astream()`，以实现统一的 `StreamPart` 输出，每个块上都有 `type`、`ns` 和 `data` 键。每种模式都有自己的`TypedDict`，均可从`langgraph.types`导入。参见[streaming docs](/oss/python/langgraph/streaming#stream-output-format-v2)。

* **类型安全调用 (`version="v2"`)**：将 `version="v2"` 传递给 `invoke()` / `ainvoke()` 以获取具有 `.value` 和 `.interrupts` 属性的 `GraphOutput` 对象。参见[invoke docs](/oss/python/langgraph/streaming#v2-invoke-format)。

* **Pydantic 和数据类强制**：使用 `version="v2"`、`invoke()` 和 `values` 模式流输出会自动强制为您声明的 Pydantic 模型或数据类类型。

* **修复了带有中断和子图的时间旅行**：重播不再重用过时的 `RESUME` 值，并且子图正确恢复父级历史状态的检查点。

* **完全向后兼容**：`version="v2"` 是可选的。 `GraphOutput` 支持已弃用的字典式访问以进行逐步迁移。

**2026 年 2 月 10 日**

## `deepagents` v0.4.0* 可插拔沙箱的新集成包：[⟦T243⟧](https://pypi.org/project/langchain-modal/)、[⟦T244⟧](https://pypi.org/project/langchain-daytona/) 和 [⟦T245⟧](https://pypi.org/project/langchain-runloop/)。请参阅 [sandboxes guide](/oss/python/deepagents/sandboxes) 和示例 [data analysis tutorial](/oss/python/deepagents/data-analysis)。
* [conversation history summarization](/oss/python/deepagents/context-engineering#summarization) 的更改：
  * 汇总现在通过 `wrap_model_call` 事件在模型节点中进行。因此，我们在图形状态中保留完整的消息历史记录。
  * 更准确的令牌计数。
  * 如果聊天模型引发[⟦T247⟧](https://reference.langchain.com/python/langchain-core/exceptions/ContextOverflowError)（在`langchain-core`中定义），现在将自动触发摘要。目前`langchain-anthropic`和`langchain-openai`支持此功能。
* 我们现在默认使用前缀为 `"openai:"` 的模型字符串的响应 API。
  > [accordion] 使用 Responses API 禁用数据保留
  >
  > ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
  > from langchain.chat_models import init_chat_model
  >
  > agent = create_deep_agent(
  >     model=init_chat_model(
  >         "openai:...",
  >         use_responses_api=True,
  >         store=False,
  >         include=["reasoning.encrypted_content"],
  >     )
  > )
  > ```

**2025 年 12 月 15 日**

## `langchain` v1.2.0

* [⟦T253⟧](/oss/python/langchain/agents)：通过 [tools](/oss/python/langchain/tools) 上的新 [⟦T254⟧](https://reference.langchain.com/python/langchain/tools) 属性简化了对特定于提供商的工具参数和定义的支持。示例：
  * 特定于提供商的配置，例如 Anthropic 的 [programmatic tool calling](/oss/python/integrations/chat/anthropic#programmatic-tool-calling) 和 [tool search](/oss/python/integrations/chat/anthropic#tool-search)。
  * 在客户端执行的内置工具，由 [Anthropic](/oss/python/integrations/chat/anthropic#built-in-tools)、[OpenAI](/oss/python/integrations/chat/openai#responses-api) 和其他提供商支持。
* 支持代理 `response_format` 中严格的模式遵守（请参阅 [⟦T256⟧](/oss/python/langchain/structured-output#provider-strategy) 文档）。

**2025 年 12 月 8 日**

## `langchain-google-genai` v4.0.0我们重新编写了 Google GenAI 集成，以使用 Google 的综合 Generative AI SDK，该 SDK 提供了在同一界面下访问 Gemini API 和 Gemini Enterprise Agent Platform 的权限。这包括最小的重大更改以及 `langchain-google-vertexai` 中已弃用的软件包。

详情请参阅完整的[release notes and migration guide](https://github.com/langchain-ai/langchain-google/discussions/1422)。

**2025 年 11 月 25 日**

## `langchain` v1.1.0

* [Model profiles](/oss/python/langchain/models#model-profiles)：聊天模型现在通过 `.profile` 属性公开支持的特性和功能。这些数据来源于[models.dev](https://models.dev)，一个提供模型能力数据的开源项目。
* [Summarization middleware](/oss/python/langchain/middleware/built-in#summarization)：更新为支持使用模型配置文件进行上下文感知摘要的灵活触发点。
* [Structured output](/oss/python/langchain/structured-output)：现在可以从模型配置文件推断`ProviderStrategy` 支持（本机结构化输出）。
* [⟦T262⟧ for ⟦T263⟧](/oss/python/langchain/middleware/custom#dynamic-prompt)：支持将`SystemMessage`实例直接传递给`create_agent`的`system_prompt`参数，从而启用缓存控制和结构化内容块等高级功能。
* [Model retry middleware](/oss/python/langchain/middleware/built-in#model-retry)：新的中间件，用于通过可配置的指数退避自动重试失败的模型调用。
* [Content moderation middleware](/oss/python/integrations/middleware/openai#content-moderation)：OpenAI 内容审核中间件，用于检测和处理代理交互中的不安全内容。支持检查用户输入、模型输出和工具结果。**2025 年 10 月 20 日**

## v1.0.0

### `langchain`

* [Release notes](/oss/python/releases/langchain-v1)
* [Migration guide](/oss/python/migrate/langchain-v1)

### `langgraph`

* [Release notes](/oss/python/releases/langgraph-v1)
* [Migration guide](/oss/python/migrate/langgraph-v1)

如果您遇到任何问题或有反馈，请[open an issue](https://github.com/langchain-ai/docs/issues/new?template=01-langchain.yml)以便我们改进。要查看 v0.x 文档，[go to the archived content](https://github.com/langchain-ai/langchain/tree/v0.3/docs/docs) 和 [API reference](https://reference.langchain.com/v0.3/python/)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/releases/changelog.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。