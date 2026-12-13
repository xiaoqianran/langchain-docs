<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Message queues | https://docs.langchain.com/oss/javascript/langchain/frontend/message-queues -->

# 消息队列

将多条消息排队并在代理按顺序处理时管理它们

消息队列允许用户快速连续发送多条消息，而无需等待代理完成当前消息的处理。每条消息都会立即接受，排队等候活动线程，并按顺序进行处理，从而使您能够完全了解和控制待处理的工作。

> [!注意]
>
> 此功能需要[LangGraph Agent Server](/oss/javascript/langgraph/local-server)。使用 `langgraph dev` 或 [deploy it to LangSmith](/langsmith/deploy-overview) 在本地运行代理以使用此模式。

## 为什么要使用消息队列？

在典型的聊天界面中，用户必须等待代理完成响应才能发送另一条消息。这会在多种情况下产生摩擦：

* **批量问题**：用户想要一次提出五个相关问题，而不是等待每个答案
* **后续链**：在代理仍在工作时提交澄清或其他上下文
* **自动化测试序列**：以编程方式发送一系列提示来验证代理行为
* **数据输入工作流程**：依次输入结构化输入进行处理消息队列通过立即接受所有提交并按顺序处理它们来解决这个问题。

这是一个代理用户体验原语，而不是一个装饰性的聊天功能。默认情况下，
队列驻留在服务器上，因此排队的消息在重新加载后仍然存在并显示在
其他选项卡。您的 UI 可以显示待处理的工作、取消过时的请求并保留
当前运行继续时，作曲家处于活动状态。

## 它是如何工作的

运行流时提交的消息在队列中等待并在运行时启动
当前运行结束。默认情况下，每个排队的消息都是等待运行的
服务器的线程队列。将 `queue: "local"` 传递到 `useStream` 以保留
相反，在页面中排队，重新加载后会丢弃该队列。

要停止当前运行并立即开始新消息，请传递
`multitaskStrategy: "interrupt"` 提交。然后服务器也取消
线程上排队的运行。

使用 `useSubmissionQueue(stream)` 读取队列状态：|物业 |类型 |描述 |
| - | - | - |
| `queue.entries` | `readonly SubmissionQueueEntry[]` |待处理队列条目，最旧的在前 |
| `queue.size` | `number` |当前队列中的条目数 |
| `queue.cancel(id)` | `(id: string) => Promise<boolean>` |删除一项并取消其在服务器上的运行。当没有条目具有该 ID 时解析为 `false` |
| `queue.clear()` | `() => Promise<void>` |删除所有条目并取消其运行。目前的运行仍在继续|

