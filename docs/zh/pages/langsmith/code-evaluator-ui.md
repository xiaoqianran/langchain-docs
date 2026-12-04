<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: How to define a code evaluator | https://docs.langchain.com/langsmith/code-evaluator-ui -->

# 如何定义代码评估器

[LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-code-evaluator-ui) 中的代码评估器允许您直接在界面中使用 Python 或 TypeScript 代码编写自定义评估逻辑。与使用模型来评估输出的[LLM-as-a-judge](/langsmith/llm-as-judge)评估器不同，代码评估器使用您定义的确定性逻辑。

> [!注意]
>
> 要以编程方式创建出现在 LangSmith UI 中的代码评估器，请参阅 [Manage evaluators with the SDK](/langsmith/manage-evaluators-sdk)。要定义传递给`evaluate()`的代码评估器函数，请参阅[How to define a code evaluator (SDK)](/langsmith/code-evaluator-sdk)。要根据数据集示例中保存的断言对输出进行评分，请参阅[Use assertions](/langsmith/assertions)。

## 步骤 1. 创建评估器

1. 从 [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-code-evaluator-ui) 中的以下页面之一创建评估器：
   * 在 Playground 中或从数据集中：选择 **+ Evaluator** 按钮。
   * 选择 **添加规则**，配置您的规则并选择 **应用评估程序**。
2. 在**从头开始创建**下，选择**代码评估器**。在 Playground 中，选择 **代码评估器** 下的 **自定义代码**。 **配置评估器** 窗格打开。
3. 为您的评估者提供一个清晰的名称，描述其测量的内容（例如“精确匹配”）。

## 步骤 2. 编写评估器代码> [!注意]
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

在 **配置评估器** 窗格中，使用 Python 或 TypeScript 定义评估逻辑。

您的评估器函数必须命名为 `perform_eval` 并且应该：

1. 接受`run`和`example`参数。
2. 通过`run['inputs']`、`run['outputs']`、`example['outputs']` 访问数据。
3. 返回一个字典，其中每个键是指标名称，每个值是该指标的分数。每个键代表您想要返回的一条反馈。例如，`{"correctness": 1, "silliness": 0}` 会在运行中创建两条反馈。> [!注意]
>
> LangSmith passes a dataset example as a second argument when you test the evaluator against a dataset sample and when the evaluator scores an experiment run. Otherwise, it passes only the run.要在 Python 中处理这两种情况，请将函数定义为 `perform_eval(run, example=None)`。在没有高级功能的代码评估器中，仅接受 `run` 的函数会失败并显示 `TypeError: perform_eval() takes 1 positional argument but 2 were given`。

### 函数签名

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
def perform_eval(run, example):
    # Access the data
    inputs = run['inputs']
    outputs = run['outputs']
    reference_outputs = example['outputs']  # Optional: reference/expected outputs

    # Your evaluation logic here
    score = ...

    # Return a dict with your metric name
    return {"metric_name": score}
```

### 示例：精确匹配评估器

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
def perform_eval(run, example):
    """Check if the answer exactly matches the expected answer."""
    actual = run['outputs']['answer']
    expected = example['outputs']['answer']

    is_correct = actual == expected
    return {"exact_match": is_correct}
```

### 示例：基于输入的评估器

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
def perform_eval(run, example):
    """Check if the input text contains toxic language."""
    text = run['inputs'].get('text', '').lower()
    toxic_words = ["idiot", "stupid", "hate", "awful"]

    is_toxic = any(word in text for word in toxic_words)
    return {"is_toxic": is_toxic}
```

## 步骤 3. 保存并测试

1. 保存您的评估器。对于高级代码评估器，保存会启动 [build](/langsmith/advanced-code-evaluators#build-and-test-the-evaluator)。
2. 单击“**测试**”以在示例数据上尝试评估程序。对于高级代码评估器，请先等待构建完成。

## 使用你的代码评估器

创建后，您可以使用代码评估器：

* 从[Playground](/langsmith/prompt-engineering-concepts#playground)运行评估时
* 作为[automatically run evaluations on experiments](/langsmith/bind-evaluator-to-dataset)数据集的一部分

## 相关

* [LLM-as-a-judge evaluator (UI)](/langsmith/llm-as-judge)：使用法学硕士来评估输出
* [Composite evaluators](/langsmith/composite-evaluators-ui)：合并多个评估者分数

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/code-evaluator-ui.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。