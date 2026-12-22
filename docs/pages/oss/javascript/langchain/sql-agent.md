<!-- langchain-docs: Build a SQL agent | https://docs.langchain.com/oss/javascript/langchain/sql-agent -->

## Overview

In this tutorial, you will learn how to build an agent that can answer questions about a SQL database using LangChain [agents](/oss/javascript/langchain/agents).

At a high level, the agent will:

1. Fetch the available tables and schemas from the database
2. Decide which tables are relevant to the question
3. Fetch the schemas for the relevant tables
4. Generate a query based on the question and information from the schemas
5. Double-check the query for common mistakes using an LLM
6. Execute the query and return the results
7. Correct mistakes surfaced by the database engine until the query is successful
8. Formulate a response based on the results

> [!WARNING]
>
> Building Q\&A systems of SQL databases requires executing model-generated SQL queries. There are inherent risks in doing this. Make sure that your database connection permissions are always scoped as narrowly as possible for your agent's needs. This will mitigate, though not eliminate, the risks of building a model-driven system.

### Concepts

The following tutorial covers the following concepts:

* [Tools](/oss/javascript/langchain/tools) for reading from SQL databases
* LangChain [agents](/oss/javascript/langchain/agents)
* [Human-in-the-loop](/oss/javascript/langchain/human-in-the-loop) processes

## Setup

**1. Install dependencies**

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npm i langchain @langchain/core sqlite3 zod
```

```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
yarn add langchain @langchain/core sqlite3 zod
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm add langchain @langchain/core sqlite3 zod
```

**2. Set up LangSmith**

Set up [LangSmith](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=oss-langchain-sql-agent) to inspect what is happening inside your chain or agent. Then set the following environment variables:

```shell theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
export LANGSMITH_TRACING="true"
export LANGSMITH_API_KEY="..."
```

## Build your SQL agent

**1. Select an LLM**

Select a model that supports [tool-calling](/oss/javascript/integrations/providers/overview):

> [tab] OpenAI
>
> 👉 Read the [OpenAI chat model integration docs](/oss/javascript/integrations/chat/openai/)
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm install @langchain/openai
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm install @langchain/openai
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/openai
> ```
>
> ```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> bun add @langchain/openai
> ```
>
> ```typescript initChatModel theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { initChatModel } from "langchain";
>
> process.env.OPENAI_API_KEY = "your-api-key";
>
> const model = await initChatModel("gpt-6.1-sol");
> ```
>
> ```typescript Model Class theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { ChatOpenAI } from "@langchain/openai";
>
> const model = new ChatOpenAI({
>   model: "gpt-6.1-sol",
>   apiKey: "your-api-key"
> });
> ```

> [tab] Anthropic
>
> 👉 Read the [Anthropic chat model integration docs](/oss/javascript/integrations/chat/anthropic/)
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm install @langchain/anthropic
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm install @langchain/anthropic
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/anthropic
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm add @langchain/anthropic
> ```
>
> ```typescript initChatModel theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { initChatModel } from "langchain";
>
> process.env.ANTHROPIC_API_KEY = "your-api-key";
>
> const model = await initChatModel("claude-sonnet-4-6");
> ```
>
> ```typescript Model Class theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { ChatAnthropic } from "@langchain/anthropic";
>
> const model = new ChatAnthropic({
>   model: "claude-sonnet-4-6",
>   apiKey: "your-api-key"
> });
> ```

> [tab] Azure
>
> 👉 Read the [Azure chat model integration docs](/oss/javascript/integrations/chat/azure/)
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm install @langchain/openai
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm install @langchain/openai
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/openai
> ```
>
> ```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> bun add @langchain/openai
> ```
>
> ```typescript initChatModel theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { initChatModel } from "langchain";
>
> process.env.AZURE_OPENAI_API_KEY = "your-api-key";
> process.env.AZURE_OPENAI_ENDPOINT = "your-endpoint";
> process.env.OPENAI_API_VERSION = "your-api-version";
>
> const model = await initChatModel("azure_openai:gpt-6.1-sol");
> ```
>
> ```typescript Model Class theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { AzureChatOpenAI } from "@langchain/openai";
>
> const model = new AzureChatOpenAI({
>   model: "gpt-6.1-sol",
>   azureOpenAIApiKey: "your-api-key",
>   azureOpenAIApiEndpoint: "your-endpoint",
>   azureOpenAIApiVersion: "your-api-version"
> });
> ```

> [tab] Google Gemini
>
> 👉 Read the [ChatGoogle chat model integration docs](/oss/javascript/integrations/chat/google)
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm install @langchain/google
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm install @langchain/google
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/google
> ```
>
> ```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> bun add @langchain/google
> ```
>
> ```typescript initChatModel theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { initChatModel } from "langchain";
>
> process.env.GOOGLE_API_KEY = "your-api-key";
>
> const model = await initChatModel("google:gemini-4-hydrogen");
> ```
>
> ```typescript Model Class theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { ChatGoogle } from "@langchain/google/node";
>
> const model = new ChatGoogle({
>   model: "gemini-4-hydrogen",
>   apiKey: "your-api-key"
> });
> ```

> [tab] Bedrock Converse
>
> 👉 Read the [AWS Bedrock chat model integration docs](/oss/javascript/integrations/chat/bedrock_converse/)
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm install @langchain/aws
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm install @langchain/aws
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/aws
> ```
>
> ```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> bun add @langchain/aws
> ```
>
> ```typescript initChatModel theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { initChatModel } from "langchain";
>
> // Follow the steps here to configure your credentials:
> // https://docs.aws.amazon.com/bedrock/latest/userguide/getting-started.html
>
> const model = await initChatModel("bedrock:gpt-6.1-sol");
> ```
>
> ```typescript Model Class theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { ChatBedrockConverse } from "@langchain/aws";
>
> // Follow the steps here to configure your credentials:
> // https://docs.aws.amazon.com/bedrock/latest/userguide/getting-started.html
>
> const model = new ChatBedrockConverse({
>   model: "gpt-6.1-sol",
>   region: "us-east-2"
> });
> ```

The output shown in the examples below used OpenAI.

**2. Configure the database**

