<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Going to production | https://docs.langchain.com/oss/python/deepagents/going-to-production -->

# 进入生产阶段

使用持久内存、沙箱、弹性中间件和部署选项将深度代理投入生产

本指南涵盖了使用 SDK 将深度代理从本地原型转移到生产部署的注意事项。要运行生产代理而无需管理基础设施，请从 [LangSmith Managed Agents](/langsmith/python/managed-agents-overview) 或 [migrate to Managed Agents](/langsmith/python/managed-agents-migrate) 开始。本页的其余部分将介绍当您自己托管代理或运行自定义 [Agent Server](/langsmith/agent-server) 时，确定内存范围、配置执行环境、添加护栏以及连接前端。

## 概述

代理使用内存及其执行环境中的信息来完成任务。
在生产中，有一些原语决定如何共享和访问信息：

* **线程**：单个对话。默认情况下，消息历史记录和临时文件的范围仅限于线程，并且不会保留。
* **用户**：与您的代理交互的人。内存和文件可以是用户私有的，也可以在用户之间共享。身份和授权来自您的[auth layer](/langsmith/auth)。
* **Assistant**：配置好的代理实例。内存和文件可以与一名助手绑定，也可以在所有助手之间共享。

此页面涵盖：* **[LangSmith Agent Server](#langsmith-deployments)**：LangSmith 托管代理（推荐），或具有 auth、webhooks 和 cron 的自定义代理服务器
* **[Production considerations](#production-considerations)**：调用、多租户、身份验证、凭证、异步和持久性
* **[Memory](#memory)**：跨对话保留信息
* **[Execution environment](#execution-environment)**：文件存储和代码执行
* **[Guardrails](#guardrails)**：权限和数据隐私
* **[Frontend](#frontend)**：将您的 UI 连接到已部署的代理

## LangSmith 代理服务器

![LangSmith Managed Agents packages your agent configuration, tools, and runtime settings for LangSmith](https://mintcdn.com/langchain-5e9cc07a/9oyV6nbtSbBRfaE1/oss/images/deepagents/production/deepagents-deploy-config.png?fit=max\&auto=format\&n=9oyV6nbtSbBRfaE1\&q=85\&s=5c3f2961994afe5fe67a2f5c9e9ba7ac)

将深度代理投入生产的建议路径是[LangSmith Managed Agents](/langsmith/python/managed-agents-overview)，您可以在 Studio 或代码中构建代理，同时LangSmith 运行工具和运行时。托管代理在 [LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/python/managed-agents-deploy#select-a-self-hosted-instance) 上公开 [beta](/langsmith/release-stages)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。它运行相同的 Deep Agents 工具，但您将代理编写为文件项目并为托管运行时声明它，而不是自己编译它。参见[Relationship to Deep Agents](/langsmith/python/managed-agents-overview#relationship-to-deep-agents)。对于需要自定义应用代码、自定义路由、高级身份验证的团队，可以直接配置[LangSmith Agent Server](/langsmith/agent-server)。任一路径都会提供您的代理所需的基础设施：[threads](/langsmith/use-threads)、[runs](/langsmith/runs)、存储和检查点，因此您不必自己设置这些。自定义代理服务器还为您提供开箱即用的[authentication](/langsmith/auth)、[webhooks](/langsmith/use-webhooks)、[cron jobs](/langsmith/cron-jobs)和[observability](/langsmith/observability)，并且可以通过[MCP](/langsmith/server-mcp)或[A2A](/langsmith/server-a2a)公开您的代理。

> [!提示]
>
> LangSmith 云部署会自动将跟踪发送到以您的部署命名的项目。打开 [LangSmith](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=oss-deepagents-going-to-production) 调试运行并监控使用情况。对于混合或自托管设置，请参阅[LangSmith tracing](/langsmith/data-plane#langsmith-tracing)。我们建议您还设置 [LangSmith Engine](/langsmith/engine)，它可以监视您的痕迹、检测问题并提出修复建议。

除非另有说明，本页面上的所有代码片段均使用以下`langgraph.json`：

```json langgraph.json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "dependencies": ["."],
  "graphs": {
    "agent": "./agent.py:agent"
  },
  "env": ".env"
}
```

`langgraph.json` 是告诉 LangGraph CLI 和代理服务器如何构建和运行应用程序的配置文件。它位于项目的根部，是本地开发（使用`langgraph dev`）和生产部署所必需的。关键字段是：|领域|描述 |
| - | - |
| `dependencies` |要安装的软件包。 `["."]` 将当前目录安装为包（从 `requirements.txt`、`pyproject.toml` 或 `package.json` 读取）。 |
| `graphs` |将图形 ID 映射到其代码位置。每个条目都是 `"<id>": "./<file>:<variable>"`，其中 `<id>` 是用于通过 API 调用图形的名称，`<variable>` 是从 `<file>` 导出的已编译图形或构造函数。 |
| `env` |带有环境变量（API 密钥、秘密）的 `.env` 文件的路径。这些在构建时设置并在运行时可用。 |

有关完整的配置选项集（自定义 Docker 步骤、存储索引、身份验证处理程序等），请参阅 [application structure](/oss/python/langgraph/application-structure)。

## 生产注意事项

### 调用代理

在生产中，每次调用都应携带两个运行级别参数：

* **`thread_id`**（通过`config={"configurable": {"thread_id": ...}}`传递）：对话的稳定标识符。 [checkpointer](#durability) 使用它来保存和恢复消息历史记录，因此后续轮流继续相同的对话。生成新的`thread_id`以开始新的对话。
* **`context`**：工具和中间件在调用时读取的每次运行数据，例如 `user_id`、API 密钥、功能标志或会话元数据。使用`context_schema`定义形状并通过`runtime.context`访问它。参见[Runtime context](/oss/python/deepagents/context-engineering#runtime-context)。两者是独立的并且几乎总是一起通过：

```python Google theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from dataclasses import dataclass

from deepagents import create_deep_agent
from langchain_core.utils.uuid import uuid7


@dataclass
class Context:
    user_id: str


agent = create_deep_agent(
    model="google_genai:gemini-4-hydrogen",
    context_schema=Context,
)

# Start a conversation
config = {"configurable": {"thread_id": str(uuid7())}}
agent.invoke(
    {"messages": [{"role": "user", "content": "Plan a 3-day trip to Tokyo"}]},
    config=config,
    context=Context(user_id="user-123"),
)

# Follow-up on the same conversation: reuse the same thread_id
agent.invoke(
    {"messages": [{"role": "user", "content": "Make it 5 days instead"}]},
    config=config,
    context=Context(user_id="user-123"),
)
```

```python OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from dataclasses import dataclass

from deepagents import create_deep_agent
from langchain_core.utils.uuid import uuid7


@dataclass
class Context:
    user_id: str


agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    context_schema=Context,
)

# Start a conversation
config = {"configurable": {"thread_id": str(uuid7())}}
agent.invoke(
    {"messages": [{"role": "user", "content": "Plan a 3-day trip to Tokyo"}]},
    config=config,
    context=Context(user_id="user-123"),
)

# Follow-up on the same conversation: reuse the same thread_id
agent.invoke(
    {"messages": [{"role": "user", "content": "Make it 5 days instead"}]},
    config=config,
    context=Context(user_id="user-123"),
)
```

```python Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from dataclasses import dataclass

from deepagents import create_deep_agent
from langchain_core.utils.uuid import uuid7


@dataclass
class Context:
    user_id: str


agent = create_deep_agent(
    model="anthropic:claude-sonnet-5",
    context_schema=Context,
)

# Start a conversation
config = {"configurable": {"thread_id": str(uuid7())}}
agent.invoke(
    {"messages": [{"role": "user", "content": "Plan a 3-day trip to Tokyo"}]},
    config=config,
    context=Context(user_id="user-123"),
)

# Follow-up on the same conversation: reuse the same thread_id
agent.invoke(
    {"messages": [{"role": "user", "content": "Make it 5 days instead"}]},
    config=config,
    context=Context(user_id="user-123"),
)
```

```python OpenRouter theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from dataclasses import dataclass

from deepagents import create_deep_agent
from langchain_core.utils.uuid import uuid7


@dataclass
class Context:
    user_id: str


agent = create_deep_agent(
    model="openrouter:z-ai/glm-5.2",
    context_schema=Context,
)

# Start a conversation
config = {"configurable": {"thread_id": str(uuid7())}}
agent.invoke(
    {"messages": [{"role": "user", "content": "Plan a 3-day trip to Tokyo"}]},
    config=config,
    context=Context(user_id="user-123"),
)

# Follow-up on the same conversation: reuse the same thread_id
agent.invoke(
    {"messages": [{"role": "user", "content": "Make it 5 days instead"}]},
    config=config,
    context=Context(user_id="user-123"),
)
```

```python Fireworks theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from dataclasses import dataclass

from deepagents import create_deep_agent
from langchain_core.utils.uuid import uuid7


@dataclass
class Context:
    user_id: str


agent = create_deep_agent(
    model="fireworks:accounts/fireworks/models/glm-5p2",
    context_schema=Context,
)

# Start a conversation
config = {"configurable": {"thread_id": str(uuid7())}}
agent.invoke(
    {"messages": [{"role": "user", "content": "Plan a 3-day trip to Tokyo"}]},
    config=config,
    context=Context(user_id="user-123"),
)

# Follow-up on the same conversation: reuse the same thread_id
agent.invoke(
    {"messages": [{"role": "user", "content": "Make it 5 days instead"}]},
    config=config,
    context=Context(user_id="user-123"),
)
```

```python Baseten theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from dataclasses import dataclass

from deepagents import create_deep_agent
from langchain_core.utils.uuid import uuid7


@dataclass
class Context:
    user_id: str


agent = create_deep_agent(
    model="baseten:zai-org/GLM-5.2",
    context_schema=Context,
)

# Start a conversation
config = {"configurable": {"thread_id": str(uuid7())}}
agent.invoke(
    {"messages": [{"role": "user", "content": "Plan a 3-day trip to Tokyo"}]},
    config=config,
    context=Context(user_id="user-123"),
)

# Follow-up on the same conversation: reuse the same thread_id
agent.invoke(
    {"messages": [{"role": "user", "content": "Make it 5 days instead"}]},
    config=config,
    context=Context(user_id="user-123"),
)
```

```python Ollama theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from dataclasses import dataclass

from deepagents import create_deep_agent
from langchain_core.utils.uuid import uuid7


@dataclass
class Context:
    user_id: str


agent = create_deep_agent(
    model="ollama:north-mini-code-1.0",
    context_schema=Context,
)

# Start a conversation
config = {"configurable": {"thread_id": str(uuid7())}}
agent.invoke(
    {"messages": [{"role": "user", "content": "Plan a 3-day trip to Tokyo"}]},
    config=config,
    context=Context(user_id="user-123"),
)

# Follow-up on the same conversation: reuse the same thread_id
agent.invoke(
    {"messages": [{"role": "user", "content": "Make it 5 days instead"}]},
    config=config,
    context=Context(user_id="user-123"),
)
```

```python Vercel AI Gateway theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import os

from langchain_openai import ChatOpenAI
from dataclasses import dataclass

from deepagents import create_deep_agent
from langchain_core.utils.uuid import uuid7

gateway_model = ChatOpenAI(
    model="anthropic/claude-sonnet-5",
    base_url="https://ai-gateway.vercel.sh/v1",
    api_key=os.environ["AI_GATEWAY_API_KEY"],
)


@dataclass
class Context:
    user_id: str


agent = create_deep_agent(
    model=gateway_model,
    context_schema=Context,
)

# Start a conversation
config = {"configurable": {"thread_id": str(uuid7())}}
agent.invoke(
    {"messages": [{"role": "user", "content": "Plan a 3-day trip to Tokyo"}]},
    config=config,
    context=Context(user_id="user-123"),
)

# Follow-up on the same conversation: reuse the same thread_id
agent.invoke(
    {"messages": [{"role": "user", "content": "Make it 5 days instead"}]},
    config=config,
    context=Context(user_id="user-123"),
)
```

> [卡][View example trace](https://smith.langchain.com/public/f195c465-cef4-4af7-a382-38b036bf4f07/r)
>
> 为此示例打开公共 LangSmith 运行。

使用 LangGraph SDK 进行部署时，SDK 会为您管理线程，并将返回的 `thread_id` 传递给每次运行：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langgraph_sdk import get_client

client = get_client(url="<DEPLOYMENT_URL>", api_key="<LANGSMITH_API_KEY>")

thread = await client.threads.create()
async for chunk in client.runs.stream(
    thread["thread_id"],  # [!code highlight]
    "agent",
    input={"messages": [{"role": "user", "content": "Plan a 3-day trip to Tokyo"}]},
    context={"user_id": "user-123"},  # [!code highlight]
    stream_mode="updates",
):
    print(chunk.data)
```

> [!提示]
>
> `thread_id` 确定*对话*的范围（消息历史记录、检查点）。 `context` 携带您的工具和中间件读取的*每次运行*数据。它们是独立的：更改一个不会影响另一个，您可以通过其中一个或两个。

### 多租户

当您的代理为多个用户提供服务时，您需要处理三个问题：验证每个用户的身份、控制他们可以访问的内容以及管理代理用于代表他们执行操作的凭据。

![Three authentication layers compose: end-user auth, agent-acting-as-user auth, and team RBAC](https://mintcdn.com/langchain-5e9cc07a/9oyV6nbtSbBRfaE1/oss/images/deepagents/production/auth-layers.png?fit=max\&auto=format\&n=9oyV6nbtSbBRfaE1\&q=85\&s=11137d8bae74093c459416fd3e541d68)

#### 用户身份和访问控制

[LangSmith Agent Server](/langsmith/agent-server) 支持[custom authentication](/langsmith/custom-auth) 建立用户身份，并支持[authorization handlers](/langsmith/auth) 控制对线程、助手和存储命名空间等资源的访问。授权处理程序在身份验证成功后运行，并且可以：

* 使用所有权元数据标记资源（例如，`owner: user_id`）
* 返回过滤器，以便用户只能看到自己的资源
* 使用 HTTP 403 拒绝未经授权的操作有关分步教程，请参阅[Make conversations private](/langsmith/resource-auth)。如需演练，请观看 [custom auth video](https://www.youtube.com/watch?v=DkNqgCz8cjE)。

您[scope memory](#scoping)和[execution environments](#execution-environment)如何确定用户之间共享哪些数据。有关详细信息，请参阅以下部分。

#### 基于角色的访问控制

LangSmith 的 [role-based access control (RBAC)](/langsmith/rbac) 控制工作区中的哪些成员可以部署、配置和监控代理。这与上面的最终用户授权是分开的。

|角色 |访问 |
| - | - |
|工作区管理员 |设置、会员管理等全部权限 |
|工作区编辑器 |创建和修改资源，但无法删除运行或管理成员 |
|工作区查看器 |只读访问 |

企业计划提供具有精细权限的自定义角色。完整的权限模型请参见[RBAC reference](/langsmith/rbac)。

#### 最终用户凭证

当您的代理需要代表用户调用外部 API（例如，读取其 GitHub 存储库、发送 Slack 消息、查询其数据仓库）时，您需要一种方法将用户的凭据传递给代理而不对其进行硬编码。**通过工具网关进行 OAuth。** 当您通过 [Tool Gateway](/langsmith/tool-gateway) 路由代理的 MCP 工具调用时，每个调用都可以使用用户连接的帐户以最终用户身份运行。工具网关将每个用户的凭据存储在LangSmith中并将其附加到调用中。用户第一次调用尚未连接的服务器时，该调用将返回登录链接而不是运行。将链接传递给用户，然后在连接后重试呼叫。参见[Call as your end users](/langsmith/tool-gateway-identity#call-as-your-end-users)。

**沙箱的凭据注入。** 如果您的代理在调用外部 API 的 [sandbox](#sandboxes) 内运行代码，则 [sandbox auth proxy](/langsmith/sandbox-auth-proxy) 可以自动将凭据注入出站请求中，因此沙箱代码永远不会接收原始 API 密钥。有关设置详细信息，请参阅[Managing secrets](#managing-secrets)。

**工作区机密。** 对于所有用户共享的 API 密钥（例如您组织的 LLM 提供商密钥、搜索 API 密钥），请将它们存储为 [workspace secrets](/langsmith/workspace-secrets) 中的 LangSmith。详情请参阅[Managing secrets](#managing-secrets)。

### 异步

基于 LLM 的应用程序严重依赖 I/O：调用语言模型、数据库和外部服务。异步编程允许这些操作并发运行而不是阻塞，从而提高吞吐量和响应能力。> [!注意]
>
> LangChain 遵循为异步方法名称添加前缀 `a` 的约定（例如，`ainvoke`、`abefore_agent`、`astream`）。同步和异步变体位于同一类或命名空间中。

为生产而构建时：

* **创建异步工具。** LangChain 在单独的线程中运行同步工具以避免阻塞，但本机异步完全避免了线程开销。
* **使用异步中间件方法。** 自定义 [middleware](/oss/python/langchain/middleware/custom) 应实现异步挂钩（例如，`abefore_agent` 而不是 `before_agent`）。
* **使用异步进行外部资源生命周期。** 创建 [sandboxes](#sandboxes) 或连接到 [MCP servers](/oss/python/langchain/mcp) 涉及网络调用，应等待。这就是为什么 [graph factories](/langsmith/graph-rebuild) 提供这些资源是异步的。

### 耐用性

Deep Agents 在 LangGraph 上运行，提供开箱即用的持久执行。 [persistence](/oss/python/langgraph/persistence) 层检查每个步骤的状态，因此因故障、超时或 [human-in-the-loop](/oss/python/langgraph/interrupts) 暂停而中断的运行将从其最后记录的状态恢复，而无需重新处理先前的步骤。对于产生许多子代理的长时间运行的深度代理来说，这意味着中期运行失败不会丢失已完成的工作。

![Durable execution: when a worker crashes mid-run, another worker picks the run up from the latest checkpoint](https://mintcdn.com/langchain-5e9cc07a/9oyV6nbtSbBRfaE1/oss/images/deepagents/production/durable-execution.png?fit=max\&auto=format\&n=9oyV6nbtSbBRfaE1\&q=85\&s=d3bfd69460769dba142c68c7a20ae43b)

检查点还可以：* **无限期 [interrupts](/oss/python/langgraph/interrupts)。** 人机交互工作流程可以暂停几分钟或几天，然后准确地从中断的地方恢复。
* **[Time travel](/oss/python/langgraph/use-time-travel).** 每个检查点步骤都是一个可以倒回的快照，以便在出现问题时从较早的状态重播。
* **安全处理敏感操作。** 对于涉及付款或其他不可逆转操作的工作流程，检查点提供审计跟踪和恢复点来检查导致操作的确切状态。

> [!提示]
>
> [LangSmith Agent Server](/langsmith/agent-server#persistence) 自动配置持久检查点。如果您是自托管，请参阅 [persistence](/oss/python/langgraph/persistence) 了解设置说明。

## 内存

没有记忆，每一次对话都从头开始。记忆可以让您的代理保留对话中的信息（用户偏好、学到的指令、过去的经验），以便随着时间的推移，它可以个性化其行为。有关内存类型的概述，请参阅[memory concepts guide](/oss/python/concepts/memory)。

![Short-term memory is scoped to a single thread via checkpoints; long-term memory persists across threads via the store](https://mintcdn.com/langchain-5e9cc07a/9oyV6nbtSbBRfaE1/oss/images/deepagents/production/memory.png?fit=max\&auto=format\&n=9oyV6nbtSbBRfaE1\&q=85\&s=3ec585271dcd8d62e0207d79d68c296b)

### 范围界定

记忆在对话中总是持久的。主要问题是它如何跨越用户和助手的界限。正确的范围取决于谁应该查看和修改数据：|范围 |命名空间 |使用案例 |示例|
| - | - | - | - |
| **用户**（推荐默认）| `(user_id)` |每个用户的偏好和上下文| “我更喜欢简洁的回答”|
| **助理** | `(assistant_id)` |一名助理的共享说明 | “帖子上限为 280 个字符” |
| **全球** | `(org_id)` |所有用户和助理的只读策略 | “永远不要透露内部定价”|

> [!警告]
>
> 共享内存（助理、用户或组织范围）是提示注入的载体。如果一个用户可以写入另一用户的对话读取的内存，则恶意用户可以将指令注入该共享状态。在适当的情况下强制执行只读访问。例如，使组织范围的策略只能通过应用程序代码写入，而不能由代理本身写入。使用 [permissions](/oss/python/deepagents/permissions) 以声明方式拒绝写入共享路径，或使用 [backend policy hooks](/oss/python/deepagents/backends#add-policy-hooks) 进行自定义验证逻辑。

＃＃＃ 配置在Deep Agents中，内存作为文件存储在虚拟文件系统中。默认情况下，文件的范围仅限于单个线程（对话），并且不会跨线程共享。
否则，要跨线程共享内存，请将`/memories/`之类的路径路由到写入LangGraph[Store](/langsmith/custom-store)的[StoreBackend](https://reference.langchain.com/python/deepagents/backends/store/StoreBackend)。使用 [CompositeBackend](https://reference.langchain.com/python/deepagents/backends/composite/CompositeBackend) 为代理提供线程范围的暂存空间和跨线程 [long-term memory](/oss/python/deepagents/memory)。

> [!注意]
>
> 下面显示的 `rt.server_info` 和 `rt.execution_info` 命名空间模式需要 `deepagents>=0.5.0`。

> [选项卡] 用户（推荐）
>
> `user_id` 的命名空间。每个用户都有自己的私人内存。这是推荐的默认设置，因为大多数应用程序都部署一个助手。
>
> ```python agent.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from deepagents.backends import CompositeBackend, StateBackend, StoreBackend
>
> agent = create_deep_agent(
>     model="google_genai:gemini-4-hydrogen",
>     backend=CompositeBackend(
>         default=StateBackend(),
>         routes={
>             "/memories/": StoreBackend(
>                 namespace=lambda rt: (
>                     rt.server_info.assistant_id,  # [!code highlight]
>                     rt.server_info.user.identity,  # [!code highlight]
>                 ),
>             ),
>         },
>     ),
>     system_prompt="""You have persistent memory at /memories/.
>
>     Read /memories/instructions.txt at the start of each conversation for
>     accumulated knowledge and preferences. When you learn something that
>     should persist, update that file.""",
> )
> ```

> [选项卡] 助手
>
> `assistant_id` 的命名空间。内存在同一助手的所有用户之间共享，因此任何用户都可以读取或更新它。将此用于共享指示或知识，适用于使用给定助手的每个人（例如，“始终以正式语气回复”）。
>
> ```python agent.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from deepagents.backends import CompositeBackend, StateBackend, StoreBackend
>
> agent = create_deep_agent(
>     model="google_genai:gemini-4-hydrogen",
>     backend=CompositeBackend(
>         default=StateBackend(),
>         routes={
>             "/memories/": StoreBackend(
>                 namespace=lambda rt: (
>                     rt.server_info.assistant_id,  # [!code highlight]
>                 ),
>             ),
>         },
>     ),
> )
> ```

> [选项卡] 用户
>
> 单独命名空间`user_id`。记忆在所有助手中都跟随用户。将此用于全局用户配置文件（名称、时区、通信首选项），无论用户与哪个助手交谈，该配置文件都应适用。
>
> ```python agent.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from deepagents.backends import CompositeBackend, StateBackend, StoreBackend
>
> agent = create_deep_agent(
>     model="google_genai:gemini-4-hydrogen",
>     backend=CompositeBackend(
>         default=StateBackend(),
>         routes={
>             "/memories/": StoreBackend(
>                 namespace=lambda rt: (rt.server_info.user.identity,),  # [!code highlight]
>             ),
>         },
>     ),
> )
> ```> [选项卡] 组织
>
> `org_id` 的命名空间。内存在所有用户和所有助手之间共享。通常用于组织范围内的策略（合规性规则、品牌指南），这些策略对于代理来说应该是只读的。写访问应仅限于应用程序代码，以防止提示注入。
>
> ```python agent.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from deepagents.backends import CompositeBackend, StateBackend, StoreBackend
>
> agent = create_deep_agent(
>     model="google_genai:gemini-4-hydrogen",
>     backend=CompositeBackend(
>         default=StateBackend(),
>         routes={
>             "/memories/": StoreBackend(
>                 namespace=lambda rt: (rt.context.org_id,),
>             ),
>         },
>     ),
> )
> ```

您还可以使用 [Store API](/langsmith/custom-store) 从应用程序代码中读取和写入商店。有关示例，请参阅[Advanced usage](/oss/python/deepagents/memory#advanced-usage)。

有关完整的命名空间工厂 API，请参阅[namespace factories](/oss/python/deepagents/backends#namespace-factories)。对于自我改进指令和知识库等记忆模式，请参阅[long-term memory](/oss/python/deepagents/memory)。

## 执行环境

在本地，代理可以在磁盘上读写文件并直接运行 shell 命令。在生产中，您需要考虑隔离和持久性。正确的设置取决于您的代理是否需要执行代码：

* **如果您的代理仅读取和写入文件，文件系统后端就足够了。选择符合您的持久性需求的后端：线程范围的暂存空间、跨线程存储或两者的组合。
* **沙箱** 添加一个隔离容器，其中包含用于运行 shell 命令的 `execute` 工具。如果您的代理需要运行代码、安装软件包或执行文件 I/O 之外的任何操作，请使用沙箱。### 文件系统

根据需要保留的内容选择后端：

* [StateBackend](https://reference.langchain.com/python/deepagents/backends/state/StateBackend)（默认）：线程范围的暂存空间。文件通过检查指针在线程内持续存在，但不会跨线程共享。每一步都有检查点，因此避免写入大文件。

* [StoreBackend](https://reference.langchain.com/python/deepagents/backends/store/StoreBackend)：跨会话的跨线程存储。带有[namespace factory](/oss/python/deepagents/backends#namespace-factories)的瞄准镜。

* [CompositeBackend](https://reference.langchain.com/python/deepagents/backends/composite/CompositeBackend)：将两者混合。默认情况下，线程范围的暂存空间具有针对特定路径（如`/memories/`）的跨线程路由。

* [⟦T75⟧](/oss/python/deepagents/backends#contexthubbackend)：LangSmith Hub 存储库（`owner/name` 或 `name`）中的持久文件。当您需要 LangSmith 原生持久性而不需要配置单独的 LangGraph 存储时，请使用此选项。

有关后端的完整列表以及如何构建自定义后端，请参阅[backends](/oss/python/deepagents/backends)。

> [!警告]
>
> `FilesystemBackend`和`LocalShellBackend`直接访问主机。不要在已部署的代理中使用它们。

### 沙箱

如果您的代理需要运行代码（不仅仅是读写文件），请使用[sandbox](/oss/python/deepagents/sandboxes)。沙箱提供文件系统和用于运行 shell 命令的`execute`工具，所有这些都在一个隔离的容器内。这种隔离还可以保护您的主机：如果代理的代码耗尽内存或崩溃，则只有沙箱受到影响。您的服务器继续运行。

#### 生命周期关键的决定是沙箱的寿命有多长。每次对话都是新的，还是对话共享一个持久的环境？

|范围 |沙箱 ID 存储于 |生命周期 |示例用例 |
| - | - | - | - |
| **线程范围** | [Thread](/langsmith/use-threads) 元数据 |每次对话都是新鲜的，在 TTL 上进行了清理 |每个对话都以干净的方式开始的数据分析机器人 |
| **助理范围** | [Assistant](/langsmith/assistants)配置|在所有对话中共享 |跨对话维护克隆存储库的编码助手 |

> [!注意]
>
> 下面的示例使用异步 [graph factory](/langsmith/graph-rebuild) 而不是静态图，因为沙箱需要 `thread_id` 或 `assistant_id` 来查找或创建正确的沙箱。图工厂没有收到完整的`Runtime`（没有`server_info`或`execution_info`）；相反，接受 `RunnableConfig` 并从 `config["configurable"]` 读取 `thread_id` 和 `assistant_id`。该工厂是异步的，因为沙箱创建是一项 I/O 绑定操作，需要仅在调用时可用的每次运行信息。> [选项卡] 线程范围（最常见）
>
> 每个对话都有自己的沙箱。 [graph factory](/langsmith/graph-rebuild) 从运行配置中读取`thread_id`，因此每个[thread](/langsmith/use-threads) 自动获得自己的隔离环境。命名沙箱查找处理跨运行的重复数据删除。沙箱[TTL](/langsmith/configure-ttl)过期时清理。
>
> ```python agent.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from deepagents.backends.langsmith import LangSmithSandbox
> from langchain_core.runnables import RunnableConfig
> from langsmith.sandbox import SandboxClient
>
> client = SandboxClient()
>
>
> async def agent(config: RunnableConfig):
>     thread_id = config["configurable"]["thread_id"]  # [!code highlight]
>     sandbox_name = f"thread-{thread_id}"
>     existing = [
>         sb
>         for sb in client.list_sandboxes()
>         if getattr(sb, "name", None) == sandbox_name
>     ]
>     if existing:
>         ls_sandbox = existing[0]
>     else:
>         ls_sandbox = client.create_sandbox(
>             name=sandbox_name,
>             idle_ttl_seconds=3600,  # TTL: clean up when idle
>         )
>     return create_deep_agent(
>         model="google_genai:gemini-4-hydrogen",
>         backend=LangSmithSandbox(sandbox=ls_sandbox),
>     )
> ```

> [选项卡] 助理范围
>
> 所有对话共享一个沙箱。 [graph factory](/langsmith/graph-rebuild)从`config["configurable"]`读取[assistant](/langsmith/assistants) ID，因此同一助手上的每个线程都返回到相同的环境。文件、已安装的包和克隆的存储库在对话中保留。
>
> ```python agent.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from deepagents.backends.langsmith import LangSmithSandbox
> from langchain_core.runnables import RunnableConfig
> from langsmith.sandbox import SandboxClient
>
> client = SandboxClient()
>
>
> async def agent(config: RunnableConfig):
>     assistant_id = config["configurable"]["assistant_id"]  # [!code highlight]
>     sandbox_name = f"assistant-{assistant_id}"
>     existing = [
>         sb
>         for sb in client.list_sandboxes()
>         if getattr(sb, "name", None) == sandbox_name
>     ]
>     if existing:
>         ls_sandbox = existing[0]
>     else:
>         ls_sandbox = client.create_sandbox(name=sandbox_name)
>     return create_deep_agent(
>         model="google_genai:gemini-4-hydrogen",
>         backend=LangSmithSandbox(sandbox=ls_sandbox),
>     )
> ```
>
>> [!警告]
>>
>> 助理范围的沙箱会随着时间的推移累积文件、已安装的软件包和其他沙箱内状态。与沙箱提供程序配置 TTL，使用快照定期重置，或实施清理逻辑以防止沙箱的磁盘和内存无限制增长。

因为 `agent` 变量是一个异步函数（不是编译图），所以服务器将其视为 [graph factory](/langsmith/graph-rebuild) 并在每次运行时调用它，注入配置。工厂按名称查找或创建沙箱，并返回连接到该沙箱的新代理图。使用 `langgraph deploy` 部署后，使用 SDK 从应用程序代码中调用代理。无论范围如何，客户端代码都是相同的。作用域完全在上面的代理工厂中处理，但行为有所不同：

> [选项卡] 线程范围
>
> 每个线程都有自己的沙箱。同一线程中的后续消息会重用相同的沙箱，但新线程始终会重新启动，不会留下先前对话中的剩余文件或已安装的包。
>
> ```python client.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langgraph_sdk import get_client
>
> client = get_client(url="<DEPLOYMENT_URL>", api_key="<LANGSMITH_API_KEY>")
>
> # Conversation 1: install pandas and analyze data
> thread_1 = await client.threads.create()
> async for chunk in client.runs.stream(
>     thread_1["thread_id"],
>     "agent",
>     input={"messages": [{"role": "human", "content": "Install pandas and analyze sales_data.csv"}]},
>     stream_mode="updates",
> ):
>     print(chunk.data)
>
> # Follow-up in the same conversation — pandas is still installed
> async for chunk in client.runs.stream(
>     thread_1["thread_id"],
>     "agent",
>     input={"messages": [{"role": "human", "content": "Now plot the results"}]},
>     stream_mode="updates",
> ):
>     print(chunk.data)
>
> # Conversation 2: fresh sandbox — pandas is NOT installed, no files from conversation 1
> thread_2 = await client.threads.create()
> async for chunk in client.runs.stream(
>     thread_2["thread_id"],
>     "agent",
>     input={"messages": [{"role": "human", "content": "What packages are installed?"}]},
>     stream_mode="updates",
> ):
>     print(chunk.data)
> ```

> [选项卡] 助理范围
>
> 所有线程共享一个沙箱。当沙箱具有重新创建成本高昂的状态（例如克隆的存储库、安装的依赖项或构建工件）时，这非常有用。同一个助手上的任何对话都会从上一个对话结束的地方继续，无需重复设置。
>
> ```python client.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langgraph_sdk import get_client
>
> client = get_client(url="<DEPLOYMENT_URL>", api_key="<LANGSMITH_API_KEY>")
>
> # Conversation 1: clone and set up the project
> thread_1 = await client.threads.create()
> async for chunk in client.runs.stream(
>     thread_1["thread_id"],
>     "agent",
>     input={"messages": [{"role": "human", "content": "Clone https://github.com/org/repo and install dependencies"}]},
>     stream_mode="updates",
> ):
>     print(chunk.data)
>
> # Conversation 2: repo and dependencies are still there
> thread_2 = await client.threads.create()
> async for chunk in client.runs.stream(
>     thread_2["thread_id"],
>     "agent",
>     input={"messages": [{"role": "human", "content": "Run the test suite and fix any failures"}]},
>     stream_mode="updates",
> ):
>     print(chunk.data)
> ```

#### 文件传输

沙箱是隔离的容器，因此您的应用程序代码无法直接访问其中的文件。使用 `upload_files()` 和 `download_files()` 跨沙箱边界移动数据：* **在代理运行之前为沙箱播种**：上传用户文件、[skill](/oss/python/deepagents/skills) 脚本、配置或 [persistent memories](/oss/python/deepagents/memory)，以便代理从一开始就拥有所需的内容
* **代理完成后检索结果**：下载生成的工件（报告、绘图、导出）并同步更新的记忆以供将来的对话使用

有关特定于提供商的文件传输示例，请参阅[working with files](/oss/python/deepagents/sandboxes#working-with-files)。有关提供程序设置、安全性和生命周期模式，请参阅完整的 [sandboxes guide](/oss/python/deepagents/sandboxes)。

> [手风琴] 示例：使用自定义中间件同步技能和记忆
>
> [Skill](/oss/python/deepagents/skills) Agent 需要执行的脚本必须在 Agent 运行之前上传到沙箱中。您可能还想同步[memories](/oss/python/deepagents/memory)，以便代理可以在容器内读取和更新它们。使用 [custom middleware](/oss/python/langchain/middleware/custom) 与 `before_agent` 和 `after_agent` 钩子跨沙箱边界移动文件：
>
> ```python Google theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from deepagents.backends import CompositeBackend, StoreBackend
> from deepagents.backends.langsmith import LangSmithSandbox
> from langchain.agents.middleware import AgentMiddleware, AgentState
> from langgraph.runtime import Runtime
> from langsmith.sandbox import SandboxClient
>
>
>
> def _safe_filename(key: str) -> str:
>     """Reject keys that contain path traversal or glob characters."""
>     name = key.split("/")[-1]
>     if ".." in name or any(c in name for c in ("*", "?")):
>         raise ValueError(f"Invalid key: {key}")
>     return name
>
>
> class SandboxSyncMiddleware(AgentMiddleware):
>     """Sync skills and memories between the store and the sandbox."""
>
>     def __init__(self, sandbox: LangSmithSandbox):
>         super().__init__()
>         # Call the sandbox directly. CompositeBackend routes /skills/ and
>         # /memories/ to StoreBackend, so upload_files on the composite would
>         # write back to the store instead of seeding the container.
>         self.sandbox = sandbox
>
>     async def abefore_agent(self, state: AgentState, runtime: Runtime) -> None:
>         """Upload skill scripts and memories into the sandbox."""
>         user_id = runtime.server_info.user.identity  # [!code highlight]
>         store = runtime.store
>         files = []
>         for item in await store.asearch(("skills", user_id)):
>             name = _safe_filename(item.key)
>             files.append((f"/skills/{name}", item.value["content"].encode()))
>         for item in await store.asearch(("memories", user_id)):
>             name = _safe_filename(item.key)
>             files.append((f"/memories/{name}", item.value["content"].encode()))
>         if files:
>             await self.sandbox.aupload_files(files)
>
>     async def aafter_agent(self, state: AgentState, runtime: Runtime) -> None:
>         """Sync updated memories back to the store."""
>         user_id = runtime.server_info.user.identity  # [!code highlight]
>         store = runtime.store
>         items = await store.asearch(("memories", user_id))
>         results = await self.sandbox.adownload_files(
>             [f"/memories/{item.key}" for item in items]
>         )
>         for result in results:
>             if result.content is not None:
>                 await store.aput(
>                     ("memories", user_id),
>                     result.path.split("/")[-1],
>                     {"content": result.content.decode()},
>                 )
>
>
> client = SandboxClient()
> ls_sandbox = client.create_sandbox()
> sandbox_backend = LangSmithSandbox(sandbox=ls_sandbox)
>
> backend = CompositeBackend(
>     default=sandbox_backend,
>     routes={
>         "/skills/": StoreBackend(
>             namespace=lambda rt: ("skills", rt.server_info.user.identity),  # [!code highlight]
>         ),
>         "/memories/": StoreBackend(
>             namespace=lambda rt: ("memories", rt.server_info.user.identity),  # [!code highlight]
>         ),
>     },
> )
>
> agent = create_deep_agent(
>     model="google_genai:gemini-4-hydrogen",
>     backend=backend,
>     middleware=[SandboxSyncMiddleware(sandbox_backend)],
> )
> ```
>
> ```python OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from deepagents.backends import CompositeBackend, StoreBackend
> from deepagents.backends.langsmith import LangSmithSandbox
> from langchain.agents.middleware import AgentMiddleware, AgentState
> from langgraph.runtime import Runtime
> from langsmith.sandbox import SandboxClient
>
>
>
> def _safe_filename(key: str) -> str:
>     """Reject keys that contain path traversal or glob characters."""
>     name = key.split("/")[-1]
>     if ".." in name or any(c in name for c in ("*", "?")):
>         raise ValueError(f"Invalid key: {key}")
>     return name
>
>
> class SandboxSyncMiddleware(AgentMiddleware):
>     """Sync skills and memories between the store and the sandbox."""
>
>     def __init__(self, sandbox: LangSmithSandbox):
>         super().__init__()
>         # Call the sandbox directly. CompositeBackend routes /skills/ and
>         # /memories/ to StoreBackend, so upload_files on the composite would
>         # write back to the store instead of seeding the container.
>         self.sandbox = sandbox
>
>     async def abefore_agent(self, state: AgentState, runtime: Runtime) -> None:
>         """Upload skill scripts and memories into the sandbox."""
>         user_id = runtime.server_info.user.identity  # [!code highlight]
>         store = runtime.store
>         files = []
>         for item in await store.asearch(("skills", user_id)):
>             name = _safe_filename(item.key)
>             files.append((f"/skills/{name}", item.value["content"].encode()))
>         for item in await store.asearch(("memories", user_id)):
>             name = _safe_filename(item.key)
>             files.append((f"/memories/{name}", item.value["content"].encode()))
>         if files:
>             await self.sandbox.aupload_files(files)
>
>     async def aafter_agent(self, state: AgentState, runtime: Runtime) -> None:
>         """Sync updated memories back to the store."""
>         user_id = runtime.server_info.user.identity  # [!code highlight]
>         store = runtime.store
>         items = await store.asearch(("memories", user_id))
>         results = await self.sandbox.adownload_files(
>             [f"/memories/{item.key}" for item in items]
>         )
>         for result in results:
>             if result.content is not None:
>                 await store.aput(
>                     ("memories", user_id),
>                     result.path.split("/")[-1],
>                     {"content": result.content.decode()},
>                 )
>
>
> client = SandboxClient()
> ls_sandbox = client.create_sandbox()
> sandbox_backend = LangSmithSandbox(sandbox=ls_sandbox)
>
> backend = CompositeBackend(
>     default=sandbox_backend,
>     routes={
>         "/skills/": StoreBackend(
>             namespace=lambda rt: ("skills", rt.server_info.user.identity),  # [!code highlight]
>         ),
>         "/memories/": StoreBackend(
>             namespace=lambda rt: ("memories", rt.server_info.user.identity),  # [!code highlight]
>         ),
>     },
> )
>
> agent = create_deep_agent(
>     model="openai:gpt-6.1-sol",
>     backend=backend,
>     middleware=[SandboxSyncMiddleware(sandbox_backend)],
> )
> ```
>
> ```python Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from deepagents.backends import CompositeBackend, StoreBackend
> from deepagents.backends.langsmith import LangSmithSandbox
> from langchain.agents.middleware import AgentMiddleware, AgentState
> from langgraph.runtime import Runtime
> from langsmith.sandbox import SandboxClient
>
>
>
> def _safe_filename(key: str) -> str:
>     """Reject keys that contain path traversal or glob characters."""
>     name = key.split("/")[-1]
>     if ".." in name or any(c in name for c in ("*", "?")):
>         raise ValueError(f"Invalid key: {key}")
>     return name
>
>
> class SandboxSyncMiddleware(AgentMiddleware):
>     """Sync skills and memories between the store and the sandbox."""
>
>     def __init__(self, sandbox: LangSmithSandbox):
>         super().__init__()
>         # Call the sandbox directly. CompositeBackend routes /skills/ and
>         # /memories/ to StoreBackend, so upload_files on the composite would
>         # write back to the store instead of seeding the container.
>         self.sandbox = sandbox
>
>     async def abefore_agent(self, state: AgentState, runtime: Runtime) -> None:
>         """Upload skill scripts and memories into the sandbox."""
>         user_id = runtime.server_info.user.identity  # [!code highlight]
>         store = runtime.store
>         files = []
>         for item in await store.asearch(("skills", user_id)):
>             name = _safe_filename(item.key)
>             files.append((f"/skills/{name}", item.value["content"].encode()))
>         for item in await store.asearch(("memories", user_id)):
>             name = _safe_filename(item.key)
>             files.append((f"/memories/{name}", item.value["content"].encode()))
>         if files:
>             await self.sandbox.aupload_files(files)
>
>     async def aafter_agent(self, state: AgentState, runtime: Runtime) -> None:
>         """Sync updated memories back to the store."""
>         user_id = runtime.server_info.user.identity  # [!code highlight]
>         store = runtime.store
>         items = await store.asearch(("memories", user_id))
>         results = await self.sandbox.adownload_files(
>             [f"/memories/{item.key}" for item in items]
>         )
>         for result in results:
>             if result.content is not None:
>                 await store.aput(
>                     ("memories", user_id),
>                     result.path.split("/")[-1],
>                     {"content": result.content.decode()},
>                 )
>
>
> client = SandboxClient()
> ls_sandbox = client.create_sandbox()
> sandbox_backend = LangSmithSandbox(sandbox=ls_sandbox)
>
> backend = CompositeBackend(
>     default=sandbox_backend,
>     routes={
>         "/skills/": StoreBackend(
>             namespace=lambda rt: ("skills", rt.server_info.user.identity),  # [!code highlight]
>         ),
>         "/memories/": StoreBackend(
>             namespace=lambda rt: ("memories", rt.server_info.user.identity),  # [!code highlight]
>         ),
>     },
> )
>
> agent = create_deep_agent(
>     model="anthropic:claude-sonnet-5",
>     backend=backend,
>     middleware=[SandboxSyncMiddleware(sandbox_backend)],
> )
> ```
>
> ```python OpenRouter theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from deepagents.backends import CompositeBackend, StoreBackend
> from deepagents.backends.langsmith import LangSmithSandbox
> from langchain.agents.middleware import AgentMiddleware, AgentState
> from langgraph.runtime import Runtime
> from langsmith.sandbox import SandboxClient
>
>
>
> def _safe_filename(key: str) -> str:
>     """Reject keys that contain path traversal or glob characters."""
>     name = key.split("/")[-1]
>     if ".." in name or any(c in name for c in ("*", "?")):
>         raise ValueError(f"Invalid key: {key}")
>     return name
>
>
> class SandboxSyncMiddleware(AgentMiddleware):
>     """Sync skills and memories between the store and the sandbox."""
>
>     def __init__(self, sandbox: LangSmithSandbox):
>         super().__init__()
>         # Call the sandbox directly. CompositeBackend routes /skills/ and
>         # /memories/ to StoreBackend, so upload_files on the composite would
>         # write back to the store instead of seeding the container.
>         self.sandbox = sandbox
>
>     async def abefore_agent(self, state: AgentState, runtime: Runtime) -> None:
>         """Upload skill scripts and memories into the sandbox."""
>         user_id = runtime.server_info.user.identity  # [!code highlight]
>         store = runtime.store
>         files = []
>         for item in await store.asearch(("skills", user_id)):
>             name = _safe_filename(item.key)
>             files.append((f"/skills/{name}", item.value["content"].encode()))
>         for item in await store.asearch(("memories", user_id)):
>             name = _safe_filename(item.key)
>             files.append((f"/memories/{name}", item.value["content"].encode()))
>         if files:
>             await self.sandbox.aupload_files(files)
>
>     async def aafter_agent(self, state: AgentState, runtime: Runtime) -> None:
>         """Sync updated memories back to the store."""
>         user_id = runtime.server_info.user.identity  # [!code highlight]
>         store = runtime.store
>         items = await store.asearch(("memories", user_id))
>         results = await self.sandbox.adownload_files(
>             [f"/memories/{item.key}" for item in items]
>         )
>         for result in results:
>             if result.content is not None:
>                 await store.aput(
>                     ("memories", user_id),
>                     result.path.split("/")[-1],
>                     {"content": result.content.decode()},
>                 )
>
>
> client = SandboxClient()
> ls_sandbox = client.create_sandbox()
> sandbox_backend = LangSmithSandbox(sandbox=ls_sandbox)
>
> backend = CompositeBackend(
>     default=sandbox_backend,
>     routes={
>         "/skills/": StoreBackend(
>             namespace=lambda rt: ("skills", rt.server_info.user.identity),  # [!code highlight]
>         ),
>         "/memories/": StoreBackend(
>             namespace=lambda rt: ("memories", rt.server_info.user.identity),  # [!code highlight]
>         ),
>     },
> )
>
> agent = create_deep_agent(
>     model="openrouter:z-ai/glm-5.2",
>     backend=backend,
>     middleware=[SandboxSyncMiddleware(sandbox_backend)],
> )
> ```
>
> ```python Fireworks theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from deepagents.backends import CompositeBackend, StoreBackend
> from deepagents.backends.langsmith import LangSmithSandbox
> from langchain.agents.middleware import AgentMiddleware, AgentState
> from langgraph.runtime import Runtime
> from langsmith.sandbox import SandboxClient
>
>
>
> def _safe_filename(key: str) -> str:
>     """Reject keys that contain path traversal or glob characters."""
>     name = key.split("/")[-1]
>     if ".." in name or any(c in name for c in ("*", "?")):
>         raise ValueError(f"Invalid key: {key}")
>     return name
>
>
> class SandboxSyncMiddleware(AgentMiddleware):
>     """Sync skills and memories between the store and the sandbox."""
>
>     def __init__(self, sandbox: LangSmithSandbox):
>         super().__init__()
>         # Call the sandbox directly. CompositeBackend routes /skills/ and
>         # /memories/ to StoreBackend, so upload_files on the composite would
>         # write back to the store instead of seeding the container.
>         self.sandbox = sandbox
>
>     async def abefore_agent(self, state: AgentState, runtime: Runtime) -> None:
>         """Upload skill scripts and memories into the sandbox."""
>         user_id = runtime.server_info.user.identity  # [!code highlight]
>         store = runtime.store
>         files = []
>         for item in await store.asearch(("skills", user_id)):
>             name = _safe_filename(item.key)
>             files.append((f"/skills/{name}", item.value["content"].encode()))
>         for item in await store.asearch(("memories", user_id)):
>             name = _safe_filename(item.key)
>             files.append((f"/memories/{name}", item.value["content"].encode()))
>         if files:
>             await self.sandbox.aupload_files(files)
>
>     async def aafter_agent(self, state: AgentState, runtime: Runtime) -> None:
>         """Sync updated memories back to the store."""
>         user_id = runtime.server_info.user.identity  # [!code highlight]
>         store = runtime.store
>         items = await store.asearch(("memories", user_id))
>         results = await self.sandbox.adownload_files(
>             [f"/memories/{item.key}" for item in items]
>         )
>         for result in results:
>             if result.content is not None:
>                 await store.aput(
>                     ("memories", user_id),
>                     result.path.split("/")[-1],
>                     {"content": result.content.decode()},
>                 )
>
>
> client = SandboxClient()
> ls_sandbox = client.create_sandbox()
> sandbox_backend = LangSmithSandbox(sandbox=ls_sandbox)
>
> backend = CompositeBackend(
>     default=sandbox_backend,
>     routes={
>         "/skills/": StoreBackend(
>             namespace=lambda rt: ("skills", rt.server_info.user.identity),  # [!code highlight]
>         ),
>         "/memories/": StoreBackend(
>             namespace=lambda rt: ("memories", rt.server_info.user.identity),  # [!code highlight]
>         ),
>     },
> )
>
> agent = create_deep_agent(
>     model="fireworks:accounts/fireworks/models/glm-5p2",
>     backend=backend,
>     middleware=[SandboxSyncMiddleware(sandbox_backend)],
> )
> ```
>
> ```python Baseten theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from deepagents.backends import CompositeBackend, StoreBackend
> from deepagents.backends.langsmith import LangSmithSandbox
> from langchain.agents.middleware import AgentMiddleware, AgentState
> from langgraph.runtime import Runtime
> from langsmith.sandbox import SandboxClient
>
>
>
> def _safe_filename(key: str) -> str:
>     """Reject keys that contain path traversal or glob characters."""
>     name = key.split("/")[-1]
>     if ".." in name or any(c in name for c in ("*", "?")):
>         raise ValueError(f"Invalid key: {key}")
>     return name
>
>
> class SandboxSyncMiddleware(AgentMiddleware):
>     """Sync skills and memories between the store and the sandbox."""
>
>     def __init__(self, sandbox: LangSmithSandbox):
>         super().__init__()
>         # Call the sandbox directly. CompositeBackend routes /skills/ and
>         # /memories/ to StoreBackend, so upload_files on the composite would
>         # write back to the store instead of seeding the container.
>         self.sandbox = sandbox
>
>     async def abefore_agent(self, state: AgentState, runtime: Runtime) -> None:
>         """Upload skill scripts and memories into the sandbox."""
>         user_id = runtime.server_info.user.identity  # [!code highlight]
>         store = runtime.store
>         files = []
>         for item in await store.asearch(("skills", user_id)):
>             name = _safe_filename(item.key)
>             files.append((f"/skills/{name}", item.value["content"].encode()))
>         for item in await store.asearch(("memories", user_id)):
>             name = _safe_filename(item.key)
>             files.append((f"/memories/{name}", item.value["content"].encode()))
>         if files:
>             await self.sandbox.aupload_files(files)
>
>     async def aafter_agent(self, state: AgentState, runtime: Runtime) -> None:
>         """Sync updated memories back to the store."""
>         user_id = runtime.server_info.user.identity  # [!code highlight]
>         store = runtime.store
>         items = await store.asearch(("memories", user_id))
>         results = await self.sandbox.adownload_files(
>             [f"/memories/{item.key}" for item in items]
>         )
>         for result in results:
>             if result.content is not None:
>                 await store.aput(
>                     ("memories", user_id),
>                     result.path.split("/")[-1],
>                     {"content": result.content.decode()},
>                 )
>
>
> client = SandboxClient()
> ls_sandbox = client.create_sandbox()
> sandbox_backend = LangSmithSandbox(sandbox=ls_sandbox)
>
> backend = CompositeBackend(
>     default=sandbox_backend,
>     routes={
>         "/skills/": StoreBackend(
>             namespace=lambda rt: ("skills", rt.server_info.user.identity),  # [!code highlight]
>         ),
>         "/memories/": StoreBackend(
>             namespace=lambda rt: ("memories", rt.server_info.user.identity),  # [!code highlight]
>         ),
>     },
> )
>
> agent = create_deep_agent(
>     model="baseten:zai-org/GLM-5.2",
>     backend=backend,
>     middleware=[SandboxSyncMiddleware(sandbox_backend)],
> )
> ```
>
> ```python Ollama theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from deepagents import create_deep_agent
> from deepagents.backends import CompositeBackend, StoreBackend
> from deepagents.backends.langsmith import LangSmithSandbox
> from langchain.agents.middleware import AgentMiddleware, AgentState
> from langgraph.runtime import Runtime
> from langsmith.sandbox import SandboxClient
>
>
>
> def _safe_filename(key: str) -> str:
>     """Reject keys that contain path traversal or glob characters."""
>     name = key.split("/")[-1]
>     if ".." in name or any(c in name for c in ("*", "?")):
>         raise ValueError(f"Invalid key: {key}")
>     return name
>
>
> class SandboxSyncMiddleware(AgentMiddleware):
>     """Sync skills and memories between the store and the sandbox."""
>
>     def __init__(self, sandbox: LangSmithSandbox):
>         super().__init__()
>         # Call the sandbox directly. CompositeBackend routes /skills/ and
>         # /memories/ to StoreBackend, so upload_files on the composite would
>         # write back to the store instead of seeding the container.
>         self.sandbox = sandbox
>
>     async def abefore_agent(self, state: AgentState, runtime: Runtime) -> None:
>         """Upload skill scripts and memories into the sandbox."""
>         user_id = runtime.server_info.user.identity  # [!code highlight]
>         store = runtime.store
>         files = []
>         for item in await store.asearch(("skills", user_id)):
>             name = _safe_filename(item.key)
>             files.append((f"/skills/{name}", item.value["content"].encode()))
>         for item in await store.asearch(("memories", user_id)):
>             name = _safe_filename(item.key)
>             files.append((f"/memories/{name}", item.value["content"].encode()))
>         if files:
>             await self.sandbox.aupload_files(files)
>
>     async def aafter_agent(self, state: AgentState, runtime: Runtime) -> None:
>         """Sync updated memories back to the store."""
>         user_id = runtime.server_info.user.identity  # [!code highlight]
>         store = runtime.store
>         items = await store.asearch(("memories", user_id))
>         results = await self.sandbox.adownload_files(
>             [f"/memories/{item.key}" for item in items]
>         )
>         for result in results:
>             if result.content is not None:
>                 await store.aput(
>                     ("memories", user_id),
>                     result.path.split("/")[-1],
>                     {"content": result.content.decode()},
>                 )
>
>
> client = SandboxClient()
> ls_sandbox = client.create_sandbox()
> sandbox_backend = LangSmithSandbox(sandbox=ls_sandbox)
>
> backend = CompositeBackend(
>     default=sandbox_backend,
>     routes={
>         "/skills/": StoreBackend(
>             namespace=lambda rt: ("skills", rt.server_info.user.identity),  # [!code highlight]
>         ),
>         "/memories/": StoreBackend(
>             namespace=lambda rt: ("memories", rt.server_info.user.identity),  # [!code highlight]
>         ),
>     },
> )
>
> agent = create_deep_agent(
>     model="ollama:north-mini-code-1.0",
>     backend=backend,
>     middleware=[SandboxSyncMiddleware(sandbox_backend)],
> )
> ```
>
> ```python Vercel AI Gateway theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import os
>
> from langchain_openai import ChatOpenAI
> from deepagents import create_deep_agent
> from deepagents.backends import CompositeBackend, StoreBackend
> from deepagents.backends.langsmith import LangSmithSandbox
> from langchain.agents.middleware import AgentMiddleware, AgentState
> from langgraph.runtime import Runtime
> from langsmith.sandbox import SandboxClient
>
> gateway_model = ChatOpenAI(
>     model="anthropic/claude-sonnet-5",
>     base_url="https://ai-gateway.vercel.sh/v1",
>     api_key=os.environ["AI_GATEWAY_API_KEY"],
> )
>
>
>
> def _safe_filename(key: str) -> str:
>     """Reject keys that contain path traversal or glob characters."""
>     name = key.split("/")[-1]
>     if ".." in name or any(c in name for c in ("*", "?")):
>         raise ValueError(f"Invalid key: {key}")
>     return name
>
>
> class SandboxSyncMiddleware(AgentMiddleware):
>     """Sync skills and memories between the store and the sandbox."""
>
>     def __init__(self, sandbox: LangSmithSandbox):
>         super().__init__()
>         # Call the sandbox directly. CompositeBackend routes /skills/ and
>         # /memories/ to StoreBackend, so upload_files on the composite would
>         # write back to the store instead of seeding the container.
>         self.sandbox = sandbox
>
>     async def abefore_agent(self, state: AgentState, runtime: Runtime) -> None:
>         """Upload skill scripts and memories into the sandbox."""
>         user_id = runtime.server_info.user.identity  # [!code highlight]
>         store = runtime.store
>         files = []
>         for item in await store.asearch(("skills", user_id)):
>             name = _safe_filename(item.key)
>             files.append((f"/skills/{name}", item.value["content"].encode()))
>         for item in await store.asearch(("memories", user_id)):
>             name = _safe_filename(item.key)
>             files.append((f"/memories/{name}", item.value["content"].encode()))
>         if files:
>             await self.sandbox.aupload_files(files)
>
>     async def aafter_agent(self, state: AgentState, runtime: Runtime) -> None:
>         """Sync updated memories back to the store."""
>         user_id = runtime.server_info.user.identity  # [!code highlight]
>         store = runtime.store
>         items = await store.asearch(("memories", user_id))
>         results = await self.sandbox.adownload_files(
>             [f"/memories/{item.key}" for item in items]
>         )
>         for result in results:
>             if result.content is not None:
>                 await store.aput(
>                     ("memories", user_id),
>                     result.path.split("/")[-1],
>                     {"content": result.content.decode()},
>                 )
>
>
> client = SandboxClient()
> ls_sandbox = client.create_sandbox()
> sandbox_backend = LangSmithSandbox(sandbox=ls_sandbox)
>
> backend = CompositeBackend(
>     default=sandbox_backend,
>     routes={
>         "/skills/": StoreBackend(
>             namespace=lambda rt: ("skills", rt.server_info.user.identity),  # [!code highlight]
>         ),
>         "/memories/": StoreBackend(
>             namespace=lambda rt: ("memories", rt.server_info.user.identity),  # [!code highlight]
>         ),
>     },
> )
>
> agent = create_deep_agent(
>     model=gateway_model,
>     backend=backend,
>     middleware=[SandboxSyncMiddleware(sandbox_backend)],
> )
> ```

#### 管理秘密

沙箱是隔离的容器，因此主机中的环境变量在其中不可用。有两种方法可以向沙箱代码提供 API 密钥和其他秘密：**身份验证代理（推荐）。** [sandbox auth proxy](/langsmith/sandbox-auth-proxy) 拦截来自沙箱的出站请求并自动注入身份验证标头。沙箱代码正常调用外部API，代理根据目标主机添加正确的凭据。这意味着 API 密钥永远不会出现在沙箱代码、环境变量或日志中。

![The sandbox auth proxy injects credentials into outbound requests so secrets never enter the sandbox](https://mintcdn.com/langchain-5e9cc07a/9oyV6nbtSbBRfaE1/oss/images/deepagents/production/sandbox-auth-proxy.png?fit=max\&auto=format\&n=9oyV6nbtSbBRfaE1\&q=85\&s=632c4a493f1d5928e41c6865ab86d1da)

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "proxy_config": {
    "rules": [
      {
        "name": "openai-api",
        "match_hosts": ["api.openai.com"],
        "inject_headers": {
          "Authorization": "Bearer ${OPENAI_API_KEY}"
        }
      },
      {
        "name": "anthropic-api",
        "match_hosts": ["api.anthropic.com"],
        "inject_headers": {
          "x-api-key": "${ANTHROPIC_API_KEY}"
        }
      }
    ]
  }
}
```

`${SECRET_KEY}` 参考解析针对您的 LangSmith [workspace secrets](/langsmith/workspace-secrets)。在创建引用秘密的模板之前添加秘密。

**工作区机密。** 对于不需要基于代理注入的 API 密钥（例如，代理服务器本身使用的密钥，而不是沙箱代码），将它们存储为 LangSmith 中的 [workspace secrets](/langsmith/workspace-secrets)。这些在运行时可用作工作区中所有代理的环境变量。

> [!警告]
>
> 避免通过环境变量或文件上传将机密传递到沙箱中。代理可以读取沙箱内的任何可访问文件或环境变量，包括凭据。身份验证代理将秘密完全排除在沙箱之外。

## 护栏生产中的代理自主运行，这意味着它们可以无限循环、达到速率限制或处理包含敏感信息的用户数据。 Deep Agents 提供两层保护：

* **[Permissions](#permissions)**：声明性允许/拒绝规则，控制代理可以读取或写入哪些文件和目录。
* **[Fault tolerance](#fault-tolerance)**：速率限制、重试、回退和错误处理。
* **[Data privacy](#data-privacy)**：在 PII 到达模型或存储在日志中之前检测和处理 PII 的中间件。

### 权限

[Permissions](/oss/python/deepagents/permissions) 是声明性允许/拒绝规则，用于控制代理可以读取或写入哪些文件和目录。使用权限将代理隔离到工作目录、保护敏感文件或强制执行只读内存。规则按声明顺序进行评估，第一个匹配的规则获胜。

### 容错

有关速率限制、重试、回退和错误处理的信息，请参阅 [Fault tolerance](/oss/python/deepagents/fault-tolerance)。

### 数据隐私

如果您的代理处理可能包含电子邮件、信用卡号或其他 PII 的用户输入，您可以在其到达模型或存储在日志中之前检测并处理它：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import create_deep_agent
from langchain.agents.middleware import PIIMiddleware

agent = create_deep_agent(
    model="google_genai:gemini-4-hydrogen",
    middleware=[
        PIIMiddleware("email", strategy="redact", apply_to_input=True),
        PIIMiddleware("credit_card", strategy="mask", apply_to_input=True),
    ],
)
```策略包括`redact`（替换为`[REDACTED_EMAIL]`）、`mask`（部分屏蔽，如`****-****-****-1234`）、`hash`（确定性哈希）和`block`（引发错误）。您还可以为特定于域的模式编写自定义检测器。
完整配置请参见[PIIMiddleware](https://reference.langchain.com/python/langchain/agents/middleware/pii/PIIMiddleware)。

对于默认的 Deep Agents 中间件堆栈，请参阅 [Customization](/oss/python/deepagents/customization#middleware)。有关其他 LangChain 预构建中间件（重试、回退、PII 检测等），请参阅 [Prebuilt middleware](/oss/python/langchain/middleware/built-in)。

## 前端

Deep Agents 使用 [⟦T105⟧](/oss/python/langchain/frontend/overview) 将您的 UI 连接到代理后端。 [⟦T106⟧](https://reference.langchain.com/javascript/langchain-react/index/useStream) 是来自 `@langchain/react` 的 React hook，可实时传输来自代理的消息、子代理进度和自定义状态。

在本地，`useStream`指向`http://localhost:2024`。在生产中，将其指向您的[Agent Server](/langsmith/agent-server)。当连接断开时，服务器上的运行会继续进行，因此用户不会丢失进度。 `useStream` 最多重新连接 `maxReconnectAttempts` 次（默认为 5 次），并且再次加载线程的页面会加入其正在运行的运行。参见[Join & rejoin streams](/oss/python/langchain/frontend/join-rejoin)。

```tsx theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { useStream } from "@langchain/react";

function App() {
  const stream = useStream<typeof agent>({
    apiUrl: "https://your-deployment.langsmith.dev",
    assistantId: "agent",
  });
}
```

对于产生许多子代理的深度代理工作流程，请在提交时设置较高的 `recursion_limit` 以避免切断长时间运行的执行：

```tsx theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
stream.submit(
  { messages: [{ type: "human", content: text }] },
  { config: { recursion_limit: 10000 } },
);
```

对于特定于深度代理的 UI 模式，例如子代理卡、待办事项列表和自定义状态渲染，请参阅 [frontend guide](/oss/python/deepagents/frontend/overview)。

***[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/deepagents/going-to-production.mdx) 或[file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。