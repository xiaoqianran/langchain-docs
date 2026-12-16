<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Get started with Studio | https://docs.langchain.com/langsmith/build-an-agent -->

# 开始使用 Studio

在 Studio 中描述代理，让 Engine 起草其配置，然后查看、保存和测试它，而无需编写代码。

Studio 是使用 [LangSmith Managed Agents](/langsmith/python/managed-agents-overview) 进行构建的最简单方法。您描述代理应该做什么，[Engine](/langsmith/ask-engine) 构建它。

生成的 [agent](/langsmith/agent-registry#agent) 可以稍后在 UI 或代码中进行编辑。要从代码开始，请参阅[Get started locally](/langsmith/python/managed-agents-quickstart)。

创建代理需要`fleet-agents:create`[permission](/langsmith/fleet/access-and-oversight)，它涵盖了所有无代码代理，包括在Studio中内置的代理。如果没有它，Studio 会显示“向工作区管理员询问创建代理的权限”。

要在 Studio 中构建代理：

**1.开始新的代理**

在LangSmith中，选择**所有代理**，单击左侧导航中的[**Studio**](https://smith.langchain.com/studio/connect)，然后单击**构建新代理**。

您还可以从 [new agent menu](/langsmith/create-an-agent#start-from-the-new-agent-menu) 打开 **构建代理** 屏幕：在 **构建** 下，单击 **无代码**。

![The Build an agent screen in Studio, with a prompt box that reads Build me an agent that, a model menu, a send icon, six template cards, and a Build in code button.](https://mintcdn.com/langchain-5e9cc07a/tGosUF7lrl5yN4aT/langsmith/images/studio-build-an-agent-light.png?fit=max\&auto=format\&n=tGosUF7lrl5yN4aT\&q=85\&s=bd96253e330d772b8676187a7f81615c)

**2.描述代理**

在“为我构建一个代理......”的框中，描述代理应该做什么。要从示例开始，请单击模板卡。

（可选）选择引擎用于起草代理的模型。此选择仅适用于使用引擎绘图。您稍后配置代理自己的模型。该提示最多接受 8,000 个字符。模板卡包括**日程管理器**、**幻灯片设计器**、**支持分类**、**项目经理**、**深度研究员**和**数据分析师**。每张卡片都会列出其代理使用的应用程序，填写提示，您可以在发送之前对其进行编辑。从框左下角的模型菜单中，**自动** 使用 LangSmith 托管模型（如果可用）。否则，菜单将在工作区的默认引擎模型上启动。您可以在配置的“基本”步骤中设置代理自己的模型。

要改为在代码中构建代理，请单击模板卡下方的 **在代码中构建**。它会打开 **使用代码构建** 窗格，其中提供由 LangSmith 托管的 [LangSmith Managed Agents](/langsmith/python/managed-agents-overview) 或您自己托管的开源框架。欲了解更多信息，请参阅[Create an agent](/langsmith/create-an-agent#start-from-the-new-agent-menu)。

**3.生成草稿**

单击 **使用 AI 构建** 图标。

LangSmith 现在创建代理并打开其配置。

> [!注意]
>
> 即使您尚未单击“**完成**”，代理也会从此时开始存在。要删除它，请单击“**取消**”，然后单击“**删除代理**”。引擎首先起草代理的名称、描述和说明。填写完所有三个内容后，LangSmith 将创建代理并在 **Instructions** 步骤打开其配置。该座席将显示在工作区中每个人的座席列表和座席切换器中。如果您离开页面而不单击“**取消**”，代理将保留在工作区中。

如果引擎在填写名称、描述和说明之前停止，请单击 **重试** 再次发送原始提示。 **重试**仅在创建代理之前出现，因此重试不会创建第二个代理。

然后，引擎一次建议一个剩余步骤：连接、通道和时间表。您还可以直接编辑任何步骤。

要离开而不保留代理，请单击“**取消**”。由于代理已存在，因此 **取消代理创建？** 对话框会要求您确认 **删除代理** 或 **继续构建**。如果您在引擎完成第一个草稿之前取消，该对话框将提供“**放弃并离开**”而不是“**删除代理**”，并且不会创建任何内容。

**4.配置代理**

您可以从配置屏幕编辑代理。

**配置代理**视图将配置列为步骤：* **基础知识**：代理的**名称**、其功能的**描述**以及支持其响应的**模型**。该名称是您在代理切换器中看到的标签。 **型号** 列表显示为 [Fleet](/langsmith/fleet/manage-agent-settings#change-the-model) 启用的相同型号。
* **说明**：代理应该做什么以及它应该如何工作。
* **连接**：代理可以使用的应用程序和工具，通过 **添加连接** 添加。详细信息见列表。
* **频道**：人们可以与客服人员聊天的地方，通过 **添加频道** 添加。选项包括 Slack、Gmail、Outlook 和 Microsoft Teams。 Microsoft Teams 带有 **管理员** 徽章，仅适用于具有共享连接的代理。 Studio 将通道设置与其余配置分开保存。有关更多信息，请参阅[Channels](/langsmith/fleet/channels)。
* **时间表**：代理自行制定的[scheduled runs](/langsmith/fleet/schedules)，通过**添加时间表**添加。

当您编辑现有代理时，视图还会显示 **技能** 和 **内存**。欲了解更多信息，请参阅[Skills](/langsmith/fleet/skills)。

在 **连接** 中，**连接类型** 标题显示代理使用的帐户：* **共享**（固定凭据）：每个人都使用一组连接的帐户。
* **每用户**（用户凭据）：每个人连接自己的帐户。

Studio 将新代理创建为 **每用户**。标题显示类型但不会更改它。欲了解更多信息，请参阅[Agent identity](/langsmith/fleet/agent-identity)。

帐户设置会立即生效，而工具选择将保留在草稿中，直到您完成。对于每个工具，选择一个选项：

* **自动**：代理无需询问即可运行该工具。
* **询问**：代理在运行工具之前请求批准。
* **删除**：该工具已从代理中删除。

准备就绪后，单击 **配置代理** 标题中的 **完成**。完成后将关闭聊天面板并返回 Studio，您可以在其中测试代理。

您还可以单击作曲家上方的 **准备完成编辑？** 卡上的 **完成**。仅当有需要保存的内容时，该卡才会出现。

**5.测试代理**

完成后，Studio 将打开与代理的聊天。给它发消息来尝试一下。当代理响应时，聊天旁边的跟踪面板会填充运行的跟踪。在 Studio 中，您通过聊天测试无代码代理，因此需要具有图形视图的代理的 **Interact** 无法使用。

Studio 仅使用 **Production** [environment](/langsmith/agent-environments) 创建代理，并且其运行在那里。只有当有东西向其他环境报告时，它才会获得其他环境。

要稍后查找代理的跟踪，请选择代理并打开 **跟踪**。

## 稍后更改配置

编辑代理需要代理上的 `fleet-agents:update` [permission](/langsmith/fleet/access-and-oversight) 和编辑访问权限。如果没有它们，配置将打开并显示 **只读配置** 横幅。

要在 Studio 中打开现有代理：在左侧导航中，选择“**所有代理**”，单击“**Studio**”，单击“**选择现有代理**”，然后从列表中选择代理。

您还可以在代理切换器中选择代理，然后单击左侧导航中的 **Studio**。

要编辑配置，请在 Studio 聊天中打开代理并单击 **编辑**。

您还可以打开代理的概述，单击 **代理设置** 图标，然后单击 **编辑配置**。

进行更改并单击 **完成**。 **取消**会丢弃它们并返回 Studio。如果您要求 Engine 从 LangSmith 中的其他位置更改代理，它会在 Studio 中打开配置并保持对话。

## 另请参阅

> [卡][Test from Studio](/langsmith/studio)
>
> 在 Studio 中可视化代理、与代理交互并调试代理。

> [卡][Navigate agents](/langsmith/navigate-agents)
>
> 在代理之间移动并阅读代理概述。

> [卡][Agent Registry](/langsmith/agent-registry)
>
> 注册并管理整个组织的代理。

> [卡][Agent environments](/langsmith/agent-environments)
>
> 环境如何划分代理的痕迹。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/build-an-agent.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。