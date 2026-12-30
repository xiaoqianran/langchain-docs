<!-- langchain-docs: Middleware integrations | https://docs.langchain.com/oss/javascript/integrations/middleware/index -->

# Middleware integrations

Integrate with middleware using LangChain JavaScript.

Browse available middleware for different providers or contribute your own to the ecosystem. Learn more about how middleware works in the [middleware overview](/oss/javascript/langchain/middleware/overview) and how to use middleware with Deep Agents in the [Deep Agents docs](/oss/javascript/deepagents/customization#middleware).

## Share your middleware

Middleware enables context engineering, harness customization, and runtime safety controls. It is a useful extension point in LangChain and we love highlighting what the community builds with it:

> [card] [Add an official integration](/oss/javascript/contributing/implement-langchain#middleware)
>
> Follow the contributing guide to build and publish a middleware package.

> [card] [Share a community middleware](https://github.com/langchain-ai/docs)
>
> Open a PR to the docs repo to add your middleware to the table below.

## Official integrations

| Provider | Middleware available | Source | Downloads |
| :- | :- | :- | :- |
| [`AWS middleware`](/oss/javascript/integrations/middleware/aws) | Prompt caching | [`langchain-ai/langchain-aws`](https://github.com/langchain-ai/langchain-aws) | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/aws?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/aws) |
| [`newmean-pii`](https://github.com/newmean-ai/pii/blob/main/js/README.md#langchainjs) | On-device PII masking for agent messages: a small multilingual model (54 languages) in WebAssembly masks what each model call receives. | [`newmean-ai/pii`](https://github.com/newmean-ai/pii/tree/main/js) | [  ![Downloads per month](https://img.shields.io/npm/dm/@newmean-ai/pii?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@newmean-ai/pii) |
| [`guardChatOpenAI`](https://github.com/canblmz1/prefix-safe-json#langchainjs--langgraphjs) | Refuses streamed ChatOpenAI tool calls in LangGraph.js agents before ToolNode runs them when the stream does not confirm completion. | [`canblmz1/prefix-safe-json`](https://github.com/canblmz1/prefix-safe-json) | [  ![Downloads per month](https://img.shields.io/npm/dm/prefix-safe-json?style=flat-square\&label=%20&)](https://www.npmjs.com/package/prefix-safe-json) |
| [`alexeinMiddleware`](https://docs.alexein.ai/integrations/langchain) | Persistent long-term memory for LangChain agents that recalls user context before the model and saves each turn. | [`Alexein-AI/sdk`](https://github.com/Alexein-AI/sdk) | [  ![Downloads per month](https://img.shields.io/npm/dm/@alexein/sdk?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@alexein/sdk) |
| [`Sanity Context`](https://www.npmjs.com/package/@sanity/context-langchain) | Agent middleware for Sanity Context: cited facts from Knowledge Bases built from your content, or a live Sanity dataset. | [`sanity-io/context`](https://github.com/sanity-io/context/tree/main/packages/langchain) | [  ![Downloads per month](https://img.shields.io/npm/dm/@sanity/context-langchain?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@sanity/context-langchain) |
| [`Nace middleware`](https://github.com/nace-ai/langchain-nace-js#readme) | Drex decision models return typed answers with calibrated probabilities for model routing and tool-call gating from text and images. | [`nace-ai/langchain-nace-js`](https://github.com/nace-ai/langchain-nace-js) | [  ![Downloads per month](https://img.shields.io/npm/dm/@nace-ai/langchain-nace?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@nace-ai/langchain-nace) |
| [`opamiProtectMiddleware`](https://github.com/opamiai/langchain-opami-js#readme) | Opami Protect replaces private data in prompts with placeholders before the model call and puts the real details back in the answer. | [`opamiai/langchain-opami-js`](https://github.com/opamiai/langchain-opami-js) | [  ![Downloads per month](https://img.shields.io/npm/dm/langchain-opami?style=flat-square\&label=%20&)](https://www.npmjs.com/package/langchain-opami) |
| [`OnchainCheckRecipientScreen`](https://github.com/lx1112/token-safety-check#use-it-in-langchain-js) | createAgent middleware that screens the recipient of money-sending tool calls (OFAC, drainers) before they run, plus token-safety tools. | [`lx1112/token-safety-check`](https://github.com/lx1112/token-safety-check) | [  ![Downloads per month](https://img.shields.io/npm/dm/token-safety-check?style=flat-square\&label=%20&)](https://www.npmjs.com/package/token-safety-check) |
| [`StoppableMiddleware`](https://elvexai.github.io/langgraph-stoppable/) | Stops a LangGraph run at any moment, keeps what it had done, and lets the user send the next message. | [`elvexai/langgraph-stoppable`](https://github.com/elvexai/langgraph-stoppable) | [  ![Downloads per month](https://img.shields.io/npm/dm/langgraph-stoppable?style=flat-square\&label=%20&)](https://www.npmjs.com/package/langgraph-stoppable) |
| [`RuthlessSchemaGuard`](https://github.com/moltbot-den/openentity/tree/main/integrations/langchain) | Agent middleware that validates tool and HTTP responses against Pydantic or JSON Schema and raises on violations. | [`moltbot-den/openentity`](https://github.com/moltbot-den/openentity/tree/main/integrations/langchain) | [  ![Downloads per month](https://img.shields.io/npm/dm/@openentity/langchain?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@openentity/langchain) |
| [`TokenRhythm JEV Router`](https://github.com/TokenRhythm/jev-router/blob/main/INSTALL.md#model-routing-and-workflows) | TokenRhythm JEV middleware sends a task excerpt to a paid routing API to select a configured chat model. | [`TokenRhythm/jev-router`](https://github.com/TokenRhythm/jev-router) | [  ![Downloads per month](https://img.shields.io/npm/dm/@tokenrhythm/langchain-jev-router?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@tokenrhythm/langchain-jev-router) |
| [`BrydgeMiddleware`](https://github.com/contactkontey-dotcom/langchain-brydge#readme) | Supervises an agent's tool calls with BRYDGE and checks the destination system's own records to report whether each action happened as permitted. | [`contactkontey-dotcom/langchain-brydge`](https://github.com/contactkontey-dotcom/langchain-brydge) | [  ![Downloads per month](https://img.shields.io/npm/dm/brydge-langchain?style=flat-square\&label=%20&)](https://www.npmjs.com/package/brydge-langchain) |
| [`RecallMiddleware`](https://recallmem.dev/guides/langchain) | Long-term memory for create_agent agents: adds what Recall learned about the user to the system prompt and records each exchange. | [`recallmem/recall`](https://github.com/recallmem/recall) | [  ![Downloads per month](https://img.shields.io/npm/dm/@recall-memory/sdk?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@recall-memory/sdk) |
| [`RecallChatMessageHistory`](https://recallmem.dev/guides/langchain) | Chat message history stored in a Recall session, so Recall also learns about the user from it. | [`recallmem/recall`](https://github.com/recallmem/recall) | [  ![Downloads per month](https://img.shields.io/npm/dm/@recall-memory/langchain?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@recall-memory/langchain) |
| [`Anthropic`](/oss/javascript/integrations/middleware/anthropic) | Prompt caching | [`langchain-ai/langchainjs`](https://github.com/langchain-ai/langchainjs/tree/main/libs/langchain/src/agents/middleware/provider/anthropic) | N/A |

## Community integrations

> [!NOTE]
>
> The community maintains these middleware integrations. They are contributed on an open-source basis and are not managed or maintained by LangChain.

| Middleware | Description | Source |
| - | - | - |
| [langchain-task-steering](https://github.com/edvinhallvaxhiu/langchain-task-steering) | Implicit state-machine middleware for ordered task pipelines with per-task tool scoping, dynamic prompt injection, and composable completion validation. | [`edvinhallvaxhiu/langchain-task-steering`](https://github.com/edvinhallvaxhiu/langchain-task-steering) |
| [Nuggets Authority](https://nuggets.life) | Pre-execution authority enforcement for tool calls. Verifies a scoped, signed delegation before each tool runs, fails closed on deny, and emits an independently verifiable cryptographic proof of every decision. | [`NuggetsLtd/langchain-nuggets`](https://github.com/NuggetsLtd/langchain-nuggets) |
| [GrindFree Guard](https://github.com/ronin93/grindfree-agent-security/tree/main/integrations/langchain) | Fail-closed `createAgent` middleware: screens the newest user turn for prompt injection, scans model output for secrets and exfiltration links, and checks shell, SQL and tool calls before they run. Hosted pay-per-call checks (x402, USDC on Base); no account or API key. | [`ronin93/grindfree-agent-security`](https://github.com/ronin93/grindfree-agent-security) |
| [AgentSafe `governTool()`](https://github.com/decionis/agent-safe-pipeline/blob/master/docs/frameworks/govern-tool.md) | Pre-execution authority for consequential tool calls, as a per-tool wrapper rather than `createAgent` middleware. Each call runs only within authority you delegate: your policy clears routine calls, exceptions wait for a person to approve, and an allowed call runs once. Each decision leaves a signed record an auditor can check, and a refusal comes back as a tool result the agent can read. Apache-2.0. | [`decionis/agent-safe-pipeline`](https://github.com/decionis/agent-safe-pipeline) |
| [taintwall](https://github.com/avinashgaurav/taintwall) | Per-tool wrapper, not `createAgent` middleware. `guardLangChainTools` marks a run as tainted once a tool returns outside text (email, web, files); after that, tools that send data out or change something wait for a person's approval bound to the exact call, through a LangGraph `interrupt`. Tool results are redacted (cards, Aadhaar, PAN, secrets). MIT. | [`avinashgaurav/taintwall`](https://github.com/avinashgaurav/taintwall) |

Have a middleware to share? [Open a PR](https://github.com/langchain-ai/docs) to add it here.

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/middleware/index.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).