<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: LangSmith Cloud regions | https://docs.langchain.com/langsmith/cloud-regions -->

# LangSmith 云区域

LangSmith 云区域、其 UI 和 API URL，以及每个区域存储跟踪、身份验证和计费数据的位置。

LangSmith 云在 Google Cloud Platform (GCP)、Amazon Web Services (AWS) 和 Microsoft Azure 上的五个区域运行。您组织的数据存储在您注册的区域，[Regional storage](#regional-storage) 中列出的例外情况。注册后您无法将组织移至其他区域。

> [!注意]
>
> 各地域运行的云服务请参见[Cloud architecture](/langsmith/cloud-architecture-and-scalability)。

## 区域 URL

每个区域都有自己的 URL：

|地区 |网址 | API 网址 |
| - | - | - |
| GCP 美国（默认）| [https://smith.langchain.com](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-cloud-regions) | `https://api.smith.langchain.com` |
| GCP 欧盟 | [https://eu.smith.langchain.com](https://eu.smith.langchain.com) | `https://eu.api.smith.langchain.com` |
|基仕伯亚太区 | [https://apac.smith.langchain.com](https://apac.smith.langchain.com) | `https://apac.api.smith.langchain.com` |
| AWS 美国 | [https://aws.smith.langchain.com](https://aws.smith.langchain.com) | `https://aws.api.smith.langchain.com` |
| Azure 美国 | [https://azure.smith.langchain.com](https://azure.smith.langchain.com) | `https://azure.api.smith.langchain.com` |

## 区域存储

LangSmith 云将跟踪和应用程序数据存储在注册发生区域的云位置中。每个区域都使用区域跟踪数据存储来进行跟踪摄取和分析。有两种数据存储在其他地方：* **身份验证数据**：[Supabase](https://supabase.com) 在 AWS 上托管身份验证和授权数据，位于 Supabase 列中列出的位置。此位置可能与区域的云位置不同。例如，Azure 美国区域在 Azure `centralus`（爱荷华州）中运行，而其身份验证数据位于 AWS `us-east-1`（弗吉尼亚北部）中。
* **账单数据**：付款和账单信息存储在美国，如[Region-independent storage](#region-independent-storage)中所述。

|地区 |云定位|苏帕巴斯|跟踪数据存储 | [LangSmith Agent Server](/langsmith/agent-server) 域名 |
| - | - | - | - | - |
|基仕伯美国 | GCP us-central1（爱荷华州）| AWS us-east-1（弗吉尼亚北部）| [ClickHouse Cloud](https://clickhouse.com/cloud)，us-central1（爱荷华州）| `*.us.langgraph.app` |
| GCP 欧盟 | GCP europe-west4（荷兰） | AWS eu-central-1（德国）| ClickHouse Cloud，europe-west4（荷兰） | `*.eu.langgraph.app` |
|基仕伯亚太区 | GCP 澳大利亚-southeast1（悉尼）| AWS ap-southeast-2（悉尼）| ClickHouse Cloud，澳大利亚-southeast1（悉尼）| `*.apac.langgraph.app` |
| AWS 美国 | AWS us-east-2（俄亥俄州）| AWS us-east-2（俄亥俄州）| ClickHouse 云，us-east-2（俄亥俄州）| `*.aws.us.langgraph.app` |
| Azure 美国 | Azure Centralus（爱荷华州）| AWS us-east-1（弗吉尼亚北部）| SmithDB，centralus（爱荷华州）| `*.azure.us.langgraph.app` |

LangSmith 上的代理服务器与该区域的其他部分运行在同一云位置。

## 区域无关存储此处列出的数据仅存储在美国：

* Stripe 和 Metronome 的付款和账单信息

## 另请参阅

* [Regions FAQ](/langsmith/regions-faq) 有关区域实例的合规性、区域选择和定价问题
* [Cloud architecture](/langsmith/cloud-architecture-and-scalability) 适用于各地区的组件和云服务
* [API rate limits](/langsmith/cloud-rate-limits) 适用于每个区域中每个端点的限制

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/cloud-regions.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。