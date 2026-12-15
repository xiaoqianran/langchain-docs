<!-- langchain-docs: Tracing quickstart | https://docs.langchain.com/langsmith/observability-quickstart -->

# Tracing quickstart

Add LangSmith tracing to an agent in minutes.

LangSmith gives you end-to-end visibility into your agent by capturing [*traces*](/langsmith/observability-concepts#traces); a complete record of every step that ran during a request, from the inputs passed in to the final output returned.

In this quickstart, you will add tracing to an AI assistant and view the results in LangSmith.

Traces belong to an [agent and one of its environments](/langsmith/agent-registry) within a workspace. This quickstart creates the agent in LangSmith, then configures your code to send traces to its identifier and environment.

> [!TIP]
>
> If you're building with [LangChain](https://docs.langchain.com/oss/python/langchain/overview) or [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview), you can enable LangSmith tracing with a single environment variable. Refer to [trace with LangChain](/langsmith/trace-with-langchain) or [trace with LangGraph](/langsmith/trace-with-langgraph).

## Prerequisites

Before you begin, make sure you have:

* **A LangSmith account**: Sign up or log in at [smith.langchain.com](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-observability-quickstart).
* **A LangSmith API key**: Follow the [Create an API key](/langsmith/create-account-api-key) guide.
* **A model provider API key**: Generate one from the [OpenAI dashboard](https://platform.openai.com/account/api-keys), the [Claude Console](https://platform.claude.com/settings/keys), or [Google AI Studio](https://aistudio.google.com/apikey) for Gemini.

Select your provider in the tabs on each step. The Anthropic and Gemini examples are in Python and TypeScript only, because the LangSmith Java SDK wraps only the OpenAI client.

> [!TIP]
>
> **Using an AI coding assistant?** Install [LangSmith skills](/langsmith/skills) so your agent can add LangSmith tracing to your application.
>
> Install LangChain Skills
>
> Install LangChain Skills for my coding agent so it can perform better on LangChain, LangGraph, Deep Agents, and LangSmith tracing and evaluation tasks.
>
> Detect which coding agent I am using, then install from [https://github.com/langchain-ai/langchain-skills](https://github.com/langchain-ai/langchain-skills).
>
> Prefer the plugin. It bundles the skills with the LangChain documentation and API reference MCP servers:
>
> * Claude Code: run `claude plugin install langchain-skills --marketplace langchain-ai/langchain-skills`. On Claude Code versions earlier than v2.1.292, run `/plugin marketplace add langchain-ai/langchain-skills` and then `/plugin install langchain-skills@langchain-skills` inside a session.
> * Codex: run `codex plugin marketplace add langchain-ai/langchain-skills`, then `codex plugin add langchain-skills@langchain-skills`.
> * Deep Agents Code: run `dcode plugin marketplace add langchain-ai/langchain-skills`, then `dcode plugin install langchain-skills@langchain-skills`.
>
> For any other agent that supports Agent Skills, install the skills only:
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npx skills add langchain-ai/langchain-skills --skill '*' --yes
> ```
>
> Add `--global` if I ask for a global install. If I already have skills from the deprecated `langsmith-skills` repository, remove them first by following the migration steps in the repository README.
>
> Do not invent alternate skill package names or install URLs. After installing, tell me to start a new agent session, then confirm the skills are available.

## 1. Set up your environment

1. Create a directory for your agent code, install the dependencies, and configure the required environment variables:

   > [tab] OpenAI
   >
   > ```bash Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   > mkdir ls-quickstart && cd ls-quickstart
   > python -m venv .venv && source .venv/bin/activate
   > pip install -U langsmith openai
   > ```
   >
   > ```bash TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   > mkdir ls-quickstart-ts && cd ls-quickstart-ts
   > npm init -y
   > npm install langsmith openai
   > npm install -D typescript tsx
   > ```
   >
   > ```kotlin Java/Kotlin (Gradle) theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   > implementation("com.langchain.smith:langsmith-java:0.1.0-beta.27")
   > ```

   > [tab] Anthropic
   >
   > ```bash Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   > mkdir ls-quickstart && cd ls-quickstart
   > python -m venv .venv && source .venv/bin/activate
   > pip install -U langsmith anthropic
   > ```
   >
   > ```bash TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   > mkdir ls-quickstart-ts && cd ls-quickstart-ts
   > npm init -y
   > npm install langsmith @anthropic-ai/sdk
   > npm install -D typescript tsx
   > ```

   > [tab] Gemini
   >
   > ```bash Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   > mkdir ls-quickstart && cd ls-quickstart
   > python -m venv .venv && source .venv/bin/activate
   > pip install -U langsmith google-genai
   > ```
   >
   > ```bash TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   > mkdir ls-quickstart-ts && cd ls-quickstart-ts
   > npm init -y
   > npm install langsmith @google/genai
   > npm install -D typescript tsx
   > ```

2. Export your environment variables in your shell:

   > [tab] OpenAI
   >
   > ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   > export LANGSMITH_TRACING=true
   > export LANGSMITH_API_KEY="<your-langsmith-api-key>"
   > export OPENAI_API_KEY="<your-openai-api-key>"
   > ```

   > [tab] Anthropic
   >
   > ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   > export LANGSMITH_TRACING=true
   > export LANGSMITH_API_KEY="<your-langsmith-api-key>"
   > export ANTHROPIC_API_KEY="<your-anthropic-api-key>"
   > ```

   > [tab] Gemini
   >
   > ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   > export LANGSMITH_TRACING=true
   > export LANGSMITH_API_KEY="<your-langsmith-api-key>"
   > export GEMINI_API_KEY="<your-gemini-api-key>"
   > ```

   Before sending traces, [create the agent](/langsmith/create-an-agent#name-an-agent-traced-from-outside-langsmith) in LangSmith. Creating an agent requires the `projects:create` permission.

   1. Open the new agent menu, either from **+ Agent** with **All agents** selected, or from the **+** button beside the search box in the [agent switcher](/langsmith/navigate-agents).
   2. Select **Connect** > **Connect an existing agent**.
   3. In the **Connect an agent** dialog, enter an **Agent name** and **Agent ID**.
   4. Copy the **Agent ID** and choose an environment: `local`, `development`, `staging`, or `production`.
   5. Configure [agent addressing](/langsmith/log-traces-to-agent) before running the agent:

      ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
      export LANGSMITH_AGENT_ID="<your-agent-id>"
      export LANGSMITH_AGENT_ENVIRONMENT="local"
      ```

   Create the agent once, not for every trace. Then remove `LANGSMITH_PROJECT`, `LANGCHAIN_PROJECT`, and `LANGCHAIN_SESSION` from the environment where your code runs, because they conflict with agent addressing. To create the agent with the SDK or API instead, see [Create an agent programmatically](/langsmith/create-an-agent#create-an-agent-programmatically).

   > [!NOTE]
   >
   > If your account is in a region other than US (the default), also set `LANGSMITH_ENDPOINT` to the API URL for your region. Without this, your API key won't be recognized and requests will fail to authenticate.
   >
   > <table>
   >   <thead>
   >     <tr>
   >       <th>LangSmith region</th>
   >
   >       <th>
   >         URL
   >       </th>
   >     </tr>
   >   </thead>
   >
   >   <tbody>
   >     <tr>
   >       <td>GCP US</td>
   >
   >       <td>
   >         `https://api.smith.langchain.com`
   >       </td>
   >     </tr>
   >
   >     <tr>
   >       <td>GCP EU</td>
   >
   >       <td>
   >         `https://eu.api.smith.langchain.com`
   >       </td>
   >     </tr>
   >
   >     <tr>
   >       <td>GCP APAC</td>
   >
   >       <td>
   >         `https://apac.api.smith.langchain.com`
   >       </td>
   >     </tr>
   >
   >     <tr>
   >       <td>AWS US</td>
   >
   >       <td>
   >         `https://aws.api.smith.langchain.com`
   >       </td>
   >     </tr>
   >
   >     <tr><td>Azure US</td>
   >     <td>`https://azure.api.smith.langchain.com`</td></tr>
   >   </tbody>
   > </table>
   >
   > For example, EU accounts: `export LANGSMITH_ENDPOINT="https://eu.api.smith.langchain.com"`.

   For other providers, use the [`@traceable` decorator](/langsmith/annotate-code#use-%40traceable-%2F-traceable) to trace calls manually.

## 2. Build the app

The following app uses two LangSmith tools to add tracing:

* **Provider wrapper**: wraps the [OpenAI](/langsmith/trace-openai), [Anthropic](/langsmith/trace-anthropic), or [Gemini](/langsmith/trace-with-google-gemini) client so every LLM call is automatically logged as a nested span. The Gemini wrapper is in [beta](/langsmith/release-stages).
* **Traceable wrapper**: wraps a function so its inputs, outputs, and any nested spans appear as a single trace in LangSmith. Use `@traceable` in Python, `traceable` in TypeScript and Kotlin, and `Tracing.traceFunction` in Java.

The `assistant` function calls a tool (`get_context`) to retrieve relevant context, then passes that context to the model. Using the traceable wrapper on both functions captures the full pipeline in one trace, with the tool call and LLM call as nested spans.

Create a file called `app.py`, `index.ts`, `App.java`, or `App.kt` with the following code:

> [tab] OpenAI
>
> ```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from openai import OpenAI
> from langsmith.wrappers import wrap_openai
> from langsmith import traceable
>
> client = wrap_openai(OpenAI())  # log every OpenAI call automatically
>
> @traceable(run_type="tool")  # trace this as a tool span
> def get_context(question: str) -> str:
>     # In a real app, this would query a knowledge base or vector store
>     return "LangSmith traces are stored for 14 days on the Developer plan."
>
> @traceable  # capture the full pipeline as a single trace
> def assistant(question: str) -> str:
>     context = get_context(question)
>     response = client.chat.completions.create(
>         model="gpt-6-luna",
>         messages=[
>             {
>                 "role": "system",
>                 "content": f"Answer using the context below.\n\nContext: {context}",
>             },
>             {"role": "user", "content": question},
>         ],
>     )
>     return response.choices[0].message.content
>
> if __name__ == "__main__":
>     print(assistant("How long are LangSmith traces stored?"))
> ```
>
> ```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import OpenAI from "openai";
> import { wrapOpenAI } from "langsmith/wrappers";
> import { traceable } from "langsmith/traceable";
>
> const client = wrapOpenAI(new OpenAI()); // log every OpenAI call automatically
>
> const getContext = traceable(
>     async function getContext(question: string): Promise<string> { // trace this as a tool span
>         // In a real app, this would query a knowledge base or vector store
>         return "LangSmith traces are stored for 14 days on the Developer plan.";
>     },
>     { run_type: "tool" }
> );
>
> const assistant = traceable(async function assistant(question: string) { // capture the full pipeline as a single trace
>     const context = await getContext(question);
>     const response = await client.chat.completions.create({
>         model: "gpt-6-luna",
>         messages: [
>             {
>                 role: "system",
>                 content: `Answer using the context below.\n\nContext: ${context}`,
>             },
>             { role: "user", content: question },
>         ],
>     });
>     return response.choices[0]?.message?.content ?? null;
> });
>
> (async () => {
>     console.log(await assistant("How long are LangSmith traces stored?"));
> })();
> ```
>
> ```java Java theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import com.langchain.smith.tracing.RunType;
> import com.langchain.smith.tracing.TraceConfig;
> import com.langchain.smith.tracing.Tracing;
> import com.langchain.smith.wrappers.openai.OpenAITracing;
> import com.openai.client.OpenAIClient;
> import com.openai.client.okhttp.OpenAIOkHttpClient;
> import com.openai.models.ChatModel;
> import com.openai.models.chat.completions.ChatCompletion;
> import com.openai.models.chat.completions.ChatCompletionCreateParams;
> import com.openai.models.chat.completions.ChatCompletionMessageParam;
> import com.openai.models.chat.completions.ChatCompletionSystemMessageParam;
> import com.openai.models.chat.completions.ChatCompletionUserMessageParam;
> import java.util.function.Function;
>
> class ObservabilityQuickstartApp {
>   public static void main(String[] args) {
>     new ObservabilityQuickstartRunner().run();
>   }
>
>   private static final class ObservabilityQuickstartRunner {
>     private final OpenAIClient client =
>         OpenAITracing.wrapOpenAI(OpenAIOkHttpClient.fromEnv());
>
>     private final Function<String, String> getContext =
>         Tracing.traceFunction(
>             question -> "LangSmith traces are stored for 14 days on the Developer plan.",
>             TraceConfig.builder().name("get_context").runType(RunType.TOOL).build());
>
>     private final Function<String, String> assistant =
>         Tracing.traceFunction(
>             question -> {
>               String context = getContext.apply(question);
>               ChatCompletion response =
>                   client.chat()
>                       .completions()
>                       .create(
>                           ChatCompletionCreateParams.builder()
>                               .model(ChatModel.GPT_5_5)
>                               .addMessage(
>                                   ChatCompletionMessageParam.ofSystem(
>                                       ChatCompletionSystemMessageParam.builder()
>                                           .content(
>                                               "Answer using the context below.\n\nContext: " + context)
>                                           .build()))
>                               .addMessage(
>                                   ChatCompletionMessageParam.ofUser(
>                                       ChatCompletionUserMessageParam.builder()
>                                           .content(question)
>                                           .build()))
>                               .build());
>               return response.choices().get(0).message().content().orElse("");
>             },
>             TraceConfig.builder().name("assistant").build());
>
>     void run() {
>       System.out.println(assistant.apply("How long are LangSmith traces stored?"));
>     }
>   }
> }
> ```
>
> ```kotlin Kotlin theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import com.langchain.smith.tracing.RunType
> import com.langchain.smith.tracing.TraceConfig
> import com.langchain.smith.tracing.traceable
> import com.langchain.smith.wrappers.openai.wrapOpenAI
> import com.openai.client.okhttp.OpenAIOkHttpClient
> import com.openai.models.ChatModel
> import com.openai.models.chat.completions.ChatCompletionCreateParams
> import com.openai.models.chat.completions.ChatCompletionMessageParam
> import com.openai.models.chat.completions.ChatCompletionSystemMessageParam
> import com.openai.models.chat.completions.ChatCompletionUserMessageParam
> import kotlin.jvm.optionals.getOrNull
>
> val client = wrapOpenAI(OpenAIOkHttpClient.fromEnv())
>
> val getContext =
>     traceable(
>         { _: String -> "LangSmith traces are stored for 14 days on the Developer plan." },
>         TraceConfig.builder().name("get_context").runType(RunType.TOOL).build(),
>     )
>
> val assistant =
>     traceable(
>         { question: String ->
>             val context = getContext(question)
>             val response =
>                 client.chat().completions().create(
>                     ChatCompletionCreateParams.builder()
>                         .model(ChatModel.GPT_5_5)
>                         .addMessage(
>                             ChatCompletionMessageParam.ofSystem(
>                                 ChatCompletionSystemMessageParam.builder()
>                                     .content("Answer using the context below.\n\nContext: $context")
>                                     .build(),
>                             ),
>                         )
>                         .addMessage(
>                             ChatCompletionMessageParam.ofUser(
>                                 ChatCompletionUserMessageParam.builder()
>                                     .content(question)
>                                     .build(),
>                             ),
>                         )
>                         .build(),
>                 )
>             response.choices()[0].message().content().getOrNull().orEmpty()
>         },
>         TraceConfig.builder().name("assistant").build(),
>     )
>
> println(assistant("How long are LangSmith traces stored?"))
> ```

> [tab] Anthropic
>
> ```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from anthropic import Anthropic
> from langsmith.wrappers import wrap_anthropic
> from langsmith import traceable
>
> client = wrap_anthropic(Anthropic())  # log every Anthropic call automatically
>
> @traceable(run_type="tool")  # trace this as a tool span
> def get_context(question: str) -> str:
>     # In a real app, this would query a knowledge base or vector store
>     return "LangSmith traces are stored for 14 days on the Developer plan."
>
> @traceable  # capture the full pipeline as a single trace
> def assistant(question: str) -> str:
>     context = get_context(question)
>     response = client.messages.create(
>         model="claude-sonnet-5-5",
>         max_tokens=1024,
>         system=f"Answer using the context below.\n\nContext: {context}",
>         messages=[{"role": "user", "content": question}],
>     )
>     return "".join(block.text for block in response.content if block.type == "text")
>
> if __name__ == "__main__":
>     print(assistant("How long are LangSmith traces stored?"))
> ```
>
> ```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import Anthropic from "@anthropic-ai/sdk";
> import { wrapAnthropic } from "langsmith/wrappers/anthropic";
> import { traceable } from "langsmith/traceable";
>
> const client = wrapAnthropic(new Anthropic()); // log every Anthropic call automatically
>
> const getContext = traceable(
>     async function getContext(question: string): Promise<string> { // trace this as a tool span
>         // In a real app, this would query a knowledge base or vector store
>         return "LangSmith traces are stored for 14 days on the Developer plan.";
>     },
>     { run_type: "tool" }
> );
>
> const assistant = traceable(async function assistant(question: string) { // capture the full pipeline as a single trace
>     const context = await getContext(question);
>     const response = await client.messages.create({
>         model: "claude-sonnet-5-5",
>         max_tokens: 1024,
>         system: `Answer using the context below.\n\nContext: ${context}`,
>         messages: [{ role: "user", content: question }],
>     });
>     const block = response.content[0];
>     return block?.type === "text" ? block.text : null;
> });
>
> (async () => {
>     console.log(await assistant("How long are LangSmith traces stored?"));
> })();
> ```

> [tab] Gemini
>
> ```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from google import genai
> from langsmith.wrappers import wrap_gemini
> from langsmith import traceable
>
> client = wrap_gemini(genai.Client())  # log every Gemini call automatically
>
> @traceable(run_type="tool")  # trace this as a tool span
> def get_context(question: str) -> str:
>     # In a real app, this would query a knowledge base or vector store
>     return "LangSmith traces are stored for 14 days on the Developer plan."
>
> @traceable  # capture the full pipeline as a single trace
> def assistant(question: str) -> str:
>     context = get_context(question)
>     response = client.models.generate_content(
>         model="gemini-4-hydrogen",
>         contents=question,
>         config={"system_instruction": f"Answer using the context below.\n\nContext: {context}"},
>     )
>     return response.text
>
> if __name__ == "__main__":
>     print(assistant("How long are LangSmith traces stored?"))
> ```
>
> ```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { GoogleGenAI } from "@google/genai";
> import { wrapGemini } from "langsmith/wrappers/gemini";
> import { traceable } from "langsmith/traceable";
>
> const client = wrapGemini(new GoogleGenAI({ apiKey: process.env.GEMINI_API_KEY })); // log every Gemini call automatically
>
> const getContext = traceable(
>     async function getContext(question: string): Promise<string> { // trace this as a tool span
>         // In a real app, this would query a knowledge base or vector store
>         return "LangSmith traces are stored for 14 days on the Developer plan.";
>     },
>     { run_type: "tool" }
> );
>
> const assistant = traceable(async function assistant(question: string) { // capture the full pipeline as a single trace
>     const context = await getContext(question);
>     const response = await client.models.generateContent({
>         model: "gemini-4-hydrogen",
>         contents: question,
>         config: { systemInstruction: `Answer using the context below.\n\nContext: ${context}` },
>     });
>     return response.text ?? null;
> });
>
> (async () => {
>     console.log(await assistant("How long are LangSmith traces stored?"));
> })();
> ```

## 3. Run the app

```bash Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
python app.py
```

```bash TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx tsx index.ts
```

```bash Java/Kotlin theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
./gradlew run
```

## 4. View your trace

In the [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-observability-quickstart), select your agent, go to **Tracing**, and select the environment configured during setup. For more information, see [Navigate agents](/langsmith/navigate-agents).

Click the `assistant` row to open the trace. The **Trajectory** tab shows the conversation as it was sent to the model. Select the **Details** tab to see the full run tree, including the `assistant` function with the `get_context` tool call and the model call nested inside it.

![LangSmith UI showing a trace with an outer agent span and a nested LLM call span.](https://mintcdn.com/langchain-5e9cc07a/EKYgNtnIIDPnseTv/langsmith/images/trace-quickstart-app.png?fit=max\&auto=format\&n=EKYgNtnIIDPnseTv\&q=85\&s=35b19b5e1e978d13cdbb61058334eeb4)

The outer span captures your `assistant` function's inputs and outputs. The nested **get_context** span (**getContext** in TypeScript) records the tool call, and the model span (**ChatOpenAI**, **ChatAnthropic**, or **ChatGoogleGenerativeAI**) records the exact prompt sent to the model and the response returned.

> [!TIP]
>
> You can also inspect traces from the terminal using the [LangSmith CLI](/langsmith/langsmith-cli).

## Next steps

* [Tracing integrations](/langsmith/integrations): LangChain, LangGraph, Anthropic, and other providers.
* [Trace an agent](/langsmith/observability-llm-tutorial): a full lifecycle tutorial, from prototyping through production.
* [Filter traces](/langsmith/filter-traces): search the traces in an agent environment.
* [Log traces to an agent](/langsmith/log-traces-to-agent): configure the agent and environment in code or with environment variables.
* [Agent Registry](/langsmith/agent-registry): how workspaces organize agents and their environments.

After logging traces, ask [Engine](/langsmith/ask-engine) to analyze them and get AI-powered insights into your agent's performance.

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/observability-quickstart.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).