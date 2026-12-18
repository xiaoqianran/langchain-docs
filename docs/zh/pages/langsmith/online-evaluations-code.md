<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Set up online code evaluators | https://docs.langchain.com/langsmith/online-evaluations-code -->

# 设置在线代码评估器

[Online evaluations](/langsmith/evaluation-concepts#online-evaluations) 提供有关您的制作的实时反馈[traces](/langsmith/observability-concepts#traces)。这对于持续监控应用程序的性能非常有用：识别问题、衡量改进并确保长期稳定的质量。

代码评估器允许您直接在 LangSmith 中用 Python 或 JavaScript 编写评估器。通常用于验证数据的结构或统计属性。

> [!注意]
>
> 在线评估器默认延长跟踪保留时间。当代理环境使用基本保留时，您可以[opt out for an individual evaluator](/langsmith/evaluators#manage-evaluator-trace-retention)。其他行动仍然可以延伸这些痕迹。如果[extended retention is disabled for the organization or the workspace](/langsmith/data-purging-compliance#disable-extended-trace-retention)，评估将继续，无需新的保留升级，无论保存的环境默认值如何。

> [!提示]
>
> [⟦T3⟧](https://github.com/langchain-ai/langchain-skills/tree/main/skills/langchain-agent-monitoring) 技能可帮助您的编码代理选择优质信号并通过在线评估器对生产流量进行评分。要安装它，请参阅[LangSmith skills](/langsmith/skills)。

## 查看在线评估器

选择您的代理，转到**跟踪**，然后选择环境。要查看该环境的现有在线评估程序，请单击 **在线评估程序** 选项卡。

## 配置在线评估器

### 1. 导航至在线评估器选择您的代理，转到**跟踪**，然后选择环境。单击“**在线评估者**”选项卡，然后单击“**+ 评估者**”以打开“**添加评估者**”面板。然后选择以下选项之一：

* **从头开始创建**：选择**代码评估器**。
* **附加现有评估器**：选择工作区中已有的代码评估器以重用它。

### 2. 指定您的评估员

提供您的评估员的姓名。在代码中引用评估器时将使用此名称，并且也将是此评估器生成的反馈的名称。

### 3. 创建过滤器

例如，您可能希望根据以下条件应用特定的评估器：

* 在 [user left feedback](/langsmith/attach-user-feedback) 指示响应不令人满意的情况下运行。
* 调用特定工具的运行。请参阅[filtering for tool calls](/langsmith/filter-traces-in-application#example-filtering-for-tool-calls)了解更多信息。
* 与特定元数据片段匹配的运行（例如，如果您使用 `plan_type` 记录跟踪并且只想对来自企业客户的跟踪运行评估）。请参阅[adding metadata to your traces](/langsmith/add-metadata-tags)了解更多信息。> [!注意]
>
> LangSmith 有两种过滤体验，您看到的过滤体验可能因页面而异。检查您正在使用的页面上的过滤器控件，看看哪一个适用：
>
> * **您可以在其中键入查询的搜索栏，通常左侧有范围选择器**：请参阅[Filter traces](/langsmith/filter-traces)。
> * **构建滤波器芯片的添加滤波器按钮**：参考[Filter traces (ClickHouse)](/langsmith/filter-traces-in-application)。

在评估器面板中，搜索栏位于 **Trigger On** 下方：选择 **Traces** 或 **Runs**，单击 **+ Filter**，然后编写查询。 **线程**仅针对[advanced code evaluators](/langsmith/advanced-code-evaluators#evaluate-threads)出现。步骤请参考[Filter with the search bar](/langsmith/online-evaluations-llm-as-judge#filter-with-the-search-bar)。过滤器构建器位于**过滤器**下。

要处理来自早期评估器的反馈，请过滤此评估器的反馈键，然后从 `run["feedback"]` 读取分数，或从 [include extended stats](/langsmith/evaluators#include-extended-stats) 读取`run["feedback_stats"]` 分数。例如，要在存在 `answer_usefulness` 反馈时运行，请在搜索栏中使用 `feedback.answer_usefulness:*` 或在过滤器构建器中使用 `eq(feedback_key, "answer_usefulness")`。过滤器基于反馈键，而不是生成它的评估器，因此来自具有该键的任何源的反馈都会触发代码评估器。欲了解更多信息，请参阅[Chain evaluators](/langsmith/evaluators#chain-evaluators)。> [!提示]
>
> 当您为评估器创建过滤器时，检查运行通常很有帮助。打开评估器配置面板后，您可以检查运行并向其应用过滤器。您应用于运行表的任何过滤器都将自动反映在评估器的过滤器中。

### 4.（可选）配置采样率

配置采样率以控制触发自动化操作的过滤运行的百分比。例如，为了控制成本，您可能需要设置一个过滤器以仅将求值器应用于 10% 的迹线。为此，您可以将采样率设置为 0.1。

### 5.（可选）将规则应用于过去的运行

要将规则应用于过去的运行，请展开**高级**，选择**回填**下的**应用到从日期开始的过去运行...**，然后输入日期。这只有在创建规则时才有可能。注意：回填作为后台作业进行处理，因此您不会立即看到结果。

要跟踪回填进度，请打开代理环境的 **跟踪** 页面上的 **在线评估程序** 选项卡，然后单击评估程序行中的 **日志**。在线评估器日志类似于[automation rule logs](/langsmith/rules#view-logs-for-your-automations)。* 添加评估者姓名
* 可以选择过滤您想要应用评估器的运行或配置采样率。
* 选择 **应用评估器**

## 写出你的评估函数

> [!注意]
>
> 在沙盒可用的情况下，您在 LangSmith UI 中创建的新 Python 和 JavaScript 代码评估器是 [advanced code evaluators](/langsmith/advanced-code-evaluators)。他们可以安装公共软件包、发出网络请求以及使用工作区机密进行身份验证。
>
> 不具有高级功能的代码评估器具有以下限制。其中包括在高级功能成为默认功能之前创建的评估器，以及在没有沙箱的情况下部署的评估器。
>
> **允许的库**：您可以导入所有标准库函数，以及以下公共包（版本由捆绑的 Pyodide 版本提供）：
>
> ```
> numpy
> pandas
> jsonschema
> scipy
> scikit-learn
> pyyaml (import as yaml)
> ```
>
> **网络访问**：如果没有高级功能，您无法从代码评估器访问互联网。

代码评估器必须内联编写。我们建议在 LangSmith 中设置代码评估器之前在本地进行测试。

在 UI 中，您将找到一个面板，可让您内联编写代码以及一些起始代码。

代码评估器接受一个参数：* A `Run` ([reference](/langsmith/run-data-format))。这代表要评估的采样运行。

> [!注意]
>
> 当您针对数据集样本测试评估器以及评估器对实验运行进行评分时，LangSmith 将数据集示例作为第二个参数传递。否则，它仅通过运行。要在 Python 中处理这两种情况，请将函数定义为 `perform_eval(run, example=None)`。在没有高级功能的代码评估器中，仅接受 `run` 的函数会失败并显示 `TypeError: perform_eval() takes 1 positional argument but 2 were given`。

它们返回一个值：

* 反馈字典：一个字典，其键是您要返回的反馈类型，值是您对该反馈键给出的分数。例如，`{"correctness": 1, "silliness": 0}`会在运行时创建两种类型的反馈，一种说它是正确的，另一种说它并不愚蠢。

以下示例显示了一个函数，该函数验证实验中的每次运行是否具有已知的 JSON 字段：

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import json

def perform_eval(run):
  output_to_validate = run['outputs']
  is_valid_json = 0

  # assert you can serialize/deserialize as json
  try:
    json.loads(json.dumps(output_to_validate))
  except Exception as e:
    return { "formatted": False }

  # assert output facts exist
  if "facts" not in output_to_validate:
    return { "formatted": False }

  # assert required fields exist
  if "years_mentioned" not in output_to_validate["facts"]:
    return { "formatted": False }

  return {"formatted": True}
```

```javascript JavaScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
function perform_eval(run) {
    const outputToValidate = run.outputs;

    // Assert you can serialize/deserialize as json
    try {
        JSON.stringify(outputToValidate);
        JSON.parse(JSON.stringify(outputToValidate));
    } catch (e) {
        return { "formatted": false };
    }

    // Assert output facts exist
    if (!("facts" in outputToValidate)) {
        return { "formatted": false };
    }

    // Assert required fields exist
    if (!outputToValidate["facts"].hasOwnProperty("years_mentioned")) {
        return { "formatted": false };
    }

    return { "formatted": true };
}
```

## 保存并测试您的评估函数

保存您的评估员。对于高级代码评估器，请等待 [the build](/langsmith/advanced-code-evaluators#build-and-test-the-evaluator) 完成，然后单击 **测试** 在最近的运行中进行尝试。

保存后，评估器会对新采样的运行以及您选择回填的任何过去的运行进行评分。如果您更喜欢视频教程，请查看 LangSmith 课程简介中的 [Online Evaluations video](https://academy.langchain.com/pages/intro-to-langsmith-preview)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/online-evaluations-code.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。