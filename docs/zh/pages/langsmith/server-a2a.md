<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: A2A endpoint in Agent Server | https://docs.langchain.com/langsmith/server-a2a -->

# 代理服务器中的 A2A 端点

使用 A2A 协议通过 LangSmith 中的分布式跟踪启用代理间通信。

[Agent2Agent (A2A)](https://a2a-protocol.org/latest/) 是 Google 的协议，用于实现对话式 AI 代理之间的通信。 [LangSmith implements A2A support](https://docs.langchain.com/langsmith/server-api-ref#tag/a2a/post/a2a/\{assistant_id})，允许您的代理通过标准化协议与其他 A2A 兼容代理进行通信。

A2A 端点在 [Agent Server](/langsmith/agent-server) 的 `/a2a/{assistant_id}` 中可用。

## 协议版本

代理服务器使用 A2A **v1.0** JSON-RPC 绑定，并且还接受 v0.3 方法名称，因此
现有的 v0.3 客户端继续工作。发送
`A2A-Version: 1.0` 选择 v1 响应形状，包括流响应。
缺失、空或 `0.3` 标头保留旧响应形状。方法名称本身并不
选择 v1 导线形状。

协商比较主要版本和次要版本，忽略数字补丁组件。
例如，`1.0.1` 选择 v1 输出，`0.3.1` 选择旧版输出。
不支持的主要/次要版本和格式错误的标头值会返回 JSON-RPC 错误 `-32009`。
周围的空白将被忽略。

> [!注意]
>
> 有线版本协商需要 Agent Server `0.19.0` 或更高版本。早期版本忽略
> `A2A-Version` 并始终返回旧版响应形状。

代理卡声明一个接口：```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
"supportedInterfaces": [
  {
    "url": "https://your-deployment/a2a/{assistant_id}",
    "protocolBinding": "JSONRPC",
    "protocolVersion": "1.0"
  }
]
```

> [!警告]
>
> 如果没有 v1 线路协商，方法名称会在响应中选择枚举大小写。
> v1.0 名称返回 SCREAMING_SNAKE_CASE (`TASK_STATE_WORKING`, `ROLE_AGENT`);
> v0.3 名称返回小写（`working`、`agent`）。为每个客户选择一个家庭并坚持下去。
> 信封还取决于方法：`SendMessage` 将任务包装在 `result.task` 中，而
> `GetTask` 和所有 v0.3 方法直接在 `result` 返回它。 `ListTasks` 返回`result.tasks`。
>
> 对于 v1 线路协商，两个方法系列都返回 SCREAMING_SNAKE_CASE 枚举。
> 发送方法将任务包装在`result.task`中，任务查找直接在`result`上返回，
> 和 `ListTasks` 返回 `result.tasks`。

标头还更改了响应的这些部分：

|面积 |传统输出 | V1输出|
| - | - | - |
|任务、消息和部分 |携带`kind`和嵌套文件字段|省略协议 `kind`，并使用 `url` / `raw`、`mediaType` 和 `filename` |
|流媒体活动 |具有 `final` 的扁平物体 | `statusUpdate` / `artifactUpdate` 包装 |
|工具结果信封 | `tool_results`，为现有客户保留| `toolResults` 用于服务器生成的信封；应用程序数据保持不变|
|时间戳 |带有 `+00:00` 后缀的 UTC |带有 `Z` 后缀的 UTC |> [!警告]
>
> 使用 `a2a-sdk` Python 包 1.x 构建的客户端在每次请求时发送 `A2A-Version: 1.0`
> 默认。当您的部署升级到代理服务器`0.19.0`时，这些客户端开始接收 v1
> 响应形状没有任何变化。升级之前，请更新客户端代码：
> `kind`、`final`、嵌套 `file` 字段或 `tool_results`。

## 支持的方法

| v1.0 名称 | v0.3 名称 |支持 |
| - | - | - |
| `SendMessage` | `message/send` |是的，默认阻止。参见[Return before the run finishes](#return-before-the-run-finishes) |
| `SendStreamingMessage` | `message/stream` |是 - 服务器发送的事件 |
| `GetTask` | `tasks/get` |是的 |
| `CancelTask` | `tasks/cancel` |是的 |
| `ListTasks` | — |是的 |
| `GetExtendedAgentCard` | — |是的，仅在 v1.0 名称下 |
| `SubscribeToTask` | — |还没有 — 返回 `-32601` |
| `*TaskPushNotificationConfig` | — |还没有 — 返回 `-32601` |

只接受四个 v0.3 名称：`message/send`、`message/stream`、`tasks/get` 和
`tasks/cancel`。其他任何东西 - 包括 `agent/getAuthenticatedExtendedCard` 和
`tasks/resubscribe` — 返回`-32601 Method not found`。

仅 JSON-RPC 绑定可用。 gRPC 和 HTTP+JSON 未实现。

### 运行结束前返回

默认情况下，`SendMessage` 保持请求打开，直到运行完成。要将任务恢复为
创建运行后，立即将 `configuration` 中的 `returnImmediately` 设置为 `true`：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "jsonrpc": "2.0",
  "id": "1",
  "method": "SendMessage",
  "params": {
    "message": {
      "role": "ROLE_USER",
      "parts": [{"text": "hello"}],
      "messageId": "message-1"
    },
    "configuration": {"returnImmediately": true}
  }
}
```响应是`TASK_STATE_SUBMITTED`或`TASK_STATE_WORKING`中的任务，没有工件。民意调查
`GetTask` 与返回的 `id` 直到状态终止或`TASK_STATE_INPUT_REQUIRED`。一个
已完成的任务在`artifacts`中带有代理的回复，同样的部分是阻塞`SendMessage`
返回。

* **`returnImmediately`**：v1.0 标志。发送两个标志时优先。
* **`blocking`**：v0.3 标志。 `"blocking": false` 的行为类似于 `"returnImmediately": true`。

每个标志必须是布尔值或 `null`，`null` 视为未设置。任何其他值都会返回 `-32602`
在创建运行之前。

### 响应中的任务历史记录

上下文包含许多任务。默认情况下`SendMessage`、`GetTask`和`ListTasks`返回历史记录
**整个上下文**，而不仅仅是您询问的任务。上下文中的第二个任务重播
第一个任务的消息，因此渲染每个历史记录条目的客户端会再次显示较早的内容 -
包括早期的工具结果和 A2UI 有效负载。

将 `historyScope` 设置为 `task` 以仅取回属于您询问的任务的消息。
默认值保持`context`，因此现有集成不受影响。

选项的去向取决于方法。 `SendMessage`从`configuration`读取：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "jsonrpc": "2.0",
  "id": "1",
  "method": "SendMessage",
  "params": {
    "message": {
      "role": "ROLE_USER",
      "parts": [{"text": "Second request"}],
      "messageId": "message-2",
      "contextId": "8b1f0e5c-9a3d-4f27-b0c8-2e6a5d4c1b7a"
    },
    "configuration": {"historyScope": "task"}
  }
}
```

`GetTask`和`ListTasks`直接从`params`读取：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{"jsonrpc": "2.0", "id": "2", "method": "GetTask",
 "params": {"id": "<taskId>", "historyScope": "task"}}
```如果您的客户端无法将字段添加到请求正文，请改为发送标头。中的显式值
请求胜过标头。

```
LangGraph-A2A-History-Scope: task
```

代理卡在`capabilities.extensions`下宣传这一点，因此您可以检测支持而不是
比假设它：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "uri": "https://langchain.com/a2a/extensions/history-scope/v1",
  "description": "Choose task-only or full-context response history",
  "required": false,
  "params": {
    "header": "LangGraph-A2A-History-Scope",
    "values": ["context", "task"],
    "default": "context",
    "methods": ["SendMessage", "GetTask", "ListTasks"]
  }
}
```

值得了解的三个限制：

* 流媒体忽略两个历史选项。 `SendStreamingMessage` 既不读取 `historyScope` 也不读取 `historyLength`，并且如果您发送它们，也不会返回任何错误 — 因此不要通过 SSE 依赖任何一个。
* `historyLength` 上限为 10。较大的值将返回 `-32602` 和 `historyLength cannot exceed 10`。
* 范围在 `historyLength` 之前应用，因此您可以获得*该任务*的最后 N 条消息。

无法识别的值会返回 `-32602` 和 `historyScope must be 'context' or 'task'`。一个误判的
诸如 `historyscope` 之类的键不是错误 - 它会被忽略，并且您会默默地获得完整的上下文
历史记录，因此如果过滤似乎不起作用，请检查拼写。

> [!警告]
>
> 不要重新发送已完成任务的`taskId`。每个新回合都会在同一个回合中开始一个新任务
> 上下文 — 单独发送 `contextId`。命名终端任务的消息被拒绝并显示 `-32004`，
> 并且由另一个代理铸造的 `taskId` 被拒绝为 `-32001`。

### 中断当图调用`interrupt()`时，任务移动到`TASK_STATE_INPUT_REQUIRED`并携带
名为`Interrupt`的神器。该工件为每个挂起的中断保存一个 `DataPart`：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "name": "Interrupt",
  "description": "Agent requires input to continue",
  "parts": [
    {
      "kind": "data",
      "data": {
        "id": "<interruptId>",
        "value": "<value passed to interrupt()>",
        "response_schema": "<JSON Schema for the resume value>"
      }
    }
  ]
}
```

仅当图形将 1 传递给 `interrupt()` 时，`response_schema` 才会出现。

要恢复，请发送一条包含中断任务的 `taskId` 和 `contextId` 的消息。投简历吧
`resume` 键下的 `DataPart` 中的值，例如 `{"data": {"resume": true}}`，或发送文本
部分，按原样用作恢复值。最多发送一个`resume``DataPart`。不止一个
返回`-32602`。

如果任务不等待输入，则`resume``DataPart`返回`-32602`，但文本部分是
被视为普通消息而不是恢复值。

## 代理卡发现

每个助手都会自动公开一个 A2A 代理卡，该卡描述其功能并提供其他代理连接所需的信息。您可以使用以下方式检索任何助理的代理卡：

```
GET /.well-known/agent-card.json?assistant_id={assistant_id}
```

座席卡包含助理的姓名、描述、可用技能、支持的输入/输出模式以及用于通信的 A2A 端点 URL。

要在请求省略 `assistant_id` 时提供卡片服务，请设置 [⟦T150⟧](/langsmith/env-var-self-hosted) 环境变量。如果代理卡 URL 显示内部主机，请将 `LANGGRAPH_API_URL` 设置为部署的公共 URL。## 可选功能

这些是通过助手 API 上的 `metadata.a2a` 对每个助手进行配置的。 `langgraph.json`
无法设置助手元数据，因此请在部署后修补助手。

### 声明输入和输出模式

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "metadata": {
    "a2a": {
      "input_modes": ["text/plain", "application/pdf"],
      "output_modes": ["text/plain", "application/pdf"]
    }
  }
}
```

