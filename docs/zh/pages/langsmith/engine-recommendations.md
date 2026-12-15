<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Review and act on LangSmith Engine recommendations | https://docs.langchain.com/langsmith/engine-recommendations -->

# 查看LangSmith引擎建议并采取行动

Review the recommendations LangSmith Engine makes, open pull requests with its proposed fixes, and turn their traces into dataset examples.

> [!注意]
>
> This page describes LangSmith Cloud and self-hosted LangSmith with Helm chart version 0.18.0 or later.早期的图表版本在推荐详细信息面板中使用以前的标签，例如 **观看** 而不是 **保存以供稍后使用**。

The **Engine** page lists the recommendations [LangSmith Engine](/langsmith/engine) makes for an [agent environment](/langsmith/agent-environments), each with a diagnosis, the traces that support it, and a proposed fix.建议可以修复错误或优化您的代理。在LangSmith云上，引擎按[goal](/langsmith/engine-goals)对推荐进行分组。完成建议以发布修复并将其痕迹转化为评估数据集。如果引擎尚未在您的代理环境上运行，请参阅[Set up Engine](/langsmith/engine-setup)。单击任何推荐以打开其详细信息面板。在顶部，诊断描述了引擎发现的内容及其影响。标题显示建议的严重性（您可以更改）及其类别。标题下方的工具栏包含用于打开拉取请求的按钮（**连接存储库**，如果未连接）、**保存以供稍后使用**、**关闭**和**复制为提示**，这也可以将修复发送给编码代理。对于已关闭的建议，**重新开放**取代**关闭**。当[Linear is connected](/langsmith/engine-setup#connect-to-linear)时，标题还显示**Create in Linear**。

引擎会根据您对每条建议所做的操作进行学习：将其关闭为**完成**、**不重要**或**错误标记**、更改其严重性或打开拉取请求以及您给出的任何原因。有关这些操作如何影响 Engine 的后续分析，请参阅[How Engine learns from your actions on recommendations](/langsmith/engine#how-engine-learns-from-your-actions-on-recommendations)。

## 审查证据

**证据**部分包含支持诊断的跟踪，包括每个跟踪的片段。从本节中，您可以：* **View a trace**: Click **Open trace** to open an evidence trace. When Engine identifies the child run behind the recommendation, the trace opens at that run.跟踪视图中的卡片显示建议的标题和引擎关于跟踪的注释。 Click **Back to issue** on the card to return to the recommendation.
* **创建离线示例**：单击 [**Engine proposed N examples**](#add-offline-examples) 从生产跟踪输入生成自定义地面实况 [dataset examples](/langsmith/manage-datasets) 以进行离线评估。
* **View all evidence**: Click **View all in tracing** to view the evidence on the agent environment's **Tracing** page.

有关更多信息，请参阅[Manage a trace](/langsmith/manage-trace)。

当跟踪反馈出现或确认建议时，建议会在诊断下方的**引擎引用的反馈**下列出该反馈。每个条目都会显示一个反馈键，例如由在线评估者编写的反馈键或用户的否定评级，以及有多少证据痕迹引用它。单击某个键可打开带有该反馈的最新跟踪。 In the **Evidence** section, each trace that cites feedback also shows the cited feedback values next to **Open trace**.有关引擎如何使用反馈，请参阅[How Engine selects traces](/langsmith/engine#how-engine-selects-traces)。提交后，引擎会持续跟踪推荐。与建议模式匹配的任何新跟踪都会自动添加到 **证据**，因此建议会显示该模式仍然出现的频率，而无需您重新运行任何内容。

**建议的修复**部分描述了引擎建议的更改。如果连接了存储库，该部分还会列出更改涉及的文件，以及每个文件中添加和删除的行。

## 更改严重性和状态

要更改建议的严重性，请单击标题中的严重性并选择**高**、**中**或**低**。 （可选）为引擎添加注释，然后单击“**更新**”。引擎[learns from](/langsmith/engine#how-engine-learns-from-your-actions-on-recommendations)的变化和任何注释。

结束记录您的审核结果。单击 **关闭** 并选择结果：

* **完成**：建议已解决。其状态变为 **完成**。
* **不重要**：该发现是真实的，但不值得采取行动。
* **错误标记**：该发现并不真实。

**不重要**和**错误标记**将状态更改为**已驳回**。关闭建议后，您可以选择添加注释来解释结果，引擎[learns from](/langsmith/engine#how-engine-learns-from-your-actions-on-recommendations)。You can reopen a closed recommendation at any time.单击“**重新打开**”以清除任何正在进行的修复。 Engine also reopens a recommendation automatically when it detects the same pattern recurring in a later trace.

## 打开拉取请求

要打开包含建议的代码更改的拉取请求，请首先[connect a repository](/langsmith/engine-repositories)，然后单击 **Open PR**。如果修复跨越多个存储库，该按钮会显示 **Open N PRs**。 On GitLab, Engine opens a merge request, but the buttons keep their PR names.一旦存在拉取请求，按钮就会更改为 **查看 PR**。单击 **查看 PR** 以查看建议的拉取请求（按存储库分组），然后单击一个以在 GitHub 或 GitLab 中打开它。 A pull request someone else opened, such as a coding agent's, is listed first, and Engine's own pull request moves under **Engine PR**.要让引擎编写新的修复程序，请单击“**重新生成**”。 Engine reflects the PR's status (open, merged, or closed) throughout the recommendation.要自行修复，请单击 **复制为提示** 将修复提示复制到剪贴板。要直接在编码代理中打开提示，请单击按钮旁边的箭头，然后选择 **Fix in Robin**、**Fix in Claude Code**、**Fix in Claude**、**Fix in Codex** 或 **Fix in Cursor**。然后，该按钮会显示您的最后一个选择，例如 **Fix in Claude Code**，因此您可以一键重复该选择。对于使用任何框架或 SDK 构建的代理，引擎可以建议对任何连接的存储库进行代码更改。

## 创建一个线性问题

要创建线性问题，首先[connect Linear](/langsmith/engine-setup#connect-to-linear)，然后在建议上单击**在线性中创建**。引擎在创建问题时显示**线性创建挂起**。创建完成后，引擎会在建议和建议列表中显示链接的线性问题标识符。线性问题包括建议的标题和描述、严重性、类别、标签、**查看 LangSmith** 链接中的问题以及证据跟踪 ID。引擎保留了线性问题的链接。如果您关闭线性工单，引擎将关闭相应的推荐。如果您取消线性票证，引擎会将相应的推荐标记为错误标记。引擎还跟踪与相应推荐上的线性票证链接的拉取请求。

## 添加离线示例

将建议的证据痕迹转化为事实[dataset examples](/langsmith/manage-datasets)，以便您可以在发布更改之前离线评估修复。1. 单击 **证据** 列表右上角的 **引擎建议的 N 个示例**，打开 **添加为离线示例** 对话框。 N 是引擎为推荐建议的示例数量。仅当引擎提出示例时才会出现该按钮。
2. 检查每条迹线。该对话框显示输入、代理生成的错误输出以及作为自定义地面实况示例的建议预期输出。
3. 单击“**添加到数据集**”直接添加它们，或单击“**在注释队列中编辑**”先查看它们。
4. 在注释队列中，每个示例显示运行输入以及引擎建议的参考输出，其结构为从跟踪分析生成的名为[assertions](/langsmith/assertions)。每个断言都是一个简短的断言，描述了正确答案应该或不应该包括的内容。根据需要编辑断言，使用 **+ Add** 添加新断言，然后单击 **Add to Dataset & Next** 以完成每个示例。

欲了解更多信息，请参阅[Manage datasets](/langsmith/manage-datasets)、[Use annotation queues](/langsmith/annotation-queues)和[Use assertions](/langsmith/assertions)。

## 保存推荐供以后使用保存建议供以后使用会将建议放在一边，而不解决它或将其标记为错误标记。当您尚未准备好根据建议采取行动但仍想知道该模式是否继续出现时，请单击“保存以供稍后使用”。该按钮更改为 **已保存**。要将推荐移回打开状态，请单击“**已保存**”。

已保存的推荐会在其详细信息面板中显示**已保存以供稍后**横幅。当新跟踪链接到建议时，横幅会显示到达的数量，并且列表中的建议条目会显示警告图标，以便您可以根据建议采取行动或将其保存。要列出已保存的推荐，请按“**活动**”下的“**已保存以供稍后使用**”进行筛选。

要在新跟踪链接到已保存的建议时收到 Slack 消息，请单击横幅中的 **针对此问题的新跟踪向 Slack 发出警报**，然后选择一个渠道。如果未连接 Slack 工作区，请先连接 Slack。该渠道适用于代理环境中每个已保存的推荐。其他目的地请参见[Engine notifications](/langsmith/engine-notifications)。

关闭已保存的推荐，或将其标记为错误标记，会将其从**保存以供稍后**中删除。

## 标记引擎跟踪标记的跟踪是您要求引擎直接检查的跟踪，例如您的代理出错但没有引发错误或收到低分的跟踪。有关标志如何适合跟踪选择，请参阅[How Engine selects traces](/langsmith/engine#how-engine-selects-traces)。

标记跟踪需要为您的组织启用引擎和 `feedback:create` 权限，其中工作区管理员和工作区编辑器角色包含该权限。欲了解更多信息，请参阅[Feedback permissions](/langsmith/organization-workspace-operations#feedback)。

标记跟踪：

1. 打开跟踪并单击 **Flag for Engine**。
2.（可选）添加注释，描述出现的问题或引擎应查找的内容。
3. 单击弹出窗口中的 **引擎标志**。

该按钮更改为 **排队** 并保持该状态，直到引擎将跟踪链接到建议。单击“**排队**”以更新您的笔记，或单击弹出窗口中的“**取消标记**”以删除标记。当引擎将跟踪链接到建议时，跟踪视图会隐藏按钮并显示指向该建议的 **查看问题** 链接。如果尚未为包含跟踪的[agent environment](/langsmith/agent-environments)设置引擎，弹出窗口会提供**标记并设置引擎**，这会保存标记并打开[finish setup](/langsmith/engine-setup)的**引擎**选项卡。

## 过滤和排序推荐

### 在用户界面中**引擎**页面在左侧面板中列出了建议，按 LangSmith 云上的目标分组。每个条目都会显示一个标题、一个严重性指示器、一个类别（例如**工具使用不当**或**代码缺陷**），以及引擎最近发现该模式的时间。

在列表顶部，您可以单击：

* **过滤建议**以通过以下方式缩小列表范围：
  * **严重性**：**高**、**中**或**低**。
  * **状态**：**开放**、**完成**或**已取消**。
  * **活动**：**保存供以后使用**，或**新跟踪**用于新跟踪已链接到的已保存建议。
  * **类别**：代理环境建议的类别，例如**代码缺陷**。
* **对建议进行排序**，按 **默认**、**严重性**、**上次查看**、**上次更新**、**创建** 或 **跟踪数** 对列表进行排序。
* **建议** 将面板切换为 [Red Teaming](/langsmith/engine-red-teaming) 报告。

要[configure Engine](/langsmith/engine-setup#configure-engine)，请单击面板顶部的 **配置引擎** 图标。

[Ask Engine about your recommendations](/langsmith/ask-engine#engine)。例如，询问哪些最需要关注，或者有多少新的开放。

如果设置完成后没有出现建议，则引擎在分析的跟踪中没有发现重复出现的模式。尝试在收集更多痕迹后回来查看。### 使用 CLI

[LangSmith CLI](/langsmith/cli) 称为推荐问题。使用 `langsmith project issues list` 列出代理环境的建议。使用 `--status`（`open`、`fixing`、`watching`、`completed` 或 `ignored`）和 `--priority`（`urgent`、`high`、`medium`，或`low`），以及带有`--limit`和`--offset`的页面。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# List open, high-priority recommendations for an agent environment
langsmith project issues list --project <environment-tracer-session-name> --status open --priority high
```

## 另请参阅

* [LangSmith Engine](/langsmith/engine)：引擎如何找到建议并从您对建议的操作中学习。
* [Set goals](/langsmith/engine-goals)：告诉引擎需要改进什么并通过指标跟踪进度。
* [Validate fixes automatically](/langsmith/engine-fix-validation)：在引擎修复之前和之后重播建议的跟踪，以确认修复是否有效。
* [Engine notifications](/langsmith/engine-notifications)：当引擎提出建议时，在 Slack、Jira 或 Webhook 中收到警报。
* [Manage datasets](/langsmith/manage-datasets)、[Use annotation queues](/langsmith/annotation-queues) 和 [Use assertions](/langsmith/assertions)：使用引擎生成的离线示例。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/engine-recommendations.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。