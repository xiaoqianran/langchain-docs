<!-- langchain-docs: Vector store integrations | https://docs.langchain.com/oss/javascript/integrations/vectorstores/index -->

# Vector store integrations

Integrate with vector stores using LangChain JavaScript.

## Overview

A [vector store](/oss/javascript/integrations/vectorstores) stores [embedded](/oss/javascript/integrations/embeddings) data and performs similarity search.

```mermaid theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
flowchart LR

    subgraph "📥 Indexing phase (store)"
        A[📄 Documents] --> B[🔢 Embedding model]
        B --> C[🔘 Embedding vectors]
        C --> D[(Vector store)]
    end

    subgraph "📤 Query phase (retrieval)"
        E[❓ Query text] --> F[🔢 Embedding model]
        F --> G[🔘 Query vector]
        G --> H[🔍 Similarity search]
        H --> D
        D --> I[📄 Top-k results]
    end

    classDef process fill:#E5F4FF,stroke:#006DDD,stroke-width:2px,color:#030710
    class A,B,C,D,E,F,G,H,I process
```

### Interface

LangChain provides a unified interface for vector stores, allowing you to:

* `addDocuments` - Add documents to the store.
* `delete` - Remove stored documents by ID.
* `similaritySearch` - Query for semantically similar documents.

This abstraction lets you switch between different implementations without altering your application logic.

### Initialization

Most vectorstores in LangChain accept an embedding model as an argument when initializing the vector store.

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { OpenAIEmbeddings } from "@langchain/openai";
import { MemoryVectorStore } from "@langchain/classic/vectorstores/memory";

const embeddings = new OpenAIEmbeddings({
  model: "text-embedding-3-small",
});
const vectorStore = new MemoryVectorStore(embeddings);
```

### Adding documents

You can add documents to the vector store by using the `addDocuments` function.

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Document } from "@langchain/core/documents";
const document = new Document({
  pageContent: "Hello world",
});
await vectorStore.addDocuments([document]);
```

### Deleting documents

You can delete documents from the vector store by using the `delete` function.

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
await vectorStore.delete({
  filter: {
    pageContent: "Hello world",
  },
});
```

### Similarity search

Issue a semantic query using `similaritySearch`, which returns the closest embedded documents:

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const results = await vectorStore.similaritySearch("Hello world", 10);
```

Many vector stores support parameters like:

* `k` — number of results to return
* `filter` — conditional filtering based on metadata

### Similarity metrics & indexing

Embedding similarity may be computed using:

* **Cosine similarity**
* **Euclidean distance**
* **Dot product**

Efficient search often employs indexing methods such as HNSW (Hierarchical Navigable Small World), though specifics depend on the vector store.

### Metadata filtering

Filtering by metadata (e.g., source, date) can refine search results:

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
vectorStore.similaritySearch("query", 2, { source: "tweets" });
```

> [!NOTE]
>
> Support for metadata-based filtering varies between implementations.
> Check the documentation of your chosen vector store for details.

## Top integrations

**Select embedding model:**

> [accordion] OpenAI
>
> Install dependencies:
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm install @langchain/openai @langchain/core
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/openai @langchain/core
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm add @langchain/openai @langchain/core
> ```
>
> Add environment variables:
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> OPENAI_API_KEY=your-api-key
> ```
>
> Instantiate the model:
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { OpenAIEmbeddings } from "@langchain/openai";
>
> const embeddings = new OpenAIEmbeddings({
>   model: "text-embedding-3-large"
> });
> ```

