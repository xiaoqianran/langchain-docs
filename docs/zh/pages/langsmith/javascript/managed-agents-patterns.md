<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Managed Agents patterns | https://docs.langchain.com/langsmith/javascript/managed-agents-patterns -->

# 托管代理模式

使用 LangSmith 托管代理模式为常见工作流程构建代理。

模式将 LangSmith 托管代理原语（例如内存、调度、通道、浏览器和子代理）组合到工作代理中。使用每个指南作为起点，并根据您的工作流程调整其说明和工具。

> [!注意]
>
> LangSmith 托管代理位于 [LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/javascript/managed-agents-deploy#select-a-self-hosted-instance) 上的 [beta](/langsmith/release-stages)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

![A central agent connected to eight Managed Agents primitives: channels, schedules, memory, tools, connections, sandboxes, subagents, and skills.](https://mintcdn.com/langchain-5e9cc07a/GZ2-k0Jyy-4RHwQC/langsmith/images/managed-agents-patterns-light.png?fit=max\&auto=format\&n=GZ2-k0Jyy-4RHwQC\&q=85\&s=a359cf4133fa366a916f00faf8e85d95)

## 模式

* [Watch mode](/langsmith/javascript/managed-agents-watch-mode)：关注 Slack 线程或通道，默认保持安静，并管理线程范围的签入。
* [Goals](/langsmith/javascript/managed-agents-goal-oriented)：跟踪用户内存中的多轮结果，并通过重复的心跳强制执行后续操作。
* [Heartbeats](/langsmith/javascript/managed-agents-heartbeats)：每个人都有规律地起床，检查未完成的工作，并仅在需要时向他们发送消息。
* [Dreaming](/langsmith/javascript/managed-agents-dreaming)：在对话过程中记录笔记，并在一夜之间将它们整合到持久的用户记忆中。
* [Playbooks](/langsmith/javascript/managed-agents-playbooks)：将共享技能转化为具有每个用户偏好和时间表的可采用的工作流程。
* [Swarm](/langsmith/javascript/managed-agents-swarm)：使用内置的 `general-purpose` 异步子代理、专门工作人员和对话分支扇出并行工作。

## 完整示例有关将这些模式组合在一个代理中的完整部署，请参阅 [Persistent Agent sample](https://github.com/langchain-samples/Persistent-Agent)。它将 Slack 线程监视、每小时心跳的内存支持目标、夜间梦想、可采用的剧本和后台子代理配对。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-patterns.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。