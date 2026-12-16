<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Streaming | https://docs.langchain.com/oss/javascript/langchain/streaming -->

# 流媒体

从代理运行流式传输实时更新

LangChain 实现了一个流系统来显示实时更新。

流媒体对于增强基于 LLM 构建的应用程序的响应能力至关重要。通过逐步显示输出，甚至在完整响应准备好之前，流式传输可以显着改善用户体验 (UX)，特别是在处理 LLM 的延迟时。

## 概述

LangChain 的流系统可让您将代理运行的实时反馈显示到您的应用程序。

LangChain 流媒体可以实现什么：

* [**Stream agent progress**](#agent-progress)——在每个代理步骤之后获取状态更新。
* [**Stream LLM tokens**](#llm-tokens)—生成时流式传输语言模型标记。
* [**Stream thinking / reasoning tokens**](#streaming-thinking-/-reasoning-tokens)—生成时的表面模型推理。
* [**Stream custom updates**](#custom-updates)—发出用户定义的信号（例如，`"Fetched 10/100 records"`）。
* [**Stream multiple modes**](#stream-multiple-modes)—从`updates`（代理进度）、`messages`（LLM 代币+元数据）或`custom`（任意用户数据）中进行选择。

有关其他端到端示例，请参阅下面的[common patterns](#common-patterns)部分。

## 支持的流模式

将以下一种或多种流模式作为列表传递给 [⟦T27⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/CompiledStateGraph/stream) 方法：|模式|描述 |
| - | - |
| `updates` |每个代理步骤后流状态更新。如果在同一步骤中进行多个更新（例如，运行多个节点），则这些更新将单独流式传输。 |
| `messages` |从调用 LLM 的任何图形节点流式传输 `(token, metadata)` 的元组。 |
| `custom` |使用流编写器从图形节点内部流式传输自定义数据。 |

## 代理进度

要流式传输代理进度，请使用 [⟦T32⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/CompiledStateGraph/stream) 方法和 `streamMode: "updates"`。这会在每个代理步骤之后发出一个事件。

例如，如果您有一个代理调用一次工具，您应该会看到以下更新：

* **LLM 节点**：[⟦T34⟧](https://reference.langchain.com/javascript/langchain-core/messages/AIMessage) 带有工具调用请求
* **工具节点**：[⟦T35⟧](https://reference.langchain.com/javascript/langchain-core/messages/ToolMessage)及执行结果
* **LLM节点**：最终AI响应

通过 `configurable` 传递 `thread_id`，以便对话被检查点并且后续回合可以恢复相同的历史记录。 `thread_id` 独立于`streamMode`；您还可以将 `context` 与其一起传递，以获取工具从 `runtime.context` 读取的每次运行数据。

```ts Google theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, tool } from "langchain";
import { uuid7 } from "langsmith";
import { MemorySaver } from "@langchain/langgraph";
import z from "zod";

const getWeather = tool(
  async ({ city }) => {
    return `The weather in ${city} is always sunny!`;
  },
  {
    name: "get_weather",
    description: "Get weather for a given city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const agent = createAgent({
  model: "google:gemini-4-hydrogen",
  tools: [getWeather],
  checkpointer: new MemorySaver(),
});

const config = { configurable: { thread_id: uuid7() } };

for await (const chunk of await agent.stream(
  { messages: [{ role: "user", content: "what is the weather in sf" }] },
  { ...config, streamMode: "updates" },
)) {
  const [step, content] = Object.entries(chunk)[0];
  console.log(`step: ${step}`);
  console.log(`content: ${JSON.stringify(content, null, 2)}`);
}
/**
 * step: model_request
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         // ...
 *         "tool_calls": [
 *           {
 *             "name": "get_weather",
 *             "args": {
 *               "city": "San Francisco"
 *             },
 *             "type": "tool_call",
 *             "id": "call_0qLS2Jp3MCmaKJ5MAYtr4jJd"
 *           }
 *         ],
 *         // ...
 *       }
 *     }
 *   ]
 * }
 * step: tools
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         "content": "The weather in San Francisco is always sunny!",
 *         "name": "get_weather",
 *         // ...
 *       }
 *     }
 *   ]
 * }
 * step: model_request
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         "content": "The latest update says: The weather in San Francisco is always sunny!\n\nIf you'd like real-time details (current temperature, humidity, wind, and today's forecast), I can pull the latest data for you. Want me to fetch that?",
 *         // ...
 *       }
 *     }
 *   ]
 * }
 */
```

```ts OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, tool } from "langchain";
import { uuid7 } from "langsmith";
import { MemorySaver } from "@langchain/langgraph";
import z from "zod";

const getWeather = tool(
  async ({ city }) => {
    return `The weather in ${city} is always sunny!`;
  },
  {
    name: "get_weather",
    description: "Get weather for a given city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const agent = createAgent({
  model: "openai:gpt-6.1-sol",
  tools: [getWeather],
  checkpointer: new MemorySaver(),
});

const config = { configurable: { thread_id: uuid7() } };

for await (const chunk of await agent.stream(
  { messages: [{ role: "user", content: "what is the weather in sf" }] },
  { ...config, streamMode: "updates" },
)) {
  const [step, content] = Object.entries(chunk)[0];
  console.log(`step: ${step}`);
  console.log(`content: ${JSON.stringify(content, null, 2)}`);
}
/**
 * step: model_request
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         // ...
 *         "tool_calls": [
 *           {
 *             "name": "get_weather",
 *             "args": {
 *               "city": "San Francisco"
 *             },
 *             "type": "tool_call",
 *             "id": "call_0qLS2Jp3MCmaKJ5MAYtr4jJd"
 *           }
 *         ],
 *         // ...
 *       }
 *     }
 *   ]
 * }
 * step: tools
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         "content": "The weather in San Francisco is always sunny!",
 *         "name": "get_weather",
 *         // ...
 *       }
 *     }
 *   ]
 * }
 * step: model_request
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         "content": "The latest update says: The weather in San Francisco is always sunny!\n\nIf you'd like real-time details (current temperature, humidity, wind, and today's forecast), I can pull the latest data for you. Want me to fetch that?",
 *         // ...
 *       }
 *     }
 *   ]
 * }
 */
```

```ts Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, tool } from "langchain";
import { uuid7 } from "langsmith";
import { MemorySaver } from "@langchain/langgraph";
import z from "zod";

const getWeather = tool(
  async ({ city }) => {
    return `The weather in ${city} is always sunny!`;
  },
  {
    name: "get_weather",
    description: "Get weather for a given city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const agent = createAgent({
  model: "anthropic:claude-sonnet-5",
  tools: [getWeather],
  checkpointer: new MemorySaver(),
});

const config = { configurable: { thread_id: uuid7() } };

for await (const chunk of await agent.stream(
  { messages: [{ role: "user", content: "what is the weather in sf" }] },
  { ...config, streamMode: "updates" },
)) {
  const [step, content] = Object.entries(chunk)[0];
  console.log(`step: ${step}`);
  console.log(`content: ${JSON.stringify(content, null, 2)}`);
}
/**
 * step: model_request
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         // ...
 *         "tool_calls": [
 *           {
 *             "name": "get_weather",
 *             "args": {
 *               "city": "San Francisco"
 *             },
 *             "type": "tool_call",
 *             "id": "call_0qLS2Jp3MCmaKJ5MAYtr4jJd"
 *           }
 *         ],
 *         // ...
 *       }
 *     }
 *   ]
 * }
 * step: tools
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         "content": "The weather in San Francisco is always sunny!",
 *         "name": "get_weather",
 *         // ...
 *       }
 *     }
 *   ]
 * }
 * step: model_request
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         "content": "The latest update says: The weather in San Francisco is always sunny!\n\nIf you'd like real-time details (current temperature, humidity, wind, and today's forecast), I can pull the latest data for you. Want me to fetch that?",
 *         // ...
 *       }
 *     }
 *   ]
 * }
 */
```

```ts OpenRouter theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, tool } from "langchain";
import { uuid7 } from "langsmith";
import { MemorySaver } from "@langchain/langgraph";
import z from "zod";

const getWeather = tool(
  async ({ city }) => {
    return `The weather in ${city} is always sunny!`;
  },
  {
    name: "get_weather",
    description: "Get weather for a given city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const agent = createAgent({
  model: "openrouter:z-ai/glm-5.2",
  tools: [getWeather],
  checkpointer: new MemorySaver(),
});

const config = { configurable: { thread_id: uuid7() } };

for await (const chunk of await agent.stream(
  { messages: [{ role: "user", content: "what is the weather in sf" }] },
  { ...config, streamMode: "updates" },
)) {
  const [step, content] = Object.entries(chunk)[0];
  console.log(`step: ${step}`);
  console.log(`content: ${JSON.stringify(content, null, 2)}`);
}
/**
 * step: model_request
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         // ...
 *         "tool_calls": [
 *           {
 *             "name": "get_weather",
 *             "args": {
 *               "city": "San Francisco"
 *             },
 *             "type": "tool_call",
 *             "id": "call_0qLS2Jp3MCmaKJ5MAYtr4jJd"
 *           }
 *         ],
 *         // ...
 *       }
 *     }
 *   ]
 * }
 * step: tools
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         "content": "The weather in San Francisco is always sunny!",
 *         "name": "get_weather",
 *         // ...
 *       }
 *     }
 *   ]
 * }
 * step: model_request
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         "content": "The latest update says: The weather in San Francisco is always sunny!\n\nIf you'd like real-time details (current temperature, humidity, wind, and today's forecast), I can pull the latest data for you. Want me to fetch that?",
 *         // ...
 *       }
 *     }
 *   ]
 * }
 */
```

```ts Fireworks theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, tool } from "langchain";
import { uuid7 } from "langsmith";
import { MemorySaver } from "@langchain/langgraph";
import z from "zod";

const getWeather = tool(
  async ({ city }) => {
    return `The weather in ${city} is always sunny!`;
  },
  {
    name: "get_weather",
    description: "Get weather for a given city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const agent = createAgent({
  model: "fireworks:accounts/fireworks/models/glm-5p2",
  tools: [getWeather],
  checkpointer: new MemorySaver(),
});

const config = { configurable: { thread_id: uuid7() } };

for await (const chunk of await agent.stream(
  { messages: [{ role: "user", content: "what is the weather in sf" }] },
  { ...config, streamMode: "updates" },
)) {
  const [step, content] = Object.entries(chunk)[0];
  console.log(`step: ${step}`);
  console.log(`content: ${JSON.stringify(content, null, 2)}`);
}
/**
 * step: model_request
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         // ...
 *         "tool_calls": [
 *           {
 *             "name": "get_weather",
 *             "args": {
 *               "city": "San Francisco"
 *             },
 *             "type": "tool_call",
 *             "id": "call_0qLS2Jp3MCmaKJ5MAYtr4jJd"
 *           }
 *         ],
 *         // ...
 *       }
 *     }
 *   ]
 * }
 * step: tools
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         "content": "The weather in San Francisco is always sunny!",
 *         "name": "get_weather",
 *         // ...
 *       }
 *     }
 *   ]
 * }
 * step: model_request
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         "content": "The latest update says: The weather in San Francisco is always sunny!\n\nIf you'd like real-time details (current temperature, humidity, wind, and today's forecast), I can pull the latest data for you. Want me to fetch that?",
 *         // ...
 *       }
 *     }
 *   ]
 * }
 */
```

```ts Baseten theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, tool } from "langchain";
import { uuid7 } from "langsmith";
import { MemorySaver } from "@langchain/langgraph";
import z from "zod";

const getWeather = tool(
  async ({ city }) => {
    return `The weather in ${city} is always sunny!`;
  },
  {
    name: "get_weather",
    description: "Get weather for a given city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const agent = createAgent({
  model: "baseten:zai-org/GLM-5.2",
  tools: [getWeather],
  checkpointer: new MemorySaver(),
});

const config = { configurable: { thread_id: uuid7() } };

for await (const chunk of await agent.stream(
  { messages: [{ role: "user", content: "what is the weather in sf" }] },
  { ...config, streamMode: "updates" },
)) {
  const [step, content] = Object.entries(chunk)[0];
  console.log(`step: ${step}`);
  console.log(`content: ${JSON.stringify(content, null, 2)}`);
}
/**
 * step: model_request
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         // ...
 *         "tool_calls": [
 *           {
 *             "name": "get_weather",
 *             "args": {
 *               "city": "San Francisco"
 *             },
 *             "type": "tool_call",
 *             "id": "call_0qLS2Jp3MCmaKJ5MAYtr4jJd"
 *           }
 *         ],
 *         // ...
 *       }
 *     }
 *   ]
 * }
 * step: tools
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         "content": "The weather in San Francisco is always sunny!",
 *         "name": "get_weather",
 *         // ...
 *       }
 *     }
 *   ]
 * }
 * step: model_request
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         "content": "The latest update says: The weather in San Francisco is always sunny!\n\nIf you'd like real-time details (current temperature, humidity, wind, and today's forecast), I can pull the latest data for you. Want me to fetch that?",
 *         // ...
 *       }
 *     }
 *   ]
 * }
 */
```

```ts Ollama theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, tool } from "langchain";
import { uuid7 } from "langsmith";
import { MemorySaver } from "@langchain/langgraph";
import z from "zod";

const getWeather = tool(
  async ({ city }) => {
    return `The weather in ${city} is always sunny!`;
  },
  {
    name: "get_weather",
    description: "Get weather for a given city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const agent = createAgent({
  model: "ollama:north-mini-code-1.0",
  tools: [getWeather],
  checkpointer: new MemorySaver(),
});

const config = { configurable: { thread_id: uuid7() } };

for await (const chunk of await agent.stream(
  { messages: [{ role: "user", content: "what is the weather in sf" }] },
  { ...config, streamMode: "updates" },
)) {
  const [step, content] = Object.entries(chunk)[0];
  console.log(`step: ${step}`);
  console.log(`content: ${JSON.stringify(content, null, 2)}`);
}
/**
 * step: model_request
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         // ...
 *         "tool_calls": [
 *           {
 *             "name": "get_weather",
 *             "args": {
 *               "city": "San Francisco"
 *             },
 *             "type": "tool_call",
 *             "id": "call_0qLS2Jp3MCmaKJ5MAYtr4jJd"
 *           }
 *         ],
 *         // ...
 *       }
 *     }
 *   ]
 * }
 * step: tools
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         "content": "The weather in San Francisco is always sunny!",
 *         "name": "get_weather",
 *         // ...
 *       }
 *     }
 *   ]
 * }
 * step: model_request
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         "content": "The latest update says: The weather in San Francisco is always sunny!\n\nIf you'd like real-time details (current temperature, humidity, wind, and today's forecast), I can pull the latest data for you. Want me to fetch that?",
 *         // ...
 *       }
 *     }
 *   ]
 * }
 */
```

```ts Vercel AI Gateway theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { ChatOpenAI } from "@langchain/openai";
import { createAgent, tool } from "langchain";
import { uuid7 } from "langsmith";
import { MemorySaver } from "@langchain/langgraph";
import z from "zod";

const gatewayModel = new ChatOpenAI({
  model: "anthropic/claude-sonnet-5",
  apiKey: process.env.AI_GATEWAY_API_KEY,
  configuration: {
    baseURL: "https://ai-gateway.vercel.sh/v1",
  },
});

const getWeather = tool(
  async ({ city }) => {
    return `The weather in ${city} is always sunny!`;
  },
  {
    name: "get_weather",
    description: "Get weather for a given city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const agent = createAgent({
  model: gatewayModel,
  tools: [getWeather],
  checkpointer: new MemorySaver(),
});

const config = { configurable: { thread_id: uuid7() } };

for await (const chunk of await agent.stream(
  { messages: [{ role: "user", content: "what is the weather in sf" }] },
  { ...config, streamMode: "updates" },
)) {
  const [step, content] = Object.entries(chunk)[0];
  console.log(`step: ${step}`);
  console.log(`content: ${JSON.stringify(content, null, 2)}`);
}
/**
 * step: model_request
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         // ...
 *         "tool_calls": [
 *           {
 *             "name": "get_weather",
 *             "args": {
 *               "city": "San Francisco"
 *             },
 *             "type": "tool_call",
 *             "id": "call_0qLS2Jp3MCmaKJ5MAYtr4jJd"
 *           }
 *         ],
 *         // ...
 *       }
 *     }
 *   ]
 * }
 * step: tools
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         "content": "The weather in San Francisco is always sunny!",
 *         "name": "get_weather",
 *         // ...
 *       }
 *     }
 *   ]
 * }
 * step: model_request
 * content: {
 *   "messages": [
 *     {
 *       "kwargs": {
 *         "content": "The latest update says: The weather in San Francisco is always sunny!\n\nIf you'd like real-time details (current temperature, humidity, wind, and today's forecast), I can pull the latest data for you. Want me to fetch that?",
 *         // ...
 *       }
 *     }
 *   ]
 * }
 */
```

> [卡][View example trace](https://smith.langchain.com/public/f8054cad-cb22-47e9-9111-3cf673daf19c/r)
>
> 为此示例打开公共 LangSmith 运行。> [!注意]
>
> 保留与 `thread_id` 的对话历史记录需要使用 [checkpointer](/oss/javascript/langchain/long-term-memory) 配置代理。在 [LangSmith Agent Server](/langsmith/agent-server#persistence) 上，会自动配置检查点。在本地，显式传递一个，例如 `createAgent({ ..., checkpointer: new MemorySaver() })`。为了简洁起见，此页面上的其余片段省略了 `thread_id`，但您应该在生产中传递它。

## LLM 代币

要流式传输 LLM 生成的令牌，请使用 `streamMode: "messages"`：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import z from "zod";
import { createAgent, tool } from "langchain";

const getWeather = tool(
    async ({ city }) => {
        return `The weather in ${city} is always sunny!`;
    },
    {
        name: "get_weather",
        description: "Get weather for a given city.",
        schema: z.object({
        city: z.string(),
        }),
    }
);

const agent = createAgent({
    model: "gpt-5.4-mini",
    tools: [getWeather],
});

for await (const [token, metadata] of await agent.stream(
    { messages: [{ role: "user", content: "what is the weather in sf" }] },
    { streamMode: "messages" }
)) {
    console.log(`node: ${metadata.langgraph_node}`);
    console.log(`content: ${JSON.stringify(token.contentBlocks, null, 2)}`);
}
```

> [!注意]
>
> **将代理包装为父级 `StateGraph` 中的节点？** [⟦T47⟧](https://reference.langchain.com/javascript/langchain/index/createAgent) 返回一个 `ReactAgent` 包装器；添加为节点时传递`agent.graph`。使用`subgraphs: true`，因此消息块包含子图命名空间。参见[Subgraph outputs](/oss/javascript/langgraph/streaming#subgraph-outputs)。

## 自定义更新

要在执行工具时流式传输更新，您可以使用配置中的 `writer` 参数。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import z from "zod";
import { tool, createAgent } from "langchain";
import { LangGraphRunnableConfig } from "@langchain/langgraph";

const getWeather = tool(
    async (input, config: LangGraphRunnableConfig) => {
        // Stream any arbitrary data
        config.writer?.(`Looking up data for city: ${input.city}`);
        // ... fetch city data
        config.writer?.(`Acquired data for city: ${input.city}`);
        return `It's always sunny in ${input.city}!`;
    },
    {
        name: "get_weather",
        description: "Get weather for a given city.",
        schema: z.object({
        city: z.string().describe("The city to get weather for."),
        }),
    }
);

const agent = createAgent({
    model: "gpt-5.4-mini",
    tools: [getWeather],
});

for await (const chunk of await agent.stream(
    { messages: [{ role: "user", content: "what is the weather in sf" }] },
    { streamMode: "custom" }
)) {
    console.log(chunk);
}
```

```shell title="Output" theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
Looking up data for city: San Francisco
Acquired data for city: San Francisco
```

> [!注意]
>
> 如果将 `writer` 参数添加到工具中，则在不提供编写器函数的情况下，您将无法在 LangGraph 执行上下文之外调用该工具。

## 多种流模式

您可以通过将streamMode作为数组传递来指定多种流模式：`streamMode: ["updates", "messages", "custom"]`。

流式输出将是`[mode, chunk]`的元组，其中`mode`是流模式的名称，`chunk`是该模式流式传输的数据。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import z from "zod";
import { tool, createAgent } from "langchain";
import { LangGraphRunnableConfig } from "@langchain/langgraph";

const getWeather = tool(
    async (input, config: LangGraphRunnableConfig) => {
        // Stream any arbitrary data
        config.writer?.(`Looking up data for city: ${input.city}`);
        // ... fetch city data
        config.writer?.(`Acquired data for city: ${input.city}`);
        return `It's always sunny in ${input.city}!`;
    },
    {
        name: "get_weather",
        description: "Get weather for a given city.",
        schema: z.object({
        city: z.string().describe("The city to get weather for."),
        }),
    }
);

const agent = createAgent({
    model: "gpt-5.4-mini",
    tools: [getWeather],
});

for await (const [streamMode, chunk] of await agent.stream(
    { messages: [{ role: "user", content: "what is the weather in sf" }] },
    { streamMode: ["updates", "messages", "custom"] }
)) {
    console.log(`${streamMode}: ${JSON.stringify(chunk, null, 2)}`);
}
```

## 常见模式以下示例显示了流式传输的常见用例。

### 流式思维/推理代币

一些模型在产生最终答案之前执行内部推理。您可以流式传输这些通过过滤 [standard content blocks](/oss/javascript/langchain/messages#standard-content-blocks) 以获得 `type` `"reasoning"` 生成的思考/推理标记。

> [!注意]
>
> 必须在模型上启用推理输出。
>
> 请参阅 [reasoning section](/oss/javascript/langchain/models#reasoning) 和您的 [provider's integration page](/oss/javascript/integrations/providers/overview) 了解配置详细信息。
>
> 要快速检查模型的推理支持，请参阅[models.dev](https://models.dev)。

要从代理流式传输思考令牌，请使用 `streamMode: "messages"` 并过滤推理内容块。当模型支持时，使用启用扩展思维的模型实例（例如`ChatAnthropic`）：

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import z from "zod";
import { AIMessage, createAgent, tool } from "langchain";
import { ChatAnthropic } from "@langchain/anthropic";

const getWeather = tool(
  async ({ city }) => {
    return `It's always sunny in ${city}!`;
  },
  {
    name: "get_weather",
    description: "Get weather for a given city.",
    schema: z.object({ city: z.string() }),
  },
);

const agent = createAgent({
  model: new ChatAnthropic({
    model: "claude-sonnet-4-6",
    thinking: { type: "enabled", budget_tokens: 5000 },
  }),
  tools: [getWeather],
});

for await (const [token, metadata] of await agent.stream(
  { messages: [{ role: "user", content: "What is the weather in SF?" }] },
  { streamMode: "messages" }, // [!code highlight]
)) {
  if (!AIMessage.isInstance(token)) continue;
  const reasoning = token.contentBlocks.filter((b) => b.type === "reasoning");
  const text = token.contentBlocks.filter((b) => b.type === "text");
  if (reasoning.length) {
    process.stdout.write(`[thinking] ${reasoning[0].reasoning}`);
  }
  if (text.length) {
    process.stdout.write(text[0].text);
  }
}
```

> [卡][View example trace](https://smith.langchain.com/public/e32045f7-a0d4-41a1-a561-77b33de737a2/r)
>
> 为此示例打开公共 LangSmith 运行。

```shell title="Output" theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
[thinking] The user is asking about the weather in San Francisco. I have a tool
[thinking]  available to get this information. Let me call the get_weather tool
[thinking]  with "San Francisco" as the city parameter.
The weather in San Francisco is: It's always sunny in San Francisco!
```

无论模型提供者如何，这都以相同的方式工作 - LangChain 通过 [⟦T64⟧](/oss/javascript/langchain/messages#standard-content-blocks) 属性将特定于提供者的格式（Anthropic `thinking` 块、OpenAI `reasoning` 摘要等）标准化为标准 `"reasoning"` 内容块类型。

要直接从聊天模型流式传输推理令牌（无需代理），请参阅[streaming with chat models](/oss/javascript/langchain/models#reasoning)。

### 流结构化输出使用最终的代理状态来读取经过验证的[structured output](/oss/javascript/langchain/structured-output)。使用 [tool calling strategy](/oss/javascript/langchain/structured-output#tool-calling-strategy)，您还可以在模型生成工具调用参数块时对其进行流式传输。块可能只包含 JSON 片段，而不是独立的 JSON 对象。消息流可以包含其他工具调用，因此不要使用它来标识最终响应。

以下示例使用配置了工具调用策略的代理。它们从 `messages` 流模式记录参数块，然后从 `values` 流模式读取结构化响应。 `values` 流式传输完整状态快照；详情请参阅[LangGraph streaming](/oss/javascript/langgraph/streaming)。

```ts Google theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, toolStrategy } from "langchain";
import * as z from "zod";

const ContactInfo = z.object({
  name: z.string().describe("The person's name"),
  email: z.string().describe("The person's email"),
});

const agent = createAgent({
  model: "google:gemini-4-hydrogen",
  tools: [],
  responseFormat: toolStrategy(ContactInfo),
});

let structuredResponse:
  | z.infer<typeof ContactInfo>
  | null
  | undefined = null;

for await (const [streamMode, chunk] of await agent.stream(
  {
    messages: [
      {
        role: "user",
        content: "Extract contact info: Alice Smith, alice@example.com",
      },
    ],
  },
  { streamMode: ["messages", "values"] },
)) {
  if (streamMode === "messages") {
    const [token] = chunk;
    for (const toolChunk of token.tool_call_chunks ?? []) {
      console.log(toolChunk.args ?? "");
    }
  } else if (streamMode === "values") {
    structuredResponse = chunk.structuredResponse;
  }
}

console.log(structuredResponse);
```

```ts OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, toolStrategy } from "langchain";
import * as z from "zod";

const ContactInfo = z.object({
  name: z.string().describe("The person's name"),
  email: z.string().describe("The person's email"),
});

const agent = createAgent({
  model: "openai:gpt-6.1-sol",
  tools: [],
  responseFormat: toolStrategy(ContactInfo),
});

let structuredResponse:
  | z.infer<typeof ContactInfo>
  | null
  | undefined = null;

for await (const [streamMode, chunk] of await agent.stream(
  {
    messages: [
      {
        role: "user",
        content: "Extract contact info: Alice Smith, alice@example.com",
      },
    ],
  },
  { streamMode: ["messages", "values"] },
)) {
  if (streamMode === "messages") {
    const [token] = chunk;
    for (const toolChunk of token.tool_call_chunks ?? []) {
      console.log(toolChunk.args ?? "");
    }
  } else if (streamMode === "values") {
    structuredResponse = chunk.structuredResponse;
  }
}

console.log(structuredResponse);
```

```ts Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, toolStrategy } from "langchain";
import * as z from "zod";

const ContactInfo = z.object({
  name: z.string().describe("The person's name"),
  email: z.string().describe("The person's email"),
});

const agent = createAgent({
  model: "anthropic:claude-sonnet-5",
  tools: [],
  responseFormat: toolStrategy(ContactInfo),
});

let structuredResponse:
  | z.infer<typeof ContactInfo>
  | null
  | undefined = null;

for await (const [streamMode, chunk] of await agent.stream(
  {
    messages: [
      {
        role: "user",
        content: "Extract contact info: Alice Smith, alice@example.com",
      },
    ],
  },
  { streamMode: ["messages", "values"] },
)) {
  if (streamMode === "messages") {
    const [token] = chunk;
    for (const toolChunk of token.tool_call_chunks ?? []) {
      console.log(toolChunk.args ?? "");
    }
  } else if (streamMode === "values") {
    structuredResponse = chunk.structuredResponse;
  }
}

console.log(structuredResponse);
```

```ts OpenRouter theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, toolStrategy } from "langchain";
import * as z from "zod";