You will be creating a [SQLite database](https://www.sqlitetutorial.net/sqlite-sample-database/) for this tutorial. SQLite is a lightweight database that is easy to set up and use. We will be loading the `chinook` database, which is a sample database that represents a digital media store.

For convenience, we have hosted the database (`Chinook.db`) on a public GCS bucket.

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import fs from "node:fs/promises";
import path from "node:path";

const url =
  "https://storage.googleapis.com/benchmarks-artifacts/chinook/Chinook.db";
const localPath = path.resolve("Chinook.db");

async function resolveDbPath() {
  try {
    await fs.access(localPath);
    return localPath;
  } catch {
    // Chinook.db not present locally; download it.
  }
  const resp = await fetch(url);
  if (!resp.ok)
    throw new Error(`Failed to download DB. Status code: ${resp.status}`);
  const buf = Buffer.from(await resp.arrayBuffer());
  await fs.writeFile(localPath, buf);
  return localPath;
}
```

**3. Add tools for database interactions**

> [!WARNING]
>
> The following database tools are minimal wrappers for demonstration purposes only. They are not intended to be secure or used in production. Use narrowly scoped database permissions and add application-specific validation before executing model-generated SQL.

We will use the `sqlite3` library to query the database and fetch schemas:

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import sqlite3 from "sqlite3";

// Below are minimal tools for demonstration purposes.
async function runQuery(query: string): Promise<any[]> {
  const dbPath = await resolveDbPath();
  const db = new sqlite3.Database(dbPath);
  return new Promise((resolve, reject) => {
    db.all(query, [], (err, rows) => {
      db.close();
      if (err) reject(err);
      else resolve(rows);
    });
  });
}

async function getSchema() {
  const tables = await runQuery(
    "SELECT sql FROM sqlite_master WHERE type='table' AND name NOT LIKE 'sqlite_%';",
  );
  return tables.map((row) => row.sql).join("\n\n");
}
```

**4. Create the agent**

Before running the command, do a check to check the LLM generated command in ` _safe_sql`:

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const DENY_RE =
  /\b(INSERT|UPDATE|DELETE|ALTER|DROP|CREATE|REPLACE|TRUNCATE)\b/i;
const HAS_LIMIT_TAIL_RE = /\blimit\b\s+\d+(\s*,\s*\d+)?\s*;?\s*$/i;

function sanitizeSqlQuery(q) {
  let query = String(q ?? "").trim();

  // block multiple statements (allow one optional trailing ;)
  const semis = [...query].filter((c) => c === ";").length;
  if (semis > 1 || (query.endsWith(";") && query.slice(0, -1).includes(";"))) {
    throw new Error("multiple statements are not allowed.");
  }
  query = query.replace(/;+\s*$/g, "").trim();

  // read-only gate
  if (!query.toLowerCase().startsWith("select")) {
    throw new Error("Only SELECT statements are allowed");
  }
  if (DENY_RE.test(query)) {
    throw new Error("DML/DDL detected. Only read-only queries are permitted.");
  }

  // append LIMIT only if not already present
  if (!HAS_LIMIT_TAIL_RE.test(query)) {
    query += " LIMIT 5";
  }
  return query;
}
```

Then, execute commands with an `execute_sql` tool:

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { tool } from "langchain";
import * as z from "zod";

const executeSql = tool(
  async ({ query }) => {
    const q = sanitizeSqlQuery(query);
    try {
      const result = await runQuery(q);
      return JSON.stringify(result, null, 2);
    } catch (e) {
      const message = e instanceof Error ? e.message : String(e);
      throw new Error(message);
    }
  },
  {
    name: "execute_sql",
    description: "Execute a READ-ONLY SQLite SELECT query and return results.",
    schema: z.object({
      query: z.string().describe("SQLite SELECT query to execute (read-only)."),
    }),
  },
);
```

Use `createAgent` to build a [ReAct agent](https://arxiv.org/pdf/2210.03629) with minimal code. The agent will interpret the request and generate a SQL command. The tools will check the command for safety and then try to execute the command. If the command has an error, the error message is returned to the model. The model can then examine the original request and the new error message and generate a new command. This can continue until the LLM generates the command successfully or reaches an end count. This pattern of providing a model with feedback - error messages in this case - is very powerful.

Initialize the agent with a descriptive system prompt to customize its behavior:

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { SystemMessage } from "langchain";

const getSystemPrompt = async () =>
  new SystemMessage(`You are a careful SQLite analyst.

Authoritative schema (do not invent columns/tables):
${await getSchema()}

Rules:
- Think step-by-step.
- When you need data, call the tool \`execute_sql\` with ONE SELECT query.
- Read-only; no INSERT/UPDATE/DELETE/ALTER/DROP/CREATE/REPLACE/TRUNCATE.
- Limit to 5 rows unless user explicitly asks otherwise.
- If the tool returns 'Error:', revise the SQL and try again.
- Limit the number of attempts to 5.
- If you are not successful after 5 attempts, return a note to the user.
- Prefer explicit column lists; avoid SELECT *.
`);
```

Now, create an agent with the model, tools, and prompt:

```ts Google theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent } from "langchain";

let agent = createAgent({
  model: "google:gemini-4-hydrogen",
  tools: [executeSql],
  systemPrompt: await getSystemPrompt(),
});
```

```ts OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent } from "langchain";

let agent = createAgent({
  model: "openai:gpt-6.1-sol",
  tools: [executeSql],
  systemPrompt: await getSystemPrompt(),
});
```

```ts Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent } from "langchain";

let agent = createAgent({
  model: "anthropic:claude-sonnet-5",
  tools: [executeSql],
  systemPrompt: await getSystemPrompt(),
});
```

```ts OpenRouter theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent } from "langchain";

let agent = createAgent({
  model: "openrouter:z-ai/glm-5.2",
  tools: [executeSql],
  systemPrompt: await getSystemPrompt(),
});
```

```ts Fireworks theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent } from "langchain";

let agent = createAgent({
  model: "fireworks:accounts/fireworks/models/glm-5p2",
  tools: [executeSql],
  systemPrompt: await getSystemPrompt(),
});
```

```ts Baseten theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent } from "langchain";

let agent = createAgent({
  model: "baseten:zai-org/GLM-5.2",
  tools: [executeSql],
  systemPrompt: await getSystemPrompt(),
});
```

```ts Ollama theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createAgent } from "langchain";

let agent = createAgent({
  model: "ollama:north-mini-code-1.0",
  tools: [executeSql],
  systemPrompt: await getSystemPrompt(),
});
```

```ts Vercel AI Gateway theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { ChatOpenAI } from "@langchain/openai";
import { createAgent } from "langchain";

const gatewayModel = new ChatOpenAI({
  model: "anthropic/claude-sonnet-5",
  apiKey: process.env.AI_GATEWAY_API_KEY,
  configuration: {
    baseURL: "https://ai-gateway.vercel.sh/v1",
  },
});

let agent = createAgent({
  model: gatewayModel,
  tools: [executeSql],
  systemPrompt: await getSystemPrompt(),
});
```

**5. Run the agent**

Run the agent on a sample query and observe its behavior:

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
let question = "Which genre, on average, has the longest tracks?";

for await (const step of await agent.stream(
  { messages: [{ role: "user", content: question }] },
  { streamMode: "values" },
)) {
  const message = step.messages.at(-1);
  console.log(`${message.type}: ${message.text}`);
}
```

