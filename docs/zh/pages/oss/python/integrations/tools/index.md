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
| [AgentSearch](https://agentsearchhq.com/blog/langchain-agent-search-then-read-page) ​​|免费（每个 IP 每天 25 次搜索，无 API 密钥）；通过 x402 按通话付费 |网址、标题、内容；页面文本摘录 |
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
| [Keenable](https://docs.keenable.ai/integrations/langchain) |提供免费无钥匙套餐 |标题、URL、摘要（页面文本）、发布日期、索引日期；用于获取的页面降价 |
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
| [Gmail Toolkit](/oss/python/integrations/tools/google_gmail) |免费，每个用户每秒的配额单位限制为 250 |
| [GoodSender Toolkit](https://goodsender.com/docs) |免费套餐（100,000 封电子邮件/月），无需信用卡 |
| [AgentLine Toolkit](https://docs.agentline.cloud) |一次性 2 美元/号码，每分钟通话 0.10 美元，即用即付 |
| [AgentMail Toolkit](https://docs.agentmail.to/) |免费套餐可用，之后有 [pay-as-you-go pricing](https://agentmail.to) |
| [AgenticEmail Toolkit](https://github.com/AgenticEmail/langchain-agenticemail) |提供免费套餐，之后提供付费计划 |
| [AgentPhone Toolkit](https://docs.agentphone.to) |免费套餐可用，之后有 [pay-as-you-go pricing](https://agentphone.to) |
| [e2a](https://e2a.dev) |免费套餐可用，之后有 [flat-rate paid plans](https://e2a.dev) |
| [ReplyLayer Toolkit](https://replylayer.ai/docs/guides/langchain) |公测：免费沙盒试用，之后有[paid tiers](https://replylayer.ai/pricing) |
| [Verifly](https://verifly.email/docs) |免费套餐可用 |
| [Simplepages Toolkit](https://simplepages.ai/mcp) |提供免费层（草稿页），需要 [paid plans](https://simplepages.ai/pricing) 才能发布 |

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
| [ProxyHat](https://github.com/ProxyHatCom/langchain-proxyhat#readme) |付费| ❌ |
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

## 所有工具和工具包|整合 |下载 |
| :- | :- |
| [⟦T4⟧](/oss/python/integrations/tools/google_imagen) | [  ⟦T528⟧](https://pypi.org/project/langchain-google-vertexai/) |
| [⟦T5⟧](/oss/python/integrations/tools/google_gmail) | [  ⟦T529⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T6⟧](/oss/python/integrations/tools/google_calendar) | [  ⟦T530⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T7⟧](/oss/python/integrations/tools/google_cloud_texttospeech) | [  ⟦T531⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T8⟧](/oss/python/integrations/tools/google_search) | [  ⟦T532⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T9⟧](/oss/python/integrations/tools/bedrock_agentcore_browser) | [  ⟦T533⟧](https://pypi.org/project/langchain-aws/) |
| [⟦T10⟧](/oss/python/integrations/tools/bedrock_agentcore_code_interpreter) | [  ⟦T534⟧](https://pypi.org/project/langchain-aws/) |
| [⟦T11⟧](/oss/python/integrations/tools/bedrock_agentcore_web_search) | [  ⟦T535⟧](https://pypi.org/project/langchain-aws/) |
| [⟦T12⟧](/oss/python/integrations/tools/tavily_crawl) | [  ⟦T536⟧](https://pypi.org/project/langchain-tavily/) |
| [⟦T13⟧](/oss/python/integrations/tools/tavily_extract) | [  ⟦T537⟧](https://pypi.org/project/langchain-tavily/) |
| [⟦T14⟧](/oss/python/integrations/tools/tavily_map) | [  ⟦T538⟧](https://pypi.org/project/langchain-tavily/) |
| [⟦T15⟧](/oss/python/integrations/tools/tavily_search) | [  ⟦T539⟧](https://pypi.org/project/langchain-tavily/) |
| [⟦T16⟧](/oss/python/integrations/tools/azure_logic_apps) | [  ⟦T540⟧](https://pypi.org/project/langchain-azure-ai/) |
| [⟦T17⟧](/oss/python/integrations/tools/azure_ai) | [  ⟦T541⟧](https://pypi.org/project/langchain-azure-ai/) |
| [⟦T18⟧](/oss/python/integrations/tools/azure_ai_services) | [  ⟦T542⟧](https://pypi.org/project/langchain-azure-ai/) |
| [⟦T19⟧](/oss/python/integrations/tools/databricks) | [  ⟦T543⟧](https://pypi.org/project/databricks-langchain/) |
| [⟦T20⟧](/oss/python/integrations/tools/perplexity_search) | [  ⟦T544⟧](https://pypi.org/project/langchain-perplexity/) |
| [⟦T21⟧](/oss/python/integrations/tools/ibm_watsonx_sql) | [  ⟦T545⟧](https://pypi.org/project/langchain-ibm/) |
| [⟦T22⟧](/oss/python/integrations/tools/ibm_watsonx) | [  ⟦T546⟧](https://pypi.org/project/langchain-ibm/) |
| [⟦T23⟧](/oss/python/integrations/tools/composio) | [  ⟦T547⟧](https://pypi.org/project/composio-langchain/) |
| [⟦T24⟧](/oss/python/integrations/tools/oracleai) | [  ⟦T548⟧](https://pypi.org/project/langchain-oracledb/) |
| [⟦T25⟧](/oss/python/integrations/tools/exa_search) | [  ⟦T549⟧](https://pypi.org/project/langchain-exa/) |
| [⟦T26⟧](/oss/python/integrations/tools/parallel_extract) | [  ⟦T550⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T27⟧](/oss/python/integrations/tools/parallel_findall) | [  ⟦T551⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T28⟧](/oss/python/integrations/tools/parallel_monitor) | [  ⟦T552⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T29⟧](/oss/python/integrations/tools/parallel_search) | [  ⟦T553⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T30⟧](/oss/python/integrations/tools/parallel_task) | [  ⟦T554⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T31⟧](/oss/python/integrations/tools/azure_dynamic_sessions) | [  ⟦T555⟧](https://pypi.org/project/langchain-azure-dynamic-sessions/) |
| [⟦T32⟧](https://madeonsol.com/api-docs) | [  ⟦T556⟧](https://pypi.org/project/madeonsol-x402/) |
| [⟦T33⟧](/oss/python/integrations/tools/upstage_groundedness_check) | [  ⟦T557⟧](https://pypi.org/project/langchain-upstage/) |
| [⟦T34⟧](https://docs.webrouter.net/integrations#langchain) | [  ⟦T558⟧](https://pypi.org/project/webrouter/) |
| [⟦T35⟧](https://github.com/Conrad-sudo/langchain-uniswap-v2) | [  ⟦T559⟧](https://pypi.org/project/langchain-uniswap-v2/) |
| [⟦T36⟧](https://docs.scalekit.com/agentkit/quickstart/) | [  ⟦T560⟧](https://pypi.org/project/scalekit-sdk-python/) |
| [⟦T37⟧](https://docs.apify.com/integrations/langchain) | [  ⟦T561⟧](https://pypi.org/project/langchain-apify/) |
| [⟦T38⟧](https://socialtap.dev/docs/sdks/python/?ref=oss-langchain#tools-for-ai-agents) | [  ⟦T562⟧](https://pypi.org/project/socialtap/) |
| [⟦T39⟧](https://docs.getsemantica.ai/integrations/langchain) | [  ⟦T563⟧](https://pypi.org/project/semantica/) |
| [⟦T40⟧](https://docs.getsemantica.ai/integrations/langchain) | [  ⟦T564⟧](https://pypi.org/project/semantica/) |
| [⟦T41⟧](https://github.com/skynetcmd/m3-memory/blob/main/docs/integrations/LANGCHAIN.md) | [  ⟦T565⟧](https://pypi.org/project/m3-memory/) |
| [⟦T42⟧](https://github.com/memgraph/langchain-memgraph) | [  ⟦T566⟧](https://pypi.org/project/langchain-memgraph/) |
| [⟦T43⟧](https://docs.lobstr.io/langchain) | [  ⟦T567⟧](https://pypi.org/project/lobstrio/) |
| [⟦T44⟧](https://adeu.ai) | [  ⟦T568⟧](https://pypi.org/project/langchain-adeu/) |
| [⟦T45⟧](https://docs.firecrawl.dev) | [  ⟦T569⟧](https://pypi.org/project/langchain-firecrawl/) |
| [⟦T46⟧](https://github.com/Shikenso-Analytics/langchain-taiga) | [  ⟦T570⟧](https://pypi.org/project/langchain-taiga/) |
| [⟦T47⟧](https://wikivectors.com/docs/frameworks#python-agent-tools) | [  ⟦T571⟧](https://pypi.org/project/wikivectors/) |
| [⟦T48⟧](https://pypi.org/project/langchain-compass/) | [  ⟦T572⟧](https://pypi.org/project/langchain-compass/) |
| [⟦T49⟧](https://github.com/emmanuelorta/crawlcheck-core/tree/main/sdk-python#langchain-and-llamaindex-1100) | [  ⟦T573⟧](https://pypi.org/project/crawlcheck/) |
| [⟦T50⟧](/oss/python/integrations/tools/mcp_toolbox) | [  ⟦T574⟧](https://pypi.org/project/toolbox-langchain/) |
| [⟦T51⟧](https://docs.shinapi.com/integrations/langchain/) | [  ⟦T575⟧](https://pypi.org/project/langchain-shinapi/) |
| [⟦T52⟧](/oss/python/integrations/tools/stripe) | [  ⟦T576⟧](https://pypi.org/project/stripe-agent-toolkit/) |
| [⟦T53⟧](https://agentsearchhq.com/blog/langchain-agent-search-then-read-page) | [  ⟦T577⟧](https://pypi.org/project/langchain-agentsearch/) |
| [⟦T54⟧](https://github.com/steadyscrape/call402-wrappers) | [  ⟦T578⟧](https://pypi.org/project/langchain-call402/) |
| [⟦T55⟧](https://cloro.dev/docs/) | [  ⟦T579⟧](https://pypi.org/project/langchain-cloro/) || [⟦T56⟧](https://github.com/dnsdoctor/langchain-dnsdoctor) | [  ⟦T580⟧](https://pypi.org/project/langchain-dnsdoctor/) |
| [⟦T57⟧](/oss/python/integrations/tools/google_drive) | [  ⟦T581⟧](https://pypi.org/project/langchain-googledrive/) |
| [⟦T58⟧](https://dev.writer.com/home/introduction) | [  ⟦T582⟧](https://pypi.org/project/langchain-writer/) |
| [⟦T59⟧](https://specstream.ai/docs/langchain) | [  ⟦T583⟧](https://pypi.org/project/langchain-specstream/) |
| [⟦T60⟧](https://specstream.ai/docs/langchain) | [  ⟦T584⟧](https://pypi.org/project/langchain-specstream/) |
| [⟦T61⟧](https://antibrow.com/docs/langchain) | [  ⟦T585⟧](https://pypi.org/project/antibrow/) |
| [⟦T62⟧](https://docs.atomicmail.ai/langchain) | [  ⟦T586⟧](https://pypi.org/project/langchain-atomicmail/) |
| [⟦T63⟧](https://docs.brightdata.com/integrations/langchain) | [  ⟦T587⟧](https://pypi.org/project/langchain-brightdata/) |
| [⟦T64⟧](https://docs.brightdata.com/integrations/langchain) | [  ⟦T588⟧](https://pypi.org/project/langchain-brightdata/) |
| [⟦T65⟧](https://docs.brightdata.com/integrations/langchain) | [  ⟦T589⟧](https://pypi.org/project/langchain-brightdata/) |
| [⟦T66⟧](https://docs.brightdata.com/integrations/langchain) | [  ⟦T590⟧](https://pypi.org/project/langchain-brightdata/) |
| [⟦T67⟧](/oss/python/integrations/tools/cdp_agentkit) | [  ⟦T591⟧](https://pypi.org/project/coinbase-agentkit-langchain/) |
| [⟦T68⟧](https://github.com/FeraTerra/feraterra-sdk#readme) | [  ⟦T592⟧](https://pypi.org/project/feraterra-sdk/) |
| [⟦T69⟧](https://docs.hindsight.vectorize.io/sdks/integrations/langgraph) | [  ⟦T593⟧](https://pypi.org/project/hindsight-langgraph/) |
| [⟦T70⟧](https://docs.memoryrouter.ai/langchain) | [  ⟦T594⟧](https://pypi.org/project/langchain-memoryrouter/) |
| [⟦T71⟧](https://docs.mrscraper.com) | [  ⟦T595⟧](https://pypi.org/project/langchain-mrscraper/) |
| [⟦T72⟧](https://docs.octen.ai) | [  ⟦T596⟧](https://pypi.org/project/langchain-octen/) |
| [⟦T73⟧](https://plimsollmark.github.io/plimsoll/integrations/langchain/index.html) | [  ⟦T597⟧](https://pypi.org/project/langchain-plimsoll/) |
| [⟦T74⟧](https://github.com/kironovlaziz-del/provenza/blob/main/docs/integrations.md#langchain) | [  ⟦T598⟧](https://pypi.org/project/provenza/) |
| [⟦T75⟧](https://pushary.com/docs/agents/build/langgraph?utm_source=langchain\&utm_medium=integration-directory\&utm_campaign=pushary-langgraph-py) | [  ⟦T599⟧](https://pypi.org/project/pushary-langgraph/) |
| [⟦T76⟧](https://scavio.dev/docs/langchain) | [  ⟦T600⟧](https://pypi.org/project/langchain-scavio/) |
| [⟦T77⟧](https://github.com/sriram7737/pramagent) | [  ⟦T601⟧](https://pypi.org/project/pramagent/) |
| [⟦T78⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/acemusic) | [  ⟦T602⟧](https://pypi.org/project/langchain-acemusic-acedatacloud/) |
| [⟦T79⟧](https://github.com/ADS4GPTs/ads4gpts) | [  ⟦T603⟧](https://pypi.org/project/ads4gpts-langchain/) |
| [⟦T80⟧](https://github.com/agent-help-network/agent-help-network/blob/main/clients/langchain-ahn/README.md) | [  ⟦T604⟧](https://pypi.org/project/langchain-ahn/) |
| [⟦T81⟧](https://pypi.org/project/langchain-alterlab/) | [  ⟦T605⟧](https://pypi.org/project/langchain-alterlab/) |
| [⟦T82⟧](https://docs.apiverve.com/integrations/langchain) | [  ⟦T606⟧](https://pypi.org/project/langchain-apiverve/) |
| [⟦T83⟧](https://github.com/daytonaio/daytona) | [  ⟦T607⟧](https://pypi.org/project/langchain-daytona-data-analysis/) |
| [⟦T84⟧](https://e2a.dev) | [  ⟦T608⟧](https://pypi.org/project/e2a/) |
| [⟦T85⟧](https://fidemcheck.com/langchain-check-online-shop.html) | [  ⟦T609⟧](https://pypi.org/project/langchain-fidem/) |
| [⟦T86⟧](https://fizzl.eu/agents/python/) | [  ⟦T610⟧](https://pypi.org/project/fizzl/) |
| [⟦T87⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/gpt-image) | [  ⟦T611⟧](https://pypi.org/project/langchain-gpt-image-acedatacloud/) |
| [⟦T88⟧](https://github.com/gridpin/gridpin/tree/main/integrations/langchain) | [  ⟦T612⟧](https://pypi.org/project/langchain-gridpin/) |
| [⟦T89⟧](https://github.com/gambrelcolby63/langchain-helmswap#readme) | [  ⟦T613⟧](https://pypi.org/project/langchain-helmswap/) |
| [⟦T90⟧](https://www.hyperbrowser.ai/docs/home) | [  ⟦T614⟧](https://pypi.org/project/langchain-hyperbrowser/) |
| [⟦T91⟧](https://www.hyperbrowser.ai/docs/home) | [  ⟦T615⟧](https://pypi.org/project/langchain-hyperbrowser/) |
| [⟦T92⟧](https://docs.keenable.ai/integrations/langchain) | [  ⟦T616⟧](https://pypi.org/project/langchain-keenable/) |
| [⟦T93⟧](https://docs.keenable.ai/integrations/langchain) | [  ⟦T617⟧](https://pypi.org/project/langchain-keenable/) |
| [⟦T94⟧](https://www.ktemia.com/docs/langchain/) | [  ⟦T618⟧](https://pypi.org/project/langchain-ktemia/) |
| [⟦T95⟧](https://github.com/LinkupPlatform/langchain-linkup) | [  ⟦T619⟧](https://pypi.org/project/langchain-linkup/) |
| [⟦T96⟧](https://mixpeek.com/docs/agent-integrations/langchain) | [  ⟦T620⟧](https://pypi.org/project/langchain-mixpeek/) |
| [⟦T97⟧](https://github.com/oxylabs/langchain-oxylabs) | [  ⟦T621⟧](https://pypi.org/project/langchain-oxylabs/) |
| [⟦T98⟧](https://langchain-prolog.readthedocs.io/en/stable/) | [  ⟦T622⟧](https://pypi.org/project/langchain-prolog/) |
| [⟦T99⟧](https://docs.protogrid.dev/sdk/langchain/) | [  ⟦T623⟧](https://pypi.org/project/langchain-protogrid/) |
| [⟦T100⟧](https://github.com/robocorp/robocorp) | [  ⟦T624⟧](https://pypi.org/project/langchain-robocorp/) |
| [⟦T101⟧](https://pypi.org/project/langchain-send21/) | [  ⟦T625⟧](https://pypi.org/project/langchain-send21/) |
| [⟦T102⟧](https://sidequestpays.com/docs#langchain) | [  ⟦T626⟧](https://pypi.org/project/sidequestpays/) |
| [⟦T103⟧](https://github.com/ScrapeGraphAI/langchain-scrapegraph) | [  ⟦T627⟧](https://pypi.org/project/langchain-scrapegraph/) |
| [⟦T104⟧](https://github.com/Solvecha/solvecha-skills/tree/main/python) | [  ⟦T628⟧](https://pypi.org/project/solvecha/) |
| [⟦T105⟧](https://docs.spidra.io) | [  ⟦T629⟧](https://pypi.org/project/langchain-spidra/) |
| [⟦T106⟧](https://github.com/founden-bot/langchain-suprsonic#readme) | [  ⟦T630⟧](https://pypi.org/project/langchain-suprsonic/) |
| [⟦T107⟧](https://synmerco.com/docs) | [  ⟦T631⟧](https://pypi.org/project/synmerco-langchain/) |
| [⟦T108⟧](https://github.com/Walkover-Web-Solution/viasocket-apps/tree/main/python#langchain) | [  ⟦T632⟧](https://pypi.org/project/viasocket/) |
| [⟦T109⟧](https://github.com/strategyconnect/langchain-webcite#readme) | [  ⟦T633⟧](https://pypi.org/project/langchain-webcite/) || [⟦T110⟧](https://github.com/A79-ai/ampup-memory/tree/main/clients/sdk/python#langchain-retriever-and-tools) | [  ⟦T634⟧](https://pypi.org/project/ampup-memory/) |
| [⟦T111⟧](https://adapterspot.com/en/api/langchain/) | [  ⟦T635⟧](https://pypi.org/project/langchain-adapterspot/) |
| [⟦T112⟧](https://github.com/alion-io/alion-sdk/tree/main/langchain#readme) | ⟦T1384​​⟧ |
| [⟦T113⟧](https://docs.ampersend.ai) | [  ⟦T637⟧](https://pypi.org/project/langchain-ampersend/) |
| [⟦T114⟧](https://github.com/botsrated/botsrated/tree/main/integrations/langchain) | [  ⟦T638⟧](https://pypi.org/project/langchain-botsrated/) |
| [⟦T115⟧](https://github.com/kochetkov-ma/langchain-brewpage#readme) | [  ⟦T639⟧](https://pypi.org/project/langchain-brewpage/) |
| [⟦T116⟧](https://github.com/browsa-io/browsa/tree/main/integrations/langchain-browsa#readme) | [  ⟦T640⟧](https://pypi.org/project/langchain-browsa/) |
| [⟦T117⟧](https://cleave.fi/docs/agents/langchain) | [  ⟦T641⟧](https://pypi.org/project/langchain-cleave/) |
| [⟦T118⟧](https://github.com/Decodo/langchain/tree/master/libs/partners/decodo) | [  ⟦T642⟧](https://pypi.org/project/langchain-decodo/) |
| [⟦T119⟧](https://github.com/Decodo/langchain/tree/master/libs/partners/decodo) | [  ⟦T643⟧](https://pypi.org/project/langchain-decodo/) |
| [⟦T120⟧](https://docs.dexpaprika.com) | [  ⟦T644⟧](https://pypi.org/project/langchain-dexpaprika/) |
| [⟦T121⟧](https://github.com/diffbot/langchain-diffbot#chatdiffbot) | [  ⟦T645⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T122⟧](https://github.com/diffbot/langchain-diffbot#agent-tools) | [  ⟦T646⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T123⟧](https://github.com/diffbot/langchain-diffbot#agent-tools) | [  ⟦T647⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T124⟧](https://github.com/diffbot/langchain-diffbot#extract-a-url) | [  ⟦T648⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T125⟧](https://github.com/diffbot/langchain-diffbot#agent-tools) | [  ⟦T649⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T126⟧](https://github.com/diffbot/langchain-diffbot#agent-tools) | [  ⟦T650⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T127⟧](https://github.com/diffbot/langchain-diffbot#diffbotwebsearchtool) | [  ⟦T651⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T128⟧](/oss/python/integrations/tools/discord) | [  ⟦T652⟧](https://pypi.org/project/langchain-discord/) |
| [⟦T129⟧](https://github.com/konstantinbozukov/edge-signals-kits/tree/main/langchain) | [  ⟦T653⟧](https://pypi.org/project/edge-signals-langchain/) |
| [⟦T130⟧](https://equibles.com/docs/api/langchain) | [  ⟦T654⟧](https://pypi.org/project/langchain-equibles/) |
| [⟦T131⟧](https://docs.geonode.com/docs/scraper-api/guides/sdks/langchain) | [  ⟦T655⟧](https://pypi.org/project/geonode-scraper-langchain/) |
| [⟦T132⟧](https://github.com/ANAMASGARD/langchain-gnani#readme) | [  ⟦T656⟧](https://pypi.org/project/langchain-gnani/) |
| [⟦T133⟧](https://greencalculus.com/guides/emission-factors-langchain/) | [  ⟦T657⟧](https://pypi.org/project/langchain-greencalculus/) |
| [⟦T134⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/happyhorse) | [  ⟦T658⟧](https://pypi.org/project/langchain-happyhorse-acedatacloud/) |
| [⟦T135⟧](https://jobo.world/docs/connectors/langchain) | [  ⟦T659⟧](https://pypi.org/project/langchain-jobo/) |
| [⟦T136⟧](https://pypi.org/project/knowapi-langchain/?utm_source=chatgpt.com) | [  ⟦T660⟧](https://pypi.org/project/knowapi-langchain/) |
| [⟦T137⟧](https://linkdigest.dev/docs#frameworks) | [  ⟦T661⟧](https://pypi.org/project/linkdigest-mcp/) |
| [⟦T138⟧](https://github.com/mobilebox-dev/mobilebox/tree/main/packages/python/langchain-mobilebox#readme) | [  ⟦T662⟧](https://pypi.org/project/langchain-mobilebox/) |
| [⟦T139⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/nano-banana) | [  ⟦T663⟧](https://pypi.org/project/langchain-nano-banana-acedatacloud/) |
| [⟦T140⟧](https://nestdaddy.com/blog/langchain-live-web-search-news) | [  ⟦T664⟧](https://pypi.org/project/langchain-nestdaddy/) |
| [⟦T141⟧](https://docs.nimbleway.com/integrations/connectors/langchain) | [  ⟦T665⟧](https://pypi.org/project/langchain-nimble/) |
| [⟦T142⟧](https://docs.nimbleway.com/integrations/connectors/langchain) | [  ⟦T666⟧](https://pypi.org/project/langchain-nimble/) |
| [⟦T143⟧](https://github.com/tolga-boop/langchain-odile#readme) | [  ⟦T667⟧](https://pypi.org/project/langchain-odile/) |
| [⟦T144⟧](https://github.com/olostep-api/langchain-olostep#readme) | [  ⟦T668⟧](https://pypi.org/project/langchain-olostep/) |
| [⟦T145⟧](https://onlinecompiler.io/docs/langchain) | [  ⟦T669⟧](https://pypi.org/project/langchain-onlinecompiler/) |
| [⟦T146⟧](https://docs.otari.ai/guides/integrations/langchain#stored-mcp-servers) | [  ⟦T670⟧](https://pypi.org/project/langchain-otari/) |
| [⟦T147⟧](https://docs.otari.ai/guides/integrations/langchain#web-search-and-fetch) | [  ⟦T671⟧](https://pypi.org/project/langchain-otari/) |
| [⟦T148⟧](https://docs.otari.ai/guides/integrations/langchain#web-search-and-fetch) | [  ⟦T672⟧](https://pypi.org/project/langchain-otari/) |
| [⟦T149⟧](https://github.com/screwtapeai/pay-safely) | [  ⟦T673⟧](https://pypi.org/project/screwtape-pay-safely/) |
| [⟦T150⟧](https://github.com/permitio/langchain-permit) | [  ⟦T674⟧](https://pypi.org/project/langchain-permit/) |
| [⟦T151⟧](https://docs.pexafy.com/langchain) | [  ⟦T675⟧](https://pypi.org/project/langchain-pexafy/) |
| [⟦T152⟧](https://github.com/Polias-Team/langchain-polias) | [  ⟦T676⟧](https://pypi.org/project/langchain-polias/) |
| [⟦T153⟧](https://github.com/violetclaire/popcorn-temporal-anchor/tree/main/langchain-popcorn) | [  ⟦T677⟧](https://pypi.org/project/langchain-popcorn/) |
| [⟦T154⟧](https://qveris.ai/docs/python-sdk#framework-integrations) | [  ⟦T678⟧](https://pypi.org/project/qveris/) |
| [⟦T155⟧](https://github.com/kynto2001-ctrl/apexrunner-tools#riskshield-block-dangerous-trades-before-they-execute) | [  ⟦T679⟧](https://pypi.org/project/apexrunner-tools/) |
| [⟦T156⟧](https://github.com/AvrahamAdvisory/safetocall-integrations/tree/main/langchain-safetocall#readme) | [  ⟦T680⟧](https://pypi.org/project/langchain-safetocall/) |
| [⟦T157⟧](https://github.com/colesmcintosh/langchain-salesforce) | [  ⟦T681⟧](https://pypi.org/project/langchain-salesforce/) |
| [⟦T158⟧](https://docs.scrapeunblocker.com/sdks/langchain) | [  ⟦T682⟧](https://pypi.org/project/langchain-scrapeunblocker/) |
| [⟦T159⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/seedance) | [  ⟦T683⟧](https://pypi.org/project/langchain-seedance-acedatacloud/) |
| [⟦T160⟧](https://pypi.org/project/langchain-serpbit/) | [  ⟦T684⟧](https://pypi.org/project/langchain-serpbit/) |
| [⟦T161⟧](https://serpbit.com/custom-search-api-alternative/#frameworks) | [  ⟦T685⟧](https://pypi.org/project/langchain-serpbit/) |
| [⟦T162⟧](https://github.com/sitelas-hq/sitelas-agent-tools/tree/main/langchain-sitelas) | [  ⟦T686⟧](https://pypi.org/project/langchain-sitelas/) |
| [⟦T163⟧](https://github.com/jmmana/sqlguardllm/tree/main/clients/langchain) | [  ⟦T687⟧](https://pypi.org/project/langchain-sqlguardllm/) || [⟦T164⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/suno) | [  ⟦T688⟧](https://pypi.org/project/langchain-suno-acedatacloud/) |
| [⟦T165⟧](https://www.maximem.ai/) | [  ⟦T689⟧](https://pypi.org/project/maximem-synap-langchain/) |
| [⟦T166⟧](https://github.com/Mattbusel/langchain-tensorust/blob/main/docs/index.md) | [  ⟦T690⟧](https://pypi.org/project/langchain-tensorust/) |
| [⟦T167⟧](https://vericto.com/docs/langchain) | [  ⟦T691⟧](https://pypi.org/project/langchain-vericto/) |
| [⟦T168⟧](https://github.com/jmmana/WarToolsAI/tree/main/packages/langchain) | [  ⟦T692⟧](https://pypi.org/project/langchain-wartools/) |
| [⟦T169⟧](https://github.com/WaveSpeedAI/langchain-wavespeed) | [  ⟦T693⟧](https://pypi.org/project/langchain-wavespeed/) |
| [⟦T170⟧](https://github.com/WaveSpeedAI/langchain-wavespeed) | [  ⟦T694⟧](https://pypi.org/project/langchain-wavespeed/) |
| [⟦T171⟧](https://github.com/WaveSpeedAI/langchain-wavespeed) | [  ⟦T695⟧](https://pypi.org/project/langchain-wavespeed/) |
| [⟦T172⟧](https://github.com/wayza-protocol/wayza-js/tree/main/packages/langchain-wayza) | [  ⟦T696⟧](https://pypi.org/project/langchain-wayza/) |
| [⟦T173⟧](https://you.com/docs/integrations/langchain) | [  ⟦T697⟧](https://pypi.org/project/langchain-youdotcom/) |
| [⟦T174⟧](https://numbers.sg/developers/langchain/) | [  ⟦T698⟧](https://pypi.org/project/langchain-numbers-sg/) |
| [⟦T175⟧](https://github.com/AdsCrawl/langchain-adscrawl) | [  ⟦T699⟧](https://pypi.org/project/langchain-adscrawl/) |
| [⟦T176⟧](https://www.lians.ai) | [  ⟦T700⟧](https://pypi.org/project/lians-sdk/) |
| [⟦T177⟧](https://github.com/oddsrelay/langchain-oddsrelay) | [  ⟦T701⟧](https://pypi.org/project/langchain-oddsrelay/) |
| [⟦T178⟧](https://github.com/hanshs474/langchain-freeimagetovideo) | [  ⟦T702⟧](https://pypi.org/project/langchain-freeimagetovideo/) |
| [⟦T179⟧](https://github.com/faxforagents/langchain-faxforagents/blob/main/README.md) | [  ⟦T703⟧](https://pypi.org/project/langchain-faxforagents/) |
| [⟦T180⟧](https://github.com/nohosa001-pixel/x402-cleanweb-agent/tree/main/packages/langchain-x402-cleanweb#readme) | [  ⟦T704⟧](https://pypi.org/project/langchain-x402-cleanweb/) |
| [⟦T181⟧](https://github.com/SitaChopra/langchain-chordian-knowledge-memory#readme) | [  ⟦T705⟧](https://pypi.org/project/langchain-chordian-knowledge-memory/) |
| [⟦T182⟧](https://querit.com/docs) | [  ⟦T706⟧](https://pypi.org/project/langchain-querit/) |
| [⟦T183⟧](https://github.com/arcmira/integrations/tree/master/packages/langchain-python) | [  ⟦T707⟧](https://pypi.org/project/langchain-arcmira/) |
| [⟦T184⟧](https://github.com/rascal-3/chainanalyzer-mcp/tree/main/packages/langchain-chainanalyzer) | [  ⟦T708⟧](https://pypi.org/project/langchain-chainanalyzer/) |
| [⟦T185⟧](https://github.com/ourresearch/langchain-openalex#readme) | [  ⟦T709⟧](https://pypi.org/project/langchain-openalex/) |
| [⟦T186⟧](https://github.com/scrapingrabbit/langchain-scrapingrabbit#readme) | [  ⟦T710⟧](https://pypi.org/project/langchain-scrapingrabbit/) |
| [⟦T187⟧](https://gobrowz.com/integrations/ai-agents/langchain) | [  ⟦T711⟧](https://pypi.org/project/browz-mcp/) |
| [⟦T188⟧](https://github.com/tanod-labs/integrations/tree/main/langchain) | [  ⟦T712⟧](https://pypi.org/project/langchain-tanod/) |
| [⟦T189⟧](https://github.com/lfg-gm/langchain-lfg#readme) | [  ⟦T713⟧](https://pypi.org/project/langchain-lfg/) |
| [⟦T190⟧](https://github.com/EXboys/langchain-skilllite) | [  ⟦T714⟧](https://pypi.org/project/langchain-skilllite/) |
| [⟦T191⟧](https://github.com/skewtape/langchain-skewtape#readme) | [  ⟦T715⟧](https://pypi.org/project/langchain-skewtape/) |
| [⟦T192⟧](https://github.com/ihouse-corp/langchain-askjapan#readme) | [  ⟦T716⟧](https://pypi.org/project/langchain-askjapan/) |
| [⟦T193⟧](https://docs.anchorbrowser.io/introduction) | [  ⟦T717⟧](https://pypi.org/project/langchain-anchorbrowser/) |
| [⟦T194⟧](https://github.com/authzed/langchain-spicedb) | [  ⟦T718⟧](https://pypi.org/project/langchain-spicedb/) |
| [⟦T195⟧](https://github.com/chartquery/langchain-chartquery#readme) | [  ⟦T719⟧](https://pypi.org/project/langchain-chartquery/) |
| [⟦T196⟧](https://omfang.io/manifest-docs) | [  ⟦T720⟧](https://pypi.org/project/manifest-api/) |
| [⟦T197⟧](https://movoa.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T721⟧](https://pypi.org/project/langchain-movoa/) |
| [⟦T198⟧](https://github.com/data-x-api/langchain-dataxapi#readme) | [  ⟦T722⟧](https://pypi.org/project/langchain-dataxapi/) |
| [⟦T199⟧](https://docs.valyu.ai/home) | [  ⟦T723⟧](https://pypi.org/project/langchain-valyu/) |
| [⟦T200⟧](https://github.com/rocosen/langchain-flashdata) | [  ⟦T724⟧](https://pypi.org/project/langchain-flashdata/) |
| [⟦T201⟧](https://docs.zerogpu.ai) | [  ⟦T725⟧](https://pypi.org/project/langchain-zerogpu/) |
| [⟦T202⟧](https://strale.dev/docs) | [  ⟦T726⟧](https://pypi.org/project/langchain-strale/) |
| [⟦T203⟧](https://docs.livetennisapi.com) | [  ⟦T727⟧](https://pypi.org/project/langchain-livetennis/) |
| [⟦T204⟧](https://github.com/capturekitdev/langchain-capturekit#readme) | [  ⟦T728⟧](https://pypi.org/project/langchain-capturekit/) |
| [⟦T205⟧](https://serpex.dev/docs) | [  ⟦T729⟧](https://pypi.org/project/langchain-serpex-python/) |
| [⟦T206⟧](https://github.com/asindotdev/langchain-asin#readme) | [  ⟦T730⟧](https://pypi.org/project/langchain-asin/) |
| [⟦T207⟧](https://api.kaer.ai/docs/langchain) | [  ⟦T731⟧](https://pypi.org/project/langchain-kaer/) |
| [⟦T208⟧](https://optionsahoy.com/for-agents) | [  ⟦T732⟧](https://pypi.org/project/optionsahoy-langchain/) |
| [⟦T209⟧](https://dextrading.com/mcp) | [  ⟦T733⟧](https://pypi.org/project/langchain-dextrading/) |
| [⟦T210⟧](https://github.com/AgentCoffeeBreak/agentcoffeebreak-plugin/blob/main/templates/langchain-agent-with-waiting/README.md) | [  ⟦T734⟧](https://pypi.org/project/langchain-agentcoffeebreak/) |
| [⟦T211⟧](https://acg.devlab.group/docs/integrations/langchain) | [  ⟦T735⟧](https://pypi.org/project/langchain-agent-commerce/) |
| [⟦T212⟧](https://flowspeech.io/docs) | [  ⟦T736⟧](https://pypi.org/project/langchain-flowspeech/) |
| [⟦T213⟧](https://tickerlayer.com/docs/agent-frameworks#langchain) | [  ⟦T737⟧](https://pypi.org/project/langchain-tickerlayer/) |
| [⟦T214⟧](https://cosmergon.com) | [  ⟦T738⟧](https://pypi.org/project/langchain-cosmergon/) |
| [⟦T215⟧](https://github.com/waynehamadi/langchain-datacircle) | [  ⟦T739⟧](https://pypi.org/project/langchain-datacircle/) |
| [⟦T216⟧](https://opedd.com/for-ai-agents) | [  ⟦T740⟧](https://pypi.org/project/langchain-opedd/) |
| [⟦T217⟧](https://www.trezalabs.com/integrations/langchain) | [  ⟦T741⟧](https://pypi.org/project/langchain-treza/) || [⟦T218⟧](https://github.com/cleanedweb/langchain-cleanedweb#readme) | [  ⟦T742⟧](https://pypi.org/project/langchain-cleanedweb/) |
| [⟦T219⟧](https://github.com/llmbender/findcheap-sdks/tree/main/langchain#readme) | [  ⟦T743⟧](https://pypi.org/project/langchain-findcheap/) |
| [⟦T220⟧](https://pypi.org/project/langchain-finzdata/) | [  ⟦T744⟧](https://pypi.org/project/langchain-finzdata/) |
| [⟦T221⟧](https://www.newscatcherapi.com/docs/web-search-api/integrations/langchain) | [  ⟦T745⟧](https://pypi.org/project/langchain-catchall/) |
| [⟦T222⟧](https://github.com/printfriendly/langchain-printfriendly#readme) | [  ⟦T746⟧](https://pypi.org/project/langchain-printfriendly/) |
| [⟦T223⟧](https://serpkite.com/integrations/langchain) | [  ⟦T747⟧](https://pypi.org/project/langchain-serpkite/) |
| [⟦T224⟧](https://github.com/ReARCLabs/bilinc-langchain#readme) | [  ⟦T748⟧](https://pypi.org/project/langchain-bilinc/) |
| [⟦T225⟧](https://skim402.com/docs) | [  ⟦T749⟧](https://pypi.org/project/langchain-skim/) |
| [⟦T226⟧](https://docs.dappier.com/) | [  ⟦T750⟧](https://pypi.org/project/langchain-dappier/) |
| [⟦T227⟧](https://10ml.com/perfume-mcp-server) | [  ⟦T751⟧](https://pypi.org/project/langchain-10ml-perfume/) |
| [⟦T228⟧](https://replylayer.ai/docs/guides/langchain) | [  ⟦T752⟧](https://pypi.org/project/langchain-replylayer/) |
| [⟦T229⟧](https://clawifi.dev/for/langchain) | [  ⟦T753⟧](https://pypi.org/project/langchain-clawifi/) |
| [⟦T230⟧](https://docs.hydrafetch.com) | [  ⟦T754⟧](https://pypi.org/project/langchain-hydrafetch/) |
| [⟦T231⟧](https://blopus.ai/docs/) | [  ⟦T755⟧](https://pypi.org/project/langchain-blopus/) |
| [⟦T232⟧](https://blopus.ai/docs/) | [  ⟦T756⟧](https://pypi.org/project/langchain-blopus/) |
| [⟦T233⟧](https://github.com/MehdiZare/langchain-fmp-data) | [  ⟦T757⟧](https://pypi.org/project/langchain-fmp-data/) |
| [⟦T234⟧](https://aicheckerhumanizer.com/docs/langchain) | [  ⟦T758⟧](https://pypi.org/project/langchain-aicheckerhumanizer/) |
| [⟦T235⟧](https://gatecoreai.com/docs/) | [  ⟦T759⟧](https://pypi.org/project/gatecore-langchain/) |
| [⟦T236⟧](https://github.com/Citedrelevance/langchain-breachspider#readme) | [  ⟦T760⟧](https://pypi.org/project/langchain-breachspider/) |
| [⟦T237⟧](https://github.com/crustapi/langchain-crustapi) | [  ⟦T761⟧](https://pypi.org/project/langchain-crustapi/) |
| [⟦T238⟧](https://github.com/CrowdWisdomTradingx402/crowdwisdomtrading-python/tree/main/integrations/langchain#readme) | [  ⟦T762⟧](https://pypi.org/project/langchain-crowdwisdom/) |
| [⟦T239⟧](https://github.com/alexmrgit/langchain-clipcloud#readme) | [  ⟦T763⟧](https://pypi.org/project/langchain-clipcloud/) |
| [⟦T240⟧](https://pypi.org/project/langchain-verdo/) | [  ⟦T764⟧](https://pypi.org/project/langchain-verdo/) |
| [⟦T241⟧](https://docs.goodmem.ai) | [  ⟦T765⟧](https://pypi.org/project/langchain-goodmem/) |
| [⟦T242⟧](https://modexia.software/docs) | [  ⟦T766⟧](https://pypi.org/project/langchain-modexia/) |
| [⟦T243⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/serp) | [  ⟦T767⟧](https://pypi.org/project/langchain-serp-acedatacloud/) |
| [⟦T244⟧](https://github.com/fokals/langchain-fokals#readme) | [  ⟦T768⟧](https://pypi.org/project/langchain-fokals/) |
| [⟦T245⟧](https://github.com/fxmacrodata/langchain-fxmacrodata?utm_source=langchain\&utm_medium=integration\&utm_campaign=langchain-fxmacrodata\&utm_content=directory-listing#readme) | [  ⟦T769⟧](https://pypi.org/project/langchain-fxmacrodata/) |
| [⟦T246⟧](https://github.com/TheSuperColony/langchain-supercolony) | [  ⟦T770⟧](https://pypi.org/project/langchain-supercolony/) |
| [⟦T247⟧](https://github.com/lv-analytics/liquidvision-mcp/tree/main/integrations/langchain) | [  ⟦T771⟧](https://pypi.org/project/langchain-liquidvision/) |
| [⟦T248⟧](https://github.com/crossly-dev/langchain-crossly) | [  ⟦T772⟧](https://pypi.org/project/langchain-crossly/) |
| [⟦T249⟧](https://anakin.io/docs/documentation) | [  ⟦T773⟧](https://pypi.org/project/langchain-anakin/) |
| [⟦T250⟧](https://github.com/gazoy/langchain-foliant#readme) | [  ⟦T774⟧](https://pypi.org/project/langchain-foliant/) |
| [⟦T251⟧](https://github.com/aperiodic-io/langchain-aperiodic#readme) | [  ⟦T775⟧](https://pypi.org/project/langchain-aperiodic/) |
| [⟦T252⟧](https://github.com/dong7812/dompruner-py) | [  ⟦T776⟧](https://pypi.org/project/dompruner/) |
| [⟦T253⟧](https://paymos.io/docs/server-sdks) | [  ⟦T777⟧](https://pypi.org/project/paymos-langchain/) |
| [⟦T254⟧](https://docs.talordata.com/serp-api/integration/sdk-integration/how-to-set-up-talordata-with-langchain) | [  ⟦T778⟧](https://pypi.org/project/langchain-talordata/) |
| [⟦T255⟧](https://pypi.org/project/langchain-alex/) | [  ⟦T779⟧](https://pypi.org/project/langchain-alex/) |
| [⟦T256⟧](https://docs.noderings.com/docs/client-guides/langchain) | [  ⟦T780⟧](https://pypi.org/project/langchain-noderings/) |
| [⟦T257⟧](https://www.easytranscriber.com/docs/langchain) | [  ⟦T781⟧](https://pypi.org/project/langchain-easytranscriber/) |
| [⟦T258⟧](https://pypi.org/project/langchain-arche/) | [  ⟦T782⟧](https://pypi.org/project/langchain-arche/) |
| [⟦T259⟧](https://github.com/Guitarmaniac24/langchain-getabrain#readme) | [  ⟦T783⟧](https://pypi.org/project/langchain-getabrain/) |
| [⟦T260⟧](https://x402check.dev) | [  ⟦T784⟧](https://pypi.org/project/x402check-langchain/) |
| [⟦T261⟧](https://github.com/stos-technologies/agentcoin/tree/main/python/langchain-agentcoin) | [  ⟦T785⟧](https://pypi.org/project/langchain-agentkoin/) |
| [⟦T262⟧](https://github.com/econdash/econdash-python/blob/main/packages/langchain-econdash/README.md) | [  ⟦T786⟧](https://pypi.org/project/langchain-econdash/) |
| [⟦T263⟧](https://github.com/Thordata/langchain-thordata) | [  ⟦T787⟧](https://pypi.org/project/langchain-thordata/) |
| [⟦T264⟧](https://github.com/Veroq-ai/polaris-sdks/tree/main/python/langchain_polaris) | [  ⟦T788⟧](https://pypi.org/project/langchain-polaris/) |
| [⟦T265⟧](https://github.com/Conrad-sudo/langchain-erc20) | [  ⟦T789⟧](https://pypi.org/project/langchain-erc20/) |
| [⟦T266⟧](https://docs.1claw.xyz/docs/integrations/langchain) | [  ⟦T790⟧](https://pypi.org/project/langchain-1claw/) |
| [⟦T267⟧](https://github.com/CompanyStackLtd/langchain-companystack#readme) | [  ⟦T791⟧](https://pypi.org/project/langchain-companystack/) |
| [⟦T268⟧](https://github.com/thyn-ai/algenta-integrations/tree/main/python/langchain-algenta#readme) | [  ⟦T792⟧](https://pypi.org/project/langchain-algenta/) |
| [⟦T269⟧](https://urlpipe.dev/integrations/langchain) | [  ⟦T793⟧](https://pypi.org/project/langchain-urlpipe/) |
| [⟦T270⟧](https://github.com/sarj-ai/agent-tools/blob/main/docs/langchain.md) | [  ⟦T794⟧](https://pypi.org/project/sarj-agent-tools/) |
| [⟦T271⟧](https://github.com/getfloo/floo-cli/tree/main/python/langchain-floo#deploy-a-weekly-sales-dashboard) | [  ⟦T795⟧](https://pypi.org/project/langchain-floo/) || [⟦T272⟧](https://github.com/pandex-io/langchain-pandex) | [  ⟦T796⟧](https://pypi.org/project/langchain-pandex/) |
| [⟦T273⟧](https://aidress.ai) | [  ⟦T797⟧](https://pypi.org/project/langchain-aidress/) |
| [⟦T274⟧](https://pypi.org/project/langchain-swarmmemo/) | [  ⟦T798⟧](https://pypi.org/project/langchain-swarmmemo/) |
| [⟦T275⟧](https://sealkeeper.run/docs/langchain) | [  ⟦T799⟧](https://pypi.org/project/langchain-sealkeeper/) |
| [⟦T276⟧](https://github.com/arcnm/langchain-arcnm#readme) | [  ⟦T800⟧](https://pypi.org/project/langchain-arcnm/) |
| [⟦T277⟧](https://github.com/verdixapi/langchain-verdix#readme) | [  ⟦T801⟧](https://pypi.org/project/langchain-verdix/) |
| [⟦T278⟧](https://github.com/mavdol/langchain-capsule) | [  ⟦T802⟧](https://pypi.org/project/langchain-capsule/) |
| [⟦T279⟧](/oss/python/integrations/tools/tableau) | [  ⟦T803⟧](https://pypi.org/project/langchain-tableau/) |
| [⟦T280⟧](https://www.ictinnovations.com/) | [  ⟦T804⟧](https://pypi.org/project/langchain-ictfax/) |
| [⟦T281⟧](https://github.com/SitaChopra/langchain-chordian-search-api/blob/main/docs/langchain.md) | [  ⟦T805⟧](https://pypi.org/project/langchain-chordian-search-api/) |
| [⟦T282⟧](https://github.com/edtool79-collab/hirepulse-open-source#langchain-and-crewai-gateway-tools-030) | [  ⟦T806⟧](https://pypi.org/project/hirepulse-tools/) |
| [⟦T283⟧](https://github.com/axveritasprotocol/axveritas/blob/main/python/README.md) | [  ⟦T807⟧](https://pypi.org/project/axveritas/) |
| [⟦T284⟧](https://github.com/SpaceFrontiers/machinelibrary-integrations/tree/main/python/langchain-machinelibrary) | [  ⟦T808⟧](https://pypi.org/project/langchain-machinelibrary/) |
| [⟦T285⟧](https://github.com/huntapi/langchain-huntapi#readme) | [  ⟦T809⟧](https://pypi.org/project/langchain-huntapi/) |
| [⟦T286⟧](https://api.relayshield.net/developers) | [  ⟦T810⟧](https://pypi.org/project/langchain-relayshield/) |
| [⟦T287⟧](https://github.com/Filingdelta/langchain-filingdelta) | [  ⟦T811⟧](https://pypi.org/project/langchain-filingdelta/) |
| [⟦T288⟧](https://axiora.dev/docs) | [  ⟦T812⟧](https://pypi.org/project/langchain-axiora/) |
| [⟦T289⟧](https://github.com/stophydotdev/stophy/tree/main/sdk/packages/langchain) | [  ⟦T813⟧](https://pypi.org/project/langchain-stophy/) |
| [⟦T290⟧](https://www.agentrails.io/docs) | [  ⟦T814⟧](https://pypi.org/project/langchain-x402/) |
| [⟦T291⟧](https://github.com/veilleio/langchain-veille#readme) | [  ⟦T815⟧](https://pypi.org/project/langchain-veille/) |
| [⟦T292⟧](https://mnki.com/docs/integrations#frameworks) | [  ⟦T816⟧](https://pypi.org/project/langchain-mnki/) |
| [⟦T293⟧](https://nextmail.sh/docs/python/langchain) | [  ⟦T817⟧](https://pypi.org/project/langchain-nextmail/) |
| [⟦T294⟧](https://docs.scraperapi.com/) | [  ⟦T818⟧](https://pypi.org/project/langchain-scraperapi/) |
| [⟦T295⟧](https://github.com/tokportal/langchain-tokportal) | [  ⟦T819⟧](https://pypi.org/project/langchain-tokportal/) |
| [⟦T296⟧](https://reserp.ai/docs) | [  ⟦T820⟧](https://pypi.org/project/langchain-reserp/) |
| [⟦T297⟧](https://github.com/tubeagentkit/langchain-getyoutubetranscript#readme) | [  ⟦T821⟧](https://pypi.org/project/langchain-getyoutubetranscript/) |
| [⟦T298⟧](https://github.com/itulo/eu-nordic-open-data-mcp/tree/main/packages/langchain-eu-nordic-open-data) | [  ⟦T822⟧](https://pypi.org/project/langchain-eu-nordic-open-data/) |
| [⟦T299⟧](https://github.com/yogev-nimble/langchain-webrouter#readme) | [  ⟦T823⟧](https://pypi.org/project/langchain-webrouter/) |
| [⟦T300⟧](https://lyrenth.com/docs/integrations) | [  ⟦T824⟧](https://pypi.org/project/langchain-lyrenth/) |
| [⟦T301⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md#alfrescotoolkit) | [  ⟦T825⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T302⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md#documentumtoolkit) | [  ⟦T826⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T303⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md#filenetp8toolkit) | [  ⟦T827⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T304⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md#onbasetoolkit) | [  ⟦T828⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T305⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md) | [  ⟦T829⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T306⟧](https://github.com/usehumanless/integrations/tree/main/python-agent-frameworks/packages/langchain-humanless) | [  ⟦T830⟧](https://pypi.org/project/langchain-humanless/) |
| [⟦T307⟧](https://github.com/clawfetch/integrations#readme) | [  ⟦T831⟧](https://pypi.org/project/langchain-clawfetch/) |
| [⟦T308⟧](https://github.com/deploy-report/integrations/tree/main/python/langchain-deploy) | [  ⟦T832⟧](https://pypi.org/project/langchain-deploy/) |
| [⟦T309⟧](https://trucehq.com/langchain) | [  ⟦T833⟧](https://pypi.org/project/trucehq/) |
| [⟦T310⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T834⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T311⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T835⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T312⟧](https://github.com/Callin-io/callin-agents/blob/main/python-langchain/README.md) | [  ⟦T836⟧](https://pypi.org/project/langchain-callin/) |
| [⟦T313⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T837⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T314⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T838⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T315⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T839⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T316⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T840⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T317⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T841⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T318⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T842⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T319⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T843⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T320⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T844⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T321⟧](https://github.com/lachy3433/langchain-contextfetch#readme) | [  ⟦T845⟧](https://pypi.org/project/langchain-contextfetch/) |
| [⟦T322⟧](https://docs.agentql.com/home) | [  ⟦T846⟧](https://pypi.org/project/langchain-agentql/) |
| [⟦T323⟧](https://github.com/jmendozapuche/langchain-latam-synth) | [  ⟦T847⟧](https://pypi.org/project/langchain-latam-synth/) |
| [⟦T324⟧](https://github.com/video-gen/langchain-videogen#readme) | [  ⟦T848⟧](https://pypi.org/project/langchain-videogen/) |
| [⟦T325⟧](https://docs.scrapeless.com/en/integrations/langchain/) | [  ⟦T849⟧](https://pypi.org/project/langchain-scrapeless/) || [⟦T326⟧](https://docs.scrapeless.com/en/integrations/langchain/) | [  ⟦T850⟧](https://pypi.org/project/langchain-scrapeless/) |
| [⟦T327⟧](https://docs.scrapeless.com/en/integrations/langchain/) | [  ⟦T851⟧](https://pypi.org/project/langchain-scrapeless/) |
| [⟦T328⟧](https://docs.scrapeless.com/en/integrations/langchain/) | [  ⟦T852⟧](https://pypi.org/project/langchain-scrapeless/) |
| [⟦T329⟧](https://github.com/beepboop2025/langchain-financial-evidence#readme) | [  ⟦T853⟧](https://pypi.org/project/langchain-financial-evidence/) |
| [⟦T330⟧](https://pypi.org/project/langchain-groundtruth/) | [  ⟦T854⟧](https://pypi.org/project/langchain-groundtruth/) |
| [⟦T331⟧](https://www.agentfetch.dev) | [  ⟦T855⟧](https://pypi.org/project/langchain-agentfetch/) |
| [⟦T332⟧](https://yutori.com) | [  ⟦T856⟧](https://pypi.org/project/langchain-yutori/) |
| [⟦T333⟧](https://textual.tonic.ai) | [  ⟦T857⟧](https://pypi.org/project/langchain-textual/) |
| [⟦T334⟧](https://github.com/valthera/langchain-valthera) | [  ⟦T858⟧](https://pypi.org/project/langchain-valthera/) |
| [⟦T335⟧](https://github.com/pastdotdev/langchain-pastdotdev#use-pastdev-as-agent-tools) | [  ⟦T859⟧](https://pypi.org/project/langchain-pastdotdev/) |
| [⟦T336⟧](https://github.com/vectara/langchain-vectara) | [  ⟦T860⟧](https://pypi.org/project/langchain-vectara/) |
| [⟦T337⟧](https://webextract.dev/docs/langchain) | [  ⟦T861⟧](https://pypi.org/project/langchain-webextract/) |
| [⟦T338⟧](https://www.xpoz.ai/docs) | [  ⟦T862⟧](https://pypi.org/project/langchain-xpoz/) |
| [⟦T339⟧](https://pypi.org/project/langchain-surgemesh/) | [  ⟦T863⟧](https://pypi.org/project/langchain-surgemesh/) |
| [⟦T340⟧](https://alphai.io/developers#langchain) | [  ⟦T864⟧](https://pypi.org/project/langchain-alphai/) |
| [⟦T341⟧](https://alphai.io/developers#langchain) | [  ⟦T865⟧](https://pypi.org/project/langchain-alphai/) |
| [⟦T342⟧](https://alphai.io/developers#langchain) | [  ⟦T866⟧](https://pypi.org/project/langchain-alphai/) |
| [⟦T343⟧](https://alphai.io/developers#langchain) | [  ⟦T867⟧](https://pypi.org/project/langchain-alphai/) |
| [⟦T344⟧](https://channel3.ai/docs/langchain) | [  ⟦T868⟧](https://pypi.org/project/langchain-channel3/) |
| [⟦T345⟧](https://github.com/getanyapi-com/integrations/tree/main/langchain-anyapi) | [  ⟦T869⟧](https://pypi.org/project/langchain-anyapi/) |
| [⟦T346⟧](https://github.com/pgalyen1987/NodeProxy/tree/main/integrations) | [  ⟦T870⟧](https://pypi.org/project/nodeproxy-tools/) |
| [⟦T347⟧](https://github.com/Amitgb14/langchain_jenkins) | [  ⟦T871⟧](https://pypi.org/project/langchain-jenkins/) |
| [⟦T348⟧](https://github.com/tinyfish-io/tinyfish-web-agent-integrations/tree/main/langchain#readme) | [  ⟦T872⟧](https://pypi.org/project/langchain-tinyfish/) |
| [⟦T349⟧](https://github.com/plivo-dev/langchain-plivo-tools) | [  ⟦T873⟧](https://pypi.org/project/langchain-plivo-tools/) |
| [⟦T350⟧](https://github.com/datumline/datumline-agent-guard#langchain) | [  ⟦T874⟧](https://pypi.org/project/datumline-agent-guard/) |
| [⟦T351⟧](https://mesharc.dev/docs/langchain) | [  ⟦T875⟧](https://pypi.org/project/langchain-mesharc/) |
| [⟦T352⟧](https://mesharc.dev/docs/langchain) | [  ⟦T876⟧](https://pypi.org/project/langchain-mesharc/) |
| [⟦T353⟧](https://aigifmaker.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T877⟧](https://pypi.org/project/langchain-aigifmaker/) |
| [⟦T354⟧](https://socialscrape.dev/docs/langchain) | [  ⟦T878⟧](https://pypi.org/project/langchain-socialscrape/) |
| [⟦T355⟧](https://serpapi.github.io/serpapi-search-tools-python/docs/sdk-examples/langchain.html) | [  ⟦T879⟧](https://pypi.org/project/serpapi-search-tools/) |
| [⟦T356⟧](https://github.com/twittrapi/langchain-twittrapi#readme) | [  ⟦T880⟧](https://pypi.org/project/langchain-twittrapi/) |
| [⟦T357⟧](https://github.com/automdev/langchain-autom#readme) | [  ⟦T881⟧](https://pypi.org/project/langchain-autom/) |
| [⟦T358⟧](https://github.com/cyberwareX/langchain-cyberwarex#readme) | [  ⟦T882⟧](https://pypi.org/project/langchain-cyberwarex/) |
| [⟦T359⟧](https://docs.opengradient.ai/) | [  ⟦T883⟧](https://pypi.org/project/langchain-opengradient/) |
| [⟦T360⟧](https://www.search1api.com/docs/integrations/langchain) | [  ⟦T884⟧](https://pypi.org/project/search1api-langchain/) |
| [⟦T361⟧](https://gandr.ai/docs) | [  ⟦T885⟧](https://pypi.org/project/gandr-langchain/) |
| [⟦T362⟧](https://github.com/reachdog/langchain-reachdog/tree/main/libs/reachdog) | [  ⟦T886⟧](https://pypi.org/project/langchain-reachdog/) |
| [⟦T363⟧](https://docs.lakesail.com/sail/latest/guide/integrations/langchain.html) | [  ⟦T887⟧](https://pypi.org/project/langchain-sail/) |
| [⟦T364⟧](https://github.com/User0856/snaprender-integrations/tree/main/langchain) | [  ⟦T888⟧](https://pypi.org/project/langchain-snaprender/) |
| [⟦T365⟧](https://blueping.dev/integrations/langchain) | [  ⟦T889⟧](https://pypi.org/project/langchain-blueping/) |
| [⟦T366⟧](https://crawleo.dev/integrations/langchain) | [  ⟦T890⟧](https://pypi.org/project/langchain-crawleo/) |
| [⟦T367⟧](https://crawleo.dev/integrations/langchain) | [  ⟦T891⟧](https://pypi.org/project/langchain-crawleo/) |
| [⟦T368⟧](https://proxyclaw.ai/docs) | [  ⟦T892⟧](https://pypi.org/project/langchain-proxyclaw/) |
| [⟦T369⟧](https://paysafe-agent.com) | [  ⟦T893⟧](https://pypi.org/project/langchain-paysafe/) |
| [⟦T370⟧](https://github.com/piloterr/langchain-piloterr#readme) | [  ⟦T894⟧](https://pypi.org/project/langchain-piloterr/) |
| [⟦T371⟧](https://lanerouter.com/docs#langchain) | [  ⟦T895⟧](https://pypi.org/project/langchain-lanerouter/) |
| [⟦T372⟧](https://github.com/Bosco-Labs/bosco-labs-data/tree/main/langchain-bosco) | [  ⟦T896⟧](https://pypi.org/project/langchain-bosco/) |
| [⟦T373⟧](https://github.com/fastaf-co/fastaf-integrations/tree/main/langchain-fastaf) | [  ⟦T897⟧](https://pypi.org/project/langchain-fastaf/) |
| [⟦T374⟧](https://github.com/e7217/langchain-naver-community) | [  ⟦T898⟧](https://pypi.org/project/langchain-naver-community/) |
| [⟦T375⟧](https://sofya.co/docs/langchain) | [  ⟦T899⟧](https://pypi.org/project/langchain-sofya/) |
| [⟦T376⟧](https://docs.gainflow.ai/sdks/langchain) | [  ⟦T900⟧](https://pypi.org/project/langchain-gainflow/) |
| [⟦T377⟧](https://docs.sidclaw.com/docs/integrations/langchain) | [  ⟦T901⟧](https://pypi.org/project/langchain-sidclaw/) |
| [⟦T378⟧](https://github.com/stardog-union/stardog-langchain) | [  ⟦T902⟧](https://pypi.org/project/langchain-stardog/) |
| [⟦T379⟧](https://tokenusage.dev/langchain) | [  ⟦T903⟧](https://pypi.org/project/langchain-tokenusage-dev/) || [⟦T380⟧](https://platform.iflow.cn/) | [  ⟦T904⟧](https://pypi.org/project/iflow-search-langchain/) |
| [⟦T381⟧](https://kerq.dev/docs) | [  ⟦T905⟧](https://pypi.org/project/langchain-kerq/) |
| [⟦T382⟧](https://lumify.ai/docs/ai) | [  ⟦T906⟧](https://pypi.org/project/langchain-lumify/) |
| [⟦T383⟧](https://pypi.org/project/langchain-rustchain-tools/) | [  ⟦T907⟧](https://pypi.org/project/langchain-rustchain-tools/) |
| [⟦T384⟧](https://github.com/outcrawlai/langchain-outcrawl#readme) | [  ⟦T908⟧](https://pypi.org/project/langchain-outcrawl/) |
| [⟦T385⟧](https://precleared.dev/docs/langchain) | [  ⟦T909⟧](https://pypi.org/project/precleared/) |
| [⟦T386⟧](https://reefapi.com/docs/langchain) | [  ⟦T910⟧](https://pypi.org/project/langchain-reefapi/) |
| [⟦T387⟧](https://github.com/Conrad-sudo/langchain-erc8004) | [  ⟦T911⟧](https://pypi.org/project/langchain-erc8004/) |
| [⟦T388⟧](https://docs.igpt.ai/docs/sdks/langchain#igpt-ask) | [  ⟦T912⟧](https://pypi.org/project/langchain-igpt/) |
| [⟦T389⟧](https://docs.igpt.ai/docs/sdks/langchain#igpt-search) | [  ⟦T913⟧](https://pypi.org/project/langchain-igpt/) |
| [⟦T390⟧](https://github.com/octogen-ai/octogen-dev/tree/main/integrations/langchain#readme) | [  ⟦T914⟧](https://pypi.org/project/langchain-storerouter/) |
| [⟦T391⟧](https://github.com/AgenticEmail/langchain-agenticemail) | [  ⟦T915⟧](https://pypi.org/project/langchain-agenticemail/) |
| [⟦T392⟧](https://github.com/Jona1245/agentdatahub-python#readme) | [  ⟦T916⟧](https://pypi.org/project/agentdatahub/) |
| [⟦T393⟧](https://github.com/etfiq/etfiq-connectors/tree/main/langchain-etfiq) | [  ⟦T917⟧](https://pypi.org/project/langchain-etfiq/) |
| [⟦T394⟧](https://github.com/meetdewey/langchain-dewey) | [  ⟦T918⟧](https://pypi.org/project/langchain-dewey/) |
| [⟦T395⟧](https://instanode.dev/docs) | [  ⟦T919⟧](https://pypi.org/project/langchain-instanode/) |
| [⟦T396⟧](https://github.com/fodda-ai/langchain-fodda#readme) | [  ⟦T920⟧](https://pypi.org/project/langchain-fodda/) |
| [⟦T397⟧](https://popnow.ai/docs/langchain) | [  ⟦T921⟧](https://pypi.org/project/langchain-popnow/) |
| [⟦T398⟧](https://docs.agentmail.to/welcome) | [  ⟦T922⟧](https://pypi.org/project/langchain-agentmail/) |
| [⟦T399⟧](https://docs.webz.io/docs/webz/news-search-api-mcp) | [  ⟦T923⟧](https://pypi.org/project/langchain-webz/) |
| [⟦T400⟧](https://github.com/yumaheymans/langchain-carejobs#readme) | [  ⟦T924⟧](https://pypi.org/project/langchain-carejobs/) |
| [⟦T401⟧](https://hyperresearch.ai/docs/answers/langchain) | [  ⟦T925⟧](https://pypi.org/project/langchain-hyperresearch/) |
| [⟦T402⟧](https://bhived.ai/docs/integrations/langchain) | [  ⟦T926⟧](https://pypi.org/project/langchain-bhived/) |
| [⟦T403⟧](https://docs.ipay.sh) | [  ⟦T927⟧](https://pypi.org/project/langchain-pr402/) |
| [⟦T404⟧](https://github.com/CHANGCHINFU/langchain-truthbear) | [  ⟦T928⟧](https://pypi.org/project/langchain-truthbear/) |
| [⟦T405⟧](https://github.com/CHANGCHINFU/langchain-truthbear) | [  ⟦T929⟧](https://pypi.org/project/langchain-truthbear/) |
| [⟦T406⟧](https://github.com/CHANGCHINFU/langchain-truthbear) | [  ⟦T930⟧](https://pypi.org/project/langchain-truthbear/) |
| [⟦T407⟧](https://github.com/CHANGCHINFU/langchain-truthbear) | [  ⟦T931⟧](https://pypi.org/project/langchain-truthbear/) |
| [⟦T408⟧](https://github.com/makash/feedmyagent-skill/tree/main/integrations/langchain) | [  ⟦T932⟧](https://pypi.org/project/langchain-feedmyagent/) |
| [⟦T409⟧](https://github.com/lucagiftzek/langchain-job-opportunities-api) | [  ⟦T933⟧](https://pypi.org/project/langchain-job-opportunities-api/) |
| [⟦T410⟧](https://preclick.ai/) | [  ⟦T934⟧](https://pypi.org/project/langchain-urlcheck/) |
| [⟦T411⟧](https://docs.geekflare.com/integrations/langchain) | [  ⟦T935⟧](https://pypi.org/project/langchain-geekflare/) |
| [⟦T412⟧](https://pypi.org/project/ddg-langchain/) | [  ⟦T936⟧](https://pypi.org/project/ddg-langchain/) |
| [⟦T413⟧](https://emaki.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T937⟧](https://pypi.org/project/langchain-emaki/) |
| [⟦T414⟧](https://github.com/Sandeep85Das/langchain-frame) | [  ⟦T938⟧](https://pypi.org/project/langchain-frame/) |
| [⟦T415⟧](https://veida.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T939⟧](https://pypi.org/project/langchain-veida/) |
| [⟦T416⟧](https://bowmark.ai/docs/langchain) | [  ⟦T940⟧](https://pypi.org/project/langchain-bowmark/) |
| [⟦T417⟧](https://kavel.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T941⟧](https://pypi.org/project/langchain-kavel/) |
| [⟦T418⟧](https://github.com/tilotech/tilores-langchain) | [  ⟦T942⟧](https://pypi.org/project/tilores-langchain/) |
| [⟦T419⟧](https://scrape.ly/docs/langchain) | [  ⟦T943⟧](https://pypi.org/project/langchain-scrapely/) |
| [⟦T420⟧](https://coworkingview.com/en/mcp) | [  ⟦T944⟧](https://pypi.org/project/langchain-coworkingview/) |
| [⟦T421⟧](https://pypi.org/project/langchain-gaip/) | [  ⟦T945⟧](https://pypi.org/project/langchain-gaip/) |
| [⟦T422⟧](https://docs.gnews.io/langchain) | [  ⟦T946⟧](https://pypi.org/project/langchain-gnews/) |
| [⟦T423⟧](https://docs.gnews.io/langchain) | [  ⟦T947⟧](https://pypi.org/project/langchain-gnews/) |
| [⟦T424⟧](https://github.com/tanvoai/langchain-tanvo#readme) | [  ⟦T948⟧](https://pypi.org/project/langchain-tanvo/) |
| [⟦T425⟧](https://docs.agentphone.ai/welcome) | [  ⟦T949⟧](https://pypi.org/project/langchain-agentphone/) |
| [⟦T426⟧](https://pypi.org/project/langchain-hugging-bay/0.1.0/) | [  ⟦T950⟧](https://pypi.org/project/langchain-hugging-bay/) |
| [⟦T427⟧](https://useagentgate.com/docs) | [  ⟦T951⟧](https://pypi.org/project/langchain-agentgate/) |
| [⟦T428⟧](https://graciousquotes.com/developers/langchain/) | [  ⟦T952⟧](https://pypi.org/project/langchain-graciousquotes/) |
| [⟦T429⟧](https://docs.upload-post.com/guides/langchain) | [  ⟦T953⟧](https://pypi.org/project/langchain-upload-post/) |
| [⟦T430⟧](https://www.ictcontact.com) | [  ⟦T954⟧](https://pypi.org/project/langchain-ictcontact/) |
| [⟦T431⟧](https://quanticdata.io/docs/) | [  ⟦T955⟧](https://pypi.org/project/langchain-quanticdata/) |
| [⟦T432⟧](https://github.com/witanmarkets/langchain-witan#readme) | [  ⟦T956⟧](https://pypi.org/project/langchain-witan/) |
| [⟦T433⟧](https://tablejourney.com/agents/#langchain) | [  ⟦T957⟧](https://pypi.org/project/langchain-tablejourney/) || [⟦T434⟧](https://ceki.me) | [  ⟦T958⟧](https://pypi.org/project/langchain-ceki/) |
| [⟦T435⟧](https://github.com/Keirolabs-API/langchain-keiro) | [  ⟦T959⟧](https://pypi.org/project/langchain-keiro/) |
| [⟦T436⟧](https://proxmint.com/docs/langchain) | [  ⟦T960⟧](https://pypi.org/project/langchain-proxmint/) |
| [⟦T437⟧](https://www.clawmessenger.com/blog/langchain-imessage-integration) | [  ⟦T961⟧](https://pypi.org/project/langchain-claw-messenger/) |
| [⟦T438⟧](https://github.com/ilovevideoeditor/langchain-ilovevideoeditor) | [  ⟦T962⟧](https://pypi.org/project/langchain-ilovevideoeditor/) |
| [⟦T439⟧](https://muapi.ai/docs/introduction) | [  ⟦T963⟧](https://pypi.org/project/muapi-langchain/) |
| [⟦T440⟧](https://pinkwallet.com/agentic/connect/langchain/) | [  ⟦T964⟧](https://pypi.org/project/langchain-pink/) ​​|
| [⟦T441⟧](https://w2a-protocol.org/) | [  ⟦T965⟧](https://pypi.org/project/langchain-w2a/) |
| [⟦T442⟧](https://asyntai.com/documentation/integrations/langchain/) | [  ⟦T966⟧](https://pypi.org/project/langchain-asyntai/) |
| [⟦T443⟧](https://github.com/Layrcake-dev/langchain-layrcake#readme) | [  ⟦T967⟧](https://pypi.org/project/langchain-layrcake/) |
| [⟦T444⟧](https://docs.agentline.cloud/introduction) | [  ⟦T968⟧](https://pypi.org/project/langchain-agentline/) |
| [⟦T445⟧](https://synoppy.com/docs) | [  ⟦T969⟧](https://pypi.org/project/langchain-synoppy/) |
| [⟦T446⟧](https://github.com/aproxpay/langchain-aproxpay) | [  ⟦T970⟧](https://pypi.org/project/langchain-aproxpay/) |
| [⟦T447⟧](https://goodsender.com/docs) | [  ⟦T971⟧](https://pypi.org/project/langchain-goodsender/) |
| [⟦T448⟧](https://bidda.com/developers) | [  ⟦T972⟧](https://pypi.org/project/langchain-bidda/) |
| [⟦T449⟧](https://clearsigned.com/integrations#langchain) | [  ⟦T973⟧](https://pypi.org/project/langchain-clearsigned/) |
| [⟦T450⟧](https://docs.context.dev) | [  ⟦T974⟧](https://pypi.org/project/langchain-context/) |
| [⟦T451⟧](https://github.com/drasi-project/langchain-drasi) | [  ⟦T975⟧](https://pypi.org/project/langchain-drasi/) |
| [⟦T452⟧](https://github.com/fidacy/fidacy-open) | [  ⟦T976⟧](https://pypi.org/project/langchain-fidacy/) |
| [⟦T453⟧](https://github.com/nozomio-labs/nia-langchain) | [  ⟦T977⟧](https://pypi.org/project/langchain-nia/) |
| [⟦T454⟧](https://github.com/ProxyHatCom/langchain-proxyhat#readme) | [  ⟦T978⟧](https://pypi.org/project/langchain-proxyhat/) |
| [⟦T455⟧](https://github.com/auscahq/ausca/tree/main/python/langchain-ausca) | [  ⟦T979⟧](https://pypi.org/project/langchain-ausca/) |
| [⟦T456⟧](https://docs.blindfold.dev) | [  ⟦T980⟧](https://pypi.org/project/langchain-blindfold/) |
| [⟦T457⟧](/oss/python/integrations/tools/privy) | [  ⟦T981⟧](https://pypi.org/project/langchain-privy/) |
| [⟦T458⟧](https://docs.delegare.dev/introduction) | [  ⟦T982⟧](https://pypi.org/project/langchain-delegare/) |
| [⟦T459⟧](https://ictpbx.com) | [  ⟦T983⟧](https://pypi.org/project/langchain-ictpbx/) |
| [⟦T460⟧](https://github.com/synapsoft-DA/langchain-synapsoft) | [  ⟦T984⟧](https://pypi.org/project/langchain-synapsoft/) |
| [⟦T461⟧](https://github.com/Toloka/tendem-mcp/tree/main/integrations/langchain-tendem#readme) | [  ⟦T985⟧](https://pypi.org/project/langchain-tendem/) |
| [⟦T462⟧](https://unirateapi.com) | [  ⟦T986⟧](https://pypi.org/project/langchain-unirate/) |
| [⟦T463⟧](https://ai-identity.co/docs) | [  ⟦T987⟧](https://pypi.org/project/langchain-ai-identity/) |
| [⟦T464⟧](https://docs.bodo.ai/) | [  ⟦T988⟧](https://pypi.org/project/langchain-bodo/) |
| [⟦T465⟧](https://www.ictlms.net) | [  ⟦T989⟧](https://pypi.org/project/langchain-ictexam/) |
| [⟦T466⟧](https://simplepages.ai/mcp) | [  ⟦T990⟧](https://pypi.org/project/langchain-simplepages/) |
| [⟦T467⟧](https://www.football-charts.com/developers) | [  ⟦T991⟧](https://pypi.org/project/langchain-footballcharts/) |
| [⟦T468⟧](https://github.com/flipcoin-fun/flipcoin-langchain) | [  ⟦T992⟧](https://pypi.org/project/langchain-flipcoin/) |
| [⟦T469⟧](https://signatrust.net/docs/api) | [  ⟦T993⟧](https://pypi.org/project/langchain-signatrust/) |
| [⟦T470⟧](https://github.com/JosejuX/rapidapi-metadata-extractor/tree/main/langchain-webmetadata-extractor) | [  ⟦T994⟧](https://pypi.org/project/langchain-webmetadata-extractor/) |
| [⟦T471⟧](https://github.com/JosejuX/rapidapi-metadata-extractor/tree/main/langchain-webmetadata-extractor) | [  ⟦T995⟧](https://pypi.org/project/langchain-webmetadata-extractor/) |
| [⟦T472⟧](https://github.com/JosejuX/rapidapi-metadata-extractor/tree/main/langchain-webmetadata-extractor) | [  ⟦T996⟧](https://pypi.org/project/langchain-webmetadata-extractor/) |
| [⟦T473⟧](https://github.com/JosejuX/rapidapi-metadata-extractor/tree/main/langchain-webmetadata-extractor) | [  ⟦T997⟧](https://pypi.org/project/langchain-webmetadata-extractor/) |
| [⟦T474⟧](https://sibfly.com) | [  ⟦T998⟧](https://pypi.org/project/langchain-sibfly/) |
| [⟦T475⟧](https://www.searchapi.io/docs/google) | [  ⟦T999⟧](https://pypi.org/project/langchain-searchapi/) |
| [⟦T476⟧](https://docs.magichour.ai) | [  ⟦T1000⟧](https://pypi.org/project/langchain-magic-hour/) |
| [⟦T477⟧](https://docs.camb.ai/introduction) | [  ⟦T1001⟧](https://pypi.org/project/langchain-camb/) |
| [⟦T478⟧](/oss/python/integrations/tools/unstructured_transform) | [  ⟦T1002⟧](https://pypi.org/project/langchain-unstructured-transform/) |
| [⟦T479⟧](https://agentsvc.io/docs/langchain) | [  ⟦T1003⟧](https://pypi.org/project/agentsvc/) |
| [⟦T480⟧](https://toolstem.com) | [  ⟦T1004⟧](https://pypi.org/project/langchain-toolstem/) |
| [⟦T481⟧](https://verifly.email/docs) | [  ⟦T1005⟧](https://pypi.org/project/langchain-verifly/) |
| [⟦T482⟧](https://docs.scrapeit.io/products/ai-frameworks#langchain) | [  ⟦T1006⟧](https://pypi.org/project/langchain-scrapeit/) |
| [⟦T483⟧](https://github.com/filmstills/langchain-filmstills) | [  ⟦T1007⟧](https://pypi.org/project/langchain-filmstills/) |
| [⟦T484⟧](https://pinheat.com/docs/langchain) | [  ⟦T1008⟧](https://pypi.org/project/langchain-pinheat/) |
| [⟦T485⟧](https://converter.studio/developers) | [  ⟦T1009⟧](https://pypi.org/project/langchain-converter-studio/) |
| [⟦T486⟧](https://pypi.org/project/serpent-langchain/) | [  ⟦T1010⟧](https://pypi.org/project/serpent-langchain/) |
| [⟦T487⟧](https://github.com/Minns-ai/langgraph-minnsdb#readme) | [  ⟦T1011⟧](https://pypi.org/project/langgraph-minnsdb/) || [⟦T488⟧](https://github.com/cognitive-emergence/prooftask-integrations/tree/main/langchain) | [  ⟦T1012⟧](https://pypi.org/project/langchain-prooftask/) |
| [⟦T489⟧](https://runearc.com/integrations/langchain) | [  ⟦T1013⟧](https://pypi.org/project/langchain-runearc/) |
| [⟦T490⟧](https://github.com/srezai-team/srezai-integrations/tree/main/packages/langchain-srezai) | [  ⟦T1014⟧](https://pypi.org/project/langchain-srezai/) |
| [⟦T491⟧](https://tempguru.co/ai-agents) | [  ⟦T1015⟧](https://pypi.org/project/tempguru/) |
| [⟦T492⟧](https://hlido.eu/docs/) | [  ⟦T1016⟧](https://pypi.org/project/hlido-trust/) |
| [⟦T493⟧](https://github.com/Vovala14/CAEL/tree/codex/agent-provenance/examples/agent_provenance) | [  ⟦T1017⟧](https://pypi.org/project/cael-provenance-bridge/) |
| [⟦T494⟧](https://ampost.io/docs/tools/langchain) | [  ⟦T1018⟧](https://pypi.org/project/langchain-ampost/) |
| [⟦T495⟧](https://docs.maqpna.com/sdk/framework-adapters/#langchain) | [  ⟦T1019⟧](https://pypi.org/project/kosa8-maqpna/) |
| [⟦T496⟧](https://pypi.org/project/langchain-ignav/) | [  ⟦T1020⟧](https://pypi.org/project/langchain-ignav/) |
| [⟦T497⟧](https://docs.seltz.ai/integrations/langchain?utm_source=langchain\&utm_medium=integration\&utm_campaign=marketplace) | [  ⟦T1021⟧](https://pypi.org/project/langchain-seltz/) |
| [⟦T498⟧](https://pdfcog.com/docs/python/) | [  ⟦T1022⟧](https://pypi.org/project/pdfcog/) |
| [⟦T499⟧](https://github.com/tribunl/langchain-tribunl) | [  ⟦T1023⟧](https://pypi.org/project/langchain-tribunl/) |
| [⟦T500⟧](https://github.com/dautonb/langchain-rdx#readme) | [  ⟦T1024⟧](https://pypi.org/project/langchain-rdx/) |
| [⟦T501⟧](https://www.86hc.com/en/insights/hong-kong-company-search-mcp-api-claude-cursor-integration-guide#sec-mcp-langchain) | [  ⟦T1025⟧](https://pypi.org/project/langchain-86hc/) |
| [⟦T502⟧](https://github.com/WonderInventions/roam-plugins/tree/main/langchain#readme) | [  ⟦T1026⟧](https://pypi.org/project/langchain-roamhq/) |
| [⟦T503⟧](https://github.com/jjingofarouk/opicalc-api-examples/tree/main/langchain-llamaindex/packages/langchain-opicalc) | [  ⟦T1027⟧](https://pypi.org/project/langchain-opicalc/) |
| [⟦T504⟧](https://github.com/voicehue/langchain-voicehue#readme) | [  ⟦T1028⟧](https://pypi.org/project/langchain-voicehue/) |
| [⟦T505⟧](https://imgtocad.com/docs/langchain) | [  ⟦T1029⟧](https://pypi.org/project/langchain-imgtocad/) |
| [⟦T506⟧](https://github.com/scoutwyze-max/scoutwyze-compute/blob/main/examples/README.md) | [  ⟦T1030⟧](https://pypi.org/project/scoutwyze-compute/) |
| [⟦T507⟧](https://halfdesk.io/docs/integrations/langchain) | [  ⟦T1031⟧](https://pypi.org/project/langchain-halfdesk/) |
| [⟦T508⟧](https://github.com/con-scribe/penny-press-mcp/blob/main/litwit-client/README.md) | [  ⟦T1032⟧](https://pypi.org/project/litwit/) |
| [⟦T509⟧](https://pypi.org/project/searchfragments/) | [  ⟦T1033⟧](https://pypi.org/project/searchfragments/) |
| [⟦T510⟧](https://github.com/tolga-boop/langchain-odile-gate#readme) | [  ⟦T1034⟧](https://pypi.org/project/langchain-odile-gate/) |
| [⟦T511⟧](https://github.com/founden-bot/peoplesearch-python/tree/main/integrations/langchain-peoplesearch) | [  ⟦T1035⟧](https://pypi.org/project/langchain-peoplesearch/) |
| [⟦T512⟧](https://github.com/ltrix07/langchain-jobsweep) | [  ⟦T1036⟧](https://pypi.org/project/langchain-jobsweep/) |
| [⟦T513⟧](https://docs.hashlock.markets/) | [  ⟦T1037⟧](https://pypi.org/project/langchain-hashlock/) |
| [⟦T514⟧](https://github.com/Mart-API/langchain-mart#readme) | [  ⟦T1038⟧](https://pypi.org/project/langchain-mart/) |
| [⟦T515⟧](https://agentlair.dev/docs) |不适用 |
| [⟦T516⟧](https://github.com/zmh1995789/langchain-agentmarts) |不适用 |
| [⟦T517⟧](https://github.com/altahq/langchain-alta#readme) |不适用 |
| [⟦T518⟧](https://browserless.io) |不适用 |
| [⟦T519⟧](https://github.com/smart-sites/langchain-grades#readme) |不适用 |
| [⟦T520⟧](https://huangtingflux.com/integrations/langchain) |不适用 |
| [⟦T521⟧](https://github.com/KaiCalls/kaicalls-python/tree/main/langchain-kaicalls#readme) |不适用 |
| [⟦T522⟧](https://github.com/maxaeo/langchain-maxaeo#readme) |不适用 |
| [⟦T523⟧](https://github.com/b-gutman/nohumans-python#readme) |不适用 |
| [⟦T524⟧](https://github.com/beast-gif/langchain-pattern) |不适用 |
| [⟦T525⟧](https://github.com/pipeworx-io/langchain-pipeworx#readme) |不适用 |
| [⟦T526⟧](/oss/python/integrations/tools/stagehand) |不适用 |
| [⟦T527⟧](https://github.com/trustscoreagent/trustscoreagent/tree/main/integrations/langchain-trustscoreagent#readme) |不适用 |

> [!注意]
>
> 如果您想贡献集成，请参阅[Contributing integrations](/oss/python/contributing#add-a-new-integration)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/tools/index.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。