<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Tool integrations | https://docs.langchain.com/oss/javascript/integrations/tools/index -->

# 工具集成

使用 LangChain JavaScript 与工具集成。

[Tools](/oss/javascript/langchain/tools) 是设计为由模型调用的实用程序：它们的输入被设计为由模型生成，其输出被设计为传递回模型。

[toolkit](/oss/javascript/langchain/tools#prebuilt-tools) 是一组旨在一起使用的工具。

## 网络搜索

下表显示了以某种形式执行在线搜索的工具：

|工具/工具包 |免费/付费|返回数据 |
| - | - | - |
| [Dealport](https://github.com/Dealport-HQ/dealport) | 5.00 美元免费起始余额； $0.00 市场规模 (`preview_companies`)，即用即付记录 (\$0.01) |引用的美国私营公司记录、纽约市商业和多户建筑记录、主要公开归档引用以及经过验证的业主联系方式 (`https://app.dealport.com/api/mcp`) |
| [Diffbot](https://github.com/diffbot/langchain-diffbot-typescript) |免费| URL、片段、标题、日期、知识图（组织、新闻、人物、地点、交易）|
| [Exa Search](/oss/javascript/integrations/tools/exa_search) |每月 1000 次免费搜索 |网址、作者、标题、发布日期 |
| [Nia Toolkit](/oss/javascript/integrations/tools/nia) |免费套餐可用 |代码、文档、元数据、来源 |
| [Perplexity Search](/oss/javascript/integrations/tools/perplexity_search) |付费（每月免费套餐）| URL、标题、摘要、日期、上次更新 |
| [TalorData SERP](https://docs.talordata.com/serp-api/integration/sdk-integration/how-to-set-up-talordata-with-langchain) |付费|标题、URL、摘要、位置、知识图谱、答案框、AI 概述 || [Tavily Search](/oss/javascript/integrations/tools/tavily_search) |每月 1000 次免费搜索 | URL、内容、标题、图像、答案 |

## 集成平台

以下平台通过统一的界面提供对多种工具和服务的访问：

|工具/工具包 |集成数量 |定价|主要特点|
| - | - | - | - |
| [⟦T2⟧](/oss/javascript/integrations/tools/composio) | 500+ |免费套餐可用 | OAuth 处理、事件驱动的工作流程、多用户支持 |

## 媒体生成

下表显示了生成视频、图像或音频资源的工具：

|工具/工具包 |定价|能力|
| - | - | - |
| [Magic Hour](https://docs.magichour.ai) |免费套餐（400 积分 + 100/天）|使用 Sora 2、Veo 3.1、Kling 3.0、WAN 2.2、GPT-image、Nano Banana Pro 进行文本到视频、图像到视频和图像生成。同步和异步，返回 URL 或本地下载。 |

## 所有工具和工具包|整合 |下载 |
| :- | :- |
| [⟦T3⟧](/oss/javascript/integrations/tools/dalle) | [  ⟦T100⟧](https://www.npmjs.com/package/@langchain/openai) |
| [⟦T4⟧](/oss/javascript/integrations/tools/openai) | [  ⟦T101⟧](https://www.npmjs.com/package/@langchain/openai) |
| [⟦T5⟧](/oss/javascript/integrations/tools/openapi) | [  ⟦T102⟧](https://www.npmjs.com/package/@langchain/langgraph) |
| [⟦T6⟧](/oss/javascript/integrations/tools/anthropic) | [  ⟦T103⟧](https://www.npmjs.com/package/@langchain/anthropic) |
| [⟦T7⟧](/oss/javascript/integrations/tools/google) | [  ⟦T104⟧](https://www.npmjs.com/package/@langchain/google) |
| [⟦T8⟧](/oss/javascript/integrations/tools/tavily_crawl) | [  ⟦T105⟧](https://www.npmjs.com/package/@langchain/tavily) |
| [⟦T9⟧](/oss/javascript/integrations/tools/tavily_extract) | [  ⟦T106⟧](https://www.npmjs.com/package/@langchain/tavily) |
| [⟦T10⟧](/oss/javascript/integrations/tools/tavily_get_research) | [  ⟦T107⟧](https://www.npmjs.com/package/@langchain/tavily) |
| [⟦T11⟧](/oss/javascript/integrations/tools/tavily_map) | [  ⟦T108⟧](https://www.npmjs.com/package/@langchain/tavily) |
| [⟦T12⟧](/oss/javascript/integrations/tools/tavily_research) | [  ⟦T109⟧](https://www.npmjs.com/package/@langchain/tavily) |
| [⟦T13⟧](/oss/javascript/integrations/tools/tavily_search) | [  ⟦T110⟧](https://www.npmjs.com/package/@langchain/tavily) |
| [⟦T14⟧](/oss/javascript/integrations/tools/oracleai) | [  ⟦T111⟧](https://www.npmjs.com/package/@oracle/langchain-oracledb) |
| [⟦T15⟧](/oss/javascript/integrations/tools/composio) | [  ⟦T112⟧](https://www.npmjs.com/package/@composio/langchain) |
| [⟦T16⟧](/oss/javascript/integrations/tools/exa_search) | [  ⟦T113⟧](https://www.npmjs.com/package/@langchain/exa) |
| [⟦T17⟧](https://pilotfish.gai.ventures/docs/langchain) | [  ⟦T114⟧](https://www.npmjs.com/package/@gaiventures/pilotfish-mcp) |
| [⟦T18⟧](https://docs.corsair.dev/mcp-adapters/langchain) | [  ⟦T115⟧](https://www.npmjs.com/package/@corsair-dev/langchain) |
| [⟦T19⟧](/oss/javascript/integrations/tools/mcp_toolbox) | [  ⟦T116⟧](https://www.npmjs.com/package/@toolbox-sdk/core) |
| [⟦T20⟧](/oss/javascript/integrations/tools/ibm) | [  ⟦T117⟧](https://www.npmjs.com/package/@langchain/ibm) |
| [⟦T21⟧](https://github.com/Walkover-Web-Solution/viasocket-apps#langchain) | [  ⟦T118⟧](https://www.npmjs.com/package/viasocket-apps) |
| [⟦T22⟧](/oss/javascript/integrations/tools/perplexity_search) | [  ⟦T119⟧](https://www.npmjs.com/package/@langchain/perplexity) |
| [⟦T23⟧](https://agentsearchhq.com/blog/add-web-search-to-langchain-js-agent) | [  ⟦T120⟧](https://www.npmjs.com/package/@agentsearchhq/langchain) |
| [⟦T24⟧](https://docs.atomicmail.ai/langchain) | [  ⟦T121⟧](https://www.npmjs.com/package/@atomicmail/langchain) |
| [⟦T25⟧](https://github.com/acarchidi/agentforge-tools#langchain-js) | [  ⟦T122⟧](https://www.npmjs.com/package/agentforge-tools) |
| [⟦T26⟧](https://sidequestpays.com/docs#langchain) | [  ⟦T123⟧](https://www.npmjs.com/package/sidequestpays) |
| [⟦T27⟧](/oss/javascript/integrations/tools/decodo) | [  ⟦T124⟧](https://www.npmjs.com/package/@decodo/langchain-ts) |
| [⟦T28⟧](https://proompteng.github.io/bilig/) | [  ⟦T125⟧](https://www.npmjs.com/package/@bilig/workpaper) |
| [⟦T29⟧](https://x402check.dev) | [  ⟦T126⟧](https://www.npmjs.com/package/x402check-langchain) |
| [⟦T30⟧](https://fizzl.eu/agents/langchain-js/) | [  ⟦T127⟧](https://www.npmjs.com/package/fizzl-langchain) |
| [⟦T31⟧](https://github.com/scrapingrabbit/langchain-scrapingrabbit#readme) | [  ⟦T128⟧](https://www.npmjs.com/package/langchain-scrapingrabbit) |
| [⟦T32⟧](https://vericto.com/docs/langchain) | [  ⟦T129⟧](https://www.npmjs.com/package/@vericto/sdk) |
| [⟦T33⟧](https://channel3.ai/docs/langchain) | [  ⟦T130⟧](https://www.npmjs.com/package/@channel3/agent-toolkit) |
| [⟦T34⟧](https://github.com/Algiras/agentum-skills/tree/main/packages/agentum-langchain) | [  ⟦T131⟧](https://www.npmjs.com/package/agentum-langchain) |
| [⟦T35⟧](https://docs.protogrid.dev/sdk/langchain-js/) | [  ⟦T132⟧](https://www.npmjs.com/package/@protogrid/langchain) |
| [⟦T36⟧](https://precleared.dev/docs/langchain) | [  ⟦T133⟧](https://www.npmjs.com/package/precleared) |
| [⟦T37⟧](https://www.respan.ai/docs/documentation/overview) | [  ⟦T134⟧](https://www.npmjs.com/package/@respan/instrumentation-langchain) |
| [⟦T38⟧](https://www.ktemia.com/docs/langchain/) | [  ⟦T135⟧](https://www.npmjs.com/package/@ktemia/langchain) |
| [⟦T39⟧](https://github.com/letsbuild-math/cultmath-agent-tools) | [  ⟦T136⟧](https://www.npmjs.com/package/@cultmath/agent-tools) |
| [⟦T40⟧](https://safeprompt.dev/docs/langchain) | [  ⟦T137⟧](https://www.npmjs.com/package/@safeprompt.dev/langchain) |
| [⟦T41⟧](/oss/javascript/integrations/tools/falkordb) | [  ⟦T138⟧](https://www.npmjs.com/package/@falkordb/langchain-ts) |
| [⟦T42⟧](https://github.com/arcmira/integrations/tree/master/packages/langchain) | [  ⟦T139⟧](https://www.npmjs.com/package/@arcmira/langchain) |
| [⟦T43⟧](https://github.com/grokbot1233/agentreader/tree/master/packages/agentreader-langchain) | [  ⟦T140⟧](https://www.npmjs.com/package/@axiomworks/agentreader-langchain) |
| [⟦T44⟧](https://slicevm.com/docs/integrations/langchain/) | [  ⟦T141⟧](https://www.npmjs.com/package/@slicevm/langchain) |
| [⟦T45⟧](https://github.com/diffbot/langchain-diffbot-typescript) | [  ⟦T142⟧](https://www.npmjs.com/package/@diffbot/langchain) |
| [⟦T46⟧](https://github.com/diffbot/langchain-diffbot-typescript) | [  ⟦T143⟧](https://www.npmjs.com/package/@diffbot/langchain) |
| [⟦T47⟧](https://github.com/diffbot/langchain-diffbot-typescript) | [  ⟦T144⟧](https://www.npmjs.com/package/@diffbot/langchain) |
| [⟦T48⟧](https://github.com/diffbot/langchain-diffbot-typescript) | [  ⟦T145⟧](https://www.npmjs.com/package/@diffbot/langchain) |
| [⟦T49⟧](https://github.com/diffbot/langchain-diffbot-typescript) | [  ⟦T146⟧](https://www.npmjs.com/package/@diffbot/langchain) |
| [⟦T50⟧](https://github.com/diffbot/langchain-diffbot-typescript) | [  ⟦T147⟧](https://www.npmjs.com/package/@diffbot/langchain) |
| [⟦T51⟧](https://github.com/diffbot/langchain-diffbot-typescript) | [  ⟦T148⟧](https://www.npmjs.com/package/@diffbot/langchain) |
| [⟦T52⟧](https://pushary.com/docs/agents/build/langgraph?utm_source=langchain\&utm_medium=integration-directory\&utm_campaign=pushary-langgraph-js) | [  ⟦T149⟧](https://www.npmjs.com/package/@pushary/langgraph) |
| [⟦T53⟧](https://docs.pexafy.com/langchain) | [  ⟦T150⟧](https://www.npmjs.com/package/langchain-pexafy) |
| [⟦T54⟧](https://serpbit.com/custom-search-api-alternative/#frameworks) | [  ⟦T151⟧](https://www.npmjs.com/package/@serpbit/langchain) |
| [⟦T55⟧](https://serpex.dev/docs) | [  ⟦T152⟧](https://www.npmjs.com/package/langchain-serpex-js) |
| [⟦T56⟧](/oss/javascript/integrations/tools/azure_dynamic_sessions) | [  ⟦T153⟧](https://www.npmjs.com/package/@langchain/azure-dynamic-sessions) |
| [⟦T57⟧](https://github.com/konstantinbozukov/edge-signals-kits/tree/main/langchain) | [  ⟦T154⟧](https://www.npmjs.com/package/@konstantinbozukov/edge-signals-langchain) |
| [⟦T58⟧](https://docs.talordata.com/serp-api/integration/sdk-integration/how-to-set-up-talordata-with-langchain) | [  ⟦T155⟧](https://www.npmjs.com/package/langchain-talordata) |
| [⟦T59⟧](/oss/javascript/integrations/tools/clicksend) | [  ⟦T156⟧](https://www.npmjs.com/package/@clicksend/langchain-clicksend-mcp) || [⟦T60⟧](https://paymos.io/docs/server-sdks) | [  ⟦T157⟧](https://www.npmjs.com/package/@paymos/ai-tools) |
| [⟦T61⟧](https://github.com/zerohourzulu/continuity/blob/main/packages/remote-tools/README.md#langchain-tools) | [  ⟦T158⟧](https://www.npmjs.com/package/@ramex-labs/continuity-remote) |
| [⟦T62⟧](https://agentsvc.io/docs/langchain) | [  ⟦T159⟧](https://www.npmjs.com/package/agentsvc) |
| [⟦T63⟧](https://github.com/fidacy/fidacy-open) | [  ⟦T160⟧](https://www.npmjs.com/package/@fidacy/langchain) |
| [⟦T64⟧](https://github.com/MSG91/m91-sdk#langchain) | [  ⟦T161⟧](https://www.npmjs.com/package/@msg91comm/m91) |
| [⟦T65⟧](https://toolstem.com) | [  ⟦T162⟧](https://www.npmjs.com/package/langchain-toolstem) |
| [⟦T66⟧](https://hyperresearch.ai/docs/answers/langchain) | [  ⟦T163⟧](https://www.npmjs.com/package/@hyperresearch/langchain) |
| [⟦T67⟧](https://github.com/sproutsdata-ai/sproutsdata-js/tree/main/packages/langchain#readme) | [  ⟦T164⟧](https://www.npmjs.com/package/@sproutsdata.ai/langchain) |
| [⟦T68⟧](https://databazaar.io/integrations?utm_source=langchain\&utm_campaign=integration-listing#langchain) | [  ⟦T165⟧](https://www.npmjs.com/package/databazaar-agent-tools) |
| [⟦T69⟧](https://you.com/docs/integrations/langchain) | [  ⟦T166⟧](https://www.npmjs.com/package/@youdotcom-oss/langchain) |
| [⟦T70⟧](https://github.com/clawfetch/integrations#readme) | [  ⟦T167⟧](https://www.npmjs.com/package/@clawfetch/langchain) |
| [⟦T71⟧](https://docs.magichour.ai) | [  ⟦T168⟧](https://www.npmjs.com/package/langchain-magic-hour) |
| [⟦T72⟧](https://webextract.dev/docs/langchain) | [  ⟦T169⟧](https://www.npmjs.com/package/@webextract/langchain) |
| [⟦T73⟧](https://github.com/Instant-Expert/integrations/tree/main/js/langchain-instant-expert#readme) | [  ⟦T170⟧](https://www.npmjs.com/package/langchain-instant-expert) |
| [⟦T74⟧](https://github.com/User0856/snaprender-integrations/tree/main/langchain) | [  ⟦T171⟧](https://www.npmjs.com/package/langchain-snaprender) |
| [⟦T75⟧](https://oceanalt.com/en/developers/langchain) | [  ⟦T172⟧](https://www.npmjs.com/package/@oceanalt/langchain) |
| [⟦T76⟧](https://platform.iflow.cn) | [  ⟦T173⟧](https://www.npmjs.com/package/@iflow-ai/search-langchain) |
| [⟦T77⟧](/oss/javascript/integrations/tools/jigsawstack) | [  ⟦T174⟧](https://www.npmjs.com/package/@langchain/jigsawstack) |
| [⟦T78⟧](https://docs.thecontextcompany.com/frameworks/langchain-langgraph) | [  ⟦T175⟧](https://www.npmjs.com/package/@contextcompany/langchain) |
| [⟦T79⟧](https://github.com/tubeagentkit/langchain-getyoutubetranscript#readme) | [  ⟦T176⟧](https://www.npmjs.com/package/@tubeagentkit/langchain-getyoutubetranscript) |
| [⟦T80⟧](https://ceki.me) | [  ⟦T177⟧](https://www.npmjs.com/package/@ceki/langchain-ceki) |
| [⟦T81⟧](https://www.pipe0.com/docs/sdks/integrations/langchain) | [  ⟦T178⟧](https://www.npmjs.com/package/@pipe0/langchain) |
| [⟦T82⟧](https://github.com/codexvritra/signa/tree/main/sdk/langchain) | [  ⟦T179⟧](https://www.npmjs.com/package/signa-langchain) |
| [⟦T83⟧](https://github.com/satohubai/sato-hub-integrations/tree/main/packages/satohub-langchain-tools#readme) | [  ⟦T180⟧](https://www.npmjs.com/package/satohub-langchain-tools) |
| [⟦T84⟧](https://github.com/ai-worker227/aiworker-examples/tree/main/langchain) | [  ⟦T181⟧](https://www.npmjs.com/package/aiworker-langchain-tools) |
| [⟦T85⟧](https://github.com/aproxpay/langchain-aproxpay) | [  ⟦T182⟧](https://www.npmjs.com/package/langchain-aproxpay) |
| [⟦T86⟧](https://github.com/brianbooms/plugin-steward) | [  ⟦T183⟧](https://www.npmjs.com/package/@brianbooms/steward-mcp) |
| [⟦T87⟧](https://github.com/gentlegiant96202/mercedes-benz-service-reminder-mcp#readme) | [  ⟦T184⟧](https://www.npmjs.com/package/mercedes-benz-service-reminder-mcp) |
| [⟦T88⟧](/oss/javascript/integrations/tools/nia) | [  ⟦T185⟧](https://www.npmjs.com/package/@nozomioai/langchain-nia) |
| [⟦T89⟧](/oss/javascript/integrations/tools/lambda_agent) |不适用 |
| [⟦T90⟧](https://allswap.io/docs) |不适用 |
| [⟦T91⟧](https://browserless.io) |不适用 |
| [⟦T92⟧](https://github.com/crossly-dev/langchain-crossly-js) |不适用 |
| [⟦T93⟧](https://github.com/GoProxyTeam/langchain-glorycloud#readme) |不适用 |
| [⟦T94⟧](https://github.com/ANAMASGARD/gnani-langchain#readme) |不适用 |
| [⟦T95⟧](/oss/javascript/integrations/tools/json) |不适用 |
| [⟦T96⟧](https://docs.notte.cc/integrations/langchain) |不适用 |
| [⟦T97⟧](/oss/javascript/integrations/tools/sql) |不适用 |
| [⟦T98⟧](/oss/javascript/integrations/tools/vectorstore) |不适用 |
| [⟦T99⟧](/oss/javascript/integrations/tools/webbrowser) |不适用 |

> [!注意]
>
> 如果您想编写自己的工具，请参阅[Create tools](/oss/javascript/langchain/tools#create-tools)。如果您想贡献集成，请参阅[Build a new integration](/oss/javascript/contributing/integrations-langchain)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/tools/index.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。