> [card] [View example trace](https://smith.langchain.com/public/7c057906-2b50-428d-88c4-2dea33b369ec/r)
>
> Open a public LangSmith run for this example.

```
human: Which genre, on average, has the longest tracks?
ai:
tool: [{"Genre":"Sci Fi & Fantasy","AvgMilliseconds":2911783.0384615385}]
ai: Sci Fi & Fantasy — average track length ≈ 48.5 minutes (about 2,911,783 ms).
```

The agent correctly wrote a query, checked the query, and ran it to inform its final response.

**6. (Optional) Use Studio**

[Studio](/langsmith/studio) provides a "client side" loop as well as memory so you can run this as a chat interface and query the database. You can ask questions like "Tell me the scheme of the database" or "Show me the invoices for the 5 top customers". You will see the SQL command that is generated and the resulting output. The details of how to get that started are below.

> [accordion] Run your agent in Studio
>
> In addition to the previously mentioned packages, you will need to:
>
> ```shell theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm i -g @langchain/langgraph-cli@latest
> ```
>
> In directory you will run in, you will need a `langgraph.json` file with the following contents:
>
> ```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> {
>   "dependencies": ["."],
>   "graphs": {
>       "agent": "./sqlAgent.ts:agent",
>       "graph": "./sqlAgentLanggraph.ts:graph"
>   },
>   "env": ".env"
> }
> ```
>
> Create a file `sqlAgent.ts` and insert this:
>
> ```ts Google theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import fs from "node:fs/promises";
> import path from "node:path";
> import sqlite3 from "sqlite3";
> import { SystemMessage, createAgent, tool } from "langchain";
> import * as z from "zod";
>
> const url =
>   "https://storage.googleapis.com/benchmarks-artifacts/chinook/Chinook.db";
> const localPath = path.resolve("Chinook.db");
>
> async function resolveDbPath() {
>   try {
>     await fs.access(localPath);
>     return localPath;
>   } catch {
>     // Chinook.db not present locally; download it.
>   }
>   const resp = await fetch(url);
>   if (!resp.ok)
>     throw new Error(`Failed to download DB. Status code: ${resp.status}`);
>   const buf = Buffer.from(await resp.arrayBuffer());
>   await fs.writeFile(localPath, buf);
>   return localPath;
> }
>
> // Below are minimal tools for demonstration purposes.
> async function runQuery(query: string): Promise<Record<string, unknown>[]> {
>   const dbPath = await resolveDbPath();
>   const db = new sqlite3.Database(dbPath);
>   return new Promise((resolve, reject) => {
>     db.all(query, [], (err, rows) => {
>       db.close();
>       if (err) reject(err);
>       else resolve(rows as Record<string, unknown>[]);
>     });
>   });
> }
>
> async function getSchema() {
>   const tables = await runQuery(
>     "SELECT sql FROM sqlite_master WHERE type='table' AND name NOT LIKE 'sqlite_%';",
>   );
>   return tables.map((row) => String(row.sql)).join("\n\n");
> }
>
> const DENY_RE =
>   /\b(INSERT|UPDATE|DELETE|ALTER|DROP|CREATE|REPLACE|TRUNCATE)\b/i;
> const HAS_LIMIT_TAIL_RE = /\blimit\b\s+\d+(\s*,\s*\d+)?\s*;?\s*$/i;
>
> function sanitizeSqlQuery(q: string) {
>   let query = String(q ?? "").trim();
>
>   const semis = [...query].filter((c) => c === ";").length;
>   if (semis > 1 || (query.endsWith(";") && query.slice(0, -1).includes(";"))) {
>     throw new Error("multiple statements are not allowed.");
>   }
>   query = query.replace(/;+\s*$/g, "").trim();
>
>   if (!query.toLowerCase().startsWith("select")) {
>     throw new Error("Only SELECT statements are allowed");
>   }
>   if (DENY_RE.test(query)) {
>     throw new Error("DML/DDL detected. Only read-only queries are permitted.");
>   }
>
>   if (!HAS_LIMIT_TAIL_RE.test(query)) {
>     query += " LIMIT 5";
>   }
>   return query;
> }
>
> const executeSql = tool(
>   async ({ query }) => {
>     const q = sanitizeSqlQuery(query);
>     try {
>       const result = await runQuery(q);
>       return JSON.stringify(result, null, 2);
>     } catch (e) {
>       const message = e instanceof Error ? e.message : String(e);
>       throw new Error(message);
>     }
>   },
>   {
>     name: "execute_sql",
>     description: "Execute a READ-ONLY SQLite SELECT query and return results.",
>     schema: z.object({
>       query: z.string().describe("SQLite SELECT query to execute (read-only)."),
>     }),
>   },
> );
>
> const getSystemPrompt = async () =>
>   new SystemMessage(`You are a careful SQLite analyst.
>
> Authoritative schema (do not invent columns/tables):
> ${await getSchema()}
>
> Rules:
> - Think step-by-step.
> - When you need data, call the tool \`execute_sql\` with ONE SELECT query.
> - Read-only; no INSERT/UPDATE/DELETE/ALTER/DROP/CREATE/REPLACE/TRUNCATE.
> - Limit to 5 rows unless user explicitly asks otherwise.
> - If the tool returns 'Error:', revise the SQL and try again.
> - Limit the number of attempts to 5.
> - If you are not successful after 5 attempts, return a note to the user.
> - Prefer explicit column lists; avoid SELECT *.
> `);
>
> export const agent = createAgent({
>   model: "google:gemini-4-hydrogen",
>   tools: [executeSql],
>   systemPrompt: await getSystemPrompt(),
> });
> ```
>
> ```ts OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import fs from "node:fs/promises";
> import path from "node:path";
> import sqlite3 from "sqlite3";
> import { SystemMessage, createAgent, tool } from "langchain";
> import * as z from "zod";
>
> const url =
>   "https://storage.googleapis.com/benchmarks-artifacts/chinook/Chinook.db";
> const localPath = path.resolve("Chinook.db");
>
> async function resolveDbPath() {
>   try {
>     await fs.access(localPath);
>     return localPath;
>   } catch {
>     // Chinook.db not present locally; download it.
>   }
>   const resp = await fetch(url);
>   if (!resp.ok)
>     throw new Error(`Failed to download DB. Status code: ${resp.status}`);
>   const buf = Buffer.from(await resp.arrayBuffer());
>   await fs.writeFile(localPath, buf);
>   return localPath;
> }
>
> // Below are minimal tools for demonstration purposes.
> async function runQuery(query: string): Promise<Record<string, unknown>[]> {
>   const dbPath = await resolveDbPath();
>   const db = new sqlite3.Database(dbPath);
>   return new Promise((resolve, reject) => {
>     db.all(query, [], (err, rows) => {
>       db.close();
>       if (err) reject(err);
>       else resolve(rows as Record<string, unknown>[]);
>     });
>   });
> }
>
> async function getSchema() {
>   const tables = await runQuery(
>     "SELECT sql FROM sqlite_master WHERE type='table' AND name NOT LIKE 'sqlite_%';",
>   );
>   return tables.map((row) => String(row.sql)).join("\n\n");
> }
>
> const DENY_RE =
>   /\b(INSERT|UPDATE|DELETE|ALTER|DROP|CREATE|REPLACE|TRUNCATE)\b/i;
> const HAS_LIMIT_TAIL_RE = /\blimit\b\s+\d+(\s*,\s*\d+)?\s*;?\s*$/i;
>
> function sanitizeSqlQuery(q: string) {
>   let query = String(q ?? "").trim();
>
>   const semis = [...query].filter((c) => c === ";").length;
>   if (semis > 1 || (query.endsWith(";") && query.slice(0, -1).includes(";"))) {
>     throw new Error("multiple statements are not allowed.");
>   }
>   query = query.replace(/;+\s*$/g, "").trim();
>
>   if (!query.toLowerCase().startsWith("select")) {
>     throw new Error("Only SELECT statements are allowed");
>   }
>   if (DENY_RE.test(query)) {
>     throw new Error("DML/DDL detected. Only read-only queries are permitted.");
>   }
>
>   if (!HAS_LIMIT_TAIL_RE.test(query)) {
>     query += " LIMIT 5";
>   }
>   return query;
> }
>
> const executeSql = tool(
>   async ({ query }) => {
>     const q = sanitizeSqlQuery(query);
>     try {
>       const result = await runQuery(q);
>       return JSON.stringify(result, null, 2);
>     } catch (e) {
>       const message = e instanceof Error ? e.message : String(e);
>       throw new Error(message);
>     }
>   },
>   {
>     name: "execute_sql",
>     description: "Execute a READ-ONLY SQLite SELECT query and return results.",
>     schema: z.object({
>       query: z.string().describe("SQLite SELECT query to execute (read-only)."),
>     }),
>   },
> );
>
> const getSystemPrompt = async () =>
>   new SystemMessage(`You are a careful SQLite analyst.
>
> Authoritative schema (do not invent columns/tables):
> ${await getSchema()}
>
> Rules:
> - Think step-by-step.
> - When you need data, call the tool \`execute_sql\` with ONE SELECT query.
> - Read-only; no INSERT/UPDATE/DELETE/ALTER/DROP/CREATE/REPLACE/TRUNCATE.
> - Limit to 5 rows unless user explicitly asks otherwise.
> - If the tool returns 'Error:', revise the SQL and try again.
> - Limit the number of attempts to 5.
> - If you are not successful after 5 attempts, return a note to the user.
> - Prefer explicit column lists; avoid SELECT *.
> `);
>
> export const agent = createAgent({
>   model: "openai:gpt-6.1-sol",
>   tools: [executeSql],
>   systemPrompt: await getSystemPrompt(),
> });
> ```
>
> ```ts Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import fs from "node:fs/promises";
> import path from "node:path";
> import sqlite3 from "sqlite3";
> import { SystemMessage, createAgent, tool } from "langchain";
> import * as z from "zod";
>
> const url =
>   "https://storage.googleapis.com/benchmarks-artifacts/chinook/Chinook.db";
> const localPath = path.resolve("Chinook.db");
>
> async function resolveDbPath() {
>   try {
>     await fs.access(localPath);
>     return localPath;
>   } catch {
>     // Chinook.db not present locally; download it.
>   }
>   const resp = await fetch(url);
>   if (!resp.ok)
>     throw new Error(`Failed to download DB. Status code: ${resp.status}`);
>   const buf = Buffer.from(await resp.arrayBuffer());
>   await fs.writeFile(localPath, buf);
>   return localPath;
> }
>
> // Below are minimal tools for demonstration purposes.
> async function runQuery(query: string): Promise<Record<string, unknown>[]> {
>   const dbPath = await resolveDbPath();
>   const db = new sqlite3.Database(dbPath);
>   return new Promise((resolve, reject) => {
>     db.all(query, [], (err, rows) => {
>       db.close();
>       if (err) reject(err);
>       else resolve(rows as Record<string, unknown>[]);
>     });
>   });
> }
>
> async function getSchema() {
>   const tables = await runQuery(
>     "SELECT sql FROM sqlite_master WHERE type='table' AND name NOT LIKE 'sqlite_%';",
>   );
>   return tables.map((row) => String(row.sql)).join("\n\n");
> }
>
> const DENY_RE =
>   /\b(INSERT|UPDATE|DELETE|ALTER|DROP|CREATE|REPLACE|TRUNCATE)\b/i;
> const HAS_LIMIT_TAIL_RE = /\blimit\b\s+\d+(\s*,\s*\d+)?\s*;?\s*$/i;
>
> function sanitizeSqlQuery(q: string) {
>   let query = String(q ?? "").trim();
>
>   const semis = [...query].filter((c) => c === ";").length;
>   if (semis > 1 || (query.endsWith(";") && query.slice(0, -1).includes(";"))) {
>     throw new Error("multiple statements are not allowed.");
>   }
>   query = query.replace(/;+\s*$/g, "").trim();
>
>   if (!query.toLowerCase().startsWith("select")) {
>     throw new Error("Only SELECT statements are allowed");
>   }
>   if (DENY_RE.test(query)) {
>     throw new Error("DML/DDL detected. Only read-only queries are permitted.");
>   }
>
>   if (!HAS_LIMIT_TAIL_RE.test(query)) {
>     query += " LIMIT 5";
>   }
>   return query;
> }
>
> const executeSql = tool(
>   async ({ query }) => {
>     const q = sanitizeSqlQuery(query);
>     try {
>       const result = await runQuery(q);
>       return JSON.stringify(result, null, 2);
>     } catch (e) {
>       const message = e instanceof Error ? e.message : String(e);
>       throw new Error(message);
>     }
>   },
>   {
>     name: "execute_sql",
>     description: "Execute a READ-ONLY SQLite SELECT query and return results.",
>     schema: z.object({
>       query: z.string().describe("SQLite SELECT query to execute (read-only)."),
>     }),
>   },
> );
>
> const getSystemPrompt = async () =>
>   new SystemMessage(`You are a careful SQLite analyst.
>
> Authoritative schema (do not invent columns/tables):
> ${await getSchema()}
>
> Rules:
> - Think step-by-step.
> - When you need data, call the tool \`execute_sql\` with ONE SELECT query.
> - Read-only; no INSERT/UPDATE/DELETE/ALTER/DROP/CREATE/REPLACE/TRUNCATE.
> - Limit to 5 rows unless user explicitly asks otherwise.
> - If the tool returns 'Error:', revise the SQL and try again.
> - Limit the number of attempts to 5.
> - If you are not successful after 5 attempts, return a note to the user.
> - Prefer explicit column lists; avoid SELECT *.
> `);
>
> export const agent = createAgent({
>   model: "anthropic:claude-sonnet-5",
>   tools: [executeSql],
>   systemPrompt: await getSystemPrompt(),
> });
> ```
>
> ```ts OpenRouter theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import fs from "node:fs/promises";
> import path from "node:path";
> import sqlite3 from "sqlite3";
> import { SystemMessage, createAgent, tool } from "langchain";
> import * as z from "zod";
>
> const url =
>   "https://storage.googleapis.com/benchmarks-artifacts/chinook/Chinook.db";
> const localPath = path.resolve("Chinook.db");
>
> async function resolveDbPath() {
>   try {
>     await fs.access(localPath);
>     return localPath;
>   } catch {
>     // Chinook.db not present locally; download it.
>   }
>   const resp = await fetch(url);
>   if (!resp.ok)
>     throw new Error(`Failed to download DB. Status code: ${resp.status}`);
>   const buf = Buffer.from(await resp.arrayBuffer());
>   await fs.writeFile(localPath, buf);
>   return localPath;
> }
>
> // Below are minimal tools for demonstration purposes.
> async function runQuery(query: string): Promise<Record<string, unknown>[]> {
>   const dbPath = await resolveDbPath();
>   const db = new sqlite3.Database(dbPath);
>   return new Promise((resolve, reject) => {
>     db.all(query, [], (err, rows) => {
>       db.close();
>       if (err) reject(err);
>       else resolve(rows as Record<string, unknown>[]);
>     });
>   });
> }
>
> async function getSchema() {
>   const tables = await runQuery(
>     "SELECT sql FROM sqlite_master WHERE type='table' AND name NOT LIKE 'sqlite_%';",
>   );
>   return tables.map((row) => String(row.sql)).join("\n\n");
> }
>
> const DENY_RE =
>   /\b(INSERT|UPDATE|DELETE|ALTER|DROP|CREATE|REPLACE|TRUNCATE)\b/i;
> const HAS_LIMIT_TAIL_RE = /\blimit\b\s+\d+(\s*,\s*\d+)?\s*;?\s*$/i;
>
> function sanitizeSqlQuery(q: string) {
>   let query = String(q ?? "").trim();
>
>   const semis = [...query].filter((c) => c === ";").length;
>   if (semis > 1 || (query.endsWith(";") && query.slice(0, -1).includes(";"))) {
>     throw new Error("multiple statements are not allowed.");
>   }
>   query = query.replace(/;+\s*$/g, "").trim();
>
>   if (!query.toLowerCase().startsWith("select")) {
>     throw new Error("Only SELECT statements are allowed");
>   }
>   if (DENY_RE.test(query)) {
>     throw new Error("DML/DDL detected. Only read-only queries are permitted.");
>   }
>
>   if (!HAS_LIMIT_TAIL_RE.test(query)) {
>     query += " LIMIT 5";
>   }
>   return query;
> }
>
> const executeSql = tool(
>   async ({ query }) => {
>     const q = sanitizeSqlQuery(query);
>     try {
>       const result = await runQuery(q);
>       return JSON.stringify(result, null, 2);
>     } catch (e) {
>       const message = e instanceof Error ? e.message : String(e);
>       throw new Error(message);
>     }
>   },
>   {
>     name: "execute_sql",
>     description: "Execute a READ-ONLY SQLite SELECT query and return results.",
>     schema: z.object({
>       query: z.string().describe("SQLite SELECT query to execute (read-only)."),
>     }),
>   },
> );
>
> const getSystemPrompt = async () =>
>   new SystemMessage(`You are a careful SQLite analyst.
>
> Authoritative schema (do not invent columns/tables):
> ${await getSchema()}
>
> Rules:
> - Think step-by-step.
> - When you need data, call the tool \`execute_sql\` with ONE SELECT query.
> - Read-only; no INSERT/UPDATE/DELETE/ALTER/DROP/CREATE/REPLACE/TRUNCATE.
> - Limit to 5 rows unless user explicitly asks otherwise.
> - If the tool returns 'Error:', revise the SQL and try again.
> - Limit the number of attempts to 5.
> - If you are not successful after 5 attempts, return a note to the user.
> - Prefer explicit column lists; avoid SELECT *.
> `);
>
> export const agent = createAgent({
>   model: "openrouter:z-ai/glm-5.2",
>   tools: [executeSql],
>   systemPrompt: await getSystemPrompt(),
> });
> ```
>
> ```ts Fireworks theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import fs from "node:fs/promises";
> import path from "node:path";
> import sqlite3 from "sqlite3";
> import { SystemMessage, createAgent, tool } from "langchain";
> import * as z from "zod";
>
> const url =
>   "https://storage.googleapis.com/benchmarks-artifacts/chinook/Chinook.db";
> const localPath = path.resolve("Chinook.db");
>
> async function resolveDbPath() {
>   try {
>     await fs.access(localPath);
>     return localPath;
>   } catch {
>     // Chinook.db not present locally; download it.
>   }
>   const resp = await fetch(url);
>   if (!resp.ok)
>     throw new Error(`Failed to download DB. Status code: ${resp.status}`);
>   const buf = Buffer.from(await resp.arrayBuffer());
>   await fs.writeFile(localPath, buf);
>   return localPath;
> }
>
> // Below are minimal tools for demonstration purposes.
> async function runQuery(query: string): Promise<Record<string, unknown>[]> {
>   const dbPath = await resolveDbPath();
>   const db = new sqlite3.Database(dbPath);
>   return new Promise((resolve, reject) => {
>     db.all(query, [], (err, rows) => {
>       db.close();
>       if (err) reject(err);
>       else resolve(rows as Record<string, unknown>[]);
>     });
>   });
> }
>
> async function getSchema() {
>   const tables = await runQuery(
>     "SELECT sql FROM sqlite_master WHERE type='table' AND name NOT LIKE 'sqlite_%';",
>   );
>   return tables.map((row) => String(row.sql)).join("\n\n");
> }
>
> const DENY_RE =
>   /\b(INSERT|UPDATE|DELETE|ALTER|DROP|CREATE|REPLACE|TRUNCATE)\b/i;
> const HAS_LIMIT_TAIL_RE = /\blimit\b\s+\d+(\s*,\s*\d+)?\s*;?\s*$/i;
>
> function sanitizeSqlQuery(q: string) {
>   let query = String(q ?? "").trim();
>
>   const semis = [...query].filter((c) => c === ";").length;
>   if (semis > 1 || (query.endsWith(";") && query.slice(0, -1).includes(";"))) {
>     throw new Error("multiple statements are not allowed.");
>   }
>   query = query.replace(/;+\s*$/g, "").trim();
>
>   if (!query.toLowerCase().startsWith("select")) {
>     throw new Error("Only SELECT statements are allowed");
>   }
>   if (DENY_RE.test(query)) {
>     throw new Error("DML/DDL detected. Only read-only queries are permitted.");
>   }
>
>   if (!HAS_LIMIT_TAIL_RE.test(query)) {
>     query += " LIMIT 5";
>   }
>   return query;
> }
>
> const executeSql = tool(
>   async ({ query }) => {
>     const q = sanitizeSqlQuery(query);
>     try {
>       const result = await runQuery(q);
>       return JSON.stringify(result, null, 2);
>     } catch (e) {
>       const message = e instanceof Error ? e.message : String(e);
>       throw new Error(message);
>     }
>   },
>   {
>     name: "execute_sql",
>     description: "Execute a READ-ONLY SQLite SELECT query and return results.",
>     schema: z.object({
>       query: z.string().describe("SQLite SELECT query to execute (read-only)."),
>     }),
>   },
> );
>
> const getSystemPrompt = async () =>
>   new SystemMessage(`You are a careful SQLite analyst.
>
> Authoritative schema (do not invent columns/tables):
> ${await getSchema()}
>
> Rules:
> - Think step-by-step.
> - When you need data, call the tool \`execute_sql\` with ONE SELECT query.
> - Read-only; no INSERT/UPDATE/DELETE/ALTER/DROP/CREATE/REPLACE/TRUNCATE.
> - Limit to 5 rows unless user explicitly asks otherwise.
> - If the tool returns 'Error:', revise the SQL and try again.
> - Limit the number of attempts to 5.
> - If you are not successful after 5 attempts, return a note to the user.
> - Prefer explicit column lists; avoid SELECT *.
> `);
>
> export const agent = createAgent({
>   model: "fireworks:accounts/fireworks/models/glm-5p2",
>   tools: [executeSql],
>   systemPrompt: await getSystemPrompt(),
> });
> ```
>
> ```ts Baseten theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import fs from "node:fs/promises";
> import path from "node:path";
> import sqlite3 from "sqlite3";
> import { SystemMessage, createAgent, tool } from "langchain";
> import * as z from "zod";
>
> const url =
>   "https://storage.googleapis.com/benchmarks-artifacts/chinook/Chinook.db";
> const localPath = path.resolve("Chinook.db");
>
> async function resolveDbPath() {
>   try {
>     await fs.access(localPath);
>     return localPath;
>   } catch {
>     // Chinook.db not present locally; download it.
>   }
>   const resp = await fetch(url);
>   if (!resp.ok)
>     throw new Error(`Failed to download DB. Status code: ${resp.status}`);
>   const buf = Buffer.from(await resp.arrayBuffer());
>   await fs.writeFile(localPath, buf);
>   return localPath;
> }
>
> // Below are minimal tools for demonstration purposes.
> async function runQuery(query: string): Promise<Record<string, unknown>[]> {
>   const dbPath = await resolveDbPath();
>   const db = new sqlite3.Database(dbPath);
>   return new Promise((resolve, reject) => {
>     db.all(query, [], (err, rows) => {
>       db.close();
>       if (err) reject(err);
>       else resolve(rows as Record<string, unknown>[]);
>     });
>   });
> }
>
> async function getSchema() {
>   const tables = await runQuery(
>     "SELECT sql FROM sqlite_master WHERE type='table' AND name NOT LIKE 'sqlite_%';",
>   );
>   return tables.map((row) => String(row.sql)).join("\n\n");
> }
>
> const DENY_RE =
>   /\b(INSERT|UPDATE|DELETE|ALTER|DROP|CREATE|REPLACE|TRUNCATE)\b/i;
> const HAS_LIMIT_TAIL_RE = /\blimit\b\s+\d+(\s*,\s*\d+)?\s*;?\s*$/i;
>
> function sanitizeSqlQuery(q: string) {
>   let query = String(q ?? "").trim();
>
>   const semis = [...query].filter((c) => c === ";").length;
>   if (semis > 1 || (query.endsWith(";") && query.slice(0, -1).includes(";"))) {
>     throw new Error("multiple statements are not allowed.");
>   }
>   query = query.replace(/;+\s*$/g, "").trim();
>
>   if (!query.toLowerCase().startsWith("select")) {
>     throw new Error("Only SELECT statements are allowed");
>   }
>   if (DENY_RE.test(query)) {
>     throw new Error("DML/DDL detected. Only read-only queries are permitted.");
>   }
>
>   if (!HAS_LIMIT_TAIL_RE.test(query)) {
>     query += " LIMIT 5";
>   }
>   return query;
> }
>
> const executeSql = tool(
>   async ({ query }) => {
>     const q = sanitizeSqlQuery(query);
>     try {
>       const result = await runQuery(q);
>       return JSON.stringify(result, null, 2);
>     } catch (e) {
>       const message = e instanceof Error ? e.message : String(e);
>       throw new Error(message);
>     }
>   },
>   {
>     name: "execute_sql",
>     description: "Execute a READ-ONLY SQLite SELECT query and return results.",
>     schema: z.object({
>       query: z.string().describe("SQLite SELECT query to execute (read-only)."),
>     }),
>   },
> );
>
> const getSystemPrompt = async () =>
>   new SystemMessage(`You are a careful SQLite analyst.
>
> Authoritative schema (do not invent columns/tables):
> ${await getSchema()}
>
> Rules:
> - Think step-by-step.
> - When you need data, call the tool \`execute_sql\` with ONE SELECT query.
> - Read-only; no INSERT/UPDATE/DELETE/ALTER/DROP/CREATE/REPLACE/TRUNCATE.
> - Limit to 5 rows unless user explicitly asks otherwise.
> - If the tool returns 'Error:', revise the SQL and try again.
> - Limit the number of attempts to 5.
> - If you are not successful after 5 attempts, return a note to the user.
> - Prefer explicit column lists; avoid SELECT *.
> `);
>
> export const agent = createAgent({
>   model: "baseten:zai-org/GLM-5.2",
>   tools: [executeSql],
>   systemPrompt: await getSystemPrompt(),
> });
> ```
>
> ```ts Ollama theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import fs from "node:fs/promises";
> import path from "node:path";
> import sqlite3 from "sqlite3";
> import { SystemMessage, createAgent, tool } from "langchain";
> import * as z from "zod";
>
> const url =
>   "https://storage.googleapis.com/benchmarks-artifacts/chinook/Chinook.db";
> const localPath = path.resolve("Chinook.db");
>
> async function resolveDbPath() {
>   try {
>     await fs.access(localPath);
>     return localPath;
>   } catch {
>     // Chinook.db not present locally; download it.
>   }
>   const resp = await fetch(url);
>   if (!resp.ok)
>     throw new Error(`Failed to download DB. Status code: ${resp.status}`);
>   const buf = Buffer.from(await resp.arrayBuffer());
>   await fs.writeFile(localPath, buf);
>   return localPath;
> }
>
> // Below are minimal tools for demonstration purposes.
> async function runQuery(query: string): Promise<Record<string, unknown>[]> {
>   const dbPath = await resolveDbPath();
>   const db = new sqlite3.Database(dbPath);
>   return new Promise((resolve, reject) => {
>     db.all(query, [], (err, rows) => {
>       db.close();
>       if (err) reject(err);
>       else resolve(rows as Record<string, unknown>[]);
>     });
>   });
> }
>
> async function getSchema() {
>   const tables = await runQuery(
>     "SELECT sql FROM sqlite_master WHERE type='table' AND name NOT LIKE 'sqlite_%';",
>   );
>   return tables.map((row) => String(row.sql)).join("\n\n");
> }
>
> const DENY_RE =
>   /\b(INSERT|UPDATE|DELETE|ALTER|DROP|CREATE|REPLACE|TRUNCATE)\b/i;
> const HAS_LIMIT_TAIL_RE = /\blimit\b\s+\d+(\s*,\s*\d+)?\s*;?\s*$/i;
>
> function sanitizeSqlQuery(q: string) {
>   let query = String(q ?? "").trim();
>
>   const semis = [...query].filter((c) => c === ";").length;
>   if (semis > 1 || (query.endsWith(";") && query.slice(0, -1).includes(";"))) {
>     throw new Error("multiple statements are not allowed.");
>   }
>   query = query.replace(/;+\s*$/g, "").trim();
>
>   if (!query.toLowerCase().startsWith("select")) {
>     throw new Error("Only SELECT statements are allowed");
>   }
>   if (DENY_RE.test(query)) {
>     throw new Error("DML/DDL detected. Only read-only queries are permitted.");
>   }
>
>   if (!HAS_LIMIT_TAIL_RE.test(query)) {
>     query += " LIMIT 5";
>   }
>   return query;
> }
>
> const executeSql = tool(
>   async ({ query }) => {
>     const q = sanitizeSqlQuery(query);
>     try {
>       const result = await runQuery(q);
>       return JSON.stringify(result, null, 2);
>     } catch (e) {
>       const message = e instanceof Error ? e.message : String(e);
>       throw new Error(message);
>     }
>   },
>   {
>     name: "execute_sql",
>     description: "Execute a READ-ONLY SQLite SELECT query and return results.",
>     schema: z.object({
>       query: z.string().describe("SQLite SELECT query to execute (read-only)."),
>     }),
>   },
> );
>
> const getSystemPrompt = async () =>
>   new SystemMessage(`You are a careful SQLite analyst.
>
> Authoritative schema (do not invent columns/tables):
> ${await getSchema()}
>
> Rules:
> - Think step-by-step.
> - When you need data, call the tool \`execute_sql\` with ONE SELECT query.
> - Read-only; no INSERT/UPDATE/DELETE/ALTER/DROP/CREATE/REPLACE/TRUNCATE.
> - Limit to 5 rows unless user explicitly asks otherwise.
> - If the tool returns 'Error:', revise the SQL and try again.
> - Limit the number of attempts to 5.
> - If you are not successful after 5 attempts, return a note to the user.
> - Prefer explicit column lists; avoid SELECT *.
> `);
>
> export const agent = createAgent({
>   model: "ollama:north-mini-code-1.0",
>   tools: [executeSql],
>   systemPrompt: await getSystemPrompt(),
> });
> ```
>
> ```ts Vercel AI Gateway theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { ChatOpenAI } from "@langchain/openai";
> import fs from "node:fs/promises";
> import path from "node:path";
> import sqlite3 from "sqlite3";
> import { SystemMessage, createAgent, tool } from "langchain";
> import * as z from "zod";
>
> const gatewayModel = new ChatOpenAI({
>   model: "anthropic/claude-sonnet-5",
>   apiKey: process.env.AI_GATEWAY_API_KEY,
>   configuration: {
>     baseURL: "https://ai-gateway.vercel.sh/v1",
>   },
> });
>
> const url =
>   "https://storage.googleapis.com/benchmarks-artifacts/chinook/Chinook.db";
> const localPath = path.resolve("Chinook.db");
>
> async function resolveDbPath() {
>   try {
>     await fs.access(localPath);
>     return localPath;
>   } catch {
>     // Chinook.db not present locally; download it.
>   }
>   const resp = await fetch(url);
>   if (!resp.ok)
>     throw new Error(`Failed to download DB. Status code: ${resp.status}`);
>   const buf = Buffer.from(await resp.arrayBuffer());
>   await fs.writeFile(localPath, buf);
>   return localPath;
> }
>
> // Below are minimal tools for demonstration purposes.
> async function runQuery(query: string): Promise<Record<string, unknown>[]> {
>   const dbPath = await resolveDbPath();
>   const db = new sqlite3.Database(dbPath);
>   return new Promise((resolve, reject) => {
>     db.all(query, [], (err, rows) => {
>       db.close();
>       if (err) reject(err);
>       else resolve(rows as Record<string, unknown>[]);
>     });
>   });
> }
>
> async function getSchema() {
>   const tables = await runQuery(
>     "SELECT sql FROM sqlite_master WHERE type='table' AND name NOT LIKE 'sqlite_%';",
>   );
>   return tables.map((row) => String(row.sql)).join("\n\n");
> }
>
> const DENY_RE =
>   /\b(INSERT|UPDATE|DELETE|ALTER|DROP|CREATE|REPLACE|TRUNCATE)\b/i;
> const HAS_LIMIT_TAIL_RE = /\blimit\b\s+\d+(\s*,\s*\d+)?\s*;?\s*$/i;
>
> function sanitizeSqlQuery(q: string) {
>   let query = String(q ?? "").trim();
>
>   const semis = [...query].filter((c) => c === ";").length;
>   if (semis > 1 || (query.endsWith(";") && query.slice(0, -1).includes(";"))) {
>     throw new Error("multiple statements are not allowed.");
>   }
>   query = query.replace(/;+\s*$/g, "").trim();
>
>   if (!query.toLowerCase().startsWith("select")) {
>     throw new Error("Only SELECT statements are allowed");
>   }
>   if (DENY_RE.test(query)) {
>     throw new Error("DML/DDL detected. Only read-only queries are permitted.");
>   }
>
>   if (!HAS_LIMIT_TAIL_RE.test(query)) {
>     query += " LIMIT 5";
>   }
>   return query;
> }
>
> const executeSql = tool(
>   async ({ query }) => {
>     const q = sanitizeSqlQuery(query);
>     try {
>       const result = await runQuery(q);
>       return JSON.stringify(result, null, 2);
>     } catch (e) {
>       const message = e instanceof Error ? e.message : String(e);
>       throw new Error(message);
>     }
>   },
>   {
>     name: "execute_sql",
>     description: "Execute a READ-ONLY SQLite SELECT query and return results.",
>     schema: z.object({
>       query: z.string().describe("SQLite SELECT query to execute (read-only)."),
>     }),
>   },
> );
>
> const getSystemPrompt = async () =>
>   new SystemMessage(`You are a careful SQLite analyst.
>
> Authoritative schema (do not invent columns/tables):
> ${await getSchema()}
>
> Rules:
> - Think step-by-step.
> - When you need data, call the tool \`execute_sql\` with ONE SELECT query.
> - Read-only; no INSERT/UPDATE/DELETE/ALTER/DROP/CREATE/REPLACE/TRUNCATE.
> - Limit to 5 rows unless user explicitly asks otherwise.
> - If the tool returns 'Error:', revise the SQL and try again.
> - Limit the number of attempts to 5.
> - If you are not successful after 5 attempts, return a note to the user.
> - Prefer explicit column lists; avoid SELECT *.
> `);
>
> export const agent = createAgent({
>   model: gatewayModel,
>   tools: [executeSql],
>   systemPrompt: await getSystemPrompt(),
> });
> ```
>
> > [card] [View example trace](https://smith.langchain.com/public/260400bc-ce03-496c-8f4a-6510958ad0a1/r)
> >
> > Open a public LangSmith run for this example.

**7. Implement human-in-the-loop review**

It can be prudent to check the agent's SQL queries before they are executed for any unintended actions or inefficiencies.

LangChain agents feature support for built-in [human-in-the-loop middleware](/oss/javascript/langchain/human-in-the-loop) to add oversight to agent tool calls. Let's configure the agent to pause for human review on calling the `execute_sql` tool:

```ts Google theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { humanInTheLoopMiddleware } from "langchain"; // [!code highlight]
import { MemorySaver } from "@langchain/langgraph"; // [!code highlight]

