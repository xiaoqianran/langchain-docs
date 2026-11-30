<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Set up automation rules | https://docs.langchain.com/langsmith/rules -->

# 设置自动化规则

虽然您可以手动筛选和处理来自 LLM 应用程序的生产日志，但随着您的应用程序扩展到更多用户，这通常会变得困难。 LangSmith 提供**自动化**，允许您对跟踪数据触发某些操作。您可以通过**项目类型**、**过滤器**、**采样率**和**操作**来定义自动化。

自动化规则可以触发以下操作：向数据集添加跟踪、添加到注释队列、触发 Webhook（例如，用于远程评估）或扩展数据保留。规则匹配单个运行或整个[threads](/langsmith/observability-concepts#threads)，具体取决于您选择的项目类型。您可以设置的一些自动化示例：

* 将所有带有负面反馈的跟踪发送到注释队列以供人工审核。
* 将所有跟踪或线程的 10% 发送到注释队列以供人工审核以抽查问题。
* 将评估器分数较低的所有跟踪发布到您的 webhook 端点。
* 升级所有有错误的跟踪，以延长数据保留时间。

> [!注意]
>
> 要配置在线评估，请访问[online evaluations](/langsmith/online-evaluations-llm-as-judge)页面。> [!注意]
>
> 当为该规则启用保留扩展时，自动化规则可以将匹配跟踪升级到 [extended data retention](/langsmith/usage-and-billing#data-retention-auto-upgrades)。这可确保保留符合自动化标准的跟踪（通常是对分析最有价值的跟踪）以供调查。 [workspace retention restriction](/langsmith/data-purging-compliance#disable-extended-trace-retention) 会覆盖这些设置，而不更改已保存的规则首选项。每种动作类型都有自己的默认值，详细信息请参阅[action-level retention settings](#configure-retention-for-rule-actions)。对于完全保留模型，请参阅[data retention auto-upgrades](/langsmith/usage-and-billing#data-retention-auto-upgrades)。

## 自动化规则如何执行

每个自动化规则都按照独立的轮询计划运行。如果同一项目有多个规则，则 Webhook 规则可能会在评估程序规则对运行进行评分之前对其进行处理，反之亦然。

在单个规则内，如果配置了多个操作，它们将按以下顺序执行：

1. 添加到注释队列。
2. 添加到数据集。
3. 触发网络钩子。
4. 运行在线评估器。
5. 运行自定义代码评估器。
6. 延长数据保留时间。
7. 触发警报。

如果您的工作流程要求在另一条规则触发时显示一条规则生成的数据（例如，您希望 Webhook 包含评估分数），请使用下游规则上的过滤器来显式创建该依赖项。例如，请参阅[Ensuring evaluations complete before the webhook fires](/langsmith/webhooks#ensuring-evaluations-complete-before-the-webhook-fires)。## 将项目类型设置为运行或线程

**项目类型**控件确定规则匹配的内容。将其设置为 **Runs**，规则会在每个匹配运行到达时对其进行评估。将其设置为**线程**，规则将等待对话完成，然后将其操作一次应用于整个线程。当您要查看或导出的单元是完整对话而不是单个回合时，请选择 **话题**。

在 [search bar filtering experience](#filter-with-the-search-bar) 中，**Trigger On** 下的 **Threads**、**Traces** 和 **Runs** 选项卡替换了 **Item Type** 控件。 **线程**按照本节中的描述工作。 **Traces** 和 **Runs** 都创建运行规则：**Traces** 仅匹配根运行，而 **Runs** 匹配任何运行，包括子运行。

线程规则需要一个将跟踪分组到线程中的代理环境。欲了解更多信息，请参阅[Configure threads](/langsmith/threads)。

### 配置线程规则

选择 **Threads** 会更改规则形式的三个部分：* **线程过滤器**：过滤器构建器将 **跟踪计数** 和 **线程 ID** 添加到可用字段。根据 **跟踪计数** 进行过滤，将规则范围限定为给定长度的对话。其他字段评估线程中的每个跟踪而不是整个线程，因此当任何跟踪匹配时，线程就匹配。例如，**状态** 上的筛选器会选择包含错误跟踪的每个线程，而不仅仅是上次跟踪出错的线程。在搜索栏体验中，筛选 **Thread** 范围内的整个线程的属性，例如 `turn_count`，以及 **Root run** 或 **Any run** 范围内线程包含的运行。对于每个范围支持的字段，请参阅[Fields](/langsmith/filter-traces#fields)。
* **操作**：表单提供**添加到注释队列**、**添加到数据集**或**触发 Webhooks**。

三个线程操作的行为如下：* **添加到注释队列**：将线程作为线程项添加到队列中。主题项目显示对话记录并仅支持标题反馈。关于运行项和线程项的区别，请参阅[annotation queue capability table](/langsmith/annotation-queues#single-run-annotation-queues)。
* **添加到数据集**：为每个匹配线程创建一个数据集示例。每个示例都包含该线程的完整对话。
* **触发 Webhooks**：发送一个有效负载，其顶级 `threads` 数组保存每个匹配的线程。欲了解更多信息，请参阅[Read a thread rule payload](/langsmith/webhooks#read-a-thread-rule-payload)。

### 设置线程空闲时间

线程规则仅在线程空闲后起作用。一旦提取了线程中的最后一个跟踪，LangSmith 就会等待代理环境上配置的空闲时间过去，这表示会话已完成。空闲时间默认为 10 分钟，且不能设置低于 2 分钟。

每个代理环境都有一个空闲时间，由其所有线程规则和 [multi-turn online evaluators](/langsmith/online-evaluations-multi-turn) 共享。更改值会影响所有这些。仅当尚未设置值时，环境中的第一个线程规则才应用默认值。要更改空闲时间，请单击规则表单中的值旁边或环境的 **跟踪** 页面上的 **编辑跟踪设置** 图标。这些限制限制了线程规则处理的内容：

* **运行时间必须少于一周**：当线程空闲时，只有过去 7 天的运行才符合条件。
* **每次执行最多 500 个线程**：单个执行最多处理 500 个匹配线程，按最近的活动排序。

### 延长线程的数据保留

[Data retention](/langsmith/usage-and-billing#data-retention-auto-upgrades) 是跟踪的属性，而不是线程的属性。当线程规则启用**扩展数据保留**时，它会升级**匹配线程中的每个跟踪**，而不仅仅是最近的跟踪。这些升级需要工作空间来允许延长保留时间。

由于每个跟踪都是单独升级的，因此保留较长的对话成本更高。作为交换，整个对话将被保留以供调查，而不是依次过期。

## 使用搜索栏过滤

> [!注意]
>
> LangSmith 有两种过滤体验，您看到的过滤体验可能因页面而异。检查您正在使用的页面上的过滤器控件，看看哪一个适用：
>
> * **您可以在其中键入查询的搜索栏，通常左侧有范围选择器**：请参阅[Filter traces](/langsmith/filter-traces)。
> * **构建滤波器芯片的添加滤波器按钮**：参考[Filter traces (ClickHouse)](/langsmith/filter-traces-in-application)。在规则表单中，搜索栏体验显示 **Trigger On** 部分，其中包含 **Threads**、**Traces** 和 **Runs** 选项卡。过滤器生成器体验在 **运行过滤器** 或 **线程过滤器** 上方显示 **项目类型** 控件。

在搜索栏体验中，选择“触发”下的“线程”、“跟踪”或“运行”，然后单击“+ 过滤器”打开搜索栏。 The scope selector to the left of the search bar sets which runs or threads a query matches, and the scopes it offers depend on the selected tab.查询语法参见[Query syntax](/langsmith/filter-traces#query-syntax)。对于每个范围匹配的内容，请参阅[Choose what a filter matches](/langsmith/filter-traces#choose-what-a-filter-matches)。

选项卡旁边还有两个控件：

* **保存的过滤器**：应用代理环境中的[saved filter](/langsmith/filter-traces#save-a-filter)。选择一个将替换规则的过滤器，并切换到与已保存过滤器范围匹配的选项卡。
* **清除**：删除规则的过滤器。

当您从代理环境的运行表创建规则时，表单以当前应用于该表的过滤器开始。使用过滤器构建器创建的规则将打开，其过滤器将转换为搜索栏语法。如果无法翻译过滤器，表单将显示**更新旧版过滤器**，并且在您在搜索栏语法中重写该过滤器之前，您无法保存规则。

在使用过滤器生成器的工作区中，使用搜索栏过滤器保存的规则显示这些过滤器为只读。您仍然可以编辑规则的其他设置。

## 查看自动化规则

在[UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-rules)中，选择您的代理，转到**跟踪**，然后选择环境。要查看该环境的现有自动化规则，请单击 **自动化** 选项卡。

## 创建规则

1. 在[UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-rules)中，选择您的代理，转到**跟踪**，然后选择环境。单击环境页面右上角的**+新建**，然后单击**新建自动化**。

2. 命名您的规则。

3. 选择**项目类型**，**运行**或**线程**。在搜索栏体验中，选择 **触发** 下的 **线程**、**跟踪** 或 **运行** 选项卡。项目类型决定哪些过滤器字段和操作可用，因此请在配置之前进行设置。欲了解更多信息，请参阅[Set the item type to runs or threads](#set-the-item-type-to-runs-or-threads)。4. 创建过滤器。在搜索栏体验中，在搜索栏中编写查询，如[Filter with the search bar](#filter-with-the-search-bar)中所述。否则，请使用过滤器构建器，其字段和运算符与 [Filter traces (ClickHouse)](/langsmith/filter-traces-in-application) 中描述的相同。

5. 配置 **采样率** 以控制触发自动化操作的过滤项目的百分比。该表单接受 0 到 100 之间的百分比。例如，50% 的采样率会将通过过滤器的项目的一半发送到操作。等效的 API 字段 `sampling_rate` 采用 0 到 1 之间的小数。

6. （可选）通过切换 **应用到过去的运行** 并输入 **回填自** 日期，将规则应用于过去的运行。对于话题规则，切换显示为**应用于过去的话题**。在搜索栏体验中，切换显示“**应用到过去的线程**”、“**应用到过去的跟踪**”或“**应用到过去的运行**”，与所选选项卡匹配。这只有在创建规则时才有可能。 **应用到过去的线程**仅适用于从 SmithDB 查询跟踪的部署。您无法将回填的现有运行规则切换为**线程**。

   > [!注意]
   >
   > 回填作为后台作业运行，因此结果不会立即显示。要跟踪其进度，[view the logs for your automations](#view-logs-for-your-automations)。7. 选择规则执行的操作。 **运行** 项目类型的规则支持以下每个操作。具有**线程**项目类型的规则仅支持**添加到注释队列**、**添加到数据集**和**触发 Webhooks**。

   * **添加到注释队列**：将匹配的运行或跟踪添加到 [annotation queue](/langsmith/annotation-queues) 作为运行项。相反，话题规则将整个对话添加为话题项。如需手动添加螺纹，请参阅[Assign runs and threads](/langsmith/annotation-queues#assign-runs-and-threads-to-a-single-run-queue)。
   * **添加到数据集**：运行规则将跟踪的输入和输出添加到[dataset](/langsmith/evaluation-concepts#datasets)。线程规则为每个匹配线程创建一个示例。每个示例都包含该线程的完整对话。
   * **触发 Webhooks**：将匹配的项目发布到规则上配置的每个 [webhook](/langsmith/webhooks) URL。
   * **延长数据保留**：延长使用基本保留 [(refer to the data retention docs for more details)](/langsmith/usage-and-billing#data-retention) 的匹配跟踪的数据保留期限。

   每个操作还有其自己的**扩展数据保留**开关。有关默认值以及谁可以更改它们，请参阅[Configure retention for rule actions](#configure-retention-for-rule-actions)。

## 配置规则操作的保留每个操作都有一个独立的**扩展数据保留**开关，用于控制匹配跟踪是否升级到[extended retention](/langsmith/usage-and-billing#data-retention-auto-upgrades)。这些切换是仅限管理员控制，由 [⟦T3⟧](/langsmith/organization-workspace-operations#rules) 权限控制。没有它的工作区成员会看到切换已禁用，但仍然可以创建和编辑规则而不影响保留设置。

两种项目类型的默认值相同：

* **添加到数据集**：默认关闭。启用切换以升级匹配的跟踪。
* **添加到注释队列**：默认开启。禁用切换以跳过升级匹配跟踪。
* **触发 Webhooks**：默认关闭。启用切换以升级匹配的跟踪。
* **延长数据保留**：始终升级匹配的跟踪。
* **在线/代码评估器**：启用保留设置后升级评分跟踪。

对于线程规则，启用的切换会升级匹配线程中的每个跟踪。欲了解更多信息，请参阅[Extend data retention for a thread](#extend-data-retention-for-a-thread)。

如果工作区[disables extended trace retention](/langsmith/data-purging-compliance#disable-extended-trace-retention)，则没有任何操作升级跟踪，并且保存的切换保持不变。当限制处于活动状态时，UI 不允许您使用 **扩展数据保留** 操作创建新规则。

## 查看自动化日志日志显示您的规则是否按预期运行。要查看它们，请在 **跟踪** 页面上打开代理环境的 **自动化** 选项卡，然后单击规则行中的 **日志**。

日志选项卡允许您：

* 查看指定时间段内指定规则处理的所有运行。
* 如果特定规则执行触发了错误，您可以将鼠标悬停在错误图标上查看错误消息。
* 您可以通过过滤规则的创建时间戳来监控回填作业的进度。这是因为回填从规则创建时开始。
* 使用 **查看运行** 按钮检查自动化规则应用到的运行。对于将运行作为示例添加到数据集的规则，您可以查看生成的示例。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/rules.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。