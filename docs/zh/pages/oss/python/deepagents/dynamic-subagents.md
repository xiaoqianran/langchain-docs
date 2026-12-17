<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Dynamic subagents | https://docs.langchain.com/oss/python/deepagents/dynamic-subagents -->

# 动态子代理

使用解释器从代码中调度和编排 Deep Agents 子代理

动态子代理让代理从解释器代码中分派 [subagents](/oss/python/deepagents/subagents)。代理可以使用 JavaScript 循环、分支和并行批处理来跨配置的子代理路由工作并综合结果，而不是要求模型一次选择一个子代理调用。

当工作跨越许多独立单元、需要多个视角或受益于递归分析时，请使用此模式。对于一般解释器设置，请参阅[Interpreters](/oss/python/deepagents/interpreters)。

> [!注意]
>
> 解释器需要 `langchain-quickjs>=0.2.0` 和 Python 3.11 或更高版本。

## 快速入门

动态子代理需要[interpreter](/oss/python/deepagents/interpreters)中间件。首先安装并连接解释器。内置 [general-purpose subagent](/oss/python/deepagents/subagents#default-subagent) 无需额外配置即可处理基本扇出。

```python Google theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import create_deep_agent
from langchain_quickjs import CodeInterpreterMiddleware

agent = create_deep_agent(
    model="google_genai:gemini-4-hydrogen",
    subagents=[{
        "name": "reviewer",
        "description": "Reviews code for security issues, citing lines and severity",
        "system_prompt": "You are a security-focused code reviewer. Report issues with line numbers and severity.",
    }],
    middleware=[CodeInterpreterMiddleware()],
)
```

```python OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import create_deep_agent
from langchain_quickjs import CodeInterpreterMiddleware

agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    subagents=[{
        "name": "reviewer",
        "description": "Reviews code for security issues, citing lines and severity",
        "system_prompt": "You are a security-focused code reviewer. Report issues with line numbers and severity.",
    }],
    middleware=[CodeInterpreterMiddleware()],
)
```

```python Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import create_deep_agent
from langchain_quickjs import CodeInterpreterMiddleware

agent = create_deep_agent(
    model="anthropic:claude-sonnet-5",
    subagents=[{
        "name": "reviewer",
        "description": "Reviews code for security issues, citing lines and severity",
        "system_prompt": "You are a security-focused code reviewer. Report issues with line numbers and severity.",
    }],
    middleware=[CodeInterpreterMiddleware()],
)
```

```python OpenRouter theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import create_deep_agent
from langchain_quickjs import CodeInterpreterMiddleware

agent = create_deep_agent(
    model="openrouter:z-ai/glm-5.2",
    subagents=[{
        "name": "reviewer",
        "description": "Reviews code for security issues, citing lines and severity",
        "system_prompt": "You are a security-focused code reviewer. Report issues with line numbers and severity.",
    }],
    middleware=[CodeInterpreterMiddleware()],
)
```

```python Fireworks theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import create_deep_agent
from langchain_quickjs import CodeInterpreterMiddleware

agent = create_deep_agent(
    model="fireworks:accounts/fireworks/models/glm-5p2",
    subagents=[{
        "name": "reviewer",
        "description": "Reviews code for security issues, citing lines and severity",
        "system_prompt": "You are a security-focused code reviewer. Report issues with line numbers and severity.",
    }],
    middleware=[CodeInterpreterMiddleware()],
)
```

```python Baseten theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import create_deep_agent
from langchain_quickjs import CodeInterpreterMiddleware

agent = create_deep_agent(
    model="baseten:zai-org/GLM-5.2",
    subagents=[{
        "name": "reviewer",
        "description": "Reviews code for security issues, citing lines and severity",
        "system_prompt": "You are a security-focused code reviewer. Report issues with line numbers and severity.",
    }],
    middleware=[CodeInterpreterMiddleware()],
)
```

```python Ollama theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import create_deep_agent
from langchain_quickjs import CodeInterpreterMiddleware

agent = create_deep_agent(
    model="ollama:north-mini-code-1.0",
    subagents=[{
        "name": "reviewer",
        "description": "Reviews code for security issues, citing lines and severity",
        "system_prompt": "You are a security-focused code reviewer. Report issues with line numbers and severity.",
    }],
    middleware=[CodeInterpreterMiddleware()],
)
```

```python Vercel AI Gateway theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import os

from langchain_openai import ChatOpenAI
from deepagents import create_deep_agent
from langchain_quickjs import CodeInterpreterMiddleware

gateway_model = ChatOpenAI(
    model="anthropic/claude-sonnet-5",
    base_url="https://ai-gateway.vercel.sh/v1",
    api_key=os.environ["AI_GATEWAY_API_KEY"],
)

agent = create_deep_agent(
    model=gateway_model,
    subagents=[{
        "name": "reviewer",
        "description": "Reviews code for security issues, citing lines and severity",
        "system_prompt": "You are a security-focused code reviewer. Report issues with line numbers and severity.",
    }],
    middleware=[CodeInterpreterMiddleware()],
)
```

有关安装步骤和解释器设置，请参阅[Interpreters](/oss/python/deepagents/interpreters#quickstart)。

对于专门工作，请使用自己的名称、描述和系统提示配置自定义 [subagents](/oss/python/deepagents/subagents)。子代理的名称和描述作为代理评估要达到哪个角色的信息。

要触发动态子代理，请使用单词“workflow”提示代理：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
result = agent.invoke({
    "messages": [{"role": "user", "content": "Run a workflow that reviews every file in src/routes/ and summarizes the top risks."}]
})
```> [!提示]
>
> **“工作流”一词是一个有用的触发器。** 解释器系统提示将“工作流”视为通过解释器组织工作的信号，从代码中使用 `task()` 分派子代理，而不是一次磨练一个模型选择的工具调用的项目。将请求表述为“工作流”是一个有意的杠杆，您可以选择动态编排。对于单一的直接授权，请清楚地表达请求。

> [!注意]
>
> 将动态子代理与 `dcode`、LangChain 终端编码代理一起使用？ `dcode` 附带启用的代码解释器，因此动态子代理可以开箱即用。有关设置和使用详细信息，请参阅[dcode subagents page](/oss/deepagents/code/subagents)。

## 它是如何工作的

当代理具有 [subagents](/oss/python/deepagents/subagents) 和解释器中间件时，解释器会公开一个内置的 `task()` 全局变量，用于从代码中分派子代理。跨越许多独立单元的任务（检查目录中的每个文件，对一批票进行分类）成为一个循环，使工作分散，因此它确定性地运行，而不是一次调用一个模型选择的工具。子代理编排还支持递归语言模型（RLM）工作流程，即[Recursive Language Models paper](https://arxiv.org/abs/2512.24601)中描述的方法：将工作集保留在解释器变量中，选择切片，使用`task()`调用子代理，并综合结果。

许多编排工作流程将动态子代理与[programmatic tool calling (PTC)](/oss/python/deepagents/interpreters#programmatic-tool-calling-ptc)相结合：使用解释器代码中的`tools.*`来发现或过滤输入，然后使用`task()`分派子代理。 PTC默认关闭；通过解释器中间件上的显式允许列表启用它。

`task()` 是进入子代理执行的能力桥梁，类似于工具的 PTC。有关隔离默认值、审批边界和中间件选项，请参阅 [Security](/oss/python/deepagents/interpreters#security) 和 [Configuration](/oss/python/deepagents/interpreters#configuration)。

> [!注意]
>
> 使用`mode="thread"`（默认）时，多轮编排可以在代理轮次之间保留解释器变量。请参阅口译员页面上的[Persistence](/oss/python/deepagents/interpreters#persistence)。

`task()` 采用以下输入：

* `description`：子代理的提示
* `subagentType`：配置要运行的子代理
* `responseSchema`（可选）：结构化输出

`task()` 运行完整的代理循环并解析为子代理的结果：

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const review = await task({
  description: "Review src/auth/login.ts for auth issues. Cite line numbers.",
  subagentType: "reviewer",
  responseSchema: {
    type: "object",
    properties: {
      issues: { type: "array", items: { type: "object", properties: {
        file: { type: "string" }, line: { type: "number" },
        severity: { type: "string" }, description: { type: "string" },
      }}},
    },
  },
});

// With responseSchema, the result is already a typed value, so no JSON.parse is needed.
const critical = review.issues.filter((issue) => issue.severity === "high");
```当你传递`responseSchema`时，解析的值已经是一个类型化的JavaScript对象；仅当子代理有意返回 JSON 字符串时才调用 `JSON.parse`。

## 模式

代理根据任务的形状选择策略；这些来自它编写解释器代码的方式，而不是来自配置，并且您提供的子代理决定了它可以做什么。每个模式都共享相同的编排方法：在 JS 变量中保存工作，使用 `task()` 分派子代理，并在代码中组合结果。下图显示了常见的形状，每个形状都有一个可运行的示例。

### 分类并采取行动

首先对项目进行分类，然后每个项目由专门的子代理根据其分类进行处理。这使您可以处理不同项目需要不同专业知识的混合输入。

```mermaid theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
graph LR
    Task[Task] --> Classify{Classifier}
    Classify --> |bug| A[Agent A]
    Classify --> |feature| B[Agent B]
    Classify --> |question| C[Agent C]
```

**用例：** 对支持票证、错误日志、用户反馈或需要根据其类型进行不同处理的任何批次的项目进行分类。

> [手风琴] 示例：分类和操作
>
> **您配置的内容**
>
> ```python Google theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="google_genai:gemini-4-hydrogen",
>     subagents=[
>         {
>             "name": "bug-fixer",
>             "description": "Investigates bug reports and provides reproduction steps",
>             "system_prompt": "You are a bug triage specialist. Investigate each bug report and provide clear reproduction steps.",
>         },
>         {
>             "name": "feature-analyst",
>             "description": "Evaluates feature requests for feasibility and effort",
>             "system_prompt": "You are a product analyst. Evaluate each feature request for technical feasibility, estimated effort, and potential impact.",
>         },
>         {
>             "name": "support-agent",
>             "description": "Answers user questions based on documentation",
>             "system_prompt": "You are a support specialist. Answer user questions clearly based on the available documentation.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="openai:gpt-6.1-sol",
>     subagents=[
>         {
>             "name": "bug-fixer",
>             "description": "Investigates bug reports and provides reproduction steps",
>             "system_prompt": "You are a bug triage specialist. Investigate each bug report and provide clear reproduction steps.",
>         },
>         {
>             "name": "feature-analyst",
>             "description": "Evaluates feature requests for feasibility and effort",
>             "system_prompt": "You are a product analyst. Evaluate each feature request for technical feasibility, estimated effort, and potential impact.",
>         },
>         {
>             "name": "support-agent",
>             "description": "Answers user questions based on documentation",
>             "system_prompt": "You are a support specialist. Answer user questions clearly based on the available documentation.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="anthropic:claude-sonnet-5",
>     subagents=[
>         {
>             "name": "bug-fixer",
>             "description": "Investigates bug reports and provides reproduction steps",
>             "system_prompt": "You are a bug triage specialist. Investigate each bug report and provide clear reproduction steps.",
>         },
>         {
>             "name": "feature-analyst",
>             "description": "Evaluates feature requests for feasibility and effort",
>             "system_prompt": "You are a product analyst. Evaluate each feature request for technical feasibility, estimated effort, and potential impact.",
>         },
>         {
>             "name": "support-agent",
>             "description": "Answers user questions based on documentation",
>             "system_prompt": "You are a support specialist. Answer user questions clearly based on the available documentation.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python OpenRouter theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="openrouter:z-ai/glm-5.2",
>     subagents=[
>         {
>             "name": "bug-fixer",
>             "description": "Investigates bug reports and provides reproduction steps",
>             "system_prompt": "You are a bug triage specialist. Investigate each bug report and provide clear reproduction steps.",
>         },
>         {
>             "name": "feature-analyst",
>             "description": "Evaluates feature requests for feasibility and effort",
>             "system_prompt": "You are a product analyst. Evaluate each feature request for technical feasibility, estimated effort, and potential impact.",
>         },
>         {
>             "name": "support-agent",
>             "description": "Answers user questions based on documentation",
>             "system_prompt": "You are a support specialist. Answer user questions clearly based on the available documentation.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Fireworks theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="fireworks:accounts/fireworks/models/glm-5p2",
>     subagents=[
>         {
>             "name": "bug-fixer",
>             "description": "Investigates bug reports and provides reproduction steps",
>             "system_prompt": "You are a bug triage specialist. Investigate each bug report and provide clear reproduction steps.",
>         },
>         {
>             "name": "feature-analyst",
>             "description": "Evaluates feature requests for feasibility and effort",
>             "system_prompt": "You are a product analyst. Evaluate each feature request for technical feasibility, estimated effort, and potential impact.",
>         },
>         {
>             "name": "support-agent",
>             "description": "Answers user questions based on documentation",
>             "system_prompt": "You are a support specialist. Answer user questions clearly based on the available documentation.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Baseten theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="baseten:zai-org/GLM-5.2",
>     subagents=[
>         {
>             "name": "bug-fixer",
>             "description": "Investigates bug reports and provides reproduction steps",
>             "system_prompt": "You are a bug triage specialist. Investigate each bug report and provide clear reproduction steps.",
>         },
>         {
>             "name": "feature-analyst",
>             "description": "Evaluates feature requests for feasibility and effort",
>             "system_prompt": "You are a product analyst. Evaluate each feature request for technical feasibility, estimated effort, and potential impact.",
>         },
>         {
>             "name": "support-agent",
>             "description": "Answers user questions based on documentation",
>             "system_prompt": "You are a support specialist. Answer user questions clearly based on the available documentation.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Ollama theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="ollama:north-mini-code-1.0",
>     subagents=[
>         {
>             "name": "bug-fixer",
>             "description": "Investigates bug reports and provides reproduction steps",
>             "system_prompt": "You are a bug triage specialist. Investigate each bug report and provide clear reproduction steps.",
>         },
>         {
>             "name": "feature-analyst",
>             "description": "Evaluates feature requests for feasibility and effort",
>             "system_prompt": "You are a product analyst. Evaluate each feature request for technical feasibility, estimated effort, and potential impact.",
>         },
>         {
>             "name": "support-agent",
>             "description": "Answers user questions based on documentation",
>             "system_prompt": "You are a support specialist. Answer user questions clearly based on the available documentation.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Vercel AI Gateway theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import os
>
> from langchain_openai import ChatOpenAI
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> gateway_model = ChatOpenAI(
>     model="anthropic/claude-sonnet-5",
>     base_url="https://ai-gateway.vercel.sh/v1",
>     api_key=os.environ["AI_GATEWAY_API_KEY"],
> )
>
> agent = create_deep_agent(
>     model=gateway_model,
>     subagents=[
>         {
>             "name": "bug-fixer",
>             "description": "Investigates bug reports and provides reproduction steps",
>             "system_prompt": "You are a bug triage specialist. Investigate each bug report and provide clear reproduction steps.",
>         },
>         {
>             "name": "feature-analyst",
>             "description": "Evaluates feature requests for feasibility and effort",
>             "system_prompt": "You are a product analyst. Evaluate each feature request for technical feasibility, estimated effort, and potential impact.",
>         },
>         {
>             "name": "support-agent",
>             "description": "Answers user questions based on documentation",
>             "system_prompt": "You are a support specialist. Answer user questions clearly based on the available documentation.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> **代理人写的内容**
>
> ```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> // The agent has already classified each ticket; this routes every item to
> // the right specialist and collects the handled results.
> const SPECIALIST = { bug: "bug-fixer", feature: "feature-analyst", question: "support-agent" };
>
> const handled = await Promise.all(
>   tickets.map((ticket) =>
>     task({
>       description: `Handle this ${ticket.category}:\n${ticket.text}`,
>       subagentType: SPECIALIST[ticket.category],
>     }),
>   ),
> );
> // ... group handled results by category into a single triage report
> handled;
> ```

### 扇出和合成代理在许多项目上并行分派相同类型的工作，然后组合结果。

```mermaid theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
graph LR
    Items[Items] --> W1[Worker]
    Items --> W2[Worker]
    Items --> W3[Worker]
    W1 --> Collect[Collect]
    W2 --> Collect
    W3 --> Collect
    Collect --> Synth[Synthesize]
```

**用例：** 跨目录进行代码审查、分析一批文档、处理日志文件、跨多个服务运行相同的检查。

从解释器代码中发现文件需要[programmatic tool calling (PTC)](/oss/python/deepagents/interpreters#programmatic-tool-calling-ptc)。在解释器中间件的 PTC 允许列表中启用 `glob`。

> [手风琴] 示例：扇出和合成
>
> **您配置的内容**
>
> ```python Google theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="google_genai:gemini-4-hydrogen",
>     subagents=[{
>         "name": "reviewer",
>         "description": "Reviews code for security issues, citing lines and severity",
>         "system_prompt": "You are a security-focused code reviewer. Read the file carefully and report any authentication or authorization issues with line numbers and severity.",
>     }],
>     middleware=[CodeInterpreterMiddleware(ptc=["glob"])],
> )
> ```
>
> ```python OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="openai:gpt-6.1-sol",
>     subagents=[{
>         "name": "reviewer",
>         "description": "Reviews code for security issues, citing lines and severity",
>         "system_prompt": "You are a security-focused code reviewer. Read the file carefully and report any authentication or authorization issues with line numbers and severity.",
>     }],
>     middleware=[CodeInterpreterMiddleware(ptc=["glob"])],
> )
> ```
>
> ```python Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="anthropic:claude-sonnet-5",
>     subagents=[{
>         "name": "reviewer",
>         "description": "Reviews code for security issues, citing lines and severity",
>         "system_prompt": "You are a security-focused code reviewer. Read the file carefully and report any authentication or authorization issues with line numbers and severity.",
>     }],
>     middleware=[CodeInterpreterMiddleware(ptc=["glob"])],
> )
> ```
>
> ```python OpenRouter theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="openrouter:z-ai/glm-5.2",
>     subagents=[{
>         "name": "reviewer",
>         "description": "Reviews code for security issues, citing lines and severity",
>         "system_prompt": "You are a security-focused code reviewer. Read the file carefully and report any authentication or authorization issues with line numbers and severity.",
>     }],
>     middleware=[CodeInterpreterMiddleware(ptc=["glob"])],
> )
> ```
>
> ```python Fireworks theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="fireworks:accounts/fireworks/models/glm-5p2",
>     subagents=[{
>         "name": "reviewer",
>         "description": "Reviews code for security issues, citing lines and severity",
>         "system_prompt": "You are a security-focused code reviewer. Read the file carefully and report any authentication or authorization issues with line numbers and severity.",
>     }],
>     middleware=[CodeInterpreterMiddleware(ptc=["glob"])],
> )
> ```
>
> ```python Baseten theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="baseten:zai-org/GLM-5.2",
>     subagents=[{
>         "name": "reviewer",
>         "description": "Reviews code for security issues, citing lines and severity",
>         "system_prompt": "You are a security-focused code reviewer. Read the file carefully and report any authentication or authorization issues with line numbers and severity.",
>     }],
>     middleware=[CodeInterpreterMiddleware(ptc=["glob"])],
> )
> ```
>
> ```python Ollama theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="ollama:north-mini-code-1.0",
>     subagents=[{
>         "name": "reviewer",
>         "description": "Reviews code for security issues, citing lines and severity",
>         "system_prompt": "You are a security-focused code reviewer. Read the file carefully and report any authentication or authorization issues with line numbers and severity.",
>     }],
>     middleware=[CodeInterpreterMiddleware(ptc=["glob"])],
> )
> ```
>
> ```python Vercel AI Gateway theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import os
>
> from langchain_openai import ChatOpenAI
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> gateway_model = ChatOpenAI(
>     model="anthropic/claude-sonnet-5",
>     base_url="https://ai-gateway.vercel.sh/v1",
>     api_key=os.environ["AI_GATEWAY_API_KEY"],
> )
>
> agent = create_deep_agent(
>     model=gateway_model,
>     subagents=[{
>         "name": "reviewer",
>         "description": "Reviews code for security issues, citing lines and severity",
>         "system_prompt": "You are a security-focused code reviewer. Read the file carefully and report any authentication or authorization issues with line numbers and severity.",
>     }],
>     middleware=[CodeInterpreterMiddleware(ptc=["glob"])],
> )
> ```
>
> **代理人写的内容**
>
> ```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> // One reviewer per file, dispatched in parallel, then findings merged.
> const files = (await tools.glob({ pattern: "src/routes/**/*.ts" }))
>   .split("\n")
>   .filter(Boolean);
>
> const reviews = await Promise.all(
>   files.map((file) =>
>     task({
>       description: `Review ${file} for authentication issues. Cite line numbers.`,
>       subagentType: "reviewer",
>       responseSchema: issuesSchema, // -> { issues: [{ file, line, severity }] }
>     }),
>   ),
> );
>
> const issues = reviews.flatMap((r) => r.issues);
> // ... sort by severity, drop duplicates, summarize the top risks
> issues;
> ```

### 对抗性验证

两遍模式。第一步产生结果。第二遍将每个发现发送给独立验证者，并且仅保留符合协议的发现。当信心比速度更重要时，这可以减少误报。

```mermaid theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
graph LR
    Items[Items] --> Workers[Workers]
    Workers --> Findings[Findings]
    Findings --> V1[Verifier]
    Findings --> V2[Verifier]
    Findings --> V3[Verifier]
    V1 --> Vote[Majority vote]
    V2 --> Vote
    V3 --> Vote
    Vote --> Confirmed[Confirmed]
