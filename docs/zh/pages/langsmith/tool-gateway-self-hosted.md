<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Enable the Tool Gateway | https://docs.langchain.com/langsmith/tool-gateway-self-hosted -->

# 启用工具网关

使用 Helm 图表在自托管 LangSmith 安装上启用工具网关，连接 MCP 服务器，并可选择启用内置工具。

工具网关允许代理通过LangSmith调用MCP工具。 LangSmith 存储每个用户使用这些工具的凭据，并在每次呼叫时应用您的代理策略。

本指南使用 Helm 图表在自托管 Kubernetes 安装上启用它。对于 SaaS 等效项，请参阅[Tool Gateway](/langsmith/tool-gateway)。

> [!注意]
>
> 启用工具网关需要 Helm 图表版本 0.18.0-rc.87 或更高版本。

## 启用网关

**1.设置您的主机名**

工具网关在`platform-backend`服务内运行。该图表为安装中的每个组织打开它。 UI 中没有单独的启用步骤。

将 `config.hostname` 设置为安装的 HTTPS 主机名。该图表根据它构建 OAuth 回调 URL。

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
config:
  hostname: "langsmith.example.com"
```

该图表通过现有前端将 `/api/v1/agent-auth/`、`/api/v1/managed-tools/` 和 `/api/v1/agent-policies` 路由到 `platform-backend`。不需要单独的 Ingress。

**2. （可选）允许网络上的 MCP 服务器**

默认情况下，`platform-backend` 阻止解析为私有 IP 地址的 MCP 服务器 URL。要连接在网络内运行的 MCP 服务器，请将其添加到您的 Helm 值中：

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
platformBackend:
  deployment:
    extraEnv:
      - name: SSRF_ALLOW_PRIVATE_IPS_MCP_SERVERS
        value: "true"
```LangSmith 仍然需要 HTTPS URL，并且仍然阻止云元数据端点、本地主机和 `*.svc.cluster.local` 主机名。

**3.申请并验证**

应用图表版本 0.18.0-rc.87 或更高版本的图表。请参阅 [Upgrade an installation](/langsmith/self-host-upgrades) 了解更多说明。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
helm upgrade --install langsmith langchain/langsmith \
  --version <chart-version> \
  -f values.yaml --timeout=20m
```

在 LangSmith UI 中，转到 **工具**，添加 MCP 服务器并连接到它。

## 找到你的回调 URL

当用户将帐户连接到使用 OAuth 的 MCP 服务器时，提供商会将浏览器返回到此 URL。将其作为重定向 URL 添加到您为工具网关注册的每个 OAuth 应用程序。

```txt theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
https://<your-hostname>/api/v1/agent-auth/oauth/callback
```

如果设置`config.basePath`，则 URL 变为`https://<your-hostname>/<basePath>/api/v1/agent-auth/oauth/callback`。

## 启用内置工具（可选）

Gmail、Outlook、Slack 等内置工具运行在内置工具服务器上。图表默认部署它，因此您不需要启用 Fleet。您启用的每个提供商都需要一个 OAuth 应用程序。

### 开始之前

* **启用工具服务器**：保留`fleetToolServer.enabled: true`，这是默认值。如果设置为`false`，**工具**页面不会列出任何内置工具。
* **提供商访问**：与每个提供商一起创建 OAuth 应用程序的权限，以及提供商需要时的管理员批准。您可以为每个应用程序安装一次进行配置。所有组织和工作区都使用相同的提供商应用程序。每个用户的连接和令牌都保留在自己的工作区中。

使用 API 密钥的内置工具（例如 Tavily 和 Exa）不需要部署配置。每个工作区都会在 **设置** > **工作区机密** 下添加其密钥。

