<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Messages | https://docs.langchain.com/oss/javascript/langchain/messages -->

# 消息

消息是LangChain中模型上下文的基本单位。它们代表模型的输入和输出，携带与法学硕士交互时表示对话状态所需的内容和元数据。

消息是包含以下内容的对象：

* [**Role**](#message-types) - 标识消息类型（例如`system`、`user`）
* [**Content**](#message-content) - 表示消息的实际内容（如文本、图像、音频、文档等）
* [**Metadata**](#message-metadata) - 可选字段，例如响应信息、消息 ID 和令牌使用情况

LangChain 提供了适用于所有模型提供程序的标准消息类型，确保无论调用哪个模型，行为都保持一致。

## 基本用法

使用消息的最简单方法是创建消息对象并在 [invoking](/oss/javascript/langchain/models#invocation) 时将它们传递给模型。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { initChatModel, HumanMessage, SystemMessage } from "langchain";

const model = await initChatModel("gpt-5-nano");

const systemMsg = new SystemMessage("You are a helpful assistant.");
const humanMsg = new HumanMessage("Hello, how are you?");

const messages = [systemMsg, humanMsg];
const response = await model.invoke(messages);  // Returns AIMessage
```

> [!提示]
>
> 多轮[agents](/oss/javascript/langchain/agents)累积长消息历史。 [LangSmith](/langsmith/observability) 记录每个回合、工具结果和模型响应，以便您可以检查完整的对话。按照[tracing quickstart](/langsmith/trace-with-langchain)启用跟踪。
>
> 我们建议您还设置 [LangSmith Engine](/langsmith/engine) 来监视您的痕迹、检测问题并提出修复建议。

### 文字提示文本提示是字符串 - 非常适合不需要保留对话历史记录的简单生成任务。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const response = await model.invoke("Write a haiku about spring");
```

**在以下情况下使用文本提示：**

* 您有一个独立的请求
* 您不需要对话历史记录
* 你想要最小的代码复杂性

### 消息提示

或者，您可以通过提供消息对象列表将消息列表传递到模型。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { SystemMessage, HumanMessage, AIMessage } from "langchain";

const messages = [
  new SystemMessage("You are a poetry expert"),
  new HumanMessage("Write a haiku about spring"),
  new AIMessage("Cherry blossoms bloom..."),
];
const response = await model.invoke(messages);
```

**在以下情况下使用消息提示：**

* 管理多轮对话
* 处理多模式内容（图像、音频、文件）
* 包括系统指令

### 字典格式

您还可以直接以 OpenAI 聊天完成格式指定消息。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const messages = [
  { role: "system", content: "You are a poetry expert" },
  { role: "user", content: "Write a haiku about spring" },
  { role: "assistant", content: "Cherry blossoms bloom..." },
];
const response = await model.invoke(messages);
```

## 消息类型

* [System message](#system-message) - 告诉模型如何表现并为交互提供上下文
* [Human message](#human-message) - 表示用户输入以及与模型的交互
* [AI message](#ai-message) - 模型生成的响应，包括文本内容、工具调用和元数据
* [Tool message](#tool-message) - 代表[tool calls](/oss/javascript/langchain/models#tool-calling)的输出

###系统消息[⟦T37⟧](https://reference.langchain.com/javascript/langchain-core/messages/SystemMessage) 表示启动模型行为的一组初始指令。您可以使用系统消息来定调、定义模型的角色并建立响应指南。

```typescript Basic instructions theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { SystemMessage, HumanMessage, AIMessage } from "langchain";

const systemMsg = new SystemMessage("You are a helpful coding assistant.");

const messages = [
  systemMsg,
  new HumanMessage("How do I create a REST API?"),
];
const response = await model.invoke(messages);
```

```typescript Detailed persona theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { SystemMessage, HumanMessage } from "langchain";

const systemMsg = new SystemMessage(`
You are a senior TypeScript developer with expertise in web frameworks.
Always provide code examples and explain your reasoning.
Be concise but thorough in your explanations.
`);

const messages = [
  systemMsg,
  new HumanMessage("How do I create a REST API?"),
];
const response = await model.invoke(messages);
```

***

### 人类讯息

[⟦T38⟧](https://reference.langchain.com/javascript/langchain-core/messages/HumanMessage) 代表用户输入和交互。它们可以包含文本、图像、音频、文件和任何其他数量的多模式[content](#message-content)。

当代理添加用户未键入的人工消息（例如对话摘要）时，它可以使用 [notification metadata](#notifications) 标记该消息。

####文字内容

```typescript Message object theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const response = await model.invoke([
  new HumanMessage("What is machine learning?"),
]);
```

```typescript String shortcut theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const response = await model.invoke("What is machine learning?");
```

#### 消息元数据

```typescript Add metadata theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const humanMsg = new HumanMessage({
  content: "Hello!",
  name: "alice",
  id: "msg_123",
});
```

> [!注意]
>
> `name` 字段行为因提供商而异 — 有些将其用于用户识别，有些则忽略它。要检查，请参阅模型提供商的[reference](https://reference.langchain.com/python/integrations/)。

***

###人工智能消息

[⟦T40⟧](https://reference.langchain.com/javascript/langchain-core/messages/AIMessage) 表示模型调用的输出。它们可以包括多模式数据、工具调用以及您稍后可以访问的特定于提供商的元数据。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const response = await model.invoke("Explain AI");
console.log(typeof response);  // AIMessage
```

模型在调用时返回[⟦T41⟧](https://reference.langchain.com/javascript/langchain-core/messages/AIMessage)对象，其中包含响应中的所有关联元数据。提供者以不同的方式权衡/上下文化消息类型，这意味着手动创建新的 [⟦T42⟧](https://reference.langchain.com/javascript/langchain-core/messages/AIMessage) 对象并将其插入消息历史记录中有时会很有帮助，就像它来自模型一样。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { AIMessage, SystemMessage, HumanMessage } from "langchain";

const aiMsg = new AIMessage("I'd be happy to help you with that question!");

const messages = [
  new SystemMessage("You are a helpful assistant"),
  new HumanMessage("Can you help me?"),
  aiMsg,  // Insert as if it came from the model
  new HumanMessage("Great! What's 2+2?")
]

const response = await model.invoke(messages);
```

> [手风琴] 属性
>
> **文本** `string`
>
> 消息的文本内容。
>
> **内容** `string | ContentBlock[]`
>
> 消息的原始内容。
>
> **内容块** `ContentBlock.Standard[]`
>
> 消息的标准化内容块。 （参见[content](#message-content)）
>
> **工具调用** `ToolCall[] | None`
>
> 模型调用的工具。
>
> 如果没有调用任何工具则为空。
>
> **id** `string`
>
> 消息的唯一标识符（由 LangChain 自动生成或在提供商响应中返回）
>
> **使用_元数据** `UsageMetadata | None`
>
> 消息的使用元数据，其中可以包含令牌计数（如果可用）。参见[⟦T49⟧](https://reference.langchain.com/javascript/langchain-core/messages/UsageMetadata)。
>
> **响应元数据** `ResponseMetadata | None`
>
> 消息的响应元数据。

#### 工具调用

当模型制作[tool calls](/oss/javascript/langchain/models#tool-calling)时，它们包含在[⟦T51⟧](https://reference.langchain.com/javascript/langchain-core/messages/AIMessage)中：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const modelWithTools = model.bindTools([getWeather]);
const response = await modelWithTools.invoke("What's the weather in Paris?");

for (const toolCall of response.tool_calls) {
  console.log(`Tool: ${toolCall.name}`);
  console.log(`Args: ${toolCall.args}`);
  console.log(`ID: ${toolCall.id}`);
}
```

其他结构化数据，例如推理或引文，也可以出现在消息[content](/oss/javascript/langchain/messages#message-content)中。

#### 代币使用

[⟦T52⟧](https://reference.langchain.com/javascript/langchain-core/messages/AIMessage) 可以在其 [⟦T53⟧](https://reference.langchain.com/javascript/langchain-core/messages/UsageMetadata) 字段中保存令牌计数和其他使用元数据：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { initChatModel } from "langchain";

const model = await initChatModel("gpt-5-nano");

const response = await model.invoke("Hello!");
console.log(response.usage_metadata);
```

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "output_tokens": 304,
  "input_tokens": 8,
  "total_tokens": 312,
  "input_token_details": {
    "cache_read": 0
  },
  "output_token_details": {
    "reasoning": 256
  }
}
```

详情请参阅[⟦T54⟧](https://reference.langchain.com/javascript/langchain-core/messages/UsageMetadata)。#### 完成原因

> [!注意]
>
> 完成原因字段需要 `@langchain/core>=1.5.0` 以及映射完成原因的集成，例如 `@langchain/openai>=1.8.5`、`@langchain/anthropic>=1.6.6`、`@langchain/google-genai>=2.3.7` 或 `@langchain/aws>=1.5.3`。

[⟦T60⟧](https://reference.langchain.com/javascript/langchain-core/messages/AIMessage) 记录了模型为何在`response_metadata` 停止：

|关键|价值|
| - | - |
| `finish_reason` |提供者的原始值，例如来自 Anthropic 的 `end_turn` 或来自 Gemini 的 `MAX_TOKENS`。 |
| `normalized_finish_reason` |同样的原因也存在于一组共享的值中，如下所列。 |
| `finish_state` |仅限Anthropic。 `complete`，或`suspended`，当呼叫者必须发送另一个请求才能继续转弯时 (`pause_turn`)。 |

| `normalized_finish_reason` |意义|
| - | - |
| `stop` |模型完成了它的答案。 |
| `length` |输出达到了令牌限制。 |
| `context_exceeded` |对话达到上下文窗口限制。 |
| `tool_call` |该模型正在请求工具调用。 |
| `content_filter` |提供商安全或策略过滤器阻止了输出。 |
| `refusal` |该模特拒绝回答。该消息还有一个[⟦T77⟧ content block](#content-block-reference)。 |
| `error` |响应以错误状态结束，但仍返回输出。 |
| `other` | LangChain 没有提供者值的映射。检查`finish_reason`。 |

使用 `normalized_finish_reason` 处理不同提供者的相同结果，并在需要提供者的精确值时使用 `finish_reason`：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const response = await model.invoke("Hello!");
if (response.response_metadata.normalized_finish_reason === "length") {
  // Retry with a higher token limit, or continue the answer
}
```提供商集成设置了这些键，因此当集成未映射完成原因或提供商未报告原因时，它们不存在。来自`invoke`和事件流的消息携带它们； `stream` 中的各个块则不然。

#### 不完整的流

> [!注意]
>
> 需要`@langchain/core>=1.5.4`。

提供者可以提前关闭流而不发送错误，例如当连接在响应中途断开时。到目前为止收到的数据块看起来像是一条完整的消息，代理可能会将中断回复误认为是最终答案。

为了解决这个问题，当流结束并且没有块携带结束原因（`finish_reason`、`normalized_finish_reason`或`finish_state`）时，聊天模型可以抛出[⟦T86⟧](https://reference.langchain.com/javascript/langchain-core/errors/IncompleteStreamError)。该错误是可重试的，并且其 `rawMessage` 保存部分响应。

默认情况下，其 API 始终以完成原因结束流的集成会打开该检查。要自行设置，请使用`requireFinishSignal`：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { initChatModel } from "langchain";

// Turn the check off, for example for a server that does not send a finish reason
const model = await initChatModel("openai:gpt-6.1-sol", { requireFinishSignal: false });
```

> [!警告]
>
> 仅对始终发送完成原因的模型启用此检查。如果模型不发送，则每个流都会失败。

#### 流和块

在流式传输期间，您将收到 [⟦T92⟧](https://reference.langchain.com/javascript/langchain-core/messages/AIMessageChunk) 对象，这些对象可以组合成完整的消息对象：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { AIMessageChunk } from "langchain";

let finalChunk: AIMessageChunk | undefined;
for (const chunk of chunks) {
  finalChunk = finalChunk ? finalChunk.concat(chunk) : chunk;
}
```

> [!注意]
>
> 了解更多：
>
> * [Streaming tokens from chat models](/oss/javascript/langchain/models#stream)
> * [Streaming tokens and/or steps from agents](/oss/javascript/langchain/streaming)

***### 工具消息

对于支持[tool calling](/oss/javascript/langchain/models#tool-calling)的模型，AI消息可以包含工具调用。工具消息用于将单个工具执行的结果传递回模型。

[Tools](/oss/javascript/langchain/tools)可以直接生成[⟦T93⟧](https://reference.langchain.com/javascript/langchain-core/messages/ToolMessage)对象。下面，我们展示一个简单的例子。阅读[tools guide](/oss/javascript/langchain/tools)了解更多信息。

当中间件创建工具消息而不是运行该工具时，它可以用[notification metadata](#notifications)标记该消息。例如，[human-in-the-loop middleware](/oss/javascript/langchain/human-in-the-loop#interrupt-decision-types) 标记`reject` 或`respond` 决策的工具消息。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { AIMessage, ToolMessage } from "langchain";

const aiMessage = new AIMessage({
  content: [],
  tool_calls: [{
    name: "get_weather",
    args: { location: "San Francisco" },
    id: "call_123"
  }]
});

const toolMessage = new ToolMessage({
  content: "Sunny, 72°F",
  tool_call_id: "call_123"
});

const messages = [
  new HumanMessage("What's the weather in San Francisco?"),
  aiMessage,  // Model's tool call
  toolMessage,  // Tool execution result
];

const response = await model.invoke(messages);  // Model processes the result
```

> [手风琴] 属性
>
> **内容** `string` *必填*
>
> 工具调用的字符串化输出。
>
> **tool_call_id** `string` *必填*
>
> 此消息正在响应的工具调用的 ID。必须与[⟦T98⟧](https://reference.langchain.com/javascript/langchain-core/messages/AIMessage)中工具调用的ID匹配。
>
> **姓名** `string` *必填*
>
> 调用的工具的名称。
>
> **神器** `dict`
>
> 其他数据未发送到模型，但可以通过编程方式访问。> [!注意]
>
> `artifact` 字段存储不会发送到模型但可以通过编程方式访问的补充数据。这对于存储原始结果、调试信息或下游处理数据非常有用，而不会扰乱模型的上下文。
>
>> [accordion] 示例：使用工件检索元数据
>>
>> 例如，[retrieval](/oss/javascript/deepagents/retrieval) 工具可以从文档中检索一段段落以供模型参考。当消息`content`包含模型将引用的文本时，`artifact`可以包含应用程序可以使用的文档标识符或其他元数据（例如，用于呈现页面）。请参阅下面的示例：
>>
>> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > import { ToolMessage } from "langchain";
> >
> > // Artifact available downstream
> > const artifact = { document_id: "doc_123", page: 0 };
> >
> > const toolMessage = new ToolMessage({
> >   content: "It was the best of times, it was the worst of times.",
> >   tool_call_id: "call_123",
> >   name: "search_books",
> >   artifact
> > });
> > ```
>>
>> 请参阅 [RAG tutorial](/oss/javascript/deepagents/rag)，了解使用 LangChain 构建检索 [agents](/oss/javascript/langchain/agents) 的端到端示例。

***

## 留言内容

您可以将消息的内容视为发送到模型的数据的有效负载。消息具有松散类型的`content`属性，支持字符串和非类型化对象列表（例如字典）。这允许直接在LangChain聊天模型中支持提供者本机结构，例如[multimodal](#multimodal)内容和其他数据。另外，LangChain为文本、推理、引文、多模态数据、服务器端工具调用和其他消息内容提供专用内容类型。请参阅下面的[content blocks](#standard-content-blocks)。

LangChain 聊天模型接受 `content` 属性中的消息内容。

这可能包含：

1. 一根绳子
2. 提供者原生格式的内容块列表
3. [LangChain's standard content blocks](#standard-content-blocks)列表

请参阅下面使用 [multimodal](#multimodal) 输入的示例：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { HumanMessage } from "langchain";

// String content
const humanMessage = new HumanMessage("Hello, how are you?");

// Provider-native format (e.g., OpenAI)
const humanMessage = new HumanMessage({
  content: [
    { type: "text", text: "Hello, how are you?" },
    {
      type: "image_url",
      image_url: { url: "https://example.com/image.jpg" },
    },
  ],
});

// List of standard content blocks
const humanMessage = new HumanMessage({
  contentBlocks: [
    { type: "text", text: "Hello, how are you?" },
    { type: "image", url: "https://example.com/image.jpg" },
  ],
});
```

### 标准内容块

LangChain 为跨提供商的消息内容提供标准表示。

消息对象实现一个 `contentBlocks` 属性，它将延迟地将 `content` 属性解析为标准的、类型安全的表示形式。例如，从[⟦T108⟧](/oss/javascript/integrations/chat/anthropic)或[⟦T109⟧](/oss/javascript/integrations/chat/openai)生成的消息将包含相应提供者格式的`thinking`或`reasoning`块，但可以延迟解析为一致的[⟦T112⟧](#content-block-reference)表示：

> [标签] Anthropic
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { AIMessage } from "@langchain/core/messages";
>
> const message = new AIMessage({
>   content: [
>     {
>       "type": "thinking",
>       "thinking": "...",
>       "signature": "WaUjzkyp...",
>     },
>     {
>       "type":"text",
>       "text": "...",
>       "id": "msg_abc123",
>     },
>   ],
>   response_metadata: { model_provider: "anthropic" },
> });
>
> console.log(message.contentBlocks);
> ```

> [标签] OpenAI
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { AIMessage } from "@langchain/core/messages";
>
> const message = new AIMessage({
>   content: [
>     {
>       "type": "reasoning",
>       "id": "rs_abc123",
>       "summary": [
>         {"type": "summary_text", "text": "summary 1"},
>         {"type": "summary_text", "text": "summary 2"},
>       ],
>     },
>     {"type": "text", "text": "..."},
>   ],
>   response_metadata: { model_provider: "openai" },
> });
>
> console.log(message.contentBlocks);
> ```

请参阅 [integrations guides](/oss/javascript/integrations/providers/overview) 开始使用
您选择的推理提供者。> [!注意]
>
> **序列化标准内容**
>
> 如果 LangChain 之外的应用程序需要访问标准内容块
> 表示，您可以选择在消息内容中存储内容块。
>
> 为此，您可以将 `LC_OUTPUT_VERSION` 环境变量设置为 `v1`。或者，
> 使用 `outputVersion: "v1"` 初始化任何聊天模型：
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { initChatModel } from "langchain";
>
> const model = await initChatModel(
>   "gpt-5-nano",
>   { outputVersion: "v1" }
> );
> ```

### 多式联运

**多模态**是指处理不同形式数据的能力
形式，例如文本、音频、图像和视频。 LangChain 包括标准类型
这些数据可以跨提供商使用。

[Chat models](/oss/javascript/langchain/models)可以接受多模态数据作为输入并生成
它作为输出。下面我们展示了具有多模式数据的输入消息的简短示例。

对于 Base64 图像和 PDF 输入，设置 `mimeType` 以匹配文件格式。
当您将内联 PDF 发送到 OpenAI 时，请在文件块上设置 `metadata.filename`。
参见[PDFs with ChatOpenAI](/oss/javascript/integrations/chat/openai#pdf-input)。

```ts Image input theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { readFileSync } from "node:fs";

import { HumanMessage } from "langchain";

// From URL
const urlMessage = new HumanMessage({
  contentBlocks: [
    { type: "text", text: "Describe the content of this image." },
    {
      type: "image",
      url: "https://example.com/path/to/image.jpg",
    },
  ],
});

// From base64 data
const base64Message = new HumanMessage({
  contentBlocks: [
    { type: "text", text: "Describe the content of this image." },
    {
      type: "image",
      mimeType: "image/jpeg",
      data: readFileSync("./image.jpg").toString("base64"),
    },
  ],
});

// From provider-managed File ID
const fileIdMessage = new HumanMessage({
  contentBlocks: [
    { type: "text", text: "Describe the content of this image." },
    { type: "image", fileId: "file-abc123" },
  ],
});
```

> [卡] [View example trace](https://smith.langchain.com/public/4571f2ab-e2a2-41f7-8a0a-697773a115e1/r)
>
> 为此示例打开公共 LangSmith 运行。

```ts PDF document input theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { readFileSync } from "node:fs";

import { HumanMessage } from "langchain";

// From URL
const urlMessage = new HumanMessage({
  contentBlocks: [
    { type: "text", text: "Describe the content of this document." },
    {
      type: "file",
      url: "https://example.com/path/to/document.pdf",
      mimeType: "application/pdf",
    },
  ],
});

// From base64 data
const base64Message = new HumanMessage({
  contentBlocks: [
    { type: "text", text: "Describe the content of this document." },
    {
      type: "file",
      data: readFileSync("./document.pdf").toString("base64"),
      mimeType: "application/pdf",
      metadata: { filename: "document.pdf" },
    },
  ],
});

// From provider-managed File ID
const fileIdMessage = new HumanMessage({
  contentBlocks: [
    { type: "text", text: "Describe the content of this document." },
    { type: "file", fileId: "file-abc123" },
  ],
});
```

> [卡][View example trace](https://smith.langchain.com/public/8fffef05-95bc-44fe-be28-adad3025d12d/r)
>
> 为此示例打开公共 LangSmith 运行。

```ts Audio input theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { readFileSync } from "node:fs";

import { HumanMessage } from "langchain";

// From base64 data
const message = new HumanMessage({
  contentBlocks: [
    { type: "text", text: "Describe the content of this audio." },
    {
      type: "audio",
      mimeType: "audio/wav",
      data: readFileSync("./audio.wav").toString("base64"),
    },
  ],
});

// From provider-managed File ID
const fileIdMessage = new HumanMessage({
  contentBlocks: [
    { type: "text", text: "Describe the content of this audio." },
    { type: "audio", fileId: "file-abc123" },
  ],
});
```

> [卡][View example trace](https://smith.langchain.com/public/cd0dc765-2710-4dd5-a627-45407af6e3ed/r)
>
> 为此示例打开公共 LangSmith 运行。

```typescript Video input theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { readFileSync } from "node:fs";

import { HumanMessage } from "langchain";

// From base64 data
const message = new HumanMessage({
  contentBlocks: [
    { type: "text", text: "Describe the content of this video." },
    {
      type: "video",
      mimeType: "video/mp4",
      data: readFileSync("./video.mp4").toString("base64"),
    },
  ],
});

// From provider-managed File ID
const fileIdMessage = new HumanMessage({
  contentBlocks: [
    { type: "text", text: "Describe the content of this video." },
    { type: "video", fileId: "file-abc123" },
  ],
});
```> [!警告]
>
> 并非所有型号都支持所有文件类型。检查模型提供商的[reference](https://reference.langchain.com/python/integrations/)以了解支持的格式和大小限制。

### 内容块引用

内容块（在创建消息或访问`contentBlocks`字段时）表示为类型对象列表。列表中的每个项目必须遵守以下块类型之一：

> [手风琴] 核心
>
>> [手风琴] ContentBlock.Text
>>
>> **用途：** 标准文本输出
>>
>> **类型** `string` *必填*
>>
>> 始终`"text"`
>>
>> **文字** `string` *必填*
>>
>> 正文内容
>>
>> **注释** `Citation[]`
>>
>> 文本注释列表
>>
>> **示例：**
>>
>> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > {
> >     type: "text",
> >     text: "Hello world",
> >     annotations: []
> > }
> > ```
>
>> [手风琴] ContentBlock.Reasoning
>>
>> **目的：**模型推理步骤
>>
>> **类型** `string` *必填*
>>
>> 永远`"reasoning"`
>>
>> **推理** `string` *必填*
>>
>> 推理内容
>>
>> **示例：**
>>
>> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > {
> >     type: "reasoning",
> >     reasoning: "The user is asking about..."
> > }
> > ```
>
>> [手风琴] ContentBlock.Refusal
>>>> **目的：** 模型提供者报告的明确拒绝，例如 OpenAI `refusal` 内容部分、Anthropic `stop_reason: "refusal"` 或 Gemini 安全完成原因。 LangChain 不会检测模型以普通文本形式写入的拒绝。需要`@langchain/core>=1.3.7`。
>>
>> **类型** `string` *必填*
>>
>> 永远`"refusal"`
>>
>> **拒绝** `string` *必填*
>>
>> 拒绝消息，如果提供商未发送任何消息，则为空字符串
>>
>> **额外** `object`
>>
>> 其他特定于提供商的数据，例如 Anthropic 的拒绝 `category` 或 Gemini 的 `finishReason`
>>
>> **示例：**
>>
>> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > {
> >     type: "refusal",
> >     refusal: "",
> >     extras: { category: "cyber" }
> > }
> > ```> [手风琴] 多式联运
>
>> [手风琴] ContentBlock.Multimodal.Image
>>
>> **用途：** 图像数据
>>
>> **类型** `string` *必填*
>>
>> 永远`"image"`
>>
>> **网址** `string`
>>
>> 指向图像位置的 URL。
>>
>> **数据** `string`
>>
>> Base64 编码的图像数据。
>>
>> **文件ID** `string`
>>
>> 引用外部文件存储系统中的图像（例如，OpenAI或Anthropic的文件API）。
>>
>> **mimeType** `string`
>>
>> 图片[MIME type](https://www.iana.org/assignments/media-types/media-types.xhtml#image)（例如，`image/jpeg`、`image/png`）。对于 Base64 数据是必需的。
>
>> [手风琴] ContentBlock.Multimodal.Audio
>>
>> **用途：** 音频数据
>>
>> **类型** `string` *必填*
>>
>> 永远`"audio"`
>>
>> **网址** `string`
>>
>> 指向音频位置的 URL。
>>
>> **数据** `string`
>>
>> Base64 编码的音频数据。
>>
>> **文件ID** `string`
>>
>> 引用外部文件存储系统中的音频文件（例如OpenAI或Anthropic的文件API）。
>>
>> **mimeType** `string`
>>
>> 音频[MIME type](https://www.iana.org/assignments/media-types/media-types.xhtml#audio)（例如，`audio/mpeg`、`audio/wav`）。对于 Base64 数据是必需的。
>
>> [手风琴] ContentBlock.Multimodal.Video
>>
>> **用途：**视频数据
>>
>> **类型** `string` *必填*
>>
>> 永远`"video"`
>>
>> **网址** `string`
>>>> 指向视频位置的 URL。
>>
>> **数据** `string`
>>
>> Base64 编码的视频数据。
>>
>> **文件ID** `string`
>>
>> 引用外部文件存储系统中的视频文件（例如OpenAI或Anthropic的文件API）。
>>
>> **mimeType** `string`
>>
>> 视频 [MIME type](https://www.iana.org/assignments/media-types/media-types.xhtml#video)（例如，`video/mp4`、`video/webm`）。对于 Base64 数据是必需的。
>
>> [手风琴] ContentBlock.Multimodal.File
>>
>> **用途：** 通用文件（PDF等）
>>
>> **类型** `string` *必填*
>>
>> 始终`"file"`
>>
>> **网址** `string`
>>
>> 指向文件位置的URL。
>>
>> **数据** `string`
>>
>> Base64 编码的文件数据。
>>
>> **文件ID** `string`
>>
>> 引用外部文件存储系统中的文件（例如OpenAI或Anthropic的文件API）。
>>
>> **mimeType** `string`
>>
>> 文件[MIME type](https://www.iana.org/assignments/media-types/media-types.xhtml)（例如，`application/pdf`）。对于 Base64 数据是必需的。
>
>> [手风琴] ContentBlock.Multimodal.PlainText
>>
>> **用途：** 文档文本（`.txt`、`.md`）
>>
>> **类型** `string` *必填*
>>
>> 永远`"text-plain"`
>>
>> **文字** `string` *必填*
>>
>> 正文内容
>>
>> **标题** `string`
>>
>> 文字内容标题
>>
>> **mimeType** `string`
>>
>> 文本的[MIME type](https://www.iana.org/assignments/media-types/media-types.xhtml)（例如，`text/plain`、`text/markdown`）> [手风琴] 工具调用
>
>> [手风琴] ContentBlock.Tools.ToolCall
>>
>> **用途：**函数调用
>>
>> **类型** `string` *必填*
>>
>> 永远`"tool_call"`
>>
>> **姓名** `string` *必填*
>>
>> 调用的工具名称
>>
>> **参数** `object` *必填*
>>
>> 传递给工具的参数
>>
>> **id** `string` *必填*
>>
>> 该工具调用的唯一标识符
>>
>> **示例：**
>>
>> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > {
> >     type: "tool_call",
> >     name: "search",
> >     args: { query: "weather" },
> >     id: "call_123"
> > }
> > ```
>
>> [手风琴] ContentBlock.Tools.ToolCallChunk
>>
>> **用途：** 推流工具片段
>>
>> **类型** `string` *必填*
>>
>> 永远`"tool_call_chunk"`
>>
>> **姓名** `string`
>>
>> 被调用的工具名称
>>
>> **参数** `string`
>>
>> 部分工具参数（可能是不完整的 JSON）
>>
>> **id** `string`
>>
>> 工具调用标识符
>>
>> **索引** `number | string` *必填*
>>
>> 该块在流中的位置
>
>> [手风琴] ContentBlock.Tools.InvalidToolCall
>>
>> **目的：** 格式错误的调用
>>
>> **类型** `string` *必填*
>>
>> 永远`"invalid_tool_call"`
>>
>> **姓名** `string`
>>
>> 调用失败的工具名称
>>
>> **参数** `string`
>>
>> 无法解析的原始参数
>>
>> **错误** `string` *必填*
>>>> 错误描述
>>
>> **常见错误：** 无效 JSON、缺少必填字段

> [accordion] 服务器端工具执行
>
>> [手风琴] ContentBlock.Tools.ServerToolCall
>>
>> **用途：** 在服务器端执行的工具调用。
>>
>> **类型** `string` *必填*
>>
>> 永远`"server_tool_call"`
>>
>> **id** `string` *必填*
>>
>> 与工具调用相关的标识符。
>>
>> **姓名** `string` *必填*
>>
>> 需要调用的工具的名称。
>>
>> **参数** `string` *必填*
>>
>> 部分工具参数（可能是不完整的 JSON）
>
>> [手风琴] ContentBlock.Tools.ServerToolCallChunk
>>
>> **用途：**流式传输服务端工具调用片段
>>
>> **类型** `string` *必填*
>>
>> 永远`"server_tool_call_chunk"`
>>
>> **id** `string`
>>
>> 与工具调用相关的标识符。
>>
>> **姓名** `string`
>>
>> 被调用的工具名称
>>
>> **参数** `string`
>>
>> 部分工具参数（可能是不完整的 JSON）
>>
>> **索引** `number | string`
>>
>> 该块在流中的位置
>
>> [手风琴] ContentBlock.Tools.ServerToolResult
>>
>> **用途：** 搜索结果
>>
>> **类型** `string` *必填*
>>
>> 永远`"server_tool_result"`
>>>> **tool_call_id** `string` *必填*
>>
>> 相应服务器工具调用的标识符。
>>
>> **id** `string`
>>
>> 与服务器工具结果关联的标识符。
>>
>> **状态** `string` *必填*
>>
>> 服务器端工具的执行状态。 `"success"` 或 `"error"`。
>>
>> **输出**
>>
>> 执行工具的输出。

> [手风琴] 特定于提供商的块
>
>> [手风琴] ContentBlock.NonStandard
>>
>> **用途：** 提供商特定的逃生舱口
>>
>> **类型** `string` *必填*
>>
>> 始终`"non_standard"`
>>
>> **值** `object` *必填*
>>
>> 提供商特定的数据结构
>>
>> **用途：** 用于实验性或提供商独有的功能
>
> 其他特定于提供商的内容类型可以在每个模型提供商的[reference documentation](/oss/javascript/integrations/providers/overview) 中找到。

在导入 [⟦T212⟧](https://reference.langchain.com/javascript/langchain-core/messages/ContentBlock) 类型时，上述每个内容块都可以作为类型单独寻址。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { ContentBlock } from "langchain";

// Text block
const textBlock: ContentBlock.Text = {
    type: "text",
    text: "Hello world",
}

// Image block
const imageBlock: ContentBlock.Multimodal.Image = {
    type: "image",
    url: "https://example.com/image.png",
    mimeType: "image/png",
}
```

> [!提示]
>
> 查看[API reference](https://reference.langchain.com/javascript/langchain-core/messages)中的规范类型定义。> [!注意]
>
> 内容块作为 LangChain v1 中消息的新属性引入，以标准化跨提供商的内容格式，同时保持与现有代码的向后兼容性。
>
> 内容块并不是 [⟦T213⟧](https://reference.langchain.com/javascript/langchain-core/messages/BaseMessage) 属性的替代品，而是一个可用于以标准化格式访问消息内容的新属性。

## 通知

代理工具有时会添加用户未键入的人工消息，例如后台任务更新或对话摘要。通知元数据标记这些消息，以便您的前端可以以不同于用户输入的方式显示它们。中间件还可以标记它创建的工具消息，而不是运行该工具。

> [!注意]
>
> 通知元数据需要`@langchain/core>=1.3.2`。标记 `ToolMessage` 需要 `@langchain/core>=1.4.2`。

`addNotificationMetadata` 返回 `HumanMessage` 或 `ToolMessage` 的副本，其中 `source` 命名添加它的功能，以及带有该功能字段的可选 `data`：

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { HumanMessage, addNotificationMetadata } from "@langchain/core/messages";

const notification = addNotificationMetadata(
  new HumanMessage("Background task t_42 finished."),
  { source: "background_job", data: { task_id: "t_42", status: "success" } },
);
```

`getNotificationMetadata` 返回通知的 `source` 和 `data`，或任何其他消息的 `undefined`：

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { getNotificationMetadata } from "@langchain/core/messages";

for (const message of messages) {
  const metadata = getNotificationMetadata(message);
  if (metadata === undefined) {
    console.log(message.text); // A regular message
  } else {
    console.log(`[${metadata.source}]`, metadata.data);
  }
}
```元数据不会更改消息内容：模型读取写入的内容。 LangChain 的聊天模型集成不会将元数据发送到模型。任何可以向线程发送输入的人都可以设置它，因此不要用它来决定是否信任消息。通知可以是工具消息，因此在将通知显示为用户输入之前请检查消息类型。

LangChain通知来源包括：

|来源 |添加时间 |详情 |
| - | - | - |
| `hitl_interrupt_decision` |人机循环中间件为 `reject` 或 `respond` 决策创建工具消息。 `data` 有 `decision`。 | [Interrupt decision types](/oss/javascript/langchain/human-in-the-loop#interrupt-decision-types) |
| `summarization` |摘要中间件汇总对话历史记录。 | [Summarization](/oss/javascript/langchain/middleware/built-in#summarization) |

Deep Agents通知来源包括：

|来源 |添加时间 |详情 |
| - | - | - |
| `async_subagent` |异步子代理任务完成、失败或等待输入。 `data` 是任务事件。 | [Async subagents](/oss/javascript/deepagents/async-subagents#understand-the-lifecycle) |
| `summarization` |代理总结对话历史记录。 | [Summarization](/oss/javascript/deepagents/context-engineering#summarization) |
| `pinned_skill` |代理在对话中添加了一项固定技能。 | [Pin skills](/oss/javascript/deepagents/skills#pin-skills) |

## 序列化您可以将消息序列化为普通对象进行存储，然后反序列化回消息实例。这对于保留对话历史记录和恢复会话非常有用。

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { HumanMessage } from "@langchain/core/messages";
import { load } from "@langchain/core/load";

const message = new HumanMessage("What is the capital of France?");

// Serialize to a plain object
const serialized = message.toJSON();

// Deserialize back to a message object
const restored = await load<HumanMessage>(JSON.stringify(serialized));
```

> [!警告]
>
> **`load()` 通过实例化类和调用构造函数来反序列化数据。切勿对不受信任或用户提供的输入调用 `load()`。** 仅反序列化源自您控制的源（例如您自己的数据库）的数据。

## 与聊天模型一起使用

[Chat models](/oss/javascript/langchain/models) 接受一系列消息对象作为输入并返回 [⟦T238⟧](https://reference.langchain.com/javascript/langchain-core/messages/AIMessage) 作为输出。交互通常是无状态的，因此简单的对话循环涉及调用具有不断增长的消息列表的模型。

请参阅以下指南以了解更多信息：

* [persisting and managing conversation histories](/oss/javascript/langchain/short-term-memory)的内置功能
* 管理上下文窗口的策略，包括[trimming and summarizing messages](/oss/javascript/langchain/short-term-memory#common-patterns)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langchain/messages.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。