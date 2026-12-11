<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Essential SmithDB metrics | https://docs.langchain.com/langsmith/self-host-smithdb-metrics -->

# SmithDB 基本指标

SmithDB、LangSmith 以及用于监控自托管 LangSmith 的基础设施指标、它们测量的内容以及如何使用它们。

本页列出了每个组件值得关注的指标以及如何阅读它们。有关组成部分和术语，请参阅[SmithDB architecture](/langsmith/self-host-smithdb-architecture)。有关抓取和导出配置，请参阅[Configure SmithDB observability](/langsmith/self-host-smithdb-observability)。要查找问题的原因，请参阅[Diagnose common SmithDB issues](/langsmith/self-host-smithdb-common-issues)。

有关选项卡式 Datadog 和 Grafana 仪表板及其收集要求，请参阅 [Monitor self-hosted LangSmith with Datadog or Grafana](/langsmith/self-host-observability-dashboards)。对于没有本机选项卡的 Grafana 安装，[standalone SmithDB dashboard](https://github.com/langchain-ai/helm/blob/main/charts/langsmith/examples/langsmith-observability/components/smithdb/grafana.json) 使用经典格式。有关所有指标的列表，请参阅[Self-hosted telemetry metrics](/langsmith/self-host-telemetry-metrics)。

## 指标和标签名称

SmithDB Pod 在每个 Pod 的 HTTP 端口上的 `/metrics` 处公开其指标。平台后端和摄取队列在其自己的端口上公开`/metrics`处的LangSmith指标。参见[LangSmith ingestion metrics](/langsmith/self-host-smithdb-observability#langsmith-ingestion-metrics)。

本页面使用 `/metrics` 上显示的名称。您的监控平台可以更改它们：* **前缀**：您的集合配置可以向 SmithDB 指标添加前缀，例如 `smithdb.`。只有 SmithDB 指标才会有此前缀。以 `langsmith_` 开头的指标保留其名称。
* **后缀**：直方图的请求计数可以以`_count`或`.count`结尾。以 `_total` 结尾的计数器可以改为以 `.count` 结尾，例如 `langsmith_ingest_task_failures.count`。
* **标签值**：您的平台可以将标签值更改为小写，例如 `/query.QueryService/` 到 `/query.queryservice/`。使用您的平台显示的值。

仅选择安装的 Pod，例如按 Kubernetes 命名空间。如果多个集群中存在相同的命名空间名称，也请选择该集群。

多个 SmithDB 组件报告相同的指标，例如 `server_requests_duration`。要选择一个组件，请使用收集器添加的 Pod 或部署标签。匹配包含 `smithdb` 的名称，而不是以其开头的名称。 Helm 图表在 `smithdb` 之前添加版本名称，例如 `langsmith-smithdb-query`。

## LangSmith 摄取管道

LangSmith 摄取管道不是 SmithDB 的一部分，但它将所有运行发送到 SmithDB，并且 SmithDB 问题通常首先在此处可见。与 SmithDB 一起监控它。要收集这些指标，请参阅[Export LangSmith telemetry](/langsmith/export-backend)。

### `langsmith_ingestion_e2e_latency_seconds`

*直方图*从 API 收到运行到 SmithDB 存储它的时间。这是用户看到的延迟，包括 Redis 中的等待和所有重试。在[dual ingestion](/langsmith/self-host-smithdb-install#step-4-enable-dual-ingestion)期间，将SmithDB与ClickHouse进行比较，看看SmithDB是否跟上。短尖峰是正常的。

查询：使用p95。最高的桶是60s，所以p99经常停留在60s，没有表现出变化。过滤`store="smithdb"`。为了与 ClickHouse 进行比较，请按 `store`（`smithdb` 或 `clickhouse`）分割。

### `langsmith_ingestion_api_to_worker_latency_seconds`

*直方图*

在工作线程启动之前，运行在 Redis 中等待的时间。如果在 [⟦T22⟧](#langsmith_ingestion_worker_to_store_latency_seconds) 稳定时增加，则说明没有足够的摄取队列工作线程，并且问题不在 SmithDB 中。

查询：按 `store="smithdb"` 过滤。为了与 ClickHouse 进行比较，请按 `store`（`smithdb` 或 `clickhouse`）分割。

### `langsmith_ingestion_worker_to_store_latency_seconds`

*直方图*

从摄取队列工作线程向 SmithDB 写入一次的时间。如果它增加，则问题出在 SmithDB 或其依赖项中。缓慢的写入使工作人员忙碌，因此运行也会在 Redis 中等待更长的时间。

查询：按`store="smithdb"`过滤。为了与 ClickHouse 进行比较，请按 `store`（`smithdb` 或 `clickhouse`）分割。该值是整个批次的时间，为批次中的每次运行记录一次。

### `langsmith_asynq_ingestion_queue_pending`

*仪表*在 Redis 中等待摄取队列工作线程的任务。等待重试的任务不包括在内。监控相对于流量的趋势，而不是数量。在流量稳定的情况下队列增加是一个问题。如果重试保持稳定，突然减少是健康的。

查询：每个平台后端 Pod 报告整个队列的相同值。在 pod 之间使用 max，而不是 sum。

### `langsmith_asynq_ingestion_queue_retry`

*仪表*

写入失败并等待另一次尝试的任务。这些任务不在待处理队列中。短暂的增加是正常的。如果该值保持较高水平，则从摄取队列工作线程向 SmithDB 摄取的写入会失败。 LangSmith 再次尝试运行任务 12 次，大约持续 2.5 小时。如果最后一次尝试失败，则其运行失败。如果`config.settings.redisRunsExpirySeconds`比这个短，则运行数据首先在Redis中过期，并且在最后一次尝试之前运行会丢失。

查询：每个平台后端 Pod 报告整个队列的相同值。在 pod 之间使用 max，而不是 sum。

### `langsmith_asynq_queue_latency_seconds`

*仪表*每个 Redis 队列中最旧的待处理任务的年龄。 LangSmith 在 Helm 图表中`config.settings.redisRunsExpirySeconds` 设置的固定时间后删除 Redis 中的运行数据（默认为 6 小时）。该值仅涵盖待处理的任务，并且每次重试后都会重新开始计时。要查找一次又一次失败的任务，请监控[⟦T37⟧](#langsmith_asynq_ingestion_queue_retry)。

查询：过滤以 `ingestion` 开头的 `queue` 标签。每个平台后端 Pod 都会报告每个队列的相同值。跨 pod 和跨摄取队列使用 max，而不是 sum。

### `langsmith_ingest_task_failures_total`

*柜台*

尝试摄取任务失败。 `task` 标签是任务类型。 `attempt` 标签是较早尝试的次数，`0` 表示第一次尝试。预期的重试（例如速率限制）不计算在内。

LangSmith 重试任务 12 次，因此最后一次尝试有 `attempt="12"`。仅`smithdb_feedback_mutation`和`coalesced_smithdb_feedbacks`重试25次。最后一次尝试后，任务的数据将丢失。对于`persist_batched_feedbacks`，运行尚未被摄取的反馈也不会被视为失败。

查询：摄取队列报告此指标。使用跨 Pod 求和的增量。该指标仅在第一次故障后才存在，因此缺失指标意味着没有故障。

## SmithDB 摄取

### `ingest_batch_latency`

*直方图*新运行在 SmithDB 中持久运行所需的时间。当运行到达 SmithDB 摄取时开始。当 SmithDB 将它们写入对象存储并将该段记录到元存储中时，它就结束了。

摄取收集在写入之前会运行很短的时间，因此大约 0.5 到 0.7 秒的中位数是健康的。如果中位数增加，则写入速度很慢，通常是因为对象存储（[⟦T49⟧](#object_store_op_duration)）或[metastore](#metastore-connections-cpu-and-storage)很慢。当写入缓慢时，摄取队列工作人员会等待，并且 Redis 积压会增加。

查询：使用中位数 (p50)。

### `ingest_flush_count`

*柜台*

已完成和失败的刷新。刷新将新运行从摄取 Pod 写入对象存储作为段。如果运行到达时成功刷新率 (`status="success"`) 降至 0，则写入不会到达对象存储。连续刷新失败率 (`status="failure"`) 意味着对象存储或元存储有错误。

查询：使用跨 Pod 求和的速率。按 `status`（`success` 或 `failure`）分割。

### `server_requests_duration` 在摄取荚上

*直方图*对摄取 Pod 发出每个请求的时间。 `path` 标签显示请求类型。最常见的类型以 `IngestRunsStream` 结尾，它从摄取队列工作线程写入运行，以及 `ExecuteQueryStream` ，它读取查询 Pod 的最新段。

`status`标签是gRPC代码，其中`0`表示成功。对于写入，`status` 不为 0 是写入失败，摄取队列工作线程会再次尝试。通常，不到 0.1% 的写入失败。

查询：所有 SmithDB pod 都会报告此指标。选择名称包含 `smithdb-ingestion` 的部署。在 `type="grpc"` 上进行过滤，因为这些 Pod 上的 HTTP 请求是运行状况检查和指标抓取。要仅选择写入，请筛选以 `/ingestion.IngestionService/` 开头的 `path`。对于流，该值涵盖整个流。

## SmithDB 查询

### `server_requests_duration` 在查询 Pod 上

*直方图*

每个查询 pod 请求的时间。 `path` 标签显示请求类型。读取具有以 `/query.QueryService/` 开头的 `path`。最常见的读取以`QueryRuns`（列出运行）、`QueryTraces`（列出跟踪）和`QueryRun`（读取一次运行）结尾。

查询 Pod 还接收两种类型的写入：`/query.QueryService/IngestFeedback` 写入反馈，`/query.QueryService/DeleteRuns` 删除运行。如果您启用 [⟦T76⟧ pool](/langsmith/self-host-smithdb-architecture#query-pools)，其 pod 会改为接收这些写入。`status` 标签是 gRPC 代码，其中 `0` 表示成功。有些值是文本。这些 `status` 值是失败：`4`（超时）、`8`（拒绝）、`2`、`13` 和 `error`（内部错误）、`14`（不可用）、`15`（数据）丢失）和`timeout`（服务器超时）。不要计算`1`和`cancelled`，这通常意味着用户关闭了页面。也不计算客户端错误，例如 `3`（无效参数）。

查询：选择具有收集器添加的 Pod 或部署标签的查询 Pod。每个查询池都有自己的部署。按 `path` 拆分以查找慢速请求类型，并按 `status` 拆分以计数失败。对于延迟，请使用只读的 p95，而不使用 `IngestFeedback` 和 `DeleteRuns`。

### `query_fanout_partitions`

*直方图*

扫描查询必须打开的分区。扫描分区是查询作为一个单元读取的一个段或一组段。查询打开的扫描分区越多，速度就越慢并且需要的内存也就越多。压缩合并小段，因此查询打开更少的扫描分区。如果 p99 在流量稳定时增加，则压缩通常会延迟。

查询：使用p99。

### `query_fanout_limit_exceeded_total`

*柜台*查询被拒绝，因为它们必须打开太多扫描分区。 SmithDB 查询拒绝必须打开超过 10,000 个扫描分区的查询。连续的速率意味着用户查询失败。通常的原因是后期压缩，有时是时间范围很宽的查询。

查询：使用跨 Pod 求和的速率。

### `query_admission_queue_length`

*仪表*

由于查询 Pod 达到内存限制而等待的请求。新请求在 Pod 的准入队列中等待。长时间的等待会使查询变慢。查询 Pod 的请求超时包括等待。等待时间较长的请求会失败，状态为 `4`（超时）。默认超时时间为 30 秒，[⟦T99⟧ pool](/langsmith/self-host-smithdb-architecture#query-pools) 为 2 分钟。如果 Pod 没有内存限制，则该值始终保持为 0。

查询：使用 max across 查询 pod 来查找队列最长的 pod。

### `query_admission_queue_rejections_total`

*柜台*

由于准入队列已满，请求被拒绝。每次拒绝都是一次失败的查询，意味着查询 pod 已达到内存限制。

查询：使用跨 Pod 求和的速率。

## SmithDB 压缩

压缩调度程序将其作业队列保留在内存中。队列指标来自调度程序 Pod。工作节点指标来自每个工作节点。

### `compaction_queue_job_count`*仪表*

等待 (`pending`) 或立即运行 (`inflight`) 的压缩作业。短峰值是正常的，例如在多次删除之后。待处理计数在数小时内保持较高水平意味着压缩已晚。

查询：按`status`（`pending`或`inflight`）和`job_kind`拆分。对于完整的积压工作，对所有作业类型求和 `status="pending"`。

### `compaction_job_completion`

*柜台*

压实作业的结果，成功或失败。以 `_compaction` 合并段结尾的作业类型。其他作业类型执行其他工作，例如删除、数据刷新和运行导出。

单一故障是正常的，例如当两个作业更改同一段时。在健康的安装中，每种类型的作业失败率均低于 2%。对于每个工人来说太大的工作，或者没有及时完成的​​工作，也算作失败。如果一个`job_kind`一次又一次失败，或者没有成功，那么它的工作对于工人的记忆来说往往太大。

查询：使用跨 Pod 求和的速率。按 `status`（`success` 或 `failure`）和 `job_kind` 拆分。

### `compaction_worker_running_tasks`

*仪表*

工人现在运行的压缩作业。如果作业挂起时总和为 0，则压缩工作线程已停止或无法连接到压缩调度程序。查询：使用压实工作人员的总和。如果没有工作人员报告此指标，请使用 0。除以 `job_kind` 以查看运行的作业类型。

## 共享 SmithDB 指标

多个 SmithDB 组件报告此指标。

### `object_store_op_duration`

*直方图*

对象存储上每个操作的时间。查询、摄取和压缩 Pod 报告此指标。他们在对象存储中读取和写入数据，因此缓慢的对象存储会导致摄取、查询和压缩变慢。如果所有组件上的值同时增加，则原因是对象存储或其网络。

查询：按`op`拆分查找慢操作类型，按`result`（`success`、`error`或`canceled`）拆分查找故障。选择一个具有收集器添加的 Pod 或部署标签的组件。

## 基础设施指标

您的基础设施监控报告这些指标，而不是 SmithDB 或LangSmith。对于托管 Redis 和 PostgreSQL，请使用云提供商的指标。这些名称取决于您的平台，因此每个部分都描述要使用的值，而不是一个指标名称。

### Redis 逐出键

*柜台*Redis 删除的键，因为它位于 `maxmemory`。 Redis 将 `INFO stats` 中的计数报告为 `evicted_keys`。驱逐可能会导致运行的丢失，因为 Redis 还保存着未运行的键。当`maxmemory-policy`设置为`noeviction`时，Redis会拒绝新的写入，并且该计数不会增加。然后[Redis memory](#redis-memory)显示了问题。

查询：使用增量。

### Redis内存

*仪表*

Redis 使用的内存，以 `maxmemory` 的百分比表示。托管 Redis 服务通常直接报告此百分比。默认情况下，Redis 保存摄取队列和 6 小时的运行数据，因此积压的数据会填满它。极限时会发生什么取决于`maxmemory-policy`。使用`volatile-lru`，Redis 会驱逐有过期时间的键，例如运行数据，并且运行可能会丢失。对于`noeviction`，Redis 拒绝新的写入，并且摄取失败。

查询：对每个节点使用 max。

### 元存储连接、CPU 和存储

*仪表*

PostgreSQL 元存储的容量：正在使用的连接占`max_connections`的百分比、CPU 使用情况和使用的存储空间。缓慢的元存储会使摄取、查询和压缩同时变慢。当没有更多连接或没有更多存储时，写入会失败。有关尺寸，请参阅[Metastore capacity](/langsmith/self-host-smithdb-scale#metastore-capacity)。查询：使用您的数据库监控或云提供商。如果您的提供商仅报告免费存储空间，请改用免费存储空间。 Aurora 和 AlloyDB 可以自动增加其存储空间，因此所使用的存储空间不会受到限制。

### 可用副本

*仪表*

来自 Kubernetes 的每个 SmithDB 部署的可用 Pod。没有可用 Pod 的部署不会发送任何指标，因此其指标显示的问题仍然隐藏。例如，如果没有查询 pod，则缺少 [⟦T134⟧ on query pods](#server_requests_duration-on-query-pods)。如果没有压缩调度程序，[⟦T135⟧](#compaction_queue_job_count)就会丢失。

查询：使用每个 SmithDB 部署的值，例如来自 kube-state-metrics 的 `kube_deployment_status_replicas_available`。将缺失值视为 0。排除您故意扩展到 0 个副本的每个部署，例如作为部署运行的 SmithDB 迁移。

### 容器重启

*柜台*

从 Kubernetes 重新启动每个容器。通常，pod 使用的内存超过其限制（OOM 终止）。重新启动会停止正在进行的工作：写入、查询和压缩作业。监视 SmithDB Pod 和摄取队列 Pod，因为摄取队列将所有运行写入 SmithDB。查询：使用每个 pod 的增量，例如来自 kube-state-metrics 的`kube_pod_container_status_restarts_total`。按包含 `ingest-queue` 的部署名称选择摄取队列 Pod。计数只会增加，因此 Kubernetes 替换的 pod 不会隐藏新的重启。

### Pod 资源

*仪表*

每个 SmithDB Pod 的 CPU 和内存，与其请求和限制的比较，以及其缓存卷的使用情况。 Pod 的内存包括页面缓存，因此运行状况良好的 Pod 可以显示接近其极限的内存。要查找内存不足的 pod，请查找 OOM 终止。各层资源参见[Configure SmithDB for scale](/langsmith/self-host-smithdb-scale)。

## SmithDB 迁移

迁移作业 Pod 在 [historical migration](/langsmith/self-host-smithdb-migrate) 期间报告这些指标。迁移不会再次尝试失败的任务或作业。故障会在迁移作业达到 `Complete` 之前停止，并且作业将继续运行，直到您解决故障为止。参见[Migration Job failures](/langsmith/self-host-smithdb-troubleshooting#migration-job-failures)。

### `migration_tasks`

*仪表*

按种类和状态划分的迁移任务。 `kind` 标签为 `run` 或 `feedback`。 `status` 标签为 `pending`、`running`、`completed` 或 `failed`。进度是`completed`计数，与所有状态的总和进行比较。任何 `failed` 任务都会停止迁移。查询：每个 Pod 报告整个迁移过程中的相同值。该值每两分钟更改一次。在 pod 之间使用 max，而不是 sum。

### `migration_jobs`

*仪表*

按种类和状态划分的移民工作。运行作业以`promoted`结束，反馈作业以`validated`结束。 `failed` 和 `validation_failed` 失败并停止迁移。所有其他状态均表示作业仍在进行中。

查询：每个 Pod 报告整个迁移过程中的相同值。该值每两分钟更改一次。在 pod 之间使用 max，而不是 sum。

### `migration_run_tasks_completed_total`

*柜台*

运行 Pod 完成的任务。速率是任务中的迁移吞吐量。

查询：使用跨 Pod 求和的速率。

### `migration_run_task_planned_rows_migrated_total`

*柜台*

Pod 完成的运行任务中的行。 ClickHouse 在迁移规划任务时对行进行计数。该速率是以行为单位的迁移吞吐量。

查询：使用跨 Pod 求和的速率。

## 另请参阅

* [Recommended SmithDB alerts](/langsmith/self-host-smithdb-alerts)
* [Diagnose common SmithDB issues](/langsmith/self-host-smithdb-common-issues)
* [Configure SmithDB observability](/langsmith/self-host-smithdb-observability)
* [SmithDB architecture](/langsmith/self-host-smithdb-architecture)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时答案。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-host-smithdb-metrics.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。