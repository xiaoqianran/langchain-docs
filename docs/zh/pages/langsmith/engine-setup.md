<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Set up LangSmith Engine | https://docs.langchain.com/langsmith/engine-setup -->

# 设置LangSmith引擎

为您的组织启用 LangSmith 引擎，为代理环境打开它，并配置它分析的内容。

设置 [LangSmith Engine](/langsmith/engine) 需要两个步骤。 [Organization Admin](/langsmith/rbac#organization-admin) 首先为组织启用引擎。然后，[Workspace Admin or Workspace Editor](/langsmith/rbac#workspace-roles)，或者在工作区中授予 `issues:read` 和 `issues:create` 自定义角色的用户，为每个代理环境打开引擎。引擎运行后，工作区管理员、工作区编辑者和包含 `issues:update` 的自定义角色可以 [configure it](#configure-engine) 专注于特定跟踪。

> [!注意]
>
> 对于 LangSmith 云之外的先决条件，请遵循 [self-hosted LangSmith](/langsmith/engine-self-hosted) 或 [BYOC](/langsmith/engine-byoc) 的设置指南。

## 为您的组织启用引擎

此流程适用于LangSmith云。对于其他部署，请按照[self-hosted LangSmith](/langsmith/engine-self-hosted#turn-on-engine-in-langsmith)或[BYOC](/langsmith/engine-byoc)的设置步骤操作。

> [!注意]
>
> 您必须是[**Organization Admin**](/langsmith/rbac#organization-admin)才能启用引擎。要查找您的管理员，请打开 **设置**，选择 **访问和安全** 下的 **成员**，然后查找具有 **组织管理员** 角色的成员。

**1.打开引擎设置**

在[LangSmith console](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-engine-setup)中，点击左下角的**设置**，然后选择**引擎**下的**引擎**。

**2.切换启用引擎**打开 **启用引擎** 并确认 AI 功能使用条款。该对话框逐字显示以下产品内通知：

> LangSmith AI 功能由 LangChain 托管推理提供支持，为您的可观察性工作流程带来智能。启用 LangSmith AI 后，您的团队可以更快地发现问题、运行更智能的评估并构建更可靠的 LLM 申请。通过启用此功能，您组织的跟踪数据将使用 LangChain 管理的 LLM 密钥进行处理。遵守我们的服务条款。

启用引擎后，工作区管理员或工作区编辑者，或者在工作区中授予 `issues:read` 和 `issues:create` 自定义角色的用户，可以将其设置为代理环境。之后更改其设置需要`issues:update`，工作区管理员和工作区编辑器也有。工作区查看器两者都不能做。

## 为代理环境打开引擎

**1.打开引擎**

在您的 LangSmith 工作区中，选择您的代理并转到 **Engine**。从页面顶部的环境切换器中选择[agent environment](/langsmith/agent-environments)，然后单击“**设置引擎**”。

**2.告诉引擎要关注什么（可选）**

如果出现焦点步骤，请选择类别或向引擎发出指令以指导其分析。**3.添加存储库（可选）**

连接存储库是可选的，但建议连接，因为引擎在可以读取源代码时会提出更好的建议。参见[Why connect a repository](/langsmith/engine#why-connect-a-repository)。如果您的工作区还没有存储库连接，请单击 **连接 GitHub** 或 **连接 GitLab**。然后，在 **选择 GitHub 存储库** 或 **选择 GitLab 存储库** 下，搜索并选择引擎应使用的存储库，并可选择为每个存储库设置子文件夹和分支。仅显示 GitHub 应用程序可以访问的存储库。单击 **管理应用程序访问** 以更新权限。有关 GitHub 应用程序设置、GitLab 和组织审批，请参阅 [Connect Engine to your repository](/langsmith/engine-repositories)。要在没有存储库的情况下继续，请选择 **立即跳过连接**。如果还有其他设置步骤可用，请单击**下一步**。

还要在跟踪上设置`revision_id`，以便引擎可以将每个跟踪与生成它的提交相匹配。然后，引擎从运行的代码中进行推理，例如，当指标回归时，通过比较两个版本之间传送的提交。参见[Record the code version on traces](/langsmith/add-metadata-tags#record-the-code-version-on-traces)。

**4.设置 Slack 通知（可选）**如果出现 Slack 步骤，请选择 Slack 工作区。如果没有连接，请单击“**连接 Slack**”并授权 Slack。从**选择频道**中选择一个频道。在**通知时间**下，选择要发送的事件：**已创建建议**（可选地受严重性限制）、**链接到建议的新跟踪**或**修复 PR 就绪**。单击“**添加频道**”，再次单击可添加另一个频道。要在不使用 Slack 的情况下继续，请选择 **立即跳过连接**。其他目的地请参见[Engine notifications](/langsmith/engine-notifications)。

**5.开始分析**

单击最后一步的“开始分析”。在**返回**旁边，每个设置步骤都会显示基于环境跟踪量的估计每月成本范围。引擎分析采用 **标准** [analysis level](/langsmith/engine#set-the-analysis-level)，您可以稍后更改。第一次分析最多可能需要 30 分钟。在此期间，引擎会生成一个代理概述文档，将其用作所有后续分析的上下文。

在LangSmith云上，您可以在第一次分析运行时[set a goal](/langsmith/engine-goals)。

您可以稍后在 [Configure Engine](#configure-engine) 中更改任何这些选择。要查看并更正代理概述文档，请参阅[Give context on your agent](#give-context-on-your-agent)。

## 在自托管 LangSmith 或 BYOC 上打开引擎完成[self-hosted LangSmith](/langsmith/engine-self-hosted#turn-on-engine-in-langsmith)或[BYOC](/langsmith/engine-byoc)的先决条件，然后按照[Turn on Engine for an agent environment](#turn-on-engine-for-an-agent-environment)进行。如果您希望第一次分析包含源代码，请在单击 **开始分析** 之前连接存储库。

## 配置引擎

在代理的 **引擎** 页面上，从页面顶部的环境切换器中选择环境，然后单击 **配置引擎** 图标以打开 **引擎设置** 面板。使用它为引擎提供有关代理的上下文并连接 Linear。该面板还包含其他地方介绍的设置：* **代码存储库**和**上下文存储库**：连接或更新诊断问题时引擎读取的 GitHub 存储库和 GitLab 项目。每个存储库或项目都可以有自己的**子文件夹**和**分支**（默认为存储库默认值）。 Context Hub 存储库可让引擎针对说明、文档和链接技能提出修复建议。参见[Connect Engine to your repository](/langsmith/engine-repositories)。
* **通知**：请参阅[Engine notifications](/langsmith/engine-notifications)。
* **代理服务器**：设置代理服务器引擎重播问题跟踪的基线。要在符合条件的LangSmith云部署上自动验证引擎建议的修复，请选择**使用预览代理服务器验证修复**。参见[Validate fixes automatically](/langsmith/engine-fix-validation)。
* **分析级别**：参见[Set the analysis level](/langsmith/engine#set-the-analysis-level)。
* **支出限制**：更改环境的支出限制需要[Organization Admin](/langsmith/rbac#organization-admin)。参见[Set spend limits and monitor usage](/langsmith/engine#set-spend-limits-and-monitor-usage)。
* **暂停**和**删除所有问题**：请参阅[Pause Engine or delete its recommendations](#pause-engine-or-delete-its-recommendations)。

### 提供有关您的代理的背景信息在第一次分析期间，引擎会生成一个代理概述文档，描述代理的目的、架构和关键指标。引擎将其用作所有分析的上下文，因此其准确性会影响其建议的质量。在 **代理概述** 下，编辑文档以添加引擎无法从您的跟踪中推断出的任何相关上下文，并确保其准确。该文档的 **用户首选项** 部分还收集了引擎具有 [learned from your actions on recommendations](/langsmith/engine#how-engine-learns-from-your-actions-on-recommendations) 的内容，因此您可以在此处查看并更正这些校准。

### 告诉引擎要关注什么

在 LangSmith 云、[set a goal](/langsmith/engine-goals) 将引擎集中于您想要改进的结果。要为引擎提供其他指导，例如优先考虑或忽略的区域，请编辑 [agent overview](#give-context-on-your-agent) 的 **用户首选项** 部分。在自托管 LangSmith 上，请在 **引擎设置** 面板中的 **首选项** 下选择类别。

### 告诉引擎要关注哪些跟踪将引擎聚焦于重要的跟踪，以保持分析精确并减少浪费的 LSU 支出。当环境的跟踪混合不同类型的运行并且您希望引擎仅分析其中的某些运行时，请使用跟踪范围（**关注特定跟踪**控件）。例如，如果代理的生产环境同时接收用户对话和计划的运行状况检查，则范围为 `Run Name is chat`，以便引擎忽略运行状况检查。默认情况下，引擎会分析所有环境的痕迹。

在 [**Engine settings**](#configure-engine) 面板的 **跟踪过滤器** 部分设置范围。编辑自动保存。

使用过滤器编辑器添加范围条件。您可以添加每种条件一个，**最多两个**：

* **运行名称**：选择运行或代理名称。值字段根据环境最近跟踪中的运行名称自动完成。
* **元数据**：选择一个元数据键，然后选择一个值。两者都根据环境最近运行中存在的元数据自动完成。

要添加条件，请从字段选择器中选择其类型，填写值，然后单击“**添加**”。每个条件都显示为一个筹码，例如 `Run Name is chat` 或 `env is prod`。单击芯片上的 ****** 可消除该情况。> [!注意]
>
> **范围限制：** 范围过滤器仅接受运行名称和元数据条件。您无法通过反馈键、评估者姓名或分数阈值来确定引擎的扫描范围。要将引擎集中在特定评估者的低分跟踪上，请在您的 [agent overview](#give-context-on-your-agent) 中进行描述，或者在 LangSmith 云上设置一个 [goal](/langsmith/engine-goals)，其指标读取该反馈。引擎已经自动考虑所有反馈信号。参见[How Engine selects traces](/langsmith/engine#how-engine-selects-traces)。

范围确定引擎分析哪些跟踪以提出建议并构建代理概述文档。更改范围不会立即重新运行引擎。它适用于Engine的下一步分析。

### 连接到线性

在“线性”下，单击“连接”，选择一个团队，还可以选择新问题的项目，然后单击“保存更改”。引擎保留与其创建的线性问题的持久链接，但不会同步线性的后续编辑。删除引擎的所有建议不会删除现有的 Linear 票证。参见[Create a Linear issue](/langsmith/engine-recommendations#create-a-linear-issue)。

## 暂停引擎或删除其推荐引擎按照动态计划扫描您的痕迹，以平衡成本和性能。要停止扫描环境而不删除其现有建议，请单击 [**Engine settings**](#configure-engine) 面板中的 **暂停**。单击 **恢复** 再次开始扫描。

单击同一面板中的 **删除所有问题** 以永久删除环境的建议和引擎设置。此操作无法撤消。

要关闭整个组织的引擎，组织管理员可在 **设置** > **引擎** 下切换 **启用引擎**。这将停止组织的所有自动引擎运行和未来的引擎计费。

## 另请参阅

* [LangSmith Engine](/langsmith/engine)：引擎如何工作、如何学习以及成本如何。
* [Set goals](/langsmith/engine-goals)：告诉引擎需要改进什么并通过指标跟踪进度。
* [Review recommendations](/langsmith/engine-recommendations)：查看引擎提出的建议并采取行动。
* [Connect Engine to your repository](/langsmith/engine-repositories)：连接存储库，以便引擎可以读取您的代码并打开拉取请求。
* [Engine notifications](/langsmith/engine-notifications)：当引擎提出建议时，在 Slack、Jira 或 Webhook 中收到警报。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/engine-setup.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。