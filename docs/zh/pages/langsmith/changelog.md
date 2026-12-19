<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: LangSmith Cloud changelog | https://docs.langchain.com/langsmith/changelog -->

# LangSmith 云变更日志

LangSmith 云每周更新

每周更新[LangSmith Cloud](/langsmith/observability)。对于LangSmith机队，请参阅[Fleet changelog](/langsmith/fleet/changelog)。对于托管代理，请参阅[Managed Agents changelog](/langsmith/python/managed-agents-changelog)。

**订阅**：此变更日志包括一个 [RSS feed](https://docs.langchain.com/langsmith/changelog/rss.xml)，可以与 [Slack](https://slack.com/help/articles/218688467-Add-RSS-feeds-to-Slack)、[email](https://zapier.com/apps/email/integrations/rss/1441/send-new-rss-feed-entries-via-email)、Discord 机器人（如 [Readybot](https://readybot.io/) 或 [RSS Feeds to Discord Bot](https://rss.app/en/bots/rssfeeds-discord-bot)）以及其他订阅工具集成。

> [!注意]
>
> 如果您使用自托管 LangSmith，请参阅 [self-hosted changelog](/langsmith/self-hosted-changelog) 了解更新。

**2026 年 12 月 7 日至 14 日**

## 亮点

* **v1 API 删除移至 2027 年 2 月 15 日**：LangSmith Cloud 现在于 2027 年 2 月 15 日（而不是 1 月 31 日）删除已弃用的 v1 端点。`Sunset` 标头、`410` 管制消息、应用内横幅、使用页面和 SDK 警告均显示新日期。该横幅及其迁移对话框还警告说，从 1 月 11 日起，一些调用在工作日开始失败，并且 BYOC 工作区会看到 2 月 15 日的日期，而不是版本号。现在，当 `examples create --from-run` 在没有 `--project` 或 `--project-id` 的情况下运行时，以及当您在 `datasets update` 上使用旧的 `--transformations` 标志时，CLI 会发出警告。 [Learn more](/langsmith/endpoint-deprecation)。* **已弃用线程事件流端点**：已弃用线程事件流端点：`POST /threads/{thread_id}/stream/events`、其 WebSocket 和 `POST /threads/{thread_id}/commands`。他们继续工作，现在发送 `Deprecation` 和 `Link` 标头，默认 CORS 策略会将其公开给其他来源的浏览器应用程序。当 `http.logging_headers` 允许时，每条路由还会向客户端的用户代理和来源记录最多一次警告，以便您可以找到呼叫者。移至 `POST /threads/{thread_id}/runs/stream` 启动并流式运行，移至 `GET /threads/{thread_id}/stream` 重新加入线程，或将 `@langchain/react` 升级到 2.0。 [Learn more](/langsmith/event-streaming)。
* **使用权限控制注释队列 CSV 导出**：工作区角色和访问策略现在包含 `annotation-queues:export` 权限，用于控制将已完成的注释队列运行下载为 CSV。可以读取注释队列的现有角色和策略会自动接收它，因此当前访问权限不会更改，并且“**下载 CSV**”选项仅对持有该选项的用户显示在“已完成”选项卡上。如果您使用 Terraform 或 API 管理角色或访问策略，请将 `annotation-queues:export` 添加到这些定义中，因为角色更新会替换完整的权限列表，而忽略它会删除该角色的 CSV 导出。 [Learn more](/langsmith/rbac)。* **将部署环境变量标记为秘密或普通**：您现在可以选择每个部署环境变量是秘密还是非秘密。非秘密值对任何可以读取部署的人都可见，而秘密值则隐藏为 `***`。在 UI 中，每个变量上都会出现一个 **Secret** 复选框，并且从 `.env` 文件粘贴的值开始作为机密。 v2 API 在 `secrets` 中的每个条目上接受 `type` 作为 `plain` 或 `secret`，v1 接受 `default` 或 `secret`，Terraform 提供程序将 `environment_variables` 作为明文发送，将 `secrets` 作为秘密发送。 [Learn more](/langsmith/manage-with-terraform)。
* **Azure 和 GCP BYOC 的自定义主机名**：您现在可以通过在创建数据平面时设置 `custom_hostname`，使用自己的证书以自己的主机名在 Azure 和 GCP 上提供 BYOC 数据平面。在 GCP 上，您还可以将 `certificate_secret_id` 设置为数据平面项目中的 Secret Manager 密钥，而在 Azure 上，您可以将证书链和密钥作为 `langsmith-tls` 密钥存储在数据平面 Key Vault 中。您拥有 DNS 记录和证书，因此 LangSmith 不会为主机名创建公共 DNS 区域或证书。 [Learn more](/langsmith/byoc-optional-features)。

＃＃ 行政* 组织管理员现在可以在 SAML 和 OIDC 的访问默认设置中选择新成员通过 SSO 登录时获得的组织角色。组织用户保留默认值，直到您进行更改。无法选择组织管理员和组织操作员。
* Slack 安装现在列出了所有 15 个权限，其中 8 个聊天权限标记为可选。拒绝它们会使通知保持正常工作，并且仅当安装授予 `app_mentions:read` 和 `users:read.email` 时才会设置聊天。
* 您现在可以在策略编辑器中设置访问策略的可选结束时间，并查看哪些策略已过期。过期的策略会保留在列表中，并带有“**过期**”徽章，并且不再授予或拒绝访问权限。 **结束**列也出现在用户组策略网格中。
* 组织管理员现在可以为组织中的每个工作区（包括以后创建的工作区）禁用扩展跟踪保留。当组织设置处于启用状态时，工作区无法重新启用延长保留。使用 **设置** > **组织** > **数据保留** 或 `PUT /v1/platform/orgs/current/retention-policy` 端点进行设置。* 工作区管理员现在可以为其工作区设置审批规则，并且可以通过新的审批请求 API 获取审批请求。使用 `awaiting_me` 和 `mine` 过滤器请求列表、查看和决策。现在，每个启用批准的工作区都可以使用批准规则和请求。
* 现在，您可以使用一个请求以及针对工作区、资源类型、资源、受助者和级别的可选过滤器来列出组织中具有读取元数据或管理员访问权限的每个工作区的授权。
* 您现在可以从 LangSmith CLI、Python、TypeScript、Go 和 Java SDK 以及 MCP 工具管理用户组。使用 langsmith user-groups 命令列出、创建、更新和删除组，并管理其成员、访问策略和工作区。
* 您现在可以使用新的 `langsmith_user_group`、`langsmith_user_group_workspace_grant` 和 `langsmith_user_group_access_policy_attachment` 资源在 Terraform 中管理 LangSmith 用户组、工作区授予和访问策略附件。组织范围的组可以使用 `idp_group_name` 链接到身份提供商组。更改组的工作区角色会就地更新它，而无需触及其策略附件。* 组织管理员现在可以通过 DNS TXT 记录验证电子邮件域，因此已验证域上的 SAML 用户在登录时会跳过电子邮件验证步骤。验证现已可用，并可在 SAML SSO 设置中的 **DNS 域验证** 下按组织进行设置。
* 扁平化 JSON 形式的承载令牌现在会被拒绝，并显示 401 未经授权的响应，因此攻击者无法再将自己的声明附加到有效签名的令牌上。发送紧凑 JWT 的请求不受影响。
* 取消付费计划或删除付费开发者付款方式现在会显示一条警告，表明正在运行的工作负载和 API 密钥保持活动状态，并提供停止计费使用的步骤的链接。
* 每个组织的 Free Plus 席位现已于 2026 年 12 月 31 日 23:59:59 UTC 结束，因此 12 月促销活动不再持续到 1 月。其免费席位已超过该日期的组织受到限制，其 1 月份发票现在从 1 月 1 日起对席位进行计费。
* 您现在可以从**设置**的组织下拉列表中更改组织的头像。该选项针对非个人组织的管理员显示。

## 部署* 部署创建和源设置现在会在可搜索的 Git 引用选择器中列出存储库的分支和标签，首先显示默认分支并标记为“默认”，因此您不再需要输入确切的名称。标签引用会关闭推送时的自动部署，您仍然可以手动输入引用。
* 代理身份验证现在无需 OAuth 连接即可创建 GitHub 应用程序和客户端凭据线性应用程序，因此每个安装都拥有自己的令牌。 GitHub 应用程序可以安装在多个帐户中，每个帐户都有自己的令牌。可以使用其客户端凭据和 Webhook 密钥创建待处理的线性应用程序并稍后完成。
* 代理服务器选择器现在使用火箭图标标记具有活动部署的代理，因此您可以区分已部署的代理和未部署的代理。
* 现在，当客户端断开连接时取消运行需要更新线程的权限，与显式取消相同。现在，删除助手及其线程只会删除您有权删除的线程。
* 删除正在运行的运行或其线程现在会停止运行，因此运行结束后它不再调用工具或写入检查点。* 成绩单现在会在新的 `queue` 字段中列出等待开始回合的跑步，并且每个排队的答案都包含其 `interrupt_ids`。
* 运行接受 `langsmith_tracer.project_names`，最多 10 个额外 LangSmith 项目的列表，每个项目都会获取运行跟踪的副本。运行自己的 `project_name` 保持不变，额外的项目仅适用于为其命名的运行。
* 长时间运行的子图（例如同步子代理）现在会在服务器关闭时停止在自己的下一步中，因此它们不再保留排水直到完成。运行从另一个副本上的该步骤恢复。需要 langgraph 1.3.2 或更高版本；捕获子图调用周围异常的图形代码必须重新引发`GraphDrained`。
* A2A 端点现在支持 A2UI v1.0 和 v0.9，因此助手可以发送和接收 v1.0 UI 负载，包括 UI 和代理之间的双向函数调用。助手选择带有 `metadata.a2a.a2ui_versions` 的版本，并且在提供两个版本时使用 v1.0。
* 代理从通道、计划和浏览器回传开始运行，现在将其回复令牌逐个令牌流式传输到监视线程的`@langchain/react` 2.0 选项卡。在运行中设置 `stream` 以选择其 `streamMode`、`streamSubgraphs` 和 `streamResumable`。* 静态代理现在接受`skills`。路径命名一项技能，例如 `skills/triage`，或技能文件夹，例如 `skills/research/`，并且每个子代理仅加载其自己的 `skills` 列表中的技能。
* 代理列表端点接受 `has_deployment=true` 仅返回在您可以读取的环境中部署的代理，并接受 `has_deployment=false` 仅返回没有部署的代理。舰队代理不算作部署。
* 模型提供程序错误（例如被拒绝的 API 密钥）现在显示可读消息和稳定的错误代码，而不是“发生内部错误”。您的客户可以使用该代码来展示他们自己的指导。
* 现在，部署模板会在代理构建时打开 Studio 聊天，其中显示构建和部署进度的步骤行以及部署后加载图形时的启动屏幕。
* `mda deploy` 现在在部署完成设置后在仪表板链接旁边打印 **Chat in Studio** 链接，以便您可以直接从部署输出打开与代理的聊天。
* `mda dev` 现在允许运行名称 plain-http `localhost` webhook，因此同一台计算机上的后端可以接收运行的完成 webhook。 `mda dev --tunnel`、`mda build` 和 `mda deploy` 仍然拒绝环回 webhook。* Agent Server 和相关软件包现在在每个平台上都需要加密 50.0.0 或更高版本，包括 Intel macOS，它从源代码构建并需要 Rust 工具链。
* 代理服务器现在使用meteorjson而不是orjson进行JSON解析和序列化，这解决了已公开的漏洞；代理服务器映像中导入 orjson 的代码现在会加载meteorjson。
* 您的 BYOC 数据平面前端现在可以通过数据平面登录用户，因此用户无需单独的控制平面会话即可登录，并且数据平面仅列出其自己的用于这些登录的工作区。
* 您现在可以通过`spec.langsmith.operator.agentPodSecurityContext`为AWS数据平面上的代理部署设置pod securityContext，例如用于TCP keepalive的sysctls。设置或更改它会重新启动每个代理部署一次。
* AWS 上的 BYOC 客户现在可以在 **设置** > **数据平面设置** > **沙箱主机** 中设置其数据平面的最小、最大和备用沙箱主机数量，或使用 `PATCH /api/v1/orgs/current/data-planes/{id}` 上的 `sandbox_hosts` 字段。更改这些设置不再替换正在运行的主机或暂停正在运行的沙箱。* 新的 AWS 数据平面现在默认为 Postgres 18，您可以设置 `spec.postgres.allowMajorVersionUpgrade` 来控制 `engineVersion` 更改是否可以升级主要版本。
* 您现在可以选择数据平面使用 `vpc.interfaceEndpoints` 创建的 AWS 接口 VPC 终端节点，并使用 `vpc.interfaceEndpointAvailabilityZones` 将它们限制到特定区域。您还可以使用 `eks.controlPlaneLogRetentionDays` 设置 EKS 控制平面日志的保留时间。在启用网络防火墙的情况下设置`vpc.interfaceEndpoints`将被拒绝。
* 您现在可以在 BYOC AWS 集群中按名称和所有者账户选择 Karpenter AMI，使用 `amiSelector` 与 `name` 和 `owner` 作为 `amiId` 的替代方案。 Karpenter 使用最新的匹配 AMI，并在出现新节点时替换节点。
* AWS BYOC 操作员可以设置 `spec.langsmith.runRulesQueryLookbackSec` 以扩大在每个评估窗口之前运行规则使用的 ClickHouse 回溯。取消设置保留默认30秒，其他数据平面和SaaS不受影响。
* 红队现在可以从您的特工过去的真实对话中发起攻击。每次攻击都会在代理到达门控工具的位置进行攻击，因此代理具有其早期的上下文，无需进行任何设置。* 代理服务器线程工具现在可在 LangSmith MCP 服务器中使用。使用 get_runtime_thread、get_runtime_thread_state 和 list_runtime_thread_runs 检查活动线程并在已部署代理的运行时上运行。默认情况下会省略值以保持较小的响应。
* 现在删除 Linear 应用程序会撤销其在 Linear 的 OAuth 令牌。以前，已删除的应用程序的令牌会一直有效，直到过期，并且刷新令牌可以不断更新它们。代理身份验证无法读取的令牌，或者通过租户删除或删除一个安装而删除的令牌，仍然会自行过期。
* 部署运行时密钥现在只能更改其自己的代理凭据，因此一个部署的密钥无法再在另一个代理的 GitHub 应用程序连接上启动会话或替换其安装令牌。
* 存储 API 密钥连接现在需要工作区：凭据：管理权限，或部署：更新代理拥有的凭据的目标部署。没有该权限的成员会在创建连接对话框中看到禁用的 API 密钥选项。除非调用者是 LangSmith 服务，否则内联机密无法附加到现有内部连接。* 外部身份的主体解析现在受到限制：具有Deployments:create的调用者只能解析自己的LangSmith主体，而具有workspaces:integrations:manage的调用者可以解析任何身份。
* 现在，使用不与用户绑定的 API 密钥对旧版 OAuth 身份验证端点进行请求时，当用户命名 `user_id` 时，会返回 403，因此工作区密钥无法再读取其他成员的 OAuth 令牌。请改用该用户的个人访问令牌。

＃＃ 引擎* Chat 现在可以在仪表板页面上查找、构建和更改自定义仪表板。它读取屏幕上的仪表板，添加图表和注释，移动或重命名项目，并在删除任何内容之前进行询问。
* LangSmith Slack 中的聊天现在将回合的工具调用显示为回复线程中折叠的**工具活动**面板，因此答案会在同一回复中到达，而不是在一系列进度消息之后到达。
* Slack 中的聊天现在可以读取消息中附加的文件（包括屏幕截图），并使用新的阅读工具打开转发或链接的 Slack 消息，因此答案会跟随您的文字而不是引用的文本。
* 聊天现在在一个值轴上绘制答案中的每个图表，因此不同单位的数字（例如中值转弯时间和转弯计数）都有自己的图表。每个数字在答案的图表中保留一种颜色，并且图表标签显示完整的名称而不是切断它们。
* LangSmith 聊天现在会隐藏完整回合中的中间旁白，仅显示最终答案。工具调用仍可在同一轮中扩展。* LangSmith Chat for Slack 中的计划检查现在可以将其答案作为新消息发布在频道中，而不是在设置计划的线程中。在您的请求中提出这一要求，例如“1 分钟后在频道中向我发送更新”。
* 托管聊天现在在 GPT-6.1 Terra 上运行，每个区域都具有 `xhigh` 推理，因此聊天答案使用较新的模型。
* 除非您要求更多，否则聊天答案保持在 120 个字以下，并且聊天不再在其进度行中显示模型的私人推理。当您询问如何到达或执行某项操作时，聊天还会在您的页面上执行任务，并且它会提供在进行更改之前保存、共享或删除的任何更改。
* 停止的模型调用现在会在 950 秒后停止，并移交给后备模型，因此扫描不再等待一个卡住的调用长达 110 分钟。每次尝试都会在 300 秒后超时，并且您的 Claude 和 OpenAI 调用使用相同的限制。
* 现在，当您的引擎组织或项目达到每月引擎支出限额时，LangSmith 聊天中的目标访谈就会运行。创建目标不再显示支出限制横幅，并且“立即运行”和扫描仍然遵守该限制。* 目标面试回合和目标建议现在免费。他们的令牌使用情况仍记录在您组织的引擎使用情况下，且 LCU 费用为零，因此它们不再计入您的引擎 LCU 支出限额。
* 计划的扫描现在精确读取自上次扫描以来的时间，因此当晚几分钟调度扫描时，不再重新读取跟踪。间隙低于 48 小时上限的扫描也不再推迟接近上限的小批量扫描。
* 打开 GitHub 拉取请求的知识板更改现在会在 **更改已批准** 旁边显示 **查看 PR** 芯片，因此您可以在不离开面板的情况下打开拉取请求。
* 现在，忽略知识板中的问题也会关闭其在 GitHub 上的公开拉取请求。如果无法访问 GitHub 或董事会的令牌不可用，问题仍会关闭并且拉取请求保持打开状态。
* Slack 交接的编码代理选择器现在列出了目标通道中的机器人，因此可以加载大型工作区而不是超时。当您重新聚焦该选项卡时，您添加到频道的客服人员将会出现。

## 追踪* 连接到LangSmith MCP服务器的特工可以使用`list_skills`查找LangSmith技能。使用`get_skill`加载技能或读取其支持文件，而无需在本地安装该技能。
* LangSmith MCP 服务器现在允许客户端列出、读取、创建、更新和删除自定义仪表板及其图表和 Markdown 文本块。图表可以使用折线图、条形图、表格、KPI、top-k 和饼图类型，每种类型最多 10 个系列。
* 今天、本周和本月现在可作为日期选择器中的日历预设用于跟踪、运行表、线程和仪表板。每个预设从当前本地日、周或月的开始开始，一直持续到现在。
* 您的跟踪现在保留来自 `gen_ai.system_instructions` 属性的系统指令。对于发送属性的每个集成，它们在运行输入中显示为主要系统消息。
*“轨迹”选项卡现在显示转弯最后一步后每个失败转弯的错误，因此您无需切换到“转弯”视图即可了解转弯失败的原因。展开错误以从根运行中读取完整错误。* 现在，您可以在 `GET /api/v2/traces/{trace_id}/runs` 上使用 `page_size` 和 `cursor` 对跟踪中的运行进行分页，每个响应都会返回一个 `next_cursor`，直到最后一页。没有任一参数的请求仍会在一个响应中返回整个跟踪。
* 更改警报规则现在可以将指标与最多一周前的指标进行比较，并且其评估窗口最长可达一天。更改规则现在需要`threshold_window_minutes`和正的`threshold_multiplier`，因此如果没有它们就无法再保存它们。阈值规则保留 60 分钟的窗口限制。
* 仪表板现在在仪表板列表中显示**创建者**列，以便您可以查看每个仪表板的创建者。在此更改之前创建的仪表板在该列中显示破折号。
* 超过 272K 输入令牌的长上下文 OpenAI 请求现在按长上下文费率计费，并且来自 OpenAI 兼容提供商的缓存读取不再按未缓存输入计费。
* 现在，在轨迹视图中打开线程会按照开始的顺序显示每个主要对话的轮次，因此当偏移量发生冲突时，来自不同轮次的消息不再交错。* 跟踪消息端点现在在新的 `skipped` 字段中列出了它无法读取的跟踪，每个字段都有 `trace_id` 和 `reason` 或 `NO_ADAPTER` 或 `PROCESSING_ERROR`。当没有跳过任何内容时，该字段将被省略。 `langsmith traces messages` 命令现在在其输出中包含跳过的跟踪及其原因。
* 现在可以通过`DELETE /api/v2/sessions/{session_id}`删除项目，它返回204，并且通过`DELETE /api/v2/sessions`一次最多可以删除100个项目，它返回每个项目ID的状态。 v1 删除路由不变。
* 您现在可以使用`langsmith projects create`从CLI创建跟踪项目，代理可以通过MCP中的`call_operation`创建它们。使用已存在的名称创建项目会返回 409 错误，而不是更新现有项目。
* CLI 对帮助文本、示例和生成的操作中的每个命令使用相同的名称。生成的 `retrieve` 操作现在作为 `get` 运行，并且 `retrieve` 仍然作为别名运行，因此现有脚本继续运行。* 当请求达到组织的 LangSmith 计划的限制（例如工作区、席位或每月跟踪）时，CLI 现在会打印一条提示，指出组织管理员可以在 **设置** > **计费** > **计划和定价** 下升级计划，并且在此之前重试同一请求会失败。
* 探索页面已从侧边栏删除，并且不再通过旧链接打开。 SQL 查询仍然可以通过 API、CLI 和 MCP 使用。
* 编码代理概述上的技能卡现在列出了代理的 GitHub 存储库中定义的、在选定时间范围内未使用的技能，以及每个技能定义的链接。打开 **技能同步** 每天重新扫描这些存储库一次，或运行手动同步，每个代理每分钟最多进行一次手动扫描。
* 编码代理概览图表现在按 **分组依据** 菜单中的 **模型** 或 **令牌类型** 对成本、令牌和活动进行分组。成本和令牌栏显示每小时或每天的每个组，活动组显示为线条。

## 网关* 免费和开发人员工作区现在可以在工具网关中配置工具包和 MCP 服务器，而无需 Plus 权限，并且成员可以创建工具包、添加服务器、连接凭据以及从 MCP 客户端调用工具。模拟、使用选项卡和 OIDC 连接设置仍然是 Plus 功能。
* 您现在可以将 MCP 服务器的每个工具或内置集成链接到工具包，因此该工具包包含服务器稍后添加的工具。在套件编辑器中或使用 API 和 Terraform 中的 `servers` 字段，每个链接服务器最多排除 100 个工具。
* 您现在可以在组织模型价格 API 和 SDK 中对已保存的模型配置进行定价，设置 `model_config_id`，不设置 `match_pattern`。通过该配置提供的运行的运行成本首先使用其价格，`langsmith model-prices` CLI 命令列出、创建、检索、更新和删除这些价格。
* 保存的 Azure 配置现在包含消息 API 的 Azure AI Foundry 选项。将 **Provider API** 设置为 **Messages**，以通过网关路由和后备调用仅接受 Anthropic Messages API 的 Foundry 部署。* 云中的模型配置现在需要 `https://` 对于新的或更改的端点 URL。使用省略方案的端点保存配置会返回明显的验证错误。
* 工作区 API 密钥现在可以更改工作区工具目录：服务器、套件、配置文件和服务器凭据。如果其角色允许，充当自身的键可以进行这些更改。命名用户和内部服务调用者的密钥仍然不能。代理策略、OIDC 连接和套件工具刷新仍然需要用户。
* 组织用户组的工具策略现在也适用于其工作区用户组的成员。命名父组的策略会阻止这些成员，并且例外仍然只匹配该组的直接成员。
* 工具网关现在仅将存储的 OAuth 令牌发送到您在 OAuth 连接上**允许的服务器来源**下列出的 HTTPS 服务器来源。添加源会撤销存储的用户令牌，以便用户重新连接，而清除列表需要 `workspaces:credentials:manage` 权限。* 现在，您的工作区成员仅当可以读取该服务器时才能在套件连接中看到该服务器的上游 URL。只能调用服务器的调用者仍然可以获得连接和调用工具所需的网关 URL。
* OpenAPI 工具不再将来自规范 URL 的登录凭据存储在服务器 URL 中，并且在创建和更新时拒绝包含登录名的基本 URL。将登录名设置为服务器的凭据。
* 您的 MCP 端点现在返回 400，表示请求主体可以被读取为不同的调用，例如仅字母大小写不同的重复键、JSON 之前的字节顺序标记或格式错误的 JSON-RPC。这些请求不再通过 POST 或 GET 到达工具服务器。
* 托管工具现在拒绝用于服务器凭据的插槽 LangSmith 中工作区创建的代理身份验证连接，因此令牌不再发送到成员的 OAuth 应用程序。您的服务器现在需要由 LangSmith 创建的连接，工作区管理员可以删除冲突的连接，在此之前会返回 409 错误。
* 失败的并行网络搜索不再计入您的工具调用使用情况，并且它们在“工具”>“使用情况”选项卡上显示为“工具错误”。* Linear、Google Drive、Gmail、GitHub、Microsoft 365 和其他集成的内置读取工具现在在 MCP 工具列表中将自身标记为只读，以便客户可以辨别哪些工具仅获取数据。更改数据的工具未标记。
* Terraform 提供程序的 `langsmith_gateway_policy` 资源再次接受 `raw_config`，因此您可以管理尚未具有类型化 `config` 块的策略类型和配置字段。 `raw_config` 中的 JSON 按原样发送到 API。
* 工具网关 API 中的服务器响应现在包括 `connection.slug`，即保存每个服务器凭据的代理身份验证连接。共享登录的服务器（例如`langsmith-google`下的 Gmail、日历和云端硬盘）返回相同的 slug，因此您可以按连接对它们进行分组。

## 沙箱* `/.well-known/jwks.json` 的 JWKS 平台现在仅列出签署 LangSmith 代币的密钥。沙箱回调密钥仅在`/api/v2/sandboxes/jwks.json`发布，因此验证者应该从那里读取它们。
* 代理回调现在可以拒绝具有显式 4xx 状态、自定义标头（例如 `Retry-After`）以及文本或二进制正文（您的沙箱客户端会直接接收这些内容，而不是通用 502）的出站请求。被拒绝的请求永远不会到达源，并且不会缓存拒绝决策。
* 沙箱现在包含完整的 Ubuntu 26.04 工具根目录，其中包含分析器和跟踪工具，包括 perf、OpenTelemetry eBPF 分析器、py-spy 和 bpftrace，您可以从主机对沙箱运行这些工具，而沙箱看不到它们。
* S3、GCS 和 Azure Blob 的存储桶安装接受 `refresh_interval_seconds` 设置，因此正在运行的沙箱可以看到其他客户端在该时间间隔内添加、更改或删除的对象。默认值为 5 分钟，Git 安装接受相同字段，默认值为 30 秒。
* 沙箱命令现在可以使用 `ssh_agent_forward` 转发您的本地 SSH 代理，因此沙箱内的 `ssh-add -l` 会列出您的代理持有的密钥。 `langsmith sandbox ssh` 命令还会转发您的代理。* 您的部署现在可以在与运行时不同的 LangSmith 中创建沙箱和浏览器。设置 `LANGSMITH_SANDBOX_ENDPOINT`、`LANGSMITH_SANDBOX_API_KEY` 和 `LANGSMITH_SANDBOX_WORKSPACE_ID` 以选择沙箱所在的位置，并将其保留为未设置以保持当前行为。
* 沙盒并发使用现在可以填补最多 7 天的汇总中断期间错过的小时数。每个沙箱时段的小时数都会被记录并计费，只有在完成后才会报告一小时。

## 反馈

* JavaScript `createFeedback` 和 Python `create_feedback` 方法现在会在发送反馈之前根据显式 `feedbackConfig` 或 `feedback_config` 检查每个分数。现在，超出配置的最小值、最大值或类别的分数会引发错误，而不是默默地删除。
* 列出带有 `direction=backward` 而没有 `cursor` 的注释队列项目现在返回列表的最后一页，而不是 400 错误。您可以直接到达最后一个挂起的运行，然后 `previous_cursor` 页面返回到列表的开头。* 您的注释队列列表和项目计数请求现在按 API 密钥、用户和不记名令牌进行速率限制，因此，当队列列表每分钟超过 600 个请求或 GCP 上的项目计数每分钟超过 2,000 个请求时，轮询这些端点的客户端会收到 HTTP 429 响应。 AWS、Azure 和 GCP Istio 上的队列列表调用限制为每个网关 Pod 每分钟 200 个请求，而这些入口上每个网关 Pod 的项目计数调用限制为每分钟 700 个请求。
* 通过 MCP 审阅注释队列项目现在会记录审阅者的答案，因此它们会显示在审阅者的标题中。可以使用 `feedback_thread_id` 和 `session_id` 审核主题项目，并且审核不再延长跟踪保留时间。
* 共享数据集和共享运行的匿名查看者不再看到谁留下了反馈，并且`feedback_source`中的`user_id`、`ls_user_id`和`user_name`字段返回`null`。查看共享运行的登录成员现在会看到反馈作者未知。

## 提示和游乐场* Playground 中的 Azure OpenAI 聊天现在支持 Azure OpenAI v1 API。将 **Azure 终结点** 设置为以 `/openai/v1/` 结尾的 HTTPS URL，您的请求将通过该终结点使用您的 API 密钥和部署名称进行聊天完成或响应。
* 现在，在 Playground 中运行共享跟踪或数据集需要登录。在注销时查看共享运行仍然有效，并且“开始”会显示“登录以运行此 Playground”工具提示，而不是因身份验证错误而失败。
* Playground 现在会阻止将工作区机密发送到未获准使用该工作区的主机。使用工作区机密的自定义端点必须先获得该机密的批准才能工作。

## 评估者* 调整评估器在 GCP EU 和 GCP APAC 区域不可用。运行调整评估器的规则将被跳过，并且您无法附加新的规则。经过调整的评估器在美国地区仍然可用。
* 评估器、自动化和警报现在显示为页面标题下的选项卡，如“跟踪”。切换选项卡会保留您选择的代理，并且代理选择器不再跳转到所有代理。
* 决策模型评估器现在拒绝 HTTP 端点。使用非 HTTPS 端点保存或测试评估器会返回 422 错误，要求您使用 https\:// URL。
* Raven-1 现在接受最长 512 个标记的较长 H-Select 问题，并且现在可用于所有工作区。这么晚了，共享证据窗口在问题之间的分配更加公平，但相关工具结果不再被早期的低分窗口挤出。
* SystemOne 现在每个请求最多接受 10 个问题，其中选择和评分问题每个最多支持 16 个选项或级别，并在解析之前使用 HTTP 413 拒绝超过 40 MiB 的请求正文。* 您的 `/v1/systemone` 请求现在可以包含通过 `langchain-typesafe` 的 `TypeSafeClassifier` 发送的图像。以前这些请求因 422 错误而失败；现在他们返回结果，并且图像出现在证据来源中。
* 保存旧元数据 JSON 过滤器的规则（例如 `has(metadata, '{"surface": "account-chat"}')`）现在在保存时返回 `422` 错误，而不是每次运行时保存然后失败。该错误链接到过滤器语法文档，您可以使用`eq(metadata_key, ...)`和`eq(metadata_value, ...)`重写过滤器。
* `langsmith_run_rule` Terraform 资源现在接受 `group_by = "trajectory_id"`，因此您可以在 Terraform 中管理轨迹规则。将 `group_by` 更改为 `trajectory_id` 或从 `trajectory_id` 替换该规则。
* Terraform 的 `langsmith_evaluator` 资源现在支持沙盒代码评估器。设置 `code_evaluator.advanced_features_enabled = true` 以运行具有网络访问权限的评估器，安装 `dependencies`，传递 `code_evaluator_input` 例如 `thread`，并将 `workspace_secrets_keys` 作为标头注入。线程输入与设置`group_by = "thread_id"`的运行规则一起使用。

## 修复和改进> [手风琴] 显示所有修复
>
> * Playground 错误不再显示内部异常文本或堆栈详细信息；您现在会看到一条简短的、可操作的消息，例如超时、无法访问的模型端点或内容过滤器停止，并且不支持的附件错误显示允许哪些文件类型。
> * Playground 和 LLM-as-judge 在启用思维的直接 Anthropic 模型上运行，并且在 claude-fable-5-1、claude-fable-5-2、claude-mythos-5-2、claude-opus-5-5 和 claude-sonnet-5-5 上运行，不再因 `OutputParserException` 失败。结构化输出现在使用本机 JSON 架构输出来进行这些运行。
> * 登录查看者现在可以在 Playground 中运行共享跟踪和数据集。 Start 不再返回 401 错误，并且运行使用您自己的工作区。
> * 修复了当两个本地开发服务器在 Windows 上共享一个 SQLite 文件时出现“数据库被锁定”错误的问题。本地 SQLite 数据库现在使用 WAL 日志记录，因此并发提交不再超时。
> * 打开从没有输入变量的集线器提示构建的评估器不再将页面替换为错误屏幕。> * 升级到 Plus 后，您的 raven-1 评估者不再被拒绝。现在，从评估器页面添加或打开 raven-1 评估器会在阻止操作之前检查您当前的计划。
> * 决策模型评估器运行现在会在输出列中显示其答案。以前每行显示模型版本，例如`jev-1.14.0`，而不是决策。
> * 线程、跟踪和 LLM 运行的过滤列表现在会在有限制的分页时返回每个匹配的项目，而不是删除页面之间的项目。
> * 使用 `NOT total_cost:*` 的过滤器现在返回总成本缺失的运行，而不是默默地丢弃它们。
> * 在模型运行之前返回子工具运行时，跟踪消息读取不再因格式错误而失败或删除跟踪。单跟踪和批量请求现在返回模型回复。
> * 全树过滤器现在遵循最相关的可见性设置，因此中间件包装器和其他隐藏运行不会出现在树中，除非您选择“显示全部”。
> * 修复了网关和评估器项目上规则的警报通知，以便查看警报在网关 > 警报或评估器 > 警报上打开规则，而不是代理选择器。> * LangSmith CLI 中的空列表命令现在打印 `[]` 而不是 `null`，因此脚本不再需要对空结果进行特殊处理。
> * CLI 中的分页列表命令现在对于 `--format json` 输出和资源管理器中未设置的字段显示 `null`，而不是 Go 零值，例如 `0` 和 `""`。
> * 您的 Go SDK 请求现在将 `null` 值保留在映射内，因此示例输入、输出、元数据和额外字段等字段在设置为 nil 时不再默默删除。
> * 修复了 JavaScript SDK 的 `createFeedback` 丢弃 `feedbackConfig` 并且从未将其发送到服务器的错误。带有反馈配置的反馈现在随其配置一起到达，并且被拒绝的配置不再丢弃跟踪或其他反馈。
> * 在 pydantic 2.7 和 2.8 上导入 `langsmith.schemas` 不再因 `NameError` 失败，因此 Python SDK 和 `langchain_core.runnables` 会在这些版本上再次加载。
> * 使用 `langsmith datasets upload` 上传数据集现在会保留每个示例的 `metadata` 和空值嵌套在 `inputs` 和 `outputs` 中。以前，这些字段在上传过程中被删除。从 `langsmith datasets export` 导出现在包括 `metadata`，因此导出的文件可以通过上传干净地往返。> * 注释队列中运行的预签名反馈链接现在适用于仅 SmithDB 部署。运行元数据过期后，您对反馈令牌的 POST 和 GET 请求不再返回 HTTP 501。
> * 使用 `v1` API 版本的 Gemini SDK 调用（例如来自 `@google/genai` 3.x 的调用）现在可以通过网关进行工作，而不是因 `501 path not allow-listed by gateway` 失败。

**2026年11月30日至12月7日**

## 亮点

* **沙箱回调密钥移至其自己的 JWKS**：LangSmith 现在在 API 主机上的 `/api/v2/sandboxes/jwks.json` 处发布用于签署沙箱代理回调的密钥（即 `X-LangSmith-Signature-JWT` 标头），除了用于签署 LangSmith 登录名和用户令牌的密钥之外。早在世界标准时间 2026 年 12 月 10 日 16:00，`/.well-known/jwks.json` 的平台 JWKS 就停止列出沙箱回调密钥，并且针对其检查的回调签名失败。在此之前，如果您使用 `SandboxTokenVerifier`，请升级到 Python SDK `langsmith` 0.16.8、JavaScript SDK `langsmith` 0.14.5 或 Go SDK `langsmith-go` v0.35.0 或更高版本。如果您自己验证回调，请从新 URL 读取密钥。切勿接受沙箱回调 JWKS 中的密钥作为登录密钥或用户令牌密钥。不验证沙箱回调或服务 URL 用户令牌的应用程序无需更改。自托管 LangSmith 在 v0.19 中进行了相同的更改。 [Learn more](/langsmith/sandbox-auth-proxy#verify-callback-requests)。
* **访问令牌中更简单的代理身份**：代理访问令牌和云令牌现在将每个代理环境标识为`agent:<agent_uuid>:env:<env>`，环境为小写，工作空间从身份中删除。令牌仍然带有 `ls_workspace_id` 中的工作区，因此无论您在哪里匹配身份，请检查该声明以及 `sub`。代理 API `identifier` 字段和工作负载身份设置步骤使用新值。 AWS、Azure 和 GCP 步骤现在会生成凭证名称和 GCP 条件，并且 GCP 条件通过 `ls_workspace_id` 限制对工作区的访问。 [Learn more](/langsmith/fleet/agent-identity)。
* **LangSmith Chat 使用 LangSmith MCP 工具**：LangSmith Chat 现在从 LangSmith 的 MCP 服务器、Web 面板和 Slack 中加载每个工具，并使用您自己的 LangSmith 权限调用每个工具。它涵盖计费和使用、组织成员、审核日志、部署、提示历史记录、Context Hub、模型价格和沙箱等领域。更改数据的工具会等待您的确认，而具有工具搜索功能的模型仅在需要时才加载工具。 [Learn more](/langsmith/langsmith-remote-mcp)。* **按操作拆分的沙箱 MCP 工具**：LangSmith 远程 MCP 现在将沙箱生命周期、快照、服务 URL 和长时间运行的命令操作公开为单独的工具，例如 `create_sandbox`、`stop_sandbox`、`capture_sandbox_snapshot` 和 `create_sandbox_service_url`。每个工具都有自己的模式，并拒绝它未声明的参数，因此客户端不再传递 `action` 参数。使用 `start_sandbox_command` 启动命令并使用 `get_sandbox_command_output` 读取其输出现在是单独的工具，调用 `sandbox_control`、`sandbox_snapshot_control`、`sandbox_service_url` 或 `sandbox_exec_stream` 的客户端必须切换到新工具名称。 [Learn more](/langsmith/langsmith-remote-mcp)。

＃＃ 引擎* 聊天在自己的沙箱中运行命令和文件：每个聊天都会在 /workspace 中获得一个私有沙箱，模型可以将其与执行和文件工具一起使用，并且只能访问 PyPI 和 npm。
* Slack 中的聊天现在使用 LangSmith 的 MCP 工具来处理 LangSmith 数据，并知道它位于哪个工作区，因此其答案可以链接到正确的资源。它还会发布进度更新，同时继续处理较长的问题。
* LangSmith Slack 中的聊天现在可以发现代理在某些方面做得更好的请求，例如“让我的代理更便宜”，并提出为其设置引擎目标。当您说“是”时，它会在 Slack 线程中运行完整的目标设置，并且 **Open in LangSmith** 会在网络上继续相同的目标。
* 引擎目标现在取代了优先级。如果您的项目已保存优先级，引擎将不再在设置中显示“优先级”部分。您保存的优先级现在显示在**代理概述**中的**用户首选项**下，您可以从那里创建目标。* 当一段时间内的数字、排名或细分包含答案时，侧面板中的聊天现在会在其答案下绘制图表，并且图表在面板的窄宽度下保持可读，雷达图适合面板，条形标签不再重叠。
* Slack Chat 现在可以设置来自 Slack 的 LangSmith 警报。在频道中提及 **@LangSmith**，警报就会发布到该频道，并显示一条线路，指明设置者的名称。警报无法发布到与其他组织共享的 Slack Connect 频道。
* LangSmith 聊天现在可以读取编码代理仪表板。您可以询问有关拉取请求结果、成本最高的拉取请求、编码使用情况以及编码代理的工作类型。它还显示有关丢失或拒绝的模型密钥、繁忙的提供程序和无法访问的端点的明确消息。
* 聊天自动模型现在使用 Kimi K3，自定义应用程序和自定义视图现在可以导出文件、打开深层链接、链接到外部 URL 以及显示运行附件图像。
* 您现在可以从 **部署** 切换器打开影子部署的目标视图，该视图以只读模式在项目目标下显示其问题。在切换器中选择 **生产** 以返回到生产目标视图。* 聊天工具调用现在是普通行，因此单击调用不再打开其参数和结果。
* LangSmith Chat 现在允许每个用户保留最多 5 个 Slack 计划，从 3 个增加到 5 个。超出限制的计划检查将在不运行的情况下删除，因此他们不再使用该模型。
* 现在，每个启用了 Engine 目标的工作区都会出现 Engine 项目指导问题。您不再需要单独的问题标志。
* 现在，您可以通过引擎板和引擎设置在代理环境之间进行切换，这样您就可以在所需的环境中设置引擎并打开其板，而无需离开页面。见解是在您选择的环境中创建的，并且在切换时会保留您输入的问题。
* 在发布修复之前，使用 `langsmith replay` 针对 `investigate` 发现背后的失败生产跟踪重新运行您的应用程序。每个病例报告`fixed`、`still_failing`、`fails_differently`、`timed_out`或`skipped`，`--dry-run`首先列出病例。

## 追踪* Harbor eval 运行现在显示代理在运行的“附件”部分添加、修改或删除了哪些沙箱文件，您可以浏览每个更改文件的差异或其前后内容。
* 在 Python 中调用 `configure_mcp()` 或在 JavaScript 中调用 `configureMcp()` 一次，以跟踪进程中的每个 MCP 客户端和服务器而不包装它们，因此每个工具调用都会成为一次 `tool` 运行。设置 `distributed_tracing` （JavaScript 中的`distributedTracing`）将每个服务器运行嵌套在调用它的客户端运行下，甚至跨进程也是如此。
* 使用新的实验性 `langsmith mcp proxy` 命令跟踪任何 MCP 服务器，无需更改代码。将其放在服务器命令前面，每个 `tools/call` 都被记录为项目中运行的工具及其参数、结果和错误。使用 `--url` 跟踪远程可流传输的 HTTP 服务器。
* 现在，当在 Online Insights 配置窗格和 Insights 作业配置中启用 v2 筛选器表面时，Insights 筛选器使用与仪表板相同的筛选器编辑器。保存的过滤器以 v2 语法显示，没有根运行条件，并且存储的过滤器仅在您编辑后才会更改。* Google ADK 跟踪现在在 **Trajectory** 中正确呈现，每个工具调用显示一次，推理显示为 `reasoning` 块，子代理运行显示为单独的卡片。
* Coding Explorer 现在按照 **未合并 PR 成本** 对用户、Git 用户、存储库和其他分组进行排名，这是在代理的 PR 链接到 GitHub 后，未合并而关闭 PR 的成本。它还按 **用户组** 对成本和令牌进行分组，并且每次运行都计入其标记的每个用户组，因此组总数可以重叠。
* 编码代理跟踪设置现在可在编码代理概述上使用：选择 Claude Code、Codex 或 Cursor，将生成的提示粘贴到编码代理中，一旦第一个跟踪到达，用法就会取代设置。管理员还可以使用托管的 `~/.langsmith-plugins/managed.json` 文件将相同的设置部署到整个组织。* 技能使用图表现在在单个请求中最多显示 100 个技能，因此拥有超过 20 个技能的客服人员会列出所有技能，其余技能的使用情况会显示在“其他”栏中。通过 `POST /v2/runs/analytics` 进行分组分析查询现在接受最多 100 个 `limit`，当省略 `limit` 时仍返回 20 个。较旧的 SmithDB 上的自托管和 BYOC 数据平面拒绝高于其组上限的限制，并出现错误。
* Claude Agent SDK 跟踪现在包括您的钩子在其所属的工具运行或 root 运行上向 Claude 提供的文本，例如 `additionalContext` 和阻止消息。设置 `configure_claude_agent_sdk` 中的 `capture_hook_outputs=True` 将其打开。
* 编码代理拉取请求计数、一段时间内的活动以及最高拉取请求现在仅读取来自代理生产环境的跟踪，并且编码代理页面不再将其范围缩小到连接的应用程序的提供者。没有生产环境的代理会针对这些读取返回 404。
* 会话的线程空闲时间现在上限为 72 小时。 `thread_idle_seconds`高于`259200`的会话创建和更新请求会返回 400 错误，并且会话表单会显示持续时间超过 72 小时的错误。* PagerDuty 和 Dynatrace 的警报操作现在根据确切的 `secret_name` 密钥检查工作区秘密权限，因此具有混合大小写重复密钥的配置无法再隐藏或授予对秘密的访问权限。保存、测试发送和传递拒绝警报操作配置，其密钥仅在情况下有所不同，并且实时触发会跳过此类操作而不会导致规则失败。
* 您现在可以通过 `/v1/platform/thread-details-view` 创建、读取、更新和删除线程详细信息自定义视图，使用 `agent_id` 将视图绑定到一个代理或忽略它以设置工作区默认值。 `/v1/platform/projects/{project_id}/thread-details-view`端点返回项目的视图，首选其代理的视图，并在未设置代理视图时回退到工作区默认值。
* 跟踪快速入门现在会打开在设置打开时获取第一个跟踪的项目，即使该项目不是您正在查看的空项目。它显示了一个命名项目的 toast，并说明要设置哪个变量以在其他地方进行跟踪。
* 框架代理的跟踪快速入门现在在每个工作区的 **使用编码代理** 选项卡上打开，旁边提供 **手动设置**。编码代理和主页弹出窗口的手动设置路径仍然不显示任何选项卡。* 在仪表板上，您现在可以通过将任何元数据键输入 **分组依据** > **元数据** 来按任何元数据键对图表进行分组，即使建议列表中缺少该键，例如 `thread_id`。选择提供的选项以按该键重新组合每个图表。
* 嵌套在LangGraph命令输出中的消息现在呈现为消息和工具卡，并且它们的状态和路由字段在**​​附加字段**下仍然可用。
* Amazon Ergo 1.0 现已在 Amazon Bedrock 上提供，并提供全球和区域定价。具有 `global.` ID 和裸 ID 的基岩模型使用全球费率，`us.`、`eu.` 和 `apac.` ID 使用区域费率。
* 您现在可以使用 `langsmith_model_price` Terraform 资源管理自定义模型价格。为组织中的一个工作区或每个工作区设置价格，LangSmith 使用它来计算运行成本。

## 数据集和实验* 您现在可以在使用 `langsmith experiments run` 的数据集上运行您的应用程序，并将结果记录为实验。每个示例的输入都会转到 stdin 上的命令，其 JSON 输出将保存为运行的输出。命令返回后，数据集评估器对实验进行评分。
* 任务集包现在一次携带任务集的世界，而不是将其复制到每个任务中，因此包含许多任务的大型任务集在试验开始之前不再因“包大于运行者接受的”而失败。
* 模拟运行现在命名其任务所针对的部署修订版，并且代理根据构建该修订版的提交进行构建。新线程需要 `source_deployment_revision_id`，并且在固定线程上命名不同版本的运行会失败并返回 409。
* 除了运行读取访问之外，现在启动模拟运行还需要对跟踪项目的输入和输出进行读取访问。现在，无法看到运行输入或输出的调用者在开始运行、取消运行或读取该项目上的模拟线程时会收到 403。* 数据集克隆现在默认进行一次尝试，因此超时或 5xx 响应不再将示例再次复制到目标数据集中。您仍然可以选择在 Go 中使用 `WithMaxRetries` 或 Java 中使用 `maxRetries` 重试每次调用。

## 评估者

* 您现在可以使用 Azure OpenAI 上的决策模型来评估运行。在决策模型选择器中的 **云提供商** 下选择 **Azure OpenAI**，输入部署名称和 Azure 终结点，并使用 `azure_openai_decisions` 作为 `POST /runs/rules/decision-models` 中的 `provider`。
* 当映射变量在 Mustache 提示中写入 `{name}` 时，规则和评估器预览现在会返回 422 错误，因为 Mustache 将其呈现为文字文本，而法官永远不会收到该值。该错误建议改为写入 `{{name}}`，或将 `template_format` 设置为 `f-string`。
* 评估器分数现在显示生成它们的确切评估器版本。对于 Hub 支持的评估器，分数弹出窗口会在 **评估器版本** 下显示完整解析的提交，并且评估器跟踪记录相同的提交，因此您可以确认哪个提示版本获得了运行分数。* 将运行添加到注释队列或数据集并发送 Webhook 的规则现在在 Webhook 负载中包含 `rule_actions` 字段。它报告批次的每个操作的目标和结果，以及每个运行或线程的结果和返回的 ID，例如 `example_id`。
* LangSmith聊天中的座席现在可以设置在线评估和自动化规则。您可以要求 Chat 创建评估器，在运行中对其进行测试，并将其附加到跟踪项目或数据集。聊天还可以打开或关闭规则、更改其采样和过滤器，以及在您批准后将其删除。
* 工具调用参数的决策模型证据现在指向它引用的确切字段，包括嵌套在 dict 和列表参数内的字符串以及聊天完成工具调用的 `arguments` 字符串。
* raven-1 模型列表现在显示的输入定价为每百万代币 0.042 美元，低于每百万代币 6 美元。 raven-1 的计费没有变化。
* 调整评估器现在声明，无论您的 LangSmith 区域如何，推理都会在美国运行，并链接到同意对话框和 **设置** > **调整评估器** 中的子处理者列表。

＃＃ 行政* 托管 MCP 服务器中的破坏性工具现在需要`confirm: true` 才能运行。如果没有它，呼叫将被拒绝，并且代理会被告知首先请求您的批准。在进行确认呼叫之前，`delete_agent` 和 `delete_sandbox` 等删除呼叫将被拒绝。
* 托管的 MCP `call_operation` 工具现在运行以 POST 发送的只读查询，包括 SQL、运行统计信息、线程统计信息、预构建仪表板以及 v2 运行、跟踪和线程查询。它还运行沙箱命令历史记录和网络日志搜索，命令历史记录的每个 `call_operation` 页最多返回 10 个命令。
* 使用托管 MCP 的代理不再调用已弃用的 API 操作：`search_operations` 忽略它们，`call_operation` 拒绝它们并指向替换项，例如 `retrieveV2` 代表 `runs.retrieveV1`。
* 您的代理现在可以调用 **evaluate_experiment** 使用一个评估器规则对现有实验的运行进行评分，并且它可以在 Insights 作业配置上设置 `schedule_cron` 以按照 UTC 计划重新运行报告。运行 Insights 报告或安排报告现在需要您的批准，因为每次运行都会向您的工作区收取模型调用费用。* 在 SaaS 上，从 SDK、API 密钥和自定义应用程序调用已弃用的 v1 端点现在会失败，并出现 `410`，在 2027 年 1 月 31 日日落之前的分钟数比例不断上升。每次失败都会返回链接到迁移指南的问题详细信息，并且自托管、BYOC 和 UI 不受影响。
* 工作空间创建现在会拒绝客户端在 `POST /api/v1/tenants` 和 `POST /api/v1/workspaces` 上选择的 `id`，并给出 `400` 问题响应，而服务器会分配 ID。只有 BYOC 数据平面在创建工作区时仍可以设置`id`，因此迁移导入会保留其源工作区 ID。
* 重命名的权限现在在访问检查中生效：使用七个权限的旧名称的角色授予和访问策略现在使用新名称，因此 `fleet-skills:read` 变为 `skills:read`，`runs:share` 变为 `runs:create-public-link`，JWT 作用域和沙箱委托上限接受任一名称。
* 现在，您可以在创建或更新访问策略时使用 `expires_at` 设置访问策略的结束时间，以便策略在该时间之后自行停止应用。访问会在 `expires_at` 一分钟内结束，过期的策略仍会列出，以便您可以延长或删除它们。* 您现在可以通过新的 `/v1/platform/grants` API 向用户或您的工作区授予对代理的读取、运行、写入或管理级别的访问权限，并列出对资源的授权。
* SSO 和 SCIM 组名称现在接受组织限制作为内置角色，因此在组同步期间不再删除这些名称中的工作区分配。您还可以使用 `Org Restricted` 作为组名称中角色的较短别名。
* 实例管理员现在可以使用 `DELETE /api/v1/orgs/{organization_id}` 删除自托管上的组织，这会删除其工作区、跟踪、数据集、反馈、存储的文件和共享链接。使用 `GET /api/v1/orgs/{organization_id}/deletion` 跟踪进度。
* 断开 Slack 现在需要 **组织管理员** 或 **组织操作员** 角色，因此它会删除组织中每个工作区的 Slack，并且只有这些管理员才能运行它。
* Slack 安装现在仅请求通知所需的范围，而 Chat 在连接时会请求其自己的范围。从 Slack Marketplace 启动的安装现在会打开一个**连接 Slack** 页面，该页面将工作区链接到您当前的组织，并且没有聊天范围的工作区会显示 **添加聊天** 选项。* 经典 UI 上的工作区会看到一个横幅，邀请他们切换到新的 LangSmith，工作区管理员可以在设置中打开 **使用新 UI** 来切换工作区中的每个人。
* 打开无法访问的工作区链接的自助用户现在会被发送到组织中的默认工作区，并附有计划，并附有通知说明他们打开了哪个工作区。企业成员仍然可以看到组织选择器。
* 当更新的服务条款和隐私政策适用于您的帐户时，LangSmith 现在会在您的工作区中显示可忽略的通知。该通知链接到两个文档，并且不要求您在继续之前接受任何内容。
* 运行统计现在尊重 ABAC 组织中的项目访问控制。对您无法读取的项目的统计信息的请求将返回 403 而不是聚合，并且仅项目级拨款就足以读取该项目的统计信息。
* 自托管平台部署现在在 `/metrics` 端点上公开 `langsmith_license_expiration_timestamp_seconds` 指标，以便您可以在许可证过期之前发出警报。当没有可用的验证过期时，该指标不存在。* Terraform 提供程序现在通过 `langsmith_managed_tool_server_credential` 资源管理秘密托管工具服务器的工作区凭据。存储工作区凭据会删除该服务器上的所有其他凭据，并且如果更换服务器，下一次应用会再次存储它。
* 自定义应用程序现在可以在应用程序工作区旁边的 LangSmith 聊天面板中继续其创建对话，编辑器的空聊天提供三个建议行，这些建议行预填充可编辑提示，以改进布局、添加搜索和过滤器以及查找和修复问题。
* 自定义应用程序编辑凭据现在仅适用于自定义应用程序编辑器向其发出的请求，其他路由会使用 403 拒绝它们。编辑凭据也仅限于为其颁发的沙箱或自定义应用程序，并且不再具有广泛的服务权限。
* 将`langsmith apps get`添加到CLI，它按ID或名称返回自定义应用程序；传递 `--include-files` 也返回应用程序的捆绑包。 Go SDK 现在包含一个`CustomApps` 客户端，用于创建、获取、更新、列出和删除自定义应用程序。* 当在 `POST /v1/managed-tools/servers` 或 `PATCH /v1/managed-tools/servers/{id}` 设置 `connection.scopes` 时，客户端凭据连接上的工具网关服务器现在会返回 400 错误。工作区管理员设置该连接令牌的范围，并且使用 `[]` 清除范围仍然有效。
* OAuth MCP 服务器现在在每次调用时发送其自定义标头（例如环境或公司名称）以及 OAuth 令牌，包括已保存在现有服务器上的标头。添加 MCP 服务器在 **OAuth** 下显示可选的 **自定义标头**，并且 `POST /v1/managed-tools/servers` 在 `connection.headers` 中接受它们。
* 工具网关 MCP 请求和回复现在最多可达 25 MiB，而请求大小为 1 MiB，回复大小为 8 MiB。返回大型结果（例如大型 API 响应）的工具调用不再因“大于 8 MB”错误而失败。
* 自托管部署现在可以在 **工具** > **策略** 中定位舰队代理，包括所有舰队代理、指定舰队代理或通用代理。在前端将 `VITE_FLEET_AGENT_POLICIES_ENABLED` 设置为 `true`，以在策略编辑器中显示 **舰队代理** 代替 **代理**。

＃＃ 反馈* 注释队列表现在显示每个队列的 **需要审核** 和 **已完成** 列，因此您可以在不打开队列的情况下查看剩余的工作量和已完成的工作量。成对队列在两列中均显示破折号。
* `GET /feedback` 端点现在将每个工作区限制为每分钟 3,000 个请求。超过该限制的请求会收到带有 `Retry-After` 标头的 `429` 响应，路径的尾部斜杠形式也计入相同的限制。
* 已弃用的 `GET /annotation-queues/{queue_id}/run/{index}` 端点现在对 LangSmith SaaS 强制执行每个客户端速率限制，因此超出限制的请求将返回 `429` 响应。限制分别适用于每个 API 密钥、每个用户 ID 和每个 OAuth 客户端。
* 服务帐户现在可以完成队列中的注释队列项目，每个项目有 1 次审阅，并且没有指定审阅者，并且一旦调用成功，该项目就会关闭。在其他队列中，服务帐户的完成会返回 **409 冲突** 并且不记录任何内容，因此只有人员的完成才算在内。

## 提示和游乐场* Context Hub 现在存储大于 64 KiB 的二进制文件和文本文件，每个文件最多 25 MiB。通过`/api/v1/platform/hub/repos/{owner}/{repo}/files/{commit}/{file_path}`处的新`GET`和`PUT`路由读取和写入文件的原始字节，目录响应返回使用`encoding: base64`进行base64编码的二进制文件。

## 部署

* 当控制平面无法访问时，BYOC 数据平面将继续提供 API 密钥身份验证、身份、使用限制和 TTL 设置（自上次正确答案起）长达 24 小时。被拒绝或撤销的凭据将从缓存中删除，并且在中断期间不会提供服务。
* 对于运行状态的每次更改，代理服务器 0.16.2 都会在线程流上发布 run_status 事件，因此代理运行时排队的后续事件会在启动之前出现在线程流上，并使用流的恢复事件进行重播。
* Agent Auth 在 `GET /v1/agent-auth/apps/{app_id}/installations` 列出 GitHub、Linear 和 Slack 应用程序的安装，`?external_id=` 查找一个帐户或团队中的安装。您的运行时会在 `GET /v1/agent-auth/apps/{app_id}/installations/{installation_id}/tokens/bot/value` 处读取安装的 `bot` 令牌，因此 Slack 应用程序现在可以安装在许多团队中。* 代理身份验证连接链接现在会在提供商登录之前显示确认页面，因此只有单击“继续”的浏览器才能完成连接。工作区管理员还可以在 **设置** > **连接** > **连接链接** 下设置验证页面，您的应用程序会在登录开始之前确认哪个用户正在连接帐户。
* 代理页面现在显示每个环境的标识符，例如 `agent:<agent_uuid>:env:<env>`，带有复制按钮，并且 API 密钥对话框显示相同的标识符。具有`workspaces:manage`的用户可以从代理页面禁用或启用任何环境中的代理，并且禁用的环境无法获取新的代理访问令牌。
* 在云中运行的 LangSmith 部署现在可以将对端点的入站访问限制为 IP 地址和 CIDR 范围列表，与组织 IP 允许列表分开。在`PATCH /v2/deployments/{id}`上设置`allowed_ip_ranges`列表，这需要`workspaces:security-policy:manage`权限，并发送一个空列表以允许每个地址。
* 对于尚未选择视图的工作区，Studio 现在默认在聊天中打开。图形视图仍然只需单击一下即可，并且选择图形的工作区会保留它。跟踪和数据集的链接在图形视图中打开，因为聊天视图不显示它们。* Cron 创建端点接受可选的 `cron_id` 和 `if_exists`（`raise` 或 `do_nothing`），因此您可以幂等地创建 cron。当 `cron_id` 已被占用时，使用 `do_nothing` 来取回现有的 cron，而不是使用 `409`。
* 现在可以使用`runtime.schedules.list`中的新`threadId`选项按线程过滤计划，并且`runtime.schedules.create`接受带有`ifExists`的`key`，因此重复创建将返回现有计划或引发`ScheduleExistsError`而不是复制。
* TokenReview 模式下的代理身份验证现在向自托管 LangSmith 部署 Pod 颁发代理令牌，而不仅仅是舰队 Pod。在 Agent Auth 的命名空间中作为其部署的代理服务帐户运行且其 Deployment 由部署的 LGP 拥有的 pod 会获取一个命名部署代理的令牌。现在，该命名空间中的自托管部署将显示 **禁用** 选项。
* 具有沙箱的代理现在将图像（例如粘贴图像和浏览器屏幕截图）保存在线程的沙箱中，而不是线程状态中，并且仪表板从那里显示它们。* 托管 Deep Agents 转向现在采用排队的后续运行，这些运行报告到与活动运行相同的 Webhook，因此后续运行会在已经进行中的运行中得到答复。现在保留已获取消息的元数据，例如 `additional_kwargs` 和 `name`。受信任的后端可以发送 `x-mda-tenant-id` 标头将其线程范围限定为租户，因此一个部署可以为多个租户提供服务，每个租户只能看到自己的线程。
* TypeScript 运行时现在提供 pi 和 pi-durable 适配器，因此程序可以运行 pi 编码代理或持久 pi 线束作为其处理程序。
* 组织数据平面现在作为 `data_planes` 资源在 Go、Java、Python 和 TypeScript SDK 中提供。您可以使用类型化请求正文创建 AWS、Azure 和 GCP 数据平面，并通过 MCP 服务器列出和检索它们。 CLI 尚不支持它们。
* 舰队 OIDC 现已可用于 Azure 数据平面。设置 **数据平面设置** > **队列 OIDC** 以使队列接受来自身份提供商的令牌，并且 PATCH /orgs/current/data-planes/\{id} 端点现在接受 Azure 数据平面的 `fleet_oidc`。老模块版本的数据平面需要回滚到新模块，设置才会生效。* 现在可以通过您自己的 VNet 中的专用终结点访问具有专用负载均衡器的 Azure 数据平面，无需 VNet 对等互连。创建 Azure 数据平面时，在专用负载均衡器选项下选择 **专用链接**。
* 新的 AWS 数据平面默认创建没有 CPU 或内存限制的 Karpenter NodePools。在 NodePool 上设置 `cpuLimit` 或 `memoryLimit` 以限制其可以提供的内容。
* 现在，您可以通过在数据平面的 `spec.cmk.services` 中设置 `secretsmanager`，使用客户管理的 KMS 密钥对 AWS Secrets Manager 中的 LangSmith 引导密钥进行加密。在`spec.cmk.serviceKeyArns`或`spec.cmk.encryptKeyArn`中设置密钥。
* AWS BYOC 数据平面上的批量导出目标现在接受 **AWS IAM 角色 ARN** 代替静态凭证。您的数据平面承担您指定的角色，因此将写入导出到您的 S3 存储桶，而无需存储访问密钥。该角色必须标记为 `LangSmithBulkExport=true` 并允许 `MaxSessionDuration` 12 小时或以上。
* 您现在可以在 us-east4（弗吉尼亚北部）区域创建 GCP 数据平面。创建新的 GCP 数据平面时选择 **us-east4**。* 部署额外清单现在可在 BYOC 数据平面上使用。 ServiceAccounts 和工作负载身份适用于您的部署，清单编辑器显示在部署创建和设置窗格中。 SecretProviderClass 需要 Secrets Store CSI 驱动程序，BYOC 数据平面默认情况下不安装该驱动程序。
* 在 AWS、GCP 或 Azure 数据平面上将 `spec.langsmith.frontendEnabled` 设置为 `true`，以便从数据平面主机名为 LangSmith 前端提供服务。浏览器页面加载和资源现在转到前端，API 路由不会改变。需要`images.frontend`。
* 现有的 AWS 数据平面现在可以通过两步删除 ClickHouse：设置 **clickhouse.decommission.requested**，然后将 **clickhouse.decommission.resources** 和 clickhouse.enabled 设置为 false。备份存储桶及其 IAM 角色将保留。
* 自托管 GCP 安装现在可以迁移到 GCP BYOC 数据平面。在数据平面上设置 `spec.migration` 以授予您的自托管 GSA 对存储桶和 SmithDB 元存储的访问权限，并允许您的项目通过 Private Service Connect 进行连接。* 现在，您可以通过 `LangsmithGcp` 资源上的 **spec.langsmith.smithdb** 调整 GCP 数据平面上的 SmithDB 查询、摄取和压缩工作线程的大小，因此小型平面可以在一个 SmithDB 节点上运行这三个任务。您还可以将`spec.sandboxes.host.suspended`设置为`true`来停止沙箱主机并让沙箱节点池缩放为零，并清除它以将其恢复。
* BYOC ingress 现在为通过 HTTPS 连接的客户端提供与`X25519MLKEM768` 的混合后量子 TLS 密钥交换。 TLS 1.2 和经典 TLS 1.3 客户端保持连接，并且您的证书和路由保持不变。
* 将 `CORE_LOG_FILE` 设置为可写路径，将服务器日志镜像到文件，同时控制台输出保持不变。该文件在每次写入时重新打开，因此基于重命名的日志轮换无需重新启动即可工作。
* 将 `LS_APM_DATADOG_USE_EXTERNAL_AGENT` 设置为 `true` 以将代理服务器和队列跟踪发送到现有跟踪代理（例如 sidecar 或主机代理），而不是嵌入的跟踪代理。跟踪转到`DD_TRACE_AGENT_URL`、`DD_AGENT_HOST`或`DD_TRACE_AGENT_PORT`设置的地址，并且应用程序容器中不需要`DD_API_KEY`。* 自托管和 BYOC 部署可以将 `LS_GIN_CLEANUP_ENABLED` 设置为 `true`，以阻止运行创建因大型线程表上的锁定超时而失败。设置 `LS_GIN_CLEANUP_INTERVAL_MS` 来控制后台清理运行的频率，默认为 15000 毫秒。
* 当图形调用没有 URL 的`get_client()` 时，多进程执行器现在可以通过 Unix 套接字访问 API，因此这些调用以运行用户身份运行，具有与单进程模式和 JS 相同的权限。

## 网关

* 您现在可以通过`POST /gemini/v1beta/cachedContents`处的网关创建Gemini显式上下文缓存，然后使用`cachedContent`从`generateContent`请求中引用它们。创建缓存会贯穿您的防护策略，并且具有检测规则的防护策略会为此路由返回 501，因为编辑无法一致地应用于存储的缓存。缓存创建在跟踪中显示为 `gemini.createCachedContent`，其输入标记按模型的输入速率进行计数。使用工作区密钥将缓存的列表、获取、更新和删除传递给 Google。

## 沙箱* 现在，当您创建沙箱或从 Docker 映像构建快照时，您可以将 `architecture` 设置为 `amd64` 或 `arm64`。沙箱在它们来自的快照的架构上运行，沙箱和快照响应报告`architecture`。
* 沙盒命令历史记录和网络日志现在可在公共 API 中使用。您可以通过 Go、Python、JavaScript 和 Java SDK 查询保留的命令及其 stdout 和 stderr 输出，并查询沙箱的网络活动。这些端点尚处于测试阶段，在全面上市之前可能会以不兼容的方式发生变化。
* 沙箱命令句柄现在接受调用者在 `run()` 中提供的 `command_id`，因此您可以在重试后重新附加到同一命令。 Python 和 TypeScript 中会拒绝空 ID。
* 当您在创建时将 `nested_virtualization` 设置为 `true` 时，沙箱和快照现在可以运行自己的虚拟机，例如使用 KVM。未启用嵌套虚拟化的组织会针对请求它的请求获得`403`，并且不请求它的沙箱无法启动虚拟机。
* 您现在可以将停止的沙箱设置为在最多 90 天（从 30 天）后自动删除。将 `delete_after_stop_seconds` 设置为 `0` 以无限期保留它们。* **ssh-setup** 将您的 SSH 公钥添加到沙箱的 `/root/.ssh/authorized_keys` 中，而不是替换已有的密钥。多个人或服务可以将 SSH 设置到同一个沙箱，并且使用相同的密钥再次运行 `ssh-setup` 不会发生任何变化。
* 可抢占的沙箱现在可以挂载卷并保持可抢占状态，因此它们的卷数据在抢占之前会尽力同步，并在重新启动时保持不变。
* 限制出口沙箱现在可以访问 Google Workspace API，包括表格、文档、幻灯片、Gmail、任务、表单、人员和聊天，以及云端硬盘和日历。
* 现在，当您更改规则的 match_hosts 以包含未提供机密的主机时，保留存储的标头机密的沙箱代理规则现在要求您再次输入该值。执行此操作的更新会在标头的值字段返回 422 错误，而不是将存储的机密发送到新主机。
* 现在，您可以在 Python SDK 中设置 `LANGSMITH_SANDBOX_SSE_TIMEOUT_CONNECT`，以缩短沙箱命令在重试之前在已停止的连接上等待的时间。默认保持 30 秒，将其设置为 `0` 会禁用连接超时。* 沙盒主机池现在始终自动缩放，并且将 `maxReplicas` 设置为等于 `minReplicas` 可使池保持固定大小。承诺的 CPU 大小为 `committedCpuTargetPercent`（默认 250），并且 `ephemeralStorageTargetPercent`（默认 70）取代了 `targetUtilizationPercent`，后者现在是已弃用的别名。

## 修复和改进

> [手风琴] 显示所有修复
>
> * 自定义应用程序聊天不再因代理服务器上的 `TypeError` 有关 `eager_start` 失败，因此自定义应用程序页面上的每条消息现在都会运行。代理服务器现在使用 uvloop 0.23.0，图形可以在 Python 3.14 上调用`asyncio.create_task(..., eager_start=True)`。
> * 聊天答案现在变得更短更快，大多数结束答案都在 120 个单词左右，长聊天的摘要会保留您原来的问题而不是丢弃它。答案中的链接标签现在最多显示 48 个字符，因此每个标签的更多内容是可读的。
> * 聊天在压缩长线程后不再立即失败并显示 400，因此您的下一条消息会得到响应。
> * 聊天任务子代理现在使用与主代理相同的工具和指令，因此它们不再因登录过期或单个失败的工具调用而失败。> * 聊天不再运行因输出限制而被切断的回复中的最后一个工具调用，这已保存了半个文件。现在它返回一个错误，要求模型以更少的内容再次调用。
> * 修复了 Agent Builder 轮流显示选择按钮而其上方没有问题的问题。您的代理现在会写一个简短的回复，说明提议的内容，并询问按钮回答的问题。
> * LangSmith 聊天中的平台错误现在包括告诉您如何解决问题的补救措施。例如，每月引擎 LCU 支出限制错误现在会因组织管理员采取提高限制所需的操作而结束。
> * LangSmith Chat 注释队列上的自定义视图再次保存并显示在队列页面上，Chat 直接读取正在审核的运行，而不是搜索队列。
> * 在目标板的后续页面上关闭或重新打开问题不再移动问题或显示成功更改的错误，并且失败的关闭和重新打开操作现在会显示后端错误消息。
> * 引擎运行现在会在运行期间刷新其 LangSmith、GitHub 和存储凭据，因此持续时间超过一小时的运行仍可继续工作。> * 当流结束时，流式 Anthropic 调用不再引发 `TypeError`，并且跟踪现在记录完整输出，包括跨块分割的工具参数以及令牌使用情况。
> * 最新跟踪已超过 30 天的项目现在显示其运行表，而不是跟踪快速入门。
> * 当响应超过 25 MiB 时，亚太地区部署上的大型跟踪和运行查询不再失败并出现 429 错误。现在，最多 1 GiB 的响应可以正常返回。
> * 在实验比较视图中，`metadata.*` 列之后的列中的单元格值现在与其标题对齐。
> * `outputs.<field>` 上的计算列现在在实验比较视图中显示页面加载时提取的值，无需展开。之前，它们会显示截断的输出预览，直到您单击“展开”。
> * 现在可以在一个版本中发布包含 1,000 多个文件的任务集。每个上传请求最多接受 3,000 个文件，因此包含大约 50 个或更多任务的任务集不再因文件限制错误而失败。
> * 包含已保存 OR 过滤器的自动化规则现在在“过滤器”列中显示其过滤器计数，而不是“所有运行”，并且“过滤器”列显示根运行、任意运行和线程条件。> * 现在，在评估器“跟踪”选项卡上的跟踪查看内单击快速过滤器会应用适当的过滤器，并使您保持在“跟踪”选项卡上，而不是将您重定向到 **自动化**。
> * 使用组织共享模型的评估器现在使用组织的 API 密钥在评估器游乐场中运行，因此您不再需要在每个工作区中提供密钥。保存评估器会保留此模型选择，因此自动运行会继续使用组织的密钥。
> * 没有姓名的审阅者现在按其帐户名显示在注释队列 CSV 导出中，如果没有帐户名，则按电子邮件显示。以前，**用户** 字段对于他们来说是空白的。

**2026 年 11 月 23 日至 30 日**

## 亮点* **停止的运行显示已取消或中断**：您故意停止的运行现在显示为 `cancelled` 或 `interrupted` 状态，而不是 `error`。当使用者提前关闭流、触发中止信号或带有 `ls_run_status` 标记的异常时，Python 和 JS SDK 会发送此状态，并且 Claude Agent SDK 跟踪以相同的方式标记中止的对话。 OpenTelemetry spans 可以设置 `langsmith.metadata.ls_run_status` 属性来获得相同的结果，而超时和未标记的取消仍然显示为错误。 [Learn more](/langsmith/run-data-format)。
* **默认加载分页跟踪树**：跟踪和线程视图现在默认加载页面中的大型跟踪，因此长时间运行无需等待完整跟踪。分支按需扩展，过滤搜索在分页树上工作。不支持 SmithDB 的公共共享和工作区继续像以前一样加载完整跟踪。 [Learn more](/langsmith/view-traces)。* **在 Python 中跟踪 MCP 客户端和服务器**：您现在可以通过使用 `langsmith.integrations.mcp` 中的 `wrap_mcp_client` 或 `wrap_mcp_server` 包装每个客户端和服务器，从 Python SDK 跟踪 MCP 客户端和服务器。每个工具调用都记录为 `tool` 运行及其参数、结果和错误。在两侧设置 `distributed_tracing=True`，并且服务器的运行嵌套在客户端的运行之下，因此代理及其调用的 MCP 服务器显示为一个跟踪。这需要`mcp>=2`。 [Learn more](/langsmith/distributed-tracing)。

## 数据集和实验

* 您列出数据集的请求现在受到 GCP、AWS 和 Azure 上每个 API 密钥和每个用户的速率限制，因此数据集查找的爆发会在降低工作空间速度之前返回 `429`。
* 数据集示例上的实验预览和运行选项卡现在使用 v2 过滤器编辑器，当您在 **Traces** 和 **Runs** 之间切换时，它会保留您的过滤器和范围。数据集示例运行选项卡不显示保存的视图，公共共享数据集页面保留之前的过滤栏。
* 现在，您可以使用 `langsmith examples create --from-run <run-id>` 将失败的运行添加到数据集，它会复制运行的输入和输出，并将新示例链接到该运行。传递 `--skip-duplicates` 跳过输入已存在于数据集中的运行。* 您现在可以运行 `langsmith experiments compare BASELINE CANDIDATE` 来比较同一数据集上的两个实验。输出显示了两个实验中发生变化的每个反馈分数和运行统计数据，以及变得更糟的示例，上限为`--limit`​​。
* 您的任务集运行现在会在完成时上传其工件，并且您可以从运行的 API 路径`GET /v1/platform/tasksets/{taskset_id}/runs/{run_id}/artifacts` 下载存档。运行 show `has_artifacts`，下载需要运行源和相关部署上的 `deployments:read`。
* 发布草稿任务集版本以在构建任务时运行和测试任务，而无需更改默认运行使用的版本。任务读取并运行该名称，无版本现在使用非草稿的最新版本，并且任务集报告 `head_version_id` 用于构建写入。

## 部署* 代理服务器现在将代理的访问令牌添加到对 LLM 网关、托管工具和代理身份验证进行的调用中，以便这些服务可以识别哪个代理正在调用。已经携带令牌的调用将保留它。
* Azure BYOC 数据平面现在限制 AKS 子网的入站流量。当设置 **公共** 入口时，TCP 80 和 443 上的流量仅限于互联网来源，否则仅限于连接的网络。
* 多进程调度现在在并发运行之间共享 Python 执行程序进程。设置 `N_JOBS_PER_WORKER` 来控制每个工作副本的并发运行总数（默认 `10`），并设置 `N_PROCESSES` 将该容量分配给执行程序进程（默认 `1`）。
* 您现在可以在使用您自己的安全组 (`vpc.byoVpcSecurityGroupIds`) 的 AWS 数据平面中启用专用部署。每个部署数据库都使用您设置的 Postgres 安全组，或者在您未设置自己的安全组时 LangSmith 创建的 Postgres 安全组。
* 扩展到零现在适用于使用客户管理的 DNS 的 AWS 数据平面。将 \*.\<hostname> 指向与您的主机名相同的内部 Istio 负载均衡器，部署解析时无需使用 LangChain 的通配符记录。* 现在，您可以通过在 `LangsmithGcp` 上设置 `gke.publicEndpointCidrs`，向特定 IPv4 CIDR 打开 GKE 集群的公共 IP 端点。取消设置，端点保持私有状态。每个请求仍然需要 IAM 和 Kubernetes RBAC 访问权限。
* 您现在可以通过将 `spec.ingress.loadBalancerType` 设置为 `alb` 来为 AWS 数据平面入口选择应用程序负载均衡器，这样您就可以附加自己的 AWS WAF Web ACL 或 Shield Advanced。在 `nlb` 和 `alb` 之间切换现有数据平面会替换负载均衡器，并且入口会中断，直到 DNS 指向新数据平面。
* 您现在可以限制哪些 IPv4 范围到达 GCP 数据平面的负载均衡器。在数据平面设置的 **Ingress** 选项卡中添加最多 50 个 CIDR，就像您已经可以为 AWS 所做的那样。
* AWS、Azure 和 GCP 上现有的 BYOC 数据平面现在安装 LangSmith 为每个版本设置的附加版本，因此较新的附加版本可以覆盖之前创建的平面。附加版本不再来自每个数据平面的已保存设置。* 创建私有 AWS 数据平面现在会检查您的 IAM 角色是否可以在创建任何资源之前为沙箱 URL 创建 Route53 DNS 记录。如果角色缺少该权限，创建时会返回一个 `403` 命名缺少的 `route53:ChangeResourceRecordSets` 权限，因此您可以在重试之前升级角色。
* 线程搜索和线程计数接受新的 `metadata_any` 过滤器。传递一个对象列表来匹配其元数据至少包含其中一个的线程，并将其与`metadata`组合以在单个请求中请求一组条件和另一组替代方案。
* 源自 GitHub 的托管深度代理部署现在可用于所有云工作区。当您从云表单中的 GitHub 存储库创建部署时，您可以选择 **这是一个托管深度代理项目**，无需单独启用。
* 主题文本搜索现已在 `POST /threads/search/text` 提供。它会查找其对话包含查询中的每个单词的线程，首先是最近活动的。结果尊重您的 `threads` `search` 身份验证处理程序。将 `FF_LANGSMITH_THREAD_SEARCH` 设置为 `true` 以在您的部署中启用它。* Agent Server 现在在其 JavaScript 运行时中包含 zod 4.6.7，它修复了 zod 4.4.3 中的高严重性建议 GHSA-mrhx-c7xc-m3w5。 Agent Server 0.16.15 和 0.15.17 提供了此修复。
* Cron 接受 `tools` 和 `lifecycle` 流模式，因此计划运行可以将子代理面板和工具事件流式传输到加入它的客户端。检查`GET /info`中的`flags.cron_stream_lifecycle`以确认支持。
* 对 API 主机上的 Prometheus `/metrics` 路径的请求现在会在 SaaS 边缘返回 403，而沙箱服务 URL 和连接隧道仍然为自己的 `/metrics` 提供服务。
* 从 `sandbox/Dockerfile` 构建的沙箱现在可以提取私有 `FROM` 图像。使用映像的主机、用户名和 `password_env` 声明 `registry`，并且构建将向注册表进行身份验证。
* 将您自己的 Slack 应用程序引入 Agent Auth：`POST /v1/agent-auth/apps` 现在接受 `provider: "slack"`、`existing.bot_token` 和 `existing.signing_secret`，并且 Agent Auth 存储应用程序的第一个团队安装。使用新的 `POST /v1/agent-auth/apps/{app_id}/installations` 路线将更多 Slack 团队添加到应用程序，并使用 `GET /v1/agent-auth/apps/{app_id}/installations/{installation_id}` 读取一个安装。* 代理身份验证应用程序现在报告 `status`（`pending`、`creating`、`active`、`deleting` 或 `removed`），并且在应用程序创建或删除时，它们会返回 `session_id` 进行轮询。授权会话现在报告 `kind`（`authorization`、`app_create`、`app_install` 或 `app_delete`），以便您可以了解每个会话的作用。
* 代理身份验证在 `github` 对象中返回 GitHub 应用程序的字段，在 `app_metadata` 中返回 Microsoft Teams 机器人的字段，其 Azure 机器人页面在 `html_url` 中。您还可以通过将 `provider: microsoft-teams` 和 `source: existing` 发送到 `POST /v1/agent-auth/apps` 来引入现有的 Microsoft Teams 机器人。
* 线程流上现在可以使用转录模式：`GET /threads/{id}/stream?stream_modes=transcript` 发送 `turn`、`item` 和 `delta` 事件，您可以从 `/transcript` 位置实时关注这些事件。传递 `after` 或 `Last-Event-ID` 以恢复而不丢失文本，并且当您需要重新阅读成绩单页面时，流会发送 `reset` 事件。

## 评估者* 线程评估器现在接受 V2 过滤器，因此您可以过滤整个线程总计，例如轮数、令牌、成本和持续时间以及运行级别条件。现在每个工作区的线程总数都可用。
* 评估器规​​则现在包括一个 **Trigger On** 部分，其中包含 **Threads**、**Traces** 和 **Runs** 选项卡，以及范围仅限于所选跟踪项目的已保存过滤器。项目运行规则的决策模型评估器还支持 V2 运行过滤器。
* 使用 `langsmith evaluators upload` 上传整个评估器文件并保留其导入和辅助函数，然后添加 `--advanced` 创建在沙箱中运行的高级评估器。 `--function` 现在是可选的并且已弃用。
* Python 评估器现在支持 `import yaml` 并预安装了 PyYAML 包，因此您的评估器代码无需任何额外设置即可解析 YAML。
* 您对决策模型网关的 SystemOne 请求现在可以发送 LangSmith 轨迹对象及其消息和 message_locations，以代替聊天完成消息。图像、音频和文件部分不再导致 422；它们显示为短占位符，自定义工具调用和函数调用显示为工具调用。* SystemOne 问题现在可以在网关上使用模型 ID `raven-1` 以及 `latest`，并且默认情况下都会发送到 prod 中的同一最新检查点。省略模型的请求仍然使用`latest`。
* 当 `filter`、`trace_filter` 或 `tree_filter` 具有超过 500 个条件时，规则创建和更新请求现在会返回 400 错误。当过滤器未更改时，仍可以编辑具有较大过滤器的现有规则。

## 网关

* 范围 v2 过滤器编辑器现在可在网关跟踪中使用，因此您可以在网关 **Traces** 表中构建过滤器，并在 **Traces** 和 **Runs** 之间切换时重新获取过滤器。
* 现在，您可以从新的“入门”选项卡发送第一个网关请求，该选项卡会在请求建立索引后显示其跟踪。
* 您的 LLM 网关页面现在有一个 **监控** 选项卡，显示网关流量的可编辑仪表板。您可以在其上添加、编辑和重新排列图表和文本块。
* 现在，当 `X-Gateway-*` 标头值或 `X-Gateway-Metadata` JSON 值超过 256 个字符时，网关请求将返回 HTTP 400。像以前一样接受 256 个或更少字符的值。* 网关支出现在可以按工作区和组织 **Usage** 视图中的用户组进行细分，每个组的运行都带有 `ls_user_group:<id>` 标签，而不是 `gateway.user_group_ids` 元数据。在此更改之前记录的运行显示为“未分类”。
* 您现在可以使用时间范围旁边的新 **导出 CSV** 按钮将网关使用支出表导出为 CSV。该文件包括当前细分、过滤器和时间范围中的每个实体，按总支出排名，包括支出、平均支出、份额和令牌列。
* Vertex AI 嵌入现在可以通过网关以 Google 的本机格式使用。对于 `/vertex/.../publishers/google/models/{model}`，请致电 `:embedContent` 或 `:batchEmbedContents`，对于 `gemini-embedding-*` 型号，请致电 `:predict`。请求到达 Vertex，而不是返回 501 错误。
* 工作区编辑者现在可以使用其个人访问令牌和编辑者角色 API 密钥调用 LLM 网关，而无需自定义角色。支出和模型访问策略仍然控制着网关的使用。* 实验性 `langsmith gateway wrap` 命令使用您的 LangSmith 登录名或 API 密钥，通过 LLM 网关发送的 Anthropic 和 OpenAI 请求运行 Claude Code、Codex 或任何其他命令。 `langsmith gateway models` 命令列出网关为您的工作区提供服务的型号，并且 `--provider` 筛选列出的一个提供商。
* 当多台服务器共享一个代理身份验证连接时，您现在可以为每个 MCP 服务器声明 OAuth 范围。每台服务器都要求自己的范围，并且对一台服务器的同意不会缩小另一台服务器的授权范围。
* 工具包现在将来自使用协议 2026-07-28 的 MCP 服务器的启发请求转发回您的客户端。您的客户回答请求并重试工具调用，然后调用将根据您的回答继续。
* 您的工具调用现在可以通过工具网关模拟器运行，该模拟器显示每个网关步骤，包括批准、凭据和服务器结果。仅检查显示调用在不调用工具的情况下将通过的检查，“工具”页面上的新“模拟器”选项卡可让您运行或检查一个工具。 **模拟器**选项卡现在显示在您工作区的“工具”页面上。* 通过最终用户的 OIDC 访问令牌中的声明来阻止或请求批准工具调用。命名要匹配的声明和值，例如 `roles` 或 `groups`，然后选择 **适用于** 下的 **身份提供商**。这适用于任何身份提供商，并且现已推出。
* 您现在可以将内置工具添加到工具包中，而无需先连接内置工具。内置工具出现在工具包编辑器中，关闭的内置工具将被排除在服务器列表之外。

## 追踪

* 跟踪会打开有跟踪的最高环境，如果没有跟踪，则打开生产环境。仅具有开发和登台的代理现在打开登台。新连接的外部代理打开其本地项目。
* 代理概述中的型号表现在显示以美元为单位的型号支出以及每个型号在记录支出中所占的份额（按成本排名）。当某个时间范围内没有记录模型成本时，该表将回退到调用计数和调用份额。
* 现在，您可以按用户、Git 用户、存储库、工具或自定义元数据键在编码代理资源管理器中细分拉取请求计数，每个组的栏按拉取请求状态划分。* V2 运行 API 中的运行读取、V2 运行查询和实验比较现在接受 `select` 参数中的 `inserted_at`，该参数返回每次运行存储的数据可用时的服务器处理时间。使用它来显示正在进行的运行上次更新的时间。
* `langsmith trace get <id>` 现在可以通过 v2 项目列表查找没有 `--project` 的跟踪项目，因此不再依赖于已弃用的 v1 在云端运行查询和自托管的 `>= 0.18.23`。自托管 `< 0.18.23` 保留 v1 查找。

## 提示和游乐场

* 将模型请求发送到自定义端点的公共提示现在会在 Playground 打开之前显示数据风险警告，包括当您直接打开 Playground 链接时。取消将返回到所选版本的提示详细信息。

## 沙箱* 实例管理员现在可以使用 `/api/v1/platform/ops/sandbox-clusters` API 或 **设置** > **基础设施** > **沙箱集群** 页面在多个沙箱集群上运行沙箱，并将工作区映射到其中之一。未映射的工作区会像以前一样继续创建沙箱，并且您的 API 调用不需要更改。
* 沙箱现在可以阻止，直到它们准备好为止。将`--wait`传递给`langsmith sandboxes create`以在打印之前等待沙箱，并使用`--timeout`（默认5m）设置等待多长时间。 `langsmith sandboxes start` 现在默认等待并接受 `--wait=false` 立即返回。两个命令在失败或超时时都以非零值退出，并命名接下来要检查的命令。注意：`start`之前无限制等待，现在5m后停止，除非你经过更长的`--timeout`。
* 具有联合凭证的沙箱，包括角色支持的 S3 挂载、AWS 角色身份验证以及 GCP 或 Azure 工作负载身份，现在可以在主机耗尽时进行实时迁移，而不是暂停。您的沙箱在整个移动过程中持续运行，并且其凭据在目的地上持续有效。* 已完成的 GitHub Actions 运行器框现已停止而不是删除，因此它们的 CPU 和内存指标在框页面上保持可见状态 7 天。停止的盒子不会产生计算费用，并且会在 7 天后自动删除。
* 共享沙箱服务 URL 现在接受 `Authorization: Bearer` 标头中的 LangSmith OAuth 访问令牌，因此 API 客户端无需浏览器登录流程即可调用它们。为其他资源发行的令牌获得`401`，API 密钥和其他范围令牌获得`403`。
* 沙箱不再有计数限制。您的工作区现在仅受总 CPU 和内存的限制，因此创建、启动和唤醒不再因为运行的沙箱过多而被拒绝。 **沙箱**概述显示没有沙箱限制，并且`GET /v2/sandboxes/usage`返回`sandboxes_limit: 0`。

＃＃ 行政* 一旦您将服务器及其客户端 ID 添加到自托管或 BYOC 部署中，外部 MCP 服务器现在就可以为其自己的资源请求 LangSmith 令牌，并且您的 OAuth 客户端可以在 `/userinfo` 使用这些令牌。
* 托管 MCP 客户端现在可以连接到 `/mcp?toolset=core`，列出一组精选的 15 个工具，用于工作区、项目、跟踪、数据集、实验和提示，以及用于 API 其余部分的 `search_operations`、`get_operation` 和 `call_operation`。 `all` 工具集保持默认状态，`core` 工具集不是只读的，因为 `call_operation` 还可以创建反馈并设置注释队列项状态。
* 代理现在可以使用 LangSmith MCP 服务器以`call_operation` 和 `charts.preview` 的时间序列形式获取指标。响应具有与仪表板显示的相同的存储数据。
* 具有 `organization:read-metadata` 权限的 API 密钥和浏览器会话现在可以从 `GET /api/v1/orgs/permissions` 检索组织权限列表。受限成员和残疾组织的成员也可以检索此列表。
* `GET /api/v1/workspaces/{workspace_id}` 上的无效 `include_deleted` 或 `data_plane_id` 值现在返回 422 响应作为 RFC 7807 问题详细信息，并使用 `errors` 列表命名每个无效参数。* 自定义角色编辑器现在为舰队代理、技能、沙箱和 MCP 服务器以及`runs:create-public-link`、`datasets:create-public-link` 和 `prompts:make-public` 提供按资源共享权限。可以更新舰队代理或舰队技能的现有自定义角色会自动接收匹配的共享权限。
* 现在，您只能在禁用停止新运行的情况下禁用代理环境；如果没有，禁用请求将返回 409，并说明原因和下一步操作。
* 2026 年 12 月 7 日至 2026 年 12 月 31 日期间的 New Plus 升级包括第一个月的一个免费座位。您的 Plus 发票在免费月份结束之前会减少一个座位的费用，然后从该日期起按比例收取完整座位数的费用。
* 托管聊天津贴现在每个 UTC 月更新一次，企业组织可以在其包含的津贴之外使用聊天，从他们的承诺和合同超额条款中提取。组织管理员可以设置每月付费使用上限，当尚未配置企业 Chat 计费时，Chat 会显示计费设置消息。* 计划的 Slack 检查现在从您线程中的 LangSmith Chat 运行：要求 LangSmith Chat 稍后或按定期计划检查某些内容，并且仅在有新闻时才会发布。计划使用 UTC cron 表达式，代理会从您的 Slack 时区转换本地时间。
* 聊天中的图表现在包括热图、迷你图、顶部列表和堆叠水平条，折线图和面积图可以标记部署和事件。图表还可以绘制目标范围，折线图和条形图可以为另一个单位的数字绘制第二个轴，例如迹线计数旁边的 P99 延迟。
* 仅当应用程序的当前捆绑包中存在该文件时，自定义应用程序现在才可以更新到新的入口点。对缺失、不安全或空路径的仅入口点更新现在会返回 400 错误，而不是破坏应用程序。
* 设置 `LANGSMITH_EXIT_CODES=detailed` 以使 CLI 退出时带有不同的代码，包括输入错误、身份验证、未找到、冲突或计划限制、`--wait` 超时、服务器或连接错误以及速率限制。诸如`langsmith traces lst`之类的错误子命令现在会失败并显示建议，而不是打印帮助并退出0，并且破坏性命令会提示确认或接受`--yes`。* 标准输出保持干净：现在，当保存多个配置文件时、当更多项目匹配时 JSON 列表停止于 `--limit` 以及当运行或跟踪列表仅搜索默认的 7 天窗口时，CLI 现在会为每个命令写入一次 stderr 注释。在 `--format json` 或 `--jq` 下，每个注释都是一个带有 `notice` 字段的 JSON 对象。
* 现在每个 `langsmith` 命令都接受 `--json` 作为 `--format json` 的简写。将 `--json` 与不同的 `--format`（例如 `pretty` 或 `yaml`）组合，会返回错误。 `--json=false` 保持输出格式不变。
* 将 `--if-not-exists` 传递给 `langsmith datasets create`、`langsmith prompt create` 或 `langsmith agents create` 以返回现有资源，而不是因 409 冲突而失败。该命令以相同的输出形状打印它并退出 0。
* `langsmith setup` 现在安装 `langchain-skills` 中的 LangChain 技能，而不是已停用的 `langsmith-skills` 软件包。在 Claude Code 中，安装程序会删除旧插件（如果存在），而在 Cursor 和 Codex 中，安装程序会删除安装程序安装的旧技能文件夹。
* 您现在可以使用 `langsmith_tunnel` 和 `langsmith_relay` 资源在 Terraform 中管理组织隧道和中继。在任一资源上设置 `name`、`description` 和 `enabled`，并按 ID 导入现有连接。

＃＃ 反馈* 现在，您可以通过在项目旁边传递线程 ID，从 Python 和 JavaScript SDK 发布有关整个对话线程的反馈，而无需运行或跟踪 ID。话题反馈对整个对话进行评分，就像话题评估器所做的那样。
* 仅使用运行 ID 发送的反馈现在会进入反馈队列，并在大约 15 到 35 秒后出现，而不是立即返回 200。完整运行坐标的反馈未改变。

## 引擎

* 同时获取新问题和新跟踪通知的 Slack 通道现在将新跟踪作为问题卡线程中的回复发布，因此它们不再在每个新问题旁边显示为单独的消息。
* 一旦存在拉取请求，该问题的 PR 芯片将显示 **查看 PR**，并且不再警告尚未打开的引擎修复。 Engine 的修复现在位于具有您自己的拉取请求的存储库中的 *​​Engine PR** 披露项下，并且每个未打开的修复都有其自己的 **Open PR** 按钮。

## 修复和改进> [手风琴] 显示所有修复
>
> * 多回合 Gemini 轨迹现在显示 **线程** 消息视图中的每个回合，而不是仅第一个回合。
> * 使用 getLangchainCallbacks(runTree) 对 LangChain 模型和链的调用现在显示为您传递的 RunTree 的子运行，而不是开始新的跟踪。
> * Gateway Credits 上的 Kimi K3 现在可以在 Responses API 上运行。以前，请求失败并显示“此操作被您组织的数据策略阻止”。
> * 现在可以在 Playground 中使用工具调用重放 Gemini 3 跟踪，而不是因错误而失败，因为模型从跟踪中接收思想签名。
> * 在 Amazon Bedrock 上使用 Claude Opus 5.5 或 Sonnet 5.5 评分的评估器现在已完成，而不是因 400 错误而失败。他们的运行和成本显示在评估者页面上。
> * 在 Amazon Bedrock 上使用 OpenAI 的 gpt-oss 模型的评估者现在记录支出和运行情况。此前，这些评估者显示 $0 支出和 0 次运行。现在，对于使用 API 密钥连接 Bedrock 的工作区，它们会通过网关进行路由，就像 Claude-on-Bedrock 评估者所做的那样。> * 在大型工作区中查找运行反馈时，在线评估不再因超时错误而失败。批处理现已完成，超时错误显示底层数据库原因而不是空白消息。
> * 现在，当模型流输出速度快于服务器发布速度时，停止运行会立即结束其运行步骤，因此停止的回复不再完成并完整保存。
> * 在 BYOC 部署中，代理服务器 Pod 现在会在许可证检查收到 403 响应时启动，而不是无法启动。
> * 公共主机名的集群内调用者不再被具有源白名单的 BYOC 面向互联网的入口丢弃，因此代理 Pod 不再在许可证检查时发生崩溃循环。
> * 现在，当第一个 `langsmith` Helm 安装中断时，您的 AWS 数据平面会完成配置。释放会回滚并重试，而不是停留在 `pending-install` 直到超时。
> * 在没有沙箱主机准备就绪时创建或克隆沙箱卷现在会返回带有 Retry-After 标头的 503 NoSandboxHostsAvailable，而不是 500 InternalError。使用相同的名称重试是可行的，因为不会留下任何失败的卷。> * 当一个批准门控多个调用时，以及当一轮在调用获得结果之前结束时，记录中的工具调用现在会显示正确的状态，结果现在显示为不完整，而不是正在运行或等待批准。
> * 现在，通过中断停止回复会以 **取消** 的方式结束，因此它不再首先传输瞬态 `error` 状态。显示错误或提供重试的客户端不会在每次停止时触发。
> * 使用客户端凭据或 GitHub 应用程序的工具服务器现在在访问令牌过期后仍保持**连接**。代理身份验证会在下一次工具调用时更新令牌。如果提供商在续订期间拒绝客户端密钥，服务器将显示 **重新连接** 并且您必须重新连接它。
> * Connect 现在适用于客户端凭据 OAuth 连接上的服务器。管理员可以在“工具”页面上为工作区连接一次服务器，成员可以使用工作区令牌而无需连接自己的帐户。> * GitHub 的凭据现在会在刷新令牌过期或被撤销时提示重新连接。以前，令牌读取失败并出现 502 错误，并以“凭据验证暂时不可用”结束运行。您的运行现在会显示重新连接这些凭据的提示，并且令牌读取会返回 409 并显示“需要 OAuth 授权”。
> * Adding a custom MCP server whose authorization server URL ends in a trailing slash, such as Carta, no longer fails with **502 OAuth provider request failed**.现在开始为这些服务器进行 OAuth 设置。
> * 来自您断开连接的服务器的工具不再立即出现在您的工具包中；下一个列表提供了其连接工具，而不是连接时缓存的工具。
> * Creating or updating an alert rule with a webhook whose **headers** or **body** is not a JSON-encoded string now returns a 400 error that names the invalid field, instead of an empty 200 response that created no rule.

**2026 年 11 月 16 日至 23 日**

## 亮点* **沙盒卷、批量删除和 CLI 选项**：沙盒卷（测试版）和LangSmith登录服务 URL 现在可用于每个工作区，包括自托管和 BYOC 部署。您可以创建、列出、克隆和删除卷，在一个请求中删除多个沙箱，并通过 `langsmith sandboxes` CLI 和 SDK 检查工作区限制的使用情况。 CLI 还添加了用于文件的 `cp` 和 `ls`、`--preserve-memory-on-stop` 以保持跨站运行的进程，以及 `snapshot capture --include-memory`，以便新的沙箱从保存的内存中恢复。 [Learn more](/langsmith/sandbox-cli)。
* **默认情况下可用的高级代码评估器**：高级代码评估器现在默认可用，因此您无需选择即可创建和运行它们。在 BYOC 和自托管 LangSmith 上，只要启用了沙箱，它们就可用，并且 `SANDBOX_FEATURE_ENABLED` 设置在自托管安装上控制这一点。没有沙箱的部署不会显示高级评估器控件或接受高级评估器创建，并且 BYOC `codeEvaluatorV2Enabled` 选择加入字段已被弃用和忽略。 [Learn more](/langsmith/advanced-code-evaluators)。* **用户组重命名已完成**：用户组现在跨权限、网关跟踪和网关策略使用一组名称。 `organization:user-groups:*` 和 `workspaces:user-groups:*` 权限取代了 `teams` 权限，并且网关跟踪携带支出图表读取的 `gateway.user_group_ids`。 This is a breaking change, so update clients that send the `X-LangSmith-Team-Tags` header or `ls_team:` tags, gateway policies with a `team_id` matcher, custom roles that use `teams:*` permissions, and saved trace filters on `gateway.team_ids`, because none of these work any longer. [Learn more](/langsmith/user-groups)。
* **Runs resume after replica shutdown**: When a replica shuts down, Agent Server on Postgres hands in-flight runs back to the queue at step boundaries.然后，检查点线程在另一个工作线程上恢复，而不是以错误结束。 Agent Server 现在附带 LangGraph 1.2.20，恢复耗尽的运行需要 LangGraph 1.2.15 或更高版本。 [Learn more](/langsmith/scalability-and-resilience)。

## 部署* Your deployments now compress JSON responses with brotli or gzip when your client sends an `Accept-Encoding` header, which makes large responses from `GET /threads/{thread_id}/state` and `GET /threads/{thread_id}/history` much smaller.来自 `/runs/stream` 的流式响应未压缩。
* Cloud SQL deployments now show a Postgres Out-of-Memory Restarts chart on the Monitoring tab, and the deployment page warns you when Postgres ran out of memory in the last 24 hours.当您可以调整数据库大小时，警告会包含“更改数据库大小”按钮。
* You can now create an agent environment with a personal or service key, so `mda dev` creates a local environment for your agent instead of falling back to a plain `<agent>-local` project.密钥需要项目创建权限。跟踪密钥无法创建环境。
* Deployment metrics now include per-priority charts for the Workers section when your deployment sets a priority callback: **Longest Wait to Start by Priority**, **Runs Ready to Start by Priority**, and **Running Runs by Priority**, each with one line per priority level.没有优先级回调的部署不会有任何变化。* 当工具调用需要批准时，Studio 的默认聊天现在会显示批准、编辑和拒绝卡，而不是原始 JSON 编辑器。建议的文件写入和替换在这些卡内显示为差异，并且在发送之前检查编辑的参数。
* 云部署不再返回可部署的机密。 Requests to the **deployable secrets** and legacy `secrets` routes now return 404 for Cloud deployments, and listener-managed deployments continue to work.
* 修订表格不再显示存储的秘密值。保存修订可以保留您未触及的任何秘密的存储值。
* GCP data planes now pull their add-on images (cert-manager, External Secrets, Istio, KEDA, and the Cloud SQL setup Jobs) from Artifact Registry at `us-docker.pkg.dev/langchain-artifacts/langsmith-byoc`, so your firewall allowlist needs only Google endpoints, the LangSmith control plane, Let's Encrypt, and your LLM providers.现有数据平面在下次协调时采用新注册表，并且完成的设置作业不会重新运行。* 现在可以使用 GCP 数据平面的默认拒绝出口防火墙。 Set `spec.network.egressFirewall.enabled` to `true` on **LangsmithGcp** to allow only the internal ranges, Google APIs, your `allowedCidrs`, and HTTPS to your `allowedDomains`, with all other outbound traffic denied and logged. Turning it on requires `privateGoogleApis`, and it needs the patched compute provider image (`gcpProviders.computeRuntimeImage`) until a provider release can create the policy association.
* 现在，当您在自托管安装或 BYOC 数据平面上创建部署时，您可以选择 Kubernetes 命名空间。该列表仅显示管理员允许您的工作区使用的命名空间，并且命名空间在创建后无法更改。
* Agent Server images now declare port 8000 with `EXPOSE`, so tools that read an image's declared ports, such as sandbox snapshots, can find the server port.运行 `docker run -P` 或 Compose `publish_all` 现在会发布端口 8000。
* Workload identity for AWS, Azure, and GCP now uses the pod token of your deployment, so your deployment no longer sends its API key to get cloud tokens.如果代理身份验证拒绝 Pod 令牌，部署将继续使用其 API 密钥。* 现在，您可以在创建 GCP 数据平面时设置可选的 VPC 网络 MTU（例如 1440）以匹配对等集线器或互连。将该字段留空以保留 GCP 的默认值 1460。现有数据平面保留其当前的 MTU。仅当节点池滚动后，更改 MTU 才会在节点上生效。
* 新的私有 AWS 数据平面在内部入口负载均衡器上仅接受来自 VPC 及其节点子网的流量，而不是来自任何地址的流量。现有数据平面保留其当前规则，对等 VPC、Transit Gateway 或 VPN 中的呼叫者需要在 **allowedSourceRanges** 中列出。
* 新的 GCP 数据平面从您的网络 CIDR 中划分出其 GKE Pod 范围，并为服务提供 Google 的托管范围，因此到您专用范围的 Pod 流量可以保留您的地址空间；现有数据平面不变。
* GCP 专用部署的 Cloud SQL 备份现在保留在实例的区域中，例如 `us-central1` 或 `northamerica-northeast1`，而不是 `us` 或 `eu` 多区域。新实例自动使用该区域，现有备份保留在其原始位置，直到过期。* 新的 BYOC 数据平面从其云的最新稳定模板快照开始。如果您的云还没有稳定的快照，则在配置之前创建会返回 503 错误。
* 部署构建和 CLI 构建现在可在使用 `byoIam` 的 AWS、Azure 和 GCP 数据平面上运行。在打开构建之前应用 BYOC Terraform 模块的 `deployment_builds` 设置。
* 代理服务器现在有一个 `GET /threads/{thread_id}/transcript` 端点，它以轮流的方式返回线程的对话，最新的在前。每个页面都包含一个 `position`，您可以使用它来重放较新的流事件。具有错误 `limit`、`format`、`cursor` 或 `position` 的请求返回 422，不再位于线程活动分支上的游标返回 410。
* 多进程部署现在在 Prometheus 中公开一个公共 `lg_api_run_success_counter_total` 指标，对成功完成的运行进行计数，以便您可以根据 SLA 跟踪运行成功率。
* 现在，当同一环境变量名称出现多次时，部署创建和修订请求会返回 400 错误，并且该错误会列出重复的名称。以前，最后一个值默默地替换了前面的值。现在，将 .env 文件粘贴到变量表单中会更新具有相同名称的现有行，而不是添加重复项。* 缩放至零现在适用于使用 `byoIam` 的 AWS 和 GCP 数据平面，因此您可以使用自己的 IAM 设置启用 `langsmith.scaleToZero`。在 GCP 上，在启用 BYOC Terraform 模块之前应用 `scale_to_zero`。
* 托管 Deep Agents 现在可供每个具有 LangSmith 部署访问权限的组织使用。您无需单独的授权即可部署托管 Deep Agents。
* 托管 Deep Agents 沙箱选项现在可以在每次运行时解析：`defineSandbox` / `define_sandbox` 上的 `resolve` 函数选择每个运行的沙箱大小和代理，或返回 `null` 以使运行没有沙箱，因此编译一次的图形仍然可以调整每个运行的沙箱大小。
* 当代理服务器的 `A2A_ALLOWED_DATA_MIME_TYPES` 设置中列出了数据内容块的 MIME 类型时，代理现在可以在 A2A 响应中返回类型化 JSON 作为 DataPart。具有列出的 MIME 类型的数据块将其元数据保存在最终响应、流式工件、所需输入的消息和历史记录中。将 `A2A_ALLOWED_DATA_MIME_TYPES` 设置为以逗号分隔的 MIME 类型列表；默认为空。
* 您现在可以从创建模式创建 DEV 层 AWS 数据平面。 DEV 使用较小的单可用区数据库和单个 Redis 节点，成本较低，但可用性不高。* 托管 Deep Agents 应用程序现在会在 `on_event` 处理程序运行之前，在验证后立即回复 GitHub、Linear 和 Slack 交付，因此速度较慢的处理程序不会再导致交付超时。 `allow_bot_triggers` 打开且 `trigger_mode` 设置为 `all` 的 Slack 应用程序现在会获取其频道中的每条机器人消息（无论是否提及），因此它们的处理程序应决定要回答哪些机器人。

## 提示和游乐场

* **Playground** 中的 Databricks 模型选择器和评估器现在建议 Claude、GPT、Gemini、Llama、GPT OSS 和 DeepSeek 的端点。可用性取决于您的工作区，并且您仍然可以键入任何自定义端点名称。
* Playground 和 LLM Gateway 现在为 OpenAI 提供 `gpt-6.2-sol` 和 `gpt-6.2-astra`，以及针对 Google Gemini 和 Vertex AI 的 `gemini-4-carbon`、`gemini-4-argon`、`gemini-4-neon` 和 `gemini-4-hydrogen`。新的 LLM Gateway 后备链以 `gpt-6.2-sol` 开头，新的 Google Gemini 和 Vertex AI 模型选择器默认为 `gemini-4-neon`。
* Playground 提示不再从文件预览运行脚本：存储的文件内容现在仅显示为沙盒图像、音频、JSON、CSV 或 PDF 预览，其他文件源显示为带有文件名的文本卡。

＃＃ 行政* 免费和开发人员工作区现在可以在“代理概述”页面上看到一个使用量表，显示本月使用了 5k 包含跟踪的数量。使用率达到 80% 后，仪表将被可关闭的横幅取代，并提供 **解锁更多痕迹** 按钮。
* 设置现在在统一工作区中使用代理环境术语，包括使用配置、数据保留、评估者支出限制、引擎使用、精细使用分组和 Webhook 过滤器。经典工作区保留项目措辞。 API 字段和导出未更改。
* 工作区秘密列表端点现在返回页面结果，并带有下一页的 `next_cursor` 令牌。使用`page_size`每页最多设置100个秘密，并通过`cursor`检索下一页。端点位于`GET /api/v2/workspaces/current/secrets`。
* 您现在可以要求LangSmith Chat 或任何MCP 客户端列出、创建、更新、删除和测试警报规则。 Slack 警报触发还会将每个规则的描述显示为按钮上方的上下文行。
* 您的 BYOC 数据平面代理使用的组织范围服务密钥无法再被删除或更改其角色。现在尝试返回 409 错误，解释 LangSmith 管理数据平面的密钥。* 已弃用的 API 使用情况报告现在列出了调用已弃用端点的自定义应用程序，以及每个应用程序的名称和最后一个编辑者，并且横幅现在命名其 7 天窗口。
* 您的用户组模式现在显示每个成员的成员资格来源、其选项卡中的可见计数以及大型用户组的分页成员列表，并且成员、工作区和访问策略列表使用相同的表格布局。
* `langsmith` CLI 现在在通过管道或重定向其输出时默认打印 JSON，因此脚本和代理不再需要 `--format json`。在 1.0.0 之前，管道输出保持良好状态，并且 CLI 在 stderr 上发出警告；通过 `--format pretty` 或 `--format json` 显式选择。
* 代理身份验证现在为托管的 LangSmith GitHub 应用程序生成安装令牌，每个令牌都携带安装授予应用程序的所有权限。该连接上的会话需要 `github_user_credential_id` 指向用户的 `langsmith-github` 凭证，并且 Agent Auth 会使用 403 拒绝会话，除非 GitHub 显示安装到该用户的帐户。* 当您连接到 LangSmith MCP 服务器时，MCP 客户端现在会显示 LangSmith 图标。服务器还支持带有 `server/discover` 的 `2026-07-28` 协议版本，来自其他来源的浏览器客户端必须在您的 `CORS_ALLOWED_ORIGINS` 设置中列出。
* 组织秘密现在有自己的菜单项，具有单独的工作区秘密和浏览器秘密视图。使用限制分为组织、工作区、项目和用户视图，数据保留现在有自己的页面和菜单项。
* 现在，即使您当前的帐户无法访问应用程序所需的组织，您现在也可以在 OAuth 同意屏幕上选择 **切换帐户** 以注销并使用其他帐户登录。您的授权请求将被保留，以便您可以在登录后返回到应用程序。
* Insights 现在需要为每个 Vertex 模型绑定 Vertex AI 凭证。依赖于工作人员自己的 Google 身份的模型将被拒绝，并且自托管 ADC 端点必须是 googleapis.com。还涵盖通过 Google GenAI、Anthropic 和 LangChain 包装器使用 Vertex AI 的模型。* LangSmith 现在，当有需要时，Chat 会在其回复下方显示本机 Slack 图表或表格。随着时间的推移，趋势以图表的形式出现，要比较或查找的确切数字以表格的形式出现。
* 已禁用的代理环境现在会停止其代理：使用 `agent_disabled` 拒绝新的代理访问令牌，并且 LLM 网关、托管工具和工具网关使用 403 `agent_disabled` 拒绝其 API 密钥、访问令牌和队列调用。再次启用环境即可恢复访问。
* API 密钥现在显示在个人、服务和跟踪密钥的一个列表中。使用新的“类型”、“创建者”和“工作空间”过滤器来缩小列表范围，并且 CSV 导出包括显示的每个键。
* 成员资格选取器中的角色列表现在按显示名称的字母顺序排序，然后按创建时间排序。角色 API 现在接受可选的 `sort_by` 和 `sort_order` 参数，以便您可以选择角色列表的字段和方向。没有 `sort_by` 的请求按照与之前相同的顺序返回角色。
* 线性应用程序现在通过客户端凭据获取令牌，因此工作区管理员不再需要批准安装。代理身份验证会为您续订令牌，现有应用程序会保留它们已使用的审批流程。* **使用情况仪表板**现在在每个图表进入视图时独立加载它，因此缓慢或失败的图表不再阻碍其他图表。日期范围选择器（默认为过去六个月）设置图表和 CSV 导出的时间段，并且您选择的类别和日期保留在 URL 中。
* 使用 LangSmith MCP 服务器的代理现在可以使用 `report_feedback` 工具向 LangSmith 团队报告错误、缺失功能和可用性问题。仅发送消息和可选的`category`，并且不收集本地文件、环境变量或跟踪。
* 启用 `LLM_AUTH_PROXY_FORWARD_IDP_TOKEN` 后，在 **评估模式** 下从 **Playground** 运行的实验将不再接收您的 IdP 令牌。舰队特工仍然会收到它。
* 代理身份验证现在允许工作区拥有应用程序，因此您可以在工作区级别为每个提供商注册多个应用程序。每个应用程序的安装都会列出其提供商帐户 ID，您可以删除安装及其令牌。
* 代理服务器现在记录每个托管 MCP 工具调用的跟踪，以便您可以查看代理使用哪些工具以及原因。每个调用的可选原因都会被记录，并且来自一个会话组的调用会进入一个线程。* 您现在可以在一次请求中通过 SDK 列出工作区的资源标签键及其值。该调用仅需要工作空间：读取权限，并且您可以按资源类型过滤结果。 SDK 中还提供了对标签键和标签值的完整创建、读取、更新和删除支持。
* 自托管许可证和云计划或合同到期警告现在会在到期前两周显示在页面顶部横幅中，而不是仅显示在通知中。您的通知列表不再显示这些过期警告。

## 沙箱* 归属标题现在可在沙箱创建和编辑表单中使用。将公共 `X-` 标头（例如 `X-Agent-ID`）添加到代理处理的每个 HTTP(S) 请求中，以及特定于目标的凭据。文字值由 API 返回并发送到每个代理目的地，因此请避免使用敏感值。
* 沙盒命令日志和网络日志现在在每个工作区中都可用。打开沙箱以查看其命令历史记录及其网络活动，包括沙箱发送或接收的流量的网络视图。
* 现在，当您在 Python 和 JavaScript SDK 中创建沙箱时，您可以传递 `tag_value_ids`。范围为标签的云身份可以使用它，因为创建沙箱时标签是固定的。
* 现在，您可以使用 Go SDK 的 `client.Sandboxes.Snapshots.NewFromDockerfile` 方法和 `langsmith sandboxes snapshot build` 命令从本地 Dockerfile 构建沙箱快照。构建在临时沙箱中运行，并跳过 `.dockerignore` 排除的文件，因此不需要本地 Docker。
* 隧道连接器现在通过 `langsmith auth login` 的配置文件 OAuth 登录运行，因此 `langsmith tunnel connect` 不再需要 API 密钥。连接器在运行时刷新令牌，因此长时间运行的隧道在令牌过期后仍可继续工作。

＃＃ 引擎* 引擎现在从一个跟踪记录一个问题，该跟踪显示具体的、可操作的故障，并链接显示该故障的所有其他跟踪。董事会优先级引导引擎查找并限制严重性：董事会之外的发现被评为中或低，除非它是 PII 或秘密暴露、护栏旁路或破坏性操作，并且扫描状态会降低。
* 任务集和模拟运行现在通过 URL 检查对每个部署及其机密名称的访问，因此只有在可以更新每个部署时才可以启动运行。如果该检查无法完成，则运行将拒绝启动，并且运行程序仅启动您获得授权的部署。
* 托管 MCP 服务器现在使用 `query_run_stats` 返回项目中每次运行的总数、错误计数和延迟，并使用 `update_evaluator` 更新评估器，并使用 `update_issue` 更新引擎问题状态和优先级。它还使用 `list_engine_goals` 和 `get_engine_goal` 读取引擎目标。
* 代理可以到达任何公共主机的任务现在在启动时被拒绝。在`[environment]`中将`network_mode`设置为`allowlist`，并在`allowed_hosts`中列出任务需要的主机。* 模拟运行现在接受`context.agent_revision`，因此运行可以在精确的 40 个字符提交而不是默认分支的头部构建代理。固定运行每次都会检查自己的提交，即使线程已经有沙箱也是如此。运行还可以使用 `context.context_sources` 命名最多 10 个数据集来播种其任务。
* Engine 现在在其 GitLab 修复合并请求上监视 CI，就像监视 GitHub 修复拉取请求一样。当管道失败时，引擎会使用失败作业的名称、阶段、失败原因及其日志结尾来修改修复。
* 引擎设置现在以带有分组导航的居中模式打开，因此您可以在各个部分之间跳转，而无需滚动整个页面。代理概述显示可扩展的预览，滚动时，编辑、保存和取消固定在顶部。
* 引擎会重新检查合并的修复程序是否在运行的最后一天解决了其问题，因此未解决的修复程序不会再让问题悬而未决。当问题在修复合并后关闭并再次打开时，问题图表还会隐藏未保留的修复的修复标记。

## 追踪* 错误以 `ParentCommand`、`GraphDelegate`、`GraphBubbleUp` 或 `NodeInterrupt` 开头的运行现在在跟踪摄取中显示为 **中断** 而不是 **错误**。
* 您现在可以按自定义元数据键、标签和用户组对编码代理概述进行分组和过滤。在按用户组分组的成本和活动图表中，无用户组上的运行显示为 **未分类**。
* 音频附件现在在跟踪页面上的内联播放器中打开，具有播放、暂停、跳过、静音和速度控件。带有音频的轨迹还显示单轨迹树中根跨度下方的同一播放器，并且当您在树视图和瀑布视图之间切换时，播放位置会保留。
* Insights 配置和报告现在接受 v2 过滤器，因此您保存的 Insights 配置和报告可以使用与 Runs API 相同的过滤器语法。当您保存配置或创建报告时，引用组级字段（如 `run_count` 或 `thread_idle_seconds`）的过滤器将被拒绝。
* 在您第一次访问 Tracing 时，该页面现在会打开具有跟踪的最高环境，依次检查 Production、Staging、Development、Local。* 超出每个操作内存限制的查询现在返回 `422` 而不是 `429`，并指导在重试之前缩小时间范围或简化查询。其他资源限制错误仍然返回`429`。
* 完整树现在可用于启用分页的过滤跟踪树。它保留加载的页面，显示其真正父母下的匹配项，并为他们加载丢失的父母。当未加载中间运行时，跟踪树行还会显示“加载父级”操作。
* `get_coding_agent_report` MCP 工具现在报告编码代理的拉取请求、成本、线程，并在长达两周的时间内报告。它还返回合并率和每个合并拉取请求的成本，并且可以按 LangSmith 用户、Git 用户、存储库或工具对结果进行分组。
* 您可以将运行嵌套在父运行下，而无需通过将 `inherit_parent_tags_and_metadata=False` 传递到 `tracing_context` 将父级的标签和元数据复制到其上。该选项适用于块内创建的每个运行，包括子运行。默认情况下，复制保持开启状态，因此现有代码的行为相同。* 线程聚合统计信息现在接受 `stride` 参数，该参数以 `buckets` 中的时间序列形式返回统计信息，每个存储桶按升序排列一个条目，包括空存储桶。 `thread_feedback_stats` 字段现在在线程聚合统计响应中返回，因此具有该字段的项目会出现线程级反馈。
* OTLP 跟踪现在将通用跨度属性存储在运行元数据中的 `otel.span.` 前缀下，例如 `otel.span.http.route`，无需配置。自托管部署可以将 `OTEL_PASSTHROUGH_TO_METADATA_ENABLED` 设置为 `false` 以关闭此功能。

## 评估者* 轨迹规则现在接受跟踪和树过滤器，并且它们可以使用 V2 过滤器。您的轨迹规则可以选择具有与其他规则类型相同的跟踪和树过滤器表达式的运行。
* **langsmith 评估器规​​则列表** 现在接受 `--limit`/`-n`、`--cursor`、`--name-contains` 和 `--type project|dataset`，因此您可以分页浏览评估器规则并按名称或目标过滤它们。传递 `--cursor` 在 JSON 输出中返回 `rules` 和 `cursors.next`。
* 运行规则结果数据现在会在托管 AWS、GCP 和 Azure 部署以及使用 LangSmith 存储配置的 BYOC 和自托管部署上写入后 30 天自动删除。
* 创建带有回填的规则现在会在响应中返回 `backfill_id` 和 `backfill_status`，回填日志会列出每个单元，而不是仅列出前五个。 `schema` 字段现在被记录为 TypeSafe 和 OpenAI 决策评估者不接受，其架构来自他们的问题。

＃＃ 反馈* 反馈证据现在显示在线索和跟踪的 **消息** 视图中：选择反馈标签上的 **显示证据** 可逐步浏览证据指向的每条消息，并突出显示匹配的单词。
* 代理可以通过托管的 MCP 服务器查看注释队列项目。评论为项目的运行添加反馈并将项目标记为已完成。
* 现在仅针对强制反馈配置验证反馈，因此您未强制执行的反馈配置不再拒绝超出其范围的分数。您的反馈键还可以有第二个反馈配置，例如用于注释队列的反馈配置，除非该键已经具有强制配置。
* 注释队列现在在队列列表中具有**概述**按钮，因此您可以直接打开队列的概述页面。概述页面的后退箭头可将您返回到带有排序和过滤器的队列列表，或者返回审阅视图（如果您从那里打开它）。

## 网关* 即使代码对提供商 URL 进行硬编码或跳过 SDK，来自代理的模型调用也会到达LangSmith 网关。 OpenAI、Anthropic、Gemini、Vertex AI、Mistral、Groq、Fireworks 和 xAI 将其网关路由与您的工作区提供商密钥一起使用。 OpenRouter 和 Together 使用自定义提供程序路由，这需要一个具有该名称的自定义模型配置文件，其基本 URL 是提供程序的 OpenAI 兼容 URL。
* 您可以使用 `me` 作为套件 ID 来调用 MCP 端点，以列出和调用您可以使用的每个 MCP 服务器，包括工作区服务器、个人服务器和启用的内置服务器，而无需保存套件。保存的工具包还会在`GET /kits/{kit_id}/connections`报告每个服务器的连接状态，并且MCP应用程序UI现在通过工具包呈现。
* 车队代理政策现在适用于个人代理和通用代理，而不仅仅是共享代理。角色和用户组规则也适用于队列呼叫，因此“除 X 组之外的每个队列代理”不再阻止 X 组的成员。
* 网关后备路由现在默认避免处于冷却状态的模型。将 `GATEWAY_COOLDOWN_LEARN_ENABLED` 和 `GATEWAY_COOLDOWN_ENFORCE_ENABLED` 设置为 `false` 以关闭任一行为。* 当提供商 API 设置为响应时，保存的 Azure OpenAI 配置现在会调用响应 API，因此 Claude Code 可与较新的 Azure 模型配合使用，这些模型拒绝在聊天完成上进行推理工作的函数工具。网关还在 POST /azure/v1/embeddings 处提供嵌入服务，并且这些请求出现在带有令牌使用情况的跟踪中。
* Playground 现在可以针对带有 `X-LangSmith-Provider-Key` 标头的单个请求发送您自己的提供商 API 密钥。网关使用该密钥而不是OpenAI、Anthropic、Groq、xAI 和 DeepSeek 路由的工作区密钥。来自其他调用者的请求，或者在其他路由上使用此标头的请求，将返回 400 或 403 错误。
* 内置和个人 MCP 服务器的“在此工作区可用”开关现在可用于每个工作区，包括自托管部署。关闭服务器以阻止其工具调用，并在**工具** > **服务器**下查看其关闭状态和其他成员的个人服务器。* 非管理员成员和工作区管理员现在只能在 **工具** > **策略** 和代理策略 API 中看到组织范围的代理策略以及自己工作区的策略。组织管理员仍然可以看到每项策略。通过 ID 请求另一个工作区的策略会返回 `404`。
* Terraform 中的托管工具服务器现在接受 `logo_path` 属性，因此您可以从最大 1 MiB 和 2048 x 2048 像素的 PNG 或 JPEG 文件设置服务器徽标。更改文件会更新徽标，而无需更换服务器。

## 数据集和实验

* 您现在可以将`upload_runs`传递给`evaluate()`和`aevaluate()`来选择将哪些运行上传到LangSmith。通过一个可调用函数来决定每个示例，并且汇总分数仍然涵盖每次运行。
* LangSmith MCP 服务器现在使用 `page_size` 和 `cursor` 分页 `list_datasets`、`list_projects`、`list_experiments` 和 `list_prompt_commits`，以便代理可以列出每个结果。 `create_examples`可以使用`use_source_run_io`复制运行的输入和输出，并且当`order`是`desc`时，`get_thread_history`首先读取最新的长线程。

## 修复和改进> [手风琴] 显示所有修复
>
> * Vercel AI SDK LLM 步骤的跟踪现在显示第一个令牌的时间，这在之前是缺失的。
> * 使用 **GET /api/v1/runs/rules** 过滤运行规则现在会应用您提供的每个过滤器，因此您只能获得与所有 `dataset_id`、`session_id`、`name_contains`、`id` 和 `evaluator_id` 匹配的规则。
> * 保存的内存无法加载到当前 CPU 上的沙箱现在可以从磁盘启动而不是失败，因此在 Intel 主机上挂起的沙箱可以在 AMD 主机上干净地重新启动。
> * 打开 **使用 AI 网关** 时保存的 Databricks 模型配置现在可以在 Playground 和评估器中使用。请求到达 MLflow AI Gateway 路由，您保存的令牌用于身份验证。
> * 使用 `model` 字段保存的 Bedrock Converse 和 ChatBedrock 配置现在可以在 Playground 中打开，其模型和 ARN 完好无损。之前，模型被默认值覆盖。
> * 当代理拥有多个环境时，“警报”选项卡现在会显示来自每个环境的警报，而不是不显示任何内容。> * 对当前请求之外的运行的反馈现在适用于在没有 ClickHouse 的情况下从 SmithDB 读取的租户。反馈创建和多部分摄取首先在 SmithDB 中查找运行坐标，因此当 ClickHouse 关闭时它们不再失败或排队。
> * 当请求失败时，主页、入职和代理概述现在会显示带有 **重试** 按钮的错误状态，而不是误导性的空状态或永不停止的旋转器。
> * 您的首次 SAML 登录现在会立即显示您的组织和租户，因此您不再需要注销并重新登录即可查看您的组织访问权限。
> * LangSmith 在运行流消息时，`TypeError` 聊天不再崩溃，因此会通过多个工具调用进行完整渲染。
> * 当请求失败时，计费和跟踪使用限制页面现在会显示“无法加载”消息以及“重试”按钮，而不是“找不到组织”或“无限制”支出限制。
> * 一旦锁清除，在另一个请求正在写入的线程上创建运行现在就会成功，而不是因 500 错误而失败。如果线程在所有 3 次尝试中都保持锁定状态，您的请求将返回 503 错误，并且不会保存任何运行。> * 现在，当 X 因 invalid_request 错误而拒绝刷新令牌时，代理身份验证会要求您重新连接。您的 MCP 调用会返回带有 verify_url 的 428，而不是永久的 502。
> * 当您的订阅无法在某个区域中创建默认的 Standard_D2s_v6 时，您的 BYOC Azure 数据平面现在会使用另一个 2 vCPU、8 GiB VM 大小创建其 AKS 系统池。创建数据平面不再因有关 VM 大小的错误而失败。
> * 修复了使用 `SandboxUnavailableError: not ready after 30s` 恢复时挂起的沙箱。恢复的沙箱现在已完成启动。
> * 修复了导致 **Chat** 无法读取 GitHub 拉取请求事件问题的错误。这些问题现在会加载，并且它们的拉取请求链接和状态更新会正确显示。
> * AWS、Azure 和 GCP 代理的工作负载身份令牌现已成功创建。当未配置代理访问令牌时，对令牌端点的请求不再返回 404。
> * 跟踪消息视图不再因包含使用 LangChain 序列化输入运行的 ChatAnthropic 的跟踪而出现 500 错误而失败。现在会加载这些跟踪的消息。
> * BYOC 数据平面上的 `langgraphjs deploy --remote` 现在可以构建和部署，而不是在基础映像拉取时因 403 错误而失败。> * 在 AWS 和 GCP 上的 BYOC 数据平面上部署或节点整合期间，UI 请求不再因连接断开而失败。

**2026 年 11 月 9 日至 16 日**

## 亮点

* **可通过我的帐户搜索设置模式**：设置现在在您正在处理的页面上的模式中打开，因此您可以将您的位置保留在 LangSmith 中。侧边栏搜索框按名称查找设置并突出显示匹配项，**我的帐户**将您的个人资料、外观和连接的应用程序收集到一处。相关页面被分组，例如**权限**、**登录和配置**和**模型**，并且编辑器在嵌套对话框中打开，这些对话框保留您的草稿并在您关闭它们时返回焦点。 [Learn more](/langsmith/admin)。
* **LangSmith 免费计划上的聊天**：免费计划工作区现在可以使用 LangSmith 聊天（附带使用授权），并且自动显示在聊天中，无需存档卡片。使用栏显示您已使用了多少补助金，超过补助金后，它会显示超出上限的超额支出。超过补助金后，只有在计费管理员使用存档的卡点击“向我收取超额费用**”后，Chat 才会对超额费用收费，并且每个横幅都会告诉您下一步，包括重新加载后。 [Learn more](/langsmith/ask-engine)。* **大量跟踪在页面中加载**：具有数千次运行的跟踪现在可以快速打开，因为跟踪树在页面中加载，而不是一次全部加载。您仍然可以过滤大型跟踪，并在平面列表中显示匹配项，并为每个跟踪提供 **加载更多匹配** 控件。打开子运行的链接，该子运行以其完整的输入和输出运行，并且 Studio 显示完整的跟踪内容。 [Learn more](/langsmith/view-traces)。
* **团队现在是用户组**：团队现在在 LangSmith 中称为用户组，包括设置页面、权限、访问策略、LLM 网关和编码代理视图。新的`/api/v1/platform/orgs/current/user-groups`路由和`user-groups`权限（例如`workspaces:user-groups:read`）已可用，现有的`/teams`API路由目前仍然有效。您当前的组、成员、角色授予和策略将继续存在，无需任何更改。 [Learn more](/langsmith/teams)。* **将快照作为沙箱函数提供**：您可以将快照部署为在稳定 URL 上提供 HTTP 服务的沙箱函数。实例从快照开始，跨请求重用，在`min_instances`和`max_instances`之间扩展，空闲时暂停，并在`idle_timeout_seconds`之后停止。您可以通过部署早期快照进行回滚，将函数的访问权限设置为 public 或 token，并使用支持 `follow=true` 的 `GET /v2/sandboxes/functions/{name}/logs` 流式传输函数的 stdout 和 stderr。

## 追踪

* v2 会话 API 现在在 `POST /api/v2/sessions` 创建项目和实验，并在 `PATCH /api/v2/sessions/{session_id}` 更新它们。创建需要 `PROJECT`、`AGENT` 或 `EXPERIMENT` 的 `type`，并且两个端点都返回刷新的会话。
* 长跟踪和线程运行树现在在右边缘包含一个带有转弯边界和错误标记的小地图，因此您可以通过单击或拖动跳转到已加载树的任何部分。小地图仅涵盖已加载和扩展的运行。
* 现在，当您按 Enter 键、选择自动完成建议或单击过滤器编辑器时，过滤器栏就会应用您的过滤器，因此当您仍在键入时，运行不再重新加载。* 运行 `langsmith setup` 将 LangSmith 技能和 LangSmith MCP 服务器安装到计算机上的 Claude Code、Cursor 和 Codex 中，无需将 API 密钥写入任何代理配置。
* 您现在可以运行 `langsmith investigate` 来获取一份关于项目失败的基线报告，按步骤和错误进行分组并带有证据跟踪，并运行 `langsmith verify --since <fix time>` 来检查这些故障在修复后是否停止。
* 您现在可以使用 `langsmith profiles create <name> --keychain` 将 CLI 配置文件的 API 密钥存储在操作系统钥匙串中，因此该密钥不再以明文形式存储在 `config.json` 中。 Go SDK 读取钥匙串配置文件； Python、JavaScript 和 Java SDK 还没有。
* 当您的服务器和 Node.js 运行时支持时，JavaScript SDK 现在会使用 zstd 压缩排队运行，从而减少上传大小。 zstd 需要 Node.js 22.15 或更高版本，或者 23.8 或更高版本；否则 SDK 会回退到 gzip。
* 一旦部署准备就绪，每个工作区现在都可以使用 Online Insights，并且您的在线配置将保持最新，无需您执行任何操作。
* 编码代理概述现在会在您的顶线上显示合并时间、缓存速率和成本。分组图表在选定范围内每组绘制一个条形图，因此成本条形图加起来等于未分组的总数。* 用于列出、检索、创建和更新项目的 v1 会话端点现在的删除日期为 2027 年 7 月 1 日。您对这些端点的请求返回指向 v2 替换的 `Deprecation` 和 `Sunset` 标头，并且 SDK 弃用警告使用相同的日期。

## 沙箱

* 每个 Box 上的 **日志** 选项卡现在显示保留的命令历史记录，包括状态、传输、持续时间和退出代码，并且在 Box 停止时保持可读。您可以按状态、传输和时间范围过滤命令，并搜索命令文本和捕获的输出。同一选项卡还显示入站和出站网络活动，包括阻止的请求、连接失败和上游错误。
* 沙箱访问委托现在需要明确的权限列表。 `INHERIT` 模式已删除，因此 `--delegate-access` 从 CLI 中消失，`--delegate-permission` 是唯一的委托方式。创建将 `mode` 设置为 `EXPLICIT` 以外的任何值或使用空 `permissions` 列表的请求，现在返回 422。* 现在，您可以附加文字归属规则或回调，为沙箱通过代理发送的每个 HTTP(S) 请求提供元数据标头，以便下游服务可以识别沙箱的流量。归因标头被发送到目的地，并且可以回显到沙箱代码，因此切勿在其中放置秘密或个人数据。归因不是出口强制保证：直接 IP 和非标准端口流量、非 HTTP 流量以及现有隧道不被覆盖，并且现有隧道必须重新连接。
* 标头规则现在可以使用新的 `match_scheme` 和 `match_port` 字段将凭证限制为精确的方案和端口。将 `match_scheme` 设置为 `https` 并将 `match_port` 设置为服务端口，您的沙箱将仅将标头发送到该源，而不会发送到纯 HTTP 或同一主机上的其他端口。
* 使用 **match_paths** 的标头注入和重写规则现在仅适用于规范请求路径。带有点段、空段、反斜杠或编码斜杠的请求不再接收规则的凭据。* 沙箱现在可以从来宾内部报告它们正忙，因此长时间运行的进程可以防止其沙箱因空闲而停止，并且响应返回空闲 TTL，以便进程知道报告的频率。
* Go SDK 的沙箱命令 start 现在接受 `CommandID` 参数。从 ID 开始，沙箱已经重新附加到该命令，而不是再次运行它，因此重试开始运行该命令一次。
* 新的 AWS 数据平面在启动时会关闭沙箱，因此沙箱主机池将保持暂停状态，直到您启用它。要启用沙箱，请在创建数据平面模式中打开 **Sandboxes**，或在通过 API 创建数据平面时将 `is_sandboxes_enabled` 设置为 `true`。
* 私有 AWS 数据平面可以将沙盒服务 URL 排除在公共 DNS 之外。将 `ingress.privateSandboxDns` 设置为 `true`，沙盒通配符记录将发布在附加到您的数据平面 VPC 和其他 VPC 关联的私有 Route53 区域中。使用 `customerManagedDns`，记录会进入您自己的 DNS 中。新数据平面默认启用此功能，现有数据平面也可以将其启用。

＃＃ 行政* 已弃用的 API 使用情况报告现在显示哪些 SDK 版本和直接 API 密钥调用到达每个已弃用的端点，以便您可以了解谁仍需要迁移。
* 您现在可以通过关键字搜索LangSmith API，读取任何操作的参数，并从托管的 MCP 服务器调用只读操作。写入和破坏性操作已列出，但尚无法调用。
* LangSmith MCP 服务器添加了搜索线程和跟踪、解析自然语言 AI ​​搜索以及获取线程和跟踪统计信息和消息的工具。通过 `ai_search` 进行语义搜索可在 `query_runs`、`query_traces` 和 `query_threads` 上进行。
* 您现在可以创建数据集，使用 `create_examples` 添加示例，并在托管 MCP 服务器中使用 `update_examples` 更新每次调用最多 100 个示例。 `run_experiment`工具被移除；使用 SDK 的 `evaluate()` 函数进行实验。
* 您现在可以使用托管的 LangSmith MCP 服务器来列出、读取、创建、更新和删除代理。删除是永久性的且无法撤消。
* 位于 `/mcp` 的 MCP 服务器现在接受已登录的 LangSmith Web 应用程序登录以及 API 密钥和 OAuth 令牌。工具调用以该用户身份运行，并且该用户不属于的 `workspace_id` 将被拒绝。* 服务帐户现在可以创建、读取和撤销其管理的工作区的跟踪密钥。跟踪服务帐户创建的密钥显示没有人类创建者，并且当您读取其元数据时，永远不会返回密钥的秘密。
* 您现在可以使用 `langsmith_tracing_key` Terraform 资源管理跟踪密钥，该资源会为您列出的工作区创建一个固定范围、仅限摄取的密钥。更改描述、工作空间或过期时间会替换密钥，并且一次性密钥存储在 Terraform 状态中。
* 组织管理员现在可以为其组织设置默认的每月跟踪限制，新的工作区将从该限制开始。使用**应用于现有工作区**来更新没有自身限制的工作区。
* 新 Plus 订阅者现在可以选择 2026 年 11 月 Plus 计划，其中包括截至 12 月 31 日每月最多 1,000 个 LSU 的免费引擎使用量。现有 Plus 计划无法切换到该计划。
* 工作区管理员现在可以从 Python、JavaScript、Go 和 Java SDK 列出、创建或更新以及删除工作区机密。该列表仅返回密钥，并且 `include_configs` 添加每个密钥允许的主机。在更新插入时省略 `value` 会保留当前值，并且删除丢失的键会成功。* 组织管理员现在可以在 **设置** > **安全联系人** 中设置多个安全联系人，每个组织最多 10 个电子邮件地址，并且自托管部署会将这些联系人报告给 LangChain，以便安全通知到达每个地址。
* 在区域 Slack 应用程序启动之前连接 Slack 应用程序的工作空间现在可以移至新应用程序：**组织设置** > **集成** 为每个工作区显示一个 **可用更新** 徽章和一个 **重新安装** 按钮，重新安装后，LangSmith 要求私人频道`/invite` 新机器人。
* 代理访问令牌铸币现在作为 `mint_agent_access_token` 条目显示在您组织的审核日志中，因此您可以查看哪些代理收到令牌以及何时收到令牌。通过该操作过滤`GET /api/v1/audit-logs`以找到它们。
* 访问策略中的根运行元数据条件现已普遍可用。启用 ABAC 的组织可以编写策略，在 SaaS、自托管和 BYOC 部署上按根运行元数据过滤跟踪。* 访问策略现在在“设置”中有自己的页面，与“角色”分开，并且在行滚动时选项卡工具栏保持在原位。资源标签在具有紧凑资源徽章的可搜索表中按键分组，标签模式通过可搜索复选框面板列出资源类型。
* Terraform 提供程序现在管理托管工具服务器、配置文件、配置文件凭据和套件，并且 OAuth 连接接受 `grant_type = "client_credentials"`，因此 LangSmith 无需浏览器步骤即可从客户端 ID 和密钥获取令牌。现在，更改 OAuth 连接的提供程序设置会将其更新到位，因此现有的用户授权保持不变。
* 身份验证代理目标白名单现在拒绝格式错误的条目，例如具有方案、端口或路径的条目，而不是允许所有主机。当您将无效条目保存在 **设置** 中时，它们会返回 400 错误，并且通配符模式现在会显示一条警告，表明匹配的主机可能会收到 IdP 令牌。
* 创建和重命名工作区调用现在会返回完整的工作区，包括您在其中的角色和权限，因此响应与工作区上的 GET 返回的内容相匹配。工作区路由上的请求验证错误现在会返回状态为 422 的问题详细信息。* 您现在可以使用 `GET /api/v1/model-price-map/{id}` 按 ID 读取单个型号价格，包括 LangSmith 默认条目和工作区使用的组织条目。
* 空白的自定义应用程序启动器现在包括`src/blocks`中经过测试的构建块：具有加载、空和错误状态的分页查询、运行和线程查看器以及从其队列项的固定反馈配置中键入每个答案的标题反馈表单。

## 提示和游乐场

* LangSmith Slack 中的聊天现在会读取您在其中提到的线程，因此后续问题将基于所发布的内容。当问题未命名代理或项目时，它会在读取任何数据之前询问是哪一个，并在创建数据集之前向您发送一条私人确认消息。
* 聊天现在位于右上角标题中，并且浮动的 LangSmith 聊天气泡消失了。选择“聊天”以打开面板并聚焦作曲家。
* LangSmith Chat，包括 Slack 和 UI 中的 `@LangSmith`，现在运行 Claude Sonnet 5.5，思考和努力设置为 `xhigh`。您的聊天无需更改任何配置即可获得更深入的推理。* Prompt Hub 存储库和提交现在可在 Python 和 TypeScript SDK 中使用，因此您无需 CLI 即可创建、检索和列出它们。使用 `client.repos` 和 `client.commits` 管理 Prompt Hub 存储库、目录和提交。
* 提交`manifest_sha`字段现在记录为base64编码的字符串，与API返回的内容匹配。现在创建提交需要一个 `manifest` 字段，如果缺少该字段，API 就会拒绝该字段。

## 反馈

* 您现在可以使用 `langsmith feedback create` 和 `langsmith feedback list` 创建并列出来自 CLI 的反馈，以便代理可以对运行、项目和线程进行评分并读取现有反馈。多值过滤器（例如 `--run` 和 `--key`）采用 YAML 列表，例如 `--run '[id1, id2]'`。
* 您现在可以将 `include_rubric_keys=true` 传递到注释队列列表端点，以按标题顺序获取每个队列的标题反馈键，而无需断言项。没有符合条件的标题项的队列将返回空数组。
* 现在可以在 `/feedback` 和 `/api/v1/feedback` 创建和列出反馈（带或不带尾部斜杠），并通过这些路径创建的反馈在审核日志中显示为 `create_feedback`。

## 评估者* 用于列出运行规则的 V1 端点 `GET /api/v1/runs/rules` 已弃用，并于 2027 年 4 月 1 日停止工作。使用 `GET /api/v2/runs/rules`，它返回光标分页结果，并且在具有许多规则的工作区上速度更快。
* 创建或编辑在线评估器现在只需单击一下即可保存。 **保存评估器？** 成本提醒不再出现，包括当您仅重命名评估器时。

## 部署

* 您现在可以在代理选择器、全局搜索和代理表中按名称或 ID 搜索代理。搜索会忽略大小写、连字符和空格，因此 `open swe`、`open-swe` 和 `openswe` 返回相同的代理。
* 您可以按所有者过滤代理列表，从 **所有者** 过滤器中选择一名或多名成员。每个过滤器芯片都会显示选定的所有者，成员选择器会按姓名或电子邮件进行搜索。
* `langgraph dev` 现在默认在带有 SQLite 的 Go 核心上运行，并将您的数据保存到 `.langgraph_api/core.sqlite`。设置 `FF_INMEM_CORE=false` 以保留 Python 运行时。* 运行连接和线程流现在默认读取存储的事件，因此可以从最后一个事件 ID 或检查点重新连接运行，无论它是否是使用 `stream_resumable` 创建的。每个流事件都会被存储，并且服务器会相互传送实时事件，因此任何服务器上的读者都可以看到来自所有服务器的事件。
* 生命周期模式下的线程流现在也发送中断事件，因此监视线程的客户端可以了解哪个中断了另一个客户端的应答。使用 `Last-Event-ID` 恢复的线程流会重播使用 `stream_resumable` 创建的运行。
* 线程搜索和计数现在接受 `created_after`、`created_before`、`state_updated_after` 和 `state_updated_before` 过滤器，因此您可以根据线程创建时间或状态上次更改时间来查找线程。通过 ISO 8601 时间戳，其中没有时区的时间戳被视为 UTC。* 带有 `A2A-Version: 1.0` 标头的 A2A 端点请求现在接收 v1.0 响应形状：JSON-RPC 结果和流事件省略 `kind`，使用 `statusUpdate` 和 `artifactUpdate` 包装器，发出以 `Z` 结尾的 UTC 时间戳，并使用 `url` 或 编码文件部分`raw`、`mediaType`、`filename`。在此模式下，服务器生成的工具结果现在显示在`toolResults`下。没有标头或带有`0.3`的请求，保留现有的响应格式，不受支持的版本返回错误`-32009`。
* JS 图形工厂现在在 Python 代理服务器上接收第二个 `runtime` 参数，与 JS 代理服务器匹配。该参数包括 `accessContext` 和 `executionRuntime`，因此读取它的工厂在部署时不再中断。接受一个参数的工厂不受影响。
* 长时间运行的 MCP 工具调用现在通过具有空闲超时的代理保持连接。 `/mcp` 端点将 keepalive ping 发送到发送 `Accept: text/event-stream` 的客户端。如果客户端在调用期间断开连接，则调用的运行将被取消，并且其线程将被删除。* 每次部署的 Redis 现在将内存限制为其容器限制的 75%，并在内存满时拒绝新的写入，而不是逐出键。读取、PING、DEL 和 EXPIRE 继续工作，Redis pod 不再被 OOM 杀死并重新启动为空。当操作员第一次协调它时，每个每个部署的 Redis 都会重新启动一次，为空。
* 按优先级队列指标现在仅对可以启动的运行进行计数，每个线程一个没有任何运行的运行，因此在正在运行的运行后面等待的运行不再增加计数或等待时间。该系列已重命名为`lg_api_num_startable_runs`和`lg_api_startable_runs_wait_time_{max,med}`，`/metrics?format=json`中的`queue.by_priority`键也更改为匹配。
* 您的服务器现在等待挂起的迁移完成，然后才开始服务请求，因此它不再针对旧架构运行。在繁忙的部署中，使用`CREATE INDEX CONCURRENTLY`构建的索引迁移不会再在一秒钟后失败。设置`STARTUP_TIMEOUT_SECONDS`（默认270）绑定启动；短于 270 秒的启动探测需要较小的值。
* 部署指标现在使用 `summary=true` 返回紧凑的统计信息，包括每个系列的最新值、最小值、最大值和平均值。省略的`start_time`现在默认为结束时间前一小时，并且托管的MCP服务器公开了只读的`get_deployment_metrics`工具。* 修订和部署日志端点上的日志读取现在限制为每个请求五个云日志页面，因此具有稀疏过滤器的单个请求不再扫描许多空页面。达到上限的请求会返回下一个偏移量，因此您可以按照它进一步阅读。
* 部署秘密值现在在项目和部署读取中被屏蔽为 `***`，供无法更新部署的调用者使用。将 `***` 作为秘密值发送回来的写入现在会返回 400 来命名受影响的变量，因此屏蔽读取无法再覆盖存储的秘密。
* 部署设置现在包括工作负载身份部分，用于设置从代理部署到 AWS、Azure 或 Google Cloud 的无密钥访问。它显示了云的信任配置和环境变量，并预先填充了此部署的代理主题。
* Terraform `langsmith_deployment` 现在可以通过新的 `agent` 参数定位代理和环境。现有的基于名称的部署将继续工作，并且添加匹配的代理目标可以保留它们。* 现在，您可以在创建部署时通过设置 `source_config.k8s_namespace` 将 BYOC 部署部署到允许的 Kubernetes 命名空间中。您的数据平面管理员允许每个工作区使用命名空间，并且命名空间在创建后无法更改。
* 支持扩展到零的 BYOC 数据平面现在为图像和 GitHub 存储库提供无服务器部署。您可以在创建无服务器部署时将缩减期限设置为 1 小时、1 天或 1 周，并稍后在 **设置** > **扩展** 下进行更改。
* BYOC 数据平面现在可以运行专用部署：通过 v2 API 创建一个，并将 `deployment_type` 设置为 `prod`，并从 `DEDICATED_S` 层开始。您可以使用 `PATCH` 或 `/resource-tiers` 端点更改专用部署的层。
* BYOC 数据平面现在接受基于 AWS、Azure 和 GCP 构建的 `langgraph deploy`。本地构建 (`internal_docker`) 可在 AWS 和 Azure 上使用，GCP 数据平面仅采用远程构建 (`internal_source`)，因此请在那里使用 `langgraph deploy --remote`。
* BYOC 数据平面的部署日志和指标现在从您自己的云帐户中读取：修订日志、日志搜索、构建日志以及部署 CPU 和内存图表适用于设置部署可观察性的 AWS、Azure 和 GCP 数据平面。* Azure 和 GCP BYOC 部署现在仅接受 TLS 1.2 或更高版本的传入 HTTPS 连接，因此仅支持 TLS 1.0 或 1.1 的客户端无法连接。 Azure PostgreSQL 服务器现在需要 TLS 1.2 或更高版本以及安全连接，并且 Azure 将对 `require_secure_transport` 和 `ssl_min_protocol_version` 的手动更改恢复为这些值。
* Azure BYOC 集群现在加密主机上的节点磁盘，包括临时和临时操作系统磁盘。您的订阅必须首先注册`Microsoft.Compute/EncryptionAtHost`功能。
* 您现在可以使用自己的 KMS 密钥加密新的 AWS 数据平面：在创建数据平面时为所有服务设置单个密钥或为每个服务设置单独的密钥（S3、EBS、EKS 密钥、RDS 和 ElastiCache）。您未列出的服务将保留 AWS 托管的加密。密钥必须位于数据平面区域中，并且创建表单的 **加密密钥** 部分现在接受这些密钥。
* Playground 和 LLM 网关现在可以在 BYOC AWS 数据平面上承担您的客户 Bedrock IAM 角色。用 `LangSmithBedrock=true` 标记每个角色并设置外部 ID 来使用它。* 您现在可以限制对 AWS 数据平面负载均衡器的入站访问。在 API 中或在数据平面设置中的 **设置** > **入口** 下设置允许的源 CIDR。内部负载均衡器始终保留来自数据平面 VPC CIDR 的访问。
* Azure 数据平面现在可以使用您自己创建的身份。创建 Azure 数据平面时，将 `byoiam.is_enabled` 设置为 `true`，并且 LangSmith 使用订阅中的 `langsmith-<name>-identity` 身份和角色分配，而不是创建自己的身份和角色分配。
* 现在，当您删除数据平面时，GCP 数据平面会删除 LangSmith 数据库 StatefulSets 和 SmithDB 缓存留下的 PersistentVolume 磁盘，因此项目中不会保留 `pd-balanced` 磁盘。
* GCP 数据平面现在在拆除时保留其 Cloud Storage 存储桶和 Postgres 备份。
* GCP 数据平面现在像 AWS 一样在自己的 Cloud SQL 实例上运行 SmithDB 的元存储。您的数据平面的预配置程序不再需要 Cloud SQL 数据库权限。* GCP 上 BYOC 数据平面的 Postgres 现在在 Postgres 18 上运行，缩放至零单元保留在 Postgres 17 上。在现有的 GCP 数据平面上，从 17 升级到 18 会就地进行，并使 Postgres 实例在运行时脱机，因此请计划好停机时间。
* 当对等 VPC 导入默认路由或没有路由时，GCP BYOC 数据平面现在会将 Google API 流量保留在 Google 网络上，因此工作负载身份、图像拉取和日志记录不再因客户中心防火墙后面的`x509: certificate signed by unknown authority`而失败。
* 现在，当您设置 BYOC 部署时，您可以在 Northamerica-northeast1（蒙特利尔）创建 GCP 数据平面。
* 新的 AWS 数据平面现在默认请求更少的 CPU 和内存，因此空闲服务可缩减至最小副本数并适合更少的节点。
* 新的 AWS BYOC 数据平面现在重新打包未充分利用的有状态节点，因此降低 ClickHouse 和 ZooKeeper 资源请求会缩小它们运行的​​节点。现有数据平面将保留其当前设置，直到更新为止，并且单副本 ClickHouse 和 ZooKeeper 在其节点合并时重新启动。* AWS BYOC 数据平面现在可以通过在数据平面配置中设置 `smithdbSqlEnabled` 来选择对启用了 SmithDB 读取的工作区进行 SQL 查询。选择加入需要支持 SQL 的后端和 SmithDB 映像，并且现有的查询授权仍然适用。
* AWS 数据平面现在可以扩展 SmithDB 查询、摄取和压缩工作组件。在数据平面配置中为`smithdb`下的每个组件设置`replicas`、`resources`和`autoscaling`，省略的值保留默认值。
* 统计查询现在可以通过 KEDA 在内存压力和 CPU 上进行扩展。将 `statsQuery.autoscaling.autoscalingType` 设置为 `keda` 并使用 `statsQuery.autoscaling.keda.targetMemoryRatio` 调整目标，默认为 `0.65`。
* BYOC 数据平面现在在 `byoc_k8s_oom_kills_total` 中对每个工作负载的每个容器 OOM 终止计数一次，因此重复终止会不断增加计数，而不是停留在 1。`byoc_k8s_oom_kills` 仪表已被替换，因此读取旧名称的仪表板和监视器必须切换到 `byoc_k8s_oom_kills_total`。

## 数据集和实验

* 现在，当您滚动时，数据集示例会自动加载，一次加载 50 个，因此您不再需要单击“加载更多”或翻阅结果。现在，示例总数显示在“+ 示例”按钮旁边，并且滚动时列标题保持可见。

## 网关* 组织管理员和计费读者现在可以查询组织中所有工作区的 LLM Gateway 使用情况。结果按用户、API 密钥、模型、模型提供商或工作区进行分组，并按总成本排名。
* Claude Code 和其他 Claude 构建的客户端现在可以退回到聊天完成模型，因为固定思维预算被映射到 Reasoning_effort，并且预先声明了延迟工具，每个更改都报告为有损警告。
* 您现在可以通过 Gemini 直通发送 `POST /gemini/v1beta/decisions` 请求，网关将返回上游响应和状态代码不变，并通过您的工作空间 `GOOGLE_API_KEY` 进行身份验证。这些请求不会被跟踪或计入令牌使用情况，并且提示策略和防护编辑不适用于它们。
* 您现在可以在没有 API 密钥的情况下从网关主页运行请求。运行使用您的登录会话，复制代码显示如何设置 `LANGSMITH_API_KEY` 以在其他地方运行它。* Azure OpenAI 配置现在出现在网关的后备链选择器和配置列表中，因此您可以选择它们作为后备目标。网关编辑器显示 Azure 的部署名称和终结点字段，以及用于自定义命名部署的可选 **模型** 字段。
* `GET /v1/models` 现在仅列出未启用 LLM 网关的组织的 LangChain 模型，而不是列出返回错误的提供商模型。
* 当跟踪内容捕获关闭时，失败的运行不再在其错误字段中显示提供程序错误文本。这些运行仍然显示为错误，没有提供者的消息。
* 工具网关现在可在数据平面运行 LangSmith v18 或更高版本的 BYOC 工作区中使用，并且 **工具** 页面显示在这些工作区的侧栏中。旧数据平面上的工作区隐藏**工具**页面。
* 工作区工具策略现在可以将 `FleetAgent`、`Role` 和 `Team` 命名为 `principals`，因此您可以禁止或要求批准共享或企业队列代理、具有角色的每个人或团队成员对工具调用。队列代理策略仅可通过策略 API 获取，不适用于个人队列代理。* MCP 请求的 URL 引出现在命名它们所需的连接。每一个都在`com.langchain.langsmith/credential`下的`_meta`中包含`slug`、`kind`、`display_name`和`auth_id`，因此您的客户端可以对同一连接的提示进行分组，并轮询`auth_id`以查看用户何时完成连接。
* 现在，您可以在注册秘密 MCP 服务器时存储工作区 API 密钥。在 `POST /v1/managed-tools/servers` 上发送`credential`，并将 `owner_type` 设置为 `workspace`，服务器的每个调用者都使用该密钥。需要`workspaces:credentials:manage`。
* 托管工具现在拒绝 MCP 路由上的 JSON-RPC 批量请求，并出现 400 `jsonrpc_batch_unsupported` 错误，因此每个请求发送一条 JSON-RPC 消息。批次以前绕过工具拒绝和批准策略，现在在到达上游服务器之前返回错误。
* 客户端凭据 OAuth 连接现在适用于 MCP 服务器。连接使用客户端凭据授予配置文件、代理身份或工作区凭据的 OAuth 应用程序，并且无需打开浏览器窗口即可存储连接。需要应用程序令牌的工具作为应用程序自己的身份运行，并且用户无法以自己的身份连接客户端凭据服务器。* 代理身份验证现在包括 Arcade 作为 LangSmith 管理的 OAuth 应用程序，因此您可以通过 `langsmith-arcade` 提供商将 Arcade 帐户连接到您的代理，而无需创建自己的 OAuth 应用程序。

## 引擎

* 任务集现在运行等待工作区沙箱配额中的空间，而不是在配额已满时失败。试用沙箱最多需要等待 10 分钟才能获得空闲插槽，运行沙箱最多需要等待 30 分钟才能获得运行者沙箱。
* 现在，您可以在创建部署时选择一个**图表**，将模拟限制为来自部署的一张图表的跟踪，这样代理就只能从该图表的跟踪中学习。
* 模拟发布第一组任务后，任务现在会自动启动运行，上限为模拟的试用支出限制，并且运行将显示在任务集的运行列表中，无需手动启动。稍后在同一线程中发布不会开始另一次运行。

## 修复和改进> [手风琴] 显示所有修复
>
> * 现在，当运行列表无法返回所选运行时，会加载运行详细信息页面，而不是无限期地显示加载框架。
> * 现在，摄取后升级的跟踪附件会在其短暂副本过期后下载，而不是返回 404 错误。
> * 现在可以使用 JavaScript SDK 发送的纪元号 `start_time` 创建反馈，而之前它会因 `400 Invalid feedback request` 错误而失败。
> * SSO 设置页面现在会在另一个页面已加载您组织的角色后打开时保留您保存的 **默认工作区角色**。在此修复之前，角色显示为“选择角色...”，并且保存其他 SSO 更改失败并显示“需要默认角色”，直到管理员重新选择它为止。这适用于 OIDC SSO 表单和使用角色选择的邀请流程。
> * ACE 评估器上的分组代码规则现在失败，并在规则日志中显示明显错误，而不是重试每个窗口，直到规则报告达到最大尝试次数。该错误说明此代码评估器无法评估线程或轨迹，并且您可以打开评估器的高级功能并将其保存以修复规则。> * 现在，即使您已经位于“监控”页面上，单击“入门”核对表中的“添加警报”也会打开创建警报窗格，并选择您的代理项目，并且每次关闭该窗格后再次单击该窗格时，该窗格都会重新打开。
> * 修复了打开实验 **列** 窗格然后使用浏览器后退导航离开后，**聊天** 在后续页面中保持隐藏状态的问题。现在，当您离开窗格时，**聊天**会返回。
> * 聊天在组织设置页面和您无法访问的工作区路线上隐藏，因此它不再使用永远不会加载的模型选择器打开。
> * 使用限制、保留设置和计划卡现在显示您的计划计费的跟踪费率，因此这些屏幕上的费率与您的发票相符。以前，这些屏幕显示的硬编码费率可能与计费不同。
> * 当 Slack 工作区断开 LangSmith 应用程序的连接时，Slack 通道选择器现在会显示带有 422 响应的重新连接消息，而不是服务器错误。
> * 见解运行在完成之前不再丢失线程。 Insights 线程现在会停留 2 小时，因此仍在等待输入的运行不会被删除。> * 对 Anthropic 模型的见解请求现在可以正常工作，而不是因 400 错误而失败。默认的 Claude 模型不再发送 `temperature` 值，Anthropic API 拒绝了该值。
> * 存档注释队列项目现在会在 **completed_by** 中列出完成它们的审阅者，因此您可以看到完成项目的每个审阅者。
> * 当线程等待中断时从检查点分叉运行现在从该检查点开始新的运行，而不是在多个中断挂起时应答中断或被拒绝。
> * 修复了当运行时上下文包含嵌套 Pydantic 模型时 gRPC 检查点写入失败并出现 `TypeError: Type is not JSON serializable` 的问题。使用嵌套 Pydantic 上下文进行检查点写入现在成功。
> * 当另一个请求短暂持有同一线程上的锁时，线程更新不再失败并出现 500 错误。现在，您对线程的 PATCH 在返回错误之前会自动重试一小段时间。
> * 存储读取大于 4 MiB 的项目（包括 `asearch` 页），不再因 `RESOURCE_EXHAUSTED: Received message larger than max` 失败。> * 在数据库连接上停止的检查点写入现在会在 `CHECKPOINT_BATCH_TIMEOUT`（默认 2m）之后失败，而不是阻塞副本上的每个后续写入。当先前的尝试已提交时，重试的检查点写入也会成功。
> * 保存的 Azure OpenAI 模型配置现在可以再次在 `custom/<config>` 上使用。之前的请求在到达您的资源之前因“DNS 解析失败”SSRF 错误而失败，现在已完成。
> * 当请求来自 Claude Code 时，Azure 部署不再因 `reasoning_effort` 的 400 错误而失败。现在，对已保存的 Azure 配置的请求会删除 `reasoning_effort`、`reasoning` 以及不提供 o 系列或 `gpt-5` 型号的部署的详细信息。将配置的 `model` 设置为部署所服务的 OpenAI 模型以保留这些控件。

**2026 年 11 月 2 日至 9 日**

## 亮点* **编码代理跟踪 GitHub 拉取请求结果**：编码代理现在显示 GitHub 拉取请求结果以及代理概述上的支出。您可以在创建代理时或从代理操作菜单中将代理的类型设置为编码，然后从概述标题中打开 GitHub 连接对话框以连接 GitHub 帐户、添加另一个帐户、选择存储库访问权限或重复使用已链接到工作区中另一个代理的安装。使用情况直接显示在概览上，并显示**尚无痕迹**状态，直到最近 30 天内生产有痕迹为止。 [Learn more](/langsmith/coding-agent-metadata-contract)。
* **具有连续分析功能的在线见解**：见解现在可以连续分析您的跟踪并保持其类别最新，因此您不再需要等待预定的批量报告。提出问题来创建见解，在运行之前使用 **配置** 调整其设置，然后查看顶级类别、7、14 或 30 天范围内的类别趋势，以及包含子类别、反馈、延迟和成本指标的可扩展细分。新的见解每周对大约 1,000 条跟踪进行采样，并且返回数组的分类现在可以正确保存。 [Learn more](/langsmith/insights)。* **追踪项目的完整人工智能搜索**：您可以在追踪项目中用简单的语言描述您想要查找的内容，人工智能搜索将其转化为结构化过滤器、语义过滤器和时间限制。它选择是否搜索运行、跟踪或线程，将结果应用到您的视图，并显示应用的过滤器。当请求不明确时，AI 搜索会在 **您是指吗？** 下提供两种或三种解释，以便您可以选择一种解释而无需运行另一次搜索。 [Learn more](/langsmith/filter-traces-in-application)。
* **带有公关支出的编码代理使用情况仪表板**：“编码代理使用情况”选项卡现在针对每个结果、用户和模型都有一张卡片。每张卡都可以进行分组，一张 **按对话长度计算的成本** 卡和一张 **按成本计算的热门 PR** 卡列出了您最昂贵的拉取请求以及 GitHub 的链接。您可以使用共享日期范围选择器选择时间范围，该选择器接受预设、输入的持续时间和特定日期。拉取请求支出归因于生成它的提交和分支，因此您可以看到每个编码代理更改的成本。 [Learn more](/langsmith/coding-agent-metadata-contract)。* **具有调用批准的作用域工具策略**：工具策略现在允许您阻止工具调用或要求调用者首先批准它们，并且当两者匹配同一调用时，阻止策略获胜。您可以将每项策略的范围限定为每个工作区、一个工作区或特定的代理环境，并且还会根据该代理的策略检查使用代理的 API 密钥进行的调用。工作区管理员可以从“策略”选项卡创建、编辑和删除自己工作区的策略，而组织管理员则管理所有策略。
* **网关请求显示为一个跟踪**：每个 LLM 网关请求现在显示为单个跟踪，每次尝试运行一次，因此回退到另一个模型的请求会在一个位置显示两次尝试，而不是两个单独的跟踪。运行记录每次尝试的结果、提供程序、模型和上游状态，并在任何提供程序调用仍获得跟踪之前拒绝请求。拒绝或限制请求的策略检查和修改或阻止内容的数据策略扫描在尝试下显示为它们自己的运行。 [Learn more](/langsmith/llm-gateway-traces)。

## 追踪* 您的工作区现在对持久字节、摄取运行的完整大小（包括大字段和附件）有每小时限制。一旦工作区超过其 `max_hourly_persisted_bytes` 值（默认为 100 GB），摄取就会被拒绝。
* OTEL Ingest 现在强制执行每个项目的每月跟踪限制。包含超出其限制的项目的跨度的请求会收到 429 响应，而来自同一工作区中其他项目的跨度将继续被接受。
* 会话端点现在包括 `GET /api/v2/sessions`，它列出了带有光标分页的项目和针对 `PROJECT`、`AGENT` 和 `EXPERIMENT` 的 `type` 过滤器，以及 `GET /api/v2/sessions/{session_id}`，它返回一个带有 RFC 7807 错误响应的项目​​。 Python 和 TypeScript SDK 现在包括 `sessions.delete` 和 `sessions.retrieve`。
* `POST /v1/trajectories/query` 现在返回对话键、消息键、消息类型、点序、锚点 ID、代理类型、插入时间以及您在 `message_select` 中选择的消息的可用工具。将 `Accept: text/event-stream` 作为 JSON 补丁事件发送到来自 `POST /v1/trajectories/query` 或 `GET /v1/trajectory/{scope_id}/stats` 的流结果，统计响应现在包含一个 `tools` 列表，其中包含每个工具的调用计数和延迟。* 每个打印 JSON 的 LangSmith CLI 命令现在都接受 `--jq` 以使用 jq 表达式过滤输出，因此您可以在不安装 `jq` 的情况下修剪结果。字符串、数字和布尔值直接打印，对象和数组则打印为紧凑的 JSON。
* 您现在可以使用 `--cursor` 翻阅 `langsmith runs list`、`traces list`、`prompt list`、`prompt commits` 和 `hub list`，因此您不再需要猜测偏移量。在第一次调用时传递 `--cursor ""` 以在 JSON 输出中获取 `cursors.next`，然后将该值传回以在最后一项之后立即恢复。
* 您现在可以在 LangSmith 云上的跟踪 ID 上运行 `langsmith traces get`，而无需 `--project`。 CLI 在您的工作区中找到跟踪，并在无法运行该查找的部署上请求 `--project` 或 `--project-id`。
* `langsmith self-update` 现在可以检测 CLI 何时与 pip、pipx 或 uv 一起安装，并打印该安装的升级命令，而不是替换二进制文件。无论如何，请使用`--force`就地更新。
* 现在可以在 Go SDK 中调用`instrumentation.WithoutContent(ctx)`来跟踪 LLM 调用，而无需记录提示或完成情况，因此 span 可以保留模型、使用情况、计时和状态，并在高并发下使用更少的内存。* 仪表板图表过滤器现在可以对运行、根运行和任意运行范围使用 v2 过滤器语法。图表保存拒绝运行过滤器和操作数过滤器混合旧语法和 v2 语法或其组合过滤器无效的比率度量。
* 现在，您可以将最多 2,000 次运行的完整跟踪下载为单个 JSON 文件（以前为 1,000 次）。运行次数超过 2,000 次的跟踪显示错误，必须逐次下载。
* `POST /runs` 和 `PATCH /runs/{id}` 现在拒绝超过 200 MB 的请求正文并出现 413 错误，符合批量和分段上传的限制。
* 项目响应现在以数字而不是文本形式返回 `total_cost`、`prompt_cost` 和 `completion_cost`，因此您可以直接读取它们而无需解析。对于将成本视为文本的 SDK 代码来说，这是一个重大更改，例如在 `TotalCost` 上调用 `strconv.ParseFloat` 的 Go 代码。
* BYOC 数据平面上的摄取现在可以使用最近验证的凭据在短暂的身份验证中断期间继续接受运行。
* 编码代理使用图表现在仅在您按日期范围选择器旁边的新 **刷新** 按钮时刷新，因此它们不再在焦点、重新连接或选项卡切换时重新加载。

＃＃ 行政* 现在，您的工作区一旦标记为就绪，就会在统一代理体验中打开。经典体验仍然可以在工作区设置中选择退出。
* 撤销、删除和过期的 API 密钥会立即停止身份验证，而不是等待缓存的身份验证刷新。每个请求都会根据当前状态检查您的跟踪密钥、服务密钥和个人访问令牌。
* `GET /api/v1/settings` 现在返回完整的工作空间模型，与 `GET /api/v1/workspaces/{id}` 的响应相同。它添加了`is_deleted`、`is_personal`、`permissions`和`role_name`等字段，现有客户端继续工作。* 成员设置现在与 API 密钥页面相匹配，具有可搜索列表、角色和状态过滤器、全部/活动/待定/停用切换、可排序列以及遵循当前过滤器的 CSV 导出。选择成员行以编辑其名称或角色，然后打开工作区计数以搜索该成员的工作区。角色详细信息和权限预览现在显示在邀请和编辑对话框中，内置工作区角色标记为“工作区管理员”、“工作区编辑器”和“工作区查看者”。选择“组织管理”将工作区字段设置为“所有工作区”和“工作区管理”，您可以在禁用字段的工具提示中找到原因。
* 仍然调用已弃用的 `POST /runs/query` 端点的工作区现在会在页面顶部的横幅中看到该端点将于 2027 年 1 月 31 日删除的倒计时。该横幅为您的编码代理提供了一个“复制迁移提示”按钮，随着截止日期的临近，该按钮会变得更加紧迫，并且在过去 30 天内不能暂停。* 组织模型价格现已适用于所有工作区。管理员和操作员可以为组织设置一个价格，并且组织中的每个工作区都根据该价格定价，除非工作区定义了自己的价格。组织价格仅到达为写入提供服务的数据平面上的工作区。
* 工作空间范围的 MCP 工具现在需要一个 `workspace_id`，即 LangSmith 工作空间 UUID，并且没有该 UUID 的调用会返回错误，而不是默默地使用凭证的默认工作空间。组织范围的工具不需要它。
* `langsmith_agent` 资源和 `data.langsmith_agent` 数据源现在可在 LangSmith Terraform 提供程序中使用。您可以创建、更新、导入和销毁代理作为 Terraform 资源，并读取其环境和跟踪项目 ID。
* Terraform：langsmith_workspace 资源现在接受可选的 data_plane_id，因此您可以在 BYOC 数据平面上创建、重命名和删除工作区。当数据平面列表被禁止时，导入和刷新使工作区元数据保持可见，并发出警告，并且在数据平面 ID 解析之前，更改和删除将保持阻止状态。* 自定义组织角色现在可与 SCIM 和 SSO 组同步配合使用。将组命名为 `LS:Billing Manager` 以授予 **计费经理** 组织角色。引用不明确角色名称的组将被拒绝，不相关的组仍会同步。分配会在下次同步时更新，并且丢失的组声明现在会删除 SSO 管理的分配，就像空列表一样。
* SCIM 令牌创建、更新和删除现在需要`organization:scim-tokens:manage` 权限。管理员和操作员角色包括它，仅依赖`organization:authentication:manage`的自定义角色必须添加它以继续管理 SCIM 令牌。
* OIDC 登录现在会在信任任何身份声明之前根据提供商发布的密钥验证 ID 令牌签名。令牌和 UserInfo 请求不再遵循重定向，因此无法将凭据发送到重定向目的地；自托管提供商必须直接公开其令牌和 UserInfo 端点，而没有可访问的 JWKS 端点或支持的非对称签名算法的提供商将无法再登录。
* 现在，当您注册 LangSmith 时以及登录时在“数据区域”菜单中，Microsoft Azure 可作为云选项提供。选择 Azure 将带您进入 Azure 美国中部区域。* 资源标签现在允许您将代理环境分配给标签，因此标记的项目将显示为代理名称和环境，例如 **支持机器人** 和 **生产**。选择代理会列出其环境，每个标记的环境都链接到其跟踪项目。
* 您现在可以通过代理设置菜单中的 **API 密钥** 项将工作区服务密钥绑定到外部代理的每个环境。使用绑定密钥发出的 LLM 网关请求归因于该代理和环境，管理这些密钥需要 `workspaces:manage-keys` 权限。
* 访问策略现在在编辑器中的规则旁边显示“添加规则”操作，并且“编辑”操作位于策略表中的“删除”旁边。当您选择“保存更改”时，在策略编辑器中所做的角色更改将一起保存。
* BYOC 部署现在为代理服务器和数据库标准单元支付 SaaS 费率的 60%，这将 BYOC 资源费用降低了 40%。 SaaS、旧版 LCU 和 LSU 仪表、数据库存储和自托管代理运行定价保持不变。* 基于阈值的模型定价现在可在 BYOC 数据平面上使用。超过模型令牌阈值的运行（例如长上下文输入）将以较高的费率定价。 `0.18.18`及以上数据机按此定价；在 **设置** > **数据平面** 下检查您的版本。
* Dynatrace 和 PagerDuty 警报操作现在需要 `workspaces:manage-secrets` 权限才能使用工作区机密。 Dynatrace 操作只能发送到与密钥绑定的确切主机，并且跨主机重定向被阻止。

## 部署* 现在 Postgres 部署默认启用延迟检查点删除。线程删除和修剪接受`sync_checkpoint_delete=true`以在请求返回之前删除检查点数据。
* 达到流大小限制的运行现在会发送一个间隙事件来代替丢弃的事件，因此您的客户端知道它错过了更新，而不是默默地保持以前的状态。
* 运行流现在以报告运行最终状态的 `end` 事件结束：`success`、`error`、`timeout`、`interrupted` 或 `rollback`（对于无状态运行）。如果流在没有 `end` 或 `error` 事件的情况下关闭，请运行运行以查看其如何结束。
* 在标准路由接受`lifecycle`上运行流，它在每个子代理启动和结束时发送一个事件，并带有启动它的工具调用的ID。这些路由上的工具事件现在以 v1 React hook 解析的形式到达。
* 运行流接受可重复的 `namespace` 查询参数，因此您可以流式传输一个对话：主代理的 (`namespace=`) 或一个子代理的 (`namespace=tools:<task_id>`)。流会丢弃对话开始的子代理的事件。如果没有该参数，流将保持不变。* 线程流现在宣布哪个中断运行答案，因此其他打开的选项卡将隐藏它们而无需重新加载。 v1 线程流获取 `interrupts` 事件，协议 v2 客户端在 `input` 通道上获取 `input.answered`。
* 恢复中断的运行现在在运行创建时以及协议 v2 `input.respond` 和 `run.start` 命令上接受 `strict_resume: true`。响应未等待的中断的恢复会失败并返回`UnknownInterruptError`，并使线程保持不变。 Python 图形需要 langgraph 1.2.20，`/info` 报告为 `strict_resume`； JS 图需要 @langchain/langgraph 1.7.0。
* 单次运行取消请求现在接受 `reason=taken` 来标记为转向而吸收的输入，因此您可以将中断与普通取消区分开来。对于线程范围的取消，记录的 `cancel_reason` 还包括线程上处于活动状态的运行的 ID。
* 线程状态端点现在接受 `select` 参数，因此您可以仅返回所需的字段，例如 `values.messages`，而不是完整状态。在 Postgres 支持的服务器上，选定的读取也会跳过加载您未请求的状态。* 具有输出模式的 JS 图现在仅流式传输 `values` 和 `updates` 中的输出键，并且 `/runs/wait` 仅返回这些键。包含 `events` 流模式的运行现在会流式传输与不包含该模式的运行相同的 `values` 和 `updates`。
* 在自己的集群中构建映像的 BYOC 数据平面现在接受 GitHub 存储库作为部署源。构建在集群中作为作业运行，在 UI 中包含构建日志，并且 GitHub 部署的大小与 Docker 映像部署一样使用 `resource_spec`。
* 编码代理的 GitHub 结果现在适用于 BYOC 部署。代理通过工作区的引擎 GitHub 应用程序安装链接 GitHub，无需单独的 OAuth 步骤。
* AWS 现已提供零扩展开发部署。新的开发部署在空闲时扩展到零，并在下一个请求时唤醒。当您的组织启用了缩放至零时，创建页面会显示 AWS 上的无服务器选项和扩展设置。* Azure BYOC 数据平面现在可以在 19 个区域创建，从 4 个增加到 19 个，其中包括加拿大、欧洲、英国、印度、日本、韩国、东南亚和澳大利亚。您还可以向数据平面的 Azure 资源添加最多 14 个客户标签，并且创建数据平面表单现在可以在 Azure 上使用 Entra 租户 ID、资源组 ID 和 VNet CIDR 字段。
* Azure BYOC 数据平面现在仅通过专用链接子网中的专用终结点到达 Blob 存储和 Key Vault，并且存储帐户不再接受公共网络访问。由 `privateLinkSubnetCidr` 设置的专用链路子网现在必须为 /28 或更大，并且您的客户角色需要 `Microsoft.Storage/storageAccounts/PrivateEndpointConnectionsApproval/action`、`privateEndpointConnections/write` 和 `privateEndpointConnections/delete` 权限。
* 现在可以从“数据平面”页面创建 Google Cloud 上的数据平面，其中包含 Google Cloud 区域、项目 ID、配置程序服务帐户、VPC 网络 CIDR 和负载均衡器访问字段。列表和数据平面选择器中的每个数据平面现在都显示其云徽标。* 您的 GCP BYOC 数据平面现在将每个子网的 VPC 流日志发送到项目中的 Cloud Logging，记录 10 分钟内聚合的所有流。 GKE 集群还在 pod 映像上强制执行项目的二进制授权策略。没有策略的项目允许每个映像，因此现有工作负载不会被阻止。
* AWS 数据平面现在拒绝通过低于 1.2 的 TLS 版本对其 blob、SmithDB、ClickHouse 备份、沙箱快照和 VPC 流日志存储桶发出的 S3 请求。
* BYOC 工作区现在在浏览器检查数据平面时显示连接屏幕，而不是半加载的应用程序。如果数据平面无法访问，则在您下次访问时，同一选项卡中会立即出现中断屏幕，并且应用程序每 30 秒自动重新检查一次，直到数据平面恢复。工作区切换器还在每个 BYOC 数据平面旁边显示一个状态点，以便您可以在切换之前发现中断。
* 部署指标现在拒绝低于 60 秒的 `step`，因此对于低于 60 的较小 `step` 和 `step_seconds` 值，`GET /v2/deployments/{id}/metrics` 返回 400 错误，验证失败。每 30 到 60 秒对指标进行一次采样，因此较小的步长会返回间隙而不是更精细的数据。* 代理部署分析现在包括 **部署** 部分，其中包含 API 服务器、Workers、Postgres 和 Redis 图表。 **监控**选项卡在绑定到代理环境的部署中隐藏，其警报设置现在显示在 **概述** 的底部。
* 同时具有许可证密钥和 LangSmith 云 API 密钥的代理服务器现在首先使用 API 密钥进行身份验证，如果检查失败，则回退到许可证密钥。使用组织范围或多工作空间 API 密钥对 LangSmith 云进行身份验证的代理服务器现在在启动时失败，因此将 `LANGSMITH_CONTROL_PLANE_API_KEY` 设置为范围仅限于单个工作空间的密钥。
* 新的 GCP BYOC 数据平面默认在 N2 机器类型（`n2-standard-4`）而不是 E2 上运行其系统节点。现有的数据平面保留其当前的系统池。
* 在多进程模式下，`/metrics`端点现在公开`lg_api_run_failed_terminal_counter_total`，由`error_category`标记，它对失败而无需重试的运行进行计数。它还公开了`lg_api_sweep_failed_counter_total`，它对未能回收废弃运行的清理迭代进行计数。* 托管 Deep Agents 频道现在可以接收 Slack 对频道本身的编辑、删除、反应和更改，例如创建、重命名或存档，如 `provider_event` 交付。在通道上使用 `forwarded_events` 选择它们，编辑和删除仅到达通道已遵循的线程中。
* 代理现在可以在 Slack 通道的后台运行，每条消息上都没有状态指示器或停止按钮。将事件上的`show_progress`设置为`false`，以保留回复、错误和中断，同时隐藏思考状态和进度更新。
* 来自 GitHub 支持的部署的托管深度代理跟踪现在包括作为 `revision_id` 的确切源提交，因此您可以将每个跟踪与运行的代码联系起来。您设置的显式 `LANGSMITH_REVISION_ID` 和 `LANGCHAIN_REVISION_ID` 值仍然优先。
* 代理部署现在可以使用 LangSmith 工作负载身份在 AWS、Azure 和 Google Cloud 中承担角色，因此您不再需要将云密钥存储为部署机密。对于 AWS 设置 `LANGSMITH_AWS_ROLE_ARN`，对于 Azure 设置 `LANGSMITH_AZURE_CLIENT_ID` 和 `LANGSMITH_AZURE_TENANT_ID`，或者对于 Google Cloud 设置 `LANGSMITH_GCP_WORKLOAD_IDENTITY_PROVIDER`，并且仅信任该云中的确切代理主体。* 部署现在可以将其 API 密钥交换为代理徽章，这是一个有效期为五分钟的签名令牌，用于命名绑定到部署的代理，地址为 `POST /v1/agent-auth/token`。个人 API 密钥被拒绝。
* 代理响应现在包括 `agent_uuid`，代理的永久标识符。当您编写工作负载身份信任策略时，请使用它作为主题，因为在删除代理后可以重用`id`。

## 数据集和实验

* 批量示例元数据更新现在可通过 **update-metadata** 在 Python、JavaScript、Java 和 Go SDK 以及 CLI 中使用。您可以一次更改许多数据集示例的元数据，包括将示例移入和移出数据集拆分。数据集中不存在的示例将报告为 NOT_FOUND。
* 您现在可以使用 `GET /api/v2/datasets` 列出数据集。每个页面返回 `items` 和最后一页上为 null 的 `next_cursor`。传递`next_cursor`作为`cursor`获取下一页，并使用`sort_order`选择升序或降序。* `PUT /api/v1/datasets/{dataset_id}/splits` 端点已弃用，并将在 2027 年 5 月 31 日之后删除。请改用批量示例元数据更新，并对 `dataset_split` 键执行 `ARRAY_ADD` 或 `ARRAY_REMOVE` 操作。响应现在包括指向后继的 `Deprecation`、`Sunset` ​​和 `Link` 标头。
* 数据集和注释队列的更新参数现在是 Go、Python、Java 和 TypeScript SDK 中的普通类型字段，这会破坏使用旧更新类型的 Go SDK 代码。 CLI `datasets update` 命令现在采用 `--transformation`，旧的 `--transformations` 标志仍然有效。
* 您现在可以选择实验结果表的行高：**默认**、**高**或**适合**以显示每个单元格的完整内容。您的选择会记录在您的浏览器中并包含在共享链接中。该控件在紧凑模式下不可用。

## 评估者* 您现在可以与使用您自己的 API 密钥（例如 OpenAI）的提供商一起创建决策模型评估器，而无需 LLM 网关。仅通过 LLM 网关运行的选项（例如 SemIf 和 ScaleDown）将保持隐藏状态，直到启用网关。
* 决策模型评估器现在可以判断整个线程。在决策模型规则上将 `group_by` 设置为 `thread_id`，以便在每个线程空闲时评估每个线程，而不是每次运行。线程规则需要`session_id`。
* 使用 OpenAI 模型的评估者现在可以在评估者表单中选择 **Flex** 服务层。 Flex 评估器调用最多等待 10 分钟才能获得分数，并且每个调用都会尝试一次。
* 评估器现在在创建、获取、列出和更新时接受可选的 `metadata` JSON 对象，并且您可以按 `metadata` 过滤评估器列表以查找具有匹配值的评估器。在更新时将 `metadata` 设置为 null 以清除它。
* 评估器端点现在以 RFC 7807 问题详细信息的形式返回错误，其中包含 `application/problem+json`。每条错误消息都会出现在 `detail` 和已弃用的 `error` 字段中，并且状态代码保持不变。
* 新的 OpenAI LLM 法官评估员现在从 `gpt-6-luna` 开始，而不是 `gpt-6.1-sol`。工作区默认预设未更改。* 列表运行规则现在一次返回一页。传递 `page_size` 和 `cursor` 逐步浏览结果，并使用每个响应中的 `next_cursor` 来获取下一页。
* 编码代理概述现在显示一个工作类型卡，该卡根据每个代理要求的工作类型来分解代理的线程：功能、错误修复、重构、问答、审查或偏离主题。该卡显示每种类型的份额、线程数和成本，如果您尚未设置编码工作类型评估器，它会指导您添加它。编码工作类型评估器现在作为预构建模板提供，该模板从第一条消息中标记每个编码代理线程，并且它需要工作区中的 `TYPESAFE_API_KEY` 秘密。

＃＃ 反馈* 现在，您可以使用 `add_categories` 和 `remove_categories` 通过 PATCH 到 `/feedback-configs` 添加或删除分类反馈配置上的类别，而无需重新发送整个列表。重试编辑是安全的，Python 和 JavaScript SDK 将更改公开为 `add_feedback_categories` 和 `remove_feedback_categories`。
* 注释队列 CSV 导出中的多选标题标签现在会在一个单元格中列出审阅者为运行选择的每个类别，以 `; ` 分隔，而不是仅显示最近选择的。多位审稿人的重复选择出现一次。
* 自定义应用程序现在可以通过 `window.langsmith.setRoute` 在 URL 中保留当前视图，因此链接、刷新以及后退和前进将返回到同一视图。应用程序还可以使用`window.langsmith.openUrl`打开外部`https://`链接并使用`window.langsmith.download`保存文件，查看者首先确认每个链接。
* 注释队列自定义视图现在内嵌显示每个运行的图像附件，因此您可以在不打开运行的情况下标记产品照片。来自其他远程来源的图像仍然无法加载。

## 网关* 您现在可以通过 LLM 网关 (`/groq/v1/chat/completions` 和 `/mistral/v1/chat/completions`) 调用 Groq 和 Mistral 聊天完成，并跟踪每次调用的使用情况和支出。将 `groq` 或 `mistral` 添加到您的模型访问策略中以允许这些路由。
* Vertex AI 上的 DeepSeek、Groq、Mistral、Azure OpenAI、Anthropic 保存的模型配置和 Databricks 现在通过 `custom/<configName>` 运行。 DeepSeek、Groq 和 Mistral 请求始终转到每个提供商自己的 API，因此会忽略保存的基本 URL。
* 回退链形式中的回退触发器现在按错误类型分组，例如速率限制和过载、服务器错误和请求超时。选择一个组以启用其所有状态代码，或单击单个代码以对其进行微调。第一次输出的时间现在是一个字段，将其留空会关闭超时。
* Kimi K3 在网关型号列表、Gateway Credits 模型访问、Playground Fireworks 下拉列表和托管 Deep Agents 模型选择中取代了 Kimi K2.6。 Kimi K2.6 不再提供，因为 Fireworks 已停用它。* 支出上限现在可以计算 Anthropic OAuth 使用情况。在支出上限的 **订阅设置（可选）** 中启用 **计数 Anthropic OAuth 支出**，以将 OAuth 请求包含在上限和“使用情况”选项卡中。对于固定费率订阅，请将其关闭。
* 您现在可以设置支出限额，该限额按一个 API 密钥、用户、工作区或组织的自定义标头进行划分，因此该标头的每个值仅针对该主题获得自己的限制。在支出限额表单中选择一个主题，然后选中**通过自定义标题分隔限额**来创建它。
* 现在，LLM 身份验证代理仅当您的组织具有允许的 URL 列表时才会发送您的 IdP 令牌，并且它不再在重定向到该列表之外的主机时发送 LLM 身份验证代理 JWT。对设置为 **允许全部** 或 **阻止全部** 的组织的请求不再包含 IdP 令牌。
* 工具包现在显示在每个工作区的“工具”页面上。连接的 MCP 服务器的客户端设置现在包含在工具包中。
* 套件工具现在在连接服务器之前可见：tools/list 显示每个缺少凭据解锁的链接工具，调用其中一个会返回 428 和连接链接，直到凭据连接为止。* 当链接服务器需要凭证时，工具包刷新现在会返回 200，并且响应会在 `missing_credentials` 中列出每个缺失的凭证及其验证 URL。
* 工作区管理员现在可以为工作区中的每个调用者使用的基于标头的 MCP 服务器存储一个凭据。使用 `PUT /v1/managed-tools/servers/{id}/credential?credential_owner_type=workspace&credential_owner_id=<workspace ID>` 设置它会永久删除该服务器上所有其他所有者的凭据，并且在没有可用工作区凭据的情况下调用会返回 409，要求工作区管理员修复它。
* 代理现在可以持有自己的工具凭证。管理员连接代理环境的凭据，并使用代理绑定的 API 密钥进行的调用使用它们。删除代理环境也会删除其凭据。

## 沙箱* 使用 `match_hosts` 缩小 AWS 和 GCP 代理规则，因此列表之外的主机不再被拦截或进行身份验证。预签名的 AWS URL 和 GCS 签名的 URL 现在在读取时不会发生变化，因此从第三方签名链接的下载可以再次正常工作。
* 浏览器沙箱现在可作为测试版供每个 SaaS 工作区使用，无需请求访问。默认情况下，使用 `POST /v2/sandboxes/browsers` 创建的浏览器将在停止 14 天后被删除，您可以设置 `delete_after_stop_seconds` 来更改该延迟，或设置为 `0` 来保留已停止的浏览器。
* 现在，当您调用 `SandboxClient.createSandbox` 时，您可以在 TypeScript SDK 中设置 `persistent`。通过 `false` 关闭沙箱的文件系统持久性，或者将其保留以保持服务器默认值。
* AWS 上的 BYOC 操作员在创建数据平面时可以将 `sandboxes.juicefs.redisAuth` 设置为 `iam`，因此沙箱 JuiceFS 元数据通过 IAM 身份验证而不是密码机密连接到 Redis。创建数据平面后，该设置无法更改。

＃＃ 引擎* 引擎现已在 Azure 和 GCP BYOC 数据平面上可用。使用`spec.langsmith.engine.enabled`将其打开。在 Azure 上，引擎使用工作负载身份调用 Azure AI Foundry，因此不需要 API 密钥。在 GCP 上，Engine 通过 Vertex AI 使用工作负载身份调用 Claude。引擎需要沙箱。
* 使用让引擎生成拉取请求的选项创建问题现在会在修复运行完成时打开 PR。您需要项目的`issues:update`权限才能使用此选项；引擎代理无法使用它。
* 现在，当您在 Slack 目标上设置一个编码代理的 Slack 机器人时，引擎现在会在每个新问题下 @提及编码代理的 Slack 机器人，并且代理字段可用于每个工作区。
* 问题图表现在标记导致问题的拉取请求和修复问题的拉取请求，每条标记线上都有一个芯片。将鼠标悬停或单击某个图块即可查看每个 PR 的标题、链接和合并时间。
* 现在，从引擎问题页面应用建议的上下文修复需要具有目标 Context Hub 存储库写入权限的登录用户。引擎运行仍然可以创建和删除提案，但无法再将它们应用到 Context Hub。

## 提示和游乐场* 现在，您可以将模型的额外标头值设置为 Playground 中的工作区机密，因此诸如 `api-key` 之类的网关凭据保持加密状态，而不是以纯文本形式存储在模型配置中。使用标题行中的钥匙图标将值切换为秘密名称。
* Prompt Hub 存储库和提交现在可在 TypeScript 和 Python SDK 中使用。使用 `client.repos` 管理存储库及其目录，使用 `client.commits` 创建、检索和列出提交。

## 修复和改进> [手风琴] 显示所有修复
>
> * 修复了当请求省略 `ttl` 时，`PUT /store/items` 忽略您商店的 `default_ttl` 的问题。现在，项目在配置的默认值之后过期，并且授权处理程序在写入之前接收该默认值，以便他们可以更改或禁用它。
> * 运行详细信息现在显示 `priority` 和 `priority_cache_read` 代币以及 OpenAI 优先运行的成本明细，而这些是之前缺失的。
> * 将 `on_disconnect` 设置为 `cancel` 创建的运行现在会在客户端在流响应到达之前断开连接时停止，而不是运行到完成。
> * JS 图不再在旧版 `messages` 模式下流式传输标记为 `langsmith:nostream` 的模型调用标记。这些调用现在不会出现在您的 `messages/partial` 和 `messages/metadata` 事件中，与 `nostream` 匹配。
> * 修复了包含文本 `\u0000` 的字符串值（例如生成的 HTML 或 JavaScript）返回时用 `\ufffd` 代替状态、流和存储线程中的该文本的问题。实际的 NUL 字符仍然变为`\ufffd`，并且文本现在保持不变。
> * 工作人员作业统计图表现在显示每个时间范围内并发作业的真实峰值。当您扩大时间范围时，最大作业和活动作业不再膨胀。> * 评估完成后到达的反馈现在显示在比较标题平均值、评估进度和网格行中，无需重新加载页面。
> * 现在删除线程也会删除其缓存的流事件，因此当您使用 `Last-Event-ID` 加入其流时，在同一 ID 下重新创建的线程不再重播已删除线程的事件。
> * 修复了添加或删除组织的计划时留下计划门控路线的问题，在长达 60 秒的时间内返回 403“未找到计划”。计划更改现在会立即生效，一旦附加计划，代理就会立即加载。
> * 您添加到 BYOC 私有入口区域的 VPC 关联在协调过程中不再被删除，因此它们会保留在原位直至停用，并且 `additionalVpcAssociations` 现在仅列出您配置的 VPC。
> * Online Evaluators 不再列出 Insights 为自身创建的规则，因此当您打开 Insights 时，您不会再看到“未找到评估器”错误。您自己的评估者和支出图表保持不变。> * 现在，当错误或基线查询失败时，只要其他查询返回跟踪，扫描就会继续。运行会记录失败切片的间隙而不是中止，并且在成功的窗口的新一半上重试会记录为缩小范围。
> * 当 Redis 超时或连接重置导致服务器重试发布时，可恢复运行流不再发送事件两次。
> * Redis 切断的运行和线程流现在在 SDK 中重新连接并从上一个事件恢复，而不是报告为失败。停止读取 30 秒的流也会结束并重新连接。
> * `GET /v2/runs/{run_id}` 现在在省略 `start_time` 时返回运行，而不是返回 501 Not Implemented。使用权限过滤器的单次读取也可以在没有 `start_time` 的情况下工作。
> * 上传空 CSV、仅包含标题行的 CSV 或缺少请求的输入或输出列的 CSV 现在会返回带有明确消息的 400 错误，而不是 500 错误。
> * 当您的组织设置最长服务密钥过期时间时，创建 BYOC 数据平面不再因 500 错误而失败。数据平面的代理密钥现在不受该策略的约束，并且创建成功。> * 具有深层堆栈的覆盖沙箱的快照捕获不再因超过截止日期而失败。捕获请求现在需要 20 分钟，因此大型沙箱可以在单个请求中完成。失败的捕获不再处于待处理状态。
> * 自定义输出渲染器现在出现在启用了自定义输出渲染的注释队列中。没有保存**经典跟踪视图**设置的队列现在默认在经典视图中打开。
> * 当您的优先级回调返回 `fairness_weight` 键时，运行在第一次执行时不再失败。服务器忽略该键并记录警告，并且运行使用`priority`和`fairness_group`。

**2026年10月26日至11月2日**

## 亮点* **精细的工作区管理权限**：您现在可以通过操作委派工作区管理，而不是授予广泛的 `workspaces:manage` 权限。新权限涵盖设置、保留、使用控制、安全策略、资源标签、集成、沙箱代理配置文件、凭据、受限角色分配和工作区删除，并且 UI 根据角色拥有的权限显示控件。具有 `workspaces:manage` 的现有自定义角色会自动接收新权限并保留其当前访问权限，内置的工作区管理员角色包括它们。 [Learn more](/langsmith/rbac)。
* **用于委派管理的组织自定义角色**：您现在可以创建仅限于您的组织的自定义角色，并将其分配给成员、待处理的邀请和服务帐户密钥。组织角色允许您委派精细管理，而无需授予管理员或操作员权限。自定义组织角色不能包含旧版 `organization:manage`、访问控制管理、身份验证管理或 Teams 管理权限，并且默认情况下它们受到限制。拥有`organization:members:manage`的会员可以邀请或分配不受限制的角色，而受限角色则需要`organization:access-control:manage`。 [Learn more](/langsmith/rbac)。* **使用优先级回调对运行进行优先级**：您可以向 `langgraph.json` 添加一个 `priority` 部分来命名回调，并在第一次运行时将每个线程的优先级从 -5 设置为 5。当每个worker都忙时，低级别的运行先开始，同级别的运行则先老的开始。运行返回`priority`，线程返回`run_priority`和`fairness_group`，指标报告队列深度和每个级别的等待时间。当您的部署使用 Redis 时，排序适用，并且删除 `priority` 部分会关闭级别。回调需要 langgraph-sdk 0.4.9 和 langgraph-cli 0.4.38 或更高版本。 [Learn more](/langsmith/agent-server-scale)。
* **MCP 上的人机交互提示**：修订版 2026-07-28 支持表单导出的 MCP 客户端现在会在图形暂停时要求输入，并且工具调用将恢复并提供答案。支持文本问题、`response_schema` 中断、从 MCP 工具转发的表单和 URL 问题以及用于批准、编辑、拒绝或回答的LangChain 人机交互审核。未声明所需诱导功能的客户端会收到缺失功能错误`-32021`，该错误指出了要启用的功能。 [Learn more](/langsmith/server-mcp-elicitation)。* **审查轨迹中的排队运行**：注释队列中的运行项目现在在运行轨迹中打开，滚动到正在评分的回合，因此审阅者可以按照跟踪中显示的方式阅读对话，而不是原始输入和输出。消息使用与跟踪页面相同的解析器，因此提供者本机内容（例如 Anthropic `tool_use` 块）可以正确呈现。孩子跑步，并且没有轨迹地跑步，按对话顺序显示他们的输入和输出，每个工具调用都折叠成一行。新视图是只读的。要在将运行添加到数据集之前编辑运行的输入和输出，请在队列的数据格式设置中打开 **经典跟踪视图**。 [Learn more](/langsmith/annotation-queues#data-formatting)。* **注释队列的自定义视图**：您现在可以将注释队列中间窗格中的默认跟踪视图替换为您向 LangSmith 聊天描述的自定义视图，例如没有工具调用的聊天记录。聊天会预览当前队列项目上的每个草稿，并且在您单击“**保存**”之前不会保存任何内容。一个视图可以服务多个队列，审阅者可以使用 **自定义视图** 切换器在默认视图和自定义视图之间切换。自定义视图仅用于显示，无法调用LangSmith API。自定义视图继承自定义输出渲染，这将被弃用。 [Learn more](/langsmith/annotation-queue-custom-views)。

## 追踪* 多部分和 OTel 批量摄取现在强制执行所有短期使用限制，因此您对每分钟事件、每小时请求或每小时字节限制的跟踪将获得 429 响应。对 `/runs/batch` 的批量请求现在也计入这些限制。
* 新租户和现有租户的默认摄取限制现在为每分钟 300,000 个事件、每小时 1,000,000 个跟踪请求以及每小时 15 GB 的跟踪负载。仍使用以前默认值的租户将移至新限制，而自定义值保持原样。
* 您现在可以从 Python、JavaScript、Go 和 Java SDK 以及 CLI 流式传输 v2 运行、线程和跟踪查询。使用新的 `streaming` 方法和 `ai_search` 来获取服务器发送事件的结果。
* 运行查询现在返回根运行和中间运行中令牌和成本字段的子树总计。运行表中的父运行显示包括其后代运行的使用情况。即使过滤器或时间范围将这些后代从结果中排除，后代使用也会计数。* 代理服务器和跟踪集成现在接受代理 `address` 代替项目名称，因此您可以将 Claude Agent SDK、Google ADK、OpenAI Agents SDK、OpenAI Realtime 和 Gemini Live 的根运行发送到代理环境。设置 `address` 和项目名称都会被拒绝。
* 当请求包含 `langsmith-trace` 和 `baggage` 标头时，工具网关现在可以将每个工具调用作为调用运行下的子运行写入到 LangSmith 跟踪中。每次运行都会记录工具、服务器、套件、调用的身份、结果和时间，但不会记录工具参数或结果。工作区管理员还可以在“工具”页面上新的“使用情况”选项卡中打开“记录工具调用跟踪”，其中列出了最近的工具调用并打开每个工具的跟踪。
* OpenAI 的托管代理 API 的跟踪现已在测试版中通过 `wrap_openai` 提供：每个已完成的会话轮次显示在 LangSmith 中作为跟踪，每个模型调用、工具调用和子代理运行一次，并且每个会话都是一个线程。轮流在该运行下的 `@traceable` 函数嵌套内开始。* `POST /api/v1/runs/group` 端点现已弃用，并将于 2027 年 1 月 31 日停用。请改用 `POST /api/v2/threads/query` 查询线程。在此之前，端点将继续工作。
* 当您从自己的应用代码中调用 `list_runs()`、`read_run()` 和其他方法时，Python SDK 现在会显示弃用警告，这些方法将于 2027 年 1 月 31 日删除。要隐藏它们，请将 `-W ignore::DeprecationWarning` 传递给 Python。
* 您的 AI 搜索解析请求现在每个源 IP 的速率限制为每分钟 25 个请求，超出的请求会收到 HTTP 429。旋转 `x-api-key` 或 `x-user-id` 标头不再重置此限制。
* 您的 `POST /api/v1/sessions` 和 `PATCH /api/v1/sessions/{session_id}` 响应现在返回完整的会话，包括 `last_run_start_time`，与默认 GET 相同的字段。 Python SDK 的 `sessions.create()` 和 `sessions.update()` 返回 `TracerSession`，TypeScript SDK 的 `sessions.update()` 返回已弃用的 `TracerSessionWithoutVirtualFields`。
* 现在，您可以将 API 密钥存储为参考而不是纯文本：`langsmith profiles create` 接受 `--api-key-env` 从环境变量中读取密钥，或 `--api-key-cmd` 运行命令（例如密码管理器查找），并且每次使用配置文件时 CLI 和 Go SDK 都会解析它。 Python SDK 也会读取 `api_key_env` 配置文件，而 JS 和 Java SDK 也会执行相同的操作，但尚未运行 `api_key_cmd`。* 现在，您可以通过 JavaScript 中的新 `profile` 和 `profileConfigPath` 选项以及 Python 中的 `profile` 和 `profile_config_path` 选项来选择 SDK 使用哪个 `langsmith auth login` 配置文件和配置文件。设置 `preferProfileAuth` 或 `prefer_profile_auth`，即使设置了 `LANGSMITH_API_KEY`，也可以使用该登录名以及配置文件的端点和工作区。未设置这些选项的客户端的行为与以前一样。
* 另一个实例上的写入副本不再接收您的基础工作区 ID，这修复了每次写入时出现的 403 错误。每个 `LANGSMITH_RUNS_ENDPOINTS` 条目现在可以设置自己的 `workspace_id`，它作为组织范围密钥的副本租户发送。
* 代理的警报现在显示在其所有环境中，您可以按环境过滤它们。创建警报时，会预先填写代理和环境，并且警报表单会显示警报所属的代理。您还可以从警报表单切换代理。
* 代理现在会在应用程序中出现的任何位置显示您为他们上传的自定义头像，包括代理切换器、表格、模拟、搜索结果和代理概述标题。* LangSmith CLI 不再在任何生成的命令上提供 `--accept` 标志，包括 `sessions dashboard`、`threads query`、`traces query` 和 `public:runs` 命令。在此更改之前，传递 `--accept text/event-stream` 不打印任何内容并以状态 0 退出。
* 获取项目的命令现在接受带有项目名称的 `--project`，因此您不再需要项目的 UUID。如果设置了`LANGSMITH_PROJECT`，则需要项目的命令在您未通过项目时使用它，并且`--session-id`和位置ID仍然优先。
* 现在，在日期时间范围日历中选择的一天涵盖了全天，从午夜到 23:59:59。如果结束日是今天，则范围将在当前时间结束。
* 批量导出现在在 SmithDB 支持的部署上接受 v2 过滤器语法，例如 `run_type:llm`。创建导出时会检查过滤器，因此无效的过滤器会返回 400 错误及其原因。

## 评估者* 现在，您可以在一次 API 调用中创建决策模型评估器，选择 Jev、SemIf、OpenAI 决策、TypeSafe 兼容端点或已保存的模型配置。每个问题都会成为您附加到的项目或数据集的反馈键。
* 新评估器开始时**跟踪评估器运行**关闭，因此除非您将其打开，否则不会跟踪它们的运行。现有评估器保持当前设置。
* LLM-as-judge 评估器现在在您使用没有模型或没有输出架构的提示保存它们时返回 400 错误，包括当您重用现有评估器时。每次运行不再因原始 langchain_core 错误而失败，并且该消息会告诉您选择模型或添加输出模式，例如 `score: bool`。
* 线程评估器现在允许您在轨迹预览上设置从齿轮压缩，这样您的评估器就可以对压缩轨迹进行评分，而无需单独的选取器选项。该变量的名称仍为 `trajectory`，并且当压缩开启时，自定义徽章会对其进行标记。* 您现在可以列出评估程序、按 ID 获取单个评估程序以及列出来自 MCP 客户端的运行规则。评估器列出了省略代码，您可以使用 `get_evaluator` 来阅读。运行规则响应会屏蔽 Webhook 标头值和警报路由键，并仅显示每个 Webhook URL 的主机。
* 现在，您可以在“配置评估器”选择器中按名称、描述、类型或类别以及“评估器”页面上的空状态搜索评估器模板。匹配的模板会在您键入时出现，并且当没有匹配的内容时，清除搜索按钮会恢复完整的图库。
* 您现在可以使用 `langsmith online-evaluators bulk-delete` 从 LangSmith CLI 批量删除在线评估器，为每个评估器传递一个 `--evaluator-id`。该命令在删除之前会要求您确认，`--yes` 会跳过提示。

## 数据集和实验* JavaScript 评估现在接受 `uploadRuns` 选项，可以是布尔值，也可以是接收每个示例的函数，因此您可以选择哪个运行上传，同时每个结果在本地保持可用并可供摘要评估器使用。
* 现在，您可以通过在数据集格式选择器或实验下载对话框中选择单行选项来下载每个单元格位于一行上的 CSV 导出。单元格中的换行符显示为文字 `\n` 和 `\r`，默认 CSV 下载仍保留原始多行单元格值。
* 现在，您可以使用每月支出限制来限制任务集运行的模型支出，并取消使用新取消端点排队、准备或运行的运行。现在，当运行超时或取消时，会记录上次运行进度检查后完成的试验，而不是标记为未运行。自托管实例上的上限运行会被拒绝，并出现 400 错误。

＃＃ 反馈* 注释队列审阅现在使用三个列标题，因此您可以使用箭头键在项目之间移动，并在一处查找**查看全部**、项目导航和审阅者操作。按 V 关闭项目窗格并再次打开它，并将鼠标悬停在按钮上以查看其快捷方式。重新排队不再适用于任何队列类型。
* 注释队列侧边栏现在显示每个运行的名称、其输入的预览及其相对开始时间，其中线程由聊天图标标记，其第一条用户消息作为预览。每行还在第二行显示其运行 ID 的前八个字符，因此审阅者可以区分共享名称的运行。
* 注释队列在 **协作者设置** 下有一个新的 **向其他审阅者显示审阅者注释** 设置。当它打开时，您的审阅窗格会将每次运行中其他审阅者的注释列为只读条目及其姓名。默认情况下它处于关闭状态，因此除非您将其打开，否则队列会保持盲审。* 现在可以使用新的 `required_if` 和 `visible_if` 字段，根据先前项目的答案来要求或隐藏注释队列中的 Rubric 项目。规则只能引用标题中位于其之前的项目，并且省略任一字段都会保留其存储的值。
* 在运行中添加反馈选择器现在首先在**此项目中最近使用的**下列出当前项目中具有人工反馈的键，并从反馈部分中删除虚线建议芯片。

## 提示和游乐场* 新的Anthropic和Anthropic兼容模型配置以最大输出标记默认值`8192`而不是`1024`开始，并且重置最大输出标记字段将恢复`8192`为Anthropic配置。现有保存的配置和显式令牌限制保持不变。
* 已弃用的 LangServe 提供程序不再出现在 Playground、评估器或保存的模型配置中的提供程序选择器中。您现有的 LangServe 配置将继续工作，并且自动默认模型选择不再选择 LangServe。
* 现在，您可以通过选择 `gpt-6.1-terra`，从 Playground、模型配置和模型访问建议的 OpenAI 模型下拉列表中选择 GPT-6.1 Terra。
* `langsmith` CLI 的提示集线器错误现在遵循 RFC 7807 问题详细信息，提交端点上有 `application/problem+json` 正文，以及 `errors` 中的每字段消息，用于来自存储库端点的 `422` 响应。删除不存在的存储库现在会返回 `200` 而不是 `404`，因此重试删除是安全的。
* 现在，您可以使用每个响应中的 `next_cursor` 值，使用 `page_size` 和 `cursor` 翻阅长提交历史记录和存储库列表，直到它为 `null`。* LangSmith Chat 的文档工具现在直接从 docs.langchain.com 搜索并读取官方 LangChain 和 LangSmith 文档，因此它不再依赖于 Chat LangChain 部署，并返回 LangSmith Chat 的源文本以供回答。
* LangSmith Chat 现在可以找到您的工具网关套件及其工具的输入架构，因此它可以将自定义应用程序的调用写入 Google、Slack 等服务以及您自己的 API。 LangSmith Chat 列出了您可以使用的套件，对于套件，它列出了每个工具及其输入模式以及您尚未连接的任何服务。
* LangSmith 聊天现在会在每个新的浏览器选项卡和窗口中打开一个新的聊天，而不是从之前的会话中恢复对话。过去的对话仍然可以在线程历史记录中找到。

## 部署* 创建 Azure 数据平面现在需要在资源组中为 LangSmith 进行直接角色分配，以使用组织的外部 ID 作为其描述。如果不这样做，则创建会失败并出现 403 错误，`azure_external_id_mismatch`。在创建新数据平面之前，使用您的外部 ID 重新应用 LangSmith BYOC Terraform 模块，并且在没有它的情况下删除现有数据平面仍然有效。
* 您现在可以通过 `spec.vpc.byoVpcSecurityGroupIds` 为 AWS EKS 集群、Postgres、SmithDB 元存储、Redis 和入口 NLB 提供自己的安全组，每个角色有 1-5 个 ID。然后，Crossplane 不会为这些角色创建安全组或规则，这有助于拒绝 `CreateSecurityGroup` 和 `Revoke*` 的帐户。您还可以设置 `karpenter.amiId` 一次，以应用于每个未设置自己的 `amiId` 的节点类。
* GCP 数据平面现在采用 `spec.langsmith.images` 下的每个服务映像版本，与 AWS 和 Azure 数据平面的方式相同。现在，将 LangSmith 镜像推出到 GCP 数据平面会将每项服务移至新的发布标签，并且第三方镜像保留自己的标签。* 自带云 (BYOC) Azure 数据平面现在可以通过群集上的专用终结点访问专用 AKS 群集 API，而无需访问 AKS 节点资源组。您的集群不需要 API 服务器 VNet 集成子网，并且您不再需要创建 **专用链接** 子网的委派。 Azure 需要端点的批准，LangSmith 自动请求。
* Azure BYOC 集群现在在专用节点池上运行数据库 Pod，SmithDB 查询、摄取和压缩工作线程在本地 NVMe 磁盘上缓存数据。新元存储默认为 PostgreSQL 18。默认情况下，您的系统池保留在三个固定节点上。
* Azure BYOC 拆卸现在保留您的资源组、Key Vault 以及跟踪和 SmithDB Blob 存储。拆卸会删除 AKS 群集、PostgreSQL、Redis、沙盒存储、网络资源和私有 DNS。* 现在，您的 BYOC Azure 数据平面创建在启动之前会检查系统节点池的区域和 VM 系列 vCPU 配额，如果配额不足，则会停止并显示错误。仅当所选区域和大小支持跨两个区域时，该检查还启用 PostgreSQL 区域冗余高可用性，否则将创建单个服务器。
* Azure 上的新 BYOC 数据平面现在从三个固定的 `Standard_D2s_v6` 系统节点开始，每个节点都有 2 个 vCPU 和 8 GiB 内存，以匹配 AWS 系统节点组。现有数据平面保持当前系统节点大小。
* 使用自定义启动模板的自托管和 BYOC 系统节点现在需要 IMDSv2 并始终加密节点卷。使用自定义启动模板的现有节点组将滚动到新模板版本。
* AWS BYOC 部署中的内部和公共负载均衡器现在仅在端口 `443` 上公开 HTTPS。直接在端口 `15021` 上调用负载均衡器的监控必须使用不同的路径，因为运行状况检查仍会到达该端口上的网关 Pod。* 新的 GCP 和 Azure 数据平面保留在与其**模块版本**匹配的 Crossplane 组合修订版上，因此应用新的 Crossplane 版本不再移动它们。在 GCP 版本应用于合并之前，现有的 GCP 数据平面需要对同一选择器进行一次性更新。
* 与 **REDIS_DATABASE_URI** 连接的 Redis 集群部署现在从 URI 方案中获取 TLS：使用 `rediss://` 启用 TLS，与独立 Redis 相同。现在，仅当集群从 `REDIS_CLUSTER_DATABASE_URIS` 播种时，`REDIS_CLUSTER_USE_SSL_CONNECTION` 设置才适用。设置 `redis.external.cluster.tlsEnabled` 和 `connectionUrl` 的自托管 Helm Chart 用户应切换到 `rediss://`，因为 `nodeUris`、`password` 和 `tlsEnabled` 在 Helm Chart v0.18 中已弃用，并在 v0.19 中得到支持。
* 在 LangSmith Azure 上，`langgraph deploy --remote` 现在上传您的源 tarball 并为您构建它，`langgraph deploy` 现在在本地构建并推送您的映像。较旧的 LangGraph CLI 会收到一条消息，要求您在任一命令生效之前进行升级。
* 现在加载部署日志和构建日志以在 Azure LSD 上进行部署。以前，“日志”选项卡会返回错误。构建日志还显示 Azure 构建，包括已运行的构建。* Azure 部署创建现在显示 GitHub 连接和存储库选择器，而不是普通的存储库 URL 字段。
* Azure 部署现在每五分钟收集一次计算和数据库使用情况，并报告每小时总计以进行计费。未报告`2026-10-27T00:00:00Z`之前的使用情况。
* 启用队列后，托管 Deep Agents 现在可在 GCP 和 Azure BYOC 数据平面上使用。代理修订、部署工作人员、触发器服务器和代理身份验证 OAuth 回调现在到达您的数据平面端点，并且触发器和通道 API 在直接路径和图表派生路径上公开。
* 使用 `internal_docker` 推送映像的部署现在将其映像存储库存储在部署的工作负载区域中，因此从 CLI 推送的映像位于部署旁边。下次请求推送令牌或开始构建时，现有部署将移至区域存储库。
* 当使用 `http.disable_webhooks` 禁用 Webhook 时，您的运行和 cron 不再解析或存储您发送的 `webhook` URL，并且唯一字段为 `webhook` 的 cron PATCH 将返回 422，表示 Webhooks 已禁用。* 运行尝试和消耗现在存储在 Postgres 中，因此当 Redis 重新启动或在重试之间删除计数器时，您的运行不再丢失重试计数。在推出期间，活动运行的运行时间可能会超过分配的失败重试次数。
* 省略 `step` 的部署的指标请求现在选择一个每个系列返回大约 60 点的步骤，最少需要 60 秒。例如，30 天的查询不再因 502 错误而失败，7 天的查询返回 10080 秒间隔而不是每分钟一个点。
* 部署现在将 `LANGSMITH_ENDPOINT` 设置为与 `LANGCHAIN_ENDPOINT` 相同的值，因此仅读取 `LANGSMITH_ENDPOINT` 的应用程序代码会将跟踪发送到正确的区域。您现在可以在云 SaaS 部署上设置`LANGSMITH_ENDPOINT`，并且您自己设置的值仍然优先于默认值。
* Studio 现在在图表中的每个工具节点上显示扳手图标和工具计数，并用悬停卡列出节点运行的每个工具。当工具运行时，节点旁边的徽章会为 Python 和 JS 代理命名它们。
* 代理服务器映像和用户图依赖项现在接受 redis-py 8.x，因此您的图可以安装 redis-py 8，而不会出现版本冲突。* 运行现在在其元数据中包含一个 `langgraph_graph_load_ms` 值，显示加载图表所需的时间。您可以在 LangSmith 跟踪中对其进行过滤，以查找缓慢的图形加载。对于不是由工厂创建的预构建图，该值接近 0。
* 您可以在 BYOC AWS 配置中设置 `systemNodeGroup.releaseVersion`，以将 EKS 选择的系统节点移动到已修补的 AMI 版本。系统节点现在也遵循集群的 Kubernetes 版本，因此它们在 EKS 升级期间在控制平面之后进行升级。
* AWS 上的自带 VPC 数据平面现在可以将数据库放置在您的应用程序子网中。如果您的 VPC 没有专用数据库子网，请将 `byovpc.private_db_subnet_ids` 设置为与 `byovpc.private_app_subnet_ids` 相同的 ID。公共子网仍必须与其他层不同。
* GCP 数据平面现在允许自动配置节点最多使用 512 个 vCPU 和 2048 GB 内存，而之前的上限为 96 个 vCPU 和 384 GB。完整的 LangSmith 安装的滚动更新不再因旧上限导致的 Pending Pod 错误而失败。
* 新配置的 AWS BYOC 数据平面现在以更大的默认 CPU 和内存分配启动其后端和侦听器服务。现有数据平面保留其配置的资源。* 美国控制平面上的 GCP BYOC 数据平面现在可以在 **us-west1** 中运行。客户在创建数据平面时可以选择该区域。
* 当管理员启用该设置时，自托管数据平面现在可以使用 `dev_zero` 和 `dev_free_zero` 运行规模至零部署。从没有 `deployment_type` 的映像创建的部署仍然保持非零值。
* 一旦您的工作区启用了网关并允许使用 Google 表格，您的代理现在可以通过 LangSmith 工具网关加载 Google 表格。该代理直接读取电子表格，并且每个表格编辑（例如写入范围、添加表格或创建图表）都会在运行之前等待您的批准。仅当您要求时，连接表格才会启动 Google 登录。
* 线程存储端点`GET /threads/{id}/storage`现在返回SQLite部署上线程的存储使用情况，与Postgres匹配。

＃＃ 引擎* 现在可以撤消从问题中删除引擎证据跟踪的操作。单击“从问题中删除跟踪”提示框或灰色卡片本身上的“撤消”，将跟踪及其原始原因放回到问题上。撤消删除也会将其拒绝从问题历史记录中恢复，因此引擎不会将删除视为更正。
* 引擎现在记录它为每个问题跟踪引用的反馈键，问题详细信息列出了这些键及其跟踪计数。单击某个键将打开引用该键的最新跟踪。现在，通过 API 将运行链接到问题会返回存储的链接，包括任何 `triggering_feedback_keys`。
* 现在，BYOC 数据平面的引擎默认关闭，直到您在每个数据平面上启用它为止；未设置的引擎设置不再继承您的LangSmith云设置，并且现有的显式选择保持不变。
* 引擎现在可以在没有静态 API 密钥的情况下调用 LangSmith 的 LLM 身份验证代理后面的模型网关。设置 `ENGINE_GATEWAY_AUTH=llm_auth_proxy` 让每个运行的引擎创建自己的短期令牌。将其与 `ENGINE_GATEWAY_API_KEY_FILE` 一起设置是一个配置错误，并且 `GO_ENDPOINT` 必须显式设置。

## 网关* 自定义 **网关** 工作区角色现在仅授予 `gateway:invoke` 和 `workspaces:read`。应用 Terraform 配置时，分配此角色的现有服务密钥将失去已删除的权限，因此请确认您的密钥不依赖于创建运行或项目、管理模型价格、批量导出数据或读取代理身份验证连接。
* 现在，您可以将 LLM Gateway 策略针对特定代理、一个或多个环境中的每个代理或一个环境中的一个代理。支出上限、速率限制、模型访问和防护适用于您在工作区中选择的代理。使用 **agent_id** 和/或 **agent_environment** 匹配器设置 **workspace_id** 匹配器，使用 `LOCAL`、`DEVELOPMENT`、`STAGING` 或 `PRODUCTION` 作为环境。
* 模型配置上保存的 max-token 和 Reasoning-effort 默认值现在适用于网关请求，因此省略这些设置的请求将使用您保存的值。请求中的显式值仍然优先于保存的默认值。* 网关使用情况报告现在显示输入、输出和总代币计数以及支出，并在鼠标悬停时提供精确计数，以便您可以使网关使用情况与跟踪项目保持一致。对于模型故障，还会显示缓存的令牌份额。
* 现在，您可以通过在模型字段中将其名称写入 `<resource>/<deployment>` 来调用工作区中的第二个 Azure 资源，例如 `ai-gateway-uat-eastus2/gpt-5.4`。每个资源都使用自己的 API 密钥，存储为名为 `AZURE_FOUNDRY_API_KEY_<RESOURCE>` 的工作区机密，并且对未知资源的请求返回 400，指定要添加的机密。现有的 `azure/<deployment>` 型号与以前一样工作。
* 您现在可以在后备链的 **高级** 部分中打开模型冷却时间。当模型失败次数达到您设置的次数时，您的网关会在您选择的冷却时间内跳过该模型，并且始终会尝试链中的最后一个模型。
* 网关跟踪现在在新的 `gateway.agent_proven_by` 元数据字段中记录代理是否通过代理徽章或其 API 密钥进行验证。在您设置 `AGENT_AUTH_BADGE_PUBLIC_JWKS` 之前，徽章检查将处于关闭状态，并且网关策略可以在 `agent_proven_by` 字段上进行匹配。
* 工作区 MCP 服务器列表现在每页显示十个服务器，其下方带有分页控件，因此 **内置工具** 位于页面顶部附近。* BigQuery 工具服务器现在包括 `bigquery_query_read_only`，它运行一个只读 GoogleSQL SELECT 查询。支持嵌套 SELECT、CTE、联接和联合。多语句脚本和写入语句在运行之前会被拒绝。
* 工具包现在有一个针对具有多种工具的代理的搜索模式。将 `?mode=search` 添加到工具包的 MCP URL，`tools/list` 返回三个工具：`search_tools` 查找匹配的工具，`get_tool` 返回一个工具的定义，`call_tool` 在对照架构检查其参数后运行工具。直接通过名称调用工具仍然有效，并且默认的 `full` 模式保持不变。

## 沙箱* 沙箱使用情况现在显示 CPU（vCPU 小时）、内存（GiB 小时）和存储（GiB 小时），而不是美元估算值，每日图表按工作区或资源分组，热门资源按三个指标中的任何一个进行排名，以及单个资源的 CSV 导出。现在，当某些每小时样本丢失时，存储总量会保留记录的测量值，并且没有存储测量值的日子会显示为间隙。
* 非持久性沙箱现在可供所有租户使用。创建沙箱时将`persistent`设置为`false`，以获得一次性沙箱，其写入在停止时被丢弃。省略 `persistent` 的创建将保持持久性，并且将 `persistent: false` 与 `preserve_memory_on_stop` 组合或快照捕获仍会被拒绝。
* 沙盒代理规则现在可以使用 `rewrite` 规则将 HTTPS 请求重写到不同的目标。设置 `host` 将匹配的请求发送到 HTTPS 目标，或设置 `sandbox` 和 `port` 通过现有沙箱链接将它们发送到工作区中的另一个沙箱。使用 `credentials` 选择是剥离传入凭证标头（默认）、编辑还是保留。* 代理支持的 AWS 角色规则现在接受 `session_tags`，因此您的角色策略可以使用 `${aws:PrincipalTag/...}` 确定每个沙箱的范围，而不会在您添加挂载时达到 2,048 个字符的会话策略限制。标签在创建时固定，并且您的角色的信任策略必须允许 LangSmith 主体使用 `sts:TagSession`。
* 批量删除沙箱现在会跳过编辑范围之外的任何沙箱，将其报告为`sandbox not found`，而不是删除它。您可以编辑的沙箱仍会被删除。
*“指标”选项卡上的沙箱内存历史记录现在会报告来宾 RAM，因此读取其共享基础的覆盖沙箱不再显示高于其配置限制的内存。覆盖沙箱主机升级前记录的内存历史记录将被清除。
* 沙箱现在可在新的 Azure BYOC 数据平面上使用。沙箱在具有自己的工作负载标识的专用节点上运行，并且您的数据平面将沙箱文件存储在其自己的 Blob 存储中。
* 命令历史记录现已在欧盟、亚太地区和 AWS 生产区域的沙箱中提供。您的沙箱捕获命令历史记录，经过身份验证的历史记录端点将返回它以进行列表、详细信息和输出读取。* Go SDK 现在通过 `Run` 上的新 `Argv` 字段在没有 shell 的情况下在沙箱中运行命令，并且 `Timeout` 字段现在设置您请求的超时，而不是回退到服务器默认值。
* 当沙箱运行时落后于或领先于控制平面的发布时，或者当沙箱主机停止报告时，自托管 LangSmith 安装现在会向组织管理员和操作员显示一个横幅，并且横幅会指定要更改的设置。
* 沙盒浏览器已推出测试版。浏览器是一个沙箱，运行一个持久的 Chrome，您可以保持登录到您的网站并将其借给您的代理。每个附加的沙箱都通过 Chrome DevTools 协议驱动自己的窗口，您可以在 LangSmith 中观看每个窗口，接管一个窗口来登录或输入详细信息，然后将其交还。重新启动后登录仍然有效。通过 `/v2/sandboxes/browsers` API 或 Go SDK 管理浏览器，并通过每个附件的 `api_cdp_url` 连接沙箱外部的客户端，例如笔记本电脑上的 Playwright。 [Learn more](/langsmith/sandboxes)。

＃＃ 行政* 具有自定义角色的组织成员无法再对组织管理员或操作员进行降级、删除、重命名或重置密码。只有组织管理员可以管理组织管理员，管理员和操作员可以管理操作员并重置其他用户的基本身份验证密码。
* 现在，您可以在创建或编辑组织查看器或受限组织时将其分配给工作区范围的服务键。工作区访问仅限于您选择的工作区。
* 没有规则：更新权限的调用者现在会看到屏蔽为 \*\*\*\*\*\*\*\* 的运行规则 Webhook 标头值，而不是真实凭据，并且将屏蔽值保存回规则会返回 400 错误，而不是覆盖存储的机密。
* 管理员现在可以使用创建标签权限上的 ABAC 拒绝策略来限制新数据集、项目、实验、提示和沙箱上的特定标签键。编辑者在创建这些资源时仍然可以应用所有其他标签。创建带有标签的沙箱现在需要 sandboxes:tag-on-create 权限，而不是workspaces:resource-tags:manage，因此编辑器和部署运行时密钥可以在创建时标记沙箱，除非拒绝策略限制密钥。* 现在，您可以在输入完整的策略名称进行确认后从策略表中删除访问策略，如果删除失败，策略将保持不变并显示错误。您还可以在创建策略时添加角色，以及在现有策略的详细信息中附加或删除角色。
* 您现在可以检索访问策略支持的资源和权限对的列表，以便您可以构建仅提供有效选择的策略编辑器。只有具有 ABAC 权利的组织经理才能调用新的 `/api/v1/platform/orgs/current/access-policies/catalog` 端点。
* 团队现在可在公共 LangSmith REST API 中使用，具有 17 项用于管理团队、成员、工作区授权和访问策略附件的操作。启用的组织不再需要团队设置页面的推出覆盖。
* 工作空间选择器根据其数据平面名称和区域对工作空间进行分组，其中 LangSmith 云工作空间位于单独的组中。搜索匹配数据平面名称和区域以及工作区名称和 ID。* 具有 `organization:read` 的组织成员现在可以在工作区选择器中选择数据平面，而无需基础设施读取访问权限。选择器仅显示您可以访问的数据平面和工作区，并且它仍然会回退到旧后端的完整列表。
* 模型价格等级现在可以通过上下文长度来定义：您的工作区可以通过 `/api/v1/model-price-map` 设置模型价格的 `prompt_tokens_above` 阈值，并且等级按照标准行旁边的阈值进行定价。
* 组织管理员现在可以在邀请成员时上传电子邮件地址的 CSV，并且当您的列表超过剩余席位或 500 个邀请限制时，邀请表单会显示清晰的警报，其中包含要删除的号码。
* 没有存档卡的付费组织现在会在计费页面上看到“无存档付款方式”消息和 **设置计费** 按钮。添加卡会保留您当前的计划，并且当没有可删除的卡时，开发者组织将不再看到“删除付款方式”操作。
* 通过远程 MCP 服务器连接的代理现在可以创建、更新和删除自定义模型价格，并按 `provider` 过滤模型价格表，以便您可以按照自己的协商价格为模型定价。* 现在，您可以使用 `--id` 标志作为工作区 ID，通过 `langsmith workspaces retrieve`、`langsmith workspaces update` 和 `langsmith workspaces delete` 从 LangSmith CLI 检索、重命名和删除工作区。删除在运行之前仍然要求确认。
* 自定义应用程序编辑器现在会在您离开编辑模式时放弃未部署的更改：重新打开编辑器会加载应用程序的最新部署版本，并且退出对话框会如此说明。

## 修复和改进

> [手风琴] 显示所有修复
>
> * LangSmith 和 Fleet 中的折叠侧边栏再次提供工作空间切换功能，因此您无需展开导航即可更改工作空间。
> * 在没有 PgBouncer 的自托管安装上获得几页结果后，代理列表请求不再失败并出现 500 超时。对于拥有多个代理的租户，现在向 `GET /api/v1/agents` 发出的请求会在正常响应时间内返回。
> * 当您从跟踪项目添加评估器时，在线评估器预览现在默认显示完整跟踪。以前，模板卡可以在单个内部步骤上打开预览，并且评估者测试对该步骤进行评分。新的评估器现在从 **仅顶级跟踪** 过滤器开始。> * 引擎在放弃之前重试失败的存储库克隆一次。如果重试也失败，您的扫描将在本次运行中报告连接的存储库不可用，而不是将其视为已断开连接，并且运行元数据会列出失败的存储库 URL。
> * 实验批次在超时、速率限制、服务器错误或连接丢失后不再重新发送请求，因此运行和模型调用不会重复。现在，批处理启动后发生的错误将停止进一步重试并报告为失败。
> * 修复了 Playwright 的浏览器驱动程序和其他从工作线程启动的子进程无法在 LangSmith 部署上启动的问题。子进程现在从部署的工作线程正常启动。
> * 在您拒绝或取消工具网关连接后重试的工具调用现在会返回一个错误，指出您未连接的服务器的名称，而不是要求您再次连接同一帐户。> * 从层溢出 Firecracker 的 pmem 窗口的快照创建沙箱失败，并出现“无法创建 pmem 设备”和 500 错误。现在，分层捕获会在窗口溢出之前压缩沿袭，并且从无法在任何主机上启动的快照创建的内容会被拒绝，并出现报告快照大小的 422 错误。
> * SSO 登录后显示为过期的邀请链接现在提供 **切换登录方法** 或 **切换帐户**，这将使您退出并返回到邀请，以便您可以使用受邀电子邮件登录。
> * 线程中失败的根运行详细信息现在显示其错误状态和错误预览，而不是显示为成功。
> * 返回 `0` 或 `False` 的代码评估器现在将该分数记录为反馈，而不是丢弃它。返回不可用值的评估器现在会显示错误并解释原因，而不是让运行不得分。
> * 标签创建和更新的提示 webhook 传送现在将 `created_at` 作为 RFC 3339 UTC 时间戳发送，例如 `2026-10-19T14:35:00Z`。严格解析时间戳的接收者不再拒绝这些交付。> * 当延迟、令牌或成本 p99 查询超时时，大型项目的引擎扫描不再中止。扫描完成后会显示错误和基线跟踪，并且代理会被告知缺少哪个异常层。
> * 当部署停止响应时，部署页面不再无限期地保持在加载状态。 **Assistants** 和 **Threads** 表现在会在 30 秒后超时，显示 **部署未响应**，并继续重试，直到部署应答。
> * 将免费组织升级为开发人员后，您首次购买 Gateway 积分不再失败，并显示“您的组织未设置为购买 Gateway 积分”。该对话框等待升级应用，显示“完成升级”横幅，并自行完成购买。
> * 快照现在已就绪并在同一步骤中获得其标签，因此在快照显示就绪后立即由 name:tag 创建的框不再返回 404 `snapshot "<name>:<tag>" not found` 错误。其标签被命名规则拒绝的构建现在会立即失败并且不会重试。
> * 带有 LangSmith 徽标的入职电子邮件和邀请电子邮件现在再次发送。此前，他们未能发送并导致徽标丢失。> * 在 `updateRun` 或 `RunTree` 补丁上作为 `attachments` 传递的文件现在随运行一起存储在 JavaScript SDK 中，而不是默默地删除。
> * 评估者表现在显示适用于每个 LLM 规则的支出限制，包括规则首次进行评估者调用后组织的默认每周限制。没有自身限制的规则不再在评估者页面和项目的 **评估者** 选项卡中的 **每周限制** 和 **支出限制百分比** 下显示 N/A。从不调用评估器模型的规则（例如代码评估器）仍然显示 N/A。 `effective_spend_limit` 字段在规则响应中返回。
> * 连接 GitLab 令牌和计划的令牌轮换现在适用于将令牌生命周期限制在一年以下的实例。轮换周期逐渐减少为 180 天、90 天、60 天、30 天、14 天、7 天和 2 天，并保持实例接受的最长生命周期。之前在上限降低后每 15 分钟就会失败的代币现在会在下一次扫描时轮换。

**2026 年 10 月 19 日至 26 日**

## 亮点* **所有工作区的新侧边栏**：新侧边栏现在出现在每个工作区中并取代旧侧边栏。侧边栏顶部的组织和工作区菜单取代了 LangSmith 字标和产品切换器，因此您可以从一个位置切换组织和工作区。自定义字标徽标不再出现在侧边栏中；上传自定义组织头像以对其进行品牌化。 [Learn more](/langsmith/navigate-agents)。
* **使用 Reference_outputs 创建示例**：API 以及 Python、JavaScript、Go 和 Java SDK 现在使用 `reference_outputs` 在您创建示例（包括批量创建示例）时设置预期输出。 `outputs` 仍可用作已弃用的别名，但在同一请求中同时发送 `reference_outputs` 和 `outputs` 会被拒绝。现有代码继续工作，响应、更新和分段上传仍然使用`outputs`。 [Learn more](/langsmith/manage-datasets-programmatically)。* **存储拒绝不明确的命名空间标签**：图表中的存储操作现在拒绝空或包含 `.` 的命名空间标签，与 HTTP 存储 API 已应用的规则相同。以前，诸如 `"tenant.bob"` 之类的标签与命名空间 `("tenant", "bob")` 处理相同的项目，因此从不受信任的输入构建命名空间的图形代码可以读取、覆盖或删除另一个命名空间的项目。此类调用现在会返回无效输入错误，代理服务器 0.16.2 和 0.15.5 中也已修复此问题。 [Learn more](/langsmith/agent-server-changelog)。
* **组织范围内的批量导出创建限制**：LangSmith 除了现有的每个工作区限制之外，云现在还限制组织中所有工作区的批量导出创建：默认情况下，每个组织每小时 1,000 个创建和 1,000 个活动计划。当组织超出限制时，`create_bulk_export` 返回 429 响应，并使用 `Retry-After` 标头表示每小时限制。现有计划自动创建的导出不计入每小时总数，因此运行计划永远不会被阻止。 [Learn more](/langsmith/data-export)。

## 追踪* `langsmith` CLI 现在包括 `threads query`、`threads stats`、`threads aggregate-stats`、`threads share`、`traces query`、`runs create`、`runs ingest-batch`、 `runs get-url`、`runs share`、`public runs retrieve` 和 `public runs query`，因此您可以搜索线程和跟踪、写入运行并共享它们，而无需直接调用 API。
* 过滤运行树现在在活动过滤器下方有一个 **完整树** 或 **仅匹配** 开关，因此您可以保持完整跟踪层次结构可见，并突出显示匹配运行。仅匹配仍为默认值。
* 您的跟踪工具提示和线程摘要现在显示基于缓存读取令牌作为输入令牌的份额的**缓存命中率**，并且线程摘要将其显示为百分比。当您的模型报告零缓存读取时，缓存命中率显示为 0%，而当未报告使用情况时，缓存命中率会隐藏。
* 轨迹现在会保留您在 URL 中的阅读位置：重新加载或共享线程链接会在您正在阅读的转弯处打开消息并运行，并且“详细信息”上的“返回轨迹”按钮可让您返回到该消息。
* 当跟踪存储繁忙时，批量导出分区不再在几分钟内失败。被拒绝的分区现在会等待并再次运行长达 2 小时，而不会耗尽重试次数。* 现在，您可以在运行中打开 **共享** 菜单，然后选择 **复制 URL** 将链接复制到当前视图，而无需公开运行。
* 现在，您可以通过将 `min_feedback_modified_at` 和 `max_feedback_modified_at` 传递到 `POST /v2/traces/query`（`/v2/runs/query` 已经支持的反馈窗口）来根据反馈修改时间来过滤跟踪。该界限适用于`trace_filter`或`tree_filter`中的反馈条件，因此每个请求必须至少包含一个反馈条件，例如`eq(feedback_key, "correctness")`。
* 现在，您可以通过发送 `metrics` 数组而不是 `metric`，在一次调用 `/v2/runs/analytics` 中请求最多 10 个令牌和成本字段的总和、平均值、最小值、最大值或百分位数聚合，因此您不再需要为每个指标运行一次相同的查询。
* LangSmith MCP `query_runs` 和 `fetch_runs` 工具现在默认返回 `app_path`，因此代理可以直接链接到 LangSmith UI 中的规范运行页面，而不是从运行 ID 构建跟踪 URL。
* 现在，您可以拖动表格列标题对列重新排序，并且顺序会保存在每个浏览器中的每个表格中。将鼠标悬停或聚焦标题以显示其左侧的夹点，或使用列菜单中的**向左移动**和**向右移动**。* 全局搜索现在允许您使用搜索页脚中新的 **按当前代理过滤** 切换来搜索所有代理，并且在按代理过滤时包含沙箱。
* 代理注册表 CRUD 现已在 Go、Java、JavaScript 和 Python SDK 中提供，因此您可以使用类型化对象和 `client.agents` 服务创建、检索、列出、更新和删除代理。
* 使用 Python、JavaScript、Go 或 Java SDK 创建代理不再需要`source_type`；如果省略，它现在默认为`EXTERNAL`，因此您的端点托管代理无需额外配置即可注册。
* 您可以要求显式创建代理以在工作区中进行跟踪，因此跟踪和跟踪项目不再隐式创建代理；仅将痕迹发送给您在 `POST /api/v1/agents` 注册的代理。工作区管理员可以使用工作区设置 API 中的 `require_explicit_agent_creation_for_tracing` 字段打开此功能，并且从跟踪创建代理的请求将被拒绝并显示 403 错误。* 代理现在记录所有者：新代理将分配给创建它们的用户，并且所有者显示在“所有代理”表的 **所有者** 列和代理概述页面上。工作区管理员可以从代理操作菜单中更改所有者，并且 `PATCH /api/v1/agents/{agent_id}` 上的 `owner_id` 字段可以设置或清除它。

## 提示和游乐场

* LangSmith Chat 的模型选择器现在提供 Sonnet 5.5、Opus 5.5、GPT-6.1 Sol、GPT-6 Luna 和 Gemini 3.8 Flash，Sonnet 5.5 是新聊天的默认版本。 Sonnet 5、Haiku 4.5 和 GPT-5.6 Terra 已从选择器中删除，您保存的模型配置仍然有效。

＃＃ 反馈* 反馈现在可以通过新的 `feedback_config_id` 字段记录其写入的反馈配置的 ID，并且服务器会拒绝不属于工作区中相同反馈键的 ID。
* 您现在可以使用 `langsmith feedback retrieve`、`langsmith feedback update`、`langsmith feedback delete`、`langsmith feedback tokens create`、`langsmith feedback tokens update` 和 `langsmith` CLI 读取、编辑和删除运行反馈、创建和更新反馈令牌以及删除反馈配置`langsmith feedback configs delete`。已弃用的 `langsmith feedback "<note>"` 别名已删除，因此请使用 `langsmith report` 提交注释，并使用 `langsmith feedback` 管理现有反馈。
* 创建反馈标签现在会拒绝已在同一位置使用的键，例如队列标题、队列审核视图或运行的反馈，并显示消息“此反馈标签已在此处使用”。队列也不能使用列出相同键两次的标题来保存。
* 您可以使用 `isEnforced` 或 `is_enforced` 从 JS 和 Python SDK 创建密钥的强制反馈配置，这需要工作区管理员拥有 `feedback-configs:manage-enforced` 权限。创建配置不再改变键的乐谱方向，除非您通过`isLowerScoreBetter`或`is_lower_score_better`。* 通过 JS SDK 使用 `traceId` 创建的反馈现在会与您的运行一起批处理并在后台发送，因此 `createFeedback` 会立即返回。拨打`awaitPendingTraceBatches()`等待送货； `extendTraceRetention: false`的反馈仍然直接发布到`/feedback`。

## 数据集和实验

* `langsmith` CLI 现在包括用于比较实验、数据集共享、分割、克隆和版本标记的命令。运行 `langsmith datasets retrieve-version` 按时间或标签读取版本，运行 `langsmith datasets versions retrieve-diff` 比较两个版本，运行 `langsmith datasets update-tags` 将标签移动到版本。
* 现在，您可以通过将 `exclude_default_fields=true` 传递到 `GET /api/v1/examples` 并结合 `select` 来列出仅包含您选择的字段的示例，以便 `select=id` 仅返回示例 ID，而无需输入或其他默认字段。当省略该标志时，默认响应不变。 Python、JavaScript 和 Go SDK 通过 `list_examples`、`listExamples` 和 `ExampleListParams` 公开了这一点。

## 评估者* 轨迹评估者现在可以对每个对话的缩短版本进行评分。打开评估器编辑器中轨迹源下的 **Compacted** 开关，评估器在运行和测试时都会收到缩短的消息。
* 您的 TypeSafe 和 TypeSafe 兼容评估器现在可以从模型配置中的 **Extra Headers** 字段发送额外的请求标头，例如 `TypeSafe-Danger-Zone-Long-Context`。以前达到上下文限制的长线程现在可以在启用 beta 长上下文选项的情况下进行评分。
* 沙箱评估器**测试**结果现在在可扩展的错误详细信息中显示完整的评估器回溯，因此您可以看到哪个评估器函数和行失败。超过 64 KiB 的回溯在中间被缩短并标记为已截断。
* 您现在可以使用 `langsmith online-evaluators create`、`update` 和 `spend` 从 `langsmith` CLI 创建、更新和检查在线评估者的支出。通过 `langsmith evaluator list`、`get` 和 ⟦T1384​​⟧ 仍然可以列出、读取和删除求值器。* 代码评估器现在可以对整个线程进行评分。为代码评估器规则选择“**线程**”，打开“**启用高级功能**”，并定义 `evaluate(ctx)`。将评估器的输入设置为 `thread`、`all_messages`（默认值）、`human_ai_pairs` 或 `first_human_last_ai` 以选择它接收的对话视图。每个线程得到一个分数。 [Learn more](/langsmith/online-evaluations-code)。

## 部署

* 您的审核表单现在显示用于人机循环中断的决策选择器，因此您可以选择批准、编辑、拒绝或响应，并仅填写该决策的字段，并且单决策中断不再让您手动键入决策类型。聊天中的每次调用工具批准使用相同的批准、编辑、拒绝和响应卡，一次调用一个工具调用，长的决策描述在“显示更多”按钮后面开始缩短。
* `GET` 和 `POST /threads/{thread_id}/history` 现在接受 `select` 参数，该参数仅返回每个状态的命名字段，例如 `tasks` 或 `checkpoint`，或状态值的单个键，例如 `values.messages`。未知字段和没有键的 `values.` 会返回 422 错误，因此您可以请求客户端从每个历史记录条目中读取的内容。* Studio 的右侧交互和跟踪面板现在可以通过 **隐藏侧面板** 隐藏，并通过 **显示侧面板** 再次显示，并且当您在图表和聊天之间切换或重新加载页面时，它会保持隐藏状态。显示它会恢复您之前的宽度。
* Studio 聊天首先列出您最近更新的线程，因此当运行开始或结束时，线程会移至顶部，而不是停留在列表底部。
* 不使用 `trace_storage` 值创建的新 AWS 数据平面现在将跟踪存储在 SmithDB 而不是 ClickHouse 中。要保持 ClickHouse 默认值，请在 `POST /orgs/current/data-planes` 请求中将 `trace_storage` 设置为 `CLICKHOUSE`。现有数据平面保留其当前的跟踪存储。
* 现在，对于每个 MCP 协议修订版中您的 CORS 设置不允许使用 `Origin` 标头的请求，MCP 端点都会返回 HTTP 403，从而阻止 DNS 重新绑定攻击。 `http://localhost` 等环回源仍然允许，因此请在 `CORS_ALLOW_ORIGINS` 或 `CORS_CONFIG` 中列出基于浏览器的 MCP 客户端的源。* 现在，您可以使用新的终止开关立即停止部署上的每个正在进行的运行，默认情况下，工作区管理员和具有 `deployments:cancel-runs` 权限的自定义角色可以使用该开关。按“停止”将返回操作的进度并持续更新，直到所有目标运行都停止，并且在页面重新加载后最新的操作仍然可见。
* JS 图现在可以通过将 `langgraph_api:url` 上下文变量作为 `apiUrl` 传递，使用 SDK 客户端调用自己的部署，包括在自定义身份验证下，其中调用以开始运行的用户身份运行。
* 现在，当您使用 **使用现有 IAM 角色** 创建 AWS 数据平面时，您可以输入自定义 IAM 角色名称和自定义 Karpenter 实例配置文件名称，以便数据平面使用 BYOIAM Terraform 模块输出中的名称。在**高级设置**下设置它们，并且仅当`byoiam.is_enabled`为`true`时才接受名称。
* 托管 Deep Agents 现已在 AWS BYOC 数据平面上启用，并且 `/api/v1/triggers` 和 `/api/v1/channels` 下的触发器和通道端点将路由到触发器服务器，因此您的通道和触发器请求将到达它，并且代理修订可以通过公共数据平面 URL 读取 Context Hub。* Azure 上的生产部署现在拥有自己的私有托管 PostgreSQL 数据库，该数据库会在每次部署时自动配置，并且您可以在更改数据库层时调整其大小。
* **监控**选项卡中的部署指标图表现在加载到 Azure 部署上，显示部署的 CPU、内存、重新启动、副本、请求、延迟和运行队列。超过 32 天的 Azure 指标请求将缩短至最近 32 天。
* Azure BYOC 数据平面现在通过 Azure 专用链接到达LangSmith 控制平面，因此您的数据平面将其 API 和检测信号流量发送到 VNet 内的专用终结点，同时您的应用程序保持相同的主机名。 LangSmith 自动批准端点连接，HTTPS 请求可能会失败或超时，直到批准完成。
* 您的 Azure BYOC Redis 连接现在验证集群分片的证书主机名，因此 Redis 启动不再依赖于跳过该检查。* 具有一个数据库和身份验证以及 BYOC 数据平面的自托管安装现在可以自动将现有跟踪项目和实验迁移到代理平台代理。迁移将保持关闭状态，直到您将 `AGENT_PLATFORM_MIGRATION_ROLLOUT_ENABLED` 设置为 `true`，并且每个 BYOC 工作区在经过验证后会向控制平面报告准备情况。
* 私有模式下的 AWS BYOC 数据平面现在可以通过将 `spec.ingress.customerManagedDns` 设置为 `true` 来跳过 Route53 私有托管区域和 apex 记录，这需要 BYO VPC。将您自己的 DNS 指向内部 NLB 的入口主机名，并且您的数据平面就绪状态将不会等待 Route53 记录。
* 捆绑操作员上的自托管部署现在可以通过部署设置管理额外的 ServiceAccounts 和 SecretProviderClasses，并使用 YAML/JSON 编辑器和 SecretProviderClasses 的 Secret 挂载路径。
* 当设置`LANGGRAPH_THREAD_HISTORY_MAX_STATE_BYTES`时，线程历史记录响应现在受到大小限制：历史记录返回最新状态并在超出限制的条目之前停止，因此大线程不再产生过大的响应。该变量默认关闭。* 队列工作线程现在可以在可以启动的运行上进行扩展：队列自动缩放程序对正在运行的运行进行计数，加上每个线程在 10 分钟内到期且没有任何运行的待处理运行，因此在其线程上正在运行的运行后面等待的运行不再添加队列 Pod。
* 使用 `langgraph dev` 的本地运行不再向 LangSmith 报告使用情况，因此不再按自托管费率计费。从已发布的映像构建的部署会像以前一样继续报告。

## 引擎

* 现在，您可以使用服务帐户令牌在 **设置 > GitLab** 中连接 GitLab 实例，然后将 GitLab 项目与 GitHub 存储库一起添加到引擎板。扫描、修复和合并请求审查适用于 GitLab 项目，合并修复的合并请求即可完成其问题。

## 网关* 模型后备链现在接受可选的 `ejection` 块以及 `failure_threshold` 和 `cooldown_seconds`。当候选者在窗口内失败链的触发条件达到阈值次数时，您的网关会在冷却期内跳过该候选者并移至下一个候选者，因此重复的提供者失败不再减慢每个请求。
* 现在，您可以使用工作区 **DEEPINFRA_API_KEY** 通过 LLM 网关将请求路由到 Deep Infra，使用`/deepinfra/v1/chat/completions` 的聊天完成或`/deepinfra/v1/messages` 的Anthropic 消息，并将 Deep Infra 设置为后备提供商。
* 您的“使用情况”选项卡现在可以通过“细分依据”中的新“自定义维度”选项按任何 `X-Gateway-*` 标头细分支出，默认为 `X-Gateway-Service`，无需支出政策即可使用。更改标题名称会更新图表和 URL，因此共享链接保持相同的分组。
* 使用部署的服务密钥（包括预览部署）进行身份验证的 LLM 网关请求现在包括请求元数据和网关跟踪中部署绑定到的代理和环境，因此您可以按代理过滤网关策略和跟踪。* 单个请求的网关跟踪现在共享一个`gateway.request.id`，并且每次尝试都会记录其在回退链中的位置、提供程序调用之前的网关开销以及失败的回退所花费的时间，因此您可以对请求的尝试进行分组并查看其延迟的去向。
* 超出每月跟踪限制的网关跟踪现在将不包含其内容而存储，而不是被拒绝，并且跟踪元数据包括 `content_quota_exceeded: true`，以便您可以识别它们。
* 现在，您可以通过统一的 `/v1/systemone` 端点调用 OpenAI 决策模型，只需将 `model` 设置为 `openai/gpt-6-luna`，即可使用 OpenAI 的原生决策请求和响应格式，无需翻译。
* 对 Anthropic 和 OpenAI 的 BYOK 调用的跟踪现在包括一个 `provider_key_hint` 元数据字段，该字段显示密钥的编辑形式，因此您可以将每个跟踪与发出调用的密钥进行匹配，并将其与供应商账单进行协调。对其他提供程序的调用和对自定义端点的调用不会记录提示。
* 您现在可以注册私有 MCP 服务器并从中构建只有您可以查看和使用的个人工具包。添加 MCP 服务器或创建工具包时选择“**个人**”，并在“**工具**”下的“用户”选项卡上找到它们。* 工作区管理员现在可以通过将 `owned_by=any` 传递到 `GET /v1/managed-tools/servers` 来列出每个成员的个人 MCP 服务器，每个服务器都显示其所有者。调用它的成员会收到 403 响应。
* 新工具包默认为 **使用连接的工具**，因此包含配置文件中的服务器和您添加的服务器的工具包会从连接的服务器返回工具，而不会在缺少一个凭据时导致发现失败。
* 托管 MCP 服务器和工具包现在向支持 URL 引发的客户端发送连接所需凭据的链接，而不仅仅是需要重试的 428 响应。没有该支持的客户端将保留现有的 428 响应。
* 托管工具服务器列表现在显示每台服务器的 `credential_status`（`connected`、`needs_connect`、`needs_reconnect` 或 `unavailable`），以便您可以了解服务器何时需要您连接或重新连接以及代理身份验证何时暂时不可用。无论页面上有多少服务器，列表服务器也会进行固定数量的代理身份验证调用，因此列表加载速度更快。* 托管工具 MCP 服务器在重定向后不再将您的自定义凭证标头发送到不同的主机、端口或方案；跨源重定向现在失败并出现阻塞重定向错误，而同源重定向继续工作。重定向到另一个源的服务器必须在其最终源注册。

## 沙箱

* 现在，当主机耗尽时，沙箱会实时迁移到另一台主机，无需每个租户标志或每个沙箱选择加入。无法移动的沙箱（例如具有角色支持的 S3 安装的沙箱）仍处于暂停状态。沙箱暂停时正在运行的请求可能会失败，并出现 409 `Sandbox closed the connection while the request was in flight.` 错误，并且 `extra_config.experimental.live_migration` 在创建时仍被接受但被忽略。
* 快照现在可以通过 `POST /api/v2/sandboxes/boxes/{name}/snapshot` 上的新 `include` 参数携带沙箱设置，因此从快照创建的沙箱从其挂载、代理配置、环境变量、资源、生命周期计时器和标签开始，除非创建请求设置它们。捕获持有文字秘密的`mounts`、`proxy_config`或`env_vars`需要`confirm_allow_snapshot_secret_values: true`，并且从不携带访问委托。* 服务 URL 和浏览器窗口链接现在可以嵌入到您用 `embed_origins` 命名的源上的 iframe 中，因此您的应用程序可以在其自己的 UI 旁边显示沙箱的开发服务器或浏览器窗口。使用 LangSmith 登录的查看者通过弹出窗口从框架内部登录，令牌模式链接返回一个 `embed_url`，使令牌远离服务器日志。
* 沙箱返回的重定向，例如将 `/` 发送到 `/login` 的服务 URL，现在会原封不动地到达浏览器并根据服务 URL 主机进行解析，而不是由平台跟踪。
* 更新、启动或停止沙箱现在需要运行时访问权限：沙箱的创建者或具有 `sandboxes:exec` 的角色。仅具有 `sandboxes:update` 且未创建沙箱的编辑者会收到 403 错误，并且他们的更改将不再保存或推送到主机。
* 沙盒现在允许每个 vCPU 最多 256 个并发 TCP 连接。超出限制的连接将立即关闭，并且新的连接将被拒绝，直到使用量下降。* 沙盒注册表列表现在支持在 `GET /api/v2/sandboxes/registries` 上使用 `page_size` 和 `cursor` 进行光标分页，因此当在请求之间添加或删除注册表时，您可以翻阅注册表，而无需跳过或重复结果。
* 私有 ECR 注册表现在使用启用了沙箱的 BYOC AWS 数据平面上的 IAM 角色进行身份验证。使用角色 ARN 注册 ECR 注册表，然后浏览其存储库并从该注册表中的映像构建快照。
* 现在可以成功启用在沙箱配置发布之前创建的 AWS 数据平面上的沙箱。以前，这些数据平面上的启用失败。
* 您现在可以通过 `langsmith sandboxes` 下的 `langsmith` CLI 管理沙箱注册表、浏览器、服务 URL 共享、快照查找和使用成本，包括 `sandboxes registries update` 与 `--new-name` 和 `sandboxes browsers attachments create` 与 `--window-name`。
* 在跟随视图中，浏览器窗口现在仅在指针停留在其边缘的箭头区域之一时保持静止并平移，因此页面不再随着指针的每次移动而滑动。

＃＃ 行政* 跟踪密钥现在会在代理服务器身份验证路由、OAuth 令牌路由、LLM 身份验证代理 JWT 路由和内部警报聚合路由上收到 403 Forbidden，因此它们无法再到达这些端点。在多部分运行摄取中，当批次的运行仍在摄取时，使用跟踪密钥发送的反馈将被丢弃，并且仅包含反馈的批次将返回 403 Forbidden。
* 跟踪密钥现在有自己的最长过期时间：管理员在 **设置** > **最长过期设置** 中设置 **跟踪密钥最长过期时间（天）** 限制，与服务密钥限制分开，新的仅跟踪密钥默认为该值并受该值限制。
* 现在，您可以在一个简化的表中管理 API 密钥，其中包含保存的列首选项、共享链接时持续存在的 URL 支持的过滤器以及包含每个匹配密钥的完整架构 CSV 导出。 “工作空间”列直接显示单个工作空间名称，或者当某个键跨越多个工作空间时打开可搜索列表，并且默认工作空间始终首先出现。* 您现在可以在 **设置** > **SSO 配置** 中编辑已配置 SSO 提供商的 SAML 元数据 URL 或 XML，而无需删除并重新创建配置。新元数据必须与当前配置具有相同的实体 ID。
* 使用 **OAuth 和 PKCE** 的自托管部署现在向组织管理员显示可忽略的警告，表明该方法已弃用并将在未来版本中删除，并提供指向使用客户端密钥切换到 OAuth 的迁移指南的链接。
* 在新体验上创建的工作空间现在可以从 **设置** > **常规** 切换到经典体验，然后再次切换回来。
* `langsmith` CLI 现在使用 `langsmith workspaces create` 创建工作区，使用 `langsmith settings list` 读取工作区设置，使用 `langsmith info list` 读取服务器详细信息，并使用 `langsmith product-feedback retrieve` 读取产品反馈。您还可以运行`langsmith auth signup`在浏览器中创建一个LangSmith帐户并登录CLI。
* 位于 `GET /v1/platform/workspaces/current/info` 的工作区信息端点现在返回一个 `dashboard_url` 字段，其中包含 LangSmith 仪表板的基本 URL，因此您不再需要从 API 主机名派生它。 `PATCH` 响应返回相同的字段。

## 修复和改进> [手风琴] 显示所有修复
>
> * 根据错误消息进行过滤的百分比错误警报现在报告正确的错误率，而不是 100%，并且警报预览将匹配错误除以同一群体中的所有运行。
> * 显示单个输出字段的实验比较计算列（例如 `outputs.response`）现在显示带有 **展开** 按钮的预览，而不是在尚未加载完整输出时显示“太大而无法呈现”错误。
> * 数字形式的分类反馈标签（例如 `1`）现在在您在注释队列标题或运行页面中选择它们后保持选中状态，而不是在保存后显示为未选中状态。再次单击选定的标签仍会将其清除。
> * 现在，从反馈弹出窗口中单击 **评估器跟踪** 将打开评估器的跟踪，并在首次加载时查看运行情况，因此您的跟踪在出现之前不再短暂显示“出现问题”。没有评估器页面的评估器的评估器跟踪现在在**所有代理**下打开，而不是在代理选择器下打开。> * 超过请求超时的 Playground 实验批次现在会为每次运行返回一个结果，因此完成的运行会保留其输出，评估器会收到它们，而不是批次停滞而没有结果。
> * Engine GitHub 存储库选择器现在会在每个页面加载时显示存储库，因此具有超过 100 个存储库的大型安装在每个页面到达之前不再停留在加载状态。
> * 修复了 Redis 运行队列同时启动一个线程的两次运行的问题，因此线程的运行现在一个接一个地运行。还修复了一个待处理的运行，该运行一直处于排队状态，直到先前运行被取消或删除后的扫描为止；下一次运行现在开始，无需等待扫描。
> * 沙盒成本明细现在显示标准单位发票的美元金额，而不是“不可用”，并且每个资源的计算和存储定价以及与发票匹配的总计。
> * 现在会显示通过 Amazon Bedrock Runtime 进行的 Claude 调用的跟踪，包括 JSON 和流式响应的推理配置文件模型 ID，例如 `global.anthropic.*` 和 `us.anthropic.*`。每个调用都会在 `gateway` 项目中写入跟踪、支出记录和策略违规记录，就像直接 Anthropic 调用一样。> * 现在，按住 Command 键单击或按住 Ctrl 键单击运行表中的运行可在新选项卡中打开正确的跟踪，包括显示多个项目的运行的表中。
> * 低于 1 美分的评估器支出现在显示其实际价值，而不是 0 美元，因此支出 0.00026 美元的一周在支出图块、图表工具提示和每周限制行上显示 0.0003 美元，并且图表的 y 轴标签显示不同的亚美分值。
> * 当跟踪的示例位于结果表的最下方时，现在会在打开时加载实验跟踪的共享链接，而不是显示“出现问题”。
> * 从 Playground 在代理范围的 URL 上运行两个提示实验、注释队列运行或 Studio 线程运行不再冻结选项卡。两个提示列现已完成。
> * 引擎现在链接通过合并队列或提交队列提交的提交的拉取请求，而不是在提交消息命名 PR 时显示（无 PR）。> * 流事件无法发布的运行现在完成其工作，而不是提前停止并被记录为成功，超时运行以 `TimeoutError` 错误事件结束其流，并且 `messages` 流模式下的可恢复运行在使用 `Last-Event-ID` 重新加入时重放其消息事件。
> * 当 MCP 服务器拒绝您存储的凭据时，您的客户端现在会收到 LangSmith 重新连接链接，而不是上游服务器的登录质询，因此您可以从 LangSmith 重新授权连接。
> * 浏览器窗口链接现在加载其实时视图脚本，因此窗口页面不再显示“此页面的脚本丢失”。错误并在每种流模式下流视频。
> * 超时的跟踪查询现在显示 **查询超时** 错误，并指导缩小时间范围或简化过滤器，而不是 **未找到运行**。部分结果仍会出现，并提示您缩小时间范围。
> * 当您在示例之间切换时，数据集示例侧面板中的扩展部分现在会更新为所选示例，因此面板的每个部分都与您选择的示例相匹配。> * 当模型提供者因 5xx 错误而失败时，Playground 现在会返回 502 状态以及提供者的消息，而不是看起来像 LangSmith 失败的通用 500。重试请求以查看提供程序是否已恢复。

**2026 年 10 月 12 日至 19 日**

## 亮点

* **仅跟踪 API 密钥**：您现在可以创建仅限于一个或多个工作区的仅跟踪 API 密钥，这样应用程序就可以发送跟踪，而无需被授予更广泛的访问权限。从新的 **仅跟踪** 选项创建密钥，然后从组织设置中的 **跟踪** 选项卡或通过 `/orgs/current/tracing-keys` API 列出并撤销它们。跟踪密钥只能写入运行和创建项目，因此泄漏的密钥无法读取数据或更改其他资源。 [Learn more](/langsmith/create-account-api-key#tracing-keys)。
* **LLM 网关中的 ScaleDown 提供程序**：您现在可以通过 LLM 网关调用 ScaleDown 操作（汇总、提取、分类、压缩）及其决策模型。使用原生`/scaledown`路线、统一`/v1/chat/completions`或`/v1/systemone`，并按ScaleDown跟踪运行并定价。您还可以在模型访问策略中命名 ScaleDown，将其保存为模型配置，并将其用作后备候选。 [Learn more](/langsmith/llm-gateway-direct-model-access)。* **在 GCP 上创建 BYOC 数据平面**：您现在可以使用 `POST /orgs/current/data-planes` 在自己的 GCP 项目中创建和删除 BYOC 数据平面，并将 `cloud` 作为 GCP 以及 `gcp_project_id`、`provisioner_service_account`、`region` 和 `vpc_cidr` 传递。 GCP 数据平面默认以高可用性运行 Cloud SQL Postgres，您可以在数据平面设置中设置每周两小时`maintenance_window`。对于启用了 BYOC 的组织，GCP BYOC 可在美国控制平面上使用。目前创建 GCP 数据平面仅支持 API。 [Learn more](/langsmith/byoc)。

＃＃ 行政* **设置** > **Webhooks** 页面现在可分页浏览所有 Webhooks，按类型和功能进行筛选，并为每个功能提供 **发送测试事件** 操作。目标和配置表现在显示每一行，而不仅仅是前 25 行。
* 引擎访问现在分为单独的权限：`organization:engine:read` 查看引擎配置和访问请求，`organization:engine:manage` 打开或关闭引擎并管理托管评估同意，以及`organization:usage-controls:manage` 更改支出限制以及暂停或恢复运行。组织管理员和操作员保留其现有访问权限，仅具有支出权限的用户可以查看项目标签和支出控制，而无需完整的项目配置。* 您现在可以从 **设置** > **组织团队** 创建和删除组织范围的团队。创建团队会打开一个包含其名称和描述的对话框，删除团队会要求您先输入团队的名称。这两项操作都需要组织团队管理权限，并且当您缺少该权限时，这些按钮将被禁用并带有工具提示。现在，只能通过授予或撤销组织团队对工作区的访问权限来创建和删除工作区团队，因此每项授予始终只有一个工作区团队，且一开始没有成员或策略。
* IdP 同步团队现在会从 SCIM 组和 SSO 组声明中选取名称与团队的 IdP 组名称匹配的成员，因此属于匹配组的用户可以加入团队并在没有组织角色的情况下保留其工作区访问权限。
* 现在可以为工作区密钥分配允许的主机：密钥列表可以包含每个密钥的主机，新的每密钥 `PUT /current/secrets/{key}` 和 `DELETE /current/secrets/{key}` 端点可让您创建、更新和删除密钥及其主机。您还可以在工作区机密页面上查看和编辑机密允许的主机和标头，并在添加提供程序机密时设置它们。* Webhook 目标现在在 API 中报告传送状态。连续3次失败的目的地会被标记为`FAILING`并给出原因，例如`URL_NOT_FOUND`或`AUTH_FAILED`，并在成功投递后返回`HEALTHY`。
* 组织创建现在在 **设置** 组织选取器和页脚中的组织菜单之间保持一致。当实例禁用组织创建时，SAML SSO 会话将禁用创建新组织，并且不再需要当前组织中的管理权限。
* 代理身份验证现在可以从应用程序清单创建代理拥有的 GitHub 应用程序，或者通过其应用程序 ID 和私钥引入现有的 GitHub 应用程序，然后通过应用程序连接上的会话安装它。代理可以读取应用程序的 GitHub 状态、更改其 Webhook URL 并将其删除，这还会从安装该应用程序的每个帐户中将其卸载。
* 自托管和 BYOC 安装现在可以从组织设置配置自己的 Slack 应用程序，凭证范围仅限于每个数据平面，并且在 BYOC 数据平面中提供 Slack 通知。* 设备激活现在会在您批准之前显示请求代码的应用程序的名称、徽标和链接，并预选您上次选择的组织和默认工作区。选择 **更改** 以打开其中任一选项的可搜索选择器。
* 每次传递失败超过 24 小时的 Webhook 目标现在只会接收每个事件一次，无需重试。目的地在下一次成功传送后恢复重试。
* 现在，您可以在工作区中根据需要创建任意数量的 Context Hub Webhook；每个工作区的限制不再适用，并且 Context Hub 页面不再显示 Webhook 计数。 Prompt Hub Webhook 限制保持不变。
* 您现在可以按提供商过滤 **设置** > **模型定价** 列表，并按开始日期对其进行排序，这两个设置都保留在页面 URL 中，以便您可以共享过滤后的视图或为过滤后的视图添加书签。
* Plus 计划的 Startup 计划客户现在转至 2026 年 10 月 Startup 计划并保留当前期限。 Plus 计划现在在定价、会员和升级页面上将其工作空间限制列为“最多 3 个工作空间”。

＃＃ 引擎* 从新的 **关闭** 菜单中将问题关闭为“已完成”、“不重要”或“错误标记”，标题下的横幅会显示关闭方式。如果问题再次出现，“完成”会重新打开，而“不重要”和“错误标记”则保持关闭状态。 **错误标记**过滤器现已被**忽略**。
* 安装管理员现在可以从 **设置** 为其自托管或 BYOC 部署配置一个 Engine GitHub 应用程序，而无需编辑部署环境变量。存储库连接、登录和 webhook 使用配置的 App，替换或删除会立即生效。
* 现在，每个活跃的引擎问题都会立即提供编码代理移交，无需等待 7 天，并且具有连接存储库的主板将 PR 按钮保留为主要操作。
* 修复引擎在 GitHub 存储库上打开的拉取请求现在已准备好供审核而不是草稿，因此存储库中的 CI 和审核工作流程照常在它们上运行。 **问题板**中的**为每个修复打开拉取请求**设置现在使用此行为。* 问题图表现在标记每个修复的拉取请求合并的时间，在重复和指标图表上绘制一条标记为 PR #N 的虚线，以便您可以查看修复后重复是否停止。其描述命名引入它的拉取请求的问题也会在两个图表上获得红色标记，并且当间隙不大于跟踪的跨度时，其图表开始移回合并。

## 网关

* Azure Foundry 模型现在可以与 Entra ID 服务主体（租户 ID、客户端 ID 和客户端机密工作区密钥）一起使用，而不是与 API 密钥一起使用，因此在其 Azure 资源上禁用 API 密钥的组织可以使用网关。设置后，现有的 `AZURE_FOUNDRY_API_KEY` 仍然优先。
* 在正文中发送会话或提示缓存密钥但没有会话标头的网关请求现在会使用该密钥标记为会话，因此来自 OpenAI、LangChain 和 Vercel AI SDK 客户端的跟踪不再显示空线程。
* 现在，您可以通过选择卡上的滑块按钮，从 LLM Gateway 游乐场中的卡中编辑自定义模型配置，而无需先选择模型。保存后卡片会立即更新。* 模拟器阻止错误中的网关策略名称现在是打开网关设置中匹配策略行的链接，该行突出显示，因此您可以直接跳转到阻止请求的策略。
* TypeSafe 兼容配置现在可以使用与输入完全相同的端点 URL，无需 LangSmith 附加 `/v1/systemone`。清除模型配置中的 **Append /v1/systemone** 复选框以使用此模式；身份验证仍然是仅承载者。
* Gemini 4 Argon 现已在 Playground 以及 Google AI 和 Vertex AI 的网关模型配置中提供，TypeSafe 网关配置现在包括 `jev-1.14.0` 模型以及 `jev-latest` 和 `jev-preview`。
* 来自配置的自定义模型和后备模型的响应现在报告实际服务请求的模型，因此模型定价反映了底层提供程序模型而不是自定义别名。
* 现在，您可以通过输入完整的端点 URL、模型名称和工作区 API 密钥，在网关和 Playground 中添加 Anthropic 兼容端点。请求将发送到您输入的确切 URL，并且 Anthropic 订阅凭据永远不会转发给它。* 模型回退表中的每一行现在都有一个 **在模拟器中打开** 链接，该链接可打开模拟器并预先选择链的主要模型，以便您可以立即运行回退链。不再可用的别名和模型将打开模拟器而不选择任何内容。

## 沙箱

* 可写 S3 装载现在可以通过将 `encryption.kms_key` 设置为装载区域中的 KMS 密钥 ARN，使用客户管理的 KMS 密钥加密上传。上传到默认加密为 SSE-KMS 的存储桶现在也会保留，而不是在写入成功后被删除。
* 沙盒命令历史记录现已在亚太地区、欧盟和美国 GCP 生产区域启用，因此您可以从沙盒命令查看保留的 stdout 和 stderr，包括在 Box 停止之后。
* 沙箱现在可以使用短期工作负载身份（而不是静态密钥）向 AWS、GCP 和 Azure 进行身份验证：设置 `aws.role_arn`、`gcp.workload_identity_provider` 或使用 `tenant_id` 和 `client_id` 的 `azure` 代理规则，并且出口代理将云凭证添加到请求中，因此沙箱永远不会保存它们。 Azure Blob 存储也可用作 `azure_blob` 安装类型。* 正在运行的沙箱现在可以从耗尽的主机上实时迁移，暂停时间仅为数十毫秒，而不是在另一台主机上挂起并唤醒。
* 当主机内存不足时，BYOC 数据平面上的沙箱不再一起停止。沙箱现在可以使用完整节点。现有的 BYOC 数据平面保持其当前限制，直到其配置更新。
* 沙箱现在可供 Azure 生产组织使用，让您可以创建、运行、停止、恢复和删除沙箱，并在 `*.azure.smithbox.dev` 打开其服务 URL。报告沙箱计算和存储使用情况以进行计费。

## 追踪* 所有代理页面现在在可排序表中显示代理，其中包含名称、最近运行、创建时间、跟踪计数、总成本、错误率、延迟、令牌和代理 ID 列；现在，跟踪计数、总成本和总令牌在所有环境中求和，并且新的“关于这些指标”工具提示解释了哪些列使用最近活动的环境。
* 现在，您可以通过设置 `Langsmith-Agent-Id` 和 `Langsmith-Agent-Environment` 标头将 OpenTelemetry 跟踪发送到代理环境而不是项目。诸如 `gen_ai.agent.name` 之类的 Span 属性不会处理跟踪，因此现有导出会继续进入其项目。 Go 跟踪器还读取 `LANGSMITH_AGENT_ID` 和 `LANGSMITH_AGENT_ENVIRONMENT` 变量，Java 导出器通过其构建器接受地址。
* 只要查询包含反馈条件，API 中的运行和跟踪查询现在接受 `min_feedback_modified_at` 和 `max_feedback_modified_at` 来按反馈上次修改时间进行过滤。在无法应用这些边界的部署上使用这些边界的请求将返回 501 错误，而不是忽略这些边界。* 跟踪消息现在在组元数据中包含每个 LLM 调用的提示缓存细分，因此您可以在每次调用时查看提示是从缓存读取还是写入缓存，包括`token_usage.input_token_details` 和 `cost.prompt_cost_details` 下的缓存 TTL。
* 长过滤器查询现在可以跨多行换行。当查询溢出过滤器栏时，会出现一个新的 **包裹过滤器** 按钮，并且每个项目和运行详细信息视图都会记住您的选择。默认情况下，换行处于关闭状态。
* 现在，您可以通过将 `rank_groups_by` 设置为 `total_cost`，按总成本对分组指标结果进行排名，因此，当查询返回的组数量多于 `limit` 时，将保留成本最高的组。默认仍然是运行计数。此选项适用于**名称**、**运行类型**、**标记**和**元数据**分组，但不支持**项目**或**反馈**分组。
* OpenTelemetry GenAI 跨度的缓存输入令牌现在按缓存速率而不是完整输入速率进行计数。现在读取使用点键 `gen_ai.usage.cache_read.input_tokens` 和 `gen_ai.usage.cache_write.input_tokens` 发送的跨度，并且现在记录作为 `gen_ai.usage.reasoning.output_tokens` 发送的推理令牌。* 仪表板比率 KPI 图表现在包含 **显示为百分比** 选项，因此每个反馈 0.16 次运行之类的值可以显示为 16%。小数显示保留默认值，并且在编辑图表时会保存您的选择。
* 您现在可以使用`GET /api/v1/agents`上的`sort_by`和`sort_order`查询参数按`name`、`last_run_start_time`或`created_at`升序或降序对代理列表进行排序。代理响应还包含 `created_at` 时间戳。
* 您现在可以从代理概述页面上的**代理设置**菜单重命名代理，新名称会立即显示在代理详细信息和代理列表中。
* 您现在可以从“构建/连接”菜单启动新代理：**+ 代理**、代理切换器的 **+** 和 **创建新代理** 磁贴均会打开同一菜单，并提供构建（无代码、带代码）和连接（跟踪现有代理）选项。

## 数据集和实验* 注释队列和数据集选择器现在列出工作区中的每个队列和数据集，而不仅仅是那些与您的代理范围匹配的队列和数据集，并在滚动时加载更多内容。从选择器将跟踪运行、线程或示例添加到队列或数据集后，该队列或数据集将标记到当前代理，以便下次出现。

## 部署

* MCP 工具结果现在以有效的 JSON 形式返回，而不是 Python repr() 文本，失败的运行包含完整的错误消息，而暂停以进行人工输入的工具会返回显式错误，而不是看起来成功。
* 现在可以通过 Azure 控制平面上的 API 创建和删除 Azure 数据平面。创建 Azure 数据平面需要资源组 ID 和 Entra 租户 ID，并在协调器应用数据平面时返回 202。当 Azure 数据平面仍在预配时，也可以删除它。
* MCP 端点现在接受 MCP 修订版 2026-07-28 上的客户端，这些客户端通过每个请求发送其协议版本和功能，并使用 **server/discover** 发现服务器。* A2A SendMessage 现在支持非阻塞配置：将 `configuration.returnImmediately` 设置为 `true`（或旧版 `blocking` 为 `false`）会立即返回新任务及其已提交或工作状态，因此您可以使用 GetTask 轮询它，直到它完成。阻塞仍然是默认值，并且非布尔标志值将被拒绝并出现无效参数错误。
* 部署运行时密钥现在使用新的 `DEPLOYMENT_RUNTIME` 角色进行铸造，该角色具有编辑器权限以及网关、沙箱和代理身份验证凭据：使用访问权限，而不是工作区管理员。现在，从具有用户拥有的连接的部署中读取代理身份验证凭据无需授予 `workspaces:manage`。在此更改之前创建的密钥将保留其现有权限。
* 一旦管理员配置了推送角色，使用 `langgraph deploy` 构建的本地映像现在可以在 LangSmith AWS 部署上运行。推送到单独的每个部署 ECR 存储库。这需要更新的LangGraph CLI，并且服务器告诉旧客户端进行升级。
* 重命名部署将跟踪发送到的跟踪项目现在会返回 409 错误，因此部署跟踪保留在一个项目中。仅在分离或重新部署部署后才重命名项目。* 无服务器 M 和 L 部署现在运行单个副本，与无服务器 S 层匹配，因此计划摘要中显示的副本计数是您的部署实际使用的计数。
* 您现在可以创建一个仅在 SmithDB 中运行存储和查询的 AWS 数据平面，无需 ClickHouse。调用`POST /orgs/current/data-planes`时，将`trace_storage`设置为`SMITHDB`；默认值仍然是`CLICKHOUSE`。现有数据平面保留ClickHouse，尚不支持在现有数据平面上关闭它。
* 自托管部署现在可以将 CPU 自动缩放目标设置为容器 CPU 限制的百分比，关闭 API 服务器和队列的 CPU 缩放或 CPU 限制，并在容器规范编辑器和 API 中配置自动缩放器的扩展和缩小行为。
* Studio 聊天选项卡中的子代理调用现在会显示一张实时卡片，其中包含子代理的名称、任务、状态及其当前正在运行的工具，并且展开调用会在其参数和结果之前显示子代理的对话。
* 运行现在会忽略在 `config.configurable`、`context` 或 `checkpoint` 中发送的 `cron_id`，因此只有由 cron 触发的运行才带有 `cron_id`。* 您现在可以从 GitHub 存储库部署托管深度代理。将部署表单指向根目录为 `agent.py`、`agent.ts` 或 `agent.tsx` 的项目目录，LangSmith 在将构建排队之前检查入口点。部署页面显示通道授权链接以及同步代理的计划和通道时发出的任何警告。

## 评估者

* 代码评估器现在可以使用工作区机密：在高级功能面板中选择一个机密，沙箱代理将其标头发送到允许该机密的主机，因此机密值永远不会进入评估器代码。当机密没有允许的主机、没有标头或无法在组织的受限出口设置下使用时，保存会失败并出现明显错误。
* 评估者页面上的评估者支出图表、统计卡和支出限制监控现在仅显示您所选代理的评估者支出，而不是应用程序标签过滤器。 SDK 中还可以通过新的 `agent_id` 参数按代理过滤**评估者**支出数据。* 现在，您可以使用新的 **添加现有评估程序** 按钮，将现有工作区评估程序从评估程序页面的空状态附加到代理。数据集附加流程中的评估器现在会列出所有工作区评估器，并且将数据集附加到评估器也会将该数据集附加到您的代理。
* 要求LangSmith Chat 从 Playground 的评估模式创建评估器，现在它会为所选数据集打开“新评估器”面板，其中包含基于每个示例的参考输出的草拟评判；您仍然按**创建**来保存它。在评估模式之外，LangSmith Chat 查找并确认数据集，将 Playground 切换到评估模式，然后打开相同的面板。
* 关闭的规则不再会计入您的运行规则限制，因此您可以保留禁用的规则而无需耗尽插槽。现在，当您的租户已启用最大数量的已启用运行规则时，启用规则或创建已启用的规则会返回错误。* 现在，一旦线程超出大小限制，线程规则就会停止获取窗口，记录该窗口的错误，然后继续处理下一个窗口，而不是让工作线程耗尽内存。当项目的最近线程太大而无法评估时，评估器验证会返回明确的消息。

## 反馈

* 注释队列和手动反馈表单现在遵循密钥的强制反馈配置，因此在提交之前会标记超出其范围的分数，并且表单会显示强制规则，而不是让您定义冲突的配置。

## 提示和游乐场* 提示 Webhook 现在可在 Python、TypeScript、Go 和 Java SDK 以及 `langsmith prompt-webhooks` CLI 命令中使用，因此您可以通过编程方式或从终端列出、创建、检索、更新、测试和删除它们。
* 使用 OpenAI 或 Azure OpenAI 响应 API 以及不受支持的种子或输入架构设置的 Playground 请求现在会返回一个明确的 422 错误，该错误会命名被拒绝的字段，并且运行时间超过 290 秒的 Playground 调用现在会返回 504 超时错误以及重试建议，而不是入口失败。
* 现在可以读取组织范围的模型配置，并在具有正确权限的情况下使用没有工作区的服务密钥进行管理，因此之前返回工作区所需错误的 API 调用现在可以成功。
* 标签 webhooks 现在报告与 `created_by` 字段中的提交归属相同的作者姓名，因此当配置文件没有显示名称时，标签创建和更新事件会显示进行更改的用户的名称，而不是空值。

## 修复和改进> [手风琴] 显示所有修复
>
> * 来自 Anthropic 模型的工具结果现在显示在跟踪中其匹配的工具调用下，而不是作为用户消息，因此每个结果都显示在生成它的调用旁边。
> * 通过 HTTP 事件流命令启动或恢复的运行不再被格式错误的 `langsmith-metadata` 行李值阻止。
> * 对于没有明确开始时间或很久以前创建的实验，实验比较和分组视图不再因“time_range 持续时间超过最长 401 天”错误而失败。这些视图现已加载，回溯期限为 400 天。
> * 使用线程 ID 向超过 400 天的项目发送反馈不再失败并出现 500 错误；现在可以在 400 天的保留窗口内找到锚定运行。
> * LangSmith Chat 现在会向模型报告失败的工具调用，而不是结束回合，因此 503 或缺少资源等工具错误可以让模型重试或告诉您失败的原因，并且同一步骤中的其他工具调用仍然可以完成。> * 运行输出包含文字文本 `\u0000` 的规则不再因“json 类型的输入语法无效”错误而无法保存批处理，因此受影响的规则会提交其窗口，而不是在每次运行时重试。
> * Claude Code 图像读取现在可在响应路由上运行，因此包含图像的工具结果将被转换，而不是因有关非文本块的 400 错误而失败。
> * 操作名称或扩充字段中包含 NUL 字节的审核日志条目不再被数据库拒绝，因此批次的其余部分将被保存，并且受影响的条目将被删除，并存储 NUL 字节。
> * **所有工作空间** 中的沙箱成本现在会在另一个工作空间失败时保留成功加载的工作空间中的总计和行，并显示部分结果警告和列出每个无法加载的工作空间的 **重试** 按钮。
> * 从具有现有查询的范围中选择 AI 搜索现在会添加一个单独的 AI 搜索行，并将您键入的查询保留在适当的位置，而不是清除它。
> * 即使取消信号短暂丢失，取消的运行现在也会在一个心跳间隔内停止，而不是继续运行直到运行完成。> * 在数据集实验表中按 **结束时间** 排序不再显示“无法加载实验”错误；该列现在没有排序控制，因此表可以正常加载。
> * 综合分数选择器现在列出了每个具有数字分数的反馈键，包括来自带有分类规则的注释队列的键和通过反馈链接编写的键。以前，这些钥匙在拾取器中丢失了。
> * 对于包含不带 `tool_call_id` 的工具消息的线程，线程评估器现在会收到用户和助理提交的 `human_ai_pairs` 和 `first_human_last_ai`，而不是空输入。
> * 打开已删除的提示或上下文资源 URL 现在会显示“未找到提示”或“未找到资源”页面，其中包含返回列表的链接，而不是无休止的加载框架。
> * 使用 `--cdp`、`connect`、`--auto-connect` 或提供程序运行 `agent-browser` 或针对沙箱浏览器的提供程序不再失败并出现“无法将 --ca-cert 与 --cdp 一起使用”错误，并且附加的浏览器按预期工作。
> * 将 `typesafe-*` 标头发送到网关的请求现在会将这些标头传递给上游提供商，因此依赖于它们的长上下文请求等功能可以按预期工作。> * 使用较新的 UUIDv7 ID 创建的组织的邀请电子邮件链接现在会打开邀请，而不是显示“找不到页面”。
> * 现在，当在较窄的浏览器窗口上打开侧面导航时，展开按钮会打开 **快捷方式** 窗格，而不是不执行任何操作。
> * 当代理加载失败时（例如未部署助手或无法访问服务器时），Studio 会保持其顶部栏和代理选择器可见，以便您可以切换到其他代理。

**2026 年 10 月 5 日至 12 日**

## 亮点* **AI 搜索运行、跟踪和线程**：您现在可以在跟踪项目页面上用简单语言描述您要查找的内容，并使用它搜索运行、跟踪和线程。在过滤器栏中选择 AI 选项，输入查询，然后单击“搜索”或按 Enter 键将其与结构化过滤器、日期范围和所选选项卡一起应用。对于已提交的 AI 搜索，统计数据和过滤器计数不可用。组织管理员在组织设置中启用 AI 搜索，包括个人组织。当服务繁忙时，您会看到“AI搜索繁忙”消息，可以重新提交。 [Learn more](/langsmith/filter-traces)。
* **在运行详细信息中查找文本**：您现在可以使用“查找”搜索运行的加载内容，并在活动窗格中使用 Cmd/Ctrl+F 打开。查找匹配输入和输出消息、对象字段、标签和元数据，显示匹配计数，并提供下一个和上一个控件。选择结果会展开目标并滚动到突出显示的文本，包括 JSON 和 YAML 视图中的确切行和列。 [Learn more](/langsmith/view-traces)。* **细化组织权限取代管理访问权限**：组织操作现在需要专用权限，而不是单一广泛的组织管理权限，因此您可以分别向成员授予访问权限、访问控制、身份验证、安全策略、计费、使用控制、保留、数据平面、工作区创建、OAuth 应用程序和 GitHub 集成。通过 `PATCH /orgs/current/info` 进行更新，检查您发送的每个字段的权限，并且对计费、数据平面和集成的读取访问权限与管理访问权限是分开的。组织管理员和操作员保留其现有访问权限，UI 隐藏或禁用您无权使用的控件。 [Learn more](/langsmith/rbac)。
* **自助服务计划移至 2026 年 10 月**：现有自助服务云客户将移至 2026 年 10 月计划，该计划的使用价格以 LangChain 标准单位计算。新计划于当月 1 日 00:00 UTC 开始，因此整个月的使用量均按该计划计费。拥有合同、信贷授予或计划价格调整的客户将继续使用当前计划。 [Learn more](/langsmith/pricing-plans)。

＃＃ 行政* 您现在可以从“项目”页面为您的组织启用 AI 搜索，并通过解释数据处理和 PHI 限制的同意步骤。组织管理员可以直接启用它，其他成员可以从同一对话框向其管理员发送请求。
* 现在可以使用组织级别和工作区级别的权限来管理团队，并且团队 API 会返回 403，除非您的组织启用了 `can_use_teams` 设置。组织管理员和工作区管理员等内置角色会自动接收新团队权限。
* ABAC 设置页面现在包括“属性”、“策略”和“历史记录”选项卡，每个选项卡都包含保留在 URL 中的搜索和过滤器以及 CSV 导出。属性值显示有多少资源携带每个值，历史记录列出了选定时间范围内的策略创建、更新、删除、附加和分离事件。
* 您现在可以从 **设置** 页面将组织成员和 API 密钥导出到 CSV。导出包括与当前选项卡、搜索和工作区过滤器匹配的每一行，包括其他页面上的行。* 现在可以在 **设置** > **角色** 中授予自定义角色引擎权限，所有四个引擎权限都显示在角色编辑器中并与角色一起保存。
* 来自企业计划和自托管部署的跟踪现在按每个跟踪 0.0075 LSU 统一计费，没有延长保留附加费，除非您的合同设置了不同的费率。
* 批量导出现在通过 Metronome 中的使用情况报告按每个已完成的导出分区的未压缩字节进行计费，因此一旦为您的环境启用了该功能，分区使用情况就会显示在您的计费记录中。
* LangSmith 隧道后面的自定义 MCP 服务器现在接受诸如 `x-api-key` 和 `Cookie` 之类的标头，与隧道外部的服务器完全相同，因此客户不再需要重命名它们，并且受 OAuth 保护的 MCP 服务器可以将隧道用于其令牌、注册和受保护资源端点。隧道后面的授权端点在提供程序创建和更新时被拒绝，并出现 400 错误，因为浏览器无法访问它。
* 托管的 LangSmith MCP 服务器现在接受为 LangSmith API 颁发的访问令牌，因此一项 OAuth 授权可同时用于 API 和 MCP。其他代币受众仍然被拒绝。* 代理身份验证现在会生成 GitHub 应用程序安装令牌，因此代理可以在 `github_app` 连接上调用 `connections.get`，并接收具有您允许的权限的工作令牌，并在过期前自动续订。

## 部署

* 部署设置现在通过齿轮按钮在侧窗格中打开，常规、源、预览版本、LLM 网关和扩展部分通过一次保存保存在一起。缩放从标题移到窗格中，并且窗格的宽度为 960 像素，因此字段不再延伸到整个视口。
* 部署概述现在在详细信息下方显示修订卡，当前修订固定在顶部，新修订作为其主要操作，因此您无需离开页面即可检查状态。单独的“修订”选项卡被删除，并且在“概述”右侧打开选项卡后，将书签添加到选项卡。
* 部署监控现在包括跟踪部分，其中包含跟踪计数、延迟和错误率图表，这些图表与服务器指标遵循相同的时间选择器，并且 7 天跟踪计数图表已从概述中移出，以便为详细信息提供更多空间。* 部署的自定义标头现在位于“连接”对话框中，您可以在其中添加、编辑和保存它们，而无需离开页面。标头仍然仅存储在您的浏览器中，并且“设置”对话框不再显示它们。
* 部署详细信息卡的“源”部分现在显示每个部署的来源：GitHub 部署链接到具有自动部署状态的跟踪分支或标记，Docker 和模板部署显示其映像，CLI 上传显示它们使用 langgraph 部署进行部署。
* 现在，删除部署会立即删除其数据库和元数据，而不是延迟后删除，因此您可以立即删除其跟踪项目并创建同名的新部署，而无需等待。现在删除部署需要您键入“永久删除”进行确认。
* 您现在可以在 **设置** > **更改存储库** 中更改现有部署的 GitHub 存储库，或者使用 `PATCH /v2/deployments/{id}` 上的 `source_config.repo_url`，因此重命名或转移的存储库不再需要新的部署。保存并不重新部署；下一个修订版本是从新存储库构建的。* 现在，您可以使用与常规部署相同的编辑器编辑预览部署上的环境变量并将其另存为新修订版。部署设置、扩展和回滚对于预览仍然不可用。
* 现在，您可以将 `exclude_metadata` 传递给 `POST /threads/search` 和 `POST /threads/count`，以忽略元数据与您列出的任何对象匹配的线程，例如 Open SWE 侧栏中的自动化线程。
* 在第一个检查点之前取消或回滚运行后，暂停的线程不再显示为`idle`；当中断待处理时，它们保持`interrupted`。取消的运行现在会在 `cancel_reason` 中报告原因，并且线程 `error` 仅保存真正的失败。
* 部署日志请求现在每次调用最多从日志后端读取五个页面，因此稀疏过滤器返回得更快；当响应很短或为空时，请使用 **Search old** 跟随返回的光标或保持实时尾部运行以获取更多行。
* Studio 聊天现在接受 TXT、CSV、TSV、Markdown 和 JSON 文件，并将它们作为文本发送，因此当您附加文件时，“发送”不再不执行任何操作。* Studio 的顶部栏现在显示已部署代理的 **连接** 按钮，该按钮可打开该部署的代理服务器 URL 和自定义标头。被拒绝的部署的失败屏幕提供 **设置自定义标头**，它将标头保存到该部署并重试。标头编辑器还获得一个 **批量编辑** 选项，该选项接受 YAML、JSON 或粘贴的 cURL 命令，并从命令导入 `-H` 标头。

## 网关

* 网关回退模拟允许您通过在模拟器中选择一个模型并为链中的每个模型选择运行状况、速率限制或中断行为来测试工作区回退链，以便您可以查看哪个模型响应以及每个回退增加了多少延迟。
* 在 `/openai/v1/decisions` 和 `/openai/decisions` 处向网关添加了 OpenAI 决策，因此您可以通过应用了模型访问策略的网关发送本机问答请求，并以不变的方式获取键入的答案。决策请求现在显示为 LangSmith 中的跟踪，包含答案和令牌使用情况，并计入网关支出上限。* 缩小压缩、提取、分类、总结和决策请求现在会在 LangSmith 中生成具有输入和输出令牌计数的跟踪，并且模型的定价为每百万输入令牌 0.05 美元。
* 您现在可以选择自动、基岩运行时或基岩地幔作为 LLM 网关中基岩模型的首选基岩端点。自动根据模型 ID 保持当前路由，因此您只需为两个基岩表面可用的模型选择一个端点。
* 网关跟踪现在在 **使用** 旁边有自己的 **跟踪** 选项卡，因此您可以浏览、过滤和扩展通过 LLM 网关发送的请求，而无需离开网关页面。 **使用**选项卡中的链接会打开此选项卡并应用相同的过滤器。
* 您现在可以添加自定义正则表达式模式来保护网关中的策略，这样您就可以在请求到达上游模型之前从请求中编辑匹配的文本。使用最多 512 字节的单个 Go 正则表达式（RE2 语法）在保护策略配置的 `detect.custom` 字段中添加模式。* 现在，您可以通过在 X-Agent-Auth-Principal-Authorization 标头中发送来自工作区 OIDC 身份提供商的访问令牌来调用托管工具 MCP 服务器和网关。工作区管理员可以在 **设置** > **工具** > **配置 OIDC** 下链接一个提供程序。
* MCP 网关现在支持多达 10,000 个工具，您可以为每个网关选择连接要求：**要求所有连接**使每个提供商在任何工具可用之前都已连接，而**使用连接的工具**允许人们使用连接的提供商并隐藏不可用的工具。
* 当服务器需要 OAuth 或其他身份验证时，将服务器添加为公共现在会失败并出现明显错误，而不是保存显示已连接但无法列出其工具的服务器。没有凭据应答的服务器（例如 DeepWiki、Exa 和 Jina）仍保存为公共。
* /v1/managed-tools/openapi.json 中的托管工具 OpenAPI 规范现已在生产中可用，而不仅仅是在开发和预演中。请求仍然需要工作区身份验证、lmt_enabled 权利和 mcp-servers:read 权限。

## 沙箱* 现在，已运行执行 API 命令的 Box 会保留沙箱命令历史记录，因此您可以列出、过滤和搜索过去的命令，并在 Box 停止后读取其 stdout 和 stderr 输出。此功能默认处于关闭状态，必须由您的部署通过 `SANDBOX_COMMAND_HISTORY_ENABLED` 启用。
* 沙盒出口现在可以通过您自己的 HTTP 转发代理进行路由：在自托管 Helm 图表中设置 `SANDBOX_EGRESS_UPSTREAM_PROXY_URL` 或 `sandboxes.authProxy.httpProxy`，以通过 CONNECT 隧道发送纯 HTTP 作为绝对格式请求以及 HTTPS 和原始 TCP。 `SANDBOX_EGRESS_UPSTREAM_PROXY_NO_PROXY` 中列出的目的地使用标准 NO_PROXY 匹配并直接拨号。
* Azure 上的自托管客户现在可以禁用 Azure 托管 Redis 上的访问密钥，但仍然可以通过将 `sandboxes.juicefs.redis.iamAuthProvider` 设置为 `azure` 来运行沙箱，因此沙箱文件元数据与 Microsoft Entra ID 而不是密码连接。沙盒主机和格式化程序作业需要 Azure 工作负载标识，并且该标识需要 Redis 实例上的数据访问策略。* 沙箱文件系统容量现在默认上限为 640 GiB，因此创建或调整沙箱大小使其超过该限制会返回验证错误，而不是稍后失败。操作员可以使用`SANDBOX_MAX_FS_CAPACITY_BYTES`更改限制，现有沙箱保持当前大小。
* 现在，您可以通过将 `spec.sandboxes.host.suspended` 设置为 `true` 来暂停沙箱主机池，这会停止沙箱主机并隐藏沙箱 UI，同时保持托管存储和配置就位。将其设置回 `false` 可恢复沙箱 UI 和主机容量，并且主机自动缩放器恢复对副本的控制。

## 追踪* 不属于 LangSmith 架构的 OpenTelemetry 跨度属性现在存储在美国、欧盟、AWS、Azure 和 GCP APAC 生产环境中所有租户的运行元数据中，因此它们出现在每个跟踪的 **元数据** 部分中。
* 自定义图表现在支持令牌和成本详细指标，包括缓存创建和读取、推理、音频、图像和视频，以及总和、最小值、最大值和百分位聚合。提示缓存命中率图表模板可用于跟踪项目，这些指标仅出现在报告令牌详细信息支持的数据平面上。
* 现在，您可以将任何代理的任何环境添加到仪表板图表，包括属于当前所选代理以外的代理的环境。
* 添加 `GET /api/v1/sessions/resolutions`，它采用代理环境、实验 ID 或工作区的评估器，并返回该地址的跟踪项目 `session_id`，以便您可以将其传递到接受项目 ID 的任何端点。您无法读取的地址返回 404，BYOC 工作区暂时返回 501。* 分段运行上传和 OTEL 跟踪批次现在计入跟踪字节、跟踪请求和每分钟事件的短期摄取限制。现在，一旦达到每月唯一跟踪限制，OTEL 跟踪批次也会以 429 停止，而不是写入超过该限制。
* 跟踪树请求现在默认返回最多 1000 次运行，低于 5000 次，并且超过 1000 的 `max_runs` 值将被拒绝。
* 语义运行、跟踪和线程查询现在对每个工作区和端点进行速率限制：前端请求每分钟允许 25 个，API 密钥请求每分钟允许 10 个，超过限制的请求将返回 429 并重试。
* 代理列表中的代理现在按其最新运行开始时间排序，因此最近活动的代理将首先出现，而没有运行的代理将最后出现。如果您在此更改之前保存了列表游标，则请求现在返回 400；从第一页重新启动以继续。* 当摄取采用新的跟踪项目作为代理时，代理现在还会获得空的**本地**、**开发**和**暂存**环境以及**生产**。迁移的代理将其原始跟踪数据保留在**生产**中，并在部署请求时创建其他环境。
* Insights 报告现在包括类别和子类别端点，使您可以在启用在线 Insights 时浏览分类的根运行及其计数，以查找已保存的 Insights 配置。
* 运行到达共享交付引擎的规则 Webhook 现在会在规则日志中报告其最终交付结果，因此失败或未及时完成的​​ Webhook 在其批次上显示为错误并运行，而不是成功。
* 使用在线许可证密钥的自托管安装现在每小时收到新型号价格，因此价格不再等待完整发布。已关闭使用情况报告、气隙安装和数据平面的安装不会同步。
* LangSmith 聊天现在始终在右侧边栏中打开，可以调整大小，并且当LangSmith 聊天打开时，左侧导航会折叠。浮动窗口以及 **移至侧边栏** 和 **从侧边栏分离** 控件已删除。## 引擎

* 引擎现在会监视针对您的问题打开的拉取请求上的 CI，并且当检查在其自己的提交上失败时，会自动推送一个修订版来重现失败的检查并修复它们，最多三个修订版或每个链 90 分钟。
* 当引擎打开修复拉取请求时，董事会现在可以通知您。也收到问题警报的 Slack 目的地会在该问题的线程中发布修复 PR 作为回复。
* Slack 目标现在可以在新问题上提及编码代理，或者在修复 PR 就绪消息打开时提及编码代理，并在 **给代理的消息** 框中设置自定义指令。引擎自身的修复运行将独立于提及而继续。
* 引擎现在可在报告已启用引擎的 BYOC 数据平面上使用，并且每个数据平面都有自己独立的每月引擎预算。在这些数据平面上运行的后台引擎现在尊重您当前的计划资格和引擎选择退出设置。
* 引擎现在使用 GPT-6.1 Sol 作为其重型 OpenAI 后备，并使用 GPT-6 Luna 进行 Codex 修复审查和实施，两种型号的使用价格均以 LCU 计。* 问题代理现在可以从单个跟踪记录问题，因此一个明确的故障不再需要等待第二个匹配的跟踪才能报告。仍然缺乏证据的模式仍保留在代理概述观察列表中。
* 板跟踪过滤器现在显示过去 30 天内有多少跟踪与您键入的条件匹配，并且当不匹配任何跟踪时，**添加** 将被禁用，因此子运行上的过滤器不再保存零跟踪。
* 引擎代理现在可以读取存储库的完整提交历史记录，并通过 GitHub REST API 从其沙箱（包括私有存储库）比较提交，因此它可以跟踪 50 次提交克隆的根之后的问题。访问权限是只读的，令牌永远不会进入沙箱。
* 拉取请求的已关闭问题现在保留一个仅供查看的 PR 链接，历史记录行会命名解决该问题的合并 PR 或线性同步，并且问题板和LangSmith 聊天中的“观看”现在变为“保存以供稍后使用”。* 问题验证现在会根据其修复预览部署重放每个源运行，因此当原始运行使用非聊天输入、检查点状态或仅跟踪聊天重建无法重现的代理类型配置时，验证不再失败。无法重播的根会报告稳定的失败原因，而不是进行判断。
* 自托管部署现在可以拉取符合 FIPS 的 Insights Engine 映像 `langsmith-insights-engine-fips` 以及现有的 Insights 和 LangSmith Chat FIPS 映像。

## 评估者

* 运行规则中的代码评估器现在可以定义 `evaluate(ctx)` 来对运行进行评分，并且沙箱更喜欢它，而不是 Python 中的 `perform_eval` 和 JavaScript 中的 `performEval`，后者仍然像以前一样工作。 `ctx` 对象公开 `run` 和 `example`，具有可用作属性的相同字段。

＃＃ 反馈* 注释队列审阅者注释现在会在您键入时保存，因此每次运行都会保留一个注释，当您重新加载或移动到另一个项目时，该注释仍然存在，无需发送按钮。
* 反馈注释和评估器推理现在呈现降价，因此标题、列表、粗体、斜体和内联代码在跟踪视图、注释队列、实验和运行表弹出窗口中保持可读。
* 注释队列标题项现在返回它们使用的反馈配置，因此当反馈键具有多个配置时，标题会显示正确的比例或类别。尚未链接到配置的项目显示该键的第一个配置，并删除已删除的配置。

## 数据集和实验

* 数据集表现在预览每个示例中最有区别的输入字段，而不是第一个字段，因此具有共享值（例如常量品牌）的行在“示例”选项卡、公共共享数据集和实验比较表的“输入”列中看起来不再相同。

## 提示和游乐场

* 您现在可以在 Playground 和 Anthropic、Amazon Bedrock 和 Google Vertex AI 的网关模型配置中选择 Claude Haiku 5.5。

## 修复和改进> [手风琴] 显示所有修复
>
> * 修复了在运行的初始数据完成写入之前升级跟踪（例如，添加反馈后）时 SmithDB 可能会丢失运行的问题。运行现在显示在 SmithDB 中，并且挂起的运行更新不再留下空的结束时间。
> * 修复了当页面打开时运行的消息列表变短时运行详细信息视图和查看窗格中的崩溃问题；该视图现在呈现剩余的消息而不是失败。
> * 即使线程索引尚未跟上，深度链接的跟踪现在也会显示在线程视图中，并且仍然缺少数字的转弯会显示刷新按钮来代替数字，以便您可以根据需要加载它。
> * 运行、跟踪和线程会在搜索中途失败时保留已加载的行，并在其上方的横幅中显示错误。失败的后续页面不再无休止地加载或自动进一步获取，并且搜索会重试它们。
> * 修复了LangChain和LangGraph跟踪内的工具结果和消息可能显示错误的跳转目标和虚假问题横幅的错误；对于子代理内的链接运行，“打开运行”操作现在可以正常工作。> * 在 macOS 上按住 Command 键单击或在 Windows 和 Linux 上按 Ctrl 键单击运行表中的运行现在会在新选项卡中打开该跟踪，而普通单击仍会在侧面板中打开运行。
> * 运行返回过多数据的查询现在会失败，并显示明显的 400 错误，表明运行超出了响应大小限制，并且过载的查询请求现在返回 429，要求您稍后重试，而不是通用 503。
> * OpenAI 包含其他工具的响应跟踪现在会在其开发人员消息中显示每个工具定义，以及说明、键入的参数和必填字段，而不是退回到“字段”视图。
> * 当在代理监控中选择代理时，您在工作区中创建的自定义仪表板现在会显示在 **仪表板** 列表中，而不是被代理过滤器隐藏。
> * 访问受限的项目中的代理现在在创建后立即打开，而不是在项目列表刷新之前显示“未找到项目”。
> * 创建或更新插入名为 `evaluators`、`playground` 或其他内部跟踪名称的项目现在会将其保留为普通项目而不是代理，并且将代理重命名为这些名称之一会返回 409 错误并带有明确消息。> * 当父类别生成失败时，不再发布见解报告。相反，作业会以错误结束，如果集群模型拒绝请求，错误消息会告诉您检查模型凭据和设置。
> * Claude Haiku 5.5 运行现在的成本为每百万个输入代币 0.10 美元的基本费率，而不是高出五倍的长上下文费率，后者导致第一方、Vertex 和 Foundry 运行的成本增加。
> * 过去的 LangSmith 当聊天使用具有 IAM 角色的 Bedrock 模型时，聊天现在会立即显示其保存的消息，而不是显示空白面板长达几分钟。
> * LangSmith 当您的连接在中途断开时（例如 Wi-Fi 更改或 VPN 重新连接时），聊天不会再因“网络错误”而失败。运行将在服务器上继续并重新连接到您的聊天而不是被取消。
> * 修复了 DeltaChannel 读取和修剪问题，这些读取和修剪可能会丢失在没有快照计数器的情况下保存的检查点或在持久性=“退出”的情况下丢失线程状态的问题；这些线程的读取和修剪现在可以保持通道的旧值完好无损。> * 修复了一个错误，即由多个并行任务在一个超级步骤中编写的 DeltaChannel 可能会以与生成的运行不同的顺序读回，因此 **get_state** 和下一次运行返回重新排序的值；这些现在与运行返回的顺序匹配。
> * 使用已存在的运行 ID 创建运行现在会在 SQLite、Postgres 和内存部署上返回 409 冲突错误，而不是内部服务器错误或被静默忽略。
> * 使用 `Last-Event-ID` 重新加入失败的可恢复运行现在会重播运行的最终 `error` 事件，因此在失败后重新连接的客户端可以得知运行失败。使用 `stream_mode` 过滤器加入也会返回该 `error` 事件。
> * 修复了读取事件失败时 v2 线程事件流静默结束的问题：SSE 流和 WebSocket 现在会在关闭之前发送一个带有unknown_error 代码的最终错误帧，以便客户端可以区分失败的流和空闲的流。

**2026年9月28日至10月5日**

## 可观察性和评估

### 追踪* LangSmith MCP 添加了`query_runs` 工具，该工具接受与 SDK 的 `client.runs.query()` 相同的参数，包括键入 `selects` 用于成本、代币细分以及完整的输入和输出，并带有光标分页。默认情况下，它返回代币计数和美元成本。 `fetch_runs` 现在还返回成本和代币计数，并且已被弃用，取而代之的是 `query_runs`。
* 现在，定价页面上每个 OpenAI 型号的成本均已确定，包括仅在“所有型号”下列出的型号，例如 GPT-5.6 Luna 和 Terra。每日价格同步之前仅读取页面默认显示的型号，因此其余部分保留陈旧的价格。 [Learn more](/langsmith/cost-tracking)。
* 现在通过模型即服务解决开放模型 Vertex AI 主机的成本：DeepSeek、Qwen、GLM、Kimi、MiniMax 和 GPT-OSS。 [Learn more](/langsmith/cost-tracking)。
* 消息视图现在显示 OpenAI 响应 API 调用上的用户消息，该调用将其作为纯字符串发送，这就是与 `previous_response_id` 链接的调用或对话发送每个新回合的方式。
* 消息视图请求较小的页面，因此长线程不再因响应大小错误而失败。* 当跟踪或线程过滤器失败时，LangSmith 在过滤器下方显示错误，并保持所选运行详细信息打开，因此您无需离开页面即可编辑或清除过滤器。
* 创建公共跟踪或线程共享链接现在需要读取运行的权限，包括其输入和输出。
* LangSmith 聊天模型选择器现在提供 Claude Sonnet 5.5。 Sonnet 5 保持默认状态。
* LangSmith 聊天现在可以在一轮中执行大约四倍的步骤，因此大型自定义应用程序构建完成，而不是以“达到递归限制 250”错误结束。
* 通过 Vertex AI 在 Gemini 3.x 模型上聊天现在可以完成连续调用多个工具的回合。
* LangSmith Chat 构建的应用程序现在可以通过注释队列项目等列表进行分页，而不是仅显示第一页。
* 按**最近运行** 对跟踪项目进行排序现在按最新运行对运行引用数据集示例的项目进行排序，而不是将它们与空项目分组。

### 数据集和实验* 在 Amazon Bedrock 上使用 Claude Opus 5.5 或 Sonnet 5.5 的 LLM 法官评估者不会再因不受支持的强制工具选择而失败。
* 现在创建评估器会从模型设置中选择默认评估器模型预设，包括 LangSmith 网关预设。
* 单击线程或轨迹评估器上的 **测试** 现在会显示导出和验证失败，而不是显示为不执行任何操作。评估器测试还在评估器面板中显示配置错误，例如缺少端点 URL。
* 删除代码评估器不再因等待沙箱快照清理而超时。
* 实验运行进度现在反映记录的运行（如果可用），而不仅仅是已确定的批次。
* **添加到数据集** 现在保存完整的源运行元数据，并且您提供的元数据将与运行的元数据合并而不是替换它。
* 当请求更新现有示例时，用`PUT /v1/platform/datasets/{dataset_id}/examples`替换数据集的示例会再次成功。
* LLM 作为法官评估者的提示带有旧的和当前的输出模式，现在根据法官使用的模式检查分数，因此分数保存在正确的反馈键下。

＃＃＃ 反馈* 在注释队列中打开的运行现在显示与跟踪中的运行相同的顶部栏，因此注释者可以在审阅时在“轨​​迹”和“详细信息”视图之间切换。
* 注释队列指令将其换行符保留在审阅侧面板中，因此多行和列表样式的指令按书写方式显示。
* 现在，当输出是单个消息时，将运行从注释队列添加到数据集可以保存您的编辑，并且如果无法创建示例，则显示错误。

### 提示和游乐场* GPT-6.1-Sol 可用，并且默认选择用于 Playground 中的新 OpenAI 提示和新模型配置。
* Claude Sonnet 5.5 可用于 Anthropic、Amazon Bedrock 和 Vertex AI 的 Playground 和模型配置。
* Gemini 3.7 Flash 和 Gemini 3.8 Flash 在 Google Gemini 和 Vertex AI 模型选择器中可用。
* LangSmith MCP 的`get_prompt_by_name` 现在返回提示模板。新工具允许代理推送提示版本、浏览提交、管理提交标签、更新或删除提示以及读取和提交 Context Hub 代理和技能文件。
* 编辑 Context Hub Webhook 现在会加载其保存的自定义标头，因此保存不再覆盖它们。
* 加载已保存的 Bedrock Converse 配置（其模型 ID 是应用程序推理配置文件 ARN）现在会将提供程序设置在 **额外参数** 中。

＃＃＃ 引擎* 引擎使用情况、支出限制和定价现在以 LangChain 标准单位 (LSU) 显示。美元金额不变。 [Learn more](/langsmith/engine#manage-engine-costs)。
* 问题验证请求将其判断作为工具调用，因此失败的结构化输出响应不再中止运行。
* 之前选择编码代理技能的引擎项目现在使用标准问题分析，扫描节奏基于其配置的分析级别。
* 引擎项目板不再显示浮动反馈调查。

## 部署* 连接到 LangSmith 的本机 MCP 服务器的代理可以查找部署和修订，并读取按修订、时间、搜索文本和严重性过滤的构建或运行时日志。部署摘要省略了机密和环境配置。
* 部署的 **概述** 选项卡上的修订行显示提交标题、GitHub 上提交的链接，并显示您本地时区的确切时间。失败的修订版会显示“构建失败”或“部署失败”，只需单击一下即可显示完整错误。
* 部署日志 API 条目现在会说明一行是否来自 API 服务器、队列工作线程、构建或平台、哪个副本写入该行，以及结构化 JSON 日志行的选定字段（例如运行和线程 ID）。
* Studio 的线程侧边栏和部署 **线程** 选项卡仅请求它们显示的字段，因此列出了线程先前超出代理服务器响应大小限制的部署的负载。
* 现在，在服务器或构建日志中搜索包含引号或反斜杠的文本会返回匹配行，而不是“偏移量无效或过期”错误。日志搜索限制为 1,000 个字符。* AWS 上托管的部署的服务器和构建日志现在在按最新行排序时首先列出最新行。
* 部署**概述**选项卡不再显示 Postgres 磁盘使用情况横幅。磁盘使用情况仍以图表形式显示在**监控**选项卡上。

## 沙箱

* LangSmith MCP 可以读取、写入和搜索沙箱文件，流式传输长时间运行的沙箱命令，在 LangSmith 登录后共享沙箱端口，并报告沙箱使用情况、组织使用情况、审核日志、使用限制、跟踪保留设置和组织成员。
* 沙箱代理规则接受 `match_headers` 条目，例如 `"authorization: Bearer account-b"`，因此一台主机上的多个规则可以各自将不同的占位符交换为自己的凭据并为多个帐户提供服务。
* 在运行时拍摄快照的内存保留沙箱现在可以在下次停止和启动后恢复其所有内存。
* 短暂的存储后端错误不再使沙箱的文件系统在重新启动之前返回 I/O 错误。

＃＃ 行政* 在 **设置** > **OAuth 应用程序** 下注册的 OAuth 应用程序可以对 LangSmith API 和远程 MCP 服务器使用一个访问令牌，而不是分别授权。
* 通过 LangSmith 托管工具的调用现在在审核日志中显示为 `invoke_mcp_server` 或 `invoke_mcp_gateway`，并包含所调用的服务器或网关和工具。审核日志条目还包括请求的持续时间和用户代理。
* 从键盘搜索组织和工作区设置，并在 Mac 上使用 Command + 逗号或在 Windows 和 Linux 上使用 Ctrl + 逗号打开 **设置**。
* 在角色预览和角色编辑器中按组、名称或标识符搜索权限。
* 当计费指标发生变化时，使用情况图表和 CSV 导出会保留历史使用情况，并隐藏没有使用情况的指标。
* 注册和登录重试不再将过时的身份验证错误带入其返回 URL。

### 法学硕士网关* 使用工作区的 `SCALEDOWN_API_KEY` 通过 LLM 网关路由 ScaleDown 请求。本机压缩、提取、分类、决策、摘要和批处理 API 保留其请求和响应格式。
* 当您通过统一端点调用已保存的模型配置时，LLM Gateway 将应用现有的自定义提供程序后备策略。显式模型配置策略优先。
* LLM 网关现在接受响应 `function_call_output`，其输出是文本部分的数组。 Gemini 和其他翻译提供商之前在此表单上返回了 400，这破坏了LangChain 发送的 MCP 工具结果。
* 后备链模型选择器显示自定义模型配置的 **工作空间** 或 **组织** 徽章。

**2026 年 9 月 21-28 日**

## 可观察性和评估

### 追踪* 轨迹视图可供所有人使用，具有转弯导航、可扩展消息和一致的轨迹详细信息。
* 跟踪快速入门和引导入门现在涵盖 Claude Code、OpenAI Codex、VS Code Copilot 和 Cursor，并为您的项目和区域生成插件安装和环境设置。 [Learn more](/langsmith/trace-claude-code)。
* Gemini 运行现在会报告成本，无论哪个 SDK 跟踪它们。此前，通过`google_genai`以外的客户端追踪的 Gemini 呼叫显示没有任何费用。 [Learn more](/langsmith/cost-tracking)。
* 跟踪现在最多可以包含 100,000 次运行。
* 只要启用 SmithDB 查询，就可以使用改进的跟踪过滤器，无需单独的功能标志。
* **Error** 列再次直接在跟踪表中显示错误描述。
* 跟踪 **工具** 选项卡显示功能工具以及提供商服务器工具，例如 OpenAI `tool_search`。
* 通过`DELETE /api/v1/bulk-exports/destinations/{destination_id}`删除没有批量导出使用的批量导出目的地。批量导出仍引用的目的地将被拒绝。
* 自定义模型价格条目现在具有 **克隆** 操作，就像内置条目一样。
* 超过两分钟的运行延迟值以分钟显示。* LangSmith 聊天模型选择器现在提供 Claude Opus 5.5 和 Gemini 3.8 Flash，Gemini 模型可以完成回合，而不是在收到第一条消息时失败。
* 将图像拖放到LangSmith聊天面板中的任何位置。
* LangSmith 聊天列出了运行及其输入和输出的预览，并且仅在需要时才打开完整运行，因此大型项目不再使聊天和自定义应用程序构建失败并显示“发生内部错误”。
* LangSmith 聊天会在长时间的回合中更新其访问权限，因此对队列、数据集和运行的读取将继续工作，而不是以“无效令牌”错误结束回合。
* LangSmith 在构建自定义应用程序时，聊天将三个或更多连续探索操作分组。当操作失败或需要注意时，组会自动打开。
* 当工作区模型配置指向 Vertex AI 上的 Gemini 时，聊天在第一次工具调用后继续工作。

### 数据集和实验* 现在可以通过删除 API 从队列的单个项目和批量视图中删除已完成的注释队列项目。
* 实验比较和单实验窗格中的自定义输出渲染器现在接收 `metadata.inputs` 中的示例输入。参考输出通过`type: "reference"`发送，与记录的消息格式匹配。 [Learn more](/langsmith/custom-output-rendering)。
* 轨迹评估器可在每个数据平面上使用，报告受支持的轨迹运行时间，无需每个工作空间推出标志。
* 仅当请求将`include.tool_definitions`设置为`true`时，轨迹API才会返回每条消息的工具定义。规则编辑器的**测试**预览现在与发送给法官的实时轨迹评估相匹配。
* **在实验 CSV 导出中包含注释者姓名和每行注释** 现在对每个工作区都生效。
* 返回占位符 JSON 字段（例如 `output`）的在线 LLM 作为法官评估器现在将反馈存储在评估器的配置名称下。
* 当请求包含中心提示参考但省略 `evaluator_version` 时，通过 API 更新在线评估器规则不再失败。* 线程评估器不再提供 **对齐评估器** 流程或校正数据集，因为对齐需要运行级别示例。
* 当字段展开时，成对注释队列现在显示 `true` 和 `false` 输出值。

### 反馈

* 在队列编辑器、审阅侧边栏和 CSV 导出中，注释队列标题项现在按添加顺序显示，而不是按字母顺序显示。
* 反馈额外的元数据，包括嵌套元数据，现在通过直接和多部分摄取进行往返。
* 旧的 `error` 反馈创建字段已弃用。通过`extra.error`发送评估器失败。旧字段仍然受支持，并且在两者都提供时优先。

### 自动化

* 评估器跟踪现在使用评估器的显示名称而不是通用 `RunnableSequence` 名称。
* 当自动化在重试次数用完后无法获取运行时，规则日志会显示发生的错误，例如超时。

＃＃＃ 引擎* 在引擎聊天编辑器中粘贴、放置或附加最多四个图像，并将它们与您的消息一起发送。
* 引擎设置在面板的详细信息区域而不是滑动窗格中打开，因此可以共享和重新打开设置链接。
* 引擎突出支持跨多个 GitHub 存储库查找和修复问题，并提供在设置中管理连接存储库的快捷方式。
* 描述中对其他引擎问题的引用和建议的修复直接链接到匹配的问题。将鼠标悬停在链接上可查看问题标题。
* 连接 GitHub 存储库不再立即针对每个开放的代码根源问题启动修复运行。当您提出要求或按照董事会的时间表进行修复时，修复运行就会开始。
* 现在可以取消拉取请求与问题的链接。引擎仅在打开拉取请求时读取问题标记，因此在打开请求时将标记放入正文中。
* 在使用自定义身份验证重放针对部署的跟踪时，引擎板可以使用只写自定义身份验证标头。
* 引擎修复分支现在以 `langsmith-engine/` 开头，而不是 `issues-agent/`。在此更改之前保留的修复分支的问题保留其 `issues-agent/` 分支。* 轮次缩短后重试或编辑消息不会再因“尝试删除 ID 不存在的消息”而失败。

### 提示和游乐场

* Claude Opus 5.5 可在 Anthropic、Amazon Bedrock 和 Vertex AI 的 Playground 中使用，并且是与这些提供商的新会话的默认模型。
* OpenAI 型号下拉列表现在建议 `gpt-6-sol` 和 `gpt-6-luna`。
* Playground 从包含 LangChain 消息对象的跟踪中呈现可编辑提示，包括多模式内容和没有显式角色的消息。
* 提示 webhook 自定义标头现在在保存时保留。
* 当传输较长的响应时，Playground 不再崩溃。

## 部署* **概述** 选项卡在一行中总结了已部署的修订版本及其来源、期限和日志，并在排队、构建或失败时报告较新的部署。替换正在运行的工作负载后失败的部署可以从该行进行回滚。
* 生产部署页面显示部署现在是否正在响应请求，与修订状态分开。对于通过自定义 URL 提供服务的部署，也会显示该徽章。
* GitHub 修订版显示提交标题以及带有分支和短 SHA 的徽章。部署 API 在每个修订版上返回 `repo_commit_sha` 旁边的 `repo_commit_title`。
* 固定到带注释的 Git 标签的部署现在会在 `repo_commit_sha` 中记录标签指向的提交。
* 服务器日志包括其 pod 名称被 Kubernetes 缩短的 AWS 部署的 API 和工作线程日志。
* Studio 等待部署详细信息加载，而不是短暂显示连接错误，并在无法加载部署时显示原因。

## 沙箱* 沙箱创建上的`access_delegation` 现在可以使用工作区服务密钥，因此仅持有服务密钥的部署可以为其沙箱提供上限为 LangSmith 的访问权限。缩小密钥的作用会缩小沙箱的范围，而删除密钥则会撤销它。
* 通过沙盒下载链接共享的每个文件都由其自己的主机提供服务，并且 `csp_sandbox_flags` 接受 `allow-same-origin`，因此 HTML 页面可以使用 `localStorage` 和 IndexedDB，而无需其他文件读取它们。
* 当没有可用主机时，沙盒调用会返回带有 `Retry-After` 标头的 503，而不是 502，因此重试 503 的客户端会在主机维护期间恢复。
* 从没有 `linux/amd64` 变体的映像创建快照（例如在 Apple Silicon 上构建的仅限 arm64 的映像）现在会立即失败，并显示一条命名该映像平台的消息。
* 快照表将标签显示为徽章，并在每个名称下方显示一个简短的快照 ID。快照选择器提供每个系统快照的最新版本。
* 自定义应用程序的浏览器编辑适用于启用了沙箱支持的符合条件的工作区，并且自定义应用程序不再显示 `Beta` 徽章。

＃＃ 行政* 克隆仪表板现在需要 `charts:read` 和 `charts:create` 权限。只能查看图表的角色（例如 Workspace Viewer）无法再克隆仪表板，而应保留克隆的自定义角色需要`charts:create`。
* 现在，更改工作区范围的服务密钥的角色需要拥有管理该密钥所覆盖的每个工作区中的密钥的权限。
* 在服务密钥创建表单中预览每个选定角色的基本权限。
* 代理身份验证连接支持加密、只写`token_request_headers`，用于 OAuth 令牌交换、刷新和撤销。
* 解析代理身份验证主体除了 `workspaces:manage` 之外还接受 `deployments:create` 权限，因此工作区编辑器可以使用用户拥有的连接运行 `mda dev`。

### 法学硕士网关* 从可搜索模型选择器中选择托管模型、提供程序或保存的配置，运行示例请求并复制其代码。 [Learn more](/langsmith/llm-gateway)。
* 在网关请求运行时保持示例代码可见，然后检查响应、服务模型、HTTP 状态、令牌使用情况和跟踪。 [Learn more](/langsmith/llm-gateway)。
* 当网关支出策略用尽时，LLM 网关不再阻止 Claude Max 和其他提供商计费的订阅请求。速率限制、模型访问策略和护栏仍然适用。
* LLM Gateway 通过 Anthropic、Amazon Bedrock 和 Vertex AI Messages 路由（包括流式传输）保留 Claude 功能标头和分类器字段。这使得克劳德代码的免费服务器端自动模式检查模型和平台支持它们。
* Vertex AI 模型配置将 Anthropic Claude 模型路由到 Vertex AI 的本机 Anthropic 消息 API，而 Gemini 和开放模型继续使用 OpenAI 兼容端点。
* LLM 网关会忽略统一 API 请求中的温度，除非目标 OpenAI 模型和推理设置支持它，从而防止较新模型上出现不支持的温度错误。* 当 `/v1/messages` 请求针对聊天完成模型时，`phase` 标记 Claude Code 在部分转向内容块上发送不再导致 400 错误。标记被丢弃并发出警告。
* 当总支出低于 1 美元时，支出图表 y 轴显示美分，而不是将每个标签四舍五入到 \$0。

**2026 年 9 月 14 日至 21 日**

## 可观察性和评估

### 数据集和实验

* 注释队列中已完成的项目列表现在为选定的线程项目提供“添加到数据集”，将每个线程作为多轮示例导入。
* 现在在实验表中编辑和删除检查项目权限，以匹配BE。
* 图表现在显示形状感知加载骨架，而不是数据加载时的临时零值。评估器支出图表使用条形和指标占位符来保留最终布局。
* 现在，使用“包括注释者姓名和每行注释”下载实验结果时，每个反馈列中都会保留自动评估者分数以及人工注释。
* 评估器列表 API 接受 agent_id 过滤器以返回附加到代理环境或标记数据集的评估器。* 使用通过 API 密钥进行身份验证的组织范围模型配置的评估者不再尝试按模型进行 OAuth 令牌交换。以这种方式配置的 Amazon Bedrock 模型不再因不受支持而被拒绝。
* 分类评估器字段随编辑器窗格调整大小，将描述和删除类别按钮保留在反馈配置卡内。
* 当配置无效时，评估器侧面板禁用“保存”并显示原因。更正配置可以再次保存。
* 评估器表单在保存工具提示而不是横幅中解释验证错误。在配置生效之前，保存将保持禁用状态。
* 当运行评估器使用线程或轨迹源，或者线程和轨迹评估器使用运行源时，评估器侧面板会显示映射错误并阻止保存。当评估器目标发生变化时，验证会更新。
* 评估器变量映射现在清楚地解释了轨迹和非轨迹变量不能一起使用。* 轨迹评估根据其根运行的开始时间而不是子 LLM 运行的开始时间来选择最新轨迹。轨迹元数据报告每个跟踪的实际根开始时间，并将缺少根时间戳的范围标记为不完整。
* 评估器配置表单现在显示每个支持的输入大小的完整采样率百分比。

### 反馈

* 注释队列“查看所有项目”页面上的标头计数和删除确认现在反映活动时间范围而不是整个队列。项目计数端点接受 min_start_time 和 max_start_time。
* 之前更改已完成队列项目的反馈分数会引发“无法更新审阅时间”错误，即使分数已保存。吐司不见了；分数仍然像以前一样保存。
* 注释队列大小端点现在对已删除运行的队列条目进行计数，匹配队列的运行列表，而不是默默地删除它们。

### 追踪* 公开共享的线程页面不再显示无法成功的共享操作。
* 当两个选定的模型都使用另一个提供商时，Insights 不再警告它仅针对 OpenAI 或 Anthropic 进行了优化。
* 现在，当跟踪扫描超时时，见解报告作业会使用较小的页面大小重试，而不是使整个报告失败。
* 使用输入、输出或错误文本过滤器的警报匹配运行，无论 blob 存储和 ClickHouse 搜索设置如何。仅当同时启用 Blob 存储和 ClickHouse 搜索时，搜索令牌仍会写入 ClickHouse。
* 回复后立即开始新对话，然后发送消息，不再丢失该消息。 LangSmith 聊天现在将其流式传输到新对话中，而不是将其分派给前一个对话。
* 当跟踪批次的上传时间比服务器等待的时间长时，/runs/multipart 和 /runs/batch 现在会停止读取并返回 408 请求超时而不是 503。由服务器而不是上传引起的超时会返回 504。
* Insights 现在推荐一个有能力的思维模型和一个具有大上下文窗口的快速摘要模型，而不会对混合提供者发出警告。* LangSmith Go 和 Java SDK 现在可以保存 Insights 报告配置，使客户能够以编程方式创建 UI 可见的 Insights 报告。
* 跟踪项目的跟踪和运行表上的“列”菜单现在允许您取消选择“状态”和“名称”，并将它们与其他列一起拖动到任意顺序。
* 仪表板图表反馈关键建议现在包括来自运行级和线程级反馈的关键。
* 项目统计侧边栏显示缓存命中率高于流速率，帮助您查看提示缓存提供的输入令牌的份额。
* 列出线程跟踪时选择 TURN_NUMBER，以返回每个跟踪在页面中的时间顺序位置。轮数也可用于公共共享线程。
* LangSmith Go 和 Java SDK 现在可以列出、更新和删除已保存的 Insights 报告配置，包括其重复计划。* LangChain 轨迹使用根运行中的消息 ID 来识别主要对话，当没有唯一匹配可用或可选的根丰富失败时，回退到现有选择。其他格式无法获取此丰富内容。处理运行和可选根共享一字节预算，默认消息视图和轨迹贡献限制为 200 MB。
* 线程跟踪 API 现在接受 `trace_filter` 和 `tree_filter` 查询参数，用于过滤根运行并匹配跟踪树中任何位置的运行。
* 跟踪详细信息窗格中链接问题部分的公开标题现在按其预期高度呈现，而不是剪切其内容。

＃＃＃ 引擎* 引擎问题描述保留其简洁的散文，同时将提到的文件路径、函数、类、工具和代码标识符呈现为内联代码。
* 问题详细信息标头从问题的上次修改时间读取时间戳，因此例行更新（例如引擎链接新证据和刷新描述）使已关闭的问题看起来刚刚被标记为已完成。标题现在显示为“已更新`<when>`”；谁关闭了该问题以及何时关闭该问题会显示在其下方的历史记录中。
* 引擎现在扫描名称包含标点符号、Unicode 或其他特殊字符的项目，而不是在分析开始时让其板卡住。
* 当项目统计请求未返回时，引擎扫描不再彻底失败。它继续处理仍然可以选择的错误跟踪和基线跟踪，告诉代理缺少哪些选择，并记录统计调用失败的原因。
* LangSmith 聊天编辑器现在在侧窗格（例如“编辑引擎设置”）打开时接受焦点，因此您无需先关闭设置即可提出问题。* LangSmith 当您在浏览器选项卡中导航和重新加载时，聊天会保留您的对话，并在新选项卡中或重新启动浏览器后开始新的对话。对话历史记录中仍然可以找到早期的对话。
* 当无法再解析工作区的模型凭据时，打开过去的 LangSmith 聊天对话不再失败并显示“无法连接到 LangGraph 服务器”。读取对话只需要其存储的历史记录；发送新消息仍会报告底层凭据错误。
* 针对支持的开发目标及其配置的跟踪项目和存储库上下文运行本地生产平价红队检查。
* LangSmith 聊天图标和建议的问题现在共享一个连续的背景，因此启动器在浅色和深色模式下读取为单个药丸。
* 引擎现在读取成功工具结果的内容，而不仅仅是其状态，因此它会记录调用返回的数据少于其自己的结果声明的数据或到达的值被截断的问题。从未作为错误出现的缺陷将不再被忽略。* 主页不再显示引擎公告横幅。引擎仍然可以通过其主页卡和问题部分进行访问。
* 引擎问题板现在显示旋转的“生成修复”操作，而不是“打开 PR”，而修复仍在生成。
* 在引擎已扫描的项目上运行的引擎红队现在从该项目的代理概述开始，并运行较短的确认扫描，而不是每次都重新派生应用程序映射。

### 自动化* 按线程分组的自动化现在可以发送带有匹配对话及其运行的 Webhook 有效负载。
* 发现已处理页面上的每次运行的回填现在会继续到下一页，而不是提前结束窗口，因此仍会评估该页面后面的运行。
* 上次重试失败的线程或轨迹自动化批处理不再留下部分页面光标，因此下一个计划窗口从窗口的开头而不是中间页面开始。未配置轨迹服务 URL 的自动化现在会记录一个失败的规则日志条目，而不是重试直到达到尝试限制。
* 轨迹评估器的保留升级不再通过近似开始时间来限制跟踪，因此根运行及其最早的子运行将与其余运行一起升级。轨迹评估器轨迹上的评估运行链接将被保留，直到它可以指向正确的运行。

### 监控和警报* 现在，为警报通知选择 Slack 通道可以在足够大的工作区中使用，以致通道列表已完全停止加载。
* 图表现在显示与其最终可视化相匹配的加载占位符，包括条形图、折线图、圆环图、指标图和迷你图。

## 部署

* 缩放至零部署拒绝回滚到低于 LangGraph API 0.13.0 或没有已知兼容版本的修订版。回滚对话框会指导您使用受支持的版本重建目标提交。
* 现在，无论您如何创建，您的计划中包含的免费无服务器部署都会自动分配。以前，只有通过 Web 应用程序创建的部署才会占用免费插槽，因此即使有可用的免费插槽，通过 CLI 或 API 创建的第一个部署也会计费。
* 在提及模式下新创建的 Slack 应用程序会响应组 DM 及其线程中的显式提及，从而防止重叠事件导致重复运行。一对一DM和全消息模式继续接收普通消息。
* 代理概述卡和网关连接面板中的部分分隔线在明暗模式下具有更强的对比度。* 当您滚动浏览长内存项目时，Studio 内存编辑器保持其关闭按钮可见。
* 按创建者过滤自定义应用程序列表，并在页面 URL 中保留选择。
* 创建开发部署现在会显示您的组织还剩下多少免费部署，并自动使用可用的空闲插槽。单独的免费部署选项已被删除。
* 自托管升级可以重新运行使用计量迁移，而不会重复触发错误或用默认费率替换现有模型定价。
* 当众所周知的元数据查找失败时，托管 Deep Agents 可以从 MCP 服务器的身份验证质询中发现 OAuth 设置。

## 沙箱* 查看粒度使用中各个沙箱和快照的计算和存储成本估算。按工作区、日期和资源类型进行筛选，并将细分导出为 CSV。
* 当 Polly 开始写入文件时，新的自定义应用程序会打开预览面板。未完成的初稿一直处于覆盖状态，直到生成完成并且预览准备就绪。
* 自定义应用程序预览在启动时显示动画加载插图，并提供静态版本以减少运动。准备好后，已发布的预览会淡入。
* 粘贴 ECR 存储库或图像 URL 可使 AWS IAM 角色身份验证保持可用。注册表单解释说，创建快照时会保存注册表主机名并选择存储库。
* 从系统快照的共享、只读目录创建沙箱：system/default:latest、system/custom-apps:latest 使用 Smith Apps 工具，以及 system/code-evaluators:latest 预安装了 NumPy。从同一沙箱和队列选择器中选择系统或工作区快照。
* 系统/代码评估器：最新快照包括 pandas、jsonschema、SciPy 和 scikit-learn 以及 NumPy，因此评估器可以使用 ACE 支持的 Python 包，而无需安装它们。* 在访问委托授权下调用 API 的沙箱仍然可以创建沙箱，但不能再授予其自己的授权。现在，委派调用的审核条目会命名生成该调用的沙箱。
* 现在可以列出沙箱的服务 URL，显示共享哪些端口以及如何共享，并且可以关闭一个或全部端口的共享。以前，可以创建服务 URL，但从未检查或撤回。
* 在 LangSmith-登录服务 URL 后面提供服务的应用程序现在接收登录用户的 ID 和电子邮件作为 X-Langsmith-User-Id 和 X-Langsmith-User-Email。带有相同身份的签名 X-Langsmith-User-Token 没有改变，对于需要验证它的应用程序来说仍然是正确的选择。

＃＃ 行政* 您可以直接从“设置”中的 API 密钥表撤销和恢复个人访问令牌。恢复会保留令牌的到期日期，过期的令牌会显示已禁用的恢复键操作并附有说明。
* 撤销个人访问令牌会保留其原始有效期。仅当到期仍然有效时，恢复令牌才能恢复访问权限。
* 为 AI 活动添加可重复使用的 ThinkingState 组件，具有三种动画变体、一个可选的经过计时器和简化运动支持。
* 代理身份验证会自动注册需要客户端秘密身份验证的 MCP OAuth 客户端，将其凭据与现有公共客户端支持一起安全存储。
* 托管并行工具需要付费工作区计划。工具调用返回 HTTP 200 记录使用情况，每 LangSmith 单位调用 1,000 次。
* 代理身份验证主体创建接受提供者和主题，无需发行者。省略或空的发行者使用空的命名空间，而提供的发行者保留其现有的验证。
* 浏览器返回在返回最初加载的页面时保留导航防护，包括清理空的、未部署的自定义应用程序。* 打开侧边栏通知即可查看平台公告和账户通知，不打扰您的工作。事件警报保留在页面顶部。

### 法学硕士网关

* 按模型提供商在 API 密钥或用户中对 LLM 网关的使用情况进行分组，以比较提供商之间的支出并筛选特定提供商。
* 网关提供商搜索字段现在使用更舒适的高度，同时与标准组件尺寸保持一致。
* 网关请求现在仅将跟踪记录到共享网关项目，而不是在 API 密钥或特定于用户的项目中创建重复项。现有的特定于调用者的项目及其历史痕迹保持不变。
* LLM Gateway 现在支持使用工作区凭据向 TypeSafe 的 System One API 直接传递请求。
* LangSmith 在转发请求之前将配置的 LLM 网关防护策略应用于 TypeSafe System One 提示状态。
* TypeSafe Jev 调用的 LLM 网关跟踪现在包括令牌使用情况，并按 TypeSafe 公布的费率计算成本。
* LangSmith 现在支持模型访问策略中的 TypeSafe，并为直接网关请求提供系统一示例。* 网关数据保护现在扫描整个嵌套 TypeSafe System One 状态对象和数组的字符串值，包括名称、id 和指令等字段。密文保留了网关积分和自带密钥请求的本机有效负载结构。

**2026 年 9 月 7 日至 14 日**

## 可观察性和评估

### 反馈

* 注释队列中的反馈现在按请求解析的身份进行归因，因此审阅者自己的答案会计入必填字段。
* 当通过 SDK 发送的分数违反工作区反馈键配置时，多部分摄取现在会接受请求并记录有关运行的错误反馈，并在注释中注明拒绝原因，而不是返回 400 来删除运行以及随之发送的所有其他反馈。
* 现在，当 session_id 无效但提供了有效的trace_session_id 时，注释窗格注释可以工作。

＃＃＃ 引擎* 引擎问题验证现在会在重播跟踪之前重建先前的线程轮次，因此在相同的对话上下文中判断后续故障。
* 现在，当准备重播跟踪达到运行 API 速率限制时，引擎问题验证会重试，而不是将其视为永久性故障并使结果不确定。

### 追踪

* 从 2026 年 9 月 14 日开始，引入 LangSmith SaaS 并延长保留的痕迹最多保留 180 天。超过 180 天的现有延长保留设置将应用为新跟踪的 180 天，超过 180 天的新设置将被拒绝。自托管和 BYOC 部署保持不变。 [Learn more](/langsmith/usage-and-billing#data-retention)。
* 跟踪项目上的聊天现在会读取屏幕上的过滤器、视图、时间窗口和选择，按所询问的内容而不是按为它们提供服务的应用程序来命名运行和线程，并在推理时说出正在处理的内容。
* 与侧边栏中的 LangSmith 聊天进行交互，包括对话历史记录和模型选择，使查看的运行或线程窗格保持打开状态。单击窗格外部并聊天仍会关闭该窗格。* 设置 Vertex AI 多区域位置（例如 `us` 或 `eu`）的模型配置现在可以到达正确的 Google 端点，而不是失败并返回 400。使用单个区域或 `global` 的配置不受影响。
* LangSmith MCP 现在包含一个 `list_model_price_maps` 工具，用于在工作区中搜索模型定价规则并对其进行分页。
* 跟踪树连接器线现在在行之间平滑连接。

### 提示和游乐场

* 现在，在 Context Hub 中的文件之间切换会保留选定的预览或源视图。
* 启用了 LLM 身份验证代理的组织可以在 Playground 和 Agent Builder 中选择 Google Vertex AI 模型，而无需在工作区中存储 Vertex 服务帐户密钥。
* Context Hub 存储库现在支持多达 1,500 个文件，允许具有更大技能集合的代理成功同步。
* OpenAI 模型配置下拉列表现在建议 gpt-6-astra。

### 数据集和实验* 轨迹在线评估器现在路由到正确的应用程序并接收轨迹输入。格式错误的配置会以可见错误的形式出现，而不是默默地产生空的评估。启用跟踪保留后，轨迹规则会延长每个已解析轨迹中最新跟踪的保留时间。

## 部署

* 从自定义应用程序列表中按名称或创建者查找自定义应用程序。
* 现在通过部署 API 更新安装或构建命令会创建新的修订版。 Docker 源拒绝这些命令，因为它们部署预构建的映像。
* 托管深度代理运行暂停以恢复凭据后，Slack 连接卡将被删除，而不是被确认替换，因此代理的回复是线程中的下一件事。
* Managed Deep Agent 在 Slack 凭据提示上暂停运行现在会在最后一个连接完成后恢复，而不是在连接所有集成后停止。

## 沙箱* LangSmith 云现在可以承担标记的客户 IAM 角色，以进行 ECR 存储库发现和快照映像拉取。
* 沙箱现在使用来宾内核的最大打开文件限制，允许高度并发的代理和子进程运行，而不会耗尽默认描述符上限。
* 现在，当目标 IP 和端口明确列入允许列表时，沙箱会将原始 TCP 连接传递到文字公共 IP 地址。这支持解析服务并直接拨打其公共 IP 的客户端。 [Learn more](/langsmith/sandbox-auth-proxy)。

＃＃ 行政* 当部署信息端点受到保护时，经过身份验证的服务启动检查现在使用端点身份验证。
* LangSmith Cloud 现在会在企业合同或取消的计划到期前几天向组织管理员发出警告，以便他们可以在失去访问权限之前续订。
* 工作区管理员可以从集成设置页面查看工作区级别的代理身份验证连接，包括身份验证类型和更新详细信息。
* 工作区管理员可以选择代理身份验证连接来检查其关联的凭据元数据，而无需暴露秘密或令牌材料。
* 内置工作区角色停止返回已停用的 repos:\* 和 run-rules:\* 权限，这些权限已重命名为提示：\* 和规则:\*，并在创建自定义角色时被拒绝。现在可以将内置角色的权限列表复制到新的自定义角色中。 [Learn more](/langsmith/organization-workspace-operations)。
* 组织 SSO 登录 URL 现在接受 `redirect_to` 路径，因此类似 `/sso/login/<slug>?redirect_to=/o/<org>/projects/p/<project>/r/<run>` 的链接会在 SAML 登录后出现在该页面上，而不是工作区根目录。* 组织操作员不能再向服务密钥授予组织管理员角色，也不能更改已拥有该服务密钥的服务密钥的角色。服务密钥也不能再改变自己的角色；必须使用另一个凭证才能进行更改。

### 法学硕士网关

* GET /v1/models 现在仅返回模型访问策略允许的模型，因此网关不再通告调用时会被拒绝的模型。
* 新模型访问策略现在包含生成的策略名称，您可以在创建之前保留或编辑该名称。
* 在选择后备时，LLM Gateway 使用每个已保存模型配置的提供程序和 API 首选项，因此 Bedrock Claude 模型使用消息 API，而不是OpenAI 兼容端点。
* 数据策略对话框现在在每个组织的数据保护下显示个人身份信息 (PII) 选项。没有 PII 权利的组织会发现它被锁定，并带有请求访问的链接。* LLM 网关在统一请求的 `x-langsmith-gateway-metadata` 响应标头中返回已解析的模型名称和成本跟踪提供商身份，包括配置的模型和后备。客户端跟踪可以使用这些值作为 `ls_model_name` 和 `ls_provider` 来准确定价，同时在回退中保留标准化定价模型名称。
* 模型访问策略现在可以通过启用新的“模型配置”提供程序来允许工作区保存的模型配置（全部或选定的几个）。到达配置的请求（包括解析为配置的后备候选者）对于调用凭据的工作区是允许的，而之前任何模型访问策略都会阻止它们。

**2026年8月31日至9月7日**

## 可观察性和评估

### 自动化

* 在加载预览中显示的示例运行时，使用跟踪或树过滤器配置评估器不再超时。

### 数据集和实验* 线程的“添加到数据集”弹出窗口现在提供“新数据集”，它会创建空数据集并将选定的线程添加到其中。
* 请求数据集以 100 以上的限制运行现在会返回 422 命名上限，而不是一般内部错误。
* 将求值器提示变量映射到单个消息（例如 `output.messages[0]`）现在会呈现该消息而不是空值。
* 使用不支持的完成输出验证示例现在会报告架构验证错误，而不是因内部错误而失败。
* 现在，将格式错误的共享令牌传递到共享数据集项目端点会返回命名错误值的验证错误，而不是内部错误。
* 轨迹批量读取现在在专用的集群内 gRPC 服务上运行，而不是在 `smith-go` 整体上运行，因此轨迹评估带来的负载和内存压力不再与 UI 和 API 流量竞争。
* 数据集 CSV 和 JSONL 导出现在需要数据集读取和下载权限。没有下载权限的直接 API 请求会返回禁止的响应。
* IssueBench 现在包含一个基准任务，用于比较 Opus 5 之前和之后的代理跟踪成本和轨迹回归。* 从编辑的集线器提示启动的数据集实验可以保存便携式网关模型配置，同时保留用于执行的变量映射。保存的草稿不包括运行时凭据，并与标准 LangChain SDK 保持兼容。
* 当编辑器卸载而其内容仍在刷新时，编辑界面（例如评估器表单、游乐场提示和数据集示例）不再出错。

### 引擎

* 当引擎将问题标记为重复时，问题标题现在会显示原始问题的重复链接，而不是包含其他问题 ID 的历史记录。

### 提示和游乐场* 现在，使用格式错误的 ID 请求、更新或删除 Playground 模型配置会返回命名错误值的验证错误，而不是内部错误。
* 现在，将空工件发送到提示画布会返回 422 命名缺失字段，而不是一般内部错误。
* Context Hub 现在以源模式在存储库中存储的确切字节上打开 Markdown 文件，并且保存更改不再重写您未编辑的文件。以前，富文本编辑器会在加载时重新序列化目录中的每个 Markdown 文件，这可能会去除 XML 样式的分隔符并向未触及的内容添加反斜杠转义符。
* Claude Fable 5.1 现已在 Playground 中的 Anthropic、Bedrock 和 Vertex AI 模型选择器中可用。
* 使用 LangSmith 网关模型保存的提示现在使用带有统一网关 URL 和 `LANGSMITH_GATEWAY_API_KEY` 秘密引用的标准 ChatOpenAI 清单，因此可以使用标准 LangChain SDK 拉取并运行它们。
* Playground 中的 Amazon Bedrock 模型现在公开与其他提供商相同的请求超时和最大重试选项，因此长时间运行的代理调用不再以 AWS 客户端默认值 60 秒被切断。* 网关预设保留其模型设置，并在重新打开时保持选中状态而不进行任何更改。您可以显式清除模型选择，新的网关配置不再预先选择模型或施加默认的输出令牌限制。
* Playground 现在使用经过身份验证的请求上下文通过配置的网关运行保存的 LangSmith 网关模型，包括具有绑定设置的模型。普通OpenAI和自定义端点模型保留其现有路由。

### 追踪

* 线程标题现在在每个线程视图中都有“添加到数据集”和“添加到注释队列”按钮，包括“消息”、“轮次”和“详细信息”，因此无需选择运行即可添加整个线程。
* 使用新的`/v2/threads/stats`端点来检索跟踪项目的线程和跟踪计数、延迟、令牌、成本和反馈统计信息。
* 线程查询客户端可以请求服务器发送的事件以逐步接收结果，同时保留光标分页。
* 在 ClickHouse 支持的自托管部署上使用 `/v2/threads/stats`，包括禁用 SmithDB 查询时。作用域跟踪和线程过滤器仍然需要 SmithDB，否则会被忽略；树过滤器是尽力而为的。

## 部署* 当 Slack 通道事件在到达托管深度代理之前失败时，例如交付失败、机器人令牌丢失、无法显示的中断或不明确的路线，它现在会在 `mda logs` 和部署日志 UI 中显示，而不是静默失败。
* LangSmith MCP 连接器在支持时使用客户端 ID 元数据文档，并保留动态客户端注册作为兼容性回退。
* 代理 OAuth 连接现在在授权后显示提供商品牌的结果页面，使成功和失败的连接尝试更加清晰。
* 托管深度代理通道回复现在命名缺失的工作区连接，并显示代理开发人员如何配置它，而不是仅报告一般运行失败。

## 沙箱

* 商业私有 ECR 注册表现在可以按需承担 AWS IAM 角色，支持存储库和标签搜索，同时避免保存的授权令牌过期。

＃＃ 行政* 自托管 LangSmith 运营商可以配置许可证到期前多少天会出现警告横幅并显示 `LICENSE_EXPIRATION_WARNING_DAYS`。默认保留 7 天。
* OAuth 授权会话现在接受 `owner_type` 和 `owner_id`，因此人员可以为用户或代理授权托管凭据。
* 工作区编辑者现在可以从“设置”>“资源标签”将资源分配给应用程序标签值，而不必遇到权限错误。 [Learn more](/langsmith/set-up-resource-tags)
* 工作区切换器现在除了工作区名称之外还接受工作区 ID，这样在仅知道工作区 ID 的情况下可以更轻松地找到工作区。
* OAuth 授权会话现在接受工作区所有者，从而允许在工作区中共享一个托管 OAuth 凭据。

### 法学硕士网关* 在 OpenAI 兼容模型配置上设置 `ls_provider`，以填充跟踪元数据并通过 LLM 网关将自定义模型与提供商特定的定价进行匹配。 [Learn more](/langsmith/ls-metadata-parameters#ls_provider)
* 当候选者在配置的超时内未返回响应标头时，LLM 网关后备链现在可以前进到下一个模型。标头到达后，活动响应流继续。
* 使用会话或 OAuth 持有者令牌进行身份验证的网关请求在内部路由中保留其身份验证和工作区上下文，包括模型回退。当请求需要另一个网关跃点时，这可以防止身份验证失败。

**2026 年 8 月 24 日至 31 日**

## 可观察性和评估

### 追踪

* ABAC 策略可以授予对匹配项目跟踪的访问权限。
* 直接在tracing中打开部署线程。
* 更清晰的引擎问题操作现在显示在痕迹上。
* 您可以通过公共API读取共享线程。
* 跟踪和树过滤器现在适用于线程评估。
* 不受支持的运行过滤器现在返回更清晰的错误。
* Studio Trace 嵌套运行选择现在可以正常工作。
* 网关使用情况视图可以打开过滤的跟踪。

### 数据集和实验* 实验评估器列名称现在使用完整的列宽。
* 您可以克隆模型配置。
* 在跟踪项目中更容易找到调整的评估器。
* 数据网格现在适应放大的浏览器字体。
* 表格错误会持续公布。
* 仪表板十字线在图表之间保持同步。
* 引擎聊天启动器现在会提出问题。

### 引擎

* 引擎现在使用应用程序范围的项目计数。
* 在 Linear 中创建现有的引擎问题。
* 您可以直接从工具栏打开引擎问题的拉取请求。
* 引擎问题与 Linear 保持同步。
* 引擎现在在侧边栏中显示发布公告。
* 引擎现在可以区分缺失的功能和错误或部分连接的工具，从而减少误报功能差距问题。
* 引擎修复的拉取请求现在会自动打开。
* 现在，从引擎问题打开第二个链接跟踪可以可靠地工作。
* 开放 PR 也适用于落后于基础分支的修复。
* 引擎使用费用现在减少 40% 使用积分。

### 网关* 较新的 OpenAI 型号现在通过 Amazon Bedrock 路由。
* 尾部斜杠现在适用于 LLM 网关路由。
* 现在可以防止递归 LLM 网关配置。
* PII 编辑现在是一项单独的 LLM Gateway 权利。
* Claude Max OAuth 流量现在不包括在网关支出中。
* 保存的模型配置现在可以在统一的 LLM 网关端点上运行。
* 自定义提供商现在可以在统一的 LLM 网关端点上工作。
* 网关数据策略默认可用。
* 您可以在LLM网关路由中使用保存的模型配置。
* Gemini Enterprise Agent Platform 网关现在支持现有的 Web 凭据。
* 现在尊重OpenAI兼容的API基本路径。
* 自定义提供商配置变得更快。
* 默认情况下，LLM 网关跟踪不再捕获请求和响应内容。
* 长期 API 密钥现在可在网关快速入门中使用。

### 平台和部署* 专用部署现在至少运行两个副本。
* 运行规则现在支持 Redis 集群安全模式。
* 线程注释队列现在可在自托管部署中使用。
* 线程自动化可以添加到自托管部署中的注释队列。
* 沙箱执行超时错误更加清晰。
* 更新沙箱的代理配置不再与启动冲突。

### 舰队

* 队列沙箱 API 现在可与外部 OIDC 身份验证配合使用。
* 车队计算机在本地保存上传的 Excel 工作簿。
* 检查 Outlook 日历的可用性。

**2026 年 8 月 17 日至 24 日**

## 可观察性和评估

### 数据集和实验* 注释队列中的自由格式标题项现在支持可选的正则表达式验证器。与配置模式不匹配的审阅者评论将被阻止保存，并出现内联错误，而不是默默地保留。
* 组织管理员可以直接从暂停的评估器警告和禁用切换工具提示中打开调整的评估器设置。其他用户会看到联系组织管理员的指南。
* 注释队列现在支持数据格式设置，该设置可在审阅时隐藏运行输入和输出中选定的 JSON 路径；通过示例运行生成的复选框选择字段，或手动键入路径。仅适用于运行项目，不适用于线程。
* Tuned Evaluator 现在隐藏在 BYOC 工作区和自托管部署中，其中 LangChain 托管推理不可用。

### 追踪* 将鼠标悬停在跟踪瀑布视图中的栏现在会显示与运行树相同的运行信息工具提示，包括开始和结束时间、第一个令牌的时间、令牌和成本细分以及标签。
* Insights 现在推荐使用 GPT-5.6 Terra 和 Claude Sonnet 5 进行思考，加上 GPT-5.6 Luna 进行OpenAI 总结。
* 现在，从 Insights 类别打开跟踪会将跟踪窗格标题保留在窗格内：当窗格对于全尺寸按钮来说太窄时，标题操作（包括在 Studio 中运行）会切换到紧凑形式。
* LangSmith 聊天现在读取为其所做操作的记录。它运行的每个工具都有一行命名操作及其作用，只需单击一下即可获得结果；当它执行一项计划时，就会出现一个计划，并且子代理会显示它正在执行的步骤。长结果折叠到可读高度，文件和差异呈现为文件和差异，并且面板可以调整大小或停靠到侧边栏。
* 在 langchain 和人类轨迹提取器中添加一个防护，以防止当运行的消息字段未存储为列表时出现错误，与 vercel 和 otel 适配器一致。
* 不适合表格列的见解类别名称现在会在悬停时显示其完整文本。* 见解表列现在可以缩小到超出其标题标签，截断时悬停时可显示完整的标题文本。
* 现在，当从跟踪项目打开时，线程详细信息窗格会一致地滑入视图。
* 现在打开问题的共享链接会加载该特定问题，包括标记为忽略的问题，而不是显示列表中的第一个问题。
* 使用裸“gpt-5.6”模型 ID 运行现在可以正确计算成本。定价规则以前仅匹配“gpt-5.6-sol”id 变体。
* 受控输入不再创建冗余的本地状态更新，从而防止在跟踪过滤器中输入时罕见的页面崩溃。

＃＃＃ 引擎* 问题的重复图表现在用日和月轴标记其 x 轴，而不是在每个刻度上重复月份，运行其窗口到当前，并说明上次看到该问题的时间。几个月前不再出现的问题看起来不再像今天早上再次出现的问题。
* 复制修复现在粘贴诊断、链接跟踪和LangSmith CLI 命令，以及静默 PR 标记。当连接的存储库中的 PR 包含该标记时，引擎会附加它并显示打开、关闭或合并状态。
* 引擎问题列表中的每一行现在显示列表排序、标记和右对齐的时间戳； “5 天前创建”、“3 小时前更新”、“11 分钟前查看”；代替跟踪计数。将任何问题日期悬停在行或问题标题中，都会一起显示创建时间、更新时间和上次查看时间。
* 引擎概览不再显示重复的配置按钮。引擎设置仍然可以从问题板工具栏获取。* 现在，引擎问题板的排序完全按照所选字段（严重性、上次查看时间、上次更新时间、创建时间或跟踪数量）进行排序，包括已解决和已驳回的问题。状态和其他过滤器会立即隐藏不匹配的情况，并且每个板都会记住其在浏览器中的排序和过滤器。
* 修复面板可以将链接的 GitHub 拉取请求与问题分离，而不关闭它，因此可以在之后附加不同的 PR。
* 问题 API 接受 `trace_id` 查询参数，该参数仅返回从该跟踪链接的运行的问题。
* 现在，在引擎页面上搜索项目切换器会像跟踪项目列表一样匹配项目名称，而不是返回松散相关的项目。
* 从引擎问题打开的拉取请求现在从修复运行自己的提交消息中获取其标题和描述，因此它解释了审阅者正在查看的更改，而不是重述问题报告。每个修复 PR 也会链接回它所来自的问题。
* 侧边栏不再在“跟踪”链接上显示“尝试引擎”促销弹出窗口。* 列出具有数万个对话的工作区的 Slack 频道需要多个 Slack 的速率限制窗口。背景刷新现在有一个跨越它们的预算，因此选择器会被填充而不是保持空白。
* 用于观看警报的 Slack 频道选择器现在向左打开，使完整频道列表在问题面板中可见。
* 引擎问题列表现在以默认排序打开，先列出已发现新跟踪的受关注问题，然后打开并修复工作，然后安静受关注问题，最后是已关闭和忽略的问题。每个组内的严重性和最后出现的订单问题。
* 引擎问题列表的状态过滤器现在仅涵盖分类状态；打开、已解决和错误标记；其中“开放”包括在飞行或监视下修复的问题。新的活动过滤器独立地选择这些活动，因此过滤到“打开”不再隐藏引擎正在积极处理的问题。
* 独立引擎页面现在直接链接到所选项目的跟踪视图。* LangSmith Chat 现在可以读取您打开的问题之外的问题板，根据首先分类的问题、最近触发的问题或引用最多痕迹的问题对问题进行排名，并衡量板在您选择的时间段内如何分解、重复、传播和趋势。在告诉您故障是否真实之前，它还会根据其引用的痕迹检查问题。
* 列出 Slack 频道会在固定页数后停止，因此包含数万个存档对话的工作区的频道列表会悄悄缩短。分页现在一直运行，直到 Slack 报告列表末尾为止。

### 提示和游乐场

* 现在可以读取、具体化、克隆和编辑链接目录下包含旧文件的 Context Hub 存储库。读取使用链接的目录内容，下一次成功的编辑将删除冲突的旧条目，而不更改链接的存储库。

### 监控和警报* 创建和编辑警报操作现在保留在粘性页脚中，因此您无需滚动到表单底部即可提交更改。 [Learn more](/langsmith/alerts)。
* 随着时间的推移流速率模板现在仅将带有第一个令牌时间的运行除以 LLM 运行，因此新图表与 LangSmith 中其他位置显示的流速率相匹配。
* 在 LangSmith 设计系统中添加可重复使用的 BarChart 组件，标准化分组和堆叠条形图、水平和垂直布局、多值轴、阈值带、交互和键盘可访问性。
* Webhook 测试通知现在显示目标的 HTTP 状态和原因短语，帮助您诊断 URL、可用性和身份验证失败。

### 自动化

* 线程 webhook 和注释队列自动化现在显示线程过滤器而不是运行过滤器，并且不再默认为 Is Trace = true。
* 范围到线程的自动化规则现在显示项目的线程空闲时间，并提供在项目设置中更改它的链接。

## 部署* Studio 聊天现在显示提供程序内置工具（例如 web_fetch 和 web_search）的结果，并将一系列连续的工具调用分组到单个可折叠条目中，而不是每次调用一行。
* 自托管部署表单现在保留应用程序和队列容器的部分 CPU 请求和限制值。
* 当启用 Redis 集群 TLS 时，GCP Redis IAM 集群发现现在使用 TLS，允许自托管部署将 IAM 身份验证与需要 TLS 的 Memorystore 集群结合起来。
* 当图形窗格较窄时，Studio 将部署和连接控件切换为紧凑图标，从而防止工具栏操作重叠。
* 部署概述现在显示高 Postgres 磁盘使用率和挂起的运行计数，因此操作员无需打开监控即可发现问题。

## 沙箱* 沙箱现在通过只读、主机服务的文件系统挂载 Context Hub 存储库，因此可以直接访问文件，而无需轮询异步来宾实现。存储库更新以原子方式出现，挂载可通过内存支持的停止和启动进行恢复。
* 在创建或捕获快照时附加自由格式的描述，以及代理规则和代理配置。描述被存储并在读取时返回，因此您可以向代理提供其沙箱映像和网络访问功能的简单语言摘要。
* 沙盒文件下载现在接受 Range 标头，因此您可以获取大文件的一部分或恢复中断的传输，而不用重新开始。响应携带 ETag 以实现安全恢复，并且相同的路径响应 HEAD，报告文件的大小而不传输它。* 您现在可以创建一个签名链接，无需 LangSmith 凭据即可下载单个沙箱文件，因此文件可以传递给浏览器或任何无法携带 API 密钥的客户端。链接由沙箱服务域提供，除非您设置expires_in_seconds，否则永远不会过期，并且可以固定响应内容类型和处置。链接的内容会无限期缓存，因此在文件更改时创建新链接。
* 沙盒代理规则和回调不再接受 `*.com` 或 `*.co.uk` 等 match_hosts 模式，这些模式会将注入的凭据发送到顶级域下的每个主机。通配符现在必须命名可注册域，例如 `*.example.com`。
* GET /v2/sandboxes/boxes 现在带有 page_size 和不透明光标的页面，返回项目和 next_cursor。限制和偏移参数以及沙箱和偏移响应字段仍然有效，但已弃用。
* 更新沙箱的代理配置不再需要沙箱运行。停止的沙箱会存储新配置并在下次启动时应用它，而不是拒绝请求。* GET /v2/sandboxes/snapshots 现在具有 page_size 和不透明光标的页面，返回项目和 next_cursor。限制和偏移参数以及快照和偏移响应字段仍然有效，但已弃用。

## 管理

* 组织管理员现在可以从角色设置页面删除自定义角色。在重新分配之前，无法删除用户、SCIM 组或 SSO 设置仍在使用的角色。
* 组织设置中的每个数据平面卡现在其名称旁边都有一个复制按钮，因此您无需打开开发工具即可获取数据平面 ID。
* 自定义角色现在可以独立于反馈提交授予feedback-configs:create、feedback-configs:update 和feedback-configs:delete，因此角色的范围可以限定为提交反馈，而无法创建、编辑或删除反馈配置（标题）定义。
* 计费设置现在将两个信用选项卡命名为“信用使用”（以前称为“合同使用”）和“信用授予”（以前称为“信用”）。信用使用情况根据您的预付费网关信用来跟踪燃尽情况。
* Storybook 概述现在将每个组件卡链接到其专用页面，并显示准确的进度示例。* 登录验证码现在显示在活动电子邮件或 SSO 字段旁边，同时在切换方法时保留输入的表单值。
* 工作区角色可以授予 API 密钥创建和删除权限，而无需授予完整的工作区管理权限。密钥管理员可以将服务密钥范围限定在允许的工作区并分配不受限制的角色。

### 法学硕士网关

* Gateway Credits 余额卡现在解释了由LangChain 托管的积分访问模型，并且 Gateway 主页快速入门指出运行请求会产生跟踪费用，但不会产生额外的 LangChain 费用。
* 现在，在 Gateway 主页快速入门中针对 Gateway Credits（托管模型）运行请求可以设置每月支出限额，与“自带密钥”流程相匹配。
* 网关主页顶部的三张卡片；支出限制、模型回退和网关使用；现在是静态方向内容，而不是可点击的快捷方式，因此它们读取为 LLM Gateway 功能的快速摘要，而不是导航。* 当工作区机密中缺少所需的提供程序 API 密钥时，LLM 网关现在返回 424 失败依赖项，而不是一般的 400 错误请求。错误响应还标识了丢失的机密并解释了如何解决它。
* LLM Gateway 浏览器快速入门现在允许您在推荐的位置内嵌创建每月工作空间支出限制，而不是打开单独的对话框。
* 从 Gateway 主页启动的 API 密钥模式现在默认为个人访问令牌，并隐藏不适用于新网关用户的服务密钥、密钥类型和默认工作区字段。有效期上限为 30 天。
* Gateway Credits 余额、保单支出和 Gateway Monitoring 的支出统计数据、图表和表格现在显示 `&lt;$0.01` 对于低于 1 美分的正金额，而不是将其四舍五入到 `$0.00`，因此少量支出不再看起来像什么都没有发生。
* LLM Gateway 现在为每个组织转发 Claude Code Max OAuth 凭据，无需工作区 Anthropic API 密钥。* LLM Gateway 支出控制和数据保护策略现在在重点侧窗格中打开，使操作在标题中可见，并在丢弃未保存的更改之前发出警告。
* 网关跟踪现在带有一个 `gateway.credential_source` 元数据字段，命名为每个上游 LLM 调用付费的凭证（`credits`、`byok`、`subscription_oauth` 或 `platform_managed`），允许您分别过滤和绘制网关积分使用情况与自带密钥使用情况，以及`gateway.provider` 字段命名为呼叫提供服务的提供商路由。
* 默认网关支出和速率限制可以跟踪并为配置的 X-Gateway 请求标头的每个值强制执行单独的存储桶。
* LLM Gateway 速率限制创建和策略编辑现在使用带有未保存更改警告的重点侧窗格。新策略接收描述性生成的名称，并且可选的自定义标头条件分组在高级部分下。
* 网关支出限制表单可以配置自定义标头存储桶，成本策略表显示哪个标头分隔每个默认限制。
* LLM Gateway 现在通过本机和统一的响应和聊天完成端点支持 xAI API 密钥和 Grok 模型，并具有跟踪和支出归因。 [Learn more](/langsmith/llm-gateway)。* LLM 网关后备策略现在可以通过原生提供者模型和保存的模型配置的有序链路由失败的提供者模型请求。配置哪些 HTTP 状态代码前进到下一个候选状态代码，而成功的请求则直接继续到原始模型。
* 模型回退选项卡现在允许您创建和管理提供者模型的自动回退链。选择订购的备份模型或保存的模型配置，选择哪些 HTTP 错误触发回退，并复制现成的网关请求示例。
* LLM 网关模型回退策略现在可以在使用 OpenAI 聊天完成、OpenAI 响应或 Anthropic 消息格式的提供商之间路由。网关为统一和直接提供商端点转换请求、非流响应和流响应。

**2026 年 8 月 10 日至 17 日**

## 可观察性和评估

### 数据集和实验* 注释队列表现在将队列内容标记为项目而不是运行，涵盖单运行和成对队列。
* 输入、输出或元数据键包含冒号的数据集现在可以导出为 CSV。这会解锁从带有反馈的运行构建的数据集，其中反馈存储在`source_run_feedback:<key>`元数据密钥下。
* 托管评估器配置不再显示评估器跟踪控件。
* 数据集和实验表现在使用数据集列标题标记数据集名称，使数据集和实验之间的关系更加清晰。

### 监控和警报

* 在“所有时间”不可用的仪表板和其他界面中，清除日期选择器中的两个日期现在会禁用“应用”，而不是静默提交无法加载的所有时间范围。
* 现在，从仪表板图表的运行表打开运行会显示单个跟踪窗格，而不是在第一个窗格后面堆叠第二个相同的窗格。

### 自动化* 使用保存的自定义提供程序模型配置（OpenAI兼容或Anthropic兼容）配置的在线评估器现在在实时跟踪上使用该配置的端点和凭据，而不是因权限错误而失败。
* 非管理员用户现在可以保存评估者对数据集、跟踪项目和线程窗格的编辑，而不会遇到保留权限错误。
* 按线程分组的自动化现在可以为每个匹配的对话添加一个注释队列项，因此审阅者可以检查整个线程，而不是仅检查一次运行。
* 线程 webhook 和注释队列自动化现在显示线程过滤器而不是运行过滤器，并且不再默认为 `Is Trace = true`。

＃＃＃ 引擎* 即使 Slack 速率限制请求，Slack 频道列表现在也会在后台刷新，因此大型工作区不再丢失选择器选项。
* 引擎修复运行不再为每个代码修复推送一个分支。提交被停放在隐藏的引用上，并且当您打开拉取请求时会创建分支，因此连接的存储库会保留一个干净的分支列表。
* Engine 现在仅在其公告区域中突出显示 Slack 通知，并继续尊重之前的解雇通知。
* 未读引擎问题现在会在标题右侧显示一个较浅的品牌点，因此新问题更容易扫描，而不会与标题竞争。

### 追踪* 线程详细信息中的轮数视图已被弃用，取而代之的是消息或详细信息视图，LangSmith Cloud 于 2026 年 10 月 31 日删除了它，而自托管则在 v17 中删除了它。
* 线程注释队列和 webhook 自动化现在需要 SmithDB 查询。
* LangSmith Chat 现在除了现有的 OpenAI 型号外，还提供 GPT-5.6 Sol、GPT-5.6 Terra 和 GPT-5.6 Luna。
* LangSmith 现在可以识别包含时间戳前缀的运行和跟踪 ID 的旧跟踪链接。
* 跟踪快速入门现在打开时会选择 Deep Agents，并以 Deep Agents、LangGraph 和 LangChain 框架指南开头。
* 跟踪详细信息现在会在专门的网关部分中显示 LLM 网关结果、策略限制、所选模型和回退尝试。被网关阻止的错误 LLM 运行也会在跟踪树中显示“已阻止”徽章。

## 部署* LangSmith 服务现在接受 IPv4 和 IPv6 连接。
* 部署现在可以更可靠地解析最新的代理服务器版本，防止由于请求超时而导致修订创建速度缓慢和重复修订，尤其是在亚太地区。
* LangSmith 使用 Microsoft Entra ID 身份验证进行独立 Redis 的工作人员现在可以成功启动，并在事件循环启动后继续刷新凭据。

## 沙箱

* 将 git 存储库挂载到沙箱中不再默默地失败。克隆现在信任沙箱的证书包，因此存储库显示在其安装路径中，而不是从空目录开始。
* 沙箱现在保留最近的 CPU、内存和网络使用历史记录，从而更容易了解资源消耗和诊断性能瓶颈。
* 现在，通过沙箱服务 URL 的 WebSocket 连接可到达您的服务，且其查询字符串完好无损。使用查询参数（例如 Vite 的 HMR 令牌）验证自己的 WebSocket 的开发服务器现在可以连接而不是失败。

＃＃ 行政* 出现确认消息后，注册页面动画与英雄内容保持一致。
* 拥有数据集、项目或提示的“创建时标记”权限的用户现在可以在创建这些资源时查看和应用标记，而不仅仅是工作区管理员。
* API 密钥页面现在按密钥、描述和工作区筛选完整分页列表中的密钥。
* 组织使用情况仪表板再次呈现其图表；以前，即使存在使用数据，它们也可能显示为空白，仅显示工作区图例。

### 法学硕士网关* 通过统一的 LLM 网关向基岩模型发出的请求现在使用每个模型系列支持的 API 格式。 Anthropic 模型使用消息，OpenAI 模型使用响应，其他 Bedrock 模型使用聊天完成，防止 Claude Opus 等模型出现不支持的 API 错误。
* LLM 网关现在可以使用假定的 IAM 角色或 AWS 访问密钥（而不是静态 Bedrock API 密钥）访问 Amazon Bedrock，并且在配置多个凭证类型时，现有的 Bedrock API 密钥仍然优先。
* LLM 网关快速入门现在隐藏了没有网关调用权限的工作区成员的运行请求操作。
* LLM 网关响应现在包括描述网关路由、限制、防护活动和上游错误的 `X-LangSmith-Gateway-Metadata` 标头，客户端可以将其作为 `ls_gateway_info` 元数据附加到自己的跟踪中。

**2026 年 8 月 3 日至 10 日**

## 访问控制* 访问策略端点现在将错误报告为 RFC 7807 问题详细信息。错误消息从 `error` 字段移动到 `detail`，语义无效的请求正文返回 HTTP 422。
* 将资源标签键或值描述设置为`null`，通过PATCH API将其清除。
* 当客户端请求机密身份验证方法时，与托管 LangSmith MCP 服务器的新连接无法注册。现在，动态客户端注册会在这种情况下发出公共客户端，而不是返回错误，因此从 Claude 和其他 MCP 客户端进行的连接可以再次正常工作。
* 角色权限和访问策略更改现在可以可靠地使缓存的授权结果失效，包括在较新的更新后提交较旧的事务时。
* LangSmith 现在一旦权限发生变化就会刷新缓存的角色访问策略，从而防止分割平面部署中出现过时的授权决策。
* 会员设置页面上的“活动”、“待定”和“停用”选项卡现在在第一次单击时即可切换，同时保持分页和排序同步。

## 数据集和实验* 附件和对象下载现在始终声明浏览器应如何处理响应。类型无法识别的文件或存储时没有类型的文件将作为下载提供，而不是在页面中呈现。
* 现在，从“数据集”或“主页”空状态创建数据集会打开新数据集，而不是短暂显示“未找到页面”屏幕。
* 数据集 JSON 模式描述现在可以安全地呈现在编辑器工具提示中。
* 使用 `dataset_id`（不是格式良好的 UUID）创建或验证示例现在返回 422 命名字段而不是 500。
* 列出或计数包含不支持的 `filter` 表达式、不可过滤的属性或值不是有效 JSON 的 `has(...)` 比较的示例，现在返回 422，命名 `filter` 参数，而不是 500。
* 创建实验不再转换同名的现有跟踪项目。存在冲突时重命名实验或选择新的项目名称。
* 滚动浏览大型实验比较结果不再在每次延迟加载时重新获取示例的第一页，从而减少冗余网络流量并减少加载时间。

## 监控和警报* 当标题或描述很长时，仪表板上的图表标题不再溢出或换行，描述现在会使用显示全文的悬停工具提示进行截断。展开图表操作还采用了标准图标按钮悬停处理。
* 警报预览现在处理整数元数据及其字符串表示形式与警报评估一致。

## 引擎

* 为组织禁用引擎或为项目暂停引擎现在会提供一个简短的提示，询问原因，并带有可选注释。只需轻轻一按，即可直接进入团队建设引擎。
* 引擎支出控制现在解释说，新的运行会在每月限额处暂停，而已经进行的运行可能会完成并增加超出该限额的计费支出。
* 在引擎打开之前，引擎选项卡在跟踪项目时再次可见，因此管理员可以启用它，成员可以请求访问权限，个人组织可以升级，所有这些都可以通过选项卡本身进行。
* 引擎 GitHub 设置现在链接到 LangSmith 云和自托管部署的设置说明，在连接失败时提供更清晰的指导。* 非编码代理板上的引擎扫描应用配置的优先级芯片、用户指令和跟踪范围过滤器，而不是检查整个项目。
* 引擎问题描述现在保留 Markdown 段落边界，因此更新、其他症状和更正仍然易于扫描。

## 反馈与评价

* 反馈修正现在可以将分数重置为其原始值，包括零。
* 在实验比较视图中可以再次选择按元数据分组和元数据列。
* 反馈卡源行中的长评估者姓名现在会被截断，而不是延伸到卡之外，并且当某个键有多个条目时，更正后的分数会使其编辑控件远离分页箭头。
* 现在，即使两个类别映射到相同的数字分数，也可以将反馈值切换到不同的类别。以前，更改是在运行详细信息和注释队列规则中默默删除的。
* 除非您有权更新反馈，否则用于更正评估者分数的铅笔现在已隐藏。以前它对任何可以看到分数的人都会出现，并且保存更正失败。* LangSmith 现在在呈现评估提交链接时拒绝带有凭据的和非 GitHub 远程 URL。
* 当您在注释队列（包括成对队列）中查看运行中存储的附件时，现在会显示该附件。以前仅显示运行输入或输出中内联的媒体。
* 当评估者没有筛选器时，评估者支出表会使“所有运行”筛选器标记保持非活动状态。
* 评估者页面上的每日评估者支出、每周总计和支出限制监控现在尊重当前选定的应用程序，而不是显示所有应用程序的数据。
* 评估者支出图表再次将其评估者和项目/数据集分组控制保留在图表标题中，以便于访问。

## 追踪和可观察性* 通过网关的统一端点发送的聊天模型运行与提供商/模型段现在匹配模型定价规则，产生准确的跟踪成本。
* 见解报告仅分析跟踪，因此报告过滤器中的“Is Trace”条件现已修复。将其设置为 false 之前会生成一份成功运行但从未发现任何见解的报告。
* LangSmith Chat 现在尊重工作区 OpenAI 模型配置上的提供商 API 设置。为响应 API 配置的模型不再回退到聊天完成，这会导致在设置推理工作时较新的推理模型失败。
* 消息上的大型 PDF、JSON 和 CSV 预览现在呈现，而不是显示空框架，并且 PDF 和 JSON 预览在扩展控件旁边获得了在新选项卡中打开控件。
* 跟踪视图现在从 SmithDB 获取令牌和反馈统计信息，而无需尝试不可用的 ClickHouse 查询。
* 线程详细信息中的瀑布式过滤器现在可以保持深度嵌套的匹配可见，并在新摄取的跟踪仍然出现时保留过滤器控件。* LangSmith MCP 的`fetch_runs` 工具现在可以包含调用参数，包括发送到 LLM 的工具和函数模式，以便更轻松地进行工具调用诊断。
* PDF 附件图标现在与附件列表中的其他文件类型保持一致。
* 线程查询 API 现在通过 `trace_filter`、`tree_filter` 和 `thread_filter` 支持跟踪、运行树和线程级过滤表达式。
* 当跟踪查询超时时，公共共享跟踪链接现在会显示“暂时不可用，请重试”消息，而不是误导性的“未找到跟踪，请请求所有者重新共享”消息。
* 单击未配置所选型号 API 密钥的启动提示现在会显示添加密钥表单，与键入消息相同，而不是使请求失败。

## 提示和游乐场* 现在，当未配置凭证密钥时，Gemini Enterprise Agent Platform 上的 Claude 模型可以在 Playground 中成功加载，与 GCP Workload Identity 或 AWS IRSA 下的现有 Gemini 行为相匹配。
* 提示页面现在支持按提示类型、提示标签和提交标签进行过滤，因此您可以快速将列表范围缩小到您要查找的提示。
* 当必需的 Bedrock、Azure OpenAI 或 Gemini Enterprise Agent Platform 提供程序字段留空时，模型配置现在显示内联错误，而不是静默保存。
* Studio 的聊天窗格不再在发送消息和第一个流式令牌之间显示“无数据”占位符。现在，一旦有要显示的内容，就会显示助理消息。
* Playground 现在将丢失的 AWS 凭证和其他 Bedrock 拒绝报告为带有提供商自己的消息的请求错误，而不是一般的服务器错误。
* Studio 聊天现在显示已过的响应状态，保留完整的流式响应，并跟踪新的输出，而不会中断向上滚动的读者。

## 自动化* 现在可以通过 API 手动触发自动化规则。 `POST /runs/rules/{rule_id}/trigger` 和 `POST /runs/rules/trigger` 的 `rule_ids` 形式之前为每个请求返回 500。
* 您可以手动触发工作区中的任何自动化，包括仅 Webhook、仅警报和扩展保留规则。以前，触发端点仅识别操作的子集，并返回未找到其余操作。
* 配置了 OpenAI 兼容或 Anthropic 兼容自定义端点的在线评估器现在在实时跟踪中使用该端点自己的 URL 和 API 密钥，而不是因身份验证错误而失败。自定义端点上的评估者不计入评估者支出限制。

## 部署* 自托管部署表单现在支持 Redis CPU 和内存请求和限制。配置的值将应用于 Kubernetes Operator 管理的 Redis 工作负载。
* 使用平台默认 LangGraph API 版本的部署现在可以正确地重用匹配的图像，而不是开始不必要的重建。
* 进入公共预览版的托管深度代理部署报告其正常部署使用情况。
* 现在，回滚从上传的源存档创建的部署会重新部署该修订版的存档，而不是最新的存档。
* 托管深度代理部署的详细信息侧边栏现在链接到保存其部署指令、技能和内存的 Context Hub 存储库。存档的存储库带有标签，因此上下文何时不再存在非常清楚。

## 沙箱* 恢复暂停的沙箱现在会检查组织的实际沙箱配额，包括特定于计划的限制，而不是默认上限。真正超过配额的请求将返回 429 和配额消息，而不是 502 Bad Gateway。
* 自托管 LangSmith 现在仅当部署许可证包含沙箱访问时才启用沙箱 API 和 UI 访问。
* 在线自托管 LangSmith 安装现在可在启用回拨使用报告时报告最终的沙箱正常运行时间和资源使用情况以进行计费。离线安装和选择退出安装不会发送沙箱使用情况。

＃＃ 行政* 现在，当您将鼠标悬停在页脚菜单中的组织行上时，会打开组织子菜单。
* 自托管部署每 5 分钟而不是每 24 小时刷新一次许可证，因此权利更改会在更改后立即生效。失败的刷新不再重新启动服务，它会继续使用上次验证的许可证，直到该许可证到期。调整旋钮现在为 LICENSE_REFRESH_INTERVAL_SECONDS（默认 300），取代了 LICENSE_REFRESH_INTERVAL_HOURS。
* 使用 Cmd+K 搜索工作区现在会突出显示组织标题中的查询，从而清楚地表明为什么与组织名称匹配的术语会返回该组织的所有工作区。
* 帐户菜单现在提供“获取帮助”。企业用户可以在LangSmith提交支持请求，而其他云用户则被定向到支持门户。
* 计划和定价页面现在保留浏览器后退和前进触控板手势并将计划卡居中。

## 法学硕士网关* 现在，当以用户跟踪代码发送时，通过 LLM 网关中的网关信用模型向 Moonshotai/kimi-k3 和 Moonshotai/kimi-k2.6 发出的请求将与价格图进行匹配。
* LLM Gateway Use 现在提供交互式支出图例、一致的图表布局和可见的工具提示。单系列视图清楚地解释了与用户无关的支出，而不是显示空图表。
* 您现在可以购买低至 4.50 美元的 Gateway Credits，相当于 3 个 LCU。
* 通过 LLM 网关的 Bedrock 请求现在使用 Amazon Bedrock 价格图，以便正确计算其成本。
* 信用余额现在显示在连接卡上方，并且成本控制、模型回退和支出监控的快捷方式卡保持可见（锁定，并带有“升级计划”提示），而不是对于开发人员计划组织消失。
* 成本控制、速率限制和模型回退选项卡现在通过策略表上方的创建按钮和文档链接来解释尚未生效的内容。每个选项卡的创建按钮、对话框标题和提交按钮也共享一个标签，例如“创建支出限额”而不是通用的“创建策略”。

**2026 年 7 月 27-31 日**## 可观察性和评估

### 数据集和实验

* LangSmith 公开注释队列项端点，用于通过公共 API 和 SDK 生成流程添加、列出、更新、删除、计数、定位和查看运行或线程队列项。
* 现在，无论浏览器报告的内容类型是什么，都可以上传 .csv 或 .jsonl 数据集。 Windows 浏览器将 .csv 文件标记为 Excel 类型，这此前会导致有效上传失败。也接受大写文件名，例如 DATASET.CSV。
* 数据集或跟踪项目上的评估器列表现在显示评估器的当前名称，而不是附加时的名称。重命名后反馈键不会发生变化。
* 实验比较网格中的元数据列（包括 `example.metadata.<key>`）现在呈现其值而不是保持为空。* LangSmith 将 SmithDB SDK 迁移指南替换的每个旧端点标记为已弃用：v1 运行查询和检索端点、v1 运行共享和公共运行读取端点、`POST /api/v1/datasets/{dataset_id}/runs` 以及注释队列运行端点。现在，所有这些都使用 `Deprecation: true`、2027 年 1 月 31 日的 `Sunset` 日期以及指向迁移指南的 `Link` 标头以及（如果存在单个替换）后继端点进行响应。 [Learn more](/langsmith/smithdb-sdk-migration)。
* 当启用 SmithDB 查询并禁用 ClickHouse 查询时，数据集实验表可以按反馈分数排序。
* 注释队列项 API 使用 project_id 来跟踪项目。请求主体还接受 session_id 作为别名。
* 数据集示例视图恢复示例详细信息和选项卡导航之间的清晰间距。
* 成对注释队列再次运行，包括禁用 ClickHouse 查询支持时创建反馈所需的跟踪项目 ID。
* 现在，从实验结果网格中更正评估器分数会立即更新单元格及其弹出窗口，而不需要刷新页面。
* 配置评估器窗格的标题和模板导航再次在深色模式下绘制与窗格本身相同的背景。* 数据集和运行附件现在可以在自托管部署中预览、打开或下载之前解析相对签名的下载 URL。

### 监控和警报

* 在LangSmith设计系统中添加可重复使用的ChartCard组件，标准化图表标题、移动、展开和溢出操作、响应式全角布局以及图表和图例间距。

### 引擎

* 现在，一旦引擎将新的匹配跟踪链接到引擎问题板上，引擎问题板上已解决的问题就会返回“打开”。此前，跟踪记录已作为证据归档，但该问题一直处于关闭状态，因此出现的问题从未在主板上重新出现。被驳回的问题仍被驳回。
* 问题详细信息标题现在将类别和标签徽章呈现在与标题相同的行上，而不是将它们堆叠在下面，从而收紧标题并减少垂直空间的浪费。
* 在问题板上配置 Slack 通道或 Webhook 目标时，不再提供“引擎未能完成运行”触发器。已订阅的目的地会继续收到这些通知。* 引擎运行的 Webhook 和沙箱链接现在可从 LANGSMITH_PUBLIC_API_ENDPOINT 解析外部可访问的 API 库，先回退到 LANGCHAIN_PLATFORM_ENDPOINT，然后再解析 LANGCHAIN_ENDPOINT。其图表仅设置 LANGSMITH_PUBLIC_API_ENDPOINT 的安装正在构建相对 URL，这使得每个非影子引擎运行失败，因为运行 Webhook 作为环回地址被拒绝。

### 追踪

* 跟踪详细信息窗格再次使用与其部分标题相匹配的升高背景。
* 批量导出接受新的选择加入 `feedbacks` 列，该列以 JSON 数组的形式承载每次运行的单独反馈条目及其密钥和注释。创建导出时将`feedbacks`添加到`export_fields`；省略 `export_fields` 的导出保留其现有列。
* 确认破坏性操作后，从运行详细信息操作菜单中删除整个跟踪。
* 当 ClickHouse 使用优化的运行表时，负反馈键过滤器现在可以正确返回匹配跟踪。
* 当项目配置自定义输出渲染器时，跟踪输出部分现在将其作为自定义选项与 Markdown、Plain、JSON 和 YAML 一起提供，而不是替换它们。自定义保持默认状态，并且您的选择会被记住。* 使用 6.2 之前的 Redis 版本跟踪项目活动并排序以保持最新的自托管部署。
* 现在，当工作区中不存在所请求的跟踪项目时，`POST /api/v1/runs/stats` 返回 404，并报告其他客户端错误，例如早于支持的回溯窗口的 `start_time`，及其真实状态和消息，而不是通用的 500 内部服务器错误。
* 自托管部署现在可以弥补丢失的跟踪项目上次运行时间戳，因此项目排序可以反映最近的历史活动。
* 运行过滤器现在支持跨路由查询后端一致的总数、提示和完成令牌计数和成本。
* 令牌计数/成本过滤器现在默认为总令牌/成本，而不是输入令牌。输入和输出令牌/成本细分在选择器中仍然可用。
* 在跟踪项目中，重置视图现在会将线程/跟踪/运行切换器与显示的行同步移动。以前，当桌子已经返回跟踪状态时，切换器可以保持在运行状态。

＃＃＃ 反馈* 注释队列项端点现在记录在 /api/v1/platform 下的服务路径中，因此生成的用于列出、添加、更新、计数、删除和放置队列项的 SDK 方法将到达 API，而不是返回 404。
* 附加到消息的 PDF 和其他文档现在呈现在全宽预览框架中，并带有标题控件，可以几乎全屏打开它们，而不是折叠到缩略图大小的框。

### 提示和游乐场

* 当模型提供者拒绝 Playground 运行时，例如错误的 API 密钥或耗尽配额，Playground 现在会显示提供者自己的错误消息，而不是通用服务器错误，因此从错误本身可以清楚地看出原因。
* Playground 批处理和调用端点现在会在响应之前将缓冲的运行树清理为 JSON 安全的有效负载，因此当运行图无法序列化时，在线评估不会再因不透明 500 而失败。

### 自动化

* 分叉评估器会将副本附加到分叉对话框中指定的项目或数据集。以前，可以创建不附加任何内容的副本，让原始评估器运行您刚刚编辑过的版本。

## 部署* 当提交的值验证失败（例如无效的图像路径）时，“创建新部署”表单现在会显示清晰的每个字段消息，而不是原始后端错误负载。
* 现在，删除 LangGraph 部署仍在其删除后保留窗口内的跟踪项目会计划将项目与部署一起删除，并在错误消息中进行解释，而不是要求您删除已删除的部署。
* LangGraph 部署的删除确认现在表明，在您确认后将运行底层数据库的清理，并且已删除部署的名称将保持保留状态，直到清理完成。

## 沙箱* 对于无法持有 WebSocket 的客户端，沙箱接受新的流式执行请求，该请求将 stdout 和 stderr 作为服务器发送的事件返回。传递命令 ID 重用正在运行的命令，并且单独的恢复请求会继续中断的流，而不是再次运行该命令。
* 沙箱现在在 PATH 上附带 `langsmith` CLI，因此代理可以查询跟踪、运行和数据集，而无需先安装它。
* 沙箱和快照行现在使用单列布局，并在上下文菜单中执行操作，快照源在其菜单中仍然可用，并且包装名称保持左对齐。
* 自托管部署中的引擎沙箱命令现在使用部署服务密钥通过 WebSocket 进行身份验证，从而防止成功创建沙箱后出现 401 失败。
* 沙盒中的`langsmith` CLI 已更新至 v0.2.44。它的请求现在在为 `/api` 下的 API 提供服务的自托管部署上解析，其中 `trace messages` 等命令和项目问题命令之前失败。

＃＃ 行政* LangSmith 主页现在提供快速访问以复制当前组织和工作区 ID。
* 在使用 OAuth/SSO 进行身份验证的自托管安装中，远程 MCP 授权端点返回 400，因为 SSO 登录路由对其进行了隐藏。 OAuth 客户端现在可以完成授权步骤并连接到远程 MCP 服务器。
* 具有在线许可证密钥（信标访问）的自托管部署现在可以自动查看每月组织使用情况图表，而无需enable_monthly_usage_charts 组织配置。离线部署现在指向“粒度使用”选项卡，以获取本地记录的计费使用情况。
* 当路线没有特定于工作区的资源 ID 时，切换工作区或组织可让您保持在同一页面上。引用特定资源的路由将继续打开目标工作区主页。
* LangSmith 现在会刷新过期的浏览器会话并重试中断的 API 请求，然后再要求您再次登录。

### 法学硕士网关* 具有空白或仅空白名称的网关策略现在会回退到显示策略 ID，而不是呈现空名称单元格，并且策略更新端点现在会像创建时一样拒绝空白名称。
* 网关使用支出图表现在显示每个存储桶中排名前 12 的个人支出者，将其余的滚动到“其他”系列中，其悬停工具提示会立即列出每个贡献者，并将存储桶总额固定在其下方。
* 主页登录流程现在包括一个选择代理如何达到模型的步骤：携带您自己的提供商 API 密钥，或使用 Gateway Credits。选择网关积分可让组织管理员预先购买预付费积分，并显示开始发送流量所需的 API 密钥和网关 URL，无需提供商帐户。
* LLM 网关支出上限和速率限制策略上的自定义 X-Gateway-\* 标头条件现在也适用于组织、工作区和用户范围的策略，而不仅仅是 API 密钥范围的策略，因此您可以按标头值将单个主题的流量拆分为单独的上限，而不管策略的范围如何。* LLM Gateway 中的默认支出上限和速率限制策略现已扩展，以显示在其下具体化的每用户、每工作空间和每 API 密钥策略。
* Gateway Credits 购买对话框现在会显示您购买时将获得的积分余额，并在单次购买按钮上方直接注明含费用总额。大金额不再将学分读数和总数推到对话框之外。
* 没有数据保护的企业组织现在可以在 LLM 网关中看到该选项卡，该选项卡呈灰色并带有请求访问的链接，而不是完全隐藏该选项卡。
* 连接卡现在显示在 LLM Gateway 主页上的 Gateway Credits 余额上方，并且生成的代码片段在基本 URL 之前列出了 API 密钥，以匹配常见约定。
* 从 LLM Gateway Home 连接卡生成 API 密钥现在会显示标准的一次性密钥显示对话框，并且每个提供商的“已配置”状态现在反映工作区的实际机密而不是固定列表。* LLM Gateway Home 上的“购买积分”按钮现在会打开积分购买对话框，而不是显示“即将推出”消息，并且余额栏现在显示实际购买的支出，而不是计划的购买限额。
* 对于无法管理组织的成员，LLM Gateway Home 上的成本控制和模型后备快捷方式现在为“查看成本控制”/“查看模型后备”，而不是“管理”/“配置”。
* Gateway Home 代码示例现在使用为每个 LangSmith 区域构建的网关主机名，并默认为支持的响应 API。 [Learn more](/langsmith/llm-gateway)。
* LLM Gateway 策略选项卡现在阐明了策略适用于整个组织，而使用情况则阐明了支出范围仅限于选定的工作区。
* 家庭登录步骤现在以美元显示您的 Gateway Credits 余额，与您购买的金额相匹配，而不是将其转换为 LCU。
* 现在，您在入职期间复制到编码代理中的提示将说明代理应如何根据您选择的提供商访问模型：Gateway Credits 或您自己的提供商 API 密钥。* 主页间距和表面着色现在与设计审核反馈相匹配，并且几个小文本修复阐明了信用限额、提供商状态和组织级购买限制。
* LLM Gateway Home 再次包含 Google Gemini，并为 Gemini 和 Baseten 连接样本生成有效的模型标识符。 [Learn more](/langsmith/llm-gateway)。
* LLM Gateway Home 现在突出显示所选模型，并允许您在聊天完成、消息和响应格式之间切换连接示例。
* LLM 网关使用情况选项卡现在会解释何时使用查询不可用于部署，而不是显示失败的仪表板请求。
* 当您在入职期间选择 Gateway Credits 时，复制到编码代理中的提示现在包含适合您的部署的正确网关 URL。 [Learn more](/langsmith/llm-gateway)。
* Gateway Credits 结帐现在仍保留在活动购买步骤中，同时免费工作区升级到开发人员计划，而不是在关闭之前短暂显示已保存的卡片视图。* 当LLM网关将OpenAI聊天完成或响应请求转换为Claude模型时，设置prompt_cache_options（或已弃用的prompt_cache_retention）的请求现在启用Anthropic提示缓存，而不是忽略该字段。 Anthropic 的默认缓存生命周期适用，并且在聊天完成和响应格式之间进行转换时，prompt_cache_key、prompt_cache_retention 和prompt_cache_options 均被保留。
* 已禁用 LLM 网关策略控件的工具提示现在显示为“您需要组织管理员访问权限才能创建策略”，而不是引用原始组织：管理权限字符串。
*“网关使用”选项卡不再显示页内工作区下拉列表。该页面的范围已限定为您当前的工作区，并且其副标题现在直接命名该工作区。

**2026 年 7 月 20-24 日**

## 可观察性和评估

### 数据集和实验* `GET /annotation-queues/{id}/items` 现在将 THREAD 队列项目与 RUN 项目一起返回，并带有可选的 item_type 过滤器。 THREAD 列表行公开项目上的身份（thread_id/session_id/start_time）并省略嵌套线程； RUN 列表目前仍然支持嵌套运行（与仅元数据列表计划相同的省略）。查看时，跟踪和消息通过 v2 线程 API 加载。
* `GET /annotation-queues/{id}/runs` 和相关大小端点排除 THREAD 队列行（run_id 为 null），因此混合队列不再返回 500。使用 GET /items 进行线程列表。
* 项目设置现在需要至少两分钟的线程空闲时间，以确保线程评估包括所有摄取的运行。
* 注释队列项目添加请求现在始终对运行和线程强制执行 100 项限制。超限错误清楚地显示配置的限制。
* `GET /annotation-queues/{id}/items` 返回 RUN 和 THREAD 项的 Postgres 成员资格元数据，而不从 ClickHouse 或 SmithDB 中水合嵌套运行或线程有效负载。孤立队列行仍保持列出状态。 include_stats 查询参数已删除。通过 get-one / review API 注释有效负载负载。
* 当您从跟踪项目批量添加运行时，其默认数据集现在首先出现在数据集选取器中。* 注释队列审查列表现在将未命名的运行行标记为`Run <ID>`，匹配线程行并使混合队列更易于扫描。
* 当两个比较的运行来自同一实验时，从成对注释队列打开成对实验比较不会再导致页面崩溃。

### 追踪

* 见解报告窗格现在可以折叠，为报告详细信息提供更多空间。
* 见解集群摘要列现在可以扩展以显示每个摘要的更多内容。
* 当为获取的运行记录该值时，LangSmith MCP 的 `fetch_runs` 工具现在会返回 `first_token_time`，无需单独的 SDK 查询即可进行 TTFT 分析。
* 旧版运行 URL 现在解析运行元数据并重定向到 SmithDB 跟踪视图，而不是显示错误。
* 跟踪使用限制横幅现在仅针对已超出用户范围限制的工作区成员显示。
* 跟踪项目页面上的部署按钮现在可在应用程序内打开部署页面，而不是重新加载 UI。
* 单击线程跟踪树中已选择的运行或跟踪现在可以使其保持选中状态，而不是取消选择它并滚动回第一个跟踪。* 修复了两个前端调用站点，它们可能会在会话为空或丢失的情况下到达 POST /runs/stats，从而防止 Insights 作业配置和会话规则表单中出现虚假 422 错误。
* MCP 运行查询工具现在无需重试即可返回网关超时响应，从而减少运行查询超时时的重复负载。
* 在 LangSmith 聊天中按 Enter 键确认输入法编辑器中的字符（例如中文拼音或日文/韩文输入法）现在会提交撰写的文本，而不是过早发送消息。
* LangSmith Chat 现在在读取跟踪的 LLM 运行时内联显示运行的系统提示，因此它可以解释为什么模型以某种方式运行而不会错过系统提示。它还识别存储为提供者级字段的系统提示（OpenAI响应`instructions`、Anthropic`system`）。
* LangSmith 聊天跟踪现在显示您配置的模型，而不是在使用自定义模型端点时将其错误标记为 GPT-3.5-Turbo。
*“在 Studio 中运行”按钮现在隐藏在公共（共享）运行页面上，该按钮之前指向共享查看器无法打开的经过身份验证的页面。* 现在，在跟踪之间导航会清除过时的共享状态，因此未共享的跟踪不再显示为公开的。
* 运行、跟踪和线程详细信息面板现在在调整大小时强制执行最小宽度，因此它们的标题不再溢出并强制视图横向滚动。
* 当查询在 ClickHouse-only 模式下代理到 V1 后端时，在跟踪和运行响应上恢复`is_in_dataset`。 V1 选择现在转发 `in_dataset`，以便 Python 后端计算它，并且代理将其重命名为 V2 调用者的 `is_in_dataset`。
* BYOC 工作区现在避免请求旧数据平面不支持的跟踪表字段，从而防止在查看跟踪时出现无效请求错误。
* 自定义仪表板图表现在可以通过运行分析 SmithDB 路径查询总延迟和第一个令牌时间指标。
* 自定义仪表板图表现在可以通过 SmithDB 支持的运行分析来查询最小和最大延迟、首次令牌时间、令牌和成本值。
* 除了现有的 P50 和 P99 之外，自定义仪表板图表现在还可以查询 P90 和 P95 的延迟、首次令牌时间、令牌和成本指标。* 除了现有的平均值、最小值和最大值之外，自定义仪表板图表现在还可以按总和、P50、P90、P95 和 P99 汇总反馈分数。
* LangSmith 主页现在为编码代理和跟踪提供了更清晰的入门步骤，包括用于创建跟踪项目的直接快捷方式。

### 提示和游乐场

* 在 Context Hub 中编辑座席和技能元数据现在会显示保存进度、报告可操作的错误而不放弃更改，并立即显示成功的更新。
* 带有存储库自述文件的提示现在将其显示在提示视图的专用自述文件部分中。
* Gemini 3.6 Flash 和 Gemini 3.5 Flash Lite 现已在 Fleet、Agent Builder 和 Playground 模型选择器中提供，并提供使用定价支持。
* 将内容粘贴到富文本编辑器中，例如提示游乐场和代理聊天，现在可以再次可靠地工作。
* 运行完整实验后预览单个数据集行现在可以解析该行的评估器分数，而不是显示无限加载的反馈单元格，并且生成的反馈芯片会以其正确的颜色进行渲染。* LangSmith在切换OpenAI提示推理模型时不再保留系统添加的top_p值，防止无效的调用参数。仍然需要 top_p 的用户可以将其添加为支持的非推理模型的额外模型参数。

### 引擎

* 组织引擎使用情况页面现在允许您在本月至今 LCU 支出的工作区视图和项目视图之间切换，每个视图均按支出排名。引擎支出 API 会返回权威的总计，与细分无关。
* 引擎不再在问题类别徽章或默认修复操作上显示多余的悬停工具提示。添加上下文时，权限和 PR 状态说明仍然会出现。
* 在未配置目标时，引擎会立即打开 Slack 或 Webhook 目标表单。
* 引擎问题类别标签现在显示在标题下方的专用行上，以实现更一致的间距和可读性。
* 现在，当引擎无法访问链接存储库时，引擎会在链接存储库旁边显示警告，包括因重命名或删除存储库以及损坏的 GitHub 连接而导致的故障。* 在引擎问题上，导航到下一个或上一个链接的跟踪现在保留在属于线程的跟踪的对话视图中，而不是切换到单跟踪视图。
* 当计划扫描暂停时，引擎现在会在问题标题中显示可单击的暂停状态，以便您可以直接查看其状态并打开设置。
* 引擎现在可以在支持的自托管部署中运行，无需 Eppo 部署配置，同时组织启用和现有权限仍然强制执行。
* 现在，从暂停确认中打开项目支出限制会将设置窗格滚动到限制编辑器。
* 引擎概览现在显示当前引擎包版本，以便您可以看到底层体验何时发生变化。

### 监控和警报

* 自托管警报 Webhook 传送现在支持 `SSRF_ALLOW_K8S_INTERNAL`，因此启用该设置后可以使用内部 Kubernetes 服务主机名。元数据端点、本地主机和私有 IP 保护仍然由其现有 SSRF 策略设置控制。

### 自动化* 线程（分组）评估器现在需要 120 秒的最小空闲时间。将项目的线程空闲时间设置为低于 120 秒将被拒绝。
* 现在，在线程中留下有关运行的反馈可以使线程有资格重新评估，因此当新反馈到达时，线程级评估器会重新运行。
* 当沙盒验证速度缓慢时，编辑在线评估器（LLM 作为法官或自定义代码）不再间歇性失败。

## 部署

* 工作线程和 API 服务器 CPU 图表现在在平均值旁边绘制峰值（最大值）系列，因此具有高 CPU 使用率的单个副本不再被整个队列的平均值隐藏。
* 工作线程和 API 服务器内存图表现在在平均值旁边绘制峰值（最大）系列，因此接近其内存限制的单个副本不再被整个队列的平均值隐藏。
* 使用工作区中已使用的名称创建部署现在会返回 409 冲突，而不是 500 错误。
* 混合部署在控制平面升级期间保持与旧侦听器兼容，从而防止新部署保持排队状态。

## 沙箱* 沙箱代理配置现在可以定义应用于沙箱中每个命令的环境变量。当工具拒绝运行除非存在凭证环境变量（例如 gh 需要 GH_TOKEN）时，即使出口代理在网络上注入真实凭证，这也很方便。设置占位符值以便命令启动。
* 创建沙箱或快照时附加自由格式的键/值标签。标签被存储并在读取时返回；沙箱继承其快照的标签，而从 Docker 映像构建的快照则继承该映像的标签。
* 沙箱网络出口现在会尝试目标的每个已解析 IP，而不仅仅是第一个，因此当请求端口上的第一个地址无法访问时，对多宿主主机（例如 apt 包镜像）的请求不再失败。
* 创建仅设置 mem_bytes 的沙箱现在会自动派生匹配的 CPU 分配，因此对更大内存沙箱的请求不再需要显式 vcpus 值来满足 CPU 与内存的比率。

＃＃ 行政* 现在，在“精细计费使用”页面上选择“所有工作区”可以成功加载具有多个工作区的组织的使用情况。
*“粒度使用”页面现在显示一条通知，表明在自托管部署中不会跟踪长期跟踪使用情况，因此“仅长期”过滤器预计会在此处显示零结果。

### 法学硕士网关

* 网关监控现在显示您正在查看的工作区而不是整个组织的支出，并通过下拉菜单从页面切换工作区。当无法解析工作区的网关项目时，支出卡会显示 N/A，而不是重复的错误消息。
* 网关策略中的速率限制选项卡现在支持创建、编辑、删除和启用/禁用基于请求和令牌的速率限制策略，以及现有的成本控制和数据保护策略管理。
* 现在，编辑具体化的 LLM 网关策略会将其转变为独立的覆盖，从而防止以后的默认策略更改覆盖其自定义限制。* 您现在可以通过 LLM 网关调用 LangChain 托管模型，而无需配置您自己的提供商凭据。使用量按成本计量，并根据您的计划受到每月支出上限的限制；一旦达到上限，进一步的请求将被阻止，直到下个月。可根据要求提高上限。 [Learn more](/langsmith/llm-gateway-langchain-provider)。
* 在 LLM Gateway 支出监控页面上选择实体过滤器不再将细分翻转到不同的维度。
* 现在，在任何网关监控细分过滤器（模型、用户或 API 密钥）中选择多个实体会返回所有选定实体的支出，而不是不返回任何数据。
* 网关监控支出图表现在采用 UTC 格式的轴标签和工具提示范围，以匹配其 UTC 锚定存储桶，因此非 UTC 时区的查看者不再看到相差一的日期。
* LLM Gateway 支出图表和表格现在将服务密钥的支出标记为“与任何用户无关”，而不是显示空白名称，并带有工具提示解释支出来自工作区/组织范围的密钥而不是个人。* API 密钥范围的 LLM Gateway 支出上限和速率限制策略现在可以添加自定义 X-Gateway-\* 标头条件，因此单个 API 密钥可以匹配每个标头值的不同限制。例如，经销商可以为每个下游客户设置单独的上限，而无需分发多个密钥。
* LLM Gateway 监控页面“支出”选项卡中的统计卡和表格标题（例如“总支出”、“每日平均”、“API 密钥”）现在将每个单词大写，与产品中其他地方使用的标题样式相匹配。
* 当在 LLM Gateway 监控页面的日期范围选择器中选择特定开始/结束日期时，该按钮现在会显示 UTC 格式的日期并附加“(UTC)”，因此很明显该范围不遵循您当地的时区。 “过去 7 天”等相对范围不受影响。
* LLM Gateway 监控支出仪表板上的“支出份额”列不再截断其标题文本。
* LLM 网关现在位于专用的顶级侧边栏部分，而不是在“设置”下，并有一个新的“主页”选项卡列出您的自定义模型配置和网关的可立即运行的代码片段。旧设置网关链接自动重定向。* 启用 LLM Gateway 的 LangSmith 云组织的主页横幅突出显示了 Gateway 如何管理成本并提高运行时可靠性。 [Learn more](/langsmith/llm-gateway)。

**2026 年 7 月 13 日至 17 日**

## 可观察性和评估

### 数据集和实验

* 支持综合分数的旧反馈公式端点（`POST/GET /feedback/formulas` 和 `GET/PUT/DELETE /feedback/formulas/{feedback_formula_id}`）已弃用，取而代之的是[composite evaluators](/langsmith/composite-evaluators-ui)，它将综合分数实现为代码评估器加运行规则，并计划于 2026 年 8 月 20 日删除。将现有反馈公式迁移到新的复合模型。
* 现在，当重复根具有项目 ID 但没有会话 ID 时，在 [experiment comparison](/langsmith/compare-experiment-results) 视图中扩展重复运行的运行树可以可靠地工作。
* POST /v2/datasets//experiment-runs 是支持分页实验比较的公共 API。旧数据集比较助手已从公共 OpenAPI 规范和生成的 SDK 中删除；现有 HTTP 路由继续适用于 LangSmith UI 客户端。
* 添加`langsmith evaluator create-llm`，以根据提示、模式和模型配置文件定义结构化的 LLM 作为法官评估器规则，针对项目或数据集。* 从 [source runs](/langsmith/manage-datasets) 创建 [dataset examples](/langsmith/manage-datasets) 现在可以正确获取 SmithDB 支持的运行输入和输出，并且如果无法找到多个源运行之一，则整个请求不再失败。
* 多轮评估器现在包含一个测试操作，可在保存规则之前针对示例线程运行评估器。
* 使用 POST /annotation-queues//items 将 RUN 项目添加到单个 [annotation queue](/langsmith/annotation-queues)。服务器通过 ClickHouse 或 SmithDB 解析运行并返回标准形状的项目信封； THREAD 支持将在后续版本中提供。
* 现在，当使用 `evaluator upload --replace` 时，LangSmith CLI 会更新现有的代码评估器规则，避免在替换上传失败时出现“创建前删除”窗口。
* 将读取数据集拆分为新的下载数据集权限。  在应用程序和 API 中强制执行此新权限。  对于没有下载权限的用户，下载按钮将被禁用。 [Learn more](/langsmith/organization-workspace-operations#datasets)。
* 当实验运行时，公共数据集实验跟踪可以正确打开，通过 v2 响应形状提供其项目标识符。* 采样率为 0 的运行规则不会处理任何运行，但调度程序仍会在每个周期内枚举它。调度程序查询现在会跳过抽样率 0 的规则（与 is_enabled 检查奇偶校验），因此永远不会调度它们。
* 数据集和实验表现在会截断长输入和参考输出文本，并将检测到的 Base64 图像显示为小缩略图，并带有延迟的较大预览，从而避免出现过大的隐藏 DOM 内容。
* 实验表现在推迟完整的有效负载渲染和输出差异准备，直到请求这些视图为止，从而提高了大型代理轨迹运行的响应能力。
* 当禁用 ClickHouse 查询时，公共数据集共享链接现在可以解析来自 SmithDB 的会话列表（包含统计信息），因此共享数据集页面不再无法在仅 SmithDB 部署上加载。
* 使用 item_type THREAD (thread_id + session_id) 通过 POST /annotation-queues//items 将对话线程添加到单个 [annotation queue](/langsmith/annotation-queues)。支持混合RUN和THREAD批处理；服务器通过 ClickHouse 或 SmithDB 解析线程。
* 代码评估器现在有更多的时间来运行每个批次，因此导入 scikit-learn 等重型库的评估器不太可能超时。* POST /annotation-queues//items 现在每个请求最多接受 200 个项目，并在超出限制时返回明确的验证错误。达到限制的请求将继续成功。
* 将评估器应用于现有实验可能会失败，并在大型实验中显示“无法开始评估”。现在，即使运行计数暂时不可用，它也可以可靠地启动。
* 当 LangSmith 使用 ClickHouse 兼容性路径时，链接运行可以从公共数据集共享正确加载。

### 追踪* 跟踪和评估入门快速入门现在显示正确的 LANGSMITH_ENDPOINT，用于自带云数据平面工作区，而不是共享多租户端点。
* 批量导出压缩现在默认为 zstandard (zstd) 以提高性能。自托管环境通过 FF_BULK_EXPORT_DEFAULT_COMPRESSION 环境变量保留 gzip 默认值。
* [LangSmith MCP tools](/langsmith/langsmith-mcp-server) 除了项目名称之外，提取运行或线程历史记录现在还接受项目 UUID，从而使跟踪 URL 调查更快、更不容易出错。
* OpenTelemetry 资源属性（通过 OTEL_RESOURCE_ATTRIBUTES 设置）现在作为 otel.resource.\* 下命名空间的元数据显示在跟踪上，因此您可以附加用户 ID 等详细信息，而无需更改跟踪器发出跨度的方式。
* 跟踪视图中的 LLM 跨度现在显示模型提供商的品牌徽标（OpenAI、Anthropic、Google/Gemini、Azure、Mistral、DeepSeek、xAI 和语音提供商），从运行的 ls_provider 元数据解析。
* 修复了非原始元数据值未出现在运行详细信息中的错误。* 运行统计数据的范围限定为显式运行 ID 列表（例如 Insights 每个集群的统计数据），现在在 SmithDB 上计算，它将结果限定在这些运行范围内，而不是回退到项目范围的总计。
* 组织模型设置现在允许您按模型名称、匹配规则或提供商搜索定价规则。分页加载会在您滚动时获取其他规则，从而使大量模型价格图变得易于管理。
* 携带工具调用的助理消息在 v2 消息视图中呈现两次，以获取 @anthropic-ai/sdk JavaScript SDK 生成的跟踪。 Dedup 现在规范了内容块字段顺序，因此作为 LLM 输出发出并在下一回合作为输入重播的相同消息会折叠为单行。
* 堆栈跟踪完全转义（没有真正的换行符）的运行错误现在呈现为格式正确的多行文本，而不是一长换行。
* LangSmith MCP 的 `fetch_runs` 工具现在接受 `min_start_time` 和 `max_start_time` 参数，因此代理可以在默认的最近窗口之外搜索跟踪。
* 添加一个 `GET /v2/runs/{run_id}/url` 端点，该端点返回特定运行的 LangSmith UI URL。

＃＃＃ 引擎* 当 [Engine](/langsmith/engine) 项目达到每月支出限额时，下次运行状态芯片和项目支出卡现在会显示清晰的“已达到每月支出限额”状态，并带有一个按钮，可直接提高限额。
* LangSmith 通过托管 MCP 工具和生成的 SDK 方法公开 [Engine](/langsmith/engine) 问题列表和检索。代理和 API 客户端可以直接按问题 ID 获取问题详细信息，或按项目、状态、严重性、标签和更新时间过滤问题。
* 新的 [Engine](/langsmith/engine) 板标注将您指向跟踪范围设置，您可以在其中将引擎的审查限制为与运行名称或元数据值匹配的运行。
* 引擎设置屏幕现在根据项目最近的跟踪量和大小显示估计的每月成本，因此您在开始分析之前大致了解会发生什么。
* 引擎问题列表现在使用单个过滤器和排序菜单，并针对优先级、状态、标签和排序依据采用紧凑的嵌套布局，取代了之前的两个单独的弹出窗口。
* [Engine](/langsmith/engine)问题列表现在将活动排序顺序显示为过滤器芯片旁边的可移动芯片，每当它与默认值不同时。* 引擎问题现在可以标记为“正在修复”或“正在观察”，并且当新跟踪在所观察的问题上重复出现时，您可以收到 Slack 警报。
* [Engine](/langsmith/engine) 问题列表不再显示扫描计时详细信息（下次扫描倒计时、上次运行时间或立即运行操作）；暂停/恢复控件在板设置的其自己的部分中仍然可用。
* 引擎现在根据跟踪证据验证代理响应中的具体声明，从而改进对无根据的工件、值和声明操作的检测。

### 提示和游乐场* Playground 运行现在保留评估者分数和推理，同时轮询后端反馈更新，防止完成的结果显示为空白。
* LangSmith 现在在初始化 Playground 之前等待模型预设默认值完成加载，从而防止 OpenAI 在页面加载期间替换自定义默认预设。
* 当您将预设设置为默认值时，模型配置默认按钮现在会切换到选定状态。
* Playground 模型设置现在在选择器关闭时应用键入的自定义模型名称，因此您不再需要明确单击键入的选项。
* Playground 结果表中的自定义评估器错误现在可以可靠地显示失败消息，而不是有时显示空白错误指示符。
* 为每个 Context Hub 提交配置工作区范围的 HTTPS Webhooks，其中包含签名的有效负载、自定义标头和秘密轮换控件。

＃＃＃ 反馈* 当 SmithDB 查询被禁用时，通过按键端点将运行添加到注释队列现在会回退到 ClickHouse 运行查找，因此无论是否启用 SmithDB，SDK 的注释队列添加都会起作用。
* POST /feedback/eager 端点已弃用，取而代之的是 POST /feedback，并计划于 2026 年 8 月 10 日删除。更新任何调用 /feedback/eager 的直接集成以使用 POST /feedback。
* 反馈创建现在接受线程标识符，使反馈能够与对话线程关联，而不仅仅是单独的运行或会话。
* GET 反馈请求现在可以按项目内的线程 ID 进行过滤，从而无需先解决运行即可检索线程级反馈。
* 注释队列标题反馈现在加载线程队列项的线程范围反馈。
* 注释队列标题反馈现在针对线程队列项目的选定线程进行保存。

### 监控和警报* 当自定义仪表板图表没有数据或会产生太多数据箱时，空状态现在会显示活动步幅（例如 1M）和选定范围（例如过去 12 小时），因此很清楚要调整什么。
* 当将 +N 芯片悬停在仪表板图表的图例中时，展开的弹出窗口现在会绘制在相邻图表卡上方，而不是被剪裁在它们后面。
* 没有返回值的元数据分组键不再在仪表板中显示误导性的空值工具提示。

### 自动化

* 解决了 SAQ 队列工作程序中的无限内存泄漏问题，其中 croniter 对象每秒都会重建，累积从未释放的缓存条目。 croniter 依赖项已提升至 6.2.2+，并且 croniter 对象现在可以跨计划周期重复使用。

## 部署* 您现在可以从部署的 Crons 选项卡编辑现有 cron 的计划、输入和结束时间，而不是删除并重新创建它。
* LangSmith 前端映像现在安装 nginx 1.31 软件包以获取最新的 Chainguard 安全修复程序。
* 部署创建现在使用提交期间使用的相同后端配额计数来检查免费部署使用情况，从而防止表单在组织配额已使用时提供免费的无服务器或开发选项。
* LangSmith 部署现在允许您为受支持的托管部署独立更新计算和数据库资源层。扩展操作应用选定的资源并推出新的修订版本。
* 托管项目部署视图现在将零规模开发部署标记为无服务器，免费部署显示为无服务器（免费）。
* 现在，部署表单在检查组织的剩余部署限额时立即显示免费的无服务器选项。
* 改进了尝试创建未选择 GitHub 存储库的部署时的错误处理。
* 无服务器部署现在可以正确更新计算层，而无需外部数据库层。* 自托管部署现在可以在单节点和集群配置中通过 IAM 正确地向基于节点的 AWS ElastiCache 进行身份验证。

## 沙箱

* 沙箱现在可以选择在停止时保留其内存，因此下次启动时会从上次停止的地方恢复，而不是冷启动。创建沙箱时设置preserve_memory_on_stop；它默认为关闭。

## 管理

* 现在，当可见标签被截断时，工作区切换器标签会在悬停时显示完整的工作区名称。这使得类似前缀的工作区名称更容易区分。
* 一些新用户可能会陷入最后一个入职步骤，加载旋转器永远无法完成。现在这个问题已经解决了。
* 组织管理员现在可以直接从设置中的组织切换器重命名其组织。
* 组织管理员现在可以直接从“设置”>“访问和安全”生成、查看和删除 SCIM 不记名令牌，而不是使用 API，通过其身份提供商设置 SCIM 配置。 [Learn more](/langsmith/user-management#set-up-scim-for-your-organization)。

## 其他

* 当您将运行添加到 [annotation queue](/langsmith/annotation-queues) 而不指定 `extend_trace_retention` 时，短期跟踪将保留为短期保留。通过 `extend_trace_retention=true` 将跟踪升级为延长保留。**2026 年 7 月 6 日至 10 日**

## 可观察性和评估

### 数据集和实验

* 实验表配置单元中的模型、提示和工具芯片现在根据实际测量进行布局，以实现精确截断，+N 溢出徽章是一个可点击的下拉列表，其条目显示与芯片自己的菜单相同的操作（过滤、分组依据、在游乐场中打开和详细信息）。
* 链接到 Hub 提示的评估器现在可以正确加载平面和游乐场形状的提示提交，修复编辑现有评估器时的崩溃问题。
* 实验比较视图现在提供一个可选的、可重新排序的“分割（最新）”列，该列将每个示例的当前数据集分割分配显示为片，反映实时成员资格而不是运行时快照。
* 项目和数据集评估器选项卡上的评估器支出图表将其桌面布局保留在窄屏幕上并水平滚动，而不是压缩图表和统计卡。
* 实验比较和分组视图现在显示每个示例的当前数据集分割，而不是实验运行时的分割，因此您可以判断故障是否已属于分割，而无需重新运行实验。* 比较视图现在从 SmithDB 加载令牌和成本统计信息以进行根运行，因此统计信息列会再次填充，而不是保持空白
* LangSmith 现在限制每个工作区的可重用评估器，以防止资源无限增长。如果您的工作空间需要更高的限制，请联系支持人员。
* 现在，从源运行创建数据集示例可以正确获取 SmithDB 支持的运行输入和输出，并且如果无法找到多个源运行之一，则整个请求不再失败。
* 在实验中选择多行（或选择所有与当前过滤器匹配的行），然后在一个操作中添加、替换或删除其数据集拆分，或将选定的示例复制到另一个数据集，而不是一次编辑一行。
* `/runs/rules/validate`端点现在支持[thread evaluators](/langsmith/online-evaluations-multi-turn)。通过 `test_thread_id` 和 `session_id`，在保存之前针对真实对话测试多轮评估器。
* 线程评估器配置预览现在显示评估器实际映射的线程消息格式，而不是列出每个可用的格式。
* 评估器配置现在显示托管线程评估器的锁定“跟踪计数 ≥ 2”过滤器，清楚地表明它们仅在多轮线程上运行。* 实验比较和单个实验视图现在加载自托管部署上的运行行，这些部署通过 SSO/OAuth 会话 cookie 对 UI 进行身份验证。以前，即使加载了指标和反馈，这些视图也可能显示“未找到结果”。
* 现在，实验统计数据会立即刷新最近运行的实验，同时保持历史实验扫描范围。
* 通过“添加评估器”添加的断言评估器现在像自动附加版本一样从参考输出中读取断言，因此它根据真实断言进行评分，而不是总是失败。
* 评估器支出图表 y 轴现在缩写为 1,000 美元或更多，使高支出值更容易扫描。
* 采样率为 0（或未设置）的运行规则向 SmithDB 查询服务发送了超出范围的sample_rate（该服务拒绝了它）并将 ClickHouse 线程分组清零。平面和分组获取路径现在都回落到 1.0（无采样），因此这些规则查询成功。
* 当导出超出内部大小限制时，将数据集比较视图导出为 CSV 现在会返回明确的“文件太大而无法导出”错误，而不是一般服务器错误。* 行“拆分”单元格中的每个拆分芯片现在可在实验结果和比较视图中进行交互，并通过“编辑拆分”操作打开单个示例拆分选择器，以便您可以在不离开表格的情况下重新分配拆分。

### 追踪

* 批量运行摄取日志现在将 run_verbs 作为 run_id 和 verbs 对象的列表发出，而不是由运行 UUID 键控的映射，从而防止结构化日志聚合器耗尽动态字段限制。
* 查看公共运行的经过身份验证的用户现在可以看到其上次选择的工作区的侧边栏导航。注销的查看者可以继续看到公共运行，而无需经过身份验证的工作区导航。
* LangSmith 获取运行或线程历史记录的 MCP 工具现在除了项目名称之外还接受项目 UUID，从而使跟踪 URL 调查更快、更不容易出错。
* OpenTelemetry 资源属性（通过 `OTEL_RESOURCE_ATTRIBUTES` 设置）现在显示在跟踪上，作为 `otel.resource.*` 下命名空间的元数据，因此您可以附加用户 ID 等详细信息，而无需更改跟踪器发出跨度的方式。
* 本机 OpenTelemetry 子跨度在 SDK 属性的父跨度之前到达时不再被丢弃；无论到达顺序如何，它们都会被缓冲并正确嵌套。* 当 ABAC 拒绝跟踪加载时，线程页面现在显示显式访问控制消息，而不是一般检索错误。
* 跟踪视图中的所有时间过滤器现在查询完整的保留窗口，而不是回退到较短的后端默认值。这可以在扩展时间范围时保持跟踪、线程和运行结果的一致性。
* 来自 VS Code Copilot Chat 的 OpenTelemetry 跟踪现在在每个用户回合中呈现为一个干净的嵌套跟踪。辅助标题/摘要调用和孤立的工具跨度被抑制，消息角色被更正，令牌计数被重复删除，并且标准化元数据（集成、代理运行时、线程 ID、repo/git 详细信息）被自动附加。
* Insights 集群运行统计信息（运行计数、延迟、令牌和反馈）现在仅反映每个集群中的运行，而不是显示每个集群的相同项目范围总计。
* LangSmith Chat 现在在搜索文档时使用访客令牌对 Chat LangChain 进行身份验证，因此文档答案可以在 Chat LangChain 加强身份验证时继续工作。* 跟踪消息查看器现在可以识别包括中间件护栏或子代理侧面对话的跟踪的“主要”对话，因此消息列表仅显示主要交互，而不是交错的中间件/子代理分区。正确性通过扩展的快照套件进行验证，该套件涵盖 LangChain、OpenAI Agents SDK、Vercel AI SDK、Claude Agent SDK、deepagents 和原始提供商包装器的 11 个集成。
* 自定义仪表板图表现在可以查询 P50 和 P99 的输入和输出成本，而不会失败运行分析请求。
* 线程统计 API 现在接受 `filter` 查询参数，让您可以将聚合统计信息范围限定为与 LangSmith 过滤器表达式匹配的跟踪（例如开始时间或跟踪 ID）。
* LangSmith Chat 现在在搜索文档时从 Chat LangChain LangGraph 主机 (`POST /identity/guest`) 铸造托管深度代理访客令牌，而不是旧版 Chat LangChain 前端访客路由。

＃＃＃ 引擎* 升级 Redis 客户端以提高 Redis 集群拓扑更改的恢复能力，修复集群重新连接可能停止的情况。
* 引擎现在允许父代理从模型可操作的子任务故障中恢复，并在运行失败之前重试暂时的提供程序或网络错误。这有助于通过可恢复的模型错误继续进行问题扫描，同时保留身份验证、配置和代码异常的硬故障。
* LangSmith 通过托管的 MCP 工具和生成的 SDK 方法公开引擎问题列表和检索。代理和 API 客户端可以直接按问题 ID 获取问题详细信息，或按项目、状态、严重性、标签和更新时间过滤问题。
* 引擎生成的带有断言的示例现在在从注释队列保存到数据集时添加断言评估器，与直接添加离线示例流程相匹配。
* 引擎问题列表现在使用单个过滤器和排序菜单，并具有紧凑、可折叠的优先级、状态、标签和排序依据布局，取代了之前的两个单独的弹出窗口。
* 引擎问题列表现在将活动排序顺序显示为过滤器芯片旁边的可移动芯片，每当它与默认值不同时。* 引擎问题列表不再显示扫描计时详细信息（下次扫描倒计时、上次运行时间或立即运行操作）；暂停/恢复控件在板设置的其自己的部分中仍然可用。

### 提示和游乐场

* 自托管 Playground 和评估器出站模型调用现在支持代理环境变量，同时保留每个请求的 SSRF 验证。
* 现在，在 Context Hub 搜索框中键入工作区成员的姓名或电子邮件也会返回他们创建的提示和资源。
* 现在，使用 IAM 受信任实体对 Amazon Bedrock 的 Playground 和评估程序调用会解析正确的 LangSmith AWS 凭证，然后再在 AWS 托管的 LangSmith 中承担客户角色。这修复了在承担客户角色之前报告“无法承担角色”的故障。
* 通过转发代理路由的出站模型调用现在在代理 CONNECT 隧道中发送原始主机名，而不是已解析的 IP，因此按域将隧道目标列入白名单的代理不再拒绝它们。这修复了自托管 Playground 和评估器对只能通过此类代理访问的内部OpenAI兼容端点的调用。* 现在查看提示提交会显示模型上设置的每个额外参数（例如详细程度），而不仅仅是固定子集。

### 反馈

* 将运行添加到注释队列的 POST 请求接受可选的 `extend_trace_retention` 查询参数。当设置为 false 时，短期跟踪不会升级为长期保留。为了向后兼容，默认值保持 true。
* 当客户端提供会话和开始时间时，反馈创建会解析来自 SmithDB 的运行元数据，因此仅 SmithDB 的部署不再依赖 ClickHouse 来进行急切的反馈写入。
* `POST /feedback/eager` 端点已弃用，取而代之的是 `POST /feedback`，并计划于 2026 年 8 月 10 日删除。将调用 `/feedback/eager` 的任何直接集成更新为使用 `POST /feedback`。

### 监控和警报

* 仪表板图表工具提示和轴现在最多显示八位小数位（之前为两位），因此非常小的成本和费率不再四舍五入为零。

## 部署* Studio 助手页面上的多选下拉列表（例如选定的工具）现在呈现在配置对话框上方而不是后面，因此其选项可见且可选择。
* 使用 Microsoft Entra ID (Azure IAM) 身份验证的 Redis 连接现在会在访问令牌过期之前自动重新进行身份验证，因此长期连接不会再断开。集群 Azure Redis 现在也支持 IAM 身份验证。
* 部署 Crons 选项卡现在显示本地时区而不是原始 UTC 中的每个计划，与“下一个运行日期”列相匹配。
* LangSmith 部署现在支持通过控制平面 API 将部署更新到固定资源层。更新会应用所选层的资源配置、调整 Cloud SQL 或 RDS 的大小，并滚动新的修订版本。
* 您现在可以从其设置中重命名部署：为其指定一个友好的显示名称，而无需重新创建它。部署的 URL 和基础架构未更改。

## 沙箱* 如果未提供，S3 沙箱现在会将默认端点_url 挂载到 [https://s3.amazonaws.com](https://s3.amazonaws.com)，因此挂载标准 AWS S3 存储桶时不再需要该字段。
* 当主机有闲置容量时，沙箱现在可以将 CPU 突发至其请求分配的 2 倍，并且您可以请求低至 0.05 的分数（子核）vCPU。
* 自托管 LangSmith 安装现在显示沙箱导航项并使用实例级沙箱标志打开沙箱页面。
* 沙箱内的 shell 和工具现在将沙箱的名称报告为主机名，而不是通用默认值，并且该名称从沙箱内解析。
* 自托管 LangSmith 安装可以打开沙箱页面，而无需启用部署前端。
* 沙箱现在默认设置常见的 CA 捆绑包环境变量，因此 Python、Node、Deno、curl 和 git 工具会自动信任沙箱的出口代理证书，并且在代理其流量时不再因 TLS 证书验证错误而失败。

＃＃ 行政* 当角色数量超出屏幕显示范围时，组织角色设置页面上的角色表现在可以正确滚动。
* 您现在可以直接通过`GET /api/v1/workspaces/{workspace_id}`获取单个工作区，而不是列出所有工作区并过滤客户端。
* 组织管理员可以从组织设置中禁用每个工作区中的模型提供程序。禁用的提供程序隐藏在游乐场、评估器、舰队和其他模型选择器中，工作区管理员无法重新启用它们。
* 电子邮件确认页面现在仅在侧边栏中显示“确认帐户”步骤，而不是您尚未达到的未来入职步骤。
* 自托管部署现在在存储的组织和租户配置值上应用显式 DEFAULT_ORG_FEATURE\_\* 和 DEFAULT_FEATURE\_\* 环境变量，因此操作员可以全局启用或禁用功能和限制，而无需编辑 Postgres。
* 导航产品切换器现在显示已配置的组织徽标以及 LangSmith 或舰队文字标记，而不是重复组织徽标。* 组织管理员现在可以从角色设置页面切换角色限制。受限角色只能由具有工作区：管理权限的用户分配。
* 组织范围内的公共共享切换现在与其他组织设置一起位于“常规设置”页面上，取代了其独立的“配置”部分。
* 从所有映射的 SSO 组中删除用户后，通过 SSO 组同步授予的组织和工作区访问权限将在其下次登录时撤销。通过其他方式（SCIM、JIT 或手动邀请）分配的访问权限不受影响。
* 工作区邀请批量请求现在对每个工作区进行速率限制，以减少批量邀请滥用。 [Learn more](/langsmith/usage-and-billing#workspace-invite-batch-endpoint)。
* LangSmith 主页现在显示一条宣传 Interrupt 的横幅，这是我们今年秋天在伦敦和纽约举行的代理会议，并带有获取门票的链接。

### 法学硕士网关* LLM 网关现在支持`POST /openai/v1/responses/compact`（以及旧版`/responses/compact`），通过聊天形状响应处理程序路由它。
* 当网关支出上限策略针对多个用户、工作区或 API 密钥时，创建/编辑策略表单现在会解释该限制适用于所选实体而不是每个实体的组合支出。
* LLM 网关现在将其不直接处理的每个记录的 OpenAI API 路由（模型、文件、批次、图像等）转发给上游提供商，因此客户端可以通过网关到达完整的 OpenAI 表面。兼容 OpenAI 的自定义提供程序继承相同的直通路由。
* LLM Gateway 策略页面现在允许您按支出限制或使用百分比对每个部分进行排序，并筛选到特定的工作区、用户或 API 密钥。
* LLM 网关数据保护修订现在在修订的消息文本前面添加了简短的免责声明，以便模型知道 SAFE_TO_USE 占位符可以安全地逐字重用。
* LLM 网关现在代理 Anthropic 的文件和托管代理端点，因此您可以将它们与网关管理的工作区密钥以及消息和模型一起使用。* 创建 LLM Gateway 支出或数据保护策略现在适用于您登录的组织，将组织下拉列表替换为当前组织的只读显示。
* 较长的选定值（例如网关策略过滤器中的用户电子邮件）现在用省略号截断，而不是与下拉 V 形图标重叠。
* LLM 网关现在通过其提供者路由接受工作区范围的 LangSmith OAuth 不记名令牌，因此 OAuth 客户端可以在没有 LangSmith API 密钥的情况下调用配置的模型。

## 其他

* 当您将运行添加到注释队列而不指定 `extend_trace_retention` 时，短期跟踪将保持短期保留。通过 `extend_trace_retention=true` 将跟踪升级为延长保留。

**2026 年 6 月 29 日至 7 月 3 日**

## 可观察性和评估

### 数据集和实验* [Experiments](/langsmith/analyze-an-experiment) 表配置单元中的模型、提示和工具芯片现在根据实际测量进行布局，以实现精确截断，+N 溢出徽章是一个可点击的下拉列表，其条目公开与芯片自己的菜单相同的操作（过滤、分组依据、在游乐场中打开和详细信息）。
* 当重复根具有 `project ID` 但没有 `session ID` 时，在 [experiment comparison](/langsmith/compare-experiment-results) 视图中扩展重复运行的运行树现在可以可靠地工作。
* 链接到 Hub 提示的[Evaluators](/langsmith/evaluators) 现在可以正确加载平面和游乐场形状的提示提交，修复编辑现有评估器时的崩溃问题。
* 代码评估器上传现在接受使用 PEP 604 联合返回类型注释的 Python 入口点（例如 `-> dict | None`）。
* `POST /v2/datasets/{dataset_id}/experiment-runs` 是支持分页实验比较的公共 API。旧数据集比较助手已从公共 OpenAPI 规范和生成的 SDK 中删除；现有 HTTP 路由继续适用于 LangSmith UI 客户端。
* 每个示例的数据集拆分现在呈现为数据集示例表中的碎片，当示例属于的拆分数量多于适合列时，通过可单击的 +N 溢出菜单根据实际测量进行布局。* [experiment comparison](/langsmith/compare-experiment-results) 视图现在提供一个可选的、可重新排序的“分割（最新）”列，该列将每个示例的当前数据集分割分配显示为片，反映实时成员资格而不是运行时快照。
* [Evaluators](/langsmith/evaluators) 项目和数据集评估器选项卡上的支出图表将其桌面布局保留在窄屏幕上并水平滚动，而不是压缩图表和统计卡。
* [experiment comparison](/langsmith/compare-experiment-results) 和分组视图现在显示每个示例的当前数据集分割，而不是实验运行时的分割，因此您可以判断失败是否已经属于分割，而无需重新运行实验。
* LangSmith 现在限制每个工作区可重用的 [evaluators](/langsmith/evaluators)，以防止资源无限增长。如果您的工作空间需要更高的限制，请联系支持人员。
* 从 [source runs](/langsmith/manage-datasets) 创建 [dataset examples](/langsmith/manage-datasets) 现在可以正确获取 SmithDB 支持的运行输入和输出，并且如果无法找到多个源运行之一，则整个请求不再失败。
* 运行超时或失败的自定义代码评估器现在会记录该运行的错误，而不是默默地留下它而不提供反馈，因此部分评估失败在实验中可见。* 示例页面上的开源运行操作现在从创建时填充的专用示例字段中读取会话和开始时间，从而能够可靠地导航到 SmithDB 上的源跟踪。

### 追踪

* LangSmith 现在强制执行用户定义的每月跟踪限制，范围仅限于各个项目和用户。超过配置限制的新跟踪将被拒绝，而已接受跟踪的补丁和反馈将继续流过。
* 跟踪和评估入门快速入门现在显示正确的 `LANGSMITH_ENDPOINT`，用于自带云数据平面工作区，而不是共享多租户端点。
* 共享、查看或取消共享跟踪中的任何运行现在在跟踪根上操作，因此共享跟踪中的每个运行都是公开可见的，并且公共运行链接可打开共享跟踪中的选定运行。
* 当过滤或范围限定为最近没有运行的时间窗口时，具有现有跟踪的项目不再错误地显示入门屏幕。项目运行计数检查现在会回溯 30 天，而不是之前的一小时窗口。* 批量导出压缩现在默认为 zstandard (zstd) 以提高性能。自托管环境通过 `FF_BULK_EXPORT_DEFAULT_COMPRESSION` 环境变量保留 gzip 默认值。
* 当提交重复的运行创建或更新有效负载时，LangSmith 现在会返回更清晰的 409 冲突消息。该消息指示重复项是否是运行创建请求或运行更新请求（如果可能）。
* LangSmith [MCP tools](/langsmith/langsmith-mcp-server)，除了项目名称之外，提取运行或线程历史记录现在还接受 `project UUIDs`，从而使跟踪 URL 调查更快、更不容易出错。
* OpenTelemetry 资源属性（通过 `OTEL_RESOURCE_ATTRIBUTES` 设置）现在作为 otel.resource.\* 下命名空间的元数据显示在跟踪上，因此您可以附加用户 ID 等详细信息，而无需更改跟踪器发出跨度的方式。
* 通过原始 OpenTelemetry 发送的 Vercel AI SDK 跟踪现在呈现在消息视图中。以前，这些跟踪显示空的“消息”选项卡，因为没有格式适配器声明它们。
* 选择流式传输的线程统计请求现在首先返回主要统计数据，并在准备就绪时添加反馈统计数据。
* 当运行查询超时时，运行表现在会显示超时横幅，以获得更好的响应能力。* 当一次运行具有超大输入或输出时，LangSmith 现在会保留多部分摄取批次中的跟踪。过大的输入和输出字段将替换为占位符，而不是拒绝整个批次。

### 引擎

* 当引擎项目达到每月支出限额时，下次运行状态芯片和项目支出卡现在会显示清晰的“已达到每月支出限额”状态，并带有一个按钮，可直接提高限额。
* LangSmith 通过托管 [MCP tools](/langsmith/langsmith-mcp-server) 和生成的 SDK 方法公开引擎问题列表和检索。代理和API客户端可以直接通过`issue ID`获取问题详细信息，或按项目、状态、严重性、标签和更新时间过滤问题。
* 新的引擎板标注将您指向跟踪范围设置，您可以在其中将引擎的审查限制为与运行名称或元数据值匹配的运行。

### 提示和游乐场* 自托管 [Playground](/langsmith/playground-model-providers) 和评估器出站模型调用现在支持代理环境变量，同时保留每个请求的 SSRF 验证。
* 当您从 Playground 将提示保存到应用程序时，LangSmith 会将工作区应用程序筛选器保留在所有应用程序上，而不是将 UI 的其余部分切换到该应用程序。
* 现在，在 [Context Hub](/langsmith/prompt-context-hub#context-hub) 搜索框中输入工作区成员的姓名或电子邮件也会返回他们创建的提示和资源。
* Playground 现在包括 Anthropic、Bedrock 和 Gemini Enterprise Agent Platform 模型选择器中的 Claude Sonnet 5、Claude Fable 5 和 Claude Opus 4.8。新的 Anthropic 游乐场会话默认为 Claude Sonnet 5。

### 反馈

* 现在，编辑评估者生成的反馈（例如来自实验比较视图）的分数可以正确保存，而不是因“无法添加反馈更正”而失败。
* 从LangSmith UI 添加反馈或审阅者注释不再将短期跟踪升级为延长保留。长期存在的痕迹不会改变。
* 反馈统计查询现在通过官方 ClickHouse 客户端进行路由，解决了查询失败问题并提高了与 ClickHouse 25.x 的兼容性。### 监控和警报

* 警报图表预览现在一致地处理相对日期范围，防止加载 14 天或 30 天预览时出现故障。
* [Dashboards](/langsmith/dashboards) 图表工具提示和轴现在最多显示八位小数位（以前是两位），因此非常小的成本和费率不再四舍五入为零。
* 自定义仪表板上的时间序列图表现在会为缺失的数据点留下间隙，而不是将其绘制为零，并且线条会跨越这些间隙，以便趋势保持可读。

### 自动化

* 应用不带过滤器的预构建评估器现在默认仅在根运行上运行，与手动创建的评估器相匹配。以前，它在跟踪中的每个嵌套运行中运行。
* 现在，打开或关闭在线评估器或自动化可以保存任何可以编辑规则的角色，而不是为没有保留配置权限的成员默默地恢复。

## 部署* 自托管部署现在可以请求高于之前 8/16 核和 32/16 GB 云限制的 CPU 和内存，仅受集群容量限制。下限、128 的倍数粒度和 Redis 内存排序仍然强制执行。
* 自定义 Slack 应用程序触发器现在可以选择让第三方机器人触发代理。在注册上启用允许机器人触发器切换以接受来自外部机器人的事件；来自您自己和其他 LangSmith 注册机器人的回声仍会被丢弃以防止循环。
* 代理现在会立即跳过无法访问或配置错误的非默认 MCP 服务器，而不是重试它们，从而消除了工具加载步骤中的缓慢往返并缩短了首次令牌的时间。
* 当副本报告跨单独的使用情况报告运行的重叠间隔时，LangGraph 的待机（正常运行时间）分钟数可能会多次对平台部署进行计费。现在，报告会在运行过程中每分钟进行重复数据删除，因此最多计费一次。

## 沙箱* 沙箱命令输出现在重新分块为有界的单个 WebSocket 帧，因此不重新组装连续帧（包括 Go SDK）的客户端可以读取大型流式传输或重播输出，而无需截断 JSON。
* 当未提供时，S3 沙箱挂载现在默认为 `endpoint_url` 至 [https://s3.amazonaws.com](https://s3.amazonaws.com)，因此挂载标准 AWS S3 存储桶时不再需要该字段。
* 当主机有空闲容量时，[Sandboxes](/langsmith/sandboxes) 现在可以将 CPU 突发至其请求分配的 2 倍，并且您可以请求小数（子核）vCPU 低至 0.05。
* 创建沙箱时，您现在可以配置 Git、S3 和 GCS 文件系统挂载，包括挂载路径、Git 远程、存储桶设置和缓存选项。配置的安装显示在沙盒表和详细视图中。
* LangSmith SDK 现在支持创建、列出、更新和删除沙箱注册表，以拉取私有容器映像以及现有的沙箱和快照操作。
* 沙箱快照构建现在可以为基于沙箱主机的环境请求 XFS 根文件系统。* 当底层主机中断时，沙箱创建不再间歇性失败并出现“沙箱未就绪”错误。受影响的容量现在会重试争用资源锁定并自动恢复，而不是让池降级。
* 沙箱主机启动现在会在重用之前验证完整版本目录，因此丢失的 initrd 不会在部分或过时安装后不再导致创建时失败。
* 从 Docker 镜像创建沙箱快照现在会记录镜像的标签（例如 ubuntu:24.04 变为 24.04 标签），从不带标签的快照名称创建沙箱会解析最新标签，镜像 Docker。
* 自托管 LangSmith 安装现在显示 [Sandboxes](/langsmith/sandboxes) 导航项，并使用实例级沙箱标志打开沙箱页面。

＃＃ 行政* 企业使用配置页面上的新项目和用户限制选项卡允许您设置特定项目或用户范围内的每月跟踪计数限制。在页面中添加、编辑和删除限制。
* 匿名组织现在在成员页面上显示“匿名模式已开启”横幅，并且使用情况细分隐藏了非内部查看者的按用户分组选项。
* 新的 API 密钥现在默认具有有限的到期日期，而不需要自定义值。当组织强制执行较短的最大值时，表单将默认为该最大值。
* 您现在可以通过 GET /api/v1/workspaces/ 直接获取单个工作区，而不是列出所有工作区并过滤客户端。
* 组织和工作区管理员现在可以直接从“成员设置”页面编辑待处理成员邀请的角色，无需取消并重新发送邀请。
* 使用限制页面现在显示每个工作区配置的总计和扩展（长期）跟踪限制，包括以前在支出限制显示为“无限制”时隐藏的上限。* 在邀请已成为待定组织受邀者或活跃组织成员的用户时，批处理工作区邀请端点不再返回 409 错误。这些用户将直接添加到工作区，无需新的组织邀请。
* 编辑待定成员邀请对话框中的角色选择器现在使用可滚动选择，与邀请流程相匹配。这可确保在定义许多工作区角色时可以访问所有自定义角色。
* 自托管部署现在可以将 OIDC 授权请求中的空格编码为 %20 而不是 +，因此单点登录可与拒绝范围列表默认 + 编码的身份提供商配合使用。通过设置 OAUTH_URL_ENCODE_SCOPE_SPACES=true 来启用它。
* 当付款或业务详细信息使表单高于屏幕时，计费升级对话框现在保留在视口内并滚动。
* 具有管理成员权限的非管理员呼叫者无法再向工作区成员分配受限角色或邀请具有受限角色的用户加入工作区。
* 在 API 密钥设置页面上按工作区过滤组织的服务密钥和个人访问令牌。* 没有工作区的用户：管理权限无法在 UI 中使用受限角色进行邀请、角色更改或用户删除。
* 当禁用组织级邀请时，将现有的活动或待定组织成员添加到工作区不再失败。已禁用的组织邀请继续阻止新的组织受邀者。
* 当组织的角色数量超出屏幕显示范围时，角色设置页面现在可以正确滚动。
* 组织管理员可以再次在组织成员设置页面中编辑其他组织管理员的角色并删除其他组织管理员。组织操作员共享相同的管理员级别权限，但不应管理其他管理员，现在可以正确阻止编辑、删除成员或将成员提升为组织管理员。

### 法学硕士网关* LLM 网关数据保护策略现在可以配置保护管道超时是允许请求通过还是阻止请求。现有策略默认允许超时请求。
* LLM 网关现在支持 POST /openai/v1/responses/compact （以及旧版 /responses/compact），通过聊天形状响应处理程序进行路由。
* Guard 策略现在允许您选择要检测的 PII 规则类别，并具有单独的基于规则的较快检测选项和基于模型的较慢检测选项，而不是单个开/关 PII 切换。
* 网关防护秘密修订现在可以检测其他令牌格式，包括 SendGrid API 令牌、Google OAuth 访问令牌、JWT、Slack webhook URL 和旧版 LangSmith 密钥。
* [LLM Gateway](/langsmith/llm-gateway) 策略页面现在允许您按支出限制或使用百分比对每个部分进行排序，并筛选到特定的工作区、用户或 API 密钥。

**2026 年 6 月 15 日至 19 日**

## 可观察性和评估

### 自动化

* [Automations](/langsmith/rules) 现在允许您控制每个操作的跟踪保留，因此与规则匹配的跟踪可以保留基本保留而不是升级。

＃＃＃ 引擎* [Engine](/langsmith/engine) 问题板现在会在未连接 GitHub 时显示“连接 GitHub”操作，因此您无需离开该板即可设置拉取请求创建。
* [Engine](/langsmith/engine) 现在具有包含访问请求的统一启用屏幕，组织设置将引擎使用和限制整合到一处。
* 当支出超过每个配置的阈值时，组织管理员现在会收到[Engine](/langsmith/engine)支出电子邮件，并且暂停或禁用引擎现在会要求确认。

### 数据集和实验

* [Experiments](/langsmith/analyze-an-experiment) 现在在标题和进度列中显示实时加载进度，以便您可以实时跟踪已完成和评估的运行。
* [Evaluators](/langsmith/evaluators) 现在在高级选项中包含跟踪保留切换，因此当适合您的工作流程时，评分跟踪可以保持基本保留。
* [Evaluator](/langsmith/evaluators) 提示编辑现在提供了一种高级模式，可以使用单独的变量映射直接编辑 Mustache 模板。
* 现在，您可以在创建[dataset](/langsmith/manage-datasets)时应用资源标签，包括从头开始、文件上传或克隆。
* 自动附加断言 [evaluators](/langsmith/evaluators) 现在从参考输出中读取断言，因此实验分数反映了实际的通过和失败结果。

### 提示和游乐场* [OAuth client credentials](/langsmith/model-configurations#oauth-client-credentials) 现在支持模型配置的每个工作空间设置，因此工作空间管理员可以在保存的提示和模型上自助提供 OAuth。
* [Playground](/langsmith/playground-model-providers) 现在在响应 API 上公开了OpenAI 推理模型的推理摘要选项。
* 型号下拉列表不再建议 OpenAI 兼容端点的 OpenAI 型号，因此您可以输入自己的 [custom model name](/langsmith/model-configurations)。

### 追踪

* [Trace query syntax](/langsmith/trace-query-syntax) 现在有完整的运算符参考、字段表和快速示例，因此 API 过滤更容易发现。
* [OpenTelemetry guide](/langsmith/trace-with-opentelemetry) 现在解释了如何将跨度链接到现有的 LangSmith SDK 跟踪，以及当父跨度从未到达时会发生什么，因此跨进程跟踪更容易调试。

### 监控和警报

* [Dashboards](/langsmith/dashboards) 现在包含一个图表生成器，其中包含图表模板、创建和编辑窗格以及时间序列图表上的画笔和系列控件。
* 您现在可以将 [alerts](/langsmith/alerts) 作为本机通知目标发送到 Slack，并从 UI 连接或断开 Slack 应用程序。

## 部署

* 预览 [deployments](/langsmith/deploy-overview) 现在为预览提交构建映像，而不是重用父部署的映像。

## 沙箱* [Sandbox auth proxy](/langsmith/sandbox-auth-proxy) 现在记录了 GCP 规则和服务帐户处理，因此通过代理访问 Google API 更加清晰。
* [Sandboxes](/langsmith/sandboxes) 现在将 AWS US SaaS 可用性标记为普遍可用，因此区域表反映了当前的推出情况。
* [Sandboxes](/langsmith/sandboxes) 现在支持 Git 挂载和 Google Cloud Storage 存储桶挂载。

## 管理和计费

### 管理

* [Organization settings](/langsmith/administration-overview) 现在澄清 SSO/SCIM 组名称可以省略空格，因此不允许空格的企业 IdP 仍然可以正常工作。
* Vanta MCP 集成现已普遍适用于所有工作区。
* 创建数据集、提示和项目时应用标签现在由专用的 [tag-on-create permissions](/langsmith/administration-overview) 管理。

### 法学硕士网关

* [LLM gateway](/langsmith/llm-gateway) 现在支持 Gemini Enterprise Agent Platform 的本机 Gemini 路由和 OpenAI 嵌入端点。
* [Gateway guard](/langsmith/llm-gateway) 策略现在接受精细的 PII 配置和可配置的超时操作。

### 使用和计费

* [Granular billable usage](/langsmith/granular-usage) 现在澄清了组织范围，以便您可以更准确地解释使用总量。

**2026 年 6 月 8 日至 12 日**

## 可观察性和评估

### 引擎* [Engine](/langsmith/engine) 现在仅在项目视图中显示项目级别支出，因此组织范围的支出保留在组织设置界面中。
* [Engine](/langsmith/engine) 现在将 Slack 问题警报平台固定在滚动问题列表上方，以便在您浏览时标注保持可见。

### 数据集和实验

实验表现在显示加载进度条，显示已完成和评估的运行次数，并且在此功能之前的实验显示占位符进度条。

* [Dashboards](/langsmith/dashboards) 现在支持 v2 图表 API 支持的时间序列条形图和折线图，因此监控指标可以使用较新的图表类型。
* 分类反馈现在显示实验表中的派生百分比，因此通过/失败指标更容易扫描。

### 提示和游乐场

* [Playground](/langsmith/playground-model-providers) 现在为支持 OAuth 的预设创建端到端的 OAuth 承载，因此长时间运行的批处理和流可以继续工作。

## 沙箱

* [Sandbox auth proxy](/langsmith/sandbox-auth-proxy) 现在支持 GCP 身份验证流程，因此沙箱工作负载可以通过代理访问 Google API。

## 修复

* 引擎试用模式不再显示粗算的 LCU 项目符号，因此定价副本的误导性较小。

**2026 年 6 月 1-5 日**

## 可观察性和评估

### 自动化* [Run rule](/langsmith/rules) webhook 有效负载现在包含每次运行的跟踪深度链接，因此下游系统可以直接跳回到跟踪。

### 引擎

* 每个工作空间 [Engine](/langsmith/engine) 支出现已普遍可用：您可以直接在引擎设置页面上查看 LCU 和 USD 支出，包括会话级支出。
* 引擎设置页面现在在一处显示其他引擎详细信息。
* 您可以从 API 和 Webhook 设置 UI 轮换 [Engine issue-board webhook](/langsmith/engine-webhooks) 签名密钥。
* 引擎问题列表添加了按跟踪计数排序选项。

### 数据集和实验

* 新的开箱即用 [Assertions evaluator](/langsmith/assertions) 根据参考输出中指定的明确标准列表对输出进行评分，并且当您将断言样式示例添加到数据集时，会自动附加断言规则。
* 实验细节、[comparison](/langsmith/compare-experiment-results) 和全局实验表中的评估指标得到改进。

### 提示和游乐场

* [Playground](/langsmith/playground-model-providers) 支持 Amazon Bedrock API 密钥身份验证，让您可以使用不记名令牌而不是 AWS 凭证进行身份验证。

### 追踪* 当运行有您尚未看到的审阅者注释时，[trace view](/langsmith/view-traces) 现在会在运行的操作菜单上显示未读指示器。
* 瀑布视图现在是全高的，并带有粘性转向标题，因此您可以在滚动长轨迹时保持自己的位置。
* 全局搜索现在包括上下文和沙箱

## 部署

* 您现在可以从[Studio](/langsmith/studio)页面触发LangSmith部署。
* LangSmith 部署现在支持[deploying Google Agent Development Kit (ADK) agents](/langsmith/deploy-google-adk)。

## 沙箱

* [Sandbox proxy rules](/langsmith/sandbox-auth-proxy) 现在支持配置 AWS 身份验证，因此沙箱可以通过带有签名请求的代理访问 AWS 服务。
* 沙箱可以从 Dockerfile 构建源创建[snapshots](/langsmith/sandbox-snapshots)。

## 管理和计费

### 管理

* 组织管理员现在可以从 [organization settings](/langsmith/administration-overview) 页面禁用个人访问令牌创建。

### 使用和计费

* [Granular billable usage](/langsmith/granular-usage) 现在支持按保留层进行过滤和分组，将长期跟踪与短期跟踪分开。
* 粒度计费使用页面现在显示 LangSmith 部署使用情况，包括执行的节点、代理运行和代理正常运行时间，以及跟踪使用情况。

## 修复* 改进了加载大迹线的性能。
* 现在，当您重新打开过滤器下拉列表进行编辑时，会保留元数据的过滤器值。
* 数据集创建现在使用多选下拉列表来选择 CSV 字段。

**2026 年 2 月 16 日至 20 日**

## 可观察性和评估

### 见解

* [Insights Agent](/langsmith/insights) 现在支持每日、每周或自定义 cron 间隔的计划报告，因此无需手动触发即可生成报告。时间范围是动态计算的，因此“过去 24 小时”报告始终反映运行时的最新窗口，而不是配置时的窗口。

### 数据集和实验

* 您现在可以将任何实验固定为基线。固定的实验位于[Experiments](/langsmith/compare-experiment-results)视图的顶部，并作为以后运行的自动比较点，显示每列的性能增量，因此改进和回归立即清晰。

**2026 年 2 月 2 日至 6 日**

## 可观察性和评估

### 成本跟踪* [Cost tracking](/langsmith/cost-tracking) 现在超出了 LLM 调用范围。提交任何运行的自定义成本元数据，例如昂贵的工具调用、第三方 API 或检索步骤，以便从单个仪表板监控、调试和优化整个代理堆栈的支出。

### 追踪

* 现在，您可以将 [configure which parts of a trace's inputs and outputs](/langsmith/configure-input-output-preview) 出现在跟踪表中，因此使用自定义跟踪格式的团队可以显示最相关的字段，减少混乱，并更快地识别需要仔细查看的跟踪。

**2025 年 12 月 15 日至 19 日**

## 可观察性和评估

### 注释和人工反馈

* 新的成对 [annotation queues](/langsmith/annotation-queues) 让审阅者可以并排比较两次运行，并选择选项 A 更好、选项 B 更好，还是两者在评分标准项目中相等。 LangSmith 自动在两个实验之间配对运行，并管理队列、审阅者分配和跟踪访问，因此您可以跨代理、提示和模型运行 A/B 评估，包括语气、正确性、有用性或风格等主观维度。

**2025 年 12 月 8 日至 12 日**

## 可观察性和评估

### 追踪* LangSmith Fetch，一个新的命令行工具，将 LangSmith 跟踪直接带入您的终端、编码环境或 IDE。使用 `pip install langsmith-fetch` 安装它，然后使用 `--limit`、`--after` 和 `--last-n-minutes` 等过滤器检索跟踪，或将跟踪和线程批量导出到文件以进行分析、脚本编写或数据集创建。

**2025年12月1日至5日**

## 可观察性和评估

### 成本跟踪

* [Cost tracking](/langsmith/cost-tracking) 现在自动记录主要模型提供商的代币使用情况和衍生成本，您可以提交工具、检索步骤和其他操作的自定义成本数据。成本显示在跟踪树、项目统计数据和仪表板中，并带有用于非标准定价的可编辑价格图。

**2025 年 11 月 17 日至 21 日**

## 管理和计费

### 管理

* LangSmith 现已位于 Okta 集成网络上，因此企业团队可以使用 SCIM 来配置和取消配置用户，并通过 Okta 的引导设置来配置 SSO。有关访问控制选项，请参阅[administration overview](/langsmith/administration-overview)。

**2025 年 10 月 20 日至 24 日**

## 可观察性和评估

### 见解* [Insights Agent](/langsmith/insights) 现在普遍适用于 Plus 和 Enterprise 计划。它通过使用模式聚类、不良交互分析以及自定义分组和过滤来分析表面使用模式、代理行为和故障模式的生产跟踪。

### 数据集和实验

* [Multi-turn evals](/langsmith/online-evaluations-multi-turn) 测量跨多个交换的端到端代理对话，对语义意图、语义结果和代理轨迹进行评分，包括工具调用和决策。

**2025 年 10 月 13 日至 17 日**

## 可观察性和评估

### 数据集和实验

* [Dataset creation](/langsmith/manage-datasets) 现在从上传的 CSV 和 JSONL 文件自动推断架构，支持在上传过程中添加元数据字段，支持列映射和重命名，并支持通过新上传向现有数据集批量添加。

## 部署

* LangGraph 平台现为 [LangSmith Deployment](/langsmith/deploy-overview)，LangGraph Studio 现为 [LangSmith Studio](/langsmith/studio)。 LangSmith 现在涵盖三个服务：可观察性、评估和部署。现有部署、API、工作流程、定价和合同保持不变，无需采取任何操作。

**2025 年 10 月 6 日至 10 日**

## 可观察性和评估

### 数据集和实验* 除了 Python 之外，您现在还可以使用 JavaScript 编写自定义代码 [evaluators](/langsmith/evaluators)，因此 TypeScript 团队可以端到端地留在其生态系统中。

**2025 年 9 月 22-26 日**

## 可观察性和评估

### 数据集和实验

* [Composite evaluators](/langsmith/online-evaluations-composite) 使用加权平均值或加权总和以及可自定义的权重将多个评估者分数合并为一个指标。

**2025 年 9 月 8 日至 12 日**

## 管理和计费

### 管理

* 您现在可以在 [organization level](/langsmith/administration-overview) 创建服务密钥，范围涵盖多个工作区或整个组织，并分配角色（包括自定义角色）以获得精细权限。

**2025 年 8 月 25 日至 29 日**

## 部署

* [LangSmith Deployment](/langsmith/deploy-overview) 现在自动对修订进行排队，仅在当前修订完成后处理每个新修订，以防止重叠部署和冲突。

**2025 年 8 月 11 日至 15 日**

## 部署

* [Studio](/langsmith/studio) 现在包含跟踪模式，可直接在 Studio 中显示您的 LangSmith 跟踪，并支持注释运行并将其添加到数据集以进行评估。

**2025 年 7 月 28 日至 8 月 1 日**

## 可观察性和评估

### 数据集和实验* Align Evals 提供了一个类似于游乐场的界面，用于迭代 [evaluator](/langsmith/evaluators) 提示，并将人工评分的分数与 LLM 生成的分数并排比较，以显示未对齐的情况。

## 部署

* LangSmith 现在将跟踪链接到 [LangSmith Deployment](/langsmith/deploy-overview) 中的服务器日志，因此您可以直接从跟踪打开用户和系统日志。

**2025 年 7 月 21-25 日**

## 可观察性和评估

### 追踪

* [Data export](/langsmith/data-export) 现在支持按计划导出跟踪，因此数据仓库、监控平台和仪表板等外部系统无需自定义基础设施即可保持同步。

**2025 年 7 月 7 日至 11 日**

## 部署

* 新的“监控”选项卡显示可自定义时间范围内的 [deployment](/langsmith/deploy-overview) 指标，包括 CPU 和内存使用情况、API 请求延迟和活动运行计数。

**2025 年 6 月 30 日至 7 月 4 日**

## 可观察性和评估

### 数据集和实验

* 现在，您可以通过将输入、输出和参考输出中的字段分解为自己的列、隐藏或重新排序列以及调整反馈分数的小数精度来创建 [evaluation results](/langsmith/analyze-an-experiment) 的自定义视图。

## 管理和计费

### 管理* LangSmith [API keys](/langsmith/administration-overview) 现在支持过期日期，因此您可以限制临时任务或团队成员的访问权限。

**2025 年 6 月 16 日至 20 日**

## 可观察性和评估

### 提示和游乐场

* [Playground](/langsmith/playground-model-providers)现在支持调用OpenAI和Anthropic的内置工具，例如网页搜索和MCP，因此您可以验证工具选择和参数传递。

## 部署

* [Studio](/langsmith/studio) 现在允许您在 UI 中运行代理评估而无需代码，与参考输出进行比较并使用自定义标准对响应进行评分。

**2025 年 6 月 2-6 日**

## 可观察性和评估

### 成本跟踪

* [Cost tracking](/langsmith/cost-tracking) 现在考虑缓存令牌、文本和图像等多种令牌模式以及推理令牌，并支持跟踪任意令牌类型的成本。

**2025 年 5 月 26-30 日**

## 可观察性和评估

### 提示和游乐场

* [Prompts](/langsmith/prompt-context-hub#prompts) 现在支持 webhook 触发器，在更新时将提示同步到外部系统，例如 GitHub、数据库或 CI/CD 管道。

**2025 年 5 月 19 日至 23 日**

## 部署* 部署在 [LangSmith](/langsmith/deploy-overview) 上的每个代理现在都公开其自己的模型上下文协议 (MCP) 端点，因此该代理可以用作任何支持 MCP 流式 HTTP 的客户端中的工具，无需自定义代码或基础设施。

## 管理和计费

### 使用和计费

* SaaS 客户现在可以每月查看[usage charts](/langsmith/granular-usage)，在一个地方跟踪所有计费指标。

**2025 年 5 月 12 日至 16 日**

## 可观察性和评估

### 监控和警报

* [Agent observability](/langsmith/observability) 显示工具调用和运行统计信息，包括最常用的工具和运行、它们的延迟以及产生最多错误的工具和运行。

## 部署

* LangGraph 平台，现为 [LangSmith Deployment](/langsmith/deploy-overview)，实现了大规模部署和管理长期运行、有状态代理的普遍可用性，具有一键式 GitHub 到生产部署、集成内存和持久性、可扩展 API 以及跨云、混合、自托管和开发人员部署选项的代理注册表。
* [Studio](/langsmith/studio) v2 在本地运行，无需桌面应用程序，支持在 UI 中编辑提示和配置，与 Playground 集成，并允许您下载生产跟踪以在本地调试它们。

**2025 年 5 月 5 日至 9 日**

## 可观察性和评估

### 追踪* LangSmith 现在支持[multimodal content](/langsmith/log-multimodal-traces)，适用于 Playground、注释队列和数据集的图像、PDF 和音频，包括将文件附加到数据集示例，无需进行 Base64 编码，以及在应用程序中可视化内容。

**2025 年 4 月 21-25 日**

## 可观察性和评估

### 监控和警报

* [Alerts](/langsmith/alerts) 发送有关错误率、运行延迟和反馈分数的实时通知，以便您可以主动捕获生产故障。

**2025 年 3 月 31 日至 4 月 4 日**

## 可观察性和评估

### 提示和游乐场

* [Playground](/langsmith/playground-model-providers) 现在允许您内联创建数据集并向现有数据集添加示例，而无需离开 Playground。

**2025 年 3 月 24 日至 28 日**

## 可观察性和评估

### 追踪

* LangSmith 现在具有适用于 LangChain 和 LangGraph 应用程序的端到端本机 [OpenTelemetry support](/langsmith/trace-with-opentelemetry)，包括跨微服务的分布式跟踪。

### 数据集和实验

* 您现在可以直接在 UI 中为数据集和跟踪项目定义[evaluators](/langsmith/evaluators)，无需任何代码，包括带有预构建模板、可自定义提示、变量映射、评分和少样本支持的 LLM 法官评估器。

**2025 年 3 月 17-21 日**

## 部署* [Studio](/langsmith/studio) 现在允许您通过使用 `langgraph_nodes` 标记配置字段来查看和编辑 UI 中的节点逻辑，无需更改代码即可编辑提示，并将 Playground 实验同步回图表。

**2025 年 3 月 10 日至 14 日**

## 可观察性和评估

### 追踪

* LangSmith 现在支持使用两行代码跟踪 [OpenAI Agents SDK](/langsmith/trace-with-openai-agents-sdk) 应用程序，以便逐步观察代理执行和推理。

### 数据集和实验

* 现在，您可以在 UI 中重命名 [experiment](/langsmith/analyze-an-experiment)，可以在运行后从 Playground 表标题中重命名，也可以使用实验视图中的铅笔图标重命名。

**2025 年 2 月 24 日至 28 日**

## 可观察性和评估

### 数据集和实验

* 您现在可以按元数据对[experiment results](/langsmith/analyze-an-experiment)进行分组，以分析跨用户组或主题领域等细分市场的评估绩效。

## 修复

* 新的摄取后端服务将跟踪摄取与前端请求处理分开，从而改善平均请求处理和高流量响应时间。

**2025 年 2 月 17-21 日**

## 可观察性和评估

### 提示和游乐场

* [Playground](/langsmith/playground-model-providers) 现在可以使用LangSmith 中保存的工作区机密，以实现跨环境的一致凭证管理。

**2025 年 2 月 3 日至 7 日**## 可观察性和评估

### 数据集和实验

* 新的[experiment view](/langsmith/analyze-an-experiment)为每个反馈键提供了自己的列，并添加了过滤、排序和热图来发现模式和性能区域。

## 部署

* 您现在可以在 LangSmith Playground 中从 [Studio](/langsmith/studio) 打开 LLM 运行，以便在线程内进行调试、可视化和提示实验。

**2025 年 1 月 27-31 日**

## 可观察性和评估

### 追踪

* [Traces](/langsmith/view-traces) 现在包含一个瀑布图，突出显示延迟瓶颈并显示哪些组件是并行运行还是顺序运行。

**2025 年 1 月 20-24 日**

## 可观察性和评估

### 提示和游乐场

* [Playground](/langsmith/playground-model-providers) 增加了简化的提示设置 UI、默认模型配置、增强的工具管理模式以及改进的并排比较。

### 数据集和实验

* 新的[Pytest and Vitest integrations](/langsmith/pytest)让您可以使用熟悉的测试框架运行评估，并具有调试、指标跟踪和内置评估功能。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/changelog.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。