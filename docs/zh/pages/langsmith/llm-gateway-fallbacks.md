<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Model routing | https://docs.langchain.com/langsmith/llm-gateway-fallbacks -->

# 模型路由

定义模型别名，跨加权模型分配请求，并针对 LLM 网关中的备份模型重试失败的请求。

> [!注意]
>
> LLM 网关位于[beta](/langsmith/release-stages)。

模型路由告诉[LLM Gateway](/langsmith/llm-gateway)哪些模型可以服务请求。当提供程序发生故障时，路由可让您的应用程序正常运行，并允许您在不更改代码的情况下更改模型。例如，当提供商返回速率限制错误时，网关可以重试来自另一个提供商的备份模型的请求。无论哪种方式，您的应用程序都会发送相同的请求。

路由适用于其工作区中的每个调用者，并使用以下两种策略之一：

* **优先级回退**：仅当尝试失败时，网关才会调用一个主要模型并按固定顺序尝试备用模型。使用它可以在提供商中断和速率限制的情况下保持请求成功。
* **[Weighted load balancing](#split-traffic-with-weighted-load-balancing)**：网关根据模型的权重比例将请求分散到模型池中。使用它可以将部分流量转移到新模型，或在提供商之间分散负载。

A route can match a model ID your application already sends, or a [model alias](#use-a-model-alias): a name you define that points to the route instead of to one provider.## 开始之前

要创建和管理模型路线，您需要：

* **付费计划，在 LangSmith Cloud 上。** 开发者计划中不提供 **模型路由** 选项卡。
* **`organization:gateway:manage` 权限。** 组织管理员和组织操作员默认拥有该权限。参见[Organization roles](/langsmith/rbac#organization-roles)。
* **为您的组织启用模型别名和加权负载平衡**，以使用这些功能。每个都是单独启用的。如果没有它们，**新别名**和**加权负载均衡**将不可用，并且您可以为现有模型 ID 创建优先级回退路由。

## 了解后备行为

当尝试失败时，网关会将请求移至路由中的下一个模型。本节介绍控制何时发生的设置、对网关跳过的模型以及返回的内容。

### 链条组件

模型后备链具有：* **主模型**：请求失败时触发链的提供者和模型。
* **一到五个后备**：提供者模型的有序列表或保存的[model configurations](/langsmith/model-configurations)。提供程序模型使用该提供程序的工作区密钥，或适用于符合条件的托管模型的网关积分。
* **回退触发器**：将请求移至下一个模型的 HTTP 状态代码。默认值涵盖速率限制、过载、服务器和请求超时错误，例如 `408`、`429`、`500` 和 `503`。
* **第一次输出的时间**：每次尝试在网关移动到下一个模型之前可以等待多长时间。默认情况下，它会在 120 秒后开启，每次尝试都会获得一个新的计时器。 [unified API format](/langsmith/llm-gateway-api-formats) 中的流请求等待第一个输出。非流式请求和[direct model access](/langsmith/llm-gateway-direct-model-access)请求等待响应标头。
* **模型冷却**（可选）：有多少次失败使网关跳过模型，以及持续多长时间。默认情况下它是关闭的。请参阅[Model cooldowns](#model-cooldowns)了解更多信息。> [!提示]
>
> 两种状态在回退方面表现不同：
>
> * **`429` from a rate limit policy**: a [rate limit policy](/langsmith/llm-gateway-rate-limit-policies) blocks a request before the gateway calls the primary model, so its `429` does not trigger the chain.只有来自提供商的`429` 才可以。
> * **`424` 缺少提供程序密钥**：默认触发器不包括 `424`。添加它可以让链跳过工作区中没有 [provider key](/langsmith/llm-gateway-provider-authentication#fix-provider-credential-errors) 的回退。没有密钥的主模型会返回`424`，而无需尝试链。

### 模型冷却时间

冷却时间是指网关跳过回退链中的模型而不调用它的时间段。跳过可能失败的模型可以节省每个请求失败尝试的延迟。模型通过两种方式进入冷却时间：* **提供商速率限制**：当提供商返回 `429` 时，网关会跳过该模型以应对提供商响应中的重试延迟。如果响应没有设置延迟，则冷却时间持续 5 秒。冷却时间不会超过 300 秒。工作区中触发器包括 `429` 的每个链都会跳过该模型。
* **Model cooldown**: when you turn on **Model cooldown** for a chain, a model that fails the chain's triggers a set number of times within the cooldown period is skipped by that chain for the cooldown period.触发器状态、超时和提供程序传输错误均视为失败。其他状态和取消的请求不会，并且成功不会重置计数。每个链中的每个模型都会对失败进行计数，因此其他链会继续调用该模型。启用后，默认情况下模型在 3 次失败后会跳过 60 秒。当该周期结束时，网关再次调用该模型，并且其失败计数重新开始。

链中的最后一个模型总是被调用，即使它正在冷却。

### 请求流程

对于每个请求：1. 网关将模型ID与路由匹配，并调用其主模型。对于别名，链中的第一个模型是主模型。
2. 如果尝试因触发状态而失败、超时或遇到传输错误，则网关将按顺序调用下一个回退。
3. 网关重复上一步，直到出现以下情况之一：
   * 一个模型成功了。
   * 模型返回的状态不是触发器。
   * 没有后备措施。
4. 网关以客户端使用的API 格式返回最后一次响应。

每次尝试都会收到原始请求，并在需要时转换为模型的 API 格式。网关不会缩短对话以适应后备模型的上下文窗口。因此，具有较小上下文窗口的模型可以返回`400`，这会结束链，除非`400`是触发状态。

网关会跳过除最后一个之外的任何 [cooling down](#model-cooldowns) 模型，而不调用它。跳过的模型不会出现在响应正文中。要查看跳过的模型，[investigate the chain's attempts](#investigate-fallback-attempts)。

一旦流响应开始发送输出，网关就会提交该模型并且不再回退，即使流稍后失败也是如此。> [!提示]
>
> 所有尝试都出现在一次 [gateway trace](/langsmith/llm-gateway-traces#read-the-trace-tree) 中，在 `gateway.request` 根运行下。使用两个回退的请求具有三个 `gateway.attempt #N` 子运行：主要尝试和两个回退尝试。
>
> Each provider call contributes to [spend policies](/langsmith/llm-gateway-spend-policies) separately, but a content-logged request counts once toward trace billing, regardless of the number of attempts.跳过冷却的模型仍显示为 `gateway.attempt #N` 运行，且 `gateway.attempt.outcome` 设置为 `skipped`，但没有提供商 LLM 运行。

### 支持的格式和端点

后备模型可以使用与主要模型不同的提供程序和 API 格式。网关在[supported API formats](/langsmith/llm-gateway-api-formats)之间转换请求和响应。例如，Anthropic 主模型可以回退到 OpenAI 模型，而无需客户端更改。

Fallback chains for existing model IDs apply to Chat Completions, Responses, and Messages requests on both the standard and direct model access paths.其他端点（例如嵌入和通过直接模型访问的 Gemini `generateContent` 请求）无需回退即可调用所请求的模型。

## 创建模型路线

创建路线：1. 在**LLM Gateway** > **模型路由**中，选择**+ 模型路由**。
2. 选择路线适用的**工作区**。
3. 选择路由匹配的内容：
   * **现有模型名称**：对您的应用程序已发送的模型 ID 的请求。
   * **新别名**：请求您命名的新模型 ID。参见[Use a model alias](#use-a-model-alias)。
4. 将路由策略设置为**优先级回退**或[**Weighted load balancing**](#split-traffic-with-weighted-load-balancing)。
5. 在**请求模型**下，选择请求的模型或保存的模型配置。或者，如果路由到别名，请输入别名。
6. 添加为该路线提供服务的模型。每个都可以是提供者模型或保存的[model configuration](/langsmith/model-configurations)。
   * **优先级回退**：单击 **添加回退** 以按照网关应尝试的顺序添加一到五个备份模型。对于别名，您添加的第一个模型是主模型。
   * **加权负载平衡**：最多添加五个模型和[set a weight for each](#split-traffic-with-weighted-load-balancing)。
7. （可选）展开 **后备设置** 并查看 [fallback triggers, time to first output](#chain-components) 和 [model cooldown](#model-cooldowns)。
8. 单击**创建路线**。

> [!提示]
>
> 提供者和模型在每个工作区中最多可以有一个后备链。要更改其行为，请编辑现有链。

### 使用模型别名模型别名是特定于工作区的模型 ID，它指向路由而不是直接指向提供者。使用别名来更改哪些模型可以满足您的请求，而无需更改应用程序中的模型 ID。

别名在工作区中必须是唯一的，忽略大小写。

要调用别名，请在对 [standard LLM Gateway endpoint](/langsmith/llm-gateway-api-formats#compare-api-formats) 的请求中将 `model` 设置为 `alias/<name>`。使用范围仅限于您创建别名的工作区的 API 密钥。

### 通过加权负载平衡分割流量

加权负载均衡根据每个模型的权重按比例选择第一个尝试的模型。使用它可以在模型之间转移流量，而无需更改客户端发送的模型 ID。如果回退触发器触发，网关会尝试同一池中的另一个模型。

当您选择 **加权负载均衡** 时，路由形式与优先级回退的不同之处如下：

* **权重**：添加最多五个不同的模型。为每个数字分配 1 到 1,000 之间的整数权重。权重是相对的，不需要加起来达到 100。
* **Session Affinity**（可选）：打开它可以以相同的顺序尝试具有相同[session or thread ID](/langsmith/llm-gateway-coding-agents#group-calls-into-conversation-threads)的请求的模型。默认情况下它是关闭的。即使关联性已开启，没有 ID 的请求也会重新获得吸引力。对于现有模型 ID，池必须包含请求的模型。网关不会自动首先尝试该模型。对于别名，每个模型都来自您配置的池。

## 测试后备链

**路线模拟器** 使用您为每个模型选择的行为（例如速率限制或中断）来测试已启用的工作区路线。对于加权路由，它会按照配置的顺序尝试模型。它不测试实时流量分割或会话关联性。

测试路线：

1. 转到 **LLM 网关** > **模型路由**。
2. 选择路线行上的播放图标以打开**路线模拟器**。
3. 在 **模拟提供商行为** 下，为每个模型选择一种行为（正常、超时、速率限制或中断）。
4. 单击“**运行请求**”。

结果显示哪个模型服务了请求，然后列出每次尝试及其状态和持续时间。尝试下方是**回退跃点**的数量、失败尝试所增加的**延迟以及请求的总 **令牌**。 **查看跟踪** 打开请求的网关跟踪，其中包括失败的尝试和为请求提供服务的尝试。

测试时请记住以下几点：* **模拟故障不发送推理请求。** 为了估算网络延迟，网关调用不生成令牌的提供商端点。模拟失败显示为请求跟踪中的尝试运行，而没有提供程序 LLM 运行。
* **模拟故障仅在触发状态下回退。** 仅当 `429` 和 `503` 位于链的触发器中时，速率限制和中断才会移至下一个模型。两者均采用默认设置。
* **模拟器仅发送非流请求。** 要检查链的流行为，请从代码发送流请求。
* **模拟器忽略冷却。** 即使模型正在冷却，它也会调用每个模型，并且其故障不计入 **模型冷却**，因此测试运行无法冷却生产流量的模型。要检查冷却时间行为，请从代码中通过链发送请求。
* **模拟之外的错误仍然存​​在。** 如果回退在工作区中没有提供程序密钥，则其尝试返回 `424`，就像在生产中一样。如果主节点没有密钥，模拟器会要求您在运行链之前添加一个密钥。

## 拨打电话使用主模型的提供商前缀 ID 调用标准 LLM 网关端点。您不需要特定于路由的 URL 或其他请求字段。此示例使用[Send your first LLM Gateway request](/langsmith/llm-gateway-first-request#send-a-request-from-your-code)中设置的基本 URL 和 API 密钥：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl "$LANGSMITH_GATEWAY_BASE_URL/chat/completions" \
    -H "Authorization: Bearer $LANGSMITH_API_KEY" \
    -H "Content-Type: application/json" \
    -d '{"model":"<PRIMARY_MODEL_ID>","messages":[{"role":"user","content":"Hello!"}]}'
```

网关应用在 API 密钥工作区中为 `<PRIMARY_MODEL_ID>` 配置的后备链。如果没有链匹配，网关将返回主要模型的响应，而不尝试回退。

## 调查后备尝试

当链运行时，响应记录网关尝试的模型、每次尝试的状态代码以及服务请求的模型：* **在网关跟踪中**：在[gateway tracing project](/langsmith/llm-gateway-traces#find-gateway-traces)中打开请求，并展开`gateway.request`。每个`gateway.attempt #N`都包含其策略检查，并且在进行后，其提供商LLM将运行。选择检查其结果和上游错误元数据的尝试。
* **在应用程序跟踪中**：如果您的应用程序在启用 [tracing](/langsmith/observability) 的情况下通过 Python 中的 LangChain 聊天模型（`langchain-openai>=1.6.7` 或 `langchain-anthropic>=1.7.5`）调用网关，则模型的运行有一个 **Gateway** 部分，其中列出了每次尝试。聊天模型从下一项中描述的响应标头中读取此内容。
* **在响应中**：其他客户端可以读取`X-LangSmith-Gateway-Metadata` [response header](/langsmith/llm-gateway-api-formats#read-response-metadata)。它的 `attempt_details` 字段列出了每次尝试的模型和状态代码，并且 `selected_model` 命名了服务请求的模型。模型被跳过，因为它是 [cooling down](#model-cooldowns)，且 `fallback_trigger` 设置为 `cooldown` 并且没有状态代码。

## 设置提示的后备

保存在 LangSmith 中的 [prompt](/langsmith/prompt-engineering-concepts#prompts-in-langsmith) 存储模型选择及其模板，因此您的应用程序可以将两者一起拉取并运行。后备链适用于对其工作区中的主要模型的每个请求。要为同一模型提供与其他流量不同的提示后备行为，请将提示指向其自己保存的[model configuration](/langsmith/llm-gateway-model-configurations)，并将该配置设为链的主要配置。提示符将配置调用为`custom/<name>`，网关应用该配置的链。

要配置提示的后备：

1. [Create a workspace-scoped model configuration](/langsmith/model-configurations#create-a-configuration) 表示您希望提示使用的提供商和模型。使用工作区密钥作为提供程序密钥。请注意接下来两个步骤将使用的配置名称 `<config_name>`。
2. [Create a priority fallback route](#create-a-model-route) 在同一工作空间中。对于主模型，从模型列表末尾的 **模型配置** 部分选择您的配置，而不是其底层提供程序和模型。该链的主要模型是`custom/<config_name>`，与底层模型上的任何链分开。
3. 操场上的[Create a prompt](/langsmith/create-a-prompt)。单击当前模型的名称打开**模型配置**，并选择**LangSmith网关**作为**提供商**。在 **型号** 字段中输入 `custom/<config_name>`，然后单击 **应用**。单击“**开始**”以检查提示符是否运行。单击“**保存**”，并为提示命名。
4. 在您​​的申请中，[pull the prompt with its model](/langsmith/manage-prompts-programmatically#pull-a-prompt)。在Python中，调用`client.pull_prompt`时设置`include_model=True`。调用拉取的提示会通过网关发送请求，该网关应用配置的后备链。仅拉取提示模板，不包含模型配置。

> [!提示]
>
> 后备链属于模型配置，而不是提示本身。引用相同配置的提示共享其后备。

## 另请参阅

* [Add a provider key](/langsmith/llm-gateway-provider-authentication#add-a-provider-key)：为链中的每个模型提供一个提供者密钥。
* [Monitor LLM Gateway activity](/langsmith/llm-gateway-monitoring)：按模型查看主要尝试和后备尝试的成本。
* [Spend policies](/langsmith/llm-gateway-spend-policies)：在后备路由的同时应用成本限制。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/llm-gateway-fallbacks.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。