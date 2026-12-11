<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Integrate Microsoft Teams with an agent | https://docs.langchain.com/langsmith/fleet/teams-app -->

# 将 Microsoft Teams 与代理集成

将 LangSmith 舰队代理作为自己的机器人添加到 Microsoft Teams，一键为您创建或从您自己的 Azure 机器人连接。

借助 LangSmith Fleet，每个代理都可以拥有自己的 Microsoft Teams 机器人。连接后，代理可以：

* 当有人在个人聊天中向机器人发送消息，或者在频道或群聊中**@提及**它时，开始运行。
* 在 Teams 对话中回复并阅读线程以了解上下文。
* 通过 Microsoft Graph 工具访问 Teams 频道和消息。

每个机器人与一名代理一起工作。

## 选择安装路径

> [卡][Add to Teams in one click](#add-a-teams-bot-in-one-click)
>
> 在 LangSmith Cloud 上，登录 Microsoft，Fleet 会在您的组织中创建机器人。

> [卡][Use your own Azure Bot](#use-your-own-azure-bot)
>
> 自己创建一个 Azure Bot 并将其连接到 Fleet。在自托管 LangSmith 上使用此路径。

## 一键添加 Teams 机器人

在 LangSmith 云上，Fleet 在您的 Microsoft 组织中创建代理的机器人并将其连接到代理。

### 要求

* 舰队中已保存的代理，您可以对其进行编辑。
* 可以在 Microsoft Entra ID 中注册应用程序的 Microsoft 工作帐户。
* 具有资源组的 Azure 订阅，该帐户可以在其中创建资源。> [!注意]
>
> 要创建机器人，LangSmith 请求 Microsoft 授予创建应用程序注册、将应用程序添加到组织的 Teams 应用程序目录以及以登录者身份管理 Azure 资源的权限。这些权限需要管理员的同意。 Microsoft 组织中的任何人第一次添加机器人时，应用程序管理员、云应用程序管理员或全局管理员必须代表组织登录并同意。之后，其他人无需管理员即可添加机器人。

### 添加机器人

**1.在代理渠道中打开 Microsoft Teams**

在[Fleet](https://smith.langchain.com/agents?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-fleet-teams-app)中，打开你的代理。在侧边栏中，展开 **Channels** 抽屉，连接一个频道，然后选择 **Microsoft Teams**。

如果 Fleet 打开 Azure Bot 设置而不是显示 **添加到团队**，请按照 [Use your own Azure Bot](#use-your-own-azure-bot) 操作。

**2.登录微软**

单击“**添加到团队**”。该机器人采用代理的姓名，缩短为 30 个字符。在打开的 Microsoft 选项卡中使用你的工作帐户登录。

**3.选择 Azure 机器人的去向**

选择 Azure 订阅，然后选择资源组，然后单击 **创建机器人**。

**4.等待安装完成**设置可能需要几分钟时间。完成后，Fleet 显示 **已添加到团队**，将机器人连接到代理，并添加 [Teams tools](#add-teams-tools)。

Fleet 在您的组织中创建这些资源，每个资源都显示机器人的名称：

* **应用程序注册** 在 Microsoft Entra ID 中，机器人以该 ID 登录。 Fleet 为其存储客户端机密。
* **Azure Bot** 位于您选择的订阅和资源组中的免费 (F0) 层，并打开 Microsoft Teams 频道。添加机器人即表示您同意 Microsoft 的 Teams 渠道服务条款。
* **Teams 应用程序** 适用于组织应用程序目录中的机器人。

如果安装失败，Fleet 会显示原因和错误代码。它创建但无法删除的任何内容都列在 **Microsoft 中的完成**下，并带有指向每个资源的链接。如果安装程序在完成之前停止，请再次打开代理的 Microsoft Teams 频道，然后单击“**继续**”以从停止处继续。

### 让机器人在 Teams 中获得批准

机器人如何到达 Teams 取决于登录者：* **Teams 管理员**：Fleet 将机器人的 Teams 应用程序发布到您的组织。在 Teams 中，打开 **应用程序**，然后打开 **为您的组织构建**，然后添加机器人。
* **其他人**：Fleet 提交 Teams 应用程序以供批准。 Teams 管理员在 [Teams admin center](https://admin.teams.microsoft.com/policies/manage-apps) 中的 **待批准** 下批准它。然后，人们可以从 **应用程序** > **为您的组织构建** 添加机器人。

团队可能需要几个小时才能打开新发布的机器人，因此机器人可能不会立即回复消息。

在有人首次在 Teams 中添加机器人之前，代理的 **通道** 行显示 **正在等待 Teams 管理员**。如果 2 天后没有人添加，Fleet 建议询问您的 Teams 管理员是否批准了它。如果团队管理员拒绝该应用程序，舰队会显示该应用程序已被拒绝。

### 删除一键机器人

只有连接机器人的人才能将其删除，并且他们必须能够编辑代理。

要删除机器人：

1. 在代理的 **Channels** 抽屉中，打开 Microsoft Teams 行上的菜单，然后单击 **Delete**。
2. 单击“**登录并删除**”，然后使用机器人的 Microsoft 组织中的帐户登录。舰队从 Microsoft 删除机器人的 Teams 应用、Azure 机器人和应用注册，然后从代理中删除通道。如果 Microsoft 拒绝删除其中任何一个，Fleet 会将它们列在 **在 Microsoft 中完成** 下，并附上每个的链接。例如，只有 Teams 管理员可以删除已发布的 Teams 应用程序。在它被删除之前，人们仍然可以在 Teams 中添加该机器人，但它不会响应。

如果您登录到其他 Microsoft 组织，则不会删除任何内容。

### 删除具有一键机器人的代理

删除代理会从 LangSmith 删除其机器人的凭据，而无需 Microsoft 登录。机器人的 Teams 应用程序、Azure 机器人和应用程序注册保留在您的组织中，Fleet 会列出您删除代理后要删除的内容。

要从 Microsoft 中删除该机器人，连接该机器人的人可以在删除对话框中单击“**先删除 Teams 频道**”。

## 使用您自己的 Azure 机器人

自己创建一个 Azure Bot，将其连接到 Fleet，然后将其安装在 Teams 中。在自托管 LangSmith 上，或者当您想要自己管理 Azure 中的机器人时，请使用此路径。

### 先决条件* 舰队中已保存的代理，您可以对其进行编辑。未保存的代理显示 **首先保存您的代理以添加 Teams 机器人**。请参阅[Quickstart](/langsmith/fleet/quickstart) 创建一个。
* 具有创建资源权限的[Azure account](https://portal.azure.com)。
* 在 Microsoft Teams 组织中上传和安装自定义应用程序的权限。您的团队管理员可能需要启用 [custom app uploading](https://learn.microsoft.com/en-us/microsoftteams/platform/concepts/deploy-and-publish/apps-upload)。

### 设置机器人

**1.创建 Azure Bot 资源**

1. 前往[Azure Portal](https://portal.azure.com)。
2. 搜索 **Azure Bot** 并单击 **创建**。
3. 填写必填字段：
   * **机器人句柄**：您的机器人的唯一标识符。
   * **订阅**：选择您的 Azure 订阅。
   * **资源组**：创建一个新资源组或选择一个现有资源组。
   * **定价层**和**数据驻留**：选择适合您的组织的设置。参见[Azure Bot pricing](https://azure.microsoft.com/en-us/pricing/details/bot-services/)和[regionalization](https://learn.microsoft.com/en-us/azure/bot-service/bot-builder-concept-regionalization)。单独的区域机器人并不能保证端到端的数据驻留。
   * **应用程序类型**：选择**单租户**。
   * **创建类型**：选择**创建新的 Microsoft App ID**。
4. 单击“**查看 + 创建**”，然后单击“**创建**”。

> [!注意]
>
> Azure 不再允许新的多租户机器人。

**2.获取您的应用程序凭据**

资源创建后：1. 导航到您的机器人资源，然后单击左侧边栏中的 **配置**。

   ![Azure Bot overview with Configuration highlighted in the sidebar](https://mintcdn.com/langchain-5e9cc07a/CJEa0alVI8zlVfYz/images/langsmith/azure-bot-overview.png?fit=max\&auto=format\&n=CJEa0alVI8zlVfYz\&q=85\&s=3313ae623e7ae7484d2d56f0bcdf894d)

2. 复制队列设置向导的 **Microsoft 应用程序 ID** 和 **应用程序租户 ID**。

   ![Azure Bot configuration with the messaging endpoint, Microsoft App ID, and App Tenant ID highlighted](https://mintcdn.com/langchain-5e9cc07a/CJEa0alVI8zlVfYz/images/langsmith/azure-bot-configuration.png?fit=max\&auto=format\&n=CJEa0alVI8zlVfYz\&q=85\&s=e9103b96e29405f4b53989170b99e9e9)

3. 单击应用程序 ID 旁边的**管理密码**。

4. 单击“**新客户端密钥**”，添加描述，然后单击“**添加**”。

5. 复制密钥**值**，而不是密钥 ID。该值仅显示一次；如果你丢失了它，请创建一个新的秘密。

**3.配置 Azure 连接**

1. 从任一位置打开队列设置向导：
   * **从代理**：在代理的 **通道** 抽屉中，连接通道并选择 **Microsoft Teams**。如果 Fleet 提供 **添加到团队**，请单击 **使用你自己的 Azure 机器人**。
   * **从集成**：在 [Fleet](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-fleet-teams-app) 中，打开 **集成** > **应用程序** > **Microsoft Teams** 并单击 **添加 Teams 机器人**。在某些工作区中，打开 **集成** > **Slack 和 Teams**，然后单击 **添加 Teams 机器人**。
2. 从队列向导的第一个屏幕复制 Webhook URL。
3. 在 Azure Bot 资源中，转到 **配置**。将 URL 粘贴到 **消息传送端点** 并单击 **应用**。不需要流端点。4. 转到 **频道**，选择 **Microsoft Teams**，然后同意服务条款。
5. 在 **消息传递** 选项卡上，为您的 Teams 组织选择云环境，然后单击 **应用**。
6. 确认 **Microsoft Teams** 出现在已连接的频道列表中并检查其状态。

   ![Azure Bot Channels sidebar and connected Microsoft Teams channel with healthy status highlighted](https://mintcdn.com/langchain-5e9cc07a/CJEa0alVI8zlVfYz/images/langsmith/azure-teams-channel-status.png?fit=max\&auto=format\&n=CJEa0alVI8zlVfYz\&q=85\&s=d7cdafaeb112a15099c59431f7af5472)

> [!警告]
>
> 为每个新的 Azure 机器人（包括替换机器人）启用 Teams 通道。上传应用程序包不会启用它。

详情请参见[Connect a bot to Microsoft Teams](https://learn.microsoft.com/en-us/azure/bot-service/channel-connect-teams)。

**4.注册并链接机器人**

1. 返回 Fleet，单击 **Continue to Credentials**，然后输入：

   * **机器人显示名称**：机器人的名称。
   * **Azure 应用程序 ID（客户端 ID）**：来自 Azure 的 Microsoft 应用程序 ID。
   * **Azure 租户 ID**：来自 Azure 的应用程序租户 ID。使用 GUID，而不是域名或您的队列工作区 ID。
   * **客户端密钥（应用程序密码）**：您复制的密钥值。

   ![Fleet Teams bot credentials form with the Azure Tenant ID and client secret fields highlighted](https://mintcdn.com/langchain-5e9cc07a/CJEa0alVI8zlVfYz/images/langsmith/fleet-teams-credentials.png?fit=max\&auto=format\&n=CJEa0alVI8zlVfYz\&q=85\&s=b0af39218adf0f35dcafdbe169818571)

2. 单击“**继续**”，然后单击“**下载 Teams 应用程序包**”。保留用于安装的 ZIP。

   ![Fleet wizard screen highlighting Download Teams App Package and Continue](https://mintcdn.com/langchain-5e9cc07a/CJEa0alVI8zlVfYz/images/langsmith/fleet-teams-package.png?fit=max\&auto=format\&n=CJEa0alVI8zlVfYz\&q=85\&s=1f6b77274c476776bc8968b52e03895a)

3. 单击“**继续**”，选择代理，然后单击“**完成**”。该列表仅显示您可以编辑的代理。如果您从代理的 **Channels** 抽屉开始，请单击 **Save & Connect**。完成后，Fleet 会向 Microsoft 检查应用程序 ID、租户 ID 和客户端密钥。如果 Microsoft 拒绝，Fleet 将返回凭据步骤并说明要修复的内容。参见[Fleet refuses the bot's credentials](#invalid-credentials-error-during-registration)。成功后，舰队会显示 **Teams bot 配置成功**。

> [!警告]
>
> 下载 ZIP 或单击 **继续** 不会保存机器人。在 Teams 中测试或安装机器人之前，单击 **完成** 或 **保存并连接**。

**5.在 Teams 中安装并测试机器人**

1. 在 Teams 中，转到 **应用程序** > **管理您的应用程序** > **上传应用程序**。

2. 选择 **上传自定义应用程序** 并选择从 Fleet 下载的 ZIP。

   ![Teams Manage your apps page with Apps, Upload an app, and Upload a custom app highlighted](https://mintcdn.com/langchain-5e9cc07a/CJEa0alVI8zlVfYz/images/langsmith/teams-upload-custom-app.png?fit=max\&auto=format\&n=CJEa0alVI8zlVfYz\&q=85\&s=7dedaf4f6b02e737f4f2e4914dc4bf92)

3. 如果需要，请遵循组织的审批流程，然后将应用程序添加到团队或聊天中。

4. 发送消息并确认客服人员回复。在频道和群聊中，**@提及**机器人。

如果使用新的应用程序 ID 重新创建 Azure 机器人，请下载该机器人的新包。不要为已删除的机器人重复使用包。

### 删除您自己的 Azure 机器人

只有连接机器人的人才能将其删除，并且他们必须能够编辑其代理。在代理的 **通道** 抽屉中，打开 Microsoft Teams 行上的菜单，单击 **删除**，然后单击 **删除**。LangSmith 删除存储的客户端密钥和代理的 Teams 通道。该机器人保留在 Azure 中，如果不再需要它，可以将其删除。删除代理也有同样的效果。

## 将机器人移至另一个代理

每个 Teams 机器人都属于您添加到的代理，并且仅与该代理一起使用。 **集成**列出了工作区的 Teams 机器人及其代理。从其代理的 **Channels** 抽屉中管理每个机器人。

要将机器人与不同的代理一起使用，请将其删除并再次添加：

* **一键机器人**：[Remove it](#remove-a-one-click-bot)，然后从其他代理的**频道**抽屉中添加一个新机器人。
* **您自己的 Azure 机器人**：[Remove it](#remove-your-own-azure-bot)，然后使用相同的应用程序 ID、租户 ID 和客户端密钥将其连接到其他代理。

## 代理以谁的身份运行

Teams 与 [identity](/langsmith/fleet/agent-identity) 的特工合作。 Teams 消息运行代理的帐户取决于其身份以及与谁共享：* **固定凭据，与整个工作区共享**：与机器人对话的任何人都可以使用它。代理以连接机器人的人身份运行，并使用代理自己的帐户。
* **任何其他代理**：每个人将其 Microsoft 帐户链接到 LangSmith 一次，并且他们的消息通过他们自己的连接帐户以他们的身份运行代理。他们必须是代理工作区的成员。除非整个工作区都可以运行代理，否则他们也必须是其所有者或某个人[shared with](/langsmith/fleet/manage-agent-settings)。

要链接 Microsoft 帐户：

1. 向机器人发送消息。如果您的 Microsoft 帐户未链接，机器人会回复一个指向 LangSmith 的链接。
2. 打开链接并单击“**使用 Microsoft 登录**”，使用您在 Teams 中使用的帐户。
3. 当 LangSmith 显示 **已链接** 时，返回 Teams 并再次发送消息。

如果链接的人无法运行代理，机器人会回复该代理是私有的。

当运行需要您连接帐户时，机器人会在对话中发布一张卡片，其中每个帐户都有一个按钮。连接它们，然后发送对话中的任何消息以继续。当运行等待批准时，该卡会要求您在舰队中做出回应。

## 添加团队工具当您将机器人连接到代理时，Fleet 会添加两个工具：

* **Teams Bot 回复** (`teams_reply_to_message`)：发送对原始 Teams 对话的回复。单独在 Fleet 中的回复并不是 Teams 的回复。
* **团队读取线程** (`teams_read_thread_messages`)：读取对话线程以了解上下文。

两者都使用机器人的凭据，并且不需要单独的 Microsoft Graph 授权。

要读取频道或执行其他 Teams 操作，请在代理的 **连接** 抽屉中添加相关 Teams 工具。 Microsoft Graph 工具可能需要授权。 `teams_bot_send_proactive_message` 工具适用于直接回复之外的消息，例如通知。

## 故障排除

### 解决安装错误

团队可以报告`InvalidUserId`“机器人配置/注册不正确，请检查机器人设置。”仅此消息并不能确定原因。

在重新创建机器人或更改设置之前，请检查以下内容：* **Azure 和 Fleet**：确认已为正确的云启用 Teams 通道。验证机器人的应用程序 ID、租户 ID 和单租户应用程序类型。在舰队中使用相同的 ID。
* **应用程序包**：在 ZIP 的 `manifest.json` 中，检查 `bots[].botId` 是否与 Azure 机器人的应用程序 ID 匹配。顶级 `id` 标识 Teams 应用程序，可能与机器人 ID 不同。
* **团队组织**：在目标组织中安装并确认其策略允许自定义应用程序。

要在不安装包的情况下进行测试，请在 Azure Bot 资源中打开 **Channels** > **Microsoft Teams**。使用 **在 Teams 中打开**，或选择 **获取机器人嵌入代码** 并打开 Teams HTTPS 测试链接。使用相同的机器人、帐户和组织发送消息，并检查回复。此可选诊断不适用于生产分发。它可能需要自定义应用程序上传权限，并且嵌入代码在某些云中不可用。如果聊天未打开，请检查 Azure 注册、Teams 频道和策略。如果它打开但没有收到回复，请检查队列、消息传递端点和凭据。如果回复有效但软件包安装失败，请检查软件包和策略。个人聊天回复不会验证团队或群组聊天安装。

如果错误仍然存在，请收集以下信息以获取支持：

* 具体的失败时间和时区、到达的步骤以及错误截图。
* 失败的请求 URL、HTTP 状态、错误响应以及请求或相关 ID（如果有）。
* Azure Bot 的应用程序 ID、应用程序租户 ID、应用程序类型以及 Teams 通道状态和云环境。
* 用于失败安装的确切应用程序 ZIP。

> [!警告]
>
> 请勿共享客户端机密、访问令牌、cookie、授权标头或未编辑的网络捕获。在共享屏幕截图或请求详细信息之前编辑凭据。

### 舰队拒绝机器人的凭据当您连接自己的 Azure Bot 时，Fleet 会向 Microsoft 检查其凭据并显示 Microsoft 拒绝的内容：

* 从应用程序注册的**概述**页面复制应用程序（客户端）ID 和目录（租户）ID。两者都是 GUID。
* 使用客户端密钥的**值**，而不是其密钥 ID。最后几分钟添加的机密可能需要一分钟才能发挥作用。
* 如果密钥已过期，请在 **证书和密钥** 下添加一个新密钥并使用其值。

Fleet 还拒绝已连接的机器人：

* **连接到另一个LangSmith工作区**：首先将其从该工作区中删除。
* **已在此工作区中连接**：从 **集成** 中将其删除，然后再次添加。

### 代理没有回应* 检查队列运行是否有 `teams_reply_to_message` 调用及其结果。如果该工具丢失，请将其添加到代理中。如果代理没有调用它，请更新其指令并再次测试。指令不保证工具调用。
* 检查队列线程是否获得批准，**Feed** 选项卡是否有错误，以及代理的渠道是否为 [paused](/langsmith/fleet/channels#pause-and-resume-channels)。
* 如果机器人回复您的 Microsoft 帐户链接或表示代理是私人的，请参阅 [Who the agent runs as](#who-the-agent-runs-as)。
* 在频道和群聊中，**@提及**机器人并确认该应用程序已安装在该团队或群聊中。
* 对于显示 **正在等待 Teams 管理员**的一键式机器人，请询问 Teams 管理员是否批准了其 Teams 应用程序，或者从 **应用程序** > **为您的组织构建** 添加机器人。
* 对于您自己的 Azure 机器人，请验证 Azure 消息传递终结点与 Fleet 的 Webhook 相匹配，并确认 Azure 中的客户端密钥尚未过期。要使用新的秘密，[remove the bot](#remove-your-own-azure-bot)并再次添加。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/fleet/teams-app.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。