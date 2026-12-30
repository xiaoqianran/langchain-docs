<!-- langchain-docs: Collect feedback with presigned URLs | https://docs.langchain.com/langsmith/presigned-feedback-tokens -->

# Collect feedback with presigned URLs

Use presigned feedback tokens to collect user feedback from client-side applications without exposing your LangSmith API key.

Presigned feedback tokens let you collect [feedback](/langsmith/observability-concepts#feedback) from client-side applications (browsers, mobile apps, etc.) without exposing your [LangSmith API key](/langsmith/create-account-api-key). Each token generates a URL scoped to a specific [run](/langsmith/observability-concepts#runs) and feedback key. Clients submit feedback by calling that URL directly with no authentication required.

This is useful when:

* Your frontend collects thumbs up/down or star ratings from end users.
* You want to embed feedback links in emails, Slack messages, or other external channels.
* You need to decouple feedback collection from your backend.

> [!NOTE]
>
> If you are using [Agent Server](/langsmith/agent-server), presigned feedback URLs are generated automatically when you include `feedback_keys` in the run request. For that workflow, refer to [Collect user feedback for Agent Server runs](/langsmith/agent-server-feedback).

## Create a presigned feedback token

Use [`create_presigned_feedback_token()`](https://reference.langchain.com/python/langsmith/client/Client/create_presigned_feedback_token) / [`createPresignedFeedbackToken`](https://reference.langchain.com/javascript/classes/langsmith.client.Client.html#createpresignedfeedbacktoken) to generate a token for a specific run and feedback key. The returned object includes a `url` that clients can call to submit feedback.

Passing the project ID (`session_id`), as in the following examples, requires `langsmith>=0.18.4` (Python) or `langsmith>=0.16.3` (TypeScript). Self-hosted LangSmith requires v0.19 or later. Earlier versions ignore the project ID.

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

### Pass the project ID and start time

`session_id` / `sessionId` is the UUID of the project that contains the run. LangSmith uses it to find the run when a client submits feedback. If you do not have the UUID, look it up by project name with `client.read_project()` / `client.readProject()`.

The project ID is optional, but the SDK logs a warning when you omit it. Without it, submitting feedback more than a few hours after the run can fail with HTTP 501 after the [SmithDB migration](/langsmith/smithdb-sdk-migration-feedback#feedback-create). You cannot add a project ID to an existing token, so create a new token instead.

Also pass the run's start time as `start_time` / `startTime`. LangSmith uses it to find the run faster, and in some cases cannot find the run without it.

### Set token expiration

Tokens expire after 3 hours by default. Pass `expiration` to customize this with either a `timedelta` (relative) or a `datetime` (absolute):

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

### Constrain feedback values

Pass `feedback_config` to restrict what values clients can submit. This is useful for enforcing a specific feedback schema (e.g., thumbs up/down, 1–5 stars, or categorical labels):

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

### Create tokens in batch (Python only)

Use `create_presigned_feedback_tokens` (plural) to generate tokens for multiple feedback keys in a single call:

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

## Submit feedback with a presigned URL

Once you have a presigned URL, your frontend code or email client submits feedback by sending a `POST` or `GET` request to it. The URL does not require an API key or authentication because the token provides the authorization.

Presigned URL feedback extends a base-retention trace to extended retention by default. There is no per-request opt-out parameter for presigned URLs. If [extended retention is disabled for the organization or the workspace](/langsmith/data-purging-compliance#disable-extended-trace-retention), feedback still works without extending retention. For the full retention model, see [data retention auto-upgrades](/langsmith/usage-and-billing#data-retention-auto-upgrades).

### POST request

Use `POST` from your frontend when a user interacts with a feedback control (e.g., clicking a thumbs up button). `POST` supports `score`, `value`, `comment`, `correction`, and `metadata` fields.

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl --request POST \
  --url "https://api.smith.langchain.com/api/v1/feedback/tokens/<token_id>" \
  --header "Content-Type: application/json" \
  --data '{
    "score": 1,
    "comment": "This response was helpful!"
  }'
```

### GET request

Use `GET` when embedding a feedback link in an email or Slack message. The user's click triggers the request. `GET` supports `score`, `value`, `comment`, and `correction` as query parameters. `metadata` is not supported with `GET`.

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl --request GET \
  --url "https://api.smith.langchain.com/api/v1/feedback/tokens/<token_id>?score=1&comment=This%20response%20was%20helpful!"
```

### Submit feedback using the SDK

You can also submit feedback from a presigned token using the SDK, which is useful for server-side workflows where you received a token URL from another service.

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

## List existing tokens

Retrieve all presigned feedback tokens for a run using `list_presigned_feedback_tokens` / `listPresignedFeedbackTokens`.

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

## Related

* [Reference guide on feedback data format](/langsmith/feedback-data-format)
* [Log feedback using the SDK](/langsmith/attach-user-feedback)

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/presigned-feedback-tokens.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).