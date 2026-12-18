<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Decommission in-cluster ClickHouse | https://docs.langchain.com/langsmith/self-host-smithdb-decommission-clickhouse-in-cluster -->

# 停用集群内 ClickHouse

备份、禁用和删除 LangSmith Helm 图表运行的 ClickHouse StatefulSet，并根据需要回滚。

本指南删除了 LangSmith Helm 图表在集群中运行的 ClickHouse StatefulSet。对于LangSmith管理或自管理的外部ClickHouse，请参阅[Identify your ClickHouse deployment](/langsmith/self-host-smithdb-decommission-clickhouse#identify-your-clickhouse-deployment)。

在开始 [Step 4](#step-4-find-the-clickhouse-resources) 之前，请确保您已在 Decommission ClickHouse 中完成 [Steps 1 to 3](/langsmith/self-host-smithdb-decommission-clickhouse#prepare-every-deployment)。 **设置** > **基础设施** > **实例** 的 **ClickHouse** 部分必须显示 **安全关闭**。在生产之前将每个更改应用到暂存安装。

## 步骤 4. 找到 ClickHouse 资源

列出发布命名空间中的 ClickHouse Secret 和 PVC：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl get secret,pvc -n NAMESPACE | grep clickhouse
```

记录两个名字。以下步骤将它们用作占位符：

* **`CLICKHOUSE_SECRET_NAME`**：带有 ClickHouse 凭证的 Secret，例如 `langsmith-clickhouse`。
* **`CLICKHOUSE_PVC_NAME`**：保存ClickHouse数据的PVC，例如`data-langsmith-clickhouse-0`。

除非您提供自己的密钥，否则该图表将创建 ClickHouse Secret。如果您在 Helm 值中设置 `clickhouse.external.existingSecretName`，则图表将使用该 Secret，即使对于集群内 ClickHouse 也是如此。在这种情况下，请使用该名称作为 `CLICKHOUSE_SECRET_NAME`。

## 步骤 5. 备份凭据和数据> [!警告]
>
> 禁用 ClickHouse 会删除图表管理的 StatefulSet、Service、ConfigMap 和凭证 Secret。如果没有此步骤中的备份，则无法回滚。

仅当图表创建了凭证 Secret 时，图表才会删除它。如果您通过 `clickhouse.external.existingSecretName` 或 `clickhouse.disableSecretCreation` 提供自己的 Secret，它会保留在原位，但无论如何都要备份它，以防它在回滚窗口期间被更改或删除。

1.导出凭证Secret。该命令删除会阻止恢复 Secret 的字段，并保留 Helm 在回滚期间用于采用 Secret 的标签和注释。安全地存储该文件，因为它包含 ClickHouse 密码：

   ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   kubectl get secret CLICKHOUSE_SECRET_NAME -n NAMESPACE -o json \
     | jq 'del(.metadata.resourceVersion, .metadata.uid, .metadata.creationTimestamp, .metadata.managedFields)' \
     > clickhouse-secret.json
   ```

2. 使用云提供商的卷快照工具创建快照 `CLICKHOUSE_PVC_NAME`。在 [Step 6](#step-6-disable-clickhouse) 之前拍摄快照，因为 ClickHouse 在此之前会一直接收写入。

3. 等待您的提供商报告快照已准备就绪。直到它出现为止，不要继续。

## 步骤 6. 禁用 ClickHouse

在您的 Helm 值中，将 `clickhouse.enabled` 设置为 `false` 并保持 SmithDB 设置不变：

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
clickhouse:
  enabled: false
smithdb:
  enabled: true
  langsmith:
    ingestion:
      enabled: true
    query:
      enabled: true
    migration:
      enabled: false
```应用该版本。该图表删除 ClickHouse StatefulSet、Service、ConfigMap 和图表管理的凭据 Secret。如果 SmithDB 摄取或查询关闭，它会拒绝渲染，因为 LangSmith 至少需要一个后端。

当 `clickhouse.statefulSet.persistentVolumeClaimRetentionPolicy` 为空时，Kubernetes 保留 `CLICKHOUSE_PVC_NAME`，这是默认值。 `whenDeleted: Delete` 策略将其与 StatefulSet 一起删除。如果您使用 Argo CD 和自动修剪进行部署，请在应用之前检查同步并确保 `CLICKHOUSE_PVC_NAME` 未标记为修剪。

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

2. 确认没有 ClickHouse Pod 运行并且 PVC 仍然存在：

   ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   kubectl get pods -n NAMESPACE | grep clickhouse
   kubectl get pvc CLICKHOUSE_PVC_NAME -n NAMESPACE
   ```

   第一个命令未列出 pod。第二个列出了`CLICKHOUSE_PVC_NAME`。如果 PVC 丢失，请保留快照：它现在是 ClickHouse 数据的唯一副本。

3. 确认LangSmith UI 中出现新跟踪。

## 步骤8.删除ClickHouse数据

> [!警告]
>
> 此步骤**永久**删除 ClickHouse 数据。之后您无法回滚。

[rollback window](/langsmith/self-host-smithdb-decommission-clickhouse#before-you-begin)结束后，删除`CLICKHOUSE_PVC_NAME`及其快照和`clickhouse-secret.json`：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl delete pvc CLICKHOUSE_PVC_NAME -n NAMESPACE
```如果您的顶级 `commonEnv` 列表有一个 `CLICKHOUSE_QUERY_ENABLED` 条目，请将其删除，保留其他条目，然后应用该版本。

## 回滚

您可以回滚直到完成[Step 8](#step-8-delete-the-clickhouse-data)。回滚重新启用 ClickHouse，但保留 SmithDB 上的查询。禁用 ClickHouse 时摄取的跟踪仅存在于 SmithDB 中。

如果`CLICKHOUSE_PVC_NAME`不再存在，请先从快照中恢复它，并使用相同的名称和相同的命名空间。 StatefulSet 通过名称绑定到 PVC。

回滚会设置这些 Helm 值。保持 [Step 6](#step-6-disable-clickhouse) 中的 SmithDB 设置不变：

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
clickhouse:
  enabled: true
  query:
    enabled: false
```

将 `clickhouse.query.enabled` 设置为 `false`，这样 ClickHouse 就不会被读取。> [选项卡] 普通头盔
>
> Helm 在创建 ClickHouse Secret 和 StatefulSet 之前运行图表的升级前作业。这些作业需要 Secret，ClickHouse 迁移作业也需要正在运行的 ClickHouse。要解决此问题，请手动恢复 Secret 并跳过 ClickHouse 迁移进行一次升级：
>
> 1. 恢复秘密：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
>    kubectl apply --server-side --field-manager=helm --force-conflicts -f clickhouse-secret.json
>    ```
>
> 如果您提供自己的 ClickHouse Secret 并且它仍然存在，请跳过此步骤。
>
> 2. 使用回滚值和 `--set backend.clickhouseMigrations.enabled=false` 升级版本。
>
> 3. 等待 ClickHouse Pod 准备就绪。
>
> 4. 仅使用回滚值再次升级版本。

> [标签] 阿尔戈 CD
>
> 1. 恢复秘密：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
>    kubectl apply -f clickhouse-secret.json
>    ```
>
> 如果您提供自己的 ClickHouse Secret 并且它仍然存在，请跳过此步骤。
>
> 2. 提交回滚值并同步应用程序。

上次升级或同步后，验证回滚：

1. 10分钟内，确认`ch-migrations`作业完成。该图表会在作业完成 10 分钟后将其删除。如果您错过了，请再次应用该版本。

   ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   kubectl get jobs -n NAMESPACE | grep ch-migrations
   ```

2. 确认LangSmith再次写入ClickHouse并在SmithDB上保留查询：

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
   ```3. 确认LangSmith UI 中出现新痕迹。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-host-smithdb-decommission-clickhouse-in-cluster.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。