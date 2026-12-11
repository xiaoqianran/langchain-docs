<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Restrict access with an IP allowlist | https://docs.langchain.com/langsmith/ip-allowlist -->

# 使用 IP 白名单限制访问

将对LangSmith云组织的访问限制为来自批准的 IP 地址和 CIDR 范围的请求。

IP 允许列表将对您的 LangSmith 组织的访问权限限制为来自您批准的 IP 地址和 CIDR 范围的请求。来自任何其他地址的请求都会收到`403 Forbidden`。

要限制哪些地址可以到达代理服务器，请参阅[Restrict inbound access to an Agent Server](/langsmith/deployment-ip-allowlist)。对于云本身使用的地址LangSmith，要在您自己的防火墙中列入白名单，请参阅[LangSmith Cloud IP addresses](/langsmith/cloud-ip-allowlist)。

> [!注意]
>
> IP 许可名单可根据要求提供给[LangSmith Cloud](/langsmith/cloud) 组织。要为您的组织启用它，请联系您的LangChain客户团队或[our sales team](https://www.langchain.com/contact-sales)。

## 许可名单涵盖的内容

当允许列表处于活动状态时，LangSmith 会拒绝来自列表之外的地址的请求：

* LangSmith 网络应用程序。
* REST API 和 LangSmith SDK。
* 跟踪摄取，包括 OpenTelemetry 端点 (`/otel/v1/traces`)。

允许列表适用于组织中的每个工作区和每种凭证类型，包括个人访问令牌和服务密钥。> [!警告]
>
> 每个向 LangSmith 发送跟踪的服务器或服务都必须位于允许列表中。来自列表之外的地址的请求将被拒绝，因此一旦允许列表生效，来自这些服务器的提取就会停止。

## 先决条件

* 必须在 LangChain 之前为您的组织启用 IP 允许列表。你不能自己打开它。要检查它是否已启用，请调用 [Get current organization info](/langsmith/smith-api/orgs/get-current-organization-info) 并在响应中查找 `"ip_allowlist_enabled": true`。
* 您需要 `organization:security-policy:manage` 权限才能更改白名单。 [Organization Admin](/langsmith/rbac#organization-admin)和[Organization Operator](/langsmith/rbac#organization-operator)角色包括它。
* 个人组织不支持 IP 许可名单。

## 设置白名单

允许列表是通过 API 配置的。发送 [Update current organization info](/langsmith/smith-api/orgs/update-current-organization-info) 端点的 `ip_allowlist` 字段中允许条目的完整列表。每个请求都会替换现有列表。如果您的组织尚未启用许可名单，请求将返回 `403 Forbidden`。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X PATCH https://api.smith.langchain.com/api/v1/orgs/current/info \
  -H "X-Api-Key: $LANGSMITH_API_KEY" \
  -H "X-Organization-Id: $LANGSMITH_ORGANIZATION_ID" \
  -H "Content-Type: application/json" \
  -d '{"ip_allowlist": ["203.0.113.10", "198.51.100.0/24"]}'
```

对于区域部署，请将请求发送到区域主机上的同一路径（`eu.api.smith.langchain.com`、`apac.api.smith.langchain.com` 或 `aws.api.smith.langchain.com`）。

要查看当前列表，请调用 [Get current organization info](/langsmith/smith-api/orgs/get-current-organization-info) 并读取 `ip_allowlist` 字段。

### 参赛作品格式

每个条目要么是单个 IP 地址，要么是 CIDR 范围。 IPv4 和 IPv6 均受支持。该列表最多可容纳 200 个条目。如果有以下条目，LangSmith将拒绝更新：

* 不是有效的 IP 地址或 CIDR 范围。
* 是以 `.0` 或 `.255` 结尾的裸 IPv4 地址。这通常意味着错误输入了网络或广播地址。如果您打算允许该范围或主机，请改用 CIDR 表示法，例如 `198.51.100.0/24` 或 `198.51.100.255/32`。
* 落在多播范围 `224.0.0.0/4` 内或与其重叠。

### 锁定保护

您发送更新的 IP 地址必须位于新列表内。如果不是，LangSmith 会使用 `400 Bad Request` 拒绝更新，这样您就不会将自己锁在外面。添加包含您当前地址的条目，然后重试。

检查使用公共IP地址LangSmith看到你的请求来自。如果您位于 VPN、代理或 NAT 网关后面，则这是网关的公共 IP，而不是您计算机的本地地址。

## 删除白名单

要停止强制执行允许列表，请将 `ip_allowlist` 设置为空列表：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X PATCH https://api.smith.langchain.com/api/v1/orgs/current/info \
  -H "X-Api-Key: $LANGSMITH_API_KEY" \
  -H "X-Organization-Id: $LANGSMITH_ORGANIZATION_ID" \
  -H "Content-Type: application/json" \
  -d '{"ip_allowlist": []}'
```

空列表允许来自任何 IP 地址的请求。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/ip-allowlist.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。