<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Monitor self-hosted LangSmith with Datadog or Grafana | https://docs.langchain.com/langsmith/self-host-observability-dashboards -->

# 使用 Datadog 或 Grafana 监控自托管 LangSmith

使用 Prometheus 将 API 运行状况、摄取、自动化规则、SmithDB 和沙箱的仪表板导入 Datadog 或 Grafana。

LangChain 提供预构建的仪表板定义，用于绘制您自己的 Datadog 组织或 Grafana 实例中自托管 LangSmith 安装的运行状况。导入它们以观察 API 错误、摄取积压以及存储和沙箱主机以及基础设施的其余部分。

从**实例生命周期**开始检查 API 是否正常响应以及工作人员是否跟上传入的任务。使用 **SmithDB 和 Sandboxes** 仪表板来调查存储或沙箱主机问题。如果您不运行外部监控系统，请使用[built-in observability](/langsmith/self-host-instance-health)。

|仪表板 |数据狗 | Grafana 与 Prometheus |
| - | - | - |
| [Instance vitals](#instance-vitals) | [Datadog JSON](/langsmith/instance-vitals-datadog.json) | [Grafana JSON](/langsmith/instance-vitals-grafana.json) |
| [SmithDB and Sandboxes](#smithdb-and-sandboxes) | [Datadog JSON](https://github.com/langchain-ai/helm/blob/main/charts/langsmith/examples/langsmith-observability/datadog-dashboard.json) | [Grafana JSON](https://github.com/langchain-ai/helm/blob/main/charts/langsmith/examples/langsmith-observability/grafana-dashboard.json) |

这些文件包含查询，而不是遥测数据。您需要获得配置集合和导入仪表板的权限。将指标端点保持私有。备份您计划替换的任何仪表板，因为将 JSON 导入现有 Datadog 仪表板会覆盖其内容。

## 实例生命体征Datadog 和 Grafana 共享九个 API 健康状况、摄取和自动化图表。 Grafana 还包括 11 个可扩展行，用于故障排除。

对于九个概览图表，在两个服务上为每个 Pod 抓取一次 `/metrics` ：

* **后端**位于端口 `1984`：API 和自动化指标。
* **端口 `1986` 上的平台后端**：摄取队列指标。

如果您已经收集了这些指标，请重复使用这些目标。

> [选项卡] 数据狗
>
> 1. 使用 Datadog Agent 的 [OpenMetrics integration](https://docs.datadoghq.com/integrations/openmetrics/) 和 `openmetrics_endpoint` 并且没有度量命名空间前缀。从后端收集`langsmith_http_responses`、`langsmith_http_requests_latency_seconds`、`langsmith_saq_queue_.*`，从平台后端收集`langsmith_asynq_.*`。
> 2. 后台检查设置`histogram_buckets_as_distributions: true`。在 Datadog 中启用延迟分布的百分位数聚合来查询 p95。 Datadog Agent v7.32.0 及更高版本匹配不带 `_total` 后缀并附加 `.count` 的计数器。检查响应计数器是否显示为 `langsmith_http_responses.count`。
> 3. 创建仪表板并导入实例 Vitals Datadog JSON。选择一个 **集群** (`kube_cluster_name`) 和 **命名空间** (`kube_namespace`)。如果您的标签不同，请编辑仪表板变量以匹配。> [标签] Grafana
>
> 1. 使用[Prometheus scrape configuration](/langsmith/export-backend#metrics)。保留 `namespace`、`service` 和 `pod` 标签和延迟直方图桶。
> 2. 在 Grafana 中，选择 **仪表板** > **新建** > **导入**，上传实例 Vitals Grafana JSON，然后选择 **导入**。
> 3. 为一次安装选择 **Prometheus** 数据源和 **Namespace**。如果多个集群在该数据源中共享相同的命名空间，请在比较值之前向每个查询添加集群筛选器。
> 4. 将 **后端服务** 设置为端口 `1984` 上后端的确切 Kubernetes 服务名称。默认为`langsmith-backend`。

比较同一时间间隔内的概览图。例如，如果跟踪到达较晚，但 API 延迟仍然较低，请检查摄取任务是否等待更长时间或正在重试。

|面积 |检查什么 |
| - | - |
|应用程序接口 |比较相同时间间隔内的每秒响应、每秒 HTTP 5xx 响应和 p95 请求延迟。 |
|食入|将挂起任务与最旧的挂起任务的期限进行比较。重试时年龄会重置，因此还要检查[tasks awaiting retry](/langsmith/self-host-smithdb-metrics#langsmith_asynq_ingestion_queue_retry)。 |
|自动化|比较等待作业和运行作业。预定的工作稍后到期。如果积压持续增加，请检查[automation rules metrics](/langsmith/self-host-run-rules-metrics)。 |每个副本报告相同的队列深度。仪表板采用跨副本的最大值，而不是添加值。

### 调查 Grafana 中的问题

折叠**概述**以查看其他行，然后展开您要研究的组件所在的行。例如，如果 API 延迟增加，请展开 **Application** 以按路由检查流量，并展开 **Kubernetes** 以按 pod 检查 CPU 和内存。

每个查询均按 `namespace` 进行过滤。对于外部服务，使用它们所服务的安装的命名空间来标记指标，或调整查询以匹配您的标签。如果 Prometheus 没有匹配的系列，面板将显示**无数据**。

|行|公制来源 |
| - | - |
|应用程序和工人|后端和平台后端目标概述|
|普罗米修斯|抓取带有 `service` 标签的目标的运行状况指标 |
|库伯内特 | `kube-state-metrics` 和 kubelet 的 cAdvisor 指标 |
| PostgreSQL 和 Redis |分别为`postgres_exporter` 和`redis_exporter` |
|点击屋 |本机 ClickHouse 指标、配置文件事件和异步指标 |
| SmithDB 和迁移 | [SmithDB services](#smithdb) 及其运行时的迁移过程 |
|入口 | `ingress-nginx` 控制器指标 |
|沙箱 | [Sandbox host metrics](#sandboxes) |

## SmithDB 和沙箱从 Helm 存储库下载 [collection examples](https://github.com/langchain-ai/helm/tree/main/charts/langsmith/examples/langsmith-observability)，而不是图表存档。仅配置您运行的组件，然后从上表中导入相应的仪表板。每个组件都有自己的选项卡。

Grafana 需要版本 13 或更高版本才能使用选项卡式仪表板。对于旧版本，请使用[standalone SmithDB dashboard in Classic format](https://github.com/langchain-ai/helm/blob/main/charts/langsmith/examples/langsmith-observability/components/smithdb/grafana.json)。

### 史密斯数据库

关注[Configure SmithDB observability](/langsmith/self-host-smithdb-observability)。在 `components/smithdb/` 下，将 `datadog-values.yaml` 或 `prometheus-values.yaml` 合并到您的 Helm 值中。这些示例还从摄取队列和平台后端收集摄取指标。避免对同一目标刮擦两次。

Grafana 使用原始的 Prometheus 名称。 Datadog 期望 SmithDB 指标使用 `smithdb.` 前缀，错误日志使用 `service:smithdb*`。如需解释图表的帮助，请参阅[Essential SmithDB metrics](/langsmith/self-host-smithdb-metrics)。

> [accordion] 在 Datadog 中使用不同的 SmithDB 前缀
>
> 从 Helm 存储库本地副本的根目录中，重新生成仪表板以匹配您的 OpenMetrics 命名空间。例如，对于 `namespace: custom_smithdb`，包括尾随点：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> python3 charts/langsmith/examples/langsmith-observability/generate_dashboards.py \
>   --smithdb-metrics-prefix custom_smithdb.
> ```
>
> 对于空命名空间，传递 `--smithdb-metrics-prefix ''`。生成器不会更改收集设置、日志过滤器或`langsmith_*`查询。

### 沙箱使用 `sandbox-host` Firecracker 运行时。允许收集器到达私有节点网络上的端口`19190`。使用节点防火墙规则限制访问，并保持收集器对专用沙箱节点的容忍度。

> [!警告]
>
> 更改主机 Pod 注释或挂载选项会滚动沙箱主机并暂停正在运行的沙箱。在维护时段内安排这些更改。

> [选项卡] 数据狗
>
> 1. 将 Agent 7.36 或更高版本与 Kubernetes 自动发现结合使用。检查您的图表是否支持`sandboxes.sandboxHost.deployment.podAnnotations`。
> 2. 将 `components/sandboxes/datadog-values.yaml` 合并到您的 Helm 值中。将现有检查合并到同一注释中，因为 Helm 会替换整个字符串。保留平均持续时间的直方图总和和计数。
> 3. 将这些值应用于您当前的图表版本。检查Agent的抓取状态并在Datadog中查找`langsmith_sandbox_host_live_sandboxes`。
> 4. 选择 **env**、**cluster** 和 **namespace**。集群选择器对 SmithDB 使用 `cluster_name`，主机查询使用 `kube_cluster_name`。匹配标签之间的值。如果仅存在`kube_cluster_name`，则将其用于选择器。> [标签] Grafana
>
> 1. 将 `components/sandboxes/prometheus/host-scrape.yaml` 合并到 Prometheus `scrape_configs` 中，而不是 Helm 值中。替换命名空间和集群占位符。检查您的 Prometheus 版本是否支持 `scrape_protocols`。
> 2. 验证每台主机都有一个健康的目标并导出`langsmith_sandbox_host_live_sandboxes`。
> 3. 为两个选项卡选择 **数据源** 和 **命名空间**。如果 SmithDB 和 Sandbox 单独运行，请包括两个命名空间。 **沙盒集群** 仅过滤“沙盒”选项卡。

在将就绪主机与所需副本进行比较之前，选择一个沙箱池。所需计数仅在自动缩放运行时更新。主机持续时间面板显示平均值，而不是百分位数。> [accordion] 添加 JuiceFS、API 或存储桶指标
>
> * **JuiceFS**：挂载监听器默认为环回。在抓取之前验证对端口`9567`的私有访问。在 Datadog 中，使用 `datadog-juicefs-values.yaml` 代替仅主机文件。在 Prometheus 中，在主机作业旁边添加 `juicefs-scrape.yaml`。
> * **API（仅限 Datadog）**：[Export service traces](/langsmith/export-backend#traces)，选择 `api_service` 和 `env` 之一，并验证 `trace.http.request` 指标名称。 APM 错误和 HTTP 5xx 响应测量不同的事件。
> * **存储桶存储（仅限 Datadog）**：启用 AWS 或 GCP 集成并选择带有 `s3_bucket` 或 `gcs_bucket` 的 JuiceFS 存储桶。逻辑文件系统大小可能与物理存储桶使用情况不同。

> [accordion] 预览 Datadog Sandboxes 选项卡
>
> ![Datadog deployment filters and sandbox boot charts](https://mintcdn.com/langchain-5e9cc07a/m7kBkYmNUWbh4aBg/images/sandbox-dashboard-datadog-overview.png?fit=max\&auto=format\&n=m7kBkYmNUWbh4aBg\&q=85\&s=fd4fc7074e51092bde0dae9bf59af38e)
>
> ![Sandbox API requests by status, latency percentiles, and endpoint rankings](https://mintcdn.com/langchain-5e9cc07a/m7kBkYmNUWbh4aBg/images/sandbox-dashboard-api.png?fit=max\&auto=format\&n=m7kBkYmNUWbh4aBg\&q=85\&s=8a4c4f3d9438babf0126163434c7fa9e)
>
> ![Sandbox operation errors, rates, and creation duration by outcome and stage](https://mintcdn.com/langchain-5e9cc07a/m7kBkYmNUWbh4aBg/images/sandbox-dashboard-lifecycle.png?fit=max\&auto=format\&n=m7kBkYmNUWbh4aBg\&q=85\&s=d6b1e082b6bfd9afa22e0f11e6da240b)

> [手风琴] 预览 Grafana Sandboxes 选项卡
>
> ![Grafana data source and namespace selectors with sample sandbox host metrics](https://mintcdn.com/langchain-5e9cc07a/m7kBkYmNUWbh4aBg/images/sandbox-dashboard-grafana-overview.png?fit=max\&auto=format\&n=m7kBkYmNUWbh4aBg\&q=85\&s=fff175f785cfe9ae664480a12dd770a9)

## 解决丢失数据的问题

空图表并不意味着零。检查目标运行状况，然后查询没有仪表板过滤器的仪表。如果出现数据，请将标签或标签与选定的过滤器进行比较。如果只有延迟图表为空，请检查 Prometheus 中的直方图桶或 Datadog 中的百分位聚合。在第一次失败之前，错误计数器可能不存在。如果进程在下一次抓取之前退出，请检查其日志以查找收集器错过的错误。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-host-observability-dashboards.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。