<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Attribute-based access control | https://docs.langchain.com/langsmith/abac -->

# 基于属性的访问控制

使用基于角色的访问控制构建的访问策略，根据资源标签、根运行元数据和根运行所有者授予或限制对LangSmith资源的访问权限。

基于属性的访问控制 (ABAC) 允许组织管理员根据资源的属性授予或限制对 LangSmith 资源的访问权限。

它建立在 [role-based access control (RBAC)](/langsmith/rbac) 之上。角色授予整个工作区的权限，例如读取每个项目。访问策略将该权限缩小或扩展到属性匹配的资源，例如标记为`Environment=Development`的项目。

访问策略可以匹配三种属性：

* **资源标签** (`resource_tag_key`)：项目、数据集、提示和其他工作区资源上的 [resource tags](/langsmith/set-up-resource-tags)。
* **根运行元数据** (`root_run_metadata`)：每个跟踪的根运行的元数据。使用它来控制用户可以在项目中读取哪些跟踪。详情请参阅[Control trace access with root run metadata](#control-trace-access-with-root-run-metadata)。
* **根运行所有者** (`root_run_ls_user_id`)：发送每个跟踪的根运行的 LangSmith 用户。使用它可以仅向用户显示他们自己在项目中的痕迹。详情请参阅[Control trace access by root run owner](#control-trace-access-by-root-run-owner)。> [!注意]
>
> ABAC 适用于企业计划。如果您对此功能感兴趣，[contact our sales team](https://www.langchain.com/contact-sales)。其他计划默认为所有用户使用管理员角色。

## 开始之前

您必须拥有：

* **为您的组织启用 ABAC**：在 LangSmith 云上，ABAC 是企业计划的一部分。对于自托管部署，请检查[ABAC is enabled by default](#enable-abac-on-a-self-hosted-deployment)。
* **管理策略的权限**：创建、编辑或删除策略需要`organization:access-control:manage`，[Organization Admins](/langsmith/rbac#organization-admin)和[Organization Operators](/langsmith/rbac#organization-operator)持有。
* **资源标签**：对于基于标签的条件，工作区中的[set up resource tags](/langsmith/set-up-resource-tags)。仅使用根运行元数据或根运行所有者条件的策略不需要资源标签。
* **API 凭据**：要使用 API 管理策略，请使用具有 `organization:access-control:manage` 的用户的个人访问令牌 (PAT)，或具有组织管理员权限的组织范围的服务密钥。将请求发送到您的 API URL。对于 LangSmith 云，在 [Region URLs](/langsmith/cloud-regions#region-urls) 中找到您所在区域的 API URL。对于自托管部署，请使用 `https://<your-langsmith-domain>/api`。

## 在自托管部署上启用 ABAC[self-hosted](/langsmith/self-hosted) 部署上的 ABAC 需要 Helm 图表版本 0.11.28 或更高版本。从图表版本 0.13.38 开始，LangSmith 默认为非个人组织启用 ABAC。您需要执行的操作取决于您的图表版本：

|图表版本| ABAC默认|优先级|行动|
| - | - | - | - |
| 28 年 11 月 37 日 13 日 |关闭 |组织设置|为特定组织启用它或设置部署默认值。 |
| 0.13.38 至 0.15.x |上 |组织设置|如果某个组织禁用了 ABAC，请为该组织启用它。 |
| 0.16.0 或更高版本 |上 |部署默认 |没有任何。 |

在 0.16.0 之前的图表版本上，使用以下选项之一来启用 ABAC。在 0.16.0 或更高版本中，部署默认值适用于每个非个人组织，并且每个组织的设置不起作用。

* **为特定组织启用**：针对您的 LangSmith PostgreSQL 数据库运行以下命令，将 `<organization_id>` 替换为从 UI 中的组织设置页面复制的 ID：

  ```sql theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
  UPDATE organizations SET config = config || '{"can_use_abac": true}' WHERE id = '<organization_id>' AND NOT is_personal;
  ```

* **设置部署默认值**：将以下环境变量添加到您的`values.yaml`：

  ```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
  commonEnv:
    - name: DEFAULT_ORG_FEATURE_CAN_USE_ABAC
      value: "true"
  ```在这些图表版本上，部署默认值不会覆盖已具有显式 ABAC 设置的组织。要更改该组织，请使用每个组织选项。

  此设置对个人组织没有影响，因为未为其启用 [RBAC](/langsmith/rbac)。

## 访问策略结构

访问策略回答两个不同的问题：

|问题 |在哪里设置 |
| - | - |
| **谁的访问权限发生变化？** |将策略附加到工作区角色或用户组。 LangSmith 检查具有该角色或该组中人员的策略。 |
| **他们可以访问什么？** |设置效果（**允许**或**拒绝**）并添加规则。每个规则都会选择一个权限以及标识其适用的资源的条件。 |

例如，人员团队将其代理的跟踪发送到标记为 `Team=People` 的项目，并且只有该团队批准的潜在客户才能阅读它们。团队将潜在客户放入用户组中，并向该组附加 **允许** 策略，该策略会响应其访问权限更改。该策略的 `runs:read` 规则与 `Team=People` 标签匹配，该标签回答他们可以访问的内容。允许策略仅添加访问权限。角色已授予 `runs:read` 的成员仍然可以读取人员团队的痕迹。要将它们排除在外，请参阅[Limit trace access to approved team leads](/langsmith/user-management#limit-trace-access-to-approved-team-leads)。

在 API 中，访问策略是一个带有效果和一个或多个条件组的 JSON 对象。您可以在创建工作区角色时包含它：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "name": "Policy Name",
  "description": "Optional description",
  "effect": "allow | deny",
  "condition_groups": [
    {
      "permission": "projects:read",
      "resource_type": "project",
      "conditions": [
        {
          "attribute_name": "resource_tag_key",
          "attribute_key": "Environment",
          "operator": "equals",
          "attribute_value": "Production"
        }
      ]
    }
  ],
  "role_ids": ["<role-uuid>"]
}
```

###效果

`effect` 确定条件匹配时会发生什么：

* **`allow`**：条件匹配时授予访问权限。
* **`deny`**：条件匹配时阻止访问。

> [!注意]
>
> 拒绝策略始终优先。如果允许和拒绝策略均匹配，则访问将被拒绝。

### 条件组

`condition_groups`数组包含一个或多个条件组。 LangSmith 使用 **OR 逻辑** 评估多个条件组。如果有任何组匹配，则应用该策略。

每个条件组都有以下字段：

* **`permission`**：该组适用的权限。
* **`resource_type`**：要匹配的资源类型。
* **`conditions`**：条件数组，在组内使用 **AND 逻辑** 进行评估。

#### 条件组限制

默认情况下，API 允许每个访问策略最多 100 个条件组，每个条件组最多 5 个条件。这些限制分别适用于每项保单。在自托管 LangSmith 上，API 限制适用于整个部署。要更改它们，请通过 Helm 值中的 `platformBackend.deployment.extraEnv` 在平台后端设置 `MAX_CONDITION_GROUPS_PER_ACCESS_POLICY` 和 `MAX_CONDITIONS_PER_CONDITION_GROUP`：

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
platformBackend:
  deployment:
    extraEnv:
      - name: MAX_CONDITION_GROUPS_PER_ACCESS_POLICY
        value: "200"
      - name: MAX_CONDITIONS_PER_CONDITION_GROUP
        value: "10"
```

有关`extraEnv`的工作原理，请参阅[Configure environment variables in the Helm chart](/langsmith/self-host-environment-variables)。

如果您需要更多组，请将它们拆分到附加到同一角色的策略中。

#### 资源类型和权限

|资源类型|支持的权限 |
| - | - |
| `project` | `projects:read`、`projects:update`、`projects:delete`、`runs:read`、`runs:read-inputs`、`runs:read-outputs`、`runs:share`、`runs:delete`、`projects:increase-trace-tier`、`projects:decrease-trace-tier` |
| `prompt` | `prompts:read`、`prompts:update`、`prompts:delete`、`prompts:share`、`prompts:tag` |
| `dataset` | `datasets:read`、`datasets:update`、`datasets:delete`、`datasets:share`、`datasets:download`、`datasets:clone` |
| `deployment` | `deployments:read`、`deployments:update`、`deployments:delete` |
| `queues` | `annotation-queues:create`、`annotation-queues:delete`、`annotation-queues:read`、`annotation-queues:update` |
| `mcp_server` | `mcp-servers:read`、`mcp-servers:invoke`、`mcp-servers:update`、`mcp-servers:delete`。参见[Fleet tool access control](/langsmith/fleet/access-and-oversight#tool-access-control)。 |
| `fleet_integration` | `mcp-servers:read`，`mcp-servers:invoke`。参见[Fleet tool access control](/langsmith/fleet/access-and-oversight#tool-access-control)。 |

某些资源类型的评估方式不同：* **运行**：运行没有自己的标签。运行权限（`runs:read`、`runs:read-inputs`、`runs:read-outputs`、`runs:create`、`runs:share`、`runs:delete`）根据父项目的标签进行评估。输入输出权限如何影响响​​应，请参考[Control access to run inputs and outputs](#control-access-to-run-inputs-and-outputs)。
* **代理环境**：`project` 资源类型涵盖代理环境。它的策略分别适用于每个[environment](/langsmith/agent-environments)，而不适用于整个代理。
* **数据集克隆**：克隆将示例从源数据集复制到目标数据集。 LangSmith 检查 `datasets:clone` 两次，一次针对每个数据集的标签。策略必须在两个数据集上授予`datasets:clone`。

#### 条件

`conditions`数组中的每个条件都有以下字段：

* **`attribute_name`**：`resource_tag_key`匹配资源标签，`root_run_metadata`匹配根运行元数据，或`root_run_ls_user_id`匹配根运行所有者。
* **`attribute_key`**：要匹配的标签键或元数据键，例如`Environment`或`Application`。对于 `root_run_ls_user_id`，请使用空字符串。
* **`operator`**：比较运算符。
* **`attribute_value`**：要比较的值。

以下运算符适用于`resource_tag_key` 条件。 `root_run_metadata`和`root_run_ls_user_id`条件仅支持`equals`。其规则请参阅[Control trace access with root run metadata](#control-trace-access-with-root-run-metadata)和[Control trace access by root run owner](#control-trace-access-by-root-run-owner)。

#### 运算符|操作员|描述 |
| - | - |
| `equals` |精确匹配（区分大小写）|
| `not_equals` |值不同（区分大小写）|
| `equals_ignore_case` |精确匹配（不区分大小写）|
| `not_equals_ignore_case` |值不同（不区分大小写）|
| `matches` |与 `*` 和 `?` 通配符匹配的 Glob 模式 |
| `not_matches` |当值与全局模式不匹配时匹配 |

#### `_if_exists` 变体

每个运算符都有一个 `_if_exists` 变体，当标签键不存在时默认匹配，或者当标签存在时正常评估条件：

|操作员|描述 |
| - | - |
| `equals_if_exists` |完全匹配（区分大小写），或者如果标签键不存在 |
| `not_equals_if_exists` |值不同（区分大小写），或者标签键不存在 |
| `equals_ignore_case_if_exists` |完全匹配（不区分大小写），或者如果标签键不存在 |
| `not_equals_ignore_case_if_exists` |值不同（不区分大小写），或者如果标签键不存在 |
| `matches_if_exists` |全局模式匹配，或者如果标签键不存在 |
| `not_matches_if_exists` |当值与全局模式不匹配或标记键不存在时匹配 |

> [!提示]
>
> 在 **允许** 策略中，`_if_exists` 变体授予对匹配条件或不具有指定标签键的资源的访问权限。在“拒绝”策略中，它们会阻止匹配条件或不具有标签键的资源。### 角色

`role_ids` 数组指定策略适用于哪些工作区角色。 LangSmith 在用户在组织中担任该角色的任何位置（包括通过用户组）评估策略。

创建策略时，可以将策略附加到 [workspace roles](/langsmith/rbac#workspace-roles)（内置或 [custom](/langsmith/rbac#custom-roles)），或者稍后在 UI 中或使用 API 附加。

保单也可以附加到[user groups](/langsmith/user-groups#access-policies)。用户组的策略适用于该用户组可以访问的工作区中的成员。

要从身份提供商自动将用户配置为角色，请参阅 [SCIM](/langsmith/user-management#set-up-scim-for-your-organization)。

## 管理访问策略

使用可视化编辑器或[LangSmith API](/langsmith/smith-api/access_policies/list-access-policies)管理组织设置中的访问策略。两者都需要`organization:access-control:manage`。

### 在 UI 中创建访问策略

在可视化编辑器中，每个**规则**对应一个[condition group](#condition-groups)。

创建访问策略：1. 转至 **设置** > **组织** > **访问策略 (ABAC)**。
2. 在**策略**选项卡上，单击**创建策略**。
3. 输入 **名称** 和可选的 **说明**。
4. 将**效果**设置为**允许**或**拒绝**。
5. 单击“**添加规则**”，然后选择“**资源类型**”和“**权限**”。
6. 单击“**添加条件**”，然后选择条件源：
   * **资源标签**：输入 **标签键**、运算符和 **标签值**。在保单中使用它们之前[Create the resource tags](/langsmith/set-up-resource-tags)。
   * **根运行元数据**：首先选择**项目**作为**资源类型**，并选择`runs:read`、`runs:read-inputs`或`runs:read-outputs`作为**权限**。输入**元数据键**和**元数据值**。运算符固定为`equals`，**元数据值**预填充`${user.ls_user_id}`，与当前用户匹配。将其替换为文字值以匹配固定值。有关要求和示例，请参阅[Create a root run metadata policy in the UI](#create-a-root-run-metadata-policy-in-the-ui)。* **根运行所有者**：仅在允许策略中使用此源。首先选择**项目**作为**资源类型**，并选择`runs:read`、`runs:read-inputs`或`runs:read-outputs`作为**权限**。运算符固定为`equals`，**LangSmith用户ID**预填为`${user.ls_user_id}`，与当前用户匹配。将其替换为特定的 LangSmith 用户 ID 以匹配该用户的痕迹。例如，请参阅[Show users only their own traces](#show-users-only-their-own-traces)。
7. 单击“**保存条件**”，添加更多条件，然后单击“**添加规则**”返回到策略编辑器。规则中的所有条件都必须匹配，并且多个规则使用 OR 逻辑。
8. （可选）设置[end time](#set-an-end-time)以使策略过期。
9. （可选）在“**角色**”下，单击“**添加**”。选择工作区角色并单击“**添加角色**”。您可以在添加之前检查每个角色的权限。如果您跳过此步骤，则在将策略附加到角色或[user group](/langsmith/user-groups#access-policies)之前，该策略不会生效。
10. 要完成，请单击 **创建策略**。

> [!提示]
>
> 要将策略改为 JSON，请单击策略编辑器中 **UI** 旁边的 **JSON 编辑器** 图标 ()。 JSON 编辑器显示了迄今为止在 [access policy structure](#access-policy-structure) 中构建的策略。

### 编辑或删除访问策略在 **策略** 选项卡上，使用策略的 **操作** 列中的图标。要编辑策略（包括附加或分离角色），请单击其编辑图标，进行更改，然后单击 **保存更改**。要删除策略，请单击其删除图标，输入策略名称进行确认，然后单击**删除**。

> [!警告]
>
> 删除策略会删除其角色和用户组附件。删除拒绝策略可能会授予访问权限。删除允许策略可能会删除访问权限。

### 设置结束时间

> [!注意]
>
> 保单结束时间可在LangSmith Cloud 上查看，包括[BYOC](/langsmith/byoc)。自托管 LangSmith 支持 [Helm chart version 0.19.0-rc.26](https://github.com/langchain-ai/helm/releases/tag/langsmith-0.19.0-rc.26) 或更高版本的结束时间。

结束时间使允许或拒绝策略暂时。过期后，其他策略和 RBAC 权限仍然决定访问权限。 LangSmith 保留策略及其附件，并在 UI 中将其标记为**已过期**。

在策略编辑器中，在 UI 或 JSON 模式下将 **结束时间** 设置为未来的日期和时间。要延长过期策略，请编辑策略并选择新的未来时间。要使其永久化，请清除**结束时间**并保存。在 API 中，当您使用 [create](/langsmith/smith-api/access_policies/create-an-access-policy) 或 [update](/langsmith/smith-api/access_policies/update-an-access-policy) 策略时，将可选的 `expires_at` 字段设置为未来的 RFC 3339 时间戳。更新时省略该字段以使结束时间保持不变。发送`null`删除结束时间。如果您创建的策略没有结束时间，则该策略永远不会过期。

默认情况下，策略过期后最多可以继续影响访问一分钟。对现有结束时间的更改可能需要大约两分钟才能生效。

在 BYOC 部署中，尚未升级为支持结束时间的数据平面可以继续强制执行附加到角色的过期策略长达一个小时。

### 将策略附加到用户组

[User Groups](/langsmith/user-groups) 不要创建策略。他们附加现有的：

* 将策略附加到用户组需要`organization:user-groups:manage-policies`。
* 工作区管理员可以将现有策略作为工作区中的 [workspace-only policy](/langsmith/user-groups#add-workspace-only-members-and-policies) 附加到用户组，并使用 `workspaces:user-groups:manage-policies`。

## ABAC 如何与 RBAC 配合使用

在确定对资源的访问权限时，会同时考虑[RBAC](/langsmith/rbac)权限和ABAC策略：

* ABAC **拒绝** 策略会覆盖 RBAC 权限。
* ABAC **允许** 策略即使没有 RBAC 权限也可以授予访问权限。
* 如果没有 ABAC 策略匹配，系统将回退到 RBAC。当用户属于[user groups](/langsmith/user-groups)时，LangSmith会从用户角色和每个用户组一起评估权限和策略。来自任何来源的匹配拒绝策略仍会阻止访问。

访问模型取决于为组织启用的功能：

|启用 RBAC | ABAC 已启用 |行为 |
| - | - | - |
| ✗ | ✗ |所有工作区成员都具有管理员级别访问权限 |
| ✓ | ✗ |标准RBAC（基于角色权限的访问） |
| ✓ | ✓ | RBAC + ABAC（细粒度、基于属性的访问控制）|

当 RBAC 和 ABAC 均启用时，每个请求将按如下方式解析：

| RBAC 许可 |允许策略匹配 |拒绝策略匹配 |结果 |
| - | - | - | - |
| ✓ | ✓ | ✗ | **允许** |
| ✓ | ✗ | ✗ | **允许**（RBAC 后备）|
| ✓ | ✓ | ✓ | **被拒绝**（否认获胜）|
| ✓ | ✗ | ✓ | **被拒绝**（否认获胜）|
| ✗ | ✓ | ✗ | **允许**（ABAC 授予访问权限）|
| ✗ | ✗ | ✗ | **被拒绝** |
| ✗ | ✓ | ✓ | **被拒绝**（否认获胜）|

## 控制对运行输入和输出的访问

`runs:read` 控制用户是否可以看到跑步。 `runs:read-inputs` 和 `runs:read-outputs` 控制用户是否可以看到运行的输入和输出。消息和轨迹视图两者都需要。这些权限的策略使用`resource_type: "project"`并评估每个运行的父项目的标签。使用它们隐藏敏感项目中的输入、输出或两者，同时保持工作区中的其他项目不变。 RBAC 和 ABAC 组合这些权限的方式与组合任何其他权限的方式相同，如 [How ABAC works with RBAC](#how-abac-works-with-rbac) 中所述。例如，请参阅[Hide run inputs and outputs in sensitive projects](#6-hide-run-inputs-and-outputs-in-sensitive-projects)。

这些权限还接受根运行元数据和根运行所有者条件，这些条件仅在允许策略匹配的跟踪上授予输入和输出。规则请参考[Control trace access with root run metadata](#control-trace-access-with-root-run-metadata)。

## 使用 root 运行元数据控制跟踪访问

`root_run_metadata` 条件根据每个跟踪的根运行元数据中的键来限制用户可以在项目中读取哪些跟踪。使用它可以隐藏项目中的某些跟踪，或者仅向用户显示为其标记的跟踪，而不将跟踪移动到单独的项目中。

`root_run_metadata` 条件仅在包含 `resource_type: "project"` 且 `permission` 为 `runs:read`、`runs:read-inputs` 或 `runs:read-outputs` 的条件组中有效。它接受以下字段：* **`attribute_key`**：根运行元数据中的顶级密钥。不支持嵌套键，因此键不能包含`.`。
* **`operator`**：仅限`equals`。匹配区分大小写。
* **`attribute_value`**：要匹配的值，或占位符`${user.ls_user_id}`。占位符与发出请求的用户的 `ls_user_id` 匹配。从 [⟦T154⟧](/langsmith/smith-api/auth/get-public-auth-info) 检索该值。使用响应的 `ls_user_id` 字段，该字段不同于 `user_id` 或用户对象的 `id`。

`attribute_key` 和 `attribute_value` 都不能包含双引号或反斜杠，并且每个都限制为 255 个字节。以 `${` 开头的值必须恰好是 `${user.ls_user_id}`。

条件组可以将 `root_run_metadata` 条件与 `resource_tag_key` 条件组合起来。标记条件选择组应用到的项目，元数据条件选择这些项目中的跟踪。组中的所有条件都必须匹配。读取仅适用于`runs:read`条件。仅当其条件涵盖用户可以读取的每个跟踪时，具有跟踪条件的 `runs:read-inputs` 或 `runs:read-outputs` 组才会授予该权限。要显示允许策略授予的跟踪的输入和输出，请为策略 `runs:read-inputs` 和 `runs:read-outputs` 组提供与其 `runs:read` 组相同的条件。输入或输出组的较窄条件拒绝在整个项目中授予该权限。仅针对输入或输出权限具有跟踪条件的拒绝策略也是如此。

条件仅评估根运行，因此跟踪中的所有运行都可见或隐藏在一起。在引入之前在根运行上设置元数据键和值。根运行元数据在摄取后是不可变的，因此您以后无法添加或更改它以使跟踪与策略匹配。如何添加元数据请参考[Add metadata and tags to traces](/langsmith/add-metadata-tags)。

### 在 UI 中创建 root 运行元数据策略> [!注意]
>
> **根运行元数据**选项需要 **项目** 资源类型和 `runs:read`、`runs:read-inputs` 或 `runs:read-outputs` 权限。还必须为您的组织启用根运行元数据条件。此选项在自托管 UI 中不可用；在自托管安装上，请使用 [API](#7-hide-traces-by-root-run-metadata) 创建 root 运行元数据策略。在云上，如果在您选择资源类型和权限后该选项被禁用，请联系您的 LangChain 代表。

以下示例创建一个拒绝策略，该策略隐藏其根运行将 `source` 设置为 `customer` 的跟踪。

创建策略：

1. 打开策略编辑器，如[Create an access policy in the UI](#create-an-access-policy-in-the-ui)的步骤1和2。输入`Hide Customer Traces`作为**名称**，并将**效果**设置为**拒绝**。
2. 单击“**添加规则**”。选择 **项目** 作为 **资源类型**，并选择 `runs:read` 作为 **权限**。
3. 单击 **添加条件** 并将源从 **资源标签** 更改为 **根运行元数据**。
4. 输入 `source` 作为 **元数据密钥**。运算符固定为`equals`。将**元数据值**中预填充的`${user.ls_user_id}`替换为`customer`。
5. 单击“**保存条件**”，然后单击“**添加规则**”。
6. 在 **角色** 下，添加不应看到这些跟踪的工作区角色。单击**创建策略**。这会生成 [Hide traces by root run metadata](#7-hide-traces-by-root-run-metadata) 示例策略。在同一规则中添加资源标签条件，将其限制为特定项目。

对于 [show users only the traces labeled for them](#8-show-users-only-the-traces-labeled-for-them)，请改用 **允许**。将**元数据键**设置为`allowed_ls_user_id`，并保留预填充的`${user.ls_user_id}`作为**元数据值**。将策略附加到没有 `runs:read` 的角色。如果角色具有`runs:read`，则其 RBAC 权限仍授予对其他跟踪的访问权限。

### 元数据条件如何与 RBAC 结合

元数据条件遵循与其他策略相同的优先级：首先应用拒绝策略，然后应用 RBAC，最后应用允许策略。* **拒绝策略**：带有元数据条件的拒绝策略会隐藏匹配的痕迹，而不是阻止整个项目。用户可以访问项目中的其他跟踪。当应用多个拒绝策略时，与其中任何一个匹配的跟踪都会被隐藏。
* **允许策略**：具有元数据条件的允许策略仅在匹配的跟踪上授予 `runs:read`。当应用多个允许策略时，用户可以读取与其中任何一个匹配的跟踪。
* **RBAC**：如果用户的角色授予`runs:read`，则用户可以读取拒绝策略未隐藏的每个跟踪，并且允许策略不起作用。要将角色限制为允许策略匹配的跟踪，请从角色中删除 `runs:read`。

使用服务密钥进行身份验证的请求没有关联的`ls_user_id`，因此使用`${user.ls_user_id}`的条件不匹配。使用个人访问令牌 (PAT) 或登录的浏览器会话进行身份验证的请求具有用户的 `ls_user_id`。有关 PAT 和服务密钥的详细信息，请参阅[API keys](/langsmith/create-account-api-key#api-keys)。

### 元数据条件下的响应

当根运行元数据或所有者条件限制项目中的 `runs:read` 时，LangSmith 会过滤读取用户可以看到的跟踪：* 运行列表、跟踪列表和运行分析会忽略隐藏的跟踪。
* 通过 ID 请求隐藏跟踪或其运行之一返回`404 Not Found`。这包括下载跟踪并打开其消息或轨迹。
* 项目列表省略了项目的运行和反馈统计。
* 创建跟踪或线程的公共链接并比较实验返回`403 Forbidden`。

#### 跟踪条件下的线程

在带有 SmithDB 的 LangSmith Cloud 上，**线程**选项卡列出了至少包含一个您可以读取的跟踪的线程。该列表返回没有预览、跟踪 ID、时间戳或聚合指标的线程 ID。打开线程仅显示您可以读取的迹线，而不显示其原始转数。

通过 API 列出线程时，您可以选择使用 `trace_filter` 缩小结果范围。条件线程列表不支持 `filter`、`tree_filter`、`thread_filter` 和 `sem_filter` 参数。

线程统计信息以及全线程消息和轨迹视图仍然不可用。各个可见痕迹的消息和轨迹仍然取决于您的[input and output permissions](#control-access-to-run-inputs-and-outputs)。旧版查询后端不支持过滤的线程列表或详细信息。在自托管 LangSmith 上，即使使用 SmithDB，图表 0.18.36 也不支持它们。 [Helm chart version 0.19.0-rc.39](https://github.com/langchain-ai/helm/releases/tag/langsmith-0.19.0-rc.39) 或更高版本通过 SmithDB 支持它们。

## 通过 root 运行所有者控制跟踪访问

`root_run_ls_user_id` 条件与发送每个跟踪的根运行的 LangSmith 用户匹配。使用它可以让用户读取他们在共享项目中发送的跟踪，而无需使用元数据标记跟踪或将它们移动到单独的项目中。

> [!注意]
>
> Root 运行所有者条件可在 LangSmith 云上获得。目前还没有 [self-hosted](/langsmith/self-hosted) Helm 图表版本支持它们，并且自托管安装拒绝包含它们的策略。

LangSmith 在摄取根运行时根据发送它的凭证记录所有者：

* **个人访问令牌（PAT）**：所有者是创建令牌的用户。
* **OAuth 登录**：所有者是登录用户。通过 [⟦T200⟧](/langsmith/langsmith-cli#authenticate) 追踪的编码代理（例如 [Claude Code](/langsmith/trace-claude-code#sign-in)）使用此登录。
* **服务密钥**：跟踪没有所有者，并且没有 `root_run_ls_user_id` 条件与其匹配。

从登录浏览器会话发送的跟踪也属于登录用户。所有者来自凭证，而不是来自跟踪的元数据，因此客户端不需要向其跟踪添加任何内容。有关PAT和服务密钥的详细信息，请参阅[API keys](/langsmith/create-account-api-key#api-keys)。

`root_run_ls_user_id` 条件接受以下字段：

* **`attribute_key`**：空字符串。
* **`operator`**：仅限`equals`。
* **`attribute_value`**：占位符`${user.ls_user_id}`，或特定的LangSmith用户ID。占位符与发出请求的用户的 `ls_user_id` 匹配。从响应的 `ls_user_id` 字段中的 [⟦T209⟧](/langsmith/smith-api/auth/get-public-auth-info) 检索用户 ID。

`root_run_ls_user_id` 条件具有以下要求：

* **仅允许策略**：LangSmith 拒绝包含 `root_run_ls_user_id` 条件的拒绝策略。
* **范围**：该条件仅在`resource_type: "project"`和`permission`为`runs:read`、`runs:read-inputs`或`runs:read-outputs`的条件组中有效。
* **组合条件**：条件组可以将`root_run_ls_user_id`条件与`resource_tag_key`和`root_run_metadata`条件组合。组中的所有条件都必须匹配。

所有者条件与 RBAC 的结合方式与允许策略与元数据条件相同，如 [How metadata conditions combine with RBAC](#how-metadata-conditions-combine-with-rbac) 中所述。按照[Responses under metadata conditions](#responses-under-metadata-conditions)中的描述过滤读取。

### 只显示用户自己的痕迹以下示例使一组工作区成员只能访问他们发送的跟踪。它将不授予 `runs:read` 的自定义工作区角色与对每个用户拥有的跟踪授予 `runs:read`、`runs:read-inputs` 和 `runs:read-outputs` 的允许策略相结合。

创建角色和策略需要`organization:access-control:manage`，[Organization Admins](/langsmith/rbac#organization-admin)和[Organization Operators](/langsmith/rbac#organization-operator)持有。

要设置自己的跟踪访问：

1. [Create a custom role](/langsmith/rbac#create-a-custom-role) 具有 **工作空间** 范围。包括`workspaces:read`和`projects:read`。为了让用户发送跟踪，如果跟踪可以创建新项目，还包括 `runs:create` 和 `projects:create`。不包括`runs:read`。如果角色授予`runs:read`，则其用户可以读取每个跟踪，并且允许策略无效。
2. 打开策略编辑器，如[Create an access policy in the UI](#create-an-access-policy-in-the-ui)的步骤1和2。输入`Own Traces Only`作为**名称**，并将**效果**设置为**允许**。
3. 单击“**添加规则**”。为 **资源类型** 选择 **项目**，为 **权限** 选择 `runs:read`。
4. 单击“**添加条件**”并将来源从“**资源标签**”更改为“**根运行所有者**”。将预先填写的`${user.ls_user_id}`保留在**LangSmith用户ID**中。
5. 单击“**保存条件**”，然后单击“**添加规则**”。6. 对`runs:read-inputs` 和`runs:read-outputs` 重复步骤3 到5，因此该策略具有三个条件相同的规则。如果没有这些规则，用户将看到他们的运行，其中输入和输出被遗漏。
7. 在 **角色** 下，添加步骤 1 中的角色。单击 **创建策略**。要将策略附加到[user group](/langsmith/user-groups#access-policies)，请参阅[Attach policies to user groups](#attach-policies-to-user-groups)。
8. [Assign the role](/langsmith/user-management#assign-a-role-to-a-user) 致工作区中的用户。
9. 让每个用户使用自己的 [personal access token](/langsmith/create-account-api-key#create-a-pat-or-service-key) 发送痕迹，或使用 [⟦T237⟧](/langsmith/langsmith-cli#authenticate) 登录。

现在，每个用户在工作区的每个项目中只能读取他们发送的跟踪。角色授予 `runs:read` 的用户（例如工作区管理员）仍会读取所有跟踪。此设置会生成 [Show users only their own traces](#10-show-users-only-their-own-traces) 示例策略。

要将策略限制为特定项目，请为所有三个规则添加相同的资源标签条件，如 [Team traces in production projects](#9-team-traces-in-production-projects) 中。具有此角色的用户在其他项目中看不到任何痕迹。

## 示例场景

### 1. 将注释者限制在其数据集上

允许注释者仅访问为其注释组标记的数据集：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "name": "Annotator Group A Access",
  "effect": "allow",
  "condition_groups": [{
    "permission": "datasets:read",
    "resource_type": "dataset",
    "conditions": [{
      "attribute_name": "resource_tag_key",
      "attribute_key": "Annotation-Group",
      "operator": "equals",
      "attribute_value": "Group-A"
    }]
  }]
}
```

### 2. 阻止敏感数据

拒绝访问包含 PII 的数据集。由于拒绝策略会覆盖允许策略，因此即使具有 RBAC 权限的用户也会阻止访问：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "name": "Block PII Datasets",
  "effect": "deny",
  "condition_groups": [{
    "permission": "datasets:read",
    "resource_type": "dataset",
    "conditions": [{
      "attribute_name": "resource_tag_key",
      "attribute_key": "Contains-PII",
      "operator": "equals",
      "attribute_value": "true"
    }]
  }]
}
```

### 3. 使用通配符进行基于应用程序的访问允许工程师使用 glob 模式访问“聊天机器人”系列中任何应用程序的项目：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "name": "Chatbot Apps Access",
  "effect": "allow",
  "condition_groups": [{
    "permission": "projects:read",
    "resource_type": "project",
    "conditions": [{
      "attribute_name": "resource_tag_key",
      "attribute_key": "Application",
      "operator": "matches",
      "attribute_value": "chatbot-*"
    }]
  }]
}
```

### 4. 客户端和目的隔离（AND 逻辑）

仅当满足两个条件时才授予访问权限 - 数据集用于训练并且属于特定客户端：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "name": "Client Training Data Access",
  "effect": "allow",
  "condition_groups": [{
    "permission": "datasets:read",
    "resource_type": "dataset",
    "conditions": [
      {
        "attribute_name": "resource_tag_key",
        "attribute_key": "Purpose",
        "operator": "equals",
        "attribute_value": "Training"
      },
      {
        "attribute_name": "resource_tag_key",
        "attribute_key": "Client",
        "operator": "equals",
        "attribute_value": "Acme-Corp"
      }
    ]
  }]
}
```

### 5. 使用 `_if_exists` 的客户端数据加上没有 `Client` 标签的资源

顾问没有 RBAC `datasets:read` 权限，但此策略允许他们访问标记为 `Client=Acme-Corp` 的数据集，以及根本没有 `Client` 标签的数据集。用不同客户端标记的数据集（例如，`Client=Other-Corp`）仍然被阻止：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "name": "Acme Consultant Access",
  "effect": "allow",
  "condition_groups": [{
    "permission": "datasets:read",
    "resource_type": "dataset",
    "conditions": [{
      "attribute_name": "resource_tag_key",
      "attribute_key": "Client",
      "operator": "equals_if_exists",
      "attribute_value": "Acme-Corp"
    }]
  }]
}
```

### 6.隐藏敏感项目中的运行输入和输出

让用户继续浏览包含 PII 的项目中的运行，但隐藏运行的输入和输出。每个权限都有自己的条件组，并且使用 OR 逻辑对这些组进行评估。用户仍然需要 `runs:read` 才能查看运行情况：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "name": "Hide PII Run Payloads",
  "effect": "deny",
  "condition_groups": [
    {
      "permission": "runs:read-inputs",
      "resource_type": "project",
      "conditions": [{
        "attribute_name": "resource_tag_key",
        "attribute_key": "Contains-PII",
        "operator": "equals",
        "attribute_value": "true"
      }]
    },
    {
      "permission": "runs:read-outputs",
      "resource_type": "project",
      "conditions": [{
        "attribute_name": "resource_tag_key",
        "attribute_key": "Contains-PII",
        "operator": "equals",
        "attribute_value": "true"
      }]
    }
  ]
}
```

### 7. 通过 root 运行元数据隐藏跟踪

在每个项目中隐藏根运行将 `source` 设置为 `customer` 的跟踪。角色授予 `runs:read` 的用户仍然可以看到所有其他跟踪：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "name": "Hide Customer Traces",
  "effect": "deny",
  "condition_groups": [{
    "permission": "runs:read",
    "resource_type": "project",
    "conditions": [{
      "attribute_name": "root_run_metadata",
      "attribute_key": "source",
      "operator": "equals",
      "attribute_value": "customer"
    }]
  }]
}
```

### 8. 仅向用户显示为他们标记的痕迹仅显示每个用户的根运行将 `allowed_ls_user_id` 设置为该用户的 LangSmith 用户 ID 的跟踪。将此策略附加到不授予 `runs:read` 的角色，因为 RBAC 权限优先于允许策略：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "name": "Traces Labeled for the Caller",
  "effect": "allow",
  "condition_groups": [{
    "permission": "runs:read",
    "resource_type": "project",
    "conditions": [{
      "attribute_name": "root_run_metadata",
      "attribute_key": "allowed_ls_user_id",
      "operator": "equals",
      "attribute_value": "${user.ls_user_id}"
    }]
  }]
}
```

### 9. 生产项目中的团队跟踪

仅在标记为 `Environment=prod` 的项目中，授予对其根运行将 `team` 设置为 `payments` 的跟踪的访问权限。标签条件选择项目，元数据条件选择其中的跟踪：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "name": "Payments Traces in Prod",
  "effect": "allow",
  "condition_groups": [{
    "permission": "runs:read",
    "resource_type": "project",
    "conditions": [
      {
        "attribute_name": "resource_tag_key",
        "attribute_key": "Environment",
        "operator": "equals",
        "attribute_value": "prod"
      },
      {
        "attribute_name": "root_run_metadata",
        "attribute_key": "team",
        "operator": "equals",
        "attribute_value": "payments"
      }
    ]
  }]
}
```

### 10. 只向用户显示他们自己的痕迹

仅向每个用户显示他们使用自己的个人访问令牌或 `langsmith auth login` 登录发送的痕迹。将此策略附加到不授予 `runs:read` 的角色，因为 RBAC 权限优先于允许策略。输入和输出组使用与`runs:read`组相同的条件，因此用户可以看到自己迹线的完整输入和输出。使用服务密钥发送的跟踪没有所有者，因此此策略与它们都不匹配：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "name": "Own Traces Only",
  "effect": "allow",
  "condition_groups": [
    {
      "permission": "runs:read",
      "resource_type": "project",
      "conditions": [{
        "attribute_name": "root_run_ls_user_id",
        "attribute_key": "",
        "operator": "equals",
        "attribute_value": "${user.ls_user_id}"
      }]
    },
    {
      "permission": "runs:read-inputs",
      "resource_type": "project",
      "conditions": [{
        "attribute_name": "root_run_ls_user_id",
        "attribute_key": "",
        "operator": "equals",
        "attribute_value": "${user.ls_user_id}"
      }]
    },
    {
      "permission": "runs:read-outputs",
      "resource_type": "project",
      "conditions": [{
        "attribute_name": "root_run_ls_user_id",
        "attribute_key": "",
        "operator": "equals",
        "attribute_value": "${user.ls_user_id}"
      }]
    }
  ]
}
```

## 在创建时标记资源当 ABAC 策略处于活动状态时，资源将根据其标签进行访问控制。为了确保资源在创建后立即受到保护，您可以使用 `tag_value_ids` 参数直接在创建请求中提供标签。

项目、数据集和提示创建端点（包括分叉和克隆操作）支持此功能。标签在与资源创建相同的数据库事务中以原子方式应用。

有关完整的详细信息和示例，请参阅资源标签指南中的[Tag a resource at creation time](/langsmith/set-up-resource-tags#tag-a-resource-at-creation-time)。

> [!注意]
>
> 如果您依赖 LangSmith SDK 在跟踪提取期间自动创建跟踪项目，则 `tag_value_ids` 参数在该自动创建路径上不可用。为了确保 ABAC 策略从一开始就适用，请在开始跟踪会话之前通过 `POST /api/v1/sessions` 使用所需的 `tag_value_ids` 预先创建项目。

## 故障排除

### 访问被意外拒绝* 检查拒绝策略是否匹配（拒绝始终优先）
* 检查用户是否具有RBAC权限或匹配的允许策略
* 验证资源是否具有预期的标签和值
* 使用 `_if_exists` 运算符的拒绝策略会阻止缺少该标签键的资源
* 对于区分大小写的运算符（`equals`、`not_equals`），检查大小写不匹配
* 一组中有多个条件，所有条件都必须匹配（AND 逻辑）

### 意外授予访问权限

* 检查 RBAC 权限（用户可以通过其角色进行访问）
* 检查允许策略是否太宽泛（例如，使用通配符）
* `_if_exists` 运算符匹配缺少该标签键的资源

### 运行输入或输出丢失

* 检查用户的角色是否授予 `runs:read-inputs` 和 `runs:read-outputs`，或者允许策略是否授予他们运行项目的权限
* 检查 `runs:read-inputs` 或 `runs:read-outputs` 上是否有与项目标签匹配的拒绝策略
* 如果允许策略向他们授予 `root_run_metadata` 或 `root_run_ls_user_id` 条件，请检查这些条件是否与策略的 `runs:read` 规则的条件相匹配
* 消息和轨迹视图返回`403 Forbidden`，除非同时授予这两个权限

### 痕迹丢失或返回`404 Not Found`* 检查是否有与跟踪的根运行元数据匹配的 `root_run_metadata` 条件的拒绝策略
* 如果用户的访问来自具有 `root_run_metadata` 条件的允许策略，请检查 root 运行是否具有元数据键和准确的值，包括大小写
* 条件仅匹配根运行上的顶级键，而不匹配子运行上的元数据
* 对于通过 `root_run_ls_user_id` 条件进行访问，请检查用户是否使用自己的 PAT 或 `langsmith auth login` 登录发送跟踪
* 使用服务密钥发送的跟踪没有所有者，并且永远不匹配 `root_run_ls_user_id` 条件

### 线程或线程详细信息丢失

如果根运行条件限制 `runs:read`，则 **线程** 选项卡仅列出包含您可以读取的跟踪的线程，并且打开线程仅显示这些跟踪。有关支持的部署、过滤器和视图，请参阅[Threads under trace conditions](#threads-under-trace-conditions)。

### 公开分享或实验对比回报`403 Forbidden`

在根运行条件限制`runs:read`的项目中，无法为跟踪或线程创建公共链接并比较实验。参见[Responses under metadata conditions](#responses-under-metadata-conditions)。

### 政策未生效* 确认策略已附加到正确的角色
* 验证用户在工作区中具有该角色
* 检查`resource_type`和`permission`是否与正在访问的资源匹配

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/abac.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。