const ContactInfo = z.object({
  name: z.string().describe("The person's name"),
  email: z.string().describe("The person's email"),
});

const agent = createAgent({
  model: "openrouter:z-ai/glm-5.2",
  tools: [],
  responseFormat: toolStrategy(ContactInfo),
});

let structuredResponse:
  | z.infer<typeof ContactInfo>
  | null
  | undefined = null;

for await (const [streamMode, chunk] of await agent.stream(
  {
    messages: [
      {
        role: "user",
        content: "Extract contact info: Alice Smith, alice@example.com",
      },
    ],
  },
  { streamMode: ["messages", "values"] },
)) {
  if (streamMode === "messages") {
    const [token] = chunk;
    for (const toolChunk of token.tool_call_chunks ?? []) {
      console.log(toolChunk.args ?? "");
    }
  } else if (streamMode === "values") {
    structuredResponse = chunk.structuredResponse;
  }
}

console.log(structuredResponse);
```

```ts Fireworks theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, toolStrategy } from "langchain";
import * as z from "zod";

const ContactInfo = z.object({
  name: z.string().describe("The person's name"),
  email: z.string().describe("The person's email"),
});

const agent = createAgent({
  model: "fireworks:accounts/fireworks/models/glm-5p2",
  tools: [],
  responseFormat: toolStrategy(ContactInfo),
});

