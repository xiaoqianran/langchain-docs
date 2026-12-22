<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Cloud (SaaS) | https://docs.langchain.com/langsmith/cloud -->

# 云（SaaS）

开始使用 LangSmith 云，这是完全托管的托管选项，其中 LangChain 运行所有 LangSmith 基础设施和服务。

LangSmith 云是 LangSmith 的完全托管托管选项。 LangChain 在 GCP、AWS 或 Azure 上托管和运行 [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-cloud)、API 和数据存储，具体取决于您所在的区域。 LangChain 还处理基础设施、更新、扩展和维护，因此您无需安装或操作任何内容。

> [!注意]
>
> 要将数据保存在您自己的云环境中，请参阅 [Bring Your Own Cloud (BYOC)](/langsmith/byoc) 或 [Self-hosted LangSmith](/langsmith/self-hosted)。要比较这三者，请参阅[Hosting options](/langsmith/platform-setup)。

## 开始吧

开始使用LangSmith云：

**1.在您所在地区创建帐户**

[Create an account and API key](/langsmith/create-account-api-key)。注册时，选择您组织的数据必须存放的[region](/langsmith/cloud-regions#region-urls)。注册后您无法将组织移至其他区域。

**2.设置您的组织**

为您的团队[Set up workspaces](/langsmith/set-up-hierarchy)，然后为[invite users and assign roles](/langsmith/user-management)。

**3. （可选）配置网络访问**

如果您的防火墙限制流量，[allowlist the LangSmith Cloud IP addresses](/langsmith/cloud-ip-allowlist)。企业客户可以通过[private connectivity](/langsmith/cloud-private-connectivity)连接，而不是通过公共互联网。要限制对您组织的入站访问，请请求访问[organization IP allowlist](/langsmith/ip-allowlist)。要通过您的网络访问私有服务或路由沙箱出口，请请求对[tunnels](/langsmith/tunnels)或[relays](/langsmith/relays)的测试版访问权限。**4.开始建造**

使用 [observability quickstart](/langsmith/observability-quickstart) 发送您的第一个迹线，或使用 [evaluation quickstart](/langsmith/evaluation-quickstart) 运行实验。要在 LangSmith 云上运行代理，LangChain 还托管您的 [Agent Servers](/langsmith/agent-server)。参见[Deploy to Cloud](/langsmith/deploy-to-cloud-overview)。

## 探索

> [卡][Regions](/langsmith/cloud-regions)
>
> 区域 URL，以及每个区域存储跟踪、身份验证和计费数据的位置。

> [卡][Regions FAQ](/langsmith/regions-faq)
>
> 有关区域实例的合规性、区域选择和定价问题。

> [卡][Architecture](/langsmith/cloud-architecture-and-scalability)
>
> 每个区域运行的组件以及托管它们的 GCP、AWS 和 Azure 服务。

> [卡][IP addresses](/langsmith/cloud-ip-allowlist)
>
> 将静态出口和入口 IP 地址列入防火墙或 VPC 的白名单。

> [卡][Private connectivity](/langsmith/cloud-private-connectivity)
>
> 通过 AWS PrivateLink、GCP Private Service Connect 或 Azure Private Link 进行连接。仅限企业。

> [卡][Tunnels](/langsmith/tunnels)
>
> 通过仅出站连接器从 LangSmith 云访问专用网络上的服务。可根据要求提供测试版。

> [卡][Relays](/langsmith/relays)
>
> 通过网络中的连接器路由选定的沙箱出站连接。可根据要求提供测试版。

> [卡][API rate limits](/langsmith/cloud-rate-limits)
>
> 该请求限制了在 GCP 美国和 GCP 欧盟区域强制执行的每个 API 端点。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/cloud.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。