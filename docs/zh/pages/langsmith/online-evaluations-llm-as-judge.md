<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Set up LLM-as-a-judge online evaluators | https://docs.langchain.com/langsmith/online-evaluations-llm-as-judge -->

# 设置 LLM 法官在线评估员

[Online evaluations](/langsmith/evaluation-concepts#online-evaluations) 提供您生产轨迹的实时反馈。这对于持续监控应用程序的性能非常有用，以识别问题、衡量改进并确保长期稳定的质量。

**[LLM-as-a-judge](/langsmith/evaluation-concepts#llm-as-judge)** 评估者使用法学硕士来评估痕迹，作为类人判断的可扩展替代品。本指南涵盖了评估单次运行的**运行级别**评估器。要评估整个对话线程，请参阅[multi-turn online evaluators](/langsmith/online-evaluations-multi-turn)。

> [!注意]
>
> 在线评估器默认延长跟踪保留时间。当代理环境使用基本保留时，您可以[opt out for an individual evaluator](/langsmith/evaluators#manage-evaluator-trace-retention)。其他行动仍然可以延伸这些痕迹。如果[extended retention is disabled for the organization or the workspace](/langsmith/data-purging-compliance#disable-extended-trace-retention)，则无论保存的环境默认值如何，评估都会继续，无需新的保留升级。

> [!提示]
>
> [⟦T0⟧](https://github.com/langchain-ai/langchain-skills/tree/main/skills/langchain-agent-monitoring) 技能可帮助您的编码代理选择优质信号并通过在线评估器对生产流量进行评分。要安装它，请参阅[LangSmith skills](/langsmith/skills)。

## 查看在线评估器

在[LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-online-evaluations-llm-as-judge)中，选择您的代理，转到**跟踪**，然后选择环境。要查看该环境的现有在线评估程序，请单击 **在线评估程序** 选项卡。

## 添加在线评估器1. 在[LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-online-evaluations-llm-as-judge)中，选择您的代理，转到**跟踪**，然后选择环境。
2. 单击**在线评估器**选项卡。
3. 单击**+ 评估器** 打开**添加评估器** 面板。
4. 选择以下选项之一：
   * **从头开始创建**：选择**LLM-as-a-Judge Evaluator**。
   * **附加现有评估器**：选择工作区中已有的评估器以重用它。
   * **从模板创建**：从现成的评估器开始。
5. 指定您的评估员。

## 对触发评估器的运行应用过滤器

您可以将过滤器应用于触发评估器的运行。您可能希望根据以下条件应用评估器：

* 运行时，[user left feedback](/langsmith/attach-user-feedback) 指示响应不令人满意。
* 调用特定工具的运行。请参阅[filtering for tool calls](/langsmith/filter-traces-in-application#example-filtering-for-tool-calls)了解更多信息。
* 与特定元数据片段匹配的运行（例如，如果您使用 `plan_type` 记录跟踪并且只想对来自企业客户的跟踪运行评估）。请参阅[adding metadata to your traces](/langsmith/add-metadata-tags)了解更多信息。
* 在其他评估者的分数满足条件（例如 `correctness` 分数低于 `0.5`）的情况下运行。请参阅[Chain evaluators](/langsmith/evaluators#chain-evaluators)了解更多信息。> [!注意]
>
> LangSmith 有两种过滤体验，您看到的过滤体验可能因页面而异。检查您正在使用的页面上的过滤器控件，看看哪一个适用：
>
> * **您可以在其中键入查询的搜索栏，通常左侧有范围选择器**：请参阅[Filter traces](/langsmith/filter-traces)。
> * **构建滤波器芯片的添加滤波器按钮**：参考[Filter traces (ClickHouse)](/langsmith/filter-traces-in-application)。

在评估器面板中，搜索栏位于**触发**下方。步骤请参考[Filter with the search bar](#filter-with-the-search-bar)。过滤器构建器位于**过滤器**下。

> [!提示]
>
> 当您为评估器创建过滤器时，检查运行通常很有帮助。打开评估器配置面板后，您可以检查运行并向其应用过滤器。您应用于运行表的任何过滤器都将自动反映在评估器的过滤器中。

> [!提示]
>
> 要将此评估者的分数包含在 Webhook 负载中，请向此代理环境上的 Webhook 规则添加反馈过滤器。不要依赖规则顺序。过滤器仅在分数存在后才触发 Webhook，例如搜索栏中的 `feedback.answer_usefulness:*` 或过滤器构建器中的 `eq(feedback_key, "answer_usefulness")`。有关更多信息，请参阅[Ensuring evaluations complete before the webhook fires](/langsmith/webhooks#ensuring-evaluations-complete-before-the-webhook-fires)。

### 使用搜索栏过滤**触发**设置评估器运行的内容，并确定搜索栏提供的[scopes](/langsmith/filter-traces#choose-what-a-filter-matches)：

* **线程**：匹配已完成的线程。评估者成为[multi-turn evaluator](/langsmith/online-evaluations-multi-turn)。
* **Traces**：仅匹配根运行。
* **运行**：匹配任何运行，包括子运行。

要过滤触发评估器的运行：

1. 在**触发**下，选择**跟踪**或**运行**。
2. 单击 **+ 过滤器** 打开搜索栏。
3. 从搜索栏左侧的范围选择器中选择一个范围。
4. 编写查询。例如，`metadata.plan_type:enterprise` 匹配`plan_type` 元数据为`enterprise` 的运行。语法和字段请参考[Query syntax](/langsmith/filter-traces#query-syntax)和[Fields](/langsmith/filter-traces#fields)。
5. （可选）要在其他范围中添加条件，请单击搜索栏右侧的“**添加过滤器范围**”图标。行与`AND`结合。

要在代理环境中重复使用保存为视图的过滤器，请单击 **保存的过滤器** 并选择视图。要将过滤器保存为视图，请参阅[Save a filter](/langsmith/filter-traces#save-a-filter)。要删除每个条件，请单击 **清除**。当您打开过滤器使用 [filter builder syntax](/langsmith/trace-query-syntax#filter-query-language) 的计算器（例如 `eq(feedback_key, "answer_usefulness")`）时，LangSmith 会将过滤器转换为搜索栏语法。如果无法转换部分过滤器，则会出现 **更新旧过滤器** 警告。保存之前在搜索栏中重写这些条件。

**示例数据**显示最近与过滤器匹配的成功运行。针对此运行映射提示变量。

## 配置采样率

配置采样率以控制触发自动化操作的过滤运行的百分比。例如，为了控制成本，您可能需要设置一个过滤器以仅将求值器应用于 10% 的迹线。为此，您可以将采样率设置为 0.1。

## 将规则应用于过去的运行或线程

要将规则应用于过去的运行或线程，请在 **配置评估器** 面板中：

1. 在**触发**下，选择**跟踪**、**运行**或**线程**。如果面板显示过滤器构建器，请在 **Source** 中选择 **Runs** 或 **Threads**。
2. 展开**高级**。
3. 在“**回填**”下，选择“**应用于从日期...开始的过去运行**或**应用到从日期...开始的过去线程**，然后输入日期。仅当您创建规则时才可以回填。回填不适用于使用 `trajectory` 变量的评估器，或具有 [**Thread** scope](/langsmith/online-evaluations-multi-turn#filter-threads-with-the-search-bar) 中的筛选器的线程级规则。欲了解更多信息，请参阅[Settings and constraints](/langsmith/online-evaluations-multi-turn#settings-and-constraints)。

当您回填 [thread-level evaluation rule](/langsmith/online-evaluations-multi-turn) 时，LangSmith 会查找在您选择的开始日期和创建规则的时间之间具有匹配跟踪活动的线程，然后应用规则的过滤器。一旦每个选定的线程空闲，LangSmith 评估其根运行历史并将反馈附加到线程中的代表性跟踪。回填完成后，规则保持活动状态，并通过正常的实时流程继续评估新的匹配线程。

> [!注意]
>
> 回填作为后台作业进行处理，因此您不会立即看到结果。

要跟踪回填进度，请打开代理环境的 **跟踪** 页面上的 **在线评估程序** 选项卡，然后单击评估程序行中的 **日志**。在线评估器日志类似于[automation rule logs](/langsmith/rules#view-logs-for-your-automations)。

1. 添加评估者姓名。
2. （可选）过滤您想要应用评估器的运行或配置采样率。
3. 选择**应用评估程序**。

## 设置支出限额您可以限制该评估者每周附加项目和数据集的 LLM 成本。默认情况下，适用组织范围的评估者限制。组织管理员可以通过在**高级**下的**支出限制**字段中设置自定义值来覆盖特定评估者的此设置。要删除覆盖并再次继承组织默认值，请单击“**重置为组织默认值**”。当每周支出达到有效限制时，LangSmith 会暂停该项目或数据集的评估程序，直到在世界标准时间星期一上午 12 点重置限制或手动增加限制。

详情请参阅[Track and limit evaluator spend](/langsmith/evaluator-spend)。

## 配置 LLM-as-a-judge 评估器

查看[LLM-as-a-judge evaluators](/langsmith/llm-as-judge#evaluator-templates)了解更多信息。

为了降低使用 OpenAI 模型的在线评估器的成本，您可以在 OpenAI 较慢的 [flex service tier](/langsmith/llm-as-judge#use-the-openai-flex-service-tier) 上运行它。

当您在 UI 中保存自定义 LLM 作为法官评估器时，LangSmith 会自动将其提示保存到提示中心。您无需单独保存提示。要找到它，请打开 **提示** 并从过滤器下拉列表中选择 **在评估器中使用**。 **所有提示** 过滤器排除评估器链接的提示。新的评估器提示使用名称 `eval_<evaluator_name>_<8-character suffix>`。 LangSmith 将评估者名称小写，并将字母、数字和下划线以外的字符替换为下划线。后缀包含八个随机小写字母或数字。

## 使用决策模型作为判断

您可以使用决策模型代替法学硕士作为判断。您定义的每个问题都会返回一个键入的答案，例如概率、选定的选项或分数，并且 LangSmith 将每个问题记录在其自己的反馈键下。参见[Set up decision model online evaluators](/langsmith/online-evaluations-decision-models)。

## 将多模式内容映射到评估器

如果您的跟踪包含图像、音频或文档等多模式内容，您可以将此内容包含在评估器提示中。有两种方法：* **使用跟踪中的 Base64 编码内容**：如果您的应用程序将多模式内容记录为跟踪中的 Base64 编码数据（例如，在运行的输入或输出中），您可以使用模板变量在评估器提示中直接引用此内容。评估器将从跟踪中提取 base64 数据并将其传递给 LLM。
* **使用痕迹中的附件**：与[offline evaluations with attachments](/langsmith/evaluate-with-attachments)类似，您可以在在线评估中使用痕迹中的附件。由于您的跟踪已经包含通过 SDK 记录的附件，因此您可以直接在评估器中引用它们。

  1. 从数据集页面选择 **+ Evaluator**。
  2. 在 **模板变量** 编辑器中，为附件添加一个变量以包括：
     * 如果要包含特定附件，可以使用建议的变量名称，例如`{{attachment.file_name}}`，这将在附件列表中映射带有`file_name`的文件，以将其传递给评估器。
     * 如果要包含所有附件，请使用 `{{attachments}`}\` 变量。

  ![Edit evaluator modal with an image attachment selected for the input.](https://mintcdn.com/langchain-5e9cc07a/PCte2XqN2om94BaK/langsmith/images/variable-multimodal-content-light.png?fit=max\&auto=format\&n=PCte2XqN2om94BaK\&q=85\&s=4f96e959ec461208c43add7c5c02b8b0)

然后，评估者可以在评估跟踪时访问这些附件。这对于需要执行以下操作的评估人员非常有用：* 验证图像描述是否与跟踪中的实际图像匹配。
* 检查转录是否准确反映了音频输入。
* 验证从文档中提取的文本是否正确。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/online-evaluations-llm-as-judge.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。