let structuredResponse:
  | z.infer<typeof ContactInfo>
  | null
  | undefined = null;

for await (const [streamMode, chunk] of await agent.stream(
  {
    messages: [
      {
        role: "user",
        content: "Extract contact info: Alice Smith, alice@example.com",
      },
    ],
  },
  { streamMode: ["messages", "values"] },
)) {
  if (streamMode === "messages") {
    const [token] = chunk;
    for (const toolChunk of token.tool_call_chunks ?? []) {
      console.log(toolChunk.args ?? "");
    }
  } else if (streamMode === "values") {
    structuredResponse = chunk.structuredResponse;
  }
}

console.log(structuredResponse);
```

```ts Baseten theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, toolStrategy } from "langchain";
import * as z from "zod";

const ContactInfo = z.object({
  name: z.string().describe("The person's name"),
  email: z.string().describe("The person's email"),
});

const agent = createAgent({
  model: "baseten:zai-org/GLM-5.2",
  tools: [],
  responseFormat: toolStrategy(ContactInfo),
});

let structuredResponse:
  | z.infer<typeof ContactInfo>
  | null
  | undefined = null;

for await (const [streamMode, chunk] of await agent.stream(
  {
    messages: [
      {
        role: "user",
        content: "Extract contact info: Alice Smith, alice@example.com",
      },
    ],
  },
  { streamMode: ["messages", "values"] },
)) {
  if (streamMode === "messages") {
    const [token] = chunk;
    for (const toolChunk of token.tool_call_chunks ?? []) {
      console.log(toolChunk.args ?? "");
    }
  } else if (streamMode === "values") {
    structuredResponse = chunk.structuredResponse;
  }
}

