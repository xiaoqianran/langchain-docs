<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Optional features for BYOC deployments | https://docs.langchain.com/langsmith/byoc-optional-features -->

# BYOC 部署的可选功能

向 LangChain 支持请求可选的 BYOC 部署功能，并使用 BYOIAM 检查每个功能所需的 Terraform 设置。

BYOC 数据平面支持 Agent Server 部署的可选功能：

* [Deploy from GitHub](/langsmith/byoc-deploy-from-github)
* [Serverless and dedicated deployments](/langsmith/byoc-serverless-dedicated)
* [Monitoring and logs](/langsmith/byoc-monitoring-logs)
* [Kubernetes namespaces and identities](/langsmith/byoc-namespaces-identities)

LangChain 在每个数据平面上启用这些功能。检查每个功能页面和 [contact LangChain support](https://support.langchain.com) 上的先决条件以及您的组织 ID、数据平面名称和您想要的功能。如果某个功能需要 Terraform 更改，请更新现有的 BYOC 模块配置，运行 `terraform apply`，并确认支持更改已到位。 Terraform 授予权限或创建支持资源。它不会打开LangSmith中的功能。

如果您自带 IAM (BYOIAM)，请检查您的云的要求：|特色| AWS 与 BYOIAM | Azure 与 BYOIAM |谷歌云与 BYOIAM |
| - | - | - | - |
| [GitHub builds](/langsmith/byoc-deploy-from-github) |设置`deployment_builds = true`。 |在活动数据平面上设置`deployment_builds = true`。 |设置`deployment_builds = true`。 |
| [Scale to zero](/langsmith/byoc-serverless-dedicated#enable-scale-to-zero) |没有额外的 Terraform 设置。 |与支持人员确认资格。 |设置`scale_to_zero = true`。 |
| [Dedicated deployments](/langsmith/byoc-serverless-dedicated#enable-dedicated-deployments) |设置`dedicated_deployments = true`。 |在数据平面上设置`dedicated_deployments = true`。 |设置`dedicated_deployments = true`。 |
| [Monitoring and logs](/langsmith/byoc-monitoring-logs) |不支持。 |在数据平面上设置`deployment_observability = true`。 |不支持。 |
| [Custom namespaces](/langsmith/byoc-namespaces-identities#deploy-to-a-custom-namespace) |没有地形变化。 |没有地形变化。 |没有地形变化。 |

在包含您需要的输入的版本（例如 v0.18.9）中使用 [AWS BYOIAM module](https://github.com/langchain-ai/terraform/tree/v0.18.9/modules/byoc/aws/byoiam)、[Azure access module](https://github.com/langchain-ai/terraform/tree/v0.18.9/modules/byoc/azure/langsmith-byoc-access) 或 [Google Cloud service account module](https://github.com/langchain-ai/terraform/tree/v0.18.9/modules/byoc/gcp/langsmith-byoc-service-account)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/byoc-optional-features.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。