agent = createAgent({
  model: "google:gemini-4-hydrogen",
  tools: [executeSql],
  systemPrompt: await getSystemPrompt(),
  middleware: [
    // [!code highlight]
    humanInTheLoopMiddleware({
      // [!code highlight]
      interruptOn: {
        execute_sql: true, // [!code highlight]
      },
      descriptionPrefix: "Tool execution pending approval", // [!code highlight]
    }),
  ], // [!code highlight]
  checkpointer: new MemorySaver(), // [!code highlight]
});
```

```ts OpenAI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { humanInTheLoopMiddleware } from "langchain"; // [!code highlight]
import { MemorySaver } from "@langchain/langgraph"; // [!code highlight]

agent = createAgent({
  model: "openai:gpt-6.1-sol",
  tools: [executeSql],
  systemPrompt: await getSystemPrompt(),
  middleware: [
    // [!code highlight]
    humanInTheLoopMiddleware({
      // [!code highlight]
      interruptOn: {
        execute_sql: true, // [!code highlight]
      },
      descriptionPrefix: "Tool execution pending approval", // [!code highlight]
    }),
  ], // [!code highlight]
  checkpointer: new MemorySaver(), // [!code highlight]
});
```

```ts Anthropic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { humanInTheLoopMiddleware } from "langchain"; // [!code highlight]
import { MemorySaver } from "@langchain/langgraph"; // [!code highlight]