这些值同时提供卡片的 `defaultInputModes`/`defaultOutputModes` 和生成的技能
模式。它们只是广告——仍然接受未声明的模式。更换按
字段，因此如果您希望两者都被覆盖，请发送两者，并注意空列表将被拒绝。

### 文件部分

`FilePart` 双向工作。入站文件、图像、音频和视频部分变为LangChain
内容块。出站内容块映射回任务历史记录和最终任务中的`FilePart`
流式工件。 MIME 类型、URI 和文件名不变地传递；内联数据是
重新编码为标准 base64。入站部分可以使用 v0.3 `file` 对象或 v1 `url` 和 `raw` 成员，
可选`mediaType`和`filename`。代理服务器接受这两种形式，无论`A2A-Version`
header 说，并且不获取 `url` 值本身。将 `url` 或 `raw` 与
另一个内容成员（`text`、`data`、`url`、`raw` 或 `file`）返回 JSON-RPC 错误 `-32602`。
对于`A2A-Version: 1.0`，每个部分必须恰好携带一个内容成员，任何其他部分
返回`-32602`。

### A2UI v0.9

A2UI 默认关闭。为环境部署中的每个助手打开它
变量：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
A2A_A2UI_ENABLED=true
```

或者选择每个助理：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{ "metadata": { "a2a": { "a2ui": true } } }
```

