<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Collect feedback with presigned URLs | https://docs.langchain.com/langsmith/presigned-feedback-tokens -->

# 使用预先签名的 URL 收集反馈

使用预签名的反馈令牌从客户端应用程序收集用户反馈，而无需暴露您的 LangSmith API 密钥。

预签名的反馈令牌可让您从客户端应用程序（浏览器、移动应用程序等）收集[feedback](/langsmith/observability-concepts#feedback)，而无需暴露您的[LangSmith API key](/langsmith/create-account-api-key)。每个令牌都会生成一个范围为特定 [run](/langsmith/observability-concepts#runs) 的 URL 和反馈密钥。客户端通过直接调用该 URL 来提交反馈，无需身份验证。

这在以下情况下很有用：

* 您的前端收集最终用户的赞成/反对或星级评级。
* 您想要在电子邮件、Slack 消息或其他外部渠道中嵌入反馈链接。
* 您需要将反馈收集与后端分离。

> [!注意]
>
> 如果您使用 [Agent Server](/langsmith/agent-server)，则当您在运行请求中包含 `feedback_keys` 时，会自动生成预签名反馈 URL。对于该工作流程，请参阅[Collect user feedback for Agent Server runs](/langsmith/agent-server-feedback)。

## 创建一个预签名的反馈令牌

使用 [⟦T14⟧](https://reference.langchain.com/python/langsmith/client/Client/create_presigned_feedback_token) / [⟦T15⟧](https://reference.langchain.com/javascript/classes/langsmith.client.Client.html#createpresignedfeedbacktoken) 为特定运行和反馈密钥生成令牌。返回的对象包括一个`url`，客户端可以调用它来提交反馈。传递项目 ID (`session_id`)（如以下示例所示）需要 `langsmith>=0.18.4` (Python) 或 `langsmith>=0.16.3` (TypeScript)。自托管 LangSmith 需要 v0.19 或更高版本。早期版本忽略项目 ID。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from datetime import datetime

from langsmith import Client

client = Client()
run_id = "<run_id>"
session_id = "<session_id>"
start_time = datetime.fromisoformat("2026-12-29T12:00:00+00:00")

token = client.create_presigned_feedback_token(
    run_id,
    feedback_key="user_score",
    session_id=session_id,
    start_time=start_time,
)

print(token.url)
# https://api.smith.langchain.com/api/v1/feedback/tokens/<token_id>
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Client } from "langsmith";

const client = new Client();
let runId = "<run_id>";
let sessionId = "<session_id>";
let startTime = "2026-12-29T12:00:00Z";

const token = await client.createPresignedFeedbackToken(runId, "user_score", {
  sessionId,
  startTime,
});

console.log(token.url);
// https://api.smith.langchain.com/api/v1/feedback/tokens/<token_id>
```

### 传递项目ID和开始时间

`session_id` / `sessionId` 是包含运行的项目的 UUID。当客户提交反馈时，LangSmith 使用它来查找运行。如果您没有 UUID，请使用 `client.read_project()` / `client.readProject()` 按项目名称查找。

项目 ID 是可选的，但如果省略，SDK 会记录警告。如果没有它，在运行后几个小时内提交反馈可能会失败，并在[SmithDB migration](/langsmith/smithdb-sdk-migration-feedback#feedback-create)之后出现 HTTP 501。您无法将项目 ID 添加到现有令牌，因此请创建一个新令牌。

还将运行的开始时间传递为​​ `start_time` / `startTime`。 LangSmith 使用它可以更快地找到运行，并且在某些情况下没有它就无法找到运行。

### 设置令牌过期时间

默认情况下，令牌会在 3 小时后过期。传递 `expiration` 以使用 `timedelta`（相对）或 `datetime`（绝对）进行自定义：

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from datetime import datetime, timedelta

from langsmith import Client

client = Client()
run_id = "<run_id>"
session_id = "<session_id>"
start_time = datetime.fromisoformat("2026-12-29T12:00:00+00:00")

token = client.create_presigned_feedback_token(
    run_id,
    feedback_key="user_score",
    session_id=session_id,
    start_time=start_time,
    expiration=timedelta(hours=24),
)
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Client } from "langsmith";

const client = new Client();
let runId = "<run_id>";
let sessionId = "<session_id>";
let startTime = "2026-12-29T12:00:00Z";

const token = await client.createPresignedFeedbackToken(runId, "user_score", {
  sessionId,
  startTime,
  expiration: { hours: 24 },
});
```

### 约束反馈值通过 `feedback_config` 来限制客户端可以提交的值。这对于执行特定的反馈模式非常有用（例如，赞成/反对、1-5 颗星或分类标签）：

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from datetime import datetime

from langsmith import Client

client = Client()
run_id = "<run_id>"
session_id = "<session_id>"
start_time = datetime.fromisoformat("2026-12-29T12:00:00+00:00")

token = client.create_presigned_feedback_token(
    run_id,
    feedback_key="user_score",
    session_id=session_id,
    start_time=start_time,
    feedback_config={
        "type": "continuous",
        "min": 0,
        "max": 1,
    },
)
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Client } from "langsmith";

