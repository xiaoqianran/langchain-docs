<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: User management | https://docs.langchain.com/langsmith/user-management -->

# 用户管理

为您的 LangSmith 组织配置基于角色的访问控制、SAML 或 OIDC SSO 以及 SCIM 用户配置。

组织管理员控制谁可以登录LangSmith组织以及每个用户可以在其工作区中执行哪些操作。此页面涵盖三个独立的功能，全部在企业计划中提供：

* [Access control](#set-up-access-control)：创建自定义组织和工作区角色，并将角色分配给成员。
* [SAML SSO](#set-up-saml-sso-for-your-organization) 或 [OIDC SSO](#set-up-oidc-sso-for-your-organization)：让用户通过LangSmith 云上的身份提供商 (IdP) 登录。自托管部署使用 [OAuth2.0 and OIDC](/langsmith/self-host-sso) 代替。
* [SCIM provisioning](#set-up-scim-for-your-organization)：从 IdP 自动添加、更新和删除用户及其角色。

要使用全部三个，请按列出的顺序进行设置。 SCIM 组名称引用角色名称。在云上，SCIM 需要 SAML 或 OIDC SSO。

## 设置访问控制

> [!注意]
>
> 在 LangSmith 云上，可配置的工作区角色、用户组和访问策略需要企业计划。在 Plus 上，所有内置组织角色均可用。参见[role availability by plan](/langsmith/rbac)。

### 选择限制访问的位置

从需要保密的事情开始。如果您可以将该数据保存在单独的工作区中，则不需要为每个项目或跟踪制定规则。|如果您需要限制... |设置... |
| - | - |
|工作区中的一切 | [separate workspace](/langsmith/set-up-hierarchy#set-up-a-workspace)。将敏感数据路由到那里，添加批准的成员，并赋予他们工作区角色。这就是基于角色的访问控制（RBAC）。 |
|必须保留在共享工作区中的选定项目或跟踪 |除了工作空间角色之外，还有[access policy](/langsmith/abac)​​。匹配整个项目的项目标签或单个跟踪的根运行元数据。这就是基于属性的访问控制（ABAC）。 |

有关两种设置的图表，请参阅[Workload isolation](/langsmith/workload-isolation)。

### 选择如何授予访问权限

角色定义了人们可以做什么。用户组允许您向多个人授予相同的访问权限。一起使用角色和组：

|如果您需要... |使用... |
| - | - |
|赋予某人组织范围内的职责，例如管理账单或邀请成员 | [organization role](/langsmith/rbac#organization-roles)。不要更改它以授予对团队跟踪的访问权限。 |
|授予某人在工作空间内的权限，例如查看跟踪或编辑项目 | [workspace role](/langsmith/rbac#workspace-roles)。从仅授予他们所需的现有角色开始。 |
|为同一团队提供工作区角色或访问策略 | [user group](/langsmith/user-groups)。组成员仍然需要属于工作区。 |

### 限制对批准的团队领导的跟踪访问例如，人员团队只希望其批准的潜在客户（而不是其他团队成员）读取其代理的跟踪记录。选择与这些迹线需要去的位置相匹配的设置：

* **跟踪可以进入单独的工作区**：将跟踪发送到那里。添加批准的潜在客户并分配只读工作区角色。检查谁已经具有访问权限，包括 [Organization Admins](/langsmith/set-up-hierarchy#organization-roles)，他们对所有工作区具有管理员访问权限。
* **跟踪必须保留在共享工作区中**：将它们发送到该工作区中的单独跟踪项目。 [Tag the project](/langsmith/set-up-resource-tags) 并使用如下所述的访问策略。

在共享工作区中，使用专用用户组。 [Grant the group access](/langsmith/user-groups#workspaces) 仅适用于此工作区。该策略仅适用于该组可以访问的工作区。在此工作区中，它适用于群组的组织成员及其 [workspace-only members](/langsmith/user-groups#add-workspace-only-members-and-policies)，因此在附加之前请检查这两个列表。

在保存组之前替换默认的 **工作区查看者** 角色。根据今天谁可以读取痕迹来选择角色和政策效果：* **其他成员无法读取这些痕迹**：仅将批准的线索放入组中并使用**允许**。给小组一个[custom workspace role](/langsmith/rbac#custom-roles)，只有`workspaces:read`和`projects:read`。检查每个潜在客户的直接角色、组角色和策略。允许规则无法缩小现有 `runs:read` 授权范围。
* **其他成员已经可以阅读这些痕迹**：将除批准的线索之外的所有读者放入组中。使用 **Deny** 仅阻止匹配的跟踪。授予组 **仅限工作区成员** 以避免授予新的读取权限。确认潜在客户仍有权读取痕迹。匹配的拒绝会覆盖任何允许。

[Create a policy](/langsmith/abac#create-an-access-policy-in-the-ui) 具有与项目标签匹配的 `runs:read` 的 **Project** 规则。

* 如果跟踪也必须共享一个项目，请在同一规则中添加 [root run metadata condition](/langsmith/abac#control-trace-access-with-root-run-metadata)。在发送跟踪之前设置元数据。没有预期元数据的跟踪与拒绝规则不匹配。如果您不能保证标签存在，请改用单独的项目或工作区。在使用此方法之前检查[how trace conditions affect threads, sharing, and experiment comparison](/langsmith/abac#responses-under-metadata-conditions)。
* 如果潜在客户需要通过允许策略跟踪内容，请添加两个 **项目** 规则：`runs:read-inputs` 和 `runs:read-outputs`。使用与`runs:read`相同的条件。参见[Control access to run inputs and outputs](/langsmith/abac#control-access-to-run-inputs-and-outputs)。

创建策略时，将 **角色** 留空。然后[attach the policy to the group](/langsmith/user-groups#access-policies)。在发送敏感数据之前，请使用测试跟踪检查访问情况。策略和用户组更改可能需要大约两分钟才能生效，因此在测试之前请等待：

1. 以已批准的潜在客户和常规工作区成员的身份登录。对于拒绝策略，选择可以在更改之前读取跟踪的成员。
2. 检查跟踪列表和直接链接以查找匹配和不匹配的跟踪。如果您使用元数据，还可以测试不带标签的跟踪。
3. 确认只有领导才能读取受保护的迹线及其预期内容。验证两个用户是否保留对他们所需的其他跟踪的访问权限。
4. 单独检查服务凭证。 [Unshare existing public links](/langsmith/manage-trace#share-a-trace) 如果需要。该政策不会撤销它们。

有关角色权限的更多详细信息，请参阅[Organization and workspace operations](/langsmith/organization-workspace-operations)。

### 创建角色

默认情况下，LangSmith附带一组系统角色：

* `Admin`：拥有工作空间内所有资源的完全访问权限。
* `Viewer`：对工作区中的所有资源具有只读访问权限。
* `Editor`：拥有除工作区管理之外的全部权限（添加/删除用户、更改角色、配置服务密钥）。[Organization Admins and Organization Operators](/langsmith/rbac#organization-roles) 可以创建具有组织或工作空间范围的自定义角色。组织角色授予组织级别的权限。工作区角色控制工作区内的资源。自定义组织角色不授予工作区访问权限。

要创建角色，请转至 **设置** > **组织** > **角色 (RBAC)**，单击 **创建角色**，然后选择 **范围**。输入角色名称和描述，选择权限，然后单击**创建**。创建后范围不能更改。

有关权限排除和默认值，请参阅[Custom roles](/langsmith/rbac#custom-roles)。

### 为用户分配角色

邀请成员或编辑现有成员时，在组织 **设置** > **成员** 中分配组织角色。新的自定义组织角色开始受到限制，因此只有组织管理员和组织操作员可以分配它们，直到管理员删除限制。

组织角色和工作区角色是单独的分配。要分配工作区角色，请导航至 [Organization settings page](https://smith.langchain.com/settings) 的 `Workspaces` 部分中的 `Workspace members` 选项卡。

每个用户都会有一个 **角色** 下拉列表，您可以使用它为他们分配角色。

![Assign Role](https://mintcdn.com/langchain-5e9cc07a/E8FdemkcQxROovD9/langsmith/images/assign-role.png?fit=max\&auto=format\&n=E8FdemkcQxROovD9\&q=85\&s=ec5748a2c884693a24f984cc517a3860)

您还可以邀请具有给定角色的新用户。

![Invite User](https://mintcdn.com/langchain-5e9cc07a/0B2PFrFBMRWNccee/langsmith/images/invite-user.png?fit=max\&auto=format\&n=0B2PFrFBMRWNccee\&q=85\&s=3787cb55cbefcd5c95d6c01b6e9f6e75)## 为您的组织设置 SAML SSO

单点登录 (SSO) 功能**可供企业云**客户通过单一身份验证源访问 LangSmith。这使得管理员可以集中管理用户访问并确保信息更加安全。

LangSmith 的 SSO 配置是使用 SAML（安全断言标记语言）2.0 标准构建的。 SAML 2.0 支持将身份提供商 (IdP) 连接到您的组织，以获得更轻松、更安全的登录体验。

SSO 服务允许用户使用一组凭据（例如，姓名或电子邮件地址和密码）来访问多个应用程序。对于用户已被授予权限的所有应用程序，该服务仅对最终用户进行一次身份验证，并且当用户在同一会话期间切换应用程序时消除进一步的提示。 SSO 的好处包括：* 为组织所有者简化跨系统的用户管理。
* 使组织能够实施自己的安全策略（例如 MFA）。
* 最终用户无需记住和管理多个密码。通过允许跨多个应用程序在一个接入点登录，简化最终用户体验。

### 即时 (JIT) 供应

LangSmith 在使用 SAML SSO 时支持即时配置。这允许通过 SAML SSO 登录的人员以成员身份自动加入组织和选定的工作区。有关管理 JIT 配置和用户邀请的详细信息，请参阅[Manage user access in SSO organizations](/langsmith/jit-invite-sso)。

> [!注意]
>
> JIT 配置仅针对新用户运行，即尚未通过 [different login method](/langsmith/authentication-methods#cloud) 使用相同电子邮件地址访问组织的用户。

### 登录方法和访问

为您的组织完成 SAML SSO 配置后，除了 [other login methods](/langsmith/authentication-methods#cloud) 之外，用户还可以通过 SAML SSO 登录，例如用户名/密码或 Google 身份验证：* 通过SAML SSO登录时，用户只能访问配置了SAML SSO的相应组织。
* 使用 SAML SSO 作为唯一登录方法的用户没有 [personal organizations](/langsmith/administration-overview#organizations)。
* 通过任何其他方法登录时，用户可以访问配置了 SAML SSO 的组织以及他们所属的任何其他组织。

### 仅强制执行 SAML SSO

> [!注意]
>
> 仅当 [invites are enabled](/langsmith/jit-invite-sso#invites) 时，执行 SAML SSO 的组织才支持用户邀请。受邀用户通过 SAML SSO 登录来申领邀请。
> 为了提高自动化用户管理的灵活性，LangSmith 支持 SCIM。

为确保用户仅在使用 SAML SSO 登录且无法使用其他方法登录时才能访问组织，请在 **设置** > **登录和配置** > **SSO** 中打开 **仅 SSO 登录**。一旦发生这种情况，通过非 SSO 登录方法访问组织的用户需要使用 SAML SSO 重新登录。通过关闭此设置可以切换回允许所有登录方法。

> [!注意]
>
> 您必须通过 SAML SSO 登录才能打开 **仅 SSO 登录**。这是为了确保 SAML 设置有效并避免将用户锁定在您的组织之外。有关故障排除，请参阅[SSO FAQs](/langsmith/faq#sso-faqs)。如果您在设置 SAML SSO 时遇到问题，请通过 [support.langchain.com](https://support.langchain.com) 联系 LangChain 支持团队。

### 先决条件

> [!注意]
>
> SAML SSO 适用于 [Enterprise plan](https://www.langchain.com/pricing-langsmith) 上的组织。 [Contact our sales team](https://www.langchain.com/contact-sales) 了解更多。

* 您的身份提供商 (IdP) 必须支持 SAML 2.0 标准。
* 仅[⟦T18⟧](/langsmith/organization-workspace-operations#sso-and-authentication)可以配置SAML SSO。

有关使用 SCIM 和 SAML 进行用户配置和取消配置的说明，请参阅[SCIM setup](#set-up-scim-for-your-organization)。

### 初始配置

> [!注意]
>
> 有关 IdP 特定的配置步骤，请参阅以下内容之一：
>
> * [Entra ID](#entra-id-azure)
> * [Google](#google)
> * [Okta](#okta)

1. 在您的 IdP 中：使用以下详细信息配置 SAML 应用程序，然后复制步骤 3 的元数据 URL 或 XML。

   > [!注意]
   >
   > 以下 URL 取决于您的 LangSmith 组织的区域，而不是您的 IdP 运行所在的云。要查找您所在的区域，请将您打开 LangSmith 的地址与 [Region URLs table](/langsmith/cloud-regions#region-urls) 进行匹配。例如，使用 Entra ID 并在 `smith.langchain.com` 打开 LangSmith 的组织使用 GCP US URL。

   1. 单点登录 URL（或 ACS URL）：

      <table>
        <thead>
          <tr>
            <th>LangSmith地区</th><th>
              网址
            </th>
          </tr>
        </thead>

        <tbody>
          <tr>
            <td>GCP 美国</td>

            <td>
              `https://auth.langchain.com/auth/v1/sso/saml/acs`
            </td>
          </tr>

          <tr>
            <td>GCP 欧盟</td>

            <td>
              `https://eu.auth.langchain.com/auth/v1/sso/saml/acs`
            </td>
          </tr>

          <tr>
            <td>GCP 亚太地区</td>

            <td>
              `https://apac.auth.langchain.com/auth/v1/sso/saml/acs`
            </td>
          </tr>

          <tr>
            <td>AWS 美国</td>

            <td>
              `https://aws.auth.langchain.com/auth/v1/sso/saml/acs`
            </td>
          </tr>

          <tr><td>Azure US</td>
          <td>`https://azure.auth.langchain.com/auth/v1/sso/saml/acs`</td></tr>
        </tbody>
      </table>

   2.受众URI（或SP实体ID）：

      <table>
        <thead>
          <tr>
            <th>LangSmith地区</th>

            <th>
              网址
            </th>
          </tr>
        </thead>

        <tbody>
          <tr>
            <td>GCP 美国</td>

            <td>
              `https://auth.langchain.com/auth/v1/sso/saml/metadata`
            </td>
          </tr>

          <tr>
            <td>GCP 欧盟</td>

            <td>
              `https://eu.auth.langchain.com/auth/v1/sso/saml/metadata`
            </td>
          </tr><tr>
            <td>GCP 亚太地区</td>

            <td>
              `https://apac.auth.langchain.com/auth/v1/sso/saml/metadata`
            </td>
          </tr>

          <tr>
            <td>AWS 美国</td>

            <td>
              `https://aws.auth.langchain.com/auth/v1/sso/saml/metadata`
            </td>
          </tr>

          <tr><td>Azure US</td>
          <td>`https://azure.auth.langchain.com/auth/v1/sso/saml/metadata`</td></tr>
        </tbody>
      </table>

   3.姓名ID格式：电子邮件地址。

   4.应用程序用户名：电子邮件地址。

   5. 所需声明：`sub` 和 `email`。

2. 在 LangSmith 中：转至 **设置** > **登录和配置** > **SSO**，然后单击 **SAML** 旁边的 **设置**。填写所需信息并提交以激活 SSO 登录：

   1. 填写`SAML metadata URL`或`SAML metadata XML`。
   2. 选择`Default workspace role` 和`Default workspaces`。通过 SSO 登录的新用户将被添加到具有所选角色的指定工作区。* 启用 [JIT provisioning](#just-in-time-jit-provisioning) 后，每个通过 SSO 登录的新用户都会获得此角色。选择大多数用户需要的角色，例如`Viewer`或`Editor`。
      * 要为特定用户提供不同的角色，请使用 [SCIM](#set-up-scim-for-your-organization) 或 [SSO Groups Sync](#sso-groups-sync-alternative) 从 IdP 组分配角色。两者都从[group naming convention](#group-naming-convention)后面的组名称中读取角色。
      * 设置完成后，新会员即可[change the default organization role, workspace role, and workspaces](/langsmith/jit-invite-sso#configure-default-sso-settings)。
      * `SAML metadata URL` 和 `SAML metadata XML` 可编辑，无需删除并重新创建 SSO 配置。新元数据必须与当前配置具有相同的实体 ID。当加密密钥轮换或过期时，或者当元数据 URL 更改但 IdP 保持不变时，请编辑它们。

### 首次登录

用户首次登录的方式取决于他们添加到组织的方式：* **未通过 SCIM 配置**（例如，通过 JIT 配置添加）：首次登录时，登录页面上的电子邮件查找找不到用户的组织。从您的 IdP 打开 LangSmith 或使用 **设置** > **登录和配置** > **SSO** 中的唯一登录 URL。
* **通过 SCIM 配置**：任何登录方法都有效，包括从 IdP 打开 LangSmith、登录页面上的电子邮件查找或唯一的登录 URL。

如果出现提示，用户可以通过链接 LangSmith 向他们发送电子邮件来验证他们的电子邮件地址。 [DNS-verified domain](#verify-email-domains-through-dns) 上的用户跳过此步骤。

### SAML 属性映射

> [!注意]
>
> SAML 属性映射是一项 [cloud-only](/langsmith/cloud) 功能。 [Self-hosted](/langsmith/self-hosted) 部署直接使用 IdP 配置 SAML/OIDC 属性 — 请参阅 [Set up SSO with OAuth2.0 and OIDC](/langsmith/self-host-sso)。

LangSmith 云自动将一小组标准 SAML 属性（例如 `email` 和 `sub`）传递到用户的 JWT 上。您的 IdP 发出的任何其他非标准 SAML 属性（例如，`groups` 代表 [SSO Groups Sync](#sso-groups-sync-alternative)）必须在 SAML 属性映射表中显式列出，然后 LangSmith 才能读取它。

**属性流(1:1)：**1. **IdP**：发出具有配置名称的 SAML 属性（例如，`groups`）。
2. **SAML 属性映射**：仅当属性名称出现在 SSO 提供商的 **SAML 属性映射** 表中时，才将属性转发到用户的 JWT。标准属性自动转发；除非明确列出，否则非标准属性将被删除。
3. **LangSmith**：按名称读取 JWT 声明（例如，[SSO Groups Sync](#sso-groups-sync-alternative) 的 **Groups 声明字段**的值）。

属性名称是端到端保留的：IdP 属性名称、SAML 属性映射条目和下游 LangSmith 设置均使用相同的字符串。

#### 配置

在 **设置** > **登录和配置** > **SSO** 中，滚动到 **SAML 属性映射** 部分，并为每个要转发的非标准属性添加一行：|专栏 |描述 |
| - | - |
| **属性名称** |由您的 IdP 发出的 SAML 属性名称。必须与下游期望的 JWT 声明名称 LangSmith 匹配（对于 SSO 组同步，这与 **组声明字段** 值匹配）。 |
| **数组** |如果属性是多值的（字符串列表），请选中此项。不选中标量（单值）属性。示例：检查 `groups`；不选中 `full_name`。 |

单击每个附加属性的“**添加行**”，然后“**保存**”。空映射表意味着没有非标准属性流向 JWT。

### Entra ID (Azure)

有关更多信息，请参阅 Microsoft 的 [documentation](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/add-application-portal-setup-sso)。

**第 1 步：创建新的 Entra ID 应用程序集成**

1. 使用特权角色（例如`Global Administrator`）登录[Azure portal](https://portal.azure.com/#home)。在左侧导航栏选择`Entra ID`服务。

2. 导航到 **企业应用程序**，然后选择 **所有应用程序**。

3. 单击**创建您自己的应用程序**。

4. 在 **创建您自己的应用程序** 窗口中：

   1. 输入您的应用程序的名称（例如，`LangSmith`）。
   2. 选择**集成您在库中找不到的任何其他应用程序（非库）**。

5. 单击“**创建**”。**步骤 2：配置 Entra ID 应用程序并获取 SAML 元数据**

1. 打开您创建的企业应用程序。

2. 在左侧导航栏中，选择**管理** > **单点登录**。

3. 在单点登录页面上，单击“**SAML**”。

4. 更新**基本 SAML 配置**：

   > [!注意]
   >
   > 使用您的 LangSmith 组织区域的行。使用 Entra ID 并不一定意味着您的组织位于 Azure 美国区域。仅当您在 `azure.smith.langchain.com` 打开 LangSmith 时，Azure 美国 URL 才适用。请参阅[Initial configuration](#initial-configuration)查找您所在的地区。

   1.`Identifier (Entity ID)`：

      <table>
        <thead>
          <tr>
            <th>LangSmith地区</th>

            <th>
              网址
            </th>
          </tr>
        </thead>

        <tbody>
          <tr>
            <td>GCP 美国</td>

            <td>
              `https://auth.langchain.com/auth/v1/sso/saml/metadata`
            </td>
          </tr>

          <tr>
            <td>GCP 欧盟</td>

            <td>
              `https://eu.auth.langchain.com/auth/v1/sso/saml/metadata`
            </td>
          </tr>

          <tr>
            <td>GCP 亚太地区</td>

            <td>
              `https://apac.auth.langchain.com/auth/v1/sso/saml/metadata`
            </td>
          </tr>

          <tr>
            <td>AWS 美国</td><td>
              `https://aws.auth.langchain.com/auth/v1/sso/saml/metadata`
            </td>
          </tr>

          <tr><td>Azure US</td>
          <td>`https://azure.auth.langchain.com/auth/v1/sso/saml/metadata`</td></tr>
        </tbody>
      </table>

   2.`Reply URL (Assertion Consumer Service URL)`：

      <table>
        <thead>
          <tr>
            <th>LangSmith地区</th>

            <th>
              网址
            </th>
          </tr>
        </thead>

        <tbody>
          <tr>
            <td>GCP 美国</td>

            <td>
              `https://auth.langchain.com/auth/v1/sso/saml/acs`
            </td>
          </tr>

          <tr>
            <td>GCP 欧盟</td>

            <td>
              `https://eu.auth.langchain.com/auth/v1/sso/saml/acs`
            </td>
          </tr>

          <tr>
            <td>GCP 亚太地区</td>

            <td>
              `https://apac.auth.langchain.com/auth/v1/sso/saml/acs`
            </td>
          </tr>

          <tr>
            <td>AWS 美国</td>

            <td>
              `https://aws.auth.langchain.com/auth/v1/sso/saml/acs`
            </td>
          </tr>

          <tr><td>Azure US</td>
          <td>`https://azure.auth.langchain.com/auth/v1/sso/saml/acs`</td></tr>
        </tbody>
      </table>

   3. 将`Relay State`、`Logout Url`、`Sign on URL` 留空。

   4. 单击“**保存**”。5. 在 **属性和声明** 下，将 `Unique User Identifier (Name ID)` 声明设置为 `user.objectid`，将 `Name identifier format` 设置为 `Persistent`。如果您设置 [SCIM](#set-up-scim-for-your-organization)，SCIM `externalId` 必须与此值匹配。要求参见[NameID format](#nameid-format)。

6. 确保 **命名空间** 中存在以下声明：`http://schemas.xmlsoap.org/ws/2005/05/identity/claims`：

   1.`sub`：`user.objectid`。
   2. `emailaddress`：`user.userprincipalname` 或`user.mail`（如果使用后者，请确保所有用户都在`Contact Information` 下填写了`Email` 字段）。

7. 在基于 SAML 的登录页面上的 **SAML 证书** 下，复制 **应用程序联合元数据 URL**。

**步骤 3：设置 LangSmith SSO 配置**

使用上一步中的元数据 URL，按照 `Fill in required information` 步骤中的 [initial configuration](#initial-configuration) 下的说明进行操作。

**步骤 4：验证 SSO 设置**

1. 将应用程序分配给 Entra ID 中的用户/组：

   1. 选择 **管理** > **用户和组**。

   2. 单击“**添加用户/组**”。

   3. 在 **添加分配** 窗口中：

      1. 在“**用户**”下，单击“**未选择**”。
      2. 搜索要分配给企业应用程序的用户，然后单击“**选择**”。
      3. 验证是否已选择该用户，然后单击“**分配**”。2. 让用户通过**设置** > **登录和配置** > **SSO** 中的唯一登录 URL 登录，或转到 **管理** > **单点登录** 并选择 **使用（应用程序名称）测试单点登录**。

### 谷歌

有关更多信息，请参阅 Google 的 [documentation](https://support.google.com/a/answer/6087519)。

**第 1 步：创建并配置 Google Workspace SAML 应用程序**

1. 确保您已登录具有适当权限的管理员帐户。

2. 在管理控制台中，转至 **菜单** -> **应用程序** -> **网络和移动应用程序**。

3. 单击“**添加应用程序**”，然后单击“**添加自定义 SAML 应用程序**”。

4. 输入应用程序名称，还可以选择上传图标。单击**继续**。

5. 在 Google 身份提供商详细信息页面上，下载 **IDP 元数据** 并保存以用于第 2 步。点击 **继续**。

6. 在`Service Provider Details`窗口中输入：

   1.`ACS URL`：

      <table>
        <thead>
          <tr>
            <th>LangSmith地区</th>

            <th>
              网址
            </th>
          </tr>
        </thead>

        <tbody>
          <tr>
            <td>GCP 美国</td>

            <td>
              `https://auth.langchain.com/auth/v1/sso/saml/acs`
            </td>
          </tr>

          <tr>
            <td>GCP 欧盟</td><td>
              `https://eu.auth.langchain.com/auth/v1/sso/saml/acs`
            </td>
          </tr>

          <tr>
            <td>GCP 亚太地区</td>

            <td>
              `https://apac.auth.langchain.com/auth/v1/sso/saml/acs`
            </td>
          </tr>

          <tr>
            <td>AWS 美国</td>

            <td>
              `https://aws.auth.langchain.com/auth/v1/sso/saml/acs`
            </td>
          </tr>

          <tr><td>Azure US</td>
          <td>`https://azure.auth.langchain.com/auth/v1/sso/saml/acs`</td></tr>
        </tbody>
      </table>

   2.`Entity ID`：

      <table>
        <thead>
          <tr>
            <th>LangSmith地区</th>

            <th>
              网址
            </th>
          </tr>
        </thead>

        <tbody>
          <tr>
            <td>GCP 美国</td>

            <td>
              `https://auth.langchain.com/auth/v1/sso/saml/metadata`
            </td>
          </tr>

          <tr>
            <td>GCP 欧盟</td>

            <td>
              `https://eu.auth.langchain.com/auth/v1/sso/saml/metadata`
            </td>
          </tr>

          <tr>
            <td>GCP 亚太地区</td>

            <td>
              `https://apac.auth.langchain.com/auth/v1/sso/saml/metadata`
            </td>
          </tr>

          <tr>
            <td>AWS 美国</td>

            <td>
              `https://aws.auth.langchain.com/auth/v1/sso/saml/metadata`
            </td>
          </tr><tr><td>Azure US</td>
          <td>`https://azure.auth.langchain.com/auth/v1/sso/saml/metadata`</td></tr>
        </tbody>
      </table>

   3. 将`Start URL` 和`Signed response` 框留空。

   4. 将 `Name ID` 格式设置为 `EMAIL` 并将 `Name ID` 保留为默认值 (`Basic Information > Primary email`)。

   5. 点击`Continue`。

7. 使用 `Add mapping` 确保存在所需的声明：
   1. `Basic Information > Primary email` -> `email`

**步骤 2：设置 LangSmith SSO 配置**

按照 `Fill in required information` 步骤中的 [initial configuration](#initial-configuration) 下的说明进行操作，使用上一步中的 `IDP metadata` 作为元数据 XML。

**第 3 步：在 Google 中打开 SAML 应用程序**

1. 选择`Menu -> Apps -> Web and mobile apps`下的SAML应用程序

2. 点击`User access`。

3.开启服务：

   1. 要为组织中的每个人启用该服务，请单击`On for everyone`，然后单击`Save`。

   2. 要为组织部门启用服务：

      1. 在左侧选择组织单位，然后选择`On`。
      2. 如果服务状态设置为`Inherited`，并且您想要保留更新的设置，即使父设置发生更改，请单击`Override`。
      3. 如果服务状态设置为 `Overridden`，请单击 `Inherit` 恢复为其父级相同的设置，或者单击 `Save` 保留新设置，即使父级设置发生更改也是如此。3. 要为跨组织部门或组织部门内的一组用户启用服务，请选择访问组。详情请参阅[Use groups to customize service access](https://support.google.com/a/answer/9050643)。

4. 确保您的用户用于登录 LangSmith 的电子邮件地址与他们用于登录您的 Google 域的电子邮件地址匹配。

**步骤 4：验证 SSO 设置**

让具有访问权限的用户通过 **设置** > **登录和配置** > **SSO** 中的唯一登录 URL 登录，或转到 Google 中的 SAML 应用程序页面并单击 **测试 SAML 登录**。

### 奥克塔

#### 支持的功能

* IdP 发起的 SSO（单点登录）
* SP发起的SSO
* 即时供应
* 仅强制执行 SSO

#### 配置步骤

有关更多信息，请参阅 Okta 的 [documentation](https://help.okta.com/en-us/content/topics/apps/apps_app_integration_wizard_saml.htm)。

**步骤 1：创建并配置 Okta SAML 应用程序**

> [!注意]
>
> 使用您的 LangSmith 组织区域的 URL。请参阅[Initial configuration](#initial-configuration)查找您所在的地区。

**通过 Okta 集成网络（推荐）**

1. 登录[Okta](https://login.okta.com/)。

2. 在右上角，选择“管理”。从管理区域看不到该按钮。

3. 选择`Browse App Integration Catalog`。

4. 找到并选择LangSmith应用程序。

5. 在应用程序概述页面上，选择添加集成。

6. 将 `ApiUrlBase` 留空。7.填写`AuthHost`：

   <table>
     <thead>
       <tr>
         <th>LangSmith地区</th>

         <th>
           主持人
         </th>
       </tr>
     </thead>

     <tbody>
       <tr>
         <td>GCP 美国</td>

         <td>
           `auth.langchain.com`
         </td>
       </tr>

       <tr>
         <td>GCP 欧盟</td>

         <td>
           `eu.auth.langchain.com`
         </td>
       </tr>

       <tr>
         <td>GCP 亚太地区</td>

         <td>
           `apac.auth.langchain.com`
         </td>
       </tr>

       <tr>
         <td>AWS 美国</td>

         <td>
           `aws.auth.langchain.com`
         </td>
       </tr>

       <tr><td>Azure US</td>
       <td>`azure.auth.langchain.com`</td></tr>
     </tbody>
   </table>

8. （可选，如果也计划使用[SCIM](#set-up-scim-for-your-organization)）填写`LangSmithUrl`：

   <table>
     <thead>
       <tr>
         <th>LangSmith地区</th>

         <th>
           主持人
         </th>
       </tr>
     </thead>

     <tbody>
       <tr>
         <td>GCP 美国</td>

         <td>
           `api.smith.langchain.com`
         </td>
       </tr>

       <tr>
         <td>GCP 欧盟</td>

         <td>
           `eu.api.smith.langchain.com`
         </td>
       </tr>

       <tr>
         <td>GCP 亚太地区</td><td>
           `apac.api.smith.langchain.com`
         </td>
       </tr>

       <tr>
         <td>AWS 美国</td>

         <td>
           `aws.api.smith.langchain.com`
         </td>
       </tr>

       <tr><td>Azure US</td>
       <td>`azure.api.smith.langchain.com`</td></tr>
     </tbody>
   </table>

9. 在“应用程序可见性”下，保持复选框处于未选中状态。

10. 选择下一步。

11. 选择`SAML 2.0`。

12.填写`Sign-On Options`：
    * `Application username format`: `Email`
    * `Update application username on`: `Create and update`

13. 从 **登录选项** 页面复制 **元数据 URL** 以在下一步中使用。

**通过自定义应用程序集成**

> [!注意]
>
> SCIM 可与自定义应用程序集成配合使用，但建议使用 [Okta Integration Network app](#via-okta-integration-network)。有关 SCIM 设置，请参阅[Configure SCIM with a custom SAML app](#scim-custom-saml-app)。

1. 以管理员身份登录 Okta，然后转到 **Okta 管理控制台**。

2. 在 **应用程序** > **应用程序** 下，单击 **创建应用程序集成**。

3. 选择**SAML 2.0**。

4. 输入`App name`（例如`LangSmith`）和可选的**应用程序徽标**，然后单击**下一步**。

5. 在 **配置 SAML** 页面中输入以下信息：

   1.`Single sign-on URL`（`ACS URL`）。保持`Use this for Recipient URL and Destination URL`选中：

      <table>
        <thead>
          <tr>
            <th>LangSmith地区</th><th>
              网址
            </th>
          </tr>
        </thead>

        <tbody>
          <tr>
            <td>GCP 美国</td>

            <td>
              `https://auth.langchain.com/auth/v1/sso/saml/acs`
            </td>
          </tr>

          <tr>
            <td>GCP 欧盟</td>

            <td>
              `https://eu.auth.langchain.com/auth/v1/sso/saml/acs`
            </td>
          </tr>

          <tr>
            <td>GCP 亚太地区</td>

            <td>
              `https://apac.auth.langchain.com/auth/v1/sso/saml/acs`
            </td>
          </tr>

          <tr>
            <td>AWS 美国</td>

            <td>
              `https://aws.auth.langchain.com/auth/v1/sso/saml/acs`
            </td>
          </tr>

          <tr><td>Azure US</td>
          <td>`https://azure.auth.langchain.com/auth/v1/sso/saml/acs`</td></tr>
        </tbody>
      </table>

   2.`Audience URI (SP Entity ID)`：

      <table>
        <thead>
          <tr>
            <th>LangSmith地区</th>

            <th>
              网址
            </th>
          </tr>
        </thead>

        <tbody>
          <tr>
            <td>GCP 美国</td>

            <td>
              `https://auth.langchain.com/auth/v1/sso/saml/metadata`
            </td>
          </tr>

          <tr>
            <td>GCP 欧盟</td>

            <td>
              `https://eu.auth.langchain.com/auth/v1/sso/saml/metadata`
            </td>
          </tr><tr>
            <td>GCP 亚太地区</td>

            <td>
              `https://apac.auth.langchain.com/auth/v1/sso/saml/metadata`
            </td>
          </tr>

          <tr>
            <td>AWS 美国</td>

            <td>
              `https://aws.auth.langchain.com/auth/v1/sso/saml/metadata`
            </td>
          </tr>

          <tr><td>Azure US</td>
          <td>`https://azure.auth.langchain.com/auth/v1/sso/saml/metadata`</td></tr>
        </tbody>
      </table>

   3. `Name ID format`：**持久**。

   4.`Application username`：`email`。

   5. 将其余字段留空或设置为默认值。

   6. 单击**下一步**。

6. 单击“**完成**”。

7. 从 **登录** 页面复制 **元数据 URL** 以在下一步中使用。

**步骤 2：设置 LangSmith SSO 配置**

使用上一步中的元数据 URL，按照 **填写所需信息** 步骤中的 [initial configuration](#initial-configuration) 下的说明进行操作。

**步骤 3：将用户分配给 Okta 中的LangSmith**

1. 在 **应用程序** > **应用程序** 下，选择在步骤 1 中创建的 SAML 应用程序。
2. 在“**分配**”选项卡下，单击“**分配**”，然后单击“**分配给人员**”或“**分配给组**”。
3. 进行所需的选择，然后**分配**和**完成**。

**步骤 4：验证 SSO 设置**让具有访问权限的用户通过 **设置** > **登录和配置** > **SSO** 中的唯一登录 URL 登录，或者让用户从其 Okta 仪表板中选择应用程序。

#### SP 发起的 SSO

配置服务提供商发起的 SSO 后，用户可以使用唯一的登录 URL 登录。您可以在 LangSmith UI 的 **设置** > **登录和配置** > **SSO** 中找到它。

要在登录后将用户发送到特定页面，请将 URL 编码的 `redirect_to` 路径添加到登录 URL：

```text theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
https://smith.langchain.com/sso/login/<slug>?redirect_to=%2Fo%2F<organization-id>%2Fprojects%2Fp%2F<project-id>%2Fr%2F<run-id>
```

该值必须解码为同一主机上的路径，以 `/` 开头。在上面的示例中，它解码为`/o/<organization-id>/projects/p/<project-id>/r/<run-id>`，因此用户登陆该运行。指向另一个主机的值会被拒绝，用户会转至 LangSmith 主页。

对路径进行编码。包含其自己的查询字符串或片段的未编码路径在第一个 `&` 或 `#` 处被截断，这会将用户发送到不完整的目的地。> [!注意]
>
> 大多数链接不需要此参数。直接打开 LangSmith URL，然后使用工作电子邮件通过 **SSO** 登录，用户已返回到该页面。当链接必须自行启动 SAML 登录时，请使用`redirect_to`，例如由脚本生成的链接或与所有通过同一身份提供商登录的用户共享的链接。

## 为您的组织设置 OIDC SSO

LangSmith 云（包括 [BYOC](/langsmith/byoc) 组织）支持使用 OpenID Connect (OIDC) 进行单点登录，作为 [SAML SSO](#set-up-saml-sso-for-your-organization) 的替代方案。每个组织都连接自己的 OIDC 身份提供商 (IdP)，例如 Okta 或 Microsoft Entra ID。一个组织可以同时拥有一个 OIDC 和一个 SAML 配置。它可以[switch between them](#switch-between-saml-and-oidc-sso)而无需锁定成员。

> [!注意]
>
> OIDC SSO 可根据组织在 [Enterprise plan](https://www.langchain.com/pricing-langsmith) 上的请求提供。如需索取，请联系[LangChain support](https://support.langchain.com)。

### 先决条件

* 您的 IdP 必须支持具有客户端密钥的 OIDC 授权代码流、发布发现文档和签名密钥，并返回每个用户的电子邮件地址。
* 仅[⟦T159⟧](/langsmith/organization-workspace-operations#sso-and-authentication)和[⟦T160⟧](/langsmith/rbac#organization-operator)可以配置OIDC SSO。

### 请求 OIDC SSO请使用您的组织 ID 和用户登录时使用的电子邮件域联系 [LangChain support](https://support.langchain.com)，例如 `example.com`。 LangSmith 仅接受来自完全匹配的受信任电子邮件域的 OIDC 登录。当支持人员为您的组织添加域或您自己 [verify it through DNS](#verify-email-domains-through-dns) 时，域就被信任。支持启用 OIDC SSO 后，**设置** > **登录和配置** > **SSO** 将显示 OIDC 表单并列出您的可信电子邮件域。

### 初始配置

1. 在您的 IdP 中：将 LangSmith 注册为使用授权代码流的 OIDC Web 应用程序，范围为 `openid` 和 `email` 以及您所在区域的重定向 URI：

   <table>
     <thead>
       <tr>
         <th>LangSmith地区</th>

         <th>
           网址
         </th>
       </tr>
     </thead>

     <tbody>
       <tr>
         <td>GCP 美国</td>

         <td>
           `https://api.smith.langchain.com/oauth/oidc-sso/callback`
         </td>
       </tr>

       <tr>
         <td>GCP 欧盟</td>

         <td>
           `https://eu.api.smith.langchain.com/oauth/oidc-sso/callback`
         </td>
       </tr>

       <tr>
         <td>GCP 亚太地区</td>

         <td>
           `https://apac.api.smith.langchain.com/oauth/oidc-sso/callback`
         </td>
       </tr>

       <tr>
         <td>AWS 美国</td><td>
           `https://aws.api.smith.langchain.com/oauth/oidc-sso/callback`
         </td>
       </tr>

       <tr><td>Azure US</td>
       <td>`https://azure.api.smith.langchain.com/oauth/oidc-sso/callback`</td></tr>
     </tbody>
   </table>

   LangSmith 不使用注销重定向 URI。
2. 在 LangSmith 中：转至 **设置** > **登录和配置** > **SSO**。如果您的组织已有 SAML SSO，请选择 **OIDC** 选项卡。填写 IdP 的 `Issuer URL`、`Client ID` 和 `Client secret`。为新用户选择`Default workspace role`和`Default workspaces`，然后保存。
   * `Scopes` 可选，默认为`openid email`。 LangSmith 总是添加 `openid`。如果 IdP 未返回用户的电子邮件，登录将失败。
   * LangSmith 再也不会显示客户端秘密。要旋转它，请输入新的密码并保存。
   * 保存后，发行者 URL 和客户端 ID 无法更改。要使用不同的 IdP 应用程序，请删除配置并设置新配置。
   * 设置完成后，新会员即可[change the default organization role, workspace role, and workspaces](/langsmith/jit-invite-sso#configure-default-sso-settings)。
3. 检查页面上显示的`Redirect URI` 是否与您在 IdP 中注册的一致。

### 链接现有帐户**链接到现有帐户** 是 OIDC SSO 设置的 **访问** 部分中的切换开关。它控制当某人使用已有 LangSmith 帐户的电子邮件（例如通过电子邮件和密码、Google 或 SAML SSO）首次通过 OIDC 登录时会发生什么：

* **开启**：OIDC 登录加入该帐户，并且 LangSmith 通知帐户所有者。
* **关闭**（默认）：登录失败。

仅当您的 IdP 是受信任电子邮件域中每封电子邮件的权威时才将其打开。从 SAML SSO 切换需要它。

### 通过 DNS 验证电子邮件域

DNS 域验证可让您通过发布 DNS TXT 记录来证明您的组织拥有电子邮件域。然后，OIDC SSO 信任该域，无需请求支持。相同的设置也适用于 [SAML SSO](#set-up-saml-sso-for-your-organization)，其中已验证域上的用户跳过电子邮件验证步骤。

要验证域：1. 转至 **设置** > **登录和配置** > **SSO** 并选择 **OIDC** 或 **SAML** 选项卡。
2. 在“**DNS 域验证**”下，选择“**编辑**”。
3. 打开 **信任验证域**，添加每个电子邮件域，然后选择 **保存**。 LangSmith 为每个新域生成一条 TXT 记录。
4. 在您​​的 DNS 提供商处，发布 TXT 记录，其中为每个域显示 **TXT 名称** 和 **TXT 值**。记录核实后予以公布。

LangSmith 当该域上的用户登录时检查记录并将成功检查保留一天。之后下次登录时再次检查记录。如果记录消失或查找失败，LangSmith 会拒绝 OIDC 登录，并且 SAML 用户必须验证其电子邮件地址。已验证的域在 **OIDC** 选项卡上显示为 **DNS 验证的域**。* 每个域都完全匹配。验证父域不包括其子域。
* 关闭 **信任验证域** 或删除域会立即阻止 LangSmith 信任它。 LangSmith 拒绝以后从该域进行 OIDC 登录，除非支持人员添加了它。它不会从组织中删除成员或撤消已完成的 SAML 电子邮件验证。
* 支持为您的组织添加的域无需 DNS 检查即可保持受信任。

### 登录

用户从 **SSO** 设置页面上显示的 SSO 登录 URL 登录，格式为 `https://smith.langchain.com/sso/login/<slug>`。用户首次 OIDC 登录后，还可以在登录页面上选择 **SSO** 并输入工作电子邮件。

### 添加用户

OIDC SSO 以与 SAML SSO 相同的方式支持 JIT 配置、邀请、[SSO Groups Sync](#sso-groups-sync-alternative) 和 [SCIM](#set-up-scim-for-your-organization)。请参阅[Manage user access in SSO organizations](/langsmith/jit-invite-sso)。

要要求组织进行 SSO，请在测试用户成功登录后启用**仅 SSO 登录**。您必须通过 SSO 登录才能将其打开。

### 在 SAML 和 OIDC SSO 之间切换

SAML SSO 上的组织可以迁移到 OIDC SSO，而成员不会失去访问权限。 SAML 登录将继续工作，直到您删除 SAML 配置。

要从 SAML 切换到 OIDC：1. [Request OIDC SSO](#request-oidc-sso)，然后在 **OIDC** 选项卡上设置[**Link to Existing Accounts**](#link-existing-accounts) 开关。
2. 在 **登录协议** 下，在私人窗口中打开 OIDC 测试登录 URL 并登录。
3. 选择**OIDC**，然后**切换到 OIDC**。 SSO 登录 URL、登录页面上的 **SSO** 选项以及新邀请现在使用 OIDC。切换需要至少一个受信任的电子邮件域：添加的域支持，或在切换时发布 TXT 记录的 [DNS-verified domain](#verify-email-domains-through-dns)。
4. 要求会员通过OIDC登录一次。 **SAML** 选项卡列出了尚未这样做的成员。
5. 删除SAML 配置。当任何活跃会员尚未通过 OIDC 登录时，LangSmith 会阻止此行为。让这些成员登录，或删除不再需要访问权限的成员。

虽然两种配置都存在，但您可以以相同的方式切换回 SAML。当组织使用 OIDC 并且仍具有 SAML 配置时，**链接到现有帐户**无法关闭。

如果您的组织使用 SCIM，切换会将每个成员的 SSO 登录复制到新协议，以便 SCIM 继续管理相同的用户。

### 删除OIDC配置删除配置会删除成员的 OIDC 登录。成员保留对组织的访问权限，并可以通过其他方式登录。通过 SSO 登录时，您无法删除 SSO 配置，也无法在**仅 SSO 登录**启用时删除最后一项配置。

### OIDC 登录问题排查

|消息或症状 |检查 |
| - | - |
| IdP 拒绝重定向 | IdP 中的重定向 URI 与 **SSO** 设置页面上的重定向 URI 匹配。 |
| “该组织的 SSO 不允许使用您的电子邮件域。” |支持添加用户的电子邮件域名，或者域名为[verified through DNS](#verify-email-domains-through-dns)并且其TXT记录仍然发布。 |
| “使用您的电子邮件的帐户已存在，并且该组织的 SSO 未设置为链接到该帐户。” | **现有帐户的链接**已打开。 |
| “你不是这个组织的活跃成员。” | JIT 配置已开启，或者用户已收到邀请。 |
| “您不是该组织任何授权团体的成员。” |用户的组遵循 [naming convention](#group-naming-convention)，或者 SSO 组同步 [login gate](#behavior) 已关闭。 |

其他问题请联系[LangChain support](https://support.langchain.com)。

## 域登录策略在 LangSmith 云上，域登录策略控制使用其涵盖的 [DNS-verified domains](#verify-email-domains-through-dns) 上的电子邮件地址进行非 SSO 登录。与**仅 SSO 登录**不同，它适用于电子邮件域，而不是在单个组织内进行访问。它匹配确切的域，而不是其子域。

* **`require_sso`**：LangSmith 拒绝密码、Google 和 GitHub 登录，并将用户定向到组织的 SSO 登录。此策略需要 SSO 登录 URL 和LangSmith 中合格的 SSO 提供商。如果缺少该配置，策略不会拒绝非 SSO 登录。您的身份提供商的中断不会触发此回退。
* **`block`**：LangSmith 拒绝相同的登录方法并显示组织的配置消息。此策略需要阻止消息。

策略涵盖应用策略或上次保存域列表时经过 DNS 验证的域。覆盖范围不会随后续 DNS 更改而变化：

* 在再次应用该策略之前，您稍后发布 TXT 记录的域不会受到覆盖。
* 如果您删除某个覆盖域的 TXT 记录，该域将保持覆盖状态。**DNS 域验证**编辑器无法选择策略，但其更改会影响覆盖范围。删除域将结束该域的策略。添加 TXT 记录已解析的域会将其置于策略之下。

这两种策略都不会阻止 SSO 登录或更改 API 密钥或个人访问令牌 (PAT) 身份验证。关闭 **信任验证域** 不会关闭域登录策略。在实施 `require_sso` 之前，请在单独的浏览器会话中测试 SSO 登录。如需配置或删除域登录策略的帮助，请联系 [LangChain support](https://support.langchain.com)。

## 为您的组织设置 SCIM

> [!注意]
>
> [SSO Groups Sync](#sso-groups-sync-alternative) 是 SCIM 的替代方案，不需要您的 IdP 推送组。它在每次登录时从 SSO 令牌读取组成员身份，并使用相同的组命名约定。

跨域身份管理系统 (SCIM) 是一个开放标准，允许用户配置自动化。使用 SCIM，您可以自动在 LangSmith [organization and workspaces](/langsmith/administration-overview) 中配置和取消配置用户，使用户访问与组织的身份提供商保持同步。> [!注意]
>
> SCIM 适用于 [Enterprise plan](https://www.langchain.com/pricing) 上的组织。 [Contact our sales team](https://www.langchain.com/contact-sales) 了解更多。
>
> SCIM 可用于 Helm 图表版本 0.10.41（应用程序版本 0.10.108）及更高版本。
>
> SCIM 支持仅限 API（请参阅下面的说明）。

SCIM 消除了手动用户管理的需要，并确保用户访问始终与组织的身份系统保持同步。这允许：

* **自动用户管理**：根据用户在 IdP 中的状态，自动在 LangSmith 中添加、更新和删除用户。
* **减少管理开销**：无需跨多个系统手动管理用户访问。
* **提高安全性**：离开组织的用户将自动从 LangSmith 取消配置。
* **一致的访问控制**：用户属性和组成员身份在系统之间同步。
* **扩展团队访问控制**：有效管理具有许多工作区和自定义角色的大型团队。
* **角色分配**：为用户组选择特定的 [Organization Roles](/langsmith/rbac#organization-roles) 和 [Workspace Roles](/langsmith/rbac#workspace-roles)。

### 先决条件* 您的组织必须采用企业计划。
* 您的身份提供商 (IdP) 必须支持 SCIM 2.0。
* 只有[Organization Admins](/langsmith/administration-overview#organization-roles)可以配置SCIM。
* 对于云客户：[SAML SSO](#set-up-saml-sso-for-your-organization) 或 [OIDC SSO](#set-up-oidc-sso-for-your-organization) 必须可针对您的组织进行配置。
* 对于自托管客户：必须启用[OAuth with Client Secret](/langsmith/self-host-sso#with-client-secret-recommended)身份验证模式。
* 对于自托管客户，必须允许从身份提供商到LangSmith的网络流量：
  * Microsoft Entra ID 支持将 IP 范围列入白名单或基于代理的解决方案来提供连接。
    （[details](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/use-scim-to-provision-users-and-groups#ip-ranges)）。
  * Okta 支持将 IP 或域列入允许列表 ([details](https://help.okta.com/en-us/content/topics/security/ip-address-allow-listing.htm))
    或基于代理的解决方案 ([details](https://help.okta.com/en-us/content/topics/provisioning/opp/opp-main.htm)) 来提供连接。

> [!注意]
>
> SCIM 连接通常需要 HTTP/1.1 或更高版本。如果您的客户端使用 HTTP/1.0，您可能会遇到 `426 Upgrade Required` 错误。

### 属性和映射

LangSmith 将组映射为通过其名称进行访问：

* **命名约定**：组名称对组织角色以及工作区和工作区角色（可选）进行编码。请参阅[Group naming convention](#group-naming-convention)。
* **用户组**：组名称与[user group](/langsmith/user-groups#sync-user-group-members-from-your-identity-provider)的**IdP组**字段匹配，不需要遵循命名约定。 LangSmith 从中同步用户组的成员。参考[Sync behavior](/langsmith/user-groups#sync-behavior)。#### 组命名约定

> [!警告]
>
> SCIM **不**支持重命名组。组名称是持久的，因为它们必须与 LangSmith 中的角色名称和/或工作区名称匹配。

在自托管 LangSmith 上，[custom organization role version requirement](/langsmith/rbac#custom-roles) 适用于 SCIM 和 SSO 组同步。

组名称告诉 LangSmith 要授予哪个组织角色，以及（可选）要在哪个工作区中授予哪个工作区角色。组名称使用以下形式：

|团体类型|格式|补助金 |
| - | - | - |
|组织管理| `<prefix>Organization Admin` 或 `<prefix>Organization Admins` | `Organization Admin`，以及每个工作空间中的 `Admin` |
|工作空间 | `<prefix><org_role><separator><workspace><separator><workspace_role>` |组织角色以及指定工作区中的工作区角色 |
|自定义组织角色 | `LS<separator><custom_org_role>` |自定义组织角色，无工作区访问权限 |
|自定义组织角色和工作区 | `LS<separator><custom_org_role><separator><workspace><separator><workspace_role>` |自定义组织角色，以及指定工作区中的工作区角色 |

格式的每个部分的工作原理如下：* **`<prefix>`**（内置角色可选）：内置组织角色名称之前的任何文本，例如 `LS:` 或 `Groups-`。自定义组织角色使用 `LS` 后跟分隔符。
* **`<org_role>`**：内置组织角色名称，如`Organization User`。您可以省略内置名称中的空格，因此 `OrganizationUser` 与 `Organization User` 匹配。
* **`<custom_org_role>`**：现有自定义组织角色的显示名称。自定义名称匹配时不区分大小写，忽略周围的空格，并保留内部空格。与内置组织角色不同，自定义组织角色需要 `LS` 前缀，后跟配置的分隔符。在配置其组之前，在 LangSmith 中创建角色。
* **`<separator>`**：默认为冒号 (`:`)。您可以为您的组织[configure a custom separator](#configure-custom-separator)。
* **`<workspace>`**：LangSmith 中显示的工作区名称。此处空格是原义字符，因此 `ProdTeam` 与 `Prod Team` 不匹配。如果工作区名称包含分隔符，例如 `my-team` 和分隔符 `-`，则 LangSmith 会尝试所有可能的分割来查找有效的工作区和角色。* **`<workspace_role>`**：工作区角色名称：`Admin`、`Editor`、`Viewer` 或[custom role](/langsmith/rbac#custom-roles) 的名称。匹配忽略大小写，但空格在这里也是文字字符。完整的 UI 标签（例如 `Workspace Editor`）不匹配。使用 SCIM，LangSmith 会拒绝角色名称不匹配的组，并且您的 IdP 会报告该组的配置错误。对于 [SSO Groups Sync](#sso-groups-sync-alternative)，LangSmith 会跳过该组并且不会报告任何错误。

> [!提示]
>
> 使用 [group name generator](https://enterprise-hub.langchain.com/tools/role-provisioning) 为您的工作区和角色构建格式正确的组名称。

要从 IdP 组授予工作区角色而不使用命名约定，请参阅 [Migrate to user groups](/langsmith/migrate-to-user-groups)。

除非另有说明，以下示例使用默认的冒号分隔符：|团体名称|结果 |
| - | - |
| `LS:Organization Admins` |组织管理|
| `LS:OrganizationAdmins` |组织管理员，省略空格 |
| `Groups-Organization Admins` |组织管理员，带有 `Groups-` 前缀 |
| `Organization Admin` |组织管理员，无前缀 |
| `LS:Organization User:Production:Admin` | `Admin` 在 `Production` 工作区 |
| `LS:OrganizationUser:Production:Editor` | `Production` 中的`Editor`，组织角色中省略了空格 |
| `LS:Organization User:Engineering:Viewer` | `Viewer` 在 `Engineering` 工作区 |
| `LS:Organization User:Production:Annotators` | `Production` 中的自定义角色`Annotators` |
| `LS-Organization User-Production-Admin` | `Production` 中的`Admin`，分隔符设置为`-` |
| `Organization User-Engineering-Viewer` | `Engineering` 中的`Viewer`，分隔符设置为 `-` 并且没有前缀 |

#### 配置自定义分隔符

SSO Groups Sync 也使用 SCIM 组名称分隔符，但在 LangSmith UI 中没有设置。要为您的组织更改它，请使用 `PATCH /api/v1/orgs/current/info` [endpoint](/langsmith/smith-api/orgs/update-current-organization-info)。对于区域 SaaS 部署，请将请求发送到区域主机上的同一路径（`eu.api.smith.langchain.com`、`apac.api.smith.langchain.com` 或 `aws.api.smith.langchain.com`）：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X PATCH $LANGCHAIN_ENDPOINT/api/v1/orgs/current/info \
  -H "X-Api-Key: $LANGCHAIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"scim_group_name_separator": "-"}'
```

分隔符必须是单个字符且为以下字符之一：`:`（冒号）、`-`（连字符）、`_`（下划线）、` `（空格）或 `&`（与符号）。默认值为 `:`（冒号）。> [!注意]
>
> 更改分隔符不会重命名现有 SCIM 组。如果更改分隔符，您还必须更新身份提供商中的组名称才能使用新的分隔符。

### 映射

虽然具体说明取决于身份提供商可能会有所不同，但这些映射显示了 LangSmith SCIM 集成支持的内容：

#### 用户属性

| **LangSmith 应用程序属性** | **身份提供商属性** | **匹配优先级** |
| - | - | - |
| `userName`<sup>1</sup> |电子邮件地址 | |
| `active` | `!deactivated` | |
| `emails[type eq "work"].value` |电子邮件地址<sup>2</sup> | |
| `name.formatted` | `displayName` 或 `givenName + familyName`<sup>3</sup> | |
| `givenName` | `givenName` | |
| `familyName` | `familyName` | |
| `externalId` | `sub`<sup>4</sup> | 1 |

1. LangSmith 不需要`userName`
2. 电子邮件地址为必填项
3. 如果您的`displayName`与`Firstname Lastname`的格式不匹配，请使用计算表达式
4. 为避免不一致，这应与云客户的 SAML `NameID` 断言或自托管的 `sub` OAuth2.0 声明相匹配。

#### 组属性| **LangSmith 应用程序属性** | **身份提供商属性** | **匹配优先级** |
| - | - | - |
| `displayName` | `displayName`<sup>1</sup> | 1 |
| `externalId` | `objectId` | |
| `members` | `members` | |

1. 组必须遵循[Group Naming Convention](#group-naming-convention)部分中描述的命名约定。
   如果您的公司有组命名策略，您应该从 `description` 身份提供商属性进行映射，并
   根据[Group Naming Convention](#group-naming-convention)部分设置描述。

### 配置行为

SCIM 运行后，LangSmith 应用以下规则： 角色优先级决定用户在组冲突时持有哪个角色。电子邮件验证涵盖了云上新用户如何激活其帐户。

#### 角色优先级

SCIM 和 SSO 组同步独立解析组织角色和工作区角色。每个用户在每个工作区都会收到一个组织角色和一个直接角色，而不是每个匹配角色的权限的并集。|范围 |优先级，最高的优先 |
| - | - |
|组织|组织管理员、组织操作员、自定义组织角色、组织用户、组织查看者、组织受限 |
|工作空间 |工作区管理员、自定义工作区角色、工作区编辑器、工作区查看器 |

对于同一范围内的多个自定义角色，不区分大小写的显示名称按 A-Z 排序，最小的角色 ID 打破平局。组创建时间不影响优先级。组织管理员仍然在每个工作区中授予工作区管理员权限。

重命名自定义角色可以更改下次同步时获胜的角色。角色重命名后，现有 SCIM 组保留其存储的角色映射。对于 SSO 组同步，更新 IdP 组名称以匹配新的角色名称。

在 v0.18 之前的自托管 LangSmith 版本中，SCIM 从最近创建的组中选择自定义角色，并且 SSO 组同步使用令牌声明中的组顺序。> [!注意]
>
> 当删除组或从组中删除用户时，他们的访问权限将根据其剩余的组成员身份并遵循优先规则进行更新。
>
> SCIM 组成员身份会覆盖手动分配的角色或通过即时 (JIT) 配置分配的角色。我们建议禁用 JIT 配置以避免冲突。更多详情请参阅[Manage user access in SSO organizations](/langsmith/jit-invite-sso#scim-integration)。

#### 电子邮件验证

仅在云中，使用 SCIM 创建新用户会触发向该用户发送电子邮件。
他们必须通过单击此电子邮件中的链接来验证其电子邮件地址。
该链接将在 24 小时后过期，如果需要，可以通过 SCIM 删除并重新添加用户来重新发送。

### 步骤 1 - 配置 SAML SSO（仅限云）

如果您的组织使用 [OIDC SSO](#set-up-oidc-sso-for-your-organization)，请先进行设置，然后继续[Step 2](#step-2-disable-jit-provisioning)。以下 NameID 要求仅适用于 SAML。

[SAML SSO](#set-up-saml-sso-for-your-organization)配置有两种场景：1. 如果您的组织已配置 SAML SSO，则您应跳过最初添加应用程序（[Add application from Okta Integration Network](#add-application-okta-oin) 或 [Create a new Entra ID application integration](#create-application-entra-id)）的步骤，因为您已经配置了应用程序，只需启用配置。
2. 如果您首次与 SCIM 一起配置 SAML SSO，请首先按照[set up SAML SSO](#set-up-saml-sso-for-your-organization) 的说明进行操作，*然后*按照此处的说明启用 SCIM。

#### 名称 ID 格式

LangSmith 使用 SAML NameID 来识别用户。 NameID 是 SAML 响应中的必填字段，并且不区分大小写。

NameID 必须：

1. 对于每个用户来说都是唯一的。
2. 是一个永不改变的持久值，例如随机生成的唯一用户ID。
3. 每次登录尝试都精确匹配。它不应该依赖于用户输入。

NameID 不应该是电子邮件地址或用户名，因为电子邮件地址和用户名更有可能随着时间的推移而发生变化，并且可能区分大小写。

NameID 格式必须为 `Persistent`，除非您使用的字段（例如电子邮件）需要不同的格式。

### 步骤 2 - 禁用 JIT 配置

在启用 SCIM 之前，请禁用 [Just-in-time (JIT) provisioning](/langsmith/jit-invite-sso#jit-provisioning) 以防止自动和手动用户配置之间的冲突。

#### 禁用云 JIT使用`PATCH /orgs/current/info`[endpoint](/langsmith/smith-api/orgs/update-current-organization-info)。对于区域 SaaS 部署，请将请求发送到区域主机上的同一路径（`eu.api.smith.langchain.com`、`apac.api.smith.langchain.com` 或 `aws.api.smith.langchain.com`）：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X PATCH $LANGCHAIN_ENDPOINT/orgs/current/info \
  -H "X-Api-Key: $LANGCHAIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"jit_provisioning_enabled": false}'
```

#### 禁用自托管的 JIT

从 LangSmith 图表版本 **0.11.14** 开始，您可以使用 SSO 为自托管组织禁用 JIT 配置。要禁用，请设置以下值：

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
commonEnv:
  - name: SELF_HOSTED_JIT_PROVISIONING_ENABLED
    value: "false"
```

### 步骤 3 - 生成 SCIM 不记名令牌

> [!注意]
>
> 在自托管环境中，下面的完整 URL 可能类似于 `https://langsmith.yourdomain.com/api/v1/platform/orgs/current/scim/tokens`（没有子域，请注意 `/api/v1` 路径前缀）或 `https://langsmith.yourdomain.com/subdomain/api/v1/platform/orgs/current/scim/tokens`（带有子域） - 请参阅 [ingress docs](/langsmith/self-host-ingress) 了解更多详细信息。

为您的组织生成 SCIM 不记名令牌。您的 IdP 将使用此令牌来验证 SCIM API 请求。确保正确设置环境变量，例如：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X POST $LANGCHAIN_ENDPOINT/v1/platform/orgs/current/scim/tokens \
  -H "X-Api-Key: $LANGCHAIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"description": "Your description here"}'
```

请注意，SCIM 承载令牌值在对此请求的响应之外不可用。存在这些额外的端点：

* `GET /v1/platform/orgs/current/scim/tokens`
* `GET /v1/platform/orgs/current/scim/tokens/{scim_token_id}`
* `PATCH /v1/platform/orgs/current/scim/tokens/{scim_token_id}`（仅支持`description`字段）
* `DELETE /v1/platform/orgs/current/scim/tokens/{scim_token_id}`

### 第 4 步 - 配置您的身份提供商> [!注意]
>
> 如果您使用 Azure Entra ID（以前称为 Azure AD）或 Okta，则有身份提供商设置的具体说明（请参阅[Azure Entra ID](#azure-entra-id-configuration-steps)、[Okta](#okta)）。上述要求和步骤适用于所有身份提供商。

#### Azure entra ID 配置步骤

有关更多信息，请参阅 Microsoft 的 [documentation](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/user-provisioning)。

> [!注意]
>
> 在自托管安装中，`oid` JWT 声明用作`sub`。
> 参见[this Microsoft Learn link](https://learn.microsoft.com/en-us/answers/questions/5546297/how-to-link-oidc-users-with-scim)
> 和 [the related configuration instructions](/langsmith/self-host-sso#override-sub-claim) 了解更多详细信息。

**步骤 1：在企业应用程序中配置 SCIM**

1. 使用特权角色（例如`Global Administrator`）登录[Azure portal](https://portal.azure.com/#home)。
2. 导航到您现有的 LangSmith 企业应用程序。
3. 在左侧导航中，选择**管理** > **配置**。
4. 单击**开始**。

**步骤 2：配置管理员凭据**

1. 在**管理员凭据**下：

   * **租户网址**：

     <table>
       <thead>
         <tr>
           <th>LangSmith地区</th>

           <th>
             网址
           </th>
         </tr>
       </thead>

       <tbody>
         <tr>
           <td>GCP 美国</td>

           <td>
             `https://api.smith.langchain.com/scim/v2`
           </td>
         </tr><tr>
           <td>GCP 欧盟</td>

           <td>
             `https://eu.api.smith.langchain.com/scim/v2`
           </td>
         </tr>

         <tr>
           <td>GCP 亚太地区</td>

           <td>
             `https://apac.api.smith.langchain.com/scim/v2`
           </td>
         </tr>

         <tr>
           <td>AWS 美国</td>

           <td>
             `https://aws.api.smith.langchain.com/scim/v2`
           </td>
         </tr>

         <tr><td>Azure US</td>
         <td>`https://azure.api.smith.langchain.com/scim/v2`</td></tr>
       </tbody>
     </table>

     * 自托管：`<langsmith_url>/scim/v2`

   * **秘密令牌**：输入在步骤 3 中生成的 SCIM 承载令牌。

2. 单击“**测试连接**”以验证配置。

3. 单击“**保存**”。

**步骤 3：配置属性映射**

在`Mappings`下配置以下属性映射：

**用户属性**

将 **目标对象操作** 设置为 `Create` 和 `Update`（为了安全起见，从禁用 `Delete` 开始）：

| **LangSmith 应用程序属性** | **Microsoft Entra ID 属性** | **匹配优先级** |
| :-: | :-: | :-: |
| `userName` | `userPrincipalName` | |
| `active` | `Not([IsSoftDeleted])` | |
| `emails[type eq "work"].value` | `mail`1 | |
| `name.formatted` | `displayName` 或 `Join(" ", [givenName], [surname])`2 | |
| `externalId` | `objectId`3 | 1 |1. Entra ID 中必须存在用户的电子邮件地址。
2. 如果您的`displayName` 与`Firstname Lastname` 的格式不匹配，请使用`Join` 表达式。
3. 为了避免不一致，这应该与 SAML NameID 断言和 `sub` OAuth2.0 声明相匹配。对于云中的 SAML SSO，所需的 `Unique User Identifier (Name ID)` 声明应为 `user.objectID`，`Name identifier format` 应为 `persistent`。

**组属性**

仅将 **目标对象操作** 设置为 `Create` 和 `Update`（为了安全起见，从禁用 `Delete` 开始）：

| **LangSmith 应用程序属性** | **Microsoft Entra ID 属性** | **匹配优先级** |
| :-: | :-: | :-: |
| `displayName` | `displayName`1 | 1 |
| `externalId` | `objectId` | |
| `members` | `members` | |

1. 组必须遵循 [Group Naming Convention](#group-naming-convention) 部分中描述的命名约定。
   如果您的公司有组命名策略，您应该从 `description` Microsoft Entra ID 属性进行映射，并
   根据[Group Naming Convention](#group-naming-convention)部分设置描述。

**步骤 4：分配用户和组**

1. 在 **应用程序** > **应用程序** 下，选择您的 LangSmith 企业应用程序。
2. 在“**分配**”选项卡下，单击“**分配**”，然后单击“**分配给人员**”或“**分配给组**”。
3. 进行所需的选择，然后**分配**和**完成**。**步骤 5：启用配置**

1. 在**配置**下将**配置状态**设置为`On`。
2. 监控初始同步以确保正确配置用户和组。
3. 验证后，为用户和组映射启用 `Delete` 操作。

故障排除请参考[SSO FAQs](/langsmith/faq#sso-faqs)。如果您在设置 SCIM 时遇到问题，请通过 [support.langchain.com](https://support.langchain.com) 联系 LangChain 支持团队。

#### Okta 配置步骤

> [!注意]
>
> 您必须使用[Okta Lifecycle Management](https://www.okta.com/products/lifecycle-management/)产品。在 Okta 上使用 SCIM 需要此产品层。

**支持的功能**

* 创建用户
* 更新用户属性
* 停用用户
* 群组推送（**无需群组重命名**）
* 导入用户
* 导入组

**步骤 1：从 Okta 集成网络添加应用程序**

> [!注意]
>
> 如果您已经通过 SAML（云）或使用 OIDC（自托管）的 OAuth2.0 配置了 SSO 登录，请跳过此步骤。

对于云，请参阅 [SAML SSO setup](#okta)；对于自托管，请参阅 [OAuth2.0 setup](/langsmith/self-host-sso#okta-idp-setup)。

**步骤 2：配置 API 集成**1. 在常规选项卡中，确保按照[Step 1](#add-application-okta-oin)的说明填写`LangSmithUrl`
2. 在配置选项卡中，选择`Integration`。
3. 选择`Edit`，然后选择`Enable API integration`。
4. 对于 API 令牌，粘贴您的 SCIM 令牌[generated above](#step-3-generate-scim-bearer-token)。
5. 勾选`Import Groups`。
6. 要验证配置，请选择测试 API 凭据。
7. 选择保存。
8. 保存 API 集成详细信息后，左侧会出现新的设置选项卡。选择`To App`。
9. 选择编辑。
10. 选中“创建用户”、“更新用户”和“停用用户”的“启用”复选框。
11. 选择保存。
12. 在“分配”选项卡中分配用户和/或组。分配的用户在您的 LangSmith 组中创建和管理。

**步骤 3：配置用户配置设置**

1. 配置开通：在`Provisioning > To App > Provisioning to App`下，单击`Edit`，然后勾选`Create Users`、`Update User Attributes`、`Deactivate Users`。
2. 在`<application_name> Attribute Mappings`下，设置用户属性映射，如下所示，删除其余内容：

![SCIM Okta User Attributes Mapping](https://mintcdn.com/langchain-5e9cc07a/Fd2sBZqE3DLR7pWt/langsmith/images/scim_okta_user_attributes.png?fit=max\&auto=format\&n=Fd2sBZqE3DLR7pWt\&q=85\&s=4951533e29e0f0f75e7aac74dcfab3bb)

**第 4 步：推送组**

> [!注意]
>
> Okta 不支持除组名称本身之外的组属性，因此组名称 *必须* 遵循 [Group Naming Convention](#group-naming-convention) 部分中描述的命名约定。

按照 Okta 的 [Enable Group Push](https://help.okta.com/en-us/content/topics/users-groups-profiles/usgp-enable-group-push.htm) 说明将组配置为按名称或按规则推送。**使用自定义 SAML 应用程序配置 SCIM**

如果您已通过自定义 SAML 应用程序登录，则有两种选择。

**Add the Okta Integration Network app for SCIM only (recommended).** Add the LangSmith app from the Okta Integration Network, then follow Steps 2 through 4 above.步骤 1 表示配置 SSO 后跳过它，但 SCIM 需要该应用程序，因此无论如何都要添加它。保留其 SAML 设置：您的自定义应用程序将继续处理登录。在“应用程序可见性”下，选中“不向用户显示应用程序图标”，这样用户就不会看到无法登录的磁贴。

**在您的自定义应用程序上启用 SCIM。** 在 **常规** > **应用程序设置**下，将 **配置** 设置为 `SCIM`。然后在 **配置** > **集成** 下，配置：

* **SCIM 连接器基本 URL**：

  <table>
    <thead>
      <tr>
        <th>LangSmith地区</th>

        <th>
          网址
        </th>
      </tr>
    </thead>

    <tbody>
      <tr>
        <td>GCP 美国</td>

        <td>
          `https://api.smith.langchain.com/scim/v2`
        </td>
      </tr>

      <tr>
        <td>GCP 欧盟</td>

        <td>
          `https://eu.api.smith.langchain.com/scim/v2`
        </td>
      </tr><tr>
        <td>GCP 亚太地区</td>

        <td>
          `https://apac.api.smith.langchain.com/scim/v2`
        </td>
      </tr>

      <tr>
        <td>AWS 美国</td>

        <td>
          `https://aws.api.smith.langchain.com/scim/v2`
        </td>
      </tr>

      <tr><td>Azure US</td>
      <td>`https://azure.api.smith.langchain.com/scim/v2`</td></tr>
    </tbody>
  </table>
* **用户的唯一标识符字段**：`userName`
* **支持的配置操作**：`Push New Users`、`Push Profile Updates`、`Push Groups`、`Import Groups`
* **身份验证模式**：`HTTP Header`，使用 SCIM 令牌您[generated above](#step-3-generate-scim-bearer-token)

这些设置取代了步骤 2 的 API 集成。从该步骤中的 **至应用程序** 设置继续：启用创建用户、更新用户和停用用户，然后分配您的用户和组。步骤 3 和 4 涵盖属性映射和组推送。

> [!注意]
>
> 如果 **置备** 未出现在您的应用程序设置中，请检查您的组织是否具有 Okta 生命周期管理，这是 Okta 进行 SCIM 置备所需的。如果您有该选项但仍然缺少该选项，请联系 Okta 启用它。

#### 其他身份提供商

其他身份提供商尚未经过测试，但可能会根据其 SCIM 实现而发挥作用。

### SSO 组同步（替代）> [!注意]
>
> SSO 组同步适用于配置了 SAML 或 OIDC SSO（云）或 OIDC（自托管）的 [Enterprise plan](/langsmith/pricing-plans) 上的组织。 [Contact our sales team](https://www.langchain.com/contact-sales) 了解更多。

对于无法或不愿配置 SCIM 组推送的组织来说，SSO 组同步是[SCIM](#set-up-scim-for-your-organization) 的更简单替代方案。 LangSmith 不是在单独的同步间隔将组从 IdP 推送到 LangSmith，而是在登录时直接从 SSO 令牌中的可配置声明读取组成员身份，并使用与 SCIM 相同的 [naming convention](#group-naming-convention) 应用组织级别和工作区级别角色分配。

#### 何时使用 SSO 组同步与 SCIM

SSO Groups Sync 和 SCIM 在技术上可以共存，但两者都不限于其创建的分配。 SCIM 可以接管任何分配，包括 SSO Groups Sync 管理的分配。 SSO 组同步使 SCIM 管理的分配保持不变。我们建议选择 **每个组织使用一种机制**，而不是同时选择两者，以避免混淆优先行为。| | SSO 组同步 | SCIM |
| - | - | - |
| **同步触发** |每次 SSO 登录时 |来自 IdP 的主动推送（大约 1 小时节奏）|
| **IdP 管理员参与** |最少，只需在 SSO 令牌中包含组 |必需，配置 SCIM 配置应用程序 |
| **取消配置** |延迟到下次登录 |通过 IdP 推送实现近乎实时 |
| **命名约定** |重复使用[SCIM convention](#group-naming-convention) | [SCIM convention](#group-naming-convention) |
| **自定义分隔符** |重用组织级别[⟦T353⟧](#configure-custom-separator)，仅通过 API 设置 | [⟦T354⟧](#configure-custom-separator)，仅通过API设置 |

当 IdP 管理员参与最少且反应性（登录时）同步可接受时，选择 **SSO 组同步**。当需要主动配置/取消配置以及近乎实时的组成员身份更新时，选择 **SCIM**。

#### 配置

1. 在您的 IdP 中：将用户的组成员身份添加到 SSO 令牌声明（默认声明名称：`groups`）。组名称必须遵循[SCIM naming convention](#group-naming-convention)。

2. 在 LangSmith 中：转到 **设置** > **登录和配置** > **SSO**，滚动到 **SSO 组同步** 部分，然后配置以下内容：|设置|描述 |
   | - | - |
   | **启用 SSO 组同步** |根据 SSO 令牌中的组成员身份自动分配工作区角色。 |
   | **组声明字段**（默认`groups`）|包含组成员身份的 SSO 令牌中的声明名称。 |
   | **同步工作区/角色分配** |在每次 SSO 登录时根据组名称更新工作区成员身份和角色。 |
   | **需要匹配的组才能登录** |如果 SSO 令牌不包含与命名约定匹配的组，则阻止登录。 |

3. 对于云上的 SAML SSO：在同一设置页面上，向[SAML Attribute Mapping](#saml-attribute-mapping) 添加一行，其**属性名称**与**组声明字段**值匹配，并选中**数组**。如果没有此行，LangSmith 会在登录时删除组属性，因此不会同步组分配，也不会出现错误。

对于 SAML SSO 配置，您还可以通过 API 将 `PATCH` 发送到 SSO 设置端点来配置这些设置：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X PATCH $LANGCHAIN_ENDPOINT/api/v1/orgs/current/sso-settings/$SSO_PROVIDER_ID \
  -H "X-Api-Key: $LANGCHAIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "sso_groups_enabled": true,
    "sso_groups_claim_field": "groups",
    "sso_groups_role_sync_enabled": true,
    "sso_groups_required": false
  }'
```

> [!警告]
>
> 禁用 SSO 组同步不会删除现有访问权限。 SSO 组配置的用户将保留当前访问权限，直到下次登录。

#### 配置您的 IdP 以发出组 SAML 属性（云）> [!注意]
>
> 本部分仅适用于 **企业云** 上的 SAML SSO。使用云上的 [OIDC SSO](#set-up-oidc-sso-for-your-organization)，将组声明添加到您的 IdP 的 OIDC 应用程序中。自托管客户直接在其 OIDC IdP 中配置组，请参阅 [SSO Groups Sync on self-hosted](/langsmith/self-host-sso#sso-groups-sync)。

要使用户的组成员身份在登录时对 LangSmith 可见，您需要做两件事：

1. 配置 IdP 的 SAML 应用程序以发出多值组属性。
2. 将匹配条目添加到 [SAML Attribute Mapping](#saml-attribute-mapping)，以便属性流向 JWT（选中 **Array**）。

**要求：*** IdP 属性名称（例如 `groups`）必须与 **SAML 属性映射** 条目和 **组声明字段** 值（默认 `groups`）匹配。
* 该属性必须是**多值**（字符串列表），而不是单个分隔字符串。如果您的 IdP 仅支持单值属性，则您需要为每组发出一个属性语句。
* 每个值必须是[SCIM naming convention](#group-naming-convention)后面的组名称。
* 仅处理名称符合约定的组。 LangSmith 忽略与其命名约定不匹配的组，例如组织范围的目录组或应用程序分配组。您无需在 IdP 端过滤掉这些组 - 发出所有组，LangSmith 将跳过不相关的组。

**每个 IdP 设置：**> [选项卡] 奥克塔
>
> 在 LangSmith SAML 应用程序中：
>
> 1. 转至 **目录** > **配置文件编辑器**，然后选择 LangSmith 应用程序的用户配置文件。
> 2. 添加名为 `groups` 且 **Type** `string array` 的自定义属性。
> 3. 在 **Sign On** 上，编辑 SAML 设置并添加属性语句：
> * **名称**： `groups`
> * **名称格式**：`Unspecified`（或`Basic`）
> * **过滤器**：`Matches regex` 和 `.*` 发送所有组，或使用更具限制性的正则表达式（例如 `^LS:.*`）来限制以 LangSmith 为前缀的组。> [选项卡] Entra ID (Azure)
>
> 在LangSmith企业应用程序中：
>
> 1. **单点登录** > **属性和声明** > **添加群组声明**。
> 2. 选择要发出的组。选择`Cloud-only group display names` 需要的**分配给应用程序的组**。此选项不包括嵌套组。
> 3. 设置 **Source 属性**，以便 Entra ID 发送组名称（必须与[naming convention](#group-naming-convention)匹配）而不是对象 ID：
>
> * **在 Entra ID 中创建的组**：选择 `Cloud-only group display names`。
> * **从本地 Active Directory 同步的组**：选择 `sAMAccountName`。 `Cloud-only group display names` 不会发出同步组的名称。
> * **两者**：选择 `sAMAccountName` 并选中 **仅为云组发出组名称**。
>
> 有关详细信息，请参阅 Microsoft 的 [group claims documentation](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-fed-group-claims)。
> 4. 将声明 **名称** 设置为 `groups`（或您配置的 **组声明字段** 值），不带命名空间。

> [选项卡] Google Workspace
>
> Google 的 SAML SSO 本身并不将 Google 群组成员资格作为 SAML 属性发出。要将 SSO Groups Sync 与 Google Workspace 结合使用，您必须：
>
> * 通过目录同步工具管理组成员身份，该工具将组公开为 SAML 属性，或者
> * 请改用[SCIM](#set-up-scim-for-your-organization)，它支持 Google Workspace 的群组推送。#### 组命名示例

组名称遵循 [SCIM naming convention](#group-naming-convention)，包括带有所需 `LS` 前缀的自定义组织角色。 `<workspace_role>` 段按名称接受内置和 [custom workspace roles](/langsmith/rbac#custom-roles)。

|意向 |群组名称示例 |
| - | - |
|组织管理员（授予所有工作区中的工作区管理员权限）| `LS:Organization Admins` |
| `Production` 中的工作区管理员 | `LS:Organization User:Production:Admin` |
| `Engineering` 中的工作区编辑器 | `LS:Organization User:Engineering:Editor` |
| `Marketing` 中的工作区查看器 | `LS:Organization User:Marketing:Viewer` |
| `Production` 中的自定义角色`Annotators` | `LS:Organization User:Production:Annotators` |

#### 行为

* **命名约定**：组名称遵循与 SCIM 相同的格式（例如，`LS:Organization Admins` 表示组织管理员，`LS:Organization User:Production:Editor` 表示工作区范围）。完整格式请参见[Group naming convention](#group-naming-convention)。分隔符通过 [⟦T388⟧](#configure-custom-separator) 按组织进行配置，您只能通过 API 设置，并与 SCIM 共享。
* **格式错误的组名称**：不符合约定的组名称将被静默跳过（记录），并且不会阻止有效组的登录。不会跳过与 [synced user group](/langsmith/user-groups#sync-user-group-members-from-your-identity-provider) 匹配的组。它将用户添加到该用户组。* **登录门**：当启用**需要匹配组才能登录**并且 SSO 令牌包含零个匹配组时，登录将被阻止，并且用户会看到“禁止”页面。如果每个用户都被阻止，请检查 groups 属性是否达到LangSmith（对于云上的 SAML，请参阅[SAML Attribute Mapping](#saml-attribute-mapping)）。与已同步用户组匹配的组将被视为匹配组。
* **优先**：SSO 组同步使 SCIM 管理的分配保持不变。登录时，匹配的 IdP 角色组可以替换手动或通过 JIT 配置分配的组织或工作区角色。然后，SSO Groups Sync 管理该分配，并且如果用户不再与授予该角色的组匹配，则可以撤销该分配。撤销组织成员资格还会删除用户在该组织中的工作区成员资格和个人访问令牌。
* **角色冲突**：组织和工作区角色使用与 SCIM 相同的 [role precedence](#role-precedence)，包括自定义角色。
* **组织管理员传播**：如果用户从其组收到组织管理员角色，他们将被授予所有工作区中的工作区管理员权限（与 SCIM 行为相同）。

#### 注意事项* **取消配置滞后**：与 SCIM（主动推送）不同，SSO 组同步仅在登录时更新。从 IdP 中的组中删除的用户将保留其现有工作区访问权限，直到下次 LangSmith 登录。 **需要匹配组才能登录** 门通过在下次登录时完全阻止用户来缓解这种情况。
* **无追溯同步**：更改角色映射或启用该功能不会更新现有用户，直到他们再次登录。
* **需要命名约定**：客户必须按照 SCIM 约定命名其 IdP 组。如果您的 IdP 组遵循不同的命名策略，则具有基于 `description` 的映射（请参阅 [Group attributes](#group-attributes)）的 SCIM 可能更适合。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/user-management.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。