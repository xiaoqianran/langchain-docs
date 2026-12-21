<!-- langchain-docs: Decision model integrations | https://docs.langchain.com/oss/javascript/integrations/decision_models/index -->

# Decision model integrations

Integrate with decision models using LangChain JavaScript.

[Decision models](/oss/javascript/langchain/decision-models) answer typed questions about text, messages, or structured state. Most provider packages implement LangChain's [`BaseDecisionModel`](https://reference.langchain.com/javascript/langchain-core/decisions/BaseDecisionModel) interface so you can swap classifiers without rewriting application code. `OpenAIDecisions` is the exception: it uses the native OpenAI Decisions request shape as a `Runnable` instead.

## All decision models

| Provider | Package | Integration | Description |
| - | - | - | - |
| [TypeSafe](/oss/javascript/integrations/providers/typesafe) | `@langchain/typesafe` | [`TypeSafeClassifier`](/oss/javascript/integrations/providers/typesafe) | System One decision models with calibrated probabilities. |
| [OpenAI](/oss/javascript/integrations/providers/openai) | `@langchain/openai` | [`OpenAIDecisions`](/oss/javascript/integrations/decision_models/openai) | Native OpenAI Decisions API request and response format; does not implement `BaseDecisionModel`. |
| [Google](/oss/javascript/integrations/providers/google) | `@langchain/google` | [`GoogleClassifier`](/oss/javascript/integrations/decision_models/google_generative_ai) | Gemini Decisions API for routing, classification, and review. |

> [!NOTE]
>
> To contribute a decision model, see [Implement a decision model integration](/oss/javascript/contributing/implement-langchain#decision-models).

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/decision_models/index.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).