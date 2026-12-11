<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: LangSmith Cloud architecture | https://docs.langchain.com/langsmith/cloud-architecture-and-scalability -->

# LangSmith 云架构

每个LangSmith云区域运行的组件，以及托管它们的 GCP、AWS 和 Azure 服务。

> [!注意]
>
> 此页面仅适用于LangSmith云。对于自托管 LangSmith，请参阅 [Self-hosted documentation](/langsmith/self-hosted)。

LangSmith 云在 Google Cloud Platform (GCP)、Amazon Web Services (AWS) 和 Microsoft Azure 上的五个 [regions](/langsmith/cloud-regions) 中运行。该平台被设计为具有高度可扩展性。许多客户在 LLM 应用程序 [observability](/langsmith/observability)、[evaluation](/langsmith/evaluation) 和 [agent deployment](/langsmith/deploy-overview) 的 LangSmith 上运行生产工作负载。

## 组件

每个区域在托管 Kubernetes 集群上运行相同的 LangSmith 服务。以下部分列出了在每个区域托管它们的云服务。

|服务 |角色 |
| - | - |
| LangSmith 前端 |服务于LangSmith UI。 |
| LangSmith 后端 |服务于LangSmith API。 |
| LangSmith 平台后端 |处理身份验证和其他大批量任务。内部服务。 |
| LangSmith 游乐场 |将 Playground 功能的请求转发给 LLM 提供商。 |
| LangSmith 队列 |处理异步任务。内部服务。 |
| LangSmith ACE 后端 |在隔离的运行时中运行自定义代码评估器。内部服务。 |
| LangSmith 摄取队列 |处理传入的跟踪。内部服务。 |

![LangSmith Cloud architecture: clients reach the LangSmith services through the edge and load balancer, and the services store data in Postgres, Redis, ClickHouse or SmithDB, and blob storage.](https://mintcdn.com/langchain-5e9cc07a/Qw3s9uCyOGTESt6V/langsmith/images/cloud-arch-light.png?fit=max\&auto=format\&n=Qw3s9uCyOGTESt6V\&q=85\&s=c14c56f8495614dd93d6d7998cbccecd)

## GCP 服务美国、欧盟和亚太地区在 GCP 上运行并使用以下服务：

|角色 |服务 |
| - | - |
|容器编排 |谷歌 Kubernetes 引擎 (GKE) |
|运行输入和输出 |谷歌云存储（GCS）|
|事务性工作负载 | PostgreSQL 的谷歌云 SQL |
|排队和缓存|用于 Redis 的 Google Cloud Memorystore |
|痕迹摄取和分析 | ClickHouse Cloud，托管在同一 GCP 区域并通过专用端点访问 |
|流量路由|谷歌云负载均衡器|
|静态资源缓存 |谷歌云CDN |
|安全和速率限制 |谷歌云装甲。参见[API rate limits](/langsmith/cloud-rate-limits)。 |

## AWS 服务

AWS 美国区域在 `us-east-2`（俄亥俄州）运行并使用以下服务：|角色 |服务 |
| - | - |
|容器编排 |亚马逊 EKS |
|运行输入和输出 |亚马逊S3 |
|事务性工作负载 |用于 PostgreSQL 的 Amazon RDS |
|排队和缓存|用于 Redis 的 Amazon ElastiCache |
|痕迹摄取和分析 | `us-east-2` 中的 ClickHouse Cloud，通过 AWS PrivateLink 实现 |
|流量路由| Elastic Load Balancing（网络负载均衡器）和 Istio 入口网关 |
|速率限制 | Istio 入口网关。参见[API rate limits](/langsmith/cloud-rate-limits)。 |
|静态资源缓存 | Amazon CloudFront，包括 Web UI 主机名 `aws.smith.langchain.com` |
|边缘安全 | CloudFront 上的 AWS WAF，具有 AWS 托管规则常见保护和机器人控制等托管规则组 |

## Azure 服务

Azure 美国区域在 `centralus`（爱荷华州）运行并使用以下服务：|角色 |服务 |
| - | - |
|容器编排 | Azure Kubernetes 服务 (AKS) |
|运行输入和输出 | Azure Blob 存储 |
|事务性工作负载 | Azure Database for PostgreSQL 灵活服务器 |
|排队和缓存| Azure 托管 Redis |
|痕迹摄取和分析 | SmithDB，将其数据存储在 `centralus` 的 Azure Blob 存储中。该地区不使用ClickHouse Cloud。 |
|流量路由| AKS 上的 Istio 入口网关 |
|认证数据| Supabase，单独托管在 AWS `us-east-1`（弗吉尼亚北部）|

## 另请参阅

* [Cloud regions](/langsmith/cloud-regions) 代表每个区域的 URL 及其存储数据的位置
* [Regions FAQ](/langsmith/regions-faq) 有关区域实例的合规性、区域选择和定价问题
* [IP addresses](/langsmith/cloud-ip-allowlist) 用于在防火墙或 VPC 中列入白名单的静态 IP 地址
* [Private connectivity](/langsmith/cloud-private-connectivity) 用于在没有公共互联网的情况下连接到 LangSmith 云

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/cloud-architecture-and-scalability.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。