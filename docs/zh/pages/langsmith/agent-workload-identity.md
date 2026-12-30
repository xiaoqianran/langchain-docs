<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Configure outbound workload identity for an agent | https://docs.langchain.com/langsmith/agent-workload-identity -->

# 为代理配置出站工作负载身份

让已部署的代理服务器使用其代理身份来调用 AWS、Google Cloud 或 Azure，而无需存储云密钥。

出站工作负载身份允许已部署的代理服务器使用短期 LangSmith 令牌登录到您的云。您的云将令牌交换为自己的凭据。代理服务器刷新LangSmith令牌，您的代码使用云提供商的SDK来发出请求。

该身份属于 [agent environment](/langsmith/agent-environments)，而不属于单个部署或启动运行的用户。绑定到同一环境的部署共享其标识。预览部署共享开发标识。

本指南涵盖 AWS、Google Cloud 和 Azure。它不适用于舰队特工、[workspace-level outbound identities](/langsmith/outbound-identities)或[Kubernetes service-account identities](/langsmith/self-hosted-deployment-identities)。

## 开始之前* [Bind an Agent Server deployment to an agent environment](/langsmith/deploy-to-agent-environment)。工作负载身份需要 `langgraph-api` 0.19.0dev6 或更高版本。
* 使用 LangSmith 实例对工作负载身份令牌进行签名。当实例具有工作负载身份颁发者并且部署具有代理环境身份时，**工作负载身份**部分将显示在**代理服务器设置**中。
* 有权创建云信任并授予代理访问其所需资源的权限。发行者在LangSmith云中的工作区之间共享。始终使用**工作负载身份**下显示的确切**代理主题**，而不是通配符。

对于自托管 LangSmith：

* [Enable Sandboxes](/langsmith/enable-self-hosted-sandboxes) 在 **代理服务器设置** 中显示 **工作负载身份**。
* [Configure the signing key](/langsmith/outbound-identities#self-hosted-deployments) 因此LangSmith 可以发行工作负载身份令牌。
* 使您的云提供商可以访问发行人的 OpenID Connect 发现和 JWKS 端点，以便它可以验证令牌。如果您使用 Google Cloud 并且无法公开端点，请将公钥集上传到工作负载身份提供商。

## 配置云信任从 **代理服务器** 视图中，选择您的代理服务器。在右上角，选择齿轮图标（**代理服务器设置**，在某些实例上标记为**部署设置**）。打开 **Workload Identity**，选择您的云提供商，然后使用此处显示的颁发者、受众和 **代理主体**。

> [选项卡] AWS
>
> 要让代理承担 IAM 角色：
>
> 1. 在 AWS IAM 中，[add an OpenID Connect identity provider](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html)。使用来自 LangSmith 的 **提供商 URL** 和 **受众（客户端 ID）**。如果该 URL 的提供程序已存在，请将受众添加到其中，而不删除现有受众。
> 2. 在LangSmith中输入**角色ARN**，生成**信任策略**。将生成的信任声明添加到该角色。它仅允许 `sts:AssumeRoleWithWebIdentity` 用于配置的受众和确切的代理主题。
> 3. 仅向角色授予代理所需的权限。在 **新修订版** 中添加具有此角色 ARN 的 `LANGSMITH_AWS_ROLE_ARN`，然后部署该修订版。
>
> 使用 AWS 开发工具包的默认凭证链。从部署中删除静态 AWS 凭证，以便开发工具包不会选择它们而不是 Web 身份。> [标签] 谷歌云
>
> 让代理使用[Google Cloud Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation-with-other-providers)：
>
> 1. 在 Google Cloud 中，在工作负载身份池中创建 OpenID Connect 提供商。使用 LangSmith 中的 **发行者**、**属性映射**、**属性条件** 和 **允许的受众**。该映射使用令牌的 `sub` 作为 `google.subject`，并且条件将令牌限制在您的工作区中。
> 2. 在LangSmith中输入**提供商资源名称**。使用以`//iam.googleapis.com/projects/`开头的全名，带有项目**编号**，而不是其ID。
> 3. 授予LangSmith 中显示的确切 **主体** 对其所需资源的访问权限。如果代理必须模拟服务帐户，请在该帐户上授予此主体 `roles/iam.workloadIdentityUser`，然后向该帐户授予所需的资源角色。
> 4. 将 `LANGSMITH_GCP_WORKLOAD_IDENTITY_PROVIDER` 设置为 **New Revision** 中的提供者资源名称。对于模拟，还要将 `LANGSMITH_GCP_SERVICE_ACCOUNT` 设置为服务帐户电子邮件。部署修订版。
>
> 在 Google Cloud 客户端中使用应用程序默认凭据。代理服务器将 `GOOGLE_APPLICATION_CREDENTIALS` 设置为其为联合创建的凭据配置。> [选项卡] 天蓝色
>
> 要让代理以 Microsoft Entra 身份登录：
>
> 1. 在 LangSmith 中选择 **应用程序注册** 或 **用户分配的托管身份**，然后输入身份的客户端 ID 和目录租户 ID。
> 2. 将 [federated identity credential](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-create-trust) 添加到该身份。使用 LangSmith 中的 **发行者**、**主题标识符** 和 **受众**，而不是默认受众。
> 3. 仅向身份授予其在目标资源上所需的角色。在 **New Revision** 中设置 `LANGSMITH_AZURE_CLIENT_ID` 和 `LANGSMITH_AZURE_TENANT_ID`，然后部署该修订版本。
>
> 在 Azure SDK 中使用 `WorkloadIdentityCredential` 或 `DefaultAzureCredential`。在启用工作负载标识之前，从部署中删除 `AZURE_CLIENT_SECRET`、`AZURE_CLIENT_CERTIFICATE_PATH` 和 `AZURE_USERNAME`。配置 Azure 工作负载标识时，代理服务器会拒绝这些设置。

## 验证部署的身份

从已部署的代理（而不是本地计算机）运行只读云请求。对于 AWS，调用 STS `GetCallerIdentity` 并确认返回的 ARN 命名预期的假定角色。对于 Google Cloud 或 Azure，读取已配置主体可以访问的测试资源的元数据。如果仅请求无法识别调用者，请在云审核日志中确认调用者。如果云拒绝请求，请将云信任配置中的颁发者、受众和确切代理主体与LangSmith中的值进行比较。如果登录成功但资源请求失败，请检查云身份的权限。验证期间不要记录或返回令牌。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/agent-workload-identity.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。