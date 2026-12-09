<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Deploy from GitHub on BYOC | https://docs.langchain.com/langsmith/byoc-deploy-from-github -->

# 在 BYOC 上从 GitHub 部署

从 GitHub 存储库在 BYOC 数据平面上构建和部署代理服务器。

GitHub 部署在数据平面内构建您的应用程序映像。对于 BYOIAM，请先申请 `deployment_builds = true`。在 Azure 中，将其设置在活动数据平面的 `data_planes` 条目下，并保留 `reduced_access = false` 直到构建准备就绪。确保`Microsoft.ContainerRegistry`资源提供者已注册。如果您限制出站访问，请允许数据平面访问 GitHub 和您的构建使用的包注册表。

LangChain 启用 GitHub 构建后，拥有数据平面的组织的管理员将配置部署 GitHub 应用程序。该应用程序由该数据平面上的所有工作区共享。设置和部署：

1. 开始部署并选择 **来源** > **GitHub 存储库**。选择 **配置 GitHub 应用程序**。

2. 在**设置部署 GitHub 应用程序**中，选择**在 GitHub 上创建应用程序**。为应用程序指定一个唯一的名称，并使用以下设置对其进行配置。从 LangSmith 对话框复制 URL 以使用正确的主机。| GitHub 应用程序设置 |价值|
   | - | - |
   | **主页网址** |对话框中显示的 LangSmith UI 原点。 |
   | **回调网址** | `https://<data-plane-host>/api-host/v1/integrations/github/callback` |
   | **Webhook URL** | `https://<data-plane-host>/api-host/v1/integrations/github/webhook` |
   | **存储库权限** | **内容**和**元数据**：**只读**。 **检查**和**拉取请求**：**读取和写入**。 |
   | **帐户和组织权限** |没有任何。 |
   | **订阅活动** | **推送**和**拉取请求**。 |
   |安装选项|启用**安装期间请求用户授权 (OAuth)** 和**更新时重定向**。将 **设置 URL** 留空。 |
   | Webhook 选项 |选择 **Active**，保持 SSL 验证启用，并设置 Webhook 机密。 |

3. 在应用程序的 GitHub 设置中生成客户端密钥和私钥。在 LangSmith 中，输入 **应用程序 ID**、**GitHub 应用程序名称**（应用程序 GitHub URL 中的名称）、**客户端 ID**、**客户端密钥** 和 **私钥 (PEM)**。输入您在 GitHub 上设置的相同 **Webhook 密钥**，然后选择 **保存配置**。

4. 在拥有存储库的 GitHub 帐户或组织上安装应用程序，并授予其对该存储库的访问权限。返回LangSmith并选择存储库。5. 在 **Git Ref（分支或标签）** 中输入分支或标签，并在 **LangGraph API 配置文件** 中输入相对于存储库的 [configuration file path](/langsmith/cli#configuration-file)。对于分支，可以选择**推送到分支时自动更新部署**。提交部署。

GitHub 必须能够访问 webhook URL 才能在推送时自动更新。通过 VPN 进行的浏览器访问不会使该 URL 可从 GitHub 访问。如果 GitHub 无法访问它，请手动创建修订版或部署 Docker 映像。

LangChain 允许 GitHub 根据请求进行构建。请求流程和BYOIAM设置请参见[Optional BYOC features](/langsmith/byoc-optional-features)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/byoc-deploy-from-github.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。