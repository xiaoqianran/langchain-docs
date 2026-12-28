<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Custom model configurations | https://docs.langchain.com/langsmith/llm-gateway-model-configurations -->

# 自定义模型配置

通过 LLM 网关调用保存的模型配置以到达自定义端点并在后备链中使用它们。

> [!注意]
>
> LLM 网关位于[beta](/langsmith/release-stages)。

[Model configurations](/langsmith/model-configurations) 是命名的、可重用的定义，将提供者和模型与凭证和设置配对。当您将模型 ID 设置为 `custom/<name>` 时，LLM 网关可以通过保存的配置路由请求。使用配置到达提供者前缀模型 ID 无法寻址的端点，例如自定义 OpenAI 兼容端点。

## 了解网关的用途

自带密钥网关调用通常针对具有提供商前缀 ID（例如 `openai/gpt-5.4-mini`）的模型。当型号 ID 为 `custom/<name>` 时，网关会从保存的配置中读取以下内容：* **提供者和模型**：网关向上游发送配置的模型名称，替换请求正文中的 `custom/<name>` 值。
* **提供者凭据**：网关从工作区或组织中读取配置中指定的机密，具体取决于配置的范围。在 LangSmith 云上，使用自定义端点或每个资源提供程序时，请确保每个密钥的 [allowed hosts](/langsmith/workspace-secrets#configure-allowed-hosts) 包含目标主机名。
* **连接设置**：基本 URL、为 OpenAI 或 Azure 选择的提供商 API、Vertex AI 项目和位置，以及提供商使用它们的 Amazon Bedrock 的 **首选 Bedrock 端点**。只有网关读取基岩端点设置。

对于聊天请求，如果请求省略这些设置，网关将使用保存的输出令牌限制和推理工作作为默认值。在每个请求中传递其他生成设置，例如温度和顶部 P。网关忽略它们保存的值。

具有所需权限的管理员可以在 [workspace](/langsmith/model-configurations#create-a-configuration) 或 [organization](/langsmith/model-configurations#create-an-organization-scoped-configuration) 级别创建配置。

## 检查提供商支持

网关可以调用以下提供商的配置。任何其他提供程序的配置都会返回错误。* **自定义端点**：OpenAI兼容、Anthropic兼容和[TypeSafe-compatible](/langsmith/compatible-decision-model-provider)端点。
* **内置提供商**：Amazon Bedrock、Anthropic、Azure、Databricks、DeepSeek、Fireworks、Gemini Enterprise Agent Platform、Google Gemini、Groq、Mistral、OpenAI、TypeSafe 和 xAI。

某些提供商需要特定设置，或者在网关调用它们时以不同方式对待保存的设置：

|供应商|网关行为和要求 |
| - | - |
| OpenAI兼容 |将基本 URL 视为 API 根，并附加请求路径，例如 `/chat/completions`，而不添加 `/v1`。如果服务器需要，请在基本 URL 中包含 `/v1`。 |
| Anthropic兼容 |将请求发送到与输入完全相同的 URL，因此请输入完整的消息端点，例如 `https://example.com/v1/messages`。仅支持消息请求。 |
| TypeSafe 兼容 |将 `/v1/systemone` 附加到 URL。如果您清除 **Append /v1/systemone**，则完全使用输入的 URL。 |
|天蓝色|涵盖 Azure OpenAI 和 Azure AI Foundry。指定 HTTPS 资源端点、部署名称和 API 密钥。对于接受 Anthropic 消息的 Foundry 部署，将 **Provider API** 设置为 **Messages**，对于支持这些 API 的部署，将 **Provider API** 设置为 **Chat Completion** 或 **Responses**。 ||数据块|需要 Databricks 令牌密钥和 HTTPS 工作区根 URL，无需 API 路径、嵌入式凭据、查询字符串或片段。在 **Databricks API 路由**下，选择 **模型服务端点** 或 **AI 网关 (MLflow API)**。两者都使用上游聊天完成格式。网关拒绝使用 OAuth、上游响应模式或 **AI 网关（本机 OpenAI API）** 保存的配置。 |
| DeepSeek、Groq 和 Mistral |使用配置的 API 密钥秘密调用提供商的聊天完成 API。忽略已保存的基本 URL。 |
| Claude 谈 Gemini 企业代理平台 (Vertex AI) |需要 Google 凭据、项目和位置以及 Claude 模型 ID。调用上游消息 API。 |

在 **模型访问** 建议中查找受支持的已保存聊天配置，如果您可以使用自己的提供商密钥，请在 **模拟器** 中查找。两者都使用当前工作空间。在 **模型路由** 中，主要选取器和后备选取器使用为路由选择的工作区。 DeepSeek、Groq 和 Mistral 配置不会出现在这些列表中，但您可以使用 `custom/<name>` 调用它们。

## 通过网关调用配置使用 `custom/<name>` 作为模型 ID，将 `<name>` 替换为配置的确切名称。在 [workspace](/langsmith/model-configurations#workspace-scoped-model-configurations) 或 [organization](/langsmith/model-configurations#organization-scoped-model-configurations) 配置列表中查找名称。如果您无法打开这些设置，请向创建配置的管理员询问其名称。

对于 TypeSafe 和 TypeSafe 兼容配置，请使用 [System One endpoint](/langsmith/llm-gateway-decision-models#use-typesafe-jev) (`POST /v1/systemone`)，而不是聊天端点。

以下示例通过 Responses API 调用保存的聊天配置：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl https://gateway.smith.langchain.com/v1/responses \
    -H "Authorization: Bearer $LANGSMITH_API_KEY" \
    -H "Content-Type: application/json" \
    -d '{"model":"custom/my-openai-config","input":"Hello!"}'
```

本例调用LangSmith云上的美国网关。对于其他区域、BYOC 和自托管安装，请参阅 [Check availability](/langsmith/llm-gateway-how-it-works#check-availability)。

网关在 API 密钥的工作区中按名称查找配置，包括 [organization-scoped configurations](/langsmith/model-configurations#organization-scoped-model-configurations)，将请求路由到配置的提供程序和端点，并在客户端使用的 [API format](/langsmith/llm-gateway-api-formats) 中返回响应。当工作区配置和组织范围的配置共享名称时，网关将使用工作区配置。

网关在路由到保存的配置时不会检查[Feature Access](/langsmith/model-configurations#feature-access)。它不使用保存在配置上的[OAuth client credentials](/langsmith/model-configurations#oauth-client-credentials)。

保存的配置不会出现在`GET /v1/models`列表中，因此请直接与开发人员共享配置名称。如果 [model access policy](/langsmith/llm-gateway-model-access-policies#allow-saved-model-configurations) 适用于请求，则策略必须允许保存的模型配置，否则网关将返回 `403` 响应。

模型路由支持保存的聊天配置，而不是决策模型配置。使用保存的聊天配置作为后备链中的主要模型或备份模型。要为 Playground 提示提供其自己的后备行为，请参阅 [Set fallbacks for a prompt](/langsmith/llm-gateway-fallbacks#set-fallbacks-for-a-prompt)。

## 另请参阅

* [Manage model configurations](/langsmith/model-configurations)：创建、编辑、删除配置；配置 OAuth 客户端凭据；管理组织范围的配置。
* [Model routing](/langsmith/llm-gateway-fallbacks)：针对备份模型和配置重试失败的请求。
* [API formats](/langsmith/llm-gateway-api-formats)：支持的请求和响应格式、模型ID语法和翻译行为。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/llm-gateway-model-configurations.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。