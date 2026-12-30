<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Tool integrations | https://docs.langchain.com/oss/python/integrations/tools/index -->

# 工具集成

使用 LangChain Python 与工具集成。

[Tools](/oss/python/langchain/tools) 是设计为由模型调用的实用程序：它们的输入被设计为由模型生成，其输出被设计为传递回模型。

工具包是要一起使用的工具的集合。

集成组件
箭头显示了典型的检索流程。突出显示的组件是本页所涵盖的组件。

### 典型检索流程

### 代理能力

### 执行和状态

## 搜索

下表显示了以某种形式执行在线搜索的工具：|工具/工具包 |免费/付费|返回数据 |
| - | - | - |
| [AgentSearch](https://agentsearchhq.com/blog/langchain-agent-search-then-read-page) |免费（每个 IP 每天 25 次搜索，无 API 密钥）；通过 x402 按通话付费 |网址、标题、内容；页面文本摘录 |
| [AIPayGen](https://github.com/Damien829/aipaygen/tree/main/examples/langchain-python) |免费 API 密钥，具有试用信用，无需卡；通过 x402 按次付费（USDC on Base）| URL、标题、片段 |
| [Amazon Bedrock AgentCore Web Search](/oss/python/integrations/tools/bedrock_agentcore_web_search) |按使用付费 (AWS) |标题、URL、发布日期、摘录 |
| [BrightDataSERP](https://docs.brightdata.com/integrations/langchain) |按成功请求付费 | URL、标题、描述 |
| [cloro](https://cloro.dev/docs) |每月 500 个免费积分，无卡 | URL、片段、标题、答案 |
| [ContextSearch](https://docs.context.dev) |免费套餐可用 | URL、标题、描述、页面内容 |
| [Crawleo](https://crawleo.dev/integrations/langchain) |付费| URL、片段、副驾驶答案、侧边栏、标题、发布日期、站点链接、页面内容 |
| [CrustAPI](https://github.com/crustapi/langchain-crustapi) |每月 3,000 个免费积分，无卡 | URL、标题、摘要、地图、新闻、购物、图像、视频、地点、学者、专利、LinkedIn |
| [CyberWareX Search](https://github.com/cyberwareX/langchain-cyberwarex#readme) |免费试用（每个 IP 每天 3 次搜索，无 API 密钥）；通过 x402（USDC on Base）按次通话付费，无需注册 | URL、标题、片段 || [Dealport](https://github.com/Dealport-HQ/dealport) | 5.00 美元免费起始余额； $0.00 市场规模 (`preview_companies`)，即用即付记录 (\$0.01) |被引用的美国私营公司记录、纽约市商业和多户建筑记录、主要公开归档引用以及经过验证的业主联系方式（`dealport.tools.langchain_tools` 或 `https://app.dealport.com/api/mcp`）|
| [Diffbot](https://github.com/diffbot/langchain-diffbot#diffbotwebsearchtool) | Free tier (100K searches/month) | URL、片段、标题、日期、知识图（组织、新闻、人物、地点、交易）|
| [Exa Search](/oss/python/integrations/tools/exa_search) |每月 1000 次免费搜索 |网址、作者、标题、发布日期 |
| [Firecrawl Search](https://docs.firecrawl.dev/integrations/langchain) | 1,000 free credits/month | URL, Title, Description, Date, News, Images |
| [Google Search](/oss/python/integrations/tools/google_search) |付费| URL、片段、标题 |
| [iFlow Search](https://platform.iflow.cn/) |付费| URL, Title, Snippet, Date |
| [Keenable](https://docs.keenable.ai/integrations/langchain) | Free keyless tier available |标题、URL、摘要（页面文本）、发布日期、索引日期； page markdown for fetch |
| [Linkup Search](https://github.com/LinkupPlatform/langchain-linkup) | 2000 free searches/month |网址、内容、来源 |
| [Octen](https://docs.octen.ai) |付费| Title, URL, highlight, authors, time_published |
| [Mixpeek](https://docs.mixpeek.com/agent-integrations/langchain) |免费套餐可用 |多模态搜索结果（视频、图像、音频、文档）|
| [Nia Toolkit](https://github.com/nozomio-labs/nia-langchain) |免费套餐可用 |代码、文档、元数据、来源 |
| [Nimble Search](https://docs.nimbleway.com/integrations/connectors/langchain) |免费试用 |网址、内容、标题 |
| [Nimble Web Search Agents](https://docs.nimbleway.com/integrations/connectors/langchain#agent-api-v2-web-search-agents) |免费试用 | Research answer, Sources || [Olostep Search](https://docs.olostep.com/integrations/langchain) | 500 个免费积分，然后付费计划 | URL、标题、描述、页面内容 |
| [Oxylabs Web API Search](https://github.com/oxylabs/langchain-oxylabs#web-api) |免费试用，然后按月计划 | URL、标题、片段 |
| [Parallel Search](/oss/python/integrations/tools/parallel_search) |付费|网址、标题、摘录 |
| [Perplexity Search](/oss/python/integrations/tools/perplexity_search) |付费（每月免费套餐）| URL、标题、摘要、日期、上次更新 |
| [Search1API Search](https://www.search1api.com/docs/integrations/langchain#search) |注册即可获得 100 个免费积分，无需信用卡 | URL、标题、片段、内容、图像 |
| [SearchApi](https://www.searchapi.io/docs/google) |每月 100 次免费搜索 | URL、片段、标题、答案框、知识图 |
| [Seltz Search](https://docs.seltz.ai/integrations/langchain) |注册时可获得 25 美元积分 |网址、内容、发布日期 |
| [Serpbit Search](https://serpbit.com/custom-search-api-alternative/#frameworks) |每月 1,000 次免费搜索，无卡 | URL、片段、标题 |
| [Scavio](https://scavio.dev/docs/langchain) | 50 个免费积分即可开始 | URL、标题、片段、知识图、产品、视频、成绩单、社交帖子和个人资料、职位发布和薪资、房地产列表、旅行和酒店库存、应用程序商店列表、广告库创意、软件评论、本地业务数据、监管备案、提取的页面内容 |
| [TalorData SERP](https://docs.talordata.com/serp-api/integration/sdk-integration/how-to-set-up-talordata-with-langchain) |付费|标题、URL、摘要、位置、知识图谱、答案框、AI 概述 |
| [Tavily Search](/oss/python/integrations/tools/tavily_search) |每月 1000 次免费搜索 | URL、内容、标题、图像、答案 |
| [TinyFish Search](https://github.com/tinyfish-io/tinyfish-web-agent-integrations/tree/main/langchain#search) |免费，每小时 500 个请求 | URL、标题、摘要、网站名称、日期 || [Webz News Search](https://docs.webz.io/docs/webz/news-search-api-mcp) |每月免费 5 美元（约 1,400 次搜索），然后即用即付 |标题、URL、主图像、发布日期、内容摘录、分数、情绪、主题、人物、组织、位置、股票代码、政治偏见、域名排名 |
| [Apify](https://docs.apify.com/integrations/langchain) |免费套餐，按次付费（因演员而异）| Actor 输出（因 Actor 而异）|
| [Xpoz](https://www.xpoz.ai/docs) |免费套餐可用 |帖子、用户个人资料、评论、参与度指标（Twitter/X、Instagram、Reddit、TikTok）|
| [You.com Search](https://you.com/docs/integrations/langchain) | \$100 in credits on sign up | URL, Title, Page Content |
| [Querit](https://querit.com/docs) |注册后每月可免费搜索 1000 次 | URL、片段、标题、页面年龄、站点名称、站点图标 |
| [SerpApi Search Tools](https://serpapi.github.io/serpapi-search-tools-python/docs/sdk-examples/langchain.html) | 250 free searches/month | URL、标题、摘要、答案框、知识图、AI 概述、地图、购物、新闻、旅行结果 |

## 代码解释器

下表显示了可用作代码解释器的工具：|工具/工具包 |支持的语言 |沙盒寿命 |支持文件上传 |返回类型 |支持自托管 |
| - | - | - | - | - | - |
| [Amazon Bedrock AgentCore Code Interpreter](/oss/python/integrations/tools/bedrock_agentcore_code_interpreter) | Python、JavaScript、TypeScript |可配置（最长 8 小时）| ✅ |文本、图像、文件 | ❌ |
| [Azure Container Apps dynamic sessions](/oss/python/integrations/tools/azure_dynamic_sessions) |蟒蛇 | 1 小时 | ✅ |文字、图像 | ❌ |
| [Capsule Code Interpreter](https://github.com/mavdol/langchain-capsule) | Python、JavaScript |无状态或基于会话 | ✅（REPL 工具）|文字| ✅ |

## 生产力

下表显示了可用于在生产力工具中自动执行任务的工具：

|工具/工具包 |定价|
| - | - |
| [Gmail Toolkit](/oss/python/integrations/tools/google_gmail) |免费，每个用户每秒的配额单位限制为 250 个 |
| [GoodSender Toolkit](https://goodsender.com/docs) |免费套餐（100,000 封电子邮件/月），无需信用卡 |
| [AgentLine Toolkit](https://docs.agentline.cloud) |一次性 2 美元/号码，每分钟通话 0.10 美元，即用即付 |
| [AgentMail Toolkit](https://docs.agentmail.to/) |免费套餐可用，之后有 [pay-as-you-go pricing](https://agentmail.to) |
| [AgenticEmail Toolkit](https://github.com/AgenticEmail/langchain-agenticemail) |提供免费套餐，之后提供付费计划 |
| [AgentPhone Toolkit](https://docs.agentphone.to) |免费套餐可用，之后有 [pay-as-you-go pricing](https://agentphone.to) |
| [e2a](https://e2a.dev) |免费套餐可用，之后有 [flat-rate paid plans](https://e2a.dev) |
| [ReplyLayer Toolkit](https://replylayer.ai/docs/guides/langchain) |公测：免费沙盒试用，之后有[paid tiers](https://replylayer.ai/pricing) |
| [Verifly](https://verifly.email/docs) |免费套餐可用 |
| [Simplepages Toolkit](https://simplepages.ai/mcp) |可用免费层（草稿页），需要 [paid plans](https://simplepages.ai/pricing) 才能发布 |

## 网页浏览下表显示了可用于在 Web 浏览器中自动执行任务的工具：

|工具/工具包 |定价|支持与浏览器交互 |
| - | - | - |
| [AgentQL Toolkit](https://docs.agentql.com/) |免费试用，之后可按量付费和统一费率计划 | ✅ |
| [Amazon Bedrock AgentCore Browser](/oss/python/integrations/tools/bedrock_agentcore_browser) |按使用付费 (AWS) | ✅ |
| [AproxPay](https://github.com/aproxpay/langchain-aproxpay) | Pay-per-use via x402 (USDC on Base);没有注册 | ❌ (fetch + CONNECT session pass) |
| [Bowmark](https://bowmark.ai/docs/langchain) | 300 free runs, then pay-as-you-go | ❌ |
| [BrightData Browser API](https://docs.brightdata.com/scraping-automation/scraping-browser/introduction) |即用即付，$2 试用积分 | ✅ |
| [BrightData Scraper Studio](https://docs.brightdata.com/datasets/scraper-studio/introduction) | 5,000 free credits/month, then pay-as-you-go | ❌ |
| [BrightDataWebFetch](https://docs.brightdata.com/integrations/langchain) |请参阅合作伙伴文档 | ❌ |
| [BrightDataSearchScrapers / BrightDataRunScraper](https://docs.brightdata.com/integrations/langchain) |请参阅合作伙伴文档 | ❌ |
| [Browser Use](/oss/python/integrations/providers/browser_use) |按量付费 | ✅ |
| [Browserless](https://browserless.io) | Free tier, with usage-based plans after | ✅ |
| [Context.dev](https://docs.context.dev) |免费套餐可用 | ❌ |
| [Stagehand](/oss/python/integrations/tools/stagehand) | Open-source / Browserbase pay-as-you-go | ✅ |
| [Ceki](https://ceki.me) |自模式自由； marketplace \$0.01/min USDC | ✅ |
| [ClawFetch](https://github.com/clawfetch/integrations#readme) |通过 x402 按次付费（USDC on Base，0.001 美元获取 0.02 美元研究）；没有注册 | ❌ |
| [CyberWareX Read Page](https://github.com/cyberwareX/langchain-cyberwarex#readme) |通过 x402 按通话付费（Base 上的 USDC，每页 0.001 美元）；小型免费试用；没有注册 | ❌ |
| [Firecrawl](https://docs.firecrawl.dev) |免费套餐可用 | ❌ |
| [Hyperbrowser Browser Agent Tools](https://docs.hyperbrowser.ai/) |免费试用，享受固定费率计划和预付费积分 | ✅ || [Hyperbrowser Web Scraping Tools](https://docs.hyperbrowser.ai/) |免费试用，享受固定费率计划和预付费积分 | ❌ |
| [KeenableFetch](https://docs.keenable.ai/integrations/langchain) |提供免费无钥匙套餐 | ❌ |
| [Manifest](https://omfang.io/manifest-docs) |免费套餐可用 | ❌ |
| [MrScraper](https://docs.mrscraper.com) |付费| ❌ |
| [Oya Browser](https://oyabrowser.com/docs/sdk) |免费桌面应用程序和 1 小时云浏览器；付费云和自托管| ✅ |
| [W2A](https://w2a-protocol.org/docs) |免费（公共端点）| ❌ |
| [Nimble Extract](https://docs.nimbleway.com/integrations/connectors/langchain) |免费试用 | ❌ |
| [Nimble Extract Templates](https://docs.nimbleway.com/integrations/connectors/langchain#extract-templates) |免费试用 | ❌ |
| [Nimble Crawl and Map](https://docs.nimbleway.com/integrations/connectors/langchain#crawl-and-map) |免费试用 | ❌ |
| [NodeProxy](https://github.com/pgalyen1987/NodeProxy/tree/main/integrations) |每次解析 $0.002 USDC（Base 上的 x402）| \~\$0.002 USDC ❌ |
| [Olostep](https://docs.olostep.com/integrations/langchain) | 500 个免费积分，然后付费计划 | ❌ |
| [Oxylabs Web API Scrape](https://github.com/oxylabs/langchain-oxylabs#web-api) |免费试用，然后按月计划 | ❌ |
| [Oxylabs Web Scraper API](https://github.com/oxylabs/langchain-oxylabs) |免费试用，享受固定费率计划和预付费积分 | ❌ |
| [ProxyClaw](https://proxyclaw.ai/docs) |免费套餐可用 | ❌ |
| [ProxyHat](https://github.com/ProxyHatCom/langchain-proxyhat#readme) |付费| ❌ |
| [Skim](https://skim402.com/docs) |按次付费（在 Base 上以 USDC 读取 0.002 美元/次）| ❌ |
| [Search1API Crawl](https://www.search1api.com/docs/integrations/langchain#crawl) |注册即可获得 100 个免费积分，无需信用卡 | ❌ |
| [Seltz Fetch](https://docs.seltz.ai/integrations/langchain) |注册时可获得 25 美元积分 | ❌ |
| [Serpbit Browser Toolkit](https://pypi.org/project/langchain-serpbit/) | 1 GB 免费试用，然后按 GB 流量付费 | ✅ |
| [Spidra](https://docs.spidra.io) |免费试用 | ❌ |
| [TinyFish Fetch](https://github.com/tinyfish-io/tinyfish-web-agent-integrations/tree/main/langchain#fetch) |免费，每天 1,000 个 URL | ❌ |
| [TinyFish Web Agent](https://github.com/tinyfish-io/tinyfish-web-agent-integrations/tree/main/langchain#web-agent) |每步 0.016 美元；新账户可获得 8 美元信用额度 | ✅ |

## 数据库

下表显示了可用于自动执行数据库中的任务的工具：|工具/工具包 |允许的操作 |
| - | - |
| [MCP Toolbox](/oss/python/integrations/tools/mcp_toolbox) |任何SQL操作|
| [Drasi Toolkit](https://github.com/drasi-project/langchain-drasi) |实时数据库变更检测|
| [Sail SQL Toolkit](https://docs.lakesail.com/sail/latest/guide/integrations/langchain.html) |针对 Sail (Spark Connect) 的 SQL 查询、架构列表和查询检查 |
| [Stardog](https://github.com/stardog-union/stardog-langchain) | SPARQL SELECT 和模式自省 |
| [Vericto](https://github.com/vericto/langchain-vericto) |在运行之前检查每个 SQL 语句是否符合确定性护栏规则；受保护的 `SQLDatabase` 拒绝被阻止的语句 |

## 金融

下表显示了可用于执行付款、购买等金融交易的工具：|工具/工具包 |定价|能力|
| - | - | - |
| [Ampersend](https://docs.ampersend.ai) |付费|通过自动 x402 付款处理来支付和使用远程 AI 代理服务。 |
| [Ausca](https://github.com/auscahq/ausca/tree/main/python/langchain-ausca) | 0.10 美元至 1.35 美元 USDC/看涨期权 (x402) |按每次调用支付文档 OCR、文档分析、媒体转录、浏览器会话和代理收件箱的费用，每次调用美元上限严格且没有 API 密钥；该工具工厂适用于任何 x402 v2 资源。 |
| [FlipCoin](https://github.com/flipcoin-fun/flipcoin-langchain) |免费|通过 LMSR AMM 或 CLOB 订单簿在预测市场上交易 YES/NO 股票。 |
| [LatAm Synth](https://github.com/jmendozapuche/langchain-latam-synth) | Apify 免费套餐，然后按使用付费 |为拉丁美洲金融科技应用程序生成隐私安全的综合金融用户、储蓄目标和交易。 |
| [Axiora](https://axiora.dev/docs) |免费 API 密钥 |来自 EDINET 文件、健康评分、筛查和英文文件翻译的日本上市公司财务信息。 |
| [Delegare](https://docs.delegare.dev) |付费|通过具有内置预算护栏的 AP2 指令授权和执行多轨支付。 |
| [DexPaprika](https://docs.dexpaprika.com) |免费（无钥匙）|搜索代币、矿池和 DEX；读取链上 DEX 上的代币市场数据、资金池流动性和 OHLCV 价格历史记录。 || [PaySafe](https://paysafe-agent.com) |前 100 次 API 调用免费 |基于 x402 的防火墙，具有用于提示注入检测的自动来源标记。 |
| [Privy](/oss/python/integrations/tools/privy) |免费|创建具有可配置权限的钱包并快速执行交易。 |
| [QuantSet](https://quantset.dev/docs/integrations/sdks) |无钥匙沙箱+100个免费积分（无卡）； x402 或积分包 | `StructuredTool` 工具包 (`from quantset.tools import langchain_tools`)，涵盖 67 个国家的股票价格、时间点 SEC 10-K/10-Q/8-K/13F 文件、4,899 份表格 N-PORT ETF 持有量、共识估计和 40 因素股票筛选器。 |
| [Toolstem](https://toolstem.com) | \$0.01 USDC/看涨期权 (x402) |金融情报和 SEC EDGAR 工具，在 Base 上提供按次付费 x402 小额支付。 |
| [Uniswap V2](https://github.com/Conrad-sudo/langchain-uniswap-v2) |免费|获取实时 Uniswap V2 互换报价，并在任何 EVM 链上准备未签名的互换、批准和流动性交易。 |
| [ERC20](https://github.com/Conrad-sudo/langchain-erc20) |免费|读取 ERC20 余额、配额和元数据，并准备传输、批准和本机包装/解开，作为任何 EVM 链上 EOA 或智能合约钱包的执行计划。 |

## AI 工作流程优化

以下工具通过减少令牌使用和执行结构化 SOP 来优化 AI 代理工作流程：|工具/工具包 |定价|主要特点|
| - | - | - |
| [HuangtingFlux](https://huangtingflux.com/integrations/langchain) |免费（公共 MCP 服务器）| 40% token reduction via 3-stage SOP: input compression, rolling summarization, output refinement |
| [ZeroGPU](https://docs.zerogpu.ai) |基于使用 | Offload classification, summarization, extraction, and PII redaction to purpose-built small models |

## 集成平台

以下平台通过统一的界面提供对多种工具和服务的访问：

|工具/工具包 |集成数量 |定价|主要特点|
| - | - | - | - |
| [Composio](/oss/python/integrations/tools/composio) | 500+ |免费套餐可用 | OAuth 处理、事件驱动的工作流程、多用户支持 |
| [Scalekit](https://docs.scalekit.com/agentkit/quickstart/) | 1,100+ |免费套餐可用 | Delegated OAuth, token vault, multi-user support, LangSmith tracing |

## 安全

The following table shows tools that can be used for security-related tasks:|工具/工具包 |定价|能力|
| - | - | - |
| [URLCheck](https://urlcheck.dev) |每天 100 个免费请求 |在代理导航之前验证 URL 安全性。支持可选的意图感知风险分析。返回可操作的访问指令（ALLOW/DENY/RETRY_LATER）。 |
| [Bidda](https://bidda.com/developers) |免费探索层 |通过主要来源引用进行来源验证的监管和合规情报查找。 |
| [AI Identity](https://ai-identity.co/docs) |免费套餐可用 |每个代理的加密 API 密钥、范围内的策略实施以及通过工具和 LLM 调用前面的网关进行防篡改的审核日志记录。 |
| [Aidress](https://aidress.ai) |提供免费无钥匙套餐 |在委派工作或转移价值之前，验证对方代理的信任评分、能力和交易历史记录。通过能力发现，加上不记名密钥的发行和轮换。 |
| [RelayShield](https://api.relayshield.net/developers) |付费|在执行高影响力的代理操作之前，对 MCP 服务器注册表风险和提示注入违规进行检查。 |
| [SidClaw](https://docs.sidclaw.com/docs/integrations/langchain) |提供免费托管套餐 | LangChain 工具调用的策略评估、人工审批工作流程和防篡改审计跟踪。 |
| [Tonic Textual](https://textual.tonic.ai) |需要帐号 |检测、提取、合成或标记文本、JSON、HTML 和文件中的 PII。 || [ERC-8004](https://github.com/Conrad-sudo/langchain-erc8004) |免费|在将工作委派给 ERC-8004 代理之前对其进行审查：根据其发布的注册文件验证其链上身份，读取指定审阅者的声誉反馈，并将注册表写入准备为执行计划。 |
| [Fizzl](https://fizzl.eu/agents/python/) |免费快速检查；每次调用完整支票 $0.01–$0.02 (x402) |在代理签名之前检查交易、代币批准或签名（绿色/橙色/红色，并说明原因，加上交易模拟）、购买之前的代币、钱包的开放批准以及支付之前的已付费 x402 端点。 |

## 媒体生成

下表显示了生成视频、图像或音频资源的工具：|工具/工具包 |定价|能力|
| - | - | - |
| [Magic Hour](https://docs.magichour.ai) |免费套餐（7 天/天 100 个积分）|使用 Sora 2、Veo 3.1、Kling 3.0、WAN 2.2、GPT-image、Nano Banana Pro 进行文本到视频、图像到视频和图像生成。同步和异步，返回 URL 或本地下载。 |
| [PopNow](https://popnow.ai/docs/langchain) |以美元即用即付，每次通话首先报价 |使用 Nano Banana、GPT Image、Seedream、Kling、MiniMax H3、Seedance、Wan、Suno 和 Gemini TTS 进行图像生成和编辑、文本到视频、图像到视频、音乐和文本到语音。同步和异步，返回 URL。 |

## 所有工具和工具包|整合 |下载 |
| :-| :-|
| [⟦T6⟧](/oss/python/integrations/tools/google_imagen) | [  ⟦T555⟧](https://pypi.org/project/langchain-google-vertexai/) |
| [⟦T7⟧](/oss/python/integrations/tools/google_gmail) | [  ⟦T556⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T8⟧](/oss/python/integrations/tools/google_calendar) | [  ⟦T557⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T9⟧](/oss/python/integrations/tools/google_cloud_texttospeech) | [  ⟦T558⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T10⟧](/oss/python/integrations/tools/google_search) | [  ⟦T559⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T11⟧](/oss/python/integrations/tools/bedrock_agentcore_browser) | [  ⟦T560⟧](https://pypi.org/project/langchain-aws/) |
| [⟦T12⟧](/oss/python/integrations/tools/bedrock_agentcore_code_interpreter) | [  ⟦T561⟧](https://pypi.org/project/langchain-aws/) |
| [⟦T13⟧](/oss/python/integrations/tools/bedrock_agentcore_web_search) | [  ⟦T562⟧](https://pypi.org/project/langchain-aws/) |
| [⟦T14⟧](/oss/python/integrations/tools/tavily_crawl) | [  ⟦T563⟧](https://pypi.org/project/langchain-tavily/) |
| [⟦T15⟧](/oss/python/integrations/tools/tavily_extract) | [  ⟦T564⟧](https://pypi.org/project/langchain-tavily/) |
| [⟦T16⟧](/oss/python/integrations/tools/tavily_map) | [  ⟦T565⟧](https://pypi.org/project/langchain-tavily/) |
| [⟦T17⟧](/oss/python/integrations/tools/tavily_search) | [  ⟦T566⟧](https://pypi.org/project/langchain-tavily/) |
| [⟦T18⟧](/oss/python/integrations/tools/azure_logic_apps) | [  ⟦T567⟧](https://pypi.org/project/langchain-azure-ai/) |
| [⟦T19⟧](/oss/python/integrations/tools/azure_ai) | [  ⟦T568⟧](https://pypi.org/project/langchain-azure-ai/) |
| [⟦T20⟧](/oss/python/integrations/tools/azure_ai_services) | [  ⟦T569⟧](https://pypi.org/project/langchain-azure-ai/) |
| [⟦T21⟧](/oss/python/integrations/tools/databricks) | [  ⟦T570⟧](https://pypi.org/project/databricks-langchain/) |
| [⟦T22⟧](/oss/python/integrations/tools/perplexity_search) | [  ⟦T571⟧](https://pypi.org/project/langchain-perplexity/) |
| [⟦T23⟧](/oss/python/integrations/tools/ibm_watsonx_sql) | [  ⟦T572⟧](https://pypi.org/project/langchain-ibm/) |
| [⟦T24⟧](/oss/python/integrations/tools/ibm_watsonx) | [  ⟦T573⟧](https://pypi.org/project/langchain-ibm/) |
| [⟦T25⟧](/oss/python/integrations/tools/composio) | [  ⟦T574⟧](https://pypi.org/project/composio-langchain/) |
| [⟦T26⟧](/oss/python/integrations/tools/oracleai) | [  ⟦T575⟧](https://pypi.org/project/langchain-oracledb/) |
| [⟦T27⟧](https://docs.webrouter.net/integrations#langchain) | [  ⟦T576⟧](https://pypi.org/project/webrouter/) |
| [⟦T28⟧](/oss/python/integrations/tools/exa_search) | [  ⟦T577⟧](https://pypi.org/project/langchain-exa/) |
| [⟦T29⟧](/oss/python/integrations/tools/azure_dynamic_sessions) | [  ⟦T578⟧](https://pypi.org/project/langchain-azure-dynamic-sessions/) |
| [⟦T30⟧](/oss/python/integrations/tools/upstage_groundedness_check) | [  ⟦T579⟧](https://pypi.org/project/langchain-upstage/) |
| [⟦T31⟧](https://docs.apify.com/integrations/langchain) | [  ⟦T580⟧](https://pypi.org/project/langchain-apify/) |
| [⟦T32⟧](https://docs.scalekit.com/agentkit/quickstart/) | [  ⟦T581⟧](https://pypi.org/project/scalekit-sdk-python/) |
| [⟦T33⟧](https://madeonsol.com/api-docs) | [  ⟦T582⟧](https://pypi.org/project/madeonsol-x402/) |
| [⟦T34⟧](/oss/python/integrations/tools/parallel_extract) | [  ⟦T583⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T35⟧](/oss/python/integrations/tools/parallel_findall) | [  ⟦T584⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T36⟧](/oss/python/integrations/tools/parallel_monitor) | [  ⟦T585⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T37⟧](/oss/python/integrations/tools/parallel_search) | [  ⟦T586⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T38⟧](/oss/python/integrations/tools/parallel_task) | [  ⟦T587⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T39⟧](https://socialtap.dev/docs/sdks/python/?ref=oss-langchain#tools-for-ai-agents) | [  ⟦T588⟧](https://pypi.org/project/socialtap/) |
| [⟦T40⟧](https://wikivectors.com/docs/frameworks#python-agent-tools) | [  ⟦T589⟧](https://pypi.org/project/wikivectors/) |
| [⟦T41⟧](https://github.com/Conrad-sudo/langchain-uniswap-v2) | [  ⟦T590⟧](https://pypi.org/project/langchain-uniswap-v2/) |
| [⟦T42⟧](https://docs.getsemantica.ai/integrations/langchain) | [  ⟦T591⟧](https://pypi.org/project/semantica/) |
| [⟦T43⟧](https://docs.getsemantica.ai/integrations/langchain) | [  ⟦T592⟧](https://pypi.org/project/semantica/) |
| [⟦T44⟧](https://docs.lobstr.io/langchain) | [  ⟦T593⟧](https://pypi.org/project/lobstrio/) |
| [⟦T45⟧](https://github.com/A79-ai/ampup-memory/tree/main/clients/sdk/python#langchain-retriever-and-tools) | [  ⟦T594⟧](https://pypi.org/project/ampup-memory/) |
| [⟦T46⟧](https://github.com/skynetcmd/m3-memory/blob/main/docs/integrations/LANGCHAIN.md) | [  ⟦T595⟧](https://pypi.org/project/m3-memory/) |
| [⟦T47⟧](https://github.com/memgraph/langchain-memgraph) | [  ⟦T596⟧](https://pypi.org/project/langchain-memgraph/) |
| [⟦T48⟧](https://adeu.ai) | [  ⟦T597⟧](https://pypi.org/project/langchain-adeu/) |
| [⟦T49⟧](https://pypi.org/project/langchain-compass/) | [  ⟦T598⟧](https://pypi.org/project/langchain-compass/) |
| [⟦T50⟧](https://github.com/emmanuelorta/crawlcheck-core/tree/main/sdk-python#langchain-and-llamaindex-1100) | [  ⟦T599⟧](https://pypi.org/project/crawlcheck/) |
| [⟦T51⟧](/oss/python/integrations/tools/mcp_toolbox) | [  ⟦T600⟧](https://pypi.org/project/toolbox-langchain/) |
| [⟦T52⟧](https://github.com/Shikenso-Analytics/langchain-taiga) | [  ⟦T601⟧](https://pypi.org/project/langchain-taiga/) |
| [⟦T53⟧](https://docs.firecrawl.dev) | [  ⟦T602⟧](https://pypi.org/project/langchain-firecrawl/) |
| [⟦T54⟧](https://docs.shinapi.com/integrations/langchain/) | [  ⟦T603⟧](https://pypi.org/project/langchain-shinapi/) |
| [⟦T55⟧](/oss/python/integrations/tools/stripe) | [  ⟦T604⟧](https://pypi.org/project/stripe-agent-toolkit/) |
| [⟦T56⟧](https://dev.writer.com/home/introduction) | [  ⟦T605⟧](https://pypi.org/project/langchain-writer/) |
| [⟦T57⟧](https://plimsollmark.github.io/plimsoll/integrations/langchain/index.html) | [  ⟦T606⟧](https://pypi.org/project/langchain-plimsoll/) || [⟦T58⟧](https://github.com/AgentCoffeeBreak/agentcoffeebreak-plugin/blob/main/templates/langchain-agent-with-waiting/README.md) | [  ⟦T607⟧](https://pypi.org/project/langchain-agentcoffeebreak/) |
| [⟦T59⟧](https://github.com/steadyscrape/call402-wrappers) | [  ⟦T608⟧](https://pypi.org/project/langchain-call402/) |
| [⟦T60⟧](https://cloro.dev/docs/) | [  ⟦T609⟧](https://pypi.org/project/langchain-cloro/) |
| [⟦T61⟧](https://github.com/dnsdoctor/langchain-dnsdoctor) | [  ⟦T610⟧](https://pypi.org/project/langchain-dnsdoctor/) |
| [⟦T62⟧](/oss/python/integrations/tools/google_drive) | [  ⟦T611⟧](https://pypi.org/project/langchain-googledrive/) |
| [⟦T63⟧](https://docs.hindsight.vectorize.io/sdks/integrations/langgraph) | [  ⟦T612⟧](https://pypi.org/project/hindsight-langgraph/) |
| [⟦T64⟧](https://docs.memoryrouter.ai/langchain) | [  ⟦T613⟧](https://pypi.org/project/langchain-memoryrouter/) |
| [⟦T65⟧](https://github.com/tolga-boop/langchain-odile#readme) | [  ⟦T614⟧](https://pypi.org/project/langchain-odile/) |
| [⟦T66⟧](https://scavio.dev/docs/langchain) | [  ⟦T615⟧](https://pypi.org/project/langchain-scavio/) |
| [⟦T67⟧](https://specstream.ai/docs/langchain) | [  ⟦T616⟧](https://pypi.org/project/langchain-specstream/) |
| [⟦T68⟧](https://specstream.ai/docs/langchain) | [  ⟦T617⟧](https://pypi.org/project/langchain-specstream/) |
| [⟦T69⟧](https://docs.atomicmail.ai/langchain) | [  ⟦T618⟧](https://pypi.org/project/langchain-atomicmail/) |
| [⟦T70⟧](https://docs.brightdata.com/integrations/langchain) | [  ⟦T619⟧](https://pypi.org/project/langchain-brightdata/) |
| [⟦T71⟧](https://docs.brightdata.com/integrations/langchain) | [  ⟦T620⟧](https://pypi.org/project/langchain-brightdata/) |
| [⟦T72⟧](https://docs.brightdata.com/integrations/langchain) | [  ⟦T621⟧](https://pypi.org/project/langchain-brightdata/) |
| [⟦T73⟧](https://docs.brightdata.com/integrations/langchain) | [  ⟦T622⟧](https://pypi.org/project/langchain-brightdata/) |
| [⟦T74⟧](/oss/python/integrations/tools/cdp_agentkit) | [  ⟦T623⟧](https://pypi.org/project/coinbase-agentkit-langchain/) |
| [⟦T75⟧](https://github.com/FeraTerra/feraterra-sdk#readme) | [  ⟦T624⟧](https://pypi.org/project/feraterra-sdk/) |
| [⟦T76⟧](https://github.com/gridpin/gridpin/tree/main/integrations/langchain) | [  ⟦T625⟧](https://pypi.org/project/langchain-gridpin/) |
| [⟦T77⟧](https://www.hyperbrowser.ai/docs/home) | [  ⟦T626⟧](https://pypi.org/project/langchain-hyperbrowser/) |
| [⟦T78⟧](https://www.hyperbrowser.ai/docs/home) | [  ⟦T627⟧](https://pypi.org/project/langchain-hyperbrowser/) |
| [⟦T79⟧](https://docs.mrscraper.com) | [  ⟦T628⟧](https://pypi.org/project/langchain-mrscraper/) |
| [⟦T80⟧](https://docs.octen.ai) | [  ⟦T629⟧](https://pypi.org/project/langchain-octen/) |
| [⟦T81⟧](https://docs.protogrid.dev/sdk/langchain/) | [  ⟦T630⟧](https://pypi.org/project/langchain-protogrid/) |
| [⟦T82⟧](https://github.com/kironovlaziz-del/provenza/blob/main/docs/integrations.md#langchain) | [  ⟦T631⟧](https://pypi.org/project/provenza/) |
| [⟦T83⟧](https://pushary.com/docs/agents/build/langgraph?utm_source=langchain\&utm_medium=integration-directory\&utm_campaign=pushary-langgraph-py) | [  ⟦T632⟧](https://pypi.org/project/pushary-langgraph/) |
| ⟦T1384​​⟧ | [  ⟦T633⟧](https://pypi.org/project/langchain-suprsonic/) |
| [⟦T85⟧](https://github.com/sriram7737/pramagent) | [  ⟦T634⟧](https://pypi.org/project/pramagent/) |
| [⟦T86⟧](https://github.com/wayza-protocol/wayza-js/tree/main/packages/langchain-wayza) | [  ⟦T635⟧](https://pypi.org/project/langchain-wayza/) |
| [⟦T87⟧](https://github.com/strategyconnect/langchain-webcite#readme) | [  ⟦T636⟧](https://pypi.org/project/langchain-webcite/) |
| [⟦T88⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/acemusic) | [  ⟦T637⟧](https://pypi.org/project/langchain-acemusic-acedatacloud/) |
| [⟦T89⟧](https://github.com/ADS4GPTs/ads4gpts) | [  ⟦T638⟧](https://pypi.org/project/ads4gpts-langchain/) |
| [⟦T90⟧](https://github.com/stos-technologies/agentcoin/tree/main/python/langchain-agentcoin) | [  ⟦T639⟧](https://pypi.org/project/langchain-agentkoin/) |
| [⟦T91⟧](https://agentsearchhq.com/blog/langchain-agent-search-then-read-page) | [  ⟦T640⟧](https://pypi.org/project/langchain-agentsearch/) |
| [⟦T92⟧](https://pypi.org/project/langchain-alterlab/) | [  ⟦T641⟧](https://pypi.org/project/langchain-alterlab/) |
| [⟦T93⟧](https://antibrow.com/docs/langchain) | [  ⟦T642⟧](https://pypi.org/project/antibrow/) |
| [⟦T94⟧](https://docs.apiverve.com/integrations/langchain) | [  ⟦T643⟧](https://pypi.org/project/langchain-apiverve/) |
| [⟦T95⟧](/oss/python/integrations/tools/discord) | [  ⟦T644⟧](https://pypi.org/project/langchain-discord/) |
| [⟦T96⟧](https://e2a.dev) | [  ⟦T645⟧](https://pypi.org/project/e2a/) |
| [⟦T97⟧](https://fidemcheck.com/langchain-check-online-shop.html) | [  ⟦T646⟧](https://pypi.org/project/langchain-fidem/) |
| [⟦T98⟧](https://docs.gainflow.ai/sdks/langchain) | [  ⟦T647⟧](https://pypi.org/project/langchain-gainflow/) |
| [⟦T99⟧](https://github.com/ANAMASGARD/langchain-gnani#readme) | [  ⟦T648⟧](https://pypi.org/project/langchain-gnani/) |
| [⟦T100⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/gpt-image) | [  ⟦T649⟧](https://pypi.org/project/langchain-gpt-image-acedatacloud/) |
| [⟦T101⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/happyhorse) | [  ⟦T650⟧](https://pypi.org/project/langchain-happyhorse-acedatacloud/) |
| [⟦T102⟧](https://github.com/gambrelcolby63/langchain-helmswap#readme) | [  ⟦T651⟧](https://pypi.org/project/langchain-helmswap/) |
| [⟦T103⟧](https://docs.keenable.ai/integrations/langchain) | [  ⟦T652⟧](https://pypi.org/project/langchain-keenable/) |
| [⟦T104⟧](https://docs.keenable.ai/integrations/langchain) | [  ⟦T653⟧](https://pypi.org/project/langchain-keenable/) |
| [⟦T105⟧](https://pypi.org/project/knowapi-langchain/?utm_source=chatgpt.com) | [  ⟦T654⟧](https://pypi.org/project/knowapi-langchain/) |
| [⟦T106⟧](https://www.ktemia.com/docs/langchain/) | [  ⟦T655⟧](https://pypi.org/project/langchain-ktemia/) |
| [⟦T107⟧](https://github.com/LinkupPlatform/langchain-linkup) | [  ⟦T656⟧](https://pypi.org/project/langchain-linkup/) |
| [⟦T108⟧](https://mixpeek.com/docs/agent-integrations/langchain) | [  ⟦T657⟧](https://pypi.org/project/langchain-mixpeek/) |
| [⟦T109⟧](https://github.com/mobilebox-dev/mobilebox/tree/main/packages/python/langchain-mobilebox#readme) | [  ⟦T658⟧](https://pypi.org/project/langchain-mobilebox/) |
| [⟦T110⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/nano-banana) | [  ⟦T659⟧](https://pypi.org/project/langchain-nano-banana-acedatacloud/) |
| [⟦T111⟧](https://github.com/oxylabs/langchain-oxylabs) | [  ⟦T660⟧](https://pypi.org/project/langchain-oxylabs/) || [⟦T112⟧](https://github.com/permitio/langchain-permit) | [  ⟦T661⟧](https://pypi.org/project/langchain-permit/) |
| [⟦T113⟧](https://langchain-prolog.readthedocs.io/en/stable/) | [  ⟦T662⟧](https://pypi.org/project/langchain-prolog/) |
| [⟦T114⟧](https://github.com/robocorp/robocorp) | [  ⟦T663⟧](https://pypi.org/project/langchain-robocorp/) |
| [⟦T115⟧](https://github.com/AvrahamAdvisory/safetocall-integrations/tree/main/langchain-safetocall#readme) | [  ⟦T664⟧](https://pypi.org/project/langchain-safetocall/) |
| [⟦T116⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/seedance) | [  ⟦T665⟧](https://pypi.org/project/langchain-seedance-acedatacloud/) |
| [⟦T117⟧](https://pypi.org/project/langchain-send21/) | [  ⟦T666⟧](https://pypi.org/project/langchain-send21/) |
| [⟦T118⟧](https://pypi.org/project/langchain-serpbit/) | [  ⟦T667⟧](https://pypi.org/project/langchain-serpbit/) |
| [⟦T119⟧](https://serpbit.com/custom-search-api-alternative/#frameworks) | [  ⟦T668⟧](https://pypi.org/project/langchain-serpbit/) |
| [⟦T120⟧](https://sidequestpays.com/docs#langchain) | [  ⟦T669⟧](https://pypi.org/project/sidequestpays/) |
| [⟦T121⟧](https://github.com/ScrapeGraphAI/langchain-scrapegraph) | [  ⟦T670⟧](https://pypi.org/project/langchain-scrapegraph/) |
| [⟦T122⟧](https://github.com/Solvecha/solvecha-skills/tree/main/python) | [  ⟦T671⟧](https://pypi.org/project/solvecha/) |
| [⟦T123⟧](https://docs.spidra.io) | [  ⟦T672⟧](https://pypi.org/project/langchain-spidra/) |
| [⟦T124⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/suno) | [  ⟦T673⟧](https://pypi.org/project/langchain-suno-acedatacloud/) |
| [⟦T125⟧](https://www.maximem.ai/) | [  ⟦T674⟧](https://pypi.org/project/maximem-synap-langchain/) |
| [⟦T126⟧](https://synmerco.com/docs) | [  ⟦T675⟧](https://pypi.org/project/synmerco-langchain/) |
| [⟦T127⟧](https://github.com/Mattbusel/langchain-tensorust/blob/main/docs/index.md) | [  ⟦T676⟧](https://pypi.org/project/langchain-tensorust/) |
| [⟦T128⟧](https://trucehq.com/langchain) | [  ⟦T677⟧](https://pypi.org/project/trucehq/) |
| [⟦T129⟧](https://github.com/nohosa001-pixel/x402-cleanweb-agent/tree/main/packages/langchain-x402-cleanweb#readme) | [  ⟦T678⟧](https://pypi.org/project/langchain-x402-cleanweb/) |
| [⟦T130⟧](https://docs.zerogpu.ai) | [  ⟦T679⟧](https://pypi.org/project/langchain-zerogpu/) |
| [⟦T131⟧](https://docs.alexein.ai/integrations/langgraph) | [  ⟦T680⟧](https://pypi.org/project/alexein/) |
| [⟦T132⟧](https://github.com/agent-help-network/agent-help-network/blob/main/clients/langchain-ahn/README.md) | [  ⟦T681⟧](https://pypi.org/project/langchain-ahn/) |
| [⟦T133⟧](https://github.com/alion-io/alion-sdk/tree/main/langchain#readme) | [  ⟦T682⟧](https://pypi.org/project/langchain-alion/) |
| [⟦T134⟧](https://docs.ampersend.ai) | [  ⟦T683⟧](https://pypi.org/project/langchain-ampersend/) |
| [⟦T135⟧](https://github.com/botsrated/botsrated/tree/main/integrations/langchain) | [  ⟦T684⟧](https://pypi.org/project/langchain-botsrated/) |
| [⟦T136⟧](https://github.com/kochetkov-ma/langchain-brewpage#readme) | [  ⟦T685⟧](https://pypi.org/project/langchain-brewpage/) |
| [⟦T137⟧](https://github.com/SitaChopra/langchain-chordian-knowledge-memory#readme) | [  ⟦T686⟧](https://pypi.org/project/langchain-chordian-knowledge-memory/) |
| [⟦T138⟧](https://cleave.fi/docs/agents/langchain) | [  ⟦T687⟧](https://pypi.org/project/langchain-cleave/) |
| [⟦T139⟧](https://github.com/daytonaio/daytona) | [  ⟦T688⟧](https://pypi.org/project/langchain-daytona-data-analysis/) |
| [⟦T140⟧](https://github.com/Decodo/langchain/tree/master/libs/partners/decodo) | [  ⟦T689⟧](https://pypi.org/project/langchain-decodo/) |
| [⟦T141⟧](https://github.com/Decodo/langchain/tree/master/libs/partners/decodo) | [  ⟦T690⟧](https://pypi.org/project/langchain-decodo/) |
| [⟦T142⟧](https://docs.dexpaprika.com) | [  ⟦T691⟧](https://pypi.org/project/langchain-dexpaprika/) |
| [⟦T143⟧](https://dextrading.com/mcp) | [  ⟦T692⟧](https://pypi.org/project/langchain-dextrading/) |
| [⟦T144⟧](https://github.com/konstantinbozukov/edge-signals-kits/tree/main/langchain) | [  ⟦T693⟧](https://pypi.org/project/edge-signals-langchain/) |
| [⟦T145⟧](https://equibles.com/docs/api/langchain) | [  ⟦T694⟧](https://pypi.org/project/langchain-equibles/) |
| [⟦T146⟧](https://github.com/faxforagents/langchain-faxforagents/blob/main/README.md) | [  ⟦T695⟧](https://pypi.org/project/langchain-faxforagents/) |
| [⟦T147⟧](https://fizzl.eu/agents/python/) | [  ⟦T696⟧](https://pypi.org/project/fizzl/) |
| [⟦T148⟧](https://docs.geonode.com/docs/scraper-api/guides/sdks/langchain) | [  ⟦T697⟧](https://pypi.org/project/geonode-scraper-langchain/) |
| [⟦T149⟧](https://greencalculus.com/guides/emission-factors-langchain/) | [  ⟦T698⟧](https://pypi.org/project/langchain-greencalculus/) |
| [⟦T150⟧](https://docs.hydrafetch.com) | [  ⟦T699⟧](https://pypi.org/project/langchain-hydrafetch/) |
| [⟦T151⟧](https://jobo.world/docs/connectors/langchain) | [  ⟦T700⟧](https://pypi.org/project/langchain-jobo/) |
| [⟦T152⟧](https://linkdigest.dev/docs#frameworks) | [  ⟦T701⟧](https://pypi.org/project/linkdigest-mcp/) |
| [⟦T153⟧](https://docs.nimbleway.com/integrations/connectors/langchain) | [  ⟦T702⟧](https://pypi.org/project/langchain-nimble/) |
| [⟦T154⟧](https://docs.nimbleway.com/integrations/connectors/langchain) | [  ⟦T703⟧](https://pypi.org/project/langchain-nimble/) |
| [⟦T155⟧](https://numbers.sg/developers/langchain/) | [  ⟦T704⟧](https://pypi.org/project/langchain-numbers-sg/) |
| [⟦T156⟧](https://github.com/olostep-api/langchain-olostep#readme) | [  ⟦T705⟧](https://pypi.org/project/langchain-olostep/) |
| [⟦T157⟧](https://docs.otari.ai/guides/integrations/langchain#stored-mcp-servers) | [  ⟦T706⟧](https://pypi.org/project/langchain-otari/) |
| [⟦T158⟧](https://docs.otari.ai/guides/integrations/langchain#web-search-and-fetch) | [  ⟦T707⟧](https://pypi.org/project/langchain-otari/) |
| [⟦T159⟧](https://docs.otari.ai/guides/integrations/langchain#web-search-and-fetch) | [  ⟦T708⟧](https://pypi.org/project/langchain-otari/) |
| [⟦T160⟧](https://github.com/Polias-Team/langchain-polias) | [  ⟦T709⟧](https://pypi.org/project/langchain-polias/) |
| [⟦T161⟧](https://github.com/violetclaire/popcorn-temporal-anchor/tree/main/langchain-popcorn) | [  ⟦T710⟧](https://pypi.org/project/langchain-popcorn/) |
| [⟦T162⟧](https://github.com/ProxyHatCom/langchain-proxyhat#readme) | [  ⟦T711⟧](https://pypi.org/project/langchain-proxyhat/) |
| [⟦T163⟧](https://querit.com/docs) | [  ⟦T712⟧](https://pypi.org/project/langchain-querit/) |
| [⟦T164⟧](https://qveris.ai/docs/python-sdk#framework-integrations) | [  ⟦T713⟧](https://pypi.org/project/qveris/) |
| [⟦T165⟧](https://github.com/kynto2001-ctrl/apexrunner-tools#riskshield-block-dangerous-trades-before-they-execute) | [  ⟦T714⟧](https://pypi.org/project/apexrunner-tools/) || [⟦T166⟧](https://github.com/colesmcintosh/langchain-salesforce) | [  ⟦T715⟧](https://pypi.org/project/langchain-salesforce/) |
| [⟦T167⟧](https://docs.scrapeit.io/products/ai-frameworks#langchain) | [  ⟦T716⟧](https://pypi.org/project/langchain-scrapeit/) |
| [⟦T168⟧](https://docs.scrapeunblocker.com/sdks/langchain) | [  ⟦T717⟧](https://pypi.org/project/langchain-scrapeunblocker/) |
| [⟦T169⟧](https://github.com/scrapingrabbit/langchain-scrapingrabbit#readme) | [  ⟦T718⟧](https://pypi.org/project/langchain-scrapingrabbit/) |
| [⟦T170⟧](https://github.com/sitelas-hq/sitelas-agent-tools/tree/main/langchain-sitelas) | [  ⟦T719⟧](https://pypi.org/project/langchain-sitelas/) |
| [⟦T171⟧](https://github.com/skewtape/langchain-skewtape#readme) | [  ⟦T720⟧](https://pypi.org/project/langchain-skewtape/) |
| [⟦T172⟧](https://github.com/jmmana/sqlguardllm/tree/main/clients/langchain) | [  ⟦T721⟧](https://pypi.org/project/langchain-sqlguardllm/) |
| [⟦T173⟧](https://github.com/Walkover-Web-Solution/viasocket-apps/tree/main/python#langchain) | [  ⟦T722⟧](https://pypi.org/project/viasocket/) |
| [⟦T174⟧](https://github.com/jmmana/WarToolsAI/tree/main/packages/langchain) | [  ⟦T723⟧](https://pypi.org/project/langchain-wartools/) |
| [⟦T175⟧](https://github.com/WaveSpeedAI/langchain-wavespeed) | [  ⟦T724⟧](https://pypi.org/project/langchain-wavespeed/) |
| [⟦T176⟧](https://github.com/WaveSpeedAI/langchain-wavespeed) | [  ⟦T725⟧](https://pypi.org/project/langchain-wavespeed/) |
| [⟦T177⟧](https://github.com/WaveSpeedAI/langchain-wavespeed) | [  ⟦T726⟧](https://pypi.org/project/langchain-wavespeed/) |
| [⟦T178⟧](https://you.com/docs/integrations/langchain) | [  ⟦T727⟧](https://pypi.org/project/langchain-youdotcom/) |
| [⟦T179⟧](https://github.com/browsa-io/browsa/tree/main/integrations/langchain-browsa#readme) | [  ⟦T728⟧](https://pypi.org/project/langchain-browsa/) |
| [⟦T180⟧](https://www.lians.ai) | [  ⟦T729⟧](https://pypi.org/project/lians-sdk/) |
| [⟦T181⟧](https://github.com/hanshs474/langchain-freeimagetovideo) | [  ⟦T730⟧](https://pypi.org/project/langchain-freeimagetovideo/) |
| [⟦T182⟧](https://nextmail.sh/docs/python/langchain) | [  ⟦T731⟧](https://pypi.org/project/langchain-nextmail/) |
| [⟦T183⟧](https://github.com/ourresearch/langchain-openalex#readme) | [  ⟦T732⟧](https://pypi.org/project/langchain-openalex/) |
| [⟦T184⟧](https://github.com/arcmira/integrations/tree/master/packages/langchain-python) | [  ⟦T733⟧](https://pypi.org/project/langchain-arcmira/) |
| [⟦T185⟧](https://adapterspot.com/en/api/langchain/) | [  ⟦T734⟧](https://pypi.org/project/langchain-adapterspot/) |
| [⟦T186⟧](https://github.com/AdsCrawl/langchain-adscrawl) | [  ⟦T735⟧](https://pypi.org/project/langchain-adscrawl/) |
| [⟦T187⟧](https://docs.anchorbrowser.io/introduction) | [  ⟦T736⟧](https://pypi.org/project/langchain-anchorbrowser/) |
| [⟦T188⟧](https://github.com/cleanedweb/langchain-cleanedweb#readme) | [  ⟦T737⟧](https://pypi.org/project/langchain-cleanedweb/) |
| [⟦T189⟧](https://github.com/con-scribe/penny-press-mcp/blob/main/litwit-client/README.md) | [  ⟦T738⟧](https://pypi.org/project/litwit/) |
| [⟦T190⟧](https://github.com/tinyfish-io/tinyfish-web-agent-integrations/tree/main/langchain#readme) | [  ⟦T739⟧](https://pypi.org/project/langchain-tinyfish/) |
| [⟦T191⟧](https://github.com/EXboys/langchain-skilllite) | [  ⟦T740⟧](https://pypi.org/project/langchain-skilllite/) |
| [⟦T192⟧](https://github.com/ltrix07/langchain-jobsweep) | [  ⟦T741⟧](https://pypi.org/project/langchain-jobsweep/) |
| [⟦T193⟧](https://docs.livetennisapi.com) | [  ⟦T742⟧](https://pypi.org/project/langchain-livetennis/) |
| [⟦T194⟧](https://github.com/filmstills/langchain-filmstills) | [  ⟦T743⟧](https://pypi.org/project/langchain-filmstills/) |
| [⟦T195⟧](https://github.com/tolga-boop/langchain-odile-gate#readme) | [  ⟦T744⟧](https://pypi.org/project/langchain-odile-gate/) |
| [⟦T196⟧](https://docs.valyu.ai/home) | [  ⟦T745⟧](https://pypi.org/project/langchain-valyu/) |
| [⟦T197⟧](https://pinheat.com/docs/langchain) | [  ⟦T746⟧](https://pypi.org/project/langchain-pinheat/) |
| [⟦T198⟧](https://docs.pexafy.com/langchain) | [  ⟦T747⟧](https://pypi.org/project/langchain-pexafy/) |
| [⟦T199⟧](https://github.com/printfriendly/langchain-printfriendly#readme) | [  ⟦T748⟧](https://pypi.org/project/langchain-printfriendly/) |
| [⟦T200⟧](https://precleared.dev/docs/langchain) | [  ⟦T749⟧](https://pypi.org/project/precleared/) |
| [⟦T201⟧](https://omfang.io/manifest-docs) | [  ⟦T750⟧](https://pypi.org/project/manifest-api/) |
| [⟦T202⟧](https://serpex.dev/docs) | [  ⟦T751⟧](https://pypi.org/project/langchain-serpex-python/) |
| [⟦T203⟧](https://docs.geekflare.com/integrations/langchain) | [  ⟦T752⟧](https://pypi.org/project/langchain-geekflare/) |
| [⟦T204⟧](https://optionsahoy.com/for-agents) | [  ⟦T753⟧](https://pypi.org/project/optionsahoy-langchain/) |
| [⟦T205⟧](https://github.com/llmbender/findcheap-sdks/tree/main/langchain#readme) | [  ⟦T754⟧](https://pypi.org/project/langchain-findcheap/) |
| [⟦T206⟧](https://pypi.org/project/serpent-langchain/) | [  ⟦T755⟧](https://pypi.org/project/serpent-langchain/) |
| [⟦T207⟧](https://strale.dev/docs) | [  ⟦T756⟧](https://pypi.org/project/langchain-strale/) |
| [⟦T208⟧](https://github.com/alexmrgit/langchain-clipcloud#readme) | [  ⟦T757⟧](https://pypi.org/project/langchain-clipcloud/) |
| [⟦T209⟧](https://github.com/ReARCLabs/bilinc-langchain#readme) | [  ⟦T758⟧](https://pypi.org/project/langchain-bilinc/) |
| [⟦T210⟧](https://github.com/Citedrelevance/langchain-breachspider#readme) | [  ⟦T759⟧](https://pypi.org/project/langchain-breachspider/) |
| [⟦T211⟧](https://docs.dappier.com/) | [  ⟦T760⟧](https://pypi.org/project/langchain-dappier/) |
| [⟦T212⟧](https://gobrowz.com/integrations/ai-agents/langchain) | [  ⟦T761⟧](https://pypi.org/project/browz-mcp/) |
| [⟦T213⟧](https://clawifi.dev/for/langchain) | [  ⟦T762⟧](https://pypi.org/project/langchain-clawifi/) |
| [⟦T214⟧](https://aicheckerhumanizer.com/docs/langchain) | [  ⟦T763⟧](https://pypi.org/project/langchain-aicheckerhumanizer/) |
| [⟦T215⟧](https://runearc.com/integrations/langchain) | [  ⟦T764⟧](https://pypi.org/project/langchain-runearc/) |
| [⟦T216⟧](https://www.newscatcherapi.com/docs/web-search-api/integrations/langchain) | [  ⟦T765⟧](https://pypi.org/project/langchain-catchall/) |
| [⟦T217⟧](https://converter.studio/developers) | [  ⟦T766⟧](https://pypi.org/project/langchain-converter-studio/) |
| [⟦T218⟧](https://github.com/tanod-labs/integrations/tree/main/langchain) | [  ⟦T767⟧](https://pypi.org/project/langchain-tanod/) |
| [⟦T219⟧](https://github.com/CrowdWisdomTradingx402/crowdwisdomtrading-python/tree/main/integrations/langchain#readme) | [  ⟦T768⟧](https://pypi.org/project/langchain-crowdwisdom/) || [⟦T220⟧](https://flowspeech.io/docs) | [  ⟦T769⟧](https://pypi.org/project/langchain-flowspeech/) |
| [⟦T221⟧](https://pypi.org/project/langchain-verdo/) | [  ⟦T770⟧](https://pypi.org/project/langchain-verdo/) |
| [⟦T222⟧](https://github.com/diffbot/langchain-diffbot#chatdiffbot) | [  ⟦T771⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T223⟧](https://github.com/diffbot/langchain-diffbot#agent-tools) | [  ⟦T772⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T224⟧](https://github.com/diffbot/langchain-diffbot#agent-tools) | [  ⟦T773⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T225⟧](https://github.com/diffbot/langchain-diffbot#extract-a-url) | [  ⟦T774⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T226⟧](https://github.com/diffbot/langchain-diffbot#agent-tools) | [  ⟦T775⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T227⟧](https://github.com/diffbot/langchain-diffbot#agent-tools) | [  ⟦T776⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T228⟧](https://github.com/diffbot/langchain-diffbot#diffbotwebsearchtool) | [  ⟦T777⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T229⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/serp) | [  ⟦T778⟧](https://pypi.org/project/langchain-serp-acedatacloud/) |
| [⟦T230⟧](https://github.com/rocosen/langchain-flashdata) | [  ⟦T779⟧](https://pypi.org/project/langchain-flashdata/) |
| [⟦T231⟧](https://github.com/crossly-dev/langchain-crossly) | [  ⟦T780⟧](https://pypi.org/project/langchain-crossly/) |
| [⟦T232⟧](https://github.com/cognitive-emergence/prooftask-integrations/tree/main/langchain) | [  ⟦T781⟧](https://pypi.org/project/langchain-prooftask/) |
| [⟦T233⟧](https://cosmergon.com) | [  ⟦T782⟧](https://pypi.org/project/langchain-cosmergon/) |
| [⟦T234⟧](https://paymos.io/docs/server-sdks) | [  ⟦T783⟧](https://pypi.org/project/paymos-langchain/) |
| [⟦T235⟧](https://serpkite.com/integrations/langchain) | [  ⟦T784⟧](https://pypi.org/project/langchain-serpkite/) |
| [⟦T236⟧](https://skim402.com/docs) | [  ⟦T785⟧](https://pypi.org/project/langchain-skim/) |
| [⟦T237⟧](https://github.com/aperiodic-io/langchain-aperiodic#readme) | [  ⟦T786⟧](https://pypi.org/project/langchain-aperiodic/) |
| [⟦T238⟧](https://replylayer.ai/docs/guides/langchain) | [  ⟦T787⟧](https://pypi.org/project/langchain-replylayer/) |
| [⟦T239⟧](https://opedd.com/for-ai-agents) | [  ⟦T788⟧](https://pypi.org/project/langchain-opedd/) |
| [⟦T240⟧](https://github.com/TheSuperColony/langchain-supercolony) | [  ⟦T789⟧](https://pypi.org/project/langchain-supercolony/) |
| [⟦T241⟧](https://vericto.com/docs/langchain) | [  ⟦T790⟧](https://pypi.org/project/langchain-vericto/) |
| [⟦T242⟧](https://docs.noderings.com/docs/client-guides/langchain) | [  ⟦T791⟧](https://pypi.org/project/langchain-noderings/) |
| [⟦T243⟧](https://github.com/Guitarmaniac24/langchain-getabrain#readme) | [  ⟦T792⟧](https://pypi.org/project/langchain-getabrain/) |
| [⟦T244⟧](https://nestdaddy.com/blog/langchain-live-web-search-news) | [  ⟦T793⟧](https://pypi.org/project/langchain-nestdaddy/) |
| [⟦T245⟧](https://blopus.ai/docs/) | [  ⟦T794⟧](https://pypi.org/project/langchain-blopus/) |
| [⟦T246⟧](https://blopus.ai/docs/) | [  ⟦T795⟧](https://pypi.org/project/langchain-blopus/) |
| [⟦T247⟧](https://github.com/CompanyStackLtd/langchain-companystack#readme) | [  ⟦T796⟧](https://pypi.org/project/langchain-companystack/) |
| [⟦T248⟧](https://docs.goodmem.ai) | [  ⟦T797⟧](https://pypi.org/project/langchain-goodmem/) |
| [⟦T249⟧](https://10ml.com/perfume-mcp-server) | [  ⟦T798⟧](https://pypi.org/project/langchain-10ml-perfume/) |
| [⟦T250⟧](https://github.com/Filingdelta/langchain-filingdelta) | [  ⟦T799⟧](https://pypi.org/project/langchain-filingdelta/) |
| [⟦T251⟧](https://gatecoreai.com/docs/) | [  ⟦T800⟧](https://pypi.org/project/gatecore-langchain/) |
| [⟦T252⟧](https://github.com/pandex-io/langchain-pandex) | [  ⟦T801⟧](https://pypi.org/project/langchain-pandex/) |
| [⟦T253⟧](https://github.com/getfloo/floo-cli/tree/main/python/langchain-floo#deploy-a-weekly-sales-dashboard) | [  ⟦T802⟧](https://pypi.org/project/langchain-floo/) |
| [⟦T254⟧](https://pypi.org/project/langchain-finzdata/) | [  ⟦T803⟧](https://pypi.org/project/langchain-finzdata/) |
| [⟦T255⟧](https://github.com/SitaChopra/langchain-chordian-search-api/blob/main/docs/langchain.md) | [  ⟦T804⟧](https://pypi.org/project/langchain-chordian-search-api/) |
| [⟦T256⟧](https://github.com/yogev-nimble/langchain-webrouter#readme) | [  ⟦T805⟧](https://pypi.org/project/langchain-webrouter/) |
| [⟦T257⟧](https://github.com/deploy-report/integrations/tree/main/python/langchain-deploy) | [  ⟦T806⟧](https://pypi.org/project/langchain-deploy/) |
| [⟦T258⟧](https://github.com/huntapi/langchain-huntapi#readme) | [  ⟦T807⟧](https://pypi.org/project/langchain-huntapi/) |
| [⟦T259⟧](https://github.com/lv-analytics/liquidvision-mcp/tree/main/integrations/langchain) | [  ⟦T808⟧](https://pypi.org/project/langchain-liquidvision/) |
| [⟦T260⟧](https://github.com/crustapi/langchain-crustapi) | [  ⟦T809⟧](https://pypi.org/project/langchain-crustapi/) |
| [⟦T261⟧](https://docs.talordata.com/serp-api/integration/sdk-integration/how-to-set-up-talordata-with-langchain) | [  ⟦T810⟧](https://pypi.org/project/langchain-talordata/) |
| [⟦T262⟧](https://anakin.io/docs/documentation) | [  ⟦T811⟧](https://pypi.org/project/langchain-anakin/) |
| [⟦T263⟧](https://onlinecompiler.io/docs/langchain) | [  ⟦T812⟧](https://pypi.org/project/langchain-onlinecompiler/) |
| [⟦T264⟧](https://github.com/pastdotdev/langchain-pastdotdev#use-pastdev-as-agent-tools) | [  ⟦T813⟧](https://pypi.org/project/langchain-pastdotdev/) |
| [⟦T265⟧](https://github.com/dong7812/dompruner-py) | [  ⟦T814⟧](https://pypi.org/project/dompruner/) |
| [⟦T266⟧](https://github.com/sarj-ai/agent-tools/blob/main/docs/langchain.md) | [  ⟦T815⟧](https://pypi.org/project/sarj-agent-tools/) |
| [⟦T267⟧](https://github.com/veilleio/langchain-veille#readme) | [  ⟦T816⟧](https://pypi.org/project/langchain-veille/) |
| [⟦T268⟧](https://github.com/gazoy/langchain-foliant#readme) | [  ⟦T817⟧](https://pypi.org/project/langchain-foliant/) |
| [⟦T269⟧](https://github.com/Veroq-ai/polaris-sdks/tree/main/python/langchain_polaris) | [  ⟦T818⟧](https://pypi.org/project/langchain-polaris/) |
| [⟦T270⟧](/oss/python/integrations/tools/tableau) | [  ⟦T819⟧](https://pypi.org/project/langchain-tableau/) |
| [⟦T271⟧](https://github.com/usehumanless/integrations/tree/main/python-agent-frameworks/packages/langchain-humanless) | [  ⟦T820⟧](https://pypi.org/project/langchain-humanless/) |
| [⟦T272⟧](https://x402check.dev) | [  ⟦T821⟧](https://pypi.org/project/x402check-langchain/) |
| [⟦T273⟧](https://github.com/fokals/langchain-fokals#readme) | [  ⟦T822⟧](https://pypi.org/project/langchain-fokals/) || [⟦T274⟧](https://github.com/thyn-ai/algenta-integrations/tree/main/python/langchain-algenta#readme) | [  ⟦T823⟧](https://pypi.org/project/langchain-algenta/) |
| [⟦T275⟧](https://docs.1claw.xyz/docs/integrations/langchain) | [  ⟦T824⟧](https://pypi.org/project/langchain-1claw/) |
| [⟦T276⟧](https://pypi.org/project/langchain-arche/) | [  ⟦T825⟧](https://pypi.org/project/langchain-arche/) |
| [⟦T277⟧](https://github.com/oddsrelay/langchain-oddsrelay) | [  ⟦T826⟧](https://pypi.org/project/langchain-oddsrelay/) |
| [⟦T278⟧](https://github.com/Conrad-sudo/langchain-erc20) | [  ⟦T827⟧](https://pypi.org/project/langchain-erc20/) |
| [⟦T279⟧](https://urlpipe.dev/integrations/langchain) | [  ⟦T828⟧](https://pypi.org/project/langchain-urlpipe/) |
| [⟦T280⟧](https://aidress.ai) | [  ⟦T829⟧](https://pypi.org/project/langchain-aidress/) |
| [⟦T281⟧](https://pypi.org/project/langchain-alex/) | [  ⟦T830⟧](https://pypi.org/project/langchain-alex/) |
| [⟦T282⟧](https://github.com/MehdiZare/langchain-fmp-data) | [  ⟦T831⟧](https://pypi.org/project/langchain-fmp-data/) |
| [⟦T283⟧](https://blueping.dev/integrations/langchain) | [  ⟦T832⟧](https://pypi.org/project/langchain-blueping/) |
| [⟦T284⟧](https://github.com/axveritasprotocol/axveritas/blob/main/python/README.md) | [  ⟦T833⟧](https://pypi.org/project/axveritas/) |
| [⟦T285⟧](https://github.com/mavdol/langchain-capsule) | [  ⟦T834⟧](https://pypi.org/project/langchain-capsule/) |
| [⟦T286⟧](https://github.com/lfg-gm/langchain-lfg#readme) | [  ⟦T835⟧](https://pypi.org/project/langchain-lfg/) |
| [⟦T287⟧](https://acg.devlab.group/docs/integrations/langchain) | [  ⟦T836⟧](https://pypi.org/project/langchain-agent-commerce/) |
| [⟦T288⟧](https://github.com/econdash/econdash-python/blob/main/packages/langchain-econdash/README.md) | [  ⟦T837⟧](https://pypi.org/project/langchain-econdash/) |
| [⟦T289⟧](https://github.com/Thordata/langchain-thordata) | [  ⟦T838⟧](https://pypi.org/project/langchain-thordata/) |
| [⟦T290⟧](https://axiora.dev/docs) | [  ⟦T839⟧](https://pypi.org/project/langchain-axiora/) |
| [⟦T291⟧](https://halfdesk.io/docs/integrations/langchain) | [  ⟦T840⟧](https://pypi.org/project/langchain-halfdesk/) |
| [⟦T292⟧](https://www.agentrails.io/docs) | [  ⟦T841⟧](https://pypi.org/project/langchain-x402/) |
| [⟦T293⟧](https://github.com/FeedMCP/langchain-feedmcp#readme) | [  ⟦T842⟧](https://pypi.org/project/langchain-feedmcp/) |
| [⟦T294⟧](https://api.relayshield.net/developers) | [  ⟦T843⟧](https://pypi.org/project/langchain-relayshield/) |
| [⟦T295⟧](https://github.com/srezai-team/srezai-integrations/tree/main/packages/langchain-srezai) | [  ⟦T844⟧](https://pypi.org/project/langchain-srezai/) |
| [⟦T296⟧](https://github.com/verdixapi/langchain-verdix#readme) | [  ⟦T845⟧](https://pypi.org/project/langchain-verdix/) |
| [⟦T297⟧](https://github.com/rascal-3/chainanalyzer-mcp/tree/main/packages/langchain-chainanalyzer) | [  ⟦T846⟧](https://pypi.org/project/langchain-chainanalyzer/) |
| [⟦T298⟧](https://github.com/data-x-api/langchain-dataxapi#readme) | [  ⟦T847⟧](https://pypi.org/project/langchain-dataxapi/) |
| [⟦T299⟧](https://pypi.org/project/langchain-swarmmemo/) | [  ⟦T848⟧](https://pypi.org/project/langchain-swarmmemo/) |
| [⟦T300⟧](https://github.com/vectara/langchain-vectara) | [  ⟦T849⟧](https://pypi.org/project/langchain-vectara/) |
| [⟦T301⟧](https://github.com/fxmacrodata/langchain-fxmacrodata?utm_source=langchain\&utm_medium=integration\&utm_campaign=langchain-fxmacrodata\&utm_content=directory-listing#readme) | [  ⟦T850⟧](https://pypi.org/project/langchain-fxmacrodata/) |
| [⟦T302⟧](https://github.com/edtool79-collab/hirepulse-open-source#langchain-and-crewai-gateway-tools-030) | [  ⟦T851⟧](https://pypi.org/project/hirepulse-tools/) |
| [⟦T303⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md#alfrescotoolkit) | [  ⟦T852⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T304⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md#documentumtoolkit) | [  ⟦T853⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T305⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md#filenetp8toolkit) | [  ⟦T854⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T306⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md#onbasetoolkit) | [  ⟦T855⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T307⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md) | [  ⟦T856⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T308⟧](https://github.com/maxaeo/langchain-maxaeo#readme) | [  ⟦T857⟧](https://pypi.org/project/langchain-maxaeo/) |
| [⟦T309⟧](https://github.com/tokportal/langchain-tokportal) | [  ⟦T858⟧](https://pypi.org/project/langchain-tokportal/) |
| [⟦T310⟧](https://github.com/beast-gif/langchain-pattern) | [  ⟦T859⟧](https://pypi.org/project/langchain-pattern/) |
| [⟦T311⟧](https://www.ictinnovations.com/) | [  ⟦T860⟧](https://pypi.org/project/langchain-ictfax/) |
| [⟦T312⟧](https://sealkeeper.run/docs/langchain) | [  ⟦T861⟧](https://pypi.org/project/langchain-sealkeeper/) |
| [⟦T313⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T862⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T314⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T863⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T315⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T864⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T316⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T865⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T317⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T866⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T318⟧](https://docs.scraperapi.com/) | [  ⟦T867⟧](https://pypi.org/project/langchain-scraperapi/) |
| [⟦T319⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T868⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T320⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T869⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T321⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T870⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T322⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T871⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T323⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T872⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T324⟧](https://github.com/authzed/langchain-spicedb) | [  ⟦T873⟧](https://pypi.org/project/langchain-spicedb/) |
| [⟦T325⟧](https://github.com/SpaceFrontiers/machinelibrary-integrations/tree/main/python/langchain-machinelibrary) | [  ⟦T874⟧](https://pypi.org/project/langchain-machinelibrary/) |
| [⟦T326⟧](https://docs.agentql.com/home) | [  ⟦T875⟧](https://pypi.org/project/langchain-agentql/) |
| [⟦T327⟧](https://lyrenth.com/docs/integrations) | [  ⟦T876⟧](https://pypi.org/project/langchain-lyrenth/) || [⟦T328⟧](https://reserp.ai/docs) | [  ⟦T877⟧](https://pypi.org/project/langchain-reserp/) |
| [⟦T329⟧](https://modexia.software/docs) | [  ⟦T878⟧](https://pypi.org/project/langchain-modexia/) |
| [⟦T330⟧](https://github.com/arcnm/langchain-arcnm#readme) | [  ⟦T879⟧](https://pypi.org/project/langchain-arcnm/) |
| [⟦T331⟧](https://mnki.com/docs/integrations#frameworks) | [  ⟦T880⟧](https://pypi.org/project/langchain-mnki/) |
| [⟦T332⟧](https://www.easytranscriber.com/docs/langchain) | [  ⟦T881⟧](https://pypi.org/project/langchain-easytranscriber/) |
| [⟦T333⟧](https://github.com/pipeworx-io/langchain-pipeworx#readme) | [  ⟦T882⟧](https://pypi.org/project/langchain-pipeworx/) |
| [⟦T334⟧](https://github.com/smart-sites/langchain-grades#readme) | [  ⟦T883⟧](https://pypi.org/project/langchain-grades/) |
| [⟦T335⟧](https://github.com/valthera/langchain-valthera) | [  ⟦T884⟧](https://pypi.org/project/langchain-valthera/) |
| [⟦T336⟧](https://github.com/itulo/eu-nordic-open-data-mcp/tree/main/packages/langchain-eu-nordic-open-data) | [  ⟦T885⟧](https://pypi.org/project/langchain-eu-nordic-open-data/) |
| [⟦T337⟧](https://github.com/clawfetch/integrations#readme) | [  ⟦T886⟧](https://pypi.org/project/langchain-clawfetch/) |
| [⟦T338⟧](https://github.com/lachy3433/langchain-contextfetch#readme) | [  ⟦T887⟧](https://pypi.org/project/langchain-contextfetch/) |
| [⟦T339⟧](https://textual.tonic.ai) | [  ⟦T888⟧](https://pypi.org/project/langchain-textual/) |
| [⟦T340⟧](https://github.com/jmendozapuche/langchain-latam-synth) | [  ⟦T889⟧](https://pypi.org/project/langchain-latam-synth/) |
| [⟦T341⟧](https://github.com/tubeagentkit/langchain-getyoutubetranscript#readme) | [  ⟦T890⟧](https://pypi.org/project/langchain-getyoutubetranscript/) |
| [⟦T342⟧](https://tickerlayer.com/docs/agent-frameworks#langchain) | [  ⟦T891⟧](https://pypi.org/project/langchain-tickerlayer/) |
| [⟦T343⟧](https://github.com/stophydotdev/stophy/tree/main/sdk/packages/langchain) | [  ⟦T892⟧](https://pypi.org/project/langchain-stophy/) |
| [⟦T344⟧](https://github.com/video-gen/langchain-videogen#readme) | [  ⟦T893⟧](https://pypi.org/project/langchain-videogen/) |
| [⟦T345⟧](https://yutori.com) | [  ⟦T894⟧](https://pypi.org/project/langchain-yutori/) |
| [⟦T346⟧](https://github.com/pgalyen1987/NodeProxy/tree/main/integrations) | [  ⟦T895⟧](https://pypi.org/project/nodeproxy-tools/) |
| [⟦T347⟧](https://github.com/Amitgb14/langchain_jenkins) | [  ⟦T896⟧](https://pypi.org/project/langchain-jenkins/) |
| [⟦T348⟧](https://serpapi.github.io/serpapi-search-tools-python/docs/sdk-examples/langchain.html) | [  ⟦T897⟧](https://pypi.org/project/serpapi-search-tools/) |
| [⟦T349⟧](https://www.xpoz.ai/docs) | [  ⟦T898⟧](https://pypi.org/project/langchain-xpoz/) |
| [⟦T350⟧](https://webextract.dev/docs/langchain) | [  ⟦T899⟧](https://pypi.org/project/langchain-webextract/) |
| [⟦T351⟧](https://github.com/zmh1995789/langchain-agentmarts) | [  ⟦T900⟧](https://pypi.org/project/langchain-agentmarts/) |
| [⟦T352⟧](https://github.com/altahq/langchain-alta#readme) | [  ⟦T901⟧](https://pypi.org/project/langchain-alta/) |
| [⟦T353⟧](https://github.com/Callin-io/callin-agents/blob/main/python-langchain/README.md) | [  ⟦T902⟧](https://pypi.org/project/langchain-callin/) |
| [⟦T354⟧](https://docs.scrapeless.com/en/integrations/langchain/) | [  ⟦T903⟧](https://pypi.org/project/langchain-scrapeless/) |
| [⟦T355⟧](https://docs.scrapeless.com/en/integrations/langchain/) | [  ⟦T904⟧](https://pypi.org/project/langchain-scrapeless/) |
| [⟦T356⟧](https://docs.scrapeless.com/en/integrations/langchain/) | [  ⟦T905⟧](https://pypi.org/project/langchain-scrapeless/) |
| [⟦T357⟧](https://docs.scrapeless.com/en/integrations/langchain/) | [  ⟦T906⟧](https://pypi.org/project/langchain-scrapeless/) |
| [⟦T358⟧](https://api.kaer.ai/docs/langchain) | [  ⟦T907⟧](https://pypi.org/project/langchain-kaer/) |
| [⟦T359⟧](https://pypi.org/project/langchain-surgemesh/) | [  ⟦T908⟧](https://pypi.org/project/langchain-surgemesh/) |
| [⟦T360⟧](https://github.com/founden-bot/peoplesearch-python/tree/main/integrations/langchain-peoplesearch) | [  ⟦T909⟧](https://pypi.org/project/langchain-peoplesearch/) |
| [⟦T361⟧](https://github.com/beepboop2025/langchain-financial-evidence#readme) | [  ⟦T910⟧](https://pypi.org/project/langchain-financial-evidence/) |
| [⟦T362⟧](https://docs.opengradient.ai/) | [  ⟦T911⟧](https://pypi.org/project/langchain-opengradient/) |
| [⟦T363⟧](https://www.agentfetch.dev) | [  ⟦T912⟧](https://pypi.org/project/langchain-agentfetch/) |
| [⟦T364⟧](https://pypi.org/project/langchain-groundtruth/) | [  ⟦T913⟧](https://pypi.org/project/langchain-groundtruth/) |
| [⟦T365⟧](https://mesharc.dev/docs/langchain) | [  ⟦T914⟧](https://pypi.org/project/langchain-mesharc/) |
| [⟦T366⟧](https://mesharc.dev/docs/langchain) | [  ⟦T915⟧](https://pypi.org/project/langchain-mesharc/) |
| [⟦T367⟧](https://alphai.io/developers#langchain) | [  ⟦T916⟧](https://pypi.org/project/langchain-alphai/) |
| [⟦T368⟧](https://alphai.io/developers#langchain) | [  ⟦T917⟧](https://pypi.org/project/langchain-alphai/) |
| [⟦T369⟧](https://alphai.io/developers#langchain) | [  ⟦T918⟧](https://pypi.org/project/langchain-alphai/) |
| [⟦T370⟧](https://alphai.io/developers#langchain) | [  ⟦T919⟧](https://pypi.org/project/langchain-alphai/) |
| [⟦T371⟧](https://github.com/b-gutman/nohumans-python#readme) | [  ⟦T920⟧](https://pypi.org/project/nohumans/) |
| [⟦T372⟧](https://github.com/dautonb/langchain-rdx#readme) | [  ⟦T921⟧](https://pypi.org/project/langchain-rdx/) |
| [⟦T373⟧](https://www.86hc.com/en/insights/hong-kong-company-search-mcp-api-claude-cursor-integration-guide#sec-mcp-langchain) | [  ⟦T922⟧](https://pypi.org/project/langchain-86hc/) |
| [⟦T374⟧](https://ampost.io/docs/tools/langchain) | [  ⟦T923⟧](https://pypi.org/project/langchain-ampost/) |
| [⟦T375⟧](https://github.com/getanyapi-com/integrations/tree/main/langchain-anyapi) | [  ⟦T924⟧](https://pypi.org/project/langchain-anyapi/) |
| [⟦T376⟧](https://github.com/waynehamadi/langchain-datacircle) | [  ⟦T925⟧](https://pypi.org/project/langchain-datacircle/) |
| [⟦T377⟧](https://github.com/plivo-dev/langchain-plivo-tools) | [  ⟦T926⟧](https://pypi.org/project/langchain-plivo-tools/) |
| [⟦T378⟧](https://www.search1api.com/docs/integrations/langchain) | [  ⟦T927⟧](https://pypi.org/project/search1api-langchain/) |
| [⟦T379⟧](https://github.com/tribunl/langchain-tribunl) | [  ⟦T928⟧](https://pypi.org/project/langchain-tribunl/) |
| [⟦T380⟧](https://github.com/User0856/snaprender-integrations/tree/main/langchain) | [  ⟦T929⟧](https://pypi.org/project/langchain-snaprender/) |
| [⟦T381⟧](https://github.com/twittrapi/langchain-twittrapi#readme) | [  ⟦T930⟧](https://pypi.org/project/langchain-twittrapi/) || [⟦T382⟧](https://paysafe-agent.com) | [  ⟦T931⟧](https://pypi.org/project/langchain-paysafe/) |
| [⟦T383⟧](https://channel3.ai/docs/langchain) | [  ⟦T932⟧](https://pypi.org/project/langchain-channel3/) |
| [⟦T384⟧](https://crawleo.dev/integrations/langchain) | [  ⟦T933⟧](https://pypi.org/project/langchain-crawleo/) |
| [⟦T385⟧](https://crawleo.dev/integrations/langchain) | [  ⟦T934⟧](https://pypi.org/project/langchain-crawleo/) |
| [⟦T386⟧](https://www.trezalabs.com/integrations/langchain) | [  ⟦T935⟧](https://pypi.org/project/langchain-treza/) |
| [⟦T387⟧](https://gandr.ai/docs) | [  ⟦T936⟧](https://pypi.org/project/gandr-langchain/) |
| [⟦T388⟧](https://github.com/ihouse-corp/langchain-askjapan#readme) | [  ⟦T937⟧](https://pypi.org/project/langchain-askjapan/) |
| [⟦T389⟧](https://github.com/e7217/langchain-naver-community) | [  ⟦T938⟧](https://pypi.org/project/langchain-naver-community/) |
| [⟦T390⟧](https://github.com/tilotech/tilores-langchain) | [  ⟦T939⟧](https://pypi.org/project/tilores-langchain/) |
| [⟦T391⟧](https://proxyclaw.ai/docs) | [  ⟦T940⟧](https://pypi.org/project/langchain-proxyclaw/) |
| [⟦T392⟧](https://docs.lakesail.com/sail/latest/guide/integrations/langchain.html) | [  ⟦T941⟧](https://pypi.org/project/langchain-sail/) |
| [⟦T393⟧](https://pypi.org/project/langchain-ignav/) | [  ⟦T942⟧](https://pypi.org/project/langchain-ignav/) |
| [⟦T394⟧](https://github.com/stardog-union/stardog-langchain) | [  ⟦T943⟧](https://pypi.org/project/langchain-stardog/) |
| [⟦T395⟧](https://github.com/chartquery/langchain-chartquery#readme) | [  ⟦T944⟧](https://pypi.org/project/langchain-chartquery/) |
| [⟦T396⟧](https://github.com/WonderInventions/roam-plugins/tree/main/langchain#readme) | [  ⟦T945⟧](https://pypi.org/project/langchain-roamhq/) |
| [⟦T397⟧](https://pypi.org/project/langchain-rustchain-tools/) | [  ⟦T946⟧](https://pypi.org/project/langchain-rustchain-tools/) |
| [⟦T398⟧](https://lumify.ai/docs/ai) | [  ⟦T947⟧](https://pypi.org/project/langchain-lumify/) |
| [⟦T399⟧](https://docs.webz.io/docs/webz/news-search-api-mcp) | [  ⟦T948⟧](https://pypi.org/project/langchain-webz/) |
| [⟦T400⟧](https://github.com/fastaf-co/fastaf-integrations/tree/main/langchain-fastaf) | [  ⟦T949⟧](https://pypi.org/project/langchain-fastaf/) |
| [⟦T401⟧](https://github.com/asindotdev/langchain-asin#readme) | [  ⟦T950⟧](https://pypi.org/project/langchain-asin/) |
| [⟦T402⟧](https://docs.igpt.ai/docs/sdks/langchain#igpt-ask) | [  ⟦T951⟧](https://pypi.org/project/langchain-igpt/) |
| [⟦T403⟧](https://docs.igpt.ai/docs/sdks/langchain#igpt-search) | [  ⟦T952⟧](https://pypi.org/project/langchain-igpt/) |
| [⟦T404⟧](https://kavel.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T953⟧](https://pypi.org/project/langchain-kavel/) |
| [⟦T405⟧](https://tokenusage.dev/langchain) | [  ⟦T954⟧](https://pypi.org/project/langchain-tokenusage-dev/) |
| [⟦T406⟧](https://docs.sidclaw.com/docs/integrations/langchain) | [  ⟦T955⟧](https://pypi.org/project/langchain-sidclaw/) |
| [⟦T407⟧](https://docs.seltz.ai/integrations/langchain?utm_source=langchain\&utm_medium=integration\&utm_campaign=marketplace) | [  ⟦T956⟧](https://pypi.org/project/langchain-seltz/) |
| [⟦T408⟧](https://socialscrape.dev/docs/langchain) | [  ⟦T957⟧](https://pypi.org/project/langchain-socialscrape/) |
| [⟦T409⟧](https://github.com/cyberwareX/langchain-cyberwarex#readme) | [  ⟦T958⟧](https://pypi.org/project/langchain-cyberwarex/) |
| [⟦T410⟧](https://github.com/voicehue/langchain-voicehue#readme) | [  ⟦T959⟧](https://pypi.org/project/langchain-voicehue/) |
| [⟦T411⟧](https://github.com/jjingofarouk/opicalc-api-examples/tree/main/langchain-llamaindex/packages/langchain-opicalc) | [  ⟦T960⟧](https://pypi.org/project/langchain-opicalc/) |
| [⟦T412⟧](https://github.com/Bosco-Labs/bosco-labs-data/tree/main/langchain-bosco) ​​| [  ⟦T961⟧](https://pypi.org/project/langchain-bosco/) |
| [⟦T413⟧](https://github.com/Conrad-sudo/langchain-erc8004) | [  ⟦T962⟧](https://pypi.org/project/langchain-erc8004/) |
| [⟦T414⟧](https://pdfcog.com/docs/python/) | [  ⟦T963⟧](https://pypi.org/project/pdfcog/) |
| [⟦T415⟧](https://imgtocad.com/docs/langchain) | [  ⟦T964⟧](https://pypi.org/project/langchain-imgtocad/) |
| [⟦T416⟧](https://github.com/datumline/datumline-agent-guard#langchain) | [  ⟦T965⟧](https://pypi.org/project/datumline-agent-guard/) |
| [⟦T417⟧](https://github.com/capturekitdev/langchain-capturekit#readme) | [  ⟦T966⟧](https://pypi.org/project/langchain-capturekit/) |
| [⟦T418⟧](https://instanode.dev/docs) | [  ⟦T967⟧](https://pypi.org/project/langchain-instanode/) |
| [⟦T419⟧](https://kerq.dev/docs) | [  ⟦T968⟧](https://pypi.org/project/langchain-kerq/) |
| [⟦T420⟧](https://preclick.ai/) | [  ⟦T969⟧](https://pypi.org/project/langchain-urlcheck/) |
| [⟦T421⟧](https://github.com/CHANGCHINFU/langchain-truthbear) | [  ⟦T970⟧](https://pypi.org/project/langchain-truthbear/) |
| [⟦T422⟧](https://github.com/CHANGCHINFU/langchain-truthbear) | [  ⟦T971⟧](https://pypi.org/project/langchain-truthbear/) |
| [⟦T423⟧](https://github.com/CHANGCHINFU/langchain-truthbear) | [  ⟦T972⟧](https://pypi.org/project/langchain-truthbear/) |
| [⟦T424⟧](https://docs.ipay.sh) | [  ⟦T973⟧](https://pypi.org/project/langchain-pr402/) |
| [⟦T425⟧](https://github.com/CHANGCHINFU/langchain-truthbear) | [  ⟦T974⟧](https://pypi.org/project/langchain-truthbear/) |
| [⟦T426⟧](https://movoa.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T975⟧](https://pypi.org/project/langchain-movoa/) |
| [⟦T427⟧](https://github.com/meetdewey/langchain-dewey) | [  ⟦T976⟧](https://pypi.org/project/langchain-dewey/) |
| [⟦T428⟧](https://github.com/reachdog/langchain-reachdog/tree/main/libs/reachdog) | [  ⟦T977⟧](https://pypi.org/project/langchain-reachdog/) |
| [⟦T429⟧](https://platform.iflow.cn/) | [  ⟦T978⟧](https://pypi.org/project/iflow-search-langchain/) |
| [⟦T430⟧](https://sofya.co/docs/langchain) | [  ⟦T979⟧](https://pypi.org/project/langchain-sofya/) |
| [⟦T431⟧](https://veida.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T980⟧](https://pypi.org/project/langchain-veida/) |
| [⟦T432⟧](https://aigifmaker.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T981⟧](https://pypi.org/project/langchain-aigifmaker/) |
| [⟦T433⟧](https://github.com/yumaheymans/langchain-carejobs#readme) | [  ⟦T982⟧](https://pypi.org/project/langchain-carejobs/) |
| [⟦T434⟧](https://github.com/automdev/langchain-autom#readme) | [  ⟦T983⟧](https://pypi.org/project/langchain-autom/) |
| [⟦T435⟧](https://github.com/etfiq/etfiq-connectors/tree/main/langchain-etfiq) | [  ⟦T984⟧](https://pypi.org/project/langchain-etfiq/) || [⟦T436⟧](https://popnow.ai/docs/langchain) | [  ⟦T985⟧](https://pypi.org/project/langchain-popnow/) |
| [⟦T437⟧](https://github.com/octogen-ai/octogen-dev/tree/main/integrations/langchain#readme) | [  ⟦T986⟧](https://pypi.org/project/langchain-storerouter/) |
| [⟦T438⟧](https://lanerouter.com/docs#langchain) | [  ⟦T987⟧](https://pypi.org/project/langchain-lanerouter/) |
| [⟦T439⟧](https://github.com/AgenticEmail/langchain-agenticemail) | [  ⟦T988⟧](https://pypi.org/project/langchain-agenticemail/) |
| [⟦T440⟧](https://hyperresearch.ai/docs/answers/langchain) | [  ⟦T989⟧](https://pypi.org/project/langchain-hyperresearch/) |
| [⟦T441⟧](https://reefapi.com/docs/langchain) | [  ⟦T990⟧](https://pypi.org/project/langchain-reefapi/) |
| [⟦T442⟧](https://w2a-protocol.org/) | [  ⟦T991⟧](https://pypi.org/project/langchain-w2a/) |
| [⟦T443⟧](https://github.com/piloterr/langchain-piloterr#readme) | [  ⟦T992⟧](https://pypi.org/project/langchain-piloterr/) |
| [⟦T444⟧](https://docs.agentmail.to/welcome) | [  ⟦T993⟧](https://pypi.org/project/langchain-agentmail/) |
| [⟦T445⟧](https://github.com/lucagiftzek/langchain-job-opportunities-api) | [  ⟦T994⟧](https://pypi.org/project/langchain-job-opportunities-api/) |
| [⟦T446⟧](https://github.com/fodda-ai/langchain-fodda#readme) | [  ⟦T995⟧](https://pypi.org/project/langchain-fodda/) |
| [⟦T447⟧](https://github.com/outcrawlai/langchain-outcrawl#readme) | [  ⟦T996⟧](https://pypi.org/project/langchain-outcrawl/) |
| [⟦T448⟧](https://bhived.ai/docs/integrations/langchain) | [  ⟦T997⟧](https://pypi.org/project/langchain-bhived/) |
| [⟦T449⟧](https://emaki.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T998⟧](https://pypi.org/project/langchain-emaki/) |
| [⟦T450⟧](https://pypi.org/project/langchain-hugging-bay/0.1.0/) | [  ⟦T999⟧](https://pypi.org/project/langchain-hugging-bay/) |
| [⟦T451⟧](https://github.com/Jona1245/agentdatahub-python#readme) | [  ⟦T1000⟧](https://pypi.org/project/agentdatahub/) |
| [⟦T452⟧](https://bowmark.ai/docs/langchain) | [  ⟦T1001⟧](https://pypi.org/project/langchain-bowmark/) |
| [⟦T453⟧](https://scrape.ly/docs/langchain) | [  ⟦T1002⟧](https://pypi.org/project/langchain-scrapely/) |
| [⟦T454⟧](https://coworkingview.com/en/mcp) | [  ⟦T1003⟧](https://pypi.org/project/langchain-coworkingview/) |
| [⟦T455⟧](https://pypi.org/project/ddg-langchain/) | [  ⟦T1004⟧](https://pypi.org/project/ddg-langchain/) |
| [⟦T456⟧](https://github.com/makash/feedmyagent-skill/tree/main/integrations/langchain) | [  ⟦T1005⟧](https://pypi.org/project/langchain-feedmyagent/) |
| [⟦T457⟧](https://pypi.org/project/langchain-gaip/) | [  ⟦T1006⟧](https://pypi.org/project/langchain-gaip/) |
| [⟦T458⟧](https://github.com/tanvoai/langchain-tanvo#readme) | [  ⟦T1007⟧](https://pypi.org/project/langchain-tanvo/) |
| [⟦T459⟧](https://docs.context.dev) | [  ⟦T1008⟧](https://pypi.org/project/langchain-context/) |
| [⟦T460⟧](https://www.ictcontact.com) | [  ⟦T1009⟧](https://pypi.org/project/langchain-ictcontact/) |
| [⟦T461⟧](https://docs.upload-post.com/guides/langchain) | [  ⟦T1010⟧](https://pypi.org/project/langchain-upload-post/) |
| [⟦T462⟧](https://github.com/Sandeep85Das/langchain-frame) | [  ⟦T1011⟧](https://pypi.org/project/langchain-frame/) |
| [⟦T463⟧](https://docs.agentphone.ai/welcome) | [  ⟦T1012⟧](https://pypi.org/project/langchain-agentphone/) |
| [⟦T464⟧](https://docs.gnews.io/langchain) | [  ⟦T1013⟧](https://pypi.org/project/langchain-gnews/) |
| [⟦T465⟧](https://docs.gnews.io/langchain) | [  ⟦T1014⟧](https://pypi.org/project/langchain-gnews/) |
| [⟦T466⟧](https://tablejourney.com/agents/#langchain) | [  ⟦T1015⟧](https://pypi.org/project/langchain-tablejourney/) |
| [⟦T467⟧](https://github.com/witanmarkets/langchain-witan#readme) | [  ⟦T1016⟧](https://pypi.org/project/langchain-witan/) |
| [⟦T468⟧](/oss/python/integrations/tools/privy) | [  ⟦T1017⟧](https://pypi.org/project/langchain-privy/) |
| [⟦T469⟧](https://ceki.me) | [  ⟦T1018⟧](https://pypi.org/project/langchain-ceki/) |
| [⟦T470⟧](https://bidda.com/developers) | [  ⟦T1019⟧](https://pypi.org/project/langchain-bidda/) |
| [⟦T471⟧](https://github.com/Layrcake-dev/langchain-layrcake#readme) | [  ⟦T1020⟧](https://pypi.org/project/langchain-layrcake/) |
| [⟦T472⟧](https://graciousquotes.com/developers/langchain/) | [  ⟦T1021⟧](https://pypi.org/project/langchain-graciousquotes/) |
| [⟦T473⟧](https://proxmint.com/docs/langchain) | [  ⟦T1022⟧](https://pypi.org/project/langchain-proxmint/) |
| [⟦T474⟧](https://pinkwallet.com/agentic/connect/langchain/) | [  ⟦T1023⟧](https://pypi.org/project/langchain-pink/) |
| [⟦T475⟧](https://synoppy.com/docs) | [  ⟦T1024⟧](https://pypi.org/project/langchain-synoppy/) |
| [⟦T476⟧](https://ai-identity.co/docs) | [  ⟦T1025⟧](https://pypi.org/project/langchain-ai-identity/) |
| [⟦T477⟧](https://www.clawmessenger.com/blog/langchain-imessage-integration) | [  ⟦T1026⟧](https://pypi.org/project/langchain-claw-messenger/) |
| [⟦T478⟧](https://github.com/aproxpay/langchain-aproxpay) | [  ⟦T1027⟧](https://pypi.org/project/langchain-aproxpay/) |
| [⟦T479⟧](https://docs.magichour.ai) | [  ⟦T1028⟧](https://pypi.org/project/langchain-magic-hour/) |
| [⟦T480⟧](https://useagentgate.com/docs) | [  ⟦T1029⟧](https://pypi.org/project/langchain-agentgate/) |
| [⟦T481⟧](https://github.com/Keirolabs-API/langchain-keiro) | [  ⟦T1030⟧](https://pypi.org/project/langchain-keiro/) |
| [⟦T482⟧](https://github.com/ilovevideoeditor/langchain-ilovevideoeditor) | [  ⟦T1031⟧](https://pypi.org/project/langchain-ilovevideoeditor/) |
| [⟦T483⟧](https://muapi.ai/docs/introduction) | [  ⟦T1032⟧](https://pypi.org/project/muapi-langchain/) |
| [⟦T484⟧](https://asyntai.com/documentation/integrations/langchain/) | [  ⟦T1033⟧](https://pypi.org/project/langchain-asyntai/) |
| [⟦T485⟧](https://docs.blindfold.dev) | [  ⟦T1034⟧](https://pypi.org/project/langchain-blindfold/) |
| [⟦T486⟧](https://docs.bodo.ai/) | [  ⟦T1035⟧](https://pypi.org/project/langchain-bodo/) |
| [⟦T487⟧](https://goodsender.com/docs) | [  ⟦T1036⟧](https://pypi.org/project/langchain-goodsender/) |
| [⟦T488⟧](https://github.com/auscahq/ausca/tree/main/python/langchain-ausca) | [  ⟦T1037⟧](https://pypi.org/project/langchain-ausca/) |
| [⟦T489⟧](https://quanticdata.io/docs/) | [  ⟦T1038⟧](https://pypi.org/project/langchain-quanticdata/) || [⟦T490⟧](https://simplepages.ai/mcp) | [  ⟦T1039⟧](https://pypi.org/project/langchain-simplepages/) |
| [⟦T491⟧](https://clearsigned.com/integrations#langchain) | [  ⟦T1040⟧](https://pypi.org/project/langchain-clearsigned/) |
| [⟦T492⟧](https://www.oriane.xyz/integrations/langchain) | [  ⟦T1041⟧](https://pypi.org/project/oriane/) |
| [⟦T493⟧](https://github.com/Toloka/tendem-mcp/tree/main/integrations/langchain-tendem#readme) | [  ⟦T1042⟧](https://pypi.org/project/langchain-tendem/) |
| [⟦T494⟧](https://unirateapi.com) | [  ⟦T1043⟧](https://pypi.org/project/langchain-unirate/) |
| [⟦T495⟧](https://sibfly.com) | [  ⟦T1044⟧](https://pypi.org/project/langchain-sibfly/) |
| [⟦T496⟧](https://github.com/drasi-project/langchain-drasi) | [  ⟦T1045⟧](https://pypi.org/project/langchain-drasi/) |
| [⟦T497⟧](https://github.com/fidacy/fidacy-open) | [  ⟦T1046⟧](https://pypi.org/project/langchain-fidacy/) |
| [⟦T498⟧](https://github.com/nozomio-labs/nia-langchain) | [  ⟦T1047⟧](https://pypi.org/project/langchain-nia/) |
| [⟦T499⟧](https://github.com/flipcoin-fun/flipcoin-langchain) | [  ⟦T1048⟧](https://pypi.org/project/langchain-flipcoin/) |
| [⟦T500⟧](https://docs.camb.ai/introduction) | [  ⟦T1049⟧](https://pypi.org/project/langchain-camb/) |
| [⟦T501⟧](https://github.com/JosejuX/rapidapi-metadata-extractor/tree/main/langchain-webmetadata-extractor) | [  ⟦T1050⟧](https://pypi.org/project/langchain-webmetadata-extractor/) |
| [⟦T502⟧](https://github.com/JosejuX/rapidapi-metadata-extractor/tree/main/langchain-webmetadata-extractor) | [  ⟦T1051⟧](https://pypi.org/project/langchain-webmetadata-extractor/) |
| [⟦T503⟧](https://github.com/JosejuX/rapidapi-metadata-extractor/tree/main/langchain-webmetadata-extractor) | [  ⟦T1052⟧](https://pypi.org/project/langchain-webmetadata-extractor/) |
| [⟦T504⟧](https://github.com/JosejuX/rapidapi-metadata-extractor/tree/main/langchain-webmetadata-extractor) | [  ⟦T1053⟧](https://pypi.org/project/langchain-webmetadata-extractor/) |
| [⟦T505⟧](https://ictpbx.com) | [  ⟦T1054⟧](https://pypi.org/project/langchain-ictpbx/) |
| [⟦T506⟧](https://www.usenativ.com/integrations/agent-frameworks/#langchain) | [  ⟦T1055⟧](https://pypi.org/project/langchain-nativ/) |
| [⟦T507⟧](https://www.searchapi.io/docs/google) | [  ⟦T1056⟧](https://pypi.org/project/langchain-searchapi/) |
| [⟦T508⟧](https://verifly.email/docs) | [  ⟦T1057⟧](https://pypi.org/project/langchain-verifly/) |
| [⟦T509⟧](https://docs.agentline.cloud/introduction) | [  ⟦T1058⟧](https://pypi.org/project/langchain-agentline/) |
| [⟦T510⟧](https://signatrust.net/docs/api) | [  ⟦T1059⟧](https://pypi.org/project/langchain-signatrust/) |
| [⟦T511⟧](https://www.football-charts.com/developers) | [  ⟦T1060⟧](https://pypi.org/project/langchain-footballcharts/) |
| [⟦T512⟧](https://www.ictlms.net) | [  ⟦T1061⟧](https://pypi.org/project/langchain-ictexam/) |
| [⟦T513⟧](https://github.com/synapsoft-DA/langchain-synapsoft) | [  ⟦T1062⟧](https://pypi.org/project/langchain-synapsoft/) |
| [⟦T514⟧](/oss/python/integrations/tools/unstructured_transform) | [  ⟦T1063⟧](https://pypi.org/project/langchain-unstructured-transform/) |
| [⟦T515⟧](https://docs.delegare.dev/introduction) | [  ⟦T1064⟧](https://pypi.org/project/langchain-delegare/) |
| [⟦T516⟧](https://github.com/screwtapeai/pay-safely) | [  ⟦T1065⟧](https://pypi.org/project/screwtape-pay-safely/) |
| [⟦T517⟧](https://toolstem.com) | [  ⟦T1066⟧](https://pypi.org/project/langchain-toolstem/) |
| [⟦T518⟧](https://agentsvc.io/docs/langchain) | [  ⟦T1067⟧](https://pypi.org/project/agentsvc/) |
| [⟦T519⟧](https://thewavly.com/docs/guides/langchain) | [  ⟦T1068⟧](https://pypi.org/project/thewavly/) |
| [⟦T520⟧](https://pypi.org/project/searchfragments/) | [  ⟦T1069⟧](https://pypi.org/project/searchfragments/) |
| [⟦T521⟧](https://github.com/Tronergy/tronergy-packages/tree/main/packages/langchain-tronergy#readme) | [  ⟦T1070⟧](https://pypi.org/project/langchain-tronergy/) |
| [⟦T522⟧](https://nkamrudeen.github.io/langchain-graphql/) | [  ⟦T1071⟧](https://pypi.org/project/langchain-graphql/) |
| [⟦T523⟧](https://github.com/lawpanels/langchain-lawpanels#readme) | [  ⟦T1072⟧](https://pypi.org/project/langchain-lawpanels/) |
| [⟦T524⟧](https://github.com/Minns-ai/langgraph-minnsdb#readme) | [  ⟦T1073⟧](https://pypi.org/project/langgraph-minnsdb/) |
| [⟦T525⟧](https://github.com/farlookhq/langchain-farlook#readme) | [  ⟦T1074⟧](https://pypi.org/project/langchain-farlook/) |
| [⟦T526⟧](https://github.com/farlookhq/langchain-farlook#readme) | [  ⟦T1075⟧](https://pypi.org/project/langchain-farlook/) |
| [⟦T527⟧](https://tempguru.co/ai-agents) | [  ⟦T1076⟧](https://pypi.org/project/tempguru/) |
| [⟦T528⟧](https://github.com/serpwiz/langchain-serpwiz#readme) | [  ⟦T1077⟧](https://pypi.org/project/langchain-serpwiz/) |
| [⟦T529⟧](https://makevtuber.com/docs/langchain) | [  ⟦T1078⟧](https://pypi.org/project/langchain-makevtuber/) |
| [⟦T530⟧](https://github.com/Wei-LienWU/langchain-company-financials#readme) | [  ⟦T1079⟧](https://pypi.org/project/langchain-company-financials/) |
| [⟦T531⟧](https://hlido.eu/docs/) | [  ⟦T1080⟧](https://pypi.org/project/hlido-trust/) |
| [⟦T532⟧](https://fileverity.com/en/docs/langchain) | [  ⟦T1081⟧](https://pypi.org/project/langchain-fileverity/) |
| [⟦T533⟧](https://github.com/askpull/langchain-askpull) | [  ⟦T1082⟧](https://pypi.org/project/langchain-askpull/) |
| [⟦T534⟧](https://receiptedit.com/developers) | [  ⟦T1083⟧](https://pypi.org/project/langchain-receiptedit/) |
| [⟦T535⟧](https://github.com/zuvosign/langchain-zuvosign#readme) | [  ⟦T1084⟧](https://pypi.org/project/langchain-zuvosign/) |
| [⟦T536⟧](https://sagacut.com/docs/langchain) | [  ⟦T1085⟧](https://pypi.org/project/langchain-script-pacing-lint/) |
| [⟦T537⟧](https://looksmaxscale.com/docs/langchain) | [  ⟦T1086⟧](https://pypi.org/project/langchain-portrait-photo-lint/) |
| [⟦T538⟧](https://github.com/CompatifyIO/langchain-compatify) | [  ⟦T1087⟧](https://pypi.org/project/langchain-compatify/) |
| [⟦T539⟧](https://docs.maqpna.com/sdk/framework-adapters/#langchain) | [  ⟦T1088⟧](https://pypi.org/project/kosa8-maqpna/) |
| [⟦T540⟧](https://wrapmyweb.com/docs/langchain) | [  ⟦T1089⟧](https://pypi.org/project/langchain-wrapmyweb/) |
| [⟦T541⟧](https://github.com/scoutwyze-max/scoutwyze-compute/blob/main/examples/README.md) | [  ⟦T1090⟧](https://pypi.org/project/scoutwyze-compute/) |
| [⟦T542⟧](https://skiptherest.com/api) | [  ⟦T1091⟧](https://pypi.org/project/langchain-skip-the-rest/) |
| [⟦T543⟧](https://github.com/Vovala14/CAEL/tree/codex/agent-provenance/examples/agent_provenance) | [  ⟦T1092⟧](https://pypi.org/project/cael-provenance-bridge/) || [⟦T544⟧](https://github.com/ultimojt-dotcom/morrowkin-python/blob/main/adapters/langchain-morrowkin/README.md) | [  ⟦T1093⟧](https://pypi.org/project/langchain-morrowkin/) |
| [⟦T545⟧](https://pypi.org/project/fidalon-sim/0.2.0/) | [  ⟦T1094⟧](https://pypi.org/project/fidalon-sim/) |
| [⟦T546⟧](https://docs.hashlock.markets/) | [  ⟦T1095⟧](https://pypi.org/project/langchain-hashlock/) |
| [⟦T547⟧](https://github.com/Mart-API/langchain-mart#readme) | [  ⟦T1096⟧](https://pypi.org/project/langchain-mart/) |
| [⟦T548⟧](https://agentlair.dev/docs) |不适用 |
| [⟦T549⟧](https://github.com/automatio-co/langchain-automatio#readme) |不适用 |
| [⟦T550⟧](https://browserless.io) |不适用 |
| [⟦T551⟧](https://huangtingflux.com/integrations/langchain) |不适用 |
| [⟦T552⟧](https://github.com/KaiCalls/kaicalls-python/tree/main/langchain-kaicalls#readme) |不适用 |
| [⟦T553⟧](/oss/python/integrations/tools/stagehand) |不适用 |
| [⟦T554⟧](https://github.com/trustscoreagent/trustscoreagent/tree/main/integrations/langchain-trustscoreagent#readme) |不适用 |

> [!注意]
>
> 如果您想贡献集成，请参阅[Contributing integrations](/oss/python/contributing#add-a-new-integration)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/tools/index.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。