每个助手的 `a2ui` 值胜过 `A2A_A2UI_ENABLED`，因此您也可以关闭 A2UI 一次
已启用部署中的助手。每次运行都会记录其开始时的设置，因此 `GetTask` 和
`ListTasks` 更改现有任务后，以相同的方式渲染它。

启用 A2UI 后，卡会通告扩展并将规范 MIME 类型附加到两个模式列表：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
"capabilities": {
  "extensions": [
    {
      "uri": "https://a2ui.org/a2a-extension/a2ui/v0.9",
      "description": "Ability to render A2UI v0.9",
      "required": false,
      "params": {
        "v0.9": {
          "supportedCatalogIds": [],
          "acceptsInlineCatalogs": false
        }
      }
    }
  ]
}
```

客户端通过在 `A2A-Extensions` 标头中发送其 URI 来激活每个请求的扩展。
旧的 `X-A2A-Extensions` 标头也可以工作：

```txt theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
A2A-Extensions: https://a2ui.org/a2a-extension/a2ui/v0.9
```服务器从`params.message.metadata`读取A2UI客户端功能和客户端数据模型
（`a2uiClientCapabilities` 和 `a2uiClientDataModel`），A2UI v0.9 架构定义的位置。
功能使用标记形状，例如`{"v0.9": {"supportedCatalogIds": [...]}}`。一套公寓
功能对象被拒绝。

A2UI `DataPart` 保存一个 A2UI 消息对象或一组消息，其中
`metadata.mimeType` 设置为 A2UI MIME 类型：

* **`application/json+a2ui`**：规范类型。该卡对其进行广告宣传，并且响应通过以下方式使用它
  默认。
* **`application/a2ui+json`**：输入时接受。当请求使用它时，该任务的响应
  回显它，包括后来的`GetTask`读取。

有效负载根据 v0.9 模式进行双向验证。来自无效的有效负载
客户端返回`-32602`。代理回复中的无效负载会导致请求失败，并显示 `-32603`。
A2UI 部分保留在 `SendMessage`、`GetTask` 和最终的 `SendStreamingMessage` 工件中。

仅当助手启用了 A2UI 并且客户端发送了 A2UI 输出时，服务器才会发布 A2UI 输出
扩展头。否则，它会从代理的输出中删除 A2UI 块并返回其余的
回复，而不是失败请求。客户输入更加严格。 A2UI `DataPart` 发送给未启用 A2UI 的助手，或发送
没有扩展头，返回`-32602`。

要将工具的结果发布为 A2UI，请在部署中列出工具名称。该工具的结果必须
是 A2UI JSON：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
A2A_A2UI_TOOL_CALL_RESULTS=generative_ui_tool,another_tool
```

