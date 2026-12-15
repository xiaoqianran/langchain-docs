<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Set goals for LangSmith Engine | https://docs.langchain.com/langsmith/engine-goals -->

# 为LangSmith引擎设定目标

告诉LangSmith引擎您的代理应该改进什么，使用跟踪中的指标来衡量进度，并在每个目标下获取建议。

> [!注意]
>
> 目标仅在LangSmith 云上可用。它们在自托管 LangSmith 或 BYOC 上不可用。

目标告诉[LangSmith Engine](/langsmith/engine)您的客服人员应该改进哪些方面，例如正确回答更多问题或减少每次对话的成本。引擎将其建议集中在目标上，并使用根据您的[traces](/langsmith/observability-concepts#traces)计算的指标来衡量进度。该指标的图表显示您的更改是否有效。要制定目标，请询问[Engine](/langsmith/ask-engine)。引擎会检查您最近的跟踪并帮助您定义目标、其指标以及如何跟踪它。

## How Engine uses goals目标为引擎提供了可衡量的成功定义。对于每个目标，引擎都会比较目标指标上得分最高和最差的轨迹，以找出它们之间的区别。例如，为了提高发送未经编辑的电子邮件的百分比，引擎会查看代理对用户接受的电子邮件和他们更改的电子邮件的行为有何不同。引擎将其发现结果归档为[recommendations](/langsmith/engine-recommendations)，它可以修复错误，简化低效的工作流程，或缩小代理所做的事情与用户想要的事情之间的差距。

**引擎**页面按目标对建议进行分组。未在目标下提交的建议显示在**常规**下。 Engine 仍然会在您的目标之外提出建议，因此目标会重点关注 Engine，而不会隐藏其其他发现。

## Before you begin

* 您可以在代理环境的 [set up Engine](/langsmith/engine-setup) 期间或之后的任何时间创建目标。
* 创建目标需要[Workspace Admin or Workspace Editor](/langsmith/rbac#workspace-roles)角色，或包含`issues:create`和`issues:update`的自定义角色。通过目标聊天编辑目标也需要两者，而删除目标则需要`issues:delete`。

> [!注意]
>
> 代理环境中的每个活动目标都需要自己的指标。同一代理环境中的两个活动目标不能使用相同的指标。## 创建一个目标

**1.打开目标聊天**

选择您的代理并转到 **引擎**。从页面顶部的环境切换器中选择环境。在概述的“**目标**”下，单击“**创建目标**”。

当引擎在[setup](/langsmith/engine-setup)之后运行第一次分析时，您还可以从分析屏幕创建目标。单击 **创建目标**，或者如果代理环境已有目标，则单击 **创建新目标**。

**2.选择要改进的地方**

引擎分析您的代理最近的踪迹并建议目标。选择其中一项建议，或者用自己的话描述您希望代理改进的方面。当答案改变目标或目标衡量方式时，引擎可能会提出一个澄清问题。

一旦您选择，引擎会提出目标的名称和描述，并且LangSmith将目标保存为草稿。有权访问代理环境的每个人都可以看到草稿，并且可以编辑目标的任何人都可以继续、激活或删除草稿。

**3.选择测量方式**引擎会推荐目标的指标，或者您可以描述您想要如何衡量它。该指标显示在聊天旁边的目标预览中的**我们如何衡量这一点**下。有关可用指标的类型，请参阅[Choose a metric](#choose-a-metric)。

**4.设置跟踪**

如果您的跟踪尚未记录指标，请在 **跟踪** 下选择记录方式。参见[Set up tracking](#set-up-tracking)。您还可以选择**暂时跳过**并稍后添加跟踪。

**5.制定目标**

单击**创建目标**。该目标将变为活动状态，并显示在有权访问代理环境的每个人的概述中。然后，引擎会查看上周未在目标下提交的开放建议，并将符合新目标的建议归档。目标显示在运行时**查找相关建议**。

要在创建目标之前更改目标、指标或跟踪，请单击目标预览中该步骤旁边的“**编辑**”，或告诉引擎要更改的内容。如果引擎发现某个开放目标已满足您的请求，它会提议使用或编辑该目标，或者创建一个单独的目标。目标聊天算作引擎使用情况。如果您的组织或代理环境已达到其[spend limit](/langsmith/engine#set-spend-limits-and-monitor-usage)，则在提高限制或下一个计费周期开始之前，您无法使用目标聊天。

## 选择一个指标

目标指标是一个显示您实现目标进度的数字。根据目标的不同，进度意味着指标上升（例如成功率）或下降（例如成本）。

指标可以读取：

* **内置值**：每次运行都会记录的成本、延迟、第一个令牌或多个令牌的时间。对话也会记录回合数。
* **反馈**：[online evaluator](/langsmith/online-evaluations-llm-as-judge)、您的申请或审阅者撰写的分数。通过或失败分数报告比率，数字分数报告平均值或百分位。
* **条件**：与过滤器匹配的单位的比率或数量，例如以错误结束的工具调用，或包含成功预订的对话。
* **计数**：总共或每个跟踪或对话发生了多少次运行，例如每个跟踪的模型调用。

例如：* **更少的升级**：请求升级时应用程序写入的通过或失败 `escalated` 反馈分数的跟踪率。
* **每次对话的较低成本**：一次对话的平均成本。
* **工具调用失败的对话较少**：包含以错误结束的工具运行的对话的比率。

一些结果在跟踪结束后到达，例如您的代理打开的拉取请求是否已合并。引擎可以将此类指标的最后几天（最多 7 天）标记为仍在稳定状态，因此图表不会将其报告为最终结果。

## 设置跟踪

指标所需的设置取决于其数据的来源：* **已经在您的跟踪中**：无需对评估者、您的应用程序或审阅者已写入的内置值、运行名称、输入、输出、状态、元数据或反馈进行设置。 **跟踪**步骤显示**已在您的跟踪中**或**每次运行时记录**。
* **由评估者计算**：如果评估者可以在每次运行或对话中对指标进行评分，引擎会起草一个在线评估者，并通常在最近的运行中对其进行测试。审查草稿。要立即填写目标图表，请在**过去的运行得分**（对话指标的**过去的线程得分**）下选择最近 3、7 或 14 天。然后单击“**创建评估器**”。评估器在后台对匹配的轨迹进行评分，目标显示**对过去的运行进行评分...**，直到完成过去的运行。
* **由您的代码记录**：当结果不在您的踪迹中时，例如已完成的交易，代码必须记录它。选择以下一项：
  * **让引擎生成 PR**：引擎在目标下提交跟踪建议，并打开拉取请求，在代理代码中记录信号。这需要[connected repository](/langsmith/engine-repositories)。
  * **我自己添加**：获取说明和代码以添加到您的代理中。* **暂时跳过**：创建目标而不跟踪并稍后设置。

您无需等待指标数据即可创建目标。 LangSmith不断在后台检查数据。要稍后更改跟踪选项，请单击目标页面上“跟踪”旁边的“编辑”，或单击您跳过的跟踪的目标上的“添加跟踪”。

## 跟踪进度

在概览中，每个活动目标都会显示其指标的 14 天图表，并将最近确定的一周与前一周进行比较。单击目标可打开其页面，其中显示图表以及该目标下提交的建议。

当目标没有图表时，徽章会显示它正在等待什么：

* **未跟踪**：未设置跟踪，或者记录指标的评估器或拉取请求尚未到位。单击“**添加跟踪**”或“**查看跟踪**”以完成设置。
* **等待数据**：跟踪已到位，并且指标尚未到达新跟踪。
* **无法检查**：LangSmith无法读取目标数据。单击目标上的“**再试一次**”。

如果目标的指标停止到达，例如因为评估器被删除或关闭，则目标会再次提供相同的设置步骤。

## 管理目标To manage a goal, click the  **More goal actions** icon on the goal's card on the overview, then select an action. On the goal's page, click **Edit** or **Mark as completed** at the top, or click  **More goal actions** for **Delete**:

* **Edit**: Reopen the goal chat to change the metric or tracking.对于活动目标，引擎的建议会等待您单击“**保存更改**”。 A goal's name and description cannot change after you create it. To pursue a different outcome, mark the goal as completed or delete it, then create a new one.
* **Mark as completed**: Move the goal and its recommendations off the active board. To review a completed goal and its recommendation history, click **View completed goals** on the overview.
* **删除**：永久删除目标。其建议转向**一般**。此操作无法撤消。

## 另请参阅

* [LangSmith Engine](/langsmith/engine)：引擎如何工作、如何学习以及成本如何。
* [Review recommendations](/langsmith/engine-recommendations): Review the recommendations Engine makes and act on them.
* [Chat with Engine](/langsmith/ask-engine)：询问有关您的痕迹的问题并根据答案采取行动。

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/engine-goals.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。