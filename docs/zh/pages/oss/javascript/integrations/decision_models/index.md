<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Decision model integrations | https://docs.langchain.com/oss/javascript/integrations/decision_models/index -->

# 决策模型集成

使用 LangChain JavaScript 与决策模型集成。

[Decision models](/oss/javascript/langchain/decision-models) 回答有关文本、消息或结构化状态的键入问题。大多数提供程序包都实现了 LangChain 的 [⟦T0⟧](https://reference.langchain.com/javascript/langchain-core/decisions/BaseDecisionModel) 接口，因此您可以交换分类器而无需​​重写应用程序代码。 `OpenAIDecisions` 是例外：它使用本机 OpenAI 决策请求形状作为 `Runnable`。

## 所有决策模型

|供应商|套餐 |整合 |描述 |
| - | - | - | - |
| [TypeSafe](/oss/javascript/integrations/providers/typesafe) | `@langchain/typesafe` | [⟦T4⟧](/oss/javascript/integrations/providers/typesafe) |具有校准概率的系统一决策模型。 |
| [OpenAI](/oss/javascript/integrations/providers/openai) | `@langchain/openai` | [⟦T6⟧](/oss/javascript/integrations/decision_models/openai) | Native OpenAI Decisions API 请求和响应格式；没有实现`BaseDecisionModel`。 |
| [Google](/oss/javascript/integrations/providers/google) | `@langchain/google` | [⟦T9⟧](/oss/javascript/integrations/decision_models/google_generative_ai) |用于路由、分类和审查的 Gemini Decisions API。 |

> [!注意]
>
> 要贡献决策模型，请参阅[Implement a decision model integration](/oss/javascript/contributing/implement-langchain#decision-models)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/decision_models/index.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。