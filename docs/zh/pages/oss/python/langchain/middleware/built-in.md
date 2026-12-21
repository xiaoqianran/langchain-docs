<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Prebuilt middleware | https://docs.langchain.com/oss/python/langchain/middleware/built-in -->

# 预构建中间件

适用于常见代理用例的预构建中间件

LangChain 为常见用例提供预构建的中间件。每个中间件均可投入生产并可根据您的特定需求进行配置。

> [!注意]
>
> 使用 [Deep Agents](/oss/python/deepagents/overview) (`create_deep_agent` / `createDeepAgent`)？中间件是通过 [customization](/oss/python/deepagents/customization#middleware) API 添加的。

## 与提供商无关的中间件

以下中间件适用于任何 LLM 提供商：

|中间件|描述 |
| - | - |
| [Tool error](#tool-error) |捕获工具执行异常并将其转换为模型的错误消息。 |
| [Tool retry](#tool-retry) |使用指数退避自动重试失败的工具调用。 |
| [Model retry](#model-retry) |使用指数退避自动重试失败的模型调用。 |
| [Model fallback](#model-fallback) |当主模型出现故障时，自动回退到替代模型。 |
| [Model refusal](#model-refusal) |当模型拒绝时引发错误，而不是将拒绝视为最终答案。 |
| [Summarization](#summarization) |当接近令牌限制时自动总结对话历史记录。 |
| [Human-in-the-loop](#human-in-the-loop) |暂停执行以供人工批准工具调用。 |
| [Model call limit](#model-call-limit) |限制模型调用次数，防止成本过高。 |
| [Tool call limit](#tool-call-limit) |通过限制调用计数来控制工具执行。 || [PII detection](#pii-detection) |检测和处理个人身份信息 (PII)。 |
| [To-do list](#to-do-list) |为代理配备任务规划和跟踪功能。 |
| [LLM tool selector](#llm-tool-selector) |在调用主模型之前，使用LLM选择相关工具。 |
| [Model router](#model-router) |使用 [decision model](/oss/python/langchain/decision-models) 为每个代理运行选择模型。 |
| [Auto mode](#auto-mode) |使用 [decision model](/oss/python/langchain/decision-models) 在有风险的工具调用运行之前阻止它们。 |
| [Tool search](#tool-search) |按需发现延迟工具，无需将每个工具架构发送到模型。 |
| [Shell tool](#shell-tool) |向代理公开持久 shell 会话以执行命令。 |
| [Filesystem](#filesystem-middleware) |为代理提供用于存储上下文和长期记忆的文件系统。 |
| [Subagent](#subagent) |添加生成子代理的能力。 |
| [Rubric grading](#rubric-grading) |应用法学硕士作为评判评分，以便代理进行自我评估和迭代，直到满足标准。 |
| [File search](#file-search) |提供对文件系统文件的 Glob 和 Grep 搜索工具。 |
| [Context editing](#context-editing) |通过修剪或清除工具的使用来管理对话上下文。 |
| [LLM tool emulator](#llm-tool-emulator) |使用 LLM 模拟工具执行以进行测试。 |

### 工具错误捕获工具执行期间引发的异常并将其转换为模型可以看到并从中恢复的错误`ToolMessage`，而不是停止代理运行。工具错误对于以下情况很有用：

* 让模型使用更正的参数重试失败的工具调用。
* 显示受控的、经过清理的错误消息，而不是原始的异常详细信息。
* 防止意外的工具异常导致代理崩溃。

> [!注意]
>
> 工具错误中间件不会自动重试失败的调用。对于重试，请使用放置在*inner*（稍后在`middleware`列表中）的[Tool retry](#tool-retry)中间件进行组合，并使用`on_failure="error"`进行配置，以便异常到达工具错误中间件。请参阅下面的[full example](#tool-error-full-example)。

**API参考：** [⟦T71⟧](https://reference.langchain.com/python/langchain/agents/middleware/tool_error/ToolErrorMiddleware)

> [!注意]
>
> `ToolErrorMiddleware` 需要 `langchain>=1.3.14`。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain.agents.middleware import ToolErrorMiddleware, ToolCallRequest


def on_error(exc: Exception, request: ToolCallRequest) -> str | None:
    if isinstance(exc, ValueError):
        return f"`{request.tool_call['name']}` failed with {type(exc).__name__}."
    # propagate everything else


agent = create_agent(
    model="gpt-6.1-sol",
    tools=[your_tools],
    middleware=[ToolErrorMiddleware(on_error)],
)
```> [手风琴] 配置选项
>
> **on_error** `Callable[[Exception, ToolCallRequest], str | list[ContentBlock] | None]`
>
> 为工具执行引发的每个异常调用同步处理程序。返回内容（`str`或内容块列表）以将异常转换为`ToolMessage(status="error")`。返回 `None` 或省略 return 语句以使异常传播。用于同步路径，除非给出 `aon_error`，否则用于异步路径。
>
> **aon_error** `Callable[[Exception, ToolCallRequest], Awaitable[str | list[ContentBlock] | None]]`
>
> 可选的异步处理程序，用于异步执行路径。未提供时回落至 `on_error`。
>
> **工具** `list[BaseTool | str]`
>
> 要应用错误处理的工具或工具名称的可选列表。如果`None`，适用于所有工具。

> [手风琴] 工具错误完整示例
>
> `on_error` 处理程序接收异常和 `ToolCallRequest`（其中包括带有名称、参数和调用 ID 的工具调用字典）。对于您不想处理的异常，返回`None`，它们将正常传播。
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langchain.agents import create_agent
> from langchain.agents.middleware import ToolErrorMiddleware, ToolRetryMiddleware, ToolCallRequest
>
>
> def on_error(exc: Exception, request: ToolCallRequest) -> str | None:
>     # Surface ValueError to the model so it can correct the input
>     if isinstance(exc, ValueError):
>         return f"`{request.tool_call['name']}` failed: {type(exc).__name__}. Fix the input and retry."
>     # Let all other exceptions propagate (halts the run)
>     return None
>
>
> # Async-only usage
> async def aon_error(exc: Exception, request: ToolCallRequest) -> str | None:
>     if isinstance(exc, ConnectionError):
>         return f"Tool `{request.tool_call['name']}` encountered a connection error."
>     return None
>
>
> agent = create_agent(
>     model="gpt-6.1-sol",
>     tools=[search_tool, database_tool],
>     middleware=[
>         # Place retry inner so exceptions reach ToolErrorMiddleware after retries are exhausted
>         ToolErrorMiddleware(on_error=on_error, tools=["search_tool"]),
>         ToolRetryMiddleware(max_retries=3, on_failure="error"),
>     ],
> )
>
> # Async-only: pass aon_error alone (do not pass on_error)
> async_agent = create_agent(
>     model="gpt-6.1-sol",
>     tools=[api_tool],
>     middleware=[ToolErrorMiddleware(aon_error=aon_error)],
> )
> ```
>
>> [!注意]
>>
>> 更喜欢返回指定异常类型的内容，而不是原始异常消息，因为原始异常消息可能携带敏感或内部详细信息。 `on_error` 处理程序控制披露：原始异常消息永远不会发送到模型，除非您选择包含它。

### 工具重试使用可配置的指数退避自动重试失败的工具调用。工具重试对于以下情况很有用：

* 处理外部 API 调用中的瞬时故障。
* 提高依赖网络的工具的可靠性。
* 构建能够优雅地处理临时错误的弹性代理。

**API参考：** [⟦T87⟧](https://reference.langchain.com/python/langchain/agents/middleware/tool_retry/ToolRetryMiddleware)

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain.agents.middleware import ToolRetryMiddleware

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[search_tool, database_tool],
    middleware=[
        ToolRetryMiddleware(
            max_retries=3,
            backoff_factor=2.0,
            initial_delay=1.0,
        ),
    ],
)
```

> [手风琴] 配置选项
>
> **最大重试次数** `number`（默认值：2）
>
> 首次调用后的最大重试次数（默认总共 3 次尝试）
>
> **工具** `list[BaseTool | str]`
>
> 要应用重试逻辑的工具或工具名称的可选列表。如果`None`，则适用于所有工具。
>
> **retry_on** `tuple[type[Exception], ...] | callable`（默认值：default_retry_on）
>
> 要重试的异常类型元组，或者是一个接受异常并在应该重试时返回 `True` 的可调用对象。使用`langchain>=1.3.16`，默认重试可重试的[model errors](/oss/python/langchain/models#model-exceptions)和所有未分类的异常，并且不再重试标记为不可重试的模型错误。
>
> **on_failure** `string | callable`（默认：继续）
>
> 所有重试都用尽时的行为。选项：
>
> * `'continue'`（默认）- 返回包含错误详细信息的 `ToolMessage`，允许 LLM 处理失败
> * `'error'` - 重新引发异常，停止代理执行> * 自定义可调用 - 接受异常并返回 `ToolMessage` 内容字符串的函数
>
> **弃用的值：** `'return_message'`（使用 `'continue'` 代替）和 `'raise'`（使用 `'error'` 代替）。
>
> **退避因子** `number`（默认值：2.0）
>
> 指数退避乘数。每次重试都会等待 `initial_delay * (backoff_factor ** retry_number)` 秒。设置为 `0.0` 以获得恒定延迟。
>
> **初始延迟** `number`（默认值：1.0）
>
> 第一次重试之前的初始延迟（以秒为单位）
>
> **最大延迟** `number`（默认值：60.0）
>
> 重试之间的最大延迟（以秒为单位）（限制指数退避增长）
>
> **抖动** `boolean`（默认值：true）
>
> 是否添加随机抖动（`±25%`）进行延迟以避免雷群> [手风琴] 完整示例
>
> 中间件通过指数退避自动重试失败的工具调用。
>
> **关键配置：**
>
> * `max_retries` - 重试次数（默认值：2）
> * `backoff_factor` - 指数退避乘数（默认值：2.0）
> * `initial_delay` - 启动延迟（以秒为单位）（默认值：1.0）
> * `max_delay` - 延迟增长上限（默认值：60.0）
> * `jitter` - 添加随机变化（默认值：True）
>
> **故障处理：**
>
> * `on_failure='continue'`（默认）- 返回错误消息
> * `on_failure='error'` - 重新引发异常
> * 自定义函数-返回错误消息的函数
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langchain.agents import create_agent
> from langchain.agents.middleware import ToolRetryMiddleware
>
>
> agent = create_agent(
>     model="gpt-6.1-sol",
>     tools=[search_tool, database_tool, api_tool],
>     middleware=[
>         ToolRetryMiddleware(
>             max_retries=3,
>             backoff_factor=2.0,
>             initial_delay=1.0,
>             max_delay=60.0,
>             jitter=True,
>             tools=["api_tool"],
>             retry_on=(ConnectionError, TimeoutError),
>             on_failure="continue",
>         ),
>     ],
> )
> ```

### 模型重试

使用可配置的指数退避自动重试失败的模型调用。模型重试对于以下情况很有用：

* 处理模型 API 调用中的瞬时故障。
* 提高网络相关模型请求的可靠性。
* 构建有弹性的代理，可以优雅地处理临时模型错误。

**API参考：** [⟦T117⟧](https://reference.langchain.com/python/langchain/agents/middleware/model_retry/ModelRetryMiddleware)

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain.agents.middleware import ModelRetryMiddleware

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[search_tool, database_tool],
    middleware=[
        ModelRetryMiddleware(
            max_retries=3,
            backoff_factor=2.0,
            initial_delay=1.0,
        ),
    ],
)
```> [手风琴] 配置选项
>
> **最大重试次数** `number`（默认值：2）
>
> 首次调用后的最大重试次数（默认总共 3 次尝试）
>
> **retry_on** `tuple[type[Exception], ...] | callable` （默认值：default_retry_on）
>
> 要重试的异常类型元组，或者是接受异常并返回 `True`（如果应该重试）的可调用对象。使用`langchain>=1.3.16`，默认重试可重试的[model errors](/oss/python/langchain/models#model-exceptions)以及所有未分类的异常，并且不再重试标记为不可重试的模型错误。
>
> **on_failure** `string | callable`（默认：继续）
>
> 所有重试都用尽时的行为。选项：
>
> * `'continue'`（默认）- 返回包含错误详细信息的 `AIMessage`，允许代理优雅地处理故障
> * `'error'` - 重新引发异常（停止代理执行）
> * 自定义可调用 - 接受异常并返回 `AIMessage` 内容字符串的函数
>
> **退避因子** `number`（默认值：2.0）
>
> 指数退避乘数。每次重试都会等待 `initial_delay * (backoff_factor ** retry_number)` 秒。设置为 `0.0` 以获得恒定延迟。
>
> **初始延迟** `number`（默认值：1.0）
>
> 第一次重试之前的初始延迟（以秒为单位）
>
> **最大延迟** `number`（默认值：60.0）
>> 重试之间的最大延迟（以秒为单位）（限制指数退避增长）
>
> **抖动** `boolean`（默认值：true）
>
> 是否添加随机抖动（`±25%`）进行延迟以避免雷群

> [手风琴] 完整示例
>
> 中间件通过指数退避自动重试失败的模型调用。
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langchain.agents import create_agent
> from langchain.agents.middleware import ModelRetryMiddleware
>
>
> # Basic usage with default settings (2 retries, exponential backoff)
> agent = create_agent(
>     model="gpt-6.1-sol",
>     tools=[search_tool],
>     middleware=[ModelRetryMiddleware()],
> )
>
> # Custom exception filtering
> class TimeoutError(Exception):
>     """Custom exception for timeout errors."""
>     pass
>
> class ConnectionError(Exception):
>     """Custom exception for connection errors."""
>     pass
>
> # Retry specific exceptions only
> retry = ModelRetryMiddleware(
>     max_retries=4,
>     retry_on=(TimeoutError, ConnectionError),
>     backoff_factor=1.5,
> )
>
>
> def should_retry(error: Exception) -> bool:
>     # Only retry on rate limit errors
>     if isinstance(error, TimeoutError):
>         return True
>     # Or check for specific HTTP status codes
>     if hasattr(error, "status_code"):
>         return error.status_code in (429, 503)
>     return False
>
> retry_with_filter = ModelRetryMiddleware(
>     max_retries=3,
>     retry_on=should_retry,
> )
>
> # Return error message instead of raising
> retry_continue = ModelRetryMiddleware(
>     max_retries=4,
>     on_failure="continue",  # Return AIMessage with error instead of raising
> )
>
> # Custom error message formatting
> def format_error(error: Exception) -> str:
>     return f"Model call failed: {error}. Please try again later."
>
> retry_with_formatter = ModelRetryMiddleware(
>     max_retries=4,
>     on_failure=format_error,
> )
>
> # Constant backoff (no exponential growth)
> constant_backoff = ModelRetryMiddleware(
>     max_retries=5,
>     backoff_factor=0.0,  # No exponential growth
>     initial_delay=2.0,  # Always wait 2 seconds
> )
>
> # Raise exception on failure
> strict_retry = ModelRetryMiddleware(
>     max_retries=2,
>     on_failure="error",  # Re-raise exception instead of returning message
> )
> ```

### 模型后备

当主要模型失败时自动回退到替代模型。模型回退对于以下情况很有用：

* 构建处理模型中断的弹性代理。
* 通过使用更便宜的型号来优化成本。
* OpenAI、Anthropic 等提供者冗余。

**API参考：** [⟦T134⟧](https://reference.langchain.com/python/langchain/agents/middleware/model_fallback/ModelFallbackMiddleware)

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain.agents.middleware import ModelFallbackMiddleware

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[],
    middleware=[
        ModelFallbackMiddleware(
            "gpt-5.4-mini",
            "claude-sonnet-4-6",
        ),
    ],
)
```

观看这个 [video guide](https://www.youtube.com/watch?v=8rCRO0DUeIM) 演示模型回退中间件行为。> [手风琴] 配置选项
>
> **first_model** `string | BaseChatModel` *必填*
>
> 当主要模型失败时尝试的第一个后备模型。可以是模型标识符字符串（例如，`'openai:gpt-5.4-mini'`）或`BaseChatModel`实例。
>
> \***附加模型** `string | BaseChatModel`
>
> 如果以前的模型失败，可以尝试其他后备模型
>
> **fallback_on** `tuple[type[Exception], ...] | Callable[[Exception], bool]` （默认值：（例外，））
>
> 需要`langchain>=1.6.0`。触发切换到下一个模型的异常类型，或接收异常并返回`True`以前进的同步谓词。不匹配的异常会立即传播，而不尝试其余的回退。 LangGraph 控制流异常总是在不咨询此过滤器的情况下传播。适用于同步和异步调用。
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> # Tuple of exception types
> ModelFallbackMiddleware("gpt-6.1-terra", fallback_on=(TimeoutError, ConnectionError))
>
> # Synchronous predicate
> def should_fallback(exc: Exception) -> bool:
>     return isinstance(exc, (TimeoutError, ConnectionError))
>
> ModelFallbackMiddleware("gpt-6.1-terra", fallback_on=should_fallback)
> ```

### 模特拒绝

> [!注意]
>
> `ModelRefusalMiddleware` 需要 `langchain>=1.4.9`。

当模型拒绝时，提高[⟦T144⟧](https://reference.langchain.com/python/langchain-core/exceptions/ModelRefusalError)，而不是将拒绝作为代理的最终答案返回。提供商将拒绝（例如安全策略拒绝）报告为成功响应，因此如果没有此中间件，代理运行就会像成功一样结束。模型拒绝对于以下情况很有用：* 当模型拒绝时，运行明显失败。
* 使用 [Model fallback](#model-fallback) 在另一个模型上重试被拒绝的请求。

中间件检查每个模型响应是否有 [⟦T145⟧ content block](/oss/python/langchain/messages#content-block-reference)，其中 OpenAI、Anthropic 和 Gemini 模型生成。它还捕获在结构化`response_format`下无法解析的拒绝。它不会检测模型以普通文本形式写入的拒绝。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain.agents.middleware import ModelFallbackMiddleware, ModelRefusalMiddleware

agent = create_agent(
    model="claude-sonnet-5-5",
    tools=[],
    middleware=[
        ModelFallbackMiddleware("gpt-6.1-sol"),
        ModelRefusalMiddleware(),
    ],
)
```

将 [⟦T147⟧](https://reference.langchain.com/python/langchain/agents/middleware/model_refusal/ModelRefusalMiddleware) 列在 [⟦T148⟧](https://reference.langchain.com/python/langchain/agents/middleware/model_fallback/ModelFallbackMiddleware) 之后，以便回退捕获错误并重试下一个模型。 `ModelRetryMiddleware` 不会重试拒绝。流式传输时，模型在拒绝之前发送的文本可以在中间件引发之前到达客户端。

#### 处理拒绝

选择当模型拒绝时应用程序如何响应：

> [手风琴] 捕获错误并继续
>
> 在调用代理的地方捕获[⟦T150⟧](https://reference.langchain.com/python/langchain-core/exceptions/ModelRefusalError)。拒绝的回复不会保存到线程中，因此下一条消息会在相同模型或不同模型上正常继续对话：
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langchain.agents import create_agent
> from langchain.agents.middleware import ModelRefusalMiddleware
> from langchain_core.exceptions import ModelRefusalError
> from langgraph.checkpoint.memory import InMemorySaver
>
> agent = create_agent(
>     model="claude-sonnet-5-5",
>     tools=[],
>     middleware=[ModelRefusalMiddleware()],
>     checkpointer=InMemorySaver(),
> )
> config = {"configurable": {"thread_id": "1"}}
>
> try:
>     agent.invoke({"messages": [{"role": "user", "content": "..."}]}, config)
> except ModelRefusalError as error:
>     print(error)  # Tell the user the request was refused
>
> # The thread is still usable
> agent.invoke({"messages": [{"role": "user", "content": "Try something else"}]}, config)
> ```> [手风琴] 回退到另一个模型
>
> 将 [⟦T151⟧](https://reference.langchain.com/python/langchain/agents/middleware/model_fallback/ModelFallbackMiddleware) 列在 `ModelRefusalMiddleware` 之前，如上例所示。当模型拒绝时，将在下一个模型上重试该请求，该模型可以来自同一提供商，也可以来自不同的提供商。后备模型仍然可以拒绝相同的请求，因此当每个模型都拒绝时，请将其与其他选项之一结合起来。

> [accordion] 回退后回复用户
>
> 要回复用户而不是在每个模型拒绝时运行失败，请在 `ModelFallbackMiddleware` 之前添加一个捕获错误的中间件：
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from typing import Callable
>
> from langchain.agents import create_agent
> from langchain.agents.middleware import (
>     ModelFallbackMiddleware,
>     ModelRefusalMiddleware,
>     ModelRequest,
>     ModelResponse,
>     wrap_model_call,
> )
> from langchain.messages import AIMessage
> from langchain_core.exceptions import ModelRefusalError
>
>
> @wrap_model_call
> def reply_on_refusal(
>     request: ModelRequest,
>     handler: Callable[[ModelRequest], ModelResponse],
> ) -> ModelResponse:
>     try:
>         return handler(request)
>     except ModelRefusalError:
>         # Every model refused: reply to the user instead of failing the run
>         return ModelResponse(result=[AIMessage("I cannot help with that request.")])
>
>
> agent = create_agent(
>     model="claude-sonnet-5-5",
>     tools=[],
>     middleware=[
>         reply_on_refusal,
>         ModelFallbackMiddleware("gpt-6.1-sol"),
>         ModelRefusalMiddleware(),
>     ],
> )
> ```
>
> 当`claude-sonnet-5-5`拒绝时，请求退回到`gpt-6.1-sol`。如果该模型也拒绝，`reply_on_refusal` 返回消息。

> [手风琴] 编写自定义处理
>
> 对于其他处理，例如记录状态中的拒绝或调用 `interrupt()` 询问人员如何继续，请跳过 `ModelRefusalMiddleware` 并在您自己的中间件中检查每个响应是否有 [⟦T159⟧ content block](/oss/python/langchain/messages#content-block-reference)。参见[Custom middleware](/oss/python/langchain/middleware/custom)。

### 总结

当接近令牌限制时自动总结对话历史记录，保留最近的消息，同时压缩旧的上下文。总结对于以下方面很有用：* 超出上下文窗口的长时间运行的对话。
* 具有丰富历史的多轮对话。
* 保留完整对话上下文很重要的应用程序。

> [!注意]
>
> 摘要是面向文本的上下文压缩。它不会调整大小、缩减采样或以其他方式压缩图像/音频/视频有效负载。 `keep` 保留的最新消息仍包含其原始多模式块，而汇总的旧多模式消息仅由生成的文本摘要表示。对于图像较多的应用程序，将媒体存储在文件系统或对象存储中，并通过消息历史记录传递 URL 或文件引用。

**API参考：** [⟦T161⟧](https://reference.langchain.com/python/langchain/agents/middleware/summarization/SummarizationMiddleware)

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain.agents.middleware import SummarizationMiddleware

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[your_weather_tool, your_calculator_tool],
    middleware=[
        SummarizationMiddleware(
            model="gpt-5.4-mini",
            trigger=("tokens", 4000),
            keep=("messages", 20),
        ),
    ],
)
```> [手风琴] 配置选项
>
>> [!提示]
>>
>> `trigger` 和 `keep` 的`fraction` 条件（如下所示）依赖于聊天模型的 [profile data](/oss/python/langchain/models#model-profiles)。如果数据不可用，请使用其他条件或手动指定：
>>
>> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > from langchain.chat_models import init_chat_model
> >
> > custom_profile = {
> >     "max_input_tokens": 100_000,
> >     # ...
> > }
> > model = init_chat_model("gpt-6.1-sol", profile=custom_profile)
> > ```
>
> **型号** `string | BaseChatModel` *必填*
>
> 用于生成摘要的模型。可以是模型标识符字符串（例如，`'openai:gpt-5.4-mini'`）或`BaseChatModel`实例。请参阅[⟦T168⟧](https://reference.langchain.com/python/langchain/chat_models/base/init_chat_model)了解更多信息。
>
> **触发** `ContextSize | TriggerClause | list[ContextSize | TriggerClause] | None`
>
> 触发汇总的条件。可以是：
>
> * 单个[⟦T170⟧](https://reference.langchain.com/python/langchain/agents/middleware/summarization/ContextSize)元组（必须满足指定阈值）
> * 单个 [⟦T171⟧](https://reference.langchain.com/python/langchain/agents/middleware/summarization/TriggerClause) 字典（必须满足所有指定的阈值 - AND 逻辑）
> * 混合任一形式的列表（任何项目都必须满足 - OR 逻辑）
>
> 支持的阈值有：
>
> * `fraction` (float): 模型上下文大小的分数 (0-1)
> * `tokens` (int): 绝对令牌数
> * `messages` (int): 消息计数
>
> [⟦T175⟧](https://reference.langchain.com/python/langchain/agents/middleware/summarization/ContextSize) 元组恰好表达一个阈值。 [⟦T176⟧](https://reference.langchain.com/python/langchain/agents/middleware/summarization/TriggerClause) 字典可以包含一个或多个阈值，例如`{"tokens": 4000, "messages": 10}`，并且必须满足字典中的所有阈值（AND）。
>
> 每个 [⟦T178⟧](https://reference.langchain.com/python/langchain/agents/middleware/summarization/TriggerClause) 字典必须指定至少一个阈值。如果不提供`trigger`，则不会自动触发汇总。
>> 有关更多信息，请参阅 [⟦T180⟧](https://reference.langchain.com/python/langchain/agents/middleware/summarization/ContextSize) 和 [⟦T181⟧](https://reference.langchain.com/python/langchain/agents/middleware/summarization/TriggerClause) 的 API 参考。
>
> **保留** `ContextSize`（默认值：('messages', 20)）
>
> 总结后要保留多少上下文。准确指定以下之一：
>
> * `fraction` (float)：要保留的模型上下文大小的分数 (0-1)
> * `tokens` (int): 要保留的绝对令牌计数
> * `messages` (int): 要保留的最近消息数
>
> 有关更多信息，请参阅 [⟦T186⟧](https://reference.langchain.com/python/langchain/agents/middleware/summarization/ContextSize) 的 API 参考。
>
> **令牌计数器** `function`
>
> 自定义令牌计数功能。默认为基于字符的计数。
>
> **摘要_提示** `string`
>
> 自定义摘要提示模板。如果未指定，则使用内置模板。模板应包含 `{messages}` 占位符，用于插入对话历史记录。
>
> **trim_tokens_to_summarize** `number`（默认值：4000）
>
> 生成摘要时要包含的最大标记数。在汇总之前，消息将被修剪以适应此限制。
>
> **max_tokens_before_summary** `number` *已弃用*
>
> **已弃用：** 使用 `trigger: ("tokens", value)` 代替。触发汇总的令牌阈值。
>
> **messages_to_keep** `number` *已弃用*
>
> **已弃用：** 使用 `keep: ("messages", value)` 代替。要保留的最近消息。> [手风琴] 完整示例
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
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langchain.agents import create_agent
> from langchain.agents.middleware import SummarizationMiddleware
>
>
> # Single condition: trigger if tokens >= 4000
> agent = create_agent(
>     model="gpt-6.1-sol",
>     tools=[your_weather_tool, your_calculator_tool],
>     middleware=[
>         SummarizationMiddleware(
>             model="gpt-5.4-mini",
>             trigger=("tokens", 4000),
>             keep=("messages", 20),
>         ),
>     ],
> )
>
> # Multiple conditions: trigger if number of tokens >= 3000 OR messages >= 6
> agent2 = create_agent(
>     model="gpt-6.1-sol",
>     tools=[your_weather_tool, your_calculator_tool],
>     middleware=[
>         SummarizationMiddleware(
>             model="gpt-5.4-mini",
>             trigger=[
>                 ("tokens", 3000),
>                 ("messages", 6),
>             ],
>             keep=("messages", 20),
>         ),
>     ],
> )
>
> # AND logic: trigger only when tokens >= 4000 AND messages >= 10
> agent3 = create_agent(
>     model="gpt-6.1-sol",
>     tools=[your_weather_tool, your_calculator_tool],
>     middleware=[
>         SummarizationMiddleware(
>             model="gpt-5.4-mini",
>             trigger={"tokens": 4000, "messages": 10},
>             keep=("messages", 20),
>         ),
>     ],
> )
>
> # Combine AND and OR: trigger if (tokens >= 5000 AND messages >= 3)
> # OR (tokens >= 3000 AND messages >= 6)
> agent4 = create_agent(
>     model="gpt-6.1-sol",
>     tools=[your_weather_tool, your_calculator_tool],
>     middleware=[
>         SummarizationMiddleware(
>             model="gpt-5.4-mini",
>             trigger=[
>                 {"tokens": 5000, "messages": 3},
>                 {"tokens": 3000, "messages": 6},
>             ],
>             keep=("messages", 20),
>         ),
>     ],
> )
>
> # Using fractional limits
> agent5 = create_agent(
>     model="gpt-6.1-sol",
>     tools=[your_weather_tool, your_calculator_tool],
>     middleware=[
>         SummarizationMiddleware(
>             model="gpt-5.4-mini",
>             trigger=("fraction", 0.8),
>             keep=("fraction", 0.3),
>         ),
>     ],
> )
> ```

### 人机交互

在执行之前暂停代理执行，以便人工批准、编辑或拒绝工具调用。 [Human-in-the-loop](/oss/python/langchain/human-in-the-loop) 适用于以下情况：

* 需要人工批准的高风险操作（例如数据库写入、金融交易）。
* 强制进行人工监督的合规工作流程。
* 长时间运行的对话，人工反馈指导代理。**API参考：** [⟦T201⟧](https://reference.langchain.com/python/langchain/agents/middleware/human_in_the_loop/HumanInTheLoopMiddleware)

默认情况下，中间件每个模型轮暂停一次。将 `interrupt_mode="per_call"` 设置为每次工具调用暂停一次，每个中断均由其 ID 应答。参见[Set the interrupt mode](/oss/python/langchain/human-in-the-loop#set-the-interrupt-mode)。

> [!警告]
>
> 人机循环中间件需要 [checkpointer](/oss/python/langgraph/checkpointers#checkpoints) 来维持中断状态。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langgraph.checkpoint.memory import InMemorySaver


def your_read_email_tool(email_id: str) -> str:
    """Mock function to read an email by its ID."""
    return f"Email content for ID: {email_id}"

def your_send_email_tool(recipient: str, subject: str, body: str) -> str:
    """Mock function to send an email."""
    return f"Email sent to {recipient} with subject '{subject}'"

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[your_read_email_tool, your_send_email_tool],
    checkpointer=InMemorySaver(),
    middleware=[
        HumanInTheLoopMiddleware(
            interrupt_on={
                "your_send_email_tool": {
                    "allowed_decisions": ["approve", "edit", "reject"],
                },
                "your_read_email_tool": False,
            }
        ),
    ],
)
```

> [!提示]
>
> 有关完整示例、配置选项和集成模式，请参阅 [Human-in-the-loop documentation](/oss/python/langchain/human-in-the-loop)。

观看这个 [video guide](https://www.youtube.com/watch?v=SpfT6-YAVPk) 演示人机循环中间件行为。

### 模型调用限制

限制模型调用的数量，以防止无限循环或过高的成本。模型调用限制对于以下情况很有用：

* 防止失控的代理进行过多的 API 调用。
* 对生产部署实施成本控制。
* 测试座席在特定呼叫预算内的行为。

**API参考：** [⟦T203⟧](https://reference.langchain.com/python/langchain/agents/middleware/model_call_limit/ModelCallLimitMiddleware)

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain.agents.middleware import ModelCallLimitMiddleware
from langgraph.checkpoint.memory import InMemorySaver

agent = create_agent(
    model="gpt-6.1-sol",
    checkpointer=InMemorySaver(),  # Required for thread limiting
    tools=[],
    middleware=[
        ModelCallLimitMiddleware(
            thread_limit=10,
            run_limit=5,
            exit_behavior="end",
        ),
    ],
)
```

观看这个 [video guide](https://www.youtube.com/watch?v=nJEER0uaNkE) 演示模型调用限制中间件行为。> [手风琴] 配置选项
>
> **线程限制** `number`
>
> 线程中所有运行的最大模型调用数。默认为无限制。
>
> **运行限制** `number`
>
> 每次调用的最大模型调用数。默认为无限制。
>
> **exit_behavior** `string`（默认：结束）
>
> 达到限制时的行为。选项：`'end'`（优雅终止）或`'error'`（引发异常）

### 工具调用限制

通过限制工具调用的数量来控制代理执行，无论是在所有工具中全局还是针对特定工具。工具调用限制对于以下用途很有用：

* 防止过度调用昂贵的外部 API。
* 限制网络搜索或数据库查询。
* 对特定工具的使用实施速率限制。
* 防止代理失控循环。

**API参考：** [⟦T209⟧](https://reference.langchain.com/python/langchain/agents/middleware/tool_call_limit/ToolCallLimitMiddleware)

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain.agents.middleware import ToolCallLimitMiddleware

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[search_tool, database_tool],
    middleware=[
        # Global limit
        ToolCallLimitMiddleware(thread_limit=20, run_limit=10),
        # Tool-specific limit
        ToolCallLimitMiddleware(
            tool_name="search",
            thread_limit=5,
            run_limit=3,
        ),
    ],
)
```

观看这个 [video guide](https://www.youtube.com/watch?v=6gYlaJJ8t0w) 演示工具调用限制中间件行为。> [手风琴] 配置选项
>
> **工具名称** `string`
>
> 要限制的特定工具的名称。如果未提供，限制适用于**全球所有工具**。
>
> **线程限制** `number`
>
> 线程（对话）中所有运行的最大工具调用数。在具有相同线程 ID 的多次调用中保持不变。需要检查指针来维护状态。 `None`表示无线程限制。
>
> **运行限制** `number`
>
> 每次调用的最大工具调用数（一条用户消息 → 响应周期）。每条新用户消息都会重置。 `None` 表示无运行限制。
>
> **注意：** 必须至少指定 `thread_limit` 或 `run_limit` 之一。
>
> **exit_behavior** `string`（默认：继续）
>
> 达到限制时的行为：
>
> * `'continue'`（默认）- 使用错误消息阻止超出的工具调用，让其他工具和模型继续。模型根据错误消息决定何时结束。
> * `'error'` - 引发 `ToolCallLimitExceededError` 异常，立即停止执行
> * `'end'` - 立即停止执行，并针对超出的工具调用发出 `ToolMessage` 和 AI 消息。仅在限制单个工具时有效；如果其他工具有挂起的调用，则会引发 `NotImplementedError`。> [手风琴] 完整示例
>
> 通过以下方式指定限制：
>
> * **线程限制** - 对话中所有运行的最大调用数（需要检查点）
> * **运行限制** - 每次调用的最大调用次数（每轮重置）
>
> 退出行为：
>
> * `'continue'`（默认）- 阻止超出的呼叫并显示错误消息，代理继续
> * `'error'` - 立即引发异常
> * `'end'` - 使用 ToolMessage + AI 消息停止（仅限单工具场景）
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langchain.agents import create_agent
> from langchain.agents.middleware import ToolCallLimitMiddleware
>
>
> global_limiter = ToolCallLimitMiddleware(thread_limit=20, run_limit=10)
> search_limiter = ToolCallLimitMiddleware(tool_name="search", thread_limit=5, run_limit=3)
> database_limiter = ToolCallLimitMiddleware(tool_name="query_database", thread_limit=10)
> strict_limiter = ToolCallLimitMiddleware(tool_name="scrape_webpage", run_limit=2, exit_behavior="error")
>
> agent = create_agent(
>     model="gpt-6.1-sol",
>     tools=[search_tool, database_tool, scraper_tool],
>     middleware=[global_limiter, search_limiter, database_limiter, strict_limiter],
> )
> ```

### PII 检测

使用可配置策略检测和处理对话中的个人身份信息 (PII)。 PII 检测有以下用途：

* 具有合规性要求的医疗保健和金融应用。
* 需要清理日志的客户服务代理。
* 任何处理敏感用户数据的应用程序。> [!注意]
>
> 对于 `apply_to_output=True`，`PIIMiddleware` 在代理将其写入状态之前将策略应用于每个模型回复，因此只有经过编辑的文本才会到达 `stream()` 输出、检查点、最终结果和稍后的模型调用。该模型的令牌不流式传输：回复以 `messages` 流模式作为一条消息到达。中间件不检查工具调用参数或状态推理或`stream()`输出。痕迹和`astream_events()`与`version="v1"`或`"v2"`仍然记录原始回复。此行为需要`langchain>=1.7.0`。
>
> 早期版本会在每次模型调用后检查最后一条 AI 消息，并在代理状态下对其应用策略，因此最终结果和以后的模型调用会看到经过编辑的文本。 `stream()` 的输出未经过编辑：`messages` 流模式下的模型标记、`updates` 流模式下的模型步骤条目、检查前拍摄的 `values` 快照以及模型调用后保存的检查点仍然包含原始文本。

**API参考：** [⟦T240⟧](https://reference.langchain.com/python/langchain/agents/middleware/pii/PIIMiddleware)

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain.agents.middleware import PIIMiddleware

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[],
    middleware=[
        PIIMiddleware("email", strategy="redact", apply_to_input=True),
        PIIMiddleware("credit_card", strategy="mask", apply_to_input=True),
    ],
)
```

#### 自定义 PII 类型

您可以通过提供 `detector` 参数来创建自定义 PII 类型。这使您可以检测内置类型之外的特定于您的用例的模式。

**创建自定义检测器的三种方法：**1. **Regex模式字符串** - 简单模式匹配

2. **自定义函数** - 带验证的复杂检测逻辑

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import re

from langchain.agents import create_agent
from langchain.agents.middleware import PIIMatch, PIIMiddleware


# Method 1: Regex pattern string
agent1 = create_agent(
    model="gpt-6.1-sol",
    tools=[],
    middleware=[
        PIIMiddleware(
            "api_key",
            detector=r"sk-[a-zA-Z0-9]{32}",
            strategy="block",
        ),
    ],
)

# Method 2: Compiled regex pattern
agent2 = create_agent(
    model="gpt-6.1-sol",
    tools=[],
    middleware=[
        PIIMiddleware(
            "phone_number",
            detector=re.compile(r"\+?\d{1,3}[\s.-]?\d{3,4}[\s.-]?\d{4}"),
            strategy="mask",
        ),
    ],
)

# Method 3: Custom detector function
def detect_ssn(content: str) -> list[PIIMatch]:
    """Detect SSNs with validation."""
    matches: list[PIIMatch] = []
    pattern = r"\d{3}-\d{2}-\d{4}"
    for match in re.finditer(pattern, content):
        ssn = match.group(0)
        # Validate: first 3 digits shouldn't be 000, 666, or 900-999
        first_three = int(ssn[:3])
        if first_three not in [0, 666] and not (900 <= first_three <= 999):
            matches.append({
                "type": "ssn",
                "value": ssn,
                "start": match.start(),
                "end": match.end(),
            })
    return matches

agent3 = create_agent(
    model="gpt-6.1-sol",
    tools=[],
    middleware=[
        PIIMiddleware(
            "ssn",
            detector=detect_ssn,
            strategy="hash",
        ),
    ],
)
```

**自定义检测器函数签名：**

检测器函数必须接受字符串（内容）并返回匹配项：

返回 `PIIMatch` 对象的列表：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents.middleware import PIIMatch


def detector(content: str) -> list[PIIMatch]:
    return [
        {
            "type": "custom_type",
            "value": "matched_text",
            "start": 0,
            "end": 12,
        },
        # ... more matches
    ]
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
> **pii_type** `string` *必填*
>
> 要检测的 PII 类型。可以是内置类型（`email`、`credit_card`、`ip`、`mac_address`、`url`）或自定义类型名称。
>
> **策略** `string`（默认：编辑）
>
> 如何处理检测到的 PII。选项：
>
> * `'block'` - 检测到时引发异常
> * `'redact'` - 替换为 `[REDACTED_{PII_TYPE}]`
> * `'mask'` - 部分屏蔽（例如，`****-****-****-1234`）
> * `'hash'` - 替换为确定性哈希
>
> **探测器** `function | regex`
>
> 自定义检测器函数或正则表达式模式。如果未提供，则使用 PII 类型的内置检测器。
>
> **apply_to_input** `boolean`（默认值：True）
>
> 模型调用前查看用户留言
>
> **apply_to_output** `boolean` （默认值：False）
>
> 模型调用后查看AI消息。对于 `langchain>=1.7.0`，检查在 `stream()` 发出回复或检查点存储回复之前运行，因此模型的令牌不会流式传输。在早期版本中，修订适用于代理状态，而不适用于已使用 `stream()` 进行流式传输的输出。
>
> **apply_to_tool_results** `boolean`（默认值：False）
>
> 执行后检查工具结果消息

### 待办事项列表为代理配备任务规划和跟踪功能，以执行复杂的多步骤任务。待办事项列表对于以下用途很有用：

* 复杂的多步骤任务需要跨多个工具进行协调。
* 长期运行的操作，其中进度可见性非常重要。

> [!注意]
>
> 该中间件自动为座席提供`write_todos`工具和系统提示，以指导有效的任务规划。

**API参考：** [⟦T264⟧](https://reference.langchain.com/python/langchain/agents/middleware/todo/TodoListMiddleware)

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain.agents.middleware import TodoListMiddleware

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[read_file, write_file, run_tests],
    middleware=[TodoListMiddleware()],
)
```

观看这个 [video guide](https://www.youtube.com/watch?v=yTWocbVKQxw) 演示待办事项列表中间件行为。

> [手风琴] 配置选项
>
> **系统提示** `string`
>
> 自定义系统提示，指导待办事项的使用。如果未指定，则使用内置提示。
>
> **工具描述** `string`
>
> `write_todos` 工具的自定义描述。如果未指定，则使用内置描述。

### LLM 工具选择器

在调用主模型之前，使用LLM智能地选择相关工具。 LLM 工具选择器可用于以下用途：

* 具有许多工具（10+）的代理，其中大多数工具与每个查询都不相关。
* 通过过滤不相关的工具来减少代币使用。
* 提高模型焦点和准确性。该中间件使用结构化输出来询问法学硕士哪些工具与当前查询最相关。结构化输出模式定义了可用的工具名称和描述。模型提供者通常会将此结构化输出信息添加到幕后的系统提示中。

**API参考：** [⟦T268⟧](https://reference.langchain.com/python/langchain/agents/middleware/tool_selection/LLMToolSelectorMiddleware)

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain.agents.middleware import LLMToolSelectorMiddleware

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[tool1, tool2, tool3, tool4, tool5, ...],
    middleware=[
        LLMToolSelectorMiddleware(
            model="gpt-5.4-mini",
            max_tools=3,
            always_include=["search"],
        ),
    ],
)
```

> [手风琴] 配置选项
>
> **型号** `string | BaseChatModel`
>
> 工具选择模型。可以是模型标识符字符串（例如，`'openai:gpt-5.4-mini'`）或`BaseChatModel`实例。请参阅[⟦T272⟧](https://reference.langchain.com/python/langchain/chat_models/base/init_chat_model)了解更多信息。
>
> 默认为代理的主要模型。
>
> **系统提示** `string`
>
> 选型说明。如果未指定，则使用内置提示。
>
> **最大工具** `number`
>
> 选择的工具的最大数量。如果模型选择更多，则仅使用第一个 max_tools。如果没有指定则没有限制。
>
> **始终包含** `list[string]`
>
> 无论选择如何，始终包含工具名称。这些不计入 max_tools 限制。
>
> **最大重试次数** `number`（默认值：1）
>
> 如果选择模型返回格式错误的响应（不是带有 `tools` 列表的字典），则初始调用后的最大重试尝试次数。必须是`>= 0`。
>> **on_parsing_failure** `'error' | 'none' | 'all' | list[string] | callable` （默认：错误）
>
> `max_retries` 耗尽后的行为，并且响应仍然格式错误：
>
> * `'error'`：提高`ValueError`。
> * `'none'`：不选择任何工具。
> * `'all'`：选择每个可用的工具。
> * 要回退的工具名称列表。
> * 一个可调用函数，它接受最后一个（格式错误的）响应并返回要使用的工具名称。
>
> 后备工具不受 `max_tools` 的限制。

### 路由器型号

> [!注意]
>
> `ModelRouterMiddleware` 处于测试阶段，需要 `langchain>=1.5.0`。其 API 可能会更改，恕不另行通知。

为使用 [decision model](/oss/python/langchain/decision-models) 运行的每个代理选择型号。在运行开始之前，中间件会要求决策模型根据最新的人工消息选择一个命名的 `ModelChoice` 条目，然后将该模型用于运行中的每个模型调用。答案以`model_route`的形式存储在代理状态中。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain.agents.middleware import ModelChoice, ModelRouterMiddleware
from langchain_typesafe import TypeSafeClassifier

router = ModelRouterMiddleware(
    classifier=TypeSafeClassifier(),
    choices={
        "fast": ModelChoice(
            model="openai:gpt-6-luna",
            criteria="Direct lookups, extraction, and localized changes with explicit targets.",
        ),
        "powerful": ModelChoice(
            model="openai:gpt-6.1-sol",
            criteria="Architecture, novel root-cause reasoning, and high-stakes decisions.",
        ),
    },
    instructions="Choose the least costly model that can complete the task safely.",
)

agent = create_agent("openai:gpt-6-luna", middleware=[router])
```> [手风琴] 配置选项
>
> **选择** `Mapping[str, ModelChoice]` *必填*
>
> 命名模型选择。每个键是决策模型选择的路线标签，每个值是一个包含两个字段的`ModelChoice`：
>
> * `model` (`str | BaseChatModel`)：[⟦T294⟧](https://reference.langchain.com/python/langchain/chat_models/base/init_chat_model) 或`BaseChatModel` 实例接受的模型标识符字符串。实例按原样使用。
> * `criteria`：模型适合的任务的描述。可以是字符串或任何其他 JSON 兼容的值。
>
> 必须包含至少一个选择。
>
> **说明** `str | dict | list` *必填*
>
> 选择路线时决策模型遵循的说明。
>
> **分类器** `BaseDecisionModel` *必填*
>
> [⟦T299⟧](https://reference.langchain.com/python/langchain-core/decisions/base/BaseDecisionModel) 选择路线。如果它引发错误，错误将传播并且运行结束，而不是回退到另一个模型。

路由器路由最新的人工消息，如果代理状态没有，则引发`ValueError`。

### 自动模式

> [!注意]
>
> `AutoModeMiddleware` 处于测试阶段，需要 `langchain>=1.5.0`。其 API 可能会更改，恕不另行通知。使用 [decision model](/oss/python/langchain/decision-models) 阻止有风险的工具调用。在每次调用您列出的工具之前，中间件都会向决策模型询问该调用有风险或未经用户授权的概率。概率为 `0.5` 或更高的调用返回错误 `ToolMessage` 而不是运行。您未列出的工具在不分类的情况下运行。自动模式阻止呼叫；要让人批准它们，请使用[Human-in-the-loop](#human-in-the-loop)。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain.agents.middleware import AutoModeMiddleware
from langchain.tools import tool
from langchain_typesafe import TypeSafeClassifier


@tool
def delete_all_backups() -> str:
    """Delete every backup. This action cannot be undone."""
    return "Backups deleted."


agent = create_agent(
    "openai:gpt-6.1-sol",
    tools=[delete_all_backups],
    middleware=[
        AutoModeMiddleware(
            tools=[delete_all_backups],
            classifier=TypeSafeClassifier(),
        )
    ],
)
```

> [手风琴] 配置选项
>
> **工具** `list[str | BaseTool]` *必需*
>
> 在运行之前进行分类的工具名称或`BaseTool`实例。未列出的工具无需分类即可运行。必须包含至少一种工具。
>
> **分类器** `BaseDecisionModel` *必填*
>
> [⟦T308⟧](https://reference.langchain.com/python/langchain-core/decisions/base/BaseDecisionModel) 对每个呼叫进行分类。它接收建议的工具调用（`id`、`name`和`args`）、工具描述以及最多 30 条最新消息。如果它引发错误，则错误会传播并且该工具不会运行。
>
> **说明** `str`
>
> 分类指令发送至决策模型。如果未指定，则使用内置指令。内置指令将破坏性操作、凭据访问、外部共享以及用户未明确授权的操作视为有风险。
>> **标准** `NoulCriteria | None`（默认值：无）
>
> 阻止的结果 (`true`) 和允许的结果 (`false`) 的描述。如果未指定，则不发送任何条件，并且决策模型依赖于`instructions`。

### 工具搜索

`ToolSearchMiddleware` 让模型按需发现工具，而不是预先接收每个工具模式。当代理拥有大量工具目录但每个请求只需要几个工具时，请使用它。

> [!注意]
>
> 工具搜索需要`langchain>=1.6.0`。中间件处于测试阶段。

**API参考：** [⟦T319⟧](https://reference.langchain.com/python/langchain/agents/middleware/tool_search/ToolSearchMiddleware)

在`searchable_tools`中传递工具名称或实例，或用`extras={"defer_loading": True}`标记工具。您不推迟的工具仍然可供模型使用。默认情况下，`tool_search` 最多返回五个关键字匹配。后续模型调用时模型可以直接调用匹配工具。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain.agents.middleware import ToolSearchMiddleware
from langchain.tools import tool


@tool
def lookup_order(order_id: str) -> str:
    """Look up the delivery status of a customer order by ID."""
    return "OUT_FOR_DELIVERY"


agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[lookup_order],
    middleware=[ToolSearchMiddleware(searchable_tools=["lookup_order"])],
)
```| `loading` |模型如何使用搜索结果 |
| - | - |
| `"bind"`（默认）|为后续模型请求添加匹配工具，以便模型可以直接调用它们。 |
| `"dispatch"` |返回与 `call_tool` 一起使用的匹配工具架构。搜索不会更改模型的工具列表，这有助于保留提示缓存。 |
| `None` |返回匹配的工具模式，而不添加执行它们的方法。将此与 [interpreters](/oss/python/deepagents/interpreters) 或其他工具执行中间件一起使用。 |
| `"native"` |在受支持的 Anthropic 和 OpenAI 型号上使用服务器端搜索。没有自动回退到客户端搜索。 |

对于客户端搜索，默认检索器是`BM25ToolRetriever`。请参阅下面的示例，了解语义工具搜索、与代码解释器一起使用以及可搜索工具的运行时确定（例如，由用户）。

> [手风琴] 语义工具搜索
>
> 对于语义匹配，将 `EmbeddingToolRetriever` 作为 `retriever` 传递。使用嵌入模型或向量存储对其进行配置。默认内存存储需要 NumPy。不要在本机模式下传递检索器。
>
> 此示例传递由 OpenAI 嵌入支持的显式 `InMemoryVectorStore`。安装`langchain-openai`和`numpy`。在第一个示例中使用此中间件来搜索 `lookup_order`。
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langchain.agents.middleware import EmbeddingToolRetriever, ToolSearchMiddleware
> from langchain_core.vectorstores import InMemoryVectorStore
> from langchain_openai import OpenAIEmbeddings
>
> vector_store = InMemoryVectorStore(OpenAIEmbeddings(model="text-embedding-3-small"))
> middleware = ToolSearchMiddleware(
>     retriever=EmbeddingToolRetriever(vectorstore=vector_store),
>     searchable_tools=["lookup_order"],
> )
> ```> [手风琴] 提供商工具搜索
>
>> [!注意]
>>
>> 需要具有服务器端工具搜索支持的模型：Anthropic (Claude Sonnet 4+/Opus 4+/Haiku 4.5+) 或 OpenAI (gpt-5.5+)。其他提供商提出`ValueError`。
>
> 如果您已经使用 [⟦T337⟧](https://reference.langchain.com/python/langchain/agents/middleware/provider_tool_search/ProviderToolSearchMiddleware)，请在 `ToolSearchMiddleware` 上设置 `loading="native"` 以保留提供商端搜索。保留您的 `searchable_tools` 列表或现有的 `defer_loading` 标志。在提供商之间切换时，本机模式不会翻译搜索历史记录。
>
> 这些示例使用上面定义的 `lookup_order` 工具。为您使用的提供商安装 `langchain-openai` 或 `langchain-anthropic`。
>
> ```python OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langchain.agents import create_agent
> from langchain.agents.middleware import ToolSearchMiddleware
>
> agent = create_agent(
>     model="openai:gpt-6.1-sol",
>     tools=[lookup_order],
>     middleware=[ToolSearchMiddleware(loading="native", searchable_tools=["lookup_order"])],
> )
> ```
>
> ```python Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langchain.agents import create_agent
> from langchain.agents.middleware import ToolSearchMiddleware
>
> agent = create_agent(
>     model="anthropic:claude-opus-5-5",
>     tools=[lookup_order],
>     middleware=[ToolSearchMiddleware(loading="native", searchable_tools=["lookup_order"])],
> )
> ```> [accordion] 构建自定义工具检索器
>
> 实施 `ToolRetriever` 来控制客户端搜索排名和过滤工具的方式。中间件将查询、当前可搜索目录和工具运行时传递给您的 `retrieve` 方法。以最佳优先顺序返回 `SearchHit` 对象。每个命中都包含目录中的一个工具和一个可选乐谱。
>
> 此示例匹配精确的工具名称，忽略大小写：
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from collections.abc import Sequence
>
> from langchain.agents.middleware import ToolSearchMiddleware
> from langchain.agents.middleware.tool_search import SearchHit, ToolRetriever
> from langchain.tools import BaseTool, ToolRuntime
>
>
> class ExactNameRetriever(ToolRetriever):
>     def retrieve(
>         self, query: str, tools: Sequence[BaseTool], runtime: ToolRuntime
>     ) -> list[SearchHit]:
>         name = query.strip().casefold()
>         return [SearchHit(tool=tool) for tool in tools if tool.name.casefold() == name]
>
>
> middleware = ToolSearchMiddleware(
>     retriever=ExactNameRetriever(),
>     searchable_tools=["lookup_order"],
> )
> ```
>
> 使用此中间件代替第一个示例中的默认中间件。要在没有线程执行器的情况下异步运行检索，还可以使用相同的参数和返回类型实现`async def aretrieve`。否则，异步代理在执行器中运行`retrieve`。> [accordion] 在代码解释器中运行发现的工具
>
> 当模型应从代码运行已发现的工具时设置`loading=None`。安装 `langchain-quickjs` 并将 `CodeInterpreterMiddleware` 放在 `ToolSearchMiddleware` 之前，以便解释器在搜索将工具从模型中隐藏之前看到这些工具。将该工具添加到 `ptc` 允许列表中，并用 `defer_loading` 进行标记。该标志使工具架构远离解释器提示，而无需从解释器中删除该工具。
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langchain.agents import create_agent
> from langchain.agents.middleware import ToolSearchMiddleware
> from langchain.tools import tool
> from langchain_quickjs import CodeInterpreterMiddleware
>
>
> @tool(extras={"defer_loading": True})
> def lookup_order(order_id: str) -> str:
>     """Look up the delivery status of a customer order by ID."""
>     return "OUT_FOR_DELIVERY"
>
>
> agent = create_agent(
>     model="openai:gpt-6.1-sol",
>     tools=[lookup_order],
>     middleware=[
>         CodeInterpreterMiddleware(ptc=["lookup_order"]),
>         ToolSearchMiddleware(loading=None),
>     ],
> )
> ```
>
> `tool_search`返回schema后，模型可以在`eval`中运行`await tools.lookupOrder({ order_id: "123" })`。
>
>> [!警告]
>>
>> 解释器调用绕过每个工具的人工批准。仅公开解释器代码无需批准即可运行的工具。

> [手风琴] 在运行时选择可搜索工具
>
> 传递一个 `searchable_tools(state, runtime)` 可调用来定义每个请求的目录。它的返回值替换了从延迟标志构建的目录。在此示例中，上下文设置控制第一个示例中的`lookup_order`工具是延迟还是预先可见。
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from collections.abc import Mapping
> from dataclasses import dataclass
> from typing import Any
>
> from langchain.agents import create_agent
> from langchain.agents.middleware import ToolSearchMiddleware
> from langchain.tools import BaseTool
> from langgraph.runtime import Runtime
>
>
> @dataclass
> class Context:
>     defer_order_lookup: bool
>
>
> def order_catalog(_state: Mapping[str, Any], runtime: Runtime[Context]) -> list[BaseTool]:
>     return [lookup_order] if runtime.context.defer_order_lookup else []
>
>
> agent = create_agent(
>     model="openai:gpt-6.1-sol",
>     tools=[lookup_order],
>     middleware=[ToolSearchMiddleware(searchable_tools=order_catalog)],
>     context_schema=Context,
> )
>
> agent.invoke(
>     {"messages": [{"role": "user", "content": "What is the status of order 123?"}]},
>     context=Context(defer_order_lookup=True),
> )
> ```
>
> 如果可调用是异步的，则使用异步代理 API，例如 `ainvoke`。推迟工具并不限制访问。要强制谁可以运行工具，请使用 [tool-call hook](/oss/python/langchain/middleware/custom#wrap-style-hooks)。

### 外壳工具向代理公开持久 shell 会话以执行命令。 Shell 工具中间件可用于以下用途：

* 需要执行系统命令的代理
* 开发和部署自动化任务
* 测试和验证工作流程
* 文件系统操作和脚本执行

> [!警告]
>
> **安全注意事项**：使用适当的执行策略（`HostExecutionPolicy`、`DockerExecutionPolicy` 或 `CodexSandboxExecutionPolicy`）来匹配您的部署的安全要求。

> [!注意]
>
> **限制**：持久 shell 会话当前不支持中断（人机交互）。我们预计将来会增加对此的支持。

**API参考：** [⟦T365⟧](https://reference.langchain.com/python/langchain/agents/middleware/shell_tool/ShellToolMiddleware)

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain.agents.middleware import (
    ShellToolMiddleware,
    HostExecutionPolicy,
)

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[search_tool],
    middleware=[
        ShellToolMiddleware(
            workspace_root="/workspace",
            execution_policy=HostExecutionPolicy(),
        ),
    ],
)
```> [手风琴] 配置选项
>
> **工作空间根目录** `str | Path | None`
>
> shell 会话的基目录。如果省略，则在代理启动时创建临时目录，并在代理结束时删除。
>
> **启动命令** `tuple[str, ...] | list[str] | str | None`
>
> 会话开始后按顺序执行的可选命令
>
> **关机命令** `tuple[str, ...] | list[str] | str | None`
>
> 会话关闭之前执行的可选命令
>
> **执行策略** `BaseExecutionPolicy | None`
>
> 控制超时、输出限制和资源配置的执行策略。选项：
>
> * `HostExecutionPolicy` - 完全主机访问（默认）；最适合代理已在容器或虚拟机内运行的受信任环境
> * `DockerExecutionPolicy` - 为每个代理运行启动一个单独的 Docker 容器，提供更严格的隔离
> * `CodexSandboxExecutionPolicy` - 重用 Codex CLI 沙箱以实现额外的系统调用/文件系统限制
>
> **编辑规则** `tuple[RedactionRule, ...] | list[RedactionRule] | None`
>
> 可选的编辑规则，用于在将命令输出返回到模型之前对其进行清理。
>
>> [!警告]
>>
>> 编辑规则在执行后应用，并且在使用 `HostExecutionPolicy` 时不会防止机密或敏感数据的泄露。
>
> **工具描述** `str | None`
>> 已注册 shell 工具描述的可选覆盖
>
> **工具名称** `str`（默认：shell）
>
> 已注册 shell 工具的名称。
>
> **shell_命令** `Sequence[str] | str | None`
>
> 用于启动持久会话的可选 shell 可执行文件（字符串）或参数序列。默认为`/bin/bash`。
>
> **环境** `Mapping[str, Any] | None`
>
> 提供给 shell 会话的可选环境变量。在命令执行之前，值被强制转换为字符串。

> [手风琴] 完整示例
>
> 中间件提供了一个持久的 shell 会话，代理可以使用该会话来顺序执行命令。
>
> **执行政策：**
>
> * `HostExecutionPolicy`（默认）- 具有完全主机访问权限的本机执行
> * `DockerExecutionPolicy` - 隔离的 Docker 容器执行
> * `CodexSandboxExecutionPolicy` - 通过 Codex CLI 沙盒执行
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langchain.agents import create_agent
> from langchain.agents.middleware import (
>     ShellToolMiddleware,
>     HostExecutionPolicy,
>     DockerExecutionPolicy,
>     RedactionRule,
> )
>
>
> # Basic shell tool with host execution
> agent = create_agent(
>     model="gpt-6.1-sol",
>     tools=[search_tool],
>     middleware=[
>         ShellToolMiddleware(
>             workspace_root="/workspace",
>             execution_policy=HostExecutionPolicy(),
>         ),
>     ],
> )
>
> # Docker isolation with startup commands
> agent_docker = create_agent(
>     model="gpt-6.1-sol",
>     tools=[],
>     middleware=[
>         ShellToolMiddleware(
>             workspace_root="/workspace",
>             startup_commands=["pip install requests", "export PYTHONPATH=/workspace"],
>             execution_policy=DockerExecutionPolicy(
>                 image="python:3.11-slim",
>                 command_timeout=60.0,
>             ),
>         ),
>     ],
> )
>
> # With output redaction (applied post execution)
> agent_redacted = create_agent(
>     model="gpt-6.1-sol",
>     tools=[],
>     middleware=[
>         ShellToolMiddleware(
>             workspace_root="/workspace",
>             redaction_rules=[
>                 RedactionRule(pii_type="api_key", detector=r"sk-[a-zA-Z0-9]{32}"),
>             ],
>         ),
>     ],
> )
> ```

### 文件系统中间件

上下文工程是构建有效代理的主要挑战。当使用返回可变长度结果的工具（例如，`web_search`和RAG）时，这尤其困难，因为长工具结果可以快速填满上下文窗口。

[Deep Agents](/oss/python/deepagents/overview) 中的`FilesystemMiddleware` 提供了四种与短期和长期记忆交互的工具：* `ls`：列出文件系统中的文件
* `read_file`：读取整个文件或文件中的特定行数
* `write_file`：将新文件写入文件系统
* `edit_file`：编辑文件系统中的现有文件

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from deepagents.middleware.filesystem import FilesystemMiddleware

# FilesystemMiddleware is included by default in create_deep_agent
# You can customize it if building a custom agent
agent = create_agent(
    model="claude-sonnet-4-6",
    middleware=[
        FilesystemMiddleware(
            backend=None,  # Optional: custom backend (defaults to StateBackend)
            system_prompt="Write to the filesystem when...",  # Optional custom addition to the system prompt
            custom_tool_descriptions={
                "ls": "Use the ls tool when...",
                "read_file": "Use the read_file tool to..."
            },  # Optional: Custom descriptions for filesystem tools
            tools=["read_file", "ls", "glob", "grep"],  # Optional: Allowlist restricting which filesystem tools are exposed
        ),
    ],
)
```

#### 短期与长期文件系统

默认情况下，这些工具会写入图形状态下的本地“文件系统”。要跨线程启用持久存储，请配置将特定路径（如 `/memories/`）路由到 `StoreBackend` 的 `CompositeBackend`。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from deepagents.middleware import FilesystemMiddleware
from deepagents.backends import CompositeBackend, StateBackend, StoreBackend
from langgraph.store.memory import InMemoryStore

store = InMemoryStore()

agent = create_agent(
    model="claude-sonnet-4-6",
    store=store,
    middleware=[
        FilesystemMiddleware(
            backend=CompositeBackend(
                default=StateBackend(),
                routes={"/memories/": StoreBackend(namespace=lambda rt: (rt.server_info.user.identity,))}
            ),
            custom_tool_descriptions={
                "ls": "Use the ls tool when...",
                "read_file": "Use the read_file tool to..."
            }  # Optional: Custom descriptions for filesystem tools
        ),
    ],
)
```

当您为 `/memories/` 配置 `CompositeBackend` 和 `StoreBackend` 时，任何以 **/memories/** 为前缀的文件都会保存到持久存储中，并在不同线程中保存。没有此前缀的文件保留在临时状态存储中。

### 子代理

将任务交给子代理可以隔离上下文，保持主（主管）代理的上下文窗口干净，同时仍然深入执行任务。

[Deep Agents](/oss/python/deepagents/overview) 的子代理中间件允许您通过 `task` 工具提供子代理。

```python Google theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents.backends import StateBackend
from deepagents.middleware.subagents import SubAgentMiddleware
from langchain.agents import create_agent
from langchain.tools import tool


@tool
def get_weather(city: str) -> str:
    """Get the weather in a city."""
    return f"The weather in {city} is sunny."


agent = create_agent(
    model="google_genai:gemini-4-hydrogen",
    middleware=[
        SubAgentMiddleware(
            backend=StateBackend(),
            subagents=[
                {
                    "name": "weather",
                    "description": "This subagent can get weather in cities.",
                    "system_prompt": (
                        "Use the get_weather tool to get the weather in a city."
                    ),
                    "tools": [get_weather],
                    "model": "gpt-6.1-sol",
                    "middleware": [],
                }
            ],
        )
    ],
)
```

```python OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents.backends import StateBackend
from deepagents.middleware.subagents import SubAgentMiddleware
from langchain.agents import create_agent
from langchain.tools import tool


@tool
def get_weather(city: str) -> str:
    """Get the weather in a city."""
    return f"The weather in {city} is sunny."


agent = create_agent(
    model="openai:gpt-6.1-sol",
    middleware=[
        SubAgentMiddleware(
            backend=StateBackend(),
            subagents=[
                {
                    "name": "weather",
                    "description": "This subagent can get weather in cities.",
                    "system_prompt": (
                        "Use the get_weather tool to get the weather in a city."
                    ),
                    "tools": [get_weather],
                    "model": "gpt-6.1-sol",
                    "middleware": [],
                }
            ],
        )
    ],
)
```

```python Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents.backends import StateBackend
from deepagents.middleware.subagents import SubAgentMiddleware
from langchain.agents import create_agent
from langchain.tools import tool


@tool
def get_weather(city: str) -> str:
    """Get the weather in a city."""
    return f"The weather in {city} is sunny."


agent = create_agent(
    model="anthropic:claude-sonnet-5",
    middleware=[
        SubAgentMiddleware(
            backend=StateBackend(),
            subagents=[
                {
                    "name": "weather",
                    "description": "This subagent can get weather in cities.",
                    "system_prompt": (
                        "Use the get_weather tool to get the weather in a city."
                    ),
                    "tools": [get_weather],
                    "model": "gpt-6.1-sol",
                    "middleware": [],
                }
            ],
        )
    ],
)
```

```python OpenRouter theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents.backends import StateBackend
from deepagents.middleware.subagents import SubAgentMiddleware
from langchain.agents import create_agent
from langchain.tools import tool


@tool
def get_weather(city: str) -> str:
    """Get the weather in a city."""
    return f"The weather in {city} is sunny."


agent = create_agent(
    model="openrouter:z-ai/glm-5.2",
    middleware=[
        SubAgentMiddleware(
            backend=StateBackend(),
            subagents=[
                {
                    "name": "weather",
                    "description": "This subagent can get weather in cities.",
                    "system_prompt": (
                        "Use the get_weather tool to get the weather in a city."
                    ),
                    "tools": [get_weather],
                    "model": "gpt-6.1-sol",
                    "middleware": [],
                }
            ],
        )
    ],
)
```

```python Fireworks theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents.backends import StateBackend
from deepagents.middleware.subagents import SubAgentMiddleware
from langchain.agents import create_agent
from langchain.tools import tool


@tool
def get_weather(city: str) -> str:
    """Get the weather in a city."""
    return f"The weather in {city} is sunny."


agent = create_agent(
    model="fireworks:accounts/fireworks/models/glm-5p2",
    middleware=[
        SubAgentMiddleware(
            backend=StateBackend(),
            subagents=[
                {
                    "name": "weather",
                    "description": "This subagent can get weather in cities.",
                    "system_prompt": (
                        "Use the get_weather tool to get the weather in a city."
                    ),
                    "tools": [get_weather],
                    "model": "gpt-6.1-sol",
                    "middleware": [],
                }
            ],
        )
    ],
)
```

```python Baseten theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents.backends import StateBackend
from deepagents.middleware.subagents import SubAgentMiddleware
from langchain.agents import create_agent
from langchain.tools import tool


@tool
def get_weather(city: str) -> str:
    """Get the weather in a city."""
    return f"The weather in {city} is sunny."


agent = create_agent(
    model="baseten:zai-org/GLM-5.2",
    middleware=[
        SubAgentMiddleware(
            backend=StateBackend(),
            subagents=[
                {
                    "name": "weather",
                    "description": "This subagent can get weather in cities.",
                    "system_prompt": (
                        "Use the get_weather tool to get the weather in a city."
                    ),
                    "tools": [get_weather],
                    "model": "gpt-6.1-sol",
                    "middleware": [],
                }
            ],
        )
    ],
)
```

```python Ollama theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents.backends import StateBackend
from deepagents.middleware.subagents import SubAgentMiddleware
from langchain.agents import create_agent
from langchain.tools import tool


@tool
def get_weather(city: str) -> str:
    """Get the weather in a city."""
    return f"The weather in {city} is sunny."


agent = create_agent(
    model="ollama:north-mini-code-1.0",
    middleware=[
        SubAgentMiddleware(
            backend=StateBackend(),
            subagents=[
                {
                    "name": "weather",
                    "description": "This subagent can get weather in cities.",
                    "system_prompt": (
                        "Use the get_weather tool to get the weather in a city."
                    ),
                    "tools": [get_weather],
                    "model": "gpt-6.1-sol",
                    "middleware": [],
                }
            ],
        )
    ],
)
```

```python Vercel AI Gateway theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import os

from langchain_openai import ChatOpenAI
from deepagents.backends import StateBackend
from deepagents.middleware.subagents import SubAgentMiddleware
from langchain.agents import create_agent
from langchain.tools import tool

gateway_model = ChatOpenAI(
    model="anthropic/claude-sonnet-5",
    base_url="https://ai-gateway.vercel.sh/v1",
    api_key=os.environ["AI_GATEWAY_API_KEY"],
)


@tool
def get_weather(city: str) -> str:
    """Get the weather in a city."""
    return f"The weather in {city} is sunny."


agent = create_agent(
    model=gateway_model,
    middleware=[
        SubAgentMiddleware(
            backend=StateBackend(),
            subagents=[
                {
                    "name": "weather",
                    "description": "This subagent can get weather in cities.",
                    "system_prompt": (
                        "Use the get_weather tool to get the weather in a city."
                    ),
                    "tools": [get_weather],
                    "model": "gpt-6.1-sol",
                    "middleware": [],
                }
            ],
        )
    ],
)
```声明性子代理需要**名称**、**描述**、**模型**和**工具**。您还可以设置**系统提示**和附加**中间件**。当您想要为子代理提供额外的状态密钥以与主代理共享时，这尤其有用。

对于更复杂的用例，您还可以提供自己的预构建 LangGraph 图作为子代理。

```python Google theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import CompiledSubAgent
from deepagents.backends import StateBackend
from deepagents.middleware.subagents import SubAgentMiddleware
from langchain.agents import create_agent
from langchain.messages import AIMessage
from langgraph.graph import END, START, MessagesState, StateGraph


# Create a custom LangGraph graph
def create_weather_graph():
    workflow = StateGraph(MessagesState)

    def respond(_state: MessagesState):
        return {"messages": [AIMessage(content="The weather is sunny.")]}

    workflow.add_node("respond", respond)
    workflow.add_edge(START, "respond")
    workflow.add_edge("respond", END)
    return workflow.compile()


weather_graph = create_weather_graph()

# Wrap it in a CompiledSubAgent
weather_subagent = CompiledSubAgent(
    name="weather",
    description="This subagent can get weather in cities.",
    runnable=weather_graph,
)

agent = create_agent(
    model="google_genai:gemini-4-hydrogen",
    middleware=[
        SubAgentMiddleware(
            backend=StateBackend(),
            subagents=[weather_subagent],
        )
    ],
)
```

```python OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import CompiledSubAgent
from deepagents.backends import StateBackend
from deepagents.middleware.subagents import SubAgentMiddleware
from langchain.agents import create_agent
from langchain.messages import AIMessage
from langgraph.graph import END, START, MessagesState, StateGraph


# Create a custom LangGraph graph
def create_weather_graph():
    workflow = StateGraph(MessagesState)

    def respond(_state: MessagesState):
        return {"messages": [AIMessage(content="The weather is sunny.")]}

    workflow.add_node("respond", respond)
    workflow.add_edge(START, "respond")
    workflow.add_edge("respond", END)
    return workflow.compile()


weather_graph = create_weather_graph()

# Wrap it in a CompiledSubAgent
weather_subagent = CompiledSubAgent(
    name="weather",
    description="This subagent can get weather in cities.",
    runnable=weather_graph,
)

agent = create_agent(
    model="openai:gpt-6.1-sol",
    middleware=[
        SubAgentMiddleware(
            backend=StateBackend(),
            subagents=[weather_subagent],
        )
    ],
)
```

```python Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import CompiledSubAgent
from deepagents.backends import StateBackend
from deepagents.middleware.subagents import SubAgentMiddleware
from langchain.agents import create_agent
from langchain.messages import AIMessage
from langgraph.graph import END, START, MessagesState, StateGraph


# Create a custom LangGraph graph
def create_weather_graph():
    workflow = StateGraph(MessagesState)

    def respond(_state: MessagesState):
        return {"messages": [AIMessage(content="The weather is sunny.")]}

    workflow.add_node("respond", respond)
    workflow.add_edge(START, "respond")
    workflow.add_edge("respond", END)
    return workflow.compile()


weather_graph = create_weather_graph()

# Wrap it in a CompiledSubAgent
weather_subagent = CompiledSubAgent(
    name="weather",
    description="This subagent can get weather in cities.",
    runnable=weather_graph,
)

agent = create_agent(
    model="anthropic:claude-sonnet-5",
    middleware=[
        SubAgentMiddleware(
            backend=StateBackend(),
            subagents=[weather_subagent],
        )
    ],
)
```

```python OpenRouter theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import CompiledSubAgent
from deepagents.backends import StateBackend
from deepagents.middleware.subagents import SubAgentMiddleware
from langchain.agents import create_agent
from langchain.messages import AIMessage
from langgraph.graph import END, START, MessagesState, StateGraph


# Create a custom LangGraph graph
def create_weather_graph():
    workflow = StateGraph(MessagesState)

    def respond(_state: MessagesState):
        return {"messages": [AIMessage(content="The weather is sunny.")]}

    workflow.add_node("respond", respond)
    workflow.add_edge(START, "respond")
    workflow.add_edge("respond", END)
    return workflow.compile()


weather_graph = create_weather_graph()

# Wrap it in a CompiledSubAgent
weather_subagent = CompiledSubAgent(
    name="weather",
    description="This subagent can get weather in cities.",
    runnable=weather_graph,
)

agent = create_agent(
    model="openrouter:z-ai/glm-5.2",
    middleware=[
        SubAgentMiddleware(
            backend=StateBackend(),
            subagents=[weather_subagent],
        )
    ],
)
```

```python Fireworks theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import CompiledSubAgent
from deepagents.backends import StateBackend
from deepagents.middleware.subagents import SubAgentMiddleware
from langchain.agents import create_agent
from langchain.messages import AIMessage
from langgraph.graph import END, START, MessagesState, StateGraph


# Create a custom LangGraph graph
def create_weather_graph():
    workflow = StateGraph(MessagesState)

    def respond(_state: MessagesState):
        return {"messages": [AIMessage(content="The weather is sunny.")]}

    workflow.add_node("respond", respond)
    workflow.add_edge(START, "respond")
    workflow.add_edge("respond", END)
    return workflow.compile()


weather_graph = create_weather_graph()

# Wrap it in a CompiledSubAgent
weather_subagent = CompiledSubAgent(
    name="weather",
    description="This subagent can get weather in cities.",
    runnable=weather_graph,
)

agent = create_agent(
    model="fireworks:accounts/fireworks/models/glm-5p2",
    middleware=[
        SubAgentMiddleware(
            backend=StateBackend(),
            subagents=[weather_subagent],
        )
    ],
)
```

```python Baseten theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import CompiledSubAgent
from deepagents.backends import StateBackend
from deepagents.middleware.subagents import SubAgentMiddleware
from langchain.agents import create_agent
from langchain.messages import AIMessage
from langgraph.graph import END, START, MessagesState, StateGraph


# Create a custom LangGraph graph
def create_weather_graph():
    workflow = StateGraph(MessagesState)

    def respond(_state: MessagesState):
        return {"messages": [AIMessage(content="The weather is sunny.")]}

    workflow.add_node("respond", respond)
    workflow.add_edge(START, "respond")
    workflow.add_edge("respond", END)
    return workflow.compile()


weather_graph = create_weather_graph()

# Wrap it in a CompiledSubAgent
weather_subagent = CompiledSubAgent(
    name="weather",
    description="This subagent can get weather in cities.",
    runnable=weather_graph,
)

agent = create_agent(
    model="baseten:zai-org/GLM-5.2",
    middleware=[
        SubAgentMiddleware(
            backend=StateBackend(),
            subagents=[weather_subagent],
        )
    ],
)
```

```python Ollama theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import CompiledSubAgent
from deepagents.backends import StateBackend
from deepagents.middleware.subagents import SubAgentMiddleware
from langchain.agents import create_agent
from langchain.messages import AIMessage
from langgraph.graph import END, START, MessagesState, StateGraph


# Create a custom LangGraph graph
def create_weather_graph():
    workflow = StateGraph(MessagesState)

    def respond(_state: MessagesState):
        return {"messages": [AIMessage(content="The weather is sunny.")]}

    workflow.add_node("respond", respond)
    workflow.add_edge(START, "respond")
    workflow.add_edge("respond", END)
    return workflow.compile()


weather_graph = create_weather_graph()

# Wrap it in a CompiledSubAgent
weather_subagent = CompiledSubAgent(
    name="weather",
    description="This subagent can get weather in cities.",
    runnable=weather_graph,
)

agent = create_agent(
    model="ollama:north-mini-code-1.0",
    middleware=[
        SubAgentMiddleware(
            backend=StateBackend(),
            subagents=[weather_subagent],
        )
    ],
)
```

```python Vercel AI Gateway theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import os

from langchain_openai import ChatOpenAI
from deepagents import CompiledSubAgent
from deepagents.backends import StateBackend
from deepagents.middleware.subagents import SubAgentMiddleware
from langchain.agents import create_agent
from langchain.messages import AIMessage
from langgraph.graph import END, START, MessagesState, StateGraph

gateway_model = ChatOpenAI(
    model="anthropic/claude-sonnet-5",
    base_url="https://ai-gateway.vercel.sh/v1",
    api_key=os.environ["AI_GATEWAY_API_KEY"],
)


# Create a custom LangGraph graph
def create_weather_graph():
    workflow = StateGraph(MessagesState)

    def respond(_state: MessagesState):
        return {"messages": [AIMessage(content="The weather is sunny.")]}

    workflow.add_node("respond", respond)
    workflow.add_edge(START, "respond")
    workflow.add_edge("respond", END)
    return workflow.compile()


weather_graph = create_weather_graph()

# Wrap it in a CompiledSubAgent
weather_subagent = CompiledSubAgent(
    name="weather",
    description="This subagent can get weather in cities.",
    runnable=weather_graph,
)

agent = create_agent(
    model=gateway_model,
    middleware=[
        SubAgentMiddleware(
            backend=StateBackend(),
            subagents=[weather_subagent],
        )
    ],
)
```

`SubAgentMiddleware` 仅公开您提供的子代理。在其规范中配置每个子代理的模型和工具。使用 `create_deep_agent` 包含默认的 `general-purpose` 子代理和默认的 Deep Agents 中间件堆栈。

### 评分标准

> [!注意]
>
> `RubricMiddleware` 需要 `deepagents>=0.6.5`。

有些任务有明确的“完成”定义，代理无法在第一次尝试时可靠地完成任务。 `RubricMiddleware` 允许您将“完成的内容”声明为评分标准，并让代理进行自我评估和迭代，直到满足评分标准或达到最大迭代上限。

**API参考：** [⟦T402⟧](https://reference.langchain.com/python/deepagents/middleware/rubric/RubricMiddleware)

```python Google theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import RubricMiddleware, create_deep_agent
from langgraph.checkpoint.memory import InMemorySaver

agent = create_deep_agent(
    model="google_genai:gemini-4-hydrogen",
    middleware=[
        RubricMiddleware(
            model="anthropic:claude-haiku-4-5",
            max_iterations=3,
        ),
    ],
    checkpointer=InMemorySaver(),
)
```

```python OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import RubricMiddleware, create_deep_agent
from langgraph.checkpoint.memory import InMemorySaver

agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    middleware=[
        RubricMiddleware(
            model="anthropic:claude-haiku-4-5",
            max_iterations=3,
        ),
    ],
    checkpointer=InMemorySaver(),
)
```

```python Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import RubricMiddleware, create_deep_agent
from langgraph.checkpoint.memory import InMemorySaver

agent = create_deep_agent(
    model="anthropic:claude-sonnet-5",
    middleware=[
        RubricMiddleware(
            model="anthropic:claude-haiku-4-5",
            max_iterations=3,
        ),
    ],
    checkpointer=InMemorySaver(),
)
```

```python OpenRouter theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import RubricMiddleware, create_deep_agent
from langgraph.checkpoint.memory import InMemorySaver

agent = create_deep_agent(
    model="openrouter:z-ai/glm-5.2",
    middleware=[
        RubricMiddleware(
            model="anthropic:claude-haiku-4-5",
            max_iterations=3,
        ),
    ],
    checkpointer=InMemorySaver(),
)
```

```python Fireworks theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import RubricMiddleware, create_deep_agent
from langgraph.checkpoint.memory import InMemorySaver

agent = create_deep_agent(
    model="fireworks:accounts/fireworks/models/glm-5p2",
    middleware=[
        RubricMiddleware(
            model="anthropic:claude-haiku-4-5",
            max_iterations=3,
        ),
    ],
    checkpointer=InMemorySaver(),
)
```

```python Baseten theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import RubricMiddleware, create_deep_agent
from langgraph.checkpoint.memory import InMemorySaver

agent = create_deep_agent(
    model="baseten:zai-org/GLM-5.2",
    middleware=[
        RubricMiddleware(
            model="anthropic:claude-haiku-4-5",
            max_iterations=3,
        ),
    ],
    checkpointer=InMemorySaver(),
)
```

```python Ollama theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import RubricMiddleware, create_deep_agent
from langgraph.checkpoint.memory import InMemorySaver

agent = create_deep_agent(
    model="ollama:north-mini-code-1.0",
    middleware=[
        RubricMiddleware(
            model="anthropic:claude-haiku-4-5",
            max_iterations=3,
        ),
    ],
    checkpointer=InMemorySaver(),
)
```

```python Vercel AI Gateway theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import os

from langchain_openai import ChatOpenAI
from deepagents import RubricMiddleware, create_deep_agent
from langgraph.checkpoint.memory import InMemorySaver

gateway_model = ChatOpenAI(
    model="anthropic/claude-sonnet-5",
    base_url="https://ai-gateway.vercel.sh/v1",
    api_key=os.environ["AI_GATEWAY_API_KEY"],
)

agent = create_deep_agent(
    model=gateway_model,
    middleware=[
        RubricMiddleware(
            model="anthropic:claude-haiku-4-5",
            max_iterations=3,
        ),
    ],
    checkpointer=InMemorySaver(),
)
```

有关完整的配置选项、流事件和完整的代码生成示例，请参阅[Grading rubrics](/oss/python/deepagents/rubric)。

### 文件搜索在文件系统上提供 Glob 和 Grep 搜索工具。文件搜索中间件可用于以下用途：

* 代码探索与分析
* 按名称模式查找文件
* 使用正则表达式搜索代码内容
* 需要文件发现的大型代码库

**API参考：** [⟦T403⟧](https://reference.langchain.com/python/langchain/agents/middleware/file_search/FilesystemFileSearchMiddleware)

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain.agents.middleware import FilesystemFileSearchMiddleware

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[],
    middleware=[
        FilesystemFileSearchMiddleware(
            root_path="/workspace",
            use_ripgrep=True,
        ),
    ],
)
```

> [手风琴] 配置选项
>
> **根路径** `str` *必填*
>
> 要搜索的根目录。所有的文件操作都是相对于这个路径的。
>
> **use_ripgrep** `bool` （默认值：True）
>
> 是否使用 ripgrep 进行搜索。如果 ripgrep 不可用，则回退到 Python 正则表达式。
>
> **最大文件大小_mb** `int`（默认值：10）
>
> 搜索的最大文件大小（以 MB 为单位）。大于此大小的文件将被跳过。

> [手风琴] 完整示例
>
> 中间件为代理添加了两个搜索工具：
>
> **Glob 工具** - 快速文件模式匹配：
>
> * 支持`**/*.py`、`src/**/*.ts`等模式
> * 返回按修改时间排序的匹配文件路径
>
> **Grep 工具** - 使用正则表达式进行内容搜索：
>
> * 完整的正则表达式语法支持
> * 使用 `include` 参数按文件模式过滤
> * 三种输出模式：`files_with_matches`、`content`、`count`
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langchain.agents import create_agent
> from langchain.agents.middleware import FilesystemFileSearchMiddleware
> from langchain.messages import HumanMessage
>
>
> agent = create_agent(
>     model="gpt-6.1-sol",
>     tools=[],
>     middleware=[
>         FilesystemFileSearchMiddleware(
>             root_path="/workspace",
>             use_ripgrep=True,
>             max_file_size_mb=10,
>         ),
>     ],
> )
>
> # Agent can now use glob_search and grep_search tools
> result = agent.invoke({
>     "messages": [HumanMessage("Find all Python files containing 'async def'")]
> })
>
> # The agent will use:
> # 1. glob_search(pattern="**/*.py") to find Python files
> # 2. grep_search(pattern="async def", include="*.py") to find async functions
> ```

### 上下文编辑通过在达到令牌限制时清除旧工具调用输出来管理对话上下文，同时保留最近的结果。这有助于在与许多工具调用的长时间对话中保持上下文窗口的可管理性。上下文编辑对于以下用途很有用：

* 与许多超出令牌限制的工具调用进行长时间对话
* 通过删除不再相关的旧工具输出来降低代币成本
* 仅维护上下文中最新的 N 个工具结果

**API参考：** [⟦T413⟧](https://reference.langchain.com/python/langchain/agents/middleware/context_editing/ContextEditingMiddleware)、[⟦T414⟧](https://reference.langchain.com/python/langchain/agents/middleware/context_editing/ClearToolUsesEdit)

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain.agents.middleware import ContextEditingMiddleware, ClearToolUsesEdit

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[],
    middleware=[
        ContextEditingMiddleware(
            edits=[
                ClearToolUsesEdit(
                    trigger=100000,
                    keep=3,
                ),
            ],
        ),
    ],
)
```> [手风琴] 配置选项
>
> **编辑** `list[ContextEdit]` （默认值：\[ClearToolUsesEdit()]）
>
> [⟦T416⟧](https://reference.langchain.com/python/langchain/agents/middleware/context_editing/ContextEdit) 应用策略列表
>
> **token_count_method** `string`（默认值：近似值）
>
> 令牌计数方法。选项：`'approximate'` 或 `'model'`
>
> **[⟦T420⟧](https://reference.langchain.com/python/langchain/agents/middleware/context_editing/ClearToolUsesEdit) 选项：**
>
> **触发** `number`（默认：100000）
>
> 触发编辑的令牌计数。当对话超过此令牌计数时，旧工具输出将被清除。
>
> **至少清除** `number`（默认值：0）
>
> 编辑运行时要回收的最小令牌数。如果设置为 0，则根据需要清除。
>
> **保留** `number`（默认值：3）
>
> 必须保留的最新工具结果的数量。这些永远不会被清除。
>
> **clear_tool_inputs** `boolean`（默认值：False）
>
> 是否清除AI消息上的原始工具调用参数。当`True`时，工具调用参数被替换为空对象。
>
> **exclude_tools** `list[string]`（默认：()）
>
> 要从清除中排除的工具名称列表。这些工具的输出永远不会被清除。
>
> **占位符** `string` （默认值：\[清除]）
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
> 4. 可选择保留上下文的工具调用参数
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langchain.agents import create_agent
> from langchain.agents.middleware import ContextEditingMiddleware, ClearToolUsesEdit
>
>
> agent = create_agent(
>     model="gpt-6.1-sol",
>     tools=[search_tool, your_calculator_tool, database_tool],
>     middleware=[
>         ContextEditingMiddleware(
>             edits=[
>                 ClearToolUsesEdit(
>                     trigger=2000,
>                     keep=3,
>                     clear_tool_inputs=False,
>                     exclude_tools=[],
>                     placeholder="[cleared]",
>                 ),
>             ],
>         ),
>     ],
> )
> ```

### LLM工具模拟器

使用 LLM 模拟工具执行以进行测试，用 AI 生成的响应替换实际的工具调用。 LLM 工具模拟器可用于以下用途：

* 无需执行真实工具即可测试代理行为。
* 当外部工具不可用或昂贵时开发代理。
* 在实施实际工具之前对代理工作流程进行原型设计。

**API参考：** [⟦T429⟧](https://reference.langchain.com/python/langchain/agents/middleware/tool_emulator/LLMToolEmulator)

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent
from langchain.agents.middleware import LLMToolEmulator

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[get_weather, search_database, send_email],
    middleware=[
        LLMToolEmulator(),  # Emulate all tools
    ],
)
```> [手风琴] 配置选项
>
> **工具** `list[str | BaseTool]`
>
> 要模拟的工具名称 (str) 或 BaseTool 实例的列表。如果`None`（默认），将模拟所有工具。如果列表`[]`为空，则不会模拟任何工具。如果数组包含工具名称/实例，则仅模拟这些工具。
>
> **型号** `string | BaseChatModel`
>
> 用于生成模拟工具响应的模型。可以是模型标识符字符串（例如，`'google_genai:gemini-4-hydrogen'`）或`BaseChatModel`实例。如果未指定，则默认为代理的型号。请参阅[⟦T436⟧](https://reference.langchain.com/python/langchain/chat_models/base/init_chat_model)了解更多信息。

> [手风琴] 完整示例
>
> 中间件使用 LLM 为工具调用生成合理的响应，而不是执行实际的工具。
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langchain.agents import create_agent
> from langchain.agents.middleware import LLMToolEmulator
> from langchain.tools import tool
>
>
> @tool
> def get_weather(location: str) -> str:
>     """Get the current weather for a location."""
>     return f"Weather in {location}"
>
> @tool
> def send_email(to: str, subject: str, body: str) -> str:
>     """Send an email."""
>     return "Email sent"
>
>
> # Emulate all tools (default behavior)
> agent = create_agent(
>     model="gpt-6.1-sol",
>     tools=[get_weather, send_email],
>     middleware=[LLMToolEmulator()],
> )
>
> # Emulate specific tools only
> agent2 = create_agent(
>     model="gpt-6.1-sol",
>     tools=[get_weather, send_email],
>     middleware=[LLMToolEmulator(tools=["get_weather"])],
> )
>
> # Use custom model for emulation
> agent4 = create_agent(
>     model="gpt-6.1-sol",
>     tools=[get_weather, send_email],
>     middleware=[LLMToolEmulator(model="claude-sonnet-4-6")],
> )
> ```

## 特定于提供商的中间件

这些中间件针对特定的 LLM 提供商进行了优化。有关完整的详细信息和示例，请参阅每个提供商的文档。

> [卡][Anthropic](/oss/python/integrations/middleware/anthropic)
>
> Claude 模型的提示缓存、bash 工具、文本编辑器、内存和文件搜索中间件。

> [卡][AWS](/oss/python/integrations/middleware/aws)
>
> Amazon Bedrock 模型的提示缓存中间件。

> [卡][OpenAI](/oss/python/integrations/middleware/openai)
>
> 适用于 OpenAI 型号的内容审核中间件。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langchain/middleware/built-in.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。