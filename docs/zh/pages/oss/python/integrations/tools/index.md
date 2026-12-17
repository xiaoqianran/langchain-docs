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
| [Diffbot](https://github.com/diffbot/langchain-diffbot#diffbotwebsearchtool) |免费套餐（10 万次搜索/月）| URL、片段、标题、日期、知识图（组织、新闻、人物、地点、交易）|
| [Exa Search](/oss/python/integrations/tools/exa_search) |每月 1000 次免费搜索 |网址、作者、标题、发布日期 |
| [Firecrawl Search](https://docs.firecrawl.dev/integrations/langchain) |每月 1,000 个免费积分 | URL、标题、描述、日期、新闻、图像 |
| [Google Search](/oss/python/integrations/tools/google_search) |付费| URL、片段、标题 |
| [iFlow Search](https://platform.iflow.cn/) |付费| URL、标题、摘要、日期 |
| [Keenable](https://docs.keenable.ai/integrations/langchain) |提供免费无钥匙套餐 |标题、URL、摘要（页面文本）、发布日期、索引日期；用于获取的页面降价|
| [Linkup Search](https://github.com/LinkupPlatform/langchain-linkup) |每月 2000 次免费搜索 |网址、内容、来源 |
| [Octen](https://docs.octen.ai) |付费|标题、URL、突出显示、作者、发布时间 |
| [Mixpeek](https://docs.mixpeek.com/agent-integrations/langchain) |免费套餐可用 |多模态搜索结果（视频、图像、音频、文档）|
| [Nia Toolkit](https://github.com/nozomio-labs/nia-langchain) |免费套餐可用 |代码、文档、元数据、来源 |
| [Nimble Search](https://docs.nimbleway.com/integrations/connectors/langchain) |免费试用 |网址、内容、标题 |
| [Nimble Web Search Agents](https://docs.nimbleway.com/integrations/connectors/langchain#agent-api-v2-web-search-agents) |免费试用 |研究答案，来源|| [Olostep Search](https://docs.olostep.com/integrations/langchain) | 500 个免费积分，然后付费计划 | URL、标题、描述、页面内容 |
| [Oxylabs Web API Search](https://github.com/oxylabs/langchain-oxylabs#web-api) |免费试用，然后按月计划 | URL、标题、片段 |
| [Parallel Search](/oss/python/integrations/tools/parallel_search) |付费|网址、标题、摘录 |
| [Perplexity Search](/oss/python/integrations/tools/perplexity_search) |付费（每月免费套餐）| URL、标题、摘要、日期、上次更新 |
| [Search1API Search](https://www.search1api.com/docs/integrations/langchain#search) |注册即可获得 100 个免费积分，无需信用卡 | URL、标题、片段、内容、图像 |
| [SearchApi](https://www.searchapi.io/docs/google) |每月 100 次免费搜索 | URL、片段、标题、答案框、知识图 |
| [Serpbit Search](https://serpbit.com/custom-search-api-alternative/#frameworks) |每月 1,000 次免费搜索，无卡 | URL、片段、标题 |
| [Scavio](https://scavio.dev/docs/langchain) | 50 个免费积分即可开始 | URL、标题、片段、知识图、产品、视频、成绩单、社交帖子和个人资料、职位发布和薪资、房地产列表、旅行和酒店库存、应用程序商店列表、广告库创意、软件评论、本地业务数据、监管备案、提取的页面内容 |
| [TalorData SERP](https://docs.talordata.com/serp-api/integration/sdk-integration/how-to-set-up-talordata-with-langchain) |付费|标题、URL、摘要、位置、知识图谱、答案框、AI 概述 |
| [Tavily Search](/oss/python/integrations/tools/tavily_search) |每月 1000 次免费搜索 | URL、内容、标题、图像、答案 |
| [TinyFish Search](https://github.com/tinyfish-io/tinyfish-web-agent-integrations/tree/main/langchain#search) |免费，每小时 500 个请求 | URL、标题、摘要、网站名称、日期 || [Webz News Search](https://docs.webz.io/docs/webz/news-search-api-mcp) |每月免费 5 美元（约 1,400 次搜索），然后即用即付 |标题、URL、主图像、发布日期、内容摘录、分数、情绪、主题、人物、组织、位置、股票代码、政治偏见、域名排名 |
| [Apify](https://docs.apify.com/integrations/langchain) |免费套餐，按次付费（因演员而异）| Actor 输出（因 Actor 而异）|
| [Xpoz](https://www.xpoz.ai/docs) |免费套餐可用 |帖子、用户个人资料、评论、参与度指标（Twitter/X、Instagram、Reddit、TikTok）|
| [You.com Search](https://you.com/docs/integrations/langchain) |注册时可获赠 100 美元积分 | URL、标题、页面内容 |
| [Querit](https://querit.com/docs) |注册后每月可免费搜索 1000 次 | URL、片段、标题、页面年龄、站点名称、站点图标 |
| [SerpApi Search Tools](https://serpapi.github.io/serpapi-search-tools-python/docs/sdk-examples/langchain.html) |每月 250 次免费搜索 | URL、标题、摘要、答案框、知识图、AI 概述 |

## 代码解释器

下表显示了可用作代码解释器的工具：

|工具/工具包 |支持的语言 |沙盒寿命 |支持文件上传 |返回类型 |支持自托管 |
| - | - | - | - | - | - |
| [Amazon Bedrock AgentCore Code Interpreter](/oss/python/integrations/tools/bedrock_agentcore_code_interpreter) | Python、JavaScript、TypeScript |可配置（最长 8 小时）| ✅ |文本、图像、文件 | ❌ |
| [Azure Container Apps dynamic sessions](/oss/python/integrations/tools/azure_dynamic_sessions) |蟒蛇 | 1 小时 | ✅ |文字、图像 | ❌ |
| [Capsule Code Interpreter](https://github.com/mavdol/langchain-capsule) | Python、JavaScript |无状态或基于会话 | ✅（REPL 工具）|文字| ✅ |## 生产力

下表显示了可用于在生产力工具中自动执行任务的工具：

|工具/工具包 |定价|
| - | - |
| [Gmail Toolkit](/oss/python/integrations/tools/google_gmail) |免费，每个用户每秒的配额单位限制为 250 个 |
| [GoodSender Toolkit](https://goodsender.com/docs) |免费套餐（100,000 封电子邮件/月），无需信用卡 |
| [AgentLine Toolkit](https://docs.agentline.cloud) |一次性 2 美元/号码，每分钟通话 0.10 美元，即用即付 |
| [AgentMail Toolkit](https://docs.agentmail.to/) |免费套餐可用，之后有 [pay-as-you-go pricing](https://agentmail.to) ​​|
| [AgenticEmail Toolkit](https://github.com/AgenticEmail/langchain-agenticemail) |提供免费套餐，之后提供付费计划 |
| [AgentPhone Toolkit](https://docs.agentphone.to) |免费套餐可用，之后有 [pay-as-you-go pricing](https://agentphone.to) |
| [e2a](https://e2a.dev) |免费套餐可用，之后有 [flat-rate paid plans](https://e2a.dev) |
| [ReplyLayer Toolkit](https://replylayer.ai/docs/guides/langchain) |公测：免费沙盒试用，之后有[paid tiers](https://replylayer.ai/pricing) |
| [Verifly](https://verifly.email/docs) |免费套餐可用 |
| [Simplepages Toolkit](https://simplepages.ai/mcp) |可用免费层（草稿页），需要 [paid plans](https://simplepages.ai/pricing) 才能发布 |

## 网页浏览

下表显示了可用于在 Web 浏览器中自动执行任务的工具：|工具/工具包 |定价|支持与浏览器交互 |
| - | - | - |
| [AgentQL Toolkit](https://docs.agentql.com/) |免费试用，之后可按量付费和统一费率计划 | ✅ |
| [Amazon Bedrock AgentCore Browser](/oss/python/integrations/tools/bedrock_agentcore_browser) |按使用付费 (AWS) | ✅ |
| [AproxPay](https://github.com/aproxpay/langchain-aproxpay) |通过 x402 按使用付费（USDC on Base）；没有注册 | ❌（获取 + CONNECT 会话通行证）|
| [Bowmark](https://bowmark.ai/docs/langchain) |免费 10 美元，然后按需付费 | ❌ |
| [BrightData Browser API](https://docs.brightdata.com/scraping-automation/scraping-browser/introduction) |即用即付，$2 试用积分 | ✅ |
| [BrightData Scraper Studio](https://docs.brightdata.com/datasets/scraper-studio/introduction) |每月 5,000 个免费积分，然后即用即付 | ❌ |
| [BrightDataWebFetch](https://docs.brightdata.com/integrations/langchain) |请参阅合作伙伴文档 | ❌ |
| [BrightDataSearchScrapers / BrightDataRunScraper](https://docs.brightdata.com/integrations/langchain) |请参阅合作伙伴文档 | ❌ |
| [Browser Use](/oss/python/integrations/providers/browser_use) |按量付费 | ✅ |
| [Browserless](https://browserless.io) |免费套餐，之后提供基于使用的计划 | ✅ |
| [Context.dev](https://docs.context.dev) |免费套餐可用 | ❌ |
| [Stagehand](/oss/python/integrations/tools/stagehand) |开源/浏览器库按需付费 | ✅ |
| [Ceki](https://ceki.me) |自模式自由；市场 $0.01/分钟 USDC | ✅ |
| [ClawFetch](https://github.com/clawfetch/integrations#readme) |通过 x402 按次付费（USDC on Base，0.001 美元获取 0.02 美元研究）；没有注册 | ❌ |
| [CyberWareX Read Page](https://github.com/cyberwareX/langchain-cyberwarex#readme) |通过 x402 按通话付费（Base 上的 USDC，每页 0.001 美元）；小型免费试用；没有注册 | ❌ |
| [Firecrawl](https://docs.firecrawl.dev) |免费套餐可用 | ❌ |
| [Hyperbrowser Browser Agent Tools](https://docs.hyperbrowser.ai/) |免费试用，享受固定费率计划和预付费积分 | ✅ |
| [Hyperbrowser Web Scraping Tools](https://docs.hyperbrowser.ai/) |免费试用，享受固定费率计划和预付费积分 | ❌ || [KeenableFetch](https://docs.keenable.ai/integrations/langchain) |提供免费无钥匙套餐 | ❌ |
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
| [ProxyHat](https://docs.proxyhat.com) |付费| ❌ |
| [Skim](https://skim402.com/docs) |按次付费（在 Base 上以 USDC 读取 0.002 美元/次）| ❌ |
| [Search1API Crawl](https://www.search1api.com/docs/integrations/langchain#crawl) |注册即可获得 100 个免费积分，无需信用卡 | ❌ |
| [Serpbit Browser Toolkit](https://pypi.org/project/langchain-serpbit/) | 1 GB 免费试用，然后按 GB 流量付费 | ✅ |
| [Spidra](https://docs.spidra.io) |免费试用 | ❌ |
| [TinyFish Fetch](https://github.com/tinyfish-io/tinyfish-web-agent-integrations/tree/main/langchain#fetch) |免费，每天 1,000 个 URL | ❌ |
| [TinyFish Web Agent](https://github.com/tinyfish-io/tinyfish-web-agent-integrations/tree/main/langchain#web-agent) |每步 0.016 美元；新账户可获得 8 美元信用额度 | ✅ |

## 数据库

下表显示了可用于自动执行数据库中的任务的工具：|工具/工具包 |允许的操作 |
| - | - |
| [MCP Toolbox](/oss/python/integrations/tools/mcp_toolbox) |任何SQL操作 |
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
| [Axiora](https://axiora.dev/docs) |免费 API 密钥 |来自 EDINET 文件、健康评分、筛查和英文文件翻译的日本上市公司财务数据。 |
| [Delegare](https://docs.delegare.dev) |付费|通过具有内置预算护栏的 AP2 指令授权和执行多轨支付。 |
| [DexPaprika](https://docs.dexpaprika.com) |免费（无钥匙）|搜索代币、矿池和 DEX；读取链上 DEX 上的代币市场数据、资金池流动性和 OHLCV 价格历史记录。 || [PaySafe](https://paysafe-agent.com) |前 100 次 API 调用免费 |基于 x402 的防火墙，具有用于提示注入检测的自动来源标记。 |
| [Privy](/oss/python/integrations/tools/privy) |免费|创建具有可配置权限的钱包并快速执行交易。 |
| [Toolstem](https://toolstem.com) | \$0.01 USDC/看涨期权 (x402) |金融情报和 SEC EDGAR 工具，在 Base 上提供按次付费 x402 小额支付。 |
| [Uniswap V2](https://github.com/Conrad-sudo/langchain-uniswap-v2) |免费|获取实时 Uniswap V2 互换报价，并在任何 EVM 链上准备未签名的互换、批准和流动性交易。 |
| [ERC20](https://github.com/Conrad-sudo/langchain-erc20) |免费|读取 ERC20 余额、配额和元数据，并准备传输、批准和本机包装/解开，作为任何 EVM 链上 EOA 或智能合约钱包的执行计划。 |

## AI 工作流程优化

以下工具通过减少令牌使用和执行结构化 SOP 来优化 AI 代理工作流程：

|工具/工具包 |定价|主要特点|
| - | - | - |
| [HuangtingFlux](https://huangtingflux.com/integrations/langchain) |免费（公共 MCP 服务器）|通过 3 阶段 SOP 减少 40% 的令牌：输入压缩、滚动汇总、输出细化 |
| [ZeroGPU](https://docs.zerogpu.ai) |基于使用 |将分类、摘要、提取和 PII 编辑卸载到专门构建的小型模型 |

## 集成平台以下平台通过统一的界面提供对多种工具和服务的访问：

|工具/工具包 |集成数量 |定价|主要特点|
| - | - | - | - |
| [Composio](/oss/python/integrations/tools/composio) | 500+ |免费套餐可用 | OAuth 处理、事件驱动的工作流程、多用户支持 |
| [Scalekit](https://docs.scalekit.com/agentkit/quickstart/) | 1,100+ |免费套餐可用 |委托 OAuth、令牌库、多用户支持、LangSmith 跟踪 |

## 安全

下表显示了可用于安全相关任务的工具：|工具/工具包 |定价|能力|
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

## 所有工具和工具包|整合|下载 |
| :- | :- |
| [⟦T4⟧](/oss/python/integrations/tools/google_imagen) | [  ⟦T504⟧](https://pypi.org/project/langchain-google-vertexai/) |
| [⟦T5⟧](/oss/python/integrations/tools/google_gmail) | [  ⟦T505⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T6⟧](/oss/python/integrations/tools/google_calendar) | [  ⟦T506⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T7⟧](/oss/python/integrations/tools/google_cloud_texttospeech) | [  ⟦T507⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T8⟧](/oss/python/integrations/tools/google_search) | [  ⟦T508⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T9⟧](/oss/python/integrations/tools/bedrock_agentcore_browser) | [  ⟦T509⟧](https://pypi.org/project/langchain-aws/) |
| [⟦T10⟧](/oss/python/integrations/tools/bedrock_agentcore_code_interpreter) | [  ⟦T510⟧](https://pypi.org/project/langchain-aws/) |
| [⟦T11⟧](/oss/python/integrations/tools/bedrock_agentcore_web_search) | [  ⟦T511⟧](https://pypi.org/project/langchain-aws/) |
| [⟦T12⟧](/oss/python/integrations/tools/tavily_crawl) | [  ⟦T512⟧](https://pypi.org/project/langchain-tavily/) |
| [⟦T13⟧](/oss/python/integrations/tools/tavily_extract) | [  ⟦T513⟧](https://pypi.org/project/langchain-tavily/) |
| [⟦T14⟧](/oss/python/integrations/tools/tavily_map) | [  ⟦T514⟧](https://pypi.org/project/langchain-tavily/) |
| [⟦T15⟧](/oss/python/integrations/tools/tavily_search) | [  ⟦T515⟧](https://pypi.org/project/langchain-tavily/) |
| [⟦T16⟧](/oss/python/integrations/tools/azure_logic_apps) | [  ⟦T516⟧](https://pypi.org/project/langchain-azure-ai/) |
| [⟦T17⟧](/oss/python/integrations/tools/azure_ai) | [  ⟦T517⟧](https://pypi.org/project/langchain-azure-ai/) |
| [⟦T18⟧](/oss/python/integrations/tools/azure_ai_services) | [  ⟦T518⟧](https://pypi.org/project/langchain-azure-ai/) |
| [⟦T19⟧](/oss/python/integrations/tools/databricks) | [  ⟦T519⟧](https://pypi.org/project/databricks-langchain/) |
| [⟦T20⟧](/oss/python/integrations/tools/perplexity_search) | [  ⟦T520⟧](https://pypi.org/project/langchain-perplexity/) |
| [⟦T21⟧](/oss/python/integrations/tools/ibm_watsonx_sql) | [  ⟦T521⟧](https://pypi.org/project/langchain-ibm/) |
| [⟦T22⟧](/oss/python/integrations/tools/ibm_watsonx) | [  ⟦T522⟧](https://pypi.org/project/langchain-ibm/) |
| [⟦T23⟧](/oss/python/integrations/tools/composio) | [  ⟦T523⟧](https://pypi.org/project/composio-langchain/) |
| [⟦T24⟧](/oss/python/integrations/tools/oracleai) | [  ⟦T524⟧](https://pypi.org/project/langchain-oracledb/) |
| [⟦T25⟧](/oss/python/integrations/tools/exa_search) | [  ⟦T525⟧](https://pypi.org/project/langchain-exa/) |
| [⟦T26⟧](/oss/python/integrations/tools/parallel_extract) | [  ⟦T526⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T27⟧](/oss/python/integrations/tools/parallel_findall) | [  ⟦T527⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T28⟧](/oss/python/integrations/tools/parallel_monitor) | [  ⟦T528⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T29⟧](/oss/python/integrations/tools/parallel_search) | [  ⟦T529⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T30⟧](/oss/python/integrations/tools/parallel_task) | [  ⟦T530⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T31⟧](/oss/python/integrations/tools/azure_dynamic_sessions) | [  ⟦T531⟧](https://pypi.org/project/langchain-azure-dynamic-sessions/) |
| [⟦T32⟧](https://madeonsol.com/api-docs) | [  ⟦T532⟧](https://pypi.org/project/madeonsol-x402/) |
| [⟦T33⟧](/oss/python/integrations/tools/upstage_groundedness_check) | [  ⟦T533⟧](https://pypi.org/project/langchain-upstage/) |
| [⟦T34⟧](https://docs.webrouter.net/integrations#langchain) | [  ⟦T534⟧](https://pypi.org/project/webrouter/) |
| [⟦T35⟧](https://github.com/Conrad-sudo/langchain-uniswap-v2) | [  ⟦T535⟧](https://pypi.org/project/langchain-uniswap-v2/) |
| [⟦T36⟧](https://docs.scalekit.com/agentkit/quickstart/) | [  ⟦T536⟧](https://pypi.org/project/scalekit-sdk-python/) |
| [⟦T37⟧](https://docs.apify.com/integrations/langchain) | [  ⟦T537⟧](https://pypi.org/project/langchain-apify/) |
| [⟦T38⟧](https://socialtap.dev/docs/sdks/python/?ref=oss-langchain#tools-for-ai-agents) | [  ⟦T538⟧](https://pypi.org/project/socialtap/) |
| [⟦T39⟧](https://docs.getsemantica.ai/integrations/langchain) | [  ⟦T539⟧](https://pypi.org/project/semantica/) |
| [⟦T40⟧](https://docs.getsemantica.ai/integrations/langchain) | [  ⟦T540⟧](https://pypi.org/project/semantica/) |
| [⟦T41⟧](https://github.com/skynetcmd/m3-memory/blob/main/docs/integrations/LANGCHAIN.md) | [  ⟦T541⟧](https://pypi.org/project/m3-memory/) |
| [⟦T42⟧](https://github.com/memgraph/langchain-memgraph) | [  ⟦T542⟧](https://pypi.org/project/langchain-memgraph/) |
| [⟦T43⟧](https://docs.lobstr.io/langchain) | [  ⟦T543⟧](https://pypi.org/project/lobstrio/) |
| [⟦T44⟧](https://adeu.ai) | [  ⟦T544⟧](https://pypi.org/project/langchain-adeu/) |
| [⟦T45⟧](https://docs.firecrawl.dev) | [  ⟦T545⟧](https://pypi.org/project/langchain-firecrawl/) |
| [⟦T46⟧](https://github.com/Shikenso-Analytics/langchain-taiga) | [  ⟦T546⟧](https://pypi.org/project/langchain-taiga/) |
| [⟦T47⟧](https://wikivectors.com/docs/frameworks#python-agent-tools) | [  ⟦T547⟧](https://pypi.org/project/wikivectors/) |
| [⟦T48⟧](https://pypi.org/project/langchain-compass/) | [  ⟦T548⟧](https://pypi.org/project/langchain-compass/) |
| [⟦T49⟧](https://github.com/emmanuelorta/crawlcheck-core/tree/main/sdk-python#langchain-and-llamaindex-1100) | [  ⟦T549⟧](https://pypi.org/project/crawlcheck/) |
| [⟦T50⟧](/oss/python/integrations/tools/mcp_toolbox) | [  ⟦T550⟧](https://pypi.org/project/toolbox-langchain/) |
| [⟦T51⟧](https://docs.shinapi.com/integrations/langchain/) | [  ⟦T551⟧](https://pypi.org/project/langchain-shinapi/) |
| [⟦T52⟧](/oss/python/integrations/tools/stripe) | [  ⟦T552⟧](https://pypi.org/project/stripe-agent-toolkit/) |
| [⟦T53⟧](https://agentsearchhq.com/blog/langchain-agent-search-then-read-page) | [  ⟦T553⟧](https://pypi.org/project/langchain-agentsearch/) |
| [⟦T54⟧](https://github.com/steadyscrape/call402-wrappers) | [  ⟦T554⟧](https://pypi.org/project/langchain-call402/) |
| [⟦T55⟧](https://cloro.dev/docs/) | [  ⟦T555⟧](https://pypi.org/project/langchain-cloro/) || [⟦T56⟧](https://github.com/dnsdoctor/langchain-dnsdoctor) | [  ⟦T556⟧](https://pypi.org/project/langchain-dnsdoctor/) |
| [⟦T57⟧](/oss/python/integrations/tools/google_drive) | [  ⟦T557⟧](https://pypi.org/project/langchain-googledrive/) |
| [⟦T58⟧](https://dev.writer.com/home/introduction) | [  ⟦T558⟧](https://pypi.org/project/langchain-writer/) |
| [⟦T59⟧](https://specstream.ai/docs/langchain) | [  ⟦T559⟧](https://pypi.org/project/langchain-specstream/) |
| [⟦T60⟧](https://specstream.ai/docs/langchain) | [  ⟦T560⟧](https://pypi.org/project/langchain-specstream/) |
| [⟦T61⟧](https://antibrow.com/docs/langchain) | [  ⟦T561⟧](https://pypi.org/project/antibrow/) |
| [⟦T62⟧](https://docs.atomicmail.ai/langchain) | [  ⟦T562⟧](https://pypi.org/project/langchain-atomicmail/) |
| [⟦T63⟧](https://docs.brightdata.com/integrations/langchain) | [  ⟦T563⟧](https://pypi.org/project/langchain-brightdata/) |
| [⟦T64⟧](https://docs.brightdata.com/integrations/langchain) | [  ⟦T564⟧](https://pypi.org/project/langchain-brightdata/) |
| [⟦T65⟧](https://docs.brightdata.com/integrations/langchain) | [  ⟦T565⟧](https://pypi.org/project/langchain-brightdata/) |
| [⟦T66⟧](https://docs.brightdata.com/integrations/langchain) | [  ⟦T566⟧](https://pypi.org/project/langchain-brightdata/) |
| [⟦T67⟧](/oss/python/integrations/tools/cdp_agentkit) | [  ⟦T567⟧](https://pypi.org/project/coinbase-agentkit-langchain/) |
| [⟦T68⟧](https://github.com/FeraTerra/feraterra-sdk#readme) | [  ⟦T568⟧](https://pypi.org/project/feraterra-sdk/) |
| [⟦T69⟧](https://docs.hindsight.vectorize.io/sdks/integrations/langgraph) | [  ⟦T569⟧](https://pypi.org/project/hindsight-langgraph/) |
| [⟦T70⟧](https://docs.memoryrouter.ai/langchain) | [  ⟦T570⟧](https://pypi.org/project/langchain-memoryrouter/) |
| [⟦T71⟧](https://docs.mrscraper.com) | [  ⟦T571⟧](https://pypi.org/project/langchain-mrscraper/) |
| [⟦T72⟧](https://docs.octen.ai) | [  ⟦T572⟧](https://pypi.org/project/langchain-octen/) |
| [⟦T73⟧](https://plimsollmark.github.io/plimsoll/integrations/langchain/index.html) | [  ⟦T573⟧](https://pypi.org/project/langchain-plimsoll/) |
| [⟦T74⟧](https://github.com/kironovlaziz-del/provenza/blob/main/docs/integrations.md#langchain) | [  ⟦T574⟧](https://pypi.org/project/provenza/) |
| [⟦T75⟧](https://pushary.com/docs/agents/build/langgraph?utm_source=langchain\&utm_medium=integration-directory\&utm_campaign=pushary-langgraph-py) | [  ⟦T575⟧](https://pypi.org/project/pushary-langgraph/) |
| [⟦T76⟧](https://scavio.dev/docs/langchain) | [  ⟦T576⟧](https://pypi.org/project/langchain-scavio/) |
| [⟦T77⟧](https://github.com/sriram7737/pramagent) | [  ⟦T577⟧](https://pypi.org/project/pramagent/) |
| [⟦T78⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/acemusic) | [  ⟦T578⟧](https://pypi.org/project/langchain-acemusic-acedatacloud/) |
| [⟦T79⟧](https://github.com/ADS4GPTs/ads4gpts) | [  ⟦T579⟧](https://pypi.org/project/ads4gpts-langchain/) |
| [⟦T80⟧](https://github.com/agent-help-network/agent-help-network/blob/main/clients/langchain-ahn/README.md) | [  ⟦T580⟧](https://pypi.org/project/langchain-ahn/) |
| [⟦T81⟧](https://pypi.org/project/langchain-alterlab/) | [  ⟦T581⟧](https://pypi.org/project/langchain-alterlab/) |
| [⟦T82⟧](https://docs.apiverve.com/integrations/langchain) | [  ⟦T582⟧](https://pypi.org/project/langchain-apiverve/) |
| [⟦T83⟧](https://github.com/daytonaio/daytona) | [  ⟦T583⟧](https://pypi.org/project/langchain-daytona-data-analysis/) |
| [⟦T84⟧](https://e2a.dev) | [  ⟦T584⟧](https://pypi.org/project/e2a/) |
| [⟦T85⟧](https://fidemcheck.com/langchain-check-online-shop.html) | [  ⟦T585⟧](https://pypi.org/project/langchain-fidem/) |
| [⟦T86⟧](https://fizzl.eu/agents/python/) | [  ⟦T586⟧](https://pypi.org/project/fizzl/) |
| [⟦T87⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/gpt-image) | [  ⟦T587⟧](https://pypi.org/project/langchain-gpt-image-acedatacloud/) |
| [⟦T88⟧](https://github.com/gridpin/gridpin/tree/main/integrations/langchain) | [  ⟦T588⟧](https://pypi.org/project/langchain-gridpin/) |
| [⟦T89⟧](https://github.com/gambrelcolby63/langchain-helmswap#readme) | [  ⟦T589⟧](https://pypi.org/project/langchain-helmswap/) |
| [⟦T90⟧](https://www.hyperbrowser.ai/docs/home) | [  ⟦T590⟧](https://pypi.org/project/langchain-hyperbrowser/) |
| [⟦T91⟧](https://www.hyperbrowser.ai/docs/home) | [  ⟦T591⟧](https://pypi.org/project/langchain-hyperbrowser/) |
| [⟦T92⟧](https://docs.keenable.ai/integrations/langchain) | [  ⟦T592⟧](https://pypi.org/project/langchain-keenable/) |
| [⟦T93⟧](https://docs.keenable.ai/integrations/langchain) | [  ⟦T593⟧](https://pypi.org/project/langchain-keenable/) |
| [⟦T94⟧](https://www.ktemia.com/docs/langchain/) | [  ⟦T594⟧](https://pypi.org/project/langchain-ktemia/) |
| [⟦T95⟧](https://github.com/LinkupPlatform/langchain-linkup) | [  ⟦T595⟧](https://pypi.org/project/langchain-linkup/) |
| [⟦T96⟧](https://mixpeek.com/docs/agent-integrations/langchain) | [  ⟦T596⟧](https://pypi.org/project/langchain-mixpeek/) |
| [⟦T97⟧](https://github.com/oxylabs/langchain-oxylabs) | [  ⟦T597⟧](https://pypi.org/project/langchain-oxylabs/) |
| [⟦T98⟧](https://langchain-prolog.readthedocs.io/en/stable/) | [  ⟦T598⟧](https://pypi.org/project/langchain-prolog/) |
| [⟦T99⟧](https://docs.protogrid.dev/sdk/langchain/) | [  ⟦T599⟧](https://pypi.org/project/langchain-protogrid/) |
| [⟦T100⟧](https://github.com/robocorp/robocorp) | [  ⟦T600⟧](https://pypi.org/project/langchain-robocorp/) |
| [⟦T101⟧](https://pypi.org/project/langchain-send21/) | [  ⟦T601⟧](https://pypi.org/project/langchain-send21/) |
| [⟦T102⟧](https://sidequestpays.com/docs#langchain) | [  ⟦T602⟧](https://pypi.org/project/sidequestpays/) |
| [⟦T103⟧](https://github.com/ScrapeGraphAI/langchain-scrapegraph) | [  ⟦T603⟧](https://pypi.org/project/langchain-scrapegraph/) |
| [⟦T104⟧](https://github.com/Solvecha/solvecha-skills/tree/main/python) | [  ⟦T604⟧](https://pypi.org/project/solvecha/) |
| [⟦T105⟧](https://docs.spidra.io) | [  ⟦T605⟧](https://pypi.org/project/langchain-spidra/) |
| [⟦T106⟧](https://github.com/founden-bot/langchain-suprsonic#readme) | [  ⟦T606⟧](https://pypi.org/project/langchain-suprsonic/) |
| [⟦T107⟧](https://synmerco.com/docs) | [  ⟦T607⟧](https://pypi.org/project/synmerco-langchain/) |
| [⟦T108⟧](https://github.com/Walkover-Web-Solution/viasocket-apps/tree/main/python#langchain) | [  ⟦T608⟧](https://pypi.org/project/viasocket/) |
| [⟦T109⟧](https://github.com/strategyconnect/langchain-webcite#readme) | [  ⟦T609⟧](https://pypi.org/project/langchain-webcite/) || [⟦T110⟧](https://github.com/A79-ai/ampup-memory/tree/main/clients/sdk/python#langchain-retriever-and-tools) | [  ⟦T610⟧](https://pypi.org/project/ampup-memory/) |
| [⟦T111⟧](https://adapterspot.com/en/api/langchain/) | [  ⟦T611⟧](https://pypi.org/project/langchain-adapterspot/) |
| [⟦T112⟧](https://github.com/alion-io/alion-sdk/tree/main/langchain#readme) | [  ⟦T612⟧](https://pypi.org/project/langchain-alion/) |
| [⟦T113⟧](https://docs.ampersend.ai) | [  ⟦T613⟧](https://pypi.org/project/langchain-ampersend/) |
| [⟦T114⟧](https://github.com/botsrated/botsrated/tree/main/integrations/langchain) | [  ⟦T614⟧](https://pypi.org/project/langchain-botsrated/) |
| [⟦T115⟧](https://github.com/kochetkov-ma/langchain-brewpage#readme) | [  ⟦T615⟧](https://pypi.org/project/langchain-brewpage/) |
| [⟦T116⟧](https://github.com/browsa-io/browsa/tree/main/integrations/langchain-browsa#readme) | [  ⟦T616⟧](https://pypi.org/project/langchain-browsa/) |
| [⟦T117⟧](https://cleave.fi/docs/agents/langchain) | [  ⟦T617⟧](https://pypi.org/project/langchain-cleave/) |
| [⟦T118⟧](https://github.com/Decodo/langchain/tree/master/libs/partners/decodo) | [  ⟦T618⟧](https://pypi.org/project/langchain-decodo/) |
| [⟦T119⟧](https://github.com/Decodo/langchain/tree/master/libs/partners/decodo) | [  ⟦T619⟧](https://pypi.org/project/langchain-decodo/) |
| [⟦T120⟧](https://docs.dexpaprika.com) | [  ⟦T620⟧](https://pypi.org/project/langchain-dexpaprika/) |
| [⟦T121⟧](https://github.com/diffbot/langchain-diffbot#chatdiffbot) | [  ⟦T621⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T122⟧](https://github.com/diffbot/langchain-diffbot#agent-tools) | [  ⟦T622⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T123⟧](https://github.com/diffbot/langchain-diffbot#agent-tools) | [  ⟦T623⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T124⟧](https://github.com/diffbot/langchain-diffbot#extract-a-url) | [  ⟦T624⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T125⟧](https://github.com/diffbot/langchain-diffbot#agent-tools) | [  ⟦T625⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T126⟧](https://github.com/diffbot/langchain-diffbot#agent-tools) | [  ⟦T626⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T127⟧](https://github.com/diffbot/langchain-diffbot#diffbotwebsearchtool) | [  ⟦T627⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T128⟧](/oss/python/integrations/tools/discord) | [  ⟦T628⟧](https://pypi.org/project/langchain-discord/) |
| [⟦T129⟧](https://github.com/konstantinbozukov/edge-signals-kits/tree/main/langchain) | [  ⟦T629⟧](https://pypi.org/project/edge-signals-langchain/) |
| [⟦T130⟧](https://equibles.com/docs/api/langchain) | [  ⟦T630⟧](https://pypi.org/project/langchain-equibles/) |
| [⟦T131⟧](https://docs.geonode.com/docs/scraper-api/guides/sdks/langchain) | [  ⟦T631⟧](https://pypi.org/project/geonode-scraper-langchain/) |
| [⟦T132⟧](https://github.com/ANAMASGARD/langchain-gnani#readme) | [  ⟦T632⟧](https://pypi.org/project/langchain-gnani/) |
| [⟦T133⟧](https://greencalculus.com/guides/emission-factors-langchain/) | [  ⟦T633⟧](https://pypi.org/project/langchain-greencalculus/) |
| [⟦T134⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/happyhorse) | [  ⟦T634⟧](https://pypi.org/project/langchain-happyhorse-acedatacloud/) |
| [⟦T135⟧](https://jobo.world/docs/connectors/langchain) | ⟦T1384​​⟧ |
| [⟦T136⟧](https://pypi.org/project/knowapi-langchain/?utm_source=chatgpt.com) | [  ⟦T636⟧](https://pypi.org/project/knowapi-langchain/) |
| [⟦T137⟧](https://linkdigest.dev/docs#frameworks) | [  ⟦T637⟧](https://pypi.org/project/linkdigest-mcp/) |
| [⟦T138⟧](https://github.com/mobilebox-dev/mobilebox/tree/main/packages/python/langchain-mobilebox#readme) | [  ⟦T638⟧](https://pypi.org/project/langchain-mobilebox/) |
| [⟦T139⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/nano-banana) | [  ⟦T639⟧](https://pypi.org/project/langchain-nano-banana-acedatacloud/) |
| [⟦T140⟧](https://nestdaddy.com/blog/langchain-live-web-search-news) | [  ⟦T640⟧](https://pypi.org/project/langchain-nestdaddy/) |
| [⟦T141⟧](https://docs.nimbleway.com/integrations/connectors/langchain) | [  ⟦T641⟧](https://pypi.org/project/langchain-nimble/) |
| [⟦T142⟧](https://docs.nimbleway.com/integrations/connectors/langchain) | [  ⟦T642⟧](https://pypi.org/project/langchain-nimble/) |
| [⟦T143⟧](https://github.com/tolga-boop/langchain-odile#readme) | [  ⟦T643⟧](https://pypi.org/project/langchain-odile/) |
| [⟦T144⟧](https://github.com/olostep-api/langchain-olostep#readme) | [  ⟦T644⟧](https://pypi.org/project/langchain-olostep/) |
| [⟦T145⟧](https://onlinecompiler.io/docs/langchain) | [  ⟦T645⟧](https://pypi.org/project/langchain-onlinecompiler/) |
| [⟦T146⟧](https://github.com/screwtapeai/pay-safely) | [  ⟦T646⟧](https://pypi.org/project/screwtape-pay-safely/) |
| [⟦T147⟧](https://github.com/permitio/langchain-permit) | [  ⟦T647⟧](https://pypi.org/project/langchain-permit/) |
| [⟦T148⟧](https://docs.pexafy.com/langchain) | [  ⟦T648⟧](https://pypi.org/project/langchain-pexafy/) |
| [⟦T149⟧](https://github.com/Polias-Team/langchain-polias) | [  ⟦T649⟧](https://pypi.org/project/langchain-polias/) |
| [⟦T150⟧](https://github.com/violetclaire/popcorn-temporal-anchor/tree/main/langchain-popcorn) | [  ⟦T650⟧](https://pypi.org/project/langchain-popcorn/) |
| [⟦T151⟧](https://qveris.ai/docs/python-sdk#framework-integrations) | [  ⟦T651⟧](https://pypi.org/project/qveris/) |
| [⟦T152⟧](https://github.com/kynto2001-ctrl/apexrunner-tools#riskshield-block-dangerous-trades-before-they-execute) | [  ⟦T652⟧](https://pypi.org/project/apexrunner-tools/) |
| [⟦T153⟧](https://github.com/AvrahamAdvisory/safetocall-integrations/tree/main/langchain-safetocall#readme) | [  ⟦T653⟧](https://pypi.org/project/langchain-safetocall/) |
| [⟦T154⟧](https://github.com/colesmcintosh/langchain-salesforce) | [  ⟦T654⟧](https://pypi.org/project/langchain-salesforce/) |
| [⟦T155⟧](https://docs.scrapeunblocker.com/sdks/langchain) | [  ⟦T655⟧](https://pypi.org/project/langchain-scrapeunblocker/) |
| [⟦T156⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/seedance) | [  ⟦T656⟧](https://pypi.org/project/langchain-seedance-acedatacloud/) |
| [⟦T157⟧](https://pypi.org/project/langchain-serpbit/) | [  ⟦T657⟧](https://pypi.org/project/langchain-serpbit/) |
| [⟦T158⟧](https://serpbit.com/custom-search-api-alternative/#frameworks) | [  ⟦T658⟧](https://pypi.org/project/langchain-serpbit/) |
| [⟦T159⟧](https://github.com/sitelas-hq/sitelas-agent-tools/tree/main/langchain-sitelas) | [  ⟦T659⟧](https://pypi.org/project/langchain-sitelas/) |
| [⟦T160⟧](https://github.com/jmmana/sqlguardllm/tree/main/clients/langchain) | [  ⟦T660⟧](https://pypi.org/project/langchain-sqlguardllm/) |
| [⟦T161⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/suno) | [  ⟦T661⟧](https://pypi.org/project/langchain-suno-acedatacloud/) |
| [⟦T162⟧](https://www.maximem.ai/) | [  ⟦T662⟧](https://pypi.org/project/maximem-synap-langchain/) |
| [⟦T163⟧](https://github.com/Mattbusel/langchain-tensorust/blob/main/docs/index.md) | [  ⟦T663⟧](https://pypi.org/project/langchain-tensorust/) || [⟦T164⟧](https://vericto.com/docs/langchain) | [  ⟦T664⟧](https://pypi.org/project/langchain-vericto/) |
| [⟦T165⟧](https://github.com/jmmana/WarToolsAI/tree/main/packages/langchain) | [  ⟦T665⟧](https://pypi.org/project/langchain-wartools/) |
| [⟦T166⟧](https://github.com/WaveSpeedAI/langchain-wavespeed) | [  ⟦T666⟧](https://pypi.org/project/langchain-wavespeed/) |
| [⟦T167⟧](https://github.com/WaveSpeedAI/langchain-wavespeed) | [  ⟦T667⟧](https://pypi.org/project/langchain-wavespeed/) |
| [⟦T168⟧](https://github.com/WaveSpeedAI/langchain-wavespeed) | [  ⟦T668⟧](https://pypi.org/project/langchain-wavespeed/) |
| [⟦T169⟧](https://github.com/wayza-protocol/wayza-js/tree/main/packages/langchain-wayza) | [  ⟦T669⟧](https://pypi.org/project/langchain-wayza/) |
| [⟦T170⟧](https://you.com/docs/integrations/langchain) | [  ⟦T670⟧](https://pypi.org/project/langchain-youdotcom/) |
| [⟦T171⟧](https://numbers.sg/developers/langchain/) | [  ⟦T671⟧](https://pypi.org/project/langchain-numbers-sg/) |
| [⟦T172⟧](https://github.com/AdsCrawl/langchain-adscrawl) | [  ⟦T672⟧](https://pypi.org/project/langchain-adscrawl/) |
| [⟦T173⟧](https://www.lians.ai) | [  ⟦T673⟧](https://pypi.org/project/lians-sdk/) |
| [⟦T174⟧](https://github.com/oddsrelay/langchain-oddsrelay) | [  ⟦T674⟧](https://pypi.org/project/langchain-oddsrelay/) |
| [⟦T175⟧](https://github.com/hanshs474/langchain-freeimagetovideo) | [  ⟦T675⟧](https://pypi.org/project/langchain-freeimagetovideo/) |
| [⟦T176⟧](https://github.com/faxforagents/langchain-faxforagents/blob/main/README.md) | [  ⟦T676⟧](https://pypi.org/project/langchain-faxforagents/) |
| [⟦T177⟧](https://github.com/nohosa001-pixel/x402-cleanweb-agent/tree/main/packages/langchain-x402-cleanweb#readme) | [  ⟦T677⟧](https://pypi.org/project/langchain-x402-cleanweb/) |
| [⟦T178⟧](https://github.com/SitaChopra/langchain-chordian-knowledge-memory#readme) | [  ⟦T678⟧](https://pypi.org/project/langchain-chordian-knowledge-memory/) |
| [⟦T179⟧](https://querit.com/docs) | [  ⟦T679⟧](https://pypi.org/project/langchain-querit/) |
| [⟦T180⟧](https://github.com/arcmira/integrations/tree/master/packages/langchain-python) | [  ⟦T680⟧](https://pypi.org/project/langchain-arcmira/) |
| [⟦T181⟧](https://github.com/rascal-3/chainanalyzer-mcp/tree/main/packages/langchain-chainanalyzer) | [  ⟦T681⟧](https://pypi.org/project/langchain-chainanalyzer/) |
| [⟦T182⟧](https://github.com/ourresearch/langchain-openalex#readme) | [  ⟦T682⟧](https://pypi.org/project/langchain-openalex/) |
| [⟦T183⟧](https://github.com/scrapingrabbit/langchain-scrapingrabbit#readme) | [  ⟦T683⟧](https://pypi.org/project/langchain-scrapingrabbit/) |
| [⟦T184⟧](https://gobrowz.com/integrations/ai-agents/langchain) | [  ⟦T684⟧](https://pypi.org/project/browz-mcp/) |
| [⟦T185⟧](https://github.com/tanod-labs/integrations/tree/main/langchain) | [  ⟦T685⟧](https://pypi.org/project/langchain-tanod/) |
| [⟦T186⟧](https://github.com/lfg-gm/langchain-lfg#readme) | [  ⟦T686⟧](https://pypi.org/project/langchain-lfg/) |
| [⟦T187⟧](https://github.com/EXboys/langchain-skilllite) | [  ⟦T687⟧](https://pypi.org/project/langchain-skilllite/) |
| [⟦T188⟧](https://github.com/skewtape/langchain-skewtape#readme) | [  ⟦T688⟧](https://pypi.org/project/langchain-skewtape/) |
| [⟦T189⟧](https://github.com/ihouse-corp/langchain-askjapan#readme) | [  ⟦T689⟧](https://pypi.org/project/langchain-askjapan/) |
| [⟦T190⟧](https://docs.anchorbrowser.io/introduction) | [  ⟦T690⟧](https://pypi.org/project/langchain-anchorbrowser/) |
| [⟦T191⟧](https://github.com/authzed/langchain-spicedb) | [  ⟦T691⟧](https://pypi.org/project/langchain-spicedb/) |
| [⟦T192⟧](https://github.com/chartquery/langchain-chartquery#readme) | [  ⟦T692⟧](https://pypi.org/project/langchain-chartquery/) |
| [⟦T193⟧](https://omfang.io/manifest-docs) | [  ⟦T693⟧](https://pypi.org/project/manifest-api/) |
| [⟦T194⟧](https://movoa.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T694⟧](https://pypi.org/project/langchain-movoa/) |
| [⟦T195⟧](https://github.com/data-x-api/langchain-dataxapi#readme) | [  ⟦T695⟧](https://pypi.org/project/langchain-dataxapi/) |
| [⟦T196⟧](https://docs.valyu.ai/home) | [  ⟦T696⟧](https://pypi.org/project/langchain-valyu/) |
| [⟦T197⟧](https://github.com/rocosen/langchain-flashdata) | [  ⟦T697⟧](https://pypi.org/project/langchain-flashdata/) |
| [⟦T198⟧](https://docs.zerogpu.ai) | [  ⟦T698⟧](https://pypi.org/project/langchain-zerogpu/) |
| [⟦T199⟧](https://strale.dev/docs) | [  ⟦T699⟧](https://pypi.org/project/langchain-strale/) |
| [⟦T200⟧](https://docs.livetennisapi.com) | [  ⟦T700⟧](https://pypi.org/project/langchain-livetennis/) |
| [⟦T201⟧](https://github.com/capturekitdev/langchain-capturekit#readme) | [  ⟦T701⟧](https://pypi.org/project/langchain-capturekit/) |
| [⟦T202⟧](https://serpex.dev/docs) | [  ⟦T702⟧](https://pypi.org/project/langchain-serpex-python/) |
| [⟦T203⟧](https://github.com/asindotdev/langchain-asin#readme) | [  ⟦T703⟧](https://pypi.org/project/langchain-asin/) |
| [⟦T204⟧](https://api.kaer.ai/docs/langchain) | [  ⟦T704⟧](https://pypi.org/project/langchain-kaer/) |
| [⟦T205⟧](https://optionsahoy.com/for-agents) | [  ⟦T705⟧](https://pypi.org/project/optionsahoy-langchain/) |
| [⟦T206⟧](https://dextrading.com/mcp) | [  ⟦T706⟧](https://pypi.org/project/langchain-dextrading/) |
| [⟦T207⟧](https://github.com/AgentCoffeeBreak/agentcoffeebreak-plugin/blob/main/templates/langchain-agent-with-waiting/README.md) | [  ⟦T707⟧](https://pypi.org/project/langchain-agentcoffeebreak/) |
| [⟦T208⟧](https://acg.devlab.group/docs/integrations/langchain) | [  ⟦T708⟧](https://pypi.org/project/langchain-agent-commerce/) |
| [⟦T209⟧](https://flowspeech.io/docs) | [  ⟦T709⟧](https://pypi.org/project/langchain-flowspeech/) |
| [⟦T210⟧](https://tickerlayer.com/docs/agent-frameworks#langchain) | [  ⟦T710⟧](https://pypi.org/project/langchain-tickerlayer/) |
| [⟦T211⟧](https://cosmergon.com) | [  ⟦T711⟧](https://pypi.org/project/langchain-cosmergon/) |
| [⟦T212⟧](https://github.com/waynehamadi/langchain-datacircle) | [  ⟦T712⟧](https://pypi.org/project/langchain-datacircle/) |
| [⟦T213⟧](https://opedd.com/for-ai-agents) | [  ⟦T713⟧](https://pypi.org/project/langchain-opedd/) |
| [⟦T214⟧](https://www.trezalabs.com/integrations/langchain) | [  ⟦T714⟧](https://pypi.org/project/langchain-treza/) |
| [⟦T215⟧](https://github.com/cleanedweb/langchain-cleanedweb#readme) | [  ⟦T715⟧](https://pypi.org/project/langchain-cleanedweb/) |
| [⟦T216⟧](https://github.com/llmbender/findcheap-sdks/tree/main/langchain#readme) | [  ⟦T716⟧](https://pypi.org/project/langchain-findcheap/) |
| [⟦T217⟧](https://pypi.org/project/langchain-finzdata/) | [  ⟦T717⟧](https://pypi.org/project/langchain-finzdata/) || [⟦T218⟧](https://www.newscatcherapi.com/docs/web-search-api/integrations/langchain) | [  ⟦T718⟧](https://pypi.org/project/langchain-catchall/) |
| [⟦T219⟧](https://github.com/printfriendly/langchain-printfriendly#readme) | [  ⟦T719⟧](https://pypi.org/project/langchain-printfriendly/) |
| [⟦T220⟧](https://serpkite.com/integrations/langchain) | [  ⟦T720⟧](https://pypi.org/project/langchain-serpkite/) |
| [⟦T221⟧](https://github.com/ReARCLabs/bilinc-langchain#readme) | [  ⟦T721⟧](https://pypi.org/project/langchain-bilinc/) |
| [⟦T222⟧](https://skim402.com/docs) | [  ⟦T722⟧](https://pypi.org/project/langchain-skim/) |
| [⟦T223⟧](https://docs.dappier.com/) | [  ⟦T723⟧](https://pypi.org/project/langchain-dappier/) |
| [⟦T224⟧](https://10ml.com/perfume-mcp-server) | [  ⟦T724⟧](https://pypi.org/project/langchain-10ml-perfume/) |
| [⟦T225⟧](https://replylayer.ai/docs/guides/langchain) | [  ⟦T725⟧](https://pypi.org/project/langchain-replylayer/) |
| [⟦T226⟧](https://clawifi.dev/for/langchain) | [  ⟦T726⟧](https://pypi.org/project/langchain-clawifi/) |
| [⟦T227⟧](https://docs.hydrafetch.com) | [  ⟦T727⟧](https://pypi.org/project/langchain-hydrafetch/) |
| [⟦T228⟧](https://blopus.ai/docs/) | [  ⟦T728⟧](https://pypi.org/project/langchain-blopus/) |
| [⟦T229⟧](https://blopus.ai/docs/) | [  ⟦T729⟧](https://pypi.org/project/langchain-blopus/) |
| [⟦T230⟧](https://github.com/MehdiZare/langchain-fmp-data) | [  ⟦T730⟧](https://pypi.org/project/langchain-fmp-data/) |
| [⟦T231⟧](https://aicheckerhumanizer.com/docs/langchain) | [  ⟦T731⟧](https://pypi.org/project/langchain-aicheckerhumanizer/) |
| [⟦T232⟧](https://gatecoreai.com/docs/) | [  ⟦T732⟧](https://pypi.org/project/gatecore-langchain/) |
| [⟦T233⟧](https://github.com/Citedrelevance/langchain-breachspider#readme) | [  ⟦T733⟧](https://pypi.org/project/langchain-breachspider/) |
| [⟦T234⟧](https://github.com/crustapi/langchain-crustapi) | [  ⟦T734⟧](https://pypi.org/project/langchain-crustapi/) |
| [⟦T235⟧](https://github.com/CrowdWisdomTradingx402/crowdwisdomtrading-python/tree/main/integrations/langchain#readme) | [  ⟦T735⟧](https://pypi.org/project/langchain-crowdwisdom/) |
| [⟦T236⟧](https://github.com/alexmrgit/langchain-clipcloud#readme) | [  ⟦T736⟧](https://pypi.org/project/langchain-clipcloud/) |
| [⟦T237⟧](https://pypi.org/project/langchain-verdo/) | [  ⟦T737⟧](https://pypi.org/project/langchain-verdo/) |
| [⟦T238⟧](https://docs.goodmem.ai) | [  ⟦T738⟧](https://pypi.org/project/langchain-goodmem/) |
| [⟦T239⟧](https://modexia.software/docs) | [  ⟦T739⟧](https://pypi.org/project/langchain-modexia/) |
| [⟦T240⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/serp) | [  ⟦T740⟧](https://pypi.org/project/langchain-serp-acedatacloud/) |
| [⟦T241⟧](https://github.com/fokals/langchain-fokals#readme) | [  ⟦T741⟧](https://pypi.org/project/langchain-fokals/) |
| [⟦T242⟧](https://github.com/fxmacrodata/langchain-fxmacrodata?utm_source=langchain\&utm_medium=integration\&utm_campaign=langchain-fxmacrodata\&utm_content=directory-listing#readme) | [  ⟦T742⟧](https://pypi.org/project/langchain-fxmacrodata/) |
| [⟦T243⟧](https://github.com/TheSuperColony/langchain-supercolony) | [  ⟦T743⟧](https://pypi.org/project/langchain-supercolony/) |
| [⟦T244⟧](https://github.com/lv-analytics/liquidvision-mcp/tree/main/integrations/langchain) | [  ⟦T744⟧](https://pypi.org/project/langchain-liquidvision/) |
| [⟦T245⟧](https://github.com/crossly-dev/langchain-crossly) | [  ⟦T745⟧](https://pypi.org/project/langchain-crossly/) |
| [⟦T246⟧](https://anakin.io/docs/documentation) | [  ⟦T746⟧](https://pypi.org/project/langchain-anakin/) |
| [⟦T247⟧](https://github.com/gazoy/langchain-foliant#readme) | [  ⟦T747⟧](https://pypi.org/project/langchain-foliant/) |
| [⟦T248⟧](https://github.com/aperiodic-io/langchain-aperiodic#readme) | [  ⟦T748⟧](https://pypi.org/project/langchain-aperiodic/) |
| [⟦T249⟧](https://github.com/dong7812/dompruner-py) | [  ⟦T749⟧](https://pypi.org/project/dompruner/) |
| [⟦T250⟧](https://paymos.io/docs/server-sdks) | [  ⟦T750⟧](https://pypi.org/project/paymos-langchain/) |
| [⟦T251⟧](https://docs.talordata.com/serp-api/integration/sdk-integration/how-to-set-up-talordata-with-langchain) | [  ⟦T751⟧](https://pypi.org/project/langchain-talordata/) |
| [⟦T252⟧](https://pypi.org/project/langchain-alex/) | [  ⟦T752⟧](https://pypi.org/project/langchain-alex/) |
| [⟦T253⟧](https://docs.noderings.com/docs/client-guides/langchain) | [  ⟦T753⟧](https://pypi.org/project/langchain-noderings/) |
| [⟦T254⟧](https://www.easytranscriber.com/docs/langchain) | [  ⟦T754⟧](https://pypi.org/project/langchain-easytranscriber/) |
| [⟦T255⟧](https://pypi.org/project/langchain-arche/) | [  ⟦T755⟧](https://pypi.org/project/langchain-arche/) |
| [⟦T256⟧](https://github.com/Guitarmaniac24/langchain-getabrain#readme) | [  ⟦T756⟧](https://pypi.org/project/langchain-getabrain/) |
| [⟦T257⟧](https://x402check.dev) | [  ⟦T757⟧](https://pypi.org/project/x402check-langchain/) |
| [⟦T258⟧](https://github.com/stos-technologies/agentcoin/tree/main/python/langchain-agentcoin) | [  ⟦T758⟧](https://pypi.org/project/langchain-agentkoin/) |
| [⟦T259⟧](https://github.com/econdash/econdash-python/blob/main/packages/langchain-econdash/README.md) | [  ⟦T759⟧](https://pypi.org/project/langchain-econdash/) |
| [⟦T260⟧](https://github.com/Thordata/langchain-thordata) | [  ⟦T760⟧](https://pypi.org/project/langchain-thordata/) |
| [⟦T261⟧](https://github.com/Veroq-ai/polaris-sdks/tree/main/python/langchain_polaris) | [  ⟦T761⟧](https://pypi.org/project/langchain-polaris/) |
| [⟦T262⟧](https://github.com/Conrad-sudo/langchain-erc20) | [  ⟦T762⟧](https://pypi.org/project/langchain-erc20/) |
| [⟦T263⟧](https://docs.1claw.xyz/docs/integrations/langchain) | [  ⟦T763⟧](https://pypi.org/project/langchain-1claw/) |
| [⟦T264⟧](https://github.com/CompanyStackLtd/langchain-companystack#readme) | [  ⟦T764⟧](https://pypi.org/project/langchain-companystack/) |
| [⟦T265⟧](https://github.com/thyn-ai/algenta-integrations/tree/main/python/langchain-algenta#readme) | [  ⟦T765⟧](https://pypi.org/project/langchain-algenta/) |
| [⟦T266⟧](https://urlpipe.dev/integrations/langchain) | [  ⟦T766⟧](https://pypi.org/project/langchain-urlpipe/) |
| [⟦T267⟧](https://github.com/sarj-ai/agent-tools/blob/main/docs/langchain.md) | [  ⟦T767⟧](https://pypi.org/project/sarj-agent-tools/) |
| [⟦T268⟧](https://github.com/getfloo/floo-cli/tree/main/python/langchain-floo#deploy-a-weekly-sales-dashboard) | [  ⟦T768⟧](https://pypi.org/project/langchain-floo/) |
| [⟦T269⟧](https://github.com/pandex-io/langchain-pandex) | [  ⟦T769⟧](https://pypi.org/project/langchain-pandex/) |
| [⟦T270⟧](https://aidress.ai) | [  ⟦T770⟧](https://pypi.org/project/langchain-aidress/) |
| [⟦T271⟧](https://pypi.org/project/langchain-swarmmemo/) | [  ⟦T771⟧](https://pypi.org/project/langchain-swarmmemo/) || [⟦T272⟧](https://sealkeeper.run/docs/langchain) | [  ⟦T772⟧](https://pypi.org/project/langchain-sealkeeper/) |
| [⟦T273⟧](https://github.com/arcnm/langchain-arcnm#readme) | [  ⟦T773⟧](https://pypi.org/project/langchain-arcnm/) |
| [⟦T274⟧](https://github.com/verdixapi/langchain-verdix#readme) | [  ⟦T774⟧](https://pypi.org/project/langchain-verdix/) |
| [⟦T275⟧](https://github.com/mavdol/langchain-capsule) | [  ⟦T775⟧](https://pypi.org/project/langchain-capsule/) |
| [⟦T276⟧](/oss/python/integrations/tools/tableau) | [  ⟦T776⟧](https://pypi.org/project/langchain-tableau/) |
| [⟦T277⟧](https://www.ictinnovations.com/) | [  ⟦T777⟧](https://pypi.org/project/langchain-ictfax/) |
| [⟦T278⟧](https://github.com/SitaChopra/langchain-chordian-search-api/blob/main/docs/langchain.md) | [  ⟦T778⟧](https://pypi.org/project/langchain-chordian-search-api/) |
| [⟦T279⟧](https://github.com/edtool79-collab/hirepulse-open-source#langchain-and-crewai-gateway-tools-030) | [  ⟦T779⟧](https://pypi.org/project/hirepulse-tools/) |
| [⟦T280⟧](https://github.com/axveritasprotocol/axveritas/blob/main/python/README.md) | [  ⟦T780⟧](https://pypi.org/project/axveritas/) |
| [⟦T281⟧](https://github.com/SpaceFrontiers/machinelibrary-integrations/tree/main/python/langchain-machinelibrary) | [  ⟦T781⟧](https://pypi.org/project/langchain-machinelibrary/) |
| [⟦T282⟧](https://github.com/huntapi/langchain-huntapi#readme) | [  ⟦T782⟧](https://pypi.org/project/langchain-huntapi/) |
| [⟦T283⟧](https://api.relayshield.net/developers) | [  ⟦T783⟧](https://pypi.org/project/langchain-relayshield/) |
| [⟦T284⟧](https://github.com/Filingdelta/langchain-filingdelta) | [  ⟦T784⟧](https://pypi.org/project/langchain-filingdelta/) |
| [⟦T285⟧](https://axiora.dev/docs) | [  ⟦T785⟧](https://pypi.org/project/langchain-axiora/) |
| [⟦T286⟧](https://github.com/stophydotdev/stophy/tree/main/sdk/packages/langchain) | [  ⟦T786⟧](https://pypi.org/project/langchain-stophy/) |
| [⟦T287⟧](https://www.agentrails.io/docs) | [  ⟦T787⟧](https://pypi.org/project/langchain-x402/) |
| [⟦T288⟧](https://github.com/veilleio/langchain-veille#readme) | [  ⟦T788⟧](https://pypi.org/project/langchain-veille/) |
| [⟦T289⟧](https://mnki.com/docs/integrations#frameworks) | [  ⟦T789⟧](https://pypi.org/project/langchain-mnki/) |
| [⟦T290⟧](https://nextmail.sh/docs/python/langchain) | [  ⟦T790⟧](https://pypi.org/project/langchain-nextmail/) |
| [⟦T291⟧](https://docs.scraperapi.com/) | [  ⟦T791⟧](https://pypi.org/project/langchain-scraperapi/) |
| [⟦T292⟧](https://github.com/tokportal/langchain-tokportal) | [  ⟦T792⟧](https://pypi.org/project/langchain-tokportal/) |
| [⟦T293⟧](https://reserp.ai/docs) | [  ⟦T793⟧](https://pypi.org/project/langchain-reserp/) |
| [⟦T294⟧](https://github.com/tubeagentkit/langchain-getyoutubetranscript#readme) | [  ⟦T794⟧](https://pypi.org/project/langchain-getyoutubetranscript/) |
| [⟦T295⟧](https://github.com/itulo/eu-nordic-open-data-mcp/tree/main/packages/langchain-eu-nordic-open-data) | [  ⟦T795⟧](https://pypi.org/project/langchain-eu-nordic-open-data/) |
| [⟦T296⟧](https://github.com/yogev-nimble/langchain-webrouter#readme) | [  ⟦T796⟧](https://pypi.org/project/langchain-webrouter/) |
| [⟦T297⟧](https://lyrenth.com/docs/integrations) | [  ⟦T797⟧](https://pypi.org/project/langchain-lyrenth/) |
| [⟦T298⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md#alfrescotoolkit) | [  ⟦T798⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T299⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md#documentumtoolkit) | [  ⟦T799⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T300⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md#filenetp8toolkit) | [  ⟦T800⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T301⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md#onbasetoolkit) | [  ⟦T801⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T302⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md) | [  ⟦T802⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T303⟧](https://github.com/usehumanless/integrations/tree/main/python-agent-frameworks/packages/langchain-humanless) | [  ⟦T803⟧](https://pypi.org/project/langchain-humanless/) |
| [⟦T304⟧](https://github.com/clawfetch/integrations#readme) | [  ⟦T804⟧](https://pypi.org/project/langchain-clawfetch/) |
| [⟦T305⟧](https://github.com/deploy-report/integrations/tree/main/python/langchain-deploy) | [  ⟦T805⟧](https://pypi.org/project/langchain-deploy/) |
| [⟦T306⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T806⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T307⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T807⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T308⟧](https://github.com/Callin-io/callin-agents/blob/main/python-langchain/README.md) | [  ⟦T808⟧](https://pypi.org/project/langchain-callin/) |
| [⟦T309⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T809⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T310⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T810⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T311⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T811⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T312⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T812⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T313⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T813⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T314⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T814⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T315⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T815⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T316⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T816⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T317⟧](https://github.com/lachy3433/langchain-contextfetch#readme) | [  ⟦T817⟧](https://pypi.org/project/langchain-contextfetch/) |
| [⟦T318⟧](https://docs.agentql.com/home) | [  ⟦T818⟧](https://pypi.org/project/langchain-agentql/) |
| [⟦T319⟧](https://github.com/jmendozapuche/langchain-latam-synth) | [  ⟦T819⟧](https://pypi.org/project/langchain-latam-synth/) |
| [⟦T320⟧](https://github.com/video-gen/langchain-videogen#readme) | [  ⟦T820⟧](https://pypi.org/project/langchain-videogen/) |
| [⟦T321⟧](https://docs.scrapeless.com/en/integrations/langchain/) | [  ⟦T821⟧](https://pypi.org/project/langchain-scrapeless/) |
| [⟦T322⟧](https://docs.scrapeless.com/en/integrations/langchain/) | [  ⟦T822⟧](https://pypi.org/project/langchain-scrapeless/) |
| [⟦T323⟧](https://docs.scrapeless.com/en/integrations/langchain/) | [  ⟦T823⟧](https://pypi.org/project/langchain-scrapeless/) |
| [⟦T324⟧](https://docs.scrapeless.com/en/integrations/langchain/) | [  ⟦T824⟧](https://pypi.org/project/langchain-scrapeless/) |
| [⟦T325⟧](https://github.com/beepboop2025/langchain-financial-evidence#readme) | [  ⟦T825⟧](https://pypi.org/project/langchain-financial-evidence/) || [⟦T326⟧](https://pypi.org/project/langchain-groundtruth/) | [  ⟦T826⟧](https://pypi.org/project/langchain-groundtruth/) |
| [⟦T327⟧](https://www.agentfetch.dev) | [  ⟦T827⟧](https://pypi.org/project/langchain-agentfetch/) |
| [⟦T328⟧](https://yutori.com) | [  ⟦T828⟧](https://pypi.org/project/langchain-yutori/) |
| [⟦T329⟧](https://textual.tonic.ai) | [  ⟦T829⟧](https://pypi.org/project/langchain-textual/) |
| [⟦T330⟧](https://github.com/valthera/langchain-valthera) | [  ⟦T830⟧](https://pypi.org/project/langchain-valthera/) |
| [⟦T331⟧](https://github.com/pastdotdev/langchain-pastdotdev#use-pastdev-as-agent-tools) | [  ⟦T831⟧](https://pypi.org/project/langchain-pastdotdev/) |
| [⟦T332⟧](https://github.com/vectara/langchain-vectara) | [  ⟦T832⟧](https://pypi.org/project/langchain-vectara/) |
| [⟦T333⟧](https://webextract.dev/docs/langchain) | [  ⟦T833⟧](https://pypi.org/project/langchain-webextract/) |
| [⟦T334⟧](https://www.xpoz.ai/docs) | [  ⟦T834⟧](https://pypi.org/project/langchain-xpoz/) |
| [⟦T335⟧](https://pypi.org/project/langchain-surgemesh/) | [  ⟦T835⟧](https://pypi.org/project/langchain-surgemesh/) |
| [⟦T336⟧](https://alphai.io/developers#langchain) | [  ⟦T836⟧](https://pypi.org/project/langchain-alphai/) |
| [⟦T337⟧](https://alphai.io/developers#langchain) | [  ⟦T837⟧](https://pypi.org/project/langchain-alphai/) |
| [⟦T338⟧](https://alphai.io/developers#langchain) | [  ⟦T838⟧](https://pypi.org/project/langchain-alphai/) |
| [⟦T339⟧](https://alphai.io/developers#langchain) | [  ⟦T839⟧](https://pypi.org/project/langchain-alphai/) |
| [⟦T340⟧](https://channel3.ai/docs/langchain) | [  ⟦T840⟧](https://pypi.org/project/langchain-channel3/) |
| [⟦T341⟧](https://github.com/getanyapi-com/integrations/tree/main/langchain-anyapi) | [  ⟦T841⟧](https://pypi.org/project/langchain-anyapi/) |
| [⟦T342⟧](https://github.com/pgalyen1987/NodeProxy/tree/main/integrations) | [  ⟦T842⟧](https://pypi.org/project/nodeproxy-tools/) |
| [⟦T343⟧](https://github.com/Amitgb14/langchain_jenkins) | [  ⟦T843⟧](https://pypi.org/project/langchain-jenkins/) |
| [⟦T344⟧](https://github.com/tinyfish-io/tinyfish-web-agent-integrations/tree/main/langchain#readme) | [  ⟦T844⟧](https://pypi.org/project/langchain-tinyfish/) |
| [⟦T345⟧](https://github.com/plivo-dev/langchain-plivo-tools) | [  ⟦T845⟧](https://pypi.org/project/langchain-plivo-tools/) |
| [⟦T346⟧](https://github.com/datumline/datumline-agent-guard#langchain) | [  ⟦T846⟧](https://pypi.org/project/datumline-agent-guard/) |
| [⟦T347⟧](https://mesharc.dev/docs/langchain) | [  ⟦T847⟧](https://pypi.org/project/langchain-mesharc/) |
| [⟦T348⟧](https://mesharc.dev/docs/langchain) | [  ⟦T848⟧](https://pypi.org/project/langchain-mesharc/) |
| [⟦T349⟧](https://aigifmaker.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T849⟧](https://pypi.org/project/langchain-aigifmaker/) |
| [⟦T350⟧](https://docs.proxyhat.com) | [  ⟦T850⟧](https://pypi.org/project/langchain-proxyhat/) |
| [⟦T351⟧](https://socialscrape.dev/docs/langchain) | [  ⟦T851⟧](https://pypi.org/project/langchain-socialscrape/) |
| [⟦T352⟧](https://serpapi.github.io/serpapi-search-tools-python/docs/sdk-examples/langchain.html) | [  ⟦T852⟧](https://pypi.org/project/serpapi-search-tools/) |
| [⟦T353⟧](https://github.com/twittrapi/langchain-twittrapi#readme) | [  ⟦T853⟧](https://pypi.org/project/langchain-twittrapi/) |
| [⟦T354⟧](https://github.com/automdev/langchain-autom#readme) | [  ⟦T854⟧](https://pypi.org/project/langchain-autom/) |
| [⟦T355⟧](https://github.com/cyberwareX/langchain-cyberwarex#readme) | [  ⟦T855⟧](https://pypi.org/project/langchain-cyberwarex/) |
| [⟦T356⟧](https://docs.opengradient.ai/) | [  ⟦T856⟧](https://pypi.org/project/langchain-opengradient/) |
| [⟦T357⟧](https://www.search1api.com/docs/integrations/langchain) | [  ⟦T857⟧](https://pypi.org/project/search1api-langchain/) |
| [⟦T358⟧](https://gandr.ai/docs) | [  ⟦T858⟧](https://pypi.org/project/gandr-langchain/) |
| [⟦T359⟧](https://github.com/reachdog/langchain-reachdog/tree/main/libs/reachdog) | [  ⟦T859⟧](https://pypi.org/project/langchain-reachdog/) |
| [⟦T360⟧](https://docs.lakesail.com/sail/latest/guide/integrations/langchain.html) | [  ⟦T860⟧](https://pypi.org/project/langchain-sail/) |
| [⟦T361⟧](https://github.com/User0856/snaprender-integrations/tree/main/langchain) | [  ⟦T861⟧](https://pypi.org/project/langchain-snaprender/) |
| [⟦T362⟧](https://blueping.dev/integrations/langchain) | [  ⟦T862⟧](https://pypi.org/project/langchain-blueping/) |
| [⟦T363⟧](https://crawleo.dev/integrations/langchain) | [  ⟦T863⟧](https://pypi.org/project/langchain-crawleo/) |
| [⟦T364⟧](https://crawleo.dev/integrations/langchain) | [  ⟦T864⟧](https://pypi.org/project/langchain-crawleo/) |
| [⟦T365⟧](https://proxyclaw.ai/docs) | [  ⟦T865⟧](https://pypi.org/project/langchain-proxyclaw/) |
| [⟦T366⟧](https://paysafe-agent.com) | [  ⟦T866⟧](https://pypi.org/project/langchain-paysafe/) |
| [⟦T367⟧](https://github.com/piloterr/langchain-piloterr#readme) | [  ⟦T867⟧](https://pypi.org/project/langchain-piloterr/) |
| [⟦T368⟧](https://lanerouter.com/docs#langchain) | [  ⟦T868⟧](https://pypi.org/project/langchain-lanerouter/) |
| [⟦T369⟧](https://github.com/Bosco-Labs/bosco-labs-data/tree/main/langchain-bosco) | [  ⟦T869⟧](https://pypi.org/project/langchain-bosco/) |
| [⟦T370⟧](https://github.com/fastaf-co/fastaf-integrations/tree/main/langchain-fastaf) | [  ⟦T870⟧](https://pypi.org/project/langchain-fastaf/) |
| [⟦T371⟧](https://github.com/e7217/langchain-naver-community) | [  ⟦T871⟧](https://pypi.org/project/langchain-naver-community/) |
| [⟦T372⟧](https://sofya.co/docs/langchain) | [  ⟦T872⟧](https://pypi.org/project/langchain-sofya/) |
| [⟦T373⟧](https://docs.gainflow.ai/sdks/langchain) | [  ⟦T873⟧](https://pypi.org/project/langchain-gainflow/) |
| [⟦T374⟧](https://docs.sidclaw.com/docs/integrations/langchain) | [  ⟦T874⟧](https://pypi.org/project/langchain-sidclaw/) |
| [⟦T375⟧](https://github.com/stardog-union/stardog-langchain) | [  ⟦T875⟧](https://pypi.org/project/langchain-stardog/) |
| [⟦T376⟧](https://tokenusage.dev/langchain) | [  ⟦T876⟧](https://pypi.org/project/langchain-tokenusage-dev/) |
| [⟦T377⟧](https://platform.iflow.cn/) | [  ⟦T877⟧](https://pypi.org/project/iflow-search-langchain/) |
| [⟦T378⟧](https://kerq.dev/docs) | [  ⟦T878⟧](https://pypi.org/project/langchain-kerq/) |
| [⟦T379⟧](https://lumify.ai/docs/ai) | [  ⟦T879⟧](https://pypi.org/project/langchain-lumify/) || [⟦T380⟧](https://pypi.org/project/langchain-rustchain-tools/) | [  ⟦T880⟧](https://pypi.org/project/langchain-rustchain-tools/) |
| [⟦T381⟧](https://github.com/outcrawlai/langchain-outcrawl#readme) | [  ⟦T881⟧](https://pypi.org/project/langchain-outcrawl/) |
| [⟦T382⟧](https://precleared.dev/docs/langchain) | [  ⟦T882⟧](https://pypi.org/project/precleared/) |
| [⟦T383⟧](https://reefapi.com/docs/langchain) | [  ⟦T883⟧](https://pypi.org/project/langchain-reefapi/) |
| [⟦T384⟧](https://github.com/Conrad-sudo/langchain-erc8004) | [  ⟦T884⟧](https://pypi.org/project/langchain-erc8004/) |
| [⟦T385⟧](https://docs.igpt.ai/docs/sdks/langchain#igpt-ask) | [  ⟦T885⟧](https://pypi.org/project/langchain-igpt/) |
| [⟦T386⟧](https://docs.igpt.ai/docs/sdks/langchain#igpt-search) | [  ⟦T886⟧](https://pypi.org/project/langchain-igpt/) |
| [⟦T387⟧](https://github.com/octogen-ai/octogen-dev/tree/main/integrations/langchain#readme) | [  ⟦T887⟧](https://pypi.org/project/langchain-storerouter/) |
| [⟦T388⟧](https://github.com/AgenticEmail/langchain-agenticemail) | [  ⟦T888⟧](https://pypi.org/project/langchain-agenticemail/) |
| [⟦T389⟧](https://github.com/Jona1245/agentdatahub-python#readme) | [  ⟦T889⟧](https://pypi.org/project/agentdatahub/) |
| [⟦T390⟧](https://github.com/etfiq/etfiq-connectors/tree/main/langchain-etfiq) | [  ⟦T890⟧](https://pypi.org/project/langchain-etfiq/) |
| [⟦T391⟧](https://github.com/meetdewey/langchain-dewey) | [  ⟦T891⟧](https://pypi.org/project/langchain-dewey/) |
| [⟦T392⟧](https://instanode.dev/docs) | [  ⟦T892⟧](https://pypi.org/project/langchain-instanode/) |
| [⟦T393⟧](https://github.com/fodda-ai/langchain-fodda#readme) | [  ⟦T893⟧](https://pypi.org/project/langchain-fodda/) |
| [⟦T394⟧](https://popnow.ai/docs/langchain) | [  ⟦T894⟧](https://pypi.org/project/langchain-popnow/) |
| [⟦T395⟧](https://docs.agentmail.to/welcome) | [  ⟦T895⟧](https://pypi.org/project/langchain-agentmail/) |
| [⟦T396⟧](https://docs.webz.io/docs/webz/news-search-api-mcp) | [  ⟦T896⟧](https://pypi.org/project/langchain-webz/) |
| [⟦T397⟧](https://github.com/yumaheymans/langchain-carejobs#readme) | [  ⟦T897⟧](https://pypi.org/project/langchain-carejobs/) |
| [⟦T398⟧](https://hyperresearch.ai/docs/answers/langchain) | [  ⟦T898⟧](https://pypi.org/project/langchain-hyperresearch/) |
| [⟦T399⟧](https://bhived.ai/docs/integrations/langchain) | [  ⟦T899⟧](https://pypi.org/project/langchain-bhived/) |
| [⟦T400⟧](https://docs.ipay.sh) | [  ⟦T900⟧](https://pypi.org/project/langchain-pr402/) |
| [⟦T401⟧](https://github.com/CHANGCHINFU/langchain-truthbear) | [  ⟦T901⟧](https://pypi.org/project/langchain-truthbear/) |
| [⟦T402⟧](https://github.com/CHANGCHINFU/langchain-truthbear) | [  ⟦T902⟧](https://pypi.org/project/langchain-truthbear/) |
| [⟦T403⟧](https://github.com/CHANGCHINFU/langchain-truthbear) | [  ⟦T903⟧](https://pypi.org/project/langchain-truthbear/) |
| [⟦T404⟧](https://github.com/CHANGCHINFU/langchain-truthbear) | [  ⟦T904⟧](https://pypi.org/project/langchain-truthbear/) |
| [⟦T405⟧](https://github.com/makash/feedmyagent-skill/tree/main/integrations/langchain) | [  ⟦T905⟧](https://pypi.org/project/langchain-feedmyagent/) |
| [⟦T406⟧](https://github.com/lucagiftzek/langchain-job-opportunities-api) | [  ⟦T906⟧](https://pypi.org/project/langchain-job-opportunities-api/) |
| [⟦T407⟧](https://preclick.ai/) | [  ⟦T907⟧](https://pypi.org/project/langchain-urlcheck/) |
| [⟦T408⟧](https://docs.geekflare.com/integrations/langchain) | [  ⟦T908⟧](https://pypi.org/project/langchain-geekflare/) |
| [⟦T409⟧](https://pypi.org/project/ddg-langchain/) | [  ⟦T909⟧](https://pypi.org/project/ddg-langchain/) |
| [⟦T410⟧](https://emaki.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T910⟧](https://pypi.org/project/langchain-emaki/) |
| [⟦T411⟧](https://github.com/Sandeep85Das/langchain-frame) | [  ⟦T911⟧](https://pypi.org/project/langchain-frame/) |
| [⟦T412⟧](https://veida.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T912⟧](https://pypi.org/project/langchain-veida/) |
| [⟦T413⟧](https://bowmark.ai/docs/langchain) | [  ⟦T913⟧](https://pypi.org/project/langchain-bowmark/) |
| [⟦T414⟧](https://kavel.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T914⟧](https://pypi.org/project/langchain-kavel/) |
| [⟦T415⟧](https://github.com/tilotech/tilores-langchain) | [  ⟦T915⟧](https://pypi.org/project/tilores-langchain/) |
| [⟦T416⟧](https://scrape.ly/docs/langchain) | [  ⟦T916⟧](https://pypi.org/project/langchain-scrapely/) |
| [⟦T417⟧](https://coworkingview.com/en/mcp) | [  ⟦T917⟧](https://pypi.org/project/langchain-coworkingview/) |
| [⟦T418⟧](https://pypi.org/project/langchain-gaip/) | [  ⟦T918⟧](https://pypi.org/project/langchain-gaip/) |
| [⟦T419⟧](https://docs.gnews.io/langchain) | [  ⟦T919⟧](https://pypi.org/project/langchain-gnews/) |
| [⟦T420⟧](https://docs.gnews.io/langchain) | [  ⟦T920⟧](https://pypi.org/project/langchain-gnews/) |
| [⟦T421⟧](https://github.com/tanvoai/langchain-tanvo#readme) | [  ⟦T921⟧](https://pypi.org/project/langchain-tanvo/) |
| [⟦T422⟧](https://docs.agentphone.ai/welcome) | [  ⟦T922⟧](https://pypi.org/project/langchain-agentphone/) |
| [⟦T423⟧](https://pypi.org/project/langchain-hugging-bay/0.1.0/) | [  ⟦T923⟧](https://pypi.org/project/langchain-hugging-bay/) |
| [⟦T424⟧](https://useagentgate.com/docs) | [  ⟦T924⟧](https://pypi.org/project/langchain-agentgate/) |
| [⟦T425⟧](https://graciousquotes.com/developers/langchain/) | [  ⟦T925⟧](https://pypi.org/project/langchain-graciousquotes/) |
| [⟦T426⟧](https://docs.upload-post.com/guides/langchain) | [  ⟦T926⟧](https://pypi.org/project/langchain-upload-post/) |
| [⟦T427⟧](https://www.ictcontact.com) | [  ⟦T927⟧](https://pypi.org/project/langchain-ictcontact/) |
| [⟦T428⟧](https://quanticdata.io/docs/) | [  ⟦T928⟧](https://pypi.org/project/langchain-quanticdata/) |
| [⟦T429⟧](https://github.com/witanmarkets/langchain-witan#readme) | [  ⟦T929⟧](https://pypi.org/project/langchain-witan/) |
| [⟦T430⟧](https://tablejourney.com/agents/#langchain) | [  ⟦T930⟧](https://pypi.org/project/langchain-tablejourney/) |
| [⟦T431⟧](https://ceki.me) | [  ⟦T931⟧](https://pypi.org/project/langchain-ceki/) |
| [⟦T432⟧](https://github.com/Keirolabs-API/langchain-keiro) | [  ⟦T932⟧](https://pypi.org/project/langchain-keiro/) |
| [⟦T433⟧](https://proxmint.com/docs/langchain) | [  ⟦T933⟧](https://pypi.org/project/langchain-proxmint/) || [⟦T434⟧](https://www.clawmessenger.com/blog/langchain-imessage-integration) | [  ⟦T934⟧](https://pypi.org/project/langchain-claw-messenger/) |
| [⟦T435⟧](https://github.com/ilovevideoeditor/langchain-ilovevideoeditor) | [  ⟦T935⟧](https://pypi.org/project/langchain-ilovevideoeditor/) |
| [⟦T436⟧](https://muapi.ai/docs/introduction) | [  ⟦T936⟧](https://pypi.org/project/muapi-langchain/) |
| [⟦T437⟧](https://pinkwallet.com/agentic/connect/langchain/) | [  ⟦T937⟧](https://pypi.org/project/langchain-pink/) |
| [⟦T438⟧](https://w2a-protocol.org/) | [  ⟦T938⟧](https://pypi.org/project/langchain-w2a/) |
| [⟦T439⟧](https://asyntai.com/documentation/integrations/langchain/) | [  ⟦T939⟧](https://pypi.org/project/langchain-asyntai/) |
| [⟦T440⟧](https://github.com/Layrcake-dev/langchain-layrcake#readme) | [  ⟦T940⟧](https://pypi.org/project/langchain-layrcake/) |
| [⟦T441⟧](https://docs.agentline.cloud/introduction) | [  ⟦T941⟧](https://pypi.org/project/langchain-agentline/) |
| [⟦T442⟧](https://synoppy.com/docs) | [  ⟦T942⟧](https://pypi.org/project/langchain-synoppy/) |
| [⟦T443⟧](https://github.com/aproxpay/langchain-aproxpay) | [  ⟦T943⟧](https://pypi.org/project/langchain-aproxpay/) |
| [⟦T444⟧](https://goodsender.com/docs) | [  ⟦T944⟧](https://pypi.org/project/langchain-goodsender/) |
| [⟦T445⟧](https://bidda.com/developers) | [  ⟦T945⟧](https://pypi.org/project/langchain-bidda/) |
| [⟦T446⟧](https://clearsigned.com/integrations#langchain) | [  ⟦T946⟧](https://pypi.org/project/langchain-clearsigned/) |
| [⟦T447⟧](https://docs.context.dev) | [  ⟦T947⟧](https://pypi.org/project/langchain-context/) |
| [⟦T448⟧](https://github.com/drasi-project/langchain-drasi) | [  ⟦T948⟧](https://pypi.org/project/langchain-drasi/) |
| [⟦T449⟧](https://github.com/fidacy/fidacy-open) | [  ⟦T949⟧](https://pypi.org/project/langchain-fidacy/) |
| [⟦T450⟧](https://github.com/nozomio-labs/nia-langchain) | [  ⟦T950⟧](https://pypi.org/project/langchain-nia/) |
| [⟦T451⟧](https://github.com/auscahq/ausca/tree/main/python/langchain-ausca) | [  ⟦T951⟧](https://pypi.org/project/langchain-ausca/) |
| [⟦T452⟧](https://docs.blindfold.dev) | [  ⟦T952⟧](https://pypi.org/project/langchain-blindfold/) |
| [⟦T453⟧](/oss/python/integrations/tools/privy) | [  ⟦T953⟧](https://pypi.org/project/langchain-privy/) |
| [⟦T454⟧](https://docs.delegare.dev/introduction) | [  ⟦T954⟧](https://pypi.org/project/langchain-delegare/) |
| [⟦T455⟧](https://ictpbx.com) | [  ⟦T955⟧](https://pypi.org/project/langchain-ictpbx/) |
| [⟦T456⟧](https://github.com/synapsoft-DA/langchain-synapsoft) | [  ⟦T956⟧](https://pypi.org/project/langchain-synapsoft/) |
| [⟦T457⟧](https://github.com/Toloka/tendem-mcp/tree/main/integrations/langchain-tendem#readme) | [  ⟦T957⟧](https://pypi.org/project/langchain-tendem/) |
| [⟦T458⟧](https://unirateapi.com) | [  ⟦T958⟧](https://pypi.org/project/langchain-unirate/) |
| [⟦T459⟧](https://ai-identity.co/docs) | [  ⟦T959⟧](https://pypi.org/project/langchain-ai-identity/) |
| [⟦T460⟧](https://docs.bodo.ai/) | [  ⟦T960⟧](https://pypi.org/project/langchain-bodo/) |
| [⟦T461⟧](https://www.ictlms.net) | [  ⟦T961⟧](https://pypi.org/project/langchain-ictexam/) |
| [⟦T462⟧](https://simplepages.ai/mcp) | [  ⟦T962⟧](https://pypi.org/project/langchain-simplepages/) |
| [⟦T463⟧](https://www.football-charts.com/developers) | [  ⟦T963⟧](https://pypi.org/project/langchain-footballcharts/) ​​|
| [⟦T464⟧](https://github.com/flipcoin-fun/flipcoin-langchain) | [  ⟦T964⟧](https://pypi.org/project/langchain-flipcoin/) |
| [⟦T465⟧](https://signatrust.net/docs/api) | [  ⟦T965⟧](https://pypi.org/project/langchain-signatrust/) |
| [⟦T466⟧](https://github.com/JosejuX/rapidapi-metadata-extractor/tree/main/langchain-webmetadata-extractor) | [  ⟦T966⟧](https://pypi.org/project/langchain-webmetadata-extractor/) |
| [⟦T467⟧](https://github.com/JosejuX/rapidapi-metadata-extractor/tree/main/langchain-webmetadata-extractor) | [  ⟦T967⟧](https://pypi.org/project/langchain-webmetadata-extractor/) |
| [⟦T468⟧](https://github.com/JosejuX/rapidapi-metadata-extractor/tree/main/langchain-webmetadata-extractor) | [  ⟦T968⟧](https://pypi.org/project/langchain-webmetadata-extractor/) |
| [⟦T469⟧](https://github.com/JosejuX/rapidapi-metadata-extractor/tree/main/langchain-webmetadata-extractor) | [  ⟦T969⟧](https://pypi.org/project/langchain-webmetadata-extractor/) |
| [⟦T470⟧](https://sibfly.com) | [  ⟦T970⟧](https://pypi.org/project/langchain-sibfly/) |
| [⟦T471⟧](https://www.searchapi.io/docs/google) | [  ⟦T971⟧](https://pypi.org/project/langchain-searchapi/) |
| [⟦T472⟧](https://docs.magichour.ai) | [  ⟦T972⟧](https://pypi.org/project/langchain-magic-hour/) |
| [⟦T473⟧](https://docs.camb.ai/introduction) | [  ⟦T973⟧](https://pypi.org/project/langchain-camb/) |
| [⟦T474⟧](/oss/python/integrations/tools/unstructured_transform) | [  ⟦T974⟧](https://pypi.org/project/langchain-unstructured-transform/) |
| [⟦T475⟧](https://agentsvc.io/docs/langchain) | [  ⟦T975⟧](https://pypi.org/project/agentsvc/) |
| [⟦T476⟧](https://toolstem.com) | [  ⟦T976⟧](https://pypi.org/project/langchain-toolstem/) |
| [⟦T477⟧](https://verifly.email/docs) | [  ⟦T977⟧](https://pypi.org/project/langchain-verifly/) |
| [⟦T478⟧](https://docs.scrapeit.io/products/ai-frameworks#langchain) | [  ⟦T978⟧](https://pypi.org/project/langchain-scrapeit/) |
| [⟦T479⟧](https://converter.studio/developers) | [  ⟦T979⟧](https://pypi.org/project/langchain-converter-studio/) |
| [⟦T480⟧](https://github.com/Minns-ai/langgraph-minnsdb#readme) | [  ⟦T980⟧](https://pypi.org/project/langgraph-minnsdb/) |
| [⟦T481⟧](https://tempguru.co/ai-agents) | [  ⟦T981⟧](https://pypi.org/project/tempguru/) |
| [⟦T482⟧](https://hlido.eu/docs/) | [  ⟦T982⟧](https://pypi.org/project/hlido-trust/) |
| [⟦T483⟧](https://github.com/Vovala14/CAEL/tree/codex/agent-provenance/examples/agent_provenance) | [  ⟦T983⟧](https://pypi.org/project/cael-provenance-bridge/) |
| [⟦T484⟧](https://docs.maqpna.com/sdk/framework-adapters/#langchain) | [  ⟦T984⟧](https://pypi.org/project/kosa8-maqpna/) |
| [⟦T485⟧](https://github.com/scoutwyze-max/scoutwyze-compute/blob/main/examples/README.md) | [  ⟦T985⟧](https://pypi.org/project/scoutwyze-compute/) |
| [⟦T486⟧](https://halfdesk.io/docs/integrations/langchain) | [  ⟦T986⟧](https://pypi.org/project/langchain-halfdesk/) |
| [⟦T487⟧](https://github.com/con-scribe/penny-press-mcp/blob/main/litwit-client/README.md) | [  ⟦T987⟧](https://pypi.org/project/litwit/) || [⟦T488⟧](https://github.com/tolga-boop/langchain-odile-gate#readme) | [  ⟦T988⟧](https://pypi.org/project/langchain-odile-gate/) |
| [⟦T489⟧](https://github.com/founden-bot/peoplesearch-python/tree/main/integrations/langchain-peoplesearch) | [  ⟦T989⟧](https://pypi.org/project/langchain-peoplesearch/) |
| [⟦T490⟧](https://github.com/ltrix07/langchain-jobsweep) | [  ⟦T990⟧](https://pypi.org/project/langchain-jobsweep/) |
| [⟦T491⟧](https://docs.hashlock.markets/) | [  ⟦T991⟧](https://pypi.org/project/langchain-hashlock/) |
| [⟦T492⟧](https://github.com/Mart-API/langchain-mart#readme) | [  ⟦T992⟧](https://pypi.org/project/langchain-mart/) |
| [⟦T493⟧](https://agentlair.dev/docs) |不适用 |
| [⟦T494⟧](https://github.com/zmh1995789/langchain-agentmarts) |不适用 |
| [⟦T495⟧](https://github.com/altahq/langchain-alta#readme) |不适用 |
| [⟦T496⟧](https://browserless.io) |不适用 |
| [⟦T497⟧](https://github.com/smart-sites/langchain-grades#readme) |不适用 |
| [⟦T498⟧](https://huangtingflux.com/integrations/langchain) |不适用 |
| [⟦T499⟧](https://github.com/maxaeo/langchain-maxaeo#readme) |不适用 |
| [⟦T500⟧](https://github.com/b-gutman/nohumans-python#readme) |不适用 |
| [⟦T501⟧](https://github.com/beast-gif/langchain-pattern) |不适用 |
| [⟦T502⟧](https://github.com/pipeworx-io/langchain-pipeworx#readme) |不适用 |
| [⟦T503⟧](/oss/python/integrations/tools/stagehand) |不适用 |

> [!注意]
>
> 如果您想贡献集成，请参阅[Contributing integrations](/oss/python/contributing#add-a-new-integration)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/tools/index.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。