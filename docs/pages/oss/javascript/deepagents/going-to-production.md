<!-- langchain-docs: Going to production | https://docs.langchain.com/oss/javascript/deepagents/going-to-production -->

# Going to production

Take your deep agent to production with persistent memory, sandboxes, resilience middleware, and deployment options

This guide covers considerations for taking a deep agent from a local prototype to a production deployment with the SDK. To run production agents without having to manage infrastructure, start with [LangSmith Managed Agents](/langsmith/javascript/managed-agents-overview) or [migrate to Managed Agents](/langsmith/javascript/managed-agents-migrate) instead. The rest of this page walks through scoping memory, configuring execution environments, adding guardrails, and connecting a frontend when you host agents yourself or run a custom [Agent Server](/langsmith/agent-server).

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

The recommended path for taking a Deep Agent to production is [LangSmith Managed Agents](/langsmith/javascript/managed-agents-overview), where you build agents in Studio or in code while LangSmith runs the harness and runtime. Managed Agents is in public [beta](/langsmith/release-stages) on [LangSmith Cloud](/langsmith/cloud), [Bring Your Own Cloud (BYOC)](/langsmith/byoc), and [self-hosted LangSmith v0.18 or later](/langsmith/javascript/managed-agents-deploy#select-a-self-hosted-instance). Use Managed Agents CLI and SDK v0.10 or later for BYOC and v0.11 or later for self-hosted. It runs the same Deep Agents harness, but you author the agent as a project of files and declare it for the managed runtime rather than compiling it yourself. See [Relationship to Deep Agents](/langsmith/javascript/managed-agents-overview#relationship-to-deep-agents).

For teams that need custom application code, custom routes, advanced authentication, you can configure [LangSmith Agent Server](/langsmith/agent-server) directly. Either path provisions the infrastructure your agent needs: [threads](/langsmith/use-threads), [runs](/langsmith/runs), a store, and a checkpointer, so you don't have to set these up yourself. A custom Agent Server also gives you [authentication](/langsmith/auth), [webhooks](/langsmith/use-webhooks), [cron jobs](/langsmith/cron-jobs), and [observability](/langsmith/observability) out of the box, and can expose your agent via [MCP](/langsmith/server-mcp) or [A2A](/langsmith/server-a2a).

For a full-stack example, pair LangSmith Agent Server with a [Vite + React UI](/langsmith/deploy-vite-langsmith).

> [!TIP]
>
> LangSmith Cloud deployments automatically send traces to a project named after your deployment. Open [LangSmith](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=oss-deepagents-going-to-production) to debug runs and monitor usage. For hybrid or self-hosted setups, see [LangSmith tracing](/langsmith/data-plane#langsmith-tracing). We recommend you also set up [LangSmith Engine](/langsmith/engine), which monitors your traces, detects issues, and proposes fixes.

All code snippets on this page use the following `langgraph.json` unless otherwise specified:

```json langgraph.json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "dependencies": ["."],
  "graphs": {
    "agent": "./src/agent.ts:agent"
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

For the full set of configuration options (custom Docker steps, store indexing, auth handlers, and more), see [application structure](/oss/javascript/langgraph/application-structure).

## Production considerations

### Invoking the agent

In production, every invocation should carry two run-level parameters:

* **`thread_id`** (passed via `config={"configurable": {"thread_id": ...}}`): a stable identifier for the conversation. The [checkpointer](#durability) uses it to persist and resume message history, so follow-up turns continue the same conversation. Generate a new `thread_id` to start a fresh conversation.
* **`context`**: per-run data your tools and middleware read at invocation time, for example `user_id`, API keys, feature flags, or session metadata. Define the shape with `context_schema` and access it via `runtime.context`. See [Runtime context](/oss/javascript/deepagents/context-engineering#runtime-context).

The two are independent and almost always passed together:

```ts Google theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createDeepAgent } from "deepagents";
import { uuid7 } from "langsmith";
import { z } from "zod";

const contextSchema = z.object({ userId: z.string() });

const agent = createDeepAgent({
  model: "google:gemini-4-hydrogen",
  contextSchema,
});

// Start a conversation
const config = { configurable: { thread_id: uuid7() } };
await agent.invoke(
  { messages: [{ role: "user", content: "Plan a 3-day trip to Tokyo" }] },
  { ...config, context: { userId: "user-123" } },
);

// Follow-up on the same conversation: reuse the same thread_id
await agent.invoke(
  { messages: [{ role: "user", content: "Make it 5 days instead" }] },
  { ...config, context: { userId: "user-123" } },
);
```

```ts OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createDeepAgent } from "deepagents";
import { uuid7 } from "langsmith";
import { z } from "zod";

const contextSchema = z.object({ userId: z.string() });

const agent = createDeepAgent({
  model: "openai:gpt-6.1-sol",
  contextSchema,
});

// Start a conversation
const config = { configurable: { thread_id: uuid7() } };
await agent.invoke(
  { messages: [{ role: "user", content: "Plan a 3-day trip to Tokyo" }] },
  { ...config, context: { userId: "user-123" } },
);

// Follow-up on the same conversation: reuse the same thread_id
await agent.invoke(
  { messages: [{ role: "user", content: "Make it 5 days instead" }] },
  { ...config, context: { userId: "user-123" } },
);
```

```ts Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createDeepAgent } from "deepagents";
import { uuid7 } from "langsmith";
import { z } from "zod";

const contextSchema = z.object({ userId: z.string() });

const agent = createDeepAgent({
  model: "anthropic:claude-sonnet-5",
  contextSchema,
});

// Start a conversation
const config = { configurable: { thread_id: uuid7() } };
await agent.invoke(
  { messages: [{ role: "user", content: "Plan a 3-day trip to Tokyo" }] },
  { ...config, context: { userId: "user-123" } },
);

// Follow-up on the same conversation: reuse the same thread_id
await agent.invoke(
  { messages: [{ role: "user", content: "Make it 5 days instead" }] },
  { ...config, context: { userId: "user-123" } },
);
```

```ts OpenRouter theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createDeepAgent } from "deepagents";
import { uuid7 } from "langsmith";
import { z } from "zod";

const contextSchema = z.object({ userId: z.string() });

const agent = createDeepAgent({
  model: "openrouter:z-ai/glm-5.2",
  contextSchema,
});

// Start a conversation
const config = { configurable: { thread_id: uuid7() } };
await agent.invoke(
  { messages: [{ role: "user", content: "Plan a 3-day trip to Tokyo" }] },
  { ...config, context: { userId: "user-123" } },
);

