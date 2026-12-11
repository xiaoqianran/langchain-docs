<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Manage user access in SSO organizations | https://docs.langchain.com/langsmith/jit-invite-sso -->

# 管理 SSO 组织中的用户访问

控制用户如何加入使用具有 JIT 配置、邀请以及默认组织和工作区角色的 SSO 的 LangSmith 组织。

LangSmith 提供灵活的控制，用于管理用户在使用 [Single Sign-On (SSO) authentication](/langsmith/authentication-methods) 时如何加入您的 [organization](/langsmith/administration-overview#organizations)。您可以独立启用或禁用即时 (JIT) 配置和用户邀请，以满足您组织的安全和入职要求。

启用 SSO 后，您有两个独立的设置：[JIT provisioning](#jit-provisioning) 在用户通过 SSO 登录时自动添加用户，而 [invites](#invites) 允许管理员在用户访问组织之前手动邀请他们。 [Configure these settings](#configuration-scenarios) 以任意组合来控制您的用户入门工作流程。

本页介绍了这些设置的工作原理以及如何配置它们。

## 设置

您可以独立控制以下两个设置来管理用户加入您的组织的方式。

### JIT 供应`jit_provisioning_enabled` 设置控制自动用户配置。启用后，通过 SSO 提供商进行身份验证的用户将自动添加到您的 [organization](/langsmith/administration-overview#organizations)，并使用默认的 [organization role](/langsmith/rbac#organization-roles)。他们还在每个默认工作区中接收默认工作区角色。更多详情请参考[Configure default SSO settings](#configure-default-sso-settings)。禁用后，用户必须通过 [SCIM](#scim-integration) 明确邀请或添加，然后才能访问组织。

### 邀请

`invites_enabled` 设置控制手动用户邀请。启用后，[organization administrators](/langsmith/administration-overview#organization-roles) 可以在用户登录之前向用户发送邀请。受邀请的用户可以在通过 SSO 登录时领取邀请。禁用后，不允许手动邀请，用户只能通过 JIT 配置或[SCIM](#scim-integration) 加入。

### 更新设置

您可以在 LangSmith UI 中或使用 LangSmith API 更新这些设置：

> [选项卡] 用户界面
>
> 在 [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-jit-invite-sso) 中：
>
> 1. 导航到 **设置** > **组织** > **访问和安全** > **常规**。
> 2. 根据需要切换 **启用 JIT 配置** 和 **允许邀请**。
> 3. **设置**中的[Configure SSO default workspaces and roles](#configure-default-sso-settings) > **登录和配置** > **SSO**。> [选项卡] API
>
> 使用 [Update organization info](/langsmith/smith-api/orgs/update-current-organization-info) 端点以编程方式更新组织设置：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> curl -X PATCH https://api.smith.langchain.com/api/v1/organizations/current/info \
>   -H "Authorization: Bearer $LANGSMITH_API_KEY" \
>   -H "Content-Type: application/json" \
>   -d '{
>     "jit_provisioning_enabled": true,
>     "invites_enabled": true
>   }'
> ```
>
> 响应包括更新的当前组织配置：
>
> ```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> {
>   "id": "org-uuid",
>   "display_name": "My Organization",
>   "jit_provisioning_enabled": true,
>   "invites_enabled": true,
>   "sso_login_slug": "my-org",
>   ...
> }
> ```

> [!注意]
>
> 如果您使用 [LangSmith self-hosted](/langsmith/self-hosted)，请考虑以下事项：
>
> * JIT 配置和邀请设置仅适用于默认组织（由 `default_sso_provision=true` 标识）。其他组织必须在自托管中使用邀请。
> * 环境变量`SELF_HOSTED_JIT_PROVISIONING_ENABLED`可以全局覆盖JIT配置设置。当设置为 `false` 时，所有组织都会禁用 JIT 配置，无论其各自的设置如何。
> * 有关其他自托管用户管理自定义，请参阅[Customize user management](/langsmith/self-host-user-management)。

## 用户访问如何工作

当用户尝试通过 SSO 登录时，LangSmith 遵循以下决策流程：

1. 用户向 SSO 提供商进行身份验证。
2. LangSmith 检查用户是否已经具有组织访问权限：
   ```
   ├─ YES → User is signed in
   └─ NO → Continue to step 3
   ```
3. 检查邀请是否已启用**以及**是否存在待处理的邀请：
   ```
   ├─ YES → Provision into organization with invite's organization role; provision into workspaces if invite included workspaces
   └─ NO → Continue to step 4
   ```
4. 检查 JIT 配置是否启用：
   ```
   ├─ YES → Automatically provision user with default SSO roles and workspaces
   └─ NO → Deny access (user must be added via SCIM or by administrator)
   ```> [!注意]
>
> 当 JIT 配置和邀请均启用时，**邀请优先**。如果用户有待处理的邀请，则会添加邀请的内容，而不是默认的 SSO 设置。

## 配置场景

### 开放访问（均已启用）

**配置：**

* ✓ 启用 JIT 配置
* ✓ 已启用邀请

**行为：**

* 用户可以通过 SSO 立即登录并自动配置。
* 管理员可以发送邀请来分配特定角色或工作区。
* 受邀用户获取邀请配置；非受邀用户获得默认 SSO 配置。

**示例：**

```
User alex@company.com signs in via SSO:
  - No invite exists → Added to default workspaces with Viewer role

User billy@company.com signs in via SSO:
  - Invite exists for Editor role in "Production" workspace → Added only to "Production" workspace with Editor role (invite takes precedence)
```

### 仅 JIT（邀请已禁用）

**配置：**

* ✓ 启用 JIT 配置
* ✗ 邀请已禁用

**行为：**

* 所有通过 SSO 进行身份验证的用户都会自动配置。
* 管理员无法发送邀请。
* 新成员在每个选定的工作区中接收默认组织角色和默认工作区角色。

### 仅限邀请（禁用 JIT）

**配置：**

* ✗ JIT 配置已禁用
* ✓ 已启用邀请

**行为：*** 用户必须先获得邀请才能访问组织。
* 即使拥有有效的 SSO 凭据，没有邀请的用户也将被拒绝访问。
* 细粒度控制谁可以访问组织。

**示例：**

```
User alex@company.com signs in via SSO:
  - Has pending invite → Successfully joins organization

User billy@company.com signs in via SSO:
  - No invite → Access denied (must request invite from administrator)
```

### 封闭访问（均已禁用）

**配置：**

* ✗ JIT 配置已禁用
* ✗ 邀请已禁用

**行为：**

* SSO 用户无法自动加入组织。
* 无法发送邀请。
* 用户必须通过 SCIM 进行配置，或者一旦用户已经通过 SCIM 成为组织的一部分，则必须由管理员直接进行配置。

## 用户访问快速参考

| JIT 已启用 |已启用邀请 |等待邀请 |结果 |
| - | - | - | - |
| ✓ | ✓ |是的 |已领取邀请（已使用邀请配置）|
| ✓ | ✓ |没有 |自动配置（默认 SSO 配置）|
| ✓ | ✗ |不适用 |自动配置（默认 SSO 配置）|
| ✗ | ✓ |是的 |邀请已领取 |
| ✗ | ✓ |没有 | **访问被拒绝** - 必须受到邀请 |
| ✗ | ✗ |不适用 | **访问被拒绝** - 必须使用 [SCIM](#scim-integration) 或 admin |

## 配置默认 SSO 设置

SSO 默认设置为通过 [JIT provisioning](#jit-provisioning) 添加的新成员设置初始角色和工作区。 [Pending invites take precedence](#how-user-access-works)。更改默认值不会更改现有成员的组织角色或他们在已所属工作区中的角色。启用 JIT 配置后，现有成员下次通过 SSO 登录时，将使用默认工作区角色加入任何新添加的默认工作区。

更改默认值需要 `organization:authentication:manage` 和 `organization:access-control:manage`。要在设置 SSO 提供商后配置它们：

1. 转至 **设置** > **登录和配置** > **SSO** 并打开提供商的设置。
2. 设置**默认组织角色**。选择内置或[custom organization role](/langsmith/rbac#custom-roles)，组织管理员或组织操作员除外。
3. 将 **默认工作区角色** 设置为新成员在每个选定工作区中收到的[workspace role](/langsmith/rbac#workspace-roles)。
4. 将**默认工作区**设置为新成员自动加入的工作区。

如果您不配置默认组织角色，通过 SSO 配置的新成员将收到 [Organization User](/langsmith/rbac#organization-user)。要恢复此默认值，请选择**组织用户**。

## SCIM 集成如果您的组织使用[SCIM](/langsmith/user-management#set-up-scim-for-your-organization)（跨域身份管理系统），则可以通过您的身份提供商自动配置和管理用户。 SCIM 提供了一种与 JIT 和邀请设置一起工作的附加用户管理机制。

> [!注意]
>
> SCIM 组成员身份会覆盖手动分配的角色或通过 JIT 配置分配的角色。如果您使用 SCIM，请考虑禁用 JIT 配置以避免冲突。

## SSO 组同步

[SSO Groups Sync](/langsmith/user-management#sso-groups-sync-alternative) 是 SCIM 的替代品。登录时，它从 SSO 令牌读取组成员身份，并使用 SCIM 命名约定分配组织和工作区角色。

**JIT、邀请和 SCIM 的优先级：**

* **SCIM 管理的分配**：SSO 组同步使这些分配保持不变。
* **手动或 JIT 分配**：匹配的 IdP 角色组可以替换现有的组织或工作区角色。从那时起，SSO Groups Sync 将管理分配。
* **SSO 组同步分配**：LangSmith 在登录时重新评估这些分配，并可以撤销组不再授予的访问权限。我们建议为每个组织选择 SCIM 或 SSO 组同步之一，而不是同时选择两者，以避免混淆优先行为。有关配置和权衡，请参阅[SSO Groups Sync](/langsmith/user-management#sso-groups-sync-alternative)。

## 相关文档

* [Set up SSO with OAuth2.0 and OIDC](/langsmith/self-host-sso)（自托管）
* [Set up SAML SSO](/langsmith/user-management#set-up-saml-sso-for-your-organization)（云）
* [Set up OIDC SSO](/langsmith/user-management#set-up-oidc-sso-for-your-organization)（云）
* [Set up SCIM](/langsmith/user-management#set-up-scim-for-your-organization)
* [User management](/langsmith/user-management)
* [Role-based access control](/langsmith/rbac)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/jit-invite-sso.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。