<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: BYOC onboarding on GCP | https://docs.langchain.com/langsmith/byoc-onboarding-gcp -->

# GCP 上的 BYOC 入门

在您的 GCP 项目中设置 LangSmith BYOC 数据平面，从配置者服务帐户到使用 API 创建、更改和删除数据平面。

GCP 上的 BYOC 在 GCP 项目中运行 LangSmith 数据平面，在 LangSmith US 控制平面上的 [smith.langchain.com](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-byoc-onboarding-gcp) 上。您创建服务帐户 LangSmith 规定，然后使用 LangSmith API 创建数据平面。对于 AWS 上的 BYOC，请参阅 [BYOC onboarding on AWS](/langsmith/byoc-onboarding-aws)。

> [!注意]
>
> GCP 上的 BYOC 位于 [beta](/langsmith/release-stages)。输入和行为可能会在版本之间发生变化。

有关LangSmith在您的项目中部署的内容及其获得的访问权限，请参阅[BYOC architecture on GCP](/langsmith/byoc-architecture-gcp)。

## 开始之前

您需要以下内容：* **在您的组织上启用 BYOC**：在 [smith.langchain.com](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-byoc-onboarding-gcp) 在 LangSmith 中创建一个组织，或重复使用现有组织，并将其组织 ID 发送给 LangChain 团队以启用 BYOC。
* **组织管理员**：创建数据平面需要组织管理员角色以及该用户的 API 密钥。
* **数据平面的 GCP 项目**：使用仅包含 LangSmith 资源的项目。大多数配置者的权限仅适用于名称以`langsmith-`开头的资源，但有些权限涵盖整个项目。如果项目还拥有其他资源，则在[Step 2](#step-2-run-the-terraform-module)中设置`byo_iam = true`。该项目不得已有 `managed_by` 标签密钥，并且必须仅包含 Terraform 模块的一份副本。详情请参阅[What LangChain can and cannot access](/langsmith/byoc-architecture-gcp#what-langchain-can-and-cannot-access)。
* **该项目中的权限**：创建服务帐户、授予项目 IAM 角色、启用 API 和创建标签的权限。标签需要项目上的标签管理员（`roles/resourcemanager.tagAdmin`）。
* **Terraform**：Terraform 1.11.0 或更高版本，使用 Google 提供商 6.0 或更高版本，9.0 之前。
* **GCP 区域**：GCP 上的 BYOC 可以在任何 GCP 区域中运行。如果您需要的区域尚未启用，请联系LangChain团队添加。* **资源位置策略**：如果您的 GCP 组织限制资源位置，请允许数据平面区域和 `us-central1`。数据平面在`us-central1`中创建其到LangSmith的私有服务连接端点。

## 设置数据平面

```mermaid theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
flowchart LR
  A["1. Get the<br>external ID"] --> B["2. Run the<br>Terraform module"]
  B --> C["3. Create the<br>data plane"]
  C --> D["4. Wait until<br>active"]

  classDef process fill:#E5F4FF,stroke:#006DDD,stroke-width:2px,color:#030710
  class A,B,C,D process
```

### 步骤 1. 获取外部 ID

导航到 LangSmith 中的 **设置 > 数据平面**，然后使用 **数据平面** 标题旁边的复制按钮复制外部 ID。不要编造自己的价值。

### 步骤 2. 运行 Terraform 模块

在您的项目中应用[⟦T13⟧ Terraform module](https://github.com/langchain-ai/terraform/tree/main/modules/byoc/gcp/langsmith-byoc-service-account)。该模块：* 启用数据平面使用的 API。如果您在其他地方管理项目的 API，请设置 `enable_apis = false`。
* 创建配置者服务帐户 `langsmith-byoc-provisioner`，其描述设置为您的外部 ID。
* 授予其自定义角色，仅具有配置和拆卸使用的权限。其中大多数仅适用于名称以 `langsmith-` 开头的资源。
* 在项目中创建标签 `managed_by: langsmith`，并仅在具有该标签的 GKE 集群上授予 LangSmith 控制平面服务帐户 `roles/container.admin`。 LangSmith 标记数据平面 GKE 集群及其创建的 Cloud SQL 实例，Postgres 设置帐户的 Cloud SQL 权限仅适用于标记的实例。
* 让 LangSmith 控制平面服务帐户 `byoc-crossplane@langchain-prod.iam.gserviceaccount.com` 通过服务帐户令牌创建者角色来模拟它。该模块不信任其他 LangSmith 身份。

```hcl theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
provider "google" {
  project = "<project-id>"
}

module "langsmith_byoc_service_account" {
  source = "github.com/langchain-ai/terraform//modules/byoc/gcp/langsmith-byoc-service-account?ref=v0.17.103"

  project_id                 = "<project-id>"
  crossplane_service_account = "byoc-crossplane@langchain-prod.iam.gserviceaccount.com"
  external_id                = "<external-id-from-langsmith>"
}

output "provisioner_service_account" {
  value = module.langsmith_byoc_service_account.provisioner_service_account
}
```

LangSmith 需要模块的版本 v0.17.90 或更高版本，这使得配置者可以创建 [Private Google Access](/langsmith/byoc-networking-gcp#private-google-access) 路由。在早期版本中，数据平面仍处于就绪状态，但没有专用 Google 访问权限：Google API 流量解析为公共地址并遵循您的 VPC 路由。如果您应用了早期版本，请重新应用 v0.17.90 或更高版本的模块。要自行创建数据平面服务帐户及其项目角色，请在项目中创建数据平面之前设置 `byo_iam = true`。然后，配置者无法创建服务账户或更改项目 IAM 策略。如果项目拥有非 LangSmith 的资源，请设置它。创建数据平面，并将 `byoiam_enabled` 设置为 `true`。有关更多信息，请参阅[Bring your own IAM](/langsmith/byoc-architecture-gcp#bring-your-own-iam)。

### 步骤 3. 创建数据平面

LangSmith 在配置期间自动将您的项目添加到 Private Service Connect 接受列表中。您无需将项目编号发送至LangChain，也无需等待手动批准即可创建数据平面。

使用组织管理员的 API 密钥，通过 LangSmith API 创建数据平面：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X POST https://api.smith.langchain.com/orgs/current/data-planes \
  -H "X-API-Key: $LANGSMITH_API_KEY" \
  -H "X-Organization-Id: <organization-id>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "prod",
    "region": "<gcp-region>",
    "gcp_project_id": "<project-id>",
    "provisioner_service_account": "langsmith-byoc-provisioner@<project-id>.iam.gserviceaccount.com",
    "vpc_cidr": "10.80.0.0/16",
    "public_load_balancer": false
  }'
```

该请求包含以下字段：|领域 |规则|
| - | - |
| `name` |最多 21 个字符：小写字母、数字和连字符。必须以字母开头，以字母或数字结尾，并且不能以 `internal` 开头。在您的组织中必须是唯一的。 |
| `region` |数据平面的 GCP 区域。 GCP 上的 BYOC 可以在任何 GCP 区域中运行。如果您需要的区域尚未启用，请联系LangChain团队添加。 |
| `gcp_project_id` |来自[Step 2](#step-2-run-the-terraform-module)的项目。 |
| `provisioner_service_account` | `provisioner_service_account` Terraform 输出。一定是在项目里的。 |
| `vpc_cidr` | LangSmith创建的VPC范围。私有 RFC 1918 范围从 `/16` 到 `/18`。 `/16` 或 `/17` 可容纳所有范围，包括 GKE Pod。 `/18` 不得与其 GKE Pod 所在的`192.168.0.0/18` 重叠。参见[Network](/langsmith/byoc-networking-gcp#address-ranges)。 |
| `public_load_balancer` | `true` 用于公共端点。内部端点的`false`（默认）。参见[Choose a public or internal endpoint](#choose-a-public-or-internal-endpoint)。 |
| `byoiam_enabled` |选修的。 `true` 如果您使用`byo_iam = true`应用模块。 |
| `sandboxes_enabled` |选修的。 `true` 在数据平面中部署[LangSmith sandboxes](/langsmith/sandboxes)。默认为`false`。 |
| `mtu_bytes` |选修的。 VPC MTU，从 1300 到 8896。将其设置为匹配对等集线器或与较小的 MTU 互连，例如 1440。默认为 GCP 默认值 1460。请参阅[MTU](/langsmith/byoc-networking-gcp#mtu)。 || `custom_hostname` |选修的。您拥有的域中的主机名（例如 `langsmith.example.com`），用于为数据平面提供服务，而不是 LangChain BYOC 主机名。需要`certificate_secret_id`。参见[Use a custom domain](#use-a-custom-domain)。 |
| `certificate_secret_id` |需要`custom_hostname`。保存主机名证书的项目中 Secret Manager 密钥的 ID。它必须以 `ls-` 开头，且最多 100 个字符。 |

API 返回 `202` 以及数据平面的 `id`、`api_url` 和 `status`。在接受请求之前，LangSmith 检查它是否可以模拟配置程序，并且配置程序位于项目中并带有您的外部 ID。如果检查失败，响应会指出问题所在。参见[Troubleshoot create errors](#troubleshoot-create-errors)。

### 步骤 4. 等待激活

LangSmith 配置项目中的基础设施。数据平面状态从`requested`移动到`provisioning`再到`active`。在 **设置 > 数据平面** 中或使用 `GET /orgs/current/data-planes/<id>` 进行跟踪。

> [!注意]
>
> 配置最多可能需要 3 小时。 3小时后，状态变为`provisioning_failed`。如果发生这种情况，请联系 LangChain 团队。

数据平面激活后，其中会出现一个名为`dp-<data_plane_name>`的工作空间，您可以创建更多工作空间。参见[Organizations, data planes, and workspaces](/langsmith/byoc-usage#organizations-data-planes-and-workspaces)。

## 使用您的数据平面

### 查找数据平面 URL数据平面URL是数据平面的`api_url`：`https://<first 8 characters of the data plane ID>.gcp.langchain-byoc.com`。您还可以在 **设置 > 数据平面** 中找到它。

如果您使用 [custom domain](#use-a-custom-domain) 创建数据平面，则 `api_url` 为 `https://<your hostname>`。

要将应用程序和 API 客户端指向数据平面，请参阅[BYOC usage](/langsmith/byoc-usage)。

### 选择公共或内部端点

您在创建数据平面时选择端点类型：

* **公共**：用户从互联网到达数据平面。
* **内部**（默认）：入口位于内部负载均衡器上，主机名仅在数据平面 VPC 内部解析。将您的网络连接到该 VPC（例如使用 VPC 对等互连或 Cloud VPN），并从您的网络解析主机名。参见[Connect your network](/langsmith/byoc-networking-gcp#connect-your-network)。

来自数据平面的出站流量通过具有静态 IP 地址的 Cloud NAT 离开，因此您可以将数据平面列入白名单。对于数据平面所需的目的地，请参阅[Outbound traffic](/langsmith/byoc-networking-gcp#outbound-traffic)。

### 使用自定义域默认情况下，数据平面通过 LangChain BYOC 主机名以及由 LangSmith 管理的证书提供服务。要使用您自己域中的主机名提供服务，请在 [create the data plane](#step-3-create-the-data-plane) 时，在 UI 中的 **自定义主机名** 和 **证书秘密** 字段中或通过 API 的创建请求中输入主机名和证书的 Secret Manager 密钥。创建后您无法添加、更改或删除自定义域。

通过自定义域，您拥有 DNS 记录和证书。 LangSmith 不创建公共 DNS 区域，也不为主机名创建证书。主机名不能位于 LangChain 域中，例如 `langchain-byoc.com`、`langchain.com` 或 `langchain.dev`。

> [!警告]
>
> 使用自定义域，您可以管理证书和 DNS 记录。 LangChain 不对因证书过期、吊销或无效、或者由您管理的 DNS 记录、区域或提供商导致的停机负责。

#### 准备证书

证书必须包含主机名。如果您使用或稍后可能启用[scale-to-zero deployments](/langsmith/byoc-serverless-dedicated#enable-scale-to-zero)，则它还必须覆盖`*.<hostname>`，例如`*.langsmith.example.com`。> [!警告]
>
> 使用来自公众信任的证书颁发机构的证书。不支持由私人或内部公司证书颁发机构颁发的证书。如果您需要一个，[contact LangChain support](https://support.langchain.com)。

在创建数据平面之前或之后，将证书存储在数据平面项目中的 Secret Manager 中：

1. 将证书、其中间证书和未加密的私钥合并到一个 PEM 文件中。密钥可以是 PKCS#8、PKCS#1 或 SEC1。

2. 创建一个 ID 以`ls-`开头的 Secret，以 PEM 文件作为其第一个版本：

   ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   gcloud secrets create ls-langsmith-tls \
     --project=<project-id> \
     --data-file=bundle.pem
   ```

3. 创建数据平面时，在 UI 中或通过 API 输入密钥 ID 作为证书密钥。

数据平面不等待秘密。无论哪种方式，它都会变成 `active`，一旦数据平面读取机密，主机名上的 HTTPS 就会起作用。

要续订证书，请将新版本添加到同一密钥中。数据平面每小时读取最新版本。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
gcloud secrets versions add ls-langsmith-tls \
  --project=<project-id> \
  --data-file=bundle.pem
```

#### 添加 DNS 记录

将您的主机名指向 DNS 区域中数据平面的入口地址。要添加的记录在配置期间出现：* **在 LangSmith** 中：导航到 **设置 > 数据平面**，在数据平面上选择 **设置**，然后打开 **自定义域** 选项卡。
* **通过API**：从`GET /orgs/current/data-planes/<id>`读取`custom_domain.dns_records`。

该列表有一个 `A` 主机名记录。通过零规模部署，它还具有 `*.<hostname>` 的 `A` 记录。只要数据平面运行，就将记录保留在适当的位置。

使用 [internal endpoint](#choose-a-public-or-internal-endpoint)，主机名已在数据平面 VPC 内解析。将记录添加到您的网络使用的私有 DNS，以便主机名解析您的用户和应用程序的连接位置。

### 更改数据平面设置

在 GCP 上，您可以更改维护时段和入口许可名单。 Blob TTL、队列 OIDC 和网络防火墙设置不可用。

要编辑数据平面的设置：

1. 导航到 **设置 > 数据平面**。
2. 找到您的数据平面并选择**设置**。
3. 打开要更改的设置的选项卡，然后保存。

您还可以使用 [Update data plane settings](/langsmith/smith-api/data_planes/update-data-plane-settings) 端点。

#### 维护窗口维护时段为 UTC 两小时，整点，例如 `sun:07:00-sun:09:00`。它适用于 Cloud SQL 和 Memorystore，其窗口持续一小时，因此 LangSmith 仅使用开始。当它被取消设置时，Google 会选择该窗口。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X PATCH https://api.smith.langchain.com/orgs/current/data-planes/<id> \
  -H "X-API-Key: $LANGSMITH_API_KEY" \
  -H "X-Organization-Id: <organization-id>" \
  -H "Content-Type: application/json" \
  -d '{"maintenance_window": "sun:07:00-sun:09:00"}'
```

GKE 节点在 GKE `REGULAR` 发布通道上自动升级。

#### 入口允许列表

在 **Ingress** 选项卡上，您可以限制负载均衡器接受的源 IP 范围。最多添加 50 个 IPv4 CIDR 范围。然后，负载均衡器仅在端口 443 上接受来自这些范围的流量。

* **空列表**：负载均衡器允许所有源。
* **数据平面范围**：始终允许 GKE 节点和 Pod 范围，因此数据平面内的服务仍然可以到达负载均衡器。
* **内部终端节点**：添加您的用户和应用程序连接的专用范围，例如对等 VPC 的范围或通过 Cloud VPN 连接的网络的范围。

通过API发送`ingress.allowed_source_cidrs`：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X PATCH https://api.smith.langchain.com/orgs/current/data-planes/<id> \
  -H "X-API-Key: $LANGSMITH_API_KEY" \
  -H "X-Organization-Id: <organization-id>" \
  -H "Content-Type: application/json" \
  -d '{"ingress": {"allowed_source_cidrs": ["203.0.113.0/24"]}}'
```> [!警告]
>
> * API 更新取代了整个列表。包括您想要保留的每个范围，否则负载均衡器将停止接受您遗漏的范围中的流量。
> * 请勿直接在 GCP 中编辑负载均衡器防火墙规则。 LangSmith 定期协调数据平面并恢复对托管资源的任何手动更改。

## 解决创建错误

创建请求返回以下错误代码：

|代码| HTTP |原因 |修复 |
| - | - | - | - |
| `gcp_permissions` | 403 | 403 LangSmith 无法冒充配置者，或者配置者缺乏权限。 |应用 Terraform 模块，并选中`crossplane_service_account`。 |
| `gcp_api_disabled` | 400 |项目中禁用了所需的 API。 |启用消息中指定的 API，或保留`enable_apis = true`。 |
| `gcp_project_not_found` | 400 |该项目不存在，或者配置者看不到它。 |检查`gcp_project_id`。 |
| `gcp_service_account_not_found` | 400 |项目中不存在配置者服务帐户。 |检查`provisioner_service_account`和`gcp_project_id`。 |
| `gcp_provisioner_project_mismatch` | 400 |配置者位于不同的项目中。 |使用在数据平面项目中创建的模块的配置程序。 || `gcp_provisioner_not_owned` | 403 | 403配置者的描述不是您的外部 ID。 |使用 **设置 > 数据平面** 中的外部 ID 重新应用模块。 |
| `byoiam_validation` | 400 | `byoiam_enabled` 是 `true`，但该项目缺少 LangSmith 服务帐户。 |应用带有`byo_iam = true`的模块。 |
| `gcp_policy_denied` | 403 | 403组织策略拒绝了请求，例如资源位置限制。 |在策略中允许数据平面区域和`us-central1`。 |
| `gcp_throttled` | 429 | 429 GCP 速率限制了请求。 |一分钟后重试。 |
| `gcp_unavailable` | 502 | 502 GCP 返回错误。 |一分钟后重试。 |
| `organization_admin_required` | 403 | 403 API 密钥的用户不是组织管理员。 |使用组织管理员的 API 密钥。 |
| `organization_external_id_missing` | 409 | 409未为您的组织设置 BYOC。 |联系LangChain团队。 |
| `data_plane_name_taken` | 409 | 409您的组织已有一个具有此名称的数据平面。 |选择另一个`name`。 |

字段验证失败的请求（例如未启用的区域、与 GKE Pod 范围重叠的 `/18` `vpc_cidr` 或 `mtu_bytes` 超出范围）会返回 `400` 以及字段和原因。

## 删除数据平面> [!警告]
>
> 在删除LangSmith中的数据平面之前，请勿销毁Terraform模块。 LangSmith需要配置者删除数据平面资源。

删除数据平面：

1. 删除`DELETE /orgs/current/data-planes/<id>`数据平面。您可以在`active`、`provisioning`、`provisioning_failed` 时将其删除。 LangSmith 删除它在项目中创建的资源（数据除外）：Cloud Storage 存储桶与其对象一起保留，并且 Cloud SQL 备份比实例的寿命更长。参见[What teardown keeps](#what-teardown-keeps)。
2. 等待数据平面从 **设置 > 数据平面** 消失。
3. 如果没有其他数据平面使用该项目，则运行`terraform destroy`。

### 拆解保留了什么

拆卸将数据平面的数据保留在您的项目中：

* **Cloud Storage 存储桶**：存储桶及其对象保留。其标签包括数据平面ID。
* **最终 Cloud SQL 备份**：Cloud SQL 在删除实例时进行最终备份，并保留 365 天。
* **自动 Cloud SQL 备份**：实例的自动备份会保留，并每天过期一次。

LangSmith 以后不会删除它们，`terraform destroy` 也不会。当您不再需要它们时，请自行删除它们。

## 获取帮助

当某些功能不起作用时，[contact LangChain support](https://support.langchain.com)：* 您的组织 ID 和数据平面名称。
* 你做了什么，发生了什么。
* 错误消息、屏幕截图和时间戳。
* 对于配置问题：您的 GCP 项目 ID、项目编号和区域。

## 另请参阅

* [BYOC architecture on GCP](/langsmith/byoc-architecture-gcp)
* [BYOC networking on GCP](/langsmith/byoc-networking-gcp)
* [BYOC overview](/langsmith/byoc)
* [BYOC usage](/langsmith/byoc-usage)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/byoc-onboarding-gcp.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。