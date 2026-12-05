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
| [Amazon Bedrock AgentCore Web Search](/oss/python/integrations/tools/bedrock_agentcore_web_search) |按使用付费 (AWS) |标题、URL、发布日期、摘录 |
| [BrightData SERP](https://docs.brightdata.com/scraping-automation/serp-api/introduction) |按成功请求付费 | URL、摘要、标题、搜索排名 |
| [cloro](https://cloro.dev/docs) |每月 500 个免费积分，无卡 | URL、片段、标题、答案 |
| [ContextSearch](https://docs.context.dev) |免费套餐可用 | URL、标题、描述、页面内容 |
| [Crawleo](https://crawleo.dev/integrations/langchain) |付费| URL、片段、副驾驶答案、侧边栏、标题、发布日期、站点链接、页面内容 |
| [CrustAPI](https://crustapi.com/docs) |每月 3,000 个免费积分，无卡 | URL、标题、摘要、地图、新闻、购物、图像、视频、地点、学者、专利、LinkedIn |
| [Dealport](https://github.com/Dealport-HQ/dealport) | 5.00 美元免费起始余额； $0.00 市场规模 (`preview_companies`)，即用即付记录 (\$0.01) |被引用的美国私营公司记录、纽约市商业和多户建筑记录、主要公开归档引用以及经过验证的业主联系方式（`dealport.tools.langchain_tools` 或 `https://app.dealport.com/api/mcp`）|
| [Diffbot](https://github.com/diffbot/langchain-diffbot#diffbotwebsearchtool) |免费套餐（10 万次搜索/月）| URL、片段、标题、日期、知识图（组织、新闻、人物、地点、交易）|
| [Exa Search](/oss/python/integrations/tools/exa_search) |每月 1000 次免费搜索 |网址、作者、标题、发布日期 || [Firecrawl Search](https://docs.firecrawl.dev/integrations/langchain) |每月 1,000 个免费积分 | URL、标题、描述、日期、新闻、图像 |
| [Google Search](/oss/python/integrations/tools/google_search) |付费| URL、片段、标题 |
| [iFlow Search](https://platform.iflow.cn/) |付费| URL、标题、摘要、日期 |
| [Keenable](https://docs.keenable.ai/integrations/langchain) |提供免费无钥匙套餐 |标题、URL、摘要（页面文本）、发布日期、索引日期；用于获取的页面降价 |
| [Linkup Search](https://github.com/LinkupPlatform/langchain-linkup) |每月 2000 次免费搜索 |网址、内容、来源 |
| [Octen](https://docs.octen.ai) |付费|标题、URL、突出显示、作者、发布时间 |
| [Mixpeek](https://docs.mixpeek.com/agent-integrations/langchain) |免费套餐可用 |多模态搜索结果（视频、图像、音频、文档）|
| [Nia Toolkit](https://github.com/nozomio-labs/nia-langchain) |免费套餐可用 |代码、文档、元数据、来源 |
| [Nimble Search](https://docs.nimbleway.com/integrations/connectors/langchain) |免费试用 |网址、内容、标题 |
| [Nimble Web Search Agents](https://docs.nimbleway.com/integrations/connectors/langchain#agent-api-v2-web-search-agents) |免费试用 |研究答案，来源|
| [Olostep Search](https://docs.olostep.com/integrations/langchain) | 500 个免费积分，然后付费计划 | URL、标题、描述、页面内容 |
| [Oxylabs Web API Search](https://github.com/oxylabs/langchain-oxylabs#web-api) |免费试用，然后按月计划 | URL、标题、片段 |
| [Parallel Search](/oss/python/integrations/tools/parallel_search) |付费|网址、标题、摘录 |
| [Perplexity Search](/oss/python/integrations/tools/perplexity_search) |付费（每月免费套餐）| URL、标题、摘要、日期、上次更新 |
| [Search1API Search](https://www.search1api.com/docs/integrations/langchain#search) |注册即可获得 100 个免费积分，无需信用卡 | URL、标题、片段、内容、图像 |
| [SearchApi](https://www.searchapi.io/docs/google) |每月 100 次免费搜索 | URL、片段、标题、答案框、知识图 || [Serpbit Search](https://serpbit.com/custom-search-api-alternative/#frameworks) |每月 1,000 次免费搜索，无卡 | URL、片段、标题 |
| [Scavio](https://scavio.dev/docs/langchain) | 50 个免费积分即可开始 | URL、标题、片段、知识图、产品、视频、成绩单、社交帖子和个人资料、职位发布和薪资、房地产列表、旅行和酒店库存、应用程序商店列表、广告库创意、软件评论、本地业务数据、监管备案、提取的页面内容 |
| [TalorData SERP](https://docs.talordata.com/serp-api/integration/sdk-integration/how-to-set-up-talordata-with-langchain) |付费|标题、URL、摘要、位置、知识图谱、答案框、AI 概述 |
| [Tavily Search](/oss/python/integrations/tools/tavily_search) |每月 1000 次免费搜索 | URL、内容、标题、图像、答案 |
| [Webz News Search](https://docs.webz.io/docs/webz/news-search-api-mcp) |每月免费 5 美元（约 1,400 次搜索），然后即用即付 |标题、URL、主图像、发布日期、内容摘录、分数、情绪、主题、人物、组织、位置、股票代码、政治偏见、域名排名 |
| [Apify](https://docs.apify.com/integrations/langchain) |免费套餐，按次付费（因演员而异）| Actor 输出（因 Actor 而异）|
| [Xpoz](https://www.xpoz.ai/docs) |免费套餐可用 |帖子、用户个人资料、评论、参与度指标（Twitter/X、Instagram、Reddit、TikTok）|
| [You.com Search](https://you.com/docs/integrations/langchain) |注册时可获赠 100 美元积分 | URL、标题、页面内容 |
| [Querit](https://querit.com/docs) |注册后每月可免费搜索 1000 次 | URL、片段、标题、页面年龄、站点名称、站点图标 || [SerpApi Search Tools](https://serpapi.github.io/serpapi-search-tools-python/docs/sdk-examples/langchain.html) |每月 250 次免费搜索 | URL、标题、摘要、答案框、知识图、AI 概述 |

## 代码解释器

下表显示了可用作代码解释器的工具：

|工具/工具包 |支持的语言 |沙盒寿命 |支持文件上传 |返回类型 |支持自托管 |
| - | - | - | - | - | - |
| [Amazon Bedrock AgentCore Code Interpreter](/oss/python/integrations/tools/bedrock_agentcore_code_interpreter) | Python、JavaScript、TypeScript |可配置（最长 8 小时）| ✅ |文本、图像、文件 | ❌ |
| [Azure Container Apps dynamic sessions](/oss/python/integrations/tools/azure_dynamic_sessions) |蟒蛇 | 1 小时 | ✅ |文字、图像 | ❌ |
| [Capsule Code Interpreter](https://github.com/mavdol/langchain-capsule) | Python、JavaScript |无状态或基于会话 | ✅（REPL 工具）|文字| ✅ |

## 生产力

下表显示了可用于在生产力工具中自动执行任务的工具：|工具/工具包 |定价|
| - | - |
| [Gmail Toolkit](/oss/python/integrations/tools/google_gmail) |免费，每个用户每秒的配额单位限制为 250 |
| [GoodSender Toolkit](https://goodsender.com/docs) |免费套餐（100,000 封电子邮件/月），无需信用卡 |
| [AgentLine Toolkit](https://docs.agentline.cloud) |一次性 2 美元/号码，每分钟通话 0.10 美元，即用即付 |
| [AgentMail Toolkit](https://docs.agentmail.to/) |免费套餐可用，之后有 [pay-as-you-go pricing](https://agentmail.to) |
| [AgenticEmail Toolkit](https://agenticemail.dev/docs) |免费套餐可用，之后有 [paid plans](https://agenticemail.dev/pricing) |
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
| [BrightData Unlocker](https://docs.brightdata.com/scraping-automation/web-unlocker/introduction) |按量付费 | ❌ |
| [BrightData Web Scraper API](https://docs.brightdata.com/datasets/scrapers/overview) |按量付费 | ❌ |
| [Browser Use](/oss/python/integrations/providers/browser_use) |按量付费 | ✅ |
| [Browserless](https://browserless.io) |免费套餐，之后提供基于使用的计划 | ✅ |
| [Context.dev](https://docs.context.dev) |免费套餐可用 | ❌ |
| [Stagehand](/oss/python/integrations/tools/stagehand) |开源/浏览器库按需付费 | ✅ |
| [Ceki](https://ceki.me) |自模式自由；市场 $0.01/分钟 USDC | ✅ |
| [ClawFetch](https://github.com/clawfetch/integrations#readme) |通过 x402 按次付费（USDC on Base，0.001 美元获取 0.02 美元研究）；没有注册 | ❌ |
| [Firecrawl](https://docs.firecrawl.dev) |免费套餐可用 | ❌ |
| [Hyperbrowser Browser Agent Tools](https://docs.hyperbrowser.ai/) |免费试用，享受固定费率计划和预付费积分 | ✅ |
| [Hyperbrowser Web Scraping Tools](https://docs.hyperbrowser.ai/) |免费试用，享受固定费率计划和预付费积分 | ❌ |
| [KeenableFetch](https://docs.keenable.ai/integrations/langchain) |提供免费无钥匙套餐 | ❌ |
| [Manifest](https://omfang.io/manifest-docs) |免费套餐可用 | ❌ |
| [MrScraper](https://docs.mrscraper.com) |付费| ❌ || [Oya Browser](https://oyabrowser.com/docs/sdk) |免费桌面应用程序和 1 小时云浏览器；付费云和自托管| ✅ |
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
| [Axiora](https://axiora.dev/docs) |免费 API 密钥 |来自 EDINET 文件、健康评分、筛查和英文文件翻译的日本上市公司财务信息。 |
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
| [Tonic Textual](https://textual.tonic.ai) |需要帐号 |检测、提取、合成或标记文本、JSON、HTML 和文件中的 PII。 || [ERC-8004](https://github.com/Conrad-sudo/langchain-erc8004) |免费|在将工作委派给 ERC-8004 代理之前对其进行审查：根据其发布的注册文件验证其链上身份，读取指定审阅者的声誉反馈，并准备注册表写入作为执行计划。 |
| [Fizzl](https://fizzl.eu/agents/python/) |免费快速检查；每次调用完整支票 $0.01–$0.02 (x402) |在代理签名之前检查交易、代币批准或签名（绿色/橙色/红色，说明原因，加上交易模拟）、购买之前的代币、钱包的开放批准以及支付之前的已付费 x402 端点。 |

## 媒体生成

下表显示了生成视频、图像或音频资源的工具：|工具/工具包 |定价|能力|
| - | - | - |
| [Magic Hour](https://docs.magichour.ai) |免费套餐（400 积分 + 100/天）|使用 Sora 2、Veo 3.1、Kling 3.0、WAN 2.2、GPT-image、Nano Banana Pro 进行文本到视频、图像到视频和图像生成。同步和异步，返回 URL 或本地下载。 |
| [PopNow](https://popnow.ai/docs/langchain) |以美元即用即付，每次通话首先报价 |使用 Nano Banana、GPT Image、Seedream、Kling、MiniMax H3、Seedance、Wan、Suno 和 Gemini TTS 进行图像生成和编辑、文本到视频、图像到视频、音乐和文本到语音。同步和异步，返回 URL。 |

## 所有工具和工具包|整合|下载 |
| :- | :- |
| [⟦T4⟧](/oss/python/integrations/tools/google_imagen) | [  ⟦T459⟧](https://pypi.org/project/langchain-google-vertexai/) |
| [⟦T5⟧](/oss/python/integrations/tools/google_gmail) | [  ⟦T460⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T6⟧](/oss/python/integrations/tools/google_calendar) | [  ⟦T461⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T7⟧](/oss/python/integrations/tools/google_cloud_texttospeech) | [  ⟦T462⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T8⟧](/oss/python/integrations/tools/google_search) | [  ⟦T463⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T9⟧](/oss/python/integrations/tools/bedrock_agentcore_browser) | [  ⟦T464⟧](https://pypi.org/project/langchain-aws/) |
| [⟦T10⟧](/oss/python/integrations/tools/bedrock_agentcore_code_interpreter) | [  ⟦T465⟧](https://pypi.org/project/langchain-aws/) |
| [⟦T11⟧](/oss/python/integrations/tools/bedrock_agentcore_web_search) | [  ⟦T466⟧](https://pypi.org/project/langchain-aws/) |
| [⟦T12⟧](/oss/python/integrations/tools/tavily_crawl) | [  ⟦T467⟧](https://pypi.org/project/langchain-tavily/) |
| [⟦T13⟧](/oss/python/integrations/tools/tavily_extract) | [  ⟦T468⟧](https://pypi.org/project/langchain-tavily/) |
| [⟦T14⟧](/oss/python/integrations/tools/tavily_map) | [  ⟦T469⟧](https://pypi.org/project/langchain-tavily/) |
| [⟦T15⟧](/oss/python/integrations/tools/tavily_search) | [  ⟦T470⟧](https://pypi.org/project/langchain-tavily/) |
| [⟦T16⟧](/oss/python/integrations/tools/azure_logic_apps) | [  ⟦T471⟧](https://pypi.org/project/langchain-azure-ai/) |
| [⟦T17⟧](/oss/python/integrations/tools/azure_ai) | [  ⟦T472⟧](https://pypi.org/project/langchain-azure-ai/) |
| [⟦T18⟧](/oss/python/integrations/tools/azure_ai_services) | [  ⟦T473⟧](https://pypi.org/project/langchain-azure-ai/) |
| [⟦T19⟧](/oss/python/integrations/tools/databricks) | [  ⟦T474⟧](https://pypi.org/project/databricks-langchain/) |
| [⟦T20⟧](/oss/python/integrations/tools/composio) | [  ⟦T475⟧](https://pypi.org/project/composio-langchain/) |
| [⟦T21⟧](/oss/python/integrations/tools/ibm_watsonx_sql) | [  ⟦T476⟧](https://pypi.org/project/langchain-ibm/) ​​|
| [⟦T22⟧](/oss/python/integrations/tools/ibm_watsonx) | [  ⟦T477⟧](https://pypi.org/project/langchain-ibm/) |
| [⟦T23⟧](/oss/python/integrations/tools/perplexity_search) | [  ⟦T478⟧](https://pypi.org/project/langchain-perplexity/) |
| [⟦T24⟧](/oss/python/integrations/tools/oracleai) | [  ⟦T479⟧](https://pypi.org/project/langchain-oracledb/) |
| [⟦T25⟧](/oss/python/integrations/tools/exa_search) | [  ⟦T480⟧](https://pypi.org/project/langchain-exa/) |
| [⟦T26⟧](/oss/python/integrations/tools/parallel_extract) | [  ⟦T481⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T27⟧](/oss/python/integrations/tools/parallel_findall) | [  ⟦T482⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T28⟧](/oss/python/integrations/tools/parallel_monitor) | [  ⟦T483⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T29⟧](/oss/python/integrations/tools/parallel_search) | [  ⟦T484⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T30⟧](/oss/python/integrations/tools/parallel_task) | [  ⟦T485⟧](https://pypi.org/project/langchain-parallel/) |
| [⟦T31⟧](/oss/python/integrations/tools/azure_dynamic_sessions) | [  ⟦T486⟧](https://pypi.org/project/langchain-azure-dynamic-sessions/) |
| [⟦T32⟧](https://docs.scalekit.com/agentkit/quickstart/) | [  ⟦T487⟧](https://pypi.org/project/scalekit-sdk-python/) |
| [⟦T33⟧](/oss/python/integrations/tools/upstage_groundedness_check) | [  ⟦T488⟧](https://pypi.org/project/langchain-upstage/) |
| [⟦T34⟧](https://docs.apify.com/integrations/langchain) | [  ⟦T489⟧](https://pypi.org/project/langchain-apify/) |
| [⟦T35⟧](https://docs.webrouter.net/integrations#langchain) | [  ⟦T490⟧](https://pypi.org/project/webrouter/) |
| [⟦T36⟧](https://github.com/skynetcmd/m3-memory/blob/main/docs/integrations/LANGCHAIN.md) | [  ⟦T491⟧](https://pypi.org/project/m3-memory/) |
| [⟦T37⟧](https://docs.getsemantica.ai/integrations/langchain) | [  ⟦T492⟧](https://pypi.org/project/semantica/) |
| [⟦T38⟧](https://docs.getsemantica.ai/integrations/langchain) | [  ⟦T493⟧](https://pypi.org/project/semantica/) |
| [⟦T39⟧](https://github.com/emmanuelorta/crawlcheck-core/tree/main/sdk-python#langchain-and-llamaindex-1100) | [  ⟦T494⟧](https://pypi.org/project/crawlcheck/) |
| [⟦T40⟧](/oss/python/integrations/tools/stripe) | [  ⟦T495⟧](https://pypi.org/project/stripe-agent-toolkit/) |
| [⟦T41⟧](https://github.com/memgraph/langchain-memgraph) | [  ⟦T496⟧](https://pypi.org/project/langchain-memgraph/) |
| [⟦T42⟧](/oss/python/integrations/tools/stripe) | [  ⟦T497⟧](https://pypi.org/project/stripe-agent-toolkit/) |
| [⟦T43⟧](https://github.com/gazoy/langchain-foliant#readme) | [  ⟦T498⟧](https://pypi.org/project/langchain-foliant/) |
| [⟦T44⟧](/oss/python/integrations/tools/google_drive) | [  ⟦T499⟧](https://pypi.org/project/langchain-googledrive/) |
| [⟦T45⟧](https://bowmark.ai/docs/langchain) | [  ⟦T500⟧](https://pypi.org/project/langchain-bowmark/) |
| [⟦T46⟧](https://pypi.org/project/langchain-compass/) | [  ⟦T501⟧](https://pypi.org/project/langchain-compass/) |
| [⟦T47⟧](https://fizzl.eu/agents/python/) | [  ⟦T502⟧](https://pypi.org/project/fizzl/) |
| [⟦T48⟧](/oss/python/integrations/tools/mcp_toolbox) | [  ⟦T503⟧](https://pypi.org/project/toolbox-langchain/) |
| [⟦T49⟧](https://adeu.ai) | [  ⟦T504⟧](https://pypi.org/project/langchain-adeu/) |
| [⟦T50⟧](https://github.com/arcmira/integrations/tree/master/packages/langchain-python) | [  ⟦T505⟧](https://pypi.org/project/langchain-arcmira/) |
| [⟦T51⟧](/oss/python/integrations/tools/cdp_agentkit) | [  ⟦T506⟧](https://pypi.org/project/coinbase-agentkit-langchain/) |
| [⟦T52⟧](https://docs.firecrawl.dev) | [  ⟦T507⟧](https://pypi.org/project/langchain-firecrawl/) |
| [⟦T53⟧](https://github.com/LinkupPlatform/langchain-linkup) | [  ⟦T508⟧](https://pypi.org/project/langchain-linkup/) |
| [⟦T54⟧](https://docs.pexafy.com/langchain) | [  ⟦T509⟧](https://pypi.org/project/langchain-pexafy/) |
| [⟦T55⟧](https://scavio.dev/docs/langchain) | [  ⟦T510⟧](https://pypi.org/project/langchain-scavio/) || [⟦T56⟧](https://github.com/ScrapeGraphAI/langchain-scrapegraph) | [  ⟦T511⟧](https://pypi.org/project/langchain-scrapegraph/) |
| [⟦T57⟧](https://github.com/Shikenso-Analytics/langchain-taiga) | [  ⟦T512⟧](https://pypi.org/project/langchain-taiga/) |
| [⟦T58⟧](https://pypi.org/project/langchain-alex/) | [  ⟦T513⟧](https://pypi.org/project/langchain-alex/) |
| [⟦T59⟧](https://github.com/botsrated/botsrated/tree/main/integrations/langchain) | [  ⟦T514⟧](https://pypi.org/project/langchain-botsrated/) |
| [⟦T60⟧](https://docs.brightdata.com/scraping-automation/serp-api/introduction) | [  ⟦T515⟧](https://pypi.org/project/langchain-brightdata/) |
| [⟦T61⟧](https://docs.brightdata.com/scraping-automation/web-unlocker/introduction) | [  ⟦T516⟧](https://pypi.org/project/langchain-brightdata/) |
| [⟦T62⟧](https://docs.brightdata.com/datasets/scrapers/overview) | [  ⟦T517⟧](https://pypi.org/project/langchain-brightdata/) |
| [⟦T63⟧](https://github.com/Decodo/langchain/tree/master/libs/partners/decodo) | [  ⟦T518⟧](https://pypi.org/project/langchain-decodo/) |
| [⟦T64⟧](https://github.com/Decodo/langchain/tree/master/libs/partners/decodo) | [  ⟦T519⟧](https://pypi.org/project/langchain-decodo/) |
| [⟦T65⟧](https://docs.dexpaprika.com) | [  ⟦T520⟧](https://pypi.org/project/langchain-dexpaprika/) |
| [⟦T66⟧](https://github.com/rocosen/langchain-flashdata) | [  ⟦T521⟧](https://pypi.org/project/langchain-flashdata/) |
| [⟦T67⟧](https://docs.hindsight.vectorize.io/sdks/integrations/langgraph) | [  ⟦T522⟧](https://pypi.org/project/hindsight-langgraph/) |
| [⟦T68⟧](https://github.com/agentbeacon-hq/clients) | [  ⟦T523⟧](https://pypi.org/project/langchain-openpath/) |
| [⟦T69⟧](https://replylayer.ai/docs/guides/langchain) | [  ⟦T524⟧](https://pypi.org/project/langchain-replylayer/) |
| [⟦T70⟧](https://pypi.org/project/langchain-send21/) | [  ⟦T525⟧](https://pypi.org/project/langchain-send21/) |
| [⟦T71⟧](https://serpex.dev/docs) | [  ⟦T526⟧](https://pypi.org/project/langchain-serpex-python/) |
| [⟦T72⟧](https://synmerco.com/docs) | [  ⟦T527⟧](https://pypi.org/project/synmerco-langchain/) |
| [⟦T73⟧](https://urlpipe.dev/integrations/langchain) | [  ⟦T528⟧](https://pypi.org/project/langchain-urlpipe/) |
| [⟦T74⟧](https://github.com/ADS4GPTs/ads4gpts) | [  ⟦T529⟧](https://pypi.org/project/ads4gpts-langchain/) |
| [⟦T75⟧](https://github.com/thyn-ai/algenta-integrations/tree/main/python/langchain-algenta#readme) | [  ⟦T530⟧](https://pypi.org/project/langchain-algenta/) |
| [⟦T76⟧](https://anakin.io/docs/documentation) | [  ⟦T531⟧](https://pypi.org/project/langchain-anakin/) |
| [⟦T77⟧](https://docs.atomicmail.ai/langchain) | [  ⟦T532⟧](https://pypi.org/project/langchain-atomicmail/) |
| [⟦T78⟧](https://cloro.dev/docs/) | [  ⟦T533⟧](https://pypi.org/project/langchain-cloro/) |
| [⟦T79⟧](https://docs.dexpaprika.com) | [  ⟦T534⟧](https://pypi.org/project/langchain-dexpaprika/) |
| [⟦T80⟧](https://e2a.dev) | [  ⟦T535⟧](https://pypi.org/project/e2a/) |
| [⟦T81⟧](https://github.com/MehdiZare/langchain-fmp-data) | [  ⟦T536⟧](https://pypi.org/project/langchain-fmp-data/) |
| [⟦T82⟧](https://docs.goodmem.ai) | [  ⟦T537⟧](https://pypi.org/project/langchain-goodmem/) |
| [⟦T83⟧](https://dev.writer.com/home/introduction) | [  ⟦T538⟧](https://pypi.org/project/langchain-writer/) |
| [⟦T84⟧](https://github.com/edtool79-collab/hirepulse-open-source#langchain-and-crewai-gateway-tools-030) | [  ⟦T539⟧](https://pypi.org/project/hirepulse-tools/) |
| [⟦T85⟧](https://docs.nimbleway.com/integrations/connectors/langchain) | [  ⟦T540⟧](https://pypi.org/project/langchain-nimble/) |
| [⟦T86⟧](https://docs.nimbleway.com/integrations/connectors/langchain) | [  ⟦T541⟧](https://pypi.org/project/langchain-nimble/) |
| [⟦T87⟧](https://10ml.com/perfume-mcp-server) | [  ⟦T542⟧](https://pypi.org/project/langchain-10ml-perfume/) |
| [⟦T88⟧](https://langchain-prolog.readthedocs.io/en/stable/) | [  ⟦T543⟧](https://pypi.org/project/langchain-prolog/) |
| [⟦T89⟧](https://pypi.org/project/langchain-swarmmemo/) | [  ⟦T544⟧](https://pypi.org/project/langchain-swarmmemo/) |
| [⟦T90⟧](https://www.maximem.ai/) | [  ⟦T545⟧](https://pypi.org/project/maximem-synap-langchain/) |
| [⟦T91⟧](https://github.com/tanod-labs/integrations/tree/main/langchain) | [  ⟦T546⟧](https://pypi.org/project/langchain-tanod/) |
| [⟦T92⟧](https://github.com/sriram7737/pramagent) | [  ⟦T547⟧](https://pypi.org/project/pramagent/) |
| [⟦T93⟧](https://github.com/econdash/econdash-python/blob/main/packages/langchain-econdash/README.md) | [  ⟦T548⟧](https://pypi.org/project/langchain-econdash/) |
| [⟦T94⟧](https://github.com/verdixapi/langchain-verdix#readme) | [  ⟦T549⟧](https://pypi.org/project/langchain-verdix/) |
| [⟦T95⟧](https://docs.apiverve.com/integrations/langchain) | [  ⟦T550⟧](https://pypi.org/project/langchain-apiverve/) |
| [⟦T96⟧](https://specstream.ai/docs/langchain) | [  ⟦T551⟧](https://pypi.org/project/langchain-specstream/) |
| [⟦T97⟧](https://github.com/datumline/datumline-agent-guard#langchain) | [  ⟦T552⟧](https://pypi.org/project/datumline-agent-guard/) |
| [⟦T98⟧](https://you.com/docs/integrations/langchain) | [  ⟦T553⟧](https://pypi.org/project/langchain-youdotcom/) |
| [⟦T99⟧](https://gatecoreai.com/docs/) | [  ⟦T554⟧](https://pypi.org/project/gatecore-langchain/) |
| [⟦T100⟧](https://github.com/SpaceFrontiers/machinelibrary-integrations/tree/main/python/langchain-machinelibrary) | [  ⟦T555⟧](https://pypi.org/project/langchain-machinelibrary/) |
| [⟦T101⟧](https://github.com/beepboop2025/langchain-financial-evidence#readme) | [  ⟦T556⟧](https://pypi.org/project/langchain-financial-evidence/) |
| [⟦T102⟧](https://github.com/colesmcintosh/langchain-salesforce) | [  ⟦T557⟧](https://pypi.org/project/langchain-salesforce/) |
| [⟦T103⟧](https://reefapi.com/docs/langchain) | [  ⟦T558⟧](https://pypi.org/project/langchain-reefapi/) |
| [⟦T104⟧](https://www.newscatcherapi.com/docs/web-search-api/integrations/langchain) | [  ⟦T559⟧](https://pypi.org/project/langchain-catchall/) |
| [⟦T105⟧](https://github.com/diffbot/langchain-diffbot#chatdiffbot) | [  ⟦T560⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T106⟧](https://github.com/diffbot/langchain-diffbot#agent-tools) | [  ⟦T561⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T107⟧](https://github.com/diffbot/langchain-diffbot#agent-tools) | [  ⟦T562⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T108⟧](https://github.com/diffbot/langchain-diffbot#extract-a-url) | [  ⟦T563⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T109⟧](https://github.com/diffbot/langchain-diffbot#agent-tools) | [  ⟦T564⟧](https://pypi.org/project/langchain-diffbot/) || [⟦T110⟧](https://github.com/diffbot/langchain-diffbot#agent-tools) | [  ⟦T565⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T111⟧](https://github.com/diffbot/langchain-diffbot#diffbotwebsearchtool) | [  ⟦T566⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T112⟧](https://github.com/olostep-api/langchain-olostep#readme) | [  ⟦T567⟧](https://pypi.org/project/langchain-olostep/) |
| [⟦T113⟧](https://mesharc.dev/docs/langchain) | [  ⟦T568⟧](https://pypi.org/project/langchain-mesharc/) |
| [⟦T114⟧](https://mesharc.dev/docs/langchain) | [  ⟦T569⟧](https://pypi.org/project/langchain-mesharc/) |
| [⟦T115⟧](https://agentsearchhq.com/blog/langchain-agent-search-then-read-page) | [  ⟦T570⟧](https://pypi.org/project/langchain-agentsearch/) |
| [⟦T116⟧](https://www.hyperbrowser.ai/docs/home) | [  ⟦T571⟧](https://pypi.org/project/langchain-hyperbrowser/) |
| [⟦T117⟧](https://www.hyperbrowser.ai/docs/home) | [  ⟦T572⟧](https://pypi.org/project/langchain-hyperbrowser/) |
| [⟦T118⟧](https://github.com/WaveSpeedAI/langchain-wavespeed) | [  ⟦T573⟧](https://pypi.org/project/langchain-wavespeed/) |
| [⟦T119⟧](https://github.com/WaveSpeedAI/langchain-wavespeed) | [  ⟦T574⟧](https://pypi.org/project/langchain-wavespeed/) |
| [⟦T120⟧](https://github.com/WaveSpeedAI/langchain-wavespeed) | [  ⟦T575⟧](https://pypi.org/project/langchain-wavespeed/) |
| [⟦T121⟧](https://github.com/Minns-ai/langgraph-minnsdb#readme) | [  ⟦T576⟧](https://pypi.org/project/langgraph-minnsdb/) |
| [⟦T122⟧](https://docs.mrscraper.com) | [  ⟦T577⟧](https://pypi.org/project/langchain-mrscraper/) |
| [⟦T123⟧](https://github.com/Thordata/langchain-thordata) | [  ⟦T578⟧](https://pypi.org/project/langchain-thordata/) |
| [⟦T124⟧](https://github.com/robocorp/robocorp) | [  ⟦T579⟧](https://pypi.org/project/langchain-robocorp/) |
| [⟦T125⟧](https://docs.ampersend.ai) | [  ⟦T580⟧](https://pypi.org/project/langchain-ampersend/) |
| [⟦T126⟧](https://github.com/lachy3433/langchain-contextfetch#readme) | [  ⟦T581⟧](https://pypi.org/project/langchain-contextfetch/) |
| [⟦T127⟧](https://github.com/clawfetch/integrations#readme) | [  ⟦T582⟧](https://pypi.org/project/langchain-clawfetch/) |
| [⟦T128⟧](https://omfang.io/manifest-docs) | [  ⟦T583⟧](https://pypi.org/project/manifest-api/) |
| [⟦T129⟧](https://github.com/User0856/snaprender-integrations/tree/main/langchain) | [  ⟦T584⟧](https://pypi.org/project/langchain-snaprender/) |
| [⟦T130⟧](https://webextract.dev/docs/langchain) | [  ⟦T585⟧](https://pypi.org/project/langchain-webextract/) |
| [⟦T131⟧](https://github.com/FeraTerra/feraterra-sdk#readme) | [  ⟦T586⟧](https://pypi.org/project/feraterra-sdk/) |
| [⟦T132⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/gpt-image) | [  ⟦T587⟧](https://pypi.org/project/langchain-gpt-image-acedatacloud/) |
| [⟦T133⟧](https://www.lians.ai) | [  ⟦T588⟧](https://pypi.org/project/lians-sdk/) |
| [⟦T134⟧](https://github.com/hanshs474/langchain-freeimagetovideo) | [  ⟦T589⟧](https://pypi.org/project/langchain-freeimagetovideo/) |
| [⟦T135⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/happyhorse) | [  ⟦T590⟧](https://pypi.org/project/langchain-happyhorse-acedatacloud/) |
| [⟦T136⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/nano-banana) | [  ⟦T591⟧](https://pypi.org/project/langchain-nano-banana-acedatacloud/) |
| [⟦T137⟧](https://specstream.ai/docs/langchain) | [  ⟦T592⟧](https://pypi.org/project/langchain-specstream/) |
| [⟦T138⟧](https://docs.zerogpu.ai) | [  ⟦T593⟧](https://pypi.org/project/langchain-zerogpu/) |
| [⟦T139⟧](https://docs.hydrafetch.com) | [  ⟦T594⟧](https://pypi.org/project/langchain-hydrafetch/) |
| [⟦T140⟧](https://github.com/kironovlaziz-del/provenza/blob/main/docs/integrations.md#langchain) | [  ⟦T595⟧](https://pypi.org/project/provenza/) |
| [⟦T141⟧](https://github.com/tubeagentkit/langchain-getyoutubetranscript#readme) | [  ⟦T596⟧](https://pypi.org/project/langchain-getyoutubetranscript/) |
| [⟦T142⟧](https://github.com/ourresearch/langchain-openalex#readme) | [  ⟦T597⟧](https://pypi.org/project/langchain-openalex/) |
| [⟦T143⟧](https://www.search1api.com/docs/integrations/langchain) | [  ⟦T598⟧](https://pypi.org/project/search1api-langchain/) |
| [⟦T144⟧](https://github.com/wayza-protocol/wayza-js/tree/main/packages/langchain-wayza) | [  ⟦T599⟧](https://pypi.org/project/langchain-wayza/) |
| [⟦T145⟧](https://docs.upload-post.com/guides/langchain) | [  ⟦T600⟧](https://pypi.org/project/langchain-upload-post/) |
| [⟦T146⟧](https://mixpeek.com/docs/agent-integrations/langchain) | [  ⟦T601⟧](https://pypi.org/project/langchain-mixpeek/) |
| [⟦T147⟧](https://kavel.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T602⟧](https://pypi.org/project/langchain-kavel/) |
| [⟦T148⟧](https://aigifmaker.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T603⟧](https://pypi.org/project/langchain-aigifmaker/) |
| [⟦T149⟧](https://pinkwallet.com/agentic/connect/langchain/) | [  ⟦T604⟧](https://pypi.org/project/langchain-pink/) |
| [⟦T150⟧](https://github.com/Mart-API/langchain-mart#readme) | [  ⟦T605⟧](https://pypi.org/project/langchain-mart/) |
| [⟦T151⟧](https://optionsahoy.com/for-agents) | [  ⟦T606⟧](https://pypi.org/project/optionsahoy-langchain/) |
| [⟦T152⟧](/oss/python/integrations/tools/discord) | [  ⟦T607⟧](https://pypi.org/project/langchain-discord/) |
| [⟦T153⟧](https://blopus.ai/docs/) | [  ⟦T608⟧](https://pypi.org/project/langchain-blopus/) |
| [⟦T154⟧](https://blopus.ai/docs/) | [  ⟦T609⟧](https://pypi.org/project/langchain-blopus/) |
| [⟦T155⟧](https://linkdigest.dev/docs#frameworks) | [  ⟦T610⟧](https://pypi.org/project/linkdigest-mcp/) |
| [⟦T156⟧](https://docs.valyu.ai/home) | [  ⟦T611⟧](https://pypi.org/project/langchain-valyu/) |
| [⟦T157⟧](https://veida.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T612⟧](https://pypi.org/project/langchain-veida/) |
| [⟦T158⟧](https://github.com/fodda-ai/langchain-fodda#readme) | [  ⟦T613⟧](https://pypi.org/project/langchain-fodda/) |
| [⟦T159⟧](https://flowspeech.io/docs) | [  ⟦T614⟧](https://pypi.org/project/langchain-flowspeech/) |
| [⟦T160⟧](https://mnki.com/docs/integrations#frameworks) | [  ⟦T615⟧](https://pypi.org/project/langchain-mnki/) |
| [⟦T161⟧](https://docs.lobstr.io/langchain) | [  ⟦T616⟧](https://pypi.org/project/lobstrio/) |
| [⟦T162⟧](https://github.com/tanvoai/langchain-tanvo#readme) | [  ⟦T617⟧](https://pypi.org/project/langchain-tanvo/) |
| [⟦T163⟧](https://github.com/EXboys/langchain-skilllite) | [  ⟦T618⟧](https://pypi.org/project/langchain-skilllite/) || [⟦T164⟧](https://github.com/Conrad-sudo/langchain-uniswap-v2) | [  ⟦T619⟧](https://pypi.org/project/langchain-uniswap-v2/) |
| [⟦T165⟧](https://skim402.com/docs) | [  ⟦T620⟧](https://pypi.org/project/langchain-skim/) |
| [⟦T166⟧](https://pushary.com/docs/agents/build/langgraph?utm_source=langchain\&utm_medium=integration-directory\&utm_campaign=pushary-langgraph-py) | [  ⟦T621⟧](https://pypi.org/project/pushary-langgraph/) |
| [⟦T167⟧](https://github.com/dong7812/dompruner-py) | [  ⟦T622⟧](https://pypi.org/project/dompruner/) |
| [⟦T168⟧](https://pypi.org/project/ddg-langchain/) | [  ⟦T623⟧](https://pypi.org/project/ddg-langchain/) |
| [⟦T169⟧](https://docs.gnews.io/langchain) | [  ⟦T624⟧](https://pypi.org/project/langchain-gnews/) |
| [⟦T170⟧](https://docs.gnews.io/langchain) | [  ⟦T625⟧](https://pypi.org/project/langchain-gnews/) |
| [⟦T171⟧](https://pypi.org/project/langchain-gaip/) | [  ⟦T626⟧](https://pypi.org/project/langchain-gaip/) |
| [⟦T172⟧](https://graciousquotes.com/developers/langchain/) | [  ⟦T627⟧](https://pypi.org/project/langchain-graciousquotes/) |
| [⟦T173⟧](https://opedd.com/for-ai-agents) | [  ⟦T628⟧](https://pypi.org/project/langchain-opedd/) |
| [⟦T174⟧](https://agentsvc.io/docs/langchain) | [  ⟦T629⟧](https://pypi.org/project/agentsvc/) |
| [⟦T175⟧](https://precleared.dev/docs/langchain) | [  ⟦T630⟧](https://pypi.org/project/precleared/) |
| [⟦T176⟧](https://emaki.readthedocs.io/en/latest/integrations/langchain/) | [  ⟦T631⟧](https://pypi.org/project/langchain-emaki/) |
| [⟦T177⟧](https://docs.anchorbrowser.io/introduction) | [  ⟦T632⟧](https://pypi.org/project/langchain-anchorbrowser/) |
| [⟦T178⟧](https://github.com/oxylabs/langchain-oxylabs) | [  ⟦T633⟧](https://pypi.org/project/langchain-oxylabs/) |
| [⟦T179⟧](https://proxmint.com/docs/langchain) | [  ⟦T634⟧](https://pypi.org/project/langchain-proxmint/) |
| [⟦T180⟧](https://aidress.ai) | [  ⟦T635⟧](https://pypi.org/project/langchain-aidress/) |
| [⟦T181⟧](https://github.com/printfriendly/langchain-printfriendly#readme) | [  ⟦T636⟧](https://pypi.org/project/langchain-printfriendly/) |
| [⟦T182⟧](https://reserp.ai/docs) | [  ⟦T637⟧](https://pypi.org/project/langchain-reserp/) |
| [⟦T183⟧](https://github.com/daytonaio/daytona) | [  ⟦T638⟧](https://pypi.org/project/langchain-daytona-data-analysis/) |
| [⟦T184⟧](https://docs.1claw.xyz/docs/integrations/langchain) | [  ⟦T639⟧](https://pypi.org/project/langchain-1claw/) |
| [⟦T185⟧](https://github.com/TheSuperColony/langchain-supercolony) | [  ⟦T640⟧](https://pypi.org/project/langchain-supercolony/) |
| [⟦T186⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/seedance) | [  ⟦T641⟧](https://pypi.org/project/langchain-seedance-acedatacloud/) |
| [⟦T187⟧](https://github.com/Conrad-sudo/langchain-erc20) | [  ⟦T642⟧](https://pypi.org/project/langchain-erc20/) |
| [⟦T188⟧](https://docs.dappier.com/) | [  ⟦T643⟧](https://pypi.org/project/langchain-dappier/) |
| [⟦T189⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md#alfrescotoolkit) | [  ⟦T644⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T190⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md#documentumtoolkit) | [  ⟦T645⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T191⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md#filenetp8toolkit) | [  ⟦T646⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T192⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md#onbasetoolkit) | [  ⟦T647⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T193⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Toolkit.md) | ⟦T1384​​⟧ |
| [⟦T194⟧](https://github.com/mavdol/langchain-capsule) | [  ⟦T649⟧](https://pypi.org/project/langchain-capsule/) |
| [⟦T195⟧](https://github.com/agent-help-network/agent-help-network/blob/main/clients/langchain-ahn/README.md) | [  ⟦T650⟧](https://pypi.org/project/langchain-ahn/) |
| [⟦T196⟧](https://github.com/tokportal/langchain-tokportal) | [  ⟦T651⟧](https://pypi.org/project/langchain-tokportal/) |
| [⟦T197⟧](https://docs.talordata.com/serp-api/integration/sdk-integration/how-to-set-up-talordata-with-langchain) | [  ⟦T652⟧](https://pypi.org/project/langchain-talordata/) |
| [⟦T198⟧](https://github.com/jmendozapuche/langchain-latam-synth) | [  ⟦T653⟧](https://pypi.org/project/langchain-latam-synth/) |
| [⟦T199⟧](/oss/python/integrations/tools/tableau) | [  ⟦T654⟧](https://pypi.org/project/langchain-tableau/) |
| [⟦T200⟧](https://cosmergon.com) | [  ⟦T655⟧](https://pypi.org/project/langchain-cosmergon/) |
| [⟦T201⟧](https://github.com/Veroq-ai/polaris-sdks/tree/main/python/langchain_polaris) | [  ⟦T656⟧](https://pypi.org/project/langchain-polaris/) |
| [⟦T202⟧](https://docs.memoryrouter.ai/langchain) | [  ⟦T657⟧](https://pypi.org/project/langchain-memoryrouter/) |
| [⟦T203⟧](https://paysafe-agent.com) | [  ⟦T658⟧](https://pypi.org/project/langchain-paysafe/) |
| [⟦T204⟧](https://axiora.dev/docs) | [  ⟦T659⟧](https://pypi.org/project/langchain-axiora/) |
| [⟦T205⟧](https://serpapi.github.io/serpapi-search-tools-python/docs/sdk-examples/langchain.html) | [  ⟦T660⟧](https://pypi.org/project/serpapi-search-tools/) |
| [⟦T206⟧](https://alphai.io/developers) | [  ⟦T661⟧](https://pypi.org/project/langchain-alphai/) |
| [⟦T207⟧](https://alphai.io/developers) | [  ⟦T662⟧](https://pypi.org/project/langchain-alphai/) |
| [⟦T208⟧](https://alphai.io/developers) | [  ⟦T663⟧](https://pypi.org/project/langchain-alphai/) |
| [⟦T209⟧](https://alphai.io/developers) | [  ⟦T664⟧](https://pypi.org/project/langchain-alphai/) |
| [⟦T210⟧](https://greencalculus.com/guides/emission-factors-langchain/) | [  ⟦T665⟧](https://pypi.org/project/langchain-greencalculus/) |
| [⟦T211⟧](https://api.relayshield.net/developers) | [  ⟦T666⟧](https://pypi.org/project/langchain-relayshield/) |
| [⟦T212⟧](https://strale.dev/docs) | [  ⟦T667⟧](https://pypi.org/project/langchain-strale/) |
| [⟦T213⟧](https://www.ictinnovations.com/) | [  ⟦T668⟧](https://pypi.org/project/langchain-ictfax/) |
| [⟦T214⟧](https://github.com/getanyapi-com/integrations/tree/main/langchain-anyapi) | [  ⟦T669⟧](https://pypi.org/project/langchain-anyapi/) |
| [⟦T215⟧](https://docs.keenable.ai/integrations/langchain) | [  ⟦T670⟧](https://pypi.org/project/langchain-keenable/) |
| [⟦T216⟧](https://docs.keenable.ai/integrations/langchain) | [  ⟦T671⟧](https://pypi.org/project/langchain-keenable/) |
| [⟦T217⟧](https://github.com/lfg-gm/langchain-lfg#readme) | [  ⟦T672⟧](https://pypi.org/project/langchain-lfg/) || [⟦T218⟧](https://www.agentrails.io/docs) | [  ⟦T673⟧](https://pypi.org/project/langchain-x402/) |
| [⟦T219⟧](https://github.com/authzed/langchain-spicedb) | [  ⟦T674⟧](https://pypi.org/project/langchain-spicedb/) |
| [⟦T220⟧](https://github.com/Layrcake-dev/langchain-layrcake#readme) | [  ⟦T675⟧](https://pypi.org/project/langchain-layrcake/) |
| [⟦T221⟧](https://gandr.ai/docs) | [  ⟦T676⟧](https://pypi.org/project/gandr-langchain/) |
| [⟦T222⟧](https://clearsigned.com/integrations#langchain) | [  ⟦T677⟧](https://pypi.org/project/langchain-clearsigned/) |
| [⟦T223⟧](https://github.com/valthera/langchain-valthera) | [  ⟦T678⟧](https://pypi.org/project/langchain-valthera/) |
| [⟦T224⟧](https://docs.spidra.io) | [  ⟦T679⟧](https://pypi.org/project/langchain-spidra/) |
| [⟦T225⟧](https://tablejourney.com/agents/#langchain) | [  ⟦T680⟧](https://pypi.org/project/langchain-tablejourney/) |
| [⟦T226⟧](https://github.com/yumaheymans/langchain-carejobs#readme) | [  ⟦T681⟧](https://pypi.org/project/langchain-carejobs/) |
| [⟦T227⟧](https://github.com/e7217/langchain-naver-community) | [  ⟦T682⟧](https://pypi.org/project/langchain-naver-community/) |
| [⟦T228⟧](https://docs.scraperapi.com/) | [  ⟦T683⟧](https://pypi.org/project/langchain-scraperapi/) |
| [⟦T229⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T684⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T230⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T685⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T231⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T686⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T232⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T687⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T233⟧](https://github.com/Conrad-sudo/langchain-erc8004) | [  ⟦T688⟧](https://pypi.org/project/langchain-erc8004/) |
| [⟦T234⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T689⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T235⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T690⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T236⟧](https://preclick.ai/) | [  ⟦T691⟧](https://pypi.org/project/langchain-urlcheck/) |
| [⟦T237⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T692⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T238⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T693⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T239⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T694⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T240⟧](https://www.scrapingbee.com/documentation/langchain/) | [  ⟦T695⟧](https://pypi.org/project/langchain-scrapingbee/) |
| [⟦T241⟧](https://querit.com/docs) | [  ⟦T696⟧](https://pypi.org/project/langchain-querit/) |
| [⟦T242⟧](https://github.com/makash/feedmyagent-skill/tree/main/integrations/langchain) | [  ⟦T697⟧](https://pypi.org/project/langchain-feedmyagent/) |
| [⟦T243⟧](https://github.com/plivo-dev/langchain-plivo-tools) | [  ⟦T698⟧](https://pypi.org/project/langchain-plivo-tools/) |
| [⟦T244⟧](https://github.com/vectara/langchain-vectara) | [  ⟦T699⟧](https://pypi.org/project/langchain-vectara/) |
| [⟦T245⟧](https://www.xpoz.ai/docs) | [  ⟦T700⟧](https://pypi.org/project/langchain-xpoz/) |
| [⟦T246⟧](https://docs.lakesail.com/sail/latest/guide/integrations/langchain.html) | [  ⟦T701⟧](https://pypi.org/project/langchain-sail/) |
| [⟦T247⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/suno) | [  ⟦T702⟧](https://pypi.org/project/langchain-suno-acedatacloud/) |
| [⟦T248⟧](https://docs.agentql.com/home) | [  ⟦T703⟧](https://pypi.org/project/langchain-agentql/) |
| [⟦T249⟧](https://docs.yutori.com) | [  ⟦T704⟧](https://pypi.org/project/langchain-yutori/) |
| [⟦T250⟧](https://github.com/Conrad-sudo/langchain-erc8004) | [  ⟦T705⟧](https://pypi.org/project/langchain-erc8004/) |
| [⟦T251⟧](https://github.com/permitio/langchain-permit) | [  ⟦T706⟧](https://pypi.org/project/langchain-permit/) |
| [⟦T252⟧](https://docs.agentql.com/home) | [  ⟦T707⟧](https://pypi.org/project/langchain-agentql/) |
| [⟦T253⟧](https://clearsigned.com/integrations#langchain) | [  ⟦T708⟧](https://pypi.org/project/langchain-clearsigned/) |
| [⟦T254⟧](https://pypi.org/project/langchain-hugging-bay/0.1.0/) | [  ⟦T709⟧](https://pypi.org/project/langchain-hugging-bay/) |
| [⟦T255⟧](https://github.com/Mart-API/langchain-mart#readme) | [  ⟦T710⟧](https://pypi.org/project/langchain-mart/) |
| [⟦T256⟧](https://github.com/Amitgb14/langchain_jenkins) | [  ⟦T711⟧](https://pypi.org/project/langchain-jenkins/) |
| [⟦T257⟧](https://docs.lakesail.com/sail/main/guide/integrations/langchain/) | [  ⟦T712⟧](https://pypi.org/project/langchain-sail/) |
| [⟦T258⟧](https://github.com/gridpin/gridpin/tree/main/integrations/langchain) | [  ⟦T713⟧](https://pypi.org/project/langchain-gridpin/) |
| [⟦T259⟧](https://www.xpoz.ai/docs) | [  ⟦T714⟧](https://pypi.org/project/langchain-xpoz/) |
| [⟦T260⟧](https://www.agentfetch.dev) | [  ⟦T715⟧](https://pypi.org/project/langchain-agentfetch/) |
| [⟦T261⟧](https://github.com/fastaf-co/fastaf-integrations/tree/main/langchain-fastaf) | [  ⟦T716⟧](https://pypi.org/project/langchain-fastaf/) |
| [⟦T262⟧](https://github.com/makash/feedmyagent-skill/tree/main/integrations/langchain) | [  ⟦T717⟧](https://pypi.org/project/langchain-feedmyagent/) |
| [⟦T263⟧](https://docs.proxyhat.com) | [  ⟦T718⟧](https://pypi.org/project/langchain-proxyhat/) |
| [⟦T264⟧](https://platform.iflow.cn/) | [  ⟦T719⟧](https://pypi.org/project/iflow-search-langchain/) |
| [⟦T265⟧](https://docs.livetennisapi.com) | [  ⟦T720⟧](https://pypi.org/project/langchain-livetennis/) |
| [⟦T266⟧](https://github.com/pgalyen1987/NodeProxy/tree/main/integrations) | [  ⟦T721⟧](https://pypi.org/project/nodeproxy-tools/) |
| [⟦T267⟧](https://docs.webz.io/docs/webz/news-search-api-mcp) | [  ⟦T722⟧](https://pypi.org/project/langchain-webz/) |
| [⟦T268⟧](https://lumify.ai/docs/ai) | [  ⟦T723⟧](https://pypi.org/project/langchain-lumify/) |
| [⟦T269⟧](https://docs.ipay.sh) | [  ⟦T724⟧](https://pypi.org/project/langchain-pr402/) |
| [⟦T270⟧](https://github.com/CHANGCHINFU/langchain-truthbear) | [  ⟦T725⟧](https://pypi.org/project/langchain-truthbear/) |
| [⟦T271⟧](https://github.com/CHANGCHINFU/langchain-truthbear) | [  ⟦T726⟧](https://pypi.org/project/langchain-truthbear/) || [⟦T272⟧](https://github.com/CHANGCHINFU/langchain-truthbear) | [  ⟦T727⟧](https://pypi.org/project/langchain-truthbear/) |
| [⟦T273⟧](https://docs.opengradient.ai/) | [  ⟦T728⟧](https://pypi.org/project/langchain-opengradient/) |
| [⟦T274⟧](https://github.com/CHANGCHINFU/langchain-truthbear) | [  ⟦T729⟧](https://pypi.org/project/langchain-truthbear/) |
| [⟦T275⟧](https://asyntai.com/documentation/integrations/langchain/) | [  ⟦T730⟧](https://pypi.org/project/langchain-asyntai/) |
| [⟦T276⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/acemusic) | [  ⟦T731⟧](https://pypi.org/project/langchain-acemusic-acedatacloud/) |
| [⟦T277⟧](https://lyrenth.com/docs/integrations) | [  ⟦T732⟧](https://pypi.org/project/langchain-lyrenth/) |
| [⟦T278⟧](https://crustapi.com/docs) | [  ⟦T733⟧](https://pypi.org/project/langchain-crustapi/) |
| [⟦T279⟧](https://useagentgate.com/docs) | [  ⟦T734⟧](https://pypi.org/project/langchain-agentgate/) |
| [⟦T280⟧](https://github.com/stardog-union/stardog-langchain) | [  ⟦T735⟧](https://pypi.org/project/langchain-stardog/) |
| [⟦T281⟧](https://github.com/auscahq/ausca/tree/main/python/langchain-ausca) | [  ⟦T736⟧](https://pypi.org/project/langchain-ausca/) |
| [⟦T282⟧](https://github.com/Scottcjn/langchain-rustchain) | [  ⟦T737⟧](https://pypi.org/project/langchain-rustchain-tools/) |
| [⟦T283⟧](https://docs.sidclaw.com/docs/integrations/langchain) | [  ⟦T738⟧](https://pypi.org/project/langchain-sidclaw/) |
| [⟦T284⟧](https://github.com/Toloka/tendem-mcp/tree/main/integrations/langchain-tendem#readme) | [  ⟦T739⟧](https://pypi.org/project/langchain-tendem/) |
| [⟦T285⟧](https://pinchwork.dev) | [  ⟦T740⟧](https://pypi.org/project/pinchwork/) |
| [⟦T286⟧](https://docs.agentmail.to/welcome) | [  ⟦T741⟧](https://pypi.org/project/langchain-agentmail/) |
| [⟦T287⟧](https://github.com/meetdewey/langchain-dewey) | [  ⟦T742⟧](https://pypi.org/project/langchain-dewey/) |
| [⟦T288⟧](https://kerq.dev/docs) | [  ⟦T743⟧](https://pypi.org/project/langchain-kerq/) |
| [⟦T289⟧](https://w2a-protocol.org/) | [  ⟦T744⟧](https://pypi.org/project/langchain-w2a/) |
| [⟦T290⟧](https://www.football-charts.com/developers) | [  ⟦T745⟧](https://pypi.org/project/langchain-footballcharts/) |
| [⟦T291⟧](https://modexia.software/docs) | [  ⟦T746⟧](https://pypi.org/project/langchain-modexia/) |
| [⟦T292⟧](https://agenticemail.dev/docs) | [  ⟦T747⟧](https://pypi.org/project/langchain-agenticemail/) |
| [⟦T293⟧](https://www.clawmessenger.com/blog/langchain-imessage-integration) | [  ⟦T748⟧](https://pypi.org/project/langchain-claw-messenger/) |
| [⟦T294⟧](https://ictpbx.com) | [  ⟦T749⟧](https://pypi.org/project/langchain-ictpbx/) |
| [⟦T295⟧](https://docs.igpt.ai/docs/sdks/langchain#igpt-ask) | [  ⟦T750⟧](https://pypi.org/project/langchain-igpt/) |
| [⟦T296⟧](https://docs.igpt.ai/docs/sdks/langchain#igpt-search) | [  ⟦T751⟧](https://pypi.org/project/langchain-igpt/) |
| [⟦T297⟧](https://github.com/oddsrelay/langchain-oddsrelay) | [  ⟦T752⟧](https://pypi.org/project/langchain-oddsrelay/) |
| [⟦T298⟧](https://docs.context.dev) | [  ⟦T753⟧](https://pypi.org/project/langchain-context/) |
| [⟦T299⟧](https://www.searchapi.io/docs/google) | [  ⟦T754⟧](https://pypi.org/project/langchain-searchapi/) |
| [⟦T300⟧](https://crawleo.dev/integrations/langchain) | [  ⟦T755⟧](https://pypi.org/project/langchain-crawleo/) |
| [⟦T301⟧](https://crawleo.dev/integrations/langchain) | [  ⟦T756⟧](https://pypi.org/project/langchain-crawleo/) |
| [⟦T302⟧](https://fidemcheck.com/langchain-check-online-shop.html) | [  ⟦T757⟧](https://pypi.org/project/langchain-fidem/) |
| [⟦T303⟧](https://proxyclaw.ai/docs) | [  ⟦T758⟧](https://pypi.org/project/langchain-proxyclaw/) |
| [⟦T304⟧](https://quanticdata.io/docs/) | [  ⟦T759⟧](https://pypi.org/project/langchain-quanticdata/) |
| [⟦T305⟧](https://docs.octen.ai) | [  ⟦T760⟧](https://pypi.org/project/langchain-octen/) |
| [⟦T306⟧](https://github.com/steadyscrape/call402-wrappers) | [  ⟦T761⟧](https://pypi.org/project/langchain-call402/) |
| [⟦T307⟧](https://docs.hashlock.markets/) | [  ⟦T762⟧](https://pypi.org/project/langchain-hashlock/) |
| [⟦T308⟧](/oss/python/integrations/tools/privy) | [  ⟦T763⟧](https://pypi.org/project/langchain-privy/) |
| [⟦T309⟧](https://ai-identity.co/docs) | [  ⟦T764⟧](https://pypi.org/project/langchain-ai-identity/) |
| [⟦T310⟧](https://synoppy.com/docs) | [  ⟦T765⟧](https://pypi.org/project/langchain-synoppy/) |
| [⟦T311⟧](https://bidda.com/developers) | [  ⟦T766⟧](https://pypi.org/project/langchain-bidda/) |
| [⟦T312⟧](https://docs.protogrid.dev/sdk/langchain/) | [  ⟦T767⟧](https://pypi.org/project/langchain-protogrid/) |
| [⟦T313⟧](https://docs.magichour.ai) | [  ⟦T768⟧](https://pypi.org/project/langchain-magic-hour/) |
| [⟦T314⟧](https://github.com/twittrapi/langchain-twittrapi#readme) | [  ⟦T769⟧](https://pypi.org/project/langchain-twittrapi/) |
| [⟦T315⟧](https://instanode.dev/docs) | [  ⟦T770⟧](https://pypi.org/project/langchain-instanode/) |
| [⟦T316⟧](https://github.com/aproxpay/langchain-aproxpay) | [  ⟦T771⟧](https://pypi.org/project/langchain-aproxpay/) |
| [⟦T317⟧](https://simplepages.ai/mcp) | [  ⟦T772⟧](https://pypi.org/project/langchain-simplepages/) |
| [⟦T318⟧](https://github.com/tilotech/tilores-langchain) | [  ⟦T773⟧](https://pypi.org/project/tilores-langchain/) |
| [⟦T319⟧](https://docs.agentphone.ai/welcome) | [  ⟦T774⟧](https://pypi.org/project/langchain-agentphone/) |
| [⟦T320⟧](https://ceki.me) | [  ⟦T775⟧](https://pypi.org/project/langchain-ceki/) |
| [⟦T321⟧](https://www.ictlms.net) | [  ⟦T776⟧](https://pypi.org/project/langchain-ictexam/) |
| [⟦T322⟧](https://github.com/nozomio-labs/nia-langchain) | [  ⟦T777⟧](https://pypi.org/project/langchain-nia/) |
| [⟦T323⟧](https://verifly.email/docs) | [  ⟦T778⟧](https://pypi.org/project/langchain-verifly/) |
| [⟦T324⟧](https://github.com/JosejuX/rapidapi-metadata-extractor/tree/main/langchain-webmetadata-extractor) | [  ⟦T779⟧](https://pypi.org/project/langchain-webmetadata-extractor/) |
| [⟦T325⟧](https://github.com/JosejuX/rapidapi-metadata-extractor/tree/main/langchain-webmetadata-extractor) | [  ⟦T780⟧](https://pypi.org/project/langchain-webmetadata-extractor/) || [⟦T326⟧](https://github.com/JosejuX/rapidapi-metadata-extractor/tree/main/langchain-webmetadata-extractor) | [  ⟦T781⟧](https://pypi.org/project/langchain-webmetadata-extractor/) |
| [⟦T327⟧](https://github.com/JosejuX/rapidapi-metadata-extractor/tree/main/langchain-webmetadata-extractor) | [  ⟦T782⟧](https://pypi.org/project/langchain-webmetadata-extractor/) |
| [⟦T328⟧](https://github.com/witanmarkets/langchain-witan#readme) | [  ⟦T783⟧](https://pypi.org/project/langchain-witan/) |
| [⟦T329⟧](https://docs.bodo.ai/) | [  ⟦T784⟧](https://pypi.org/project/langchain-bodo/) |
| [⟦T330⟧](https://coworkingview.com/en/mcp) | [  ⟦T785⟧](https://pypi.org/project/langchain-coworkingview/) |
| [⟦T331⟧](https://github.com/fxmacrodata/langchain-fxmacrodata?utm_source=langchain\&utm_medium=integration\&utm_campaign=langchain-fxmacrodata\&utm_content=directory-listing#readme) | [  ⟦T786⟧](https://pypi.org/project/langchain-fxmacrodata/) |
| [⟦T332⟧](https://github.com/Keirolabs-API/langchain-keiro) | [  ⟦T787⟧](https://pypi.org/project/langchain-keiro/) |
| [⟦T333⟧](https://github.com/flipcoin-fun/flipcoin-langchain) | [  ⟦T788⟧](https://pypi.org/project/langchain-flipcoin/) |
| [⟦T334⟧](https://signatrust.net/docs/api) | [  ⟦T789⟧](https://pypi.org/project/langchain-signatrust/) |
| [⟦T335⟧](https://github.com/synapsoft-DA/langchain-synapsoft) | [  ⟦T790⟧](https://pypi.org/project/langchain-synapsoft/) |
| [⟦T336⟧](https://goodsender.com/docs) | [  ⟦T791⟧](https://pypi.org/project/langchain-goodsender/) |
| [⟦T337⟧](https://github.com/kynto2001-ctrl/apexrunner-tools#riskshield-block-dangerous-trades-before-they-execute) | [  ⟦T792⟧](https://pypi.org/project/apexrunner-tools/) |
| [⟦T338⟧](https://github.com/drasi-project/langchain-drasi) | [  ⟦T793⟧](https://pypi.org/project/langchain-drasi/) |
| [⟦T339⟧](https://unirateapi.com) | [  ⟦T794⟧](https://pypi.org/project/langchain-unirate/) |
| [⟦T340⟧](https://docs.blindfold.dev) | [  ⟦T795⟧](https://pypi.org/project/langchain-blindfold/) |
| [⟦T341⟧](https://pypi.org/project/langchain-hugging-bay/0.1.0/) | [  ⟦T796⟧](https://pypi.org/project/langchain-hugging-bay/) |
| [⟦T342⟧](https://docs.agentline.cloud/introduction) | [  ⟦T797⟧](https://pypi.org/project/langchain-agentline/) |
| [⟦T343⟧](https://docs.delegare.dev/introduction) | [  ⟦T798⟧](https://pypi.org/project/langchain-delegare/) |
| [⟦T344⟧](https://nestdaddy.com/blog/langchain-live-web-search-news) | [  ⟦T799⟧](https://pypi.org/project/langchain-nestdaddy/) |
| [⟦T345⟧](https://toolstem.com) | [  ⟦T800⟧](https://pypi.org/project/langchain-toolstem/) |
| [⟦T346⟧](https://docs.scrapeless.com/en/integrations/langchain/) | [  ⟦T801⟧](https://pypi.org/project/langchain-scrapeless/) |
| [⟦T347⟧](https://docs.scrapeless.com/en/integrations/langchain/) | [  ⟦T802⟧](https://pypi.org/project/langchain-scrapeless/) |
| [⟦T348⟧](https://docs.scrapeless.com/en/integrations/langchain/) | [  ⟦T803⟧](https://pypi.org/project/langchain-scrapeless/) |
| [⟦T349⟧](https://docs.scrapeless.com/en/integrations/langchain/) | [  ⟦T804⟧](https://pypi.org/project/langchain-scrapeless/) |
| [⟦T350⟧](https://nextmail.sh/docs/python/langchain) | [  ⟦T805⟧](https://pypi.org/project/langchain-nextmail/) |
| [⟦T351⟧](https://github.com/itulo/eu-nordic-open-data-mcp/tree/main/packages/langchain-eu-nordic-open-data) | [  ⟦T806⟧](https://pypi.org/project/langchain-eu-nordic-open-data/) |
| [⟦T352⟧](https://pypi.org/project/langchain-surgemesh/) | [  ⟦T807⟧](https://pypi.org/project/langchain-surgemesh/) |
| [⟦T353⟧](https://github.com/gambrelcolby63/langchain-helmswap#readme) | [  ⟦T808⟧](https://pypi.org/project/langchain-helmswap/) |
| [⟦T354⟧](https://acg.devlab.group/docs/integrations/langchain) | [  ⟦T809⟧](https://pypi.org/project/langchain-agent-commerce/) |
| [⟦T355⟧](https://pypi.org/project/langchain-arche/) | [  ⟦T810⟧](https://pypi.org/project/langchain-arche/) |
| [⟦T356⟧](https://github.com/seanmarkwei/langgraph-agentram) | [  ⟦T811⟧](https://pypi.org/project/langgraph-agentram/) |
| [⟦T357⟧](https://scrape.ly/docs/langchain) | [  ⟦T812⟧](https://pypi.org/project/langchain-scrapely/) |
| [⟦T358⟧](https://pypi.org/project/langchain-groundtruth/) | [  ⟦T813⟧](https://pypi.org/project/langchain-groundtruth/) |
| [⟦T359⟧](https://github.com/ANAMASGARD/langchain-gnani#readme) | [  ⟦T814⟧](https://pypi.org/project/langchain-gnani/) |
| [⟦T360⟧](https://github.com/scoutwyze-max/scoutwyze-compute/blob/main/examples/README.md) | [  ⟦T815⟧](https://pypi.org/project/scoutwyze-compute/) |
| [⟦T361⟧](https://github.com/lv-analytics/liquidvision-mcp/tree/main/integrations/langchain) | [  ⟦T816⟧](https://pypi.org/project/langchain-liquidvision/) |
| [⟦T362⟧](https://github.com/reachdog/langchain-reachdog/tree/main/libs/reachdog) | [  ⟦T817⟧](https://pypi.org/project/langchain-reachdog/) |
| [⟦T363⟧](https://github.com/konstantinbozukov/edge-signals-kits/tree/main/langchain) | [  ⟦T818⟧](https://pypi.org/project/edge-signals-langchain/) |
| [⟦T364⟧](https://github.com/Polias-Team/langchain-polias) | [  ⟦T819⟧](https://pypi.org/project/langchain-polias/) |
| [⟦T365⟧](https://tokenusage.dev/langchain) | [  ⟦T820⟧](https://pypi.org/project/langchain-tokenusage-dev/) |
| [⟦T366⟧](https://docs.maqpna.com/sdk/framework-adapters/#langchain) | [  ⟦T821⟧](https://pypi.org/project/kosa8-maqpna/) |
| [⟦T367⟧](https://pypi.org/project/langchain-alterlab/) | [  ⟦T822⟧](https://pypi.org/project/langchain-alterlab/) |
| [⟦T368⟧](https://sealkeeper.run/docs/langchain) | [  ⟦T823⟧](https://pypi.org/project/langchain-sealkeeper/) |
| [⟦T369⟧](https://pypi.org/project/langchain-finzdata/) | [  ⟦T824⟧](https://pypi.org/project/langchain-finzdata/) |
| [⟦T370⟧](https://github.com/jmmana/sqlguardllm/tree/main/clients/langchain) | [  ⟦T825⟧](https://pypi.org/project/langchain-sqlguardllm/) |
| [⟦T371⟧](https://hlido.eu/docs/) | [  ⟦T826⟧](https://pypi.org/project/hlido-trust/) |
| [⟦T372⟧](https://github.com/mobilebox-dev/mobilebox/tree/main/packages/python/langchain-mobilebox#readme) | [  ⟦T827⟧](https://pypi.org/project/langchain-mobilebox/) |
| [⟦T373⟧](https://bhived.ai/docs/integrations/langchain) | [  ⟦T828⟧](https://pypi.org/project/langchain-bhived/) |
| [⟦T374⟧](https://github.com/ReARCLabs/bilinc-langchain#readme) | [  ⟦T829⟧](https://pypi.org/project/langchain-bilinc/) |
| [⟦T375⟧](https://onlinecompiler.io/docs/langchain) | [  ⟦T830⟧](https://pypi.org/project/langchain-onlinecompiler/) |
| [⟦T376⟧](https://clawifi.dev/for/langchain) | [  ⟦T831⟧](https://pypi.org/project/langchain-clawifi/) |
| [⟦T377⟧](https://www.easytranscriber.com/docs/langchain) | [  ⟦T832⟧](https://pypi.org/project/langchain-easytranscriber/) |
| [⟦T378⟧](https://github.com/sarj-ai/agent-tools/blob/main/docs/langchain.md) | [  ⟦T833⟧](https://pypi.org/project/sarj-agent-tools/) |
| [⟦T379⟧](https://tempguru.co/ai-agents) | [  ⟦T834⟧](https://pypi.org/project/tempguru/) || [⟦T380⟧](https://tickerlayer.com/docs/agent-frameworks#langchain) | [  ⟦T835⟧](https://pypi.org/project/langchain-tickerlayer/) |
| [⟦T381⟧](https://github.com/Walkover-Web-Solution/viasocket-apps/tree/main/python#langchain) | [  ⟦T836⟧](https://pypi.org/project/viasocket/) |
| [⟦T382⟧](https://github.com/AdsCrawl/langchain-adscrawl) | [  ⟦T837⟧](https://pypi.org/project/langchain-adscrawl/) |
| [⟦T383⟧](https://aicheckerhumanizer.com/docs/langchain) | [  ⟦T838⟧](https://pypi.org/project/langchain-aicheckerhumanizer/) |
| [⟦T384⟧](https://plimsollmark.github.io/plimsoll/integrations/langchain/index.html) | [  ⟦T839⟧](https://pypi.org/project/langchain-plimsoll/) |
| [⟦T385⟧](https://github.com/screwtapeai/pay-safely) | [  ⟦T840⟧](https://pypi.org/project/screwtape-pay-safely/) |
| [⟦T386⟧](https://github.com/data-x-api/langchain-dataxapi#readme) | [  ⟦T841⟧](https://pypi.org/project/langchain-dataxapi/) |
| [⟦T387⟧](https://github.com/founden-bot/langchain-suprsonic#readme) | [  ⟦T842⟧](https://pypi.org/project/langchain-suprsonic/) |
| [⟦T388⟧](https://github.com/cyberwareX/langchain-cyberwarex#readme) | [  ⟦T843⟧](https://pypi.org/project/langchain-cyberwarex/) |
| [⟦T389⟧](https://hyperresearch.ai/docs/answers/langchain) | [  ⟦T844⟧](https://pypi.org/project/langchain-hyperresearch/) |
| [⟦T390⟧](https://github.com/cleanedweb/langchain-cleanedweb#readme) | [  ⟦T845⟧](https://pypi.org/project/langchain-cleanedweb/) |
| [⟦T391⟧](https://sofya.co/docs/langchain) | [  ⟦T846⟧](https://pypi.org/project/langchain-sofya/) |
| [⟦T392⟧](https://verdo.ink/agents) | [  ⟦T847⟧](https://pypi.org/project/langchain-verdo/) |
| [⟦T393⟧](https://jobo.world/docs/connectors/langchain) | [  ⟦T848⟧](https://pypi.org/project/langchain-jobo/) |
| [⟦T394⟧](https://adapterspot.com/en/api/langchain/) | [  ⟦T849⟧](https://pypi.org/project/langchain-adapterspot/) |
| [⟦T395⟧](https://github.com/AceDataCloud/LangChain/tree/main/packages/serp) | [  ⟦T850⟧](https://pypi.org/project/langchain-serp-acedatacloud/) |
| [⟦T396⟧](https://lanerouter.com/docs#langchain) | [  ⟦T851⟧](https://pypi.org/project/langchain-lanerouter/) |
| [⟦T397⟧](https://github.com/rascal-3/chainanalyzer-mcp/tree/main/packages/langchain-chainanalyzer) | [  ⟦T852⟧](https://pypi.org/project/langchain-chainanalyzer/) |
| [⟦T398⟧](https://github.com/ihouse-corp/langchain-askjapan#readme) | [  ⟦T853⟧](https://pypi.org/project/langchain-askjapan/) |
| [⟦T399⟧](https://vericto.com/docs/langchain) | [  ⟦T854⟧](https://pypi.org/project/langchain-vericto/) |
| [⟦T400⟧](https://github.com/Jona1245/agentdatahub-python#readme) | [  ⟦T855⟧](https://pypi.org/project/agentdatahub/) |
| [⟦T401⟧](https://github.com/alion-io/alion-sdk/tree/main/langchain#readme) | [  ⟦T856⟧](https://pypi.org/project/langchain-alion/) |
| [⟦T402⟧](https://github.com/etfiq/etfiq-connectors/tree/main/langchain-etfiq) | [  ⟦T857⟧](https://pypi.org/project/langchain-etfiq/) |
| [⟦T403⟧](https://docs.noderings.com/docs/client-guides/langchain) | [  ⟦T858⟧](https://pypi.org/project/langchain-noderings/) |
| [⟦T404⟧](https://github.com/strategyconnect/langchain-webcite#readme) | [  ⟦T859⟧](https://pypi.org/project/langchain-webcite/) |
| [⟦T405⟧](https://channel3.ai/docs/langchain) | [  ⟦T860⟧](https://pypi.org/project/langchain-channel3/) |
| [⟦T406⟧](https://github.com/getfloo/floo-cli/tree/main/python/langchain-floo#deploy-a-weekly-sales-dashboard) | [  ⟦T861⟧](https://pypi.org/project/langchain-floo/) |
| [⟦T407⟧](https://github.com/octogen-ai/octogen-dev/tree/main/integrations/langchain#readme) | [  ⟦T862⟧](https://pypi.org/project/langchain-storerouter/) |
| [⟦T408⟧](https://www.trezalabs.com/integrations/langchain) | [  ⟦T863⟧](https://pypi.org/project/langchain-treza/) |
| [⟦T409⟧](https://github.com/CompanyStackLtd/langchain-companystack#readme) | [  ⟦T864⟧](https://pypi.org/project/langchain-companystack/) |
| [⟦T410⟧](https://github.com/Mattbusel/langchain-tensorust/blob/main/docs/index.md) | [  ⟦T865⟧](https://pypi.org/project/langchain-tensorust/) |
| [⟦T411⟧](https://github.com/arcnm/langchain-arcnm#readme) | [  ⟦T866⟧](https://pypi.org/project/langchain-arcnm/) |
| [⟦T412⟧](https://github.com/outcrawlai/langchain-outcrawl#readme) | [  ⟦T867⟧](https://pypi.org/project/langchain-outcrawl/) |
| [⟦T413⟧](https://pypi.org/project/langchain-serpbit/) | [  ⟦T868⟧](https://pypi.org/project/langchain-serpbit/) |
| [⟦T414⟧](https://serpbit.com/custom-search-api-alternative/#frameworks) | [  ⟦T869⟧](https://pypi.org/project/langchain-serpbit/) |
| [⟦T415⟧](https://github.com/axveritasprotocol/axveritas/blob/main/python/README.md) | [  ⟦T870⟧](https://pypi.org/project/axveritas/) |
| [⟦T416⟧](https://github.com/browsa-io/browsa/tree/main/integrations/langchain-browsa#readme) | [  ⟦T871⟧](https://pypi.org/project/langchain-browsa/) |
| [⟦T417⟧](https://github.com/waynehamadi/langchain-datacircle) | [  ⟦T872⟧](https://pypi.org/project/langchain-datacircle/) |
| [⟦T418⟧](https://github.com/Solvecha/solvecha-skills/tree/main/python) | [  ⟦T873⟧](https://pypi.org/project/solvecha/) |
| [⟦T419⟧](https://github.com/stophydotdev/stophy/tree/main/sdk/packages/langchain) | [  ⟦T874⟧](https://pypi.org/project/langchain-stophy/) |
| [⟦T420⟧](https://github.com/veilleio/langchain-veille#readme) | [  ⟦T875⟧](https://pypi.org/project/langchain-veille/) |
| [⟦T421⟧](https://github.com/huntapi/langchain-huntapi#readme) | [  ⟦T876⟧](https://pypi.org/project/langchain-huntapi/) |
| [⟦T422⟧](https://github.com/Bosco-Labs/bosco-labs-data/tree/main/langchain-bosco) | [  ⟦T877⟧](https://pypi.org/project/langchain-bosco/) |
| [⟦T423⟧](https://github.com/video-gen/langchain-videogen#readme) | [  ⟦T878⟧](https://pypi.org/project/langchain-videogen/) |
| [⟦T424⟧](https://github.com/Guitarmaniac24/langchain-getabrain#readme) | [  ⟦T879⟧](https://pypi.org/project/langchain-getabrain/) |
| [⟦T425⟧](https://github.com/Vovala14/CAEL/tree/codex/agent-provenance/examples/agent_provenance) | [  ⟦T880⟧](https://pypi.org/project/cael-provenance-bridge/) |
| [⟦T426⟧](https://socialscrape.dev/docs/langchain) | [  ⟦T881⟧](https://pypi.org/project/langchain-socialscrape/) |
| [⟦T427⟧](https://github.com/nohosa001-pixel/x402-cleanweb-agent/tree/main/packages/langchain-x402-cleanweb#readme) |不适用 |
| [⟦T428⟧](https://x402check.dev) |不适用 |
| [⟦T429⟧](https://agentlair.dev/docs) |不适用 |
| [⟦T430⟧](https://github.com/aperiodic-io/langchain-aperiodic#readme) |不适用 |
| [⟦T431⟧](https://github.com/asindotdev/langchain-asin#readme) |不适用 |
| [⟦T432⟧](https://github.com/automdev/langchain-autom#readme) |不适用 |
| [⟦T433⟧](https://github.com/kochetkov-ma/langchain-brewpage#readme) |不适用 |
| [⟦T434⟧](https://browserless.io) |不适用 |
| [⟦T435⟧](https://github.com/capturekitdev/langchain-capturekit#readme) |不适用 || [⟦T436⟧](https://github.com/chartquery/langchain-chartquery#readme) |不适用 |
| [⟦T437⟧](https://github.com/SitaChopra/langchain-chordian-knowledge-memory#readme) |不适用 |
| [⟦T438⟧](https://cleave.fi/docs/agents/langchain) |不适用 |
| [⟦T439⟧](https://github.com/crossly-dev/langchain-crossly) |不适用 |
| [⟦T440⟧](https://github.com/CrowdWisdomTradingx402/crowdwisdomtrading-python/tree/main/integrations/langchain#readme) |不适用 |
| [⟦T441⟧](https://equibles.com/docs/api/langchain) |不适用 |
| [⟦T442⟧](https://github.com/faxforagents/langchain-faxforagents/blob/main/README.md) |不适用 |
| [⟦T443⟧](https://github.com/llmbender/findcheap-sdks/tree/main/langchain#readme) |不适用 |
| [⟦T444⟧](https://github.com/fokals/langchain-fokals#readme) |不适用 |
| [⟦T445⟧](https://github.com/Sandeep85Das/langchain-frame) |不适用 |
| [⟦T446⟧](https://huangtingflux.com/integrations/langchain) |不适用 |
| [⟦T447⟧](https://api.kaer.ai/docs/langchain) |不适用 |
| [⟦T448⟧](https://pypi.org/project/knowapi-langchain/?utm_source=chatgpt.com) |不适用 |
| [⟦T449⟧](https://www.ktemia.com/docs/langchain/) |不适用 |
| [⟦T450⟧](https://movoa.readthedocs.io/en/latest/integrations/langchain/) |不适用 |
| [⟦T451⟧](https://github.com/pandex-io/langchain-pandex) |不适用 |
| [⟦T452⟧](https://numbers.sg/developers/langchain/) |不适用 |
| [⟦T453⟧](https://github.com/piloterr/langchain-piloterr#readme) |不适用 |
| [⟦T454⟧](https://github.com/violetclaire/popcorn-temporal-anchor/tree/main/langchain-popcorn) |不适用 |
| [⟦T455⟧](https://popnow.ai/docs/langchain) |不适用 |
| [⟦T456⟧](https://docs.scrapeunblocker.com/sdks/langchain) |不适用 |
| [⟦T457⟧](https://sidequestpays.com/docs#langchain) |不适用 |
| [⟦T458⟧](/oss/python/integrations/tools/stagehand) |不适用 |

> [!注意]
>
> 如果您想贡献集成，请参阅[Contributing integrations](/oss/python/contributing#add-a-new-integration)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/tools/index.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。