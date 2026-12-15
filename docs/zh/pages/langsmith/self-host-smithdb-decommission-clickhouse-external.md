<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Decommission self-managed external ClickHouse | https://docs.langchain.com/langsmith/self-host-smithdb-decommission-clickhouse-external -->

# 停用自我管理的外部 ClickHouse

断开自托管 LangSmith 与您运行的 ClickHouse 部署的连接，然后备份并删除该部署。

本指南将 LangSmith 与您运行的外部 ClickHouse 部署（例如由 Kubernetes 操作员管理的部署或您自己的 ClickHouse 云服务）断开连接，然后将其删除。您可以使用自己的工具运行备份和删除。对于集群内或LangSmith管理的ClickHouse，请参阅[Identify your ClickHouse deployment](/langsmith/self-host-smithdb-decommission-clickhouse#identify-your-clickhouse-deployment)。

在开始 [Step 4](#step-4-move-the-credentials-into-your-own-secret) 之前，请在 Decommission ClickHouse 中完成 [Steps 1 to 3](/langsmith/self-host-smithdb-decommission-clickhouse#prepare-every-deployment)。 **设置** > **基础设施** > **实例** 的 **ClickHouse** 部分必须显示 **安全关闭**。在生产前将每个更改应用于暂存安装。

您的 ClickHouse 部署将持续运行直到 [Step 7](#step-7-delete-the-clickhouse-data)。在此之前，回滚只会更改 LangSmith Helm 值。

## 步骤 4. 将凭据移至您自己的 Secret 中当您禁用 ClickHouse 时，图表会删除其 ClickHouse 凭据 Secret，但前提是图表创建了它。在 Helm 重新创建 Secret 之前回滚需要凭据，因此请将它们保存在您拥有的 Secret 中，直到 [rollback window](/langsmith/self-host-smithdb-decommission-clickhouse#before-you-begin) 结束。如果您已经通过 `clickhouse.external.existingSecretName` 或 `clickhouse.disableSecretCreation` 提供了自己的 Secret，请跳过此步骤并使用该名称作为 `CLICKHOUSE_SECRET_NAME`。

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
   ```

   该命令复制每个键和值，并删除图表的标签和注释。如果没有它们，Helm 不会将新的 Secret 视为自己的 Secret，并且在禁用 ClickHouse 时也不会删除它。

3. 在您的 Helm 值中引用新的 Secret 并应用该版本：

   ```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   clickhouse:
     external:
       existingSecretName: CLICKHOUSE_SECRET_NAME
   ```

4. 确认所有 LangSmith Pod 都在运行，并且新跟踪记录出现在 LangSmith UI 中。

欲了解更多信息，请参阅[Use an existing secret](/langsmith/self-host-using-an-existing-secret)。

## 步骤 5. 断开 LangSmith 与 ClickHouse 的连接

更改您的 LangSmith Helm 值，如下所示：1. 将`clickhouse.enabled`和`clickhouse.external.enabled`设置为`false`。如果 `clickhouse.external.enabled` 保持 `true`，图表将拒绝渲染。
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

   应用该版本。暂时不要更改您的 ClickHouse 部署。

## 步骤 6. 验证删除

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

   该命令列出了`CLICKHOUSE_SECRET_NAME`。如果丢失，请在继续之前使用 ClickHouse 部署的凭据重新创建它，因为回滚需要它。

3. 确认LangSmith UI 中出现新痕迹。

## 步骤7.删除ClickHouse数据

> [!警告]
>
> 此步骤**永久**删除 ClickHouse 数据。之后，回滚需要从备份中恢复每个卷。

[rollback window](/langsmith/self-host-smithdb-decommission-clickhouse#before-you-begin)结束后，移除ClickHouse部署：1. 进行最终备份。 LangSmith不再写入ClickHouse，因此数据不会改变。为每个 ClickHouse 和 ClickHouse Keeper 卷创建快照，或使用 ClickHouse 服务的备份功能。只要保留备份，就保留 ClickHouse 凭据的副本。
2. 等待备份完成，并确认其可用。
3. 删除 ClickHouse 集群资源并等待其 pod 消失。
4. 如果 Kubernetes Operator 管理 ClickHouse，请最后删除该 Operator。如果您首先删除运算符，集群资源可能会卡在其终结器上。
5. 如果您的 StorageClass 使用`reclaimPolicy: Retain`，则删除 PVC 后磁盘仍保留。当您不再需要返回时，删除磁盘、备份和 Secret 凭据。
6. 从 `commonEnv` 中删除 `CLICKHOUSE_QUERY_ENABLED` 条目并应用该版本。禁用 ClickHouse 后，图表将其设置为 `false`。

## 回滚

回滚重新启用 ClickHouse，但保留 SmithDB 上的查询。禁用 ClickHouse 时摄取的跟踪仅存在于 SmithDB 中。如果您已完成[Step 7](#step-7-delete-the-clickhouse-data)，请首先从备份中恢复 ClickHouse 和 ClickHouse Keeper 卷，然后重新部署 Operator 和 ClickHouse 集群。在尝试此操作之前，请通过 [Support Portal](https://support.langchain.com/) 联系 LangChain。

1. 确认凭据 Secret 仍然存在。

2. 设置这些 Helm 值，保持 `existingSecretName` 和 [Step 5](#step-5-disconnect-langsmith-from-clickhouse) 中的 SmithDB 设置不变，然后应用发布：

   ```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   clickhouse:
     enabled: true
     external:
       enabled: true
   ```

   将 `CLICKHOUSE_QUERY_ENABLED` 条目保留在 `commonEnv` 中，以便查询保留在 SmithDB 上。如果您在 [Step 7](#step-7-delete-the-clickhouse-data) 中删除了它，请将其添加回您的顶级 `commonEnv` 列表中。保留现有条目，因为 Helm 会替换列表而不是合并它。

3. 10 分钟内，确认`ch-migrations` 作业已完成。该图表会在作业完成 10 分钟后将其删除。如果您错过了，请再次应用该版本。

   ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   kubectl get jobs -n NAMESPACE | grep ch-migrations
   ```

4. 确认LangSmith再次写入ClickHouse并在SmithDB上保留查询：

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

5. 确认LangSmith UI 中出现新跟踪。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-host-smithdb-decommission-clickhouse-external.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。