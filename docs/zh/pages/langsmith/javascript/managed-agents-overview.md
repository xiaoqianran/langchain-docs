<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Managed Agents | https://docs.langchain.com/langsmith/javascript/managed-agents-overview -->

# 托管代理

在 Studio 或代码中构建代理，同时 LangSmith 运行工具和运行时。

LangSmith 托管代理是在 LangSmith 上构建和部署生产代理的最简单方法。您专注于您的代理人所做的事情。 LangSmith 运行它。无需运行服务器，也无需连接基础设施。

> [!注意]
>
> LangSmith 托管代理位于 [LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/javascript/managed-agents-deploy#select-a-self-hosted-instance) 上的 [beta](/langsmith/release-stages)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

## 快速入门

> [卡片][Get started with Studio](/langsmith/build-an-agent)
>
> 在 Studio 中描述代理并让 Engine 起草其配置。

> [卡][Get started locally](/langsmith/javascript/managed-agents-quickstart)
>
> 使用 `mda` CLI 创建并部署您的第一个代码定义代理。

## 代理定义

代码定义的托管代理是一个项目文件夹，其中包含其行为的业务逻辑：

当您使用 `mda` CLI 上传此文件夹时，它会在托管 LangSmith 基础设施上运行。您提供业务逻辑。 LangSmith 托管代理提供：* **Deep Agents 工具**：代理循环，用于规划、调用工具、管理文件系统以及委托给子代理。参见[Deep Agents](/oss/javascript/deepagents/overview)。
* **托管运行时**：每个部署都在 [LangSmith Agent Server](/langsmith/agent-server) 上运行。您无需亲自操作服务器即可获得代理服务器 API、线程、运行、流和 [MCP endpoint](/langsmith/javascript/managed-agents-mcp-endpoint)。
* **主动运行**：[Memory](/langsmith/javascript/managed-agents-memory)、[channels](/langsmith/javascript/managed-agents-channels) 和 [schedules](/langsmith/javascript/managed-agents-schedules) 让代理在对话之间保持有用。计划运行摘要、提醒和签到，无需用户消息。
* **评估**：选择加入测试代理的[Harbor](https://www.harborframework.com/docs/tasks)任务。 `mda evals init` 设置工作空间；结果可以记录到LangSmith。参见[Evals](/langsmith/javascript/managed-agents-evals)。

![Your agent definition runs inside the Deep Agents harness, within a managed runtime that includes Agent Server, channels, memory, sandboxes, schedules, and connections. LangSmith adds traces, evals, and Engine.](https://mintcdn.com/langchain-5e9cc07a/thS4HkS_3Rt77iD3/images/managed-agents-overview-light.png?fit=max\&auto=format\&n=thS4HkS_3Rt77iD3\&q=85\&s=f45bd09f40c3d0b79ede5953a968c72d)

## 与Deep Agents的关系

LangSmith 托管代理运行开源 [Deep Agents](/oss/javascript/deepagents/overview) 工具，而不是第二个框架。代理循环、文件系统工具、子代理和技能是相同的，因此无需学习第二个 API，并且您已经构建的代理可以继续工作。托管代理在代理周围添加了一层。上面的沙箱、持久内存、通道和时间表是项目文件中的声明，而不是您构建和操作的服务。 [Connections](/langsmith/javascript/managed-agents-connections) 运行 OAuth，因此最终用户可以授权他们自己的帐户，而不是您为每个帐户配置凭据。 LangSmith 将结果托管在 [Agent Server](/langsmith/agent-server) 上。在代码中，差异较小：谁编译代理。

* [createDeepAgent](https://reference.langchain.com/javascript/deepagents/agent/createDeepAgent) 返回编译后的代理。你运行它，并且拥有它周围的后端、存储、检查点和服务器。
* `defineDeepAgent` 返回一个定义。 `mda` CLI 将其交给托管运行时，后者提供这些片段以及内存、技能和系统提示符，然后使用 [createDeepAgent](https://reference.langchain.com/javascript/deepagents/agent/createDeepAgent) 编译代理。

因此，`defineDeepAgent`采用相同的选项减去托管选项，再加上所需的静态`name`。每个`define*`函数都是这样工作的：声明代理需要什么，并将生命周期留给运行时。

从托管代理开始运行生产代理，无需管理基础架构。为了使用相同的Deep Agents线束获得最大的灵活性，请自行使用[Deep Agents SDK](/oss/javascript/deepagents/overview#self-host-with-the-sdk)和主机代理，或运行自定义的[Agent Server](/langsmith/agent-server)。有关并排比较以及转换已构建的代理的步骤，请参阅[Move from Deep Agents](/langsmith/javascript/managed-agents-migrate)。

## 后续步骤> [卡片][Patterns](/langsmith/javascript/managed-agents-patterns)
>
> 将内存、计划、Slack 通道和异步子代理合并到工作代理中。

> [卡][Design agent template](/langsmith/javascript/managed-agents-design-agent)
>
> 将LangChain的开源设计代理部署到Slack。

> [卡][Persistent Agent template](https://github.com/langchain-samples/Persistent-Agent)
>
> 部署开源持久代理：内存支持的目标、Slack 监视、夜间梦想和后台子代理。

> [卡][Evals](/langsmith/javascript/managed-agents-evals)
>
> 使用编码代理和 langchain-eval-engineering 技能开发 Harbor 评估。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-overview.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。