// Follow-up on the same conversation: reuse the same thread_id
await agent.invoke(
  { messages: [{ role: "user", content: "Make it 5 days instead" }] },
  { ...config, context: { userId: "user-123" } },
);
```

```ts Fireworks theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createDeepAgent } from "deepagents";
import { uuid7 } from "langsmith";
import { z } from "zod";

const contextSchema = z.object({ userId: z.string() });

const agent = createDeepAgent({
  model: "fireworks:accounts/fireworks/models/glm-5p2",
  contextSchema,
});

// Start a conversation
const config = { configurable: { thread_id: uuid7() } };
await agent.invoke(
  { messages: [{ role: "user", content: "Plan a 3-day trip to Tokyo" }] },
  { ...config, context: { userId: "user-123" } },
);

// Follow-up on the same conversation: reuse the same thread_id
await agent.invoke(
  { messages: [{ role: "user", content: "Make it 5 days instead" }] },
  { ...config, context: { userId: "user-123" } },
);
```

```ts Baseten theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createDeepAgent } from "deepagents";
import { uuid7 } from "langsmith";
import { z } from "zod";

const contextSchema = z.object({ userId: z.string() });

const agent = createDeepAgent({
  model: "baseten:zai-org/GLM-5.2",
  contextSchema,
});

// Start a conversation
const config = { configurable: { thread_id: uuid7() } };
await agent.invoke(
  { messages: [{ role: "user", content: "Plan a 3-day trip to Tokyo" }] },
  { ...config, context: { userId: "user-123" } },
);

// Follow-up on the same conversation: reuse the same thread_id
await agent.invoke(
  { messages: [{ role: "user", content: "Make it 5 days instead" }] },
  { ...config, context: { userId: "user-123" } },
);
```

```ts Ollama theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createDeepAgent } from "deepagents";
import { uuid7 } from "langsmith";
import { z } from "zod";

const contextSchema = z.object({ userId: z.string() });

const agent = createDeepAgent({
  model: "ollama:north-mini-code-1.0",
  contextSchema,
});

// Start a conversation
const config = { configurable: { thread_id: uuid7() } };
await agent.invoke(
  { messages: [{ role: "user", content: "Plan a 3-day trip to Tokyo" }] },
  { ...config, context: { userId: "user-123" } },
);

// Follow-up on the same conversation: reuse the same thread_id
await agent.invoke(
  { messages: [{ role: "user", content: "Make it 5 days instead" }] },
  { ...config, context: { userId: "user-123" } },
);
```

```ts Vercel AI Gateway theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { ChatOpenAI } from "@langchain/openai";
import { createDeepAgent } from "deepagents";
import { uuid7 } from "langsmith";
import { z } from "zod";

const gatewayModel = new ChatOpenAI({
  model: "anthropic/claude-sonnet-5",
  apiKey: process.env.AI_GATEWAY_API_KEY,
  configuration: {
    baseURL: "https://ai-gateway.vercel.sh/v1",
  },
});

const contextSchema = z.object({ userId: z.string() });

const agent = createDeepAgent({
  model: gatewayModel,
  contextSchema,
});

// Start a conversation
const config = { configurable: { thread_id: uuid7() } };
await agent.invoke(
  { messages: [{ role: "user", content: "Plan a 3-day trip to Tokyo" }] },
  { ...config, context: { userId: "user-123" } },
);

