<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Manage datasets | https://docs.langchain.com/langsmith/manage-datasets -->

# 管理数据集

LangSmith 提供用于管理和使用 [*datasets*](/langsmith/evaluation-concepts#datasets) 的工具。本页描述了数据集操作，包括：

* [Versioning datasets](#version-a-dataset) 跟踪随时间的变化。
* 用于评估的[Filtering](#evaluate-on-a-filtered-view-of-a-dataset)和[splitting](#evaluate-on-a-dataset-split)数据集。
* [Sharing datasets](#share-a-dataset) 公开。
* [Exporting datasets](#export-a-dataset) 多种格式。

您还将学习如何从 [experiments](/langsmith/evaluation-concepts#experiment) [export filtered traces](#export-filtered-traces-from-experiment-to-dataset) 返回数据集以进行进一步分析和迭代。

> [!提示]
>
> [LangSmith Engine](/langsmith/engine-recommendations#add-offline-examples) 可以根据您的生产轨迹自动生成真实数据集示例。

> [!提示]
>
> [⟦T10⟧](https://github.com/langchain-ai/langchain-skills/tree/main/skills/langchain-agent-experiments) 技能可帮助您的编码代理构建和维护评估数据集。要安装它，请参阅[LangSmith skills](/langsmith/skills)。

## 数据集版本

在LangSmith中，数据集是版本化的。这意味着每次在数据集中添加、更新或删除示例时，都会创建数据集的新版本。

### 创建数据集的新版本

每当您在数据集中添加、更新或删除示例时，都会创建数据集的新[version](/langsmith/evaluation-concepts#dataset-organization)。这使您可以跟踪数据集随时间的变化并了解数据集的演变情况。默认情况下，版本由更改的时间戳定义。当您在 **示例** 选项卡中单击数据集的特定版本（按时间戳）时，您将找到数据集在该时间点的状态。

![Version Datasets](https://mintcdn.com/langchain-5e9cc07a/1RIJxfRpkszanJLL/langsmith/images/version-dataset.png?fit=max\&auto=format\&n=1RIJxfRpkszanJLL\&q=85\&s=da312a60576f449797be71e24229ea31)

请注意，当查看数据集的过去版本时，示例是只读的。您还将看到此版本的数据集和最新版本的数据集之间的操作。

> [!注意]
>
> 默认情况下，数据集的最新版本显示在 **Examples** 选项卡中，所有版本的实验都显示在 **Tests** 选项卡中。

在**测试**选项卡中，您将找到在不同版本的数据集上运行的测试结果。

![Version Datasets](https://mintcdn.com/langchain-5e9cc07a/1RIJxfRpkszanJLL/langsmith/images/version-dataset-tests.png?fit=max\&auto=format\&n=1RIJxfRpkszanJLL\&q=85\&s=42c5ac800ef7282fa65013f6de02e45a)

### 标记版本

您还可以标记数据集的版本，为它们提供更易于理解的名称，这对于标记数据集历史中的重要里程碑非常有用。

例如，您可以将数据集的一个版本标记为“prod”，并使用它针对您的 LLM 管道运行测试。

您可以通过单击 **示例** 选项卡中的 **+ 标记此版本**，在 UI 中标记数据集的版本。

![Tagging Datasets](https://mintcdn.com/langchain-5e9cc07a/ImHGLQW1HnQYwnJV/langsmith/images/tag-this-version.png?fit=max\&auto=format\&n=ImHGLQW1HnQYwnJV\&q=85\&s=c3f7a97c92eb645f7b0888f4e35ffd48)您还可以使用 SDK 标记数据集的版本。以下是如何使用 [Python SDK](https://reference.langchain.com/python/langsmith) 标记数据集版本的示例：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith import Client
from datetime import datetime

client = Client()
initial_time = datetime(2024, 1, 1, 0, 0, 0) # The timestamp of the version you want to tag

# You can tag a specific dataset version with a semantic name, like "prod"
client.update_dataset_tag(
    dataset_name=toxic_dataset_name, as_of=initial_time, tag="prod"
)
```

要对数据集的特定标记版本运行评估，请参阅[Evaluate on a specific dataset version section](#evaluate-on-a-specific-dataset-version)。

## 对特定数据集版本进行评估

> [!提示]
>
> 在阅读本节之前，您可能会发现参考以下内容会有所帮助：
>
> * [Version a dataset](#version-a-dataset)。
> * [Fetching examples](/langsmith/manage-datasets-programmatically#fetch-examples)。

### 使用`list_examples`

您可以使用 `evaluate` / `aevaluate` 传递可迭代的示例来对数据集的特定版本进行评估。使用 `list_examples` / `listExamples` 使用 `as_of` / `asOf` 从特定版本标记中获取示例，并将其传递到 `data` 参数中。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith import Client

ls_client = Client()

# Assumes actual outputs have a 'class' key.
# Assumes example outputs have a 'label' key.
def correct(outputs: dict, reference_outputs: dict) -> bool:
  return outputs["class"] == reference_outputs["label"]

results = ls_client.evaluate(
    lambda inputs: {"class": "Not toxic"},
    # Pass in filtered data here:
    data=ls_client.list_examples(
      dataset_name="Toxic Queries",
      as_of="latest",  # specify version here
    ),
    evaluators=[correct],
)
```

```typescript TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { evaluate } from "langsmith/evaluation";

await evaluate((inputs) => labelText(inputs["input"]), {
  data: langsmith.listExamples({
    datasetName: datasetName,
    asOf: "latest",
  }),
  evaluators: [correctLabel],
});
```

```java Java theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import com.langchain.smith.models.examples.ExampleListParams;

ExampleListParams listParams = ExampleListParams.builder()
    .datasetId(datasetId)
    .asOf("latest")
var examples = client.examples().list(listParams);
```

在 [Create and manage datasets programmatically](/langsmith/manage-datasets-programmatically#fetch-datasets) 页面上了解有关如何获取数据集视图的更多信息。

## 对数据集的分割/过滤视图进行评估

> [!提示]
>
> 在阅读本节之前，您可能会发现参考以下内容会有所帮助：
>
> * [Fetching examples](/langsmith/manage-datasets-programmatically#fetch-examples)。
> * [Creating and managing dataset splits](/langsmith/manage-datasets-in-application#create-and-manage-dataset-splits)。

### 评估数据集的过滤视图

您可以使用 `list_examples` / `listExamples` 方法对数据集中的 [fetch](/langsmith/manage-datasets-programmatically#fetch-examples) 示例子集进行评估。

一种常见的工作流程是获取具有特定元数据键值对的示例。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith import evaluate

results = evaluate(
    lambda inputs: label_text(inputs["text"]),
    data=client.list_examples(dataset_name=dataset_name, metadata={"desired_key": "desired_value"}),
    evaluators=[correct_label],
    experiment_prefix="Toxic Queries",
)
```

```typescript TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { evaluate } from "langsmith/evaluation";

await evaluate((inputs) => labelText(inputs["input"]), {
  data: langsmith.listExamples({
    datasetName: datasetName,
    metadata: {"desired_key": "desired_value"},
  }),
  evaluators: [correctLabel],
  experimentPrefix: "Toxic Queries",
});
```

```java Java theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import com.langchain.smith.models.examples.ExampleListParams;

ExampleListParams listParams = ExampleListParams.builder()
    .datasetId(datasetId)
    .metadata("{\"desired_key\":\"desired_value\"}")
    .build();
var examples = client.examples().list(listParams);
```更多过滤功能可以参考这个[how-to guide](/langsmith/manage-datasets-programmatically#list-examples-by-structured-filter)。

### 评估数据集分割

您可以使用 `list_examples` / `listExamples` 方法对数据集的一个或多个 [splits](/langsmith/evaluation-concepts#dataset-organization) 进行评估。 `splits` 参数获取您想要评估的分割列表。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith import evaluate

results = evaluate(
    lambda inputs: label_text(inputs["text"]),
    data=client.list_examples(dataset_name=dataset_name, splits=["test", "training"]),
    evaluators=[correct_label],
    experiment_prefix="Toxic Queries",
)
```

```typescript TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { evaluate } from "langsmith/evaluation";

await evaluate((inputs) => labelText(inputs["input"]), {
  data: langsmith.listExamples({
    datasetName: datasetName,
    splits: ["test", "training"],
  }),
  evaluators: [correctLabel],
  experimentPrefix: "Toxic Queries",
});
```

```java Java theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import com.langchain.smith.models.examples.ExampleListParams;
import java.util.Arrays;
import java.util.List;

List<String> splits = Arrays.asList("test", "training");

ExampleListParams listParams = ExampleListParams.builder()
    .datasetId(datasetId)
    .splits(splits)
    .build();
var examples = client.examples().list(listParams);
```

有关获取数据集视图的更多详细信息，请参阅[fetching datasets](/langsmith/manage-datasets-programmatically#fetch-datasets)上的指南。

## 共享数据集

### 公开分享数据集

> [!警告]
>
> 公开共享数据集将使任何有链接的人都可以访问**数据集示例、实验和相关运行以及对此数据集的反馈**，即使他们没有 LangSmith 帐户。确保您没有共享敏感信息。
>
> 此功能仅在LangSmith云托管版本中可用。

从 **数据集和实验** 选项卡中，选择一个数据集，单击 **⋮**（页面右上角），然后单击 **共享数据集**。这将打开一个对话框，您可以在其中复制数据集的链接。

![Share Dataset](https://mintcdn.com/langchain-5e9cc07a/ImHGLQW1HnQYwnJV/langsmith/images/share-dataset.gif?s=3788767dadf1c265968fe61d96bacc2d)

### 取消共享数据集

1. 单击任何公开共享数据集右上角的“**公共**”，然后单击对话框中的“**取消共享**”，以单击“**取消共享**”。 ![Unshare Dataset](https://mintcdn.com/langchain-5e9cc07a/1RIJxfRpkszanJLL/langsmith/images/unshare-dataset.png?fit=max\&auto=format\&n=1RIJxfRpkszanJLL\&q=85\&s=98e1807ba9f9a510f56a435b7f81287c)2. 通过单击 **设置** -> **共享 URL** 或 [this link](https://smith.langchain.com/settings/shared)，导航到组织的公开共享数据集列表，然后单击要取消共享的数据集旁边的 **取消共享**。

![Unshare Trace List](https://mintcdn.com/langchain-5e9cc07a/1RIJxfRpkszanJLL/langsmith/images/unshare-trace-list.png?fit=max\&auto=format\&n=1RIJxfRpkszanJLL\&q=85\&s=8a7762947b85af17b36f2c71857badf7)

## 导出数据集

您可以从 LangSmith UI 将 LangSmith 数据集导出为 CSV、JSONL 或 [OpenAI's fine tuning format](https://platform.openai.com/docs/guides/fine-tuning#example-format)。要在轨迹数据集上微调模型而不导出它，请使用 [Smithtune](/langsmith/smithtune)。

从 **数据集和实验** 选项卡中，选择一个数据集，单击 **⋮**（页面右上角），然后单击 **下载数据集**。

![Export Dataset Button](https://mintcdn.com/langchain-5e9cc07a/0B2PFrFBMRWNccee/langsmith/images/export-dataset-button.gif?s=e71b7c55d70528df0a8985b8884f7597)

## 将过滤后的痕迹从实验导出到数据集

在 LangSmith 中运行 [offline evaluation](/langsmith/evaluation-concepts#offline-evaluations) 后，您可能希望将满足某些评估标准的 [traces](/langsmith/observability-concepts#traces) 导出到数据集。

### 查看实验痕迹

![Export filtered traces](https://mintcdn.com/langchain-5e9cc07a/0B2PFrFBMRWNccee/langsmith/images/export-filtered-trace-to-dataset.png?fit=max\&auto=format\&n=0B2PFrFBMRWNccee\&q=85\&s=d05263ae403f7f04e8a00ab956313c01)

为此，首先单击实验名称旁边的箭头。这将引导您进入包含实验生成的痕迹的项目。

![Export filtered traces](https://mintcdn.com/langchain-5e9cc07a/0B2PFrFBMRWNccee/langsmith/images/experiment-tracing-project.png?fit=max\&auto=format\&n=0B2PFrFBMRWNccee\&q=85\&s=6ef0c958b5af1f2fe113b8717e698584)

从那里，您可以根据您的评估标准过滤痕迹。在此示例中，我们将过滤准确度得分大于 0.5 的所有跟踪。

![Export filtered traces](https://mintcdn.com/langchain-5e9cc07a/0B2PFrFBMRWNccee/langsmith/images/filtered-traces-from-experiment.png?fit=max\&auto=format\&n=0B2PFrFBMRWNccee\&q=85\&s=0a0edc120c230511d10285f80248dab0)

在项目上应用过滤器后，我们可以多选运行以添加到数据集，然后单击“**添加到数据集**”。

![Export filtered traces](https://mintcdn.com/langchain-5e9cc07a/Xbr8HuVd9jPi6qTU/langsmith/images/add-filtered-traces-to-dataset.png?fit=max\&auto=format\&n=Xbr8HuVd9jPi6qTU\&q=85\&s=d2488fe04acef624c3528ad01c5bedaa)

***[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/manage-datasets.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。