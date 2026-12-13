<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Join & rejoin streams | https://docs.langchain.com/oss/javascript/langchain/frontend/join-rejoin -->

# 加入和重新加入流

与正在运行的代理流断开连接并重新连接

通过加入和重新加入，您可以在不停止代理的情况下断开与正在运行的代理流的连接，然后稍后重新连接到它。当客户端离开时，代理继续在服务器端执行，并且您可以准确地从上次中断的位置继续执行流。

> [!注意]
>
> 此功能需要[LangGraph Agent Server](/oss/javascript/langgraph/local-server)。使用 `langgraph dev` 或 [deploy it to LangSmith](/langsmith/deploy-overview) 在本地运行代理以使用此模式。

## 为什么加入和重新加入？

传统的流 API 将客户端和服务器紧密耦合：如果客户端断开连接，流就会丢失。加入和重新加入打破了这种耦合，从而实现了几种重要的模式：* **网络中断**：在手机信号塔或 Wi-Fi 网络之间移动的移动用户可以无缝恢复
* **页面导航**：用户离开聊天页面并稍后返回而不会丢失进度
* **移动后台**：被操作系统暂停的应用程序可以在前台时重新加入流
* **长时间运行的任务**：代理执行多分钟的操作（研究、代码生成、数据分析），用户无需保持页面打开
* **多设备切换**：在手机上开始对话，在桌面上重新加入

## 核心概念

加入/重新加入模式使用以下选项和方法：

|方法/选项|目的|
| - | - |
| `threadId` |将流绑定到您想要观察的LangGraph线程 |
| `onThreadId` |保留新创建的线程 ID，以便重新挂载可以重新连接 |
| `stream.disconnect()` |离开流客户端，而代理继续在服务器端运行 |
| `stream.hydrate()` |再次读取该线程并加入其正在运行的运行 |
|使用相同的`threadId`重新安装|导航或页面重新加载后重新附加到正在进行的工作 |> [!注意]
>
> **加入/重新加入使用 `stream.disconnect()`，而不是 `stream.stop()`。** 默认情况下，`stream.stop()` **取消活动运行**：它会断开客户端连接*并*取消服务器上的运行。对于加入/重新加入，请致电 `stream.disconnect()`（`stop({ cancel: false })` 的别名），以便客服人员在您离开时继续处理。
>
> 要从应用程序代码中显式取消执行，请使用 `stream.stop()` 或 [⟦T16⟧](https://reference.langchain.com/javascript/langchain-langgraph-sdk/client/RunsClient/cancel)。

## 设置`useStream`

关键的设置步骤是坚持`threadId`。当组件重新安装时
相同的线程 ID，流附加到线程的当前状态和任何
飞行中运行。

> [!注意]
>
> 代码示例使用 `useStream<typeof myAgent>` 来实现类型安全的流状态。请参阅 [Python](/oss/python/langchain/frontend/overview#type-inference) 或 [JavaScript](/oss/javascript/langchain/frontend/overview#type-inference) 后端的类型推断。

```tsx theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { useStream } from "@langchain/react";
import { useCallback, useState } from "react";

function Chat() {
  const [connected, setConnected] = useState(true);
  const [threadId, setThreadId] = useState<string | null>(
    () => sessionStorage.getItem("activeThreadId"),
  );

  const stream = useStream<typeof myAgent>({
    apiUrl: "http://localhost:2024",
    assistantId: "join_rejoin",
    threadId,
    onThreadId(id) {
      setThreadId(id);
      if (id) sessionStorage.setItem("activeThreadId", id);
    },
  });

  const disconnect = useCallback(() => {
    void stream.disconnect();
    setConnected(false);
  }, [stream]);

  const rejoin = useCallback(async () => {
    await stream.hydrate();
    setConnected(true);
  }, [stream]);

  return (
    <div>
      <ConnectionStatus connected={connected} />
      <MessageList messages={stream.messages} />
      <ChatControls
        stream={stream}
        threadId={threadId}
        connected={connected}
        onDisconnect={disconnect}
        onRejoin={rejoin}
      />
    </div>
  );
}
```

## 提交消息

正常提交消息。线程 ID 绑定允许稍后重新挂载
重新连接到同一对话：

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
stream.submit({ messages: [{ type: "human", content: text }] });
```

## 断开与流的连接

调用 `stream.disconnect()` 离开流而不取消运行。代理继续在服务器端进行处理。

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
await stream.disconnect();
// equivalent to: await stream.stop({ cancel: false })
```

不要在这里使用`stream.stop()`。默认情况下，它会取消服务器上的运行。

调用`disconnect()`后：* `stream.isLoading` 变为 `false`
* 你自己的`connected`标志也应该变成`false`
* 已显示的消息会保留，但回复中途被切断并消失
* 代理继续在服务器上运行
* 在您重新加入之前不会有新的代币流

## 重新加入流

调用`stream.hydrate()`再次读取线程并加入其正在运行的run：

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
await stream.hydrate();
setConnected(true);
```

使用保存的线程 ID 挂载的组件，例如在导航后
或者页面重新加载，以同样的方式加入正在运行的运行。

重新加入后：

* `connected` 变为 `true`
* 断开连接时生成的任何消息都会被传递
* 新的流媒体消息实时恢复
* 如果代理仍在运行，则`stream.isLoading`变为`true`；如果有
  已经完成，您立即收到最终状态

## 最佳实践* **使用 `disconnect()` 加入/重新加入，`stop()` 取消**：导航离开或后台应用程序应调用 `stream.disconnect()`。面向用户的“停止”或“取消”按钮应调用`stream.stop()`（或[⟦T36⟧](https://reference.langchain.com/javascript/langchain-langgraph-sdk/client/RunsClient/cancel)）。
* **始终保存线程ID**：没有它，重新加入是不可能的。使用组件状态和持久存储来实现弹性。
* **显示清晰的连接状态**：用户应该始终知道他们是否正在接收实时更新或查看快照。
* **可见性更改时自动重新加入**：使用页面可见性 API 在用户返回选项卡时自动重新加入。
* **设置合理的超时**：如果重新加入尝试花费的时间太长，则回退到获取线程历史记录。
* **清理陈旧线程**：当用户重新启动或后端报告线程不可用时，删除持久的线程ID。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langchain/frontend/join-rejoin.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。