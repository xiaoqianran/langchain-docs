<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Agent Server changelog | https://docs.langchain.com/langsmith/agent-server-changelog -->

# 代理服务器变更日志

**订阅**：我们的变更日志包括一个 [RSS feed](https://docs.langchain.com/langsmith/agent-server-changelog/rss.xml)，可以与 [Slack](https://slack.com/help/articles/218688467-Add-RSS-feeds-to-Slack)、[email](https://zapier.com/apps/email/integrations/rss/1441/send-new-rss-feed-entries-via-email)、Discord 机器人（如 [Readybot](https://readybot.io/) 或 [RSS Feeds to Discord Bot](https://rss.app/en/bots/rssfeeds-discord-bot)）以及其他订阅工具集成。

[Agent Server](/langsmith/agent-server) 是一个用于创建和管理基于代理的应用程序的 API 平台。它提供内置持久性、任务队列，并支持大规模部署、配置和运行助手（代理工作流）。此变更日志记录了代理服务器版本的所有值得注意的更新、功能和修复。

有关更改客户端从流接收的内容的修复，请参阅[Streaming behavior changes](/langsmith/streaming-behavior-changes)。

## 发布节奏

`langgraph-api` 维护三个发布流：* `latest`：每周日早上有新变化时从主开发线发布，包含最新的错误修复和测试功能。语义版本控制使用次要版本之外的开发标签，例如 `0.9.0.dev1`。
* `rc`（候选版本）：每两周启动一次新的次要版本系列。当火车烘烤时，发布候选版本会在工作日发生合格更改时发布。推荐给想要测试下一个稳定版本中的功能的用户。语义版本控制使用次要版本的 rc 标签，例如 `0.9.0rc1`。
* `stable`：每两周从 rc 升级一个新的次要版本，例如 `0.9.0`。默认情况下，补丁版本支持两个最新的稳定次要版本，例如`0.9.1`。补丁版本包含安全修复程序，例如 CVE 的依赖项更新和关键错误修复，并且在有合格修复程序时可以每天发布。这是新部署使用的默认版本，建议用于生产使用。默认情况下，部署使用最新的 `stable` 版本，并在每个新修订版上自动更新到最新的 `stable` 版本。要固定到特定版本，请在 langgraph.json 中将 [⟦T12⟧](/langsmith/cli#pinning-api-version) 设置为所需版本。

## v0.21

最新版本：`0.21.0rc6`

这条小行仍然是候选版本。最后一个稳定版本是`0.20.4`。

### 变化

#### 新功能

* 添加线程 GIN 索引挂起列表（`LS_GIN_CLEANUP_ENABLED`、`LS_GIN_CLEANUP_INTERVAL_MS`）的选择加入后台清理，以防止在使用大型线程表创建运行时出现锁定超时。
* 添加 `LS_APM_DATADOG_USE_EXTERNAL_AGENT` 将 Datadog 跟踪发送到现有 Datadog 代理（sidecar 或主机）而不是嵌入式代理
* 将 `run_status` 事件添加到线程流（`lifecycle` 和 `run_modes` 模式），该事件报告运行状态的每个更改，包括在开始之前排队或取消的运行。
* 添加 `CORE_LOG_FILE` 将核心 gRPC 应用程序日志镜像到文件并支持基于重命名的轮换。
* Cron 创建端点接受可选的 `cron_id` 和 `if_exists`（`raise` 或 `do_nothing`），因此客户端可以幂等地创建 cron。* 多进程调度会写入与单进程相同的运行开始、结果和失败日志行，每个日志行都会说明是平台还是部署的代码写入的 (`origin`)。
* 将 A2UI v1.0 支持与 v0.9 一起添加到 A2A 端点，包括 UI 和代理之间的双向函数调用
* 在多进程调度中，日志行命名每次运行的执行程序进程，并且非 JSON 的执行程序输出将以其执行程序 id 写入 JSON。
* 通过在事件循环上内联序列化小流事件而不是将每个事件卸载到线程池，减少每个令牌的流开销。
* 将 `lg_api_run_success_counter_total` 和 `lg_api_run_failed_terminal_counter_total`（由 `error_category` 标记）添加到所有部署的 Prometheus `/metrics` 端点，并将对禁用代理 (`agent_disabled`) 和拒绝中断恢复 (`refused_resume`) 的调用计为运行失败。
* 当调用者要求时，允许使用 `cache_set` 设置的服务器端缓存条目最多保留 7 天，并且 `swr` 条目最多保留 6 天。没有 TTL 的条目仍会在 24 小时后过期。* 为 `lg_api_http_requests_total` 中的 5xx 响应添加 `error_category` 标签，对在 `path="not-routed"` 下路由之前应答的请求进行计数，以及由自定义身份验证、优先级回调、路由和用户代码检查点导致的属性运行和 API 失败。访问记录器现在在自定义中间件之前运行：如果您记录请求标头并且您的中间件剥离了敏感标头，请将其添加到`http.logging_headers.excludes`。
* 运行接受 `langsmith_tracer.project_names`，最多 10 个额外 LangSmith 项目的列表，每个项目都会获取运行跟踪的副本。
* 通过传递原始 JSON 字节而无需中间解析，从而改善线程读取延迟和内存使用

#### 修复* 当 Redis 达到内存限制时，保持向实时订阅者流式传输事件，释放过期的流条目，以便 Redis 自行恢复，并告诉正在恢复的客户端有关无法存储的事件。
* 修复了内存运行时 (`langgraph dev`) 上的线程流，有时当两个事件同时发布到一个线程时会丢弃一个事件。
* 将捆绑的 langgraph 升级到 1.2.25。节点写入的消息现在在 `updates` 流事件中携带其保存的 id，并且重播会保留这些 id。
* 保留从同一服务器上阻止其他请求和运行流读取的长线程历史记录。
* 修复了回滚，将取消的运行的检查点保留在使用 DeltaChannel 的线程上，包括在挂起时回滚的运行。
* 将Deep Agents移出线程状态（其`deepagents_blob`摘要）的图像或文件保留在线程转录本中，而不是删除它。
* 将运行和扫描失败指标初始化为零，以便 Prometheus 在抓取基线后计算第一个事件。
* 修复了本地开发服务器在 Windows 上启动时间歇性的 `PermissionError`。* 在状态更新后修复线程值和状态，该状态更新从过去的检查点分叉或更新子图，该子图在线程上存储分叉或子图状态。
* 修复了当 `before` 是检查点配置时使用 `before` 的线程历史分页，这会在内存运行时再次返回最新的检查点，并在 Postgres 运行时的 Python 检查点上失败并返回 500。
* Deep Agents 移出线程状态的图像或文件将其 `deepagents_blob` 摘要保留在转录数据块的 `extras` 下。
* 保留加载或保存检查点时取消运行的原因。
* 修复了在线程或运行本身被删除后继续运行、调用工具和写入检查点的运行。现在删除正在运行的运行还会释放其线程并开始该线程的下一个排队运行。弃用删除运行端点：改为使用 `action=rollback` 取消运行。
* 修复了删除正在运行的运行，或使用`action=rollback`取消它，清除其线程在早期运行中出现的错误。
* 减少使用 `select` 并启用 `LANGGRAPH_THREAD_HISTORY_MAX_STATE_BYTES` 的线程历史记录请求的序列化开销。* 在启用异步发布队列时，在发布耗尽重试后，停止剩余运行的流发布，因此在流中断期间运行不再停止。超过流发布速率限制突发的单个事件将被替换为间隙，而不是使流失败。
* 修复了 `keep_latest` 线程修剪和线程 TTL，在具有 DeltaChannel 的线程（例如深度代理线程）上保留每个检查点。现在，修剪仅保留读取每个线程最新状态所需的检查点。
* 修复了当 BYOC 或自托管部署使用组织范围的 LangSmith API 密钥时代理服务器启动失败的问题。
* 修复了当两个本地开发服务器在 Windows 上共享一个 SQLite 文件时出现“数据库已锁定”错误的问题
* 更新线程事件流弃用警告：`@langchain/vue`、`@langchain/svelte` 或 `@langchain/angular` 1.x 上的应用程序现在从 `@langchain/langgraph-sdk` 移动到 `client.runs.stream`，因为这些软件包不再维护。
* 当模型提供者拒绝请求时（例如无效的 API 密钥或速率限制），显示可读消息和稳定的错误代码，而不是“发生内部错误”。适用于引发 langchain-core 模型错误的提供程序包（langchain-core 1.6.0 或更高版本）。

＃＃＃＃ 安全* 阻止未经身份验证的`/info`端点报告工作区和部署ID。
* 更新捆绑的 Datadog init 二进制文件以解决易受攻击的依赖项。
* 在所有平台上都需要加密技术 50.0.0 或更高版本，包括从源代码构建的 Intel macOS。
* 在具有自定义身份验证的部署中，强制执行线程更新和删除权限，以取消连接以及删除助手及其线程。
* 用meteorjson 替换orjson 以解决已公开的漏洞。在代理服务器映像中，导入 orjson 的代码现在会加载meteorjson。

#### 一般说明

* 需要 protobuf 7（7.35.1 或更高版本）和 grpcio 1.86。依赖项将 protobuf 固定在 7 以下的部署必须升级它们。
* 弃用线程事件流端点（`POST /threads/{thread_id}/stream/events`、其 WebSocket 和 `POST /threads/{thread_id}/commands`），它们现在发送 `Deprecation` 和 `Link` 标头并记录警告。使用`POST /threads/{thread_id}/runs/stream`和`GET /threads/{thread_id}/stream`代替，或将`@langchain/react`升级到2.0。> [手风琴] v0.21 发布
>
> **2026-12-16**
>
> ## v0.21.0rc6
>
> ### 修复
>
> * 当模型提供者拒绝请求时（例如无效的 API 密钥或速率限制），显示可读消息和稳定的错误代码，而不是“发生内部错误”。适用于引发 langchain-core 模型错误的提供程序包（langchain-core 1.6.0 或更高版本）。
>
> **2026-12-15**
>
> ## v0.21.0rc5
>
> ### 修复
>
> * 更新线程事件流弃用警告：`@langchain/vue`、`@langchain/svelte` 或 `@langchain/angular` 1.x 上的应用程序现在从 `@langchain/langgraph-sdk` 移动到 `client.runs.stream`，因为这些软件包不再维护。
>
> **2026-12-14**
>
> ## v0.21.0rc4
>
> ### 修复
>
> * 修复了两个本地开发服务器在 Windows 上共享一个 SQLite 文件时出现的“数据库已锁定”错误
>
> ### 一般说明
>
> * 弃用线程事件流端点（`POST /threads/{thread_id}/stream/events`、其 WebSocket 和 `POST /threads/{thread_id}/commands`），这些端点现在发送 `Deprecation` 和 `Link` 标头并记录警告。使用`POST /threads/{thread_id}/runs/stream`和`GET /threads/{thread_id}/stream`代替，或将`@langchain/react`升级到2.0。
>
> **2026-12-11**
>
> ## v0.21.0rc3
>
> ### 修复
>
> * 修复了当 BYOC 或自托管部署使用组织范围的 LangSmith API 密钥时代理服务器启动失败的问题。
>
> **2026-12-10**
>
> ## v0.21.0rc2
>
> ### 安全
>> * 用meteorjson 替换orjson 以解决已公开的漏洞。在代理服务器映像中，导入 orjson 的代码现在会加载meteorjson。
>
> **2026-12-10**
>
> ## v0.21.0rc1
>
> ### 新功能
>
> * 添加线程 GIN 索引挂起列表（`LS_GIN_CLEANUP_ENABLED`、`LS_GIN_CLEANUP_INTERVAL_MS`）的选择加入后台清理，以防止在使用大型线程表创建运行时出现锁定超时。
> * 添加 `LS_APM_DATADOG_USE_EXTERNAL_AGENT` 将 Datadog 跟踪发送到现有 Datadog 代理（sidecar 或主机）而不是嵌入式代理
> * 将 `run_status` 事件添加到线程流（`lifecycle` 和 `run_modes` 模式），报告运行状态的每个更改，包括在开始之前排队或取消的运行。
> * 添加 `CORE_LOG_FILE` 将核心 gRPC 应用程序日志镜像到文件并支持基于重命名的轮换。
> * Cron 创建端点接受可选的 `cron_id` 和 `if_exists`（`raise` 或 `do_nothing`），因此客户端可以幂等地创建 cron。
> * 多进程调度会写入与单进程相同的运行开始、结果和失败日志行，并且每个日志行都会说明是平台还是部署的代码写入的 (`origin`)。
> * 将 A2UI v1.0 支持与 v0.9 一起添加到 A2A 端点，包括 UI 和代理之间的双向函数调用> * 在多进程调度中，日志行命名每次运行的执行程序进程，并且非 JSON 的执行程序输出将以其执行程序 ID 写入 JSON。
> * 通过在事件循环上内联序列化小流事件而不是将每个事件卸载到线程池，减少每个令牌的流开销。
> * 将 `lg_api_run_success_counter_total` 和 `lg_api_run_failed_terminal_counter_total`（由 `error_category` 标记）添加到所有部署的 Prometheus `/metrics` 端点，并将对已禁用代理 (`agent_disabled`) 和拒绝中断恢复 (`refused_resume`) 的调用计为运行失败。
> * 当调用者要求时，允许使用 `cache_set` 设置的服务器端缓存条目最多保留 7 天，并且 `swr` 条目最多保留 6 天。没有 TTL 的条目仍会在 24 小时后过期。
> * 为 `lg_api_http_requests_total` 中的 5xx 响应添加 `error_category` 标签，对在 `path="not-routed"` 下路由之前应答的请求进行计数，以及由自定义身份验证、优先级回调、路由和用户代码检查点导致的属性运行和 API 失败。访问记录器现在在自定义中间件之前运行：如果您记录请求标头并且您的中间件删除了敏感标头，请将其添加到`http.logging_headers.excludes`。
> * 运行接受 `langsmith_tracer.project_names`，最多 10 个额外 LangSmith 项目的列表，每个项目都会获取运行跟踪的副本。> * 通过传递原始 JSON 字节而无需中间解析，从而改善线程读取延迟和内存使用
>
> ### 修复
>
> * 当 Redis 达到其内存限制时，保持向实时订阅者流式传输事件，释放过期的流条目，以便 Redis 自行恢复，并告诉正在恢复的客户端有关无法存储的事件。
> * 修复了内存运行时 (`langgraph dev`) 上的线程流，当两个事件同时发布到一个线程时，有时会丢弃一个事件。
> * 将捆绑的 langgraph 升级到 1.2.25。节点写入的消息现在在 `updates` 流事件中携带其保存的 id，并且重播会保留这些 id。
> * 保留从同一服务器上阻止其他请求和运行流读取的长线程历史记录。
> * 修复回滚，将取消的运行的检查点保留在使用 DeltaChannel 的线程上，包括在挂起时回滚的运行。
> * 将 Deep Agents 移出线程状态的图像或文件（其 `deepagents_blob` 摘要）保留在线程转录本中，而不是删除它。
> * 将运行和扫描失败指标初始化为零，以便 Prometheus 在抓取基线后对第一个事件进行计数。
> * 修复了本地开发服务器在 Windows 上启动时间歇性的 `PermissionError`。> * 在状态更新后修复线程值和状态，该状态更新从过去的检查点分叉或更新子图，该子图在线程上存储分叉或子图状态。
> * 修复了当 `before` 是检查点配置时使用 `before` 的线程历史分页，这会在内存运行时再次返回最新的检查点，并在 Postgres 运行时的 Python 检查点上失败并返回 500。
> * Deep Agents 移出线程状态的图像或文件将其 `deepagents_blob` 摘要保留在转录数据块的 `extras` 下。
> * 保留加载或保存检查点时取消运行的原因。
> * 修复了在线程或运行本身被删除后继续运行、调用工具和写入检查点的运行。现在删除正在运行的运行还会释放其线程并开始该线程的下一个排队运行。弃用删除运行端点：改为使用 `action=rollback` 取消运行。
> * 修复了删除正在运行的运行，或使用 `action=rollback` 取消它，清除其线程在早期运行中出现的错误。
> * 减少使用 `select` 并启用 `LANGGRAPH_THREAD_HISTORY_MAX_STATE_BYTES` 的线程历史记录请求的序列化开销。> * 在启用异步发布队列时，在发布耗尽重试后，停止剩余运行的流发布，因此在流中断期间运行不再停止。超过流发布速率限制突发的单个事件将被替换为间隙，而不是使流失败。
> * 修复了 `keep_latest` 线程修剪和线程 TTL，在具有 DeltaChannel 的线程（例如深度代理线程）上保留每个检查点。现在，修剪仅保留读取每个线程最新状态所需的检查点。
>
> ### 安全
>
> * 阻止未经身份验证的 `/info` 端点报告工作区和部署 ID。
> * 更新捆绑的 Datadog init 二进制文件以解决易受攻击的依赖项。
> * 在所有平台上都需要加密 50.0.0 或更高版本，包括从源代码构建的 Intel macOS。
> * 在具有自定义身份验证的部署中，强制执行线程更新和删除权限，以取消连接以及删除助手及其线程。
>
> ### 一般说明
>
> * 需要 protobuf 7（7.35.1 或更高版本）和 grpcio 1.86。依赖项将 protobuf 固定在 7 以下的部署必须升级它们。

## v0.20

最新版本：`0.20.4`

### 变化

#### 新功能* 通过向接受事件流的客户端发送 SSE keepalive ping 来保持长时间运行的 MCP 工具调用处于活动状态
* 当部署有一个时，代理服务器会通过已验证的代理身份令牌在运行的元数据中设置`run_agent_identifier`，并删除调用者在元数据、可配置或上下文中发送的任何`run_agent_identifier`。
* 默认情况下，为运行 langgraph 1.2.15 或更高版本的 Postgres 部署启用协作耗尽和恢复。设置 `FF_RESUME_DRAINED_RUNS=false` 选择退出。
* 代理服务器映像现在使用 `EXPOSE` 声明其服务器端口 (8000)。
* 在公共指标中公开成功的多进程运行计数。
* 添加 `A2A_ALLOWED_DATA_MIME_TYPES` 设置，该设置允许具有列出的 MIME 类型的代理数据内容块作为 DataPart 传递通过 A2A 响应，并保留其元数据。
* 压缩 JSON 和文本回复，包括自定义路由，并为发送 `Accept-Encoding: zstd` 的客户端使用 zstd。
* 使用 zstd 为发送 `Accept-Encoding: zstd` 的客户端压缩事件流，并在每个事件后刷新。
* 添加`metadata_any`过滤器以进行线程搜索和线程计数。* 允许多进程调度 (`DISPATCH_MODE=multi-process`) 在并发运行之间共享 Python 执行器进程。 `N_JOBS_PER_WORKER`（默认 10）设置每个工作副本的并发运行总数； `N_PROCESSES`（默认为 1）将该容量分配给执行程序进程。
* 将 `refused_resume` 添加到运行中，当严格恢复拒绝运行的答案时设置。
* Cron 接受 `tools` 和 `lifecycle` 流模式，并且 `GET /info` 报告 `flags.cron_stream_lifecycle`。
* 添加 `LS_APM_DATADOG_USE_EXTERNAL_AGENT` 将 Datadog 跟踪发送到现有 Datadog 代理（sidecar 或主机）而不是嵌入式代理
* 添加 `CORE_LOG_FILE` 将核心 gRPC 应用程序日志镜像到文件并支持基于重命名的轮换。
* 针对每次运行状态更改，将 `run_status` 事件添加到线程流（`lifecycle` 和 `run_modes` 模式），当 Redis 达到其内存限制时继续流式传输到实时订阅者，并修复 `langgraph dev` 线程流有时会丢弃事件。
* 通过在事件循环上内联序列化小流事件而不是将每个事件卸载到线程池，减少每个令牌的流开销。
* 通过传递原始 JSON 字节而无需中间解析，从而改善线程读取延迟和内存使用

#### 修复* 修复当数据库写入停止响应时检查点写入无限期挂起的问题。 `CHECKPOINT_MAX_BATCH_SIZE`、`CHECKPOINT_BATCH_DELAY`、`CHECKPOINT_QUEUE_SIZE` 和 `CHECKPOINT_PEEK_TIMEOUT` 设置现已生效。
* uvloop升级到0.23.0，Python 3.14上的图可以调用`asyncio.create_task(..., eager_start=True)`。
* 修复了出口代理后面的自托管代理服务器的使用情况报告。使用情况报告客户端现在支持 `HTTP_PROXY`、`HTTPS_PROXY` 和 `NO_PROXY`。
* 修复了通过事件流 API 传输的运行中缺少的自定义事件、节点更新和检查点。
* 修复了来自事件流 API 的重播事件，显示重播时间而不是事件发生时间。
* 修复了同一线程上短暂锁争用期间运行创建失败的问题。
* 修复了线程 TTL `keep_latest` 和线程修剪不会从自定义检查点中删除旧检查点。
* 在事件流 `values` 事件中的消息上保留 `additional_kwargs`
* 防止终端运行失败指标在多进程模式下对失败的状态更新进行计数。
* 当只有一小部分检查点历史记录需要重播时，加快线程状态读取速度。
* 修复了没有它的 langgraph 版本上的 `/info` 报告 `strict_resume`，并加快了服务器启动速度。* 将捆绑的 langgraph 升级到 1.2.22。运行输出以及`values`和`updates`流事件中的中断现在包括`response_schema`（未设置时为`null`），并且在Postgres上，在关闭排水管时运行并在另一个工作线程上恢复。
* 修复了当线程上较早的延迟运行被取消时，延迟运行最多延迟一分钟启动的问题。
* 修复了删除运行并将其检查点保留在自定义检查点中的问题。
* 修复了当图形流速度快于服务器发布其事件（例如模型流令牌）时取消的运行完成其运行步骤并保存其输出的问题。
* 通过选择加入后台清理（`LS_GIN_CLEANUP_ENABLED`）缓解大线程 GIN 挂起列表导致的运行创建锁定超时。
* 保留从同一服务器上阻止其他请求和运行流读取的长线程历史记录。
* 将运行和扫描失败指标初始化为零，以便 Prometheus 在抓取基线后计算第一个事件。
* 在状态更新后修复线程值和状态，该状态更新从过去的检查点分叉或更新子图，该子图在线程上存储分叉或子图状态。* 修复了当 `before` 是检查点配置时使用 `before` 的线程历史分页，这会在内存运行时再次返回最新的检查点，并在 Postgres 运行时的 Python 检查点上失败并返回 500。
* Deep Agents 移出线程状态的图像或文件将其 `deepagents_blob` 摘要保留在转录数据块的 `extras` 下。
* 修复了 `keep_latest` 线程修剪和线程 TTL，在具有 DeltaChannel 的线程（例如深度代理线程）上保留每个检查点。现在，修剪仅保留读取每个线程最新状态所需的检查点。修复了回滚，将取消的运行的检查点保留在使用 DeltaChannel 的线程上，包括在挂起时回滚的运行。
* 修复了在线程或运行本身被删除后继续运行、调用工具和写入检查点的运行。现在删除正在运行的运行还会释放其线程并开始该线程的下一个排队运行。弃用删除运行端点：改为使用 `action=rollback` 取消运行。还修复了删除正在运行的运行，或使用`action=rollback`取消它，清除其线程在早期运行中出现的错误。
* 减少使用 `select` 并启用 `LANGGRAPH_THREAD_HISTORY_MAX_STATE_BYTES` 的线程历史记录请求的序列化开销。* 在启用异步发布队列时，在发布耗尽重试后，停止剩余运行的流发布，因此在流中断期间运行不再停止。超过流发布速率限制突发的单个事件将被替换为间隙，而不是使流失败。当调用者要求时，允许使用 `cache_set` 设置的服务器端缓存条目最多保留 7 天，而 `swr` 条目最多保留 6 天。没有 TTL 的条目仍会在 24 小时后过期。
* 修复了当 BYOC 或自托管部署使用组织范围的 LangSmith API 密钥时代理服务器启动失败的问题。
* 修复了当两个本地开发服务器在 Windows 上共享一个 SQLite 文件时出现“数据库已锁定”错误的问题
* 更新线程事件流弃用警告：`@langchain/vue`、`@langchain/svelte` 或 `@langchain/angular` 1.x 上的应用程序现在从 `@langchain/langgraph-sdk` 移动到 `client.runs.stream`，因为这些软件包不再维护。

＃＃＃＃ 安全* Wolfi -fips 映像中的 Python 包（psycopg、密码学、grpcio）现在使用映像的 FIPS 验证 OpenSSL，而不是它们自己的捆绑副本。
* 在 JavaScript 测试图中将 Hono 更新至 4.13.16，以修复依赖项安全问题。
* 更新了 JavaScript 依赖项，包括 Hono 及其 Node.js 服务器适配器中的安全修复程序。
* 更新了 Go 核心依赖项，包括针对格式错误的数据库响应和不安全重试的 pgx 修复。
* 阻止 cron 创建将客户端提供的 cron 元数据传递给自定义 `threads.read` 身份验证处理程序。处理程序应该返回一个过滤器而不是读取`value["metadata"]`。
* 防止回滚请求泄露自定义授权隐藏的线程上的线束使用情况。
* 将捆绑的 `langgraph-checkpoint-postgres` 升级到 3.1.3，这会拒绝图形代码中包含 `.` 的存储命名空间标签。
* 升级 Undici 以修复 CVE-2026-120415 (GHSA-9v6h-8rgp-m69f)
* 将锁定的 Vite 依赖项更新为修补版本。
* 将 Go 依赖项和 Go 工具链更新为修补版本，以解决已发布的安全建议。
* 停止自托管日志导出发送异常消息和回溯。* 需要密码学50或更高版本； Intel macOS 从源代码构建依赖关系。
* 用meteorjson 替换orjson 以解决已公开的漏洞。在代理服务器映像中，导入 orjson 的代码现在会加载meteorjson。

#### 一般说明

* 放弃对早于 1.2.6 的 langgraph 版本的支持，这修复了保存在父级命名空间下的嵌套子图检查点。
* 弃用线程事件流端点（`POST /threads/{thread_id}/stream/events`、其 WebSocket 和 `POST /threads/{thread_id}/commands`），它们现在发送 `Deprecation` 和 `Link` 标头并记录警告。请使用`POST /threads/{thread_id}/runs/stream`和`GET /threads/{thread_id}/stream`代替，或将`@langchain/react`升级到2.0。> [手风琴] v0.20 发布
>
> **2026-12-15**
>
> ## v0.20.4
>
> ### 修复
>
> * 更新线程事件流弃用警告：`@langchain/vue`、`@langchain/svelte` 或 `@langchain/angular` 1.x 上的应用程序现在从 `@langchain/langgraph-sdk` 移动到 `client.runs.stream`，因为这些软件包不再维护。
>
> **2026-12-14**
>
> ## v0.20.3
>
> ### 修复
>
> * 修复了两个本地开发服务器在 Windows 上共享一个 SQLite 文件时出现的“数据库已锁定”错误
>
> ### 一般说明
>
> * 弃用线程事件流端点（`POST /threads/{thread_id}/stream/events`、其 WebSocket 和 `POST /threads/{thread_id}/commands`），它们现在发送 `Deprecation` 和 `Link` 标头并记录警告。使用`POST /threads/{thread_id}/runs/stream`和`GET /threads/{thread_id}/stream`代替，或将`@langchain/react`升级到2.0。
>
> **2026-12-11**
>
> ## v0.20.2
>
> ### 修复
>
> * 修复了当 BYOC 或自托管部署使用组织范围的 LangSmith API 密钥时代理服务器启动失败的问题。
>
> **2026-12-10**
>
> ## v0.20.1
>
> ### 安全
>
> * 用meteorjson 替换orjson 以解决已公开的漏洞。在代理服务器映像中，导入 orjson 的代码现在会加载meteorjson。
>
> **2026-12-10**
>
> ## v0.20.0
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-12-10**
>
> ## v0.20.0rc7
>
> ### 新功能
>> * 通过在事件循环上内联序列化小流事件而不是将每个事件卸载到线程池，减少每个令牌的流开销。
> * 通过传递原始 JSON 字节而无需中间解析，从而改善线程读取延迟和内存使用
>
> ### 修复
>
> * 减少使用 `select` 并启用 `LANGGRAPH_THREAD_HISTORY_MAX_STATE_BYTES` 的线程历史记录请求的序列化开销。
> * 在启用异步发布队列时，在发布耗尽重试后，停止剩余运行的流发布，因此在流中断期间运行不再停止。超过流发布速率限制突发的单个事件将被替换为间隙，而不是使流失败。当调用者要求时，允许使用 `cache_set` 设置的服务器端缓存条目最多保留 7 天，而 `swr` 条目最多保留 6 天。没有 TTL 的条目仍会在 24 小时后过期。
>
> **2026-12-08**
>
> ## v0.20.0rc6
>
> ### 修复
>
> * Deep Agents 移出线程状态的图像或文件将其 `deepagents_blob` 摘要保留在转录数据块的 `extras` 下。> * 修复了 `keep_latest` 线程修剪和线程 TTL，在具有 DeltaChannel 的线程（例如深度代理线程）上保留每个检查点。现在，修剪仅保留读取每个线程最新状态所需的检查点。修复了回滚，将取消的运行的检查点保留在使用 DeltaChannel 的线程上，包括在挂起时回滚的运行。
> * 修复了在线程或运行本身被删除后继续运行、调用工具和写入检查点的运行。现在删除正在运行的运行还会释放其线程并开始该线程的下一个排队运行。弃用删除运行端点：改为使用 `action=rollback` 取消运行。还修复了删除正在运行的运行，或使用`action=rollback`取消它，清除其线程在早期运行中出现的错误。
>
> ### 安全
>
> * 需要密码学 50 或更高版本； Intel macOS 从源代码构建依赖关系。
>
> **2026-12-04**
>
> ## v0.20.0rc5
>
> ### 新功能
>
> * 针对每次运行状态更改，将 `run_status` 事件添加到线程流（`lifecycle` 和 `run_modes` 模式），当 Redis 达到其内存限制时继续流式传输到实时订阅者，并修复 `langgraph dev` 线程流有时会丢弃事件。
>
> ### 修复
>> * 修复了当 `before` 是检查点配置时使用 `before` 的线程历史分页，这会在内存运行时再次返回最新的检查点，并在 Postgres 运行时的 Python 检查点上失败并返回 500。
>
> **2026-12-04**
>
> ## v0.20.0rc4
>
> ### 修复
>
> * 在状态更新后修复线程值和状态，该状态更新从过去的检查点分叉或更新子图，该子图在线程上存储分叉或子图状态。
>
> **2026-12-02**
>
> ## v0.20.0rc3
>
> ### 新功能
>
> * 添加 `CORE_LOG_FILE` 将核心 gRPC 应用程序日志镜像到文件并支持基于重命名的轮换。
>
> ### 修复
>
> * 通过选择加入后台清理 (`LS_GIN_CLEANUP_ENABLED`) 缓解大线程 GIN 挂起列表导致的运行创建锁定超时。
> * 保留从同一服务器上阻止其他请求和运行流读取的长线程历史记录。
> * 将运行和扫描失败指标初始化为零，以便 Prometheus 在抓取基线后对第一个事件进行计数。
>
> **2026-11-30**
>
> ## v0.20.0rc2
>
> ### 新功能
>
> * 添加 `LS_APM_DATADOG_USE_EXTERNAL_AGENT` 将 Datadog 跟踪发送到现有 Datadog 代理（sidecar 或主机）而不是嵌入式代理
>
> **2026-11-25**
>
> ## v0.20.0rc1
>> ### 新功能
>
> * 通过向接受事件流的客户端发送 SSE keepalive ping 来保持长时间运行的 MCP 工具调用处于活动状态
> * 当部署有一个时，代理服务器通过已验证的代理身份令牌在运行的元数据中设置 `run_agent_identifier`，并删除调用者在元数据、可配置或上下文中发送的任何 `run_agent_identifier`。
> * 对于运行 langgraph 1.2.15 或更高版本的 Postgres 部署，默认启用协作耗尽和恢复。设置 `FF_RESUME_DRAINED_RUNS=false` 选择退出。
> * 代理服务器映像现在使用 `EXPOSE` 声明其服务器端口 (8000)。
> * 在公共指标中公开成功的多进程运行计数。
> * 添加 `A2A_ALLOWED_DATA_MIME_TYPES` 设置，该设置允许具有列出的 MIME 类型的代理数据内容块作为 DataPart 传递通过 A2A 响应，并保留其元数据。
> * 压缩 JSON 和文本回复，包括自定义路由，并为发送 `Accept-Encoding: zstd` 的客户端使用 zstd。
> * 使用 zstd 为发送 `Accept-Encoding: zstd` 的客户端压缩事件流，并在每个事件后刷新。
> * 添加 `metadata_any` 过滤器以进行线程搜索和线程计数。> * 允许多进程调度 (`DISPATCH_MODE=multi-process`) 在并发运行之间共享 Python 执行器进程。 `N_JOBS_PER_WORKER`（默认 10）设置每个工作副本的并发运行总数； `N_PROCESSES`（默认值 1）将该容量分配给执行程序进程。
> * 将 `refused_resume` 添加到运行中，当严格恢复拒绝运行的答案时设置。
> * Cron 接受 `tools` 和 `lifecycle` 流模式，并且 `GET /info` 报告 `flags.cron_stream_lifecycle`。
>
> ### 修复
>
> * 修复当数据库写入停止响应时检查点写入无限期挂起的问题。 `CHECKPOINT_MAX_BATCH_SIZE`、`CHECKPOINT_BATCH_DELAY`、`CHECKPOINT_QUEUE_SIZE` 和 `CHECKPOINT_PEEK_TIMEOUT` 设置现已生效。
> * 将uvloop升级到0.23.0，因此Python 3.14上的图可以调用`asyncio.create_task(..., eager_start=True)`。
> * 修复了出口代理后面的自托管代理服务器的使用情况报告。使用情况报告客户端现在支持 `HTTP_PROXY`、`HTTPS_PROXY` 和 `NO_PROXY`。
> * 修复了通过事件流 API 传输的运行中缺少的自定义事件、节点更新和检查点。
> * 修复了来自事件流 API 的重播事件，显示重播时间而不是事件发生时间。
> * 修复了同一线程上短暂锁争用期间运行创建失败的问题。
> * 修复了线程 TTL `keep_latest` 和线程修剪不会从自定义检查点中删除旧检查点。> * 在事件流 `values` 事件中的消息上保留 `additional_kwargs`
> * 防止终端运行失败指标在多进程模式下对失败的状态更新进行计数。
> * 当只有一小部分检查点历史记录需要重播时，加快线程状态读取速度。
> * 修复了 `/info` 在没有它的 langgraph 版本上报告 `strict_resume` 的问题，并加快服务器启动速度。
> * 将捆绑的 langgraph 升级到 1.2.22。运行输出以及`values`和`updates`流事件中的中断现在包括`response_schema`（未设置时为`null`），并且在Postgres上，在关闭排水管时运行并在另一个工作线程上恢复。
> * 修复了当线程上较早的延迟运行被取消时，延迟运行最多延迟一分钟启动的问题。
> * 修复了删除运行并将其检查点保留在自定义检查点中的问题。
> * 修复了取消的运行，当图形流的速度快于服务器发布其事件的速度时（例如模型流令牌），完成其运行步骤并保存其输出。
>
> ### 安全
>
> * Wolfi -fips 映像中的 Python 包（psycopg、密码学、grpcio）现在使用映像的 FIPS 验证 OpenSSL，而不是它们自己的捆绑副本。> * 在 JavaScript 测试图中将 Hono 更新至 4.13.16 以修复依赖项安全问题。
> * 更新了 JavaScript 依赖项，包括 Hono 及其 Node.js 服务器适配器中的安全修复程序。
> * 更新了 Go 核心依赖项，包括针对格式错误的数据库响应和不安全重试的 pgx 修复。
> * 将 OpenTelemetry API 更新到 1.45.2 并调整其跟踪依赖项以进行安全修复。
> * 阻止 cron 创建将客户端提供的 cron 元数据传递给自定义 `threads.read` 身份验证处理程序。处理程序应该返回一个过滤器而不是读取`value["metadata"]`。
> * 防止回滚请求泄露自定义授权隐藏的线程上的线束使用情况。
> * 将捆绑的 `langgraph-checkpoint-postgres` 升级到 3.1.3，这会拒绝图形代码中包含 `.` 的存储命名空间标签。
> * 升级 Undici 以修复 CVE-2026-120415 (GHSA-9v6h-8rgp-m69f)
> * 将锁定的 Vite 依赖项更新为修补版本。
> * 将 Go 依赖项和 Go 工具链更新为修补版本，以解决已发布的安全建议。
> * 停止自托管日志导出发送异常消息和回溯。
>
> ### 一般说明
>> * 放弃对早于 1.2.6 的 langgraph 版本的支持，这修复了保存在父级命名空间下的嵌套子图检查点。

## v0.19

最新版本：`0.19.6`

### 变化

#### 新功能

* `langgraph dev` 运行在带有 SQLite 的 Go 核心上，更紧密地匹配已部署的服务器。
* 仅在 0.19 上，将 `FF_INMEM_CORE=false` 设置为在 Python 内存运行时而不是 Go 核心上运行 `langgraph dev`；如果您的环境还没有安装`langgraph-runtime-inmem>=0.39,<0.40`。一个运行时保存的数据不会出现在另一运行时中。
* 压缩 JSON 和文本回复，包括自定义路由，并为发送 `Accept-Encoding: zstd` 的客户端使用 zstd。
* 使用 zstd 为发送 `Accept-Encoding: zstd` 的客户端压缩事件流，并在每个事件后刷新。
* 当部署有一个时，代理服务器会通过已验证的代理身份令牌在运行的元数据中设置`run_agent_identifier`，并删除调用者在元数据、可配置或上下文中发送的任何`run_agent_identifier`。
* Cron 接受 `tools` 和 `lifecycle` 流模式，并且 `GET /info` 报告 `flags.cron_stream_lifecycle`。
* 添加 `A2A_ALLOWED_DATA_MIME_TYPES` 设置，该设置允许具有列出的 MIME 类型的代理数据内容块作为 DataPart 传递通过 A2A 响应，并保留其元数据。* 添加 `LS_APM_DATADOG_USE_EXTERNAL_AGENT` 将 Datadog 跟踪发送到现有 Datadog 代理（sidecar 或主机）而不是嵌入式代理
* 添加 `CORE_LOG_FILE` 将核心 gRPC 应用程序日志镜像到文件并支持基于重命名的轮换。
* 默认情况下打开优化流式传输 (`FF_OPTIMIZED_STREAMING`)。运行联接和线程流读取每个运行的存储事件，并且来自检查点的联接会恢复任何运行，而不仅仅是使用 `stream_resumable` 创建的运行。要关闭它，请在升级后在其自己的部署中设置`FF_OPTIMIZED_STREAMING=false`。如果您设置了`FF_OPTIMIZED_STREAMING=true`，请在本次升级期间以及之后至少一个小时内保留它。在 Redis 集群上，删除显式 `true` 需要两次部署。步骤请参见[⟦T273⟧](/langsmith/env-var-cloud#ff_optimized_streaming)。
* 将每个运行的流事件存储在 Redis 中`RESUMABLE_STREAM_TTL_SECONDS`（默认为 2 分钟），无论 `stream_resumable` 说什么，这样客户端就可以重新加入任何运行，并且从一开始就加入的线程流会重播仍在该窗口中的每个运行。这些事件的 Redis 内存可以达到每秒运行流的字节数，乘以 `RESUMABLE_STREAM_TTL_SECONDS` 的两倍，乘以 1.35。请参阅[Size Redis memory for streaming](/langsmith/agent-server-scale#size-redis-memory-for-streaming)。
* 添加一个 `namespace` 查询参数来运行流（`GET /threads/{thread_id}/runs/{run_id}/stream`、`POST /threads/{thread_id}/runs/stream` 和 `POST /runs/stream`），因此客户端可以流式传输一个对话：主代理 (`namespace=`) 或一个子代理 (`namespace=tools:<task_id>`)，每个都没有启动子代理。* 将 `checkpoint_id` 添加到运行连接流，以便加载线程状态的客户端在该检查点之后重新加入运行，而不是重播它。当客户端应接收的事件可能丢失时，流会发送 `gap` 事件，并且运行联接会拒绝格式错误的 `Last-Event-ID` 或 `checkpoint_id` 422。
* 运行流现在以 `end` 事件结束，该事件说明运行如何结束：`success`（当运行因中断而停止时也是如此）、`error`、`timeout`、`interrupted`（取消）或`rollback`（用于无状态运行）。检查最后一个事件以发现故障的代码应该改为查找 `error` 事件。
* 运行流接受`lifecycle`流模式，该模式在每个子代理启动和结束时发送一个事件，并带有启动它的工具调用的ID。 `tools` 流模式现在以 React `useStream` 钩子读取的形式发送工具事件（langgraph 1.2.19 或更高版本，或者 @langchain/langgraph 1.6.0 或更高版本）。除了 `langgraph dev` 之外，名为 `stream_mode` 的联接也会接收每个尝试的 `metadata` 事件。
* 按 ID 应答中断的运行现在会告诉线程的其他客户端是哪些：线程流获取 `interrupts` 事件，事件流 API 客户端获取 `input.answered`，因此其他选项卡可以隐藏它们。* `lifecycle` 模式下的线程流现在也发送 `interrupts` 事件，包括在 `langgraph dev` 上，因此观看线程的客户端了解哪个中断了另一个客户端的应答。

#### 修复

* 修复了在图对检查点的请求超时后，JS 图的检查点写入继续运行的问题。
* 修复了按优先级队列指标，仅计算可以启动的运行，并将它们重命名为 `lg_api_num_startable_runs` 和 `lg_api_startable_runs_wait_time_{max,med}`； `queue.by_priority` 下的`/metrics?format=json` 键更改为匹配。
* 修复了存储读取超过 4 MiB 时失败并出现 `RESOURCE_EXHAUSTED` 的问题。
* 修复了通过事件流 API 传输的运行中缺少的自定义事件、节点更新和检查点。
* 修复了来自事件流 API 的重播事件，显示重播时间而不是事件发生时间。
* 修复了出口代理后面的自托管代理服务器的使用情况报告。使用情况报告客户端现在支持 `HTTP_PROXY`、`HTTPS_PROXY` 和 `NO_PROXY`。
* 当只有一小部分检查点历史记录需要重播时，加快线程状态读取速度。* 修复了当部署的要求替换基础映像中捆绑的软件包（例如`mcp`）时代理服务器无法启动的问题，因为仍会导入来自映像版本的过时编译文件。还修复了没有它的 langgraph 版本上的 `/info` 报告 `strict_resume`。
* 修复了当图形流速度快于服务器发布其事件（例如模型流令牌）时取消的运行完成其运行步骤并保存其输出的问题。
* 将运行和扫描失败指标初始化为零，以便 Prometheus 在抓取基线后计算第一个事件。
* 当 Redis 达到内存限制时，保持向实时订阅者流式传输事件，释放过期的流条目，以便 Redis 自行恢复，并告诉正在恢复的客户端有关无法存储的事件。
* 修复了在开始之前取消的运行连接，或者已经结束的运行连接，不返回任何结果：运行流连接现在以运行错误结束，并且 `/join` 和 `/wait` 将其返回为 `__error__`。* 当运行流式传输子图 (`stream_subgraphs=True`) 时，仅从根图存储线程的 `status`、`values` 和 `interrupts` 以及 Webhook 的 `values`，与不流式传输子图的运行相同。以前，子图的最后一个检查点可能成为线程的存储状态。当子图等待中断时，`GET /threads/{thread_id}`不再返回子图节点写入的值；从 `GET /threads/{thread_id}/state?subgraphs=true` 中暂停任务的 `state` 中读取它们。当恢复的任务失败时，还会在线程上保留中断。
* 修复了本地开发服务器在 Windows 上启动时间歇性的 `PermissionError`。
* 修复了当 BYOC 或自托管部署使用组织范围的 LangSmith API 密钥时代理服务器启动失败的问题。

#### 安全

* 将捆绑的 langgraph 升级到 1.2.14 (GHSA-3fx2-cqw9-xr3c)，将 langgraph-checkpoint-postgres 升级到 3.1.3 (GHSA-6hmw-9432-67qq)。运行输出以及`values`和`updates`流事件中的中断现在包括`response_schema`（未设置时为`null`）。
* 需要密码学50或更高版本； Intel macOS 从源代码构建依赖关系。
* 用meteorjson 替换orjson 以解决已公开的漏洞。在代理服务器映像中，导入 orjson 的代码现在会加载meteorjson。

#### 一般说明* 代理服务器 OpenAPI 规范现在的标题为“LangSmith 代理服务器”。

> [手风琴] v0.19 发布
>
> **2026-12-11**
>
> ## v0.19.6
>
> ### 修复
>
> * 修复了当 BYOC 或自托管部署使用组织范围的 LangSmith API 密钥时代理服务器启动失败的问题。
>
> **2026-12-10**
>
> ## v0.19.5
>
> ### 修复
>
> * 修复了本地开发服务器在 Windows 上启动时间歇性的 `PermissionError`。
>
> ### 安全
>
> * 用meteorjson 替换orjson 以解决已公开的漏洞。在代理服务器映像中，导入 orjson 的代码现在会加载meteorjson。
>
> **2026-12-10**
>
> ## v0.19.4
>
> ### 安全
>
> * 需要密码学 50 或更高版本； Intel macOS 从源代码构建依赖关系。
>
> **2026-12-03**
>
> ## v0.19.3
>
> ### 新功能
>
> * 添加 `CORE_LOG_FILE` 将核心 gRPC 应用程序日志镜像到文件并支持基于重命名的轮换。
>
> ### 修复
>
> * 将运行和扫描失败指标初始化为零，以便 Prometheus 在抓取基线后对第一个事件进行计数。> * 当 Redis 达到其内存限制时，保持向实时订阅者流式传输事件，释放过期的流条目，以便 Redis 自行恢复，并告诉正在恢复的客户端有关无法存储的事件。
>
> **2026-12-01**
>
> ## v0.19.2
>
> ### 新功能
>
> * 添加 `LS_APM_DATADOG_USE_EXTERNAL_AGENT` 将 Datadog 跟踪发送到现有 Datadog 代理（sidecar 或主机）而不是嵌入式代理
>
> **2026-11-26**
>
> ## v0.19.1
>
> ### 新功能
>
> * 添加 `A2A_ALLOWED_DATA_MIME_TYPES` 设置，该设置允许具有列出的 MIME 类型的代理数据内容块作为 DataPart 传递通过 A2A 响应，并保留其元数据。
>
> **2026-11-25**
>
> ## v0.19.0
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-11-25**
>
> ## v0.19.0rc11
>
> ### 新功能
>
> * Cron 接受 `tools` 和 `lifecycle` 流模式，并且 `GET /info` 报告 `flags.cron_stream_lifecycle`。
>
> ### 修复
>
> * 修复了取消的运行，当图形流的速度快于服务器发布其事件的速度时（例如模型流令牌），完成其运行步骤并保存其输出。
>
> **2026-11-23**
>
> ## v0.19.0rc10
>
> ### 新功能
>> * 当部署有一个时，代理服务器通过已验证的代理身份令牌在运行的元数据中设置 `run_agent_identifier`，并删除调用者在元数据、可配置或上下文中发送的任何 `run_agent_identifier`。
>
> **2026-11-23**
>
> ## v0.19.0rc9
>
> ### 新功能
>
> * 使用 zstd 为发送 `Accept-Encoding: zstd` 的客户端压缩事件流，在每个事件后刷新。
>
> **2026-11-20**
>
> ## v0.19.0rc8
>
> ### 新功能
>
> * 压缩 JSON 和文本回复，包括自定义路由，并为发送 `Accept-Encoding: zstd` 的客户端使用 zstd。
>
> ### 修复
>
> * 修复了当部署的要求替换基础映像中捆绑的软件包（例如`mcp`）时，代理服务器无法启动的问题，因为仍会导入来自映像版本的过时编译文件。还修复了没有它的 langgraph 版本上的 `/info` 报告 `strict_resume`。
>
> ### 安全
>
> * 将捆绑的 langgraph 升级到 1.2.14 (GHSA-3fx2-cqw9-xr3c)，将 langgraph-checkpoint-postgres 升级到 3.1.3 (GHSA-6hmw-9432-67qq)。运行输出以及`values`和`updates`流事件中的中断现在包括`response_schema`（未设置时为`null`）。
>
> **2026-11-19**
>
> ## v0.19.0rc7
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>> **2026-11-19**
>
> ## v0.19.0rc6
>
> ### 修复
>
> * 当只有一小部分检查点历史记录需要重播时，加快线程状态读取速度。
>
> **2026-11-18**
>
> ## v0.19.0rc5
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-11-16**
>
> ## v0.19.0rc4
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-11-16**
>
> ## v0.19.0rc3
>
> ### 修复
>
> * 修复了出口代理后面的自托管代理服务器的使用情况报告。使用情况报告客户端现在支持 `HTTP_PROXY`、`HTTPS_PROXY` 和 `NO_PROXY`。
>
> **2026-11-13**
>
> ## v0.19.0rc2
>
> ### 修复
>
> * 修复了通过事件流 API 传输的运行中缺少的自定义事件、节点更新和检查点。
> * 修复了来自事件流 API 的重播事件，显示重播时间而不是事件发生时间。
>
> **2026-11-12**
>
> ## v0.19.0rc1
>
> ### 新功能
>
> * `langgraph dev` 运行在带有 SQLite 的 Go 核心上，更紧密地匹配已部署的服务器。> * 仅在 0.19 上，将 `FF_INMEM_CORE=false` 设置为在 Python 内存运行时而不是 Go 核心上运行 `langgraph dev`；如果您的环境还没有安装`langgraph-runtime-inmem>=0.39,<0.40`。一个运行时保存的数据不会出现在另一运行时中。
> * 默认情况下打开优化流式传输 (`FF_OPTIMIZED_STREAMING`)。运行联接和线程流读取每个运行的存储事件，并且来自检查点的联接会恢复任何运行，而不仅仅是使用 `stream_resumable` 创建的运行。要关闭它，请在升级后在其自己的部署中设置`FF_OPTIMIZED_STREAMING=false`。如果您设置了`FF_OPTIMIZED_STREAMING=true`，请在本次升级期间以及之后至少一个小时内保留它。在 Redis 集群上，删除显式 `true` 需要两次部署。步骤请参见[⟦T363⟧](/langsmith/env-var-cloud#ff_optimized_streaming)。
> * 将每个运行的流事件存储在 Redis 中`RESUMABLE_STREAM_TTL_SECONDS`（默认为 2 分钟），无论 `stream_resumable` 说什么，这样客户端就可以重新加入任何运行，并且从开始加入的线程流会重播仍在该窗口中的每个运行。这些事件的 Redis 内存可以达到每秒运行流的字节数，乘以 `RESUMABLE_STREAM_TTL_SECONDS` 的两倍，乘以 1.35。参见[Size Redis memory for streaming](/langsmith/agent-server-scale#size-redis-memory-for-streaming)。
> * 添加一个 `namespace` 查询参数来运行流（`GET /threads/{thread_id}/runs/{run_id}/stream`、`POST /threads/{thread_id}/runs/stream` 和 `POST /runs/stream`），因此客户端可以流式传输一个对话：主代理 (`namespace=`) 或一个子代理 (`namespace=tools:<task_id>`)，每个对话都没有启动子代理。> * 将 `checkpoint_id` 添加到运行连接流，以便加载线程状态的客户端在该检查点之后重新加入运行，而不是重播它。当客户端应接收的事件可能丢失时，流会发送 `gap` 事件，并且运行联接会拒绝格式错误的 `Last-Event-ID` 或 `checkpoint_id` 422。
> * 运行流现在以 `end` 事件结束，该事件说明运行如何结束：`success`（当运行因中断而停止时也是如此）、`error`、`timeout`、`interrupted`（取消）或`rollback`（用于无状态运行）。检查最后一个事件以发现失败的代码应该改为查找 `error` 事件。
> * 运行流接受 `lifecycle` 流模式，该模式在每个子代理启动和结束时发送一个事件，并带有启动它的工具调用的 ID。 `tools` 流模式现在以 React `useStream` 钩子读取的形式发送工具事件（langgraph 1.2.19 或更高版本，或者 @langchain/langgraph 1.6.0 或更高版本）。除了 `langgraph dev` 之外，名为 `stream_mode` 的联接也会接收每个尝试的 `metadata` 事件。
> * 按 ID 应答中断的运行现在会告诉线程的其他客户端是哪些：线程流获取 `interrupts` 事件，事件流 API 客户端获取 `input.answered`，因此其他选项卡可以隐藏它们。> * `lifecycle` 模式下的线程流现在也会发送 `interrupts` 事件，包括在 `langgraph dev` 上，因此观看线程的客户端可以了解哪个中断了另一个客户端的应答。
>
> ### 修复
>
> * 修复了在图对检查点的请求超时后，JS 图的检查点写入继续运行的问题。
> * 修复了按优先级队列指标，仅对可以启动的运行进行计数，并将其重命名为 `lg_api_num_startable_runs` 和 `lg_api_startable_runs_wait_time_{max,med}`； `queue.by_priority` 下的`/metrics?format=json` 键更改为匹配。
> * 修复了存储读取超过 4 MiB 时失败并出现 `RESOURCE_EXHAUSTED` 的问题。
> * 修复了在开始之前取消的运行连接，或者已经结束的运行连接，不返回任何结果：运行流连接现在以运行错误结束，并且 `/join`​​ 和 `/wait` 将其返回为 `__error__`。> * 当运行流式传输子图 (`stream_subgraphs=True`) 时，仅从根图存储线程的 `status`、`values` 和 `interrupts` 以及 Webhook 的 `values`，与不流式传输子图的运行相同。以前，子图的最后一个检查点可能成为线程的存储状态。当子图等待中断时，`GET /threads/{thread_id}`不再返回子图节点写入的值；从 `GET /threads/{thread_id}/state?subgraphs=true` 中暂停任务的 `state` 中读取它们。当恢复的任务失败时，还会在线程上保留中断。
>
> ### 一般说明
>
> * 代理服务器 OpenAPI 规范现在的标题为“LangSmith 代理服务器”。

## v0.18

最新版本：`0.18.9`

### 变化

#### 新功能* 当部署在准备就绪之前停止时，关闭日志现在会报告哪个启动阶段被卡住以及卡住了多长时间，包括该阶段是客户图形代码时的指导。
* 更新了 CI 基础设施，以针对具有隔离基线的特定协议修订运行 MCP 一致性测试 (`0.2.0-alpha.12`)。
* MCP 端点现在还接受 MCP 修订版 2026-07-28 上的客户端，这些客户端通过每个请求发送其协议版本和功能，并使用 `server/discover` 发现服务器。
* 添加了 `FF_RESUME_DRAINED_RUNS` 以从检查点恢复由 `RunControl.request_drain()` 停止的运行，而不是让它们失败。部署依赖项中需要 langgraph 1.2.15+；在较旧的 langgraph 上，该标志将被忽略并出现启动警告。
* 在运行 langgraph 1.2.15 或更高版本并启用 `FF_RESUME_DRAINED_RUNS` 的 Postgres 支持的部署上，当副本关闭时，将运行中的运行移交给另一个副本。
* 添加`LANGGRAPH_THREAD_HISTORY_MAX_STATE_BYTES`（默认关闭）以限制一个历史请求返回的线程状态数量。设置后，历史记录将返回最新状态，然后在超出限制的条目之前停止。* GET 和 POST /threads//history 接受 `select` 仅返回每个状态的命名字段，包括状态值的单个键，例如 `values.messages`。在 Postgres 支持的服务器上，`select` 还可以防止服务器加载未选择的状态。
* 支持 OpenTelemetry SDK 1.45 和 Prometheus 导出器 0.66。 Prometheus 指标现在包括`otel_scope_*` 标签，资源属性包括`service.instance.id`。
* JS 图可以使用 SDK 客户端调用自己的部署，使用 `langgraph_api:url` 上下文变量作为其 `apiUrl`，包括在自定义身份验证下。
* 版本 2026-07-28 上支持表单获取的 MCP 客户端现在，当图形在 `interrupt()` 上暂停并出现文本问题时，会要求输入内容，并且工具调用将恢复并显示答案。
* 修订版 2026-07-28 上未声明表单获取的 MCP 客户端现在会收到错误 -32021，当工具因表单可以回答的问题而暂停时，会命名该功能，而不是明确的错误结果。
* 修订版 2026-07-28 上的 MCP 客户端现在可以获得声明 `response_schema` 的中断的键入表单，以及通过 `langchain.mcp` 或 `@langchain/mcp-adapters` 调用 MCP 工具的图表，将这些工具的表单和 URL 问题传递给客户端。* 修订版 2026-07-28 的 MCP 客户端现在可以在 Python 和 JS 中以批处理和每次调用模式批准、编辑、拒绝或应答 LangChain 的人机交互中间件暂停的工具调用。
* 运行尝试现在存储在 postgres 中。请注意，在推出此更改期间，活动运行的运行时间可能会超过分配的失败重试次数。
* 添加一个功能标志以选择进入多进程执行模式，该模式会启动单独的 python 进程来执行运行。设置 `DISPATCH_MODE=multi-process` 以便 Go 队列工作线程声明后台运行并执行它们。这是积极开发中的测试版功能。目前仅适用于 python。
* 在多进程模式下发出终端运行故障指标（`lg_api_run_failed_terminal_counter`，标记为`error_category`）和清理器故障指标（`lg_api_sweep_failed_counter`）。
* 添加 `CORE_LOG_FILE` 将核心 gRPC 应用程序日志镜像到文件并支持基于重命名的轮换。

#### 修复* MCP 工具结果现在是 JSON，而不是 Python repr() 文本，失败的运行包含错误消息，并且在 Interrupt() 上暂停的工具返回显式错误结果，而不是看起来成功。
* 在工作日志中保留通过 HTTP 事件流命令启动或恢复的运行的请求 ID。
* 修复了在故障转移或缩减删除 Redis 节点后在取消或回滚请求后继续运行的 Redis 集群上运行的问题。
* 修复了 A2A SendMessage 忽略非阻塞配置的问题。
* 修复了当中断仍在运行时`input.respond`因`no_such_interrupt`而失败的问题；现在，答案已排队并在运行暂停时应用。
* 修复了当引发中断的运行失败、超时或被取消或从较早的检查点开始时，`input.respond` 使用 `no_such_interrupt` 拒绝中断。
* 忽略在运行或 cron 的 `config.configurable`、`context` 或 `checkpoint` 中发送的 `cron_id`；服务器将其设置为 cron 运行。
* 当线程在多个中断上暂停时发送的 `run.start` 输入现在返回 `invalid_argument` 并使线程保持暂停状态，而不是启动失败的运行。* 当服务器保留的键（例如 cron_id 和 **after_seconds**）到达 v2 事件流 run.start 配置、cron 的存储检查点或与 http.configurable_headers 匹配的请求标头时，会忽略它们，就像 REST 路由已经对请求主体所做的那样。
* 降低流 v2 SSE 连接的代理服务器内存使用量，不再保留每次运行事件重播缓冲区。
* 线程事件流现在拒绝调用者在流式传输之前无法读取的线程：`POST /threads/{thread_id}/stream/events` 返回 403 或 404，而不是带有错误帧的 200（对于格式错误的线程 ID 为 422），并且 WebSocket 端点以 4403、4404 或 4422 关闭。
* 在运行期间使用 `run.start` 发送的消息现在会立即排队，而不是最多等待 5 秒，并且在应答中断正在运行时或取消没有打开的运行后发送时不再丢失。
* 修复了运行取消，以便工作线程在取消期间启动的运行仍会停止，在取消期间完成的运行保持其最终状态，并且正在运行的运行在一个心跳间隔内停止，即使它们的取消信号丢失。* 修复了 Redis 运行队列同时启动一个线程的两次运行的问题，并在取消或删除挂起的运行后保持线程的下一次运行继续进行。
* 通过向跨源请求公开 `Location` 标头，让浏览器客户端在连接断开后恢复运行流。
* 修复了 v3 流以尊重 Python 和 JavaScript 图形的图形输出模式。
* MCP 端点现在在官方 MCP Python SDK 上运行。 GET 和 DELETE 返回 405，错误的 Accept 标头返回 406，未知的 MCP-Protocol-Version 标头返回 400。
* 修复了使用 gRPC 检查指针时工厂图的历史记录和状态操作失败的问题。
* 再次在运行路线上接受 `stream_mode` `"tools"`，因此跟踪工具进度的 `useStream` 应用程序可以发送消息。这些路线尚不传输工具事件。
* 线程流遵循 `threads.join_stream` (Python) 和 `threads.joinStream` (JS) 发送的 `stream_mode` 过滤器，而不是返回每个事件。
* 流事件无法发布的运行现在完成，而不是提前停止并被记录为成功，超时运行以 `error` 事件结束其流，而 `messages` 流模式下的可恢复运行在重新加入时重播其消息事件。* 修复了以 `messages` 模式流式传输的 JS 图形，其中子图从不发送 `messages/complete`，以及时不时崩溃的 JS 图形进程，然后在第四次退出时不再停止整个服务器。
* 修复核心重新启动后长达 90 秒的 API 错误，并放弃持有服务器资源的线程流，直到它们被垃圾收集。
* 修复了 `http.disable_event_streaming`，该问题被忽略并导致 v2 事件流挂载。
* 结束客户端已停止读取 2 分钟的流响应，而不是无限期地保持其流打开。
* 修复了曾经使用事件流端点以事件流格式而不是其请求的流模式进行流的线程上运行的问题。
* 修复了 Playwright 的浏览器驱动程序和其他从工作线程启动的子进程无法在 LangSmith 部署上启动的问题。
* 断开连接后，`runs.join_stream` 和 `runs.join` 会重新连接相同的 `stream_mode` 和 `cancel_on_disconnect`，而不是断开它们。
* 修复了首次运行使用带有 DeltaChannel 的 `durability="exit"` 的线程历史记录和检查点清理失败的问题。* 无状态运行现在返回指向运行的 `Location` 和 `Content-Location` 标头，因此客户端可以重新连接到已删除的无状态流，并且 SDK `on_run_created` 回调接收运行的临时 `thread_id`。
* 设置 `http.disable_webhooks` 时，忽略运行和 cron 请求中的 `webhook` 字段，因此服务器不再解析或存储客户端提供的 URL。
* 修复了客户端停止读取后 Redis 流读取失败时 Go 核心中的 goroutine 泄漏（优化流）。
* 修复了线程流以 `Last-Event-ID` 为 `0` 或毫秒时间戳不返回任何事件以及 `<ms>-*` id 在线程和运行流上失败的问题。
* 使用 `Last-Event-ID` 恢复 `langgraph dev` 中的流不再跳过同一毫秒内发布的事件。
* 修复了 JS 图表在传统 `messages` 模式下在两个消息 ID 下流式传输一个 Anthropic 回复的问题。
* 线程流现在接受负数`Last-Event-ID`，例如`-1`，就像 run join 所做的那样，并重播每个事件。
* 修复了 `langgraph dev` 让线程的下一次运行在中断的运行停止之前开始，中断不停止超过四分钟的运行，以及在重新启动重新运行运行之前请求回滚。* 修复了 `langgraph dev` 中的内存泄漏，其中每个关闭的线程流都留下一个不断接收状态更新的队列。
* `stream_mode="events"` 现在会忽略标记为 `nostream` 的运行事件（LangGraph.js 中的`langsmith:nostream`），就像 `messages` 流模式一样。
* 恢复中断和回滚流运行的终端错误事件，包括可恢复流上的中断重放，并将用户中断报告为中断而不是 v2 流上的失败。
* 修复了当 `stream_mode` 列出多种模式时，`GET /threads/{thread_id}/runs/{run_id}/stream` 仅返回一种模式，如 Python SDK 和 JS SDK 1.12+ 发送。
* 修复了 redis 重新启动时工作进程心跳可能会丢失，从而导致所有活动运行被清除的错误。工作人员心跳现在写入 postgres。 （redis 心跳也会保留到`0.19.0`，以便在升级期间向后兼容）。
* 停止将运行上下文和其他内部运行配置复制到每个检查点的元数据中，因此检查点行不再随着运行上下文的大小而增长。
* 修复了启用自定义路由身份验证或身份验证优先中间件排序时包含 FastAPI 的路由器的启动失败问题，同时保留身份验证和中间件的嵌套路由路径参数。* 忽略优先级回调返回的`fairness_weight`，并发出警告，而不是使运行失败。
* 发布 langgraph-sdk 0.4.12。它的 `PrioritySettings` 不再提供 `fairness_weight`，并且它的文档现在声明 -5 首先运行，与服务器匹配。
* 当`DISPATCH_MODE`设置为`multi-process`时公开队列循环指标。
* 允许在代理服务器映像和用户图依赖项中使用 redis-py 8.x。
* 减少大型线程上线程获取和搜索响应的内存使用，因为不再对线程值进行解码和重新编码。
* 修复了当线程传输大型状态（超过 8 MB）的时间间隔超过一分钟时，LangSmith 托管部署中的实时流中丢弃的事件。
* 在线程等待中断时使用分叉检查点修复`run.start`：它现在从该检查点开始新的运行，而不是应答中断，或者在有几个中断待处理时被拒绝。
* 在页面中而不是在 Redis 中重播运行的存储事件，因此重新加入长时间运行不再会导致其他客户端的 Redis 停顿
* 修复了按优先级队列指标，仅计算可以启动的运行，并将它们重命名为 `lg_api_num_startable_runs` 和 `lg_api_startable_runs_wait_time_{max,med}`； `queue.by_priority` 下的 `/metrics?format=json` 键更改为匹配。
* 修复了存储读取超过 4 MiB 时失败并出现 `RESOURCE_EXHAUSTED` 的问题。* 修复了出口代理后面的自托管代理服务器的使用情况报告。使用情况报告客户端现在支持 `HTTP_PROXY`、`HTTPS_PROXY` 和 `NO_PROXY`。
* 修复了当部署的要求替换基础映像中捆绑的软件包（例如`mcp`）时代理服务器无法启动的问题，因为仍会导入来自映像版本的过时编译文件。
* 将运行和扫描失败指标初始化为零，以便 Prometheus 在抓取基线后计算第一个事件。

＃＃＃＃ 安全* 图表中的存储操作现在拒绝空或包含 `.` 的命名空间标签，如 HTTP 存储 API 所做的那样，因此此类标签无法再读取或更改另一个命名空间的项目。
* 更新 Python 依赖项以解决已知的安全漏洞。
* MCP 端点现在会在每个 MCP 修订版上拒绝其 `Origin` 标头服务器 CORS 设置不允许的请求 (HTTP 403)，以阻止 DNS 重新绑定。始终允许环回源，并且 `*` 通配符不允许其他源，因此请在 `CORS_ALLOW_ORIGINS` 或 `CORS_CONFIG` 中列出浏览器 MCP 客户端的源。还修复了 `CORS_CONFIG` 仅允许 `allow_origin_regex` 允许每个来源。
* 更新 Go 版本以减轻 eMudhra 证书颁发机构的危害。
* 更新 Python 证书信任包。
* 修补代理服务器网络和跟踪依赖性。
* 更新捆绑依赖项以解决安全漏洞。
* 更新压缩库以解决拒绝服务漏洞。
* Wolfi -fips 映像中的 Python 包（psycopg、密码学、grpcio）现在使用映像的经 FIPS 验证的 OpenSSL，而不是它们自己的捆绑副本，并且 gRPC 运行时已更新到 1.85.1。* 将捆绑的 langgraph 升级到 1.2.14 (GHSA-3fx2-cqw9-xr3c)，将 langgraph-checkpoint-postgres 升级到 3.1.3 (GHSA-6hmw-9432-67qq)。运行输出以及`values`和`updates`流事件中的中断现在包括`response_schema`（未设置时为`null`）。
* 将 Go 依赖项和 Go 工具链更新为修补版本，以解决已发布的安全建议。
* 将 JavaScript 运行时中锁定的 Vite 版本更新为修补版本，以解决已发布的安全公告。
* 更新捆绑的 Datadog init 二进制文件以解决易受攻击的依赖项。
* 更新捆绑的 PostgreSQL 驱动程序以解决安全建议。
* 用meteorjson 替换orjson 以解决已公开的漏洞。在代理服务器映像中，导入 orjson 的代码现在会加载meteorjson。> [手风琴] v0.18 发布
>
> **2026-12-10**
>
> ## v0.18.9
>
> ### 安全
>
> * 用meteorjson 替换orjson 以解决已公开的漏洞。在代理服务器映像中，导入 orjson 的代码现在会加载meteorjson。
>
> **2026-12-07**
>
> ## v0.18.8
>
> ### 安全
>
> * 更新捆绑的 Datadog init 二进制文件以解决易受攻击的依赖项。
> * 更新捆绑的 PostgreSQL 驱动程序以解决安全建议。
>
> **2026-12-03**
>
> ## v0.18.7
>
> ### 新功能
>
> * 添加 `CORE_LOG_FILE` 将核心 gRPC 应用程序日志镜像到文件并支持基于重命名的轮换。
>
> ### 修复
>
> * 将运行和扫描失败指标初始化为零，以便 Prometheus 在抓取基线后对第一个事件进行计数。
>
> **2026-11-25**
>
> ## v0.18.6
>
> ### 安全
>
> * 将 JavaScript 运行时中锁定的 Vite 版本更新为修补版本，以解决已发布的安全公告。
>
> **2026-11-23**
>
> ## v0.18.5
>
> ### 安全
>
> * 将 Go 依赖项和 Go 工具链更新为修补版本，以解决已发布的安全建议。
>
> **2026-11-20**
>
> ## v0.18.4
>
> ### 修复
>> * 修复了当部署的要求替换基础映像中捆绑的软件包（例如`mcp`）时代理服务器无法启动的问题，因为仍会导入来自映像版本的过时编译文件。
>
> ### 安全
>
> * 将捆绑的 langgraph 升级到 1.2.14 (GHSA-3fx2-cqw9-xr3c)，将 langgraph-checkpoint-postgres 升级到 3.1.3 (GHSA-6hmw-9432-67qq)。运行输出以及`values`和`updates`流事件中的中断现在包括`response_schema`（未设置时为`null`）。
>
> **2026-11-17**
>
> ## v0.18.3
>
> ### 安全
>
> * Wolfi -fips 映像中的 Python 包（psycopg、密码学、grpcio）现在使用映像的 FIPS 验证 OpenSSL，而不是它们自己的捆绑副本，并且 gRPC 运行时更新到 1.85.1。
>
> **2026-11-16**
>
> ## v0.18.2
>
> ### 安全
>
> * 更新压缩库以解决拒绝服务漏洞。
>
> **2026-11-16**
>
> ## v0.18.1
>
> ### 修复
>
> * 修复了出口代理后面的自托管代理服务器的使用情况报告。使用情况报告客户端现在支持 `HTTP_PROXY`、`HTTPS_PROXY` 和 `NO_PROXY`。
>
> **2026-11-12**
>
> ## v0.18.0
>
> ### 修复
>> * 修复了按优先级队列指标，仅对可以启动的运行进行计数，并将其重命名为 `lg_api_num_startable_runs` 和 `lg_api_startable_runs_wait_time_{max,med}`； `queue.by_priority` 下的`/metrics?format=json` 键更改为匹配。
> * 修复了存储读取超过 4 MiB 时失败并出现 `RESOURCE_EXHAUSTED` 的问题。
>
> ### 安全
>
> * 更新捆绑依赖项以解决安全漏洞。
>
> **2026-11-11**
>
> ## v0.18.0rc8
>
> ### 修复
>
> * 在页面中而不是在 Redis 中重播运行存储的事件，因此重新加入长时间运行不会再让其他客户端停止 Redis
>
> **2026-11-10**
>
> ## v0.18.0rc7
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-11-10**
>
> ## v0.18.0rc6
>
> ### 修复
>
> * 在线程等待中断时使用分叉检查点修复`run.start`：它现在从该检查点开始新的运行，而不是应答中断，或者在有几个中断待处理时被拒绝。
>
> **2026-11-10**
>
> ## v0.18.0rc5
>
> ### 修复
>
> * 允许在代理服务器映像和用户图依赖项中使用 redis-py 8.x。
> * 减少大型线程上线程获取和搜索响应的内存使用，因为不再对线程值进行解码和重新编码。> * 修复了当线程传输大状态（超过 8 MB）的时间间隔超过一分钟时，LangSmith 托管部署中实时流中丢弃的事件。
>
> **2026-11-05**
>
> ## v0.18.0rc4
>
> ### 新功能
>
> * 在多进程模式下发出终端运行故障指标（`lg_api_run_failed_terminal_counter`，标记为`error_category`）和清理器故障指标（`lg_api_sweep_failed_counter`）。
>
> ### 修复
>
> * 发布 langgraph-sdk 0.4.12。它的 `PrioritySettings` 不再提供 `fairness_weight`，并且它的文档现在声明 -5 首先运行，与服务器匹配。
> * 当 `DISPATCH_MODE` 设置为 `multi-process` 时公开队列循环指标。
>
> **2026-11-04**
>
> ## v0.18.0rc3
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-11-03**
>
> ## v0.18.0rc2
>
> ### 修复
>
> * 忽略优先级回调返回的`fairness_weight`，并发出警告，而不是使运行失败。
>
> **2026-10-30**
>
> ## v0.18.0rc1
>
> ### 新功能
>
> * 当部署在准备就绪之前停止时，关闭日志现在会报告哪个启动阶段被卡住以及卡住了多长时间，包括该阶段是客户图形代码时的指导。
> * 更新了 CI 基础设施，以针对具有隔离基线的特定协议修订运行 MCP 一致性测试 (`0.2.0-alpha.12`)。> * MCP 端点现在还接受 MCP 修订版 2026-07-28 上的客户端，这些客户端通过每个请求发送其协议版本和功能，并使用 `server/discover` 发现服务器。
> * 添加了 `FF_RESUME_DRAINED_RUNS` 以从检查点恢复由 `RunControl.request_drain()` 停止的运行，而不是让它们失败。部署依赖项中需要 langgraph 1.2.15+；在较旧的 langgraph 上，该标志将被忽略并出现启动警告。
> * 在运行 langgraph 1.2.15 或更高版本并启用 `FF_RESUME_DRAINED_RUNS` 的 Postgres 支持的部署上，当副本关闭时，将运行中的运行移交给另一个副本。
> * 添加 `LANGGRAPH_THREAD_HISTORY_MAX_STATE_BYTES` （默认关闭）以限制一个历史请求返回的线程状态数量。设置后，历史记录将返回最新状态，然后在超出限制的条目之前停止。
> * GET 和 POST /threads//history 接受 `select` 仅返回每个状态的命名字段，包括状态值的单个键，例如 `values.messages`。在 Postgres 支持的服务器上，`select` 还可以防止服务器加载未选择的状态。
> * 支持 OpenTelemetry SDK 1.45 和 Prometheus 导出器 0.66。 Prometheus 指标现在包括 `otel_scope_*` 标签，资源属性包括 `service.instance.id`。> * JS 图可以使用 SDK 客户端调用自己的部署，使用 `langgraph_api:url` 上下文变量作为其 `apiUrl`，包括在自定义身份验证下。
> * 版本 2026-07-28 上支持表单获取的 MCP 客户端现在，当图形在 `interrupt()` 上暂停并出现文本问题时，会要求输入内容，并且工具调用将恢复并显示答案。
> * 修订版 2026-07-28 上不声明表单获取的 MCP 客户端现在会收到错误 -32021，当工具因表单可以回答的问题而暂停时，命名该功能，而不是明确的错误结果。
> * 修订版 2026-07-28 上的 MCP 客户端现在可以获得声明 `response_schema` 的中断的键入表单，以及通过 `langchain.mcp` 或 `@langchain/mcp-adapters` 调用 MCP 工具的图表，将这些工具的表单和 URL 问题传递给客户端。
> * 修订版 2026-07-28 的 MCP 客户端现在可以在 Python 和 JS 中以批处理和每次调用模式批准、编辑、拒绝或应答 LangChain 的人机交互中间件暂停的工具调用。
> * 运行尝试现在存储在 postgres 中。请注意，在推出此更改期间，活动运行的运行时间可能会超过分配的失败重试次数。> * 添加一个功能标志以选择进入多进程执行模式，该模式会启动单独的 python 进程来执行运行。设置 `DISPATCH_MODE=multi-process` 以便 Go 队列工作线程声明后台运行并执行它们。这是积极开发中的测试版功能。目前仅适用于 python。
>
> ### 修复
>
> * MCP 工具结果现在是 JSON，而不是 Python repr() 文本，失败的运行包含错误消息，并且在 Interrupt() 上暂停的工具返回显式错误结果，而不是看起来成功。
> * 在工作日志中保留通过 HTTP 事件流命令启动或恢复的运行的请求 ID。
> * 修复了在故障转移或缩减删除 Redis 节点后在取消或回滚请求后继续运行的 Redis 集群上运行的问题。
> * 修复了 A2A SendMessage 忽略非阻塞配置的问题。
> * 修复了当中断仍在运行时 `input.respond` 因`no_such_interrupt` 失败的问题；现在，答案已排队并在运行暂停时应用。
> * 修复了当引发中断的运行失败、超时或被取消或从较早的检查点开始时，`input.respond` 使用 `no_such_interrupt` 拒绝中断。> * 忽略在运行或 cron 的 `config.configurable`、`context` 或 `checkpoint` 中发送的 `cron_id`；服务器将其设置为 cron 运行。
> * 当线程在多个中断上暂停时发送的 `run.start` 输入现在返回 `invalid_argument` 并使线程保持暂停状态，而不是启动失败的运行。
> * 当服务器保留的键（例如 cron_id 和 **after_seconds**）到达 v2 事件流 run.start 配置、cron 的存储检查点或与 http.configurable_headers 匹配的请求标头时，会忽略它们，就像 REST 路由已经对请求主体所做的那样。
> * 降低流 v2 SSE 连接的代理服务器内存使用量，不再保留每次运行事件重播缓冲区。
> * 线程事件流现在拒绝调用者在流式传输之前无法读取的线程：`POST /threads/{thread_id}/stream/events` 返回 403 或 404，而不是带有错误帧的 200（对于格式错误的线程 ID 为 422），并且 WebSocket 端点以 4403、4404 或 4422 关闭。
> * 在运行期间使用 `run.start` 发送的消息现在会立即排队，而不是最多等待 5 秒，并且在应答中断正在运行时或取消没有打开的运行后发送时不再丢失。> * 修复了运行取消，以便工作线程在取消期间启动的运行仍会停止，在取消期间完成的运行保持其最终状态，并且正在运行的运行在一个心跳间隔内停止，即使它们的取消信号丢失。
> * 修复了 Redis 运行队列同时启动一个线程的两次运行的问题，并在取消或删除挂起的运行后保持线程的下一次运行。
> * 通过向跨源请求公开 `Location` 标头，让浏览器客户端在连接断开后恢复运行流。
> * 修复了 v3 流以尊重 Python 和 JavaScript 图形的图形输出模式。
> * MCP 端点现在在官方 MCP Python SDK 上运行。 GET 和 DELETE 返回 405，错误的 Accept 标头返回 406，未知的 MCP-Protocol-Version 标头返回 400。
> * 修复了使用 gRPC 检查指针时工厂图的历史记录和状态操作失败的问题。
> * 再次在运行路线上接受 `stream_mode` `"tools"`，因此跟踪工具进度的 `useStream` 应用程序可以发送消息。这些路线尚不传输工具事件。
> * 线程流遵循 `threads.join_stream` (Python) 和 `threads.joinStream` (JS) 发送的 `stream_mode` 过滤器，而不是返回每个事件。> * 流事件无法发布的运行现在完成，而不是提前停止并被记录为成功，超时运行以 `error` 事件结束其流，而 `messages` 流模式下的可恢复运行在重新加入时重播其消息事件。
> * 修复了以 `messages` 模式传输的 JS 图表，其子图从不发送 `messages/complete`，并且 JS 图表进程时而崩溃，然后在第四次退出时不再停止整个服务器。
> * 修复核心重新启动后长达 90 秒的 API 错误，并放弃持有服务器资源的线程流，直到它们被垃圾收集。
> * 修复了 `http.disable_event_streaming`，该问题被忽略并导致 v2 事件流挂载。
> * 结束客户端已停止读取 2 分钟的流响应，而不是无限期地保持其流打开。
> * 修复了在曾经使用事件流端点以事件流格式而不是其请求的流模式进行流的线程上运行的问题。
> * 修复了 Playwright 的浏览器驱动程序和其他从工作线程启动的子进程无法在 LangSmith 部署上启动的问题。
> * 断开连接后，`runs.join_stream` 和 `runs.join` 会重新连接相同的 `stream_mode` 和 `cancel_on_disconnect`，而不是断开它们。> * 修复了首次运行使用带有 DeltaChannel 的 `durability="exit"` 的线程历史记录和检查点清理失败的问题。
> * 无状态运行现在返回指向运行的 `Location` 和 `Content-Location` 标头，因此客户端可以重新连接到已删除的无状态流，并且 SDK `on_run_created` 回调接收运行的临时 `thread_id`。
> * 设置 `http.disable_webhooks` 时，忽略运行和 cron 请求中的 `webhook` 字段，因此服务器不再解析或存储客户端提供的 URL。
> * 修复了当客户端停止读取后 Redis 流读取失败时 Go 核心中的 goroutine 泄漏（优化流）。
> * 修复了线程流以 `Last-Event-ID` 为 `0` 或毫秒时间戳不返回任何事件以及 `<ms>-*` id 在线程和运行流上失败的问题。
> * 使用 `Last-Event-ID` 恢复 `langgraph dev` 中的流不再跳过在同一毫秒内发布的事件。
> * 修复了 JS 图表在旧版 `messages` 模式下在两个消息 ID 下流式传输一个 ⟦T1384​​⟧ 回复。
> * 线程流现在接受负数`Last-Event-ID`，例如`-1`，就像 run join 所做的那样，并重播每个事件。> * 修复了 `langgraph dev` 让线程的下一次运行在中断的运行停止之前开始，中断不停止超过四分钟的运行，以及在重新启动重新运行运行之前请求回滚。
> * 修复了 `langgraph dev` 中的内存泄漏，其中每个关闭的线程流都留下一个不断接收状态更新的队列。
> * `stream_mode="events"` 现在会忽略标记为 `nostream` 的运行事件（LangGraph.js 中的`langsmith:nostream`），就像 `messages` 流模式一样。
> * 恢复中断和回滚流运行的终端错误事件，包括可恢复流上的中断重播，并将用户中断报告为中断而不是 v2 流上的失败。
> * 修复了当 `stream_mode` 列出多种模式时，`GET /threads/{thread_id}/runs/{run_id}/stream` 仅返回一种模式，如 Python SDK 和 JS SDK 1.12+ 发送。
> * 修复了 redis 重新启动时工作进程心跳可能会丢失，从而导致所有活动运行被清除的错误。工作人员心跳现在写入 postgres。 （redis 心跳也保留到`0.19.0`，以便在升级期间向后兼容）。
> * 停止将运行上下文和其他内部运行配置复制到每个检查点的元数据中，因此检查点行不再随着运行上下文的大小而增长。> * 修复了启用自定义路由身份验证或身份验证优先中间件排序时包含 FastAPI 的路由器的启动失败问题，同时保留身份验证和中间件的嵌套路由路径参数。
>
> ### 安全
>
> * 来自图表的存储操作现在拒绝空或包含 `.` 的命名空间标签，如 HTTP 存储 API 所做的那样，因此此类标签无法再读取或更改另一个命名空间的项目。
> * 更新 Python 依赖项以解决已知的安全漏洞。
> * MCP 端点现在会在每个 MCP 修订版上拒绝其 `Origin` 标头服务器 CORS 设置不允许的请求 (HTTP 403)，以阻止 DNS 重新绑定。始终允许环回源，并且 `*` 通配符不允许其他源，因此请在 `CORS_ALLOW_ORIGINS` 或 `CORS_CONFIG` 中列出浏览器 MCP 客户端的源。还修复了仅 `allow_origin_regex` 允许每个来源的 `CORS_CONFIG`。
> * 更新 Go 版本以减轻 eMudhra 证书颁发机构的危害。
> * 更新 Python 证书信任包。
> * 修补代理服务器网络和跟踪依赖性。

## v0.17

最新版本：`0.17.10`

### 变化

#### 新功能* 将 `exclude_metadata` 添加到线程搜索和计数中，以排除元数据与任何给定对象匹配的线程
* 添加了 `FF_RESUME_DRAINED_RUNS` 以从检查点恢复由 `RunControl.request_drain()` 停止的运行，而不是让它们失败。部署依赖项中需要 langgraph 1.2.15+；在较旧的 langgraph 上，该标志将被忽略并出现启动警告。
* 在运行 langgraph 1.2.15 或更高版本并启用 `FF_RESUME_DRAINED_RUNS` 的 Postgres 支持的部署上，当副本关闭时，将运行中的运行移交给另一个副本。
* 添加`LANGGRAPH_THREAD_HISTORY_MAX_STATE_BYTES`（默认关闭）以限制一个历史请求返回的线程状态数量。设置后，历史记录将返回最新状态，然后在超出限制的条目之前停止。
* GET 和 POST /threads//history 接受 `select` 仅返回每个状态的命名字段，包括状态值的单个键，例如 `values.messages`。在 Postgres 支持的服务器上，`select` 还可以防止服务器加载未选择的状态。
* 支持 OpenTelemetry SDK 1.45 和 Prometheus 导出器 0.66。 Prometheus 指标现在包括`otel_scope_*` 标签，资源属性包括`service.instance.id`。
* 默认为 langgraph >= 0.5 上的 Go 检查指针；设置 `PREFER_GRPC_CHECKPOINTER=false` 来临时恢复 Python 检查点。* 添加带有版本化密文信封和旧密钥迁移的惰性 AES 密钥轮换。
* 添加 `LS_APM_DATADOG_USE_EXTERNAL_AGENT` 将 Datadog 跟踪发送到现有 Datadog 代理（sidecar 或主机）而不是嵌入式代理
* 添加 `CORE_LOG_FILE` 将核心 gRPC 应用程序日志镜像到文件并支持基于重命名的轮换。

#### 修复

* 加快 DeltaChannel 在 Postgres 上读取添加通道之前存在的线程的速度，并且在 1.2.13 之前在 langgraph 下运行 `update_state`。
* 修复了一个修剪，该修剪可能会删除稍后在 1.2.13 之前在 langgraph 下运行 `update_state` 的线程上读取所需的 DeltaChannel 历史记录。
* 修复了在故障转移或缩减删除 Redis 节点后在取消或回滚请求后继续运行的 Redis 集群上运行的问题。
* 修复了当中断仍在运行时`input.respond` 因`no_such_interrupt` 失败的问题；现在，答案已排队并在运行暂停时应用。
* 修复了当引发中断的运行失败、超时或被取消或从较早的检查点开始时，`input.respond` 使用 `no_such_interrupt` 拒绝中断。
* 当线程在多个中断上暂停时发送的 `run.start` 输入现在返回 `invalid_argument` 并使线程保持暂停状态，而不是启动失败的运行。* 在工作日志中保留通过 HTTP 事件流命令启动或恢复的运行的请求 ID。
* 在运行期间使用 `run.start` 发送的消息现在会立即排队，而不是最多等待 5 秒，并且在应答中断正在运行时或取消没有打开的运行后发送时不再丢失。
* 线程事件流现在拒绝调用者在流式传输之前无法读取的线程：`POST /threads/{thread_id}/stream/events` 返回 403 或 404，而不是带有错误帧的 200（对于格式错误的线程 ID 为 422），并且 WebSocket 端点以 4403、4404 或 4422 关闭。
* 恢复运行时发送的 `run.start` 输入的 0.17.0rc1 处理，因此在中断后立即发送的恢复（例如来自 `RemoteGraph`）会恢复运行，而不是使用恢复值作为输入开始新的运行。
* 降低流 v2 SSE 连接的代理服务器内存使用量，不再保留每次运行事件重播缓冲区。
* 修复了使用 gRPC 检查指针时工厂图的历史记录和状态操作失败的问题。
* 修复了 Playwright 的浏览器驱动程序和其他从工作线程启动的子进程无法在 LangSmith 部署上启动的问题。* 修复了首次运行使用带有 DeltaChannel 的 `durability="exit"` 的线程历史记录和检查点清理失败的问题。
* JS 图现在将每个写入的任务路径传递给检查点，DeltaChannel 从并行任务写入的内容需要按照它们运行的​​顺序重播。
* 修复了线程状态以与运行产生的顺序不同的顺序读回增量通道的并行写入，以用于在 Postgres 和 MongoDB 检查指针上升级后进行的写入。
* 修复了本地开发服务器上的运行取消：回滚正在运行的后台运行不再将该运行的消息保留在线程中，并且按状态取消运行或删除助手现在实际上会停止正在执行的运行。
* 修复了读取事件失败时线程和运行事件流关闭的问题，就像它们已完成一样；流现在以 `error` 帧结束。
* 修复了内存中（非 Postgres/gRPC）缓存后端忽略 `cache_set()` 的 `ttl` 参数的错误；条目现在按照请求的 ttl 过期，而不是固定的 24 小时默认值。* 删除了代理服务器在使用 LangSmith API 密钥而不是许可证密钥进行验证时记录的过时的“以精简模式运行”警告。这些服务器已经具备了所有功能。
* 修复了在第一个检查点之前取消或回滚运行后显示为 `idle` 的暂停线程。现在，取消的运行会在 `cancel_reason` 中报告原因，而不是在线程的 `error` 中。
* 修复了使用顶级 `context` 创建的 cron 在内存运行时首次运行后停止的问题。
* 修复了当核心服务器拥有所有数据库访问权限时，`GET /threads/{thread_id}/storage` 返回 500。
* 修复了服务器端关闭的 Postgres 连接（例如通过idle_session_timeout）从池中重用。
* 修复了 AES 加密的 JSON 数据丢失数字格式和精度的问题（例如，`4.0` 存储为 `4`）。
* 修复了`langgraph dev`丢失数据的问题：线程状态和长期存储项现在按预期每10秒保存到`.langgraph_api/`，并且当保存的状态引用图形文件中的类或移动或重命名的类时，重新启动不再删除每个线程（不可读的文件保留为`.bak`副本）。
* 允许在代理服务器映像和用户图依赖项中使用 redis-py 8.x。* 在页面中而不是在 Redis 中重播运行的存储事件，因此重新加入长时间运行不再会导致其他客户端的 Redis 停顿
* 修复了当部署的要求替换基础映像中捆绑的软件包（例如`mcp`）时代理服务器无法启动的问题，因为仍会导入来自映像版本的陈旧编译文件。
* 将队列工作线程运行指标初始化为零，以便 Prometheus 在抓取基线后计算第一次运行结果。

＃＃＃＃ 安全* 图表中的存储操作现在拒绝空或包含 `.` 的命名空间标签，如 HTTP 存储 API 所做的那样，因此此类标签无法再读取或更改另一个命名空间的项目。
* 更新 Agent Server Go 构建、Datadog 初始化、uv 和遥测证书依赖项。
* 更新捆绑依赖项以解决安全漏洞。
* 更新压缩库以解决拒绝服务漏洞。
* Wolfi -fips 映像中的 Python 包（psycopg、密码学、grpcio）现在使用映像的经 FIPS 验证的 OpenSSL，而不是它们自己的捆绑副本，并且 gRPC 运行时已更新到 1.85.1。
* 与 0.17.4 相同的内容，未到达 PyPI：Wolfi -fips 映像（psycopg、密码学、grpcio）中的 Python 包使用映像的 FIPS 验证 OpenSSL，gRPC 运行时为 1.85.1。
* 将捆绑的 langgraph 升级到 1.2.14 (GHSA-3fx2-cqw9-xr3c)。运行输出以及`values`和`updates`流事件中的中断现在包括`response_schema`（未设置时为`null`）。
* 将 Go 依赖项和 Go 工具链更新为修补版本，以解决已发布的安全建议。* 将 JavaScript 运行时中锁定的 Vite 版本更新为修补版本，以解决已发布的安全公告。

#### 一般说明

* 删除内置的Python Postgres存储；现在始终使用 Go 存储，并忽略 `LANGGRAPH_STORE_BACKEND`。自定义存储和内存中运行时不受影响。

> [手风琴] v0.17 发布
>
> **2026-12-03**
>
> ## v0.17.10
>
> ### 新功能
>
> * 添加 `CORE_LOG_FILE` 将核心 gRPC 应用程序日志镜像到文件并支持基于重命名的轮换。
>
> ### 修复
>
> * 将队列工作线程运行指标初始化为零，以便 Prometheus 在抓取基线后计算第一次运行结果。
>
> **2026-11-30**
>
> ## v0.17.9
>
> ### 新功能
>
> * 添加 `LS_APM_DATADOG_USE_EXTERNAL_AGENT` 将 Datadog 跟踪发送到现有 Datadog 代理（sidecar 或主机）而不是嵌入式代理
>
> **2026-11-24**
>
> ## v0.17.8
>
> ### 安全
>
> * 将 JavaScript 运行时中锁定的 Vite 版本更新为修补版本，以解决已发布的安全公告。
>
> **2026-11-24**
>
> ## v0.17.7
>
> ### 安全
>
> * 将 Go 依赖项和 Go 工具链更新为修补版本，以解决已发布的安全建议。
>
> **2026-11-20**
>
> ## v0.17.6
>
> ### 修复
>> * 修复了当部署的要求替换基础映像中捆绑的软件包（例如`mcp`）时代理服务器无法启动的问题，因为仍会导入来自映像版本的过时编译文件。
>
> ### 安全
>
> * 将捆绑的 langgraph 升级到 1.2.14 (GHSA-3fx2-cqw9-xr3c)。运行输出以及`values`和`updates`流事件中的中断现在包括`response_schema`（未设置时为`null`）。
>
> **2026-11-18**
>
> ## v0.17.5
>
> ### 安全
>
> * Wolfi -fips 映像中的 Python 包（psycopg、密码学、grpcio）现在使用映像的 FIPS 验证 OpenSSL，而不是它们自己的捆绑副本，并且 gRPC 运行时更新到 1.85.1。该版本取代了未到达 PyPI 的 0.17.4。
>
> **2026-11-16**
>
> ## v0.17.3
>
> ### 安全
>
> * 更新压缩库以解决拒绝服务漏洞。
>
> **2026-11-12**
>
> ## v0.17.2
>
> ### 修复
>
> * 在页面中而不是在 Redis 中重播运行存储的事件，因此重新加入长时间运行不会再让其他客户端停止 Redis
>
> ### 安全
>
> * 更新捆绑依赖项以解决安全漏洞。
>
> **2026-11-03**
>
> ## v0.17.1
>
> ### 修复
>> * 允许在代理服务器映像和用户图依赖项中使用 redis-py 8.x。
>
> ### 安全
>
> * 更新 Agent Server Go 构建、Datadog 初始化、uv 和遥测证书依赖项。
>
> **2026-10-29**
>
> ## v0.17.0
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-10-28**
>
> ## v0.17.0rc8
>
> ### 修复
>
> * 修复了首次运行使用带有 DeltaChannel 的 `durability="exit"` 的线程历史记录和检查点清理失败的问题。
>
> **2026-10-27**
>
> ## v0.17.0rc7
>
> ### 修复
>
> * 修复了 Playwright 的浏览器驱动程序和其他从工作线程启动的子进程无法在 LangSmith 部署上启动的问题。
>
> **2026-10-26**
>
> ## v0.17.0rc6
>
> ### 新功能
>
> * 支持 OpenTelemetry SDK 1.45 和 Prometheus 导出器 0.66。 Prometheus 指标现在包括`otel_scope_*` 标签，资源属性包括`service.instance.id`。
>
> ### 修复
>
> * 修复了使用 gRPC 检查指针时工厂图的历史记录和状态操作失败的问题。
>
> **2026-10-23**
>
> ## v0.17.0rc5
>
> ### 新功能
>> * GET 和 POST /threads//history 接受 `select` 仅返回每个状态的命名字段，包括状态值的单个键，例如 `values.messages`。在 Postgres 支持的服务器上，`select` 还可以防止服务器加载未选择的状态。
>
> **2026-10-19**
>
> ## v0.17.0rc4
>
> ### 新功能
>
> * 添加`LANGGRAPH_THREAD_HISTORY_MAX_STATE_BYTES`（默认关闭）以限制一个历史请求返回的线程状态数量。设置后，历史记录将返回最新状态，然后在超出限制的条目之前停止。
>
> ### 修复
>
> * 降低流 v2 SSE 连接的代理服务器内存使用量，不再保留每次运行事件重播缓冲区。
>
> ### 安全
>
> * 图表中的存储操作现在拒绝空或包含 `.` 的命名空间标签，如 HTTP 存储 API 所做的那样，因此此类标签无法再读取或更改另一个命名空间的项目。
>
> **2026-10-16**
>
> ## v0.17.0rc3
>
> ### 新功能
>
> * 添加了 `FF_RESUME_DRAINED_RUNS` 以从检查点恢复由 `RunControl.request_drain()` 停止的运行，而不是让它们失败。部署依赖项中需要 langgraph 1.2.15+；在较旧的 langgraph 上，该标志将被忽略并出现启动警告。> * 在运行 langgraph 1.2.15 或更高版本并启用 `FF_RESUME_DRAINED_RUNS` 的 Postgres 支持的部署上，当副本关闭时，将运行中的运行移交给另一个副本。
>
> ### 修复
>
> * 恢复运行时发送的 `run.start` 输入的 0.17.0rc1 处理，因此在中断（例如来自 `RemoteGraph`）后立即发送的恢复将恢复运行，而不是使用恢复值作为输入开始新的运行。
>
> **2026-10-15**
>
> ## v0.17.0rc2
>
> ### 修复
>
> * 修复了在故障转移或缩减删除 Redis 节点后在取消或回滚请求后继续运行的 Redis 集群上运行的问题。
> * 修复 `input.respond` 在中断仍在运行时因 `no_such_interrupt` 失败的问题；现在，答案已排队并在运行暂停时应用。
> * 修复了当引发中断的运行失败、超时或被取消或从较早的检查点开始时，`input.respond` 使用 `no_such_interrupt` 拒绝中断。
> * 当线程在多个中断上暂停时发送的 `run.start` 输入现在返回 `invalid_argument` 并使线程保持暂停状态，而不是启动失败的运行。
> * 在工作日志中保留通过 HTTP 事件流命令启动或恢复的运行的请求 ID。> * 在运行期间使用 `run.start` 发送的消息现在会立即排队，而不是最多等待 5 秒，并且在应答中断正在运行时或取消没有打开的运行后发送时不再丢失。
> * 线程事件流现在拒绝调用者在流式传输之前无法读取的线程：`POST /threads/{thread_id}/stream/events` 返回 403 或 404，而不是带有错误帧的 200（对于格式错误的线程 ID 为 422），并且 WebSocket 端点以 4403、4404 或 4422 关闭。
>
> **2026-10-10**
>
> ## v0.17.0rc1
>
> ### 新功能
>
> * 将 `exclude_metadata` 添加到线程搜索和计数中，以排除元数据与任何给定对象匹配的线程
> * 默认为 langgraph >= 0.5 上的 Go 检查指针；设置 `PREFER_GRPC_CHECKPOINTER=false` 临时恢复 Python 检查点。
> * 添加带有版本化密文信封和旧密钥迁移的惰性 AES 密钥轮换。
>
> ### 修复
>
> * 加快 DeltaChannel 在 Postgres 上读取添加通道之前存在的线程的速度，并且在 1.2.13 之前在 langgraph 下运行 `update_state`。
> * 修复了一个修剪，该修剪可能会删除稍后在 1.2.13 之前在 langgraph 下运行 `update_state` 的线程上读取所需的 DeltaChannel 历史记录。> * JS 图现在将每个写入的任务路径传递给检查点，DeltaChannel 从并行任务写入的内容需要按照它们运行的​​顺序重播。
> * 修复了线程状态以与运行产生的顺序不同的顺序读回增量通道的并行写入，以用于在 Postgres 和 MongoDB 检查指针上升级后进行的写入。
> * 修复了本地开发服务器上的运行取消：回滚正在运行的后台运行不再将该运行的消息保留在线程中，并且按状态取消运行或删除助手现在实际上会停止正在执行的运行。
> * 修复了读取事件失败时线程和运行事件流关闭的问题，就像它们已完成一样；流现在以 `error` 帧结束。
> * 修复了内存中（非 Postgres/gRPC）缓存后端忽略 `cache_set()` 的 `ttl` 参数的错误；条目现在按照请求的 ttl 过期，而不是固定的 24 小时默认值。
> * 删除代理服务器在使用 LangSmith API 密钥而不是许可证密钥进行验证时记录的过时的“以精简模式运行”警告。这些服务器已经具备了所有功能。> * 修复了在第一个检查点之前取消或回滚运行后显示为 `idle` 的暂停线程。现在，取消的运行会在 `cancel_reason` 中报告原因，而不是线程的 `error`。
> * 修复了使用顶级 `context` 创建的 cron 在内存运行时首次运行后停止的问题。
> * 修复了当核心服务器拥有所有数据库访问权限时 `GET /threads/{thread_id}/storage` 返回 500。
> * 修复了服务器端关闭的 Postgres 连接（例如通过idle_session_timeout）从池中重用。
> * 修复了 AES 加密的 JSON 数据丢失数字格式和精度的问题（例如，`4.0` 存储为 `4`）。
> * 修复了`langgraph dev`丢失数据的问题：线程状态和长期存储项现在按预期每10秒保存到`.langgraph_api/`，并且当保存的状态引用图形文件中的类或移动或重命名的类时，重新启动不再删除每个线程（不可读的文件保留为`.bak`副本）。
>
> ### 一般说明
>
> * 删除内置的 Python Postgres 存储；现在始终使用 Go 存储，并忽略 `LANGGRAPH_STORE_BACKEND`。自定义存储和内存中运行时不受影响。

## v0.16

最新版本：`0.16.16`

### 变化

#### 新功能* 添加了 `A2A_A2UI_ENABLED` 来为部署中的每个助手打开 A2UI（每个助手的 `metadata.a2a.a2ui` 设置仍然有效），禁用 A2UI 的助手现在会丢弃 A2UI 输出，而不是使请求失败。
* 取消的运行现在会报告取消的原因。 `UserInterrupt` 消息（在 LangSmith 跟踪、线程 `error` 和服务器日志中显示）区分显式 API 取消、`on_disconnect="cancel"`、被 `multitask_strategy="interrupt"` 和 `"rollback"` 取代的运行（命名取代的运行 ID）以及辅助删除。
* 添加了`GET /threads/{thread_id}/storage`，它报告线程的检查点在内置检查点中占用的字节数（检查点、每个通道的通道值、挂起的写入）。配置自定义检查点时返回 501。
* 中断现在在线程状态、运行输出和 A2A 工件（当图表提供时）中包含一个可选的 `response_schema`（用于预期恢复值的 JSON 架构）。
* `/ok` 现在报告它在 `services` 键下检查的每个依赖项（数据库、Redis、JS 运行时和 core-api）的运行状况，因此失败的运行状况检查会识别哪个组件不健康。 HTTP 状态代码未更改。* 代理服务器现在报告 DeltaChannel 使用情况。它添加了`delta_channel_read_counter`（由`seed_kind`）和`delta_channel_replay_depth`指标，以及DeltaChannel使用情况和已安装的`deepagents`、`langgraph-checkpoint`和`langgraph-checkpoint-postgres`版本的部署元数据。
* 支持 OpenTelemetry SDK 1.45 和 Prometheus 导出器 0.66。 Prometheus 指标现在包括 `otel_scope_*` 标签，资源属性包括 `service.instance.id`。

#### 修复

* Studio 身份验证用户现在包含 ls_user_id（如果可用）。
* 添加了对包含单个消息对象的 A2UI DataParts 的支持。
* 将可选的 OpenTelemetry 跟踪器的请求依赖项固定到独立于应用程序锁定文件的修补版本。
* 修复运行时隐式创建线程（包括使用 `if_not_exists="create"` 创建的命名线程）时未应用全局检查点 TTL 的问题。
* 修复了在消耗剩余流事件时删除运行时内存中回滚取消错误的问题。
* 修复了使用 gRPC 检查点时历史子图重播的问题。
* 防止过时的 Python 包文件和元数据在代理服务器映像中保留依赖项升级。
* 修复私有运行时配置包含非 JSON 值时 gRPC 检查指针失败的问题。* 修复了 0.15.0rc4 及更高版本上 HTTPS webhook 失败并出现 `AttributeError: 'bytes' object has no attribute 'encode'` 的问题。
* 当重试并恢复运行时，运行期间的可重试错误（例如暂时的数据库连接丢失）不再作为终端 `error` 事件发送到流客户端，因此客户端不再失败服务器成功完成的请求。
* 修复 TypeScript 工具中断，无需运行该工具即可恢复。
* A2A回复仅由数据部分组成的消息不再重复上一回合的答案或工具UI。
* 通过大型线程表上的元数据加快线程搜索速度，以前对于匹配少量线程的过滤器可能需要几秒钟的时间。
* 修复了如果先取消其父调用则环回客户端调用可能无法取消的错误。
* 修复了由于未固定的 Datadog 跟踪器安装拉动 opentelemetry-api 1.45.0 导致的代理服务器启动崩溃 (`ImportError: _ExtendedAttributes`)。
* 修复了使用顶级 `context` 创建的 cron 每次触发时都会失败并返回 400 的错误。
* 修复了当运行在没有状态快照的情况下结束时挂起的中断被擦除的问题，这使得后面的答案失败并出现`no_such_interrupt`。* 修复了内存服务器上的线程，这些线程在服务器在运行中被终止后停止拾取新的运行。现在重新启动时会重试这些运行。
* 修复了由过时的 Datadog 跟踪依赖项导致的 Go 核心 Postgres 检查指针中的内存泄漏。
* 修复了使用 Go 检查点的部署中线程历史记录和状态中检查点元数据缺失的 `run_id`。
* Cron 调度程序在有界批次中声明到期的 cron，因此大量积压不再出现 OOM 并丢弃 cron。
* 修复了首次运行使用带有增量通道的 `durability="exit"` 的线程历史记录失败的问题。
* 当 `PREFER_GRPC_CHECKPOINTER=false` 时，加快 Postgres 上使用 DeltaChannel 的线程的状态读取速度。
* 使用 Postgres 加速长线程上保持最新的检查点修剪。
* 使用带有`durability="exit"`的增量通道的线程在通道的第一个快照之后不再丢失状态。
* 加快状态读取速度并在使用 DeltaChannel 和 Postgres 的长线程上运行。
* 修复了 Postgres 上的 DeltaChannel 读取可能会错过长线程上通道快照的问题，并加快读取旧检查点和历史记录的速度。
* 修复了 1.2.13 之前在 langgraph 下运行 `update_state` 的线程上读回空或不完整的增量通道。* 加快 DeltaChannel 在 Postgres 上读取添加通道之前存在的线程的速度，并且在 1.2.13 之前在 langgraph 下运行 `update_state`。
* 修复了一个修剪，该修剪可能会删除稍后在 1.2.13 之前在 langgraph 下运行 `update_state` 的线程上读取所需的 DeltaChannel 历史记录。
* 在工作日志中保留通过 HTTP 事件流命令启动或恢复的运行的请求 ID。
* 修复了使用 gRPC 检查指针时工厂图的历史记录和状态操作失败的问题。
* 修复了 Playwright 的浏览器驱动程序和其他从工作线程启动的子进程无法在 LangSmith 部署上启动的问题。
* 修复了 JS 部署取消运行中的运行和关闭时的流，而不是优雅地耗尽。

＃＃＃＃ 安全* 将Go工具链更新至1.26.8并升级golang.org/x/mod以解决校验和数据库验证漏洞。
* 将 JavaScript 运行时的 Hono 依赖项更新至 4.13.7。
* 在隔离的 OpenTelemetry 安装中固定修补 IDNA 以解决 CVE-2026-45409。
* 更新捆绑的 npm 工具以解决 tar、ip 地址和大括号扩展中的漏洞。
* 确保 LangGraph 服务器映像安装 AnyIO 4.14.2 或更高版本，以解决上游安全漏洞。
* JS/TS 自定义身份验证处理程序现在由服务器应用其请求突变，包括用于确定每个用户的项目范围的存储命名空间重写。这按照记录的模式修复了 LangGraph.js 部署中的跨用户存储隔离。现在，由任何自定义身份验证处理程序（Python 或 JS）生成的命名空间都会在到达存储之前进行验证：空标签或包含句点的标签将被拒绝并返回 422，而不是写入无法读回的项目。
* 更新捆绑的 Datadog serverless-init、ddtrace、langgraph-sdk 和 MongoDB Go 驱动程序以清除已知的 CVE。
* 使用上游安全修复程序更新代理服务器的 Go 工具链和 HTTP/2 依赖项。* 图表中的存储操作现在拒绝空或包含 `.` 的命名空间标签，如 HTTP 存储 API 所做的那样，因此此类标签无法再读取或更改另一个命名空间的项目。
* 将 PyJWT、urllib3 和 Werkzeug 更新为修补版本，以解决已发布的安全建议。
* 将 JS 图形服务器中的 undici 更新为修补版本，以解决已发布的安全建议。
* 更新代理服务器的 Go 工具链以缓解证书链验证中的 CVE-2026-111943。
* 将 certifi、Hono 和 Vite 更新为修补版本，以解决已发布的安全建议。
* 修补代理服务器网络和跟踪依赖性。
* 固定可选的 OpenTelemetry 跟踪器的证书包。
* 更新捆绑依赖项以解决安全漏洞。
* 更新压缩库以解决拒绝服务漏洞。
* 将捆绑的 langgraph 升级到 1.2.14 (GHSA-3fx2-cqw9-xr3c)，将 langgraph-checkpoint-postgres 升级到 3.1.3 (GHSA-6hmw-9432-67qq)。运行输出以及`values`和`updates`流事件中的中断现在包括`response_schema`（未设置时为`null`）。
* 将 JavaScript 运行时锁定文件中的 Vite 更新为已修补的版本。* 将 Go 依赖项、Go 工具链和安装工具更新为修补版本，以解决已发布的安全建议。
* 将 JavaScript 运行时中的 zod 更新为修补版本，以解决已发布的安全公告。
* 更新捆绑的 Datadog 和 WebSocket 依赖项以解决安全建议。
* 更新捆绑的 PostgreSQL 驱动程序以解决安全建议。

> [手风琴] v0.16 发布
>
> **2026-12-07**
>
> ## v0.16.16
>
> ### 安全
>
> * 更新捆绑的 Datadog 和 WebSocket 依赖项以解决安全建议。
> * 更新捆绑的 PostgreSQL 驱动程序以解决安全建议。
>
> **2026-11-24**
>
> ## v0.16.15
>
> ### 安全
>
> * 将 JavaScript 运行时中的 zod 更新为修补版本，以解决已发布的安全公告。
>
> **2026-11-23**
>
> ## v0.16.14
>
> ### 安全
>
> * 将 Go 依赖项、Go 工具链和 setuptools 更新为修补版本，以解决已发布的安全建议。
>
> **2026-11-23**
>
> ## v0.16.13
>
> ### 安全
>> * 将捆绑的 langgraph 升级到 1.2.14 (GHSA-3fx2-cqw9-xr3c)，将 langgraph-checkpoint-postgres 升级到 3.1.3 (GHSA-6hmw-9432-67qq)。运行输出以及`values`和`updates`流事件中的中断现在包括`response_schema`（未设置时为`null`）。
> * 将 JavaScript 运行时锁定文件中的 Vite 更新为已修补的版本。
>
> **2026-11-16**
>
> ## v0.16.12
>
> ### 安全
>
> * 更新压缩库以解决拒绝服务漏洞。
>
> **2026-11-12**
>
> ## v0.16.11
>
> ### 安全
>
> * 更新捆绑依赖项以解决安全漏洞。
>
> **2026-11-03**
>
> ## v0.16.10
>
> ### 安全
>
> * 修补代理服务器网络和跟踪依赖性。
> * 固定可选的 OpenTelemetry 跟踪器的证书包。
>
> **2026-10-28**
>
> ## v0.16.9
>
> ### 修复
>
> * 修复了 JS 部署在关闭时取消运行中的运行和流，而不是优雅地耗尽的问题。
>
> **2026-10-27**
>
> ## v0.16.8
>
> ### 修复
>
> * 修复了 Playwright 的浏览器驱动程序和其他从工作线程启动的子进程无法在 LangSmith 部署上启动的问题。
>
> **2026-10-26**
>
> ## v0.16.7
>
> ### 修复
>> * 修复了使用 gRPC 检查指针时工厂图的历史记录和状态操作失败的问题。
>
> **2026-10-23**
>
> ## v0.16.6
>
> ### 新功能
>
> * 支持 OpenTelemetry SDK 1.45 和 Prometheus 导出器 0.66。 Prometheus 指标现在包括 `otel_scope_*` 标签，资源属性包括 `service.instance.id`。
>
> **2026-10-22**
>
> ## v0.16.5
>
> ### 安全
>
> * 将 certifi、Hono 和 Vite 更新为修补版本，以解决已发布的安全建议。
>
> **2026-10-22**
>
> ## v0.16.4
>
> ### 安全
>
> * 将 PyJWT、urllib3 和 Werkzeug 更新为修补版本，以解决已发布的安全建议。
> * 将 JS 图形服务器中的 undici 更新为修补版本，以解决已发布的安全建议。
> * 更新代理服务器的 Go 工具链以缓解证书链验证中的 CVE-2026-111943。
>
> **2026-10-20**
>
> ## v0.16.2
>
> ### 安全
>
> * 来自图表的存储操作现在拒绝空的或包含 `.` 的命名空间标签，就像 HTTP 存储 API 所做的那样，因此此类标签无法再读取或更改另一个命名空间的项目。
>
> **2026-10-15**
>
> ## v0.16.1
>
> ### 修复
>> * 在工作日志中保留通过 HTTP 事件流命令启动或恢复的运行的请求 ID。
>
> ### 安全
>
> * 使用上游安全修复程序更新代理服务器的 Go 工具链和 HTTP/2 依赖项。
>
> **2026-10-09**
>
> ## v0.16.0
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-10-09**
>
> ## v0.16.0rc7
>
> ### 新功能
>
> * 代理服务器现在报告 DeltaChannel 使用情况。它添加了`delta_channel_read_counter`（由`seed_kind`）和`delta_channel_replay_depth`指标，以及DeltaChannel使用情况和已安装的`deepagents`、`langgraph-checkpoint`和`langgraph-checkpoint-postgres`版本的部署元数据。
>
> ### 修复
>
> * 修复了首次运行使用带有增量通道的 `durability="exit"` 的线程历史记录失败的问题。
> * 当 `PREFER_GRPC_CHECKPOINTER=false` 时，加快 Postgres 上使用 DeltaChannel 的线程的状态读取速度。
> * 使用 Postgres 加速长线程上保持最新的检查点修剪。
> * 使用 `durability="exit"` 增量通道的线程在通道第一个快照后不再丢失状态。
> * 加快状态读取速度并在使用 DeltaChannel 和 Postgres 的长线程上运行。> * 修复了 Postgres 上的 DeltaChannel 读取可能会错过长线程上通道快照的问题，并加快读取旧检查点和历史记录的速度。
> * 修复了 1.2.13 之前在 langgraph 下运行 `update_state` 的线程上读回空或不完整的增量通道。
> * 加快 DeltaChannel 在 Postgres 上读取添加通道之前存在的线程的速度，并且在 1.2.13 之前在 langgraph 下运行 `update_state`。
> * 修复了一个修剪，该修剪可能会删除稍后在 1.2.13 之前在 langgraph 下运行 `update_state` 的线程上读取所需的 DeltaChannel 历史记录。
>
> **2026-10-08**
>
> ## v0.16.0rc6
>
> ### 安全
>
> * 更新捆绑的 Datadog serverless-init、ddtrace、langgraph-sdk 和 MongoDB Go 驱动程序以清除已知的 CVE。
>
> **2026-10-07**
>
> ## v0.16.0rc5
>
> ### 修复
>
> * 修复了由过时的 Datadog 跟踪依赖项导致的 Go 核心 Postgres 检查指针中的内存泄漏。
> * 修复了使用 Go 检查点的部署中线程历史记录和状态中检查点元数据缺失的 `run_id`。
> * Cron 调度程序在有界批次中声明到期的 cron，因此大量积压不再出现 OOM 并丢弃 cron。
>
> **2026-10-06**
>
> ## v0.16.0rc4
>
> ### 安全
>> * 包括依赖项和安全维护更新。
>
> **2026-10-06**
>
> ## v0.16.0rc3
>
> ### 修复
>
> * 修复了使用顶级 `context` 创建的 cron 每次触发时都会失败并返回 400 的错误。
> * 修复了当运行在没有状态快照的情况下结束时，挂起的中断被擦除，这使得后面的答案失败并出现`no_such_interrupt`。
> * 修复了内存服务器上的线程，这些线程在服务器在运行中被终止后停止拾取新的运行。现在重新启动时会重试这些运行。
>
> **2026-09-25**
>
> ## v0.16.0rc2
>
> ### 修复
>
> * 修复由于未固定的 Datadog 跟踪器安装拉动 opentelemetry-api 1.45.0 导致的代理服务器启动崩溃 (`ImportError: _ExtendedAttributes`)。
>
> **2026-09-25**
>
> ## v0.16.0rc1
>
> ### 新功能
>
> * 添加了 `A2A_A2UI_ENABLED` 来为部署中的每个助手打开 A2UI（每个助手的 `metadata.a2a.a2ui` 设置仍然有效），禁用 A2UI 的助手现在会丢弃 A2UI 输出，而不是使请求失败。
> * 取消的运行现在会报告取消的原因。 `UserInterrupt` 消息（在 LangSmith 跟踪、线程 `error` 和服务器日志中显示）区分显式 API 取消、`on_disconnect="cancel"`、被 `multitask_strategy="interrupt"` 和 `"rollback"` 取代的运行（命名取代的运行 ID）以及辅助删除。> * 添加了`GET /threads/{thread_id}/storage`，它报告线程的检查点在内置检查点中占用的字节数（检查点、每个通道的通道值、挂起的写入）。配置自定义检查点时返回 501。
> * 中断现在在线程状态、运行输出和 A2A 工件（当图表提供时）中包含一个可选的 `response_schema`（用于预期恢复值的 JSON 架构）。
> * `/ok` 现在报告它在 `services` 键下检查的每个依赖项（数据库、Redis、JS 运行时和 core-api）的运行状况，因此失败的运行状况检查可以识别哪个组件不健康。 HTTP 状态代码未更改。
>
> ### 修复
>
> * Studio 身份验证用户现在包含 ls_user_id（如果可用）。
> * 添加了对包含单个消息对象的 A2UI DataParts 的支持。
> * 将可选的 OpenTelemetry 跟踪器的请求依赖项固定到独立于应用程序锁定文件的修补版本。
> * 修复运行时隐式创建线程（包括使用 `if_not_exists="create"` 创建的命名线程）时未应用全局检查点 TTL 的问题。
> * 修复在消耗剩余流事件时删除运行时的内存中回滚取消错误。> * 修复了使用 gRPC 检查点时历史子图重播的问题。
> * 防止过时的 Python 包文件和元数据在代理服务器映像中保留依赖项升级。
> * 修复私有运行时配置包含非 JSON 值时 gRPC 检查指针失败的问题。
> * 修复 HTTPS webhook 在 0.15.0rc4 及更高版本上失败并出现 `AttributeError: 'bytes' object has no attribute 'encode'` 的问题。
> * 当重试并恢复运行时，运行期间的可重试错误（例如暂时的数据库连接丢失）不再作为终端 `error` 事件发送到流客户端，因此客户端不再失败服务器成功完成的请求。
> * 修复 TypeScript 工具中断，无需运行该工具即可恢复。
> * A2A回复仅由数据部分组成的消息不再重复上一回合的答案或工具UI。
> * 通过大型线程表上的元数据加快线程搜索速度，以前对于匹配少量线程的过滤器可能需要几秒钟的时间。
> * 修复了如果先取消其父调用则环回客户端调用可能无法取消的错误。
>
> ### 安全
>
> * 将Go工具链更新至1.26.8并升级golang.org/x/mod以解决校验和数据库验证漏洞。> * 将 JavaScript 运行时的 Hono 依赖项更新为 4.13.7。
> * 在隔离的 OpenTelemetry 安装中固定已修补的 IDNA，以解决 CVE-2026-45409。
> * 更新捆绑的 npm 工具以解决 tar、ip-address 和 brace-expansion 中的漏洞。
> * 确保 LangGraph 服务器映像安装 AnyIO 4.14.2 或更高版本，以解决上游安全漏洞。
> * JS/TS 自定义身份验证处理程序现在由服务器应用其请求突变，包括用于确定每个用户的项目范围的存储命名空间重写。这按照记录的模式修复了 LangGraph.js 部署中的跨用户存储隔离。现在，由任何自定义身份验证处理程序（Python 或 JS）生成的命名空间都会在到达存储之前进行验证：空标签或包含句点的标签将被拒绝并返回 422，而不是写入无法读回的项目。

## v0.15

最新版本：`0.15.18`

### 变化

#### 新功能* 添加 A2A_A2UI_ENABLED 和 A2A_A2UI_TOOL_CALL_RESULTS，以便可以为每个助手启用 A2UI，并从列出的工具中将其发布为未更改工具结果旁边的规范 DataPart，接受对象值 A2UI DataPart，并阻止 A2A 回复重复先前回合的答案或 UI。
* 支持 OpenTelemetry SDK 1.45 和 Prometheus 导出器 0.66。 Prometheus 指标现在包括 `otel_scope_*` 标签，资源属性包括 `service.instance.id`。

#### 修复

* 扩展 `sse-starlette` 兼容性以包含 3.4.x 发行版。
* 线程流运行可以将跟踪路由到附加的 LangSmith 项目。
* 使用historyScope 添加仅A2A 任务历史响应。
* 支持与标准 A2A 扩展标头和规范 MIME 类型协商的 A2UI v0.9 客户端。
* 修复了使用 gRPC 检查点时历史子图重播的问题。
* 修复私有运行时配置包含非 JSON 值时 gRPC 检查指针失败的问题。
* 修复了当图形状态仅包含文本 `__interrupt__` 时（例如，当检索代理引用有关中断的文档时），`/runs/wait`、`/runs/{run_id}/join` 和 A2A 任务端点返回空的 `{"__interrupt__": []}` 而不是运行的最终状态。* 修复 AnyIO 安全升级后 HTTPS webhook 失败的问题。
* 修复了由于未固定的 Datadog 跟踪器安装拉动 opentelemetry-api 1.45.0 导致的代理服务器启动崩溃 (`ImportError: _ExtendedAttributes`)。
* 修复了由过时的 Datadog 跟踪依赖项导致的 Go 核心 Postgres 检查指针中的内存泄漏。
* 修复了 Playwright 的浏览器驱动程序和其他从工作线程启动的子进程无法在 LangSmith 部署上启动的问题。
* 将捆绑的 ddtrace 更新到 4.15.6 以解决 CVE-2026-116588。
* 修复代理服务器映像中的 pyasn1 解码器拒绝服务漏洞。

＃＃＃＃ 安全* 升级至1.83.2修复grpc-go安全漏洞。
* 通过将嵌入式 Datadog init 二进制文件更新到 1.10.4，修复了嵌入式 Datadog init 二进制文件中报告的漏洞。
* 重建基于 Wolfi 的 Python 和 Node Agent Server 映像时刷新系统包。
* 更新捆绑的 npm 工具以解决 tar、ip-address 和 undici 中的漏洞。
* 向后移植 Python 依赖项安全更新并防止过时的 Python 包文件在升级中幸存。
* 向后移植 Go 和 Hono 安全依赖项更新。
* JS/TS 自定义身份验证处理程序现在由服务器应用其请求突变，包括用于确定每个用户的项目范围的存储命名空间重写。这按照记录的模式修复了 LangGraph.js 部署中的跨用户存储隔离。现在，由任何自定义身份验证处理程序（Python 或 JS）生成的命名空间都会在到达存储之前进行验证：空标签或包含句点的标签将被拒绝并返回 422，而不是写入无法读回的项目。
* 更新捆绑的 Datadog serverless-init、ddtrace、langgraph-sdk、MongoDB Go 驱动程序和 OpenTelemetry SDK 以清除已知的 CVE。
* 使用上游安全修复程序更新代理服务器的 Go 工具链和 HTTP/2 依赖项。* 图表中的存储操作现在拒绝空或包含 `.` 的命名空间标签，如 HTTP 存储 API 所做的那样，因此此类标签无法再读取或更改另一个命名空间的项目。
* 更新捆绑的 PyJWT、urllib3、Werkzeug、langgraph-sdk 和 undici 以清除已知的 CVE。
* 更新代理服务器的 Go 工具链以缓解证书链验证中的 CVE-2026-111943。
* 更新捆绑的证书和 Hono 以清除已知的 CVE。
* 修补代理服务器网络和跟踪依赖性并修复环回取消竞争。
* 更新捆绑的 npm 工具以解决括号扩展和 undici 中的漏洞。
* 修复了解码格式错误的压缩流帧时发生的崩溃。
* 将 JavaScript 运行时锁定文件中的 Vite 更新为已修补的版本。
* 将 Go 依赖项、Go 工具链和安装工具更新为修补版本，以解决已发布的安全建议。
* 将 JavaScript 运行时中的 zod 更新为修补版本，以解决已发布的安全公告。
* 更新捆绑的 Datadog 和 WebSocket 依赖项以解决安全建议。
* 更新捆绑的 PostgreSQL 驱动程序以解决安全建议。> [手风琴] v0.15 发布
>
> **2026-12-08**
>
> ## v0.15.18
>
> ### 安全
>
> * 更新捆绑的 Datadog 和 WebSocket 依赖项以解决安全建议。
> * 更新捆绑的 PostgreSQL 驱动程序以解决安全建议。
>
> **2026-11-23**
>
> ## v0.15.17
>
> ### 安全
>
> * 将 JavaScript 运行时中的 zod 更新为修补版本，以解决已发布的安全公告。
>
> **2026-11-23**
>
> ## v0.15.16
>
> ### 安全
>
> * 将 Go 依赖项、Go 工具链和 setuptools 更新为修补版本，以解决已发布的安全建议。
>
> **2026-11-23**
>
> ## v0.15.15
>
> ### 安全
>
> * 将 JavaScript 运行时锁定文件中的 Vite 更新为已修补的版本。
>
> **2026-11-12**
>
> ## v0.15.14
>
> ### 安全
>
> * 修复了解码格式错误的压缩流帧时发生的崩溃。
>
> **2026-11-07**
>
> ## v0.15.13
>
> ### 安全
>
> * 更新捆绑的 npm 工具以解决括号扩展和 undici 中的漏洞。
>
> **2026-11-06**
>
> ## v0.15.12
>
> ### 修复
>
> * 将捆绑的 ddtrace 更新到 4.15.6 以解决 CVE-2026-116588。
> * 修复代理服务器映像中的 pyasn1 解码器拒绝服务漏洞。
>
> **2026-11-04**
>> ## v0.15.11
>
> ### 安全
>
> * 修补代理服务器网络和跟踪依赖性并修复环回取消竞争。
>
> **2026-10-27**
>
> ## v0.15.10
>
> ### 修复
>
> * 修复了 Playwright 的浏览器驱动程序和其他从工作线程启动的子进程无法在 LangSmith 部署上启动的问题。
>
> **2026-10-23**
>
> ## v0.15.9
>
> ### 新功能
>
> * 支持 OpenTelemetry SDK 1.45 和 Prometheus 导出器 0.66。 Prometheus 指标现在包括 `otel_scope_*` 标签，资源属性包括 `service.instance.id`。
>
> **2026-10-22**
>
> ## v0.15.8
>
> ### 安全
>
> * 更新捆绑的证书和 Hono 以清除已知的 CVE。
>
> **2026-10-22**
>
> ## v0.15.7
>
> ### 安全
>
> * 更新代理服务器的 Go 工具链以缓解证书链验证中的 CVE-2026-111943。
>
> **2026-10-20**
>
> ## v0.15.6
>
> ### 安全
>
> * 更新捆绑的 PyJWT、urllib3、Werkzeug、langgraph-sdk 和 undici 以清除已知的 CVE。
>
> **2026-10-19**
>
> ## v0.15.5
>
> ### 安全
>
> * 使用上游安全修复程序更新代理服务器的 Go 工具链和 HTTP/2 依赖项。> * 来自图表的存储操作现在拒绝空的或包含 `.` 的命名空间标签，就像 HTTP 存储 API 所做的那样，因此此类标签无法再读取或更改另一个命名空间的项目。
>
> **2026-10-08**
>
> ## v0.15.4
>
> ### 安全
>
> * 更新捆绑的 Datadog serverless-init、ddtrace、langgraph-sdk、MongoDB Go 驱动程序和 OpenTelemetry SDK 以清除已知的 CVE。
>
> **2026-10-07**
>
> ## v0.15.3
>
> ### 修复
>
> * 修复了由过时的 Datadog 跟踪依赖项导致的 Go 核心 Postgres 检查指针中的内存泄漏。
>
> **2026-10-06**
>
> ## v0.15.2
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-09-25**
>
> ## v0.15.1
>
> ### 修复
>
> * 修复代理服务器启动崩溃 (`ImportError: _ExtendedAttributes`)，该崩溃是由于未固定的 Datadog 跟踪器安装拉动 opentelemetry-api 1.45.0 引起的。
>
> **2026-09-25**
>
> ## v0.15.0
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-09-24**
>
> ## v0.15.0rc8
>
> ### 新功能
>> * 添加 A2A_A2UI_ENABLED 和 A2A_A2UI_TOOL_CALL_RESULTS，以便可以为每个助手启用 A2UI，并从列出的工具中将其发布为未更改工具结果旁边的规范 DataPart，接受对象值 A2UI DataPart，并阻止 A2A 回复重复先前回合的答案或 UI。
>
> **2026-09-24**
>
> ## v0.15.0rc7
>
> ### 安全
>
> * JS/TS 自定义身份验证处理程序现在由服务器应用其请求突变，包括用于确定每个用户的项目范围的存储命名空间重写。这按照记录的模式修复了 LangGraph.js 部署中的跨用户存储隔离。现在，由任何自定义身份验证处理程序（Python 或 JS）生成的命名空间都会在到达存储之前进行验证：空标签或包含句点的标签将被拒绝并返回 422，而不是写入无法读回的项目。
>
> **2026-09-22**
>
> ## v0.15.0rc6
>
> ### 修复
>
> * 修复 AnyIO 安全升级后 HTTPS webhook 失败的问题。
>
> **2026-09-22**
>
> ## v0.15.0rc5
>
> ### 修复
>> * 修复了当图形状态仅包含文本 `__interrupt__` 时（例如，当检索代理引用有关中断的文档时），`/runs/wait`、`/runs/{run_id}/join` 和 A2A 任务端点返回空的 `{"__interrupt__": []}`，而不是运行的最终状态。
>
> **2026-09-22**
>
> ## v0.15.0rc4
>
> ### 安全
>
> * 向后移植 Python 依赖项安全更新并防止过时的 Python 包文件在升级中幸存。
> * 向后移植 Go 和 Hono 安全依赖项更新。
>
> **2026-09-20**
>
> ## v0.15.0rc3
>
> ### 修复
>
> * 修复私有运行时配置包含非 JSON 值时 gRPC 检查指针失败的问题。
>
> ### 安全
>
> * 更新捆绑的 npm 工具以解决 tar、ip-address 和 undici 中的漏洞。
>
> **2026-09-17**
>
> ## v0.15.0rc2
>
> ### 修复
>
> * 修复了使用 gRPC 检查点时历史子图重播的问题。
>
> ### 安全
>
> * 重建基于 Wolfi 的 Python 和 Node Agent Server 镜像时刷新系统包。
>
> **2026-09-09**
>
> ## v0.15.0rc1
>
> ### 修复
>
> * 扩展 `sse-starlette` 兼容性以包含 3.4.x 发行版。
> * 线程流运行可以将跟踪路由到附加的 LangSmith 项目。> * 使用historyScope 添加仅A2A 任务历史响应。
> * 支持与标准 A2A 扩展标头和规范 MIME 类型协商的 A2UI v0.9 客户端。
>
> ### 安全
>
> * 升级至1.83.2修复grpc-go安全漏洞。
> * 通过将嵌入式 Datadog init 二进制文件更新到 1.10.4 来修复其中报告的漏洞。

## v0.14

最新版本：`0.14.11`

### 变化

#### 新功能

* 自定义加密 (`LANGGRAPH_ENCRYPTION`) 现在可与 gRPC Postgres 检查点 (`PREFER_GRPC_CHECKPOINTER=true`) 配合使用。迁移到自定义加密时，现有 AES 加密检查点仍然可读。
* 自定义身份验证现在可以接受 LangSmith API 密钥以及现有处理程序。将`auth.allow_langsmith_api_keys: true`设置为`langgraph.json`（需要`LANGGRAPH_AUTH_TYPE=langsmith`）。带有 `Authorization` 标头的请求仍会进行自定义身份验证。所有其他人都转到LangSmith（`x-api-key`）。 LangSmith 经过身份验证的调用者有两个参数：ctx.user.identity = LangSmith user_id（或缺失）和 ctx.permissions = \["authenticated"]。 `@auth.on` 处理程序仍在运行。默认关闭。
* 支持 OpenTelemetry SDK 1.45 和 Prometheus 导出器 0.66。 Prometheus 指标现在包括`otel_scope_*` 标签，资源属性包括`service.instance.id`。

#### 修复* 修复了增量通道重建，删除在通道种子检查点早于通道迁移到 DeltaChannel 之前存储的写入。
* 自定义加密 JSON 处理程序现在接收与加密值匹配的 `EncryptionContext`。检查点 JSON 列使用 `field="metadata"` 或 `field="channel_values"`；运行配置元数据解密为`model="run"`、`field="metadata"`。 Blob 处理程序未更改。忽略模型和字段的处理程序不需要更改，并且静态格式不变。
* 修复使用自定义 FastAPI 或 Starlette 应用程序的部署的重复队列调度程序启动问题。
* 修复了 webhook 字段白名单。
* 修复了由于自定义加密的线程锁争用而导致的间歇性运行创建失败。
* 修复了清理器可能会因待处理运行的大量积压日志而失败的错误。
*修复了runs.join不遵守cancel_on_disconnect参数的问题。
* 修复了 Redis Cluster `MOVED` 重定向导致的 v2 线程流故障。
* 修复了 JavaScript 代理运行的取消问题，以便信号感知图形节点、工具和模型调用在中断后停止。
* 修复了历史子图重播的错误。* 重建基于 Wolfi 的 Python 和 Node Agent Server 映像时刷新系统包。
* 修复私有运行时配置包含非 JSON 值时 gRPC 检查指针失败的问题。
* 修复了因未固定的 Datadog 跟踪器安装拉动 opentelemetry-api 1.45.0 导致的代理服务器启动崩溃 (`ImportError: _ExtendedAttributes`)。
* 修复了由过时的 Datadog 跟踪依赖项导致的 Go 核心 Postgres 检查指针中的内存泄漏。
* 修复了 Playwright 的浏览器驱动程序和其他从工作线程启动的子进程无法在 LangSmith 部署上启动的问题。

＃＃＃＃ 安全* 修复了使用 if_not_exists 运行可以绕过 create_run auth 的错误。
* 修复了默认通配符 CORS 策略，因此除非配置了可信来源，否则浏览器凭据将被禁用。
* 将@langchain/langgraph 映射到`1.4.12`，将@langchain/langgraph-checkpoint 映射到`1.1.5` 以解析[GHSA-j87f-x5h5-gr75](https://github.com/langchain-ai/langgraphjs/security/advisories/GHSA-j87f-x5h5-gr75)。
* 修补服务器依赖项中的 AnyIO 漏洞，保留 HTTPS webhook 兼容性，并防止过时的 Python 包文件在映像升级中幸存。
* 更新捆绑的 npm 工具以解决服务器映像中的依赖漏洞。
* 使用上游安全修复程序更新代理服务器的 Go 工具链和 HTTP/2 依赖项。
* 修补代理服务器证书包、网络、Go 工具链和跟踪依赖项。
* 更新 gRPC 证书根并固定可选的 OpenTelemetry 证书包。
* 在更新的 glibc 上重建 Wolfi 映像以解决 CVE-2026-84243。> [手风琴] v0.14 发布
>
> **2026-11-19**
>
> ## v0.14.11
>
> ### 安全
>
> * 在更新的 glibc 上重建 Wolfi 映像以解决 CVE-2026-84243。
>
> **2026-11-06**
>
> ## v0.14.10
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-10-31**
>
> ## v0.14.9
>
> ### 安全
>
> * 修补代理服务器证书包、网络、Go 工具链和跟踪依赖项。
> * 更新 gRPC 证书根并固定可选的 OpenTelemetry 证书包。
>
> **2026-10-27**
>
> ## v0.14.8
>
> ### 修复
>
> * 修复了 Playwright 的浏览器驱动程序和其他从工作线程启动的子进程无法在 LangSmith 部署上启动的问题。
>
> **2026-10-23**
>
> ## v0.14.7
>
> ### 新功能
>
> * 支持 OpenTelemetry SDK 1.45 和 Prometheus 导出器 0.66。 Prometheus 指标现在包括 `otel_scope_*` 标签，资源属性包括 `service.instance.id`。
>
> ### 安全
>
> * 使用上游安全修复程序更新代理服务器的 Go 工具链和 HTTP/2 依赖项。
>
> **2026-10-07**
>
> ## v0.14.6
>
> ### 修复
>
> * 修复了由过时的 Datadog 跟踪依赖项导致的 Go 核心 Postgres 检查指针中的内存泄漏。
>
> **2026-09-25**
>> ## v0.14.5
>
> ### 修复
>
> * 修复因未固定的 Datadog 跟踪器安装拉动 opentelemetry-api 1.45.0 导致的代理服务器启动崩溃 (`ImportError: _ExtendedAttributes`)。
>
> **2026-09-22**
>
> ## v0.14.4
>
> ### 安全
>
> * 修补服务器依赖项中的 AnyIO 漏洞，保留 HTTPS webhook 兼容性，并防止过时的 Python 包文件在映像升级中幸存。
> * 更新捆绑的 npm 工具以解决服务器镜像中的依赖漏洞。
>
> **2026-09-18**
>
> ## v0.14.3
>
> ### 修复
>
> * 修复私有运行时配置包含非 JSON 值时 gRPC 检查指针失败的问题。
>
> **2026-09-17**
>
> ## v0.14.2
>
> ### 修复
>
> * 重建基于 Wolfi 的 Python 和 Node Agent Server 镜像时刷新系统包。
>
> **2026-09-14**
>
> ## v0.14.1
>
> ### 修复
>
> * 修复了历史子图重播的错误。
>
> **2026-09-08**
>
> ## v0.14.0
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-09-08**
>
> ## v0.14.0rc10
>
> ### 修复
>
> * 修复了 JavaScript 代理运行的取消问题，以便信号感知图形节点、工具和模型调用在中断后停止。
>
> **2026-09-04**
>
> ## v0.14.0rc9
>
> ### 安全
>> * 包括依赖项和安全维护更新。
>
> **2026-09-03**
>
> ## v0.14.0rc8
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-09-01**
>
> ## v0.14.0rc7
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-08-27**
>
> ## v0.14.0rc6
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-08-26**
>
> ## v0.14.0rc5
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-08-25**
>
> ## v0.14.0rc4
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-08-25**
>
> ## v0.14.0rc3
>
> ## 新功能
>
> * 自定义身份验证现在可以接受 LangSmith API 密钥以及现有处理程序。将`auth.allow_langsmith_api_keys: true`设置为`langgraph.json`（需要`LANGGRAPH_AUTH_TYPE=langsmith`）。带有 `Authorization` 标头的请求仍会进行自定义身份验证。所有其他人都转到LangSmith（`x-api-key`）。 LangSmith 经过身份验证的调用者有两个参数：ctx.user.identity = LangSmith user_id（或缺失）和 ctx.permissions = \["authenticated"]。 `@auth.on` 处理程序仍在运行。默认关闭。
>
> ### 修复
>
> * 修复了 Redis Cluster `MOVED` 重定向导致的 v2 线程流故障。
>> **2026-08-24**
>
> ## v0.14.0rc2
>
> ### 修复
>
> * 修复了runs.join 不遵守cancel_on_disconnect 参数的问题。
>
> **2026-08-21**
>
> ## v0.14.0rc1
>
> ### 新功能
>
> * 自定义加密 (`LANGGRAPH_ENCRYPTION`) 现在可与 gRPC Postgres 检查点 (`PREFER_GRPC_CHECKPOINTER=true`) 配合使用。迁移到自定义加密时，现有 AES 加密检查点仍然可读。
>
> ### 修复
>
> * 修复了增量通道重建，删除了在通道迁移到 DeltaChannel 之前的检查点处存储的写入。
> * 自定义加密 JSON 处理程序现在接收与加密值匹配的 `EncryptionContext`。检查点 JSON 列使用 `field="metadata"` 或 `field="channel_values"`；运行配置元数据解密为`model="run"`、`field="metadata"`。 Blob 处理程序未更改。忽略模型和字段的处理程序不需要更改，并且静态格式不变。
> * 修复使用自定义 FastAPI 或 Starlette 应用程序的部署的重复队列调度程序启动问题。
> * 修复了 webhook 字段白名单。
> * 修复了由于自定义加密的线程锁争用导致的间歇性运行创建失败。
> * 修复了清理器可能会因待处理运行的大量积压日志而失败的错误。
>> ### 安全
>
> * 修复了使用 if_not_exists 运行可以绕过 create_run auth 的错误。
> * 修复了默认通配符 CORS 策略，因此除非配置了可信来源，否则浏览器凭据将被禁用。
> * 将@langchain/langgraph 碰撞到`1.4.12` 并将@langchain/langgraph-checkpoint 碰撞到`1.1.5` 以解析[GHSA-j87f-x5h5-gr75](https://github.com/langchain-ai/langgraphjs/security/advisories/GHSA-j87f-x5h5-gr75)。

## v0.13

最新版本：`0.13.8`

### 变化

#### 新功能

* 将每个方法的一元响应字节速率限制添加到核心服务器。
* 添加对 Redis 连接的 AWS IAM 身份验证支持。
* 接受 A2A 文件部分作为 LangChain 多模式内容块。
* 减少 JavaScript API Docker 镜像大小和 SBOM 组件数量。
* 添加对 A2A FilePart 输出和座席卡上可配置的每个助理媒体模式的支持。
* 添加对代理服务器运行时和映像的 Python 3.14 支持。
* 添加 `A2A_ALLOWED_TOOL_CALL_RESULTS` 环境变量以将 A2A 工具调用结果限制为工具名称白名单。

#### 修复* 修复 Go 核心日志中丢失的请求元数据和跟踪相关性。
* 修复启用 X 射线渲染时带有子图的工厂图的自托管 Studio 图形可视化。
* 禁用速率限制并在速率限制配置无效时发出警告，而不是阻止服务器启动。
* 通过环境变量专门配置核心速率限制。
* 将 Postgres IAM 身份验证提供程序环境变量重命名为 `AGENT_POSTGRES_IAM_AUTH_PROVIDER`。
* 将 Redis IAM 身份验证提供程序环境变量重命名为 AGENT_REDIS_IAM_AUTH_PROVIDER。
* 修复队列入口点导入顺序，以防止与 API 一起运行时发生端口绑定冲突。
* 修复 A2A 流以将最终输出作为工件返回，并过滤任务历史记录以进行公共对话。
* 将存储搜索和 list_namespaces 修复为与段边界匹配的范围名称空间，并将名称空间标签视为文字字符。
* 修复了如果工作人员在确认取消之前死亡则可以重试取消的运行的错误。
* 修复工具路由使用 Send 对象时 JavaScript 图形检查点失败的问题。
* 在 gRPC 序列化中拒绝 Send.timeout，以防止每个任务超时语义的无提示丢失。* 修复配置自定义静态加密时 DeltaChannel 线程的静默修剪失败问题。
* 恢复任务历史记录中的 A2A 工具结果 DataPart 和流状态更新。
* 从 0.3.5 开始恢复对 `langgraph-sdk` 版本的支持。
* 修复由于未固定的 Datadog 跟踪器安装拉动 opentelemetry-api 1.45.0 导致代理服务器启动崩溃 (`ImportError: _ExtendedAttributes`)。

#### 安全

* 在 Postgres 运行时创建条件线程期间强制执行线程授权过滤器 ([GHSA-747p-c922-m55f](https://github.com/langchain-ai/helm/security/advisories/GHSA-747p-c922-m55f))。受影响的版本并未始终在此路径上应用自定义`@auth`过滤器，因此知道其他用户线程 ID 的经过身份验证的用户可以针对该线程创建运行并观察或修改其对话状态。仅使用内存运行时的部署不受影响。
* 将 @langchain/langgraph 升级到 1.4.12，将 @langchain/langgraph-checkpoint 升级到 1.1.5 以解决 [GHSA-j87f-x5h5-gr75](https://github.com/langchain-ai/langgraphjs/security/advisories/GHSA-j87f-x5h5-gr75)。
* 升级至1.83.2修复grpc-go安全漏洞。
* 通过将嵌入式 Datadog init 二进制文件更新到 1.10.4，修复了嵌入式 Datadog init 二进制文件中报告的漏洞。
* 将可选的 OpenTelemetry 跟踪器的请求依赖项固定到修补版本。* 将Go工具链更新至1.26.8并升级`golang.org/x/mod`以解决校验和数据库验证漏洞。
* 向后移植修补了 Python 和 JavaScript 依赖项以解决安全建议。
* 重建基于 Wolfi 的 Python 和 Node Agent Server 映像时刷新系统包。
* 更新捆绑的 npm 工具以解决服务器映像中的依赖漏洞。
* 修补服务器依赖项中的 AnyIO 漏洞，保留 HTTPS webhook 兼容性，并防止过时的 Python 包文件在映像升级中幸存。> [手风琴] v0.13 发布
>
> **2026-09-25**
>
> ## v0.13.8
>
> ### 修复
>
> * 修复由于未固定的 Datadog 跟踪器安装拉动 opentelemetry-api 1.45.0 导致的代理服务器启动崩溃 (`ImportError: _ExtendedAttributes`)。
>
> **2026-09-22**
>
> ## v0.13.7
>
> ### 安全
>
> * 更新捆绑的 npm 工具以解决服务器镜像中的依赖漏洞。
> * 修补服务器依赖项中的 AnyIO 漏洞，保留 HTTPS webhook 兼容性，并防止过时的 Python 包文件在映像升级中幸存。
>
> **2026-09-17**
>
> ## v0.13.6
>
> ### 安全
>
> * 重建基于 Wolfi 的 Python 和 Node Agent Server 镜像时刷新系统包。
>
> **2026-09-15**
>
> ## v0.13.5
>
> ### 安全
>
> * 将可选的 OpenTelemetry 跟踪器的请求依赖项固定到已修补的版本。
> * 将Go工具链更新至1.26.8并升级`golang.org/x/mod`以解决校验和数据库验证漏洞。
> * 向后移植修补了 Python 和 JavaScript 依赖项以解决安全建议。
>
> **2026-09-04**
>
> ## v0.13.4
>
> ### 安全
>
> * 通过将嵌入式 Datadog init 二进制文件更新到 1.10.4 来修复其中报告的漏洞。
>
> **2026-09-01**
>
> ## v0.13.3
>
> ### 安全
>> * 升级至1.83.2修复grpc-go安全漏洞。
>
> **2026-08-28**
>
> ## v0.13.2
>
> ### 修复
>
> * 从 0.3.5 开始恢复对 `langgraph-sdk` 版本的支持。
>
> **2026-08-27**
>
> ## v0.13.1
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-08-20**
>
> ## v0.13.0
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-08-20**
>
> ## v0.13.0rc6
>
> ### 安全
>
> * 将 @langchain/langgraph 升级到 1.4.12，将 @langchain/langgraph-checkpoint 升级到 1.1.5 以解决 [GHSA-j87f-x5h5-gr75](https://github.com/langchain-ai/langgraphjs/security/advisories/GHSA-j87f-x5h5-gr75)。
>
> **2026-08-17**
>
> ## v0.13.0rc5
>
> ### 安全
>
> * 在 Postgres 运行时创建条件线程期间强制执行线程授权过滤器 ([GHSA-747p-c922-m55f](https://github.com/langchain-ai/helm/security/advisories/GHSA-747p-c922-m55f))。受影响的版本并未始终在此路径上应用自定义`@auth`过滤器，因此知道其他用户线程 ID 的经过身份验证的用户可以针对该线程创建运行并观察或修改其对话状态。仅使用内存运行时的部署不受影响。
>
> **2026-08-12**
>
> ## v0.13.0rc4
>
> ### 新功能
>
> * 添加 `A2A_ALLOWED_TOOL_CALL_RESULTS` 环境变量以将 A2A 工具调用结果限制为工具名称白名单。
>
> **2026-08-08**
>> ## v0.13.0rc3
>
> ### 新功能
>
> * 添加对 A2A FilePart 输出的支持以及座席卡上可配置的每个助理媒体模式。
> * 添加对代理服务器运行时和映像的 Python 3.14 支持。
>
> ### 修复
>
> * 恢复任务历史记录中的 A2A 工具结果 DataPart 和流状态更新。
>
> **2026-08-06**
>
> ## v0.13.0rc2
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-08-04**
>
> ## v0.13.0rc1
>
> ### 新功能
>
> * 将每个方法的一元响应字节速率限制添加到核心服务器。
> * 添加对 Redis 连接的 AWS IAM 身份验证支持。
> * 接受 A2A 文件部分作为 LangChain 多模式内容块。
> * 减少 JavaScript API Docker 镜像大小和 SBOM 组件数量。
>
> ### 修复
>
> * 修复 Go 核心日志中丢失的请求元数据和跟踪相关性。
> * 修复启用 X 射线渲染时带有子图的工厂图形的自托管 Studio 图形可视化。
> * 禁用速率限制并在速率限制配置无效时发出警告，而不是阻止服务器启动。
> * 通过环境变量专门配置核心速率限制。
> * 将 Postgres IAM 身份验证提供程序环境变量重命名为 `AGENT_POSTGRES_IAM_AUTH_PROVIDER`。> * 将 Redis IAM 身份验证提供程序环境变量重命名为 AGENT_REDIS_IAM_AUTH_PROVIDER。
> * 修复队列入口点导入顺序，以防止与 API 一起运行时发生端口绑定冲突。
> * 修复 A2A 流，以将最终输出作为工件返回，并过滤任务历史记录以进行公共对话。
> * 将存储搜索和 list_namespaces 修复为与段边界匹配的范围名称空间，并将名称空间标签视为文字字符。
> * 修复了如果工作人员在确认取消之前死亡则可以重试取消的运行的错误。
> * 修复工具路由使用 Send 对象时 JavaScript 图形检查点故障。
> * 在 gRPC 序列化中拒绝 Send.timeout，以防止每个任务超时语义的无提示丢失。
> * 修复配置自定义静态加密时 DeltaChannel 线程的静默修剪失败问题。

## v0.12

最新版本：`0.12.12`

### 变化

#### 新功能* 通过 OpenTelemetry Prometheus 客户端发出代理服务器指标，将延迟单位更新为毫秒并重命名多个池计数器。
* 添加助手、运行、crons 和线程的搜索结果成本限制。
* 添加 Redis 运行队列的选择加入跟踪日志记录。
* 添加 gRPC 支持的存储后端，支持使用 TTL 进行 get 和 put 操作。
* 将速率限制配置限制仪表和每个存储桶关键标签添加到运行时指标。
* 将删除、搜索和列出命名空间添加到 gRPC 存储。
* 在运行中添加`langsmith_session_name`字段来存储LangSmith跟踪项目名称。
* 添加对 Postgres 连接的 Azure IAM 身份验证支持。
* 添加对 Redis 连接的 Azure IAM 身份验证支持。
* 添加 Wolfi Python 和 Node.js 服务器映像的 FIPS 变体。
* 添加 `A2A_ALLOWED_TOOL_CALL_RESULTS` 环境变量以将 A2A 工具调用结果限制为工具名称白名单。

#### 修复* 将面向客户的支持链接更新到支持门户。
* 修复仅 TLS 集群上的 Redis 集群发布/订阅连接失败问题。
* 修复了在无状态线程命令上导致虚假 no_such_interrupt 错误的竞争条件。
* 修复在 JS 部署中使用stream_subgraphs=True 时删除子图的自定义流事件。
* 修复 join_stream 以在按流模式过滤时正确包含命名空间子图事件。
* 修复受影响助手、事件流和 inmem 部署路由的 OpenAPI 文档字符串解析警告。
* 通过等待中断持续来修复 WebSocket 输入响应中的竞争条件。
* 为每个入口点分配 JavaScript 工作端口，以防止共享网络命名空间中发生冲突。
* 修复 OTLP 指标客户端中的直方图存储桶配置。
* 修复每次运行上下文未转发到图工厂函数的问题。
* 修复默认LangSmith跟踪副本初始化中的竞争条件。
* 修复内存中流发布中可能导致恐慌的竞争条件。
* 将 inmem 线程创建修复为默认值 None。
* 将 JS 部署的读取空闲超时从 15 秒延长至 30 秒。* 修复 JavaScript 远程图运行以转发请求的持久性模式。
* 当给定无效的速率限制配置时，禁用速率限制并发出警告，而不是阻止启动。
* 重命名 Postgres 和 Redis 的 IAM 身份验证环境变量以防止命名冲突。
* 接受 A2A FilePart 输入并将其转换为 LangChain 多模式内容块。
* 修复并置 API 和队列工作进程之间的自定义 JavaScript 身份验证端口冲突。
* 修复存储搜索和 list_namespaces 以精确匹配命名空间段，并将 `_` 和 `%` 视为文字字符。
* 修复工具路由使用 Send 对象时 JS 图形检查点失败的问题。
* 修复 A2A 流，以在终端状态之前将最终输出作为工件返回，并将任务历史记录限制为公共客户端和代理对话轮次。
* 从 0.3.5 开始恢复对 `langgraph-sdk` 版本的支持。

＃＃＃＃ 安全* 修复商店 API 丢弃由身份验证处理程序返回的授权过滤器。
* 默认情况下，在 Go 核心服务器中启用 FIPS 140-3 合规性。
* 通过链接基础映像的经 FIPS 验证的 OpenSSL 提供程序，在 Wolfi/Chainguard FIPS Agent Server 映像中为 Node.js 加密启用 FIPS 模式。
* 在 Postgres 运行时创建条件线程期间强制执行线程授权过滤器 ([GHSA-747p-c922-m55f](https://github.com/langchain-ai/helm/security/advisories/GHSA-747p-c922-m55f))。受影响的版本并未始终在此路径上应用自定义`@auth`过滤器，因此知道其他用户线程 ID 的经过身份验证的用户可以针对该线程创建运行并观察或修改其对话状态。仅使用内存运行时的部署不受影响。
* 将 @langchain/langgraph 升级到 1.4.12，将 @langchain/langgraph-checkpoint 升级到 1.1.5 以解决 [GHSA-j87f-x5h5-gr75](https://github.com/langchain-ai/langgraphjs/security/advisories/GHSA-j87f-x5h5-gr75)。
* 升级至1.83.2修复grpc-go安全漏洞。
* 通过将嵌入式 Datadog init 二进制文件更新到 1.10.4，修复了嵌入式 Datadog init 二进制文件中报告的漏洞。
* 重建基于 Wolfi 的 Python 和 Node Agent Server 映像时刷新系统包。* 修补服务器依赖项中的 AnyIO 漏洞，保留 HTTPS webhook 兼容性，并防止过时的 Python 包文件在映像升级中幸存。
* 更新捆绑的 npm 工具以解决服务器映像中的依赖漏洞。

#### 一般说明

* 从服务器镜像中删除未使用的`bun`运行时。

> [手风琴] v0.12 发布
>
> **2026-09-22**
>
> ## v0.12.12
>
> ### 安全
>
> * 修补服务器依赖项中的 AnyIO 漏洞，保留 HTTPS webhook 兼容性，并防止过时的 Python 包文件在映像升级中幸存。
> * 更新捆绑的 npm 工具以解决服务器镜像中的依赖漏洞。
>
> **2026-09-17**
>
> ## v0.12.11
>
> ### 安全
>
> * 重建基于 Wolfi 的 Python 和 Node Agent Server 镜像时刷新系统包。
>
> **2026-09-15**
>
> ## v0.12.10
>
> ### 安全
>
> * 升级至1.83.2修复grpc-go安全漏洞。
> * 通过将嵌入式 Datadog init 二进制文件更新到 1.10.4 来修复其中报告的漏洞。
>
> **2026-08-28**
>
> ## v0.12.9
>
> ### 修复
>
> * 从 0.3.5 开始恢复对 `langgraph-sdk` 版本的支持。
>
> **2026-08-27**
>
> ## v0.12.8
>
> ### 安全
>> * 包括依赖项和安全维护更新。
>
> **2026-08-20**
>
> ## v0.12.7
>
> ### 安全
>
> * 将 @langchain/langgraph 升级到 1.4.12，将 @langchain/langgraph-checkpoint 升级到 1.1.5 以解决 [GHSA-j87f-x5h5-gr75](https://github.com/langchain-ai/langgraphjs/security/advisories/GHSA-j87f-x5h5-gr75)。
>
> **2026-08-18**
>
> ## v0.12.6
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-08-17**
>
> ## v0.12.5
>
> ### 安全
>
> * 在 Postgres 运行时创建条件线程期间强制执行线程授权过滤器 ([GHSA-747p-c922-m55f](https://github.com/langchain-ai/helm/security/advisories/GHSA-747p-c922-m55f))。受影响的版本并未始终在此路径上应用自定义`@auth`过滤器，因此知道其他用户线程 ID 的经过身份验证的用户可以针对该线程创建运行并观察或修改其对话状态。仅使用内存运行时的部署不受影响。
>
> **2026-08-13**
>
> ## v0.12.4
>
> ### 新功能
>
> * 添加 `A2A_ALLOWED_TOOL_CALL_RESULTS` 环境变量以将 A2A 工具调用结果限制为工具名称白名单。
>
> **2026-08-11**
>
> ## v0.12.3
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-08-09**
>
> ## v0.12.2
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-08-07**
>
> ## v0.12.1
>> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-08-04**
>
> ## v0.12.0
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-08-04**
>
> ## v0.12.0rc10
>
> ### 修复
>
> * 修复 A2A 流，以在终端状态之前将最终输出作为工件返回，并将任务历史记录限制为公共客户端和代理对话轮次。
>
> **2026-08-04**
>
> ## v0.12.0rc9
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-08-03**
>
> ## v0.12.0rc8
>
> ### 修复
>
> * 修复存储搜索和 list_namespaces 以精确匹配命名空间段，并将 `_` 和 `%` 视为文字字符。
> * 修复工具路由使用 Send 对象时 JS 图形检查点失败的问题。
>
> **2026-07-24**
>
> ## v0.12.0rc7
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-07-23**
>
> ## v0.12.0rc6
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-07-23**
>
> ## v0.12.0rc5
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-07-21**
>
> ## v0.12.0rc4
>
> ### 修复
>> * 接受 A2A FilePart 输入并将其转换为 LangChain 多模式内容块。
> * 修复并置 API 和队列工作进程之间的自定义 JavaScript 身份验证端口冲突。
>
> **2026-07-20**
>
> ## v0.12.0rc3
>
> ### 修复
>
> * 重命名 Postgres 和 Redis 的 IAM 身份验证环境变量以防止命名冲突。
>
> **2026-07-17**
>
> ## v0.12.0rc2
>
> ### 修复
>
> * 当给定无效的速率限制配置时，通过警告禁用速率限制，而不是阻止启动。
>
> **2026-07-15**
>
> ## v0.12.0rc1
>
> ### 新功能
>
> * 通过 OpenTelemetry Prometheus 客户端发出代理服务器指标，将延迟单位更新为毫秒并重命名多个池计数器。
> * 添加助手、运行、cron 和线程的搜索结果成本限制。
> * 添加 Redis 运行队列的选择加入跟踪日志记录。
> * 添加 gRPC 支持的存储后端，支持使用 TTL 进行 get 和 put 操作。
> * 将速率限制配置限制仪表和每个存储桶关键标签添加到运行时指标。
> * 将删除、搜索和列出命名空间添加到 gRPC 存储。
> * 在运行中添加`langsmith_session_name`字段来存储LangSmith跟踪项目名称。> * 添加对 Postgres 连接的 Azure IAM 身份验证支持。
> * 添加对 Redis 连接的 Azure IAM 身份验证支持。
> * 添加 Wolfi Python 和 Node.js 服务器映像的 FIPS 变体。
>
> ### 修复
>
> * 将面向客户的支持链接更新到支持门户。
> * 修复仅 TLS 集群上的 Redis 集群发布/订阅连接失败问题。
> * 修复在无状态线程命令上导致虚假 no_such_interrupt 错误的竞争条件。
> * 修复在 JS 部署中使用 stream_subgraphs=True 时删除子图的自定义流事件。
> * 修复 join_stream 以在按流模式过滤时正确包含命名空间子图事件。
> * 修复受影响助手、事件流和 inmem 部署路由的 OpenAPI 文档字符串解析警告。
> * 通过等待中断持续来修复 WebSocket 输入响应中的竞争条件。
> * 为每个入口点分配 JavaScript 工作端口，以防止共享网络命名空间中发生冲突。
> * 修复 OTLP 指标客户端中的直方图存储桶配置。
> * 修复每次运行上下文未转发到图形工厂函数的问题。
> * 修复默认LangSmith跟踪副本初始化中的竞争条件。> * 修复内存中流发布中可能导致恐慌的竞争条件。
> * 将 inmem 线程创建修复为默认值 None。
> * 将 JS 部署的读取空闲超时从 15 秒延长至 30 秒。
> * 修复 JavaScript 远程图形运行以转发请求的持久性模式。
>
> ### 安全
>
> * 修复存储 API 丢弃由身份验证处理程序返回的授权过滤器的问题。
> * 在 Go 核心服务器中默认启用 FIPS 140-3 合规性。
> * 通过链接基础映像的经过 FIPS 验证的 OpenSSL 提供程序，为 Wolfi/Chainguard FIPS Agent Server 映像中的 Node.js 加密启用 FIPS 模式。
>
> ### 一般说明
>
> * 从服务器镜像中删除未使用的 `bun` 运行时。

## v0.11

最新版本：`0.11.4`

### 变化

#### 新功能* 添加了 DeltaChannel 感知修剪，仅保留状态重建所需的最小祖先检查点，取代了之前拒绝修剪具有活动 Delta 通道的线程的方法。支持 Postgres、SQLite、DeferredDelete 和内存运行时。
* 为 MongoDB 检查点添加了 DeltaChannel 感知修剪，仅保留状态重建所需的最小祖先检查点和 delta 通道 blob。
* 添加了选择加入 Prometheus 指标抓取支持。设置 `LSD_PROM_METRICS_ENABLED=true` 以在端口 `LSD_PROM_METRICS_PORT`（默认 9464）的专用 Prometheus 抓取端点上公开 OTel 指标（运行生命周期、延迟、流、工作量指标）。当两者都配置完毕后，Datadog OTLP 推送将继续与 Prometheus 一起工作。
* 添加了针对一元 core-api RPC 和 Redis 流发布字节的选择加入 Go 核心速率限制，以及 Redis 支持的 GCRA 强制、影子/强制模式以及带有 YAML 覆盖的 `LS_RATE_LIMITS` 引导配置。
* 允许传递自定义证书和密钥文件（`ssl_certfile`、`ssl_keyfile`）以通过 HTTPS 运行开发服务器。
* 添加了 `coreApi.runQueueTraceLog` 配置标志（`LSD_RUN_QUEUE_TRACE_LOG` 环境变量，默认为 `false`）以启用详细的 Redis 运行队列跟踪日志。* 添加了速率限制可观测性指标，包括配置限制指标（`lg_api_rate_limit_configured_rate`、`lg_api_rate_limit_configured_burst`）和每个存储桶的`rate_limit_key` 决策、错误和成本指标标签。
* 为助手、运行、crons 和线程搜索添加了核心搜索成本率限制，通过现有的速率限制配置和指标进行连接。
* 在每次运行中添加了 `langsmith_session_name` 字段。该字段是启用跟踪时的LangSmith跟踪项目名称。通过 `/info` 公开支持，以便 Studio 可以检测支持该字段的 API 版本。
* 添加了 Wolfi Python 和 JS 服务器映像的 `-fips` 变体（例如 `3.13-wolfi-fips`、`22-wolfi-fips`），使用 Go FIPS 140 加密模块和适用于 Node.js 的 FIPS 强化 OpenSSL 构建。
* 添加了 DeltaChannel 感知修剪，仅保留状态重建所需的最小祖先检查点，取代了之前拒绝修剪具有活动 Delta 通道的线程的方法。
* 在每次运行中添加了 `langsmith_session_name` 字段，并通过 `/info` 公开支持，以便 Studio 可以检测支持该字段的 API 版本。

#### 修复* 将 @langchain/langgraph 升级到 1.4.12，将 @langchain/langgraph-checkpoint 升级到 1.1.5 以解决 [GHSA-j87f-x5h5-gr75](https://github.com/langchain-ai/langgraphjs/security/advisories/GHSA-j87f-x5h5-gr75)。
* 修复了协议 v2 在 JS 图上运行时默默失败的问题。由于严格的流模式验证，sidecar 以 400 拒绝了`streamEvents`，错误被吞没，并运行错误地报告成功，执行了 0 个节点。在 HTTP 边界处放宽了流模式验证，现在在非 2xx sidecar 响应上引发明显的错误，而不是掩盖故障。
* 修复了针对 JS sidecar（远程）图的协议 v2 事件流，该事件流通过遗留重建路径错误地提供服务。远程图现在使用 LangGraphJS 的本机 v3 流进行 v2 事件流运行，解决工具调用不渲染、无头中断从不执行或恢复以及恢复后最终消息上出现 `400: tool_use ids must be unique` 错误的问题。
* 现在删除运行会跳过使用 DeltaChannel 的线程的检查点删除，并仅删除运行记录。存储增量写入的检查点稍后检查点所依赖的将被保留。使用线程修剪 API 回收增量通道线程上的检查点存储。
* 修复了 Prometheus 指标导出并调整了 OpenTelemetry 导出器配置。* 将 0.11.0rc1 中引入的 `starlette` 下限放回到 `>=0.38.6`，因此 `langgraph-api` 可以与固定旧 Starlette 版本的环境一起安装。构建仍然通过锁定文件将 Starlette 解析为 1.0.1。
* 修复了 Event Streaming v2 的 HTTP `input.respond` 验证，以从持久线程行读取挂起的中断，而不是重建线程状态，从而防止有效的 HITL 恢复在重新连接、重新部署或线程状态查找失败后错误地返回 `no_such_interrupt`。
* 修复了`input.respond`，因此可选的`update`和`goto`参数将转发到与恢复值相同的`Command`。
* 修复了从非增量通道迁移到 DeltaChannel 的通道的 DeltaChannel 重播问题。检查点无法正确识别头部种子检查点，这可能会为非加法减速器产生错误的重建状态。
* 修复了在 JS 部署上使用 `stream_mode=["custom"]` 和 `stream_subgraphs=True` 时，从子图发出的自定义流事件不会转发到客户端的问题。
* 修复了使用 `stream_mode` 过滤器调用 `join_stream` 可能会导致子图中的非消息事件被错误地从结果中过滤掉的错误。* 修复了当 API 服务器和队列工作线程在同一个 Kubernetes Pod 中作为单独的容器运行时，JS 工作线程端口冲突。队列入口点现在偏移环回端口。
* 修复了 Redis 集群 pub/sub 在 `REDIS_CLUSTER=true` 时无法在仅 TLS 集群上连接的问题，之前曾尝试拨打端口 `0`。
* 修复了指标迁移后的 OTLP 延迟直方图存储桶配置，因此延迟指标使用转换为毫秒的传统秒级存储桶，为长时间 HTTP 轮询、队列等待和运行执行恢复准确的 p95/p99。
* 使队列运行查询字段选择明确以实现向后兼容性，因此可以添加新的运行架构字段，而不会在回滚期间破坏旧服务器版本。
* 当给定无效的速率限制配置时，禁用速率限制并发出警告，而不是阻止启动。

＃＃＃＃ 安全* 在 Postgres 运行时创建条件线程期间强制执行线程授权过滤器 ([GHSA-747p-c922-m55f](https://github.com/langchain-ai/helm/security/advisories/GHSA-747p-c922-m55f))。受影响的版本并未始终在此路径上应用自定义`@auth`过滤器，因此知道其他用户线程 ID 的经过身份验证的用户可以针对该线程创建运行并观察或修改其对话状态。仅使用内存运行时的部署不受影响。

#### 一般说明

* 包括 PyJWT、LangSmith、密码学、Hono、undici、`golang.org/x/net`、`golang.org/x/crypto` 和 Starlette 的安全依赖项更新。
* 代理服务器指标现在通过专用 Prometheus 抓取端点上的 OpenTelemetry/Prometheus 客户端发出（`LSD_PROM_METRICS_PORT`，默认 9464）。设置 `LSD_PROM_METRICS_ENABLED=true` 以启用端点，并设置 `EXPOSE_INTERNAL_METRICS_PROMETHEUS=true` 以公开从主 API `/metrics` 路径迁移的内部指标。默认情况下，Prometheus 端点仅提供 LSD 部署 UI 指标。* **对于 Prometheus 抓取工具和仪表板可能会造成破坏**：点收集器位于 OTLP Prometheus 端口，而不是主 API `/metrics` 路径。 `lg_api_http_requests_latency_seconds` 现在为 `lg_api_http_requests_latency`，并报告毫秒而不是秒。池请求计数器现在使用 `_total` 后缀（`lg_api_pg_pool_requests_queued_total`、`lg_api_pg_pool_requests_errors_total`）。删除了 `lg_api_pending_runs_wait_time_*` 仪表，取而代之的是 `lg_api_run_queue_wait_time_1st_attempt` 延迟直方图。
* Wolfi (`chainguard-base-fips`) 服务器映像现在提供符合 FIPS 的 Go 核心服务器和 FIPS 模式节点，并且不再包含未使用的 Bun 运行时。
* 针对 `thread_ls_user_id_idx` 和 `thread_assistant_id_idx` btree 索引应用了搁浅的 Postgres 迁移 `061`。> [手风琴] v0.11 发布
>
> **2026-08-20**
>
> ## v0.11.4
>
> ### 安全
>
> * 将 @langchain/langgraph 升级到 1.4.12，将 @langchain/langgraph-checkpoint 升级到 1.1.5 以解决 [GHSA-j87f-x5h5-gr75](https://github.com/langchain-ai/langgraphjs/security/advisories/GHSA-j87f-x5h5-gr75)。
>
> **2026-08-17**
>
> ## v0.11.3
>
> ### 安全
>
> * 在 Postgres 运行时创建条件线程期间强制执行线程授权过滤器 ([GHSA-747p-c922-m55f](https://github.com/langchain-ai/helm/security/advisories/GHSA-747p-c922-m55f))。受影响的版本并未始终在此路径上应用自定义 `@auth` 过滤器，因此知道其他用户线程 ID 的经过身份验证的用户可以针对该线程创建运行并观察或修改其对话状态。仅使用内存运行时的部署不受影响。
>
> **2026-07-28**
>
> ## v0.11.2
>
> ### 安全
>
> * 包括依赖项和安全维护更新。
>
> **2026-07-17**
>
> ## v0.11.1
>
> ### 修复
>
> * 当给定无效的速率限制配置时，通过警告禁用速率限制，而不是阻止启动。
>
> **1970-01-01**
>
> ## v0.11.0
>
> ### 新功能
>
> * 添加了 DeltaChannel 感知修剪，仅保留状态重建所需的最小祖先检查点，取代了之前拒绝修剪具有活动 Delta 通道的线程的方法。> * 添加了选择加入 Prometheus 指标抓取支持。设置 `LSD_PROM_METRICS_ENABLED=true` 以在端口 `LSD_PROM_METRICS_PORT`（默认 9464）的专用 Prometheus 抓取端点上公开 OTel 指标（运行生命周期、延迟、流、工作量指标）。当两者都配置完毕后，Datadog OTLP 推送将继续与 Prometheus 一起工作。
> * 添加了 `coreApi.runQueueTraceLog` 配置标志（`LSD_RUN_QUEUE_TRACE_LOG` 环境变量，默认为 `false`）以启用详细的 Redis 运行队列跟踪日志。
> * 在每次运行中添加了 `langsmith_session_name` 字段，并通过 `/info` 公开支持，以便 Studio 可以检测支持该字段的 API 版本。
> * 添加了 Wolfi Python 和 JS 服务器映像的 `-fips` 变体（例如 `3.13-wolfi-fips`、`22-wolfi-fips`），使用 Go FIPS 140 加密模块和适用于 Node.js 的 FIPS 强化 OpenSSL 构建。
>
> ### 修复
>
> * 修复了协议 v2 在 JS 图上运行时默默失败的问题。由于严格的流模式验证，sidecar 以 400 拒绝了`streamEvents`，错误被吞没，并运行错误地报告成功，执行了 0 个节点。在 HTTP 边界处放宽了流模式验证，现在在非 2xx sidecar 响应上引发明显的错误，而不是掩盖故障。> * 修复了针对 JS sidecar（远程）图的协议 v2 事件流，该事件流通过遗留重建路径被错误地提供。远程图现在使用 LangGraphJS 的本机 v3 流进行 v2 事件流运行，解决工具调用不渲染、无头中断从不执行或恢复以及恢复后最终消息上出现 `400: tool_use ids must be unique` 错误的问题。
> * 现在删除运行会跳过使用 DeltaChannel 的线程的检查点删除，并仅删除运行记录。存储增量写入的检查点稍后检查点所依赖的将被保留。使用线程修剪 API 回收增量通道线程上的检查点存储。
> * 修复了 Event Streaming v2 的 HTTP `input.respond` 验证，以从持久线程行读取挂起的中断，而不是重建线程状态，从而防止有效的 HITL 恢复在重新连接、重新部署或线程状态查找失败后错误地返回 `no_such_interrupt`。
> * 修复了 `input.respond`，因此可选的 `update` 和 `goto` 参数将转发到与恢复值相同的 `Command`。> * 修复了从非增量通道迁移到 DeltaChannel 的通道的 DeltaChannel 重播问题。检查点无法正确识别头部种子检查点，这可能会为非加法减速器产生错误的重建状态。
> * 修复了在 JS 部署上使用 `stream_mode=["custom"]` 和 `stream_subgraphs=True` 时，从子图发出的自定义流事件不会转发到客户端的问题。
> * 修复了使用 `stream_mode` 过滤器调用 `join_stream` 可能导致子图中的非消息事件从结果中错误过滤的错误。
> * 修复了 Redis 集群 pub/sub 在 `REDIS_CLUSTER=true` 时无法在仅 TLS 集群上连接的问题，之前曾尝试拨打端口 `0`。
> * 使队列运行查询字段选择明确以实现向后兼容性，因此可以添加新的运行架构字段，而不会在回滚期间破坏旧服务器版本。
>
> **2026-07-09**
>
> ## v0.11.0rc14
>
> ### 修复
>
> * 修复了指标迁移后的 OTLP 延迟直方图存储桶配置，因此延迟指标使用转换为毫秒的传统秒级存储桶，为长时间 HTTP 轮询、队列等待和运行执行恢复准确的 p95/p99。> * 使队列运行查询字段选择明确以实现向后兼容性，因此可以添加新的运行架构字段，而不会在回滚期间破坏旧服务器版本。
>
> **2026-07-08**
>
> ## v0.11.0rc13
>
> ### 修复
>
> * 修复了当 API 服务器和队列工作线程在同一个 Kubernetes pod 中作为单独的容器运行时，JS 工作线程端口冲突。队列入口点现在偏移环回端口。
> * 修复了 Redis 集群 pub/sub 在 `REDIS_CLUSTER=true` 时无法在仅 TLS 集群上连接的问题，之前曾尝试拨打端口 `0`。
>
> **2026-07-08**
>
> ## v0.11.0rc12
>
> ### 新功能
>
> * 添加了 Wolfi Python 和 JS 服务器映像的 `-fips` 变体（例如 `3.13-wolfi-fips`、`22-wolfi-fips`），使用 Go FIPS 140 加密模块和适用于 Node.js 的 FIPS 强化 OpenSSL 构建。
>
> **2026-07-07**
>
> ## v0.11.0rc11
>
> ### 新功能
>
> * 在每次运行中添加了 `langsmith_session_name` 字段。该字段是启用跟踪时的LangSmith跟踪项目名称。通过 `/info` 公开支持，以便 Studio 可以检测支持该字段的 API 版本。
>
> ### 一般说明
>
> * 针对 `thread_ls_user_id_idx` 和 `thread_assistant_id_idx` btree 索引应用搁浅的 Postgres 迁移 `061`。
>
> **2026-07-02**
>
> ## v0.11.0rc10
>> ### 新功能
>
> * 为助手、运行、crons 和线程搜索添加了核心搜索成本率限制，通过现有的速率限制配置和指标进行连接。
>
> ### 一般说明
>
> * Wolfi (`chainguard-base-fips`) 服务器映像现在提供符合 FIPS 的 Go 核心服务器和 FIPS 模式节点，并且不再包含未使用的 Bun 运行时。
>
> **2026-07-01**
>
> ## v0.11.0rc9
>
> ### 修复
>
> * 修复了使用 `stream_mode` 过滤器调用 `join_stream` 可能导致子图中的非消息事件从结果中错误过滤的错误。
>
> **2026-06-30**
>
> ## v0.11.0rc8
>
> ### 一般说明
>
> * 代理服务器指标现在通过专用 Prometheus 抓取端点上的 OpenTelemetry/Prometheus 客户端发出（`LSD_PROM_METRICS_PORT`，默认 9464）。设置 `LSD_PROM_METRICS_ENABLED=true` 以启用端点，设置 `EXPOSE_INTERNAL_METRICS_PROMETHEUS=true` 以公开从主 API `/metrics` 路径迁移的内部指标。默认情况下，Prometheus 端点仅提供 LSD 部署 UI 指标。> * **对于 Prometheus 抓取工具和仪表板可能会造成破坏**：点收集器位于 OTLP Prometheus 端口，而不是主 API `/metrics` 路径。 `lg_api_http_requests_latency_seconds` 现在是 `lg_api_http_requests_latency` 并报告毫秒而不是秒。池请求计数器现在使用 `_total` 后缀（`lg_api_pg_pool_requests_queued_total`、`lg_api_pg_pool_requests_errors_total`）。删除了 `lg_api_pending_runs_wait_time_*` 仪表，取而代之的是 `lg_api_run_queue_wait_time_1st_attempt` 延迟直方图。
>
> **2026-06-30**
>
> ## v0.11.0rc7
>
> ### 修复
>
> * 修复了在 JS 部署上使用 `stream_mode=["custom"]` 和 `stream_subgraphs=True` 时，从子图发出的自定义流事件不会转发到客户端的问题。
>
> ### 一般说明
>
> * 包括 PyJWT、LangSmith、密码学、Hono、undici、`golang.org/x/net`、`golang.org/x/crypto` 和 Starlette 的安全依赖项更新。
>
> **2026-06-26**
>
> ## v0.11.0rc6
>
> ### 新功能
>
> * 添加了速率限制可观测性指标，包括配置限制指标（`lg_api_rate_limit_configured_rate`、`lg_api_rate_limit_configured_burst`）和每个存储桶的 `rate_limit_key` 决策、错误和成本指标标签。
>
> **2026-06-25**
>
> ## v0.11.0rc5
>
> ### 修复
>> * 修复了从非增量通道迁移到 DeltaChannel 的通道的 DeltaChannel 重播问题。检查点无法正确识别头部种子检查点，这可能会为非加法减速器产生错误的重建状态。
>
> **2026-06-18**
>
> ## v0.11.0rc4
>
> ### 修复
>
> * 修复了 Event Streaming v2 的 HTTP `input.respond` 验证，以从持久线程行读取挂起的中断，而不是重建线程状态，从而防止有效的 HITL 恢复在重新连接、重新部署或线程状态查找失败后错误地返回 `no_such_interrupt`。
> * 修复了 `input.respond`，因此可选的 `update` 和 `goto` 参数将转发到与恢复值相同的 `Command`。
>
> **2026-06-18**
>
> ## v0.11.0rc3
>
> ### 新功能
>
> * 添加了 `coreApi.runQueueTraceLog` 配置标志（`LSD_RUN_QUEUE_TRACE_LOG` 环境变量，默认为 `false`）以启用详细的 Redis 运行队列跟踪日志。
>
> **2026-06-17**
>
> ## v0.11.0rc2
>
> ### 修复
>
> * 将 0.11.0rc1 中引入的 `starlette` 下限放回到 `>=0.38.6`，因此 `langgraph-api` 可以与固定旧 Starlette 版本的环境一起安装。构建仍然通过锁定文件将 Starlette 解析为 1.0.1。
>
> **2026-06-11**
>
> ## v0.11.0rc1
>
> ### 一般说明
>> * 包括依赖项和安全维护更新。
>
> ### 新功能
>
> * 添加了 DeltaChannel 感知修剪，仅保留状态重建所需的最小祖先检查点，取代了之前拒绝修剪具有活动 Delta 通道的线程的方法。支持 Postgres、SQLite、DeferredDelete 和内存运行时。
> * 为 MongoDB 检查点添加了 DeltaChannel 感知修剪，仅保留状态重建所需的最小祖先检查点和 delta 通道 blob。
> * 添加了选择加入 Prometheus 指标抓取支持。设置 `LSD_PROM_METRICS_ENABLED=true` 以在端口 `LSD_PROM_METRICS_PORT`（默认 9464）的专用 Prometheus 抓取端点上公开 OTel 指标（运行生命周期、延迟、流、工作量指标）。当两者都配置完毕后，Datadog OTLP 推送将继续与 Prometheus 一起工作。
> * 添加了针对一元 core-api RPC 和 Redis 流发布字节的选择加入 Go 核心速率限制，以及 Redis 支持的 GCRA 强制、影子/强制模式以及带有 YAML 覆盖的 `LS_RATE_LIMITS` 引导配置。
> * 允许传递自定义证书和密钥文件（`ssl_certfile`、`ssl_keyfile`）以通过 HTTPS 运行开发服务器。
>
> ### 修复
>> * 修复了协议 v2 在 JS 图上运行时默默失败的问题。由于严格的流模式验证，sidecar 以 400 拒绝了`streamEvents`，错误被吞没，并运行错误地报告成功，执行了 0 个节点。在 HTTP 边界处放宽了流模式验证，现在在非 2xx sidecar 响应上引发明显的错误，而不是掩盖故障。
> * 修复了针对 JS sidecar（远程）图的协议 v2 事件流，该事件流通过遗留重建路径被错误地提供。远程图现在使用 LangGraphJS 的本机 v3 流进行 v2 事件流运行，解决工具调用不渲染、无头中断从不执行或恢复以及恢复后最终消息上出现 `400: tool_use ids must be unique` 错误的问题。
> * 现在删除运行会跳过使用 DeltaChannel 的线程的检查点删除，并仅删除运行记录。存储增量写入的检查点稍后检查点所依赖的将被保留。使用线程修剪 API 回收增量通道线程上的检查点存储。
> * 修复了 Prometheus 指标导出并调整了 OpenTelemetry 导出器配置。

## v0.10

最新版本：`0.10.3`

### 变化

#### 新功能* 添加了按 ID 端点 (`GET /runs/crons/{cron_id}`) 进行的 cron 检索。
* 添加了 DeltaChannel 感知修剪，仅保留状态重建所需的最小祖先检查点，取代了之前拒绝使用活动 Delta 通道修剪线程的行为。支持 Postgres、SQLite、DeferredDelete 和内存运行时。

#### 修复

* 修复了事件流 v2 运行开始处理，以便遵守通过 `config.configurable.checkpoint_id` 提供的检查点重播目标。
* 修复了事件流 v2 `input.respond` 通过 HTTP `POST /commands` 返回 `no_such_interrupt` 的 postgres 后端合法中断。
* 修复了先前时间旅行运行中的线程 `checkpoint_map` 会持续存在并污染后续 `Command(resume=...)` 的错误，导致嵌套子图从一开始就错误地重放。
* 修复了协议 v2 在 JS 图上运行时默默失败的问题。由于严格的流模式验证，sidecar 以 400 拒绝了`streamEvents`，错误被吞没，并运行错误地报告成功，执行了 0 个节点。在 HTTP 边界处放宽了流模式验证，现在在非 2xx sidecar 响应上引发明显的错误，而不是掩盖故障。* 修复了针对 JS sidecar（远程）图的协议 v2 事件流，该事件流通过遗留重建路径错误地提供服务。远程图现在使用 LangGraphJS 的本机 v3 流进行 v2 事件流运行，解决工具调用不渲染、无头中断从不执行或恢复以及恢复后最终消息上出现 `400: tool_use ids must be unique` 错误的问题。
* 使队列运行查询向后兼容添加新字段的更高版本。

#### 安全

* **可能会破坏** 现在默认会拒绝环回 Webhook 目标，以修复身份验证绕过原语 ([GHSA-2c9q-c2q9-qgqv](https://github.com/langchain-ai/helm/security/advisories/GHSA-2c9q-c2q9-qgqv))。 `webhooks.url.disable_loopback` 策略现在默认为 `true`，阻止相对 URL Webhooks（通过进程内 ASGI 传输进行调度并绕过身份验证），以及 localhost / 127.x / ::1 / host.docker.internal 绝对 URL 和 DNS 解析到环回范围的任何主机名（减轻 DNS 重新绑定）。合法需要环回 Webhook 的部署（例如，具有本地主机 Webhook 接收器的 `langgraph dev`，或分派到安装在同一服务器上的自定义 FastAPI 路由的生产设置）可以通过在 `langgraph.json`（或等效的 `LANGGRAPH_WEBHOOKS` JSON env var）中设置 `webhooks.url.disable_loopback: false` 来选择重新加入。仅在以下情况下执行此操作您可以控制环回 Webhook 到达的路由，因为这些路由是在未经身份验证的情况下调度的。
* **可能会破坏** `POST /runs` 和 `POST /threads/{thread_id}/runs` 现在通过 `assistants.read` auth 事件（匹配 cron 创建和直接 GET）而不是之前使用的负载不完整的 `assistants.search` 事件 ([GHSA-jfj5-wrj9-63x4](https://github.com/langchain-ai/helm/security/advisories/GHSA-jfj5-wrj9-63x4)) 授权附加的助手。仅注册 `@auth.on.assistants.read`（且没有 `.search` 处理程序）的部署容易受到跨用户授权绕过的攻击；现在将在运行创建路径上调用它们现有的读取处理程序。作为深度防御的后续措施，客户端提供的 run/cron 元数据不再从 `Runs.put` 或 `Crons.put` 转发到 `assistants.read` auth 事件有效负载，并且 inmem/postgres 运行时现在在值形状上达成一致。使用自定义身份验证处理程序进行部署的重大更改：(1) 之前在运行创建期间调用的任何 `@auth.on.assistants.search` 处理程序不再被调用 — 确保您有一个等效的 `@auth.on.assistants.read` 处理程序返回相同的所有者样式过滤器； (2) 从 run/cron 创建调用的 `assistants.read` 事件上的 `value["metadata"]` 不再填充，因此检查或改变它的处理程序必须将该逻辑移至 `@auth.on.runs.create_run` 和 `@auth.on.crons.create` 并依赖于返回自己的过滤器船舶执法。
* 现在，部署会在服务器开始时看到一个结构化警告，列出每个未覆盖的调度路径以及要复制的默认拒绝片段。对于注册全局 `@auth.on` 处理程序或仅使用 `@auth.authenticate` 而不使用任何资源级处理程序的部署，该警告不会出现。

#### 一般说明

* v0.10.0rc1 包含安全性和正确性方面的重大更改。更多详情请参阅[Security section](#security)。
* v0.10.0是v0.10.0rc线的稳定升级。特别注意 0.10.0rc1 中潜在的破坏性安全更改。> [手风琴] v0.10 发布
>
> **2026-07-09**
>
> ## v0.10.3
>
> ### 修复
>
> * 使队列运行查询向后兼容添加新字段的更高版本。
>
> **2026-07-08**
>
> ## v0.10.2
>
> ### 修复
>
> * 包括依赖项和安全维护更新。
>
> **2026-07-06**
>
> ## v0.10.1
>
> ### 修复
>
> * 包括依赖项和安全维护更新。
>
> **2026-06-10**
>
> ## v0.10.0
>
> ### 一般说明
>
> * v0.10.0是v0.10.0rc线的稳定升级。特别注意 0.10.0rc1 中潜在的破坏性安全更改。
> * 包括依赖项和安全维护更新。
>
> ### 新功能
>
> * 添加了 DeltaChannel 感知修剪，仅保留状态重建所需的最小祖先检查点，取代了之前拒绝使用活动 Delta 通道修剪线程的行为。支持 Postgres、SQLite、DeferredDelete 和内存运行时。
>
> **2026-06-05**
>
> ## v0.10.0rc3
>
> ### 修复
>> * 修复了针对 JS sidecar（远程）图的协议 v2 事件流，该事件流通过遗留重建路径被错误地提供。远程图现在使用 LangGraphJS 的本机 v3 流进行 v2 事件流运行，解决工具调用不渲染、无头中断从不执行或恢复以及恢复后最终消息上出现 `400: tool_use ids must be unique` 错误的问题。
>
> **2026-06-02**
>
> ## v0.10.0rc2
>
> ### 修复
>
> * 修复了协议 v2 在 JS 图上运行时默默失败的问题。由于严格的流模式验证，sidecar 以 400 拒绝了`streamEvents`，错误被吞没，并运行错误地报告成功，执行了 0 个节点。在 HTTP 边界处放宽了流模式验证，现在在非 2xx sidecar 响应上引发明显的错误，而不是掩盖故障。
>
> **2026-06-01**
>
> ## v0.10.0rc1
>
> ### 一般说明
>
> * v0.10.0rc1 包含安全性和正确性方面的重大更改。更多详情请参阅[Security section](#security)。
> * 包括依赖项和安全维护更新。
>
> ### 新功能
>
> * 添加了按 ID 端点 (`GET /runs/crons/{cron_id}`) 进行的 cron 检索。
>
> ### 修复
>> * 修复了事件流 v2 运行开始处理，以便遵守通过 `config.configurable.checkpoint_id` 提供的检查点重播目标。
> * 修复了事件流 v2 `input.respond` 通过 HTTP `POST /commands` 返回 `no_such_interrupt` 的 postgres 后端合法中断。
> * 修复了先前时间旅行运行中的线程 `checkpoint_map` 会持续存在并污染后续 `Command(resume=...)` 的错误，导致嵌套子图从一开始就错误地重放。
>
> ### 安全
>
> * **可能会破坏** 现在默认情况下会拒绝环回 Webhook 目标，以修复身份验证绕过原语 ([GHSA-2c9q-c2q9-qgqv](https://github.com/langchain-ai/helm/security/advisories/GHSA-2c9q-c2q9-qgqv))。 `webhooks.url.disable_loopback` 策略现在默认为 `true`，阻止相对 URL Webhook（通过进程内 ASGI 传输进行调度并绕过身份验证），以及 localhost / 127.x / ::1 / host.docker.internal 绝对 URL 和 DNS 解析到环回范围的任何主机名（减轻 DNS 重新绑定）。合法需要环回 Webhook 的部署（例如，具有本地主机 Webhook 接收器的 `langgraph dev`，或分派到安装在同一服务器上的自定义 FastAPI 路由的生产设置）可以通过在 `langgraph.json` 中设置 `webhooks.url.disable_loopback: false`（或等效的 `LANGGRAPH_WEBHOOKS` JSON env var）来选择重新加入。仅当您控制路线时才执行此操作环回 Webhook 会到达，因为这些路由是在未经身份验证的情况下调度的。
> * **可能会破坏** `POST /runs` 和 `POST /threads/{thread_id}/runs` 现在通过`assistants.read` auth 事件（匹配 cron 创建和直接 GET）而不是之前使用的具有不完整负载的 `assistants.search` 事件 ([GHSA-jfj5-wrj9-63x4](https://github.com/langchain-ai/helm/security/advisories/GHSA-jfj5-wrj9-63x4)) 来授权附加的助手。仅注册 `@auth.on.assistants.read`（且没有 `.search` 处理程序）的部署容易受到跨用户授权绕过的影响；现在将在运行创建路径上调用它们现有的读取处理程序。作为深度防御的后续措施，客户端提供的 run/cron 元数据不再从 `Runs.put` 或 `Crons.put` 转发到 `assistants.read` auth 事件有效负载，并且 inmem/postgres 运行时现在在值形状上达成一致。使用自定义身份验证处理程序进行部署的重大更改：(1) 之前在运行创建期间调用的任何 `@auth.on.assistants.search` 处理程序不再在那里调用 - 确保您有一个等效的 `@auth.on.assistants.read` 处理程序返回相同的所有者样式过滤器； (2) 从 run/cron 创建调用的 `assistants.read` 事件上的 `value["metadata"]` 不再填充，因此检查或改变它的处理程序必须将该逻辑移至 `@auth.on.runs.create_run` 和 `@auth.on.crons.create` 并依赖于返回过滤器来执行所有权。> * 部署现在会在服务器开始时看到一个结构化警告，列出每个未覆盖的调度路径以及要复制的默认拒绝片段。对于注册全局 `@auth.on` 处理程序或仅使用 `@auth.authenticate` 而不使用任何资源级处理程序的部署，该警告不会出现。

## v0.9.0

### 一般说明

* v0.9.0是v0.9.0rc线的稳定升级。
* 包括依赖项和安全维护更新。

**2026-05-11**

## v0.9.0rc1

### 一般说明

* 在 /runs/crons/search 和 /runs/crons/count 中添加了 cron 元数据过滤，匹配助手/线程已有的元数据过滤行为。
* 添加了 Postgres 检查点池调整旋钮，适用于一次加载大量大型检查点的情况。现在可以设置 LANGGRAPH_CHECKPOINTER_POSTGRES_POOL_MIN_SIZE 和 LANGGRAPH_CHECKPOINTER_POSTGRES_POOL_TIMEOUT_SECONDS。
* 修复了当线程没有先前检查点时 mongo 检查点中的 update_state 崩溃的问题。
* 包括针对安全漏洞的依赖项更新。

### 新功能

#### 达美渠道支持现在支持增量通道，因此检查点可以存储增量状态更新，而不是重复存储完整通道有效负载，这有助于处理大型、重附加状态（例如消息历史记录）。

要使用，请在图形状态中使用 LangGraph 的 DeltaChannel 缩减器模式定义状态通道。
当安装的 langgraph >= 1.2 时启用此行为。
文件：[DeltaChannel reference](/oss/python/langgraph/pregel#deltachannel)

#### 事件流 API

正在引入事件流 API，并提供统一的事件流表面，旨在实现更丰富的实时运行事件和命令/事件工作流程。

功能标志 `FF_V2_EVENT_STREAMING` 可以设置为 true 以启用新的事件流 API。

新的端点包括：

* `POST /threads/{thread_id}/stream/events`
* `POST /threads/{thread_id}/commands`
* `WS /threads/{thread_id}/stream/events`

文件：

* [Agent Server API reference](/langsmith/server-api-ref)
* [LangGraph event streaming reference](/oss/python/langgraph/event-streaming)

**2026-05-05**

## v0.8.7

* 暂时恢复#3296 中的更改，以解决即将发布的 0.8.6 版本的问题。

**2026-05-04**

## v0.8.6* 将 DeltaChannel 集成到 Postgres 检查点中，以实现高效的快照和增量处理。
* 向 API 引入了新的 v2 流原语以增强数据处理。
* 为内存中操作启用动态端口发现。
* 将 A2A 工具结果消息与 `toolCallId` 相关元数据链接起来，以保持与发起工具调用的一致性。
* 修复了 JS studio 实验未更新实验屏幕的问题，确保正确运行路由至设置了 `reference_example_id` 的实验跟踪项目。

**2026-04-30**

## v0.8.5

* 解决了 Datadog 和 npm 报告的 langgraph JavaScript 依赖项中的安全漏洞。

**2026-04-29**

## v0.8.4

* 在访问日志中包含跟踪/跨度 ID，以改进 Datadog 和 OTel 中的跟踪关联性。

**2026-04-28**

## v0.8.3

* 在集群模式下添加了对基于 IAM 的 Google Cloud Memorystore 身份验证的支持，以实现安全访问。

**2026-04-27**

## v0.8.2

* 修复了`langgraph-api`队列入口点，通过确保运行状况/指标服务器与 IPv6 文字正确绑定，在仅 IPv6 集群上正确启动。

**2026-04-23**

## v0.8.1* 通过在不需要完整线程主体时跳过线程状态和运行端点中的大 `values` 列来提高性能。
* 限制检查点摄取批量大小和延迟窗口，以最大限度地减少长时间运行的事务和行锁争用，并使用用于批量大小和延迟控制的新配置标志。

**2026-04-16**

## v0.8.0

此次要版本将运行队列轮询从 Postgres 移至 Redis，从而节省了数据库负载并提高了性能。

在底层，代理服务器使用持久运行队列来管理运行执行。工作人员轮询队列中是否有新的运行并执行它们。以前，队列轮询逻辑通过 Postgres。这可能会导致查询长时间运行，尤其是在高负载下。通过此更新，队列轮询逻辑现在通过 Redis，然后从 Postgres 获取运行详细信息。这使得队列轮询的热路径速度大大加快，并减少了数据库的负载。

这不需要更改代码即可升级，但有几点需要注意：* 升级后立即部署时，队列会转移。可能存在一个短暂的窗口，其中线程按非时间顺序进行调度。每个线程内的运行执行顺序仍然得到保证。
* **仅限自托管：** Redis 流量可能会略有增加。在内部测试中，增长幅度不大。
* **仅限自托管：** 此版本将最低 Redis 版本提高到 6.2。 Redis 支持的运行队列使用 `ZADD ... LT` 标志来排队运行，该标志是在 Redis 6.2 中添加的。在 Redis 5.0 到 6.1 上，运行 enqueue 失败，并显示通用 `ERR syntax error`，这并不表示版本不匹配，因此在部署此版本之前，请将 Redis 升级到 6.2 或更高版本。 Valkey 8 包含该标志。参见[self-hosted dependency versions](/langsmith/self-host-dependency-versions)。

**2026-04-15**

## v0.7.103

* 解决了 checkpoint_delete_queue 的迁移版本冲突，确保正确执行并为将来的迁移添加了重复版本检测。

**2026-04-14**

## v0.7.102* 通过合并多个中断块并确保一致的中断返回行为，改进了并行中断的处理。
* 更新了 Vite 依赖项以修补安全漏洞 CVE-2026-39363 和 CVE-2026-39364。
* 由于 `1.9.10` 清单中缺少 `arm64` 支持，因此将 Datadog 映像版本固定到 `1.9.9`。

**2026-04-14**

## v0.7.101

* 将 Go stdlib 升级到 1.25.9，以解决高严重性漏洞 CVE-2026-32280 和 CVE-2026-32282。
* 改进了 DD 和 OTEL 跟踪器中的错误传播，以处理 UserInterrupt 异常，而不会导致生成器错误。

**2026-04-10**

## v0.7.100

* 实现了后台删除检查点，提高线程删除和剪枝性能，减少I/O压力，提高效率。
* 将 `@hono/node-server` 从 1.19.12 更新到 1.19.13，以修复服务静态中间件的安全问题。
* 将hono版本从4.12.9更新到4.12.12，包括中间件和实用程序的关键安全补丁。
* 将hono库升级到4.12.12版本，解决了多个安全漏洞。
* 对构建依赖项实施严格的版本锁定，以确保跨构建的一致性。

**2026-04-09**

## v0.7.99* 更新了 OpenAPI 配置，以防止在使用带有路径前缀的 Istio 时，`/docs`“尝试一下”请求中出现 405 错误。
* 在`queue_with_signal`中将`signal.raise_signal(SIGINT)`替换为`sys.exit`，以提高关闭可靠性并处理卡住的线程。
* 为执行程序客户端添加了选择加入 TLS 配置，为现有非环回部署保留向后兼容的明文行为。
* 调整了 Datadog API 密钥配置的优先顺序，以确保正确的密钥使用。

**2026-04-06**

## v0.7.98

* 修复了`langgraph dev`中的导入问题，以确保开发服务器在没有环境变量的情况下工作，并添加了回归测试。

**2026-04-06**

## v0.7.97

* 改进了 JS 图的错误传播，确保来自 `/assistants/<ID>/schemas` 端点的错误消息更清晰。
* 确保当`LANGGRAPH_SERVER_HOST`等环境变量设置为IPv6地址时稳定启动。
* 通过使用`->>`作为`EqAuthFilter`中的字符串值过滤器来增强查询性能，从而支持使用B树索引。

**2026-04-03**

## v0.7.96

* 通过禁用嵌套循环并在指定时遵循较低的 `statement_timeout` 设置来增强数据库性能。

**2026-04-03**

## v0.7.95* 通过确保在模块加载时导入 `ddtrace` 解决了 `BlockingError`，防止初始化期间发生异步上下文冲突。
* 将 `ddtrace` 上下文传播给工作人员，确保 `langgraph.graph_load` 具有父跨度，而不是作为根发出。
* 在`PATCH /threads/{id}`上添加了对`Prefer: return=minimal`的支持，通过返回没有正文的204状态来提高效率。
* 增强了`run_server`，具有动态端口发现功能，可在使用默认端口 (`2024`) 时自动选择可用端口。

**2026-03-31**

## v0.7.94

* 解决了 JavaScript 安装在重试超时后错误地成功的问题，确保正确的故障处理。
* 在图工厂负载周围添加了 `langgraph.graph_load` ddtrace 跨度，以提高 APM 可见性。

**2026-03-31**

## v0.7.93

* 在`core-api`模式下启用环境变量的`FF_OPTIMIZED_STREAMING`标志支持。

**2026-03-31**

## v0.7.92

* 修复了运行完成后重新创建 `thread_ttl` 条目，`keep_latest` 线程可以无限期累积检查点的问题。
* 通过缓存`importlib.metadata.packages_distributions()`提高导入性能，显着减少将`ddtrace`与Google API包一起使用时的启动时间。

**2026-03-29**

## v0.7.91* 将加密依赖项从 46.0.5 升级到 46.0.6，以解决与对等名称验证中的名称限制相关的安全问题。
* 引入了使用带有新协议版本 (v2) 的 Redis Streams 的优化流实现，以实现更好的性能和可恢复性，具有有效负载压缩和对 Redis 集群只读副本的支持。

**2026-03-27**

## v0.7.90

* 改进了 DR 流程中的错误处理，并为测试设置了 30 秒的默认超时，以确保及时进行 CI 故障跟踪。
* 将 picomatch 从 4.0.3 升级到 4.0.4，以解决严重的安全漏洞。

**2026-03-25**

## v0.7.89

* 增强了队列服务器指标并建立了对 OpenTelemetry SDK 的要求。
* 为`COUNTER_RUN_FAILED_AFTER_RETRY`指标添加缺失标签，以提高监控准确性。

**2026-03-24**

## v0.7.87

* 对由于 Redis 相关的流错误而导致的运行失败实施重试，并提供警告日志以提高可见性。

**2026-03-23**

## v0.7.86

* 在所有镜像中设置默认值`DD_TRACE_ENABLED=false`，以减少非 Datadog 部署的 Orchestrion 日志噪音。

**2026-03-23**

## v0.7.84* 将嘈杂的警告级别日志降级为信息级别，以减少日志混乱，重点关注信息状态消息，例如许可证精简模式和禁用跟踪。
* 通过 Orchestrion DD APM 跟踪增强了 Go `core-api-grpc`，以实现自动检测和改进的跟踪上下文传播。

**2026-03-19**

## v0.7.82

* 通过保留 `kind` 鉴别符并在所有客户端方法名称格式的响应中使用小写状态/角色，确保 A2A 协议合规性。

**2026-03-18**

## v0.7.79

* 推出`swr`功能测试版，以改进数据获取功能。
* 将所有 Dockerfile 和 `go.mod` 的 Go 运行时升级到版本 1.25.8，以解决多个 CVE。

**2026-03-17**

## v0.7.77* 引入 `HTTP_MAX_REQUEST_BODY_BYTES` 配置，将 HTTP 请求正文大小限制为 300MB，对于超大请求返回 413 错误，以防止内存耗尽。
* 添加了对通过 JS 图工厂中的配置访问存储和检查指针的支持，以促进深度代理初始化。
* 将 `pyasn1` 依赖项从版本 0.6.2 更新到 0.6.3，以增强安全性并修复解析问题。
* 添加了记录首字节时间 (TTFB) 和流端点响应大小的检测，改进了访问日志详细信息。

**2026-03-17**

## v0.7.76

* 放宽`starlette-sse`版本限制以提高依赖兼容性。

**2026-03-17**

## v0.7.75

* 正确关闭`Runs.Enter`中的流以防止缓冲区问题，并添加了窗口大小的可配置环境变量。

**2026-03-16**

## v0.7.74

* 清理了队列关闭操作期间的一些错误日志。

**2026-03-16**

## v0.7.73

* 通过避免不必要的大型 JSONB 值的解构，使用 `extract` 改进了线程搜索性能。

**2026-03-13**

## v0.7.72

* 将undici 包从版本7.22.0 更新到7.24.0 以解决多个安全漏洞。

**2026-03-13**

## v0.7.71* 通过从线程状态检查点和运行创建方法中删除未使用的参数来清理 API。
* 修复了`POST /threads/prune`和`strategy=delete`，以确保线程记录被完全删除，而不仅仅是检查点数据。
* 向响应对象添加了 A2A 1.0 `kind` 鉴别器，删除了 `{"task": ...}` 包装器，并修复了 Anthropic 流元数据问题。
* 增加了对Redis队列自定义加密的支持，增强数据安全性。

**2026-03-11**

## v0.7.69

* 为 crons 添加了可选的 `timezone` 字段，允许在用户指定的时区进行 `next_run_date` 计算，默认为 UTC。
* 更正了身份验证异常中 401 状态代码的处理，以防止错误地默认为 403。

**2026-03-10**

## v0.7.68* 修复了非 DR 检查点 AES JSON 的问题，以改进功能并扩展测试覆盖范围。
* 修复了 A2A 流，以根据规范将中断工件作为单独的 `artifact-update` 事件正确发出。
* 通过仅提取经过验证的安全成员来确保安全的 tarfile 提取，以防止任意文件写入漏洞。
* 通过要求身份验证中间件中的`noauth`路径精确匹配来增强安全性。
* 修复了多任务策略回滚期间被写入线程状态的过时检查点值。

**2026-03-06**

## v0.7.66

* 当`LANGGRAPH_CHECKPOINTER`未设置时，为默认检查点配置添加了`LS_CHECKPOINTER_BACKEND`的回退。

**2026-03-05**

## v0.7.65

* 修复了`messages-tuple`流模式下`tool_call_chunks`包含`args_json`而不是`args`的错误，阻止消息重建并导致错误。

**2026-03-05**

## v0.7.64

* 允许通过 `LS_MONGODB_URI` 或 `MONGODB_URI` 环境变量设置 MongoDB 检查点 URI，并具有优先级规则。

**2026-03-04**

## v0.7.63

* 修复了一个错误，该错误可能会因无效运行而耗尽工作人员而导致队列实例死锁。

**2026-03-02**

## v0.7.61* 修复了竞争条件，以确保运行状况和指标服务器正常关闭。

**2026-02-27**

## v0.7.59

* 更新了 Redis 队列，将 zset 与线程结合使用，CPU 使用率降低了 25%，并通过消除不必要的锁定和优化索引来提高性能。

**2026-02-26**

## v0.7.58

* 将 `storage_postgres/uv.lock` 中的 `langgraph-checkpoint` 升级到 4.0.0 以解决 CVE-2026-27794，并对依赖项固定问题进行了调整。

**2026-02-26**

## v0.7.57

* 修复了阻止所有用户创建与系统图关联的 cron 的回归。

**2026-02-25**

## v0.7.56

* 添加了对商店 HTTP API 端点中的 `ttl`、`index` 和 `refresh_ttl` 参数的支持，以与 SDK 和进程内商店接口保持一致。
* 在`GET /threads/{thread_id}`端点中添加了对`?include=ttl`查询参数的支持，以返回TTL信息。
* 更新了指标报告以准确说明 PostgreSQL 和 Redis 连接，确保 GRPC 和 Python 指标之间的统计数据一致。

**2026-02-25**

## v0.7.55* 修复了导致新 cron 调度程序后端重复运行调度的错误。
* 重构了 `GET /docs` 端点以从静态 OpenAPI 规范中读取，以提高与自定义入口配置的兼容性。

**2026-02-24**

## v0.7.54

* 解决了由于硬编码值而导致 gRPC 服务的自定义加密上下文无法正确加载的问题。

**2026-02-24**

## v0.7.52

* 当提供 `feedback_keys` 时，在 `__feedback__` 键下向 `/wait` 和 `/join` 端点响应添加了反馈 URL。
* 添加了对分布式运行时的 Feedback_keys 支持，包括使用 langsmith-go SDK 生成预签名的反馈令牌。
* 将 Werkzeug 从版本 3.1.5 升级到 3.1.6，以解决多段路径中特殊设备名称的 Windows 安全问题。
* 将 Go 运行时升级到 1.25.7，以解决漏洞扫描中发现的关键和高严重性 CVE。

**2026-02-22**

## v0.7.51* 改进了上游中断期间许可证检查的恢复能力，包括缓存回退、24 小时宽限期以及 Redis 条目的自动清理。
* 当 `LANGSERVE_GRAPHS` 配置更改时，确保助手描述和名称在启动时同步。
* 通过引入两级协议层次结构和修复能力检测来增强 Checkpointer API，以直接支持扩展方法。

**2026-02-20**

## v0.7.49

* 请求有效负载中保留的元数据键现在会被静默剥离，而不会导致 422 错误，从而增强了用户体验。
* 修复了存储默认 TTL 不适用于没有显式 TTL 参数写入的项目的问题。

**2026-02-19**

## v0.7.46

* webhooks 中的结构化错误负载现在包括 `error` 和 `message` 字段，取代了之前的平面字符串格式，这可能会影响系统解析 `error` 字段。
* 通过名称空间重写扩展了商店身份验证测试，以增强名称空间处理和跨用户隔离。

**2026-02-19**

## v0.7.45

* 在所有处理路径中用 U+FFFD 替换空字节以防止按键冲突。

**2026-02-19**

## v0.7.44* 增加数据库URI解析器的灵活性
* 对某些有效负载添加额外的验证

**2026-02-18**

## v0.7.40

* 通过确保在未提供时将`metadata`和`config`填充为空对象`{}`而不是`null`，修复了助理创建中的回归。

**2026-02-17**

## v0.7.39

* 确保在分布式运行时操作中正确传递身份验证配置，以改进执行器功能。
* 为使用基于 RHEL 的容器的企业客户添加了对基于 Red Hat UBI-9 的 Docker 映像的支持。
* 为分布式运行时添加了优雅的关闭切换，允许运行中的运行转移到下一个 Pod，而无需使用重试尝试。

**2026-02-17**

## v0.7.38

* 向线程添加了 `state_updated_at` 字段，用于跟踪有意义的状态更改，允许根据这些更改进行过滤和排序。
* 添加了对核心系统内调度 cron 的支持。
* 使用 x-forwarded-proto 标头确保代理卡中`https` 协议的准确显示，以实现正确的 A2A 客户端功能。

**2026-02-15**

## v0.7.37* 在 BYOC 检查点适配器中添加了 `acopy_thread`、`aprune` 和 `adelete_for_runs` 的通用回退，简化了自定义检查点的实现。

**2026-02-13**

## v0.7.36

* 将 A2A 协议支持更新为 v1.0 RC，重命名为 JSON-RPC 方法，添加了 ListTasks 处理程序，并增强了角色、状态和部件格式，以改进集成和合规性。
* 改进了`Crons.search()`和`Crons.count()`的身份验证过滤，以防止未经授权的线程信息访问。
* 修复了 BYOC 检查指针中用于复制、回滚和命名空间过滤操作的缺陷，确保跨不同存储后端的正确处理。

**2026-02-13**

## v0.7.35

* 向 MCP `tools/call` 和 A2A `message/send` 和 `message/stream` 端点添加了可选的 `context` 参数，使中间件能够从标头注入运行时上下文。

**2026-02-13**

## v0.7.33* 通过删除自定义检查点测试跳过、改进类型化序列化以及添加缺失的 Redis 方法来增强 Redis 固定装置。
* 通过清理单引号 HTML onload 属性中的消息名称，解决了 handle_ui 端点中存储的 XSS 漏洞。
* 修复了`put_item`中的授权绕过问题，以确保身份验证处理程序正确重写命名空间。
* 在运行创建期间强制执行助理所有权检查，防止在无主助理上执行，同时确保所有经过身份验证的用户仍然可以访问系统助理。
* 使用 LANGGRAPH_AES_KEY 时，对检查点 blob 实施 AES 加密并写入 Go 检查点。
* 使用所有必要的方法和转换帮助程序实现了初始检查点 gRPC 服务程序。

**2026-02-11**

## v0.7.32* 清理流和 A2A 响应中的错误消息，以保护数据库连接字符串和内部主机名等敏感信息。
* 修复了`join_run_stream`中的错误，以正确处理多个`stream_mode`参数，确保正确解析字符串化的JSON列表。
* 添加了 Node.js 24 镜像的构建、测试和发布流程，支持最新的 LTS 版本。
* 增强的自定义检查点适配器具有新功能和改进的元数据丰富，以实现一致的 API 响应。
* 对执行器 Docker 镜像中的 langgraph 库添加了更严格的版本限制，以防止意外升级。
* 通过清理 SSE 事件和 id 字段以防止 CR/LF 注入来增强安全性。
* 修复了导致 cron 创建的运行使用默认加密上下文而不是正确传播指定加密上下文的问题。

**2026-02-11**

## v0.7.31

* 修正元数据读取功能，确保数据处理准确。

**2026-02-10**

## v0.7.30

* 传播 cron 元数据以获得更全面的调度信息。
* 合并 `PATCH` 请求上的 cron 元数据，通过保留现有数据与其他端点保持一致。

**2026-02-10**

## v0.7.29* 改进了 cron 创建的身份验证语义，以防止权限升级并确保 cron、线程和助手的独立过滤。
* 验证 tar 文件条目，以防止 cloudflared 下载过程中的目录遍历漏洞。
* 在`SearchThreadsRequest`中添加了ID过滤器以简化线程端点操作。
* 更新了后备机制以使用 Python Postgres 连接来获取线程状态，修复了工作完成检查点的问题。
* 引入了带有功能标记的 Redis 队列实现的初始版本，并正在进行更新。

**2026-02-07**

## v0.7.28

* MCP 和 gRPC 的内部维护和稳定性改进。

**2026-02-07**

## v0.7.27

* 通过删除常见消息类型以实现更清晰的工具定义，改进了 MCP 工具输入模式。
* 添加了 MCP 工具的名称清理，以确保工具名称有效。

**2026-02-07**

## v0.7.26

* 添加了入口时系统密钥的验证。

**2026-02-06**

## v0.7.25

* 将 Python 队列工作器切换为使用核心 go `Runs.next()`。
* 修复长查询监控中的监控问题

**2026-02-06**

## v0.7.24* 优化 Postgres 连接处理，以防止在高负载下达到连接限制，并删除不必要的错误日志。
* 切换到新的后端，使用 gRPC 进行运行管理和流式传输。

**2026-02-05**

## v0.7.23

* 更正了`RunCommand`中`input`字段的解组过程，以确保准确的数据映射并启用之前的门控JS测试。
* 通过在执行开始之前完全订阅来确保运行流的竞争条件处理，并增加了对 `FF_LOG_DROPPED_EVENTS` 环境变量的支持。

**2026-02-04**

## v0.7.22

* 确保 `get_store()` 在自定义路由中工作，支持从用户定义的 Starlette 端点进行存储访问。

**2026-02-05**

## v0.7.21

* 支持补丁/crons/

**2026-02-04**

## v0.7.19

* 核心 API 的自定义加密改进。

**2026-02-04**

## v0.7.18

* 更新核心 API 使用的线程流。

**2026-02-03**

## v0.7.17

* OTEL 仪表现在需要通过 `LS_APM_OTEL_ENABLED=true` 明确选择加入，以改进控制。

**2026-02-03**

## v0.7.16

* 将线程流切换到新的 gRPC 后端以提高性能。
* 在 DR 中引入了副本跟踪，以增强 Studio 中的评估功能。

**2026-02-03**## v0.7.15

* 添加了对使用新的 `is_enabled` 字段暂停 cron 的支持，仅允许执行已启用的 cron 。
* 引入了对 JSON 加密和解密操作的 gRPC 服务器支持。

**2026-02-02**

## v0.7.14

* 确保选定的系统字段排除在自定义加密之外，以防止对非敏感数据进行不必要的加密。
* 引入了带有单元测试的自定义检查点适配器来验证实现检查。

**2026-01-29**

## v0.7.13

* 修复了设置挂载前缀时无法通过请求正确保留应用程序状态的错误。

**2026-01-28**

## v0.7.11

* 添加了配置来控制哪些负载字段可以暴露给 webhook。
* 将`/api/langgraph_api/js`组中的所有依赖项（包括`@langchain/core`、`hono`、`@types/react`和`prettier`）更新为最新版本，以提高性能和安全性。
* 将`hono`从4.11.4版本升级到4.11.7，以解决中间件中的多个安全漏洞。

**2026-01-27**

## v0.7.10* 将 gRPC 服务器启动超时增加到 1 分钟，以防止与核心服务器偶尔连接超时。
* 将 @langchain/langgraph 从版本 1.1.0 更新到 1.1.2，引入了对 StateGraph 的混合模式支持以及对 GraphNode 和 ConditionalEdgeRouter 实用程序的类型包模式。

**2026-01-23**

## v0.7.9

* A2A `messageId` 现在映射到 LangChain 消息 ID，以便跨协议进行正确的消息跟踪。

**2026-01-22**

## v0.7.7

* 确保在 gRPC 序列化期间保留检查点元数据中的自定义可配置字段。

**2026-01-21**

## v0.7.5

* 在设置线程状态时对值、中断和错误强制执行自定义加密，解决了以前的不一致问题。
* 在`message/stream`和`message/send`路由中为`parts`、`role`和`messageId`字段添加了A2A验证检查。
* 添加了原生 A2A 中断支持：当图形中断时，现在会返回`input-required` 状态。在 `message/stream` 和 `message/send` 请求中使用新的 `command` 参数，以使用 `Command` 负载恢复。
* 将 `.well-known/agent-card.json` 安装在 `/a2a/{assistant_id}/` 下，用于 A2A 代理发现。
* 在`tasks/cancel`中添加了用于任务存在检查的正确A2A错误代码。

**2026-01-21**

## v0.7.4* 修复了Redis URL解析`ssl_cert_reqs`字段的错误，确保与redis-go的兼容性。
* 添加了用于流式运行的 gRPC 客户端，由 `FF_USE_CORE_API` 功能标志控制。

**2026-01-20**

## v0.7.2

* 将 `@langchain/langgraph` 更新至版本 1.1.0，引入了图形节点的类型实用程序和条件边，以增强 TypeScript 人体工程学。

**2026-01-17**

## v0.7.0

* 默认情况下切换为使用 Go 助手实现以提高性能。
* 添加了 `LANGGRAPH_AES_JSON_KEYS` 配置，以使用密钥名称白名单对指定 JSON 字段启用 AES 加密。

**2026-01-16**

## v0.6.39

* 在 Python `core-api` 中添加了对 `Threads.State()` 的 gRPC 客户端支持，改进了线程 ID 和运行计数操作。

**2026-01-15**

## v0.6.36

* 验证了auth过滤器中`$and`和`$or`的长度，并优化了不必要的根级过滤器。

**2026-01-12**

## v0.6.35

* 统一错误格式，删除 `code` 字段，并将所有错误标准化为返回带有 `detail` 字段的 JSON。

**2026-01-12**

## v0.6.34

* 针对功能标记的内部环境的小修复（未发布）。

**2026-01-12**

## v0.6.33

* 针对功能标记的内部环境的小修复（未发布）。**2026-01-11**

## v0.6.32

* 针对功能标记的内部环境的小修复（未发布）。

**2026-01-11**

## v0.6.31

* 正确遵守disable_a2a 设置以确保准确的配置处理。

**2026-01-09**

## v0.6.29

* 修复小错误。

**2026-01-09**

## v0.6.28

* 添加了对 `ParentCommand` 的支持，以正确地将控制传播到父图，从而增强命令处理和导航。
* 添加了Python gRPC客户端来管理运行操作，增强Go和Python实现之间的一致性。

**2026-01-08**

## v0.6.27

* 修复了处理空线程元数据时的回归问题。

**2026-01-08**

## v0.6.26

* 修复了持久性 gRPC 服务器的端口配置问题。

**2026-01-08**

## v0.6.25

* 在执行器层运行 core-api gRPC 服务器以支持图中的环回 API 调用，并删除了用于禁用服务器的不必要的配置。

**2026-01-07**

## v0.6.24

* 修复了执行器层中活性探针的行为，解决了 0.6.23 版本中的问题。

**2026-01-07**

## v0.6.23* 将 gRPC 服务器运行状况检查与活性探针中的`/ok`端点集成，以确保正确的启动协调。
* 恢复了之前禁用检查点的更改，并添加了仅在测试期间启用 RemoteCheckpointer 的条件。
* 抑制检查点元数据中的 `langgraph_auth_*` 和 `langgraph_request_id` 字段，以防止包含临时用户数据。

**2026-01-06**

## v0.6.22

* 解决了使用仅 blob 自定义加密时由于缺少加密上下文而导致的错误，确保正常运行而不会出现错误。

**2026-01-06**

## v0.6.21

* 引入了用于运行操作的 Python gRPC 客户端，包括 `Search`、`Get`、`Delete`、`Cancel`、`Stats` 和 `Sweep`，并更新了 API 实现和用于枚举映射的新单元测试套件。

**2026-01-06**

## v0.6.19

* 在引擎服务器中复制了`get_state`和`update_state`的OSS实现，并重新启用了`test_weather_subgraph`。

**2026-01-05**

## v0.6.18* 添加了对自托管企业用户实施特定许可证声明的功能，从而可以远程禁用 Agent Builder 产品。
* 添加了新的 Prune 端点以实现更好的资源管理。
* 将 Pregel 中的图形配置与调用配置合并，优先调用设置。
* 向 GET /threads/ 端点引入了 `include=ttl` 查询参数，用于可选的 TTL 信息检索，而不影响标准读取性能。
* 引入了 `keep_latest` TTL 策略来保留最新状态，同时通过核心 API 修剪旧检查点。

**2025-12-31**

## v0.6.17

* 确保删除代理时停止正在进行的运行，以防止进程延迟。

**2025-12-30**

## v0.6.16

* 简化和整合了 Go 持久层中的运行操作，提高了包之间的效率和一致性。

**2025-12-26**

## v0.6.15

* 通过在解析文档字符串时添加错误处理，改进了将自定义路由文档字符串转换为 OpenAPI 架构内容的实用程序，适用于使用自定义 Starlette 应用程序的用户。

**2025-12-23**

## v0.6.12* 改进了resolve_embeddings，使其更加健壮，允许多次调用而不会出现错误。
* 将`@langchain/langgraph`从版本1.0.4更新到1.0.7，添加了对远程图上的resumableStreams的支持并取消了toolsCondition。
* 实现`RemoteCheckpointer`以启用子图检查点，增强任务执行的可靠性。

**2025-12-20**

## v0.6.11

* 可配置最大重试次数以增强自定义功能。

**2025-12-20**

## v0.6.10

* 确保运行取消仅处理“消息”类型的 Redis 事件，提高了 pubsub 客户端的可靠性。
* 为 Store API `value` 字段添加了自定义加密，允许用户选择要加密的密钥以增强安全性。
* 通过更新 TeeStream 以单独处理事件类型，启用子图自定义事件的流式传输。

**2025-12-18**

## v0.6.9

* 为自定义加密强制执行稳定的 JSON 密钥，删除了特定于模型类型的自定义 JSON 函数，并改进了双重加密场景的错误处理。

**2025-12-18**

## v0.6.8

* 添加分析功能以增强性能分析和监控。

**2025-12-18**

## v0.6.7

* 记录服务器启动时间以改进监控和诊断。**2025-12-17**

## v0.6.5

* 添加了在导入期间触发的警告日志，以提高可见性。

**2025-12-16**

## v0.6.4

* 通过并行化元数据和配置流程来增强自定义加密，添加对 thread.config 和一些检查点的加密，改进测试和架构一致性。
* 确保 Go 服务器在队列入口点中以 `core-api` 启动，以实现一致的运行时行为。

**2025-12-15**

## v0.6.2

* 解决了指定 `mount_prefix` 时导致重复调用中间件的问题。

**2025-12-15**

## v0.6.0

此次要版本更新了流 API `/join-stream` 和 `/stream` 相对于 `last-event-id` 参数的行为，以与 SSE 规范保持一致。以前，传递last-event-id 会返回该消息以及任何后续消息。今后，这些 API 将仅返回提供的 last-event-id 之后的新消息。例如，对于以下流，之前传递 Last-event-id `2` 将返回 id `2` 和 `3` 的消息，但现在仅返回 id `3` 的消息：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
    "id": 1,
    "event": "message",
    "data": {
        "content": "Excluded"
    }
},
{
    "id": 2,
    "event": "message",
    "data": {
        "content": "Passed last-event-id"
    }
},
{
    "id": 3,
    "event": "message",
    "data": {
        "content": "Included"
    }
}
```

此更新还包括一些修复，包括暴露运行流中意外内部事件的错误。**2025-12-12**

## v0.5.42

* 修改了 Go 服务器，使其仅依靠 CLI `-service` 标志来确定服务模式，忽略全局设置的 `FF_USE_CORE_API` 以获得更好的部署特异性。

**2025-12-11**

## v0.5.41

通过确保 ENTERPRISE_SAAS 全局标志的正确初始化，修复了混合模式下 cron 作业的问题。

**2025-12-10**

## v0.5.39

* 完成了运行和 cron 的自定义加密的实施，并简化了加密流程。
* 引入了对 `values` 和 `updates` 流模式下的流子图事件的支持。

**2025-12-10**

## v0.5.38

* 为线程实现了完整的自定义加密，确保所有线程数据得到正确的保护和加密。
* 确保 Redis 尝试标记始终过期，以防止数据过时。
* 添加了核心身份验证以及对 OR/AND 过滤器的支持，增强了安全性和灵活性。

**2025-12-09**

## v0.5.37

向助手计数 API 添加了 `name` 参数，以提高搜索灵活性。

**2025-12-09**

## v0.5.36* 引入了可配置的 Webhook 支持，允许用户自定义提交的 Webhook 和标头。
* 在根添加了`/ok`端点，以便更轻松地进行健康检查和简化配置。

**2025-12-08**

## v0.5.34

推出自定义加密中间件，允许用户定义自己的加密方法以增强数据保护。

**2025-12-08**

## v0.5.33

将 Uvicorn 的保持活动超时设置为 75 秒，以防止偶尔出现 502 错误并改进连接处理。

**2025-12-06**

## v0.5.32

引入了 OpenTelemetry 遥测代理，支持 New Relic 集成。

**2025-12-05**

## v0.5.31

添加了 Py-Spy 分析以改进对部署性能的分析，但对覆盖范围有一些限制。

**2025-12-05**

## v0.5.30

* 始终配置环回传输客户端以增强可靠性。
* 确保为 JS 中的远程非流方法传递身份验证标头。

**2025-12-04**

## v0.5.28* 引入了更快的、基于 Rust 的 uuid7 实现来提高性能，现在用于 langsmith 和 langchain-core。
* 在 PostgreSQL 身份验证过滤器中添加了对 `$or` 和 `$and` 的支持，以在身份验证检查中启用复杂逻辑。
* 限制 psycopg 和 psycopg-pool 版本以防止启动时无限等待。

**2025-11-26**

## v0.5.27

* 确保带有过滤器的`runs.list`仅返回运行字段，防止包含错误的状态数据。
* (JS) `uuid`从版本10.0.0更新至13.0.0。和 `exit-hook` 从版本 4.0.0 到 5.0.1。

**2025-11-24**

## v0.5.26

解决了在 JavaScript 环境中不使用 AsyncBatchedStore 时使用 `store.put` 的问题。

**2025-11-22**

## v0.5.25

* 引入了使用新端点通过 `name` 搜索助手的功能。
* 将 store_get 返回类型转换为 JavaScript 中的元组，以确保类型一致性。

**2025-11-21**

## v0.5.24

* 添加了 Datadog 的执行程序指标并增强了核心流 API 指标，以实现更好的性能跟踪。
* 禁用 Redis Go 维护通知，以防止在低于 8 的 Redis 版本中出现不支持的命令启动错误。

**2025-11-20**

## v0.5.20解决了处理大消息时执行程序服务中发生的错误。

**2025-11-19**

## v0.5.19

内置langchain-core升级至1.0.7版本，修复提示格式化漏洞。

**2025-11-19**

## v0.5.18

引入了带有 `on_run_completed: {keep,delete}` 的持久 cron 线程，以增强 cron 管理和检索选项。

**2025-11-19**

## v0.5.17

增强的任务处理支持多个中断，与开源功能保持一致。

**2025-11-18**

## v0.5.15

为 `Resume` 和 `Goto` 命令添加了自定义 JSON 解组，以修复地图样式空恢复解释问题。

**2025-11-14**

## v0.5.14

确保 `pg make start` 命令在启用 core-api 的情况下正常运行。

**2025-11-13**

## v0.5.13

支持`include`和`exclude`（`includes`和`excludes`的复数形式键），因为文档错误地声明了对此的支持。现在服务器接受其中之一。

**2025-11-10**

## v0.5.11* 确保在流式传输线程时一致地应用身份验证处理程序，与最新的安全实践保持一致。
* 将 `undici` 依赖性从版本 6.21.3 提升到 7.16.0，引入了各种性能改进和错误修复。
* 将`p-queue`从版本8.0.1更新到9.0.0，引入新功能和重大更改，包括删除`throwOnTimeout`选项。

**2025-11-10**

## v0.5.10

在队列 /ok 处理程序中实现了健康检查调用，以提高 Kubernetes 活性和就绪探针兼容性。

**2025-11-09**

## v0.5.9

* 解决了在 SIGINT 中断期间导致 `elapsed` 变量出现“未绑定本地错误”的问题。
* 将“中断”状态映射到 A2A 的“需要输入”状态，以便更好地调整任务状态。

**2025-11-07**

## v0.5.8

* 确保在启动 langgraph-ui 时将环境变量作为字典传递，以与 `uvloop` 兼容。
* 参考PostgreSQL，实现了Go中运行的CRUD操作，简化了JSON合并并提高了事务可读性。

**2025-11-07**

## v0.5.7将不重试 Redis 客户端替换为重试客户端，以更有效地处理连接错误并降低相应的日志记录严重性。

**2025-11-06**

## v0.5.6

* 添加了待处理时间指标，以更好地了解任务等待时间。
* 将`pb.Value`替换为`ChannelValue`以简化代码结构。

**2025-11-05**

## v0.5.5

使 Redis `health_check_interval` 更加频繁和可配置，以便更好地处理空闲连接。

**2025-11-05**

## v0.5.4

使用 `OPT_REPLACE_SURROGATES` 实现了 `ormsgpack` 并进行了更新，以与影响自定义身份验证依赖项的最新 FastAPI 版本兼容。

**2025-11-03**

## v0.5.2

在启动期间添加了 PostgreSQL 连接的重试逻辑，以增强部署可靠性，并改进了错误日志记录以方便调试。

**2025-11-03**

## v0.5.1

* 解决了LangChain.js 的 createAgent 功能持久性无法正常运行的问题。
* 通过改进数据库连接池和 gRPC 客户端重用来优化助手 CRUD 性能，减少大负载的延迟。

**2025-10-31**

## v0.5.0此次要版本现在需要 langgraph-checkpoint 版本高于 3.0，以防止 langgraph-checkpoint 库早期版本中的反序列化漏洞。
`langgraph-checkpoint` 库与 `langgraph` 次要版本 0.4、0.5、0.6 和 1.0 兼容。

此版本删除了对使用“json”类型保存的有效负载反序列化的默认支持，这从来都不是默认的。
默认情况下，对象使用 msgpack 进行序列化。在某些不常见的情况下，有效负载是使用旧的“json”模式序列化的。如果这些有效负载包含自定义 python 对象，则除非您提供 `serde` 配置，否则它们将不再可反序列化：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
    "checkpointer": {
        "serde": {
            "allowed_json_modules": [
                ["my_agent", "my_file", "SomeType"],
            ]
        }
    }
}
```

**2025-10-29**

## v0.4.47* 使用 TypeAdapter 验证和自动更正环境配置类型。
* 增加了对LangChain.js和LangGraph.js版本1.x的支持，确保兼容性。
* 将 hono 库从版本 4.9.7 更新到 4.10.3，解决了 CORS 中间件安全问题并增强了 JWT 受众验证。
* 引入了模块化基准框架，增加了对助手和流的支持，并改进了现有的斜坡基准方法。
* 引入了用于核心线程 CRUD 操作的 gRPC API，以及更新的 Python 和 TypeScript 客户端。
* 将 `hono` 包从版本 4.9.7 更新到 4.10.2，包括 JWT 受众验证的安全改进。
* 将 `hono` 依赖项从版本 4.9.7 更新到 4.10.3，以修复安全问题并改进 CORS 中间件处理。
* 引入了线程的基本 CRUD 操作，包括创建、获取、修补、删除、搜索、计数和复制，并支持 Go、gRPC 服务器以及 Python 和 TypeScript 客户端。

**2025-10-21**

## v0.4.46

添加了一个选项来启用来自子图事件的消息流，使用户可以更好地控制事件通知。

**2025-10-21**

## v0.4.45* 实现了对自定义路由授权的支持，由 `enable_custom_route_auth` 标志控制。
* 将默认跟踪设置为关闭以提高性能并简化调试。

**2025-10-18**

## v0.4.44

使用 Redis 密钥前缀作为许可证相关密钥，以防止与现有设置发生冲突。

**2025-10-16**

## v0.4.43

对 Redis 连接实施健康检查，以防止它们闲置。

**2025-10-15**

## v0.4.40

* 通过解决竞争条件并添加测试以确保行为一致，防止可恢复运行和线程流中出现重复消息。
* 确保在确认 pubsub 订阅之前不会开始运行，以防止启动时消息丢失。
* 将平台从 langgraph 重命名为提高清晰度和品牌化。
* 使用后重置 PostgreSQL 连接以防止锁定并改进事务问题的错误报告。

**2025-10-10**

## v0.4.39

* `hono`从4.7.6版本升级到4.9.7，解决`bodyLimit`中间件相关的安全问题。
* 允许自定义基本身份验证 URL 以增强灵活性。
* 使用“uv”将“ty”依赖项固定到稳定版本，以防止意外的 linting 失败。**2025-10-08**

## v0.4.38

* 将 `LANGSMITH_API_KEY` 替换为 `LANGSMITH_CONTROL_PLANE_API_KEY`，以支持需要许可证验证的混合部署。
* 引入了自托管日志摄取支持，可通过 `SELF_HOSTED_LOGS_ENABLED` 和 `SELF_HOSTED_LOGS_ENDPOINT` 环境变量进行配置。

**2025-10-06**

## v0.4.37

需要创建复制线程的权限以确保正确的授权。

**2025-10-03**

## v0.4.36

* 改进了错误处理并为扫描循环添加了延迟，以便在 Redis 停机或取消错误期间实现更平稳的操作。
* 更新了队列入口点，以在启用 `FF_USE_CORE_API` 时启动 core-api gRPC 服务器。
* 引入了对辅助端点中无效配置的检查，以确保与其他端点的一致性。

**2025-10-02**

## v0.4.35* 解决了核心API中的时区问题，确保时间数据检索准确。
* 引入了新的 `middleware_order` 设置，在自定义中间件之前应用身份验证中间件，从而可以更好地控制受保护的路由配置。
* 记录 Redis 客户端创建过程中发生错误时的 Redis URL。
* 改进了 Go 引擎/运行时上下文传播，以确保一致的执行流程。
* 从执行器入口点删除了不必要的 `assistants.put` 调用以简化流程。

**2025-10-01**

## v0.4.34

阻止未经授权的用户更新线程 TTL 设置以增强安全性。

**2025-10-01**

## v0.4.33

* 通过记录 `LockNotOwnedError` 并将初始池迁移锁定超时延长至 60 秒，改进了 Redis 锁定的错误处理。
* 更新了 BaseMessage 架构以与最新的 langchain-core 版本保持一致，并同步构建依赖项以实现一致的本地开发。

**2025-09-30**

## v0.4.32

* 在 API 镜像中添加了 GO 持久层，支持 PostgreSQL 支持 GRPC 服务器操作并增强可配置性。
* 当发生超时时将状态设置为错误以改进错误处理。

**2025-09-30**

## v0.4.30* 添加了使用 `stream_mode="events"` 时对上下文的支持，并包含了针对此功能的新测试。
* 添加了对使用 `$LANGGRAPH_SERVER_PORT` 覆盖服务器端口的支持，并删除了不必要的 Dockerfile `ARG` 以实现更清晰的配置。
* 对线程删除CTE中的所有表引用应用授权过滤器以增强安全性。
* 引入了自托管指标摄取功能，允许在设置相应的环境变量时每分钟将指标发送到 OTLP 收集器。
* 确保`set_latest`功能正确更新版本的名称和描述。

**2025-09-26**

## v0.4.29

确保在所有场景中正确清理 redis pubsub 连接。

**2025-09-25**

## v0.4.28* 向队列指标服务器添加了格式参数以增强自定义功能。
* 更正了 CLI 中的 `MOUNT_PREFIX` 环境变量用法，以与文档保持一致并防止混淆。
* 添加了一项功能，用于在由于没有订阅者而导致消息丢失时记录警告，可通过功能标志进行控制。
* 在 Node 镜像中添加了对 Bookworm 和 Bullseye 发行版的支持。
* 通过将执行器定义从`langgraph-go`存储库中移出来合并执行器定义，提高可管理性并更新服务器迁移的检查点设置方法。
* 确保为 a2a 发送正确的响应标头，提高兼容性和通信。
* 整合 PostgreSQL 检查点实现，添加`/core`目录的 CI 测试，修复 RemoteStore 测试错误，并通过事务增强 Store 实现。
* 将 PostgreSQL 迁移添加到队列服务器，以防止在执行迁移之前添加图表时出现错误。

**2025-09-23**

## v0.4.27

将 `coredis` 替换为 `redis-py`，以提高高流量负载下的连接处理和可靠性。

**2025-09-22**

## v0.4.24* 添加了根据 A2A 规范返回 A2A 调用的完整消息历史记录的功能。
* 在 Dockerfiles 中添加了 `LANGGRAPH_SERVER_HOST` 环境变量，以支持双堆栈模式的自定义主机设置。

**2025-09-22**

## v0.4.23

使用更快的消息编解码器进行 Redis 流式传输。

**2025-09-19**

## v0.4.22

将长流处理移植到运行流、加入和取消端点，以改进流管理。

**2025-09-18**

## v0.4.21

* 添加了 A2A 流媒体功能并增强了 A2A SDK 的测试。
* 添加了 Prometheus 指标来跟踪图形、中间件和身份验证中的语言使用情况，以提高洞察力。
* 修复了开源软件中与块消息转换相关的错误。
* 从 pubsub 订阅中删除了等待，以减少集群测试中的不稳定，并在关闭套件中添加重试以增强 API 稳定性。

**2025-09-11**

## v0.4.20

优化 Pubsub 初始化，以防止开销并解决订阅计时问题，确保更顺畅的运行执行。

**2025-09-11**

## v0.4.19

通过解决版本 3.2.10 中引入的功能检查，删除了 psycopg 中的警告。

**2025-09-11**

## v0.4.17过滤掉带有安装前缀的日志，以减少日志输出中的噪音。

**2025-09-10**

## v0.4.16

* 添加了对 a2a 中隐式线程创建的支持以简化操作。
* 改进了分布式运行时流中的错误序列化和发射，从而实现更全面的测试。

**2025-09-09**

## v0.4.13

* 监控运行状况端点中的队列状态，以确保 PostgreSQL 初始化失败时的正确行为。
* 解决了扫描 ID 长度不等的问题，以提高日志清晰度。
* 通过避免 DR 有效负载的重新序列化、使用 msgpack 字节检查进行类似 json 的解析来增强流输出。

**2025-09-04**

## v0.4.12

* 即使遇到数据库连接问题，也能确保返回指标。
* 优化更新流，防止不必要的数据传输。
* 将`storage_postgres/langgraph-api-server`中的`hono`从4.9.2版本升级到4.9.6，以提高URL路径解析安全性。
* 为 LangSmith 访问调用添加了重试和内存缓存，以提高针对单一故障的恢复能力。

**2025-09-04**

## v0.4.11

在线程更新中添加了对 TTL（生存时间）的支持。

**2025-09-04**

## v0.4.10在分布式运行时，更新最终检查点 -> 线程设置的 Serde 逻辑。

**2025-09-02**

## v0.4.9

* 添加了在搜索端点中按 ID 过滤搜索结果的支持，以实现更精确的查询。
* 包括辅助端点的可配置标头，以增强请求定制。
* 实现了一个简单的 A2A 端点，支持代理卡检索、任务创建和任务管理。

**2025-08-30**

## v0.4.7

停止包含 x-api-key 以增强安全性。

**2025-08-29**

## v0.4.6

修复了加入流时的竞争条件，防止重复启动事件。

**2025-08-29**

## v0.4.5

* 确保检查点在队列前后正确启动和停止，以提高关闭和启动效率。
* 解决了取消队列时工作人员被提前取消的问题。
* 通过在 Redis 无法唤醒工作线程的情况下添加回退措施来防止队列终止。

**2025-08-28**

## v0.4.4

* 将无状态运行的自定义身份验证 thread_id 设置为 None 以防止冲突。
* 通过添加唤醒工作线程和 Redis 锁实现，改进了 Go 运行时中的 Redis 信号传输，并更新了扫描逻辑。**2025-08-27**

## v0.4.3

* 为线程流添加了流模式以改进数据处理。
* 为运行添加了持久性参数，以提高数据持久性。

**2025-08-27**

## v0.4.2

确保 pubsub 在创建运行之前初始化，以防止因丢失消息而出现错误。

**2025-08-25**

## v0.4.0

次要版本 0.4 带来了许多改进以及一些重大更改。

* 在线程流中正确发出尝试消息。
* 通过在集群映射中仅使用线程 ID 进行散列来减少集群冲突，并通过 Stream_thread_cache 优先考虑效率。
* 引入了线程流端点来跟踪顺序执行的运行中的所有输出。
* 使 PostgreSQL 中的过滤器查询生成器对格式错误的表达式更加强大，并改进了验证以防止潜在的安全风险。

此次要版本还包括一些重大更改，以提高服务的可用性和安全性：* 在此次要版本中，我们停止了在运行中自动包含标头作为可配置值的做法。您可以通过在代理服务器配置中设置 **configurable_headers** 来选择特定模式。
* 运行流事件 ID（对于可恢复流）现在采用 `ms-seq` 格式，而不是以前的格式。我们保留对旧格式的向后兼容性，但我们建议对新代码使用新格式。

**2025-08-25**

## v0.3.4

* 为 Redis/PG 连接池添加了自定义 Prometheus 指标，并将队列服务器切换到 Uvicorn/Starlette 以改进监控。
* 通过更正 shell 命令格式恢复 Wolfi 映像构建，并添加 Makefile 目标以使用 nginx 进行测试。

**2025-08-22**

## v0.3.3

* 为特定的 Redis 调用添加了超时，以防止工作线程处于活动状态。
* 更新了 Golang 运行时并添加了 pytest 跳过不受支持的功能，包括对将存储传递到节点和消息流的初始支持。
* 引入了反向代理设置，用于服务组合的 Python 和 Node.js 图形，并使用 nginx 处理服务器路由，以促进 Node.js API 服务器的 Postgres/Redis 后端。

**2025-08-21**## v0.3.1

向池中添加了语句超时以防止长时间运行的查询。

**2025-08-21**

## v0.3.0

* 设置默认的15分钟语句超时，并对长时间运行的查询进行监控，以确保系统效率。
* 停止将运行可配置值传播到线程配置，因为如果您指定 checkpoint_id，这可能会导致后续运行出现问题。这是行为上的**轻微破坏性变化**，因为线程值将不再自动反映最近运行的联合配置。然而，我们认为这种行为更直观。
* 通过处理 ops.py 中通道名称中的事件数据，增强了与旧工作版本的兼容性。

**2025-08-20**

## v0.2.137

修复了未绑定的本地错误并改进了线程中断或错误的日志记录以及类型更新。

**2025-08-20**

## v0.2.136

* 添加了增强的日志记录以帮助调试元视图问题。
* 将执行器和运行时升级到最新版本，以提高性能和稳定性。

**2025-08-19**

## v0.2.135

确保正确等待异步协程以防止潜在的运行时错误。

**2025-08-18**

## v0.2.134增强的搜索功能，允许用户为查询结果选择特定列，从而提高性能。

**2025-08-18**

## v0.2.133

* 添加了 cron、线程和助手的计数端点以增强数据跟踪 (#1132)。
* 改进了 SSH 功能，以获得更好的可靠性和稳定性。
* 将 @langchain/langgraph-api 更新到版本 0.0.59 以修复无效状态架构问题。

**2025-08-15**

## v0.2.132

* 新增Go语言镜像，增强项目兼容性和功能。
* 为 JS 工作人员打印内部 PID，以便于通过 SIGUSR1 信号进行过程检查。
* 解决了尝试插入重复运行时发生的`run_pkey` 错误。
* 添加了`ty run`命令并切换为使用uuid7来生成运行ID。
* 实现了最初的 Golang 运行时以扩展语言支持。

**2025-08-14**

## v0.2.131

添加了对 `object agent spec` 的支持以及 JS 中的描述。

**2025-08-13**

## v0.2.130* 添加了功能标志 (FF_RICH_THREADS=false) 以禁用运行创建时的线程更新，减少锁争用并简化线程状态处理。
* 利用`aput`和`apwrite`操作的现有连接来提高性能。
* 改进了解码问题的错误处理，以增强数据处理的可靠性。
* 从日志中排除标头以提高安全性，同时保持运行时功能。
* 修复了阻止将插槽映射到单个节点的错误。
* 添加了调试日志来跟踪 JS 部署中的节点执行情况，以改进问题诊断。
* 将默认多任务策略更改为排队，通过消除在新运行插入期间获取运行中运行的需要来提高吞吐量。
* 优化`Runs.next`和`Runs.sweep`的数据库操作，减少冗余查询，提高效率。
* 通过跳过不必要的运行中运行查询来提高运行创建速度。

**2025-08-11**

## v0.2.129

* 停止将内部 LGP 字段传递到上下文以防止破坏类型检查。
* 公开内容位置标头以确保 API 中正确的可恢复行为。

**2025-08-08**

## v0.2.128确保助手中`configurable`和`context`之间的同步更新，防止设置错误并支持更平滑的版本过渡。

**2025-08-08**

## v0.2.127

从可恢复流中排除未请求的流模式以优化功能。

**2025-08-08**

## v0.2.126

* 使访问记录器标头可配置，以增强记录灵活性。
* 对 Runs.stats 函数进行去抖处理，以减少昂贵的调用频率并提高性能。
* 为清扫机引入了去抖功能，以提高性能和效率（#1147）。
* 获取 TTL 扫描锁，以防止在横向扩展操作期间出现数据库垃圾邮件。

**2025-08-06**

## v0.2.125

更新了跟踪上下文副本以使用新格式，确保兼容性。

**2025-08-06**

## v0.2.123

向队列副本添加了一个入口点以改进部署管理。

**2025-08-06**

## v0.2.122

利用`join`中的持久中断状态来确保完成后正确处理用户的中断状态。

**2025-08-06**

## v0.2.121* 将事件合并到单个通道，以防止竞争条件并优化启动性能。
* 确保在队列工作人员上调用自定义生命周期以进行正确设置，并添加测试。

**2025-08-04**

## v0.2.120

* 恢复了运行的原始流行为，确保基于`stream_mode` 设置一致包含中断事件。
* 优化`Runs.next`查询，将平均执行时间从~14.43ms减少到~2.42ms，提高性能。
* 添加了对流模式“任务”和“检查点”的支持，规范了 UI 命名空间，并升级了`@langchain/langgraph-api`以增强功能。

**2025-07-31**

## v0.2.117

在线程上添加了复合索引，以便通过基于所有者的身份验证进行更快的搜索，并将默认排序顺序更新为`updated_at`以提高查询性能。

**2025-07-31**

## v0.2.116

将历史检查点的默认数量从 10 个减少到 1 个以优化性能。

**2025-07-31**

## v0.2.115

优化缓存重用以提高应用程序性能和效率。

**2025-07-30**

## v0.2.113

通过使用 `X-Pagination-Total` 和 `X-Pagination-Next` 更新响应标头来改进线程搜索分页，以实现更好的导航。

**2025-07-30**

## v0.2.112* 确保等待同步日志记录方法并添加 linter 以防止将来发生。
* 修复了 JavaScript 任务未正确填充 JS 图表的问题。

**2025-07-29**

## v0.2.111

通过在连接打开后立即启动心跳来修复 JS 图形流式传输失败的问题。

**2025-07-29**

## v0.2.110

添加中断作为连接操作的默认值，同时保留流行为。

**2025-07-28**

## v0.2.109

修复了未设置`config_type`时配置架构丢失的问题，确保配置更可靠。

**2025-07-28**

## v0.2.108

准备好与新的上下文 API 支持和错误修复兼容 LangGraph v0.6。

**2025-07-27**

## v0.2.107

* 为身份验证过程实施缓存以提高性能和效率。
* 通过合并计数和选择查询优化数据库性能。

**2025-07-27**

## v0.2.106

使日志流可恢复，从而增强可靠性并改善重新连接时的用户体验。

**2025-07-27**

## v0.2.105

添加了 heapdump 端点以将内存堆信息保存到文件中。

**2025-07-25**

## v0.2.103使用正确的元数据端点来解决数据检索问题。

**2025-07-24**

## v0.2.102

* 在 wait 方法中捕获中断事件以保留 langgraph 0.5.0 中以前的行为。
* 在 JavaScript 环境中添加了对 SDK structlog 的支持，以增强日志记录功能。

**2025-07-24**

## v0.2.101

更正了自托管部署的元数据端点。

**2025-07-22**

## v0.2.99

* 通过添加内存缓存并更有效地处理 Redis 连接错误来改进许可证检查。
* 重新加载助手以保留手动创建的助手，同时丢弃从配置文件中删除的助手。
* 恢复更改以确保 gen UI 的 UI 命名空间是有效的 JavaScript 属性名称。
* 确保生成的 UI 的 UI 命名空间是有效的 JavaScript 属性名称，从而提高 API 合规性。
* 增强了错误处理，为无法处理的实体请求返回 422 状态代码。

**2025-07-19**

## v0.2.98

向 langgraph 节点添加了上下文，以改进日志过滤和跟踪可见性。

**2025-07-19**

## v0.2.97* 改进了与主循环上的 ckpt 摄取工作线程的互操作性，以防止任务调度问题。
* 延迟队列工作线程启动直到迁移完成之后，以防止过早执行。
* 通过添加特定元数据和改进的响应代码来增强线程状态错误处理，以便在创建期间状态更新失败时更加清晰。
* 检索线程状态时公开中断 ID，以提高 API 透明度。

**2025-07-17**

## v0.2.96

为可配置标头模式添加了后备机制，以更有效地处理排除/包含设置。

**2025-07-17**

## v0.2.95

* 如果已经完成，则避免设置未来，以防止冗余操作。
* 通过将低于 3.12 的 Python 版本从`typing.TypedDict`切换到`typing_extensions.TypedDict`，解决了 CI 中的兼容性错误。

**2025-07-16**

## v0.2.94

* 通过省略 langgraph 0.5 及更高版本的待处理发送来提高性能。
* 改进了服务器启动日志，以便在设置 DD_API_KEY 环境变量时提供更清晰的警告。

**2025-07-16**

## v0.2.93

删除了运行元数据的 GIN 索引以提高性能。

**2025-07-16**

## v0.2.92启用了 blob 和检查点的复制功能，提高了数据管理的灵活性。

**2025-07-16**

## v0.2.91

通过内联小值（null、numeric、str 等）减少对 `checkpoint_blobs` 表的写入。这意味着我们不需要为尚未更新的通道存储额外的值。

**2025-07-16**

## v0.2.90

通过节点本地后台队列改进检查点写入。

**2025-07-15**

## v0.2.89

通过删除外键和更新记录器，将检查点写入与线程/运行状态分离，以防止与超时相关的故障。

**2025-07-14**

## v0.2.88

删除了 `run` 表中 `thread` 的外键约束，以简化数据库架构。

**2025-07-14**

## v0.2.87

为 Redis 工作信号添加了更详细的日志，以改进调试。

**2025-07-11**

## v0.2.86

尊重`/mcp`端点中的工具描述，以与预期功能保持一致。

**2025-07-10**

## v0.2.85

在 `runs/wait` 中添加了对 `on_disconnect` 字段的支持，并包含断开连接日志以实现更好的调试。

**2025-07-09**

## v0.2.84

删除了不必要的状态更新以简化线程处理并将版本更新到 0.2.84。

**2025-07-09**

## v0.2.83* 将可恢复流的默认生存时间缩短至 2 分钟。
* 增强数据提交逻辑，根据许可证配置将数据发送到 Beacon 和LangSmith 实例。
* 在配置端点时启用将自托管数据提交到LangSmith实例。

**2025-07-03**

## v0.2.82

通过使用连接实现锁定来解决后台运行中的竞争条件，确保跨 CTE 的可靠执行。

**2025-07-03**

## v0.2.81

通过减少初始等待时间来优化运行流，以提高对较旧或不存在的运行的响应能力。

**2025-07-03**

## v0.2.80

更正了 `logger.ainfo()` API 调用中的参数传递以解决 TypeError。

**2025-07-02**

## v0.2.79

* 通过更正 JSON 序列化以正确处理尾部斜杠，修复了远程图检查点中的 JsonDecodeError。
* 引入了一个配置标志来在所有路由上全局禁用 webhook。

**2025-07-02**

## v0.2.78

* 为 webhook 调用添加了超时重试以提高可靠性。
* 添加了 HTTP 请求指标，包括请求计数和延迟直方图，以增强监控功能。

**2025-07-02**

## v0.2.77* 添加了 HTTP 指标以改进性能监控。
* 更改了 Redis 缓存分隔符以减少与子图消息名称的冲突并更新了缓存行为。

**2025-07-01**

## v0.2.76

更新了 Redis 缓存分隔符以防止与子图消息发生冲突。

**2025-06-30**

## v0.2.74

在隔离循环中安排 webhook，以确保线程安全操作并防止 PYTHONASYNCIODEBUG=1 出现错误。

**2025-06-27**

## v0.2.73

* 修复了无限帧循环问题，并删除了由于 structlog 的意外行为而导致的 dict_parser。
* 在运行取消期间发生死锁时抛出 409 错误，以优雅地处理锁冲突。

**2025-06-27**

## v0.2.72

* 确保与未来 langgraph 版本的兼容性。
* 实现了 409 响应状态来处理取消期间的死锁问题。

**2025-06-26**

## v0.2.71

改进了日志记录，使日志类型更加清晰和详细。

**2025-06-26**

## v0.2.70

改进了错误处理，以更好地区分和记录由用户引起的内部运行超时的 TimeoutErrors。

**2025-06-26**

## v0.2.69

向 crons API 添加了排序和分页，并更新了架构定义以提高准确性。**2025-06-26**

## v0.2.66

修复了使用 `on_not_exist="create"` 创建具有相同 thread_id 的多个运行时的 404 错误。

**2025-06-25**

## v0.2.65

* 确保在必要时仅返回来自`assistant_versions`的字段。
* 确保内存中和 PostgreSQL 用户的数据类型一致，改进内部身份验证处理。

**2025-06-24**

## v0.2.64

为版本条目添加了描述，以便更加清晰。

**2025-06-23**

## v0.2.62

* 改进了 JS Studio 中自定义身份验证的用户处理。
* 在指标端点中添加了 Prometheus 格式的运行统计信息，以便更好地监控。
* 将 Prometheus 格式的运行统计信息添加到指标端点。

**2025-06-20**

## v0.2.61

设置 Redis 连接的最大空闲时间，以防止不必要的打开连接。

**2025-06-20**

## v0.2.60

* 增强的错误日志记录包括字典操作的回溯详细信息。
* 添加了 `/metrics` 端点以公开队列工作器指标以进行监控。

**2025-06-18**

## v0.2.57* 从可重试异常中删除了 CancelledError，以允许本地中断，同时保持工作线程的可重试性。
* 引入了中间件，以便在收到 SIGINT 后完成正在进行的请求后正常关闭服务器。
* 减少检查点中存储的元数据，仅包含必要的信息。
* 改进了连接运行中的错误处理，以在出现错误时返回错误详细信息。

**2025-06-17**

## v0.2.56

通过添加 SIGTERM 信号的处理程序提高了应用程序稳定性。

**2025-06-17**

## v0.2.55

* 改进了队列入口点取消的处理。
* 改进了队列入口点的取消处理。

**2025-06-16**

## v0.2.54

* 增强了许可证验证期间 LuaLock 超时的错误消息。
* 通过要求显式 ::text 转换并相应更新测试来修复自定义身份验证中的 \$contains 过滤器。
* 确保项目和租户 ID 格式为 UUID 以保持一致性。

**2025-06-13**

## v0.2.53* 解决了计时问题，以确保队列仅在图形注册后启动。
* 通过在单个查询中设置线程和运行状态并增强检查点写入期间的错误处理来提高性能。
* 将默认后台宽限期减少至 3 分钟。

**2025-06-12**

## v0.2.52

* 现在，当遗漏图表时记录预期图表以提高可追溯性。
* 为可恢复流实现了生存时间 (TTL) 功能。
* 通过添加唯一索引和优化行锁定，提高查询效率和一致性。

**2025-06-12**

## v0.2.51* 通过将任务标记为准备重试来处理`CancelledError`，改进工作进程中的错误管理。
* 在元数据和日志中添加了 LG API 版本和请求 ID，以便更好地跟踪。
* 在元数据和日志中添加了 LG API 版本和请求 ID，以提高可追溯性。
* 通过并发创建索引提高数据库性能。
* 确保仅在设置 Redis 运行标记以防止竞争条件后才提交 postgres 写入。
* 通过在 thread_id/running 上添加唯一索引、优化行锁并确保确定性运行选择，增强查询效率和可靠性。
* 通过确保 Postgres 更新仅在设置 Redis 运行标记后发生来解决竞争条件。

**2025-06-07**

## v0.2.46

为每个操作引入了一个新连接，同时保留线程状态`update()`和`bulk()`命令中的事务特征。

**2025-06-05**

## v0.2.45* 通过合并跟踪上下文增强流功能。
* 从 Crons.search 函数中删除了不必要的查询。
* 解决了为多个 cron 作业安排下一次运行时的连接重用问题。
* 删除了Crons.search函数中不必要的查询以提高效率。
* 通过改进连接重用解决了安排下一个 cron 运行的问题。

**2025-06-04**

## v0.2.44

* 增强了工作逻辑，以便在达到 Redis 消息限制时先退出管道，然后再继续。
* 引入了 Redis 消息大小上限，并可以选择跳过大于 128 MB 的消息以提高性能。
* 确保管道始终正常关闭，防止资源泄漏。

**2025-06-04**

## v0.2.43

* 通过省略元数据调用中的日志并确保价值流中的输出模式合规性来提高性能。
* 使用后确保连接正确关闭。
* 对齐输出格式以严格遵守指定的架构。
* 停止在元数据请求中发送内部日志以提高隐私性。

**2025-06-04**

## v0.2.42* 添加了时间戳来跟踪请求运行的开始和结束。
* 在配置设置中添加了跟踪器信息。
* 添加了对带有跟踪上下文的流式传输的支持。

**2025-06-03**

## v0.2.41

添加了锁定机制以防止管道执行中出现错误。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/agent-server-changelog.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。