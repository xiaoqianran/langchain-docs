<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Deploy to BYOC | https://docs.langchain.com/langsmith/deploy-to-byoc -->

# 部署到 BYOC

将 LangSmith 代理服务器部署到自带云数据平面。

[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 在您的云环境中运行 LangSmith 代理服务器。 LangChain 操作数据平面，因此您可以部署代理而无需管理底层基础设施。详情请参阅[shared responsibility model](/langsmith/byoc-shared-responsibility)。

## 部署之前

您需要一个活动数据平面和该数据平面上的 LangSmith 工作区。如果您没有数据平面，请按照 [AWS](/langsmith/byoc-onboarding-aws)、[Azure](/langsmith/byoc-onboarding-azure) 或 [Google Cloud](/langsmith/byoc-onboarding-gcp) 的入门指南进行操作。

数据平面默认使用专用端点。打开工作区之前，[connect to the data plane's network](/langsmith/byoc-usage#find-your-data-plane-endpoint)，在 Chrome 或 Edge 中，[allow local network access](/langsmith/byoc-usage#allow-local-network-access-in-chrome-and-edge)。

## 创建代理服务器

在 LangSmith 中，切换到 BYOC 数据平面上的工作区并从 **代理服务器** 启动新部署。选择来源：

* **Docker 镜像**：使用 [⟦T0⟧](/langsmith/cli#build) 打包您的应用程序。将图像推送到数据平面可以访问的注册表，然后在**图像路径**中输入其路径。
* **GitHub 存储库**：[Enable GitHub builds](/langsmith/byoc-deploy-from-github) 从数据平面中的源代码构建。

要启用 GitHub 构建、扩展到零、专用部署、监控、自定义命名空间或每个部署身份，请参阅 [Optional BYOC features](/langsmith/byoc-optional-features)。

## 使用您的部署使用 [BYOC usage guide](/langsmith/byoc-usage) 查找您的数据平面端点并配置您的应用程序以向其发送跟踪和 API 请求。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/deploy-to-byoc.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。