agent = createAgent({
  model: "anthropic:claude-sonnet-5",
  tools: [executeSql],
  systemPrompt: await getSystemPrompt(),
  middleware: [
    // [!code highlight]
    humanInTheLoopMiddleware({
      // [!code highlight]
      interruptOn: {
        execute_sql: true, // [!code highlight]
      },
      descriptionPrefix: "Tool execution pending approval", // [!code highlight]
    }),
  ], // [!code highlight]
  checkpointer: new MemorySaver(), // [!code highlight]
});
```

```ts OpenRouter theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { humanInTheLoopMiddleware } from "langchain"; // [!code highlight]
import { MemorySaver } from "@langchain/langgraph"; // [!code highlight]

agent = createAgent({
  model: "openrouter:z-ai/glm-5.2",
  tools: [executeSql],
  systemPrompt: await getSystemPrompt(),
  middleware: [
    // [!code highlight]
    humanInTheLoopMiddleware({
      // [!code highlight]
      interruptOn: {
        execute_sql: true, // [!code highlight]
      },
      descriptionPrefix: "Tool execution pending approval", // [!code highlight]
    }),
  ], // [!code highlight]
  checkpointer: new MemorySaver(), // [!code highlight]
});
```

```ts Fireworks theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { humanInTheLoopMiddleware } from "langchain"; // [!code highlight]
import { MemorySaver } from "@langchain/langgraph"; // [!code highlight]

