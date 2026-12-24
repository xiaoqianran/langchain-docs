<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Restrict inbound access to an Agent Server | https://docs.langchain.com/langsmith/deployment-ip-allowlist -->

# 限制对代理服务器的入站访问

限制哪些 IP 地址和 CIDR 范围可以到达 LangSmith 云上的代理服务器。

入站 IP 允许列表限制哪些 IP 地址和 CIDR 范围可以到达代理服务器。来自任何其他地址的请求从代理服务器前面的网关接收`403 Forbidden`，并且永远不会到达它。

入站 IP 许可名单仅在 GCP US、GCP EU 和 GCP APAC [regions](/langsmith/cloud-regions) 或 LangSmith 云中可用。

> [!注意]
>
> 要限制哪些地址可以到达您的整个 LangSmith 组织，请参阅 [Restrict access with an IP allowlist](/langsmith/ip-allowlist)。对于云本身使用的地址LangSmith，要在您自己的防火墙中列入白名单，请参阅[LangSmith Cloud IP addresses](/langsmith/cloud-ip-allowlist)。

## 许可名单涵盖的内容

允许列表适用于对代理服务器 URL 的每个请求，包括其 [custom domain](/langsmith/agent-server-custom-domain)（如果有）。它匹配到达LangSmith的连接地址。 LangSmith 忽略 `X-Forwarded-For` 标头，因此代理、VPN 或 NAT 网关后面的客户端必须获得其公共出口地址的允许。LangSmith自身的服务，例如部署健康检查，始终可以到达Agent Server。这些 LangSmith 地址由所有 LangSmith 组织共享，因此许可名单无法区分您组织的 LangSmith 流量与其他组织的流量。允许名单不会取代身份验证。在代理服务器上保持[authentication](/langsmith/auth)启用。

> [!警告]
>
> [Studio](/langsmith/studio) 从浏览器连接到代理服务器。要将 Studio 与具有白名单的代理服务器结合使用，请允许浏览器连接的地址。来自其他地址的请求在 Studio 中失败，并出现网络或 CORS 错误。

## 先决条件

* 您需要 `workspaces:security-policy:manage` 和 `deployments:update` 权限才能更改白名单。 [Workspace Admin](/langsmith/rbac#workspace-admin) 角色包括两者。没有这些权限的成员可以查看许可名单，但无法编辑它。
* 代理服务器必须在 GCP [region](/langsmith/cloud-regions#region-urls) 或 LangSmith 云中运行：GCP US、GCP EU 或 GCP APAC。 AWS 美国和 Azure 美国区域中的代理服务器不支持入站 IP 允许列表。自托管、混合或 BYOC 代理服务器也不行。
* 必须为您的组织启用入站 IP 允许列表。如果 **网络访问** 未出现在 **代理服务器设置** 中，请使用 [contact LangChain support](https://support.langchain.com) 检查您的组织的可用性。

## 设置白名单1. 从 **代理服务器** 视图中，选择代理服务器。
2. 在右上角，选择齿轮图标（**代理服务器设置**）。
3. 在 **网络访问** 下，输入 IP 地址或 CIDR 范围，然后按 **Enter**。对每个条目重复此操作。
4. 选择**保存**。

保存会根据最新映像创建新的 [revision](/langsmith/agent-server-revisions)，这会重新启动代理服务器。许可名单在部署修订版后生效，通常在一分钟内。

要删除白名单并允许每个地址，请删除所有条目并保存。

### 参赛作品格式

每个条目都是单个 IPv4 或 IPv6 地址或不带主机位的 CIDR 范围，例如 `203.0.113.10` 或 `198.51.100.0/24`。该列表最多可容纳 200 个条目。

如果有以下条目，LangSmith将拒绝更新：

* 不是有效的 IP 地址或 CIDR 范围，或者设置了主机位，例如 `198.51.100.1/24`。
* 是以 `.0` 或 `.255` 结尾的裸 IPv4 地址。请改用 CIDR 表示法，例如 `198.51.100.0/24` 或 `198.51.100.255/32`。
* 落在多播范围内或与多播范围重叠。

### 使用 API 设置白名单

将 `PATCH /v2/deployments/{deployment_id}` 请求的 `allowed_ip_ranges` 字段中的完整列表发送到 [control plane API](/langsmith/api-ref-control-plane)。每个请求都会替换现有列表。发送一个空列表以将其删除。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X PATCH "https://api.host.langchain.com/v2/deployments/$DEPLOYMENT_ID" \
  -H "X-Api-Key: $LANGSMITH_API_KEY" \
  -H "X-Tenant-Id: $LANGSMITH_WORKSPACE_ID" \
  -H "Content-Type: application/json" \
  -d '{"allowed_ip_ranges": ["203.0.113.10", "198.51.100.0/24"]}'
```对于 GCP EU 和 GCP APAC 区域，请使用[control plane API reference](/langsmith/api-ref-control-plane#host)中列出的区域控制平面主机。

## 检查白名单状态

**网络访问** 显示设置白名单时的状态：

|状态 |意义|
| - | - |
|等待部署 |当前修订完成部署后，将保存并应用该列表。 |
|申请|修订版已部署，网关正在应用该列表。 |
|活跃|网关强制执行该列表。 |
|未应用 |该列表已保存但未应用，例如因为上次修订失败。重新部署代理服务器以应用它。 |
|不强制执行 |无法应用该列表。联系支持人员。 |

## 另请参阅

* [Manage an Agent Server](/langsmith/manage-agent-server)
* [Restrict access to your LangSmith organization with an IP allowlist](/langsmith/ip-allowlist)
* [LangSmith Cloud IP addresses](/langsmith/cloud-ip-allowlist)
* [Agent Server egress IP addresses](/langsmith/cloud-platform-features#allowlist-ip-addresses)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/deployment-ip-allowlist.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。