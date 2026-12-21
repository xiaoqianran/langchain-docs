<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Granular billable usage | https://docs.langchain.com/langsmith/granular-usage -->

# 细粒度的计费使用

在 UI 中或通过 API 查看并检索按工作区、用户和其他维度细分的 LangSmith 计费使用情况。

精细使用情况会细分您选择的时间范围内的 [organization's](/langsmith/administration-overview) 计费使用情况，并按工作空间或用户等维度进行分组。使用它向团队收取使用情况费用，查找消耗最多的用户或[API keys](/langsmith/create-account-api-key#api-keys)，并导出使用情况以供内部报告。有关组织范围的摘要（例如使用图和合约使用情况），请参阅[View usage](/langsmith/view-usage)。

细粒度使用涵盖两个计费域，您可以在 LangSmith UI 中查看任一域或通过 API 检索它：

* **跟踪使用情况**：摄取的跟踪数量。
* **代理服务器使用情况**：[LangSmith Agent Server](/langsmith/billing) 的执行节点、代理运行和代理正常运行时间。

当为您的组织启用 [sandboxes](/langsmith/sandboxes) 时，UI 还会显示沙箱使用情况。

## 先决条件

* 您必须拥有 [⟦T14⟧ permission](/langsmith/organization-workspace-operations) 才能访问精细的使用数据。
* 您只能查看您具有读取访问权限的工作区的使用情况。
* 查看 **Sandboxes** 子选项卡还需要 `organization:billing:read` 权限。

## 可用性

启用收集后，粒度使用开始，并且 LangSmith 不会回填较早日期的使用情况。

＃＃＃ 云LangSmith [Cloud](/langsmith/cloud)，细粒度跟踪数据收集于 2026 年 1 月 5 日开始。在此日期之前提取的跟踪数据不可用。代理服务器的使用可在代理服务器使用的整个保留窗口内使用。

### 自托管

在 [Self-hosted](/langsmith/self-hosted) 实例上，可用性取决于您的 Helm 图表版本：

* **跟踪使用**：需要 Helm 图表版本 0.12.35 或更高版本。 Helm 图表版本 0.12.36 及更高版本默认启用收集。在图表版本 0.12.35 上，或者如果您的 Helm 值覆盖默认值，请在 `commonEnv` 中设置这些环境变量以启用收集和**粒度使用**选项卡：

  ```env theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
  DEFAULT_ORG_FEATURE_ENABLE_GRANULAR_USAGE_REPORTING=true
  GRANULAR_USAGE_TABLE_ENABLED=true
  ```

* **长期跟踪使用**：在自托管版本 0.16.0 及更高版本上不进行跟踪。 **仅限长期**保留过滤器在这些版本上始终显示零结果。

* **代理服务器使用情况**：需要 [Helm chart version 0.16.0](/langsmith/self-hosted-changelog#langsmith-0-16-0) 或更高版本，默认启用使用情况汇总。 Helm Chart 版本 0.16.0-rc.2 是第一个具有相同支持的候选版本。如果您的 Helm 值覆盖默认值，请在 `commonEnv` 中设置 `REMOTE_METRICS_ROLLUP_ENABLED=true` 以启用汇总。

如果**粒度使用**选项卡丢失或不显示任何数据，请参阅[Troubleshoot missing usage on Self-hosted](#troubleshoot-missing-usage-on-self-hosted)。

## 在 UI 中查看详细使用情况要查看 [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-granular-usage) 中的详细使用情况：

1. 导航到 **设置** > **组织** > **使用情况仪表板**，然后选择 **精细使用情况** 选项卡。
2. 在 **LangSmith Traces**、**Agent Server** 和 **Sandboxes** 子选项卡之间切换以查看每个域。 URL 记录了活动的子选项卡，例如`?tab=agent_server`，因此您可以为该页面添加书签以返回到同一视图。
3. 使用控件来：
   * 选择时间范围。
   * 在 **LangSmith 跟踪** 和 **代理服务器** 子选项卡上，按工作区、项目、用户或 API 密钥分组。 UI 可以将 **按项目分组** 标记为 **按代理环境分组**。两个标签在 API 中都使用 `group_by=project`。如果您的组织使用匿名模式，则用户分组可能不可用。
   * 过滤到特定工作区。
   * 在 **LangSmith 跟踪** 子选项卡上，按保留层 (`All Retention` / `Long-lived only` / `Short-lived only`) 进行筛选。
   * 在 **沙箱** 子选项卡上，按资源类型进行筛选并按工作区或资源进行分组。
4. 单击 **导出 CSV** 以下载活动选项卡的数据。切换子选项卡可保留您的时间范围和工作区过滤器。 **代理服务器** 子选项卡显示三个统计卡（执行的节点总数/代理运行总数/代理运行时间总计（秒））以及垂直堆叠的每个指标一张图表，因为这三个指标使用不同的单位。

## 查询参数

粒度使用端点接受以下查询参数：

|参数|类型 |必填 |描述 |
| - | - | - | - |
| `start_time` |日期时间 |是的 |时间范围的开始（ISO 8601 格式）。 |
| `end_time` |日期时间 |是的 |时间范围结束。必须在`start_time`之后。 |
| `workspace_ids` | UUID 数组 |没有 |将结果过滤到特定工作区。默认为您可以读取的所有工作区。 |
| `kind` |字符串|没有 | `traces`（默认）或`langsmith_deployments`。选择计费域。 |
| `group_by` |字符串|没有 | [Dimension to group by](#grouping-options)：`workspace`（默认）、`project`、`user`、`api_key` 或 `trace_tier`（仅限迹线）。 |
| `trace_tier` |字符串|没有 |仅痕量截留过滤器：`longlived` 或 `shortlived`。省略所有保留。 `kind=langsmith_deployments` 时忽略。 |

### 日粒度合约

使用数据以天为粒度进行聚合。端点在 API 层将窗口标准化为全天：* `start_time` 向下舍入至当天的 UTC 午夜。
* `end_time` 向上舍入到下一个 UTC 午夜（已在午夜时无操作）。
* 与请求窗口重叠的任何一天都包含在内。

因此，从 `2026-01-01T12:00:00Z` 到 `2026-01-02T12:00:00Z` 的 24 小时窗口会返回完整的 1 月 1 日和 1 月 2 日存储桶的使用情况。

### 跨步

每个响应中的`stride`字段指示用于聚合的时间桶大小，根据请求的时间范围计算。每天是最少的。子日窗犹斗一日。

|时间范围 |聚合|迈步|
| - | - | - |
|长达 31 天 |每日 | `days: 1` |
| 32–93 天（~3 个月）|每周 | `days: 7` |
| 94–366 天（\~1 年）|每月 | `days: 30` |
|超过 366 天 |每年 | `days: 365` |

### 兼容性

`kind=langsmith_deployments` 与 `group_by=trace_tier` 结合返回 `400 Bad Request`。保留层仅适用于跟踪。

当匿名模式限制对成员身份的访问时，`group_by=user`返回`403 Forbidden`。

## API 端点

```
GET /api/v1/orgs/current/billing/granular-usage
````kind` 查询参数选择计费域：`traces`（默认）或`langsmith_deployments`。两种类型共享相同的查询参数并返回相同的时间段形状。数据源是独立的，因此一种返回的记录不会出现在另一种中。省略 `kind` 的调用者将获得跟踪使用情况。

### 跟踪使用情况

要检索跟踪使用情况，请设置 `kind=traces` 或省略 `kind`。

跟踪由一个根运行及其所有子跨度组成。 LangSmith 将它们视为 [billing](/langsmith/usage-and-billing) 的一个单位。它不会单独计算各个范围、令牌或模型调用。

LangSmith 按插入时间记录初始跟踪使用情况，而不是按跟踪运行时间记录。延迟上传可能会出现在较晚的时间段中。 [retention upgrade](/langsmith/usage-and-billing#billing-model) 也可能出现在比初始跟踪更晚的存储桶中。

> [!注意]
>
> 跟踪使用属性跟踪计数，而不是模型支出。对于通过 LLM 网关路由的请求，请参阅[Attribute spend for chargebacks](/langsmith/llm-gateway-monitoring#attribute-spend-for-chargebacks)。有关其他轨迹上记录的模型成本，请参阅[Cost tracking](/langsmith/cost-tracking)。

#### 回应

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "stride": {
    "days": 1,
    "hours": 0
  },
  "usage": [
    {
      "time_bucket": "2026-01-15T00:00:00Z",
      "dimensions": {
        "workspace_id": "uuid",
        "workspace_name": "My Workspace"
      },
      "traces": 1500
    }
  ]
}
```

#### 示例：按工作区获取跟踪使用情况

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import httpx
from datetime import datetime, timedelta, timezone

client = httpx.Client(
    base_url="https://api.smith.langchain.com",
    headers={"x-api-key": "<your-api-key>"}
)

end_time = datetime.now(timezone.utc)
start_time = end_time - timedelta(days=30)

response = client.get(
    "/api/v1/orgs/current/billing/granular-usage",
    params={
        "start_time": start_time.isoformat(),
        "end_time": end_time.isoformat(),
        "workspace_ids": ["<workspace-id>"],
        "group_by": "workspace",
    },
)

data = response.json()
for record in data["usage"]:
    print(f"{record['time_bucket']}: {record['traces']} traces")
```

```typescript TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const response = await fetch(
  `https://api.smith.langchain.com/api/v1/orgs/current/billing/granular-usage?` +
  new URLSearchParams({
    start_time: new Date(Date.now() - 30 * 24 * 60 * 60 * 1000).toISOString(),
    end_time: new Date().toISOString(),
    workspace_ids: "<workspace-id>",
    group_by: "workspace",
  }),
  {
    headers: {
      "x-api-key": "<your-api-key>",
    },
  }
);

const data = await response.json();
for (const record of data.usage) {
  console.log(`${record.time_bucket}: ${record.traces} traces`);
}
```

```bash cURL theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X GET "https://api.smith.langchain.com/api/v1/orgs/current/billing/granular-usage?\
start_time=2026-01-01T00:00:00Z&\
end_time=2026-01-15T00:00:00Z&\
workspace_ids=<workspace-id>&\
group_by=workspace" \
  -H "x-api-key: <your-api-key>"
```

#### 示例：获取用户的跟踪使用情况，仅过滤为长期保留

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
response = client.get(
    "/api/v1/orgs/current/billing/granular-usage",
    params={
        "start_time": start_time.isoformat(),
        "end_time": end_time.isoformat(),
        "workspace_ids": ["<workspace-id>"],
        "group_by": "user",
        "trace_tier": "longlived",
    },
)

data = response.json()
for record in data["usage"]:
    user_email = record["dimensions"].get("user_email", "Unknown")
    print(f"{user_email}: {record['traces']} long-lived traces")
```

### 代理服务器使用要检索代理服务器使用情况，请设置 `kind=langsmith_deployments`。每条记录都包含三个指标，因此单个请求会返回 **代理服务器** 子选项卡显示的所有内容。自托管版本要求请参见[Availability](#self-hosted)。

#### 回应

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "stride": {
    "days": 1,
    "hours": 0
  },
  "usage": [
    {
      "time_bucket": "2026-01-15T00:00:00Z",
      "dimensions": {
        "workspace_id": "uuid",
        "workspace_name": "My Workspace"
      },
      "nodes_executed": 12500,
      "agent_runs": 320,
      "agent_uptime_seconds": 86400
    }
  ]
}
```

|领域|描述 |
| - | - |
| `nodes_executed` |该时间段内总共执行了LangGraph个节点。 |
| `agent_runs` |时间段内代理运行总数（图形调用）。 |
| `agent_uptime_seconds` |总副本正常运行时间（以秒为单位）是代理服务器副本之间的总和。用于开票的去重待机分钟数由计费管道单独计算；该字段是用于细分和分析的原始金额。 |

#### 示例：按工作区获取代理服务器使用情况

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
response = client.get(
    "/api/v1/orgs/current/billing/granular-usage",
    params={
        "kind": "langsmith_deployments",
        "start_time": start_time.isoformat(),
        "end_time": end_time.isoformat(),
        "workspace_ids": ["<workspace-id>"],
        "group_by": "workspace",
    },
)

data = response.json()
for record in data["usage"]:
    print(
        f"{record['time_bucket']}: "
        f"{record['nodes_executed']} nodes, "
        f"{record['agent_runs']} runs, "
        f"{record['agent_uptime_seconds']}s uptime"
    )
```

```typescript TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const response = await fetch(
  `https://api.smith.langchain.com/api/v1/orgs/current/billing/granular-usage?` +
  new URLSearchParams({
    kind: "langsmith_deployments",
    start_time: new Date(Date.now() - 30 * 24 * 60 * 60 * 1000).toISOString(),
    end_time: new Date().toISOString(),
    workspace_ids: "<workspace-id>",
    group_by: "workspace",
  }),
  {
    headers: {
      "x-api-key": "<your-api-key>",
    },
  }
);

const data = await response.json();
for (const record of data.usage) {
  console.log(
    `${record.time_bucket}: ${record.nodes_executed} nodes, ` +
    `${record.agent_runs} runs, ${record.agent_uptime_seconds}s uptime`
  );
}
```

```bash cURL theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X GET "https://api.smith.langchain.com/api/v1/orgs/current/billing/granular-usage?\
kind=langsmith_deployments&\
start_time=2026-01-01T00:00:00Z&\
end_time=2026-01-15T00:00:00Z&\
workspace_ids=<workspace-id>&\
group_by=workspace" \
  -H "x-api-key: <your-api-key>"
```

## CSV 导出

```
GET /api/v1/orgs/current/billing/granular-usage/export
```

与数据端点相同的查询参数，包括`kind`。返回每个（时间段、维度）元组一行的 CSV 文件。仅填充与所选 `group_by` 匹配的维度列。

对于`kind=traces`，值列是`Traces`。对于 `kind=langsmith_deployments`，值列为 `Nodes Executed`、`Agent Runs` 和 `Agent Uptime (seconds)`。|专栏 |出现时间 |
| - | - |
|时间桶开始|永远 |
|时间桶结束 |永远 |
|工作区 ID/名称 |始终（在 `group_by=workspace` 时填充）|
|项目 ID / 名称 |始终（在 `group_by=project` 时填充）|
|用户 ID / 电子邮件 |始终（在 `group_by=user` 时填充）|
| API 快捷键 |始终（在 `group_by=api_key` 时填充）|
|数据保留| `kind=traces`（当`group_by=trace_tier`时填充）|
|痕迹| `kind=traces` |
|执行的节点/代理运行/代理正常运行时间（秒）| `kind=langsmith_deployments` |

值以 `=`、`+`、`-`、`@`、制表符或回车符开头的单元格带有制表符前缀，以中和 Excel / Google Sheets / LibreOffice 中的电子表格公式计算。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
response = client.get(
    "/api/v1/orgs/current/billing/granular-usage/export",
    params={
        "kind": "langsmith_deployments",
        "start_time": start_time.isoformat(),
        "end_time": end_time.isoformat(),
        "workspace_ids": ["<workspace-id>"],
        "group_by": "workspace",
    },
)

with open("deployment_usage_report.csv", "wb") as f:
    f.write(response.content)
```

```bash cURL theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X GET "https://api.smith.langchain.com/api/v1/orgs/current/billing/granular-usage/export?\
kind=langsmith_deployments&\
start_time=2026-01-01T00:00:00Z&\
end_time=2026-01-15T00:00:00Z&\
workspace_ids=<workspace-id>&\
group_by=workspace" \
  -H "x-api-key: <your-api-key>" \
  -o deployment_usage_report.csv
```

## 分组选项

`group_by` 参数决定如何聚合使用数据：

|价值|描述 |返回尺寸 |适用于 |
| - | - | - | - |
| `workspace` |按工作区分组 | `workspace_id`、`workspace_name` |两种 |
| `project` |按项目分组| `project_id`、`project_name` |两种 |
| `user` |按用户分组 | `user_id`、`user_email` |两种 |
| `api_key` |按 API 密钥分组 | `api_key_id`、`api_key_short_key` |两种 |
| `trace_tier` |按保留级别分组 | `trace_tier` |仅痕迹|对于跟踪使用，“项目”指的是[LangSmith tracer session](/langsmith/observability-concepts)。对于代理服务器用法，“项目”是指代理服务器（已部署的代理）。

要总计代理的跟踪使用情况，请按 `project` 分组并对其 [environments](/langsmith/agent-environments) 的行求和。 LangSmith 将其为环境创建的跟踪项目命名为`<agent>-<environment>`，例如`support-triage-production`。早于代理的项目保留其现有名称。

## 解决自托管上缺少使用的问题

如果自托管实例上的**粒度使用**选项卡缺失或显示的使用量低于您的预期，请检查以下各项：

* **该选项卡丢失**：当为您的组织启用精细使用情况报告或沙箱时，会出现该选项卡。根据 [Availability](#self-hosted) 确认您的 Helm 图表版本和环境变量。
* **较早的日期为空**：收集在您启用时开始。 LangSmith 不会回填该点之前的使用情况。
* **在线实例上缺少近期使用情况**：使用在线许可证，页面仅显示您的实例通过 [billing telemetry](/langsmith/self-host-egress#billing-telemetry) 报告的使用情况。已记录但尚未报告或报告失败的使用情况不会显示。检查您的实例是否可以达到`beacon.langchain.com`。具有离线（气隙）许可证的实例会显示所有记录的使用情况，因为它们无法报告使用情况。

## 另请参阅

* [Compare the usage graph, contract usage, and other usage views](/langsmith/view-usage)
* [Manage billing in your account](/langsmith/billing)
* [Organization and workspace operations](/langsmith/organization-workspace-operations)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/granular-usage.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。