console.log(structuredResponse);
```

```ts Ollama theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, toolStrategy } from "langchain";
import * as z from "zod";

const ContactInfo = z.object({
  name: z.string().describe("The person's name"),
  email: z.string().describe("The person's email"),
});

const agent = createAgent({
  model: "ollama:north-mini-code-1.0",
  tools: [],
  responseFormat: toolStrategy(ContactInfo),
});

let structuredResponse:
  | z.infer<typeof ContactInfo>
  | null
  | undefined = null;

for await (const [streamMode, chunk] of await agent.stream(
  {
    messages: [
      {
        role: "user",
        content: "Extract contact info: Alice Smith, alice@example.com",
      },
    ],
  },
  { streamMode: ["messages", "values"] },
)) {
  if (streamMode === "messages") {
    const [token] = chunk;
    for (const toolChunk of token.tool_call_chunks ?? []) {
      console.log(toolChunk.args ?? "");
    }
  } else if (streamMode === "values") {
    structuredResponse = chunk.structuredResponse;
  }
}

console.log(structuredResponse);
```

```ts Vercel AI Gateway theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { ChatOpenAI } from "@langchain/openai";
import { createAgent, toolStrategy } from "langchain";
import * as z from "zod";

const gatewayModel = new ChatOpenAI({
  model: "anthropic/claude-sonnet-5",
  apiKey: process.env.AI_GATEWAY_API_KEY,
  configuration: {
    baseURL: "https://ai-gateway.vercel.sh/v1",
  },
});

