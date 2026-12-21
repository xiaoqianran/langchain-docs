<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Decision models | https://docs.langchain.com/oss/python/langchain/decision-models -->

# 决策模型

使用 LangChain 的共享决策模型接口 BaseDecisionModel 回答有关文本、消息或结构化状态的键入问题。

决策模型回答有关文本、消息或其他输入的结构化问题，并返回键入的答案而不是生成的散文。例如，它可以返回故障单紧急的概率，选择要路由到的团队，或者对中断的严重程度进行评分。

当您的代码需要直接对这些答案采取行动而不解析自由格式的模型文本时，请使用决策模型。聊天[models](/oss/python/langchain/models)生成消息；决策模型对输入进行分类或评分。

[⟦T4⟧](https://reference.langchain.com/python/langchain-core/decisions/base/BaseDecisionModel)是`langchain_core.decisions`中的共享接口。提供程序包实现了它，因此您可以交换分类器，而无需重写问题或答案处理。

> [!注意]
>
> 决策模型需要`langchain-core>=1.8.0`。

有关提供商设置和模型 ID，请参阅[Decision model integrations](/oss/python/integrations/decision_models/index)。

> [!提示]
>
> [LangSmith](/langsmith/observability) 跟踪每个决策模型调用，以便您可以检查状态、问题和键入的答案以及运行的其余部分。按照[tracing quickstart](/langsmith/trace-with-langchain)进行设置。

## 基本用法构造一个实现 [⟦T7⟧](https://reference.langchain.com/python/langchain-core/decisions/base/BaseDecisionModel) 的提供者类，然后在每个 `invoke` 调用中一起传递 `state` 和命名为 `questions` 。共享状态的问题在一个请求中得到回答，因此您可以提出多个判断，而无需为每个判断单独调用。提供商页面涵盖安装和 API 密钥。

> [选项卡] TypeSafe
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langchain_core.decisions import Choice, Noul, Score
> from langchain_typesafe import TypeSafeClassifier
>
> classifier = TypeSafeClassifier()
>
> response = classifier.invoke(
>     {
>         "state": (
>             "The deploy failed twice and customers are seeing 500s. "
>             "Can someone look now?"
>         ),
>         "questions": {
>             "urgent": Noul(instructions="Does this need attention right now?"),
>             "team": Choice(
>                 instructions="Which team should pick this up?",
>                 criteria={
>                     "infra": "Deploys, availability, and on-call incidents.",
>                     "billing": "Payments, invoices, and subscriptions.",
>                 },
>             ),
>             "severity": Score(
>                 instructions="How severe is the impact?",
>                 criteria=["Cosmetic.", "Degraded for some users.", "Full outage."],
>             ),
>         },
>     }
> )
>
> print(response.nouls["urgent"].noul)
> print(response.choices["team"].choice, response.choices["team"].confidence)
> print(response.scores["severity"].score)
> ```
>
> 设置请参见[TypeSafe](/oss/python/integrations/providers/typesafe)。

> [标签] OpenAI
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langchain_core.decisions import Choice, Noul, Score
> from langchain_openai.decisions import OpenAIClassifier
>
> classifier = OpenAIClassifier(model="gpt-6-luna")
>
> response = classifier.invoke(
>     {
>         "state": (
>             "The deploy failed twice and customers are seeing 500s. "
>             "Can someone look now?"
>         ),
>         "questions": {
>             "urgent": Noul(instructions="Does this need attention right now?"),
>             "team": Choice(
>                 instructions="Which team should pick this up?",
>                 criteria={
>                     "infra": "Deploys, availability, and on-call incidents.",
>                     "billing": "Payments, invoices, and subscriptions.",
>                 },
>             ),
>             "severity": Score(
>                 instructions="How severe is the impact?",
>                 criteria=["Cosmetic.", "Degraded for some users.", "Full outage."],
>             ),
>         },
>     }
> )
>
> print(response.nouls["urgent"].noul)
> print(response.choices["team"].choice, response.choices["team"].confidence)
> print(response.scores["severity"].score)
> ```
>
> 设置请参阅[OpenAIClassifier](/oss/python/integrations/decision_models/openai_classifier)。

> [标签] 谷歌
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langchain_core.decisions import Choice, Noul, Score
> from langchain_google_genai import GoogleGenAIClassifier
>
> classifier = GoogleGenAIClassifier(model="gemini-decision-1")
>
> response = classifier.invoke(
>     {
>         "state": (
>             "The deploy failed twice and customers are seeing 500s. "
>             "Can someone look now?"
>         ),
>         "questions": {
>             "urgent": Noul(instructions="Does this need attention right now?"),
>             "team": Choice(
>                 instructions="Which team should pick this up?",
>                 criteria={
>                     "infra": "Deploys, availability, and on-call incidents.",
>                     "billing": "Payments, invoices, and subscriptions.",
>                 },
>             ),
>             "severity": Score(
>                 instructions="How severe is the impact?",
>                 criteria=["Cosmetic.", "Degraded for some users.", "Full outage."],
>             ),
>         },
>     }
> )
>
> print(response.nouls["urgent"].noul)
> print(response.choices["team"].choice, response.choices["team"].confidence)
> print(response.scores["severity"].score)
> ```
>
> 设置请参见[Google Gemini Decisions](/oss/python/integrations/decision_models/google_generative_ai)。

> [标签] 微软
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import os
>
> from langchain_azure_ai.decisions import AzureAIMicrosoftDecisionsClassifier
> from langchain_core.decisions import Choice, Noul, Score
>
> classifier = AzureAIMicrosoftDecisionsClassifier(
>     project_endpoint=os.environ["AZURE_AI_PROJECT_ENDPOINT"],
>     model="your-microsoft-decision-deployment",
> )
>
> response = classifier.invoke(
>     {
>         "state": (
>             "The deploy failed twice and customers are seeing 500s. "
>             "Can someone look now?"
>         ),
>         "questions": {
>             "urgent": Noul(instructions="Does this need attention right now?"),
>             "team": Choice(
>                 instructions="Which team should pick this up?",
>                 criteria={
>                     "infra": "Deploys, availability, and on-call incidents.",
>                     "billing": "Payments, invoices, and subscriptions.",
>                 },
>             ),
>             "severity": Score(
>                 instructions="How severe is the impact?",
>                 criteria=["Cosmetic.", "Degraded for some users.", "Full outage."],
>             ),
>         },
>     }
> )
>
> print(response.nouls["urgent"].noul)
> print(response.choices["team"].choice, response.choices["team"].confidence)
> print(response.scores["severity"].score)
> ```
>
> 设置请参见[Microsoft Foundry Decisions](/oss/python/integrations/decision_models/azure_ai)。对于 Azure OpenAI 决策部署，请使用该页面上的 `AzureAIOpenAIApiDecisionsClassifier`。

答案由您提供的问题名称键入。通过类型过滤映射（`nouls`、`choices`、`scores`，以及支持时的`boxes`）或通过`answers`访问它们。在您自己的阈值中使用置信度和概率字段；该接口不应用默认截止。

`state` 可以是字符串、结构化 JSON 或 [LangChain messages](/oss/python/langchain/messages)。提供者页面记录了每个适配器接受的媒体类型。

## 问题类型

`langchain_core.decisions`定义了四种问题类型。并非每个提供商都支持每种类型；例如，某些适配器拒绝`Box`。* **`Noul`**：二元判断。返回答案为“是”的概率。接近`0.5`的值意味着不确定性，而不是中等严重性。对于有序光谱，首选`Score`。一些提供程序 API 将此类型标记为 **谓词**。
* **`Choice`**：从固定的、无序的集合中选择一个标签。答案包括所选标签、每个选项的概率以及置信度值。将其用于路由或意图分类。
* **`Score`**：费率按有序级别排列。返回的分数是级别指数的概率加权平均值，并且可以落在级别之间。
* **`Box`**：定位状态中图像中的说明所描述的内容。答案给出了框边缘作为图像高度和宽度的分数。

## 与代理一起使用

要使用具有决策驱动 [middleware](/oss/python/langchain/middleware/overview) 的决策模型，请将 [⟦T26⟧](https://reference.langchain.com/python/langchain-core/decisions/base/BaseDecisionModel) 作为 `classifier` 传递给：

* [Model router](/oss/python/langchain/middleware/built-in#model-router)：选择处理每个代理运行的聊天模型。
* [Auto mode](/oss/python/langchain/middleware/built-in#auto-mode)：阻止决策模型判断有风险的列出工具调用。

## 相关

> [卡][Decision model integrations](/oss/python/integrations/decision_models/index)
>
> 浏览提供程序适配器、安装软件包并配置 API 密钥。

> [卡][LLM Gateway](/langsmith/llm-gateway-decision-models)
>
> 使用工作空间秘密通过 LangSmith 调用 TypeSafe 和 OpenAI 决策模型。> [卡][Decision model evaluators](/langsmith/online-evaluations-decision-models)
>
> 判断运行或线程并记录每个键入的答案作为反馈。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langchain/decision-models.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。