<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Vercel AI Gateway | https://docs.langchain.com/oss/javascript/integrations/chat/vercel-ai-gateway -->

# Vercel AI 网关

使用 LangChain JavaScript 通过 ChatOpenAI 聊天模型与 Vercel AI Gateway 集成。

[Vercel AI Gateway](https://vercel.com/docs/ai-gateway) 是一个与 OpenAI 兼容的 API，适用于来自 OpenAI、Anthropic、Google、DeepSeek 等的模型，具有提供商回退和支出跟踪功能。 LangChain 通过 [⟦T2⟧](https://reference.langchain.com/javascript/langchain-openai/ChatOpenAI) 使用自定义 `baseURL` 连接到它。

> [!注意]
>
> `ChatOpenAI` 可能不完全支持网关在聊天完成 API 之上构建的功能。详情请参阅[Chat Completions API](/oss/javascript/integrations/chat#chat-completions-api)。

## 设置

安装`@langchain/openai`并将`AI_GATEWAY_API_KEY`设置为您[create in Vercel](https://vercel.com/docs/ai-gateway/authentication)的API密钥：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npm install @langchain/openai @langchain/core
export AI_GATEWAY_API_KEY="your-api-key"
```

## 实例化

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { ChatOpenAI } from "@langchain/openai";

const model = new ChatOpenAI({
  model: "anthropic/claude-sonnet-5",
  apiKey: process.env.AI_GATEWAY_API_KEY,
  configuration: {
    baseURL: "https://ai-gateway.vercel.sh/v1",
  },
});

const response = await model.invoke("Explain RAG in one sentence.");
console.log(response.contentBlocks);
```

请参阅 [Vercel AI Gateway documentation](https://vercel.com/docs/ai-gateway) 了解完整的模型目录、路由策略和 BYOK 选项。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/chat/vercel-ai-gateway.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。