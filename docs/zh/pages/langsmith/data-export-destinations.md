<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Manage bulk export destinations | https://docs.langchain.com/langsmith/data-export-destinations -->

# 管理批量导出目的地

配置和管理 S3 兼容的导出目标以进行 LangSmith 批量导出。

> [!注意]
>
> **对于自托管、GCP EU、GCP APAC、AWS US 和 Azure US SaaS**
>
> 更新以下自托管安装、GCP EU (`eu.api.smith.langchain.com`)、GCP APAC (`apac.api.smith.langchain.com`)、AWS US (`aws.api.smith.langchain.com`) 或 Azure US (`azure.api.smith.langchain.com`) 请求中的 LangSmith URL。

目标是一个命名配置，告诉 LangSmith 将导出的跟踪数据写入何处。你[create a destination](/langsmith/data-export#1-create-a-destination)一次，然后在[creating export jobs](/langsmith/data-export#2-create-an-export-job)时通过ID引用它。 LangSmith 目前支持 S3 和任何与 S3 兼容的存储桶（例如 GCS 或 MinIO）作为目标。导出的数据以 [Parquet](https://parquet.apache.org/docs/overview/) 柱状格式写入，并包含与 [Run data format](/langsmith/run-data-format) 等效的字段。

此页面涵盖：

* [configuration fields](#configuration-fields) 需要设置目的地。
* AWS S3 和 GCS 所需的存储桶 [permissions](#permissions-required)。
* 如何通过 API [create a destination](#create-a-destination)，包括特定于提供商的示例和凭证选项。
* 如何在不重新创建目的地的情况下实现[rotate destination credentials](#rotate-destination-credentials)。
* 如何使用 [authenticate to GCS with workload identity](#authenticate-to-gcs-with-workload-identity) 代替 HMAC 密钥。
* 如何在静态凭证、AWS IAM 角色假设和 GCS 工作负载身份之间进行[switch authentication mode](#switch-authentication-mode)。
* 没有批量导出时如何使用[delete a destination](#delete-a-destination)。
* 如何[debug destination errors](#debug-destination-errors)。

## 配置字段配置目标需要以下信息：

* **存储桶名称**：数据将导出到的 S3 存储桶的名称。
* **前缀**：数据将导出到的存储桶内的根前缀。
* **S3 区域**：存储桶的区域 - AWS S3 存储桶必需的。
* **端点 URL**：S3 存储桶的端点 URL — 对于 S3 API 兼容存储桶是必需的。
* **访问密钥**：S3 存储桶的访问密钥。
* **密钥**：S3 存储桶的密钥。
* **在前缀中包含存储桶**（可选）：是否包含存储桶名称作为路径前缀的一部分。默认为`true`。当使用虚拟托管样式端点（其中存储桶名称已存在于端点 URL 中）时，设置为 `false`。
* **S3 配置选项**（`config_kwargs_s3`，可选）：传递给 botocore 的高级 S3 寻址样式和请求设置。最常见的用途是为需要虚拟托管或路径式请求的 S3 兼容服务设置 `addressing_style`：
  * `"virtual"`：存储桶名称是主机名的一部分（例如`bucket.endpoint/key`）。对于某些 S3 兼容服务（例如 Volcengine TOS）是必需的。
  * `"path"`：存储桶名称是 URL 路径的一部分（例如 `endpoint/bucket/key`）。* `"auto"`（默认）：boto3 根据端点决定。

我们支持任何 S3 兼容存储桶。对于非 AWS 存储桶（例如 GCS 或 MinIO），您需要提供终端节点 URL。

## 所需权限

`backend`和`queue`服务都需要对目标存储桶的写访问权限：

* 创建导出目标时，`backend` 服务会尝试将测试文件写入目标存储桶。如果有权限，它将删除测试文件（删除访问权限是可选的）。
* `queue`服务负责批量导出执行并将文件上传到存储桶。

### AWS S3 权限

最低 AWS S3 权限策略依赖于以下权限：

* `s3:PutObject`（必需）：允许将 Parquet 文件写入存储桶。
* `s3:DeleteObject`（可选）：在目标创建期间清理测试文件。如果不存在此权限，则在创建目标后，该文件将保留在 `/tmp` 目录下。
* `s3:GetObject`（可选但推荐）：写入后验证文件大小。
* `s3:AbortMultipartUpload`（可选但推荐）：避免悬空分段上传。

最小 IAM 策略示例：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject"
      ],
      "Resource": [
        "arn:aws:s3:::YOUR_BUCKET_NAME/*"
      ]
    }
  ]
}
```

具有附加权限的推荐 IAM 策略示例：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:GetObject"
      ],
      "Resource": [
        "arn:aws:s3:::YOUR_BUCKET_NAME/*"
      ]
    }
  ]
}
```### Google 云存储 (GCS) 权限

将 GCS 与 S3 兼容的 XML API 结合使用时，需要以下 IAM 权限：

* `storage.objects.create`（必填）：允许将文件写入存储桶。
* `storage.objects.delete`（可选）：在目标创建期间清理测试文件。如果不存在此权限，则在创建目标后，该文件将保留在 `/tmp` 目录下。
* `storage.objects.get`（可选但推荐）：写入后验证文件大小。

这些权限可以通过“存储对象管理员”预定义角色或自定义角色授予。

## 创建目的地

以下示例演示如何使用 cURL 创建目标。将占位符值替换为您的实际配置详细信息。
请注意，凭据将以加密形式安全地存储在我们的系统中。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl --request POST \
  --url 'https://api.smith.langchain.com/api/v1/bulk-exports/destinations' \
  --header 'Content-Type: application/json' \
  --header 'X-API-Key: YOUR_API_KEY' \
  --header 'X-Tenant-Id: YOUR_WORKSPACE_ID' \
  --data '{
    "destination_type": "s3",
    "display_name": "My S3 Destination",
    "config": {
      "bucket_name": "your-s3-bucket-name",
      "prefix": "root_folder_prefix",
      "region": "your aws s3 region",
      "endpoint_url": "your endpoint url for s3 compatible buckets",
      "include_bucket_in_prefix": true // defaults to true, can be omitted
    },
    "credentials": {
      "access_key_id": "YOUR_S3_ACCESS_KEY_ID",
      "secret_access_key": "YOUR_S3_SECRET_ACCESS_KEY"
    }
  }'
```

使用返回的 `id` 在后续批量导出操作中引用该目标。

**如果您在创建目标时收到错误，请参阅 [Debug destination errors](#debug-destination-errors) 了解如何调试此错误的详细信息。**

### 凭证配置

> [!注意]
>
> **需要 LangSmith Helm 版本 `0.10.34` 或更高版本（应用程序版本 `0.10.91` 或更高版本）**除了静态 `access_key_id` 和 `secret_access_key` 之外，我们还支持以下其他凭证格式：

* 要使用包含 AWS 会话令牌的[temporary credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_use-resources.html)，
  创建批量导出目标时另外提供 `credentials.session_token` 密钥。
*（仅限自托管）：要使用基于环境的凭据，例如 [AWS IAM Roles for Service Accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html) (IRSA)，
  创建批量导出目标时，省略请求中的 `credentials` 键。
  在这种情况下，将按照库定义的顺序检查[standard Boto3 credentials locations](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/configuration.html#credentials)。

### AWS S3 存储桶

对于 AWS S3，您可以省略 `endpoint_url` 并提供与您的存储桶区域匹配的区域。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl --request POST \
  --url 'https://api.smith.langchain.com/api/v1/bulk-exports/destinations' \
  --header 'Content-Type: application/json' \
  --header 'X-API-Key: YOUR_API_KEY' \
  --header 'X-Tenant-Id: YOUR_WORKSPACE_ID' \
  --data '{
    "destination_type": "s3",
    "display_name": "My AWS S3 Destination",
    "config": {
      "bucket_name": "my_bucket",
      "prefix": "data_exports",
      "region": "us-east-1"
    },
    "credentials": {
      "access_key_id": "YOUR_S3_ACCESS_KEY_ID",
      "secret_access_key": "YOUR_S3_SECRET_ACCESS_KEY"
    }
  }'
```

### Google GCS XML S3 兼容存储桶

使用 Google 的 GCS 存储桶时，您需要使用 XML S3 兼容 API，并提供 `endpoint_url`
通常是`https://storage.googleapis.com`。
以下是使用与 S3 兼容的 GCS XML API 时的 API 请求示例：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl --request POST \
  --url 'https://api.smith.langchain.com/api/v1/bulk-exports/destinations' \
  --header 'Content-Type: application/json' \
  --header 'X-API-Key: YOUR_API_KEY' \
  --header 'X-Tenant-Id: YOUR_WORKSPACE_ID' \
  --data '{
    "destination_type": "s3",
    "display_name": "My GCS Destination",
    "config": {
      "bucket_name": "my_bucket",
      "prefix": "data_exports",
      "endpoint_url": "https://storage.googleapis.com"
      "include_bucket_in_prefix": true // defaults to true, can be omitted
    },
    "credentials": {
      "access_key_id": "YOUR_S3_ACCESS_KEY_ID",
      "secret_access_key": "YOUR_S3_SECRET_ACCESS_KEY"
    }
  }'
```

请参阅[Google documentation](https://cloud.google.com/storage/docs/interoperability#xml_api)了解更多信息

要导出到没有 HMAC 密钥的 GCS，请使用 [workload identity](#authenticate-to-gcs-with-workload-identity) 而不是 `credentials`。

### 具有虚拟托管样式寻址的 S3 兼容存储桶某些 S3 兼容服务（例如 Volcengine TOS）需要虚拟托管样式寻址，其中存储桶名称是主机名的一部分，而不是 URL 路径。使用 `config_kwargs_s3` 和 `addressing_style: "virtual"` 来启用此功能：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl --request POST \
  --url 'https://api.smith.langchain.com/api/v1/bulk-exports/destinations' \
  --header 'Content-Type: application/json' \
  --header 'X-API-Key: YOUR_API_KEY' \
  --header 'X-Tenant-Id: YOUR_WORKSPACE_ID' \
  --data '{
    "destination_type": "s3",
    "display_name": "My Volcengine TOS Destination",
    "config": {
      "bucket_name": "my_bucket",
      "prefix": "data_exports",
      "endpoint_url": "https://tos-s3-cn-beijing.volces.com",
      "config_kwargs_s3": {
        "addressing_style": "virtual"
      }
    },
    "credentials": {
      "access_key_id": "YOUR_ACCESS_KEY_ID",
      "secret_access_key": "YOUR_SECRET_ACCESS_KEY"
    }
  }'
```

### 具有虚拟托管样式端点的 S3 兼容存储桶

如果您的终端节点 URL 已包含存储桶名称（虚拟托管样式），请将 `include_bucket_in_prefix` 设置为 `false` 以避免在路径中重复存储桶名称：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl --request POST \
  --url 'https://api.smith.langchain.com/api/v1/bulk-exports/destinations' \
  --header 'Content-Type: application/json' \
  --header 'X-API-Key: YOUR_API_KEY' \
  --header 'X-Tenant-Id: YOUR_WORKSPACE_ID' \
  --data '{
    "destination_type": "s3",
    "display_name": "My Virtual-Hosted Destination",
    "config": {
      "bucket_name": "my_bucket",
      "prefix": "data_exports",
      "endpoint_url": "https://my_bucket.s3.us-east-1.amazonaws.com",
      "include_bucket_in_prefix": false
    },
    "credentials": {
      "access_key_id": "YOUR_S3_ACCESS_KEY_ID",
      "secret_access_key": "YOUR_S3_SECRET_ACCESS_KEY"
    }
  }'
```

## 轮换目标凭证

使用 `PATCH /api/v1/bulk-exports/destinations/{destination_id}` 更新现有目标上的凭据。这使您可以轮换或替换凭据，而无需重新创建目标或其关联的批量导出。目标配置（存储桶、前缀、区域、端点等）未更改 - 仅替换了凭证。

### 凭证轮换行为

转换不是瞬时的：

* **新的批量导出运行** 在 PATCH 完成后立即使用更新的凭据。
* **已经在运行批量导出运行** 继续使用以前的凭据，直到完成。
* **在过渡期间，两组凭证同时有效**。此窗口持续到单次批量导出运行的最大运行时间。相应地规划您的轮换：旧凭证必须保持有效，直到所有运行中的运行完成。

### 请求

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl --request PATCH \
  --url 'https://api.smith.langchain.com/api/v1/bulk-exports/destinations/{destination_id}' \
  --header 'Content-Type: application/json' \
  --header 'X-API-Key: YOUR_API_KEY' \
  --header 'X-Tenant-Id: YOUR_WORKSPACE_ID' \
  --data '{
    "credentials": {
      "access_key_id": "YOUR_NEW_ACCESS_KEY_ID",
      "secret_access_key": "YOUR_NEW_SECRET_ACCESS_KEY"
    }
  }'
```

`session_token` 字段是可选的，您可以为 [temporary credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_use-resources.html) 添加该字段。

[**Required permission**](/langsmith/organization-workspace-operations#bulk-exports)：`bulk-exports:manage`。

在存储新凭据之前，LangSmith 通过使用现有目标配置对存储桶执行测试写入来验证它们。如果凭据没有足够的写入权限，请求将失败并显示`400`。如果请求失败，请参考[Debug destination errors](#debug-destination-errors)。

### 回应

返回更新后的目标对象。凭证值永远不会返回 - 只有凭证字段名称包含在 `credentials_keys` 下的响应中。

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "id": "destination-uuid",
  "tenant_id": "tenant-uuid",
  "created_at": "2025-01-01T00:00:00Z",
  "updated_at": "2025-06-01T00:00:00Z",
  "credentials_keys": ["access_key_id", "secret_access_key"]
}
```

### 轮换清单

1. 在您的云提供商中配置新凭据，并具有对目标存储桶和前缀的写入权限。
2. 使用新凭证调用 PATCH 端点。 LangSmith 在保存之前验证它们。
3. 保持旧凭证处于活动状态，直到所有正在进行的批量导出运行完成（直至[maximum run duration](/langsmith/data-export-monitor#automatic-retry-behavior)）。
4. 一旦没有运行使用旧凭据，则撤销旧凭据。

## 使用 AWS IAM 角色进行身份验证AWS IAM 角色假设允许 GCP 托管的 LangSmith SaaS 和 [BYOC](/langsmith/byoc) AWS 和 GCP 数据平面导出到 S3，而无需存储静态 AWS 凭证。配置信任 LangSmith 的 AWS 角色，然后在创建或更新目标时提供其 ARN。

传递 `aws_role_arn` 而不是 `credentials` 以使用 IAM 角色假设。

> [!注意]
>
> IAM 角色假设可在 GCP 托管的 LangSmith SaaS 以及 BYOC AWS 和 GCP 数据平面上使用。它不适用于 AWS 托管的 SaaS、BYOC Azure 数据平面或自托管部署。在 BYOC 上，该角色需要不同的信任策略。参见[IAM role on BYOC](#iam-role-on-byoc)。

### 创建AWS角色

创建一个具有信任策略的 AWS IAM 角色，该策略允许来自您所在区域的三个主体 ID 的 Web 身份联合。授予角色对导出存储桶的访问权限。选择您的 LangSmith 区域以使用相应的主题 ID。每个 Terraform 示例都使用所需的最低 `s3:PutObject` 权限：

```hcl US theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
resource "aws_iam_role" "langsmith_bulk_export" {
  name                 = "langsmith-bulk-export"
  max_session_duration = 43200

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Federated = "accounts.google.com" }
      Action    = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = {
          "accounts.google.com:oaud" = "langsmith-bulk-export"
          "accounts.google.com:sub" = [
            "110136955440523778103",
            "116331607438151298187",
            "115251468294701876731",
          ]
        }
      }
    }]
  })

  inline_policy {
    name = "langsmith-bulk-export-s3"
    policy = jsonencode({
      Version = "2012-10-17"
      Statement = [{
        Effect   = "Allow"
        Action   = "s3:PutObject"
        Resource = "arn:aws:s3:::YOUR_BUCKET_NAME/*"
      }]
    })
  }
}
```

```hcl EU theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
resource "aws_iam_role" "langsmith_bulk_export" {
  name                 = "langsmith-bulk-export"
  max_session_duration = 43200

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Federated = "accounts.google.com" }
      Action    = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = {
          "accounts.google.com:oaud" = "langsmith-bulk-export"
          "accounts.google.com:sub" = [
            "110207823358662523645",
            "115689110758588220909",
            "109691164801275818274",
          ]
        }
      }
    }]
  })

  inline_policy {
    name = "langsmith-bulk-export-s3"
    policy = jsonencode({
      Version = "2012-10-17"
      Statement = [{
        Effect   = "Allow"
        Action   = "s3:PutObject"
        Resource = "arn:aws:s3:::YOUR_BUCKET_NAME/*"
      }]
    })
  }
}
```

```hcl APAC theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
resource "aws_iam_role" "langsmith_bulk_export" {
  name                 = "langsmith-bulk-export"
  max_session_duration = 43200

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Federated = "accounts.google.com" }
      Action    = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = {
          "accounts.google.com:oaud" = "langsmith-bulk-export"
          "accounts.google.com:sub" = [
            "105923862603785245337",
            "114288557158507552617",
            "116622461022404604716",
          ]
        }
      }
    }]
  })

  inline_policy {
    name = "langsmith-bulk-export-s3"
    policy = jsonencode({
      Version = "2012-10-17"
      Statement = [{
        Effect   = "Allow"
        Action   = "s3:PutObject"
        Resource = "arn:aws:s3:::YOUR_BUCKET_NAME/*"
      }]
    })
  }
}
```

请参阅[AWS S3 permissions](#aws-s3-permissions)了解可选权限。

### IAM 在 BYOC 上的角色

在 [BYOC](/langsmith/byoc) 数据平面上，您的数据平面自己的身份承担您的角色。 LangSmith 的服务帐户没有。授予该角色与上述相同的 S3 权限，然后为数据平面的云设置信任策略。#### AWS 数据平面

数据平面的工作负载角色承担您的角色。它只能承担带有 `LangSmithBulkExport=true` 标签的角色，并且只能具有外部 ID。 LangSmith 将您的工作区 ID 作为外部 ID 发送。会话持续一小时，LangSmith会自动续订。

如果您的数据平面使用[bring your own IAM](/langsmith/byoc-byoiam-aws)，请将[⟦T73⟧ Terraform module](https://github.com/langchain-ai/terraform/tree/main/modules/byoc/aws/byoiam)升级到最新版本并重新应用。早期版本不允许工作负载角色承担批量导出角色。

要进行此设置：

1. 将值为 `true` 的标签 `LangSmithBulkExport` 添加到角色。
2. 在数据平面的 AWS 账户中找到工作负载角色的 ARN：
   * **LangSmith 托管 IAM：** `<data-plane-prefix>-smith-workload-iam-role`，例如 `prod-1a2b3c4d-smith-workload-iam-role`。其他角色，例如`<data-plane-prefix>-playground-smith-workload-iam-role`，服务于其他工作负载。
   * **带上您自己的 IAM：** `byoc-smith-workload-iam-role`，除非您重命名它。
3. 添加信任策略，让工作负载角色代入您的角色，并使用您的 LangSmith 工作区 ID 作为外部 ID：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "<workload-role-arn>"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "<your-langsmith-workspace-id>"
        }
      }
    },
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "<workload-role-arn>"
      },
      "Action": "sts:TagSession"
    }
  ]
}
```

