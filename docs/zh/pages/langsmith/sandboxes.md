<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: LangSmith Sandboxes | https://docs.langchain.com/langsmith/sandboxes -->

# LangSmith 沙箱

使用 LangSmith 托管沙箱在隔离环境中安全地执行代码并与文件系统交互。

沙箱是隔离的环境，允许代理安全地执行潜在风险的操作，例如运行任意代码或与文件系统交互，而不会影响您的主要基础设施。

从[LangSmith homepage](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-sandboxes)，选择**沙箱**来管理所有沙箱资源。

![Sandboxes overview page](https://mintcdn.com/langchain-5e9cc07a/5nd3ca6haxRbnJZj/images/langsmith/sandboxes/sb-overview.png?fit=max\&auto=format\&n=5nd3ca6haxRbnJZj\&q=85\&s=6c2848ea69c0a99cbdd0930ceb91daa5)

## 可用性

沙箱通常在所有 [LangSmith Cloud regions](/langsmith/cloud-regions)、[BYOC](/langsmith/byoc) 和 [self-hosted](/langsmith/enable-self-hosted-sandboxes) 部署中可用。在 BYOC 上，使用属于 BYOC 工作区的 API 密钥。

自托管基础设施模型、扩展和升级请参见[Self-hosted Sandbox architecture](/langsmith/self-host-sandbox-architecture)。

## 网络访问

默认情况下，限制出站适用于非企业组织以及提出请求的组织。获得批准豁免的组织可以使用不受限制的出口。受限沙箱使用通用包注册表、源存储库和模型 API 的托管允许列表。 LangSmith 会阻止白名单之外的目的地，即使您将它们添加到沙箱的代理配置中也是如此。如果您需要不受限制的出口，请在 [file a support ticket](https://support.langchain.com) 中注明您的组织或工作区 ID、区域、所需的目的地和端口以及用例。有关更多信息，请参阅[restricted egress and access requests](/langsmith/sandbox-auth-proxy#organization-level-restricted-egress)。

## 开始吧

> [!注意]
>
> 本页上的 LangSmith 沙箱示例需要 `langsmith>=0.18.0` (Python) 或 `langsmith>=0.16.0` (TypeScript)。要升级现有安装，请运行 `pip install -U langsmith` 或 `npm install langsmith@latest`。如果您的代码使用`SandboxClient`，请参阅[Migrate from ⟦T10⟧](/langsmith/sandbox-sdk#migrate-from-sandboxclient)。

### 1.安装SDK

```bash Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# uv
uv add langsmith

# pip
pip install langsmith
```

```bash TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npm install langsmith
```

### 2.设置您的API密钥

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
export LANGSMITH_API_KEY="<your-api-key>"
```

### 3. 创建并运行沙箱

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith.sandbox import Sandboxes

sandboxes = Sandboxes()

with sandboxes.sandbox() as sb:
    result = sb.run("python3 -c 'print(2 + 2)'")
    print(result.stdout)  # "4\n"
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Client } from "langsmith";

const { sandboxes } = new Client();
const sandbox = await sandboxes.createSandbox();
const result = await sandbox.run("node -e 'console.log(2 + 2)'");
console.log(result.stdout); // "4\n"
await sandbox.delete();
```

> [!提示]
>
> 更喜欢命令行？ [Sandbox CLI](/langsmith/sandbox-cli) 允许您创建沙箱、运行命令和打开交互式 shell，而无需编写任何代码。

### 4. 与代理一起使用沙箱

要将沙箱连接到代理代码中，请参阅开源文档：

* **Deep Agents**：[Use ⟦T11⟧ as a backend](/oss/python/integrations/sandboxes/langsmith)，涵盖安装、后端创建和清理。
* **沙箱作为代理后端**：[Configure any sandbox as the execution backend](/oss/python/deepagents/sandboxes)自动为您的代理提供`execute`和文件系统工具。
* **LangChain / LangGraph 集成**：使用 LangSmith 沙箱作为第一方选项，或使用 [connect third-party providers](/oss/python/integrations/sandboxes)，例如 AgentCore、Daytona、E2B、Modal、Runloop 和 Vercel。

＃＃ 资源> [卡][Snapshots](/langsmith/sandbox-snapshots)
>
> 从 Docker 映像构建文件系统映像或捕获正在运行的沙箱，然后从中启动沙箱。

> [卡][Service URLs](/langsmith/sandbox-service-urls)
>
> 通过经过身份验证的 URL 访问在沙箱内运行的 HTTP 服务。

> [卡][Auth proxy](/langsmith/sandbox-auth-proxy)
>
> 将凭证注入出站 API 请求，无需硬编码机密。

> [卡][Mounts](/langsmith/sandbox-mounts)
>
> 将 S3 存储桶、GCS 存储桶和公共 Git 存储库附加到沙箱文件系统。

> [卡][Permissions](/langsmith/sandbox-permissions)
>
> 控制哪些工作区成员可以在创建沙箱后与其进行交互。

> [卡片][CLI](/langsmith/sandbox-cli)
>
> 从命令行构建快照、管理沙箱、打开控制台和隧道 TCP 端口。

> [卡][SDK usage](/langsmith/sandbox-sdk)
>
> 使用 Python 或 TypeScript SDK 以编程方式创建和管理沙箱。

> [卡][Self-hosted setup](/langsmith/enable-self-hosted-sandboxes)
>
> 使用 Helm 或 Terraform 在自托管 LangSmith 部署上启用沙箱。

> [卡][Harbor](/langsmith/harbor-integrations#sandboxes)
>
> 在 LangSmith 沙箱上运行 Harbor 评估和部署。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/sandboxes.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。