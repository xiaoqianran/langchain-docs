<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Set up trajectory model online evaluators | https://docs.langchain.com/langsmith/online-evaluations-trajectory-model -->

# 设置轨迹模型在线评估器

使用 raven-1 评估 LangSmith 中的代理轨迹，raven-1 是一种轨迹模型，可通过轨迹引用的证据回答键入的问题。

轨迹模型评估器对您的代理在对话中所采取的路径进行评分。它使用LangChain的轨迹模型**raven-1**作为判断者，并将每个答案记录为线程上的反馈，并引用轨迹中的证据。在 LangSmith UI 中，您可以通过选择 **Developed by LangChain** 下的 **Evidence** 卡来添加一张。

使用轨迹模型评估器大规模评估长智能体轨迹。 [LLM judges](/langsmith/online-evaluations-llm-as-judge) 穿越许多长轨迹可能会很昂贵。 [Decision models](/langsmith/online-evaluations-decision-models) 价格低廉，但它们的上下文窗口较小，无法适应长轨迹，并且不返回证据。 raven-1 读取整个轨迹，保留对您的问题重要的段落，并可以为每个答案引用轨迹中的证据。其低成本使得评估每个轨迹而不是样本变得更加实用。

> [!提示]
>
> [Try raven-1 without a LangSmith account on OpenRouter →](/langsmith/trajectory-model-openrouter)
>
> [Try raven-1 without a LangSmith account on Vercel AI Gateway →](/langsmith/trajectory-model-vercel)> [!注意]
>
> 轨迹模型评估器位于 **[beta](/langsmith/release-stages)**。 raven-1 在 2027 年 1 月 1 日 00:00 UTC 之前免费。从 2027 年 1 月 1 日 00:00 UTC 到 2027 年 2 月 1 日 00:00 UTC，raven-1 按请求费用和输入代币费用均享受 25% 的折扣。有关LangSmith基本费率，请参阅[LangSmith pricing](https://www.langchain.com/pricing)。

> [!注意]
>
> 在线评估器默认延长跟踪保留时间。当代理环境使用基本保留时，您可以[opt out for an individual evaluator](/langsmith/evaluators#manage-evaluator-trace-retention)。其他行动仍然可以延伸这些痕迹。如果[extended retention is disabled for the organization or the workspace](/langsmith/data-purging-compliance#disable-extended-trace-retention)，则无论保存的环境默认值如何，评估都会继续，无需新的保留升级。

## 轨迹模型

轨迹模型回答有关代理的 [trajectory](/langsmith/observability-concepts#trajectories) 的问题，它是线程中用户消息、模型响应、工具调用和工具结果的有序列表。给定轨迹和您定义的问题，raven-1 会返回每个问题的键入答案，并引用轨迹中的证据。与 [decision model](/langsmith/online-evaluations-decision-models#decision-models) 一样，它返回键入的答案而不是生成的文本。 raven-1 接受最多 500 万个标记的轨迹以及与您的问题最相关的段落的答案。 raven-1 仅基于具有适当许可证的开放权重模型构建。轨迹模型评估器将轨迹作为其输入。您在 LangSmith UI 中添加或使用 API 或 SDK 创建的评估器会接收 [LangSmith trajectory format](/langsmith/trajectory-model-llm-gateway#langsmith-trajectory-format) 中的轨迹，因此您无需转换轨迹。任何在 [Trajectory view](/langsmith/trajectory-view-integrations) 中渲染的线程都可以工作。

要自行将轨迹发送到 raven-1，请遵循网关指南：[OpenRouter](/langsmith/trajectory-model-openrouter)、[Vercel AI Gateway](/langsmith/trajectory-model-vercel) 或 [LangSmith LLM Gateway](/langsmith/trajectory-model-llm-gateway)。直接调用还接受 OpenAI 聊天完成、OpenAI 响应、Anthropic 消息和 ATIF 轨迹。

轨迹模型评估器与决策模型评估器在以下方面有所不同：

* **输入**：raven-1直接读取线程的轨迹。您无需编写提示或将变量映射到状态中。
* **证据**：每个答案都可以包含从轨迹中引用的证据。参见[View evidence for feedback](#view-evidence-for-feedback)。
* **设置**：LangSmith 托管 raven-1，因此您不需要 API 密钥。
* **来源**：评估器仅在线程上运行，而不是在单独的运行或数据集上运行。

## 开始之前

轨迹模型评估器有以下要求：* **计划**：付费 LangSmith [plan](/langsmith/pricing-plans)，包括带有 [payment method on file](/langsmith/billing#developer-plan%3A-set-up-billing-on-your-personal-organization) 的开发者计划。免费计划不包括 raven-1。
* **部署**：[LangSmith Cloud](/langsmith/cloud) 在 GCP US、GCP EU、GCP APAC 或 AWS US 区域，其中跟踪信息在 SmithDB 中存储和查询。 raven-1 在 LangSmith 的托管 LLM 网关上运行，因此它在 [BYOC](/langsmith/byoc) 或 [self-hosted](/langsmith/self-hosted) 安装上不可用。
* **组织访问**：仅当您的组织有权访问 raven-1 beta 时，才会出现 **证据** 卡。如果该卡出现，但轨迹评估器在您的工作区中不可用，则该卡被禁用。
* **组织设置**：[organization admin](/langsmith/rbac#organization-admin)必须[turn on raven-1](#turn-on-raven-1)才能选择**证据**卡。
* **线程和轨迹**：您的代理的轨迹必须分组到 [threads](/langsmith/threads) 中并在 [Trajectory view](/langsmith/trajectory-view-integrations) 中渲染为轨迹。大多数 LangSmith 集成都会为您设置所需的元数据。

### 打开 raven-1raven-1 由 LangChain 及其 [subprocessors](https://trust.langchain.com/subprocessors) 在美国托管。发送到 raven-1 的数据（包括跟踪数据）在美国进行处理。 raven-1 符合零数据保留 (ZDR) 标准。运行 raven-1 的基础设施不存储其处理的轨迹、问题或答案。 LangSmith 将生成的反馈存储在您的工作区中，并将证据保存为对跟踪的引用，而不是引用文本的副本。有关数据处理和控制的详细信息，请参阅[raven-1 security](/langsmith/online-evaluations-trajectory-model-security)。

要将 raven-1 作为 [organization admin](/langsmith/rbac#organization-admin) 打开：

1. 在[LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-online-evaluations-trajectory-model)中，进入**设置** > **AI功能**。
2. 选择 **raven-1** 并打开 **raven-1** 开关以接受条款。

此设置适用于组织中的每个人。关闭它会暂停证据评估器并保留其配置。暂停的评估者会跳过线程并且不附加任何反馈。

## 添加轨迹模型在线评估器

要将证据评估器添加到代理环境：1. 在[LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-online-evaluations-trajectory-model)中，选择您的代理，转到**跟踪**，然后选择环境。
2. 单击**在线评估器**选项卡。
3. 单击**+ 评估器** 打开**配置评估器** 面板。
4. 在 **Developed by LangChain** 下，选择 **Evidence**，然后命名您的评估者。
5. 在 **反馈配置** 下，编辑起始问题或添加您自己的问题。 raven-1 支持每个评估者最多 10 个问题，每个 **Choice** 问题最多 16 个选项。默认情况下，**Noul** 问题`satisfaction` 询问“用户满意吗？”每个问题的名称都会成为反馈键。请参阅 [Question types](/langsmith/online-evaluations-decision-models#question-types) 的 **Noul**、**Choice** 和 **Score**。
6. （可选）应用过滤器或设置采样率。过滤器和采样的工作方式与 [multi-turn evaluators that read trajectories](/langsmith/online-evaluations-multi-turn#settings-and-constraints) 相同。不支持对现有轨迹进行回填。
7. 要保存评估器，请单击“**创建**”或“**保存**”。

一旦合格的线程空闲，评估器就会对其进行采样。仅从过去 7 天计数运行，单次执行最多处理 500 个匹配线程。相同的[limits](/langsmith/online-evaluations-multi-turn#limits)适用于其他线程级求值器。 LangSmith 将每个答案转换为反馈，如[Map answers to feedback keys](/langsmith/online-evaluations-decision-models#map-answers-to-feedback-keys) 中所述。在 **Evaluators** 页面上，评估器的类型是 **Trajectory**。您还可以创建轨迹模型评估器[with the API or SDKs](#create-the-evaluator-with-the-api-or-sdks)。

## 使用 API 或 SDK 创建评估器

要创建轨迹模型评估器并在一个请求中将其附加到代理环境，请将 `POST` 请求发送到 `/api/v1/runs/rules/trajectory-models` 端点。 LangSmith 将 raven-1 设置为模型并评估每个线程的轨迹。除了评估者的姓名和代理环境之外，该请求只需要提出问题。您不需要设置提供程序、模型或提示。 `questions`对象中的每个键（例如以下示例中的`satisfaction`）都成为反馈键。

请求失败并显示 `403`，直到组织管理员 [turns on raven-1](#turn-on-raven-1)。

以下请求在代理环境上创建轨迹模型评估器。将 `LANGSMITH_API_KEY` 设置为您的 LangSmith API 密钥，将 `LANGSMITH_WORKSPACE_ID` 设置为包含代理环境的工作区的 ID，并将 `<your-session-id>` 替换为代理环境的 `tracer_session_id`。要查找代理环境的 `tracer_session_id`，请参阅 [Resolve an agent environment](/langsmith/resolve-an-agent)。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X POST 'https://api.smith.langchain.com/api/v1/runs/rules/trajectory-models' \
  -H 'Content-Type: application/json' \
  -H "X-API-Key: $LANGSMITH_API_KEY" \
  -H "X-Tenant-Id: $LANGSMITH_WORKSPACE_ID" \
  -d '{
    "display_name": "user-satisfaction",
    "session_id": "<your-session-id>",
    "questions": {
      "satisfaction": {
        "type": "noul",
        "instructions": "Is the user satisfied?"
      }
    }
  }'
```

请求正文接受以下字段：* **`display_name`**：评估者姓名。必需的。
* **`session_id`**：要评估其线程的代理环境的 `tracer_session_id`。必需的。
* **`questions`**：必填。最多 10 个问题，由反馈键键入。每个问题采用与 [decision model question](/langsmith/decision-model-evaluator#create-the-evaluator-with-the-api) 相同的字段：`type`、`instructions`、`yes` 和 `no`、`options` 或 `levels`，具体取决于类型。一个`choice`问题最多需要16个`options`。如果请求超过 10 个问题或一个问题包含超过 16 个选项，则请求会失败并显示 `422`。每个问题的说明和答案选项总计最多可达 500 个标记。创建请求不会检查此限制，因此超出此限制的评估器在运行时会失败并显示 `422`。
* **`sampling_rate`**：要评估的线程分数，从 0 到 1。默认为 1。
* **`filter`**：限制评估运行与其匹配的线程的过滤器。轨迹评估器接受[Settings and constraints](/langsmith/online-evaluations-multi-turn#settings-and-constraints)中描述的字段。有关过滤器语法，请参阅[Query syntax](/langsmith/filter-traces#query-syntax)。

LangSmith SDK 与 Python 中的 `evaluators.create_trajectory_model()` 和 TypeScript 中的 `evaluators.createTrajectoryModel()` 调用相同的端点。它们采用与请求正文相同的字段。

> [!注意]
>
> 在 Python 中，`evaluators.create_trajectory_model()` 需要 `langsmith>=0.17.0`，在 TypeScript 中，`evaluators.createTrajectoryModel()` 需要 `langsmith>=0.15.0`。

有关完整架构，请参阅 API 参考中的[Create trajectory model rule](/langsmith/smith-api/run/create-trajectory-model-rule)。## 查看反馈证据

证据可以让你在不阅读整个轨迹的情况下检查评估者给出答案的原因。 LangSmith只附上模型最有信心的段落，所以有些反馈没有证据。

要查看反馈键的证据：

1. 打开评估者评分的线程，然后选择 **轨迹** 选项卡。
2. 单击评估者的反馈以打开其详细信息。
3. 在反馈详情中，点击“**显示证据**”。

   该视图突出显示了每个段落。顶部的工具栏显示反馈键和您所在的段落，例如 **证据 1 of 3**。
4. 使用工具栏中的向上和向下箭头在段落之间移动。要停止逐步浏览证据，请关闭工具栏。

## 另请参阅* [Set up multi-turn online evaluators](/langsmith/online-evaluations-multi-turn)：以LLM作为评委来评估线程。
* [Set up decision model online evaluators](/langsmith/online-evaluations-decision-models)：使用决策模型评估运行或线程。
* [Use raven-1 on OpenRouter](/langsmith/trajectory-model-openrouter)：使用 OpenRouter API 密钥调用 raven-1，无需 LangSmith 帐户。
* [Use raven-1 on Vercel AI Gateway](/langsmith/trajectory-model-vercel)：使用 Vercel API 密钥调用 raven-1，无需 LangSmith 帐户。
* [Use raven-1 on LLM Gateway](/langsmith/trajectory-model-llm-gateway)：使用您的 LangSmith API 密钥调用 raven-1，以及它接受的轨迹格式。
* [raven-1 security](/langsmith/online-evaluations-trajectory-model-security)：raven-1 存储什么、在哪里处理数据以及如何关闭它。
* [Trajectory view integrations](/langsmith/trajectory-view-integrations)：痕迹呈现为轨迹的框架和 SDK。
* [Decision models in the LLM Gateway](/langsmith/llm-gateway-decision-models)：从您自己的应用程序通过LLM网关调用决策模型。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/online-evaluations-trajectory-model.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。