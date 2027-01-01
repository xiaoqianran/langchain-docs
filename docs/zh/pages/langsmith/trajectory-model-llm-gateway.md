<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Use raven-1 on LLM Gateway | https://docs.langchain.com/langsmith/trajectory-model-llm-gateway -->

# 在 LLM 网关上使用 raven-1

使用您的 LangSmith API 密钥通过 LangSmith LLM 网关调用 raven-1（LangChain 的轨迹模型），并以其接受的任何格式发送轨迹。

**raven-1**是LangChain的轨迹模型。给定代理[trajectory](/langsmith/observability-concepts#trajectories)和输入的问题，它会返回每个问题的答案，并引用轨迹中的证据。您可以使用 LangSmith API 密钥通过 [LangSmith LLM Gateway](/langsmith/llm-gateway) 调用 raven-1 并自行向其发送轨迹。 raven-1 接受 [LangSmith trajectory format](#langsmith-trajectory-format) 和其他四种格式：OpenAI 聊天完成、OpenAI 响应、Anthropic 消息和 ATIF。

直接调用与 [trajectory model evaluator](/langsmith/online-evaluations-trajectory-model) 不同，[trajectory model evaluator](/langsmith/online-evaluations-trajectory-model) 是您在 LangSmith UI 中或使用 LangSmith API 和 SDK 创建的。评估器从 LangSmith 读取每个线程的轨迹，并将其发送到 [LangSmith trajectory format](#langsmith-trajectory-format) 中的 raven-1，因此您无需向其发送轨迹或选择格式。使用直接调用对您自己发送的轨迹进行评分，包括未存储在LangSmith中的轨迹。要在没有 LangSmith 帐户的情况下调用 raven-1，请使用 [OpenRouter](/langsmith/trajectory-model-openrouter) 或 [Vercel AI Gateway](/langsmith/trajectory-model-vercel)。> [!注意]
>
> raven-1 位于 **[beta](/langsmith/release-stages)**。 raven-1 在 2027 年 1 月 1 日 00:00 UTC 之前免费。从 2027 年 1 月 1 日 00:00 UTC 到 2027 年 2 月 1 日 00:00 UTC，raven-1 按请求费用和输入代币费用均享受 25% 的折扣。有关LangSmith基本费率，请参阅[LangSmith pricing](https://www.langchain.com/pricing)。

## 开始之前

通过 LLM 网关调用 raven-1 需要以下内容：

* **计划**：付费 LangSmith [plan](/langsmith/pricing-plans)，包括带有 [payment method on file](/langsmith/billing#developer-plan%3A-set-up-billing-on-your-personal-organization) 的开发者计划。免费计划不包括 raven-1。
* **Beta 访问**：您的组织必须有权访问 raven-1 beta。
* **组织设置**：[organization admin](/langsmith/rbac#organization-admin)必须[turn on raven-1](/langsmith/online-evaluations-trajectory-model#turn-on-raven-1)。
* **美国网关**：只有美国网关`https://gateway.smith.langchain.com`为raven-1提供服务。 [Regional gateways](/langsmith/llm-gateway-how-it-works#use-a-regional-gateway) 没有。

如果您的组织不满足计划、测试版访问或选择加入要求，网关将返回 `404`，表示该模型不可用。

## 发送请求

向网关的 `/v1/systemone` 端点发送 HTTP 请求，以 `raven-1` 作为模型，请求的 `state` 字段中包含轨迹，`questions` 中包含您的问题。以下请求向 raven-1 询问有关 LangSmith 轨迹格式的轨迹的问题。将 `LANGSMITH_API_KEY` 设置为您的 LangSmith API 密钥，并将 `LANGSMITH_WORKSPACE_ID` 设置为您的工作区 ID。 Python 示例使用 `requests` 包，TypeScript 示例使用内置 `fetch`：

```bash cURL theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl https://gateway.smith.langchain.com/v1/systemone \
  -H "Authorization: Bearer $LANGSMITH_API_KEY" \
  -H "X-Tenant-Id: $LANGSMITH_WORKSPACE_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "raven-1",
    "state": [
      {"role": "human", "content": "Book a flight to Lisbon on Friday."},
      {"role": "ai", "content": [{"type": "tool_call", "id": "call_1", "name": "search_flights", "args": {"destination": "LIS"}}]},
      {"role": "tool", "name": "search_flights", "tool_call_id": "call_1", "content": "No seats available on Friday."},
      {"role": "ai", "content": "There are no seats available on that flight."}
    ],
    "questions": {
      "flight_found": {"type": "noul", "instructions": "Did the agent find an available flight?"}
    }
  }'
```

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import os

import requests

response = requests.post(
    "https://gateway.smith.langchain.com/v1/systemone",
    headers={
        "Authorization": f"Bearer {os.environ['LANGSMITH_API_KEY']}",
        "X-Tenant-Id": os.environ["LANGSMITH_WORKSPACE_ID"],
    },
    json={
        "model": "raven-1",
        "state": [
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
        "questions": {
            "flight_found": {
                "type": "noul",
                "instructions": "Did the agent find an available flight?",
            },
        },
    },
)
response.raise_for_status()
print(response.json()["answers"])
```

```typescript TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const response = await fetch("https://gateway.smith.langchain.com/v1/systemone", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.LANGSMITH_API_KEY}`,
    "X-Tenant-Id": process.env.LANGSMITH_WORKSPACE_ID!,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "raven-1",
    state: [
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
    questions: {
      flight_found: {
        type: "noul",
        instructions: "Did the agent find an available flight?",
      },
    },
  }),
});
if (!response.ok) throw new Error(`${response.status}: ${await response.text()}`);
const result = await response.json();
console.log(JSON.stringify(result.answers, null, 2));
```

## 写问题

直接通话需要回答 1 到 10 个问题，并按问题 ID 键入。每个问题都需要`type`、`instructions`和`criteria`。 `criteria` 替换 [creating an evaluator](/langsmith/online-evaluations-trajectory-model#create-the-evaluator-with-the-api-or-sdks) 时使用的 `yes`、`no`、`options` 和 `levels` 字段：

|类型 |创建评估器时的字段 | `criteria` 直接通话 |
| - | - | - |
| `noul` | `yes` 和 `no` |选修的。具有 `true` 和 `false` 描述的对象。 |
| `choice` | `options` |必需的。将 2 到 16 个选项名称映射到其描述的对象。 |
| `score` | `levels` |必需的。 2 到 16 级描述的列表，从低到低。每个级别的分数是其在列表中的位置。 |

## 阅读回复

响应包含 `model`、`answers` 和 `usage`。

`answers` 将您的请求中的每个问题 ID 映射到其答案：* **`noul`**：`noul`，答案为真的概率。
* **`choice`**：`choice`，最可能的选项，每个选项都有`probabilities`，还有`confidence`。
* **`score`**：`score`，预期的从零开始的级别索引，每个级别都有`probabilities`，`confidence`，以及将每个级别索引映射到其描述的`legend`。

Noul 答案限制在 0.01 到 0.99 之间，概率、置信度和分数四舍五入到小数点后两位。

每个答案还可以包括`evidence`，即轨迹中引用的段落列表。每个段落都有以下字段：

* **`text`**：引用的摘录。
* **`score`**：该段落的证据分数。分数越高意味着证据越有力。
* **`start`** 和 **`end`**：偏移到 raven-1 读取的文本中，而不是你的 `state` 中。要查找输入中的段落，请使用 `sources`。
* **`sources`**：摘录来自您发送的`state`中的位置。对于除 LangSmith 轨迹格式之外的每种格式，每个源都有一个 `path` 键和索引到 `state` 中，与您发送的完全相同。该路径以消息、项目或步骤索引开始，当 `state` 是对象时，前面是包装器键（`messages`、`input` 或 `steps`）。例如，`{"path": [3, "content", 0, "text"], "start": 2, "end": 10}`引用了聊天完成列表中消息3的第一内容部分的一部分。顶级字段具有单段路径，例如 `["system"]` 代表 Anthropic 系统提示。要解析源，请沿着其路径遍历您发送的 JSON。

只有指向文本的源才有 `start` 和 `end`。它们是原始字符串的半开放 Unicode 代码点偏移量，因此它们可能与表情符号等字符的 JavaScript 字符串索引不同。没有它们的来源引用了整个值，例如媒体部分或非字符串工具参数。

LangSmith 轨迹格式的源使用 `message` 和 `block` 代替。参见[LangSmith trajectory format](#langsmith-trajectory-format)。

在 `usage` 中，`input_tokens` 是可计费输入代币计数，`input_token_details.total_tokens` 是未调整的计数，`output_tokens` 始终为 0。有关可计费代币的计数方式，请参阅 [Limits](#limits)。

## 支持的轨迹格式raven-1 从 `state` 的形状检测格式，如 [Format detection](#format-detection) 中所述。然后在读取之前将轨迹转换为 LangSmith 轨迹格式。

|格式|发送 `state` 作为 |证据来源领域 |
| - | - | - |
| [LangSmith trajectory format](#langsmith-trajectory-format) |消息列表，或带有 `messages` | 的对象`message` 和 `block` |
| [OpenAI Chat Completions](#openai-chat-completions) |消息列表，或带有 `messages` | 的请求正文`path` |
| [OpenAI Responses](#openai-responses) |输入项列表，或带有 `input` | 的请求正文`path` |
| [Anthropic Messages](#anthropic-messages) |消息列表，或带有 `messages` | 的请求正文`path` |
| [ATIF](#atif) |具有 `steps` 的对象 | `path` |

### LangSmith 轨迹格式

轨迹模型评估器以这种格式将每个线程的轨迹发送到 raven-1。要在直接调用中使用它，请将 `state` 作为消息列表或作为带有 `messages` 列表的对象发送。 raven-1 忽略对象的其他字段。

每条消息都采用以下字段。其他字段将被忽略。

* **`role`**：`human`、`ai`、`system`、`tool` 或 `unknown`。必需的。
* **`content`**：字符串，或内容块列表。必需的。
* **`name`**：在工具消息上，生成该消息的工具。
* **`id`**：记录时提供者的消息 ID。
* **`tool_call_id`**：在工具消息上，`tool_call` 的 `id` 块会应答。raven-1 读取以下内容块：

* **`text`**：它的`text`。
* **`reasoning`**：当`reasoning`不存在时，它是`reasoning`，或`text`，显示为代理的推理。
* **`tool_call`** 和 **`invalid_tool_call`**：它是 `name` 和 `args`。
* **`image`**：替换为`human`和`tool`消息中的文本`[image]`。 `ai` 消息中的图像被丢弃。

其他块，包括`audio`、`video`和`file`，未显示。不显示具有 `unknown` 角色的消息。非字符串的 `text` 或 `reasoning` 值会被 `422` 拒绝。

证据来源给出了`message`索引和`block`索引，其中字符串内容为`null`。工具调用内的源还会给出它在块内引用的字段的 `path`，例如 `["args", "destination"]`。与其他格式不同，此`path`是相对于块的，而不是相对于`state`。文本和推理源包括原始字符串中的 `start` 和 `end` 偏移量。

### OpenAI 聊天完成

发送聊天完成请求的`messages`列表或完整的请求正文。 `messages` 以外的字段（例如 `model` 和 `tools`）将被忽略。|角色 |字段读取|读作|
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

如果您从 LangChain​​ 消息对象开始，请先使用 `convert_to_openai_messages` 转换它们。 LangChain 的本机转储格式使用 `type` 而不是 `role`，并被拒绝为 `422`。

### OpenAI 回复

发送输入项列表，或带有 `input` 和可选 `instructions` 的对象，例如完整的请求正文。字符串 `input` 被读取为一条用户消息。还接受来自 OpenAI Agents SDK for JavaScript (`result.history`) 的历史记录，包括 `function_call_result` 项目和`callId` 代替`call_id`。|项目 |字段读取|读作|
| - | - | - |
|顶级`instructions`|字符串 |系统消息|
| `message`，或仅包含 `role` 和 `content` 的物品 | `role`（`user`、`assistant`、`system`或`developer`）和`content`，作为字符串或`input_text`、`output_text`、`text`，以及`refusal` 零件 |用户、代理或系统消息 |
| `reasoning` |每个 `summary` 和 `content` 条目的 `text` |代理推理|
| `function_call` | `call_id`、`name` 和 `arguments` |工具调用|
| `custom_tool_call` | `call_id`、`name` 和 `input` |工具调用|
| `function_call_output`、`function_call_result`、`custom_tool_call_output` | `call_id` 和 `output` |工具结果 |
|任何其他项目，例如 `web_search_call` | `type` |显示类型的代理消息，例如`[web_search_call]` |

加密推理内容不被读取。其他内容部分，例如 `input_image` 和 `input_file`，将替换为其类型，例如 `[input_image]`。证据源路径以项目索引开始，例如`[4, "output"]`，当`state`是对象时，例如`["input", 4, "output"]`，则先从`"input"`开始。 `instructions` 中的源具有路径 `["instructions"]`，字符串 `input` 中的源具有 `["input"]`。调用的 `arguments` 的偏移量计算发送的字符串中的字符数。

### Anthropic 消息

将 Anthropic 消息请求的 `messages` 作为列表发送，或者以带有 `messages` 和可选 `system` 的对象（例如完整的请求正文）发送。|字段或块 |读作|
| - | - |
|顶级 `system`，作为字符串或 `text` 块 |系统消息|
| `user` 和 `assistant` 消息，其中 `content` 作为字符串或块 |用户和代理消息 |
| `text` |文字|
| `thinking` |代理推理|
| `tool_use`、`id`、`name` 和 `input` |工具调用|
| `tool_result`，其中 `tool_use_id` 和 `content` 作为字符串或块 |自带工具结果提示，新用户不转|
|任何其他块，例如 `image`、`document` 或 `redacted_thinking` |其类型，如`[image]` |

证据源路径以消息索引开始，例如`[2, "content", 0, "content"]`，当`state`是对象时，首先是`"messages"`。字符串系统提示符中的源具有路径 `["system"]`，系统文本块中的源具有诸如 `["system", 0, "text"]` 的路径。非字符串工具参数，例如 `tool_use` 块的 `input` 中的数字，仅由路径引用，没有偏移。

### ATIF

发送 Harbor [Agent Trajectory Interchange Format](https://github.com/harbor-framework/harbor/blob/main/rfcs/0001-trajectory-format.md) (ATIF) 导出，例如 `trajectory.json`，如 `state`。|步场|读作|
| - | - |
| `source`（`system`、`user`或`agent`）|消息的作用|
| `reasoning_content` |推理|
| `message`，作为字符串或 `text`、`image` 和 `audio` 部分 |文本，图像和音频替换为 `[image]` 和 `[audio]` |
| `tool_calls`，每个都有 `tool_call_id`、`function_name` 和 `arguments` 作为对象 |工具调用。 `null` 表示该步骤没有完成。 |
| `observation.results`，各有 `source_call_id` 和 `content` |每个结果一条工具结果消息 |

每个步骤变成一条消息，每个观察结果后面跟着一条工具消息。其他字段（例如指标、`extra`和嵌套子代理轨迹）将被忽略，因此不会分析子代理轨迹。证据源路径以`"steps"`和步骤索引开头，例如`["steps", 1, "observation", "results", 0, "content"]`。非字符串工具参数仅由路径引用，没有偏移量。

## 格式检测

raven-1 按以下顺序检查 `state` 的形状并使用第一个匹配项：1. **ATIF**：具有`steps`且没有`messages`的对象。
2. **LangSmith轨迹格式**：任何消息都具有`human`、`ai`或`unknown`角色。
3. **Anthropic消息**：具有顶级`system`的对象，其消息都具有`user`或`assistant`角色。仅 Anthropic 使用的内容块也匹配：`tool_use`、`tool_result`、`thinking`、`redacted_thinking`、`document`、`search_result`、`container_upload`、`compaction`、任意其他`*_tool_use`或`*_tool_result`块，带有`source`的`image`块，或`type`为`message`的消息中的`text`块。包含仅响应项的列表（例如 `function_call`）会跳过此检查。
4. **OpenAI 响应**：具有 `input` 而没有 `messages` 的对象。仅响应使用的项目类型也匹配：`message`、`reasoning`、`function_call`、`function_call_output`、`function_call_result`、`custom_tool_call` 或 `custom_tool_call_output`。仅响应使用的内容部分也匹配：`input_text`、`output_text`、`input_image` 或 `input_file`。
5. **OpenAI 聊天完成**：其他任何内容。

`user` 和 `assistant` 消息的纯文本对话不匹配特定格式，因此它被读取为聊天完成。以相同的方式分析纯文本的Anthropic 或响应对话。

在以下情况下，请求会失败并显示 `422`：* **不是轨迹**：`state`是一个裸字符串。
* **没什么可分析的**：轨迹没有 raven-1 可以读取的内容，例如只有 Responses `reasoning` 项，没有摘要。
* **混合格式**：`state`混合格式，例如Anthropic对话中的响应`input_text`部分或响应消息上的聊天完成`tool_calls`。 raven-1 拒绝请求，而不是默默地丢弃不匹配的块或字段。
* **无效消息**：消息与其格式不匹配，例如聊天完成`tool`消息没有`tool_call_id`。

错误的 `detail` 从每种格式的接受规则开始，然后列出最多 10 个失败，每个失败的位置都在 `state` 中。

## 限制* **问题**：每个请求 1 到 10 个，每个问题最多 500 个令牌，包括其说明和标准。超过任一限制的请求都会被拒绝并返回 422。
* **轨迹长度**：在请求大小限制内最多 500 万个令牌。 raven-1 的答案来自与您的问题最相关的段落。
* **请求大小**：40 MB。较大的请求会被拒绝并返回 413。
* **模型**：未知的 `model` 值将被拒绝并返回 422。如果无法到达模型后端，网关将返回 502。
* **计费**：`usage.input_tokens`是可计费代币数量：超过200,000个的输入代币按全费率的五分之一计费。未调整的计数位于`usage.input_token_details.total_tokens`。

## 数据处理

raven-1 符合零数据保留 (ZDR) 标准。运行 raven-1 的基础设施不存储其处理的轨迹、问题或答案。 raven-1 由 LangChain 及其 [subprocessors](https://trust.langchain.com/subprocessors) 在美国托管，因此您发送到 raven-1 的数据将在美国处理。与其他网关请求一样，直接调用将跟踪到工作区的网关项目。跟踪内容默认处于关闭状态，因此这些跟踪仅记录元数据，除非数据策略打开[Store trace content](/langsmith/llm-gateway-data-policy#store-trace-content)。有关 raven-1 存储、培训和合规性的信息，请参阅[raven-1 security](/langsmith/online-evaluations-trajectory-model-security)。

## 另请参阅

* [Use raven-1 on OpenRouter](/langsmith/trajectory-model-openrouter)：使用 OpenRouter API 密钥调用 raven-1，无需 LangSmith 帐户。
* [Use raven-1 on Vercel AI Gateway](/langsmith/trajectory-model-vercel)：使用 Vercel API 密钥调用 raven-1，无需 LangSmith 帐户。
* [Set up trajectory model online evaluators](/langsmith/online-evaluations-trajectory-model)：无需编写代码即可使用 raven-1 评估 LangSmith 线程。
* [Decision models in the LLM Gateway](/langsmith/llm-gateway-decision-models)：通过LLM网关调用TypeSafe和OpenAI决策模型。
* [Authenticate to the LLM Gateway](/langsmith/llm-gateway-authentication)：API 密钥类型和每个客户端发送的标头。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/trajectory-model-llm-gateway.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。