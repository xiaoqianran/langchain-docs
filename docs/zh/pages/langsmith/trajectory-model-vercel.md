<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Use raven-1 on Vercel AI Gateway | https://docs.langchain.com/langsmith/trajectory-model-vercel -->

# 在 Vercel AI 网关上使用 raven-1

通过 Vercel AI Gateway 使用 Vercel API 密钥调用 raven-1（LangChain 的轨迹模型），无需使用 LangSmith 帐户。

**raven-1** 是LangChain 的轨迹模型。给定代理[trajectory](/langsmith/observability-concepts#trajectories)和输入的问题，它会返回每个问题的答案，并引用轨迹中的证据。您可以使用 Vercel API 密钥在 [Vercel AI Gateway](https://vercel.com/ai-gateway/models/langchain/raven-1) 上调用 raven-1，而无需 LangSmith 帐户。 raven-1 接受 [LangSmith trajectory format](#langsmith-trajectory-format) 和其他四种格式：OpenAI 聊天完成、OpenAI 响应、Anthropic 消息和 ATIF。

要使用您的 LangSmith 帐户呼叫 raven-1，请参阅 [Use raven-1 on LLM Gateway](/langsmith/trajectory-model-llm-gateway)。要在不编写代码的情况下评估存储在LangSmith中的线程，请参阅[trajectory model evaluators](/langsmith/online-evaluations-trajectory-model)。

> [!注意]
>
> raven-1 位于 **[beta](/langsmith/release-stages)**。 raven-1 在 2027 年 1 月 1 日 00:00 UTC 之前免费。从 2027 年 1 月 1 日 00:00 UTC 到 2027 年 2 月 1 日 00:00 UTC，raven-1 按请求费用和输入代币费用均享受 25% 的折扣。

## 开始之前

您需要一个[Vercel](https://vercel.com)帐户和一个[Vercel AI Gateway API key](https://vercel.com/docs/ai-gateway/authentication-and-byok/api-keys#create-a-key)，设置为`AI_GATEWAY_API_KEY`来运行示例。在 Vercel 部署中，您可以改用 [OIDC authentication](https://vercel.com/docs/ai-gateway/authentication-and-byok/oidc)。 Vercel 通过 AI Gateway 向您的 Vercel 团队（而不是LangSmith）收取 raven-1 使用费用。

## 发送请求Vercel AI Gateway 通过 [OpenAI-compatible Decisions API](https://vercel.com/docs/ai-gateway/sdks-and-apis/openai-decisions) 为 raven-1 提供服务。将`model`、`input`、`questions`发送到`https://ai-gateway.vercel.sh/v1/decisions`端点，以`langchain/raven-1`为模型，`input`为轨迹，`questions`为您的问题。要将轨迹作为 JSON 发送，请将其放入用户消息中单个 `input_json` 部分的 `data` 字段中，如下所示。

Vercel 将 `input_json.data` 中的轨迹原样传递给 raven-1。轨迹格式与端点无关。有关每种格式的详细信息，请参阅[Supported trajectory formats](#supported-trajectory-formats)。

以下请求向 raven-1 询问有关 LangSmith 轨迹格式的轨迹的问题。将 `AI_GATEWAY_API_KEY` 设置为您的 Vercel AI Gateway API 密钥。 Python 示例使用 `requests` 包，TypeScript 示例使用内置 `fetch`：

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

## 写问题

每个问题都需要一个 `type` 和 `instructions` 来告诉模型要检查什么。使用可选的`name`来确定答案。

|类型 |用它来 |附加请求字段 |
| - | - | - |
| `predicate` |问一个是/否的问题。 |没有任何。 |
| `choice` |选择一个选项。 | `choices`：选项列表，每个选项都有一个`value`和一个可选的`description`。 |
| `score` |按顺序对输入进行评分。 | `levels`：从最低到最高的列表，每个列表都有一个`label`和一个可选的`description`。 |有关每种类型的示例，请参阅[Vercel's question types](https://vercel.com/docs/ai-gateway/sdks-and-apis/openai-decisions#questions)。

## 阅读回复

响应包含按问题顺序排列的 `answers` 数组。每个答案都带有其问题的`type`和`name`：

* **`predicate`**：`probability`，答案是肯定的可能性。
* **`choice`**：`choice`，最可能的选项，每个选项都有`confidence`和`probabilities`。
* **`score`**：`score`，级别指标的概率加权平均值，以及每个级别的`confidence`和`probabilities`。

当 raven-1 返回证据时，Vercel 将其原封不动地传递到 `provider_metadata.langchain.evidence` 中，并以问题名称作为关键字。例如，在 `provider_metadata.langchain.evidence.flight_found` 查找 `flight_found` 的证据。每一段引用轨迹并具有以下字段：

* **`text`**：引用的摘录。
* **`score`**：该段落的证据分数。分数越高意味着证据越有力。
* **`start`** 和 **`end`**：偏移到 raven-1 读取的文本中，而不是原始轨迹中。要查找输入中的段落，请使用 `sources`。
* **`sources`**：您在`input_json.data`中发送的轨迹中摘录的位置。对于除 LangSmith 轨迹格式之外的每种格式，每个源在发送时都会在轨迹中包含 `path`。 [LangSmith trajectory format](#langsmith-trajectory-format) 的来源使用 `message` 和 `block` 代替。响应还报告了应答模型、令牌`usage`以及`provider_metadata.gateway`下的AI网关路由和成本元数据。有关完整架构，请参阅 Vercel 的 [response format reference](https://vercel.com/docs/ai-gateway/sdks-and-apis/openai-decisions#response-format)。

在下面的格式参考中，`state` 是您在 `input_json.data` 中发送的值。

## 支持的轨迹格式

raven-1 从 `state` 的形状中检测格式，如 [Format detection](#format-detection) 中所述。然后在读取之前将轨迹转换为 LangSmith 轨迹格式。

|格式|发送 `state` 作为 |证据来源领域 |
| - | - | - |
| [LangSmith trajectory format](#langsmith-trajectory-format) |消息列表，或带有 `messages` | 的对象`message` 和 `block` |
| [OpenAI Chat Completions](#openai-chat-completions) |消息列表，或带有 `messages` | 的请求正文`path` |
| [OpenAI Responses](#openai-responses) |输入项列表，或带有 `input` | 的请求正文`path` |
| [Anthropic Messages](#anthropic-messages) |消息列表，或带有 `messages` | 的请求正文`path` |
| [ATIF](#atif) |具有 `steps` 的物体 | `path` |

### LangSmith 轨迹格式

轨迹模型评估器以这种格式将每个线程的轨迹发送到 raven-1。要在直接调用中使用它，请将 `state` 作为消息列表或作为带有 `messages` 列表的对象发送。 raven-1 忽略对象的其他字段。

每条消息都采用以下字段。其他字段将被忽略。* **`role`**：`human`、`ai`、`system`、`tool` 或 `unknown`。必需的。
* **`content`**：字符串，或内容块列表。必需的。
* **`name`**：在工具消息上，生成该消息的工具。
* **`id`**：记录时提供者的消息 ID。
* **`tool_call_id`**：在工具消息上，`tool_call` 块的 `id` 会应答。

raven-1 读取以下内容块：

* **`text`**：它的`text`。
* **`reasoning`**：当`reasoning`不存在时，它是`reasoning`，或`text`，显示为代理的推理。
* **`tool_call`** 和 **`invalid_tool_call`**：它的 `name` 和 `args`。
* **`image`**：替换为`human`和`tool`消息中的文本`[image]`。 `ai` 消息中的图像被丢弃。

其他块，包括`audio`、`video`和`file`，未显示。不显示具有 `unknown` 角色的消息。非字符串的 `text` 或 `reasoning` 值会被 `422` 拒绝。

证据来源给出了`message`索引和`block`索引，其中字符串内容为`null`。工具调用内的源还会给出它在块内引用的字段的 `path`，例如 `["args", "destination"]`。与其他格式不同，此`path`是相对于块的，而不是相对于`state`。文本和推理源包括原始字符串中的 `start` 和 `end` 偏移量。### OpenAI 聊天完成

发送聊天完成请求的`messages`列表或完整的请求正文。 `messages` 以外的字段（例如 `model` 和 `tools`）将被忽略。

|角色 |字段读取 |读作|
| - | - | - |
| `system`、`developer` | `content`，作为字符串或 `text` 部分 |系统消息|
| `user` | `content`，作为字符串或 `text`、`image_url`、`input_audio` 和 `file` 部分 |用户留言 |
| `assistant` | `content`（字符串，或 `text` 和 `refusal` 部分）、`refusal`、`tool_calls`（`function` 和 `custom`）、`function_call` 和 `audio` |代理留言 |
| `tool` | `content` 和 `tool_call_id`，这是必需的 |工具结果 |
| `function` | `content` 和 `name` |工具结果 |

该模型将每个媒体部分读取为短文本占位符而不是其内容：

* **图片网址**：`[image: https://example.com/a.png]`。超过 30 个字符的 URL 将被截断并以 `…` 结尾。
* **Base64图像**：其类型和大小，例如`[image: image/png, 82 KB base64 omitted]`。
* **音频**：其格式和大小，例如`[audio: mp3, 9 KB base64 omitted]`。
* **文件**：它的`filename`和`file_id`，加上内联数据的类型和大小，例如`[file: report.pdf]`。
* **语音助理回复**：是`transcript`，或者没有的`[audio reply]`。工具调用的 `arguments` 在编码对象时被解析为 JSON。证据源路径以消息索引开头，例如`[3, "content"]`或`[1, "content", 0, "text"]`，当`state`是请求正文时，首先是`"messages"`。工具调用中的源指向调用的 `name` 或 `arguments`，例如 `[2, "tool_calls", 0, "function", "arguments"]`，并带有发送时的 `arguments` 字符串的偏移量。媒体占位符的源指向其部分，例如 `[0, "content", 1]`，没有偏移。看起来像 JSON 的字符串 `content` 被读取为文字文本。

如果您从 LangChain 消息对象开始，请先使用 `convert_to_openai_messages` 转换它们。 LangChain 的本机转储格式使用 `type` 而不是 `role`，并被拒绝为 `422`。

### OpenAI 回复

发送输入项列表，或带有 `input` 和可选 `instructions` 的对象，例如完整的请求正文。字符串 `input` 被读取为一条用户消息。还接受来自 OpenAI Agents SDK for JavaScript (`result.history`) 的历史记录，包括 `function_call_result` 项目和`callId` 代替`call_id`。|项目 |字段读取 |读作|
| - | - | - |
|顶级`instructions` |字符串 |系统消息|
| `message`，或仅包含 `role` 和 `content` 的商品 | `role`（`user`、`assistant`、`system`或`developer`）和`content`，作为字符串或`input_text`、`output_text`、`text`，以及`refusal` 零件 |用户、代理或系统消息 |
| `reasoning` |每个 `summary` 和 `content` 条目的 `text` |代理推理|
| `function_call` | `call_id`、`name`、`arguments` |工具调用 |
| `custom_tool_call` | `call_id`、`name`、`input` |工具调用 |
| `function_call_output`、`function_call_result`、`custom_tool_call_output` | `call_id` 和 `output` |工具结果 |
|任何其他项目，例如 `web_search_call` | `type` |显示类型的代理消息，例如`[web_search_call]` |

加密推理内容不被读取。其他内容部分，例如 `input_image` 和 `input_file`，将替换为其类型，例如 `[input_image]`。证据源路径以项目索引开始，例如`[4, "output"]`，当`state`是对象时，先从`"input"`开始，例如`["input", 4, "output"]`。 `instructions` 中的源具有路径 `["instructions"]`，字符串 `input` 中的源具有 `["input"]`。调用的 `arguments` 的偏移量计算发送的字符串中的字符数。

### Anthropic 消息

将 Anthropic 消息请求的 `messages` 作为列表发送，或者以带有 `messages` 和可选 `system` 的对象（例如完整的请求正文）发送。|字段或块 |读作|
| - | - |
|顶级 `system`，作为字符串或 `text` 块 |系统消息|
| `user` 和 `assistant` 消息，其中 `content` 作为字符串或块 |用户和代理消息 |
| `text` |文字|
| `thinking` |代理推理|
| `tool_use`、`id`、`name` 和 `input` |工具调用 |
| `tool_result`，其中 `tool_use_id` 和 `content` 作为字符串或块 |自带工具结果提示，新用户不转|
|任何其他块，例如 `image`、`document` 或 `redacted_thinking` |其类型，如`[image]` |

证据源路径以消息索引开始，例如`[2, "content", 0, "content"]`，当`state`是对象时，首先是`"messages"`。字符串系统提示符中的源具有路径 `["system"]`，系统文本块中的源具有诸如 `["system", 0, "text"]` 的路径。非字符串工具参数（例如 `tool_use` 块的 `input` 中的数字）仅由路径引用，没有偏移量。

### ATIF

发送 Harbor [Agent Trajectory Interchange Format](https://github.com/harbor-framework/harbor/blob/main/rfcs/0001-trajectory-format.md) (ATIF) 导出，例如 `trajectory.json`，如 `state`。|步场|读作|
| - | - |
| `source`（`system`、`user` 或 `agent`）|消息的作用|
| `reasoning_content` |推理|
| `message`，作为字符串或 `text`、`image` 和 `audio` 部分 |文本，图像和音频替换为 `[image]` 和 `[audio]` |
| `tool_calls`，每个都有 `tool_call_id`、`function_name` 和 `arguments` 作为对象 |工具调用。 `null` 表示该步骤没有完成。 |
| `observation.results`，各有 `source_call_id` 和 `content` |每个结果一条工具结果消息 |

每个步骤变成一条消息，每个观察结果后面跟着一条工具消息。其他字段（例如指标、`extra`和嵌套子代理轨迹）将被忽略，因此不会分析子代理轨迹。证据源路径以`"steps"`和步骤索引开头，例如`["steps", 1, "observation", "results", 0, "content"]`。非字符串工具参数仅由路径引用，没有偏移量。

## 格式检测

raven-1 按以下顺序检查 `state` 的形状并使用第一个匹配项：1. **ATIF**：具有`steps`且没有`messages`的对象。
2. **LangSmith轨迹格式**：任何消息都具有`human`、`ai`或`unknown`角色。
3. **Anthropic消息**：具有顶级`system`的对象，其消息都具有`user`或`assistant`角色。仅 Anthropic 使用的内容块也匹配：`tool_use`、`tool_result`、`thinking`、`redacted_thinking`、`document`、`search_result`、`container_upload`、`compaction`、任意其他`*_tool_use`或`*_tool_result`块，带有`source`的`image`块，或者`type`为`message`的消息中的`text`块。包含仅响应项的列表（例如 `function_call`）会跳过此检查。
4. **OpenAI 响应**：具有 `input` 而没有 `messages` 的对象。仅响应使用的项目类型也匹配：`message`、`reasoning`、`function_call`、`function_call_output`、`function_call_result`、`custom_tool_call` 或 `custom_tool_call_output`。仅响应使用的内容部分也匹配：`input_text`、`output_text`、`input_image` 或 `input_file`。
5. **OpenAI 聊天完成**：其他任何内容。

`user` 和 `assistant` 消息的纯文本对话不匹配特定格式，因此它被读取为聊天完成。以相同的方式分析纯文本的 Anthropic 或响应对话。

在以下情况下，请求会失败并显示 `422`：* **不是轨迹**：`state`是一条裸线。
* **没什么可分析的**：轨迹没有 raven-1 可以读取的内容，例如只有 Responses `reasoning` 项，没有摘要。
* **混合格式**：`state`混合格式，例如Anthropic对话中的响应`input_text`部分或响应消息上的聊天完成`tool_calls`。 raven-1 拒绝请求，而不是默默地丢弃不匹配的块或字段。
* **无效消息**：消息与其格式不匹配，例如聊天完成`tool`消息没有`tool_call_id`。

错误的 `detail` 从每种格式的接受规则开始，然后列出最多 10 个失败，每个失败的位置都在 `state` 中。

## 限制

* **问题**：每个请求 1 到 10 个，每个问题最多 500 个令牌，包括其说明和标准。超过任一限制的请求都会被拒绝。
* **选择选项**：raven-1 每个 `choice` 问题最多接受 16 个选项。
* **轨迹长度**：在请求大小限制内最多 500 万个令牌。 raven-1 的答案来自与您的问题最相关的段落。
* **请求大小**：40 MB。 Vercel AI Gateway 可能会强制执行下限。
* **型号**：拒绝未知的 `model` 值。

## 定价检查 [raven-1 model listing on Vercel AI Gateway](https://vercel.com/ai-gateway/models/langchain/raven-1) 了解当前价格和供货情况。 Vercel AI Gateway 如何计费，请参见[Vercel AI Gateway pricing](https://vercel.com/docs/ai-gateway/pricing)。

## 数据处理

raven-1 符合零数据保留 (ZDR) 标准。运行 raven-1 的基础设施不存储其处理的轨迹、问题或答案。 raven-1 由 LangChain 及其 [subprocessors](https://trust.langchain.com/subprocessors) 在美国托管，因此您发送到 raven-1 的数据将在美国处理。 Vercel AI Gateway 的 [data policies](https://vercel.com/docs/ai-gateway/faq#what-does-ai-gateway-log-about-my-requests) 也适用。

有关 raven-1 存储、培训和合规性的信息，请参阅 [raven-1 security](/langsmith/online-evaluations-trajectory-model-security)。

## 另请参阅

* [Use raven-1 on LLM Gateway](/langsmith/trajectory-model-llm-gateway)：使用您的 LangSmith API 密钥调用 raven-1。
* [Set up trajectory model online evaluators](/langsmith/online-evaluations-trajectory-model)：无需编写代码即可使用 raven-1 评估 LangSmith 线程。
* [Vercel AI Gateway Decision](https://vercel.com/docs/ai-gateway/modalities/decision)：Vercel 决策模型指南。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/trajectory-model-vercel.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。