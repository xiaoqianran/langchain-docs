<!-- langchain-docs: Export a Studio agent | https://docs.langchain.com/langsmith/javascript/managed-agents-export-from-fleet -->

# Export a Studio agent

Export a no-code Studio or Fleet agent to a Python or TypeScript LangSmith Managed Agents project.

Export an agent [built in LangSmith Studio](/langsmith/build-an-agent) to a Python or TypeScript [LangSmith Managed Agents](/langsmith/javascript/managed-agents-overview) project. The original agent stays unchanged.

Export when you need to add custom tools or middleware, track changes in Git, or test locally before deploying.

This workflow also supports [Fleet agents](/langsmith/fleet/index).

> [!NOTE]
>
> LangSmith Managed Agents is in [beta](/langsmith/release-stages) on [LangSmith Cloud](/langsmith/cloud), [Bring Your Own Cloud (BYOC)](/langsmith/byoc), and [self-hosted LangSmith v0.18 or later](/langsmith/javascript/managed-agents-deploy#select-a-self-hosted-instance). Use Managed Agents CLI and SDK v0.10 or later for BYOC and v0.11 or later for self-hosted.

## Prerequisites

* A saved agent and access to its LangSmith workspace.
* The [LangSmith Managed Agents CLI](/langsmith/javascript/managed-agents-cli#install).
* Model provider and tool credentials.

> [!NOTE]
>
> Export requires Managed Agents CLI v0.10.7 or later.

## Export the agent

> [tab] Start from LangSmith
>
> To export from Studio:
>
> 1. Open the saved agent in LangSmith Studio.
> 2. Select **Continue in code** next to **Edit**. **Continue in code** appears only if you have **Edit** permission on the agent.
> 3. Select **For you**. Copy the command under **Create Project** and run it in your terminal.
>
>    ![For you tab in the Continue in code popover, showing the Create Project and Deploy commands.](https://mintcdn.com/langchain-5e9cc07a/thS4HkS_3Rt77iD3/images/managed-agents-studio-export-pane.png?fit=max\&auto=format\&n=thS4HkS_3Rt77iD3\&q=85\&s=d3a64e35e37a6d3762dc921724448e5a)

> [tab] Export from CLI
>
> Run the command for your project's language:
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npx managed-deepagents init my-agent \
>   --from '<AGENT_ID>' --workspace-id '<WORKSPACE_ID>'
> ```
>
> Use the values from the Studio command, or find:
>
> * **Agent ID**: The agent's [code snippets](/langsmith/fleet/code#1-get-the-agent-id-and-url).
>
> * **Workspace ID**: **Settings** > **General**.
>
> > [!NOTE]
> >
> > If your workspace is not in GCP US, set `LANGSMITH_ENDPOINT` to your region's API URL before you run the command. See [Select a SaaS region](/langsmith/javascript/managed-agents-deploy#select-a-saas-region).
>
> Sign in when prompted, or set `LANGSMITH_API_KEY`.

## Review the generated project

Read `FLEET_EXPORT.md` before running the project. It lists omissions, warnings, required connections, and post-deployment steps.

| Fleet configuration | Export result |
| - | - |
| Instructions and agent definition | `instructions.md` and `agent.py` or `agent.ts`. |
| Skills and subagents | Local files and definitions. Linked workspace skills become static copies; built-in runtime skills are omitted. |
| Tools and connections | Mapped declarations. Follow the report to configure connections. Fleet built-in tools are omitted. |
| Middleware and guardrails | Not exported. Replace guardrails before running. |
| Channels | A new custom Slack app. Shared Fleet Slack, Gmail, Outlook, and Teams channels are omitted. |
| Sandbox | A declaration where supported, without live files. Review access-profile and runtime warnings. |
| Schedules | Not exported. The report lists those visible to your account. |
| Memory | A declaration and any saved files under `fleet_export_files/memories/`. Upload files after deployment as directed by the report. |

Fleet's built-in skills provide guidance for tasks such as presentations and diagrams, not core agent functionality. The exported agent can still perform these tasks with suitable tools, without Fleet's workflow and formatting guidance.

The new deployment starts with empty memory. `mda deploy` does not upload memory contents; `fleet_export_files/` is excluded from Git because it can contain private data.

Export is a snapshot, not a live sync. Test model substitutions, tools, and other reported differences before deploying.

## Configure the project environment

Export does not save the source workspace and endpoint in the new project's `.env`. To keep using them, add:

```bash .env theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
LANGSMITH_ENDPOINT="<LANGSMITH_ENDPOINT>"
LANGSMITH_WORKSPACE_ID="<WORKSPACE_ID>"
```

Add any direct-provider credentials to `.env`. Gateway models use [workspace provider secrets](/langsmith/llm-gateway-provider-authentication#add-a-provider-key). See [CLI authentication](/langsmith/javascript/managed-agents-cli#authentication) for browser sign-in, API keys, and credential precedence.

With Managed Agents CLI v0.11.3 or later, use browser sign-in or a user-owned API key to set up a LangSmith-managed Slack app. You can use a service key to redeploy an existing Slack channel. See [Deploy the agent to Slack](/langsmith/javascript/managed-agents-channels-slack#deploy-the-agent).

> [!WARNING]
>
> Do not commit `.env`.

## Run and deploy

Follow [Develop locally](/langsmith/javascript/managed-agents-cli#develop-locally) to install dependencies and test the project, then [deploy it](/langsmith/javascript/managed-agents-deploy). Complete the connection and memory-upload steps in `FLEET_EXPORT.md` at the indicated stage.

Deploying the exported project lets you manage its own [Agent Server](/langsmith/agent-server) independently of the original agent. Use an unused agent name for the first deployment: deploying an existing name updates that Agent Server. Conversations, traces, sharing permissions, and saved tool logins do not transfer.

> [!WARNING]
>
> The original agent and its automation remain active. Review schedules and channels to avoid duplicate actions. An exported custom Slack app is separate from Fleet's app, and a paused source Slack channel exports as active. Remove the original channel when ready to stop Fleet from answering.

## See also

* [Use Fleet agents in code](/langsmith/fleet/code): Call the existing agent remotely or use the ZIP-based Python export.
* [LangSmith Managed Agents CLI reference](/langsmith/javascript/managed-agents-cli): Initialize, develop, and deploy projects.
* [Connections](/langsmith/javascript/managed-agents-connections): Configure tool credentials.

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-export-from-fleet.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).