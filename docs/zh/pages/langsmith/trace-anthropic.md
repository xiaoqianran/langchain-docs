<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Trace with Anthropic | https://docs.langchain.com/langsmith/trace-anthropic -->

# 使用 Anthropic 进行追踪

从 Claude 平台、通过 OpenTelemetry 的 Anthropic SDK 或使用 LangSmith SDK 包装器将 Anthropic 跟踪发送到 LangSmith。

您可以从 Anthropic 的服务器或您自己的代理将 Anthropic 跟踪发送到 LangSmith：

* **[From the Claude Platform](#trace-from-the-claude-platform)**：Claude 平台直接从 Anthropic 的服务器发送跟踪。您可以在 Claude Console 中进行配置，无需更改代理代码。
* **[From your agent](#trace-from-your-application)**：您的代理通过以下两种方式之一发送跟踪：
  * **[Anthropic SDK](#use-the-anthropic-sdk)**：Anthropic SDK 发出 OpenTelemetry (OTel) 范围，OTel 导出器库将它们发送到 LangSmith。
  * **[LangSmith SDK wrapper](#use-the-langsmith-sdk-wrapper)**：您使用 LangSmith SDK（Python 或 TypeScript）包装 Anthropic 客户端。您可以将其余代码的跟踪与 `@traceable` 跨度合并到单个跟踪中。

有关服务器端导出和 SDK 跟踪的比较，请参阅[Anthropic’s OpenTelemetry overview](https://platform.claude.com/docs/en/manage-claude/opentelemetry)。

> [!注意]
>
> [Create an agent](/langsmith/create-an-agent) 在发送跟踪之前一次。使用[agent addressing](/langsmith/log-traces-to-agent)选择其标识符和环境。如果集成需要 `project_name`，请使用所选环境的 [⟦T5⟧](/langsmith/create-an-agent#use-an-environment-project)。

## 来自 Claude 平台的追踪Claude 平台导出您的 [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview) 会话和 [Messages API](https://platform.claude.com/docs/en/api/messages) 请求的 OTel 跟踪记录。它将它们发送到*目的地*，即您在 Claude 控制台中注册的 OTel 端点。您可以添加 LangSmith 作为目标并查看这些跟踪，而无需更改代理代码。有关目的地和交付的详细信息，请参阅Anthropic文档中的[Use OpenTelemetry with the Claude API](https://platform.claude.com/docs/en/manage-claude/opentelemetry/api)。

服务器端导出和客户端跟踪的平台支持有所不同。在 Anthropic 文档中，请参阅 [server-side export availability](https://platform.claude.com/docs/en/manage-claude/opentelemetry/api#feature-availability) 和 [SDK tracing availability](https://platform.claude.com/docs/en/manage-claude/opentelemetry/sdk#feature-availability)。

在开始之前，您需要：

* Claude Console 组织中的管理员角色或同等权限，用于添加或编辑目标。 Anthropic API 密钥（包括管理 API 密钥）只能查看和测试目标。有关管理目的地的其他方法，请参阅[Anthropic's authentication instructions](https://platform.claude.com/docs/en/manage-claude/opentelemetry/api#admin-api-and-cli)。
* LangSmith API 密钥，用于授权将跟踪传送到 LangSmith。当跟踪应独立于您的用户帐户时，请使用 [personal access token](/langsmith/administration-overview#personal-access-tokens-pats) 或 [service key](/langsmith/administration-overview#service-keys)。要创建密钥，请参阅[Create an account and API key](/langsmith/create-account-api-key)。
* 对于自托管 LangSmith，Claude 平台可以访问的端点：端口 443 上的 HTTPS，主机名解析为公共 IP 地址。

如果您使用测试版管理 API 来管理目的地，请参阅 [Anthropic's migration instructions](https://platform.claude.com/docs/en/manage-claude/opentelemetry/api#moving-from-the-beta)。

### 步骤 1. 添加 LangSmith 作为目的地

添加目的地：1. 在克劳德控制台中，打开[Add LangSmith as a destination](https://platform.claude.com/settings/opentelemetry/new?provider=langsmith)。表单预选 **LangSmith**。

   或者，打开您组织的 [OpenTelemetry settings](https://platform.claude.com/settings/opentelemetry)，单击 **添加目标**，然后在 **提供商** 下拉列表中选择 **LangSmith**。

   ![Claude Console Add form with LangSmith selected and the API key field empty](https://mintcdn.com/langchain-5e9cc07a/lML8Nw6z990lKBDQ/langsmith/images/claude-otel-add-destination.png?fit=max\&auto=format\&n=lML8Nw6z990lKBDQ\&q=85\&s=5e0b2108396e1daa8e85fc4a1bc314e0)
2. 填写字段：
   * **名称**：（可选）目的地的标签，例如`LangSmith`。
   * **区域**：LangSmith 部署的区域：**美国**、**欧盟**、**亚太地区**或**美国 AWS 上**。对于自托管 LangSmith，选择 **自托管**。在 **LangSmith URL** 中，输入您的 LangSmith API URL (`LANGSMITH_ENDPOINT`) 加上 `/otel`。有关每种部署类型的 URL，请参阅 [Find your OTLP endpoint](/langsmith/trace-with-opentelemetry#find-your-otlp-endpoint)。
   * **API 密钥**：您的 LangSmith API 密钥。
   * **项目**：（可选）要将跟踪发送到的 LangSmith 项目。如果将其留空，则会跟踪到 `default` 项目。要将跟踪路由到您的代理环境，请输入其 [⟦T10⟧](/langsmith/create-an-agent#use-an-environment-project)。
   * **LangSmith 工作区 ID**：（可选）要将跟踪发送到的 LangSmith 工作区的 ID。如果将其留空，跟踪将转到 API 密钥所属的工作区。组织范围的服务密钥需要它。要查找 ID，请参阅[Create an account and API key](/langsmith/create-account-api-key)。* **工作空间**：将跟踪发送到此目标的 Claude 工作空间：**全部**、**选定**或**除**之外的所有**。有关每个选项的详细信息，请参阅 Anthropic 文档中的 [Choose workspaces for a destination](https://platform.claude.com/docs/en/manage-claude/opentelemetry/api#choose-workspaces-for-a-destination)。
   * **跨内容**：选择**完整内容**以包括消息和工具内容。选择**仅元数据**以忽略该内容。
3. 单击“**添加目的地**”。控制台打开保存的目标页面。

### 步骤 2. 检查跟踪是否到达

1. 在目标页面上，单击“**发送测试**”。确认控制台报告成功并且测试跨度到达配置的LangSmith项目中。测试范围不会更新目的地的 **Delivery** 状态。
2. 发送消息 API 请求或在使用目标的 Claude 工作区中运行 Claude Managed Agents 会话。
3. 检查目标是否显示**正常**，并且跟踪是否出现在预期的 LangSmith 项目或代理环境中。

![Saved Claude Console destination showing Healthy delivery, Send test, and editable request headers](https://mintcdn.com/langchain-5e9cc07a/lML8Nw6z990lKBDQ/langsmith/images/claude-otel-edit-destination.png?fit=max\&auto=format\&n=lML8Nw6z990lKBDQ\&q=85\&s=2514e0284dbf35390ac340286c68723e)

### 编辑目的地

在 [OpenTelemetry settings page](https://platform.claude.com/settings/opentelemetry) 上，将 **工作空间** 过滤器设置为 **全部**（如果出现），然后选择目的地。目标页面显示基本 **OTLP 端点 URL** 和 **请求标头**，而不是特定于提供商的字段：* `x-api-key`：LangSmith **API 密钥**。
* `Langsmith-Project`：**项目**，如果您设置了一个。
* `X-Tenant-Id`：**LangSmith 工作区 ID**（如果您设置了）。

将现有标头值留空以保留它们。如果更改端点主机，请再次输入标头值。在“高级”下，清除任何“跟踪端点 URL”覆盖或将其更新为使用相同的新主机。覆盖是完整跟踪 URL，而不是基本 **OTLP 端点 URL**。

单击“**保存**”，然后再次单击“**发送测试**”。如果您更改了`Langsmith-Project`，请检查新项目中的测试范围。

### 解决交付问题

如果 Claude 控制台 [OpenTelemetry settings page](https://platform.claude.com/settings/opentelemetry) 上的 **Delivery** 列显示 **Failing**，请将指针悬停在其上方以查看最后一个错误：|错误|原因 |修复 |
| - | - | - |
| HTTP 401 |目标端不发送 API 密钥。 |将 `x-api-key` 请求标头设置为您的 LangSmith API 密钥。 |
| HTTP 403 | 403 API 密钥错误、已过期或已删除，或者是没有工作区 ID 的组织范围服务密钥。 |将 `x-api-key` 设置为有效密钥。对于组织范围的服务密钥，还将 `X-Tenant-Id` 设置为工作区 ID。 |
| HTTP 404 | HTTP 404基本端点或跟踪覆盖的路径错误。 |将 **OTLP 端点 URL** 设置为您的 LangSmith API URL (`LANGSMITH_ENDPOINT`) 加上 `/otel`，不带 `/v1/traces`。如果您设置 **跟踪端点 URL** 覆盖，请检查其完整路径或清除它。参见[Find your OTLP endpoint](/langsmith/trace-with-opentelemetry#find-your-otlp-endpoint)。 |
|地址无效 |主机名未解析为公共 IP 地址。 |通过端口 443 上的 HTTPS 在公共主机名处提供 LangSmith 端点。

对于其他错误，请参阅Anthropic文档中的[Delivery errors](https://platform.claude.com/docs/en/manage-claude/opentelemetry/api#delivery-errors)。

如果 **Delivery** 列显示 **Disabled**，请将指针悬停在其上方以查看原因。例如，当所有传送在 24 小时内失败或端点发送重定向时，Claude 平台会禁用目标，并且在目标被禁用时会丢弃跨度。请参阅 Anthropic 文档中的 [Delivery and health](https://platform.claude.com/docs/en/manage-claude/opentelemetry/api#delivery-and-health)。

## 来自您的代理的跟踪当您的代理应发送跟踪信息时，请使用这些方法之一。要在单个跟踪中跟踪您的 Anthropic 调用以及其余代码，请使用 LangSmith SDK 包装器。

### 使用Anthropic SDK

Anthropic SDK 会为其发送的每个请求以及工具运行程序运行的每个工具发出 OTel 跨度。 OTel 导出器库将跨度发送到LangSmith。有关 SDK 选项和 SDK 发出的跨度的详细信息，请参阅 Anthropic 文档中的 [Set up SDK tracing](https://platform.claude.com/docs/en/manage-claude/opentelemetry/sdk)。

要将Anthropic SDK跨度发送到LangSmith：

1. [Install or upgrade the Anthropic SDK](https://platform.claude.com/docs/en/manage-claude/opentelemetry/sdk#install-the-sdk) 和 [register a tracer provider](https://platform.claude.com/docs/en/manage-claude/opentelemetry/sdk#register-a-tracer-provider)。
2. 使用 LangSmith API URL (`LANGSMITH_ENDPOINT`) 加上 `/otel` 作为基本端点来配置 OTel 导出器。有关每种部署类型的 URL，请参阅 [Find your OTLP endpoint](/langsmith/trace-with-opentelemetry#find-your-otlp-endpoint)。

   设置以下请求标头：

   * `x-api-key`：您的 LangSmith API 密钥。
   * `Langsmith-Agent-Id`：注册代理标识符。
   * `Langsmith-Agent-Environment`：环境，如`local`。
   * `X-Tenant-Id`：（可选）要将跟踪发送到的LangSmith工作区的 ID。如果没有此标头，跟踪将转到 API 密钥所属的工作区。组织范围的服务密钥需要它。

   例如，使用标准 OTel 环境变量：

   ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   export OTEL_EXPORTER_OTLP_ENDPOINT=https://api.smith.langchain.com/otel
   export OTEL_EXPORTER_OTLP_HEADERS="x-api-key=<your-langsmith-api-key>,Langsmith-Agent-Id=<your-agent-id>,Langsmith-Agent-Environment=local"
   ```有关导出器设置的更多信息，请参阅[Trace a non-LangChain agent](/langsmith/trace-with-opentelemetry#trace-a-non-langchain-application)。
3. （可选）Anthropic SDK 默认仅记录元数据。要在跨度中包含提示和响应，请设置内容模式。请参阅 Anthropic 文档中的 [Configure the SDK](https://platform.claude.com/docs/en/manage-claude/opentelemetry/sdk#configure-the-sdk)。

### 使用LangSmith SDK 包装器

Python ([⟦T28⟧](https://reference.langchain.com/python/langsmith/wrappers/_anthropic/wrap_anthropic)) 和 TypeScript ([⟦T29⟧](https://reference.langchain.com/javascript/langsmith/wrappers/anthropic/wrapAnthropic)) 中的 Anthropic 包装器方法包装您的 Anthropic 客户端以自动记录跟踪。通过包装器，LangSmith以可读格式呈现消息，包括工具调用和多模式内容块。该包装器与 `@traceable` 装饰器 (Python) 或 `traceable` 函数 (TypeScript) 一起工作，因此您可以使用包装器跟踪您的 Anthropic 调用，并使用装饰器或函数跟踪代理的其他部分。> [!注意]
>
> 将 `LANGSMITH_TRACING` 环境变量设置为 `'true'`，以将跟踪记录到 LangSmith，即使您使用 `wrap_anthropic` 或 `wrapAnthropic` 也是如此。这使您可以在不更改代码的情况下打开和关闭跟踪。
>
> 还将 `LANGSMITH_API_KEY` 环境变量设置为您的 API 密钥。要创建密钥，请参阅[Create an account and API key](/langsmith/create-account-api-key)。
>
> 包装器通过 LangSmith SDK（而不是 OTLP）发送跟踪，因此将 `LANGSMITH_ENDPOINT` 设置为您的 LangSmith API URL，而不带 `/otel`。
>
> `LANGSMITH_ENDPOINT` 默认为 `https://api.smith.langchain.com` (GCP US)。将其设置为 [BYOC](/langsmith/byoc) 上的数据平面 URL、[self-hosted](/langsmith/self-hosted) 上的实例 URL 或其他云区域上的 [API URL for your region](/langsmith/create-account-api-key#configure-the-sdk)。
>
> 如果您的 LangSmith API 密钥链接到多个工作区，请设置 `LANGSMITH_WORKSPACE_ID` 环境变量以指定要使用的工作区。
>
> 将 `LANGSMITH_AGENT_ID` 和 `LANGSMITH_AGENT_ENVIRONMENT` 设置为注册的代理和环境。参见[Configure tracing for the agent](/langsmith/create-an-agent#configure-tracing-for-the-agent)。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import anthropic
from langsmith import traceable
from langsmith.wrappers import wrap_anthropic

client = wrap_anthropic(anthropic.Anthropic())

@traceable(run_type="tool", name="Retrieve Context")
def my_tool(question: str) -> str:
  return "During this morning's meeting, we solved all world conflict."

@traceable(name="Chat Pipeline")
def chat_pipeline(question: str):
  context = my_tool(question)
  messages = [
      { "role": "user", "content": f"Question: {question}\nContext: {context}"}
  ]
  message = client.messages.create(
      model="claude-sonnet-5-5",
      messages=messages,
      max_tokens=1024,
      system="You are a helpful assistant. Please respond to the user's request only based on the given context."
  )
  return message

chat_pipeline("Can you summarize this morning's meetings?")
```

```typescript TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import Anthropic from "@anthropic-ai/sdk";
import { traceable } from "langsmith/traceable";
import { wrapAnthropic } from "langsmith/wrappers/anthropic";

const client = wrapAnthropic(new Anthropic());

const myTool = traceable(async (question: string) => {
  return "During this morning's meeting, we solved all world conflict.";
}, { name: "Retrieve Context", run_type: "tool" });

const chatPipeline = traceable(async (question: string) => {
  const context = await myTool(question);
  const messages = [
      { role: "user", content: `Question: ${question}\nContext: ${context}` }
  ];
  const message = await client.messages.create({
      model: "claude-sonnet-5-5",
      messages: messages,
      max_tokens: 1024,
      system: "You are a helpful assistant. Please respond to the user's request only based on the given context."
  });
  return message;
}, { name: "Chat Pipeline" });

await chatPipeline("Can you summarize this morning's meetings?");
```

要使用 TypeScript `wrapAnthropic` 包装器跟踪 [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview) 会话，请参阅 [Trace Claude Managed Agents](/langsmith/trace-with-claude-managed-agents)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/trace-anthropic.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。