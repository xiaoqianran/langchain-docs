<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Monitoring and logs on BYOC | https://docs.langchain.com/langsmith/byoc-monitoring-logs -->

# 监控并记录 BYOC

为 BYOC 数据平面上的代理服务器部署启用基础设施指标和可搜索部署日志。

部署监控添加了基础设施指标和可搜索的部署日志。遥测数据保留在您的云环境中，并会产生云提供商费用。 AWS 和 Google Cloud 不支持 BYOIAM 的此功能。

完成您的云的步骤：

* **AWS**：确认您使用当前的 AWS 配置角色，包括其可观察性权限。如果您的数据平面使用具有域过滤功能的 AWS 网络防火墙，请在其域规则中允许 `aps-workspaces.<region>.amazonaws.com`。 LangSmith 使用 CloudWatch Logs 和 Amazon Managed Service for Prometheus。
* **Azure**：在数据平面的 `data_planes` 条目中设置 `deployment_observability = true` 并应用 Terraform。按照访问模块说明注册资源提供者。如果 Container Insights 已将日志发送到另一个工作区，请在更改该设置之前与支持人员协调。 LangSmith 使用 Log Analytics 和 Azure Monitor。无论有没有 BYOIAM，这都适用。* **Google Cloud**：设置 `deployment_observability = true` 并应用 Terraform。使用专用于LangSmith的项目，因为管理日志接收器的权限适用于该项目。请求支持人员确认 Cloud Logging 存储桶名称以及是否需要创建它。如果需要，请在数据平面的项目和区域中创建存储桶，然后告诉支持人员它已准备就绪。 LangSmith 使用 Prometheus 的云日志记录和托管服务。如果容器日志必须保留在数据平面的区域中，还需设置 `regional_container_logs = true` 并请求支持人员启用区域容器日志。

启用后，打开部署的 **监控** 选项卡以获取指标。要检查日志，请从 **概述** > **修订版** 打开修订版，然后为运行时日志选择 **服务器** 或为构建日志选择 **构建**（如果可用）。在删除 Terraform 权限之前与支持人员协调。

LangChain 可根据请求进行监控。请求流程和BYOIAM设置请参见[Optional BYOC features](/langsmith/byoc-optional-features)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/byoc-monitoring-logs.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。