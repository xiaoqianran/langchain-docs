<!-- langchain-docs: Use raven-1 on Vercel AI Gateway | https://docs.langchain.com/langsmith/trajectory-model-vercel -->

# Use raven-1 on Vercel AI Gateway

Call raven-1, LangChain's trajectory model, through Vercel AI Gateway with a Vercel API key and no LangSmith account.

**raven-1** is LangChain's trajectory model. Given an agent [trajectory](/langsmith/observability-concepts#trajectories) and typed questions, it returns an answer to each question, with evidence quoted from the trajectory. You can call raven-1 on [Vercel AI Gateway](https://vercel.com/ai-gateway/models/langchain/raven-1) with a Vercel API key, without a LangSmith account. raven-1 accepts the [LangSmith trajectory format](#langsmith-trajectory-format) and four other formats: OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, and ATIF.

To call raven-1 with your LangSmith account instead, see [Use raven-1 on LLM Gateway](/langsmith/trajectory-model-llm-gateway). To evaluate threads stored in LangSmith without writing code, see [trajectory model evaluators](/langsmith/online-evaluations-trajectory-model).

> [!NOTE]
>
> raven-1 is in **[beta](/langsmith/release-stages)**. raven-1 is free until January 1, 2027, 00:00 UTC. From January 1, 2027, 00:00 UTC until February 1, 2027, 00:00 UTC, raven-1 is 25% off on both per-request fees and input token charges.

## Before you begin

