<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Self-hosted LangSmith | https://docs.langchain.com/langsmith/self-hosted -->

# 自托管LangSmith

在您自己的 Kubernetes 集群中运行 LangSmith。将见解和引擎聊天等默认功能与沙盒和队列等可选功能进行比较。

> [!注意]
>
> 自托管 LangSmith 是企业计划的附加组件，专为 LangChain 最大、最注重安全的客户而设计。更多详情请参考[Pricing](https://www.langchain.com/pricing)。 [Contact our sales team](https://www.langchain.com/contact-sales) 如果您想要许可证密钥在您的环境中试用 LangSmith。

自托管 LangSmith 在您自己的基础设施中运行 LangSmith 平台，以便跟踪和操作数据保留在您的环境中。有关LangChain提供的内容以及您拥有的内容，请参阅[self-hosted shared responsibility model](/langsmith/self-hosted-shared-responsibility)。基本安装包括 [observability](/langsmith/observability)、[evaluation](/langsmith/evaluation)、[prompt engineering](/langsmith/prompt-context-hub#prompts)、[Insights](/langsmith/insights) 和 [Engine chat](/langsmith/ask-engine)。当您的用例需要时，您可以添加 [Sandboxes](/langsmith/sandboxes)、[Engine recommendations and fixes](/langsmith/engine)、[Fleet](/langsmith/fleet/index)、[LLM Gateway](/langsmith/llm-gateway) 和 [Agent Server hosting](/langsmith/deploy-to-self-hosted-overview)。

＃＃ 特征|特色 |可用性 |需要什么设置 |
| - | - | - |
|可观察性、评估和及时工程 |包含 | [base installation](/langsmith/kubernetes)。 |
| [Insights](/langsmith/insights) 和 [Engine chat](/langsmith/ask-engine)（以前称为 LangSmith 聊天和波莉）|在 Helm Chart 0.15.1 或更高版本中默认启用 |每个功能和模型访问一个加密密钥。参见[Configure Insights and Engine chat](/langsmith/self-host-insights-chat)。 |
| [Sandboxes](/langsmith/enable-self-hosted-sandboxes) |可选| EKS、GKE 或 AKS 上支持 KVM 的节点和 JuiceFS 存储。 |
| [Engine recommendations and fixes](/langsmith/engine-self-hosted) |可选|沙盒、具有引擎权利的许可证以及 Helm 图表版本 0.16.0 或更高版本。气隙安装需要 Helm Chart 0.17.0 或更高版本。 |
| [Fleet](/langsmith/enable-self-hosted-fleet) |可选|集群中的队列服务。不需要代理服务器托管。 |
| [LLM Gateway](/langsmith/llm-gateway-self-hosted) |可选（测试版）| Helm 图表版本 0.17.1 或更高版本。 `agent-gateway` 服务需要访问 PostgreSQL、Redis 和其他 LangSmith Pod。 |
| [Agent Server hosting](/langsmith/enable-self-hosted-agent-server) |可选| KEDA、入口、控制平面和数据平面。要在没有控制平面的情况下运行代理服务器，请参阅[standalone servers](/langsmith/deploy-standalone-server)。 |
| [LangSmith Managed Agents](/langsmith/python/managed-agents-deploy#select-a-self-hosted-instance) | LangSmith v0.18 或更高版本中可选 |代理服务器托管和代理映像的容器注册表。连接、沙箱、时间表和 Slack 应用程序也需要启用其服务。使用 LangSmith 托管代理 CLI 和 SDK v0.11 或更高版本。 |## 架构

自托管 LangSmith 实例运行一组由多个存储服务支持的应用程序服务。当您启用[SmithDB](/langsmith/self-host-smithdb)时，它的服务在应用程序内部运行，并且它的元存储和对象存储加入存储服务。

![Self-hosted LangSmith architecture showing the application services, including SmithDB, and the storage services inside your network](https://mintcdn.com/langchain-5e9cc07a/_f6szyy0yLkfc_tI/langsmith/images/self-hosted-architecture-light.png?fit=max\&auto=format\&n=_f6szyy0yLkfc_tI\&q=85\&s=08fe7e7229ce4633b99c7d59f8448013)

该图将后端、平台后端、队列、摄取队列以及 Insights 和 Engine 聊天代理分组为后端服务。 [Services](#services) 表对每一项进行了描述。

要访问 LangSmith UI 并发送 API 请求，请公开 [LangSmith frontend](#services) 服务。根据您的安装方法，这可以是负载平衡器或主机上公开的端口。

有关每个云提供商的架构模式和最佳实践，请参阅 [AWS](/langsmith/aws-self-hosted)、[GCP](/langsmith/gcp-self-hosted) 和 [Azure](/langsmith/azure-self-hosted) 指南。

### 服务|服务 |描述 |
| - | - |
|  **LangSmith前端** |前端使用 Nginx 来服务 LangSmith UI 并将 API 请求路由到其他服务器。它作为应用程序的入口点，并且是唯一必须向用户公开的组件。 |
|  **LangSmith后端** |后端是 CRUD API 请求的主要入口点，并处理应用程序的大部分业务逻辑。这包括处理来自前端和 SDK 的请求、准备摄取跟踪以及支持集线器 API。 |
|  **LangSmith队列** |队列处理传入的跟踪和反馈，以确保它们被异步摄取并持久保存到跟踪和反馈数据存储中，处理数据完整性检查并确保成功插入到数据存储中，处理数据库错误或暂时无法连接到数据库等情况下的重试。 |
|  **LangSmith摄取队列** |摄取队列是一个工作线程，它将排队的运行和反馈持久保存到跟踪和反馈数据存储中。它还运行后台任务，例如回填。 ||  **LangSmith平台后端** |平台后端是另一个关键服务，主要处理身份验证、运行摄取和其他大容量任务。 |
|  **LangSmith游乐场** | Playground 是一项处理转发请求到各种 LLM API 以支持 Playground 功能的服务。这也可用于连接到您自己的自定义模型服务器。 |
|  **LangSmith ACE（任意代码执行）后端** | ACE 后端是一种在安全环境中处理执行任意代码的服务。这用于支持在LangSmith内运行自定义代码。 |
|  **见解和引擎聊天代理** | [Insights](/langsmith/insights) 和 [Engine chat](/langsmith/ask-engine) 代理作为单独的部署运行，每个代理都有自己捆绑的 PostgreSQL 和 Redis。两者均默认启用。参见[Configure Insights and Engine chat](/langsmith/self-host-insights-chat)。 |

### 存储服务

> [!注意]
>
> LangSmith 默认捆绑所有存储服务。您可以将其配置为使用所有存储服务的外部版本。对于生产，请使用外部存储服务。|服务 |描述 |
| - | - |
|  **点击屋** | [ClickHouse](https://clickhouse.com/docs/en/intro)是一个高性能、面向列的SQL数据库管理系统（DBMS），用于在线分析处理（OLAP）。 LangSmith 使用 ClickHouse 作为跟踪和反馈（大容量数据）的主要数据存储。在 LangSmith 0.17 及更高版本上，新安装可以在没有 ClickHouse 的情况下运行 [SmithDB](/langsmith/self-host-smithdb)。 💡 [Connect to external ClickHouse](/langsmith/self-host-external-clickhouse) |
|  **史密斯数据库** | SmithDB 是一个可选的列式数据存储，专为代理跟踪数据而构建：深度嵌套的跨度、多模式内容以及保持打开状态数小时的跨度。 SmithDB 在 LangSmith 0.17 及更高版本上可用。它需要一个专用的 PostgreSQL 18 或更高版本的数据库作为其元存储，以及一个专用的对象存储桶，与主 PostgreSQL 数据库和 blob 存储分开。 💡 [Enable SmithDB](/langsmith/self-host-smithdb) - [Prepare supporting infrastructure](/langsmith/self-host-smithdb-infrastructure) |
|  **PostgreSQL** | [PostgreSQL](https://www.postgresql.org/about/) 是一个功能强大的开源对象关系数据库系统，它使用和扩展了 SQL 语言，并结合了许多功能，可以安全地存储和扩展最复杂的数据工作负载。 LangSmith 使用 PostgreSQL 作为事务工作负载和操作数据（除了跟踪和反馈之外的几乎所有内容）的主要数据存储。 💡 [Connect to external PostgreSQL](/langsmith/self-host-external-postgres) - AWS RDS、GCP Cloud SQL、Azure 数据库 ||  **Redis / Valkey** | [Redis](https://github.com/redis/redis) 是一个强大的内存键值数据库，可持久保存在磁盘上。通过将数据保存在内存中，Redis 为缓存等操作提供了高性能。 LangSmith使用Redis来支持队列和缓存操作。 [Valkey](https://valkey.io/) 也得到官方支持作为 Redis 的直接替代品。 💡 [Connect to external Redis or Valkey](/langsmith/self-host-external-redis) - AWS ElastiCache、GCP Memorystore、Azure 缓存 |
|  **Blob 存储** | LangSmith 支持多个 Blob 存储提供程序，包括 [AWS S3](https://aws.amazon.com/s3/)、[Azure Blob Storage](https://azure.microsoft.com/en-us/services/storage/blobs/) 和 [Google Cloud Storage](https://cloud.google.com/storage)。 LangSmith 使用 blob 存储来存储大型文件，例如跟踪工件、反馈附件和其他大型数据对象。从 LangSmith v0.18 开始，需要 Blob 存储。当您不配置自己的时，Helm 图表会在您的集群中部署 RustFS。对于生产，请使用外部 Blob 存储。 💡 [Configure blob storage](/langsmith/self-host-blob-storage) - AWS S3、GCP GCS、Azure Blob |

## 安装步骤

此页面是概述。安装本身发生在[Kubernetes installation guide](/langsmith/kubernetes)中，可选功能有自己的安装指南。

要从此页面转到正在运行的实例：

**1.安装基础平台**从头到尾遵循[Self-host LangSmith on Kubernetes](/langsmith/kubernetes)。它涵盖先决条件、Helm 配置、见解和引擎聊天加密密钥、部署和验证。完成后，您将拥有一个正在运行的 LangSmith 实例，具有可观察性、评估、提示工程、见解和引擎聊天功能。

在开始之前，请先查看[minimum versions for self-hosting dependencies](/langsmith/self-host-dependency-versions)。要一起配置集群、数据存储和 Helm 版本，请使用 [Deploy with Terraform](/langsmith/self-host-terraform) 而不是仅 Helm 指南。

要通过引导式控制台安装而不是自己编辑 Helm 值，请使用 [Mission Control](/langsmith/self-hosted-mission-control#install-langsmith-with-the-guided-install)。它的引导安装有自己的版本和存储要求，因此在开始之前请检查它们。

**2. （可选）添加功能**

基础平台运行后，从 [Features](#features) 表中启用您的用例所需的可选功能。参见[Configure additional self-hosted features](/langsmith/self-host-additional-features)。如果基本安装涵盖您的用例，请跳过此步骤。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-hosted.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。