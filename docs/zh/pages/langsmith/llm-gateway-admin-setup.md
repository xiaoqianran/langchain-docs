<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Set up the LLM Gateway | https://docs.langchain.com/langsmith/llm-gateway-admin-setup -->

# 设置LLM网关

通过添加提供商密钥、授予调用网关的权限、颁发 API 密钥以及设置治理策略，为您的组织设置 LLM 网关。

> [!注意]
>
> LLM 网关位于[beta](/langsmith/release-stages)。

此页面引导管理员为其组织准备[LLM Gateway](/langsmith/llm-gateway)：连接提供商、授予访问权限、颁发 API 密钥和设置策略。按顺序完成以下部分。每个链接都链接到完整涵盖其主题的页面。

> [!提示]
>
> 此页面供管理员为其他用户准备网关。要先亲自尝试网关，请转到[Send your first LLM Gateway request](/langsmith/llm-gateway-first-request)。

## 在自托管LangSmith上启用网关

在其他步骤之前，在自托管 LangSmith、[enable the gateway in the Helm chart](/langsmith/llm-gateway-self-hosted) 上。对于其他部署，请跳过此部分。

## 添加提供商密钥

添加提供程序密钥需要该工作区中的 [permission to manage secrets](/langsmith/rbac#workspace-roles)。网关使用作为秘密存储在调用方 API 密钥所属工作区中的密钥来调用每个提供程序。在其 API 密钥发送这些请求的每个工作区中，为您将请求路由到的每个提供商添加一个密钥。对于这些调用，网关不会回退到组织提供商密钥。要通过一项设置覆盖多个工作区，请使用为组织保存的 [workload identity federation](/langsmith/llm-gateway-provider-authentication#use-workload-identity-federation)。它适用于没有该提供商自己的凭据的每个工作区，BYOC 数据平面上的工作区除外。

如果您仅将请求路由到不需要提供程序密钥的[Gateway Credits](/langsmith/llm-gateway-credits)模型，请跳过此部分。

有关每个提供者使用的步骤和秘密名称，请参阅[Add a provider key](/langsmith/llm-gateway-provider-authentication#add-a-provider-key)。

## 决定谁可以调用网关

API密钥需要`gateway:invoke`和`workspaces:read`权限才能调用网关。在没有工作区角色的计划中，每个用户都拥有这两种角色，因此请跳过本节。

在企业计划中，[Organization Admin](/langsmith/rbac#organization-admin) 为每个调用网关的用户分配一个包含这两种权限的角色。有关哪些内置角色包括它们以及如何创建自定义角色，请参阅[Grant permission to call the gateway](/langsmith/llm-gateway-authentication#grant-permission-to-call-the-gateway)。

## 决定开发人员如何获取 API 密钥来自代码的请求使用工作区范围的 LangSmith API 密钥进行身份验证。开发人员可以创建自己的个人访问令牌 (PAT)，以承载其角色，或者根据提示在模拟器中创建一个。对于共享代理或通过移动设备管理 (MDM) 在公司范围内部署，您可以改为创建服务密钥。

键类型还决定了“使用情况”选项卡如何对支出进行归因。使用个人访问令牌发出的请求计入用户，而使用服务密钥发出的请求仅计入密钥。如果您计划退还 LLM 费用，请在发放密钥之前参阅[Attribute spend for chargebacks](/langsmith/llm-gateway-monitoring#attribute-spend-for-chargebacks)。

有关键类型和范围，请参阅[Choose a key type](/langsmith/llm-gateway-authentication#choose-a-key-type)。有关编码代理的推出，请参阅[Set up coding agents](/langsmith/llm-gateway-coding-agents)。

## 可选：设置策略

创建策略需要 `organization:gateway:manage` 权限，组织管理员和组织操作员默认拥有该权限。在早于应用程序版本 0.18.9 的自托管 LangSmith（0.18.0-rc.22 之前的 Helm 图表版本）上，它需要 `organization:manage`。

可用政策：|政策 |它控制什么 |
| - | - |
| [Spend limits](/langsmith/llm-gateway-spend-policies) |组织、用户组、工作区、API 密钥或用户级​​别的硬上限。您的组织可能已在 **策略** 选项卡上设置了默认限制。 |
| [Rate limits](/langsmith/llm-gateway-rate-limit-policies) |时间窗口内的请求或令牌限制。 |
| [Model access](/langsmith/llm-gateway-model-access-policies) |用户可以调用哪些型号。 |
| [Header-based policies](/langsmith/llm-gateway-header-policies) |支出上限、速率限制和模型访问范围由自定义请求标头（例如客户、租户或成本中心标识符）确定。 |
| [Data policies](/langsmith/llm-gateway-data-policy) |请求到达模型之前的 PII 和秘密检测和编辑，以及是否跟踪请求和响应正文。 |

在企业计划中，创建、更新和删除策略记录在[audit logs](/langsmith/audit-logs)中。

## 可选：配置模型路由

模型路由控制哪些模型为工作区中的模型 ID 请求提供服务。使用路由对备份模型重试失败的请求、跨模型拆分流量或为应用程序提供要调用的模型别名。创建路线需要`organization:gateway:manage`。

有关设置步骤、您的组织拥有哪些路由策略以及如何测试路由，请参阅[Model routing](/langsmith/llm-gateway-fallbacks)。

## 发送测试请求要确认设置，请按照[Send your first LLM Gateway request](/langsmith/llm-gateway-first-request)操作。它从模拟器和代码发送请求，并显示其跟踪。与开发人员共享同一页面作为他们的入门指南。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/llm-gateway-admin-setup.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。