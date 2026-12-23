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
| [Simplepages Toolkit](https://simplepages.ai/mcp) |提供免费层（草稿页），使用 [paid plans](https://simplepages.ai/pricing) 进行发布 |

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

## 所有工具和工具包|整合|下载 |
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
| [⟦T25⟧](https://docs.webrouter.net/integrations#langchain) | [  ⟦T549⟧](https://pypi.org/project/webrouter/) |
| [⟦T26⟧](/oss/python/integrations/tools/exa_search) | [  ⟦T550⟧](https://pypi.org/project/langchain-exa/) |
| [⟦T27⟧](/oss/python/integrations/tools/azure_dynamic_sessions) | [  ⟦T551⟧](https://pypi.org/project/langchain-azure-dynamic-sessions/) |
| [⟦T28⟧](/oss/python/integrations/tools/upstage_groundedness_check) | [  ⟦T552⟧](https://pypi.org/project/langchain-upstage/) |
| [⟦T29⟧](https://docs.apify.com/integrations/langchain) | [  ⟦T553⟧](https://pypi.org/project/langchain-apify/) |
| [⟦T30⟧](https://docs.scalekit.com/agentkit/quickstart/) | [  ⟦T554⟧](https://pypi.org/project/scalekit-sdk-python/) |
| [⟦T31⟧](https://madeonsol.com/api-docs) | [  ⟦T555⟧](https://pypi.org/project/madeonsol-x402/) |
| [⟦T32⟧](/oss/python/integrations/tools/parallel_extract) | [  ⟦T556⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T33⟧](/oss/python/integrations/tools/parallel_findall) | [  ⟦T557⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T34⟧](/oss/python/integrations/tools/parallel_monitor) | [  ⟦T558⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T35⟧](/oss/python/integrations/tools/parallel_search) | [  ⟦T559⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T36⟧](/oss/python/integrations/tools/parallel_task) | [  ⟦T560⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T37⟧](https://socialtap.dev/docs/sdks/python/?ref=oss-langchain#tools-for-ai-agents) | [  ⟦T561⟧](https://pypi.org/project/socialtap/) |
| [⟦T38⟧](https://wikivectors.com/docs/frameworks#python-agent-tools) | [  ⟦T562⟧](https://pypi.org/project/wikivectors/) |
| [⟦T39⟧](https://github.com/Conrad-sudo/langchain-uniswap-v2) | [  ⟦T563⟧](https://pypi.org/project/langchain-uniswap-v2/) |
| [⟦T40⟧](https://docs.getsemantica.ai/integrations/langchain) | [  ⟦T564⟧](https://pypi.org/project/semantica/) |
| [⟦T41⟧](https://docs.getsemantica.ai/integrations/langchain) | [  ⟦T565⟧](https://pypi.org/project/semantica/) |
| [⟦T42⟧](https://docs.lobstr.io/langchain) | [  ⟦T566⟧](https://pypi.org/project/lobstrio/) |
| [⟦T43⟧](https://github.com/A79-ai/ampup-memory/tree/main/clients/sdk/python#langchain-retriever-and-tools) | [  ⟦T567⟧](https://pypi.org/project/ampup-memory/) |
| [⟦T44⟧](https://github.com/skynetcmd/m3-memory/blob/main/docs/integrations/LANGCHAIN.md) | [  ⟦T568⟧](https://pypi.org/project/m3-memory/) |
| [⟦T45⟧](https://github.com/memgraph/langchain-memgraph) | [  ⟦T569⟧](https://pypi.org/project/langchain-memgraph/) |
| [⟦T46⟧](https://adeu.ai) | [  ⟦T570⟧](https://pypi.org/project/langchain-adeu/) |
| [⟦T47⟧](https://pypi.org/project/langchain-compass/) | [  ⟦T571⟧](https://pypi.org/project/langchain-compass/) |
| [⟦T48⟧](https://github.com/emmanuelorta/crawlcheck-core/tree/main/sdk-python#langchain-and-llamaindex-1100) | [  ⟦T572⟧](https://pypi.org/project/crawlcheck/) |
| [⟦T49⟧](/oss/python/integrations/tools/mcp_toolbox) | [  ⟦T573⟧](https://pypi.org/project/toolbox-langchain/) |
| [⟦T50⟧](https://github.com/Shikenso-Analytics/langchain-taiga) | [  ⟦T574⟧](https://pypi.org/project/langchain-taiga/) |
| [⟦T51⟧](https://docs.firecrawl.dev) | [  ⟦T575⟧](https://pypi.org/project/langchain-firecrawl/) |
| [⟦T52⟧](https://docs.shinapi.com/integrations/langchain/) | [  ⟦T576⟧](https://pypi.org/project/langchain-shinapi/) |
| [⟦T53⟧](/oss/python/integrations/tools/stripe) | [  ⟦T577⟧](https://pypi.org/project/stripe-agent-toolkit/) |
| [⟦T54⟧](https://dev.writer.com/home/introduction) | [  ⟦T578⟧](https://pypi.org/project/langchain-writer/) |
| [⟦T55⟧](https://plimsollmark.github.io/plimsoll/integrations/langchain/index.html) | [  ⟦T579⟧](https://pypi.org/project/langchain-plimsoll/) || [⟦T56⟧](https://github.com/AgentCoffeeBreak/agentcoffeebreak-plugin/blob/main/templates/langchain-agent-with-waiting/README.md) | [  ⟦T580⟧](https://pypi.org/project/langchain-agentcoffeebreak/) |
| [⟦T57⟧](https://github.com/steadyscrape/call402-wrappers) | [  ⟦T581⟧](https://pypi.org/project/langchain-call402/) |
| [⟦T58⟧](https://cloro.dev/docs/) | [  ⟦T582⟧](https://pypi.org/project/langchain-cloro/) |
| [⟦T59⟧](https://github.com/dnsdoctor/langchain-dnsdoctor) | [  ⟦T583⟧](https://pypi.org/project/langchain-dnsdoctor/) |
| [⟦T60⟧](/oss/python/integrations/tools/google_drive) | [  ⟦T584⟧](https://pypi.org/project/langchain-googledrive/) |
| [⟦T61⟧](https://docs.hindsight.vectorize.io/sdks/integrations/langgraph) | [  ⟦T585⟧](https://pypi.org/project/hindsight-langgraph/) |
| [⟦T62⟧](https://docs.memoryrouter.ai/langchain) | [  ⟦T586⟧](https://pypi.org/project/langchain-memoryrouter/) |
| [⟦T63⟧](https://github.com/tolga-boop/langchain-odile#readme) | [  ⟦T587⟧](https://pypi.org/project/langchain-odile/) |
| [⟦T64⟧](https://scavio.dev/docs/langchain) | [  ⟦T588⟧](https://pypi.org/project/langchain-scavio/) |
| [⟦T65⟧](https://specstream.ai/docs/langchain) | [  ⟦T589⟧](https://pypi.org/project/langchain-specstream/) |
| [⟦T66⟧](https://specstream.ai/docs/langchain) | [  ⟦T590⟧](https://pypi.org/project/langchain-specstream/) |
| [⟦T67⟧](https://docs.atomicmail.ai/langchain) | [  ⟦T591⟧](https://pypi.org/project/langchain-atomicmail/) |
| [⟦T68⟧](https://docs.brightdata.com/integrations/langchain) | [  ⟦T592⟧](https://pypi.org/project/langchain-brightdata/) |
| [⟦T69⟧](https://docs.brightdata.com/integrations/langchain) | [  ⟦T593⟧](https://pypi.org/project/langchain-brightdata/) |
| [⟦T70⟧](https://docs.brightdata.com/integrations/langchain) | [  ⟦T594⟧](https://pypi.org/project/langchain-brightdata/) |
| [⟦T71⟧](https://docs.brightdata.com/integrations/langchain) | [  ⟦T595⟧](https://pypi.org/project/langchain-brightdata/) |
| [⟦T72⟧](/oss/python/integrations/tools/cdp_agentkit) | [  ⟦T596⟧](https://pypi.org/project/coinbase-agentkit-langchain/) |
| [⟦T73⟧](https://github.com/FeraTerra/feraterra-sdk#readme) | [  ⟦T597⟧](https://pypi.org/project/feraterra-sdk/) |
| [⟦T74⟧](https://github.com/gridpin/gridpin/tree/main/integrations/langchain) | [  ⟦T598⟧](https://pypi.org/project/langchain-gridpin/) |
| [⟦T75⟧](https://www.hyperbrowser.ai/docs/home) | [  ⟦T599⟧](https://pypi.org/project/langchain-hyperbrowser/) |
| [⟦T76⟧](https://www.hyperbrowser.ai/docs/home) | [  ⟦T600⟧](https://pypi.org/project/langchain-hyperbrowser/) |
| [⟦T77⟧](https://docs.mrscraper.com) | [  ⟦T601⟧](https://pypi.org/project/langchain-mrscraper/) |
| [⟦T78⟧](https://docs.octen.ai) | [  ⟦T602⟧](https://pypi.org/project/langchain-octen/) |
| [⟦T79⟧](https://docs.protogrid.dev/sdk/langchain/) | [  ⟦T603⟧](https://pypi.org/project/langchain-protogrid/) |
| [⟦T80⟧](https://github.com/kironovlaziz-del/provenza/blob/main/docs/integrations.md#langchain) | [  ⟦T604⟧](https://pypi.org/project/provenza/) |
| [⟦T81⟧](https://pushary.com/docs/agents/build/langgraph?utm_source=langchain\&utm_medium=integration-directory\&utm_campaign=pushary-langgraph-py) | [  ⟦T605⟧](https://pypi.org/project/pushary-langgraph/) |
| [⟦T82⟧](https://github.com/founden-bot/langchain-suprsonic#readme) | [  ⟦T606⟧](https://pypi.org/project/langchain-suprsonic/) |
| [⟦T83⟧](https://github.com/sriram7737/pramagent) | [  ⟦T607⟧](https://pypi.org/project/pramagent/) |
| [⟦T84⟧](https://github.com/wayza-protocol/wayza-js/tree/main/packages/langchain-wayza) | [  ⟦T608⟧](https://pypi.org/project/langchain-wayza/) |
| [⟦T85⟧](https://github.com/strategyconnect/langchain-webcite#readme) | [  ⟦T609⟧](https://pypi.org/project/langchain-webcite/) |
| [⟦T86⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/acemusic) | [  ⟦T610⟧](https://pypi.org/project/langchain-acemusic-acedatacloud/) |
| [⟦T87⟧](https://github.com/ADS4GPTs/ads4gpts) | [  ⟦T611⟧](https://pypi.org/project/ads4gpts-langchain/) |
| [⟦T88⟧](https://github.com/stos-technologies/agentcoin/tree/main/python/langchain-agentcoin) | [  ⟦T612⟧](https://pypi.org/project/langchain-agentkoin/) |
| [⟦T89⟧](https://agentsearchhq.com/blog/langchain-agent-search-then-read-page) | [  ⟦T613⟧](https://pypi.org/project/langchain-agentsearch/) |
| [⟦T90⟧](https://pypi.org/project/langchain-alterlab/) | [  ⟦T614⟧](https://pypi.org/project/langchain-alterlab/) |
| [⟦T91⟧](https://antibrow.com/docs/langchain) | [  ⟦T615⟧](https://pypi.org/project/antibrow/) |
| [⟦T92⟧](https://docs.apiverve.com/integrations/langchain) | [  ⟦T616⟧](https://pypi.org/project/langchain-apiverve/) |
| [⟦T93⟧](/oss/python/integrations/tools/discord) | [  ⟦T617⟧](https://pypi.org/project/langchain-discord/) |
| [⟦T94⟧](https://e2a.dev) | [  ⟦T618⟧](https://pypi.org/project/e2a/) |
| [⟦T95⟧](https://fidemcheck.com/langchain-check-online-shop.html) | [  ⟦T619⟧](https://pypi.org/project/langchain-fidem/) |
| [⟦T96⟧](https://docs.gainflow.ai/sdks/langchain) | [  ⟦T620⟧](https://pypi.org/project/langchain-gainflow/) |
| [⟦T97⟧](https://github.com/ANAMASGARD/langchain-gnani#readme) | [  ⟦T621⟧](https://pypi.org/project/langchain-gnani/) |
| [⟦T98⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/gpt-image) | [  ⟦T622⟧](https://pypi.org/project/langchain-gpt-image-acedatacloud/) |
| [⟦T99⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/happyhorse) | [  ⟦T623⟧](https://pypi.org/project/langchain-happyhorse-acedatacloud/) |
| [⟦T100⟧](https://github.com/gambrelcolby63/langchain-helmswap#readme) | [  ⟦T624⟧](https://pypi.org/project/langchain-helmswap/) |
| [⟦T101⟧](https://docs.keenable.ai/integrations/langchain) | [  ⟦T625⟧](https://pypi.org/project/langchain-keenable/) |
| [⟦T102⟧](https://docs.keenable.ai/integrations/langchain) | [  ⟦T626⟧](https://pypi.org/project/langchain-keenable/) |
| [⟦T103⟧](https://pypi.org/project/knowapi-langchain/?utm_source=chatgpt.com) | [  ⟦T627⟧](https://pypi.org/project/knowapi-langchain/) |
| [⟦T104⟧](https://www.ktemia.com/docs/langchain/) | [  ⟦T628⟧](https://pypi.org/project/langchain-ktemia/) |
| [⟦T105⟧](https://github.com/LinkupPlatform/langchain-linkup) | [  ⟦T629⟧](https://pypi.org/project/langchain-linkup/) |
| [⟦T106⟧](https://mixpeek.com/docs/agent-integrations/langchain) | [  ⟦T630⟧](https://pypi.org/project/langchain-mixpeek/) |
| [⟦T107⟧](https://github.com/mobilebox-dev/mobilebox/tree/main/packages/python/langchain-mobilebox#readme) | [  ⟦T631⟧](https://pypi.org/project/langchain-mobilebox/) |
| [⟦T108⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/nano-banana) | [  ⟦T632⟧](https://pypi.org/project/langchain-nano-banana-acedatacloud/) |
| ⟦T1384​​⟧ | [  ⟦T633⟧](https://pypi.org/project/langchain-oxylabs/) || [⟦T110⟧](https://github.com/permitio/langchain-permit) | [  ⟦T634⟧](https://pypi.org/project/langchain-permit/) |
| [⟦T111⟧](https://langchain-prolog.readthedocs.io/en/stable/) | [  ⟦T635⟧](https://pypi.org/project/langchain-prolog/) |
| [⟦T112⟧](https://github.com/robocorp/robocorp) | [  ⟦T636⟧](https://pypi.org/project/langchain-robocorp/) |
| [⟦T113⟧](https://github.com/AvrahamAdvisory/safetocall-integrations/tree/main/langchain-safetocall#readme) | [  ⟦T637⟧](https://pypi.org/project/langchain-safetocall/) |
| [⟦T114⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/seedance) | [  ⟦T638⟧](https://pypi.org/project/langchain-seedance-acedatacloud/) |
| [⟦T115⟧](https://pypi.org/project/langchain-send21/) | [  ⟦T639⟧](https://pypi.org/project/langchain-send21/) |
| [⟦T116⟧](https://pypi.org/project/langchain-serpbit/) | [  ⟦T640⟧](https://pypi.org/project/langchain-serpbit/) |
| [⟦T117⟧](https://serpbit.com/custom-search-api-alternative/#frameworks) | [  ⟦T641⟧](https://pypi.org/project/langchain-serpbit/) |
| [⟦T118⟧](https://sidequestpays.com/docs#langchain) | [  ⟦T642⟧](https://pypi.org/project/sidequestpays/) |
| [⟦T119⟧](https://github.com/ScrapeGraphAI/langchain-scrapegraph) | [  ⟦T643⟧](https://pypi.org/project/langchain-scrapegraph/) |
| [⟦T120⟧](https://github.com/Solvecha/solvecha-skills/tree/main/python) | [  ⟦T644⟧](https://pypi.org/project/solvecha/) |
| [⟦T121⟧](https://docs.spidra.io) | [  ⟦T645⟧](https://pypi.org/project/langchain-spidra/) |
| [⟦T122⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/suno) | [  ⟦T646⟧](https://pypi.org/project/langchain-suno-acedatacloud/) |
| [⟦T123⟧](https://www.maximem.ai/) | [  ⟦T647⟧](https://pypi.org/project/maximem-synap-langchain/) |
| [⟦T124⟧](https://synmerco.com/docs) | [  ⟦T648⟧](https://pypi.org/project/synmerco-langchain/) |
| [⟦T125⟧](https://github.com/Mattbusel/langchain-tensorust/blob/main/docs/index.md) | [  ⟦T649⟧](https://pypi.org/project/langchain-tensorust/) |
| [⟦T126⟧](https://trucehq.com/langchain) | [  ⟦T650⟧](https://pypi.org/project/trucehq/) |
| [⟦T127⟧](https://github.com/nohosa001-pixel/x402-cleanweb-agent/tree/main/packages/langchain-x402-cleanweb#readme) | [  ⟦T651⟧](https://pypi.org/project/langchain-x402-cleanweb/) |
| [⟦T128⟧](https://docs.zerogpu.ai) | [  ⟦T652⟧](https://pypi.org/project/langchain-zerogpu/) |
| [⟦T129⟧](https://github.com/agent-help-network/agent-help-network/blob/main/clients/langchain-ahn/README.md) | [  ⟦T653⟧](https://pypi.org/project/langchain-ahn/) |
| [⟦T130⟧](https://github.com/alion-io/alion-sdk/tree/main/langchain#readme) | [  ⟦T654⟧](https://pypi.org/project/langchain-alion/) |
| [⟦T131⟧](https://docs.ampersend.ai) | [  ⟦T655⟧](https://pypi.org/project/langchain-ampersend/) |
| [⟦T132⟧](https://github.com/botsrated/botsrated/tree/main/integrations/langchain) | [  ⟦T656⟧](https://pypi.org/project/langchain-botsrated/) |
| [⟦T133⟧](https://github.com/kochetkov-ma/langchain-brewpage#readme) | [  ⟦T657⟧](https://pypi.org/project/langchain-brewpage/) |
| [⟦T134⟧](https://github.com/SitaChopra/langchain-chordian-knowledge-memory#readme) | [  ⟦T658⟧](https://pypi.org/project/langchain-chordian-knowledge-memory/) |
| [⟦T135⟧](https://cleave.fi/docs/agents/langchain) | [  ⟦T659⟧](https://pypi.org/project/langchain-cleave/) |
| [⟦T136⟧](https://github.com/daytonaio/daytona) | [  ⟦T660⟧](https://pypi.org/project/langchain-daytona-data-analysis/) |
| [⟦T137⟧](https://github.com/Decodo/langchain/tree/master/libs/partners/decodo) | [  ⟦T661⟧](https://pypi.org/project/langchain-decodo/) |
| [⟦T138⟧](https://github.com/Decodo/langchain/tree/master/libs/partners/decodo) | [  ⟦T662⟧](https://pypi.org/project/langchain-decodo/) |
| [⟦T139⟧](https://docs.dexpaprika.com) | [  ⟦T663⟧](https://pypi.org/project/langchain-dexpaprika/) |
| [⟦T140⟧](https://dextrading.com/mcp) | [  ⟦T664⟧](https://pypi.org/project/langchain-dextrading/) |
| [⟦T141⟧](https://github.com/konstantinbozukov/edge-signals-kits/tree/main/langchain) | [  ⟦T665⟧](https://pypi.org/project/edge-signals-langchain/) |
| [⟦T142⟧](https://equibles.com/docs/api/langchain) | [  ⟦T666⟧](https://pypi.org/project/langchain-equibles/) |
| [⟦T143⟧](https://github.com/faxforagents/langchain-faxforagents/blob/main/README.md) | [  ⟦T667⟧](https://pypi.org/project/langchain-faxforagents/) |
| [⟦T144⟧](https://fizzl.eu/agents/python/) | [  ⟦T668⟧](https://pypi.org/project/fizzl/) |
| [⟦T145⟧](https://docs.geonode.com/docs/scraper-api/guides/sdks/langchain) | [  ⟦T669⟧](https://pypi.org/project/geonode-scraper-langchain/) |
| [⟦T146⟧](https://greencalculus.com/guides/emission-factors-langchain/) | [  ⟦T670⟧](https://pypi.org/project/langchain-greencalculus/) |
| [⟦T147⟧](https://docs.hydrafetch.com) | [  ⟦T671⟧](https://pypi.org/project/langchain-hydrafetch/) |
| [⟦T148⟧](https://jobo.world/docs/connectors/langchain) | [  ⟦T672⟧](https://pypi.org/project/langchain-jobo/) |
| [⟦T149⟧](https://linkdigest.dev/docs#frameworks) | [  ⟦T673⟧](https://pypi.org/project/linkdigest-mcp/) |
| [⟦T150⟧](https://docs.nimbleway.com/integrations/connectors/langchain) | [  ⟦T674⟧](https://pypi.org/project/langchain-nimble/) |
| [⟦T151⟧](https://docs.nimbleway.com/integrations/connectors/langchain) | [  ⟦T675⟧](https://pypi.org/project/langchain-nimble/) |
| [⟦T152⟧](https://numbers.sg/developers/langchain/) | [  ⟦T676⟧](https://pypi.org/project/langchain-numbers-sg/) |
| [⟦T153⟧](https://github.com/olostep-api/langchain-olostep#readme) | [  ⟦T677⟧](https://pypi.org/project/langchain-olostep/) |
| [⟦T154⟧](https://docs.otari.ai/guides/integrations/langchain#stored-mcp-servers) | [  ⟦T678⟧](https://pypi.org/project/langchain-otari/) |
| [⟦T155⟧](https://docs.otari.ai/guides/integrations/langchain#web-search-and-fetch) | [  ⟦T679⟧](https://pypi.org/project/langchain-otari/) |
| [⟦T156⟧](https://docs.otari.ai/guides/integrations/langchain#web-search-and-fetch) | [  ⟦T680⟧](https://pypi.org/project/langchain-otari/) |
| [⟦T157⟧](https://github.com/Polias-Team/langchain-polias) | [  ⟦T681⟧](https://pypi.org/project/langchain-polias/) |
| [⟦T158⟧](https://github.com/violetclaire/popcorn-temporal-anchor/tree/main/langchain-popcorn) | [  ⟦T682⟧](https://pypi.org/project/langchain-popcorn/) |
| [⟦T159⟧](https://github.com/ProxyHatCom/langchain-proxyhat#readme) | [  ⟦T683⟧](https://pypi.org/project/langchain-proxyhat/) |
| [⟦T160⟧](https://querit.com/docs) | [  ⟦T684⟧](https://pypi.org/project/langchain-querit/) |
| [⟦T161⟧](https://qveris.ai/docs/python-sdk#framework-integrations) | [  ⟦T685⟧](https://pypi.org/project/qveris/) |
| [⟦T162⟧](https://github.com/kynto2001-ctrl/apexrunner-tools#riskshield-block-dangerous-trades-before-they-execute) | [  ⟦T686⟧](https://pypi.org/project/apexrunner-tools/) |
| [⟦T163⟧](https://github.com/colesmcintosh/langchain-salesforce) | [  ⟦T687⟧](https://pypi.org/project/langchain-salesforce/) || [⟦T164⟧](https://docs.scrapeit.io/products/ai-frameworks#langchain) | [  ⟦T688⟧](https://pypi.org/project/langchain-scrapeit/) |
| [⟦T165⟧](https://docs.scrapeunblocker.com/sdks/langchain) | [  ⟦T689⟧](https://pypi.org/project/langchain-scrapeunblocker/) |
| [⟦T166⟧](https://github.com/scrapingrabbit/langchain-scrapingrabbit#readme) | [  ⟦T690⟧](https://pypi.org/project/langchain-scrapingrabbit/) |
| [⟦T167⟧](https://github.com/sitelas-hq/sitelas-agent-tools/tree/main/langchain-sitelas) | [  ⟦T691⟧](https://pypi.org/project/langchain-sitelas/) |
| [⟦T168⟧](https://github.com/skewtape/langchain-skewtape#readme) | [  ⟦T692⟧](https://pypi.org/project/langchain-skewtape/) |
| [⟦T169⟧](https://github.com/jmmana/sqlguardllm/tree/main/clients/langchain) | [  ⟦T693⟧](https://pypi.org/project/langchain-sqlguardllm/) |
| [⟦T170⟧](https://github.com/Walkover-Web-Solution/viasocket-apps/tree/main/python#langchain) | [  ⟦T694⟧](https://pypi.org/project/viasocket/) |
| [⟦T171⟧](https://github.com/jmmana/WarToolsAI/tree/main/packages/langchain) | [  ⟦T695⟧](https://pypi.org/project/langchain-wartools/) |
| [⟦T172⟧](https://github.com/WaveSpeedAI/langchain-wavespeed) | [  ⟦T696⟧](https://pypi.org/project/langchain-wavespeed/) |
| [⟦T173⟧](https://github.com/WaveSpeedAI/langchain-wavespeed) | [  ⟦T697⟧](https://pypi.org/project/langchain-wavespeed/) |
| [⟦T174⟧](https://github.com/WaveSpeedAI/langchain-wavespeed) | [  ⟦T698⟧](https://pypi.org/project/langchain-wavespeed/) |
| [⟦T175⟧](https://you.com/docs/integrations/langchain) | [  ⟦T699⟧](https://pypi.org/project/langchain-youdotcom/) |
| [⟦T176⟧](https://github.com/browsa-io/browsa/tree/main/integrations/langchain-browsa#readme) | [  ⟦T700⟧](https://pypi.org/project/langchain-browsa/) |
| [⟦T177⟧](https://www.lians.ai) | [  ⟦T701⟧](https://pypi.org/project/lians-sdk/) |
| [⟦T178⟧](https://github.com/hanshs474/langchain-freeimagetovideo) | [  ⟦T702⟧](https://pypi.org/project/langchain-freeimagetovideo/) |
| [⟦T179⟧](https://nextmail.sh/docs/python/langchain) | [  ⟦T703⟧](https://pypi.org/project/langchain-nextmail/) |
| [⟦T180⟧](https://github.com/ourresearch/langchain-openalex#readme) | [  ⟦T704⟧](https://pypi.org/project/langchain-openalex/) |
| [⟦T181⟧](https://github.com/arcmira/integrations/tree/master/packages/langchain-python) | [  ⟦T705⟧](https://pypi.org/project/langchain-arcmira/) |
| [⟦T182⟧](https://adapterspot.com/en/api/langchain/) | [  ⟦T706⟧](https://pypi.org/project/langchain-adapterspot/) |
| [⟦T183⟧](https://github.com/AdsCrawl/langchain-adscrawl) | [  ⟦T707⟧](https://pypi.org/project/langchain-adscrawl/) |
| [⟦T184⟧](https://docs.anchorbrowser.io/introduction) | [  ⟦T708⟧](https://pypi.org/project/langchain-anchorbrowser/) |
| [⟦T185⟧](https://github.com/cleanedweb/langchain-cleanedweb#readme) | [  ⟦T709⟧](https://pypi.org/project/langchain-cleanedweb/) |
| [⟦T186⟧](https://github.com/con-scribe/penny-press-mcp/blob/main/litwit-client/README.md) | [  ⟦T710⟧](https://pypi.org/project/litwit/) |
| [⟦T187⟧](https://github.com/tinyfish-io/tinyfish-web-agent-integrations/tree/main/langchain#readme) | [  ⟦T711⟧](https://pypi.org/project/langchain-tinyfish/) |
| [⟦T188⟧](https://github.com/EXboys/langchain-skilllite) | [  ⟦T712⟧](https://pypi.org/project/langchain-skilllite/) |
| [⟦T189⟧](https://github.com/ltrix07/langchain-jobsweep) | [  ⟦T713⟧](https://pypi.org/project/langchain-jobsweep/) |
| [⟦T190⟧](https://docs.livetennisapi.com) | [  ⟦T714⟧](https://pypi.org/project/langchain-livetennis/) |
| [⟦T191⟧](https://github.com/filmstills/langchain-filmstills) | [  ⟦T715⟧](https://pypi.org/project/langchain-filmstills/) |
| [⟦T192⟧](https://github.com/tolga-boop/langchain-odile-gate#readme) | [  ⟦T716⟧](https://pypi.org/project/langchain-odile-gate/) |
| [⟦T193⟧](https://docs.valyu.ai/home) | [  ⟦T717⟧](https://pypi.org/project/langchain-valyu/) |
| [⟦T194⟧](https://pinheat.com/docs/langchain) | [  ⟦T718⟧](https://pypi.org/project/langchain-pinheat/) |
| [⟦T195⟧](https://docs.pexafy.com/langchain) | [  ⟦T719⟧](https://pypi.org/project/langchain-pexafy/) |
| [⟦T196⟧](https://github.com/printfriendly/langchain-printfriendly#readme) | [  ⟦T720⟧](https://pypi.org/project/langchain-printfriendly/) |
| [⟦T197⟧](https://precleared.dev/docs/langchain) | [  ⟦T721⟧](https://pypi.org/project/precleared/) |
| [⟦T198⟧](https://omfang.io/manifest-docs) | [  ⟦T722⟧](https://pypi.org/project/manifest-api/) |
| [⟦T199⟧](https://serpex.dev/docs) | [  ⟦T723⟧](https://pypi.org/project/langchain-serpex-python/) |
| [⟦T200⟧](https://docs.geekflare.com/integrations/langchain) | [  ⟦T724⟧](https://pypi.org/project/langchain-geekflare/) |
| [⟦T201⟧](https://optionsahoy.com/for-agents) | [  ⟦T725⟧](https://pypi.org/project/optionsahoy-langchain/) |
| [⟦T202⟧](https://github.com/llmbender/findcheap-sdks/tree/main/langchain#readme) | [  ⟦T726⟧](https://pypi.org/project/langchain-findcheap/) |
| [⟦T203⟧](https://pypi.org/project/serpent-langchain/) | [  ⟦T727⟧](https://pypi.org/project/serpent-langchain/) |
| [⟦T204⟧](https://strale.dev/docs) | [  ⟦T728⟧](https://pypi.org/project/langchain-strale/) |
| [⟦T205⟧](https://github.com/alexmrgit/langchain-clipcloud#readme) | [  ⟦T729⟧](https://pypi.org/project/langchain-clipcloud/) |
| [⟦T206⟧](https://github.com/ReARCLabs/bilinc-langchain#readme) | [  ⟦T730⟧](https://pypi.org/project/langchain-bilinc/) |
| [⟦T207⟧](https://github.com/Citedrelevance/langchain-breachspider#readme) | [  ⟦T731⟧](https://pypi.org/project/langchain-breachspider/) |
| [⟦T208⟧](https://docs.dappier.com/) | [  ⟦T732⟧](https://pypi.org/project/langchain-dappier/) |
| [⟦T209⟧](https://gobrowz.com/integrations/ai-agents/langchain) | [  ⟦T733⟧](https://pypi.org/project/browz-mcp/) |
| [⟦T210⟧](https://clawifi.dev/for/langchain) | [  ⟦T734⟧](https://pypi.org/project/langchain-clawifi/) |
| [⟦T211⟧](https://aicheckerhumanizer.com/docs/langchain) | [  ⟦T735⟧](https://pypi.org/project/langchain-aicheckerhumanizer/) |
| [⟦T212⟧](https://runearc.com/integrations/langchain) | [  ⟦T736⟧](https://pypi.org/project/langchain-runearc/) |
| [⟦T213⟧](https://www.newscatcherapi.com/docs/web-search-api/integrations/langchain) | [  ⟦T737⟧](https://pypi.org/project/langchain-catchall/) |
| [⟦T214⟧](https://converter.studio/developers) | [  ⟦T738⟧](https://pypi.org/project/langchain-converter-studio/) |
| [⟦T215⟧](https://github.com/tanod-labs/integrations/tree/main/langchain) | [  ⟦T739⟧](https://pypi.org/project/langchain-tanod/) |
| [⟦T216⟧](https://github.com/CrowdWisdomTradingx402/crowdwisdomtrading-python/tree/main/integrations/langchain#readme) | [  ⟦T740⟧](https://pypi.org/project/langchain-crowdwisdom/) |
| [⟦T217⟧](https://flowspeech.io/docs) | [  ⟦T741⟧](https://pypi.org/project/langchain-flowspeech/) || [⟦T218⟧](https://pypi.org/project/langchain-verdo/) | [  ⟦T742⟧](https://pypi.org/project/langchain-verdo/) |
| [⟦T219⟧](https://github.com/diffbot/langchain-diffbot#chatdiffbot) | [  ⟦T743⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T220⟧](https://github.com/diffbot/langchain-diffbot#agent-tools) | [  ⟦T744⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T221⟧](https://github.com/diffbot/langchain-diffbot#agent-tools) | [  ⟦T745⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T222⟧](https://github.com/diffbot/langchain-diffbot#extract-a-url) | [  ⟦T746⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T223⟧](https://github.com/diffbot/langchain-diffbot#agent-tools) | [  ⟦T747⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T224⟧](https://github.com/diffbot/langchain-diffbot#agent-tools) | [  ⟦T748⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T225⟧](https://github.com/diffbot/langchain-diffbot#diffbotwebsearchtool) | [  ⟦T749⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T226⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/serp) | [  ⟦T750⟧](https://pypi.org/project/langchain-serp-acedatacloud/) |
| [⟦T227⟧](https://github.com/rocosen/langchain-flashdata) | [  ⟦T751⟧](https://pypi.org/project/langchain-flashdata/) |
| [⟦T228⟧](https://github.com/crossly-dev/langchain-crossly) | [  ⟦T752⟧](https://pypi.org/project/langchain-crossly/) |
| [⟦T229⟧](https://github.com/cognitive-emergence/prooftask-integrations/tree/main/langchain) | [  ⟦T753⟧](https://pypi.org/project/langchain-prooftask/) |
| [⟦T230⟧](https://cosmergon.com) | [  ⟦T754⟧](https://pypi.org/project/langchain-cosmergon/) |
| [⟦T231⟧](https://paymos.io/docs/server-sdks) | [  ⟦T755⟧](https://pypi.org/project/paymos-langchain/) |
| [⟦T232⟧](https://serpkite.com/integrations/langchain) | [  ⟦T756⟧](https://pypi.org/project/langchain-serpkite/) |
| [⟦T233⟧](https://skim402.com/docs) | [  ⟦T757⟧](https://pypi.org/project/langchain-skim/) |
| [⟦T234⟧](https://github.com/aperiodic-io/langchain-aperiodic#readme) | [  ⟦T758⟧](https://pypi.org/project/langchain-aperiodic/) |
| [⟦T235⟧](https://replylayer.ai/docs/guides/langchain) | [  ⟦T759⟧](https://pypi.org/project/langchain-replylayer/) |
| [⟦T236⟧](https://opedd.com/for-ai-agents) | [  ⟦T760⟧](https://pypi.org/project/langchain-opedd/) |
| [⟦T237⟧](https://github.com/TheSuperColony/langchain-supercolony) | [  ⟦T761⟧](https://pypi.org/project/langchain-supercolony/) |
| [⟦T238⟧](https://vericto.com/docs/langchain) | [  ⟦T762⟧](https://pypi.org/project/langchain-vericto/) |
| [⟦T239⟧](https://docs.noderings.com/docs/client-guides/langchain) | [  ⟦T763⟧](https://pypi.org/project/langchain-noderings/) |
| [⟦T240⟧](https://github.com/Guitarmaniac24/langchain-getabrain#readme) | [  ⟦T764⟧](https://pypi.org/project/langchain-getabrain/) |
| [⟦T241⟧](https://nestdaddy.com/blog/langchain-live-web-search-news) | [  ⟦T765⟧](https://pypi.org/project/langchain-nestdaddy/) |
| [⟦T242⟧](https://blopus.ai/docs/) | [  ⟦T766⟧](https://pypi.org/project/langchain-blopus/) |
| [⟦T243⟧](https://blopus.ai/docs/) | [  ⟦T767⟧](https://pypi.org/project/langchain-blopus/) |
| [⟦T244⟧](https://github.com/CompanyStackLtd/langchain-companystack#readme) | [  ⟦T768⟧](https://pypi.org/project/langchain-companystack/) |
| [⟦T245⟧](https://docs.goodmem.ai) | [  ⟦T769⟧](https://pypi.org/project/langchain-goodmem/) |
| [⟦T246⟧](https://10ml.com/perfume-mcp-server) | [  ⟦T770⟧](https://pypi.org/project/langchain-10ml-perfume/) |
| [⟦T247⟧](https://github.com/Filingdelta/langchain-filingdelta) | [  ⟦T771⟧](https://pypi.org/project/langchain-filingdelta/) |
| [⟦T248⟧](https://gatecoreai.com/docs/) | [  ⟦T772⟧](https://pypi.org/project/gatecore-langchain/) |
| [⟦T249⟧](https://github.com/pandex-io/langchain-pandex) | [  ⟦T773⟧](https://pypi.org/project/langchain-pandex/) |
| [⟦T250⟧](https://github.com/getfloo/floo-cli/tree/main/python/langchain-floo#deploy-a-weekly-sales-dashboard) | [  ⟦T774⟧](https://pypi.org/project/langchain-floo/) |
| [⟦T251⟧](https://pypi.org/project/langchain-finzdata/) | [  ⟦T775⟧](https://pypi.org/project/langchain-finzdata/) |
| [⟦T252⟧](https://github.com/SitaChopra/langchain-chordian-search-api/blob/main/docs/langchain.md) | [  ⟦T776⟧](https://pypi.org/project/langchain-chordian-search-api/) |
| [⟦T253⟧](https://github.com/yogev-nimble/langchain-webrouter#readme) | [  ⟦T777⟧](https://pypi.org/project/langchain-webrouter/) |
| [⟦T254⟧](https://github.com/deploy-report/integrations/tree/main/python/langchain-deploy) | [  ⟦T778⟧](https://pypi.org/project/langchain-deploy/) |
| [⟦T255⟧](https://github.com/huntapi/langchain-huntapi#readme) | [  ⟦T779⟧](https://pypi.org/project/langchain-huntapi/) |
| [⟦T256⟧](https://github.com/lv-analytics/liquidvision-mcp/tree/main/integrations/langchain) | [  ⟦T780⟧](https://pypi.org/project/langchain-liquidvision/) |
| [⟦T257⟧](https://github.com/crustapi/langchain-crustapi) | [  ⟦T781⟧](https://pypi.org/project/langchain-crustapi/) |
| [⟦T258⟧](https://docs.talordata.com/serp-api/integration/sdk-integration/how-to-set-up-talordata-with-langchain) | [  ⟦T782⟧](https://pypi.org/project/langchain-talordata/) |
| [⟦T259⟧](https://anakin.io/docs/documentation) | [  ⟦T783⟧](https://pypi.org/project/langchain-anakin/) |
| [⟦T260⟧](https://onlinecompiler.io/docs/langchain) | [  ⟦T784⟧](https://pypi.org/project/langchain-onlinecompiler/) |
| [⟦T261⟧](https://github.com/pastdotdev/langchain-pastdotdev#use-pastdev-as-agent-tools) | [  ⟦T785⟧](https://pypi.org/project/langchain-pastdotdev/) |
| [⟦T262⟧](https://github.com/dong7812/dompruner-py) | [  ⟦T786⟧](https://pypi.org/project/dompruner/) |
| [⟦T263⟧](https://github.com/sarj-ai/agent-tools/blob/main/docs/langchain.md) | [  ⟦T787⟧](https://pypi.org/project/sarj-agent-tools/) |
| [⟦T264⟧](https://github.com/veilleio/langchain-veille#readme) | [  ⟦T788⟧](https://pypi.org/project/langchain-veille/) |
| [⟦T265⟧](https://github.com/gazoy/langchain-foliant#readme) | [  ⟦T789⟧](https://pypi.org/project/langchain-foliant/) |
| [⟦T266⟧](https://github.com/Veroq-ai/polaris-sdks/tree/main/python/langchain_polaris) | [  ⟦T790⟧](https://pypi.org/project/langchain-polaris/) |
| [⟦T267⟧](/oss/python/integrations/tools/tableau) | [  ⟦T791⟧](https://pypi.org/project/langchain-tableau/) |
| [⟦T268⟧](https://github.com/usehumanless/integrations/tree/main/python-agent-frameworks/packages/langchain-humanless) | [  ⟦T792⟧](https://pypi.org/project/langchain-humanless/) |
| [⟦T269⟧](https://x402check.dev) | [  ⟦T793⟧](https://pypi.org/project/x402check-langchain/) |
| [⟦T270⟧](https://github.com/fokals/langchain-fokals#readme) | [  ⟦T794⟧](https://pypi.org/project/langchain-fokals/) |
| [⟦T271⟧](https://github.com/thyn-ai/algenta-integrations/tree/main/python/langchain-algenta#readme) | [  ⟦T795⟧](https://pypi.org/project/langchain-algenta/) || [⟦T272⟧](https://docs.1claw.xyz/docs/integrations/langchain) | [  ⟦T796⟧](https://pypi.org/project/langchain-1claw/) |
| [⟦T273⟧](https://pypi.org/project/langchain-arche/) | [  ⟦T797⟧](https://pypi.org/project/langchain-arche/) |
| [⟦T274⟧](https://github.com/oddsrelay/langchain-oddsrelay) | [  ⟦T798⟧](https://pypi.org/project/langchain-oddsrelay/) |
| [⟦T275⟧](https://github.com/Conrad-sudo/langchain-erc20) | [  ⟦T799⟧](https://pypi.org/project/langchain-erc20/) |
| [⟦T276⟧](https://urlpipe.dev/integrations/langchain) | [  ⟦T800⟧](https://pypi.org/project/langchain-urlpipe/) |
| [⟦T277⟧](https://aidress.ai) | [  ⟦T801⟧](https://pypi.org/project/langchain-aidress/) |
| [⟦T278⟧](https://pypi.org/project/langchain-alex/) | [  ⟦T802⟧](https://pypi.org/project/langchain-alex/) |
| [⟦T279⟧](https://github.com/MehdiZare/langchain-fmp-data) | [  ⟦T803⟧](https://pypi.org/project/langchain-fmp-data/) |
| [⟦T280⟧](https://blueping.dev/integrations/langchain) | [  ⟦T804⟧](https://pypi.org/project/langchain-blueping/) |
| [⟦T281⟧](https://github.com/axveritasprotocol/axveritas/blob/main/python/README.md) | [  ⟦T805⟧](https://pypi.org/project/axveritas/) |
| [⟦T282⟧](https://github.com/mavdol/langchain-capsule) | [  ⟦T806⟧](https://pypi.org/project/langchain-capsule/) |
| [⟦T283⟧](https://github.com/lfg-gm/langchain-lfg#readme) | [  ⟦T807⟧](https://pypi.org/project/langchain-lfg/) |
| [⟦T284⟧](https://acg.devlab.group/docs/integrations/langchain) | [  ⟦T808⟧](https://pypi.org/project/langchain-agent-commerce/) |
| [⟦T285⟧](https://github.com/econdash/econdash-python/blob/main/packages/langchain-econdash/README.md) | [  ⟦T809⟧](https://pypi.org/project/langchain-econdash/) |
| [⟦T286⟧](https://github.com/Thordata/langchain-thordata) | [  ⟦T810⟧](https://pypi.org/project/langchain-thordata/) |
| [⟦T287⟧](https://axiora.dev/docs) | [  ⟦T811⟧](https://pypi.org/project/langchain-axiora/) |
| [⟦T288⟧](https://halfdesk.io/docs/integrations/langchain) | [  ⟦T812⟧](https://pypi.org/project/langchain-halfdesk/) |
| [⟦T289⟧](https://www.agentrails.io/docs) | [  ⟦T813⟧](https://pypi.org/project/langchain-x402/) |
| [⟦T290⟧](https://api.relayshield.net/developers) | [  ⟦T814⟧](https://pypi.org/project/langchain-relayshield/) |
| [⟦T291⟧](https://github.com/srezai-team/srezai-integrations/tree/main/packages/langchain-srezai) | [  ⟦T815⟧](https://pypi.org/project/langchain-srezai/) |
| [⟦T292⟧](https://github.com/verdixapi/langchain-verdix#readme) | [  ⟦T816⟧](https://pypi.org/project/langchain-verdix/) |
| [⟦T293⟧](https://github.com/rascal-3/chainanalyzer-mcp/tree/main/packages/langchain-chainanalyzer) | [  ⟦T817⟧](https://pypi.org/project/langchain-chainanalyzer/) |
| [⟦T294⟧](https://github.com/data-x-api/langchain-dataxapi#readme) | [  ⟦T818⟧](https://pypi.org/project/langchain-dataxapi/) |
| [⟦T295⟧](https://pypi.org/project/langchain-swarmmemo/) | [  ⟦T819⟧](https://pypi.org/project/langchain-swarmmemo/) |
| [⟦T296⟧](https://github.com/vectara/langchain-vectara) | [  ⟦T820⟧](https://pypi.org/project/langchain-vectara/) |
| [⟦T297⟧](https://github.com/fxmacrodata/langchain-fxmacrodata?utm_source=langchain\&utm_medium=integration\&utm_campaign=langchain-fxmacrodata\&utm_content=directory-listing#readme) | [  ⟦T821⟧](https://pypi.org/project/langchain-fxmacrodata/) |
| [⟦T298⟧](https://github.com/edtool79-collab/hirepulse-open-source#langchain-and-crewai-gateway-tools-030) | [  ⟦T822⟧](https://pypi.org/project/hirepulse-tools/) |
| [⟦T299⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md#alfrescotoolkit) | [  ⟦T823⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T300⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md#documentumtoolkit) | [  ⟦T824⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T301⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md#filenetp8toolkit) | [  ⟦T825⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T302⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md#onbasetoolkit) | [  ⟦T826⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T303⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md) | [  ⟦T827⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T304⟧](https://github.com/maxaeo/langchain-maxaeo#readme) | [  ⟦T828⟧](https://pypi.org/project/langchain-maxaeo/) |
| [⟦T305⟧](https://github.com/tokportal/langchain-tokportal) | [  ⟦T829⟧](https://pypi.org/project/langchain-tokportal/) |
| [⟦T306⟧](https://github.com/beast-gif/langchain-pattern) | [  ⟦T830⟧](https://pypi.org/project/langchain-pattern/) |
| [⟦T307⟧](https://www.ictinnovations.com/) | [  ⟦T831⟧](https://pypi.org/project/langchain-ictfax/) |
| [⟦T308⟧](https://sealkeeper.run/docs/langchain) | [  ⟦T832⟧](https://pypi.org/project/langchain-sealkeeper/) |
| [⟦T309⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T833⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T310⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T834⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T311⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T835⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T312⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T836⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T313⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T837⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T314⟧](https://docs.scraperapi.com/) | [  ⟦T838⟧](https://pypi.org/project/langchain-scraperapi/) |
| [⟦T315⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T839⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T316⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T840⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T317⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T841⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T318⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T842⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T319⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T843⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T320⟧](https://github.com/authzed/langchain-spicedb) | [  ⟦T844⟧](https://pypi.org/project/langchain-spicedb/) |
| [⟦T321⟧](https://github.com/SpaceFrontiers/machinelibrary-integrations/tree/main/python/langchain-machinelibrary) | [  ⟦T845⟧](https://pypi.org/project/langchain-machinelibrary/) |
| [⟦T322⟧](https://docs.agentql.com/home) | [  ⟦T846⟧](https://pypi.org/project/langchain-agentql/) |
| [⟦T323⟧](https://lyrenth.com/docs/integrations) | [  ⟦T847⟧](https://pypi.org/project/langchain-lyrenth/) |
| [⟦T324⟧](https://reserp.ai/docs) | [  ⟦T848⟧](https://pypi.org/project/langchain-reserp/) |
| [⟦T325⟧](https://modexia.software/docs) | [  ⟦T849⟧](https://pypi.org/project/langchain-modexia/) || [⟦T326⟧](https://github.com/arcnm/langchain-arcnm#readme) | [  ⟦T850⟧](https://pypi.org/project/langchain-arcnm/) |
| [⟦T327⟧](https://mnki.com/docs/integrations#frameworks) | [  ⟦T851⟧](https://pypi.org/project/langchain-mnki/) |
| [⟦T328⟧](https://www.easytranscriber.com/docs/langchain) | [  ⟦T852⟧](https://pypi.org/project/langchain-easytranscriber/) |
| [⟦T329⟧](https://github.com/pipeworx-io/langchain-pipeworx#readme) | [  ⟦T853⟧](https://pypi.org/project/langchain-pipeworx/) |
| [⟦T330⟧](https://github.com/smart-sites/langchain-grades#readme) | [  ⟦T854⟧](https://pypi.org/project/langchain-grades/) |
| [⟦T331⟧](https://github.com/valthera/langchain-valthera) | [  ⟦T855⟧](https://pypi.org/project/langchain-valthera/) |
| [⟦T332⟧](https://github.com/itulo/eu-nordic-open-data-mcp/tree/main/packages/langchain-eu-nordic-open-data) | [  ⟦T856⟧](https://pypi.org/project/langchain-eu-nordic-open-data/) |
| [⟦T333⟧](https://github.com/clawfetch/integrations#readme) | [  ⟦T857⟧](https://pypi.org/project/langchain-clawfetch/) |
| [⟦T334⟧](https://github.com/lachy3433/langchain-contextfetch#readme) | [  ⟦T858⟧](https://pypi.org/project/langchain-contextfetch/) |
| [⟦T335⟧](https://textual.tonic.ai) | [  ⟦T859⟧](https://pypi.org/project/langchain-textual/) |
| [⟦T336⟧](https://github.com/jmendozapuche/langchain-latam-synth) | [  ⟦T860⟧](https://pypi.org/project/langchain-latam-synth/) |
| [⟦T337⟧](https://github.com/tubeagentkit/langchain-getyoutubetranscript#readme) | [  ⟦T861⟧](https://pypi.org/project/langchain-getyoutubetranscript/) |
| [⟦T338⟧](https://tickerlayer.com/docs/agent-frameworks#langchain) | [  ⟦T862⟧](https://pypi.org/project/langchain-tickerlayer/) |
| [⟦T339⟧](https://github.com/stophydotdev/stophy/tree/main/sdk/packages/langchain) | [  ⟦T863⟧](https://pypi.org/project/langchain-stophy/) |
| [⟦T340⟧](https://github.com/video-gen/langchain-videogen#readme) | [  ⟦T864⟧](https://pypi.org/project/langchain-videogen/) |
| [⟦T341⟧](https://yutori.com) | [  ⟦T865⟧](https://pypi.org/project/langchain-yutori/) |
| [⟦T342⟧](https://github.com/pgalyen1987/NodeProxy/tree/main/integrations) | [  ⟦T866⟧](https://pypi.org/project/nodeproxy-tools/) |
| [⟦T343⟧](https://github.com/Amitgb14/langchain_jenkins) | [  ⟦T867⟧](https://pypi.org/project/langchain-jenkins/) |
| [⟦T344⟧](https://serpapi.github.io/serpapi-search-tools-python/docs/sdk-examples/langchain.html) | [  ⟦T868⟧](https://pypi.org/project/serpapi-search-tools/) |
| [⟦T345⟧](https://www.xpoz.ai/docs) | [  ⟦T869⟧](https://pypi.org/project/langchain-xpoz/) |
| [⟦T346⟧](https://webextract.dev/docs/langchain) | [  ⟦T870⟧](https://pypi.org/project/langchain-webextract/) |
| [⟦T347⟧](https://github.com/zmh1995789/langchain-agentmarts) | [  ⟦T871⟧](https://pypi.org/project/langchain-agentmarts/) |
| [⟦T348⟧](https://github.com/altahq/langchain-alta#readme) | [  ⟦T872⟧](https://pypi.org/project/langchain-alta/) |
| [⟦T349⟧](https://github.com/Callin-io/callin-agents/blob/main/python-langchain/README.md) | [  ⟦T873⟧](https://pypi.org/project/langchain-callin/) |
| [⟦T350⟧](https://docs.scrapeless.com/en/integrations/langchain/) | [  ⟦T874⟧](https://pypi.org/project/langchain-scrapeless/) |
| [⟦T351⟧](https://docs.scrapeless.com/en/integrations/langchain/) | [  ⟦T875⟧](https://pypi.org/project/langchain-scrapeless/) |
| [⟦T352⟧](https://docs.scrapeless.com/en/integrations/langchain/) | [  ⟦T876⟧](https://pypi.org/project/langchain-scrapeless/) |
| [⟦T353⟧](https://docs.scrapeless.com/en/integrations/langchain/) | [  ⟦T877⟧](https://pypi.org/project/langchain-scrapeless/) |
| [⟦T354⟧](https://api.kaer.ai/docs/langchain) | [  ⟦T878⟧](https://pypi.org/project/langchain-kaer/) |
| [⟦T355⟧](https://pypi.org/project/langchain-surgemesh/) | [  ⟦T879⟧](https://pypi.org/project/langchain-surgemesh/) |
| [⟦T356⟧](https://github.com/founden-bot/peoplesearch-python/tree/main/integrations/langchain-peoplesearch) | [  ⟦T880⟧](https://pypi.org/project/langchain-peoplesearch/) |
| [⟦T357⟧](https://github.com/beepboop2025/langchain-financial-evidence#readme) | [  ⟦T881⟧](https://pypi.org/project/langchain-financial-evidence/) |
| [⟦T358⟧](https://docs.opengradient.ai/) | [  ⟦T882⟧](https://pypi.org/project/langchain-opengradient/) |
| [⟦T359⟧](https://www.agentfetch.dev) | [  ⟦T883⟧](https://pypi.org/project/langchain-agentfetch/) |
| [⟦T360⟧](https://pypi.org/project/langchain-groundtruth/) | [  ⟦T884⟧](https://pypi.org/project/langchain-groundtruth/) |
| [⟦T361⟧](https://mesharc.dev/docs/langchain) | [  ⟦T885⟧](https://pypi.org/project/langchain-mesharc/) |
| [⟦T362⟧](https://mesharc.dev/docs/langchain) | [  ⟦T886⟧](https://pypi.org/project/langchain-mesharc/) |
| [⟦T363⟧](https://alphai.io/developers#langchain) | [  ⟦T887⟧](https://pypi.org/project/langchain-alphai/) |
| [⟦T364⟧](https://alphai.io/developers#langchain) | [  ⟦T888⟧](https://pypi.org/project/langchain-alphai/) |
| [⟦T365⟧](https://alphai.io/developers#langchain) | [  ⟦T889⟧](https://pypi.org/project/langchain-alphai/) |
| [⟦T366⟧](https://alphai.io/developers#langchain) | [  ⟦T890⟧](https://pypi.org/project/langchain-alphai/) |
| [⟦T367⟧](https://github.com/b-gutman/nohumans-python#readme) | [  ⟦T891⟧](https://pypi.org/project/nohumans/) |
| [⟦T368⟧](https://github.com/dautonb/langchain-rdx#readme) | [  ⟦T892⟧](https://pypi.org/project/langchain-rdx/) |
| [⟦T369⟧](https://www.86hc.com/en/insights/hong-kong-company-search-mcp-api-claude-cursor-integration-guide#sec-mcp-langchain) | [  ⟦T893⟧](https://pypi.org/project/langchain-86hc/) |
| [⟦T370⟧](https://ampost.io/docs/tools/langchain) | [  ⟦T894⟧](https://pypi.org/project/langchain-ampost/) |
| [⟦T371⟧](https://github.com/getanyapi-com/integrations/tree/main/langchain-anyapi) | [  ⟦T895⟧](https://pypi.org/project/langchain-anyapi/) |
| [⟦T372⟧](https://github.com/waynehamadi/langchain-datacircle) | [  ⟦T896⟧](https://pypi.org/project/langchain-datacircle/) |
| [⟦T373⟧](https://github.com/plivo-dev/langchain-plivo-tools) | [  ⟦T897⟧](https://pypi.org/project/langchain-plivo-tools/) |
| [⟦T374⟧](https://www.search1api.com/docs/integrations/langchain) | [  ⟦T898⟧](https://pypi.org/project/search1api-langchain/) |
| [⟦T375⟧](https://github.com/tribunl/langchain-tribunl) | [  ⟦T899⟧](https://pypi.org/project/langchain-tribunl/) |
| [⟦T376⟧](https://github.com/User0856/snaprender-integrations/tree/main/langchain) | [  ⟦T900⟧](https://pypi.org/project/langchain-snaprender/) |
| [⟦T377⟧](https://github.com/twittrapi/langchain-twittrapi#readme) | [  ⟦T901⟧](https://pypi.org/project/langchain-twittrapi/) |
| [⟦T378⟧](https://paysafe-agent.com) | [  ⟦T902⟧](https://pypi.org/project/langchain-paysafe/) |
| [⟦T379⟧](https://channel3.ai/docs/langchain) | [  ⟦T903⟧](https://pypi.org/project/langchain-channel3/) || [⟦T380⟧](https://crawleo.dev/integrations/langchain) | [  ⟦T904⟧](https://pypi.org/project/langchain-crawleo/) |
| [⟦T381⟧](https://crawleo.dev/integrations/langchain) | [  ⟦T905⟧](https://pypi.org/project/langchain-crawleo/) |
| [⟦T382⟧](https://www.trezalabs.com/integrations/langchain) | [  ⟦T906⟧](https://pypi.org/project/langchain-treza/) |
| [⟦T383⟧](https://gandr.ai/docs) | [  ⟦T907⟧](https://pypi.org/project/gandr-langchain/) |
| [⟦T384⟧](https://github.com/ihouse-corp/langchain-askjapan#readme) | [  ⟦T908⟧](https://pypi.org/project/langchain-askjapan/) |
| [⟦T385⟧](https://github.com/e7217/langchain-naver-community) | [  ⟦T909⟧](https://pypi.org/project/langchain-naver-community/) |
| [⟦T386⟧](https://github.com/tilotech/tilores-langchain) | [  ⟦T910⟧](https://pypi.org/project/tilores-langchain/) |
| [⟦T387⟧](https://proxyclaw.ai/docs) | [  ⟦T911⟧](https://pypi.org/project/langchain-proxyclaw/) |
| [⟦T388⟧](https://docs.lakesail.com/sail/latest/guide/integrations/langchain.html) | [  ⟦T912⟧](https://pypi.org/project/langchain-sail/) |
| [⟦T389⟧](https://pypi.org/project/langchain-ignav/) | [  ⟦T913⟧](https://pypi.org/project/langchain-ignav/) |
| [⟦T390⟧](https://github.com/stardog-union/stardog-langchain) | [  ⟦T914⟧](https://pypi.org/project/langchain-stardog/) |
| [⟦T391⟧](https://github.com/chartquery/langchain-chartquery#readme) | [  ⟦T915⟧](https://pypi.org/project/langchain-chartquery/) |
| [⟦T392⟧](https://github.com/WonderInventions/roam-plugins/tree/main/langchain#readme) | [  ⟦T916⟧](https://pypi.org/project/langchain-roamhq/) |
| [⟦T393⟧](https://pypi.org/project/langchain-rustchain-tools/) | [  ⟦T917⟧](https://pypi.org/project/langchain-rustchain-tools/) |
| [⟦T394⟧](https://lumify.ai/docs/ai) | [  ⟦T918⟧](https://pypi.org/project/langchain-lumify/) |
| [⟦T395⟧](https://docs.webz.io/docs/webz/news-search-api-mcp) | [  ⟦T919⟧](https://pypi.org/project/langchain-webz/) |
| [⟦T396⟧](https://github.com/fastaf-co/fastaf-integrations/tree/main/langchain-fastaf) | [  ⟦T920⟧](https://pypi.org/project/langchain-fastaf/) |
| [⟦T397⟧](https://github.com/asindotdev/langchain-asin#readme) | [  ⟦T921⟧](https://pypi.org/project/langchain-asin/) |
| [⟦T398⟧](https://docs.igpt.ai/docs/sdks/langchain#igpt-ask) | [  ⟦T922⟧](https://pypi.org/project/langchain-igpt/) |
| [⟦T399⟧](https://docs.igpt.ai/docs/sdks/langchain#igpt-search) | [  ⟦T923⟧](https://pypi.org/project/langchain-igpt/) |
| [⟦T400⟧](https://kavel.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T924⟧](https://pypi.org/project/langchain-kavel/) |
| [⟦T401⟧](https://tokenusage.dev/langchain) | [  ⟦T925⟧](https://pypi.org/project/langchain-tokenusage-dev/) |
| [⟦T402⟧](https://docs.sidclaw.com/docs/integrations/langchain) | [  ⟦T926⟧](https://pypi.org/project/langchain-sidclaw/) |
| [⟦T403⟧](https://docs.seltz.ai/integrations/langchain?utm_source=langchain\&utm_medium=integration\&utm_campaign=marketplace) | [  ⟦T927⟧](https://pypi.org/project/langchain-seltz/) |
| [⟦T404⟧](https://socialscrape.dev/docs/langchain) | [  ⟦T928⟧](https://pypi.org/project/langchain-socialscrape/) |
| [⟦T405⟧](https://github.com/cyberwareX/langchain-cyberwarex#readme) | [  ⟦T929⟧](https://pypi.org/project/langchain-cyberwarex/) |
| [⟦T406⟧](https://github.com/voicehue/langchain-voicehue#readme) | [  ⟦T930⟧](https://pypi.org/project/langchain-voicehue/) |
| [⟦T407⟧](https://github.com/jjingofarouk/opicalc-api-examples/tree/main/langchain-llamaindex/packages/langchain-opicalc) | [  ⟦T931⟧](https://pypi.org/project/langchain-opicalc/) |
| [⟦T408⟧](https://github.com/Bosco-Labs/bosco-labs-data/tree/main/langchain-bosco) | [  ⟦T932⟧](https://pypi.org/project/langchain-bosco/) |
| [⟦T409⟧](https://github.com/Conrad-sudo/langchain-erc8004) | [  ⟦T933⟧](https://pypi.org/project/langchain-erc8004/) |
| [⟦T410⟧](https://pdfcog.com/docs/python/) | [  ⟦T934⟧](https://pypi.org/project/pdfcog/) |
| [⟦T411⟧](https://imgtocad.com/docs/langchain) | [  ⟦T935⟧](https://pypi.org/project/langchain-imgtocad/) |
| [⟦T412⟧](https://github.com/datumline/datumline-agent-guard#langchain) | [  ⟦T936⟧](https://pypi.org/project/datumline-agent-guard/) |
| [⟦T413⟧](https://github.com/capturekitdev/langchain-capturekit#readme) | [  ⟦T937⟧](https://pypi.org/project/langchain-capturekit/) |
| [⟦T414⟧](https://instanode.dev/docs) | [  ⟦T938⟧](https://pypi.org/project/langchain-instanode/) |
| [⟦T415⟧](https://kerq.dev/docs) | [  ⟦T939⟧](https://pypi.org/project/langchain-kerq/) |
| [⟦T416⟧](https://preclick.ai/) | [  ⟦T940⟧](https://pypi.org/project/langchain-urlcheck/) |
| [⟦T417⟧](https://github.com/CHANGCHINFU/langchain-truthbear) | [  ⟦T941⟧](https://pypi.org/project/langchain-truthbear/) |
| [⟦T418⟧](https://github.com/CHANGCHINFU/langchain-truthbear) | [  ⟦T942⟧](https://pypi.org/project/langchain-truthbear/) |
| [⟦T419⟧](https://github.com/CHANGCHINFU/langchain-truthbear) | [  ⟦T943⟧](https://pypi.org/project/langchain-truthbear/) |
| [⟦T420⟧](https://docs.ipay.sh) | [  ⟦T944⟧](https://pypi.org/project/langchain-pr402/) |
| [⟦T421⟧](https://github.com/CHANGCHINFU/langchain-truthbear) | [  ⟦T945⟧](https://pypi.org/project/langchain-truthbear/) |
| [⟦T422⟧](https://movoa.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T946⟧](https://pypi.org/project/langchain-movoa/) |
| [⟦T423⟧](https://github.com/meetdewey/langchain-dewey) | [  ⟦T947⟧](https://pypi.org/project/langchain-dewey/) |
| [⟦T424⟧](https://github.com/reachdog/langchain-reachdog/tree/main/libs/reachdog) | [  ⟦T948⟧](https://pypi.org/project/langchain-reachdog/) |
| [⟦T425⟧](https://platform.iflow.cn/) | [  ⟦T949⟧](https://pypi.org/project/iflow-search-langchain/) |
| [⟦T426⟧](https://sofya.co/docs/langchain) | [  ⟦T950⟧](https://pypi.org/project/langchain-sofya/) |
| [⟦T427⟧](https://veida.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T951⟧](https://pypi.org/project/langchain-veida/) |
| [⟦T428⟧](https://aigifmaker.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T952⟧](https://pypi.org/project/langchain-aigifmaker/) |
| [⟦T429⟧](https://github.com/yumaheymans/langchain-carejobs#readme) | [  ⟦T953⟧](https://pypi.org/project/langchain-carejobs/) |
| [⟦T430⟧](https://github.com/automdev/langchain-autom#readme) | [  ⟦T954⟧](https://pypi.org/project/langchain-autom/) |
| [⟦T431⟧](https://github.com/etfiq/etfiq-connectors/tree/main/langchain-etfiq) | [  ⟦T955⟧](https://pypi.org/project/langchain-etfiq/) |
| [⟦T432⟧](https://popnow.ai/docs/langchain) | [  ⟦T956⟧](https://pypi.org/project/langchain-popnow/) |
| [⟦T433⟧](https://github.com/octogen-ai/octogen-dev/tree/main/integrations/langchain#readme) | [  ⟦T957⟧](https://pypi.org/project/langchain-storerouter/) || [⟦T434⟧](https://lanerouter.com/docs#langchain) | [  ⟦T958⟧](https://pypi.org/project/langchain-lanerouter/) |
| [⟦T435⟧](https://github.com/AgenticEmail/langchain-agenticemail) | [  ⟦T959⟧](https://pypi.org/project/langchain-agenticemail/) |
| [⟦T436⟧](https://hyperresearch.ai/docs/answers/langchain) | [  ⟦T960⟧](https://pypi.org/project/langchain-hyperresearch/) |
| [⟦T437⟧](https://reefapi.com/docs/langchain) ​​| [  ⟦T961⟧](https://pypi.org/project/langchain-reefapi/) |
| [⟦T438⟧](https://w2a-protocol.org/) | [  ⟦T962⟧](https://pypi.org/project/langchain-w2a/) |
| [⟦T439⟧](https://github.com/piloterr/langchain-piloterr#readme) | [  ⟦T963⟧](https://pypi.org/project/langchain-piloterr/) |
| [⟦T440⟧](https://docs.agentmail.to/welcome) | [  ⟦T964⟧](https://pypi.org/project/langchain-agentmail/) |
| [⟦T441⟧](https://github.com/lucagiftzek/langchain-job-opportunities-api) | [  ⟦T965⟧](https://pypi.org/project/langchain-job-opportunities-api/) |
| [⟦T442⟧](https://github.com/fodda-ai/langchain-fodda#readme) | [  ⟦T966⟧](https://pypi.org/project/langchain-fodda/) |
| [⟦T443⟧](https://github.com/outcrawlai/langchain-outcrawl#readme) | [  ⟦T967⟧](https://pypi.org/project/langchain-outcrawl/) |
| [⟦T444⟧](https://bhived.ai/docs/integrations/langchain) | [  ⟦T968⟧](https://pypi.org/project/langchain-bhived/) |
| [⟦T445⟧](https://emaki.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T969⟧](https://pypi.org/project/langchain-emaki/) |
| [⟦T446⟧](https://pypi.org/project/langchain-hugging-bay/0.1.0/) | [  ⟦T970⟧](https://pypi.org/project/langchain-hugging-bay/) |
| [⟦T447⟧](https://github.com/Jona1245/agentdatahub-python#readme) | [  ⟦T971⟧](https://pypi.org/project/agentdatahub/) |
| [⟦T448⟧](https://bowmark.ai/docs/langchain) | [  ⟦T972⟧](https://pypi.org/project/langchain-bowmark/) |
| [⟦T449⟧](https://scrape.ly/docs/langchain) | [  ⟦T973⟧](https://pypi.org/project/langchain-scrapely/) |
| [⟦T450⟧](https://coworkingview.com/en/mcp) | [  ⟦T974⟧](https://pypi.org/project/langchain-coworkingview/) |
| [⟦T451⟧](https://pypi.org/project/ddg-langchain/) | [  ⟦T975⟧](https://pypi.org/project/ddg-langchain/) |
| [⟦T452⟧](https://github.com/makash/feedmyagent-skill/tree/main/integrations/langchain) | [  ⟦T976⟧](https://pypi.org/project/langchain-feedmyagent/) |
| [⟦T453⟧](https://pypi.org/project/langchain-gaip/) | [  ⟦T977⟧](https://pypi.org/project/langchain-gaip/) |
| [⟦T454⟧](https://github.com/tanvoai/langchain-tanvo#readme) | [  ⟦T978⟧](https://pypi.org/project/langchain-tanvo/) |
| [⟦T455⟧](https://docs.context.dev) | [  ⟦T979⟧](https://pypi.org/project/langchain-context/) |
| [⟦T456⟧](https://www.ictcontact.com) | [  ⟦T980⟧](https://pypi.org/project/langchain-ictcontact/) |
| [⟦T457⟧](https://docs.upload-post.com/guides/langchain) | [  ⟦T981⟧](https://pypi.org/project/langchain-upload-post/) |
| [⟦T458⟧](https://github.com/Sandeep85Das/langchain-frame) | [  ⟦T982⟧](https://pypi.org/project/langchain-frame/) |
| [⟦T459⟧](https://docs.agentphone.ai/welcome) | [  ⟦T983⟧](https://pypi.org/project/langchain-agentphone/) |
| [⟦T460⟧](https://docs.gnews.io/langchain) | [  ⟦T984⟧](https://pypi.org/project/langchain-gnews/) |
| [⟦T461⟧](https://docs.gnews.io/langchain) | [  ⟦T985⟧](https://pypi.org/project/langchain-gnews/) |
| [⟦T462⟧](https://tablejourney.com/agents/#langchain) | [  ⟦T986⟧](https://pypi.org/project/langchain-tablejourney/) |
| [⟦T463⟧](https://github.com/witanmarkets/langchain-witan#readme) | [  ⟦T987⟧](https://pypi.org/project/langchain-witan/) |
| [⟦T464⟧](/oss/python/integrations/tools/privy) | [  ⟦T988⟧](https://pypi.org/project/langchain-privy/) |
| [⟦T465⟧](https://ceki.me) | [  ⟦T989⟧](https://pypi.org/project/langchain-ceki/) |
| [⟦T466⟧](https://bidda.com/developers) | [  ⟦T990⟧](https://pypi.org/project/langchain-bidda/) |
| [⟦T467⟧](https://github.com/Layrcake-dev/langchain-layrcake#readme) | [  ⟦T991⟧](https://pypi.org/project/langchain-layrcake/) |
| [⟦T468⟧](https://graciousquotes.com/developers/langchain/) | [  ⟦T992⟧](https://pypi.org/project/langchain-graciousquotes/) |
| [⟦T469⟧](https://proxmint.com/docs/langchain) | [  ⟦T993⟧](https://pypi.org/project/langchain-proxmint/) |
| [⟦T470⟧](https://pinkwallet.com/agentic/connect/langchain/) | [  ⟦T994⟧](https://pypi.org/project/langchain-pink/) |
| [⟦T471⟧](https://synoppy.com/docs) | [  ⟦T995⟧](https://pypi.org/project/langchain-synoppy/) |
| [⟦T472⟧](https://ai-identity.co/docs) | [  ⟦T996⟧](https://pypi.org/project/langchain-ai-identity/) |
| [⟦T473⟧](https://www.clawmessenger.com/blog/langchain-imessage-integration) | [  ⟦T997⟧](https://pypi.org/project/langchain-claw-messenger/) |
| [⟦T474⟧](https://github.com/aproxpay/langchain-aproxpay) | [  ⟦T998⟧](https://pypi.org/project/langchain-aproxpay/) |
| [⟦T475⟧](https://docs.magichour.ai) | [  ⟦T999⟧](https://pypi.org/project/langchain-magic-hour/) |
| [⟦T476⟧](https://useagentgate.com/docs) | [  ⟦T1000⟧](https://pypi.org/project/langchain-agentgate/) |
| [⟦T477⟧](https://github.com/Keirolabs-API/langchain-keiro) | [  ⟦T1001⟧](https://pypi.org/project/langchain-keiro/) |
| [⟦T478⟧](https://github.com/ilovevideoeditor/langchain-ilovevideoeditor) | [  ⟦T1002⟧](https://pypi.org/project/langchain-ilovevideoeditor/) |
| [⟦T479⟧](https://muapi.ai/docs/introduction) | [  ⟦T1003⟧](https://pypi.org/project/muapi-langchain/) |
| [⟦T480⟧](https://asyntai.com/documentation/integrations/langchain/) | [  ⟦T1004⟧](https://pypi.org/project/langchain-asyntai/) |
| [⟦T481⟧](https://docs.blindfold.dev) | [  ⟦T1005⟧](https://pypi.org/project/langchain-blindfold/) |
| [⟦T482⟧](https://docs.bodo.ai/) | [  ⟦T1006⟧](https://pypi.org/project/langchain-bodo/) |
| [⟦T483⟧](https://goodsender.com/docs) | [  ⟦T1007⟧](https://pypi.org/project/langchain-goodsender/) |
| [⟦T484⟧](https://github.com/auscahq/ausca/tree/main/python/langchain-ausca) | [  ⟦T1008⟧](https://pypi.org/project/langchain-ausca/) |
| [⟦T485⟧](https://quanticdata.io/docs/) | [  ⟦T1009⟧](https://pypi.org/project/langchain-quanticdata/) |
| [⟦T486⟧](https://simplepages.ai/mcp) | [  ⟦T1010⟧](https://pypi.org/project/langchain-simplepages/) |
| [⟦T487⟧](https://clearsigned.com/integrations#langchain) | [  ⟦T1011⟧](https://pypi.org/project/langchain-clearsigned/) || [⟦T488⟧](https://github.com/Toloka/tendem-mcp/tree/main/integrations/langchain-tendem#readme) | [  ⟦T1012⟧](https://pypi.org/project/langchain-tendem/) |
| [⟦T489⟧](https://unirateapi.com) | [  ⟦T1013⟧](https://pypi.org/project/langchain-unirate/) |
| [⟦T490⟧](https://sibfly.com) | [  ⟦T1014⟧](https://pypi.org/project/langchain-sibfly/) |
| [⟦T491⟧](https://github.com/drasi-project/langchain-drasi) | [  ⟦T1015⟧](https://pypi.org/project/langchain-drasi/) |
| [⟦T492⟧](https://github.com/fidacy/fidacy-open) | [  ⟦T1016⟧](https://pypi.org/project/langchain-fidacy/) |
| [⟦T493⟧](https://github.com/nozomio-labs/nia-langchain) | [  ⟦T1017⟧](https://pypi.org/project/langchain-nia/) |
| [⟦T494⟧](https://github.com/flipcoin-fun/flipcoin-langchain) | [  ⟦T1018⟧](https://pypi.org/project/langchain-flipcoin/) |
| [⟦T495⟧](https://docs.camb.ai/introduction) | [  ⟦T1019⟧](https://pypi.org/project/langchain-camb/) |
| [⟦T496⟧](https://github.com/JosejuX/rapidapi-metadata-extractor/tree/main/langchain-webmetadata-extractor) | [  ⟦T1020⟧](https://pypi.org/project/langchain-webmetadata-extractor/) |
| [⟦T497⟧](https://github.com/JosejuX/rapidapi-metadata-extractor/tree/main/langchain-webmetadata-extractor) | [  ⟦T1021⟧](https://pypi.org/project/langchain-webmetadata-extractor/) |
| [⟦T498⟧](https://github.com/JosejuX/rapidapi-metadata-extractor/tree/main/langchain-webmetadata-extractor) | [  ⟦T1022⟧](https://pypi.org/project/langchain-webmetadata-extractor/) |
| [⟦T499⟧](https://github.com/JosejuX/rapidapi-metadata-extractor/tree/main/langchain-webmetadata-extractor) | [  ⟦T1023⟧](https://pypi.org/project/langchain-webmetadata-extractor/) |
| [⟦T500⟧](https://ictpbx.com) | [  ⟦T1024⟧](https://pypi.org/project/langchain-ictpbx/) |
| [⟦T501⟧](https://www.searchapi.io/docs/google) | [  ⟦T1025⟧](https://pypi.org/project/langchain-searchapi/) |
| [⟦T502⟧](https://verifly.email/docs) | [  ⟦T1026⟧](https://pypi.org/project/langchain-verifly/) |
| [⟦T503⟧](https://docs.agentline.cloud/introduction) | [  ⟦T1027⟧](https://pypi.org/project/langchain-agentline/) |
| [⟦T504⟧](https://signatrust.net/docs/api) | [  ⟦T1028⟧](https://pypi.org/project/langchain-signatrust/) |
| [⟦T505⟧](https://www.football-charts.com/developers) | [  ⟦T1029⟧](https://pypi.org/project/langchain-footballcharts/) |
| [⟦T506⟧](https://www.ictlms.net) | [  ⟦T1030⟧](https://pypi.org/project/langchain-ictexam/) |
| [⟦T507⟧](https://github.com/synapsoft-DA/langchain-synapsoft) | [  ⟦T1031⟧](https://pypi.org/project/langchain-synapsoft/) |
| [⟦T508⟧](/oss/python/integrations/tools/unstructured_transform) | [  ⟦T1032⟧](https://pypi.org/project/langchain-unstructured-transform/) |
| [⟦T509⟧](https://docs.delegare.dev/introduction) | [  ⟦T1033⟧](https://pypi.org/project/langchain-delegare/) |
| [⟦T510⟧](https://github.com/screwtapeai/pay-safely) | [  ⟦T1034⟧](https://pypi.org/project/screwtape-pay-safely/) |
| [⟦T511⟧](https://toolstem.com) | [  ⟦T1035⟧](https://pypi.org/project/langchain-toolstem/) |
| [⟦T512⟧](https://agentsvc.io/docs/langchain) | [  ⟦T1036⟧](https://pypi.org/project/agentsvc/) |
| [⟦T513⟧](https://pypi.org/project/searchfragments/) | [  ⟦T1037⟧](https://pypi.org/project/searchfragments/) |
| [⟦T514⟧](https://github.com/Minns-ai/langgraph-minnsdb#readme) | [  ⟦T1038⟧](https://pypi.org/project/langgraph-minnsdb/) |
| [⟦T515⟧](https://tempguru.co/ai-agents) | [  ⟦T1039⟧](https://pypi.org/project/tempguru/) |
| [⟦T516⟧](https://hlido.eu/docs/) | [  ⟦T1040⟧](https://pypi.org/project/hlido-trust/) |
| [⟦T517⟧](https://docs.maqpna.com/sdk/framework-adapters/#langchain) | [  ⟦T1041⟧](https://pypi.org/project/kosa8-maqpna/) |
| [⟦T518⟧](https://github.com/scoutwyze-max/scoutwyze-compute/blob/main/examples/README.md) | [  ⟦T1042⟧](https://pypi.org/project/scoutwyze-compute/) |
| [⟦T519⟧](https://github.com/Vovala14/CAEL/tree/codex/agent-provenance/examples/agent_provenance) | [  ⟦T1043⟧](https://pypi.org/project/cael-provenance-bridge/) |
| [⟦T520⟧](https://docs.hashlock.markets/) | [  ⟦T1044⟧](https://pypi.org/project/langchain-hashlock/) |
| [⟦T521⟧](https://github.com/Mart-API/langchain-mart#readme) | [  ⟦T1045⟧](https://pypi.org/project/langchain-mart/) |
| [⟦T522⟧](https://agentlair.dev/docs) |不适用 |
| [⟦T523⟧](https://browserless.io) |不适用 |
| [⟦T524⟧](https://huangtingflux.com/integrations/langchain) |不适用 |
| [⟦T525⟧](https://github.com/KaiCalls/kaicalls-python/tree/main/langchain-kaicalls#readme) |不适用 |
| [⟦T526⟧](/oss/python/integrations/tools/stagehand) |不适用 |
| [⟦T527⟧](https://github.com/trustscoreagent/trustscoreagent/tree/main/integrations/langchain-trustscoreagent#readme) |不适用 |

> [!注意]
>
> 如果您想贡献集成，请参阅[Contributing integrations](/oss/python/contributing#add-a-new-integration)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/tools/index.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。