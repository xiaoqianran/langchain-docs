<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Agent Auth and identity | https://docs.langchain.com/langsmith/agent-auth-overview -->

# 代理授权和身份

为在 LangSmith 中运行的代理找到正确的身份和凭据设置。

代理身份告诉LangSmith哪个[agent environment](/langsmith/agent-environments)正在发出请求。代理身份验证颁发令牌，用于识别代理并存储代理和工具用于连接到其他服务的凭据。

## 选择身份验证设置

|你想做什么 |从哪里开始 |
| - | - |
|让已部署的代理调用您的云本身，而不存储云密钥 | [Configure outbound workload identity for an agent](/langsmith/agent-workload-identity) |
|验证LangSmith颁发的代理访问令牌 | [Verify agent access tokens](/langsmith/agent-access-tokens) |
|使用工作区身份而不是代理身份，例如导出目的地 | [Configure workspace outbound identities](/langsmith/outbound-identities) |
|连接外部帐户以供代理通过工具网关使用 | [Connect accounts to Tool Gateway](/langsmith/tool-gateway-connect-accounts#connect-an-account-for-an-agent) |

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/agent-auth-overview.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。