<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Essential automation rules metrics | https://docs.langchain.com/langsmith/self-host-run-rules-metrics -->

# 基本自动化规则指标

在自托管 LangSmith 上监控的自动化规则指标、它们测量的内容以及如何使用它们。

`queue` 部署运行[automation rules](/langsmith/rules)。要启用其 Prometheus 端点，请将 Helm 值 `queue.deployment.extraEnv` 中的 `SAQ_METRICS_PORT` 设置为正端口号，例如 `9090`。默认值为`0`，它禁用端点。 Helm 图表不会为 `queue` 创建服务，因此将收集器配置为直接在 `queue` Pod 上抓取该端口上的 `/metrics`。

后端 API 自行提供三个队列深度测量器 `/metrics`。对于后端端点和一般导出配置，请参阅[Export LangSmith telemetry to your observability backend](/langsmith/export-backend)。

名称与`/metrics` 上显示的名称相同。如果您的收集器添加了命名空间或前缀，请进行相应调整。 [telemetry metrics list](/langsmith/self-host-telemetry-metrics) 显示带有 `self_hosted_` 前缀的相同指标，即您的实例导出到 LangChain 的名称。

有关选项卡式 Datadog 和 Grafana 仪表板及其收集要求，请参阅 [Monitor self-hosted LangSmith with Datadog or Grafana](/langsmith/self-host-observability-dashboards)。> [!注意]
>
> 此页面涵盖规则工作线程发出的指标。还可以从基础设施监控中监控这些信号：
>
> * Kubernetes：OOM 终止、容器重新启动以及 CPU 和内存对 `queue` Pod 的限制。
> * Redis：内存使用超出其限制，并逐出键。规则队列和跳过规则的书签位于 Redis 中。

## 调度程序

调度程序每分钟将每个到期的规则窗口的一个作业排队。三个 `langsmith_saq_queue_*` 计量器对这些作业进行计数，并由后端 API 提供服务，而不是 `queue` 部署。每个后端 pod 都会报告整个队列的相同值。

