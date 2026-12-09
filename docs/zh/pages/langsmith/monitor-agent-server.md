<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Monitor an Agent Server | https://docs.langchain.com/langsmith/monitor-agent-server -->

# 监控代理服务器

查看 LangSmith Cloud 上代理服务器的构建日志、服务器日志和指标，并将其警报发送到 Slack。

使用构建日志、代理服务器日志、运行时指标和 Slack 警报监控LangSmith 云上的代理服务器。使用日志来调查特定修订，使用指标来跟踪一段时间内代理服务器的性能，并使用警报来了解问题发生时的情况。

## 查看代理服务器日志

每个修订版都包含构建日志和服务器日志。

> [选项卡] LangSmith 用户界面
>
> 从 **代理服务器** 视图：
>
> 1. 选择代理服务器。
> 2. 在 **修订版** 表中，选择一个修订版。详细信息面板打开，并选择 **Build** 选项卡。
> 3. 查看构建日志。
> 4. 选择**服务器**选项卡以查看服务器日志。服务器日志在 LangSmith 部署修订版后可用。
> 5. 根据需要调整日期和时间范围。默认范围是**过去 7 天**。> [选项卡] LangGraph CLI
>
> 要查看服务器日志，请运行：
>
> ```shell theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> langgraph deploy logs
> ```
>
> 要查看构建日志，请运行：
>
> ```shell theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> langgraph deploy logs --type build
> ```
>
> 要流式传输新日志，请运行：
>
> ```shell theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> langgraph deploy logs --follow
> ```
>
> 按时间范围、日志级别或搜索字符串过滤日志：
>
> ```shell theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> langgraph deploy logs --start-time 2026-03-01T00:00:00Z --level ERROR
> ```
>
> 要选择代理服务器，请传递其名称或 ID：
>
> ```shell theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> langgraph deploy logs --name my-agent
> langgraph deploy logs --agent-server-id <AGENT_SERVER_ID>
> ```
>
> 对于所有选项，请参阅[⟦T5⟧ CLI reference](/langsmith/cli#deploy-logs)。

## 将服务器日志转发到 Datadog

要将代理服务器日志转发到 Datadog，请在代理服务器上配置以下环境变量或密钥：

* **`DD_API_KEY`**：你的[Datadog API key](https://docs.datadoghq.com/account_management/api-app-keys/)。
* **`DD_LOGS_ENABLED=true`**：启用日志转发。

要将日志与跟踪关联起来，还需设置 `DD_LOGS_INJECTION=true`。有关所有支持的 Datadog 变量，请参阅[Supported Datadog environment variables](/langsmith/env-var#dd_api_key)。

使用 [⟦T9⟧](/langsmith/env-var-self-hosted#ls_apm_datadog_use_external_agent)，可以使用您自己的 Datadog 代理收集日志。

## 查看代理服务器指标

要查看代理服务器指标：

1. 从[LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-monitor-agent-server)，选择**代理服务器**。
2. 选择代理服务器。
3. 选择**监控**选项卡。有关指标定义，请参阅[Control plane monitoring](/langsmith/control-plane#monitoring)。
4. 根据需要调整日期和时间范围。默认范围是**过去 15 分钟**。

## 向 Slack 发送提醒

当代理服务器运行状况不佳或新的 [revision](/langsmith/agent-server-revisions) 失败或完成部署时，警报会发送 Slack 消息。每个代理服务器都有自己的警报设置。> [!注意]
>
> 警报适用于 GCP US、GCP EU 和 GCP APAC [regions](/langsmith/cloud#regions) LangSmith 云上的代理服务器。

要设置警报：

1. 从[LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-monitor-agent-server)，选择**代理服务器**。
2. 选择代理服务器。
3. 选择**监控**选项卡。 **警报**部分位于指标上方。如果代理服务器没有**监控**选项卡，则**警报**部分位于**概述**选项卡上的**修订**下方。
4. 选择 **将警报发送到 Slack**。
5. 选择 Slack 通道。如果您的组织没有连接的 Slack 工作区，请先选择 **连接 Slack**。
6. 选择要发送的警报。新设置已选择所有五个警报。
7. 选择**保存**。
8. 要检查消息是否到达通道，请选择 **发送测试警报**。

更改警报设置需要更新代理服务器的权限。 LangSmith 在发布之前加入公共频道。对于私人频道，请先邀请 LangSmith Slack 应用程序加入频道。

### 检查触发每个警报的原因* **5xx 响应增加**：超过 5% 的请求返回 5xx 状态 10 分钟。仅当代理服务器每分钟收到超过 3 个请求时才适用。
* **运行等待时间过长**：运行等待超过 15 分钟才能开始，并且等待持续 15 分钟。
* **代理服务器没有可用的副本**：没有副本在 15 分钟内提供流量。正在进行的部署或已扩展到零的代理服务器不会触发此警报。
* **最新修订版失败**：新修订版无法构建或部署。
* **部署修订版**：新修订版已成功构建并部署。

当前三个警报之一清除时，LangSmith 会发送一条恢复消息。当警报保持活动状态时，LangSmith 每 12 小时重复一次。

5xx 警报对使用 FastAPI 构建的[custom routes](/langsmith/custom-routes) 的请求进行计数。对普通 Starlette 路由的请求不计算在内。

## 另请参阅

* [Revisions](/langsmith/agent-server-revisions)
* [Manage an Agent Server](/langsmith/manage-agent-server)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/monitor-agent-server.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。