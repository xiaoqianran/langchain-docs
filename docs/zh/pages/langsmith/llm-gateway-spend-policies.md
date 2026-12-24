<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Spend policies | https://docs.langchain.com/langsmith/llm-gateway-spend-policies -->

# 支出政策

对整个组织的 LLM 使用设置成本限制，并防止在费用到达提供商之前失控。

> [!注意]
>
> LLM 网关位于[beta](/langsmith/release-stages)。

支出政策限制组织、用户组、工作区、代理、用户或 API 密钥的成本。该上限适用于循环窗口或[custom period](#custom-periods)。 [LLM Gateway](/langsmith/llm-gateway) 可以返回 `402` 响应，指定阻止支出策略：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{"type":"error","error":{"message":"request blocked by gateway policies: <POLICY_NAME>"}}
```

如果支出策略阻止请求，请检查记录的使用情况和配置的日期。已达到上限，或者没有适用的自定义期限。即使记录的支出为零，封闭期间也可能会阻止请求。

请求完成后，网关会记录请求的成本。超过上限的请求仍然会成功，并且只有后面的请求才会被阻止，因此窗口的支出可能会超过上限。靠近发送的请求可以在第一个请求被记录之前全部通过，因此超调可能大于一个请求。

被阻止的请求可追溯到 LangSmith，并将策略违规记录为元数据，因此您可以查看被阻止的内容以及原因。该违规行为也在[LangSmith Engine](/langsmith/llm-gateway-traces#triage-policy-violations) 中作为一个问题出现。默认情况下，向 [Claude subscription](/langsmith/llm-gateway-coding-agents#use-claude-subscription-oauth) 计费的请求不计入支出上限。要计算它们，请参阅[Count Anthropic OAuth spend](#count-anthropic-oauth-spend)。

## 政策维度

网关评估所有匹配的支出上限，并在其中任何一个阻止请求时阻止该请求。您可以将策略设置为默认策略（对所有用户组、工作区、用户或 API 密钥应用一揽子支出上限）或细化策略（单独限制或对一组实体的限制）。

|范围 |它的上限是什么？示例|
| - | - | - |
| **组织** |组织中所有工作区的总支出| “整个组织每月在 LLM 通话上的花费不能超过 10,000 美元” |
| **用户组** |用户组成员的合并支出，在成员之间共享，而不是每个成员单独的预算 |成员共享群组的支出上限 |
| **工作区** |单个工作区或工作区组内的总支出| “与研发相关的工作空间每月的支出不能超过 2,000 美元”|
| **代理** |所选代理、环境或两者的综合支出 |代理商制作和登台流量的一份预算 || **用户** |单个用户或一组用户的支出（根据 API 密钥的身份解析）| “个人开发者每天的支出不得超过 50 美元”|
| **API 密钥** |通过单个 API 密钥或一组 API 密钥（映射到服务或代理）进行支出 | “客户支持代理密钥累计花费不能超过 500 美元/月”|

### 冲突解决

支出上限不会覆盖其他范围的上限。例如，当代理上限和 API 密钥上限都匹配时，请求必须满足两者。如果组织级政策的支出上限为 10,000 美元/月，工作区级政策的支出上限为 15,000 美元/月，则 10,000 美元的组织上限仍然适用。如果呼叫者属于多个用户组，则每个匹配的组上限与组织和其他适用的上限一起适用。

### 默认值与细化策略

支出政策有两个方面：1. **跨维度求和：** 该范围的总上限。示例：“此工作区的总支出不能超过 5,000 美元/月。”
2. **维度每个成员的默认值：** 适用于某个范围内的每个用户组、工作区、API 密钥或用户的基本限制，除非被覆盖。用户组默认为每个组提供自己的共享预算。示例：“此工作区中的每个 API 密钥的默认上限为 200 美元/月。”网关会在成员第一次发送请求时为每个成员创建一个子策略，并且子策略会根据默认情况跟踪该成员的支出。要为一名成员提供不同的限制，请为该成员创建一项策略。它取代了该成员的默认设置，并且可以设置更高或更低的限制，但它不会解除在更广泛范围内设置的上限。

## 目标代理和环境

代理范围与通过[registered agent deployment](/langsmith/deploy-to-agent-environment)身份验证的网关请求匹配。注册代理或[addressing traces to it](/langsmith/log-traces-to-agent)不会向网关请求代理的身份。

在策略表单中，将 **Scope** 设置为 **Agent**，然后选择 **Agents**、[**Environments**](/langsmith/agent-environments) 或两者：* **仅限代理**：匹配所有环境中选定的代理。
* **仅限环境**：匹配整个组织中选定环境中的每个代理。
* **代理和环境**：仅当同时选择代理和环境时才匹配请求。

所有选定的目标在该政策中共享一个支出上限。如果每个代理或环境需要自己的上限，请创建单独的策略。

要验证范围，请从匹配环境中的代理发送网关模型调用。当策略针对特定环境时，将其与来自不匹配环境的调用进行比较。检查每个[gateway trace](/langsmith/llm-gateway-traces)上应用的策略。普通的模拟器请求不携带部署的身份。

## 提供商特定的限制

支出策略中的每个限制都有一个**模型提供程序**选择，用于决定哪些请求计入该限制：* **全部**（默认）：计算对每个提供商的请求，包括使用 [Gateway Credits](/langsmith/llm-gateway-credits) 付费的托管模型。仅当 [Anthropic OAuth spend tracking](#count-anthropic-oauth-spend) 打开时，Claude 订阅请求才会计数。
* **特定提供商**：仅计算使用您工作区自己的提供商密钥 (BYOK) 的对该提供商的请求。 Gateway Credits 和 Claude 订阅请求永远不会计入提供商特定的限制。

要检查哪个凭证为请求付费，请参阅 [LLM Gateway traces](/langsmith/llm-gateway-traces) 中的 `gateway.credential_source` 属性。在政策形式中，每项限制都针对**所有**或一个提供商。通过 API，一个限制可以列出共享一个上限的多个提供商。参见[Configure limits through the API](#configure-limits-through-the-api)。

## 时间窗口期

支出在其时间窗口内累积到上限。对于经常性限制，计入上限的支出会在每个新窗口开始时重置：

|期间 |重置 |使用案例 |
| - | - | - |
| **每月** |每个月的第一天 |预算调整，总体成本控制 |
| **每周** |每周一午夜 UTC |每周预算|
| **每日** | UTC 午夜 |防止单日成本飙升（例如，编码代理在重试循环中过夜）|
| **每小时** |每小时顶部 |快速抓获逃跑特工 |> [!提示]
>
> 您可以将多个重复限制应用于同一范围。例如，工作区可以同时具有 5,000 美元/月的上限和 500 美元/天的上限。这两个上限都不会在适用的 [custom periods](#custom-periods) 之间的间隙内保持请求流动。

### 自定义期间

自定义期间上限在固定日期之间花费，例如学期开始和结束。在保单表格中，两个日期均包含在内并使用 UTC。每个时期最长可达三年，并有其自己的上限。

在每个策略中，网关按 [provider selection](#provider-specific-limits) 对自定义期间进行分组：**所有**限制形成一组，同一提供商或一组提供商的限制形成另一组。要接受新请求，适用于该请求并具有自定义期间的每个组都必须至少有一个开放期间。一项保单中的开放期并不能弥补另一项保单中的空白。即使经常性限制仍有预算，缺口也会阻止新请求。网关独立执行每个开放期和任何适用的经常性上限。

例如，如果您的 **所有** 限制具有自定义周期并且没有一个处于开放状态，则即使 OpenAI 周期处于开放状态，网关也会阻止 OpenAI BYOK 请求。关闭一个时间段不会中断已经在进行中的请求。网关在请求完成时（而不是在请求开始时）根据打开的每个适用的自定义时间段计算每个请求的成本。如果完成时没有打开适用的自定义期间，则不会计算该成本。重叠的时期不会合并成更大的预算。

## 创建支出政策

> [!警告]
>
> 创建和管理策略需要 `organization:gateway:manage` 权限。组织管理员和组织操作员默认拥有它。有关每个组织角色可以执行的操作，请参阅[Organization roles](/langsmith/rbac#organization-roles)。选择用户组也需要`organization:user-groups:read`；有关可用性和设置，请参阅[User Groups](/langsmith/user-groups)。

**自定义期间…**选项在LangSmith云上可用。在自托管部署中，仅当部署的网关支持自定义周期时才会出现。

创建支出政策：1. 转至 **LLM Gateway** > **政策**。
2. 单击**+ 策略**。
3. 在**保单类型**下，选择**支出限额**。
4. 定义**范围**以及政策适用的主体。要匹配代理流量，请参阅[Target agents and environments](#target-agents-and-environments)。
5. （可选）对于默认限制，请选择 **通过自定义标头分隔限制** 并输入标头名称（例如 `Customer-Id`），为每个主题和标头值对指定其自己的限制。请求发送标头为`X-Gateway-Customer-Id`。欲了解更多信息，请参阅[Separate a default limit by header](/langsmith/llm-gateway-header-policies#separate-a-default-limit-by-header)。
6. 设置**支出限额**（以美元为单位）并选择**期间**。对于固定日期范围，选择 **自定义期间...**，选择开始日期和结束日期，然后单击 **应用**。
7. 设置**模型提供者**。保留**全部**（默认值）以计算对每个提供商的请求，或选择一个提供商以仅计算对该提供商的 BYOK 请求。欲了解更多信息，请参阅[Provider-specific limits](#provider-specific-limits)。
8. （可选）单击“**添加附加限制**”以在同一策略中设置另一个上限。每个限制都有自己的期限和模型提供商选择。
9.（可选）对于按使用量计费的 Claude 订阅，[enable Anthropic OAuth spend tracking](#count-anthropic-oauth-spend)。
10. 单击“**创建策略**”。政策立即生效。网关以亚秒级执行延迟对每个传入请求进行评估。当您在保单表单中创建具有过去开始日期的新保单时，不会计算该保单创建之前的支出。

一个策略最多支持 12 个限制。对于相同的提供商选择，每个重复周期或确切的自定义日期范围最多添加一个限制。如果您为重复周期设置**全部**上限，则该周期的特定于提供商的上限之和不得超过**全部**上限。对于自定义限制，如果特定于提供商的组合上限超过 **全部** 上限，即使日期范围不同，网关也可以拒绝策略。

要延长计划，请编辑现有策略，保留其当前限制，然后单击“**添加其他限制**”。创建具有相同匹配条件的策略可以替换现有配置。为了不间断访问，请使用相同的**模型提供商**选择，并在当前周期结束后的第二天开始下一个周期。> [!提示]
>
> 支出策略还可以使用自定义请求标头为每个最终客户、租户或成本中心提供独立的上限，而无需为每个最终客户、租户或成本中心颁发单独的 API 密钥。欲了解更多信息，请参阅[Header-based policies](/langsmith/llm-gateway-header-policies)。

### 通过 API 配置限制

使用[Create a gateway policy](/langsmith/smith-api/gateway-policies/create-a-gateway-policy)或[Update a gateway policy](/langsmith/smith-api/gateway-policies/update-a-gateway-policy)。使用 `config.version` `2` 进行新配置，无需选择提供商。如果任何限制具有非空 `providers` 列表，请使用 `3`，并在编辑现有版本 `3` 配置时保留 `3`。

要限制特定提供商，请在 `config.limits` 中的该条目上设置 `providers`。使用提供商 ID，例如 `openai`，而不是显示名称。列表中的所有提供商共享一个上限。对于 **全部** 限制，请省略 `providers`。

将所有限制放入`config.limits`。如果转换单限制配置，请将`window`和`limit_usd`移动到限制条目中，而不是将它们直接保留在`config`下。对于每个自定义限制，将 `window` 设置为 `custom` 并提供 `limit_usd`、`start_time`（包含）和 `end_time`（不包含）。两个时间戳都必须是 UTC 小时边界上的 RFC 3339 时刻，并且结束必须在开始之后。要包含表单中显示的整个最后日期，请将 `end_time` 设置为第二天开始时的午夜 UTC。

## 计算 Anthropic OAuth 支出默认情况下，网关会从支出策略检查（包括自定义期间日期检查）和 **使用情况** 选项卡中排除向 [Claude subscription](/langsmith/llm-gateway-coding-agents#use-claude-subscription-oauth) 计费的请求。对于按使用量计费的订阅，请打开支出政策表单并在**高级** > **订阅设置**下打开**计数 Anthropic OAuth 支出**。对于固定费率订阅，请将其关闭。

> [!注意]
>
> 如果任何支出政策与请求匹配并启用此设置，网关将强制执行所有适用的 **全部** 限制，包括其自定义期限。这包括对已关闭的保单的**所有**限制。提供商特定的限制，包括 Anthropic 限制，永远不会计算 Claude 订阅请求。要限制订阅支出，请使用 **全部** 限制。

当**全部**限制对订阅请求进行计数时，成本也会显示在**使用情况**中。 Anthropic 仍然收取订阅费用。

## 查看支出

在 **策略** 选项卡上，检查 **模型提供商** 列以验证每个支出限额的提供商选择。 **使用情况**列显示支出（以美元为单位）以及占每个上限的百分比。选择列标题以按所用上限的百分比对策略进行排序。要仅列出支出限额，请按类型过滤表格。该表隐藏 [child policies](#defaults-vs-granular-policies)，当前窗口中没有支出。要显示它们，请选择“**显示 *N* 个未使用的子策略**”。

要按用户、API 密钥、模型或请求标头分析一段时间内的支出，请使用 **使用情况** 选项卡。有关更多信息，请参阅[Monitor LLM Gateway activity](/langsmith/llm-gateway-monitoring)。

## 另请参阅

* [Header-based policies](/langsmith/llm-gateway-header-policies)：通过自定义请求标头分割上限，以便每个标头值都有自己的限制。
* [Data policies](/langsmith/llm-gateway-data-policy)：在成本控制的同时添加数据策略。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/llm-gateway-spend-policies.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。