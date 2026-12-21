<!-- langchain-docs: Decision models | https://docs.langchain.com/oss/javascript/langchain/decision-models -->

# Decision models

Answer typed questions about text, messages, or structured state with BaseDecisionModel, LangChain's shared decision model interface.

A decision model answers structured questions about text, messages, or other input and returns typed answers instead of generated prose. For example, it can return the probability that a ticket is urgent, pick a team to route to, or score how severe an outage looks.

Use decision models when your code needs to act on those answers directly, without parsing free-form model text. Chat [models](/oss/javascript/langchain/models) generate messages; decision models classify or score input.

[`BaseDecisionModel`](https://reference.langchain.com/javascript/langchain-core/decisions/BaseDecisionModel) is the shared interface in `@langchain/core/decisions`. Provider packages implement it so you can swap classifiers without rewriting question or answer handling.

> [!NOTE]
>
> Decision models require `@langchain/core>=1.4.0`.

For provider setup and model IDs, see [Decision model integrations](/oss/javascript/integrations/decision_models/index).

> [!TIP]
>
> [LangSmith](/langsmith/observability) traces each decision model call so you can inspect the state, questions, and typed answers alongside the rest of the run. Follow the [tracing quickstart](/langsmith/trace-with-langchain) to get set up.

## Basic usage

Construct a provider class that implements [`BaseDecisionModel`](https://reference.langchain.com/javascript/langchain-core/decisions/BaseDecisionModel), then pass `state` and named `questions` together in each `invoke` call. Questions that share state are answered in one request, so you can ask several judgments without a separate call for each. Provider pages cover install and API keys.

> [tab] TypeSafe
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { TypeSafeClassifier } from "@langchain/typesafe";
>
> const classifier = new TypeSafeClassifier();
>
> const response = await classifier.invoke({
>   state:
>     "The deploy failed twice and customers are seeing 500s. Can someone look now?",
>   questions: {
>     urgent: {
>       type: "noul",
>       instructions: "Does this need attention right now?",
>     },
>     team: {
>       type: "choice",
>       instructions: "Which team should pick this up?",
>       criteria: {
>         infra: "Deploys, availability, and on-call incidents.",
>         billing: "Payments, invoices, and subscriptions.",
>       },
>     },
>     severity: {
>       type: "score",
>       instructions: "How severe is the impact?",
>       criteria: ["Cosmetic.", "Degraded for some users.", "Full outage."],
>     },
>   },
> });
>
> console.log(response.nouls.urgent.noul);
> console.log(response.choices.team.choice, response.choices.team.confidence);
> console.log(response.scores.severity.score);
> ```
>
> See [TypeSafe](/oss/javascript/integrations/providers/typesafe) for setup.

> [tab] OpenAI
>
> `OpenAIDecisions` uses the native OpenAI Decisions request shape (`input`, `predicate`, `choices`, `levels`) rather than [`BaseDecisionModel`](https://reference.langchain.com/javascript/langchain-core/decisions/BaseDecisionModel).
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { OpenAIDecisions } from "@langchain/openai";
>
> const decisions = new OpenAIDecisions("gpt-6-luna");
>
> const response = await decisions.invoke({
>   input:
>     "The deploy failed twice and customers are seeing 500s. Can someone look now?",
>   questions: {
>     urgent: {
>       type: "predicate",
>       instructions: "Does this need attention right now?",
>     },
>     team: {
>       type: "choice",
>       instructions: "Which team should pick this up?",
>       choices: {
>         infra: "Deploys, availability, and on-call incidents.",
>         billing: "Payments, invoices, and subscriptions.",
>       },
>     },
>     severity: {
>       type: "score",
>       instructions: "How severe is the impact?",
>       levels: [
>         "Cosmetic",
>         { label: "Degraded", description: "Degraded for some users." },
>         { label: "Outage", description: "Full outage." },
>       ],
>     },
>   },
> });
>
> const { urgent, team, severity } = response.answers;
> if (urgent.type === "predicate") console.log(urgent.probability);
> if (team.type === "choice") console.log(team.choice, team.confidence);
> if (severity.type === "score") console.log(severity.score);
> ```
>
> See [OpenAI Decisions](/oss/javascript/integrations/decision_models/openai) for setup.

> [tab] Google
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { GoogleClassifier } from "@langchain/google";
>
> const classifier = new GoogleClassifier("gemini-decision-1");
>
> const response = await classifier.invoke({
>   state:
>     "The deploy failed twice and customers are seeing 500s. Can someone look now?",
>   questions: {
>     urgent: {
>       type: "noul",
>       instructions: "Does this need attention right now?",
>     },
>     team: {
>       type: "choice",
>       instructions: "Which team should pick this up?",
>       criteria: {
>         infra: "Deploys, availability, and on-call incidents.",
>         billing: "Payments, invoices, and subscriptions.",
>       },
>     },
>     severity: {
>       type: "score",
>       instructions: "How severe is the impact?",
>       criteria: ["Cosmetic.", "Degraded for some users.", "Full outage."],
>     },
>   },
> });
>
> console.log(response.nouls.urgent.noul);
> console.log(response.choices.team.choice, response.choices.team.confidence);
> console.log(response.scores.severity.score);
> ```
>
> See [Google Gemini Decisions](/oss/javascript/integrations/decision_models/google_generative_ai) for setup.

Answers are keyed by the question names you supplied. Access them through type-filtered maps (`nouls`, `choices`, `scores`, and when supported `boxes`) or through `answers`. Use confidence and probability fields in your own thresholds; the interface does not apply a default cutoff.

`state` can be a string, structured JSON, or [LangChain messages](/oss/javascript/langchain/messages). Provider pages document which media types each adapter accepts.

## Question types

`@langchain/core/decisions` defines four question types. Not every provider supports every type; for example, some adapters reject `box`.

* **`noul`**: Binary judgment. Returns the probability that the answer is yes. A value near `0.5` means uncertainty, not a middle severity. Prefer `score` for an ordered spectrum. Some provider APIs label this type **predicate**.
* **`choice`**: Selects one label from a fixed, unordered set. The answer includes the selected label, a probability for each option, and a confidence value. Use it for routing or intent classification.
* **`score`**: Rates state along ordered levels. The returned score is a probability-weighted average of level indices and can fall between levels.
* **`box`**: Locates what the instructions describe in an image in the state. The answer gives box edges as fractions of image height and width.

## Use with agents

To use decision models with decision-driven [middleware](/oss/javascript/langchain/middleware/overview), pass a [`BaseDecisionModel`](https://reference.langchain.com/javascript/langchain-core/decisions/BaseDecisionModel) as `classifier` to decision-driven middleware such as `modelRouterMiddleware` and `autoModeMiddleware`. Provider guides show setup, including [TypeSafe](/oss/javascript/integrations/providers/typesafe#agent-middleware) and [Google Gemini Decisions](/oss/javascript/integrations/decision_models/google_generative_ai#agent-middleware).

> [!NOTE]
>
> `modelRouterMiddleware` and `autoModeMiddleware` require `langchain` 1.6.5 or later.

## Related

> [card] [Decision model integrations](/oss/javascript/integrations/decision_models/index)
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