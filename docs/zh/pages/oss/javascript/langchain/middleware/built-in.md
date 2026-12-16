<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Prebuilt middleware | https://docs.langchain.com/oss/javascript/langchain/middleware/built-in -->

# 预构建中间件

适用于常见代理用例的预构建中间件

LangChain 为常见用例提供预构建的中间件。每个中间件均可投入生产并可根据您的特定需求进行配置。

> [!注意]
>
> 使用 [Deep Agents](/oss/javascript/deepagents/overview) (`create_deep_agent` / `createDeepAgent`)？中间件是通过 [customization](/oss/javascript/deepagents/customization#middleware) API 添加的。

## 与提供商无关的中间件

以下中间件适用于任何 LLM 提供商：

|中间件|描述 |
| - | - |
| [Tool retry](#tool-retry) |使用指数退避自动重试失败的工具调用。 |
| [Model retry](#model-retry) |使用指数退避自动重试失败的模型调用。 |
| [Model fallback](#model-fallback) |当主模型出现故障时，自动回退到替代模型。 |
| [Model refusal](#model-refusal) |当模型拒绝时抛出错误，而不是将拒绝视为最终答案。 |
| [Summarization](#summarization) |当接近令牌限制时自动总结对话历史记录。 |
| [Human-in-the-loop](#human-in-the-loop) |暂停执行以供人工批准工具调用。 |
| [Model call limit](#model-call-limit) |限制模型调用次数，防止成本过高。 |
| [Tool call limit](#tool-call-limit) |通过限制调用计数来控制工具执行。 |
| [PII detection](#pii-detection) |检测和处理个人身份信息 (PII)。 || [To-do list](#to-do-list) |为代理配备任务规划和跟踪功能。 |
| [LLM tool selector](#llm-tool-selector) |在调用主模型之前，使用LLM选择相关工具。 |
| [Provider tool search](#provider-tool-search) |将工具推迟到提供商的服务器端工具搜索后面，按需显示它们。 |
| [Filesystem](#filesystem-middleware) |为代理提供用于存储上下文和长期记忆的文件系统。 |
| [Subagent middleware](#subagent) |添加生成子代理的能力。 |
| [Context editing](#context-editing) |通过修剪或清除工具的使用来管理对话上下文。 |
| [LLM tool emulator](#llm-tool-emulator) |使用 LLM 模拟工具执行以进行测试。 |

### 工具错误

### 工具重试

使用可配置的指数退避自动重试失败的工具调用。工具重试对于以下情况很有用：

* 处理外部 API 调用中的瞬时故障。
* 提高依赖网络的工具的可靠性。
* 构建能够优雅地处理临时错误的弹性代理。

**API参考：** [⟦T50⟧](https://reference.langchain.com/javascript/langchain/index/toolRetryMiddleware)

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, toolRetryMiddleware } from "langchain";

const agent = createAgent({
  model: "gpt-6.1-sol",
  tools: [searchTool, databaseTool],
  middleware: [
    toolRetryMiddleware({
      maxRetries: 3,
      backoffFactor: 2.0,
      initialDelayMs: 1000,
    }),
  ],
});
```> [手风琴] 配置选项
>
> **最大重试次数** `number`（默认值：2）
>
> 首次呼叫后的最大重试次数（默认为总共 3 次尝试）。必须 >= 0。
>
> **工具** `(ClientTool | ServerTool | string)[]`
>
> 要应用重试逻辑的可选工具或工具名称数组。可以是 `BaseTool` 实例列表或工具名称字符串。如果`undefined`，则适用于所有工具。
>
> **retryOn** `((error: Error) =\> boolean) | (new (...args: any[]) =\> Error)[]` （默认值：(error) => getRetryable(error) ?? true)
>
> 要重试的错误构造函数数组，或者是接受错误并在应该重试时返回 `true` 的函数。对于 `langchain>=1.5.9`，默认情况下不再重试标记为不可重试的错误。重试所有其他错误。
>
> **onFailure** `'error' | 'continue' | ((error: Error) =\> string)`（默认：继续）
>
> 所有重试都用尽时的行为。选项：
>
> * `'continue'`（默认）- 返回包含错误详细信息的 `ToolMessage`，允许 LLM 处理故障并可能恢复
> * `'error'` - 重新引发异常，停止代理执行
> * 自定义函数 - 接受异常并返回`ToolMessage`内容字符串的函数，允许自定义错误格式
>> **弃用的值：** `'raise'`（使用 `'error'` 代替）和 `'return_message'`（使用 `'continue'` 代替）。这些已弃用的值仍然有效，但会显示警告。
>
> **退避系数** `number`（默认值：2.0）
>
> 指数退避乘数。每次重试都会等待 `initialDelayMs * (backoffFactor ** retryNumber)` 毫秒。设置为 `0.0` 以获得恒定延迟。必须 >= 0。
>
> **初始延迟Ms** `number`（默认：1000）
>
> 第一次重试之前的初始延迟（以毫秒为单位）。必须 >= 0。
>
> **maxDelayMs** `number`（默认：60000）
>
> 重试之间的最大延迟（以毫秒为单位）（限制指数退避增长）。必须 >= 0。
>
> **抖动** `boolean`（默认值：true）
>
> 是否添加随机抖动（`±25%`）进行延迟以避免雷群> [手风琴] 完整示例
>
> 中间件通过指数退避自动重试失败的工具调用。
>
> **关键配置：**
>
> * `maxRetries` - 重试次数（默认值：2）
> * `backoffFactor` - 指数退避乘数（默认值：2.0）
> * `initialDelayMs` - 启动延迟（以毫秒为单位）（默认值：1000ms）
> * `maxDelayMs` - 延迟增长上限（默认值：60000ms）
> * `jitter` - 添加随机变化（默认值：true）
>
> **故障处理：**
>
> * `onFailure: "continue"` (默认) - 返回错误消息
> * `onFailure: "error"` - 重新引发异常
> * 自定义函数-返回错误消息的函数
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { createAgent, toolRetryMiddleware } from "langchain";
> import { tool } from "@langchain/core/tools";
> import { z } from "zod";
>
> // Basic usage with default settings (2 retries, exponential backoff)
> const agent = createAgent({
>   model: "gpt-6.1-sol",
>   tools: [searchTool, databaseTool],
>   middleware: [toolRetryMiddleware()],
> });
>
> // Retry specific exceptions only
> const retry = toolRetryMiddleware({
>   maxRetries: 4,
>   retryOn: [TimeoutError, NetworkError],
>   backoffFactor: 1.5,
> });
>
> // Custom exception filtering
> function shouldRetry(error: Error): boolean {
>   // Only retry on 5xx errors
>   if (error.name === "HTTPError" && "statusCode" in error) {
>     const statusCode = (error as any).statusCode;
>     return 500 <= statusCode && statusCode < 600;
>   }
>   return false;
> }
>
> const retryWithFilter = toolRetryMiddleware({
>   maxRetries: 3,
>   retryOn: shouldRetry,
> });
>
> // Apply to specific tools with custom error handling
> const formatError = (error: Error) =>
>   "Database temporarily unavailable. Please try again later.";
>
> const retrySpecificTools = toolRetryMiddleware({
>   maxRetries: 4,
>   tools: ["search_database"],
>   onFailure: formatError,
> });
>
> // Apply to specific tools using BaseTool instances
> const searchDatabase = tool(
>   async ({ query }) => {
>     // Search implementation
>     return results;
>   },
>   {
>     name: "search_database",
>     description: "Search the database",
>     schema: z.object({ query: z.string() }),
>   }
> );
>
> const retryWithToolInstance = toolRetryMiddleware({
>   maxRetries: 4,
>   tools: [searchDatabase], // Pass BaseTool instance
> });
>
> // Constant backoff (no exponential growth)
> const constantBackoff = toolRetryMiddleware({
>   maxRetries: 5,
>   backoffFactor: 0.0, // No exponential growth
>   initialDelayMs: 2000, // Always wait 2 seconds
> });
>
> // Raise exception on failure
> const strictRetry = toolRetryMiddleware({
>   maxRetries: 2,
>   onFailure: "error", // Re-raise exception instead of returning message
> });
> ```

#### 将错误标记为可重试

> [!注意]
>
> 需要 `@langchain/core>=1.2.8` 和 `langchain>=1.5.9`。

在抛出错误之前标记错误，重试中间件会尊重该判决。这可以防止重试花费在重复重复的失败上，例如无效的输入或拒绝的凭据。

使用`@langchain/core/errors`中的`stampRetryable`：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { stampRetryable } from "@langchain/core/errors";
import { tool } from "@langchain/core/tools";
import { z } from "zod";

const lookupRecord = tool(
  async ({ id }) => {
    const response = await fetch(`https://api.example.com/records/${id}`);

    if (response.status === 422) {
      // Retrying the same identifier fails the same way
      throw stampRetryable(new Error("Malformed record identifier"), false);
    }
    if (response.status === 503) {
      throw stampRetryable(new Error("Record service unavailable"), true);
    }

    return response.json();
  },
  {
    name: "lookup_record",
    description: "Look up a record by identifier",
    schema: z.object({ id: z.string() }),
  }
);
```

对于在另一次尝试中无法成功的失败，传递 `false`；对于暂时性失败，传递 `true`。您未标记的错误将被重试，因此现有工具将保持其当前行为。标记错误不会改变其类型或形状，因此 `instanceof` 检查它会继续工作。要读回标记，请调用 `getRetryable(error)`，当错误从未被标记时，它会返回 `true`、`false` 或 `undefined`。

聊天模型集成已经标记了它们识别的故障，因此您不需要自己标记这些故障。以下内容在第一次尝试时失败，而不是消耗重试：

* **身份验证失败**：API 密钥丢失、无效或过期。
* **权限被拒绝**：有效凭据无法访问所请求的资源。
* **未知型号**：提供商无法识别的型号标识符。
* **上下文窗口溢出**：输入长度超过模型接受的长度。
* **无效的工具结果**：格式错误的工具结果块。
* **有效负载太大**：提供商因大小而拒绝的请求正文。
* **耗尽配额**：计费或使用限制，而不是速率限制。
* **取消的调用**：请求通过中止信号停止。

速率限制、超时和服务器错误保持可重试。提供者无法识别的任何内容都不会被标记，并像以前一样重试。

### 模型重试使用可配置的指数退避自动重试失败的模型调用。模型重试对于以下情况很有用：

* 处理模型 API 调用中的瞬时故障。
* 提高网络相关模型请求的可靠性。
* 构建有弹性的代理，可以优雅地处理临时模型错误。

**API参考：** [⟦T92⟧](https://reference.langchain.com/javascript/langchain/index/modelRetryMiddleware)

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, modelRetryMiddleware } from "langchain";

const agent = createAgent({
  model: "gpt-6.1-sol",
  tools: [searchTool, databaseTool],
  middleware: [
    modelRetryMiddleware({
      maxRetries: 3,
      backoffFactor: 2.0,
      initialDelayMs: 1000,
    }),
  ],
});
```

> [手风琴] 配置选项
>
> **最大重试次数** `number`（默认值：2）
>
> 首次呼叫后的最大重试次数（默认为总共 3 次尝试）。必须 >= 0。
>
> **retryOn** `((error: Error) =\> boolean) | (new (...args: any[]) =\> Error)[]` （默认值：(error) => getRetryable(error) ?? true)
>
> 一个要重试的错误构造函数数组，或者一个接受错误并在应该重试时返回 `true` 的函数。使用`langchain>=1.5.9`，默认情况下不再重试标记为不可重试的错误。重试所有其他错误。
>
> **onFailure** `'error' | 'continue' | ((error: Error) =\> string)` （默认：继续）
>
> 所有重试都用尽时的行为。选项：
>
> * `'continue'`（默认）- 返回包含错误详细信息的 `AIMessage`，允许代理优雅地处理故障
> * `'error'` - 重新引发异常，停止代理执行> * 自定义函数 - 接受异常并返回`AIMessage`内容字符串的函数，允许自定义错误格式
>
> **退避系数** `number`（默认值：2.0）
>
> 指数退避乘数。每次重试都会等待 `initialDelayMs * (backoffFactor ** retryNumber)` 毫秒。设置为 `0.0` 以获得恒定延迟。必须 >= 0。
>
> **initialDelayMs** `number`（默认：1000）
>
> 第一次重试之前的初始延迟（以毫秒为单位）。必须 >= 0。
>
> **maxDelayMs** `number`（默认：60000）
>
> 重试之间的最大延迟（以毫秒为单位）（限制指数退避增长）。必须 >= 0。
>
> **抖动** `boolean`（默认值：true）
>
> 是否添加随机抖动（`±25%`）进行延迟以避免雷群

> [手风琴] 完整示例
>
> 中间件通过指数退避自动重试失败的模型调用。
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { createAgent, modelRetryMiddleware } from "langchain";
>
> // Basic usage with default settings (2 retries, exponential backoff)
> const agent = createAgent({
>   model: "gpt-6.1-sol",
>   tools: [searchTool],
>   middleware: [modelRetryMiddleware()],
> });
>
> class TimeoutError extends Error {
>     // ...
> }
> class NetworkError extends Error {
>     // ...
> }
>
> // Retry specific exceptions only
> const retry = modelRetryMiddleware({
>   maxRetries: 4,
>   retryOn: [TimeoutError, NetworkError],
>   backoffFactor: 1.5,
> });
>
> // Custom exception filtering
> function shouldRetry(error: Error): boolean {
>   // Only retry on rate limit errors
>   if (error.name === "RateLimitError") {
>     return true;
>   }
>   // Or check for specific HTTP status codes
>   if (error.name === "HTTPError" && "statusCode" in error) {
>     const statusCode = (error as any).statusCode;
>     return statusCode === 429 || statusCode === 503;
>   }
>   return false;
> }
>
> const retryWithFilter = modelRetryMiddleware({
>   maxRetries: 3,
>   retryOn: shouldRetry,
> });
>
> // Return error message instead of raising
> const retryContinue = modelRetryMiddleware({
>   maxRetries: 4,
>   onFailure: "continue", // Return AIMessage with error instead of throwing
> });
>
> // Custom error message formatting
> const formatError = (error: Error) =>
>   `Model call failed: ${error.message}. Please try again later.`;
>
> const retryWithFormatter = modelRetryMiddleware({
>   maxRetries: 4,
>   onFailure: formatError,
> });
>
> // Constant backoff (no exponential growth)
> const constantBackoff = modelRetryMiddleware({
>   maxRetries: 5,
>   backoffFactor: 0.0, // No exponential growth
>   initialDelayMs: 2000, // Always wait 2 seconds
> });
>
> // Raise exception on failure
> const strictRetry = modelRetryMiddleware({
>   maxRetries: 2,
>   onFailure: "error", // Re-raise exception instead of returning message
> });
> ```

### 模型后备

当主要模型失败时自动回退到替代模型。模型回退对于以下情况很有用：

* 构建处理模型中断的弹性代理。
* 通过使用更便宜的型号来优化成本。
* OpenAI、Anthropic 等提供者冗余。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, modelFallbackMiddleware } from "langchain";

const agent = createAgent({
  model: "gpt-6.1-sol",
  tools: [],
  middleware: [
    modelFallbackMiddleware(
      "gpt-5.4-mini",
      "claude-sonnet-4-6"
    ),
  ],
});
```> [手风琴] 配置选项
>
> 中间件按顺序接受表示后备模型的可变数量的字符串参数：
>
> **...型号** `string[]` *必填*
>
> 当主模型失败时按顺序尝试一个或多个后备模型字符串
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> modelFallbackMiddleware(
>   "first-fallback-model",
>   "second-fallback-model",
>   // ... more models
> )
> ```

### 模特拒绝

> [!注意]
>
> `modelRefusalMiddleware` 需要 `langchain>=1.6.4`。

当模型拒绝时抛出[⟦T112⟧](https://reference.langchain.com/javascript/langchain-core/errors/ModelRefusalError)，而不是将拒绝作为代理的最终答案返回。提供商将拒绝（例如安全政策拒绝）报告为成功的响应。如果没有这个中间件，代理运行就会像成功一样结束。模型拒绝对于以下情况很有用：

* 当模型拒绝时，运行明显失败。
* 使用 [Model fallback](#model-fallback) 在另一个模型上重试被拒绝的请求。

中间件检查每个模型响应是否有 [⟦T113⟧ content block](/oss/javascript/langchain/messages#content-block-reference)，其中 OpenAI、Anthropic 和 Gemini 模型生成。它还捕获在结构化`responseFormat`下无法解析的拒绝。它不会检测模型以普通文本形式写入的拒绝。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import {
  createAgent,
  modelFallbackMiddleware,
  modelRefusalMiddleware,
} from "langchain";

const agent = createAgent({
  model: "claude-sonnet-5-5",
  tools: [],
  middleware: [
    modelFallbackMiddleware("openai:gpt-6.1-sol"),
    modelRefusalMiddleware(),
  ],
});
```将 [⟦T115⟧](https://reference.langchain.com/javascript/langchain/index/modelRefusalMiddleware) 列在 [⟦T116⟧](https://reference.langchain.com/javascript/langchain/index/modelFallbackMiddleware) 之后，以便回退捕获错误并重试下一个模型。 `modelRetryMiddleware` 不会重试拒绝。使用默认的`onFailure: "continue"`，它返回错误作为最终答案。将其列在`modelRefusalMiddleware`之后，或设置`onFailure: "error"`。流式传输时，模型在拒绝之前发送的文本可以在中间件抛出之前到达客户端。

#### 处理拒绝

选择模型拒绝时您的应用程序如何响应：

> [手风琴] 捕获错误并继续
>
> 在调用代理的地方捕获[⟦T121⟧](https://reference.langchain.com/javascript/langchain-core/errors/ModelRefusalError)。拒绝的回复不会保存到线程中，因此下一条消息会在相同模型或不同模型上正常继续对话：
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { createAgent, modelRefusalMiddleware } from "langchain";
> import { ModelRefusalError } from "@langchain/core/errors";
> import { MemorySaver } from "@langchain/langgraph";
>
> const agent = createAgent({
>   model: "claude-sonnet-5-5",
>   tools: [],
>   middleware: [modelRefusalMiddleware()],
>   checkpointer: new MemorySaver(),
> });
> const config = { configurable: { thread_id: "1" } };
>
> try {
>   await agent.invoke({ messages: [{ role: "user", content: "..." }] }, config);
> } catch (error) {
>   if (!ModelRefusalError.isInstance(error)) throw error;
>   console.log(error.message); // Tell the user the request was refused
> }
>
> // The thread is still usable
> await agent.invoke(
>   { messages: [{ role: "user", content: "Try something else" }] },
>   config
> );
> ```

> [手风琴] 回退到另一个模型
>
> 将 [⟦T122⟧](https://reference.langchain.com/javascript/langchain/index/modelFallbackMiddleware) 列在 `modelRefusalMiddleware` 之前，如上例所示。当模型拒绝时，后备中间件会在下一个模型上重试请求，该模型可以来自同一提供商，也可以来自不同的提供商。后备模型仍然可以拒绝相同的请求。当每个模型都拒绝时，将此与其他选项之一结合起来。> [accordion] 回退后回复用户
>
> 要回复用户而不是在每个模型拒绝时运行失败，请在 `modelFallbackMiddleware` 之前添加一个捕获错误的中间件：
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import {
>   AIMessage,
>   createAgent,
>   createMiddleware,
>   modelFallbackMiddleware,
>   modelRefusalMiddleware,
> } from "langchain";
> import { ModelRefusalError } from "@langchain/core/errors";
>
> const replyOnRefusal = createMiddleware({
>   name: "replyOnRefusal",
>   wrapModelCall: async (request, handler) => {
>     try {
>       return await handler(request);
>     } catch (error) {
>       if (!ModelRefusalError.isInstance(error)) throw error;
>       // Every model refused: reply to the user instead of failing the run
>       return new AIMessage("I cannot help with that request.");
>     }
>   },
> });
>
> const agent = createAgent({
>   model: "claude-sonnet-5-5",
>   tools: [],
>   middleware: [
>     replyOnRefusal,
>     modelFallbackMiddleware("openai:gpt-6.1-sol"),
>     modelRefusalMiddleware(),
>   ],
> });
> ```
>
> 当`claude-sonnet-5-5`拒绝时，请求退回到`gpt-6.1-sol`。如果该模型也拒绝，`replyOnRefusal` 返回消息。

> [手风琴] 编写自定义处理
>
> 对于其他处理，例如在状态中记录拒绝或调用 `interrupt()` 询问人员如何继续，请跳过 `modelRefusalMiddleware` 并在您自己的中间件中检查每个响应是否有 [⟦T130⟧ content block](/oss/javascript/langchain/messages#content-block-reference)。参见[Custom middleware](/oss/javascript/langchain/middleware/custom)。

### 总结

当接近令牌限制时自动总结对话历史记录，保留最近的消息，同时压缩旧的上下文。总结对于以下方面很有用：

* 超出上下文窗口的长时间运行的对话。
* 具有丰富历史的多轮对话。
* 保留完整对话上下文很重要的应用程序。> [!注意]
>
> 摘要是面向文本的上下文压缩。它不会调整大小、缩减采样或以其他方式压缩图像/音频/视频有效负载。 `keep` 保留的最新消息仍然包含其原始多模式块，而汇总的旧多模式消息仅由生成的文本摘要表示。对于图像较多的应用程序，将媒体存储在文件系统或对象存储中，并通过消息历史记录传递 URL 或文件引用。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, summarizationMiddleware } from "langchain";

const agent = createAgent({
  model: "gpt-6.1-sol",
  tools: [weatherTool, calculatorTool],
  middleware: [
    summarizationMiddleware({
      model: "gpt-5.4-mini",
      trigger: { tokens: 4000 },
      keep: { messages: 20 },
    }),
  ],
});
```

> [手风琴] 配置选项
>
>> [!提示]
>>
>> `trigger` 和 `keep` 的`fraction` 条件（如下所示）依赖于聊天模型的 [profile data](/oss/javascript/langchain/models#model-profiles)。如果数据不可用，请使用其他条件或手动指定：
>>
>> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > const customProfile: ModelProfile = {
> >     maxInputTokens: 100_000,
> >     // ...
> > }
> > model = await initChatModel("...", {
> >     profile: customProfile,
> > });
> > ```
>
> **型号** `string | BaseChatModel` *必填*
>
> 用于生成摘要的模型。可以是模型标识符字符串（例如，`'openai:gpt-5.4-mini'`）或`BaseChatModel`实例。
>
> **触发** `object | object[]`
>
> 触发汇总的条件。可以是：
>
> * **单一条件（AND 逻辑）：** 必须同时满足所有属性的单个对象。
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
>   // Trigger when tokens >= 4000 AND messages >= 10
>   trigger: { tokens: 4000, messages: 10 }
>   ```
>
> * **多个条件（OR 逻辑）：** 条件对象数组。当任何对象的条件满足时，就会触发汇总。
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
>   // Trigger when tokens >= 3000 OR messages >= 6
>   trigger: [{ tokens: 3000 }, { messages: 6 }]
>   ```
>> 每个条件可以包括：
>
> * `fraction`（数字）：模型上下文大小的分数 (0-1)
> * `tokens` (number): 绝对令牌数
> * `messages` (number): 消息计数
>
> 每个条件必须至少指定一个属性。如果未提供，则不会自动触发摘要。
>
> **保留** `object`（默认：\{messages: 20}）
>
> 总结后要保留多少上下文。准确指定以下之一：
>
> * `fraction`（数字）：要保留的模型上下文大小的分数 (0-1)
> * `tokens`（数字）：要保留的绝对令牌计数
> * `messages`（数字）：要保留的最近消息数
>
> **令牌计数器** `function`
>
> 自定义令牌计数功能。默认为基于字符的计数。
>
> **摘要提示** `string`
>
> 自定义摘要提示模板。如果未指定，则使用内置模板。模板应包含 `{messages}` 占位符，用于插入对话历史记录。
>
> **trimTokensToSummarize** `number`（默认值：4000）
>
> 生成摘要时要包含的最大标记数。在汇总之前，消息将被修剪以适应此限制。
>
> **摘要前缀** `string`
>> 添加到摘要消息的前缀。如果未提供，则使用默认前缀。
>
> **maxTokensBeforeSummary** `number` *已弃用*
>
> **已弃用：** 使用 `trigger: { tokens: value }` 代替。触发汇总的令牌阈值。
>
> **messagesToKeep** `number` *已弃用*
>
> **已弃用：** 使用 `keep: { messages: value }` 代替。要保留的最近消息。

> [手风琴] 完整示例
>
> 汇总中间件监视消息令牌计数，并在达到阈值时自动汇总旧消息。
>
> **触发条件**控制汇总何时运行：
>
> * 满足该阈值时触发单个阈值
> * 具有多个阈值的触发子句仅在满足所有阈值时触发（AND 逻辑）
> * 触发条件列表，任意一项满足时触发（OR逻辑）
> * 每个阈值可以使用`fraction`（模型上下文大小）、`tokens`（绝对计数）或`messages`（消息计数）
>
> **保留条件** 控制要保留多少上下文（准确指定一个）：
>
> * `fraction` - 要保留的模型上下文大小的分数
> * `tokens` - 要保留的绝对令牌计数
> * `messages` - 要保留的最近消息数
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { createAgent, summarizationMiddleware } from "langchain";
>
> // Single condition (AND logic): trigger if tokens >= 4000 AND messages >= 10
> const agent = createAgent({
>   model: "gpt-6.1-sol",
>   tools: [weatherTool, calculatorTool],
>   middleware: [
>     summarizationMiddleware({
>       model: "gpt-5.4-mini",
>       trigger: { tokens: 4000, messages: 10 },
>       keep: { messages: 20 },
>     }),
>   ],
> });
>
> // Multiple conditions (OR logic): trigger if tokens >= 3000 OR messages >= 6
> const agent2 = createAgent({
>   model: "gpt-6.1-sol",
>   tools: [weatherTool, calculatorTool],
>   middleware: [
>     summarizationMiddleware({
>       model: "gpt-5.4-mini",
>       trigger: [
>         { tokens: 3000 },
>         { messages: 6 },
>       ],
>       keep: { messages: 20 },
>     }),
>   ],
> });
>
> // Using fractional limits
> const agent3 = createAgent({
>   model: "gpt-6.1-sol",
>   tools: [weatherTool, calculatorTool],
>   middleware: [
>     summarizationMiddleware({
>       model: "gpt-5.4-mini",
>       trigger: { fraction: 0.8 },
>       keep: { fraction: 0.3 },
>     }),
>   ],
> });
> ```

### 人机交互在执行之前暂停代理执行，以便人工批准、编辑或拒绝工具调用。 [Human-in-the-loop](/oss/javascript/langchain/human-in-the-loop) 适用于以下情况：

* 需要人工批准的高风险操作（例如数据库写入、金融交易）。
* 强制进行人工监督的合规工作流程。
* 长时间运行的对话，人工反馈指导代理。

默认情况下，中间件每个模型轮暂停一次。将 `interruptMode: "per_call"` 设置为每次工具调用暂停一次，每个中断均由其 ID 应答。参见[Set the interrupt mode](/oss/javascript/langchain/human-in-the-loop#set-the-interrupt-mode)。

> [!警告]
>
> 人机循环中间件需要 [checkpointer](/oss/javascript/langgraph/checkpointers#checkpoints) 来维持中断状态。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, humanInTheLoopMiddleware } from "langchain";

function readEmailTool(emailId: string): string {
  /** Mock function to read an email by its ID. */
  return `Email content for ID: ${emailId}`;
}

function sendEmailTool(recipient: string, subject: string, body: string): string {
  /** Mock function to send an email. */
  return `Email sent to ${recipient} with subject '${subject}'`;
}

const agent = createAgent({
  model: "gpt-6.1-sol",
  tools: [readEmailTool, sendEmailTool],
  middleware: [
    humanInTheLoopMiddleware({
      interruptOn: {
        sendEmailTool: {
          allowedDecisions: ["approve", "edit", "reject"],
        },
        readEmailTool: false,
      }
    })
  ]
});
```

> [!提示]
>
> 有关完整示例、配置选项和集成模式，请参阅 [Human-in-the-loop documentation](/oss/javascript/langchain/human-in-the-loop)。

观看这个 [video guide](https://www.youtube.com/watch?v=tdOeUVERukA) 演示人机循环中间件行为。

### 模型调用限制

限制模型调用的数量，以防止无限循环或过高的成本。模型调用限制对于以下情况很有用：

* 防止失控的代理进行过多的 API 调用。
* 对生产部署实施成本控制。
* 测试座席在特定呼叫预算内的行为。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, modelCallLimitMiddleware } from "langchain";
import { MemorySaver } from "@langchain/langgraph";

const agent = createAgent({
  model: "gpt-6.1-sol",
  checkpointer: new MemorySaver(), // Required for thread limiting
  tools: [],
  middleware: [
    modelCallLimitMiddleware({
      threadLimit: 10,
      runLimit: 5,
      exitBehavior: "end",
    }),
  ],
});
```

观看这个 [video guide](https://www.youtube.com/watch?v=x5jLQTFXR0Y) 演示模型调用限制中间件行为。> [手风琴] 配置选项
>
> **线程限制** `number`
>
> 线程中所有运行的最大模型调用数。默认为无限制。
>
> **运行限制** `number`
>
> 每次调用的最大模型调用数。默认为无限制。
>
> **exitBehavior** `string`（默认：结束）
>
> 达到限制时的行为。选项：`'end'`（优雅终止）或`'error'`（抛出异常）

### 工具调用限制

通过限制工具调用的数量来控制代理执行，无论是在所有工具中全局还是针对特定工具。工具调用限制对于以下用途很有用：

* 防止过度调用昂贵的外部 API。
* 限制网络搜索或数据库查询。
* 对特定工具的使用实施速率限制。
* 防止代理失控循环。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, toolCallLimitMiddleware } from "langchain";

const agent = createAgent({
  model: "gpt-6.1-sol",
  tools: [searchTool, databaseTool],
  middleware: [
    toolCallLimitMiddleware({ threadLimit: 20, runLimit: 10 }),
    toolCallLimitMiddleware({
      toolName: "search",
      threadLimit: 5,
      runLimit: 3,
    }),
  ],
});
```

观看这个 [video guide](https://www.youtube.com/watch?v=oL6am5UqODY) 演示工具调用限制中间件行为。> [手风琴] 配置选项
>
> **工具名称** `string`
>
> 要限制的特定工具的名称。如果未提供，限制适用于**全球所有工具**。
>
> **线程限制** `number`
>
> 线程（对话）中所有运行的最大工具调用数。在具有相同线程 ID 的多次调用中保持不变。需要检查指针来维护状态。 `undefined`表示无线程限制。
>
> **运行限制** `number`
>
> 每次调用的最大工具调用数（一条用户消息 → 响应周期）。每条新用户消息都会重置。 `undefined` 表示无运行限制。
>
> **注意：** 必须至少指定 `threadLimit` 或 `runLimit` 之一。
>
> **退出行为** `string`（默认：继续）
>
> 达到限制时的行为：
>
> * `'continue'`（默认）- 使用错误消息阻止超出的工具调用，让其他工具和模型继续。模型根据错误消息决定何时结束。
> * `'error'` - 抛出`ToolCallLimitExceededError`异常，立即停止执行
> * `'end'` - 立即停止执行，并针对超出的工具调用发出 ToolMessage 和 AI 消息。仅在限制单个工具时有效；如果其他工具有待处理的调用，则会抛出错误。> [手风琴] 完整示例
>
> 通过以下方式指定限制：
>
> * **线程限制** - 对话中所有运行的最大调用数（需要检查点）
> * **运行限制** - 每次调用的最大调用次数（每轮重置）
>
> 退出行为：
>
> * `'continue'`（默认）- 阻止超出的呼叫并显示错误消息，座席继续
> * `'error'` - 立即引发异常
> * `'end'` - 使用 ToolMessage + AI 消息停止（仅限单工具场景）
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { createAgent, toolCallLimitMiddleware } from "langchain";
>
> const globalLimiter = toolCallLimitMiddleware({ threadLimit: 20, runLimit: 10 });
> const searchLimiter = toolCallLimitMiddleware({ toolName: "search", threadLimit: 5, runLimit: 3 });
> const databaseLimiter = toolCallLimitMiddleware({ toolName: "query_database", threadLimit: 10 });
> const strictLimiter = toolCallLimitMiddleware({ toolName: "scrape_webpage", runLimit: 2, exitBehavior: "error" });
>
> const agent = createAgent({
>   model: "gpt-6.1-sol",
>   tools: [searchTool, databaseTool, scraperTool],
>   middleware: [globalLimiter, searchLimiter, databaseLimiter, strictLimiter],
> });
> ```

### PII 检测

使用可配置策略检测和处理对话中的个人身份信息 (PII)。 PII 检测有以下用途：

* 具有合规性要求的医疗保健和金融应用。
* 需要清理日志的客户服务代理。
* 任何处理敏感用户数据的应用程序。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, piiMiddleware } from "langchain";

const agent = createAgent({
  model: "gpt-6.1-sol",
  tools: [],
  middleware: [
    piiMiddleware("email", { strategy: "redact", applyToInput: true }),
    piiMiddleware("credit_card", { strategy: "mask", applyToInput: true }),
  ],
});
```

#### 自定义 PII 类型

您可以通过提供 `detector` 参数来创建自定义 PII 类型。这使您可以检测内置类型之外的特定于您的用例的模式。

**创建自定义检测器的三种方法：**

1. **Regex模式字符串** - 简单模式匹配

2. **RegExp 对象** - 对正则表达式标志的更多控制

3. **自定义函数** - 带验证的复杂检测逻辑```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, piiMiddleware, type PIIMatch } from "langchain";

// Method 1: Regex pattern string
const agent1 = createAgent({
  model: "gpt-6.1-sol",
  tools: [],
  middleware: [
    piiMiddleware("api_key", {
      detector: "sk-[a-zA-Z0-9]{32}",
      strategy: "block",
    }),
  ],
});

// Method 2: RegExp object
const agent2 = createAgent({
  model: "gpt-6.1-sol",
  tools: [],
  middleware: [
    piiMiddleware("phone_number", {
      detector: /\+?\d{1,3}[\s.-]?\d{3,4}[\s.-]?\d{4}/,
      strategy: "mask",
    }),
  ],
});

// Method 3: Custom detector function
function detectSSN(content: string): PIIMatch[] {
  const matches: PIIMatch[] = [];
  const pattern = /\d{3}-\d{2}-\d{4}/g;
  let match: RegExpExecArray | null;

  while ((match = pattern.exec(content)) !== null) {
    const ssn = match[0];
    // Validate: first 3 digits shouldn't be 000, 666, or 900-999
    const firstThree = parseInt(ssn.substring(0, 3), 10);
    if (firstThree !== 0 && firstThree !== 666 && !(firstThree >= 900 && firstThree <= 999)) {
      matches.push({
        text: ssn,
        start: match.index ?? 0,
        end: (match.index ?? 0) + ssn.length,
      });
    }
  }
  return matches;
}

const agent3 = createAgent({
  model: "gpt-6.1-sol",
  tools: [],
  middleware: [
    piiMiddleware("ssn", {
      detector: detectSSN,
      strategy: "hash",
    }),
  ],
});
```

**自定义检测器函数签名：**

检测器函数必须接受字符串（内容）并返回匹配项：

返回 `PIIMatch` 对象的数组：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
interface PIIMatch {
  text: string;    // The matched text
  start: number;   // Start index in content
  end: number;      // End index in content
}

function detector(content: string): PIIMatch[] {
  return [
    { text: "matched_text", start: 0, end: 12 },
    // ... more matches
  ];
}
```

> [!提示]
>
> 对于定制探测器：
>
> * 对简单模式使用正则表达式字符串
> * 当需要标志时使用 RegExp 对象（例如，不区分大小写的匹配）
> * 当您需要模式匹配之外的验证逻辑时，请使用自定义函数
> * 自定义函数让您完全控制检测逻辑并可以实现复杂的验证规则> [手风琴] 配置选项
>
> **piiType** `string` *必填*
>
> 要检测的 PII 类型。可以是内置类型（`email`、`credit_card`、`ip`、`mac_address`、`url`）或自定义类型名称。
>
> **策略** `string`（默认：编辑）
>
> 如何处理检测到的 PII。选项：
>
> * `'block'` - 检测到时抛出错误
> * `'redact'` - 替换为 `[REDACTED_TYPE]`
> * `'mask'` - 部分屏蔽（例如，`****-****-****-1234`）
> * `'hash'` - 替换为确定性哈希（例如，`<email_hash:a1b2c3d4>`）
>
> **探测器** `RegExp | string | function`
>
> 定制探测器。可以是：
>
> * `RegExp` - 用于匹配的正则表达式模式
> * `string` - 正则表达式模式字符串（例如，`"sk-[a-zA-Z0-9]{32}"`）
> * `function` - 自定义探测器功能`(content: string) => PIIMatch[]`
>
> 如果未提供，则使用 PII 类型的内置检测器。
>
> **applyToInput** `boolean` （默认值：true）
>
> 模型调用前查看用户留言
>
> **applyToOutput** `boolean` （默认值： false）
>
> 模型调用后查看AI消息
>
> **applyToToolResults** `boolean` （默认值： false）
>
> 执行后检查工具结果消息

### 待办事项列表

为代理配备任务规划和跟踪功能，以执行复杂的多步骤任务。待办事项列表对于以下用途很有用：* 复杂的多步骤任务需要跨多个工具进行协调。
* 长期运行的操作，其中进度可见性非常重要。

> [!注意]
>
> 该中间件自动为座席提供`write_todos`工具和系统提示，以指导有效的任务规划。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, todoListMiddleware } from "langchain";

const agent = createAgent({
  model: "gpt-6.1-sol",
  tools: [readFile, writeFile, runTests],
  middleware: [todoListMiddleware()],
});
```

观看这个 [video guide](https://www.youtube.com/watch?v=dwvhZ1z_Pas) 演示待办事项列表中间件行为。

> [手风琴] 配置选项
>
> 没有可用的配置选项（使用默认值）。

### LLM 工具选择器

在调用主模型之前，使用LLM智能地选择相关工具。 LLM 工具选择器可用于以下用途：

* 具有许多工具（10+）的代理，其中大多数工具与每个查询都不相关。
* 通过过滤不相关的工具来减少代币使用。
* 提高模型焦点和准确性。

该中间件使用结构化输出来询问法学硕士哪些工具与当前查询最相关。结构化输出模式定义了可用的工具名称和描述。模型提供者通常会将此结构化输出信息添加到幕后的系统提示中。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, llmToolSelectorMiddleware } from "langchain";

const agent = createAgent({
  model: "gpt-6.1-sol",
  tools: [tool1, tool2, tool3, tool4, tool5, ...],
  middleware: [
    llmToolSelectorMiddleware({
      model: "gpt-5.4-mini",
      maxTools: 3,
      alwaysInclude: ["search"],
    }),
  ],
});
```> [手风琴] 配置选项
>
> **型号** `string | BaseChatModel`
>
> 工具选择模型。可以是模型标识符字符串（例如，`'openai:gpt-5.4-mini'`）或`BaseChatModel`实例。默认为代理的主要模型。
>
> **系统提示** `string`
>
> 选型说明。如果未指定，则使用内置提示。
>
> **maxTools** `number`
>
> 选择的工具的最大数量。如果模型选择更多，则仅使用第一个 maxTools。如果没有指定则没有限制。
>
> **始终包含** `string[]`
>
> 无论选择如何，始终包含工具名称。这些不计入 maxTools 限制。

### 提供商工具搜索

将选定的工具推迟到模型提供者的服务器端工具搜索之后，以便模型按需发现它们，而不是预先接收每个工具模式。提供商工具搜索可用于：

* 减少使用许多工具时的上下文膨胀。
* 通过仅显示相关工具来提高工具选择的准确性。

> [!注意]
>
> 需要具有服务器端工具搜索支持的模型：Anthropic (Claude Sonnet 4+/Opus 4+/Haiku 4.5+) 或 OpenAI (gpt-5.5+)。其他提供者会抛出错误。

**API参考：** [⟦T214⟧](https://reference.langchain.com/javascript/langchain/index/providerToolSearchMiddleware)

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, providerToolSearchMiddleware } from "langchain";
import { tool } from "@langchain/core/tools";
import { z } from "zod";

const getWeather = tool(async () => "Sunny, 22C", {
  name: "get_weather",
  description: "Get the current weather for a city",
  schema: z.object({ city: z.string() }),
});

const lookupOrderStatus = tool(async () => "OUT_FOR_DELIVERY", {
  name: "lookup_order_status",
  description: "Look up the current delivery status of a customer order by ID",
  schema: z.object({ orderId: z.string() }),
});

const nicheTools = [lookupOrderStatus];

const agent = createAgent({
  model: "anthropic:claude-opus-4-8",
  tools: [getWeather, ...nicheTools],
  middleware: [
    providerToolSearchMiddleware({ searchableTools: nicheTools }),
  ],
});
```> [手风琴] 配置选项
>
> **可搜索工具** `(string | StructuredToolInterface)[]`
>
> 推迟提供者工具搜索的工具，按名称或实例给出。延迟工具将从模型中保留，直到搜索显示它们为止。无论此选项如何，使用 `extras.defer_loading: true` 构建的工具都会被推迟；如果省略`searchableTools`，则仅推迟那些预先标记的工具。

> [手风琴] 完整示例
>
> 中间件选择使用 `searchableTools` 中包含的所有工具来进行延迟和搜索。工具还可以通过设置 `extras.defer_loading: true` 在构建时选择延迟
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { createAgent, providerToolSearchMiddleware } from "langchain";
> import { tool } from "@langchain/core/tools";
> import { z } from "zod";
>
> // Marked `defer_loading` at construction, so it's deferred on its own —
> // no need to list it in `searchableTools`.
> const sendEmail = tool(async () => "sent", {
>   name: "send_email",
>   description: "Send an email",
>   schema: z.object({ to: z.string() }),
>   extras: { defer_loading: true },
> });
>
> const agent = createAgent({
>   model: "anthropic:claude-opus-4-8",
>   tools: [sendEmail],
>   middleware: [providerToolSearchMiddleware()],
> });
> ```

### 文件系统中间件

上下文工程是构建有效代理的主要挑战。当使用返回可变长度结果的工具（例如，`web_search`和RAG）时，这尤其困难，因为长工具结果可以快速填充您的上下文窗口。

[Deep Agents](/oss/javascript/deepagents/overview) 中的`FilesystemMiddleware` 提供了四种与短期和长期记忆交互的工具：

* `ls`：列出文件系统中的文件
* `read_file`：读取整个文件或文件中的特定行数
* `write_file`：将新文件写入文件系统
* `edit_file`：编辑文件系统中的现有文件

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent } from "langchain";
import { createFilesystemMiddleware } from "deepagents";

// FilesystemMiddleware is included by default in createDeepAgent
// You can customize it if building a custom agent
const agent = createAgent({
  model: "claude-sonnet-4-6",
  middleware: [
    createFilesystemMiddleware({
      backend: undefined,  // Optional: custom backend (defaults to StateBackend)
      systemPrompt: "Write to the filesystem when...",  // Optional custom system prompt override
      customToolDescriptions: {
        ls: "Use the ls tool when...",
        read_file: "Use the read_file tool to...",
      },  // Optional: Custom descriptions for filesystem tools
    }),
  ],
});
```

#### 短期与长期文件系统默认情况下，这些工具会写入图形状态下的本地“文件系统”。要启用跨线程的持久存储，请配置将特定路径（如 `/memories/`）路由到 `StoreBackend` 的 `CompositeBackend`。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent } from "langchain";
import { createFilesystemMiddleware, CompositeBackend, StateBackend, StoreBackend } from "deepagents";
import { InMemoryStore } from "@langchain/langgraph-checkpoint";

const store = new InMemoryStore();

const agent = createAgent({
  model: "claude-sonnet-4-6",
  store,
  middleware: [
    createFilesystemMiddleware({
      backend: new CompositeBackend(
        new StateBackend(),
        { "/memories/": new StoreBackend() }
      ),
      systemPrompt: "Write to the filesystem when...", // Optional custom system prompt override
      customToolDescriptions: {
        ls: "Use the ls tool when...",
        read_file: "Use the read_file tool to...",
      }, // Optional: Custom descriptions for filesystem tools
    }),
  ],
});
```

当您为 `/memories/` 配置 `CompositeBackend` 和 `StoreBackend` 时，任何以 **/memories/** 为前缀的文件都会保存到持久存储中，并在不同线程中保存。没有此前缀的文件保留在临时状态存储中。

### 子代理

将任务交给子代理可以隔离上下文，保持主（主管）代理的上下文窗口干净，同时仍然深入执行任务。

[Deep Agents](/oss/javascript/deepagents/overview) 的子代理中间件允许您通过 `task` 工具提供子代理。

```ts Google theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { tool } from "langchain";
import { createAgent } from "langchain";
import { createSubAgentMiddleware } from "deepagents";
import { z } from "zod";

const getWeather = tool(
  async ({ city }: { city: string }) => {
    return `The weather in ${city} is sunny.`;
  },
  {
    name: "get_weather",
    description: "Get the weather in a city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const agent = createAgent({
  model: "google:gemini-4-hydrogen",
  middleware: [
    createSubAgentMiddleware({
      defaultModel: "claude-sonnet-4-6",
      defaultTools: [],
      subagents: [
        {
          name: "weather",
          description: "This subagent can get weather in cities.",
          systemPrompt: "Use the get_weather tool to get the weather in a city.",
          tools: [getWeather],
          model: "gpt-6.1-sol",
          middleware: [],
        },
      ],
    }),
  ],
});
```

```ts OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { tool } from "langchain";
import { createAgent } from "langchain";
import { createSubAgentMiddleware } from "deepagents";
import { z } from "zod";

const getWeather = tool(
  async ({ city }: { city: string }) => {
    return `The weather in ${city} is sunny.`;
  },
  {
    name: "get_weather",
    description: "Get the weather in a city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const agent = createAgent({
  model: "openai:gpt-6.1-sol",
  middleware: [
    createSubAgentMiddleware({
      defaultModel: "claude-sonnet-4-6",
      defaultTools: [],
      subagents: [
        {
          name: "weather",
          description: "This subagent can get weather in cities.",
          systemPrompt: "Use the get_weather tool to get the weather in a city.",
          tools: [getWeather],
          model: "gpt-6.1-sol",
          middleware: [],
        },
      ],
    }),
  ],
});
```

```ts Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { tool } from "langchain";
import { createAgent } from "langchain";
import { createSubAgentMiddleware } from "deepagents";
import { z } from "zod";

const getWeather = tool(
  async ({ city }: { city: string }) => {
    return `The weather in ${city} is sunny.`;
  },
  {
    name: "get_weather",
    description: "Get the weather in a city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const agent = createAgent({
  model: "anthropic:claude-sonnet-5",
  middleware: [
    createSubAgentMiddleware({
      defaultModel: "claude-sonnet-4-6",
      defaultTools: [],
      subagents: [
        {
          name: "weather",
          description: "This subagent can get weather in cities.",
          systemPrompt: "Use the get_weather tool to get the weather in a city.",
          tools: [getWeather],
          model: "gpt-6.1-sol",
          middleware: [],
        },
      ],
    }),
  ],
});
```

```ts OpenRouter theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { tool } from "langchain";
import { createAgent } from "langchain";
import { createSubAgentMiddleware } from "deepagents";
import { z } from "zod";

const getWeather = tool(
  async ({ city }: { city: string }) => {
    return `The weather in ${city} is sunny.`;
  },
  {
    name: "get_weather",
    description: "Get the weather in a city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const agent = createAgent({
  model: "openrouter:z-ai/glm-5.2",
  middleware: [
    createSubAgentMiddleware({
      defaultModel: "claude-sonnet-4-6",
      defaultTools: [],
      subagents: [
        {
          name: "weather",
          description: "This subagent can get weather in cities.",
          systemPrompt: "Use the get_weather tool to get the weather in a city.",
          tools: [getWeather],
          model: "gpt-6.1-sol",
          middleware: [],
        },
      ],
    }),
  ],
});
```

```ts Fireworks theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { tool } from "langchain";
import { createAgent } from "langchain";
import { createSubAgentMiddleware } from "deepagents";
import { z } from "zod";

const getWeather = tool(
  async ({ city }: { city: string }) => {
    return `The weather in ${city} is sunny.`;
  },
  {
    name: "get_weather",
    description: "Get the weather in a city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const agent = createAgent({
  model: "fireworks:accounts/fireworks/models/glm-5p2",
  middleware: [
    createSubAgentMiddleware({
      defaultModel: "claude-sonnet-4-6",
      defaultTools: [],
      subagents: [
        {
          name: "weather",
          description: "This subagent can get weather in cities.",
          systemPrompt: "Use the get_weather tool to get the weather in a city.",
          tools: [getWeather],
          model: "gpt-6.1-sol",
          middleware: [],
        },
      ],
    }),
  ],
});
```

```ts Baseten theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { tool } from "langchain";
import { createAgent } from "langchain";
import { createSubAgentMiddleware } from "deepagents";
import { z } from "zod";

const getWeather = tool(
  async ({ city }: { city: string }) => {
    return `The weather in ${city} is sunny.`;
  },
  {
    name: "get_weather",
    description: "Get the weather in a city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const agent = createAgent({
  model: "baseten:zai-org/GLM-5.2",
  middleware: [
    createSubAgentMiddleware({
      defaultModel: "claude-sonnet-4-6",
      defaultTools: [],
      subagents: [
        {
          name: "weather",
          description: "This subagent can get weather in cities.",
          systemPrompt: "Use the get_weather tool to get the weather in a city.",
          tools: [getWeather],
          model: "gpt-6.1-sol",
          middleware: [],
        },
      ],
    }),
  ],
});
```

```ts Ollama theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { tool } from "langchain";
import { createAgent } from "langchain";
import { createSubAgentMiddleware } from "deepagents";
import { z } from "zod";

const getWeather = tool(
  async ({ city }: { city: string }) => {
    return `The weather in ${city} is sunny.`;
  },
  {
    name: "get_weather",
    description: "Get the weather in a city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const agent = createAgent({
  model: "ollama:north-mini-code-1.0",
  middleware: [
    createSubAgentMiddleware({
      defaultModel: "claude-sonnet-4-6",
      defaultTools: [],
      subagents: [
        {
          name: "weather",
          description: "This subagent can get weather in cities.",
          systemPrompt: "Use the get_weather tool to get the weather in a city.",
          tools: [getWeather],
          model: "gpt-6.1-sol",
          middleware: [],
        },
      ],
    }),
  ],
});
```

```ts Vercel AI Gateway theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { ChatOpenAI } from "@langchain/openai";
import { tool } from "langchain";
import { createAgent } from "langchain";
import { createSubAgentMiddleware } from "deepagents";
import { z } from "zod";

const gatewayModel = new ChatOpenAI({
  model: "anthropic/claude-sonnet-5",
  apiKey: process.env.AI_GATEWAY_API_KEY,
  configuration: {
    baseURL: "https://ai-gateway.vercel.sh/v1",
  },
});

const getWeather = tool(
  async ({ city }: { city: string }) => {
    return `The weather in ${city} is sunny.`;
  },
  {
    name: "get_weather",
    description: "Get the weather in a city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const agent = createAgent({
  model: gatewayModel,
  middleware: [
    createSubAgentMiddleware({
      defaultModel: "claude-sonnet-4-6",
      defaultTools: [],
      subagents: [
        {
          name: "weather",
          description: "This subagent can get weather in cities.",
          systemPrompt: "Use the get_weather tool to get the weather in a city.",
          tools: [getWeather],
          model: "gpt-6.1-sol",
          middleware: [],
        },
      ],
    }),
  ],
});
```

子代理使用**名称**、**描述**、**系统提示**和**工具**进行定义。您还可以为子代理提供自定义**模型**或附加**中间件**。当您想要为子代理提供额外的状态密钥以与主代理共享时，这尤其有用。

对于更复杂的用例，您还可以提供自己的预构建 LangGraph 图作为子代理。

```ts Google theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { tool, createAgent } from "langchain";
import { createSubAgentMiddleware, type SubAgent } from "deepagents";
import { z } from "zod";

const getWeather = tool(
  async ({ city }: { city: string }) => {
    return `The weather in ${city} is sunny.`;
  },
  {
    name: "get_weather",
    description: "Get the weather in a city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const weatherSubagent: SubAgent = {
  name: "weather",
  description: "This subagent can get weather in cities.",
  systemPrompt: "Use the get_weather tool to get the weather in a city.",
  tools: [getWeather],
  model: "google:gemini-4-hydrogen",
  middleware: [],
};

const agent = createAgent({
  model: "claude-sonnet-4-6",
  middleware: [
    createSubAgentMiddleware({
      defaultModel: "claude-sonnet-4-6",
      defaultTools: [],
      subagents: [weatherSubagent],
    }),
  ],
});
```

```ts OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { tool, createAgent } from "langchain";
import { createSubAgentMiddleware, type SubAgent } from "deepagents";
import { z } from "zod";

const getWeather = tool(
  async ({ city }: { city: string }) => {
    return `The weather in ${city} is sunny.`;
  },
  {
    name: "get_weather",
    description: "Get the weather in a city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const weatherSubagent: SubAgent = {
  name: "weather",
  description: "This subagent can get weather in cities.",
  systemPrompt: "Use the get_weather tool to get the weather in a city.",
  tools: [getWeather],
  model: "openai:gpt-6.1-sol",
  middleware: [],
};

const agent = createAgent({
  model: "claude-sonnet-4-6",
  middleware: [
    createSubAgentMiddleware({
      defaultModel: "claude-sonnet-4-6",
      defaultTools: [],
      subagents: [weatherSubagent],
    }),
  ],
});
```

```ts Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { tool, createAgent } from "langchain";
import { createSubAgentMiddleware, type SubAgent } from "deepagents";
import { z } from "zod";

const getWeather = tool(
  async ({ city }: { city: string }) => {
    return `The weather in ${city} is sunny.`;
  },
  {
    name: "get_weather",
    description: "Get the weather in a city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const weatherSubagent: SubAgent = {
  name: "weather",
  description: "This subagent can get weather in cities.",
  systemPrompt: "Use the get_weather tool to get the weather in a city.",
  tools: [getWeather],
  model: "anthropic:claude-sonnet-5",
  middleware: [],
};

const agent = createAgent({
  model: "claude-sonnet-4-6",
  middleware: [
    createSubAgentMiddleware({
      defaultModel: "claude-sonnet-4-6",
      defaultTools: [],
      subagents: [weatherSubagent],
    }),
  ],
});
```

```ts OpenRouter theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { tool, createAgent } from "langchain";
import { createSubAgentMiddleware, type SubAgent } from "deepagents";
import { z } from "zod";

const getWeather = tool(
  async ({ city }: { city: string }) => {
    return `The weather in ${city} is sunny.`;
  },
  {
    name: "get_weather",
    description: "Get the weather in a city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const weatherSubagent: SubAgent = {
  name: "weather",
  description: "This subagent can get weather in cities.",
  systemPrompt: "Use the get_weather tool to get the weather in a city.",
  tools: [getWeather],
  model: "openrouter:z-ai/glm-5.2",
  middleware: [],
};

const agent = createAgent({
  model: "claude-sonnet-4-6",
  middleware: [
    createSubAgentMiddleware({
      defaultModel: "claude-sonnet-4-6",
      defaultTools: [],
      subagents: [weatherSubagent],
    }),
  ],
});
```

```ts Fireworks theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { tool, createAgent } from "langchain";
import { createSubAgentMiddleware, type SubAgent } from "deepagents";
import { z } from "zod";

const getWeather = tool(
  async ({ city }: { city: string }) => {
    return `The weather in ${city} is sunny.`;
  },
  {
    name: "get_weather",
    description: "Get the weather in a city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const weatherSubagent: SubAgent = {
  name: "weather",
  description: "This subagent can get weather in cities.",
  systemPrompt: "Use the get_weather tool to get the weather in a city.",
  tools: [getWeather],
  model: "fireworks:accounts/fireworks/models/glm-5p2",
  middleware: [],
};

const agent = createAgent({
  model: "claude-sonnet-4-6",
  middleware: [
    createSubAgentMiddleware({
      defaultModel: "claude-sonnet-4-6",
      defaultTools: [],
      subagents: [weatherSubagent],
    }),
  ],
});
```

```ts Baseten theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { tool, createAgent } from "langchain";
import { createSubAgentMiddleware, type SubAgent } from "deepagents";
import { z } from "zod";

const getWeather = tool(
  async ({ city }: { city: string }) => {
    return `The weather in ${city} is sunny.`;
  },
  {
    name: "get_weather",
    description: "Get the weather in a city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const weatherSubagent: SubAgent = {
  name: "weather",
  description: "This subagent can get weather in cities.",
  systemPrompt: "Use the get_weather tool to get the weather in a city.",
  tools: [getWeather],
  model: "baseten:zai-org/GLM-5.2",
  middleware: [],
};

const agent = createAgent({
  model: "claude-sonnet-4-6",
  middleware: [
    createSubAgentMiddleware({
      defaultModel: "claude-sonnet-4-6",
      defaultTools: [],
      subagents: [weatherSubagent],
    }),
  ],
});
```

```ts Ollama theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { tool, createAgent } from "langchain";
import { createSubAgentMiddleware, type SubAgent } from "deepagents";
import { z } from "zod";

const getWeather = tool(
  async ({ city }: { city: string }) => {
    return `The weather in ${city} is sunny.`;
  },
  {
    name: "get_weather",
    description: "Get the weather in a city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const weatherSubagent: SubAgent = {
  name: "weather",
  description: "This subagent can get weather in cities.",
  systemPrompt: "Use the get_weather tool to get the weather in a city.",
  tools: [getWeather],
  model: "ollama:north-mini-code-1.0",
  middleware: [],
};

const agent = createAgent({
  model: "claude-sonnet-4-6",
  middleware: [
    createSubAgentMiddleware({
      defaultModel: "claude-sonnet-4-6",
      defaultTools: [],
      subagents: [weatherSubagent],
    }),
  ],
});
```

```ts Vercel AI Gateway theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { ChatOpenAI } from "@langchain/openai";
import { tool, createAgent } from "langchain";
import { createSubAgentMiddleware, type SubAgent } from "deepagents";
import { z } from "zod";

const gatewayModel = new ChatOpenAI({
  model: "anthropic/claude-sonnet-5",
  apiKey: process.env.AI_GATEWAY_API_KEY,
  configuration: {
    baseURL: "https://ai-gateway.vercel.sh/v1",
  },
});

const getWeather = tool(
  async ({ city }: { city: string }) => {
    return `The weather in ${city} is sunny.`;
  },
  {
    name: "get_weather",
    description: "Get the weather in a city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const weatherSubagent: SubAgent = {
  name: "weather",
  description: "This subagent can get weather in cities.",
  systemPrompt: "Use the get_weather tool to get the weather in a city.",
  tools: [getWeather],
  model: gatewayModel,
  middleware: [],
};

const agent = createAgent({
  model: "claude-sonnet-4-6",
  middleware: [
    createSubAgentMiddleware({
      defaultModel: "claude-sonnet-4-6",
      defaultTools: [],
      subagents: [weatherSubagent],
    }),
  ],
});
```除了任何用户定义的子代理之外，主代理还可以随时访问`general-purpose`子代理。该子代理具有与主代理相同的指令以及它有权访问的所有工具。 `general-purpose` 子代理的主要目的是上下文隔离——主代理可以将复杂的任务委托给该子代理，并获得简洁的答案，而不会因中间工具调用而造成臃肿。

### 上下文编辑

通过在达到令牌限制时清除旧工具调用输出来管理对话上下文，同时保留最近的结果。这有助于在与许多工具调用的长时间对话中保持上下文窗口的可管理性。上下文编辑对于以下用途很有用：

* 与许多超出令牌限制的工具调用进行长时间对话
* 通过删除不再相关的旧工具输出来降低代币成本
* 仅维护上下文中最新的 N 个工具结果

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, contextEditingMiddleware, ClearToolUsesEdit } from "langchain";

const agent = createAgent({
  model: "gpt-6.1-sol",
  tools: [],
  middleware: [
    contextEditingMiddleware({
      edits: [
        new ClearToolUsesEdit({
          triggerTokens: 100000,
          keep: 3,
        }),
      ],
    }),
  ],
});
```> [手风琴] 配置选项
>
> **编辑** `ContextEdit[]` （默认值：\[new ClearToolUsesEdit()]）
>
> 一系列[⟦T236⟧](https://reference.langchain.com/javascript/langchain/index/ContextEdit) 应用策略
>
> **[⟦T237⟧](https://reference.langchain.com/javascript/langchain/index/ClearToolUsesEdit) 选项：**
>
> **triggerTokens** `number`（默认：100000）
>
> 触发编辑的令牌计数。当对话超过此令牌计数时，旧工具输出将被清除。
>
> **clearAtLeast** `number`（默认值：0）
>
> 编辑运行时要回收的最小令牌数。如果设置为 0，则根据需要清除。
>
> **保留** `number`（默认值：3）
>
> 必须保留的最新工具结果的数量。这些永远不会被清除。
>
> **clearToolInputs** `boolean` （默认值： false）
>
> 是否清除AI消息上的原始工具调用参数。当`true`时，工具调用参数被替换为空对象。
>
> **排除工具** `string[]` （默认值：\[]）
>
> 要从清除中排除的工具名称列表。这些工具的输出永远不会被清除。
>
> **占位符** `string`（默认值：\[清除]）
>
> 为清除的工具输出插入占位符文本。这替换了原始工具消息内容。> [手风琴] 完整示例
>
> 当达到令牌限制时，中间件应用上下文编辑策略。最常见的策略是`ClearToolUsesEdit`，它清除旧的工具结果，同时保留最新的结果。
>
> **它是如何工作的：**
>
> 1. 监控对话中的令牌计数
> 2. 当达到阈值时，清除旧工具输出
> 3.保留最近的N个工具结果
> 4. 有选择地保留上下文的工具调用参数
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { createAgent, contextEditingMiddleware, ClearToolUsesEdit } from "langchain";
>
> const agent = createAgent({
>   model: "gpt-6.1-sol",
>   tools: [searchTool, calculatorTool, databaseTool],
>   middleware: [
>     contextEditingMiddleware({
>       edits: [
>         new ClearToolUsesEdit({
>           triggerTokens: 2000,
>           keep: 3,
>           clearToolInputs: false,
>           excludeTools: [],
>           placeholder: "[cleared]",
>         }),
>       ],
>     }),
>   ],
> });
> ```

### LLM工具模拟器

使用 LLM 模拟工具执行以进行测试，用 AI 生成的响应替换实际的工具调用。 LLM 工具模拟器可用于以下用途：

* 无需执行真实工具即可测试代理行为。
* 当外部工具不可用或昂贵时开发代理。
* 在实施实际工具之前对代理工作流程进行原型设计。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, toolEmulatorMiddleware } from "langchain";

const agent = createAgent({
  model: "gpt-6.1-sol",
  tools: [getWeather, searchDatabase, sendEmail],
  middleware: [
    toolEmulatorMiddleware(), // Emulate all tools
  ],
});
```> [手风琴] 配置选项
>
> **工具** `(string | ClientTool | ServerTool)[]`
>
> 要模拟的工具名称（字符串）或工具实例的列表。如果`undefined`（默认），将模拟所有工具。如果空数组`[]`，则不会模拟任何工具。如果数组包含工具名称/实例，则仅模拟这些工具。
>
> **型号** `string | BaseChatModel`
>
> 用于生成模拟工具响应的模型。可以是模型标识符字符串（例如，`'google:gemini-4-hydrogen'`）或`BaseChatModel`实例。如果未指定，则默认为代理的型号。

> [手风琴] 完整示例
>
> 中间件使用 LLM 为工具调用生成合理的响应，而不是执行实际的工具。
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { createAgent, toolEmulatorMiddleware, tool } from "langchain";
> import * as z from "zod";
>
> const getWeather = tool(
>   async ({ location }) => `Weather in ${location}`,
>   {
>     name: "get_weather",
>     description: "Get the current weather for a location",
>     schema: z.object({ location: z.string() }),
>   }
> );
>
> const sendEmail = tool(
>   async ({ to, subject, body }) => "Email sent",
>   {
>     name: "send_email",
>     description: "Send an email",
>     schema: z.object({
>       to: z.string(),
>       subject: z.string(),
>       body: z.string(),
>     }),
>   }
> );
>
> // Emulate all tools (default behavior)
> const agent = createAgent({
>   model: "gpt-6.1-sol",
>   tools: [getWeather, sendEmail],
>   middleware: [toolEmulatorMiddleware()],
> });
>
> // Emulate specific tools by name
> const agent2 = createAgent({
>   model: "gpt-6.1-sol",
>   tools: [getWeather, sendEmail],
>   middleware: [
>     toolEmulatorMiddleware({
>       tools: ["get_weather"],
>     }),
>   ],
> });
>
> // Emulate specific tools by passing tool instances
> const agent3 = createAgent({
>   model: "gpt-6.1-sol",
>   tools: [getWeather, sendEmail],
>   middleware: [
>     toolEmulatorMiddleware({
>       tools: [getWeather],
>     }),
>   ],
> });
>
> // Use custom model for emulation
> const agent5 = createAgent({
>   model: "gpt-6.1-sol",
>   tools: [getWeather, sendEmail],
>   middleware: [
>     toolEmulatorMiddleware({
>       model: "claude-sonnet-4-6",
>     }),
>   ],
> });
> ```

## 特定于提供商的中间件

这些中间件针对特定的 LLM 提供商进行了优化。有关完整的详细信息和示例，请参阅每个提供商的文档。

> [卡][Anthropic](/oss/javascript/integrations/middleware/anthropic)
>
> Claude 模型的提示缓存、bash 工具、文本编辑器、内存和文件搜索中间件。

> [卡][AWS](/oss/javascript/integrations/middleware/aws)
>
> Amazon Bedrock 模型的提示缓存中间件。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langchain/middleware/built-in.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。