const client = new Client();
let runId = "<run_id>";
let sessionId = "<session_id>";
let startTime = "2026-12-29T12:00:00Z";

const token = await client.createPresignedFeedbackToken(runId, "user_score", {
  sessionId,
  startTime,
  feedbackConfig: {
    type: "continuous",
    min: 0,
    max: 1,
  },
});
```

### 批量创建令牌（仅限Python）

使用 `create_presigned_feedback_tokens`（复数）在一次调用中为多个反馈键生成令牌：

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from datetime import datetime

from langsmith import Client

client = Client()
run_id = "<run_id>"
session_id = "<session_id>"
start_time = datetime.fromisoformat("2026-12-29T12:00:00+00:00")

tokens = client.create_presigned_feedback_tokens(
    run_id,
    feedback_keys=["thumbs_up", "thumbs_down"],
    session_id=session_id,
    start_time=start_time,
)

for token in tokens:
    print(f"{token.id}: {token.url}")
```

## 使用预先签名的 URL 提交反馈

一旦您拥有预签名的 URL，您的前端代码或电子邮件客户端就会通过向其发送 `POST` 或 `GET` 请求来提交反馈。 URL 不需要 API 密钥或身份验证，因为令牌提供授权。

默认情况下，预签名 URL 反馈将基本保留跟踪扩展到扩展保留。预签名 URL 没有每个请求的退出参数。如果[extended retention is disabled for the organization or the workspace](/langsmith/data-purging-compliance#disable-extended-trace-retention)，反馈仍然有效，但不会延长保留时间。对于完全保留模型，请参阅[data retention auto-upgrades](/langsmith/usage-and-billing#data-retention-auto-upgrades)。

### POST 请求

当用户与反馈控件交互时（例如，单击竖起大拇指按钮），请在前端使用`POST`。 `POST`支持`score`、`value`、`comment`、`correction`和`metadata`字段。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl --request POST \
  --url "https://api.smith.langchain.com/api/v1/feedback/tokens/<token_id>" \
  --header "Content-Type: application/json" \
  --data '{
    "score": 1,
    "comment": "This response was helpful!"
  }'
```

### 获取请求在电子邮件或 Slack 消息中嵌入反馈链接时使用 `GET`。用户的点击触发请求。 `GET` 支持`score`、`value`、`comment`、`correction` 作为查询参数。 `GET` 不支持`metadata`。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl --request GET \
  --url "https://api.smith.langchain.com/api/v1/feedback/tokens/<token_id>?score=1&comment=This%20response%20was%20helpful!"
```

### 使用 SDK 提交反馈

您还可以使用 SDK 提交来自预签名令牌的反馈，这对于您从其他服务接收令牌 URL 的服务器端工作流程非常有用。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith import Client

client = Client()

client.create_feedback_from_token(
    "<token_or_url>",
    score=1,
    comment="This response was helpful!",
)
```

```typescript TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
// Use a direct HTTP request to the presigned URL
await fetch(tokenUrl, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    score: 1,
    comment: "This response was helpful!",
  }),
});
```

## 列出现有代币

使用 `list_presigned_feedback_tokens` / `listPresignedFeedbackTokens` 检索运行的所有预签名反馈令牌。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith import Client

client = Client()

run_id = "<run_id>"

for token in client.list_presigned_feedback_tokens(run_id):
    print(f"ID: {token.id}, URL: {token.url}, Expires: {token.expires_at}")
```

```typescript TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Client } from "langsmith";

const client = new Client();

const runId = "<run_id>";

for await (const token of client.listPresignedFeedbackTokens(runId)) {
  console.log(`URL: ${token.url}, Expires: ${token.expires_at}`);
}
```

## 相关

* [Reference guide on feedback data format](/langsmith/feedback-data-format)
* [Log feedback using the SDK](/langsmith/attach-user-feedback)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/presigned-feedback-tokens.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。