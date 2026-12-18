<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Data purging for compliance | https://docs.langchain.com/langsmith/data-purging-compliance -->

# 数据清除以确保合规性

设置 LangSmith 跟踪保留期，关闭组织或工作区的延长保留，并删除跟踪和数据集示例。

本指南涵盖了LangSmith中存储的数据的保留和删除控制。

## 数据保留

LangSmith 提供自动数据保留功能，以帮助合规性和存储管理。在以下级别配置数据保留：

* **组织级别**：设置默认保留层或[disable extended retention across all workspaces](#disable-extended-retention-for-an-organization)。
* **工作区级别**：具有所需权限的企业客户可以将延长保留设置为工作区默认值并自定义保留期限。参见[Customize extended retention policy](#customize-extended-retention-policy)。
* **环境级别**：具有所需权限的客户可以为每个[agent environment](/langsmith/agent-environments)设置默认保留层，在基本保留或扩展保留之间进行选择。参见[Change default retention for an environment](/langsmith/billing#change-default-retention-for-an-environment)。在自托管中，管理员可以打开每个项目的保留，以便项目可以使用自己的延长期限。参见[Project-level extended retention for self-hosted](#project-level-extended-retention-for-self-hosted)。

云、BYOC、自托管各层级的保留期限请参见[Retention periods](/langsmith/usage-and-billing#retention-periods)。

## 自定义延长保留策略

> [!注意]
>
> 此功能适用于 [Enterprise](/langsmith/pricing-plans) 计划客户。对于[self-hosted](/langsmith/self-hosted)企业客户，请参阅[workspace-level configuration section](#workspace-level-extended-retention-for-self-hosted)。[Enterprise](/langsmith/pricing-plans) 客户可以自定义[workspace](/langsmith/administration-overview#workspaces) 级别跟踪的延长数据保留期限，以满足特定的合规性要求。您可以选择的持续时间取决于您的托管选项。参见[Retention periods](/langsmith/usage-and-billing#retention-periods)。

> [!注意]
>
> 对保留期限的更改仅适用于新跟踪。现有痕迹不受影响。

### 配置延长保留

组织保留变更需要`organization:retention:manage`，包含在组织管理员和操作员角色中。工作空间保留更改需要`workspaces:retention:manage`或`workspaces:manage`，加上`organization:retention:manage`。有关完整权限参考，请参阅[Organization and workspace operations](/langsmith/organization-workspace-operations)。

> [选项卡] 用户界面
>
> 在[LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-data-purging-compliance)中：
>
> 1. 导航至页面底部的**设置**。
> 2. 选择 **组织** > **使用限制** > **工作空间**。
> 3. 在列表中找到您要配置的工作区。
> 4. 单击该工作区的 **数据保留策略** 列下的值。
> 5. 在该工作区的对话框中，从 **扩展 - 保留所有跟踪** 下拉列表中选择一个时间段。下拉列表列出了[durations available for your hosting option](/langsmith/usage-and-billing#retention-periods)。
> 6. 单击“**保存**”。> [选项卡] API
>
> 读取当前设置：
>
> **组织级别** (`organization:read`)
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> curl -X GET "https://api.smith.langchain.com/api/v1/orgs/ttl-settings" \
>   -H "x-api-key: YOUR_API_KEY"
> ```
>
> **工作区级别** (`workspaces:read`)
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> curl -X GET "https://api.smith.langchain.com/api/v1/ttl-settings" \
>   -H "x-api-key: YOUR_API_KEY"
> ```
>
> 要更新保留期，请将跟踪的 `resource_type` 设置为 `"run"`，并将 `ttl_days` 设置为 [durations available for your hosting option](/langsmith/usage-and-billing#retention-periods) 之一。
>
> **组织级别** (`organization:retention:manage`)
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> curl -X PUT "https://api.smith.langchain.com/api/v1/orgs/ttl-settings" \
>   -H "x-api-key: YOUR_API_KEY" \
>   -H "Content-Type: application/json" \
>   -d '{"resource_type": "run", "ttl_days": 90}'
> ```
>
> **工作区级别**（`workspaces:retention:manage` 或 `workspaces:manage`，加上 `organization:retention:manage`）
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> curl -X PUT "https://api.smith.langchain.com/api/v1/ttl-settings" \
>   -H "x-api-key: YOUR_API_KEY" \
>   -H "Content-Type: application/json" \
>   -d '{"resource_type": "run", "ttl_days": 90}'
> ```

### 自托管的工作区级别延长保留

自托管 [Enterprise](/langsmith/pricing-plans) 客户还可以使用工作区级别的扩展保留配置，而不是系统范围的 TTL 设置。这可以更精细地控制不同工作区的数据保留，而无需更改环境变量。

> [!警告]
>
> 如果您使用 Blob 存储，则**必须**为您配置的每个自定义保留期添加生命周期规则。例如，将工作区设置为 90 天保留意味着 Blob 数据将写入 `ttl_90d/` 前缀，这需要自动清理匹配的生命周期规则。有关详细信息和示例，请参阅[blob storage TTL configuration](/langsmith/self-host-blob-storage#custom-retention-prefixes)。

要为自托管部署配置此功能，请参阅[self-hosted TTL documentation](/langsmith/self-host-ttl)了解旧系统范围的方法或联系[support](https://support.langchain.com)。

在自托管中，您的管理员选择用户可以选择的时间段。参见[Choose the extended retention periods users can pick](/langsmith/self-host-ttl#choose-the-extended-retention-periods-users-can-pick)。### 自托管的项目级延长保留

> [!注意]
>
> 每个环境的延长保留需要 LangSmith v0.18.0 或更高版本，并且默认情况下处于禁用状态。要启用它，请参阅[Requirements](/langsmith/self-host-ttl#requirements)。

自托管客户还可以为每个代理环境设置延长保留时间，与工作区的时间相同。没有自己的周期的环境使用工作空间周期。

当工作区[disables extended trace retention](#disable-extended-trace-retention)时，其代理环境中的新跟踪使用基本保留，即使环境有自己的延长周期也是如此。

要设置它，请选择您的代理，转到 **跟踪**，然后选择环境。单击顶部栏中的“**保留**”，选择“**扩展**”，然后选择一个时间段，或“**工作空间默认**”以遵循工作空间。通过API，将`longlived_ttl_days`设置为`PATCH /api/v1/sessions/<tracer-session-id>`，使用环境的`tracer_session_id`，或将其设置为`null`以再次跟随工作区。

延长环境的期限需要`projects:increase-trace-tier`许可。缩短它需要`projects:decrease-trace-tier`。将环境重置为工作区默认值可能需要其中之一，具体取决于工作区时间是更长还是更短。参见[RBAC permissions](/langsmith/rbac)。

新时期仅适用于更改后摄入的痕迹。现有的痕迹保留了它们被书写的时期。在基础项目中，跟踪升级为延长保留时间，例如在反馈后，使用工作空间期限。 UI 不会为 Base 项目设置期限，但 API 可以。具有自己的 `longlived_ttl_days` 的 Base 项目会将该周期应用于其升级的跟踪。

如果管理员在项目保存自己的期间后关闭每个项目的保留，则这些项目将再次使用工作区期间。

## 禁用扩展跟踪保留

保留限制会阻止新跟踪和新升级请求的延长保留。您可以为组织或单个工作区设置一个。使用它可以在基础保留中保留新的痕迹，而无需禁用反馈或评估。默认情况下允许延长保留时间。

> [!注意]
>
> 这些控件适用于 [Enterprise](/langsmith/pricing-plans) 计划客户。组织级别限制不适用于自托管 LangSmith。
>
> 工作区级别限制需要自托管 LangSmith Helm 图表版本 0.18.0 或更高版本。较旧的数据平面可能不会显示工作区切换。

更改任一限制都需要`organization:retention:manage`，授予[Organization Admins and Operators](/langsmith/rbac#organization-roles)。仅工作区管理员角色不会授予此权限。### 禁用组织的延长保留

组织限制适用于所有当前和未来的工作区。当它处于活动状态时，任何工作区都不能允许延长保留时间。如果您为组织重新启用延长保留，则具有自身限制的工作区仍将受到限制。

要禁用整个组织的延长保留：

1. 在[LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-data-purging-compliance)中，转到**设置** > **组织** > **数据保留**。
2. 关闭**扩展跟踪保留**。

### 禁用工作区的延长保留

要禁用工作区的延长保留：

1. 转至 **设置** > **组织** > **使用限制** > **工作区**。
2. 选择工作区的**数据保留策略**。
3. 打开**禁用扩展跟踪保留**。
4. 单击“**保存**”。

### 禁用延长保留的效果

当任一限制处于活动状态时：* **新跟踪**：使用基本保留，即使环境保存的默认值已扩展。
* **保留升级**：新请求不会扩展跟踪，包括现有的基本保留跟踪。反馈、评估和其他自动化操作将继续进行，但不会延长保留时间。
* **环境默认值**：您无法将新环境默认值设置为扩展或将基本默认值更改为扩展。现有的扩展默认值仍然保存，但不适用于新轨迹。
* **现有扩展痕迹**：保留其到期日期。该限制不会缩短它们的保留时间或删除它们。
* **保存的首选项**：规则和评估器的环境默认值和保留首选项保持不变。当这两个限制均未激活时，这些设置将再次应用。

> [!警告]
>
> 更改需要一些时间才能通过缓存的设置传播。之前接受的升级（包括排队或重试的工作）在保存后仍然可以完成。此设置不是立即或追溯删除控制。

此限制独立于 [retention durations](#customize-extended-retention-policy)、[environment defaults](/langsmith/billing#change-default-retention-for-an-environment) 以及个人规则或评估者选择退出。与[extended-retention usage limit](/langsmith/usage-and-billing#side-effects-of-extended-data-retention-traces-limit)不同，它可以让反馈和评估继续进行，而无需延长保留时间。版本 0.16.0 及更高版本中的自托管部署 [do not track long-lived trace usage](/langsmith/granular-usage)。 **仅长期存在**过滤器始终显示零结果，因此它不验证此限制。

## 跟踪删除

您可以使用 API 通过提供跟踪 ID 及其相应的会话 ID 列表（每个请求最多 1000 个跟踪）来删除特定跟踪。

更多详情请参阅[API spec](/langsmith/smith-api/run/delete-runs)。

> [!警告]
>
> 所有跟踪删除都将删除所有数据存储中的反馈、聚合和统计等相关实体。

### 删除时间线

跟踪删除是在非高峰使用时间进行的，并且不是即时的。 SmithDB 可能会立即使跟踪变得不可查询。大多数删除都会在 6 小时或更短的时间内得到强化。要确认删除，请再次查询数据以验证其是否已被删除。

### 删除特定痕迹

要根据跟踪 ID 从单个会话中删除特定跟踪：

> [!注意]
>
> `session_id` 是保存您尝试删除的跟踪的代理环境的 `tracer_session_id`。选择您的代理，转到**跟踪**，然后选择环境。单击环境名称旁边的 **ID** 徽章并复制 **跟踪项目 ID**。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X POST "https://api.smith.langchain.com/api/v1/runs/delete" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "trace_ids": ["trace-id-1", "trace-id-2", "trace-id-3"],
    "session_id": "session-id-1"
  }'
```

## 删除示例您可以通过我们的 API 自助删除数据集示例，该 API 根据您的数据保留需求支持软删除和硬删除方法。

> [!警告]
>
> 硬删除将从整个数据集历史记录中指定示例的所有版本中永久删除输入、输出和元数据。

### 删除示例分为两步

对于批量操作，示例删除遵循两步过程：

#### 1. 通过元数据搜索示例

查找工作区中所有数据集具有匹配元数据的所有示例。

[GET /examples](/langsmith/smith-api/examples/read-examples)

* `as_of` 必须明确指定为时间戳。仅返回 `as_of` 日期之前创建的示例

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X GET "https://api.smith.langchain.com/api/v1/examples?as_of=2024-01-01T00:00:00Z" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "metadata": {
      "user_id": "user123",
      "environment": "staging"
    }
  }'
```

这将返回工作区中所有数据集的元数据中具有 `user_id: "user123"` **或** `environment: "staging"` 的示例。

#### 2. 硬删除示例

获得示例 ID 后，发送删除请求。这将使该示例的所有版本的数据集的输入、输出和元数据清零。

[POST /v1/platform/datasets/examples/delete/](/langsmith/smith-api/examples/hard-delete-examples)

* 在请求正文中指定 `example_ids`（示例 ID 列表）和 `hard_delete`（布尔值）

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X POST "https://api.smith.langchain.com/v1/platform/datasets/examples/delete/" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "example_ids": ["example-id-1", "example-id-2", "example-id-3"],
    "hard_delete": true
  }'
```

### 删除类型

#### 软删除（默认）* 在数据集中创建具有 NULL 输入/输出的逻辑删除条目
* 保留历史数据并维护数据集版本控制
* 只影响当前版本的数据集

#### 硬删除

* 从所有数据集版本中永久删除输入、输出和元数据
* 当合规性要求所有版本均清零时，完成数据删除
* 在请求体中设置`"hard_delete": true`

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/data-purging-compliance.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。