const ContactInfo = z.object({
  name: z.string().describe("The person's name"),
  email: z.string().describe("The person's email"),
});

const agent = createAgent({
  model: gatewayModel,
  tools: [],
  responseFormat: toolStrategy(ContactInfo),
});

let structuredResponse:
  | z.infer<typeof ContactInfo>
  | null
  | undefined = null;

for await (const [streamMode, chunk] of await agent.stream(
  {
    messages: [
      {
        role: "user",
        content: "Extract contact info: Alice Smith, alice@example.com",
      },
    ],
  },
  { streamMode: ["messages", "values"] },
)) {
  if (streamMode === "messages") {
    const [token] = chunk;
    for (const toolChunk of token.tool_call_chunks ?? []) {
      console.log(toolChunk.args ?? "");
    }
  } else if (streamMode === "values") {
    structuredResponse = chunk.structuredResponse;
  }
}

console.log(structuredResponse);
```

> [卡][View example trace](https://smith.langchain.com/public/c5f3075b-45b5-4f1e-9d87-17392f2bf4a8/r)
>
> 为此示例打开公共 LangSmith 运行。

使用[provider strategy](/oss/javascript/langchain/structured-output#provider-strategy)，从最终状态读取相同的字段。此策略不使用工具调用来返回结构化响应。

## 禁用流媒体

在某些应用程序中，您可能需要禁用给定模型的单个令牌的流式传输。这在以下情况下很有用：* 使用[multi-agent](/oss/javascript/langchain/multi-agent)系统来控制哪些代理流式传输其输出
* 混合支持流媒体和不支持流媒体的模型
* 部署到[LangSmith](/langsmith/observability)并希望阻止某些模型输出流式传输到客户端

初始化模型时设置`streaming: false`。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { ChatOpenAI } from "@langchain/openai";

const model = new ChatOpenAI({
  model: "gpt-6.1-sol",
  streaming: false,  // [!code highlight]
});
```