You need a [Vercel](https://vercel.com) account and a [Vercel AI Gateway API key](https://vercel.com/docs/ai-gateway/authentication-and-byok/api-keys#create-a-key), set as `AI_GATEWAY_API_KEY` to run the examples. On Vercel deployments, you can use [OIDC authentication](https://vercel.com/docs/ai-gateway/authentication-and-byok/oidc) instead. Vercel bills raven-1 usage through AI Gateway to your Vercel team, not to LangSmith.

## Send a request

Vercel AI Gateway serves raven-1 through its [OpenAI-compatible Decisions API](https://vercel.com/docs/ai-gateway/sdks-and-apis/openai-decisions). Send `model`, `input`, and `questions` to the `https://ai-gateway.vercel.sh/v1/decisions` endpoint, with `langchain/raven-1` as the model, the trajectory in `input`, and your questions in `questions`. To send a trajectory as JSON, put it in the `data` field of a single `input_json` part in a user message, as shown below.

Vercel passes the trajectory in `input_json.data` to raven-1 unchanged. The trajectory format is independent of the endpoint. For details on each format, see [Supported trajectory formats](#supported-trajectory-formats).

The following request asks raven-1 a question about a trajectory in the LangSmith trajectory format. Set `AI_GATEWAY_API_KEY` to your Vercel AI Gateway API key. The Python example uses the `requests` package, and the TypeScript example uses the built-in `fetch`:

```bash cURL theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl https://ai-gateway.vercel.sh/v1/decisions \
  -H "Authorization: Bearer $AI_GATEWAY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "langchain/raven-1",
    "input": [
      {
        "role": "user",
        "content": [
          {
            "type": "input_json",
            "data": [
              {"role": "human", "content": "Book a flight to Lisbon on Friday."},
              {"role": "ai", "content": [{"type": "tool_call", "id": "call_1", "name": "search_flights", "args": {"destination": "LIS"}}]},
              {"role": "tool", "name": "search_flights", "tool_call_id": "call_1", "content": "No seats available on Friday."},
              {"role": "ai", "content": "There are no seats available on that flight."}
            ]
          }
        ]
      }
    ],
    "questions": [
      {"type": "predicate", "name": "flight_found", "instructions": "Did the agent find an available flight?"}
    ]
  }'
```

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import os

import requests

response = requests.post(
    "https://ai-gateway.vercel.sh/v1/decisions",
    headers={
        "Authorization": f"Bearer {os.environ['AI_GATEWAY_API_KEY']}",
    },
    json={
        "model": "langchain/raven-1",
        "input": [
            {
                "role": "user",
                "content": [
                    {
                        "type": "input_json",
                        "data": [
                            {"role": "human", "content": "Book a flight to Lisbon on Friday."},
                            {
                                "role": "ai",
                                "content": [
                                    {
                                        "type": "tool_call",
                                        "id": "call_1",
                                        "name": "search_flights",
                                        "args": {"destination": "LIS"},
                                    }
                                ],
                            },
                            {
                                "role": "tool",
                                "name": "search_flights",
                                "tool_call_id": "call_1",
                                "content": "No seats available on Friday.",
                            },
                            {"role": "ai", "content": "There are no seats available on that flight."},
                        ],
                    }
                ],
            }
        ],
        "questions": [
            {
                "type": "predicate",
                "name": "flight_found",
                "instructions": "Did the agent find an available flight?",
            },
        ],
    },
)
response.raise_for_status()
print(response.json()["answers"])
```

```typescript TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const response = await fetch("https://ai-gateway.vercel.sh/v1/decisions", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.AI_GATEWAY_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "langchain/raven-1",
    input: [
      {
        role: "user",
        content: [
          {
            type: "input_json",
            data: [
              { role: "human", content: "Book a flight to Lisbon on Friday." },
              {
                role: "ai",
                content: [
                  {
                    type: "tool_call",
                    id: "call_1",
                    name: "search_flights",
                    args: { destination: "LIS" },
                  },
                ],
              },
              {
                role: "tool",
                name: "search_flights",
                tool_call_id: "call_1",
                content: "No seats available on Friday.",
              },
              { role: "ai", content: "There are no seats available on that flight." },
            ],
          },
        ],
      },
    ],
    questions: [
      {
        type: "predicate",
        name: "flight_found",
        instructions: "Did the agent find an available flight?",
      },
    ],
  }),
});
if (!response.ok) throw new Error(`${response.status}: ${await response.text()}`);
const result = await response.json();
console.log(JSON.stringify(result.answers, null, 2));
```

## Write questions

Each question requires a `type` and `instructions` that tell the model what to check. Use the optional `name` to identify the answer.

| Type | Use it to | Additional request fields |
| - | - | - |
| `predicate` | Ask a yes/no question. | None. |
| `choice` | Select one option. | `choices`: A list of options, each with a `value` and an optional `description`. |
| `score` | Rate the input on an ordered scale. | `levels`: A list from lowest to highest, each with a `label` and an optional `description`. |

For examples of each type, see [Vercel's question types](https://vercel.com/docs/ai-gateway/sdks-and-apis/openai-decisions#questions).

## Read the response

The response holds an `answers` array in question order. Each answer carries its question's `type` and `name`:

* **`predicate`**: `probability`, the likelihood that the answer is yes.
* **`choice`**: `choice`, the most probable option, with `confidence` and the `probabilities` of each option.
* **`score`**: `score`, the probability-weighted average of the level indexes, with `confidence` and the `probabilities` of each level.

When raven-1 returns evidence, Vercel passes it through unchanged in `provider_metadata.langchain.evidence`, keyed by question name. For example, look up evidence for `flight_found` at `provider_metadata.langchain.evidence.flight_found`. Each passage quotes the trajectory and has the following fields:

* **`text`**: The quoted excerpt.
* **`score`**: The passage's evidence score. Higher scores mean stronger evidence.
* **`start`** and **`end`**: Offsets into the text raven-1 read, not into the original trajectory. To find the passage in your input, use `sources`.
* **`sources`**: The locations of the excerpt in the trajectory you sent in `input_json.data`. For every format except the LangSmith trajectory format, each source has a `path` into the trajectory as you sent it. Sources for the [LangSmith trajectory format](#langsmith-trajectory-format) use `message` and `block` instead.

The response also reports the answering model, token `usage`, and AI Gateway routing and cost metadata under `provider_metadata.gateway`. For the full schema, see Vercel's [response format reference](https://vercel.com/docs/ai-gateway/sdks-and-apis/openai-decisions#response-format).

In the format reference below, `state` is the value you send in `input_json.data`.

## Supported trajectory formats

raven-1 detects the format from the shape of `state`, as described in [Format detection](#format-detection). It then converts the trajectory to the LangSmith trajectory format before reading it.

| Format | Send `state` as | Evidence source fields |
| - | - | - |
| [LangSmith trajectory format](#langsmith-trajectory-format) | A list of messages, or an object with `messages` | `message` and `block` |
| [OpenAI Chat Completions](#openai-chat-completions) | A list of messages, or a request body with `messages` | `path` |
| [OpenAI Responses](#openai-responses) | A list of input items, or a request body with `input` | `path` |
| [Anthropic Messages](#anthropic-messages) | A list of messages, or a request body with `messages` | `path` |
| [ATIF](#atif) | An object with `steps` | `path` |

### LangSmith trajectory format

Trajectory model evaluators send each thread's trajectory to raven-1 in this format. To use it in a direct call, send `state` as a list of messages or as an object with a `messages` list. raven-1 ignores the object's other fields.

Each message takes the following fields. Other fields are ignored.

* **`role`**: `human`, `ai`, `system`, `tool`, or `unknown`. Required.
* **`content`**: A string, or a list of content blocks. Required.
* **`name`**: On a tool message, the tool that produced it.
* **`id`**: The provider's message ID, when recorded.
* **`tool_call_id`**: On a tool message, the `id` of the `tool_call` block it answers.

raven-1 reads the following content blocks:

* **`text`**: Its `text`.
* **`reasoning`**: Its `reasoning`, or `text` when `reasoning` is absent, shown as the agent's reasoning.
* **`tool_call`** and **`invalid_tool_call`**: Its `name` and `args`.
* **`image`**: Replaced with the text `[image]` in `human` and `tool` messages. Images in `ai` messages are dropped.

Other blocks, including `audio`, `video`, and `file`, are not shown. Messages with the `unknown` role are not shown. A `text` or `reasoning` value that is not a string is rejected with a `422`.

Evidence sources give the `message` index and the `block` index, which is `null` for string content. A source inside a tool call also gives the `path` of the field it quotes within the block, such as `["args", "destination"]`. Unlike the other formats, this `path` is relative to the block, not to `state`. Text and reasoning sources include `start` and `end` offsets into the original string.

### OpenAI Chat Completions

Send the `messages` list of a Chat Completions request, or the full request body. Fields other than `messages`, such as `model` and `tools`, are ignored.

| Role | Fields read | Read as |
| - | - | - |
| `system`, `developer` | `content`, as a string or `text` parts | System message |
| `user` | `content`, as a string or `text`, `image_url`, `input_audio`, and `file` parts | User message |
| `assistant` | `content` (a string, or `text` and `refusal` parts), `refusal`, `tool_calls` (`function` and `custom`), `function_call`, and `audio` | Agent message |
| `tool` | `content` and `tool_call_id`, which is required | Tool result |
| `function` | `content` and `name` | Tool result |

The model reads each media part as a short text placeholder instead of its content:

* **Image URL**: `[image: https://example.com/a.png]`. A URL longer than 30 characters is cut and ends in `…`.
* **Base64 image**: Its type and size, such as `[image: image/png, 82 KB base64 omitted]`.
* **Audio**: Its format and size, such as `[audio: mp3, 9 KB base64 omitted]`.
* **File**: Its `filename` and `file_id`, plus type and size for inline data, such as `[file: report.pdf]`.
* **Assistant audio reply**: Its `transcript`, or `[audio reply]` without one.

A tool call's `arguments` are parsed as JSON when they encode an object. Evidence source paths start with the message index, such as `[3, "content"]` or `[1, "content", 0, "text"]`, with `"messages"` first when `state` is a request body. A source in a tool call points at the call's `name` or `arguments`, such as `[2, "tool_calls", 0, "function", "arguments"]`, with offsets into the `arguments` string as sent. A media placeholder's source points at its part, such as `[0, "content", 1]`, without offsets. String `content` that looks like JSON is read as literal text.

If you are starting from LangChain message objects, convert them first with `convert_to_openai_messages`. LangChain's native dump format uses `type` instead of `role` and is rejected with a `422`.

### OpenAI Responses

Send a list of input items, or an object with `input` and optional `instructions`, such as a full request body. A string `input` is read as one user message. History from the OpenAI Agents SDK for JavaScript (`result.history`) is also accepted, including `function_call_result` items and `callId` in place of `call_id`.

| Item | Fields read | Read as |
| - | - | - |
| Top-level `instructions` | The string | System message |
| `message`, or an item with only `role` and `content` | `role` (`user`, `assistant`, `system`, or `developer`) and `content`, as a string or `input_text`, `output_text`, `text`, and `refusal` parts | User, agent, or system message |
| `reasoning` | The `text` of each `summary` and `content` entry | Agent reasoning |
| `function_call` | `call_id`, `name`, and `arguments` | Tool call |
| `custom_tool_call` | `call_id`, `name`, and `input` | Tool call |
| `function_call_output`, `function_call_result`, `custom_tool_call_output` | `call_id` and `output` | Tool result |
| Any other item, such as `web_search_call` | `type` | Agent message showing the type, such as `[web_search_call]` |

Encrypted reasoning content is not read. Other content parts, such as `input_image` and `input_file`, are replaced with their type, such as `[input_image]`. Evidence source paths start with the item index, such as `[4, "output"]`, with `"input"` first when `state` is an object, such as `["input", 4, "output"]`. A source in `instructions` has the path `["instructions"]`, and a source in a string `input` has `["input"]`. Offsets into a call's `arguments` count characters in the string as sent.

### Anthropic Messages

Send the `messages` of an Anthropic Messages request as a list, or an object with `messages` and optional `system`, such as the full request body.

| Field or block | Read as |
| - | - |
| Top-level `system`, as a string or `text` blocks | System message |
| `user` and `assistant` messages, with `content` as a string or blocks | User and agent messages |
| `text` | Text |
| `thinking` | Agent reasoning |
| `tool_use`, with `id`, `name`, and `input` | Tool call |
| `tool_result`, with `tool_use_id` and `content` as a string or blocks | Its own tool result message, not a new user turn |
| Any other block, such as `image`, `document`, or `redacted_thinking` | Its type, such as `[image]` |

Evidence source paths start with the message index, such as `[2, "content", 0, "content"]`, with `"messages"` first when `state` is an object. A source in a string system prompt has the path `["system"]`, and a source in a system text block has a path such as `["system", 0, "text"]`. A non-string tool argument, such as a number in a `tool_use` block's `input`, is cited by path alone, without offsets.

### ATIF

Send a Harbor [Agent Trajectory Interchange Format](https://github.com/harbor-framework/harbor/blob/main/rfcs/0001-trajectory-format.md) (ATIF) export, such as a `trajectory.json`, as `state`.

| Step field | Read as |
| - | - |
| `source` (`system`, `user`, or `agent`) | The message's role |
| `reasoning_content` | Reasoning |
| `message`, as a string or `text`, `image`, and `audio` parts | Text, with images and audio replaced with `[image]` and `[audio]` |
| `tool_calls`, each with `tool_call_id`, `function_name`, and `arguments` as an object | Tool calls. `null` means the step made none. |
| `observation.results`, each with `source_call_id` and `content` | One tool result message per result |

Each step becomes one message, followed by one tool message per observation result. Other fields, such as metrics, `extra`, and nested subagent trajectories, are ignored, so subagent trajectories are not analyzed. Evidence source paths start with `"steps"` and the step index, such as `["steps", 1, "observation", "results", 0, "content"]`. A non-string tool argument is cited by path alone, without offsets.

## Format detection

raven-1 checks the shape of `state` in the following order and uses the first match:

1. **ATIF**: An object with `steps` and no `messages`.
2. **LangSmith trajectory format**: Any message has a `human`, `ai`, or `unknown` role.
3. **Anthropic Messages**: An object with a top-level `system` whose messages all have the `user` or `assistant` role. A content block that only Anthropic uses also matches: `tool_use`, `tool_result`, `thinking`, `redacted_thinking`, `document`, `search_result`, `container_upload`, `compaction`, any other `*_tool_use` or `*_tool_result` block, an `image` block with a `source`, or a `text` block in a message whose `type` is `message`. A list that contains a Responses-only item, such as `function_call`, skips this check.
4. **OpenAI Responses**: An object with `input` and no `messages`. An item type that only Responses uses also matches: `message`, `reasoning`, `function_call`, `function_call_output`, `function_call_result`, `custom_tool_call`, or `custom_tool_call_output`. A content part that only Responses uses also matches: `input_text`, `output_text`, `input_image`, or `input_file`.
5. **OpenAI Chat Completions**: Anything else.

A plain-text conversation of `user` and `assistant` messages matches no specific format, so it is read as Chat Completions. An Anthropic or Responses conversation of plain text is analyzed the same way.

A request fails with a `422` in the following cases:

* **Not a trajectory**: `state` is a bare string.
* **Nothing to analyze**: The trajectory has no content raven-1 can read, such as only a Responses `reasoning` item without a summary.
* **Mixed formats**: `state` mixes formats, such as a Responses `input_text` part in an Anthropic conversation or Chat Completions `tool_calls` on a Responses message. raven-1 rejects the request rather than silently dropping the mismatched block or field.
* **Invalid message**: A message does not match its format, such as a Chat Completions `tool` message without `tool_call_id`.

The error's `detail` starts with the acceptance rule for every format, then lists up to 10 failures, each with its location in `state`.

## Limits

* **Questions**: 1 to 10 per request, and at most 500 tokens per question, including its instructions and criteria. Requests past either limit are rejected.
* **Choice options**: raven-1 accepts up to 16 options per `choice` question.
* **Trajectory length**: Up to 5 million tokens, within the request size limit. raven-1 answers from the passages most relevant to your questions.
* **Request size**: 40 MB. Vercel AI Gateway may enforce a lower limit.
* **Model**: An unknown `model` value is rejected.

## Pricing

Check the [raven-1 model listing on Vercel AI Gateway](https://vercel.com/ai-gateway/models/langchain/raven-1) for current pricing and availability. For how Vercel AI Gateway bills usage, see [Vercel AI Gateway pricing](https://vercel.com/docs/ai-gateway/pricing).

## Data handling

raven-1 is zero data retention (ZDR) compliant. The infrastructure that runs raven-1 does not store the trajectories, questions, or answers it processes. raven-1 is hosted in the United States by LangChain and its [subprocessors](https://trust.langchain.com/subprocessors), so data you send to raven-1 is processed in the US. Vercel AI Gateway's [data policies](https://vercel.com/docs/ai-gateway/faq#what-does-ai-gateway-log-about-my-requests) also apply.

For what raven-1 stores, training, and compliance, see [raven-1 security](/langsmith/online-evaluations-trajectory-model-security).

## See also

* [Use raven-1 on LLM Gateway](/langsmith/trajectory-model-llm-gateway): Call raven-1 with your LangSmith API key.
* [Set up trajectory model online evaluators](/langsmith/online-evaluations-trajectory-model): Evaluate LangSmith threads with raven-1 without writing code.
* [Vercel AI Gateway Decision](https://vercel.com/docs/ai-gateway/modalities/decision): Vercel's guide to decision models.

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/trajectory-model-vercel.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).