> [!警告]
>
> 由于工作负载角色标记其会话，因此策略还必须在单独的语句中允许 `sts:TagSession`，而无需 `sts:ExternalId` 条件。如果没有该声明，AWS 就会否认角色假设。

#### GCP 数据平面数据平面的应用服务帐户通过 Web 身份联合承担您的角色，就像在 GCP 托管的 SaaS 上一样。信任策略使用该服务帐户的唯一 ID，而不是 LangSmith 主题 ID。应用程序服务帐户是 `lsa-<suffix>@<project-id>.iam.gserviceaccount.com`，如果您使用自带的 IAM，则为 `langsmith-workload@<project-id>.iam.gserviceaccount.com`。

1. 获取服务帐户的唯一ID：

   ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   gcloud iam service-accounts describe <app-service-account-email> --format='value(uniqueId)'
   ```

2. 添加允许通过该 ID 进行 Web 身份联合的信任策略：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Federated": "accounts.google.com" },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "accounts.google.com:oaud": "langsmith-bulk-export",
          "accounts.google.com:sub": "<app-service-account-unique-id>"
        }
      }
    }
  ]
}
```

该角色的最长会话持续时间必须为 12 小时。

## 使用工作负载身份向 GCS 进行身份验证

> [!注意]
>
> GCS 工作负载身份在 BYOC 部署中不可用。

