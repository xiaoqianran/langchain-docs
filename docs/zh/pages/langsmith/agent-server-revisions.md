<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Agent Server revisions | https://docs.langchain.com/langsmith/agent-server-revisions -->

# 代理服务器修订

在 LangSmith 云上创建和管理代理服务器的修订。

修订将应用程序的版本部署到 LangSmith 云上的现有代理服务器。创建修订版以发布代码更改，而无需创建另一个代理服务器。

## 创建修订版

当您 [create an Agent Server](/langsmith/deploy-to-cloud) 时，LangSmith 创建其第一个修订版。使用 LangSmith UI 或 LangGraph CLI 创建后续修订。

> [标签] LangSmith 用户界面
>
> 从 [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-agent-server-revisions)，选择 **代理服务器**，然后选择一个代理服务器。
>
> 1. 在 **修订版** 部分的 **详细信息** 下方，选择 **+ 新修订版**。
> 2. 在 **New Revision** 模式中，指定 [API configuration file](/langsmith/cli#configuration-file) 的完整路径，包括文件名。例如，如果文件位于存储库根目录中，请输入 `langgraph.json`。
> 3. 选择是否通过[Studio](/langsmith/studio)共享代理服务器。
> 4. 添加、删除或更新环境变量和机密。该表格不显示存储的值。将值保留为**未更改**以保留它，或输入新值以替换它。有关更多信息，请参阅[Environment variables](/langsmith/env-var-cloud)。
> 5. 选择**提交**。 LangSmith 将修订排队以进行部署。> [选项卡] LangGraph CLI
>
> 从项目目录再次运行 `langgraph deploy`。该命令按名称查找现有代理服务器，并使用最新的代码更改创建修订版：
>
> ```shell theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> langgraph deploy
> ```
>
> 要按 ID 定位代理服务器，请运行：
>
> ```shell theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> langgraph deploy --agent-server-id <AGENT_SERVER_ID>
> ```
>
> 要查看代理服务器 ID，请运行：
>
> ```shell theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> langgraph deploy list
> ```
>
>> [!注意]
>>
>> CLI 更新支持取决于代理服务器的源和构建模式，而不仅仅是其创建位置。推送到托管注册表的本地构建需要 `internal_docker` 源。对于使用您管理的注册表的代理服务器，请使用 `--push-to` 或 `--image-uri`。请参阅[CLI reference](/langsmith/cli#deploy)。

## 更新具有活动运行的代理服务器

更新为活动后台运行提供了时间，以便在旧版本关闭之前停止运行。您无需等待每次运行完成后再创建修订。

一旦新版本正常运行，LangSmith 就会向旧版本发送关闭信号。关闭宽限期默认为`180`秒。配置 [⟦T9⟧](/langsmith/env-var-cloud#bg_job_shutdown_grace_period_secs) 为更长的运行提供更多时间。在 LangSmith Cloud 上，Pod 终止宽限期的上限为一小时。 LangSmith 预留了部分时间用于停机清理，因此工人只有不到一个小时的时间来排空。

### 从检查点恢复耗尽的运行当启用耗尽运行恢复时，旧版本会要求符合条件的运行在其下一个超级步边界处停止。运行必须完成第一步才能耗尽，因此第一步超过宽限期的运行将被取消：

* **耗尽运行**：每次运行都会返回到`pending`。下一个可用的工作线程将从运行的最新检查点恢复，而不重复检查点工作。消耗会计入 [⟦T11⟧](/langsmith/env-var-cloud#bg_job_max_drains) 设置的每次运行限制，默认为 `50`。它不计入[⟦T13⟧](/langsmith/env-var-cloud#bg_job_max_retries)。
* **宽限期结束时仍在步骤内运行**：服务器取消它们并将它们返回到`pending`以重试。如果 Python 运行写入了线程的最新检查点，工作线程将使用它来恢复，而无需重新发送原始输入或命令。

> [!注意]
>
> 恢复运行需要 Postgres 支持的 `langgraph>=1.2.15` 部署。第一个支持它的稳定版本是 Agent Server v0.17.0，带有 [⟦T16⟧](/langsmith/env-var-cloud#ff_resume_drained_runs) 标志。在 v0.17.0 到 v0.19.x 中，将标志设置为 `true` 将其打开。从 v0.20.0rc1 开始默认启用。关闭时，服务器会为 JavaScript 和无状态运行提供完成的宽限期，而不是请求耗尽。无状态运行没有可从中恢复的检查点。

有关图形代码如何响应耗尽请求的信息，请参阅[Graceful shutdown](/oss/python/langgraph/fault-tolerance#graceful-shutdown)。

### 重试运行而不恢复耗尽运行

当耗尽运行恢复被禁用时，旧工作线程会等待活动运行在宽限期内完成：

* **在宽限期内完成的运行**：在旧版本上完成。
* **超过宽限期的运行**：服务器取消它们并将它们返回到`pending`重试。工作线程再次发送原始输入或命令，但如果从同一运行加载检查点，Python 图形仍然可以恢复。如果没有可恢复的检查点，重试可能会重复之前的工作。 `BG_JOB_MAX_RETRIES` 限制尝试的总次数，包括第一次，默认为`3`。

### 部署的最佳实践* **保持检查点与新代码兼容。** 恢复的运行可以在新版本上执行。保留现有检查点仍然引用的节点名称和状态字段。请参阅[LangGraph backward compatibility](/oss/python/langgraph/backward-compatibility)，了解安全地更改图形和状态的模式。
* **使外部副作用幂等。** 最后一个检查点之后的工作可以再次运行。例如，使用[stable idempotency keys](/oss/python/langgraph/fault-tolerance#protect-side-effects-with-an-idempotency-key)来避免重复的外部写入。
* **根据您的工作负载调整关闭宽限期。** 启用耗尽后，给出最长的预期 [superstep](/oss/python/langgraph/graph-api#graphs) 完成时间，包括节点重试。如果长节点经常超过宽限期，则将其拆分为较短的步骤。在代码推出之前设置正在运行的修订版的宽限期。仅在传入修订版上更改它不会延长旧工人的宽限期。

## 中断修订

仅当修订版卡住并阻止您部署另一个修订版时才中断该修订版。

> [!警告]
>
> 中断的修订具有未定义的行为。 LangChain将来可能会删除此功能。

要中断修订：1. 从 **代理服务器** 视图中，选择代理服务器。
2. 在 **修订版** 表中，选择修订版的菜单图标。
3. Select **Interrupt**.
4. 查看确认消息，然后选择 **中断修订**。

## 另请参阅

* [Monitor an Agent Server](/langsmith/monitor-agent-server)
* [Manage an Agent Server](/langsmith/manage-agent-server)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/agent-server-revisions.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).