<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Add custom middleware to Managed Agents | https://docs.langchain.com/langsmith/javascript/managed-agents-middleware -->

# 将自定义中间件添加到托管代理

将内置或自定义中间件添加到托管代理。

中间件添加了围绕模型调用、工具调用和代理生命周期的行为。与 [custom tools](/langsmith/javascript/managed-agents-tools) 一样，LangSmith 托管代理不会自动发现中间件。导入它并将其传递给代理定义。

> [!注意]
>
> LangSmith 托管代理位于 [beta](/langsmith/release-stages)、[LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/javascript/managed-agents-deploy#select-a-self-hosted-instance)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

将自定义中间件放在`middleware/`下，将其导入到代理条目中，并将其传递给代理定义：

```text theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
my-agent/
  agent.ts
  middleware/
    audit.ts
```

完整的项目布局请参见[Project structure](/langsmith/javascript/managed-agents-project-structure)。

托管运行时仍然拥有 `backend`、`store`、`checkpointer`、`memory`、`skills` 和系统提示符。中间件应该关注围绕模型调用、工具调用和生命周期挂钩的代理行为。

## 添加中间件

使用中间件来编辑 PII、强制调用限制、重试失败、在模型之间回退、动态选择模型或记录和检查工具调用。

**1.使用预构建的中间件**

您可以直接在代理定义中使用 LangChain [prebuilt middleware](/oss/javascript/langchain/middleware/built-in)：

```ts agent.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { defineDeepAgent } from "managed-deepagents";
import { modelCallLimitMiddleware, piiMiddleware } from "langchain";

export const agent = defineDeepAgent({
  name: "support-agent",
  model: "openai:gpt-6.1-sol",
  middleware: [
    piiMiddleware("email", { strategy: "redact", applyToInput: true }),
    modelCallLimitMiddleware({ runLimit: 50 }),
  ],
});
```

**2.定义自定义中间件（可选）**

对于更高级的选项，请在本地模块中定义 [custom middleware](/oss/javascript/langchain/middleware/custom)。

```ts middleware/audit.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createMiddleware } from "langchain";

export const logToolCalls = createMiddleware({
  name: "LogToolCalls",
  wrapToolCall: async (request, handler) => {
    console.log(`Calling tool: ${request.toolCall.name}`);
    const result = await handler(request);
    console.log(`Finished tool: ${request.toolCall.name}`);
    return result;
  },
});
```Import the middleware into the project-root agent entry and pass it in the `middleware` list:

```ts agent.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { defineDeepAgent } from "managed-deepagents";

import { logToolCalls } from "./middleware/audit";

export const agent = defineDeepAgent({
  name: "support-agent",
  model: "openai:gpt-6.1-sol",
  middleware: [logToolCalls],
});
```

Your middleware imports should work the same way they do in a normal local TypeScript project.

## 使用运行时上下文

Middleware can read per-run context through the normal LangChain runtime APIs.使用用户 ID、组织 ID、功能标志、请求元数据或默认情况下不应成为模型提示一部分的凭据的上下文。

例如，请参阅[Custom middleware](/oss/javascript/langchain/middleware/custom)。

For the caller, channel, and sandbox fields that LangSmith Managed Agents adds, see [Runtime](/langsmith/javascript/managed-agents-runtime).

To read or write files in the thread's sandbox from a middleware hook, use `runtime.backend`.参见[Read and write sandbox files from code](/langsmith/javascript/managed-agents-sandboxes#read-and-write-sandbox-files-from-code)。

## 部署

`mda dev` and `mda deploy` copy project files into the compiled build, including modules under `middleware/`.中间件未同步到 Context Hub；它附带代理代码。

## 何时使用中间件

|概念|亲切 |它如何到达代理|
| - | - | - |
| **中间件** |申请代码 |导入并传入代理定义 |
| **[Custom tools](/langsmith/javascript/managed-agents-tools)** |申请代码 |导入并传入代理定义 |
| **[Instructions](/langsmith/javascript/managed-agents-instructions)** |托管上下文 |永远在线的系统提示 |

欲了解更多信息，请参阅[Project structure](/langsmith/javascript/managed-agents-project-structure)。

***[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-middleware.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。