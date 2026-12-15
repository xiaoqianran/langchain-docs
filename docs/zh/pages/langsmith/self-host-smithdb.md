<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Enable SmithDB on self-hosted LangSmith | https://docs.langchain.com/langsmith/self-host-smithdb -->

# 在自托管 LangSmith 上启用 SmithDB

在自托管 LangSmith Kubernetes 安装上与 ClickHouse 一起运行 SmithDB。

> [!注意]
>
> SmithDB 是一个用于自托管 LangSmith 的可选数据存储。 ClickHouse 在 LangSmith 0.16 上是必需的，并且在 0.17 上保持默认值。要从现有安装中删除 ClickHouse，请按照 [Decommission ClickHouse](/langsmith/self-host-smithdb-decommission-clickhouse) 操作。最低 LangSmith 版本取决于您的云。参见[Cloud support](#cloud-support)。

SmithDB 是专为代理跟踪数据而构建的列式数据存储：深度嵌套的跨度、多模式内容以及保持打开状态数小时的跨度。它通过每个 Pod 磁盘缓存将持久数据保存在对象存储中，并与现有 ClickHouse 数据存储一起提供 LangSmith 跟踪摄取和查询。

一些 LangSmith 功能，例如轨迹视图、轨迹评估器和过滤器查询语法，需要 SmithDB。参见[SmithDB feature availability](/langsmith/self-host-smithdb-features)。

> [卡][Feature availability](/langsmith/self-host-smithdb-features)
>
> 查看哪些功能需要 SmithDB 以及哪些功能在 ClickHouse 上继续运行。

> [卡][Install SmithDB](/langsmith/self-host-smithdb-install)
>
> 部署基础设施、部署 SmithDB 服务、启用双重摄取并在验证后切换查询。

> [卡][Prepare supporting infrastructure](/langsmith/self-host-smithdb-infrastructure)
>
> 提供专用的PostgreSQL元存储、对象存储和缓存存储。> [卡][Configure for scale](/langsmith/self-host-smithdb-scale)
>
> 选择经过测试的资源层和 SmithDB 工作负载的大小。

> [卡][Configure observability](/langsmith/self-host-smithdb-observability)
>
> 抓取 SmithDB 指标并将日志和跟踪导出到您的堆栈。

> [卡][Migrate historical data](/langsmith/self-host-smithdb-migrate)
>
> 在查询切换之前将 ClickHouse 历史记录回填到 SmithDB 中。

> [卡片][Decommission ClickHouse](/langsmith/self-host-smithdb-decommission-clickhouse)
>
> 停止 ClickHouse 读取，备份其数据，并在 SmithDB 处理所有流量后将其删除。

> [卡][Recommended alerts](/langsmith/self-host-smithdb-alerts)
>
> 创建警报来检测丢失的运行、失败的写入、缓慢的查询和延迟压缩。

> [卡片][Diagnose common issues](/langsmith/self-host-smithdb-common-issues)
>
> 找出问题的原因以及需要更改的内容。

> [卡][Essential SmithDB metrics](/langsmith/self-host-smithdb-metrics)
>
> 每个 SmithDB 组件需要关注的指标以及如何读取它们。

> [卡][Troubleshoot SmithDB](/langsmith/self-host-smithdb-troubleshooting)
>
> 收集上下文、禁用 SmithDB 或安全地重置部署。

## 云支持

您可以在任何受支持的 LangSmith Kubernetes 安装上启用 SmithDB，无论它是全新的还是已经提供流量的。 [Self-host LangSmith on Kubernetes](/langsmith/kubernetes)覆盖底座安装；上面的指南涵盖了 SmithDB 在其之上添加的所有内容。

这些指南中的示例涵盖 AWS、GCP 和 Azure 上的托管 Kubernetes。它们不涵盖自我管理的集群。|云|最低版本 |
| - | - |
| AWS（EKS）| LangSmith 0.16，Helm 图表 `0.16.14` 或更高版本 |
| GCP (GKE) | LangSmith 0.16，Helm 图表 `0.16.14` 或更高版本 |
|天蓝色 (AKS) | LangSmith 0.17 |

## 组件

在默认集群模式下启用 SmithDB 会将以下工作负载添加到您的集群中。三个服务将跟踪数据缓存在磁盘、网络连接卷或本地 SSD 上；另外两个服务很小，并且在通用计算上运行。参见[Cache storage](/langsmith/self-host-smithdb-infrastructure#cache-storage)。要将 SmithDB 作为一个 pod 运行，请参阅 [Choose a deployment mode](/langsmith/self-host-smithdb-scale#choose-a-deployment-mode)。有关每个组件的作用以及它如何与 LangSmith 配合使用，请参阅 [SmithDB architecture](/langsmith/self-host-smithdb-architecture)。

|组件|类型 |磁盘缓存|缩放 |
| - | - | - | - |
|食入|服务 |是的 |卧式|
|查询 |服务 |是的 |卧式|
|压实工|服务 |是的 |卧式|
|压缩调度器|服务 |没有 |单实例 |
|集群管理器|服务 |没有 |单实例 |
|元存储迁移 |工作 |没有 |运行一次 |
|移民|工作，只要你[migrate historical data](/langsmith/self-host-smithdb-migrate) |没有 |并行度|SmithDB 将所有数据保存在对象存储和元存储中。它的 Pod 只保存数据的副本并且正在进行中，因此 Kubernetes 可以替换任何 Pod 而不会丢失数据，并且每个组件在再次启动时会自动恢复。 LangSmith 将写入保留在 Redis 中，直到 SmithDB 确认为止，如果失败则再次发送它们。如果元存储、对象存储或 Redis 不可用，则写入会等待，直到其恢复。长时间中断可能会超出重试限制。

## 存储要求

自托管 LangSmith 安装使用 PostgreSQL 来存储操作数据，使用 Redis 或 Valkey 来进行排队和缓存，以及可选的 blob 存储。当安装运行双重摄取时，跟踪和反馈存在于 ClickHouse、SmithDB 或两者中。 SmithDB 添加了自己的元存储、对象存储和缓存存储。

在 0.17 上，新安装可以运行 SmithDB，无需 ClickHouse；参见[Install without ClickHouse](/langsmith/self-host-smithdb-install#install-without-clickhouse)。从现有安装中停用 ClickHouse 是一个单独的过程；考虑之前请通过[Support Portal](https://support.langchain.com/)联系LangChain。

有关适用于 ClickHouse 和 SmithDB 的 SDK 方法更改，请参阅 [Migrate to SmithDB-backed APIs](/langsmith/smithdb-sdk-migration)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-host-smithdb.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。