<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Delete organizations | https://docs.langchain.com/langsmith/script-delete-an-organization -->

# 删除组织

使用 LangSmith API 从自托管 LangSmith 实例中删除组织及其所有数据。

在自托管 LangSmith 上，实例管理员可以使用 LangSmith API 删除组织及其所有数据。删除在后台运行且无法撤消。

> [!注意]
>
> 通过 API 删除组织需要 0.18 线上的 Helm 图表版本 0.18.15 或更高版本。 0.19.0 候选版本尚未包含它。在早期版本中，使用 [deletion script](#delete-an-organization-on-earlier-versions)。

## 先决条件

* 您的电子邮件列在您的 Helm 值中的 `config.superAdmins` 中：

  ```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
  config:
    superAdmins:
      - admin@example.com
  ```

* 您是自己组织中的 [Organization Admin](/langsmith/rbac#organization-admin) 或 [Organization Operator](/langsmith/rbac#organization-operator)。

* 您有来自您组织的[personal access token (PAT)](/langsmith/create-account-api-key)。不接受服务密钥。

## 查找组织ID

使用您的 PAT 列出实例上的每个组织：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl "https://<your-langsmith-host>/api/v1/orgs?include_all=true" \
  -H "x-api-key: <your-pat>"
```

响应中的每个组织都有一个`id` 和一个`display_name`。删除组织之前请检查显示名称，因为删除操作无法撤消。

## 删除组织

使用您的 PAT 发送 `DELETE` 请求：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -i -X DELETE "https://<your-langsmith-host>/api/v1/orgs/<organization_id>" \
  -H "x-api-key: <your-pat>"
```

响应是以下之一：* **`202 Accepted`**：删除已开始或已在进行中。 `Location` 标头包含状态 URL。
* **`204 No Content`**：组织不存在或已被删除。
* **`403 Forbidden`**：您不符合[prerequisites](#prerequisites)。
* **`409 Conflict`**：该组织是OIDC单点登录实例上默认的SSO开通组织，或者是`config.agentBuilder.oauthProviderOrgId`或`fleet.oauth.providerOrgId`中设置的组织。将另一个组织设置为默认组织，或更改设置，然后重试。

一旦请求被接受，该组织就会被禁用。不久之后，其成员和 API 密钥将无法再访问它。

## 检查删除状态

向状态 URL 发送 `GET` 请求：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl "https://<your-langsmith-host>/api/v1/orgs/<organization_id>/deletion" \
  -H "x-api-key: <your-pat>"
```

当删除运行时，响应包含其 `status` 和 `requested_at` 中的请求时间：

* **`QUEUED`** 或 **`RUNNING`**：删除正在等待开始或正在进行中。
* **`RETRYING`**：删除被中断并自行恢复。无需采取任何行动。
* **`FAILED`**：删除停止。 `last_failed_at` 和 `last_error` 描述错误。参见[Retry a failed deletion](#retry-a-failed-deletion)。

删除完成后，端点返回`410 Gone`。如果组织未请求删除，或者删除已超过 30 天前完成，则端点返回 `404 Not Found`。删除至少需要一个小时，对于拥有大量跟踪数据的组织来说，时间会更长。如果 LangSmith Pod 在删除期间重新启动，则删除会自行恢复。如果删除重复被中断，则其状态变为`FAILED`。

## 重试失败的删除

如果状态为`FAILED`，请检查`last_error`，排除原因后，重新发送`DELETE`请求。删除操作将重新启动并删除剩余的数据。

## 查看删除的内容

删除操作将删除组织、其工作区及其数据，包括跟踪、数据集、实验、提示、部署、队列代理、沙箱和存储的文件。

删除保留以下内容：

* **审核日志条目**：记录删除请求的条目。
* **其他组织中的用户**：同时也是另一个组织成员的用户的帐户。
* **实例管理员帐户**：电子邮件位于 `config.superAdmins` 的帐户，即使删除的组织是其唯一的组织。

## 删除早期版本上的组织在 0.18.15 之前的 Helm 图表版本上，使用脚本删除组织，该脚本从 ClickHouse 中删除其跟踪，并从 Postgres 中删除该组织。该脚本不会删除 Blob 存储或其他服务中的数据。

### 脚本先决条件

在运行脚本之前，请设置以下内容：

1.kubectl

   * [https://kubernetes.io/docs/tasks/tools/](https://kubernetes.io/docs/tasks/tools/)

2.PostgreSQL客户端

   * [https://www.postgresql.org/download/](https://www.postgresql.org/download/)

3.PostgreSQL数据库连接：

   * 主持人
   * 端口
   * 用户名
     * 如果使用捆绑版本，则为`postgres`
   * 密码
     * 如果使用捆绑版本，则为`postgres`
   * 数据库名称
     * 如果使用捆绑版本，则为`postgres`

4.ClickHouse数据库凭证

   * 主持人
   * 端口
   * 用户名
     * 如果使用捆绑版本，则为`default`
   * 密码
     * 如果使用捆绑版本，则为`password`
   * 数据库名称
     * 如果使用捆绑版本，则为`default`

5. 从运行脚本的计算机连接到 PostgreSQL 数据库。

   * 如果您使用捆绑版本，您可能需要将 postgresql 服务端口转发到您的本地计算机。
   * 运行 `kubectl port-forward svc/langsmith-postgres 5432:5432` 将 postgresql 服务端口转发到本地计算机。6. 从运行脚本的计算机连接到 ClickHouse 数据库。

   * 如果您使用的是捆绑版本，您可能需要将 clickhouse 服务端口转发到您的本地计算机。
     * 运行 `kubectl port-forward svc/langsmith-clickhouse 8123:8123` 将 clickhouse 服务端口转发到您的本地计算机。
   * 如果您使用 ClickHouse Cloud，请指定 `--ssl` 标志并使用端口 `8443`

7.删除组织的脚本

   * 下载[delete organization script](https://github.com/langchain-ai/helm/blob/main/charts/langsmith/scripts/delete_organization_sh)

### 运行删除脚本

运行以下命令来运行组织删除脚本：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
sh delete_organization.sh <postgres_url> <clickhouse_url> --organization_id <organization_id>
```

例如，如果您使用带有端口转发的捆绑版本，则命令将如下所示：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
sh delete_organization.sh "postgres://postgres:postgres@localhost:5432/postgres" "clickhouse://default:password@localhost:8123/default" --organization_id 4ec70ec7-0808-416a-b836-7100aeec934b
```

该组织不再出现在LangSmith UI 中。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时答案。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/script-delete-an-organization.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。