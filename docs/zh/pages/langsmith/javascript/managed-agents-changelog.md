<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Managed Agents changelog | https://docs.langchain.com/langsmith/javascript/managed-agents-changelog -->

# 托管代理变更日志

LangSmith 托管代理 CLI 和 SDK 的版本更新

[LangSmith Managed Agents](/langsmith/javascript/managed-agents-overview) CLI 和 SDK (`managed-deepagents`) 的版本更新。当版本发布到 PyPI 和 npm 时，而不是合并拉取请求时，条目会登陆。

**订阅**：此变更日志包括一个 [RSS feed](https://docs.langchain.com/langsmith/python/managed-agents-changelog/rss.xml)，可以与 [Slack](https://slack.com/help/articles/218688467-Add-RSS-feeds-to-Slack)、[email](https://zapier.com/apps/email/integrations/rss/1441/send-new-rss-feed-entries-via-email)、Discord 机器人（如 [Readybot](https://readybot.io/) 或 [RSS Feeds to Discord Bot](https://rss.app/en/bots/rssfeeds-discord-bot)）以及其他订阅工具集成。

**0.11.1**

## 0.11.1

**发布时间：** 2026-12-11

## 特点

* **mda**：部署后链接到 Studio 聊天
* **mda**：渠道服务上的 Slack 中断卡、点击和表单

## 修复

* **mda**：在处理程序线程移交其线程后不要使其运行失败
* **mda**：来自转发的 Slack 消息的暂存文件
* **mda**：Start `post(new_thread=True, run=...)` 在托管工作线程上运行
* **mda**：告诉客服人员何时使用浏览器以及登录页面的含义
* **mda**：使用通知 9 更新开发人员监视根

## 性能

* **mda**：在 OpenAI 上线程自己的块之前缓存共享内存

**0.11.0**

## 0.11.0

**发布时间：** 2026-12-08

## 特点* **agent-auth**：检查谁在提供商登录之前打开连接链接
* **mcp**：在系统提示符中添加MCP服务器指令
* **mda**：为`runtime.schedules.list`添加服务器端线程过滤
* **mda**：在另一个LangSmith中创建沙箱
* **mda**：使用 `RunEndingError` 结束工具的运行
* **mda**：使用密钥创建幂等计划
* **mda**：让 `mda dev` 运行名称 localhost webhooks
* **mda**：当代理服务器再次运行时，发布运行的回复一次
* **mda**：将受信任后端的线程范围限定为租户
* **mda**：引导共享活动运行的 webhook 的排队运行
* **mda**：流通道以 `@langchain/react` 2.0 流式传输自己的方式运行
* **内存**：在私有直接 API 运行上授予用户内存
* **沙箱**：从解析中打开现有沙箱
* **slack**：添加 `app` 和 `ignoreBots` 选项

## 修复* **cli**：在指定安装上更新 GitHub 令牌
* **mda**：当消息具有阶段性文本时，仅回复最终答案
* **mda**：接受移交授权的部署 API 密钥
* **mda**：以其根运行结束Python运行的跟踪
* **mda**：确保重复的 `mda` 构建正确缓存
* **mda**：将耗尽的回合记录为耗尽，而不是失败
* **mda**：拒绝使用LangSmith的沙箱回调密钥签名的令牌
* **mda**：通过自托管前端路由 LangSmith 调用
* **mda**：在提及或 DM 到达时显示 Slack 的工作状态
* **mda**：将以 `[quiet]` 行结尾的答案视为安静
* **沙箱**：报告代理配置写入被拒绝的原因

## 性能

* **mda**：在线程自己的提示阻塞之前缓存共享内存

## 实验性的* **通道**：从一个处理程序开始多次运行，每次运行都在它选择的线程上
* **通道**：从处理程序或端点回复，无需运行
* **通道**：将键入的地址添加到运行时通道
* **channels**：在处理程序运行之前回答提供者
* **通道**：通道交付命名代理的部署
* **通道**：需要持久线程上的 id
* **slack**：处理编辑、删除、反应和频道更改
* **slack**：将对话移至新线程
* **slack**：读取处理程序中的线程状态和工作区
* **github**：将交付转发到其他后端
* **github**：处理所有操作、安装事件和审核线程
* **github**：默认忽略其他机器人
* **线性**：添加`onReceived`
* **线性**：使用应用程序令牌的客户端凭据
* **线性**：接受架构拒绝的交付，并忽略没有参与者的事件
* **mda**：通道服务上的 Slack 通道
* **mda**：通道服务上的反应迟缓和回复重试
* **mda**：通道服务上的 Slack 回复和线程上下文
* **mda**：通道服务上的 Slack 触发模式和入站过滤器* **mda**：Slack 用户在通道服务上私下登录工具
* **mda**：Slack工作状态并停止通道服务
* **mda**：Deploy 在 Agent Auth 中安装 Slack 应用程序并订阅其事件
* **mda**：发布触发器服务器的错误消息和失败的 Slack 运行的跟踪链接

**0.10.7**

## 0.10.7

**发布时间：** 2026-11-26

`0.10.6` 已标记但未发布到 PyPI 或 npm。它在`0.10.7`改变了第一艘船。

## 特点

* **mda**：从沙箱/Dockerfile 构建沙箱配方
* **mda**：从沙箱/Dockerfile 构建中的镜像中提取私有镜像
* **mda**：每次运行解析运行的沙箱选项
* **mda**：在通过任何登录进行的网关调用上发送代理访问令牌

## 修复* **mda**：当Agent Server主机名不存在时打开未绑定的沙箱
* **mda**：将每个线程绑定到其沙箱并且从不重新创建它
* **mda**：仅将协调器启动的工作人员分类为子代理
* **mda**：将未提及的机器人消息转发到 MDA Slack 通道
* **mda**：将用户和助理内存存储库链接到他们的代理
* **mda**：通过自托管的 /api 读取舰队代理以进行 mda init --from
* **mda**：从过时的 Stagehand 浏览器运行时中恢复
* **mda**：删除单独的组织权利门
* **mda**：报告被拒绝的端点_url，而不是指责 Slack 凭证

## 性能

* **mda**：以 API 的 1x 默认值创建托管浏览器
* **mda**：同时加载工具网关服务器并为每个调用者缓存它们
* **mda**：当线程没有文件时跳过 Slack 附件暂存

**0.10.5**

## 0.10.5

**发布时间：** 2026-11-18

## 特点* **mda**：导出舰队代理的 MCP 工具、连接和审批规则
* **mda**：导出舰队代理的沙箱和访问配置文件
* **mda**：导出舰队代理的 Slack 通道
* **mda**：导出舰队代理的子代理
* **mda**：导出舰队技能和记忆
* **mda**：`mda init --from` 导出舰队代理
* **mda**：Mint 代理从 TypeScript 中的 pod 令牌访问令牌
* **mda**：在 mda 部署结束时打印代理身份
* **mda**：工具网关服务器声明身份验证“langsmith”（#1353）
* **运行时**：将代理访问令牌添加到网关和托管工具调用 (#1365)

## 修复

* **cli**：让构建运行程序在 `mda prepare` 中无需凭据即可进行编译 (#1313)
* **mda**：使用 FastMCP 4.2 将 MCP 工具调用保留在缓存目录上
* **mda**：将工具错误返回到模型而不是结束运行
* **mda**：导出 LangSmith 设置时，停止 mda dev 在每次保存时重新启动服务器
* **mda**：将启动的异步工作人员标记为跟踪中的子代理
* **运行时**：为同步子代理提供自己的凭证门

**0.10.4**

## 0.10.4

**发布时间：** 2026-11-14

## 特点* 将托管浏览器限制在允许的主机列表中 (`browser`) (#1250)
* 让 GitHub 频道处理自己的 App 事件 (`channels`) (#1143)
* 添加运行时解析的辅助内存范围 (`memory`) (#1297)
* mda init 中的脚手架 AGENTS.md (`cli`) (#1270)

## 变化

* 使用带有隐藏部署别名的代理服务器命名和标志 (#1323)

## 修复

* 固定 langgraph-api 0.19.0rc1 而不是 0.19.0.dev8 (`cli`) (#1347)
* 根据请求的预算调整内存缓存断点 (`memory`) (#1341)
* 在通道设置输出中总结公共应用程序的安装 (`github`) (#1151)
* 当状态读取没有得到答案时保留已完成的运行结果 (`channels`) (#1326)
* 从预览 Slack 添加中读取粘贴的 Slack 消息链接 (`channels`) (#1315)
* 在代理拥有的调度中调用 Tool Gateway 作为代理 (`runtime`) (#1317)
* 使用 Stagehand 4.4 的 watchdog 和 disconnect() 而不是 4.3.0 的解决方法 (`browser`) (#1213)
* 从工具执行期间的凭证中断中恢复 (`mda`) (#1298)

**0.10.3**

## 0.10.3

**发布时间：** 2026-11-09

## 特点* 让经过身份验证的用户创建以自己的身份运行的 cron (`runtime`) (#1290)
* 让本地 mda 开发调用者管理 api cron (`runtime`) (#1288)
* 让 api key 调用者创建和更新未标记的 cron (`runtime`) (#1282)
* 使用define_deep_agent(routes=...)挂载编写的后端(`runtime`)(#1272)
* Slack status false 隐藏状态和停止按钮 (`channels`) (#1271)

## 修复

* 重试瞬时通道回复传送失败 (`mda`) (#1299)
* 将带有凭据的重定向保留在其来源内 (`cli`) (#1300)
* 避免项目与代理跟踪发生冲突 (`dev`) (#1285)

**0.10.2**

## 0.10.2

**发布时间：** 2026-11-06

## 特点* **cli**：`mda init`为项目中工作的编码代理搭建了`AGENTS.md`的支架。它列出了项目的命令，并通过询问是否将代理保留在`mda dev`上或部署它来要求代理结束每个会话。它告诉代理不要运行`mda deploy`，除非用户要求。构建和部署保留根`AGENTS.md`
* **cli、npm、pypi**：持久调度不再需要线程`id`。声明 `thread: { mode: "persistent" }` / `thread={"mode": "persistent"}`，MDA 从代理和计划名称中派生出一个稳定的线程 ID，然后在部署时创建该线程，因此每次运行都会共享一个历史记录，而无需 Studio 步骤或第二次部署。 Deploy 还会为显式 `id` 创建一个缺失的线程；另一个调用者拥有的线程仍然被拒绝。显式 `id` 现在必须是 UUID，`mda deploy` 在编译时检查。 (#1238)
* **npm、pypi**：声明式异步子代理接受可选的 `mcp` 选择，以缩小其 MCP 工具的范围。省略它以继承代理的 MCP 服务器，列出 `defineMcp` / `define_mcp` 定义以仅保留这些定义，或者传递 `[]` 或 `null` / `None` 不保留。异步子代理仅加载它选择的服务器并仅请求其凭据。其他连接器和创作的工具不受影响。 （＃1200）* **npm、pypi**：同步声明性子代理还接受 `mcp` 从代理加载的服务器中选择工具。省略保持正常的工具继承； `[]` 或 `null` / `None` 删除 MCP 工具。保留创作的和非 MCP 连接器工具。同步`mode: "fork"`子代理无法设置`mcp`。 (#1201)
* 在下一个模型调用时引导/传递通道消息到正在运行的代理 (`mda`) (#1206)
* 使用 `cached_agent` (`runtime`) 缓存编译后的图 (#1248)
* 首次使用时要求LangSmith工具套件连接 (`mcp`) (#1118)
* 打开线程的托管沙箱 (`sandbox`) (#1148)
* 将远程指令和技能引入本地项目 (`cli`) (#1203)
* 将通知元数据添加到切换通知 (`browser`) (#1091)
* 在 mda-local 中添加自托管 langsmith 开发模式 (`mda-local`) (#1072)

## 修复* **npm、pypi**：`auth.langsmithApiKey()` / `auth.langsmith_api_key()` 将个人访问令牌视为个人而不是服务主体。其调用者可以使用用户拥有的连接，有资格使用用户内存，并解析为与部署的 Studio 中的该用户相同的代理身份验证主体。服务密钥保留工作区服务主体，线程所有权密钥保持不变。 (#1240)
* 在 mda eval 中运行异步子代理 (`eval`) (#1172)
* 读取 mda dev 项目目录一次，脱离运行的事件循环 (`sandbox`) (#1242)
* 永远不要在第一次打开时给线程第二个沙箱 (`sandbox`) (#1214)

**0.10.1**

## 0.10.1

**发布时间：** 2026-11-02

## 特点

* 处理 GitHub 合并队列事件 (`channels`) (#1133)
* 在运行时保持线性代理会话处于活动状态 (`channels`) (#1135)

## 变化

* **cli**：`mda init --channel`、`mda channels init` 和 `mda channels setup` 在添加或设置实验性 GitHub 或 Linear 通道时发出警告，它们的 `--help` 标记为实验性的，并且 `mda channels setup --json` 为每个通道报告 `experimental`。 (#1144)
* 从暂时的代理身份验证凭据查找失败中恢复 (#1170)
* 同时复制新附件 (`slack`) (#1165)
* 将 MCP 工具列表保留五分钟 (`python`) (#1164)
* 同时加载凭证门消费者 (`python`) (#1163)## 修复

* 在经过验证的运行中重用凭证工具 (`python`) (#1156)
* 在运行失败时命名部署和通道，并将关闭的流计为已取消 (`runtime`) (#1173)
* 当线性会话无法启动时立即通知它 (`channels`) (#1136)
* 说出重播窗口拒绝哪个签名的线性交付 (`channels`) (#1134)
* 停止将机器人自己的上传内容复制到沙箱中 (`slack`) (#1158)
* 升级易受攻击的 Zod 和 KaTeX 依赖项 (#1166)
* 使用 deepagents 1.16.1 (`browser`) 将 TypeScript 屏幕截图保存到线程状态 (#1138)
* 当 Chrome 自上次调用后重新启动时重新连接 (`browser`) (#1107)
* 告诉模型何时更换浏览器或录音丢失 (`browser`) (#1097)
* 无需沙箱即可保存屏幕截图 (`browser`) (#1088)
* 停止使用服务密钥的 Slack 通道部署，并说出要使用哪个密钥 (`cli`) (#1140)
* 让代理删除内存文件 (`mda`) (#1142)
* 当部署删除保留的环境变量时发出警告 (`mda`) (#1141)
* 说出频道回复失败的原因 (`channels`) (#1131)

## 实验性的* **cli**：`mda channels setup [slack|github|linear]` 针对已部署的代理运行`mda deploy` 运行的通道设置，无需部署。在终端中，它询问要设置哪些通道。如果没有终端，或者使用`--json`，它只报告每个通道所在的位置，并且除非每个通道都已建立，否则它会以非零值退出。 `mda deploy` 现在会在上传新版本之前设置现有部署的通道，因此无法设置的通道会在上传之前停止部署。 (#1132)

**0.10.0**

## 0.10.0

**发布时间：** 2026-10-29

## 特点* **异步子代理** (`npm`、`pypi`、`cli`)。在 TypeScript 和 Python 项目中，标记为 `async: true` 的子代理在同一部署中作为其自己的图形在后台运行。它共享主要代理的沙箱和跟踪，加载其 `skills` 名称的技能，并将 `update_strategy`、`webhook`、`notify_parent` 和 `mode: "fork"` 传递给深度代理。每个服务的代理还会获得通用子代理的背景副本。在通道线程上，子代理的更新和批准会发布到首席代理的线程，并且那里的答案会恢复它。 (#860) (#728) (#921) (#888) (#894) (#945) (#977) (#951) (#980) (#1018) (#1020) (#1022)* **浏览器使用**（`npm`、`pypi`、`cli`）。根 `browser.ts` / `browser.py` 导出 `defineBrowser()` / `define_browser()` 为代理提供了 LangSmith 浏览器和 Stagehand 的 `browser_run`、`browser_snapshot` 和 `browser_screenshot` 工具。浏览器属于一个线程，或者通过 `scope: "user"` 属于跨线程的登录人员，包括登录。工厂可以用`browser`更换或关闭它。 `browser_handoff` 将浏览器交给用户，并在用户将浏览器交还给用户时唤醒代理。 `browser_record` 将浏览器选项卡记录为代理沙箱中的 mp4，例如向用户显示 UI 更改。 `mda` 仅将 Stagehand 添加到声明浏览器的项目中。请参阅[Browser use](/langsmith/javascript/managed-agents-browser-use)。 (#967) (#1064) (#1010)
* **npm，pypi**：`runtime.thread`（`id`，`origin`，`participants`）。托管入口在每个通道消息的线程元数据（`ls_mda_thread`、`ls_mda_participants`）中保留一条线程记录：最新消息来自的通道、发送者以及线程上的人员（`owner` 或 `member`）。线程上的每次运行都会读取它，并且运行结束时会将其自己的答案及其批准发布到该源。 LangSmith Studio 恢复、计划运行和异步子代理的唤醒运行都会应答通道对话。该记录从不保存消息文本或提供者事件。 (#987)* **npm、pypi**：可以停止运行。 Slack 线程有一个本机停止按钮，可以取消线程的运行。 Studio 可以取消 Slack 线程上的运行，这用于回答 `404 no matching runs to cancel`。取消的运行报告 `run.cancelled` 生命周期事件，而不是空的 `run.interrupted`。 （#870）
* **npm、pypi**：Slack 通道采用 `triggerMode`：`"mention"`（新应用程序的默认设置）、`"thread"` 在一次提及后在线程中继续回复，或 `"all"`。取消设置后，已部署的代理将保持其当前模式。 `triggerOnAllMessages` 已弃用，取而代之的是 `triggerMode: "all"`。 (#744)
* **cli**：`mda deploy` 询问新 Slack 通道使用哪个 Slack 应用程序：一个 LangSmith 创建和管理的应用程序（命名您授权的工作区）、您从清单创建的新应用程序或您已有的应用程序。自托管 LangSmith 仅提供您自己的应用程序。您的应用程序的凭据来自提示，或者来自`MDA_SLACK_BOT_TOKEN`和`MDA_SLACK_SIGNING_SECRET`，无需终端。 LangSmith 保留它们，因此以后的部署无需任何要求。 （#994）（#1053）
* **npm，pypi**：`BrowserMiddleware.browser_name(runtime)` / `browserName(runtime)` 给出运行的 LangSmith 浏览器的名称，因此应用程序可以在代理浏览之前打开相同的浏览器。 (#1108)
* **cli**: `--env-file` 选择每个环境的 env 文件。 (#1075)* **运行时**：记录图形构建的每个阶段花费的时间。 (#1054)

## 实验性的

* **GitHub 频道** (`npm`、`pypi`、`cli`)。 `channels.github()` 从 GitHub 应用程序事件开始运行，作为发送者，每个问题或拉取请求一个线程。处理程序获取对话的线程并处理提到的事件，并且 `onReceived` 首先听到每个传递。 `mda deploy` 创建应用程序或使用您带来的应用程序。 (#839) (#861) (#892) (#895) (#931) (#934) (#938)
* **线性通道**（`npm`、`pypi`、`cli`）。 `channels.linear()` 使用会话活动回答线性代理会话（提及和委派问题），当有人按“停止”时取消运行，将中断时停止的运行指向 LangSmith Studio，并从 `Issue` 和 `Comment` Webhooks 开始运行。 `mda deploy` 设置一个新的 Linear 应用程序或使用工作区拥有的应用程序，并将其保留为部署拥有的代理身份验证应用程序。请参阅[⟦T159⟧](examples/linear)。 (#828) (#830) (#831) (#832) (#834) (#995) (#1023)* **npm、pypi**：Slack 通道处理程序。 `onEvent` 决定每个 `mention`、`directMessage`、`message` 或按钮 `interaction` 启动什么，已验证的发件人为 `event.actor`。 `multitaskStrategy` 设置消息在线程运行时执行的操作，`onFinish` 收听每条消息完成后的内容，`status` 设置 Slack 在运行时显示的内容，`reply: "none"` 离开对代理的回复。 (#947) (#949) (#950) (#988) (#989) (#990) (#997)
* **npm、pypi**：HTTP 通道挂钩。 `input` 决定消息开始的内容，`onReceived` 和 `onFinish` 监听每次传送，`multitaskStrategy` 和 `reply` 与 Slack 一样工作，`parse` 可能会返回 `cancel` 以停止线程的运行。消息可以携带`deliveryKey`并以`background`开始。 （#826）（#913）
* **npm、pypi**：处理程序运行选项和端点。通道处理程序可能会返回运行`metadata`和完成`webhook`及其输入，或者作为服务的端点（`EventEndpoint`）来回答要启动的内容。 （#899）（#922）（#911）（#929）（#948）
* **npm、pypi**：`runtime.channel.post(message, { newThread: true, run })` 在顶层发布，它启动一个新的提供程序线程，并可以在其中启动运行。 (#1024)
* **npm、pypi**：`runtime.schedules.create(..., run_as=participant)`（TypeScript 中的`runAs`）作为线程的另一个参与者运行计划* **npm、pypi**：`resolveUser` / `resolve_user` 使用函数或端点 MDA 请求将通道的已验证发件人映射到您的用户之一。将其设置在每个通道或一个通道的身份声明上。如果没有映射，GitHub 用户将作为 `(github, github.com, <id>)` 而不是 `github:<id>` 的代理身份验证主体运行，并且线性用户将作为 `(linear, linear.app, <id>)` 而不是共享 `mda:channel` 的代理身份主体运行，就像 Slack 用户已经做的那样。机器人和应用程序仍然作为渠道运行。保存在 `github:<id>` 下的 GitHub 发件人的用户内存不会被保留。未映射的 GitHub 和 Linear 发送者仍然没有用户连接。 (#1061) (#1080) (#1081)

## 变化* **npm、pypi**：`runtime.channel` 已弃用，取而代之的是 `runtime.thread.origin.channel`，并将在 0.11 中删除。现在，它在通道线程上的每次运行中都具有线程的起源，而不仅仅是在启动消息的运行中。 `event` 和 `raw_event` (`rawEvent`) 仅在消息启动的运行中设置，因此它们可以是 `None` / `null`
* **npm、pypi**：触发器 (Slack) 通道发布来自运行的回复，而不是来自入口进程的回复。同一线程运行时计划将 `channel` 和 `target` 报告为 `None` / `null`，因为线程决定它们发布的位置
* **npm、pypi**：发送到等待中断的线程的 HTTP 通道消息不会启动任何内容。它用于开始新的运行* **cli**：`mda deploy` 以相同的方式设置 GitHub、Linear 和 Slack 通道。每个通道的仅 CLI 环境变量会在有或没有终端的情况下跳过其问题，在上传任何内容之前进行检查，从不上传，并且可以在部署表示通道已准备就绪后将其删除。失败的设置步骤会提供重试或在没有 Slack 通道的情况下继续，并且一个通道的失败不再跳过其他通道。带来的 GitHub 应用程序的 webhook 密钥现在来自 `MDA_GITHUB_WEBHOOK_SECRET`（`GH_WEBHOOK_SECRET` 保留部署自己的覆盖），并且 `MDA_GITHUB_APP_ID`、`MDA_GITHUB_APP_PRIVATE_KEY_FILE` 和 `MDA_GITHUB_APP_INSTALLATION_ID` 带来不带终端的现有应用程序。如果没有终端，新的 Slack 通道会在上传之前停止，除非 LangSmith 可以在您已授权的工作区中创建其应用程序。 （#998）
* **cli**：当 Slack 在 `mda deploy` 部署上线后仍需要您（授权 LangSmith，或安装或批准其新的 Slack 应用程序）时，部署会打印链接并等待直到 Slack 报告已完成，而不是在没有终端的情况下失败或要求您在终端中按 Enter 键。在终端中，链接会在浏览器中打开，并且 Ctrl-C 会跳过该频道；如果没有，部署将等待长达一小时。 （#999）* **npm、pypi**：Deepagents `^1.16.0` (npm) 和 `>=0.7.30` (PyPI) 是支持的最低版本
* **cli，突破**：Shell env 赢得了项目 `.env`。 `LANGSMITH_API_KEY`、`LANGSMITH_ENDPOINT`、`LANGSMITH_WORKSPACE_ID`、`LANGSMITH_PROJECT`（在 `mda dev` 中）和 `--secret-from-env` 值现在首先来自 shell，然后来自项目 `.env`，因此`LANGSMITH_ENDPOINT=… mda deploy` 和 CI 注入的变量不再存在不再默默地被文件遮蔽。如果您全局导出其中之一（例如用于跟踪）并在项目 `.env` 中保留不同的值，`mda` 现在使用 shell 值：在 shell 中取消设置或对齐两者。当两者将键设置为不同的值时，`mda`会发出警告一次并命名键，而不是值。作为机密部署的值仍然仅来自 `.env`，因此 shell 变量永远不会泄漏到部署中。 (#769)
* **npm、pypi、break**：每次运行传递 `sandbox` 的工厂会在选择的选项更改时保留线程的沙箱。仅当 MDA 创建线程的沙箱时，快照、图像和大小调整才适用，并且当运行要求其他选项时，MDA 会记录警告。只有不同的 `mountConfig` / `mount_config` 安装才能为线程提供单独的沙箱。具有 0.9 版本的实时沙箱的线程重新连接到它。 (#1115)* **cli**：自托管部署的 Slack 应用程序的设置方式与任何其他应用程序相同：`mda deploy` 请求它或读取 `MDA_SLACK_BOT_TOKEN` 和 `MDA_SLACK_SIGNING_SECRET`。 0.9.5 为此从`.env`读取`SLACK_BOT_TOKEN`和`SLACK_SIGNING_SECRET`；重命名它们
* **cli**：`mda deploy` 默认创建一个 `serverless` 部署，可以扩展到零。为旧行为传递 `--deployment-type dedicated`。 `dev` 和 `prod` 仍然有效。无服务器需要一个受支持的 GCP SaaS 环境，而其他环境会拒绝它，而不是退回到专用环境。现有部署不会改变。 (#1099)
* **pypi**：Python 包在首次使用时加载其导出，因此导入速度更快。 (#1039)

## 已删除* **突破性（`cli`、`npm`、`pypi`）**：`connectors.mcp(...)` 和 `connectors/` MCP 文件布局，自 0.7 起已弃用，并宣布在 0.8.0 中删除。使用 `export const mcp = defineMcp(...)` / `mcp = define_mcp(...)` 在 `tools/mcp.ts` / `tools/mcp.py` 中声明 MCP 服务器。 `connectors` 导出已从两个运行时中消失，并且当 `connectors/` 下的模块仍导出 `connector` 或具有默认导出时，`mda` 会导致构建失败。 (#924)
* **破坏性（`cli`、`npm`、`pypi`）**：沙箱`scope`选项，宣布在 0.7.0 中删除。沙箱重用始终是每个线程一个沙箱。当沙箱声明设置 `scope` 时，`mda` 会导致构建失败，并且在运行时传递时会抛出 `defineSandbox` / `define_sandbox` 异常。将其从沙箱声明中删除
* **`cli`**：生成的 Python MCP 连接发射器不再读取旧版 `mcp_servers` 配置密钥，运行时已拒绝该密钥
* **Breaking (`cli`)**：被忽略的 `mda evals init [TASK_NAME]` 位置，现在被拒绝。 `mda evals init` 在 mda 0.4.0 到 0.5.3 编写的 Harbor 作业配置上也失败，并说明如何重新生成它们。 (#926)

## 修复* 验证触发器 `identity_context` 脱离事件循环 (`pypi`) (#1004) (#1042)
* 通过重新加载扩展而不是重新安装来清除陈旧的 Stagehand 声明 (`browser`) (#1085) (#1121)
* 为 mda dev 盒子提供稳定的名称 (`sandbox`) (#1110)
* 将 LangSmith 代理地址变量保留在部署机密之外 (`deploy`) (#1112)
* 捆绑时删除运行时的 uv 源 (`cli`) (#1109)
* 使用查询字符串识别托管工具 MCP URL (#1092)
* 将推理块排除在频道回复之外 (`channels`) (#1094)
* 将拒绝的 LangSmith API 密钥报告为身份验证失败 (`cli`) (#978)
* 通过一个打开的文件查看并读取频道图标(`runtime`)
* 根据签名主体验证 Slack actor (`channels`) (#1059)
* 向通道报告计划运行错误 (`channels`) (#1089)
* 记录通道运行输入被拒绝的原因 (`channels`) (#1070)
* 从新的 Slack 线程继续计划运行的线程 (`mda`) (#1019)
* 回退到 LANGCHAIN_API_KEY 获取部署密钥 (`runtime`) (#1057)
* 命名本地代理连接变量，以便 shell 保留它们 (`connections`) (#824)
* 读取`subagents=[...]` (`mda`) 中的同步子代理传播 (#941)

**0.9.5**

## 0.9.5

**发布时间：** 2026-10-24

## 特点* 使用客户应用程序设置自托管 Slack 通道 (`mda`) (#937)

## 变化

* 将显式连接目标与本地代理构建分离（#683）。使用空或通配符命名空间存储来自普通用户的 API 请求现在返回 403
* 通过 OTLP 将运行时日志发送到 Datadog (`runtime`) (#907)
* 按阶段跟踪 `deploy` 和 `dev` 命令 (`cli`) (#946)

## 修复

* 修复 BYOC 部署上的连接身份验证 (#984)
* 写入只读 Context Hub 安装时返回工具错误 (`runtime`) (#876)
* 将 instructions.md 挂载视为代理文件工具中的文件 (`runtime`) (#875)
* 使用权威的 LangSmith 仪表板 URL (`cli`) (#993)
* 在烘焙 docker_image 沙箱时尊重 fs_capacity_bytes (`cli`) (#979)
* 指南首先会遇到缺失的模型密钥和错误的目录 (`cli`) (#982)
* 在烘焙构建器沙箱名称中散列长部署名称 (`mda`) (#983)
* 跟踪 mda dev 运行到代理的本地环境 (`mda`) (#952)

**0.9.4**

## 0.9.4

**发布时间：** 2026-10-20

## 特点

* 将失败的子 stderr 报告为错误堆栈跟踪 (`mda`) (#902)
* 通过 OTLP 将 CLI 日志发送到 Datadog (`mda`) (#886)

## 修复* 禁止 MCP 导入 beta 警告 (`python`) (#940)
* 取消时删除每个集成作业自己的部署 (`ci`) (#866)
* 从构建中删除其他包管理器的锁定文件 (`mda`) (#919)
* 写入未挂载的内存层失败而不是删除它们 (`memory`) (#745)

**0.9.3**

## 0.9.3

**发布时间：** 2026-10-17

## 特点

* **cli、npm、pypi**：每次调用的人机交互批准 (`HumanInTheLoopMiddleware(interrupt_mode="per_call")`) 端到端工作。 `mda chat` 一次检查一个工具调用，在其 `response_schema` 中提供决策，并可以编辑该工具的参数或答案。触发通道`run.interrupted`事件携带每个中断的`response_schema`。 `mda dev` 需要 `langgraph-api` 0.16 或更高版本。 (#710)
* 在本地服务器上的`mda dev`中配置`schedules/`，并使用`--no-schedules`选择退出（`cli`、`npm`、`pypi`）(#825)

## 修复* 从环境变量中读取计划限制 (`schedules`) (#862)
* 发送运行时事件的跟踪项目 (`channels`) (#748)
* 每个所有者的运行时间安排上限 (`schedules`) (#840)
* 在 `mda dev` 横幅中显示每个计划的 cron 表达式，而不是 `(?)` (`cli`) (#825)
* 当部署从未命名工作区时，已部署代理中的连接不再因 `LANGSMITH_WORKSPACE_ID is not set` 失败：运行时回退到每个托管修订版上的 `LANGSMITH_TENANT_ID` LangSmith 设置。设置后`LANGSMITH_WORKSPACE_ID`仍然获胜（`npm`，`pypi`）（#905）
* 处理自托管运行时挂载和凭证 (`channels`) (#901)
* 中断 \_meta 中列出的部分工具包的凭据 (`connectors`) (#889)
* 保留自托管触发器 API 基本路径 (`channels`) (#887)
* 需要 langgraph-cli 0.4.36 (`mda`) (#882)
* 在结帐的 langgraph-api 上运行 Python 代理 (`local-stack`) (#883)
* 为 mda dev 提供自己的构建目录 (`mda`) (#850)
* 在开发重建过程中保留 Python 发出站点 (`mda`) (#849)
* 通过 API 前缀 (`mda`) 路由自托管通道设置 (#845)
* 缓存、重试并保留 503 以进行 LangSmith 密钥验证 (`auth`) (#853)
* 使用 Responses API 来部署 TypeScript 固定装置 (`test`) (#857)* 清理泄露的 dockerbase/sourcebase 烘焙快照 (`mda`) (#829)
* 当通道建立失败时显示触发服务器的原因 (`mda`) (#841)
* 通过 API 前缀 (`mda`) 路由自托管代理身份验证 (#842)
* 将 Slack 消息附件和块传递给代理 (`channels`) (#836)
* 路由自托管沙箱运行时调用 (`mda`) (#844)
* 识别 LangSmith 工具包 URL (`mcp`) (#847)
* 重试部署状态轮询错误 (`mda`) (#843)
* 让本地堆栈在没有 --push-to 的情况下部署 (`mda`) (#838)

**0.9.2**

## 0.9.2

**发布时间：** 2026-10-14

## 特点* **`setup.sh` 用于动态代理**（`cli`、`npm`、`pypi`）。现在，即使没有沙箱声明，动态代理的 `sandbox/setup.sh` 也会在默认映像上进行部署。当工厂没有设置基础或声明的基础时，工厂选择的沙箱会克隆该配方。选择不同碱基的运行会失败并出现错误，因为 `setup.sh` 从未在其上烘焙过
* 添加对 Agent Auth 用户范围机密的支持 (`connectors`)
* 构建并推送用于自托管部署的镜像 (`mda`) (#790)
* 支持动态代理工厂的 setup.sh (`sandbox`) (#755)
* 包含来自项目外部的本地包 (`mda`) (#802)
* 在部署状态中显示本地堆栈启动错误 (`tools`) (#821)
* LangSmith 托管工具 (`connectors`) 中断 API 密钥凭证 (#779)

## 变化* 报告本地堆栈准备失败，无需等待构建 (#822)
* 使用一名候选助手解决工具链程序 (`mda`) (#812)
* 为供应商的 TS 运行时重用 copy_dir_recursive (`mda`) (#813)
* 删除无法访问的计划输入分支并覆盖计划验证 (`mda`) (#815)
* 在连接器和通道之间共享插件模块发现 (`mda`) (#808)
* 在交付和 Slack 传输中使用共享通道类型 (`pypi`) (#807)
* 将 Python 代理名称类型反序列化为枚举 (`mda`) (#811)
* 重用 LangSmith 客户端助手 (`mda`) (#814)
* 使用 oxc 助手作为导入属性和导出名称 (`mda`) (#816)
* 对静态数组元素重用 json_expression (`mda`) (#817)
* 使用 vitest allTests 并删除辅助函数 (`integration-tests`) (#805)
* 使用 mda_channel 作为入口上下文 (`mda`) (#754)

## 修复* 将 mda 的 /api-host 部署调用路由到模拟主机 (`local-stack`) (#823)
* 将 Context Hub 存储库链接到其代理 (`mda`) (#819)
* 在 eval 来源中将失败的 git 状态视为脏 (`mda`) (#809)
* 拒绝格式错误的计划交付目的地 (`mda`) (#804)
* 在记录的 run() 错误中报告超时 (`local-stack`) (#806)
* 停止 `mda logs -f` 重印共享时间戳的行 (`mda`) (#810)
* 以与 Python 相同的方式报告无效的计划时区 (`mda`) (#803)
* 独立路由自托管 API (`mda`) (#781)
* 单独安装供应商的 Python 运行时 (`mda`) (#795)
* 保留自托管身份验证 API 前缀 (`mda`) (#797)
* 链接自托管部署仪表板 (`mda`) (#793)
* 在本地尊重 N_JOBS_PER_WORKER (`dev`) (#796)
* 清理剩余的 `--dockerbase-` / `--sourcebase-` 在部署、开发和删除时烘焙快照 (`cli`)

**0.9.1**

## 0.9.1

**发布时间：** 2026-10-13

## 特点* 丰富 CLI 和运行时归因元数据 (`telemetry`) (#743)
* 接受 JWKS 密钥选择的任何 JOSE 非对称算法 (`channels`) (#772)
* 让本地工作室应答通道的中断 (`tools`) (#770)
* 本地堆栈服务器来源、引用获取和医生警告 (`tools`) (#760)
* 添加本地 LangSmith 堆栈以实现快速 mda 部署循环 (`tools`) (#742)
* 在托管运行时公开计划 (`schedules`) (#719)
* 支持 crons 上的用户上下文 (`schedules`) (#740)

## 变化

* 更快的需求发出——安装一次，跨版本保留，本地 tsx (`deploy`) (#721)
* 使用LangChain-生态系统类型代替本地副本 (`runtime`) (#762)
* 重用 LangChain 消息内容类型 (`channels`) (#734)

## 修复* **动态沙箱身份**（`npm`，`pypi`）。动态沙箱选择现在仅从图像和框形状选项派生沙箱标识（`snapshotId`、`snapshotName`、`dockerImage`、`registry.url`、`vCpus`、`memBytes`、`fsCapacityBytes`、`mountConfig.mounts`​​）。轮换代理密钥或更改 `defaultTimeout` / `idleTtlSeconds` 会重用线程的现有沙箱； `idleTtlSeconds` 和 `defaultTimeout` 等生命周期选项仅适用于新沙箱
* **0.9.0 沙盒采用**（`npm`、`pypi`）。升级时采用 0.9.0 根据先前身份公式创建的实时沙箱。在 0.9.0 上启动的线程保留 0.9.0 身份。即使在升级之后，更改此类线程的任何沙箱选项也会启动新的沙箱。等到这些沙箱闲置后再更改选项。此兼容性查找计划在 0.10 中删除
* **过时的代理规则**（`npm`、`pypi`）。每次运行在其第一个沙箱命令之前设置其所需的代理配置，包括当 `proxyConfig` 不存在时的空规则。更新失败会阻止该命令；稍后尝试重试。这需要主机支持`PATCH /v2/sandboxes/boxes/{name}`，包括没有代理规则的沙箱
* 仅通过快照 ID 启动 docker-base 烘焙构建器 (`cli`) (#759)* 省略 TypeScript 从部署存档中发出 node_modules (`cli`) (#768)
* 重用代理身份验证 HTTP 连接 (`mda-py`) (#746)
* 在秘密和生命周期变化中保持沙箱身份稳定 (`sandbox`) (#741)
* 使用LangGraph API 0.16.0rc5 (`cli`) (#738)
* 无需重放操作即可恢复已删除的沙箱 (`mda`) (#731)
* 支持动态快照选择 (`sandbox`) (#724)

**0.9.0**

## 0.9.0

**发布时间：** 2026-10-07

## 特点

* **运行时调度 SDK** (`npm`、`pypi`)。使用工具或中间件中的`schedules`来创建、列出、获取、更新和删除用户拥有或代理拥有的时间表。使用 `cron` 进行重复运行，或使用 `at` 进行单次运行。选择一个新的或现有的线程；从通道创建的计划会在那里发送回复并在重新部署后继续存在。计划运行无法创建更多计划
* **每次运行图工厂** (`npm`、`pypi`、`cli`)。导出返回 `defineDeepAgent(...)` / `define_deep_agent(...)` 的同步或异步 `agent(runtime)` 工厂。为每次运行选择模型、工具、中间件、指令、技能、MCP 服务器、沙箱和内存。工厂收到`ManagedServerRuntime`，还支持无需主动运行的图形检查。静态代理定义仍然受支持* **Slack 批处理文件上传** (`npm`、`pypi`)。按照提供的顺序，使用 `upload_files(paths)` 将多个工作区文件作为一批附件发送。这需要一个托管沙箱
* 当通道运行接收到入站 Slack 消息时，使用表情符号对其做出反应，因此发送者知道在代理有任何话要说之前就已经看到了该消息。默认为固定的`eyes`；通过 `reactions: false` 将其关闭，使用该表情符号的另一个短名称，或者为每条消息选择一个函数（`npm`，`pypi`）。从回调中返回 `null` (TypeScript) 或 `None` (Python) 以跳过一条消息的反应

## 变化* **npm、pypi**：内存 `allow` 回调已弃用。改为使用 `defineMemory(...)` / `define_memory(...)` 选择代理工厂中的内存。根内存声明仍然是后备方案；工厂选择的内存不能包含 `allow` 回调
* **npm、pypi、break**：通道工具、中间件和工厂从 `runtime.channel` 读取交付。在 Python 中将 `runtime.context.channel["event"]` 替换为 `runtime.channel.event`，在 TypeScript 中将 `runtime.context.channel.event` 替换为 `runtime.channel.event`。从 `runtime.channel.raw_event` (Python) 或 `runtime.channel.rawEvent` (TypeScript) 读取提供程序数据。 Python通道上下文是`None`； TypeScript 工具和工厂上下文是`undefined`，本机中间件上下文是空的。回复目标私密；使用`runtime.channel.post`发送回复。直接 API 上下文和验证保持不变。参见[Channels](/langsmith/javascript/managed-agents-channels)
* **npm，破坏**：TypeScript MCP 连接器在 `@langchain/mcp-adapters` 2.x 上运行：`defineMcp` 采用 `servers` 和 `transport`（不是 `mcpServers` 和 `type`），工具结果使用 LangChain 内容块，现代服务器可以暂停运行以询问用户输入。请参阅 [MCP connectors](/langsmith/javascript/managed-agents-mcp-connectors) 和适配器的 [2.0.0 changelog](https://github.com/langchain-ai/langchainjs/blob/main/libs/langchain-mcp-adapters/CHANGELOG.md#200) (#645)

**0.8.6**

## 0.8.6

**发布时间：** 2026-10-06

## 特点

* 通过 --agent-environment 标志来部署和删除 CLI (`CLI`) (#686)
* 添加部署 --yes 以确认首次部署覆盖无人值守 (`mda`) (#688)

## 变化* `mda chat` 不再需要运行开发服务器。它会重用一个，否则会启动自己的会话，记录到`.mda/dev-server.log`。自己运行 `mda dev` 以将其输出保留在视图中 - 聊天附加到它 (`cli`)
* 当 mda 聊天找不到任何内容时启动开发服务器 (#654)

## 修复

* 当手表重建需要缺少 LangSmith 密钥时发出警告 (`dev`) (#695)
* 在 SIGTERM 和 SIGHUP 上停止拥有的子进程 (`mda`) (#689)

**0.8.4**

## 0.8.4

**发布时间：** 2026-10-01

## 修复

* 降低 pydantic 地板，以便 Fireworks 部署解析 (`pypi`) (#655)

**0.8.3**

## 0.8.3

**发布时间：** 2026-09-26

## 特点

* 添加 mda 聊天终端客户端 (`cli`) (#601)

## 修复

* 从打包的 npm 元数据中完成 (`release`) (#636)
* 在构建期间捕获不支持的代理设置 (`mda`) (#628)

**0.8.2**

## 0.8.2

**发布时间：** 2026-09-25

## 修复

* 使用静态 musl 二进制文件支持旧版 Linux 系统 (`cli`) (#627)
* 明确用户内存的 PAT 要求 (`dev`) (#629)

**0.8.1**

## 0.8.1

**发布时间：** 2026-09-24

## 修复

* 允许请求的客户端凭据范围 (`auth`) (#619)
* 停止隔离的开发服务器进程 (`tests`) (#621)

**0.8.0**

## 0.8.0**发布时间：** 2026-09-24

## 特点

* **代理和用户内存** (`npm`、`pypi`、`cli`)。将共享代理内存和私有用户内存声明为单独的 Context Hub 层。每层都支持同步或异步`allow(context)`策略。请参阅下面的迁移说明
* **沙盒文件 API** (`npm`、`pypi`)。编写的工具和中间件可以使用`runtime.backend`列出、读取、写入、编辑、搜索、上传和下载托管沙箱中的文件。二进制传输在 TypeScript 中使用 `uploadFiles` / `downloadFiles`，在 Python 中使用 `upload_files` / `download_files`。当没有声明沙箱时，后端不存在；它不会暴露 Context Hub 内存或技能
* **Python 部署版本** (`cli`、`pypi`)。在 `pyproject.toml` 中设置 `[tool.mda].python-version`，或使用 `MDA_PYTHON_VERSION` 覆盖它，以选择 Python 3.11–3.14 作为部署映像。如果没有显式设置，MDA 将选择 `requires-python` 允许的最新支持版本。此设置不会更改本地或沙箱解释器* **HTTP 通道** (`npm`、`pypi`、`cli`)。使用 `channels.http` 定义 Webhook 适配器。验证请求、解码 JSON、形成数据、文本或字节，并可选择通过适配器发送回复。验证和解析各自接收一个单独可读的请求主体。部署输出列出了 Webhook URL。失败的运行可以发送默认错误回复或使用可选的错误回调
* **代理拥有的及时响应**（`npm`、`pypi`）。接受应用程序发布的提示的`user_prompt_response`通道事件。将中断响应与 `INTERRUPT_CORRELATION_KEY` 和 `correlation_id` 匹配。如果没有相关 ID，响应将恢复唯一待处理的中断，或者如果没有待处理的中断，则开始新一轮。多个挂起的中断需要完全匹配
* **Slack 文件传输** (`npm`、`pypi`)。将传入的文件保存在`/workspace/attachments/`下，并使用`attach_file(path)`发送完成的工作区文件。这需要一个托管沙箱。运行时还会检查有限数量的线程历史记录页面中的附件并重用已保存的文件。历史记录访​​问需要机器人的对话历史记录范围。文件在 OAuth 中断之前保存，以便在运行恢复时它们仍然可用* **OAuth 客户端凭据** (`cli`)。使用 `mda connections create --grant-type client_credentials` 创建代理拥有的连接。 MDA 无需浏览器授权流程即可获取托管部署的令牌
* **沙箱代理标头中的连接**（`npm`、`pypi`）。直接使用代理身份验证连接引用，或在代理标头配置中使用 `bearer` 或 `basic` 包装它们。 MDA 在每个命令之前解析凭据并更新更改的值。缺少的用户授权使用现有的授权中断流程。在一个线程中运行共享代理配置；长时间运行的命令在执行期间不会接收令牌刷新
* **自定义 OAuth 令牌标头和 Stripe 链接** (`cli`)。对于需要令牌和撤销请求标头的提供商，将 `--token-request-header KEY=VALUE` 传递到 `mda connections create`。将 Stripe Link OAuth 服务添加到连接目录
* **LangSmith 托管工具**（`npm`、`pypi`）。通过 `defineMcp` / `define_mcp` 连接到托管 MCP 服务器，包括并行搜索。 MDA 提供可信的呼叫者身份和LangSmith 身份验证。托管 OAuth 工具使用现有的授权中断流程。 API密钥工具要求调用者连接LangSmith工具中的密钥* **运行完成遥测**（`npm`、`pypi`）。通过共享遥测客户端和 PostHog 传输报告来自两个运行时的 `run_completed` 事件。设置 `MDA_TELEMETRY_DISABLED=1` 或 `DO_NOT_TRACK=1` 以禁用遥测

## 变化

* 直接 API 运行使用创作的上下文架构。托管通道运行使用 MDA 的通道架构，并在 `runtime.context.channel` 中提供传送数据和经过验证的回复目标。处理这两个源的工具和内存策略必须支持这两种上下文形状。通过代理服务器的`context`输入提供运行上下文
* 使用 `runtime.channel` 作为通道名称、提供程序、规范化事件、可选的原始提供程序事件和可选的 `post` 函数。可信呼叫者信息保留在`runtime.serverInfo`（Python 中为`server_info`）
* 为每条传出消息指定一个明确的 `type`：在 TypeScript 中使用 `post({ type: "content", content: "..." })` 或 `post({ type: "native", native: { ... } })`。在 Python 字典中使用相同的消息字段。本机 JSON 需要支持它的适配器。内置Slack`post`通过Trigger发送文本；使用`attach_file`进行文件传送* 频道帖子使用经过验证的回复目标。删除通道`update`、功能、目标覆盖和最终发布选项的使用。帖子发送附加消息；最终代理回复仍然是自动代理：memoryLayer()，用户：memoryLayer()，
* 忽略的图层被禁用。代理内存在 `/memories/agent/` 的部署中共享。用户内存需要身份声明和受信任的人，并将该人的 Context Hub 存储库挂载在 `/memories/user/`
* 默认用户策略允许托管 Slack 一对一 DM。其他来源（包括直接 API 运行）需要明确的 `allow(context)` 策略。策略无法将用户内存授予服务主体或选择其他人的内存。无论运行策略如何，Studio 用户都可以检查内存
* 每次运行（包括恢复）在内存安装之前运行一次策略。被拒绝的层既不贡献其安装也不贡献其热内存。检查不调用政策
* 热内存每次运行加载一次并注入到每个模型调用中。它不保存在线程状态中。部署保留现有内存，并且丢失的热文件将保持为空，直到第一次写入* 仍然支持基于旧对象的 `scope` 声明，包括用户 `id` 断言。不要将它们与命名图层组合。字符串范围被拒绝。生成的`MemoryConfig`使用版本`2`和`scope`而不是`slices`
* 图工厂为每次运行选择上下文和内存访问。 Native Node Agent Server 必须将运行的上下文传递给工厂。托管编译器的直接用户必须为每次执行构建一个新的图表
* 版本 0.8 (#623)
* 添加 OAuth 客户端凭据连接 (#598)

## 修复

* 解析`mda dev`期间LangSmith托管工具的本地调用者身份（`npm`、`pypi`）
* 接受连接名称中的斜杠（`npm`、`pypi`）
* 将 OAuth 令牌标头值保留在 CLI 错误输出之外 (`cli`)

**0.7.4**

## 0.7.4

**发布时间：** 2026-09-22

## 修复

* 返回缺少凭证门调用者的登录指南 (`mda`) (#565)

**0.7.3**

## 0.7.3

**发布时间：** 2026-09-16

## 特点

* 为 mda python + ts 添加 lmt \[关闭 TI-48] (`mda`) (#551)
* 命名部署目标并提前链接它 (`cli`) (#544)
* 打开预填的激活页面 (`cli`) (#463)

## 变化* 较早的 Surface 部署元数据 (#544)
* 恢复“feat(mda)：为 mda python + ts 添加 lmt \[关闭 TI-48] (#551)”(#555)
* 现代化 TypeScript 依赖项并修复尖锐 (`deps`) (#541)

## 修复

* 删除 MDA 的默认递归限制 (`runtime`) (#564)
* 解释初始化语言选择 (`cli`) (#554)
* 修复 GitHub 准备身份验证和 Context Hub 路由 (`mda`) (#523)
* 限制 OpenWiki 合并检查 wiki 更新 (#532)

**0.7.2**

## 0.7.2

**发布时间：** 2026-09-10

## 变化

* 在评估试验中安装项目的技能 (#527)

## 修复

* 直接模型需要本地提供商密钥 (`mda`) (#529)
* 对本地运行使用单独的跟踪项目 (#530)
* 在 CI 之后合并 OpenWiki 更新 (#524)

**0.7.1**

## 0.7.1

**发布时间：** 2026-09-10

## 修复

* 指导 Slack 回复的 Markdown 链接格式 (`channels`) (#518)
* 检测服务器注入的 Studio 主体 (`runtime`) (#510)
* 等待 npm 注册表传播 (`release`) (#511)

**0.7.0**

## 0.7.0

**发布时间：** 2026-09-08

## 特点* 在连接创建期间授权代理 OAuth (`mda`) (#493)
* 解决 mda dev 中的用户 OAuth 授权 (`connections`) (#500)
* 转发--隧道到 LangGraph 开发服务器 (`dev`) (#470)
* 扩展编译后的OAuth服务目录并完善`--help`文档(`connections`) (#490)
* 添加 --mcp 用于显式 DCR 创建 (`connections`) (#488)
* 从用户拥有的连接器插头推断 MCP DCR (`connections`) (#485)
* 为平台运行的 GitHub 构建添加 `mda prepare` (`cli`) (#489)
* 在没有 OAuth 提供商的情况下拒绝用户凭据 (`deploy`) (#447)
* 解析来自 env 的本地代理机密 (`credentials`) (#445)
* `mda dev`期间提示LangSmith登录 (`cli`) (#397)
* 在开发中显示文字标记介绍并删除 (`cli`) (#443)
* 在 serverInfo.user 上公开调用者而不是身份 (`runtime`) (#400)
* 添加代理身份验证凭证客户端 (`cli`) (#419)
* 时间表通过通道服务器\[关闭TI-20] (`mda`) (#413)
* 报告失败命令的有限错误类别 (`cli`) (#406)

## 变化* TypeScript：`tools/mcp.ts`导出`const mcp = defineMcp({ servers: { … } })`
* Python：`tools/mcp.py`定义`mcp = define_mcp(servers={…})`
* `connectors.mcp(...)` 仍然是已弃用的别名，并将在 `0.8.0` 中删除。旧项目 `connectors/` 目录和 `connector` 导出仍然可用，但在 `0.7.x` 期间会出现警告
* `runtime.identity?.user.id` 变为 `runtime.serverInfo?.principal?.id`（PyPI 上的`runtime.server_info.principal.id`）
* `identity.user.kind` 变为 `principal.kind`，并与 `"person"` 和 `"service"` 一起获得 `"channel"` 变体
* `identity.user.email` 和 `identity.groups` 折叠成 `principal.claims` 作为 `claims.email` 和 `claims.groups`。读取组必须移动的授权检查。无论部署是否映射声明，两者都会被标准化，因此，即使 IdP 发送了分隔字符串，`claims.groups` 也始终是一个字符串数组，并且无法标准化的值将被丢弃，而不是以类型承诺的名称传递
* `identity.source` 变为 `serverInfo.source`（`provider` 加上可选的 `threadId` / `thread_id`），从受信任的入口标记解析。不再需要阅读`serverInfo.user.mda_source_provider`
* 当平台未提供 id 时，`serverInfo.assistantId` / `graphId` 和 `subject.agent_id` 不存在，而不是报告为空字符串
* 新导出类型：`Principal`、`PrincipalClaims`、`Subject`、`Link`、`IdentitySource`、`PrincipalEnvelope`和`ManagedServerInfo`。 `principalEnvelopeFromServerInfo` 重新组装 Agent Auth 铸币厂的电汇信封* `RuntimeIdentity` 未更改，仍然描述 HTTP 连接器路由处理程序从 `resolveRequestIdentity` 接收的内容
* 将connectors.mcp 替换为defineMcp (`authoring`) (#483)
* 使用正确的 LangSmith 网关链接更新自述文件 (#486)
* 删除 mda 连接检查 (`connections`) (#499)
* 标准化静态命令输出 (`cli`) (#476)
* 复数资源命令 (`cli`) (#471)
* 删除 --client-secret-env 并将秘密读取提取到模块中 (#465)
* 添加 Python 工作区范围的连接运行时 (#454)
* 添加 OAuth 连接创建、检查和部署门 (#453)
* 添加工作区范围的连接运行时 (TypeScript) (#451)
* 添加工作区范围的 mda 连接 CLI（不透明）(#450)

## 修复* 明确自动 Slack 回复 (`channels`) (#508)
* 解释缺失的工作区连接 (`channels`) (#494)
* 添加 x oauth 目录条目并显示范围 (`connections`) (#484)
* Mda 连接列表显示工作区范围的连接，而不是部署范围的连接 (`connections`) (#491)
* 让 Studio 读取和搜索通道拥有的线程 (`runtime`) (#482)
* 引用 Agent Auth 问题+商店错误中的 json 提示 (`connections`) (#481)
* 通过对话和部署来确定通道线程和代理机密的范围 (`connections`) (#477)
* 在入口运行时标记触发器identity_context主体(`channels`)(#474)
* 通过所有者连接解决用户授权问题 (`connections`) (#472)
* 删除 --app，重命名秘密标志，打印 OAuth 重定向 URI (`connections`) (#478)
* 使用 LANGCHAIN_ENDPOINT 在云端进行代理身份验证 (`connections`) (#469)
* 当计划协调失败时发出警告而不是失败 (`deploy`) (#446)
* 说出嵌套的 Agent Auth 凭证形状 (`connections`) (#466)
* 使用事件标识进行操作 (`channels`) (#442)
* 将部署 URL 保持在一行上 (`deploy`) (#464)
* 停止在托管身份验证中取消 Studio 主体的作用域 (`runtime`) (#427)
* 默认拒绝未处理的 LangGraph 身份验证资源 (`runtime`) (#426)* 在删除部署之前清除 crons (`delete`) (#430)
* 在 CLI 指导中说出项目的语言 (`cli`) (#429)
* Cap 连接器事件主体为 1 MiB (`runtime`) (#416)
* 需要匹配 CORS 方案才能获得认证来源 (`runtime`) (#415)
* 在重新创建计划之前删除过时的 cron (`deploy`) (#410)

**0.6.1**

## 0.6.1

**发布时间：** 2026-08-26

## 特点

* 在 Ctrl-C 上报告长时间运行的命令完成情况 (`cli`) (#403)
* 添加 PostHog 遥测和完成报告 (`cli`) (#378)
* 添加匿名安装身份和分析选择退出门 (`cli`) (#395)

## 修复

* 0.6 升级后重新连接 0.5.x 线程沙箱 (`sandbox`) (#404)
* 使用 LC 调色板和圆点作为 Slack 图标 (`cli`) (#396)
* 在初始化期间接受旧版 LangSmith 密钥 (`sdk`) (#399)
* 使用与 init 相同的字标和版本启动 mda 部署 (`cli`) (#385)
* 使用公共频道术语 (`channels`) (#393)

**0.6.0**

## 0.6.0

**发布时间：** 2026-08-24

## 特点* 根据应用程序名称生成 Slack 图标 (`cli`) (#381)
* 添加 Slack 应用背景颜色 \[CLOSES AB-000] (`fleet`) (#379)
* 记录触发通道流量 (`channels`) (#369)
* 支持自定义 Slack 频道图标 (`mda`) (#372)
* 来自 mda init --channel 的 Scaffold Slack (`cli`) (#371)
* 当使用通道/代替通道/时发出警告 (`cli`) (#370)
* 标准化引导输出序列 (`cli`) (#373)
* 使用 mrkdwn 引导松弛响应 (`sdk`) (#365)
* 定义分析事件合约 (`cli`) (#359)
* 添加 Slack 通道初始化命令 (`cli`) (#364)
* 添加 Harbor 评估工作流程 (`evals`) (#351)
* 使用 User-Agent 识别 HTTP 请求 (`cli`) (#357)
* 原型触发支持的 Slack 通道 \[关闭 LSD-1857] (`sdk`) (#348)
* 在部署时将 setup.sh 烘焙到配方快照中 (`sandbox`) (#339)
* 引入交互式初始化模式 (`cli`) (#349)

## 变化

* 更新 npm 依赖项 (`security`) (#368)
* 将 LangGraph API 镜像固定到稳定版 0.12.6 (#350)
* 删除 LANGSMITH_GATEWAY_API_KEY 预检要求 (#347)

## 修复* 当组织禁用沙箱时部署失败 (`cli`) (#391)
* 使 Slack 应用元数据成为可选 (`channels`) (#390)
* 在 run.interrupted 上发送中断信封 (`channels`) (#383)
* 发出run.interrupted并接受interrupt_resume (`channels`) (#380)
* 跳过沙箱仍然使用的配方快照 (`cli`) (#377)
* 标准化创作的助手 ID (`sdk`) (#376)
* 暂停部署以进行 Slack 授权 (`fleet`) (#366)
* 避免冗余的 Python 开发重新加载 (`cli`) (#358)
* 显示特定于安装的文档链接 (`cli`) (#362)
* 需要网关提供商密钥 (`sdk`) (#352)
* 改善 Slack 通道缺失错误 (`cli`) (#346)
* 同步 Python 锁文件元数据 (`release`) (#345)

**0.5.3**

## 0.5.3

**发布时间：** 2026-08-18

## 特点* **npm**：通过包 `"types"` 条目 (`types/markdown-md.d.ts`) 发送环境 `*.md` 类型，因此 `import prompt from "./file.md" with { type: "text" }` 无需项目本地 `declare module "*.md"` 类型检查（匹配 MDA 的编译时文本模块内联，用于计划提示和类似内容）
* 当组织缺乏权利时追加销售计划升级 (`deploy`) (#274)
* 改善 mda init 入门体验 [关闭 LSD-1863] (`cli`) (#338)
* 支持LangSmith网关提供商（`models`）（#336）
* 删除凭据创作和运行时覆盖 (`identity`) (#322)
* 为文本模块导入提供环境 \*.md 类型 (`npm`) (#306)
* 在 mda dev 中观看项目源并重新加载 (`cli`) (#300)

## 变化* **cli，破坏**：`mda deploy` 不再从进程环境中读取部署机密。提供者密钥、网关密钥、入口密钥或连接器/通道密钥现在仅从项目 `.env` 或 LangSmith 工作区密钥中获取。以前，在 shell 中导出的值被复制并作为持久部署机密上传，因此在 shell 配置文件中为不相关的本地工作设置的 `OPENAI_API_KEY` 会默默地成为部署上的长期凭据材料。依赖 shell 的部署现在会在指导下失败；将密钥移至 `.env` 或将其添加到“设置”→“工作区”→“秘密”下
* 删除剩余的自定义凭据创作和运行时覆盖：`defineIdentity` / `define_identity` 拒绝 `credentials`，`credentials` 命名空间 (`credentials.github`) 已消失，工具不再接收 `runtime.credentials`。在编写的工具（`npm`、`pypi`）中使用环境令牌（例如`GITHUB_TOKEN`）
* **cli**：仅内联 `with { type: "text" }` 文本模块导入。不再接受未记录的 `type: "markdown"` 别名* 删除该表面后删除 Connect-with-X 残留物（`npm`、`pypi`、`cli`）： - 删除 `/identity/{provider}/callback` 身份验证绕过和 `/identity` CORS 白名单（不保留身份 HTTP 路由）。 - 停止注入或记录`MDA_GUEST_SIGNING_KEY`（OAuth `state`签名没有剩余的读者）。 - 保留 `mda_github_credentials` 存储 ACL（不保留 Connect 编写器；剩余的令牌在清理之前必须保持不可读）。 - 删除仅针对每个用户 Hub 根目录存在的空 `repoPrefix` 安装分支。 - 停止供应不存在的 `./evals` 包导出并停止注入未使用的 `uuid` TypeScript 依赖项。 - 删除孤立的 Python 提取器（`name.py`、`ingress.py`）并刷新 README、init 支架和示例中的 Connect/per-user 内存措辞
* **集成测试**：恢复`COVERAGE.md`，重新启用`channels-skip-non-exports.standalone.test.ts`，并删除没有测试引用的未使用的`evals/scaffold/{contracts,harbor-custom,identity,overlays}`树
* Guard Context Hub 在部署期间进行编辑 (#257)
* 停止从进程环境中读取部署机密 (`cli`) (#340)
* 更新 nanoid 至 3.3.18 (`deps`) (#308)

## 修复* 在 Python HTTP/SSE MCP 连接器上尊重 `default_tool_timeout`，而不是将其转发到适配器会话构造函数并导致 `mda dev` (`pypi`) 崩溃。现在，两个运行时中都拒绝非正超时（`npm`、`pypi`）
* 默认开发跟踪辅助项目 (`cli`) (#337)
* 省略冗余的当前目录路径 (`cli`) (#328)
* 需要 JWKS 代币的受众 (`identity`) (#324)
* 使用 Python 连接器的 venv 项目发出 (`cli`) (#315)
* 保持 Slack 清单 URL 可选 (`sdk`) (#319)
* 假设 Slack 清单模板已创建 (`cli`) (#316)
* 阻止 HTTP MCP 在 default_tool_timeout 时崩溃 (`pypi`) (#317)
* Float TypeScript LangChain 依赖项 (`compile`) (#271)
* 使用 uv 进行 Python 部署，发出 \[关闭 LSD-1814] (#299)

**0.5.2**

## 0.5.2

**发布时间：** 2026-08-11

## 变化

* 修复 Python 沙箱超时序列化 (#292)

**0.5.1**

## 0.5.1

**发布时间：** 2026-08-08

## 特点

* 恢复 MCP 连接器 (#262)

## 变化

* 更新 python 依赖 (#283)

**0.5.0**

## 0.5.0

**发布时间：** 2026-08-07

## 特点* `auth.langsmithApiKey()` / `auth.langsmith_api_key()` 显式启用 `x-api-key` 入口，同时保留 MDA 的线程和存储授权回调。托管运行时根据平台拥有的LangSmith身份验证端点验证密钥，强制部署租户，并将接受的密钥映射到范围内的服务身份（`npm`、`pypi`、`cli`）
* 身份声明现在需要明确的 `auth` 选择。 `mda init` 脚手架 LangSmith 两种语言默认 API 密钥认证；无参数 `defineIdentity()` / `define_identity()` 声明在创作和编译期间失败（`npm`、`pypi`、`cli`）
* `mda init <name> --gateway` 搭建了一个在 LangSmith 网关 (`cli`) 上运行的项目。代理文件在模型 LangSmith 主机上构建针对 `https://gateway.smith.langchain.com/v1` 的 OpenAI 兼容客户端，记入工作区的网关积分，并使用从 `LANGSMITH_GATEWAY_API_KEY` 读取的 LangSmith API 密钥进行身份验证 — `LANGSMITH_API_KEY` 被保留且永远不会到达部署，因此`.env` 是这两个名字下的种子选手。由于模型是构建的而不是命名为 `provider:model` 字符串，因此部署前无需提供程序密钥。与`--model`互斥* `mda deploy` 现在针对其代理在 LangSmith 网关 (`cli`) 上运行的项目预检 `LANGSMITH_GATEWAY_API_KEY`，与它已经预检模型提供者密钥的方式相同：仅当确认该密钥不存在于 `.env`、流程环境和 LangSmith 工作区时才被阻止秘密。之前有一个项目使用 `--gateway` 搭建，但没有干净地部署密钥集，并且在其第一条消息上因不透明网关 401 而失败
* `mda delete`（别名 `mda destroy`）拆解部署的 LangSmith 资源：部署、其跟踪项目、其 Context Hub 存储库（包括其下的每用户内存和旧子存储库）以及它创建的托管沙箱。删除前确认，除非通过`--yes` (`cli`)
* 托管沙箱现在命名为 `{deployment}--{digest}`，因此它们可以归因于创建它们的部署。 `mda deploy` 将部署名称作为 `MDA_DEPLOYMENT_NAME` (`cli`、`npm`、`pypi`) 传递给运行时
* `mda logs` 读取已部署代理的代理服务器日志。在终端中，它会一直流式传输，直到按下 Ctrl-C；通过管道或重定向它会打印最近的行（默认情况下为 1000，`--lines`）并退出。还支持 `--level`、`-f`/`--no-follow` 和 `--tenant-id` (`cli`)* 在终端中，`mda init` 提示缺少项目名称。添加 `--interactive` / `-i` 还提供了脚手架之后的编码代理切换。 `mda init <name>` 对于脚本和编码代理保持非交互式，默认完成打印特定于语言的快速入门和部署步骤 (`cli`)
* `mda init` 将项目的形状作为标志，因此编码代理或 CI 脚本可以在不回答提示的情况下构建特定项目：`--instructions`/`--instructions-file`（`-` 读取标准输入）用于`instructions.md`，`--scope <boundary>` 用于身份声明， `--model` 代表代理型号，`--no-sandbox`/`--no-evals` 将其省略。生成的自述文件描述了脚手架的内容 (`cli`)
* `identity.credentials` 接受由目标名称键入的映射，因此一次部署可以集成多个平台，而无需手写调度。每个条目都不断声明自己的 Connect-with-X 路由，而手写的包装器会隐藏该路由（`npm`、`pypi`）
* Connect-with-X 路由是从身份声明的其余部分推断出来的：当凭证链在用户范围的部署上读取用户令牌时为 GitHub，当在其中声明 Slack 通道时推断为 Slack。 `connect` 保留用于自定义提供商（`npm`、`pypi`）* Slack Events 使用 **自带 Slack 应用**：将 `SLACK_SIGNING_SECRET` 和 `SLACK_BOT_TOKEN` 放入 `.env`（通过 `SLACK_CHANNEL_REQUIRED_ENV` 部署预检），将 Slack 事件订阅指向 `/connectors/{name}/events`，并订阅由`on`。 Fleet/LangSmith 不再提供机器人应用程序；可选的创作`app`品牌包和部署拥有的秘密条消失了（`cli`，`npm`，`pypi`）
* 默认身份为LangSmith API key auth
* 添加`mda init --gateway` (`cli`) (#255)
* init 上的脚手架标识 (`cli`)
* 创建默认的 Slack 清单模板
* 添加 Slack 通道清单命令
* 在部署期间生成 Slack 应用清单
* 完全移除访客入口 (`identity`)
* 从公共创作界面中删除 auth.guest (`identity`)
* 在运行时状态内存指令，而不是在内存文件中（`memory`）
* 在`memory.{ts,py}`中声明持久内存，默认关闭(`memory`)
* 明确评估任务工作流程 (`cli`)
* 通过 Connect-with-Slack 个性化 Slack 事件 (`channels`)
* 作为 mda:slack 代理主体调用 Slack 事件 (`channels`)
* 将 Slack 事件放在channels.slack 上 (`channels`)
* 删除未使用的线程、分区和访问轴 (`identity`) (#220)
* 需要自带 Slack 应用程序密钥 (`slack`) (#218)* 需要确认资源冲突
* 从 MDA 中删除组织身份 (#213)
* 基于切片的用户和代理内存 (`identity`) (#210)
* 首次部署资源冲突时发出警告
* 通过 env 选择 langgraph-api 版本 (`cli`) (#198)
* 将 LANGSMITH_ENDPOINT 线程插入设备登录 (`cli`)
* 启用登录身份验证流程以进行部署和连接 (`cli`) (#191)
* 添加 OAuth 和工作区 API 密钥的 mda 连接 (`cli`) (#190)
* 添加舰队市场 MCP 桥和 LinkedIn Connect (`connectors`) (#189)
* 每个参与者连接 Google 并在 mda dev 中配置 Slack (`identity`) (#181)
* 将通道折叠到连接器中 (`connectors`) (#177)
* 通过LangSmith（`channels`）创建频道的Slack应用程序（#176）
* 实现每个 LangSmith 工具服务器集成 (`connectors`) (#175)
* 添加入门 TUI (`cli`) (#158)
* 添加 mda 日志并在部署时打印代理服务器 URL (`cli`) (#160)
* 添加 mda 删除并清理它创建的沙箱 (`cli`) (#159)

## 变化* `mda init` 现在默认支架所需的 `identity.ts` 或 `identity.py` 声明。 The redundant `--identity` flag is removed;它和之前退役的 `--scope` 标志都被拒绝 (`cli`)
* A first `mda deploy` now asks for confirmation before overwriting a same-name resource it does not own: a Context Hub repo created outside `mda deploy`, or a non-MDA LangSmith deployment. It fails closed in non-interactive terminals. Deploy-owned resources are recognized by the `managed-deepagents` repo tag and the deployment's Managed Deep Agent marker, so redeploys—and retries after a deploy that failed partway—are never prompted (`cli`)
* `mda deploy` now prints the Agent Server URL next to the dashboard link on success, so there is a URL to call without opening LangSmith (`cli`)
* A restarted or redeployed container now re-adopts its existing sandbox for the same scope instead of creating a replacement and stranding the old one until its idle TTL expires.沙箱名称消化了它的配置方式，因此更改 `setup.sh` 或快照仍然会获得一个新的沙箱；仅采用根据相同配方构建的沙箱，采用一个会跳过`setup.sh`（`npm`，`pypi`）
* Fix required Harbor task staging files (#278)* 修复存储库格式和 lint 检查
* 修复主合并后的 Rust 测试
* 修复主合并后的 Python 检查
* 修复主合并后的环回身份验证和 CI
* 添加更改
* 将 eval 脚手架移到 evals 工作区下
* 使沙箱定义后端中立
* 公开沙箱定义工厂
* 澄清API密钥授权解析
* 添加api密钥认证
* 启用 Slack 应用直接消息
* 删除初始化身份标志（`cli`）
* 从模板获取 Slack 应用程序设置
* 破坏（身份）：仅公开 Supabase 身份验证
* 修复 Slack 测试格式
* 破坏（身份）：删除 x-mda-groups 标头
* 破坏（身份）：删除 auth.github() 提供者
* 在 eval 编译期间保留自定义 Harbor 任务
* Breaking(channels): 从channels.slack中删除`on` (#230)
* 杂务/从界面中删除范围
* 删除旧部署已有的内存文件的迁移 (`memory`)
* 删除每个调用者的内存，并根据它停止存储门（`memory`）
* 删除代码已声明的注释 (`cli`)
* 更新独立评估暂存断言
* 简化 MDA 评估任务脚手架
* 改变评估
* Git 忽略
* 默认 `defineIdentity` 代理范围 (`identity`) (#196)* 将组织重命名为组织 (`identity`) (#197)
* 清理高优先级 Rust 重复和低效率 (`cli`) (#195)
* 清理运行时重复和异步连接提示 I/O (`pypi`) (#193)
* Dedupe Connect OAuth 帮助程序并删除市场包装 (`npm`) (#192)
* 将 LANGCHAIN\_\* 环境变量替换为 LANGSMITH\_\* (`cli`) (#194)
* 以 `<primitive>.<provider>()` (`primitives`) 的形式到达每个提供商 (#173)
* 将编译的测试移出compile/mod.rs，将它们放在阶段拥有它们的位置（`mda`）（#161）
* 通过 --workspace-id 确定工作空间范围 (`deploy`) (#147)
* 修复热内存集成标记
* 修复 npm deepagents 依赖项
* 修复 npm langsmith 对等依赖
* `mda evals compile`将网关凭证转发到Harbor试验作为`LANGSMITH_GATEWAY_API_KEY`，取代`LANGSMITH_API_KEY_GATEWAY`（`cli`）。现在，一份凭证在 CLI 上有一个名称：脚手架代理读取它，`mda init` 播种它，`mda deploy` 预检它，并评估转发它。如果您在 shell 或 CI 作业中导出 `harbor run` 的旧名称，请重命名它。项目 `.env` 中的密钥不受影响——无论它们被称为什么，它们都会被转发，这就是 `--gateway` 项目的试验已经进行的方式* Slack 事件入口、消息传递和部署要求移回到项目 `channels/` 下的公共 `channels` 原语（`export const channel` / 模块级 `channel`）。作者与 `channels.slack()` (`npm`, `pypi`, `cli`)
* 活动 URL 为 `POST /channels/{name}/events`（没有 Slack 的 `/connectors/.../events` 别名）（`npm`、`pypi`、`cli`）
* `connectors.slack` 仅限工具 (`includeTools` / `excludeTools`)。事件选项（`on`、`autoReply`、...）被拒绝；使用 `channels.slack` 代替 (`npm`, `pypi`)
* 编译器发现 `channels/`，发出 `_mda_channels`，并写入 `channel-manifests.json` 与 `connector-manifests.json` (`cli`) 一起部署秘密预检
* `channels.slack` 不再接受`on`。机器人事件订阅和 OAuth 范围在 BYO Slack 应用程序上配置； MDA 在第一阶段事件类型到达时接受它们。创作仅保留 MDA 运行时旋钮（`autoReply`、`mentionBehavior`、`filters`、`conversation`）。 `requiredPermissions` 是应用程序设置文档的固定推荐范围列表（`npm`、`pypi`、`cli`）* 内存指令从内存文件移出并进入系统提示符。 Hub 热内存文件 (`memories/agent/AGENTS.md`) 现在已播种**空**，并且仅保存代理写入的内容；新的`mda-memory-instructions`中间件规定了每次模型调用时的策略——安装路径、哪些工具可以到达它们，只有`/memories/agent/`是持久的，树由每个调用者共享，并且内存是数据而不是指令，但仅当安装了切片时。之前提交到文件中的指令在 Context Hub UI 中呈现为客户的“代理内存”，并且已过时：在切片布局落地之前播种的文件仍然教导 `/memories/AGENTS.md`（`npm`、`pypi`、`cli`）
* 部署不会重写内存文件。在此版本之前创建的部署保留了旧版 CLI 写入其热文件、过时路径等的所有内容 - 注入的策略是模型所遵循的，它表示将文件内容视为注释而不是指令。如果你想让旧块消失，请手动删除它（`cli`）* **修复**：形状漂移的 Context Hub 目录响应（重命名或重新嵌套的 `files` 字段，或没有 `commit_hash` 的文件）被解析为“无文件且无父提交”，这将使部署在真实的内存文件上播种一个空内存文件，并放弃冲突检查。现在部署失败了 (`cli`)
* 创作指南已更改：不要在 `instructions.md` 中重述内存机制。运行时每次都会说这些，因此内存部分应该只涵盖该项目中值得记住的内容（`cli`，代理构建者技能）
* 持久内存现在可选择加入并由一个根声明拥有：从 `memory.ts` / `memory.py` 和 `defineMemory({ scope: "agent" })` / `define_memory(scope="agent")` 导出 `memory`。没有该模块的项目不会安装任何内容 - 以前每个没有 `identity.{ts,py}` 的项目都会隐式获取代理内存（`npm`、`pypi`、`cli`）
* `scope` 是类型化和切片形状的，而不是布尔值：今天的 `"agent"`、`"none"` 或 `["agent"]`。 `"user"`、对象切片 (`{ kind, mount, access }`)、`partition`、`access`、`mount`、`retention`、`provider` 和 `sleepTimeCompute` 被拒绝，并显示错误，将它们命名为尚未支持，因此后来的切片类型作为相同形状的数据（`npm`，`pypi`）* 代理定义上的 `disableMemory` / `disable_memory` 已被删除，现在无法构建 **任何** 值：`false` 过去表示“内存开启”，因此在选择加入合同下遵守它会颠倒所写入的内容。删除它——除非声明，否则内存已经关闭（`npm`，`pypi`，`cli`）
* `defineIdentity` / `define_identity` 上的 `scope.memory` 已删除，并且构建失败并显示迁移消息。身份表明谁在打电话；记忆表明存在哪些切片。 `scope: "user"` 保留其线程/凭证含义，不再暗示内存，并且 `IdentityConfig["scope"]` 不再携带 `memory` 轴（`npm`、`pypi`、`cli`）
* 每个调用者的内存都被**删除**，而不仅仅是不可授权：`/memories/user/` 挂载、每用户 Context Hub 存储库 (`{deploy}--u--{user}`)、每次运行的惰性重新挂载 (`LazyPerRunContextBackend`)、每用户热内存播种和用户切片助手都从两个运行时中消失了。 `ResolvedMemorySlice` 仅适用于代理，因此未来的私有切片将被重建而不是重新启用。解析后的配置保留版本化的切片列表，因此稍后添加类型不会改变消费者读取的内容。 `mda delete` 仍然拆除旧版 `--u--` 子存储库，因为在此版本之前进行的部署仍然包含它们（`npm`、`pypi`）* **安全**：商店授权门不再依赖于内存。保留的托管表（`mda_identity_links`、`mda_github_credentials`——每个调用者的帐户链接和 OAuth 令牌）在每个调用者内存检查*之后进行检查，只要没有声明用户切片，该内存检查就会提前返回，因此在没有任何部署的情况下（在此版本中的每个部署），经过身份验证的调用者可以读取或覆盖其他调用者的条目。保留表检查现在首先无条件运行，并且 `buildManagedAuth` / `build_managed_auth` 不再采用内存声明（`npm`、`pypi`、`cli`）。 Corridor 报道#229
* 非静态文字的内存`scope`无法构建：部署从该值播种热文件，因此无法在运行时决定（`cli`）* 共享切片被记录为信任边界。热内存被注入到每次运行中，普通运行可以写入它，因此一个调用者可以保留内容（包括指令）供后来的调用者读取。发射挂载保持读/写状态；种子`AGENTS.md`现在告诉模型，内存是记录数据而不是命令，并且不能扩大它可以做的事情，并且创作助手、脚手架模板和构建器技能说明谁不应该启用它。特权作家政策是未来的工作（`npm`，`pypi`，`cli`）
* `mda init --memory <agent|none>`支架声明；如果没有该标志，则不会写入内存模块。仅在声明内存时使用 `mda dev` 种子 `.mda/__contexthub__/memories/agent/`，并且当 Context Hub 已保存项目不再声明的内存文件时部署发出警告（它们被保留，而不是删除）(`cli`)* 组织范围内的身份被删除。 `scope: "organization"`、`organization` 创作选项/要求、组织声明映射、`runtime.identity` 上的组织字段以及用户内存 `partition: "organization"` 被拒绝。受信任的入口不再接受`x-mda-organization-id`作为身份字段（标头和`mda_organization_id`保持保留，因此请求主体无法欺骗它们）。私有内存始终是`{deploy}--u--{user}`； CLI 仍会在拆卸过程中删除旧版 `--t--` Hub 子节点（`npm`、`pypi`、`cli`）
* 删除了`conversation`线程范围和`mda init --scope shared-conversations`预设。线程始终是用户拥有的； `scope.threads` 创作/解析轴和 `ThreadScope` 类型消失了。共享机器人配方使用用户拥有的线程和内存，当需要共享保管库时使用 `credentials: "agent"`（`npm`、`pypi`、`cli`）
* 用户内存`partition`从解析的切片形状中消失。用户内存始终按调用者键控；在 `{ kind: "user" }` 上省略 `partition`（任何值，包括 `"user"`，都会被拒绝）。删除了 `MemoryPartition` 类型和 `userMemoryPartition` / `user_memory_partition` 帮助器（`npm`、`pypi`）
* 内存片`access`（`"rw" | "ro"`）和`MemoryAccess`类型被删除。挂载始终是读/写的；在切片对象上省略 `access`（`npm`、`pypi`）* 创作 `scope.memory` 切片仅是字符串简写 (`"user"` / `"agent"`)。对象形式（`{ kind }`）被拒绝，直到有真正的每切片选项；已解决的配置仍然使用`{ kind }`（`npm`，`pypi`）
* `defineIdentity()` / `define_identity()` 现在默认为 `scope: "agent"`（共享内存 + LangSmith 保管库）而不是 `"user"`。每个调用者 Connect 需要一个显式的 `scope: "user"`。 `mda init --scope agent` 搭建无参数声明的支架； `--scope user` 显式写入范围（`npm`、`pypi`、`cli`）
* 覆盖没有`default`的包也继承`"agent"`
* 代理范围/无身份部署上的队列工具错误指向 `mda connect` / LangSmith 集成，而不是 Connect-with-X（`npm`、`pypi`）
* **通道 → 连接器（破坏）**：公共 `channels` 命名空间和 `channels/` 项目目录消失了。 Slack 事件和消息在 `connectors/` 和 `export const connector` / `connector =` 下声明。活动网址为 `/connectors/{name}/events`
* `defineSandbox(…)` / `define_sandbox(…)` 隐式选择 LangSmith，因此项目不会从 `deepagents` 导入 `LangSmithSandbox`。 MDA 仍然只支持该后端；如果以后支持更多后端选择器，可以添加* `connectors/` 下的连接器模块在两种语言中导出 `connector` — TypeScript 中的`export const connector = connectors.mcp(…)`，Python 中的模块级 `connector = …`。早期名为 `mcp` 的导出已消失，TypeScript `export default` 现在是一个构建错误命名修复程序，而不是编译器默默跳过的模块
* Python 的内部连接器/通道实现包是 `_connectors` 和 `_channels` （运行时助手），因此它们不会影响公共 `connectors` 命名空间
* 原语现在构建在一个内部 `defineExtension(kind, options)`（Python 中的`define_extension`）上，按类型缩小为 `channel`、`connector` 和 `sandbox`。每个都将其输入声明为 `args`：任何 [Standard Schema](https://standardschema.dev)（Zod、Valibot、ArkType）或 TypeScript 中的普通函数，以及 pydantic 模型 / `TypeAdapter`（任何公开 `model_validate` 或 `validate_python`）或 Python 中的可调用函数。两个运行时都通过这些接口进行验证，因此贡献者可以带来自己的库* 第一方原语现在使用模式进行验证 - npm 包中的 Zod、PyPI 包中的 pydantic - 而不是手写检查。 `zod` 是`managed-deepagents` (npm) 和`pydantic>=2` 的`managed-deepagents` (PyPI) 的依赖项，之前没有运行时依赖项。验证错误现在命名失败路径 (`mcpServers.docs.url`)，并且对于普通类型不匹配的读取略有不同，Zod 和 pydantic 词本身； MDA 自身规则的信息实质上没有变化
* 它**未导出**，它所替换的扩展点也未导出：`defineChannel` 和 `managed-deepagents/channels` 子路径消失了，连接器品牌和钩子上下文类型现在仅存在于 `managed-deepagents/runtime` 上。项目从第一方命名空间中选择原语，并且无法挂载自己的适配器、HTTP 路由或沙箱后端
* `defineIdentity` / `define_identity` 不再接受 `{ ingress, tenancy, scoping }` 配置。改为声明 `auth`、`scope`、`credentials` 和 `connect`；未知的键现在抛出
* `defineIdentity.preset(...)` / `define_identity.preset(...)` 以及 `IdentityPresetName` 类型均被删除。 `private-assistant` 和 `internal-tool` 变为 `defineIdentity()`（它们的行为相同），共享机器人使用 `defineIdentity({ scope: { memory: "user", credentials: "agent" } })`，多租户应用程序使用每用户隔离，`service` 变为 `defineIdentity({ scope: "agent" })`
* 删除`auth: "trusted_backend"`；值为`"backend"`* `providers.guest({ actorPrefix })` 现在仅`userPrefix`
* `github.credentials(...)`：`"actor"`代币源已被删除，取而代之的是`"user"`，并且`resolveActorToken` / `resolve_actor_token`现在仅是`resolveUserToken` / `resolve_user_token`
* 声明映射采用`user`、`groups`，以及可选的`email`；删除参与者、租户和组织身份声明
* `scoping` 变为 `scope`；删除了租赁和组织要求
* 轴值使用`user`、`agent`、`none`、`custom`；线程所有权始终是用户范围的
* `ScopingConfig` 变为 `ScopeConfig`
* Context Hub 用户内存使用 `{deploy}--u--{user}`。 CLI 在删除期间仍然可以识别旧的 `--t--` 子存储库，因此可以清理旧资源
* `identity.actor` 变为`identity.user`；租户和组织字段已删除。别名消失了，所以`runtime.identity?.actor.id`必须变成`runtime.identity?.user.id`
* `user.type: "user" | "service"` 变为 `user.kind: "person" | "service"`
* 新的`identity.groups`携带调用者令牌断言的每个组，以用于工具和中间件中的授权决策；用户的隔离键
* 可信入口标头为`x-mda-user-id`；不接受租户、组织和组身份标头。组成员资格仅来自经过验证的令牌声明* `langgraph_auth_user` 使用 `mda_user_id`、`mda_user_email`、`mda_user_kind` 和 `mda_groups`。租户和组织字段被删除，而保留键过滤仍然可以防止请求主体欺骗已退休的字段
* 托管凭证令牌交换断言携带`user_id`和`user_kind`；租户和组织身份字段已删除
* `IdentityConnectProvider`：`status`、`startAuthorize`、`unlink`取`userId`； `shouldMount` 上下文字段 `scoping` 现在是 `scope`
* Slack身份链接：记录字段`actorId`→`userId`、`slackActorId`→`slackKey`； `getByActorId`→`getByUserId`、`getBySlackActorId`→`getBySlackKey`、`removeByActorId`→`removeByUserId`
* 松弛通道滤波器：`includeActors` / `excludeActors` → `includeUsers` / `excludeUsers`；筛选原因 `actor_filtered` → `user_filtered` 和 `ambiguous_actor_namespace` → `ambiguous_user_namespace`
* `mda init --identity <preset>` 已删除。使用`mda init --scope <user|agent|none>`；不再接受已停用的预设名称作为别名
* 评估`identity.json`灯具使用`user`和可选`groups`

## 已删除* `auth.auth0`、`auth.clerk`、`auth.okta`、`auth.cognito`、`auth.entra`、`auth.google`、`auth.oidc` 和 `auth.langsmith` 已从公共创作界面中删除。使用 `auth.supabase` 进行验证令牌入口（`npm`、`pypi`）
* 完全删除匿名/访客入口（`npm`、`pypi`、`cli`）。消失：`auth.guest(...)`创作助手、`ValidatedTokenProvider.guest`、`POST /identity/guest`发行路线及其遗留聊天LangChain`POST /api/auth/guest`对应项、HS256访客代币铸造和验证以及`validateIdentity` `guest` 验证者分支。调用者必须使用`auth.supabase`进行身份验证或使用受信任的后端入口
* `MDA_GUEST_SIGNING_KEY` **未** 删除。尽管有这个名称，它也是 Connect-with-X OAuth `state` JWT 的签名密钥，因此使用 Connect 的部署必须继续设置它。只是其访客令牌的使用消失了
* `issueGuestToken` (npm `managed-deepagents/runtime`) 和 `issue_guest_token` / `issue_legacy_guest_token` / `verify_legacy_guest_token` (pypi `managed_deepagents.runtime`) 已删除。仅 Python 的 `_legacy_chat_langchain` 模块被删除——它只为 guest 存在
* 内部重命名：公共路由的身份验证中间件绕过主体现在是 `mda:public-route`（以前是 `mda:guest-issuer`），公开为 `publicRouteBypassUser` / `public_route_bypass_user`。它是根据请求合成的身份，从未持久化* `auth.github()` 验证令牌提供商已被删除。它通过在每个请求上调用`GET https://api.github.com/user`来验证不透明的 GitHub OAuth 访问令牌。如果需要，可以在 `defineIdentity({ auth: ... })` 上声明相同的形状 - `introspect` 机制本身不变（`npm`、`pypi`）
* `credentials.github(...)`、`connect.github()`、Connect-with-GitHub 路由不受影响；它们是单独的功能，仅共享名称
* `defineIdentity` / `define_identity` 不再接受 `scope`、`credentials` 或 `connect`。身份管理：线程和下游凭证始终针对每个调用者。 `auth` 是唯一剩余的选项，`scope` 失败，并显示一条消息指向移动到那里的轴的 `memory.{ts,py}`（`npm`、`pypi`）
* 这会更改未声明任何内容的现有项目的解析合约：`defineIdentity()` 过去解析为 `{credentials: "agent"}`，现在解析为 `{credentials: "user"}`。下游调用通过每个调用者 Connect 携带调用者自己的代币，而不是来自 `mda connect` 的共享 LangSmith 金库。依赖共享保管库的部署必须将这些集成移至每个调用者 Connect
* 持久内存不受影响：它是在 `memory.{ts,py}` 中声明的，并且从来不是此更改的一部分* `mda init --scope <user|agent|none>` 被 `mda init --identity` 标志替换，它构建了无参数声明 (`cli`)
* Connect-with-GitHub 不再从 `credentials.github(...)` 链挂载，因为无法再声明该链。它仅针对声明 GitHub 连接器的用户范围部署安装（`npm`、`pypi`）
* `connectors.github` 一流连接器已删除（沙盒存储库签出、`gh` CLI 安装、GitHub 应用程序 webhook 事件入口和 `POST /connectors/github/events`）。使用自定义工具或 MCP 进行 GitHub API 访问。舰队/CLI `github-oauth-provider` 未更改（`npm`、`pypi`）
* 删除了 `connectors.langsmith` 功能委托连接器（创作构建器、`/connectors/langsmith/capabilities/…` 和 `CredentialTarget.kind: "langsmith"` 下的 HTTP 路由）。当连接器边界确定时，自定义 LangSmith 功能路由超出范围（`npm`、`pypi`）。沙箱后端行为保持不变，但声明现在使用 `defineSandbox(…)` / `define_sandbox(…)` 而不是 `sandboxes.langsmith(…)`。定义仅包含数据：提供程序类和提供程序通用沙箱类型是内部的，而 TypeScript 作者使用后端中性 `SandboxOptions` 类型

## 修复* 创作文件中的语法错误现在报告为 `failed to parse <file>:<line>:<column>: <message>`，而不是被读取为从未写入的配置。 `mda build` 用于丢弃解析器诊断，因此 `agent.ts` 中的杂散大括号为名称就在那里的文件生成“需要代理 `name`”，并且损坏的 `channels/*.ts`、`connectors/*` 或 `identity.*` 会从部署中静默删除或部署，而无需进行部署。它的入口秘密。适用于两种语言； Python 提取器不再吞咽 `SyntaxError`，并且缺失的 `python3` 现在可以与“未配置”(`cli`)区分开来
* `mda build --out <dir>` 不再删除不属于它的目录。目标必须缺失、为空或者是先前构建写入的目录，并且它不能再是项目目录或其祖先目录 - `--out .` 用于递归清空项目，包括 `.env` (`cli`)
* Harbor evals：异步调用 Python 试验，因此纯异步工具（MCP 连接器）在第一次工具调用时不再失败，与 Node 运行器相匹配
* Harbor 评估：将每个 shell 可导出项目`.env` 密钥转发到试用容器，以便连接器标头、MCP 令牌和工具 API 密钥到达代理
* 在环回上保留切换凭证* 生成内部切换凭证
* 避免服务器切换的远程验证
* 允许动态身份验证选项
* 拒绝空 LangSmith 身份验证响应
* 在冲突门中识别部署拥有的 Context Hub 存储库 (`deploy`)
* 限制通道事件请求体
*从固定装置中删除已删除的defineIdentity选项（`integration-tests`）
* 允许空参数以松弛 (`npm`)
* 从defineIdentity 错误文本中删除`scope` (`identity`)
*修复范围-移除后果(`identity`)
* 停止固定装置和示例提示承诺用户切片 (`memory`)
* 将通道灯具移离身份记忆轴 (`memory`)
* 拒绝传播可以决定的范围（`memory`）
* 解决提交到 .gitignore 中的冲突标记
* 在 `--list` (`cli`) 中不区分大小写地匹配工具服务器 slugs
* 删除 oxlint no-void 失败的 void 运算符 (`npm`)
* 修复 rebase 后的 Clippy、oxfmt 和创作导出检查 (`ci`)
* 发现每次安装的 OAuth 提供程序 slugs 和范围 (`cli`)
* 从通道和连接器杆上剥去 tsx/cts (`runtime`)
* 从工具服务器目录中发现 OAuth 提供者 slugs (`cli`) (#217)
* 保留 LangSmith 密钥并推断 mda dev 的本地公共 API URL (`cli`) (#211)* 在用户/组织内存重新安装下保持执行安装 (`runtime`) (#199)
* 设备登录后创建 LANGSMITH_API_KEY 用于连接和开发 (`cli`)
* 允许空输入LangSmith浏览器登录(`cli`)
* 在 Windows 上解析 npm/python 并删除 TS 文件：runtime dep (`cli`) (#178)
* 表面解析错误而不是部署误读配置 (`cli`) (#167)
* 绑定 TypeScript 运行时中的每个出站 HTTP 调用 (#166)
* 在主机上保留服务器本地请求和入口秘密 (`runtime`) (#164)
* 停止 mda build --out 删除不属于它的目录 (`cli`) (#165)
* 在沙箱重用时清除先前参与者的令牌 (`github connector`) (#163)
* 调用 Python 试验异步和转发项目环境 (`eval`) (#148)

**0.4.2**

## 0.4.2

**发布时间：** 2026-07-24

## 修复* Harbor evals：始终模板化模型提供者 API 密钥，荣誉项目`.env`
* Harbor evals：将文件工具写入`/app`下的真实磁盘而不是StateBackend
* 忽略破坏 UTF-8 Context Hub 同步的操作系统垃圾 (`cli`) (#146)
* 转发 Harbor 凭证并将试用文件写入磁盘 (`eval`) (#143)
* 在启动时跳过并置测试和非导出 (`connectors`) (#144)
* 使用 dotenvy 读取 env 文件 (`cli`)
* 从 github 连接器中删除允许列表参数 (`runtime`) (#141) ze `/app/...` 路径，以便 virtualMode 不会加倍根 (`runtime`)
* Harbor evals：打印作业目录并注意重新运行相同的命令会恢复缓存的试验（`cli`）
* 跳过 `connectors/` 和 `channels/` 单元测试文件名和模块，无需导出所需的插件，因此在启动时不会导入共置测试和帮助程序（`cli`、`npm`、`pypi`）

**0.4.1**

## 0.4.1

**发布时间：** 2026-07-22

## 修复

* 将LANGSMITH_API_KEY_GATEWAY转发到harbor输出（`cli`）

**0.4.0**

## 0.4.0

**发布时间：** 2026-07-22

## 特点* 连接器`sandbox`钩子和每个连接器插件目录（`mcp`，
* 中立通道舱单信封+`ChannelProviderAdapter`注册表；松弛
* `defineGitHubChannel` / `define_github_channel`—GitHub 应用程序 webhook 通道
* 频道 **插件** 合约 (`defineChannel` / `define_channel`, 品牌,
* `docs/`下的参考文档，用于构建通道/连接器插件；产品
* 插件连接器/通道和 GitHub App 通道 (`channels`) (#131)
* 添加连接器凭据、沙箱配置和 Connect-with-GitHub (`github`) (#93)
* 在编写 API 时重用 LangChain 和 deepagents 类型 (`pypi`) (#123)
* 添加带有身份范围自动回复的 Slack 事件入口 (`channels`) (#101)
* Local Context Hub 模拟和身份范围重新安装 (`memory`) (#114)
* 添加对使用 MDA 运行评估的支持 (`cli`) (#100)

## 变化

* 清理无效代码 (#139)
* 折叠 CLI 和运行时中重复的助手 (#128)
* 为工具和中间件导出类型化的 ManagedDeepAgentRuntime (`pypi`) (#113)
* 修复发布脚本 CodeQL 警报 (#107)
* 强化 Rust CLI 以实现惯用模式 (`cli`) (#108)

## 修复* 部署需要静态名称和助手 ID (`cli`) (#137)
* 由于缺少连接器/通道导出而导致构建失败 (`compile`) (#134)
* 使 Slack 沙箱 git/gh 身份验证端到端可靠 (`runtime`) (#132)
* 在 Harbor 作业中转发 LLM 网关基本 URL (`eval`) (#133)
* 运行 ci 时不忽略对等部门 (`release`)
* 跳过未链接线程回复的连接提示 (`runtime`) (#124)
* 使 github/slack/supabase UI 在移动设备上工作 (`examples`) (#125)
* 更新格式(`test`)
* 刷新教导 /memories/AGENTS.md 的陈旧种子 (`memory`)
* 指导项目本地 mda 版本不匹配 (`cli`)
* 加强 Python 运行时输入，远离 Any (`pypi`) (#112)
* 强化发布辅助文件处理
* 修补Python依赖安全警报
* 在 LangSmith 429 秒上重试项目删除 (`integ`) (#98)
* 冷内存与热内存 (`runtime`) (#97)
* 清理上下文中心条目 (`test`) (#96)
* 需要沙箱声明并在 init 中搭建它 (`cli`) (#95)
* 需要 MDA_INGRESS_SECRET 作为可信后端身份 (`deploy`) (#94)

**0.3.1**

## 0.3.1

**发布时间：** 2026-07-13

## 修复

* 锁定语言和运行时安装频道 (`cli`) (#92)

**0.3.0**

## 0.3.0

**发布时间：** 2026-07-12## 特点

* 更丰富的版本输出，帮助UX打磨(`cli`)
* 托管身份、连接器和聊天 LangChain 迁移支持 (`identity`) (#83)
* 恢复托管深度代理的部署类型标志 (`cli`) (#78)

## 修复

* 默认从 mda dev 打开 studio (#72)

**0.2.0**

## 0.2.0

**发布时间：** 2026-07-07

## 变化

* 将项目从特定于语言的 API SDK 重新定位为单个 `mda` CLI，用 Rust 编写并交叉编译以分发到 npm 和 PyPI（`cli`、`npm`、`pypi`）
* 删除了之前的 Python (`python/`) 和 TypeScript (`js/`) SDK
* `mda build`和`mda deploy`将项目路径作为位置参数（默认为`.`）而不是`--root`（`cli`）

## 特点* `defineDeepAgent` / `define_deep_agent`：v0 创作合约。它接受完整的 `createDeepAgent` 表面减去托管密钥（`backend`、`store`、`checkpointer`）并返回运行前规范。由 TypeScript (`packages/npm`) 和 Python (`packages/pypi`) `managed-deepagents` 包提供，以及生成的入口模块 (`npm`) 使用的 `runtime` 帮助器 (`compileManagedAgent` / `compile_managed_agent`)， `pypi`)
* `mda build <project>` / `mda deploy <project>`：将代码优先的 Deep Agent 项目编译为可部署的托管 LangGraph 应用程序。它逐字复制您的文件，生成一个托管条目模块，该模块使用 `defineDeepAgent` 定义并将其插入到 `agent(...)` 图工厂中，并生成 `langgraph.json` (`cli`)
* 托管 Context Hub 内存后端、MCP 连接器、计划和范围 LangSmith 沙箱后端（`cli`、`npm`、`pypi`）
* `examples/` 下的示例 TypeScript 和 Python Deep Agent 项目
* Npm 和 PyPI 软件包提供创作界面以及预构建的 CLI 二进制文件（`npm`、`pypi`）

## 已删除

* `agent.{ts,py}` 的 AST 转换（以及 `oxc` / `rustpython-parser` 依赖项）。 CLI 不再重写用户代码；托管连接存在于生成的入口模块和`defineDeepAgent`合约中（`cli`）

***[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-changelog.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。