```

**使用案例：**误报代价高昂的安全审计、合规性检查以及需要对结果具有高度信心的任何审查。

> [手风琴] 示例：对抗性验证
>
> **您配置的内容**
>
> ```python Google theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="google_genai:gemini-4-hydrogen",
>     subagents=[
>         {
>             "name": "reviewer",
>             "description": "Finds potential security vulnerabilities in code",
>             "system_prompt": "You are a security auditor. Find potential vulnerabilities and report each with file, line, and description.",
>         },
>         {
>             "name": "verifier",
>             "description": "Independently verifies whether a reported vulnerability is real",
>             "system_prompt": "You are a security verification specialist. Given a reported vulnerability, independently verify whether it is exploitable. Be skeptical. Only confirm real issues.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="openai:gpt-6.1-sol",
>     subagents=[
>         {
>             "name": "reviewer",
>             "description": "Finds potential security vulnerabilities in code",
>             "system_prompt": "You are a security auditor. Find potential vulnerabilities and report each with file, line, and description.",
>         },
>         {
>             "name": "verifier",
>             "description": "Independently verifies whether a reported vulnerability is real",
>             "system_prompt": "You are a security verification specialist. Given a reported vulnerability, independently verify whether it is exploitable. Be skeptical. Only confirm real issues.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="anthropic:claude-sonnet-5",
>     subagents=[
>         {
>             "name": "reviewer",
>             "description": "Finds potential security vulnerabilities in code",
>             "system_prompt": "You are a security auditor. Find potential vulnerabilities and report each with file, line, and description.",
>         },
>         {
>             "name": "verifier",
>             "description": "Independently verifies whether a reported vulnerability is real",
>             "system_prompt": "You are a security verification specialist. Given a reported vulnerability, independently verify whether it is exploitable. Be skeptical. Only confirm real issues.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python OpenRouter theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="openrouter:z-ai/glm-5.2",
>     subagents=[
>         {
>             "name": "reviewer",
>             "description": "Finds potential security vulnerabilities in code",
>             "system_prompt": "You are a security auditor. Find potential vulnerabilities and report each with file, line, and description.",
>         },
>         {
>             "name": "verifier",
>             "description": "Independently verifies whether a reported vulnerability is real",
>             "system_prompt": "You are a security verification specialist. Given a reported vulnerability, independently verify whether it is exploitable. Be skeptical. Only confirm real issues.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Fireworks theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="fireworks:accounts/fireworks/models/glm-5p2",
>     subagents=[
>         {
>             "name": "reviewer",
>             "description": "Finds potential security vulnerabilities in code",
>             "system_prompt": "You are a security auditor. Find potential vulnerabilities and report each with file, line, and description.",
>         },
>         {
>             "name": "verifier",
>             "description": "Independently verifies whether a reported vulnerability is real",
>             "system_prompt": "You are a security verification specialist. Given a reported vulnerability, independently verify whether it is exploitable. Be skeptical. Only confirm real issues.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Baseten theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="baseten:zai-org/GLM-5.2",
>     subagents=[
>         {
>             "name": "reviewer",
>             "description": "Finds potential security vulnerabilities in code",
>             "system_prompt": "You are a security auditor. Find potential vulnerabilities and report each with file, line, and description.",
>         },
>         {
>             "name": "verifier",
>             "description": "Independently verifies whether a reported vulnerability is real",
>             "system_prompt": "You are a security verification specialist. Given a reported vulnerability, independently verify whether it is exploitable. Be skeptical. Only confirm real issues.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Ollama theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="ollama:north-mini-code-1.0",
>     subagents=[
>         {
>             "name": "reviewer",
>             "description": "Finds potential security vulnerabilities in code",
>             "system_prompt": "You are a security auditor. Find potential vulnerabilities and report each with file, line, and description.",
>         },
>         {
>             "name": "verifier",
>             "description": "Independently verifies whether a reported vulnerability is real",
>             "system_prompt": "You are a security verification specialist. Given a reported vulnerability, independently verify whether it is exploitable. Be skeptical. Only confirm real issues.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Vercel AI Gateway theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import os
>
> from langchain_openai import ChatOpenAI
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> gateway_model = ChatOpenAI(
>     model="anthropic/claude-sonnet-5",
>     base_url="https://ai-gateway.vercel.sh/v1",
>     api_key=os.environ["AI_GATEWAY_API_KEY"],
> )
>
> agent = create_deep_agent(
>     model=gateway_model,
>     subagents=[
>         {
>             "name": "reviewer",
>             "description": "Finds potential security vulnerabilities in code",
>             "system_prompt": "You are a security auditor. Find potential vulnerabilities and report each with file, line, and description.",
>         },
>         {
>             "name": "verifier",
>             "description": "Independently verifies whether a reported vulnerability is real",
>             "system_prompt": "You are a security verification specialist. Given a reported vulnerability, independently verify whether it is exploitable. Be skeptical. Only confirm real issues.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> **代理人写的内容**
>
> ```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> // Pass 1: audit. Pass 2: verify each finding independently; keep only confirmed.
> const { findings } = await task({
>   description: "Audit the payments module for vulnerabilities.",
>   subagentType: "reviewer",
>   responseSchema: findingsSchema, // -> { findings: [{ id, file, line, description }] }
> });
>
> const verdicts = await Promise.all(
>   findings.map((f) =>
>     task({
>       description: `Verify ${f.file}:${f.line} (${f.description}). Confirm or refute.`,
>       subagentType: "verifier",
>       responseSchema: verdictSchema, // -> { confirmed: boolean }
>     }),
>   ),
> );
>
> const confirmed = findings.filter((_, i) => verdicts[i]?.confirmed);
> // ... report only the confirmed vulnerabilities
> confirmed;
> ```### 生成并过滤

多个子代理针对同一问题生成独立的解决方案。代理在代码中对结果进行比较、评分和过滤，只保留最好的。

```mermaid theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
graph LR
    Prompt[Prompt] --> G1[Generator]
    Prompt --> G2[Generator]
    Prompt --> G3[Generator]
    G1 --> Filter[Filter + rank]
    G2 --> Filter
    G3 --> Filter
    Filter --> Best[Best result]
```

**用例：** 架构提案、重构策略、内容变化以及在提交之前探索多个选项的任何任务会产生更好的结果。

> [accordion] 示例：生成和过滤
>
> **您配置的内容**
>
> ```python Google theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="google_genai:gemini-4-hydrogen",
>     subagents=[{
>         "name": "architect",
>         "description": "Proposes a database schema design with tradeoff analysis",
>         "system_prompt": "You are a database architect. Propose a schema design for the given requirements. Include tradeoffs, migration considerations, and a clear rationale.",
>     }],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="openai:gpt-6.1-sol",
>     subagents=[{
>         "name": "architect",
>         "description": "Proposes a database schema design with tradeoff analysis",
>         "system_prompt": "You are a database architect. Propose a schema design for the given requirements. Include tradeoffs, migration considerations, and a clear rationale.",
>     }],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="anthropic:claude-sonnet-5",
>     subagents=[{
>         "name": "architect",
>         "description": "Proposes a database schema design with tradeoff analysis",
>         "system_prompt": "You are a database architect. Propose a schema design for the given requirements. Include tradeoffs, migration considerations, and a clear rationale.",
>     }],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python OpenRouter theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="openrouter:z-ai/glm-5.2",
>     subagents=[{
>         "name": "architect",
>         "description": "Proposes a database schema design with tradeoff analysis",
>         "system_prompt": "You are a database architect. Propose a schema design for the given requirements. Include tradeoffs, migration considerations, and a clear rationale.",
>     }],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Fireworks theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="fireworks:accounts/fireworks/models/glm-5p2",
>     subagents=[{
>         "name": "architect",
>         "description": "Proposes a database schema design with tradeoff analysis",
>         "system_prompt": "You are a database architect. Propose a schema design for the given requirements. Include tradeoffs, migration considerations, and a clear rationale.",
>     }],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Baseten theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="baseten:zai-org/GLM-5.2",
>     subagents=[{
>         "name": "architect",
>         "description": "Proposes a database schema design with tradeoff analysis",
>         "system_prompt": "You are a database architect. Propose a schema design for the given requirements. Include tradeoffs, migration considerations, and a clear rationale.",
>     }],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Ollama theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="ollama:north-mini-code-1.0",
>     subagents=[{
>         "name": "architect",
>         "description": "Proposes a database schema design with tradeoff analysis",
>         "system_prompt": "You are a database architect. Propose a schema design for the given requirements. Include tradeoffs, migration considerations, and a clear rationale.",
>     }],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Vercel AI Gateway theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import os
>
> from langchain_openai import ChatOpenAI
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> gateway_model = ChatOpenAI(
>     model="anthropic/claude-sonnet-5",
>     base_url="https://ai-gateway.vercel.sh/v1",
>     api_key=os.environ["AI_GATEWAY_API_KEY"],
> )
>
> agent = create_deep_agent(
>     model=gateway_model,
>     subagents=[{
>         "name": "architect",
>         "description": "Proposes a database schema design with tradeoff analysis",
>         "system_prompt": "You are a database architect. Propose a schema design for the given requirements. Include tradeoffs, migration considerations, and a clear rationale.",
>     }],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> **代理人写的内容**
>
> ```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> // Generate independent proposals in parallel, then score and keep the best.
> const proposals = await Promise.all(
>   [1, 2, 3].map((n) =>
>     task({
>       description: `Approach ${n}: redesign the orders schema, with tradeoffs.`,
>       subagentType: "architect",
>       responseSchema: designSchema, // -> { design, tradeoffs }
>     }),
>   ),
> );
>
> // ... score each proposal against the requirements
> const best = proposals.sort((a, b) => score(b) - score(a))[0];
> best;
> ```

### 锦标赛

裁判副代理人将对各种变化进行正面比较，获胜者将通过淘汰赛晋级。

```mermaid theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
graph LR
    A1[Attempt] --> J1{Judge}
    A2[Attempt] --> J1
    A3[Attempt] --> J2{Judge}
    A4[Attempt] --> J2
    J1 --> JF{Final}
    J2 --> JF
    JF --> Winner[Winner]
```

**用例：** 根据主观标准、风格选择、竞争实现之间的选择进行优化。

> [手风琴] 示例：锦标赛
>
> **您配置的内容**
>
> ```python Google theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="google_genai:gemini-4-hydrogen",
>     subagents=[
>         {
>             "name": "writer",
>             "description": "Rewrites a function with a focus on readability and clarity",
>             "system_prompt": "You are an expert programmer focused on clean code. Rewrite the given function to maximize readability. Explain your choices.",
>         },
>         {
>             "name": "judge",
>             "description": "Compares two code implementations and picks the more readable one",
>             "system_prompt": "You are a code quality judge. Compare two implementations and pick the more readable one. Justify your choice with specific criteria.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="openai:gpt-6.1-sol",
>     subagents=[
>         {
>             "name": "writer",
>             "description": "Rewrites a function with a focus on readability and clarity",
>             "system_prompt": "You are an expert programmer focused on clean code. Rewrite the given function to maximize readability. Explain your choices.",
>         },
>         {
>             "name": "judge",
>             "description": "Compares two code implementations and picks the more readable one",
>             "system_prompt": "You are a code quality judge. Compare two implementations and pick the more readable one. Justify your choice with specific criteria.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="anthropic:claude-sonnet-5",
>     subagents=[
>         {
>             "name": "writer",
>             "description": "Rewrites a function with a focus on readability and clarity",
>             "system_prompt": "You are an expert programmer focused on clean code. Rewrite the given function to maximize readability. Explain your choices.",
>         },
>         {
>             "name": "judge",
>             "description": "Compares two code implementations and picks the more readable one",
>             "system_prompt": "You are a code quality judge. Compare two implementations and pick the more readable one. Justify your choice with specific criteria.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python OpenRouter theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="openrouter:z-ai/glm-5.2",
>     subagents=[
>         {
>             "name": "writer",
>             "description": "Rewrites a function with a focus on readability and clarity",
>             "system_prompt": "You are an expert programmer focused on clean code. Rewrite the given function to maximize readability. Explain your choices.",
>         },
>         {
>             "name": "judge",
>             "description": "Compares two code implementations and picks the more readable one",
>             "system_prompt": "You are a code quality judge. Compare two implementations and pick the more readable one. Justify your choice with specific criteria.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Fireworks theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="fireworks:accounts/fireworks/models/glm-5p2",
>     subagents=[
>         {
>             "name": "writer",
>             "description": "Rewrites a function with a focus on readability and clarity",
>             "system_prompt": "You are an expert programmer focused on clean code. Rewrite the given function to maximize readability. Explain your choices.",
>         },
>         {
>             "name": "judge",
>             "description": "Compares two code implementations and picks the more readable one",
>             "system_prompt": "You are a code quality judge. Compare two implementations and pick the more readable one. Justify your choice with specific criteria.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Baseten theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="baseten:zai-org/GLM-5.2",
>     subagents=[
>         {
>             "name": "writer",
>             "description": "Rewrites a function with a focus on readability and clarity",
>             "system_prompt": "You are an expert programmer focused on clean code. Rewrite the given function to maximize readability. Explain your choices.",
>         },
>         {
>             "name": "judge",
>             "description": "Compares two code implementations and picks the more readable one",
>             "system_prompt": "You are a code quality judge. Compare two implementations and pick the more readable one. Justify your choice with specific criteria.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Ollama theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="ollama:north-mini-code-1.0",
>     subagents=[
>         {
>             "name": "writer",
>             "description": "Rewrites a function with a focus on readability and clarity",
>             "system_prompt": "You are an expert programmer focused on clean code. Rewrite the given function to maximize readability. Explain your choices.",
>         },
>         {
>             "name": "judge",
>             "description": "Compares two code implementations and picks the more readable one",
>             "system_prompt": "You are a code quality judge. Compare two implementations and pick the more readable one. Justify your choice with specific criteria.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Vercel AI Gateway theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import os
>
> from langchain_openai import ChatOpenAI
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> gateway_model = ChatOpenAI(
>     model="anthropic/claude-sonnet-5",
>     base_url="https://ai-gateway.vercel.sh/v1",
>     api_key=os.environ["AI_GATEWAY_API_KEY"],
> )
>
> agent = create_deep_agent(
>     model=gateway_model,
>     subagents=[
>         {
>             "name": "writer",
>             "description": "Rewrites a function with a focus on readability and clarity",
>             "system_prompt": "You are an expert programmer focused on clean code. Rewrite the given function to maximize readability. Explain your choices.",
>         },
>         {
>             "name": "judge",
>             "description": "Compares two code implementations and picks the more readable one",
>             "system_prompt": "You are a code quality judge. Compare two implementations and pick the more readable one. Justify your choice with specific criteria.",
>         },
>     ],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> **代理人写的内容**
>
> ```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> // Generate variants, then judge pairwise until a single winner remains.
> let bracket = await Promise.all(
>   [1, 2, 3, 4, 5].map((n) =>
>     task({ description: `Rewrite processOrder for readability (variant ${n}).`, subagentType: "writer" }),
>   ),
> );
>
> while (bracket.length > 1) {
>   const winners = [];
>   for (let i = 0; i < bracket.length; i += 2) {
>     if (bracket[i + 1] === undefined) { winners.push(bracket[i]); break; }
>     const { winner } = await task({
>       description: `Pick the more readable:\n\nA:\n${bracket[i]}\n\nB:\n${bracket[i + 1]}`,
>       subagentType: "judge",
>       responseSchema: pickSchema, // -> { winner: "A" | "B" }
>     });
>     winners.push(winner === "A" ? bracket[i] : bracket[i + 1]);
>   }
>   bracket = winners;
> }
> bracket[0]; // the winning rewrite
> ```

### 循环直到完成

该代理运行一个发现循环，对已发现的内容进行重复数据删除，直到没有新结果出现。当预先不知道工作范围时很有用。

```mermaid theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
graph LR
    Agent[Agent] --> Check{New findings?}
    Check --> |yes| Agent
    Check --> |no| Done[Done]
```**用例：** 详尽的搜索、死代码检测、依赖性审计、任何您想要完整性而不是固定数量结果的扫描。

> [accordion] 示例：循环直到完成
>
> **您配置的内容**
>
> ```python Google theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="google_genai:gemini-4-hydrogen",
>     subagents=[{
>         "name": "analyzer",
>         "description": "Analyzes code for unused exports, functions, and dead code paths",
>         "system_prompt": "You are a code analyst specializing in dead code detection. Find unused exports, unreachable functions, and orphaned modules. Report each with file path and evidence.",
>     }],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="openai:gpt-6.1-sol",
>     subagents=[{
>         "name": "analyzer",
>         "description": "Analyzes code for unused exports, functions, and dead code paths",
>         "system_prompt": "You are a code analyst specializing in dead code detection. Find unused exports, unreachable functions, and orphaned modules. Report each with file path and evidence.",
>     }],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="anthropic:claude-sonnet-5",
>     subagents=[{
>         "name": "analyzer",
>         "description": "Analyzes code for unused exports, functions, and dead code paths",
>         "system_prompt": "You are a code analyst specializing in dead code detection. Find unused exports, unreachable functions, and orphaned modules. Report each with file path and evidence.",
>     }],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python OpenRouter theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="openrouter:z-ai/glm-5.2",
>     subagents=[{
>         "name": "analyzer",
>         "description": "Analyzes code for unused exports, functions, and dead code paths",
>         "system_prompt": "You are a code analyst specializing in dead code detection. Find unused exports, unreachable functions, and orphaned modules. Report each with file path and evidence.",
>     }],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Fireworks theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="fireworks:accounts/fireworks/models/glm-5p2",
>     subagents=[{
>         "name": "analyzer",
>         "description": "Analyzes code for unused exports, functions, and dead code paths",
>         "system_prompt": "You are a code analyst specializing in dead code detection. Find unused exports, unreachable functions, and orphaned modules. Report each with file path and evidence.",
>     }],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Baseten theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="baseten:zai-org/GLM-5.2",
>     subagents=[{
>         "name": "analyzer",
>         "description": "Analyzes code for unused exports, functions, and dead code paths",
>         "system_prompt": "You are a code analyst specializing in dead code detection. Find unused exports, unreachable functions, and orphaned modules. Report each with file path and evidence.",
>     }],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Ollama theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> agent = create_deep_agent(
>     model="ollama:north-mini-code-1.0",
>     subagents=[{
>         "name": "analyzer",
>         "description": "Analyzes code for unused exports, functions, and dead code paths",
>         "system_prompt": "You are a code analyst specializing in dead code detection. Find unused exports, unreachable functions, and orphaned modules. Report each with file path and evidence.",
>     }],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> ```python Vercel AI Gateway theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import os
>
> from langchain_openai import ChatOpenAI
> from deepagents import create_deep_agent
> from langchain_quickjs import CodeInterpreterMiddleware
>
> gateway_model = ChatOpenAI(
>     model="anthropic/claude-sonnet-5",
>     base_url="https://ai-gateway.vercel.sh/v1",
>     api_key=os.environ["AI_GATEWAY_API_KEY"],
> )
>
> agent = create_deep_agent(
>     model=gateway_model,
>     subagents=[{
>         "name": "analyzer",
>         "description": "Analyzes code for unused exports, functions, and dead code paths",
>         "system_prompt": "You are a code analyst specializing in dead code detection. Find unused exports, unreachable functions, and orphaned modules. Report each with file path and evidence.",
>     }],
>     middleware=[CodeInterpreterMiddleware()],
> )
> ```
>
> **代理人写的内容**
>
> ```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> // Keep dispatching rounds, deduping against what's found, until a round adds nothing.
> const seen = new Set();
> const found = [];
>
> while (true) {
>   const { items } = await task({
>     description: `Find dead code. Already found: ${[...seen].join(", ") || "(none)"}.`,
>     subagentType: "analyzer",
>     responseSchema: itemsSchema, // -> { items: [{ id, file }] }
>   });
>   const fresh = items.filter((i) => !seen.has(i.id));
>   if (fresh.length === 0) break; // converged: nothing new
>   for (const i of fresh) { seen.add(i.id); found.push(i); }
> }
> found;
> ```

> [!警告]
>
> `task()` 从已经运行的 `eval` 调用内部调度。它不经过正常的工具调用路径，因此每次调度时不会强制执行父代理上的 `interrupt_on` 批准工作流。如果您在子代理编排运行之前需要批准，请控制`eval`工具本身。

## 禁用动态子代理

只要代理有子代理，子代理调度就会默认打开。如果您希望子代理仅通过正常的 `task` 工具路径可用，请禁用它。对于其他中间件选项，请参阅解释器页面上的[Configuration](/oss/python/deepagents/interpreters#configuration)。

```python Google theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import create_deep_agent
from langchain_quickjs import CodeInterpreterMiddleware

agent = create_deep_agent(
    model="google_genai:gemini-4-hydrogen",
    subagents=[{"name": "reviewer", "description": "Reviews code", "system_prompt": "Review code."}],
    middleware=[CodeInterpreterMiddleware(subagents=False)],
)
```

```python OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import create_deep_agent
from langchain_quickjs import CodeInterpreterMiddleware

agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    subagents=[{"name": "reviewer", "description": "Reviews code", "system_prompt": "Review code."}],
    middleware=[CodeInterpreterMiddleware(subagents=False)],
)
```

```python Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import create_deep_agent
from langchain_quickjs import CodeInterpreterMiddleware

agent = create_deep_agent(
    model="anthropic:claude-sonnet-5",
    subagents=[{"name": "reviewer", "description": "Reviews code", "system_prompt": "Review code."}],
    middleware=[CodeInterpreterMiddleware(subagents=False)],
)
```

```python OpenRouter theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import create_deep_agent
from langchain_quickjs import CodeInterpreterMiddleware

agent = create_deep_agent(
    model="openrouter:z-ai/glm-5.2",
    subagents=[{"name": "reviewer", "description": "Reviews code", "system_prompt": "Review code."}],
    middleware=[CodeInterpreterMiddleware(subagents=False)],
)
```

```python Fireworks theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import create_deep_agent
from langchain_quickjs import CodeInterpreterMiddleware

agent = create_deep_agent(
    model="fireworks:accounts/fireworks/models/glm-5p2",
    subagents=[{"name": "reviewer", "description": "Reviews code", "system_prompt": "Review code."}],
    middleware=[CodeInterpreterMiddleware(subagents=False)],
)
```

```python Baseten theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import create_deep_agent
from langchain_quickjs import CodeInterpreterMiddleware

agent = create_deep_agent(
    model="baseten:zai-org/GLM-5.2",
    subagents=[{"name": "reviewer", "description": "Reviews code", "system_prompt": "Review code."}],
    middleware=[CodeInterpreterMiddleware(subagents=False)],
)
```

```python Ollama theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import create_deep_agent
from langchain_quickjs import CodeInterpreterMiddleware

agent = create_deep_agent(
    model="ollama:north-mini-code-1.0",
    subagents=[{"name": "reviewer", "description": "Reviews code", "system_prompt": "Review code."}],
    middleware=[CodeInterpreterMiddleware(subagents=False)],
)
```

```python Vercel AI Gateway theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import os

from langchain_openai import ChatOpenAI
from deepagents import create_deep_agent
from langchain_quickjs import CodeInterpreterMiddleware

gateway_model = ChatOpenAI(
    model="anthropic/claude-sonnet-5",
    base_url="https://ai-gateway.vercel.sh/v1",
    api_key=os.environ["AI_GATEWAY_API_KEY"],
)

agent = create_deep_agent(
    model=gateway_model,
    subagents=[{"name": "reviewer", "description": "Reviews code", "system_prompt": "Review code."}],
    middleware=[CodeInterpreterMiddleware(subagents=False)],
)
```

## 另请参阅* [Interpreters](/oss/python/deepagents/interpreters)：QuickJS 设置、编程工具调用、持久性、安全性和中间件配置
* [Subagents](/oss/python/deepagents/subagents)：配置子代理名称、描述和系统提示
* [Streaming](/oss/python/deepagents/streaming)：从协调器和委托子代理流式传输更新

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/deepagents/dynamic-subagents.mdx) 或[file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。