<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Export LangSmith telemetry to your observability backend | https://docs.langchain.com/langsmith/export-backend -->

# 将 LangSmith 遥测数据导出到您的可观测性后端

从 Kubernetes 上的自托管 LangSmith 收集指标、日志和跟踪，并使用 OpenTelemetry 将它们发送到您的监控后端。

自托管 LangSmith 服务公开 [metrics](#metrics)、写入 [logs](#logs)，并可选择将 [traces](#traces) 发送到收集器。使用 Kubernetes 监控堆栈来保留这些数据、构建仪表板并设置警报。要在没有收集器的情况下检查实例运行状况，请使用 [built-in observability](/langsmith/self-host-instance-health)。

> [!注意]
>
> 此页面涵盖有关 LangSmith 自身服务的遥测。要使用 OpenTelemetry 跟踪您自己的应用程序，请参阅 [Trace with OpenTelemetry](/langsmith/trace-with-opentelemetry)。

## 配置你的收集器

这些示例使用 [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/configuration/) Contrib 发行版。他们假设 Helm 版本和命名空间都命名为 `langsmith`。替换这些名称以匹配您的安装。将指标端点和收集器侦听器保持私有。

要收集您需要的信号：1. 运行一个网关收集器来抓取指标并接收跟踪。抓取相同目标的多个副本会产生重复的样本。
2. 如果收集容器日志，请在每个节点上作为 DaemonSet 运行收集器。如果您的集群已使用 [Fluent Bit](https://docs.fluentbit.io/manual/pipeline/inputs/tail)、[Datadog](https://docs.datadoghq.com/containers/kubernetes/log/?tab=datadogoperator) 或其他代理转发容器日志，请跳过此步骤。
3. 将以下相关示例合并到每个收集器的配置中，而不是您的 LangSmith Helm 值。将此导出器添加到每个收集器，并将端点替换为后端的 OTLP HTTP 基本 URL。根据后端要求配置身份验证。

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
exporters:
  otlp_http:
    endpoint: https://example.com:4318
```

老收藏家可能需要`otlphttp`和`filelog`而不是`otlp_http`和`file_log`。在 `service.pipelines` 中使用与 `exporters` 和 `receivers` 中相同的名称。如果您组合示例，请合并 `receivers` 和 `service.pipelines` 键，而不是替换它们。

## 指标

LangSmith 服务在 `/metrics` 公开 Prometheus 指标。抓取 Kubernetes 服务后面的每个 Pod，以便从每个副本收集样本。该表列出了示例版本的默认服务名称和端口。|组件|服务 |港口|
| - | - | - |
|后端| `langsmith-backend` | `1984` |
|平台后台| `langsmith-platform-backend` | `1986` |
|游乐场| `langsmith-playground` | `1988` |
|独立主机后端| `langsmith-host-backend` | `1985` |
|集群内ClickHouse | `langsmith-clickhouse` | `9363` |

当`hostBackend.topology`为`unified`（默认）时，主机后端Service路由到后端Pod。下面的`drop`规则会跳过那些重复的目标。使用 `cluster`，该作业会抓取单独的主机后端 Pod。

授予网关的服务帐户`get`、`list`和`watch`对LangSmith命名空间中的pod、Services和EndpointSlices的权限。将此配置添加到网关。如果您已经运行 Prometheus，请仅使用 Prometheus 配置中的 `scrape_configs` 部分。

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
receivers:
  prometheus:
    config:
      scrape_configs:
        - job_name: langsmith-services
          metrics_path: /metrics
          scrape_interval: 15s
          kubernetes_sd_configs:
            - role: endpointslice
              namespaces:
                names: [langsmith]
          relabel_configs:
            - source_labels: [__meta_kubernetes_service_name]
              regex: 'langsmith-(backend|platform-backend|playground|host-backend|clickhouse)'
              action: keep
            - source_labels: [__meta_kubernetes_endpointslice_port_name]
              regex: 'backend|platform|playground|host-backend|metrics'
              action: keep
            - source_labels: [__meta_kubernetes_service_name, __meta_kubernetes_pod_label_app_kubernetes_io_component]
              regex: 'langsmith-host-backend;langsmith-backend'
              action: drop
            - source_labels: [__meta_kubernetes_namespace]
              target_label: namespace
            - source_labels: [__meta_kubernetes_service_name]
              target_label: service
            - source_labels: [__meta_kubernetes_pod_name]
              target_label: pod
service:
  pipelines:
    metrics:
      receivers: [prometheus]
      exporters: [otlp_http]
```

检查每个预期的 Pod 是否显示为健康的抓取目标。当您查询后端时，请使用`/metrics`上的名称。 [telemetry metrics reference](/langsmith/self-host-telemetry-metrics) 列出了LangSmith 向 LangChain 报告的名称，这些名称可能与本地名称不同。

### 收集额外指标

抓取作业仅涵盖表中的服务。单独配置其他目标：* **SmithDB 和摄取工作人员**：按照 [Configure SmithDB observability](/langsmith/self-host-smithdb-observability#metrics) 获取组件端口和 pod 注释。
* **自动化规则**：后端已经公开了队列深度。对于worker指标，启用[queue metrics endpoint](/langsmith/self-host-run-rules-metrics)并直接抓取worker pod。
* **沙箱主机**：使用[Datadog and Grafana dashboards](/langsmith/self-host-observability-dashboards)的集合示例。
* **PostgreSQL 和 Redis**：对集群内 [PostgreSQL](https://github.com/prometheus-community/helm-charts/tree/main/charts/prometheus-postgres-exporter) 和 [Redis](https://github.com/prometheus-community/helm-charts/tree/main/charts/prometheus-redis-exporter) 使用 Prometheus 导出器。对于外部数据库，请使用提供商的监控工具。
* **前端**：默认的 NGINX 配置仅允许从本地主机访问 `/nginx_status`。在前端 Pod 中运行 [NGINX exporter](https://github.com/prometheus-community/helm-charts/tree/main/charts/prometheus-nginx-exporter)，而不是抓取前端服务。

## 日志

Kubernetes 将容器输出写入每个节点上的日志文件。要收集新条目，请将节点的 `/var/log/pods` 目录以只读方式挂载到 DaemonSet 中的同一路径。在单独的命名空间中运行收集器，这样它就不会摄取自己的日志。

此 [file log receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/filelogreceiver) 读取 `langsmith` 命名空间中的所有 Pod。如果其他应用程序共享命名空间，请缩小文件模式。

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
receivers:
  file_log:
    include: [/var/log/pods/langsmith_*/*/*.log]
    include_file_path: true
    start_at: end
    operators:
      - type: container
service:
  pipelines:
    logs:
      receivers: [file_log]
      exporters: [otlp_http]
```

收集器启动后，检查后端中是否有新的日志条目。如果某个节点缺少日志，请检查收集器 Pod 是否在该节点运行并且可以读取已安装的文件。

## 痕迹服务跟踪默认关闭。在更新 LangSmith 之前，在网关上启用 OpenTelemetry Protocol (OTLP) 接收器。使用 gRPC 从所有服务收集跟踪，因为 [SmithDB](/langsmith/self-host-smithdb-observability#logs-and-traces) 仅支持 gRPC。

将此配置添加到网关并通过其内部 Kubernetes 服务公开端口 `4317`：

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
service:
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [otlp_http]
```

要也通过 OTLP 接收日志，请使用 `receivers: [otlp]` 和 `exporters: [otlp_http]` 在网关上添加`logs` 管道。

将以下内容合并到您的 **LangSmith Helm 值**中。将 `<collector-service>` 和 `<namespace>` 替换为网关服务名称和命名空间。此示例在集群内使用纯文本 gRPC。如果您的接收器使用 TLS，请保留默认值 `useTls: true`。

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
config:
  observability:
    tracing:
      enabled: true
      endpoint: "<collector-service>.<namespace>.svc.cluster.local:4317"
      useTls: false
      env: "ls_self_hosted"
      exporter: "grpc"
```

[Apply your Helm values](/langsmith/self-host-upgrades)，然后在LangSmith中打开一个项目。检查您的后端是否有新的服务范围。如果没有到达，请检查协议、端口和 TLS 设置是否与网关接收器匹配。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/export-backend.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。