agent = createAgent({
  model: "fireworks:accounts/fireworks/models/glm-5p2",
  tools: [executeSql],
  systemPrompt: await getSystemPrompt(),
  middleware: [
    // [!code highlight]
    humanInTheLoopMiddleware({
      // [!code highlight]
      interruptOn: {
        execute_sql: true, // [!code highlight]
      },
      descriptionPrefix: "Tool execution pending approval", // [!code highlight]
    }),
  ], // [!code highlight]
  checkpointer: new MemorySaver(), // [!code highlight]
});
```

```ts Baseten theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { humanInTheLoopMiddleware } from "langchain"; // [!code highlight]
import { MemorySaver } from "@langchain/langgraph"; // [!code highlight]

agent = createAgent({
  model: "baseten:zai-org/GLM-5.2",
  tools: [executeSql],
  systemPrompt: await getSystemPrompt(),
  middleware: [
    // [!code highlight]
    humanInTheLoopMiddleware({
      // [!code highlight]
      interruptOn: {
        execute_sql: true, // [!code highlight]
      },
      descriptionPrefix: "Tool execution pending approval", // [!code highlight]
    }),
  ], // [!code highlight]
  checkpointer: new MemorySaver(), // [!code highlight]
});
```

```ts Ollama theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { humanInTheLoopMiddleware } from "langchain"; // [!code highlight]
import { MemorySaver } from "@langchain/langgraph"; // [!code highlight]

