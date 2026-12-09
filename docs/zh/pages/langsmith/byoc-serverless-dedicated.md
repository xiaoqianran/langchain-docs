<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Serverless and dedicated deployments on BYOC | https://docs.langchain.com/langsmith/byoc-serverless-dedicated -->

# BYOC 上的无服务器和专用部署

支持可扩展到零的无服务器部署以及在 BYOC 数据平面上使用自己的 PostgreSQL 实例进行专用部署。

BYOC 数据平面支持两种可选的部署类型：**无服务器**，空闲时扩展到零，以及**专用**，它保留自己的 PostgreSQL 实例。 LangChain 可根据要求启用每种类型。请求流程和BYOIAM设置请参见[Optional BYOC features](/langsmith/byoc-optional-features)。

## 启用缩放至零

无服务器部署在空闲期后扩展到零，并根据传入请求重新启动。空闲期后的第一个请求可能需要更长的时间。无服务器部署在数据平面中共享 PostgreSQL 服务器。

在 LangChain 启用缩放为零之前：* **带有 BYOIAM 的 Google Cloud**：应用 `scale_to_zero = true` 创建管理无服务器部署数据库的服务帐户。
* **具有客户管理 DNS 的 AWS**：为 `*.<data-plane-hostname>` 添加通配符 DNS 记录，该记录解析为与数据平面主机名相同的内部网络负载均衡器。保留现有的主机名记录。
* **所有云**：检查您的云帐户是否具有额外 PostgreSQL 服务器的容量和配额。如果您有自定义网络或自动缩放配置，请请求支持人员确认兼容性。

启用后，开始部署，并将**部署类型**设置为**Serverless**。对于运行LangGraph API 的代理服务器，请使用 0.13.0 或更高版本，并在**缩减后**下选择空闲时间。不要选择部署侦听器或自定义命名空间。从可以到达您的数据平面的网络测试部署 URL。

## 启用专用部署

专用部署保持不变并获得单独的托管 PostgreSQL 实例。他们从小型计算层开始。要启用专用部署：1. 如果您使用 BYOIAM，请在 LangChain 启用该功能之前应用 `dedicated_deployments = true`。
2. 在 Azure 上，为 PostgreSQL 子网的数据平面虚拟网络中的非重叠 IPv4 CIDR 提供支持。使用 `/26` 或更大的子网，其大小适合您期望的数据库数量。
3. LangChain启用该功能后，开始部署并选择**Dedicated**，不选择部署监听器。
4. 要在创建后更改计算层或数据库层，请打开部署并转至 **设置** > **扩展**。

在 AWS 上，专用数据库使用数据平面的 PostgreSQL 安全组，包括任何 [security groups you supply](/langsmith/byoc-byovpc-aws)。如果您计划关闭专用部署，请先删除部署，然后再要求 LangChain 禁用该功能或​​删除 Terraform 权限。否则，他们的数据库可能会继续运行并产生费用。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/byoc-serverless-dedicated.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。