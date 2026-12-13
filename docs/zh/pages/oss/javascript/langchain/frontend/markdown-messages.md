<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Markdown messages | https://docs.langchain.com/oss/javascript/langchain/frontend/markdown-messages -->

# 降价消息

将 LLM 响应呈现为丰富的、格式化的 Markdown 并具有适当的流支持

LLM 自然会生成 Markdown 格式的文本，包括标题、列表、代码块、
表格和内联格式。将此内容呈现为纯文本会浪费
模型提供的结构。该模式向您展示了如何解析和渲染
当它从代理流出时，实时在 React 应用程序中进行降价。

## Markdown 渲染是如何工作的

渲染管线分为三个步骤：

1. **接收：** [⟦T3⟧](https://reference.langchain.com/javascript/langchain-react/index/useStream) 将流式文本累积到 `msg.text` 中
   每一条人工智能消息，都会随着新代币的到来而进行反应性更新。
2. **解析：** Markdown 解析器将原始文本转换为 HTML（或 React
   元素树）。这会在每次更新时运行，但对于聊天长度而言速度足够快
   内容 (\< 5ms for a 5 KB message).
3. **Render:** React renders the parsed output into the DOM with virtual DOM
   diffing.

## Setting up ⟦T5⟧

The markdown pattern uses a simple chat agent with no special configuration.
Wire up ⟦T33⟧ with your agent URL and assistant ID.

> [!注意]
>
> 代码示例使用 `useStream<typeof myAgent>` 来实现类型安全的流状态。请参阅 [Python](/oss/python/langchain/frontend/overview#type-inference) 或 [JavaScript](/oss/javascript/langchain/frontend/overview#type-inference) 后端的类型推断。

```tsx theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { useStream } from "@langchain/react";
import { AIMessage, HumanMessage } from "langchain";

const AGENT_URL = "http://localhost:2024";

export function Chat() {
  const stream = useStream<typeof myAgent>({
    apiUrl: AGENT_URL,
    assistantId: "simple_agent",
  });

  return (
    <div>
      {stream.messages.map((msg) => {
        if (AIMessage.isInstance(msg)) {
          return <Markdown key={msg.id}>{msg.text}</Markdown>;
        }
        if (HumanMessage.isInstance(msg)) {
          return <p key={msg.id}>{msg.text}</p>;
        }
      })}
    </div>
  );
}
```

## 选择 Markdown 库

将 `react-markdown` 与 `remark-gfm` 插件一起使用。 `react-markdown` 转换
markdown 直接到 React 元素，因此输出通过虚拟 DOM
没有 `dangerouslySetInnerHTML` 的 diffing，并且不需要 HTML 清理。
`remark-gfm` 添加了 GitHub 风格的 Markdown。

## 构建 Markdown 组件```tsx theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import ReactMarkdown from "react-markdown";
import remarkGfm from "remark-gfm";

export function Markdown({ children }: { children: string }) {
  return (
    <div className="markdown-content">
      <ReactMarkdown remarkPlugins={[remarkGfm]}>
        {children}
      </ReactMarkdown>
    </div>
  );
}
```

## 清理 HTML 输出

如果您将解析后的 Markdown 渲染为原始 HTML，例如使用 `marked`
和`dangerouslySetInnerHTML`，您必须净化输出以防止
跨站点脚本（XSS）。 LLM 回复可能包含任意文本，包括
Markdown 解析器可以将其转换为可执行 HTML 的标记。

使用`dompurify`去除危险元素：

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import DOMPurify from "dompurify";

const safeHtml = DOMPurify.sanitize(rawHtml);
```

DOMPurify 删除 `<script>` 标签、`onclick` 属性、`javascript:` URL、
和其他 XSS 向量，同时保留安全的降价输出，如标题，
列表、代码块、表格和链接。

> [!注意]
>
> React 的 `react-markdown` 不需要 `dompurify` 因为它产生 React
> 直接元素，不涉及原始 HTML 注入。

## 流媒体注意事项

当每个令牌到达时，`useStream` 会反应性地更新 `msg.text`。降价
组件在每次更新时都会重新解析。对于典型的聊天消息，这是
表演者：

* `marked` 解析速度为 \~1 MB/s。 5 KB 消息需要 \< 5ms
* ⟦T24⟧ + remark pipeline is similarly fast for chat-length content
* The browser's layout engine handles the DOM update efficiently

For very long responses (> 50 KB），请考虑以下优化：

* **节流渲染：** 使用 `requestAnimationFrame` 以 60fps 批量更新
  而不是在每个令牌上重新渲染
* **增量解析：**仅解析新内容并附加到渲染的内容
  缓冲区（高级，聊天 UI 通常不需要）> [!注意]
>
> 对于大多数聊天应用程序，重新解析完整消息的简单方法
> 每个令牌就足够了。仅当您观察到卡顿滚动或
> 消息很长时丢帧。

## 最佳实践

* **当你渲染解析的 markdown 时，总是清理原始 HTML：**
  `dangerouslySetInnerHTML`，始终通过`dompurify`运行解析的输出。
  永远不要相信来自带有 LLM 输出的 Markdown 解析器的原始 HTML。
* **启用 GFM：** GitHub Flavored Markdown 添加表格、删除线、任务
  列表和自动链接。这些功能是法学硕士常用的。
* **处理空内容：**在解析之前检查空字符串以避免
  渲染空容器。
* **保留单换行符：** LLM 经常使用单换行符进行视觉处理
  分离。添加`remark-breaks`插件（或`marked`中的`breaks: true`）
  它们呈现为 `<br>` 而不是被忽略。
* **聊天上下文的样式：** 使用适合的紧凑边距和尺寸
  聊天气泡，而不是全角文章布局。
* **使用丰富的内容进行测试：** 使用标题、嵌套列表验证渲染，
  具有长行、宽表和块引用的代码块以捕获溢出
  或布局问题。

***[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langchain/frontend/markdown-messages.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。