工作负载身份允许 LangSmith 导出到 GCS 存储桶，而无需 HMAC 密钥。目标名称为 [outbound identity](/langsmith/outbound-identities)，Google Cloud Workload Identity Federation 将身份的短期令牌交换为 Google 访问令牌。 LangSmith 不存储目的地的 Google 凭据。

1. [Create an outbound identity](/langsmith/outbound-identities#create-an-outbound-identity)。每个目的地使用一个，如果设置了 `allowed_urls`，请包括 `https://sts.googleapis.com`，并且不限于代理。

2.[Trust the identity from Google Cloud](/langsmith/outbound-identities#trust-an-identity-from-google-cloud)。

3. 向身份的主体或其模拟的服务帐户授予对存储桶的写访问权限：

   ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   gcloud storage buckets add-iam-policy-binding gs://<bucket> \
     --role roles/storage.objectCreator \
     --member "principal://iam.googleapis.com/projects/<project_number>/locations/global/workloadIdentityPools/langsmith/subject/ws:<workspace_id>:identity:<identity_id>"
   ```

   添加`roles/storage.objectViewer`，以便LangSmith可以读回每个导出文件的大小，如[GCS permissions](#google-cloud-storage-gcs-permissions)中所述。4. 创建目标，如下所述。

### 创建目的地

在`config`中传递`gcp_workload_identity_provider`和`outbound_identity_id`而不是`credentials`。提供者值是其资源名称，以`//iam.googleapis.com/`开头。将 `endpoint_url` 设置为 `https://storage.googleapis.com`。仅当您配置了模拟时才添加 `gcp_service_account_email`：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl --request POST \
  --url 'https://api.smith.langchain.com/api/v1/bulk-exports/destinations' \
  --header 'Content-Type: application/json' \
  --header 'X-API-Key: YOUR_API_KEY' \
  --header 'X-Tenant-Id: YOUR_WORKSPACE_ID' \
  --data '{
    "destination_type": "s3",
    "display_name": "My GCS Destination",
    "config": {
      "bucket_name": "my_bucket",
      "prefix": "data_exports",
      "endpoint_url": "https://storage.googleapis.com",
      "gcp_workload_identity_provider": "//iam.googleapis.com/projects/<project_number>/locations/global/workloadIdentityPools/langsmith/providers/langsmith",
      "outbound_identity_id": "<identity_id>",
      "gcp_service_account_email": "langsmith-export@my-project.iam.gserviceaccount.com"
    }
  }'
```

`gcp_workload_identity_provider` 和`outbound_identity_id` 一起设置，不能与`credentials` 或`aws_role_arn` 组合。由于 GCS 端点未命名存储桶，因此目标端必须设置 `bucket_name` 并将 `include_bucket_in_prefix` 保留为默认值 `true`。与其他目的地一样，LangSmith 在保存目的地之前写入测试文件。

### 自托管部署

自托管部署需要[Outbound identities: self-hosted deployments](/langsmith/outbound-identities#self-hosted-deployments)中的设置，并且还必须能够达到`https://storage.googleapis.com`。

## 切换认证模式

在静态凭证 [AWS IAM role assumption](#authenticate-with-an-aws-iam-role) 和 [GCS workload identity](#authenticate-to-gcs-with-workload-identity) 之间切换现有目标，而无需重新创建它。使用`PATCH /api/v1/bulk-exports/destinations/{destination_id}`。

[**Required permission**](/langsmith/organization-workspace-operations#bulk-exports)：`bulk-exports:manage`。

LangSmith支持三种互斥模式：* **静态凭证** (`credentials`)：`access_key_id` 和 `secret_access_key`（带有可选的 `session_token` 用于临时凭证）。
* **IAM 角色假设** (`aws_role_arn`)：LangSmith 假设指定的 AWS IAM 角色，因此不存储静态凭证。
* **GCS 工作负载身份**（`gcp_workload_identity_provider` 和 `outbound_identity_id`，以及可选的 `gcp_service_account_email`）：LangSmith 作为出站身份向 GCS 进行身份验证，因此不会存储静态凭据。

在 PATCH 主体中只提供一种模式。 LangSmith清除其他。

在切换之前，请确保新的身份验证配置对目标存储桶具有写入权限。 LangSmith 在保存之前通过测试写入验证配置。

### 从静态凭证切换到 AWS IAM 角色

在 PATCH 正文中提供 `aws_role_arn`。这将清除以前存储的所有凭据。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl --request PATCH \
  --url 'https://api.smith.langchain.com/api/v1/bulk-exports/destinations/{destination_id}' \
  --header 'Content-Type: application/json' \
  --header 'X-API-Key: YOUR_API_KEY' \
  --header 'X-Tenant-Id: YOUR_WORKSPACE_ID' \
  --data '{
    "aws_role_arn": "arn:aws:iam::123456789012:role/LangSmithBulkExportRole"
  }'
```

### 从 AWS IAM 角色切换到静态凭证

在 PATCH 主体中提供一个 `credentials` 对象。这会清除存储的角色 ARN。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl --request PATCH \
  --url 'https://api.smith.langchain.com/api/v1/bulk-exports/destinations/{destination_id}' \
  --header 'Content-Type: application/json' \
  --header 'X-API-Key: YOUR_API_KEY' \
  --header 'X-Tenant-Id: YOUR_WORKSPACE_ID' \
  --data '{
    "credentials": {
      "access_key_id": "YOUR_NEW_ACCESS_KEY_ID",
      "secret_access_key": "YOUR_NEW_SECRET_ACCESS_KEY"
    }
  }'
```

### 从 HMAC 密钥切换到 GCS 工作负载身份首先[Set up workload identity](#authenticate-to-gcs-with-workload-identity)，然后在 PATCH 正文中提供提供者和身份。这将清除存储的 HMAC 密钥。目的地必须已在 `true` 设置 `bucket_name` 和 `include_bucket_in_prefix`。 PATCH 无法更改这些字段，因此如果存储桶名称位于 `prefix` 中，请改为创建一个新目标。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl --request PATCH \
  --url 'https://api.smith.langchain.com/api/v1/bulk-exports/destinations/{destination_id}' \
  --header 'Content-Type: application/json' \
  --header 'X-API-Key: YOUR_API_KEY' \
  --header 'X-Tenant-Id: YOUR_WORKSPACE_ID' \
  --data '{
    "gcp_workload_identity_provider": "//iam.googleapis.com/projects/<project_number>/locations/global/workloadIdentityPools/langsmith/providers/langsmith",
    "outbound_identity_id": "<identity_id>"
  }'
```

### 切换期间的行为

切换身份验证模式时，适用[credential rotation](#credential-rotation-behavior)中描述的相同转换行为：

* **新的批量导出运行** 在 PATCH 完成后立即使用新的身份验证模式。
* **已经运行的批量导出运行** 继续使用以前的身份验证模式，直到完成。

如果由于新配置没有足够的写入权限而导致测试写入失败，则请求返回`400`。

## 删除目的地

> [!注意]
>
> 在自托管 LangSmith 上，删除目标需要 Helm 版本 `0.17.0` 或更高版本（应用程序版本 `0.17.29` 或更高版本）。

使用 `DELETE /api/v1/bulk-exports/destinations/{destination_id}` 删除不再需要的目的地。删除目的地需要`bulk-exports:manage`[permission](/langsmith/organization-workspace-operations#bulk-exports)。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl --request DELETE \
  --url 'https://api.smith.langchain.com/api/v1/bulk-exports/destinations/{destination_id}' \
  --header 'X-API-Key: YOUR_API_KEY' \
  --header 'X-Tenant-Id: YOUR_WORKSPACE_ID'
```

当目标被删除或工作区中不存在具有该 ID 的目标时，请求将返回 `204`。您只能删除从未被批量导出使用过的目标。如果任何批量导出引用目标，无论其状态如何，包括 `Completed` 和 `Cancelled`，请求都会返回 `409`。批量导出本身无法删除。一旦导出使用目标，API 就无法删除该目标。

要停止写入已使用的目的地，[cancel](/langsmith/data-export-monitor#stop-an-export)其导出。

## 调试目标错误

目的地 API 端点将验证目的地和凭证是否有效以及写入访问权限
存在于桶中。

如果您收到错误，并且想要调试此错误，您可以使用 [AWS CLI](https://aws.amazon.com/cli/)
测试与存储桶的连接。您应该能够使用相同的 CLI 编写文件
您提供给上述目的地 API 的数据。

**AWS S3：**

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
aws configure

# set the same access key credentials and region as you used for the destination
> AWS Access Key ID: <access_key_id>
> AWS Secret Access Key: <secret_access_key>
> Default region name [us-east-1]: <region>

# List buckets
aws s3 ls /

# test write permissions
touch ./test.txt
aws s3 cp ./test.txt s3://<bucket-name>/tmp/test.txt
```

**GCS 兼容铲斗：**

您需要提供带有 `--endpoint-url` 选项的端点_url。
对于 GCS，`endpoint_url` 通常为 `https://storage.googleapis.com`：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
aws configure

# set the same access key credentials and region as you used for the destination
> AWS Access Key ID: <access_key_id>
> AWS Secret Access Key: <secret_access_key>
> Default region name [us-east-1]: <region>

# List buckets
aws s3 --endpoint-url=<endpoint_url> ls /

# test write permissions
touch ./test.txt
aws s3 --endpoint-url=<endpoint_url> cp ./test.txt s3://<bucket-name>/tmp/test.txt
```

### 常见错误

以下是一些常见错误：|错误|描述 |
| - | - |
|访问被拒绝 | Blob 存储凭据或存储桶无效。当提供的访问密钥和秘密密钥组合没有访问指定存储桶或执行所需操作的必要权限时，会发生此错误。 |
|存储桶无效 |指定的 Blob 存储桶无效。当存储桶不存在或没有足够的访问权限来对存储桶执行写入操作时，会引发此错误。 |
|您提供的密钥 ID 不存在 |提供的 Blob 存储凭据无效。当用于身份验证的访问密钥 ID 不是有效密钥时，会发生此错误。 |
|无效端点 |提供的端点_url 无效。当指定的端点是无效端点时，会引发此错误。仅支持 S3 兼容端点，例如 GCS 的 `https://storage.googleapis.com`、minio 的 `https://play.min.io` 等。如果使用 AWS，则应省略 endpoint_url。 || GCP 工作负载身份被拒绝 | Google Cloud 或 LangSmith 拒绝了目标的工作负载身份。检查出站身份是否存在、已启用、不限于代理，并且如果限制 URL，则允许 `https://sts.googleapis.com`。然后检查提供者是否允许该身份的受众、其属性条件是否与 `ws:<workspace_id>:identity:<identity_id>` 匹配，以及存储桶角色（或服务帐户的 `roles/iam.workloadIdentityUser`）是否已授予该确切主体。错误包含原因，例如`The given credential is rejected by the attribute condition.` |
|在此部署中未配置工作负载身份 | LangSmith 部署无法签署工作负载身份令牌。关于自托管，请参阅[Self-hosted deployments](#self-hosted-deployments)。 |
|无效的BucketName |由于寻址风格不匹配，S3 兼容服务拒绝了该请求。某些服务需要虚拟托管式寻址。在目标配置中设置 `config_kwargs_s3: {"addressing_style": "virtual"}` 来解决此问题。 |

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/data-export-destinations.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。