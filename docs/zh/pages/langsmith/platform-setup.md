<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Set up LangSmith | https://docs.langchain.com/langsmith/platform-setup -->

# 设置LangSmith

托管和管理用于可观察性、评估和即时工程的LangSmith基础设施。

为 [observability](/langsmith/observability)、[evaluation](/langsmith/evaluation) 和 [prompt engineering](/langsmith/prompt-context-hub#prompts) 设置 **LangSmith**。 LangSmith 提供云、自带云 (BYOC) 和自托管选项。选择与您的数据存放位置以及基础设施运行人员相匹配的选项。

> [!注意]
>
> 如果您还想在生产中部署代理，则可以将 [**LangSmith Agent Server**](/langsmith/agent-server) 与云、BYOC 或自托管结合使用。

> [卡][Cloud](/langsmith/cloud)
>
> 全面管理的可观察性、评估和及时工程。

> [卡][BYOC](/langsmith/byoc)
>
> 完全控制您的数据，同时 LangChain 管理基础设施。

> [卡][Self-hosted](/langsmith/self-hosted)
>
> 完全控制基础设施中的可观察性、评估和及时工程。

[Enterprise plan](/langsmith/pricing-plans) 上提供自托管和 BYOC。 [Get a demo](https://www.langchain.com/contact-sales) 了解更多。

## 比较云、BYOC 和自托管|特色| **云** | **自带设备** | **自托管** |
| - | - | - | - |
| **谁运行基础设施** | LangChain | LangChain 运行控制平面，您运行数据平面 |你|
| **敏感数据所在的地方** | LangChain的云 |您的 VPC |您的 VPC |
| **升级和补丁** |自动|自动|手册|
| **缩放** |自动|自动，由LangChain管理 |手册|

[LangSmith Managed Agents](/langsmith/python/managed-agents-overview) 可在云上的 [beta](/langsmith/release-stages)、BYOC 和 [self-hosted LangSmith v0.18 or later](/langsmith/python/managed-agents-deploy#select-a-self-hosted-instance) 中使用。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

针对代理工作负载的云、BYOC 和自托管支持[LangSmith Agent Server](/langsmith/agent-server)。请参阅 [Deploy agents](/langsmith/deploy-overview) 选择拓扑（云托管、BYOC、混合、带控制平面的自托管或独立）。

## 常用设置* **启动速度最快，管理一切。** [LangSmith Cloud](/langsmith/cloud) 与[LangSmith Agent Server](/langsmith/agent-server) 在云端配对。 LangChain 托管平台，并且当您使用 LangSmith 代理服务器时，还托管您的代理服务器。
* **自带云。** 数据保留在您的 VPC 中，LangChain 管理基础设施。请参阅[BYOC overview](/langsmith/byoc)。
* **可观测性数据必须保留在您的基础设施中。** 自托管 LangSmith，与任何代理服务器托管拓扑配对，包括用于代理工作负载的 [self-hosted Agent Server hosting](/langsmith/deploy-with-control-plane)。
* **托管可观察性，VPC 中的代理。** LangSmith 云与 [Hybrid](/langsmith/hybrid) LangSmith 代理服务器配对。跟踪和评估保留在 SaaS 上，而代理工作负载保留在您的基础设施中。
* **仅可观察性，无代理托管。** LangSmith 云或自托管，无代理服务器托管。在您已经运行应用程序的地方运行您的代理并将跟踪发送到LangSmith。

## 相关

> [卡][Account setup](/langsmith/admin)
>
> 创建帐户、管理 API 密钥并选择定价层。

> [卡][Plans and pricing](https://www.langchain.com/pricing)
>
> 比较 LangSmith 计划和等级。

> [卡][Observability](/langsmith/observability)
>
> 跟踪和监控您的法学硕士申请。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/platform-setup.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。