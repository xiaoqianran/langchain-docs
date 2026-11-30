<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Monitor agents with dashboards | https://docs.langchain.com/langsmith/dashboards -->

# 使用仪表板监控代理

仪表板汇总您的 [trace](/langsmith/observability-concepts#traces) 数据，以便您可以发现趋势并监控客服人员的健康状况。在 [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-dashboards) 中，在 **Monitoring** 页面的 **Analytics** 选项卡上找到预构建的仪表板，并在侧边栏 **Workspace** 下的 **Dashboards** 页面上找到自定义仪表板。

LangSmith提供两种仪表板类型：

* **预建仪表板**：为每个[agent environment](/langsmith/agent-environments)自动生成。
* **自定义仪表板**：您可以根据需要配置的图表集合。根据您的[platform setup](/langsmith/platform-setup)，有两种体验可供选择：
  * [**Custom dashboards**](#custom-dashboards)：适用于LangSmith Cloud US，以及LangSmith 自托管安装[query SmithDB](/langsmith/self-host-smithdb-features)。
  * [**Custom dashboards (legacy)**](#custom-dashboards-legacy)：适用于LangSmith Cloud EU/APAC，以及LangSmith 查询 ClickHouse 的自托管安装。

## 预建仪表板

预构建的仪表板涵盖基本指标，例如跟踪计数、错误率和令牌使用情况。要打开环境的预构建仪表板，请单击其 **跟踪** 页面右上角的 **仪表板**。**监控**的**分析**选项卡需要代理，其仪表板选择器将两种类型分为选项卡：**环境**列出每个代理环境的预构建仪表板，**自定义**列出标有该代理的 [resource tag](/langsmith/set-up-resource-tags) 的自定义仪表板。没有该标签的自定义仪表板不会出现在代理的选择器中。

### 仪表板部分

预构建的仪表板分为以下部分：

|部分|它显示了什么 |
| :- | :- |
|痕迹|跟踪计数、延迟和错误率。 [trace](/langsmith/observability-concepts#traces) 是与单个操作相关的[runs](/langsmith/observability-concepts#runs) 的集合。例如，如果用户请求触发代理，则该代理调用的所有运行都将成为同一跟踪的一部分。 |
|法学硕士来电| LLM 调用次数和延迟。包括运行类型为“llm”的所有运行。 |
|成本和代币 |总和每条轨迹的令牌计数和成本，按令牌类型细分。成本使用[LangSmith's cost tracking](/langsmith/log-llm-trace#provide-token-and-cost-information)来衡量。 |
|工具|按工具名称细分的工具运行的运行计数、错误率和延迟统计信息。包括运行类型为“工具”的运行。仅限于前 5 个最常出现的工具。 ||运行类型 |根运行的直接子运行的运行计数、错误率和延迟统计信息。这有助于理解代理的高级执行路径。限制为前 5 个最常出现的运行名称。 |
|反馈分数 |前 5 种最常出现的反馈类型的汇总统计数据。图表显示数字反馈的平均分数和分类反馈的类别计数。 |

### 分组依据

使用 group by 按 [user](/langsmith/users#group-charts-by-user) 或对您的代理重要的 [run tag or metadata](/langsmith/add-metadata-tags) 键拆分数据。全局分组依据设置位于仪表板的右上角，适用于除 **工具** 和 **运行类型** 之外的每个图表，它们已经应用了分组依据。

> [!注意]
>
> 在向运行添加元数据时，我们建议在跟踪以及特定运行（例如 LLM 调用）上使用相同的元数据。元数据和标签不会从父运行传播到子运行，反之亦然。如果您想查看按元数据键分组的跟踪图表和 LLM 调用图表，则跟踪（根运行）和 LLM 运行都需要 [metadata attached](/langsmith/add-metadata-tags)。

## 自定义仪表板

> [!注意]
>
> 适用于 LangSmith [Cloud](/langsmith/cloud) US，以及LangSmith [Self-hosted](/langsmith/self-hosted) 安装[query SmithDB](/langsmith/self-host-smithdb-install#step-6-switch-queries-to-smithdb)。创建定制的图表集合来跟踪对您的客服人员最重要的指标。

### 创建一个新的仪表板

1. 在侧栏中的 **工作区** 下，选择 **仪表板**。
2. 单击**+ 仪表板**。
3. 为您的仪表板指定名称和描述。
4. 单击“**创建**”。

### 将图表添加到您的仪表板

1. 在仪表板中，单击 **+ 图表** 以打开 **创建图表** 窗格。
2. 在**选择图表名称**下输入名称。如果将其留空，图表的名称将来自指标，例如 **总代币总和图表**。
3. （可选）单击窗格标题旁边的 **+ 添加描述** 以描述图表。

窗格的右侧在其顶部的时间范围内预览图表，例如**过去 7 天**，其下方列出了匹配的运行。一旦您选择了至少一个指标，就会出现预览。

### 图表配置

#### 从模板开始（可选）

要从模板开始，请在 **从模板开始** 下选择一个。模板涵盖常见的可观察性用例，例如：

* 随时间变化的错误率
* 按模型划分的平均延迟
* 运行量
* 法学硕士运行百分比
* 代币随时间的使用情况或者，使用 **搜索模板** 查找另一个模板。

#### 选择数据源

在 **选择代理或数据集** 下，单击 **+ 添加** 以查找源。使用弹出窗口顶部的选项卡在两种源类型之间切换：**跟踪**和**数据集**。

* **跟踪**：为每个图表添加一个或多个代理环境。每个选定的环境均显示为一个芯片，其中显示代理名称和环境，例如**生产**。 LangSmith 池在每个选定的环境中运行到一个集合中，而不是单独显示每个环境。要按环境细分结果，请使用 [Group by](#filter-and-group)。
* **数据集**：为每个图表选择一个数据集。
  * 以静默方式选择第二个数据集来替换前一个数据集。
  * 图表取自环境或数据集，而不是两者。在选择环境时选取数据集（反之亦然）会清除现有选择。

#### 选择一个指标

在 **选择指标** 下，从列表中选择一个指标：|公制|描述 |聚合|
| :- | :- | :- |
|计数 |运行次数。 | — |
|延迟 |超过 `latency_seconds` 的聚合。 |平均值、百分位数（p50 或 p99）|
|第一个代币的时间 | `first_token_seconds` 上的聚合。 |百分位数（p50 或 p99）、平均值 |
|代币 |选择总计、输入或输出标记。 |总和、平均值、百分位数 |
|成本|选择总成本、输入成本或输出成本。 |总和、平均值、百分位数 |
|反馈 |选择反馈键。 |平均值、最小值、最大值 |
|比率|定义分子和分母，每个分子和分母都有自己的过滤器。对于错误率、LLM 运行份额等有用。 — |

选择一个指标后，其卡片会显示它们适用的**变体**和**聚合**下拉列表。例如，**Tokens** 指标默认为 **Total** 变体和 **Sum** 聚合。要比较一个图表上的指标，请单击 **+ 添加另一指标**。要使用多个指标进行过滤，请阅读以下[Filter and group](#filter-and-group)部分。

#### 过滤和分组

使用过滤器细化图表上显示的数据，并将其分成多个系列和组。> [!注意]
>
> LangSmith 有两种过滤体验，您看到的过滤体验可能因页面而异。检查您正在使用的页面上的过滤器控件，看看哪一个适用：
>
> * **您可以在其中键入查询的搜索栏，通常左侧有范围选择器**：请参阅[Filter traces](/langsmith/filter-traces)。
> * **构建滤波器芯片的添加滤波器按钮**：参考[Filter traces (ClickHouse)](/langsmith/filter-traces-in-application)。

在图表编辑器中，搜索栏体验在每个指标卡中显示 **Traces** 和 **Runs** 选项卡。搜索栏本身隐藏在**+过滤器**后面，直到指标具有过滤器。有关图表特定步骤，请参阅[Filter with the search bar](#filter-with-the-search-bar) 或[Filter with filter chips](#filter-with-filter-chips)。

数据集源在这两种体验中都不支持筛选器。数据的范围由选定的数据集决定。

**分组**通过以下两种方式之一在同一图表上创建多个系列：1. **分组依据**：根据一个属性自动将数据分成系列。可用属性：运行名称、运行类型、标签、环境、[Metadata](/langsmith/add-metadata-tags)（具有 `metadata.ls_model_name` 等路径）、[User](/langsmith/users#group-charts-by-user)（`user_id` 元数据键）和反馈键（仅适用于 **Count** 指标）。小组按频率排名，上限为前 20 名。
2. **数据系列**：使用**添加另一个指标**按钮手动添加指标。每个系列都可以带有自己的过滤器，因此您可以在同一图表上将“状态为错误的计数”与“状态为成功的计数”进行比较。

> [!注意]
>
> 分组依据和多指标在单个图表上是互斥的。只允许有一个分组依据属性。圆环图、排名条形图和表格图不支持多个数据系列（多余的数据将被删除或阻止）。

#### 使用搜索栏过滤图表过滤器使用与代理环境的运行表相同的搜索栏和查询语法。每个指标卡都拥有自己的过滤器，因此**选择指标**下面的部分显示为**分组依据**并且仅包含**+添加组**。表格图表没有度量卡。他们将 **Pick metric** 替换为包含单个过滤器的 **Filter & group** 部分，后跟 **grouped by** 和 **+ Add Group**。

选择指标后，过滤器将显示在指标卡中：

* **跟踪**和**运行**：选择指标的计数内容。 **跟踪**，新指标的默认值，仅匹配根运行。 **运行** 匹配任何运行，包括子运行。
* **+ 过滤器**：打开搜索栏。运行查询匹配的范围选择器集：**Traces** 提供 **Root run** 和 **Any run** 范围，而 **Runs** 添加 **Single run** 范围。有关查询语法和可过滤的字段，请参阅[Query syntax](/langsmith/filter-traces#query-syntax)和[Fields](/langsmith/filter-traces#fields)。对于每个范围匹配的内容，请参阅[Choose what a filter matches](/langsmith/filter-traces#choose-what-a-filter-matches)。
* **保存的过滤器**：列出每个选定代理环境的 [saved filters](/langsmith/filter-traces#save-a-filter)，按环境分组。选择其中一个将替换指标的筛选器及其 **跟踪** 或 **运行** 选择。仅列出图表可以使用的运行级别已保存过滤器。* **清除**：删除指标的过滤器。

对于比率度量，度量卡上的过滤器适用于分子和分母。 **分子**和**分母**也各自采用自己的过滤器，与各个运行相匹配。

当您打开过滤器使用 [filter builder syntax](/langsmith/trace-query-syntax#filter-query-language) 的图表时，编辑器会将这些过滤器转换为搜索栏语法。如果无法转换过滤器，编辑器会显示错误并保持保存的图表不变。

#### 带过滤芯片的过滤器

过滤器的显示位置取决于图表有多少个指标：

* **单一指标**：在 **过滤器和组** 部分中添加一个 **+ 添加过滤器**。它适用于该指标。
* **多个指标**：每个指标都有自己的 **+ 添加过滤器** 内嵌在其卡中的 **选择一个指标** 下。没有单独的图表范围过滤器。
* **比率**：**分子**和**分母**各自也有自己的**+过滤器**。新过滤器匹配[run](/langsmith/observability-concepts#runs)级别。要扩大它，请打开过滤器选择器底部的**高级**子菜单，然后选择**跟踪**，它在[trace](/langsmith/observability-concepts#traces)（根运行）级别匹配，或**树**，它包括整个跟踪树（如果其中有任何运行匹配）。然后，**高级**项目命名活动范围，例如**高级树过滤器**。单击旁边的 **X** 以重置为运行过滤器。分子和分母过滤器没有**高级**子菜单，并且始终在运行级别匹配。过滤语法请参考[Filter traces (ClickHouse)](/langsmith/filter-traces-in-application)。

#### 选择可视化

在 **选择可视化** 下，选择一种类型：

* 线路
* 堆叠条
* 关键绩效指标
* 排名栏
* 甜甜圈
* 表

### 保存和管理图表

* 单击 **创建** 将图表保存到仪表板。
* 通过单击图表右上角的三点按钮来编辑或删除图表。
* 通过单击图表右上角的三线按钮并选择 **+ 克隆** 来克隆图表。这将打开一个新的图表创建窗格，其配置与原始图表相同。

### 安排你的仪表板* **对图表重新排序**：拖动任何图表的标题以将其在网格中移动。
* **仪表板时间范围**：在仪表板顶部设置一次。每个图表都使用此范围，除非它覆盖其自己的存储桶大小。
* **克隆仪表板**：使用仪表板标题中的复制图标。克隆 [prebuilt dashboard](#prebuilt-dashboards) 将其图表转换为完全可编辑的自定义图表。

## 自定义仪表板（旧版）

> [!注意]
>
> 适用于 LangSmith [Cloud](/langsmith/cloud) EU/APAC 客户，以及查询 ClickHouse 的 LangSmith [Self-hosted](/langsmith/self-hosted) 安装。

创建定制的图表集合来跟踪对您的客服人员最重要的指标。

### 创建一个新的仪表板

1. 在侧栏中的 **工作区** 下，选择 **仪表板**。
2. 单击**+ 仪表板**。
3. 为您的仪表板指定名称和描述。
4. 单击“**创建**”。

### 将图表添加到您的仪表板

1. 在仪表板中，单击 **+ 新建图表** 以打开图表创建窗格。
2. 为您的图表指定名称和描述。
3. 配置图表。

### 图表配置

#### 选择环境和过滤器运行* 选择一个或多个代理环境来跟踪指标。
* 使用**图表过滤器**部分来优化匹配运行。此过滤器适用于图表中的所有数据系列。欲了解更多信息，请查看[filtering traces (ClickHouse)](/langsmith/filter-traces-in-application)上的指南。

#### 选择一个指标

* 从下拉菜单中选择一个指标来设置图表的 y 轴。选择环境和指标后，LangSmith 将显示图表预览和匹配运行。
* 对于某些指标（例如延迟、代币使用、成本），LangSmith支持比较同一单位的多个指标。例如，您可能需要一张可以看到提示标记和完成标记的图表。每个指标显示为单独的行。

#### 分割数据

有两种方法可以在图表中创建多个系列（即在图表中创建多条线）：

1. **分组依据**：按 [run tag or metadata](/langsmith/add-metadata-tags)、运行名称或运行类型对运行进行分组。 Group by 根据所选字段自动将数据拆分为多个系列。默认按频率分组为前 5 个元素，最多可配置 20 个。
2. **数据系列**：使用单独的过滤器手动定义多个系列。这对于比较单个指标内的粒度数据非常有用。

#### 选择图表类型* 选择折线图和条形图进行可视化。

### 保存和管理图表

* 单击 **保存** 将图表保存到仪表板。
* 通过单击图表右上角的三点按钮来编辑或删除图表。
* 通过单击图表右上角的三线按钮并选择 **+ 克隆** 来克隆图表。这将打开一个新的图表创建窗格，其配置与原始图表相同。

## 链接到仪表板

您可以直接从代理环境链接到任何仪表板。默认情况下，选择该环境的预构建仪表板。如果您有想要链接的自定义仪表板：

1. 在您的代理环境中，单击 **仪表板** 按钮旁边的三个点。
2. 选择要设置为新默认值的仪表板。

## 示例：用户旅程监控

使用监控图表来映射代理在特定节点做出的决策。

考虑一个电子邮件助理代理。在特定节点，它会做出有关电子邮件的决定：

* 发回电子邮件。
* 通知用户。
* 无需回复。

您可以创建一个图表来跟踪和可视化这些决策的细分。

**创建图表**1. **指标选择**：选择指标`Run count`。
2. **图表过滤器**：添加树过滤器以包含名称为 `triage_input` 的所有轨迹。这意味着您只包含命中 `triage_input` 节点的跟踪。还为 `Is Root` is `true` 添加图表过滤器，因此计数不会因跟踪中的节点数量而增加。
3. **数据系列**：为`triage_input`节点所做的每个决策创建一个数据系列。决策的输出存储在输出对象的`triage.response`字段中，决策的值是`no`、`email`或`notify`。每个决策都会在图表中生成一个单独的数据系列。

   ![Decision at node](https://mintcdn.com/langchain-5e9cc07a/aKRoUGXX6ygp4DlC/langsmith/images/decision-at-node.png?fit=max\&auto=format\&n=aKRoUGXX6ygp4DlC\&q=85\&s=eb98a2c2c7988b5b6c5c3db9740ed172)

现在，您可以可视化随着时间的推移在 `triage_input` 节点做出的决策。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/dashboards.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。