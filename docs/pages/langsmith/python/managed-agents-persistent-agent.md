<!-- langchain-docs: Persistent Agent template | https://docs.langchain.com/langsmith/python/managed-agents-persistent-agent -->

# Persistent Agent template

An open-source, always-on, goal-oriented agent built on LangSmith Managed Agents with memory, browser use, playbooks, and background subagents.

The [Persistent Agent](https://github.com/langchain-samples/Persistent-Agent) is an open-source, always-on agent built on LangSmith Managed Agents. It is proactive and goal-oriented: it tracks goals in memory, checks in on an hourly heartbeat, and runs work in the background so your team stays unblocked.

> [!NOTE]
>
> LangSmith Managed Agents is in [beta](/langsmith/release-stages) on [LangSmith Cloud](/langsmith/cloud), [Bring Your Own Cloud (BYOC)](/langsmith/byoc), and [self-hosted LangSmith v0.18 or later](/langsmith/python/managed-agents-deploy#select-a-self-hosted-instance). Use Managed Agents CLI and SDK v0.10 or later for BYOC and v0.11 or later for self-hosted.

## What it does

* **Memory-backed goals**: The agent stores goals in [memory](/langsmith/python/managed-agents-memory) and reviews them on every heartbeat. Tell it what matters, and it tracks progress over time.
* **Hourly heartbeat**: A [schedule](/langsmith/python/managed-agents-schedules) wakes the agent every hour to advance goals and, rarely, offer a [playbook](/langsmith/python/managed-agents-playbooks) in Slack.
* **Overnight dreaming**: An overnight [schedule](/langsmith/python/managed-agents-dreaming) lets the agent reflect and reorganize memory without blocking a user thread.
* **Adoptable playbooks**: Users can adopt shared [playbooks](/langsmith/python/managed-agents-playbooks) and run recurring tasks on their own schedule with their own preferences.
* **Background subagents**: Long tasks run in [async subagents](/langsmith/python/managed-agents-subagents) so the main agent stays responsive in Slack.
* **Slack thread watching**: The agent [watches threads](/langsmith/python/managed-agents-watch-mode) it is active in and responds when a reply arrives.
* **Browser use and tools**: A per-person [browser](/langsmith/python/managed-agents-browser-use) keeps logins across conversations, and a [Tool Gateway](/langsmith/tool-gateway) kit supplies connected apps.

For deploy instructions and configuration, see the [repository README](https://github.com/langchain-samples/Persistent-Agent).

## See also

* [Persistent Agent repository](https://github.com/langchain-samples/Persistent-Agent)
* [Design agent template](/langsmith/python/managed-agents-design-agent)
* [Patterns](/langsmith/python/managed-agents-patterns)
* [Deploy a Managed Agents project](/langsmith/python/managed-agents-deploy)

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-persistent-agent.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).