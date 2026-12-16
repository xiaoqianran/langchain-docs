<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Vercel AI Gateway integrations | https://docs.langchain.com/oss/javascript/integrations/providers/vercel-ai-gateway -->

# Vercel AI 网关集成

使用 LangChain JavaScript 通过 Vercel AI Gateway 访问来自多个提供商的模型。

[Vercel AI Gateway](https://vercel.com/docs/ai-gateway) 为来自 OpenAI、Anthropic、Google、DeepSeek 等的模型提供统一的 OpenAI 兼容端点 (`https://ai-gateway.vercel.sh/v1`)，并提供提供商回退和支出跟踪。

## 安装

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npm install @langchain/openai @langchain/core
```

在您的环境中设置`AI_GATEWAY_API_KEY`。有关设置详细信息，请参阅[Vercel AI Gateway chat guide](/oss/javascript/integrations/chat/vercel-ai-gateway)。

## 聊天模型

> [卡][Vercel AI Gateway Chat](/oss/javascript/integrations/chat/vercel-ai-gateway)
>
> 通过 Vercel AI Gateway 访问来自多个提供商的聊天模型。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/providers/vercel-ai-gateway.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。