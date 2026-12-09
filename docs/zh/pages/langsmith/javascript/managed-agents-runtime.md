<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Managed Agents runtime | https://docs.langchain.com/langsmith/javascript/managed-agents-runtime -->

# 托管代理运行时

从代理工厂、工具和中间件接收的本机运行时类型中读取运行上下文、已验证的调用方、线程和沙箱。

代理工厂、工具和中间件挂钩各自接收一个运行时。它是本机 LangChain 或 LangGraph 运行时，添加了三个托管字段。上下文、状态和存储的工作方式与 [LangChain](/oss/javascript/langchain/runtime) 中的工作方式相同，并且您的类型检查器会看到您自己的上下文类型。

> [!注意]
>
> LangSmith 托管代理位于 [beta](/langsmith/release-stages)、[LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/javascript/managed-agents-deploy#select-a-self-hosted-instance)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

## 了解运行时类型

LangSmith 托管代理为代码运行的每个位置扩展了一种本机类型：

|代码|类型 |延伸|
| - | - | - |
|代理工厂| `ManagedServerRuntime<Context>` | `ServerRuntime` 从 `@langchain/langgraph-sdk` |
|工具| `ManagedToolRuntime<State, Context>` | `ToolRuntime` 从 `@langchain/core/tools` |
|中间件钩子| `ManagedRuntime<Context>` | `Runtime` 从 `langchain` |

类型参数遵循本机顺序，因此 `ManagedToolRuntime` 首先采用状态，然后采用上下文。这两个参数都是可选的。 `ManagedDeepAgentRuntime` 是`ManagedToolRuntime` 的别名。

每种类型都保留每个本机字段和方法，例如 `context`、`state`、`store`、`writer` 和 `toolCallId`。托管代理添加了三个字段：* **`serverInfo`**：本机服务器元数据加上经过验证的调用者。工具和中间件接收它。
* **`thread`**：运行的线程及其来自的频道对话。参见[Thread](#thread)。
* **`backend`**：线程的[sandbox](/langsmith/javascript/managed-agents-sandboxes)文件系统。 `undefined` 当项目声明没有沙箱时。

## 独立的上下文、调用者和传递者

上下文、调用者和通道传递来自不同的来源并具有不同的信任级别。运行时将它们保存在单独的字段中：

* **Context** 来自 API 调用的 `context` 参数。 LangGraph 根据您的上下文模式验证它。用它来选择行为，而不是授予访问权限。
* **服务器信息**来自[identity](/langsmith/javascript/managed-agents-identity)，它从经过验证的令牌解析调用者。 LangSmith 托管代理会剥离客户端通过 `configurable` 发送的身份密钥，因此请使用此字段进行授权。
* **通道** 来自托管的 [channel](/langsmith/javascript/managed-agents-channels) 入口，它在运行开始之前验证交付。直接 API 调用上下文中的 `channel` 键不会创建 `runtime.thread.origin`。

API 调用者在输入旁边传递上下文：

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
await client.runs.create(threadId, "support", {
  input: { messages: [{ role: "user", content: "Where is my order?" }] },
  context: { tier: "fast" },
});
```

### 处理没有上下文的通道运行通道传递不携带应用程序上下文。托管代理会在 LangGraph 验证上下文之前删除传输数据，因此所需的上下文字段不会拒绝通道运行。直接 API 运行保持本机验证。

在通道运行时，代理工厂和工具中的上下文为`undefined`，而本机中间件中的上下文为空对象。

要区分通道运行和直接运行，请检查`runtime.thread.origin`。

## 读取代理工厂中的运行时

代理工厂收到`ManagedServerRuntime`：本地[⟦T31⟧](/langsmith/graph-rebuild)加上`thread`和`backend`。要编写工厂，请参阅[Select configuration per run](/langsmith/javascript/managed-agents-agent-definition#select-configuration-per-run)。

代理服务器还调用工厂来读取模式和状态。 `accessContext` 命名操作。 [⟦T35⟧](/langsmith/graph-rebuild#access-contexts) 是 `threads.create_run` 之外的 `null`，因此从 `executionRuntime.context` 读取运行上下文。每次调用返回相同的图形结构和模式。

`thread` 可用，因此工厂可以选择每个通道的配置。 `backend`始终是`undefined`，因为工厂选择了沙箱。

## 在工具中读取运行时

用`ManagedToolRuntime`注释运行时参数：

```ts tools/check-order.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { tool } from "langchain";
import type { ManagedToolRuntime } from "managed-deepagents";
import { z } from "zod";

type AppContext = { region?: string };

export const checkOrder = tool(
  async ({ orderId }, runtime: ManagedToolRuntime<unknown, AppContext>) => {
    const principal = runtime.serverInfo?.principal;
    if (!principal) return "Sign in to check orders.";
    await runtime.thread?.origin?.channel.post?.({
      type: "content",
      content: "Checking that order now.",
    });
    const region = runtime.context?.region ?? "us";
    return `Order ${orderId} for ${principal.id} ships from ${region}.`;
  },
  {
    name: "check_order",
    description: "Check the status of an order.",
    schema: z.object({ orderId: z.string() }),
  }
);
```

当没有呼叫者解析时，`principal` 不存在，因为身份是选择加入的。 `post` 发送一条附加消息，代理的最终回复仍会自动发布。有关书写工具的更多信息，请参阅[Custom tools](/langsmith/javascript/managed-agents-tools)。

## 读取中间件中的运行时将钩子的运行时转换为 `ManagedRuntime` 以读取托管字段：

```ts middleware/log-caller.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createMiddleware } from "langchain";
import type { ManagedRuntime } from "managed-deepagents";

type AppContext = { region?: string };

export const logCaller = createMiddleware({
  name: "LogCaller",
  beforeModel: (_state, runtime) => {
    const { serverInfo, thread } = runtime as ManagedRuntime<AppContext>;
    const caller = serverInfo?.principal?.id ?? "anonymous";
    console.log(`${caller} via ${thread?.origin?.channel.provider ?? "api"}`);
    return undefined;
  },
});
```

工具调用挂钩接收`ManagedToolRuntime`。声明性子代理接收相同的托管字段。两者都不需要身份或沙箱声明。有关编写中间件的更多信息，请参阅[Custom middleware](/langsmith/javascript/managed-agents-middleware)。

## 引用托管字段

### 服务器信息

`runtime.serverInfo` 是`ManagedServerInfo`。它保留本机 `assistantId`、`graphId` 和 `user` 字段并添加调用者：

* **`principal`**：经过验证的调用者。 `id` 是呼叫者 ID，`kind` 是 `"person"`、`"service"` 或 `"channel"`，`claims` 保存令牌声明。 `claims.groups` 始终是字符串数组，`claims.email` 始终是字符串。
* **`subject`**：运行所使用的权限。 `authority` 是 `"agent"` 或 `"user"`，以及 `agent_id` 和 `user_id`。
* **`link`**：账户链接。 `status` 目前报告`"not_required"`。
* **`source`**：跑步进入的地方。 `provider` 是一个值，例如 `"http"`、`"schedule"`、`"studio"` 或 `"slack"`，以及可选的 `threadId`。

从 `principal` 读取调用者，而不是从本机 `user` 读取。有关身份提供者和声明映射，请参阅[Identity](/langsmith/javascript/managed-agents-identity)。

### 主题

`runtime.thread` 是`ManagedThread`：* **`id`**：LangGraph 线程 ID。
* **`origin`**：线程来自的频道对话，及其最新消息的`channel`和`sender`。未在没有通道消息到达的线程上设置。
* **`participants`**：线程上的人。每个都有一个`id`和一个`role`、`"owner"`或`"member"`。

> [!警告]
>
> `runtime.channel` 已弃用，并将在 `managed-deepagents` 0.11 中删除。请阅读`runtime.thread.origin.channel`。

### 频道

`runtime.thread.origin.channel` 是`RuntimeChannel`：

* **`name`**：配置的通道名称。
* **`provider`**：提供商标签，例如`"slack"`。
* **`event`**：打字传送。 `null` 在没有通道事件启动的运行中，例如 Studio 恢复。请参阅下面的事件类型。
* **`rawEvent`**：当通道提供一个时，原始提供者有效负载。对于 Slack，这是没有 HTTP 标头或触发器信封的内部 Slack 事件。恢复或计划运行可以省略它。
* **`address`**：线程的键入对话地址，例如`SlackChannelAddress`和`conversationId`以及可选的`threadTs`。存在于线程的每次运行中，包括计划的运行。 `undefined` 适用于没有输入地址的提供商，例如 `channels.http()`。需要 `managed-deepagents` 版本 0.11 或更高版本。* **`post`**：一个异步函数，用于向启动运行的会话发送消息。 `undefined` 当通道无法发送时。

`event.type` 是以下之一：

* **`message`**：一条新消息。 `messages` 保存传入消息。
* **`schedule`**：在通道发起的线程上计划运行。携带`new_thread`。
* **`user_prompt_response`**：对交互式提示的回复。带有 `action`、可选的 `value` 和可选的 `correlation_id`。参见[Agent-owned interrupts](/langsmith/javascript/managed-agents-agent-owned-interrupts)。
* **`interrupt_resume`**：挂起中断的恢复。 `resume` 保存恢复值。

`post` 接受内容消息 `{"type": "content", "content": ...}` 或本机消息 `{"type": "native", "native": ...}`。内置的 Slack 通道仅发送文本内容。默认情况下，`post` 回复开始运行的对话。

### 后端

`runtime.backend` 在线程的沙箱中读写文件。参见[Read and write sandbox files from code](/langsmith/javascript/managed-agents-sandboxes#read-and-write-sandbox-files-from-code)。

## 另请参阅

* [Runtime](/oss/javascript/langchain/runtime)
* [Rebuild graph at runtime](/langsmith/graph-rebuild)
* [Agent definition](/langsmith/javascript/managed-agents-agent-definition)
* [Custom tools](/langsmith/javascript/managed-agents-tools)
* [Custom middleware](/langsmith/javascript/managed-agents-middleware)
* [Channels](/langsmith/javascript/managed-agents-channels)
* [Identity](/langsmith/javascript/managed-agents-identity)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-runtime.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。