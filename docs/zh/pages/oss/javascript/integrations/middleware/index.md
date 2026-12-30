<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Middleware integrations | https://docs.langchain.com/oss/javascript/integrations/middleware/index -->

# 中间件集成

使用 LangChain JavaScript 与中间件集成。

浏览不同提供商的可用中间件或为生态系统贡献自己的中间件。详细了解中间件在 [middleware overview](/oss/javascript/langchain/middleware/overview) 中的工作原理以及如何在 [Deep Agents docs](/oss/javascript/deepagents/customization#middleware) 中将中间件与 Deep Agents 一起使用。

## 分享你的中间件

中间件支持上下文工程、线束定制和运行时安全控制。它是 LangChain 中的一个有用的扩展点，我们喜欢强调社区用它构建的内容：

> [卡][Add an official integration](/oss/javascript/contributing/implement-langchain#middleware)
>
> 按照贡献指南构建和发布中间件包。

> [卡][Share a community middleware](https://github.com/langchain-ai/docs)
>
> 打开文档存储库的 PR，将您的中间件添加到下表中。

## 官方集成|供应商|可用的中间件 |来源 |下载 |
| :-| :-| :-| :-|
| [⟦T0⟧](/oss/javascript/integrations/middleware/aws) |提示缓存 | [⟦T1⟧](https://github.com/langchain-ai/langchain-aws) | [  ⟦T41⟧](https://www.npmjs.com/package/@langchain/aws) |
| [⟦T2⟧](https://github.com/newmean-ai/pii/blob/main/js/README.md#langchainjs) |代理消息的设备上 PII 屏蔽：WebAssembly 中的小型多语言模型（54 种语言）屏蔽每个模型调用接收的内容。 | [⟦T3⟧](https://github.com/newmean-ai/pii/tree/main/js) | [  ⟦T42⟧](https://www.npmjs.com/package/@newmean-ai/pii) |
| [⟦T4⟧](https://github.com/canblmz1/prefix-safe-json#langchainjs--langgraphjs) |当流未确认完成时，在 ToolNode 运行它们之前拒绝LangGraph.js 代理中的流式 ChatOpenAI 工具调用。 | [⟦T5⟧](https://github.com/canblmz1/prefix-safe-json) | [  ⟦T43⟧](https://www.npmjs.com/package/prefix-safe-json) |
| [⟦T6⟧](https://docs.alexein.ai/integrations/langchain) | LangChain 代理的持久长期记忆，可回忆模型之前的用户上下文并保存每个回合。 | [⟦T7⟧](https://github.com/Alexein-AI/sdk) | [  ⟦T44⟧](https://www.npmjs.com/package/@alexein/sdk) |
| [⟦T8⟧](https://www.npmjs.com/package/@sanity/context-langchain) | Sanity Context 的代理中间件：引用根据您的内容或实时 Sanity 数据集构建的知识库中的事实。 | [⟦T9⟧](https://github.com/sanity-io/context/tree/main/packages/langchain) | [  ⟦T45⟧](https://www.npmjs.com/package/@sanity/context-langchain) |
| [⟦T10⟧](https://github.com/nace-ai/langchain-nace-js#readme) | Drex 决策模型返回带有校准概率的键入答案，用于模型路由和来自文本和图像的工具调用门控。 | [⟦T11⟧](https://github.com/nace-ai/langchain-nace-js) | [  ⟦T46⟧](https://www.npmjs.com/package/@nace-ai/langchain-nace) |
| [⟦T12⟧](https://github.com/opamiai/langchain-opami-js#readme) | Opami Protect 在模型调用之前用占位符替换提示中的私有数据，并将真实详细信息放回到答案中。 | [⟦T13⟧](https://github.com/opamiai/langchain-opami-js) | [  ⟦T47⟧](https://www.npmjs.com/package/langchain-opami) || [⟦T14⟧](https://github.com/lx1112/token-safety-check#use-it-in-langchain-js) | createAgent 中间件，可在汇款工具调用（OFAC、drainers）运行前对其接收者进行筛选，此外还有令牌安全工具。 | [⟦T15⟧](https://github.com/lx1112/token-safety-check) | [  ⟦T48⟧](https://www.npmjs.com/package/token-safety-check) |
| [⟦T16⟧](https://elvexai.github.io/langgraph-stoppable/) |随时停止 LangGraph 运行，保留其已完成的操作，并让用户发送下一条消息。 | [⟦T17⟧](https://github.com/elvexai/langgraph-stoppable) | [  ⟦T49⟧](https://www.npmjs.com/package/langgraph-stoppable) |
| [⟦T18⟧](https://github.com/moltbot-den/openentity/tree/main/integrations/langchain) |代理中间件，根据 Pydantic 或 JSON Schema 验证工具和 HTTP 响应并引发违规。 | [⟦T19⟧](https://github.com/moltbot-den/openentity/tree/main/integrations/langchain) | [  ⟦T50⟧](https://www.npmjs.com/package/@openentity/langchain) |
| [⟦T20⟧](https://github.com/TokenRhythm/jev-router/blob/main/INSTALL.md#model-routing-and-workflows) | TokenRhythm JEV 中间件将任务摘录发送到付费路由 API 以选择配置的聊天模型。 | [⟦T21⟧](https://github.com/TokenRhythm/jev-router) | [  ⟦T51⟧](https://www.npmjs.com/package/@tokenrhythm/langchain-jev-router) |
| [⟦T22⟧](https://github.com/contactkontey-dotcom/langchain-brydge#readme) |监督代理工具与 BRYDGE 的调用，并检查目标系统自己的记录，以报告每个操作是否在允许的情况下发生。 | [⟦T23⟧](https://github.com/contactkontey-dotcom/langchain-brydge) | [  ⟦T52⟧](https://www.npmjs.com/package/brydge-langchain) |
| [⟦T24⟧](https://recallmem.dev/guides/langchain) | create_agent 代理的长期记忆：将 Recall 了解到的有关用户的信息添加到系统提示中并记录每次交换。 | [⟦T25⟧](https://github.com/recallmem/recall) | [  ⟦T53⟧](https://www.npmjs.com/package/@recall-memory/sdk) |
| [⟦T26⟧](https://recallmem.dev/guides/langchain) |聊天消息历史记录存储在 Recall 会话中，因此 Recall 还可以从中了解用户。 | [⟦T27⟧](https://github.com/recallmem/recall) | [  ⟦T54⟧](https://www.npmjs.com/package/@recall-memory/langchain) |
| [⟦T28⟧](/oss/javascript/integrations/middleware/anthropic) |提示缓存 | [⟦T29⟧](https://github.com/langchain-ai/langchainjs/tree/main/libs/langchain/src/agents/middleware/provider/anthropic) |不适用 |

## 社区整合> [!注意]
>
> 社区维护这些中间件集成。它们是在开源基础上贡献的，不由 LangChain 管理或维护。

|中间件|描述 |来源 |
| - | - | - |
| [langchain-task-steering](https://github.com/edvinhallvaxhiu/langchain-task-steering) |用于有序任务管道的隐式状态机中间件，具有每个任务工具范围、动态提示注入和可组合完成验证。 | [⟦T30⟧](https://github.com/edvinhallvaxhiu/langchain-task-steering) |
| [Nuggets Authority](https://nuggets.life) |工具调用的预执行权限强制执行。在每个工具运行之前验证范围内的、签名的委托，拒绝失败时关闭，并为每个决定发出独立可验证的加密证明。 | [⟦T31⟧](https://github.com/NuggetsLtd/langchain-nuggets) |
| [GrindFree Guard](https://github.com/ronin93/grindfree-agent-security/tree/main/integrations/langchain) |故障关闭`createAgent`中间件：筛选最新的用户轮次以进行提示注入，扫描模型输出以查找机密和渗透链接，并在运行之前检查 shell、SQL 和工具调用。托管按次付费支票（x402，Base 上的 USDC）；没有帐户或 API 密钥。 | [⟦T33⟧](https://github.com/ronin93/grindfree-agent-security) || [AgentSafe ⟦T34⟧](https://github.com/decionis/agent-safe-pipeline/blob/master/docs/frameworks/govern-tool.md) |后续工具调用的预执行权限，作为每个工具的包装器而不是`createAgent`中间件。每个调用仅在您委派的权限内运行：您的策略清除例行调用，例外情况等待人员批准，允许的调用运行一次。每个决定都会留下一个签名记录供审计员检查，而拒绝则作为代理可以读取的工具结果返回。阿帕奇-2.0。 | [⟦T36⟧](https://github.com/decionis/agent-safe-pipeline) |
| [taintwall](https://github.com/avinashgaurav/taintwall) |每个工具包装器，而不是 `createAgent` 中间件。一旦工具返回外部文本（电子邮件、网络、文件），`guardLangChainTools` 将运行标记为受污染；之后，发送数据或更改某些内容的工具会通过 LangGraph `interrupt` 等待与确切调用绑定的人的批准。工具结果经过编辑（卡片、Aadhaar、PAN、秘密）。麻省理工学院。 | [⟦T40⟧](https://github.com/avinashgaurav/taintwall) |

有中间件可以分享吗？ [Open a PR](https://github.com/langchain-ai/docs) 将其添加到此处。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/middleware/index.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。