<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Egress for billing and operational telemetry | https://docs.langchain.com/langsmith/self-host-egress -->

# 用于计费和操作遥测的出口

了解自托管 LangSmith 实例发送到 LangChain 的计费、操作和使用遥测数据，以及如何禁用可选遥测数据。

> [!注意]
>
> 此页面仅适用于未在离线（气隙）模式下运行的客户，并假设您使用的是服务版本 0.9.0 或更高版本的自托管 LangSmith 实例。

自托管 LangSmith 将平台数据存储在您的环境中。除非您在离线模式下运行，否则 LangSmith 需要出口到 `https://beacon.langchain.com` 才能进行以下遥测：

|遥测|它发送什么 |必填|
| - | - | - |
| [Billing](#billing-telemetry) |许可证验证、订阅/使用报告以及使用和合同查找 |是的 |
| [Operational](#operational-telemetry) |用于支持诊断的日志、指标和跟踪不，可以禁用 |
| [Usage](#usage-telemetry) |匿名使用指标以及组织安全联系人电子邮件地址 |不，可以禁用 |
| [Model price sync](#model-price-sync) |许可证密钥，拉LangChain默认型号价格 |不，可以禁用 |

> [!警告]
>
> **需要到 `https://beacon.langchain.com` 的出口。** 有关其静态 IP 地址，请参阅 [Ingress into LangChain SaaS](/langsmith/cloud-ip-allowlist#ingress-into-langchain-saas)。> [!注意]
>
> 如果您启用 [Engine](/langsmith/engine-self-hosted)，内容将转到 LangSmith Intelligence 或您自己的模型提供商。对于您自己的提供商，LangChain 仅通过配置的报告端点接收使用情况元数据。请参阅[LangSmith Intelligence for Engine](#langsmith-intelligence-for-engine)了解所需目的地。

## 计费遥测

对于未在离线模式下运行的自托管 LangSmith 实例，**需要**计费遥测。这包括许可证验证、订阅/使用情况报告以及使用情况图表和合同使用情况查找。

> [!注意]
>
> 计费遥测**无法禁用**。如果您需要在没有任何出口的情况下运行，请[contact our sales team](https://www.langchain.com/contact-sales)了解离线（气隙）许可证。

### 它的作用* **许可证验证**：在启动时以及此后定期验证您的 LangSmith 许可证密钥。
* **订阅/使用报告**：根据订单中的权利报告平台使用指标以用于计费目的。
* **使用情况图表查找**：当用户打开 [usage graph](/langsmith/view-usage#usage-graph) 时获取每月的计费使用情况。有关返回到您的实例的数据，请参阅[Usage graph](#usage-graph)。
* **合约使用情况查找**：当用户打开 [Contract usage](/langsmith/view-usage#contract-usage) 页面时，获取合约的承诺和使用情况。有关返回到您的实例的数据，请参阅[Contract usage](#contract-usage)。

### 我们收集什么

* 许可证密钥验证请求
* 聚合使用计数（跟踪数、分配的席位、使用中的席位）
* 组织和工作区标识符

### 负载示例

#### 许可证验证

**端点：** `POST beacon.langchain.com/v1/beacon/verify`

**要求：**

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "license": "<YOUR_LICENSE_KEY>"
}
```

**回应：**

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "token": "Valid JWT" //Short-lived JWT token to avoid repeated license checks
}
```

#### 订阅/使用报告

**端点：** `POST beacon.langchain.com/v1/beacon/ingest-traces`

**要求：**

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "license": "<YOUR_LICENSE_KEY>",
  "trace_transactions": [
    {
      "id": "af28dfea-5358-463d-a2dc-37df1da72498",
      "tenant_id": "3a1c2b6f-4430-4b92-8a5b-79b8b567bbc1",
      "session_id": "b26ae531-cdb3-42a5-8bcf-05355199fe27",
      "trace_count": 5,
      "start_insertion_time": "2025-01-06T10:00:00Z",
      "end_insertion_time": "2025-01-06T11:00:00Z",
      "start_interval_time": "2025-01-06T09:00:00Z",
      "end_interval_time": "2025-01-06T10:00:00Z",
      "status": "completed",
      "num_failed_send_attempts": 0,
      "transaction_type": "type1",
      "organization_id": "c5b5f53a-4716-4326-8967-d4f7f7799735"
    }
  ]
}
```

**回应：**

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "inserted_count": 1 //Number of transactions successfully ingested
}
```

#### 使用图

在具有在线许可证的实例上，[usage graph](/langsmith/view-usage#usage-graph) 从此端点读取每月的计费使用情况。 LangSmith 每次用户打开使用图时都会调用它，并且不会缓存响应。

**端点：** `POST beacon.langchain.com/v1/beacon/usage`

**要求：**日期是说明性的。

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "license": "<YOUR_LICENSE_KEY>",
  "starting_on": "2026-11-01T00:00:00+00:00",
  "ending_before": "2026-12-01T00:00:00+00:00",
  "on_current_plan": true
}
```

**回应：**

响应是一个列表，其中每月每个计费指标有一个条目。下表列出了每个条目当前包含的字段。该端点是内部的，因此其字段可以在 LangSmith 版本之间更改。

|领域 |描述 |
| - | - |
| `customer_id` | LangChain 为您的许可证计费客户 ID。 |
| `billable_metric_id`、`billable_metric_name` |条目计数的计费指标。 |
| `start_timestamp`、`end_timestamp` |月初和月末。 |
| `value` |当月使用情况。 |
| `groups` |每个工作区 ID 的使用情况，用于每个工作区计数的指标。 |

该响应涵盖使用您的许可证密钥的每个实例，因此 `groups` 可以包含其他实例的工作区 ID。每个实例仅显示当前用户可以读取的工作区。

#### 合约使用

`ingest-traces` 响应仅确认摄入。 LangChain 将每个实例根据您的许可证密钥报告的使用情况与您的合同条款相结合。 [Contract usage](/langsmith/view-usage#contract-usage) 页面从单独的端点读取组合视图，因此使用相同许可证密钥的每个实例都会显示相同的合同数据。仅当用户打开合约使用页面时，LangSmith才会调用该端点。默认情况下，实例将响应缓存在 Redis 中。一旦缓存的数据五分钟后，下一个页面视图就会显示它并在后台刷新它。缓存数据在一小时后过期。离线（气隙）许可证无法调用此端点，因此合同使用页面在离线模式下没有数据。

**端点：** `POST beacon.langchain.com/v1/beacon/contract-status`

**要求：**

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "license_key": "<YOUR_LICENSE_KEY>"
}
```

**回应：**

响应仅包含合同和计费数据。它不包含跟踪、运行数据或用户信息。下表列出了响应当前包含的字段。该端点是内部的，因此其字段可以在 LangSmith 版本之间更改。|领域 |描述 |
| - | - |
| `type` |合约类型：`prepaid`、`unlimited`、`null`（未找到合约时）。 |
| `contract_name` |有效合约的名称。 |
| `contract_start`、`contract_end` |有效合同的开始和结束日期。 |
| `has_upcoming_contract` |续订合同是否安排在有效合同之后。 |
| `balances` |每个预付承诺或积分一项：`name`、`credit_type`、`balance_type`、`priority`、`commitment`、`used`、`remaining`、`start_date` 和 `end_date`。 |
| `usage` |合同期总计：`total_usage`、`total_credits`、`total_overages`。 |
| `monthly_usage` |每月使用情况，如 `month` (`YYYY-MM`) 和 `amount`，可选的每个产品细分为 `by_product`。 |
| `product_rates` |授权产品，每个产品都带有`name`、`price`和`unit`。 |
| `unlimited_products` |合同上无限使用的产品。 |

## 操作遥测

从版本 **0.11** 开始，LangSmith 部署默认发送操作遥测数据。此遥测可帮助LangChain团队为自托管实例提供主动支持和更快的故障排除。

> [!注意]
>
> 操作遥测与计费遥测**分开。您可以在计费遥测保持活动状态时禁用操作遥测。

### 它的作用* 实现主动支持并更快地排除自托管实例的故障
* 协助性能调整
* 帮助根据实际使用模式确定改进的优先顺序

### 我们收集什么

* **请求元数据**：匿名请求计数、大小和持续时间
* **数据库指标**：查询持续时间、错误率和性能计数器
* **操作跟踪**：高延迟或失败请求的计时和错误信息（这些**不是**客户跟踪 - 它们是有关 LangSmith 实例本身功能的跟踪）
* **日志消息**：仅警告和错误日志消息

> [!注意]
>
> 我们不会收集实际的有效负载内容、数据库记录或任何可以识别您的最终用户或客户的数据。所有遥测数据都与组织和部署相关联，但从未与个人用户标识。我们**不以任何形式收集 PII**（个人身份信息）。

对于 LangChain 保留的每个度量以及与其一起保留的属性，请参阅 [operational telemetry metrics reference](/langsmith/self-host-telemetry-metrics)。

### 如何禁用

您可以通过在 `langsmith_config.yaml` 文件中设置以下值来禁用操作遥测：

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
config:
  telemetry:
    logs: false
    metrics: false
    traces: false
```您还可以通过仅将特定值设置为 `false` 来禁用各个遥测类型。

> [!警告]
>
> 禁用操作遥测会停止导出本节中描述的日志、指标和跟踪。它**不会**禁用计费遥测（许可证验证和订阅/使用报告）。

### 禁用一个数据存储的指标

`queue` 部署收集 PostgreSQL、Redis、ClickHouse 和 SmithDB 指标。要停止发送一个数据存储的指标并保留其余指标，请将其环境变量设置为 `queue.deployment.extraEnv` 中的 `false`。例如，要停止发送 SmithDB 指标：

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
queue:
  deployment:
    extraEnv:
      - name: ENABLE_SMITHDB_METRICS_CRON
        value: "false"
```

|数据存储 |环境变量 |
| - | - |
| PostgreSQL | `ENABLE_POSTGRES_METRICS_CRON` |
| Redis | `ENABLE_REDIS_METRICS_CRON` |
|点击屋 | `ENABLE_CLICKHOUSE_METRICS_CRON` |
|史密斯数据库 | `ENABLE_SMITHDB_METRICS_CRON`（LangSmith v0.18 或更高版本）|

LangSmith 服务不断发送自己的指标。要停止所有指标，请将 `config.telemetry.metrics` 设置为 `false`。

### 负载示例

#### 运营指标

**端点：** `POST beacon.langchain.com/v1/beacon/v1/metrics`

以下简短的请求显示了两个指标。值是说明性的，默认的 OpenTelemetry SDK 资源属性被省略。 LangChain 的收集器会删除[operational telemetry metrics reference](/langsmith/self-host-telemetry-metrics) 中不存在的所有指标和属性，例如下面的 `path` 属性。

**要求：**

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "resourceMetrics": [
    {
      "resource": {
        "attributes": [
          { "key": "env", "value": { "stringValue": "ls_self_hosted" } },
          { "key": "customer.id", "value": { "stringValue": "<CUSTOMER_ID_FROM_LICENSE>" } },
          { "key": "customer.name", "value": { "stringValue": "<CUSTOMER_NAME_FROM_LICENSE>" } }
        ]
      },
      "scopeMetrics": [
        {
          "scope": { "name": "langsmith.self_hosted" },
          "metrics": [
            {
              "name": "self_hosted_langsmith_http_responses_total",
              "description": "Total count of responses by method, path and status codes.",
              "sum": {
                "dataPoints": [
                  {
                    "asInt": "456",
                    "startTimeUnixNano": "1678886400000000000",
                    "timeUnixNano": "1678886460000000000",
                    "attributes": [
                      { "key": "method", "value": { "stringValue": "GET" } },
                      { "key": "path", "value": { "stringValue": "/sessions" } },
                      { "key": "status_code", "value": { "stringValue": "200" } },
                      { "key": "app_name", "value": { "stringValue": "backend" } }
                    ]
                  }
                ],
                "aggregationTemporality": 1,
                "isMonotonic": true
              }
            }
          ]
        },
        {
          "scope": { "name": "self_hosted.postgres" },
          "metrics": [
            {
              "name": "self_hosted_pg_stat_activity_count",
              "description": "Number of connections in this state",
              "gauge": {
                "dataPoints": [
                  {
                    "asDouble": 12,
                    "timeUnixNano": "1678886460000000000",
                    "attributes": [
                      { "key": "state", "value": { "stringValue": "active" } }
                    ]
                  }
                ]
              }
            }
          ]
        }
      ]
    }
  ]
}
```#### 操作痕迹

**端点：** `POST beacon.langchain.com/v1/beacon/v1/traces`

**要求：**

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "resourceSpans": [
    {
      "resource": {
        "attributes": [
          {
            "key": "env",
            "value": {
              "stringValue": "ls_self_hosted"
            }
          },
          {
            "key": "service.name",
            "value": {
              "stringValue": "langsmith_backend"
            }
          }
        ]
      },
      "scopeSpans": [
        {
          "scope": {},
          "spans": [
            {
              "traceId": "71699b6fe85982c7c8995ea3d9c95df2",
              "spanId": "3c191d03fa8be0",
              "parentSpanId": "",
              "name": "receive_request",
              "startTimeUnixNano": "1581452772000000321",
              "endTimeUnixNano": "1581452773000000789",
              "droppedAttributesCount": 1,
              "events": [
                {
                  "timeUnixNano": "1581452773000000123",
                  "name": "parse_request",
                  "attributes": [
                    {
                      "key": "request_size",
                      "value": {
                        "stringValue": "100"
                      }
                    }
                  ],
                  "droppedAttributesCount": 2
                },
                {
                  "timeUnixNano": "1581452773000000123",
                  "name": "event",
                  "droppedAttributesCount": 2
                }
              ],
              "droppedEventsCount": 1,
              "status": {
                "message": "status-cancelled",
                "code": 2
              }
            },
            {
              "traceId": "71699b6fe85982c7c8995ea3d9c95df2",
              "spanId": "0932ksdka12345",
              "parentSpanId": "3c191d03fa8be0",
              "name": "process_request",
              "startTimeUnixNano": "1581452772000000321",
              "endTimeUnixNano": "1581452773000000789",
              "links": [],
              "droppedLinksCount": 3,
              "status": {}
            }
          ]
        }
      ]
    }
  ]
}
```

#### 操作日志消息

我们仅从自托管 LangSmith 实例导出错误日志消息。这使得LangChain团队能够排除应用程序错误，而无需与您的团队来回沟通。

**端点：** `POST beacon.langchain.com/v1/beacon/v1/logs`

**要求：**

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "resourceLogs": [
    {
      "resource": {
        "attributes": [
          {
            "key": "service.name",
            "value": {
              "stringValue": "langsmith_backend"
            }
          }
        ]
      },
      "scopeLogs": [
        {
          "scope": {},
          "logRecords": [
            {
              "timeUnixNano": "1581452773000009875",
              "severityNumber": 13,
              "severityText": "Warning",
              "body": {
                "stringValue": "Database connection pool approaching capacity"
              },
              "attributes": [
                {
                  "key": "component",
                  "value": {
                    "stringValue": "langsmith_backend"
                  }
                },
                {
                  "key": "pool_size",
                  "value": {
                    "intValue": "95"
                  }
                }
              ],
              "droppedAttributesCount": 0,
              "traceId": "08040201000000000000000000000000",
              "spanId": "0102040800000000"
            },
            {
              "timeUnixNano": "1581452773000000789",
              "severityNumber": 17,
              "severityText": "Error",
              "body": {
                "stringValue": "Failed to process trace batch"
              },
              "attributes": [
                {
                  "key": "component",
                  "value": {
                    "stringValue": "langsmith_queue_worker"
                  }
                },
                {
                  "key": "error_type",
                  "value": {
                    "stringValue": "timeout"
                  }
                }
              ],
              "droppedAttributesCount": 0,
              "traceId": "",
              "spanId": ""
            }
          ]
        }
      ]
    }
  ]
}
```

## 使用遥测

使用情况遥测收集 LangSmith 实例的匿名使用指标的快照。这些数据有助于 LangChain 了解平台采用模式并为产品开发决策提供信息。快照还可以包括来自 LangChain 的通知的安全联系人。

> [!注意]
>
> 使用情况遥测**默认启用**并且可以禁用。与计费遥测不同，您可以完全控制这些快照是否发送到LangChain。

### 它的作用

* 定期捕获聚合使用指标
* 提供对功能采用和平台增长的深入了解
* 帮助LangChain根据实际使用情况确定改进和新功能的优先级

### 我们收集什么* **平台指标**：工作区、项目、实验、数据集、评估器和其他平台资源的计数
* **功能使用**：运行规则、注释队列、提示和提示相关活动的计数
* **用户**：过去 30 天内的注册用户总数和活跃 PAT（个人访问令牌）数量
* **时间戳**：快照的时间范围（从/到 UTC 时间戳）
* **安全联系人**：为每个组织配置的电子邮件地址，以及组织和安装标识符

> [!注意]
>
> 所有指标均为 **仅聚合计数**。指标中不包含任何单独的资源数据或标识符。安全联系人电子邮件地址及其关联标识符不是匿名的。

当启用回拨和使用情况报告时，默认情况下会启用联系人报告。离线实例不会发送这些快照。请参阅[Manage security contacts](/langsmith/set-up-hierarchy#manage-security-contacts)更新地址。

### 负载示例

此示例显示没有可选安全联系人报告的使用情况指标。

**端点：** `POST /v1/beacon/usage-snapshot`

**要求：**

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "license_key": "<YOUR_LICENSE_KEY>",
  "from_timestamp": "2026-03-25T02:00:00+00:00",
  "to_timestamp": "2026-03-26T02:00:00+00:00",
  "measures": {
    "workspaces": 12,
    "users": 63,
    "projects": 87,
    "experiments": 34,
    "datasets": 15,
    "evaluators": 8,
    "run_rules": 5,
    "annotation_queues": 3,
    "annotation_queue_items_reviewed_24h": 41,
    "prompts": 22,
    "prompt_commits": 156,
    "prompt_pulls": 1043,
    "active_pats_30d": 47
  }
}
```

### 禁用安全联系人报告要在保持启用使用情况遥测的同时停止发送安全联系人，请将以下内容添加到 Helm 值中的 `commonEnv` 并重新部署：

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
commonEnv:
  - name: PHONE_HOME_SECURITY_CONTACTS_REPORTING_ENABLED
    value: "false"
```

包含联系人报告的下一个使用情况快照会发送一个空列表，以清除该安装之前报告的联系人。没有安装标识符的快照无法清除联系人。如果禁用回拨或使用情况报告，则此设置不会发送任何快照，并且之前报告的联系人也不会被清除。此设置不会从本地组织设置中删除联系人。

### 如何禁用

您可以通过在部署配置中设置以下环境变量来禁用使用遥测：

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
PHONE_HOME_USAGE_REPORTING_ENABLED: false
```

将此添加到 Helm 配置的 `commonEnv` 部分，以永久禁用使用情况遥测报告。

禁用使用情况遥测会停止所有使用情况快照，因此 LangChain 会保留您的安装已报告的所有安全联系人。要同时清除这些联系人：

1. [Disable security contact reporting](#disable-security-contact-reporting)。
2. 等待下一个每日使用情况快照（默认为 02:00 UTC），该快照会发送一个空的联系人列表。
3. 将`PHONE_HOME_USAGE_REPORTING_ENABLED`设置为`false`。> [!警告]
>
> 禁用使用遥测不会影响计费或操作遥测。许可证验证和订阅/使用报告将继续正常运行。

## 型号价格同步

LangSmith v0.18 或更高版本上的自托管实例每小时从信标中提取 LangChain 的默认型号价格。如果没有同步，新的和更改的模型价格将仅在 LangSmith 版本中到达您的实例。 [Cost tracking](/langsmith/cost-tracking) 使用这些价格根据代币数量计算 LLM 成本。

同步仅在具有在线许可证的实例上运行。离线（气隙）实例接收版本中的模型价格。

### 它的作用

实例将返回的价格写入其模型定价表，作为适用于每个工作区的默认值。它会跳过已经存在且未更改的价格。如果信标无法访问，实例将保持当前价格并在下一小时重试。

### 如何禁用

将`queue.deployment.extraEnv`中的`ENABLE_MODEL_PRICE_SYNC_CRON`设置为`false`：

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
queue:
  deployment:
    extraEnv:
      - name: ENABLE_MODEL_PRICE_SYNC_CRON
        value: "false"
```

禁用同步后，您的实例仍会收到每个版本中的默认型号价格。

### 负载示例

**端点：** `POST beacon.langchain.com/v1/beacon/model-prices`

**要求：**

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "license_key": "<YOUR_LICENSE_KEY>",
  "supports_token_thresholds": true
}
```

**回应：**响应是一个带有 `items` 价格列表和始终为 `null` 的 `next_cursor` 的对象。价格是LangChain的默认价格，对每个客户都是一样的。下表列出了每个价格当前包含的字段。该端点是内部的，因此其字段可以在 LangSmith 版本之间更改。

|领域 |描述 |
| - | - |
| `name` |型号名称。 |
| `provider` |模型提供者。 |
| `match_path`、`match_pattern` |在运行中 LangSmith 查找模型名称及其匹配的模式。 |
| `prompt_cost`、`completion_cost` |每个输入和输出令牌的价格，以十进制字符串表示。 |
| `prompt_cost_details`、`completion_cost_details` |每个代币类型的价格细分，例如缓存的代币。 |
| `start_time` |价格适用的日期。 |
| `prompt_tokens_above` |输入代币阈值，高于该阈值则适用分级价格。 |
| `priority_order` | LangSmith 评估与相同型号匹配的价格的顺序。 |

## 引擎的 GitHub

当您[connect GitHub to Engine](/langsmith/engine-self-hosted-github)时，允许从LangSmith服务和沙箱主机到您的GitHub实例的出站HTTPS。 GitHub 还必须到达 LangSmith 的 webhook URL，以便在合并后自动 PR 链接和问题完成。这些连接与模型提供者的访问是分开的。所需主机、连接方向和私网配置请参见[Engine's GitHub network requirements](/langsmith/engine-self-hosted-github#allow-network-access)。

## LangSmith 发动机智能

[Engine](/langsmith/engine-self-hosted) 向 LangSmith Intelligence (LSI) 报告使用情况，后者也可以运行其模型。如果您使用自己的模型提供程序，LSI 仅接收使用情况元数据。 [Air-gapped installations](/langsmith/engine-self-hosted#air-gapped-installations) 不连接LSI。

允许出站 HTTPS 到在 `engine.intelligenceBaseUrl` 中为您的 [model-provider choice](/langsmith/engine-self-hosted#choose-how-engine-runs-its-models) 配置的端点：

* **LangSmith 智力：** `beacon.aws.langchain.com`。要将此流量保留在专用网络上，[connect with AWS PrivateLink](/langsmith/engine-self-hosted-model-providers#connect-with-aws-privatelink)。
* **您自己的模型提供商：** `beacon.langchain.com`，此页面已经需要的同一主机，用于使用情况报告。还允许到每个提供商的 API 端点的出站 HTTPS。

> [!警告]
>
> 将每个目的地添加为特定的允许列表条目，而不是打开常规出站访问。对 LangSmith Intelligence 的请求使用在 LangSmith 许可证验证期间获得的短期许可证 JWT 进行身份验证。

### 它的作用

* **当组织选择 LangSmith 智能时，运行引擎的模型**。
* **记录引擎的使用情况**以进行计费，无论引擎以哪种方式运行其模型。

### 我们收集什么当 Engine 运行在LangSmith Intelligence 上时，每个请求都可能携带 Engine 完成其工作所需的跟踪内容、源代码和中间输出。 LangSmith 智能不会保留提示体或完成体。当引擎在您自己的模型提供程序上运行时，LangSmith Intelligence 仅接收使用元数据。

LangSmith Intelligence 保留以下元数据用于使用归因和计费：

* 用于归因使用情况的帐户、工作区和项目标识符。
* 用于计费的模型和令牌使用元数据。

有关完整的数据流和模型提供商承诺，请参阅[Engine on Self-hosted](/langsmith/engine-self-hosted)。

> [!注意]
>
> 离线（气隙）自托管可以在您自己的模型提供商上运行引擎。参见[Air-gapped installations](/langsmith/engine-self-hosted#air-gapped-installations)。

## 我们的承诺以下承诺适用于本页所述的计费、操作和使用遥测。 LangChain 不会在该遥测数据中存储除上述安全联系人电子邮件地址之外的敏感信息，也不会与第三方共享遥测数据。日志消息被过滤为仅包含错误严重性级别，并且我们不会捕获可能包含敏感应用程序数据的日志消息。引擎对LangSmith智能的使用是[Engine on Self-hosted](/langsmith/engine-self-hosted)中描述的单独数据流。如果您对发送的数据有任何疑问，请禁用可选遥测或[contact our sales team](https://www.langchain.com/contact-sales)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-host-egress.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。