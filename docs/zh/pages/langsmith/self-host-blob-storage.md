<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Configure blob storage | https://docs.langchain.com/langsmith/self-host-blob-storage -->

# 配置 blob 存储

LangSmith 将运行输入、输出、错误、清单、额外内容、事件和附件存储在 Blob 存储中。从 LangSmith v0.18 开始，需要 Blob 存储：没有它，自托管 API 和队列工作程序将无法启动。

当您不配置自己的存储时，LangSmith Helm 图表会在集群中部署[RustFS](https://rustfs.com)（与 S3 兼容的对象存储）并使用它。 RustFS 作为具有一个持久卷的单个 Pod 运行，因此它没有复制，其容量就是该卷的大小。对于生产，请使用您自己的 Blob 存储，例如 Amazon S3、Google Cloud Storage 或 Azure Blob 存储。当您使用 [LangSmith Managed ClickHouse](/langsmith/langsmith-managed-clickhouse) 时，它还会将敏感的运行数据保存在您控制的存储中。

> [!提示]
>
> **对于特定于云的设置**，选择您的平台：
>
> * [Amazon S3 (AWS)](#amazon-s3)
> * [Google Cloud Storage (GCP)](#google-cloud-storage)
> * [Azure Blob Storage](#azure-blob-storage)
> * [Neon Object Storage](#neon-object-storage)
>
> 有关完整的特定于云的设置和架构指南，请参阅 [AWS](/langsmith/aws-self-hosted)、[GCP](/langsmith/gcp-self-hosted) 或 [Azure](/langsmith/azure-self-hosted)。

## 升级到 v0.18

升级到 LangSmith v0.18 的行为方式取决于您当前的 Blob 存储配置：* **配置了存储桶或容器**：如果设置了 `config.blobStorage.bucketName`（S3 或 GCS）或 `config.blobStorage.azureStorageContainerName`（Azure），LangSmith 将继续使用该存储。不需要改变任何值。
* **未配置 blob 存储**：图表部署 RustFS 且 LangSmith 在那里存储 blob。要使用您自己的存储，请在升级之前对其进行配置。参见[Configuration](#configuration)。
* **`config.blobStorage.enabled`已设置**：图表不再有此设置。将其从你的价值观中删除。该图表失败并显示 `enabled: false`。
* **`engine` 是 `GCS` 或 `Azure`，没有存储桶或容器**：图表失败，而不是部署 RustFS。设置桶或容器。

如果您在没有 Helm 图表的情况下部署 LangSmith，请在升级之前配置 Blob 存储。这些服务读取与图表设置相同的 `BLOB_STORAGE_ENGINE`、`S3_BUCKET_NAME` 和 `AZURE_STORAGE_CONTAINER_NAME` 设置。

## 使用捆绑的 RustFS

当 `config.blobStorage.external.enabled` 为 `false` 并且 `bucketName` 和 `azureStorageContainerName` 均未设置时，图表会部署 RustFS。它创建一个 `langsmith` 存储桶并将 LangSmith 服务指向它。使用捆绑的 RustFS 进行开发和评估，而不是生产。

在 Helm 值中的 `rustfs` 下配置它：* **卷大小**：`rustfs.statefulSet.persistence.size`设置持久卷，默认为`50Gi`。设置`storageClassName`选择其存储类别。如果没有持久性，当 RustFS Pod 重新启动时，存储的跟踪信息就会丢失。
* **凭证**：访问密钥是`langsmith`。当 `rustfs.secretKey` 为空时，图表会保留早期安装的密钥，或从 `config.apiKeySalt` 派生密钥，因此图表的每次渲染都会生成相同的密钥。要选择密钥，请设置 `rustfs.secretKey`，或将 `rustfs.existingSecretName` 设置为具有 `access_key` 和 `secret_key` 条目的 Kubernetes 密钥。
* **安全上下文**：RustFS 作为用户和组 `10001` 运行，使用 `fsGroup: 10001` 以便可以写入其卷。在分配用户 ID 的平台上，例如具有 `restricted-v2` 安全上下文约束的 OpenShift，请将 `rustfs.statefulSet.podSecurityContext` 下的 `runAsUser`、`runAsGroup` 和 `fsGroup` 设置为 `null`。

```yaml Helm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
rustfs:
  statefulSet:
    persistence:
      size: 100Gi
      storageClassName: "your-storage-class"
```

> [!注意]
>
> 如果您使用 `config.existingSecretName` 并在没有集群访问的情况下渲染图表（如 Argo CD 那样），则 `config.apiKeySalt` 不在您的值中。在这种情况下，请设置 `rustfs.secretKey` 或 `rustfs.existingSecretName`。否则，每次渲染都会生成一个新的随机密钥。

RustFS 支持只读根文件系统。将`readOnlyRootFilesystem: true`设置为`rustfs.statefulSet.securityContext`和`rustfs.bucketJob.securityContext`。

## 要求

要使用您自己的 blob 存储而不是捆绑的 RustFS，您需要以下内容。> [!注意]
>
> Helm 图表版本 0.8.9 及更高版本中提供了 Azure Blob 存储。从 Helm 图表版本 0.10.43 开始，Azure 支持[Deleting trace projects](/langsmith/observability-concepts#data-retention)。
>
> Helm 图表版本 0.13.29 及更高版本中提供了本机 GCS Blob 存储引擎支持（使用 `engine: "GCS"`）。对于早期版本，通过使用 HMAC 凭据设置 `engine: "S3"`，通过 S3 兼容 API 支持 GCS。

* 访问有效的blob存储服务

  * [Amazon S3](https://aws.amazon.com/s3/)
  * [Google Cloud Storage (GCS)](https://cloud.google.com/storage?hl=en)
  * [Azure Blob Storage](https://azure.microsoft.com/en-us/products/storage/blobs)
  * [Neon Object Storage](https://neon.com/docs/storage/get-started)（兼容S3）

* Blob 存储中用于存储数据的存储桶/目录。我们强烈建议为 LangSmith 数据创建一个单独的存储桶/目录。
  * **如果您使用 TTL**，您将需要设置生命周期策略来删除旧数据。有关更多信息，请参阅[configuring TTLs](/langsmith/self-host-ttl)。这些策略应反映您在 LangSmith 配置中设置的 TTL，否则您可能会遇到数据丢失。如何设置生命周期规则请参见[TTL configuration for blob storage](#ttl-configuration)。
  * 如果您使用自动化规则，请单独配置[automation outcome retention](#automation-outcome-retention)，即使跟踪 TTL 已禁用。* 允许LangSmith服务访问存储桶/目录的凭证
  * 您需要为您的 LangSmith 实例提供访问存储桶/目录所需的凭据。请阅读下面的身份验证[section](#authentication)以了解更多信息。

* 如果使用 S3 或 GCS，则为 Blob 存储服务的 API URL

  * 这将是 LangSmith 用于访问您的 Blob 存储系统的 URL
  * 对于 Amazon S3，这将是 S3 终端节点的 URL。类似：`https://s3.amazonaws.com` 或 `https://s3.us-west-1.amazonaws.com`（如果使用区域端点）。
  * 对于 Google Cloud Storage，这将是 GCS 端点的 URL。类似于：`https://storage.googleapis.com`
  * 对于 Neon 对象存储，这是 Neon 分支的存储端点。类似于：`https://br-cool-darkness-a1b2c3d4.storage.c-1.us-east-2.aws.neon.tech`

## 身份验证> [选项卡] AWS
>
> ### 亚马逊 S3
>
> 要对 [Amazon S3](https://aws.amazon.com/s3/) 进行身份验证，您需要创建一个 IAM 策略，授予您的存储桶以下权限。
>
> ```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> {
>   "Version": "2012-10-17",
>   "Statement": [
>     {
>       "Effect": "Allow",
>       "Action": [
>         "s3:GetObject",
>         "s3:PutObject",
>         "s3:DeleteObject",
>         "s3:ListBucket"
>       ],
>       "Resource": [
>         "arn:aws:s3:::your-bucket-name",
>         "arn:aws:s3:::your-bucket-name/*"
>       ]
>     }
>   ]
> }
> ```
>
> 一旦您拥有正确的策略，可以通过三种方式使用 Amazon S3 进行身份验证：
>
> 1. [IAM Roles for Service Accounts (IRSA)](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)（推荐）：您可以为LangSmith 实例创建 IAM 角色并将策略附加到该角色。这是在生产环境中使用 Amazon S3 进行身份验证的推荐方法。
> 1. 您需要创建一个 IAM 角色并附加策略。
> 2. 您需要允许 LangSmith 服务帐户承担该角色。 `langsmith-queue`、`langsmith-backend`、`langsmith-platform-backend` 和 `langsmith-ingest-queue` 服务帐户需要能够承担该角色。
>> [!警告]
>>
>> 如果您使用自定义发布名称，服务帐户名称将会不同。您可以通过在集群中运行 `kubectl get serviceaccounts` 来查找服务帐户名称。
> 3. 您需要向LangSmith提供角色ARN。您可以通过将 `eks.amazonaws.com/role-arn: "<role_arn>"` 注释添加到 Helm Chart 安装中的 `queue`、`backend`、`platform-backend` 和 `ingest-queue` 服务来完成此操作。> 2. [Access Key and Secret Key](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html)：您可以向LangSmith提供访问密钥和秘密密钥。这是使用 Amazon S3 进行身份验证的最简单方法。但是，不建议将其用于生产用途，因为它的安全性较低。
> 1. 您需要创建一个附加策略的用户。然后，您可以为该用户提供访问密钥和秘密密钥。
> 3. [VPC Endpoint Access](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)：您可以通过 VPC 终端节点启用对 S3 存储桶的访问，这允许流量安全地从您的 VPC 流向 S3 存储桶。
> 1. 您需要配置 VPC 终端节点并将其配置为允许访问您的 S3 存储桶。
> 2. 您可以参考我们的[public Terraform modules](https://github.com/langchain-ai/terraform/tree/main/modules/aws)获取指导和配置示例。
>
> ### KMS 加密标头支持
>
> 从 LangSmith Helm 图表版本 **0.11.24** 开始，您可以传递 KMS 加密密钥标头，并通过提供其 ARN 来强制执行特定的 KMS 密钥进行写入。要启用此功能，请在 Helm 图表中设置以下值：
>
> ```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> config:
>   blobStorage:
>     kmsEncryptionEnabled: true
>     kmsKeyArn: <your_kms_key_arn>
> ```> [选项卡] GCP
>
> ### 谷歌云存储
>
> 要使用 [Google Cloud Storage](https://cloud.google.com/storage?hl=en) 进行身份验证，您需要创建一个具有访问存储桶所需权限的 [⟦T73⟧](https://cloud.google.com/iam/docs/service-account-overview)。
>
> 您的服务帐户将需要 `Storage Admin` 角色或具有同等权限的自定义角色。这可以限定为 LangSmith 将使用的存储桶。
>
> 一旦您拥有了配置的服务帐户，您将需要为该服务帐户生成 [⟦T75⟧](https://cloud.google.com/storage/docs/authentication/hmackeys)。此密钥和秘密将用于通过 Google Cloud Storage 进行身份验证。
>
>> [!注意]
>>
>> 从Helm图表版本**0.13.29**开始，您可以直接将blob存储引擎设置为`"GCS"`。这支持两种身份验证方法：
>>
>> 1. **GCP 工作负载身份（推荐）**：将 `accessKey` 和 `accessKeySecret` 留空。 LangSmith 将使用 [Application Default Credentials](https://cloud.google.com/docs/authentication/application-default-credentials)。您需要将工作负载身份注释添加到 `backend`、`platform-backend`、`queue` 和 `ingest-queue` 服务帐户。
>> 2. **HMAC 密钥**：将 `accessKey` 和 `accessKeySecret` 设置为您的 GCS [HMAC credentials](https://cloud.google.com/storage/docs/authentication/hmackeys)。
>>
>> 对于这两种方法，请将 `apiURL` 设置为 `https://storage.googleapis.com`，并将 `bucketName` 设置为您的 GCS 存储桶名称。
>>
>> 对于 0.13.29 之前的 Helm 图表版本，通过使用 HMAC 凭据设置 `engine: "S3"`，通过 S3 兼容 API 支持 GCS。> [选项卡] 天蓝色
>
> ### Azure Blob 存储
>
> 要使用 [Azure Blob Storage](https://azure.microsoft.com/en-us/products/storage/blobs) 进行身份验证，您需要使用以下方法之一来授予 LangSmith 工作负载访问您的 [container](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction#containers) 的权限（按优先顺序列出）：
>
> 1. [Storage account and access key](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-keys-manage)
> 2.[Connection string](https://learn.microsoft.com/en-us/azure/storage/common/storage-configure-connection-string)
> 3. [Workload identity](https://azure.github.io/azure-workload-identity/docs/introduction.html)（推荐）、托管身份或[⟦T89⟧](https://learn.microsoft.com/en-us/azure/developer/go/azure-sdk-authentication?tabs=bash#2-authenticate-with-azure) 支持的环境变量。当上述任一选项的配置不存在时，这是默认身份验证方法。
> 1. 要使用工作负载身份，请将标签 `azure.workload.identity/use: true` 添加到 `queue`、`backend`、`platform-backend` 和 `ingest-queue` 部署。此外，将 `azure.workload.identity/client-id` 注释添加到相应的服务帐户，该帐户应该是现有 Azure AD 应用程序的客户端 ID 或用户分配的托管标识的客户端 ID。有关更多详细信息，请参阅[Azure's documentation](https://azure.github.io/azure-workload-identity/docs/topics/service-account-labels-and-annotations.html)。
>
>> [!注意]
>>
>> 某些部署可能需要使用服务 URL 覆盖而不是默认服务 URL (`https://<storage_account_name>.blob.core.windows.net/`) 进一步自定义连接配置。例如，为了使用不同的 blob 存储域（例如政府或中国），此覆盖是必要的。> [标签] 霓虹灯
>
> ### Neon 对象存储
>
> [Neon Object Storage](https://neon.com/docs/storage/get-started) 是附加到 Neon 分支的 S3 兼容对象存储。 LangSmith 使用`S3` 引擎以及访问密钥和秘密密钥连接到它。
>
> 要为 LangSmith 设置 Neon 对象存储：
>
> 1. 在您的 Neon 分支上创建一个私有存储桶，例如 `langsmith`。欲了解更多信息，请参阅[Neon buckets](https://neon.com/docs/storage/buckets)。
>
> 2. 创建具有 `storage:read` 和 `storage:write` 范围的凭证。 LangSmith 读取、写入和删除对象，因此它需要两个作用域：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
>    neon credentials create --scope storage:read --scope storage:write --name langsmith-blob-storage
>    ```
>
> 3. 将凭证的`token_id`（以`nak_live_`开头）用作`accessKey`，将其`s3_secret_access_key`（以`nsk_live_`开头）用作`accessKeySecret`。有关更多信息，请参阅[Neon Object Storage authentication](https://neon.com/docs/storage/authentication)。
>
> 4. 使用分支的存储端点作为`apiURL`。在 Neon 控制台中，单击 **连接** 并打开 **存储** 选项卡，找到它为 `AWS_ENDPOINT_URL_S3`。
>
> 5. 将`s3UsePathStyle: true`设置为[configuration](#configuration)：
>
> ```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
>    config:
>      blobStorage:
>        external:
>          enabled: true
>        engine: "S3"
>        bucketName: "langsmith"
>        apiURL: "https://br-cool-darkness-a1b2c3d4.storage.c-1.us-east-2.aws.neon.tech"
>        accessKey: "nak_live_..."
>        accessKeySecret: "nsk_live_..."
>        s3UsePathStyle: true
>    ```
>
>> [!警告]
>>
>> Neon 对象存储仅在路径样式 URL 处提供存储桶 (`<apiURL>/<bucket>/<key>`)。如果没有 `s3UsePathStyle: true`，LangSmith 会向 `<bucket>.<endpoint>` 发送请求，这会导致 TLS 验证失败，因为 Neon 证书不涵盖该主机名。 `s3UsePathStyle` 需要 Helm 图表版本 0.12.4 或更高版本。
>> Neon 不运行生命周期规则，因此在启用 [TTLs](#ttl-configuration) 之前计划如何使数据过期。有关更多信息，请参阅[Neon Object Storage lifecycle rules](#neon-object-storage-lifecycle-rules)。

## 频道搜索

默认情况下，LangSmith仍会存储用于在 ClickHouse 中搜索的令牌。如果您使用的是 LangSmith Managed Clickhouse，您可能需要禁用此功能以避免向 ClickHouse 发送潜在的敏感信息。您可以在 Blob 存储配置中执行此操作。

## 配置

创建存储桶并获取必要的凭据后，配置 LangSmith 以使用您的 Blob 存储系统。设置`external.enabled: true`，以便图表不部署 RustFS。

```yaml Helm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
config:
  blobStorage:
    external:
      enabled: true # Use your own storage instead of the bundled RustFS
    engine: "S3" # Or "GCS" or "Azure". This is case-sensitive.
    chSearchEnabled: true # Set to false if you want to disable CH search (Recommended for LangSmith Managed Clickhouse)
    bucketName: "your-bucket-name"
    apiURL: "Your connection url"
    accessKey: "Your access key" # Optional. Only required if using S3 access key and secret key
    accessKeySecret: "Your access key secret" # Optional. Only required if using access key and secret key
    s3UsePathStyle: false # Optional. Set to true for S3-compatible services that require path-style URLs, such as Neon Object Storage or MinIO
    # The following blob storage configuration values are for Azure and require blobStorage.engine = "Azure". Omit otherwise.
    azureStorageAccountName: "Your storage account name" # Optional. Only required if using storage account and access key.
    azureStorageAccountKey: "Your storage account access key" # Optional. Only required if using storage account and access key.
    azureStorageContainerName: "your-container-name" # Required
    azureStorageConnectionString: "" # Optional.
    azureStorageServiceUrlOverride: "" # Optional
  backend: # Optional, only required if using IAM role for service account on AWS, workload identity on GKE, or workload identity on AKS
    deployment: # Azure only
      labels:
        azure.workload.identity/use: true
    serviceAccount:
      annotations:
        azure.workload.identity/client-id: "<client_id>" # Azure only
        eks.amazonaws.com/role-arn: "<role_arn>" # AWS only
        iam.gke.io/gcp-service-account: "<gsa_name>@<project_id>.iam.gserviceaccount.com" # GCP only
  platformBackend: # Optional, only required if using IAM role for service account on AWS, workload identity on GKE, or workload identity on AKS
    deployment: # Azure only
      labels:
        azure.workload.identity/use: true
    serviceAccount:
      annotations:
        azure.workload.identity/client-id: "<client_id>" # Azure only
        eks.amazonaws.com/role-arn: "<role_arn>" # AWS only
        iam.gke.io/gcp-service-account: "<gsa_name>@<project_id>.iam.gserviceaccount.com" # GCP only
  queue: # Optional, only required if using IAM role for service account on AWS, workload identity on GKE, or workload identity on AKS
    deployment: # Azure only
      labels:
        azure.workload.identity/use: true
    serviceAccount:
      annotations:
        azure.workload.identity/client-id: "<client_id>" # Azure only
        eks.amazonaws.com/role-arn: "<role_arn>" # AWS only
        iam.gke.io/gcp-service-account: "<gsa_name>@<project_id>.iam.gserviceaccount.com" # GCP only
  ingestQueue: # Optional, only required if using IAM role for service account on AWS, workload identity on GKE, or workload identity on AKS
    deployment: # Azure only
      labels:
        azure.workload.identity/use: true
    serviceAccount:
      annotations:
        azure.workload.identity/client-id: "<client_id>" # Azure only
        eks.amazonaws.com/role-arn: "<role_arn>" # AWS only
        iam.gke.io/gcp-service-account: "<gsa_name>@<project_id>.iam.gserviceaccount.com" # GCP only
```

> [!注意]
>
> 如果使用访问密钥和机密，您还可以提供包含身份验证信息的现有 Kubernetes 机密。建议这样做，而不是直接在配置中提供访问密钥和秘密密钥。请参阅 [generated secret template](https://github.com/langchain-ai/helm/blob/main/charts/langsmith/templates/secrets.yaml) 了解预期的密钥。

## TTL 配置如果将 [TTL](/langsmith/self-host-ttl) 功能与 LangSmith 一起使用，您还必须为 Blob 存储配置 TTL 规则。存储在 Blob 存储上的跟踪信息存储在特定的前缀路径上，该路径决定数据的 TTL。当跟踪的保留期延长时，其相应的 blob 存储路径会发生变化，以确保它与新的延长保留期相匹配。

使用以下 TTL 前缀：

* `ttl_s/`：短期（基本）TTL，配置为 14 天。
* `ttl_l/`：长期（扩展）TTL，默认配置为 400 天。

### 自定义保留前缀

如果您使用 [workspace-level extended retention](/langsmith/data-purging-compliance#customize-extended-retention-policy) 或 [per-project extended retention](/langsmith/data-purging-compliance#project-level-extended-retention-for-self-hosted)，LangSmith 会将 blob 数据写入`ttl_XXd/` 形式的前缀，其中 `XX` 是为该工作区或项目配置的天数。例如，如果工作区配置了 90 天的延长保留期，则该工作区的 Blob 数据将写入 `ttl_90d/` 前缀。

您必须为工作区和项目中配置的**每个**自定义保留期创建生命周期规则。如果设置 [the periods users can pick](/langsmith/self-host-ttl#choose-the-extended-retention-periods-users-can-pick)，请在用户选择列表中的每个值之前为其创建规则。常见示例：

* `ttl_90d/` — 90 天保留
* `ttl_180d/` — 180 天保留
* `ttl_365d/` — 365 天保留> [!警告]
>
> 如果在配置的保留期内缺少生命周期规则，则该前缀下的 Blob 数据永远不会被自动删除。确保每当配置新的工作区保留期时都添加匹配的生命周期规则。

例如，如果您的工作区配置了 90 天和 180 天的延长保留期，则除了 ** [default ⟦T123⟧ and ⟦T124⟧ rules](#ttl-configuration) 之外，您还可以添加以下生命周期规则：

> [选项卡] AWS
>
> ```hcl theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> rule {
>   id     = "ttl-90d"
>   status = "Enabled"
>   filter {
>     prefix = "ttl_90d/"
>   }
>   expiration {
>     days = 90
>   }
> }
> rule {
>   id     = "ttl-180d"
>   status = "Enabled"
>   filter {
>     prefix = "ttl_180d/"
>   }
>   expiration {
>     days = 180
>   }
> }
> ```

> [选项卡] GCP
>
> ```hcl theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> lifecycle_rule {
>   condition {
>     age            = 90
>     matches_prefix = ["ttl_90d"]
>   }
>   action {
>     type = "Delete"
>   }
> }
> lifecycle_rule {
>   condition {
>     age            = 180
>     matches_prefix = ["ttl_180d"]
>   }
>   action {
>     type = "Delete"
>   }
> }
> ```

> [选项卡] 天蓝色
>
> ```hcl theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> rule {
>   name    = "ttl-90d"
>   enabled = true
>   type    = "Lifecycle"
>   filters {
>     prefix_match = ["my-container/ttl_90d"]
>     blob_types   = ["blockBlob"]
>   }
>   actions {
>     base_blob {
>       delete_after_days_since_creation_greater_than = 90
>     }
>     snapshot {
>       delete_after_days_since_creation_greater_than = 90
>     }
>     version {
>       delete_after_days_since_creation_greater_than = 90
>     }
>   }
> }
> rule {
>   name    = "ttl-180d"
>   enabled = true
>   type    = "Lifecycle"
>   filters {
>     prefix_match = ["my-container/ttl_180d"]
>     blob_types   = ["blockBlob"]
>   }
>   actions {
>     base_blob {
>       delete_after_days_since_creation_greater_than = 180
>     }
>     snapshot {
>       delete_after_days_since_creation_greater_than = 180
>     }
>     version {
>       delete_after_days_since_creation_greater_than = 180
>     }
>   }
> }
> ```

> [标签] 霓虹灯
>
> Neon 对象存储不运行生命周期规则。确保您的 [cleanup job](#neon-object-storage-lifecycle-rules) 删除每个自定义前缀下的对象，例如 `ttl_90d/` 和 `ttl_180d/`，一旦它们早于该前缀的 TTL。

如果您在 LangSmith 配置中自定义了 TTL，则需要调整 Blob 存储配置中的 TTL 以进行匹配。

> [选项卡] AWS
>
> ### Amazon S3 生命周期规则
>
> 如果使用 S3 作为 Blob 存储，您将需要设置与上述前缀匹配的过滤器生命周期配置。您可以找到有关此[in the Amazon Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intro-lifecycle-rules.html#intro-lifecycle-rules-filter)的信息。
>
> 举个例子，如果您使用 Terraform 来管理您的 S3 存储桶，您将进行如下设置：
>
> ```hcl theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> rule {
>   id     = "short-term-ttl"
>   status = "Enabled"
>   filter {
>     prefix = "ttl_s/"
>   }
>   expiration {
>     days = 14
>   }
> }
> rule {
>   id     = "long-term-ttl"
>   status = "Enabled"
>   filter {
>     prefix = "ttl_l/"
>   }
>   expiration {
>     days = 400
>   }
> }
> ```> [选项卡] GCP
>
> ### Google Cloud Storage 生命周期规则
>
> 您将需要为您正在使用的 GCS 存储桶设置生命周期条件。您可以找到有关此 [in the Google Documentation](https://cloud.google.com/storage/docs/lifecycle#conditions) 的信息，特别是使用 matchesPrefix。
>
> 举个例子，如果您使用 Terraform 来管理您的 GCS 存储桶，您将进行如下设置：
>
> ```hcl theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> lifecycle_rule {
>   condition {
>     age            = 14
>     matches_prefix = ["ttl_s"]
>   }
>   action {
>     type = "Delete"
>   }
> }
> lifecycle_rule {
>   condition {
>     age            = 400
>     matches_prefix = ["ttl_l"]
>   }
>   action {
>     type = "Delete"
>   }
> }
> ```

> [选项卡] 天蓝色
>
> ### Azure Blob 存储生命周期管理
>
> 您需要在容器上配置 [lifecycle management policy](https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-policy-configure) 以使与上述前缀匹配的对象过期。
>
> 举个例子，如果你是[using Terraform to manage your blob storage container](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/storage_management_policy)，你会设置如下：
>
> ```hcl theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> resource "azurerm_storage_management_policy" "example" {
>   storage_account_id = "my-storage-account-id"
>   rule {
>     name = "base"
>     enabled = true
>     type = "Lifecycle"
>     filters {
>       prefix_match = ["my-container/ttl_s"]
>       blob_types = ["blockBlob"]
>     }
>     actions {
>       base_blob {
>         delete_after_days_since_creation_greater_than = 14
>       }
>       snapshot {
>         delete_after_days_since_creation_greater_than = 14
>       }
>       version {
>         delete_after_days_since_creation_greater_than = 14
>       }
>     }
>   }
>   rule {
>     name = "extended"
>     enabled = true
>     type = "Lifecycle"
>     filters {
>       prefix_match = ["my-container/ttl_l"]
>       blob_types = ["blockBlob"]
>     }
>     actions {
>       base_blob {
>         delete_after_days_since_creation_greater_than = 400
>       }
>       snapshot {
>         delete_after_days_since_creation_greater_than = 400
>       }
>       version {
>         delete_after_days_since_creation_greater_than = 400
>       }
>     }
>   }
> }
> ```

> [标签] 霓虹灯
>
> ### Neon 对象存储生命周期规则
>
>> [!警告]
>>
>> Neon 对象存储接受并存储生命周期配置，但不运行过期规则。 `ttl_s/`、`ttl_l/` 和 `ttl_XXd/` 前缀下的对象不会自动删除，因此 Blob 数据的寿命比LangSmith 中配置的 TTL 长。有关更多信息，请参阅[Neon Object Storage troubleshooting](https://neon.com/docs/storage/troubleshooting)。
>
> 要强制执行 TTL，请运行计划作业（例如 Kubernetes CronJob）来删除早于每个前缀 TTL 的对象。

## 自动化结果保留[Automation rules](/langsmith/rules) 可以将结果详细信息存储在 LangSmith blob 存储桶或容器中的 `run_rules/outcomes/` 下。配置生命周期规则以使这些对象在 30 天后过期。此策略独立于跟踪保留，并且不适用于其他 `run_rules/` 对象或 SmithDB 数据。

> [!警告]
>
> 将规则添加到现有的生命周期配置中。请勿替换 `ttl_s/`、`ttl_l/` 或自定义保留前缀的现有规则。对任何灾难恢复存储桶保持相同的规则。
>
> 该规则涵盖现有和未来的对象。政策生效后，超过 30 天的现有对象将有资格删除。年龄基于存储时间戳，而不是对象名称中的时间戳。生命周期处理是异步的，因此 30 天并不是确切的删除期限。

> [选项卡] AWS
>
> 将此规则添加到您现有的 `aws_s3_bucket_lifecycle_configuration` 资源中：
>
> ```hcl theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> rule {
>   id     = "automation-outcomes"
>   status = "Enabled"
>   filter {
>     prefix = "run_rules/outcomes/"
>   }
>   expiration {
>     days = 30
>   }
>   noncurrent_version_expiration {
>     noncurrent_days = 30
>   }
> }
> ```
>
> 在版本化存储桶中，过期会添加删除标记，而不是永久删除当前版本。该示例还会在非当前版本变为非当前版本 30 天后将其删除。这可以将数据保留上传后 30 天以上。查看此额外保留和过期的删除标记清理规则。参见[S3 lifecycle actions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intro-lifecycle-rules.html#intro-lifecycle-rules-actions)。> [选项卡] GCP
>
> 将此块添加到您现有的 `google_storage_bucket` 资源中：
>
> ```hcl theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> lifecycle_rule {
>   condition {
>     age            = 30
>     matches_prefix = ["run_rules/outcomes/"]
>   }
>   action {
>     type = "Delete"
>   }
> }
> ```
>
> 不要将此规则限制为活动对象。如果没有 `is_live` 条件，它也涵盖非当前版本。软删除的对象在存储桶的软删除保留期内仍然是可恢复的。参见[Cloud Storage lifecycle management](https://cloud.google.com/storage/docs/lifecycle)。

> [选项卡] 天蓝色
>
> 将此规则添加到您现有的 `azurerm_storage_management_policy` 资源中。将 `my-container` 替换为您的 LangSmith 容器名称：
>
> ```hcl theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> rule {
>   name    = "automation-outcomes"
>   enabled = true
>   filters {
>     prefix_match = ["my-container/run_rules/outcomes/"]
>     blob_types   = ["blockBlob"]
>   }
>   actions {
>     base_blob {
>       delete_after_days_since_modification_greater_than = 30
>     }
>     snapshot {
>       delete_after_days_since_creation_greater_than = 30
>     }
>     version {
>       delete_after_days_since_creation = 30
>     }
>   }
> }
> ```
>
> 基础 blob 根据其上次修改时间过期。快照和以前的版本根据其创建时间过期。软删除可以在这些期限之外保留已删除的 blob。参见[Azure lifecycle deletion policies](https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-policy-delete)。

> [选项卡] MinIO
>
> 使用 MinIO 客户端添加前缀范围的过期规则。将 `myminio/my-bucket` 替换为您配置的别名和 LangSmith 存储桶：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> mc ilm rule add --prefix "run_rules/outcomes/" --expire-days 30 --noncurrent-expire-days 30 myminio/my-bucket
> ```
>
> 与 S3 一样，非当前版本保留在版本变为非当前时开始，而不是在上传时开始。 MinIO 的扫描器异步处理过期规则。参见[MinIO lifecycle rule configuration](https://docs.min.io/aistor/reference/cli/mc-ilm-rule/mc-ilm-rule-add/)。

> [标签] 霓虹灯
>
> Neon 不运行生命周期过期规则。延长您的 [scheduled cleanup job](#neon-object-storage-lifecycle-rules) 以删除 `run_rules/outcomes/` 下超过 30 天的对象。对象锁定、合法保留和存储保留策略可以防止删除。在依赖生命周期规则进行永久删除之前，请先检查这些设置以及版本控制、快照和软删除。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-host-blob-storage.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。