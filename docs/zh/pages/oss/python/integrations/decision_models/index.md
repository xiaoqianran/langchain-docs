<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Decision model integrations | https://docs.langchain.com/oss/python/integrations/decision_models/index -->

# 决策模型集成

使用 LangChain Python 与决策模型集成。

[Decision models](/oss/python/langchain/decision-models) 回答有关文本、消息或结构化状态的键入问题。大多数提供程序包都实现了 LangChain 的 [⟦T0⟧](https://reference.langchain.com/python/langchain-core/decisions/base/BaseDecisionModel) 接口，因此您可以交换分类器而无需​​重写应用程序代码。 `OpenAIDecisions` 是例外：它使用本机 OpenAI 决策请求形状。

集成组件
箭头显示了典型的检索流程。突出显示的组件是本页所涵盖的组件。

### 典型检索流程

### 代理能力

### 执行和状态

## 所有决策模型

|供应商|套餐 |整合 |描述 |
| - | - | - | - |
| [TypeSafe](/oss/python/integrations/providers/typesafe) | `langchain-typesafe` | [⟦T3⟧](/oss/python/integrations/providers/typesafe) |具有校准概率的系统一决策模型。 |
| [OpenAI](/oss/python/integrations/providers/openai) | `langchain-openai` | [⟦T5⟧](/oss/python/integrations/decision_models/openai_classifier) | OpenAI 通过共享 `BaseDecisionModel` 接口的决策 API。 |
| [OpenAI](/oss/python/integrations/providers/openai) | `langchain-openai` | [⟦T8⟧](/oss/python/integrations/decision_models/openai) | Native OpenAI Decisions API 请求和响应格式；没有实现`BaseDecisionModel`。 |
| [Google](/oss/python/integrations/providers/google) | `langchain-google-genai` | [⟦T11⟧](/oss/python/integrations/decision_models/google_generative_ai) |用于路由、分类和审查的 Gemini Decisions API。 |
| [Microsoft](/oss/python/integrations/providers/microsoft) | `langchain-azure-ai` | [Microsoft Foundry Decisions](/oss/python/integrations/decision_models/azure_ai) | Microsoft 决策模型和 Azure OpenAI 决策适配器。 |

> [!注意]
>
> 要贡献决策模型，请参阅[Implement a decision model integration](/oss/python/contributing/implement-langchain#decision-models)。

***[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/decision_models/index.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。