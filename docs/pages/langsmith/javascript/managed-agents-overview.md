<!-- langchain-docs: Managed Agents | https://docs.langchain.com/langsmith/javascript/managed-agents-overview -->

# Managed Agents

Build agents in Studio or in code while LangSmith runs the harness and runtime.

LangSmith Managed Agents is the simplest way to build and deploy production agents on LangSmith. You focus on what your agent does. LangSmith runs it. There are no servers to run and no infrastructure to wire together.

> [!NOTE]
>
> LangSmith Managed Agents is in [beta](/langsmith/release-stages) on [LangSmith Cloud](/langsmith/cloud), [Bring Your Own Cloud (BYOC)](/langsmith/byoc), and [self-hosted LangSmith v0.18 or later](/langsmith/javascript/managed-agents-deploy#select-a-self-hosted-instance). Use Managed Agents CLI and SDK v0.10 or later for BYOC and v0.11 or later for self-hosted.

## Quickstart

> [card] [Get started with Studio](/langsmith/build-an-agent)
>
> Describe an agent in Studio and let Engine draft its configuration.

> [card] [Get started locally](/langsmith/javascript/managed-agents-quickstart)
>
> Create and deploy your first code-defined agent with the `mda` CLI.

## Agent definition

A code-defined managed agent is a project folder that contains the business logic for its behavior:

When you upload this folder with the `mda` CLI, it runs on managed LangSmith infrastructure. You provide the business logic. LangSmith Managed Agents provides:

* **The Deep Agents harness**: The agent loop that plans, calls tools, manages a filesystem, and delegates to subagents. See [Deep Agents](/oss/javascript/deepagents/overview).
* **A managed runtime**: Every deployment runs on [LangSmith Agent Server](/langsmith/agent-server). You get the Agent Server API, threads, runs, streaming, and the [MCP endpoint](/langsmith/javascript/managed-agents-mcp-endpoint) without operating the server yourself.
* **Proactive runs**: [Memory](/langsmith/javascript/managed-agents-memory), [channels](/langsmith/javascript/managed-agents-channels), and [schedules](/langsmith/javascript/managed-agents-schedules) keep an agent useful between conversations. Schedules run digests, reminders, and check-ins without a user message.
* **Evals**: Opt-in [Harbor](https://www.harborframework.com/docs/tasks) tasks that test the agent. `mda evals init` sets up the workspace; results can record to LangSmith. See [Evals](/langsmith/javascript/managed-agents-evals).

![Your agent definition runs inside the Deep Agents harness, within a managed runtime that includes Agent Server, channels, memory, sandboxes, schedules, and connections. LangSmith adds traces, evals, and Engine.](https://mintcdn.com/langchain-5e9cc07a/thS4HkS_3Rt77iD3/images/managed-agents-overview-light.png?fit=max\&auto=format\&n=thS4HkS_3Rt77iD3\&q=85\&s=f45bd09f40c3d0b79ede5953a968c72d)

## Relationship to Deep Agents

LangSmith Managed Agents runs the open source [Deep Agents](/oss/javascript/deepagents/overview) harness rather than a second framework. The agent loop, filesystem tools, subagents, and skills are the same, so there is no second API to learn and an agent you already built keeps working.

Managed Agents adds the layer around the agent. The sandbox, durable memory, channels, and schedules above are declarations in a project file rather than services you build and operate. [Connections](/langsmith/javascript/managed-agents-connections) run OAuth, so end users authorize their own accounts instead of you provisioning credentials for each one. LangSmith hosts the result on [Agent Server](/langsmith/agent-server). In the code, the difference is narrower: who compiles the agent.

* [createDeepAgent](https://reference.langchain.com/javascript/deepagents/agent/createDeepAgent) returns a compiled agent. You run it, and you own the backend, store, checkpointer, and server around it.
* `defineDeepAgent` returns a definition. The `mda` CLI hands it to the managed runtime, which supplies those pieces along with memory, skills, and the system prompt, then compiles the agent with [createDeepAgent](https://reference.langchain.com/javascript/deepagents/agent/createDeepAgent).

So `defineDeepAgent` takes the same options minus the managed ones, plus a required static `name`. Every `define*` function works this way: declare what the agent needs, and leave the lifecycle to the runtime.

Start with Managed Agents to run production agents without managing infrastructure. For maximum flexibility with the same Deep Agents harness, use the [Deep Agents SDK](/oss/javascript/deepagents/overview#self-host-with-the-sdk) and host agents yourself, or run a custom [Agent Server](/langsmith/agent-server). For a side-by-side comparison and steps to convert an agent you already built, see [Move from Deep Agents](/langsmith/javascript/managed-agents-migrate).

## Next steps

> [card] [Patterns](/langsmith/javascript/managed-agents-patterns)
>
> Combine memory, schedules, Slack channels, and async subagents into working agents.

> [card] [Design agent template](/langsmith/javascript/managed-agents-design-agent)
>
> Deploy LangChain's open-source design agent to Slack.

> [card] [Persistent Agent template](https://github.com/langchain-samples/Persistent-Agent)
>
> Deploy the open-source persistent agent: memory-backed goals, Slack watching, overnight dreaming, and background subagents.

> [card] [Evals](/langsmith/javascript/managed-agents-evals)
>
> Develop Harbor evals with a coding agent and the langchain-eval-engineering skill.

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-overview.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).