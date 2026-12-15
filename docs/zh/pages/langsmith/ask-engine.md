<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Ask Engine | https://docs.langchain.com/langsmith/ask-engine -->

# 询问引擎

在 LangSmith 和 Slack 中询问 LangSmith 引擎问题，以调查跟踪、创建资产以及配置警报和计划检查。

在 [LangSmith](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-ask-engine) 或 Slack 中询问 [LangSmith Engine](/langsmith/engine) 问题。引擎调查跟踪、创建数据集和评估器、配置警报并安排后续或定期报告。来自引擎的答案链接到支持跟踪和[Engine recommendations](/langsmith/engine-recommendations)。

## 去哪里询问引擎

您可以在两个地方询问引擎问题：

* **LangSmith**：在 [workspace](/langsmith/administration-overview#workspaces) 中任意位置的右上角标题中选择 **询问引擎**。在自托管 LangSmith 和 BYOC 中，按钮和面板标记为 **聊天**。按 `Cmd+I` (Mac) 或 `Ctrl+I` (Windows/Linux) 切换面板，然后按 `Cmd+Shift+O` 或 `Ctrl+Shift+O` 开始新对话。
* **Slack**：在安装了 LangSmith Slack 应用程序的任何频道中提及`@LangSmith Engine`，或直接向其发送消息。

## 开始吧

在 LangSmith 云上，计费管理员可以在您的组织可用的情况下启用 LangChain 提供的推理。否则，工作区管理员必须配置 [model provider](/langsmith/model-configurations) 并启用它与引擎进行对话。自托管和 BYOC 部署需要自己的模型提供程序。> [标签] LangSmith
>
> 在LangSmith向引擎提问：
>
> 1. 在 [LangSmith](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-ask-engine) 中打开[agent environment](/langsmith/agent-environments)、数据集或实验。
> 2. 选择右上角标题中的 **询问引擎**。
> 3. 询问有关您的痕迹、错误或评估的问题。

> [选项卡] 松弛
>
> 任何组织成员都可以为该组织连接一次 Slack。引擎使用与 [Engine notifications](/langsmith/engine-notifications#notify-a-slack-channel) 和 [alerts](/langsmith/alerts#step-4-configure-notification-channel) 相同的 LangSmith Slack 应用程序。
>
> 在 Slack 中向 Engine 询问问题：
>
> **1。将 Slack 连接到您的 LangSmith 组织**
>
> 如果您使用`smith.langchain.com`，请打开[Connect Slack](https://smith.langchain.com/slack-install?skipOnboarding=true)。确认页面显示正确的 LangSmith 组织，然后选择 **Continue to Slack**。
>
> 或者，转到 LangSmith 中的 **设置** > **组织集成**，然后选择 **连接 Slack**。
>
> **2。授权LangSmith Slack 应用程序**
>
> 选择您的 Slack 工作区并授权该应用程序。为了回答问题，Engine 需要获得权限才能读取提及该应用的消息并访问 Slack 电子邮件地址。
>
> 邀请该应用程序到您想要使用它的任何私人频道。
>
> **3。在频道或DM中提及@LangSmith引擎**
>
> 在任意通道中通过`@LangSmith Engine <request>`发起请求，或直接向LangSmith引擎发送消息。
>
> **4。链接您的LangSmith帐户**
>> 如果您尚未链接您的帐户，或者您的登录已过期，引擎会发送只有您可以看到的登录链接。该链接将在 10 分钟后过期。使用使用您的 Slack 电子邮件的 LangSmith 帐户登录并选择您的组织。然后引擎在线程中回答您的原始请求。

## 你可以问什么

包括代理名称或LangSmith链接以集中您的请求。您还可以参考您打开的页面或对话。

### 调查痕迹、线索和建议

引擎分析[agents and environments](/langsmith/observability-concepts#agents-and-environments)、个人[traces](/langsmith/observability-concepts#traces)、对话[threads](/langsmith/observability-concepts#threads)和[Engine recommendations](/langsmith/engine-recommendations)。对于建议，引擎还可以检查它引用的跟踪是否支持该建议。

**提示示例：**

* `"What is the error rate on this agent today?"`
* `"Why did latency spike yesterday?"`
* `"Which open recommendations for the support bot matter most?"`
* `"Do the traces on this recommendation actually support it?"`
* `"Did the user seem frustrated in this thread, and did they get what they needed?"`
* `"Summarize what happened in this trace and show where time was spent"`

### 创建资产和可视化

引擎可以从过滤的跟踪中创建[datasets](/langsmith/manage-datasets)，构建LLM作为判断[evaluators](/langsmith/evaluators)，比较[experiments](/langsmith/analyze-an-experiment)，并在评分之前解释[annotation queue](/langsmith/annotation-queues)中的运行在哪里满足或错过队列的规则。 Engine 还可以检查作为法官的法学硕士评估者与您的人工审阅者达成一致的频率，并帮助您改进它。当数字更容易以图片形式阅读时，例如按天计算的错误率或按模型计算的成本，引擎会在LangSmith中的答案下绘制图表。在 Slack 中，引擎会在其回复中附加图表或表格。对于可以重复使用的内容，请要求引擎在您的工作区数据上构建[custom app](/langsmith/custom-apps)。要更改注释队列向审阅者显示运行的方式，请要求引擎编写[custom view](/langsmith/annotation-queue-custom-views)。

**提示示例：**

* `"Make a dataset from this week's thumbs-down traces"`
* `"Add an LLM-as-judge helpfulness evaluator to this agent"`
* `"How often does my helpfulness evaluator agree with human reviewers?"`
* `"Which experiment performed best, and what patterns appear in the failures?"`
* `"Show examples with errors in this dataset"`

### 安排以后的工作

引擎可以随着时间的推移监视您的代理。您可以从 Slack 以及适用于您的工作区的 LangSmith 设置警报。一次性跟进和定期报告仅在 Slack 中有效。对于更广泛的目标，您还可以通过[hand off a goal](#hand-off-long-term-goals)让引擎进行跟踪。|请求类型|示例|结果出现在哪里 |谁拥有它以及它运行多长时间 |
| - | - | - | - |
| **警报** | `"Tell me if thumbs-down goes above 10%"` |从 Slack 通道设置：每次触发时该通道中都会有一条新消息。在 LangSmith 中设置：您选择的目的地，例如 Webhook。 |在代理环境上共享。运行直到具有所需权限的人将其删除。 |
| **一次性跟进**（仅限 Slack） | `"Check again after tomorrow's deploy"` |同样的 Slack 线程 |个人的。在确认的时间运行一次，发布其结果，然后结束。 |
| **定期报告或检查**（仅限 Slack）| `"Every Monday, summarize feedback on the support bot"` |同样的Slack线程，只有当有新东西时|个人的。运行直到您停止它、其结束日期已过或满足其停止条件。 |

#### 创建和管理警报

引擎可以根据简单语言请求创建、列出、更新、删除和测试[LangSmith alert rules](/langsmith/alerts)。如果您的请求没有编号，例如 `"Keep an eye on feedback"`，引擎会查看过去 7 天并建议您批准的阈值。警报在过去 1 到 60 分钟内监视一个代理环境上的一个号码。它可以监视运行计数、错误计数或率、平均延迟、成本或反馈分数。警报无法监视 p95 延迟、令牌计数、每日预算或多个代理。如果您要求其中之一，引擎会解释限制并提供它可以创建的最接近的警报。

要列出代理的警报，请询问 `"What alerts are on the support bot?"`。具有所需权限的用户可以更新或删除它们。

#### 安排后续行动和定期报告

后续报告和定期报告在 Slack 中进行。每项检查都会使用您的 LangSmith 权限运行，并在您询问的线程中发布。* **一次性跟进**：引擎与您确认时间，例如`"Check again after tomorrow's deploy"`。在确认的时间，引擎运行检查，将结果发布在同一线程中，然后结束。
* **重复报告和检查**：引擎确认第一次检查何时运行、重复频率以及何时结束。它使用您的 Slack 时区。设置结束日期，例如 `"Every day until Friday, report on the checkout-v2 rollout"`，或停止条件，例如 `"Check every 30 minutes until the deploy reaches production"`。每次检查后，引擎仅在有新内容时发布。
* **列出或停止**：要求`"What are you watching for me?"`列出您的后续行动和定期报告，然后告诉引擎停止哪一项。只有您可以看到或停止您的，并且您一次最多可以拥有 3 个。

#### 交出长期目标

有些请求需要持续的工作，而不是一次性的答复。在 Slack 中，分享更广泛的目标，例如 `"Reduce agent cost by 30% this quarter"`。引擎可以为代理设置目标并与您一起确定其指标。在LangSmith中，从[goal chat](/langsmith/engine-goals#create-a-goal)创建目标。然后，引擎会随着时间的推移跟踪目标，并在其下提出建议。目标仅在 LangSmith 云上可用。

### 获取有关 LangSmith 的帮助询问 Engine LangSmith 功能如何工作或在哪里可以找到某些内容。引擎还可以根据您的工作区已有的内容（例如代理、数据集和评估器）建议下一步要设置的内容。

**提示示例：**

* `"How do I do this in LangSmith?"`
* `"What should I set up next?"`

### 根据提示进行操作

在[Playground](/langsmith/prompt-engineering-concepts#playground)和[Prompt Hub](/langsmith/prompt-context-hub#prompts)中，引擎可以解释提示的作用并建议更改。

在 Playground 中，选择 **优化我的提示**，或要求引擎进行重写、新工具或输出架构。根据您的工作空间，Engine 要么将更改应用于打开的提示以供您查看，要么编写新文本并说明它将替换哪条消息，以便您可以将其粘贴到其中。要改进代理的提示，请要求 Engine 查看代理的跟踪并建议更改哪些内容。

## 批准和权限

每个请求都以发送者的LangSmith权限运行，并且每个操作都需要相应的访问权限。审核步骤取决于操作：* **警报**：引擎描述建议的警报更改，并在创建、更新或删除警报之前请求您的批准。
* **评估器**：在LangSmith中，引擎起草了评估器供您审核和创建。在 Slack 中，Engine 可以创建评估器，并在将其附加到代理之前进行询问。
* **目标**：引擎仅在您接受其报价后才设置目标。
* **其他资产**：一些请求的操作（例如从运行创建数据集）直接生效，无需单独的确认步骤。
* **Slack 中仅限请求者回答**：线程中的每个人都可以看到答案按钮，但只有发出请求的人才能选择它们。如果其他人选择了其中一项，引擎会私下告诉他们并且不会进行任何更改。

## 在 Slack 中询问引擎

在 Slack 中，Engine 在线程中回复结果和链接。* **在话题中回复**：如果您的组织可以使用，已链接其 LangSmith 帐户的用户可以在公共话题中回复，而无需再次提及 `@LangSmith Engine`。引擎会响应针对它的回复，并在人们互相交谈时保持安静。在私人频道和群组私信中，在每个回复中提及`@LangSmith Engine`。
* **队友跟进**：当队友在线程中提及`@LangSmith Engine`时，引擎会使用该队友自己的LangSmith权限运行。如果他们尚未链接其帐户，引擎会首先向他们发送私人登录提示。引擎只能读取队友帐户可以访问的内容。已在频道中发布的消息对其成员仍然可见。
* **通道中的跟踪数据**：通道中的每个人都可以读取引擎的回复，因此引擎不会在那里粘贴跟踪输入、输出或个人数据。它描述了它们并链接到它们。在一对一的直接消息中，只有您可以看到回复，因此引擎可以包含该数据。
* **Slack Connect 渠道**：在与其他组织共享的渠道中，引擎照常回答问题。它无法在那里创建警报或安排后续行动和定期报告。

## 使用和计费

### LangSmith 云可用的推理选项和使用限制取决于您组织的配置。计划详情请参阅[LangChain pricing](https://www.langchain.com/pricing)。有关使用情况和计费设置，请参阅[Manage billing](/langsmith/billing)。

#### 估计每个请求的使用量

通过LangChain提供的推理，每个对Engine的请求都会消耗LSU。以下估计针对新对话中的新请求。实际使用情况因引擎检查的数据量及其采取的步骤而异。

|任务|预计 LSU |
| - | - |
|检查代理的错误率或通过元数据过滤其跟踪 | \~0.15 |
|检查昨天的部署是否改变了错误率 | \~0.15 |
|起草故障模式在线评估器 | \~0.15 |
|设置错误率警报 | \~0.20 |
|分析一个月的运行以估算工具重试所花费的令牌 | \~0.20 |
|总结多圈螺纹或轨迹 | \~0.25 |
|发现线程中的幻觉或用户挫败感 | \~0.25 |
|本周失败最多的工具排名 | \~0.25 |
|针对失败的跟踪提出提示或工具修复建议 | \~0.30 |
|推荐评估者为代理构建 | \~0.35 |
|为注释队列编写自定义视图 | \~0.35 |
|比较两个实验并总结差异 | \~0.65 |当后续问题基于对话早期的上下文时，可以使用更少的 LSU。

> [!注意]
>
> 使用您自己的模型提供程序凭据时，引擎从 LangSmith 出口 IP 地址调用模型提供程序。如果您的模型提供商或代理通过 IP 限制流量，请将[Allowlist IP addresses](/langsmith/cloud-platform-features#allowlist-ip-addresses) 中列出的地址列入白名单。

### 自托管和 BYOC 部署

在自托管和[BYOC](/langsmith/byoc)部署中，引擎使用您配置的[model providers](/langsmith/model-configurations)。向引擎询问问题不会消耗 LSU。有关加密密钥、提供程序配置和 Helm 设置，请参阅 [Configure Insights and Engine chat on self-hosted LangSmith](/langsmith/self-host-insights-chat)。

## 故障排除* **引擎说您没有权限**：引擎强制执行您的 LangSmith 工作区角色。向工作区管理员请求所需的角色或权限以创建数据集、评估器或警报。
* **引擎在LangSmith云上停止应答**：检查LangChain提供的推理是否已启用且剩余使用量，或者您配置的模型提供程序是否可用。要求计费管理员查看使用限制，或要求工作区管理员查看模型配置。
* **该面板标记为聊天**：在自托管 LangSmith 和 BYOC 上，选择 **聊天** 向引擎询问问题。
* **引擎不会在 LangSmith** 中创建警报：LangSmith 中的对话式警报并非适用于每个工作区。从 Slack 或 [configure it in the UI](/langsmith/alerts) 创建警报。
* **提及 `@LangSmith Engine` 在 Slack 中没有响应**：验证您组织中的某人在 **设置** > **组织集成** 下连接了 Slack，并邀请 LangSmith 应用程序加入频道。* **后续或定期报告已停止**：如果您无法访问LangSmith，引擎会停止您的后续和定期报告，并在线程中发布注释。管理员恢复您的访问权限后重新设置它们。即使警报的创建者失去访问权限，警报也会继续运行。

## 另请参阅

* [LangSmith Engine](/langsmith/engine)：为您的代理提供建议、目标和修复建议。
* [Set up Engine](/langsmith/engine-setup)：为您的组织和代理环境启用引擎。
* [Engine notifications](/langsmith/engine-notifications)：配置 Slack、Jira 和 webhook 通知。
* [Alerts in LangSmith](/langsmith/alerts)：在UI中配置基于阈值的警报规则。
* [Manage billing](/langsmith/billing)：管理计划、支出限额和使用情况。
* [Configure Insights and Engine chat on self-hosted LangSmith](/langsmith/self-host-insights-chat)：自托管加密密钥和模型提供程序设置。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/ask-engine.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。