<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Deploy a Managed Agent | https://docs.langchain.com/langsmith/javascript/managed-agents-deploy -->

# 部署托管代理

使用 mda CLI 测试和部署 LangSmith 托管代理。

部署托管代理会将代码优先项目编译为托管 LangGraph 应用程序，将部署拥有的上下文同步到 [Context Hub](/langsmith/javascript/managed-agents-context-hub)，上传已编译的源代码，并触发 LangSmith 托管部署构建。结果是[Agent Server](/langsmith/agent-server)部署，包括代理服务器API和[MCP endpoint](/langsmith/javascript/managed-agents-mcp-endpoint)。

> [!注意]
>
> LangSmith 托管代理位于 [LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/javascript/managed-agents-deploy#select-a-self-hosted-instance) 上的 [beta](/langsmith/release-stages)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

本页介绍秘密路由和部署选项。要在部署之前测试代理，请参阅[Develop locally with LangSmith Studio](/langsmith/javascript/managed-agents-local-development)。有关命令标志、部署步骤列表和故障排除，请参阅 [CLI reference](/langsmith/javascript/managed-agents-cli)。要部署已完成的开源项目，请参阅 [design agent](/langsmith/javascript/managed-agents-design-agent) 和 [persistent agent](https://github.com/langchain-samples/Persistent-Agent) 模板。

## 先决条件

对于 CLI 部署，请确保您拥有：

* LangSmith 云、[BYOC data plane](/langsmith/byoc-onboarding-aws) 或[self-hosted instance](#select-a-self-hosted-instance) 上的工作区。

* [LangSmith API key](/langsmith/create-account-api-key) 用于该工作区，位于 `.env` 或您的 shell 环境中。在交互式终端上，`mda deploy` 会提示您输入密钥或通过浏览器登录。

* 从 `managed-deepagents` 安装`mda` CLI。

* 使用 `npm install` 安装 TypeScript 项目的项目依赖项。* 直接调用其提供者的模型的模型提供者凭据，例如`.env`中的`OPENAI_API_KEY`。使用您自己的提供商密钥的 [Gateway model](/langsmith/javascript/managed-agents-agent-definition#use-llm-gateway) 需要 [provider secret](/langsmith/llm-gateway-provider-authentication#add-a-provider-key) 来代替。

## 选择 SaaS 区域

`LANGSMITH_ENDPOINT` 选择 CLI 部署到的 LangSmith 区域。默认情况下，CLI 以 GCP US 为目标。

在首次部署之前，在项目的 `.env` 或 shell 环境中设置 `LANGSMITH_ENDPOINT`：

|地区 |端点 |部署支持 |
| - | - | - |
| GCP 美国 (`smith.langchain.com`) | `https://api.smith.langchain.com` |支持 |
| GCP 欧盟 (`eu.smith.langchain.com`) | `https://eu.api.smith.langchain.com` |支持 |
| GCP 亚太地区 (`apac.smith.langchain.com`) | `https://apac.api.smith.langchain.com` |支持 |
| AWS 美国 (`aws.smith.langchain.com`) | `https://aws.api.smith.langchain.com` |支持 |
| Azure 美国 (`azure.smith.langchain.com`) | `https://azure.api.smith.langchain.com` |支持 |

例如，要部署到 GCP EU：

```text .env theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
LANGSMITH_ENDPOINT=https://eu.api.smith.langchain.com
```

凭证必须属于目标区域。在第一次部署之前设置 `LANGSMITH_ENDPOINT`，因为它还会选择浏览器登录进行身份验证的区域。非交互式运行无法回退到浏览器登录，因此在 CI 中为目标区域设置 `LANGSMITH_API_KEY`。

有关区域的更多信息，请参阅[Regions FAQ](/langsmith/regions-faq)。

> [!注意]
>
> [Tool Gateway](/langsmith/tool-gateway) 工具，包括内置 [web search](/langsmith/javascript/managed-agents-search)，仅在工具网关支持的区域中可用。

## 选择 BYOC 数据平面对于 BYOC，请使用 LangSmith 托管代理 CLI 和 SDK v0.10 或更高版本。将 `LANGSMITH_ENDPOINT` 设置为数据平面的 API URL，而不是 SaaS 区域端点。在 **设置 > 数据平面** 中找到端点。参见[BYOC usage](/langsmith/byoc-usage)。

将 `LANGSMITH_API_KEY` 设置为该数据平面内工作空间的键。将 `LANGSMITH_WORKSPACE_ID` 设置为目标工作空间 ID，或将 `--workspace-id` 传递给 `mda deploy`。在部署之前，在项目的 `.env` 或 shell 环境中配置这些值。

CLI 从数据平面端点派生部署 API URL。请勿将 `/api-host` 附加到 `LANGSMITH_ENDPOINT`。

BYOC 数据平面不支持 Serverless Agent 服务器。运行 `mda deploy --push-to <image-repository>` 来构建并推送您的代理映像。 CLI 默认创建专用代理服务器，因此您不需要传递`--agent-server-type dedicated`。

## 选择自托管实例

LangSmith 托管代理支持 LangSmith v0.18 或更高版本并启用 [Agent Server hosting](/langsmith/enable-self-hosted-agent-server)。

> [!注意]
>
> 使用 LangSmith 托管代理 CLI 和 SDK v0.11 或更高版本进行自托管兼容性修复。

在项目的 `.env` 或 shell 环境中设置这些值：* **`LANGSMITH_ENDPOINT`**：您的实例的 URL，例如 `https://langsmith.example.com`。 [LangSmith SDKs use](/langsmith/self-host-usage) 也可以使用 `/api/v1` URL。不要以 `/api` 或 `/api-host` 结尾。 CLI 从中派生部署 API URL。
* **`LANGSMITH_API_KEY`**：该实例上工作区的 API 密钥。
* **`LANGSMITH_WORKSPACE_ID`**：目标工作空间ID。您还可以将 `--workspace-id` 传递给 `mda deploy`。

运行 `mda deploy --push-to <image-repository>` 构建代理映像并将其推送到您的实例可以从中提取的注册表。当您以这种方式部署时，CLI 将创建专用代理服务器。自托管LangSmith不支持无服务器代理服务器。

## 部署到LangSmith

部署本地项目：

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx mda deploy
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm exec mda deploy
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx mda deploy
```

> [!提示]
>
> `mda deploy` 将本地项目输入路由到不同的托管表面：
>
> ```text theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> instructions.md + skills/**  -> Context Hub deploy-owned context
> .env                         -> deploy auth + non-reserved hosted secrets, not archived
> project source files         -> .mda/build source archive -> hosted deployment
> schedules/**                 -> LangSmith cron jobs after the deployment is live
> ```

当目录名称不是您想要的名称时，显式设置部署名称：

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx mda deploy --name persistent-agent
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm exec mda deploy --name persistent-agent
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx mda deploy --name persistent-agent
```

`mda deploy` 默认创建一个 Serverless Agent Server。创建专用代理服务器时使用`--agent-server-type dedicated`。遗留的 `--deployment-type` 拼写仍然被接受。如果您的 CLI 无法识别代理服务器标志，请使用旧拼写或升级。

无服务器在每个LangSmith云区域中都可用。自托管和混合环境拒绝无服务器部署。使用 `dedicated` 实现始终开启的容量。

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx mda deploy --agent-server-type dedicated
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm exec mda deploy --agent-server-type dedicated
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx mda deploy --agent-server-type dedicated
```使用 `--no-wait` 触发构建而不轮询完成：

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx mda deploy --no-wait
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm exec mda deploy --no-wait
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx mda deploy --no-wait
```

设置 `--no-wait` 时，将跳过该部署调用的计划协调，因为 CLI 在部署达到 `DEPLOYED` 之前退出。

成功后，CLI 将打印 LangSmith 部署仪表板 URL。有关完整的部署步骤列表，请参阅[CLI reference](/langsmith/javascript/managed-agents-cli#deploy-projects)。

## 秘密和环境文件

Shell 变量赢得了项目 `.env` 的设置 `mda deploy` 用于验证和路由部署的设置，例如 `LANGSMITH_API_KEY` 和 `LANGSMITH_ENDPOINT`。部署机密是例外：`mda deploy` 仅从项目 `.env` 上传它们，而不是从您的 shell 上传它们。使用 `.env` 作为验证部署的 LangSmith API 密钥以及托管部署所需的运行时机密：

```text .env theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
LANGSMITH_API_KEY=<LANGSMITH_API_KEY>
OPENAI_API_KEY=<OPENAI_API_KEY>
GITHUB_MCP_TOKEN=<GITHUB_MCP_TOKEN>
DATABASE_URL=<DATABASE_URL>
MDA_INGRESS_SECRET=<MDA_INGRESS_SECRET>
```

仅当项目声明[backend identity](/langsmith/javascript/managed-agents-identity#configure-identity-with-your-own-backend)时才需要`MDA_INGRESS_SECRET`。当存在该声明且缺少该值时，部署将在预检中失败。

`LANGSMITH_API_KEY`、`LANGGRAPH_HOST_API_KEY`、`LANGCHAIN_API_KEY`等平台变量被保留。 `LANGSMITH_API_KEY` 对部署进行身份验证。它们都不会作为用户管理的部署机密上传。当 `mda deploy` 创建或更新部署时，非保留的 `.env` 条目（例如模型提供程序密钥、MCP 令牌和自定义工具凭证）将作为托管部署机密转发。如果直接调用其提供程序的模型需要密钥，则部署在上传之前会失败，除非该密钥位于 `.env` 中。仅在 shell 中导出的密钥不会上传，因此将其移至 `.env` 中。使用您自己的提供商密钥的 [Gateway model](/langsmith/javascript/managed-agents-agent-definition#use-llm-gateway) 需要 [provider secret](/langsmith/llm-gateway-provider-authentication#add-a-provider-key) 来代替。 `.env` 中的密钥不算数。

保留的平台变量、空值、`.env`和`.env.*`文件不会复制到已编译的构建存档中。

有关身份验证密钥顺序和保留变量，请参阅[CLI reference](/langsmith/javascript/managed-agents-cli#authentication)。

## 从 Studio 部署现成的代理

LangSmith Studio 在 **现成代理** 下列出了预构建的托管代理模板。要在不使用 CLI 的情况下部署模板，请选择模板并遵循 **从模板开始** 流程：连接 GitHub、添加模型密钥、添加支付卡并进行部署。

模型密钥步骤接受 Anthropic 或 OpenAI API 密钥并将其存储为工作区密钥（`ANTHROPIC_API_KEY` 或 `OPENAI_API_KEY`）。

预构建模板在 BYOC 上不可用。要自行部署模板的存储库，请参阅 [design agent](/langsmith/javascript/managed-agents-design-agent) 和 [Persistent Agent](https://github.com/langchain-samples/Persistent-Agent) 模板。## 从 GitHub 部署

从LangSmith云中的 GitHub 存储库构建和部署代理，并可选择在分支推送时自动重建。首先为您的存储库授权 GitHub 应用程序。参见[Manage GitHub repository access](/langsmith/deploy-to-cloud#manage-github-repository-access)。

从 GitHub 部署：

1. 将您的 [Managed Agent project](/langsmith/javascript/managed-agents-project-structure) 推送到 GitHub。不要提交 `.env` 或 `.mda/build/`。
2. 在[LangSmith](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-managed-agents-deploy)中，打开**代理服务器**并选择**+代理服务器**。选择您的存储库，命名部署，然后设置分支或标签。
3. 选择 **这是托管代理项目** 并将 **项目目录** 设置为包含 `agent.py` 或 `agent.ts` 的路径（`.` 表示存储库根目录）。
4. 为 [Agent Server type](/langsmith/cloud-platform-features#deployment-types) 选择 **无服务器** 或 **专用**，并可选择启用推送自动更新。
5. 在 **环境变量** 下添加模型提供程序密钥和其他机密，然后选择 **提交**。

LangSmith 在构建期间编译项目，将 `instructions.md` 和 `skills/` 从存储库同步到 Context Hub，并设置声明的时间表和通道。

## 部署故障排除

有关部署故障排除，请参阅[CLI reference](/langsmith/javascript/managed-agents-cli#troubleshooting)。

如果部署达到`BUILD_FAILED`或`DEPLOY_FAILED`，请打开LangSmith中打印的部署URL并检查修订日志。

## 后续步骤> [卡][Agent Server](/langsmith/agent-server)
>
> 探索托管部署的运行时。

> [卡][MCP endpoint](/langsmith/javascript/managed-agents-mcp-endpoint)
>
> 将部署的代理作为工具公开给 MCP 客户端。

> [卡][Identity](/langsmith/javascript/managed-agents-identity)
>
> 对调用者进行身份验证并提供私有线程。

> [卡][Schedules](/langsmith/javascript/managed-agents-schedules)
>
> 根据托管 cron 计划运行代理。

> [卡][Custom tools](/langsmith/javascript/managed-agents-tools)
>
> 将创作的 LangChain 工具添加到代理定义中。

> [卡][CLI reference](/langsmith/javascript/managed-agents-cli)
>
> 查找每个 `mda` 命令和标志。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-deploy.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。