<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Self-hosted LangSmith changelog | https://docs.langchain.com/langsmith/self-hosted-changelog -->

# 自托管 LangSmith 变更日志

**订阅**：我们的变更日志包括一个 [RSS feed](https://docs.langchain.com/langsmith/self-hosted-changelog/rss.xml)，可以与 [Slack](https://slack.com/help/articles/218688467-Add-RSS-feeds-to-Slack)、[email](https://zapier.com/apps/email/integrations/rss/1441/send-new-rss-feed-entries-via-email)、Discord 机器人（如 [Readybot](https://readybot.io/) 或 [RSS Feeds to Discord Bot](https://rss.app/en/bots/rssfeeds-discord-bot)）以及其他订阅工具集成。

[Self-hosted LangSmith](/langsmith/self-hosted) 是企业计划的附加组件，专为我们最大、最注重安全的客户而设计。欲了解更多详情，请参阅[Pricing](https://www.langchain.com/pricing)。 [Contact our sales team](https://www.langchain.com/contact-sales) 如果您想要在您的环境中试用 LangSmith 的许可证密钥。

**2026-12-17**

## langsmith-0.19.0-rc.38

**LangSmith版本：** `0.19.11rc1`

* 此版本打包了与 langsmith-0.19.0-rc.37 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.19.0-rc.37](#langsmith-0-19-0-rc-37)发行说明。

**下载 Helm 图表：** [⟦T1⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.38/langsmith-0.19.0-rc.38.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T2⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.19.0-rc.7/langsmith-sandbox-0.19.0-rc.7.tgz)

**2026-12-17**

## langsmith-0.18.35

**LangSmith版本：** `0.18.2026121701`

* 当 ClickHouse 查询被禁用但摄取保持启用状态时，`GET /api/v1/info/health` 不再返回 500 错误。 ClickHouse 磁盘空间不足警告在 UI 中继续有效。

**下载 Helm 图表：** [⟦T5⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.35/langsmith-0.18.35.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T6⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.26/langsmith-sandbox-0.18.26.tgz)

**2026-12-17**

## langsmith-0.18.34

**LangSmith版本：** `0.18.2026121700`* 此版本包含与 langsmith-0.18.32 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.32](#langsmith-0-18-32)发行说明。
* 您可以使用 `--reuse-values` 进行升级，而无需在现有值中定义 `clickhouse.query`。

**下载 Helm 图表：** [⟦T10⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.34/langsmith-0.18.34.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T11⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.25/langsmith-sandbox-0.18.25.tgz)

**2026-12-17**

## langsmith-0.18.33

**LangSmith版本：** `0.18.2026121700`

* 此版本包含与 langsmith-0.18.32 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的 [langsmith-0.18.32](#langsmith-0-18-32) 发行说明。
* 要停用 ClickHouse，请将 `clickhouse.enabled` 设置为 `true` 并将 `clickhouse.query.enabled` 设置为 `false`。等到 **设置** > **基础设施** > **实例** 显示 7 天没有读取，然后再禁用 ClickHouse。有关完整程序，请参阅[Decommission ClickHouse](/langsmith/self-host-smithdb-decommission-clickhouse)。

**下载 Helm 图表：** [⟦T17⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.33/langsmith-0.18.33.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T18⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.25/langsmith-sandbox-0.18.25.tgz)

**2026-12-17**

## langsmith-0.17.84

**LangSmith版本：** `0.17.2026121700`

* 当连接 URL 设置 `sslnegotiation=direct` 并启用自定义 TLS 时，自托管 LangSmith 服务可以通过 TLS 直通代理连接到 PostgreSQL。

**下载 Helm 图表：** [⟦T21⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.84/langsmith-0.17.84.tgz)

**2026-12-17**

## langsmith-0.19.0-rc.37**LangSmith版本：** `0.19.11rc1`

* 指标发布和回填将超出每条消息摄取大小限制的页面拆分为更小的消息，避免重试循环，同时保留原子写入。
* 旧的运行数据不再重复压缩而不改变其存储布局，避免不必要的后台工作和 CPU 使用。
* 异步 SQL 作业 ID 是全局唯一的，即使现有作业属于不同的主体，重复使用 ID 也会返回重复作业错误。升级之前，请检查异步 SQL 队列中是否有重复的 ID，这可能会阻止新的唯一性索引成功构建。
* 使用 `array_length(feedbacks)` 运行过滤器的 SQL 查询会返回正确的过滤结果，而不是因“列表字段只能使用 `array_matches()` 进行过滤”而失败或忽略过滤器。
* 如果线程结束时间可用，线程表会显示经过的持续时间，包括轮次之间的空闲时间，并将上次开始时间替换为上次结束时间。 `thread_duration` 过滤器测量从第一个跟踪开始到最近的跟踪结束，为已完成的单轮线程提供非零持续时间，并排除没有记录结束的线程。* 轨迹规则在其过滤器中接受线程级字段，例如跟踪计数，保存时不会出现错误。
* Metastore PostgreSQL 连接支持通过 TLS 路由代理（例如 OpenShift 路由）进行直接 TLS 协商（包括在迁移期间），而不会更改默认连接行为或证书验证。启用 `ssl_direct_negotiation` 和 `use_ssl` 即可使用它。
* 压缩不再重复处理具有相同启动时间的运行数据，减少不必要的后台资源使用。
* 启用内存归属时，线程关闭期间进程不再崩溃。
* 当 PostgreSQL 在提交期间重新启动或故障转移时，摄取的数据不会受到潜在的丢失和查询失败的影响。当提交结果不确定时，数据文件会被保留，而不是像写入已回滚一样被删除。
* 线程消息视图会选择具有最新 AI 输出的对话，以轮流进行没有根标记对话的对话，从而防止护栏、路由器或内容过滤器调用隐藏代理的消息。根标记的对话保留优先级。
* 无效的数据库负载报告将被丢弃，而不中断 Pod 状态更新或心跳。* 失败的数据发布会在 Metastore 中断或 PostgreSQL 重新启动后自动重试，从而使受影响的数据段可用于压缩，而无需重新启动摄取 Pod。
* 使用自定义检查点或自定义加密的代理服务器通过在检查准备情况之前等待 Python gRPC 服务器启动来避免启动延迟。
* 实例页面绘制了最早的待处理摄取任务的时间以及待处理任务计数，使摄取延迟更容易评估。空队列报告年龄为零。
* 使用空或不可解析的请求正文保存 Playground 模型配置会返回 `422` 验证错误，而不是 `500` 服务器错误。有效请求不变。
* 您可以在 `RSQ_REDACTION_SESSIONS` 中为每个会话设置 `horizon_sec`，以限制发布后密文消息保持重试资格的时间。如果下次重试开始时间超出此限制，消息将被丢弃，并且忽略该设置将保留现有的重试行为。
* 编辑耗尽重试或超时的运行将使用输入、输出和错误的占位符保存，而不是被删除。要保存原始数据而不进行编辑，请在 `RSQ_REDACTION_SESSIONS` 中将每个会话的 `on_failure` 设置为 `write_unredacted`。* 代理对话在运行开始时不再显示排队消息两次。取消将停止活动运行，或者如果没有活动，则停止下一个排队的运行。
* 在列出或检索修订以及更新修订状态时，修订 API 端点强制执行所属部署的基于属性的访问控制 (ABAC) 策略。列表排除未经授权的部署，同时保留准确的分页总数，未经授权的读取或更新返回`404`。
* 在 **设置** > **措辞** 中，审阅关闭通知字段会打开并填充默认措辞，同时保留保存的自定义措辞。清除标题会隐藏通知及其预览中的标题，而空白消息则使用默认消息。
* 在 Online Insights 细分中选择叶类别或子类别会在可调整大小的侧窗格而不是新的浏览器选项卡中打开匹配的跟踪。该窗格保留了报告的项目、日期范围和类别筛选器，以便您无需离开报告即可检查跟踪详细信息。
* 通过网关路由的 Groq SDK 和 ChatGroq 请求会成功，而不是因 `501`“路径未列入允许列表”错误而失败。* 沙箱主机上的内存不足情况会终止各个沙箱虚拟机，而不是终止主机及其上运行的所有沙箱。
* Raven-1 问题的每个问题有 500 个标记的限制，将说明和答案选项或标准一起计算。超出限制的问题会在推理前返回 HTTP `422` 以及问题 ID 和令牌计数，包括使用模型别名时。
* 当您切换到“详细信息”并返回时，“轨迹统计”窗格会保留其宽度和折叠状态，从而防止其意外重新打开和移动消息。
* **设置** > **使用** > **数据保留** 中的扩展跟踪保留开关允许具有保留管理权限的用户在组织范围内禁用扩展保留。禁用后，无法选择扩展作为默认保留层，并且工作区无法重新启用它。
* 成本和令牌目标分析按整个跟踪总数而不是单个模型调用百分位数对跟踪进行分组。这可以防止空的低端比较组和错误地包含几乎所有迹线的高端组。* 注释队列审查和概述页面将已删除的运行和线程标记为“不可用”，而不是将其详细信息留空。两个页面在悬停时显示一致的项目详细信息，并将没有时区的开始时间解释为 UTC。
* 注释队列审阅列表使用带有项目计数的选项卡，使用左/右箭头键切换选项卡，上/下箭头键导航项目。在放弃未保存的更改之前切换项目或选项卡会提示，并且失败的“完成”操作始终显示错误。
* 您可以通过设置 `AUTHZ_RESULT_LOCAL_CACHE_MS` 在每个 pod 上本地缓存允许的授权决策来减少 Redis 负载（默认 `0`，已禁用）。除了现有的 60 秒 Redis 缓存 TTL 之外，缓存决策还可以将撤销延迟最多配置的持续时间。
* 审核日志记录通过 SSO 即时配置创建的组织和工作区成员资格，包括自托管 OIDC。每个条目都标识配置的用户、分配的角色和受影响的工作区。* 您可以通过使用`PRICE_MODEL_MAP_LOCAL_CACHE_MS`（默认`0`，禁用）启用每个 Pod 模型定价缓存来减少摄取期间的 Redis 读取。启用它可以将价格更新延迟最多两倍于现有刷新延迟的配置缓存持续时间，并且在该窗口期间摄取的运行将保留旧费率。
* 注释队列项 API 响应识别每个新项如何进入队列，包括原始自动化规则，并在重新添加时保留其原始源。您可以通过 API、SDK 和 CLI 按规则过滤项目列表和计数，但现有项目没有来源信息。
* 来自没有显示名称的发件人的邮件在多人线程中显示“未知发件人”，而不是显示为来自上一个发件人。机器人名称在一人线程中仍然可见。
* 当这些挂载与快照的挂载不同时，从内存快照创建的沙箱会使用请求的存储桶和 Git 挂载进行冷启动，而不是默默地使用快照的挂载。如果需要恢复内存，则创建会返回 HTTP `422` (`saved_memory_mounts_changed`)。* `GET /api/v2/platform/gateway-policies` 使用光标分页列出LLM网关策略，返回`items`和`next_cursor`。该端点支持从 1 到 100（默认 20）的页面大小，并且现有的 v1 端点仍然可用。
* 组织管理员可以阻止个人访问令牌访问各个工作区，同时保持服务密钥不受影响。该策略适用于现有令牌而不撤销它们，并且禁用它可以恢复访问权限。
* 只要指定 `--output`，CLI 就会写入 JSON 文件，包括未选择格式时。线程消息请求分页以满足 100 轮以上的限制，而项目问题事件请求上限为 500 轮并打印通知而不是失败。
* 组织设置单独列出每个资源授予，包括资源和主体详细信息、访问级别、到期时间和主工作区。您可以按工作区和访问级别筛选授权、翻阅结果并在代理的主工作区中打开代理。
* MCP 核心工具集仅包含只读工具，可扩展对跟踪、数据集、示例、评估器、提示和问题的访问。使用`?toolset=core`的连接拒绝调用该组之外的工具，而默认值和`toolset=all`保持不变。* MCP 客户端可以使用 `as_of` 和 `tag` 通过 `call_operation` 标记数据集版本。移动标签会使示例和其他标签保持不变。
* 当服务器因太长而拒绝请求的窗口时，CLI 运行和跟踪查询会自动在 400 天的窗口内重试，并在 stderr 上报告调整情况。接受较长窗口的服务器将继续接收完整的请求范围。
* 线程消息视图突出显示反馈引用的文本，而不需要您打开证据查看器，包括来自旧评估的引用，并且失败的查找不再隐藏其他引用。您可以通过单击引用的范围或使用键盘可访问的“显示反馈证据”菜单来打开证据。
* 保存的 Databricks 模型配置显示在网关模拟器、模型访问建议以及主要和后备模型选择器中。网关配置编辑器支持 Databricks 工作区和 API 路由设置、验证兼容性，并在“设置”中的编辑导致配置与网关不兼容时发出警告。* Workspace API 密钥可以列出托管工具服务器，而无需指定用户身份，从而避免 API 和 Terraform 请求出现 `403` 错误。列表包括工作区和内置服务器，但不包括个人服务器，并且仅当密钥具有 `workspaces:credentials:read-metadata` 权限时才显示工作区凭据状态。
* 成绩单页面和流在消耗它们的运行中显示排队的转向消息，而不是作为单独取消的轮次，并在运行结束时保留回复。使用 `reason=taken` 取消正在运行的运行将返回 `404` 并使运行保持运行状态。
* 具有只读数据集访问权限的用户可以加载实验视图覆盖，包括列显示设置，但修改它们仍需要数据集更新权限。 OpenAPI 规范记录了这些覆盖的正确 API 路径。
* 您可以使用 `langsmith workspace-secrets` CLI 命令列出、创建、更新和删除工作区机密。列表显示密钥而不暴露值，删除提示确认，除非您通过`--yes`。* 基于 Presidio 的跟踪编辑需要 HTTPS 用于非环回分析器端点并拒绝重定向，确保跟踪文本仅发送到配置的端点。编辑设置在启动时在本地验证，无需联系分析器。
* Bedrock Claude 评估器跟踪不再包含内部网关凭据或跟踪标头。网关路由的请求还遵循部署的 `ANTHROPIC_PROXY` 设置，而不会与代理配置发生冲突。
* 沙盒 GCS 挂载支持可选的 `gcs.location` 设置，以使用存储桶的区域端点而不是 Google 的全局端点，而现有挂载保持不变。在 GCP 代理规则中使用 `match_hosts` 时，请包含所选的区域主机 (`storage.<location>.rep.googleapis.com`)。
* PII 检测使用固定阈值而不是请求的 `score_threshold`，应用更严格的电话、邮政编码和日期规则，并更正或丢弃无效的检测偏移量，而不是返回 HTTP `500`。请求 `DATE_OF_BIRTH` 获取出生日期，因为 `DATE_TIME` 未返回任何匹配项。
* 计算大型输入的 E5 标记会使用较少的内存，尤其是对于 Unicode 较多的文本。代币数量和定价保持不变。* Python SDK 的 MCP 服务器包装器使用 `TypeError` 拒绝不支持的服务器类型，包括 FastMCP，而不是导致后续工具调用因“内部服务器错误”而失败。该错误将 FastMCP 用户引导至支持的跟踪配置。
* 入职电子邮件中的概述链接会打开最近运行的代理，而不是最后选择的代理。指定代理和普通家访的链接保留其现有行为。
* 网关使用情况和支出显示在跨组织和工作空间的单一视图中，并可按任何维度进行分组和过滤。单击一行将其添加为过滤器，并且现有的使用链接继续有效。
* Slack 警报以简单语言描述观察值、时间窗口和阈值或历史比较。公制单位和精度使百分比、成本和值之间的微小差异更加清晰。
* 尽管之前的验证模型已停用，但OpenAI Insights 的凭据验证在创建、保存或刷新类别时接受有效密钥。用于生成见解的模型保持不变。* 当需要填补其跟踪预算时，主板的首次扫描将其回溯窗口从 48 小时延长至长达 7 天。这可以防止只有旧迹线的项目上的电路板显示零问题，因为没有扫描迹线。
* 编码代理概述的未使用技能视图显示加载状态、特定超时消息以及使用验证或最新扫描失败时的重试控制，隐藏未验证的技能，验证重试使扫描保持不变。该视图检查确切的使用计数，以避免将很少使用的技能名称和目录别名标记为未使用，并且仅在支持这些检查的后端上可用，以避免旧安装上不受支持的分析请求。
* 在注释队列中编辑自定义视图时，会出现编译错误，但不会替换最后一个工作预览。在当前草稿成功编译之前，保存将保持禁用状态。
* 从轨迹条跳转到转弯即可到达选定的转弯，而不会从过时的滚动位置中断。在“细节”、“转弯”和“轨迹”之间切换仍会恢复保存的滚动位置。* 编码代理概述支持长达一年的时间范围，而不是默默地将选择缩短到 14 天，并且包括标准预设，例如“过去 30 天”。无效的自定义日期会在不关闭选择器的情况下显示说明。
* Python gRPC 依赖项链接到启用 FIPS 的 OpenSSL 系统，防止 FIPS 验证失败。
* `/v1/systemone`端点接受本机Anthropic消息作为`state`，包括思考、工具使用、工具结果和图像，无需转换为聊天完成。证据映射回原始消息位置，混合格式对话返回`422`错误，标识不匹配的块或字段。
* Slack Chat 使用与 Chat 相同的自带密钥权限。权利不再覆盖管理员配置的代码评估器超时。
* 您可以直接以 `state` 至 `/v1/systemone` 的形式提交 Harbor Agent 轨迹交换格式 (ATIF) 轨迹，包括工具观测结果。证据参考映射回原始轨迹步骤、场路径和字符偏移。* `/v1/systemone` 端点接受 OpenAI 响应项列表和请求正文作为 `state`，包括字符串输入和 OpenAI JavaScript 历史记录代理 SDK。证据指向原始输入字段，不受支持的消息格式会返回描述性 `422` 错误，而不是被默默丢弃。
* 当您切换线程并应用到下一条消息时，发送消息之前所做的模型选择将按线程保留。整页重新加载仍会恢复线程保存的模型。
* 代码评估器在创建或重命名评估器和规则时拒绝保留名称`comment`，以防止分数被误认为自由文本注释并从测试结果列中省略。具有保留名称的现有评估器和规则仍然可编辑，无需重命名。
* Raven-1 得分置信度遵循 TypeSafe 记录的公式，纠正相同概率分布的夸大置信度值。* 保存的模型配置字段忽略周围的空格，无需迁移，防止因模型名称、部署名称或端点中粘贴空格而导致请求失败，并且还会修剪新的和重命名的配置名称。要从现有配置名称中删除周围的空格，请显式重命名它。

**下载 Helm 图表：** [⟦T77⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.37/langsmith-0.19.0-rc.37.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T78⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.19.0-rc.7/langsmith-sandbox-0.19.0-rc.7.tgz)

**2026-12-17**

## langsmith-0.18.32

**LangSmith版本：** `0.18.2026121700`

* 使用 `sslnegotiation=direct` 的 PostgreSQL 连接支持需要 PostgreSQL ALPN 的 TLS 直通路由，同时保留 SNI 路由所需的主机名。证书验证和旧版 TLS 协商保持不变。
* 实例管理员可以通过 API 配置新组织的第一个组织管理服务密钥，而无需加入该组织，从而启用仅 API 设置。以这种方式创建的密钥将显示“实例管理员”作为其创建者。

**下载 Helm 图表：** [⟦T81⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.32/langsmith-0.18.32.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T82⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.25/langsmith-sandbox-0.18.25.tgz)

**2026-12-17**

## langsmith-0.19.0-rc.36

**LangSmith版本：** `0.19.10rc1`* 此版本打包了与 langsmith-0.19.0-rc.31 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.19.0-rc.31](#langsmith-0-19-0-rc-31)发行说明。
* `sandboxes.juicefs.existingSecretRevision` 设置允许您重新运行 JuiceFS 格式作业并滚动沙箱主机，而无需重命名 Secret。改变`sandboxes.juicefs.existingSecretName`的内容后设置或碰撞它。

**下载 Helm 图表：** [⟦T86⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.36/langsmith-0.19.0-rc.36.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T87⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.19.0-rc.6/langsmith-sandbox-0.19.0-rc.6.tgz)

**2026-12-17**

## langsmith-0.18.31

**LangSmith版本：** `0.18.2026121600`

* 此版本包含与 langsmith-0.18.30 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.30](#langsmith-0-18-30)发行说明。

**下载 Helm 图表：** [⟦T89⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.31/langsmith-0.18.31.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T90⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.24/langsmith-sandbox-0.18.24.tgz)

**2026-12-17**

## langsmith-0.19.0-rc.35

**LangSmith版本：** `0.19.10rc1`

* 此版本打包了与 langsmith-0.19.0-rc.31 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.19.0-rc.31](#langsmith-0-19-0-rc-31)发行说明。

**下载 Helm 图表：** [⟦T92⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.35/langsmith-0.19.0-rc.35.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T93⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.19.0-rc.5/langsmith-sandbox-0.19.0-rc.5.tgz)

**2026-12-16**

## langsmith-0.18.30

**LangSmith版本：** `0.18.2026121600`* 共同托管的见解和引擎线程的保留时间从 60 分钟增加到 240 分钟，防止引擎运行超过一小时而出现 `run deleted` 故障。 Insights 线程数据在 PostgreSQL 中保留的时间也更长，从而增加了存储使用量。
* 将鼠标悬停在 Playground 评估数据集选择器中截断的数据集分割名称上会显示其全名，使具有相同前缀的分割更容易区分。

**下载 Helm 图表：** [⟦T96⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.30/langsmith-0.18.30.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T97⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.24/langsmith-sandbox-0.18.24.tgz)

**2026-12-16**

## langsmith-0.17.83

**LangSmith版本：** `0.17.2026121600`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T99⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.83/langsmith-0.17.83.tgz)

**2026-12-15**

## langsmith-0.19.0-rc.34

**LangSmith 版本：** `0.19.10rc1`

* 此版本打包了与 langsmith-0.19.0-rc.31 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.19.0-rc.31](#langsmith-0-19-0-rc-31)发行说明。
* 图表的维护和支持脚本处理包含 `@` 的 ClickHouse 密码，而 URL 解析不会破坏密码。

**下载 Helm 图表：** [⟦T102⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.34/langsmith-0.19.0-rc.34.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T103⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.19.0-rc.5/langsmith-sandbox-0.19.0-rc.5.tgz)

**2026-12-15**

## langsmith-0.18.29**LangSmith 版本：** `0.18.2026121500`

* 自托管映像不再包含受 GHSA-xwxv-2q49-qr35、GHSA-fwxx-3x64-3p3m 和 GHSA-4cf7-xm37-g63h 影响的 JWT 依赖项。身份验证行为和配置保持不变。

**下载 Helm 图表：** [⟦T105⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.29/langsmith-0.18.29.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T106⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.23/langsmith-sandbox-0.18.23.tgz)

**2026-12-15**

## langsmith-0.17.82

**LangSmith 版本：** `0.17.2026121400`

* 此版本包含与 langsmith-0.17.81 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.81](#langsmith-0-17-81)发行说明。

**下载 Helm 图表：** [⟦T108⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.82/langsmith-0.17.82.tgz)

**2026-12-14**

## langsmith-0.18.28

**LangSmith 版本：** `0.18.2026121400`

* 向 `POST /api/v1/playground-settings/` 发送的带有空或不可解析 JSON 正文的请求将返回 422 验证错误，而不是 500 服务器错误。有效请求不受影响。
* 当 LiteLLM 流式传输没有消息角色的空回复时，自定义应用程序和 Polly 聊天中保存的线程会重新打开，不会出现 `MESSAGE_COERCION_FAILURE` 错误。
* 当沙箱节点内存不足时，内存不足处理将针对各个沙箱虚拟机，而不是终止节点上的所有沙箱。

**下载 Helm 图表：** [⟦T112⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.28/langsmith-0.18.28.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T113⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.22/langsmith-sandbox-0.18.22.tgz)

**2026-12-14**## langsmith-0.17.81

**LangSmith 版本：** `0.17.2026121400`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T115⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.81/langsmith-0.17.81.tgz)

**2026-12-14**

## langsmith-0.19.0-rc.33

**LangSmith 版本：** `0.19.10rc1`

* 此版本打包了与 langsmith-0.19.0-rc.31 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.19.0-rc.31](#langsmith-0-19-0-rc-31)发行说明。
* 安装或升级后，您可以通过稳定的OpenTelemetry服务名称来识别每个LangSmith组件。

**下载 Helm 图表：** [⟦T117⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.33/langsmith-0.19.0-rc.33.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T118⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.19.0-rc.5/langsmith-sandbox-0.19.0-rc.5.tgz)

**2026-12-14**

## langsmith-0.19.0-rc.32

**LangSmith 版本：** `0.19.10rc1`

* 此版本打包了与 langsmith-0.19.0-rc.31 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.19.0-rc.31](#langsmith-0-19-0-rc-31) 发行说明。
* 对于基本身份验证或 OAuth，将`config.authType` 设置为`mixed`，并在使用 OAuth 时提供`oauth.oauthClientSecret`。不再支持使用 PKCE (`oauth`) 的 OAuth，并且即使跳过验证，除`mixed` 之外任何使用 `config.authType` 的 OAuth 配置也无法呈现。
* 在升级之前迁移现有的 PKCE 版本。当版本的 ConfigMap 仍包含 `AUTH_TYPE=oauth` 时，升级将被阻止。**下载 Helm 图表：** [⟦T127⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.32/langsmith-0.19.0-rc.32.tgz)

**沙盒运行时间图表，针对单独集群中的沙盒：** [⟦T128⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.19.0-rc.5/langsmith-sandbox-0.19.0-rc.5.tgz)

**2026-12-14**

## langsmith-0.19.0-rc.31

**LangSmith版本：** `0.19.10rc1`

* 元数据数据库中断或重新启动后，摄取会自动重试失败的数据发布，从而使受影响的数据可用于压缩，而无需重新启动摄取 Pod。
* 打开线程会按跟踪开始顺序显示主对话消息，从而防止在调用共享初始消息或代理重写其历史记录时消息交叉交错。
* 反馈过滤线程和运行列表按匹配运行的开始时间而不是整体最新跟踪对结果进行排序，从而防止后面页面上丢失结果。升级期间正在进行的分页可能会重复或跳过结果一次。
* 按插入时间分页的过滤线程和跟踪列表不再返回丢失或重复的结果，包括应用跟踪或树过滤器时。
* 未分组的工作区范围指标汇总会自动刷新并回填历史数据，并具有与项目级指标不同的计划时段。* 当生成的 CLI 命令返回 404 错误时，CLI 将显示自托管服务器版本（如果可用），并建议该命令可能需要更新的服务器。
* 主页代理表将总成本 (7d) 显示为小数点后两位，将正分总额显示为 `<$0.01` 而不是零。跟踪项目的成本总和使用十进制算术，因此正好一美分的总计正确显示为 `$0.01`。
* 密文在模型历史记录中保留有效的 Gemini 思想签名，防止误报秘密检测破坏对话重放并导致提供程序 400 错误。相邻的消息文本和格式错误的签名仍会受到正常扫描。
* 启用 GitHub 技能同步后，编码代理概述会显示带有技能定义链接的未使用技能列表，根据选定的时间范围和过滤器（而不是排名结果）验证使用情况，并报告验证失败。存储库扫描覆盖范围可识别部分扫描并在**查看详细信息**下列出存储库名称和跳过原因。* 未配置允许来源的 OAuth 提供商可以返回令牌，恢复受影响的集成，例如 Notion 托管工具。清除允许的来源需要扩展访问权限并删除现有令牌，而设置第一个允许的来源会保留它们。
* 使用自动 OAuth 的旧版 MCP 服务器会自动接收缺少的允许来源，从而防止 OAuth 令牌发布期间出现 403 错误。
* 已弃用的 API 迁移提示阐明，除非请求子树使用，否则 v2 运行查询不包括子运行令牌和成本总计，并且在未指定开始时间时默认为最后一天。它还解释了分页的 Python 结果需要 `async for` 来检索所有页面。
* ARM64 安装可以在数据库压缩后释放未使用的内存。
* 聊天会在建议回复按钮上方显示问题，并在按钮消失后的较早回合中保持其可见，因此答案选择和回复会保留其上下文。
* 如果沙​​箱回调密钥与`LANGSMITH_SIGNING_JWKS`中的密钥共享密钥ID，则启动失败。在升级之前为回调和登录签名密钥配置不同的密钥 ID。
* 警报预览大小图表桶以匹配您指定的警报窗口。* Ask Engine 可以从问题证据中删除痕迹，并根据您的指示重新运行修复，还可以选择在修复完成时打开拉取请求。聊天和 Slack 中的代理概述链接为具有写入权限的用户打开概述设置。
* Python SDK 使用修补的 JSON 序列化库来解决已公开的安全漏洞。
* 使用 `direction=backward` 列出注释队列项并且没有游标会返回最后一页而不是 400 错误，因此您无需分页整个列表即可到达队列末尾。
* LangSmith 使用修补的 JSON 处理后端来解决公开的 `orjson` 漏洞，同时保留 API 响应格式。原始的 `orjson` 包仍然作为传递依赖项安装。
* 加密密钥 API 响应包括每个密钥允许的主机及其密钥和值。
* 当您使用重命名的标志时，CLI 会发出警告，并识别其替换，同时继续接受旧标志。在使用 v2 API 的部署中，当既未提供 `--project` 也未提供 `--project-id` 时，`examples create --from-run` 还会发出警告，帮助您避免已弃用的 v1 运行读取。* Polly 聊天从记录和“工作”计数中省略了失败的工具调用。失败的调用不再将工具组标记为失败，而同一组中已完成的调用仍然可见。
* 当请求超过 272,000 个输入令牌时，成本计算将 OpenAI 的长上下文速率应用于受影响的模型，从而防止低估成本。已摄取运行的成本保持不变。
* 您可以使用 Ask Engine 从 Web 面板或 Slack 应用问题的建议提示或上下文修复，而无需打开问题页面。它拒绝已应用、已替换或将覆盖较新更改的修复。
* 代理服务器使用经过修补的 JSON 序列化库来解决关键安全漏洞。
* Python SDK 使用 Pydantic 2.7 和 2.8 成功导入，包括导入 LangChain 可运行对象时，而不引发 `NameError: name 'FeedbackConfigSchema' is not defined`。
* 添加工作区成员需要在提交前选择工作区角色，防止出现无效 UUID 错误。当角色缺失时，禁用的**添加成员**按钮会解释悬停或键盘焦点时要执行的操作。* LangSmith 聊天显示单个进度指示器，隐藏内部推理和原始工具详细信息，并在已完成的答案下方显示图表。默认情况下，回复较短，操作方法请求会触发导航或页面更新，并在保存、共享、删除或离开正在进行的表单之前进行确认。
* 身份验证会拒绝提供伪造声明或绕过令牌过期检查的特制 JWT。它仅接受紧凑型 JWT (`header.payload.signature`)，合法令牌不受影响。
* 当在另一个浏览器选项卡中删除登录会话时，受影响的选项卡将返回登录页面，而不是显示重复的 401/403 错误。身份验证失败后的清理会保留可以识别为属于不同用户的存储会话。
* Vertex AI 模型定价正确更新，包括 Claude 合作伙伴模型的定价。
* 生成的 LangSmith CLI 命令始终使用 `get`，而 `retrieve` 保留别名以与现有脚本兼容。 CLI 帮助、示例和错误使用规范名称和支持的选项引用有效命令。* 虚拟机恢复后，沙盒函数调用不再遇到间歇性 502 错误。重新部署受影响的开发功能以重建其模板并应用修复。
* 您可以使用 `langsmith model-prices` CLI 命令以及 Go、Python、TypeScript 和 Java SDK 列出、创建、检索、更新和删除组织级模型价格。 MCP 客户端还可以使用这些操作来管理跨工作区或保存的模型配置应用的自定义每个代币价格。
* 分页 CLI 列表命令保留 `null` 输出和交互式资源管理器中的 API `null` 值，包括在第一页之后加载的行，而不是用零、空字符串或零值时间戳替换它们。
* 通过 MCP 连接的代理可以使用只读的 `list_skills` 和 `get_skill` 工具发现和检索捆绑的 LangSmith 技能和支持内容，而无需在本地安装技能。自托管安装提供与其 LangSmith 版本捆绑在一起的技能版本。* SystemOne 请求仅限于 10 个问题和每个选择或有序分数问题 16 个选项，并且在 JSON 解析之前拒绝大于 40 MiB 的请求正文。 OpenRouter 模型提要广告 500 万个轨迹输入令牌，但准入是基于字节的，并且推理上下文大小保持不变。
* 当缺少 LangSmith 技能时，LangSmith CLI 会提示在 Claude Code、Codex 或 Cursor 下运行的用户运行 `langsmith setup`。每个客服人员每天最多出现一次提示，作为 `stderr` 提示或 JSON 模式的结构化通知。
* JavaScript SDK 在创建反馈时发送通过`feedbackConfig`提供的配置。无效的反馈配置不再导致批次中的关联跟踪或其他反馈被丢弃。
* JavaScript SDK 在发送或排队之前拒绝与明确提供的连续或分类反馈配置不匹配的反馈分数。连续边界是包容性的，布尔分数匹配数字类别`0`和`1`，分数或配置仍然可以省略。* 沙箱放置会降低使用 4 GiB 或更多交换空间的主机的优先级，以减少缓慢的沙箱创建，同时保持它们可用作后备。升级前应用数据库迁移，回滚时保留新列，并设置`SANDBOX_PLACEMENT_SWAP_PRESSURE_BYTES`调整阈值或使用`0`禁用交换检查。
* 您可以通过 CLI 以及 Go、Python、TypeScript 和 Java SDK 创建、查看、更新和删除用户组并管理其成员、访问策略和工作区访问。 MCP 操作目录中还提供用户组操作。
* 您可以使用 Terraform 创建和导入具有可选身份提供程序映射的组织范围用户组、授予工作区角色以及将基于属性的访问控制 (ABAC) 策略附加到组。可以在不影响策略附件的情况下更新工作空间角色，同时组成员身份仍然在 Terraform 外部进行管理。
* 自托管安装上的请求日志会屏蔽除小型允许列表上的标头值之外的所有标头值，从而防止自定义凭据标头以明文形式出现。* Trace-runs API 支持通过 `page_size` (`1`–`100`) 和 `cursor` 进行可选的游标分页，返回 `next_cursor`，而没有分页参数的请求仍然返回整个跟踪。更新依赖以前的 SDK `traces.list_runs` 响应类型来处理自动分页光标页面的调用者。
* 线程详细信息中的运行搜索在等待搜索时间范围时显示加载指示器，而不是过早显示“未找到所选过滤器的运行”。
* Gemini 工具调用使用包含冒号的键保留参数。失败的工具调用不会产生任何可运行的结果，会重试一次，然后使用配置的后备或报告错误，而不是默默地结束回合。
* 在 **评估器**、**自动化** 和 **警报** 之间切换会保留选定的代理，而不是重置为 **所有代理**，并且旧版评估器项目链接会在记住的代理下打开。当没有警报匹配时，按代理环境过滤的警报会显示不匹配消息。* 在搜索模式工具包中，`search_tools` 和 `get_tool` 查找被排除在使用记录、审核日志、事件和跟踪中的工具调用之外，MCP 指标将它们单独分类，从而减少 `mcp_method=tools_call` 计数。实际的工具调用仍记录在工具名称下，没有工具名称的调用将被标记为失败。
* MCP 客户端可以列出、读取、创建和更新自定义仪表板，包括布局、图表和 Markdown 文本块。图表和文本块也可以在明确确认的情况下删除。
* **设置**中的使用图表工具提示滚动而不关闭对话框并保持在其可见范围内。按 Esc 键会关闭固定的工具提示，而不关闭 **设置**。
* 当没有关联用户的 API 密钥请求另一个用户的 OAuth 令牌时，旧版 OAuth 身份验证端点会返回 403，从而防止未经授权的令牌检索、刷新或登录。
* 以错误为中心的跟踪扫描会使用包含失败子运行的跟踪来填充未使用的采样槽，即使根运行成功也是如此。根运行失败的跟踪保留优先级。* Redis集群连接在节点更换或故障转移后恢复更可靠，减少因连接关闭和集群发现错误而导致的失败请求。默认情况下，集群连接尝试在 5 秒后超时，可通过`REDIS_CLUSTER_SOCKET_CONNECT_TIMEOUT_SEC` 配置超时时间。
* 打开指向空或丢失跟踪的链接会显示“未找到跟踪”，而不是空的“无输入/无输出”视图。处于轮询模式的链接继续等待跟踪数据。
* 托管工具服务器和套件连接 API 响应包括每个服务器的只读 `connection.slug`，允许客户端识别哪些服务器共享代理身份验证登录。
* 从舰队聊天运行的共享代理使用呼叫者的姓名和电子邮件，而不是创建者保存的身份，包括在批准后恢复时。
* Slack 聊天读取转发和链接的消息，不会将引用的内容误认为您的请求，并且在配置沙箱时可以打开附加的文件和图像。包含文件上传的直接消息会收到回复。* 独立的 SQL Explore 游乐场及其导航条目不再可用，并且现有的 Explore 链接不再打开游乐场。通过 API、CLI 和 MCP 的 SQL 访问仍然可用，工作区访问控制没有变化。
* 仅当安装同时授予提及阅读和用户电子邮件权限时，Slack Chat 才会标记为就绪。如果缺少任一权限，通知仍然可用，并且 LangSmith 会提示您添加聊天所需的权限。
* 在使用组织范围的 LangSmith API 密钥进行身份验证的自托管部署中，代理服务器启动时不会出现 Pod 崩溃循环。
* Ask Engine 可以调查聊天面板或 Slack 中的故障跟踪，识别类似的故障，提出原因和修复建议，并显示带有 14 天故障图表的链接示例运行。确认后，它可以创建引擎问题或将跟踪添加到匹配的未解决问题。
* 当 Redis 速度缓慢或不可用时，自动化规则不太可能遇到延迟执行。 Redis 排队延迟不再导致数据库事务超时并中断其他规则的调度。* 配置的编辑会话使用经过身份验证、与 Presidio 兼容的分析器以及可配置实体和替换占位符来编辑运行输入、输出和错误中的个人数据。分析器失败会触发重试，而不会写入未编辑的运行，而元数据、事件、附件和原始 blob 对象保持不变。
* JWT 身份验证使用解决安全漏洞的库。
* 后台处理尝试超时或失去其工作线程计数，从而达到重试限制，从而防止在该限制之外重复处理。超时的尝试会立即重试，而不是等待空闲消息恢复。
* 启用基于检查点的耗尽恢复和 LangGraph 1.3.2 或更高版本时，长时间运行的子图会在副本关闭和恢复期间在其自己的步骤边界处暂停，而无需重新运行已完成的子图步骤，尽管子图调用之前的代码再次运行。在捕获子图调用周围异常的节点代码中重新引发`GraphDrained`。* 在发送或排队反馈之前，Python SDK 会根据显式提供的连续界限或分类值验证反馈分数。等于界限的分数仍然有效，并且省略分数或没有配置的反馈的行为与以前一样。

**下载 Helm 图表：** [⟦T168⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.31/langsmith-0.19.0-rc.31.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T169⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.19.0-rc.5/langsmith-sandbox-0.19.0-rc.5.tgz)

**2026-12-13**

## langsmith-0.18.27

**LangSmith版本：** `0.18.2026121300`

* 线程运行搜索在等待搜索时间范围时显示加载指示器，而不是过早显示“未找到所选过滤器的运行”。

**下载 Helm 图表：** [⟦T171⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.27/langsmith-0.18.27.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T172⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.21/langsmith-sandbox-0.18.21.tgz)

**2026-12-13**

## langsmith-0.17.80

**LangSmith 版本：** `0.17.2026121300`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T174⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.80/langsmith-0.17.80.tgz)

**2026-12-12**

## langsmith-0.17.79

**LangSmith 版本：** `0.17.2026121200`

* 聊天无需来自 OpenAI 兼容代理（例如 LiteLLM）的角色即可处理流式回复，而不会出现消息强制错误。

**下载 Helm 图表：** [⟦T176⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.79/langsmith-0.17.79.tgz)

**2026-12-11**

## langsmith-0.18.26

**LangSmith版本：** `0.18.2026121100`* 在开始运行和恢复运行时，从队列聊天运行的共享代理都会收到呼叫者的姓名和电子邮件，而不是代理创建者的身份。

**下载 Helm 图表：** [⟦T178⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.26/langsmith-0.18.26.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T179⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.20/langsmith-sandbox-0.18.20.tgz)

**2026-12-11**

## langsmith-0.17.78

**LangSmith 版本：** `0.17.2026121100`

* LangSmith 仅接受紧凑序列化 JWT 进行身份验证，并拒绝 JSON 序列化令牌，从而解决了底层 JWT 库中的声明注入问题。
* LangSmith 服务使用修补后的meteorjson 库进行JSON 解析和响应，而无需更改API 传输格式。

**下载 Helm 图表：** [⟦T181⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.78/langsmith-0.17.78.tgz)

**2026-12-10**

## langsmith-0.18.25

**LangSmith版本：** `0.18.2026121000`* 运行规则在摄取和存储压缩期间保留反馈时间戳，以便它们在这些操作之后不会错过反馈。
* S3、GCS 和 Azure Blob 的沙箱挂载通过挂载表单、API 和 SDK 支持可选的 `refresh_interval_seconds` 设置。这些挂载的默认刷新间隔仍为 5 分钟，Git 挂载的默认刷新间隔为 30 秒。
* 身份验证拒绝非紧凑形式 (`header.payload.signature`) 的 JWT，从而消除了一个漏洞，该漏洞可能允许签名令牌的持有者即使在令牌过期后也可以伪造身份声明。

**下载 Helm 图表：** [⟦T185⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.25/langsmith-0.18.25.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T186⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.19/langsmith-sandbox-0.18.19.tgz)

**2026-12-10**

## langsmith-0.17.77

**LangSmith版本：** `0.17.2026121000`

* 将 `refresh_interval_seconds` 设置在沙箱桶安装座上，以便更快地获取外部更改。最短为 1 秒，默认为 5 分钟。较短的间隔会增加存储桶 `LIST` 请求。

**下载 Helm 图表：** [⟦T190⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.77/langsmith-0.17.77.tgz)

**2026-12-10**

## langsmith-0.19.0-rc.30

**LangSmith版本：** `0.19.9rc1`* 此版本打包了与 langsmith-0.19.0-rc.28 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.19.0-rc.28](#langsmith-0-19-0-rc-28)发行说明。
* `hostBackend.topology` 现在默认为 `unified`。启用后，主机后端 API 在后端 Pod 中运行，并保留其服务和公共 `/api-host` 路径。升级之前，将主机后端 pod 和 ServiceAccount 覆盖移动到匹配的 `backend.deployment` 和 `backend.serviceAccount` 设置。该图表向后端 ServiceAccount 授予主机后端权限。删除任何 `hostBackend.rbac.create: false` 覆盖，并更新自定义 RBAC 绑定以使用该 ServiceAccount。使用带有 `backend.serviceAccount.automountServiceAccountToken: true` 的非默认后端 ServiceAccount 以及版本 0.19.8 或更高版本的后端映像。删除任何绕过标准 `entrypoint.sh` 启动脚本的 `backend.deployment.command` 覆盖。要保留单独的主机后端 Pod 及其设置，请在升级之前设置 `hostBackend.topology: cluster`。

**下载 Helm 图表：** [⟦T202⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.30/langsmith-0.19.0-rc.30.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T203⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.19.0-rc.4/langsmith-sandbox-0.19.0-rc.4.tgz)

**2026-12-10**

## langsmith-0.19.0-rc.29

**LangSmith 版本：** `0.19.9rc1`* 此版本打包了与 langsmith-0.19.0-rc.28 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.19.0-rc.28](#langsmith-0-19-0-rc-28)发行说明。
* 将 `agentGateway.topology` 设置为 `unified`（默认值）时，启用的网关在 `platform-backend` 的 `/gateway` 运行。将 `agentGateway.topology` 设置为 `cluster` 以保留具有独立缩放功能的单独 `agent-gateway` Pod。

**下载 Helm 图表：** [⟦T212⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.29/langsmith-0.19.0-rc.29.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T213⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.19.0-rc.4/langsmith-sandbox-0.19.0-rc.4.tgz)

**2026-12-10**

## langsmith-0.19.0-rc.28

**LangSmith版本：** `0.19.9rc1`* ARM64 安装在压缩后释放多余的内存。
* 运行规则在摄取或压缩移动数据后继续发现反馈。反馈保留其原始修改时间，因此在正确的轮询窗口中仍然可以发现它。
* 具有标准 MCP 提示的连接工具保留其提供程序和 OAuth 连接元数据，因此 Slack 读取工具等工具会显示在正确的提供程序下，而不是“内置工具”下。
* 大型项目的压缩运行速度更快，并且因数据库查找缓慢而导致的“未找到段”故障更少。
* 对用户定义的使用限制的更改会立即针对强制执行和通知阈值生效，而不是最多需要两分钟。提高限制不再使请求被先前的限制阻止。
* 计划扫描使用更精确的回溯窗口来减少扫描开始较晚时的重复跟踪处理，并防止连续扫描之间丢失跟踪。
* 当更新的跟踪在选定的时间窗口之后到达时，按到达时间过滤的线程列表不再在分页期间跳过线程。* 代理服务器运行可以在运行的跟踪配置中使用 `project_names` 将其跟踪复制到最多 10 个附加 LangSmith 项目。每个项目都存储一个完整副本，因此跨项目聚合的使用总量会计算每个副本运行一次。
* 您可以通过API创建、查看、更新、删除工作区审批规则，并查询操作的生效规则。对于同一操作，工作区规则优先于组织规则，并且审批者组必须在工作区中拥有角色。
* Ask Engine 可以读取并引用代理的代理概述，并根据自然语言请求进行更新。更新需要问题更新权限并拒绝冲突的编辑以避免覆盖新的更改。
* 当上游服务器发送无效状态时，对工作区 MCP 服务器的请求将返回 HTTP 502，而不是中继状态或意外失败。调用跟踪还记录这些失败的 HTTP 502。
* 编码代理资源管理器中的拆分图表显示每个条形图自己的顶部分段值，因此当条形图的值落在图表范围内的前五名之外时，不再完全显示为“其他/未知”。图表还支持按用户组拆分。* 即使您的组织或项目达到其每月引擎支出限额，您也可以完成免费的引擎目标设置面试，包括通过 Slack。计费扫描和立即运行操作仍然受到支出限制。
* 手动 OAuth 连接强制执行可配置的允许服务器来源，防止 MCP 和 OpenAPI 工具将存储的令牌发送到未经批准的服务器。现有附加连接继承其当前的服务器源，扩展允许的源会清除存储的用户同意连接的令牌，并需要重新授权。
* 如果代理不在新渠道中，则切换 Slack 通知渠道会清除所选代理及其消息，而不是显示原始成员 ID。两个渠道中可用的代理均保持选中状态。
* `keep_latest` 线程修剪和线程 TTL 不再在具有 DeltaChannel 的线程（例如深度代理线程）上留下不必要的检查点。修剪仅保留读取最新状态所需的检查点。* 启用的编码代理每天都会自动重新扫描，计划的扫描会在重复出现短暂故障后退出，并在凭据被拒绝时暂停。成功运行手动同步以恢复暂停的计划。
* 编码代理概述显示已发现的存储库技能以及观察到的使用情况，包括未使用的技能和前 100 名之外的技能，以及其存储库文件的链接。具有所需权限的用户可以启用或禁用技能同步并触发同步，并提供有关限制、缺少访问和同步失败的状态消息。
* 对于运营商管理的部署，请使用 `config.deployment.podIdentityEnabled: true` 启用每个部署服务帐户和 pod 令牌身份验证。此设置默认为`false`。启用 Pod 身份后，图表会拒绝发布命名空​​间之外的 `config.deployment.namespaces` 条目。要启用 Pod 身份，还需启用 `config.deployment.extraManifestsEnabled` 并设置 `config.hostname`。在 `config.signingJwks` 中的密钥 0 之后添加 RSA 密钥，或者，如果您管理自己的 Secret，则在其签名密钥集中添加 RSA 密钥。如果`platformBackend.rbac.create`是`false`，请自行授予pod-token验证访问权限。

**下载 Helm 图表：** [⟦T225⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.28/langsmith-0.19.0-rc.28.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T226⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.19.0-rc.4/langsmith-sandbox-0.19.0-rc.4.tgz)

**2026-12-10**

## langsmith-0.19.0-rc.27**LangSmith版本：** `0.19.8rc1`

* 此版本打包了与 langsmith-0.19.0-rc.26 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.19.0-rc.26](#langsmith-0-19-0-rc-26)发行说明。
* 当您对摄取队列、侦听器和队列使用队列指标自动缩放时，KEDA 可靠地保留您配置的回退行为。

**下载 Helm 图表：** [⟦T228⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.27/langsmith-0.19.0-rc.27.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T229⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.19.0-rc.3/langsmith-sandbox-0.19.0-rc.3.tgz)

**2026-12-10**

## langsmith-0.17.76

**LangSmith版本：** `0.17.2026120801`

* 此版本包含与 langsmith-0.17.75 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.17.75](#langsmith-0-17-75)发行说明。
* 自动缩放回退适用于 KEDA 2.17，具有所有五个队列、摄取队列和侦听器 `metrics-api` 触发器的显式 `AverageValue` 目标。

**下载 Helm 图表：** [⟦T233⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.76/langsmith-0.17.76.tgz)

**2026-12-10**

## langsmith-0.18.24

**LangSmith版本：** `0.18.2026120900`

* 此版本包含与 langsmith-0.18.23 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.23](#langsmith-0-18-23)发行说明。
* 自动缩放回退在 KEDA 2.17 上仍然可用，并为所有五个队列、摄取队列和侦听器 `metrics-api` 触发器提供显式 `AverageValue` 目标。**下载 Helm 图表：** [⟦T237⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.24/langsmith-0.18.24.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T238⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.18/langsmith-sandbox-0.18.18.tgz)

**2026-12-10**

## langsmith-0.19.0-rc.26

**LangSmith 版本：** `0.19.8rc1`

* **重大更改：使用 PKCE 的 OAuth。** LangSmith 在 `AUTH_TYPE=oauth` 时无法启动验证。升级前，在您当前的图表版本上安装[migrate to OAuth with a client secret](/langsmith/self-host-sso#migrate-from-pkce-to-client-secret)并确认用户可以登录。然后单独升级LangSmith。
* 当跟踪到达所选窗口之后时，按插入时间过滤的线程列表不再在分页期间跳过线程。
* 大型项目的存储压缩延迟更短，并且导致的“未找到段”故障更少。
* 跟踪查询支持平面、基于游标的分页，以运行 ID 升序返回运行，并具有可配置的页面大小。调用者可以将跟踪的运行作为单个列表进行分页，而不是导航其树结构。
* 成本数据默认使用更高的精度，防止当会话总成本达到 100 万美元或更多时重复压缩失败。显式设置 `WRITE_HIGH_PRECISION_COSTS=false` 的部署保留旧精度。* 决策模型评估器运行的 **输出** 列显示问答对而不是模型版本。这仅适用于升级后摄取的运行，并且现有预览保持不变。
* 使用 `NOT total_cost:*` 过滤运行会返回缺少总成本的运行，而不忽略匹配的运行。
* 按开始时间排序的过滤轨迹列表使用每个轨迹的最新匹配运行，防止轨迹在后面的页面上被跳过。升级过程中已经进行的分页可能会跳过或重复结果一次。
* 沙箱目标回调可以拒绝具有自定义 `4xx` 状态、响应标头以及文本或二进制正文（而不是通用 `502`）的出站请求。被拒绝的请求永远不会到达目的地，并且拒绝决策不会被缓存。
* 加载或保存检查点时取消的运行保留其原始取消原因，因此故意中断不会记录为超时失败。实际超时仍然算作失败。
* OpenTelemetry 跟踪捕获`gen_ai.system_instructions` 作为跨集成的运行输入中的主要系统消息，从而保留系统指令。* 数据库配置重试后，代理部署不再因 PostgreSQL 密码身份验证失败而陷入失败状态。
* 当运行状况快照中存在错误计数数据时，实例运行状况 API 会报告摄取服务器错误率。
* 来自 Playground 和评估者的 Databricks 推理请求在 Databricks 使用日志中识别 LangSmith，同时保留现有 SDK 和自定义 `User-Agent` 值。
* 自托管使用情况导出包括每小时峰值沙箱并发数和每分钟峰值，不包括不到三小时前结束的时间。导出清单使用格式版本 `2` 并包含一个安装 ID 以区分多个安装的使用情况。
* 由于服务器错误或调用内置 API 时断开连接而导致的运行失败被归类为内部错误，而不是用户代码错误。多进程执行使用与单进程执行相同的故障分类。
* 反馈详细信息直接在运行和线程的打包反馈列表中单击的芯片下方打开，而不是在整个列表下方。* 在统一体验中，部署模板会打开 Studio 聊天，显示构建和部署进度，并等待代理可用。聊天加载时间超过三秒会显示“正在启动”屏幕。
* 保存的模型配置使用单个 Azure 提供程序进行 Azure OpenAI 和 Azure AI Foundry 部署。 **Provider API** 选择器中的新 **Messages** 选项支持需要通过网关使用 Anthropic Messages API 的 Foundry 部署，包括统一请求和后备请求，但在 Playground 和评估器编辑器中不可用。
* 一旦最终答案准备好，Polly 就会隐藏中间旁白，同时保持工具调用历史记录可扩展。当 Polly 工作时，实时思维和工具活动仍然可见。
* 链接到安装的续订令牌如果在不同的帐户中运行，则会被拒绝，并且受影响的凭据被标记为 `authorization_required`。如果帐户查找失败，令牌仍会保存。* 当 Copilot 导出所有者/存储库 slug 时，VS Code Copilot 跟踪会保留存储库元数据，将符合条件的会话恢复到存储库级视图和拉取请求归因。代理版本和工具名称元数据的填充也更加一致。
* 工具包列表包括速度较慢的源，当缓存为空时，需要 3 到 10 秒才能响应。
* 在没有日志接收器的情况下直接读取 Pod 日志时，部署日志查看器会显示多进程运行生命周期日志。按日志级别过滤时，来自 Go 和 JavaScript 记录器的警告日志也会正确显示。
* 删除活动运行、其线程或其启用了线程删除的助手会停止运行并回滚其保存的状态。删除活动运行还会释放线程并开始其下一个排队运行，而无需等待定期清理。
* 编辑更改警报的名称、阈值、乘数、运算符或操作，或缩短其班次，不再在触发之前重新启动历史记录等待。仅当编辑更改正在评估的数据或延长班次时，等待才会重新开始。* 每用户速率限制覆盖确定哪些模型提供者调用计入其限制，而不是继承默认范围。覆盖范围之外的调用将计入用户的其他适用限制，而不是绕过这两个限制。
* 当请求连接所有者已授予的权限时，通过托管应用程序进行的 Slack 重新连接不再失败，并显示“请求的范围必须是 allowed_scopes 的唯一成员”。仅由其他所有者授予的权限仍然不允许。
* 代理部署支持另一个 LangSmith 安装中的沙箱和浏览器，并具有可选的 `LANGSMITH_SANDBOX_API_KEY` 和 `LANGSMITH_SANDBOX_WORKSPACE_ID` 覆盖。将 `LANGSMITH_SANDBOX_ENDPOINT` 设置为其他安装，对于沙箱，请从该安装提供显式 `snapshot_id`。
* 多进程调度发出运行开始、结果、计时和失败日志，包括错误回溯。日志条目标识它们是来自平台还是应用程序代码。
* 部署日志的 OpenTelemetry 摄取每个组织每秒接受 10 个请求，从 1 个增加到突发容量从 10 个请求增加到 100 个请求。这可以减少大容量摄取期间的速率限制错误和丢弃的日志。* 聊天模型请求可以使用 LangSmith API 密钥或用户承载令牌通过 LLM 网关进行身份验证，而不需要服务密钥。当支持所有聊天模型时，提示和模型链也会通过网关路由，而使用不记名令牌的Anthropic请求仍然是直接的。
* 即使消息检索超时或超出读取限制，自动跟踪分析也会检查大量跟踪。当只有部分跟踪可用时，最终答案检查避免将中间消息视为最终响应。
* 对于具有自定义身份验证的部署，取消连接需要 `threads.update` 权限，如果被拒绝，则在流式传输或创建运行之前返回 HTTP `403`。使用 `delete_threads=true` 删除助手需要 `threads.delete` 权限，并且仅取消运行并删除调用者有权删除的线程。
* 只读内置工具公开标准 MCP `readOnlyHint` 注释，允许客户将它们与可以进行更改的工具区分开来。知识板可以使用工具网关源中的这些工具从 Linear 和 Google Drive 等集成中读取数据。* 删除正在运行的运行或使用 `action=rollback` 取消它会保留该运行之前的线程错误，而不是清除它或用废弃运行中的错误替换它。
* 自托管**实例**页面显示摄取工作线程利用率、重试和存档摄取任务的计数，以及从 API 接收到存储写入确认的端到端摄取延迟百分位数，仅写入 ClickHouse 的安装除外。存档任务已用尽所有重试，并且不会存储其运行，而 API 摄取请求、错误和延迟图表包括 OpenTelemetry 跟踪摄取，因此仅 OpenTelemetry 安装不再显示空 API 图表。
* 测试高级 Python 评估器会在评估器报告超时时显示其时间限制，并在沙箱命令在返回结果之前过期时显示明显的超时消息。超时执行不变。
* 沙箱创建通过在后台而不是在创建请求中准备所需的工具映像来避免主机升级期间的失败。启用就绪探测后，主机将保持未就绪状态，直到映像可用。* Slack 中的预定 LangSmith 聊天更新可以将答案直接发布到频道而不是原始线程。现有计划继续在其原始线程中回复，其中进度更新和停止通知也保留。
* 模型定价 API 支持创建和列出与特定模型配置相关的价格，尽管这些价格尚未影响成本计算。列出这些价格需要 `model_config_id` 过滤器，创建或删除它们需要编辑关联配置的权限。
* 扫描期间的模型调用有 300 秒的每次尝试超时和 950 秒的总体截止时间（包括重试）。停滞的调用会触发可用的回退或失败，而不是长时间阻止扫描。
* 托管工具连接可防止用户的 OAuth 令牌通过工作区成员创建的连接（模拟 LangSmith 托管连接）暴露。冲突的连接会返回 HTTP `409`，并附有工作区管理员删除它们的说明。
* LangSmith 聊天消息在包含表情符号的页面上工作，不会因 HTTP `422` 和“请求正文中的无效 JSON”而失败，从而允许运行出现在线程中。* 自托管安装上的托管深度代理可成功验证并完成连接、凭据、浏览器和沙箱请求。 CLI 登录、仪表板查找和`mda dev` 跟踪项目查找也适用于自托管 API 端点。
* 沙箱创建和编辑表单在代理规则或回调不完整时显示内联错误并阻止提交，而不是默默地删除它们。完全空白的规则、回调和标题行仍然被忽略。
* 套件中的工具搜索仅使用查询的前 1 KiB 进行排名，返回结果而不是较长查询的错误。搜索排名还考虑请求取消，以减少呼叫者断开连接后不必要的资源使用。
* 工具包（包括 Terraform 管理的工具包）可以链接 MCP 服务器中的所有工具，无需维护单独的工具列表，每个链接服务器最多可排除 100 个工具。工具包编辑器允许您一次链接所有工具，并取消选中单个工具以排除它们。* 即使折叠的目标包含多个问题，**引擎目标**页面也会显示热门建议。指标图表在短暂查询错误期间保留上次加载的数据，而不是显示需要重试的错误。
* 组织范围的页面会记住您最后选择的 **所有工作区** 或每个页面单独的当前工作区。在您做出选择之前，每个页面都会显示当前工作区。
* **运行**表日期选择器和监控仪表板根据您的本地日历提供**今天**、**本周**和**本月**预设。
* BYOC 前端可以使用 OAuth 来登录用户，仅 API 令牌的范围仅限于数据平面的组织，并且刷新令牌的有效期为 7 天。
* 具有格式错误或不明确主体（包括重复的工具调用密钥）的 MCP 请求在策略评估或转发到服务器之前接收 HTTP `400`。当服务器以不同方式解释正文时，这可以防止请求绕过策略。* 使用内联机密创建连接会强制对凭证所有者进行授权，从而防止调用者为他们无权管理的所有者创建机密。对于非服务调用者，将内联机密附加到现有内部连接的尝试也会被拒绝。
* 代理列表 API 接受 `has_deployment=true|false`，根据代理是否在您可以访问的环境中进行部署来过滤代理。队列绑定不算作此过滤器的部署。
* 编码代理成本图表默认按 Git 用户和模型分组，避免使用共享服务密钥跟踪的代理出现空图表。用户分组仍然可用，并且保存的链接保留其明确选择的分组。
* 助手可以通过 `metadata.a2a.a2ui_versions` 选择加入 A2UI `v1.0`，从而实现通过 A2A 的双向函数调用，同时保留 `v0.9` 兼容性。现有助手默认继续使用`v0.9`。
* 使用 Google Cloud IAM 身份验证的 Redis 连接可在 Memorystore 故障转移或节点更换后恢复，无需重新启动 Pod。* 当工具名称或其他文本字段包含空字节时，托管工具使用情况分析不再丢失批量事件。仍在排队等待重试的受影响事件将在下次尝试时保存。
* Python SDK 导入（包括包装器导入）和异步评估目标检查不再发出意外的弃用警告，包括在 Python 3.14 上。将弃用警告视为错误的应用程序可以成功导入 SDK。
* 沙箱存储默认延迟删除压缩对象一小时，防止压缩过程中克隆快照时丢失对象和输入/输出错误。显式 `JFS_COMPACT_DELETE_DELAY` 设置保持不变。
* 沙箱重新启动不再因关闭超时后陈旧安装而导致只读文件系统错误而失败。清理还可以防止沙箱和附加卷数据通过剩余安装被删除。* 以 CSV 形式下载已完成的注释队列运行除了队列读取访问权限外还需要 `annotation-queues:export` 权限，并且现有角色和访问策略会自动接收新权限以保留访问权限。如果您通过 Terraform 或 API 管理角色或访问策略，请将此权限添加到这些定义中，以避免在后续更新时删除 CSV 导出访问权限。
* 沙箱委托密钥查找适用于自托管安装，即使在自定义基本路径下提供 LangSmith ，也允许委托请求成功验证。
* 面向需要 SSO 并具有直接指向组织的 SSO 登录页面的已配置登录 slug 链接的 SAML 组织的邀请电子邮件。新受邀者可以通过 SAML 登录以接受邀请，而不是在标准邀请页面上陷入死胡同。
* 沙盒存储桶安装支持每次安装 `refresh_interval_seconds` 设置，以便更快地在 S3、GCS 和 Azure Blob 存储中获取外部更改。最小值为 1 秒，默认为 5 分钟，较短的时间间隔会增加存储桶 `LIST` 请求。* **代理服务器** 选择器将具有就绪、非预览部署和活动修订版的代理标记为“已部署”，而未部署的代理仍然可选。 `GET /v2/deployments` 支持按预览状态和最多 100 个跟踪会话 ID 进行过滤。
* 管理员可以在 UI 中设置、延长或清除 ABAC 访问策略的可选结束时间。策略视图将过期策略识别为不再授予或拒绝访问，并且 CSV 导出包括策略结束时间。
* 具有`deployments:create`的非管理员调用者只能通过`POST /v1/agent-auth/principals`解析自己的LangSmith身份，并尝试解析其他身份返回`403 Forbidden`。具有集成管理权限、经过验证的 OIDC 解析以及绑定到实时部署的运行时密钥的调用者将保留其现有访问权限。
* 新的或更改的模型配置 URL 需要显式的 `http://` 或 `https://` 方案，而未更改的旧 URL 和主机样式 Vertex 端点仍然被接受，并且自托管安装默认情况下允许这两种方案。如需使用 HTTPS，请在后端设置 `MODEL_CONFIG_ALLOW_HTTP=false`。* 删除新创建的待处理 Slack 应用程序不再删除其他所有者与匹配的 webhook 秘密名称的连接。在此更新之前创建的待处理应用程序将保留之前的行为，直到完成或删除。
* 代理身份验证拒绝部署运行时密钥修改另一个代理的凭据、应用程序连接或授权会话的尝试，从而防止交叉部署安装令牌替换。凭据读取访问权限保持不变。
* 每个工作区代理服务器使用情况报告显示具有在线许可证的自托管安装的使用情况，而不是显示为空。离线使用导出和发票保持不变。

**下载 Helm 图表：** [⟦T280⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.26/langsmith-0.19.0-rc.26.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T281⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.19.0-rc.3/langsmith-sandbox-0.19.0-rc.3.tgz)

**2026-12-09**

## langsmith-0.18.23

**LangSmith版本：** `0.18.2026120900`* 运行压缩限制每个压缩组中的索引数据，以防止具有大量索引输入、输出或元数据的项目重复发生`ExceedsMaxWorkerCapacity` 失败。现有配置覆盖继续有效，无需更改配置。
* 托管 Microsoft OAuth 提供程序支持基于证书的`private_key_jwt` 身份验证，无需静态客户端密钥或数据库迁移。使用`MICROSOFT_OAUTH_CLIENT_PRIVATE_KEY`和`MICROSOFT_OAUTH_CLIENT_CERTIFICATE`进行配置，并可选择使用`MICROSOFT_OAUTH_CLIENT_ASSERTION_SIGNING_ALG`进行`PS256`或`RS256`签名。

**下载 Helm 图表：** [⟦T290⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.23/langsmith-0.18.23.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T291⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.18/langsmith-sandbox-0.18.18.tgz)

**2026-12-09**

## langsmith-0.19.0-rc.25

**LangSmith版本：** `0.19.7rc1`

* 此版本打包了与 langsmith-0.19.0-rc.21 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.19.0-rc.21](#langsmith-0-19-0-rc-21)发行说明。

**下载 Helm 图表：** [⟦T293⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.25/langsmith-0.19.0-rc.25.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T294⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.19.0-rc.2/langsmith-sandbox-0.19.0-rc.2.tgz)

**2026-12-08**

## langsmith-0.19.0-rc.24

**LangSmith版本：**`0.19.7rc1`* 此版本打包了与 langsmith-0.19.0-rc.21 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的 [langsmith-0.19.0-rc.21](#langsmith-0-19-0-rc-21) 发行说明。
* 设置 `sandboxes.sandboxHost.existingSecretName` 使用专用的现有 Secret，而不是沙盒主机的服务身份验证密钥、回调签名 JWK 和可选的出口代理 URL 的发布 Secret。 Secret 的值必须与发布 Secret 匹配，并且该设置的默认空值保留现有行为。

**下载 Helm 图表：** [⟦T297⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.24/langsmith-0.19.0-rc.24.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T298⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.19.0-rc.2/langsmith-sandbox-0.19.0-rc.2.tgz)

**2026-12-08**

## langsmith-0.18.22

**LangSmith版本：** `0.18.2026120800`* 成本写入默认使用更高的精度，以防止当会话的总成本达到 100 万美元或更多时压缩陷入困境。
* 缓存内存限制考虑了键分配和每个条目的开销以及缓存的值，使缓存内存的使用更接近于配置的限制。
* 当大量反馈针对单个会话时，跨租户的反馈写入不再超时。针对其他段的写入将继续进行，而无需等待繁忙的段。
* 托管 Slack 和 Google 连接接受先前授予的超出托管应用程序支持范围的范围，并且托管工具可以请求其他权限，而不会因为这些过去的授予而失败。当提供程序忽略现有范围时，凭证刷新会保留现有范围。
* 音频附件支持播放时查找。音频控件也出现在单迹线树视图中的根跨度下，包括注释队列中。

**下载 Helm 图表：** [⟦T300⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.22/langsmith-0.18.22.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T301⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.17/langsmith-sandbox-0.18.17.tgz)

**2026-12-08**

## langsmith-0.17.75

**LangSmith 版本：** `0.17.2026120801`

* 内部改进和维护更新**下载 Helm 图表：** [⟦T303⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.75/langsmith-0.17.75.tgz)

**2026-12-08**

## langsmith-0.18.21

**LangSmith 版本：** `0.18.2026120701`

* 此版本包含与 langsmith-0.18.20 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.20](#langsmith-0-18-20)发行说明。
* 设置 `sandboxes.sandboxHost.existingSecretName` 让沙箱主机从专用 Secret（而不是发布 Secret）读取其服务身份验证密钥、回调签名 JWK 和可选的出口代理 URL。专用 Secret 的值必须与发布 Secret 匹配，默认的空设置保留现有行为。

**下载 Helm 图表：** [⟦T306⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.21/langsmith-0.18.21.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T307⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.16/langsmith-sandbox-0.18.16.tgz)

**2026-12-08**

## langsmith-0.19.0-rc.23

**LangSmith 版本：** `0.19.7rc1`* 此版本打包了与 langsmith-0.19.0-rc.21 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的 [langsmith-0.19.0-rc.21](#langsmith-0-19-0-rc-21) 发行说明。
* 当 `config.deployment.enabled` 为 `true` 时，`listener.topology` 默认为 `unified`，在队列 Pod 上运行侦听器作业和 cron，并在升级期间删除单独的侦听器工作负载、ServiceAccount 和自动扩展/中断资源。切换拓扑会重新启动任何正在进行的构建。设置 `listener.topology: cluster` 以保留这些单独的资源。
* 统一模式下，监听器RBAC绑定到队列ServiceAccount，如果`queue.serviceAccount.automountServiceAccountToken`为`false`则渲染失败。尺寸 `queue.deployment.resources` 用于额外负载。
* 对于`listener.topology: unified`，如果设置了仅侦听器值（例如`listener.deployment.extraEnv`、`volumes`、`sidecars`、`listener.serviceAccount.*` 或`listener.rbac.create: false`），渲染将失败。将它们移动到匹配的 `queue.*` 值或切换到 `listener.topology: cluster`。

**下载 Helm 图表：** [⟦T325⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.23/langsmith-0.19.0-rc.23.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T326⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.19.0-rc.2/langsmith-sandbox-0.19.0-rc.2.tgz)

**2026-12-08**

## langsmith-0.19.0-rc.22

**LangSmith版本：** `0.19.7rc1`* 此版本打包了与 langsmith-0.19.0-rc.21 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.19.0-rc.21](#langsmith-0-19-0-rc-21)发行说明。
* 可选的 `config.installationName` 值命名安装，默认为 `""`，并且在未来的图表版本中成为必需的。设置为`prod`或`staging`等名称，仅使用小写字母、数字和连字符，最多63个字符。

**下载 Helm 图表：** [⟦T332⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.22/langsmith-0.19.0-rc.22.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T333⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.19.0-rc.2/langsmith-sandbox-0.19.0-rc.2.tgz)

**2026-12-08**

## langsmith-0.17.74

**LangSmith版本：** `0.17.2026120800`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T335⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.74/langsmith-0.17.74.tgz)

**2026-12-08**

## langsmith-0.19.0-rc.21

**LangSmith版本：** `0.19.7rc1`* 上传前后文件快照时，Harbor 评估运行的 **附件** 部分会列出代理添加、更改或删除的文件，并且运行视图提供可单击的文件夹树，其中包含包含未更改文件的选项。在 Harbor 文件系统视图中打开更改的文件会显示统一或并排的差异，以及添加和删除的行数。
* 在跟踪树的 **最相关** 视图中，子计数工具提示显示有多少子运行被隐藏，或指示何时由于某些运行尚未加载而导致计数不确定。
* 当模块预加载因特定浏览器语法错误而失败时，页面会尝试一次自动重新加载，从而保留查询参数。重复的失败仍然可见，而不是触发重新加载循环。
* 您可以使用 `GET /v1/platform/grants/resources` 列出可通过活动工作区中的每个资源授予访问的资源 ID。这需要每个资源授予权利并仅根据角色或管理员权限排除访问权限。* 注释队列 CSV 导出通过帐户名或电子邮件地址（如果不可用）识别没有登录名或工作区显示名称的审阅者。这也适用于使用登录 ID 存储的旧反馈，而匿名组织中隐藏的审阅者则保持未命名。
* 模拟评估和发布的任务集版本使用运行的配置代理存储库和修订版本，而不是模型生成的值。发布的版本还记录代理源和原始部署修订。
* 同步和异步 Python 沙箱命令接受调用者提供的命令 ID，并在早期 WebSocket 重试和 SSE 请求中保留它们。 Python 和 TypeScript SDK 拒绝空命令 ID。
* Python 沙箱命令流在命令被终止后保持打开状态，允许同步和异步调用者检索服务器的退出结果。
* 沙箱命令重新连接在返回即时控制消息的句柄之前打开，并且句柄支持显式清理和 Python 上下文管理器，释放挂起的 TypeScript 读取并防止关闭时自动重新连接。对于 Python SSE，请在关闭之前停止任何活动读取。* Pipecat 和 LiveKit 语音跟踪默认为 45 MB 音频录制限制，以帮助将导出保持在 64 MiB 请求限制以下。超过音频限制的录音将被跳过，因此过大的录音不会导致整个对话跟踪被丢弃。
* Python SDK 的 Claude Agent SDK 集成可以选择捕获钩子提供的上下文以及跟踪输入和输出中的阻止消息，将它们附加到相关工具或根运行。默认情况下禁用钩子输出捕获。
* 在沙箱主机发生故障后，命令和网络历史记录捕获会自动恢复，或者在前一个编写器的锁定被释放后重新启动。
* 运行统计强制实施项目级基于属性的访问控制，防止用户读取无法访问的项目的聚合，并在任何请求的项目被拒绝时返回 `403`。项目级读取授权足以访问统计数据，条件访问策略会过滤结果。
* 当沙箱启动时间超过 10 秒时，Python SDK 不再引发过早读取超时。沙箱启动和就绪检查共享指定的超时，超时会引发 `ResourceTimeoutError`。* 沙箱放置考虑了主机内存使用情况，更均匀地分散工作负载，以减少与内存压力相关的“沙箱主机消失”错误。快照预热还可以为备用主机做好准备，以在放置位置从内存密集型主机转移时减少冷启动。
* 在项目保持打开状态时保存或清除答案后，注释队列中的自由文本标题字段将保留其手动调整大小的高度。
* 没有组织的 SAML 用户绕过个人组织加入，避免无法访问个人组织和 45 秒确认超时。
* 组织删除处理通道事件和大量保存的跟踪消息，删除实例管理员之外的孤立用户，并在配置 Polly 时删除独立的 Polly 线程和保存的对话跟踪数据。禁用组织拒绝反馈令牌写入，自定义 OIDC 安装会阻止删除默认 SSO 配置组织，以防止登录和用户配置失败。* 访问策略通过 API 支持可选的 `expires_at` 时间戳，允许管理员授予自动过期的临时访问权限。过期会在一分钟内生效，但运行早于 0.18.8 的版本的部署可能需要长达一个小时才能停止应用过期策略。
* `langsmith replay` CLI 命令针对失败的生产跟踪测试本地修复，并报告每种情况是否已修复、仍然失败或以不同方式失败。它支持选择结果或跟踪 ID、使用 `--dry-run` 预览案例以及配置超时和并发性。
* Python SDK 支持`LANGSMITH_SANDBOX_SSE_TIMEOUT_CONNECT` 配置启动或重新连接流沙箱命令时的连接超时，默认为 30 秒，命令运行时间没有限制。将其设置为`0`或更小以禁用连接超时。
* 当规则更改会将机密标头值发送到原始范围之外的主机时，沙箱和 Agent Builder 沙箱代理更新要求您重新输入机密标头值，从而防止存储的机密被重定向。无效的代理配置文件配置会返回 `422` 验证错误，而不是 `500` 错误。* 使用客户端凭据的线性应用程序在授权期间为其线性组织创建安装并将令牌链接到它。如果 Linear 无法识别组织，授权将失败，且不会替换应用程序的现有令牌。
* 从请求日志中删除敏感的身份验证标头，防止 API 密钥、持有者令牌和回调凭据以明文形式出现。
* 自定义应用程序 API 迁移横幅可让您复制迁移说明以与您自己的编码代理一起使用。只读查看者也可以进行复制，并且不会启动 Polly 或修改应用程序。
* 受信任后端和 OIDC 身份的代理身份验证连接链接在提供商登录之前显示确认页面，并且需要相同的浏览器才能完成连接。工作区管理员可以在 **设置** > **连接** > **连接链接** 下配置 HTTPS 验证页面，以验证登录用户并阻止其他人使用的转发链接。* 嵌套在LangGraph命令输出中的消息显示为标准消息和工具卡，带有问题横幅、输出跳转和快速过滤器。路由和状态数据在**附加字段**中仍然可用，而原始输出保持不变。
* 在部署部署期间，Slack 提及和按钮单击不再默默地丢失回复或保存的更改。如果回合被中断且无法完成，机器人会要求您重新发送而不是重复操作。

**下载 Helm 图表：** [⟦T347⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.21/langsmith-0.19.0-rc.21.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T348⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.19.0-rc.2/langsmith-sandbox-0.19.0-rc.2.tgz)

**2026-12-08**

## langsmith-0.19.0-rc.20

**LangSmith 版本：** `0.19.3rc1`

* 此版本打包了与 langsmith-0.19.0-rc.7 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.19.0-rc.7](#langsmith-0-19-0-rc-7)发行说明。

**下载 Helm 图表：** [⟦T350⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.20/langsmith-0.19.0-rc.20.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T351⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.19.0-rc.1/langsmith-sandbox-0.19.0-rc.1.tgz)

**2026-12-08**

## langsmith-0.19.0-rc.19

**LangSmith版本：** `0.19.3rc1`* 此版本打包了与 langsmith-0.19.0-rc.7 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.19.0-rc.7](#langsmith-0-19-0-rc-7)发行说明。
* 沙盒主机池通过 `sandboxes.sandboxHost.pools` 支持不同的架构或 CPU 代。启用的池创建单独的部署并继承默认部署和自动缩放设置，并具有每个池的覆盖和可选的`cacheDirs`。
* 给每个池一个不重叠的节点选择器，包括默认池的`sandboxes.sandboxHost.deployment.nodeSelector`。 `sandboxes.sandboxHost.pools.<pool>.deployment.nodeSelector` 设置默认为 `sandbox.langsmith.com/host-pool: <pool>`，而不是继承默认选择器。
* 当启用任何主机池或主机服务于混合架构时，将`sandboxes.guestArchitecture`设置为默认主机架构（`amd64`或`arm64`）。不要在额外的环境变量中通过`SANDBOX_GUEST_ARCHITECTURE`进行配置。

**下载 Helm 图表：** [⟦T362⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.19/langsmith-0.19.0-rc.19.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T363⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.11/langsmith-sandbox-0.18.0-rc.11.tgz)

**2026-12-08**

## langsmith-0.18.20

**LangSmith版本：** `0.18.2026120701`

* 仅支持 IPv6 的集群接受 IPv6 连接并正确格式化 IPv6 对等地址，从而防止连接失败和 Pod 崩溃循环。 IPv4 行为、端口和 Helm 图表值保持不变。

**下载 Helm 图表：** [⟦T365⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.20/langsmith-0.18.20.tgz)**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T366⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.16/langsmith-sandbox-0.18.16.tgz)

**2026-12-07**

## langsmith-0.17.73

**LangSmith版本：** `0.17.2026120600`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T368⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.73/langsmith-0.17.73.tgz)

**2026-12-06**

## langsmith-0.18.19

**LangSmith版本：** `0.18.2026120600`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T370⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.19/langsmith-0.18.19.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T371⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.15/langsmith-sandbox-0.18.15.tgz)

**2026-12-05**

## langsmith-0.18.18

**LangSmith版本：** `0.18.2026120501`

* 将捆绑的 Vite 依赖项更新为修补版本以解决 CVE-2026-140097。

**下载 Helm 图表：** [⟦T373⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.18/langsmith-0.18.18.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T374⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.14/langsmith-sandbox-0.18.14.tgz)

**2026-12-05**

## langsmith-0.17.72

**LangSmith版本：** `0.17.2026120500`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T376⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.72/langsmith-0.17.72.tgz)

**2026-12-05**

## langsmith-0.18.17

**LangSmith版本：** `0.18.2026120500`* SSO 和 SCIM 组名称接受 `Org Restricted` 作为 `Organization Restricted` 的较短别名，即使匹配的组段之前仅与用户组匹配，也会授予该角色。该别名是为新的或重命名的自定义组织角色保留的，而具有该名称的现有自定义角色保留优先级。
* 您可以将 Azure OpenAI 部署用于决策模型评估器。

**下载 Helm 图表：** [⟦T380⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.17/langsmith-0.18.17.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T381⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.13/langsmith-sandbox-0.18.13.tgz)

**2026-12-05**

## langsmith-0.18.16

**LangSmith版本：** `0.18.2026120400`

* SCIM 和 SSO 组同步可识别仅限组织和工作区组名称中的组织受限角色，从而保留现有角色优先级和权限。
* MCP 代理可以使用 `call_operation` 提交反馈并将注释队列项目标记为已审核。审阅记录审阅者，支持线程项目，并保留与队列 UI 一致的跟踪保留行为。

**下载 Helm 图表：** [⟦T384⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.16/langsmith-0.18.16.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T385⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.12/langsmith-sandbox-0.18.12.tgz)

**2026-12-04**

## langsmith-0.17.71

**LangSmith版本：** `0.17.2026120400`* SCIM 和 SSO 组同步可识别组名称中的 `Organization Restricted`，并在组指定时应用工作区角色。

**下载 Helm 图表：** [⟦T388⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.71/langsmith-0.17.71.tgz)

**2026-12-04**

## langsmith-0.19.0-rc.18

**LangSmith版本：** `0.19.3rc1`

* 此版本包含与 langsmith-0.19.0-rc.7 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.19.0-rc.7](#langsmith-0-19-0-rc-7)发行说明。
* SmithDB 迁移可以针对 GCP BYOC 数据平面。将 `smithdb.migration.byocDestination.cloud`（默认：`aws`）设置为 `gcp`，并将 `smithdb.migration.byocDestination.metastore.instanceConnectionName` 设置为 Cloud SQL 实例连接名称 (`project:region:instance`)。将 `smithdb.migration.byocDestination.metastore.username` 设置为 pod 的 Google 服务帐户的 IAM 数据库用户，这是其不带 `.gserviceaccount.com` 后缀的电子邮件。
* GCP 迁移将 GCS 作为 Pod 的 Google 服务帐户进行访问。将`SH_TO_BYOC_S3_BUCKET`设置为目标GCS存储桶，将`commonEnv`​​中的`SH_TO_BYOC_S3_ENDPOINT`设置为`https://storage.googleapis.com`。
* GCP 迁移通过 Cloud SQL Auth Proxy sidecar 到达 Cloud SQL 元存储。通过`images.cloudSqlProxyImage.repository`、`images.cloudSqlProxyImage.tag`、`images.cloudSqlProxyImage.pullPolicy`配置其镜像。

**下载 Helm 图表：** [⟦T404⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.18/langsmith-0.19.0-rc.18.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T405⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.10/langsmith-sandbox-0.18.0-rc.10.tgz)

**2026-12-04**

## langsmith-0.19.0-rc.17

**LangSmith版本：** `0.19.3rc1`* 此版本打包了与 langsmith-0.19.0-rc.7 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.19.0-rc.7](#langsmith-0-19-0-rc-7)发行说明。
* BYOC 部署可以将 `istioGateway.virtualService.enabled`（默认：`true`）设置为 `false`，以在另一个 VirtualService 路由 LangSmith 主机名时禁用图表管理的 Istio VirtualService。在其他安装中保持启用状态。

**下载 Helm 图表：** [⟦T410⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.17/langsmith-0.19.0-rc.17.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T411⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.10/langsmith-sandbox-0.18.0-rc.10.tgz)

**2026-12-03**

## langsmith-0.18.15

**LangSmith 版本：** `0.18.2026120301`

* 手动调整注释队列中自由文本标题字段的大小，在您键入时和保存后保留其高度。
* 组织删除可以更可靠地清理关联资源，包括链接到对话线程的存储数据。

**下载 Helm 图表：** [⟦T413⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.15/langsmith-0.18.15.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T414⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.11/langsmith-sandbox-0.18.11.tgz)

**2026-12-03**

## langsmith-0.17.70

**LangSmith版本：** `0.17.2026120300`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T416⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.70/langsmith-0.17.70.tgz)

**2026-12-03**

## langsmith-0.18.14

**LangSmith 版本：** `0.18.2026120201`* 此版本包含与 langsmith-0.18.13 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.13](#langsmith-0-18-13)发行说明。
* 使用`smithdb.exportQuery.enabled`启用SmithDB导出查询服务（默认：`false`）。
* SmithDB 查询服务（`query`、`mutations`、`runRules`、`statsQuery` 和 `exportQuery`）支持使用 `smithdb.<component>.autoscaling.keda` 选择加入 KEDA 自动缩放。集群中必须安装KEDA。启用时，请为同一组件设置`triggers`和`autoscaling.hpa.enabled: false`，否则图表无法渲染。

**下载 Helm 图表：** [⟦T428⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.14/langsmith-0.18.14.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T429⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.10/langsmith-sandbox-0.18.10.tgz)

**2026-12-03**

## langsmith-0.17.69

**LangSmith版本：** `0.17.2026120200`

* 此版本包含与 langsmith-0.17.68 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.68](#langsmith-0-17-68)发行说明。
* SmithDB 查询服务（`query`、`mutations`、`runRules`、`statsQuery` 和 `exportQuery`）支持使用`smithdb.<component>.autoscaling.keda` 选择加入 KEDA 自动缩放。集群中必须安装KEDA。启用时，请为同一组件设置`triggers`和`autoscaling.hpa.enabled: false`，否则图表无法渲染。

**下载 Helm 图表：** [⟦T439⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.69/langsmith-0.17.69.tgz)

**2026-12-03**

## langsmith-0.19.0-rc.16

**LangSmith版本：** `0.19.3rc1`* 此版本打包了与 langsmith-0.19.0-rc.7 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.19.0-rc.7](#langsmith-0-19-0-rc-7)发行说明。
* 空的 LangSmith `operator.watchNamespaces` 值将运算符限制为图表命名空间加上 `config.deployment.namespaces` 中的命名空间，而不是每个命名空间。如果需要额外的命名空间，请显式设置 `operator.watchNamespaces`。
* LangSmith 操作员使用命名空间范围的角色而不是集群范围的 ClusterRole 来管理部署。其 RBAC 不再授予 Pod 创建或日志访问权限，并将 ServiceAccount 更改限制为额外清单支持。

**下载 Helm 图表：** [⟦T444⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.16/langsmith-0.19.0-rc.16.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T445⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.10/langsmith-sandbox-0.18.0-rc.10.tgz)

**2026-12-03**

## langsmith-0.19.0-rc.15

**LangSmith 版本：** `0.19.3rc1`

* 此版本打包了与 langsmith-0.19.0-rc.7 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.19.0-rc.7](#langsmith-0-19-0-rc-7)发行说明。
* SmithDB 查询服务（`query`、`mutations`、`runRules`、`statsQuery` 和 `exportQuery`）支持使用 `smithdb.<component>.autoscaling.keda` 选择加入 KEDA 自动缩放。集群中必须安装KEDA。启用时，请为同一组件设置`triggers`和`autoscaling.hpa.enabled: false`，否则图表无法渲染。

**下载 Helm 图表：** [⟦T455⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.15/langsmith-0.19.0-rc.15.tgz)**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T456⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.10/langsmith-sandbox-0.18.0-rc.10.tgz)

**2026-12-03**

## langsmith-0.18.13

**LangSmith 版本：** `0.18.2026120201`

* 部署 API 响应包括存储的 Kubernetes 侦听器命名空间，因此 CLI 更新可以将其与现有配置进行比较。
* 部署修订 API 可防止有权访问一个项目的用户查看或中断修订或读取同一工作区中另一项目的日志。请求不属于 URL 中的项目的修订版会返回 `404`。
* 当未配置 OAuth 应用程序凭据时，内置托管工具将从服务器列表中隐藏，并且 API 在 `unavailable_builtins` 中列出它们。直接调用会返回一个明确的 `403` 错误，要求管理员配置 OAuth 客户端 ID 和密钥，而不是一般的 `503` 错误。
* 跟踪树隐藏了没有子运行的根运行的展开控件，避免了可能表明丢失跟踪数据的非功能性切换。

**下载 Helm 图表：** [⟦T462⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.13/langsmith-0.18.13.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T463⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.10/langsmith-sandbox-0.18.10.tgz)

**2026-12-02**

## langsmith-0.18.12

**LangSmith 版本：** `0.18.2026120200`* 此版本包含与 langsmith-0.18.10 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.10](#langsmith-0-18-10)发行说明。
* 启用 Polly 后，图表会自动为 LangSmith 服务设置 `POLLY_DEPLOYMENT_URL`，因此删除组织也会删除其 Polly 线程。

**下载 Helm 图表：** [⟦T466⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.12/langsmith-0.18.12.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T467⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.9/langsmith-sandbox-0.18.9.tgz)

**2026-12-02**

## langsmith-0.18.11

**LangSmith版本：** `0.18.2026120200`

* 此版本包含与 langsmith-0.18.10 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.10](#langsmith-0-18-10)发行说明。
* 该图表通过还将 `AGENT_BUILDER_AUTH_PROVIDER_ORG_ID` 传递到后端，将 Agent Builder OAuth 提供程序组织应用于后端和主机后端。

**下载 Helm 图表：** [⟦T470⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.11/langsmith-0.18.11.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T471⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.9/langsmith-sandbox-0.18.9.tgz)

**2026-12-02**

## langsmith-0.19.0-rc.14

**LangSmith版本：** `0.19.3rc1`* 此版本打包了与 langsmith-0.19.0-rc.7 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.19.0-rc.7](#langsmith-0-19-0-rc-7)发行说明。
* Polly 自动通过 `POLLY_DEPLOYMENT_URL` 将其 API 服务器 URL 传递到 LangSmith 服务，因此删除组织也会清理其关联的 Polly 线程。

**下载 Helm 图表：** [⟦T474⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.14/langsmith-0.19.0-rc.14.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T475⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.10/langsmith-sandbox-0.18.0-rc.10.tgz)

**2026-12-02**

## langsmith-0.19.0-rc.13

**LangSmith版本：**`0.19.3rc1`

* 此版本打包了与 langsmith-0.19.0-rc.7 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.19.0-rc.7](#langsmith-0-19-0-rc-7)发行说明。
* Agent Builder 后端使用配置的 OAuth 提供程序组织。

**下载 Helm 图表：** [⟦T477⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.13/langsmith-0.19.0-rc.13.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T478⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.10/langsmith-sandbox-0.18.0-rc.10.tgz)

**2026-12-02**

## langsmith-0.17.68

**LangSmith 版本：** `0.17.2026120200`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T480⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.68/langsmith-0.17.68.tgz)

**2026-12-02**

## langsmith-0.18.10

**LangSmith版本：** `0.18.2026120200`* 对于没有提示读取权限的用户，选定的工作区模型名称可以在聊天、代理设置和子代理设置中正确显示。对于身份验证代理涵盖的 ChatOpenAI 模型，Chat 不再显示错误的 API 密钥警告。

**下载 Helm 图表：** [⟦T482⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.10/langsmith-0.18.10.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T483⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.9/langsmith-sandbox-0.18.9.tgz)

**2026-12-01**

## langsmith-0.18.9

**LangSmith 版本：** `0.18.2026120101`

* 从 OneDrive 和 SharePoint 下载 gzip 编码的文件，包括链接的 Outlook 附件，完成时不会出现解压缩错误。 Excel 范围读取正确，重试 gzip 编码的速率限制和服务器错误响应。

**下载 Helm 图表：** [⟦T485⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.9/langsmith-0.18.9.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T486⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.8/langsmith-sandbox-0.18.8.tgz)

**2026-12-01**

## langsmith-0.17.67

**LangSmith版本：** `0.17.2026120100`

* Sandbox S3 正确挂载包含空格、标点符号和非 ASCII 字符的对象密钥的签名请求，因此您可以读取这些文件，而不会出现签名不匹配错误。

**下载 Helm 图表：** [⟦T488⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.67/langsmith-0.17.67.tgz)

**2026-12-01**

## langsmith-0.18.8

**LangSmith版本：** `0.18.2026120100`* 使用代理身份验证客户端凭据的工具网关服务器可以连接到整个工作区。断开服务器连接会清除其缓存的工具列表，从而防止返回过时的工具。
* 管理员可以使用特定于提供商的环境变量覆盖内置 OAuth 授权和令牌端点，恢复对使用 `AADSTS700016` 登录失败的单租户 Microsoft Entra 应用程序的支持。对于 Microsoft，将 `MICROSOFT_OAUTH_AUTHORIZATION_URL` 和 `MICROSOFT_OAUTH_TOKEN_URL` 设置为租户特定的 HTTPS URL（未设置或无效值保留默认端点）。
* 策略阻止的工具调用会报告限制，而不是提示重新连接，并且工作区管理和组织管理服务 API 密钥可以锁定和解锁舰队代理，同时锁定也会停止其沙箱。对于组织范围的密钥，请使用 `X-Tenant-Id` 指定代理的工作区。

**下载 Helm 图表：** [⟦T494⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.8/langsmith-0.18.8.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T495⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.7/langsmith-sandbox-0.18.7.tgz)

**2026-11-30**

## langsmith-0.19.0-rc.12

**LangSmith 版本：** `0.19.3rc1`* 此版本打包了与 langsmith-0.19.0-rc.7 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.19.0-rc.7](#langsmith-0-19-0-rc-7)发行说明。
* 使用`sandboxes.juicefsFormatJob.volumes`和`sandboxes.juicefsFormatJob.volumeMounts`（均默认为`[]`）为JuiceFS格式Job添加挂载，例如元数据URL引用的Redis CA证书。

**下载 Helm 图表：** [⟦T500⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.12/langsmith-0.19.0-rc.12.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T501⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.10/langsmith-sandbox-0.18.0-rc.10.tgz)

**2026-11-30**

## langsmith-0.18.7

**LangSmith 版本：** `0.18.2026112700`

* 此版本包含与 langsmith-0.18.6 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.6](#langsmith-0-18-6)发行说明。
* JuiceFS格式Job支持额外的文件挂载，例如Redis CA证书，因此它可以使用与`sandbox-host`相同的元数据URL。使用 `sandboxes.juicefsFormatJob.volumes` 和 `sandboxes.juicefsFormatJob.volumeMounts` 配置这些安装座。

**下载 Helm 图表：** [⟦T506⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.7/langsmith-0.18.7.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T507⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.6/langsmith-sandbox-0.18.6.tgz)

**2026-11-30**

## langsmith-0.17.66

**LangSmith 版本：** `0.17.2026112700`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T509⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.66/langsmith-0.17.66.tgz)

**2026-11-27**

## langsmith-0.18.6

**LangSmith 版本：** `0.18.2026112700`

* 内部改进和维护更新**下载 Helm 图表：** [⟦T511⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.6/langsmith-0.18.6.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T512⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.5/langsmith-sandbox-0.18.5.tgz)

**2026-11-26**

## langsmith-0.18.5

**LangSmith 版本：** `0.18.2026112600`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T514⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.5/langsmith-0.18.5.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T515⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.4/langsmith-sandbox-0.18.4.tgz)

**2026-11-25**

## langsmith-0.19.0-rc.11

**LangSmith 版本：** `0.19.3rc1`

* 此版本打包了与 langsmith-0.19.0-rc.7 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的 [langsmith-0.19.0-rc.7](#langsmith-0-19-0-rc-7) 发行说明。
* 要删除集群内沙箱运行时并停止其沙箱，请将 `sandboxes.ownCluster.enabled` （默认值：`true`）设置为 `false`。这需要`sandboxes.external.enabled=false`。
* 通过实例管理 API 注册其他沙箱集群，而不是图表值。在每个集群中，安装 `langsmith-sandbox` 并将其 `serviceAuth.secretKey` 设置为已注册的密钥，该密钥在所有集群（包括此安装自己的集群）中必须是唯一的。

**下载 Helm 图表：** [⟦T523⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.11/langsmith-0.19.0-rc.11.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T524⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.9/langsmith-sandbox-0.18.0-rc.9.tgz)

**2026-11-25**

## langsmith-0.18.4

**LangSmith版本：**`0.18.2026112500`* 沙箱在运行 Linux 内核 6.18.61 或更高版本的主机上成功启动，因为虚拟网络设备收到所需的所有权。
* 修复了高严重性参数解析漏洞 (GHSA-f56c-v883-vx8r)，防止处理请求时 CPU 使用率过高。
* 网关使用情况视图和组织使用情况 API 支持按单个用户组进行分组和过滤，包括用户属于多个组的情况。现有运行不会回填并显示为“未分类”。

**下载 Helm 图表：** [⟦T526⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.4/langsmith-0.18.4.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T527⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.3/langsmith-sandbox-0.18.3.tgz)

**2026-11-25**

## langsmith-0.17.65

**LangSmith版本：** `0.17.2026112500`

* 沙箱创建将每次点击分配给被监禁的 Firecracker 用户，因此主机在包含 CVE-2026-99281 的内核升级后继续启动沙箱。
* LangSmith Python 服务映像安装 FastAPI 0.163.2，修复了 GHSA-f56c-v883-vx8r。

**下载 Helm 图表：** [⟦T529⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.65/langsmith-0.17.65.tgz)

**2026-11-25**

## langsmith-0.19.0-rc.10

**LangSmith版本：** `0.19.3rc1`

* 此版本打包了与 langsmith-0.19.0-rc.7 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.19.0-rc.7](#langsmith-0-19-0-rc-7)发行说明。**下载 Helm 图表：** [⟦T531⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.10/langsmith-0.19.0-rc.10.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T532⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.9/langsmith-sandbox-0.18.0-rc.9.tgz)

**2026-11-24**

## langsmith-0.18.3

**LangSmith版本：**`0.18.2026112400`

* 启用沙箱的部署默认支持高级代码评估器，无论已弃用的评估器选择加入设置如何。在没有沙箱的部署中，高级代码评估器仍然处于禁用状态。
* Agent Builder 工具服务器请求强制执行用户的权限和工具策略，并且 OAuth 服务器连接启动授权。需要工作区密钥的共享工作区服务器不再提示输入个人密钥。
* 托管工具工作区迁移不再因自托管安装中缺少管理 API 密钥错误而失败。
* 分页跟踪视图通过回退加载完整跟踪来为使用旧存储后端的租户加载跟踪。

**下载 Helm 图表：** [⟦T534⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.3/langsmith-0.18.3.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T535⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.2/langsmith-sandbox-0.18.2.tgz)

**2026-11-24**

## langsmith-0.17.64

**LangSmith版本：**`0.17.2026112400`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T537⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.64/langsmith-0.17.64.tgz)

**2026-11-24**

## langsmith-0.19.0-rc.9

**LangSmith版本：** `0.19.3rc1`* 此版本打包了与 langsmith-0.19.0-rc.7 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.19.0-rc.7](#langsmith-0-19-0-rc-7)发行说明。

**下载 Helm 图表：** [⟦T539⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.9/langsmith-0.19.0-rc.9.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T540⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.9/langsmith-sandbox-0.18.0-rc.9.tgz)

**2026-11-24**

## langsmith-0.17.63

**LangSmith版本：** `0.17.2026112300`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T542⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.63/langsmith-0.17.63.tgz)

**2026-11-23**

## langsmith-0.17.62

**LangSmith版本：**`0.17.2026111900`

* 自托管许可证到期警告再次出现在页面顶部，而不是在侧边栏**通知**中，从到期前 14 天而不是 7 天开始。设置 `LICENSE_EXPIRATION_WARNING_DAYS` 更改警告窗口。

* 修复了安全漏洞。有关详细信息，请参阅 CVE-2026-120415。

**下载 Helm 图表：** [⟦T545⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.62/langsmith-0.17.62.tgz)

**2026-11-23**

## langsmith-0.18.2

**LangSmith版本：** `0.18.2026112200`* 此版本打包了与 langsmith-0.18.1 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的 [langsmith-0.18.1](#langsmith-0-18-1) 发行说明。
* 通过将 `config.recoveryAdmin.enabled` 设置为 `true`（默认值：`false`）并将 `config.recoveryAdmin.email` 设置为通过 SSO 配置的现有已启用组织管理员的电子邮件来启用恢复管理员登录。直接或通过`config.existingSecretName`命名的秘密提供由`langsmith auth hash-password`生成的`config.recoveryAdmin.passwordHash`。

**下载 Helm 图表：** [⟦T554⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.2/langsmith-0.18.2.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T555⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.1/langsmith-sandbox-0.18.1.tgz)

**2026-11-23**

## langsmith-0.19.0-rc.8

**LangSmith 版本：** `0.19.3rc1`

* 此版本打包了与 langsmith-0.19.0-rc.7 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的 [langsmith-0.19.0-rc.7](#langsmith-0-19-0-rc-7) 发行说明。
* 基于 OAuth 的 SSO 支持通过 `config.recoveryAdmin.enabled` 回退登录（默认：`false`），这需要 `config.authType: mixed` 和 `config.oauth.enabled: true`。要启用它，请将 `config.recoveryAdmin.email` 显式设置为通过 SSO 配置的现有已启用组织管理员（即使使用 `config.existingSecretName` 时），并提供使用 `langsmith auth hash-password` 到 `config.recoveryAdmin.passwordHash` 生成的 PBKDF2 恢复密码哈希或由 `config.existingSecretName` 引用的 Kubernetes Secret。

**下载 Helm 图表：** [⟦T566⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.8/langsmith-0.19.0-rc.8.tgz)**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T567⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.9/langsmith-sandbox-0.18.0-rc.9.tgz)

**2026-11-23**

## langsmith-0.19.0-rc.7

**LangSmith 版本：** `0.19.3rc1`

* 自托管托管工具迁移和凭据回填需要操作员通过`FLEET_MANAGED_TOOLS_MIGRATION_ENABLED` 选择加入，并且阻止的升级检查会识别此设置。在 0.18 版本系列期间启用它，以完成升级到 0.19.0 之前所需的回填。
* 编码代理拉取请求计数和活动 API 返回可选的中值合并时间指标以及总计、组和时间段的测量拉取请求计数，不包括没有打开和合并时间戳的拉取请求。编码代理指标显示合并时间中值以及合并率，这两个指标都在未分组的超时图表中，以及分组时的合并时间。
* 从“网关使用情况”钻取中单击“**查看跟踪**”会在“**跟踪**”选项卡中显示应用的筛选器，以便您可以查看哪个 API 密钥、用户或自定义标头筛选结果。* Workspace API 路由以 `application/problem+json` 格式（而不是 FastAPI 的默认 `detail` 数组）将验证错误返回为 HTTP 422 响应，包括创建、重命名、删除、统计、使用限制、共享、机密和标记端点。创建和重命名返回与 `GET` 相同的完整工作区表示，包括调用者的角色和权限（`null` 如果不存在），重复名称创建返回 HTTP 409，并且批量工作区机密公开命名的 OpenAPI 请求架构，而不更改有效负载或成功响应。
* 当禁用基于属性的访问控制时，对于仅在组织级别具有部署更新权限的用户，部署机密仍然处于屏蔽状态，与更新它们所需的工作区级别权限相匹配。
* 用户组的数据库兼容性视图允许旧版 SQL 查询在升级后继续工作，同时保留现有视图和权限。
* 当授权同时包含 `gateway:invoke` 和 `workspaces:read` 时，沙箱可以使用委托身份调用端口 443 上配置的 HTTPS 网关，而无需存储个人 API 密钥。对于该端点，委托身份优先于沙箱提供的凭据。* **设置** > **实例**中的图表说明阐明了内存使用情况、查询内存、后台处理和 API 请求计数。基础图表数据未改变。
* Terraform 管理的 OAuth 连接支持在无需浏览器授权的情况下为基于应用程序的身份验证授予客户端凭据。当省略凭证字段时，托管工具配置文件凭证可以在应用期间完成此身份验证。
* 除了授权代码连接之外，MCP 服务器还接受使用 OAuth 客户端凭据的手动代理身份验证连接。客户端凭据令牌可以由配置文件、代理和工作区凭据持有，但不能由个人用户持有。
* 调用者提供的 `run_agent_identifier` 值在图形设置或执行之前被保留和删除。配置了代理身份验证的部署会根据已验证的身份令牌填充此元数据字段，并在身份验证报告代理已禁用时拒绝新的运行。
* 在自托管部署中使用服务密钥解析用户信息时，会显示代理所有者和评估者创建者名称。* 委托沙箱可以通过根据受信任的发行者发布的公钥验证断言，在没有本地签名密钥的情况下进行身份验证，默认情况下使用 `<OAUTH_AS_ISSUER>/.well-known/jwks.json`。设置 `LANGSMITH_TRUSTED_JWKS_URL` 使用单独的受信任 HTTPS 密钥端点。
* 任务集和模拟运行需要任务集代理角色才能启动。在升级之前应用添加此角色的数据库迁移。
* 数据库分区引导不再因循环导入而在迁移后失败。
* 反馈创建接受 `start_time` 中的数字纪元时间戳，允许 JavaScript SDK 反馈写入成功，而不是返回 `400 Invalid feedback request`。
* 具有 `match_paths` 的沙箱出口代理规则不再附加凭据或重写非规范路径的目标，从而防止路径遍历和编码路径变体绕过路径限制。没有 `match_paths` 的规则继续适用于所有路径。
* 超过 36,500 天的长期保留设置在启动时验证失败，而不是导致保留保存稍后失败。这适用于 `LONGLIVED_TTL_ALLOWED_DAYS` 和 `TRACE_TIER_TTL_DURATION_SEC_MAP` 中的长期持续时间，同时仍然支持 36,500 天（3,153,600,000 秒）。* 批量导出可恢复重试期间搁浅的分区作业，防止受影响的导出继续停留在**运行**状态，直到超时。恢复的作业将从其保存的进度中恢复并保留其重试计数。
* `/me`工具包中的列出或搜索工具不再等待未连接服务器上的凭据设置，从而减少了响应时间。连接到工具仍会设置凭据并返回验证 URL。
* 运行创建重试同一线程上的简短锁争用，减少排队后续操作时的间歇性故障。如果三次尝试后争用仍然存在，则请求将返回 HTTP 503 而不是 HTTP 500。
* 代码评估器跟踪包括其 Python 或 JavaScript 语言，并在跟踪视图、**字段** 和 **附加字段** 中显示带有语法突出显示和保留格式的源代码，而不是将其解释为 Markdown。运行搜索还会突出显示代码中的匹配项。
* 您可以使用现有的凭据和权限通过 MCP 列出、查看、创建、更新、删除和测试警报规则。设置规则后，Slack 警报通知还会显示规则的描述。* **Home** 在跟踪项目加载失败时显示可重试错误，而不是错误地提示您发送第一个跟踪。入职期间组织创建失败以及代理概述上的代理加载失败也提供了 **重试** 操作。
* 回归检测会检查指标峰值处的跟踪，以验证其原因，并避免在指标恢复正常而更改仍处于部署状态时归咎于已部署的更改。
* 支持运行 LangGraph 1.2.15 或更高版本的 PostgreSQL 部署，在关闭期间协作耗尽正在进行的运行，并默认从检查点恢复它们。
* MCP工具`list_datasets`、`list_projects`、`list_experiments`和`list_prompt_commits`支持`page_size`和`cursor`的光标分页，数据集和实验列表返回`{items, next_cursor}`，项目列表返回`{projects, next_cursor}`。按数据集名称进行的实验过滤有效，旧实验不再被错误地列为项目。
* CLI 的 `evaluator rule list` 命令支持使用 `--limit`/`-n` 和 `--cursor` 分页，以及使用 `--name-contains` 和 `--type project|dataset` 进行过滤。 JSON 输出仍然是一个普通数组，除非提供 `--cursor`，在这种情况下它包括规则和游标。* 自定义角色需要 `user-groups:*` 权限而不是 `teams:*`，保存的网关跟踪过滤器必须使用 `gateway.user_group_ids` 而不是 `gateway.team_ids`，并且网关策略拒绝 `team_id` 匹配器。 `X-LangSmith-Team-Tags` 标头和 `ls_team:` 标签前缀不再应用用户组标记，升级迁移会短暂锁定用户组表，并且当新旧 Pod 一起运行时，支出计数器可能会低估。
* 沙箱网络历史记录捕获支持每个主机每个租户最多 256 个虚拟机，以及每个主机 512 个虚拟机（从 16 个到 128 个），减少了繁忙主机上丢失的网络历史记录。操作员可以使用 `SANDBOX_HOST_NETWORK_CAPTURE_MAX_TENANT_PRODUCERS` 和 `SANDBOX_HOST_NETWORK_CAPTURE_MAX_PRODUCERS` 调整这些限制。
* 当配置工作负载身份签名但禁用代理访问令牌时，AWS、Azure 和 GCP 工作负载身份令牌请求不再返回 HTTP 404。如果部署密钥缺少代理运行时绑定或 `agent-auth-credentials:use` 权限，请求这些令牌的部署将在启动时失败。
* 线程 TTL `keep_latest` 扫描并 `POST /threads/prune` 从支持修剪的自定义检查点中删除旧检查点。当不支持修剪或需要较旧的检查点来保留 DeltaChannel 状态时，会保留历史记录。* 托管工具包使用简短的、标识符安全的 ID 后缀来区分没有完整 UUID 的同名 MCP 服务器，这可能超出客户端名称限制或导致兼容性问题，而保存的工具包工具名称保持不变。如果您的客户端缓存旧的`/me`或连接工具名称，请再次列出工具。
* 如果未选择环境，则会针对具有多个环境的代理显示警报。按多个项目过滤工作区**警报**页面会显示来自任何选定项目的警报，而不是不返回任何结果。
* 运行删除端点对 `runs:delete` 实施项目级基于属性的访问控制 (ABAC) 拒绝策略，防止用户在策略拒绝该操作时删除运行。
* 运行超过每个操作内存限制的查询和统计请求将返回 HTTP 422，并指导缩小时间范围或简化查询，而不是 HTTP 429。由于缺少或无法识别原因而导致的资源耗尽错误将继续返回 HTTP 429。* 代理部署使用已安装的 Kubernetes pod 令牌来获取云凭据，并在每次凭据刷新时重新读取它以支持令牌轮换。当没有挂载 pod 令牌或者 LangSmith 拒绝 pod 令牌并且密钥可用时，部署将继续使用其部署密钥。
* 打开工作区会解析为**所有代理** URL，并选择匹配的侧边栏项目，同时保留查询参数、片段和记住的代理恢复。
* LangSmith 安装提供的音频附件会与播放速度控制、搜索和频道活动突出显示内联播放，而不是打开对话框。仅当您按下播放键时才加载音频，即使服务器不支持 HTTP Range 请求，搜索也能正常工作。
* 用户在创建不带监听器的 BYOC 部署时可以选择管理员批准的 Kubernetes 命名空间，并且命名空间创建后无法更改。当命名空间与安装命名空间不同时，部署详细信息会显示该命名空间。* 当 OAuth 提供程序拒绝带有 HTTP 400 和 `invalid_request` 的刷新令牌时，凭据需要重新连接，而不是反复因 HTTP 502 错误而失败。托管工具返回带有重新连接 URL 的 HTTP 428，以便用户可以恢复访问。
* 当客户端明确请求附件或内联处理时，沙盒文件下载保留原始文件名。自定义文件名覆盖被保留，并且 Unicode 和特殊字符被安全编码。
* 归档已完成的注释队列项目会删除待处理的审阅者分配，同时保留已完成的分配作为审阅历史记录。删除运行已过期的项目或清理项目也会删除其分配，从而防止过时的分配增加审阅者的待处理工作负载。
* 问题板 **概述** 在问题发生变化时立即计数更新。应用修复或示例后的状态更改和更新会刷新项目的所有问题列表。* 只读 MCP 工具提供编码代理报告，涵盖拉取请求结果、成本、线程和轮次使用情况，以及长达两周时间段内最昂贵的拉取请求。结果和使用情况报告支持按 LangSmith 用户、Git 用户、存储库或工具进行细分。

**下载 Helm 图表：** [⟦T616⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.7/langsmith-0.19.0-rc.7.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T617⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.9/langsmith-sandbox-0.18.0-rc.9.tgz)

**2026-11-22**

## langsmith-0.18.1

**LangSmith版本：** `0.18.2026112200`

* Docker Hub 映像包括无密钥 Sigstore/Cosign 签名和签名的 CycloneDX SBOM 证明，以便您可以验证映像真实性并检查软件组件。

**下载 Helm 图表：** [⟦T619⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.1/langsmith-0.18.1.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T620⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.1/langsmith-sandbox-0.18.1.tgz)

**2026-11-20**

## langsmith-0.18.0

**LangSmith版本：** `0.18.2026112100`

LangSmith v0.18 是自托管部署的推荐版本。它将工作区移动到新的代理平台界面，向 LLM Gateway 添加成本归因和策略跟踪，并为管理员提供自定义角色和更细粒度的权限。它还包括最新的安全修复程序。> [!警告]
>
> 升级前采取行动：现在需要 Blob 存储。查看下面的重大更改。

### 重大变更

* **需要 Blob 存储**：`config.blobStorage.enabled` 已删除，Blob 存储始终打开，并且没有它，LangSmith 服务将无法启动。如果您已在 `config.blobStorage` 下配置存储桶（S3 或 GCS）或容器 (Azure)，则不会发生任何变化。否则，Helm 图表会在集群中部署 RustFS（一个与 S3 兼容的存储）。对于生产，请在升级之前在 `config.blobStorage` 下配置 S3、GCS 或 Azure。从您的值中删除 `config.blobStorage.enabled: false`，否则图表将失败。请参阅[Blob storage](/langsmith/self-host-blob-storage)。
* 克隆仪表板需要 `charts:read` 和 `charts:create`。以前，只需要`charts:read`。
* 引擎修复分支以 `langsmith-engine/` 开头，而不是 `issues-agent/`。更新与旧前缀匹配的分支保护规则或自动化。* **SCIM 和 SSO 组同步按字母顺序解析多个组中的成员资格**：当用户属于在同一工作区中授予不同自定义角色的多个组时，LangSmith 会分配名称按字母顺序排在前面的自定义角色。以前，结果取决于 SCIM 的组创建顺序或 SSO 组同步的声明顺序，这可能不可控。升级后，您的角色分配可能会在下一次群组同步时发生更改。

### 弃用

* **Redis 集群通过一个端点进行连接**：将 `redis.external.connectionUrl` 设置为为集群拓扑提供服务的端点，例如 Memorystore 发现端点或 ElastiCache 配置端点。 LangSmith从中发现其他节点。节点 URI 和单独的集群密码已被弃用并在 v0.19 中得到支持。请参阅[Redis cluster](/langsmith/self-host-external-redis#redis-cluster)。

###代理平台体验* 升级后，工作区切换到新的座席平台界面，以[Agent Registry](/langsmith/agent-registry)为主页视图，这样您就可以在一处看到所有座席。
* 每个代理都有一个概述页面，链接其跟踪、评估、引擎和代理服务器部署。
* 现有的跟踪项目和实验会自动迁移。工作空间可以选择退出并保留经典体验。

### 代理服务器和托管代理

* 将 Python 和 TypeScript 托管代理部署到您自己的 LangSmith 实例，并在启用相应服务时提供连接、沙箱、计划和客户拥有的 Slack 应用程序。需要 MDA CLI 和 SDK v0.11 或更高版本。
* 将 Kubernetes 服务帐户和机密提供程序配置附加到代理服务器部署，以连接到外部机密管理器。通过 `config.deployment.extraManifestsEnabled` 选择加入。
* 自定义每个部署的 CPU 目标以及扩展和缩减行为，并为 API 服务器和队列工作人员提供单独的设置。通过 `config.deployment.scalingOverridesEnabled` 选择加入。

### 可观察性和评估* 配置每个项目的跟踪保留。通过 `config.ttl.perProjectRetention.enabled` 选择加入。
* 使用 [advanced code evaluators](/langsmith/advanced-code-evaluators) 中的公共包、外部 API 和工作区机密，运行时间更长，可进行更复杂的评估。
* 禁用每个工作区的新扩展跟踪保留和保留升级。
* 为您的组织设置一次模型价格，以便每个工作区的成本跟踪保持一致。

### 法学硕士网关

* 按自定义标题（例如团队、应用程序或成本中心）对 [LLM Gateway](/langsmith/llm-gateway) 支出进行分组。
* 查看哪些策略阻止了请求，并从网关使用情况深入到相应的跟踪。

### 工具网关

* 将 MCP 工具集中在 [Tool Gateway](/langsmith/tool-gateway) 中，通过工作区控件将工具捆绑到套件中、禁用服务器、拒绝工具或要求人机交互批准。
* 让代理代表用户（如他们自己）或与 [profiles](/langsmith/tool-gateway-identity#call-with-a-profile) 使用工具。

### 访问控制和安全

* 使用 [user groups](/langsmith/user-groups) 管理团队的用户权限和工作区成员资格。
* 直接或通过 SCIM 和 SSO 组同步分配自定义组织角色以实现精细访问控制。
* 创建只能发送跟踪的仅跟踪 API 密钥。

### 行政控制* 即使禁用用户组织创建，实例管理员也可以创建组织。
* 为新工作区配置组织范围内的默认每月跟踪限制。

### 沙箱

* 在自己的集群中运行沙箱，以将不受信任的代码与主 LangSmith 部署隔离。
* 通过您的公司 HTTP 代理发送沙箱出站流量，因此它遵循与基础设施的其余部分相同的网络策略。
* 使用 Entra ID 或 GCP IAM（而不是静态密码）对 Redis 进行身份验证。

### 车队企业控制

* 使用 `fleet.egressProxy.url` 通过公司 HTTPS 代理将队列流量路由到外部服务。
* 在带有 `fleet.agentAccessToken.enabled` 的 Fleet Pod 中使用经过签名的短期访问令牌。
* 管理员可以禁用每个座席的 Slack 应用程序并锁定或解锁座席。

### 史密斯数据库

* ClickHouse 支持在 v0.19 结束。如果您还没有，[migrate to SmithDB-backed SDK methods](/langsmith/smithdb-sdk-migration)。
* 新的压缩策略更加稳定并减少对象存储写入。
* 新的运行开始时间索引会在升级时自动回填。在回填期间使用索引的查询可能会返回错误。

升级前查看[upgrade guide](/langsmith/self-host-upgrades)。

**下载 Helm 图表：** [⟦T637⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0/langsmith-0.18.0.tgz)**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T638⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0/langsmith-sandbox-0.18.0.tgz)

**2026-11-20**

## langsmith-0.18.0-rc.87

**LangSmith 版本：** `0.18.31rc1`

* 此版本打包了与 langsmith-0.18.0-rc.84 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.84](#langsmith-0-18-0-rc-84) 发行说明。
* 工具网关的内置工具服务器通过`fleetToolServer.enabled`（默认：`true`）独立于 Fleet 进行部署，包括升级到没有 Fleet 的安装。设置 `fleetToolServer.enabled=false` 以阻止部署。

**下载 Helm 图表：** [⟦T643⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.87/langsmith-0.18.0-rc.87.tgz)

**沙盒运行时间图表，针对单独集群中的沙盒：** [⟦T644⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.9/langsmith-sandbox-0.18.0-rc.9.tgz)

**2026-11-20**

## langsmith-0.19.0-rc.6

**LangSmith版本：** `0.18.29rc1`

* 此版本打包了与 langsmith-0.18.0-rc.78 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.78](#langsmith-0-18-0-rc-78)发行说明。
* LangSmith 需要从 v0.18 开始的 blob 存储，而不是 v0.19。使用`config.blobStorage`配置您自己的存储或使用图表部署的`rustfs`。

**下载 Helm 图表：** [⟦T648⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.6/langsmith-0.19.0-rc.6.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T649⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.8/langsmith-sandbox-0.18.0-rc.8.tgz)

**2026-11-20**

## langsmith-0.16.56

**LangSmith版本：** `0.16.2026111900`* 自托管 Polly、Insights、Clio 和 Agent Builder 深层代理映像使用具有 glibc 2.44-r16 或更高版本的 Agent Server Wolfi 基础来修复 CVE-2026-84243。

* 修复了安全漏洞。有关详细信息，请参阅 CVE-2026-120415。

**下载 Helm 图表：** [⟦T651⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.56/langsmith-0.16.56.tgz)

**2026-11-20**

## langsmith-0.18.0-rc.86

**LangSmith版本：** `0.18.31rc1`

* 此版本打包了与 langsmith-0.18.0-rc.84 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.84](#langsmith-0-18-0-rc-84)发行说明。
* 需要 Blob 存储，`config.blobStorage.enabled` 不再控制其使用。删除`config.blobStorage.enabled`。
* 将 `config.blobStorage.external.enabled` 设置为 `true`、`config.blobStorage.bucketName` 或 `config.blobStorage.azureStorageContainerName` 选择外部存储并阻止 RustFS 部署。对于生产，请使用外部 S3、GCS 或 Azure 存储。
* 在未配置外部存储时，捆绑的 S3 兼容 RustFS 会自动部署。使用 `rustfs.name`、`images.rustfsImage`、`rustfs.containerPort` 和 `rustfs.bucketName` 自定义其名称、图像、端口和存储桶（默认：`langsmith`）。
* 使用 `rustfs.accessKey` 和 `rustfs.secretKey` 配置 RustFS 凭证。要使用现有密钥，请设置 `rustfs.existingSecretName` 并使用 `rustfs.accessKeySecretKey` 和 `rustfs.secretKeySecretKey` 选择密钥。* 为了在使用`config.existingSecretName`而不使用`config.apiKeySalt`时稳定的GitOps渲染，请设置`rustfs.secretKey`或`rustfs.existingSecretName`。否则，图表会重用已安装的密钥、从盐中派生密钥或生成随机密钥。
* RustFS 默认提供 `50Gi` 持久卷，禁用持久性会在 pod 重新启动时丢失存储的痕迹。使用 `rustfs.statefulSet.persistence.enabled`、`rustfs.statefulSet.persistence.size` 和 `rustfs.statefulSet.persistence.storageClassName` 自定义持久性。
* 通过`rustfs.statefulSet`定制RustFS工作负载，包括资源、探针、调度、更新策略、安全上下文以及附加容器或卷。
* RustFS 用户、组和文件系统组 ID 默认为 `10001`。在分配自己的 UID 的平台上，将 `rustfs.statefulSet.podSecurityContext.runAsUser`、`rustfs.statefulSet.podSecurityContext.runAsGroup` 和 `rustfs.statefulSet.podSecurityContext.fsGroup` 设置为 `null`。
* 当 pod 模板更改时，图表会重命名并重新运行自动存储桶创建作业。通过`rustfs.bucketJob`自定义存储桶创建。
* RustFS 默认为 ClusterIP 服务、禁用的 PDB 和不自动安装令牌的服务帐户。通过 `rustfs.service`、`rustfs.pdb` 和 `rustfs.serviceAccount` 配置网络、中断保护和服务帐户行为。

**下载 Helm 图表：** [⟦T687⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.86/langsmith-0.18.0-rc.86.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T688⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.9/langsmith-sandbox-0.18.0-rc.9.tgz)

**2026-11-20**

## langsmith-0.19.0-rc.5**LangSmith 版本：** `0.18.29rc1`

* 此版本打包了与 langsmith-0.18.0-rc.78 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.78](#langsmith-0-18-0-rc-78)发行说明。
* Blob 存储始终处于打开状态，并且将删除的 `config.blobStorage.enabled` 标志设置为 `false` 验证失败，除非启用 `config.skipValidation`。从您的值中删除 `config.blobStorage.enabled`。
* 外部存储通过`config.blobStorage.external.enabled`（默认`false`）选择或通过配置`config.blobStorage.bucketName`或`config.blobStorage.azureStorageContainerName`保留，而不是部署RustFS。对于外部存储，请将 `config.blobStorage.engine` 设置为 `S3`、`GCS` 或 `Azure`，并为 S3/GCS 提供 `config.blobStorage.bucketName` 或为 Azure 提供`config.blobStorage.azureStorageContainerName`，以通过引擎和存储桶/容器验证。
* 捆绑存储支持通过`rustfs.name`、`rustfs.bucketName`（默认`langsmith`）、`rustfs.containerPort`（默认`9000`）、`images.rustfsImage.repository`、`images.rustfsImage.pullPolicy`进行配置。建议将外部 S3、GCS 或 Azure 存储用于生产。
* RustFS 通过 `rustfs.accessKey` 和 `rustfs.secretKey` 或通过 `rustfs.existingSecretName` 接受凭证，并使用由 `rustfs.accessKeySecretKey` 和 `rustfs.secretKeySecretKey` 选择的凭证密钥，而空的 `rustfs.secretKey` 会重用已安装的密钥或从 `config.apiKeySalt` 派生密钥。为了使用 `config.existingSecretName` 且没有显式盐的稳定离线/GitOps 渲染，请设置 `rustfs.secretKey` 或 `rustfs.existingSecretName` 以避免在每次渲染时生成新的随机密钥。* RustFS 持久性可通过 `rustfs.statefulSet.persistence.enabled`（默认 `true`）、`rustfs.statefulSet.persistence.size`（默认 `50Gi`）、`rustfs.statefulSet.persistence.storageClassName` 和 `rustfs.statefulSet.persistentVolumeClaimRetentionPolicy` 进行配置。禁用持久性会在 Pod 重新启动时丢失存储的跟踪。
* RustFS 工作负载元数据和推出行为可通过 `rustfs.statefulSet.priorityClassName`、`rustfs.statefulSet.updateStrategy`、`rustfs.statefulSet.labels`、`rustfs.statefulSet.annotations`、`rustfs.statefulSet.lifecycle` 和 `rustfs.statefulSet.terminationGracePeriodSeconds`（默认`30`）进行配置。
* RustFS 安全性可通过 `rustfs.statefulSet.podSecurityContext` 和 `rustfs.statefulSet.securityContext` 配置，默认 UID/GID `10001`、非 root 执行和文件系统组 `10001`。在分配 ID 的平台上，您可能需要将 `rustfs.statefulSet.podSecurityContext.runAsUser`、`rustfs.statefulSet.podSecurityContext.runAsGroup` 和 `rustfs.statefulSet.podSecurityContext.fsGroup` 设置为 `null`。
* RustFS资源和健康检查可通过`rustfs.statefulSet.resources`、`rustfs.statefulSet.startupProbe`、`rustfs.statefulSet.readinessProbe`和`rustfs.statefulSet.livenessProbe`进行配置。默认请求为 `500m` CPU 和 `1Gi` 内存，默认限制为 `2` CPU 和 `4Gi` 内存。
* RustFS pod 支持通过 `rustfs.statefulSet.command`、`rustfs.statefulSet.extraContainerConfig`、`rustfs.statefulSet.extraEnv`、`rustfs.statefulSet.sidecars`、`rustfs.statefulSet.initContainers`、`rustfs.statefulSet.volumes` 和 `rustfs.statefulSet.volumeMounts` 进行扩展。
* RustFS 放置可通过 `rustfs.statefulSet.nodeSelector`、`rustfs.statefulSet.tolerations`、`rustfs.statefulSet.topologySpreadConstraints` 和 `rustfs.statefulSet.affinity` 进行配置。
* 可通过 `rustfs.bucketJob.labels`、`rustfs.bucketJob.annotations`、`rustfs.bucketJob.priorityClassName`、`rustfs.bucketJob.podSecurityContext`、`rustfs.bucketJob.securityContext`、`rustfs.bucketJob.resources` 和 `rustfs.bucketJob.backoffLimit`（默认`10`）自定义存储桶创建。该作业使用只读根文件系统，并在其 pod 模板更改时收到新名称，因此升级后重新运行它。* Bucket Job支持通过`rustfs.bucketJob.extraEnv`、`rustfs.bucketJob.initContainers`、`rustfs.bucketJob.volumes`、`rustfs.bucketJob.volumeMounts`、`rustfs.bucketJob.nodeSelector`、`rustfs.bucketJob.tolerations`、`rustfs.bucketJob.affinity`进行扩展和调度。
* 可选的 RustFS 中断预算可通过 `rustfs.pdb.enabled`（默认 `false`）获得，并通过 `rustfs.pdb.minAvailable`（默认 `1`）、`rustfs.pdb.labels` 和 `rustfs.pdb.annotations` 进行配置。
* RustFS 网络可通过 `rustfs.service.type`（默认 `ClusterIP`）、`rustfs.service.port`（默认 `9000`）、`rustfs.service.labels`、`rustfs.service.annotations`、`rustfs.service.loadBalancerSourceRanges` 和 `rustfs.service.loadBalancerIP` 进行配置。
* RustFS ServiceAccount 可通过 `rustfs.serviceAccount.create`（默认为 `true`）、`rustfs.serviceAccount.name`、`rustfs.serviceAccount.labels`、`rustfs.serviceAccount.annotations` 和 `rustfs.serviceAccount.automountServiceAccountToken`（默认为 `false`）进行配置。

**下载 Helm 图表：** [⟦T797⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.5/langsmith-0.19.0-rc.5.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T798⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.8/langsmith-sandbox-0.18.0-rc.8.tgz)

**2026-11-19**

## langsmith-0.19.0-rc.4

**LangSmith 版本：** `0.18.29rc1`

* 此版本打包了与 langsmith-0.18.0-rc.78 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.78](#langsmith-0-18-0-rc-78)发行说明。
* 内置工具网关工具服务器独立于 Fleet 进行部署，包括在升级期间，因为 `fleetToolServer.enabled` 默认为 `true`。设置 `fleetToolServer.enabled=false` 将其禁用。

**下载 Helm 图表：** [⟦T803⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.4/langsmith-0.19.0-rc.4.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T804⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.8/langsmith-sandbox-0.18.0-rc.8.tgz)

**2026-11-19**

## langsmith-0.16.55**LangSmith版本：** `0.16.2026111700`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T806⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.55/langsmith-0.16.55.tgz)

**2026-11-19**

## langsmith-0.18.0-rc.85

**LangSmith版本：** `0.18.31rc1`

* 此版本打包了与 langsmith-0.18.0-rc.84 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.84](#langsmith-0-18-0-rc-84)发行说明。
* 使用 `config.customAnnouncement.message` 和可选设置 `config.customAnnouncement.title`、`config.customAnnouncement.linkUrl`（HTTP 或 HTTPS）和 `config.customAnnouncement.linkLabel`（默认为“了解更多”）配置可关闭的站点范围横幅。将消息留空以隐藏横幅。

**下载 Helm 图表：** [⟦T812⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.85/langsmith-0.18.0-rc.85.tgz)

**沙盒运行时间图表，针对单独集群中的沙盒：** [⟦T813⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.9/langsmith-sandbox-0.18.0-rc.9.tgz)

**2026-11-19**

## langsmith-0.19.0-rc.3

**LangSmith版本：** `0.18.29rc1`

* 此版本打包了与 langsmith-0.18.0-rc.78 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.78](#langsmith-0-18-0-rc-78)发行说明。
* 设置 `config.customAnnouncement.message` 在每个页面上显示可关闭的横幅。 （可选）设置 `config.customAnnouncement.title`、`config.customAnnouncement.linkUrl` (HTTP/HTTPS) 和 `config.customAnnouncement.linkLabel`（默认为“了解更多”）。
* 在设置`clickhouse.enabled=false`之前，请保持ClickHouse处于启用状态，并在`commonEnv`中设置`CLICKHOUSE_QUERY_ENABLED=false`。等到 **设置** > **实例** 显示 7 天没有读取。

**下载 Helm 图表：** [⟦T822⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.3/langsmith-0.19.0-rc.3.tgz)**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T823⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.8/langsmith-sandbox-0.18.0-rc.8.tgz)

**2026-11-19**

## langsmith-0.18.0-rc.84

**LangSmith版本：** `0.18.31rc1`

* 重大更改：在网关跟踪元数据中，将 `/api/v1/platform/orgs/current/teams` 替换为 `/api/v1/platform/orgs/current/user-groups`，将 `teams:*` 权限替换为 `user-groups:*`，删除不受支持的 `X-LangSmith-Team-Tags` 标头和 `ls_team:` 标签，并将 `gateway.team_ids` 替换为 `gateway.user_group_ids`。当缓存的授权条目过期时，从早期 0.18 候选版本进行的就地升级可能会暂时失去通过用户组授予的角色。

* 图表中的平均延迟对 ClickHouse 支持的数据使用毫秒精度，避免因计算秒边界而导致平均值不准确。

* 批量运行删除适用于具有不受限制的项目访问权限的用户的自托管安装。受项目访问策略约束的用户在尝试批量删除时会收到 HTTP 403 响应。

* 已弃用的 API 使用情况 CSV 导出和发送给 API 密钥所有者的消息包括 7 天使用窗口内每个已弃用端点的每个密钥的调用计数。

* 从**构建**页面创建的代理将显示在注册表中，并在自托管安装的 Studio 中打开。他们的踪迹会进入每个特工自己的项目。* 默认情况下会捕获沙箱命令和网络历史记录，并在沙箱停止后仍可供授权用户读取，无需选择登录。

* 自托管运营商可以通过在前端设置`VITE_CUSTOM_ANNOUNCEMENT_*`环境变量来显示自定义公告横幅。该横幅支持在新选项卡中打开的可选链接，并在页面重新加载时记住关闭。

* 当 ClickHouse 禁用时，数据集示例源运行查找无需提供开始时间即可工作。不支持的必需查找会返回 HTTP 501，而可选的来源丰富在不可用时会被跳过。

* Claude 代码通过保存的 Azure Foundry 配置向非OpenAI 模型发出请求，忽略不受支持的 `safety_identifier` 参数，从而防止 HTTP 400 错误。

* 默认情况下，为自托管部署（包括现有组织）启用用户组，无需迁移或数据库更新。要保持它们禁用，请在部署级别显式设置 `DEFAULT_ORG_FEATURE_CAN_USE_TEAMS=false`。* LangSmith 网关始终显示**策略**选项卡，并使用紧凑的窗格来编辑策略。旧版**成本控制**、**速率限制**和**数据策略**链接继续工作并保留查询参数。

* 使用情况图表按月加载数据，其工具提示显示在设置对话框上方，而不是隐藏在其后面。

* 当许多策略副本匹配时，搜索 LangSmith 网关策略保持响应，并使用 **加载更多** 将匹配副本加载到页面中。

* 没有侦听器工作线程的自托管安装支持从使用 Helm 值 `config.deployment.namespaces` 配置的允许列表中的 **部署详细信息** 中选择部署的 Kubernetes 命名空间。命名空间冲突检查涵盖安装中的所有工作区。

* **警报** 选项卡通过匹配任何选定的项目而不是要求在所有选定的项目之间进行匹配来显示具有多个环境的代理的警报。

* 用户组管理提供单独的 **成员**、**工作区** 和 **访问策略** 选项卡以及计数。成员分页、成员来源标签和可搜索添加控件使大型群组更易于管理。* 即使启用了访问委派但缺少 HTTPS 端点或签名配置，评估程序也会在自托管安装上运行。它们会在没有委派 LangSmith 访问权限的情况下恢复运行，同时保留工作区秘密访问限制。

* LangSmith 网关后备路由可了解哪些模型处于冷却状态并默认避开它们，包括在自托管安装中。设置`GATEWAY_COOLDOWN_LEARN_ENABLED=false`或`GATEWAY_COOLDOWN_ENFORCE_ENABLED=false`以独立禁用学习或强制。

* 历史代币统计数据使可用代币计数在长达 30 天内保持可见，而不是在 14 天后消失。

* **设置** > **实例** 显示 ClickHouse 读取活动、包含建议后续步骤的状态徽章以及已弃用的 API 调用程序，以帮助管理员确定何时可以安全关闭 ClickHouse。管理员还可以复制读取报告。

* 修复了安全漏洞。有关详细信息，请参阅 CVE-2026-120415。

**下载 Helm 图表：** [⟦T839⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.84/langsmith-0.18.0-rc.84.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T840⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.9/langsmith-sandbox-0.18.0-rc.9.tgz)

**2026-11-18**

## langsmith-0.18.0-rc.83

**LangSmith版本：** `0.18.29rc1`* 此版本打包了与 langsmith-0.18.0-rc.78 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.78](#langsmith-0-18-0-rc-78)发行说明。
* 设置 `config.deployment.namespaces` （默认值：`{}`）将工作区 ID 映射到其 LangSmith 部署的现有命名空间。设置此映射后，图表将授予部署访问权限并扩展`operator.watchNamespaces`。
* 使用`config.deployment.namespaces`时启用`gateway.enabled`或`istioGateway.enabled`。配置 Gateway API 网关以允许来自这些命名空间的路由。
* 创建`config.deployment.namespaces`中列出的命名空间以及每个命名空间中由`images.imagePullSecrets`命名的任何Secret。该图表既不创建名称空间，也不创建 Secret。
* 将`config.deployment.namespaces`中的每个命名空间仅分配给一个工作空间，并避免使用系统命名空间。从映射中删除命名空间之前先删除它的部署。

**下载 Helm 图表：** [⟦T851⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.83/langsmith-0.18.0-rc.83.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T852⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.8/langsmith-sandbox-0.18.0-rc.8.tgz)

**2026-11-18**

## langsmith-0.19.0-rc.2

**LangSmith版本：** `0.18.29rc1`* 此版本打包了与 langsmith-0.18.0-rc.78 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.78](#langsmith-0-18-0-rc-78)发行说明。
* 设置 `config.deployment.namespaces` 将工作区 ID 映射到LangSmith 部署的预先存在的命名空间。该图表授予部署对这些命名空间的访问权限，并将它们添加到 `operator.watchNamespaces`。
* 启用`gateway.enabled`或`istioGateway.enabled`以使用`config.deployment.namespaces`。网关 API 网关必须允许来自映射的命名空间的路由。
* 将`config.deployment.namespaces`中的每个命名空间仅分配给一个工作空间，并避免使用系统命名空间。即使跳过可选验证，系统命名空间也会被拒绝。
* 使用`images.imagePullSecrets`时，在每个映射的命名空间中创建匹配的拉取Secret。该图表既不创建命名空间，也不拉取 Secret。
* 在从 `config.deployment.namespaces` 中删除命名空间之前先删除它的部署。

**下载 Helm 图表：** [⟦T862⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.2/langsmith-0.19.0-rc.2.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T863⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.8/langsmith-sandbox-0.18.0-rc.8.tgz)

**2026-11-18**

## langsmith-0.17.61

**LangSmith版本：** `0.17.2026111801`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T865⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.61/langsmith-0.17.61.tgz)

**2026-11-18**

## langsmith-0.17.60

**LangSmith 版本：** `0.17.2026111800`* 此版本包含与 langsmith-0.17.59 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.59](#langsmith-0-17-59)发行说明。

**下载 Helm 图表：** [⟦T867⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.60/langsmith-0.17.60.tgz)

**2026-11-18**

## langsmith-0.16.54

**LangSmith版本：** `0.16.2026111600`

* 此版本打包了与 langsmith-0.16.53 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.16.53](#langsmith-0-16-53)发行说明。

**下载 Helm 图表：** [⟦T869⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.54/langsmith-0.16.54.tgz)

**2026-11-18**

## langsmith-0.18.0-rc.82

**LangSmith 版本：** `0.18.29rc1`

* 此版本打包了与 langsmith-0.18.0-rc.78 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.78](#langsmith-0-18-0-rc-78)发行说明。

**下载 Helm 图表：** [⟦T871⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.82/langsmith-0.18.0-rc.82.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T872⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.8/langsmith-sandbox-0.18.0-rc.8.tgz)

**2026-11-18**

## langsmith-0.17.59

**LangSmith版本：** `0.17.2026111800`

* ClickHouse 部署上的平均延迟图表和警报预览使用毫秒精度，因此以小数秒持续时间运行不会再导致平均值过高。

**下载 Helm 图表：** [⟦T874⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.59/langsmith-0.17.59.tgz)

**2026-11-18**

## langsmith-0.19.0-rc.1

**LangSmith 版本：** `0.18.29rc1`

* 此版本打包了与 langsmith-0.18.0-rc.78 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.78](#langsmith-0-18-0-rc-78)发行说明。**下载 Helm 图表：** [⟦T876⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.19.0-rc.1/langsmith-0.19.0-rc.1.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T877⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.8/langsmith-sandbox-0.18.0-rc.8.tgz)

**2026-11-17**

## langsmith-0.18.0-rc.81

**LangSmith版本：** `0.18.29rc1`

* 此版本打包了与 langsmith-0.18.0-rc.78 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.78](#langsmith-0-18-0-rc-78)发行说明。
* `fleet.agentAccessToken.enabled` 自动将平台后端的 `MANAGED_TOOLS_ENDPOINT` 设置为受众 Fleet 请求，允许工具网关验证 Fleet 的代理访问令牌。

**下载 Helm 图表：** [⟦T881⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.81/langsmith-0.18.0-rc.81.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T882⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.8/langsmith-sandbox-0.18.0-rc.8.tgz)

**2026-11-17**

## langsmith-0.17.58

**LangSmith版本：** `0.17.2026111700`

* 此版本包含与 langsmith-0.17.57 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.57](#langsmith-0-17-57)发行说明。

**下载 Helm 图表：** [⟦T884⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.58/langsmith-0.17.58.tgz)

**2026-11-17**

## langsmith-0.18.0-rc.80

**LangSmith版本：** `0.18.29rc1`

* 此版本包含与 langsmith-0.18.0-rc.78 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.78](#langsmith-0-18-0-rc-78)发行说明。

**下载 Helm 图表：** [⟦T886⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.80/langsmith-0.18.0-rc.80.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T887⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.8/langsmith-sandbox-0.18.0-rc.8.tgz)

**2026-11-17**

## langsmith-0.17.57**LangSmith 版本：** `0.17.2026111700`

* 跟踪消息视图显示使用 LangChain 的 Anthropic 聊天模型和 LangChain 序列化输入的运行，而不返回错误。

**下载 Helm 图表：** [⟦T889⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.57/langsmith-0.17.57.tgz)

**2026-11-17**

## langsmith-0.16.53

**LangSmith版本：** `0.16.2026111600`

* 使用独立 Redis 时，LangSmith 自动恢复出队中断后卡住的排队后台作业。这可以防止新修订版部署停滞并消除手动 Redis 清理的需要。

**下载 Helm 图表：** [⟦T891⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.53/langsmith-0.16.53.tgz)

**2026-11-16**

## langsmith-0.17.56

**LangSmith版本：** `0.17.2026111600`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T893⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.56/langsmith-0.17.56.tgz)

**2026-11-16**

## langsmith-0.18.0-rc.79

**LangSmith版本：** `0.18.29rc1`

* 此版本打包了与 langsmith-0.18.0-rc.78 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.78](#langsmith-0-18-0-rc-78)发行说明。
* 将`config.ttl.longlivedAllowedDays`条目设置为最多36500天，将`config.ttl.ttl_period_seconds.longlived`设置为最多3153600000秒。如果超出任一限制，图表渲染就会失败。

**下载 Helm 图表：** [⟦T897⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.79/langsmith-0.18.0-rc.79.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T898⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.8/langsmith-sandbox-0.18.0-rc.8.tgz)

**2026-11-16**

## langsmith-0.17.55**LangSmith 版本：** `0.17.77`

* 此版本包含与 langsmith-0.17.54 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.54](#langsmith-0-17-54)发行说明。

**下载 Helm 图表：** [⟦T900⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.55/langsmith-0.17.55.tgz)

**2026-11-14**

## langsmith-0.16.52

**LangSmith 版本：** `0.16.2026111400`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T902⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.52/langsmith-0.16.52.tgz)

**2026-11-14**

## langsmith-0.18.0-rc.78

**LangSmith 版本：** `0.18.29rc1`

* 当新旧组件一起运行时，身份验证和 **用户组** 以及基于属性的访问控制设置页面在滚动升级期间起作用。
* 不带侦听器的分割平面 BYOC 部署通过 `source_config.k8s_namespace` 支持不可变的 Kubernetes 命名空间，受 `HOST_BYOC_DEPLOYMENT_NAMESPACES` 中的工作空间允许列表限制，省略时使用安装命名空间。在启用此设置之前，请升级所有组件并配置所需的命名空间 RBAC。
* 来自事件流 API 的重播事件保留其原始时间戳，因此迟到或重新连接的订阅者会看到与实时订阅者相同的事件时间。* **设置** > **实例** 显示跟踪摄取和读取的 API 请求率和 p50/p99 延迟，无论存储后端如何。管理员可以使用 7 天视图来比较存储迁移前后的性能。
* 删除线程会触发对其执行沙箱的尽力清理，包括当 TTL 过期或辅助删除删除线程时。如果运行仍在使用沙箱，则清理会等到运行停止后 60 秒。
* **工具**页面不再返回 `401` 错误或使用基于会话的 OIDC 身份验证在自托管安装中注销用户。
* 自托管安装可以在 0.18 版本系列期间通过设置 `FLEET_MANAGED_TOOLS_MIGRATION_ENABLED` 选择加入托管工具凭据迁移。在升级到 0.19 之前启用迁移并完成所需的回填。

**下载 Helm 图表：** [⟦T908⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.78/langsmith-0.18.0-rc.78.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T909⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.8/langsmith-sandbox-0.18.0-rc.8.tgz)

**2026-11-14**

## langsmith-0.18.0-rc.77

**LangSmith版本：** `0.18.26rc1`* 此版本打包了与 langsmith-0.18.0-rc.72 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.72](#langsmith-0-18-0-rc-72)发行说明。
* Insights 最多需要五分钟才能启动。 `engineInsightsAgent` 下的两个启动探测默认为 30 次失败检查，而不是 6 次，间隔时间为 10 秒。

**下载 Helm 图表：** [⟦T912⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.77/langsmith-0.18.0-rc.77.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T913⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.7/langsmith-sandbox-0.18.0-rc.7.tgz)

**2026-11-13**

## langsmith-0.18.0-rc.76

**LangSmith 版本：** `0.18.26rc1`

* 此版本打包了与 langsmith-0.18.0-rc.72 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.72](#langsmith-0-18-0-rc-72)发行说明。
* 将删除的 `fleet.agentAccessToken.signingJwks` 设置替换为 `config.signingJwks` 中索引 0 后的 RSA 私钥。如果您使用外部 Secret，请将密钥从 `agent_access_token_signing_jwks` 移至 `langsmith_signing_jwks`。
* 在索引 0 处使用 Ed25519/OKP 密钥配置`config.signingJwks`，然后使用至少 2048 位的 RS256 的 RSA 密钥。第一个 RSA 密钥对工作负载身份和代理访问令牌进行签名。
* 启用 `fleet.agentAccessToken.enabled` 时，在 `config.signingJwks` 中设置`config.hostname` 和合格的 RSA 密钥。

**下载 Helm 图表：** [⟦T923⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.76/langsmith-0.18.0-rc.76.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T924⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.7/langsmith-sandbox-0.18.0-rc.7.tgz)

**2026-11-13**

## langsmith-0.18.0-rc.75**LangSmith版本：** `0.18.26rc1`

* 此版本打包了与 langsmith-0.18.0-rc.72 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.72](#langsmith-0-18-0-rc-72)发行说明。
* 通过 `config.ttl.perProjectRetention.enabled` 可以选择加入每个项目跟踪保留（默认值：`false`）。要使用它，请启用 TTL 并将 `appVersion` 设置为 `0.18.22rc1` 或更高版本。

**下载 Helm 图表：** [⟦T930⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.75/langsmith-0.18.0-rc.75.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T931⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.7/langsmith-sandbox-0.18.0-rc.7.tgz)

**2026-11-13**

## langsmith-0.17.54

**LangSmith 版本：** `0.17.77`

* 自托管 Fleet 可以通过代理的**通道**设置中的共享 Slack 应用程序连接 Slack 通道。为了防止用户创建自定义 Slack 应用程序而不影响现有自定义应用程序，请在 Helm 值中将 `FF_CUSTOM_SLACK_APPS_DISABLED=true` 添加到 `commonEnv`。有关设置步骤，请参阅[Connect the shared Slack app](/langsmith/fleet/slack-app#connect-the-shared-slack-app)。

**下载 Helm 图表：** [⟦T935⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.54/langsmith-0.17.54.tgz)

**2026-11-13**

## langsmith-0.18.0-rc.74

**LangSmith 版本：** `0.18.26rc1`* 此版本打包了与 langsmith-0.18.0-rc.72 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.72](#langsmith-0-18-0-rc-72)发行说明。
* 默认的集群内 ClickHouse 镜像现在为 `26.3.62.3` (26.3 LTS)，取代了`25.12`，后者不再接收安全修复程序。如果您固定`images.clickhouseImage.tag`或使用外部ClickHouse，此更改不会影响您。

**下载 Helm 图表：** [⟦T940⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.74/langsmith-0.18.0-rc.74.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T941⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.7/langsmith-sandbox-0.18.0-rc.7.tgz)

**2026-11-12**

## langsmith-0.17.53

**LangSmith 版本：** `0.17.76`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T943⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.53/langsmith-0.17.53.tgz)

**2026-11-12**

## langsmith-0.17.52

**LangSmith 版本：** `0.17.75`

* 当跟踪运行请求失败或未返回选定的运行时，运行详细信息页面不再卡住加载。

* 沙箱主机映像使用 CVE-2026-122192 (GHSA-48ww-rqpp-2mgm) 的上游修复构建 Firecracker。这可以防止沙箱内的 root 在内存丢弃失败后读取或修改 Firecracker 进程内存。

* 修复了安全漏洞。有关详细信息，请参阅 CVE-2026-122192。

**下载 Helm 图表：** [⟦T945⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.52/langsmith-0.17.52.tgz)

**2026-11-12**

## langsmith-0.18.0-rc.73**LangSmith 版本：** `0.18.26rc1`

* 此版本打包了与 langsmith-0.18.0-rc.72 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的 [langsmith-0.18.0-rc.72](#langsmith-0-18-0-rc-72) 发行说明。
* 对 `/api/v1/workspaces/current/deprecated-api-usage` 的请求路由至平台后端，无论是否带有 `config.basePath`。所有其他 `/api/v1/workspaces/` 路线仍保留在后端。

**下载 Helm 图表：** [⟦T950⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.73/langsmith-0.18.0-rc.73.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T951⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.7/langsmith-sandbox-0.18.0-rc.7.tgz)

**2026-11-12**

## langsmith-0.18.0-rc.72

**LangSmith版本：** `0.18.26rc1`* 部署在 Python 代理服务器上的 JavaScript 图形工厂接收第二个运行时参数，其中包含访问和执行上下文，与 JavaScript 代理服务器匹配。这可以防止依赖运行时数据的工厂部署失败，并使仅接受 `config` 的工厂不受影响。
* 编码代理概述的工作类型成本细目与所选时间范围内的 LLM 成本卡相匹配，从而消除了虚增的成本数字。
* Coding Agent 概览上的分组指标在所选日期范围内显示为每组一个水平条，而不是时间序列。分组合并率和每个合并 PR 的成本使用全范围而不是平均每日值，而未分组图表保持不变。
* Agent Server 映像捆绑 Datadog init 1.11.4 以解决易受攻击的依赖项。
* 当服务器和 Node.js 运行时都支持时，JavaScript SDK 使用 Zstandard 压缩排队的跟踪上传，否则保留现有的压缩行为。设置 `LANGSMITH_RUN_COMPRESSION_LEVEL` 和 `LANGSMITH_RUN_COMPRESSION_WINDOW_LOG` 来调整压缩，请注意，较大的窗口会增加每次上传的服务器内存使用量。* 当禁用内容捕获或在每月配额拒绝后以仅元数据模式重试导出时，网关跟踪会忽略提供商错误文本。跟踪仍然记录错误状态，而不保留敏感的提供程序响应文本。
* `lifecycle` 模式下的线程流发出 `interrupts` 事件，以便客户端可以看到另一个客户端应答的中断。使用 `Last-Event-ID` 恢复的流也会重播使用 `stream_resumable` 创建的运行的这些事件。
* 即使线程有挂起的中断，从带有 `run.start` 的检查点分叉也会启动新的运行。这可以防止消息编辑被丢弃或分叉被拒绝作为不明确的中断响应。
* 服务器自动将Go软内存限制设置为容器内存限制的90%。这会更早地触发垃圾收集，并降低模型响应缓慢期间出现内存不足故障的风险。
* 您可以通过`GET /v1/platform/agent-runtimes/{id}`检索代理运行时详细信息，并在运行时源之间提供一致的响应。代理查找支持`include=runtime_bindings`来发现运行时ID。* 反馈类别列表在编辑器内滚动，因此**添加类别**和**保存**仍然可访问，包括在短屏幕上。新添加的类别标签获得焦点并自动滚动到视图中。
* Slack 用户在需要批准的更改（包括创建数据集和添加示例）之前会收到私人**确认**或**取消**提示。在等待批准时再次提及机器人会在处理新请求之前取消待处理的更改。
* Go API请求可以在没有授权失败的情况下查找项目部署。自托管安装必须升级到包含此修复程序的版本，然后才能采用 v2 会话 `PATCH`。
* 线程搜索和计数端点接受 `state_updated_after` （包含）和 `state_updated_before` （不包含）过滤器，以根据线程状态上次更改的时间查找线程。这些过滤器忽略仅元数据和仅状态更改，并回退到没有状态更新时间戳的旧线程的线程的上次更新时间。* 服务器在启动之前等待待处理的数据库迁移，并且并发索引构建不再因为一秒锁定超时而失败。如果您使用的启动探测超时短于新的 `STARTUP_TIMEOUT_SECONDS` 默认值 270 秒，请将 `STARTUP_TIMEOUT_SECONDS` 设置为低于该超时。
* 恢复运行的事件流会批量重播存储的事件，防止长时间重播导致其他客户端的 Redis 停顿。重播包含事件，无论其字段在存储中的排序方式如何。
* 会话中加载的工具（例如由 Claude Code 添加的工具）可用于其提供者不支持有序工具添加的模型，而不是被默默地忽略。这些工具是预先声明的，因此它们的可用性不再遵循对话中的激活顺序。
* 页面标题中带有标签的 **聊天** 按钮取代了浮动启动器，使页面内容保持畅通无阻。单击它会打开对话并让作曲家集中注意力，而无需提交建议的提示。* 编码代理概述使用单独的美元轴显示成本以及线程数和每个线程的成本以及每个线程的转数。按模型过滤时会忽略每个线程的成本，按分组拆分图表时会忽略成本线。
* CLI 配置文件可以使用 `profile create --keychain` 或 `LANGSMITH_SECRET_STORE=keychain` 在操作系统钥匙串中存储 API 密钥，如果钥匙串不可用，则回退到文件存储并发出警告。 Go SDK 支持钥匙串支持的配置文件，而其他 SDK 在读取它们时会报告明显的错误。
* 沙盒浏览器仅加载每个扩展程序名称的最高版本，并且当现有扩展程序被删除或取代时，加载扩展程序会重新启动 Chrome。这些重新启动会保留登录信息，但关闭打开的选项卡并断开连接，同时添加扩展程序而不替换现有扩展程序仍然不会造成中断。
* 当批次包含无法进行 JSON 编码的运行数据时，自定义代码评估器规则会立即失败并记录错误，而不是重试大约 25 分钟。受影响的批次仍被丢弃。
* **入门** 清单的 **添加警报** 操作会在您关闭创建警报窗格后重新打开它，而不是在后续单击时不执行任何操作。* 线程更新会重试短暂的锁定超时，并减少具有大状态的线程的锁定争用，从而使并发更新不太可能因 HTTP 500 错误而失败。
* 当元数据相等过滤器匹配索引字段时，具有自定义身份验证的线程列表速度更快。应用身份验证过滤器时，更新线程 TTL 设置也可以正常工作。
* 组织和工作区 **成员** 表在 **删除** 旁边提供了明确的 **编辑** 操作。工作区**成员**还解释了为什么组织管理员访问权限无法在其中更改，并且组织成员操作在笔记本电脑屏幕宽度下仍然可见。
* 经过用户验证的请求可以将 `X-LangSmith-Team-Tags: true` 发送到带有 `ls_team:<team id>` 的标记运行，以便每个发送者的团队具有工作区访问权限，从而实现按团队进行使用分组。发送运行时，团队归属反映了成员身份，并且删除了客户端提供的 `ls_team:` 标签以防止欺骗。
* 页面在调整内容大小时考虑全局横幅，防止不必要的滚动并保持注释队列中固定的**下一步**按钮可见。* 项目统计侧边栏不再显示 **% Streaming**，它测量流式传输令牌而不是项目运行状况的已完成跟踪的份额。该指标仍然可以通过 API 和仪表板获取。
* 气隙安装的离线使用回填会在遗留事件的同时发出标准单位事件。回填还可以在一次运行中接受多个 CSV 导出部分，而不会覆盖每个客户的输出。
* 运行超时的统计请求将返回 HTTP 504 而不是 HTTP 500，从而区分超时和内部错误。
* 注释队列会在您离开、重新加载或关闭带有未保存的自定义视图更改的选项卡之前进行提示，有助于防止草稿意外丢失。在同一队列中的项目之间移动不会触发提示。
* 编码工作类型细分将调查线程分组在 **调查** 下，而不是 **问题解答** 下。检查某些内容并返回报告的自动化被归类为调查而不是偏离主题，即使不需要采取后续行动。* 代码评估者可以使用其凭据读取和创建反馈，同时仍强制执行反馈权限检查。反馈 API 响应返回具有可为空默认值的公共架构，省略仅创建字段和调用者提供的源标识，并在源元数据中保留大整数。
* Python 和 TypeScript SDK 支持管理 Prompt Hub 存储库、目录和提交，包括 Python 中的同步和异步访问。
* 提示存储库更新返回与 Go 和 Java SDK 中存储库获取相同的响应类型。 API 的 JSON 响应保持不变。
* 问题检测在 HTTP 504 超时后将跟踪检索请求分成较小的批次，而不是回退到检测器无法读取的数据。这可以防止丢失问题检测结果。
* 使用继承的数据集标签进行重复项目写入不会再因重复标签分配而失败。
* 自托管模型凭证解析需要非空的每次运行许可证 JWT，并且当 JWT 丢失或为空时，不再回退到部署网关或跟踪密钥。客户提供的模型路由保持不变。* 您可以通过`POST /api/v2/sessions`创建或更新插入项目，它会返回存储的项目，创建时使用HTTP 201，更新时使用HTTP 200。更新插入现有项目需要读取和更新访问权限，包括基于属性的权限，而创建新项目仅需要创建权限。
* 当焦点集中在浮动聊天中时按 Esc 键将其关闭，而嵌入式聊天保持打开状态。嵌套选择器、消息编辑和图像预览首先处理 Escape，IME 合成期间的 Escape 会保留 Chat 及其草稿。
* `/mcp` 端点接受带有 `X-Tenant-Id` 的 Web 登录承载令牌，允许工具调用以登录用户的工作区权限运行。依赖会话 cookie 的登录仍然不受支持。
* 仅当 ClickHouse 查询被禁用或`CUSTOM_CHART_SERIES_DEFINITIONS_BACKFILL_ENABLED=true`时，自定义图表定义才会迁移，从而防止切换回 ClickHouse 时出现空仪表板。要在 ClickHouse 查询保持启用状态时选择加入，请设置 `CUSTOM_CHART_SERIES_DEFINITIONS_BACKFILL_ENABLED=true`。* 使用 `A2A-Version: 1.0` 的 A2A 请求接收 v1.0 JSON-RPC 和 SSE 响应格式，包括包装的流事件和 `toolResults` 信封。没有标头或使用版本 0.3 的请求保留其现有格式，而不受支持的版本会返回错误`-32009`。
* 您可以在聊天页面上玩 Trace Flight，这是一款隐藏的街机游戏，在您的装置中共享季节性排行榜，并显示您最好的跑步成绩来进行比赛。
* 当您滚动时，数据集示例会自动以 50 个为一组自动加载，从而替换页面控件。宽示例表支持水平滚动，并且列标题在垂直滚动期间保持可见。
* 通过`PATCH /api/v2/sessions/{session_id}`进行的项目更新是事务性的，并强制实施项目级访问控制、数据集所有权和跟踪层权限。更新保留省略的字段和元数据数字精度，支持元数据合并、可空字段清除和特定于项目的保留覆盖，并防止重命名链接到部署的项目。* 沙箱代理支持在代理处理的 HTTP(S) 请求上选择加入静态或回调提供的归因标头，并且回调主机列表在 API 响应和 Java SDK 中是可选的。在配置归因之前，请在整个部署过程中部署兼容的沙箱主机，并确保使用者处理丢失的回调主机列表。
* 当错误详细信息或元数据被卸载时，运行更新和完成会保留其计算状态，从而防止错误的运行状态分类。
* Python SDK 需要 Python 3.11 或更高版本。如果您使用Python 3.10，请在更新SDK之前升级您的解释器。
* 已弃用的 API 通知显示删除每个端点和实例运行的版本的 LangSmith 版本，而不是云删除日期。通知涵盖所有检测到的已弃用端点，包括具有较远删除日期的端点，并链接到迁移指南。
* Redis 新的 75% 内存上限（3Gi，默认 4Gi 限制）的大小 `redis.deployment.resources.limits.memory` 和 `noeviction` 策略，当 Redis 已满时拒绝写入而不是逐出键。省略内存限制将使 Redis 不受限制，并且自定义容器参数保持不变。

**下载 Helm 图表：** [⟦T984⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.72/langsmith-0.18.0-rc.72.tgz)**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T985⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.7/langsmith-sandbox-0.18.0-rc.7.tgz)

**2026-11-11**

## langsmith-0.18.0-rc.71

**LangSmith版本：** `0.18.25rc1`

* 此版本打包了与 langsmith-0.18.0-rc.67 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.67](#langsmith-0-18-0-rc-67)发行说明。
* `config.superAdmins` 通过 `INSTANCE_ADMIN_EMAILS` 设置实例管理员以及使用情况导出管理员。凭借组织的安装操作权限，这些用户可以查看实例运行状况、重新启动回填以及创建组织，即使在禁用组织创建的情况下也是如此。

**下载 Helm 图表：** [⟦T989⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.71/langsmith-0.18.0-rc.71.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T990⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.6/langsmith-sandbox-0.18.0-rc.6.tgz)

**2026-11-11**

## langsmith-0.18.0-rc.70

**LangSmith版本：** `0.18.25rc1`

* 此版本打包了与 langsmith-0.18.0-rc.67 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.67](#langsmith-0-18-0-rc-67)发行说明。
* 无论是否配置基本路径，对`/api/v1/workspaces/current/legacy-api-usage`的请求都会路由到平台后端，避免后端 404 响应。

**下载 Helm 图表：** [⟦T993⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.70/langsmith-0.18.0-rc.70.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T994⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.6/langsmith-sandbox-0.18.0-rc.6.tgz)

**2026-11-11**

## langsmith-0.17.51

**LangSmith 版本：** `0.17.74`* 自托管代理映像使用 Agent Server 0.15.13 以及已修补的 npm 工具和 Datadog 初始化二进制文件。

**下载 Helm 图表：** [⟦T996⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.51/langsmith-0.17.51.tgz)

**2026-11-10**

## langsmith-0.18.0-rc.69

**LangSmith 版本：** `0.18.25rc1`

* 此版本打包了与 langsmith-0.18.0-rc.67 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.67](#langsmith-0-18-0-rc-67) 发行说明。
* 缩放至零的 LGP 支持 `core-api` sidecar 和内联队列的 `autoscaling.httpScaling`、`multiTenancy` 和 `serverSpec` 字段。捆绑的 CRD 接受并保留这些字段，并且现有的 LGP 仍然有效。

**下载 Helm 图表：** [⟦T1002⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.69/langsmith-0.18.0-rc.69.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T1003⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.6/langsmith-sandbox-0.18.0-rc.6.tgz)

**2026-11-10**

## langsmith-0.18.0-rc.68

**LangSmith 版本：** `0.18.25rc1`

* 此版本打包了与 langsmith-0.18.0-rc.67 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.67](#langsmith-0-18-0-rc-67)发行说明。
* 工作空间使用限制 `GET` 默认请求直接路由到 Go。写入和组织路线仍然保留在 Python 上。

**下载 Helm 图表：** [⟦T1006⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.68/langsmith-0.18.0-rc.68.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T1007⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.6/langsmith-sandbox-0.18.0-rc.6.tgz)

**2026-11-10**

## langsmith-0.18.0-rc.67**LangSmith 版本：** `0.18.25rc1`

* 项目统计窗格显示运行时加载占位符并反馈统计负载。

* 模型选择器排除数据平面上的托管网关模型而无法访问它们，从而防止调用因 HTTP 403 错误而失败。使用您自己的提供商密钥的网关路由仍然可用。

* 从草稿目标生成拉取请求允许请求的跟踪更改，而不是因为超出范围而拒绝它们。当没有产生任何更改时，目标页面会显示可用的原因并提供重试。

* 当未指定开始时间时，部署指标图表和摘要默认为完整滚动小时，而不是自当前 UTC 小时开始以来的时间。明确的时间限制保持不变。

* 使用情况导出排除跳过的行和没有节点的行或节点 CSV 中的运行使用情况，从而减少导出大小并提高自托管部署的导出速度。

* 当拉取请求监控或问题 API 遇到传输故障时，扫描会继续，报告工具错误而不是中止。安全重试有助于从暂时性故障中恢复，而无需在结果不确定时自动重播问题创建。* 工作区管理员可以锁定和解锁代理，并列出其他成员的私有代理及其在自托管安装上的锁定状态，而无需配置 `FLEET_ADMIN_SERVICE_KEY`。

* Insights 将运行线程保留两个小时，以防止它们在运行仍在进行时被删除。

* 单个轨迹轨迹视图中的统计侧边栏显示之前丢失的反馈。

* 引擎板提供存储库连接、Slack 通知、自动拉取请求、编码代理移交、预览验证和线性同步的设置清单。该清单仅包含部署中可用的功能，并在所有步骤完成后隐藏。

* 当跟踪查询超出内存限制时，自动跟踪扫描可恢复延迟和基线样本，从而减少大容量项目中失败或尺寸过小的扫描。恢复的样本忽略了不可用的跟踪级别令牌和成本总计，而不是报告不正确的值。

* 您可以使用可选的 `created_after`（包含）和 `created_before`（不包含）参数在 `POST /threads/search` 和 `POST /threads/count` 中按创建时间过滤线程。两者都接受 ISO 8601 时间戳，将没有时区的时间戳视为 UTC，并针对无效值返回 HTTP 422。* 当 BYOC 工作区中的用户数据平面支持工具网关时，他们可以访问“工具”页面。在不报告支持的数据平面上，页面保持隐藏状态并且直接链接重定向。

* 任务集运行等待可用的工作区沙箱配额，而不是在重复尝试创建运行程序沙箱后失败。如果配额在 30 分钟准备限制内仍已满，则运行会失败并显示 `runner_sandbox_quota_exceeded`。

* 任务集试验会等待沙箱容量，而不是在工作区的沙箱配额已满时失败。等待时间最多持续 10 分钟，并计入环境启动超时时间。

* 运行详细信息中的过滤器建议使用跟踪周围的时间范围而不是 400 天的窗口。线程和实验视图使用其根运行的时间范围，线程视图考虑超出加载页面的轮数。

* 报告 Playground 和工作负载的自托管安装 AWS 角色主体在提供程序密钥、评估程序密钥和 Playground 中为 Amazon Bedrock 提供 IAM 角色身份验证。设置说明为这两个角色提供信任策略，包括会话标记和所需的 `LangSmithBedrock=true` 标记。* 入职清单的添加警报任务会打开创建警报窗格，其中包含预先选择的项目，包括当您已位于警报页面时。

* 通过不同的 Slack 应用程序重新连接 Slack 工作区会通知安装人员，并在需要新机器人的私人频道中发布移交通知。成员必须邀请新机器人加入这些私人频道，然后它才能在那里发送警报。

* 链接 Slack 工作区的 `GET /v1/platform/slack/installations/app-status` 端点报告需要重新安装应用程序，并且组织 Slack 设置会显示“可用更新”徽章和连接到旧版 Slack 应用程序的工作区的“重新安装”按钮。重新安装会打开 Slack 授权并预选工作区，并且 Slack 授权接受可选的 `team_id` 以在安装过程中预选工作区。

* Prometheus 抓取从 Python 指标中排除辅助 `*_created` 时间戳系列。计数器值、直方图和汇总测量值保持不变。* API 规范和 Go/Java SDK 将提交 `manifest_sha` 值表示为 base64 字符串，以防止响应解码失败，并根据需要提交创建标记 `manifest` 以匹配现有服务器验证。 SDK 用户必须更新需要整数数组的代码。

* 注册的 MCP 服务器路由拒绝使用 HTTP 400 和 `jsonrpc_batch_unsupported` 的 JSON-RPC 批次，防止批次绕过每个工具的拒绝和批准策略。客户端每个请求必须发送一条消息。

* 对于具有多个环境的代理，评估器编辑器会预先选择生产或最接近生产的可用环境作为其源。无需手动选择源即可进行样本跟踪和评估器测试。

* 代理部署设置规定工作负载身份需要 `langgraph-api` 版本 `0.19.0dev6` 或更高版本。

* 修复了安全漏洞。有关详细信息，请参阅 CVE-2026-111497。

**下载 Helm 图表：** [⟦T1024⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.67/langsmith-0.18.0-rc.67.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T1025⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.6/langsmith-sandbox-0.18.0-rc.6.tgz)

**2026-11-10**

## langsmith-0.17.50

**LangSmith 版本：** `0.17.73`* 打开跟踪项目会检查最近的单个运行，以决定是否显示跟踪快速入门，而不是计算过去 30 天内项目中的所有运行。
* 当您在运算符后键入时，过滤查询会隐藏尾随 `AND` 或 `OR` 的错误。当您离开过滤器栏或将光标移动到运算符之前时，错误会返回。

**下载 Helm 图表：** [⟦T1029⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.50/langsmith-0.17.50.tgz)

**2026-11-09**

## langsmith-0.18.0-rc.66

**LangSmith 版本：** `0.18.22rc1`

* 此版本打包了与 langsmith-0.18.0-rc.63 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的 [langsmith-0.18.0-rc.63](#langsmith-0-18-0-rc-63) 发行说明。
* Fleet运行时、工具服务器和触发服务器可以通过代理路由HTTPS出口，而不影响后端。设置`fleet.egressProxy.url`以启用此路由。
* `fleet.egressProxy.url` 存储在明文 ConfigMap 中，即使跳过验证，包含凭据的 URL 也会导致图表渲染失败。使用无需凭据的 URL。
* 集群内服务和`config.hostname`绕过代理，但不支持CIDR范围。设置 `fleet.egressProxy.noProxy` 添加也绕过代理的主机或域后缀。* 将 `fleet.egressProxy.url` 与 `config.customCa` 结合使用，通过 `requests` 和 `httplib2` 将自定义 CA 捆绑包用于队列代理请求。

**下载 Helm 图表：** [⟦T1039⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.66/langsmith-0.18.0-rc.66.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T1040⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.5/langsmith-sandbox-0.18.0-rc.5.tgz)

**2026-11-09**

## langsmith-0.18.0-rc.65

**LangSmith 版本：** `0.18.22rc1`

* 此版本打包了与 langsmith-0.18.0-rc.63 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.63](#langsmith-0-18-0-rc-63)发行说明。
* 当`fleet.agentAccessToken.enabled`启用时，`platformBackend.rbac.create`还会授予`platform-backend`读取release命名空间中的pod、ReplicaSet和Deployment的权限。如果禁用 RBAC 创建，请自行授予这些权限。
* 为两个舰队 Pod 分配不同的服务帐户。图表验证会拒绝在它们之间共享一个服务帐户的安装和升级。

**下载 Helm 图表：** [⟦T1045⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.65/langsmith-0.18.0-rc.65.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T1046⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.5/langsmith-sandbox-0.18.0-rc.5.tgz)

**2026-11-09**

## langsmith-0.18.0-rc.64

**LangSmith 版本：** `0.18.22rc1`* 此版本打包了与 langsmith-0.18.0-rc.63 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.63](#langsmith-0-18-0-rc-63)发行说明。
* 队列 Pod 通过 `fleet.agentAccessToken.enabled`（默认值：`false`）支持签名的、短期代理访问令牌，并且可选的 `fleet.agentAccessToken.egressAudience` 默认为空。要启用令牌，请将 `fleet.agentAccessToken.enabled` 设置为 `true`，设置 `config.hostname`，通过 `fleet.agentAccessToken.signingJwks` 提供 RSA 私有签名 JWKS，如果使用 `config.existingSecretName` 或 `config.disableSecretCreation`，则将 `agent_access_token_signing_jwks` 添加到您的 Secret，然后设置`fleet.agentAccessToken.egressAudience` 观众，如果需要，您的出口网关会进行检查。
* `platformBackend.rbac.create`（默认：`true`）创建启用`fleet.agentAccessToken.enabled`时所需的ClusterRole和ClusterRoleBinding。如果您自己授予TokenReview创建和服务帐户密钥读取权限，则将其设置为`false`，并使用`platformBackend.rbac.labels`和`platformBackend.rbac.annotations`自定义平台后端RBAC资源。

**下载 Helm 图表：** [⟦T1065⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.64/langsmith-0.18.0-rc.64.tgz)

**沙盒运行时图表，针对单独集群中的沙盒：** [⟦T1066⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.5/langsmith-sandbox-0.18.0-rc.5.tgz)

**2026-11-09**

## langsmith-0.18.0-rc.63

**LangSmith 版本：** `0.18.22rc1`* 缓存命中率、令牌细分、仪表板和过滤器正确考虑了新 OpenAI 优先级和弹性运行中的缓存和推理令牌。成本保持不变，历史运行保留其现有的代币数据。
* 在请求时，运行读取包括存储的特定于提供商的令牌和成本细分，例如 `priority` 和 `priority_cache_read`，因此返回的数据包括这些类别。
* 运行摄取强制实施单独的每小时持久数据限制，包括大型字段和附件，默认为每个工作区 100 GB 以及现有的排队数据限制。设置 `ENFORCE_PERSISTED_BYTES_LIMIT=false` 以禁用持久数据限制。
* 工作区范围的 MCP 工具调用需要对每个请求（包括分页）显式 `workspace_id`，而组织范围的调用在没有工作区上下文的情况下仍然可用。更新工作区范围的调用以提供 `workspace_id`，而不是依赖凭证的默认工作区。
* 图形状态、流和存储线程保留原义 `\u0000` 文本，而不是用 `\ufffd` 替换它。之前更改的数据保持不变，实际的 NUL 字符继续替换为 Unicode 替换字符 (`U+FFFD`)。* 跟踪加入保持可见，直到项目的第一个跟踪到达，然后刷新跟踪表。填充项目的过滤空视图显示正常的空表，失败的跟踪检查使正常的项目页面可用。
* JavaScript 图形工厂接收 `configurable.__is_for_execution__` 来区分运行与状态和历史读取。工厂可以检查此值以在读取期间跳过仅运行设置。
* Project Online Evaluators 列出了隐藏的系统生成的评估员，其详细信息无法打开。它们的使用情况仍然包含在支出图表以及项目和工作区总计中。
* 新的 API 端点允许授权用户将工作区兼容的服务密钥绑定到代理环境、列出绑定以及删除绑定，而无需撤销密钥。绑定确定哪些代理策略适用于密钥的网关流量。
* 没有 LLM Gateway 的自托管安装可以使用接受自己的 API 密钥的提供商（例如 OpenAI）创建决策模型评估器。仅网关选项在这些安装中仍然隐藏。* 从允许的 URL 主机重定向到不符合身份验证资格的主机时，不会转发注入的 LLM 身份验证令牌，从而防止用户身份提供商令牌的潜在暴露。
* 当未配置工作区评估器默认值时，新的 OpenAI LLM 作为法官评估器默认为 `gpt-6-luna` 而不是 `gpt-6.1-sol`。工作区默认值和游乐场默认值保持不变。
* 写入 `PUT /store/items` 并忽略 `ttl` 使用所选商店配置的默认过期时间，包括对现有项目的更新。显式 `null` 仍然禁用过期，并且自定义授权处理程序可以在写入之前覆盖有效的默认值。
* 对于 `LLM_AUTH_PROXY_FORWARD_IDP_TOKEN=true`，仅当组织具有明确的允许 URL 列表（而不是“允许全部”或“阻止全部”）时，身份验证 JWT 才会包含用户的 IdP 令牌。要保留 IdP 令牌转发，请将“全部允许”替换为管理员批准的允许 URL 列表。
* Polly 可以识别工具包中需要连接到所有链接服务器的工具，即使某些服务器未连接。它还解释了所有服务器必须在**工具**页面上连接，然后才能读取工具的输入架构。* 配置有许可证和 LangSmith 云 API 密钥的代理服务器首先使用 API 密钥进行身份验证，如果密钥验证失败，则退回到许可证。对于自托管身份验证端点以及设置 `LANGSMITH_LICENSE_REQUIRED_CLAIMS` 时，许可证优先身份验证保持不变。
* API 密钥创建对话框适合移动屏幕并堆叠服务密钥角色选择器，因此所有字段和操作仍然可访问。
* 一旦迁移标记为就绪，自托管工作区就会显示统一的代理平台界面。现有的工作区级别选择退出功能可以让用户保留经典体验。
* 当客户端在流开始前断开连接时（包括在自定义身份验证检查期间），使用 `on_disconnect: "cancel"` 或 `cancel_on_disconnect=true` 配置的运行会可靠地取消。打开连接流失败会返回 HTTP 错误状态，而不是包含错误事件的成功响应。
* 仅使用运行 ID 创建反馈会遇到更少的超时。反馈查找还排除已删除或过期的运行。* 配置徽章签名密钥和颁发者设置后，部署可以在 `POST /v1/agent-auth/token` 将部署 API 密钥交换为五分钟签名身份令牌，而个人 API 密钥将被拒绝。公共发现和签名密钥端点允许下游服务验证这些令牌，而无需联系发行者。
* 删除没有运行的线程会清除其缓存的流事件，从而防止具有相同 ID 的新线程重播它们。这也适用于通过辅助删除、修剪或过期来删除线程。
* OIDC 授权代码交换、令牌刷新和经过身份验证的 UserInfo 请求拒绝重定向以防止凭据转发，同时仍支持发现重定向。确保自托管 OIDC 令牌和 UserInfo 端点直接响应而无需重定向。
* 自托管实例管理员可以通过`/v1/platform/deployments/github-app`配置或删除客户拥有的 GitHub 应用程序以进行部署。它的配置与其他 GitHub 应用程序集成分开存储。* 在较小的时间窗口内重试失败的跟踪查询，并在其他查询返回跟踪时继续处理部分结果。当查询失败导致无法检索任何跟踪时，扫描仍然会失败。
* Dynatrace 和 PagerDuty 警报操作需要 `workspaces:manage-secrets` 权限才能选择工作区机密、限制传送到机密的配置 URL 以及阻止跨主机重定向以防止机密暴露。秘密和 URL 不匹配的现有警报操作将被暂停。
* Azure 托管 Redis 更改分片端口后，Redis 连接会自动恢复，从而防止请求长时间挂起和 HTTP 500 错误，而无需重新启动 Pod。
* 您可以使用`PATCH /feedback-configs`中的`add_categories`和`remove_categories`添加或删除分类反馈类别，无需重新发送完整类别列表。重试的编辑是幂等的，更改会保留现有的反馈分数，同时强制执行验证、权限和注释队列兼容性。* 允许部分连接的工具包会在 `tools/list` 返回的缺失凭证元数据中公开未连接源的工具定义。代理可以在用户连接帐户之前发现这些工具，但调用它们仍然需要授权。
* `POST /v1/trajectories/query` 支持选择额外的每条消息元数据和工具定义，减少单独获取每个轨迹的需要。响应将 `has_more_messages` 替换为可选的 `messages_cursor`，但尚不支持从此游标恢复。
* 您可以使用 `POST /v1/platform/simulation/threads/{thread_id}/runs/{run_id}/cancel` 或 LangGraph SDK `client.runs.cancel` 取消模拟运行。端点支持中断或回滚运行并可选择等待其结果。
* 您可以下载包含最多 2,000 个运行（从 1,000 个运行）的完整迹线，无需单独下载运行。
* 后台工作人员允许运行任务最多 20 秒（而不是 8 秒）在关闭期间完成，然后再重新排队未完成的任务。要独立于 HTTP 耗尽调整此超时，请设置 `ASYNQ_SHUTDOWN_TIMEOUT_SEC` 并确保 Pod 终止宽限期适应它。* 访问策略编辑可保留 UI 和 JSON 草稿、阻止无效保存并暂存角色更改直至 **保存更改**，并在部分失败后重试剩余分配。策略详细信息保持只读状态，访问控制管理员可以在 **设置** > **组织** > **权限** 下找到 **访问策略**。
* 在查看者确认显示目标站点和完整 URL 的对话框后，自定义应用程序和注释队列自定义视图可以使用 `window.langsmith.openUrl(url)` 在新选项卡中打开外部 HTTPS 链接。外部 HTTP 链接、不受支持的 URL 方案和格式错误的 URL 将被拒绝。
* `POST /v2/traces/messages` 支持组织特定的速率和突发限制，分别应用于每个工作区。没有覆盖的组织保留环境配置的默认值。
* 模型后备链提供带有每个代码控件的分组状态代码触发器。新链默认排除 HTTP 409、501、505 和 506 作为后备触发器，而现有链保留其已保存的设置。* 即使缓存了身份验证详细信息，删除或撤销的跟踪密钥、服务密钥和个人访问令牌也会被拒绝。每个请求都会检查凭证过期情况，以防止缓存的凭证在过期后仍然有效。
* 注释队列 CSV 导出包括单个单元格中多选反馈的所有选定类别，以分号分隔，而不是仅显示一项选择。重复的选择仅出现一次。
* 当 `name_contains` 查询参数包含 NUL 字符时，列表评估器 API 返回 HTTP 400 错误请求，而不是 HTTP 500 内部服务器错误。
* 在 Redis 超时、连接重置或故障转移后重试流发布时，可恢复流不会传递重复的事件或令牌。恢复流还可以避免重播由这些重试引起的重复。
* 具有自定义 HTTP 应用程序的部署使用配置的存储，而不是忽略它并连接到默认存储。
* 通过 Anthropic 提供商使用 Claude Fable 5.1、Claude Opus 5.5 或 Claude Sonnet 5.5 的法学硕士法官评估器支持结构化输出，不会出现不支持的工具选择错误。* 组织和工作区成员设置默认显示活动成员、待处理邀请和停用成员，并具有状态和角色过滤器、可配置列以及尊重当前过滤器和排序的 CSV 导出。成员行打开编辑对话框，工作区计数打开可搜索的工作区列表。
* 成员邀请和编辑对话框显示角色文档、可搜索权限预览以及组织管理员对所有工作区的自动管理访问权限。具有自定义角色的组织可以邀请成员，而无需分配工作区，工作区角色默认为工作区管理员或在无法分配该角色时使用不受限制的替代方案。
* 通过`POST /v2/sandboxes/browsers`创建的新浏览器将在停止后自动删除，使用默认的14天沙盒保留期，而现有浏览器保持不变。设置 `delete_after_stop_seconds` 以覆盖延迟，或设置为 `0` 以无限期保留停止的浏览器。* 轨迹统计端点 `GET /v1/trajectory/{scope_id}/stats` 返回按调用计数排序的 `tools` 列表，其中包含每个工具的调用计数以及中位数、99% 和最大延迟（以秒为单位），从延迟统计中排除未完成的运行，并在不存在工具运行时返回空列表。它还返回一个 `turns` 列表，按最旧的顺序排列，其中包含每个跟踪时间、令牌使用情况、成本、错误预览以及工具和 LLM 运行计数，或者当数据库尚未提供转弯数据时返回空列表。
* 代理概述建议使用 PII 泄漏评估器模板，而不是正确性。当决策模型评估器不可用时，PII 泄漏仅在建议中出现一次。
* 模拟解析更新的 Garden 验证格式，包括验证部分和回复检查，以便正确显示验证者详细信息和预期答案。验证者表显示人类可读的名称而不是 ID，并且不再支持旧的验证格式。
* 运行会忽略优先级回调返回的不受支持的 `fairness_weight` 字段，而不是因 500 错误而失败。 `priority` 和 `fairness_group` 字段仍然适用。* 代理控制的浏览器窗口支持 Stagehand 4.4 连接，不会出现“Stagehand 客户端在注册期间断开连接”错误。浏览器客户端（例如浏览器使用）还可以自动附加到其窗口自己的隐藏目标，而不会意外分离。
* 自定义应用程序可以通过 LangSmith 导出 CSV、JSON、XLSX 和 PDF 等文件，每次下载前都会经过查看者确认。下载最大 50 MB 的支持文件、清理文件名并阻止可执行文件和其他潜在不安全的文件扩展名。
* 要使用持久存储而不更改生命周期清理，请设置 `ENGINE_DISPOSABLE_SANDBOXES=false`，因为沙箱默认情况下保持一次性状态。将 `ENGINE_SANDBOX_FS_CAPACITY_BYTES` 设置为正字节数以自定义沙箱文件系统容量，或将其保留为未设置以保留快照默认值。
* 对于 `step` 和 `step_seconds`，部署指标请求需要至少 60 秒的间隔，包括在已弃用的 v1 端点上。具有较小值的请求将返回 HTTP 400（对于 `step`）或 HTTP 422（对于 `step_seconds`），而不是被静默钳制。* 运行可以使用 `langsmith_tracer.address` 而不是 `project_name` 将跟踪发送到代理环境，或者使用部署的代理跟踪设置作为默认目标。 `/info`端点报告安装的SDK是否支持代理寻址，项目跟踪保持不变。
* 使用 `us` 或 `eu` 多区域位置的 Vertex AI 请求使用正确的端点，防止在线评估器和其他模型请求中出现无效主机名错误。
* 当 Redis 中断事件传递或客户端停止时，运行和线程流会断开连接，从而允许 SDK 重新连接，而不是错误地报告运行失败或默默地丢失事件。使用 `stream_resumable=True` 创建的运行会重放错过的事件，而使用自定义 `BaseHTTPMiddleware` 的应用程序会继续接收错误事件，而不是自动重新连接。
* 线程状态端点接受`select`返回特定字段或状态键，例如`values.messages`。在 PostgreSQL 支持的部署中，选择性读取还可以避免加载未请求的状态，从而减少大线程的读取开销。* Terraform 管理的工作区可以使用可选的 `data_plane_id` 设置来定位特定的 BYOC 数据平面。当禁止数据平面发现时，导入和刷新会保留工作区元数据，同时会阻止突变，直到可以解决路由问题。
* 您可以通过Python和TypeScript SDK中的`sessions.dashboard`检索会话仪表板数据。此只读操作不会创建任何资源。
* 当旧的浏览器选项卡在更新后无法加载页面时，Safari 和 Firefox 会自动重新加载。重新加载保护措施将在 30 秒后过期，允许选项卡在以后更新后再次恢复。
* 自动化规则调度重试临时 Redis 连接失败（包括关闭的连接）最多五次，以减少延迟的规则执行。
* 如果运行丢失、属于另一个线程或被授权隐藏，则在没有 `Last-Event-ID` 的情况下加入运行的流会在流式传输之前返回 HTTP 404，而不是返回带有错误事件的 HTTP 200。使用 `Last-Event-ID` 恢复保留现有的重播行为。* 当应用跟踪级别权限时，对于 JSON 和流响应，单次读取支持省略或空白开始时间。缺少时间戳不会导致回退或 501 错误，同时项目授权和字段限制仍然强制执行。
* A2A `message/send` 和 `message/stream` 将运行中取消的任务报告为已取消，而不是失败或已完成，并且没有取消错误消息。
* 当有效负载超过 `MAX_STREAM_CHUNK_SIZE_BYTES`（默认情况下为 28 MB）时，运行和线程流会发出带有 `reason: too_large` 的 `gap` 事件以及丢弃事件的 `mode`。客户端可以检测丢失的事件，而不是默默地接收不完整的流。
* 您可以创建、更新、删除、导入和查找通过 Terraform 提供程序注册的代理。代理资源公开依赖资源的环境和跟踪项目 ID，并且环境引用在更新期间保持稳定。
* LLM Gateway 支持使用工作区 `DEEPSEEK_API_KEY` 秘密在 `POST /deepseek/v1/chat/completions` 完成 DeepSeek 聊天，并进行使用情况和支出跟踪。对于具有现有模型访问策略的组织，添加 `deepseek` 以允许请求。* 单实验和比较表为输入、输出、元数据和附件提供默认 (340 像素)、高 (600 像素) 和适合（无限制）行高度。首选项保存在本地并包含在共享 URL 中，同时紧凑模式仍然可用。
* 单击 ID 徽章会将 ID 复制到剪贴板。
* Clearer Insights 文案侧重于了解人们如何使用您的代理。
* OpenTelemetry 摄取对 `/otel/v1/traces` 和 `/otel/v1/claude_code` 强制执行每个项目的每月跟踪限制，如果任何跨度的项目超出其限制，则返回 HTTP 429。对于已经超出限制的项目，强制措施会立即生效，而仅包含网关元数据的跨度仍然不受限制。
* 从运行详细信息、突出显示的文本、快捷方式和自动完成生成的元数据过滤器对具有特殊字符的键使用正确的引用和转义。在插入或替换元数据键时，自动完成功能还会保留周围的过滤器、否定和现有值。
* 数据库迁移默认使用新的迁移运行器。如果需要，设置 `DB_MIGRATION_BY_CORE_API=false` 以临时恢复之前的迁移行为。* 代理身份可以拥有凭据、完成授权会话和刷新令牌。删除代理环境会自动删除其关联的凭据。
* 您可以使用工作区 `GROQ_API_KEY` 秘密通过 `POST /groq/v1/chat/completions` 发送 Groq 聊天完成信息，并进行流式传输、使用情况跟踪和成本跟踪。对于具有现有模型访问策略的组织，请添加 `groq` 以允许通过此路由的请求。
* 管理员可以使用自定义角色编辑器将缺少的工作区读取或组织元数据读取权限添加到通过 API 或 Terraform 创建的角色。这可以解决与权限相关的页面故障，例如注释队列显示“未授权解析身份信息”，而无需通过 API 更新角色。
* 工作区管理员可以使用现有的服务器 API 查看代理环境的工具连接状态、授权 OAuth 连接以及存储或删除其机密。这些操作需要适当的工作区凭据权限和环境跟踪项目的权限。* LLM Gateway 支持使用工作区 `MISTRAL_API_KEY` 秘密在 `POST /mistral/v1/chat/completions` 完成 Mistral 聊天，包括流式传输、工具调用以及令牌和成本跟踪。对于具有现有模型访问策略的组织，添加 `mistral` 以允许访问。
* 当密钥具有凭据使用权限时，使用绑定到代理环境的 API 密钥进行的托管工具调用将使用该代理的管理员连接凭据。缺少凭据会返回 HTTP 409，而没有连接链接，而 API 密钥绑定查找失败会返回 HTTP 503，而不是回退到其他凭据。
* 摄取工作进程使用存储在 S3 中的多个输入、输出或附件运行，而不会因并发访问而崩溃。
* Slack 通道可以选择接收消息编辑和删除事件，从而允许部署在消息更改或删除时做出响应。除非显式配置事件转发，否则现有通道将保持其当前行为。
* 渠道操作 API 响应包括结构化的 Slack 错误详细信息，包括错误代码、消息和所需范围（如果可用），使失败的帖子和反应更容易诊断。* OpenAI 跟踪捕获响应模型，允许在请求模型不可用时进行定价和支出上限核算。运行元数据显示响应报告的模型，该模型可能是过时的快照名称，而不是请求的别名。
* 自定义应用程序支持可共享 URL 视图、刷新和重建持久性、无需重新加载的路由更新、浏览器后退/前进导航以及使用 `langsmith apps dev` 进行本地深层链接测试。 Polly 和新的浏览器创建的自定义应用程序模板包括可共享页面链接的指南、后退/前进支持和安全路线处理。
* 仪表板图表支持 v2 过滤器，其含义与其匹配运行链接相同。比率图在保存时验证组合系列和操作数过滤器，拒绝无效组合和混合旧版/v2 语法。
* 当代理发送更新的通知格式时，Studio 将浏览器切换和异步子代理通知显示为自动消息。切换结束时，浏览器切换卡将被清除，而旧的通知格式仍受支持。* 自定义代码评估器对于具有大量反馈历史记录的运行更有效地加载先前反馈，同时保留每批最新 100 个反馈条目的现有限制。
* Python 和 TypeScript SDK 支持删除带有`client.sessions.delete(project_id)`的项目，匹配现有的 Go 和 Java SDK 支持。
* Python 和 TypeScript SDK 支持使用现有的 `GET /api/v1/sessions/{session_id}` 端点，通过 ID 为 `client.sessions.retrieve(project_id, ...)` 检索项目。
* 在支持 GitHub 源的自托管数据平面上，您可以从 GitHub 存储库创建部署、推送时自动重建以及查看构建日志。组织管理员可以从部署表单配置所需的 GitHub 应用程序连接。

**下载 Helm 图表：** [⟦T1152⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.63/langsmith-0.18.0-rc.63.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T1153⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.5/langsmith-sandbox-0.18.0-rc.5.tgz)

**2026-11-09**

## langsmith-0.17.49

**LangSmith版本：**`0.17.72`

* 提示 webhook 有效负载发送 `created_at` 作为标签和提交事件的 RFC 3339 UTC 时间戳，因此严格的解析器接受每次交付。

**下载 Helm 图表：** [⟦T1156⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.49/langsmith-0.17.49.tgz)

**2026-11-07**

## langsmith-0.18.0-rc.62

**LangSmith 版本：** `0.18.20rc1`* 此版本打包了与 langsmith-0.18.0-rc.54 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的 [langsmith-0.18.0-rc.54](#langsmith-0-18-0-rc-54) 发行说明。
* 设置`managedTools.enabled`（默认：`false`）可在平台后端启用工具网关，无需部署额外的服务。所有组织都接收工具网关访问权限，前端将 `managed-tools` 和 `agent-policies` 请求路由到后端，内置工具在部署时使用 Fleet 工具服务器。

**下载 Helm 图表：** [⟦T1162⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.62/langsmith-0.18.0-rc.62.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T1163⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.4/langsmith-sandbox-0.18.0-rc.4.tgz)

**2026-11-06**

## langsmith-0.18.0-rc.61

**LangSmith版本：**`0.18.20rc1`

* 此版本打包了与 langsmith-0.18.0-rc.54 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.54](#langsmith-0-18-0-rc-54)发行说明。
* 如果没有生命周期规则，由 `config.ttl.longlivedAllowedDays` 指定的 `ttl_<N>d/` 前缀下的 Blob 永远不会过期。为每个前缀创建 blob 存储生命周期规则。

**下载 Helm 图表：** [⟦T1167⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.61/langsmith-0.18.0-rc.61.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T1168⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.4/langsmith-sandbox-0.18.0-rc.4.tgz)

**2026-11-06**

## langsmith-0.17.48

**LangSmith版本：**`0.17.70`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1170⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.48/langsmith-0.17.48.tgz)**2026-11-06**

## langsmith-0.18.0-rc.60

**LangSmith版本：**`0.18.20rc1`

* 此版本打包了与 langsmith-0.18.0-rc.54 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.54](#langsmith-0-18-0-rc-54)发行说明。

**下载 Helm 图表：** [⟦T1172⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.60/langsmith-0.18.0-rc.60.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T1173⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.4/langsmith-sandbox-0.18.0-rc.4.tgz)

**2026-11-06**

## langsmith-0.17.47

**LangSmith版本：**`0.17.69`

* 此版本包含与 langsmith-0.17.45 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.45](#langsmith-0-17-45)发行说明。

**下载 Helm 图表：** [⟦T1175⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.47/langsmith-0.17.47.tgz)

**2026-11-06**

## langsmith-0.17.46

**LangSmith版本：**`0.17.69`

* 此版本包含与 langsmith-0.17.45 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.45](#langsmith-0-17-45)发行说明。

**下载 Helm 图表：** [⟦T1177⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.46/langsmith-0.17.46.tgz)

**2026-11-06**

## langsmith-0.17.45

**LangSmith版本：** `0.17.69`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1179⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.45/langsmith-0.17.45.tgz)

**2026-11-06**

## langsmith-0.18.0-rc.59

**LangSmith版本：** `0.18.20rc1`

* 此版本打包了与 langsmith-0.18.0-rc.54 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.54](#langsmith-0-18-0-rc-54)发行说明。

**下载 Helm 图表：** [⟦T1181⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.59/langsmith-0.18.0-rc.59.tgz)**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T1182⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.4/langsmith-sandbox-0.18.0-rc.4.tgz)

**2026-11-06**

## langsmith-0.17.44

**LangSmith 版本：** `0.17.68`

* 此版本打包了与 langsmith-0.17.43 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.43](#langsmith-0-17-43)发行说明。

**下载 Helm 图表：** [⟦T1184⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.44/langsmith-0.17.44.tgz)

**2026-11-06**

## langsmith-0.17.43

**LangSmith版本：** `0.17.68`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1186⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.43/langsmith-0.17.43.tgz)

**2026-11-06**

## langsmith-0.18.0-rc.58

**LangSmith版本：**`0.18.20rc1`

* 此版本打包了与 langsmith-0.18.0-rc.54 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.54](#langsmith-0-18-0-rc-54)发行说明。

**下载 Helm 图表：** [⟦T1188⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.58/langsmith-0.18.0-rc.58.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T1189⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.4/langsmith-sandbox-0.18.0-rc.4.tgz)

**2026-11-05**

## langsmith-0.17.42

**LangSmith版本：** `0.17.67`

* 此版本包含与 langsmith-0.17.41 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.41](#langsmith-0-17-41)发行说明。

**下载 Helm 图表：** [⟦T1191⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.42/langsmith-0.17.42.tgz)

**2026-11-05**

## langsmith-0.17.41

**LangSmith版本：**`0.17.67`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1193⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.41/langsmith-0.17.41.tgz)

**2026-11-03**

## langsmith-0.16.50**LangSmith版本：**`0.16.77`

* 未设置覆盖时，子代理编辑器显示根代理模型。您可以清除显式覆盖以恢复继承。

**下载 Helm 图表：** [⟦T1195⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.50/langsmith-0.16.50.tgz)

**2026-11-03**

## langsmith-0.17.40

**LangSmith版本：**`0.17.66`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1197⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.40/langsmith-0.17.40.tgz)

**2026-11-03**

## langsmith-0.16.49

**LangSmith版本：**`0.16.75`

* 此版本打包了与 langsmith-0.16.47 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.16.47](#langsmith-0-16-47)发行说明。
* 如果 LGP CRD 丢失，操作员将在启动时退出。在启动或升级操作器之前安装 LGP CRD。

**下载 Helm 图表：** [⟦T1199⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.49/langsmith-0.16.49.tgz)

**2026-11-03**

## langsmith-0.17.39

**LangSmith版本：** `0.17.65`

* 此版本包含与 langsmith-0.17.38 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.17.38](#langsmith-0-17-38)发行说明。
* 图表更新的操作员 RBAC 授予操作员所需的权限。安装或升级时应用它。

**下载 Helm 图表：** [⟦T1201⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.39/langsmith-0.17.39.tgz)

**2026-11-03**

## langsmith-0.17.38

**LangSmith 版本：** `0.17.65`* 设置 `GO_INGESTION_PARTITIONS_SLOT_SPREAD=true` 命名摄取队列分区，以便当您运行 4 个以上分区时，它们均匀分布在 Redis 集群分片中。当 `GO_INGESTION_QUEUE_PARTITIONS` 和 `GO_INGESTION_WORKER_PARTITIONS` 均为 4 或更少时启用它，然后在队列分区之前提升工作分区。

**下载 Helm 图表：** [⟦T1206⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.38/langsmith-0.17.38.tgz)

**2026-11-03**

## langsmith-0.18.0-rc.57

**LangSmith版本：**`0.18.20rc1`

* 此版本打包了与 langsmith-0.18.0-rc.54 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.54](#langsmith-0-18-0-rc-54)发行说明。
* `config.agentMigration.enabled` 默认为 `true`，因此现有摄取队列工作人员会在升级后将现有跟踪项目和实验迁移到代理平台代理，除非 `authType` 设置为 `none`。一旦运行，请勿降级到迁移之前的应用程序版本。

**下载 Helm 图表：** [⟦T1212⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.57/langsmith-0.18.0-rc.57.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T1213⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.4/langsmith-sandbox-0.18.0-rc.4.tgz)

**2026-11-03**

## langsmith-0.17.37

**LangSmith版本：**`0.17.64`

* 未设置覆盖时，子代理编辑器显示根代理模型。清除覆盖以再次使用根模型。
* LangSmith Python 服务镜像安装 `ddtrace` 4.15.6，修复了 CVE-2026-116588 和 CVE-2026-116589。**下载 Helm 图表：** [⟦T1216⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.37/langsmith-0.17.37.tgz)

**2026-11-03**

## langsmith-0.18.0-rc.56

**LangSmith 版本：** `0.18.20rc1`

* 此版本打包了与 langsmith-0.18.0-rc.54 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的 [langsmith-0.18.0-rc.54](#langsmith-0-18-0-rc-54) 发行说明。
* 前端对`/api/v1/agents`、`/api/v1/agent-environments`、`/api/v1/sessions/resolutions`的请求路由到平台后端而不是Python后端，避免路由相关的404。

**下载 Helm 图表：** [⟦T1221⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.56/langsmith-0.18.0-rc.56.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T1222⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.4/langsmith-sandbox-0.18.0-rc.4.tgz)

**2026-11-02**

## langsmith-0.18.0-rc.55

**LangSmith版本：**`0.18.20rc1`

* 此版本打包了与 langsmith-0.18.0-rc.54 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的[langsmith-0.18.0-rc.54](#langsmith-0-18-0-rc-54) 发行说明。
* 使用 `config.deployment.extraManifestsEnabled` 选择加入额外的 ServiceAccount 和 SecretProviderClass 清单（默认值：`false`）。这需要运行的操作员、协调的支持图像和 LGP CRD。

**下载 Helm 图表：** [⟦T1226⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.55/langsmith-0.18.0-rc.55.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T1227⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.4/langsmith-sandbox-0.18.0-rc.4.tgz)

**2026-11-02**

## langsmith-0.18.0-rc.54

**LangSmith 版本：** `0.18.20rc1`* 当提供多个 `stream_mode` 查询参数时，加入运行流会返回所有请求的模式，从而防止 Python SDK 和 JavaScript SDK 1.12+ 丢失模式。旧版 JavaScript SDK 使用的 JSON 数组格式仍然受支持。
* 沙盒存储总计、表格和图表保留跨采样间隙的记录测量值并标记排除的间隔，而完全未测量的资源仍然不可用，未测量的天数仍然是图表间隙。使用请求可能会暂时报告摘要正在初始化，同时重建历史摘要。
* 线程搜索过滤器在更新期间保留您的最新编辑，防止查询短暂恢复和光标向后跳转。显式清除和重置继续有效。
* 即使事件缺少消息或堆栈跟踪，包含异常事件的 OpenTelemetry 范围也会显示为错误。具有 `ERROR` 状态且无异常事件的跨度保留其错误状态和可用诊断。* 创建服务密钥时，您可以使用鼠标或键盘从其芯片中删除选定的工作区，而无需打开工作区选择器或提交表单。工作区权限检查和选择至少一个工作区的要求保持不变。
* 工作区选择器按数据平面名称和区域对工作区进行分组，单独列出 LangSmith 云，并为没有数据平面的组织保留一个平面列表。搜索匹配工作区名称、ID、数据平面名称和区域，并且同名的工作区仍然可以独立选择。
* 如果提示缺少带有反馈字段的结构化输出架构，则创建或更新 LLM-as-judge 评估器会返回 HTTP 400，从而防止评估器看似成功但不产生任何反馈。现有的评估员不受影响。
* 拥有超过 100 名活跃成员的工作区中的存储库所有者可以更改限制模式并添加或删除所有者，即使他们不在前 100 名成员之内。* 当外部代理和使用工作区服务密钥的代理的密钥链接到代理环境时，请求包括关联的代理和环境身份。现有的部署密钥身份解析优先。
* Python、JavaScript、Go 和 Java SDK 用户可以在一次调用中创建决策模型评估器。 CLI 用户可以使用 `langsmith evaluators create-decision-model` 创建一个，在单个命令中指定提示、问题、数据集和变量映射。
* 已弃用的 LangServe 提供程序在 Playground、评估器和保存的模型配置的提供程序选择器中不可用，并且不再被选为自动后备。现有保存的 LangServe 配置以及 OpenAI 和 Anthropic 兼容端点仍然受支持。
* 使用远程 MCP 的代理可以创建、更新和删除自定义模型价格并按提供商过滤价格表。更新当前工作区之外的模型价格（包括内置默认值）将返回 HTTP 404 而不是 500。* 提示 Hub 提交 API 错误使用 RFC 7807 问题详细信息，同时保留旧版 `error` 字段，存储库验证错误包括 `errors` 中的每个字段消息。删除丢失的提示存储库会返回 HTTP 200 而不是 404，从而使重复删除变得安全。
* 当端点被弃用时，`langsmith api` CLI 命令会在 `stderr` 上发出警告，包括删除日期和可用的迁移链接。 `stdout` 上的 JSON 输出保持不变。
* 错误通知在五秒后自动消失，与其他通知类型匹配。普通输入字段（包括数据集和实验搜索）在白色表面上具有可见的背景。
* 当服务器支持 gzip 时，JavaScript SDK 通过压缩进入队列的运行来减少慢速跟踪上传期间的内存使用量。当运行快速连续到达时，改进的批处理还可以减少上传请求。
* 当使用单独的 API 密钥将跟踪复制到另一个 LangSmith 实例时，Python 和 JavaScript SDK 通过不再转发主实例的工作区 ID 来避免 HTTP 403 错误。 `LANGSMITH_RUNS_ENDPOINTS` 中的每个条目还支持 `workspace_id`，用于使用组织范围的 API 密钥定位工作区。* 当延迟、令牌或成本百分位数查询失败时，扫描会继续，而不是在设置期间中止。扫描证据可识别缺失的异常值，而错误或基线查询失败仍会停止扫描。
* Python SDK 的 `wrap_openai` 跟踪 OpenAI 代理 API 会话，在 LangSmith 运行时捕获模型调用、工具调用和子代理。会话轮流被分组到一个线程中，并嵌套在父级 `@traceable` 下运行（如果存在）。
* Worker 心跳存储在 PostgreSQL 中，防止 Redis 重新启动时错误地将活动运行标记为不健康并重新排队。这可以避免重复执行和级联故障。
* Python代理代码可以使用`get_client()`通过进程内连接访问其自己的部署。
* 通过拖动跟踪和运行表标题所做的列顺序更改在重新加载后仍然存在，并与通过**列**菜单所做的更改保持同步。
* 恢复最近运行的过滤器会将光标置于查询末尾，因此后续键入会追加而不是预先添加文本。当线程结果加载或更改时，运行详细信息搜索栏也会保持稳定。* 自托管部署使用的网络和 Brotli 压缩依赖项包括安全漏洞补丁。某些代理服务器映像依赖项仍需要上游更新，因此漏洞扫描可能会继续报告结果。
* 实验表和比较视图中的扩展输出差异在自动刷新期间保持完整，而不是恢复为截断的预览。刷新也不再导致差异视图跳转或展开按钮闪烁。
* Python、JavaScript 和 Java SDK 从配置文件的 `api_key_env` 字段指定的环境变量中解析 A​​PI 密钥。使用 `api_key_cmd` 的配置文件会收到使用 `api_key_env` 或 `LANGSMITH_API_KEY` 的指导，JavaScript 和 Java 会拒绝请求，而 Python 会发出警告并在没有密钥的情况下继续。
* 检查点元数据排除内部配置字段和运行上下文的冗余副本，从而减少大型上下文运行的检查点存储增长。现有检查点行保持不变。
* 使用 SQLite 存储，删除线程或助手也会删除其关联的 cron。创建引用丢失线程的 cron 会被拒绝。* 省略步骤的部署指标 API 请求使用按请求时间范围缩放的间隔，目标是每个系列大约 60 个点，最少为一分钟。这可以减少响应大小并防止远程查询出现 HTTP 502 错误，同时显式提供的间隔保持不变。
* 问题扫描使用定点小数作为成本阈值，避免在过滤非常小的成本时出现查询错误和不必要的重试。
* Teams REST API 文档涵盖 17 项操作，包括团队成员身份、工作区授予和访问策略附件。团队页面不再需要转出覆盖，而现有的权利和权限要求保持不变。
* Python 图形在多进程模式下运行，使用请求的加密上下文进行检查点和存储操作，而不是空元数据，因此自定义加密可以正常工作。
* 当自定义授权在线程元数据上使用 `$contains` 过滤器时，运行和 cron 搜索可与 SQLite 配合使用，从而避免 `no such column: thread.metadata` 错误。
* 在 SQLite 支持的部署上使用 `delete_threads=true` 删除助手会删除助手及其关联的线程，而不会崩溃。* 线程存储端点`GET /threads/{id}/storage`报告SQLite上的存储使用情况，而不是返回未实现的错误。
* 当启用自定义路由身份验证或身份验证优先中间件排序时，代理服务器可以使用包含 FastAPI 的路由器成功启动。嵌套路由路径参数可用于身份验证和中间件。
* 自定义仪表板对于查询后端允许列表之外的租户仍然可见。仅当全局配置并启用查询后端时，图表迁移才会运行。
* 接受单个项目 ID 的 CLI 命令也接受 `--project NAME`，因此您可以按名称而不是 UUID 选择项目。当未指定项目时，需要项目的命令会回退到 `LANGSMITH_PROJECT`，从 `stdin` 读取请求时除外。
* 部署会自动将 `LANGSMITH_ENDPOINT` 与 `LANGCHAIN_ENDPOINT` 一起设置，防止仅读取 `LANGSMITH_ENDPOINT` 的应用程序代码连接到错误的 LangSmith 实例。显式 `LANGSMITH_ENDPOINT` 或 `LANGSMITH_RUNS_ENDPOINTS` 设置继续优先。
* `/v1/fleet/docs` 处的 API 参考正确加载，包括使用 `/api` 前缀的网关后面。* SCIM 用户删除和更新仅影响调用组织的登录方法，从而防止更改同一个人的登录方法或其他组织中的个人资料详细信息。
* 新的只读 BigQuery 查询工具支持单语句 GoogleSQL 查询，包括 CTE、联接和子查询，同时在执行前拒绝写入、导出和多语句脚本。现有的 Google OAuth 和 IAM 访问控制仍然适用，并且查询结果限制不会限制查询成本。
* CLI 接受 `--start-time` 和 `--end-time` 作为运行和跟踪过滤命令中 `--since` 和 `--before` 的别名。它还接受 `langsmith rules` 和 `langsmith rule` 作为 `langsmith evaluator rule` 的别名，而帮助输出保持不变。
* 将代理策略切换到当前状态会使其修改时间戳保持不变，从而防止策略历史记录显示未发生的更改。
* 工具策略仅支持拒绝规则，策略对话框不再提供**允许**。使用 `PERMIT` 创建或替换策略的 API 请求会返回 HTTP 400，并且任何匹配的拒绝规则都会阻止访问，无论策略顺序如何。
* 缺少徽标不再阻止发送入职、邀请和 SSO 验证电子邮件。* 在 Terraform 外部删除工作区后，Terraform 工作区成员资格资源不再因权限错误而失败。刷新会删除过时的成员资格状态，并且在确认工作区删除后删除会成功。
* 更新、启动、停止或重新启动沙箱、共享其服务 URL 以及创建服务 URL 令牌需要您成为沙箱的创建者或拥有 `sandboxes:exec` 权限，符合在其中运行命令的要求。
* 在 LangSmith 接受包含其选定主机的报告之前，新的沙箱运行时尚未准备就绪，从而防止 Helm 安装和部署过早报告成功。从嵌入式运行时迁移到单独的集群时，请使用比默认五分钟更长的 Helm `--timeout`，以允许先前的运行时注册过期。
* **添加反馈** 选择器优先考虑过去 30 天内项目中用于人工反馈的按键，并按字母顺序分组最近使用的按键和其他反馈。未应用的建议芯片不再出现在跟踪的**反馈**部分中，避免与已记录的反馈混淆。* 在线评估规则会停止重试查询结果超出接收大小限制的窗口，并将错误记录在规则日志中，而批量导出也会将此错误视为永久错误。暂时性规则失败的默认重试限制从 10 次尝试减少到​​ 5 次，减少了持续失败窗口带来的延迟，但在长时间中断期间会更快地跳过受影响的评估。
* 沙箱 AWS 代理角色支持在沙箱创建时设置的无法更改的会话标签，允许 IAM 策略按用户或线程确定 S3 访问范围，而无需为每次挂载增加会话策略。使用会话标签的角色必须在其信任策略中允许`sts:TagSession`。
* 新的Anthropic和Anthropic兼容模型配置默认为最大8,192个输出令牌，而不是1,024个。现有保存的配置和明确设置的令牌限制保持不变。
* 当不存在显式图形选择器时，单图部署的验证重播会回退到部署的图形 ID，从而防止出现阻止预览部署重放的 `graph_identity_missing` 错误。* 当您从简短差异预览切换到完整输出时，实验比较不再崩溃。如果编辑器遇到错误，只读代码显示将回退为纯文本。
* 由于计时问题，在 SQLite 支持的运行时中新创建的运行不再等待下一次队列轮询。
* 评估者页面和项目**评估者**选项卡上的评估者表显示组织的默认每周支出限额以及适用该限制时的支出百分比，而不是显示“N/A”或破折号。
* Python和TypeScript SDK为现有v1端点提供`sessions.create()`和`sessions.update()`方法，返回完整的`TracerSession`资源，包括时间戳和统计信息。
* 调用者取消的代理 API 请求返回 HTTP 499，而不是内部服务器错误 (500)。请求超时继续返回服务器错误。
* 当启用审核日志记录时，通过 v1 API 创建跟踪项目会产生审核事件。更新审核日志使用者以接受新的 `create_tracer_session` 操作值。* 模型定价详细信息按上下文长度和服务级别显示费率，以及内置定价和用户定义定价的说明。编辑或克隆上下文分层定价条目会在保存时保留其令牌阈值。
* 新的内部端点`POST /v1/trajectories/query`返回项目的分页线程和跟踪轨迹，具有可选的过滤、选定的聚合字段和存储的消息。
* Polly在回答问题时可以搜索和阅读官方文档，无需单独部署文档助手。文档查找支持分节阅读长页并明确报告不完整或失败的结果。
* 当您选择共享路径的失败运行、祖先或成功同级时，跟踪树中的错误路径连接器保持红色。仅成功的片段保留蓝色选择突出显示。
* 自动化规则强制执行服务器端获取字节限制，并在时间窗口超过限制时可靠地恢复处理，从而防止多次跳过或处理运行或线程。* 代理服务器映像和用户图依赖项支持 redis-py 8.x，消除了先前阻止这些版本的构建限制。 Redis 连接保留其现有的超时和协议行为。
* 当您在打开 **聊天** 面板之前保存密钥时，Polly 不再错误地要求 API 密钥或阻止消息。
* MCP 工具调用使用调用者的 IP 地址进行组织 IP 白名单检查，允许来自批准的 IP 的调用，而不是错误地拒绝它们。 MCP 初始化和工具列表还强制执行组织的 IP 允许列表。
* 提示 Hub 目录端点将身份验证和授权错误返回为 `application/problem+json` 而不是纯文本，与其他错误响应相匹配。 API 规范还反映了这种列出目录和提交目录更改的错误格式。
* Polly 可以发现您可用的工具网关套件，并在构建自定义应用程序时读取其工具的输入模式，从而使其能够生成对这些工具的调用。它还标识需要您连接凭据的源。* 沙箱列表和状态检查强制执行编辑凭证范围，防止泄露范围外的沙箱及其运行配置。一般沙箱创建会针对应用程序和沙箱范围的编辑凭据返回 HTTP 403，而单独授权的编辑沙箱配置保持不变。
* 批量沙箱删除尊重调用者的编辑范围，匹配单沙箱删除。该范围之外的沙箱将被跳过，因为“未找到沙箱”，而允许的沙箱仍会被删除。
* 日志记录失败不再导致其他成功的操作（例如组织创建）返回服务器错误。
* Google 云端硬盘工具支持共享云端硬盘中的文件和权限，并在搜索结果中包含共享云端硬盘项目。现有帐户凭据、范围和权限检查保持不变。
* 提交列表 API 支持使用 `page_size` 和 `cursor` 参数以及 `next_cursor` 响应字段进行基于游标的分页，并为共享时间戳的提交提供稳定的排序。现有的 `limit`/`offset` 分页仍然受支持，但将其与 `cursor` 组合或提供无效游标会返回 HTTP 400。* 在 Go 和 JavaScript SDK 中进行提示删除，并且 CLI 接受空的 `204 No Content` 响应而不会失败。
* `GET /api/v1/repos`端点通过可选的`page_size`和`cursor`参数支持光标分页，返回下一页的`next_cursor`或最后一页的`null`。现有的 `limit`/`offset` 分页仍然受支持，但游标必须与请求的排序匹配，并且不能与非零 `offset` 组合。

**下载 Helm 图表：** [⟦T1293⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.54/langsmith-0.18.0-rc.54.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T1294⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.4/langsmith-sandbox-0.18.0-rc.4.tgz)

**2026-11-01**

## langsmith-0.17.36

**LangSmith 版本：** `0.17.63`

* 具有 `role_arn` 的 AWS 代理规则接受 LangSmith 在承担角色时传递的 `session_tags`，让一个角色的策略作用于具有 `${aws:PrincipalTag/<key>}` 的每个沙箱。在角色的信任策略中允许`sts:TagSession`。

**下载 Helm 图表：** [⟦T1300⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.36/langsmith-0.17.36.tgz)

**2026-10-31**

## langsmith-0.18.0-rc.53

**LangSmith 版本：** `0.18.19rc1`

* 此版本打包了与 langsmith-0.18.0-rc.50 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.50](#langsmith-0-18-0-rc-50)发行说明。

**下载 Helm 图表：** [⟦T1302⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.53/langsmith-0.18.0-rc.53.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T1303⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.3/langsmith-sandbox-0.18.0-rc.3.tgz)

**2026-10-30**

## langsmith-0.18.0-rc.52**LangSmith 版本：** `0.18.19rc1`

* 此版本打包了与 langsmith-0.18.0-rc.50 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.50](#langsmith-0-18-0-rc-50)发行说明。

**下载 Helm 图表：** [⟦T1305⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.52/langsmith-0.18.0-rc.52.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T1306⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.3/langsmith-sandbox-0.18.0-rc.3.tgz)

**2026-10-30**

## langsmith-0.17.35

**LangSmith版本：**`0.17.62`

* 工作区管理员可以创建计算机环境并通过 Fleet API 访问配置文件。在环境中创建的代理在应用了这些配置文件的计算机上运行。

**下载 Helm 图表：** [⟦T1308⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.35/langsmith-0.17.35.tgz)

**2026-10-29**

## langsmith-0.17.34

**LangSmith版本：**`0.17.61`

* Agent Builder 使用保存的模型 OAuth 凭据进行聊天、子代理和线程标题。 OAuth 模型保留辅助秘密要求并从瞬时令牌刷新失败中恢复。
* 当加载时间过长时，运行、跟踪和线程页面会显示请求超时消息，而不是报告服务不可用。

**下载 Helm 图表：** [⟦T1310⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.34/langsmith-0.17.34.tgz)

**2026-10-29**

## langsmith-0.18.0-rc.51

**LangSmith版本：**`0.18.19rc1`* 此版本打包了与 langsmith-0.18.0-rc.50 相同的 LangSmith 应用程序版本。有关应用程序更改，请参阅下面的 [langsmith-0.18.0-rc.50](#langsmith-0-18-0-rc-50) 发行说明。
* [Sandboxes](/langsmith/enable-self-hosted-sandboxes)可以在单独的集群中运行。将 `sandboxes.external.enabled` 设置为 `true`，并使用与此版本具有相同 appVersion 的 `langsmith-sandbox` 图表安装运行时。要通过运行时的主机入口路由控制平面调用，请将 `sandboxes.external.hostIngressEndpoint` 设置为 `https://` 原点。
* 沙箱可以使用专用的服务身份验证密钥，通过 `sandboxes.serviceAuth.secret` 或 `sandboxes.serviceAuth.secretKey` 设置，并使用 `previousSecret` 和 `previousSecretKey` 值进行轮换。外部运行时需要不同于`config.apiKeySalt`的专用秘密。
* `sandboxes.clusterName` 设置沙盒运行时集群的名称。在安装时选择它，因为重命名它会隐藏每个现有的沙箱、快照和主机记录。

**下载 Helm 图表：** [⟦T1323⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.51/langsmith-0.18.0-rc.51.tgz)

**沙箱运行时间图表，针对单独集群中的沙箱：** [⟦T1324⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-sandbox-0.18.0-rc.2/langsmith-sandbox-0.18.0-rc.2.tgz)

**2026-10-29**

## langsmith-0.18.0-rc.50

**LangSmith 版本：** `0.18.19rc1`

* 网关使用报告显示输入和输出令牌计数以及成本，从而更轻松地协调使用情况与跟踪项目。* 工作区选择器在搜索结果下方提供带标签、可通过键盘选择的创建操作，并预先填充搜索文本作为工作区名称。没有匹配工作区的侧边栏搜索显示“未找到工作区”。

* GPT-6.1 Terra 可在 Playground 中的 OpenAI 模型下拉列表、模型配置和模型访问建议中找到。默认模型保持不变。

* 使用协议修订版 `2026-07-28` 的 MCP 客户端接收声明响应模式的图形中断的类型化表单，并且图形将 MCP 工具的表单和安全 URL 提示转发给兼容的客户端。不具备所需表单或 URL 功能的客户端会收到明显的错误。

* `POST /api/v1/runs/group` 端点已弃用，日落日期为 2027 年 1 月 31 日，并返回弃用和迁移标头，而不更改其行为。将呼叫者迁移到`POST /api/v2/threads/query`。

* Windows 上的并发 LangSmith CLI 命令可靠地刷新 OAuth 令牌，避免超时和不必要的登录提示。当另一个命令打开配置文件时，也会重试保存刷新的令牌。* 当客户端停止读取时（包括启用加密或自定义 HTTP 中间件时），运行和线程事件流会在 120 秒后释放资源。通过加密或自定义 HTTP 中间件，连接可以保持打开状态，直到客户端断开连接。

* 问题证据标识支持每个链接跟踪的反馈键，从跟踪中的任何范围读取其当前反馈，并在重新链接跟踪时替换引用的键。引擎问题详细信息显示每个问题的引用反馈键和跟踪计数，以及最新引用跟踪的链接。

* 自动跟踪分析将结构跟踪问题报告为单独的跟踪质量问题，而不是将它们合并到元数据摘要中。即使消息或子运行不可用，它也会检查分割跟踪、孤立或未完成的运行以及发送到错误项目的运行。

* Studio 图表显示当前为 Python 和 JavaScript 代理运行的工具的名称。使用提供工具元数据的LangGraph版本，工具节点还显示工具计数和列出其工具的悬停卡。* 注释队列在**协作者设置**下提供“向其他审阅者显示审阅者注释”，允许审阅者在单个、对齐和成对审阅窗格中阅读彼此的注释。该选项默认处于关闭状态，启用后会包含以前编写的注释，而审阅者仍然只能编辑自己的注释。

* GitLab 连接会将令牌轮换到实例限制内支持的生命周期，即使原始令牌明天过期或连接后限制降低也是如此。只允许一天的令牌生命周期的实例仍然不受支持。

* 您可以使用指针或键盘控件冻结排名条形图工具提示以选择和复制值。键盘激活将工具提示锚定到聚焦栏。

* 滚动升级保留了与读取代理存档时间戳的旧应用程序进程的兼容性。迁移会保留现有时间戳并恢复之前删除的列，但无法恢复已删除的时间戳。* 在以前使用事件流端点的线程上运行，遵循其请求的流模式，而不是继承事件流格式。 Studio Graph 模式和流客户端接收调试事件和预期的消息格式。

* `bulk-delete` 和 `delete-all` 等 CLI 命令在删除前要求确认，`online-evaluators bulk-delete` 支持删除具有重复 `--evaluator-id` 选项的多个在线评估器。通过`--yes`跳过`online-evaluators bulk-delete`的确认。

* 当响应超过大小限制时，见解分析会以较小的批次重试跟踪检索，从而防止因响应过大而失败。

* JavaScript 评估支持使用 `uploadRuns` 谓词选择性运行上传，同时在本地保留所有结果并将其包含在摘要评估中。将 `uploadRuns` 设置为 `false` 在本地运行评估，无需创建项目或上传跟踪或反馈。

* 您可以在 **配置评估器** 选择器和“评估器入门”库中按名称、描述、评估器类型或类别搜索评估器模板。使用多个术语的搜索会显示与每个术语匹配的模板。* `langsmith-backend`镜像将传递依赖`dnspython`从2.8.0升级到2.9.0以解析[CVE-2026-114605](https://nvd.nist.gov/vuln/detail/CVE-2026-114605)（CVSS 7.5 High，CWE-674），其[upstream fix](https://github.com/rthalley/dnspython/releases/tag/v2.9.0)防止`dns.name.from_wire_parser`中攻击者控制的DNS压缩指针链导致CPU耗尽或通过恶意 DNS 有线格式消息拒绝服务。该依赖项通过 `langchainplus` > `pydantic[email]` > `email-validator` > `dnspython` 到达，在 `langsmith-insights-engine` 和所有直接工作区依赖项中不存在，并受到根 `[tool.uv]` 中的 `dnspython>=2.9.0` 的约束`constraint-dependencies`因为`email-validator` 2.3.0已经允许`>=2.0.0`，`uv lock --upgrade-package dnspython`使用uv 0.13.4仅更改`uv.lock`中的`dnspython`，并保持锁定`revision`不变。

* 未识别出匹配的线性票证，因为线性 CLI 在此会话中不可用。

* 托管工具强制执行集成管理、配置文件管理和运行时凭据使用的单独权限，同时保留旧的工作区管理器和部署运行时访问权限。在将更新后的 UI 暴露给仅依赖于精细权限的角色之前，请完成后端升级。* 当检查点没有写入时，问题验证重放会保留其他检查点状态，例如待办事项和摘要，从而避免格式错误的历史记录错误。

* JavaScript OpenAI 代理和 Vercel AI SDK 跟踪集成接受根运行和子运行的代理地址，Python OpenAI、Anthropic 和 Gemini 跟踪包装器在 `tracing_extra` 中识别它，不会出现类型检查错误，Python Claude Agent SDK、Google ADK（包括实时）、OpenAI Agents SDK、OpenAI Realtime 和 Gemini Live 集成接受它作为对代理环境而不是项目的根跟踪。 JavaScript 集成和列出的 Python SDK 集成拒绝与项目名称组合的地址，并且创建跟踪的 Python 会话时提供的显式目标将覆盖配置的目标。

* 使用协议修订版 `2026-07-28` 的 MCP 客户端可以批准、拒绝、应答或编辑由 LangChain 的人机交互中间件暂停的工具调用，而不会收到一般错误。 Python 和 JavaScript 代理支持批量审核和每次调用批准，无效的每次调用编辑会返回可纠正的错误。* 仪表板反馈和元数据搜索字段适合狭窄的容器，无需裁剪。

* JavaScript 执行沙箱拒绝依赖于受损 eMudhra 证书颁发机构的 HTTPS 连接。

* 当预配置磁盘不可用时，基于覆盖的沙箱启动速度更快，从而减少沙箱创建突发期间的延迟。

* 通过 `redis.external.connectionUrl` 从 `rediss://` URL 方案派生 TLS 的 Redis 集群连接，与独立 Redis 行为相匹配。 `redis.external.cluster.tlsEnabled` 仅适用于`redis.external.cluster.nodeUris`。

* 您可以使用 `azure/<resource>/<deployment>` 作为模型并使用 `AZURE_FOUNDRY_API_KEY_<RESOURCE>` 中特定于资源的 API 密钥来定位工作区中的多个 Azure 资源，资源名称大写，连字符替换为下划线。现有 `azure/<deployment>` 请求继续使用默认资源和凭据。

* v1 项目创建、upsert 和 `PATCH` 端点返回完整的项目表示，与默认的 `GET` 响应相匹配，并包括具有现有活动的项目的 `last_run_start_time`。响应字段是附加的，但从更新的 OpenAPI 架构独立重新生成的客户端可能需要源更新。* Playwright 浏览器驱动程序和其他子进程从 LangSmith 部署中的后台工作线程启动，而不会崩溃。

* 跨越 360 天以上的批量导出合并空的每小时分区，避免了数千个不必要的稀疏数据导出任务。

* 存储库克隆会在暂时失败后重试一次，从而减少扫描期间连接的存储库显示为断开连接的情况。持续失败出现在扫描上下文中并运行元数据，因此不可用的签出不会被误认为是断开连接的存储库。

* 您可以使用 `--id` 指定工作区，从 CLI 检索、更新和删除工作区。删除保留其确认提示。

* 工作区范围的服务密钥在创建或编辑时支持组织查看器（默认）或受限组织角色，而无需获得对其他工作区的访问权限。新创建的工作区范围的密钥无法创建替换服务密钥，而现有密钥保持不变。* 运行列表（包括分页结果）显示子树令牌和成本总计以及后端支持时的最早的第一个令牌时间戳。 API 客户端可以在 `POST /api/v2/runs/query` 上选择使用 `include_subtree_usage`，同时忽略它会保留现有行为。

* 编码代理结果通过自托管安装上的共享 GitHub 应用程序接收拉取请求和安装事件。事件在后台转发，不会延迟原始 Webhook 响应或使其失败。

* 自托管安装可以通过设置 `ENGINE_GATEWAY_AUTH=llm_auth_proxy` 使用短期 LLM 身份验证代理令牌（而不是静态 API 密钥）对模型网关进行身份验证。此模式需要显式 `GO_ENDPOINT` 并且不能与 `ENGINE_GATEWAY_API_KEY_FILE` 组合。

* 当未提供明确的请求值时，模型请求使用保存的最大令牌和推理工作默认值，包括后备模型。显式请求值优先于已保存的设置，而已保存的设置又优先于内置默认值。* Go、Java、JavaScript 和 Python SDK 支持 v2 运行、跟踪和线程查询的服务器发送事件，而无需更改现有的非流方法。 `langsmith` CLI 通过 `runs streaming query-v2`、`threads streaming query` 和 `traces streaming query` 支持这些查询，包括使用 `--ai-search` 进行 AI 驱动的搜索。

* Playground 实验批次在调度错误后不会自动重试，从而减少响应丢失或发生上游错误时的重复运行和重复模型调用。调度前的失败仍会重试，但模糊失败后的部分结果可能需要手动重新运行。

* Hugging Face PyTorch 检查点加载可防止不安全的反序列化。

* 特制的 Zstandard 压缩数据不再触发解码器恐慌。

* 任务集运行会在超时或重复轮询失败后进行清理之前最后一次尝试捕获已完成的试验及其奖励，以防止这些试验被错误地标记为未运行。* 您可以使用启动运行所需的相同 `tasksets:run` 权限，通过 `POST /v1/platform/tasksets/{taskset_id}/runs/{run_id}/cancellation` 请求异步取消排队、准备或正在运行的任务集运行。重复请求是安全的，并且运行已经完成或完成返回`409`，除非已经请求取消。

* 新的在线评估器默认使用“仅顶级跟踪”过滤器，因此**示例数据**预览和**测试**使用完整跟踪而不是内部步骤。现有保存的评估器保持不变。

* 提示 Webhook 有效负载使用 RFC 3339 时间戳和 UTC 时区指示器（`created_at`），防止需要时区感知时间戳的接收器中解析失败。所有提示 Webhook 事件均使用秒级精度，不带小数秒。

* 当没有进度显示时，Slack 代理会话可避免额外的“思考”回复。在工具调用正确流之前回复到达的文本，而不会跳过或重复文本。* 在编辑器中重新打开已部署的自定义应用程序将恢复已部署的版本并放弃共享工作区中未部署的编辑，包括其他用户的编辑。这适用于新创建的编辑沙箱，而现有沙箱保留以前的行为，直到替换和从未部署的草稿保持不变。

* 在没有 PgBouncer 的自托管安装上列出代理可以避免间歇性超时和 HTTP 500 错误。

* 个人组织中工作区设置的直接链接和书签将打开相应的组织设置页面，而不是显示升级提示。没有组织级别等效链接的链接会打开默认设置页面。

* 在停止和检查点期间缓慢的沙箱内存差异持久性不再阻止不相关的沙箱创建。

* 当当前 SSO 会话无法获得组织邀请时，用户可以切换帐户或登录方法并返回到邀请。邀请链接显示所有可用的登录方法并预填写邀请电子邮件，而不是自动重复使用记住的 SSO 登录信息。* **沙盒**页面上的快照选择器将搜索字段与滚动选项分开，防止长快照列表中的重叠。

* 基于属性的访问策略在创建数据集、项目、实验、提示和沙箱时评估请求的标签，允许管理员限制访问敏感的标签键，编辑器和部署运行时键可以在创建时标记沙箱。升级后，为这些角色添加敏感密钥的拒绝策略，以防止无限制的分配。

* 设置文档链接可打开 API 密钥管理、模型定价和保留自动升级的正确指南。网关策略空状态链接到活动策略选项卡的指南。

* 生成的 CLI 命令不再公开 `--accept`，防止使用 `--accept text/event-stream` 的请求在没有输出的情况下成功退出，并且 ⟦T1384​​⟧ 始终请求 JSON 并且不再接受 `--accept`。专用流命令和 SDK 行为保持不变。* 运行规则 Webhook 标头值对于没有 `rules:update` 的调用者进行屏蔽，包括工作区查看器和只读 API 密钥，从而防止凭据泄露。尝试保存屏蔽占位符会返回 HTTP 400，而不是覆盖存储的凭据。

* 当提供商授予扩展范围而不是其公布的范围时，与 MCP 发现的提供商（例如 Datadog）的 OAuth 连接会成功。令牌交换和刷新接受并记录授予的范围，而手动配置的提供程序保留严格的范围检查。

* CLI 和 Go SDK 配置文件可以从环境变量或命令解析 API 密钥，而不是以明文形式存储它们，尽管 Go SDK 跟踪上传尚不支持这些密钥。使用 `--api-key-env` 或 `--api-key-cmd` 创建 CLI 配置文件。

* 见解分析和报告以及访问跟踪数据的评估需要项目级权限才能读取跟踪及其输入和输出。单独发出访问权限或跟踪条件授予不再授权这些读取。* MCP 工具发现响应包括用于服务器通告图标的可选 `server_icon_url`，经过验证可使用 HTTPS 并匹配服务器的主机和端口。现有缓存的响应会在刷新时或 12 小时缓存过期后获取此元数据。

* 当底层数据库事务提交失败时，基本身份验证、基于会话的 OAuth 和 SCIM 不会缓存成功的身份验证结果。基本身份验证还会在返回成功响应之前拒绝这些失败。

* 编码代理 **Usage** 选项卡将合并率计算为合并的 PR 除以所有 PR，匹配拉取请求计数卡，并通过颜色和可访问标签区分周期比较中的改进和回归。会话长度存储桶链接到匹配的线程，**用户**和**利用**过滤器建议包括跟踪计数排名错过的高成本值。

* 组织范围的访问策略目录公开受支持的资源权限对，以保持策略创作与服务器验证保持一致。访问需要ABAC 授权和访问控制管理权限。* 取消的自定义应用程序请求返回 HTTP 499，而不是内部服务器错误。打开编辑器或创建应用程序时，取消的写入请求会触发检查以确定写入是否成功。

* Agent Builder 使用配置的 OAuth 身份验证来保存自定义模型配置（包括子代理模型），而不会阻止聊天或需要静态提供商 API 密钥。令牌获取和刷新失败会显示可操作的错误，并且其他所需的机密在 API 密钥设置中仍然可见。

* JavaScript SDK 允许您选择 `langsmith auth login` 配置文件和配置文件，并可以选择首选登录而不是 `LANGSMITH_API_KEY`。除非您设置新选项，否则身份验证行为保持不变。

* 连接断开后，重新连接时，`runs.join_stream`和`runs.join`会保留`stream_mode`和`cancel_on_disconnect`。重新连接会保留预期的流模式，无需更新 SDK。* 默认租户摄取限制增加至每分钟 300,000 个事件、每小时 1,000,000 个跟踪请求以及每小时 15GB 的跟踪负载。升级时，使用以前默认设置的租户会自动收到更高的限制，而自定义限制（包括无限值）保持不变。

* 工作区选择器和下拉列表显示每个工作区的数据平面名称和区域，以帮助区分工作区的运行位置。将鼠标悬停在截断的详细信息上可查看完整值。

* 沙箱运行时强制每个集群名称使用一个活动运行时，以防止竞争运行时错误地将主机标记为已消失并停止其沙箱。冲突的运行时会收到 HTTP 409，并且将运行时移动到另一个命名空间或集群可能需要在前一个运行时停止报告后等待最多六分钟。

* 使用基本身份验证的自托管安装可以配置 LLM 身份验证代理，包括启用它并设置其 JWT 受众和允许的 URL，而不会收到 400 错误。现有的许可、权利和受众验证要求仍然适用。* 当沙箱运行时间落后LangSmith超过 72 小时、运行较新版本超过 30 分钟或停止报告时，组织管理员和操作员会看到警告横幅。该横幅提供有关升级或检查哪个组件的指导，而无需强制执行版本对齐。

* 当您离开搜索栏时，会保存最近的过滤器搜索，因此即使您快速离开搜索栏，新应用的搜索也会保留在最近的历史记录中。

* 即使调用者断开连接，失败的沙箱创建也会被清理，从而防止请求取消导致沙箱陷入配置和消耗配额。

* 您可以上传 CSV 以在邀请组织成员时添加电子邮件地址，并删除重复项并报告无效行。当列表超出可用席位或 500 个地址请求限制时，邀请会显示明确的警告并禁用提交，而不是默默地停止地址输入。

* 对于首次运行使用带有 DeltaChannel 的 `durability="exit"` 的线程，在 PostgreSQL 上进行线程历史读取和检查点清理工作。升级后，停止的 TTL 清理和延迟删除会自动恢复，无需迁移。* 无状态运行返回有效的 `Location` 和 `Content-Location` URL，允许客户端在临时线程存在时重新连接到已删除的流，而不会出现 404 错误。 SDK `on_run_created` 回调接收运行的临时 `thread_id`。

* 设置 `http.disable_webhooks` 时，运行和 cron 请求会丢弃提供的 Webhook URL，而不解析其主机名或存储它们。仅包含 Webhook 的 Cron 更新会返回 422 错误，指示 Webhook 已禁用。

* 当客户端停止读取并且在优化流期间 Redis 读取失败时，运行和线程事件流会释放资源。

* 当使用`0`的`Last-Event-ID`或裸毫秒时间戳恢复时，线程流重播事件，并接受负整数（例如`-1`）以从头重播所有事件，而不是返回422验证错误。线程流和运行连接也接受 `<ms>-*` ID，不会出现错误。

* 授权管理员可以在确认完整的策略名称后删除访问策略，并警告删除可能会更改访问权限并删除角色和团队附件。失败的删除会显示错误并保持策略可供重试。* 数据集和实验 CSV 下载提供单行选项，用文字 `\r` 和 `\n` 序列替换单元格内的换行符，以实现下游解析器兼容性。默认情况下，下载保留原始单元格值，JSONL 导出保持不变。

* 使用旧版 `messages` 流模式的 JavaScript 图表将每个模型回复保留在单个消息 ID 下，从而对齐元数据、部分更新和完成事件。 Anthropic 回复不再显示为空消息，后跟单独的短信。

* LangSmith的MCP服务器将空可选参数视为省略，防止查询运行或推送提示时出现错误参数冲突。空游标从第一页开始，而空过滤器则从查询中排除。

* 在可视化或 JSON 模式下创建访问策略时，您可以选择多个角色，并从策略详细信息中附加或删除角色。分配的角色提供只读基本权限预览，包括没有策略管理权限的用户。* `events` 流模式忽略标记为 `nostream` 的运行事件，包括其子运行，因此标记的模型调用不会通过此模式公开令牌。 JavaScript 图表还支持`langsmith:nostream`，而其他流模式保持不变。

* 注释队列 API 接受评分细则项目的 `required_if` 和 `visible_if` 条件，规则仅限于引用评分细则中较早的项目。 API 存储并验证这些条件，但不强制执行条件要求或可见性。

* 注释队列侧边栏行同时显示运行名称、输入预览和短 ID，使具有相同名称的项目更容易区分。悬停可显示完整的 ID 和详细信息，键盘导航使焦点与所选行保持一致。

* BYOC 数据平面需要显式本地引擎注册，而不是从LangSmith 云继承注册。升级时，取消设置的注册默认为关闭，并且需要明确选择加入，而现有的显式开/关选择保持不变。

* CLI 命令`runs list`、`run list` 和`run export` 支持大于 1,000 的 `--limit` 值，不会出现页面大小错误，自动获取附加页面直至请求的限制。* 没有任何。使用[Claude Code](https://claude.com/claude-code)生成。

* 当原始运行请求具有等效的 `runs list`、`traces list` 或 `runs get` 命令时，`langsmith api` 命令将提示打印到 `stderr`。标准输出保持不变。

* 当身份验证因 401 或 403 失败时，CLI 每次运行都会打印一次故障排除提示，涵盖端点配置、撤销密钥、工作区访问和再次登录。错误响应和标准输出保持不变。

* 修复了安全漏洞。有关详细信息，请参阅 CVE-2026-114605。

**下载 Helm 图表：** [⟦T1423⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.50/langsmith-0.18.0-rc.50.tgz)

**2026-10-29**

## langsmith-0.18.0-rc.49

**LangSmith版本：**`0.18.17rc1`

* 此版本打包了与 langsmith-0.18.0-rc.45 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.45](#langsmith-0-18-0-rc-45)发行说明。

**下载 Helm 图表：** [⟦T1425⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.49/langsmith-0.18.0-rc.49.tgz)

**2026-10-29**

## langsmith-0.17.33

**LangSmith版本：**`0.17.59`

* 此版本包含与 langsmith-0.17.31 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.31](#langsmith-0-17-31)发行说明。

**下载 Helm 图表：** [⟦T1427⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.33/langsmith-0.17.33.tgz)

**2026-10-29**

## langsmith-0.18.0-rc.48

**LangSmith 版本：** `0.18.17rc1`* 此版本打包了与 langsmith-0.18.0-rc.45 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.45](#langsmith-0-18-0-rc-45)发行说明。

**下载 Helm 图表：** [⟦T1429⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.48/langsmith-0.18.0-rc.48.tgz)

**2026-10-29**

## langsmith-0.17.32

**LangSmith 版本：** `0.17.59`

* 此版本包含与 langsmith-0.17.31 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.31](#langsmith-0-17-31)发行说明。

**下载 Helm 图表：** [⟦T1431⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.32/langsmith-0.17.32.tgz)

**2026-10-28**

## langsmith-0.17.31

**LangSmith 版本：** `0.17.59`

* LLM 网关可以使用 Entra ID 服务主体（而不是 API 密钥）调用 Azure AI Foundry，而具有 `AZURE_FOUNDRY_API_KEY` 的工作区继续使用该密钥。将 `AZURE_TENANT_ID`、`AZURE_CLIENT_ID` 和 `AZURE_CLIENT_SECRET` 添加到工作区机密以使用服务主体。
* 运行列表显示父级和中间运行（包括其后代）的令牌使用情况和成本总计。第一个令牌计时使用每次运行的子树中最早观察到的时间戳。

**下载 Helm 图表：** [⟦T1437⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.31/langsmith-0.17.31.tgz)

**2026-10-28**

## langsmith-0.18.0-rc.47

**LangSmith 版本：** `0.18.17rc1`

* 此版本打包了与 langsmith-0.18.0-rc.45 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.45](#langsmith-0-18-0-rc-45)发行说明。

**下载 Helm 图表：** [⟦T1439⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.47/langsmith-0.18.0-rc.47.tgz)

**2026-10-27**## langsmith-0.17.30

**LangSmith 版本：** `0.17.58`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1441⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.30/langsmith-0.17.30.tgz)

**2026-10-27**

## langsmith-0.18.0-rc.46

**LangSmith 版本：** `0.18.17rc1`

* 此版本打包了与 langsmith-0.18.0-rc.45 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.45](#langsmith-0-18-0-rc-45)发行说明。

**下载 Helm 图表：** [⟦T1443⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.46/langsmith-0.18.0-rc.46.tgz)

**2026-10-27**

## langsmith-0.17.29

**LangSmith 版本：** `0.17.57`

* 此版本包含与 langsmith-0.17.27 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.27](#langsmith-0-17-27)发行说明。

**下载 Helm 图表：** [⟦T1445⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.29/langsmith-0.17.29.tgz)

**2026-10-27**

## langsmith-0.17.28

**LangSmith 版本：** `0.17.57`

* 此版本包含与 langsmith-0.17.27 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.27](#langsmith-0-17-27)发行说明。

**下载 Helm 图表：** [⟦T1447⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.28/langsmith-0.17.28.tgz)

**2026-10-27**

## langsmith-0.17.27

**LangSmith 版本：** `0.17.57`

* 内部改进和维护更新

* 修复了安全漏洞。有关详细信息，请参阅 CVE-2026-114605。

**下载 Helm 图表：** [⟦T1449⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.27/langsmith-0.17.27.tgz)

**2026-10-26**

## langsmith-0.17.26

**LangSmith版本：** `0.17.56`

* 内部改进和维护更新**下载 Helm 图表：** [⟦T1451⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.26/langsmith-0.17.26.tgz)

**2026-10-26**

## langsmith-0.18.0-rc.45

**LangSmith 版本：** `0.18.17rc1`

* Python SDK 在刷新返回之前完成发送缓冲运行，从而防止进程立即退出时丢失跟踪。无论有没有压缩，这都适用。

* 沙箱突变，包括更新、启动/停止操作、浏览器更改和服务 URL/链接操作，始终需要运行时访问授权。拒绝的请求返回 HTTP 403，授权错误会使用 HTTP 500 阻止操作。

* 沙箱 TCP 转发拒绝超过可配置限制的连接，默认为每个沙箱 128 个，每个主机进程 4,096 个，当文件描述符受到限制时，主机限制较低。缓冲转发和连接清理限制了描述符的使用，但替换零拷贝转发可能会影响吞吐量。

* 工作区 MCP 连接拒绝跨源重定向，以防止自定义凭据标头泄漏，同时允许同源重定向。注册使用其最终 URL 重定向到不同源的 MCP 服务器，即使未配置身份验证也是如此。* API 键设置保留列宽和可见性，在分页之前搜索所有结果，在 URL 中存储过滤器，并使用完整架构导出 CSV。分配给多个工作区的密钥提供可搜索的工作区列表，并且可以从密钥创建对话框访问最长到期设置。

* 即使运行缺少 Git 修订版，根本原因分析也会调查指标回归。它使用连接的存储库中的有时间限制的更改范围来识别负责的拉取请求。

* `/v2/run/analytics` 端点在单个请求中聚合多个指标，例如令牌使用情况和成本，从而消除了每个指标的单独请求。

* `/v1/platform/workspaces/current/info` 的 `GET` 和 `PATCH` 响应包括配置的 `LANGSMITH_URL` 中的 `dashboard_url`，帮助客户找到与 API 分开托管的仪表板。 URL 保留配置的路径前缀并删除尾部斜杠。

* 跟随模式下的嵌入式浏览器窗口保持静止，直到您将鼠标悬停在边缘平移区域上，而不是随着每次指针移动而平移。观看者在显示屏幕之前等待第一帧，以避免图像占位符损坏。* 在 BYOC 部署中，当使用限制缓存处于冷态时，将运行添加到注释队列的规则不再失败并出现 401“无效令牌”错误。

* 当批次开始但尚未处理任何数据时，自动化规则回填进度不再夸大完成情况。先前完成的进度仍然准确反映。

* 您可以检索、创建和撤销与 `langsmith datasets share get`、`create` 和 `delete-all` 的公共数据集共享。共享已共享的数据集会返回 HTTP 200 的现有令牌，而不是因 HTTP 409 失败。

* 网关 **使用情况** 选项卡支持通过 **自定义维度** 选项按任何自定义 `X-Gateway-*` 标头对支出进行分组，无需支出政策。标头值深入分析按模型、提供商、用户或 API 密钥显示支出，并链接到匹配的跟踪。

* 保存在注释队列规则和运行页面反馈卡中后，数字分类反馈标签仍处于可见状态。再次单击选定的标签可清除反馈。

* 您可以使用`langsmith datasets splits get`和`langsmith datasets splits create`检索和创建数据集拆分。* 瀑布时间轴标签避免了长时间运行和窄面板中的重叠，同时在放大时保留细节。一分钟或更长时间的经过时间以分钟显示，需要时保留一位小数，而较短的时间则以秒为单位显示。

* Gemini 文本转语音和转录运行使用正确的音频定价，而不是显示零成本。当模型缺少输出价格时，顶点模型定价更新不再失败。

* Webhook 凭据修复通过修复早期迁移期间使用占位符密钥加密的凭据来恢复受影响 Webhook 的交付。

* 在网关模拟器中选择 **查看跟踪** 将在侧窗格中打开跟踪，使模拟器和响应保持可见并保留选定的数据平面。无需访问网关 **Traces** 选项卡即可打开跟踪。

* `GET` 和 `POST /threads/{thread_id}/history` 接受 `select` 仅返回指定字段，包括单个状态值，例如 `values.messages`。在 PostgreSQL 支持的服务器上，字段选择还可以避免加载未选择的状态，从而减少大型历史记录的内存使用。* 在版本 0.16 之前的自托管部署中，`langsmith traces get TRACE_ID` 搜索工作区而不需要 `--project`，而 `--project`、`--project-id` 或 `LANGSMITH_PROJECT` 可以缩小查找范围。 0.16 及更高版本上的部署仍然需要一个项目。

* 您可以通过`langsmith settings list`查看当前工作空间的ID、显示名称和句柄，或者通过`--workspace`选择工作空间。

* 您可以使用带有 `langsmith public runs retrieve` 和 `langsmith public runs query` 的共享令牌来检索和查询公开共享的运行。尽管这些端点不需要身份验证，CLI 仍然需要 API 密钥或登录名。

* 您可以使用`langsmith projects update`、`resolve`和`dashboard`更新和解决项目并打开其仪表板。 CLI 还支持更新和删除项目见解、检索其运行以及创建见解配置。

* 您可以通过`langsmith product-feedback retrieve --id <id>`检索之前提交的产品反馈备注，包括通过`langsmith report`发送的备注。

* 组织管理员可以使用 API 密钥或 OAuth 配置文件通过 `langsmith workspaces create` 创建工作区。

* 您可以创建和更新在线评估者并使用`langsmith online-evaluators create`、`update`和`spend`查看他们的支出。

* 您可以使用 Java SDK 创建外部代理，而无需显式指定代理类型。* CLI 支持检索、更新和删除运行反馈、创建反馈令牌、使用令牌提交反馈以及删除反馈配置，并且不再支持已弃用的 `langsmith feedback "<note>"` 别名。请使用 `langsmith report` 代替。

* `langsmith` CLI 支持检索、更新、删除和填充注释队列、管理队列项以及检查其状态、计数和位置，但不支持创建或列出队列。使用 `langsmith annotation-queues retrieve-queues --run-id` 查找队列 ID。

* 使用新导航体验创建的工作空间可以切换回经典体验。

* 对 OpenAI 和 Anthropic 的自带密钥调用的跟踪包括经过编辑的提供商 API 密钥提示，可帮助您识别调用使用的密钥并将使用情况与提供商费用进行协调。

* `langsmith sandboxes` CLI 支持注册表操作、测试版浏览器命令、服务 URL 共享、按名称查找快照和使用费用查询，测试版浏览器命令不支持浏览器删除和附件创建。专用命令支持使用 `sandboxes registries update --new-name` 进行注册表更新，并使用 `sandboxes browsers attachments create --window-name` 创建浏览器附件，其中 `--name` 标识现有注册表或浏览器。* 您可以使用`langsmith examples retrieve`、`update`、`retrieve-count`、`delete-all`、`langsmith examples bulk create`来检索和更新数据集示例、统计示例、删除所有示例以及批量创建示例。

* 您可以使用 `langsmith datasets update-tags` 标记按时间戳或现有标签选择的数据集版本，如果标签已存在则移动该标签。更新响应包含版本上的所有标签，而不是返回`null`。

* Open SWE 的问题验证重放保留签名的运行上下文，允许存储库签出和经过身份验证的 GitHub 访问正常工作。

* 您可以使用 `langsmith datasets clone` 将示例从一个数据集复制到另一个数据集。

* 您可以隐藏和显示 Studio 的右侧交互/跟踪面板。它的隐藏状态在图形/聊天切换和页面重新加载时持续存在，并且显示它恢复其之前的宽度。* example-list API 支持 `exclude_default_fields=true` 仅返回显式选择的字段，没有默认字段或未选择的 `null` 占位符，包括带有 `select=id` 的仅 ID 响应。 Python SDK 的同步和异步 `list_examples` 方法公开类型化、记录的 `select` 和 `exclude_default_fields` 选项，而 JavaScript SDK 的 `listExamples` 支持 `select` 和 `excludeDefaultFields`，允许在保留省略这些选项的请求的情况下进行选定字段检索，而无需下载输入不变。

* 新用户可以通过`langsmith auth signup`开始帐户注册，并在入职后完成CLI授权，而不是陷入“无法加载组织”的困境。

* Custom roles support granular workspace permissions with independent selections in the role editor.现有角色、角色 API 集成和 Terraform 配置保持兼容，包括结合了旧版权限和细化权限的角色。

* Hovering anywhere on an evaluator's selection button shows its full description in a tooltip when the description is truncated.* 世界文件夹上传需要`environment-spec.yaml`或`world/environment-spec.yaml`。运行创建会验证固定到所选任务的世界版本，并针对缺少或不完整的世界规范返回 HTTP 400，而不是对稍后失败的运行进行排队。

* 当多部分批处理可用时，JavaScript SDK 会对包含 `traceId` 的 `createFeedback` 调用进行批处理，并挂起跟踪上传（设置 `extendTraceRetention: false` 时除外），并且批处理调用会在传递之前解析，并记录发送错误而不是抛出错误。使用`awaitPendingTraceBatches()`或在手动冲水模式下使用`flush()`等待交付。

* 日期范围选择器在短屏幕上停留在视口内，在选择日期时保持**取消**和**应用**可访问，包括在注释队列的**下载 CSV** 对话框中。

* 当处理跨越一小时边界时，自动化规则会正确考虑待处理的运行。

* 使用 gRPC 检查点的工厂图的历史读取、状态读取以及单个或批量状态更新不再因服务器错误而失败。

* API 密钥表等表格显示水平滚动条，使屏幕外的列和操作可以在较小的屏幕上访问。* Python SDK 提供了一个帮助程序，用于解析跟踪目标、优先考虑显式项目或地址而不是环境设置并回退到默认项目。 It validates addresses and rejects conflicting or incomplete destination settings.

* 使用带有 PKCE 的 OAuth (`AUTH_TYPE=oauth`) 的自托管安装向组织管理者显示可忽略的弃用警告，以及迁移到客户端机密身份验证的指南的链接。

* 使用 React `useStream` 钩子和 `onToolEvent` 或 `toolProgress` 的应用程序可以通过 v1 运行端点发送消息，而不会出现 422 错误或意外的工具事件错误。 These endpoints accept `stream_mode: "tools"` but do not emit tool events.

* Thread streams honor the `stream_mode` filter sent by the Python and JavaScript SDKs instead of returning every run event. Filters support repeated query parameters, JSON arrays, and comma-separated values.

* 当流事件无法发布时，运行会继续完成并保存其最终状态，而不是提前停止并错误地记录为成功。超时运行会在其流上发出 `TimeoutError` 事件，并且当客户端与 `Last-Event-ID` 重新连接时，可恢复运行在 `messages` 模式下重放消息事件。* 在启用子图的旧版`messages`模式下流式传输的JavaScript图会发出`messages/complete`事件，而不会将子图消息误报为根图消息，并且混合JavaScript/Python内存部署保留Python检查点中断。间歇性 JavaScript 进程崩溃在四次生命周期退出后不再停止整个服务器，因为服务器仅在十分钟内四次退出后停止重新启动。

* API connections recover faster after restarts, avoiding prolonged 500 errors. Thread streams release server resources promptly when clients disconnect.

* You can update datasets with `langsmith datasets update`, leaving omitted fields unchanged while replacing schemas, metadata, and transformations in full.更新拒绝未在数据集上运行的 `null` 名称和基线实验，并且 `patch_examples` 仅适用于架构或转换更改，并且无法修改其他数据集中的示例。

* `langsmith info list`命令显示服务器信息，包括版本、实例标志、批量摄取配置和最大SDK版本。* 工作区管理通过匹配的 UI 控件支持特定于操作的权限，而现有的 `workspaces:manage` 授予仍然有效，并且独立权限要求仍然适用。分配 API 密钥角色需要每个目标工作区中的角色分配权限，禁用默认模型还需要清除默认模型的权限。

* 当存储中断导致正在运行的沙箱的文件系统变为只读时，其主机通常会在两分钟内自动重新启动沙箱，因此您无需停止并启动它来恢复写入。

* 模型回退策略支持通过 API 进行可选的 `ejection` 配置，以在时间窗口内发生可配置数量的触发失败后暂时跳过候选者，同时从不跳过最后一个候选者。 Editing and saving a policy in the UI removes this configuration until UI support is available.

* Agent overview pages consistently show the updated layout, header, and profile.编码代理保留其单独的概述。

* 沙箱评估器 **测试** 失败会在可扩展的错误详细信息中显示回溯，帮助您识别失败的评估器函数和行，而不是仅看到异常消息。* 仅服务密钥调用方（包括运行规则和评估程序）可以同步跟踪项目并查找组织用户信息，而不会在自带云部署中出现身份验证错误。

* 即使使用共享注释队列自定义视图的其他队列被访问控制隐藏或使用计数不可用，保存共享注释队列自定义视图也会要求确认，并且计数不再上限为 100 个队列。仅当创建或编辑自定义视图时，队列页面上的 Polly 聊天才可用。

* 您可以通过拖动列标签或空白标题空间来重新排序表格列，而不是瞄准小按钮。悬停或键盘焦点上会出现拖动夹点，而排序、列菜单和调整大小仍然是单独的交互。

* 当刷新令牌被拒绝或过期令牌缺少刷新令牌时，OAuth 令牌及其代理连接保持不变，从而允许帐户重新连接而不会丢失连接。后台授权检查还会更新令牌状态，而无需启动 OAuth 同意流程。* 自定义应用程序构建和编辑提供定期进度更新，并在 45 分钟后暂停，以便您可以在继续之前查看预览。停滞的模型流会在 90 秒后超时，没有输出并重试一次，而命令会在两分钟后停止，对于软件包安装则为十分钟。

* 代理评估器跟踪的范围仅限于当前代理。评估者支出图表不再提供项目/数据集分组，而工作区支出仍按评估者分组。

* 注释队列侧边栏显示运行名称、输入预览和相对开始时间，而不是没有预览的截断 ID。线程行显示聊天图标和第一条用户消息，使队列项目更容易区分。

* 组织可以使用 `ENGINE_MODEL_PROVIDERS` 中的 `anthropic_gateway` 和 `openai_gateway` 通过安装的网关路由 Claude 和 GPT 请求，所选网关优先于直接提供商。 `ENGINE_GATEWAY_APIS` 设置声明网关支持哪些 API，未配置的网关提供商不可用。* 您可以使用 Slack 的本机 **停止** 按钮取消在 Slack 中启动的代理运行，现有 Slack 应用程序在其通道设置下次同步清单时将获得该按钮。客户拥有的应用程序使用其实际授予的权限，在重新部署活动通道时刷新它们，并在授予所需权限时显示**停止**，同时生成的清单请求代理视图支持。

* Slack 代理会话将思维进度、工具调用状态和回复文本流式传输到一条消息中，旁边有 **停止** 按钮。如果流式传输无法启动，回复将继续显示为常规消息。

* Slack 运行进度在时间线或计划视图中显示代理提供的状态消息和任务步骤。当未提供自定义状态时，默认进度消息仍然是后备。

* 松弛反馈按钮点击（包括赞成和反对评级）会到达连接的座席。转发按钮交互和模式提交不再包含 Slack 的旧版验证令牌。* 重新部署 Slack 通道而不重新发送凭据会保留其活跃的客户拥有的 Slack 应用程序，而不是重置通道。客户拥有的应用程序还可以在源部署上明确确认和更新权限的情况下在部署之间移动，并且删除的通道不再阻止应用程序重用。

* 问题验证可以通过使用保存的运行或跟踪中的图形元数据来重播其配置省略图形名称的已保存运行，而不是让问题不确定。

* 通过 API 创建评估器会验证评估器类型是否与其保存的提示中的模型匹配，并且现有评估器无法在 JEV 和常规 AI 判断类型之间切换。创建一个新的求值器以使用不同的类型。

* 通过 Amazon Bedrock Runtime 对 Anthropic Claude 的网关调用会产生跟踪、支出记录和策略违规记录，包括推理配置文件和流响应。

* 您可以通过`/v1/agent-auth/apps`注册现有的Linear OAuth应用程序。创建和删除这些应用程序需要部署更新权限，而不是工作区管理访问权限。* 当您在大型示例之间切换时，数据集示例侧面板中的扩展部分会刷新，因此它们的内容与所选示例相匹配，而不是显示前一个示例中的数据。

* 当仅选择一个实验时，实验比较页面上的共享跟踪链接加载时不会出现“出现问题”错误，即使跟踪的行尚未加载到表中也是如此。

* JavaScript 图形可以使用 SDK 客户端通过将 `langgraph_api:url` 上下文变量传递为 `apiUrl` 来调用自己的部署，包括自定义身份验证。这些调用保留运行的用户上下文，因此授权规则和线程所有权可以正确应用。

* 安全修复程序解决了 Brotli 解码器漏洞 (CVE-2026-111497)，该漏洞会触发来自用户控制的 URL（例如 Webhook 目标和自定义模型端点）的压缩响应。* 使用捆绑操作员的自托管部署支持通过部署 UI 或 `extra_manifests` API 字段附加 `ServiceAccount` 和 `SecretProviderClass` 资源，部署更新用户能够在部署设置中查看和编辑保存的资源，编辑器显示所需的部署资源名称加上-`-` 前缀和 `SecretProviderClass`资源仅限于 Pod 工作负载身份和记录的提供程序参数。使用 Helm `config.deployment.extraManifestsEnabled` 启用此默认关闭功能，并且不包含凭据，因为清单以明文形式存储。

* 使用手动 OAuth 创建或编辑 MCP 服务器需要 OAuth 提供程序。失败的保存会显示内联错误并保留输入的值，而自动每用户 OAuth 可以在没有提供商 ID 的情况下继续工作。

* 当服务器在初始获取期间发送连续的 SSE ping 时，MCP 工具发现不再停止。发现强制实施总超时并将超时握手报告为上游不可用，而不是误导性身份验证错误。* 工作区管理员可以使用 `PATCH /v1/managed-tools/servers/{id}` 为整个工作区启用或禁用个人和内置 MCP 服务器。禁用的服务器会拒绝所有用户（包括管理员）的呼叫，并且他们的工具将从工具包中删除。

* 工作区管理员可以使用 `GET /v1/managed-tools/servers?owned_by=any` 列出工作区成员的个人 MCP 服务器并识别其所有者，而无需暴露连接详细信息或凭据。默认服务器列表保持不变。

* 精细的工作区权限使管理员可以独立委派凭据元数据访问、凭据管理和连接操作。现有 `workspaces:manage` 授予保留对这些操作的访问权限。

* 沙盒标签使用资源标签权限，Hub 句柄设置使用工作区设置权限，Hub UI 反映用户的访问权限。现有的 `workspaces:manage` 访问权限与细化权限仍然受支持。

* 修复了安全漏洞。有关详细信息，请参阅 CVE-2026-111497。

**下载 Helm 图表：** [⟦T1554⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.45/langsmith-0.18.0-rc.45.tgz)

**2026-10-26**

## langsmith-0.18.0-rc.44

**LangSmith 版本：** `0.18.14rc1`

* 此版本打包了与 langsmith-0.18.0-rc.37 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.37](#langsmith-0-18-0-rc-37)发行说明。**下载 Helm 图表：** [⟦T1556⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.44/langsmith-0.18.0-rc.44.tgz)

**2026-10-24**

## langsmith-0.17.25

**LangSmith 版本：** `0.17.53`

* 引擎在 OpenAI 模型上运行，在请求超过 272K 输入令牌之前汇总其历史记录，这是 OpenAI 以长上下文费率对整个请求进行计费的阈值。从 Claude 回退到 OpenAI 的运行使用相同的限制。
* 新的舰队代理默认为每用户连接，因此每个人都连接自己的帐户。导出的代理 ZIP 文件在导入时会保留代理的连接格式。
* 当存储中断导致正在运行的沙箱的文件系统变为只读时，其主机通常会在两分钟内自动重新启动沙箱。这将恢复写入，而无需您停止和启动沙箱。

**下载 Helm 图表：** [⟦T1558⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.25/langsmith-0.17.25.tgz)

**2026-10-24**

## langsmith-0.16.47

**LangSmith 版本：** `0.16.75`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1560⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.47/langsmith-0.16.47.tgz)

**2026-10-24**

## langsmith-0.18.0-rc.43

**LangSmith版本：**`0.18.14rc1`

* 此版本打包了与 langsmith-0.18.0-rc.37 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.37](#langsmith-0-18-0-rc-37)发行说明。

**下载 Helm 图表：** [⟦T1562⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.43/langsmith-0.18.0-rc.43.tgz)

**2026-10-22**## langsmith-0.18.0-rc.42

**LangSmith 版本：** `0.18.14rc1`

* 此版本包含与 langsmith-0.18.0-rc.37 相同的 LangSmith 应用程序版本。请参阅下面的 [langsmith-0.18.0-rc.37](#langsmith-0-18-0-rc-37) 发行说明。

**下载 Helm 图表：** [⟦T1564⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.42/langsmith-0.18.0-rc.42.tgz)

**2026-10-22**

## langsmith-0.18.0-rc.41

**LangSmith版本：**`0.18.14rc1`

* 此版本打包了与 langsmith-0.18.0-rc.37 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.37](#langsmith-0-18-0-rc-37)发行说明。

**下载 Helm 图表：** [⟦T1566⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.41/langsmith-0.18.0-rc.41.tgz)

**2026-10-22**

## langsmith-0.17.24

**LangSmith版本：**`0.17.52`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1568⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.24/langsmith-0.17.24.tgz)

**2026-10-22**

## langsmith-0.17.23

**LangSmith版本：** `0.17.51`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1570⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.23/langsmith-0.17.23.tgz)

**2026-10-22**

## langsmith-0.16.46

**LangSmith 版本：** `0.16.74`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1572⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.46/langsmith-0.16.46.tgz)

**2026-10-21**

## langsmith-0.18.0-rc.40

**LangSmith 版本：** `0.18.14rc1`

* 此版本打包了与 langsmith-0.18.0-rc.37 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.37](#langsmith-0-18-0-rc-37)发行说明。

**下载 Helm 图表：** [⟦T1574⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.40/langsmith-0.18.0-rc.40.tgz)

**2026-10-21**## langsmith-0.17.22

**LangSmith 版本：** `0.17.49`

* 当 `GO_INGESTION_CONCURRENCY_PER_CPU` 未设置时，每个摄取队列 Pod 在其 CPU 限制内每个 CPU 运行 8 个任务，上限为节点的 CPU 计数。如果您的摄取队列 Pod 的 CPU 少于 1 个，请将其 CPU 限制提高到图表的 2 个 CPU 限制或设置 `GO_INGESTION_CONCURRENCY_PER_CPU=1`。
* 使用您自己的模型提供程序的引擎运行不再中途停止并出现 `Invalid signature in thinking block` 错误。引擎还在总结之前保留更多的运行历史记录。

**下载 Helm 图表：** [⟦T1579⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.22/langsmith-0.17.22.tgz)

**2026-10-21**

## langsmith-0.17.21

**LangSmith 版本：** `0.17.48`

* 按住 Command 键单击或按住 Ctrl 键单击轨迹表中的轨迹，以在新选项卡中将其打开。定期点击会继续打开侧面板。

**下载 Helm 图表：** [⟦T1581⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.21/langsmith-0.17.21.tgz)

**2026-10-21**

## langsmith-0.16.45

**LangSmith 版本：** `0.16.73`

* 按住 Command 键单击或按住 Ctrl 键单击轨迹表中的轨迹，以在新选项卡中将其打开。定期点击会继续打开侧面板。

**下载 Helm 图表：** [⟦T1583⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.45/langsmith-0.16.45.tgz)

**2026-10-21**

## langsmith-0.18.0-rc.39

**LangSmith 版本：** `0.18.14rc1`

* 此版本打包了与 langsmith-0.18.0-rc.37 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.37](#langsmith-0-18-0-rc-37)发行说明。**下载 Helm 图表：** [⟦T1585⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.39/langsmith-0.18.0-rc.39.tgz)

**2026-10-20**

## langsmith-0.17.20

**LangSmith版本：** `0.17.47`

* 舰队记录新 UI 和 API 运行的小写用户电子邮件，因此电子邮件大小写不会将使用情况拆分为单独的用户行。
* 您可以选择将哪些默认警报字段包含在 Webhook 正文中，或者忽略接收器（例如需要特定负载的 Google Chat）的所有默认字段。

**下载 Helm 图表：** [⟦T1587⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.20/langsmith-0.17.20.tgz)

**2026-10-20**

## langsmith-0.17.19

**LangSmith版本：** `0.17.46`

* 队列工作线程在 pod CPU 限制的每个 CPU（而不是节点）上运行 `GO_INGESTION_CONCURRENCY_PER_CPU` 任务，从而保持跨节点大小的任务计数一致（默认图表中每个摄取队列 pod 运行 2 个任务）。要运行更多任务，请在 `ingestQueue.deployment.extraEnv` 中设置 `GO_INGESTION_CONCURRENCY_PER_CPU`。
* 当查询服务报告资源耗尽时，API 请求返回 HTTP 429 而不是 HTTP 503，从而允许客户端正确处理限制。
* 基岩模型配置支持自动路由或显式选择基岩运行时或基岩地幔端点。当 AWS 权限仅允许访问一个端点时，这支持通过两个端点可用的模型。

**下载 Helm 图表：** [⟦T1592⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.19/langsmith-0.17.19.tgz)

**2026-10-20**

## langsmith-0.16.44**LangSmith版本：**`0.16.72`

* 您可以选择将哪些默认警报字段包含在 Webhook 正文中，或者忽略接收器（例如需要特定负载的 Google Chat）的所有默认字段。

**下载 Helm 图表：** [⟦T1594⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.44/langsmith-0.16.44.tgz)

**2026-10-19**

## langsmith-0.18.0-rc.38

**LangSmith 版本：** `0.18.14rc1`

* 此版本打包了与 langsmith-0.18.0-rc.37 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.37](#langsmith-0-18-0-rc-37)发行说明。

**下载 Helm 图表：** [⟦T1596⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.38/langsmith-0.18.0-rc.38.tgz)

**2026-10-19**

## langsmith-0.18.0-rc.37

**LangSmith 版本：** `0.18.14rc1`* 组织设置支持仅限于一个或多个工作区的跟踪 API 密钥。这些组织拥有的密钥提交跟踪并创建跟踪项目，而无需授予对存储的跟踪或管理操作的访问权限。它们使用服务密钥过期策略，授权密钥管理员可以删除它们。专用的“跟踪”选项卡提供搜索、分页和 CSV 导出功能。
* 当 SDK 调用包含请求选项（例如中止信号）时，跟踪输入视图将 OpenAI 响应和聊天完成输入显示为消息卡，而不是原始数据树。 JSON 视图保留完整的原始输入，包括请求选项和元数据。
* 组织范围的 Playground 模型设置支持读取和更新，无需 `X-Tenant-Id` 标头。读取需要`organization:read`，更改需要`organization:manage-model-configs`。
* 通过作业队列从保存的配置生成的见解报告包括跟踪反馈。* 线程事件流在流开始之前返回 HTTP 403/404（表示访问失败）和 422（表示格式错误的线程 ID），从而避免 HTTP 200 之后可能触发无休止重新连接的一般错误。 WebSocket 流公开相应的关闭代码（4403、4404 和 4422），并且具有自定义授权过滤器的 HTTP 订阅对于尚不存在的线程返回 404。
* 在协议 v2 API 上，活动运行期间的`run.start` 输入立即遵循多任务策略（默认排队），无需等待最多五秒，并且在应答中断过程中或在没有打开中断的情况下取消后，消息不会被丢弃。在活动运行期间通过 HTTP 客户端应答中断时使用 `input.respond`。
* 授予组织范围的团队对工作区的访问权限会自动创建工作区团队，撤销访问权限则会将其删除。工作区团队一开始没有继承的成员或策略，并且无法直接通过团队 API 创建、编辑或删除。* 综合分数选择器包括所有带有数字分数的反馈键，包括带有分类反馈配置的键和没有配置的键。这些键不再从选择器中消失。
* Playground 隐藏了 OpenAI Responses API 模型不受支持的 `seed` 设置，并使推理设置与所选 API 模式保持一致。对于 OpenAI 和 Azure OpenAI 响应 API 模型，具有不受支持的 `seed` 或 `input_schema` 设置的请求将返回 422 错误，该错误标识字段而不公开其值。调用有 290 秒的限制，保留较短的调用者超时和取消，并在入口超时之前返回可操作的 504 错误。
* 模型定价 API 支持由一个或多个提供商进行不区分大小写的过滤并按开始日期排序。新的`GET /model-price-map/providers`端点列出了提供商及其模型定价条目计数。 **设置** > **模型定价** 支持相同的过滤和排序，并保留 URL 中的选择。
* 打开属于某个线程的排队运行会在线程窗格中显示完整的对话，并选择“轨迹”选项卡。没有线程的运行继续在运行窗格中打开。* 当您在运算符后键入时，过滤查询会隐藏尾随 `AND` 或 `OR` 的错误。当您离开过滤器栏或将光标移动到运算符之前时，错误会返回。
* 连接到 JavaScript 代理服务器时，Studio 不再显示不必要的跟踪升级警告。
* 反馈过滤器建议将数字分数与文本值和类别标签区分开来。选择一个键入的反馈字段来构建跟踪和线程过滤器。
* 评估器规​​则错误仅包含异常，而不包含完整的响应负载，防止过大的错误消息导致数据库错误和规则执行失败。
* 在注释队列中，“查看项目”窗格的“详细信息”选项卡完整显示长期运行的输入和输出，属性位于其下方，而不是与内容重叠。
* 模型定价设置在可搜索网格中显示模型类型、支持的输入类型和综合定价。选择一个模型以查看其匹配规则和完整价格细目，或编辑、克隆或删除其定价。* 队列使用 UI 的用户和代理成本报告可通过 `GET /v1/fleet/usage/users` 和 `GET /v1/fleet/usage/agents` 获取。每个报告都支持时间窗口、排序和光标分页，每页最多 100 个结果。
* 单击代理的面包屑可打开其概述。单独的箭头按钮打开代理切换器，关闭控件是单独的。
* 超过 PostgreSQL 大小限制或模型上下文限制的自动化规则批次将永久失败，而不是重试。
* 侧面导航清除显示所有代理的页面上选定的代理上下文，例如完整的注释队列列表，使其与面包屑保持一致。
* 引擎使用专用权限将组织配置访问与支出和暂停控制分开。保留现有的组织管理员和操作员访问权限。
* 提示标签创建和更新 Webhook 使用与提示提交相同的作者属性，包括身份提供者显示名称和后备名称。电子邮件地址仅用作非匿名组织中私人提示的后备。* 新的`POST /feedback-configs/by-session/query`端点返回与每个实验分数关联的反馈配置ID，并按反馈键分组。它还指示是否有任何分数缺少配置 ID 并回退到密钥的第一个配置。
* 手动反馈和注释队列表单使用每个反馈键的强制配置，并在提交之前捕获超出范围的分数。
* 验证重放接受等效的用户消息格式并添加内存文件上下文，而不是错误地拒绝有效历史记录。精确重播适用于需要结构化检查点游标的部署中具有超过 100 个检查点的线程。重播还可以减少长时间运行线程的超时，并在读取历史记录时重试暂时性失败。
* 各个跟踪视图使用与线程视图相同的轨迹处理来显示消息、工具结果和子代理预览。
* 托管评估同意和组织评估者支出控制检查专用权限。保留现有的组织管理员和操作员访问权限。
* 在配置有全表逻辑复制发布的数据库上，工作区删除和 MCP 工具缓存更新和清理成功。* TypeSafe 网关配置支持选择`jev-1.14.0` 和`jev-preview`，它们也出现在网关模型访问建议中。 `jev-latest` 仍为默认值。
* 仪表板比率 KPI 图表提供“显示为百分比”选项，将 0.16 等值显示为 16%。小数显示保留默认值，并且在保存和编辑图表时保留所选格式。
* 打开已删除或无法访问的提示会显示未找到的页面，其中包含返回列表的链接，而不是保持加载停滞状态。其他提示加载失败会显示错误消息。
* Polly 通过 Vertex AI 模型配置使用 Claude 时缓存系统提示，从而减少重复模型调用的输入令牌成本。
* 代码评估器附件区分跟踪、线程和轨迹范围，并拒绝混合线程和轨迹范围的附件。
* 问题重复和指标图表标记修复拉取请求何时合并，从而更容易查看修复后重复是否停止。当先前合并的修复的合并时间落在图表的日期范围内时，也会显示标记。
* 导航时，引擎和设置面包屑会保留您选择的代理，包括所有代理。* 在项目之间导航时，单次运行和成对注释队列不再显示前一个项目的参考输出。在比对队列中，“添加到数据集”不再为没有参考示例的运行预填充另一个运行的参考输出。
* 红队专注于正确性、护栏和明确的策略，在这些领域分配呼叫预算，并将其他攻击系列标记为未经测试。明显违反无条件指示或明确政策的行为本身就可以视为调查结果。
* 代码评估器在代码最初未加载时正确运行，防止出现错误的“评估器提示丢失或删除”错误和丢失反馈。如果缺少评估器代码，则规则会报告错误，而其他操作将继续。

**下载 Helm 图表：** [⟦T1615⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.37/langsmith-0.18.0-rc.37.tgz)

**2026-10-19**

## langsmith-0.17.18

**LangSmith版本：**`0.17.45`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1617⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.18/langsmith-0.17.18.tgz)

**2026-10-16**

## langsmith-0.18.0-rc.36

**LangSmith版本：** `0.18.13rc1`

* 此版本打包了与 langsmith-0.18.0-rc.32 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.32](#langsmith-0-18-0-rc-32)发行说明。**下载 Helm 图表：** [⟦T1619⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.36/langsmith-0.18.0-rc.36.tgz)

**2026-10-16**

## langsmith-0.18.0-rc.35

**LangSmith 版本：** `0.18.13rc1`

* 此版本打包了与 langsmith-0.18.0-rc.32 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.32](#langsmith-0-18-0-rc-32)发行说明。

**下载 Helm 图表：** [⟦T1621⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.35/langsmith-0.18.0-rc.35.tgz)

**2026-10-16**

## langsmith-0.18.0-rc.34

**LangSmith版本：** `0.18.13rc1`

* 此版本打包了与 langsmith-0.18.0-rc.32 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.32](#langsmith-0-18-0-rc-32)发行说明。

**下载 Helm 图表：** [⟦T1623⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.34/langsmith-0.18.0-rc.34.tgz)

**2026-10-16**

## langsmith-0.18.0-rc.33

**LangSmith 版本：** `0.18.13rc1`

* 此版本打包了与 langsmith-0.18.0-rc.32 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.32](#langsmith-0-18-0-rc-32)发行说明。

**下载 Helm 图表：** [⟦T1625⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.33/langsmith-0.18.0-rc.33.tgz)

**2026-10-16**

## langsmith-0.17.17

**LangSmith 版本：** `0.17.44`

* 车队使用报告返回 `agent_id` 而不是 `assistant_id`，返回 `user_email` 而不是 `owner_email`。代理报告省略了`owner_email`，报告的成本以美元为单位估算。

**下载 Helm 图表：** [⟦T1632⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.17/langsmith-0.17.17.tgz)

**2026-10-16**

## langsmith-0.17.16

**LangSmith版本：**`0.17.43`* 通过 `GET /v1/fleet/usage/users` 和 `GET /v1/fleet/usage/agents` 从队列使用 UI 检索用户和代理成本报告。两个端点都支持时间窗口、排序和光标分页，每页最多 100 个结果。

**下载 Helm 图表：** [⟦T1636⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.16/langsmith-0.17.16.tgz)

**2026-10-16**

## langsmith-0.18.0-rc.32

**LangSmith 版本：** `0.18.13rc1`

* 队列工作线程并发性随 Pod 的 CPU 限制而不是节点的 CPU 计数而变化，因此每个摄取队列 Pod 使用默认 Helm 图表同时运行 2 个任务。要增加并发性，请在 `ingestQueue.deployment.extraEnv` 中设置 `GO_INGESTION_CONCURRENCY_PER_CPU` 或使用 `GOMAXPROCS` 覆盖 CPU 计数。
* 您可以添加使用 Anthropic 消息 API 以及完整端点 URL 和工作区 API 密钥的自定义提供程序。网关使用配置的 URL，而不附加路径，并且不转发 Anthropic 订阅凭据。
* 跟踪快速入门代码段使用更新的模型：`gpt-6-luna`（适用于 OpenAI）、`claude-haiku-5-5`（适用于 Anthropic）和 `gemini-3.8-flash`（适用于 Google）。 LangGraph 示例还省略了不受支持的温度设置，以避免请求失败。* 跟踪 Microsoft Agent Framework 和 LiveKit 的快速入门片段，正确转义 OpenTelemetry 标头中的项目名称，包括空格和特殊字符。这可以防止复制的配置无法导出跟踪或将其发送到默认项目而不是所选项目。
* API 密钥创建对话框中的角色权限预览保持完全可见，即使在较小的窗口中也可以访问标题、搜索和可滚动权限列表。
* 从数据集中附加评估器时，您可以从工作区中的所有评估器中进行选择。将数据集添加到评估器也会将其附加到关联的代理。
* 将数据集添加到代理时，您可以从工作区的所有数据集中进行选择。选定的数据集被标记到代理。
* 您可以将 ScaleDown 聊天完成和决策端点保存为通过 LLM 网关提供的模型配置。
* 您可以在 GET `/v1/platform/evaluators/spend` 上按 `agent_id` 筛选评估人员支出，以仅计算与该代理相关的支出。使用 `agent_id` 列出评估者还会将返回的运行规则和每个评估者的支出、运行计数以及该代理的资源范围纳入范围。* 当检查点忽略写入元数据而不是使用空历史记录静默运行时，多轮验证重放会恢复累积的对话历史记录。重播会在执行前验证恢复的线程状态，并拒绝不支持或不一致的历史记录。
* 平台为新部署创建的 API 密钥使用部署运行时角色而不是工作区管理员，提供工作区编辑器权限以及 LLM 网关访问、沙箱执行和代理身份验证凭据使用。现有部署密钥保持不变。
* 当应用程序时间戳丢失、无效或缺少时区时，部署日志仍然可用，使用 Kubernetes 时间戳作为后备。有效的应用程序时间戳保持不变，来自多个 Pod 的日志保持顺序。
* 运行规则 webhook 遵循 `WEBHOOK_REQUEST_TIMEOUT_SEC`（默认 10 秒），而不是在 5 秒后超时。超时的请求将继续重试。

**下载 Helm 图表：** [⟦T1648⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.32/langsmith-0.18.0-rc.32.tgz)

**2026-10-15**

## langsmith-0.18.0-rc.31

**LangSmith 版本：** `0.18.11rc1`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1650⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.31/langsmith-0.18.0-rc.31.tgz)

**2026-10-15**

## langsmith-0.17.15

**LangSmith 版本：** `0.17.42`* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1652⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.15/langsmith-0.17.15.tgz)

**2026-10-15**

## langsmith-0.17.14

**LangSmith 版本：** `0.17.41`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1654⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.14/langsmith-0.17.14.tgz)

**2026-10-15**

## langsmith-0.16.43

**LangSmith版本：**`0.16.71`

* 此版本包含与 langsmith-0.16.42 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.16.42](#langsmith-0-16-42)发行说明。

**下载 Helm 图表：** [⟦T1656⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.43/langsmith-0.16.43.tgz)

**2026-10-15**

## langsmith-0.18.0-rc.30

**LangSmith 版本：** `0.18.11rc1`

* 此版本打包了与 langsmith-0.18.0-rc.24 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.24](#langsmith-0-18-0-rc-24)发行说明。

**下载 Helm 图表：** [⟦T1658⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.30/langsmith-0.18.0-rc.30.tgz)

**2026-10-15**

## langsmith-0.18.0-rc.29

**LangSmith 版本：** `0.18.11rc1`

* 此版本打包了与 langsmith-0.18.0-rc.24 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.24](#langsmith-0-18-0-rc-24)发行说明。

**下载 Helm 图表：** [⟦T1660⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.29/langsmith-0.18.0-rc.29.tgz)

**2026-10-15**

## langsmith-0.18.0-rc.28

**LangSmith 版本：** `0.18.11rc1`

* 此版本打包了与 langsmith-0.18.0-rc.24 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.24](#langsmith-0-18-0-rc-24)发行说明。

**下载 Helm 图表：** [⟦T1662⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.28/langsmith-0.18.0-rc.28.tgz)**2026-10-14**

## langsmith-0.18.0-rc.27

**LangSmith 版本：** `0.18.11rc1`

* 此版本打包了与 langsmith-0.18.0-rc.24 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.24](#langsmith-0-18-0-rc-24)发行说明。

**下载 Helm 图表：** [⟦T1664⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.27/langsmith-0.18.0-rc.27.tgz)

**2026-10-14**

## langsmith-0.18.0-rc.26

**LangSmith版本：**`0.18.11rc1`

* 此版本打包了与 langsmith-0.18.0-rc.24 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.24](#langsmith-0-18-0-rc-24)发行说明。

**下载 Helm 图表：** [⟦T1666⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.26/langsmith-0.18.0-rc.26.tgz)

**2026-10-14**

## langsmith-0.17.13

**LangSmith 版本：** `0.17.40`

* 更新了 Fleet，以在其注册 URL 上加载和调用自定义 MCP 工具，保留尾部斜杠，并显示用于重定向服务器的可操作连接错误，而不是一般的工具加载失败。

**下载 Helm 图表：** [⟦T1668⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.13/langsmith-0.17.13.tgz)

**2026-10-14**

## langsmith-0.16.42

**LangSmith 版本：** `0.16.71`* 修复了 Playground 在加载默认模型预设时使用自定义 API 密钥名称，而不是回退到提供程序的默认密钥，例如 `OPENAI_API_KEY`。
* 更新了 LangSmith 以在 OpenAI 中呈现 `additional_tools` 将跟踪响应为开发人员消息下的可扩展工具定义，同时在跟踪视图中保留开发人员消息角色。
* 添加了对 OIDC 身份验证用户的支持，以根据其工作区权限列出和管理工作区机密。
* 修复了会员设置页面上的“活动”、“待定”和“停用”选项卡，以便在保持分页和排序同步的同时首次单击即可打开。

**下载 Helm 图表：** [⟦T1672⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.42/langsmith-0.16.42.tgz)

**2026-10-14**

## langsmith-0.17.12

**LangSmith 版本：** `0.17.39`* 更新了共享舰队代理，以将运行用户的名称和电子邮件用于当前用户上下文，而不是代理创建者保存的值，包括在无头和LangGraph SDK 运行中。
* 添加了针对代理、技能、工具、OAuth 连接和文件的基于舰队角色的访问控制。设置 `FLEET_RBAC_PERMISSIONS_ENABLED` 环境变量以将其打开。它默认处于关闭状态，不需要角色迁移或回填。
* 更新了代理悬停卡，仅当您有权删除该代理时才显示“删除”。

**下载 Helm 图表：** [⟦T1675⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.12/langsmith-0.17.12.tgz)

**2026-10-14**

## langsmith-0.18.0-rc.25

**LangSmith 版本：** `0.18.11rc1`

* 此版本包含与 langsmith-0.18.0-rc.24 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.24](#langsmith-0-18-0-rc-24)发行说明。

**下载 Helm 图表：** [⟦T1677⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.25/langsmith-0.18.0-rc.25.tgz)

**2026-10-14**

## langsmith-0.18.0-rc.24

**LangSmith版本：**`0.18.11rc1`* 添加了对通过需要用户名和密码的企业转发代理路由自托管沙箱出口的支持。您在代理 URL 中提供凭据，沙箱永远看不到它们。
* 更新了 `X-LangSmith-Gateway-Metadata` 响应标头，以包含 `blocking_policies` 以及阻止请求的每个网关策略的 ID、名称和类型。
* 通过按需加载语法突出显示而不是在每个页面上突出显示来改进应用程序加载，从而减少后台资源请求。
* 修复了 Studio 的压缩交互视图，以便当中间件挂钩在模型之后运行时将模型的回复显示为回合的输出，并将推理模型回复显示为消息而不是原始 JSON。
* 添加了每次调用提示缓存令牌和成本细分，以跟踪消息的对话组元数据，包括缓存读取、写入和持续时间（如果可用），同时保留没有缓存细分的调用的现有响应格式。
* 改进了注释队列的运行列表和反馈面板，以随窗口缩放，防止消息在半屏视图中溢出气泡。* 添加了模拟器请求错误中阻止策略名称的链接。链接会突出显示相应的策略，并在需要时展开其默认策略。
* 从线程轨迹和消息视图中删除了应用程序的本地查找栏以及 Cmd+F 和 Ctrl+F 处理，同时保留运行详细信息中的搜索。
* 通过将电子邮件地址保留在一行、跨行对齐状态药丸以及在悬停或聚焦时显示完整的电子邮件地址，改进了成员表。
* 修复了代理选择下拉列表，以包含所有可用环境，包括之前缺失的环境。
* 添加了直接从评估器空状态向现有评估器添加代理的功能。
* 修复了引擎，从修复提交中排除 `.github/workflows/` 文件，GitHub 将拒绝这些文件并将所需的工作流程更改描述为手动步骤，从而防止整个修复丢失。
* 修复了共享舰队代理的当前用户上下文，以使用运行用户的姓名和电子邮件而不是创建者保存的值，包括在无头和LangGraph SDK 运行中。
* 将监控中的水平仪表板选项卡更新为分析，以将其与侧边栏中的仪表板区分开。* 添加了对运行分析中按总成本和运行计数排名前 K 组的支持，在未指定排名指标时，运行计数为默认值。
* 通过保持进度指示器和 Git 元数据可读并将控件包装在标题下方而不是拥挤在一起，改进了窄宽度的实验标题。

**下载 Helm 图表：** [⟦T1682⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.24/langsmith-0.18.0-rc.24.tgz)

**2026-10-13**

## langsmith-0.18.0-rc.23

**LangSmith 版本：** `0.18.10rc1`

* 此版本打包了与 langsmith-0.18.0-rc.22 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.22](#langsmith-0-18-0-rc-22)发行说明。

**下载 Helm 图表：** [⟦T1684⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.23/langsmith-0.18.0-rc.23.tgz)

**2026-10-13**

## langsmith-0.17.11

**LangSmith版本：**`0.17.38`

* 此版本包含与 langsmith-0.17.10 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.10](#langsmith-0-17-10)发行说明。

**下载 Helm 图表：** [⟦T1686⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.11/langsmith-0.17.11.tgz)

**2026-10-13**

## langsmith-0.18.0-rc.22

**LangSmith 版本：** `0.18.10rc1`* 将 ScaleDown 添加到 LLM Gateway 模拟器 UI。
* 更新了 AI 搜索选择以保留现有查询，并为已填充的搜索范围添加单独的 AI 搜索行，而空范围仍会就地切换到 AI 搜索。
* 如果您通过额外环境变量到达 Memorystore 集群发现端点，请在升级之前将该端点移至 `redis.external.cluster.nodeUris`（例如 `redis://<discovery endpoint>:6379`）。
* 更新了 Redis 集群模式，以从节点 URI 播种，或者如果未配置，则从 Redis 连接 URL（例如 Memorystore 发现端点或 ElastiCache 配置端点）播种，然后发现其他节点。
* 更新了 IAM 验证的 Redis 集群连接，以支持 `redis://` 节点 URI 的 `redis.external.cluster.tlsEnabled`。
* 从引擎页面删除了多余的“转到跟踪”快捷方式。
* 更新了沙箱 JuiceFS 格式化程序，以使用 JuiceFS 配置 Secret 中的 `access-key` 和 `secret-key`，使自托管沙箱能够使用存储帐户密钥而不是工作负载身份将数据存储在 S3 兼容的对象存储（例如 MinIO）或 Azure Blob 存储中。* 修复了 LLM 网关，以便在 Anthropic 和 Responses API 格式之间进行转换时保留工具结果图像，从而防止在 Responses API 路由（包括 `bedrock/openai` 模型）上读​​取 Claude Code 图像时出现翻译失败。
* 更新了同意和设备激活屏幕，以预选最后选择的组织或LangSmith中使用的组织，并支持在更改选择时搜索组织。
* 添加了对自托管沙箱的支持，以在 `allow_list` 显式命名主机或 IP 时访问私有地址，例如内部 Git 服务器或数据库。其他私人地址仍被阻止，并且通配符条目不会授予访问权限。
* 在挂载上添加了对 `encryption.kms_key` 的支持，以便 S3 挂载使用 SSE-KMS 使用指定的 KMS 密钥对每个上传进行加密，并修复了具有 SSE-KMS 默认加密的存储桶上的可写 S3 挂载，以防止校验和不匹配后删除上传。
* 添加了对通过集群内服务名称寻址自托管沙箱出口代理的支持，例如 `squid.proxy.svc.cluster.local`。现在，无效的代理设置会在启动时停止 `sandbox-host`，而不是使每个沙箱创建失败。* 通过 LLM 网关更新了对 `/v1/chat/completions` 的 ScaleDown 请求，使其显示为 `scaledown.chat.completions` 运行，并以模型、代币使用和成本的形式运行操作。
* 添加了对使用`scaledown/<operation>`模型（例如`/v1/chat/completions`上的`scaledown/summarize`）和决策模型（例如`/v1/systemone`上的`scaledown/classify-1`）调用ScaleDown的支持。

**下载 Helm 图表：** [⟦T1706⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.22/langsmith-0.18.0-rc.22.tgz)

**2026-10-13**

## langsmith-0.18.0-rc.21

**LangSmith 版本：** `0.18.8rc1`

* 此版本包含与 langsmith-0.18.0-rc.19 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.19](#langsmith-0-18-0-rc-19)发行说明。

**下载 Helm 图表：** [⟦T1708⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.21/langsmith-0.18.0-rc.21.tgz)

**2026-10-13**

## langsmith-0.17.10

**LangSmith 版本：** `0.17.38`

* 更新了应用程序以按需加载语法突出显示，而不是在每个页面上预加载它，从而减少后台资源请求。

**下载 Helm 图表：** [⟦T1710⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.10/langsmith-0.17.10.tgz)

**2026-10-12**

## langsmith-0.17.9

**LangSmith 版本：** `0.17.36`

* 自托管沙箱出口代理可以通过集群内服务名称来寻址，例如`squid.proxy.svc.cluster.local`。现在，无效的代理设置会在启动时停止 `sandbox-host`，而不是使每个沙箱创建失败。

**下载 Helm 图表：** [⟦T1714⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.9/langsmith-0.17.9.tgz)

**2026-10-12**

## langsmith-0.17.8**LangSmith 版本：** `0.17.35`

* 在自托管安装中，当沙箱 `allow_list` 明确指定主机或 IP 时，它可以到达私有地址，例如内部 Git 服务器或数据库。其他私人地址保持被阻止，通配符条目不会打开它们。
* 安装座接受 `encryption.kms_key`。 S3 挂载使用 SSE-KMS 对使用该 KMS 密钥的每个上传进行加密，默认加密为 SSE-KMS 的存储桶上的可写 S3 挂载在校验和不匹配后不再删除上传。
* 沙箱 JuiceFS 格式化程序现在使用 JuiceFS 配置 Secret 中的 `access-key` 和 `secret-key`，因此自托管沙箱可以将数据存储在 S3 兼容的对象存储（例如 MinIO）中，或者使用存储帐户密钥而不是工作负载身份存储在 Azure Blob 存储中。

**下载 Helm 图表：** [⟦T1720⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.8/langsmith-0.17.8.tgz)

**2026-10-12**

## langsmith-0.18.0-rc.20

**LangSmith 版本：** `0.18.8rc1`

* 此版本打包了与 langsmith-0.18.0-rc.19 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.19](#langsmith-0-18-0-rc-19)发行说明。

**下载 Helm 图表：** [⟦T1722⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.20/langsmith-0.18.0-rc.20.tgz)

**2026-10-12**

## langsmith-0.17.7

**LangSmith 版本：** `0.17.33`* 此版本包含与 langsmith-0.17.6 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.6](#langsmith-0-17-6)发行说明。

**下载 Helm 图表：** [⟦T1724⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.7/langsmith-0.17.7.tgz)

**2026-10-12**

## langsmith-0.18.0-rc.19

**LangSmith 版本：** `0.18.8rc1`

* 通过上游转发代理路由的沙箱连接现在会向目标传递半关闭，因此在回复之前等待输入结束的协议不再挂起，包括通过 HTTPS 代理。
* 计算大小、数据库大小和缩减周期从单独的缩放按钮移至部署设置窗格。保存缩放更改会重新部署，“保存”按钮会指示这一点。
* 将鼠标悬停在过滤器范围上会显示其预览。范围选择器保持紧凑，直到您将鼠标悬停在选项上。
* 自托管 LangSmith 防止在部署 Engine 时删除拥有 Engine 沙箱的工作区。要删除它，请配置另一个引擎沙箱工作区或先禁用引擎。* GitHub 存储库选择器使用单个 GitHub 请求加载存储库的每个页面，而不是重新列出整个安装，因此大型安装加载速度更快。部署存储库选择器会在每个页面到达时显示存储库。
* 加载线程详细信息时，反馈碎片保持可见。线程反馈查询运行得更快，“详细信息”窗格会读取所选运行的反馈。
* Noul 答案量表显示错误和真实的端点描述，包括分数答案。
* 数据集示例表、共享数据集视图和实验比较视图预览最能区分示例的输入字段，而不是存储顺序中的第一个字段。
* 部署的“连接”对话框中的“自定义标头”部分以纯文本形式显示标头值，标记需要修复的字段，并拒绝浏览器无法发送的标头名称和值。
* 组织管理检查成员资格、角色、服务密钥、身份验证、安全设置和审核日志的专用权限。组织管理员和操作员保留其现有访问权限。* Studio 的自定义标头编辑器具有接受 YAML 或 JSON 的 YAML 视图。粘贴 cURL 命令会导入其标头。
* 部署概述在详细信息下显示修订卡，其中固定了最新修订，下面显示了早期修订。单击“详细信息”卡即可查看跟踪，并且删除单独的“修订”选项卡。
* 附加工具描述和未知工具定义遵循输入 Markdown 设置。
* 模型价格以前只能通过迁移达到自托管安装，因此新的或更正的价格需要等待完整更新。现在，获得许可的实例每小时都会从信标中获取当前价格，无需进行任何配置。不打电话回家的实例永远不会打电话，并且用户设定的价格仍然优先。
* 工作空间配置、数据平面、专用网络和操作控制检查专用组织权限。保留现有的组织管理员和操作员访问权限。* 每个注释队列标题项都会保存它使用的反馈配置：当有一个时，该键的强制配置，否则在队列表单中选择或创建的配置。注释队列 API 在每个标题项上将其返回为 `feedback_config_id`，反馈配置响应包括其 `id`。
* 沙箱出口通过上游转发代理发送纯 HTTP 作为标准转发代理请求，而不是 CONNECT 隧道，因此拒绝 CONNECT 到端口 80 的代理可以正常工作。 `noProxy`遵循标准`NO_PROXY`匹配，包括裸域的子域、IP地址和CIDR范围。
* 按住 Command 键单击或按住 Ctrl 键单击轨迹表中的轨迹，将其在新选项卡中打开。常规单击仍会打开侧面板。
* 当应用程序请求 API 或 MCP 访问权限时，同意屏幕会预先选择一个默认工作区：您上次选择的工作区，或者您上次使用的工作区。您仍然可以更改它，并且应用程序可以在组织中您可以访问的任何工作区中运行。
* 部分注释队列更新保留省略的审阅者计数和保留设置，因此在审阅数量少于配置后，队列不再完成。* 从 Playground 开始的实验按 ID 将每次运行写入实验，因此在实验运行时重命名实验不再会使运行陷入待处理状态或将它们移动到旧名称下的项目中。
* 语义运行、跟踪和线程查询对每个端点、工作区和身份验证源具有可配置的限制。 YAML 规则支持特定于工作区的限制和试运行模式。超过强制限制的请求将返回带有 `Retry-After` 标头的 HTTP 429。
* 设备授权响应中包含`verification_uri_complete`，会打开激活页面，其中的代码已填写，因此您只需检查它与您终端中的代码是否匹配即可。
* 创建或重用内部跟踪项目，例如游乐场和评估器，不再创建代理。将代理拥有的项目重命名为保留的内部名称会返回明显的冲突错误。

**下载 Helm 图表：** [⟦T1732⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.19/langsmith-0.18.0-rc.19.tgz)

**2026-10-08**

## langsmith-0.18.0-rc.18

**LangSmith版本：** `0.18.6rc1`

* 此版本打包了与 langsmith-0.18.0-rc.17 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.17](#langsmith-0-18-0-rc-17)发行说明。

**下载 Helm 图表：** [⟦T1734⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.18/langsmith-0.18.0-rc.18.tgz)

**2026-10-08**

## langsmith-0.18.0-rc.17**LangSmith 版本：** `0.18.6rc1`

* OpenAI 响应跟踪将 `additional_tools` 呈现为开发人员消息下的可扩展工具定义，并保留其在跟踪视图中的角色。
* Studio 聊天显示代理以 LangChain v1 内容块形式返回的图像、文件和文本文档，您可以以附件形式预览它们。
* 您可以使用工作区的 OpenAI 凭证和网关策略（包括模型访问列表）通过 LLM 网关调用 OpenAI 决策。请求和响应保持其原始格式。
* 复制 TypeSafe 答案会保留跟踪响应中的所有字段，而无需添加仅显示字段。
* 跟踪项目中以前的“引擎”选项卡的链接重定向到项目的“引擎”页面，保留选定的问题和视图。
* Claude Haiku 5.5 适用于 Anthropic、Bedrock 和 Vertex AI 的 Playground 和网关模型配置。
* 组织设置对每个字段使用更细粒度的访问权限。组织管理员和操作员保留其现有访问权限。
* 网关模拟器的“查看跟踪”链接会在“网关跟踪”选项卡中打开请求，而不是打开跟踪项目。* Polly 在可调整大小的侧窗格中打开，而不是浮动聊天窗口，打开 Polly 会折叠左侧导航，为您提供更多空间。
* 当父类别生成失败时，见解作业会报告错误，而不是发布包含占位符类别的报告。
* 沙箱创建和文件系统更新默认强制执行 640 GiB 最大容量。操作员可以使用 `SANDBOX_MAX_FS_CAPACITY_BYTES` 设置不同的字节限制。
* 平台后端在运行许可证检查和加载队列脚本之前最多等待 30 秒，让 Redis 接受连接。这可以防止在 Redis 或 Istio sidecar 仍在启动时自托管部署中出现崩溃循环。

**下载 Helm 图表：** [⟦T1738⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.17/langsmith-0.18.0-rc.17.tgz)

**2026-10-08**

## langsmith-0.18.0-rc.16

**LangSmith版本：**`0.18.5rc1`

* 此版本打包了与 langsmith-0.18.0-rc.14 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.14](#langsmith-0-18-0-rc-14)发行说明。

**下载 Helm 图表：** [⟦T1740⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.16/langsmith-0.18.0-rc.16.tgz)

**2026-10-08**

## langsmith-0.17.6

**LangSmith版本：**`0.17.33`

* 自托管部署可以使用 `langsmith-insights-engine-fips` 映像与经 FIPS 验证的加密提供程序一起运行引擎。

**下载 Helm 图表：** [⟦T1743⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.6/langsmith-0.17.6.tgz)

**2026-10-08**

## langsmith-0.17.5**LangSmith 版本：** `0.17.32`

* 沙箱主机可以通过运营商配置的 HTTP 或 HTTPS 转发代理路由出站 TCP、HTTP 和 HTTPS 连接，在自托管图表中使用 `sandboxes.authProxy.httpProxy` 设置。 `noProxy` 中列出的主机是直接拨号的，并且通过 `config.customCa` 信任 HTTPS 代理。

**下载 Helm 图表：** [⟦T1748⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.5/langsmith-0.17.5.tgz)

**2026-10-08**

## langsmith-0.17.4

**LangSmith版本：**`0.17.31`

* 委托沙箱可以访问私有 LangSmith API。
* 使用 `authType: mixed` 并禁用 OIDC SSO 和基本身份验证的自托管安装现在可以对每个远程 MCP 工具进行身份验证，包括之前返回 `401 Invalid token` 的数据集、工作区和运行工具。
* 已删除的部署开始清理，不会出现人为延迟，清理完成后，它们的名称即可重复使用。* 自托管前端映像现在使用与 LangSmith 云相同的代码分割构建。第一个页面加载下载大约 1 MB 的压缩 JavaScript，从大约 9 MB 下降，其他页面按需加载代码。资产在图像构建时进行预压缩，内容哈希资产获得不可变的浏览器缓存策略，并且 HTML 保持不缓存，因此运行时配置保持最新。当浏览器选项卡打开代码已更改的页面时，浏览器选项卡在升级重新加载期间保持打开状态。使用严格的 `style-src` 策略启用 `frontend.includeNonce` 的部署也会将随机数应用于按需加载的样式表。

**下载 Helm 图表：** [⟦T1754⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.4/langsmith-0.17.4.tgz)

**2026-10-07**

## langsmith-0.18.0-rc.14

**LangSmith 版本：** `0.18.5rc1`* Azure 上的自托管沙箱可以通过 Azure Workload Identity 连接到具有 Microsoft Entra ID 的 JuiceFS 元数据 Redis，因此 Azure 托管 Redis 可以在禁用访问密钥的情况下运行。将 `?auth-provider=azure` 添加到 `rediss://` `sandboxes.juicefs.redis.metaURL`，无需用户名或密码。
* 在 **设置** > **OAuth 应用程序** 下注册的 OAuth 应用程序可以对 LangSmith API 和远程 MCP 服务器使用一个访问令牌，而不是分别对两者进行授权。 BYOC 数据平面仍然只接受为其自己的 MCP 服务器颁发的令牌。
* 您可以从组织成员和 API 密钥中下载与当前选项卡、搜索和过滤器匹配的所有行。导出保留现有的可见性限制，并且仅包含关键元数据，而不包含完整的 API 密钥。
* 部署的详细信息显示在“概述”选项卡上跟踪图表下方的“详细信息”卡中，因此每个其他选项卡都使用整个页面宽度。该卡将它们分为代理服务器（URL 和版本）、源、运行时（部署类型、计算和数据库大小）和标识符（可复制部署和活动修订 ID），并带有解释不太明显字段的提示。* 部署的“详细信息”卡的“源”部分与部署的构建方式相匹配。 GitHub 部署显示其存储库、其跟踪的分支或标签，以及是否推送自动部署。 Docker 部署显示其映像，CLI 上传的部署指出它是使用 `langgraph deploy` 部署的。嵌套的 LangGraph 配置文件或托管 Deep Agents 项目目录直接链接到它。
* 在第一个检查点之前取消或回滚恢复运行会使线程中断而不是空闲，并且取消的运行会记录其被取消的原因。
* 创建使用 TypeSafe 兼容端点的评估器不再失败并出现 `Manifest type langchain.schema.runnable.RunnableSequence is not supported`。
* 当部署无法运行时，手动触发运行规则会返回 422，例如，禁用 ClickHouse 查询时读取 ClickHouse 的规则，或者没有轨迹服务的数据平面上的轨迹规则。之前，触发器被接受并且默默地什么也不做。
* 一旦线程的运行可用，线程详细信息就会显示新摄取的跟踪，甚至在线程列表赶上之前。当轮次号码不可用时，刷新按钮可让您再次检查。* 部署监控选项卡显示跟踪计数、延迟和错误率以及服务器指标，所有这些均由一个时间范围驱动。 “概览”选项卡不再包含跟踪计数图表，因此首先显示部署详细信息。
* 使用 `authType: mixed` 并禁用 OIDC SSO 和基本身份验证的自托管安装现在可以验证每个远程 MCP 工具，包括之前返回 `401 Invalid token` 的数据集、工作区和运行工具。
* 新的LangSmith体验欢迎模式在迁移工作区中的用户的任何经过身份验证的页面上出现一次，而不是仅在所有代理上出现。
* 当工作区有超过 100 个代理拥有的跟踪项目时，工作区删除会批量进行项目清理，以避免请求大小错误。
* LangSmith 为每个登录身份单独恢复最近使用的组织和工作空间，包括单独的 SSO 和常规登录。保存的首选项在注销和会话到期后仍然有效。
* 沙箱列表在页面内滚动，因此您可以到达可见行下方的沙箱。
* Studio 在将跟踪转换为线程状态时加载子运行输入和输出。克隆的线程保留每个图节点记录的值。* ClickHouse 迁移作业报告连接错误和 HTTP 状态代码，而不仅仅是就绪超时。 TLS 准备情况检查使用后端的 CA 目录以及配置的 CA 捆绑包。
* 一旦工作区达到其每月跟踪限制（与其他摄取端点匹配），发送到 OpenTelemetry 端点的跟踪将被拒绝，并返回 429。多部分和 OpenTelemetry 摄取也计入每小时摄取事件和有效负载大小限制。
* Sandbox S3 正确挂载包含空格、标点符号和非 ASCII 字符的对象密钥的签名请求，避免读取这些文件时出现签名不匹配错误。
* 委托沙箱可以访问私有 LangSmith API。* 自托管前端映像现在使用与 LangSmith 云相同的代码分割构建。第一个页面加载下载大约 1 MB 的压缩 JavaScript，从大约 9 MB 下降，其他页面按需加载代码。资产在图像构建时进行预压缩，内容哈希资产获得不可变的浏览器缓存策略，并且 HTML 保持不缓存，因此运行时配置保持最新。当浏览器选项卡打开代码已更改的页面时，浏览器选项卡在升级重新加载期间保持打开状态。使用严格的 `style-src` 策略启用 `frontend.includeNonce` 的部署也会将随机数应用于按需加载的样式表。
* 在“连接”对话框而不是“设置”对话框中的“自定义标头”下编辑部署的自定义标头。它们仍然仅存储在您的浏览器中。
* 设置`sandboxes.juicefs.redis.iamAuthProvider: azure`为JuiceFS元数据Redis使用Microsoft Entra ID，与`redis.external.iamAuthProvider`配置核心LangSmithRedis的方式相同。这也适用于客户管理的元数据 URL Secret。* 默认情况下，摄取队列将其 Go 内存限制设置为其容器内存限制的 90%，因此垃圾收集会在 pod 达到其限制并被 OOM 杀死之前释放内存。要更改比率，请在`ingestQueue.deployment.extraEnv`中设置`AUTOMEMLIMIT`，或将其设置为`off`以禁用它。显式的 `GOMEMLIMIT` 仍然优先。
* 反馈评论和评估者推理呈现 Markdown，因此标题、列表、粗体文本和换行符以跟踪、注释队列和实验视图的格式显示。
* `GET /api/v2/runs/{run_id}` 返回“运行超出响应大小限制”错误。
* 当启用 LLM 身份验证代理时，使用 Fireworks 的 Insights 作业包括请求范围的 LangSmith 身份验证标头。
* 当模型的配置包含提供程序不接受的参数时，Playground 会命名该参数，而不是显示通用的“无法调用模型”错误。
* 轨迹评估器显示跟踪项目和评估器库中支持的过滤器，并在保存和重新打开时保留它们。保存之前，您必须删除不受支持的跟踪和树过滤器。* 默认沙箱镜像附带 apt 的包索引和缓存，因此 `apt-get install` 无需事先使用 `apt-get update` 即可工作，并且 apt 命令启动速度更快。首先运行`apt-get update`以获取最新的软件包版本。
* 权限 UI 将内置角色标记为“工作区管理员”、“工作区编辑者”和“工作区查看者”，以将它们与组织角色区分开。
* 已删除的部署开始清理，不会出现人为延迟，清理完成后，它们的名称即可重复使用。
* 直接从 LLM 网关查看工作区的网关跟踪，并从使用情况钻取中打开过滤的跟踪，而无需选择代理。
* Insights 报告在 Amazon Bedrock 上使用 Claude Sonnet 5.5 生成摘要，而不会出现不受支持的强制工具选择错误。
* 使用语义过滤器时，运行、跟踪和线程查询响应包括带有语义匹配分数的查询元数据。跟踪查询元数据直接显示在每个跟踪项上。
* 批量删除提示会跳过调用者不拥有的限制模式提示，并将其报告为失败，与单提示删除相匹配。* Studio 聊天接受 TXT、CSV、TSV、Markdown 和 JSON 附件，将它们发送给代理并预览其文本。不受支持的文件会显示错误，而不是默默地阻止发送。
* 当带有自定义 API 密钥名称的模型预设为 Playground 默认值时，Playground 在加载时使用该密钥名称，而不是回退到提供程序的默认密钥，例如 `OPENAI_API_KEY`。
* 注释队列中的审阅者注释部分是每个审阅者的单个注释，在您键入时自动保存。它取代了发送按钮和已发布注释列表。
* 拖放到 Studio 聊天编辑器上的文件的附加方式与使用上传按钮选取的文件相同。
* 自托管部署可以使用 `langsmith-insights-engine-fips` 映像与经 FIPS 验证的加密提供程序一起运行引擎。
* 评估器概述显示每个提示变量映射到的内容，或者在未映射时显示“未映射的变量”，而不是自动生成的名称，如 `var1`。
* 沙箱主机可以通过运营商配置的 HTTP 或 HTTPS 转发代理路由出站 TCP、HTTP 和 HTTPS 连接，在自托管图表中使用 `sandboxes.authProxy.httpProxy` 设置。 `noProxy` 中列出的主机是直接拨号的，并且通过 `config.customCa` 信任 HTTPS 代理。* 当您在示例之间切换时，数据集示例详细信息会刷新嵌套输出值。
* 基岩模型配置可以使用自动路由或显式选择基岩运行时或基岩地幔端点。当 AWS 权限仅允许一个端点时，这支持通过两个端点可用的模型。
* 当查询服务报告资源耗尽时，API 请求返回 HTTP 429 而不是 HTTP 503，以便客户端可以正确处理限制。
* 使用 HTTP 基本客户端身份验证的 OAuth 提供程序按照 OAuth 规范的要求对客户端 ID 和密钥进行编码，因此包含 `:`、`%` 或 `+` 等字符的密钥不再在令牌端点处失败。
* 当读取线程或运行的事件失败时，事件流以 `error` 帧结束，而不是像已完成一样关闭。这涵盖了`POST /threads/{thread_id}/stream/events`（SSE 和 WebSocket）以及 v1 线程和运行流端点。 `/wait` 端点现在失败，而不是返回部分状态作为最终结果。* 部署上的齿轮按钮会在侧窗格而不是对话框中打开设置，其中包含“常规”、“源”和“LLM 网关”部分以及一个“保存”按钮。关闭带有未保存更改的窗格会在丢弃它们之前询问。
* 创建部署时，新部署表单上的“提交”按钮被禁用，因此再次单击该按钮将不再发送第二个创建请求。
* Claude Sonnet 5.5、Claude Opus 5.5、GPT-6.1 Sol 和 Gemini 3.8 Flash 可作为 Fleet 和 Agent Builder 中的直接选择模型使用。新的克劳德模型以适应性思维运行。

**下载 Helm 图表：** [⟦T1787⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.14/langsmith-0.18.0-rc.14.tgz)

**2026-10-07**

## langsmith-0.18.0-rc.13

**LangSmith 版本：** `0.18.4rc1`

* 此版本打包了与 langsmith-0.18.0-rc.8 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.8](#langsmith-0-18-0-rc-8)发行说明。

**下载 Helm 图表：** [⟦T1789⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.13/langsmith-0.18.0-rc.13.tgz)

**2026-10-07**

## langsmith-0.17.3

**LangSmith 版本：** `0.17.30`

* 此版本打包了与 langsmith-0.17.1 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.1](#langsmith-0-17-1)发行说明。

**下载 Helm 图表：** [⟦T1791⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.3/langsmith-0.17.3.tgz)

**2026-10-06**

## langsmith-0.18.0-rc.12

**LangSmith 版本：** `0.18.4rc1`* 此版本打包了与 langsmith-0.18.0-rc.8 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.8](#langsmith-0-18-0-rc-8)发行说明。

**下载 Helm 图表：** [⟦T1793⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.12/langsmith-0.18.0-rc.12.tgz)

**2026-10-06**

## langsmith-0.18.0-rc.11

**LangSmith版本：**`0.18.4rc1`

* 此版本打包了与 langsmith-0.18.0-rc.8 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.8](#langsmith-0-18-0-rc-8)发行说明。

**下载 Helm 图表：** [⟦T1795⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.11/langsmith-0.18.0-rc.11.tgz)

**2026-10-06**

## langsmith-0.18.0-rc.10

**LangSmith版本：**`0.18.4rc1`

* 此版本打包了与 langsmith-0.18.0-rc.8 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.8](#langsmith-0-18-0-rc-8)发行说明。

**下载 Helm 图表：** [⟦T1797⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.10/langsmith-0.18.0-rc.10.tgz)

**2026-10-06**

## langsmith-0.17.2

**LangSmith版本：**`0.17.30`

* 此版本打包了与 langsmith-0.17.1 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.1](#langsmith-0-17-1)发行说明。

**下载 Helm 图表：** [⟦T1799⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.2/langsmith-0.17.2.tgz)

**2026-10-06**

## langsmith-0.16.41

**LangSmith版本：** `0.16.70`

* 此版本包含与 langsmith-0.16.40 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.16.40](#langsmith-0-16-40)发行说明。

**下载 Helm 图表：** [⟦T1801⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.41/langsmith-0.16.41.tgz)

**2026-10-06**

## langsmith-0.16.40

**LangSmith 版本：** `0.16.70`* 内部改进和维护更新。

**下载 Helm 图表：** [⟦T1803⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.40/langsmith-0.16.40.tgz)

**2026-10-05**

## langsmith-0.18.0-rc.9

**LangSmith版本：** `0.18.4rc1`

* 此版本打包了与 langsmith-0.18.0-rc.8 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.8](#langsmith-0-18-0-rc-8)发行说明。

**下载 Helm 图表：** [⟦T1805⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.9/langsmith-0.18.0-rc.9.tgz)

**2026-10-05**

## langsmith-0.18.0-rc.8

**LangSmith版本：**`0.18.4rc1`

* 内部改进和维护更新。

**下载 Helm 图表：** [⟦T1807⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.8/langsmith-0.18.0-rc.8.tgz)

**2026-10-05**

## langsmith-0.17.1

**LangSmith版本：**`0.17.30`

* 评估器测试直接在评估器面板中显示配置错误，例如缺少兼容端点 URL。
* Azure 上的自托管沙箱可以通过 Azure Workload Identity 连接到具有 Microsoft Entra ID 的 JuiceFS 元数据 Redis，因此 Azure 托管 Redis 可以在禁用访问密钥的情况下运行。将 `?auth-provider=azure` 添加到 `rediss://` `sandboxes.juicefs.redis.metaURL`，无需用户名或密码。

**下载 Helm 图表：** [⟦T1812⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.1/langsmith-0.17.1.tgz)

**2026-10-03**

## langsmith-0.17.0-rc.65

**LangSmith版本：**`0.17.29`* 编辑 Context Hub Webhook 会加载其保存的自定义标头，而不是不相关的响应标头，因此保存不再覆盖它们。
* 自托管 Insights 部署可以选择使用 Vertex AI 模型的 Google 应用程序默认凭据，而不是存储服务帐户 JSON。
* 当没有存储服务帐户凭据或 LLM 身份验证代理凭据可用时，自托管 LangSmith Chat 可以使用 Google 应用程序默认凭据对 Vertex AI 工作区模型进行身份验证。
* 自定义应用程序仅在配置沙箱服务 URL 和签名密钥时提供浏览器创建和编辑功能，从而防止在配置不完整的部署中出现配置失败。
* 自托管 LangSmith 操作员可以将精确的 OpenAI 兼容端点和 Azure 范围列入许可名单，因此 Playground 和评估器调用可以使用可刷新的 Azure 工作负载身份令牌进行身份验证。
* 消息视图显示 OpenAI 响应 API 调用上的用户消息，该调用将其作为纯字符串发送，这就是与 `previous_response_id` 链接的调用或对话发送每个新回合的方式。此前，这些用户消息已被删除。* 模型配置编辑器和网关主页代码示例说明网关应用模型和连接设置，而必须在 API 请求中设置最大令牌和温度等生成参数。
* 在自托管和 BYOC 部署中，组织管理员可以选择引擎在哪些模型提供程序上运行，查看每个提供程序的密钥是否已准备好，并从 **设置** > **引擎** > **模型提供程序** 添加缺少的密钥。
* V1 仪表板图例保留在 ClickHouse 部署中的图表卡中。当图例空间不足时，菜单中会提供额外的系列。
* 在 AWS Bedrock 上使用 Claude Opus 5.5 或 Sonnet 5.5 的 LLM 法官评估者不会再因不受支持的强制工具选择而失败。
* 气隙自托管安装无法获取引擎的费率，因此引擎设置、项目设置和引擎概述表示支出不可用，而不是显示本地估算。尽管项目或组织限制为 0 仍会暂停引擎，但这些安装不会强制执行支出限制。
* 引擎接受操作员配置的 GitHub 应用程序页面 URL，而不限制其路径布局，包括企业范围的 GitHub Enterprise Cloud 应用程序。* LLM 作为法官评估器，其提示带有旧的和当前的输出模式，根据法官实际使用的模式检查分数，因此保存分数并在正确的反馈键下记录错误。
* 当更新现有示例时，使用`PUT /v1/platform/datasets/{dataset_id}/examples`替换一个请求中的数据集示例会再次成功。以前，它在使用较新的示例存储进行安装时返回 500 错误，包括新的自托管安装。
* 按最近运行对跟踪项目进行排序，这些项目的运行引用数据集示例按其最新运行进行排序，而不是将它们与空项目分组。
* 跟踪摄取通过更有效地重用模型定价数据来减少 Redis 的负载，同时保留自定义定价和计算成本。
* 当客户托管的模型提供商拒绝引擎扫描时，项目页面会说明是否需要注意凭据、模型访问或提供商配额。* Google Vertex AI 模型配置将 Anthropic Claude 模型路由到 Vertex 的本机 Anthropic Messages API，而 Gemini 和开放模型继续使用 OpenAI 兼容端点。现有的裸 Claude ID 仍然有效，并且发布商合格的 ID 会自动标准化。
* 创建公共跟踪或线程共享链接需要读取运行的权限，包括其输入和输出。
* 当您通过统一端点调用已保存的模型配置时，LLM Gateway 将应用现有的自定义提供程序后备策略。现有策略无需修改即可工作，显式模型配置策略优先。
* LangSmith 聊天在一回合中大约需要四倍的步骤，因此大型自定义应用程序构建可以完成，而不是以“达到 250 的递归限制”错误结束。
* 当没有附加运行时时，删除跟踪项目会删除其代理环境。当生产环境被删除时，代理读取将继续工作。
* 单击线程或轨迹评估器上的“测试”会显示导出和验证失败，而不是显示为不执行任何操作。* 自托管引擎可以选择使用本机 Amazon Bedrock 运行时，并为引擎模型显式配置系统推理配置文件。 Mantle 仍然是所有凭证类型的默认设置，并且 Engine 永远不会自动选择全局配置文件。
* 自托管引擎的 GitHub 应用程序设置使用 `ENGINE_GITHUB_*` 名称，例如 `ENGINE_GITHUB_APP_ID` 和 `ENGINE_GITHUB_APP_PRIVATE_KEY`。当新名称未设置或为空时，以前的 `FORGE_GITHUB_*` 名称仍然有效并适用。

**下载 Helm 图表：** [⟦T1820⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.65/langsmith-0.17.0-rc.65.tgz)

**2026-10-02**

## langsmith-0.18.0-rc.7

**LangSmith 版本：** `0.18.2rc1`

* 此版本打包了与 langsmith-0.18.0-rc.1 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.1](#langsmith-0-18-0-rc-1)发行说明。

**下载 Helm 图表：** [⟦T1822⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.7/langsmith-0.18.0-rc.7.tgz)

**2026-10-02**

## langsmith-0.18.0-rc.6

**LangSmith版本：**`0.18.2rc1`

* 内部改进和维护更新。

**下载 Helm 图表：** [⟦T1824⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.6/langsmith-0.18.0-rc.6.tgz)

**2026-10-02**

## langsmith-0.17.0-rc.64

**LangSmith 版本：** `0.17.29rc7`

* 此版本打包了与 langsmith-0.17.0-rc.61 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.61](#langsmith-0-17-0-rc-61)发行说明。

**下载 Helm 图表：** [⟦T1826⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.64/langsmith-0.17.0-rc.64.tgz)

**2026-10-02**

## langsmith-0.17.0-rc.63

**LangSmith 版本：** `0.17.29rc7`* 此版本打包了与 langsmith-0.17.0-rc.61 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.61](#langsmith-0-17-0-rc-61)发行说明。

**下载 Helm 图表：** [⟦T1828⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.63/langsmith-0.17.0-rc.63.tgz)

**2026-10-02**

## langsmith-0.17.0-rc.62

**LangSmith版本：**`0.17.29rc7`

* 此版本打包了与 langsmith-0.17.0-rc.61 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.61](#langsmith-0-17-0-rc-61)发行说明。

**下载 Helm 图表：** [⟦T1830⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.62/langsmith-0.17.0-rc.62.tgz)

**2026-10-02**

## langsmith-0.17.0

**LangSmith 版本：** `0.17.29`

LangSmith v0.17 是自托管部署的推荐版本。升级以获得最新的安全更新、产品改进和错误修复。

### 重大变更* 对于沙盒和快照列表，不推荐使用 `limit` 和 `offset` 进行分页。
* 当创建时省略 `compression` 参数时，自托管批量导出现在默认为 `zstandard` 压缩。以前，默认值为 `gzip`。要在 Helm 图表中覆盖此默认值，请参阅 [Compression](/langsmith/data-export#compression)。
* 通过跟踪操作创建跟踪项目现在需要`projects:create`和`runs:create`。以前，只需要`runs:create`。
* 对于启用 SmithDB 的安装：
  * 默认缓存现在为每个 Pod 使用 PersistentVolumeClaim，而不是本地 SSD `emptyDir`。要保留本地 SSD 存储，请在升级之前应用 v0.17 本地 SSD 值。参见[Cache storage](/langsmith/self-host-smithdb-infrastructure#cache-storage)。
  * 查询、摄取和压缩工作线程的 HPA 设置现在位于 `autoscaling.hpa.*` 下。
  * 迁移作业设置从 `smithdb.migration.deployment` 移至 `smithdb.migration.job`，使用相同的键。参见[Migrate ClickHouse history to SmithDB](/langsmith/self-host-smithdb-migrate)。
  * 指标现在默认为 `critical` 配置文件。在 `smithdb.commonEnv` 中设置 `SMITHDB_<SERVICE>__METRICS__MODE=all` 以导出每个指标系列。
* JuiceFS 移至`sandbox-host` 部署。将任何关联的权限和工作负载身份配置移至该部署。
* 从 v0.18 开始需要 Blob 存储。在升级到该版本之前设置 Blob 存储。

### LangSmith 发动机* [Engine](/langsmith/engine) 支持自带密钥 (BYOK)。查找并修复代理问题，同时将数据保留在您的环境中并使用您自己的提供程序密钥进行模型调用。
* 引擎检测低效的代理工作，以帮助减少延迟和 LLM 成本。

### 法学硕士网关

* 管理[spend limits](/langsmith/llm-gateway-spend-policies)、[rate limits](/langsmith/llm-gateway-rate-limit-policies)、[model access policies](/langsmith/llm-gateway-model-access-policies)和[sensitive data handling](/langsmith/llm-gateway-data-policy)。
* 配置跨提供商[model fallbacks](/langsmith/llm-gateway-fallbacks)，包括OpenAI和Anthropic API格式之间的转换。
* 通过自定义 `X-Gateway-*` 标头确定范围支出上限和速率限制，例如 [per customer or team](/langsmith/llm-gateway-header-policies)。

### 访问控制和安全

* 配置 [organization-scoped model configurations](/langsmith/model-configurations#organization-wide-provider-control) 和模型提供者机密。
* 使用 [Organization Restricted role](/langsmith/rbac#organization-restricted) 为承包商和合作伙伴提供工作空间访问权限，而无需公开账单、设置或使用情况。
* 组织管理员和操作员可以[deactivate and reactivate members' personal access tokens](/langsmith/create-account-api-key#deactivate-or-delete-a-personal-access-token)。

### 沙箱

* 沙箱通常在所有云中可用。
* 沙箱不再需要显式的 JuiceFS 依赖性。

### 可观察性和评估* 在对话轨迹视图中分析轨迹，使用在线评估器对其进行评分，并将其添加到注释队列和数据集中。
* 使用 LangSmith 聊天、模板或编码代理构建和发布 [custom apps](/langsmith/custom-apps) 用于注释、实验、跟踪和其他 LangSmith 数据。通过聊天进行构建和编辑需要 [self-hosted chat setup](/langsmith/custom-apps#configure-self-hosted-chat)，包括沙箱服务 URL 和签名密钥。
* 使用 Jev 和 SemIf 决策模型进行在线和离线评估。
* 使用新的、富有表现力的查询语法和过滤界面构建过滤查询。
* 自定义图表包括内置模板、更多支持的指标和布局改进。

### 史密斯数据库

* [SmithDB](/langsmith/self-host-smithdb) 在 GCP、AWS 和 Azure 上普遍可用。
* 压实工人支持[KEDA scaling](/langsmith/self-host-smithdb-scale#scale-with-keda-instead)。
* ClickHouse 支持在 v0.19 结束。在升级到该版本之前启动 [migrating to SmithDB-backed SDK methods](/langsmith/smithdb-sdk-migration)。

升级前查看[upgrade guide](/langsmith/self-host-upgrades)。

**下载 Helm 图表：** [⟦T1849⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0/langsmith-0.17.0.tgz)

**2026-10-02**

## langsmith-0.16.39

**LangSmith 版本：** `0.16.69`

* LangSmith 通过更有效地重用模型定价数据，同时保留自定义定价和计算成本，减少了跟踪摄取期间的 Redis 负载。

**下载 Helm 图表：** [⟦T1851⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.39/langsmith-0.16.39.tgz)

**2026-10-02**## langsmith-0.18.0-rc.5

**LangSmith版本：**`0.18.2rc1`

* 此版本打包了与 langsmith-0.18.0-rc.1 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.1](#langsmith-0-18-0-rc-1)发行说明。

**下载 Helm 图表：** [⟦T1853⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.5/langsmith-0.18.0-rc.5.tgz)

**2026-10-02**

## langsmith-0.17.0-rc.61

**LangSmith 版本：** `0.17.29rc7`

* LLM 法官评估者的提示包含旧的和当前的输出模式，现在根据法官实际使用的模式检查分数，因此他们的分数被保存，错误被记录在正确的反馈键下。
* 在更新现有示例时，使用`PUT /v1/platform/datasets/{dataset_id}/examples`替换一次请求中的数据集示例再次成功；之前，它在使用较新的示例存储进行安装时返回 500 错误，包括全新的自托管安装。

**下载 Helm 图表：** [⟦T1856⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.61/langsmith-0.17.0-rc.61.tgz)

**2026-10-02**

## langsmith-0.17.0-rc.60

**LangSmith 版本：** `0.17.29rc6`* 在 AWS Bedrock 上使用 Claude Opus 5.5 或 Sonnet 5.5 的 LLM 法官评估者不会再因不受支持的强制工具选择而失败。
* 气隙自托管安装无法访问引擎的费率，因此引擎设置、项目设置和引擎概述现在指示支出不可用，而不是显示本地估算；尽管项目或组织限制为 0 仍会暂停引擎，但未对这些安装强制实施支出限制。
* 将模型清除按钮移至模型配置组合框中。
* 引擎接受操作员配置的 GitHub 应用程序页面 URL，而不限制其路径布局，包括企业范围的 GitHub Enterprise Cloud 应用程序。

**下载 Helm 图表：** [⟦T1858⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.60/langsmith-0.17.0-rc.60.tgz)

**2026-10-01**

## langsmith-0.17.0-rc.59

**LangSmith 版本：** `0.17.29rc5`

* V1 仪表板图例在 ClickHouse 部署中保留在图表卡中，当图例空间不足时，菜单中会提供额外的系列。
* 跟踪和运行列表显示一个垂直滚动条，可滚动表行并反映其位置，无需额外的外部滚动条。

**下载 Helm 图表：** [⟦T1860⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.59/langsmith-0.17.0-rc.59.tgz)

**2026-10-01**

## langsmith-0.18.0-rc.4

**LangSmith 版本：** `0.18.2rc1`* 此版本打包了与 langsmith-0.18.0-rc.1 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.1](#langsmith-0-18-0-rc-1)发行说明。

**下载 Helm 图表：** [⟦T1862⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.4/langsmith-0.18.0-rc.4.tgz)

**2026-10-01**

## langsmith-0.16.38

**LangSmith 版本：** `0.16.68`

* 此版本包含与 langsmith-0.16.37 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.16.37](#langsmith-0-16-37)发行说明。

**下载 Helm 图表：** [⟦T1864⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.38/langsmith-0.16.38.tgz)

**2026-10-01**

## langsmith-0.17.0-rc.58

**LangSmith版本：**`0.17.29rc4`

* 此版本打包了与 langsmith-0.17.0-rc.56 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.56](#langsmith-0-17-0-rc-56)发行说明。

**下载 Helm 图表：** [⟦T1866⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.58/langsmith-0.17.0-rc.58.tgz)

**2026-10-01**

## langsmith-0.18.0-rc.3

**LangSmith版本：**`0.18.2rc1`

* 此版本打包了与 langsmith-0.18.0-rc.1 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.1](#langsmith-0-18-0-rc-1)发行说明。

**下载 Helm 图表：** [⟦T1868⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.3/langsmith-0.18.0-rc.3.tgz)

**2026-10-01**

## langsmith-0.17.0-rc.57

**LangSmith版本：**`0.17.29rc4`

* 此版本打包了与 langsmith-0.17.0-rc.56 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.56](#langsmith-0-17-0-rc-56)发行说明。

**下载 Helm 图表：** [⟦T1870⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.57/langsmith-0.17.0-rc.57.tgz)

**2026-10-01**

## langsmith-0.17.0-rc.56

**LangSmith版本：**`0.17.29rc4`* 可选择在 Smith-go 中嵌入轨迹 gRPC 服务器。
* 自托管 LangSmith 操作员可以将精确的 OpenAI 兼容端点和 Azure 范围列入白名单，以便 Playground 和评估器调用使用可刷新的 Azure 工作负载身份令牌进行身份验证。
* 消息视图显示了 OpenAI 响应 API 调用上的用户消息，该消息以纯字符串形式发送，这就是与 previous_response_id 链接的调用或每个新回合发送的对话的方式；此前，这些用户消息已被删除。
* 模型配置编辑器和网关主页代码示例解释了网关应用模型和连接设置，而必须在 API 请求中设置最大令牌和温度等生成参数。
* 在自托管和 BYOC 部署中，组织管理员可以选择引擎运行的模型提供程序，查看每个提供程序的密钥是否已准备好，并从“设置”>“引擎”>“模型提供程序”添加缺少的密钥。

**下载 Helm 图表：** [⟦T1872⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.56/langsmith-0.17.0-rc.56.tgz)

**2026-10-01**

## langsmith-0.16.37

**LangSmith 版本：** `0.16.68`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1874⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.37/langsmith-0.16.37.tgz)

**2026-09-30**

## langsmith-0.17.0-rc.55**LangSmith 版本：** `0.17.29rc3`

* 此版本打包了与 langsmith-0.17.0-rc.54 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.54](#langsmith-0-17-0-rc-54)发行说明。

**下载 Helm 图表：** [⟦T1876⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.55/langsmith-0.17.0-rc.55.tgz)

**2026-09-30**

## langsmith-0.17.0-rc.54

**LangSmith 版本：** `0.17.29rc3`

* 编辑了 Context Hub Webhook 以加载其保存的自定义标头而不是不相关的响应标头，从而防止保存时覆盖。
* 允许自托管 Insights 部署明确选择 Vertex AI 模型的 Google 应用程序默认凭据，而不是存储服务帐户 JSON。
* 在没有可用的存储服务帐户凭据或 LLM 身份验证代理凭据时，启用自托管 LangSmith 聊天，以使用 Google 应用程序默认凭据对 Vertex AI 工作区模型进行身份验证。
* 仅在配置沙箱服务 URL 和签名密钥时才提供自定义应用程序浏览器创建和编辑，从而防止在配置不完整的部署中出现配置失败。有关设置要求，请参阅[Configure self-hosted chat](/langsmith/custom-apps#configure-self-hosted-chat)。

**下载 Helm 图表：** [⟦T1878⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.54/langsmith-0.17.0-rc.54.tgz)

**2026-09-30**

## langsmith-0.18.0-rc.2

**LangSmith 版本：** `0.18.2rc1`* 此版本打包了与 langsmith-0.18.0-rc.1 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.18.0-rc.1](#langsmith-0-18-0-rc-1)发行说明。

**下载 Helm 图表：** [⟦T1880⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.2/langsmith-0.18.0-rc.2.tgz)

**2026-09-30**

## langsmith-0.17.0-rc.53

**LangSmith 版本：** `0.17.29rc2`

* 此版本打包了与 langsmith-0.17.0-rc.52 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.52](#langsmith-0-17-0-rc-52)发行说明。

**下载 Helm 图表：** [⟦T1882⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.53/langsmith-0.17.0-rc.53.tgz)

**2026-09-30**

## langsmith-0.16.36

**LangSmith 版本：** `0.16.67`

* 此版本包含与 langsmith-0.16.34 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.16.34](#langsmith-0-16-34)发行说明。

**下载 Helm 图表：** [⟦T1884⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.36/langsmith-0.16.36.tgz)

**2026-09-30**

## langsmith-0.18.0-rc.1

**LangSmith版本：** `0.18.2rc1`* 当流式传输较长的响应时，Playground 不再遇到 React 嵌套更新崩溃。
* 模型配置编辑器和网关主页代码示例现在解释了网关应用模型和连接设置，而必须在 API 请求中设置最大令牌和温度等生成参数。
* 使托管模型请求上限可配置。
* 选择下拉菜单支持键盘选择并在关闭时返回焦点。搜索字段在更新时保留查询，文本区域尊重受控值，滑块将其标签暴露给屏幕阅读器。
* LLM Gateway 保留了Anthropic 消息和OpenAI 响应之间的延迟工具声明和有序工具添加，映射托管工具搜索声明并在搜索算法不同时发出警告，并拒绝聊天完成路由上不支持的搜索历史记录和延迟工具，而不是默默地更改其行为。
* 允许较慢的 ThinkingState 动画。
* 在 Studio 线程面板中折叠长中断负载的一部分，使该部分保持在指针下方，而不是跳回到线程的开头。
* 解决了使用限制独特违规错误。* 当助手、线程、cron 或连接请求失败时，部署页面显示访问和自定义身份验证指南，而不是显示空状态。
* 现在，更改工作区范围的服务密钥的角色需要拥有管理该密钥所覆盖的每个工作区中的密钥的权限，这与删除它的规则相匹配。
* 在 OpenAI 响应和 Anthropic 消息之间进行转换时，LLM 网关保留了匹配延迟工具的有序和重复激活，而无需重复工具定义。冲突的定义、不明确的名称以及与最初可用工具的冲突仍然被拒绝。
* 删除代码评估器不再等待沙箱快照清理，因此删除成功而不是超时。快照 ID 已排队，因此即使 API 关闭，清理操作仍会运行。
* 新的 SankeyChart 设计系统组件可视化各个阶段的数量 — 从模型到结果的来源、跨环境和工作负载的支出或任何加权流程。节点大小按流量、图例行过滤阶段，悬停阶段强调其链接。* 自定义模型价格条目现在具有克隆操作，就像内置条目一样。当您在模型定价面板外部单击、按 Esc 键或关闭模型定价面板时，模型定价面板会询问是否放弃未保存的更改。
* 统一的 LLM 网关在翻译已完成的流式响应输出（包括模型回退）时强制执行消息停止序列。匹配截断的交付文本和后续内容，同时保留完整的上游使用；它没有取消上游发电。合成仿真最多接受四个停止序列，每个序列最多 1024 UTF-8 字节；在发送响应请求之前，过大的输入被拒绝。
* 短暂的存储后端错误不再导致沙箱的文件系统在重新启动之前返回 I/O 错误。后端恢复后，读取再次成功。
* 当工作区模型配置指向 Vertex AI 上的 Gemini 时，聊天现在可以在第一次工具调用之后继续工作，并且不再拒绝工具调用打开已保存的 Gemini API 配置。
* 注释队列标题项现在按添加顺序而不是按字母顺序显示在队列编辑器、审阅侧边栏和 CSV 导出中。现有的标题保持当前的顺序。* 对批量运行删除实施每周每租户限制。
* 以页为单位读取元数据删除队列。
* 部署后自动运行 BYOC 预览 E2E 并报告 PR。
* Gemini OpenAI 兼容请求现在使用 Google 记录的skip_thought_signature_validator 哨兵填充缺少的工具调用思想签名，包括配置的 Gemini 路由。所提供的签名被保留。此解决方法允许无法往返签名的客户端继续工具对话，但不会恢复推理状态，并且可能会降低模型质量。
* 需要附件的在线和预览测试沙箱评估器现在在评分之前通过元数据 HEAD 解析每个附件的 MIME 类型。因此，即使附件密钥没有音频扩展，只要存储报告音频内容类型，内置语音指标就可以选择通话录音。
* 示例时间戳解析接受紧凑的日历时间戳、不带秒的时间以及其他 UTC 偏移格式。历史示例查询保留了微秒精度和数据集标签处理。元数据过滤器在双引号键内保留撇号。* 定价页面“所有型号”下列出的 OpenAI 型号现已解决成本问题，例如 GPT-5.6 Luna 和 Terra。每日价格同步仅读取页面默认显示的三个型号，因此其余型号保留最初创建的价格。报告没有提供者的运行也得到了纠正：GPT-5.6 Luna 和 Terra 的定价仍然是其发布费率，是 OpenAI 今天收费的 5 倍和 1.25 倍。
* 监控图表描述现在换行为多行，因此全文仍然可见。
* 加载已保存的 Bedrock Converse 配置（其模型 ID 是应用程序推理配置文件 ARN）现在将提供程序设置保留在额外参数中，因此预设运行时无需重新输入。
* 通过 Vertex AI 在 Gemini 3.x 模型上聊天现在完成了连续调用多个工具的回合，而不是一旦模型在调用之间讲述其工作就失败。
* Playground 中选定的 Claude Sonnet 5.5 以及Anthropic、Bedrock 和 Vertex AI 的模型配置。
* 在 AWS 前端预览版上安装了 main-fe Nginx 配置。* Google Vertex AI 模型配置现在将 Anthropic Claude 模型路由到 Vertex 的本机 Anthropic 消息 API，而 Gemini 和开放模型继续使用 OpenAI 兼容端点。现有的裸 Claude ID 继续有效，并且符合发布商资格的 ID 已自动标准化。
* 在达到运行限制之前，跟踪现在最多可以包含 100,000 次运行。
* 向摄取后端提供沙箱回调签名密钥。
* 修复了没有代理的工作区的路由。
* LangSmith Chat 现在在修改后的跟踪表上读取和写入 `field:value` 过滤器语法，并根据您的要求选择正确的范围 - 单次运行、根运行、任何运行或线程。它无法在您所在的范围内表达的过滤器被拒绝，而不是默默地清空表。

**下载 Helm 图表：** [⟦T1887⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.18.0-rc.1/langsmith-0.18.0-rc.1.tgz)

**2026-09-30**

## langsmith-0.17.0-rc.52

**LangSmith 版本：** `0.17.29rc2`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1889⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.52/langsmith-0.17.0-rc.52.tgz)

**2026-09-30**

## langsmith-0.17.0-rc.51

**LangSmith 版本：** `0.17.28rc1`

* 此版本打包了与 langsmith-0.17.0-rc.42 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.42](#langsmith-0-17-0-rc-42)发行说明。**下载 Helm 图表：** [⟦T1891⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.51/langsmith-0.17.0-rc.51.tgz)

**2026-09-29**

## langsmith-0.17.0-rc.50

**LangSmith 版本：** `0.17.28rc1`

* 此版本打包了与 langsmith-0.17.0-rc.42 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.42](#langsmith-0-17-0-rc-42)发行说明。

**下载 Helm 图表：** [⟦T1893⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.50/langsmith-0.17.0-rc.50.tgz)

**2026-09-29**

## langsmith-0.17.0-rc.49

**LangSmith 版本：** `0.17.28rc1`

* 此版本打包了与 langsmith-0.17.0-rc.42 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.42](#langsmith-0-17-0-rc-42)发行说明。

**下载 Helm 图表：** [⟦T1895⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.49/langsmith-0.17.0-rc.49.tgz)

**2026-09-29**

## langsmith-0.17.0-rc.48

**LangSmith版本：**`0.17.29rc1`

* 此版本打包了与 langsmith-0.17.0-rc.44 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.44](#langsmith-0-17-0-rc-44)发行说明。

**下载 Helm 图表：** [⟦T1897⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.48/langsmith-0.17.0-rc.48.tgz)

**2026-09-29**

## langsmith-0.17.0-rc.46

**LangSmith 版本：** `0.17.28rc1`

* 此版本打包了与 langsmith-0.17.0-rc.42 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.42](#langsmith-0-17-0-rc-42)发行说明。

**下载 Helm 图表：** [⟦T1899⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.46/langsmith-0.17.0-rc.46.tgz)

**2026-09-29**

## langsmith-0.17.0-rc.47

**LangSmith版本：** `0.17.29rc1`* 此版本打包了与 langsmith-0.17.0-rc.44 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.44](#langsmith-0-17-0-rc-44)发行说明。

**下载 Helm 图表：** [⟦T1901⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.47/langsmith-0.17.0-rc.47.tgz)

**2026-09-29**

## langsmith-0.16.35

**LangSmith 版本：** `0.16.67`

* 此版本打包了与 langsmith-0.16.34 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.16.34](#langsmith-0-16-34)发行说明。

**下载 Helm 图表：** [⟦T1903⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.35/langsmith-0.16.35.tgz)

**2026-09-29**

## langsmith-0.17.0-rc.45

**LangSmith 版本：** `0.17.28rc1`

* 此版本打包了与 langsmith-0.17.0-rc.42 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.42](#langsmith-0-17-0-rc-42)发行说明。

**下载 Helm 图表：** [⟦T1905⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.45/langsmith-0.17.0-rc.45.tgz)

**2026-09-28**

## langsmith-0.17.0-rc.44

**LangSmith版本：**`0.17.29rc1`

*“跟踪工具”选项卡显示功能工具以及提供者服务器工具，例如OpenAItool_search，并且无法识别的条目不再隐藏运行中的其他工具。

**下载 Helm 图表：** [⟦T1907⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.44/langsmith-0.17.0-rc.44.tgz)

**2026-09-26**

## langsmith-0.17.0-rc.43

**LangSmith 版本：** `0.17.28rc1`

* 此版本打包了与 langsmith-0.17.0-rc.42 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.42](#langsmith-0-17-0-rc-42)发行说明。

**下载 Helm 图表：** [⟦T1909⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.43/langsmith-0.17.0-rc.43.tgz)

**2026-09-24**## langsmith-0.17.0-rc.42

**LangSmith 版本：** `0.17.28rc1`

* 评估器列表 API 接受 agent_id 过滤器以返回附加到代理环境或标记数据集的评估器。
* 在未配置 API 密钥时，自托管 Playground 和 LLM 评估器可以使用 Azure Kubernetes 服务工作负载身份向 Azure OpenAI 进行身份验证。
* 为帐单页面结帐发出结帐步骤视图。
* 图表显示形状感知加载骨架，而不是加载数据时的临时零值，评估器支出图表使用保留最终布局的条形和公制占位符。
* 引擎问题描述保留了简洁的散文，同时将提到的文件路径、函数、类、工具和代码标识符呈现为内联代码。
* 回答 204，而不是脱身 200。
* 自托管升级可以重新运行使用计量迁移，而不会重复触发错误或用默认费率替换现有模型定价。
* LLM Gateway 支持使用工作区凭据对 TypeSafe 的 System One API 进行直接直通请求。
* 评估器变量映射清楚地解释了轨迹和非轨迹变量不能一起使用。* 代理身份验证自动注册需要客户端秘密身份验证的 MCP OAuth 客户端，将其凭据与现有公共客户端支持一起安全存储。
* 图表显示加载与其最终可视化相匹配的占位符，包括条形图、折线图、圆环图、指标图和迷你图。
* 使用编辑器窗格调整分类评估器字段的大小，将描述和删除类别按钮保留在反馈配置卡内。
* 当 Polly 开始编写文件时，新的自定义应用程序会打开预览面板，未完成的初稿会一直被覆盖，直到生成完成且预览准备就绪。
* 自定义应用程序预览在启动时显示动画加载插图，并提供静态版本以减少动作，并且发布的预览在准备好时淡入。
*代理更新拒绝对后端类型或沙箱范围的更改，匹配现有的UI行为，新代理需要使用不同的后端；其他沙箱设置仍然可编辑。
* 保持分割视图窗格调整大小手柄可抓取。* 轨迹评估器的保留升级不再通过近似开始时间来限制跟踪，升级根运行及其最早的子级以及其余部分，并且轨迹评估器跟踪上的评估运行链接将被保留，直到它可以指向正确的运行。
* 网关提供商搜索字段使用了更舒适的高度，同时与标准组件尺寸保持一致。
* 上次重试失败的线程或轨迹自动化批处理不再留下部分页面光标，因此下一个计划窗口从窗口开头而不是页面中间开始，并且未配置轨迹服务 URL 的自动化现在记录一个失败的规则日志条目，而不是重试直到尝试限制。
* LangSmith Go 和 Java SDK 可以列出、更新和删除已保存的 Insights 报告配置，包括其重复计划。
* 保留代理选择器页面的顶部栏。
* 线程跟踪 API 接受 `trace_filter` 和 `tree_filter` 查询参数，用于过滤根运行并匹配跟踪树中任何位置的运行。
* 按创建者过滤自定义应用程序列表，并将选择保留在页面 URL 中。* 保留红队探测claims_no_terminal_answer。
* 隐藏没有匹配键的反馈快捷键。
* 当配置无效时，评估器侧面板禁用“保存”并显示原因；更正配置可再次启用保存。
* 浏览器返回在返回最初加载的页面时保留了导航防护，包括清理空的、未部署的自定义应用程序。
* 现在，使用“包括注释者姓名和每行注释”下载实验结果时，每个反馈列中都会保留自动评估者分数以及人工注释。
* 评估者表格在保存工具提示中而不是横幅中解释了验证错误；在配置生效之前，“保存”保持禁用状态。
* 沙箱可以代表您调用LangSmith API，而无需沙箱内的 API 密钥；在创建时传递 `access_delegation` 授予您完全访问权限或特定的权限列表；沙箱从来不保存凭证，并且拨款的上限取决于您在每次请求时可以执行的操作。* 从系统快照的共享、只读目录创建沙箱：system/default:latest、system/custom-apps:latest 使用 Smith Apps 工具，以及 system/code-evaluators:latest 使用预安装的 NumPy，从相同的沙箱和队列选择器中选择系统或工作区快照。
* 使用通过 API 密钥进行身份验证的组织范围模型配置的评估者不再尝试按模型进行 OAuth 令牌交换，并且以这种方式配置的 Amazon Bedrock 模型不再因不受支持而被拒绝。
* 网关仅请求共享网关项目记录的跟踪，而不是在 API 密钥或特定于用户的项目中创建重复项；现有的特定于调用者的项目及其历史痕迹保持不变。
* 在访问委托授权下调用 API 的沙箱仍然可以创建沙箱，但不能再授予自己的授权，并且委托调用的审计条目现在命名为创建它的沙箱。* 引擎读取成功工具结果的内容，而不仅仅是其状态，归档问题，其中调用返回的数据少于其自己的结果声明的数据，或者到达的值被截断，并且由于错误不再被忽略而从未出现过缺陷。
* 当运行评估器使用线程或轨迹源，或者线程和轨迹评估器使用运行源时，评估器侧面板显示映射错误并阻止保存，并在评估器目标更改时更新验证。
* 为红队高严重性提供了自己的图表颜色。
* 跟踪项目的跟踪和运行表上的“列”菜单允许您取消选择“状态”和“名称”，并将它们与其他列一起拖动到任意顺序。
* LangSmith 在模型访问策略中支持 TypeSafe，并为直接网关请求提供系统一示例。
* TypeSafe Jev 调用的 LLM 网关跟踪包括令牌使用情况以及按 TypeSafe 公布的费率计算的成本。
* 使用 30 分钟的分段 ABAC 延迟窗口。
* 系统/代码评估器：最新快照包括 pandas、jsonschema、SciPy 和 scikit-learn 以及 NumPy，因此评估器可以使用 ACE 支持的 Python 包，而无需安装它们。* 通过轨迹处理传播可用工具 (2/7)。
* 从 OpenAI 痕迹中提取可用工具 (3/7)。
* LangChain 轨迹使用根运行中的消息 ID 来识别主要对话，当没有唯一匹配可用或可选根丰富失败时，回退到现有选择，其他格式不会获取此丰富，并且处理运行和可选根共享一个字节预算，默认消息视图和轨迹贡献限制为 200 MB。
* 项目统计侧边栏显示缓存命中率高于流速率，帮助您查看提示缓存提供的输入令牌的份额。
* 侧边栏打开通知，查看平台公告和账户通知，不打扰您的工作；事件警报仍然位于页面顶部。
* 引擎红队在引擎已扫描的项目上运行，从该项目的代理概述开始，并运行较短的确认扫描，而不是每次都重新派生应用程序映射。* Trajectory evaluation selected the latest trace by its root run's start time rather than a child LLM run's start time; trajectory metadata reported each trace's actual root start time and marked scopes with missing root timestamps as incomplete.
* 可以列出沙箱的服务 URL，显示哪些端口被共享以及如何共享，并且可以关闭一个或全部端口的共享； previously a service URL could be created but never inspected or withdrawn.
* Kept the target's answer inside the judge's read window.
* The evaluator configuration form displayed the complete sampling-rate percentage at every supported input size.
* 保存问题板的 GitHub 设置会清除项目中每个问题的修复分支和拉取请求链接，即使存储库本身没有更改，因此仅编辑基本分支或自动打开 PR 切换会默默地将问题与已打开或合并的拉取请求分离； board settings no longer touched those links at all.* 当跟踪批次的上传时间比服务器等待的时间长时，/runs/multipart 和 /runs/batch 停止读取并返回 408 请求超时而不是 503； a timeout caused by the server rather than the upload returned 504.
* Organizations could disable API-key-authenticated key creation from General settings; signed-in users with organization management permission could update the setting, and existing keys continued to work.
* When a graph called interrupt() with a response_schema, Studio rendered typed fields for the resume value instead of a free-form JSON editor; interrupts without a schema kept the JSON editor.
* 部署表单在提交前修剪环境变量名称周围的空格，防止意外空格导致部署失败；环境变量值保持不变。
* Workspace tooltips on the API Keys page stayed compact and let you scroll through the full list while keeping the heading visible.* LLM 网关从统一 API 请求和回退中省略了温度，除非明确支持目标 OpenAI 模型和推理设置，从而防止较新模型上出现不支持的温度错误；自定义OpenAI兼容提供程序和本机直通请求保持不变。

**下载 Helm 图表：** [⟦T1914⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.42/langsmith-0.17.0-rc.42.tgz)

**2026-09-24**

## langsmith-0.16.34

**LangSmith 版本：** `0.16.67`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1916⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.34/langsmith-0.16.34.tgz)

**2026-09-23**

## langsmith-0.16.33

**LangSmith 版本：** `0.16.66`

* 将沙箱来宾 Linux 内核更新至 6.1.186，以包含自托管沙箱映像中的安全修复程序。

**下载 Helm 图表：** [⟦T1918⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.33/langsmith-0.16.33.tgz)

**2026-09-23**

## langsmith-0.17.0-rc.41

**LangSmith 版本：** `0.17.25rc1`

* 此版本打包了与 langsmith-0.17.0-rc.33 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.33](#langsmith-0-17-0-rc-33)发行说明。

**下载 Helm 图表：** [⟦T1920⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.41/langsmith-0.17.0-rc.41.tgz)

**2026-09-23**

## langsmith-0.17.0-rc.40

**LangSmith 版本：** `0.17.25rc1`

* 此版本打包了与 langsmith-0.17.0-rc.33 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.33](#langsmith-0-17-0-rc-33)发行说明。**下载 Helm 图表：** [⟦T1922⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.40/langsmith-0.17.0-rc.40.tgz)

**2026-09-23**

## langsmith-0.16.32

**LangSmith版本：**`0.16.65`

* 实验表中的评估器列标题不再以固定宽度截断 - 加宽列可显示完整的评估器名称，并且拖动列现在会立即更改其宽度，而不是看起来不执行任何操作。

**下载 Helm 图表：** [⟦T1924⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.32/langsmith-0.16.32.tgz)

**2026-09-23**

## langsmith-0.17.0-rc.39

**LangSmith版本：** `0.17.25rc1`

* 此版本打包了与 langsmith-0.17.0-rc.33 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.33](#langsmith-0-17-0-rc-33)发行说明。

**下载 Helm 图表：** [⟦T1926⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.39/langsmith-0.17.0-rc.39.tgz)

**2026-09-22**

## langsmith-0.17.0-rc.38

**LangSmith 版本：** `0.17.25rc1`

* 此版本打包了与 langsmith-0.17.0-rc.33 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.33](#langsmith-0-17-0-rc-33)发行说明。

**下载 Helm 图表：** [⟦T1928⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.38/langsmith-0.17.0-rc.38.tgz)

**2026-09-22**

## langsmith-0.16.31

**LangSmith 版本：** `0.16.63`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1930⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.31/langsmith-0.16.31.tgz)

**2026-09-22**

## langsmith-0.16.30

**LangSmith 版本：** `0.16.62`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1932⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.30/langsmith-0.16.30.tgz)

**2026-09-22**## langsmith-0.17.0-rc.37

**LangSmith版本：**`0.17.25rc1`

* This release packages the same LangSmith application version as langsmith-0.17.0-rc.33.请参阅下面的[langsmith-0.17.0-rc.33](#langsmith-0-17-0-rc-33)发行说明。

**下载 Helm 图表：** [⟦T1934⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.37/langsmith-0.17.0-rc.37.tgz)

**2026-09-21**

## langsmith-0.16.29

**LangSmith 版本：** `0.16.61`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1936⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.29/langsmith-0.16.29.tgz)

**2026-09-19**

## langsmith-0.16.28

**LangSmith版本：** `0.16.60`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1938⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.28/langsmith-0.16.28.tgz)

**2026-09-19**

## langsmith-0.17.0-rc.36

**LangSmith 版本：** `0.17.25rc1`

* This release packages the same LangSmith application version as langsmith-0.17.0-rc.33.请参阅下面的[langsmith-0.17.0-rc.33](#langsmith-0-17-0-rc-33)发行说明。

**下载 Helm 图表：** [⟦T1940⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.36/langsmith-0.17.0-rc.36.tgz)

**2026-09-18**

## langsmith-0.16.27

**LangSmith 版本：** `0.16.59`

* This release packages the same LangSmith application version as langsmith-0.16.26.请参阅下面的[langsmith-0.16.26](#langsmith-0-16-26)发行说明。

**下载 Helm 图表：** [⟦T1942⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.27/langsmith-0.16.27.tgz)

**2026-09-18**

## langsmith-0.17.0-rc.35

**LangSmith 版本：** `0.17.25rc1`* 此版本打包了与 langsmith-0.17.0-rc.33 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.33](#langsmith-0-17-0-rc-33)发行说明。

**下载 Helm 图表：** [⟦T1944⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.35/langsmith-0.17.0-rc.35.tgz)

**2026-09-18**

## langsmith-0.16.26

**LangSmith 版本：** `0.16.59`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1946⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.26/langsmith-0.16.26.tgz)

**2026-09-17**

## langsmith-0.16.25

**LangSmith 版本：** `0.16.58`

* 此版本包含与 langsmith-0.16.24 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.16.24](#langsmith-0-16-24)发行说明。

**下载 Helm 图表：** [⟦T1948⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.25/langsmith-0.16.25.tgz)

**2026-09-17**

## langsmith-0.17.0-rc.34

**LangSmith 版本：** `0.17.25rc1`

* 此版本打包了与 langsmith-0.17.0-rc.33 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.33](#langsmith-0-17-0-rc-33)发行说明。

**下载 Helm 图表：** [⟦T1950⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.34/langsmith-0.17.0-rc.34.tgz)

**2026-09-17**

## langsmith-0.16.24

**LangSmith 版本：** `0.16.58`

* 在未配置 API 密钥时，自托管 Playground 和 LLM 评估器可以使用 Azure Kubernetes 服务工作负载身份向 Azure OpenAI 进行身份验证。
* 自托管升级可以重新运行使用计量迁移，而不会重复触发错误或用默认费率替换现有模型定价。**下载 Helm 图表：** [⟦T1952⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.24/langsmith-0.16.24.tgz)

**2026-09-17**

## langsmith-0.17.0-rc.33

**LangSmith版本：**`0.17.25rc1`

* 平滑的选项卡指示器转换/动画。
* 删除了额外的过滤器错误工具提示边框。
* 使用仪表板的“分组依据”控件现在自动检测默认 API 密钥支出上限策略上配置的标题，允许直接按标题分组，而不是从成本控制策略行打开它；如果未配置标头，该选项会解释要添加的内容和位置。
* 分组保存的视图控件。
* 记录沙箱成本细分的每小时存储归因，同时保留现有的聚合计费，重复样本自动替换实体详细信息和工作区聚合。
* 使用与“跟踪”页面相同的预设范围，按每个跟踪运行的时间过滤注释队列“查看所有项目”页面。
* 注释队列“查看所有项目”页面现在显示每个项目的运行开始时间，允许在不打开跟踪的情况下查看触发跟踪的时间。
* 按模型提供商在 API 密钥或用户中对 LLM 网关的使用情况进行分组，以比较提供商之间的支出并筛选特定提供商。* 现在，在注释队列中的线程项之间切换会替换前一个线程的消息，而不是将新线程覆盖在它们之上。
* Context Hub 的 Markdown 预览窗格现在无需编辑即可渲染文件，从而防止富文本编辑器无意中重写存储的字节；编辑发生在“编辑”选项卡中，影响存储库中的确切字节，并且当您在文件之间移动时，您的预览/编辑选择仍然存在。
* 将每个 OpenAI 客户端固定到部署区域。
* 经过身份验证的网关请求可以选择在 X-LangSmith-Anthropic-Passthrough 中发送不透明的原始提供商令牌。 LangSmith OAuth 使用标准授权承载身份验证；只有内置 Anthropic 请求将令牌作为承载者转发，而不访问工作区提供者机密，将令牌有效性留给 Anthropic。其他提供商和自定义Anthropic兼容端点使用典型的获取密钥。保存的模型/路线、目录和混合后备链保留了现有权限、策略、权利和特定于提供商的会计。
* 恢复了对组合部署的 EU Vertex 推断。
* 更正了 Jira 目的地品牌。* 公开共享的线程页面不再显示无法成功的共享操作。
* 停止对用户组进行片状测试。
* 对齐的红队测试徽章。
* 对齐的环境选择器。
* 修复了环境 ID 工具提示上的名称。
* 跟踪主动红队报道。
* 模型的安全拒绝现在提供解释而不是空回复，失败的工具调用指示失败而不是完成，并且评估器搜索澄清运行每个评估器评分的内容。从聊天面板中删除了不起作用的语音按钮。
* 当两个选定的模型都使用另一个提供商时，Insights 不再警告仅针对 OpenAI 或 Anthropic 的优化。
* 当跟踪项目在默认时间范围内缺少跟踪时，范围现已扩大到包括最多 30 天前的最新跟踪。如果设置了明确的范围，则空表旁边会出现扩展该范围的选项。
* 为非门控操作启用可流传输的 HTTP MCP。
* 保留 langgraph-api 的 Trivy 操作权限。
* 实验表中的编辑和删除现在检查项目权限以匹配 BE。
* 当导航标志打开时，将消息重命名为轨迹。* 问题详细信息标头现在从问题的上次修改时间读取时间戳，从而防止例行更新（例如链接新证据的引擎）和刷新描述，从而使已关闭的问题看起来刚刚标记为已完成；它现在显示为“已更新\<when>”，其中包含有关谁关闭问题以及何时在下面的历史记录中显示的详细信息。
* 避免了昂贵的错误补水。
* 跟踪项目的跟踪和运行表上的“列”菜单现在允许取消选择“状态”和“名称”，并将它们与其他列一起拖动到任意顺序。
* 禁用亚太地区影子版本。
* 按线程分组的自动化现在可以发送带有匹配对话及其运行的 Webhook 有效负载。
* 当导航视图打开时，将导出按钮标记为轨迹。
* 引入了一个新的公共端点，通过沙箱和快照细分记录的每小时使用成本，并具有资源过滤器和光标分页。检查点存储仍保留在沙箱中，完整的存储细分与记录的工作空间总数一致。* 当项目统计请求未返回时，引擎扫描不再彻底失败；它继续使用它可以选择的错误和基线跟踪，通知代理有关丢失的选择，并记录统计调用失败的原因。
* 保持跟踪窗格打开以进行悬停卡交互。
* 优先考虑现实的红队调查。
* 引擎现在可以扫描名称包含标点符号、Unicode 或特殊字符的项目，以防止其板在分析开始时停滞。
* 缓解 SSRF 时返回错误而不是 500。
* 更新了 Python 3.14 的代码评估器默认值。
* 在截断的工具调用或仅包含想法的响应保存到对话中后，Amazon Bedrock 上的舰队代理不再每次都失败，而是使用下一条消息继续。
* Insights 现在推荐了一个强大的思维模型和一个具有大上下文窗口的快速总结模型，并且没有针对混合提供者的警告。
* LangSmith Go 和 Java SDK 现在可以保存 Insights 报告配置，使客户能够以编程方式创建 UI 可见的 Insights 报告。* 现在关闭自动化会停止其回填和实时评估，而不是在重新激活时恢复它们；禁用的自动化在关闭时继续推进其位置，这意味着重新激活大致从其暂停点恢复，避免了对关闭时提交的每个跟踪进行冗余评估。
* 注释队列“查看所有项目”页面上的标头计数和删除确认现在反映了活动时间范围而不是整个队列，项目计数端点接受 min_start_time 和 max_start_time。
* 当规则、playground 实验或 UI 代码评估器的评估器分数违反工作区反馈键配置（例如，5 分对应 0-1 范围）时，LangSmith 现在会记录运行的错误反馈，并在注释中注明拒绝原因，而不是默默地删除它。
* 添加了空状态提示。
* 安装了 pnpm 并在非冲突失败时使构建作业失败。
* 将沙盒服务 URL 握手路由到 smith-go。
* 隐藏单圈轨迹导航。
* 将继承的螺纹过滤器限制为十圈。* 尽管保存了分数，但更改先前已完成的队列项目的反馈分数仍会引发“无法更新审阅时间”错误；吐司被拿掉了，但分数仍然像以前一样保存。
* 详细信息窗格现在可以填充狭窄的屏幕，而不会浪费左侧边缘的空间，调整大小手柄支持使用箭头键、Home 和 End 进行键盘导航，并显示可见的焦点指示器。
* 发现页面上的每次运行都已处理的回填现在继续到下一页，而不是提前结束窗口，从而允许评估该页面后面的运行。
* 切换到摄取队列等待页面而不是挂起计数。
* 公开公开的 OIDC 集成。
* 修复了在项目之间切换时过时的运行详细信息内容。
* 撤销个人访问令牌会保留其原始有效期，而恢复令牌仅在该有效期仍然有效时才能恢复访问权限。
* 提供了已撤销的个人访问令牌 (PAT) 的恢复。
* 选择用于警报通知的 Slack 频道现在可以在足够大的工作区中运行，以便频道列表停止加载。
* 避免了 Terraform 更改作业中的 Dorny API 速率限制。* 统一跟踪过滤并显示匹配的运行摘要。
* 在共享跟踪面板中强制执行瀑布最小宽度。
* 汇总 RUN_RULES_TWO_POINTER_BACKFILL_TENANTS 以进行状态检查 deprecate_dual_reads。
* 仪表板图表反馈关键建议现在包括来自运行级和线程级反馈的关键。
* 直接从“设置”中的 API 密钥表撤销和恢复个人访问令牌，恢复保留令牌的到期日期，过期的令牌显示禁用的恢复密钥操作并附有说明。
* 队列线程更新现在跨类型、批量和 LangGraph 代理请求保留系统管理的所有权元数据。
* Studio 内存编辑器在滚动长内存项目时保持其关闭按钮可见。
* 使用输入、输出或错误文本过滤器的警报现在匹配运行，无论 blob 存储和 ClickHouse 搜索设置如何，仅当启用 blob 存储和 ClickHouse 搜索时，搜索令牌仍写入 ClickHouse。
* 代理概述卡和网关连接面板中的部分分隔符现在在明暗模式下具有更强的对比度。* 在列出线程跟踪时选择 TURN_NUMBER，以返回每个跟踪在页面上的时间顺序位置。轮数也可用于公共共享线程。

**下载 Helm 图表：** [⟦T1954⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.33/langsmith-0.17.0-rc.33.tgz)

**2026-09-17**

## langsmith-0.16.23

**LangSmith 版本：** `0.16.57`

* 修复角色无权限时列出组织角色失败的问题；现在，这样的角色会返回一个空的权限列表，而不是使整个角色列表不可用。

* 修复了安全漏洞。有关详细信息，请参阅 CVE-2026-7210。

**下载 Helm 图表：** [⟦T1956⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.23/langsmith-0.16.23.tgz)

**2026-09-17**

## langsmith-0.17.0-rc.32

**LangSmith 版本：** `0.17.24rc1`

* 此版本打包了与 langsmith-0.17.0-rc.26 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.26](#langsmith-0-17-0-rc-26)发行说明。

**下载 Helm 图表：** [⟦T1958⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.32/langsmith-0.17.0-rc.32.tgz)

**2026-09-17**

## langsmith-0.17.0-rc.31

**LangSmith 版本：** `0.17.24rc1`

* 此版本打包了与 langsmith-0.17.0-rc.26 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.26](#langsmith-0-17-0-rc-26)发行说明。

**下载 Helm 图表：** [⟦T1960⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.31/langsmith-0.17.0-rc.31.tgz)

**2026-09-15**

## langsmith-0.17.0-rc.30

**LangSmith 版本：** `0.17.24rc1`* 此版本打包了与 langsmith-0.17.0-rc.26 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.26](#langsmith-0-17-0-rc-26)发行说明。

**下载 Helm 图表：** [⟦T1962⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.30/langsmith-0.17.0-rc.30.tgz)

**2026-09-14**

## langsmith-0.17.0-rc.29

**LangSmith 版本：** `0.17.24rc1`

* 此版本打包了与 langsmith-0.17.0-rc.26 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.26](#langsmith-0-17-0-rc-26)发行说明。

**下载 Helm 图表：** [⟦T1964⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.29/langsmith-0.17.0-rc.29.tgz)

**2026-09-14**

## langsmith-0.17.0-rc.28

**LangSmith 版本：** `0.17.24rc1`

* 此版本打包了与 langsmith-0.17.0-rc.26 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.26](#langsmith-0-17-0-rc-26)发行说明。

**下载 Helm 图表：** [⟦T1966⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.28/langsmith-0.17.0-rc.28.tgz)

**2026-09-14**

## langsmith-0.17.0-rc.27

**LangSmith 版本：** `0.17.24rc1`

* 此版本打包了与 langsmith-0.17.0-rc.26 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.26](#langsmith-0-17-0-rc-26)发行说明。

**下载 Helm 图表：** [⟦T1968⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.27/langsmith-0.17.0-rc.27.tgz)

**2026-09-14**

## langsmith-0.16.22

**LangSmith版本：**`0.16.55`

* 当启用端点身份验证时，LangSmith 为部署信息端点提供经过身份验证的启动请求。

**下载 Helm 图表：** [⟦T1970⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.22/langsmith-0.16.22.tgz)

**2026-09-14**

## langsmith-0.17.0-rc.26

**LangSmith 版本：** `0.17.24rc1`* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1972⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.26/langsmith-0.17.0-rc.26.tgz)

**2026-09-14**

## langsmith-0.16.21

**LangSmith 版本：** `0.16.54`

* 此版本包含与 langsmith-0.16.20 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.16.20](#langsmith-0-16-20)发行说明。

**下载 Helm 图表：** [⟦T1974⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.21/langsmith-0.16.21.tgz)

**2026-09-14**

## langsmith-0.16.20

**LangSmith 版本：** `0.16.54`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T1976⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.20/langsmith-0.16.20.tgz)

**2026-09-11**

## langsmith-0.16.19

**LangSmith 版本：** `0.16.52`

* 此版本打包了与 langsmith-0.16.18 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.16.18](#langsmith-0-16-18)发行说明。

**下载 Helm 图表：** [⟦T1978⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.19/langsmith-0.16.19.tgz)

**2026-09-10**

## langsmith-0.16.18

**LangSmith 版本：** `0.16.52`

* 避免在 v16 版本中进行完全安装。

**下载 Helm 图表：** [⟦T1980⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.18/langsmith-0.16.18.tgz)

**2026-09-09**

## langsmith-0.17.0-rc.25

**LangSmith 版本：** `0.17.20rc1`

* 此版本打包了与 langsmith-0.17.0-rc.23 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.23](#langsmith-0-17-0-rc-23)发行说明。

**下载 Helm 图表：** [⟦T1982⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.25/langsmith-0.17.0-rc.25.tgz)

**2026-09-09**

## langsmith-0.16.17

**LangSmith 版本：** `0.16.50`* 此版本打包了与 langsmith-0.16.16 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.16.16](#langsmith-0-16-16)发行说明。

**下载 Helm 图表：** [⟦T1984⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.17/langsmith-0.16.17.tgz)

**2026-09-09**

## langsmith-0.17.0-rc.24

**LangSmith 版本：** `0.17.20rc1`

* 此版本打包了与 langsmith-0.17.0-rc.23 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.23](#langsmith-0-17-0-rc-23)发行说明。

**下载 Helm 图表：** [⟦T1986⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.24/langsmith-0.17.0-rc.24.tgz)

**2026-09-09**

## langsmith-0.17.0-rc.23

**LangSmith 版本：** `0.17.20rc1`

* 修复了前端部署和警报故障。
* 无需面向用户的发行说明；仅依赖项维护更新。
* 允许部署离开托管模式。
* 按缓存读取速率定价顶点引擎输入令牌。
* 修复了打开的 Dependabot 警报。
* 当 Slack 通道事件由于交付失败、机器人令牌丢失、无法显示的中断或不明确的路线而在到达托管深度代理之前失败时，它会在 `mda logs` 和部署日志 UI 中出现，而不是静默失败。
* 路由 Bedrock xAI 推理配置文件。
* 将计费警报路由至专用计费渠道。
* 配置代理身份验证 OAuth 回调。
* 忽略没有名字的代理。* 路由欧盟修复通过区域OpenAI运行。
* 已发送的代理身份验证路由上的轮询凭证会话。
* Led Slack 发出带有标题的警报。
* 共享线程创建了一个任何人都可以在没有LangSmith帐户的情况下打开的链接，显示线程中的每个回合及其运行轨迹和反馈分数。该链接始终反映线程的当前内容，包括共享后添加的回合，取消共享会立即撤销它。
* 在顶点路径上设置所有三个提示缓存断点。
* 增加了最近的过滤器去抖。
* 在粘性标题下方保留代理概述编辑。
* 监控 Asynq 速率限制重试，无需日志。
* 协调沙箱配置。
* 删除了消息视图的额外填充。
* 在加载预览中显示的示例运行时，使用跟踪或树过滤器配置评估器不再超时。
* 使代理挂钩与代理 API 合约保持一致。
* 孤立的评估者快照。
* 当代理或 OAuth 提供凭据时接受空白 API 密钥。
* 允许 exec 关闭命令的标准输入。
* 当请求上下文完成时退出后备链。
* 将 BYOC M​​anager 移至基础设施。
* 将验证错误记录为字符串。* 隐藏跟踪过滤器，无闪烁。
* 当代理因连接的集成仍需要 OAuth 而暂停时，Slack 现在会显示一个可直接打开授权链接的连接按钮。以前，运行会因一般通知而暂停，并且无法完成从 Slack 的连接。
* LangSmith MCP 连接器在支持时使用客户端 ID 元数据文档，并保留动态客户端注册作为兼容性回退。
* 工作区编辑者现在可以通过“设置”>“资源标签”将资源分配给应用程序标签值。尽管允许编辑者应用应用程序标签，但该页面之前仍因权限错误而失败。
* 解码轨迹端点上的@openai/agents JS SDK的`function_call_result`项和camelCase`callId`字段，解锁管理工具状态客户端的JS代理的消息视图。
* Alembic git-revisions（删除了 ALEMBIC_HEAD 合并冲突）。
* 减少嘈杂的 BYOC Kubernetes 警报。
* 清理失败的线程沙箱。
* 在提交查找中显示当前 SHA。
* 注册后恢复组织邀请。* 当候选者未在配置的超时内返回响应标头时，LLM 网关后备链现在可以前进到下一个模型。标头到达后，活动响应流继续。
* 同时启动本地堆栈和工作区。
* 为 BYOC 数据平面引脚烘焙 Alembic 链。
* 与本地同时运行后端启动堆栈。
* 规范化的亚太地区负载均衡器环境。
* OAuth 授权会话现在接受规范的 `owner_type` 和 `owner_id` 字段，允许人员为用户或代理授权托管凭据。旧版请求和响应形状仍然支持已弃用的 `principal_id` 和 `agent_id` 字段。
* 自托管部署现在可以将 REST 调用者的 `X-Fleet-Forward-*` 标头转发到代理调用的自定义 MCP 服务器，因此这些服务器前面的策略网关可以查看每个调用的上下文，例如最终用户身份。默认关闭；通过 `FLEET_MCP_FORWARD_CALLER_HEADERS=true` 启用。值由调用者断言，未经 LangSmith 验证。
* 默认跟踪过滤器为根运行。
* GitHub Actions 配额页面。
* 将 Studio 消息操作向右对齐。* 部署的自定义安装和构建命令现在显示在“详细信息”面板中，并且“新修订”对话框会根据当前有效的值预先填充它们。以前，这些命令会持续存在并应用于每个构建，但不会在任何地方显示，因此任何必须调试构建的人都看不到继承的命令。
* 更新了组织计划徽章颜色。
* 商业私有 ECR 注册表现在可以按需承担 AWS IAM 角色，启用存储库和标签搜索，同时避免保存的授权令牌过期。
* OAuth 授权会话现在接受工作区所有者，允许在工作区中共享一个托管 OAuth 凭据。
* 线程查询客户端可以请求服务器发送的事件以逐步接收结果，同时保留光标分页。
* 工作区切换器现在除了工作区名称之外还接受工作区 ID，这样在仅知道工作区 ID 的情况下可以更轻松地找到工作区。
* 使用新的`/v2/threads/stats`端点来检索跟踪项目的线程和跟踪计数、延迟、令牌、成本和反馈统计信息。* 队列代理现在支持使用您配置的工作区 URL、服务端点和工作区凭据保存的 Databricks 模型配置。您可以通过 Databricks Model Serving 或 AI Gateway 路由进行连接。

**下载 Helm 图表：** [⟦T1998⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.23/langsmith-0.17.0-rc.23.tgz)

**2026-09-05**

## langsmith-0.16.16

**LangSmith 版本：** `0.16.50`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T2000⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.16/langsmith-0.16.16.tgz)

**2026-09-03**

## langsmith-0.17.0-rc.22

**LangSmith 版本：** `0.17.18rc1`

* 此版本打包了与 langsmith-0.17.0-rc.20 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.20](#langsmith-0-17-0-rc-20)发行说明。

**下载 Helm 图表：** [⟦T2002⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.22/langsmith-0.17.0-rc.22.tgz)

**2026-09-02**

## langsmith-0.17.0-rc.21

**LangSmith 版本：** `0.17.18rc1`

* 此版本打包了与 langsmith-0.17.0-rc.20 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.20](#langsmith-0-17-0-rc-20)发行说明。

**下载 Helm 图表：** [⟦T2004⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.21/langsmith-0.17.0-rc.21.tgz)

**2026-09-02**

## langsmith-0.17.0-rc.20

**LangSmith 版本：** `0.17.18rc1`* 隐藏运行树展开/折叠控制平面树。
* 创建了一个跟踪项目，现在等待该项目变得可用后再打开它，从而防止错误的创建错误和未找到页面。
* 在主机耗尽期间首先暂停最小的沙箱。
* 高级过去选定的过滤器值。
* 将代币和成本表值四舍五入为四位有效数字（已修复 LSO-3999）。
* 添加了批量导出监控的调查链接。
* 防止 BYOC 指标上的主机丰富。
* 当空间紧张时，保持问题标题操作可访问。
* 退回到未知的消息图标角色。
* 将 Playground 排除在 BYOC 延迟监控之外。
* 需要持续的最大副本数。
* 防止浏览器翻译 DOM 突变。
* 在 OpenAI 兼容模型配置上设置提供商名称，以填充 `ls_provider` 跟踪元数据，并通过 LLM 网关将自定义模型与提供商特定的定价进行匹配。
* 使用真正的 15m p95 进行 V2 运行延迟监控。
* 当成本策略按自定义标头拆分 API 密钥的支出限制时，允许用户查看按每个标头值细分 API 密钥支出的图表和表格。
* 按组织修改了目标过滤器。
* 关于自托管和 BYOC 故障的通知。* 隔离不定时批处理测试。
* 允许自托管 LangSmith 运营商配置许可证到期前多少天会出现带有 `LICENSE_EXPIRATION_WARNING_DAYS` 的警告横幅；默认保留 7 天。
* 问题现在有一个“克劳德代码修复”操作，可以打开本地编码代理，其中包含诊断、链接的跟踪以及已填写的获取它们的命令，并带有一个下拉菜单以切换到 Codex 或复制任何其他代理的提示。
* 防止仪表板行因重叠卡片而悬停。
* 解析嵌套Notion审计事件元数据。
* 通过 SDK 指标绘制 Smith-agents LLM 调用图。
* 禁用 LSM 回填。
* 在源更改时部署云功能。
* 具有不受支持的完成输出的验证示例现在报告架构验证错误，而不是因内部错误而失败。
* 使侧面导航悬停状态立即生效。
* 对齐 API 前缀平台路线。
* 添加了组织限制，这是一个新的组织范围、系统定义的角色，可以访问分配的工作区，同时组织级别的设置、计费和使用表面保持隐藏。
* 减少预览 PR 评论更新插入中 GitHub API 的使用。
* 将基岩Anthropic配置文件路由到运行时。* 消息视图上的门控转向迁移​​指南。
* 延迟内部 HPA 饱和警报。
* 保留用户添加的过滤器范围。
* 保留概念审计外部表。
* 保留有效的策略范围选择。
* 在分配之前解析了 Eppo 组织实体。
* 在截止日期取消后保留部分光标。
* 按推出状态进行门控线程回填。
* 当引擎将问题标记为重复时，问题标题现在显示原始问题的重复链接，而不是包含其他问题 ID 的历史记录。

**下载 Helm 图表：** [⟦T2008⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.20/langsmith-0.17.0-rc.20.tgz)

**2026-09-02**

## langsmith-0.16.15

**LangSmith 版本：** `0.16.48`

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T2010⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.15/langsmith-0.16.15.tgz)

**2026-09-01**

## langsmith-0.17.0-rc.19

**LangSmith版本：**`0.17.17rc1`

* 此版本打包了与 langsmith-0.17.0-rc.17 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.17](#langsmith-0-17-0-rc-17)发行说明。

**下载 Helm 图表：** [⟦T2012⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.19/langsmith-0.17.0-rc.19.tgz)

**2026-09-01**

## langsmith-0.17.0-rc.17

**LangSmith 版本：** `0.17.17rc1`* 禁用 Redis RDB 快照。
* 保留控制器运行时配置。
* 重新生成的提示快照针对 feature_gap 更改而过时。
* 修复了组织行席位门控后的身份验证引导程序。
* Azure AI Foundry 已添加为第一方 LLM 网关提供商。
* 源自LangChainPlus的开发平台应用程序。
* 合并后恢复了重新设计的通知编辑器。
* 使用 OR 对过滤器快捷方式值进行分组。
* 在 API 服务器上设置 EKS 身份验证的 AWS 区域。
* 显示支出限额货币。
* 提供LangGraph平面图像存储库。
* Context Hub 目录写入现在支持链接代理和技能的显式最新和提交选择器；省略最新的选择器；要固定链接，请将旧版 `{"commit_id":"<uuid>"}` 替换为 `{"selector":{"type":"COMMIT","commit_id":"<uuid>"}}`。
* 按大小缩放复选框半径。
* 保留用于产品切换的 v2 过滤器。
* 使用设计系统链接颜色作为共享面板 URL。
* 允许 LangSmith 预览 CORS 预检。
* 稳定的在线过滤器控制。
* 简化的使用配置标题。
* 对齐修改后的过滤器范围默认值。
* Ran FE 预览建立在有冲突的 PR 之上。
* 减少了图表 v2 阴影比较中的误报。
* 停止删除长问题验证原因。* 删除了重播能力门。
* 更新了空闲选项卡中的凭据。
* 添加了 NLB 目标。
* 迁移部署中的标准化沙箱 CORS 起源。
* 增加了滞后并固定了反馈值比较。
* 限制嘈杂租户的欧盟反馈流量。
* 增加了欧盟产品中的反馈摄取队列最大副本数。
* 增加了欧盟产品反馈突变 RPS 对产品水平的限制。
* 使用 LangSmith 密钥进行身份验证验证重播。
* 允许创建审核 Webhook 警报。

**下载 Helm 图表：** [⟦T2016⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.17/langsmith-0.17.0-rc.17.tgz)

**2026-08-31**

## langsmith-0.17.0-rc.16

**LangSmith 版本：** `0.17.14rc1`

* 此版本打包了与 langsmith-0.17.0-rc.13 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.13](#langsmith-0-17-0-rc-13)发行说明。

**下载 Helm 图表：** [⟦T2018⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.16/langsmith-0.17.0-rc.16.tgz)

**2026-08-28**

## langsmith-0.17.0-rc.15

**LangSmith 版本：** `0.17.14rc1`

* 此版本打包了与 langsmith-0.17.0-rc.13 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.13](#langsmith-0-17-0-rc-13)发行说明。

**下载 Helm 图表：** [⟦T2020⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.15/langsmith-0.17.0-rc.15.tgz)

**2026-08-28**

## langsmith-0.16.14

**LangSmith版本：** `0.16.47`

* 此版本打包了与 langsmith-0.16.13 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.16.13](#langsmith-0-16-13)发行说明。**下载 Helm 图表：** [⟦T2022⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.14/langsmith-0.16.14.tgz)

**2026-08-28**

## langsmith-0.17.0-rc.14

**LangSmith 版本：** `0.17.14rc1`

* 此版本打包了与 langsmith-0.17.0-rc.13 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.13](#langsmith-0-17-0-rc-13)发行说明。

**下载 Helm 图表：** [⟦T2024⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.14/langsmith-0.17.0-rc.14.tgz)

**2026-08-27**

## langsmith-0.16.13

**LangSmith 版本：** `0.16.47`

* 通过 ABAC 策略授予 `runs:read` 的用户能够在标签与策略匹配的项目中打开跟踪，而对于策略范围之外的项目，跟踪访问仍然被拒绝。
* 启用 Redis 集群安全模式时，运行规则和自动化避免了跨槽事务失败。

**下载 Helm 图表：** [⟦T2027⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.13/langsmith-0.16.13.tgz)

**2026-08-24**

## langsmith-0.16.12

**LangSmith 版本：** `0.16.46`

* 自托管队列附加访问配置文件，当部署启用内部 Kubernetes 目标时，其回调 URL 使用 Kubernetes 内部服务名称。

**下载 Helm 图表：** [⟦T2029⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.12/langsmith-0.16.12.tgz)

**2026-08-24**

## langsmith-0.17.0-rc.13

**LangSmith 版本：** `0.17.14rc1`* POST /v1/fleet/sandboxes 从快照创建一个沙箱并将其返回以供使用，允许外部 OIDC 上的无头客户端在不访问平台沙箱 API 的情况下配置沙箱；您可以选择带有 snapshot_id 或 name:tag 引用的启动映像，或者在工作区默认值中忽略这两者。
* 向兰斯特添加了 Homebase 面包屑。
* DELETE /v1/fleet/sandboxes/ 删除了一个沙箱，允许外部 OIDC 上的无头客户端清理沙箱，而无需访问平台沙箱 API；它是幂等的——删除已经消失的沙箱仍然返回 204——并且沙箱在后台被拆除，因此立即读取显示它处于删除状态而不是不存在。
* POST /v1/fleet/sandboxes//files 将文件从 multipart/form-data 主体写入沙箱，在现有列表和读取端点旁边完成 Fleet 文件 API，路径查询参数自行命名目的地，因此上传不再依赖于直接访问沙箱的数据平面 URL；文件被流式传输而不是缓冲，超过 100MB 的文件会被拒绝，返回值 413。* 当部署启用内部 Kubernetes 目标时，自托管队列可以附加其回调 URL 使用 Kubernetes 内部服务名称的访问配置文件。
* Tuned Evaluator 现在隐藏在 BYOC 工作区和自托管部署中，其中 LangChain 托管推理不可用。
* 车队使用图表现在显示支出、工具和模型数据，而不是显示为空白。
* 部署现在可以让通用代理直接在聊天中构建新代理，写入其名称、描述、工具、触发器和说明，而不是显示将设置交给新代理的“创建代理”按钮，需要在 Fleet API 服务器、Fleet 队列和平台后端上设置 FLEET_INLINE_AGENT_GENERATION 才能将其打开；默认情况下它是关闭的。
* 受控输入不再创建冗余的本地状态更新，从而防止在跟踪过滤器中输入时罕见的页面崩溃。
* 在创建或捕获快照时附加自由格式的描述，并附加到代理规则和代理配置，并在读取时存储和返回描述，允许代理对其沙箱映像和网络访问可以执行的操作有一个简单的语言摘要。**下载 Helm 图表：** [⟦T2031⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.13/langsmith-0.17.0-rc.13.tgz)

**2026-08-22**

## langsmith-0.17.0-rc.12

**LangSmith 版本：** `0.17.12rc1`

* 更新了沙箱的代理配置，使其不再需要沙箱运行；停止的沙箱存储新配置并在下次启动时应用它，而不是拒绝请求。
* GET /v1/fleet/users 通过电子邮件或姓名列出并搜索您工作区的成员，返回代理共享所占用的用户 ID；仅 API 队列客户端在共享代理之前不再需要来自其他地方的用户 ID。
* 将周期性循环移至 SAQ。
* LLM Gateway 现在通过本机统一的响应和聊天完成端点支持 xAI API 密钥和 Grok 模型，并具有跟踪和支出归因功能。
* LangSmith 聊天现在读取为它所做的事情的记录；它运行的每个工具都有一行命名操作及其作用，只需单击一下即可获得结果；当它接受一个计划时，就会出现一个计划，并且一个子代理会显示它正在执行的步骤；长结果折叠到可读高度，文件和差异呈现为文件和差异，并且面板可以调整大小或停靠到侧边栏。
* 修复了 BarChart 故事书侧边栏错误。* Gateway Credits 余额卡现在解释了由LangChain 托管的信用访问模型，并且 Gateway 主页快速入门指出运行请求会产生跟踪费用，但不会产生额外的 LangChain 费用。
* LLM Gateway 中的“模型回退”选项卡现在支持按工作区和回退触发器状态代码过滤路由配置，从而更轻松地查找适用于给定工作区或错误条件的路由。
* 沙箱现在通过只读、主机服务的文件系统安装 Context Hub 存储库，因此可以直接访问文件，而无需轮询异步来宾实现；存储库更新以原子方式出现，并通过内存支持的停止和启动恢复安装。
* LLM Gateway 后备策略现在可以通过原生提供者模型和保存的模型配置的有序链路由失败的提供者模型请求；配置哪些 HTTP 状态代码前进到下一个候选，而成功的请求直接继续到原始模型。* GET /v2/sandboxes/snapshots 现在使用 page_size 和不透明光标进行分页，返回项目和 next_cursor；限制和偏移参数以及快照和偏移响应字段仍然有效，但已弃用。
* 工作区 API 密钥的创建和删除现在由新的工作区：管理密钥权限控制，与工作区：管理分开；组织管理员可以授予自定义工作区角色管理 API 密钥的能力，而无需授予完整的工作区管理权限。
* 范围到线程的自动化规则现在显示项目的线程空闲时间，并提供在项目设置中更改它的链接。
* 默认网关支出和速率限制现在可以跟踪并为配置的 X-Gateway 请求标头的每个值强制实施单独的存储桶。
* 注释队列中的自由格式标题项现在支持可选的正则表达式验证器；与配置模式不匹配的审阅者评论被阻止保存，并出现内联错误，而不是默默地保留。* 自定义角色现在可以独立于反馈提交授予feedback-configs:create、feedback-configs:update 和feedback-configs:delete，因此角色的范围可以限定为提交反馈，而无法创建、编辑或删除反馈配置（标题）定义。
* 现在可以读取、具体化、克隆和编辑包含链接目录下旧文件的 Context Hub 存储库；读取使用了链接目录内容，下一次成功的编辑删除了冲突的遗留条目，而无需更改链接存储库。
* Webhook 测试通知现在显示目标的 HTTP 状态和原因短语，帮助您诊断 URL、可用性和身份验证失败。
* GET /v2/sandboxes/boxes 现在使用 page_size 和不透明光标进行分页，返回项目和 next_cursor；限制和偏移参数以及沙箱和偏移响应字段仍然有效，但已弃用。
* 网关支出限制表单可以配置自定义标头存储桶，成本策略表显示哪个标头分隔每个默认限制。* 创建和编辑的警报操作现在保留在粘性页脚中，因此您可以提交更改而无需滚动到表单底部。
* 注释队列现在支持数据格式设置，该设置可在审阅时隐藏运行输入和输出中选定的 JSON 路径 - 通过示例运行生成的复选框选择字段，或手动键入路径；仅适用于运行项目，不适用于线程。
* LLM Gateway 现在为每个组织转发 Claude Code Max OAuth 凭据，无需工作区 Anthropic API 密钥。
* 使用裸“gpt-5.6”模型 ID 运行，现在可以正确计算成本；定价规则以前仅匹配“gpt-5.6-sol”ID 变体。
* 允许代理生成器弹出窗口消失。
*“模型回退”选项卡现在允许您创建和管理提供者模型的自动回退链，选择有序的备份模型或保存的模型配置，选择触发回退的 HTTP 错误，以及复制现成的网关请求示例。
* 启用阴影 v1 -> v2 图表来比较数据。* GET /v1/fleet/users 现在适用于通过外部 OIDC 提供商进行身份验证的舰队部署，而不仅仅是 API 密钥调用者； OIDC 上的无头客户端可以解析同事的用户 ID 以进行代理共享。
* GET /v1/fleet/sandboxes//files 返回沙箱中某个路径下的文件，通过 glob 模式进行匹配，并使用 page_size 和不透明光标进行分页；分页取代了沙盒 glob 所应用的静默结果上限，因此可以完整读取大目录，而不是中途停止。
* GET /v1/fleet/sandboxes//files/content 返回沙箱中文件的原始字节；字节范围通过 Range 标头支持，HEAD 报告文件的大小而不传输它。
* 从阴影中排除第一个存储桶。
* GET /v1/fleet/sandbox-snapshots/ 返回一个沙箱快照，因此客户端可以查看快照的构建状态，而无需重新读取整个列表；路径参数接受快照 ID 或 Docker 风格的引用，其中裸名称意味着 name:latest。
* 工作区角色可以授予 API 密钥创建和删除权限，而无需授予完整的工作区管理权限；密钥管理人员可以将服务密钥范围限定到允许的工作空间并分配不受限制的角色。* LLM 网关模型后备策略现在可以在使用OpenAI聊天完成、OpenAI响应或Anthropic消息格式的提供商之间路由；统一和直接提供商端点的网关转换请求、非流式响应和流式响应。
* DELETE /v1/fleet/sandbox-snapshots/ 删除了沙箱快照，该快照与快照创建配对，以便在构建失败后重试删除然后重新创建；它是幂等的并返回 409，同时任何沙箱仍从快照启动，包括停止的沙箱。

**下载 Helm 图表：** [⟦T2033⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.12/langsmith-0.17.0-rc.12.tgz)

**2026-08-22**

## langsmith-0.16.11

**LangSmith 版本：** `0.16.45`

* 干净地删除代理并删除代理的文件，因为以前在代理已经从代理列表中消失后，删除操作可能会返回权限错误。
* 更新了 GET /v1/fleet/users 端点，以通过电子邮件或姓名列出和搜索工作区成员，返回代理共享所需的用户 ID；仅 API 队列客户端在共享代理之前不再需要来自其他地方的用户 ID。

**下载 Helm 图表：** [⟦T2035⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.11/langsmith-0.16.11.tgz)

**2026-08-21**

## langsmith-0.17.0-rc.11**LangSmith 版本：** `0.17.10rc1`

* 此版本打包了与 langsmith-0.17.0-rc.7 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.7](#langsmith-0-17-0-rc-7)发行说明。

**下载 Helm 图表：** [⟦T2037⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.11/langsmith-0.17.0-rc.11.tgz)

**2026-08-20**

## langsmith-0.16.10

* 此版本包含与 langsmith-0.16.9 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.16.9](#langsmith-0-16-9)发行说明。

**下载 Helm 图表：** [⟦T2038⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.10/langsmith-0.16.10.tgz)

**2026-08-20**

## langsmith-0.17.0-rc.10

* 此版本打包了与 langsmith-0.17.0-rc.7 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.7](#langsmith-0-17-0-rc-7)发行说明。

**下载 Helm 图表：** [⟦T2039⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.10/langsmith-0.17.0-rc.10.tgz)

**2026-08-19**

## langsmith-0.17.0-rc.9

* 此版本打包了与 langsmith-0.17.0-rc.7 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.7](#langsmith-0-17-0-rc-7)发行说明。

**下载 Helm 图表：** [⟦T2040⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.9/langsmith-0.17.0-rc.9.tgz)

**2026-08-19**

## langsmith-0.17.0-rc.8

* 此版本打包了与 langsmith-0.17.0-rc.7 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.7](#langsmith-0-17-0-rc-7)发行说明。

**下载 Helm 图表：** [⟦T2041⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.8/langsmith-0.17.0-rc.8.tgz)

**2026-08-19**

## langsmith-0.17.0-rc.7* 固定完整 UV 工作空间，用于 BYOC FE skew e2e。
* 自托管使用的模型别名。
* 引擎在支持的自托管部署中工作，无需 Eppo 部署配置，同时组织启用和现有权限仍然强制执行。
* LangSmith 聊天跟踪现在显示您配置的模型，而不是在使用自定义模型端点时将其错误标记为 GPT-3.5-Turbo。
* 引擎不再在自托管部署中发出自己的 LangSmith 跟踪，因此没有运行内容离开部署；云部署保持不变。
* 除了现有的平均值、最小值和最大值之外，自定义仪表板图表现在还可以按总和、P50、P90、P95 和 P99 汇总反馈分数。
* 在线评估器定义现在包括一个高级设置，用于打开或关闭评估器执行跟踪，并在禁用跟踪时继续运行反馈生成。
* 停止重试跟踪查询超时，限制为 5 次尝试。
* 接受以前的 Fernet 密钥，以便密钥可以轮换。* 现在，删除 LangGraph 部署会在一小时宽限期后删除其运行资源，并在一周后永久删除其数据库和元数据，从而留下一个从意外删除中恢复的窗口。
* 无论浏览器报告的内容类型如何，现在都可以上传 .csv 或 .jsonl 数据集； Windows 浏览器将 .csv 文件标记为 Excel 类型，这此前会导致有效上传失败，并且也接受 DATASET.CSV 等大写文件名。
* 附加到 Slack 消息的文件现在可在 /workspace/uploads 下用于沙箱支持的代理，匹配从 Fleet 上传的文件。
* LangSmith 公开注释队列项端点，用于通过公共 API 和 SDK 生成流程添加、列出、更新、删除、计数、定位和查看运行或线程队列项。
* 自托管舰队代理可以使用沙箱支持的计算机访问，而不需要云计费计划层。
* 实验比较网格中的元数据列（包括 `example.metadata.<key>`）现在呈现其值而不是保持为空。* 粒度使用页面现在显示一条通知，即在自托管部署中未跟踪长期跟踪使用情况，因此“仅长期”过滤器预计会显示零结果。
* API 密钥范围的 LLM Gateway 支出上限和速率限制策略现在可以添加自定义 X-Gateway-\* 标头条件，因此单个 API 密钥可以匹配每个标头值的不同限制，例如，经销商可以为每个下游客户设置单独的上限，而无需分发多个密钥。
* 清理代理上下文以减少初始令牌成本。
* 跟踪详细信息窗格再次使用与其部分标题相匹配的升高背景。
* LLM 网关支出上限和速率限制策略上的自定义 X-Gateway-\* 标头条件现在也适用于组织、工作区和用户范围的策略，而不仅仅是 API 密钥范围的策略，允许将单个主题的流量按标头值拆分为单独的上限，而不管策略范围如何。
* 在LangSmith设计系统中添加了可重复使用的ChartCard组件，标准化图表标题、移动、展开和溢出操作、响应式全角布局以及图表和图例间距。
* 使用三点差异进行 CI 路径门控。* 使 /langchain 模型目录配置驱动并使用 Kimi 模型。
* 停止匹配不相关 PR 的前端单元路径过滤器。
* 自托管 LangSmith 批量导出现在默认使用 zstandard (zstd) 压缩而不是 gzip 以提高性能。
* 当代理详细信息仍在加载时，导航到与选定代理的代理聊天不再崩溃；聊天显示加载状态，直到代理准备好，然后正常渲染。
* 禁用 ace 请求上的 keepalive。
* 在 Python 和 TypeScript SDK 中启用注释队列。
* 一旦引擎链接到新的匹配跟踪，引擎问题板上已解决的问题现在就会返回“打开”；此前，该跟踪已作为证据提交，但该问题一直处于关闭状态，因此反复出现的问题从未在董事会上重新出现。被驳回的问题仍然被驳回。
* 在使用 OAuth/SSO 进行身份验证的自托管安装中，远程 MCP 授权端点返回 400，因为 SSO 登录路由对其进行了隐藏； OAuth 客户端现在可以完成授权步骤并连接到远程 MCP 服务器。* 具有空白或仅空白名称的网关策略现在回退到显示策略 ID，而不是呈现空名称单元格，并且策略更新端点现在以与创建相同的方式拒绝空白名称。
* 解决了重复的 Z 导入错误。
* LangSmith 主页现在提供快速访问以复制当前组织和工作区 ID。
* 使用服务密钥而不是常规 API 密钥并命名快照。
* LLM Gateway 现在位于专用的顶级侧边栏部分，而不是在“设置”下，新的“主页”选项卡列出了您的自定义模型配置和网关的可立即运行的代码片段；旧设置网关链接自动重定向。
* 具有在线许可证密钥（信标访问）的自托管部署现在可以自动查看每月组织使用情况图表，而无需enable_monthly_usage_charts 组织配置，而离线部署现在则指向细粒度使用选项卡以获取本地记录的计费使用情况。
* 沙箱现在随 PATH 上的 `langsmith` CLI 一起提供，因此代理可以查询跟踪、运行和数据集，而无需先安装它。* 现在，当 Google 文档、表格、云端硬盘或幻灯片工具遇到 403 或 404 错误时，Fleet 会在聊天中内嵌于失败的工具调用上方并作为 Slack 中的消息显示警告，解释代理只能访问其通过连接的 Google 帐户自行创建的文件。
* 当路由没有特定于工作区的资源 ID 且引用特定资源的路由继续打开目标工作区主页时，切换工作区或组织会使您保持在同一页面上。
* 数据集或跟踪项目上的评估者列表现在显示评估者的当前名称，而不是附加时的名称；重命名后反馈键未发生变化。
* 下一个自托管版本预览和提交定位器。
* 数据集示例视图恢复了示例详细信息和选项卡导航之间的清晰间距。
* 连接卡现在出现在 LLM Gateway 主页上的 Gateway Credits 余额上方，并且生成的代码片段在基本 URL 之前列出了 API 密钥，以匹配常见约定。
* 注释队列项API使用project_id作为跟踪项目，请求体也接受session_id作为别名。* 沙盒支持的 Fleet 代理可以创建或修改可下载的 DOCX 文件，而无需在任务期间安装创作包；内置的技能指导文档创作和结构验证。
* 指向 /langchain/v1 的网关积分片段。
* 成对注释队列运行再次包含禁用 ClickHouse 查询支持时创建反馈所需的跟踪项目 ID。
* 舰队代理可以使用 slack_send_file 和 slack_send_file_to_user 将工作区文件发送到 Slack 通道、线程和直接消息。
* Gateway Credits 购买对话框现在会显示您购买时可获得的积分余额，并在单次购买按钮上方直接注明含费用总额；大金额不再将学分读数和总数推到对话框之外。
* 当 ClickHouse 使用优化的运行表时，负反馈键过滤器现在可以正确返回匹配跟踪。
* 注释队列项端点现在记录在 /api/v1/platform 下的服务路径中，因此生成的用于列出、添加、更新、计数、删除和放置队列项的 SDK 方法到达了 API，而不是返回 404。* 融合响应产生有损`stream_options.include_usage`。
* 在计划矩阵中添加了网关策略和网关积分行。
* 记录已完成的 langchain 提供商信用购买。
* 沙盒中的 `langsmith` CLI 已更新至 v0.2.44，其请求现已在为 `/api` 下的 API 提供服务的自托管部署上得到解决，其中 `trace messages` 等命令和项目问题命令之前失败。
* 当模型提供者拒绝 Playground 运行时，例如错误的 API 密钥或配额耗尽，Playground 现在会显示提供者自己的错误消息，而不是通用服务器错误，从而从错误本身澄清原因。
* 删除 LangGraph 部署仍在删除后保留窗口内的跟踪项目现在会安排该项目与部署一起删除，并在错误消息中进行解释，而不是要求您删除已删除的部署。
* 现在，每个人都可以使用新的代理创建体验，助手会显示“创建代理”按钮，新代理将运行自己的设置对话，而不是内联构建。* 分叉评估者将副本附加到分叉对话框中指定的项目或数据集；以前，可以创建不附加任何内容的副本，让原始评估器运行您刚刚编辑过的版本。
* LangGraph 部署的删除确认现在表明，在您确认后会运行底层数据库的清理，并且已删除的部署的名称将保持保留状态，直到清理完成。
* 当您在入职期间选择 Gateway Credits 时，复制到编码代理中的提示现在包含适合您的部署的正确网关 URL。
* 恢复了 #30448 中删除的重复数据删除/生命周期块。
* LLM Gateway Home 现在突出显示所选模型，并允许在聊天完成、消息和响应格式之间切换连接示例。
* 附加到消息的 PDF 和其他文档现在呈现在全角预览框架中，并带有标题控件，可以几乎全屏打开它们，而不是折叠到缩略图大小的框。
* 对于使用 6.2 之前的 Redis 版本的自托管部署，跟踪项目活动和排序保持最新。* 自托管部署中的引擎沙箱命令现在使用部署服务密钥通过 WebSocket 进行身份验证，从而防止成功创建沙箱后出现 401 失败。
* 运行过滤器现在支持跨路由查询后端一致的总、提示和完成令牌计数和成本。
* 当请求的跟踪项目在您的工作区中不存在时，`POST /api/v1/runs/stats` 现在返回 404，并报告其他客户端错误，例如早于支持的回溯窗口的 `start_time`，及其真实状态和消息，而不是通用的 500 内部服务器错误。
* LangGraph 采用并置 UI 和操作。
* 存储状态超过 API 通常的单一响应大小限制的对话现在已完全加载，最多 32 MiB，而不是失败；响应将对话标记为过大，并且对其更新仍然失败，直到其状态缩小。
* 沙箱接受一个新的流执行请求，为无法持有 WebSocket 的客户端返回 stdout 和 stderr 作为服务器发送的事件；传递命令 ID 重用正在运行的命令，并且单独的恢复请求继续中断的流，而不是再次运行该命令。* 对于无法管理组织的成员，LLM Gateway Home 上的成本控制和模型后备快捷方式现在为“查看成本控制”/“查看模型后备”，而不是“管理”/“配置”。
* 网关使用支出图表现在显示每个桶中排名前 12 的个人支出，将其余的滚动到“其他”系列中，其悬停工具提示会同时列出每个贡献者以及固定在其下方的桶总数。
* 为 langster-skills 使用了非冲突的发布分支名称。
*“网关使用”选项卡不再显示页内工作区下拉列表，因为该页面的范围已经限定到您当前的工作区；它的副标题现在直接命名该工作区。
* 在 OIDC OAuth 同意下隐藏工作区选择器。
* 修补程序页面（堆叠）。
* 配置评估器窗格的标题和模板导航再次在深色模式下绘制了与窗格本身相同的背景。
* 确认破坏性操作后，从运行详细信息操作菜单中删除了整个跟踪。
* 在跟踪项目中，重置视图现在会将线程/跟踪/运行切换器与显示的行同步移动；以前，当表已经返回到跟踪状态时，切换器可以保持在运行状态。* 自托管部署现在可以捕获丢失的跟踪项目上次运行时间戳，因此项目排序反映了最近的历史活动。
* 主页间距和表面着色现在与设计审查反馈相匹配，并且几个小副本修复了澄清的信用限额、提供商状态和组织级购买限额。
* 当项目配置自定义输出渲染器时，跟踪输出部分现在将其作为自定义选项与 Markdown、Plain、JSON 和 YAML 一起提供，而不是替换它们；自定义仍为默认设置，您的选择将被记住。
* 跳过新安装的回填发布列车检查。
* 当LLM网关将OpenAI聊天完成或响应请求转换为Claude模型时，设置prompt_cache_options（或已弃用的prompt_cache_retention）的请求现在启用Anthropic提示缓存，而不是忽略该字段；在聊天完成和响应格式之间进行转换时，应用了Anthropic的默认缓存生命周期，并保留了prompt_cache_key、prompt_cache_retention和prompt_cache_options。* 舰队代理现在可以正确地将沙箱创建和组织配置请求路由到自托管部署上的 Go 平台后端服务，其中 Go 和 Python 服务在不同的地址上运行，从而无需反向代理解决方法。
* 现在，从实验结果网格中更正评估者分数会立即更新单元格及其弹出窗口，而无需刷新页面。
* 提示列表不再在页面底部显示持久的 LangChain Hub 横幅。
* 使用live smith-前端设计系统。
* 引擎运行的 webhooks 和沙箱链接现在解析了 LANGSMITH_PUBLIC_API_ENDPOINT 的外部可访问 API 库，回退到 LANGCHAIN_PLATFORM_ENDPOINT，然后是 LANGCHAIN_ENDPOINT；其图表集仅 LANGSMITH_PUBLIC_API_ENDPOINT 正在构建相对 URL 的安装，这使得每个非影子引擎运行失败，因为运行 Webhook 作为环回地址被拒绝。
* llm-gateway：从网关进程初始化节拍器客户端。
* 数据集 JSON 模式描述现在可以安全地呈现在编辑器工具提示中。
* 除了自托管和非数据平面工作区之外，在所有情况下都在侧边栏中显示网关和积分小部件。* 数据集和运行附件现在可以在自托管部署中预览、打开或下载之前解析相对签名的下载 URL。
* 现在，从“数据集”或“主页”空状态创建数据集会打开新数据集，而不是短暂显示“未找到页面”屏幕。
* Playground 批处理和调用端点现在在响应之前将缓冲的运行树清理为 JSON 安全的有效负载，因此当运行图无法序列化时，在线评估不再因不透明 500 而失败。
* 列出或计数具有不受支持的 `filter` 表达式的示例，例如不可过滤的属性或值不是有效 JSON 的 `has(...)` 比较，现在返回 422，命名 `filter` 参数，而不是 500。
* 反馈修正现在可以将分数重置为其原始值，包括零。
* 当客户端请求机密身份验证方法时，与托管LangSmith MCP 服务器的新连接无法注册；在这种情况下，动态客户端注册现在发出一个公共客户端，而不是返回错误，因此从 Claude 和其他 MCP 客户端进行的连接再次正常工作。* 现在，当以用户跟踪代码发送时，通过 LLM 网关中的网关信用模型向 Moonshotai/kimi-k3 和 Moonshotai/kimi-k2.6 发出的请求会与价格图进行匹配。
* 自托管部署形式现在支持 Redis CPU 和内存请求和限制，并且配置的值将应用于 Kubernetes 操作员管理的 Redis 工作负载。
* 现在，当未配置凭证密钥时，Gemini Enterprise Agent Platform 上的 Claude 模型可以在 Playground 中成功加载，与 GCP Workload Identity 或 AWS IRSA 下的现有 Gemini 行为相匹配。
* 设置资源标签键或值描述为`null`，可通过PATCH API清除。
* 见解报告仅分析跟踪，因此报告过滤器中的“Is Trace”条件现已修复；将其设置为 false 之前会生成一份成功运行但从未发现任何见解的报告。
* 现在呈现消息上的大型 PDF、JSON 和 CSV 预览，而不是显示空框架，并且 PDF 和 JSON 预览在扩展控件旁边获得了在新选项卡中打开控件。* 沙箱支持的 Fleet 代理可以构建新的牌组、修改现有的牌组并回答有关 .pptx 文件内容的问题，而无需先安装演示工具；内置技能指导创作并在交付前验证文件。
* 当客服人员进行转弯时，聊天现在会显示实时经过时间计数，该计数会在几秒钟后出现，并在等待时间较长时拾取旋转状态标签，因此缓慢的转弯会被视为正在进行中而不是停止；一旦答案到来，流式推理的模型仍然会崩溃到它们思考的时间。
* 恢复暂停的沙箱现在会检查您组织的真实沙箱配额，包括计划特定的限制，而不是默认上限；真正超出配额的请求返回 429 并带有配额消息，而不是 502 Bad Gateway。
* 当标题或描述很长时，仪表板上的图表标题不再溢出或换行：描述现在被截断，悬停工具提示显示全文。展开图表操作还采用了标准的图标按钮悬停处理。* 当提交的值验证失败（例如无效的图像路径）时，“创建新部署”表单现在会显示清晰的每个字段消息，而不是原始后端错误负载。
* 在引擎打开之前，引擎选项卡在跟踪项目中再次可见，因此管理员可以启用它，成员可以请求访问权限，个人组织可以升级，所有这些都可以通过选项卡本身进行。
* 启用回拨使用情况报告后，在线自托管 LangSmith 安装现在会报告最终的沙箱正常运行时间和计费资源使用情况；离线和选择退出安装不会发送沙箱使用情况。
* 自托管 LangSmith 现在仅当部署许可证包含沙箱访问时才启用沙箱 API 和 UI 访问。
* 线程细节中的瀑布过滤器现在保持深度嵌套的匹配可见并保留过滤器控件，同时新摄取的痕迹仍然出现。
* 根据反馈更新了 FE 代理技能和 lint。
* 使用 `dataset_id` 创建或验证示例时，该示例不是格式良好的 UUID，现在会返回 422 命名该字段，而不是 500。* 添加提供商 API 密钥现在从提供商选择器开始，该选择器为您填写正确的密钥名称，并提供其他任何内容的自定义选项；在 LLM 网关中，您可以添加提供商所需的机密，而无需离开连接屏幕。
* 允许通过 FF 禁用特定仪表板。
* 重命名了轨迹图块并命名了其估计窗口。
* 沙箱支持的 Fleet 代理可以创建电子表格、修改现有工作簿以及回答有关 .xlsx 和 .xlsm 文件的问题，而无需先安装电子表格工具；内置技能指导安全使用 openpyxl，并在交付前验证每个工作簿。
* 通过 LLM 网关的 Bedrock 请求现在使用 Amazon Bedrock 价格图，因此可以正确计算其成本。
* 对过时问题的自动解决判决（仅记录）。
* 创建实验不再转换现有的同名跟踪项目；当存在冲突时，您可以重命名实验或选择新的项目名称。
* 当面板内容较宽（例如“常规”选项卡上的长模型 ID）时，手动 Insights 配置中的部分侧边栏不再折叠。* 现在默认情况下为采用自助服务计划的组织启用引擎，允许您在任何项目上打开“引擎”选项卡并开始分析跟踪，而无需管理员先将其打开；明确禁用引擎的组织仍然处于禁用状态，管理员仍然可以在“设置”→“引擎”下将其关闭。
* 访问策略端点现在将错误报告为 RFC 7807 问题详细信息；错误消息从 `error` 字段移至 `detail`，语义无效的请求正文返回 HTTP 422。
* LangSmith 现在在呈现评估提交链接时拒绝带有凭据的和非 GitHub 远程 URL。
* 当代理读取其模型无法接受的文件作为附件时，Fleet 现在会替换为简短的解释，而不是使请求失败。之前陷入困境的对话在下一条消息时恢复了。
* 澄清了用于创建新舰队代理的字段。
* 在实验比较视图中可以再次选择按元数据分组和元数据列。
* 更新了 ABAC 访问策略并通过公共 API 将策略与角色分离。* 提示页面现在支持按提示类型、提示标签和提交标签进行过滤，使您可以快速缩小列表范围，找到您要查找的提示。
* 当您在注释队列（包括成对队列）中查看运行时存储的附件现在会出现；以前，仅显示运行输入或输出中内联的媒体。
* 滚动浏览大型实验比较结果不再在每次延迟加载时重新获取示例的第一页，从而减少了冗余网络流量并减少了加载时间。
* 通过网关的统一端点发送的聊天模型运行与提供商/模型段现在匹配模型定价规则，产生准确的跟踪成本。
* 引擎 GitHub 设置现在链接到 LangSmith 云和自托管部署的设置说明，在连接失败时提供更清晰的指导。
* 解决了 TracingToolbarSlot 中的 PortalSlot 导入问题。
* PDF 附件图标现在与附件列表中的其他文件类型保持一致。
* 回滚从上传的源存档创建的部署现在会重新部署该修订版的存档，而不是最新的存档。
* 添加了环境变量页面。* 引擎支出控制现在解释说，新的运行会在每月限制处暂停，而已经进行的运行可能会完成并增加超出该限制的计费支出。
* LangSmith MCP 的 `fetch_runs` 工具现在可以包含调用参数，包括发送到 LLM 的工具和函数模式，以便更轻松地进行工具调用诊断。
* TooltipProvider 中的包装外壳。
* 自托管部署每 5 分钟而不是每 24 小时刷新一次许可证，因此权利更改在更改后不久就会生效；刷新失败不再重新启动服务；它继续使用最后一个经过验证的许可证，直到该许可证到期。调整旋钮现在为 LICENSE_REFRESH_INTERVAL_SECONDS（默认 300），取代了 LICENSE_REFRESH_INTERVAL_HOURS。
* 信用余额现在显示在连接卡上方，并且成本控制、模型回退和支出监控的快捷方式卡保持可见（锁定，并带有“升级计划”提示），而不是对于开发人员计划组织消失。
* 角色权限和访问策略更改现在可以可靠地使缓存的授权结果失效，包括在较新的更新后提交较旧的事务时。* 当评估者没有筛选器时，评估者支出表会使“所有运行”筛选器标志保持非活动状态。
* 附件和对象下载现在总是声明浏览器应如何处理响应；类型无法识别的文件或存储时没有类型的文件将作为下载提供，而不是在页面中呈现。
* 非编码代理板上的引擎扫描应用了配置的优先级芯片、用户指令和跟踪范围过滤器，而不是检查整个项目。

**下载 Helm 图表：** [⟦T2058⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.7/langsmith-0.17.0-rc.7.tgz)

**2026-08-19**

## langsmith-0.16.9

* 当启用 Redis 集群 TLS 时，GCP Redis IAM 集群发现现在使用 TLS，允许自托管部署将 IAM 身份验证与需要 TLS 的 Memorystore 集群结合起来。

**下载 Helm 图表：** [⟦T2059⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.9/langsmith-0.16.9.tgz)

**2026-08-18**

## langsmith-0.16.8* 自托管 v16 部署可以通过规范的组织 API 将 ABAC 访问策略与角色附加和分离。
* Microsoft Teams 回复频道工具现在默认请求批准，与其他 Teams 写入工具相匹配；已将该工具设置为自动运行的代理将保留其当前行为，并且您可以将其切换回“每个代理自动”。

**下载 Helm 图表：** [⟦T2060⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.8/langsmith-0.16.8.tgz)

**2026-08-16**

## langsmith-0.16.7

* LangSmith 使用 Microsoft Entra ID 身份验证进行独立 Redis 的工作人员已成功启动，并在事件循环启动后继续刷新凭据。

**下载 Helm 图表：** [⟦T2061⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.7/langsmith-0.16.7.tgz)

**2026-08-14**

## langsmith-0.16.6

* 此版本打包了与 langsmith-0.16.5 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.16.5](#langsmith-0-16-5)发行说明。

**下载 Helm 图表：** [⟦T2062⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.6/langsmith-0.16.6.tgz)

**2026-08-13**

## langsmith-0.16.5

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T2063⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.5/langsmith-0.16.5.tgz)

**2026-08-12**

## langsmith-0.16.4

* 此版本打包了与 langsmith-0.16.2 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.16.2](#langsmith-0-16-2)发行说明。

**下载 Helm 图表：** [⟦T2064⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.4/langsmith-0.16.4.tgz)

**2026-08-12**## langsmith-0.17.0-rc.6

* 此版本打包了与 langsmith-0.17.0-rc.1 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.1](#langsmith-0-17-0-rc-1)发行说明。

**下载 Helm 图表：** [⟦T2065⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.6/langsmith-0.17.0-rc.6.tgz)

**2026-08-11**

## langsmith-0.16.3

* 此版本打包了与 langsmith-0.16.2 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.16.2](#langsmith-0-16-2)发行说明。

**下载 Helm 图表：** [⟦T2066⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.3/langsmith-0.16.3.tgz)

**2026-08-11**

## langsmith-0.17.0-rc.5

* 此版本打包了与 langsmith-0.17.0-rc.1 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.1](#langsmith-0-17-0-rc-1)发行说明。

**下载 Helm 图表：** [⟦T2067⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.5/langsmith-0.17.0-rc.5.tgz)

**2026-08-11**

## langsmith-0.16.2

* 自托管舰队代理可以使用沙箱支持的计算机访问，无需云计费计划层。

**下载 Helm 图表：** [⟦T2068⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.2/langsmith-0.16.2.tgz)

**2026-08-07**

## langsmith-0.17.0-rc.4

* 此版本打包了与 langsmith-0.17.0-rc.1 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.1](#langsmith-0-17-0-rc-1)发行说明。

**下载 Helm 图表：** [⟦T2069⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.4/langsmith-0.17.0-rc.4.tgz)

**2026-08-07**

## langsmith-0.16.1

* 修复了沙箱支持的舰队代理上初始文件上传的问题。

**下载 Helm 图表：** [⟦T2070⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.1/langsmith-0.16.1.tgz)

**2026-08-05**

## langsmith-0.16.0LangSmith 自托管 v0.16 是我们为所有自托管部署推荐的版本。它为自托管带来了三大功能：**SmithDB**、**引擎**和**沙箱**，以及我们平台其余部分的广泛改进。

按照升级说明访问所有内容：[https://docs.langchain.com/langsmith/self-host-upgrades](https://docs.langchain.com/langsmith/self-host-upgrades)。

如果您想预订升级时间，请随时联系LangChain支持人员`support@langchain.dev`。

### 重大变更

* `agent-bootstrap` 脚本已完全弃用并删除。如果您使用 `agent-bootstrap` 部署 Fleet（以前称为 Agent Builder），请迁移到独立部署。有关更多信息，请参阅[Migrating LangSmith Deployments control plane Fleet to standalone Fleet](https://support.langchain.com/articles/8306585004-migrating-langsmith-deployments-control-plane-fleet-to-standalone-fleet)。
* 新的`backfillCheck`作业可防止在所需检查完成之前升级版本。如果您依赖其他服务中的基于 IAM 的身份验证等功能，则可能需要添加匹配的注释和标签。

### 基础设施变化* 多个图像被合并到`smith-backend`图像中。您不再需要镜像 `go-backend`、`playground` 和 `host-backend` 等图像。如果您之前覆盖了这些，请将它们从您的 `values.yaml` 中删除。
* `polly`、`fleet` 和 `insightsEngine` 等代理图像现在与核心可观测性图像相当。它们支持依赖项的 IAM 身份验证以及 FIPS 兼容性。
* 自托管映像附带 Cosign 签名和签名的 SBOM 证明，因此您可以立即验证来源并满足供应链要求。

### 新功能* **SmithDB** 已推出公开测试版。 LangChain 不支持也不建议您自行设置。通过 [SmithDB early access waitlist](https://www.langchain.com/smithdb-early-access-waitlist) 表达兴趣，团队将与您联系，帮助您在 SmithDB 上取得成功。
  * 专为LangSmith运行和跟踪数据构建的列式数据库，取代 ClickHouse 作为运行的查询引擎。
  * 更快地跟踪和运行大型项目的查询，以及此版本中扩展的自定义仪表板指标的后备存储。
  * 可以在禁用 ClickHouse 的情况下作为唯一的查询路径运行，或者在迁移期间与 ClickHouse 一起运行。运行、线程和统计数据由 `/v2/*` 端点提供。
* **自托管引擎** 在 AWS/GCP US 中可用。有关安装说明，请参阅[LangSmith Engine on self-hosted](/langsmith/engine-self-hosted)。您可能需要联系您的客户代表才能在您的许可证上启用此功能。
  * 代理工程的代理：引擎根据您的生产痕迹工作，找出重复出现的问题，诊断其根本原因，并推动修复。
  * 持续扫描启用的跟踪项目，识别故障和潜在的改进，并将它们转化为按严重程度排名的可操作问题。* 提出修复建议，在连接源代码的情况下打开 PR，创建评估器和真实示例以捕获回归，并自动监控问题是否再次出现。
  * 使用费按 [LangChain Compute Units (LCUs)](/langsmith/pricing-plans) 收费，并在组织和项目级别可选择每月支出限额。在自托管上，引擎不会发出 LangSmith 痕迹。
  * 将跟踪内容发送到 LangSmith Intelligence，这是 LangChain 管理的零数据保留服务。需要出口至 GCP 上的`beacon.langchain.com` 或 AWS 上的`beacon.aws.langchain.com`。气隙安装无法运行引擎。
* **自托管沙箱**可在 AWS 和 GCP 中使用。有关安装说明，请参阅[Enable sandboxes](/langsmith/enable-self-hosted-sandboxes)和[LangSmith Sandboxes](/langsmith/sandboxes)。您可能需要联系您的客户代表才能在您的许可证上启用此功能。
  * 隔离环境，代理可以安全地执行任意代码并与文件系统交互，而无需接触您的主要基础设施。
  * 从基于 Docker 映像、本地`Dockerfile`或捕获的运行沙箱构建的快照启动，并挂载 S3、GCS 和 Git 存储库，而无需向代理公开凭据。
  * 身份验证代理将凭据保留在运行时之外。
* **平台和工具*** **LangSmith MCP**：将任何支持 MCP 的客户端指向您的实例以读取跟踪、项目、数据集和提示。有关更多信息，请参阅[LangSmith Remote MCP](/langsmith/langsmith-remote-mcp)。远程 MCP OAuth 授权现在适用于使用 SSO 的自托管。
  * **LangSmith OAuth 令牌**：通过 `langsmith auth login` 基于浏览器的登录，发出短期访问令牌和刷新令牌，以及用于跨 CLI 和 SDK 共享端点、工作区和身份验证配置的配置文件。有关更多信息，请参阅[LangSmith CLI](/langsmith/langsmith-cli)。
    * **Terraform 提供程序**：以代码形式管理工作区、自定义角色、组织和工作区成员、评估者、运行规则和警报规则。有关更多信息，请参阅[Manage LangSmith with Terraform](/langsmith/manage-with-terraform)。
  * **部署**：从“设置”中重命名部署，在一个代理上使用相同的表达式创建多个 cron 计划，并查看本地时区的 cron 计划。
* **可观察性和评估**
  * **运行详细信息面板**：重新设计，直接在面板中提交反馈。
  * **线程视图**：显示实际的最后输出以及新的“最后错误”列。
  * **范围跟踪限制**：管理每个项目和每个用户的每月跟踪限制，并在“使用限制”页面上显示横幅和可见性。* **监控挂钩**：运行规则 Webhook 有效负载包括 `trace_url` 深层链接，队列工作人员发出 Prometheus 指标。
  * **OpenTelemetry**：来自 OTel 资源属性的自定义跟踪元数据以及在其父级之前到达的子级现在已正确缓冲和嵌套，而不是被删除。
  * **可重复使用的评估器**：LLM 法官评估器可以包含扩展统计数据。
  * **注释队列权限**：ABAC 支持。
  * **实验进度跟踪**：进度条显示运行和评估器执行进度。
  * **数据集分割**：显示为芯片，可从实验和比较表中进行编辑。
  * **批量实验导出**：新的 `all_experiments` 参数导出工作区中的每个实验（每个导出 250 个，可根据请求提出）。
  * **Context Hub Webhooks**：配置在每个代理或技能提交上触发的工作区范围的 HTTPS Webhook，具有 HMAC-SHA256 签名的有效负载、自定义请求标头和就地秘密轮换。有关更多信息，请参阅[Configure Context Hub commit webhooks](/langsmith/context-hub-webhooks)。* **模型支持**：Claude Sonnet 5、Claude Fable 5、Claude Opus 4.8、Gemini 3.6 Flash、Gemini 3.5 Flash Lite 和 Databricks 模型。新的 Anthropic 游乐场会话默认为 Claude Sonnet 5。模型配置支持 OAuth 客户端凭据。
* 许多错误修复和较小的改进。

### 管理员变更

* 组织管理员可以更新现有的 [service key's](/langsmith/administration-overview#service-keys) 角色，而无需轮换。
* 从组织设置中重命名您的 [organization](/langsmith/set-up-hierarchy#set-up-an-organization) 并管理 [SCIM tokens](/langsmith/user-management#set-up-scim-for-your-organization)。
* [Disable model providers](/langsmith/model-configurations#disable-a-provider-for-the-organization) 适用于整个组织。
* [Edit pending member invite roles](/langsmith/user-management#assign-a-role-to-a-user) 来自用户界面。
* 来自“组织”选项卡的[Restrict roles](/langsmith/rbac#restrict-roles)。
* 工作区批量邀请处理现有组织成员而不是返回 409，并尊重[disabled organization invites](/langsmith/jit-invite-sso)。
* 组织和工作区 ID 显示在主页上，[workspace switching](/langsmith/set-up-hierarchy#manage-and-navigate-workspaces) 保留您当前的页面。
* 每月的 [usage graph](/langsmith/view-usage#aggregate-usage-on-self-hosted) 在在线自托管部署上自动显示。

**下载 Helm 图表：** [⟦T2090⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0/langsmith-0.16.0.tgz)

**2026-08-04**

## langsmith-0.16.0-rc.29* 数据集和运行附件在自托管部署中预览、打开或下载之前解析了相对签名的下载 URL。
* 修复了LangSmith MCP 服务器的动态客户端注册，以便向请求机密身份验证方法的客户端发出公共客户端而不是错误。
* 启用回拨使用情况报告时，在线自托管安装会报告最终的沙箱正常运行时间和计费资源使用情况。离线安装和选择退出安装不会发送沙箱使用情况。
* 仅当部署许可证包含沙箱访问时，自托管LangSmith才启用沙箱 API 和 UI 访问。
* 在自托管部署表单中添加了 Redis CPU 和内存请求和限制，应用于 Kubernetes 操作员管理的 Redis 工作负载。

**下载 Helm 图表：** [⟦T2091⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.29/langsmith-0.16.0-rc.29.tgz)

**2026-08-04**

## langsmith-0.16.0-rc.28* 从实验结果网格中更正评估者分数会立即更新单元格及其弹出窗口，无需刷新页面。
* 引擎运行的 webhook 和沙箱链接从 `LANGSMITH_PUBLIC_API_ENDPOINT` 解析了外部可访问的 API 库，回退到 `LANGCHAIN_PLATFORM_ENDPOINT`，然后是 `LANGCHAIN_ENDPOINT`。仅设置 `LANGSMITH_PUBLIC_API_ENDPOINT` 的安装先前构建了相对 URL，这导致每个非影子引擎运行失败。
* 添加了一个流沙箱执行请求，为无法持有 WebSocket 的客户端返回 stdout 和 stderr 作为服务器发送的事件。传递命令 ID 重用正在运行的命令，单独的恢复请求将继续中断的流。
* 具有在线许可证密钥的自托管部署会自动显示每月组织使用情况图表，无需 `enable_monthly_usage_charts` 组织配置。离线部署现在指向“粒度使用”选项卡，以获取本地记录的计费使用情况。

**下载 Helm 图表：** [⟦T2097⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.28/langsmith-0.16.0-rc.28.tgz)

**2026-08-01**

## langsmith-0.16.0-rc.27* 配置评估器窗格标题和模板导航在深色模式下绘制了与窗格本身相同的背景。
* 自托管部署捕获了丢失的跟踪项目上次运行时间戳，因此项目排序反映了最近的历史活动。

**下载 Helm 图表：** [⟦T2098⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.27/langsmith-0.16.0-rc.27.tgz)

**2026-07-31**

## langsmith-0.16.0-rc.26

* 此版本打包了与 langsmith-0.16.0-rc.25 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.16.0-rc.25](#langsmith-0-16-0-rc-25)发行说明。

**下载 Helm 图表：** [⟦T2099⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.26/langsmith-0.16.0-rc.26.tgz)

**2026-07-31**

## langsmith-0.16.0-rc.25

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T2100⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.25/langsmith-0.16.0-rc.25.tgz)

**2026-07-31**

## langsmith-0.16.0-rc.24* 对于使用 6.2 之前的 Redis 版本的自托管部署，跟踪项目活动和排序保持最新。
* 数据集示例视图恢复了示例详细信息和选项卡导航之间的清晰间距。
* 评估者入门导航与周围窗格的背景相匹配。
* 评估者支出视图仅列出了所跟踪的网关路由提供商。
* 实验比较网格中的元数据列（包括`example.metadata.<key>`）呈现其值而不是保持为空。
* 无论浏览器报告的内容类型如何，上传`.csv`或`.jsonl`数据集都有效。 Windows 浏览器将 `.csv` 文件标记为 Excel 类型，此前这会导致有效上传失败。也接受大写文件名，例如 `DATASET.CSV`。

**下载 Helm 图表：** [⟦T2106⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.24/langsmith-0.16.0-rc.24.tgz)

**2026-07-31**

## langsmith-0.16.0-rc.23

* 将沙盒中的`langsmith` CLI 更新至 v0.2.44。它的请求现在在为 `/api` 下的 API 提供服务的自托管部署上解析，其中 `trace messages` 等命令和项目问题命令之前失败。
* 当 ClickHouse 使用优化的运行表时，负反馈键过滤器正确返回匹配跟踪。**下载 Helm 图表：** [⟦T2110⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.23/langsmith-0.16.0-rc.23.tgz)

**2026-07-29**

## langsmith-0.16.0-rc.22

* 粒度使用页面显示了一条通知，即在自托管部署中不会跟踪长期跟踪使用情况，因此仅长期过滤器预计将返回零结果。

**下载 Helm 图表：** [⟦T2111⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.22/langsmith-0.16.0-rc.22.tgz)

**2026-07-28**

## langsmith-0.17.0-rc.3

* 此版本打包了与 langsmith-0.17.0-rc.1 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.1](#langsmith-0-17-0-rc-1)发行说明。

**下载 Helm 图表：** [⟦T2112⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.3/langsmith-0.17.0-rc.3.tgz)

**2026-07-28**

## langsmith-0.16.0-rc.21

* 此版本打包了与 langsmith-0.16.0-rc.20 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.16.0-rc.20](#langsmith-0-16-0-rc-20)发行说明。

**下载 Helm 图表：** [⟦T2113⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.21/langsmith-0.16.0-rc.21.tgz)

**2026-07-28**

## langsmith-0.16.0-rc.20

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T2114⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.20/langsmith-0.16.0-rc.20.tgz)

**2026-07-27**

## langsmith-0.17.0-rc.2

* 此版本打包了与 langsmith-0.17.0-rc.1 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.17.0-rc.1](#langsmith-0-17-0-rc-1)发行说明。

**下载 Helm 图表：** [⟦T2115⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.2/langsmith-0.17.0-rc.2.tgz)

**2026-07-27**

## langsmith-0.17.0-rc.1* 引擎在支持的自托管部署中工作，无需 Eppo 部署配置，同时组织启用和现有权限仍然强制执行。

**下载 Helm 图表：** [⟦T2116⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.17.0-rc.1/langsmith-0.17.0-rc.1.tgz)

**2026-07-27**

## langsmith-0.16.0-rc.19

* 此版本打包了与 langsmith-0.16.0-rc.18 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.16.0-rc.18](#langsmith-0-16-0-rc-18)发行说明。

**下载 Helm 图表：** [⟦T2117⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.19/langsmith-0.16.0-rc.19.tgz)

**2026-07-27**

## langsmith-0.16.0-rc.18

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T2118⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.18/langsmith-0.16.0-rc.18.tgz)

**2026-07-27**

## langsmith-0.15.17

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T2119⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.17/langsmith-0.15.17.tgz)

**2026-07-26**

## langsmith-0.16.0-rc.17

* 此版本打包了与 langsmith-0.16.0-rc.16 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.16.0-rc.16](#langsmith-0-16-0-rc-16)发行说明。

**下载 Helm 图表：** [⟦T2120⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.17/langsmith-0.16.0-rc.17.tgz)

**2026-07-25**

## langsmith-0.16.0-rc.16* 使用队列成员身份 ID 对记录上次审核时间的线程注释队列项提供反馈，因此会保存运行和线程的审核进度。
* LLM Gateway 支出图表和表格将服务密钥的支出标记为“与任何用户无关”，而不是显示空白名称，并带有工具提示说明支出来自工作区范围或组织范围的密钥。
* 在控制平面升级期间，混合部署仍与旧侦听器兼容，从而防止新部署排队。
* LLM Gateway 监控支出仪表板上的支出份额列不再截断其标题文本。
* LLM Gateway 监控页面“支出”选项卡中的统计卡和表标题的每个单词均大写，与其他地方使用的标题样式相匹配。
* 在 LLM Gateway 监控日期范围选择器中选择特定的开始和结束日期会显示 UTC 格式的日期，并在按钮上附加“(UTC)”。相对范围（例如过去 7 天）不受影响。
* 全新部署可以容忍未迁移的计费配置。
* 自定义输出渲染器 URL 仅限于 HTTPS。
* 修复了单源部署中`/api/v1/info` 的路由。* 来自跟踪项目的批量添加运行首先在数据集选择器中列出该项目的默认数据集。

**下载 Helm 图表：** [⟦T2122⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.16/langsmith-0.16.0-rc.16.tgz)

**2026-07-24**

## langsmith-0.15.16

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T2123⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.16/langsmith-0.15.16.tgz)

**2026-07-24**

## langsmith-0.16.0-rc.15

* 无（内部引擎分类行为，位于 `ISSUES_AGENT_MAIN_AGENT_SEMANTIC` 标志后面）。

**下载 Helm 图表：** [⟦T2125⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.15/langsmith-0.16.0-rc.15.tgz)

**2026-07-21**

## langsmith-0.16.0-rc.14

* 修复了当第一个聚合存储桶不完整时仪表板工具提示时间范围不正确的问题。
* 通过将发送到评估器沙箱的运行负载修剪为仅评估器实际读取的内容，修复了在大型代理跟踪上失败的引擎问题检测评估器。

**下载 Helm 图表：** [⟦T2126⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.14/langsmith-0.16.0-rc.14.tgz)

**2026-07-16**

## langsmith-0.16.0-rc.13

* 此版本打包了与 langsmith-0.16.0-rc.12 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.16.0-rc.12](#langsmith-0-16-0-rc-12)发行说明。

**下载 Helm 图表：** [⟦T2127⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.13/langsmith-0.16.0-rc.13.tgz)

**2026-07-09**

## langsmith-0.16.0-rc.12

* 评估器分离确认对话框显示“分离”按钮而不是“删除”。* 包括向所有组织的代码评估人员提供的扩展统计信息。

* 添加了两个专用权限 `bulk-exports:read` 和 `bulk-exports:manage` 用于获取和创建/更新批量导出。

* 修复了当 GitHub 应用程序已通过同一组织中的另一个工作区安装时引擎“连接 GitHub”流程。

* 在 `smith-frontend` 中将 `@langchain/langgraph-sdk` 提升至 1.9.4。

* 在 `SMITH_ACE_SANDBOX_IMPLEMENTATION=v2` 后面添加了一个可选的 Smith-ACE v2 沙箱实现。

* 线程表在“最后输出”列中显示实际的最后输出，并在新的“最后错误”列中显示线程级错误。

* 在跟踪树视图中隐藏工具调用的 \$0.00 成本徽章。

* 用户现在可以在同一代理上使用相同的表达式创建多个 cron 计划。

* 代理生成器“查看代理跟踪”和“查看跟踪”链接始终在车队跟踪项目中打开。

* 添加了`gemini-3.1-flash-lite`的LangSmith型号定价条目。

* LLM 作为法官评估者现在可以选择包含扩展统计数据并映射来自 `run.*` 字段的提示变量。

* 默认沙箱 rootfs 镜像包含 Docker Compose 并自动启动 Docker 守护进程。

* 添加了`gemini-3.6-flash`的成本跟踪。* 网关支出上限策略现在可以配置为每周一次。

* 添加 Centralize 作为 MCP 市场集成。

*启用沙箱的代理在其系统提示符中看到配置的代理配置文件（主机、注入的标头密钥、网络规则、OAuth 提供程序），替换了旧的仅主机身份验证代理部分。

* 在 `SANDBOX_FEATURE_ENABLED` 关闭的区域隐藏了沙箱导航条目和 `/sandboxes` 页面。

* 自托管 DockerHub 镜像包含 Cosign 签名和签名的 SPDX SBOM 证明。

* 修复了线程 id 中的特殊字符导致 UI 无法查询这些线程的错误。

* 修复了打开大型跟踪时出现的“超出查询超时”错误。

* 自托管 OIDC 修复了 SSO 组同步在登录期间静默无操作的问题。

* 托管 Deep Agents 私有预览支持 MCP 服务器注册以及基于标头的身份验证。

* 从 `queue` 工作人员发出 Prometheus 指标。

* 澄清了应用文本过滤器时统计数据不可用的消息。

* 上下文存储库支持元数据更新和从集线器溢出菜单中删除。

* 舰队`/v1/fleet/agents/{agent_id}/connections`（列表/创建/删除）的键入响应和标准错误信封。* 沙箱快照现在可以导出沙箱内构建的 Docker 映像。

* 修复了 ACE 子进程处理，以便早期子进程退出返回请求失败，而不是导致服务崩溃。

* 修复了本机运行摄取有效负载中大整数的保留。

* 瀑布转弯视图现在采用全高度（如果可用）。

* 组织管理员现在可以禁用引擎，即使他们的计划自动启用它；他们的明确选择在用户界面和后端门中持续存在。

* 工作区管理员现在可以从评估者侧面板基于每个评估者规则覆盖工作区默认的每周支出上限；非管理员将已解决的上限视为只读文本。

* 修复了不正确的元数据方面建议，并改进了具有丰富运行元数据的项目的组统计延迟。

* 运行计数、错误、延迟和成本的警报规则现在支持 `<`、`<=`、`>` 和 `>=` 比较运算符（之前 UI 仅允许 `>=`）。

* 队列 `/v1/fleet/auth-agents/{agent_id}/connections` 端点已移至 `/v1/fleet/agents/{agent_id}/connections`，并具有键入响应、请求验证和标准队列错误包络。旧的 URL 返回 404。

* 修复了删除活动代理后舰队重定向的问题。* 从 LangSmith 数据集表中删除了类型列。

* 加密/编辑的“推理”内容块不再在跟踪消息视图中显示为空卡或乱码卡。有意义的扩展思维内容继续正常呈现。

* 对于沙盒支持的代理，需要 `thread_scoped_sandbox` 或 `agent_scoped_sandbox` 队列代理 API。

* 允许通过批量导出的新 `all_experiments` 参数导出工作区中的所有实验。每次导出仅限 250 个实验，可根据要求增加。

* 没有面向用户的更改 - 仅内部 OpenAPI 规范更新。

* Fleet 使用 langchain-fireworks 1.4.2 进行 Fireworks 模型调用。

* 这使得运行详细信息面板得以重新设计，具有更高的可读性和更强大的消息解析。

* Fleet/Agent Builder 包含 Gemini 3.5 Flash 作为可选内置型号。

* 计算机使用对符合资格的一般聊天用户有一个聊天内标注。

* 修复了 Blob 存储横幅在页面加载时错误闪烁的错误。

* 这启用了一种直接在运行详细信息面板中留下运行反馈的新方法。

* 添加了对 Claude Opus 4.8 的代币定价支持。

* Agent Builder 提供 Claude Opus 4.8 作为内置 Anthropic 模型。* 组织管理员现在可以通过服务密钥 API 更新现有 API 密钥的角色，而无需轮换密钥。

* 托管 Deep Agents MCP 服务器设置支持 `/v1/deepagents` API 命名空间下的 OAuth。

* 当模型配置保存并在 Playground 中重新加载时，为 Bedrock Nova 2（以及任何其他需要驼峰命名法 API 字段的提供者）输入的额外参数现在保留其原始密钥大小写。

* 自托管 OIDC 用户现在可以从 `name` / `given_name`+`family_name` id_token 声明中解析出显示名称。

* 修复了 LLM 网关数据保护错误，该错误在启用 PII 编辑时可能会损坏Anthropic 图像或文档。

* 隐藏沙箱文件资源管理器控件，同时允许显式沙箱摘要下载。

* 引擎支持可选的每月 LCU 支出限额（由财务、计划或组织管理员设置），一旦达到该限额，就会暂停新引擎的运行。

* 当启用沙箱时，代理构建器/队列中的聊天输入文件上传在`/tmp/uploads/`到达沙箱文件系统。

* 舰队默认值首先出现在符合条件的计划的模型选择器中。

* 修复了项目统计侧边栏跟踪计数标签和标题布局。* 运行规则 Webhook 有效负载现在包含每次运行的 `trace_url` 深层链接。

* 实验加载进度条显示实验表中完成和评估的运行次数。

* 沙箱允许非 root 用户使用基于密码的 SSH，同时仅保留 root SSH 登录密钥。

* 数据平面无访问屏幕上的工作区切换器仅列出当前组织工作区。

* 恢复了自 2026 年 3 月上旬以来一直未能触发的企业舰队代理的 cron 执行。

* 运行规则 Webhook 有效负载现在包含每次运行的 `trace_url` 深层链接。

* 修复了安全漏洞。有关详细信息，请参阅 CVE-2026-45736、CVE-2026-44664、CVE-2025-71176。

**下载 Helm 图表：** [⟦T2157⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.12/langsmith-0.16.0-rc.12.tgz)

**2026-07-09**

## langsmith-0.16.0-rc.11

* 评估器分离确认对话框显示“分离”按钮而不是“删除”。

* 包含的扩展统计数据可供所有组织的代码评估人员使用。

* 添加了两个专用权限，`bulk-exports:read` 和 `bulk-exports:manage`，用于获取和创建/更新批量导出。

* 修复了当 GitHub 应用程序已通过同一组织中的另一个工作区安装时引擎“连接 GitHub”流程。* 在 `smith-frontend` 中将 `@langchain/langgraph-sdk` 提升至 1.9.4。

* 在 `SMITH_ACE_SANDBOX_IMPLEMENTATION=v2` 后面添加了一个可选的 Smith-ACE v2 沙箱实现。

* 线程表现在在 *Last Output* 列中显示实际的最后输出，并在新的 *Last Error* 列中显示线程级错误。

* 在跟踪树视图中隐藏工具调用的 \$0.00 成本徽章。

* 用户现在可以在同一代理上使用相同的表达式创建多个 cron 计划。

* 代理生成器“查看代理跟踪”和“查看跟踪”链接始终在车队跟踪项目中打开。

* 添加了`gemini-3.1-flash-lite`的LangSmith型号定价条目。

* LLM 作为法官评估者现在可以选择包括来自 `run.*` 字段的扩展统计数据和地图提示变量。

* 默认沙箱 rootfs 映像现在包含 Docker Compose 并自动启动 Docker 守护进程。

* 添加了`gemini-3.6-flash`的成本跟踪。

* 网关支出上限策略现在可以配置为每周一次。

* 添加 Centralize 作为 MCP 市场集成。

* 支持沙箱的代理现在可以在系统提示符中看到配置的代理配置文件（主机、注入的标头密钥、网络规则、OAuth 提供程序），从而替换旧的仅限主机的身份验证代理部分。* 在 `SANDBOX_FEATURE_ENABLED` 关闭的区域隐藏沙盒导航条目和 `/sandboxes` 页面。

* 自托管 DockerHub 映像现在包含 Cosign 签名和签名的 SPDX SBOM 证明。

* 修复了线程 ID 中的特殊字符未编码，导致 UI 无法查询这些线程的错误。

* 修复了打开大型跟踪时出现的“超出查询超时”错误。

* 自托管 OIDC 修复了 SSO 组同步在登录期间静默无操作的问题。

* 托管 Deep Agents 私人预览现在支持使用基于标头的身份验证进行 MCP 服务器注册。

* 从 `queue` 工作人员发出 Prometheus 指标。

* 澄清了应用文本过滤器时统计数据不可用的消息。

* 上下文存储库现在支持元数据更新以及从 Hub 溢出菜单中删除。

* 舰队`/v1/fleet/agents/{agent_id}/connections`（列表/创建/删除）的键入响应和标准错误信封。

* 沙箱快照现在可以导出沙箱内构建的 Docker 映像。

* 修复了 ACE 子进程处理，以便早期子进程退出返回请求失败，而不是导致服务崩溃。

* 修复了本机运行摄取有效负载中大整数的保留。

* 瀑布转弯视图现在采用全高度（如果可用）。* 组织管理员现在可以禁用引擎，即使他们的计划自动启用它；他们的明确选择在用户界面和后端门中持续存在。

* 工作区管理员现在可以从评估者侧面板基于每个评估者规则覆盖工作区默认的每周支出上限；非管理员将已解决的上限视为只读文本。

* 修复了不正确的元数据方面建议，并改进了具有丰富运行元数据的项目的组统计延迟。

* 运行计数、错误、延迟和成本的警报规则现在支持 `<`、`<=`、`>` 和 `>=` 比较运算符（之前 UI 仅允许 `>=`）。

* 队列 `/v1/fleet/auth-agents/{agent_id}/connections` 端点已移至 `/v1/fleet/agents/{agent_id}/connections`，并具有键入响应、请求验证和标准队列错误包络。旧的 URL 返回 404。

* 修复了删除活动代理后舰队重定向的问题。

* 从 LangSmith 数据集表中删除了类型列。

* 加密/编辑的“推理”内容块不再在跟踪消息视图中显示为空卡或乱码卡。有意义的扩展思维内容继续正常呈现。

* 对于沙箱支持的代理，队列代理 API 现在需要 `thread_scoped_sandbox` 或 `agent_scoped_sandbox`。* 允许通过批量导出的新 `all_experiments` 参数导出工作区中的所有实验，每次导出仅限 250 个实验，可以根据要求增加。

* Fleet 使用 langchain-fireworks 1.4.2 进行 Fireworks 模型调用。

* 这使得运行详细信息面板得以重新设计，具有更高的可读性和更强大的消息解析。

* Fleet/Agent Builder 现在包含 Gemini 3.5 Flash 作为可选的内置模型。

* 计算机使用现在针对符合资格的一般聊天用户提供了聊天内标注。

* 修复了 Blob 存储横幅在页面加载时错误闪烁的错误。

* 启用了一种直接在运行详细信息面板中留下运行反馈的新方法。

* 添加了对 Claude Opus 4.8 的代币定价支持。

* Agent Builder 现在提供 Claude Opus 4.8 作为内置 Anthropic 模型。

* 组织管理员现在可以通过服务密钥 API 更新现有 API 密钥的角色，而无需轮换密钥。

* 托管 Deep Agents MCP 服务器设置现在支持 `/v1/deepagents` API 命名空间下的 OAuth。* 当模型配置保存并在 Playground 中重新加载时，为 Bedrock Nova 2（以及任何其他需要驼峰命名法 API 字段的提供者）输入的额外参数现在保留其原始密钥大小写。

* 自托管 OIDC 用户现在可以从 `name` / `given_name` + `family_name` id_token 声明中解析出显示名称。

* 修复了 `playground` 服务的 SSRF 策略，使其尊重 `SSRF_ALLOW_K8S_INTERNAL`。

* 修复了 LLM 网关数据保护错误，该错误在启用 PII 修订时可能会损坏Anthropic 图像或文档。

* 隐藏沙箱文件资源管理器控件，同时允许显式沙箱摘要下载。

* 引擎现在支持可选的每月 LCU 支出限额（由财务、计划或组织管理员设置），一旦达到该限额，就会暂停新引擎的运行。

* 当启用沙箱时，代理构建器/队列中的聊天输入文件上传现在在`/tmp/uploads/`到达沙箱文件系统。

* 舰队默认现在首先出现在符合条件的计划的模型选择器中。

* 修复了项目统计侧边栏跟踪计数标签和标题布局。

* 恢复了一直无法触发的企业舰队代理的 cron 执行。

* 运行规则 Webhook 有效负载现在包含每次运行的 `trace_url` 深层链接。* 实验加载进度条显示实验表中完成和评估的运行次数。

* 沙箱现在允许非 root 用户使用基于密码的 SSH，同时仅保留 root SSH 登录密钥。

* 修复了安全漏洞。有关详细信息，请参阅 CVE-2026-45736、CVE-2026-44664、CVE-2025-71176。

**下载 Helm 图表：** [⟦T2188⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.11/langsmith-0.16.0-rc.11.tgz)

**2026-07-09**

## langsmith-0.15.13

* 添加了对新模型集成的支持，以增强自托管环境中的 AI 部署。
* 通过简化的跟踪工具功能改进了 UI 体验，从而更好地洞察模型性能。
* 修复了多个影响用户体验和 UI 响应能力的错误，从而使操作更加流畅。
* 通过优化增强性能，以加快各种界面的加载速度。
* 实施了新的 API 功能，以支持开发人员的扩展功能和集成选项。
* 将安全改进与更新的身份验证和授权功能结合起来，以更好地保护自托管实例。

**下载 Helm 图表：** [⟦T2189⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.13/langsmith-0.15.13.tgz)

**2026-07-08**

## langsmith-0.16.0-rc.10* 评估器分离确认对话框显示“分离”按钮而不是“删除”。

* 包含的扩展统计数据可供所有组织的代码评估人员使用。

* 添加了两个专用权限 `bulk-exports:read` 和 `bulk-exports:manage` 用于获取和创建/更新批量导出。

* 修复了当 GitHub 应用程序已通过同一组织中的另一个工作区安装时引擎“连接 GitHub”流程。

* 在 `smith-frontend` 中将 `@langchain/langgraph-sdk` 提升至 1.9.4。

* 在 `SMITH_ACE_SANDBOX_IMPLEMENTATION=v2` 后面添加了一个可选的 Smith-ACE v2 沙箱实现。

* 线程表现在在 *Last Output* 列中显示实际的最后输出，并在新的 *Last Error* 列中显示线程级错误。

* 在跟踪树视图中隐藏工具调用的 \$0.00 成本徽章。

* 用户可以在同一代理上使用相同的表达式创建多个 cron 计划。

* 代理生成器“查看代理跟踪”和“查看跟踪”链接始终在车队跟踪项目中打开。

* 添加了`gemini-3.1-flash-lite`的LangSmith型号定价条目。

* LLM 作为法官评估者可以选择包括来自 `run.*` 字段的扩展统计数据和地图提示变量。

* 默认沙箱 rootfs 镜像包含 Docker Compose 并自动启动 Docker 守护进程。* 添加了 `gemini-3.6-flash` 的成本跟踪。

* 网关支出上限策略可以配置为每周一次。

* 添加 Centralize 作为 MCP 市场集成。

* 支持沙箱的代理现在可以在系统提示符中看到配置的代理配置文件（主机、注入的标头密钥、网络规则、OAuth 提供程序），从而替换旧的仅限主机的身份验证代理部分。

* 在 `SANDBOX_FEATURE_ENABLED` 关闭的区域隐藏了沙箱导航条目和 `/sandboxes` 页面。

* 自托管 DockerHub 镜像包含 Cosign 签名和签名的 SPDX SBOM 证明。

* 修复了线程ID中的特殊字符未编码，导致UI无法查询这些线程的错误。

* 修复了打开大型跟踪时出现的“超出查询超时”错误。

* 自托管 OIDC 修复了 SSO 组同步在登录期间静默无操作的问题。

* 托管 Deep Agents 私有预览支持 MCP 服务器注册以及基于标头的身份验证。

* 从 `queue` 工作人员发出 Prometheus 指标。

* 澄清了应用文本过滤器时统计数据不可用的消息。

* 上下文存储库支持元数据更新和从集线器溢出菜单中删除。* 为舰队`/v1/fleet/agents/{agent_id}/connections`（列表/创建/删除）添加了键入的响应和标准错误信封。

* 沙箱快照现在可以导出沙箱内构建的 Docker 映像。

* 修复了 ACE 子进程处理，以便早期子进程退出返回请求失败，而不是导致服务崩溃。

* 修复了本机运行摄取有效负载中大整数的保留。

* 瀑布转弯视图采用全高度（如果有）。

* 组织管理员可以禁用引擎，即使他们的计划自动启用它；他们的明确选择在用户界面和后端门中持续存在。

* 工作区管理员可以从评估者侧面板以每个评估者规则为基础覆盖工作区默认的每周支出上限；非管理员将已解决的上限视为只读文本。

* 修复了不正确的元数据方面建议，并改进了具有丰富运行元数据的项目的组统计延迟。

* 支持运行计数、错误、延迟和成本的警报规则 `<`、`<=`、`>` 和 `>=` 比较运算符（之前 UI 只允许`>=`）。

* 队列 `/v1/fleet/auth-agents/{agent_id}/connections` 端点已移至 `/v1/fleet/agents/{agent_id}/connections`，并具有键入响应、请求验证和标准队列错误包络。旧的 URL 返回 404。* 修复了删除活动代理后舰队重定向的问题。

* 从 LangSmith 数据集表中删除了类型列。

* 加密/编辑的“推理”内容块不再在跟踪消息视图中显示为空卡或乱码卡。有意义的扩展思维内容继续正常呈现。

* 对于沙盒支持的代理，需要 `thread_scoped_sandbox` 或 `agent_scoped_sandbox` 队列代理 API。

* 允许通过批量导出的新 `all_experiments` 参数导出工作区中的所有实验。每次导出仅限 250 个实验，可根据要求增加。

* Fleet 使用 langchain-fireworks 1.4.2 进行 Fireworks 模型调用。

* 这使得运行详细信息面板得以重新设计，具有更高的可读性和更强大的消息解析。

* Fleet/Agent Builder 包含 Gemini 3.5 Flash 作为可选内置型号。

* 计算机使用对符合资格的一般聊天用户有一个聊天内标注。

* 修复了 Blob 存储横幅在页面加载时错误闪烁的错误。

* 启用了一种直接在运行详细信息面板中留下运行反馈的新方法。

* 添加了对 Claude Opus 4.8 的代币定价支持。

* Agent Builder 提供 Claude Opus 4.8 作为内置 Anthropic 模型。* 组织管理员可以通过服务密钥 API 更新现有 API 密钥的角色，而无需轮换密钥。

* 托管 Deep Agents MCP 服务器设置支持 `/v1/deepagents` API 命名空间下的 OAuth。

* 当模型配置保存并在 Playground 中重新加载时，为 Bedrock Nova 2（以及任何其他需要驼峰式 API 字段的提供者）输入的额外参数保留了其原始密钥大小写。

* 自托管 OIDC 用户获得了从 `name` / `given_name`+`family_name` id_token 声明解析的显示名称。

* 修复了 `playground` 服务的 SSRF 策略，使其尊重 `SSRF_ALLOW_K8S_INTERNAL`。

* 修复了 LLM 网关数据保护错误，该错误在启用 PII 编辑时可能会损坏Anthropic 图像或文档。

* 隐藏沙箱文件资源管理器控件，同时允许显式沙箱摘要下载。

* 引擎支持可选的每月 LCU 支出限额（由财务、计划或组织管理员设置），一旦达到该限额，就会暂停新引擎的运行。

* 当启用沙箱时，代理构建器/队列中的聊天输入文件上传在`/tmp/uploads/`到达沙箱文件系统。

* 舰队默认值首先出现在符合条件的计划的模型选择器中。

* 修复了项目统计侧边栏跟踪计数标签和标题布局。* 运行规则 Webhook 有效负载包含每次运行的 `trace_url` 深层链接。

* 实验加载进度条显示实验表中完成和评估的运行次数。

* 沙箱允许非 root 用户使用基于密码的 SSH，同时仅保留 root SSH 登录密钥。

* 修复了安全漏洞。有关详细信息，请参阅 CVE-2026-45736、CVE-2026-44664、CVE-2025-71176。

**下载 Helm 图表：** [⟦T2220⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.10/langsmith-0.16.0-rc.10.tgz)

**2026-07-07**

## langsmith-0.16.0-rc.9

* 此版本打包了与 langsmith-0.16.0-rc.8 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.16.0-rc.8](#langsmith-0-16-0-rc-8)发行说明。

**下载 Helm 图表：** [⟦T2221⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.9/langsmith-0.16.0-rc.9.tgz)

**2026-07-02**

## langsmith-0.16.0-rc.8

* 评估器分离确认对话框显示“分离”按钮而不是“删除”。

* 包含的扩展统计数据可供所有组织的代码评估人员使用。

* 添加了两个专用权限 `bulk-exports:read` 和 `bulk-exports:manage` 用于获取和创建/更新批量导出。

* 修复了当 GitHub 应用程序已通过同一组织中的另一个工作区安装时引擎“连接 GitHub”流程。

* 在 `smith-frontend` 中将 `@langchain/langgraph-sdk` 提升至 1.9.4。

* 在 `SMITH_ACE_SANDBOX_IMPLEMENTATION=v2` 后面添加了一个可选的 Smith-ACE v2 沙箱实现。* 线程表现在在 *Last Output* 列中显示实际的最后输出，并在新的 *Last Error* 列中显示线程级错误。

* 在跟踪树视图中隐藏工具调用的 \$0.00 成本徽章。

* 用户现在可以在同一代理上使用相同的表达式创建多个 cron 计划。

* 代理生成器“查看代理跟踪”和“查看跟踪”链接始终在车队跟踪项目中打开。

* 添加了`gemini-3.1-flash-lite`的LangSmith型号定价条目。

* LLM 作为法官评估者现在可以选择包括来自 `run.*` 字段的扩展统计数据和地图提示变量。

* 默认沙箱 rootfs 映像现在包含 Docker Compose 并自动启动 Docker 守护进程。

* 添加了 `gemini-3.6-flash` 的成本跟踪。

* 网关支出上限策略现在可以配置为每周一次。

* 添加 Centralize 作为 MCP 市场集成。

* 支持沙箱的代理现在可以在系统提示符中看到配置的代理配置文件（主机、注入的标头密钥、网络规则、OAuth 提供程序），从而替换旧的仅限主机的身份验证代理部分。

* 在 `SANDBOX_FEATURE_ENABLED` 关闭的区域隐藏沙箱导航条目和 `/sandboxes` 页面。* 自托管 DockerHub 映像现在包含 Cosign 签名和签名的 SPDX SBOM 证明。

* 修复了线程 ID 中的特殊字符未编码，导致 UI 无法查询这些线程的错误。

* 修复了打开大型跟踪时出现的“超出查询超时”错误。

* 自托管 OIDC：修复了登录期间静默无操作的 SSO 组同步。

* 托管 Deep Agents 私人预览现在支持使用基于标头的身份验证进行 MCP 服务器注册。

* 从 `queue` 工作人员发出 Prometheus 指标。

* 澄清了应用文本过滤器时统计数据不可用的消息。

* 上下文存储库现在支持元数据更新以及从 Hub 溢出菜单中删除。

* 沙箱快照现在可以导出沙箱内构建的 Docker 映像。

* 修复了 ACE 子进程处理，以便早期子进程退出返回请求失败，而不是导致服务崩溃。

* 修复了本机运行摄取有效负载中大整数的保留。

* 瀑布转弯视图现在采用全高度（如果可用）。

* 组织管理员现在可以禁用引擎，即使他们的计划自动启用它；他们的明确选择在用户界面和后端门中持续存在。* 工作区管理员现在可以从评估者侧面板基于每个评估者规则覆盖工作区默认的每周支出上限；非管理员将已解决的上限视为只读文本。

* 修复了不正确的元数据方面建议，并改进了具有丰富运行元数据的项目的组统计延迟。

* 运行计数、错误、延迟和成本的警报规则现在支持 `<`、`<=`、`>` 和 `>=` 比较运算符（之前 UI 仅允许 `>=`）。

* 队列 `/v1/fleet/auth-agents/{agent_id}/connections` 端点已移至 `/v1/fleet/agents/{agent_id}/connections`，并具有键入响应、请求验证和标准队列错误包络。旧的 URL 返回 404。

* 修复了删除活动代理后舰队重定向的问题。

* 从 LangSmith 数据集表中删除了类型列。

* 加密/编辑的“推理”内容块不再在跟踪消息视图中显示为空卡或乱码卡。有意义的扩展思维内容继续正常呈现。

* 对于沙箱支持的代理，队列代理 API 现在需要 `thread_scoped_sandbox` 或 `agent_scoped_sandbox`。

* 允许通过批量导出的新 `all_experiments` 参数导出工作区中的所有实验。每次导出仅限 250 个实验，可根据要求增加。* 没有面向用户的更改 - 仅内部 OpenAPI 规范更新。

* Fleet 使用 langchain-fireworks 1.4.2 进行 Fireworks 模型调用。

* 这使得运行详细信息面板得以重新设计，具有更高的可读性和更强大的消息解析。

* Fleet/Agent Builder 现在包含 Gemini 3.5 Flash 作为可选的内置模型。

* 计算机使用现在针对符合资格的一般聊天用户提供了聊天内标注。

* 修复了 Blob 存储横幅在页面加载时错误闪烁的错误。

* 这启用了一种直接在运行详细信息面板中留下运行反馈的新方法。

* 添加了对 Claude Opus 4.8 的代币定价支持。

* Agent Builder 现在提供 Claude Opus 4.8 作为内置 Anthropic 模型。

* 组织管理员现在可以通过服务密钥 API 更新现有 API 密钥的角色，而无需轮换密钥。

* 托管 Deep Agents MCP 服务器设置现在支持 `/v1/deepagents` API 命名空间下的 OAuth。

* 当模型配置保存并在 Playground 中重新加载时，为 Bedrock Nova 2（以及任何其他需要驼峰命名法 API 字段的提供者）输入的额外参数现在保留其原始密钥大小写。* 自托管 OIDC 用户现在可以从 `name` / `given_name`+`family_name` id_token 声明中解析出显示名称。

* 修复了 `playground` 服务的 SSRF 策略，使其尊重 `SSRF_ALLOW_K8S_INTERNAL`。

* 修复了 LLM 网关数据保护错误，该错误在启用 PII 修订时可能会损坏Anthropic 图像或文档。

* 隐藏沙箱文件资源管理器控件，同时允许显式沙箱摘要下载。

* 引擎现在支持可选的每月 LCU 支出限额（由财务、计划或组织管理员设置），一旦达到该限额，就会暂停新引擎的运行。

* 当启用沙箱时，代理构建器/队列中的聊天输入文件上传现在在`/tmp/uploads/`到达沙箱文件系统。

* 舰队默认现在首先出现在符合条件的计划的模型选择器中。

* 修复了项目统计侧边栏跟踪计数标签和标题布局。

* 数据平面无访问屏幕上的工作区切换器仅列出当前组织工作区。

* 恢复了企业舰队代理的 cron 执行，这些代理自 2026 年 3 月上旬以来一直默默地未能启动。

* 运行规则 Webhook 有效负载现在包含每次运行的 `trace_url` 深层链接。* 实验加载进度条显示实验表中完成和评估的运行次数。

* 沙箱现在允许非 root 用户使用基于密码的 SSH，同时仅保留 root SSH 登录密钥。

* 修复了安全漏洞。有关详细信息，请参阅 CVE-2026-45736、CVE-2026-44664、CVE-2025-71176。

**下载 Helm 图表：** [⟦T2251⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.8/langsmith-0.16.0-rc.8.tgz)

**2026-07-01**

## langsmith-0.16.0-rc.7

* 修补了依赖项。

* 确认 CI 绿色：祈祷：。

* 评估器分离确认对话框显示“分离”按钮而不是“删除”。

* 包含的扩展统计数据可供所有组织的代码评估人员使用。

* 添加了两个专用权限 `bulk-exports:read` 和 `bulk-exports:manage` 用于获取和创建/更新批量导出。

* 修复了当 GitHub 应用程序已通过同一组织中的另一个工作区安装时引擎“连接 GitHub”流程。

* 将 `smith-frontend` 中的 `@langchain/langgraph-sdk` 提升至 1.9.4。

* 在 `SMITH_ACE_SANDBOX_IMPLEMENTATION=v2` 后面添加了一个可选的 Smith-ACE v2 沙箱实现。

* 线程表在“最后输出”列中显示实际的最后输出，并在新的“最后错误”列中显示线程级错误。

* 在跟踪树视图中隐藏工具调用的 \$0.00 成本徽章。* 用户现在可以在同一代理上使用相同的表达式创建多个 cron 计划。

* 代理生成器“查看代理跟踪”和“查看跟踪”链接始终在车队跟踪项目中打开。

* 添加了`gemini-3.1-flash-lite`的LangSmith型号定价条目。

* LLM 作为法官评估者现在可以选择包括来自 `run.*` 字段的扩展统计数据和地图提示变量。

* 默认沙箱 rootfs 镜像包含 Docker Compose 并自动启动 Docker 守护进程。

* 添加了 `gemini-3.6-flash` 的成本跟踪。

* 网关支出上限策略现在可以配置为每周一次。

* 添加 Centralize 作为 MCP 市场集成。

* 支持沙箱的代理现在可以在系统提示符中看到配置的代理配置文件（主机、注入的标头密钥、网络规则、OAuth 提供程序），从而替换旧的仅限主机的身份验证代理部分。

* 在 `SANDBOX_FEATURE_ENABLED` 关闭的区域隐藏沙盒导航条目和 `/sandboxes` 页面。

* 自托管 DockerHub 镜像包含 Cosign 签名和签名的 SPDX SBOM 证明。

* 修复了线程 ID 中未编码特殊字符，导致 UI 无法查询这些线程的错误。

* 修复了打开大型跟踪时出现的“超出查询超时”错误。* 自托管 OIDC：修复了登录期间静默无操作的 SSO 组同步。

* 托管 Deep Agents 私有预览支持 MCP 服务器注册以及基于标头的身份验证。

* 从 `queue` 工作人员发出 Prometheus 指标。

* 澄清了应用文本过滤器时统计数据不可用的消息。

* 上下文存储库现在支持元数据更新以及从 Hub 溢出菜单中删除。

* 舰队`/v1/fleet/agents/{agent_id}/connections`（列表/创建/删除）的键入响应和标准错误包络。

* 沙箱快照现在可以导出沙箱内构建的 Docker 映像。

* 修复了 ACE 子进程处理，以便早期子进程退出返回请求失败，而不是导致服务崩溃。

* 修复了本机运行摄取有效负载中大整数的保留。

* 瀑布转弯视图采用全高度（如果有）。

* 组织管理员现在可以禁用引擎，即使他们的计划自动启用它；他们的明确选择在用户界面和后端门中持续存在。

* 工作区管理员现在可以从评估者侧面板基于每个评估者规则覆盖工作区默认的每周支出上限；非管理员将已解决的上限视为只读文本。* 修复了不正确的元数据方面建议，并改进了具有丰富运行元数据的项目的组统计延迟。

* 运行计数、错误、延迟和成本的警报规则现在支持 `<`、`<=`、`>` 和 `>=` 比较运算符（之前 UI 仅允许 `>=`）。

* 对于沙盒支持的代理，需要 `thread_scoped_sandbox` 或 `agent_scoped_sandbox` 队列代理 API。

* 允许通过批量导出的新`all_experiments`参数导出工作区中的所有实验；每次导出仅限 250 个实验，可根据要求增加。

* Fleet 使用 `langchain-fireworks 1.4.2` 进行 Fireworks 模型调用。

* 重新设计了运行详细信息面板，提高了可读性和更强大的消息解析。

* Fleet/Agent Builder 包含 Gemini 3.5 Flash 作为可选内置型号。

* 计算机使用对符合资格的一般聊天用户有一个聊天内标注。

* 修复了 Blob 存储横幅在页面加载时错误闪烁的错误。

* 启用了一种直接在运行详细信息面板中留下运行反馈的新方法。

* 添加了对 Claude Opus 4.8 的代币定价支持。

* Agent Builder 提供了 Claude Opus 4.8 作为内置 Anthropic 模型。* 组织管理员现在可以通过服务密钥 API 更新现有 API 密钥的角色，而无需轮换密钥。

* 托管 Deep Agents MCP 服务器设置支持 `/v1/deepagents` API 命名空间下的 OAuth。

* 当模型配置保存并在 Playground 中重新加载时，为 Bedrock Nova 2 和其他需要驼峰式 API 字段的提供者输入的额外参数保留了其原始的大写字母大小写。

* 自托管 OIDC 用户收到从 `name` / `given_name`+`family_name` id_token 声明解析的显示名称。

* 修复了 `playground` 服务的 SSRF 政策，以尊重 `SSRF_ALLOW_K8S_INTERNAL`。

* 修复了 LLM 网关数据保护错误，该错误在启用 PII 修订时可能会损坏Anthropic 图像或文档。

* 隐藏沙箱文件资源管理器控件，同时允许显式沙箱摘要下载。

* 引擎支持可选的每月 LCU 支出限额（由财务、计划或组织管理员设置），一旦达到该限额，就会暂停新引擎的运行。

* 当启用沙箱时，代理构建器/队列中的聊天输入文件上传在`/tmp/uploads/`到达沙箱文件系统。

* 舰队默认值首先出现在符合条件的计划的模型选择器中。

* 修复了项目统计侧边栏跟踪计数标签和标题布局。* 数据平面无访问屏幕上的工作区切换器仅列出当前组织工作区。

* 恢复了企业舰队代理的 cron 执行，这些代理自 2026 年 3 月上旬以来一直默默地未能启动。

* 运行规则 Webhook 有效负载包含每次运行的 `trace_url` 深层链接。

* 实验加载进度条显示实验表中完成和评估的运行次数。

* 沙箱允许非 root 用户使用基于密码的 SSH，同时仅保留 root SSH 登录密钥。

* 修复了安全漏洞。有关详细信息，请参阅 CVE-2026-45736、CVE-2026-44664、CVE-2025-71176。

**下载 Helm 图表：** [⟦T2281⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.7/langsmith-0.16.0-rc.7.tgz)

**2026-06-26**

## langsmith-0.16.0-rc.6

* 评估器分离确认对话框显示“分离”按钮而不是“删除”。

*“包括扩展统计信息”可供所有组织的代码评估人员使用。

* 添加了两个专用权限，`bulk-exports:read` 和 `bulk-exports:manage`，用于获取和创建/更新批量导出。

* 修复了当 GitHub 应用程序已通过同一组织中的另一个工作区安装时引擎“连接 GitHub”流程。

* 在 `SMITH_ACE_SANDBOX_IMPLEMENTATION=v2` 后面添加了一个可选的 Smith-ACE v2 沙箱实现。* 线程表现在在 *Last Output* 列中显示实际的最后输出，并在新的 *Last Error* 列中显示线程级错误。

* 在跟踪树视图中隐藏工具调用的 \$0.00 成本徽章。

* 用户现在可以在同一代理上使用相同的表达式创建多个 cron 计划。

* Agent Builder 的“查看代理跟踪”和“查看跟踪”链接始终在车队跟踪项目中打开。

* 添加了`gemini-3.1-flash-lite`的LangSmith型号定价条目。

* LLM 作为法官评估者现在可以选择“包括扩展统计数据”并从 `run.*` 字段映射提示变量。

* 默认沙箱 rootfs 映像现在包含 Docker Compose 并自动启动 Docker 守护进程。

* 添加了`gemini-3.6-flash`的成本跟踪。

* 网关支出上限策略现在可以配置为每周一次。

* 添加 Centralize 作为 MCP 市场集成。

* 支持沙箱的代理现在可以在系统提示符中看到配置的代理配置文件（主机、注入的标头密钥、网络规则、OAuth 提供程序），从而替换旧的仅限主机的身份验证代理部分。

* 在 `SANDBOX_FEATURE_ENABLED` 关闭的区域隐藏了沙箱导航条目和 `/sandboxes` 页面。* 自托管 DockerHub 映像现在包含 Cosign 签名和签名的 SPDX SBOM 证明。

* 修复了线程ID中的特殊字符未编码，导致UI无法查询这些线程的错误。

* 修复了打开大型跟踪时出现的“超出查询超时”错误。

* 自托管 OIDC：修复了登录期间静默无操作的 SSO 组同步。

* 托管 Deep Agents 私人预览现在支持使用基于标头的身份验证进行 MCP 服务器注册。

* 从 `queue` 工作人员发出 Prometheus 指标。

* 澄清了应用文本过滤器时统计数据不可用的消息。

* 为舰队`/v1/fleet/agents/{agent_id}/connections`（列表/创建/删除）添加了键入的响应和标准错误信封。

* 沙箱快照现在可以导出沙箱内构建的 Docker 映像。

* 修复了 ACE 子进程处理，以便早期子进程退出返回请求失败，而不是导致服务崩溃。

* 修复了本机运行摄取有效负载中大整数的保留。

* 瀑布转弯视图现在采用全高度（如果可用）。

* 组织管理员现在可以禁用引擎，即使他们的计划自动启用它；他们的明确选择在用户界面和后端门中持续存在。* 工作区管理员现在可以从评估者侧面板基于每个评估者规则覆盖工作区默认的每周支出上限；非管理员将已解决的上限视为只读文本。

* 修复了不正确的元数据方面建议，并改进了具有丰富运行元数据的项目的组统计延迟。

* 运行计数、错误、延迟和成本的警报规则现在支持 `<`、`<=`、`>` 和 `>=` 比较运算符（之前 UI 仅允许 `>=`）。

* 对于沙盒支持的代理，队列代理 API 现在需要 `thread_scoped_sandbox` 或 `agent_scoped_sandbox`。

* 允许通过批量导出的新 `all_experiments` 参数导出工作区中的所有实验（每次导出仅限 250 个实验，可以根据请求增加选项）。

* 重新设计了运行详细信息面板，提高了可读性和更强大的消息解析。

* Fleet/Agent Builder 现在包含 Gemini 3.5 Flash 作为可选的内置模型。

* 计算机使用现在针对符合资格的一般聊天用户提供了聊天内标注。

* 修复了 Blob 存储横幅在页面加载时错误闪烁的错误。

* 添加了一种直接在运行详细信息面板中留下运行反馈的方法。* 添加了对 Claude Opus 4.8 的代币定价支持。

* Agent Builder 现在提供 Claude Opus 4.8 作为内置 Anthropic 模型。

* 组织管理员现在可以通过服务密钥 API 更新现有 API 密钥的角色，而无需轮换密钥。

* 托管 Deep Agents MCP 服务器设置现在支持 `/v1/deepagents` API 命名空间下的 OAuth。

* 当模型配置保存并在 Playground 中重新加载时，为 Bedrock Nova 2（以及任何其他需要驼峰式 API 字段的提供者）输入的额外参数现在保留了其原始密钥大小写。

* 自托管 OIDC 用户现在可以从 `name` / `given_name` + `family_name` id_token 声明中解析出显示名称。

* 修复了 `playground` 服务的 SSRF 策略，使其尊重 `SSRF_ALLOW_K8S_INTERNAL`。

* 修复了 LLM 网关数据保护错误，该错误在启用 PII 修订时可能会损坏Anthropic 图像或文档。

* 隐藏沙箱文件资源管理器控件，同时允许显式沙箱摘要下载。

* 引擎现在支持可选的每月 LCU 支出限额（由财务、计划或组织管理员设置），一旦达到该限额，就会暂停新引擎的运行。

* 当启用沙箱时，代理构建器/队列中的聊天输入文件上传现在在`/tmp/uploads/`到达沙箱文件系统。* 舰队默认现在首先出现在符合条件的计划的模型选择器中。

* 修复了项目统计侧边栏跟踪计数标签和标题布局。

* 运行规则 Webhook 有效负载现在包含每次运行的 `trace_url` 深层链接。

* 实验加载进度条显示实验表中完成和评估的运行次数。

* 沙箱现在允许非 root 用户使用基于密码的 SSH，同时仅保留 root SSH 登录密钥。

* 修复了安全漏洞。有关详细信息，请参阅 CVE-2026-45736、CVE-2026-44664、CVE-2025-71176。

**下载 Helm 图表：** [⟦T2308⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.6/langsmith-0.16.0-rc.6.tgz)

**2026-06-24**

## langsmith-0.15.12

* 修补了依赖项。

**下载 Helm 图表：** [⟦T2309⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.12/langsmith-0.15.12.tgz)

**2026-06-24**

## langsmith-0.16.0-rc.5

* 此版本打包了与 langsmith-0.16.0-rc.4 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.16.0-rc.4](#langsmith-0-16-0-rc-4)发行说明。

**下载 Helm 图表：** [⟦T2310⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.5/langsmith-0.16.0-rc.5.tgz)

**2026-06-18**

## langsmith-0.16.0-rc.4

* 评估器分离确认对话框显示“分离”按钮而不是“删除”。

*“包括扩展统计信息”可供所有组织的代码评估人员使用。* 添加了两个专用权限 `bulk-exports:read` 和 `bulk-exports:manage` 用于获取和创建/更新批量导出。

* 修复了当 GitHub 应用程序已通过同一组织中的另一个工作区安装时引擎“连接 GitHub”流程。

* 在 `smith-frontend` 中将 `@langchain/langgraph-sdk` 提升至 1.9.4。

* 在 `SMITH_ACE_SANDBOX_IMPLEMENTATION=v2` 后面添加了一个可选的 Smith-ACE v2 沙箱实现。

* 线程表现在在 *Last Output* 列中显示实际的最后输出，并在新的 *Last Error* 列中显示线程级错误。

* 在跟踪树视图中隐藏工具调用的 \$0.00 成本徽章。

* 用户现在可以在同一代理上使用相同的表达式创建多个 cron 计划。

* Agent Builder 的“查看代理跟踪”和“查看跟踪”链接始终在车队跟踪项目中打开。

* 添加了`gemini-3.1-flash-lite`的LangSmith型号定价条目。

* LLM 作为法官评估者现在可以选择“包括扩展统计数据”并从 `run.*` 字段映射提示变量。

* 默认沙箱 rootfs 映像现在包含 Docker Compose 并自动启动 Docker 守护进程。

* 添加了`gemini-3.6-flash`的成本跟踪。

* 网关支出上限策略现在可以配置为每周一次。

* 添加 Centralize 作为 MCP 市场集成。* 支持沙箱的代理现在可以在系统提示符中看到配置的代理配置文件（主机、注入的标头密钥、网络规则、OAuth 提供程序），从而替换旧的仅限主机的身份验证代理部分。

* 在 `SANDBOX_FEATURE_ENABLED` 关闭的区域隐藏沙盒导航条目和 `/sandboxes` 页面。

* 自托管 DockerHub 映像现在包含 Cosign 签名和签名的 SPDX SBOM 证明。

* 修复了线程ID中的特殊字符未编码，导致UI无法查询这些线程的错误。

* 修复了打开大型跟踪时出现的“超出查询超时”错误。

* 自托管 OIDC：修复了登录期间静默无操作的 SSO 组同步。

* 托管 Deep Agents 私人预览现在支持使用基于标头的身份验证进行 MCP 服务器注册。

* 从 `queue` 工作人员发出 Prometheus 指标。

* 澄清了应用文本过滤器时统计数据不可用的消息。

* 上下文存储库现在支持元数据更新以及从 Hub 溢出菜单中删除。

* 添加了对 Claude Opus 4.8 的代币定价支持。

* Agent Builder 现在提供 Claude Opus 4.8 作为内置 Anthropic 模型。

* 组织管理员现在可以通过服务密钥 API 更新现有 API 密钥的角色，而无需轮换密钥。* 托管 Deep Agents MCP 服务器设置现在支持 `/v1/deepagents` API 命名空间下的 OAuth。

* 当模型配置保存并在 Playground 中重新加载时，为 Bedrock Nova 2（以及任何其他需要驼峰命名法 API 字段的提供者）输入的额外参数现在保留其原始密钥大小写。

* 自托管 OIDC 用户现在可以从 `name` / `given_name`+`family_name` id_token 声明中解析出显示名称。

* 修复了 `playground` 服务的 SSRF 策略，使其尊重 `SSRF_ALLOW_K8S_INTERNAL`。

* 修复了 LLM 网关数据保护错误，该错误在启用 PII 编辑时可能会损坏Anthropic 图像或文档。

* 隐藏沙箱文件资源管理器控件，同时允许显式沙箱摘要下载。

* 引擎现在支持可选的每月 LCU 支出限额（由财务、计划或组织管理员设置），一旦达到该限额，就会暂停新引擎的运行。

* 当启用沙箱时，代理构建器/队列中的聊天输入文件上传现在在`/tmp/uploads/`到达沙箱文件系统。

* 舰队默认现在首先出现在符合条件的计划的模型选择器中。

* 修复了项目统计侧边栏跟踪计数标签和标题布局。* 数据平面无访问屏幕上的工作区切换器仅列出当前组织工作区。

* 恢复了企业舰队代理的 cron 执行，这些代理自 2026 年 3 月上旬以来一直默默地未能启动。

* 运行规则 Webhook 有效负载现在包含每次运行的 `trace_url` 深层链接。

* 实验加载进度条显示实验表中完成和评估的运行次数。

* 沙箱现在允许非 root 用户使用基于密码的 SSH，同时仅保留 root SSH 登录密钥。

* 修复了安全漏洞。有关详细信息，请参阅 CVE-2026-45736、CVE-2026-44664、CVE-2025-71176。

**下载 Helm 图表：** [⟦T2330⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.4/langsmith-0.16.0-rc.4.tgz)

**2026-06-18**

## langsmith-0.15.11* 改进了追踪UI，提升用户体验。
* 修复了影响游乐场性能的错误。
* 在自托管基础设施中添加了对 mTLS 的支持。
* 添加了 Redis 集群兼容性，以实现更好的可扩展性。
* 实施 PostgreSQL IAM 支持以增强数据库安全性。
* 增强的流性能以减少加载时间。
* 添加了新的 API 端点以扩展开发人员的能力。
* 改进了 Agent Builder 界面，使用更加直观。
* 更新了身份验证功能以提高自托管部署的安全性。

**下载 Helm 图表：** [⟦T2331⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.11/langsmith-0.15.11.tgz)

**2026-06-15**

## langsmith-0.16.0-rc.3

* 评估器分离确认对话框显示“分离”按钮而不是“删除”。

* 包含的扩展统计数据可供所有组织的代码评估人员使用。

* 添加了两个专用权限 `bulk-exports:read` 和 `bulk-exports:manage` 用于获取和创建/更新批量导出。

* 修复了当 GitHub 应用程序已通过同一组织中的另一个工作区安装时引擎“连接 GitHub”流程。

* 在 `smith-frontend` 中将 `@langchain/langgraph-sdk` 提升至 1.9.4。

* 在 `SMITH_ACE_SANDBOX_IMPLEMENTATION=v2` 后面添加了一个可选的 Smith-ACE v2 沙箱实现。* 线程表现在在 *Last Output* 列中显示实际的最后输出，并在新的 *Last Error* 列中显示线程级错误。

* 在跟踪树视图中隐藏工具调用的 \$0.00 成本徽章。

* 用户现在可以在同一代理上使用相同的表达式创建多个 cron 计划。

* Agent Builder“查看代理跟踪”和“查看跟踪”链接现在始终在车队跟踪项目中打开。

* 添加了`gemini-3.1-flash-lite`的LangSmith型号定价条目。

* LLM 作为法官评估者现在可以选择包括来自 `run.*` 字段的扩展统计数据和地图提示变量。

* 默认沙箱 rootfs 映像现在包含 Docker Compose 并自动启动 Docker 守护进程。

* 添加了 `gemini-3.6-flash` 的成本跟踪。

* 网关支出上限策略现在可以配置为每周一次。

* 添加 Centralize 作为 MCP 市场集成。

* 支持沙箱的代理现在可以在其系统提示符中看到配置的代理配置文件（主机、注入的标头密钥、网络规则、OAuth 提供程序），替换旧的仅主机身份验证代理部分。

* 在 `SANDBOX_FEATURE_ENABLED` 关闭的区域隐藏沙箱导航条目和 `/sandboxes` 页面。* 自托管 DockerHub 映像现在包含 Cosign 签名和签名的 SPDX SBOM 证明。

* 修复了线程 ID 中的特殊字符未编码，导致 UI 无法查询这些线程的错误。

* 修复了打开大型跟踪时出现的“超出查询超时”错误。

* 自托管 OIDC：修复了登录期间静默无操作的 SSO 组同步。

* 托管 Deep Agents 私人预览现在支持使用基于标头的身份验证进行 MCP 服务器注册。

* 从 `queue` 工作人员发出 Prometheus 指标。

* 澄清了应用文本过滤器时统计数据不可用的消息。

* 上下文存储库现在支持元数据更新以及从 Hub 溢出菜单中删除。

* 队列 `/v1/fleet/agents/{agent_id}/connections`（列出/创建/删除）端点的键入响应和标准错误包络。

* 沙箱快照现在可以导出沙箱内构建的 Docker 映像。

* 修复了 ACE 子进程处理，以便早期子进程退出返回请求失败，而不是导致服务崩溃。

* 修复了本机运行摄取有效负载中大整数的保留。

* 瀑布转弯视图现在采用全高度（如果有）。* 组织管理员现在可以禁用引擎，即使他们的计划自动启用它；他们的明确选择在用户界面和后端门中持续存在。

* 工作区管理员可以从评估者侧面板按每个评估者规则覆盖工作区默认的每周支出上限，而非管理员则将已解决的上限视为只读文本。

* 修复了不正确的元数据方面建议，并改进了具有丰富运行元数据的项目的组统计延迟。

* 运行计数、错误、延迟和成本的警报规则现在支持 `<`、`<=`、`>` 和 `>=` 比较运算符（之前 UI 仅允许 `>=`）。

* 队列 `/v1/fleet/auth-agents/{agent_id}/connections` 端点已移至`/v1/fleet/agents/{agent_id}/connections`，并具有键入响应、请求验证和标准队列错误信封；旧的 URL 返回 404。

* 修复了删除活动代理后舰队重定向的问题。

* 从 LangSmith 数据集表中删除了类型列。

* 加密/编辑的“推理”内容块不再在跟踪消息视图中显示为空卡或乱码卡；有意义的扩展思维内容继续正常呈现。

* 对于沙箱支持的代理，队列代理 API 现在需要 `thread_scoped_sandbox` 或 `agent_scoped_sandbox`。* 允许通过批量导出的新 `all_experiments` 参数导出工作区中的所有实验，每次导出仅限 250 个实验，并可根据要求增加。

* Fleet 使用 langchain-fireworks 1.4.2 进行 Fireworks 模型调用。

* 这使得运行详细信息面板得以重新设计，具有更高的可读性和更强大的消息解析。

* Fleet/Agent Builder 现在包含 Gemini 3.5 Flash 作为可选的内置模型。

* 计算机使用现在针对符合资格的一般聊天用户提供了聊天内标注。

* 修复了 Blob 存储横幅在页面加载时错误闪烁的错误。

* 这启用了一种直接在运行详细信息面板中留下运行反馈的新方法。

* 添加了对 Claude Opus 4.8 的代币定价支持。

* Agent Builder 现在提供 Claude Opus 4.8 作为内置 Anthropic 模型。

* 组织管理员现在可以通过服务密钥 API 更新现有 API 密钥的角色，而无需轮换密钥。

* 托管 Deep Agents MCP 服务器设置现在支持 `/v1/deepagents` API 命名空间下的 OAuth。* 当模型配置保存并在 Playground 中重新加载时，为 Bedrock Nova 2（以及任何其他需要驼峰命名法 API 字段的提供者）输入的额外参数现在保留其原始密钥大小写。

* 自托管 OIDC 用户现在可以从 `name` / `given_name`+`family_name` id_token 声明中解析出显示名称。

* 修复了`playground`服务的SSRF策略，使其尊重`SSRF_ALLOW_K8S_INTERNAL`。

* 修复了 LLM 网关数据保护错误，该错误在启用 PII 编辑时可能会损坏Anthropic 图像或文档。

* 隐藏沙箱文件资源管理器控件，同时允许显式沙箱摘要下载。

* 引擎现在支持可选的每月 LCU 支出限额（由财务、计划或组织管理员设置），一旦达到该限额，就会暂停新引擎的运行。

* 当启用沙箱时，代理构建器/队列中的聊天输入文件上传现在在`/tmp/uploads/`到达沙箱文件系统。

* 舰队默认现在首先出现在符合条件的计划的模型选择器中。

* 修复了项目统计侧边栏跟踪计数标签和标题布局。

* 数据平面无访问屏幕上的工作区切换器仅列出当前组织工作区。* 恢复了企业舰队代理的 cron 执行，这些代理自 2026 年 3 月上旬以来一直默默地未能启动。

* 运行规则 Webhook 有效负载现在包含每次运行的 `trace_url` 深层链接。

* 实验加载进度条现在显示实验表中完成和评估的运行次数。

* 沙箱现在允许非 root 用户使用基于密码的 SSH，同时仅保留 root SSH 登录密钥。

* 修复了安全漏洞。有关详细信息，请参阅 CVE-2026-45736、CVE-2026-44664、CVE-2025-71176。

**下载 Helm 图表：** [⟦T2362⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.3/langsmith-0.16.0-rc.3.tgz)

**2026-06-11**

## langsmith-0.16.0-rc.2

* 有关 0.16.0 候选版本中更改的完整列表，请参阅下面的 [langsmith-0.16.0-rc.1](#langsmith-0-16-0-rc-1) 发行说明。

**下载 Helm 图表：** [⟦T2363⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.2/langsmith-0.16.0-rc.2.tgz)

**2026-06-11**

## langsmith-0.15.10

* 修补了依赖项。

* 修复了安全漏洞。有关详细信息，请参阅 CVE-2026-25087、CVE-2026-45134、CVE-2026-9256。

**下载 Helm 图表：** [⟦T2364⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.10/langsmith-0.15.10.tgz)

**2026-06-09**

## langsmith-0.16.0-rc.1

* 评估器分离确认对话框显示“分离”按钮而不是“删除”。

* 包含的扩展统计数据可供所有组织的代码评估人员使用。* 添加了两个专用权限 `bulk-exports:read` 和 `bulk-exports:manage` 用于获取和创建/更新批量导出。

* 修复了当 GitHub 应用程序已通过同一组织中的另一个工作区安装时引擎“连接 GitHub”流程。

* 在 `smith-frontend` 中将 `@langchain/langgraph-sdk` 提升至 1.9.4。

* 在 `SMITH_ACE_SANDBOX_IMPLEMENTATION=v2` 后面添加了一个可选的 Smith-ACE v2 沙箱实现。

* 线程表现在在 *Last Output* 列中显示实际的最后输出，并在新的 *Last Error* 列中显示线程级错误。

* 在跟踪树视图中隐藏工具调用的 \$0.00 成本徽章。

* 现在可以使用相同的表达式多次创建同一代理上的类似 cron 计划。

* 代理生成器“查看代理跟踪”和“查看跟踪”链接始终在车队跟踪项目中打开。

* 添加了`gemini-3.1-flash-lite`的LangSmith型号定价条目。

* LLM 作为法官评估者现在可以选择包含来自 `run.*` 字段的扩展统计数据和地图提示变量。

* 默认沙箱 rootfs 映像现在包含 Docker Compose 并自动启动 Docker 守护进程。

* 添加了 `gemini-3.6-flash` 的成本跟踪。

* 网关支出上限策略现在可以配置为每周一次。* 添加 Centralize 作为 MCP 市场集成。

* 支持沙箱的代理现在可以在系统提示符中看到配置的代理配置文件（主机、注入的标头密钥、网络规则、OAuth 提供程序），从而替换旧的仅限主机的身份验证代理部分。

* 在 `SANDBOX_FEATURE_ENABLED` 关闭的区域隐藏了沙箱导航条目和 `/sandboxes` 页面。

* 自托管 DockerHub 映像现在包含 Cosign 签名和签名的 SPDX SBOM 证明。

* 修复了线程 ID 中的特殊字符未编码，导致 UI 无法查询这些线程的错误。

* 修复了打开大型跟踪时出现的“超出查询超时”错误。

* 自托管 OIDC：修复了 SSO 组在登录期间静默同步、无操作的问题。

* 托管 Deep Agents 私人预览现在支持使用基于标头的身份验证进行 MCP 服务器注册。

* 从 `queue` 工作人员发出 Prometheus 指标。

* 澄清了应用文本过滤器时出现的“统计数据不可用”消息。

* 上下文存储库现在支持元数据更新以及从 Hub 溢出菜单中删除。

* 舰队`/v1/fleet/agents/{agent_id}/connections`（列表/创建/删除）的键入响应和标准错误信封。

* 沙箱快照现在可以导出沙箱内构建的 Docker 映像。* 修复了 ACE 子进程处理，以便早期子进程退出返回请求失败，而不是导致服务崩溃。

* 修复了本机运行摄取有效负载中大整数的保留。

* 瀑布转弯视图现在采用全高度（如果可用）。

* 组织管理员现在可以禁用引擎，即使他们的计划自动启用它；他们的明确选择在用户界面和后端门中持续存在。

* 工作区管理员现在可以从评估者侧面板基于每个评估者规则覆盖工作区默认的每周支出上限；非管理员将已解决的上限视为只读文本。

* 修复了不正确的元数据方面建议，并改进了具有丰富运行元数据的项目的组统计延迟。

* 运行计数、错误、延迟和成本的警报规则现在支持 `<`、`<=`、`>` 和 `>=` 比较运算符（之前 UI 仅允许 `>=`）。

* 队列 `/v1/fleet/auth-agents/{agent_id}/connections` 端点已移至 `/v1/fleet/agents/{agent_id}/connections`，并具有键入响应、请求验证和标准队列错误信封。旧的 URL 返回 404。

* 修复了删除活动代理后舰队重定向的问题。

* 从 LangSmith 数据集表中删除了类型列。* 加密/编辑的“推理”内容块不再在跟踪消息视图中显示为空卡或乱码卡。有意义的扩展思维内容继续正常呈现。

* 对于沙箱支持的代理，队列代理 API 现在需要 `thread_scoped_sandbox` 或 `agent_scoped_sandbox`。

* 允许通过批量导出的新 `all_experiments` 参数导出工作区中的所有实验。每次导出仅限 250 个实验，可根据要求增加。

* Fleet 使用 langchain-fireworks 1.4.2 进行 Fireworks 模型调用。

* 这使得运行详细信息面板得以重新设计，具有更高的可读性和更强大的消息解析。

* Fleet/Agent Builder 现在包含 Gemini 3.5 Flash 作为可选的内置模型。

* 计算机使用现在针对符合资格的一般聊天用户提供了聊天内标注。

* 修复了 Blob 存储横幅在页面加载时错误闪烁的错误。

* 这启用了一种直接在运行详细信息面板中留下运行反馈的新方法。

* 添加了对 Claude Opus 4.8 的代币定价支持。

* Agent Builder 现在提供 Claude Opus 4.8 作为内置 Anthropic 模型。

* 组织管理员现在可以通过服务密钥 API 更新现有 API 密钥的角色，而无需轮换密钥。* 托管 Deep Agents MCP 服务器设置现在支持 `/v1/deepagents` API 命名空间下的 OAuth。

* 当模型配置保存并在 Playground 中重新加载时，为 Bedrock Nova 2（以及任何其他需要驼峰命名法 API 字段的提供者）输入的额外参数现在保留其原始密钥大小写。

* 自托管 OIDC 用户现在可以从 `name` / `given_name`+`family_name` id_token 声明中解析出显示名称。

* 修复了 `playground` 服务的 SSRF 策略，使其尊重 `SSRF_ALLOW_K8S_INTERNAL`。

* 修复了 LLM 网关数据保护错误，该错误在启用 PII 编辑时可能会损坏Anthropic 图像或文档。

* 隐藏沙箱文件资源管理器控件，同时允许显式沙箱摘要下载。

* 引擎现在支持可选的每月 LCU 支出限额（由财务、计划或组织管理员设置），一旦达到该限额，就会暂停新引擎的运行。

* 当启用沙箱时，代理构建器/队列中的聊天输入文件上传现在在`/tmp/uploads/`到达沙箱文件系统。

* 舰队默认现在首先出现在符合条件的计划的模型选择器中。

* 修复了项目统计侧边栏跟踪计数标签和标题布局。

* 运行规则 Webhook 有效负载现在包含每次运行的 `trace_url` 深层链接。* 实验加载进度条显示实验表中完成和评估的运行次数。

* 沙箱现在允许非 root 用户使用基于密码的 SSH，同时仅保留 root SSH 登录密钥。

* 数据平面无访问屏幕上的工作区切换器仅列出当前组织工作区。

* 恢复了企业舰队代理的 cron 执行，这些代理自 2026 年 3 月上旬以来一直默默地未能启动。

* 修复了安全漏洞。有关详细信息，请参阅 CVE-2026-45736、CVE-2026-44664、CVE-2025-71176。

**下载 Helm 图表：** [⟦T2395⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.16.0-rc.1/langsmith-0.16.0-rc.1.tgz)

**2026-06-09**

## langsmith-0.15.9

* 此版本打包了与 langsmith-0.15.7 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.15.7](#langsmith-0-15-7)发行说明。

**下载 Helm 图表：** [⟦T2396⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.9/langsmith-0.15.9.tgz)

**2026-06-08**

## langsmith-0.15.8

* 此版本打包了与 langsmith-0.15.7 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.15.7](#langsmith-0-15-7)发行说明。

**下载 Helm 图表：** [⟦T2397⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.8/langsmith-0.15.8.tgz)

**2026-06-06**

## langsmith-0.15.7* 添加了对 Playground 中 Amazon Bedrock 的 API 密钥身份验证的支持。 Bedrock API 密钥可让您使用不记名令牌（而不是 AWS 凭证）对请求进行身份验证。
* 修复了以下两种情况的 LLM 身份验证代理：评估器批量请求和基岩模型配置。

**下载 Helm 图表：** [⟦T2398⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.7/langsmith-0.15.7.tgz)

**2026-06-03**

## langsmith-0.15.6

* 修复了 SSO 组同步中的一个错误，其中组名称分隔符被忽略并且行为不像 SCIM 同步。
* 添加了结构化服务器日志，用于识别哪些工作区组声明已解决，哪些未解决，从而简化了 SSO 组同步诊断。
* 修补了依赖项。

**下载 Helm 图表：** [⟦T2399⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.6/langsmith-0.15.6.tgz)

**2026-06-02**

## langsmith-0.15.5

* 修复了`playground`服务的SSRF策略，使其尊重`SSRF_ALLOW_K8S_INTERNAL`。
* 修补了依赖项。
* 修复了安全漏洞。有关详细信息，请参阅 CVE-2026-45736、CVE-2026-44664。

**下载 Helm 图表：** [⟦T2402⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.5/langsmith-0.15.5.tgz)

**2026-06-01**

## langsmith-0.15.4

* 此版本打包了与 langsmith-0.15.2 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.15.2](#langsmith-0-15-2)发行说明。

**下载 Helm 图表：** [⟦T2403⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.4/langsmith-0.15.4.tgz)

**2026-05-29**

## langsmith-0.15.3* 此版本包含与 langsmith-0.15.2 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.15.2](#langsmith-0-15-2)发行说明。

**下载 Helm 图表：** [⟦T2404⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.3/langsmith-0.15.3.tgz)

**2026-05-29**

## langsmith-0.15.2

* 修复了使用带有 `form_post` 回调的混合流的身份提供商的 OIDC 登录重定向循环 (`ERR_TOO_MANY_REDIRECTS`)。

**下载 Helm 图表：** [⟦T2407⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.2/langsmith-0.15.2.tgz)

**2026-05-29**

## langsmith-0.15.1

* 修复了 Blob 存储横幅在页面加载时错误闪烁的错误。
* 修复了自托管 OIDC (v15) 中的问题，其中 SSO 组同步在登录期间静默无操作。

**下载 Helm 图表：** [⟦T2408⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.1/langsmith-0.15.1.tgz)

**2026-05-26**

## langsmith-0.15.0LangSmith 自托管 v0.15 带来了**可重用评估器和包含 30 多个评估器模板的库**，可在整个工作区集中评估，在注释队列中随参考输出提供**每个示例断言**，允许您下载 **Insights 报告** 作为 PDF 进行离线分析，并引入 **Context Hub** 用于对代理指令和工具进行版本控制、环境感知管理。升级前值得检查几个重大更改：`agent-bootstrap` 脚本已弃用，Agent Builder 重命名为 [Fleet](/langsmith/fleet) 可能需要工作负载身份服务帐户更新，以及 `projects:update-retention` 权限分为 `projects:increase-trace-tier` 和 `projects:decrease-trace-tier`。

按照[upgrade instructions](/langsmith/self-host-upgrades)即可访问所有内容。要预订 LangChain 支持升级的时间，请通过 [Support Portal](https://support.langchain.com) 联系团队。

### 重大变更* 弃用了 `agent-bootstrap` 脚本。 LangSmith 代理现在是独立服务，使用 Helm 图表部署，而不是通过 LangSmith 部署控制平面。如果您之前通过此脚本使用 [Fleet](/langsmith/fleet)，则可能需要迁移。请参阅 [Fleet rename and migration guide](https://kb.langchain.com/articles/9482666900-upgrading-self-hosted-langsmith-to-v0-15-fleet-rename-and-migration-guide) 或联系支持人员以逐步完成迁移。
* 将 Agent Builder 重命名为 [Fleet](/langsmith/fleet)。如果您使用工作负载身份，则可能需要更新任何服务帐户。
* 对于支持 [RBAC](/langsmith/rbac) 的组织，`POST /workspaces/current/members` 现在需要 `role_id`。没有它的请求返回`400`，而不是默认为`WORKSPACE_ADMIN`。
* 弃用了 `USAGE_EXPORT_ADMIN_EMAILS` 环境变量。请使用 `INSTANCE_ADMIN_EMAILS` 代替。
* 将 `projects:update-retention` 权限替换为 `projects:increase-trace-tier` 和 `projects:decrease-trace-tier`，以单独控制提高和降低跟踪保留。权限已回填到现有角色，因此无需对现有角色进行任何更改。新角色应使用新权限。请参阅[RBAC permissions](/langsmith/rbac)。
* 添加了 `fleet-admin:read` 权限，用于控制新的舰队管理部分。现有租户的管理员需要授予它。权限已回填到现有角色，因此无需对现有角色进行任何更改。新角色应使用新权限。请参阅[RBAC permissions](/langsmith/rbac)。

### 基础设施变化* **来自舰队重命名的部分重命名** - 作为 Agent Builder 的一部分，多个部分被重命名为 [Fleet](/langsmith/fleet) 重命名（请参阅 [Breaking changes](#breaking-changes)）。您可能需要更新服务帐户或更改配置中的值。
* **没有公共入口的 LLM 身份验证代理** - 如果部署的 LLM 身份验证代理没有公共入口，并且只能通过内部 Kubernetes 网络访问，则必须将 `SSRF_ALLOW_K8S_INTERNAL` 添加到进行 LLM 调用的所有服务，并将 `SSRF_ALLOW_PRIVATE_IPS_PLAYGROUND` 添加到 `playground` 服务。如果没有这些设置，内置 SSRF 保护将阻止对私有 IP 的请求。有关完整配置详细信息，请参阅[Deploy without a public ingress](/langsmith/llm-auth-proxy-self-hosted#deploy-without-a-public-ingress)。

### 新功能* **Context Hub** - 代理指令和工具的版本控制、环境感知管理。创建和管理版本化的[skill and agent repos](/langsmith/context-engineering-concepts)，促进对`staging`或`production`环境的提交，并在运行时通过环境标签解析上下文。请参阅 [Use the Context Hub](/langsmith/use-the-context-hub) 和 [Manage contexts with the SDK](/langsmith/manage-contexts-sdk) 开始使用。
* **可重复使用的评估器和评估器模板** - 新的 [Evaluators](/langsmith/evaluators) 选项卡集中了工作区中的每个评估器，其中包含 30 多个模板，涵盖安全性、响应质量、轨迹、用户行为和多模式评估。在几秒钟内将现有评估器附加到新的跟踪项目，无需维护重复副本。
* **按示例断言** - 在 [annotation queue](/langsmith/annotation-queues) 中编辑示例时，写入 [assertions](/langsmith/assertions) 来代替参考输出或与参考输出一起编写。
* **可下载的见解报告** — 从报告详细信息页面下载 PDF 格式的 [Insights](/langsmith/insights) 报告以进行离线分析。

### 管理员变更

* **扩大了 ABAC 覆盖范围**—[ABAC](/langsmith/abac) 现在适用于 `POST /runs` 和 `POST /runs/batch` 上的 `runs:create`，以及其余的 `/sessions/{session_id}/` 端点。
* **SCIM 电子邮件大小写不匹配修复** - 发送不同电子邮件大小写的身份提供商不再因电子邮件更改尝试而被拒绝。

**下载 Helm 图表：** [⟦T2433⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.0/langsmith-0.15.0.tgz)

**2026-05-26**## langsmith-0.15.0-rc.17

* 此版本打包了与 langsmith-0.15.0-rc.14 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.15.0-rc.14](#langsmith-0-15-0-rc-14)发行说明。

**下载 Helm 图表：** [⟦T2434⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.0-rc.17/langsmith-0.15.0-rc.17.tgz)

**2026-05-21**

## langsmith-0.15.0-rc.16

* 此版本打包了与 langsmith-0.15.0-rc.14 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.15.0-rc.14](#langsmith-0-15-0-rc-14)发行说明。

**下载 Helm 图表：** [⟦T2435⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.0-rc.16/langsmith-0.15.0-rc.16.tgz)

**2026-05-20**

## langsmith-0.15.0-rc.15

* 此版本打包了与 langsmith-0.15.0-rc.14 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.15.0-rc.14](#langsmith-0-15-0-rc-14)发行说明。

**下载 Helm 图表：** [⟦T2436⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.0-rc.15/langsmith-0.15.0-rc.15.tgz)

**2026-05-20**

## langsmith-0.8.31

* 此版本包含与 langsmith-0.8.30 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.8.30](#langsmith-0-8-30)发行说明。

**下载 Helm 图表：** [⟦T2437⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.8.31/langsmith-0.8.31.tgz)

**2026-05-18**

## langsmith-0.15.0-rc.14* 修复了自动化表中“启用”列的截断问题。
* 通过修复 polly 按钮图标改进了 UI 中点击事件的处理。
* 实现了多项 UI 增强功能，例如添加实心图标、图标 xs 变体和更新的详细信息视图标题。
* 通过从会话统计信息中删除未使用的连接操作并优化查询处理来提高性能。
* 添加了用于模型调用的新事件挂钩，并更新了舰队管理权限以包括读取访问权限。
* 通过 GLM5 和 Minimax 2.5 的新工具扩展了模型支持。
* 向评估器 UI 添加了新功能，包括按created_by、反馈键和资源进行过滤。
* 评估器中可识别的外部类型定义，支持更复杂的反馈和排序选项。
* 引入了加载改进，以便在各种 Fleet UI 组件中更好地处理数据。
* 通过工具使用细分、支出限制执行和改进的使用仪表板来增强车队管理。
* 添加了对跨 Go 写入端点的审核日志和敏感数据访问审核日志的支持。* 实施了新的安全功能，例如 SSRF 保护、透明 HTTP/HTTPS 代理以及自托管环境的增强授权。
* 支持通过 GitHub OAuth 安装同步和 CRUD 操作进行服务识别。
* 引入了适合移动设备的登录和渐进式 Web 应用程序 (PWA) 功能。
* 添加了通过新端点邀请用户加入组织的功能。
* 使用 SubAgentDetails 增强消息处理，促进更好的上下文捕获和管理。

**下载 Helm 图表：** [⟦T2438⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.0-rc.14/langsmith-0.15.0-rc.14.tgz)

**2026-05-14**

## langsmith-0.15.0-rc.13

* 此版本打包了与 langsmith-0.15.0-rc.12 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.15.0-rc.12](#langsmith-0-15-0-rc-12)发行说明。

**下载 Helm 图表：** [⟦T2439⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.0-rc.13/langsmith-0.15.0-rc.13.tgz)

**2026-05-14**

## langsmith-0.14.6

* 通过将 S3 CopyObject KMS 标头向后移植到 v14 修复了存储问题，提高了 S3 集成的数据传输安全性。
* 修复安全漏洞：CVE-2026-40192、CVE-2026-40347、CVE-2026-41205、CVE-2026-42561

**下载 Helm 图表：** [⟦T2440⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.14.6/langsmith-0.14.6.tgz)

**2026-05-13**

## langsmith-0.15.0-rc.12* 修复了自动化表“启用”列中的截断问题，以提高 UI 可用性。
* 改进了评估者详细信息页面，并添加了对创建和更新时间戳的排序功能。
* 通过为类型、反馈键和资源单元添加类型过滤器和点击过滤功能来增强评估器表。
* 添加了新的评估器重用功能，以简化现有评估器的使用。
* 改进了前端评估器，包括反馈键和资源过滤器，增强了可用性。
* 添加了对跟踪工具使用情况以及在使用情况仪表板中显示代理名称的支持，从而增强了性能洞察力。
* 增强了登录界面的移动友好性和 PWA 支持。
* 通过优化会话同步和索引策略提高性能。
* 添加了对 ClickHouse 迁移的 mTLS 支持。
* 在消息视图中添加了并行工具调用渲染，以便更好地直观地表示并发进程。
* 引入了一个新端点，用于通过 JWT 更新自托管实例的许可证。
* 添加了一个新的 UI 部分，用于显示创建问题板时所需的评估者操作。* 实施了适合移动设备的登录和可安装的 PWA，以增强移动用户的可访问性。
* 增强的 DataGrid 组件可在跟踪视图中提供更好的 UI 性能。

这些更新侧重于改进自托管部署的用户体验、性能、安全性和功能集。

**下载 Helm 图表：** [⟦T2441⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.0-rc.12/langsmith-0.15.0-rc.12.tgz)

**2026-05-11**

## langsmith-0.15.0-rc.10

* 此版本打包了与 langsmith-0.15.0-rc.4 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.15.0-rc.4](#langsmith-0-15-0-rc-4)发行说明。

**下载 Helm 图表：** [⟦T2442⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.0-rc.10/langsmith-0.15.0-rc.10.tgz)

**2026-05-09**

## langsmith-0.15.0-rc.9

* 此版本打包了与 langsmith-0.15.0-rc.4 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.15.0-rc.4](#langsmith-0-15-0-rc-4)发行说明。

**下载 Helm 图表：** [⟦T2443⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.0-rc.9/langsmith-0.15.0-rc.9.tgz)

**2026-05-08**

## langsmith-0.15.0-rc.8

* 此版本打包了与 langsmith-0.15.0-rc.4 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.15.0-rc.4](#langsmith-0-15-0-rc-4)发行说明。

**下载 Helm 图表：** [⟦T2444⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.0-rc.8/langsmith-0.15.0-rc.8.tgz)

**2026-05-08**

## langsmith-0.15.0-rc.7

* 此版本打包了与 langsmith-0.15.0-rc.4 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.15.0-rc.4](#langsmith-0-15-0-rc-4)发行说明。

**下载 Helm 图表：** [⟦T2445⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.0-rc.7/langsmith-0.15.0-rc.7.tgz)

**2026-05-06**## langsmith-0.15.0-rc.6

* 此版本打包了与 langsmith-0.15.0-rc.4 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.15.0-rc.4](#langsmith-0-15-0-rc-4)发行说明。

**下载 Helm 图表：** [⟦T2446⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.0-rc.6/langsmith-0.15.0-rc.6.tgz)

**2026-05-05**

## langsmith-0.15.0-rc.5

* 此版本打包了与 langsmith-0.15.0-rc.4 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.15.0-rc.4](#langsmith-0-15-0-rc-4)​​发行说明。

**下载 Helm 图表：** [⟦T2447⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.0-rc.5/langsmith-0.15.0-rc.5.tgz)

**2026-05-04**

## langsmith-0.15.0-rc.4

* 通过自动滚动导航、并行工具调用渲染和改进的样式增强了消息视图
* 改进消息视图性能，提高内存利用率和处理时间
* 通过复制到剪贴板功能在运行详细信息中添加了线程 ID 显示
* 添加了在新选项卡中打开线程的功能
* 修复深色模式渐变样式
* 修复了 Fleet 中的 OAuth 刷新竞争条件
* 修复了运行规则未将匹配的运行标记为在 Redis 中以最大尝试次数完成的情况
* 修复了使用 group_by thread_id 错误创建的数据集评估器
* 为没有现有规则的工作区添加了新的运行规则逻辑
* 删除了舰队使用页面的自托管门
* 游乐场中 GPT-5.x 模型的隐藏最小推理工作选项**下载 Helm 图表：** [⟦T2448⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.0-rc.4/langsmith-0.15.0-rc.4.tgz)

**2026-05-01**

## langsmith-0.14.5

* 修复了由于 `langgraph-api 0.8.3` 基础映像捆绑 `LangSmith 0.7.37`（通过固定 `LangSmith<0.7.34` 降级到兼容版本而删除了 `SandboxTemplate`）导致代理构建器无法在 v14 自托管 0.14.6 上启动的问题。

**下载 Helm 图表：** [⟦T2453⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.14.5/langsmith-0.14.5.tgz)

**2026-04-30**

## langsmith-0.15.0-rc.3

* 此版本打包了与 langsmith-0.15.0-rc.1 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.15.0-rc.1](#langsmith-0-15-0-rc-1)发行说明。

**下载 Helm 图表：** [⟦T2454⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.0-rc.3/langsmith-0.15.0-rc.3.tgz)

**2026-04-29**

## langsmith-0.14.3

* 修复了 OTLP/JSON (`Content-Type: application/json`) 跟踪摄取的 `traceId`、`spanId` 和 `parentSpanId` 静默损坏。
* 降低了 Microsoft 365 文档和 Teams 私人消息工具的 Microsoft Graph 权限要求。

**下载 Helm 图表：** [⟦T2459⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.14.3/langsmith-0.14.3.tgz)

**2026-04-24**

## langsmith-0.15.0-rc.2

* 此版本打包了与 langsmith-0.15.0-rc.1 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.15.0-rc.1](#langsmith-0-15-0-rc-1)发行说明。

**下载 Helm 图表：** [⟦T2460⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.0-rc.2/langsmith-0.15.0-rc.2.tgz)

**2026-04-24**

## langsmith-0.15.0-rc.1* 通过扩大自动化表中的“启用”列以提高标题可见性，修复了截断问题。
* 更新了详细信息视图标题以改善用户体验。
* 通过从会话统计查询中删除死的 run_stats_facets 连接来提高性能。
* 修复了 MCP 服务器过滤器下拉列表，使其可滚动。
* 添加了“用户成本”表以及车队中代理/用户视图的切换。
* 通过添加 JWT 注入的 URL 白名单强制来增强安全性。
* 添加了在后端按创建和更新时间对评估器进行排序的功能。
* 在评估者表中添加了“反馈键”过滤，以实现更精确的搜索。
* 在全页跟踪视图上显示后退按钮以增强导航。
* 修复了审核日志并进行了各种性能改进以降低延迟。
* 通过在评估器列下拉列表中显示“反馈键”来增强用户界面。
* 添加了会话见解、视图、元数据和仪表板端点，以提高数据可访问性。
* 修复了文件创建问题以防止主动中断状态清除。
* 为车队中的座席提供异步支持，以提高可靠性。
* 修复了之前导致流程问题的代理克隆问题。* 增加了支出限制执行和跟踪使用情况的能力，增强了成本管理功能。
* 通过舰队中的新技能记忆存储镜像更新，更有效地利用资源。
* 改进了评估者重用用户体验，更好地管理评估者在问题生成时的操作。
* 通过防止子代理触发未经授权的操作来增强安全功能。
* 优化代理生成器聊天中的内存和资源管理。
* 通过在 URL 中保留搜索模型来改进评估器跟踪详细信息导航。
* 升级了每个环境的图标颜色，以确保登台和开发环境中的清晰度。
* 会话同步性能改进，减少资源使用。
* 在使用仪表板中添加了默认代理名称支持，以便报告生成更加清晰。
* 对评估器详细信息进行了 UI 改进，以获得更流畅的体验。
* 为沙箱环境启用自动唤醒和自动停止以节省资源。
* 在问题创建中集成跟踪工具功能，以获得更好的上下文和可靠性。
* 在导航中添加了“手动创建代理”按钮，以方便代理管理。
* 增强的内存管理工具用户界面，以实现更好的审批流程可视化。* 修复了工具使用表并改进了其性能以获得更好的用户体验。
* 启用对敏感数据访问端点的审核，以增强安全合规性。
* 改进了使用情况仪表板中的跟踪项目名称显示，以提高项目清晰度。
* 在编辑器页面中引入键盘快捷键以实现快速交互。
* 将默认 MSP cron 计划设置为标准，以减少手动设置工作。
* 添加集成用户流程和提示信息，以便顺利操作和理解。
* 修复了对 Fleet 的默认跟踪项目选择，以防止不一致。

**下载 Helm 图表：** [⟦T2461⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.15.0-rc.1/langsmith-0.15.0-rc.1.tgz)

**2026-04-20**

## langsmith-0.14.2

* 此版本打包了与 langsmith-0.14.0 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.14.0](#langsmith-0-14-0)发行说明。

**下载 Helm 图表：** [⟦T2462⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.14.2/langsmith-0.14.2.tgz)

**2026-04-20**

## langsmith-0.14.1

* 此版本打包了与 langsmith-0.14.0 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.14.0](#langsmith-0-14-0)发行说明。

**下载 Helm 图表：** [⟦T2463⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.14.1/langsmith-0.14.1.tgz)

**2026-04-20**

## langsmith-0.14.0LangSmith 自托管 v0.14 将 **Chat**（用于跟踪和运行的产品内聊天）引入自托管，采用 **ABAC 和审核日志** GA（默认情况下启用），并默认启用 **LLM Auth 代理**，并提供 URL 白名单和更丰富的 JWT 声明。管理员可以获得在 Agent Builder、Chat、Insights、Playground 和 Evaluators 之间共享的**统一模型配置**，以及细粒度的**提示所有者**，用于锁定谁可以升级或删除单个提示。评估人员获得**多模式支持**，工作区现在可以在跟踪项目上设置**成本警报**。 Playground 模型支持扩展（Anthropic 通过 Gemini Enterprise Agent Platform、自定义 Azure 模型、Bedrock 推理配置文件、Gemini 3.1 Pro、GPT-5.3 / 5.4、Baseten + GLM-5），并且针对 Google Sheets & Docs、Outlook、Teams 和 Salesforce SOQL 推出了新的代理工具和触发器。在基础设施方面，v0.14 增加了对 blob 存储的 **GCS Workload Identity** 支持、**Valkey** 作为直接的 Redis 替代品，以及用于更安全部署的预升级迁移挂钩。

按照 [upgrade instructions](/langsmith/self-host-upgrades) 即可访问所有内容。要预订 LangChain 支持升级的时间，请通过 [Support Portal](https://support.langchain.com) 联系团队。

### 重大变更* 修复了`host-backend`未拾取`commonEnv`的问题。这可能会导致需要删除重复的环境变量。

### 基础设施变化

* 迁移现在在映像版本推出之前作为 `Pre-upgrade` 挂钩运行。这将防止迁移失败时出现问题。
* **GCS 工作负载身份支持** - 使用云本机工作负载身份而不是长期凭据对 GCS Blob 存储进行身份验证。
* **Valkey 支持** - Valkey 现在可以用作 Redis 的直接替代品。

### 新功能* **在自托管上聊天** - 用于了解跟踪、运行和评估者反馈的产品内聊天现在可在自托管中使用。
* **ABAC 和审核日志 GA** - 默认情况下为自托管部署启用基于属性的访问控制和审核日志。
* **默认情况下启用 LLM 身份验证代理** - URL 白名单可防止将凭证转发到非预期主机，并且 JWT 现在携带 `organization_name` 和 `workspace_name` 声明。
* **统一模型配置** - Agent Builder、Chat、Insights、Playground 和 Evaluators 现在共享一组模型配置，并通过工作区管理员控制跨所有 AI 功能的模型访问。
* **提示所有者** - 指定一组具有细粒度权限的特定用户，以提升或删除单个提示，而无需授予更广泛的组织访问权限。
* **多模式评估器** - 将附件和 Base64 内容（图像、音频、PDF）直接传递给评估器。
* **跟踪项目的成本警报** — 设置跟踪项目级成本的警报以及现有的 LangSmith 警报。* **扩展的 Playground 模型支持** —Anthropic 通过 Gemini Enterprise Agent Platform、自定义 Azure 模型、Bedrock 推理配置文件和可配置的基本 URL、Gemini 3.1 Pro、GPT-5.3 / 5.4（现在默认）和 Baseten + GLM-5。
* **新的代理工具和触发器** - Google 表格和文档、Outlook 邮件和日历、Microsoft Teams、Salesforce SOQL、带有刷新令牌的 Gmail OAuth v2 以及 Outlook 触发器。
* **洞察增强** - 预定的洞察报告、随时间变化的类别趋势、分析中的完整反馈意见以及较低的最小工作间隔（6 小时 → 1 小时）。
* **注释和审阅升级** - 每个队列所需的审阅者、遵守 `reviewer_access_mode` 的成对队列、“分配给我”过滤器、每个注释器 CSV 导出和批量表操作。
* **提示中心和工具注册表** - 提交标签搜索、模板创建中的模型选择、工作区范围的工具注册表 API 和私有注册表 UI。
* **评估器工作流程改进** - 预构建的 LLM 评估器默认使用严格的结构化输出，评估器支持标记和重用，重试不再丢失分数，并且新的 API 以编程方式运行游乐场实验。* **自定义 iframe 输出渲染器** - 在实验和跟踪视图中拖动以调整 HTML 图表输出的大小。
* **线程和收件箱用户体验** - 自动生成的线程标题、重新设计的线程中的运行详细信息、会话级反馈统计信息、键盘快捷键以及过滤内部帮助线程。

### 管理员变更

* **精细的使用情况报告** - 精细的计费使用 API，允许您检索按工作区、项目、用户或 API 密钥细分的详细跟踪使用数据。

**下载 Helm 图表：** [⟦T2470⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.14.0/langsmith-0.14.0.tgz)

**2026-04-17**

## langsmith-0.13.43

* 此版本包含与 langsmith-0.13.42 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.13.42](#langsmith-0-13-42)发行说明。

**下载 Helm 图表：** [⟦T2471⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.43/langsmith-0.13.43.tgz)

**2026-04-14**

## langsmith-0.13.42

* 修复了元数据过滤中的问题，以将 json.Number 识别为原始类型，从而提高数据摄取的准确性。

**下载 Helm 图表：** [⟦T2472⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.42/langsmith-0.13.42.tgz)

**2026-04-14**

## langsmith-0.13.41

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T2473⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.41/langsmith-0.13.41.tgz)

**2026-04-09**

## langsmith-0.13.40* 添加了对 mTLS 配置的支持，以增强自托管安全性。
* 提高了舰队界面的加载速度。
* 修复了跟踪 UI 中导致间歇性显示问题的错误。
* 添加了对 Redis 集群的支持，提高了自托管部署的可扩展性。
* 改进了 PostgreSQL IAM 集成，以便在自托管实例中实现更好的数据库管理。

**下载 Helm 图表：** [⟦T2474⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.40/langsmith-0.13.40.tgz)

**2026-04-07**

## langsmith-0.13.39

* 用户现在可以在没有`projects:create`的情况下运行实验，从而将实验执行与项目治理控制分离。
* 在代理聊天线程之间切换时添加骨架加载状态，而不是空白聊天输入。
* 改进了 Fleet Arcade 集成页面，以显示正确的操作和更清晰的后端状态。
* Arcade 网关安装现在会在将无效的 MCP 服务器名称添加到工作区之前自动对其进行清理。
* 用户现在可以在注释队列列表中看到分配的审阅者作为姓名芯片，并通过“分配给我”按钮过滤到他们分配到的队列。
* 改进的运行详细信息悬停在跟踪树上，以减少在行之间单击或快速移动时的闪烁。* 修复了在大容量工作区启用反馈的情况下生成见解报告时的超时问题。
* 当连接的用户无法访问已配置的 Arcade 项目时，Arcade 集成现在会显示权限错误，而不是一般的上游故障。
* 在实验详细信息页面标题中添加了可点击的 ID 徽章，以便于复制实验 ID。
* LLM 身份验证代理 JWT 现在包括 `organization_name` 和 `workspace_name` 声明。
* 在评估器游乐场中添加了数据集拆分选择，允许用户对特定数据集拆分运行评估器实验。
* 修复了实验比较视图，显示综合分数的矛盾改进箭头和回归单元格颜色。
* 修复了从预压缩多部分 blob 存储对象中删除跟踪可能会破坏同一对象中其他跟踪的字节范围，从而在读取其有效负载时导致 416 错误的错误。
* 修复了查看正在进行的跟踪中运行的工具时发生的崩溃。
* 将 Insights 作业计划最小间隔从 6 小时降低到 1 小时，可通过 `CLIO_SCHEDULE_MIN_INTERVAL_SECONDS` 环境变量进行配置。
* LLM 身份验证代理现在支持基于 JWT 的 LLM 身份验证的 Insights (CLIO) 服务身份。* 修复了在代理编辑器中删除子代理时，子代理文件不会从集线器存储库内存中删除的问题。
* 简化了 Arcade 工作区连接状态，显示“工作区已配置”，而不是带有冗余徽章的令人困惑的“已连接帐户”标签。
* 修复了在运行详细信息视图中展开工具调用并滚动离开导致其在再次滚动到视图中时折叠回来的错误。
* 当启用集线器内存时，代理文件读取（克隆、检查、启动）现在可以正确使用集线器作为事实来源。
* 修复了自定义输出渲染（通过 iframe 的 HTML 图表）在重新设计的实验详细信息窗格中不起作用的问题。
* 默认情况下允许在自托管中使用 LLM Auth 代理。
* 当启用 `RUNS_LITE_STATS_TENANTS` 时，会话分面原始路径现在返回输入/输出 KV 分面，与 Python 后端行为匹配。
* 点击复制工具提示（例如项目 ID）现在响应工具提示内容本身的点击，而不仅仅是触发徽章。
* 改进了平台后端的 MCP 服务器授权执行。
* 添加 Baseten 作为模型提供者并支持 GLM-5。
* 通过将系统提示中的日期精度从分钟级别降低到仅日期级别，提高了 LLM 推理效率。* 修复了当跟踪页面扩展到完整页面视图时 Polly 丢失跟踪上下文的问题。
* 在舰队聊天中添加了一个统一的文件侧边栏，可通过标题中的“文件”按钮访问，以便在一个面板中浏览、搜索、创建、重命名、移动和预览所有代理生成的文件。
* 添加了 `SSRF_ALLOW_PRIVATE_IPS_WEBHOOKS`、`SSRF_ALLOW_PRIVATE_IPS_MCP_SERVERS` 和 `SSRF_ALLOW_PRIVATE_IPS_TOOLS` 环境变量，以允许自托管部署连接到私有 IP 范围上的服务。
* 向 Polly 添加了 `get_current_time` 工具，以便正确解析过滤器查询中的相对时间表达式。
* 现在，参考输出在实验跟踪详细信息视图中始终可见，解决了某些组织隐藏参考输出的问题。
* 修复了非个人代理的代理 OAuth 连接失败并出现“未知提供商”错误的问题。
* 在游乐场和模型配置中添加了对基岩模型的基本 URL 配置支持，从而为代理或网关部署启用自定义端点 URL。
* 在设置页面侧边栏添加退出按钮。
* 当请求回填进度时，运行规则列表端点现在返回`backfill_id`。
* SSO 用户无法再查看或接受对其自己的 SSO 组织以外的组织的待处理邀请。* 队列 Webhook 执行现在使用专用端点而不是 MCP 代理。
* 在会话 API 中添加了会话级反馈统计信息，以与 Python 后端保持一致。
* 改进了代理运行时请求的 MCP 代理授权和 URL 安全检查。

**下载 Helm 图表：** [⟦T2485⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.39/langsmith-0.13.39.tgz)

**2026-04-03**

## langsmith-0.13.38

* 修复了当 `HOST_BACKEND_ENDPOINT_PUBLIC` 缺少 `https://` 方案时，MCP OAuth 工具（例如 Hex、Notion）在自托管部署上失败的问题。
* Insights 代理现在在分析跟踪时包含完整的反馈注释。
* 删除了Fleet中原有的Feed页面；收件箱现在是所有租户的默认线程视图。
* 修复了使用评估器重用功能时阻止用户创建评估器的权限错误。
* 组织管理员现在可以通过“设置”>“角色”向工作区编辑者和自定义角色授予模型配置管理权限。
* 成对注释队列现在遵循 `reviewer_access_mode`：仅指定审阅者的完成/存档逻辑门，并且 GET 响应包括 `assigned_reviewers`。* 代理聊天消息不再分组到可折叠的“已完成 N 个步骤”容器中。每回合最后一条 AI 消息上的单个副本下拉菜单可让您仅复制响应或包括工具输出在内的所有步骤。
* 修复了瀑布视图中线程跟踪的分页问题，​​其中超过 20 圈的线程现在在滚动时加载额外的跟踪。
* 修复了当 AI 调用没有附带文本的工具时，代理编辑器聊天中出现的“空消息”文本。
* 在 Fleet 中添加了 Salesforce SOQL 查询工具，使代理能够通过 OAuth 查询 Salesforce 数据。
* 当鼠标悬停在审阅统计徽章上时，注释队列运行列表项目现在会显示审阅者姓名和头像。
* Go 会话统计信息现在返回 `run_facets` 中的 `feedback_key`、`feedback_key_score`、`feedback_value` 和 `feedback_source` 方面，与 Python 后端匹配。
* 修复了当 `infoEndpointAuthRequired` 启用 SSO 身份验证时，`/info` 端点返回 401。
* 在保存提示对话框的“触发 Webhook”部分添加了文档链接按钮，以便更轻松地访问 webhook 文档。
* 修复了在流媒体期间卸载复制按钮导致的代理聊天布局变化。

**下载 Helm 图表：** [⟦T2497⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.38/langsmith-0.13.38.tgz)

**2026-04-01**

## langsmith-0.13.37* 添加了 LLM 身份验证代理的 URL 允许列表，以防止将凭证转发到非预期主机。
* 默认情况下为自托管部署启用审核日志。
* MCP 服务器现在尊重 UI 中的精细 RBAC 权限；用户只能看到其角色允许的操作。
* 默认情况下为自托管部署启用 ABAC。
* 修复了OpenAI工具渲染的错误。

**下载 Helm 图表：** [⟦T2498⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.37/langsmith-0.13.37.tgz)

**2026-03-30**

## langsmith-0.13.36

* 此版本打包了与 langsmith-0.13.32 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.13.32](#langsmith-0-13-32)发行说明。

**下载 Helm 图表：** [⟦T2499⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.36/langsmith-0.13.36.tgz)

**2026-03-27**

## langsmith-0.13.35

* 此版本打包了与 langsmith-0.13.32 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.13.32](#langsmith-0-13-32)发行说明。

**下载 Helm 图表：** [⟦T2500⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.35/langsmith-0.13.35.tgz)

**2026-03-27**

## langsmith-0.13.34

* 此版本打包了与 langsmith-0.13.32 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.13.32](#langsmith-0-13-32)发行说明。

**下载 Helm 图表：** [⟦T2501⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.34/langsmith-0.13.34.tgz)

**2026-03-27**

## langsmith-0.13.33

* 此版本包含与 langsmith-0.13.32 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.13.32](#langsmith-0-13-32)发行说明。**下载 Helm 图表：** [⟦T2502⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.33/langsmith-0.13.33.tgz)

**2026-03-27**

## langsmith-0.13.32

* 增加了用户查找一流提供商帐户标签的能力。
* 修复了切换警报没有相应切换图表的问题。
* 修复了附件实验的关键错误。
* 在代理横幅中添加了关闭按钮功能。
* 改进了运行详细信息标题和比较跟踪的响应能力。
* 在反馈芯片列表中添加截断属性以响应容器宽度。
* 修复了重复汇总表中正文行的子像素出血问题。
* 修复了 AQ 运行存档检查中的竞争条件。
* 修补了 9 个中级安全警报和 4 个高安全警报。
* 在比较详细信息窗格中将元数据重命名为属性。
* 在 RepetitionDetailPane 中启用切换面板大小按钮。
* 更新了前端的模型卡。
* 修复了从实验表打开游乐场时加载提示选择器的问题。
* 为没有标签权限的用户正确禁用环境升级按钮。
* 为自托管实例启用粒度使用汇总 cron。
* 为审计日志引入更多 CUD 操作。
* 添加了 Ashby 集成迁移到 Agent Builder。* 通过并行化图形加载并消除 Agent Builder 中的冗余 MCP 获取来提高性能。
* 自动展开/折叠按键以改进用户界面。
* 修复了轨迹比较分隔符的蓝色悬停状态。
* 使用 Smithbox 代理在沙箱启动期间避免了 MITM 竞争。
* 修复了细粒度使用图表中的条形高度计算。
* 添加了 Dynatrace Webhook 警报集成。
* 在 Forge 中单击“立即运行”按钮时显示 toast 通知。
* 处理 MCP OAuth 发现中的非字符串资源字段。
* 添加了实验侧边栏重新设计的反馈横幅。
* 在实验详细信息窗格中添加了示例附件。
* 有线 Arcade 与 Agent Builder 中的真实 OAuth 流程集成。
* 修复了重新验证期间在主机修订表中加载闪存的问题。
* 修复了信任库主机后端的导入。
* 在 Agent Builder 中向身份验证中间件错误日志添加了请求上下文。
* 修复了评估器中的编辑提示功能。
* 在新的实验详细信息窗格中获取完整的运行数据。

**下载 Helm 图表：** [⟦T2503⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.32/langsmith-0.13.32.tgz)

**2026-03-23**

## langsmith-0.13.31

* 此版本包含与 langsmith-0.13.28 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.13.28](#langsmith-0-13-28)发行说明。**下载 Helm 图表：** [⟦T2504⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.31/langsmith-0.13.31.tgz)

**2026-03-23**

## langsmith-0.13.30

* 此版本包含与 langsmith-0.13.28 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.13.28](#langsmith-0-13-28)发行说明。

**下载 Helm 图表：** [⟦T2505⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.30/langsmith-0.13.30.tgz)

**2026-03-21**

## langsmith-0.13.29

* 此版本包含与 langsmith-0.13.28 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.13.28](#langsmith-0-13-28)发行说明。

**下载 Helm 图表：** [⟦T2506⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.29/langsmith-0.13.29.tgz)

**2026-03-21**

## langsmith-0.13.28* 修复了ABAC 权限检查以改进自托管实例功能。
* 通过在解密直通标头时处理 DotDict 来增强代理构建器。
* 改进了车队徽标，以提供更好的暗模式支持。
* 更新了 Slack 重新授权所需消息，其中包含 Agent Builder 中集成页面的链接。
* 添加了网络允许/拒绝列表功能。
* 为沙盒代理引入了新的访问控制 UI。
* 修复了存储中的 GCS 工作负载身份并添加了副本运行状况检查。
* 减少了并发度并增加了计划洞察作业的超时时间。
* 通过减少初始加载期间预加载块的数量来增强前端性能。
* 在 localStorage 中添加了对 `/info` 和 `/auth/v1/user` 响应的缓存，以提高前端性能。
* 在 Playground 服务中为身份验证代理启用 JWT 生成，以增强安全性。
* 在后端重新创建反馈索引以优化存储。
* 通过 Agent Builder 中的存储库所有权实现了工作区技能编辑的门控。
* 为沙盒声明添加了静态 TTL 过期，以改进管理。
* 在 Agent Builder 中为个人代理启用 Slack 通道。* 调整了浅色模式下运行状态图标的前端对比度，以获得更好的可视性。
* 为法学硕士法官评估实施 JWT 生成，以增强评估安全性。
* 始终在代理工作区卡上显示创建者姓名，以提高透明度。
* 重新排序收件箱选项卡以改进导航。
* 支持自托管环境中的 Google IAP 会话刷新。
* 替换了各个部分中的 MUI 复选框，以提高 UI 一致性。
* 改进了实验评估器 SAQ 超时，与在线评估路径相匹配，以获得更好的性能。
* 支持 k8s 平台上的 RDS 数据库实例，以增强基础设施灵活性。
* 从 `LANGSMITH_SIGNING_JWKS` 加载了 LLM 身份验证代理 JWT 签名密钥，以符合安全标准。
* 改进运行详情下拉设计，提供更好的用户体验。
* 添加了对运行、会话和沙箱端点的服务密钥身份验证，以增强安全性。
* 添加LangChain供应商提取器以增强消息处理能力。
* 修复了与缓存读取相关的解析错误，该错误会影响更好的性能指标的成本。
* 引入了对从秘密引用指定环境变量的支持，以改进配置管理。**下载 Helm 图表：** [⟦T2510⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.28/langsmith-0.13.28.tgz)

**2026-03-18**

## langsmith-0.13.27

* 组织管理员现在可以从“设置”中的成员表内嵌编辑成员显示名称。
* 多部分摄取请求不再接受输入、输出或事件作为内联字段。这些必须作为专用的带外部分发送。
* 主页错误横幅上的跟踪支持电子邮件现在是可单击的 mailto 链接。
* 改进了运行详细信息选项卡的突出显示，以便所选部分在滚动边界附近保持正确突出显示。
* 改进了聊天助手工具提示中的键盘快捷键呈现。
* 修复了 Slack 集成上的连接/断开按钮。
* 添加提示环境支持。

**下载 Helm 图表：** [⟦T2511⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.27/langsmith-0.13.27.tgz)

**2026-03-13**

## langsmith-0.13.26* 在舰队对话期间生成的子代理现在会在聊天中内嵌显示实时状态卡，并通过详细侧边栏显示子代理的实时时间线、工具调用和结果。
* 预构建的 LLM 评估器现在默认使用严格的结构化输出模式。在 OpenAI 和非 OpenAI 模型提供商之间切换时，严格模式会自动切换。
* 修复了当重试评估成功但总作业时间超过队列超时时在线评估器分数丢失的错误。
* 现在，从注释队列中删除运行会完全删除它，而不是错误地将其标记为已完成。
* 在实验 CSV 导出中包含每个注释者的反馈。
* 上传输入或输出中包含无效 UTF-8 的数据集示例现在会返回 422 错误，而不是 500。
* 减少了 dev 和 dev_free 自托管部署的 CPU 和内存要求。
* 在启动时拒绝不安全的默认 JWT 密钥以提高安全性。
* 更新了中性背景和表面的品牌颜色。
* 将提示使用示例标签从“使用LangChain中的对象”重命名为“以编程方式使用”。
* 修复了代理 zip 上传，以将 cron 计划正确放置在“计划”部分中。* 收件箱现在按新近度对“全部”选项卡进行排序，并在预览中正确包装长消息。
* 修复了聊天助手工具提示在聊天框后面的渲染。
* 添加ABAC授权中间件。

**下载 Helm 图表：** [⟦T2512⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.26/langsmith-0.13.26.tgz)

**2026-03-12**

## langsmith-0.13.25

* 此版本打包了与 langsmith-0.13.24 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.13.24](#langsmith-0-13-24)发行说明。

**下载 Helm 图表：** [⟦T2513⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.25/langsmith-0.13.25.tgz)

**2026-03-10**

## langsmith-0.13.24

* 在 Fleet 中添加了带有工具栏和斜杠命令的丰富 Markdown 编辑器。
* 添加了技能创建流程，包括舰队中的页面输入和导航。
* 注释队列 CSV 导出现在包括每个注释者的反馈分数和审阅者注释列。
* 修复了数据集元数据过滤器不匹配跨页面的数字字段的问题。
* 修复了数据集表仅在高屏幕上显示第一页结果的问题。
* 针对错误、输入和输出的类似/不类似过滤器警报现在可以正确匹配单个标记而不是完整短语。
* 修复了当 LangSmith API 返回错误时`list_runs` 工具崩溃的问题。
* 修复了 Gemini 型号系统提示中的杂散伪影。
* 现在接受组织邀请会导航到新加入的组织。* 改进了流输出期间的 Playground 自动滚动。
* 添加了个人 API 密钥的工作区范围显示。
* 将 Python 升级到 3.13 并固定 OpenSSL 以解决安全漏洞。
* 阻止构建/安装命令中的 shell 注入字符。
* 改进了 Polly 助手对轨迹和运行的理解。
* 修复了初始页面加载时未显示的基线实验统计数据。
* 修复了见解时间序列图表上重复的 x 轴日期标签。
* 重新启用 ABAC 以列出数据集。
* 添加了ABAC 运行删除端点。

**下载 Helm 图表：** [⟦T2515⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.24/langsmith-0.13.24.tgz)

**2026-03-07**

## langsmith-0.13.23

* 修复了 smith-frontend 中的安全漏洞。
* 修复了 smith-polly 中的安全漏洞。
* 修复了代码注入漏洞。
* 限制 `--allow-run` 仅适用于 smith-ace 中的 deno 二进制文件。
* 通过在 RichTextEditor 中转义 URL 修复了 XSS 漏洞。
* 修复了自托管环境中的 Playground 功能。

**下载 Helm 图表：** [⟦T2517⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.23/langsmith-0.13.23.tgz)

**2026-03-06**

## langsmith-0.13.21

* 此版本包含与 langsmith-0.13.20 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.13.20](#langsmith-0-13-20)发行说明。

**下载 Helm 图表：** [⟦T2518⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.21/langsmith-0.13.21.tgz)

**2026-03-06**## langsmith-0.13.20

* 添加了 JSON/YAML 语法突出显示以进行实验比较，以获得更好的可读性。
* 改进了前端的线程跟踪打开行为，不再需要扩展按钮。
* 消除了后端列出个人访问令牌的 n+1 查询问题，提高了性能。
* 修复了对具有 smith-polly 集成的 OpenAI 兼容端点的支持。
* 超时批量导出卡在`CREATED`状态，以避免无限期处理。
* 解决了创建存储库端点时阻止服务身份访问的问题。
* 在实验会话元数据中记录集线器提示提交，以实现更好的会话跟踪。
* 改进了 /sessions 影子查询的身份验证。
* 使用ABAC（基于属性的访问控制）更新了后端部署。
* 增强了 UI，包含项目和运行写入权限支持。
* 添加了对新型号的支持：GPT-5.4 和 GPT-5.4 pro。
* 修复大附件图片预览问题，以获得更好的 UI 体验。
* 将 GPT-5.4 设为默认的OpenAI Playground 模型，简化模型选择。
* 增加了`RunTags`组件中显示的最大标签数，以获得更好的可见性。* 在实验表中添加模型和提示列，增强数据洞察力。
* 解决了限制设置更改时代理生成器运行拒绝的问题。
* 修复了 /sessions go 端点中的浮动错误，以改进数据处理。
* Redis缓存`SET`故障时返回取值，提高可靠性。
* 为代理构建器、Polly 和 Insights 功能启用了 AWS IAM 角色支持。
* 重新设计前端自定义图表CRUD，提高用户满意度。
* 在实验表中引入提示过滤，以进行有针对性的数据分析。
* 更新了 Agent Builder 中的收件箱计数和线程获取逻辑以获取实时信息。
* 添加了通过提示对实验进行分组的功能，以简化数据管理。

**下载 Helm 图表：** [⟦T2522⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.20/langsmith-0.13.20.tgz)

**2026-03-06**

## langsmith-0.13.19

* 此版本包含与 langsmith-0.13.18 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.13.18](#langsmith-0-13-18)发行说明。

**下载 Helm 图表：** [⟦T2523⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.19/langsmith-0.13.19.tgz)

**2026-03-05**

## langsmith-0.13.18* 在线程中引入了重新设计的运行详细信息视图，以改善用户体验。
* 修复了弹出窗口覆盖 UI 中其他内容的问题。
* 将 Microsoft Outlook 日历工具添加到 Agent Builder 中以进行集成。
* 解决了与 Agent Builder 中的代理聊天弹出窗口和占位符相关的错误。
* 改进了对在自托管实例中禁用反馈评论过滤的支持。
* 通过改进前端的代码分割来增强性能。
* 添加了对 GPT 5.3 instant 和 GPT-5.3-chat-latest 的模型支持。
* 引入了新的 single_run 过滤器类型以实现更精细的查询。
* 增加了阅读见解报告并显示随时间变化的见解类别的功能。
* 添加了拖动调整大小功能，并在自定义 iframe 输出渲染器中保持持久性。
* 通过更强大的用户迁移流程增强安全性。
* 为评估者启用标签支持并增强其重用功能。
* 修复了注销后会话过期警告的问题。
* 增强的 UI 组件，可在 Playground 中实现更好的用户交互和反馈标记。
* 改进了数据集中的元数据处理并修复了溢出问题。* 在 Agent Builder 中引入了对 Microsoft Teams 工具的支持。
* 更好地处理 OAuth 提供程序更新。
* 在平台后端添加了新的 /orgs/current/info 端点，以实现更强大的组织信息检索。
* 引入了会话 API 的兼容性测试，并增加了对 PostgreSQL 和 Redis 连接的安全检查。
* 新增动态绑定Slack代理的功能，增强集成体验。

**下载 Helm 图表：** [⟦T2524⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.18/langsmith-0.13.18.tgz)

**2026-03-03**

## langsmith-0.13.17* 修复了新操作员版本的执行程序部署处理中的错误。
* 添加了一个设置来过滤收件箱中的内部帮助线程。
* 通过提供 Polly 反馈的上下文来改进评估者页面。
* 对数据集代码评估器进行强制跟踪过滤以增强稳定性。
* 更新了OAuth模式管理，限制更新期间的更改。
* 修复了实验单元颜色的问题，以提高用户清晰度。
* 改进了使用配置模式，以利用新的 TTL 端点进行跟踪保留。
* 解决了工作区邀请未在 UI 中正确显示的错误。
* 应用深色模式下的品牌颜色调整和各种 UI 元素。
* 通过防止潜在的反射 XSS 漏洞来增强 OAuth 回调安全性。
* 添加了用于用户管理的动态 OAuth 功能。
* 修复了满足某些条件时阻止过滤器更新的错误。
* 实施了身份验证屏幕的品牌重塑更新。
* 添加了在小视口上自动折叠侧边栏的功能。
* 修复了 Playground 评估模式中变量处理的问题。
* 通过无限滚动和改进的收件箱获取增强了代理生成器。* 在 Agent Builder 中添加了新的 Outlook 触发器功能。
* 升级代理构建器以使用 websockets 和新的 OpenAI 模型 API (gpt-5.3-codex)。
* 修复了入职过程中 API 密钥自动保存的问题。
* 解决了由于空占位符而导致 Playground 出现错误的问题。
* 使用新的图标图标更新了前端。
* 修复了 Gmail/Outlook 的 cron 部署中的授权错误。
* 更新了各种 UI 组件中的样式，包括工作室按钮和索引列行为。
* 增强了入门片段，以便更好地与 Langchain Python 集成。
* 添加了对[custom separators in SCIM group names](/langsmith/user-management#configure-custom-separator)的支持。

**下载 Helm 图表：** [⟦T2525⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.17/langsmith-0.13.17.tgz)

**2026-02-26**

## langsmith-0.13.16

* 此版本包含与 langsmith-0.13.15 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.13.15](#langsmith-0-13-15)发行说明。

**下载 Helm 图表：** [⟦T2526⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.16/langsmith-0.13.16.tgz)

**2026-02-26**

## langsmith-0.13.15* 在前端 UI 中的功能标志下为按钮添加了重新命名的原色。
* 将数据集自动完成替换为标签输入，以改善用户体验。
* 根据数据在前端自动隐藏和定位模型列。
* 修复了 Smith 前端的重新验证冲突。
* 改进了工作区模型配置，以防止工具提示文本溢出。
* 在功能标志下的“分组依据”弹出窗口中显示“模型”选项。
* 支持在 Smith-Polly 中加载 ChatAnthropicVertex 模型配置。
* 在 Filter Component Select V2 中添加了针对空搜索结果的“无匹配过滤器”消息。
* 通过全局滚动支持自动导航到见解。
* 解决了游乐场和评估器提供者选择器未过滤掉禁用提供者的问题。
* 改进了消息模式的用户体验和样式。
* 为内联过滤器实现了原始查询模式。
* 允许`K8sEnvVarSource`中的`secret_key_ref`变为`None`以实现后端改进。
* 修复了代理构建器 UI，以将问题文本包装在狭窄的视口上并关闭“添加 API 密钥以开始”对话框。
* 更新了用户体验，使评估器按钮高度与工具按钮图案相匹配。* 将选定的模型保留在本地存储中，以获得一致的 UI 体验。
* 自动生成线程标题以改进线程管理。
* 通过使用精细的 RBAC 权限来控制秘密访问，从而增强了后端。
* 在代理生成器中实施了 Outlook 电子邮件工具。
* 改进了 Agent Builder UI 收件箱功能中的键盘快捷键。

**下载 Helm 图表：** [⟦T2530⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.15/langsmith-0.13.15.tgz)

**2026-02-24**

## langsmith-0.13.14

* 修复了代理生成中断和处理问题，提高了用户体验的稳定性。
* 修复了拖动到最后一列时长反馈标题文本溢出的问题。
* 在工具页面上添加了内置工具和提供程序的 OAuth 连接。
* 修复了运行详细信息页面上发生的崩溃。
* 修复了入门对话框不获取不必要的工具的问题。
* 更新了代理构建器前端以显示实时运行计数。
* 在前端添加了私有注册表 UI。
* 增强了对 Playground 和 Insights 中 SerializedConstructor 模型配置的支持。
* 在游乐场和后端模型列表中添加了 Gemini 3.1 Pro 模型。
* 修复了游乐场中工具注册表崩溃的问题。
* 添加了对 Gmail 身份验证改进的支持，包括刷新令牌功能。* 添加了新的 API 端点，用于使用新服务运行 Playground 实验。
* 使用 Filterbar 改进了版本 2 UX 中跟踪过滤器的 UI。
* 增强语法突出显示以匹配 Figma 标准化设计。
* 支持带有 cron 逻辑的 Gmail OAuth v2，以提高可靠性。
* 在实验视图中添加了新模型列，并更新了过滤选项。
* 支持查询影子日志改进的多个路径。
* 添加了用于在 Playground 中管理和编辑模型 API 键名称的 UI。

**下载 Helm 图表：** [⟦T2531⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.14/langsmith-0.13.14.tgz)

**2026-02-14**

## langsmith-0.13.13* 将 PostgreSQL 版本恢复为 v14.7，Redis 版本恢复为 v7。这修复了 langsmith-0.13.10 中引入的重大更改。
* 修复了 5xx 响应中泄露的内部错误详细信息，以增强安全性。
* 通过将 SaveViewButton 从 ViewDropdown 移出并将 SaveForm 更改为模式来改进视图 UI，以获得更好的可用性。
* 在模板创建流程中添加了模型选择下拉列表，以增强用户体验。
* 添加了创建 MCP 服务器时重复 URL 的警告，以防止配置错误。
* 向代理和子代理添加了用户上下文，以获得更好的功能。
* 在 Playground 中添加了对 SerializedConstructor 模型配置的支持，以提高灵活性。
* 通过在实验视图配置中显示分类反馈并隐藏排序图标来增强 UI。
* 通过修复单元格对齐来改进操场和实验视图。
* 新增图片上传支持，方便更好的资产管理。
* 向通用代理添加了入门对话框，以改进用户指导。
* 在加载触发器骨架中添加了微调器，以获得更好的加载指示。

**下载 Helm 图表：** [⟦T2532⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.13/langsmith-0.13.13.tgz)

**2026-02-12**

## langsmith-0.13.12* 改进了 InlineFilters UX 中的按钮尺寸和滤波器芯片对齐。
* 添加提交标签搜索并显示到提示中心。
* 修复了查看具有反馈分数对象的实验的问题。
* 增强了对deploy_image 任务的跟踪。
* 为新的综合过滤器下拉列表添加了搜索栏。
* 添加了环境变量，用于全局禁用个人访问令牌创建。
* 增加了成本图表功能。
* 改进了主页样式并修复了相关设计问题。
* 修复了通用 API (GPA) 中的重新渲染问题。
* 改进了系统，可在自托管离线使用报告中计算待处理、重试和失败事务。
* 增强了代理构建器，将当前日期本地化为用户的时区。
* 在游乐场中添加了基岩推理配置文件下拉列表。
* 改进了代理聊天中服务器问题的错误检测和消息传递。
* 修复了样式问题，包括邀请模式中的电子邮件计数和代理编辑器中的加载状态显示。
* 实现了带有功能标志的工具页面的初始设计。
* 在前端过滤器 UI 中添加了仅图标过滤器弹出模式。
* 添加了用于自托管代理生成器运行限制的信标端点。* 启用新的“粒度使用”选项卡，用于按工作区、项目、用户和 API 密钥报告计费使用情况（使用 `DEFAULT_ORG_FEATURE_ENABLE_GRANULAR_USAGE_REPORTING=true` 和 `GRANULAR_USAGE_TABLE_ENABLED=true` 环境变量在 `commonEnv` 中启用）

**下载 Helm 图表：** [⟦T2536⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.12/langsmith-0.13.12.tgz)

**2026-02-12**

## langsmith-0.13.11

* 通过使用持久的简单模型配置改进了 Agent Builder。
* 修复了 Playground 的 UI，具有更好的消息块和工具按钮一致性。
* 为新的综合过滤器下拉列表添加了搜索栏。
* 修复了没有“工作空间：管理”权限的用户的代理构建器模型选择器。
* 为通用代理添加了文件上传功能。
* 添加了创建通用代理的按钮。
* 通过在页面重新加载时保留 URL 中的基线设置来增强 Playground。
* 改进了 Playground 实验表 UI 和对齐方式。
* 修复了批量删除数据集以正确更新表的问题。
* 添加了新的 API：工作区范围的工具注册表 API。
* 改进了对多场 runField 的支持。
* 通过后端更改增强了洞察调度程序。
* 增加了在 Polly 中导航页面和一组初始基本评估的功能。
* 为 Agent Builder 添加了跟踪增强功能，包括工具调用跟踪。* 集成更改以暂时支持自定义模型配置。

**下载 Helm 图表：** [⟦T2537⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.11/langsmith-0.13.11.tgz)

**2026-02-10**

## langsmith-0.13.10

* 此版本打包了与 langsmith-0.13.9 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.13.9](#langsmith-0-13-9)发行说明。

**下载 Helm 图表：** [⟦T2538⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.10/langsmith-0.13.10.tgz)

**2026-02-09**

## langsmith-0.13.9

* 修复了新切换器中工作区按字母顺序排序的问题，以改善用户体验。
* 通过新的工具模式设计和模型配置弹出窗口改进了游乐场，以增强可用性。
* 修复了创建幂等标签的问题。
* 修改了代理生成器以缓存 MCP 工具列表、会话 ID 和 OAuth 令牌，以获得更好的性能。
* 修复了代理生成器运行耗尽的更新错误消息。
* 修复了代理构建器/allow-run API 端点的路由配置。
* 修复了主页表格的间距以改进用户界面。
* 修复了数据集为空时重复获取的问题。
* 修复了非管理员用户对 API 密钥的编辑访问权限。
* 在实验视图中添加了成本和代币列，以获得更好的数据洞察力。
* 修复了 Slack 触发器由于身份验证错误而丢弃消息的问题。* 修复了比较表单元格中布尔反馈值的处理。
* 将 API 调用的服务密钥主题更新为 /allow-run 以进行准确的身份验证。
* 改进了代理构建器以使用持久的简单模型配置。
* 修复了 OAuth 登录失败的错误状态处理。
* 通过确保线程在代理聊天中重新连接时显示错误来增强代理构建器。
* 修复了 UI，以确保页脚菜单在组织切换时关闭。
* 通过使用特定资源身份验证改进了标记身份验证。
* 增强的 UI 可防止从应用程序选择器下拉列表中关闭窗格。
* 修复了反馈和注释队列列表中潜在的 SQL 注入风险。
* 为 OAuth HTTP 客户端添加了 15 秒超时，以提高连接可靠性。

**下载 Helm 图表：** [⟦T2539⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.9/langsmith-0.13.9.tgz)

**2026-02-06**

## langsmith-0.13.7

* 此版本打包了与 langsmith-0.13.6 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.13.6](#langsmith-0-13-6)发行说明。

**下载 Helm 图表：** [⟦T2540⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.7/langsmith-0.13.7.tgz)

**2026-02-05**

## langsmith-0.13.6* 修复了影响用户界面的大数字截断问题。
* 改进了 S3 的错误字符串转换，以增强错误处理。
* 更新了 Filters UX 以保存 DateTimeRange，改善用户体验。
* 修复了 UUID 转换，以确保总代理标识一致。
* 修复了代理 ID 转换，始终使用字符串而不是 UUID 以确保稳定性。
* 通过显示自定义计算列增强了实验比较视图。
* 修复了 langchain 形状输出的聊天预览，以获得更好的用户体验。
* 改进了缓存机制和身份验证控制平面的 RetryableHTTP。
* 修复了引导代理时租户使用不正确的问题。
* 通过调整页面填充来消除视觉障碍，改进了用户界面。
* 更新了跟踪相关查询的措辞以提高清晰度。
* 增强了向 S3 的单次运行 POST/PATCH 端点的大字段上传。

**下载 Helm 图表：** [⟦T2541⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.6/langsmith-0.13.6.tgz)

**2026-02-05**

## langsmith-0.13.5* 修复了克隆预建仪表板的回归问题，以增强用户体验。
* 更新了过滤器用户体验以匹配新的模拟并改进了视图下拉列表。
* 通过在 JSON 编码之前将 `UUID` 转换为 `str` 来修复 Agent Builder，以防止错误。
* 添加了更新的见解侧边栏，以获得信息更丰富的用户界面。
* 对表实施批量操作，提高数据管理效率。
* 在前端添加了重新设计的注释队列反馈横幅。
* 提供了在 Smith 前端要求反馈的选项，以增强用户沟通。
* 将 Agent Builder 模板列表限制为 2 行，以提高可用性。
* 修复了编辑代理生成器技能名称和描述时的光标跳跃问题。
* 解决了 SSO+SCIM 问题，始终将用户配置到工作区。
* 修复了工作区用户的 Slack Auth 断开连接问题。
* 通过调整提示增强了 Agent Builder 中缺失工具的体验。
* 防止自托管 OAuth 中的会话固定，以增强安全性。
* 修复了 Smith 前端注释队列重新设计中的“视图运行”回归。
* 将 gRPC 流块大小从 1MB 减少到 64KB，以提高性能。* 在 Agent Builder Explorer 中添加了下载 zip 按钮。
* 通过将 URL 添加到 Datadog RUM 配置中，可以增强跟踪 URL。

**下载 Helm 图表：** [⟦T2544⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.5/langsmith-0.13.5.tgz)

**2026-02-04**

## langsmith-0.13.4

* 修复了单击列标题时所有列部分的切换功能。
* 修复了编辑 SSO 设置失败的问题
* 通过使用 BarSeries 而不是 AnimatedBarSeries 来实现精细使用选项卡，从而提高了前端性能。
* 在新注释队列中添加了 Cmd + Enter 热键，以增强用户交互。
* 在 Playground UI 中添加了一个选项，以通过默认为 `use_responses_api=true` 来缓解加载错误。
* 添加了对自定义 Azure 模型的支持。
* 更新了 Playground UI 以改善用户体验。
* 通过自动调整文本区域大小和键盘快捷键改进了工作室聊天用户体验。
* 修复了命名不正确的提示保存问题。
* 通过增大搜索图标并跟踪 AQ、提示和部署的导航，提高可见性和用户体验。
* 通过引入带有上下文行的新 Diff UI，增强了 Agent Builder 的 UI。
* 使用 d3 Nice 刻度启用精确的 Y 轴边距，以实现更好的前端可视化。* 允许“最近添加到”部分在“添加到数据集”UI 中弹出。
* 在仪表板选择视图中添加了分页，以提高可用性。
* 添加了对限制长期 TTL 选项并在组织 TTL 设置端点中公开它们的支持。
* 修复了在 Playground 中使用响应 API 时流媒体闪烁的错误。
* 通过新队列中的自定义输出渲染增强了注释队列用户体验。
* 使用 example_ids 过滤优化数据集会话比较，以获得更好的性能。
* 在 Agent Builder 中提供了下载 ZIP 文件按钮以方便用户。
* 为 Agent Builder 的代理生成器图表添加了简化的加载状态。
* 允许专门在自托管环境中更新和创建 SSO 设置。
* 添加了对显示 SCIM 用户的 `displayName` 属性的支持。

这些变化改善了用户交互，增强了系统性能，并扩展了对自定义模型和基础设施的支持，从而有利于自托管部署。

**下载 Helm 图表：** [⟦T2547⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.4/langsmith-0.13.4.tgz)

**2026-01-26**

## langsmith-0.13.3* 改进了流式传输，以无丢失地累积流式增量数据。
* 添加了 Google Sheets/Docs 工具集成。
* 在设置中增强了 OAuth 服务器的用户体验。
* 使视图跟踪链接在 UI 中更加明显。
* 解决了 Agent Builder 中的多个错误和性能问题，包括将自托管 Agent Builder 运行写入单个项目以及默认折叠子代理工具卡。
* 改进了实验 UI，现在在单个实验页面上显示实验描述，并修复了通过公共 URL 访问实验时的空白页面问题。
* 通过解决批量导出不稳定问题并允许更新批量导出目标凭据来增强用户体验。
* 改进了内联过滤器用户体验，修复了多个错误并添加了编辑功能。
* 添加了对后端可配置运行输入/输出预览路径的支持。
* 引入了新的工作区管理权限来管理成员的访问。
* 优化Agent Builder以减少网络调用。
* 在 Agent Builder 中的 MyAgents Navlink 中添加了操作菜单。
* 改进了前端性能，包括解决加载身份验证状态时的缓慢问题。* 增强的代理生成器，具有 API 密钥所需标签/按钮和折叠操作集群功能。
* 解决了游乐场工具模态溢出问题。
* 通过修复重新混合运行路由器中的前端漏洞并清除注销时的 URL 以防止工作区误导，提高了安全性。
* 更新了 API 以使用发票进行每月燃尽跟踪，并添加了对 V2 API 的支持。
* 改进了前端以优雅地处理格式错误的 LLM 输出。
* 通过允许 DateTimeRangePicker 组件使用粗体“上次”值，改进了日期/时间选择 UI。

**下载 Helm 图表：** [⟦T2548⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.3/langsmith-0.13.3.tgz)

**2026-01-21**

## langsmith-0.13.2* Fixed content-type validation for dataset uploads to improve data handling.
* Improved the new annotation queue page with a pretty JSON editor and message list editor.
* Enabled better handling of retriable ingest errors on QueueRunPayloads.
* Fixed Cron Trigger updates in the Agent Builder UI.
* Added support for Redis Cluster, enhancing scalability for self-hosted setups.
* Fixed OAuth account takeover vulnerability to enhance security.
* Improved rendering of raw output in the playground.
* Added new inline UX filters and a View Dropdown component for enhanced user interaction.
* Increased line-height on XS Text variant to prevent clipping issues in the frontend.

**下载 Helm 图表：** [⟦T2549⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.2/langsmith-0.13.2.tgz)

**2026-01-16**

## langsmith-0.13.1

* This release packages the same LangSmith application version as langsmith-0.13.0.请参阅下面的[langsmith-0.13.0](#langsmith-0-13-0)发行说明。

**下载 Helm 图表：** [⟦T2550⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.1/langsmith-0.13.1.tgz)

**2026-01-16**

## langsmith-0.13.0* 在自托管部署中添加了对[Agent Builder](/langsmith/fleet/index)的支持
* 添加了可配置的跟踪 TTL，以实现长期跟踪
* 添加了有条件地启用 OAuth 工具和触发器的功能
* 添加了入职期间创建示例应用程序
* 修复反馈分页和自动分页的错误
* 修复了跟踪抽屉骨架没有立即出现的问题

**Download the Helm chart:** [⟦T2551⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.13.0/langsmith-0.13.0.tgz)

**2026-01-12**

## langsmith-0.12.37

* 此版本打包了与 langsmith-0.12.36 相同的 LangSmith 应用程序版本。 Refer to the [langsmith-0.12.36](#langsmith-0-12-36) release notes below.

**Download the Helm chart:** [⟦T2552⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.37/langsmith-0.12.37.tgz)

**2026-01-09**

## langsmith-0.12.36

* 在 Agent Builder 中添加了对具有 OAuth 的自定义 MCP 服务器的支持
* 添加了在 Agent Builder 中查看和编辑内存文件的功能
* Added support for attachments in the frontend
* 改进了跟踪查看器中的流树性能
* Fixed scroll behavior in trace tree
* 修复了跟踪显示中的 unicode 截断问题
* 修复了运行存在时登录屏幕显示不正确的问题
* 将每个工作区的最大自动化规则增加到 200 个

**Download the Helm chart:** [⟦T2553⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.36/langsmith-0.12.36.tgz)

**2026-01-08**

## langsmith-0.12.35* 为实验中的反馈图表添加了每栏突出显示
* 添加了 Agent Builder 活动源
* 将实验芯片更改为悬浮卡以获得更好的可用性
* 修复了代理出现在随机侧边栏位置的问题
* 修复了 Playground 中的工具模态嵌套问题
* 修复了比较页面上的差异模式回退
* 修复了 OAuth 身份验证请求中的竞争条件

**下载 Helm 图表：** [⟦T2554⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.35/langsmith-0.12.35.tgz)

**2025-12-26**

## langsmith-0.12.34

* 添加了对 GCP 和 Azure 的 Redis IAM 身份验证支持
* 添加了 OCSF 格式的自助审计日志
* 添加隐藏列选项到实验输出标题
* 工具服务器添加message_user工具
* 提高跟踪树加载速度
* 允许基本身份验证安装以禁用通过 API 的邀请
* 修复了导航中的租户 ID 处理
* 修复了 Agent Builder 模板视图中的滚动问题
* 修复 Gmail 帐户连接限制工具提示
* 修复了页面加载时用户视图首选项的持久性
* 修复了 UI 中的选项卡换行问题
* 反馈图表默认可见
* 使 SCIM 组名称匹配不区分大小写

**下载 Helm 图表：** [⟦T2555⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.34/langsmith-0.12.34.tgz)

**2025-12-20**

## langsmith-0.12.33* 安全修复：通过要求用户定义允许的来源，修复了 Studio 对恶意 `baseUrl` 参数的漏洞
* 允许启用邀请以及 SSO 的 JIT 配置（仅限具有客户端密钥模式的 OAuth）
* 添加了管理操作的自助审核日志（私人预览）

**下载 Helm 图表：** [⟦T2557⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.33/langsmith-0.12.33.tgz)

**2025-12-12**

## langsmith-0.12.32

* 添加了对 PostgreSQL 的 IAM 连接支持（仅限 AWS）。
* 为 Playground 添​​加了 GPT-5.2 模型支持。
* 添加了对执行程序 Pod 上设置内存限制的支持。

**下载 Helm 图表：** [⟦T2558⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.32/langsmith-0.12.32.tgz)

**2025-12-11**

## langsmith-0.12.31

* 改进了基本身份验证配置错误的错误消息。
* 添加了组织操作员角色支持。
* 修复了流数据集端点的问题。

**下载 Helm 图表：** [⟦T2559⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.31/langsmith-0.12.31.tgz)

**2025-12-09**

## langsmith-0.12.30

* 此版本包含与 langsmith-0.12.29 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.12.29](#langsmith-0-12-29)发行说明。

**下载 Helm 图表：** [⟦T2560⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.30/langsmith-0.12.30.tgz)

**2025-12-08**

## langsmith-0.12.29

* 为 ClickHouse 连接添加了 mTLS（相互 TLS）支持，以增强数据库通信的安全性。

**下载 Helm 图表：** [⟦T2561⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.29/langsmith-0.12.29.tgz)**2025-12-05**

## langsmith-0.12.28

* 添加了对 PostgreSQL 连接的 mTLS（相互 TLS）支持，以增强数据库通信的安全性。
* 添加了对 ClickHouse 客户端的 mTLS 支持。
* 修复了在自托管部署中禁用时的 Agent Builder 入门和侧面导航可见性。

**下载 Helm 图表：** [⟦T2562⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.28/langsmith-0.12.28.tgz)

**2025-12-04**

## langsmith-0.12.27

* 添加了对 Redis 连接的 mTLS（相互 TLS）支持以增强安全性。
* 添加了对自托管部署中的空触发服务器配置的支持。
* 改进了事件横幅样式和内容。

**下载 Helm 图表：** [⟦T2563⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.27/langsmith-0.12.27.tgz)

**2025-12-02**

## langsmith-0.8.30

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T2564⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.8.30/langsmith-0.8.30.tgz)

**2025-12-01**

## langsmith-0.12.25

* 为自托管部署启用了 Agent Builder UI 功能标志。
* 添加了 Redis 集群支持，以提高可扩展性和高可用性。

**下载 Helm 图表：** [⟦T2565⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.25/langsmith-0.12.25.tgz)

**2025-11-27**

## langsmith-0.12.24

* 为所有 SAQ（简单异步队列）队列添加了出队超时，以提高可靠性。
* 性能改进和错误修复。

**下载 Helm 图表：** [⟦T2566⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.24/langsmith-0.12.24.tgz)

**2025-11-26**## langsmith-0.12.23

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T2567⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.23/langsmith-0.12.23.tgz)

**2025-11-26**

## langsmith-0.12.22

* 此版本打包了与 langsmith-0.12.21 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.12.21](#langsmith-0-12-21)发行说明。

**下载 Helm 图表：** [⟦T2568⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.22/langsmith-0.12.22.tgz)

**2025-11-26**

## langsmith-0.12.21

* 为算子部署模板添加了显式的`revisionHistoryLimit`配置。

**下载 Helm 图表：** [⟦T2570⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.21/langsmith-0.12.21.tgz)

**2025-11-24**

## langsmith-0.12.20

* 此版本包含与 langsmith-0.12.18 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.12.18](#langsmith-0-12-18)发行说明。

**下载 Helm 图表：** [⟦T2571⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.20/langsmith-0.12.20.tgz)

**2025-11-24**

## langsmith-0.12.19

* 此版本打包了与 langsmith-0.12.18 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.12.18](#langsmith-0-12-18)发行说明。

**下载 Helm 图表：** [⟦T2572⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.19/langsmith-0.12.19.tgz)

**2025-11-20**

## langsmith-0.12.18

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T2573⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.18/langsmith-0.12.18.tgz)

**2025-11-19**

## langsmith-0.12.17

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T2574⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.17/langsmith-0.12.17.tgz)

**2025-11-19**

## langsmith-0.12.16* 内部改进和维护更新

**下载 Helm 图表：** [⟦T2575⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.16/langsmith-0.12.16.tgz)

**2025-11-17**

## langsmith-0.12.15

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T2576⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.15/langsmith-0.12.15.tgz)

**2025-11-17**

## langsmith-0.12.14

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T2577⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.14/langsmith-0.12.14.tgz)

**2025-11-13**

## langsmith-0.12.13

* 此版本包含与 langsmith-0.12.12 相同的 LangSmith 应用程序版本。请参阅下面的[langsmith-0.12.12](#langsmith-0-12-12)发行说明。

**下载 Helm 图表：** [⟦T2578⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.13/langsmith-0.12.13.tgz)

**2025-11-13**

## langsmith-0.12.12

* 内部改进和维护更新

**下载 Helm 图表：** [⟦T2579⟧](https://github.com/langchain-ai/helm/releases/download/langsmith-0.12.12/langsmith-0.12.12.tgz)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-hosted-changelog.mdx) 或[file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。