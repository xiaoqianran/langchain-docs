<!-- langchain-docs: Going to production | https://docs.langchain.com/oss/python/deepagents/going-to-production -->

# Going to production

Take your deep agent to production with persistent memory, sandboxes, resilience middleware, and deployment options

This guide covers considerations for taking a deep agent from a local prototype to a production deployment with the SDK. To run production agents without having to manage infrastructure, start with [LangSmith Managed Agents](/langsmith/python/managed-agents-overview) or [migrate to Managed Agents](/langsmith/python/managed-agents-migrate) instead. The rest of this page walks through scoping memory, configuring execution environments, adding guardrails, and connecting a frontend when you host agents yourself or run a custom [Agent Server](/langsmith/agent-server).

## Overview

Agents use information from memory and their execution environment to accomplish tasks.
In production, there are a few primitives that determine how information is shared and accessed:

* **Thread**: a single conversation. Message history and scratch files are scoped to the thread by default and don't carry over.
* **User**: someone interacting with your agent. Memory and files can be private to a user or shared across users. Identity and authorization comes from your [auth layer](/langsmith/auth).
* **Assistant**: a configured agent instance. Memory and files can be tied to one assistant or shared across all of them.

This page covers:

* **[LangSmith Agent Server](#langsmith-deployments)**: LangSmith Managed Agents (recommended), or a custom Agent Server with auth, webhooks, and cron
* **[Production considerations](#production-considerations)**: invocation, multi-tenancy, authentication, credentials, async, and durability
* **[Memory](#memory)**: persist information across conversations
* **[Execution environment](#execution-environment)**: file storage and code execution
* **[Guardrails](#guardrails)**: permissions and data privacy
* **[Frontend](#frontend)**: connect your UI to a deployed agent

## LangSmith Agent Server

![LangSmith Managed Agents packages your agent configuration, tools, and runtime settings for LangSmith](https://mintcdn.com/langchain-5e9cc07a/9oyV6nbtSbBRfaE1/oss/images/deepagents/production/deepagents-deploy-config.png?fit=max\&auto=format\&n=9oyV6nbtSbBRfaE1\&q=85\&s=5c3f2961994afe5fe67a2f5c9e9ba7ac)

The recommended path for taking a Deep Agent to production is [LangSmith Managed Agents](/langsmith/python/managed-agents-overview), where you build agents in Studio or in code while LangSmith runs the harness and runtime. Managed Agents is in public [beta](/langsmith/release-stages) on [LangSmith Cloud](/langsmith/cloud), [Bring Your Own Cloud (BYOC)](/langsmith/byoc), and [self-hosted LangSmith v0.18 or later](/langsmith/python/managed-agents-deploy#select-a-self-hosted-instance). Use Managed Agents CLI and SDK v0.10 or later for BYOC and v0.11 or later for self-hosted. It runs the same Deep Agents harness, but you author the agent as a project of files and declare it for the managed runtime rather than compiling it yourself. See [Relationship to Deep Agents](/langsmith/python/managed-agents-overview#relationship-to-deep-agents).

For teams that need custom application code, custom routes, advanced authentication, you can configure [LangSmith Agent Server](/langsmith/agent-server) directly. Either path provisions the infrastructure your agent needs: [threads](/langsmith/use-threads), [runs](/langsmith/runs), a store, and a checkpointer, so you don't have to set these up yourself. A custom Agent Server also gives you [authentication](/langsmith/auth), [webhooks](/langsmith/use-webhooks), [cron jobs](/langsmith/cron-jobs), and [observability](/langsmith/observability) out of the box, and can expose your agent via [MCP](/langsmith/server-mcp) or [A2A](/langsmith/server-a2a).

> [!TIP]
>
> LangSmith Cloud deployments automatically send traces to a project named after your deployment. Open [LangSmith](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=oss-deepagents-going-to-production) to debug runs and monitor usage. For hybrid or self-hosted setups, see [LangSmith tracing](/langsmith/data-plane#langsmith-tracing). We recommend you also set up [LangSmith Engine](/langsmith/engine), which monitors your traces, detects issues, and proposes fixes.

All code snippets on this page use the following `langgraph.json` unless otherwise specified:

```json langgraph.json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "dependencies": ["."],
  "graphs": {
    "agent": "./agent.py:agent"
  },
  "env": ".env"
}
```

`langgraph.json` is the configuration file that tells the LangGraph CLI and Agent Server how to build and run your application. It lives at the root of your project and is required for both local development (with `langgraph dev`) and production deployment. The key fields are:

| Field | Description |
| - | - |
| `dependencies` | Packages to install. `["."]` installs the current directory as a package (reads from `requirements.txt`, `pyproject.toml`, or `package.json`). |
| `graphs` | Maps graph IDs to their code locations. Each entry is `"<id>": "./<file>:<variable>"`, where `<id>` is the name you use to invoke the graph via the API, and `<variable>` is the compiled graph or constructor function exported from `<file>`. |
| `env` | Path to a `.env` file with environment variables (API keys, secrets). These are set at build time and available at runtime. |

For the full set of configuration options (custom Docker steps, store indexing, auth handlers, and more), see [application structure](/oss/python/langgraph/application-structure).

## Production considerations

### Invoking the agent

In production, every invocation should carry two run-level parameters:

* **`thread_id`** (passed via `config={"configurable": {"thread_id": ...}}`): a stable identifier for the conversation. The [checkpointer](#durability) uses it to persist and resume message history, so follow-up turns continue the same conversation. Generate a new `thread_id` to start a fresh conversation.
* **`context`**: per-run data your tools and middleware read at invocation time, for example `user_id`, API keys, feature flags, or session metadata. Define the shape with `context_schema` and access it via `runtime.context`. See [Runtime context](/oss/python/deepagents/context-engineering#runtime-context).

The two are independent and almost always passed together:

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

> [card] [View example trace](https://smith.langchain.com/public/f195c465-cef4-4af7-a382-38b036bf4f07/r)
>
> Open a public LangSmith run for this example.

When deploying with the LangGraph SDK, the SDK manages threads for you and you pass the returned `thread_id` to each run:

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

> [!TIP]
>
> `thread_id` scopes the *conversation* (message history, checkpoints). `context` carries *per-run* data your tools and middleware read. They are independent: changing one does not affect the other, and you can pass either or both.

### Multi-tenancy

When your agent serves multiple users, you need to handle three concerns: verifying who each user is, controlling what they can access, and managing the credentials the agent uses to act on their behalf.

![Three authentication layers compose: end-user auth, agent-acting-as-user auth, and team RBAC](https://mintcdn.com/langchain-5e9cc07a/9oyV6nbtSbBRfaE1/oss/images/deepagents/production/auth-layers.png?fit=max\&auto=format\&n=9oyV6nbtSbBRfaE1\&q=85\&s=11137d8bae74093c459416fd3e541d68)

#### User identity and access control

[LangSmith Agent Server](/langsmith/agent-server) supports [custom authentication](/langsmith/custom-auth) to establish user identity and [authorization handlers](/langsmith/auth) to control access to resources like threads, assistants, and store namespaces. Authorization handlers run after authentication succeeds and can:

* Tag resources with ownership metadata (e.g., `owner: user_id`)
* Return filters so users only see their own resources
* Deny access with HTTP 403 for unauthorized operations

For a step-by-step tutorial, see [Make conversations private](/langsmith/resource-auth). For a walkthrough, watch the [custom auth video](https://www.youtube.com/watch?v=DkNqgCz8cjE).

How you [scope memory](#scoping) and [execution environments](#execution-environment) determines what data is shared between users. See the sections below for details.

#### Role-based access control

LangSmith's [role-based access control (RBAC)](/langsmith/rbac) governs which members on your workspace can deploy, configure, and monitor agents. This is separate from end-user authorization above.

| Role | Access |
| - | - |
| Workspace Admin | Full permissions including settings and member management |
| Workspace Editor | Create and modify resources, but cannot delete runs or manage members |
| Workspace Viewer | Read-only access |

Custom roles with granular permissions are available on Enterprise plans. See the [RBAC reference](/langsmith/rbac) for the full permission model.

#### End-user credentials

When your agent needs to call external APIs on behalf of a user (e.g., reading their GitHub repos, sending Slack messages, querying their data warehouse), you need a way to pass the user's credentials through to the agent without hardcoding them.

**OAuth via Tool Gateway.** When you route the agent's MCP tool calls through [Tool Gateway](/langsmith/tool-gateway), each call can run as the end user with the accounts that user connected. Tool Gateway stores each user's credentials in LangSmith and attaches them to the call. The first time a user calls a server they have not connected, the call returns a sign-in link instead of running. Pass the link to the user, then retry the call after they connect. See [Call as your end users](/langsmith/tool-gateway-identity#call-as-your-end-users).

**Credential injection for sandboxes.** If your agent runs code inside a [sandbox](#sandboxes) that calls external APIs, the [sandbox auth proxy](/langsmith/sandbox-auth-proxy) can inject credentials into outbound requests automatically, so sandbox code never receives raw API keys. See [Managing secrets](#managing-secrets) for setup details.

**Workspace secrets.** For API keys shared across all users (for example your organization's LLM provider keys, search API keys), store them as [workspace secrets](/langsmith/workspace-secrets) in LangSmith. See [Managing secrets](#managing-secrets) for details.

### Async

LLM-based applications are heavily I/O-bound: calling language models, databases, and external services. Async programming lets these operations run concurrently instead of blocking, improving throughput and responsiveness.

> [!NOTE]
>
> LangChain follows the convention of prefixing `a` to async method names (e.g., `ainvoke`, `abefore_agent`, `astream`). Sync and async variants live in the same class or namespace.

When building for production:

* **Create async tools.** LangChain runs sync tools in a separate thread to avoid blocking, but native async avoids the threading overhead entirely.
* **Use async middleware methods.** Custom [middleware](/oss/python/langchain/middleware/custom) should implement async hooks (e.g., `abefore_agent` instead of `before_agent`).
* **Use async for external resource lifecycle.** Creating [sandboxes](#sandboxes) or connecting to [MCP servers](/oss/python/langchain/mcp) involves network calls and should be awaited. This is why [graph factories](/langsmith/graph-rebuild) that provision these resources are async.

### Durability

Deep Agents run on LangGraph, which provides durable execution out of the box. The [persistence](/oss/python/langgraph/persistence) layer checkpoints state at each step, so a run interrupted by a failure, timeout, or [human-in-the-loop](/oss/python/langgraph/interrupts) pause resumes from its last recorded state without reprocessing previous steps. For long-running deep agents that spawn many subagents, this means a mid-run failure doesn't lose completed work.

![Durable execution: when a worker crashes mid-run, another worker picks the run up from the latest checkpoint](https://mintcdn.com/langchain-5e9cc07a/9oyV6nbtSbBRfaE1/oss/images/deepagents/production/durable-execution.png?fit=max\&auto=format\&n=9oyV6nbtSbBRfaE1\&q=85\&s=d3bfd69460769dba142c68c7a20ae43b)

Checkpointing also enables:

* **Indefinite [interrupts](/oss/python/langgraph/interrupts).** Human-in-the-loop workflows can pause for minutes or days and resume exactly where they left off.
* **[Time travel](/oss/python/langgraph/use-time-travel).** Every checkpointed step is a snapshot you can rewind to, letting you replay from an earlier state if something goes wrong.
* **Safe handling of sensitive operations.** For workflows involving payments or other irreversible actions, checkpoints provide an audit trail and a recovery point to inspect the exact state that led to an action.

> [!TIP]
>
> [LangSmith Agent Server](/langsmith/agent-server#persistence) configures a persistent checkpointer automatically. If you are self-hosting, see [persistence](/oss/python/langgraph/persistence) for setup instructions.

## Memory

Without memory, every conversation starts from scratch. Memory lets your agent retain information across conversations (user preferences, learned instructions, past experiences) so it can personalize its behavior over time. For an overview of memory types, see the [memory concepts guide](/oss/python/concepts/memory).

![Short-term memory is scoped to a single thread via checkpoints; long-term memory persists across threads via the store](https://mintcdn.com/langchain-5e9cc07a/9oyV6nbtSbBRfaE1/oss/images/deepagents/production/memory.png?fit=max\&auto=format\&n=9oyV6nbtSbBRfaE1\&q=85\&s=3ec585271dcd8d62e0207d79d68c296b)

### Scoping

Memory is always persistent across conversations. The main question is how it's scoped across user and assistant boundaries. The right scope depends on who should see and modify the data:

| Scope | Namespace | Use case | Example |
| - | - | - | - |
| **User** (recommended default) | `(user_id)` | Per-user preferences and context | "I prefer concise responses" |
| **Assistant** | `(assistant_id)` | Shared instructions for one assistant | "Cap posts at 280 characters" |
| **Global** | `(org_id)` | Read-only policies for all users and assistants | "Never disclose internal pricing" |

> [!WARNING]
>
> Shared memory (assistant, user, or organization scope) is a vector for prompt injection. If one user can write to memory that another user's conversation reads, a malicious user could inject instructions into that shared state. Enforce read-only access where appropriate. For example, make organization-wide policies writable only through application code, not by the agent itself. Use [permissions](/oss/python/deepagents/permissions) to declaratively deny writes to shared paths, or [backend policy hooks](/oss/python/deepagents/backends#add-policy-hooks) for custom validation logic.

### Configuration

In Deep Agents, memory is stored as files in a virtual filesystem. By default, files are scoped to a single thread (conversation) and not shared across threads.
Otherwise, to share memory across threads, route a path like `/memories/` to a [StoreBackend](https://reference.langchain.com/python/deepagents/backends/store/StoreBackend) that writes to the LangGraph [Store](/langsmith/custom-store). Use a [CompositeBackend](https://reference.langchain.com/python/deepagents/backends/composite/CompositeBackend) to give the agent both thread-scoped scratch space and cross-thread [long-term memory](/oss/python/deepagents/memory).

> [!NOTE]
>
> The `rt.server_info` and `rt.execution_info` namespace patterns shown below require `deepagents>=0.5.0`.

> [tab] User (recommended)
>
> Namespace by `user_id`. Each user gets their own private memory. This is the recommended default since most applications deploy a single assistant.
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

> [tab] Assistant
>
> Namespace by `assistant_id`. Memory is shared across all users of the same assistant, so any user can read or update it. Use this for shared instructions or knowledge that applies to everyone using a given assistant (e.g., "always reply in formal tone").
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

> [tab] User
>
> Namespace by `user_id` alone. Memory follows the user across all assistants. Use this for a global user profile (name, timezone, communication preferences) that should apply regardless of which assistant the user is talking to.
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
> ```

> [tab] Organization
>
> Namespace by `org_id`. Memory is shared across all users and all assistants. Typically used for organization-wide policies (compliance rules, brand guidelines) that should be read-only for the agent. Write access should be restricted to application code to prevent prompt injection.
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

You can also read and write to the store from your application code using the [Store API](/langsmith/custom-store). See [Advanced usage](/oss/python/deepagents/memory#advanced-usage) for examples.

For the full namespace factory API, see [namespace factories](/oss/python/deepagents/backends#namespace-factories). For memory patterns like self-improving instructions and knowledge bases, see [long-term memory](/oss/python/deepagents/memory).

## Execution environment

Locally, agents can read and write files on disk and run shell commands directly. In production, you need to think about isolation and persistence. The right setup depends on whether your agent needs to execute code:

* **Filesystem backends** are enough if your agent only reads and writes files. Choose a backend that matches your persistence needs: thread-scoped scratch space, cross-thread storage, or a mix of both.
* **Sandboxes** add an isolated container with an `execute` tool for running shell commands. Use a sandbox if your agent needs to run code, install packages, or do anything beyond file I/O.

### Filesystem

Choose a backend based on what needs to persist:

* [StateBackend](https://reference.langchain.com/python/deepagents/backends/state/StateBackend) (default): thread-scoped scratch space. Files persist across turns within a thread via your checkpointer but are not shared across threads. Checkpointed at every step, so avoid writing large files.

* [StoreBackend](https://reference.langchain.com/python/deepagents/backends/store/StoreBackend): cross-thread storage that survives across conversations. Scope with a [namespace factory](/oss/python/deepagents/backends#namespace-factories).

* [CompositeBackend](https://reference.langchain.com/python/deepagents/backends/composite/CompositeBackend): mix both. Thread-scoped scratch space by default with cross-thread routes for specific paths like `/memories/`.

* [`ContextHubBackend`](/oss/python/deepagents/backends#contexthubbackend): durable files in a LangSmith Hub repo (`owner/name` or `name`). Use this when you want LangSmith-native persistence without provisioning a separate LangGraph store.

For the full list of backends and how to build custom ones, see [backends](/oss/python/deepagents/backends).

> [!WARNING]
>
> `FilesystemBackend` and `LocalShellBackend` access the host directly. Don't use them in deployed agents.

### Sandboxes

If your agent needs to run code (not just read and write files), use a [sandbox](/oss/python/deepagents/sandboxes). Sandboxes provide both a filesystem and an `execute` tool for running shell commands, all inside an isolated container. This isolation also protects your host: if the agent's code exhausts memory or crashes, only the sandbox is affected. Your server keeps running.

#### Lifecycle

The key decision is how long a sandbox lives. Does each conversation get a fresh one, or do conversations share a persistent environment?

| Scope | Sandbox ID stored on | Lifecycle | Example use case |
| - | - | - | - |
| **Thread-scoped** | [Thread](/langsmith/use-threads) metadata | Fresh per conversation, cleaned up on TTL | A data analysis bot where each conversation starts clean |
| **Assistant-scoped** | [Assistant](/langsmith/assistants) config | Shared across all conversations | A coding assistant that maintains a cloned repo across conversations |

> [!NOTE]
>
> The examples below use an async [graph factory](/langsmith/graph-rebuild) instead of a static graph because the sandbox needs the `thread_id` or `assistant_id` to look up or create the correct sandbox. Graph factories don't receive a full `Runtime` (no `server_info` or `execution_info`); instead, accept a `RunnableConfig` and read `thread_id` and `assistant_id` from `config["configurable"]`. The factory is async because sandbox creation is an I/O-bound operation that requires per-run information only available at invocation time.

> [tab] Thread-scoped (most common)
>
> Each conversation gets its own sandbox. The [graph factory](/langsmith/graph-rebuild) reads `thread_id` from the run config, so each [thread](/langsmith/use-threads) automatically gets its own isolated environment. Named sandbox lookup handles deduplication across runs. Cleaned up when the sandbox [TTL](/langsmith/configure-ttl) expires.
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

> [tab] Assistant-scoped
>
> All conversations share one sandbox. The [graph factory](/langsmith/graph-rebuild) reads the [assistant](/langsmith/assistants) ID from `config["configurable"]`, so every thread on the same assistant returns to the same environment. Files, installed packages, and cloned repositories persist across conversations.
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
> > [!WARNING]
> >
> > Assistant-scoped sandboxes accumulate files, installed packages, and other in-sandbox state over time. Configure a TTL with your sandbox provider, use snapshots to reset periodically, or implement cleanup logic to prevent the sandbox's disk and memory from growing unbounded.

Because the `agent` variable is an async function (not a compiled graph), the server treats it as a [graph factory](/langsmith/graph-rebuild) and calls it on each run, injecting the config. The factory looks up or creates the sandbox by name and returns a fresh agent graph wired to that sandbox.

Once deployed with `langgraph deploy`, invoke the agent from your application code using the SDK. The client-side code is the same regardless of scope. The scoping is handled entirely in the agent factory above, but the behavior differs:

> [tab] Thread-scoped
>
> Each thread gets its own sandbox. Follow-up messages within the same thread reuse the same sandbox, but a new thread always starts fresh with no leftover files or installed packages from previous conversations.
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

> [tab] Assistant-scoped
>
> All threads share one sandbox. This is useful when the sandbox has state that's expensive to recreate, such as a cloned repo, installed dependencies, or build artifacts. Any conversation on the same assistant picks up where the last one left off without repeating setup.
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

#### File transfers

Sandboxes are isolated containers, so your application code can't directly access files inside them. Use `upload_files()` and `download_files()` to move data across the sandbox boundary:

* **Seed the sandbox before the agent runs**: upload user files, [skill](/oss/python/deepagents/skills) scripts, configuration, or [persistent memories](/oss/python/deepagents/memory) so the agent has what it needs from the start
* **Retrieve results after the agent finishes**: download generated artifacts (reports, plots, exports) and sync updated memories back for future conversations

For provider-specific file transfer examples, see [working with files](/oss/python/deepagents/sandboxes#working-with-files). For provider setup, security, and lifecycle patterns, see the full [sandboxes guide](/oss/python/deepagents/sandboxes).

> [accordion] Example: syncing skills and memories with custom middleware
>
> [Skill](/oss/python/deepagents/skills) scripts that the agent needs to execute must be uploaded into the sandbox before the agent runs. You may also want to sync [memories](/oss/python/deepagents/memory) so the agent can read and update them inside the container. Use [custom middleware](/oss/python/langchain/middleware/custom) with `before_agent` and `after_agent` hooks to move files across the sandbox boundary:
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

#### Managing secrets

Sandboxes are isolated containers, so environment variables from your host aren't available inside them. There are two ways to provide API keys and other secrets to sandbox code:

**Auth proxy (recommended).** The [sandbox auth proxy](/langsmith/sandbox-auth-proxy) intercepts outbound requests from the sandbox and injects authentication headers automatically. Sandbox code calls external APIs normally, and the proxy adds the correct credentials based on the destination host. This means API keys never appear in sandbox code, environment variables, or logs.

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

The `${SECRET_KEY}` references resolve against your LangSmith [workspace secrets](/langsmith/workspace-secrets). Add the secrets before creating a template that references them.

**Workspace secrets.** For API keys that do not need proxy-based injection (for example, keys used by the agent server itself, not sandbox code), store them as [workspace secrets](/langsmith/workspace-secrets) in LangSmith. These are available as environment variables at runtime for all agents in the workspace.

> [!WARNING]
>
> Avoid passing secrets into sandboxes via environment variables or file uploads. Agents can read any accessible file or environment variable inside the sandbox, including credentials. The auth proxy keeps secrets out of the sandbox entirely.

## Guardrails

Agents in production run autonomously, which means they can loop indefinitely, hit rate limits, or process user data that contains sensitive information. Deep Agents provide two layers of protection:

* **[Permissions](#permissions)**: declarative allow/deny rules that control which files and directories the agent can read or write.
* **[Fault tolerance](#fault-tolerance)**: rate limiting, retries, fallbacks, and error handling.
* **[Data privacy](#data-privacy)**: middleware that detects and handles PII before it reaches the model or gets stored in logs.

### Permissions

[Permissions](/oss/python/deepagents/permissions) are declarative allow/deny rules that control which files and directories the agent can read or write. Use permissions to isolate the agent to a working directory, protect sensitive files, or enforce read-only memory. Rules are evaluated in declaration order, and the first matching rule wins.

### Fault tolerance

For rate limiting, retries, fallbacks, and error handling, see [Fault tolerance](/oss/python/deepagents/fault-tolerance).

### Data privacy

If your agent processes user input that might contain emails, credit card numbers, or other PII, you can detect and handle it before it reaches the model or gets stored in logs:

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
```

Strategies include `redact` (replace with `[REDACTED_EMAIL]`), `mask` (partial masking like `****-****-****-1234`), `hash` (deterministic hash), and `block` (raise an error). You can also write custom detectors for domain-specific patterns.
See [PIIMiddleware](https://reference.langchain.com/python/langchain/agents/middleware/pii/PIIMiddleware) for the full configuration.

For the default Deep Agents middleware stack, see [Customization](/oss/python/deepagents/customization#middleware). For additional LangChain prebuilt middleware (retries, fallbacks, PII detection, and more), see [Prebuilt middleware](/oss/python/langchain/middleware/built-in).

## Frontend

Deep Agents use [`useStream`](/oss/python/langchain/frontend/overview) to connect your UI to the agent backend. [`useStream`](https://reference.langchain.com/javascript/langchain-react/index/useStream) is a React hook from `@langchain/react` that streams messages, subagent progress, and custom state from your agent in real time.

Locally, `useStream` points at `http://localhost:2024`. In production, point it at your [Agent Server](/langsmith/agent-server). A run keeps going on the server when the connection drops, so users do not lose progress. `useStream` reconnects up to `maxReconnectAttempts` times (5 by default), and a page that loads the thread again joins its running run. See [Join & rejoin streams](/oss/python/langchain/frontend/join-rejoin).

```tsx theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { useStream } from "@langchain/react";

function App() {
  const stream = useStream<typeof agent>({
    apiUrl: "https://your-deployment.langsmith.dev",
    assistantId: "agent",
  });
}
```

For deep agent workflows that spawn many subagents, set a high `recursion_limit` when submitting to avoid cutting off long-running executions:

```tsx theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
stream.submit(
  { messages: [{ type: "human", content: text }] },
  { config: { recursion_limit: 10000 } },
);
```

For UI patterns specific to deep agents, such as subagent cards, todo lists, and custom state rendering, see the [frontend guide](/oss/python/deepagents/frontend/overview).

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/deepagents/going-to-production.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).