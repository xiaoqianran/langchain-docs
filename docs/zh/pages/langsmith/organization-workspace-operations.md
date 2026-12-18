<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Organization and workspace operations reference | https://docs.langchain.com/langsmith/organization-workspace-operations -->

# 组织和工作区操作参考

本页面提供了 [workspace](/langsmith/administration-overview#workspaces) 和 [organization](/langsmith/administration-overview#organizations) 操作以及哪些角色可以执行这些操作的综合参考表。

该列表包括 LangSmith 中的 API 操作以及：

* 哪些系统角色可以执行每个操作。
* 所需的特定权限字符串。
* 有关部分访问或特殊情况的注释。

> [!注意]
>
> LangSmith的RBAC体系、角色定义和权限概念的概述，请参考[Role-based access control](/langsmith/rbac)。

＃＃ 内容|组织层面的运营 |工作区级操作 |
| - | - |
| **核心管理：** • [Organization settings](#organization-settings)：组织信息和配置 • [Workspaces](#workspaces)：工作区管理 • [Organization members](#organization-members)：成员管理 • [Roles and permissions](#roles-and-permissions)：自定义角色 | **核心资源：** • [Projects](#projects)：组织跟踪和运行 • [Runs](#runs)：单个执行跟踪 • [Datasets](#datasets)：用于评估的测试数据集 • [Examples](#examples)：单个数据集示例 • [Experiments](#experiments)：比较实验 |
| **安全和身份验证：** • [SSO and authentication](#sso-and-authentication)：单点登录设置 • [SCIM](#scim)：身份配置 • [Access policies](#access-policies)：基于属性的访问控制 • [Organization user groups](#organization-user-groups)：用户组及其工作区访问 | **监控和分析：** • [Rules](#rules)：自动运行规则 • [Alerts](#alerts)：监控警报规则 • [Feedback](#feedback)：输出分数和标签 • [Annotation Queues](#annotation-queues)：人工审核队列 • [Charts](#charts)：自定义可视化 |
| **计费和帐户：** • [Billing and payments](#billing-and-payments)：订阅管理 • [API keys](#api-keys)：组织级别密钥 | **开发和配置：** • [Prompts](#prompts)：提示模板（LangChain 中心） • [Custom apps](#custom-apps)：用户编写的迷你 Web 应用程序 • [Deployments](#deployments)：部署配置 • [MCP Servers](#mcp-servers)：模型上下文协议服务器 • [Fleet](#fleet)：队列管理操作 • [LLM Gateway](#llm-gateway)：网关请求 || **分析：** • [Charts and dashboards](#organization-charts-and-dashboards)：组织级别可视化 • [Usage and analytics](#usage-and-analytics)：使用情况跟踪和 TTL 设置 | **工作区管理：** • [Model price map](#model-price-map)：每个代币模型价格 • [Workspace settings](#workspace-settings-and-management)：成员、设置 • [Workspace user groups](#workspace-user-groups)：此工作区的用户组成员和策略 • [Tags](#tags)：元数据标记系统 • [Bulk Exports](#bulk-exports)：数据导出操作 |

**附加信息：**

* [User-level operations](#user-level-operations)：所有认证用户的操作
* [Permission inheritance](#permission-inheritance)：角色如何跨组织/工作空间继承

## 传说

* ✓ **允许**：具有此角色的用户可以执行此操作
* ✗ **不允许**：具有此角色的用户无法执行此操作
* ⚠ **部分**：用户具有有限的访问权限（请参阅注释）
* **`+`**：需要列出的所有权限。 **或**：接受任一许可。

角色列描述内置角色。自定义角色取决于其明确的授予。工作空间补助金适用于目标工作空间；组织补助金适用于组织。

在自托管 LangSmith 上，此页面上的特定于操作的管理权限需要 Helm 图表版本 0.18.0 或更高版本。早期版本需要广泛的 `organization:manage` 和 `workspaces:manage` 拨款。详情请参见[Understand permission behavior](/langsmith/rbac#understand-permission-behavior)。

## 组织级运营> [!注意]
>
> 组织角色控制组织级别的操作。下面的列显示内置角色。在企业计划中，[custom organization roles](/langsmith/rbac#custom-roles) 授予选定的组织权限，但须遵守委派保障措施。他们不授予工作区访问权限。

> [!注意]
>
> [Organization Restricted](/langsmith/rbac#organization-restricted) 适用于用户和工作区范围的服务密钥。它包括`organization:read-metadata`和`organization:charts:read`，而不是一般组织读取访问权限。仪表板定义是可读的，但渲染需要访问源工作区资源。它仅列出用户或密钥分配到的工作区。

### 组织设置|运营|组织管理员 |组织运营商|组织用户 |组织查看器 |组织限制 |所需权限 |
| - | :-: | :-: | :-: | :-: | :-: | - |
|查看组织信息 | ✓ | ✓ | ✓ | ✓ | ✓ | `organization:read-metadata` |
|查看组织仪表板 | ✓ | ✓ | ✓ | ✓ | ✗ | `organization:read` |
|更新组织信息 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:settings:manage`（姓名和安全联系人；其他字段需要各自的权限）|
|查看账单信息 | ✓ | ✓ | ✓ | ✓ | ✗ | `organization:read` |
|查看公司信息 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:billing:read` |
|设置公司信息 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:billing:manage` |
|更新共享、API 密钥过期、IP 或模型提供商策略 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:security-policy:manage` |
| [Allow or block PAT access for a workspace](/langsmith/administration-overview#control-pat-access-by-workspace) | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:security-policy:manage` |
|查看审核日志 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:audit-logs:read` |

### 工作区

组织级工作区管理操作。

|运营|组织管理员 |组织运营商|组织用户 |组织查看器 |组织限制 |所需权限 |
| - | :-: | :-: | :-: | :-: | :-: | - |
|列出所有工作区 | ✓ | ✓ | ✓ | ✓ | ⚠ | `organization:read-metadata` |
|创建工作区 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:workspaces:manage` |

### 组织成员|运营|组织管理员 |组织运营商|组织用户 |组织查看器 |组织限制 |所需权限 |笔记|
| - | :-: | :-: | :-: | :-: | :-: | - | - |
|查看组织成员 | ✓ | ✓ | ✓ | ✓ | ✗ | `organization:read` | |
|查看活跃的组织成员 | ✓ | ✓ | ✓ | ✓ | ✗ | `organization:read` | |
|查看待定的组织成员 | ✓ | ✓ | ✓ | ✓ | ✗ | `organization:read` | |
|邀请成员加入组织 | ✓ | ⚠ | ✗ | ✗ | ✗ | `organization:members:manage` |组织运营商无法邀请组织管理员；受限角色和特权工作区分配也需要访问控制权限
|邀请会员（批量）| ✓ | ⚠ | ✗ | ✗ | ✗ | `organization:members:manage` |组织运营商无法邀请组织管理员；受限角色和特权工作区分配也需要访问控制权限
|添加基本​​授权成员 | ✓ | ⚠ | ✗ | ✗ | ✗ | `organization:members:manage` |组织操作员无法添加组织管理员；受限角色和特权工作区分配也需要访问控制权限
|删除组织成员 | ✓ | ⚠ | ✗ | ✗ | ✗ | `organization:members:manage` |组织操作员无法删除组织管理员 |
|更新组织成员角色 | ✓ | ⚠ | ✗ | ✗ | ✗ | `organization:members:manage` 或 `organization:access-control:manage` |组织操作员无法修改组织管理员；受限角色需要访问控制权限||删除待定的组织成员 | ✓ | ⚠ | ✗ | ✗ | ✗ | `organization:members:manage` |组织操作员无法删除待处理的组织管理员邀请 |

### 角色和权限

自定义角色可以具有组织或工作区范围。这两个范围都是在组织内定义的。有关创建、分配和权限限制，请参阅[Custom roles](/langsmith/rbac#custom-roles)。

|运营|组织管理员 |组织运营商|组织用户 |组织查看器 |组织限制 |所需权限 |
| - | :-: | :-: | :-: | :-: | :-: | - |
|列出组织角色 | ✓ | ✓ | ✓ | ✓ | ✓ | `organization:read-metadata` |
|列出可用权限 | ✓ | ✓ | ✓ | ✓ | ✓ |不适用（用户级）|
|创建自定义角色 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:access-control:manage` |
|更新自定义角色 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:access-control:manage` |
|删除自定义角色 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:access-control:manage` |

### SSO 和身份验证|运营|组织管理员 |组织运营商|组织用户 |组织查看器 |组织限制 |所需权限 |
| - | :-: | :-: | :-: | :-: | :-: | - |
|查看 SSO 设置 | ✓ | ✓ | ✓ | ✓ | ✗ | `organization:read` |
|创建 SSO 设置 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:authentication:manage` + `organization:access-control:manage` |
|更新 SSO 设置 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:authentication:manage`;角色默认值和组映射也需要 `organization:access-control:manage` |
|删除 SSO 设置 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:authentication:manage` |
|查看登录方式 | ✓ | ✓ | ✓ | ✓ | ✓ | `organization:read-metadata` |
|更新允许的登录方式 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:authentication:manage` |
|设置默认 SSO 规定 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:authentication:manage` |

### SCIM

用于用户配置的跨域身份管理系统。有关设置说明，请参阅[SCIM setup guide](/langsmith/user-management#set-up-scim-for-your-organization)。

|运营|组织管理员 |组织运营商|组织用户 |组织查看器 |组织限制 |所需权限 |
| - | :-: | :-: | :-: | :-: | :-: | - |
|列出 SCIM 代币 | ✓ | ✓ | ✓ | ✓ | ✗ | `organization:read` |
|获取 SCIM 代币 | ✓ | ✓ | ✓ | ✓ | ✗ | `organization:read` |
|创建 SCIM 令牌 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:scim-tokens:manage` |
|更新 SCIM 令牌 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:scim-tokens:manage` |
|删除 SCIM 令牌 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:scim-tokens:manage` |

### 访问策略

基于属性的访问控制 (ABAC) 策略，实现细粒度的权限。|运营|组织管理员 |组织运营商|组织用户 |组织查看器 |组织限制 |所需权限 |
| - | :-: | :-: | :-: | :-: | :-: | - |
|列出访问策略 | ✓ | ✓ | ✓ | ✓ | ✗ | `organization:read` |
|获取访问策略 | ✓ | ✓ | ✓ | ✓ | ✗ | `organization:read` |
|创建访问策略 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:access-control:manage` |
|删除访问策略| ✓ | ✓ | ✗ | ✗ | ✗ | `organization:access-control:manage` |
|将访问策略附加到角色 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:access-control:manage` |

### 组织用户组

[User Groups](/langsmith/user-groups) 及其工作空间访问权限。 `organization:manage` 不允许这些操作。

|运营|组织管理员 |组织运营商|组织用户 |组织查看器 |所需权限 |
| - | :-: | :-: | :-: | :-: | - |
|列出并查看用户组、成员和访问策略 | ✓ | ✓ | ✓ | ✓ | `organization:user-groups:read` |
|查看用户组的工作区访问权限 | ✓ | ✓ | ✓ | ✓ | `organization:user-groups:read` |
|创建、更新或删除用户组 | ✓ | ✓ | ✗ | ✗ | `organization:user-groups:manage` |
|添加或删除用户组成员 | ✓ | ✓ | ✗ | ✗ | `organization:user-groups:manage-members` |
|附加或分离访问策略 | ✓ | ✓ | ✗ | ✗ | `organization:user-groups:manage-policies` |
|授予、更改或删除用户组的工作区访问权限 | ✓ | ✓ | ✗ | ✗ | `organization:user-groups:manage-grants` |

### 账单和付款|运营|组织管理员 |组织运营商|组织用户 |组织查看器 |组织限制 |所需权限 |
| - | :-: | :-: | :-: | :-: | :-: | - |
|创建 Stripe 设置意图 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:billing:manage` |
|处理付款方式创建 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:billing:manage` |
|更改付款计划 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:billing:manage` |
|创建 Stripe 结帐会话 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:billing:manage` |
|确认结帐完成 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:billing:manage` |
|创建 Stripe 帐户链接 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:billing:manage` |

### API 密钥|运营|组织管理员 |组织运营商|组织用户 |组织查看器 |组织限制 |所需权限 |
| - | :-: | :-: | :-: | :-: | :-: | - |
|列出组织范围的服务键 | ✓ | ✓ | ✓ | ✓ | ✗ | `organization:read` |
|创建组织范围的服务密钥（工作空间范围）\* | ✓ | ✓ | ⚠ | ✗ | ✗ | `organization:pats:create` + `workspaces:manage-keys` |
|创建组织范围的服务密钥（组织范围）\* | ✓ | ✗ | ✗ | ✗ | ✗ | `organization:pats:create` + 内置组织管理员角色 |
|删除组织范围的服务密钥（工作空间范围）\* | ✓ | ✓ | ⚠ | ✗ | ✗ | `organization:read` + `workspaces:manage-keys` |
|更新服务关键角色 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:access-control:manage` + 每个目标工作空间中的密钥管理和角色分配权限 |
|列出自己的个人访问令牌 (PAT) | ✓ | ✓ | ✓ | ✗ | ✗ | `organization:read` |
|列出每个成员的个人访问令牌 (PAT) | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:pats:read` |
|创建个人访问令牌 (PAT) | ✓ | ✓ | ✓ | ✗ | ✗ | `organization:pats:create` |
|停用、重新激活或删除自己的个人访问令牌 (PAT) | ✓ | ✓ | ✓ | ✗ | ✗ | `organization:read` |
|停用、重新激活或删除其他成员的个人访问令牌 (PAT) | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:pats:manage` |> [!注意]
>
> \* 组织操作员和组织用户只能在其角色授予 `workspaces:manage-keys` 的工作区中创建或删除工作区范围的服务密钥，例如工作区管理员角色。创建组织范围的服务密钥需要组织管理员角色。

### 组织结构图和仪表板

仪表板定义使用组织权限。渲染还需要访问底层工作空间资源；仅组织读取访问权限并不授予源数据访问权限。|运营|组织管理员 |组织运营商|组织用户 |组织查看器 |组织限制 |所需权限 |
| - | :-: | :-: | :-: | :-: | :-: | - |
|列出组织结构图 | ✓ | ✓ | ✓ | ✓ | ✓ | `organization:charts:read` |
|按 ID 获取组织结构图 | ✓ | ✓ | ✓ | ✓ | ✓ | `organization:charts:read` |
|创建组织结构图 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:charts:manage` |
|更新组织结构图 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:charts:manage` |
|删除组织结构图 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:charts:manage` |
|渲染组织结构图 | ✓ | ✓ | ✓ | ✓ | ⚠ | `organization:charts:read` + 访问源工作区和资源 |
|获取组织结构图部分 | ✓ | ✓ | ✓ | ✓ | ✓ | `organization:charts:read` |
|创建组织结构图部分 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:charts:manage` |
|更新组织结构图部分 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:charts:manage` |
|删除组织结构图部分 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:charts:manage` |
|渲染组织结构图部分 | ✓ | ✓ | ✓ | ✓ | ⚠ | `organization:charts:read` + 访问源工作区和资源 |

### 使用和分析|运营|组织管理员 |组织运营商|组织用户 |组织查看器 |组织限制 |所需权限 |
| - | :-: | :-: | :-: | :-: | :-: | - |
|查看合约使用情况 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:billing:read` |
|管理组织使用限制和评估者支出默认值 | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:usage-controls:manage` |
| View organization usage | ✓ | ✓ | ✓ | ✓ | ✗ | `organization:read` |
| [View granular billable usage](/langsmith/granular-usage) | ✓ | ✓ | ✓ | ✓ | ✗ | `organization:read` |
| [Export granular usage as CSV](/langsmith/granular-usage#csv-export) | ✓ | ✓ | ✓ | ✓ | ✗ | `organization:read` |
| View workspace trace retention settings | ✓ | ✓ | ✓ | ✓ | ✗ | `organization:read` |
|设置工作区默认跟踪层（基本/扩展）| ✓ | ✓ | ✗ | ✗ | ✗ | `organization:retention:manage` |
|设置工作区延长保留期限（企业） | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:retention:manage` |
| [Disable extended trace retention for an organization or workspace](/langsmith/data-purging-compliance#disable-extended-trace-retention) | ✓ | ✓ | ✗ | ✗ | ✗ | `organization:retention:manage` |

## Workspace-level operations

These operations are controlled by [workspace-level roles and permissions](/langsmith/rbac#workspace-roles).

> [!提示]
>
> 要了解每个角色的含义及其总体能力，请参阅 [Role-based access control](/langsmith/rbac) 指南。

### 追踪键

[Tracing keys](/langsmith/create-account-api-key#tracing-keys) 在选定的工作空间中授予固定的跟踪写入权限。

|运营|工作区管理员 |工作区编辑器 |工作区查看器 |所需许可 |
| - | :-: | :-: | :-: | - |
|创建跟踪键 | ✓ | ✓ | ✗ | `workspaces:tracing-keys:create` in every selected workspace |自定义角色需要明确的创建授权。活跃创建者或组织密钥管理员可以删除跟踪密钥。工作区密钥管理器在每个剩余的选定工作区中都需要`workspaces:manage-keys`。

### 项目

项目从您的 LLM 申请中组织跟踪和运行。

|运营|工作区管理员 |工作区编辑器 |工作区查看器 |所需权限 |
| - | :-: | :-: | :-: | - |
|创建一个新项目 | ✓ | ✗ | ✗ | `projects:create` |
|在项目创建中应用资源标签 | ✓ | ✗ | ✗ | `projects:tag_on_create` |
|查看项目列表 | ✓ | ✓ | ✓ | `projects:read` |
|查看项目详情 | ✓ | ✓ | ✓ | `projects:read` |
|查看预建仪表板 | ✓ | ✓ | ✓ | `projects:read` |
|查看项目元数据（前 K 个值）| ✓ | ✓ | ✓ | `projects:read` |
|更新项目元数据（名称、描述、标签）| ✓ | ✓ | ✗ | `projects:update` |
|增加项目跟踪保留（基础→扩展）| ✓ | ✓ | ✗ | `projects:increase-trace-tier`\* |
|减少项目痕迹保留（扩展 → 基础）| ✓ | ✓ | ✗ | `projects:decrease-trace-tier`\* |
|创建过滤视图 | ✓ | ✓ | ✗ | `projects:update` |
|查看筛选视图 | ✓ | ✓ | ✓ | `projects:read` |
|查看特定过滤器视图 | ✓ | ✓ | ✓ | `projects:read` |
|更新过滤器视图 | ✓ | ✓ | ✗ | `projects:update` |
|删除筛选视图 | ✓ | ✗ | ✗ | `projects:delete` ||删除项目 | ✓ | ✗ | ✗ | `projects:delete` |
| Delete multiple projects | ✓ | ✗ | ✗ | `projects:delete` |
|获取洞察职位 | ✓ | ✓ | ✓ | `projects:read` |
| Get specific insights job | ✓ | ✓ | ✓ | `projects:read` |
|创建洞察工作 | ✓ | ✓ | ✓ | `projects:read` + `rules:create` |
|更新洞察工作 | ✓ | ✓ | ✗ | `projects:update` |
|删除见解作业 | ✓ | ✗ | ✗ | `projects:delete` |
| Get insights job configs | ✓ | ✓ | ✓ | `rules:read` |
| Create insights job config | ✓ | ✓ | ✗ | `rules:create` |
| Auto-generate insights job config | ✓ | ✓ | ✗ | `rules:create` |
| Update insights job config | ✓ | ✓ | ✗ | `rules:update` |
| Delete insights job config | ✓ | ✓ | ✗ | `rules:delete` |
| Get run cluster from insights job | ✓ | ✓ | ✓ | `projects:read` |
| Get runs from insights job | ✓ | ✓ | ✓ | `projects:read` |

> [!注意]
>
> \* `projects:increase-trace-tier` and `projects:decrease-trace-tier` are independent and can be granted separately in custom roles. For example, you can allow a role to decrease retention without allowing it to increase retention. If a user lacks both permissions, the retention settings UI is hidden entirely. If they have only one, the UI is partially enabled (the disallowed direction is disabled).> [!注意]
>
> 创建保存的过滤器视图会修改现有项目并需要 `projects:update`。比较实验创建需要`experiments:run`。仅授予`projects:create`的自定义角色需要相应的权限才能执行这些操作。跟踪键不支持这两种操作。

### 运行

单独的执行跟踪和跨度来自您的 LLM 申请。

|运营|工作区管理员 |工作区编辑器 |工作区查看器 |所需权限 |
| - | :-: | :-: | :-: | - |
|从 SDK 发送跟踪（包括单次运行、批量、多部分和 OTEL）| ✓ | ✓ | ✗ | `runs:create` |
|查看特定运行 | ✓ | ✓ | ✓ | `runs:read` |
|查看运行输入 | ✓ | ✓ | ✓ | `runs:read` + `runs:read-inputs` |
|查看运行输出 | ✓ | ✓ | ✓ | `runs:read` + `runs:read-outputs` |
|查看跟踪和线程消息和轨迹 | ✓ | ✓ | ✓ | `runs:read` + `runs:read-inputs` + `runs:read-outputs` |
|下载跟踪 | ✓ | ✓ | ✓ | `runs:read` |
|查看线程预览 | ✓ | ✓ | ✓ | `runs:read` |
|查询/列表运行 | ✓ | ✓ | ✓ | `runs:read` |
|查看运行统计信息 | ✓ | ✓ | ✓ | `runs:read` |
|查看分组运行统计信息 | ✓ | ✓ | ✓ | `runs:read` |
|按表达式 | 分组运行✓ | ✓ | ✓ | `runs:read` |
|从自然语言生成过滤查询 | ✓ | ✓ | ✓ | `runs:read` |
|预取运行 | ✓ | ✓ | ✓ | `runs:read` ||更新运行（补丁）| ✓ | ✓ | ✗ | `runs:create` |
|查看运行共享状态 | ✓ | ✓ | ✓ | `runs:read` |
|公开分享跑步 | ✓ | ✓ | ✗ | `runs:share` |
|取消分享跑步 | ✓ | ✓ | ✗ | `runs:share` |
|按跟踪 ID 或元数据删除运行 | ✓ | ✗ | ✗ | `runs:delete` |

### 规则

根据运行条件触发操作的自动运行规则。

|运营|工作区管理员 |工作区编辑器 |工作区查看器 |所需权限 |
| - | :-: | :-: | :-: | - |
|列出所有运行规则 | ✓ | ✓ | ✓ | `rules:read` |
|创建运行规则 | ✓ | ✓ | ✗ | `rules:create` |
|更新运行规则 | ✓ | ✓ | ✗ | `rules:update` |
|删除运行规则 | ✓ | ✓ | ✗ | `rules:delete` |
|查看规则日志 | ✓ | ✓ | ✓ | `rules:read` |
|获取最后应用的规则 | ✓ | ✓ | ✓ | `rules:read` |
|手动触发规则 | ✓ | ✓ | ✗ | `rules:update` |
|触发多个规则| ✓ | ✓ | ✗ | `rules:update` |
|配置每个操作的数据保留 | ✓ | ✗ | ✗ | `rules:configure-retention` |

### 警报

用于监控运行状况的警报规则。|运营|工作区管理员 |工作区编辑器 |工作区查看器 |所需权限 |
| - | :-: | :-: | :-: | - |
|创建警报规则 | ✓ | ✓ | ✓ | `runs:read` |
|更新警报规则 | ✓ | ✓ | ✓ | `runs:read` |
|删除警报规则 | ✓ | ✓ | ✓ | `runs:read` |
|获取报警规则 | ✓ | ✓ | ✓ | `runs:read` |
|列出警报规则 | ✓ | ✓ | ✓ | `runs:read` |
|测试警报动作 | ✓ | ✓ | ✓ | `runs:read` |

### 数据集

Test datasets with examples for evaluation.

|运营|工作区管理员 |工作区编辑器 |工作区查看器 |所需权限 |
| - | :-: | :-: | :-: | - |
|创建数据集 | ✓ | ✓ | ✗ | `datasets:create` |
| Apply resource tags on dataset creation | ✓ | ✓ | ✗ | `datasets:tag_on_create` |
|列出数据集 | ✓ | ✓ | ✓ | `datasets:read` |
|查看数据集详细信息 | ✓ | ✓ | ✓ | `datasets:read` |
| Update dataset metadata | ✓ | ✓ | ✗ | `datasets:update` |
|删除数据集 | ✓ | ✗ | ✗ | `datasets:delete` |
|上传 CSV 数据集 | ✓ | ✓ | ✗ | `datasets:create` |
|克隆数据集 | ✓ | ✓ | ✗ | `datasets:clone` |
|获取数据集版本 | ✓ | ✓ | ✓ | `datasets:read` |
|获取数据集版本 | ✓ | ✓ | ✓ | `datasets:read` |
|差异数据集版本 | ✓ | ✓ | ✓ | `datasets:read` |
| Update dataset version (tags) | ✓ | ✓ | ✗ | `datasets:update` |
| Download dataset (OpenAI format) | ✓ | ✓ | ✓ | `datasets:download` ||下载数据集（OpenAI微调格式）| ✓ | ✓ | ✓ | `datasets:download` |
|下载数据集 (CSV) | ✓ | ✓ | ✓ | `datasets:download` |
|下载数据集 (JSONL) | ✓ | ✓ | ✓ | `datasets:download` |
|查看数据集共享状态 | ✓ | ✓ | ✓ | `datasets:read` |
|公开分享数据集 | ✓ | ✗ | ✗ | `datasets:share` |
|取消共享数据集 | ✓ | ✗ | ✗ | `datasets:share` |
|获取索引信息 | ✓ | ✓ | ✓ | `datasets:read` |
|索引数据集 | ✓ | ✓ | ✗ | `datasets:update` |
|同步数据集索引 | ✓ | ✓ | ✗ | `datasets:update` |
|删除数据集索引 | ✓ | ✓ | ✗ | `datasets:update` |
|搜索数据集 | ✓ | ✓ | ✓ | `datasets:read` |
|生成综合示例 | ✓ | ✓ | ✗ | `datasets:update` |
|获取数据集分割 | ✓ | ✓ | ✓ | `datasets:read` |
|更新数据集分割 | ✓ | ✓ | ✓ | `datasets:read` |
|运行游乐场实验（批量）| ✓ | ⚠ | ✗ | `prompts:read` + `datasets:read` + `projects:create` |
|运行游乐场实验（流）| ✓ | ⚠ | ✗ | `prompts:read` + `datasets:read` + `projects:create` |
|运行工作室实验 | ✓ | ⚠ | ✗ | `datasets:read` + `projects:create` |

> [!注意]
>
> 工作区编辑者具有部分访问权限，因为他们无法创建项目，这限制了他们创建新实验的能力。

### 示例

数据集中的单个示例。|运营|工作区管理员 |工作区编辑器 |工作区查看器 |所需权限 |
| - | :-: | :-: | :-: | - |
|数个例子 | ✓ | ✓ | ✓ | `datasets:read` |
|查看具体示例 | ✓ | ✓ | ✓ | `datasets:read` |
|列出示例 | ✓ | ✓ | ✓ | `datasets:read` |
|创建一个新示例 | ✓ | ✓ | ✗ | `datasets:update` |
|创建示例（批量）| ✓ | ✓ | ✗ | `datasets:update` |
|更新单个示例 | ✓ | ✓ | ✗ | `datasets:update` |
|更新示例（批量）| ✓ | ✓ | ✗ | `datasets:update` |
|更新示例（多部分）| ✓ | ✓ | ✗ | `datasets:update` |
|从 CSV 上传示例 | ✓ | ✓ | ✗ | `datasets:update` |
|从 JSONL 上传示例 | ✓ | ✓ | ✗ | `datasets:update` |
|删除单个示例 | ✓ | ✓ | ✗ | `datasets:update` |
|删除示例（批量）| ✓ | ✓ | ✗ | `datasets:update` |
|查看运行示例 | ✓ | ✓ | ✓ | `datasets:read` |
|查看带有运行的分组示例 | ✓ | ✓ | ✓ | `datasets:read` |
|验证单个示例 | ✓ | ✓ | ✓ | `datasets:read` |
|验证示例（批量）| ✓ | ✓ | ✓ | `datasets:read` |

> [!注意]
>
> 从现有运行创建示例还需要在每个源运行的项目上使用 `runs:read`。仅当您有该项目的 `runs:read-inputs` 和 `runs:read-outputs` 时，才会复制运行的输入和输出。

### 实验

评估法学硕士输出的比较实验。|运营|工作区管理员 |工作区编辑器 |工作区查看器 |所需权限 |
| - | :-: | :-: | :-: | - |
|查看对比实验| ✓ | ✓ | ✓ | `projects:read` |
|创建对比实验 | ✓ | ✓ | ✗ | `experiments:run` |
|删除对比实验| ✓ | ✗ | ✗ | `projects:delete` |
|查看运行示例 | ✓ | ✓ | ✓ | `datasets:read` |
|查看带有运行的分组示例 | ✓ | ✓ | ✓ | `datasets:read` |
|查看分组实验 | ✓ | ✓ | ✓ | `datasets:read` |
|查看反馈增量 | ✓ | ✓ | ✓ | `datasets:read` |
|上传实验结果 | ✓ | ⚠ | ✗ | `datasets:create` + `datasets:update` + `projects:create` + `runs:create` |
|获取实验视图覆盖 | ✓ | ✓ | ✗ | `datasets:update` |
|创建实验视图覆盖 | ✓ | ✓ | ✗ | `datasets:update` |
|更新实验视图覆盖 | ✓ | ✓ | ✗ | `datasets:update` |
|删除实验视图覆盖 | ✓ | ✓ | ✗ | `datasets:update` |

> [!注意]
>
> 工作区编辑者具有部分访问权限，因为他们无法创建项目，这限制了他们创建新实验的能力。

### 反馈

LLM 输出的分数、标签和更正。

> [!注意]
>
> 反馈公式运算已弃用，取而代之的是[composite evaluators](/langsmith/composite-evaluators-ui)，并计划于 2026 年 8 月 20 日删除。|运营|工作区管理员 |工作区编辑器 |工作区查看器 |所需权限 |
| - | :-: | :-: | :-: | - |
|列出反馈公式（已弃用）| ✓ | ✓ | ✓ | `feedback:read` |
|获取反馈公式（已弃用）| ✓ | ✓ | ✓ | `feedback:read` |
|创建反馈公式（已弃用） | ✓ | ✓ | ✗ | `feedback:create` |
|更新反馈公式（已弃用）| ✓ | ✓ | ✗ | `feedback:update` |
|删除反馈公式（已弃用）| ✓ | ✓ | ✗ | `feedback:delete` |
|查看具体反馈 | ✓ | ✓ | ✓ | `feedback:read` |
|列出反馈 | ✓ | ✓ | ✓ | `feedback:read` |
|创建反馈 | ✓ | ✓ | ✗ | `feedback:create` |
|积极创建反馈 | ✓ | ✓ | ✗ | `feedback:create` |
|更新反馈 | ✓ | ✓ | ✗ | `feedback:update` |
|删除反馈 | ✓ | ✓ | ✗ | `feedback:delete` |
|批量摄取反馈| ✓ | ✓ | ✗ | `feedback:create` |
|创建反馈摄取令牌 | ✓ | ✓ | ✗ | `feedback:create` |
|列出反馈摄取令牌 | ✓ | ✓ | ✗ | `feedback:create` |
|使用令牌创建反馈（无需身份验证）| ✓ | ✓ | ✓ |不适用（基于代币）|
|列出反馈配置 | ✓ | ✓ | ✓ | `feedback:read` |
|创建反馈配置 | ✓ | ✓ | ✗ | `feedback:create` |
|更新反馈配置 | ✓ | ✓ | ✗ | `feedback:update` |

### 注释队列

LLM 输出的人工审核队列。|运营|工作区管理员 |工作区编辑器 |工作区查看器 |所需权限 |
| - | :-: | :-: | :-: | - |
|列出注释队列 | ✓ | ✓ | ✓ | `annotation-queues:read` |
|获取注释队列 | ✓ | ✓ | ✓ | `annotation-queues:read` |
|创建注释队列 | ✓ | ✓ | ✗ | `annotation-queues:create` |
|更新注释队列 | ✓ | ✓ | ✗ | `annotation-queues:update` |
|删除注释队列| ✓ | ✗ | ✗ | `annotation-queues:delete` |
|填充注释队列 | ✓ | ✓ | ✗ | `annotation-queues:update` |
|从队列中获取运行 | ✓ | ✓ | ✓ | `annotation-queues:read` |
|从队列中获取运行（按索引）| ✓ | ✓ | ✓ | `annotation-queues:read` |
|获取运行队列 | ✓ | ✓ | ✓ | `annotation-queues:read` |
|获取队列总大小 | ✓ | ✓ | ✓ | `annotation-queues:read` |
|获取已归档队列总数 | ✓ | ✓ | ✓ | `annotation-queues:read` |
|获取队列大小 | ✓ | ✓ | ✓ | `annotation-queues:read` |
|将运行添加到队列 | ✓ | ✓ | ✗ | `annotation-queues:update` |
|更新在队列中运行 | ✓ | ✓ | ✗ | `annotation-queues:update` |
|从队列中删除运行 | ✓ | ✓ | ✗ | `annotation-queues:update` |
|从队列中删除运行（批量）| ✓ | ✓ | ✗ | `annotation-queues:update` |
|创建身份标注队列运行状态| ✓ | ✓ | ✗ | `annotation-queues:update` |
|导出存档的运行 | ✓ | ✓ | ✓ | `annotation-queues:read` |

### 自定义应用程序

用户创作的迷你 Web 应用程序在 LangSmith 中呈现。参见[Custom Apps](/langsmith/custom-apps)。|运营|工作区管理员 |工作区编辑器 |工作区查看器 |所需权限 |
| - | :-: | :-: | :-: | - |
|列出自定义应用程序 | ✓ | ✓ | ✓ | `custom-apps:read` |
|获取定制应用程序 | ✓ | ✓ | ✓ | `custom-apps:read` |
|创建自定义应用程序 | ✓ | ✓ | ✗ | `custom-apps:create` |
|更新自定义应用程序 | ✓ | ✓ | ✗ | `custom-apps:update` |
|删除自定义应用程序 | ✓ | ✓ | ✗ | `custom-apps:delete` |
|删除自定义应用程序（批量）| ✓ | ✓ | ✗ | `custom-apps:delete` |
|下载自定义应用程序源 | ✓ | ✓ | ✗ | `custom-apps:download` |
|记录自定义应用程序视图 | ✓ | ✓ | ✓ | `custom-apps:read` |
|在组织范围内共享自定义应用程序 | ✓ | ✓ | ✗ | `custom-apps:update` |
|声明（取消共享）自定义应用程序 | ✓ | ✓ | ✗ | `custom-apps:update` |

### 提示

LangChain Hub 中的提示模板和链。|运营|工作区管理员 |工作区编辑器 |工作区查看器 |所需权限 |
| - | :-: | :-: | :-: | - |
|列出提示存储库 | ✓ | ✓ | ✓ | `prompts:read` |
|查看提示存储库 | ✓ | ✓ | ✓ | `prompts:read` |
|创建提示存储库 | ✓ | ✓ | ✗ | `prompts:create` |
|在提示创建时应用资源标签 | ✓ | ✓ | ✗ | `prompts:tag_on_create` |
| Fork 提示存储库 | ✓ | ✓ | ✗ | `prompts:create` |
|更新提示存储库 | ✓ | ✓ | ✗ | `prompts:update` |
|删除提示存储库 | ✓ | ✓ | ✗ | `prompts:delete` |
|列出提交 | ✓ | ✓ | ✓ | `prompts:read` |
|查看提交 | ✓ | ✓ | ✓ | `prompts:read` |
|推送提交 | ✓ | ✓ | ✗ | `prompts:update` |
|列出存储库标签 | ✓ | ✓ | ✓ | `prompts:read` |
|获取所有标签 | ✓ | ✓ | ✓ | `prompts:read` |
|创建标签 | ✓ | ✓ | ✗ | `prompts:tag` |
|更新标签 | ✓ | ✓ | ✗ | `prompts:tag` |
|删除标签 | ✓ | ✓ | ✗ | `prompts:tag` |
|查看活动 | ✓ | ✓ | ✓ | `prompts:read` |
|列出评论 | ✓ | ✓ | ✓ | `prompts:read` |
|创建评论 | ✓ | ✓ | ✗ | `prompts:read` |
|删除评论 | ✓ | ✓ | ✗ | `prompts:read` |
|切换类似| ✓ | ✓ | ✗ | `prompts:read` |
|优化提示 | ✓ | ✓ | ✗ | `prompts:update` |
|列出优化工作 | ✓ | ✓ | ✓ | `prompts:read` |
|创建优化作业 | ✓ | ✓ | ✗ | `prompts:create` |
|更新优化作业 | ✓ | ✓ | ✗ | `prompts:update` |
|删除优化作业 | ✓ | ✓ | ✗ | `prompts:delete` ||调用提示画布 | ✓ | ✓ | ✗ | `prompts:update` |
|列出快速行动| ✓ | ✓ | ✓ | `prompts:read` |
|创建快速行动 | ✓ | ✓ | ✓ | `prompts:read` |
|删除快速行动 | ✓ | ✓ | ✓ | `prompts:read` |
|更新快动作| ✓ | ✓ | ✓ | `prompts:read` |

> [!注意]
>
> 某些提示操作支持共享提示的公共访问。

### 图表

自定义可视化和仪表板。

|运营|工作区管理员 |工作区编辑器 |工作区查看器 |所需权限 |
| - | :-: | :-: | :-: | - |
|列表图表 | ✓ | ✓ | ✓ | `charts:read` |
|通过 ID 获取图表 | ✓ | ✓ | ✓ | `charts:read` |
|创建图表 | ✓ | ✓ | ✗ | `charts:create` |
|更新图表 | ✓ | ✓ | ✗ | `charts:update` |
|删除图表 | ✓ | ✓ | ✗ | `charts:delete` |
|渲染图表 | ✓ | ✓ | ✓ | `charts:read` |
|列出图表部分 | ✓ | ✓ | ✓ | `charts:read` |
|按 ID 获取图表部分 | ✓ | ✓ | ✓ | `charts:read` |
|创建图表部分 | ✓ | ✓ | ✗ | `charts:create` |
|更新图表部分 | ✓ | ✓ | ✗ | `charts:update` |
|删除图表部分 | ✓ | ✓ | ✗ | `charts:delete` |
|渲染图表部分 | ✓ | ✓ | ✓ | `charts:read` |

### 部署

[LangSmith Agent Server](/langsmith/agent-server) 配置。|运营|工作区管理员 |工作区编辑器 |工作区查看器 |所需权限 |
| - | :-: | :-: | :-: | - |
|创建部署 | ✓ | ✓ | ✗ | `deployments:create` |
|查看部署 | ✓ | ✓ | ✓ | `deployments:read` |
|更新部署 | ✓ | ✓ | ✗ | `deployments:update` |
|删除部署 | ✓ | ✗ | ✗ | `deployments:delete` |

###型号价格图

用于计算运行成本的每个代币模型价格。参见[Cost tracking](/langsmith/cost-tracking)。

|运营|工作区管理员 |工作区编辑器 |工作区查看器 |所需权限 |
| - | :-: | :-: | :-: | - |
|查看型号价格 | ✓ | ✓ | ✓ | `model-price-map:read` |
|创建价格条目模型 | ✓ | ✓ | ✗ | `model-price-map:create` |
|更新型号价格条目 | ✓ | ✓ | ✗ | `model-price-map:update` |
|删除型号价格条目 | ✓ | ✓ | ✗ | `model-price-map:delete` |

> [!注意]
>
> 这些权限取代了 `runs:read` 和 `runs:create` 检查之前限制的型号价格。内置角色保留他们拥有的访问权限。此更改后创建的自定义角色需要显式授予 `model-price-map` 权限；它们在自定义角色编辑器中显示为自己的复选框。

### 工作区设置和管理对于以 ** 或 ** 选项列出的历史工作区管理操作，接受特定于操作的权限或广泛的 `workspaces:manage` 授予。广泛的授予不会取代独立成员、密钥、秘密、模型配置或用户组权限。

|运营|工作区管理员 |工作区编辑器 |工作区查看器 |所需权限 |
| - | :-: | :-: | :-: | - |
|查看工作区信息 | ✓ | ✓ | ✓ | `workspaces:read` |
|查看工作区统计信息 | ✓ | ✓ | ✓ | `workspaces:read` |
|更新工作区名称 | ✓ | ✗ | ✗ | `workspaces:settings:manage` 或 `workspaces:manage` |
|删除工作区 | ✓ | ✗ | ✗ | `workspaces:delete` 或 `workspaces:manage` |
|查看工作区成员 | ✓ | ✓ | ✓ | `workspaces:read` |
|查看活动工作区成员 | ✓ | ✓ | ✓ | `workspaces:read` |
|查看待处理的工作区成员 | ✓ | ✓ | ✓ | `workspaces:read` |
|将成员添加到工作区 | ✓ | ✗ | ✗ | `workspaces:manage-members` |
|添加会员（批量）| ✓ | ✗ | ✗ | `workspaces:manage-members` |
|更新工作区成员角色 | ✓ | ✗ | ✗ | `workspaces:manage-members` |
|删除工作区成员 | ✓ | ✗ | ✗ | `workspaces:manage-members` |
|删除待处理的工作区成员 | ✓ | ✗ | ✗ | `workspaces:manage-members` |
|查看工作区跟踪保留设置 | ✓ | ✓ | ✓ | `workspaces:read` |
|更新工作区延长保留期限（企业）| ⚠ | ✗ | ✗ | (`workspaces:retention:manage` 或 `workspaces:manage`) + `organization:retention:manage` ||查看使用限制 | ✓ | ✓ | ✓ | `workspaces:read` |
|创建、更新或删除使用限制 | ⚠ | ✗ | ✗ | (`workspaces:usage-controls:manage` 或 `workspaces:manage`) + `organization:usage-controls:manage` |
|向成员分配受限工作区角色 | ✓ | ✗ | ✗ | `workspaces:manage-members` + (`workspaces:access-control:assign-restricted` 或 `workspaces:manage`) |
|查看共享实体 | ✓ | ✓ | ✓ | `workspaces:read` |
|批量取消共享实体 | ✓ | ✗ | ✗ | `workspaces:security-policy:manage` 或 `workspaces:manage` |

> [!注意]
>
> 更新工作区保留和管理使用限制还需要工作区管理员角色不包括的组织权限：分别是`organization:retention:manage` 和`organization:usage-controls:manage`。组织管理员和组织操作员同时拥有两者。

### 工作区用户组

用户组在此工作区中拥有的[Workspace-only members and access policies](/langsmith/user-groups#add-workspace-only-members-and-policies)。 `workspaces:manage`不允许这些操作。

|运营|工作区管理员 |工作区编辑器 |工作区查看器 |所需权限 |
| - | :-: | :-: | :-: | - |
|查看有权访问此工作区的用户组及其仅限工作区的成员和策略 | ✓ | ✓ | ✓ | `workspaces:user-groups:read` |
|查看用户组在此工作区中的角色 | ✓ | ✓ | ✓ | `workspaces:user-groups:read` |
|添加或删除仅限工作区的成员 | ✓ | ✗ | ✗ | `workspaces:user-groups:manage-members` |
|附加或分离仅限工作区的访问策略 | ✓ | ✗ | ✗ | `workspaces:user-groups:manage-policies` |

### 标签分配或删除 **代理** 或 **应用程序** 标签需要对目标资源的更新访问权限，而不是标签管理权限。标记请求还需要 `workspaces:read`。其他标签键需要下面列出的管理权限。

|运营|工作区管理员 |工作区编辑器 |工作区查看器 |所需权限 |
| - | :-: | :-: | :-: | - |
|列表标签键 | ✓ | ✓ | ✓ | `workspaces:read` |
|获取标签密钥 | ✓ | ✓ | ✓ | `workspaces:read` |
|创建标签键 | ✓ | ✗ | ✗ | `workspaces:resource-tags:manage` 或 `workspaces:manage` |
|更新标签键 | ✓ | ✗ | ✗ | `workspaces:resource-tags:manage` 或 `workspaces:manage` |
|删除标签键 | ✓ | ✗ | ✗ | `workspaces:resource-tags:manage` 或 `workspaces:manage` |
|列出标签值 | ✓ | ✓ | ✓ | `workspaces:read` |
|获取标签值 | ✓ | ✓ | ✓ | `workspaces:read` |
|创建标签值 | ✓ | ✗ | ✗ | `workspaces:resource-tags:manage` 或 `workspaces:manage` |
|更新标签值 | ✓ | ✗ | ✗ | `workspaces:resource-tags:manage` 或 `workspaces:manage` |
|删除标签值 | ✓ | ✗ | ✗ | `workspaces:resource-tags:manage` 或 `workspaces:manage` |
|列表标签 | ✓ | ✓ | ✓ | `workspaces:read` |
|列出资源标签 | ✓ | ✓ | ✓ | `workspaces:read` |
|列出资源标签（批量）| ✓ | ✓ | ✓ | `workspaces:read` |
|列表标签 | ✓ | ✓ | ✓ | `workspaces:read` |
|创建标签 | ✓ | ⚠ | ✗ | `workspaces:resource-tags:manage` 或 `workspaces:manage` |
|删除标签 | ✓ | ⚠ | ✗ | `workspaces:resource-tags:manage` 或 `workspaces:manage` |

### 批量导出|运营|工作区管理员 |工作区编辑器 |工作区查看器 |所需权限 |
| - | :-: | :-: | :-: | - |
|批量出口清单 | ✓ | ✓ | ✓ | `bulk-exports:read` |
|获取批量导出 | ✓ | ✓ | ✓ | `bulk-exports:read` |
|获取批量导出运行 | ✓ | ✓ | ✓ | `bulk-exports:read` |
|获取批量导出运行 | ✓ | ✓ | ✓ | `bulk-exports:read` |
|创建批量导出 | ✓ | ✗ | ✗ | `bulk-exports:manage`​​ |
|取消批量导出 | ✓ | ✗ | ✗ | `bulk-exports:manage` |
|获取批量出口目的地 | ✓ | ✓ | ✓ | `bulk-exports:read` |
|获取批量出口目的地 | ✓ | ✓ | ✓ | `bulk-exports:read` |
|创建批量导出目的地 | ✓ | ✗ | ✗ | `bulk-exports:manage` |
|更新批量导出目的地 | ✓ | ✗ | ✗ | `bulk-exports:manage` |
|删除批量导出目的地 | ✓ | ✗ | ✗ | `bulk-exports:manage` |
|获取过滤的导出运行 | ✓ | ✓ | ✓ | `bulk-exports:read` |

> [!提示]
>
> `bulk-exports:read` 和 `bulk-exports:manage` 是专用权限，允许您通过 [custom role](/langsmith/rbac#custom-roles) 授予导出访问权限，而无需授予更广泛的 `workspaces:manage` 范围。这对于需要导出跟踪但不能管理工作区、成员或机密的安全团队服务密钥非常有用。

### MCP 服务器

用于扩展功能的模型上下文协议服务器。|运营|工作区管理员 |工作区编辑器 |工作区查看器 |所需权限 |
| - | :-: | :-: | :-: | - |
|列出 MCP 服务器 | ✓ | ✓ | ✓ | `workspaces:read` |
|获取 MCP 服务器 | ✓ | ✓ | ✓ | `workspaces:read` |
|创建MCP服务器 | ✓ | ✓ | ✓ | `workspaces:read` |
|更新MCP服务器| ✓ | ✓ | ✓ | `workspaces:read` |
|删除 MCP 服务器 | ✓ | ✓ | ✓ | `workspaces:read` |

### 舰队

[Fleet](/langsmith/fleet/index) 工作区管理操作。

|运营|工作区管理员 |工作区编辑器 |工作区查看器 |所需权限 |
| - | :-: | :-: | :-: | - |
|查看车队管理部分（使用情况、支出）| ✓ | ✗ | ✗ | `fleet:read-admin-config` |
|管理车队支出限额 | ✓ | ✗ | ✗ | `fleet:write-admin-config` |

内置的[Fleet roles](/langsmith/rbac#fleet-roles)还授予舰队访问权限。舰队管理员在此表中包含这两种权限。

### 法学硕士网关

向[LLM Gateway](/langsmith/llm-gateway)提出请求。

|运营|工作区管理员 |工作区编辑器 |工作区查看器 |所需权限 |
| - | :-: | :-: | :-: | - |
|致电LLM网关| ✓ | ✓ | ✗ | `gateway:invoke` + `workspaces:read` |

在自托管 LangSmith 上，工作区编辑器角色尚不包括 `gateway:invoke`。

内置 [Gateway Invoker](/langsmith/rbac#roles-for-keys-that-langsmith-creates) 角色包含这两种权限。有关如何授予它们，请参阅[LLM Gateway authentication](/langsmith/llm-gateway-authentication#grant-permission-to-call-the-gateway)。

## 用户级操作这些操作可供所有经过身份验证的用户使用，不需要特定的工作区或组织权限：

* 查看自己的用户资料
* 更新自己的用户资料
* 列出用户的组织
* 创建新组织
* 列出待处理的工作区邀请
* 删除待处理的工作区邀请
* 领取待处理的工作区邀请
* 列出待处理的组织邀请
* 删除待处理的组织邀请
* 领取待定组织邀请

## 权限继承

### 组织到工作区

* [Organization Admin](/langsmith/rbac#organization-admin) 自动拥有所有工作区的完全权限。
* [Organization Operator](/langsmith/rbac#organization-operator) 仅在显式添加到具有工作区级别角色的工作区（或他们创建的工作区）时才获得工作区访问权限。
* [Organization User](/langsmith/rbac#organization-user) 和 [Organization Viewer](/langsmith/rbac#organization-viewer) 仅在显式添加到具有工作区级别角色的工作区时才获得工作区访问权限。
* 属于 [user group](/langsmith/user-groups) 并有权访问该工作区的工作区成员也会收到该用户组的工作区角色。
* [Organization Restricted](/langsmith/rbac#organization-restricted) 用户只有在显式添加到具有工作区级别角色的工作区时才能获得工作区访问权限。具有此角色的工作区范围的服务密钥只能访问为该密钥选择的工作区。

详细的角色定义请参见[Organization roles](/langsmith/rbac#organization-roles)和[Workspace roles](/langsmith/rbac#workspace-roles)。### 工作区角色独立性

* 用户在不同的工作空间中可以拥有不同的工作空间角色。
* 用户可能是一个工作空间中的 [Workspace Admin](/langsmith/rbac#workspace-admin)，而另一个工作空间中的 [Workspace Viewer](/langsmith/rbac#workspace-viewer)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/organization-workspace-operations.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。