<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Call Fleet agents over MCP and A2A | https://docs.langchain.com/langsmith/fleet/mcp-a2a-endpoints -->

# 通过 MCP 和 A2A 呼叫车队代理

通过其 MCP 和 A2A 端点将 MCP 客户端（例如 Claude Code 和 Cursor）或 A2A 客户端和其他代理连接到队列代理。

每个队列代理服务其自己的 [Model Context Protocol](https://modelcontextprotocol.io/introduction) (MCP) 端点和 [Agent2Agent](https://a2a-protocol.org/latest/) (A2A) 端点。 MCP 客户端（例如 Claude Code 和 Cursor）以及 A2A 客户端（例如其他代理）可以向代理分配任务、继续对话并回答其批准和登录提示，而无需直接调用[Fleet API](/langsmith/fleet/code)。

通过这些端点，其他客户端可以呼叫您的代理。 [Remote MCP servers](/langsmith/fleet/remote-mcp-servers) 指向另一个方向：他们将工具从 MCP 服务器添加到您的代理。代理可以同时使用两者。

## 开始之前

两个端点以相同的方式进行身份验证：* **代理 ID**：打开代理，展开侧边栏中的**高级设置**，然后在**开发人员**下单击**查看代码片段**。欲了解更多信息，请参阅[Get the agent ID and URL](/langsmith/fleet/code#1-get-the-agent-id-and-url)。
* **凭证**：创建一个[personal access token (PAT)](/langsmith/create-account-api-key)并将其在`X-Api-Key`标头中发送。在配置了队列外部 OIDC 的自托管实例上，您可以从身份提供商发送访问令牌作为 `Authorization: Bearer <token>`。
* **工作空间 ID**：复制拥有代理的工作空间的 ID 并将其在 `X-Tenant-Id` 标头中发送。 API 密钥无法查找工作区 ID，因此请从 LangSmith UI 复制它。
* **权限**：发送任务需要 `fleet-agents:invoke` [permission](/langsmith/fleet/access-and-oversight) 并运行对代理的访问权限。您无法运行的代理将返回 `404`。

运行使用调用者自己的连接帐户，与在队列 UI 中启动的运行相同。通过 MCP 或 A2A 启动的线程与任何其他线程一样出现在 Fleet UI 中。

此页面上的示例使用美国 API URL `https://api.smith.langchain.com`。对于其他区域，请使用 [Region URLs](/langsmith/cloud-regions#region-urls) 中的该区域的 API URL。在自托管实例上，使用 `https://<your-langsmith-domain>/api`，因此 MCP 终端节点为 `https://<your-langsmith-domain>/api/v1/fleet/agents/<AGENT_ID>/mcp`。

> [!注意]
>
> 在自托管 LangSmith 上，MCP 和 A2A 端点需要 Helm 图表版本 0.18.0 或更高版本 (LangSmith `0.18.2026112100`)，以及 [Fleet enabled](/langsmith/enable-self-hosted-fleet)。> [!警告]
>
> MCP 或 A2A 客户端将 PAT 存储在其自己的配置中。任何可以读取该配置的人都可以像您一样运行您的代理。将密钥保存在客户端支持的环境变量中。

## 通过 MCP 连接

MCP 端点是代理的队列 API URL 上的 `POST` 路由：

```text theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
https://api.smith.langchain.com/v1/fleet/agents/<AGENT_ID>/mcp
```

### 将代理添加到克劳德代码中

将端点注册为 HTTP MCP 服务器：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
claude mcp add --transport http inbox-triage \
  https://api.smith.langchain.com/v1/fleet/agents/<AGENT_ID>/mcp \
  --header "X-Api-Key: $LANGSMITH_API_KEY" \
  --header "X-Tenant-Id: <WORKSPACE_ID>"
```

服务器连接后，Claude Code 会列出代理的工具。

### 将代理添加到另一个 MCP 客户端

读取 `mcpServers` 配置的客户端（例如 Cursor 的 `mcp.json`）直接接受端点和标头：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "mcpServers": {
    "inbox-triage": {
      "url": "https://api.smith.langchain.com/v1/fleet/agents/<AGENT_ID>/mcp",
      "headers": {
        "X-Api-Key": "<LANGSMITH_API_KEY>",
        "X-Tenant-Id": "<WORKSPACE_ID>"
      }
    }
  }
}
```

端点仅接受 API 密钥标头。不支持使用 OAuth 登录的 MCP 客户端。

### 了解 MCP 工具

服务器使用代理的名称和描述来描述自身，因此客户端的模型知道何时委托给它。它公开了四种工具：|工具|它有什么作用 |
| - | - |
| `send_message` |发送任务或消息并等待回复。省略 `thread_id` 开始对话，或传递先前结果中的 `thread_id` 继续对话。 |
| `respond_to_interrupt` |根据用户的决定应答待处理的中断。 |
| `get_thread` |读取线程而不启动运行：最新回复、`running` 状态或挂起的中断。 |
| `cancel_run` |停止线程的活动运行。 |

每个工具都会以文本和结构化结果的形式返回回复，其中包含 `thread_id`、`run_id`、`status`、`reply` 和 `interrupts`。 `status` 为 `completed`、`running`、`interrupted` 或 `error`。

### 处理长跑

工具调用最多等待 5 分钟，并在代理工作时发送进度通知。如果此后运行仍在继续，则结果为 `status: running` 并且运行继续。运行完成后，调用 `get_thread` 读取回复。

断开客户端连接不会停止运行。要停止它，请拨打`cancel_run`。

### 应答中断

当代理暂停做出决定时，结果为`status: interrupted`，并在`interrupts`中列出待处理的提示。决策应该来自用户，而不是调用模型。* **工具批准和问题**：每个中断都会列出其 `requests`，每个中断都有一个 `index` 和自己的 `allowed_decisions`：`approve` 或 `reject` 工具调用，或 `respond` 问题。将 `decisions` 传递到 `respond_to_interrupt`，每个索引一个条目，例如 `[{"index": 0, "decision": "respond", "message": "Urgent"}, {"index": 1, "decision": "approve"}]`。当中断的`allowed_decisions`中出现一个决策时，您可以传递单个`decision`来代替。
* **签到**：中断携带`sign_ins`，每个中断带有一个`auth_url`。将用户发送到该 URL，然后使用 `decision: "continue"` 调用 `respond_to_interrupt`，或 `skip` 继续而不登录。

您无法通过 MCP 编辑工具调用的参数。要编辑它们，请在 Fleet UI 中打开线程。

### MCP 限制

* **消息大小**：消息的上限为 32 KiB。
* **每个线程一次运行**：一个线程一次运行一个请求。 `running` 线程上的第二个 `send_message` 将失败，直到运行完成或被取消。
* **传输**：服务器使用无状态的 Streamable HTTP。它仅接受`POST`，不保留会话，也不向客户端发送请求。

## 通过 A2A 连接

A2A 端点通过 JSON-RPC 使用 A2A v1.0。代理卡位于代理 URL 下的常规路径，因此 A2A 客户端可以使用代理 URL 作为其基本 URL：

```text theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
GET  https://api.smith.langchain.com/v1/fleet/agents/<AGENT_ID>/.well-known/agent-card.json
POST https://api.smith.langchain.com/v1/fleet/agents/<AGENT_ID>/a2a
```读取座席卡需要`fleet-agents:read`或`fleet-agents:invoke`权限以及对座席的读取权限。

### 发送消息

随每个请求发送 `A2A-Version: 1.0` 以获取 v1.0 响应形状。如果没有标头，端点将返回 v0.3 响应格式，该格式与此页面上的任务形状不同。同时发送 `Accept: application/json`，或 `Accept: text/event-stream` 发送 `SendStreamingMessage`：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl https://api.smith.langchain.com/v1/fleet/agents/<AGENT_ID>/a2a \
  -H "X-Api-Key: $LANGSMITH_API_KEY" \
  -H "X-Tenant-Id: <WORKSPACE_ID>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "A2A-Version: 1.0" \
  -d '{"jsonrpc": "2.0", "id": 1, "method": "SendMessage",
       "params": {"message": {"messageId": "<UUID>", "role": "ROLE_USER",
                              "parts": [{"text": "Triage my inbox"}]}}}'
```

### 支持的 A2A 方法

|方法|它有什么作用 |
| - | - |
| `SendMessage` |发送消息并等待运行完成。返回一个任务及其 `status`、`artifacts`（回复）和 `history`。 |
| `SendStreamingMessage` |发送消息并流式传输服务器发送的事件：首先是任务，然后状态随写入的回复而更新，然后是最终状态。 |
| `GetTask` |通过`id`读取任务。 |
| `ListTasks` |列出代理的任务，按 `contextId`、`status` 或 `statusTimestampAfter`、`pageSize` 和 `pageToken` 进行过滤。 |
| `CancelTask` |停止任务的运行。 |
| `GetExtendedAgentCard` |返还代理卡。 |

该端点还接受 A2A v0.3 方法名称 `message/send`、`message/stream`、`tasks/get` 和 `tasks/cancel`。

### 继续对话

消息的`contextId`是队列线程ID。省略它以启动一个新线程，或从较早的任务传递`contextId`以继续该对话。传递一个新的 UUID 作为 `contextId` 创建具有该 ID 的线程。属于另一个代理的线程或您看不到的线程会返回错误 `-32001`。

### 处理长跑

`SendMessage` 保持请求打开，直到运行完成。对于运行一段时间的代理，使用`SendStreamingMessage`：它的第一个事件携带任务`id`和`contextId`。

断开连接不会停止运行。稍后调用 `GetTask` 获取结果，或调用 `CancelTask` 停止它。

### 应答中断

当代理需要做出决定时，任务返回状态 `TASK_STATE_INPUT_REQUIRED` ，并带有保存待处理中断的 `Interrupt` 工件。要回答，请发送一条包含任务的 `taskId` 和 `contextId` 以及携带恢复值的数据部分的消息：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{"data": {"resume": {"decisions": [{"type": "approve"}]}}}
```

决定应该来自用户，而不是呼叫代理。

### A2A 限制

* **请求大小**：请求正文的上限为 10 MiB。
* **每个线程一次运行**：一个线程一次运行一个请求。
* **无推送通知**：使用 `GetTask` 进行投票或使用 `SendStreamingMessage`。
* **卡上没有安全方案**：代理卡尚未列出安全方案。直接在 A2A 客户端中配置 `X-Api-Key` 和 `X-Tenant-Id` 标头。

## 另请参阅

* [Use Fleet agents in code](/langsmith/fleet/code)
* [Remote MCP servers](/langsmith/fleet/remote-mcp-servers)
* [Access and oversight](/langsmith/fleet/access-and-oversight)
* [A2A endpoint in Agent Server](/langsmith/server-a2a)

***[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/fleet/mcp-a2a-endpoints.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。