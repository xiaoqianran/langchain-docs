<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Connect to MCP servers | https://docs.langchain.com/langsmith/javascript/managed-agents-mcp-connectors -->

# 连接到 MCP 服务器

将工具从远程 MCP 服务器添加到托管代理。

将托管代理连接到远程 [Model Context Protocol (MCP)](/oss/javascript/deepagents/mcp) 服务器，以将其工具添加到代理中。 LangSmith 托管代理创建 MCP 客户端并加载工具。

大多数远程 MCP 服务器需要身份验证。 [connection](/langsmith/javascript/managed-agents-connections) 提供它，并将连接声明为用户所有，使每个调用者授权自己的帐户。对于您的工作区已在 [Tool Gateway](/langsmith/tool-gateway) 中管理的工具，请参阅 [Use Tool Gateway tools](#use-tool-gateway-tools)。

> [!注意]
>
> LangSmith 托管代理位于 [beta](/langsmith/release-stages)、[LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/javascript/managed-agents-deploy#select-a-self-hosted-instance)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

在`tools/mcp.ts`中声明MCP服务器：

```text theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
my-agent/
  agent.ts
  tools/
    mcp.ts
```

完整的项目布局请参见[Project structure](/langsmith/javascript/managed-agents-project-structure)。

要在项目中实现应用程序逻辑，请使用[authored tool](/langsmith/javascript/managed-agents-tools)。

## 添加 MCP 服务器

当工具已存在于远程 MCP 服务器上并且您希望 LangSmith 托管代理加载它们而不将它们导入代理定义中时，请使用 MCP 服务器。

**1.声明服务器**

使用 `defineMcp` 声明一台或多台远程服务器：

```ts tools/mcp.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { defineMcp } from "managed-deepagents";

export const mcp = defineMcp({
  servers: {
    langchainDocs: {
      transport: "http",
      url: "https://docs.langchain.com/mcp",
    },
  },
});
```

该模块必须导出名为 `mcp`。一个项目有一个 MCP 声明，因此声明其中的每个服务器。文件名还接受 `.tsx`、`.mts` 或 `.cts` 变体。托管代理支持可流式 HTTP (`"http"`) 和旧版 SSE (`"sse"`) 传输。不支持 Stdio MCP 服务器。通过 HTTP 公开 stdio 服务器或将其操作实现为 [authored tool](/langsmith/javascript/managed-agents-tools)。

有关连接选项，请参阅[Manage connections](/langsmith/javascript/managed-agents-connections)。

**2.选择工具（可选）**

默认情况下，托管代理公开每个服务器的每个工具。要仅公开选定的工具，请在该服务器的配置中设置允许列表：

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  transport: "http",
  url: "https://docs.langchain.com/mcp",
  includeTools: ["search_docs_by_lang_chain"],
}
```

要公开除选定工具之外的所有工具，请将 `includeTools` 替换为 `excludeTools`。

您可以同时使用这两个选项。拒绝列表在允许列表之后应用，并且同一工具不能出现在两个列表中。

选择在托管代理添加前缀之前使用原始 MCP 工具名称。默认情况下，工具名称以服务器名称为前缀以避免冲突。例如，来自 `langchainDocs` 服务器的 `search_docs_by_lang_chain` 工具公开为 `langchainDocs_search_docs_by_lang_chain`。

**3.通过凭证（可选）**

如果 MCP 服务器需要凭据，请在服务器配置上声明连接并在工作区中创建该连接。* **MCP OAuth**：对于通告 OAuth 并支持自动客户端注册的服务器，请使用`mda connections create <slug>`（从 MCP 声明推断）或`mda connections create <slug> --mcp <url>` 创建。您不提供客户端 ID 或密码。
* **不透明机密或通用 OAuth**：对于静态 API 密钥，或您自己注册的 BYOT OAuth 应用程序，创建不透明机密或通用 OAuth 连接，然后将服务器的 `connection` 选项设置为 `connections.get(...)`。

有关创建模式、所有者和运行时授权，请参阅[Manage connections](/langsmith/javascript/managed-agents-connections)。

对于工具网关服务器或工具包，设置 `auth` 而不是连接。参见[Use Tool Gateway tools](#use-tool-gateway-tools)。

## 使用工具网关工具

[Tool Gateway](/langsmith/tool-gateway) 为您的 LangSmith 工作区管理的工具和连接帐户提供服务。使用 `"auth": "langsmith"` 声明工具网关套件或服务器，代理使用运行代理的人员的凭据或代理拥有的计划中的代理的凭据调用其工具，无需创建连接。

> [!注意]
>
> 将工具网关与LangSmith托管代理一起使用需要Python和TypeScript包中的`managed-deepagents`版本0.10.5或更高版本。

例如，要为代理提供调用者可以使用的所有工具，请在 [search mode](/langsmith/tool-gateway-clients#use-search-mode-for-large-kits) 中声明 [me kit](/langsmith/tool-gateway-tool-kits#use-the-me-kit)：

```ts tools/mcp.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { defineMcp } from "managed-deepagents";

export const mcp = defineMcp({
  servers: {
    tool_gateway: {
      transport: "http",
      url: "https://api.smith.langchain.com/v1/managed-tools/kits/me/mcp?mode=search",
      auth: "langsmith",
    },
  },
});
```URL 必须位于您部署的 LangSmith API 源。有关已保存的套件、配置文件、版本要求和本地开发，请参阅[Connect Managed Agents to Tool Gateway](/langsmith/tool-gateway-clients#langsmith-managed-agents)。

## 配置 MCP 服务器

每个服务器都支持以下核心选项：

|选项 |描述 |
| - | - |
| `transport` |必需的。对流式 HTTP 使用 `http`，对旧版 SSE 使用 `sse`。 |
| `url` |必需的。远程 MCP 端点 URL。 |
| `headers` |发送到服务器的静态标头。 |
| `auth` |对于 [Tool Gateway](#use-tool-gateway-tools) 服务器或套件，设置为 `"langsmith"`。不能与`connection`组合使用。需要 `managed-deepagents` 0.10.5 或更高版本。 |
| `include_tools` / `includeTools` |要公开的原始 MCP 工具名称。 |
| `exclude_tools` / `excludeTools` |要隐藏的原始 MCP 工具名称。 |
| `default_tool_timeout` / `defaultToolTimeout` |每个工具调用的超时时间，对于 Python 以秒为单位，对于 TypeScript 以毫秒为单位。 |
| `automatic_sse_fallback` / `automaticSSEFallback` |对于 HTTP，允许客户端回退到 SSE。 |
| `reconnect` |对于 SSE，配置重新连接行为。 |

MCP 定义还接受以下选项：

|选项 |默认|描述 |
| - | - | - |
| `prefixToolNameWithServerName` | `true` |每个工具都带有前缀 `{server}_`。 |
| `throwOnLoadError` | `true` |加载失败而不是从部分工具集开始。 |

## 部署`mda dev`和`mda deploy`发现`tools/`下的MCP声明并将其包含在托管配置中。该声明未同步到 Context Hub。

## 何时使用 MCP 连接器

|概念|亲切 |它如何到达代理|
| - | - | - |
| **MCP 服务器** |托管配置|在MCP模块中在`tools/`下声明；没有导入到代理条目|
| **[Tool Gateway](/langsmith/tool-gateway)** |工作区工具 |使用 `auth: "langsmith"` 声明为 MCP 服务器 |
| **[MCP endpoint](/langsmith/javascript/managed-agents-mcp-endpoint)** |部署API |将代理作为工具公开给 MCP 客户端 |
| **[Authored tools](/langsmith/javascript/managed-agents-tools)** |申请代码 |导入并传入代理定义 |
| **[Channels](/langsmith/javascript/managed-agents-channels)** |托管配置|接收启动代理运行并传递响应的外部消息 |

欲了解更多信息，请参阅[Project structure](/langsmith/javascript/managed-agents-project-structure)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-mcp-connectors.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。