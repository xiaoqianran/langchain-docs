<!-- langchain-docs: Decision models | https://docs.langchain.com/oss/python/langchain/decision-models -->

# Decision models

Answer typed questions about text, messages, or structured state with BaseDecisionModel, LangChain's shared decision model interface.

A decision model answers structured questions about text, messages, or other input and returns typed answers instead of generated prose. For example, it can return the probability that a ticket is urgent, pick a team to route to, or score how severe an outage looks.

Use decision models when your code needs to act on those answers directly, without parsing free-form model text. Chat [models](/oss/python/langchain/models) generate messages; decision models classify or score input.

[`BaseDecisionModel`](https://reference.langchain.com/python/langchain-core/decisions/base/BaseDecisionModel) is the shared interface in `langchain_core.decisions`. Provider packages implement it so you can swap classifiers without rewriting question or answer handling.

> [!NOTE]
>
> Decision models require `langchain-core>=1.8.0`.

For provider setup and model IDs, see [Decision model integrations](/oss/python/integrations/decision_models/index).

> [!TIP]
>
> [LangSmith](/langsmith/observability) traces each decision model call so you can inspect the state, questions, and typed answers alongside the rest of the run. Follow the [tracing quickstart](/langsmith/trace-with-langchain) to get set up.

## Basic usage

Construct a provider class that implements [`BaseDecisionModel`](https://reference.langchain.com/python/langchain-core/decisions/base/BaseDecisionModel), then pass `state` and named `questions` together in each `invoke` call. Questions that share state are answered in one request, so you can ask several judgments without a separate call for each. Provider pages cover install and API keys.

> [tab] TypeSafe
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
> See [TypeSafe](/oss/python/integrations/providers/typesafe) for setup.

> [tab] OpenAI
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
> See [OpenAIClassifier](/oss/python/integrations/decision_models/openai_classifier) for setup.

> [tab] Google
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
> See [Google Gemini Decisions](/oss/python/integrations/decision_models/google_generative_ai) for setup.

> [tab] Microsoft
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
> See [Microsoft Foundry Decisions](/oss/python/integrations/decision_models/azure_ai) for setup. For Azure OpenAI Decisions deployments, use `AzureAIOpenAIApiDecisionsClassifier` on that page.

Answers are keyed by the question names you supplied. Access them through type-filtered maps (`nouls`, `choices`, `scores`, and when supported `boxes`) or through `answers`. Use confidence and probability fields in your own thresholds; the interface does not apply a default cutoff.

`state` can be a string, structured JSON, or [LangChain messages](/oss/python/langchain/messages). Provider pages document which media types each adapter accepts.

## Question types

`langchain_core.decisions` defines four question types. Not every provider supports every type; for example, some adapters reject `Box`.

* **`Noul`**: Binary judgment. Returns the probability that the answer is yes. A value near `0.5` means uncertainty, not a middle severity. Prefer `Score` for an ordered spectrum. Some provider APIs label this type **predicate**.
* **`Choice`**: Selects one label from a fixed, unordered set. The answer includes the selected label, a probability for each option, and a confidence value. Use it for routing or intent classification.
* **`Score`**: Rates state along ordered levels. The returned score is a probability-weighted average of level indices and can fall between levels.
* **`Box`**: Locates what the instructions describe in an image in the state. The answer gives box edges as fractions of image height and width.

## Use with agents

To use decision models with decision-driven [middleware](/oss/python/langchain/middleware/overview), pass a [`BaseDecisionModel`](https://reference.langchain.com/python/langchain-core/decisions/base/BaseDecisionModel) as `classifier` to:

* [Model router](/oss/python/langchain/middleware/built-in#model-router): Selects which chat model handles each agent run.
* [Auto mode](/oss/python/langchain/middleware/built-in#auto-mode): Blocks listed tool calls that the decision model judges risky.

## Related

> [card] [Decision model integrations](/oss/python/integrations/decision_models/index)
>
> Browse provider adapters, install packages, and configure API keys.

> [card] [LLM Gateway](/langsmith/llm-gateway-decision-models)
>
> Call TypeSafe and OpenAI decision models through LangSmith with workspace secrets.

> [card] [Decision model evaluators](/langsmith/online-evaluations-decision-models)
>
> Judge runs or threads and record each typed answer as feedback.

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langchain/decision-models.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).