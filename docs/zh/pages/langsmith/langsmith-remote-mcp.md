<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: LangSmith Remote MCP | https://docs.langchain.com/langsmith/langsmith-remote-mcp -->

# LangSmith 远程 MCP

通过 OAuth 将 MCP 兼容客户端连接到 LangSmith，或使用 LangSmith API 密钥对编程客户端进行身份验证。

LangSmith 远程 MCP 是由 LangSmith 托管的 [Model Context Protocol](https://modelcontextprotocol.io/introduction) (MCP) 服务器。它公开了用于对话历史记录、提示、运行和跟踪、数据集、实验、计费和沙箱的工具，而无需单独部署。交互式 MCP 客户端通过 OAuth 连接，无需 API 密钥或标头配置；编程客户端可以通过 `X-Api-Key` 标头使用 LangSmith API 密钥进行身份验证。

## 端点

将您的 MCP 客户端指向 LangSmith 运行位置的远程 MCP 端点：LangSmith 云上每个区域一个 URL，或者您自己的主机上用于 BYOC 和自托管 LangSmith 的路径。

### LangSmith 云

<table>
  <thead>
    <tr>
      <th>LangSmith地区</th>

      <th>
        网址
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>GCP 美国</td>

      <td>
        `https://api.smith.langchain.com/mcp`
      </td>
    </tr>

    <tr>
      <td>GCP 欧盟</td>

      <td>
        `https://eu.api.smith.langchain.com/mcp`
      </td>
    </tr>

    <tr>
      <td>GCP 亚太地区</td>

      <td>
        `https://apac.api.smith.langchain.com/mcp`
      </td>
    </tr>

    <tr>
      <td>AWS 美国</td><td>
        `https://aws.api.smith.langchain.com/mcp`
      </td>
    </tr>

    <tr><td>Azure US</td>
    <td>`https://azure.api.smith.langchain.com/mcp`</td></tr>
  </tbody>
</table>

服务器通过同一主机上的 `/.well-known/oauth-authorization-server` 处的 [RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414) 发现其 OAuth 元数据的其余部分，因此兼容的 MCP 客户端只需要上面的 URL。

### 自带设备

`https://<data_plane_url>/api/mcp`，其中 `<data_plane_url>` 是[BYOC](/langsmith/byoc) 数据平面的 URL。

### 自托管

`https://<your-langsmith-host>/api/mcp`，其中 `<your-langsmith-host>` 是 LangSmith 实例的主机名。需要 LangSmith v0.16 或更高版本以及签名 JWKS。要打开它，请参阅[Enabling Remote MCP](#enabling-remote-mcp)。早期版本上的自托管部署应继续使用 [standalone LangSmith MCP Server](/langsmith/langsmith-mcp-server)。

## 身份验证

远程 MCP 支持两种身份验证方法。对交互式 MCP 客户端（Claude Code、Cursor 等）使用 **OAuth**，对无法完成基于浏览器登录的编程或无头客户端使用 **API 密钥**。

### OAuth

带有 [Dynamic Client Registration (RFC 7591)](https://datatracker.ietf.org/doc/html/rfc7591) 的 OAuth 2.1 是交互式客户端的默认设置。兼容的 MCP 客户端在首次使用时自动注册 — 无需配置客户端 ID，也无需管理 API 密钥。

注册后：1. 客户端在浏览器中打开授权 URL。
2. 您登录LangSmith（或使用现有会话）并同意。
3. 客户端收到访问令牌和刷新令牌。
4. 访问令牌过期后由客户端自动刷新。

该会话使用您的 LangSmith 用户和工作区权限。工具只能读取或更改您的帐户有权访问的数据。

### API 密钥

在每个请求的 `X-Api-Key` 标头中发送 [LangSmith API key](/langsmith/create-account-api-key)。这适合后端服务、脚本和 SDK，例如 [AI SDK](#ai-sdk)，其中交互式 OAuth 流程不实用。

请求被授权为拥有 API 密钥的用户，范围仅限于该密钥的工作区和权限 - 与该密钥在 LangSmith API 中其他位置的授权相同。接受 `workspace_id` 参数的工具可以针对特定的工作空间；否则使用密钥自己的工作空间。

> [!警告]
>
> 在 [BYOC](/langsmith/byoc) 上，必须将 API 密钥分配给您的 LangSmith 工作区。

> [!注意]
>
> `X-Api-Key` 标头特定于远程 MCP。 [standalone LangSmith MCP Server](/langsmith/langsmith-mcp-server) 使用不同的标头，`LANGSMITH-API-KEY`。

## 快速入门

### 克劳德和 ChatGPT如果 LangSmith 列表在您的 Claude 或 ChatGPT 目录中可用，请选择它并登录到 LangSmith。目录连接使用 `https://api.smith.langchain.com/mcp?toolset=core` 来表示 GCP US 中的 LangSmith Cloud 工作区。

#### 添加自定义连接

如果您没有看到该列表或者您的工作区位于其他区域，请添加自定义连接。将 [LangSmith Cloud endpoint](#langsmith-cloud) 用于您的工作区并附加 `?toolset=core`。如果没有该参数，端点将使用完整的工具集而不是[core toolset](#core-toolset)。

* **GCP 欧盟**：`https://eu.api.smith.langchain.com/mcp?toolset=core`
* **GCP 亚太地区**：`https://apac.api.smith.langchain.com/mcp?toolset=core`

使用 OAuth 登录LangSmith。不要在聊天中输入 LangSmith API 密钥。

**克劳德**1. 打开您的计划的连接器设置：
   * 对于个人计划，请转至 [**Connectors**](https://claude.ai/customize/connectors) 并选择 **添加** > **添加自定义连接器**。
   * 在团队或企业中，组织所​​有者在 [**Organization settings** > **Connectors**](https://claude.ai/admin-settings/connectors) 中添加连接器。在 Enterprise 上，有权管理组织库的成员也可以添加它。选择 **添加** 并选择自定义连接器选项。如果提示输入连接器类型，请选择 **Web**。
2. 输入端点并选择 **OAuth**。对于 OAuth 客户端，如果出现提示，请选择 **自动注册 (DCR)**。选择**添加**。
3. 在 [**Your connectors**](https://claude.ai/customize/connectors/yours) 中，为 LangSmith 连接器选择 **连接** 并登录。在团队和企业中，每个成员使用自己的 LangSmith 帐户完成此步骤。

有关计划限制和备用对话框标签，请参阅[Claude's custom connector guide](https://claude.com/docs/connectors/custom/add-unlisted)。

**聊天GPT**

创建自定义 MCP 连接需要 ChatGPT Web 上的商业、企业或教育计划。在 Business 中，只有工作区管理员和所有者才能创建一个。在 Enterprise 和 Edu 上，管理员还可以向成员授予此权限。这些要求适用于自定义安装，不适用于安装目录列表。1. 在[**Plugins**](https://chatgpt.com/plugins)中，选择加号按钮，然后选择**添加自定义 MCP 服务器**。
2. 输入名称和端点。选择带有动态客户端注册的 **OAuth**，然后查看并确认连接警告。
3. 选择 **创建为插件** 并在出现提示时登录 LangSmith。
4.安装插件。在新聊天中，输入 `@` 并选择它。

创建和测试自定义插件不会将其发布到工作区。请参阅 [OpenAI's custom MCP server guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) 了解工作区权限和备用设置步骤。

#### 检查连接

要求 Claude 或 ChatGPT 列出您的 LangSmith 工作区中的跟踪项目。如果项目丢失，请验证您是否登录到正确的 LangSmith 帐户并选择了正确的工作区。

### 克劳德·代码

将服务器添加到项目的 `.mcp.json` （或运行 `claude mcp add --transport http -s user langsmith https://api.smith.langchain.com/mcp` 以在用户范围内安装它）：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "mcpServers": {
    "langsmith": {
      "type": "http",
      "url": "https://api.smith.langchain.com/mcp"
    }
  }
}
```

然后运行 `/mcp` 并选择 **langsmith** 以完成 OAuth 流程。工具以 `mcp__langsmith__<tool_name>` 形式提供。

### Deep Agents 代码 (`dcode`)

将服务器添加到您的用户级 `~/.deepagents/.mcp.json` 文件中，以使其在每个 Deep Agents 代码项目中可用，或者将其添加到仅该项目的项目级 `.mcp.json` 文件中。有关发现位置和优先规则，请参阅[Deep Agents Code MCP tools docs](/oss/deepagents/code/mcp-tools)。

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "mcpServers": {
    "langsmith": {
      "url": "https://api.smith.langchain.com/mcp",
      "transport": "http",
      "auth": "oauth"
    }
  }
}
```然后通过以下两种方式之一完成 OAuth 登录流程：

* 在Deep Agents Code TUI 中，运行`/mcp`，选择**langsmith**，然后按照登录提示操作。
* 从你的 shell 中运行：

  ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
  dcode mcp login langsmith
  ```

启动 `dcode`，或重新启动活动会话，以加载 LangSmith MCP 工具。在交互式会话中，运行`/mcp`来检查服务器状态和加载的工具。

### 光标

添加到您的光标`mcp.json`：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "mcpServers": {
    "LangSmith": {
      "url": "https://api.smith.langchain.com/mcp"
    }
  }
}
```

首次使用时，光标将提示您完成 OAuth 流程。

### LangSmith CLI

[LangSmith CLI](/langsmith/langsmith-cli) 针对同一个 OAuth 服务器进行身份验证，因此 `langsmith auth login` 通过 OAuth 设备流让您登录，无需 API 密钥：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# LangSmith Cloud
langsmith auth login

# Self-hosted (point at your instance's /api base)
langsmith auth login --api-url https://<your-langsmith-host>/api
```

CLI 打印激活 URL；打开它，批准，CLI 完成登录并将每个配置文件的令牌存储在 `~/.langsmith/config.json` 中。然后，它针对与远程 MCP 服务器相同的项目、跟踪、运行、数据集、实验和线程进行工作。

### 人工智能 SDK

对于从 [AI SDK](https://ai-sdk.dev/) 进行编程使用，请通过 `X-Api-Key` 标头和内置 `http`（可流式 HTTP）传输使用 API 密钥进行身份验证：

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createMCPClient } from "@ai-sdk/mcp";

const client = await createMCPClient({
  transport: {
    type: "http",
    url: "https://api.smith.langchain.com/mcp",
    headers: { "X-Api-Key": process.env.LANGSMITH_API_KEY! },
  },
});

const tools = await client.tools();
```

通过`tools`直接到达`streamText`或`generateText`。远程 MCP 是无状态的，并通过标准可流式 HTTP 传输以 JSON 进行响应，因此内置传输按原样工作 — 您不需要自定义传输。### 其他客户

任何支持 [Streamable HTTP transport](https://modelcontextprotocol.io/specification/2025-03-26/basic/transports#streamable-http) 的 MCP 客户端都可以仅使用上面的 URL 进行连接 - 使用具有动态客户端注册的 OAuth 2.1，或 `X-Api-Key` 标头中的 LangSmith API 密钥。

> [!注意]
>
> 如果在 OpenAI Codex CLI 中远程 MCP 登录失败，请使用 Codex 中的 [LangSmith CLI](/langsmith/langsmith-cli)。 LangSmith CLI 支持 OAuth 登录，并提供对项目、跟踪、运行、数据集、实验和线程的访问。

## 可用工具

工具可用性取决于您的端点、工具集和安装的版本。检查服务器的 `tools/list` 响应以获取可用的工具、参数和注释。 [standalone LangSmith MCP Server](/langsmith/langsmith-mcp-server) 有一个单独的工具目录。

### 核心工具集

将 `?toolset=core` 附加到 LangSmith Cloud MCP 端点以限制与以下工具的连接。核心工具集不包括沙箱、计费和通用 API 工具。它可以创建无代码代理，但无法编辑或删除现有数据。|使用案例 |工具|
| - | - |
|查找工作区并跟踪项目 | `list_workspaces`、`list_projects` |
|检查跟踪、运行和线程 | `query_traces`、`query_runs`、`query_run_stats`、`query_threads`、`get_thread_history`、`get_trace_messages` |
|检查数据集和评估 | `list_datasets`、`read_dataset`、`list_examples`、`read_example`、`list_experiments`、`list_evaluators` |
|检查提示和提交 | `list_prompts`、`get_prompt_by_name`、`get_prompt_commit` |
|检查问题 | `list_issues`、`get_issue` |
|阅读LangSmith技能 | `list_skills`、`get_skill` |
|检查代理商和可用型号 | `list_agents`、`get_agent_runtime`、`list_agent_models` |
|创建无代码代理 | `create_no_code_agent` |

### 管理沙箱

沙箱工具管理 [sandboxes](/langsmith/sandboxes)、[snapshots](/langsmith/sandbox-snapshots)、[service URLs](/langsmith/sandbox-service-urls) 和命令。

> [!注意]
>
> 工具的可用性取决于您的部署和版本。仅当您的服务器的 MCP `tools/list` 响应通告以下特定于操作的名称时，此部分才适用。自托管 LangSmith v0.16 或更高版本中的远程 MCP 可用性并不意味着这些沙箱工具的可用性。如果您的服务器公布旧名称，请使用其公布的架构，直到升级到公开新名称的版本为止。每个特定于操作的工具都没有 `action` 参数。要迁移公布这些工具的服务器上的现有调用，请使用以下映射。删除 `action` 并保留其他参数，除了下面描述的命令拆分之外。

|上一个工具 |之前的操作或使用 |工具|
| - | - | - |
| `sandbox_control` | `get` | `get_sandbox` |
| `sandbox_control` | `status` | `get_sandbox_status` |
| `sandbox_control` | `create` | `create_sandbox` |
| `sandbox_control` | `update` | `update_sandbox` |
| `sandbox_control` | `start` | `start_sandbox` |
| `sandbox_control` | `stop` | `stop_sandbox` |
| `sandbox_control` | `delete` | `delete_sandbox` |
| `sandbox_snapshot_control` | `get` | `get_sandbox_snapshot` |
| `sandbox_snapshot_control` | `create` | `create_sandbox_snapshot` |
| `sandbox_snapshot_control` | `capture` | `capture_sandbox_snapshot` |
| `sandbox_snapshot_control` | `delete` | `delete_sandbox_snapshot` |
| `sandbox_service_url` | `list` | `list_sandbox_service_urls` |
| `sandbox_service_url` | `create` | `create_sandbox_service_url` |
| `sandbox_service_url` | `delete` | `delete_sandbox_service_url` |
| `sandbox_exec_stream` |开始执行 | `start_sandbox_command` |
| `sandbox_exec_stream` |民意调查输出 | `get_sandbox_command_output` |

#### 启动命令并读取输出

命令执行和输出轮询使用单独的工具。轮询无法启动新命令或发送输入，但可以唤醒已停止的沙箱。提供的偏移量还确认输出，释放消耗的输出缓冲区并可能解除现有命令的阻塞。因此轮询被注释为写操作。* **开始执行**：用`sandbox_id`和`command`调用`start_sandbox_command`。它的`command_id`是可选的并且支持幂等性。仅将 `shell`、`run_config`、`stdin` 和 `timeout_seconds` 传递给此工具。
* **读取输出**：使用 `sandbox_id` 和所需的 `command_id` 调用 `get_sandbox_command_output`。仅将 `stdout_offset` 和 `stderr_offset` 传递给此工具。这些可选的非负字节偏移量默认为零。使用上一个响应的偏移量。较大的偏移量可以丢弃未读的输出。

这两个工具都接受 `wait_seconds`、`max_output_bytes` 和可选的 `workspace_id` 上下文。迁移命令调用时保留这些参数。

## 控制您分享的内容

当您的 MCP 客户端调用工具时，它将工具参数发送到 LangSmith。 LangSmith 将结果返回给该客户端。结果可以包括工作区数据，例如跟踪输入和输出、对话消息、数据集示例或提示内容。使用您有权与客户共享的工作空间和记录。请勿在工具输入中包含凭据、机密或敏感个人数据。要停止将来从客户端调用工具，请断开或删除该客户端中的连接器。这不会删除客户端已收到的数据。使用客户端的数据控件来管理其副本。对于LangSmith中存储的数据，请参阅[data retention and deletion](/langsmith/data-purging-compliance)。

## 重新验证

如果客户端丢失会话（例如，撤销 LangSmith 帐户的访问权限后，或者刷新令牌无效），请触发客户端的重新身份验证：

* **克劳德代码：**运行`/mcp`，选择**langsmith**，选择重新验证。
* **光标：** 在 MCP 设置中禁用并重新启用服务器。
* **其他客户端：** 请查阅客户端的 MCP 设置 UI。

## 自托管LangSmith

v0.16 或更高版本上的[Self-hosted LangSmith](/langsmith/self-hosted) 部署在`https://<your-langsmith-host>/api/mcp` 公开远程 MCP。启用后，身份验证将像在LangSmith 云上一样工作。可用工具取决于安装的版本；检查服务器的 MCP `tools/list` 响应。

### 启用远程 MCP

设置 `config.hostname` 时，远程 MCP 及其 OAuth 授权服务器会自动连接，但它们保持**惰性 (404)** 直到您提供签名 JWKS。按照[Configure a signing JWKS](/langsmith/kubernetes#configure-a-signing-jwks)，然后在你的LangSmith`values.yaml`中设置安装主机名：

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
config:
  hostname: "your-langsmith-host"
```升级后，OAuth 发现端点和`/api/mcp` 上线。验证：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl https://<your-langsmith-host>/api/.well-known/oauth-protected-resource/mcp
```

对于早期版本的部署，请在您自己的环境中运行 [standalone LangSmith MCP Server](/langsmith/langsmith-mcp-server) 并将其 `LANGSMITH_ENDPOINT` 指向您的自托管实例。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/langsmith-remote-mcp.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。