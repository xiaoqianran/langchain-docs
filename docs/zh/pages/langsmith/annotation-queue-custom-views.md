<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Build custom views for annotation queues | https://docs.langchain.com/langsmith/annotation-queue-custom-views -->

# 为注释队列构建自定义视图

使用 Engine 构建自定义视图，以控制运行和线程在注释队列中向审阅者显示的方式。

*自定义视图* 将 [annotation queue](/langsmith/annotation-queues) 中间窗格中的默认跟踪视图替换为您向 [Engine](/langsmith/ask-engine) 描述的显示。使用一个仅向审阅者显示他们需要评分的内容，例如没有工具调用的聊天记录或问答卡。

自定义视图仅用于显示。它无法调用 LangSmith API 或网络，并且不会更改项目列表、标题或审阅者提交的反馈。自定义视图是工作区资源，因此一个视图可以为多个队列提供服务。

Custom views succeed [custom output rendering](/langsmith/custom-output-rendering), which will be deprecated.队列可以使用其中之一，但不能同时使用两者。

> [!注意]
>
> LangSmith Cloud 上默认启用自定义视图。在自托管 LangSmith 上，自定义视图需要 v0.18 或更高版本以及 [Engine chat enabled](/langsmith/self-host-insights-chat)。

## 要求

* 创建、编辑、重命名或删除队列的自定义视图需要该队列的 `annotation-queues:update` 权限。
* 从工作区删除视图也需要 `annotation-queues:delete` 权限。
* 自定义视图仅适用于 [single-run annotation queues](/langsmith/annotation-queues#single-run-annotation-queues)，不适用于成对队列。

## Create a custom view要为队列创建自定义视图：

1. 打开注释队列。
2. 在项目标题中，打开 **自定义视图** 开关。如果队列还没有视图，该窗格将显示**没有为此注释队列配置自定义视图**。
3. 单击**新建自定义视图**。聊天面板打开，引擎询问 **审阅者应该看到什么？**
4. Describe the view, or pick a suggestion such as **Show it as a chat conversation**, **Summarize as a Q\&A card**, or **Hide tool calls and system messages**.
5. 检查实时预览，该预览呈现当前队列项目。继续描述引擎的更改，直到视图看起来正确为止。
6. 单击“**保存**”，在“**为自定义视图命名**”对话框中输入名称，然后单击“**保存视图**”。

在单击“**保存**”之前，不会保存任何内容。要放弃草稿，请单击“**取消**”。

一个视图呈现队列中的每一项。当队列同时容纳运行和线程时，请要求引擎处理这两种项目类型。

## 跨队列重用视图

要附加工作区中已存在的视图，请执行以下操作之一：* 在空的自定义视图窗格中，单击“**使用现有视图**”并选择视图。
* 在队列设置中的 **自定义视图** 下，从 **选择自定义视图** 选择器中选择视图。

当队列的 [custom output rendering](/langsmith/custom-output-rendering#for-annotation-queues) 打开时，设置选择器被禁用。关闭自定义输出渲染以使用自定义视图。

## 编辑或管理视图

打开 **自定义视图** 后，单击项目标题中的 **编辑** 以打开视图菜单：

* **编辑当前视图**：使用引擎重新打开保存的视图并描述更改。
* **重命名视图**：更改名称。新名称显示在使用该视图的每个队列上。
* **新的自定义视图**：为此队列构建不同的视图。
* **删除自定义视图**：从该队列中分离视图。该视图保留在其他队列的工作区中。
* **删除视图**：从工作区中删除视图。这会将其从使用它的每个队列中删除，并且无法撤消。

当您将编辑保存到其他队列也使用的视图时，LangSmith 会询问如何应用它们：

* **更新所有队列**：更改共享视图出现的所有位置。
* **另存为新视图**：保存仅此队列使用的副本。

## 在默认视图和自定义视图之间切换项目标题中的 **自定义视图** 切换器可在默认跟踪视图和队列的自定义视图之间切换。当队列具有自定义视图时，审阅者将从其开始。 LangSmith 记住每个队列中每个审阅者的选择。

## 另请参阅

* [Use annotation queues](/langsmith/annotation-queues)
* [Chat with Engine](/langsmith/ask-engine)
* [Custom apps](/langsmith/custom-apps)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/annotation-queue-custom-views.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。