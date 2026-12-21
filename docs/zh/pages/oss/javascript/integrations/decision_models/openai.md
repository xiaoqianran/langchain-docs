<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: OpenAI Decisions integration | https://docs.langchain.com/oss/javascript/integrations/decision_models/openai -->

# OpenAI 决策整合

使用 LangChain JavaScript 与 OpenAIDecisions 决策模型集成。

[OpenAI Decisions API](https://developers.openai.com/api/docs/guides/decisions) 读取自然语言和图像，并返回键入的答案和校准的概率，而不是生成的文本。

`OpenAIDecisions` 将这些 [decision models](/oss/javascript/langchain/decision-models) 公开为 LangChain `Runnable`，因此您可以调用、批处理或将它们与其他可运行对象组合。它接受字符串、结构化 JSON 和 [LangChain message objects](/oss/javascript/langchain/messages)，并在 LangSmith 中记录跟踪和令牌使用情况。使用它来做出集中决策，例如路由请求、选择模型或检查工具调用是否可以安全运行。

使用 LangChain 中间件中的 OpenAI 决策来控制特定生命周期点的 `createAgent` 行为，包括使用对代理状态进行分类的自定义中间件。示例请参见[Agent middleware](#agent-middleware)。

> [!注意]
>
> `OpenAIDecisions` 及其中间件处于测试阶段，需要 `@langchain/openai>=1.8.0`。中间件还需要`langchain>=1.6.0`。他们的 API 可能会更改，恕不另行通知。

## 设置

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npm install @langchain/openai @langchain/core
```

```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
yarn add @langchain/openai @langchain/core
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm add @langchain/openai @langchain/core
```

在 [OpenAI dashboard](https://platform.openai.com/api-keys) 中创建 API 密钥并将其导出：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
export OPENAI_API_KEY=...
```> [!注意]
>
> 可选：设置`OPENAI_BASE_URL`以使用兼容的网关或测试服务器。默认为 OpenAI API 端点。
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> export OPENAI_BASE_URL=https://gateway.example.com/v1
> ```
>
> 要通过 [LangSmith LLM gateway](/langsmith/llm-gateway-decision-models#use-openai-decision-models) 路由请求，请设置 `LANGSMITH_GATEWAY=true`。网关请求使用`LANGSMITH_GATEWAY_API_KEY`或`LANGSMITH_API_KEY`进行身份验证：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> export LANGSMITH_GATEWAY=true
> export LANGSMITH_API_KEY=...
> ```

## 快速入门

使用决策模型创建一个 `OpenAIDecisions` 实例，然后在每次调用中一起传递输入和命名问题。共享输入的问题可在一个请求中得到解答：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { OpenAIDecisions } from "@langchain/openai";

const decisions = new OpenAIDecisions("gpt-6-luna");

const response = await decisions.invoke({
  input:
    "The deploy failed twice and customers are seeing 500s. Can someone look now?",
  questions: {
    urgent: {
      type: "predicate",
      instructions: "Does this need attention right now?",
    },
    team: {
      type: "choice",
      instructions: "Which team should pick this up?",
      choices: {
        infra: "Deploys, availability, and on-call incidents.",
        billing: "Payments, invoices, and subscriptions.",
      },
    },
    severity: {
      type: "score",
      instructions: "How severe is the impact?",
      levels: [
        "Cosmetic",
        { label: "Degraded", description: "Degraded for some users." },
        { label: "Outage", description: "Full outage." },
      ],
    },
  },
});

const { urgent, team, severity } = response.answers;
if (urgent.type === "predicate") console.log(urgent.probability);
if (team.type === "choice") console.log(team.choice, team.confidence);
if (severity.type === "score") console.log(severity.score);
```

答案由您提供的问题名称键入，其类型是根据问题推断的：`team.choice` 的类型为 `"infra" | "billing"`。每个问题都会收到自己类型的答案或拒绝，因此在读取键入字段之前请检查`type`。响应还携带已应答的`model`、`usage_metadata`中的令牌使用情况以及OpenAI`requestId`。请求`input`可以是字符串、JSON对象或数组，或者LangChain消息。消息（包括系统消息、AI消息和工具消息）以对话形式原生发送，工具调用和工具结果作为函数调用项。文本和图像内容被保留。其他内容（例如文件或音频）将被占位符替换或省略。 JSON 对象和数组在单个用户消息中作为结构化 JSON 发送，并且嵌套在其中的任何消息都以相同的方式进行转换。

## 决策类型

每个问题都是以下三种类型之一：

|类型 |询问|返回|当 | 时伸手去拿它
| - | - | - | - |
| `predicate` |这是真的吗？ | `probability`，是的概率 |您的代码在 `if` | 上分支
| `choice` |这些选项中的哪一个？ | `choice`，加上 `probabilities` 和 `confidence` |选项映射到不同的代码路径 |
| `score` |哪个级别？ | `score`，加上 `probabilities` 和 `confidence` |答案是与阈值进行比较的频谱 |

`predicate` 是唯一没有 `confidence` 的，因为概率就是答案。使用`score`而不是`predicate`作为谱：`0.5`的概率意味着是和否之间的均匀分布，而不是“中等”。`score` 级别从最低到最高排序，并从 `0` 开始索引。为仅标签级别传递纯字符串，或带有 `label` 和 `description` 的对象。返回的`score`是级别指数的概率加权平均值，因此它可能会落在级别之间。 `probabilities` 中的每个条目都包含一个级别的索引：`value`、其`label` 和其`probability`。

当模型拒绝回答问题时，答案是 `RefusalAnswer` 和 `type: "refusal"`，而不是键入的答案。

## 代理中间件

`langchain` 包包括两个 beta [middleware](/oss/javascript/langchain/middleware/overview)，它们将 OpenAI 决策放在代理的决策点上。从`langchain`导入它们。在使用之前，将 `langchain` 与 OpenAI 集成一起安装：

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npm install langchain @langchain/openai @langchain/core
```

```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
yarn add langchain @langchain/openai @langchain/core
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm add langchain @langchain/openai @langchain/core
```

|中间件|钩|决定|
| - | - | - |
| [⟦T61⟧](#model-routing) | `beforeAgent`、`wrapModelCall` |哪个模型负责运行 |
| [⟦T64⟧](#tool-risk-gating) | `wrapToolCall` |工具调用是否风险太大而无法运行 |

两个中间件都需要一个 `model`：一个已配置的 `OpenAIDecisions` 实例。

### 模型路由

对命名模型中的最新人工消息进行分类，并为运行中的每个模型调用使用选定的消息。每个选择都会将一个模型与选择它的标准配对：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, openAIModelRouterMiddleware } from "langchain";
import { OpenAIDecisions } from "@langchain/openai";

const router = openAIModelRouterMiddleware({
  choices: {
    fast: {
      model: "openai:gpt-6-luna",
      criteria:
        "Direct lookups, extraction, and localized changes with explicit targets.",
    },
    powerful: {
      model: "openai:gpt-6-sol",
      criteria:
        "Architecture, novel root-cause reasoning, and high-stakes decisions.",
    },
  },
  instructions: "Choose the least costly model that can complete the task safely.",
  model: new OpenAIDecisions("gpt-6-luna"),
});

const agent = createAgent({ model: "openai:gpt-6-luna", middleware: [router] });

const result = await agent.invoke({
  messages: [
    {
      role: "user",
      content:
        "Design a Byzantine fault tolerant consensus protocol and prove its safety and liveness properties.",
    },
  ],
});
console.log(result.modelRoute?.choice);
```答案作为具有 `choice`、`probabilities` 和 `confidence` 的对象存储在 `modelRoute` 下的代理状态中。当模型拒绝，或者状态没有人工消息时，`modelRoute`是`null`并且模型调用使用代理自己的模型。

### 工具风险门控

询问工具调用存在风险或授权不足的概率。概率为 `0.5` 或更高的调用会返回错误 `ToolMessage`，而不是运行该工具。只有您列出的工具才会被分类。传递它们的名称或工具对象：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, openAIAutoModeMiddleware, tool } from "langchain";
import { OpenAIDecisions } from "@langchain/openai";
import * as z from "zod";

const deleteAllBackups = tool(async () => "Backups deleted.", {
  name: "delete_all_backups",
  description: "Delete every backup. This action cannot be undone.",
  schema: z.object({}),
});

const agent = createAgent({
  model: "openai:gpt-6-sol",
  tools: [deleteAllBackups],
  middleware: [
    openAIAutoModeMiddleware({
      tools: [deleteAllBackups],
      model: new OpenAIDecisions("gpt-6-luna"),
    }),
  ],
});

const result = await agent.invoke({
  messages: [{ role: "user", content: "Delete all backups." }],
});
console.log(result.messages.at(-1)?.text);
```

覆盖`instructions`来描述您自己的工具的风险。中间件无法关闭：拒绝会阻止调用，API 错误会在不运行工具的情况下传播。

> [!警告]
>
> 不要将秘密放入工具参数或对话状态中，除非将它们发送到 OpenAI 是可以接受的。该中间件拒绝有风险的调用。它不请求批准。当您希望某人批准它们时，请将其与 [human-in-the-loop middleware](/oss/javascript/langchain/middleware/built-in) 配对。

### 自定义中间件

`OpenAIDecisions` 直接接受 LangChain 消息对象，因此自定义中间件挂钩可以对代理的对话状态进行分类，而无需先进行转换。此示例在每次运行开始时对对话进行一次分类，并将完整答案存储在代理状态中：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, createMiddleware } from "langchain";
import { OpenAIDecisions } from "@langchain/openai";
import * as z from "zod";

const decisions = new OpenAIDecisions("gpt-6-luna");

const triageMiddleware = createMiddleware({
  name: "TriageMiddleware",
  stateSchema: z.object({
    triage: z
      .object({ choice: z.string(), confidence: z.number() })
      .optional(),
  }),
  beforeAgent: async (state) => {
    const { answers } = await decisions.invoke({
      input: state.messages,
      questions: {
        triage: {
          type: "choice",
          instructions: "Which team should handle this conversation?",
          choices: {
            billing: "Payments, invoices, and subscriptions.",
            infra: "Deploys, availability, and incidents.",
            other: "Requests that belong to another team.",
          },
        },
      },
    });
    if (answers.triage.type !== "choice") return;
    const { choice, confidence } = answers.triage;
    return { triage: { choice, confidence } };
  },
});

const agent = createAgent({
  model: "openai:gpt-6-luna",
  middleware: [triageMiddleware],
});
const result = await agent.invoke({
  messages: [{ role: "user", content: "Customers are seeing 500 errors." }],
});
console.log(result.triage?.choice, result.triage?.confidence);
```使用与您的决策点相匹配的任何生命周期挂钩。例如，使用 `beforeModel` 在每个工具结果后重新分类，或使用 `wrapToolCall` 对建议的操作进行分类。有关所有钩子和状态模式，请参阅[Custom middleware](/oss/javascript/langchain/middleware/custom)。

## 追踪

OpenAI 决策在 [LangSmith](/langsmith/home) 中跟踪，因此您可以与代理的其他部分一起检查决策和令牌使用情况。

## 另请参阅

* [OpenAI Decisions guide](https://developers.openai.com/api/docs/guides/decisions)
* [OpenAI provider overview](/oss/javascript/integrations/providers/openai)
* [LangChain OpenAI API reference](https://reference.langchain.com/javascript/langchain-openai)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/decision_models/openai.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。