> [!提示]
>
> 部署到 LangSmith 时，在您不希望其输出流式传输到客户端的任何模型上设置 `streaming=False`。这是在部署之前在图形代码中配置的。

> [!注意]
>
> 并非所有聊天模型集成都支持 `streaming` 参数。如果您的型号不支持，请改用`disableStreaming: true`。此参数可通过基类在所有聊天模型上使用。

更多详情请参阅[LangGraph streaming guide](/oss/javascript/langgraph/streaming#disable-streaming-for-specific-chat-models)。

## 相关

* [Frontend streaming](/oss/javascript/langchain/frontend/overview)—使用 [⟦T72⟧](https://reference.langchain.com/javascript/langchain-react/index/useStream) 构建 React UI 以实现实时代理交互
* [Streaming with chat models](/oss/javascript/langchain/models#stream)—直接从聊天模型流式传输令牌，无需使用代理或图
* [Reasoning with chat models](/oss/javascript/langchain/models#reasoning)—配置和访问聊天模型的推理输出
* [Standard content blocks](/oss/javascript/langchain/messages#standard-content-blocks)—了解用于推理、文本和其他内容类型的标准化内容块格式
* [Streaming with human-in-the-loop](/oss/javascript/langchain/human-in-the-loop#streaming-with-human-in-the-loop)—在处理中断以供人工审核时流式传输代理进度
* [LangGraph streaming](/oss/javascript/langgraph/streaming)—高级流选项，包括 `values`、`debug` 模式和子图流

***[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langchain/streaming.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。