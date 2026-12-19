<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Role-based access control | https://docs.langchain.com/langsmith/rbac -->

# 基于角色的访问控制

有关LangSmith组织和工作区角色、每个角色授予的权限以及如何创建和限制自定义角色的参考。

基于角色的访问控制 (RBAC) 确定谁可以访问您的 LangSmith 组织和 [workspaces](/langsmith/administration-overview#workspaces)，以及他们可以在每个组织中执行哪些操作。

每个用户拥有：

* 适用于整个组织的一个[organization role](#organization-roles)。
* 他们所属的每个工作区都有一个[workspace role](#workspace-roles)。

用户还可以通过 [user groups](/langsmith/user-groups) 接收其他工作区角色。然后，用户将拥有其分配的角色以及该工作区中每个用户组角色的权限。

您可以分配哪些角色取决于您的 [plan](https://langchain.com/pricing)：

* **开发人员**：每个用户都具有组织管理员和工作区管理员角色。
* **加**：所有组织角色均可用。每个工作区成员都具有工作区管理员角色。
* **企业**：所有组织和工作区角色都可用，您可以创建[custom roles](#custom-roles)。要升级，[contact our sales team](https://www.langchain.com/contact-sales)。

> [!注意]
>
> 要设置 RBAC 并分配角色，请参阅[User Management guide](/langsmith/user-management#set-up-access-control)。您的身份提供商还可以通过[SCIM groups](/langsmith/user-management#set-up-scim-for-your-organization)或[SSO Groups Sync](/langsmith/user-management#sso-groups-sync-alternative)自动分配角色。每个操作所需的权限请参见[Organization and workspace operations reference](/langsmith/organization-workspace-operations)。

## 组织角色组织角色控制用户可以在组织中执行的操作，例如管理计费、成员和工作区。它们与[workspace roles](#workspace-roles)分开，后者控制对工作区内资源的访问。无法修改内置组织角色。在企业计划中，您还可以定义 [custom organization roles](#custom-roles)。

|角色 |描述 |可用性 |
| - | - | - |
| [Organization Admin](#organization-admin) |管理组织配置、用户、计费和工作区的完全权限 |所有计划|
| [Organization Operator](#organization-operator) |对工作区和用户进行日常操作的管理访问权限，不包括管理员级别权限 | [Plus and Enterprise](https://langchain.com/pricing) |
| [Organization User](#organization-user) |对组织信息的读取访问权限以及创建个人访问令牌的能力 | [Plus and Enterprise](https://langchain.com/pricing) |
| [Organization Viewer](#organization-viewer) |对组织信息的只读访问权限 | [Plus and Enterprise](https://langchain.com/pricing) |
| [Organization Restricted](#organization-restricted) |无需组织范围内的读取访问权限即可访问工作区 | [Plus and Enterprise](https://langchain.com/pricing) |

### 组织管理员

组织管理员角色拥有管理所有组织配置、用户、计费和工作区的完全权限。

**关键权限**：|许可 |补助金 |
| - | - |
| `organization:manage` |保留传统的广泛组织管理补助金以与旧服务兼容 |
| `organization:settings:manage` |更改组织名称和安全联系人 |
| `organization:members:manage` |根据角色分配规则管理邀请和组织成员 |
| `organization:access-control:manage` |管理角色、限制、访问策略和角色分配 |
| `organization:authentication:manage` |管理 SSO、登录方法和供应配置 |
| `organization:scim-tokens:manage` |创建、更新和删除 SCIM 配置令牌 |
| `organization:security-policy:manage` |管理共享、密钥过期、IP 和模型提供商策略 |
| `organization:billing:read` 和 `organization:billing:manage` |分别读取受保护的账单详细信息并管理账单 |
| `organization:workspaces:manage` |创建工作区 |
| `organization:retention:manage` |管理组织级保留控制 |
| `organization:usage-controls:manage` |管理使用限制、引擎支出限制和评估者支出默认值 |
| `organization:audit-logs:read` |查看审核日志 |
| `organization:charts:read` 和 `organization:charts:manage` |分别读取仪表板定义和管理组织仪表板 |
| `organization:integrations:read` 和 `organization:integrations:manage` |分别读取受保护的集成配置和管理组织集成 |
| `organization:infrastructure:read` 和 `organization:infrastructure:manage` |读取数据平面配置并分别管理数据平面和专用网络 || `organization:engine:read` 和 `organization:engine:manage` |分别读取组织引擎配置和管理引擎启用 |
| `organization:gateway:manage` |管理LLM网关政策|
| `organization:model-price-map:read` 和 `organization:model-price-map:manage` |分别阅读和管理自定义模型定价 |
| `organization:installation-operations:read` 和 `organization:installation-operations:manage` |读取安装诊断并执行安装操作，但须遵守安装限制 |
| `organization:installation-usage:manage` |管理安装使用情况报告，受安装限制 |
| `organization:service-key:manage` |管理服务帐户并删除组织范围内的服务密钥；密钥创建和角色分配有额外的要求 |
| `organization:read` |阅读一般组织信息；受保护的计费、审计、集成和基础设施详细信息需要单独的权限 |
| `organization:pats:create` |创建组织级别[personal access tokens](/langsmith/administration-overview#personal-access-tokens-pats) |
| `organization:pats:read` |查看每个组织成员的个人访问令牌 |
| `organization:pats:manage` |停用、重新激活或删除任何组织成员的个人访问令牌 |

**关键能力**：* 管理 [organization settings](/langsmith/set-up-hierarchy#set-up-an-organization) 和品牌。
* 配置[SSO and authentication methods](/langsmith/user-management#set-up-saml-sso-for-your-organization)。
* 管理 [billing](/langsmith/billing) 和订阅计划。
* 创建和删除工作区。
* 邀请和删除组织成员。
* 查看、停用、重新激活和删除任何成员的个人访问令牌。
* 为成员分配组织和工作区角色。
* 创建和管理[custom roles](#custom-roles)。
* 配置 RBAC 和[attribute-based access control (ABAC)](/langsmith/abac) 策略。
* 查看组织[usage](/langsmith/usage-and-billing#usage-limits) 和分析。
* 查看[audit logs](/langsmith/audit-logs)（企业）。

有关设置和管理组织的详细信息，请参阅[Administration overview](/langsmith/administration-overview#organizations)。

### 组织运营商

组织操作员角色具有日常操作的管理访问权限，包括工作区和用户管理，但无法管理组织管理员或创建组织范围的服务密钥。

**关键权限**：|许可 |补助金 |
| - | - |
| `organization:manage` |保留传统的广泛组织管理补助金以与旧服务兼容 |
|特定于操作的管理权限 |与组织管理员授予相同的精细组织管理权限，但受以下限制 |
| `organization:read` |阅读一般组织信息；受保护的计费、审计、集成和基础设施详细信息需要单独的权限 |
| `organization:pats:create` |创建个人访问令牌 |
| `organization:pats:read` |查看每个组织成员的个人访问令牌 |
| `organization:pats:manage` |停用、重新激活或删除任何组织成员的个人访问令牌 |

**关键能力**：* 创建和管理[workspaces](/langsmith/set-up-hierarchy#set-up-a-workspace)。
* 邀请具有除组织管理员之外的任何角色的组织成员。
* 修改和删除组织用户、查看者和操作员。
* 查看、停用、重新激活和删除任何成员的个人访问令牌。
* 为成员分配工作区角色。
* 创建工作区范围的服务密钥和服务帐户。
* 管理组织计费和订阅计划。
* 创建、编辑和删除自定义角色。
* 配置单点登录和身份验证方法。
* 查看组织使用情况和分析。
* 查看审核日志（企业）。

**限制**：

* 无法邀请、修改或删除组织管理员。
* 无法将组织管理员角色分配给用户。
* 无法创建组织范围（非工作区特定）服务密钥。
* 不会自动添加到现有工作区。组织操作员仅加入他们创建或明确邀请加入的工作区。

### 组织用户

组织用户角色具有对组织信息的读取访问权限，并且可以创建个人访问令牌。

**关键权限**：

|许可 |补助金 |
| - | - |
| `organization:read` |读取组织信息 |
| `organization:pats:create` |创建个人访问令牌 |**关键能力**：

* 查看组织成员和工作区。
* 查看组织设置。
* 创建用于 API 访问的个人访问令牌。
* 加入他们受邀加入的工作空间。

**限制**：

* 无法修改组织设置。
* 无法管理计费或订阅。
* 无法创建或删除工作区。
* 无法邀请或删除组织成员。
* 无法管理角色或权限。

组织用户可以属于工作区的子集，每个工作区中都有一个工作区角色，用于设置其权限。

### 组织查看器

组织查看者角色对组织信息具有只读访问权限。

**关键权限**：

|许可 |补助金 |
| - | - |
| `organization:read` |读取组织信息 |

**关键能力**：

* 查看组织成员和工作区。
* 查看组织设置。

**限制**：

* 无法在组织级别修改任何内容。
* 无法创建个人访问令牌。
* 无法管理账单、工作区或成员。

### 组织受限组织受限角色授予对分配的工作区的访问权限，而无需组织范围的读取访问权限。将其分配给应在自己的工作区中工作而不会看到其他组织成员或组织级别详细信息的用户。

**关键权限**：

|许可 |补助金 |
| - | - |
| `organization:read-metadata` |对组织元数据的读取权限，包括组织角色 |
| `organization:charts:read` |阅读组织仪表板定义；渲染需要访问源工作区资源 |

**关键能力**：

* 查看组织元数据、角色定义和仪表板定义。
* 在分配的工作区中工作，并具有由每个工作区角色设置的权限。

**限制**：

* 不包括`organization:read`，因此无法列出组织成员或服务密钥。

通过会员邀请、[SCIM group](/langsmith/user-management#group-naming-convention)或[SSO Groups Sync](/langsmith/user-management#sso-groups-sync-alternative)小组赛分配受限制的组织。您也可以将其设置为[default organization role for JIT provisioning](/langsmith/jit-invite-sso#configure-default-sso-settings)。

工作空间范围的[service keys](/langsmith/administration-overview#service-keys)也可以担任此角色。创建或编辑范围为 **特定工作空间** 的服务密钥时，选择组织查看器（默认）或组织受限。此选择不会更改可以创建或编辑服务密钥的人员。

## 工作区角色工作区角色控制用户和 API 密钥可以对工作区内的资源执行哪些操作。

|角色 |描述 |
| - | - |
| [Workspace Admin](#workspace-admin) |所有资源的完全权限，包括工作区设置和成员管理 |
| [Workspace Editor](#workspace-editor) |对大多数资源具有完全权限，无法管理工作区设置或删除某些资源 |
| [Workspace Viewer](#workspace-viewer) |对所有工作区资源的只读访问权限
| [Fleet User](#fleet-roles) |使用并评价与他们共享的舰队代理，无法访问痕迹 |
| [Fleet Builder](#fleet-roles) |舰队用户权限以及创建、编辑和删除舰队代理和技能 |
| [Fleet Admin](#fleet-roles) |舰队构建器权限以及舰队管理、工作区集成和机密、部署、跟踪读取访问权限以及工作区管理 |
| [Workspace Member Only](#workspace-member-only) |没有自己的权限的工作区成员资格 |

> [!注意]
>
> LangSmith 还定义了[keys LangSmith creates](#roles-for-keys-that-langsmith-creates) 的工作区角色。这些角色显示在角色列表中，例如服务密钥的角色选择器，但并不适用于用户。

### 工作区管理员

工作区管理员角色拥有工作区中所有资源的完全权限，并且可以管理工作区本身。

**关键权限**：* 所有资源类型的所有创建、读取、更新、删除和共享权限。
* 工作区管理，包括所有特定于操作的管理权限、广泛的 `workspaces:manage` 授予以及独立成员、密钥、秘密和模型配置权限。

### 工作区编辑器

工作区编辑者角色对工作区中的大多数资源拥有完全权限，但无法管理工作区设置或删除某些关键资源。

**限制**：

* 无法删除[runs](/langsmith/observability-concepts#runs)。
* 无法管理工作区设置，例如工作区名称。
* 无法管理工作区成员（添加、删除或更新成员角色）。

### 工作区查看器

工作区查看者角色对工作区中的所有资源具有只读访问权限。

**关键权限**：

* 对所有资源类型的只读访问。

### 舰队角色

舰队角色授予对 [Fleet](/langsmith/fleet/index) 的访问权限，而无需工作空间编辑器或工作空间管理员角色的更广泛访问权限。每个角色都包含下表中其上方角色的权限：|角色 |权限 |
| - | - |
|车队用户| `fleet-agents:read`、`fleet-agents:invoke`、`fleet-skills:read`、`mcp-servers:read`、`mcp-servers:invoke`、`deployments:read`、`prompts:read`、`workspaces:read`、`feedback:read`、`feedback:update`、以及`feedback:delete`。无法访问痕迹。 |
|舰队建造者 |队列用户权限，以及 `fleet-agents:create`、`fleet-agents:update`、`fleet-agents:delete`、`fleet-skills:create`、`fleet-skills:update` 和 `fleet-skills:delete`。 |
|车队管理|队列构建器权限，以及： • 队列管理：`fleet:read-admin-config`、`fleet:write-admin-config` 和 `workspaces:fleet-feedback:read-all` • MCP 服务器和集成：`mcp-servers:create`、`mcp-servers:update`、`mcp-servers:delete` 和 `workspaces:integrations:manage` • 部署、沙箱和快照： `deployments:create`、`deployments:update`、`deployments:delete`、`sandboxes:read`、`snapshots:create` 和 `snapshots:delete` • 跟踪：`projects:read` 和 `runs:read` • 工作区管理：`workspaces:manage` 和 `workspaces:manage-secrets` |

Fleet Admin 包括 `workspaces:manage`，它还涵盖 Fleet 之外的工作区设置。它不包括`workspaces:manage-members`。有关每个舰队权限允许的内容，请参阅[Fleet access and oversight](/langsmith/fleet/access-and-oversight#configure-a-fleet-role)。

### 仅限工作区会员

“仅工作区成员”角色使用户成为工作区的成员，而无需授予任何权限。用户对该工作区的访问来自其 [user groups](/langsmith/user-groups) 的角色。

### LangSmith 创建的键的角色

这些工作区角色属于 LangSmith 为其自身功能（例如部署、[Engine](/langsmith/engine) 和任务集运行）创建的 API 密钥。它们在 LangSmith UI 中的描述以 `(System)` 开头。|角色 |用于 |权限 |
| - | - | - |
|部署运行时 | LangSmith 为部署运行时创建的密钥 |工作区编辑器权限，不含 `simulations:create`、`tasksets:run` 或 `workspaces:tracing-keys:create`，加上 `gateway:invoke`、`sandboxes:exec`、`snapshots:update`、`functions:update` 和 `agent-auth-credentials:use` |
|网关调用者 | LangSmith 创建用于调用 [LLM Gateway](/langsmith/llm-gateway) | 的密钥`gateway:invoke` 和 `workspaces:read` |
|任务集代理 |为任务集试用的代理服务器写入跟踪的键 | `projects:create`、`projects:read`、`runs:create`、`prompts:read` 和 `workspaces:read` |
|问题代理 |引擎创建用于分析跟踪和记录问题的短期密钥 |读取跟踪、反馈、问题、提示、规则、图表和模型价格，以及 `issues:create`、`issues:update` 和 `gateway:invoke` |
|问题代理（副本）|发动机的短期钥匙 |问题代理权限，没有 `gateway:invoke` |
|问题代理数据租户读者 |发动机的短期钥匙 |只读访问跟踪、反馈、问题、提示、规则、图表和模型价格 |
|问题代理跟踪编写器 |写入引擎自身痕迹的短期密钥 | `projects:read`、`workspaces:read`、`runs:create`、`feedback:create`、`feedback:update` 和 `agent-auth-connections:read` |

不要将这些角色分配给用户。您可以将网关调用程序分配给仅调用 LLM 网关的服务密钥。详情请参阅[Grant permission to call the LLM gateway](/langsmith/llm-gateway-authentication#grant-permission-to-call-the-gateway)。

## 自定义角色> [!注意]
>
> 创建自定义角色需要企业计划。在自托管 LangSmith 上，自定义组织角色需要 Helm 图表版本 0.18.0 或更高版本。

自定义角色授予一组选定的组织或工作区权限。 [Organization Admins](#organization-admin)和[Organization Operators](#organization-operator)可以创建和管理这两个范围。

|范围 |权限 |作业 |
| - | - | - |
|组织|组织级权限，受以下限制 |用户的组织角色，独立于工作区角色 |
|工作空间 |工作区级别权限 |用户在特定工作空间中的角色 |

这两个范围都属于创建它们的组织。自定义组织角色不会授予工作区成员资格或对工作区资源的访问权限。单独分配工作区角色。自定义工作区角色可以在同一组织的任何工作区中重复使用。

### 创建自定义角色

要创建自定义角色：1. 导航到 **设置** > **组织** > **角色 (RBAC)**。
2. 单击**创建角色**。
3. 在“**范围**”下，选择“**组织**”或“**工作空间**”。创建角色后无法更改范围。
4. 输入 **角色名称** 和 **描述**。
5. 在 **权限** 下，选择要包含在角色中的权限。
6. 单击“**创建**”。

对于组织角色，表单需要 `organization:read-metadata` 并预选 `organization:read`。您可以删除`organization:read`以缩小访问范围。新的自定义组织角色开始[restricted](#restrict-roles)。

创建角色后，[assign it to users](/langsmith/user-management#assign-a-role-to-a-user)位于匹配范围。您还可以将自定义组织角色分配给[Full Organization service keys](/langsmith/create-account-api-key)。工作区范围的服务密钥仍使用组织查看者或组织受限作为其组织角色。

有关每个操作需要哪些权限的详细信息，请参阅[Organization and workspace operations reference](/langsmith/organization-workspace-operations)。

### 选择组织权限

自定义组织角色支持细化组织权限，但不能包括：

* **`organization:manage`**：广泛的组织管理补助金。
* **`organization:access-control:manage`**：角色和访问策略管理。
* **`organization:authentication:manage`**：SSO、登录和配置配置。
* **用户组管理权限**：除`organization:user-groups:read`之外的任何`organization:user-groups:*`权限。这些排除可防止自定义角色通过角色定义、身份验证配置或用户组委派访问权限。创建和管理自定义角色仍然是组织管理员或组织操作员的职责。

组织成员管理有额外的保障措施：

* 只有组织管理员可以分配或管理组织管理员。
* 只有组织管理员和组织操作员可以分配或管理组织操作员或重置其他用户的基本身份验证密码。
* 具有成员管理权限的自定义角色无法分配或管理具有受限组织角色的成员。

### 了解权限行为

特定于操作的权限使您可以委派管理，而无需授予广泛的管理访问权限。内置组织管理员和操作员角色包括精细的组织管理授权。内置工作区管理包括精细的工作区管理授权。

> [!注意]
>
> 在自托管 LangSmith 上，特定于操作的管理权限需要 Helm 图表版本 0.18.0 或更高版本。早期版本需要广泛的 `organization:manage` 和 `workspaces:manage` 拨款。特定于操作的组织权限独立于`organization:manage`：仅广泛授予并不能满足细粒度检查。内置组织管理员和操作员角色保留了与旧服务和仍需要它的集成设置的兼容性的广泛授权。一般`organization:read` 不包括受保护的计费、审计、集成或基础设施读取。

对于下表中的每个工作区权限，接受该权限或 `workspaces:manage`。现有角色保留其历史访问权限；您不需要删除或替换他们的广泛资助。此后备不会授予不相关的权限或绕过其他要求。如果工作区的数据平面尚不支持特定于操作的权限，则 UI 仍需要 `workspaces:manage`。

某些工作区管理操作没有特定于操作的权限，仍然需要`workspaces:manage`，包括队列访问配置文件、锁定和解锁队列代理、启用和禁用代理环境以及连接 GitLab。|工作空间权限 |补助金 |
| - | - |
| `workspaces:settings:manage` |更改工作区名称、句柄、体验、功能默认模型和代理类型 |
| `workspaces:retention:manage` |更改工作区数据保留设置，以及 `organization:retention:manage` |
| `workspaces:usage-controls:manage` |与 `organization:usage-controls:manage` 一起管理工作区使用限制 |
| `workspaces:security-policy:manage` |撤销公共共享，管理功能模型和提供商限制，并设置代理服务器[inbound IP allowlists](/langsmith/deployment-ip-allowlist) |
| `workspaces:resource-tags:manage` |管理资源标签定义、值和分配 |
| `workspaces:integrations:manage` |管理工作区集成控制、代理授权 OAuth 提供商和集成目标；舰队 OAuth 提供商改用 `deployments:*` 权限 |
| `workspaces:integrations:read` |读取受保护的集成身份提供商元数据 |
| `workspaces:sandbox-proxy-profiles:manage` |在现有所有权限制内管理沙箱代理配置文件 |
| `workspaces:credentials:read-metadata` |读取受保护的连接、凭据和授权会话元数据，无需检索凭据 |
| `workspaces:credentials:manage` |管理凭证、检索凭证材料和刷新凭证 |
| `workspaces:credentials:use` |通过托管工具使用存储的凭据 |
| `workspaces:access-control:assign-restricted` |分配受限工作区角色以及成员或密钥管理权限 || `workspaces:delete` |删除工作区，但须遵守现有生命周期限制 |
| `workspaces:fleet-feedback:read-all` |阅读工作区中的所有舰队反馈 |
| `agent-auth-connections:create`、`agent-auth-connections:update` 和 `agent-auth-connections:delete` |管理代理授权连接；撤销仍然是一个单独的权限|

请记住这些独立权限和复合要求：

* **工作区成员**：授予 `workspaces:manage-members` 添加、删除或更新成员。 `workspaces:manage` 和限制角色分配权限都不能取代它。
* **模型配置**：授予 `workspaces:manage-model-configs` 创建、编辑或删除工作区范围的 [model configurations](/langsmith/model-configurations)（包括 [OAuth client credentials](/langsmith/model-configurations#oauth-client-credentials)），以及更改这些配置可用的功能。更改组织范围配置的功能可用性也需要 `organization:manage-model-configs`。功能默认模型需要设置管理权限。工作空间模型和提供程序限制需要安全策略许可。在 UI 中，禁用当前默认值还需要清除它的权限。* **工作区 API 密钥**：授予 `workspaces:manage-keys` 创建或删除工作区范围的服务密钥。调用者还需要在每个目标工作区中分配所选角色的权限。受限角色需要 `workspaces:access-control:assign-restricted`、`workspaces:manage` 或组织访问控制权限。如果没有该权限，您只能分配不受限制的角色。如果您缺乏该权限并省略单个工作区密钥的角色，则该密钥默认为您自己的角色，该角色必须不受限制。如果您在任何目标工作区中缺乏该权限，则多工作区密钥需要显式角色。如果您在每个目标工作区中都具有该权限，则省略的角色默认为工作区管理员或只读密钥的工作区查看者。组织范围的服务密钥具有额外的组织角色要求。参见[role restriction rules](#restrict-roles)。
* **工作空间秘密**：明确授予`workspaces:manage-secrets`。凭证管理权限和`workspaces:manage`都不能取代它。
* **用户组**：明确授予相关组织或工作空间`user-groups:*`权限。广泛的管理补助金不包括在内。

以下资源权限也保持独立：* `bulk-exports:read` 和 `bulk-exports:manage` 涵盖批量导出端点（列出、创建、取消导出和管理目的地）。在自定义角色中使用它们来授予最低权限的批量导出访问权限，而无需 `workspaces:manage`。内置工作区管理员角色包括 `bulk-exports:manage`，所有具有读取功能的角色自动包括 `bulk-exports:read`。
* `projects:increase-trace-tier`和`projects:decrease-trace-tier`是独立的，可以单独授予。例如，您可以允许角色减少保留率，但不允许其增加保留率。如果用户缺乏这两种权限，则保留设置 UI 将完全隐藏。如果只有一个，则 UI 将部分启用（禁用不允许的方向）。
* `runs:read-inputs`和`runs:read-outputs`控制角色是否可以看到运行输入和输出，并且与`runs:read`分开。具有 `runs:read` 但没有这些权限之一的角色仍然可以列出和打开运行，但响应会忽略被拒绝的字段及其预览。消息和轨迹视图需要这两种权限。要仅在特定项目中隐藏输入或输出，请使用[access policy](/langsmith/abac#control-access-to-run-inputs-and-outputs)。* `projects:update` 仅涵盖元数据更新（名称、描述、标签），并且 **不** 授予更改跟踪保留的能力。要允许自定义角色修改跟踪层，您必须显式授予 `projects:increase-trace-tier`、`projects:decrease-trace-tier` 或两者。

## 限制角色

> [!注意]
>
> 角色限制适用于 [Enterprise](/langsmith/pricing-plans) 计划的组织。

[Organization Admins](#organization-admin)和[Organization Operators](#organization-operator)可以将内置或自定义角色标记为**受限**。除了操作所需的权限之外，限制还限制委派管理员可以分配的角色。

|角色范围 |分配受限角色的要求 |
| - | - |
|组织| `organization:access-control:manage`，由组织管理员和组织运营者持有。只有组织管理员可以分配或管理组织管理员。 |
|工作空间 | `workspaces:access-control:assign-restricted` 或受支持的广泛 `workspaces:manage` 授予，以及管理成员或密钥的权限。 |

内置工作区管理员角色包括 `workspaces:access-control:assign-restricted`。单独的 `workspaces:manage-members` 权限不允许分配受限工作区角色。对于附加到组织邀请的工作区授权，分配工作区管理员或受限工作区角色需要 `organization:access-control:manage`。组织管理员和组织操作员始终受到限制。您无法取消他们的限制。新的自定义组织角色开始受到限制，但组织管理员和组织操作员可以删除该限制。默认情况下，工作区角色不受限制。

要限制角色，在[LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-rbac)中：

1. 导航到 **设置** > **组织** > **角色 (RBAC)**。
2. 在角色表中找到角色。检查其**范围**以区分组织和工作区角色。
3. 选择该角色的 **Restricted** 复选框。

要删除限制，请清除同一复选框。限制组织角色还可以保护已持有该角色的成员和服务帐户免受委派成员或关键管理者的更改。

在成员邀请、成员编辑和 API 密钥流程中，角色选择器会排除调用者无法分配的受限角色。 API 还拒绝未经授权的分配。没有受限工作空间角色分配权限的调用者无法使用自己的受限角色作为 API 密钥的默认角色。

## 另请参阅

* [Organization and workspace operations reference](/langsmith/organization-workspace-operations)
* [User management](/langsmith/user-management)
* [User groups](/langsmith/user-groups)
* [Attribute-based access control](/langsmith/abac)
* [Administration overview](/langsmith/administration-overview)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/rbac.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。