|公制|描述 |
| - | - |
| [⟦T14⟧](#langsmith_run_rules_bookmark_write_failures_total) | Redis 写入跳过的规则书签失败。 |
| [⟦T15⟧](#langsmith_saq_queue_queued) |规则等待工人的作业。 |
| [⟦T16⟧](#langsmith_saq_queue_active) |规则工作人员现在正在运行的作业。 |
| [⟦T17⟧](#langsmith_saq_queue_scheduled) |规则稍后安排的作业。 |

### `langsmith_run_rules_bookmark_write_failures_total`

*柜台*

写入跳过规则的书签时，Redis 管道失败。发生故障后，调度程序会将该批次和其余的刻度书签写入 PostgreSQL，从而保留规则进度。每个调度程序滴答计数最多添加一个计数器。非零速率表明 Redis 存在问题并添加 PostgreSQL 写入。查询：使用跨 Pod 求和的速率。

### `langsmith_saq_queue_queued`

*仪表*

规则等待工人的作业。在流量稳定的情况下持续增长是规则工作人员跟不上的第一个迹象。使用`langsmith_run_rules_window_lag_seconds`确认，然后添加`queue`副本。

查询：按 `queue_name="rules"` 过滤。在 pod 之间使用 max，而不是 sum。

### `langsmith_saq_queue_active`

*仪表*

规则工作人员现在正在运行的作业。

查询：按`queue_name="rules"`过滤。在 pod 之间使用 max，而不是 sum。

### `langsmith_saq_queue_scheduled`

*仪表*

规则稍后安排的作业。

查询：按`queue_name="rules"`过滤。在 pod 之间使用 max，而不是 sum。

## 工人

尝试是将规则应用于部分或全部窗口的一项作业。一个窗口可以执行多个作业，每次重试都算作一次单独的尝试。以下指标遵循从窗口滞后和单元拾取延迟到操作结果和总体结果的尝试。 `applier_*` 指标描述了每次尝试期间运行的操作。请参阅 [Labels](#labels) 了解每个指标声明的标签。|公制|描述 |
| - | - |
| [⟦T28⟧](#langsmith_run_rules_window_lag_seconds) |从窗口结束到实时尝试开始的时间。 |
| [⟦T29⟧](#langsmith_run_rules_run_pickup_latency_seconds) |从运行、线程或轨迹符合条件到规则选取它的时间。 |
| [⟦T30⟧](#langsmith_run_rules_applier_runs_processed_total) |每个动作，它被传递了多少个单位。 |
| [⟦T31⟧](#langsmith_run_rules_applier_run_outcomes_total) |每个操作，每个单位返回一个结果，按成功或错误划分。 |
| [⟦T32⟧](#langsmith_run_rules_applier_results_total) |尝试期间运行的每个操作进行一次计数，并标有该操作的结果。 |
| [⟦T33⟧](#langsmith_run_rules_applier_duration_seconds) |一次尝试期间一项操作所花费的时间。 |
| [⟦T34⟧](#langsmith_run_rules_apply_run_rule_results_total) |每次尝试计数一次，并标有结果。 |
| [⟦T35⟧](#langsmith_run_rules_apply_run_rule_duration_seconds) |一次尝试从工作开始到结果所花费的时间。 |

### `langsmith_run_rules_window_lag_seconds`

*直方图*

从窗口结束到实时尝试开始的时间。暂停后追赶的规则会落后几个小时而不被卡住。在流量稳定的情况下滞后增加意味着规则落后了。回填不包括在内。

查询：最高桶为86400s。跨 pod 使用 max。

### `langsmith_run_rules_run_pickup_latency_seconds`

*直方图*

从运行、线程或轨迹符合条件到规则选取它的时间。对于线程或轨迹，项目的空闲窗口被排除。回填不包括在内。查询：最高桶为86400s。按 `unit_kind` 和 `source` 拆分以查找慢动作类型。

### `langsmith_run_rules_applier_runs_processed_total`

*柜台*

每个动作，它被传递了多少个单位。根据规则的 `unit_kind`，一个单元是一次运行、一条线程或一条轨迹。包含两个超过 50 个单元的操作的规则相加为 100。

查询：使用跨 Pod 求和的速率。按 `source` 拆分以查看哪种操作类型起作用。

### `langsmith_run_rules_applier_run_outcomes_total`

*柜台*

每个操作，每个单位返回一个结果，按成功或错误划分。一个动作可以接收一个单元而不返回它的结果。 `result="error"` 表示该操作报告了该单元的错误。该指标无法识别原因。 `outcome`标签具有与`result`相同的值。

查询：使用跨 Pod 求和的速率。按 `source` 和 `result` 拆分。

### `langsmith_run_rules_applier_results_total`

*柜台*

尝试期间运行的每个操作计数一次，并标有其 `result`：`success`、`error` 或 `skipped`。如果一次尝试同时运行评估器和 Webhook，则会添加两个计数，每个操作一个。重试会为其再次运行的每个操作添加计数。 `result="error"` 表示该尝试期间操作失败。 `result="success"` 每 `source` 的份额就是该操作类型的成功率。查询：使用跨 Pod 求和的速率。按 `source` 和 `result` 拆分。

### `langsmith_run_rules_applier_duration_seconds`

*直方图*

一次尝试期间一项操作所花费的时间。上升 1 `source` 指向该操作的模型或端点。所有积分都在上升。

查询：最高桶为600s。按 `source` 拆分。

### `langsmith_run_rules_apply_run_rule_results_total`

*柜台*

每次尝试计数一次，并标有其结果：`success`、`skipped` 或 `error`。窗口的每次重试都会增加另一个计数。运行到达时的比率为零意味着工作人员没有记录尝试。在 `result="error"` 上，`fault="user"` 表示您需要采取行动，例如修复规则的配置或提高工作区使用限制，`fault="system"` 表示LangSmith 问题。 LangSmith 可以在 `transient_error` 之后重试窗口，但不能在 `permanent_error` 之后重试窗口。

查询：使用跨 Pod 求和的速率。按 `result` 拆分，然后按 `error_type` 和 `fault` 进行错误拆分。在 `pointer_type="live"` 上过滤以排除回填物。

### `langsmith_run_rules_apply_run_rule_duration_seconds`

*直方图*

一次尝试从工作开始到结果所花费的时间。持续时间增加可能表明存在容量问题或缓慢的依赖性。要比较操作类型，请改用 `langsmith_run_rules_applier_duration_seconds`。

查询：最高存储桶为 600 秒，因此百分位数不显示更长的尝试。按 `result` 拆分。

## 具体应用程序类型只有自定义代码评估程序才会记录自己的指标。上面的`applier_*`指标涵盖了其他操作类型。

|公制|描述 |
| - | - |
| [⟦T79⟧](#langsmith_run_rules_code_evaluator_missing_at_dispatch_total) |代码评估器规则在没有代码的情况下到达调度。 |
| [⟦T80⟧](#langsmith_run_rules_code_evaluator_feedback_truncated_total) |其反馈获取达到行限制的代码评估器应用程序。 |
| [⟦T81⟧](#langsmith_run_rules_code_evaluator_result_failures_total) |代码评估器结果未成功。 |

### `langsmith_run_rules_code_evaluator_missing_at_dispatch_total`

*柜台*

代码评估器规则在没有代码的情况下到达调度。 `result="error"` 是一个评估器没有代码的规则。 `result="success"` 是加载较晚的代码。

查询：使用跨 Pod 求和的速率。

### `langsmith_run_rules_code_evaluator_feedback_truncated_total`

*柜台*

其反馈获取达到行限制的代码评估器应用程序，因此评估器有效负载中遗漏了一些反馈。

查询：使用跨 Pod 求和的速率。

### `langsmith_run_rules_code_evaluator_result_failures_total`

*柜台*

未成功的代码评估器结果（例如沙箱超时）将被写入错误反馈而不是分数。

查询：使用跨 Pod 求和的速率。按`status`分割。

## 标签

**Worker** 表和 `langsmith_run_rules_code_evaluator_missing_at_dispatch_total` 中的所有指标都声明 `source`、`unit_kind`、`pointer_type` 和 `rule_owner`。其他标签取决于指标。以下名称省略了 `langsmith_run_rules_` 前缀：* `apply_run_rule_*`、`applier_results_total`、`applier_duration_seconds` 和 `code_evaluator_missing_at_dispatch_total` 还声明 `result`、`error_type` 和 `fault`。
* `applier_run_outcomes_total` 还声明 `result` 和 `outcome`。
* `window_lag_seconds`、`run_pickup_latency_seconds` 和 `applier_runs_processed_total` 未声明任何附加标签。

`bookmark_write_failures_total`和`code_evaluator_feedback_truncated_total`没有标签。 `code_evaluator_result_failures_total` 只有`status`。队列深度计量器使用`queue_name`来识别队列。

|标签|价值观 |
| - | - |
| `source` | `orchestration` 于 `window_lag_seconds`。在 `apply_run_rule_*`、`orchestration` 上，表示成功和跳过的尝试以及操作之外的错误。操作引发的错误携带该操作的应用程序类，使用限制错误携带`usage_limit`。在 `run_pickup_latency_seconds` 和 `applier_*` 上，操作的应用程序类：`OnlineEvaluatorRuleApplier`、`TrajectoryEvaluatorRuleApplier`、`CustomCodeRuleApplier`、`SandboxCodeRuleApplier`、`WebhookRuleApplier`、`AddToDatasetRuleApplier`、`AddToAnnotationQueueRuleApplier`、 `AlertRuleApplier`，或`ExtendOnlyRuleApplier`。在 `code_evaluator_missing_at_dispatch_total`、`CustomCodeRuleApplier` 或 `SandboxCodeRuleApplier`。 |
| `result` | `success`、`skipped` 或 `error`。在`apply_run_rule_*`上，这是尝试结果。在`applier_results_total`和`applier_duration_seconds`上，它是动作结果。 |
| `outcome` |在 `applier_run_outcomes_total` 上，每单位结果。它与该指标上的 `result` 匹配。 |
| `status` |在 `code_evaluator_result_failures_total` 上，代码评估器结果状态。 |
| `error_type` | `permanent_error`、`transient_error` 或 `usage_limit_error`。空谈成功并跳过结果。在 `applier_*` 上，当动作报告 `result="error"` 而不加注时，也为空。 || `fault` | `user` 当您需要采取行动时，例如针对规则的配置或工作区使用限制。 `system` 解决LangSmith 问题。只要 `error_type` 为空，就为空。 |
| `unit_kind` | `run`、`thread` 或 `trajectory`。 |
| `pointer_type` | `live` 或 `backfill`。规则窗口外为空，例如游乐场评估。回填是对过去痕迹的一次性追赶。阅读实时健康状况并将其过滤掉。 |
| `rule_owner` | `unspecified` 除非LangSmith 代表您创建规则。 |

直方图通过 Prometheus 存储桶导出。如果您的收集器将它们转换为分布（如 Datadog OpenMetrics 检查那样），请从分布而不是从 `_bucket` 系列查询百分位数。

## 条款|术语 |意义|
| - | - |
|尝试|将规则应用于部分或全部运行、线程或轨迹窗口的一项作业。每次重试都算作一次单独的尝试。 |
|行动|规则应用于窗口的匹配单元的操作，例如求值器或 Webhook。在操作指标上，`source`携带应用程序类。 |
|单位|规则处理的一次运行、线程或轨迹。 `unit_kind` 标签命名了其中的名称。 |
|回填|一次性追赶过去的痕迹。仅当您创建具有回填开始日期的规则时，它才会启动。 |

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-host-run-rules-metrics.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。