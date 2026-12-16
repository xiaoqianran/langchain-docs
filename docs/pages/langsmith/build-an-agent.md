<!-- langchain-docs: Get started with Studio | https://docs.langchain.com/langsmith/build-an-agent -->

# Get started with Studio

Describe an agent in Studio, let Engine draft its configuration, then review, save, and test it without writing code.

Studio is the easiest way to build with [LangSmith Managed Agents](/langsmith/python/managed-agents-overview). You describe what the agent should do, [Engine](/langsmith/ask-engine) builds it.

The resulting [agent](/langsmith/agent-registry#agent) can be edited in the UI or in code later on. To start with code, see [Get started locally](/langsmith/python/managed-agents-quickstart).

Creating an agent requires the `fleet-agents:create` [permission](/langsmith/fleet/access-and-oversight), which covers all no-code agents, including those built in Studio. Without it, Studio shows "Ask a workspace admin for permission to create agents."

To build an agent in Studio:

**1. Start a new agent**

In LangSmith, with **All agents** selected, click [**Studio**](https://smith.langchain.com/studio/connect) in the left navigation, then click **Build a new agent**.

You can also open the **Build an agent** screen from the [new agent menu](/langsmith/create-an-agent#start-from-the-new-agent-menu): under **Build**, click **Without code**.

![The Build an agent screen in Studio, with a prompt box that reads Build me an agent that, a model menu, a send icon, six template cards, and a Build in code button.](https://mintcdn.com/langchain-5e9cc07a/tGosUF7lrl5yN4aT/langsmith/images/studio-build-an-agent-light.png?fit=max\&auto=format\&n=tGosUF7lrl5yN4aT\&q=85\&s=bd96253e330d772b8676187a7f81615c)

**2. Describe the agent**

In the box that reads "Build me an agent that…", describe what the agent should do. To start from an example, click a template card.

(Optional) Select the model Engine uses to draft the agent. This choice applies to drafting with Engine only. You configure the agent's own model later.

The prompt accepts up to 8,000 characters. Template cards are **Schedule manager**, **Slides designer**, **Support triage**, **Project manager**, **Deep researcher**, and **Data analyst**. Each card lists the apps its agent uses, fills in the prompt, and you can edit it before you send it. From the model menu in the bottom-left corner of the box, **Auto** uses the LangSmith-hosted model when it is available. Otherwise, the menu starts on your workspace's default model for Engine. You set the agent's own model in the Basics step of the configuration.

To build the agent in code instead, click **Build in code** below the template cards. It opens the **Build with code** pane, which offers [LangSmith Managed Agents](/langsmith/python/managed-agents-overview) hosted by LangSmith, or the open source frameworks to host yourself. For more information, see [Create an agent](/langsmith/create-an-agent#start-from-the-new-agent-menu).

**3. Generate the draft**

Click the **Build with AI**  icon.

LangSmith now creates the agent and opens its configuration.

> [!NOTE]
>
> The agent exists from this point, even if you have not clicked **Finish**. To remove it, click **Cancel**, then **Delete agent**.

Engine drafts the agent's name, description, and instructions first. Once all three are filled in, LangSmith creates the agent and opens its configuration at the **Instructions** step. The agent appears in the agent list and the agent switcher for everyone in the workspace. If you leave the page without clicking **Cancel**, the agent stays in the workspace.

If Engine stops before the name, description, and instructions are filled in, click **Retry** to send your original prompt again. **Retry** appears only before the agent is created, so retrying does not create a second agent.

Engine then suggests the remaining steps one at a time: connections, channels, and schedules. You can also edit any step directly.

To leave without keeping the agent, click **Cancel**. Because the agent already exists, the **Cancel agent creation?** dialog asks you to confirm **Delete agent** or **Keep building**. If you cancel before Engine finishes the first draft, the dialog offers **Discard and leave** instead of **Delete agent**, and nothing is created.

**4. Configure the agent**

You can edit the agent from the configuration screen.

The **Configure agent** view lists the configuration as steps:

* **Basics**: The agent's **Name**, a **Description** of what it does, and the **Model** that powers its responses. The name is the label you see in the agent switcher. The **Model** list shows the same models that are enabled for [Fleet](/langsmith/fleet/manage-agent-settings#change-the-model).
* **Instructions**: What the agent should do and how it should work.
* **Connections**: The apps and tools the agent can use, added with **Add connection**. Details follow the list.
* **Channels**: Where people can chat with the agent, added with **Add channel**. The options are Slack, Gmail, Outlook, and Microsoft Teams. Microsoft Teams carries an **Admin** badge and is available only for agents with shared connections. Studio saves channel setup separately from the rest of the configuration. For more information, see [Channels](/langsmith/fleet/channels).
* **Schedules**: The [scheduled runs](/langsmith/fleet/schedules) the agent makes on its own, added with **Add schedule**.

When you edit an existing agent, the view also shows **Skills** and **Memory**. For more information, see [Skills](/langsmith/fleet/skills).

In **Connections**, the **Connection Type** heading shows whose accounts the agent uses:

* **Shared** (fixed credentials): Everyone uses one set of connected accounts.
* **Per-user** (user credentials): Each person connects their own accounts.

Studio creates new agents as **Per-user**. The heading shows the type but does not change it. For more information, see [Agent identity](/langsmith/fleet/agent-identity).

Account setup takes effect right away, while tool selections stay in the draft until you finish. For each tool, choose one option:

* **Auto**: The agent runs the tool without asking.
* **Ask**: The agent asks for approval before it runs the tool.
* **Remove**: The tool is removed from the agent.

When ready, click **Finish** in the **Configure agent** header. Finishing closes the chat panel and returns you to Studio, where you can test the agent.

You can also click **Finish** on the **Ready to finish editing?** card above the composer. The card appears only when there is something to save.

**5. Test the agent**

After you finish, Studio opens a chat with the agent. Send it a message to try it out. The traces panel beside the chat fills with the run's traces as the agent responds.

In Studio, you test a no-code agent through chat, so **Interact**, which needs an agent with a graph view, is unavailable for it.

Studio creates the agent with only a **Production** [environment](/langsmith/agent-environments), and its runs land there. It gains other environments only when something reports into them.

To later find the agent's traces, select the agent and open **Tracing**.

## Change the configuration later

Editing an agent requires the `fleet-agents:update` [permission](/langsmith/fleet/access-and-oversight) and edit access on the agent. Without them, the configuration opens with a **Read-only configuration** banner.

To open an existing agent in Studio: in the left navigation, with **All agents** selected, click **Studio**, click **Select existing agent**, and pick the agent from the list.

You can also select the agent in the agent switcher, then click **Studio** in the left navigation.

To edit the configuration, open the agent in Studio chat and click  **Edit**.

You can also open the agent's Overview, click the **Agent settings**  icon, then click **Edit configuration**.

Make your changes and click **Finish**. **Cancel** discards them and returns you to Studio.

If you ask Engine to change the agent from elsewhere in LangSmith, it offers to open the configuration in Studio and keeps the conversation.

## See also

> [card] [Test from Studio](/langsmith/studio)
>
> Visualize, interact with, and debug agents in Studio.

> [card] [Navigate agents](/langsmith/navigate-agents)
>
> Move between agents and read the agent Overview.

> [card] [Agent Registry](/langsmith/agent-registry)
>
> Register and govern agents across your organization.

> [card] [Agent environments](/langsmith/agent-environments)
>
> How environments divide an agent's traces.

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/build-an-agent.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).