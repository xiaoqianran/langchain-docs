<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Add custom middleware to Managed Agents | https://docs.langchain.com/langsmith/python/managed-agents-middleware -->

# 将自定义中间件添加到托管代理

将内置或自定义中间件添加到托管代理。

中间件添加了围绕模型调用、工具调用和代理生命周期的行为。与 [custom tools](/langsmith/python/managed-agents-tools) 一样，LangSmith 托管代理不会自动发现中间件。导入它并将其传递给代理定义。

> [!注意]
>
> LangSmith 托管代理位于 [beta](/langsmith/release-stages)、[LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/python/managed-agents-deploy#select-a-self-hosted-instance)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

将自定义中间件放在`middleware/`下，将其导入到代理条目中，并将其传递给代理定义：

```text theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
my-agent/
  agent.py
  middleware/
    audit.py
```

完整的项目布局请参见[Project structure](/langsmith/python/managed-agents-project-structure)。

托管运行时仍然拥有 `backend`、`store`、`checkpointer`、`memory`、`skills` 和系统提示符。中间件应该关注围绕模型调用、工具调用和生命周期挂钩的代理行为。

## 添加中间件

使用中间件来编辑 PII、强制调用限制、重试失败、在模型之间回退、动态选择模型或记录和检查工具调用。

**1.使用预构建的中间件**

您可以直接在代理定义中使用 LangChain [prebuilt middleware](/oss/python/langchain/middleware/built-in)：

```python agent.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents.middleware import ModelCallLimitMiddleware, PIIMiddleware
from managed_deepagents import define_deep_agent

agent = define_deep_agent(
    name="support-agent",
    model="openai:gpt-6.1-sol",
    middleware=[
        PIIMiddleware("email", strategy="redact", apply_to_input=True),
        ModelCallLimitMiddleware(run_limit=50),
    ],
)
```

**2.定义自定义中间件（可选）**

对于更高级的选项，请在本地模块中定义 [custom middleware](/oss/python/langchain/middleware/custom)。> [!注意]
>
> 中间件是一个共享的LangChain原语。 LangSmith 托管代理始终使用 `ainvoke` 和 `astream` 调用代理，因此自定义中间件必须使用异步挂钩。当您使用 `invoke` 或 `stream` 调用 [Deep Agents](/oss/python/deepagents/overview) 时，同步挂钩仍然可用。

```python middleware/audit.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from collections.abc import Awaitable, Callable

from langchain.agents.middleware import wrap_tool_call
from langchain.messages import ToolMessage
from langchain.tools.tool_node import ToolCallRequest
from langgraph.types import Command


@wrap_tool_call
async def log_tool_calls(
    request: ToolCallRequest,
    handler: Callable[[ToolCallRequest], Awaitable[ToolMessage | Command]],
) -> ToolMessage | Command:
    print(f"Calling tool: {request.tool_call['name']}")
    result = await handler(request)
    print(f"Finished tool: {request.tool_call['name']}")
    return result
```

将中间件导入到项目根代理条目中，并将其传递到`middleware`列表中：

```python agent.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from managed_deepagents import define_deep_agent

from middleware.audit import log_tool_calls

agent = define_deep_agent(
    name="support-agent",
    model="openai:gpt-6.1-sol",
    middleware=[log_tool_calls],
)
```

您的中间件导入的工作方式应该与在普通本地 Python 项目中的工作方式相同。

## 使用运行时上下文

中间件可以通过正常的 LangChain 运行时 API 读取每次运行的上下文。使用用户 ID、组织 ID、功能标志、请求元数据或默认情况下不应成为模型提示一部分的凭据的上下文。

例如，请参阅[Custom middleware](/oss/python/langchain/middleware/custom)。

对于LangSmith托管代理添加的呼叫者、通道和沙箱字段，请参阅[Runtime](/langsmith/python/managed-agents-runtime)。

要从中间件挂钩读取或写入线程沙箱中的文件，请使用`runtime.backend`。参见[Read and write sandbox files from code](/langsmith/python/managed-agents-sandboxes#read-and-write-sandbox-files-from-code)。

## 部署

`mda dev`和`mda deploy`将项目文件复制到已编译的版本中，包括`middleware/`下的模块。中间件未同步到 Context Hub；它附带代理代码。

## 何时使用中间件|概念|亲切 |它如何到达代理|
| - | - | - |
| **中间件** |申请代码 |导入并传入代理定义 |
| **[Custom tools](/langsmith/python/managed-agents-tools)** |申请代码 |导入并传入代理定义 |
| **[Instructions](/langsmith/python/managed-agents-instructions)** |托管上下文 |永远在线的系统提示 |

有关更多信息，请参阅[Project structure](/langsmith/python/managed-agents-project-structure)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-middleware.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。