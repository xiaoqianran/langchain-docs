<!-- langchain-docs: Cloud (SaaS) | https://docs.langchain.com/langsmith/cloud -->

# Cloud (SaaS)

Get started with LangSmith Cloud, the fully managed hosting option where LangChain runs all LangSmith infrastructure and services.

LangSmith Cloud is the fully managed hosting option for LangSmith. LangChain hosts and operates the [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-cloud), APIs, and datastores on GCP, AWS, or Azure, depending on your region. LangChain also handles infrastructure, updates, scaling, and maintenance, so there is nothing for you to install or operate.

> [!NOTE]
>
> To keep your data in your own cloud environment instead, see [Bring Your Own Cloud (BYOC)](/langsmith/byoc) or [Self-hosted LangSmith](/langsmith/self-hosted). To compare all three, see [Hosting options](/langsmith/platform-setup).

## Get started

To start using LangSmith Cloud:

**1. Create an account in your region**

[Create an account and API key](/langsmith/create-account-api-key). When you sign up, choose the [region](/langsmith/cloud-regions#region-urls) where your organization's data must live. You cannot move an organization to another region after sign-up.

**2. Set up your organization**

[Set up workspaces](/langsmith/set-up-hierarchy) for your teams, then [invite users and assign roles](/langsmith/user-management).

**3. (Optional) Configure network access**

If your firewall restricts traffic, [allowlist the LangSmith Cloud IP addresses](/langsmith/cloud-ip-allowlist). Enterprise customers can connect through [private connectivity](/langsmith/cloud-private-connectivity) instead of the public internet. To limit inbound access to your organization, request access to the [organization IP allowlist](/langsmith/ip-allowlist). To reach private services or route sandbox egress through your network, request beta access to [tunnels](/langsmith/tunnels) or [relays](/langsmith/relays).

**4. Start building**

Send your first traces with the [observability quickstart](/langsmith/observability-quickstart), or run an experiment with the [evaluation quickstart](/langsmith/evaluation-quickstart). To run agents on LangSmith Cloud, LangChain also hosts your [Agent Servers](/langsmith/agent-server). See [Deploy to Cloud](/langsmith/deploy-to-cloud-overview).

## Explore

> [card] [Regions](/langsmith/cloud-regions)
>
> Region URLs, and where each region stores trace, authentication, and billing data.

> [card] [Regions FAQ](/langsmith/regions-faq)
>
> Compliance, region selection, and pricing questions about regional instances.

> [card] [Architecture](/langsmith/cloud-architecture-and-scalability)
>
> The components every region runs, and the GCP, AWS, and Azure services that host them.

> [card] [IP addresses](/langsmith/cloud-ip-allowlist)
>
> Static egress and ingress IP addresses to allowlist in your firewall or VPC.

> [card] [Private connectivity](/langsmith/cloud-private-connectivity)
>
> Connect through AWS PrivateLink, GCP Private Service Connect, or Azure Private Link. Enterprise only.

> [card] [Tunnels](/langsmith/tunnels)
>
> Reach services on your private network from LangSmith Cloud through an outbound-only connector. Available in beta on request.

> [card] [Relays](/langsmith/relays)
>
> Route selected sandbox outbound connections through a connector in your network. Available in beta on request.

> [card] [API rate limits](/langsmith/cloud-rate-limits)
>
> The request limits each API endpoint enforces in the GCP US and GCP EU regions.

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/cloud.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).