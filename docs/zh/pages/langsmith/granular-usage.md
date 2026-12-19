<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Granular billable usage | https://docs.langchain.com/langsmith/granular-usage -->

# 细粒度的计费使用

检索按工作区、项目、用户或 API 密钥细分的详细跟踪和代理服务器使用数据。

> [!注意]
>
> **跟踪使用情况：** 对于 LangSmith [Cloud](/langsmith/cloud)，精细的可计费跟踪数据收集于 2026 年 1 月 5 日开始。在此日期之前提取的跟踪数据不可用。
>
> 对于 [Self-hosted](/langsmith/self-hosted) 实例，精细跟踪收集需要 Helm 图表版本 0.12.35 或更高版本。 Helm 图表版本 0.12.36 及更高版本默认启用收集。在图表版本 0.12.35 上，在 `commonEnv` 中设置这些环境变量以启用收集和**粒度使用**选项卡：
>
> ```env theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> DEFAULT_ORG_FEATURE_ENABLE_GRANULAR_USAGE_REPORTING=true
> GRANULAR_USAGE_TABLE_ENABLED=true
> ```
>
> LangSmith 不会回填启用收集之前的细粒度跟踪使用情况。
>
> 从自托管版本 0.16.0 开始，不再跟踪 [Self-hosted](/langsmith/self-hosted) 部署的长期跟踪使用情况。对于这些部署，**仅限长期**保留过滤器始终显示零结果。
>
> **代理服务器使用** 使用单独的数据源。更多详情请参阅[Agent Server usage section](/langsmith/granular-usage#langsmith-deployment-usage-kind%3Dlangsmith_deployments)。LangSmith 提供精细的计费使用 API，可让您检索按工作区、项目、用户或 API 密钥细分的详细使用数据。同一端点支持两个计费域，通过 `kind` 查询参数选择：

* **跟踪使用**（`kind=traces`，默认）：摄取的跟踪数量。
* **代理服务器使用情况** (`kind=langsmith_deployments`)：[LangSmith Agent Server](/langsmith/billing) 执行的节点、代理运行和代理正常运行时间。

两种类型共享相同的查询参数（时间范围、工作区过滤器、分组维度）并返回相同的时间桶形状。数据源是独立的，因此一种返回的记录不会出现在另一种中。

这些 API 使您能够：

* 跟踪不同团队或[workspaces](/langsmith/administration-overview)的使用情况。
* 识别哪些用户或[API keys](/langsmith/create-account-api-key#api-keys)消耗最多的痕迹或运行最多的代理。
* 分析一段时间内的使用模式。
* 导出使用数据以供内部报告。

## 先决条件

* 您必须拥有 [⟦T18⟧ permission](/langsmith/organization-workspace-operations) 才能访问精细的使用数据。
* 您只能查看您具有读取访问权限的工作区的使用情况。

## 在用户界面中查看

您还可以在[LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-granular-usage)中查看详细的使用情况数据：1. 导航到 **设置** > **组织** > **使用情况仪表板**，然后选择 **精细使用情况** 选项卡。
2. 在 **LangSmith Traces**、**Agent Server** 和 **Sandboxes** 子选项卡之间切换以查看每个域。当为您的组织启用 [sandboxes](/langsmith/sandboxes) 时，会出现 **沙箱** 子选项卡，并且查看它需要 `organization:billing:read` 权限。活动子选项卡反映在 URL 中（`?tab=traces`、`?tab=agent_server` 或 `?tab=sandboxes`），因此您可以为页面添加书签以登陆到同一视图上。
3. 使用控件来：
   * 选择时间范围。
   * 按工作区、代理环境、用户或 API 密钥分组。
   * 过滤到特定工作区。
   * 在 **LangSmith 跟踪** 子选项卡上，按保留层 (`All Retention` / `Long-lived only` / `Short-lived only`) 进行筛选。
   * 在 **沙箱** 子选项卡上，按资源类型进行筛选并按工作区或资源进行分组。
4. 单击 **导出 CSV** 以下载活动选项卡的数据。

切换子选项卡可保留您的时间范围和工作区过滤器。 **代理服务器** 子选项卡显示三个统计卡（执行的节点总数/代理运行总数/代理运行时间总计（秒））以及垂直堆叠的每个指标一张图表，因为这三个指标使用不同的单位。

## 查询参数粒度使用端点接受以下查询参数：

|参数|类型 |必填 |描述 |
| - | - | - | - |
| `start_time` |日期时间 |是的 |时间范围的开始（ISO 8601 格式）。 |
| `end_time` |日期时间 |是的 |时间范围结束。必须在`start_time`之后。 |
| `workspace_ids` | UUID 数组 |是的 |将结果过滤到特定工作区。 |
| `kind` |字符串|没有 | `traces`（默认）或`langsmith_deployments`。选择计费域。 |
| `group_by` |字符串|没有 |分组依据的维度。其中之一：`workspace`、`project`、`user`、`api_key`。默认值：`workspace`。 |
| `trace_tier` |字符串|没有 |仅痕量截留过滤器：`longlived` 或 `shortlived`。省略所有保留。 `kind=langsmith_deployments` 时被忽略。 |

### 日粒度合约

使用数据以天为粒度进行聚合。端点在 API 层将窗口标准化为全天：

* `start_time` 向下舍入至当天的 UTC 午夜。
* `end_time` 向上舍入到下一个 UTC 午夜（已在午夜时无操作）。
* 与请求窗口重叠的任何一天都包含在内。

因此，从 `2026-01-01T12:00:00Z` 到 `2026-01-02T12:00:00Z` 的 24 小时窗口会返回完整的 1 月 1 日和 1 月 2 日存储桶的使用情况。

### 跨步每个响应中的`stride`字段指示用于聚合的时间桶大小，根据请求的时间范围计算。每天是最少的。子日窗犹斗一日。

|时间范围 |聚合|迈步|
| - | - | - |
|长达 31 天 |每日 | `days: 1` |
| 32–93 天（~3 个月）|每周 | `days: 7` |
| 94–366 天（\~1 年）|每月 | `days: 30` |
|超过 366 天 |每年 | `days: 365` |

### 兼容性

`kind=langsmith_deployments` 与 `group_by=trace_tier` 结合返回 `400 Bad Request`。保留层仅适用于跟踪。

## API 端点

```
GET /api/v1/orgs/current/billing/granular-usage
```

省略 `kind` 的现有调用者将继续以与以往相同的响应形状获取跟踪使用情况。

### 跟踪使用情况 (`kind=traces`)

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

### 代理服务器使用情况 (`kind=langsmith_deployments`)

每条记录都包含三个指标，因此一次提取即可支持整个代理服务器视图。> [!注意]
>
> **代理服务器使用情况**与跟踪使用情况分开获取，并且可用于代理服务器使用情况的完整保留窗口。
>
> 对于自托管实例，[Helm chart version 0.16.0](/langsmith/self-hosted-changelog#langsmith-0-16-0) 是第一个支持精细代理服务器使用的稳定版本。 LangSmith 默认启用使用情况汇总。 Helm Chart 版本 0.16.0-rc.2 是第一个支持 API 并默认启用汇总的候选版本。
>
> 如果您的 Helm 值覆盖默认值，请在 `commonEnv` 中设置 `REMOTE_METRICS_ROLLUP_ENABLED=true` 以启用汇总。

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
```与数据端点相同的查询参数，包括`kind`。返回每个（时间段、维度）元组一行的 CSV 文件。所有维度列始终存在；仅填充与所选 `group_by` 匹配的列。

对于`kind=traces`，值列是`Traces`。对于 `kind=langsmith_deployments`，值列为 `Nodes Executed`、`Agent Runs` 和 `Agent Uptime (seconds)`。

|专栏 |出现时间 |
| - | - |
|时间桶开始|永远 |
|时间桶结束|永远 |
|工作区 ID/名称 |始终（在 `group_by=workspace` 时填充）|
|项目 ID / 名称 |始终（在 `group_by=project` 时填充）|
|用户 ID / 电子邮件 |始终（在 `group_by=user` 时填充）|
| API 密钥 短密钥 |始终（在 `group_by=api_key` 时填充）|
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

`group_by` 参数决定如何聚合使用数据：|价值|描述 |返回尺寸 |可用于 |
| - | - | - | - |
| `workspace` |按工作区分组 | `workspace_id`、`workspace_name` |两种 |
| `project` |按项目分组| `project_id`、`project_name` |两种 |
| `user` |按用户分组| `user_id`、`user_email` |两种 |
| `api_key` |按 API 密钥分组 | `api_key_short_key` |两种 |

对于跟踪使用，“项目”指的是[LangSmith tracer session](/langsmith/observability-concepts)。对于代理服务器用法，“项目”是指代理服务器（已部署的代理）。

按项目分组是导出最接近代理的分组，因为没有代理或环境维度。每个跟踪使用情况行覆盖一个代理的一个 [environment](/langsmith/agent-environments)，因此合计代理的使用情况意味着对其环境行进行求和。 LangSmith 将其为环境创建的跟踪项目命名为 `<agent>-<environment>`，例如 `support-triage-production`，而早于代理的项目则保留其已有的名称。

## 相关资源

* [Manage billing in your account](/langsmith/billing)
* [Organization and workspace operations](/langsmith/organization-workspace-operations)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/granular-usage.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。