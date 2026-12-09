<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Set up a custom domain for an Agent Server | https://docs.langchain.com/langsmith/agent-server-custom-domain -->

# 为代理服务器设置自定义域

将您拥有的子域连接到 LangSmith 云上的代理服务器。

自定义域可让客户通过您拥有的子域访问您的 [Agent Server](/langsmith/deploy-to-cloud)。默认代理服务器 URL 继续有效。

## 先决条件

* 在 LangSmith 云上使用具有专用计算功能的付费代理服务器。该功能必须可用于您的组织和部署。预览版本、免费试用、扩展到零、BYOC、混合或自托管部署不支持自定义域。
* 您需要更新部署的权限 (`deployments:update`) 以及编辑子域 DNS 记录的权限。
* 每个代理服务器使用一个确切的子域，例如`agent.example.com`。仅输入主机名，不输入 `https://` 或路径。不支持根域和通配符。

如果**自定义域**未出现在**代理服务器设置**中，请[contact LangChain support](https://support.langchain.com)检查代理服务器的可用性。

## 添加并验证域

要连接您的子域：1. 从 **代理服务器**，选择您的代理服务器。选择齿轮图标（**代理服务器设置**）。
2. 在 **自定义域** 下，输入您的子域并选择 **添加域**。
3. 在您的 DNS 提供商处，使用 LangSmith 中显示的名称和值添加两条记录：
   * **CNAME**：将您的子域直接指向显示的目标。如果您的提供商提供代理，请将记录设置为仅 DNS。
   * **TXT**：直接添加显示的记录以证明所有权。核实后保留记录。
4. 选择**验证 DNS**。如果验证失败，请检查两条记录是否与显示的名称和值匹配。等待 DNS 更改传播，然后重试。
5. 等待状态从**正在颁发证书**变为**已上线**。如果状态显示**失败**，请检查**自定义域**中的错误。 LangSmith 自动重试证书颁发。
6. 状态为 **Live** 后，在将客户端切换到自定义域之前测试对自定义域的 HTTPS 请求。

自定义域更改与其他代理服务器设置分开生效。您不需要选择**保存**。

![Agent Server settings showing how to add a subdomain, find its DNS records, and verify it until the status is Live.](https://mintcdn.com/langchain-5e9cc07a/JSQCfNsZ2_aLDwSu/images/agent-server-custom-domain-light.gif?s=718218ae42dfbc9c63b4db3783c05991)

添加自定义域并在代理服务器设置中验证 DNS。该记录使用示例 DNS 值。## 删除域名

在删除自定义域之前，将客户端切换回默认代理服务器 URL。在“**自定义域**”下，选择“**删除域**”，然后确认。 LangSmith 删除路由后，对自定义域的 HTTPS 请求将停止工作。要重用子域，请等待清理完成并使用 LangSmith 提供的新 TXT 记录。

## 另请参阅

* [Manage an Agent Server](/langsmith/manage-agent-server)
* [Restrict inbound access to an Agent Server](/langsmith/deployment-ip-allowlist)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/agent-server-custom-domain.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。