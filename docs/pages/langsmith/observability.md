<!-- langchain-docs: LangSmith Observability | https://docs.langchain.com/langsmith/observability -->

# LangSmith Observability

Instrument your LLM application, investigate traces, and monitor performance in production with LangSmith.

# LangSmith Observability

LangSmith Observability provides full visibility into your LLM application: from individual traces to production-wide performance metrics. Traces are the record of what your agents did in production. Use them to debug failures, monitor quality, and build the datasets you evaluate against.

LangSmith works with many frameworks and providers. Browse [available integrations](/langsmith/integrations) to connect your stack including OpenAI, Anthropic, CrewAI, Vercel AI SDK, Pydantic AI, and more.

> [!TIP]
>
> The [`langchain-agent-tracing`](https://github.com/langchain-ai/langchain-skills/tree/main/skills/langchain-agent-tracing) skill helps your coding agent add, fix, and review LangSmith tracing. To install it, see [LangSmith skills](/langsmith/skills).

## Get started

**1. Create an account**

Sign up at [smith.langchain.com](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=snippets-langsmith-account-api-key-quickstart) (no credit card required).
You can log in with **Google**, **GitHub**, or **email**.

**2. Create an API key**

Go to your [Settings page](https://smith.langchain.com/settings) > **API Keys** > **Create API Key**.
Copy the key and save it securely.

Once your account and API key are ready, set up tracing:

> [card] [Set up tracing](/langsmith/observability-quickstart)
>
> Add tracing to your app in minutes with environment variables, framework integrations, or the SDK.

> [card] [Trace a RAG application](/langsmith/observability-llm-tutorial)
>
> Follow a step-by-step tutorial to instrument a retrieval-augmented generation app from start to finish.

## Investigate and monitor

> [card] [View traces](/langsmith/view-traces)
>
> Inspect threads and runs in the Messages, Turns, and Details views.

> [card] [Monitor performance](/langsmith/dashboards)
>
> Build dashboards and set alerts to track quality and catch issues early.

> [card] [Configure automations](/langsmith/rules)
>
> Automate workflows with rules, webhooks, and online evaluations.

> [card] [Collect feedback](/langsmith/attach-user-feedback)
>
> Annotate outputs and gather user feedback using queues or inline annotation.

> [card] [Find and fix failures with Engine](/langsmith/engine)
>
> Automatically detect recurring issues in your traces, diagnose their root cause, and resolve them with LangSmith Engine.

If your applications call models through the [LLM Gateway](/langsmith/llm-gateway), the gateway traces every call itself, with no tracing setup in your code. For where those traces appear and what they record, see [View LLM Gateway traces](/langsmith/llm-gateway-traces).

For terminology and core concepts, refer to [Observability concepts](/langsmith/observability-concepts). For trace pricing, retention, and limits, see [Usage and billing](/langsmith/usage-and-billing).

> [!NOTE]
>
> To set up a LangSmith instance, visit the [Platform setup section](/langsmith/platform-setup) to choose between cloud, hybrid, or self-hosted. All options include observability, evaluation, prompt engineering, and deployment.

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/observability.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).