<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Managed Agents CLI reference | https://docs.langchain.com/langsmith/javascript/managed-agents-cli -->

# 托管代理 CLI 参考

mda 命令、项目文件和部署行为的参考。

`mda` CLI 以代码优先方式编译和部署 [LangSmith Managed Agents](/langsmith/javascript/managed-agents-overview)。

它包含在 `managed-deepagents` npm 包中。

> [!注意]
>
> LangSmith 托管代理位于 [LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/javascript/managed-agents-deploy#select-a-self-hosted-instance) 上的 [beta](/langsmith/release-stages)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

要了解最快的端到端路径，请参阅[quickstart](/langsmith/javascript/managed-agents-quickstart)。有关工作流程指南，请参阅 [Identity](/langsmith/javascript/managed-agents-identity)、[Memory](/langsmith/javascript/managed-agents-memory)、[Evals](/langsmith/javascript/managed-agents-evals)、[Custom tools](/langsmith/javascript/managed-agents-tools)、[Connections](/langsmith/javascript/managed-agents-connections)、[Custom middleware](/langsmith/javascript/managed-agents-middleware)、[Sandboxes](/langsmith/javascript/managed-agents-sandboxes)、[Channels](/langsmith/javascript/managed-agents-channels)、[Schedules](/langsmith/javascript/managed-agents-schedules) 和[Deploy an agent](/langsmith/javascript/managed-agents-deploy)。

## 安装

`mda init` 将 `managed-deepagents` 声明为项目依赖项，因此从项目中运行 `mda` 二进制文件。

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx managed-deepagents init my-agent
cd my-agent
npm install
npx mda --version
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm dlx managed-deepagents init my-agent
cd my-agent
pnpm install
pnpm exec mda --version
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx managed-deepagents init my-agent
cd my-agent
bun install
bunx mda --version
```

该软件包提供代理、身份、计划和沙箱创作 API。

## 身份验证

`mda deploy` 使用 `LANGSMITH_API_KEY` 进行身份验证。它按以下顺序查找密钥：

1. Shell环境
2. 项目`.env`
3. 缓存浏览器登录

如果未设置，交互式终端会提示您粘贴 CLI 保存到 `.env` 的密钥，或者按 Enter 并通过浏览器登录。> [!注意]
>
> 在 `mda` 0.11.3 或更高版本中，缓存的浏览器登录（步骤 3）是您的 [⟦T56⟧](/langsmith/langsmith-cli) 登录（如果您有），否则是 CLI 自己的登录。通过浏览器登录不再创建个人访问令牌。

对于 CLI 用于身份验证和路由的设置，Shell 变量优于 `.env`，包括 `LANGSMITH_ENDPOINT` 和 `LANGSMITH_WORKSPACE_ID`。部署机密是例外：CLI 仅从 `.env` 上传它们。如果 shell 和 `.env` 之间的身份验证或路由设置不同，CLI 将使用 shell 值并打印警告。

```text .env theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
LANGSMITH_API_KEY=<LANGSMITH_API_KEY>
OPENAI_API_KEY=<OPENAI_API_KEY>
```

要使用组织范围的密钥进行部署，请设置 `LANGSMITH_WORKSPACE_ID` 或将 `--workspace-id` 传递给 `mda deploy`。

LangSmith API 密钥对部署进行身份验证。代理的模型提供者在运行时也需要凭据。对于直接调用其提供者的模型，将密钥放入`.env`。例如，`openai:gpt-6.1-sol`需要`.env`中的`OPENAI_API_KEY`。使用您自己的提供商密钥的 [Gateway model](/langsmith/javascript/managed-agents-agent-definition#use-llm-gateway) 需要 [provider secret](/langsmith/llm-gateway-provider-authentication#add-a-provider-key) 来代替。`mda deploy` 转发非保留的 `.env` 条目，例如 `OPENAI_API_KEY`、MCP 令牌和自定义工具凭证，作为托管部署机密。保留的平台变量（包括 `LANGSMITH_API_KEY`、`LANGGRAPH_HOST_API_KEY`、`LANGCHAIN_API_KEY` 和 `LANGSMITH_WORKSPACE_ID`）用于 CLI 身份验证和部署路由，但不会作为用户管理的部署机密上传。

## 命令概述

|命令|使用|
| - | - |
| `mda --help` |显示 CLI 帮助。 |
| `mda --version` |显示已安装的 CLI 版本。 |
| `mda init <name>` |搭建 TypeScript Managed Agents 项目的支架。 |
| `mda build [path]` |将项目编译为托管 LangGraph 应用程序，无需部署。 |
| `mda evals …` |初始化 Harbor 工作区并继续在编码代理中进行评估创作。 |
| `mda dev [path]` |编译一个项目并在本地LangGraph开发服务器上运行。 |
| `mda chat [path]` |通过本地开发服务器从终端与代理聊天。 |
| `mda connections …` |管理工具和 MCP 连接器的身份验证。 |
| `mda deploy [path]` |编译、同步 Context Hub 上下文、上传并部署到 LangSmith。 |
| `mda pull [path]` |将说明和技能从 Context Hub 提取到本地项目中。 |
| `mda channels init slack` |将 Slack 通道声明添加到当前项目。 |
| `mda channels setup [channel]` |为已部署的代理设置项目通道，而无需部署。 || `mda logs [path]` |已部署代理的尾部代理服务器日志。 |
| `mda delete [path]` / `mda destroy [path]` |删除已部署的代理及其创建的 LangSmith 资源。 |

## 初始化项目

使用`mda init`创建一个新的项目目录：

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx managed-deepagents init my-agent
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm dlx managed-deepagents init my-agent
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx managed-deepagents init my-agent
```

|参数或标志 |使用|
| - | - |
| `name` |所需的项目目录名称。如果目标已存在，则该命令失败。 |
| `--instructions TEXT` |系统提示写入`instructions.md`。 |
| `--instructions-file PATH` |从文件中读取 `instructions.md` 的系统提示，或者当设置为 `-` 时从标准输入中读取。 |
| `--memory agent\|none` |可以选择编写根内存声明。如果省略，则不会创建内存文件并且持久内存将关闭。 |
| `--model SPEC` |对代理运行的模型进行建模，如`provider:model`。对于[LLM Gateway](/langsmith/javascript/managed-agents-agent-definition#use-llm-gateway)，传递`langsmith:provider/model` ID。 |
| `--no-sandbox` |省略托管沙箱声明。 |
| `--channel slack` |使用 Slack 通道声明初始化代理。可重复； `--channels` 是别名。 |
| `--from AGENT_ID` |将保存的舰队代理导出到新项目中。无法与脚手架自定义标志结合使用。 |
| `--workspace-id ID` | `--from` 的源工作区。覆盖`LANGSMITH_WORKSPACE_ID`。需要`--from`。 |
| `--env-file PATH` | `--from` 的环境文件。默认为当前目录中的`.env`。 |> [!注意]
>
> 队列导出需要 LangSmith Managed Agents CLI v0.10.5 或更高版本。对于自托管 LangSmith，请使用 v0.10.7 或更高版本。

有关 Studio 工作流程、身份验证和导出限制，请参阅 [Export a Studio agent](/langsmith/javascript/managed-agents-export-from-fleet)。 CLI 会写入 `FLEET_EXPORT.md`，其中包含警告和部署前需要完成的手动步骤。

要将 Slack 包含在新项目中：

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx managed-deepagents init my-agent --channel slack
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm dlx managed-deepagents init my-agent --channel slack
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx managed-deepagents init my-agent --channel slack
```

脚手架语言来自您运行的包，而不是来自当前目录：npm 包始终编写 TypeScript 项目。从 npm 安装的 CLI 拒绝 Python 项目。

脚手架创建：|文件|描述 |
| - | - |
| `agent.ts` |命名为`agent`从`defineDeepAgent(...)`导出。 |
| `instructions.md` |托管系统提示。 |
| `identity.ts` | [Identity](/langsmith/javascript/managed-agents-identity) 声明，要求调用者提供 LangSmith API 密钥。 |
| `sandbox/index.ts` |管理[sandbox](/langsmith/javascript/managed-agents-sandboxes)声明。将其保留为 `--no-sandbox`。 |
| `package.json` |最小的特定于语言的清单。 |
| `README.md` |本地项目说明。 |
| `AGENTS.md` |在项目中工作的编码代理的说明：项目的命令，除非用户要求，否则不要运行`mda deploy`。构建和部署将其保留。 |
| `.env` |部署身份验证和运行时机密。不要泄露真正的秘密。 |
| `.gitignore` |忽略 `.env`、`.env.*`、`.mda/` 和依赖项缓存。 |

评估任务是选择性加入的，不是由 `mda init` 创建的。从项目根运行`mda evals init -i`以初始化Harbor工作区，并继续使用`langchain-eval-engineering`技能在编码代理中。

## 初始化 Slack 通道

从现有托管代理项目的根运行以下命令：

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx mda channels init slack
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm exec mda channels init slack
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx mda channels init slack
```

该命令在 `channels/` 目录中创建 Slack 通道声明。接下来的`mda deploy` 设置代理需要出现在 Slack 中的资源。有关完整的工作流程，请参阅[Connect a Managed Agent to Slack](/langsmith/javascript/managed-agents-channels-slack)。

## 构建项目使用 `mda build` 将项目编译为托管 LangGraph 应用程序，而无需部署它：

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx mda build
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm exec mda build
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx mda build
```

|参数或标志 |使用|
| - | - |
| `path` |项目目录。默认为当前目录。 |
| `--out OUT` |已编译应用程序的输出目录。默认为`<path>/.mda/build`。该目录在构建之前被清空，因此它必须丢失、为空或者是先前构建写入的目录。 |

## 评估项目

使用`mda evals init`初始化Harbor工作区。使用交互式切换，通过编码代理和 `langchain-eval-engineering` 技能来开发完整的任务。

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx mda evals init -i
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm exec mda evals init -i
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx mda evals init -i
```

|命令或标志 |使用|
| - | - |
| `mda evals init` |缺失时创建`evals/harbor-job.json`，并在`.mda/evals/`下生成Harbor适配器和运行时设置。从项目根运行此命令。 |
| `-i`、`--interactive` |使用 eval-engineering 提示启动检测到的编码代理，或复制另一个代理的提示。 |

切换要求编码代理安装`eval-engineering`技能，将其指向`langchain-eval-engineering`，然后检查托管代理并在`evals/<task>/`下编写完整的Harbor任务。它还包括加载LangSmith托管代理作业插件和LangSmith​​插件的固定Harbor命令。`mda evals compile`是Harbor作业插件使用的内部命令。该插件在 Harbor 作业启动时运行它，因此您无需单独编译 eval 工件。

有关工作流程指南，请参阅[Evals](/langsmith/javascript/managed-agents-evals)。

## 本地开发

使用`mda dev`编译项目并运行本地LangGraph开发服务器：

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx mda dev
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm exec mda dev
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx mda dev
```

|参数或标志 |使用|
| - | - |
| `path` |项目目录。默认为当前目录。 |
| `--port PORT` |将端口转发到 LangGraph 开发服务器。 |
| `--hostname HOSTNAME` |将主机转发到LangGraph开发服务器。 |
| `--no-browser` |防止开发服务器启动时在浏览器中打开 Studio。 |
| `--no-reload` |禁用开发服务器的热重载。 |
| `--no-schedules` |不要在本地服务器上创建项目的计划。 |

`mda dev` 编译成 `.mda/dev`，它自己的构建目录与 `mda build` 输出分开，然后从该目录启动特定于语言的 LangGraph 开发服务器：

|项目语言|开发服务器命令 |
| - | - |
|打字稿 | `npx --yes @langchain/langgraph-cli dev` |

配置沙箱后，`mda dev` 会尝试配置的提供程序。如果提供程序凭据不可用或提供程序创建失败，它将回退到本地临时目录沙箱并打印所选路径。当项目使用沙箱、用户内存或连接时，`mda dev`需要LangSmith凭证。设置后，它会使用您的 LangSmith API 密钥。否则，在交互式终端中，它会重复使用之前的登录或提示您通过浏览器登录。参见[Authentication](#authentication)。

对于本地开发，`mda dev`将项目`.env`文件暂存在`.mda/dev/.env`中，以便LangGraph可以加载模型提供程序密钥和其他运行时凭据。

## 从终端聊天

使用`mda chat`从终端与客服人员交谈。它重用已运行的本地开发服务器，或为会话启动一个服务器：

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx mda chat
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm exec mda chat
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx mda chat
```

|参数或标志 |使用|
| - | - |
| `path` |项目目录。默认为当前目录。 |
| `--url URL` |要使用的代理服务器 URL，而不是本地 URL。必须是本地开发服务器或到其中之一的隧道，因为 `mda chat` 不发送凭据。 |
| `--assistant ID` |助理 ID。默认为上演的`mda dev`，然后是特工`name`。 |
| `-t`、`--thread ID` |继续现有线程。 |
| `--env-file PATH` |当`mda chat`启动开发服务器时，从此文件而不是项目`.env`读取环境变量。需要 `mda` 0.10.0 或更高版本。 |

## 管理连接连接将托管代理链接到外部服务。该凭证位于 LangSmith 工作区中，因此无需重新部署即可轮换，并且用户拥有的连接可以解析呼叫代理的人员的凭证。工具和 MCP 连接器在运行时使用 `connections.get(...)` 解析连接。

以三种模式之一创建连接：不透明机密（固定 API 密钥）、常规 OAuth（来自目录或自定义端点的 BYOT 应用程序）或 MCP OAuth（从 MCP 服务器 URL 发现并注册）。使用 `mda connections` 管理当前工作区中的这些凭据。

|命令|使用|
| - | - |
| `mda connections catalog` |列出具有预配置 OAuth 设置的服务。 |
| `mda connections create <slug>` |创建不透明机密、常规 OAuth 或 MCP OAuth 连接。 |
| `mda connections list` |列出工作区的连接元数据。 |
| `mda connections get <slug>` |显示一个连接的元数据。 |
| `mda connections delete <slug>` |删除连接及其存储的材料。 |

`mda connections create` 的第一个参数是一个 slug，它是您的连接名称，名称代码传递给 `connections.get(...)`。提供商名称转到`--oauth`。OAuth 目录使您无需查找提供商的 OAuth 设置。当您将列出的服务传递给 `--oauth` 时，CLI 会提供其授权 URL、令牌 URL、令牌端点身份验证方法、授权参数和默认范围，因此您只需提供客户端 ID 和客户端密钥。该目录不限制您可以使用哪些提供程序：对于其他任何内容，请传递 `--authorize-url` 和 `--token-url`。目录名称包括 `github`、`google`、`linear`、`slack`、`atlassian` 和 `notion-api`：

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx mda connections catalog
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm exec mda connections catalog
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx mda connections catalog
```

为自定义 Tavily 工具创建代理拥有的 API 密钥：

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx mda connections create organization-tavily --secret-from-env TAVILY_API_KEY
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm exec mda connections create organization-tavily --secret-from-env TAVILY_API_KEY
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx mda connections create organization-tavily --secret-from-env TAVILY_API_KEY
```

以下标志控制连接创建：|旗帜|使用|
| - | - |
| `--project PATH` |设置项目目录。默认为当前目录。 |
| `--workspace-id WORKSPACE_ID` |覆盖`LANGSMITH_WORKSPACE_ID`。 |
| `--agent-server-id AGENT_SERVER_ID` |在没有本地项目的情况下，为代理拥有的机密或 OAuth 授权设置代理服务器 ID。 |
| `--secret-from-env VAR` |从 shell 或项目 `.env` 读取固定值或 OAuth 客户端密钥。 |
| `--secret-from-file PATH` |从文件中读取固定值或 OAuth 客户端密钥。 |
| `--oauth SERVICE` |使用`mda connections catalog`中服务的预配置设置。 |
| `--grant-type GRANT` |将 OAuth 授权设置为 `authorization_code` 或 `client_credentials`。默认为`authorization_code`。 |
| `--client-id CLIENT_ID` |设置 OAuth 客户端 ID。 |
| `--auth-method METHOD` |将令牌端点方法设置为`client_secret_basic`、`client_secret_post`或`none`。 |
| `--scope SCOPE` |替换提供者的默认范围。对每个范围重复此操作。 |
| `--allowed-scope SCOPE` |设置授权流可以请求的最大范围。对每个范围重复此操作。 |
| `--authorization-param KEY=VALUE` |添加OAuth授权查询参数。对每个参数重复此操作。 |
| `--token-param KEY=VALUE` |将参数添加到 OAuth 令牌请求。对每个参数重复此操作。 |
| `--authorize-url URL` |设置自定义 OAuth 授权端点。需要`--token-url`。 |
| `--token-url URL` |设置自定义 OAuth 令牌端点。需要 `--authorize-url` 才能获得 `authorization_code` 补助金。 || `--mcp URL` |通过从 MCP 服务器 URL 发现 OAuth 来创建 MCP OAuth 连接。 |
| `--authorize` |登录到已部署代理使用的帐户，存储代理拥有的 OAuth 授权。需要 OAuth 标志和项目目录或 `--agent-server-id`。 |

`--deployment-id` 仍然是 `--agent-server-id` 的隐藏兼容性别名。较旧的 CLI 版本可能需要旧拼写。检查 `mda connections create --help` 支持的标志。

由于没有值标志且没有 `--oauth` 端点，当该 slug 与项目中的一个用户拥有的 MCP 连接完全匹配时，`mda connections create <slug>` 会推断 MCP OAuth。

将 `--json` 与 `catalog`、`list` 或 `get` 一起使用以获得机器可读的输出。将 `--yes` 与 `delete` 一起使用可跳过确认提示。

有关凭证所有者、创建模式、调用者身份和运行时示例，请参阅 [Manage connections](/langsmith/javascript/managed-agents-connections)。

## 部署项目

使用`mda deploy`编译并部署项目到LangSmith：

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx mda deploy
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm exec mda deploy
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx mda deploy
```|参数或标志 |使用|
| - | - |
| `path` |项目目录。默认为当前目录。 |
| `--name NAME` |代理服务器名称。默认为 `defineDeepAgent` 的代理`name`。 |
| `--agent-server-type serverless\|dedicated` |创建代理服务器时的代理服务器类型。默认为`serverless`。 |
| `--workspace-id WORKSPACE_ID` |要部署到的工作区 ID。覆盖`LANGSMITH_WORKSPACE_ID`。 |
| `--context-strategy overwrite\|keep-hub` |解决自上次同步以来 Hub 中的 `instructions.md` 或 `skills/` 发生更改时的 Context Hub 冲突。在非交互式 shell 中需要。参见[Context Hub](/langsmith/javascript/managed-agents-context-hub#source-of-truth)。 |
| `--push-to IMAGE_REPOSITORY` |构建代理映像并将其推送到此映像存储库。在 [BYOC](/langsmith/javascript/managed-agents-deploy#select-a-byoc-data-plane) 和 [self-hosted](/langsmith/javascript/managed-agents-deploy#select-a-self-hosted-instance) LangSmith 上使用，它们从您管理的注册表中的映像进行部署。创建专用代理服务器。 |
| `--no-wait` |触发远程构建并退出，无需轮询部署完成情况。 |

Python 和 JavaScript 包使用相同的 `mda` CLI。它接受 `--deployment-type` 作为 `--agent-server-type` 的隐藏兼容性别名。旧版本可能需要旧拼写。检查 `mda deploy --help` 您安装的版本支持的标志。

部署运行以下步骤：1. 验证项目目录并加载代理条目文件。
2. 解析LangSmith API 密钥和可选工作区 ID。
3. 收集非保留的 `.env` 值作为托管部署机密。
4. 验证模型提供程序 API 密钥是否可用：对于直接提供程序模型，来自 `.env`，或者对于使用您自己的提供程序密钥的网关模型，作为工作区 [provider secret](/langsmith/llm-gateway-provider-authentication#add-a-provider-key)。
5. 将部署拥有的上下文同步到 Context Hub。
6. 将项目编译为`.mda/build`并提取可选的`schedules/`和`channels/`声明。
7. 按名称创建或查找 LangSmith 托管部署。
8. 归档构建、上传并触发远程构建。
9. 轮询修订版本，直到达到 `DEPLOYED`，除非设置了 `--no-wait`。
10. 协调计划的托管 LangSmith cron 作业，除非设置了 `--no-wait`。
11. 配置已声明的 Slack 通道。如果需要 Slack 授权或工作区批准，请显示操作并在完成后继续。

具有 Slack 通道的项目无法使用 `--no-wait`，因为 Slack 配置需要部署的代理服务器 URL。有关完整的工作流程，请参阅[Connect a Managed Agent to Slack](/langsmith/javascript/managed-agents-channels-slack)。

成功后，CLI 将打印 LangSmith 部署仪表板 URL。有关秘密路由和部署技巧，请参阅[Deploy an agent](/langsmith/javascript/managed-agents-deploy)。## 从LangSmith提取上下文

使用 `mda pull` 将 `instructions.md` 和 `skills/` 从已部署代理的 [Context Hub](/langsmith/javascript/managed-agents-context-hub) 条目复制到本地项目中。当有人在 LangSmith 中编辑代理的指令或技能并且您希望在本地项目中进行这些更改后使用它。

> [!注意]
>
> `mda pull` 需要 `mda` 0.10.2 或更高版本。

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx mda pull --dry-run
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm exec mda pull --dry-run
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx mda pull --dry-run
```

`mda pull` 列出它添加、覆盖或删除的每个文件，然后在更改文件之前进行询问。它不会更改代理代码或内存，并且不会进行远程写入。

|参数或标志 |使用|
| - | - |
| `path` |项目目录。默认为当前目录。 |
| `-n`、`--name NAME` |部署名称。默认为代理`name`。 |
| `--dry-run` |显示更改而不更改文件。 |
| `-y`、`--yes` |无需询问即可应用更改。无需终端即可需要。 |
| `--workspace-id ID` |从中读取的工作区。覆盖`LANGSMITH_WORKSPACE_ID`。 |
| `--agent-environment ENV` |从中读取的代理环境。默认为`.env`中的`LANGSMITH_AGENT_ENVIRONMENT`。 |
| `--env-file PATH` |从此文件而不是项目 `.env` 读取凭据。 |

## 设置通道而不部署

使用 `mda channels setup` 将通道添加到已部署的代理。它运行与`mda deploy`相同的通道设置，无需部署。要检查通道状态而不更改任何内容，请添加 `--json`。如果未设置通道，该命令将以非零代码退出，因此您可以将其用作 CI 中的检查。

> [!注意]
>
> `mda channels setup` 需要 `mda` 0.10.1 或更高版本，并且处于实验阶段。

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx mda channels setup
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm exec mda channels setup
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx mda channels setup
```

在终端中，该命令询问要设置哪些通道。没有终端，或者有`--json`，它只报告每个通道的状态。除非每个通道都已设置，否则它会以非零值退出。

|参数或标志 |使用|
| - | - |
| `channel` |要设置的通道，如`slack`。默认为项目中的每个通道。 |
| `-n`、`--name NAME` |部署名称。默认为代理`name`。 |
| `--json` |将每个通道的状态打印为 JSON。不设置任何东西。 |
| `--workspace-id ID` |部署的工作区。覆盖`LANGSMITH_WORKSPACE_ID`。 |
| `--agent-environment ENV` |目标代理环境。默认为`.env`中的`LANGSMITH_AGENT_ENVIRONMENT`。 |
| `--env-file PATH` |从此文件而不是项目`.env`读取环境变量。 |

`mda deploy` 还在上传新版本之前设置现有部署的通道。无法设置的通道会在上传之前停止部署。

## 读取部署日志

使用 `mda logs` 跟踪已部署代理的代理服务器日志：```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx mda logs
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm exec mda logs
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx mda logs
```

|参数或标志 |使用|
| - | - |
| `path` |项目目录。默认为当前目录。 |
| `--name NAME` |代理服务器名称。默认为项目中的代理`name`。 |
| `--lines LINES` |要获取的最近日志行数。默认为`1000`。 |
| `--level LEVEL` |仅显示等于或高于给定严重性的条目：`debug`、`info`、`warning`、`error` 或 `critical`。 |
| `--follow` |继续传输新日志。这是交互式终端中的默认设置。 |
| `--no-follow` |打印最近的日志并退出。这是通过管道输出时的默认设置。 |
| `--workspace-id WORKSPACE_ID` |要读取的工作区 ID。覆盖`LANGSMITH_WORKSPACE_ID`。 |

## 删除部署

使用 `mda delete` 删除已部署的托管代理及其创建的 LangSmith 资源。 `mda destroy` 是别名。

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx mda delete
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm exec mda delete
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx mda delete
```

|参数或标志 |使用|
| - | - |
| `path` |项目目录。默认为当前目录。 |
| `--name NAME` |代理服务器名称。默认为 `defineDeepAgent` 的代理`name`。 |
| `--workspace-id WORKSPACE_ID` |部署所在的工作区 ID。覆盖 `LANGSMITH_WORKSPACE_ID`。 |
| `--yes` |删除时无需询问确认。 |

## 故障排除|症状|原因及解决办法 |
| - | - |
| `project root ... is not a directory` |将目录路径传递给`mda dev`或`mda deploy`。 |
| `no agent entry file found` |在项目根目录添加`agent.ts`或`agent.tsx`。 |
| `No LangSmith API key found` |设置`LANGSMITH_API_KEY`或将其添加到项目`.env`。 |
|部署失败并显示 401 或 403 |确认 API 密钥属于具有部署访问权限的工作区。参见[Pricing plans](/langsmith/pricing-plans)。 |
|部署报告缺少模型提供程序 API 密钥 |对于直接提供者模型，请将密钥（例如 `OPENAI_API_KEY`）添加到 `.env`。对于使用您自己的提供商密钥的网关模型，请添加 [provider secret](/langsmith/llm-gateway-provider-authentication#add-a-provider-key)。仅在 shell 中导出的密钥不会被上传。 |
|部署报告 Context Hub 冲突 |自上次同步以来，Context Hub 中的 `instructions.md` 或 `skills/` 发生了更改，或者存储库在同步期间发生了更改。在交互式终端中，回答覆盖提示。在非交互式 shell 中，使用 `--context-strategy overwrite` 或 `--context-strategy keep-hub` 重新运行。参见[Context Hub](/langsmith/javascript/managed-agents-context-hub#source-of-truth)。 |
|构建超过 200 MB |在部署之前从项目中删除生成的工件或大文件。 |
|部署达到`BUILD_FAILED`或`DEPLOY_FAILED` |打开 LangSmith 中打印的部署 URL 并检查修订日志。 |

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-cli.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。