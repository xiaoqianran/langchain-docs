<!-- langchain-docs: translation failed; English fallback -->

<!-- langchain-docs: Move from event streaming to stream() | https://docs.langchain.com/oss/javascript/migrate/event-streaming -->

# Move from event streaming to stream()

Replace event streaming, streamEvents with version v3, and the SDK's client.threads.stream with stream() and stream modes.

Move code from event streaming to stream() with stream modes.

Move this codebase from event streaming (`streamEvents()` with `version: "v3"`, and a chat model's `streamEvents()` without a version) to `stream()` with stream modes.

Fetch and read the full guide at [https://docs.langchain.com/oss/javascript/migrate/event-streaming.md](https://docs.langchain.com/oss/javascript/migrate/event-streaming.md) as the source of truth.

Key changes:

1. `stream.values` and `stream.output`: `await agent.stream(inputs, { streamMode: "values" })`. Each chunk is the full state, and the last chunk is the final state.
2. `stream.messages` and `message.text`: `streamMode: "messages"`, which yields `[token, metadata]` pairs. Keep only tokens where `AIMessageChunk.isInstance(token)`, because this mode also yields each tool's `ToolMessage`. Read `token.text`. For `message.reasoning`, read the `reasoning` blocks in `token.contentBlocks`. For `message.toolCalls`, read `token.tool_call_chunks`. For `message.usage`, read `token.usage_metadata`.
3. A chat model's `streamEvents(messages)` or `streamV2(messages)`, `.text`, and `.output`: `await model.stream(messages)`. Read `chunk.text`, and merge the chunks with `concat()` for the full message.
4. `stream.output`, `stream.interrupted`, and `stream.interrupts`: `await graph.invoke(inputs, config)` returns the state. `isInterrupted(result)` tells whether the run paused, and `result[INTERRUPT]` lists the pending interrupts as `{ id, value }` (was `{ interruptId, payload }`). Resume with `new Command({ resume: ... })` on the same thread.
5. `stream.toolCalls` and consumers run with `Promise.all`: `streamMode: ["messages", "tools"]`, one loop over `[mode, chunk]` pairs (requires `@langchain/langgraph>=1.2.0` for the `tools` stream mode). `tools` chunks are `on_tool_start` (`name`, `input`), `on_tool_event` (`data`), `on_tool_end` (`output`), and `on_tool_error` (`error`) events, each with a `toolCallId`.
6. `stream.subagents` and `stream.subgraphs`: add `subgraphs: true`, which yields `[namespace, mode, chunk]`. A subagent's chunks have a `tools:` segment in `namespace`. Its `messages` metadata holds the subagent name in `lc_agent_name` and, for Deep Agents, the ID of the `task` tool call in `lc_subagent_tool_call_id`. `subagent.taskInput` is the `input` of the `task` call's `on_tool_start` event.
7. Stream transformers (`transformers`, `streamTransformers`, `StreamChannel`) and `stream.extensions`: write the data with `config.writer?.(...)` in the tool or node that produces it, or `runtime.writer?.(...)` in a middleware hook, and read it with `streamMode: "custom"`.
8. Iterating the run object for protocol events: pass a list of stream modes.
9. The SDK's `client.threads.stream(...)`: `client.runs.stream(threadId, assistantId, { input, streamMode })`. Use `"messages-tuple"` for messages and skip its `tool` messages, `"values"` for state and for interrupts (an `__interrupt__` key), `streamSubgraphs: true` for subgraphs, and `command: { resume: ... }` to answer an interrupt. A deployment's `tools` events use the same `on_tool_*` names as `stream()`. Rejoin a run with `client.runs.joinStream(threadId, runId)`. Follow every run on a thread with `client.threads.joinStream(threadId)`.

Search the codebase for `streamEvents(`, `streamV2(`, `version: "v3"`, `.subagents`, `.subgraphs`, `.toolCalls`, `.extensions`, `StreamTransformer`, `StreamChannel`, `streamTransformers`, `transformers:`, and `threads.stream(`, and apply the changes. Flag anything that cannot be migrated automatically. For components that stream with `useStream` from `@langchain/react` 1.x, follow [https://docs.langchain.com/oss/javascript/migrate/react-v2.md](https://docs.langchain.com/oss/javascript/migrate/react-v2.md) instead.

Event streaming, `streamEvents()` with `version: "v3"`, is deprecated, and a future release will remove it. This includes the run objects it returns, with projections such as `stream.values`, `stream.messages`, `stream.toolCalls`, `stream.subagents`, and `stream.output`, a chat model's `streamEvents()` without a version, and stream transformers. `stream()` with stream modes stays, and so does a chat model's `stream()`. This guide maps each event streaming API to its replacement in LangGraph graphs, LangChain agents, and Deep Agents. For how stream modes work, see [Streaming](/oss/javascript/langgraph/streaming). For the deprecated API's full reference while migrating, see the event streaming pages under [See also](#see-also).

## Read chunks from `stream()`

`stream()` yields one chunk per event. With one stream mode, each chunk is that mode's data. With several stream modes, each chunk is a `[mode, chunk]` pair, and with `subgraphs: true`, a `[namespace, mode, chunk]` triple. Event streaming gave each kind of data its own projection. With `stream()`, request the stream modes you need and branch on `mode` in one loop.

The examples on this page assume an `agent` built with [`createAgent`](https://reference.langchain.com/javascript/langchain/index/createAgent) or [`createDeepAgent`](https://reference.langchain.com/javascript/deepagents/agent/createDeepAgent), a chat `model`, a compiled `graph` with a checkpointer, and `inputs` such as `{ messages: [{ role: "user", content: "..." }] }`.

| Event streaming | `stream()` |
| - | - |
| `stream.values` | `streamMode: "values"` |
| `stream.output` | The last `values` chunk, or the result of `invoke()` |
| `stream.messages`, `message.text` | `streamMode: "messages"`, `token.text` |
| A chat model's `streamEvents()` | `model.stream()` |
| `stream.interrupted`, `stream.interrupts` | `isInterrupted(result)` and `result[INTERRUPT]` |
| `stream.toolCalls` | `streamMode: ["messages", "tools"]` |
| `stream.subagents`, `stream.subgraphs` | `subgraphs: true` and `namespace` |
| `transformers`, `stream.extensions` | `config.writer` and `streamMode: "custom"` |
| Iterating the run object | A list of stream modes |
| The SDK's `client.threads.stream` | `client.runs.stream` |

## Stream state

Before:

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const stream = await agent.streamEvents(inputs, { version: "v3" });
for await (const snapshot of stream.values) {
  console.log(snapshot.messages.at(-1)?.text);
}
const finalState = await stream.output;
```

After:

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
let finalState;
for await (const state of await agent.stream(inputs, { streamMode: "values" })) {
  finalState = state;
  console.log(state.messages.at(-1)?.text);
}
```

Each `values` chunk holds the full state after a step, so the last chunk is the final state. When you only need the final state, `await agent.invoke(inputs)` returns it.

## Stream messages

Before:

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const stream = await agent.streamEvents(inputs, { version: "v3" });
for await (const message of stream.messages) {
  for await (const delta of message.text) {
    process.stdout.write(delta);
  }
}
```

After:

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { AIMessageChunk } from "langchain";

for await (const [token, metadata] of await agent.stream(inputs, {
  streamMode: "messages",
})) {
  if (AIMessageChunk.isInstance(token)) {
    process.stdout.write(token.text);
  }
}
```

The `messages` stream mode yields a `[token, metadata]` pair for each chunk of every model call. It also yields the `ToolMessage` that each tool returns, which `stream.messages` left out, so the example keeps only `AIMessageChunk` tokens. Chunks from one model call share an `id`.

The other parts of a message stream map to fields on each token:

* **`message.reasoning`**: The `reasoning` blocks in `token.contentBlocks`. See [Standard content blocks](/oss/javascript/langchain/messages#standard-content-blocks).
* **`message.toolCalls`**: `token.tool_call_chunks`.
* **`message.usage`**: `token.usage_metadata`.
* **`message.output`**: One call's chunks merged with `concat()`, or the finished message in the `values` or `updates` stream mode.

`metadata.langgraph_node` names the node that made the model call. For more, see [LLM tokens](/oss/javascript/langgraph/streaming#llm-tokens).

## Stream from a chat model

Before:

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const stream = model.streamEvents(messages);
for await (const delta of stream.text) {
  process.stdout.write(delta);
}
const message = await stream.output;
```

After:

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import type { AIMessageChunk } from "langchain";

let full: AIMessageChunk | undefined;
for await (const chunk of await model.stream(messages)) {
  process.stdout.write(chunk.text);
  full = full === undefined ? chunk : full.concat(chunk);
}
```

`concat()` merges the chunks into one `AIMessageChunk` with the full text, tool calls, and usage, in place of `stream.output`. Read reasoning from the `reasoning` blocks in `chunk.contentBlocks`. For more, see [Stream](/oss/javascript/langchain/models#stream).

## Handle interrupts and output

Before:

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

After:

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

`invoke()` returns the state, in place of `stream.output`. When the run pauses, `isInterrupted(result)` is `true`, and `result[INTERRUPT]` lists the pending interrupts. Each one has `id` and `value`, where `stream.interrupts` had `interruptId` and `payload`. To stream while the run works, use `streamMode: "values"`: when the graph pauses, it yields a chunk that passes `isInterrupted()`. Resume with `new Command({ resume: ... })` on the same thread, as before. For more, see [Interrupts](/oss/javascript/langgraph/interrupts).

## Stream tool calls

Before:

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

After:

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
```

> [!NOTE]
>
> The `tools` stream mode requires `@langchain/langgraph>=1.2.0`.

Request several stream modes in one call, in place of consumers run with `Promise.all`, and branch on `mode`. Each `tools` chunk carries one event for a tool call:

| `stream.toolCalls` | `tools` event |
| - | - |
| `call.name`, `call.input` | `name` and `input` on `on_tool_start`, where `input` is a JSON string |
| `call.output` | `output` on `on_tool_end`, the `ToolMessage` in an agent |
| `call.error` | `error` on `on_tool_error` |

Every event also carries `toolCallId`. A tool sends partial output by yielding from an async generator function: each `yield` becomes an `on_tool_event` chunk with the value in `data`. For more, see [Tool progress](/oss/javascript/langgraph/streaming#tool-progress).

## Stream subagents and subgraphs

Before:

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

After, with a Deep Agents subagent:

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

With `subgraphs: true`, chunks from a subagent or subgraph carry its namespace. A subagent runs inside a tool call, so its namespace has a segment that starts with `tools:`. The ID after the colon identifies the task that ran the tool, not the tool call. A subgraph's segment starts with the name of the node that runs it. Check for a `tools:` segment anywhere in the namespace, because some versions add a segment for the node that made the model call.

| `stream.subagents` | `stream()` with `subgraphs: true` |
| - | - |
| `subagent.name` | `metadata.lc_agent_name` on the subagent's `messages` chunks |
| `subagent.taskInput` | `input` on the `task` call's `on_tool_start` event, with `subagent_type` and `description` |
| `subagent.cause` | `metadata.lc_subagent_tool_call_id` for Deep Agents subagents |
| `subagent.messages` | `messages` chunks with a `tools:` segment in `namespace` |

> [!NOTE]
>
> The `lc_subagent_tool_call_id` metadata key requires `deepagents>=1.16.4`.

For a `createAgent` subagent that a tool calls, `lc_agent_name` holds the `name` you passed to `createAgent`. For more, see [Subgraph outputs](/oss/javascript/langgraph/streaming#subgraph-outputs) and [Deep Agents streaming](/oss/javascript/deepagents/streaming).

## Replace stream transformers

Before:

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const stream = await agent.streamEvents(inputs, {
  version: "v3",
  transformers: [toolActivityTransformer],
});
for await (const activity of stream.extensions.toolActivity) {
  console.log(activity);
}
```

After:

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

A stream transformer turned protocol events into a projection on `stream.extensions`. With `stream()`, write the data where it is produced: call `config.writer?.(...)` in a tool or node, or `runtime.writer?.(...)` in a middleware hook, and read it with `streamMode: "custom"`. A transformer that only reshaped events from other stream modes becomes code in your loop over those modes. Transformers passed in `streamTransformers` to `createAgent` or `createMiddleware` run only on event streaming. For more, see [Custom data](/oss/javascript/langgraph/streaming#custom-data).

## Stream from a deployment

The LangGraph SDK's `client.threads.stream` is event streaming for deployments, and it is deprecated too. Move to `client.runs.stream`, which takes stream modes like `stream()`. Apps that stream with `useStream` from `@langchain/react` 1.x move to `@langchain/react` 2.0 instead: see the [React 2.0 migration guide](/oss/javascript/migrate/react-v2).

Before:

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

After:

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

`messages-tuple` also carries tool results as `tool` messages, which `thread.messages` left out, so the loop skips them.

| `client.threads.stream` | `client.runs.stream` |
| - | - |
| `thread.run.start({ input })` | `client.runs.stream(threadId, assistantId, { input })` |
| `thread.messages` | `streamMode: "messages-tuple"`, events named `messages` |
| `thread.values`, `thread.output` | `streamMode: "values"`, the last `values` event |
| `thread.toolCalls` | `streamMode: "tools"`, events named `tools` whose data is an `on_tool_*` event, as in `stream()` |
| `thread.subgraphs` | `streamSubgraphs: true`, which names a subgraph's events `<mode>\|<namespace>` |
| `thread.interrupted`, `thread.interrupts` | An `__interrupt__` key in a `values` event |
| `thread.input.respond(...)` | `client.runs.stream(threadId, assistantId, { command: { resume: ... } })` |
| Rejoining a run's stream | `client.runs.joinStream(threadId, runId)` |
| Following every run on a thread | `client.threads.joinStream(threadId)` |

> [!NOTE]
>
> On a deployment, `streamMode: "tools"` requires Agent Server 0.19.0 or later (`langgraph-api>=0.19.0`), and `@langchain/langgraph>=1.6.0` in a JavaScript graph or `langgraph>=1.2.19` in a Python graph.

For more, see [Streaming API](/langsmith/streaming).

## See also

* [Streaming](/oss/javascript/langgraph/streaming)
* [Agent streaming](/oss/javascript/langchain/streaming)
* [Deep Agents streaming](/oss/javascript/deepagents/streaming)
* [Interrupts](/oss/javascript/langgraph/interrupts)
* [Streaming API](/langsmith/streaming)
* [LangGraph event streaming](/oss/javascript/langgraph/event-streaming) (deprecated)
* [LangChain event streaming](/oss/javascript/langchain/event-streaming) (deprecated)
* [Deep Agents event streaming](/oss/javascript/deepagents/event-streaming) (deprecated)
* [Event streaming API](/langsmith/event-streaming) (deprecated)

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/migrate/event-streaming.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).