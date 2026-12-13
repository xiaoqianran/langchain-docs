<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Move from event streaming to stream() | https://docs.langchain.com/oss/python/migrate/event-streaming -->

# 从事件流转移到stream()

将事件流、stream_events 和 astream_events 替换为 v3 版本，并将 SDK 的 client.threads.stream 替换为 stream() 和流模式。

使用流模式将代码从事件流移动到stream()。

将此代码库从事件流（`stream_events()`和`astream_events()`以及`version="v3"`）移动到具有流模式的`stream()`和`astream()`以及`version="v2"`（`tools`流模式需要`langgraph>=1.2.25`）。

在[https://docs.langchain.com/oss/python/migrate/event-streaming.md](https://docs.langchain.com/oss/python/migrate/event-streaming.md)获取并阅读完整指南作为事实来源。

主要变化：1. `stream.values`和`stream.output`：`stream(inputs, stream_mode="values", version="v2")`。每个部分的`data`是完整状态，最后一部分是最终状态。
2. `stream.messages` 和`message.text`：`stream_mode="messages"`，然后`token, metadata = part["data"]`。仅保留 `AIMessageChunk` 令牌，因为此模式还会生成每个工具的 `ToolMessage`。阅读`token.text`。对于`message.reasoning`，请阅读`token.content_blocks`中的`reasoning`块。对于`message.tool_calls`，请阅读`token.tool_call_chunks`。对于`message.usage`，请阅读`token.usage_metadata`。
3. 聊天模型的`stream_events(messages, version="v3")`、`.text`、`.output`：`model.stream(messages)`。阅读`chunk.text`，并将各个块添加在一起以获得完整的消息。
4. `stream.output`、`stream.interrupted` 和 `stream.interrupts`：`invoke(inputs, config, version="v2")` 返回带有 `.value` 和 `.interrupts` 的 `GraphOutput`。在同一线程上使用 `Command(resume=...)` 继续。当流式传输`values`时，待处理的中断位于`part["interrupts"]`中。
5. `stream.tool_calls` 和 `stream.interleave("messages", "tool_calls")`：`stream_mode=["messages", "tools"]`，在 `part["type"]` 上分支的一个循环。 `tools` 部件包含 `tool-started` (`tool_name`、`input`)、`tool-output-delta` (`delta`)、`tool-finished` (`output`) 和 `tool-error` (`message`) 事件，每个事件都有一个`tool_call_id`。
6. `stream.subagents`和`stream.subgraphs`：添加`subgraphs=True`。子代理的零件在 `part["ns"]` 中有一个 `tools:` 段。其 `messages` 元数据在 `lc_agent_name` 中保存子代理名称，对于 Deep Agents，在 `lc_subagent_tool_call_id` 中保存`task` 工具调用的 ID。
7. 流转换器（`transformers=`、`AgentMiddleware.transformers`、`StreamTransformer`、`StreamChannel`）和`stream.extensions`：使用`get_stream_writer()`将数据写入生成数据的工具、节点或中间件挂钩中，并使用`stream_mode="custom"`读取数据。8. 迭代协议事件的运行对象：传递流模式列表。每个部分都有`type`、`ns`、`data`。
9. `astream_events(..., version="v3")`：`astream(..., version="v2")` 与 `async for`。
10. SDK的`client.threads.stream(...)`：`client.runs.stream(thread_id, assistant_id, input=..., stream_mode=[...])`。使用 `"messages-tuple"` 表示消息并跳过其 `tool` 消息，使用 `"values"` 表示状态和中断（`__interrupt__` 键），`stream_subgraphs=True` 表示子图，以及 `command={"resume": ...}` 应答中断。部署的 `tools` 事件为 `on_tool_start`、`on_tool_event`、`on_tool_end` 和 `on_tool_error`，每个事件都有 `toolCallId` 和 `name`。使用 `client.runs.join_stream(thread_id, run_id)` 重新加入跑步。使用 `client.threads.join_stream(thread_id)` 跟踪线程上的每次运行。

在代码库中搜索 `stream_events(`、`astream_events(`、`version="v3"`、`.interleave(`、`.subagents`、`.subgraphs`、`.tool_calls`、`.extensions`、`StreamTransformer`、 `StreamChannel`、`transformers=` 和 `threads.stream(`，然后应用更改。标记依赖于`PIIMiddleware`编辑流输出的代码，以及无法自动迁移的任何其他内容。事件流、`stream_events()` 和 `astream_events()` 以及 `version="v3"` 已弃用，未来版本将删除它。这包括它返回的运行对象，以及诸如 `stream.values`、`stream.messages`、`stream.tool_calls`、`stream.subagents`、`stream.interleave()` 和 `stream.output` 等投影以及流转换器。在流模式下使用 `stream()` 和 `astream()` 或聊天模型的 `stream()` 的代码在事件流被删除后仍可继续工作。这些 API 还获得了流修复和新的流模式，例如 `tools` 对应 [tool progress](#stream-tool-calls)。本指南将每个事件流 API 映射到 LangGraph 图表、LangChain 代理和 Deep Agents 中的替代项。有关流模式的工作原理，请参阅[Streaming](/oss/python/langgraph/streaming)。有关迁移时已弃用的 API 的完整参考，请参阅 [See also](#see-also) 下的事件流页面。

## 阅读`stream()`的部分内容

对于 `version="v2"`，`stream()` 每个事件生成一个零件。每个部分都是一个带有`type`（流模式）、`ns`（命名空间，根图为空）和`data`的字典。事件流为每种数据提供了自己的投影。使用 `stream()`，请求您需要的流模式，并在一个循环中在 `part["type"]` 上分支。完整格式请参见[Stream output format](/oss/python/langgraph/streaming#stream-output-format-v2)。本页上的示例假设使用 [⟦T146⟧](https://reference.langchain.com/python/langchain/agents/factory/create_agent) 或 [⟦T147⟧](https://reference.langchain.com/python/deepagents/graph/create_deep_agent) 构建`agent`、聊天`model`、带有检查点的已编译`graph`，以及`inputs`（例如`{"messages": [{"role": "user", "content": "..."}]}`）。

|事件流 | `stream()` |
| - | - |
| `stream.values` | `stream_mode="values"` |
| `stream.output` |最后一个`values`部分，或者来自`invoke(..., version="v2")`的`.value`|
| `stream.messages`、`message.text` | `stream_mode="messages"`、`token.text` |
|聊天模特的`stream_events(..., version="v3")` | `model.stream()` |
| `stream.interrupted`、`stream.interrupts` | `invoke(..., version="v2")` 上的 `.interrupts`，或 `values` 零件上的 `part["interrupts"]` |
| `stream.tool_calls`、`stream.interleave(...)` | `stream_mode=["messages", "tools"]` |
| `stream.subagents`、`stream.subgraphs` | `subgraphs=True` 和 `part["ns"]` |
| `transformers=`、`stream.extensions` | `get_stream_writer()` 和 `stream_mode="custom"` |
|迭代运行对象 |流模式列表 |
| `astream_events(..., version="v3")` | `astream(..., version="v2")` |
| SDK 的`client.threads.stream` | `client.runs.stream` |

## 流状态

之前：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
stream = agent.stream_events(inputs, version="v3")
for snapshot in stream.values:
    print(snapshot["messages"][-1].text)
final_state = stream.output
```

之后：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
final_state = None
for part in agent.stream(inputs, stream_mode="values", version="v2"):
    final_state = part["data"]
    print(final_state["messages"][-1].text)
```

每个`values`部分在一个步骤后保持完整状态，因此最后一个部分是最终状态。当你只需要最终状态时，调用`invoke(inputs, version="v2")`并读取`.value`。

## 流消息

之前：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
stream = agent.stream_events(inputs, version="v3")
for message in stream.messages:
    for delta in message.text:
        print(delta, end="", flush=True)
```

之后：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.messages import AIMessageChunk

for part in agent.stream(inputs, stream_mode="messages", version="v2"):
    token, metadata = part["data"]
    if isinstance(token, AIMessageChunk):
        print(token.text, end="", flush=True)
```

`messages` 流模式为每个模型调用的每个块生成一个 `(token, metadata)` 对。它还会生成每个工具返回的 `ToolMessage`，而 `stream.messages` 则省略，因此该示例仅保留 `AIMessageChunk` 标记。来自一个模型调用的块共享一个`id`，最后一个模型调用具有`chunk_position="last"`。消息流的其他部分映射到每个令牌上的字段：

* **`message.reasoning`**：`token.content_blocks`中的`reasoning`块。参见[Standard content blocks](/oss/python/langchain/messages#standard-content-blocks)。
* **`message.tool_calls`**：`token.tool_call_chunks`。
* **`message.usage`**：`token.usage_metadata`。
* **`message.output`**：一次调用的块（`full = token if full is None else full + token`）的总和，或`values`或`updates`流模式下的完成消息。

`metadata["langgraph_node"]` 命名进行模型调用的节点。有关更多信息，请参阅[LLM tokens](/oss/python/langgraph/streaming#llm-tokens)。

## 来自聊天模型的流

之前：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
stream = model.stream_events(messages, version="v3")
for delta in stream.text:
    print(delta, end="", flush=True)
message = stream.output
```

之后：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
full = None
for chunk in model.stream(messages):
    print(chunk.text, end="", flush=True)
    full = chunk if full is None else full + chunk
```

将块添加在一起会将它们合并为一个包含全文、工具调用和用法的 `AIMessageChunk`，以代替 `stream.output`。阅读`chunk.content_blocks`中`reasoning`块的推理。有关更多信息，请参阅[Stream](/oss/python/langchain/models#stream)。

## 处理中断和输出

之前：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langgraph.types import Command

config = {"configurable": {"thread_id": "1"}}

stream = graph.stream_events(inputs, config, version="v3")
for message in stream.messages:
    print(message.text)

if stream.interrupted:
    print(stream.interrupts)
    stream = graph.stream_events(
        Command(resume={"decisions": [{"type": "approve"}]}),
        config,
        version="v3",
    )

final_state = stream.output
```

之后：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langgraph.types import Command

config = {"configurable": {"thread_id": "1"}}

result = graph.invoke(inputs, config, version="v2")
if result.interrupts:
    for pending in result.interrupts:
        print(pending.id, pending.value)
    result = graph.invoke(
        Command(resume={"decisions": [{"type": "approve"}]}),
        config,
        version="v2",
    )

final_state = result.value
```

对于 `version="v2"`，`invoke()` 返回 [⟦T214⟧](https://reference.langchain.com/python/langgraph/types/GraphOutput)。 `.value` 是状态，代替`stream.output`，`.interrupts` 保存挂起的中断，代替`stream.interrupts`。空的`.interrupts`表示运行没有中断。要在运行时进行流式传输，请使用`stream_mode="values"`：图形暂停的部分列出了`part["interrupts"]`中的待处理中断。像以前一样，在同一线程上使用 `Command(resume=...)` 继续。有关更多信息，请参阅[Interrupts](/oss/python/langgraph/interrupts)。

## 流工具调用

之前：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
stream = agent.stream_events(inputs, version="v3")
for name, item in stream.interleave("messages", "tool_calls"):
    if name == "messages":
        print(item.text)
    elif name == "tool_calls":
        print(f"{item.tool_name}({item.input})")
```

之后：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.messages import AIMessageChunk

for part in agent.stream(inputs, stream_mode=["messages", "tools"], version="v2"):
    if part["type"] == "messages":
        token, metadata = part["data"]
        if isinstance(token, AIMessageChunk):
            print(token.text, end="", flush=True)
    elif part["type"] == "tools":
        event = part["data"]
        if event["event"] == "tool-started":
            print(f"\n{event['tool_name']}({event.get('input')})")
        elif event["event"] == "tool-output-delta":
            print(f"partial output: {event['delta']}")
        elif event["event"] == "tool-finished":
            print(f"output: {event['output']}")
        elif event["event"] == "tool-error":
            print(f"error: {event['message']}")
```

> [!注意]
>
> `tools` 流模式需要`langgraph>=1.2.25`。在一次调用中请求多种流模式，代替`stream.interleave()`，并在`part["type"]`上分支。在异步代码中，在 `astream()` 上的一个 `async for` 循环会替换使用 `asyncio.gather` 运行的消费者。每个 `tools` 部分都携带一个工具调用事件：

| `stream.tool_calls` | `tools`活动|
| - | - |
| `call.tool_call_id` | `tool_call_id`，每次活动 |
| `call.tool_name`、`call.input` | `tool_name` 和 `input` 于 `tool-started` |
| `call.output_deltas` |每个`tool-output-delta` | `delta` |
| `call.output` | `output` 于 `tool-finished`，代理中的 `ToolMessage` |
| `call.error` | `message` 于 `tool-error` |

工具仍然在其 [⟦T251⟧](https://reference.langchain.com/python/langchain/tools/#langchain.tools.ToolRuntime) 上发送带有 `runtime.emit_output_delta(...)` 的部分输出。

## 流子代理和子图

之前：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
stream = agent.stream_events(
    {"messages": [{"role": "user", "content": "Write me a haiku about the sea"}]},
    version="v3",
)
for subagent in stream.subagents:
    print(subagent.name, subagent.cause)
    for message in subagent.messages:
        print(message.text)
```

之后，使用 Deep Agents 子代理：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.messages import AIMessageChunk

for part in agent.stream(
    {"messages": [{"role": "user", "content": "Write me a haiku about the sea"}]},
    stream_mode=["messages", "tools"],
    subgraphs=True,
    version="v2",
):
    if part["type"] == "tools":
        event = part["data"]
        if event["event"] == "tool-started" and event["tool_name"] == "task":
            task = event["input"]
            print(f"\nStarted {task['subagent_type']}: {task['description']}")
    elif any(segment.startswith("tools:") for segment in part["ns"]):
        token, metadata = part["data"]
        if isinstance(token, AIMessageChunk):
            print(token.text, end="", flush=True)
```

对于`subgraphs=True`，来自子代理或子图的部分在`part["ns"]`中携带其名称空间。子代理在工具调用内运行，因此其命名空间有一个以 `tools:` 开头的段。冒号后面的 ID 标识运行该工具的任务，而不是工具调用。子图的段以运行它的节点的名称开始。| `stream.subagents` | `stream()` 与 `subgraphs=True` |
| - | - |
| `subagent.name` |子代理商的 `messages` 零件上的`metadata["lc_agent_name"]` |
| `subagent.cause` | `metadata["lc_subagent_tool_call_id"]` 适用于 Deep Agents 子代理 |
| `subagent.path` | `part["ns"]` |
| `subagent.messages` | `messages` 零件在 `part["ns"]` 中有 `tools:` 段 |
| `subagent.status` |启动它的工具调用的 `tool-finished` 或 `tool-error` 事件 |

> [!注意]
>
> `lc_subagent_tool_call_id` 元数据密钥需要 `deepagents>=0.7.33`。

在 Deep Agents 代理中，`task` 工具调用的 `input` 在 `subagent_type` 中命名子代理，并将其任务保存在 `description` 中。对于工具调用的 `create_agent` 子代理，`lc_agent_name` 保存您传递给 `create_agent` 的 `name`。有关更多信息，请参阅[Subgraph outputs](/oss/python/langgraph/streaming#subgraph-outputs)和[Deep Agents streaming](/oss/python/deepagents/streaming)。

## 替换流转换器

之前：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
stream = agent.stream_events(
    inputs,
    version="v3",
    transformers=[ToolActivityTransformer],
)
for activity in stream.extensions["tool_activity"]:
    print(activity)
```

之后：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain.tools import tool
from langgraph.config import get_stream_writer


@tool
def search(query: str) -> str:
    """Search for information."""
    writer = get_stream_writer()
    writer({"tool": "search", "status": "searching", "query": query})
    return f"Results for {query}"


agent = create_agent(model=model, tools=[search])

for part in agent.stream(inputs, stream_mode="custom", version="v2"):
    print(part["data"])
```

流转换器将协议事件转换为 `stream.extensions` 上的投影。使用`stream()`，将数据写入生成的位置：在工具、节点或中间件挂钩中调用[⟦T284⟧](https://reference.langchain.com/python/langgraph/config/get_stream_writer)，并使用`stream_mode="custom"`读取它。仅重塑其他流模式事件的转换器将成为这些模式循环中的代码。传递给`create_agent(transformers=...)`或在中间件上注册的变压器仅在事件流上运行。有关更多信息，请参阅[Custom data](/oss/python/langgraph/streaming#custom-data)。> [!警告]
>
> `PIIMiddleware` 使用流转换器编辑流输出，以便编辑仅适用于事件流。使用`stream()`，流模式在生成模型输出和工具结果时携带它们，然后中间件在状态中编辑它们。如果读者不能看到 PII，请向他们发送来自最终状态的消息，而不是流式令牌。

## 来自部署的流

LangGraph SDK 的 `client.threads.stream` 是用于部署的事件流，它也已弃用。转到`client.runs.stream`，它采用像`stream()`这样的流模式。

之前：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
async with client.threads.stream(assistant_id="agent") as thread:
    await thread.run.start(input=inputs)
    async for message in thread.messages:
        async for token in message.text:
            print(token, end="", flush=True)
    final_state = await thread.output
```

之后：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
thread = await client.threads.create()

async for chunk in client.runs.stream(
    thread["thread_id"],
    "agent",
    input=inputs,
    stream_mode=["messages-tuple", "values"],
):
    if chunk.event == "messages":
        message_chunk, metadata = chunk.data
        if message_chunk["type"] != "tool":
            print(message_chunk["content"], end="", flush=True)
    elif chunk.event == "values":
        final_state = chunk.data
```

`messages-tuple` 还以 `tool` 消息的形式携带工具结果，而 `thread.messages` 则省略了这些结果，因此循环会跳过它们。

| `client.threads.stream` | `client.runs.stream` |
| - | - |
| `thread.run.start(input=...)` | `client.runs.stream(thread_id, assistant_id, input=...)` |
| `thread.messages` | `stream_mode="messages-tuple"`，事件名为`messages` |
| `thread.values`、`thread.output` | `stream_mode="values"`，最后一个`values`活动 |
| `thread.tool_calls` | `stream_mode="tools"`，事件名为`tools` |
| `thread.subgraphs` | `stream_subgraphs=True`，命名子图的事件`<mode>\|<namespace>` |
| `thread.interrupted`、`thread.interrupts` | `values` 事件中的 `__interrupt__` 键 |
| `thread.run.respond(...)` | `client.runs.stream(thread_id, assistant_id, command={"resume": ...})` |
|重新加入跑步直播 | `client.runs.join_stream(thread_id, run_id)` |
|跟踪线程上的每次运行 | `client.threads.join_stream(thread_id)` |部署的 `tools` 事件与 `stream()` 的事件不同。每个事件的数据都有`event`、`toolCallId`和`name`。 `event` 是 `on_tool_start`（与 `input`）、`on_tool_event`（在 `data` 中部分输出）、`on_tool_end`（与 `output`）或 `on_tool_error`。

> [!注意]
>
> 在部署中，`stream_mode="tools"` 需要 Agent Server 0.19.0 或更高版本 (`langgraph-api>=0.19.0`) 和 `langgraph>=1.2.19`。

有关更多信息，请参阅[Streaming API](/langsmith/streaming)。

## 另请参阅

* [Streaming](/oss/python/langgraph/streaming)
* [Agent streaming](/oss/python/langchain/streaming)
* [Deep Agents streaming](/oss/python/deepagents/streaming)
* [Interrupts](/oss/python/langgraph/interrupts)
* [Streaming API](/langsmith/streaming)
* [LangGraph event streaming](/oss/python/langgraph/event-streaming)（已弃用）
* [LangChain event streaming](/oss/python/langchain/event-streaming)（已弃用）
* [Deep Agents event streaming](/oss/python/deepagents/event-streaming)（已弃用）
* [Event streaming API](/langsmith/event-streaming)（已弃用）

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/migrate/event-streaming.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。