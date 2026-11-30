<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Monitor LLM Gateway activity | https://docs.langchain.com/langsmith/llm-gateway-monitoring -->

# 监控 LLM 网关活动

跟踪 LLM 网关支出并可视化网关流量、延迟、错误、成本和令牌。

> [!注意]
>
> LLM 网关位于[beta](/langsmith/release-stages)。

LLM 网关记录其路由的每个请求，因此您可以监控代理的花费以及网关的流量随时间的变化情况。在 LLM Gateway 中，有两个选项卡涵盖此内容：

* **使用**：查看一个[workspace](/langsmith/administration-overview#workspaces)通过网关累积了多少LLM成本，并深入了解其背后的用户、密钥、模型和其他维度。
* **监控**：查看和编辑有关网关指标（例如请求量、延迟、错误率、成本和令牌）的图表仪表板。

这两个选项卡都需要工作区中的 `runs:read-stats` 和 `projects:read` [permissions](/langsmith/rbac)，以及 Plus 或 Enterprise [plan](/langsmith/pricing-plans)。 **监控**选项卡还需要 `charts:read`。

## 跟踪法学硕士支出

**使用情况**选项卡显示工作空间通过网关累积的 LLM 成本。用它来：

* 比较一段时间内的支出。
* 确定导致该支出的用户组、用户、API 密钥、模型、提供商和请求标头值。
* 花费[chargebacks](#attribute-spend-for-chargebacks)的属性。

### 对 LLM 支出进行分组和过滤在“使用情况”选项卡中，选择“**细分依据**”以按以下维度之一对支出进行分组：

* **用户组**：属性花费到与调用网关的个人访问令牌关联的用户的[user groups](/langsmith/user-groups)。多个组中的用户都会计入每个组，因此用户组的总支出可能会超过总支出。
* **用户**：与调用网关的个人访问令牌关联的用户的属性。使用工作区或组织范围的服务密钥发出的请求显示为 **与任何用户无关**。
* **API key**：调用网关的LangSmith API key 的属性。
* **模型**：用于请求的模型的属性。
* **模型提供者**：属性花费给服务请求的提供者，例如OpenAI或Anthropic。
* **自定义维度**：属性用于应用程序发送的 `X-Gateway-*` 请求标头的值。

当您选择 **自定义维度** 时，请在显示的字段中输入标题名称。该字段默认为`X-Gateway-Service`，`X-Gateway-`前缀是可选的。没有标头的请求出现在**无值**下。有关如何发送这些标头，请参阅[Header-based policies](/langsmith/llm-gateway-header-policies)。选择维度后，使用相邻的过滤器仅显示您选择的实体。

### 设置时间范围和粒度

使用图表右上角的控件来定义页面上每个摘要、图表和表格涵盖的时间段：

* **时间范围**：选择从一天到一年的预设范围，或选择自定义日期。日期和时间段使用 UTC。
* **聚合粒度**：将支出分组为每小时、每天或每周的存储桶。可用选项取决于所选时间范围的长度。

### 解读支出摘要

图表上方的卡片总结了所选工作区、时间范围、维度和过滤器的支出和令牌：

* **总支出**：所选时间范围内网关支出的总和。
* **每小时、每日或每周平均**：总支出除以所选范围内的时间段数量。
* **每小时、每日或每周平均/维度**：每个时间段内每个选定实体的平均支出。当您尚未应用实体过滤器时，此指标将使用支出前 10 个实体。
* **总令牌数**：在选定的时间范围内通过网关路由的请求中的令牌数。### 分析图表和表格

堆叠条形图显示每个实体如何在每个时间段内贡献支出。将鼠标悬停在栏上可查看存储桶总数以及每个可见实体的贡献。

该表总结了相同的选择，每个可见实体一行。用它来比较：

* **每小时、每日或每周平均**：实体的总支出除以时间段数量。
* **支出份额**：实体支出的百分比。
* **总支出**：实体在选定时间范围内的总支出。

要下载该表，请单击时间范围旁边的 **导出 CSV** 图标。该文件涵盖当前细分、过滤器和时间范围的每个实体，包括表尚未加载的行，最多 100 个实体。来自任何其他实体的支出都显示在 **其他** 行中，因此文件的总计与摘要卡匹配。要向下钻取，请选择一行以打开该实体的详细视图。从**分组依据**中选择一个维度以进一步细分其支出，例如按用户或自定义标头划分的 API 密钥支出。详细视图有自己的过滤器、时间范围和粒度控件，这些控件不会更改主视图上的控件。

> [!提示]
>
> 在用户、API 密钥或自定义标头值的详细视图中，单击 **查看跟踪** 以打开 **跟踪** 选项卡，该选项卡在详细视图的时间范围内筛选到该实体的请求。对于每个跟踪记录的内容，请参阅[View LLM Gateway traces](/langsmith/llm-gateway-traces)。

### 退款属性支出

退款将 LLM 成本返还给产生这些费用的客户、租户或成本中心。由于每个请求都通过网关路由，因此 **使用情况** 选项卡可以按照您计费的相同线路划分支出。选择与您的收费对象相匹配的维度：* **成本中心，例如部门、内部组或产品**：为每个组提供自己的 [service key](/langsmith/llm-gateway-authentication#choose-a-key-type)，然后按 **API 密钥** 进行细分。或者，让每个组的应用程序发送一个标头，例如 `X-Gateway-Cost-Center`，然后按 **自定义维度** 进行细分。如果您的成本中心与您的 [user groups](/langsmith/user-groups) 匹配并且每个用户仅属于一个组，则按 **用户组** 进行细分。
* **应用程序的最终客户**：让您的后端在为客户发出的每个请求上发送一个标头，例如 `X-Gateway-Customer-Id`，然后按 **自定义维度** 进行细分。要限制每个客户的支出，请参阅[Cap spend per end customer](/langsmith/llm-gateway-header-policies#cap-spend-per-end-customer)。
* **个人用户**：让每个用户使用自己的个人访问令牌调用网关，然后按 **用户** 进行细分。
* **自定义维度**：要根据任何其他属性（例如环境）进行计费，请让您的应用程序在 `X-Gateway-*` 标头中发送其值，然后按 **自定义维度** 进行细分。

## 可视化网关指标

LLM 网关中的 **监控** 选项卡是基于工作区的 `gateway` 跟踪项目构建的 [custom dashboard](/langsmith/dashboards#custom-dashboards)，其中网关 [traces every request](/langsmith/llm-gateway-traces#find-gateway-traces)。使用它来观察所有网关流量的请求量、延迟、错误、成本和令牌使用情况，并为您的团队跟踪的指标添加图表。该工作区有一个网关仪表板，当具有 `charts:create` 权限的用户第一次打开该选项卡时，LangSmith 将创建该仪表板。在此之前，其他用户会看到**网关监控尚未设置**。仪表板以与 [prebuilt dashboard](/langsmith/dashboards#dashboard-sections) 相同部分的图表开始：

* **跟踪**：跟踪计数、延迟和错误率。
* **LLM 呼叫**：LLM 呼叫计数和延迟。
* **成本和令牌**：总成本、每个跟踪的成本以及输入和输出令牌。

添加图表需要`charts:create`权限：

1. 在 LLM 网关中，选择 **监控** 选项卡。
2. 单击**+ 图表** 打开图表创建窗格，或将**图表** 拖至仪表板上所需的位置。
3. 配置图表的指标、过滤器、分组和可视化。此仪表板上的图表读取自 `gateway` 项目。对于每个选项，请参阅[Chart configuration](/langsmith/dashboards#chart-configuration)。
4. 单击“**创建**”。

要在图表之间添加注释，请单击或拖动 **+ 文本**。要重新排序图表或设置仪表板的时间范围，请参阅[Arrange your dashboard](/langsmith/dashboards#arrange-your-dashboard)。

## 另请参阅* [Spend policies](/langsmith/llm-gateway-spend-policies)：组织、工作区、用户和 API 密钥的支出上限。
* [Header-based policies](/langsmith/llm-gateway-header-policies)：发送**自定义维度**分组所依据的请求标头，并限制每个标头值的支出。
* [View LLM Gateway traces](/langsmith/llm-gateway-traces)：检查支出和图表背后的各个请求。
* [Monitor agents with dashboards](/langsmith/dashboards)：构建和配置自定义仪表板。
* [View usage](/langsmith/view-usage)：查看 LangSmith 跟踪使用情况和计费，与 LLM 网关支出分开。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/llm-gateway-monitoring.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。