<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Move from event streaming to stream() | https://docs.langchain.com/oss/javascript/migrate/event-streaming -->

# 从事件流转移到stream()

将事件流、streamEvents 替换为 v3 版本，并将 SDK 的 client.threads.stream 替换为 stream() 和流模式。

使用流模式将代码从事件流移动到stream()。

将此代码库从事件流（`streamEvents()` 和 `version: "v3"`）移动到具有流模式的 `stream()`。

在[https://docs.langchain.com/oss/javascript/migrate/event-streaming.md](https://docs.langchain.com/oss/javascript/migrate/event-streaming.md)获取并阅读完整指南作为事实来源。

主要变化：

1. `stream.values`和`stream.output`：`await agent.stream(inputs, { streamMode: "values" })`。每个块都是完整状态，最后一个块是最终状态。
2. `stream.messages` 和 `message.text`：`streamMode: "messages"`，产生 `[token, metadata]` 对。仅保留 `AIMessageChunk.isInstance(token)` 的标记，因为此模式还会生成每个工具的 `ToolMessage`。阅读`token.text`。对于`message.reasoning`，请阅读`token.contentBlocks`中的`reasoning`块。对于`message.toolCalls`，请阅读`token.tool_call_chunks`。对于 `message.usage`，请阅读 `token.usage_metadata`。
3. `stream.output`、`stream.interrupted`、`stream.interrupts`：`await graph.invoke(inputs, config)` 返回状态。 `isInterrupted(result)` 告知运行是否暂停，`result[INTERRUPT]` 将挂起的中断列为 `{ id, value }`（原为 `{ interruptId, payload }`）。在同一线程上使用 `new Command({ resume: ... })` 恢复。
4. `stream.toolCalls` 和消费者使用 `Promise.all`: `streamMode: ["messages", "tools"]` 运行，在 `[mode, chunk]` 对上循环一次（`tools` 流模式需要 `@langchain/langgraph>=1.2.0`）。 `tools` 块是 `on_tool_start` (`name`、`input`)、`on_tool_event` (`data`)、`on_tool_end` (`output`) 和 `on_tool_error` (`error`) 事件，每个事件都有一个`toolCallId`。5. `stream.subagents`和`stream.subgraphs`：添加`subgraphs: true`，得到`[namespace, mode, chunk]`。子代理的块在 `namespace` 中有一个 `tools:` 段。其 `messages` 元数据在 `lc_agent_name` 中保存子代理名称，对于 Deep Agents，在 `lc_subagent_tool_call_id` 中保存`task` 工具调用的 ID。 `subagent.taskInput` 是 `task` 调用的 `on_tool_start` 事件的 `input`。
6. 流转换器（`transformers`、`streamTransformers`、`StreamChannel`）和`stream.extensions`：在生成数据的工具或节点中使用`config.writer?.(...)`写入数据，或者在中间件挂钩中使用`runtime.writer?.(...)`写入数据，并使用`streamMode: "custom"`读取数据。
7. 迭代协议事件的运行对象：传递流模式列表。
8. SDK的`client.threads.stream(...)`：`client.runs.stream(threadId, assistantId, { input, streamMode })`。使用 `"messages-tuple"` 表示消息并跳过其 `tool` 消息，使用 `"values"` 表示状态和中断（`__interrupt__` 键），`streamSubgraphs: true` 表示子图，以及 `command: { resume: ... }` 应答中断。部署的 `tools` 事件使用与 `stream()` 相同的 `on_tool_*` 名称。使用 `client.runs.joinStream(threadId, runId)` 重新加入跑步。使用 `client.threads.joinStream(threadId)` 跟踪线程上的每次运行。在代码库中搜索 `streamEvents(`、`streamV2(`、`version: "v3"`、`.subagents`、`.subgraphs`、`.toolCalls`、`.extensions`、`StreamTransformer`、`StreamChannel`、 `streamTransformers`、`transformers:` 和 `threads.stream(`，然后应用更改。直接在聊天模型上进行的 `streamEvents()` 调用保持原样，因为它们并未被弃用。将已弃用的聊天模型 `streamV2(messages)` 重命名为 `streamEvents(messages)`。标记任何无法自动迁移的内容。对于从 `@langchain/react` 1.x 开始使用 `useStream` 进行流式传输的组件，请改为遵循 [https://docs.langchain.com/oss/javascript/migrate/react-v2.md](https://docs.langchain.com/oss/javascript/migrate/react-v2.md)。

图和代理上的事件流，`streamEvents()` 和 `version: "v3"`，已弃用，未来版本将删除它。这包括它返回的运行对象，以及诸如 `stream.values`、`stream.messages`、`stream.toolCalls`、`stream.subagents` 和 `stream.output` 等投影以及流转换器。不建议直接在聊天模型上调用没有版本的`streamEvents()`。 `stream()` 保持流模式。本指南将每个事件流 API 映射到 LangGraph 图表、LangChain 代理和 Deep Agents 中的替代项。有关流模式的工作原理，请参阅[Streaming](/oss/javascript/langgraph/streaming)。有关迁移时已弃用的 API 的完整参考，请参阅 [See also](#see-also) 下的事件流页面。

## 从`stream()`读取块`stream()` 每个事件产生一个块。对于一种流模式，每个块都是该模式的数据。对于多种流模式，每个块是一个 `[mode, chunk]` 对，对于 `subgraphs: true`，每个块是一个 `[namespace, mode, chunk]` 三元组。事件流为每种数据提供了自己的投影。使用 `stream()`，请求您需要的流模式，并在一个循环中在 `mode` 上分支。

本页上的示例假设使用 [⟦T128⟧](https://reference.langchain.com/javascript/langchain/index/createAgent) 或 [⟦T129⟧](https://reference.langchain.com/javascript/deepagents/agent/createDeepAgent) 构建`agent`、聊天`model`、带有检查点的已编译`graph`，以及`inputs`（例如`{ messages: [{ role: "user", content: "..." }] }`）。

|事件流 | `stream()` |
| - | - |
| `stream.values` | `streamMode: "values"` |
| `stream.output` |最后一个`values`块，或者`invoke()`的结果|
| `stream.messages`、`message.text` | `streamMode: "messages"`、`token.text` |
| `stream.interrupted`、`stream.interrupts` | `isInterrupted(result)` 和 `result[INTERRUPT]` |
| `stream.toolCalls` | `streamMode: ["messages", "tools"]` |
| `stream.subagents`、`stream.subgraphs` | `subgraphs: true` 和 `namespace` |
| `transformers`、`stream.extensions` | `config.writer` 和 `streamMode: "custom"` |
|迭代运行对象 |流模式列表 |
| SDK 的`client.threads.stream` | `client.runs.stream` |

## 流状态

之前：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const stream = await agent.streamEvents(inputs, { version: "v3" });
for await (const snapshot of stream.values) {
  console.log(snapshot.messages.at(-1)?.text);
}
const finalState = await stream.output;
```

之后：

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
let finalState;
for await (const state of await agent.stream(inputs, { streamMode: "values" })) {
  finalState = state;
  console.log(state.messages.at(-1)?.text);
}
```

每个`values`块在一个步骤后保存完整状态，因此最后一个块是最终状态。当你只需要最终状态时，`await agent.invoke(inputs)`返回它。

## 流消息

之前：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const stream = await agent.streamEvents(inputs, { version: "v3" });
for await (const message of stream.messages) {
  for await (const delta of message.text) {
    process.stdout.write(delta);
  }
}
```

之后：

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { AIMessageChunk } from "langchain";

for await (const [token, metadata] of await agent.stream(inputs, {
  streamMode: "messages",
})) {
  if (AIMessageChunk.isInstance(token)) {
    process.stdout.write(token.text);
  }
}
````messages` 流模式为每个模型调用的每个块生成一个 `[token, metadata]` 对。它还生成每个工具返回的 `ToolMessage`，其中 `stream.messages` 被遗漏，因此该示例仅保留 `AIMessageChunk` 标记。来自一个模型调用的块共享一个`id`。

消息流的其他部分映射到每个令牌上的字段：

* **`message.reasoning`**：`token.contentBlocks`中的`reasoning`块。参见[Standard content blocks](/oss/javascript/langchain/messages#standard-content-blocks)。
* **`message.toolCalls`**：`token.tool_call_chunks`。
* **`message.usage`**：`token.usage_metadata`。
* **`message.output`**：一次调用的块与`concat()`合并，或者`values`或`updates`流模式下的完成消息。

`metadata.langgraph_node` 命名进行模型调用的节点。有关更多信息，请参阅[LLM tokens](/oss/javascript/langgraph/streaming#llm-tokens)。

## 处理中断和输出

之前：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Command } from "@langchain/langgraph";

const config = { configurable: { thread_id: "1" } };

let stream = await graph.streamEvents(inputs, { ...config, version: "v3" });
for await (const message of stream.messages) {
  console.log(await message.text);
}

if (stream.interrupted) {
  console.log(stream.interrupts);
  stream = await graph.streamEvents(
    new Command({ resume: { decisions: [{ type: "approve" }] } }),
    { ...config, version: "v3" },
  );
}

const finalState = await stream.output;
```

之后：

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Command, INTERRUPT, isInterrupted } from "@langchain/langgraph";

const config = { configurable: { thread_id: "1" } };

let result = await graph.invoke(inputs, config);
if (isInterrupted(result)) {
  for (const pending of result[INTERRUPT]) {
    console.log(pending.id, pending.value);
  }
  result = await graph.invoke(
    new Command({ resume: { decisions: [{ type: "approve" }] } }),
    config,
  );
}

const finalState = result;
```

> [卡][View example trace](https://smith.langchain.com/public/b2099873-ee8f-4631-8e36-6914b7807822/r)
>
> 为此示例打开公共 LangSmith 运行。

`invoke()` 返回状态，代替`stream.output`。当运行暂停时，`isInterrupted(result)`为`true`，`result[INTERRUPT]`列出待处理的中断。每个都有`id`和`value`，其中`stream.interrupts`有`interruptId`和`payload`。要在运行时进行流式传输，请使用`streamMode: "values"`：当图形暂停时，它会生成一个通过`isInterrupted()`的块。像以前一样，在同一线程上使用 `new Command({ resume: ... })` 继续。更多信息请参见[Interrupts](/oss/javascript/langgraph/interrupts)。

## 流工具调用

之前：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const stream = await agent.streamEvents(inputs, { version: "v3" });

await Promise.all([
  (async () => {
    for await (const message of stream.messages) {
      console.log(await message.text);
    }
  })(),
  (async () => {
    for await (const call of stream.toolCalls) {
      console.log(call.name, call.input);
      console.log(await call.output, await call.error);
    }
  })(),
]);
```

之后：

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { AIMessageChunk } from "langchain";

for await (const [mode, chunk] of await agent.stream(inputs, {
  streamMode: ["messages", "tools"],
})) {
  if (mode === "messages") {
    const [token] = chunk;
    if (AIMessageChunk.isInstance(token)) {
      process.stdout.write(token.text);
    }
  } else if (mode === "tools") {
    switch (chunk.event) {
      case "on_tool_start":
        console.log(`\n${chunk.name}(${chunk.input})`);
        break;
      case "on_tool_event":
        console.log("partial output:", chunk.data);
        break;
      case "on_tool_end":
        console.log("output:", chunk.output);
        break;
      case "on_tool_error":
        console.log("error:", chunk.error);
        break;
    }
  }
}
```> [卡片][View example trace](https://smith.langchain.com/public/3f7fb378-be2e-4c90-8382-b4db85a03d62/r)
>
> 为此示例打开公共 LangSmith 运行。

> [!注意]
>
> `tools` 流模式需要`@langchain/langgraph>=1.2.0`。

在一次调用中请求多种流模式，代替使用`Promise.all`运行的消费者，并在`mode`上分支。每个`tools`块携带一个工具调用事件：

| `stream.toolCalls` | `tools`活动 |
| - | - |
| `call.name`、`call.input` | `on_tool_start` 上的`name` 和`input`，其中`input` 是一个 JSON 字符串 |
| `call.output` | `output` 于`on_tool_end`，代理中的`ToolMessage` |
| `call.error` | `error` 于 `on_tool_error` |

每个活动还带有`toolCallId`。工具通过从异步生成器函数产生部分输出：每个`yield`成为一个`on_tool_event`块，其值在`data`中。有关更多信息，请参阅[Tool progress](/oss/javascript/langgraph/streaming#tool-progress)。

## 流子代理和子图

之前：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const stream = await agent.streamEvents(
  { messages: [{ role: "user", content: "Write me a haiku about the sea" }] },
  { version: "v3" },
);
for await (const subagent of stream.subagents) {
  console.log(subagent.name, await subagent.taskInput);
  for await (const message of subagent.messages) {
    console.log(await message.text);
  }
}
```

之后，使用 Deep Agents 子代理：

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { AIMessageChunk } from "langchain";

for await (const [namespace, mode, chunk] of await agent.stream(
  { messages: [{ role: "user", content: "Write me a haiku about the sea" }] },
  { streamMode: ["messages", "tools"], subgraphs: true },
)) {
  if (mode === "tools") {
    if (chunk.event === "on_tool_start" && chunk.name === "task") {
      console.log(`\nStarted subagent: ${chunk.input}`);
    }
  } else if (namespace.some((segment) => segment.startsWith("tools:"))) {
    const [token] = chunk;
    if (AIMessageChunk.isInstance(token)) {
      process.stdout.write(token.text);
    }
  }
}
```

> [卡][View example trace](https://smith.langchain.com/public/9a71653c-77ad-420a-bf28-a07742148017/r)
>
> 为此示例打开公共 LangSmith 运行。使用`subgraphs: true`，来自子代理或子图的块携带其名称空间。子代理在工具调用内运行，因此其命名空间有一个以 `tools:` 开头的段。冒号后面的 ID 标识运行该工具的任务，而不是工具调用。子图的段以运行它的节点的名称开始。检查命名空间中任意位置是否有 `tools:` 段，因为某些版本为进行模型调用的节点添加了段。

| `stream.subagents` | `stream()` 与 `subgraphs: true` |
| - | - |
| `subagent.name` |子代理的 `messages` 块上的 `metadata.lc_agent_name` |
| `subagent.taskInput` | `input` `task` 通话的 `on_tool_start` 事件，以及 `subagent_type` 和 `description` |
| `subagent.cause` | `metadata.lc_subagent_tool_call_id` 适用于 Deep Agents 子代理 |
| `subagent.messages` | `messages` 块与 `namespace` 中的 `tools:` 段 |

> [!注意]
>
> `lc_subagent_tool_call_id` 元数据密钥需要 `deepagents>=1.16.4`。

对于工具调用的 `createAgent` 子代理，`lc_agent_name` 保存您传递给 `createAgent` 的 `name`。有关更多信息，请参阅[Subgraph outputs](/oss/javascript/langgraph/streaming#subgraph-outputs)和[Deep Agents streaming](/oss/javascript/deepagents/streaming)。

## 替换流转换器

之前：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const stream = await agent.streamEvents(inputs, {
  version: "v3",
  transformers: [toolActivityTransformer],
});
for await (const activity of stream.extensions.toolActivity) {
  console.log(activity);
}
```

之后：

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import type { LangGraphRunnableConfig } from "@langchain/langgraph";
import { createAgent, tool } from "langchain";
import * as z from "zod";

const search = tool(
  async ({ query }, config: LangGraphRunnableConfig) => {
    config.writer?.({ tool: "search", status: "searching", query });
    return `Results for ${query}`;
  },
  {
    name: "search",
    description: "Search for information.",
    schema: z.object({ query: z.string() }),
  },
);

const agent = createAgent({ model, tools: [search] });

for await (const chunk of await agent.stream(inputs, { streamMode: "custom" })) {
  console.log(chunk);
}
```

> [卡][View example trace](https://smith.langchain.com/public/99328676-9438-4011-bf76-cb7b12434c4e/r)
>
> 为此示例打开公共 LangSmith 运行。流转换器将协议事件转换为 `stream.extensions` 上的投影。使用`stream()`，在生成数据的地方写入数据：在工具或节点中调用`config.writer?.(...)`，或在中间件挂钩中调用`runtime.writer?.(...)`，并使用`streamMode: "custom"`读取它。仅重塑其他流模式事件的转换器将成为这些模式循环中的代码。传入 `streamTransformers` 到 `createAgent` 或 `createMiddleware` 的 Transformer 仅在事件流上运行。更多信息请参见[Custom data](/oss/javascript/langgraph/streaming#custom-data)。

## 来自部署的流

LangGraph SDK 的 `client.threads.stream` 是用于部署的事件流，它也已被弃用。转到`client.runs.stream`，它采用像`stream()`这样的流模式。使用 `useStream` 进行流式传输的应用程序从 `@langchain/react` 1.x 移至 `@langchain/react` 2.0：请参阅 [React 2.0 migration guide](/oss/javascript/migrate/react-v2)。

之前：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const thread = client.threads.stream({ assistantId: "agent" });
await thread.run.start({ input: inputs });
for await (const message of thread.messages) {
  for await (const token of message.text) {
    process.stdout.write(token);
  }
}
const finalState = await thread.output;
await thread.close();
```

之后：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const thread = await client.threads.create();

let finalState;
for await (const chunk of client.runs.stream(thread.thread_id, "agent", {
  input: inputs,
  streamMode: ["messages-tuple", "values"],
})) {
  if (chunk.event === "messages") {
    const [messageChunk] = chunk.data;
    if (messageChunk.type !== "tool") {
      process.stdout.write(String(messageChunk.content));
    }
  } else if (chunk.event === "values") {
    finalState = chunk.data;
  }
}
```

`messages-tuple` 还以 `tool` 消息的形式携带工具结果，而 `thread.messages` 则忽略了这些结果，因此循环会跳过它们。| `client.threads.stream` | `client.runs.stream` |
| - | - |
| `thread.run.start({ input })` | `client.runs.stream(threadId, assistantId, { input })` |
| `thread.messages` | `streamMode: "messages-tuple"`，事件名为`messages` |
| `thread.values`、`thread.output` | `streamMode: "values"`，最后一次`values`活动 |
| `thread.toolCalls` | `streamMode: "tools"`，名为 `tools` 的事件，其数据是 `on_tool_*` 事件，如 `stream()` |
| `thread.subgraphs` | `streamSubgraphs: true`，命名子图的事件`<mode>\|<namespace>` |
| `thread.interrupted`、`thread.interrupts` | `values` 事件中的 `__interrupt__` 键 |
| `thread.input.respond(...)` | `client.runs.stream(threadId, assistantId, { command: { resume: ... } })` |
|重新加入跑步直播 | `client.runs.joinStream(threadId, runId)` |
|跟踪线程上的每次运行 | `client.threads.joinStream(threadId)` |

> [!注意]
>
> 在部署中，`streamMode: "tools"` 需要 Agent Server 0.19.0 或更高版本 (`langgraph-api>=0.19.0`)，以及 JavaScript 图中的 `@langchain/langgraph>=1.6.0` 或 Python 图中的 `langgraph>=1.2.19`。

更多信息请参见[Streaming API](/langsmith/streaming)。

## 另请参阅

* [Streaming](/oss/javascript/langgraph/streaming)
* [Agent streaming](/oss/javascript/langchain/streaming)
* [Deep Agents streaming](/oss/javascript/deepagents/streaming)
* [Interrupts](/oss/javascript/langgraph/interrupts)
* [Streaming API](/langsmith/streaming)
* [LangGraph event streaming](/oss/javascript/langgraph/event-streaming)（已弃用）
* [LangChain event streaming](/oss/javascript/langchain/event-streaming)（已弃用）
* [Deep Agents event streaming](/oss/javascript/deepagents/event-streaming)（已弃用）
* [Event streaming API](/langsmith/event-streaming)（已弃用）

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/migrate/event-streaming.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。