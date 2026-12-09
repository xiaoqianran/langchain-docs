<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Persistent Agent template | https://docs.langchain.com/langsmith/javascript/managed-agents-persistent-agent -->

# 持久代理模板

一个开源、始终在线、面向目标的代理，基于 LangSmith 托管代理构建，具有内存、浏览器使用、剧本和后台子代理。

[Persistent Agent](https://github.com/langchain-samples/Persistent-Agent) 是一个基于 LangSmith 托管代理构建的开源、始终在线的代理。它是主动且以目标为导向的：它跟踪内存中的目标，检查每小时的心跳，并在后台运行工作，以便您的团队保持畅通无阻。

> [!注意]
>
> LangSmith 托管代理位于 [LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/javascript/managed-agents-deploy#select-a-self-hosted-instance) 上的 [beta](/langsmith/release-stages)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

## 它的作用* **内存支持的目标**：代理将目标存储在[memory](/langsmith/javascript/managed-agents-memory)中，并在每次心跳时查看它们。告诉它什么是重要的，它会随着时间的推移跟踪进度。
* **每小时心跳**：[schedule](/langsmith/javascript/managed-agents-schedules) 每小时唤醒代理以推进目标，并且很少在 Slack 中提供 [playbook](/langsmith/javascript/managed-agents-playbooks)。
* **一夜之间的梦想**：一整夜的[schedule](/langsmith/javascript/managed-agents-dreaming)让代理在不阻塞用户线程的情况下反映和重新组织内存。
* **可采用的剧本**：用户可以采用共享的[playbooks](/langsmith/javascript/managed-agents-playbooks)，并根据自己的喜好按照自己的时间表运行重复任务。
* **后台子代理**：长任务在 [async subagents](/langsmith/javascript/managed-agents-subagents) 中运行，因此主代理在 Slack 中保持响应。
* **Slack 线程监视**：代理 [watches threads](/langsmith/javascript/managed-agents-watch-mode) 处于活动状态，并在回复到达时做出响应。
* **浏览器使用和工具**：每人 [browser](/langsmith/javascript/managed-agents-browser-use) 在对话中保持登录，[Tool Gateway](/langsmith/tool-gateway) 套件提供连接的应用程序。

有关部署说明和配置，请参阅[repository README](https://github.com/langchain-samples/Persistent-Agent)。

## 另请参阅

* [Persistent Agent repository](https://github.com/langchain-samples/Persistent-Agent)
* [Design agent template](/langsmith/javascript/managed-agents-design-agent)
* [Patterns](/langsmith/javascript/managed-agents-patterns)
* [Deploy a Managed Agents project](/langsmith/javascript/managed-agents-deploy)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-persistent-agent.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。