每个[SubmissionQueueEntry](https://reference.langchain.com/javascript/langchain-react/SubmissionQueueEntry)对象包含：

|领域 |类型 |描述 |
| - | - | - |
| `id` | `string` |此队列条目的唯一标识符 |
| `runId` | `string \| undefined` |当条目在服务器队列中等待时，排队运行的 ID |
| `values` | `object` |提交的输入值（包括消息）|
| `options` | `object` |提交时通过的任何其他选项 |
| `createdAt` | `Date` |条目创建时间 |

## 设置`useStream`

将 [⟦T31⟧](https://reference.langchain.com/javascript/langchain-react/index/useStream) 连接到您的代理，然后将流传递给
`useSubmissionQueue`。跑步时调用 `stream.submit()` 发送消息
进步。每个人都在活跃的运行后面等待。阅读 `queue.entries` 并
`queue.size` 渲染待处理的工作，并使用 `queue.cancel()` 或 `queue.clear()`
在开始处理之前删除项目。

> [!注意]
>
> 代码示例使用 `useStream<typeof myAgent>` 来实现类型安全的流状态。请参阅 [Python](/oss/python/langchain/frontend/overview#type-inference) 或 [JavaScript](/oss/javascript/langchain/frontend/overview#type-inference) 后端的类型推断。

```tsx theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { useStream, useSubmissionQueue } from "@langchain/react";

function Chat() {
  const stream = useStream<typeof myAgent>({
    apiUrl: "http://localhost:2024",
    assistantId: "simple_agent",
  });
  const queue = useSubmissionQueue(stream);

  const handleSubmit = (text: string) => {
    stream.submit({
      messages: [{ type: "human", content: text }],
    });
  };

  return (
    <div>
      <MessageList messages={stream.messages} />
      {queue.size > 0 && <QueueList queue={queue} />}
      <ChatInput onSubmit={handleSubmit} />
    </div>
  );
}
```## 显示队列

构建一个 `QueueList` 组件，用取消按钮显示每条待处理消息。这使用户可以了解正在等待的内容，并能够删除不再需要的项目。

```tsx theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import type { UseSubmissionQueueReturn } from "@langchain/react";

type QueuedInput = { messages?: { content?: unknown }[] };

function QueueList({ queue }: { queue: UseSubmissionQueueReturn<QueuedInput> }) {
  return (
    <div className="queue-panel">
      <div className="queue-header">
        <span>Queued messages ({queue.size})</span>
        <button onClick={() => queue.clear()}>Clear all</button>
      </div>
      <ul className="queue-entries">
        {queue.entries.map((entry) => {
          const content = entry.values?.messages?.at(-1)?.content;
          const text = typeof content === "string" ? content : "Pending...";
          return (
            <li key={entry.id} className="queue-entry">
              <span className="queue-text">{text}</span>
              <span className="queue-time">
                {entry.createdAt.toLocaleTimeString()}
              </span>
              <button
                className="queue-cancel"
                onClick={() => queue.cancel(entry.id)}
              >
                Cancel
              </button>
            </li>
          );
        })}
      </ul>
    </div>
  );
}
```

> [!提示]
>
> 将每条排队消息的前几个字符显示为预览，以便用户可以快速识别要取消的项目，而无需阅读完整消息。

## 取消排队消息

您有两个级别的取消：

### 取消单个条目

按 ID 从队列中删除特定消息，这也会取消其在服务器上的运行。代理会跳过它并移至下一个条目。当没有条目具有该 ID 时，`cancel` 解析为 `false`。

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
await queue.cancel(entryId);
```

### 清除整个队列

立即删除所有待处理的消息。当用户更改上下文或想要重新开始时很有用。

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
await queue.clear();
```

> [!注意]
>
> 取消队列条目仅影响尚未开始的消息
> 处理**。如果代理已经在处理消息，则将其取消
> 队列没有任何作用。使用`stream.stop()`中断当前运行。

## 使用 `onCreated` 链接后续提交当服务器接受钩子启动的运行（带有运行的 `runId`）时，将触发 `useStream` 的 `onCreated` 选项。从中提交后续消息以构建多步骤工作流程，其中下一个问题取决于之前提交的内容是否被接受。

```tsx theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { useRef } from "react";
import { useStream } from "@langchain/react";

function Chat() {
  const followUps = useRef<string[]>([]);

  const stream = useStream<typeof myAgent>({
    apiUrl: "http://localhost:2024",
    assistantId: "simple_agent",
    onCreated({ runId }) {
      console.log("Run created:", runId);
      for (const text of followUps.current.splice(0)) {
        void stream.submit({ messages: [{ type: "human", content: text }] });
      }
    },
  });

  const askWithFollowUp = () => {
    followUps.current = ["Give me a simple analogy."];
    void stream.submit({
      messages: [{ type: "human", content: "What is quantum computing?" }],
    });
  };

  return <button onClick={askWithFollowUp}>Ask about quantum computing</button>;
}
```

这种模式自然会排满队列。第一条消息开始处理
立即，后续的在其后面排队。

## 启动一个新线程

当用户想要开始新的对话时，更新反应式 `threadId`
您传递到流中。传递 `null` 会清除当前线程绑定。
下一次提交将创建一个新线程。切换线程会丢弃消息
该页面排队等待前一个线程并取消它们在服务器上的运行。

```tsx theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
function NewThreadButton() {
  const [threadId, setThreadId] = useState<string | null>(null);
  const stream = useStream<typeof myAgent>({
    apiUrl: "http://localhost:2024",
    assistantId: "simple_agent",
    threadId,
    onThreadId: setThreadId,
  });

  return (
    <button onClick={() => setThreadId(null)}>
      New conversation
    </button>
  );
}
```

## 最佳实践* **限制队列大小**：虽然客户端对队列大小没有硬性限制，
  请注意，过大的队列会降低用户体验。考虑
  当队列超过合理阈值（例如 10
  项）。
* **显示队列位置**：对每个排队的项目进行编号，以便用户了解处理顺序。
* **保留输入焦点**：提交后保持输入字段焦点，以便用户可以立即键入下一条消息。
* **动画过渡**：当项目开始处理时，将项目从队列面板平滑地移动到消息列表中。
* **优雅地处理错误**：如果排队的消息失败，则在不阻止后续队列条目的情况下显示错误。
* **消除快速提交**：对于自动或编程提交，请在消息之间添加一点延迟，以避免服务器不堪重负。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langchain/frontend/message-queues.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。