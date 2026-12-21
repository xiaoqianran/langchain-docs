<!-- langchain-docs: Decision model integrations | https://docs.langchain.com/oss/python/integrations/decision_models/index -->

# Decision model integrations

Integrate with decision models using LangChain Python.

[Decision models](/oss/python/langchain/decision-models) answer typed questions about text, messages, or structured state. Most provider packages implement LangChain's [`BaseDecisionModel`](https://reference.langchain.com/python/langchain-core/decisions/base/BaseDecisionModel) interface so you can swap classifiers without rewriting application code. `OpenAIDecisions` is the exception: it uses the native OpenAI Decisions request shape instead.

Integration components
Arrows show a typical retrieval flow. The highlighted component is the one this page covers.

### Typical retrieval flow

### Agent capabilities

### Execution and state

## All decision models

| Provider | Package | Integration | Description |
| - | - | - | - |
| [TypeSafe](/oss/python/integrations/providers/typesafe) | `langchain-typesafe` | [`TypeSafeClassifier`](/oss/python/integrations/providers/typesafe) | System One decision models with calibrated probabilities. |
| [OpenAI](/oss/python/integrations/providers/openai) | `langchain-openai` | [`OpenAIClassifier`](/oss/python/integrations/decision_models/openai_classifier) | OpenAI Decisions API through the shared `BaseDecisionModel` interface. |
| [OpenAI](/oss/python/integrations/providers/openai) | `langchain-openai` | [`OpenAIDecisions`](/oss/python/integrations/decision_models/openai) | Native OpenAI Decisions API request and response format; does not implement `BaseDecisionModel`. |
| [Google](/oss/python/integrations/providers/google) | `langchain-google-genai` | [`GoogleGenAIClassifier`](/oss/python/integrations/decision_models/google_generative_ai) | Gemini Decisions API for routing, classification, and review. |
| [Microsoft](/oss/python/integrations/providers/microsoft) | `langchain-azure-ai` | [Microsoft Foundry Decisions](/oss/python/integrations/decision_models/azure_ai) | Microsoft Decision models and Azure OpenAI Decisions adapters. |

> [!NOTE]
>
> To contribute a decision model, see [Implement a decision model integration](/oss/python/contributing/implement-langchain#decision-models).

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/decision_models/index.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).