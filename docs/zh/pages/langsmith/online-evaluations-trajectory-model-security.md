<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: raven-1 security | https://docs.langchain.com/langsmith/online-evaluations-trajectory-model-security -->

# raven-1 安全

raven-1 如何处理评估数据以及如何控制其在 LangSmith 中的使用。

本页介绍了 raven-1 如何处理评估数据以及您可以在 LangSmith 中控制的内容。

> [!注意]
>
> 上次审核日期为 2026 年 12 月 21 日。

## raven-1 默认开启吗？

对于 LangSmith 评估器和通过 LangSmith LLM 网关的直接调用，raven-1 默认情况下处于关闭状态。要启用它，[organization admin](/langsmith/rbac#organization-admin) 必须[turn on raven-1](/langsmith/online-evaluations-trajectory-model#turn-on-raven-1) 并接受其数据处理条款。

## raven-1 使用什么数据？

对于评估，LangSmith 将评估者的问题和线程的轨迹发送到推理服务，包括轨迹消息中的任何图像、音频和文件。 raven-1 从文本中回答。

## raven-1 是 ZDR 吗？

是的。 raven-1 推理对其处理的内容具有零数据保留 (ZDR)。这不会更改 LangSmith 在您的工作区中存储的内容，例如评估者反馈或跟踪。参见[What does raven-1 store, and where?](#what-does-raven-1-store-and-where)。

## raven-1 存储什么，在哪里？raven-1 处理内存中的内容，其推理代码不会将该内容写入磁盘、队列或持久存储。 raven-1 的推理服务不记录请求内容。其日志仅记录元数据，例如请求大小、计数、计时和错误类型。如果您直接通过 [LLM Gateway](/langsmith/trajectory-model-llm-gateway) 调用 raven-1，则仅当数据策略打开 [Store trace content](/langsmith/llm-gateway-data-policy#store-trace-content) 时，工作区中的网关跟踪才会存储请求内容。

LangSmith 将评估者答案作为反馈保存在您的工作区中。反馈证据使用对跟踪的引用，而不是引用文本的副本。如果您 [enable evaluator tracing](/langsmith/evaluators#trace-evaluator-runs)，LangSmith 还会将评估器输入和输出存储在工作区的跟踪中。当您在 UI 中创建评估器时，[Extended retention for evaluated traces](/langsmith/evaluators#manage-evaluator-trace-retention) 默认处于启用状态。

## 我的数据用于训练模型吗？

LangChain 不使用发送到 raven-1 的数据或 raven-1 的答案来训练或微调模型。

## 我的数据在哪里处理？

raven-1 仅在美国运行推理。如果您的组织使用美国以外的 LangSmith 区域，发送到 raven-1 的数据将离开该区域并在美国进行处理。组织管理员在 [turn on raven-1](/langsmith/online-evaluations-trajectory-model#turn-on-raven-1) 时接受美国处理。

## 谁处理 raven-1 数据？Modal Labs 在美国运行 raven-1 推理。请参阅[LangChain subprocessor list](https://trust.langchain.com/subprocessors)。

## 如何将敏感数据保留在 raven-1 之外，或将其关闭？

将敏感内容从您提交用于评估的数据中剔除，例如通过 [masking trace inputs and outputs](/langsmith/mask-inputs-outputs)，然后再将其发送到 LangSmith。要暂停组织的 raven-1 评估器，[organization admin](/langsmith/rbac#organization-admin) 可以[turn off raven-1](/langsmith/online-evaluations-trajectory-model#turn-on-raven-1)。

## 哪些合规范围适用于 raven-1？

您可以使用 raven-1 至 LangSmith，其中包含 LangChain 的 SOC 2 Type II 认证和 ISO/IEC 27001 认证。参见[Security overview](/langsmith/security-overview)。对于推理数据保留，请参阅[Is raven-1 ZDR?](#is-raven-1-zdr)。

raven-1 位于[beta](/langsmith/release-stages#beta)。审核报告和其他合规文件，请参阅[LangChain Trust Center](https://trust.langchain.com/)。

## 另请参阅

* [Trajectory model evaluators](/langsmith/online-evaluations-trajectory-model)
* [Release stages](/langsmith/release-stages)
* [Prevent logging of sensitive data in traces](/langsmith/mask-inputs-outputs)
* [LangChain Trust Center](https://trust.langchain.com/)

## 联系方式

有关 raven-1 的安全问题，请发送电子邮件至 [trust@langchain.dev](mailto:trust@langchain.dev)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/online-evaluations-trajectory-model-security.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。