// Follow-up on the same conversation: reuse the same thread_id
await agent.invoke(
  { messages: [{ role: "user", content: "Make it 5 days instead" }] },
  { ...config, context: { userId: "user-123" } },
);
```

> [card] [View example trace](https://smith.langchain.com/public/3967465e-3556-4321-8e61-a9e3b785bbf5/r)
>
> Open a public LangSmith run for this example.

When deploying with the LangGraph SDK, the SDK manages threads for you and you pass the returned `thread_id` to each run:

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Client } from "@langchain/langgraph-sdk";

const client = new Client({ apiUrl: "<DEPLOYMENT_URL>", apiKey: "<LANGSMITH_API_KEY>" });

const thread = await client.threads.create();
for await (const chunk of client.runs.stream(
  thread.thread_id,  // [!code highlight]
  "agent",
  {
    input: { messages: [{ role: "user", content: "Plan a 3-day trip to Tokyo" }] },
    context: { userId: "user-123" },  // [!code highlight]
    streamMode: "updates",
  },
)) {
  console.log(chunk.data);
}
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
* **Use async middleware methods.** Custom [middleware](/oss/javascript/langchain/middleware/custom) should implement async hooks (e.g., `abefore_agent` instead of `before_agent`).
* **Use async for external resource lifecycle.** Creating [sandboxes](#sandboxes) or connecting to [MCP servers](/oss/javascript/langchain/mcp) involves network calls and should be awaited. This is why [graph factories](/langsmith/graph-rebuild) that provision these resources are async.

### Durability

Deep Agents run on LangGraph, which provides durable execution out of the box. The [persistence](/oss/javascript/langgraph/persistence) layer checkpoints state at each step, so a run interrupted by a failure, timeout, or [human-in-the-loop](/oss/javascript/langgraph/interrupts) pause resumes from its last recorded state without reprocessing previous steps. For long-running deep agents that spawn many subagents, this means a mid-run failure doesn't lose completed work.

![Durable execution: when a worker crashes mid-run, another worker picks the run up from the latest checkpoint](https://mintcdn.com/langchain-5e9cc07a/9oyV6nbtSbBRfaE1/oss/images/deepagents/production/durable-execution.png?fit=max\&auto=format\&n=9oyV6nbtSbBRfaE1\&q=85\&s=d3bfd69460769dba142c68c7a20ae43b)

Checkpointing also enables:

* **Indefinite [interrupts](/oss/javascript/langgraph/interrupts).** Human-in-the-loop workflows can pause for minutes or days and resume exactly where they left off.
* **[Time travel](/oss/javascript/langgraph/use-time-travel).** Every checkpointed step is a snapshot you can rewind to, letting you replay from an earlier state if something goes wrong.
* **Safe handling of sensitive operations.** For workflows involving payments or other irreversible actions, checkpoints provide an audit trail and a recovery point to inspect the exact state that led to an action.

> [!TIP]
>
> [LangSmith Agent Server](/langsmith/agent-server#persistence) configures a persistent checkpointer automatically. If you are self-hosting, see [persistence](/oss/javascript/langgraph/persistence) for setup instructions.

## Memory

Without memory, every conversation starts from scratch. Memory lets your agent retain information across conversations (user preferences, learned instructions, past experiences) so it can personalize its behavior over time. For an overview of memory types, see the [memory concepts guide](/oss/javascript/concepts/memory).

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
> Shared memory (assistant, user, or organization scope) is a vector for prompt injection. If one user can write to memory that another user's conversation reads, a malicious user could inject instructions into that shared state. Enforce read-only access where appropriate. For example, make organization-wide policies writable only through application code, not by the agent itself. Use [permissions](/oss/javascript/deepagents/permissions) to declaratively deny writes to shared paths, or [backend policy hooks](/oss/javascript/deepagents/backends#add-policy-hooks) for custom validation logic.

### Configuration

In Deep Agents, memory is stored as files in a virtual filesystem. By default, files are scoped to a single thread (conversation) and not shared across threads.
Otherwise, to share memory across threads, route a path like `/memories/` to a [StoreBackend](https://reference.langchain.com/javascript/deepagents/backends/StoreBackend) that writes to the LangGraph [Store](/langsmith/custom-store). Use a [CompositeBackend](https://reference.langchain.com/javascript/deepagents/backends/CompositeBackend) to give the agent both thread-scoped scratch space and cross-thread [long-term memory](/oss/javascript/deepagents/memory).

> [!NOTE]
>
> The `rt.serverInfo` and `rt.executionInfo` namespace patterns shown below require `deepagents>=1.9.0`.

> [tab] User (recommended)
>
> Namespace by `user_id`. Each user gets their own private memory. This is the recommended default since most applications deploy a single assistant.
>
> ```typescript src/agent.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { createDeepAgent, CompositeBackend, StateBackend, StoreBackend } from "deepagents";
>
> export const agent = createDeepAgent({
>   backend: new CompositeBackend(
>     new StateBackend(),
>     {
>       "/memories/": new StoreBackend({
>         namespace: (rt) => [
>           rt.serverInfo.assistantId,  // [!code highlight]
>           rt.serverInfo.user.identity,  // [!code highlight]
>         ],
>       }),
>     },
>   ),
>   systemPrompt: `You have persistent memory at /memories/.
>
>   Read /memories/instructions.txt at the start of each conversation for
>   accumulated knowledge and preferences. When you learn something that
>   should persist, update that file.`,
> });
> ```

> [tab] Assistant
>
> Namespace by `assistant_id`. Memory is shared across all users of the same assistant, so any user can read or update it. Use this for shared instructions or knowledge that applies to everyone using a given assistant (e.g., "always reply in formal tone").
>
> ```typescript src/agent.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { createDeepAgent, CompositeBackend, StateBackend, StoreBackend } from "deepagents";
>
> export const agent = createDeepAgent({
>   backend: new CompositeBackend(
>     new StateBackend(),
>     {
>       "/memories/": new StoreBackend({
>         namespace: (rt) => [rt.serverInfo.assistantId],  // [!code highlight]
>       }),
>     },
>   ),
> });
> ```

> [tab] User
>
> Namespace by `user_id` alone. Memory follows the user across all assistants. Use this for a global user profile (name, timezone, communication preferences) that should apply regardless of which assistant the user is talking to.
>
> ```typescript src/agent.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { createDeepAgent, CompositeBackend, StateBackend, StoreBackend } from "deepagents";
>
> export const agent = createDeepAgent({
>   backend: new CompositeBackend(
>     new StateBackend(),
>     {
>       "/memories/": new StoreBackend({
>         namespace: (rt) => [rt.serverInfo.user.identity],  // [!code highlight]
>       }),
>     },
>   ),
> });
> ```

> [tab] Organization
>
> Namespace by `org_id`. Memory is shared across all users and all assistants. Typically used for organization-wide policies (compliance rules, brand guidelines) that should be read-only for the agent. Write access should be restricted to application code to prevent prompt injection.
>
> ```typescript src/agent.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { createDeepAgent, CompositeBackend, StateBackend, StoreBackend } from "deepagents";
>
> export const agent = createDeepAgent({
>   backend: new CompositeBackend(
>     new StateBackend(),
>     {
>       "/memories/": new StoreBackend({
>         namespace: (rt) => [rt.context.orgId],
>       }),
>     },
>   ),
> });
> ```

You can also read and write to the store from your application code using the [Store API](/langsmith/custom-store). See [Advanced usage](/oss/javascript/deepagents/memory#advanced-usage) for examples.

For the full namespace factory API, see [namespace factories](/oss/javascript/deepagents/backends#namespace-factories). For memory patterns like self-improving instructions and knowledge bases, see [long-term memory](/oss/javascript/deepagents/memory).

## Execution environment

Locally, agents can read and write files on disk and run shell commands directly. In production, you need to think about isolation and persistence. The right setup depends on whether your agent needs to execute code:

* **Filesystem backends** are enough if your agent only reads and writes files. Choose a backend that matches your persistence needs: thread-scoped scratch space, cross-thread storage, or a mix of both.
* **Sandboxes** add an isolated container with an `execute` tool for running shell commands. Use a sandbox if your agent needs to run code, install packages, or do anything beyond file I/O.

### Filesystem

Choose a backend based on what needs to persist:

* [StateBackend](https://reference.langchain.com/javascript/deepagents/backends/StateBackend) (default): thread-scoped scratch space. Files persist across turns within a thread via your checkpointer but are not shared across threads. Checkpointed at every step, so avoid writing large files.
* [StoreBackend](https://reference.langchain.com/javascript/deepagents/backends/StoreBackend): cross-thread storage that survives across conversations. Scope with a [namespace factory](/oss/javascript/deepagents/backends#namespace-factories).
* [CompositeBackend](https://reference.langchain.com/javascript/deepagents/backends/CompositeBackend): mix both. Thread-scoped scratch space by default with cross-thread routes for specific paths like `/memories/`.

For the full list of backends and how to build custom ones, see [backends](/oss/javascript/deepagents/backends).

> [!WARNING]
>
> `FilesystemBackend` and `LocalShellBackend` access the host directly. Don't use them in deployed agents.

### Sandboxes

If your agent needs to run code (not just read and write files), use a [sandbox](/oss/javascript/deepagents/sandboxes). Sandboxes provide both a filesystem and an `execute` tool for running shell commands, all inside an isolated container. This isolation also protects your host: if the agent's code exhausts memory or crashes, only the sandbox is affected. Your server keeps running.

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
> ```typescript src/agent.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { createDeepAgent, LangSmithSandbox } from "deepagents";
> import { SandboxClient } from "langsmith/sandbox";
> import type { LangGraphRunnableConfig } from "@langchain/langgraph";
>
> const client = new SandboxClient();
>
> export async function agent(config: LangGraphRunnableConfig) {
>   const threadId = config.configurable?.thread_id as string;  // [!code highlight]
>   const sandboxName = `thread-${threadId}`;
>   const existing = (await client.listSandboxes()).filter(
>     (sb) => sb.name === sandboxName,
>   );
>   const lsSandbox =
>     existing[0] ??
>     (await client.createSandbox({
>       name: sandboxName,
>       idleTtlSeconds: 3600, // TTL: clean up when idle
>     }));
>   return createDeepAgent({
>     model: "google:gemini-4-hydrogen",
>     backend: new LangSmithSandbox({ sandbox: lsSandbox }),
>   });
> }
> ```

> [tab] Assistant-scoped
>
> All conversations share one sandbox. The [graph factory](/langsmith/graph-rebuild) reads the [assistant](/langsmith/assistants) ID from `config["configurable"]`, so every thread on the same assistant returns to the same environment. Files, installed packages, and cloned repositories persist across conversations.
>
> ```typescript src/agent.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { createDeepAgent, LangSmithSandbox } from "deepagents";
> import { SandboxClient } from "langsmith/sandbox";
> import type { LangGraphRunnableConfig } from "@langchain/langgraph";
>
> const client = new SandboxClient();
>
> export async function agent(config: LangGraphRunnableConfig) {
>   const assistantId = config.configurable?.assistant_id as string;  // [!code highlight]
>   const sandboxName = `assistant-${assistantId}`;
>   const existing = (await client.listSandboxes()).filter(
>     (sb) => sb.name === sandboxName,
>   );
>   const lsSandbox =
>     existing[0] ??
>     (await client.createSandbox({
>       name: sandboxName,
>     }));
>   return createDeepAgent({
>     model: "google:gemini-4-hydrogen",
>     backend: new LangSmithSandbox({ sandbox: lsSandbox }),
>   });
> }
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
> ```typescript client.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { Client } from "@langchain/langgraph-sdk";
>
> const client = new Client({ apiUrl: "<DEPLOYMENT_URL>", apiKey: "<LANGSMITH_API_KEY>" });
>
> // Conversation 1: install pandas and analyze data
> const thread1 = await client.threads.create();
> for await (const chunk of client.runs.stream(
>   thread1.thread_id,
>   "agent",
>   { input: { messages: [{ role: "human", content: "Install pandas and analyze sales_data.csv" }] } },
> )) {
>   console.log(chunk.data);
> }
>
> // Follow-up in the same conversation — pandas is still installed
> for await (const chunk of client.runs.stream(
>   thread1.thread_id,
>   "agent",
>   { input: { messages: [{ role: "human", content: "Now plot the results" }] } },
> )) {
>   console.log(chunk.data);
> }
>
> // Conversation 2: fresh sandbox — pandas is NOT installed, no files from conversation 1
> const thread2 = await client.threads.create();
> for await (const chunk of client.runs.stream(
>   thread2.thread_id,
>   "agent",
>   { input: { messages: [{ role: "human", content: "What packages are installed?" }] } },
> )) {
>   console.log(chunk.data);
> }
> ```

