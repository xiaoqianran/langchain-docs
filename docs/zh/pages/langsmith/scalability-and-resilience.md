<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Scalability & resilience | https://docs.langchain.com/langsmith/scalability-and-resilience -->

# 可扩展性和弹性

了解 Agent Server 如何水平扩展其 API 服务器和队列工作人员以及如何从关闭、崩溃以及 Postgres 或 Redis 中断中恢复。

Agent Server 旨在随着您的工作负载水平扩展。该服务的每个实例都是无状态的，并且在内存中不保留任何资源。该服务处理添加或删除的实例，包括硬关闭。

## 服务器可扩展性

当您将实例添加到服务时，它们会共享 HTTP 负载，前提是它们前面有一个负载均衡器。大多数部署选项会自动为服务配置负载均衡器。对于没有控制平面运行的[standalone servers](/langsmith/deploy-standalone-server)，您可以自己添加负载均衡器。由于实例是无状态的，因此任何负载平衡策略都有效，并且既不需要也不建议使用会话粘性。任何服务器实例都可以通过 Redis PubSub 与任何队列实例进行通信，因此任何实例都可以处理取消或流式传输正在进行的运行的请求。

## 队列可扩展性您添加的每个队列工作线程都会线性增加运行吞吐量，因为每个工作线程执行一定数量的并发运行：`N_JOBS_PER_WORKER`，默认情况下为 10。该值控制并发运行执行，而不是部署可以服务的 API 请求数量。单个实例处理每次运行的每次尝试，Postgres 的 MVCC 模型强制执行一次语义。有关 Agent Server 在崩溃后如何恢复运行，请参阅[Resilience](#resilience)。当尝试因可重试错误（例如暂时性数据库错误）而失败时，代理服务器会将运行放回到队列中。默认情况下，每次运行最多尝试三次，包括第一次。要更改限制，请设置[⟦T1⟧](/langsmith/env-var-cloud#bg_job_max_retries)。 Agent Server 不使用长期事务或锁，这可以更有效地利用 Postgres 资源。

## 韧性

当队列工作程序处理运行时，它会定期在 Postgres 中记录心跳时间戳。当部署使用Redis时，worker也会在那里记录心跳。

当实例收到关闭信号（`SIGTERM`）时，它会进入关闭模式，其中：* 停止接受新的 HTTP 请求。
* 停止从队列中获取运行。
* 给予正在进行的运行一段宽限期以完成或耗尽。宽限期默认为 180 秒。要更改它，请设置[⟦T3⟧](/langsmith/env-var-cloud#bg_job_shutdown_grace_period_secs)。

在启用了耗尽运行恢复的 Postgres 支持的部署中，符合条件的 Python 运行会在下一步边界处停止并返回到队列，而另一个工作线程会从其最新的检查点恢复每个运行。从 Agent Server v0.20.0rc1 开始，默认情况下会启用排空运行恢复。当宽限期结束时，服务器会取消仍在步骤内运行，并将它们返回到队列以进行重试。 JavaScript 和无状态运行不会耗尽：它们有宽限期来完成。有关资格、版本要求以及如何恢复重试运行，请参阅 [Update an Agent Server with active runs](/langsmith/agent-server-revisions#update-an-agent-server-with-active-runs)。

如果服务器崩溃或基础设施故障导致硬关闭，内部清理任务将恢复正在进行的运行。默认情况下，清理器每 2 分钟查找一次心跳已过期的正在进行的运行，并将它们放回队列中以供另一个实例拾取。

## Postgres 弹性在 LangSmith 管理 Postgres 数据库的部署选项中，LangSmith 定期备份并保留连续复制的备用副本以进行自动故障转移。此 Postgres 配置仅适用于 [Cloud deployment option](/langsmith/cloud) 中的 [Dedicated deployment type](/langsmith/cloud-platform-features#deployment-types)。如果您[store checkpoints in MongoDB](/langsmith/configure-checkpointer)，您管理该 MongoDB 实例，并且这些 Postgres 备份不包含检查点数据。

代理服务器重试因可重试错误而失败的 Postgres 操作。如果 Postgres 短暂不可用（例如在数据库重新启动期间），则大多数或所有流量应继续成功。如果 Postgres 保持不可用，则代理服务器将变得不可用。

## Redis 弹性

代理服务器将所有需要持久存储的数据存储在 Postgres 中，如果将其配置为检查点后端，则将其存储在 MongoDB 中作为检查点。它不在 Redis 中存储持久数据。它仅将 Redis 用于临时元数据和实例之间的通信，因此 Redis 没有持久性要求。

代理服务器重试因可重试错误而失败的 Redis 操作。如果 Redis 短暂不可用（例如在数据库重新启动期间），则大多数或所有流量应继续成功。如果 Redis 保持不可用，则 Agent Server 不可用。## 另请参阅

* [Agent Server](/langsmith/agent-server)
* [Data plane](/langsmith/data-plane)
* [Configure Agent Server for scale](/langsmith/agent-server-scale)
* [Customize Agent Server autoscaling](/langsmith/self-hosted-autoscaling-overrides)
* [Disaster recovery for self-hosted LangSmith](/langsmith/self-host-disaster-recovery)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/scalability-and-resilience.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。