> [!警告]
>
> 如果您还运行 Fleet，则工具网关回调 URL 与 Fleet OAuth 回调 `/host-oauth-callback/<provider-id>` 不同。如果您已配置队列 OAuth 提供商，请将 [Tool Gateway callback URL](#find-your-callback-url) 添加到每个应用程序作为附加重定向 URL。

### 创建 OAuth 应用程序

仅为您启用的提供商创建应用程序。每个应用程序必须允许工具网关请求的范围。如果应用程序不允许所请求的范围，则提供商会拒绝同意请求。> [标签] 谷歌
>
> 一款 Google OAuth 应用程序支持 Gmail、日历、云端硬盘、文档、表格、幻灯片、Meet 和 BigQuery 工具。
>
> 1. 在 Google Cloud 控制台中，打开 **API 和服务** > **凭据** 并创建 **Web 应用程序** 类型的 **OAuth 客户端 ID**。
>
> 2. 在 **授权重定向 URI** 下，添加您的 [callback URL](#find-your-callback-url)。
>
> 3. 在**启用的 API 和服务**下，为您使用的工具启用 API。
>
> 4. 在 OAuth 同意屏幕上，添加以下范围：
>
> `openid`、`.../auth/userinfo.email`、`.../auth/userinfo.profile`、`.../auth/gmail.modify`、`.../auth/calendar.events`、`.../auth/calendar.freebusy`、`.../auth/calendar.calendarlist.readonly`、`.../auth/drive`、`.../auth/drive.file`、`.../auth/documents`、 `.../auth/spreadsheets`、`.../auth/presentations`、`.../auth/meetings.space.created`、`.../auth/meetings.space.readonly`、`.../auth/bigquery`
>
> 5. 将某个 Google Workspace 组织的同意屏幕设置为**内部**，或将其发布。在**测试**模式下，只有列出的测试用户可以连接，并且他们的访问会在 7 天后停止。
>
> 6. 复制 **客户端 ID** 和 **客户端密钥**。
>
> 如果访问在 7 天后停止，则同意屏幕处于 **测试** 模式。将其设置为**内部**或发布它，然后再次连接。> [标签] 微软
>
> 注册一个 Microsoft Entra 应用程序即可启用 Outlook、Teams、SharePoint、OneDrive、Word、Excel 和 PowerPoint 工具。
>
> 1. 在 Microsoft Entra 管理中心中，打开 **应用程序注册** 并选择 **新注册**。
> 2. 在**支持的帐户类型**下，选择单租户或多租户选项。对于单租户应用程序，请配置两个特定于租户的 OAuth 端点，如 [Override OAuth endpoints](#override-oauth-endpoints) 中所述。如果没有覆盖，工具网关将使用 `common` 端点，单租户应用程序会拒绝该端点。
> 3. 在 **重定向 URI** 下，选择 **Web** 并输入您的 [callback URL](#find-your-callback-url)。
> 4. 打开 **API 权限** 并添加以下 Microsoft Graph **委派** 权限：
>
> `User.Read`、`Mail.ReadWrite`、`Mail.Send`、`Mail.ReadWrite.Shared`、`Mail.Send.Shared`、`Calendars.ReadBasic`、`Calendars.ReadWrite`、`Calendars.ReadWrite.Shared`、`Files.ReadWrite`、`Files.ReadWrite.All`、 `Sites.ReadWrite.All`、`Team.ReadBasic.All`、`Channel.Create`、`Channel.ReadBasic.All`、`ChannelMessage.Read.All`、`ChannelMessage.Send`、`Chat.Create`、`Chat.ReadWrite`
>
> 工具网关还请求 `openid`、`profile`、`email` 和 `offline_access`。
> 5. 如果您的租户需要，请选择 **授予管理员同意**。
> 6. 打开 **Certificates & Secrets** 并配置客户端凭据：
> * **客户端密钥**：创建客户端密钥并复制密钥**值**（不是 **密钥 ID**）和 **应用程序（客户端）ID**。> * **证书**：在 **证书** 下，上传您的公共 X.509 证书并复制 **应用程序（客户端）ID**。将客户机密留空。参见[Authenticate Microsoft with a certificate](#authenticate-microsoft-with-a-certificate)。
>
> 如果登录失败并显示 `AADSTS50194`，请为单租户应用程序配置特定于租户的端点，或将 **支持的帐户类型** 更改为多租户选项。对于 `AADSTS700016`，检查两个端点中的租户 ID 是否与您注册应用程序的租户匹配。 `AADSTS700027` 表示 Entra 无法验证客户端断言签名。检查 `MICROSOFT_OAUTH_CLIENT_CERTIFICATE` 的 SHA-256 指纹是否与您配置的客户端 ID 的应用程序上注册的证书匹配，并且该证书尚未过期。

> [选项卡] 松弛
>
> 1. 打开[Your Apps](https://api.slack.com/apps)，选择**创建新应用** > **从头开始**。
>
> 2. 打开 **OAuth & Permissions** 并在 **Redirect URLs** 下添加您的 [callback URL](#find-your-callback-url)。
>
> 3. 在 **Bot 令牌范围** 下，添加：
>
> `channels:history`、`channels:read`、`chat:write`、`files:write`、`groups:history`、`groups:read`、`im:history`、`im:read`、`im:write`、`mpim:history`、 `mpim:read`、`users:read`、`users:read.email`
>
> 4. 保持令牌轮换禁用。
>
> 5. 打开**基本信息** > **应用凭证**，复制**客户端ID**和**客户端密钥**。使用客户端 ID，而不是应用程序 ID。> [选项卡] 线性
>
> 1. 在 Linear 中，打开 **设置** > **API** > **应用程序** 并创建 OAuth 应用程序。
> 2. 添加您的 [callback URL](#find-your-callback-url) 作为回调 URL。
> 3. 复制 **客户端 ID** 和 **客户端密钥**。工具网关请求 `read` 和 `write` 范围。

> [标签] 领英
>
> 1. 在[LinkedIn Developer Portal](https://www.linkedin.com/developers/apps)中创建一个应用程序。
> 2. 在**身份验证**选项卡上，在**授权的重定向 URL** 下添加您的 [callback URL](#find-your-callback-url)。
> 3. 在 **产品** 选项卡上，添加授予 `openid`、`profile`、`email` 和 `w_member_social` 的产品。
> 4. 复制 **客户端 ID** 和 **客户端密钥**。

> [选项卡] Salesforce
>
> 1. 在 Salesforce 设置中，创建启用 OAuth 的 **外部客户端应用程序**。
> 2. 添加您的[callback URL](#find-your-callback-url)作为回调URL。
> 3. 添加 OAuth 范围 **通过 API (api)** 管理用户数据和 **随时执行请求（refresh_token、offline_access）**。
> 4. 保持 **Web 服务器流需要机密** 启用。
> 5. 复制**消费者密钥**和**消费者秘密**。新应用程序最多可能需要 30 分钟才能可用。
>
> 工具网关默认通过`login.salesforce.com`登录用户。要更改授权和令牌端点，请参阅[Override OAuth endpoints](#override-oauth-endpoints)。
>
> 不支持需要 `test.salesforce.com` 的沙盒组织。> [选项卡] GitHub
>
> GitHub 使用 GitHub 应用程序，而不是 OAuth 应用程序。
>
> 1. 在您组织的**开发者设置**中创建 GitHub 应用程序。
> 2. 在 **Callback URL** 下添加您的 [callback URL](#find-your-callback-url)。
> 3. 在**存储库权限**下，授予**内容**、**问题**、**拉取请求** 读取和写入以及**元数据** 读取。在**帐户权限**下，授予**电子邮件地址**读取权限。
> 4. 复制 **客户端 ID** 并生成 **客户端密钥**。
> 5. 生成随机状态签名秘密，例如使用`openssl rand -hex 32`。

### 将凭证添加到您的 Helm 值中

`platform-backend` 从这些环境变量中读取每个应用程序的凭据。为您启用的每个提供程序设置这两个变量。对于 Microsoft，您可以配置 [certificate authentication](#authenticate-microsoft-with-a-certificate) 而不是设置 `MICROSOFT_OAUTH_CLIENT_SECRET`。如果所需变量为空，则提供程序将保持不可用状态，并且 **Connect** 显示它尚未配置。

|供应商|客户端 ID 变量 |客户端秘密变量 |
| - | - | - |
|谷歌 | `GOOGLE_OAUTH_CLIENT_ID` | `GOOGLE_OAUTH_CLIENT_SECRET` |
|微软 | `MICROSOFT_OAUTH_CLIENT_ID` | `MICROSOFT_OAUTH_CLIENT_SECRET` |
|松弛| `SLACK_OAUTH_CLIENT_ID` | `SLACK_OAUTH_CLIENT_SECRET` |
|线性| `LINEAR_OAUTH_CLIENT_ID` | `LINEAR_OAUTH_CLIENT_SECRET` |
|领英 | `LINKEDIN_OAUTH_CLIENT_ID` | `LINKEDIN_OAUTH_CLIENT_SECRET` |
|销售人员 | `SALESFORCE_OAUTH_CLIENT_ID` | `SALESFORCE_OAUTH_CLIENT_SECRET` |
| GitHub | `FLEET_GITHUB_APP_CLIENT_ID` | `FLEET_GITHUB_APP_CLIENT_SECRET` |GitHub 还需要`FLEET_GITHUB_APP_STATE_JWT_SECRET`。如果没有它，`platform-backend` 会记录错误并且不会注册 GitHub 应用程序回调和 Webhook 路由。

1. 在 LangSmith 命名空间中创建 Kubernetes Secret。仅包含您启用的提供程序，并使文件不受版本控制。

   ```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   apiVersion: v1
   kind: Secret
   metadata:
     name: tool-gateway-oauth-apps
     namespace: "<your-langsmith-namespace>"
   type: Opaque
   stringData:
     google-client-id: "<your-google-client-id>"
     google-client-secret: "<your-google-client-secret>"
     slack-client-id: "<your-slack-client-id>"
     slack-client-secret: "<your-slack-client-secret>"
   ```

   ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   kubectl apply -f tool-gateway-oauth-apps.yaml
   ```

2. 将每个提供商的一对条目添加到`platformBackend.deployment.extraEnv`。保留您现有的条目。

   ```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   platformBackend:
     deployment:
       extraEnv:
         - name: GOOGLE_OAUTH_CLIENT_ID
           valueFrom:
             secretKeyRef:
               name: tool-gateway-oauth-apps
               key: google-client-id
         - name: GOOGLE_OAUTH_CLIENT_SECRET
           valueFrom:
             secretKeyRef:
               name: tool-gateway-oauth-apps
               key: google-client-secret
         # Repeat for each provider that you enable.
   ```

   请勿添加 `MANAGED_TOOLS_EMBEDDED`、`LANGSMITH_SIGNING_JWKS`、`API_KEY_SALT` 或 `AGENT_BUILDER_ENCRYPTION_KEY` 至 `extraEnv`。图表已经设置了它们，并且重复的名称会导致 Helm 渲染失败。

3. 应用图表。如果稍后仅更改 Secret，请重新启动 `platform-backend` 并等待部署完成。这些命令使用默认的 `langsmith-platform-backend` 部署名称。要找到你的，请运行 `kubectl get deployments -n "<your-langsmith-namespace>"`：

   ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   kubectl rollout restart deployment/langsmith-platform-backend -n "<your-langsmith-namespace>"
   kubectl rollout status deployment/langsmith-platform-backend -n "<your-langsmith-namespace>"
   ```

4. 在LangSmith UI 中，转到**工具**，选择内置工具，单击**连接**，然后完成同意屏幕。

### 使用证书对 Microsoft 进行身份验证

要在没有静态客户端密钥的情况下对内置工具的 Microsoft 应用程序进行身份验证，请配置 RFC 7523 `private_key_jwt` 身份验证。这些变量仅配置该应用程序。它们不适用于通过 [Manual OAuth](/langsmith/tool-gateway-servers#choose-what-credentials-the-server-needs) 使用您自己的 OAuth 应用程序的 [Fleet OAuth providers](/langsmith/enable-self-hosted-fleet)、[LangSmith sign-in with SSO](/langsmith/self-host-sso) 或 MCP 服务器。`platform-backend` 使用 RSA 私钥签署 5 分钟 `client_assertion` JWT，并在 JWT 标头中包含证书的 SHA-256 指纹 (`x5t#S256`)。

> [!注意]
>
> 内置 Microsoft 提供程序的证书身份验证需要 LangSmith v0.18.2026120900 或更高版本（Helm 图表版本 0.18.23 或更高版本）。早期版本忽略这些变量。

在 `platformBackend.deployment.extraEnv` 和 `MICROSOFT_OAUTH_CLIENT_ID` 中设置这些变量，并删除 `MICROSOFT_OAUTH_CLIENT_SECRET`：

|变量|必填|描述 |
| - | - | - |
| `MICROSOFT_OAUTH_CLIENT_PRIVATE_KEY` |是的 | PEM 格式（PKCS#1 或 PKCS#8）的未加密 RSA 私钥，2048 位或更大。 |
| `MICROSOFT_OAUTH_CLIENT_CERTIFICATE` |是的 |在其有效期窗口（`NotBefore` 到 `NotAfter`）内匹配 PEM 格式的 X.509 叶证书。 |
| `MICROSOFT_OAUTH_CLIENT_ASSERTION_SIGNING_ALG` |没有 | JWT 签名算法：`PS256`（默认）或`RS256`。 |

验证和优先规则：* **均未设置证书变量**：如果 `MICROSOFT_OAUTH_CLIENT_PRIVATE_KEY` 和 `MICROSOFT_OAUTH_CLIENT_CERTIFICATE` 均未设置或为空，则 `platform-backend` 使用`MICROSOFT_OAUTH_CLIENT_SECRET`（如果已设置）。
* **失败关闭验证**：如果设置了任一证书变量，`platform-backend` 将在启动时验证私钥和证书。如果其中之一丢失、格式错误、加密、非 RSA、小于 2048 位、不匹配或超出其有效窗口，或者如果 `MICROSOFT_OAUTH_CLIENT_ASSERTION_SIGNING_ALG` 设置为 `PS256` 或 `RS256` 以外的值，则启动会记录错误并禁用 Microsoft，而不会回退到 `MICROSOFT_OAUTH_CLIENT_SECRET`。
* **签名算法为空**：在证书模式下，未设置或为空的`MICROSOFT_OAUTH_CLIENT_ASSERTION_SIGNING_ALG`默认为`PS256`。
* **设置了两个凭据**：如果同时设置了证书凭据和 `MICROSOFT_OAUTH_CLIENT_SECRET`，则 `platform-backend` 使用 `private_key_jwt`，忽略客户端密钥，并记录警告。
* **仅限签名算法**：如果仅将 `MICROSOFT_OAUTH_CLIENT_ASSERTION_SIGNING_ALG` 与 `MICROSOFT_OAUTH_CLIENT_SECRET` 一起设置，则 `platform-backend` 会记录警告并保持客户端秘密身份验证处于活动状态。

配置证书身份验证：

1. 使用 `--from-file` 创建 Kubernetes Secret，以便 PEM 换行符保持不变：

   ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   kubectl create secret generic tool-gateway-microsoft-oauth \
     -n "<your-langsmith-namespace>" \
     --from-literal=client-id="<your-microsoft-client-id>" \
     --from-file=client-private-key=./ms-oauth-key.pem \
     --from-file=client-certificate=./ms-oauth-cert.pem
   ```

2. 将这些条目添加到`platformBackend.deployment.extraEnv`。如果您已经配置了引用 `tool-gateway-oauth-apps` 的 Microsoft 条目，请将它们替换为这些条目，这样 `MICROSOFT_OAUTH_CLIENT_ID` 就不会被定义两次：

   ```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   platformBackend:
     deployment:
       extraEnv:
         - name: MICROSOFT_OAUTH_CLIENT_ID
           valueFrom:
             secretKeyRef:
               name: tool-gateway-microsoft-oauth
               key: client-id
         - name: MICROSOFT_OAUTH_CLIENT_PRIVATE_KEY
           valueFrom:
             secretKeyRef:
               name: tool-gateway-microsoft-oauth
               key: client-private-key
         - name: MICROSOFT_OAUTH_CLIENT_CERTIFICATE
           valueFrom:
             secretKeyRef:
               name: tool-gateway-microsoft-oauth
               key: client-certificate
         # Optional: defaults to PS256. Allowed values: PS256, RS256.
         - name: MICROSOFT_OAUTH_CLIENT_ASSERTION_SIGNING_ALG
           value: "PS256"
   ```3. 应用图表。如果仅更改了 Secret，则[restart ⟦T150⟧](#add-the-credentials-to-your-helm-values) 并等待推出完成。

要轮换证书：

1. 在 Microsoft Entra 中的 **证书和机密** > **证书** 下上传新的公共证书，同时保持以前的证书处于活动状态。
2. 使用新的私钥和证书更新现有的 Kubernetes Secret，例如通过使用 `--dry-run=client -o yaml | kubectl apply -f -` 重新运行 `kubectl create secret` 命令。
3. 重新启动`platform-backend`并等待`kubectl rollout status`报告部署完成，如[Add the credentials to your Helm values](#add-the-credentials-to-your-helm-values)所示。
4. 通过内置工具连接 Microsoft 帐户。令牌交换使用新密钥进行签名，因此成功的连接确认 Entra 接受新证书。然后删除 Entra 中的旧证书。

### 覆盖 OAuth 端点

默认情况下，工具网关将每个用户发送到提供商的公共授权 URL，并在提供商的公共令牌 URL 处交换代码。要使用不同的 URL（例如单租户 Microsoft Entra 应用程序所需的特定于租户的 URL），请设置此部分中的变量。

> [!注意]
>
> 自定义 OAuth 端点需要 LangSmith v0.18.2026120100 或更高版本（Helm 图表版本 0.18.8 或更高版本）。早期版本忽略这些变量。在`platformBackend.deployment.extraEnv`中设置可选变量。保留前面部分中配置的客户端 ID 和凭据条目。

|供应商|授权 URL 变量 |令牌 URL 变量 |
| - | - | - |
|谷歌 | `GOOGLE_OAUTH_AUTHORIZATION_URL` | `GOOGLE_OAUTH_TOKEN_URL` |
|微软 | `MICROSOFT_OAUTH_AUTHORIZATION_URL` | `MICROSOFT_OAUTH_TOKEN_URL` |
|松弛| `SLACK_OAUTH_AUTHORIZATION_URL` | `SLACK_OAUTH_TOKEN_URL` |
|线性| `LINEAR_OAUTH_AUTHORIZATION_URL` | `LINEAR_OAUTH_TOKEN_URL` |
|领英 | `LINKEDIN_OAUTH_AUTHORIZATION_URL` | `LINKEDIN_OAUTH_TOKEN_URL` |
|销售人员 | `SALESFORCE_OAUTH_AUTHORIZATION_URL` | `SALESFORCE_OAUTH_TOKEN_URL` |
|街机 | `ARCADE_OAUTH_AUTHORIZATION_URL` | `ARCADE_OAUTH_TOKEN_URL` |
| GitHub | `FLEET_GITHUB_APP_AUTHORIZATION_URL` | `FLEET_GITHUB_APP_TOKEN_URL` |

每个覆盖必须是绝对 HTTPS URL。未设置或空白变量保留该端点的默认值。如果值无效，`platform-backend` 在启动时记录错误并使用默认端点。

对于单租户 Microsoft Entra 应用程序，请将两个端点添加到您的 Helm 值中。将 `<tenant-id>` 替换为您注册应用程序的租户的 **目录（租户）ID**：

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
platformBackend:
  deployment:
    extraEnv:
      - name: MICROSOFT_OAUTH_AUTHORIZATION_URL
        value: "https://login.microsoftonline.com/<tenant-id>/oauth2/v2.0/authorize"
      - name: MICROSOFT_OAUTH_TOKEN_URL
        value: "https://login.microsoftonline.com/<tenant-id>/oauth2/v2.0/token"
```

将这些条目与现有的 `extraEnv` 条目合并，然后应用图表。如果没有覆盖，Microsoft 使用 `https://login.microsoftonline.com/common/oauth2/v2.0/authorize` 和 `https://login.microsoftonline.com/common/oauth2/v2.0/token`。这些设置仅更改授权和令牌端点。它们不会更改范围、API 主机或撤销 URL。 GitHub 覆盖仅影响用户登录； GitHub 应用程序安装请求仍然使用 GitHub.com。这些覆盖不会启用 GitHub Enterprise 支持。

### 允许网络访问

* **`platform-backend`**：到每个提供商的令牌端点的出站 HTTPS，例如 `oauth2.googleapis.com`、`login.microsoftonline.com`、`slack.com`、`api.linear.app`、`www.linkedin.com`、`login.salesforce.com` 和 `github.com`。如果您覆盖令牌 URL，还允许到配置的令牌主机的出站 HTTPS。
* **内置工具服务器**：出站 HTTPS 到工具调用的提供商 API，例如`gmail.googleapis.com`、`graph.microsoft.com` 和 `slack.com`。
* **浏览器**：访问每个提供商的登录页面和您的回调 URL。如果您覆盖授权 URL，还允许浏览器访问配置的授权主机。

如果您的集群通过代理路由出口，请为内置工具服务器设置`fleet.egressProxy.url`。对于 `platform-backend`，将 `HTTPS_PROXY` 和 `NO_PROXY` 添加到 `platformBackend.deployment.extraEnv`，并在 `NO_PROXY` 中包含集群的内部域以及 Postgres、Redis 和 ClickHouse 主机。参见[Configure egress](/langsmith/self-host-egress)。

## 故障排除* **“工具”页面未列出任何内置工具**：检查 `fleetToolServer.enabled` 是否为 `true`，`langsmith-fleet-tool-server` pod 是否为 `Running`，以及您的图表版本是否为 0.18.0-rc.87 或更高版本。
* **对于内部 URL 添加 MCP 服务器失败**：使用不是 `*.svc.cluster.local` 主机名的 HTTPS URL，并在 `platform-backend` 上设置 `SSRF_ALLOW_PRIVATE_IPS_MCP_SERVERS`。参见[Enable the gateway](#enable-the-gateway)。
* **连接显示提供程序未配置**：为该提供程序设置所有必需的变量。对于 Microsoft 证书身份验证，请检查 `platform-backend` 启动日志中是否存在 PEM、密钥大小、有效性窗口或证书不匹配错误。验证密钥和命名空间，然后重新启动`platform-backend`。
* **提供商报告重定向不匹配**：应用程序中的重定向 URL 必须与您的 [callback URL](#find-your-callback-url) 完全匹配，包括方案、主机、基本路径和路径。
* **`platform-backend` 升级后不启动**：检查 Secret 是否存在并包含 `extraEnv` 引用的每个密钥。

## 安全说明* LangSmith 使用`API_KEY_SALT` 加密存储的用户令牌。用户关联账户后保持不变。参见[Use an existing secret](/langsmith/self-host-using-an-existing-secret)。
* 将 OAuth 应用程序机密存储在 Kubernetes Secret 中，并使用 `secretKeyRef` 引用它们。不要将秘密值直接放入 Helm 值文件中。
* `SSRF_ALLOW_PRIVATE_IPS_MCP_SERVERS` 允许工作区管理员在私有 IP 地址上添加 MCP 服务器。仅当您的用户需要内部 MCP 服务器时才将其打开。

## 后续步骤

* [Tool Gateway](/langsmith/tool-gateway)：了解坐席如何通过网关调用工具。
* [Enable Fleet](/langsmith/enable-self-hosted-fleet)：构建并运行使用工具网关的代理。
* [Configure environment variables](/langsmith/self-host-environment-variables)：查看图表设置的每个变量。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/tool-gateway-self-hosted.mdx) 或[file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。