<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Operational telemetry metrics reference | https://docs.langchain.com/langsmith/self-host-telemetry-metrics -->

# 操作遥测指标参考

查看 LangChain 从自托管 LangSmith 保留哪些运营指标、它们揭示的内容以及如何控制导出。

自托管 LangSmith 使用 OpenTelemetry 协议 (OTLP) 通过 HTTPS 每分钟向 `https://beacon.langchain.com` 发送一次操作指标。在线安装默认发送指标。离线安装不会发送它们。

**什么会离开您的环境？** 指标包括计数、大小、持续时间、状态值和数据库名称等属性。它们不包括提示、完成、跟踪内容或数据库记录。请参阅[example outbound payload](/langsmith/self-host-egress#operational-metrics)。

**LangChain 保留什么？** 此参考列出了收集器保留的指标和 [attributes](#attributes)，而不是完整的出站负载。例如，您的实例可以发送请求`path`，但收集器在收到后将其删除。

> [!注意]
>
> 自托管 LangSmith v0.19 可作为候选版本。如果您运行 v0.18，您的实例不会发送安装 ID、安装名称或 **Since** 列中标记为 v0.19 的指标。

## 如何收集指标LangSmith 服务在处理请求和作业时记录指标。 `queue` 部署每分钟收集数据存储指标。使用这些信号通过 LangChain 支持来缩小问题范围。

|症状|比较信号|
| - | - |
|缓慢摄取|将挂起的任务和重试与[Queues](#queues)中的繁忙和总工作线程槽进行比较。 |
|慢查询 |将 [LangSmith request latency](#langsmith-services) 与 [SmithDB](#smithdb) 入学等待和拒绝进行比较。 |
|数据库瓶颈 |检查[PostgreSQL](#postgresql)连接、锁和I/O时间。 |
|内存压力|将 [Redis](#redis) 逐出与内存使用情况进行比较，或检查 [SmithDB](#smithdb) pod 内存与其限制。 |
|储存压力|检查 [ClickHouse](#clickhouse) 可用磁盘空间或 [SmithDB](#smithdb) 压缩积压。 |
|迁移停滞 |比较 [SmithDB migration](#smithdb-migration) 中已完成的任务和迁移的行。 |
|评估失败或延迟 |检查 [automation rule](#automation-rules) 结果和接听延迟。 |

## 本地监控您的实例

实例管理员可以检查 **设置** > **基础架构** > **实例** 并下载支持包。 [built-in health charts](/langsmith/self-host-instance-health) 使用保留在您的安装中的数据。对于警报和历史趋势，请从服务端点收集[Prometheus metrics](/langsmith/export-backend#metrics)或使用[Datadog and Grafana dashboards](/langsmith/self-host-observability-dashboards)。本地名称可能有所不同。例如，本地`langsmith_asynq_ingestion_worker_slots`仪表对应于本参考文献中的`self_hosted_langsmith_asynq_ingestion_worker_slots`。

## 常见问题

**如何在不阻止计费的情况下关闭指标？**

在 Helm 值中将 `config.telemetry.metrics` 设置为 `false` 或 [disable metrics for one datastore](/langsmith/self-host-egress#disable-metrics-for-one-datastore)。日志和跟踪有单独的设置。阻止整个 Beacon 主机也会阻止在线安装的[required license and billing requests](/langsmith/self-host-egress#billing-telemetry)。

**缺少指标是否意味着零？**

不。零表示服务报告了一个值。如果缺少指标，请检查您的 LangSmith 版本、启用的服务和数据库设置。例如，16 之前的 PostgreSQL 版本缺少 `pg_stat_io`。

**LangSmith可以从托管数据库收集指标吗？**

LangSmith 查询配置的 PostgreSQL 数据库和 Redis 实例的队列。您的数据库角色和提供商允许的命令决定了 LangSmith 可以收集哪些指标。

**如何查看收藏情况？**

在 LangSmith v0.19 或更高版本上，在 `queue` 日志中搜索 `Metrics scrape failed` 以识别数据存储收集错误。成功抓取并不确认已交付至 Beacon。如果您联系支持人员，请提供受影响的组件、时间范围和 LangSmith 版本。## 属性

收集器使用这些资源属性来识别您的安装：

* **`env`和`self_hosted.env`**：收集器将原始`env`（默认`ls_self_hosted`）复制到`self_hosted.env`，并将`env`设置为`self_hosted`。
* **`customer.id` 和 `customer.name`**：收集器从您的许可证中获取这些值。 LangSmith v0.18 及更早版本也可以将它们包含在出站负载中。
* **`installation.id` 和 `installation.name`**：LangSmith v0.19 及更高版本发送安装 ID，如果设置 `config.installationName`，则发送安装名称。

收集器仅保留这些数据点属性：

`app_name`、`cmd`、`collector`、`component`、`dbname`、`error_type`、`fault`、`file_type`、`job_kind`、`kind`、 `level`、`maxmemory_policy`、`method`、`mode`、`name`、`op`、`outcome`、`pointer_type`、`quantile`、`queue_name`、 `reason`、`redis_mode`、`redis_version`、`replica`、`resource_name`、`resource_type`、`result`、`role`、`rule_owner`、`source`、 `state`、`status`、`status_code`、`store_type`、`unit_kind`、`value`、`version`、`wait_event_type` 和 `workload_kind`。

## 指标

下载[metric inventory by component (JSON)](/langsmith/self-host-telemetry-metrics.json)进行安全审查。

**仪表**报告当前值，**计数器**跟踪增量，**直方图**显示分布。 **因为**列出了已知的最低 LangSmith 版本。空白或缺失列并不意味着每个版本都会导出该指标。

### LangSmith 服务HTTP 流量、连接池以及来自 LangSmith API 和摄取服务的摄取计数。

|公制|类型 |描述 |
| - | - | - |
| `self_hosted_langsmith_app_info` |仪表|服务信息，每个LangSmith服务一系列。 |
| `self_hosted_langsmith_http_exceptions_total` |专柜|处理请求时引发的异常总数。 |
| `self_hosted_langsmith_http_requests_latency_seconds` |直方图|请求处理时间（以秒为单位）的直方图。 |
| `self_hosted_langsmith_http_requests_size_bytes` |直方图|请求大小（以字节为单位）。 |
| `self_hosted_langsmith_http_requests_total` |专柜| HTTP 请求总数。 |
| `self_hosted_langsmith_http_responses_total` |专柜|按状态代码列出的 HTTP 响应总数。 |
| `self_hosted_langsmith_http_requests_in_progress` |仪表|当前正在处理请求。 |
| `self_hosted_langsmith_pg_pool_idle` |仪表|服务的 PostgreSQL 连接池中的空闲连接。 |
| `self_hosted_langsmith_pg_pool_used` |仪表|服务的 PostgreSQL 连接池中已使用的连接。 |
| `self_hosted_langsmith_runs_batch_count` |直方图|每个摄取批次处理的运行。 |
| `self_hosted_langsmith_ingest_request_decompressed_bytes_total` |专柜|解压后读取的跟踪摄取请求正文字节。 |
| `self_hosted_langsmith_upserted_feedbacks` |专柜|更新插入的反馈总数。 |
| `self_hosted_langsmith_upserted_runs` |专柜|更新插入的运行总数。 |

### 队列

LangSmith 工作线程消耗的 Redis 支持的队列的深度。|公制|类型 |自从 |描述 |
| - | - | - | - |
| `self_hosted_langsmith_asynq_ingestion_queue_pending` |仪表| |运行摄取队列中处于挂起状态的任务。 |
| `self_hosted_langsmith_asynq_ingestion_queue_active` |仪表| |运行摄取队列中处于活动状态的任务。 |
| `self_hosted_langsmith_asynq_ingestion_queue_scheduled` |仪表| |运行摄取队列中处于计划状态的任务。 |
| `self_hosted_langsmith_asynq_ingestion_queue_retry` |仪表| |运行摄取队列处于重试状态的任务。 |
| `self_hosted_langsmith_asynq_ingestion_queue_archived` |仪表| |运行摄取队列处于存档状态的任务。 |
| `self_hosted_langsmith_asynq_ingestion_worker_slots` |仪表| v0.19 |占用运行摄取队列的实时工作线程的任务槽。 |
| `self_hosted_langsmith_asynq_ingestion_worker_slots_busy` |仪表| v0.19 |占用运行摄取队列的工作线程上正在使用的任务槽。 |
| `self_hosted_langsmith_asynq_adhoc_queue_pending` |仪表| |后台作业队列中处于挂起状态的任务。 |
| `self_hosted_langsmith_asynq_adhoc_queue_active` |仪表| |后台作业队列中处于活动状态的任务。 |
| `self_hosted_langsmith_asynq_adhoc_queue_scheduled` |仪表| |后台作业队列中处于调度状态的任务。 |
| `self_hosted_langsmith_asynq_adhoc_queue_retry` |仪表| |后台作业队列中处于重试状态的任务。 |
| `self_hosted_langsmith_asynq_github_outcomes_queue_pending` |仪表| | GitHub 结果队列中处于待处理状态的任务。 |
| `self_hosted_langsmith_asynq_github_outcomes_queue_active` |仪表| | GitHub 结果队列中处于活动状态的任务。 |
| `self_hosted_langsmith_asynq_github_outcomes_queue_scheduled` |仪表| | GitHub 结果队列中处于计划状态的任务。 || `self_hosted_langsmith_asynq_github_outcomes_queue_retry` |仪表| | GitHub 结果队列中处于重试状态的任务。 |
| `self_hosted_langsmith_asynq_taskset_queue_pending` |仪表| |任务集队列中处于挂起状态的任务。 |
| `self_hosted_langsmith_asynq_taskset_queue_active` |仪表| |任务集队列中处于活动状态的任务。 |
| `self_hosted_langsmith_asynq_taskset_queue_scheduled` |仪表| |任务集队列中处于预定状态的任务。 |
| `self_hosted_langsmith_asynq_taskset_queue_retry` |仪表| |任务集队列中处于重试状态的任务。 |
| `self_hosted_langsmith_saq_queue_active` |仪表| |每个 Python 工作队列中的活动作业。 |
| `self_hosted_langsmith_saq_queue_scheduled` |仪表| |每个 Python 工作队列中的预定作业。 |
| `self_hosted_langsmith_saq_queue_queued` |仪表| |每个 Python 工作队列中的排队作业。 |

### 自动化规则

[automation rules](/langsmith/rules)和在线评估人员的健康状况。有关每个指标的测量内容以及如何读取它，请参阅[Essential automation rules metrics](/langsmith/self-host-run-rules-metrics)。|公制|类型 |描述 |
| - | - | - |
| `self_hosted_langsmith_run_rules_apply_run_rule_results_total` |专柜|自动化规则尝试按结果、错误类型和故障进行。 |
| `self_hosted_langsmith_run_rules_apply_run_rule_duration_seconds` |直方图|一次自动化规则尝试的时间，从作业开始到其结果。 |
| `self_hosted_langsmith_run_rules_window_lag_seconds` |直方图|从规则窗口结束到实时尝试开始的时间。 |
| `self_hosted_langsmith_run_rules_run_pickup_latency_seconds` |直方图|从运行、线程或轨迹符合条件到规则选取它的时间。对于线程和轨迹，项目的空闲窗口被排除。 |
| `self_hosted_langsmith_run_rules_bookmark_write_failures_total` |专柜| Redis 写入跳过的规则书签失败。 |
| `self_hosted_langsmith_run_rules_applier_runs_processed_total` |专柜|传递给规则应用程序的运行、线程或轨迹。 |
| `self_hosted_langsmith_run_rules_applier_results_total` |专柜|规则应用程序按批次结果运行。 |
| `self_hosted_langsmith_run_rules_applier_duration_seconds` |直方图|一个规则应用程序运行的时间（按批次结果）。 |
| `self_hosted_langsmith_run_rules_applier_run_outcomes_total` |专柜|每次运行、线程或轨迹的规则应用程序运行的结果。 |
| `self_hosted_langsmith_run_rules_code_evaluator_feedback_truncated_total` |专柜|代码评估器规则其反馈获取达到行限制的应用程序。 |
| `self_hosted_langsmith_run_rules_code_evaluator_result_failures_total` |专柜|按结果状态显示未成功的代码评估器结果。 |
| `self_hosted_langsmith_run_rules_code_evaluator_missing_at_dispatch_total` |专柜|代码评估器规则在没有代码的情况下到达调度。 |

### 史密斯数据库> [!注意]
>
> SmithDB 和 SmithDB 迁移指标需要 LangSmith v0.18（Helm 图表版本 0.18.0）或更高版本。早期版本不发送它们。

当 `smithdb.enabled` 为 `true` 时，LangSmith 从每个 SmithDB 组件收集指标。本地监控参见[SmithDB metrics](/langsmith/self-host-smithdb-metrics)。

|公制|类型 |自从 |描述 |
| - | - | - | - |
| `self_hosted_smithdb_up` |仪表| v0.18 | SmithDB 服务指标抓取可用性状态。 |
| `self_hosted_smithdb_last_scrape_duration_seconds` |仪表| v0.18 |最后一次 SmithDB 服务抓取的持续时间。 |
| `self_hosted_smithdb_last_scrape_error` |仪表| v0.18 |最后一次 SmithDB 服务抓取的错误状态。 |
| `self_hosted_smithdb_instance_up` |仪表| v0.18 | SmithDB 组件可用性状态。 |
| `self_hosted_smithdb_sys_jemalloc_resident_bytes` |仪表| v0.18 |物理驻留 jemalloc 页面中的字节。 |
| `self_hosted_smithdb_semaphore_permits_in_use` |仪表| v0.18 | SmithDB 信号量允许当前使用。 |
| `self_hosted_smithdb_semaphore_max_permits` |仪表| v0.18 | SmithDB 信号量配置了最大许可。 |
| `self_hosted_smithdb_ingest_flush_count` |专柜| v0.18 |按级别和状态摄取刷新计数。 |
| `self_hosted_smithdb_ingest_flush_reason` |专柜| v0.18 |按级别摄取刷新原因计数。 |
| `self_hosted_smithdb_ingest_pending_segment_entry_count` |仪表| v0.18 |待处理的摄取段条目尚未刷新。 |
| `self_hosted_smithdb_metrics_ingest_pending_bytes` |仪表| v0.18 |等待准入、缓冲或刷新的解码度量字节。 || `self_hosted_smithdb_query_admission_queue_length` |仪表| v0.18 |等待入场查询。 |
| `self_hosted_smithdb_query_admission_queue_rejections` |专柜| v0.18 |查询被准入队列拒绝。 |
| `self_hosted_smithdb_compaction_queue_job_count` |仪表| v0.18 |按类型和状态划分的压缩队列作业计数。 |
| `self_hosted_smithdb_compaction_queue_oldest_pending_created_at_seconds` |仪表| v0.18 | Unix 时间最旧的待处理压缩作业已排队；当没有待处理时为零。 |
| `self_hosted_smithdb_compaction_queue_jobs_skipped_capacity` |专柜| v0.18 |由于容量原因跳过了压缩作业。 |
| `self_hosted_smithdb_compaction_jobs_scheduled` |专柜| v0.18 |按种类安排压实作业。 |
| `self_hosted_smithdb_compaction_jobs_executed` |专柜| v0.18 |按种类和状态执行的压缩作业。 |
| `self_hosted_smithdb_compaction_job_completion` |专柜| v0.18 |按类型和状态完成的压实作业。 |
| `self_hosted_smithdb_compaction_worker_capacity_used` |仪表| v0.18 |按工作类型压缩压实工人的飞行能力。 |
| `self_hosted_smithdb_compaction_worker_capacity_limit` |仪表| v0.18 |压缩工作人员配置的容量限制（以字节为单位）。 |
| `self_hosted_smithdb_compaction_worker_running_tasks` |仪表| v0.18 |按作业类型压缩运行任务的工作人员。 |
| `self_hosted_smithdb_tt_queue_segment_count` |仪表| v0.19 |在跟踪树 LSM 队列中等待的段。 |
| `self_hosted_smithdb_tt_queue_total_size_bytes` |仪表| v0.19 |在跟踪树 LSM 队列中等待的字节。 |
| `self_hosted_smithdb_ss_queue_segment_count` |仪表| v0.19 |在会话统计 LSM 队列中等待的段。 |
| `self_hosted_smithdb_ss_queue_total_size_bytes` |仪表| v0.19 |会话统计 LSM 队列中等待的字节数。 || `self_hosted_smithdb_tr_queue_segment_count` |仪表| v0.19 |在跟踪 LSM 队列中等待的段。 |
| `self_hosted_smithdb_tr_queue_total_size_bytes` |仪表| v0.19 |跟踪 LSM 队列中等待的字节。 |
| `self_hosted_smithdb_run_queue_segment_count` |仪表| v0.19 |在运行 LSM 队列中等待的段。 |
| `self_hosted_smithdb_run_queue_total_size_bytes` |仪表| v0.19 |运行 LSM 队列中等待的字节。 |
| `self_hosted_smithdb_pod_memory_resident_max_bytes` |仪表| v0.19 |组件最满的 SmithDB pod 的驻留内存（以字节为单位）。 |
| `self_hosted_smithdb_pod_memory_limit_bytes` |仪表| v0.19 |组件的 SmithDB Pod 的最大内存限制（以字节为单位）。 |
| `self_hosted_smithdb_node_memory_max_bytes` |仪表| v0.19 |组件的 SmithDB Pod 的总内存限制（以字节为单位）。 |
| `self_hosted_smithdb_server_request_duration_distribution` |直方图| v0.19 | SmithDB 响应请求所需的时间分布（按状态）。 |
| `self_hosted_smithdb_object_store_op_duration_distribution` |直方图| v0.19 | SmithDB 对象存储操作的时间分布。 |
| `self_hosted_smithdb_ingest_batch_latency_distribution` |直方图| v0.19 |从接收摄取批次到刷新它的时间分布。 |
| `self_hosted_smithdb_ingest_flush_duration_distribution` |直方图| v0.19 | SmithDB 摄取刷新所需的时间分布。 |
| `self_hosted_smithdb_compaction_job_latency_distribution` |直方图| v0.19 | SmithDB 压缩作业所花费的时间分布。 |
| `self_hosted_smithdb_query_max_mem_used_distribution` |直方图| v0.19 | SmithDB 查询使用的峰值内存分布。 || `self_hosted_smithdb_object_store_ops` |专柜| v0.18 |按存储类型、操作和结果划分的对象存储操作。 |
| `self_hosted_smithdb_object_store_op_duration_seconds` |专柜| v0.18 |按存储类型、操作和结果划分的总对象存储操作时间。 |
| `self_hosted_smithdb_ingest_batches` |专柜| v0.18 |摄取已处理的批次。 |
| `self_hosted_smithdb_ingest_batch_latency_seconds` |专柜| v0.18 |从接收到摄取批次到刷新完成的总时间。 |
| `self_hosted_smithdb_ingest_flush_tasks` |专柜| v0.18 |按级别定时摄取刷新任务。 |
| `self_hosted_smithdb_ingest_flush_duration_seconds` |专柜| v0.18 |按级别划分的总摄取刷新时间。 |
| `self_hosted_smithdb_ingest_rows_flushed` |专柜| v0.18 |摄取按级别和状态刷新的行。 |
| `self_hosted_smithdb_metrics_ingest_requests` |专柜| v0.18 |按状态度量摄取请求。 |
| `self_hosted_smithdb_metrics_ingest_request_duration_seconds` |专柜| v0.18 |按状态从排队到刷新完成的总指标摄取请求时间。 |
| `self_hosted_smithdb_metrics_ingest_flushes` |专柜| v0.18 |指标摄取按状态刷新。 |
| `self_hosted_smithdb_metrics_ingest_flush_duration_seconds` |专柜| v0.18 |按状态划分的总指标摄取刷新时间。 |
| `self_hosted_smithdb_metrics_ingest_rows_flushed` |专柜| v0.18 |指标摄取行按状态刷新。 |
| `self_hosted_smithdb_query_admission_waits` |专柜| v0.18 |等待入场的查询。 |
| `self_hosted_smithdb_query_admission_queue_duration_seconds` |专柜| v0.18 |查询等待入场的总时间。 |
| `self_hosted_smithdb_compaction_job_latency_seconds` |专柜| v0.18 |按类型和状态划分的从创建到完成的压实作业总时间。 || `self_hosted_smithdb_server_requests` |专柜| v0.18 | SmithDB 服务器按状态请求。 |
| `self_hosted_smithdb_server_request_duration_seconds` |专柜| v0.18 |按状态划分的 SmithDB 服务器请求总时间。 |

### SmithDB 迁移

LangSmith 收集迁移指标，而 `smithdb.langsmith.migration.enabled` 是 `true`，除非您迁移到 BYOC 数据平面，否则还需要 `smithdb.enabled`。当没有迁移 Pod 运行时，仅发送 `self_hosted_smithdb_migration_pod_up`（如 `0`）、`self_hosted_smithdb_migration_last_scrape_duration_seconds` 和 `self_hosted_smithdb_migration_last_scrape_error`。其他迁移指标仅在迁移 Pod 启动时发送。

|公制|类型 |描述 |
| - | - | - |
| `self_hosted_smithdb_migration_last_scrape_duration_seconds` |仪表|最后一次 SmithDB 迁移抓取的持续时间。 |
| `self_hosted_smithdb_migration_last_scrape_error` |仪表|最后一次 SmithDB 迁移抓取的错误状态。 |
| `self_hosted_smithdb_migration_pod_up` |仪表| SmithDB 迁移 Pod 可用性状态。 |
| `self_hosted_smithdb_migration_jobs` |仪表| SmithDB 迁移作业（按种类和状态）。 |
| `self_hosted_smithdb_migration_tasks` |仪表| SmithDB 迁移任务（按类型和状态）。 |
| `self_hosted_smithdb_migration_run_tasks_completed` |专柜| SmithDB运行迁移任务完成。 |
| `self_hosted_smithdb_migration_run_task_planned_rows_migrated` |专柜|已完成的 SmithDB 运行迁移任务的计划行。 |
| `self_hosted_smithdb_migration_sys_jemalloc_resident_bytes` |仪表|迁移 pod 的物理驻留 jemalloc 页面中的字节。 |
| `self_hosted_smithdb_migration_sys_jemalloc_allocated_bytes` |仪表|迁移 pod 中 jemalloc 分配的字节数。 || `self_hosted_smithdb_migration_sys_jemalloc_active_bytes` |仪表|迁移 pod 的活动 jemalloc 页面中的字节。 |
| `self_hosted_smithdb_migration_object_store_ops` |专柜|按存储类型、操作和结果划分的迁移对象存储操作。 |
| `self_hosted_smithdb_migration_object_store_transfer_bytes` |专柜|迁移对象存储按存储类型、操作和结果传输的字节。 |
| `self_hosted_smithdb_migration_vortex_files_written` |专柜|按文件类型迁移写入的 Vortex 文件。 |
| `self_hosted_smithdb_migration_vortex_file_bytes_written` |专柜|按文件类型迁移写入的 Vortex 文件字节。 |

### PostgreSQL

|公制|类型 |自从 |描述 |
| - | - | - | - |
| `self_hosted_pg_up` |仪表| | PostgreSQL 实例可用性状态。 |
| `self_hosted_pg_last_scrape_duration_seconds` |仪表| |上次抓取操作的持续时间。 |
| `self_hosted_pg_last_scrape_error` |仪表| |上次抓取的错误状态。 |
| `self_hosted_pg_scrape_collector_success` |仪表| |收藏家刮刮是否成功。 |
| `self_hosted_pg_static` |仪表| | postgres 报告的版本字符串。 |
| `self_hosted_pg_settings_max_connections` |仪表| |配置的最大连接数。 |
| `self_hosted_pg_stat_activity_count` |仪表| |该状态下的连接数。 |
| `self_hosted_pg_stat_database_blks_hit` |专柜| |缓冲区高速缓存命中数。 |
| `self_hosted_pg_stat_database_blks_read` |专柜| |读取的磁盘块数。 |
| `self_hosted_pg_wal_size_bytes` |仪表| | WAL 段的大小。数据库角色需要 `pg_ls_waldir()` 的 `EXECUTE` 权限。 || `self_hosted_pg_database_connection_limit` |仪表| |为数据库设置的连接限制。 |
| `self_hosted_pg_database_size_bytes` |仪表| |数据库使用的磁盘空间。 |
| `self_hosted_pg_stat_database_deadlocks` |专柜| |检测到的死锁数量。 |
| `self_hosted_pg_locks_count` |仪表| |锁的数量。 |
| `self_hosted_pg_stat_database_xact_commit` |专柜| |已提交的交易数量。 |
| `self_hosted_pg_stat_database_xact_rollback` |专柜| |回滚事务的数量。 |
| `self_hosted_pg_stat_database_conflicts` |专柜| |数据库冲突的数量。 |
| `self_hosted_pg_settings_track_io_timing` |仪表| v0.19 | `track_io_timing`是否开启。当它关闭时，I/O 时间指标为零。 |
| `self_hosted_pg_stat_database_temp_files` |专柜| v0.19 |查询创建的临时文件的数量。 |
| `self_hosted_pg_stat_database_temp_bytes` |专柜| v0.19 |通过查询写入临时文件的字节数。 |
| `self_hosted_pg_stat_database_blk_read_time_seconds` |专柜| v0.19 |读取数据文件块所花费的时间。 |
| `self_hosted_pg_stat_database_blk_write_time_seconds` |专柜| v0.19 |写入数据文件块所花费的时间。 |
| `self_hosted_pg_stat_io_reads` |专柜| v0.19 |跨服务器的读取操作。需要 PostgreSQL 16 或更高版本。 |
| `self_hosted_pg_stat_io_writes` |专柜| v0.19 |跨服务器的写操作。需要 PostgreSQL 16 或更高版本。 |
| `self_hosted_pg_stat_io_extends` |专柜| v0.19 |关系将操作扩展到整个服务器。需要 PostgreSQL 16 或更高版本。 |
| `self_hosted_pg_stat_io_read_time_seconds` |专柜| v0.19 |读操作所花费的时间。需要 PostgreSQL 16 或更高版本。 || `self_hosted_pg_stat_io_write_time_seconds` |专柜| v0.19 |写操作所花费的时间。需要 PostgreSQL 16 或更高版本。 |
| `self_hosted_pg_stat_wal_bytes` |专柜| v0.19 |生成的 WAL 字节。需要 PostgreSQL 14 或更高版本。 |
| `self_hosted_pg_oldest_transaction_age_seconds` |仪表| v0.19 |最旧的开放交易的年龄。 |
| `self_hosted_pg_idle_in_transaction_max_age_seconds` |仪表| v0.19 |事务中连接空闲的最长时间。 |
| `self_hosted_pg_active_sessions` |仪表| v0.19 |按等待事件类型划分的活动会话。 `CPU` 表示运行时没有等待事件。 |
| `self_hosted_pg_xid_age` |仪表| v0.19 |服务器上所有数据库的最高冻结事务 ID 期限。 |
| `self_hosted_pg_replication_lag_seconds` |仪表| v0.19 |备用数据库的复制重播延迟，或主数据库上报告的最高副本延迟。仅当数据库角色可以从连接的副本读取非空重播延迟时，主节点才会发送此指标。具有 `pg_read_all_stats` 权限（包括 `pg_monitor`）的超级用户和角色可以读取所有复制会话的重播延迟。 |

### Redis

LangSmith 从队列的 Redis 实例收集这些指标。|公制|类型 |描述 |
| - | - | - |
| `self_hosted_redis_up` |仪表| Redis 实例可用性状态。 |
| `self_hosted_redis_last_scrape_duration_seconds` |仪表|上次抓取操作的持续时间。 |
| `self_hosted_redis_last_ping_duration_seconds` |仪表|最后 ping Redis 的持续时间。 |
| `self_hosted_redis_last_scrape_error` |仪表|上次抓取的错误状态。 |
| `self_hosted_redis_keyspace_hits_total` |专柜|键空间命中总数。 |
| `self_hosted_redis_keyspace_misses_total` |专柜|键空间未命中总数。 |
| `self_hosted_redis_evicted_keys_total` |专柜|被逐出的键总数。 |
| `self_hosted_redis_evicted_clients_total` |专柜|被驱逐客户的总数。 |
| `self_hosted_redis_errors_total` |专柜|遇到的错误总数。 |
| `self_hosted_redis_commands_failed_calls_total` |专柜|失败的命令调用总数。 |
| `self_hosted_redis_commands_rejected_calls_total` |专柜|被拒绝的命令调用总数。 |
| `self_hosted_redis_uptime_in_seconds` |仪表| Redis 服务器正常运行时间（以秒为单位）。 |
| `self_hosted_redis_commands_processed_total` |专柜|处理的命令总数。 |
| `self_hosted_redis_instance_info` |仪表| Redis 实例信息。 |
| `self_hosted_redis_blocked_clients` |仪表|操作被阻止的客户端数量。 |
| `self_hosted_redis_connected_clients` |仪表|当前连接的客户端数量。 |
| `self_hosted_redis_max_clients` |仪表|允许的最大客户端数量。 |
| `self_hosted_redis_db_keys` |仪表|数据库中的键数。 |
| `self_hosted_redis_memory_used_bytes` |仪表|当前内存使用情况（以字节为单位）。 |
| `self_hosted_redis_memory_used_rss_bytes` |仪表| RSS 内存使用量（以字节为单位）。 || `self_hosted_redis_memory_max_bytes` |仪表|最大内存使用量（以字节为单位）。 |
| `self_hosted_redis_cpu_sys_seconds_total` |专柜| Redis 消耗的总系统 CPU 时间。 |
| `self_hosted_redis_cpu_user_seconds_total` |专柜| Redis 消耗的总用户 CPU 时间。 |
| `self_hosted_redis_cpu_sys_main_thread_seconds_total` |专柜|主线程消耗的系统CPU时间。 |
| `self_hosted_redis_cpu_user_main_thread_seconds_total` |专柜|主线程消耗的用户CPU时间。 |

### ClickHouse

当 `clickhouse.enabled` 为 `true` 时，LangSmith 收集这些指标。

|公制|类型 |描述 |
| - | - | - |
| `self_hosted_clickhouse_up` |仪表| ClickHouse 实例可用性状态。 |
| `self_hosted_clickhouse_last_scrape_duration_seconds` |仪表|上次抓取操作的持续时间。 |
| `self_hosted_clickhouse_last_scrape_error` |仪表|上次抓取的错误状态。 |
| `self_hosted_clickhouseasyncmetrics_uptime` |仪表| ClickHouse 服务器正常运行时间。 |
| `self_hosted_clickhousemetrics_versioninteger` |仪表| ClickHouse 版本为整数。 |
| `self_hosted_clickhouseasyncmetrics_numberoftables` |仪表|表总数。 |
| `self_hosted_clickhouseprofileevents_query` |专柜|执行的查询总数。 |
| `self_hosted_clickhouseprofileevents_selectquery` |专柜| SELECT 查询的数量。 |
| `self_hosted_clickhouseprofileevents_insertquery` |专柜| INSERT 查询的数量。 |
| `self_hosted_clickhouseprofileevents_failedselectquery` |专柜|失败的 SELECT 查询数。 |
| `self_hosted_clickhouseprofileevents_failedinsertquery` |专柜|失败的 INSERT 查询数。 |
| `self_hosted_clickhouseprofileevents_failedquery` |专柜|失败查询总数。 |
| `self_hosted_clickhousemetrics_tcpconnection` |仪表|活动 TCP 连接数。 |
| `self_hosted_clickhousemetrics_httpconnection` |仪表|活动 HTTP 连接数。 || `self_hosted_clickhouseprofileevents_insertedrows` |专柜|插入的总行数。 |
| `self_hosted_clickhouseprofileevents_insertedbytes` |专柜|插入的总字节数。 |
| `self_hosted_clickhouseprofileevents_rejectedinserts` |专柜|被拒绝的插入操作的数量。 |
| `self_hosted_clickhouseprofileevents_delayedinserts` |专柜|延迟插入操作的数量。 |
| `self_hosted_clickhouseprofileevents_readbufferfromfiledescriptorreadfailed` |专柜|文件描述符读取失败。 |
| `self_hosted_clickhousemetrics_diskspacereservedformerge` |仪表|为合并操作保留的磁盘空间。 |
| `self_hosted_clickhouseprofileevents_merge` |专柜|合并操作的数量。 |
| `self_hosted_clickhouseprofileevents_mergedrows` |专柜|合并的行数。 |
| `self_hosted_clickhouseprofileevents_mergeduncompressedbytes` |专柜|合并未压缩的字节。 |
| `self_hosted_clickhouseprofileevents_mergeexecutemilliseconds` |专柜|执行合并所花费的时间。 |
| `self_hosted_clickhouseprofileevents_querymemorylimitexceeded` |专柜|超出内存限制的查询。 |
| `self_hosted_clickhouseprofileevents_querytimemicroseconds` |专柜|总查询执行时间（以微秒为单位）。 |
| `self_hosted_clickhouseprofileevents_insertquerytimemicroseconds` |专柜| INSERT 查询执行时间（以微秒为单位）。 |
| `self_hosted_clickhouseprofileevents_selectquerytimemicroseconds` |专柜| SELECT 查询执行时间（以微秒为单位）。 |
| `self_hosted_clickhouseprofileevents_selectedparts` |专柜|所选数据部分的数量。 |
| `self_hosted_clickhouseprofileevents_selectedbytes` |专柜|选择的字节数。 |
| `self_hosted_clickhousemetrics_partstemporary` |仪表|临时数据部分的数量。 |
| `self_hosted_clickhousemetrics_partsoutdated` |仪表|过时数据部分的数量。 |
| `self_hosted_clickhousemetrics_partsactive` |仪表|活动数据部分的数量。 |
| `self_hosted_clickhousemetrics_memorytracking` |仪表| ClickHouse 服务器分配的内存，以字节为单位。 || `self_hosted_clickhouseasyncmetrics_maxpartcountforpartition` |仪表|所有分区中活动部件数量最多。 ClickHouse 会限制插入，然后在插入增长时拒绝插入。 |
| `self_hosted_clickhouseasyncmetrics_disktotal_default` |仪表|默认磁盘的总大小（以字节为单位）。 |
| `self_hosted_clickhouseasyncmetrics_diskused_default` |仪表|默认磁盘上的已用空间（以字节为单位）。 |
| `self_hosted_clickhouseasyncmetrics_diskavailable_default` |仪表|默认磁盘上的可用空间（以字节为单位）。 |
| `self_hosted_clickhouseasyncmetrics_cgroupmemoryused` |仪表| ClickHouse 容器的 cgroup 使用的内存（以字节为单位）。 |
| `self_hosted_clickhouseasyncmetrics_cgroupmemorytotal` |仪表| ClickHouse 容器的 cgroup 的内存限制（以字节为单位）。 |
| `self_hosted_clickhouseasyncmetrics_osmemorytotal` |仪表|主机的总内存（以字节为单位）。 |
| `self_hosted_clickhouseasyncmetrics_replicasmaxqueuesize` |仪表|跨复制表的最大复制队列。 |
| `self_hosted_clickhouseasyncmetrics_replicasmaxabsolutedelay` |仪表|复制表之间的最大复制延迟（以秒为单位）。 |

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-host-telemetry-metrics.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。