<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Deploy with control plane | https://docs.langchain.com/langsmith/deploy-with-control-plane -->

# 使用控制平面进行部署

使用控制平面 UI 构建 Docker 映像并将应用程序部署到自托管 LangSmith 实例。

> [!注意]
>
> **本指南适用于实例上具有 [enabled Agent Server hosting](/langsmith/enable-self-hosted-agent-server#enable-langsmith-deployment) 的自托管 LangSmith 客户**。对于云客户，请参阅[Deploy on Cloud](/langsmith/deploy-to-cloud)。对于没有控制平面的独立代理服务器，请参阅[Self-host standalone servers](/langsmith/deploy-standalone-server)。

本指南向您展示如何使用 [control plane](/langsmith/control-plane) 将应用程序部署到 [self-hosted](/langsmith/self-hosted) LangSmith 实例。使用控制平面，您可以在本地构建 Docker 映像，将它们推送到 Kubernetes 集群有权访问的注册表，并使用 [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-deploy-with-control-plane) 部署它们。

## 拓扑结构

在现有自托管 LangSmith 实例上启用代理服务器托管会添加控制平面、数据平面侦听器以及在集群中配置代理服务器的操作员。基础LangSmith平台继续处理可观察性、评估和提示；部署的代理服务器将跟踪发送回它。

有关启用代理服务器托管添加的组件的详细信息，请参阅[Enable Agent Server hosting](/langsmith/enable-self-hosted-agent-server#enable-langsmith-deployment)。

## 概述

部署到具有控制平面的自托管 LangSmith 实例的应用程序使用 Docker 映像。在本指南中，应用程序部署工作流程为：1. 使用 `langgraph dev` 或 [Studio](/langsmith/studio) 在本地测试您的应用程序。
2. 使用`langgraph build`命令构建Docker镜像。
3. 将映像推送到您的基础设施可访问的容器注册表。
4. 通过指定图像 URL 从 [control plane UI](/langsmith/control-plane#control-plane-ui) 进行部署。

## 先决条件

在完成本指南之前，您需要具备以下条件：

* [Agent Server hosting enabled](/langsmith/enable-self-hosted-agent-server#enable-langsmith-deployment) 在您的自托管 LangSmith 实例上。
* 在启用代理服务器托管的情况下访问[LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-deploy-with-control-plane)。
* Kubernetes 集群可访问的容器注册表。如果使用需要身份验证的私有注册表，则必须将映像拉取机密配置为基础架构设置的一部分。参见[Private registry authentication](#private-registry-authentication)。

## 步骤1.本地测试

部署之前，请在本地测试您的应用程序。您可以使用[LangGraph CLI](/langsmith/cli#dev)在开发模式下运行代理服务器：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langgraph dev
```

有关本地测试的完整指南，请参阅[Local server quickstart](/langsmith/local-dev-testing)。

## 步骤 2. 构建 Docker 镜像

使用 [⟦T5⟧](/langsmith/cli#build) 命令构建应用程序的 Docker 映像：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langgraph build -t my-image
```

构建命令选项包括：|选项|默认 |描述 |
| - | - | - |
| `-t, --tag TEXT` |必填| Docker 镜像的标签 |
| `--platform TEXT` | |要构建的目标平台（例如，`linux/amd64,linux/arm64`）|
| `--pull / --no-pull` | `--pull` |使用最新的远程 Docker 镜像构建 |
| `-c, --config FILE` | `langgraph.json` |配置文件路径 |

平台规范示例：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langgraph build --platform linux/amd64 -t my-image:v1.0.0
```

有关完整详细信息，请参阅[CLI reference](/langsmith/cli#build)。

## 步骤 3. 推送到容器注册表

将您的映像推送到 Kubernetes 集群可访问的容器注册表。具体命令取决于您的注册表提供商。

> [!提示]
>
> 使用版本信息标记您的映像（例如，`my-registry.com/my-app:v1.0.0`），以便更轻松地回滚。

## 步骤 4. 使用控制平面 UI 进行部署

[control plane UI](/langsmith/control-plane#control-plane-ui) 允许您创建和管理代理服务器、查看日志和指标以及更新配置。要在[LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-deploy-with-control-plane)中创建新的代理服务器：1. 在左侧导航面板中，选择“**代理服务器**”。
2. 在右上角，选择**+代理服务器**。
3. 在代理服务器配置面板中，提供：
   * **图片URL**：您在[Step 3](#step-3-push-to-container-registry)中推送的完整图片URL。
   * **侦听器/计算 ID**：选择为您的基础架构配置的侦听器。
   * **命名空间**：要部署到的 Kubernetes 命名空间。
   * **环境变量**：任何所需的配置（API 密钥等）。
   * 根据需要进行其他代理服务器设置。
4. 选择**提交**。

控制平面将与您的 [data plane](/langsmith/data-plane) 监听器协调来部署您的应用程序。

创建代理服务器后，基础架构为[provisioned asynchronously](/langsmith/control-plane#asynchronous-deployment)。部署可能需要长达几分钟的时间，由于数据库创建，初始部署需要更长的时间。

从控制平面 UI 中，您可以查看构建日志、服务器日志和代理服务器指标，包括 CPU/内存使用情况、副本和 API 性能。更多详情请参阅[control plane monitoring documentation](/langsmith/control-plane#monitoring)。> [!注意]
>
> 每个代理服务器将其跟踪发送到[agent environment](/langsmith/agent-environments)。如果您不这样做 [deploy to an agent environment](/langsmith/deploy-to-agent-environment)，LangSmith 将为代理服务器创建一个代理，并使用从其名称派生的 ID。跟踪环境变量由控制平面自动设置。

## 更新代理服务器

要部署应用程序的新版本，请创建一个 [new revision](/langsmith/control-plane#revisions)：

从LangSmith UI开始：

1. 在左侧导航面板中，选择“**代理服务器**”。
2. 选择现有的代理服务器。
3. 在代理服务器视图中，选择右上角的 **+ 新修订版**。
4.更新配置：
   * 将**图像 URL** 更新为您的新图像版本。
   * 如果需要更新环境变量。
   * 根据需要调整其他设置。
5. 选择**提交**。

### 传播替换的许可证密钥

当您将安装密钥替换为新值时，由自承载控制平面管理的现有代理服务器将保留其先前的许可证密钥。这适用于离线续订和新颁发的替换密钥。单独重新启动 LangSmith 或代理服务器 Pod 不会更新现有部署上的密钥。

> [!注意]
>
> 如果您的续订保留相同的许可证密钥值，则不需要新的修订。> [!警告]
>
> 当未设置 `config.existingSecretName` 时，Helm 图表会创建您的 LangSmith Secret。在这种情况下，请在替换许可证密钥之前确认您的值中已设置 `config.apiKeySalt`。当 `config.apiKeySalt` 未设置时，较旧的图表版本会回退到 `api_key_salt` 的许可证密钥，因此替换密钥也会更改盐。更改盐会使每个 API 密钥失效，并使存储的工作区机密不可读。如果未设置 `config.apiKeySalt`，请将其设置为当前许可证密钥值，而不是替换密钥。

要将替换许可证密钥传播到现有代理服务器：1. 更新自托管 LangSmith 安装上的许可证密钥并确认控制平面重新加载它：
   * **Helm 值**：确认`config.apiKeySalt`已设置，然后更新`config.langsmithLicenseKey`并运行`helm upgrade`。
   * **现有 Kubernetes Secret**：更新 `config.existingSecretName` 命名的 Secret 中的 `langsmith_license_key`，而不更改 `api_key_salt`，然后重新启动读取它的 LangSmith 工作负载。参见[Use an existing secret for your installation](/langsmith/self-host-using-an-existing-secret#replace-the-license-key)。
   * **任务控制**：更新**许可证和升级**页面上的密钥。参见[Upgrade LangSmith and change its license](/langsmith/self-hosted-mission-control#upgrade-langsmith-and-change-its-license)。
2. 等待控制平面 Pod 完成转出。
3. 使用[Update an Agent Server](#update-deployment) 中的步骤为每个现有代理服务器创建新版本。如果您的应用程序代码未更改，请保留提供流量的修订版本的映像和设置。 **+ 新修订** 表单从最新修订开始，即使该修订失败。在这种情况下，请输入服务修订版本的图像，而不是接受默认值。
4. 等待每个新修订版达到 **已部署** 状态。

要通过 [control plane API](/langsmith/api-ref-control-plane) 创建修订，请将 `secrets` 保留在请求之外，以便每个修订保留其当前的环境变量。参见[Secrets](/langsmith/api-ref-control-plane#secrets)。省略的图像来自最新版本。如果该修订版失败，请将 `source_revision_config.image_uri` 设置为服务修订版的映像。在没有控制平面的情况下运行的独立代理服务器在启动时从其自己的环境中读取`LANGGRAPH_CLOUD_LICENSE_KEY`。更新该变量并重新启动它们。参见[Self-host standalone servers](/langsmith/deploy-standalone-server)。

## 私有注册中心认证

如果您的容器注册表需要身份验证（例如 AWS ECR、Azure ACR、GCP ArtifactRegistry、私有 Docker 注册表），则必须在部署应用程序之前配置 Kubernetes 映像拉取机密。这是一次性基础设施配置。

> [!注意]
>
> **此配置是在基础架构级别完成的，而不是针对每个代理服务器。** 配置完成后，所有代理服务器都会自动继承注册表凭据。

在 LangSmith Helm 图表的 `values.yaml` 文件中配置 `imagePullSecrets`。详细步骤请参见[Enable Agent Server hosting guide](/langsmith/enable-self-hosted-agent-server#enable-langsmith-deployment)。

有关为不同注册表提供商创建镜像拉取机密的详细步骤，请参阅[Kubernetes documentation on pulling images from private registries](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/)。

## 后续步骤

* **[Control plane](/langsmith/control-plane)**：了解有关控制平面功能的更多信息。
* **[Data plane](/langsmith/data-plane)**：了解数据平面架构。
* **[Observability](/langsmith/observability)**：通过自动跟踪监控您的代理服务器。
* **[Studio](/langsmith/studio)**：测试和调试已部署的应用程序。
* **[LangGraph CLI](/langsmith/cli)**：完整的 CLI 参考文档。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/deploy-with-control-plane.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。