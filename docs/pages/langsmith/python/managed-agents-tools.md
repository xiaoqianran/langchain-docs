<!-- langchain-docs: Add custom tools to Managed Agents | https://docs.langchain.com/langsmith/python/managed-agents-tools -->

# Add custom tools to Managed Agents

Define authored tools for managed agents projects.

Custom tools are application code the agent can call for fetching real-time data, querying databases, executing code, and taking actions. Unlike [instructions](/langsmith/python/managed-agents-instructions) and [skills](/langsmith/python/managed-agents-skills), LangSmith Managed Agents does not discover them automatically.

To load tools from a remote MCP server, see [Connect to MCP servers](/langsmith/python/managed-agents-mcp-connectors).

> [!NOTE]
>
> LangSmith Managed Agents is in [beta](/langsmith/release-stages) on [LangSmith Cloud](/langsmith/cloud), [Bring Your Own Cloud (BYOC)](/langsmith/byoc), and [self-hosted LangSmith v0.18 or later](/langsmith/python/managed-agents-deploy#select-a-self-hosted-instance). Use Managed Agents CLI and SDK v0.10 or later for BYOC and v0.11 or later for self-hosted.

Put authored tools under `tools/`, import them into the agent entry, and pass them to the agent definition:

```text theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
my-agent/
  agent.py
  tools/
    customer.py
```

For the full project layout, see [Project structure](/langsmith/python/managed-agents-project-structure).

To load tools from a remote MCP server without importing them into the agent entry, use an [MCP connector](/langsmith/python/managed-agents-mcp-connectors) instead.

MCP connectors are declared under `tools/` as well, so the `tools/mcp.py` file name is reserved for that declaration.

## Add a tool

Use authored tools for business logic, private APIs, database access, and other code that belongs in your agent project.

**1. Define a tool module**

```python tools/customer.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.tools import tool


@tool(parse_docstring=True)
def lookup_customer(customer_id: str) -> str:
    """Look up a customer record by ID.

    Args:
        customer_id: Customer ID from the CRM.
    """
    return f"Customer {customer_id} is on the enterprise plan."
```

Use clear, unique tool names to avoid collisions. For more about LangChain tool definitions, see [Tools](/oss/python/langchain/tools).

**2. Attach the tool to the agent**

Import the tool into the project-root agent entry and pass it in the `tools` list:

```python agent.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from managed_deepagents import define_deep_agent

from tools.customer import lookup_customer

agent = define_deep_agent(
    name="support-agent",
    model="openai:gpt-6.1-sol",
    tools=[lookup_customer],
)
```

Your imports should work the same way they do in a normal local Python project.

**3. Add human-in-the-loop (Optional)**

Pause the agent before sensitive tool calls so a person can approve, edit, or reject them.

Set `interrupt_on` in the agent definition, and optionally set `permissions` to gate tool and filesystem access:

```python agent.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from managed_deepagents import define_deep_agent

from tools.customer import lookup_customer

agent = define_deep_agent(
    name="support-agent",
    model="openai:gpt-6.1-sol",
    tools=[lookup_customer],
    interrupt_on={"lookup_customer": True},
)
```

The `interrupt_on` field applies the same interrupt behavior as LangChain's [human-in-the-loop middleware](/oss/python/langchain/guardrails#human-in-the-loop).

For decision types (approve, edit, reject), conditional interrupts, and permission rules, see the Deep Agents [Human-in-the-loop](/oss/python/deepagents/human-in-the-loop) and [Permissions](/oss/python/deepagents/permissions) guides.

To resume a paused run, see [Respond to an interrupt](#respond-to-an-interrupt).

To pause on a form your own tool posts in Slack instead, see [Agent-owned interrupts](/langsmith/python/managed-agents-agent-owned-interrupts).

For a full project that uses tools with Slack approval flows, see the [persistent agent template](https://github.com/langchain-samples/Persistent-Agent).

## Use secrets and context

A tool reads fixed configuration, such as a region or an endpoint URL, from an environment variable. Put local values in `.env` for `mda dev`. `mda deploy` forwards non-reserved `.env` values as hosted deployment secrets.

Credentials belong in a [connection](/langsmith/python/managed-agents-connections) instead. A connection keeps the value in your LangSmith workspace rather than the project. It can also resolve a different credential for each caller. See [Use tools that require authentication](#use-tools-that-require-authentication).

For per-run values such as request metadata or feature flags, see [Access runtime context](#access-runtime-context).

## Deployment

`mda dev` and `mda deploy` copy project files into the compiled build, including modules under `tools/`. Tools are not synced to Context Hub; they ship with the agent code.

## When to use tools

| Concept | Kind | How it reaches the agent |
| - | - | - |
| **Tools** | Application code | Import and pass in the agent definition |
| **[MCP connectors](/langsmith/python/managed-agents-mcp-connectors)** | Managed configuration | Declared in the MCP module under `tools/`; no import into the agent entry |
| **[Skills](/langsmith/python/managed-agents-skills)** | Managed context | Procedures the agent loads when relevant |
| **[Instructions](/langsmith/python/managed-agents-instructions)** | Managed context | Always-on system prompt |

For more information, see [Project structure](/langsmith/python/managed-agents-project-structure).

## Respond to an interrupt

When a run hits an interrupt, it pauses and waits for a human response before continuing.

* **During local development**, `mda dev` runs the agent in LangSmith Studio, which surfaces the interrupt so you can inspect the pending tool call and resume the run.
* **On a deployed agent**, resume the paused run through the Agent Server API with a `Command(resume=...)` payload. See [Human-in-the-loop using server API](/langsmith/add-human-in-the-loop).

Human-in-the-loop needs durable thread state to pause and resume. The managed runtime owns the checkpointer, so no extra setup is required.

## Use tools that require authentication

If a tool requires an API key or an OAuth token, resolve it at runtime with a [connection](/langsmith/python/managed-agents-connections). `connections.get(...)` takes the connection slug and the credential owner, and returns the credential as a string.

The second argument selects the owner. Pass `{"type": "agent"}` for one credential that the whole deployment shares, such as a team search key. Pass `{"type": "user"}` for the calling person's own credential, so the agent acts as them. For more information, see [Choose a credential owner](/langsmith/python/managed-agents-connections#choose-a-credential-owner).

This tool resolves the caller's own GitHub credential:

```python tools/get_github_user.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import httpx
from langchain.tools import tool
from managed_deepagents import connections


@tool
async def get_github_user() -> str:
    """Get the authenticated caller's GitHub login."""
    # Replace `frontend-github` with the name of your connection.
    access_token = await connections.get("frontend-github", {"type": "user"})
    async with httpx.AsyncClient(timeout=30.0) as client:
        response = await client.get(
            "https://api.github.com/user",
            headers={"Authorization": f"Bearer {access_token}"},
        )
        response.raise_for_status()
        return response.json()["login"]
```

A user-owned connection needs a grant from each caller. The first run for someone who has not authorized the service pauses on a [`credential_authorization_required` interrupt](/langsmith/python/managed-agents-connections#handle-the-authorization-interrupt). Slack and LangSmith Studio complete that interrupt for the caller.

Create the connection itself with `mda connections create`. For create modes, local development, and the authorization interrupt, see [Manage connections](/langsmith/python/managed-agents-connections).

## Access runtime context

For per-run values such as request metadata or feature flags, use the normal LangChain runtime context patterns for tools. See [how to access context from within your tools](/oss/python/langchain/tools#access-context).

For the caller, channel, and sandbox fields that LangSmith Managed Agents adds, see [Runtime](/langsmith/python/managed-agents-runtime).

To read or write files in the thread's sandbox from a tool, use `runtime.backend`. See [Read and write sandbox files from code](/langsmith/python/managed-agents-sandboxes#read-and-write-sandbox-files-from-code).

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-tools.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).