仅当 A2UI 对于请求处于活动状态时，列出的工具结果才会作为 A2UI `DataPart` 发送。错误
结果和验证失败的结果将被丢弃。

### 过滤工具结果

默认情况下，每个相关工具结果都会发布为 `DataPart`。要仅发布部分内容，请设置
部署上的工具名称白名单：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
A2A_ALLOWED_TOOL_CALL_RESULTS=generative_ui_tool,another_tool
```

取消设置意味着发布所有工具结果。该过滤器适用于任务历史记录和流式传输。

## 要求

|特色 |最低版本 |
| - | - |
| A2A 端点 | `langgraph-api >= 0.4.21` |
|入境`FilePart` | `0.12.0` |
|工具结果`DataPart`s | `0.12.2` |
| `A2A_ALLOWED_TOOL_CALL_RESULTS` | `0.12.4` |
|出站`FilePart`，可配置卡模式| `0.13.0` |
| A2UI v0.9，`A2A_A2UI_ENABLED`，`A2A_A2UI_TOOL_CALL_RESULTS` | `0.15.0` |
| `historyScope` | `0.15.0` |
|中断工件中的`response_schema` | `0.16.0` |
| `returnImmediately` 和 `blocking` 于 `SendMessage` | `0.18.0` |
| `A2A-Version` 有线协商，v1 `url` 和 `raw` 输入部分 | `0.19.0` |

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pip install "langgraph-api>=0.19.0"
```您的图表状态必须包含 `messages` 键才能接受 A2A 文本和文件部分。助理一名
其输入模式没有 `messages` 字段将被拒绝并出现解释性错误。

