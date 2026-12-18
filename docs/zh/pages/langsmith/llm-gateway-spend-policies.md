<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Spend policies | https://docs.langchain.com/langsmith/llm-gateway-spend-policies -->

# 支出政策

对整个组织的 LLM 使用设置成本限制，并防止在费用到达提供商之前失控。

> [!注意]
>
> LLM 网关位于[beta](/langsmith/release-stages)。

支出策略定义特定范围（组织、用户组、工作区、用户或 API 密钥）在时间窗口（每月、每周、每天或每小时）内的成本上限。一旦窗口记录的支出达到上限，[LLM Gateway](/langsmith/llm-gateway)就会通过指定阻止策略的`402`响应来阻止进一步的请求：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{"type":"error","error":{"message":"request blocked by gateway policies: <POLICY_NAME>"}}
```

请求完成后，网关会记录请求的成本。超过上限的请求仍然会成功，并且只有后面的请求才会被阻止，因此窗口的支出可能会超过上限。靠近发送的请求可以在第一个请求被记录之前全部通过，因此超调可能大于一个请求。

被阻止的请求可追溯到 LangSmith，并将策略违规记录为元数据，因此您可以查看被阻止的内容以及原因。该违规行为也在 [LangSmith Engine](/langsmith/llm-gateway-traces#triage-policy-violations) 中作为一个问题出现。

默认情况下，按 [Claude subscription](/langsmith/llm-gateway-coding-agents#use-claude-subscription-oauth) 计费的请求不计入支出上限。要计算它们，请参阅[Count Anthropic OAuth spend](#count-anthropic-oauth-spend)。

## 政策维度支出政策的评估从最广泛到最具体。检查所有匹配的策略，如果任何一个返回块，则请求被拒绝。您可以将策略设置为默认策略（对所有用户组、工作区、用户或 API 密钥应用一揽子支出上限）或细化策略（单独限制或对一组实体的限制）。

|范围 |它的上限是什么？示例|
| - | - | - |
| **组织** |组织中所有工作区的总支出| “整个组织每月在 LLM 通话上的花费不能超过 10,000 美元” |
| **用户组** |用户组成员的合并支出，在成员之间共享，而不是每个成员单独的预算 |成员共享群组的支出上限 |
| **工作区** |单个工作区或工作区组内的总支出| “与研发相关的工作空间每月的支出不能超过 2,000 美元”|
| **用户** |单个用户或一组用户的支出（根据 API 密钥的身份解析）| “个人开发者每天的支出不得超过 50 美元”|
| **API 密钥** |通过单个 API 密钥或一组 API 密钥（映射到服务或代理）进行支出 | “客户支持代理密钥累计花费不能超过 500 美元/月”|### 冲突解决

网关首先评估最广泛的范围。较窄的范围只能收紧较宽范围的限制，而绝不会放松。例如，如果组织级政策的支出上限为 10,000 美元/月，工作区级政策的支出上限为 15,000 美元/月，则 10,000 美元的组织上限仍然适用。如果呼叫者属于多个用户组，则每个匹配的组上限与组织和其他适用的上限一起适用。

### 默认值与细化策略

支出政策有两个方面：1. **跨维度求和：** 该范围的总上限。示例：“此工作区的总支出不能超过 5,000 美元/月。”
2. **维度每个成员的默认值：** 适用于某个范围内的每个用户组、工作区、API 密钥或用户的基本限制，除非被覆盖。用户组默认为每个组提供自己的共享预算。示例：“此工作区中的每个 API 密钥的默认上限为 200 美元/月。”网关会在成员第一次发送请求时为每个成员创建一个子策略，并且子策略会根据默认情况跟踪该成员的支出。要为一名成员提供不同的限制，请为该成员创建一项策略。它取代了该成员的默认设置，并且可以设置更高或更低的限制，但它不会解除在更广泛范围内设置的上限。

## 时间窗口期

时间窗口设置支出累计上限的时间段。在每个窗口结束时，记录的支出重置为零：|期间 |重置 |使用案例 |
| - | - | - |
| **每月** |每个月的第一天 |预算调整，总体成本控制 |
| **每周** |每周一午夜 UTC |每周预算|
| **每日** | UTC 午夜 |防止单日成本飙升（例如，编码代理在重试循环中过夜）|
| **每小时** |每小时顶部 |快速抓获逃跑特工 |

> [!提示]
>
> 您可以将多个时间窗口应用于同一范围。例如，工作区可以同时具有 5,000 美元/月的上限和 500 美元/天的上限。两者都是独立执行的。

## 创建支出政策

> [!警告]
>
> 创建和管理策略需要 `organization:gateway:manage` 权限。组织管理员和组织操作员默认拥有它。有关每个组织角色可以执行的操作，请参阅[Organization roles](/langsmith/rbac#organization-roles)。选择用户组也需要`organization:user-groups:read`；有关可用性和设置，请参阅[User Groups](/langsmith/user-groups)。

创建支出政策：1. 转至 **LLM Gateway** > **政策**。
2. 单击**+ 策略**。
3. 在**保单类型**下，选择**支出限额**。
4. 定义**范围**以及政策适用的主体。
5. （可选）对于默认限制，请选择 **通过自定义标头分隔限制** 并输入标头名称（例如 `Customer-Id`），为每个主题和标头值对指定其自己的限制。请求发送标头为`X-Gateway-Customer-Id`。有关更多信息，请参阅[Separate a default limit by header](/langsmith/llm-gateway-header-policies#separate-a-default-limit-by-header)。
6. 设置**支出限额**（以美元为单位）和**期间**（每月、每周、每天或每小时）。
7.（可选）对于按使用量计费的 Claude 订阅，[enable Anthropic OAuth spend tracking](#count-anthropic-oauth-spend)。
8. 单击**创建策略**。

政策立即生效。网关以亚秒级执行延迟对每个传入请求进行评估。

> [!提示]
>
> 支出策略还可以使用自定义请求标头为每个最终客户、租户或成本中心提供独立的上限，而无需为每个最终客户、租户或成本中心颁发单独的 API 密钥。欲了解更多信息，请参阅[Header-based policies](/langsmith/llm-gateway-header-policies)。

## 计算 Anthropic OAuth 支出默认情况下，网关会从支出上限和 **使用情况** 选项卡中排除按 [Claude subscription](/langsmith/llm-gateway-coding-agents#use-claude-subscription-oauth) 计费的请求。对于按使用量计费的订阅，请打开支出政策表单并在**高级** > **订阅设置**下打开**计数 Anthropic OAuth 支出**。对于固定费率订阅，请将其关闭。

> [!注意]
>
> 如果任何匹配的支出上限启用了此设置，则网关会将请求计入每个匹配的支出上限，包括关闭该设置的上限。

计数的请求像任何其他请求一样强制执行：一旦达到匹配的上限，网关就会通过 `402` 响应阻止进一步的订阅请求。它们的成本也出现在**使用**中。 Anthropic 仍然对订阅进行计费。

## 查看支出

在 **政策** 选项卡上，**使用情况** 列显示支出（以美元为单位）以及每个上限的百分比。选择列标题以按所用上限的百分比对策略进行排序。要仅列出支出限额，请按类型过滤表。

该表隐藏了 [child policies](#defaults-vs-granular-policies)，当前窗口中没有支出。要显示它们，请选择“**显示 *N* 个未使用的子策略**”。

要按用户、API 密钥、模型或请求标头分析一段时间内的支出，请使用 **使用情况** 选项卡。欲了解更多信息，请参阅[Monitor LLM Gateway activity](/langsmith/llm-gateway-monitoring)。

## 另请参阅* [Header-based policies](/langsmith/llm-gateway-header-policies)：通过自定义请求标头分割上限，以便每个标头值都有自己的限制。
* [Data policies](/langsmith/llm-gateway-data-policy)：在成本控制的同时添加数据策略。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/llm-gateway-spend-policies.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。