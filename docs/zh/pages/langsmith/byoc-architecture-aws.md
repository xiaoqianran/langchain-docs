<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: BYOC architecture on AWS | https://docs.langchain.com/langsmith/byoc-architecture-aws -->

# AWS 上的 BYOC 架构

如何跨 AWS 账户中的 LangChain 控制平面和数据平面构建 LangSmith BYOC 部署。

AWS 上的 BYOC 在您的 AWS 账户中运行 LangSmith 数据平面，而 LangChain 在其自己的云中的 `us-east-2` 中运行控制平面。您的跟踪数据保留在您的帐户中。本页介绍了每个平面的组件、它们如何通信以及您帐户中的 LangChain 规定。对于其他云，请参阅[BYOC architecture on GCP](/langsmith/byoc-architecture-gcp)和[BYOC architecture on Azure](/langsmith/byoc-architecture-azure)。

要设置数据平面，请遵循[BYOC onboarding on AWS](/langsmith/byoc-onboarding-aws)。

## 控制平面和数据平面模型

**控制平面**在LangChain的云中运行，并处理身份验证、组织配置和计费。它配置、监控和编排您的部署，但不保存任何敏感的应用程序数据。

**数据平面**在您的 AWS 账户中运行，并摄取、存储和查询您的所有敏感应用程序数据。它保存您的 VPC、EKS 集群、数据库和其他资源。

下表总结了拆分情况：|飞机|它在哪里运行 |它包含什么 |
| - | - | - |
| **控制平面** | LangChain的云，`us-east-2` |身份验证、组织和工作区配置、计费和使用元数据、LangSmith API 密钥以及静态前端资产 |
| **数据平面** |您选择的区域中的 AWS 账户 |跟踪、提示、数据集、评估器、实验、见解运行、注释队列、代理部署、工作区机密和其他应用程序数据 |

