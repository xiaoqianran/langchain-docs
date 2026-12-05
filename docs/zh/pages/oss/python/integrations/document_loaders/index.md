<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Document loader integrations | https://docs.langchain.com/oss/python/integrations/document_loaders/index -->

# 文档加载器集成

使用 LangChain Python 与文档加载器集成。

文档加载器提供了一个**标准接口**，用于将来自不同来源（例如 Slack、Notion 或 Google Drive）的数据读取为 LangChain 的 [Document](https://reference.langchain.com/python/langchain-core/documents/base/Document) 格式。
这确保了无论来源如何，都可以一致地处理数据。

所有文档加载器都实现 [⟦T1⟧](https://reference.langchain.com/python/langchain-core/document_loaders/base/BaseLoader) 接口。

集成组件
箭头显示了典型的检索流程。突出显示的组件是本页所涵盖的组件。

### 典型检索流程

### 代理能力

### 执行和状态

> [!警告]
>
> 社区文档加载器由用户贡献且未经验证。 LangChain 不审查或认可这些集成；使用它们的风险由您自行承担。

## 接口

每个文档加载器可以定义自己的参数，但它们共享一个公共 API：

* `load()`：一次加载所有文档。
* `lazy_load()`：延迟流式传输文档，对于大型数据集很有用。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain_docling.loader import DoclingLoader

FILE_PATH = "https://arxiv.org/pdf/2408.09869"

loader = DoclingLoader(file_path=FILE_PATH)

# Load all documents
documents = loader.load()

# For large datasets, lazily load documents
for document in loader.lazy_load():
    print(document)
```

## 按类别

### 生产力工具

以下文档加载器允许您从常用的生产力工具加载数据。

|文档加载器| API参考|
| - | - |
| [AgentMail](https://github.com/agentmail-to/langchain-agentmail) | [⟦T4⟧](https://github.com/agentmail-to/langchain-agentmail) |
| [Google Classroom](/oss/python/integrations/document_loaders/google_classroom) | [⟦T5⟧](https://pypi.org/project/langchain-google-classroom/) |

### 网页下面的文档加载器允许您加载网页。

|文档加载器|描述 |包/API |
| - | - | - |
| [Unstructured](/oss/python/integrations/document_loaders/unstructured_file) |使用Unstructed 加载和解析网页|套餐 |
| [Apify Dataset](https://docs.apify.com/integrations/langchain) |从 Apify 数据集加载文档 |应用程序接口 |
| [Apify Crawl](https://docs.apify.com/integrations/langchain) |按需抓取网站并将每个页面作为文档加载 |应用程序接口 |
| [Diffbot Crawl Loader](https://github.com/diffbot/langchain-diffbot#crawl-a-site) |使用 Diffbot Crawl API 抓取网站；默认情况下，每个 URL 生成一个文档，或者带有 `download=True` | 的页面内容应用程序接口 |
| [Diffbot Extract Loader](https://github.com/diffbot/langchain-diffbot#extract-a-url) |通过 Diffbot Extract API 将网页加载为 Markdown 或结构化 JSON |应用程序接口 |
| [Docling](/oss/python/integrations/document_loaders/docling) |使用Docling加载和解析网页|套餐 |
| [DomPruner](https://github.com/dong7812/dompruner-py) | DOM AST 修剪：将网页加载为紧凑的 Markdown，令牌减少 97% 以上，无需 API 密钥 |套餐 |
| [Firecrawl](https://docs.firecrawl.dev) |通过抓取/抓取/地图/提取/搜索将网站转变为干净的、可供法学硕士使用的数据 |应用程序接口 |
| [Hyperbrowser](https://docs.hyperbrowser.ai) |用于运行和扩展无头浏览器的平台，可用于抓取/爬行任何网站 |应用程序接口 |
| [OpeddFeedLoader](https://opedd.com/for-ai-agents) |将获得许可的 Opedd 内容目录加载为具有许可来源的文档 |应用程序接口 |
| [ProxyHatLoader](https://docs.proxyhat.com) |通过 ProxyHat 住宅代理加载网页作为文档 |应用程序接口 || [AgentQL](https://docs.agentql.com/) |使用 AgentQL 查询或自然语言提示从任何网页进行 Web 交互和结构化数据提取 |应用程序接口 |
| [CRW](https://fastcrw.com) |通过本地二进制文件或 fastcrw.com 云实现与 Firecrawl 兼容的开源网络抓取工具 |套餐 |
| [Plasmate](https://docs.plasmate.app/integration-langchain) |具有标记集 (SOM) 结构化 UI 提取功能的代理原生无头浏览器 |套餐 |
| [Spidra](https://docs.spidra.io) |具有真实浏览器、验证码解决和结构化数据提取的人工智能网络抓取工具 |应用程序接口 |

> [!注意]
>
> `PyPDFLoader`、`PyMuPDFLoader`、`PDFMinerLoader` 和 `PDFPlumberLoader` 位于未维护的 [⟦T11⟧](https://pypi.org/project/langchain-community/) 包中，但不应再使用。对于新工作，首选上述合作伙伴包之一。请参阅[LangChain Community sunset notice](https://github.com/langchain-ai/langchain-community/issues/674)。

### PDF

PDF 文件的合作伙伴和社区加载程序。首先列出托管合作伙伴指南。随后是来自 [⟦T12⟧](https://pypi.org/project/langchain-community/) 的经典加载器和其他社区包。如需完整下载分类目录，请参阅[All document loaders](#all-document-loaders)。|文档加载器|描述 |包/API |
| - | - | - |
| [Unstructured](/oss/python/integrations/document_loaders/unstructured_file) |使用Unstructed的开源库加载PDF |套餐 |
| [Upstage Document Parse Loader](/oss/python/integrations/document_loaders/upstage) |使用 UpstageDocumentParseLoader 加载 PDF 文件 |套餐 |
| [Docling](/oss/python/integrations/document_loaders/docling) |使用 Docling 加载 PDF 文件 |套餐 |
| `PyPDFLoader` |使用 `pypdf` (`langchain-community`) 加载 PDF 文件 |社区 |
| `PyMuPDFLoader` |使用 PyMuPDF 加载 PDF 文件 (`langchain-community`) |社区 |
| `PDFMinerLoader` |使用 PDFMiner 加载 PDF 文件 (`langchain-community`) |社区 |
| `PDFPlumberLoader` |使用 pdfplumber 加载 PDF 文件 (`langchain-community`) |社区 |
| [MinerU](https://mineru.net) |使用 MinerU 加载 PDF 和其他文档 |套餐 |
| [UnDatasIO](https://undatas.io) |使用 UnDatasIO 加载 PDF 文件 |套餐 |
| [OpenDataLoader PDF](https://github.com/opendataloader-project/langchain-opendataloader-pdf) |使用 OpenDataLoader PDF | 加载 PDF 文件套餐 |
| [CVFileLoader](https://cvfile.org) |加载带有嵌入式 Markdown、HTML 和 JSON 简历负载的 .cv PDF/A-3u 文件 |套餐 |
| [pdfmuse](https://github.com/casperkwok/pdfmuse) |确定性地加载 PDF 和 DOCX 文件，并为 RAG | 提供精确的坐标、表格和每块部分元数据套餐 |
| [oxidize-pdf](https://github.com/bzsanti/oxidize-pdf-integrations/tree/main/langchain) |使用带有元素不相交 RAG 分块的 Rust 引擎加载 PDF 文件 |套餐 |
| [pdf-inspector](https://github.com/undacmic/langchain-pdf-inspector) |使用 pdf-inspector 加载 PDF 文件 |套餐 |

### 云提供商

下面的文档加载器允许您从您最喜欢的云提供商加载文档。|文档加载器|描述 |合作伙伴套餐 | API 参考/来源 |
| - | - | - | - |
| [Azure Blob Storage](/oss/python/integrations/document_loaders/azure_blob_storage) |从 Azure Blob 存储容器或单个 Blob 加载文档 | ✅ | [⟦T22⟧](https://github.com/langchain-ai/langchain-azure/tree/main/libs/azure-storage) |
| [Google Cloud Storage Directory](/oss/python/integrations/document_loaders/google_cloud_storage_directory) |从 GCS 存储桶加载文档 | ✅ | [⟦T23⟧](https://reference.langchain.com/python/langchain-google-community/gcs_directory/GCSDirectoryLoader) |
| [Google Cloud Storage File](/oss/python/integrations/document_loaders/google_cloud_storage_file) |从 GCS 文件对象加载文档 | ✅ | [⟦T24⟧](https://reference.langchain.com/python/langchain-google-community/gcs_file/GCSFileLoader) |
| [Google Drive](/oss/python/integrations/document_loaders/google_drive) |从 Google 云端硬盘加载文档（仅限 Google 文档）| ✅ | [⟦T25⟧](https://reference.langchain.com/python/langchain-google-community/drive/GoogleDriveLoader) |

### 数据库

|文档加载器|描述 |包/API |
| - | - | - |
| [⟦T26⟧](https://github.com/langchain-ai/langchain-community/blob/f425a3ed1933173fb3694b81359d1519c4f82d36/libs/community/langchain_community/document_loaders/duckdb_loader.py) |已弃用。将 DuckDB 查询结果加载为每行一个文档 (`langchain-community`) |社区 |

### 常见文件类型

以下文档加载器允许您从常见数据格式加载数据。

|文档加载器|数据类型 |
| - | - |
| [⟦T28⟧](/oss/python/integrations/document_loaders/unstructured_file) |许多文件类型（请参阅[https://docs.unstructured.io/platform/supported-file-types](https://docs.unstructured.io/platform/supported-file-types)）|
| [⟦T29⟧](https://github.com/jaypakdevkr/HWP-Loader) | HWP/HWPX 文件 |
| [⟦T30⟧](/oss/python/integrations/document_loaders/docling) |各种文件类型（参见[https://docling-project.github.io/docling/](https://docling-project.github.io/docling/)）|
| [⟦T31⟧](https://datainsight.polarisoffice.com/playground) |各种文件类型（参见[https://datainsight.polarisoffice.com/documentation?docType=doc_extract](https://datainsight.polarisoffice.com/documentation?docType=doc_extract)）|

> [!注意]
>
> 较旧的教程通常从 `langchain_community` 导入 `TextLoader` 和 `JSONLoader`。这些类仍然在未维护的 [⟦T35⟧](https://pypi.org/project/langchain-community/) 包中提供，但不应再使用。对于新工作，首选上述合作伙伴包之一。请参阅[LangChain Community sunset notice](https://github.com/langchain-ai/langchain-community/issues/674)。

## 所有文档加载器|整合|下载 |
| :- | :- |
| [⟦T36⟧](/oss/python/integrations/document_loaders/google_bigquery) | [  ⟦T128⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T37⟧](/oss/python/integrations/document_loaders/google_cloud_storage_directory) | [  ⟦T129⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T38⟧](/oss/python/integrations/document_loaders/google_cloud_storage_file) | [  ⟦T130⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T39⟧](/oss/python/integrations/document_loaders/google_drive) | [  ⟦T131⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T40⟧](/oss/python/integrations/document_loaders/google_speech_to_text) | [  ⟦T132⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T41⟧](/oss/python/integrations/document_loaders/oracleai) | [  ⟦T133⟧](https://pypi.org/project/langchain-oracledb/) |
| [⟦T42⟧](/oss/python/integrations/document_loaders/oracleadb_loader) | [  ⟦T134⟧](https://pypi.org/project/langchain-oracledb/) |
| [⟦T43⟧](/oss/python/integrations/document_loaders/unstructured_file) | [  ⟦T135⟧](https://pypi.org/project/langchain-unstructured/) |
| [⟦T44⟧](/oss/python/integrations/document_loaders/astradb) | [  ⟦T136⟧](https://pypi.org/project/langchain-astradb/) |
| [⟦T45⟧](/oss/python/integrations/document_loaders/docling) | [  ⟦T137⟧](https://pypi.org/project/langchain-docling/) |
| [⟦T46⟧](/oss/python/integrations/document_loaders/google_alloydb) | [  ⟦T138⟧](https://pypi.org/project/langchain-google-alloydb-pg/) |
| [⟦T47⟧](https://github.com/pymupdf/langchain-pymupdf4llm) | [  ⟦T139⟧](https://pypi.org/project/langchain-pymupdf4llm/) |
| [⟦T48⟧](https://docs.apify.com/integrations/langchain) | [  ⟦T140⟧](https://pypi.org/project/langchain-apify/) |
| [⟦T49⟧](https://docs.apify.com/integrations/langchain) | [  ⟦T141⟧](https://pypi.org/project/langchain-apify/) |
| [⟦T50⟧](/oss/python/integrations/document_loaders/upstage) | [  ⟦T142⟧](https://pypi.org/project/langchain-upstage/) |
| [⟦T51⟧](https://docs.cloud.google.com/sql/docs/postgres) | [  ⟦T143⟧](https://pypi.org/project/langchain-google-cloud-sql-pg/) |
| [⟦T52⟧](/oss/python/integrations/document_loaders/google_firestore) | [  ⟦T144⟧](https://pypi.org/project/langchain-google-firestore/) |
| [⟦T53⟧](/oss/python/integrations/document_loaders/google_spanner) | [  ⟦T145⟧](https://pypi.org/project/langchain-google-spanner/) |
| [⟦T54⟧](https://github.com/docling-project/docling.rs/blob/master/crates/docling-py/README.md#langchain) | [  ⟦T146⟧](https://pypi.org/project/langchain-docling-rs/) |
| [⟦T55⟧](/oss/python/integrations/document_loaders/azure_blob_storage) | [  ⟦T147⟧](https://pypi.org/project/langchain-azure-storage/) |
| [⟦T56⟧](https://github.com/flatmark-dev/flatmark-integrations/blob/main/langchain/README.md) | [  ⟦T148⟧](https://pypi.org/project/langchain-flatmark/) |
| [⟦T57⟧](https://docs.firecrawl.dev) | [  ⟦T149⟧](https://pypi.org/project/langchain-firecrawl/) |
| [⟦T58⟧](https://github.com/hyeonsang010716/OpenDocKit/blob/main/docs/integrations.md#langchain) | [  ⟦T150⟧](https://pypi.org/project/opendockit/) |
| [⟦T59⟧](https://github.com/opendataloader-project/langchain-opendataloader-pdf) | [  ⟦T151⟧](https://pypi.org/project/langchain-opendataloader-pdf/) |
| [⟦T60⟧](https://anakin.io/docs/documentation) | [  ⟦T152⟧](https://pypi.org/project/langchain-anakin/) |
| [⟦T61⟧](/oss/python/integrations/document_loaders/docugami) | [  ⟦T153⟧](https://pypi.org/project/docugami-langchain/) |
| [⟦T62⟧](https://github.com/jaypakdevkr/HWP-Loader) | [  ⟦T154⟧](https://pypi.org/project/langchain-hwp-hwpx-loader/) |
| [⟦T63⟧](https://dev.writer.com/api-reference/tool-api/pdf-parser#parse-pdf) | [  ⟦T155⟧](https://pypi.org/project/langchain-writer/) |
| [⟦T64⟧](https://github.com/singlestore-labs/langchain-singlestore/) | [  ⟦T156⟧](https://pypi.org/project/langchain-singlestore/) |
| [⟦T65⟧](https://github.com/aqib0770/langchain-yt-dlp) | [  ⟦T157⟧](https://pypi.org/project/langchain-yt-dlp/) |
| [⟦T66⟧](https://superpdf.ai/docs/python/langchain-llamaindex#langchain) | [  ⟦T158⟧](https://pypi.org/project/langchain-superpdf/) |
| [⟦T67⟧](https://mesharc.dev/docs/langchain) | [  ⟦T159⟧](https://pypi.org/project/langchain-mesharc/) |
| [⟦T68⟧](https://www.hyperbrowser.ai/docs/home) | [  ⟦T160⟧](https://pypi.org/project/langchain-hyperbrowser/) |
| [⟦T69⟧](https://github.com/fastocr-org/langchain-fastocr#readme) | [  ⟦T161⟧](https://pypi.org/project/langchain-fastocr/) |
| [⟦T70⟧](https://replylayer.ai/docs/guides/langchain) | [  ⟦T162⟧](https://pypi.org/project/langchain-replylayer/) |
| [⟦T71⟧](https://docs.hydrafetch.com) | [  ⟦T163⟧](https://pypi.org/project/langchain-hydrafetch/) |
| [⟦T72⟧](https://github.com/arsbr/Veritensor) | [  ⟦T164⟧](https://pypi.org/project/veritensor/) |
| [⟦T73⟧](https://docs.spidra.io) | [  ⟦T165⟧](https://pypi.org/project/langchain-spidra/) |
| [⟦T74⟧](https://github.com/undacmic/langchain-pdf-inspector) | [  ⟦T166⟧](https://pypi.org/project/langchain-pdf-inspector/) |
| [⟦T75⟧](https://webcrawlerapi.com/docs/sdk/langchain) | [  ⟦T167⟧](https://pypi.org/project/webcrawlerapi-langchain/) |
| [⟦T76⟧](https://fastcrw.com) | [  ⟦T168⟧](https://pypi.org/project/langchain-crw/) |
| [⟦T77⟧](/oss/python/integrations/document_loaders/google_bigtable) | [  ⟦T169⟧](https://pypi.org/project/langchain-google-bigtable/) |
| [⟦T78⟧](https://github.com/10Pines/langchain-outline) | [  ⟦T170⟧](https://pypi.org/project/langchain-outline/) |
| [⟦T79⟧](https://mineru.net) | [  ⟦T171⟧](https://pypi.org/project/langchain-mineru/) |
| [⟦T80⟧](https://github.com/diffbot/langchain-diffbot#crawl-a-site) | [  ⟦T172⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T81⟧](https://github.com/diffbot/langchain-diffbot#extract-a-url) | [  ⟦T173⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T82⟧](https://github.com/dong7812/dompruner-py) | [  ⟦T174⟧](https://pypi.org/project/dompruner/) |
| [⟦T83⟧](https://datainsight.polarisoffice.com/playground) | [  ⟦T175⟧](https://pypi.org/project/langchain-polaris-ai-datainsight/) |
| [⟦T84⟧](https://proxmint.com/docs/langchain) | [  ⟦T176⟧](https://pypi.org/project/langchain-proxmint/) |
| [⟦T85⟧](/oss/python/integrations/document_loaders/google_memorystore_redis) | [  ⟦T177⟧](https://pypi.org/project/langchain-google-memorystore-redis/) |
| [⟦T86⟧](https://pymupdf.readthedocs.io/en/latest/langchain) | [  ⟦T178⟧](https://pypi.org/project/langchain-pymupdf-layout/) |
| [⟦T87⟧](https://opedd.com/for-ai-agents) | [  ⟦T179⟧](https://pypi.org/project/langchain-opedd/) |
| [⟦T88⟧](https://developer.box.com/) | [  ⟦T180⟧](https://pypi.org/project/langchain-box/) |
| [⟦T89⟧](https://pypi.org/project/langchain-anytomarkdown/) | [  ⟦T181⟧](https://pypi.org/project/langchain-anytomarkdown/) |
| [⟦T90⟧](https://github.com/kanavsingla28/web2md-clients/tree/main/python#readme) | [  ⟦T182⟧](https://pypi.org/project/web2md-client/) |
| [⟦T91⟧](https://www.paddleocr.com) | [  ⟦T183⟧](https://pypi.org/project/langchain-paddleocr/) |
| [⟦T92⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Loader.md#alfrescoloader) | [  ⟦T184⟧](https://pypi.org/project/langchain-opendma/) || [⟦T93⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Loader.md) | [  ⟦T185⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T94⟧](https://comment-scraper.com/langchain) | [  ⟦T186⟧](https://pypi.org/project/langchain-comment-scraper/) |
| [⟦T95⟧](/oss/python/integrations/document_loaders/google_classroom) | [  ⟦T187⟧](https://pypi.org/project/langchain-google-classroom/) |
| [⟦T96⟧](/oss/python/integrations/document_loaders/google_cloud_sql_mysql) | [  ⟦T188⟧](https://pypi.org/project/langchain-google-cloud-sql-mysql/) |
| [⟦T97⟧](https://github.com/kineticadb/langchain-kinetica) | [  ⟦T189⟧](https://pypi.org/project/langchain-kinetica/) |
| [⟦T98⟧](/oss/python/integrations/document_loaders/google_datastore) | [  ⟦T190⟧](https://pypi.org/project/langchain-google-datastore/) |
| [⟦T99⟧](https://docs.agentql.com/home) | [  ⟦T191⟧](https://pypi.org/project/langchain-agentql/) |
| [⟦T100⟧](https://www.importly.io/docs/integrations/langchain) | [  ⟦T192⟧](https://pypi.org/project/langchain-importly/) |
| [⟦T101⟧](https://cvfile.org) | [  ⟦T193⟧](https://pypi.org/project/langchain-cvfile/)​​ |
| [⟦T102⟧](https://docs.proxyhat.com) | [  ⟦T194⟧](https://pypi.org/project/langchain-proxyhat/) |
| [⟦T103⟧](https://docs.airbyte.com/integrations/) | [  ⟦T195⟧](https://pypi.org/project/langchain-airbyte/) |
| [⟦T104⟧](https://capslane.com/integrations/langchain) | [  ⟦T196⟧](https://pypi.org/project/capslane/) |
| [⟦T105⟧](https://github.com/casperkwok/pdfmuse) | [  ⟦T197⟧](https://pypi.org/project/langchain-pdfmuse/) |
| [⟦T106⟧](https://lyrenth.com/docs/integrations) | [  ⟦T198⟧](https://pypi.org/project/langchain-lyrenth/) |
| [⟦T107⟧](https://docs.plasmate.app/integration-langchain) | [  ⟦T199⟧](https://pypi.org/project/langchain-plasmate/) |
| [⟦T108⟧](https://undatas.io) | [  ⟦T200⟧](https://pypi.org/project/langchain-undatasio/) |
| [⟦T109⟧](https://github.com/enconvert/langchain-enconvert) | [  ⟦T201⟧](https://pypi.org/project/langchain-enconvert/) |
| [⟦T110⟧](https://soniox.com/docs/stt/concepts/supported-languages) | [  ⟦T202⟧](https://pypi.org/project/langchain-soniox/) |
| [⟦T111⟧](https://github.com/agentmail-to/langchain-agentmail) | [  ⟦T203⟧](https://pypi.org/project/langchain-agentmail/) |
| [⟦T112⟧](https://quanticdata.io/docs/) | [  ⟦T204⟧](https://pypi.org/project/langchain-quanticdata/) |
| [⟦T113⟧](/oss/python/integrations/document_loaders/google_cloud_sql_mssql) | [  ⟦T205⟧](https://pypi.org/project/langchain-google-cloud-sql-mssql/) |
| [⟦T114⟧](https://github.com/bzsanti/oxidize-pdf-integrations/tree/main/langchain) | [  ⟦T206⟧](https://pypi.org/project/langchain-oxidize-pdf/) |
| [⟦T115⟧](https://github.com/pdfluent/pdfluent-sdk/tree/main/integrations/langchain-pdfluent#readme) | [  ⟦T207⟧](https://pypi.org/project/langchain-pdfluent/) |
| [⟦T116⟧](https://docs.xns.tech) | [  ⟦T208⟧](https://pypi.org/project/langchain-xns/) |
| [⟦T117⟧](https://docs.xns.tech) | [  ⟦T209⟧](https://pypi.org/project/langchain-xns/) |
| [⟦T118⟧](https://github.com/googleapis/langchain-google-el-carro-python/) | [  ⟦T210⟧](https://pypi.org/project/langchain-google-el-carro/) |
| [⟦T119⟧](/oss/python/integrations/document_loaders/powerscale) | [  ⟦T211⟧](https://pypi.org/project/powerscale-rag-connector/) |
| [⟦T120⟧](https://github.com/tubeagentkit/langchain-getyoutubetranscript#document-loader) | [  ⟦T212⟧](https://pypi.org/project/langchain-getyoutubetranscript/) |
| [⟦T121⟧](https://www.easytranscriber.com/docs/langchain) | [  ⟦T213⟧](https://pypi.org/project/langchain-easytranscriber/) |
| [⟦T122⟧](https://cellprose.com/guide/) | [  ⟦T214⟧](https://pypi.org/project/langchain-cellprose/) |
| [⟦T123⟧](https://github.com/Omniwot/section-anything/tree/main/packages/langchain-section-anything) | [  ⟦T215⟧](https://pypi.org/project/langchain-section-anything/) |
| [⟦T124⟧](https://github.com/agentreader-xyz/agentreader-python/tree/main/langchain-agentreader) |不适用 |
| [⟦T125⟧](/oss/python/integrations/document_loaders/langsmith) |不适用 |
| [⟦T126⟧](https://readanydoc.com/docs/guides/integrations/) |不适用 |
| [⟦T127⟧](https://transcriptfetch.com/docs/langchain) |不适用 |

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/document_loaders/index.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。