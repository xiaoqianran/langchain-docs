<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Build | https://docs.langchain.com/build-overview -->

# 构建

使用 LangSmith 托管代理、Deep Agents、LangChain 和 LangGraph 构建代理。

# 构建

LangChain 开源堆栈提供了设计、测试和发布代理所需的构建块。每一层都可以由您配置：模型、工具、代理工作的上下文和内存，以及围绕模型循环的线束。

## 选择你的起点

LangSmith 托管代理、Deep Agents、LangChain 和 LangGraph 共享相同的开源堆栈，因此请根据您需要的控制程度进行选择。对于托管托管，请从托管代理开始：> [选项卡] Python
>
>>【卡牌】[Managed Agents](/langsmith/python/managed-agents-overview)
>>
>> 在 Studio 或代码中构建代理，同时 LangSmith 运行工具和运行时。从工作室开始；当您需要自定义工具、中间件或其他纯代码功能时，请使用代码。
>
>>【卡牌】[Deep Agents](/oss/python/deepagents/overview)
>>
>> 相同的Deep Agents安全带，具有最大的灵活性。您自己托管代理，或者当您需要对运行时进行更多控制时运行自定义代理服务器。
>
>>【卡牌】[LangChain](/oss/python/langchain/overview)
>>
>> 一个最小的、可配置的代理框架。从模型、工具、提示和中间件中准确组合您所需的内容。
>
>>【卡牌】[LangGraph](/oss/python/langgraph/overview)
>>
>> 用于有状态、长时间运行的代理的低级编排：持久执行、流式传输、内存和人机交互。
>
>>【卡牌】[Prefer no-code?](/langsmith/build-an-agent)
>>
>> 在 Studio UI 中构建托管代理。> [选项卡] TypeScript
>
>>【卡牌】[Managed Agents](/langsmith/javascript/managed-agents-overview)
>>
>> 在 Studio 或代码中构建代理，同时 LangSmith 运行工具和运行时。从工作室开始；当您需要自定义工具、中间件或其他纯代码功能时，请使用代码。
>
>>【卡牌】[Deep Agents](/oss/javascript/deepagents/overview)
>>
>> 相同的Deep Agents安全带，具有最大的灵活性。您自己托管代理，或者当您需要对运行时进行更多控制时运行自定义代理服务器。
>
>>【卡牌】[LangChain](/oss/javascript/langchain/overview)
>>
>> 一个最小的、可配置的代理框架。从模型、工具、提示和中间件中准确组合您所需的内容。
>
>>【卡牌】[LangGraph](/oss/javascript/langgraph/overview)
>>
>> 用于有状态、长时间运行的代理的低级编排：持久执行、流式传输、内存和人机交互。
>
>>【卡牌】[Prefer no-code?](/langsmith/build-an-agent)
>>
>> 在 Studio UI 中构建托管代理。

## 使用现成的代理

> [卡][Design Agent](/langsmith/managed-agents-design-agent)
>
> 部署一个开源设计代理，用于在 Slack 中接收请求并交付完成的文件。

> [卡片] [Persistent Agent](https://github.com/langchain-samples/Persistent-Agent)
>
> 部署一个开源代理，随着时间的推移跟踪目标并在后台处理这些目标。

＃＃ 探索> [选项卡] Python
>
>>【卡牌】[Integrations](/oss/python/integrations/providers/overview)
>>
>> 连接到模型提供者、向量存储、检索器和其他组件。
>
>>【卡牌】[Learn](/oss/python/learn)
>>
>> 遵循常见代理模式和用例的教程和概念指南。
>
>>【卡牌】[Reference](/oss/python/reference/overview)
>>
>> API 参考、错误代码、发行说明和迁移指南。
>
>>【卡牌】[Contribute](/oss/python/contributing/overview)
>>
>> 为 LangChain 生态系统贡献文档、代码和集成。

> [选项卡] TypeScript
>
>>【卡牌】[Integrations](/oss/javascript/integrations/providers/overview)
>>
>> 连接到模型提供者、向量存储、检索器和其他组件。
>
>>【卡牌】[Learn](/oss/javascript/learn)
>>
>> 遵循常见代理模式和用例的教程和概念指南。
>
>>【卡牌】[Reference](/oss/javascript/reference/overview)
>>
>> API 参考、错误代码、发行说明和迁移指南。
>
>>【卡牌】[Contribute](/oss/javascript/contributing/overview)
>>
>> 为 LangChain 生态系统贡献文档、代码和集成。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/build-overview.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。