agent = createAgent({
  model: "ollama:north-mini-code-1.0",
  tools: [executeSql],
  systemPrompt: await getSystemPrompt(),
  middleware: [
    // [!code highlight]
    humanInTheLoopMiddleware({
      // [!code highlight]
      interruptOn: {
        execute_sql: true, // [!code highlight]
      },
      descriptionPrefix: "Tool execution pending approval", // [!code highlight]
    }),
  ], // [!code highlight]
  checkpointer: new MemorySaver(), // [!code highlight]
});
```

```ts Vercel AI Gateway theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { humanInTheLoopMiddleware } from "langchain"; // [!code highlight]
import { MemorySaver } from "@langchain/langgraph"; // [!code highlight]

agent = createAgent({
  model: gatewayModel,
  tools: [executeSql],
  systemPrompt: await getSystemPrompt(),
  middleware: [
    // [!code highlight]
    humanInTheLoopMiddleware({
      // [!code highlight]
      interruptOn: {
        execute_sql: true, // [!code highlight]
      },
      descriptionPrefix: "Tool execution pending approval", // [!code highlight]
    }),
  ], // [!code highlight]
  checkpointer: new MemorySaver(), // [!code highlight]
});
```

> [card] [View example trace](https://smith.langchain.com/public/5f0d1868-1416-45c5-88c2-b57b882ca482/r)
>
> Open a public LangSmith run for this example.

> [!NOTE]
>
> We've added a [checkpointer](/oss/javascript/langchain/short-term-memory) to our agent to allow execution to be paused and resumed. See the [human-in-the-loop guide](/oss/javascript/langchain/human-in-the-loop) for details on this as well as available middleware configurations.

On running the agent, it will now pause for review before executing the `execute_sql` tool:

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
question = "Which genre, on average, has the longest tracks?";
const config = { configurable: { thread_id: "1" } }; // [!code highlight]

for await (const step of await agent.stream(
  { messages: [{ role: "user", content: question }] },
  { ...config, streamMode: "values" }, // [!code highlight]
)) {
  if ("__interrupt__" in step) {
    // [!code highlight]
    console.log("INTERRUPTED:"); // [!code highlight]
    for (const interrupt of step.__interrupt__) {
      // [!code highlight]
      for (const request of interrupt.value.actionRequests) {
        // [!code highlight]
        console.log(request.description); // [!code highlight]
      }
    }
  } else if (step.messages) {
    const message = step.messages.at(-1);
    console.log(`${message.type}: ${message.text}`);
  }
}
```