> [tab] Assistant-scoped
>
> All threads share one sandbox. This is useful when the sandbox has state that's expensive to recreate, such as a cloned repo, installed dependencies, or build artifacts. Any conversation on the same assistant picks up where the last one left off without repeating setup.
>
> ```typescript client.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { Client } from "@langchain/langgraph-sdk";
>
> const client = new Client({ apiUrl: "<DEPLOYMENT_URL>", apiKey: "<LANGSMITH_API_KEY>" });
>
> // Conversation 1: clone and set up the project
> const thread1 = await client.threads.create();
> for await (const chunk of client.runs.stream(
>   thread1.thread_id,
>   "agent",
>   { input: { messages: [{ role: "human", content: "Clone https://github.com/org/repo and install dependencies" }] } },
> )) {
>   console.log(chunk.data);
> }
>
> // Conversation 2: repo and dependencies are still there
> const thread2 = await client.threads.create();
> for await (const chunk of client.runs.stream(
>   thread2.thread_id,
>   "agent",
>   { input: { messages: [{ role: "human", content: "Run the test suite and fix any failures" }] } },
> )) {
>   console.log(chunk.data);
> }
> ```

#### File transfers

Sandboxes are isolated containers, so your application code can't directly access files inside them. Use `upload_files()` and `download_files()` to move data across the sandbox boundary:

* **Seed the sandbox before the agent runs**: upload user files, [skill](/oss/javascript/deepagents/skills) scripts, configuration, or [persistent memories](/oss/javascript/deepagents/memory) so the agent has what it needs from the start
* **Retrieve results after the agent finishes**: download generated artifacts (reports, plots, exports) and sync updated memories back for future conversations