![BYOC architecture diagram. The LangSmith UI and the client apps in your application VPC both reach the data plane over one private connection, using PrivateLink, VPC peering, or Tailscale, which terminates at a network load balancer. The load balancer feeds an Istio ingress in an EKS cluster in your AWS account, which routes to the LangSmith services that run the backend, SmithDB, and sandboxes, and those services read and write S3, RDS, and ElastiCache. The LangChain cloud control plane holds Crossplane, on-call engineers, alerting, and the LangSmith control plane services. It reaches the cluster over PrivateLink for scaling and upgrades, receives auth and telemetry back over a second PrivateLink, and assumes an IAM role in your account to provision resources.](https://mintcdn.com/langchain-5e9cc07a/sRMLsyZ-6iriBvN5/langsmith/images/byoc-architecture.png?fit=max\&auto=format\&n=sRMLsyZ-6iriBvN5\&q=85\&s=8e65825805f6f2449a623213239c26ee)

## 配置资源

LangChain 在您的帐户中提供以下内容：* **VPC**：默认情况下，专用 VPC 分布在区域的可用区中，具有私有入口。它使用 VPC 终端节点与 AWS 服务进行私有通信，并使用 PrivateLink 在数据平面和控制平面之间进行通信。使用 [BYOVPC](/langsmith/byoc-byovpc-aws)，您可以创建和管理 VPC 及其基础网络资源。
* **托管数据库**：用于关系工作负载和 SmithDB 元存储的 RDS，以及用于缓存的 ElastiCache。
* **存储**：用于保存跟踪数据、SmithDB 对象存储和 VPC 流日志的 Blob 存储的 S3 存储桶。
* **EKS**：具有托管附加组件的私有 EKS 集群。
* **计算**：用于平台工作负载的系统节点组，以及通过 Karpenter 的应用程序节点组。
* **集群内资源**：LangSmith Helm 图表及其依赖的 [supporting components](#supporting-in-cluster-components)。
* **IAM角色**：Kubernetes资源所需的角色和权限。

> [!注意]
>
> 2026 年 10 月 21 日或之后创建的数据平面仅在 [SmithDB](/langsmith/self-host-smithdb) 中存储和查询跟踪。 ClickHouse 已弃用，支持在 LangSmith v0.19 结束。使用 ClickHouse 创建的数据平面会保留它及其 S3 备份，直到迁移到 SmithDB。

## 支持集群内组件除了 LangSmith Helm 图表外，LangChain 还在 EKS 集群中安装和升级以下开源组件。每个都作为自己的 Helm 版本运行：

* **Istio**：`istio/base`、`istiod` 和 `istio/gateway` 版本。 Istio 入口网关接收所有数据平面流量并将其路由到 LangSmith 服务。
* **AWS 负载均衡器控制器**：在 Istio 入口网关前面创建负载均衡器。默认情况下，这是一个名称以 `-sm-istio` 结尾的网络负载均衡器。 [ALB data plane](/langsmith/byoc-shared-responsibility#platform-and-infrastructure) 使用名称以 `-sm-alb` 结尾的应用程序负载均衡器。
* **外部 Secrets Operator**：通过 ClusterSecretStore 将 AWS Secrets Manager 中的数据平面密钥同步到 Kubernetes 密钥中。
* **Karpenter**：随着 pod 需求的变化配置和删除应用程序工作节点。
* **cert-manager**：颁发和续订集群内 TLS 证书。其他组件取决于其自定义资源和 Webhook。
* **KEDA**：自动扩展 LangSmith 服务。

每个调用 AWS API 的组件都使用自己的 IAM 角色。使用[BYOIAM](/langsmith/byoc-byoiam-aws)，您可以自己创建这些角色。这些组件的升级节奏请参见[Operations](/langsmith/byoc-operations-aws)。

## 跨账户 IAM 权限LangChain 需要跨账户 IAM 权限来预置和管理您的 AWS 账户内的资源。这些权限让LangChain：

* **配置基础设施**：创建和配置 VPC、子网、安全组和其他网络组件。通过 BYOVPC，该角色可以在您管理基础网络时保留工作负载网络权限。
* **管理 Kubernetes 集群**：部署和维护 EKS 集群、其节点组和集群附加组件。
* **创建存储资源**：配置用于应用程序数据和备份的 RDS、ElastiCache 和 S3 存储桶。
* **创建 IAM 角色**：创建和配置 Kubernetes 服务帐户和支持服务使用的角色。
* **运营支持服务**：部署和管理入口和自动扩展，以及扩展和升级LangSmith工作负载。

权限是通过您在入职期间应用 [⟦T7⟧ Terraform module](https://github.com/langchain-ai/terraform/tree/main/modules/byoc/aws/langsmith-byoc-role) 创建的单个跨账户 IAM 角色授予的。

对于 BYOVPC，请对您提供的 VPC ID 禁用基本 VPC 创建权限和范围安全组创建。参见[Create the reduced-permission IAM role](/langsmith/byoc-byovpc-aws#create-the-reduced-permission-iam-role)。LangChain 提供角色信任策略中使用的外部 ID。使用 **设置 > 数据平面** 中 **数据平面** 标题旁边的按钮复制它，并在应用模块时使用它。角色的 `ExternalId` 条件必须与该值匹配。

### 如何强制执行最小权限

该角色的范围仅限于 BYOC 操作所需的范围：

* **作用域为 LangSmith 拥有的资源**：只要 AWS 支持资源级作用域，权限就仅限于带有特定标签和名称前缀的资源，因此该角色无法对账户中不相关的资源执行操作。
* **基础设施范围，而非数据范围**：该角色可以管理保存数据的资源，但无法通过 AWS 数据 API 读取数据本身。它在跟踪存储桶上不保存 `s3:GetObject`，不保存 PostgreSQL 的 `rds-db:connect`，也不保存 Redis 的 `elasticache:Connect`。

## 网络

### 数据流量

敏感数据不会离开您的VPC，也不会经过LangChain的VPC。1. 当用户打开 `aws.smith.langchain.com` 时，浏览器会从 LangChain 的云端获取由 HTML、JavaScript、CSS 和图像组成的 LangSmith UI 包。这些资产与每个 BYOC 和云租户运行的代码相同，并且不包含客户数据。
2. 加载后，应用程序将解析所选工作区的数据平面终端节点，并将敏感数据的每个请求路由到您的 VPC。

要以编程方式摄取或查询数据，请将您的客户端直接指向您的数据平面。数据流始终为`browser or client → data plane → back to client`。

![Data traffic diagram. A user on their own machine, VPC, or network opens aws.smith.langchain.com in a browser. The browser makes two requests: first it fetches the UI bundle of HTML, CSS, and JavaScript from the static assets in LangChain's cloud, which hold no customer data; second it sends data plane API requests to the network load balancer in your BYOC VPC, which routes to the EKS cluster running LangSmith and on to S3, RDS, and the cache.](https://mintcdn.com/langchain-5e9cc07a/sRMLsyZ-6iriBvN5/langsmith/images/byoc-data-flow.png?fit=max\&auto=format\&n=sRMLsyZ-6iriBvN5\&q=85\&s=3f85cc69ca981f5ba14ad68a7bae5e7b)

### 连接性

控制平面和数据平面之间的所有通信都通过 AWS PrivateLink 双向传输。 LangChain 无法通过公共互联网到达您的环境。 BYOC 建立两个 PrivateLink 连接：

* **控制平面到数据平面（管理路径）**：仅公开集群的 Kubernetes API 服务器，LangChain 用于安装和协调 LangSmith 组件。无法通过此连接访问您的数据。
* **数据平面到控制平面（运行时路径）**：数据平面调用控制平面来验证请求、验证 API 密钥、解析角色和权限以及加载组织和工作区配置。容器镜像通过 VPC 端点从 LangChain 的控制平面 ECR 存储库中以只读方式拉取。

使用 BYOVPC，您可以配置客户端 AWS 服务终端节点和数据平面到控制平面 PrivateLink 终端节点。 LangChain 管理集群管理路径的端点服务。参见[Configure connectivity](/langsmith/byoc-byovpc-aws#configure-connectivity)。

### DNS 和入口

流量通过 AWS NLB 或 [ALB data plane](/langsmith/byoc-shared-responsibility#platform-and-infrastructure) 上的 ALB 前面的 Istio 入口到达 LangSmith。 Route 53 解析数据平面主机名。创建数据平面后，其 API URL 将列在 LangSmith UI 中的 **设置 > 数据平面** 下。使用 [custom domain](/langsmith/byoc-onboarding-aws#use-a-custom-domain)，您可以提供主机名、ACM 证书和公共 DNS 记录。

## 另请参阅

* [BYOC overview](/langsmith/byoc)
* [Operations](/langsmith/byoc-operations-aws)
* [Egress for billing and operational telemetry](/langsmith/self-host-egress)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/byoc-architecture-aws.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。