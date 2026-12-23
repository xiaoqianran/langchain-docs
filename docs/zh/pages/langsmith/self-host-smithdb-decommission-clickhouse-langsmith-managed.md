<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Decommission LangSmith-managed ClickHouse | https://docs.langchain.com/langsmith/self-host-smithdb-decommission-clickhouse-langsmith-managed -->

# 停用 LangSmith 管理的 ClickHouse

停用 LangSmith 管理的 ClickHouse 服务以及 LangChain 支持，这会保持服务运行以进行回滚，然后将其删除。

LangChain 运行您的 [LangSmith-managed ClickHouse](/langsmith/langsmith-managed-clickhouse) 服务，因此您可以将其与 LangChain 支持一起停用。您无法自行完成：LangChain 确认何时可以禁用 ClickHouse 并在回滚窗口期间保持服务运行。之后，LangChain删除该服务。对于集群内或自管理的外部ClickHouse，请参阅[Identify your ClickHouse deployment](/langsmith/self-host-smithdb-decommission-clickhouse#identify-your-clickhouse-deployment)。

## 谁做什么|步骤|你| LangChain |
| - | - | - |
| [Steps 1 to 3](/langsmith/self-host-smithdb-decommission-clickhouse#prepare-every-deployment) |停止ClickHouse读取并等待7天没有读取。 |如果 **Instance** 页面和 [⟦T12⟧](/langsmith/self-host-smithdb-decommission-clickhouse#step-3-wait-for-7-days-with-no-reads) 脚本都无法读取 ClickHouse 查询日志，则检查其一侧的读取情况。 |
| [Step 4](#step-4-agree-on-a-schedule-with-langchain) |打开支持门户请求，商定时间表和回滚窗口，并等待 LangChain 的确认，然后再禁用 ClickHouse。 |审查您的计划并确认时间表和回滚窗口。 |
| [Step 5](#step-5-move-the-credentials-into-your-own-secret) 至 [Step 7](#step-7-verify-the-removal) |移动凭据、禁用 ClickHouse 并进行验证。 |没有任何。 |
| [Step 8](#step-8-delete-the-clickhouse-data) |确认LangChain可以删除服务，然后删除凭证Secret。 |在每次使用该服务的安装断开连接后，删除托管服务及其数据。 |
| [Roll back](#roll-back) |恢复 Helm 值。 |确认服务仍在运行。 |

在生产前将每个更改应用于暂存安装。

## 步骤 4. 与 LangChain 商定时间表

通过[Support Portal](https://support.langchain.com/)提出请求，并与LangChain商定时间表和[rollback window](/langsmith/self-host-smithdb-decommission-clickhouse#before-you-begin)。您可以在[Step 3](/langsmith/self-host-smithdb-decommission-clickhouse#step-3-wait-for-7-days-with-no-reads)的7天等待期间打开它。如果[several installations share the service](/langsmith/self-host-smithdb-decommission-clickhouse#prepare-every-deployment)，请打开一个针对整个服务的请求并列出使用它的每个安装。在禁用其中任何一个上的 ClickHouse 之前，请完成所有这些上的步骤 1 到 3。

当步骤 1 到 3 完成并且 **设置** > **基础设施** > **实例** 的 **ClickHouse** 部分显示 **安全关闭**时，通过您的请求告诉 LangChain 您已准备好禁用 ClickHouse。在 LangChain 确认时间表和回滚窗口之前不要继续。

托管服务将继续运行其所有数据，直到 [Step 8](#step-8-delete-the-clickhouse-data)，因此您可以回滚到那时。

## 步骤 5. 将凭据移至您自己的 Secret 中

当您禁用 ClickHouse 时，图表会删除其 ClickHouse 凭据 Secret，但前提是图表创建了它。在 Helm 重新创建 Secret 之前，回滚需要凭据，因此请将它们保存在您拥有的 Secret 中。如果您已经通过 `clickhouse.external.existingSecretName` 或 `clickhouse.disableSecretCreation` 提供了自己的 Secret，请跳过此步骤并使用该名称作为 `CLICKHOUSE_SECRET_NAME`。

1. 找到图表管理的 Secret：

   ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   kubectl get secret -n NAMESPACE | grep clickhouse
   ```

   将其名称记录为`CHART_SECRET_NAME`，例如`langsmith-clickhouse`。

2. 按照以下步骤将凭证复制到一个新的 Secret 中，并使用您选择的名称`CLICKHOUSE_SECRET_NAME`：

   ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   kubectl get secret CHART_SECRET_NAME -n NAMESPACE -o json \
     | jq '{apiVersion, kind, type, data, metadata: {name: "CLICKHOUSE_SECRET_NAME", namespace: .metadata.namespace}}' \
     | kubectl apply -f -
   ```该命令复制每个键和值，并删除图表的标签和注释。如果没有它们，Helm 不会将新的 Secret 视为自己的 Secret，并且在禁用 ClickHouse 时也不会删除它。

3. 在您的 Helm 值中引用新的 Secret 并应用该版本：

   ```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   clickhouse:
     external:
       existingSecretName: CLICKHOUSE_SECRET_NAME
   ```

4. 确认所有 LangSmith Pod 都在运行，并且新跟踪记录出现在 LangSmith UI 中。

欲了解更多信息，请参阅[Use an existing secret](/langsmith/self-host-using-an-existing-secret)。

## 步骤 6. 禁用 ClickHouse

按如下方式更改您的 Helm 值：

1. 将`clickhouse.enabled`和`clickhouse.external.enabled`设置为`false`。如果 `clickhouse.external.enabled` 保持 `true`，图表将拒绝渲染。
2. 保留`clickhouse.external.existingSecretName`，以便可以回滚。
3.保持SmithDB设置不变：

   ```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   clickhouse:
     enabled: false
     external:
       enabled: false
       existingSecretName: CLICKHOUSE_SECRET_NAME
   smithdb:
     enabled: true
     langsmith:
       ingestion:
         enabled: true
       query:
         enabled: true
       migration:
         enabled: false
   ```

   应用该版本。托管的 ClickHouse 服务及其数据不受影响。

## 步骤 7. 验证删除

1.确认LangSmith不再使用ClickHouse：

   ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   curl -s https://LANGSMITH_HOST/api/v1/info | jq '.instance_flags | {ch_query_enabled, ch_ingestion_enabled, sdb_query_enabled, sdb_ingestion_enabled}'
   ```

   输出必须匹配以下内容：

   ```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   {
     "ch_query_enabled": false,
     "ch_ingestion_enabled": false,
     "sdb_query_enabled": true,
     "sdb_ingestion_enabled": true
   }
   ```

2. 确认凭据 Secret 仍然存在：

   ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   kubectl get secret CLICKHOUSE_SECRET_NAME -n NAMESPACE
   ```

   该命令列出 `CLICKHOUSE_SECRET_NAME`。如果丢失，请通过 [Support Portal](https://support.langchain.com/) 联系 LangChain 获取凭据，并在继续之前重新创建它，因为回滚需要它。

3. 确认LangSmith UI 中出现新轨迹。

## 步骤8.删除ClickHouse数据> [!警告]
>
> 此步骤**永久**删除使用该服务的每个安装的 ClickHouse 数据。之后您无法回滚。

LangChain 删除整个托管服务，而不是单个数据库。如果多个安装共享该服务，请先在所有安装上禁用 ClickHouse。在此之前，服务及其所有数据都会保持不变。

当您在 [Step 4](#step-4-agree-on-a-schedule-with-langchain) 中同意的每次安装回滚窗口结束时，请在支持请求中确认 LangChain 可以删除该服务。 LangChain 然后删除该服务及其数据。 LangChain确认删除后，删除`CLICKHOUSE_SECRET_NAME` Secret。

如果您的顶级 `commonEnv` 列表有一个 `CLICKHOUSE_QUERY_ENABLED` 条目，请将其删除，保留其他条目，然后应用该版本。

## 回滚

您可以单独回滚每个安装，直到 LangChain 删除 [Step 8](#step-8-delete-the-clickhouse-data) 中的托管服务。回滚重新启用 ClickHouse，但保留 SmithDB 上的查询。禁用 ClickHouse 时摄取的跟踪仅存在于 SmithDB 中。

1. 确认凭据 Secret 仍然存在：

   ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   kubectl get secret CLICKHOUSE_SECRET_NAME -n NAMESPACE
   ```

2. 通过[Support Portal](https://support.langchain.com/)告诉LangChain您正在回滚，这样LangChain就不会删除该服务。等待LangChain确认服务仍在运行。3. 设置这些 Helm 值，保持 `existingSecretName` 和 [Step 6](#step-6-disable-clickhouse) 中的 SmithDB 设置不变，然后应用版本：

   ```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   clickhouse:
     enabled: true
     query:
       enabled: false
     external:
       enabled: true
   ```

   将 `clickhouse.query.enabled` 设置为 `false`，这样 ClickHouse 就不会被读取。

4. 10 分钟内，确认`ch-migrations` 作业已完成。该图表会在作业完成 10 分钟后将其删除。如果您错过了，请再次应用该版本。

   ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   kubectl get jobs -n NAMESPACE | grep ch-migrations
   ```

5. 确认LangSmith再次写入ClickHouse并在SmithDB上保留查询：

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

6. 确认LangSmith UI 中出现新轨迹。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-host-smithdb-decommission-clickhouse-langsmith-managed.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。