> [accordion] Azure
>
> Install dependencies
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm install @langchain/openai @langchain/core
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/openai @langchain/core
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm add @langchain/openai @langchain/core
> ```
>
> Add environment variables:
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> AZURE_OPENAI_API_INSTANCE_NAME=<YOUR_INSTANCE_NAME>
> AZURE_OPENAI_API_KEY=<YOUR_KEY>
> AZURE_OPENAI_API_VERSION="2024-02-01"
> ```
>
> Instantiate the model:
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { AzureOpenAIEmbeddings } from "@langchain/openai";
>
> const embeddings = new AzureOpenAIEmbeddings({
>   azureOpenAIApiEmbeddingsDeploymentName: "text-embedding-ada-002"
> });
> ```

> [accordion] AWS
>
> Install dependencies:
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm i @langchain/aws
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/aws
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm add @langchain/aws
> ```
>
> Add environment variables:
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> BEDROCK_AWS_REGION=your-region
> ```
>
> Instantiate the model:
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { BedrockEmbeddings } from "@langchain/aws";
>
> const embeddings = new BedrockEmbeddings({
>   model: "amazon.titan-embed-text-v1"
> });
> ```

> [accordion] Google Gemini
>
> Install dependencies:
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm i @langchain/google-genai
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/google-genai
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm add @langchain/google-genai
> ```
>
> Add environment variables:
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> GOOGLE_API_KEY=your-api-key
> ```
>
> Instantiate the model:
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { GoogleGenerativeAIEmbeddings } from "@langchain/google-genai";
>
> const embeddings = new GoogleGenerativeAIEmbeddings({
>   model: "gemini-embedding-001"
> });
> ```

> [accordion] Gemini Enterprise Agent Platform
>
> Install dependencies:
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm i @langchain/google-vertexai
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/google-vertexai
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm add @langchain/google-vertexai
> ```
>
> Add environment variables:
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> GOOGLE_APPLICATION_CREDENTIALS=credentials.json
> ```
>
> Instantiate the model:
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { VertexAIEmbeddings } from "@langchain/google-vertexai";
>
> const embeddings = new VertexAIEmbeddings({
>   model: "gemini-embedding-001"
> });
> ```

> [accordion] MistralAI
>
> Install dependencies:
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm install @langchain/mistralai @langchain/core
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/mistralai @langchain/core
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm add @langchain/mistralai @langchain/core
> ```
>
> Add environment variables:
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> MISTRAL_API_KEY=your-api-key
> ```
>
> Instantiate the model:
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { MistralAIEmbeddings } from "@langchain/mistralai";
>
> const embeddings = new MistralAIEmbeddings({
>   model: "mistral-embed"
> });
> ```

> [accordion] Cohere
>
> Install dependencies:
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm i @langchain/cohere
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/cohere
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm add @langchain/cohere
> ```
>
> Add environment variables:
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> COHERE_API_KEY=your-api-key
> ```
>
> Instantiate the model:
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { CohereEmbeddings } from "@langchain/cohere";
>
> const embeddings = new CohereEmbeddings({
>   model: "embed-english-v3.0"
> });
> ```

> [accordion] Ollama
>
> Install dependencies:
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm install @langchain/ollama @langchain/core
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/ollama @langchain/core
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm add @langchain/ollama @langchain/core
> ```
>
> Instantiate the model:
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { OllamaEmbeddings } from "@langchain/ollama";
>
> const embeddings = new OllamaEmbeddings({
>   model: "llama2",
>   baseUrl: "http://localhost:11434", // Default value
> });
> ```