## 创建一个A2A兼容的代理

此示例创建一个与 A2A 兼容的代理，该代理使用 OpenAI 的 API 处理传入消息并维护会话状态。代理定义基于消息的状态结构并处理 A2A 协议的消息格式。

为了与 [A2A "text" parts](https://a2a-protocol.org/dev/specification/#651-textpart-object) 兼容，代理必须在状态中有一个 `messages` 密钥。

A2A 协议使用两个标识符来保持会话的连续性：

* `contextId`：将消息分组到对话线程中（如会话 ID）
* `taskId`：识别该对话中的每个单独请求

在第一条消息中，省略两者 - 代理生成并返回它们。对于对话中的所有后续消息，从先前的响应中发回 `contextId` 并省略 `taskId`，因此每个回合都会在同一对话中打开一个新任务。仅发送 `taskId` 添加到仍在运行的任务，例如等待输入的任务。**LangSmith 跟踪：** 代理服务器 A2A 端点自动将 A2A `contextId` 转换为 `thread_id` 以进行 LangSmith 跟踪，将对话中的所有消息分组到单个线程下。

例如：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
"""LangGraph A2A conversational agent.

Supports the A2A protocol with messages input for conversational interactions.
"""

from __future__ import annotations

import os
from dataclasses import dataclass
from typing import Any, Dict, List, TypedDict

from langgraph.graph import StateGraph
from langgraph.runtime import Runtime
from openai import AsyncOpenAI


class Context(TypedDict):
    """Context parameters for the agent."""
    my_configurable_param: str


@dataclass
class State:
    """Input state for the agent.

    Defines the initial structure for A2A conversational messages.
    """
    messages: List[Dict[str, Any]]


async def call_model(state: State, runtime: Runtime[Context]) -> Dict[str, Any]:
    """Process conversational messages and returns output using OpenAI."""
    # Initialize OpenAI client
    client = AsyncOpenAI(api_key=os.getenv("OPENAI_API_KEY"))

    # Process the incoming messages
    latest_message = state.messages[-1] if state.messages else {}
    user_content = latest_message.get("content", "No message content")

    # Create messages for OpenAI API
    openai_messages = [
        {
            "role": "system",
            "content": "You are a helpful conversational agent. Keep responses brief and engaging."
        },
        {
            "role": "user",
            "content": user_content
        }
    ]

    try:
        # Make OpenAI API call
        response = await client.chat.completions.create(
            model="gpt-5.4-mini",
            messages=openai_messages,
            max_tokens=100,
            temperature=0.7
        )

        ai_response = response.choices[0].message.content

    except Exception as e:
        ai_response = f"I received your message but had trouble processing it. Error: {str(e)[:50]}..."

    # Create a response message
    response_message = {
        "role": "assistant",
        "content": ai_response
    }

    return {
        "messages": state.messages + [response_message]
    }


# Define the graph
graph = (
    StateGraph(State, context_schema=Context)
    .add_node(call_model)
    .add_edge("__start__", "call_model")
    .compile()
)
```

## 代理到代理的通信

一旦您的代理通过`langgraph dev`或[deployed to production](/langsmith/deploy-overview)在本地运行，您就可以使用A2A协议促进它们之间的通信。

此示例演示了两个代理如何通过向彼此的 A2A 端点发送 JSON-RPC 消息来进行通信。该脚本模拟多轮对话，其中每个代理处理对方的响应并继续对话。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
#!/usr/bin/env python3
"""Agent-to-Agent conversation simulation using the LangGraph A2A endpoint."""

import asyncio
import aiohttp
import os
from langsmith import uuid7
def extract_text(result: dict) -> str:
    """Best-effort extraction of response text from an A2A result."""
    if "error" in result:
        raise RuntimeError(f"A2A error {result['error']['code']}: {result['error']['message']}")

    for art in result.get("result", {}).get("artifacts", []) or []:
        for part in art.get("parts", []) or []:
            if part.get("kind") == "text" and part.get("text"):
                return part["text"]

    msg = (result.get("result", {}).get("status", {}) or {}).get("message", {}) or {}
    for part in msg.get("parts", []) or []:
        if part.get("kind") == "text" and part.get("text"):
            return part["text"]

    return "(no text found)"


async def send_message(session, port, assistant_id, text, context_id=None):
    """Send an A2A message. Returns (response_text, returned_context_id)."""
    url = f"http://127.0.0.1:{port}/a2a/{assistant_id}"

    message = {
        "role": "user",
        "parts": [{"kind": "text", "text": text}],
        "messageId": str(uuid7()),
    }

    # A2A multi-turn continuity: reuse contextId across turns and agents.
    # Do not reuse taskId — each turn starts a new task within the same context.
    if context_id:
        message["contextId"] = context_id

    payload = {
        "jsonrpc": "2.0",
        "id": str(uuid7()),
        "method": "message/send",
        "params": {"message": message},
    }

    headers = {"Accept": "application/json"}
    async with session.post(url, json=payload, headers=headers) as response:
        result = await response.json()

    text = extract_text(result)
    returned_context_id = result.get("result", {}).get("contextId") or context_id
    return text, returned_context_id


async def simulate_conversation():
    """Simulate a conversation between two agents."""

    #Assistant IDs
    agent_a_id = os.getenv("AGENT_A_ID")
    agent_b_id = os.getenv("AGENT_B_ID")

    if not agent_a_id or not agent_b_id:
        print("Set AGENT_A_ID and AGENT_B_ID environment variables")
        return

    message = "Hello! Let's have a conversation."
    context_id = None

    async with aiohttp.ClientSession() as session:
        for i in range(3):
            print(f"--- Round {i + 1} ---")

            message, context_id = await send_message(
                session, 2024, agent_a_id, message, context_id=context_id
            )
            print(f"🔵 Agent A: {message}")

            message, context_id = await send_message(
                session, 2025, agent_b_id, message, context_id=context_id
            )
            print(f"🔴 Agent B: {message}\n")


if __name__ == "__main__":
    asyncio.run(simulate_conversation())
```

有关完整的工作示例，请参阅：

* [Two LangGraph agents communicating](https://github.com/langchain-samples/A2A-langgraph) - 使用 A2A 协议的两个 LangGraph 代理示例
* [Google ADK agent with LangChain agent](https://github.com/langchain-samples/A2A-google-adk) - Google ADK 代理使用 A2A 协议与 LangChain 代理交互的示例

## 分布式追踪

对于非LangGraph代理，在追踪之前先[register the agent and configure agent addressing](/langsmith/create-an-agent#configure-tracing-for-the-agent)。 LangSmith 部署已配置其代理。

当多个座席通过 A2A 进行通信时，LangSmith 可以将所有[traces](/langsmith/observability-concepts#traces) 分组为一个[thread](/langsmith/observability-concepts#threads)，这为您提供了整个多座席对话的统一视图。

### contextId 如何映射到 thread_id代理服务器 A2A 端点自动将 A2A `contextId` 转换为 `thread_id` 以进行 LangSmith 跟踪。这意味着对话中所有参与代理的每条消息都被分组在 LangSmith 中的同一线程下，而无需您进行任何额外配置。

该流程的工作原理如下：

1. 在第一条消息中，客户端省略了`contextId`。服务器生成一个并在响应中返回它。
2. 客户端在所有后续消息中传递`contextId`，以保持会话的连续性。
3. Agent Server 将LangSmith [metadata](/langsmith/add-metadata-tags) 中的`contextId` 映射到`thread_id`，因此所有回合都出现在同一个线程中。

> [!警告]
>
> `contextId` 直接用作LangGraph `thread_id`，因此它必须是 UUID。回显
> 服务器返回的一个标识符，而不是创建您自己的标识符。 `contextId` 例如
> `session-42` 被拒绝，并显示 `-32602` 和消息 `Failed to create run: Invalid thread ID`。

### 跨多个代理进行跟踪

当来自不同框架的代理通过 A2A 进行通信时，`contextId` 可以统一它们的踪迹。将第一个代理在以后的每个请求中返回的`contextId`重复使用给该代理和其他代理。> [!警告]
>
> 代理服务器不会读取 JSON-RPC 负载上的顶级 `metadata` 字段。客户端无法直接设置 LangGraph `thread_id` — 它始终是 `contextId`。将 `metadata.thread_id` 发送到代理服务器部署没有任何效果。

以下代码片段演示了关键概念。有关两个代理的完整可运行实现，请参阅[Google ADK + LangChain example](https://github.com/langchain-samples/A2A-google-adk/blob/main/test_agent_conversation.py)。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import asyncio
import aiohttp
from langsmith import uuid7
async def send_message(session, url, text, context_id=None):
    """Send an A2A message and return (response_text, context_id)."""

    # --- 1. Build the message ---
    # On follow-up turns, include contextId inside the message object so the server
    # associates them with the ongoing conversation. Do not resend taskId: each turn
    # opens a new task within that conversation.
    message = {
        "role": "user",
        "parts": [{"kind": "text", "text": text}],
        "messageId": str(uuid7()),
    }
    if context_id:
        message["contextId"] = context_id

    # --- 2. Send it ---
    # contextId travels inside the message. Agent Server turns it into the
    # LangGraph thread_id, so no separate tracing field is needed.
    payload = {
        "jsonrpc": "2.0",
        "id": str(uuid7()),
        "method": "message/send",
        "params": {"message": message},
    }

    async with session.post(url, json=payload, headers={"Accept": "application/json"}) as response:
        if response.status != 200:
            raise RuntimeError(f"HTTP {response.status}: {await response.text()}")
        result = await response.json()

    if "error" in result:
        raise RuntimeError(result["error"].get("message", "Unknown error"))

    result_obj = result.get("result", {})
    returned_context_id = result_obj.get("contextId") or context_id
    text_out = next(
        (
            part.get("text", "")
            for art in result_obj.get("artifacts", []) or []
            for part in art.get("parts", []) or []
            if part.get("kind") == "text"
        ),
        "(no text)",
    )
    return text_out, returned_context_id


async def run_conversation(agent_a_url, agent_b_url):
    # --- 3. Share the context across agents ---
    # The first response carries a contextId. Pass it to every agent from then
    # on, and all their traces land in one LangSmith thread.
    context_id = None
    message = "Hello! Let's collaborate."

    async with aiohttp.ClientSession() as session:
        for _ in range(3):
            message, context_id = await send_message(
                session, agent_a_url, message, context_id=context_id
            )

            message, context_id = await send_message(
                session, agent_b_url, message, context_id=context_id
            )


asyncio.run(run_conversation(
    "http://localhost:2024/a2a/<agent_a_assistant_id>",
    "http://localhost:2025/a2a/<agent_b_assistant_id>",
))
```

**1.构建消息**：在后续轮次中将 `contextId` 包含在 `message` 对象内，以便服务器可以将它们与正在进行的对话相关联。在第一条消息中省略它，因为服务器会生成一个 `contextId` 并在响应中返回它。不要在完成回合后重新发送 `taskId`。

**2.发送**：`contextId` 在 `params.message` 内行驶。 Agent Server 将其用作LangGraph `thread_id`，因此无需设置单独的跟踪字段。

**3.跨代理共享上下文**：让第一个代理创建`contextId`，然后将相同的值传递给对话其余部分的每个代理。这就是将他们的踪迹分组到一个线程中的原因。

### 在非LangGraph代理中接收thread_id[previous section](#tracing-across-multiple-agents)覆盖客户端——发送消息时传播`contextId`。如果您的代理之一不是基于 LangGraph 构建的，它还需要在接收端读取 `contextId` 并将其附加为线程标识符，以便其跟踪落在同一个 LangSmith 线程中。使用`langsmith.integrations.otel.configure()`设置自动跟踪，并从传入的A2A请求中读取`params.message.contextId`。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from fastapi import FastAPI, Request
from langsmith.integrations.otel import configure as configure_otel
from opentelemetry import trace
import json

# --- 1. Configure OTel ---
# Set up automatic tracing to LangSmith for your non-LangGraph agent.
configure_otel()
tracer = trace.get_tracer(__name__)

app = FastAPI()

@app.middleware("http")
async def set_thread_id_middleware(request: Request, call_next):
    thread_id = None
    if request.method == "POST":
        body_bytes = await request.body()
        if body_bytes:
            # --- 2. Extract contextId from the incoming A2A message ---
            try:
                body = json.loads(body_bytes)
                thread_id = body["params"]["message"].get("contextId")
            except (ValueError, KeyError, TypeError):
                pass
            # Re-inject the body so downstream handlers can still read it
            async def receive():
                return {"type": "http.request", "body": body_bytes}
            request._receive = receive

    # --- 3. Attach thread_id to the trace ---
    # langsmith.metadata.thread_id groups this trace with others in the same thread.
    with tracer.start_as_current_span("agent") as span:
        if thread_id:
            span.set_attribute("langsmith.metadata.thread_id", thread_id)
        return await call_next(request)
```

在此中间件之后，在`app`上注册您的代理路由。

> [!注意]
>
> 在您的环境中设置 `LANGSMITH_API_KEY`、`LANGSMITH_AGENT_ID` 和 `LANGSMITH_AGENT_ENVIRONMENT`。对话中的所有参与者都应使用相同的跟踪目标，以便他们的跟踪信息可以同时可见。

### 查看LangSmith中的痕迹

运行多代理对话后，打开[LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-server-a2a)并导航到**线程**。所有参与代理的所有回合都将出现在一个线程下，由共享的`thread_id`标识。

## 测试您的集成

### 针对您自己的部署

获取卡，然后发送消息：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl "https://your-deployment/a2a/{assistant_id}/.well-known/agent-card.json"
```

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X POST "https://your-deployment/a2a/{assistant_id}" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "SendMessage",
    "params": {
      "message": {
        "role": "ROLE_USER",
        "parts": [{"text": "hello"}],
        "messageId": "test-1"
      }
    }
  }'
```

响应包含`result.task.id`和`result.task.contextId`。重复使用`contextId`
下一条消息继续对话。

对于流式传输，发送 `Accept: text/event-stream` 并使用 `SendStreamingMessage`。第一个活动是
`Task`；状态和工件更新如下。### 针对官方一致性套件

A2A 发布了技术兼容性工具包：
[a2aproject/a2a-tck](https://github.com/a2aproject/a2a-tck)。它通过以下方式对实施进行评分
RFC 2119 级别，适用于任何 A2A 端点，包括您的端点。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
./run_tck.py --sut-host https://your-deployment/a2a/{assistant_id} --transport jsonrpc
```

> [!注意]
>
> TCK 通过 `messageId` 前缀驱动一些场景，例如 `tck-input-required`，描述
> 在其 `docs/SUT_REQUIREMENTS.md` 中。未实现这些前缀的图表将报告这些
> 要求被跳过而不是失败。

### 代理服务器当前失败的原因

Agent Server 在每个 CI 构建上运行 TCK 作为必需的检查，根据签入列表进行门控
已知的故障。如果出现新的故障，并且列出的要求开始通过，则 CI 会失败，
因此该列表不会偏离服务器实际执行的操作。

在构建功能之前请阅读以下内容：

|差距|你观察到什么|
| - | - |
| `SubscribeToTask` |在规范要求 `-32001` 的情况下返回 `-32601` |
|推送通知配置 |在规范要求 `-32003` 的情况下返回 `-32601` |
|错误没有 `data` |未附加 `google.rpc.ErrorInfo` 原因或域 |
|代理卡缓存|没有 `Cache-Control`、`ETag` 或 `Last-Modified` 标头 |
| `GetExtendedAgentCard` |已提供服务，但从未通过 `capabilities.extendedAgentCard` 做广告 |

## 禁用 A2A要禁用 A2A 端点，请在 `langgraph.json` 配置文件中将 `disable_a2a` 设置为 `true`：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "$schema": "https://langgra.ph/schema.json",
  "http": {
    "disable_a2a": true
  }
}
```

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/server-a2a.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。