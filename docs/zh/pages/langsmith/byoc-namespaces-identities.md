<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Kubernetes namespaces and identities on BYOC | https://docs.langchain.com/langsmith/byoc-namespaces-identities -->

# BYOC 上的 Kubernetes 命名空间和身份

将代理服务器部署到自定义 Kubernetes 命名空间，并在 BYOC 数据平面上添加每个部署的服务帐户和 SecretProviderClass。

在 BYOC 数据平面上，您可以将每个 Agent Server 部署放置在特定于工作区的 Kubernetes 命名空间中，并为其提供自己的 Kubernetes 资源。其他可选功能请参见[Optional BYOC features](/langsmith/byoc-optional-features)。

## 部署到自定义命名空间

自定义命名空间允许您将部署放置在特定于工作区的 Kubernetes 命名空间中。它们可在 AWS、Azure 和 Google Cloud 上使用，无需进行 Terraform 更改。您不能将自定义命名空间用于无服务器部署或使用侦听器的部署。

部署到自定义命名空间：1. [Contact LangChain support](https://support.langchain.com) 以及所需的命名空间名称和相应的工作空间 ID。 LangChain 为您设置命名空间。您无法在数据平面设置中或通过 API 自行添加它们。不要请求系统命名空间或在同一数据平面上跨工作区重复使用命名空间。
2. LangChain 配置命名空间后，在工作区中启动部署并选择 **Kubernetes 命名空间**。如果保留默认值，部署将使用数据平面的安装命名空间。
3. 提交部署。创建后您无法更改其名称空间。要移动它，请在目标命名空间中创建一个新部署。在请求支持人员将命名空间从工作区的允许列表中删除之前，先删除命名空间中的部署。

## 添加每个部署的身份和 SecretProviderClasses在受支持的 AWS、Azure 和 Google Cloud 数据平面上，额外的清单允许每个代理服务器部署使用自己的云身份并从云机密管理器挂载机密。 LangSmith 仅接受 `ServiceAccount` 和 `SecretProviderClass` 资源。如果 **部署设置** 中缺少 **Kubernetes 资源**，请检查您的权限并询问 LangChain 支持您的数据平面是否需要升级。请勿更改 BYOC 数据平面上的 Helm 值。

添加清单之前：

* **服务帐户**：授予云身份访问代理所需资源的权限。将身份绑定到 Kubernetes 服务帐户名称和部署的命名空间。
* **秘密安装**：通过 LangChain 支持确认集群具有 Secrets Store CSI 驱动程序和云的提供程序。默认情况下，BYOC 不会安装它们。 `SecretProviderClass` 两者都需要，并且必须使用 Pod 的工作负载标识。 `ServiceAccount` 不需要驱动程序。

配置部署：1. 打开 **部署设置** > **Kubernetes 资源** 并将 YAML 粘贴到 **额外 Kubernetes 清单**中。使用编辑器中显示的名称前缀并省略 `metadata.namespace`。不要在清单中包含凭据。 LangSmith 以明文形式存储它们。
2. 选择**服务帐户名称**。如果您添加了`SecretProviderClass`，请在**秘密挂载**下设置其**挂载路径**。机密在该路径中显示为文件。
3. 选择**保存并重新部署**。

您还可以通过数据平面上的部署 API 设置 `extra_manifests`。清单格式和云示例请参见[Per-deployment identity examples](/langsmith/self-hosted-deployment-identities#examples)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/byoc-namespaces-identities.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。