> [accordion] Voyage AI
>
> Install dependencies:
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm install @langchain/mongodb @langchain/core
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/mongodb @langchain/core
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm add @langchain/mongodb @langchain/core
> ```
>
> Add environment variables:
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> VOYAGE_API_KEY=your-api-key
> ```
>
> Instantiate the model:
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { VoyageEmbeddings } from "@langchain/mongodb";
>
> const embeddings = new VoyageEmbeddings({
>   model: "voyage-4"
> });
> ```

**Select vector store:**

> [accordion] Memory
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm i langchain
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add langchain
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm add langchain
> ```
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { MemoryVectorStore } from "@langchain/classic/vectorstores/memory";
>
> const vectorStore = new MemoryVectorStore(embeddings);
> ```

> [accordion] MongoDB
>
> > [tab] Manual embedding
> >
> > ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > npm install @langchain/mongodb mongodb @langchain/core
> > ```
> >
> > ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > yarn add @langchain/mongodb mongodb @langchain/core
> > ```
> >
> > ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > pnpm add @langchain/mongodb mongodb @langchain/core
> > ```
> >
> > ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > import { MongoDBAtlasVectorSearch } from "@langchain/mongodb"
> > import { MongoClient } from "mongodb";
> >
> > const client = new MongoClient(process.env.MONGODB_ATLAS_URI!);
> > const collection = client
> >   .db(process.env.MONGODB_ATLAS_DB_NAME)
> >   .collection(process.env.MONGODB_ATLAS_COLLECTION_NAME);
> >
> > const vectorStore = new MongoDBAtlasVectorSearch(embeddings, {
> >   collection,
> >   indexName: "vector_index",
> >   textKey: "text",
> >   embeddingKey: "embedding",
> > });
> > ```
>
> > [tab] Automated embedding
> >
> > ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > npm install @langchain/mongodb mongodb @langchain/core
> > ```
> >
> > ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > yarn add @langchain/mongodb mongodb @langchain/core
> > ```
> >
> > ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > pnpm add @langchain/mongodb mongodb @langchain/core
> > ```
> >
> > ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> > import { MongoDBAtlasVectorSearch } from "@langchain/mongodb"
> > import { MongoClient } from "mongodb";
> >
> > const client = new MongoClient(process.env.MONGODB_ATLAS_URI!);
> > const collection = client
> >   .db(process.env.MONGODB_ATLAS_DB_NAME)
> >   .collection(process.env.MONGODB_ATLAS_COLLECTION_NAME);
> >
> > const vectorStore = new MongoDBAtlasVectorSearch({ collection });
> > ```

> [accordion] Pinecone
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm install @langchain/pinecone @langchain/core @pinecone-database/pinecone
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/pinecone @langchain/core @pinecone-database/pinecone
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm add @langchain/pinecone @langchain/core @pinecone-database/pinecone
> ```
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { PineconeStore } from "@langchain/pinecone";
> import { Pinecone as PineconeClient } from "@pinecone-database/pinecone";
>
> const pinecone = new PineconeClient();
> const vectorStore = new PineconeStore(embeddings, {
>   pineconeIndex,
>   maxConcurrency: 5,
> });
> ```

> [accordion] Redis
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm install @langchain/redis @langchain/core redis
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/redis @langchain/core redis
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm add @langchain/redis @langchain/core redis
> ```
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { RedisVectorStore } from "@langchain/redis";
>
> const vectorStore = new RedisVectorStore(embeddings, {
>   redisClient: client,
>   indexName: "langchainjs-testing",
> });
> ```

> [accordion] Qdrant
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm install @langchain/qdrant @langchain/core
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/qdrant @langchain/core
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm add @langchain/qdrant @langchain/core
> ```
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { QdrantVectorStore } from "@langchain/qdrant";
>
> const vectorStore = await QdrantVectorStore.fromExistingCollection(embeddings, {
>   url: process.env.QDRANT_URL,
>   collectionName: "langchainjs-testing",
> });
> ```

> [accordion] Oracle AI Database
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm i @oracle/langchain-oracledb @langchain/core
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @oracle/langchain-oracledb @langchain/core
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm add @oracle/langchain-oracledb @langchain/core
> ```
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import oracledb from "oracledb";
> import { OracleEmbeddings, OracleVS } from "@oracle/langchain-oracledb";
>
> const connection = await oracledb.getConnection({
>   user: process.env.ORACLE_USER,
>   password: process.env.ORACLE_PASSWORD,
>   connectionString: process.env.ORACLE_DSN,
> });
>
> const embeddings = new OracleEmbeddings(connection, {
>   provider: "database",
>   model: process.env.DEMO_ONNX_MODEL ?? "DEMO_MODEL",
> });
>
> const vectorStore = new OracleVS(embeddings, {
>   client: connection,
>   tableName: "DEMO_VECTORS",
>   query: "Find support tickets mentioning service outages.",
>   distanceStrategy: "DOT",
> });
> await vectorStore.initialize();
> ```

> [accordion] Weaviate
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm install @langchain/weaviate @langchain/core weaviate-client
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add @langchain/weaviate @langchain/core weaviate-client
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm add @langchain/weaviate @langchain/core weaviate-client
> ```
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { WeaviateStore } from "@langchain/weaviate";
>
> const vectorStore = new WeaviateStore(embeddings, {
>     client: weaviateClient,
>     indexName: "Langchainjs_test",
> });
> ```

LangChain.js integrates with a variety of vector stores. You can check out a full list below:

## All vector stores

| Vectorstore | Delete by ID | Filtering | Search by Vector | Search with score | Async | IDs in add Documents | Downloads |
| :- | :- | :- | :- | :- | :- | :- | :- |
| [`WeaviateStore`](/oss/javascript/integrations/vectorstores/weaviate) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/weaviate?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/weaviate) |
| [`PineconeStore`](/oss/javascript/integrations/vectorstores/pinecone) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/pinecone?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/pinecone) |
| [`MongoDBAtlasVectorSearch`](/oss/javascript/integrations/vectorstores/mongodb_atlas) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/mongodb?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/mongodb) |
| [`QdrantVectorStore`](/oss/javascript/integrations/vectorstores/qdrant) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/qdrant?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/qdrant) |
| [`RedisVectorStore`](/oss/javascript/integrations/vectorstores/redis) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/redis?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/redis) |
| [`OracleVS`](/oss/javascript/integrations/vectorstores/oracleai) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@oracle/langchain-oracledb?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@oracle/langchain-oracledb) |
| [`PGVectorStore`](/oss/javascript/integrations/vectorstores/pgvector) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/pgvector?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/pgvector) |
| [`Cloudflare vectorize`](/oss/javascript/integrations/vectorstores/cloudflare_vectorize) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/cloudflare?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/cloudflare) |
| [`Google cloud SQL for postgresql`](/oss/javascript/integrations/vectorstores/google_cloudsql_pg) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/google-cloud-sql-pg?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/google-cloud-sql-pg) |
| [`TurbopufferVectorStore`](/oss/javascript/integrations/vectorstores/turbopuffer) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/turbopuffer?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/turbopuffer) |
| [`Neo4jVectorStore`](/oss/javascript/integrations/vectorstores/neo4jvector) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/neo4j?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/neo4j) |
| [`Azure Cosmos DB for MongoDB vCore (deprecated)`](/oss/javascript/integrations/vectorstores/azure_cosmosdb_mongodb) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/azure-cosmosdb?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/azure-cosmosdb) |
| [`Azure Cosmos DB for NoSQL`](/oss/javascript/integrations/vectorstores/azure_cosmosdb_nosql) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/azure-cosmosdb?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/azure-cosmosdb) |
| [`Azure DocumentDB`](/oss/javascript/integrations/vectorstores/azure_documentdb) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@langchain/azure-cosmosdb?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@langchain/azure-cosmosdb) |
| [`YDB`](/oss/javascript/integrations/vectorstores/ydb) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@ydbjs/langchain?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@ydbjs/langchain) |
| [`SAP HANA Cloud Vector Engine`](/oss/javascript/integrations/vectorstores/sap_hanavector) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@sap/hana-langchain?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@sap/hana-langchain) |
| [`LambdaDB`](https://docs.lambdadb.ai/guides/get-started/quickstart) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@functional-systems/langchain-lambdadb?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@functional-systems/langchain-lambdadb) |
| [`RushDBVectorStore`](https://docs.rushdb.com/connect/langchain) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | [  ![Downloads per month](https://img.shields.io/npm/dm/@rushdb/langchain?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@rushdb/langchain) |
| [`Infino`](https://infino.ai/docs) | | | | | | | [  ![Downloads per month](https://img.shields.io/npm/dm/@infino-ai/langchain-infino?style=flat-square\&label=%20&)](https://www.npmjs.com/package/@infino-ai/langchain-infino) |
| [`langchain`](/oss/javascript/integrations/vectorstores/memory) | | | | | | | N/A |

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/vectorstores/index.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).