For provider-specific file transfer examples, see [working with files](/oss/javascript/deepagents/sandboxes#working-with-files). For provider setup, security, and lifecycle patterns, see the full [sandboxes guide](/oss/javascript/deepagents/sandboxes).

> [accordion] Example: syncing skills and memories with custom middleware
>
> [Skill](/oss/javascript/deepagents/skills) scripts that the agent needs to execute must be uploaded into the sandbox before the agent runs. You may also want to sync [memories](/oss/javascript/deepagents/memory) so the agent can read and update them inside the container. Use [custom middleware](/oss/javascript/langchain/middleware/custom) with `before_agent` and `after_agent` hooks to move files across the sandbox boundary:
>
> ```ts Google theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { createMiddleware } from "langchain";
> import {
>   createDeepAgent,
>   CompositeBackend,
>   LangSmithSandbox,
>   StoreBackend,
> } from "deepagents";
> import { SandboxClient } from "langsmith/sandbox";
>
> function safeFilename(key: string): string {
>   const name = key.split("/").pop()!;
>   if (name.includes("..") || /[*?]/.test(name)) {
>     throw new Error(`Invalid key: ${key}`);
>   }
>   return name;
> }
>
> // Call the sandbox directly. CompositeBackend routes /skills/ and /memories/
> // to StoreBackend, so uploadFiles on the composite would write back to the
> // store instead of seeding the container.
> const createSandboxSyncMiddleware = (sandbox: LangSmithSandbox) => {
>   return createMiddleware({
>     name: "SandboxSyncMiddleware",
>     beforeAgent: async (state, runtime) => {
>       // Upload skill scripts and memories into the sandbox
>       const userId = runtime.serverInfo.user.identity; // [!code highlight]
>       const store = runtime.store;
>       const encoder = new TextEncoder();
>       const files: [string, Uint8Array][] = [];
>       for (const item of await store.search(["skills", userId])) {
>         const name = safeFilename(item.key);
>         files.push([`/skills/${name}`, encoder.encode(item.value.content)]);
>       }
>       for (const item of await store.search(["memories", userId])) {
>         const name = safeFilename(item.key);
>         files.push([`/memories/${name}`, encoder.encode(item.value.content)]);
>       }
>       if (files.length > 0) {
>         await sandbox.uploadFiles(files);
>       }
>     },
>     afterAgent: async (state, runtime) => {
>       // Sync updated memories back to the store
>       const userId = runtime.serverInfo.user.identity; // [!code highlight]
>       const store = runtime.store;
>       const items = await store.search(["memories", userId]);
>       const results = await sandbox.downloadFiles(
>         items.map((item) => `/memories/${item.key}`),
>       );
>       const decoder = new TextDecoder();
>       for (const result of results) {
>         if (result.content) {
>           await store.put(
>             ["memories", userId],
>             result.path.split("/").pop()!,
>             { content: decoder.decode(result.content) },
>           );
>         }
>       }
>     },
>   });
> };
>
> const client = new SandboxClient();
> const lsSandbox = await client.createSandbox();
> const sandboxBackend = new LangSmithSandbox({ sandbox: lsSandbox });
>
> const backend = new CompositeBackend(sandboxBackend, {
>   "/skills/": new StoreBackend({
>     namespace: (rt) => ["skills", rt.serverInfo.user.identity], // [!code highlight]
>   }),
>   "/memories/": new StoreBackend({
>     namespace: (rt) => ["memories", rt.serverInfo.user.identity], // [!code highlight]
>   }),
> });
>
> export const agent = await createDeepAgent({
>   model: "google:gemini-4-hydrogen",
>   backend,
>   middleware: [createSandboxSyncMiddleware(sandboxBackend)],
> });
> ```
>
> ```ts OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { createMiddleware } from "langchain";
> import {
>   createDeepAgent,
>   CompositeBackend,
>   LangSmithSandbox,
>   StoreBackend,
> } from "deepagents";
> import { SandboxClient } from "langsmith/sandbox";
>
> function safeFilename(key: string): string {
>   const name = key.split("/").pop()!;
>   if (name.includes("..") || /[*?]/.test(name)) {
>     throw new Error(`Invalid key: ${key}`);
>   }
>   return name;
> }
>
> // Call the sandbox directly. CompositeBackend routes /skills/ and /memories/
> // to StoreBackend, so uploadFiles on the composite would write back to the
> // store instead of seeding the container.
> const createSandboxSyncMiddleware = (sandbox: LangSmithSandbox) => {
>   return createMiddleware({
>     name: "SandboxSyncMiddleware",
>     beforeAgent: async (state, runtime) => {
>       // Upload skill scripts and memories into the sandbox
>       const userId = runtime.serverInfo.user.identity; // [!code highlight]
>       const store = runtime.store;
>       const encoder = new TextEncoder();
>       const files: [string, Uint8Array][] = [];
>       for (const item of await store.search(["skills", userId])) {
>         const name = safeFilename(item.key);
>         files.push([`/skills/${name}`, encoder.encode(item.value.content)]);
>       }
>       for (const item of await store.search(["memories", userId])) {
>         const name = safeFilename(item.key);
>         files.push([`/memories/${name}`, encoder.encode(item.value.content)]);
>       }
>       if (files.length > 0) {
>         await sandbox.uploadFiles(files);
>       }
>     },
>     afterAgent: async (state, runtime) => {
>       // Sync updated memories back to the store
>       const userId = runtime.serverInfo.user.identity; // [!code highlight]
>       const store = runtime.store;
>       const items = await store.search(["memories", userId]);
>       const results = await sandbox.downloadFiles(
>         items.map((item) => `/memories/${item.key}`),
>       );
>       const decoder = new TextDecoder();
>       for (const result of results) {
>         if (result.content) {
>           await store.put(
>             ["memories", userId],
>             result.path.split("/").pop()!,
>             { content: decoder.decode(result.content) },
>           );
>         }
>       }
>     },
>   });
> };
>
> const client = new SandboxClient();
> const lsSandbox = await client.createSandbox();
> const sandboxBackend = new LangSmithSandbox({ sandbox: lsSandbox });
>
> const backend = new CompositeBackend(sandboxBackend, {
>   "/skills/": new StoreBackend({
>     namespace: (rt) => ["skills", rt.serverInfo.user.identity], // [!code highlight]
>   }),
>   "/memories/": new StoreBackend({
>     namespace: (rt) => ["memories", rt.serverInfo.user.identity], // [!code highlight]
>   }),
> });
>
> export const agent = await createDeepAgent({
>   model: "openai:gpt-6.1-sol",
>   backend,
>   middleware: [createSandboxSyncMiddleware(sandboxBackend)],
> });
> ```
>
> ```ts Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { createMiddleware } from "langchain";
> import {
>   createDeepAgent,
>   CompositeBackend,
>   LangSmithSandbox,
>   StoreBackend,
> } from "deepagents";
> import { SandboxClient } from "langsmith/sandbox";
>
> function safeFilename(key: string): string {
>   const name = key.split("/").pop()!;
>   if (name.includes("..") || /[*?]/.test(name)) {
>     throw new Error(`Invalid key: ${key}`);
>   }
>   return name;
> }
>
> // Call the sandbox directly. CompositeBackend routes /skills/ and /memories/
> // to StoreBackend, so uploadFiles on the composite would write back to the
> // store instead of seeding the container.
> const createSandboxSyncMiddleware = (sandbox: LangSmithSandbox) => {
>   return createMiddleware({
>     name: "SandboxSyncMiddleware",
>     beforeAgent: async (state, runtime) => {
>       // Upload skill scripts and memories into the sandbox
>       const userId = runtime.serverInfo.user.identity; // [!code highlight]
>       const store = runtime.store;
>       const encoder = new TextEncoder();
>       const files: [string, Uint8Array][] = [];
>       for (const item of await store.search(["skills", userId])) {
>         const name = safeFilename(item.key);
>         files.push([`/skills/${name}`, encoder.encode(item.value.content)]);
>       }
>       for (const item of await store.search(["memories", userId])) {
>         const name = safeFilename(item.key);
>         files.push([`/memories/${name}`, encoder.encode(item.value.content)]);
>       }
>       if (files.length > 0) {
>         await sandbox.uploadFiles(files);
>       }
>     },
>     afterAgent: async (state, runtime) => {
>       // Sync updated memories back to the store
>       const userId = runtime.serverInfo.user.identity; // [!code highlight]
>       const store = runtime.store;
>       const items = await store.search(["memories", userId]);
>       const results = await sandbox.downloadFiles(
>         items.map((item) => `/memories/${item.key}`),
>       );
>       const decoder = new TextDecoder();
>       for (const result of results) {
>         if (result.content) {
>           await store.put(
>             ["memories", userId],
>             result.path.split("/").pop()!,
>             { content: decoder.decode(result.content) },
>           );
>         }
>       }
>     },
>   });
> };
>
> const client = new SandboxClient();
> const lsSandbox = await client.createSandbox();
> const sandboxBackend = new LangSmithSandbox({ sandbox: lsSandbox });
>
> const backend = new CompositeBackend(sandboxBackend, {
>   "/skills/": new StoreBackend({
>     namespace: (rt) => ["skills", rt.serverInfo.user.identity], // [!code highlight]
>   }),
>   "/memories/": new StoreBackend({
>     namespace: (rt) => ["memories", rt.serverInfo.user.identity], // [!code highlight]
>   }),
> });
>
> export const agent = await createDeepAgent({
>   model: "anthropic:claude-sonnet-5",
>   backend,
>   middleware: [createSandboxSyncMiddleware(sandboxBackend)],
> });
> ```
>
> ```ts OpenRouter theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { createMiddleware } from "langchain";
> import {
>   createDeepAgent,
>   CompositeBackend,
>   LangSmithSandbox,
>   StoreBackend,
> } from "deepagents";
> import { SandboxClient } from "langsmith/sandbox";
>
> function safeFilename(key: string): string {
>   const name = key.split("/").pop()!;
>   if (name.includes("..") || /[*?]/.test(name)) {
>     throw new Error(`Invalid key: ${key}`);
>   }
>   return name;
> }
>
> // Call the sandbox directly. CompositeBackend routes /skills/ and /memories/
> // to StoreBackend, so uploadFiles on the composite would write back to the
> // store instead of seeding the container.
> const createSandboxSyncMiddleware = (sandbox: LangSmithSandbox) => {
>   return createMiddleware({
>     name: "SandboxSyncMiddleware",
>     beforeAgent: async (state, runtime) => {
>       // Upload skill scripts and memories into the sandbox
>       const userId = runtime.serverInfo.user.identity; // [!code highlight]
>       const store = runtime.store;
>       const encoder = new TextEncoder();
>       const files: [string, Uint8Array][] = [];
>       for (const item of await store.search(["skills", userId])) {
>         const name = safeFilename(item.key);
>         files.push([`/skills/${name}`, encoder.encode(item.value.content)]);
>       }
>       for (const item of await store.search(["memories", userId])) {
>         const name = safeFilename(item.key);
>         files.push([`/memories/${name}`, encoder.encode(item.value.content)]);
>       }
>       if (files.length > 0) {
>         await sandbox.uploadFiles(files);
>       }
>     },
>     afterAgent: async (state, runtime) => {
>       // Sync updated memories back to the store
>       const userId = runtime.serverInfo.user.identity; // [!code highlight]
>       const store = runtime.store;
>       const items = await store.search(["memories", userId]);
>       const results = await sandbox.downloadFiles(
>         items.map((item) => `/memories/${item.key}`),
>       );
>       const decoder = new TextDecoder();
>       for (const result of results) {
>         if (result.content) {
>           await store.put(
>             ["memories", userId],
>             result.path.split("/").pop()!,
>             { content: decoder.decode(result.content) },
>           );
>         }
>       }
>     },
>   });
> };
>
> const client = new SandboxClient();
> const lsSandbox = await client.createSandbox();
> const sandboxBackend = new LangSmithSandbox({ sandbox: lsSandbox });
>
> const backend = new CompositeBackend(sandboxBackend, {
>   "/skills/": new StoreBackend({
>     namespace: (rt) => ["skills", rt.serverInfo.user.identity], // [!code highlight]
>   }),
>   "/memories/": new StoreBackend({
>     namespace: (rt) => ["memories", rt.serverInfo.user.identity], // [!code highlight]
>   }),
> });
>
> export const agent = await createDeepAgent({
>   model: "openrouter:z-ai/glm-5.2",
>   backend,
>   middleware: [createSandboxSyncMiddleware(sandboxBackend)],
> });
> ```
>
> ```ts Fireworks theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { createMiddleware } from "langchain";
> import {
>   createDeepAgent,
>   CompositeBackend,
>   LangSmithSandbox,
>   StoreBackend,
> } from "deepagents";
> import { SandboxClient } from "langsmith/sandbox";
>
> function safeFilename(key: string): string {
>   const name = key.split("/").pop()!;
>   if (name.includes("..") || /[*?]/.test(name)) {
>     throw new Error(`Invalid key: ${key}`);
>   }
>   return name;
> }
>
> // Call the sandbox directly. CompositeBackend routes /skills/ and /memories/
> // to StoreBackend, so uploadFiles on the composite would write back to the
> // store instead of seeding the container.
> const createSandboxSyncMiddleware = (sandbox: LangSmithSandbox) => {
>   return createMiddleware({
>     name: "SandboxSyncMiddleware",
>     beforeAgent: async (state, runtime) => {
>       // Upload skill scripts and memories into the sandbox
>       const userId = runtime.serverInfo.user.identity; // [!code highlight]
>       const store = runtime.store;
>       const encoder = new TextEncoder();
>       const files: [string, Uint8Array][] = [];
>       for (const item of await store.search(["skills", userId])) {
>         const name = safeFilename(item.key);
>         files.push([`/skills/${name}`, encoder.encode(item.value.content)]);
>       }
>       for (const item of await store.search(["memories", userId])) {
>         const name = safeFilename(item.key);
>         files.push([`/memories/${name}`, encoder.encode(item.value.content)]);
>       }
>       if (files.length > 0) {
>         await sandbox.uploadFiles(files);
>       }
>     },
>     afterAgent: async (state, runtime) => {
>       // Sync updated memories back to the store
>       const userId = runtime.serverInfo.user.identity; // [!code highlight]
>       const store = runtime.store;
>       const items = await store.search(["memories", userId]);
>       const results = await sandbox.downloadFiles(
>         items.map((item) => `/memories/${item.key}`),
>       );
>       const decoder = new TextDecoder();
>       for (const result of results) {
>         if (result.content) {
>           await store.put(
>             ["memories", userId],
>             result.path.split("/").pop()!,
>             { content: decoder.decode(result.content) },
>           );
>         }
>       }
>     },
>   });
> };
>
> const client = new SandboxClient();
> const lsSandbox = await client.createSandbox();
> const sandboxBackend = new LangSmithSandbox({ sandbox: lsSandbox });
>
> const backend = new CompositeBackend(sandboxBackend, {
>   "/skills/": new StoreBackend({
>     namespace: (rt) => ["skills", rt.serverInfo.user.identity], // [!code highlight]
>   }),
>   "/memories/": new StoreBackend({
>     namespace: (rt) => ["memories", rt.serverInfo.user.identity], // [!code highlight]
>   }),
> });
>
> export const agent = await createDeepAgent({
>   model: "fireworks:accounts/fireworks/models/glm-5p2",
>   backend,
>   middleware: [createSandboxSyncMiddleware(sandboxBackend)],
> });
> ```
>
> ```ts Baseten theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { createMiddleware } from "langchain";
> import {
>   createDeepAgent,
>   CompositeBackend,
>   LangSmithSandbox,
>   StoreBackend,
> } from "deepagents";
> import { SandboxClient } from "langsmith/sandbox";
>
> function safeFilename(key: string): string {
>   const name = key.split("/").pop()!;
>   if (name.includes("..") || /[*?]/.test(name)) {
>     throw new Error(`Invalid key: ${key}`);
>   }
>   return name;
> }
>
> // Call the sandbox directly. CompositeBackend routes /skills/ and /memories/
> // to StoreBackend, so uploadFiles on the composite would write back to the
> // store instead of seeding the container.
> const createSandboxSyncMiddleware = (sandbox: LangSmithSandbox) => {
>   return createMiddleware({
>     name: "SandboxSyncMiddleware",
>     beforeAgent: async (state, runtime) => {
>       // Upload skill scripts and memories into the sandbox
>       const userId = runtime.serverInfo.user.identity; // [!code highlight]
>       const store = runtime.store;
>       const encoder = new TextEncoder();
>       const files: [string, Uint8Array][] = [];
>       for (const item of await store.search(["skills", userId])) {
>         const name = safeFilename(item.key);
>         files.push([`/skills/${name}`, encoder.encode(item.value.content)]);
>       }
>       for (const item of await store.search(["memories", userId])) {
>         const name = safeFilename(item.key);
>         files.push([`/memories/${name}`, encoder.encode(item.value.content)]);
>       }
>       if (files.length > 0) {
>         await sandbox.uploadFiles(files);
>       }
>     },
>     afterAgent: async (state, runtime) => {
>       // Sync updated memories back to the store
>       const userId = runtime.serverInfo.user.identity; // [!code highlight]
>       const store = runtime.store;
>       const items = await store.search(["memories", userId]);
>       const results = await sandbox.downloadFiles(
>         items.map((item) => `/memories/${item.key}`),
>       );
>       const decoder = new TextDecoder();
>       for (const result of results) {
>         if (result.content) {
>           await store.put(
>             ["memories", userId],
>             result.path.split("/").pop()!,
>             { content: decoder.decode(result.content) },
>           );
>         }
>       }
>     },
>   });
> };
>
> const client = new SandboxClient();
> const lsSandbox = await client.createSandbox();
> const sandboxBackend = new LangSmithSandbox({ sandbox: lsSandbox });
>
> const backend = new CompositeBackend(sandboxBackend, {
>   "/skills/": new StoreBackend({
>     namespace: (rt) => ["skills", rt.serverInfo.user.identity], // [!code highlight]
>   }),
>   "/memories/": new StoreBackend({
>     namespace: (rt) => ["memories", rt.serverInfo.user.identity], // [!code highlight]
>   }),
> });
>
> export const agent = await createDeepAgent({
>   model: "baseten:zai-org/GLM-5.2",
>   backend,
>   middleware: [createSandboxSyncMiddleware(sandboxBackend)],
> });
> ```
>
> ```ts Ollama theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { createMiddleware } from "langchain";
> import {
>   createDeepAgent,
>   CompositeBackend,
>   LangSmithSandbox,
>   StoreBackend,
> } from "deepagents";
> import { SandboxClient } from "langsmith/sandbox";
>
> function safeFilename(key: string): string {
>   const name = key.split("/").pop()!;
>   if (name.includes("..") || /[*?]/.test(name)) {
>     throw new Error(`Invalid key: ${key}`);
>   }
>   return name;
> }
>
> // Call the sandbox directly. CompositeBackend routes /skills/ and /memories/
> // to StoreBackend, so uploadFiles on the composite would write back to the
> // store instead of seeding the container.
> const createSandboxSyncMiddleware = (sandbox: LangSmithSandbox) => {
>   return createMiddleware({
>     name: "SandboxSyncMiddleware",
>     beforeAgent: async (state, runtime) => {
>       // Upload skill scripts and memories into the sandbox
>       const userId = runtime.serverInfo.user.identity; // [!code highlight]
>       const store = runtime.store;
>       const encoder = new TextEncoder();
>       const files: [string, Uint8Array][] = [];
>       for (const item of await store.search(["skills", userId])) {
>         const name = safeFilename(item.key);
>         files.push([`/skills/${name}`, encoder.encode(item.value.content)]);
>       }
>       for (const item of await store.search(["memories", userId])) {
>         const name = safeFilename(item.key);
>         files.push([`/memories/${name}`, encoder.encode(item.value.content)]);
>       }
>       if (files.length > 0) {
>         await sandbox.uploadFiles(files);
>       }
>     },
>     afterAgent: async (state, runtime) => {
>       // Sync updated memories back to the store
>       const userId = runtime.serverInfo.user.identity; // [!code highlight]
>       const store = runtime.store;
>       const items = await store.search(["memories", userId]);
>       const results = await sandbox.downloadFiles(
>         items.map((item) => `/memories/${item.key}`),
>       );
>       const decoder = new TextDecoder();
>       for (const result of results) {
>         if (result.content) {
>           await store.put(
>             ["memories", userId],
>             result.path.split("/").pop()!,
>             { content: decoder.decode(result.content) },
>           );
>         }
>       }
>     },
>   });
> };
>
> const client = new SandboxClient();
> const lsSandbox = await client.createSandbox();
> const sandboxBackend = new LangSmithSandbox({ sandbox: lsSandbox });
>
> const backend = new CompositeBackend(sandboxBackend, {
>   "/skills/": new StoreBackend({
>     namespace: (rt) => ["skills", rt.serverInfo.user.identity], // [!code highlight]
>   }),
>   "/memories/": new StoreBackend({
>     namespace: (rt) => ["memories", rt.serverInfo.user.identity], // [!code highlight]
>   }),
> });
>
> export const agent = await createDeepAgent({
>   model: "ollama:north-mini-code-1.0",
>   backend,
>   middleware: [createSandboxSyncMiddleware(sandboxBackend)],
> });
> ```
>
> ```ts Vercel AI Gateway theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { ChatOpenAI } from "@langchain/openai";
> import { createMiddleware } from "langchain";
> import {
>   createDeepAgent,
>   CompositeBackend,
>   LangSmithSandbox,
>   StoreBackend,
> } from "deepagents";
> import { SandboxClient } from "langsmith/sandbox";
>
> const gatewayModel = new ChatOpenAI({
>   model: "anthropic/claude-sonnet-5",
>   apiKey: process.env.AI_GATEWAY_API_KEY,
>   configuration: {
>     baseURL: "https://ai-gateway.vercel.sh/v1",
>   },
> });
>
> function safeFilename(key: string): string {
>   const name = key.split("/").pop()!;
>   if (name.includes("..") || /[*?]/.test(name)) {
>     throw new Error(`Invalid key: ${key}`);
>   }
>   return name;
> }
>
> // Call the sandbox directly. CompositeBackend routes /skills/ and /memories/
> // to StoreBackend, so uploadFiles on the composite would write back to the
> // store instead of seeding the container.
> const createSandboxSyncMiddleware = (sandbox: LangSmithSandbox) => {
>   return createMiddleware({
>     name: "SandboxSyncMiddleware",
>     beforeAgent: async (state, runtime) => {
>       // Upload skill scripts and memories into the sandbox
>       const userId = runtime.serverInfo.user.identity; // [!code highlight]
>       const store = runtime.store;
>       const encoder = new TextEncoder();
>       const files: [string, Uint8Array][] = [];
>       for (const item of await store.search(["skills", userId])) {
>         const name = safeFilename(item.key);
>         files.push([`/skills/${name}`, encoder.encode(item.value.content)]);
>       }
>       for (const item of await store.search(["memories", userId])) {
>         const name = safeFilename(item.key);
>         files.push([`/memories/${name}`, encoder.encode(item.value.content)]);
>       }
>       if (files.length > 0) {
>         await sandbox.uploadFiles(files);
>       }
>     },
>     afterAgent: async (state, runtime) => {
>       // Sync updated memories back to the store
>       const userId = runtime.serverInfo.user.identity; // [!code highlight]
>       const store = runtime.store;
>       const items = await store.search(["memories", userId]);
>       const results = await sandbox.downloadFiles(
>         items.map((item) => `/memories/${item.key}`),
>       );
>       const decoder = new TextDecoder();
>       for (const result of results) {
>         if (result.content) {
>           await store.put(
>             ["memories", userId],
>             result.path.split("/").pop()!,
>             { content: decoder.decode(result.content) },
>           );
>         }
>       }
>     },
>   });
> };
>
> const client = new SandboxClient();
> const lsSandbox = await client.createSandbox();
> const sandboxBackend = new LangSmithSandbox({ sandbox: lsSandbox });
>
> const backend = new CompositeBackend(sandboxBackend, {
>   "/skills/": new StoreBackend({
>     namespace: (rt) => ["skills", rt.serverInfo.user.identity], // [!code highlight]
>   }),
>   "/memories/": new StoreBackend({
>     namespace: (rt) => ["memories", rt.serverInfo.user.identity], // [!code highlight]
>   }),
> });
>
> export const agent = await createDeepAgent({
>   model: gatewayModel,
>   backend,
>   middleware: [createSandboxSyncMiddleware(sandboxBackend)],
> });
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

[Permissions](/oss/javascript/deepagents/permissions) are declarative allow/deny rules that control which files and directories the agent can read or write. Use permissions to isolate the agent to a working directory, protect sensitive files, or enforce read-only memory. Rules are evaluated in declaration order, and the first matching rule wins.

### Fault tolerance

For rate limiting, retries, fallbacks, and error handling, see [Fault tolerance](/oss/javascript/deepagents/fault-tolerance).

### Data privacy

If your agent processes user input that might contain emails, credit card numbers, or other PII, you can detect and handle it before it reaches the model or gets stored in logs:

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent, piiMiddleware } from "langchain";

const agent = createAgent({
  model: "google:gemini-4-hydrogen",
  middleware: [
    piiMiddleware("email", { strategy: "redact", applyToInput: true }),
    piiMiddleware("credit_card", { strategy: "mask", applyToInput: true }),
  ],
});
```

Strategies include `redact` (replace with `[REDACTED_EMAIL]`), `mask` (partial masking like `****-****-****-1234`), `hash` (deterministic hash), and `block` (raise an error). You can also write custom detectors for domain-specific patterns.

See [piiMiddleware](https://reference.langchain.com/javascript/langchain/index/piiMiddleware) for the full configuration.

For the default Deep Agents middleware stack, see [Customization](/oss/javascript/deepagents/customization#middleware). For additional LangChain prebuilt middleware (retries, fallbacks, PII detection, and more), see [Prebuilt middleware](/oss/javascript/langchain/middleware/built-in).

## Frontend

Deep Agents use [`useStream`](/oss/javascript/langchain/frontend/overview) to connect your UI to the agent backend. [`useStream`](https://reference.langchain.com/javascript/langchain-react/index/useStream) is a React hook from `@langchain/react` that streams messages, subagent progress, and custom state from your agent in real time.

Locally, `useStream` points at `http://localhost:2024`. In production, point it at your [Agent Server](/langsmith/agent-server). A run keeps going on the server when the connection drops, so users do not lose progress. `useStream` reconnects up to `maxReconnectAttempts` times (5 by default), and a page that loads the thread again joins its running run. See [Join & rejoin streams](/oss/javascript/langchain/frontend/join-rejoin).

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

For UI patterns specific to deep agents, such as subagent cards, todo lists, and custom state rendering, see the [frontend guide](/oss/javascript/deepagents/frontend/overview).

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/deepagents/going-to-production.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).