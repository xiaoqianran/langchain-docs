<!-- langchain-docs: Monitor an Agent Server | https://docs.langchain.com/langsmith/monitor-agent-server -->

# Monitor an Agent Server

View build logs, server logs, and metrics for an Agent Server on LangSmith Cloud, and send its alerts to Slack.

Monitor an Agent Server on LangSmith Cloud with build logs, Agent Server logs, runtime metrics, and Slack alerts. Use logs to investigate a specific revision, metrics to track Agent Server performance over time, and alerts to learn about a problem when it starts.

## View Agent Server logs

Each revision includes build logs and server logs.

> [tab] LangSmith UI
>
> From the **Agent Servers** view:
>
> 1. Select an Agent Server.
> 2. In the **Revisions** table, select a revision. The details panel opens with the **Build** tab selected.
> 3. Review the build logs.
> 4. Select the **Server** tab to view server logs. Server logs become available after LangSmith deploys the revision.
> 5. Adjust the date and time range as needed. The default range is **Last 7 days**.

> [tab] LangGraph CLI
>
> To view server logs, run:
>
> ```shell theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> langgraph deploy logs
> ```
>
> To view build logs, run:
>
> ```shell theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> langgraph deploy logs --type build
> ```
>
> To stream new logs, run:
>
> ```shell theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> langgraph deploy logs --follow
> ```
>
> Filter logs by time range, log level, or search string:
>
> ```shell theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> langgraph deploy logs --start-time 2026-03-01T00:00:00Z --level ERROR
> ```
>
> To select an Agent Server, pass its name or ID:
>
> ```shell theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> langgraph deploy logs --name my-agent
> langgraph deploy logs --agent-server-id <AGENT_SERVER_ID>
> ```
>
> For all options, see the [`deploy logs` CLI reference](/langsmith/cli#deploy-logs).

## Forward server logs to Datadog

To forward Agent Server logs to Datadog, configure these environment variables or secrets on the Agent Server:

* **`DD_API_KEY`**: Your [Datadog API key](https://docs.datadoghq.com/account_management/api-app-keys/).
* **`DD_LOGS_ENABLED=true`**: Enables log forwarding.

To correlate logs with traces, also set `DD_LOGS_INJECTION=true`. For all supported Datadog variables, see [Supported Datadog environment variables](/langsmith/env-var#dd_api_key).

With [`LS_APM_DATADOG_USE_EXTERNAL_AGENT`](/langsmith/env-var-self-hosted#ls_apm_datadog_use_external_agent), collect logs with your own Datadog Agent instead.

## View Agent Server metrics

To view Agent Server metrics:

1. From the [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-monitor-agent-server), select **Agent Servers**.
2. Select an Agent Server.
3. Select the **Monitoring** tab. For metric definitions, see [Control plane monitoring](/langsmith/control-plane#monitoring).
4. Adjust the date and time range as needed. The default range is **Last 15 minutes**.

## Send alerts to Slack

Alerts send a Slack message when an Agent Server is unhealthy, or when a new [revision](/langsmith/agent-server-revisions) fails or finishes deploying. Each Agent Server has its own alert settings.

> [!NOTE]
>
> Alerts are available for Agent Servers on LangSmith Cloud in the GCP US, GCP EU, and GCP APAC [regions](/langsmith/cloud#regions).

To set up alerts:

1. From the [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-monitor-agent-server), select **Agent Servers**.
2. Select an Agent Server.
3. Select the **Monitoring** tab. The **Alerts** section is above the metrics. If the Agent Server has no **Monitoring** tab, the **Alerts** section is on the **Overview** tab, below **Revisions**.
4. Select **Send alerts to Slack**.
5. Select a Slack channel. If your organization has no connected Slack workspace, select **Connect Slack** first.
6. Choose the alerts to send. A new setup has all five alerts selected.
7. Select **Save**.
8. To check that messages reach the channel, select **Send test alert**.

Changing alert settings requires permission to update the Agent Server. LangSmith joins a public channel before it posts. For a private channel, invite the LangSmith Slack app to the channel first.

### Check what triggers each alert

* **5xx responses are elevated**: More than 5% of requests return a 5xx status for 10 minutes. It applies only while the Agent Server receives more than 3 requests per minute.
* **Runs are waiting too long**: Runs wait more than 15 minutes to start, and the wait lasts for 15 minutes.
* **Agent Server has no available replicas**: No replica serves traffic for 15 minutes. A rollout in progress, or an Agent Server that has scaled to zero, does not trigger this alert.
* **Latest revision failed**: A new revision fails to build or deploy.
* **Revision deployed**: A new revision builds and deploys successfully.

When one of the first three alerts clears, LangSmith sends a recovery message. While an alert stays active, LangSmith repeats it every 12 hours.

The 5xx alert counts requests to [custom routes](/langsmith/custom-routes) built with FastAPI. Requests to plain Starlette routes are not counted.

## See also

* [Revisions](/langsmith/agent-server-revisions)
* [Manage an Agent Server](/langsmith/manage-agent-server)

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/monitor-agent-server.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).