> [card] [View example trace](https://smith.langchain.com/public/5b8c312e-24b9-49fd-84f0-037972306d0d/r)
>
> Open a public LangSmith run for this example.

```
...

INTERRUPTED:
Tool execution pending approval

Tool: execute_sql
Args: {'query': 'SELECT g.Name AS Genre, AVG(t.Milliseconds) AS AvgTrackLength FROM Track t JOIN Genre g ON t.GenreId = g.GenreId GROUP BY g.Name ORDER BY AvgTrackLength DESC LIMIT 1;'}
```

We can resume execution, in this case accepting the query, using [Command](/oss/javascript/langgraph/graph-api-send-command#combine-control-flow-and-state-updates-with-command):

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Command } from "@langchain/langgraph"; // [!code highlight]

for await (const step of await agent.stream(
  new Command({ resume: { decisions: [{ type: "approve" }] } }), // [!code highlight]
  { ...config, streamMode: "values" },
)) {
  if (step.messages) {
    const message = step.messages.at(-1);
    console.log(`${message.type}: ${message.text}`);
  }
  if ("__interrupt__" in step) {
    console.log("INTERRUPTED:");
    for (const interrupt of step.__interrupt__) {
      for (const request of interrupt.value.actionRequests) {
        console.log(request.description);
      }
    }
  }
}
```

> [card] [View example trace](https://smith.langchain.com/public/c4edee29-df06-4192-9556-4d852f0142cc/r)
>
> Open a public LangSmith run for this example.

```
================================== Ai Message ==================================
Tool Calls:
  execute_sql (call_7oz86Epg7lYRqi9rQHbZPS1U)
 Call ID: call_7oz86Epg7lYRqi9rQHbZPS1U
  Args:
    query: SELECT Genre.Name, AVG(Track.Milliseconds) AS AvgDuration FROM Track JOIN Genre ON Track.GenreId = Genre.GenreId GROUP BY Genre.Name ORDER BY AvgDuration DESC LIMIT 5;
================================= Tool Message =================================
Name: execute_sql

[('Sci Fi & Fantasy', 2911783.0384615385), ('Science Fiction', 2625549.076923077), ('Drama', 2575283.78125), ('TV Shows', 2145041.0215053763), ('Comedy', 1585263.705882353)]
================================== Ai Message ==================================

The genre with the longest average track length is "Sci Fi & Fantasy" with an average duration of about 2,911,783 milliseconds, followed by "Science Fiction" and "Drama."
```

Refer to the [human-in-the-loop guide](/oss/javascript/langchain/human-in-the-loop) for details.

## Next steps

For deeper customization, check out [this tutorial](/oss/javascript/langgraph/sql-agent) for implementing a SQL agent directly using LangGraph primitives.

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langchain/sql-agent.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).