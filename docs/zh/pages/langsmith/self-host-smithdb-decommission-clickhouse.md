<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Decommission ClickHouse | https://docs.langchain.com/langsmith/self-host-smithdb-decommission-clickhouse -->

# 停用 ClickHouse

在 SmithDB 处理所有跟踪摄取和查询后，从自托管 LangSmith 安装中删除 ClickHouse。

完成 [Step 6 of Install LangSmith with SmithDB](/langsmith/self-host-smithdb-install#step-6-switch-queries-to-smithdb) 后，请按照本指南进行操作。此时，LangSmith 使用 SmithDB 进行跟踪查询，并且仍然将新跟踪写入 SmithDB 和 ClickHouse。本页涵盖了每次安装所需的[preparation](#prepare-every-deployment)。删除和回滚步骤取决于 ClickHouse 运行的位置，因此[each deployment has its own page](#identify-your-clickhouse-deployment)。

> [!注意]
>
> 如果此页面上有任何内容不清楚，或者您不确定安装是否准备就绪，请在继续之前通过 [Support Portal](https://support.langchain.com/) 联系 LangChain。

在 [BYOC](/langsmith/byoc) 上，LangChain 运行数据平面并为您退役 ClickHouse。完成[SDK and API migration](/langsmith/smithdb-sdk-migration)，然后通过[Support Portal](https://support.langchain.com/)联系LangChain计划搬家。

## 退役如何进行

退役分为四个阶段。每个阶段都比前一个阶段更难撤销。本页的[Steps 1 to 3](#step-1-confirm-the-run-start-time-backfill)涵盖了前两个阶段。从第 4 步开始，[ClickHouse deployment](#identify-your-clickhouse-deployment) 的指南涵盖了最后两个阶段：1. **停止ClickHouse读取**：LangSmith停止查询ClickHouse，但ClickHouse继续运行并接收写入。要撤消此阶段，请将 `clickhouse.query.enabled` 设置回 `true`。
2. **等待7天没有读取**：确认没有任何东西再读取ClickHouse。
3. **禁用ClickHouse**：LangSmith停止写入ClickHouse，因此新的跟踪仅存在于SmithDB中。当 ClickHouse 数据存在时，您可以回滚，但回滚不会将这些跟踪复制到 ClickHouse 中。
4. **删除ClickHouse数据**：回滚窗口结束并且您确认LangSmith可以在没有ClickHouse的情况下工作后，删除ClickHouse数据。这是永久性的，之后您无法回滚。

## 开始之前

在更改任何 ClickHouse 设置之前，请确认以下各项：* **SD​​K 和 API 迁移**：所有客户端，包括 SDK、脚本和直接 API 调用，都是 [migrated](/langsmith/smithdb-sdk-migration) 到 v2 端点。作为组织管理员，打开组织设置，转到 **设置** > **已弃用的 API 使用情况**，并确认它不显示调用者。该报告涵盖了组织中的每个工作空间。如果您的安装有多个组织，请检查每个组织。该报告列出了过去 7 天内看到的呼叫者，因此运行频率较低的作业（例如月度报告）仅在下次运行后出现。
* **LangSmith版本**：安装运行LangSmith 0.18，使用最新的0.18 Helm图表、0.18.34或更高版本进行部署。要升级，请参阅[Upgrade an installation](/langsmith/self-host-upgrades)。 LangSmith 0.19 不支持 ClickHouse，所以在升级到 0.19 之前先在 0.18 上完成删除。
* **SmithDB 切换**：您已完成 [Install LangSmith with SmithDB](/langsmith/self-host-smithdb-install) 到 [Switch queries to SmithDB](/langsmith/self-host-smithdb-install#step-6-switch-queries-to-smithdb)。您的 Helm 值将 `smithdb.langsmith.ingestion.enabled` 和 `smithdb.langsmith.query.enabled` 设置为 `true`，将 `smithdb.langsmith.migration.enabled` 设置为 `false`。
* **历史迁移**：如果您迁移了 ClickHouse 历史记录，迁移作业会报告 Kubernetes 情况`Complete`。参见[Wait for completion](/langsmith/self-host-smithdb-migrate#wait-for-completion)。当您删除 ClickHouse 数据时，由于您没有 [migrate it](/langsmith/self-host-smithdb-migrate) 或迁移未完成而不在 SmithDB 中的历史记录将会丢失。* **SmithDB 监控和运行状况**：[SmithDB dashboards](/langsmith/self-host-observability-dashboards) 和 [recommended alerts](/langsmith/self-host-smithdb-alerts) 已设置。 SmithDB 至少在一个完整的峰值周期内保持健康状态，并且不少于 24 小时：没有触发警报、pod 重新启动或`OOMKilled` 事件。
* **回滚窗口**：决定禁用ClickHouse后保留ClickHouse数据的时间。保存至少 7 天。如果您需要更多时间来确认不再需要 ClickHouse，请选择更长的窗口。

## 准备每个部署

无论您使用哪种 ClickHouse 部署，请在每次安装时完成步骤 1 到 3。 ClickHouse 始终保持运行并接收写入。

如果多个安装共享一个外部或LangSmith管理的 ClickHouse 部署，请在所有安装上完成步骤 1 到 3，然后再在其中任何一个上禁用 ClickHouse。从那时起，这些步骤适用于整个共享部署，即使每个安装都有自己的数据库。

> [!注意]
>
> 如果您使用 [LangSmith-managed ClickHouse](/langsmith/langsmith-managed-clickhouse)，请在 [Step 3](#step-3-wait-for-7-days-with-no-reads) 的 7 天等待期间通过 [Support Portal](https://support.langchain.com/) 联系LangChain 以商定时间表。 LangChain运行ClickHouse服务，因此您可以将其与LangChain一起停用。

### 步骤 1. 确认运行开始时间回填在停止 ClickHouse 读取之前，请确认 SmithDB 已完成构建其运行开始时索引。当请求不包含运行的开始时间时，LangSmith 使用此索引来查找运行。在索引完成之前，这些查找会回退到 ClickHouse，并在 ClickHouse 读取停止后失败。使用 [metastore Secret](/langsmith/self-host-smithdb-infrastructure#metastore-secret) 中的凭据对 SmithDB 元存储 PostgreSQL 数据库运行以下查询：

```sql theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
SELECT completed_at FROM public.lsm_backfill_progress WHERE kind = 'run_start_time';
```

如果查询没有返回行或`NULL`，则回填尚未完成。等待并再次运行查询。在 `completed_at` 返回时间戳之前不要继续。

### 步骤 2. 停止 ClickHouse 读取

在 Helm 值中将 `clickhouse.query.enabled` 设置为 `false` 并应用发布：

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
clickhouse:
  enabled: true
  query:
    enabled: false
```

从此时起，LangSmith不再查询ClickHouse，并且已弃用的端点返回HTTP`501`。 ClickHouse 不断接收写入。要撤消此步骤，请将 `clickhouse.query.enabled` 设置为 `true` 并再次应用释放。

要确认 ClickHouse 读取已关闭，请运行以下命令。将 `LANGSMITH_HOST` 替换为您的 LangSmith 安装的主机名：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -s https://LANGSMITH_HOST/api/v1/info | jq '.instance_flags | {ch_query_enabled, ch_ingestion_enabled, sdb_query_enabled, sdb_ingestion_enabled}'
```

输出必须匹配以下内容：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "ch_query_enabled": false,
  "ch_ingestion_enabled": true,
  "sdb_query_enabled": true,
  "sdb_ingestion_enabled": true
}
```

如果 `ch_query_enabled` 仍为 `true`，请检查 `clickhouse.query.enabled` 是否为 `false` 并且您是否应用了该版本。在输出匹配之前不要继续。### 步骤 3. 等待 7 天，没有任何读数

LangSmith不再查询ClickHouse，但ClickHouse仍然接收写入。如果在此等待期间出现问题，您可以重新打开查询，而不会在 ClickHouse 数据中出现间隙。

转到 **设置** > **基础设施** > **实例**，然后等待 **ClickHouse** 部分显示 **安全关闭**，这意味着 7 天没有 ClickHouse 读取。该页面跟踪每分钟的阅读量。最后一次阅读后，7 天的计数重新开始。您以 ClickHouse 用户 LangSmith 连接运行的手动查询也算作读取并重新启动 7 天，但仅读取 `system` 表的查询除外。

如果出现读数，请选择 **复制读数报告** 以查看其来源。源可以是使用 LangSmith ClickHouse 凭证的另一个工具，或者仍然运行的 [migration](/langsmith/self-host-smithdb-migrate)。停止该工具，或等待迁移完成。如果您无法识别来源，请通过[Support Portal](https://support.langchain.com/)联系LangChain。

7 天的等待不包括运行频率低于每周的作业，例如月度报告。在继续之前，请确保它们自 [Step 2](#step-2-stop-clickhouse-reads) 以来至少运行过一次，且没有 HTTP `501` 错误。**实例**页面仅对实例管理员可用：您的电子邮件必须在 `config.superAdmins` 中列出，并且您需要 `organization:installation-operations:manage` 权限。参见[Access the page](/langsmith/self-host-instance-health#access-the-page)。

如果您无法使用 **Instance** 页面，或者无法查看计数背后的查询，请改为从 LangSmith Helm 图表运行 [⟦T31⟧](https://github.com/langchain-ai/helm/blob/main/charts/langsmith/scripts/get_clickhouse_reads.sh) 脚本。从可以访问 ClickHouse 的主机运行它，用户可以读取 [script guide](https://github.com/langchain-ai/helm/blob/main/charts/langsmith/docs/GET-CLICKHOUSE-READS.md) 中列出的系统表。对于集群内的ClickHouse，首先转发其端口。服务名称以 `-clickhouse` 结尾：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl get service -n NAMESPACE | grep clickhouse
kubectl port-forward -n NAMESPACE svc/CLICKHOUSE_SERVICE_NAME 8123:8123
bash get_clickhouse_reads.sh "clickhouse://USER:PASSWORD@localhost:8123/default" --days 2
```

该脚本使用以下代码之一退出：

* **`0`**：在每个副本上，没有 LangSmith 在窗口上读取。
* **`3`**：LangSmith仍然读取ClickHouse。保持 ClickHouse 开启并使用输出表来查找查询。
* **`4`**：结果不可信，例如因为副本没有应答。保持 ClickHouse 开启。

集群内 ClickHouse 仅保留最后 2 天的查询日志。一周中每 2 天使用 `--days 2` 运行一次脚本，并在第七天再次运行一次。对于外部ClickHouse，连接字符串，剩余的退出代码以及所需的权限，请参阅[script guide](https://github.com/langchain-ai/helm/blob/main/charts/langsmith/docs/GET-CLICKHOUSE-READS.md)。

## 确定您的 ClickHouse 部署7 天后没有读取，请根据部署指南删除 ClickHouse：

|部署|如何识别|指南|
| - | - | - |
|集群内| `clickhouse.external.enabled` 是 `false`，LangSmith Helm 版本在发布命名空​​间中运行 ClickHouse StatefulSet。 | [Decommission in-cluster ClickHouse](/langsmith/self-host-smithdb-decommission-clickhouse-in-cluster) |
| LangSmith 管理 | `clickhouse.external.enabled` 是 `true`，`clickhouse.external.host` 指向 LangChain 为您运行的 [LangSmith-managed ClickHouse](/langsmith/langsmith-managed-clickhouse) 服务。您必须与 LangChain 协调移除。 | [Decommission LangSmith-managed ClickHouse](/langsmith/self-host-smithdb-decommission-clickhouse-langsmith-managed) |
|自我管理外部| `clickhouse.external.enabled` 是 `true`，`clickhouse.external.host` 指向您运行的 ClickHouse 部署，例如由 Kubernetes 操作员管理的部署或您自己的 ClickHouse 云服务。 | [Decommission self-managed external ClickHouse](/langsmith/self-host-smithdb-decommission-clickhouse-external) |

要确认 ClickHouse 是否在集群中运行，请列出发布命名空间中的 StatefulSet：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl get statefulset -n NAMESPACE | grep clickhouse
```

如果该命令列出了 ClickHouse StatefulSet，请遵循集群内指南，即使您认为 ClickHouse 是托管的。 LangSmith 托管指南仅适用于 LangChain 为您运行的 ClickHouse 服务。

## 故障排除|症状|原因 |行动|
| - | - | - |
| API 调用返回 HTTP `501` | API 密钥仍会调用已弃用的端点。一旦 ClickHouse 查询关闭，已弃用的端点将返回`501`。 |在 API 或入口日志中找到调用者，并询问其所有者[migrate](/langsmith/smithdb-sdk-migration)。 **设置** > **已弃用的 API 使用** 不会记录因 `501` 失败的调用。要在调用者迁移时恢复端点，只要 ClickHouse 仍处于启用状态，请撤消 [Step 2](#step-2-stop-clickhouse-reads)。 |
|步骤 2 后运行查找失败或反馈返回 HTTP `500` |运行开始时间回填尚未完成，因此没有开始时间的查找仍然需要 ClickHouse。 |撤消[Step 2](#step-2-stop-clickhouse-reads)，等待[Step 1](#step-1-confirm-the-run-start-time-backfill)中的查询返回时间戳，然后停止ClickHouse再次读取。 |

对于 SmithDB 问题，请参阅 [Troubleshoot SmithDB](/langsmith/self-host-smithdb-troubleshooting) 或通过 [Support Portal](https://support.langchain.com/) 联系 LangChain。

## 另请参阅

* [Install LangSmith with SmithDB](/langsmith/self-host-smithdb-install)
* [Migrate historical data](/langsmith/self-host-smithdb-migrate)
* [SDK and API migration](/langsmith/smithdb-sdk-migration)
* [Connect to an external ClickHouse database](/langsmith/self-host-external-clickhouse)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-host-smithdb-decommission-clickhouse.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。