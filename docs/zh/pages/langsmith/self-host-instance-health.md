<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Built-in observability | https://docs.langchain.com/langsmith/self-host-instance-health -->

# 内置可观察性

从内置实例设置页面监控自托管 LangSmith 安装，该页面可供实例管理员使用。

内置 **实例** 页面位于 **设置** > **基础设施** > **实例**，绘制了自托管 LangSmith 安装的运行状况图表：[SmithDB](/langsmith/self-host-smithdb)、跟踪摄取和读取、ClickHouse、Redis 和 Postgres。使用它可以在没有外部监控堆栈的情况下检查安装，或下载支持包以支持 LangChain。

数据保留在您的安装中，不会发送到LangChain。对于长期监控和警报，请使用您自己的堆栈与 [observability dashboards](/langsmith/self-host-observability-dashboards)。

> [!注意]
>
> **实例**页面需要Helm图表版本0.18.0（应用程序版本`0.18.2026112100`）或更高版本。

## 访问页面

当这两个条件都成立时，您可以打开该页面：

* Helm 值中的 `config.superAdmins` 列出了您的电子邮件。该图表将此列表作为 `INSTANCE_ADMIN_EMAILS` 传递给 LangSmith。匹配不区分大小写。

  ```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
  config:
    superAdmins:
      - admin@example.com
  ```

* 您在所登录的组织中拥有 `organization:installation-operations:manage` 权限。 [Organization Admin](/langsmith/rbac#organization-admin)和[Organization Operator](/langsmith/rbac#organization-operator)包括它，并且[custom role](/langsmith/rbac#custom-roles)可以授予它。

该页面显示整个安装，而不仅仅是您的组织。每个实例管理员都会看到相同的数据。

## 页面显示的内容使用**服务**来过滤图表并选择时间范围。例如，将过去一小时内的摄取请求率与错误和延迟进行比较。

![Instance page showing SmithDB pod status and ingestion charts for the last hour](https://mintcdn.com/langchain-5e9cc07a/ZY67E9Ub2oaVStSy/images/self-host-instance-ingestion.png?fit=max\&auto=format\&n=ZY67E9Ub2oaVStSy\&q=85\&s=7a5352be7a63069ac325a3ac7ad91629)

图表按服务分组。仅当安装运行该服务并且 LangSmith 在选定的时间范围内为其收集数据时，才会出现一个部分。

|部分|它显示了什么 |
| - | - |
| **史密斯数据库** |统一 SmithDB pod 的请求和内存。它运行的角色在“摄取”、“查询”和“压缩”部分中有自己的图表。 |
| **摄入** |将请求摄取到LangSmith API，并提供速率和延迟。还有在摄取队列中等待的任务，以及 SmithDB 摄取批处理和刷新。 |
| **查询** |跟踪通过 LangSmith API 读取速率和延迟。还有 SmithDB 查询请求、准入队列和查询内存。 |
| **压实** |按级别压缩队列长度和寿命、作业失败和延迟、工作人员容量和存储段。 |
| **协调** | SmithDB 集群管理器的请求、错误、延迟和内存，用于协调其他 SmithDB 服务。 |
| **迁移** | [ClickHouse to SmithDB migration](/langsmith/self-host-smithdb-migrate) 的进度、吞吐量和故障。在迁移 Pod 运行时显示。 || **点击屋** | LangSmith 仍然读取 ClickHouse 的频率，以及是否可以关闭 ClickHouse。参考[Check ClickHouse reads](#check-clickhouse-reads)。 |
| **数据存储** | Redis 命令、连接、拒绝的连接、内存、驱逐和 CPU。 Postgres 将大小和连接估计为 `max_connections` 的份额。 |

标题还显示每个 SmithDB 组件有多少个 pod 已启动。有关图表背后的 SmithDB 指标，请参阅[Essential SmithDB metrics](/langsmith/self-host-smithdb-metrics)。

LangSmith API 图表可与任一存储后端配合使用，因此您可以比较 [migration to SmithDB](/langsmith/self-host-smithdb-migrate) 之前和之后的摄取和读取延迟。

该页面保留最近 7 天的历史记录。

## 检查 ClickHouse 读取情况

在[migration to SmithDB](/langsmith/self-host-smithdb-migrate)之后，**ClickHouse**部分显示何时可以关闭ClickHouse。它从 ClickHouse 查询日志中统计 LangSmith 的 ClickHouse 用户运行的查询。部分标题中的状态徽章报告安装位置：|状态 |意义|
| - | - |
| **ClickHouse 查询仍在进行** | LangSmith仍然查询ClickHouse。首先将**已弃用的 API 使用**设置页面上列出的调用方迁移到 [SmithDB-backed APIs](/langsmith/smithdb-sdk-migration)。 |
| **最后阅读** | ClickHouse 在过去 7 天内被阅读。 |
| **之后可安全关闭** |到目前为止还不到 7 天没有阅读。 |
| **安全关闭** | 7天没有阅读。 |
| **已关闭** | ClickHouse 查询和摄取已关闭。 |
| **未知** | LangSmith 无法检查 ClickHouse。 |

如果徽章显示**查询日志记录已关闭**、**无法读取查询日志**、**查询日志为空**或**某些副本丢失**，则LangSmith无法计算读取次数，并且 7 天的等待将重新开始。页面上的横幅显示了修复程序。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-host-instance-health.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。