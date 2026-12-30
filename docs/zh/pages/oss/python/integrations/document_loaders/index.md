<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Document loader integrations | https://docs.langchain.com/oss/python/integrations/document_loaders/index -->

# 文档加载器集成

Integrate with document loaders using LangChain Python.

Document loaders provide a **standard interface** for reading data from different sources (such as Slack, Notion, or Google Drive) into LangChain’s [Document](https://reference.langchain.com/python/langchain-core/documents/base/Document) format.
This ensures that data can be handled consistently regardless of the source.

All document loaders implement the [⟦T1⟧](https://reference.langchain.com/python/langchain-core/document_loaders/base/BaseLoader) interface.

集成组件
箭头显示了典型的检索流程。突出显示的组件是本页所涵盖的组件。

### 典型检索流程

### 代理能力

### 执行和状态

> [!警告]
>
> Community document loaders are user-contributed and unverified. LangChain does not review or endorse these integrations;使用它们的风险由您自行承担。

## 接口

Each document loader may define its own parameters, but they share a common API:

* `load()`：一次加载所有文档。
* `lazy_load()`: Streams documents lazily, useful for large datasets.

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

The below document loaders allow you to load data from commonly used productivity tools.

|文档加载器| API参考|
| - | - |
| [AgentMail](https://github.com/agentmail-to/langchain-agentmail) | [⟦T4⟧](https://github.com/agentmail-to/langchain-agentmail) |
| [Google Classroom](/oss/python/integrations/document_loaders/google_classroom) | [⟦T5⟧](https://pypi.org/project/langchain-google-classroom/) |

### 网页The below document loaders allow you to load webpages.

|文档加载器|描述 |包/API |
| - | - | - |
| [Unstructured](/oss/python/integrations/document_loaders/unstructured_file) |使用Unstructed 加载和解析网页|套餐 |
| [Apify Dataset](https://docs.apify.com/integrations/langchain) |从 Apify 数据集加载文档 |应用程序接口 |
| [Apify Crawl](https://docs.apify.com/integrations/langchain) | Crawl a website on demand and load each page as a Document |应用程序接口 |
| [Diffbot Crawl Loader](https://github.com/diffbot/langchain-diffbot#crawl-a-site) |使用 Diffbot Crawl API 抓取网站； yields one Document per URL by default, or page content with `download=True` |应用程序接口 |
| [Diffbot Extract Loader](https://github.com/diffbot/langchain-diffbot#extract-a-url) | Load web pages as Markdown or structured JSON via the Diffbot Extract API |应用程序接口 |
| [Docling](/oss/python/integrations/document_loaders/docling) |使用Docling加载和解析网页|套餐 |
| [DomPruner](https://github.com/dong7812/dompruner-py) | DOM AST pruning: loads web pages as compact Markdown with 97%+ token reduction, no API key |套餐 |
| [Firecrawl](https://docs.firecrawl.dev) | Turns websites into clean, LLM-ready data via scrape/crawl/map/extract/search |应用程序接口 |
| [Hyperbrowser](https://docs.hyperbrowser.ai) | Platform for running and scaling headless browsers, can be used to scrape/crawl any site |应用程序接口 |
| [OpeddFeedLoader](https://opedd.com/for-ai-agents) | Load a licensed Opedd content catalog as Documents with licensing provenance |应用程序接口 |
| [ProxyHatLoader](https://github.com/ProxyHatCom/langchain-proxyhat#readme) | Load web pages through ProxyHat residential proxies as Documents |应用程序接口 || [AgentQL](https://docs.agentql.com/) | Web interaction and structured data extraction from any web page using an AgentQL query or a Natural Language prompt |应用程序接口 |
| [CRW](https://fastcrw.com) | Open-source Firecrawl-compatible web scraper via local binary or fastcrw.com cloud |套餐 |
| [Plasmate](https://docs.plasmate.app/integration-langchain) | Agent-native headless browser with Set of Mark (SOM) structured UI extraction |套餐 |
| [Spidra](https://docs.spidra.io) | AI-powered web scraper with real browsers, CAPTCHA solving, and structured data extraction |应用程序接口 |
| [⟦T7⟧](https://github.com/langchain-ai/langchain-community/blob/f425a3ed1933173fb3694b81359d1519c4f82d36/libs/community/langchain_community/document_loaders/scrapfly.py) |已弃用。 Load web pages as Markdown or text through the Scrapfly API (`langchain-community`) |社区 |

> [!注意]
>
> `PyPDFLoader`, `PyMuPDFLoader`, `PDFMinerLoader`, and `PDFPlumberLoader` live in the unmaintained [⟦T13⟧](https://pypi.org/project/langchain-community/) package but should no longer be used. Prefer one of the partner packages above for new work.请参阅[LangChain Community sunset notice](https://github.com/langchain-ai/langchain-community/issues/674)。

### PDF

PDF 文件的合作伙伴和社区加载程序。首先列出托管合作伙伴指南。 Classic loaders from [⟦T14⟧](https://pypi.org/project/langchain-community/) and other community packages follow. For the full download-sorted catalog, see [All document loaders](#all-document-loaders).|文档加载器|描述 |包/API |
| - | - | - |
| [Unstructured](/oss/python/integrations/document_loaders/unstructured_file) | Uses Unstructured's open source library to load PDFs |套餐 |
| [Upstage Document Parse Loader](/oss/python/integrations/document_loaders/upstage) | Load PDF files using UpstageDocumentParseLoader |套餐 |
| [Docling](/oss/python/integrations/document_loaders/docling) |使用 Docling 加载 PDF 文件 |套餐 |
| `PyPDFLoader` |使用 `pypdf` (`langchain-community`) 加载 PDF 文件 |社区 |
| `PyMuPDFLoader` | Load PDF files with PyMuPDF (`langchain-community`) |社区 |
| `PDFMinerLoader` |使用 PDFMiner 加载 PDF 文件 (`langchain-community`) |社区 |
| `PDFPlumberLoader` |使用 pdfplumber 加载 PDF 文件 (`langchain-community`) |社区 |
| [MinerU](https://mineru.net) |使用 MinerU 加载 PDF 和其他文档 |套餐 |
| [UnDatasIO](https://undatas.io) |使用 UnDatasIO 加载 PDF 文件 |套餐 |
| [OpenDataLoader PDF](https://github.com/opendataloader-project/langchain-opendataloader-pdf) |使用 OpenDataLoader PDF | 加载 PDF 文件套餐 |
| [CVFileLoader](https://cvfile.org) | Load .cv PDF/A-3u files with embedded Markdown, HTML, and JSON Resume payloads |套餐 |
| [pdfmuse](https://github.com/casperkwok/pdfmuse) | Load PDF and DOCX files deterministically, with exact coordinates, tables and per-block section metadata for RAG |套餐 |
| [oxidize-pdf](https://github.com/bzsanti/oxidize-pdf-integrations/tree/main/langchain) | Load PDF files using a Rust engine with element-disjoint RAG chunking |套餐 |
| [pdf-inspector](https://github.com/undacmic/langchain-pdf-inspector) |使用 pdf-inspector 加载 PDF 文件 |套餐 |
| [ReadAnyDoc](https://readanydoc.com/docs/guides/integrations/) | Load PDFs, scans and photos as Markdown with page numbers, read by a vision model you choose |套餐 |### 云提供商

下面的文档加载器允许您从您最喜欢的云提供商加载文档。

|文档加载器|描述 |合作伙伴套餐 | API 参考/来源 |
| - | - | - | - |
| [Azure Blob Storage](/oss/python/integrations/document_loaders/azure_blob_storage) |从 Azure Blob 存储容器或单个 Blob 加载文档 | ✅ | [⟦T24⟧](https://github.com/langchain-ai/langchain-azure/tree/main/libs/azure-storage) |
| [Google Cloud Storage Directory](/oss/python/integrations/document_loaders/google_cloud_storage_directory) | Load documents from GCS bucket | ✅ | [⟦T25⟧](https://reference.langchain.com/python/langchain-google-community/gcs_directory/GCSDirectoryLoader) |
| [Google Cloud Storage File](/oss/python/integrations/document_loaders/google_cloud_storage_file) | Load documents from GCS file object | ✅ | [⟦T26⟧](https://reference.langchain.com/python/langchain-google-community/gcs_file/GCSFileLoader) |
| [Google Drive](/oss/python/integrations/document_loaders/google_drive) |从 Google 云端硬盘加载文档（仅限 Google 文档）| ✅ | [⟦T27⟧](https://reference.langchain.com/python/langchain-google-community/drive/GoogleDriveLoader) |

### 数据库

|文档加载器|描述 |包/API |
| - | - | - |
| [⟦T28⟧](https://github.com/langchain-ai/langchain-community/blob/f425a3ed1933173fb3694b81359d1519c4f82d36/libs/community/langchain_community/document_loaders/duckdb_loader.py) |已弃用。将 DuckDB 查询结果加载为每行一个文档 (`langchain-community`) |社区 |

### 常见文件类型

以下文档加载器允许您从常见数据格式加载数据。

|文档加载器|数据类型 |
| - | - |
| [⟦T30⟧](/oss/python/integrations/document_loaders/unstructured_file) | Many file types (see [https://docs.unstructured.io/platform/supported-file-types](https://docs.unstructured.io/platform/supported-file-types)) |
| [⟦T31⟧](https://github.com/jaypakdevkr/HWP-Loader) | HWP/HWPX 文件 |
| [⟦T32⟧](/oss/python/integrations/document_loaders/docling) | Various file types (see [https://docling-project.github.io/docling/](https://docling-project.github.io/docling/)) |
| [⟦T33⟧](https://datainsight.polarisoffice.com/playground) | Various file types (see [https://datainsight.polarisoffice.com/documentation?docType=doc_extract](https://datainsight.polarisoffice.com/documentation?docType=doc_extract)) |
| [⟦T34⟧](https://readanydoc.com/docs/guides/integrations/) | PDF、图像、DOCX、XLSX、PPTX、CSV 和电子邮件文件（请参阅 [https://readanydoc.com/docs/guides/file-types/](https://readanydoc.com/docs/guides/file-types/)）|> [!注意]
>
> 较旧的教程通常从 `langchain_community` 导入 `TextLoader` 和 `JSONLoader`。这些类仍然在未维护的 [⟦T38⟧](https://pypi.org/project/langchain-community/) 包中提供，但不应再使用。对于新工作，首选上述合作伙伴包之一。 See the [LangChain Community sunset notice](https://github.com/langchain-ai/langchain-community/issues/674).

## All document loaders

|整合 |下载 |
| :-| :-|
| [⟦T39⟧](/oss/python/integrations/document_loaders/google_bigquery) | [  ⟦T138⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T40⟧](/oss/python/integrations/document_loaders/google_cloud_storage_directory) | [  ⟦T139⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T41⟧](/oss/python/integrations/document_loaders/google_cloud_storage_file) | [  ⟦T140⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T42⟧](/oss/python/integrations/document_loaders/google_drive) | [  ⟦T141⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T43⟧](/oss/python/integrations/document_loaders/google_speech_to_text) | [  ⟦T142⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T44⟧](/oss/python/integrations/document_loaders/astradb) | [  ⟦T143⟧](https://pypi.org/project/langchain-astradb/) |
| [⟦T45⟧](/oss/python/integrations/document_loaders/oracleai) | [  ⟦T144⟧](https://pypi.org/project/langchain-oracledb/) |
| [⟦T46⟧](/oss/python/integrations/document_loaders/oracleadb_loader) | [  ⟦T145⟧](https://pypi.org/project/langchain-oracledb/) |
| [⟦T47⟧](/oss/python/integrations/document_loaders/unstructured_file) | [  ⟦T146⟧](https://pypi.org/project/langchain-unstructured/) |
| [⟦T48⟧](/oss/python/integrations/document_loaders/google_alloydb) | [  ⟦T147⟧](https://pypi.org/project/langchain-google-alloydb-pg/) |
| [⟦T49⟧](/oss/python/integrations/document_loaders/docling) | [  ⟦T148⟧](https://pypi.org/project/langchain-docling/) |
| [⟦T50⟧](https://github.com/pymupdf/langchain-pymupdf4llm) | [  ⟦T149⟧](https://pypi.org/project/langchain-pymupdf4llm/) |
| [⟦T51⟧](/oss/python/integrations/document_loaders/upstage) | [  ⟦T150⟧](https://pypi.org/project/langchain-upstage/) |
| [⟦T52⟧](https://docs.apify.com/integrations/langchain) | [  ⟦T151⟧](https://pypi.org/project/langchain-apify/) |
| [⟦T53⟧](https://docs.apify.com/integrations/langchain) | [  ⟦T152⟧](https://pypi.org/project/langchain-apify/) |
| [⟦T54⟧](https://docs.cloud.google.com/sql/docs/postgres) | [  ⟦T153⟧](https://pypi.org/project/langchain-google-cloud-sql-pg/) |
| [⟦T55⟧](/oss/python/integrations/document_loaders/google_firestore) | [  ⟦T154⟧](https://pypi.org/project/langchain-google-firestore/) |
| [⟦T56⟧](https://github.com/hyeonsang010716/OpenDocKit/blob/main/docs/integrations.md#langchain) | [  ⟦T155⟧](https://pypi.org/project/opendockit/) |
| [⟦T57⟧](https://docs.firecrawl.dev) | [  ⟦T156⟧](https://pypi.org/project/langchain-firecrawl/) |
| [⟦T58⟧](https://github.com/docling-project/docling.rs/blob/master/crates/docling-py/README.md#langchain) | [  ⟦T157⟧](https://pypi.org/project/langchain-docling-rs/) |
| [⟦T59⟧](/oss/python/integrations/document_loaders/google_spanner) | [  ⟦T158⟧](https://pypi.org/project/langchain-google-spanner/) |
| [⟦T60⟧](https://dev.writer.com/api-reference/tool-api/pdf-parser#parse-pdf) | [  ⟦T159⟧](https://pypi.org/project/langchain-writer/) |
| [⟦T61⟧](/oss/python/integrations/document_loaders/docugami) | [  ⟦T160⟧](https://pypi.org/project/docugami-langchain/) |
| [⟦T62⟧](https://github.com/nace-ai/langchain-nace#documents-ndi) | [  ⟦T161⟧](https://pypi.org/project/langchain-nace/) |
| [⟦T63⟧](/oss/python/integrations/document_loaders/azure_blob_storage) | [  ⟦T162⟧](https://pypi.org/project/langchain-azure-storage/) |
| [⟦T64⟧](https://www.hyperbrowser.ai/docs/home) | [  ⟦T163⟧](https://pypi.org/project/langchain-hyperbrowser/) |
| [⟦T65⟧](https://github.com/opendataloader-project/langchain-opendataloader-pdf) | [  ⟦T164⟧](https://pypi.org/project/langchain-opendataloader-pdf/) |
| [⟦T66⟧](https://cellprose.com/guide/) | [  ⟦T165⟧](https://pypi.org/project/langchain-cellprose/) |
| [⟦T67⟧](https://github.com/flatmark-dev/flatmark-integrations/blob/main/langchain/README.md) | [  ⟦T166⟧](https://pypi.org/project/langchain-flatmark/) |
| [⟦T68⟧](https://www.importly.io/docs/integrations/langchain) | [  ⟦T167⟧](https://pypi.org/project/langchain-importly/) |
| [⟦T69⟧](https://developer.box.com/) | [  ⟦T168⟧](https://pypi.org/project/langchain-box/) |
| [⟦T70⟧](https://github.com/KrushnaVardhanReddy/PaperPilot/tree/main/integrations/langchain-paperpilot#readme) | [  ⟦T169⟧](https://pypi.org/project/langchain-paperpilot/) |
| [⟦T71⟧](https://github.com/Omniwot/section-anything/tree/main/packages/langchain-section-anything) | [  ⟦T170⟧](https://pypi.org/project/langchain-section-anything/) |
| [⟦T72⟧](https://github.com/arsbr/Veritensor) | [  ⟦T171⟧](https://pypi.org/project/veritensor/) |
| [⟦T73⟧](https://github.com/singlestore-labs/langchain-singlestore/) | [  ⟦T172⟧](https://pypi.org/project/langchain-singlestore/) |
| [⟦T74⟧](https://docs.spidra.io) | [  ⟦T173⟧](https://pypi.org/project/langchain-spidra/) |
| [⟦T75⟧](https://github.com/aqib0770/langchain-yt-dlp) | [  ⟦T174⟧](https://pypi.org/project/langchain-yt-dlp/) |
| [⟦T76⟧](https://docchunker.com/docs/langchain) | [  ⟦T175⟧](https://pypi.org/project/docchunker/) |
| [⟦T77⟧](https://github.com/agentreader-xyz/agentreader-python/tree/main/langchain-agentreader) | [  ⟦T176⟧](https://pypi.org/project/langchain-agentreader/) |
| [⟦T78⟧](https://fastcrw.com) | [  ⟦T177⟧](https://pypi.org/project/langchain-crw/) |
| [⟦T79⟧](/oss/python/integrations/document_loaders/google_bigtable) | [  ⟦T178⟧](https://pypi.org/project/langchain-google-bigtable/) |
| [⟦T80⟧](https://github.com/jaypakdevkr/HWP-Loader) | [  ⟦T179⟧](https://pypi.org/project/langchain-hwp-hwpx-loader/) |
| [⟦T81⟧](https://docs.hydrafetch.com) | [  ⟦T180⟧](https://pypi.org/project/langchain-hydrafetch/) |
| [⟦T82⟧](https://docs.otari.ai/guides/integrations/langchain#images-and-audio) | [  ⟦T181⟧](https://pypi.org/project/langchain-otari/) |
| [⟦T83⟧](https://docs.otari.ai/guides/integrations/langchain#retrieve-snippets-and-load-pages) | [  ⟦T182⟧](https://pypi.org/project/langchain-otari/) || [⟦T84⟧](https://github.com/ProxyHatCom/langchain-proxyhat#readme) | [  ⟦T183⟧](https://pypi.org/project/langchain-proxyhat/) |
| [⟦T85⟧](https://pymupdf.readthedocs.io/en/latest/langchain) | [  ⟦T184⟧](https://pypi.org/project/langchain-pymupdf-layout/) |
| [⟦T86⟧](https://readanydoc.com/docs/guides/integrations/) | [  ⟦T185⟧](https://pypi.org/project/langchain-readanydoc/) |
| [⟦T87⟧](https://transcriptfetch.com/docs/langchain) | [  ⟦T186⟧](https://pypi.org/project/langchain-transcriptfetch/) |
| [⟦T88⟧](https://docs.xns.tech) | [  ⟦T187⟧](https://pypi.org/project/langchain-xns/) |
| [⟦T89⟧](https://docs.xns.tech) | [  ⟦T188⟧](https://pypi.org/project/langchain-xns/) |
| [⟦T90⟧](https://mineru.net) | [  ⟦T189⟧](https://pypi.org/project/langchain-mineru/) |
| [⟦T91⟧](/oss/python/integrations/document_loaders/google_cloud_sql_mysql) | [  ⟦T190⟧](https://pypi.org/project/langchain-google-cloud-sql-mysql/) |
| [⟦T92⟧](https://github.com/10Pines/langchain-outline) | [  ⟦T191⟧](https://pypi.org/project/langchain-outline/)​​ |
| [⟦T93⟧](https://github.com/pdfluent/pdfluent-sdk/tree/main/integrations/langchain-pdfluent#readme) | [  ⟦T192⟧](https://pypi.org/project/langchain-pdfluent/) |
| [⟦T94⟧](https://datainsight.polarisoffice.com/playground) | [  ⟦T193⟧](https://pypi.org/project/langchain-polaris-ai-datainsight/) |
| [⟦T95⟧](https://github.com/diffbot/langchain-diffbot#crawl-a-site) | [  ⟦T194⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T96⟧](https://github.com/diffbot/langchain-diffbot#extract-a-url) | [  ⟦T195⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T97⟧](https://github.com/guptaprakhariitr/citrel-reader-python#langchain) | [  ⟦T196⟧](https://pypi.org/project/citrel-reader/) |
| [⟦T98⟧](https://replylayer.ai/docs/guides/langchain) | [  ⟦T197⟧](https://pypi.org/project/langchain-replylayer/) |
| [⟦T99⟧](https://opedd.com/for-ai-agents) | [  ⟦T198⟧](https://pypi.org/project/langchain-opedd/) |
| [⟦T100⟧](https://github.com/fastocr-org/langchain-fastocr#readme) | [  ⟦T199⟧](https://pypi.org/project/langchain-fastocr/) |
| [⟦T101⟧](https://anakin.io/docs/documentation) | [  ⟦T200⟧](https://pypi.org/project/langchain-anakin/) |
| [⟦T102⟧](https://github.com/dong7812/dompruner-py) | [  ⟦T201⟧](https://pypi.org/project/dompruner/) |
| [⟦T103⟧](https://github.com/lfpalomaresg/tablewise-integrations/tree/main/langchain-tablewise) | [  ⟦T202⟧](https://pypi.org/project/langchain-tablewise/) |
| [⟦T104⟧](/oss/python/integrations/document_loaders/google_classroom) | [  ⟦T203⟧](https://pypi.org/project/langchain-google-classroom/) |
| [⟦T105⟧](https://www.paddleocr.com) | [  ⟦T204⟧](https://pypi.org/project/langchain-paddleocr/) |
| [⟦T106⟧](/oss/python/integrations/document_loaders/google_datastore) | [  ⟦T205⟧](https://pypi.org/project/langchain-google-datastore/) |
| [⟦T107⟧](/oss/python/integrations/document_loaders/google_cloud_sql_mssql) | [  ⟦T206⟧](https://pypi.org/project/langchain-google-cloud-sql-mssql/) |
| [⟦T108⟧](https://github.com/kineticadb/langchain-kinetica) | [  ⟦T207⟧](https://pypi.org/project/langchain-kinetica/) |
| [⟦T109⟧](https://webcrawlerapi.com/docs/sdk/langchain) | [  ⟦T208⟧](https://pypi.org/project/webcrawlerapi-langchain/) |
| [⟦T110⟧](https://github.com/undacmic/langchain-pdf-inspector) | [  ⟦T209⟧](https://pypi.org/project/langchain-pdf-inspector/) |
| [⟦T111⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Loader.md#alfrescoloader) | [  ⟦T210⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T112⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Loader.md) | [  ⟦T211⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T113⟧](/oss/python/integrations/document_loaders/google_memorystore_redis) | [  ⟦T212⟧](https://pypi.org/project/langchain-google-memorystore-redis/) |
| [⟦T114⟧](https://docs.agentql.com/home) | [  ⟦T213⟧](https://pypi.org/project/langchain-agentql/) |
| [⟦T115⟧](https://lyrenth.com/docs/integrations) | [  ⟦T214⟧](https://pypi.org/project/langchain-lyrenth/) |
| [⟦T116⟧](https://www.easytranscriber.com/docs/langchain) | [  ⟦T215⟧](https://pypi.org/project/langchain-easytranscriber/) |
| [⟦T117⟧](https://github.com/tubeagentkit/langchain-getyoutubetranscript#document-loader) | [  ⟦T216⟧](https://pypi.org/project/langchain-getyoutubetranscript/) |
| [⟦T118⟧](https://superpdf.ai/docs/python/langchain-llamaindex#langchain) | [  ⟦T217⟧](https://pypi.org/project/langchain-superpdf/) |
| [⟦T119⟧](https://cvfile.org) | [  ⟦T218⟧](https://pypi.org/project/langchain-cvfile/) |
| [⟦T120⟧](https://docs.airbyte.com/integrations/) | [  ⟦T219⟧](https://pypi.org/project/langchain-airbyte/) |
| [⟦T121⟧](https://mesharc.dev/docs/langchain) | [  ⟦T220⟧](https://pypi.org/project/langchain-mesharc/) |
| [⟦T122⟧](https://soniox.com/docs/stt/concepts/supported-languages) | [  ⟦T221⟧](https://pypi.org/project/langchain-soniox/) |
| [⟦T123⟧](https://pypi.org/project/langchain-anytomarkdown/) | [  ⟦T222⟧](https://pypi.org/project/langchain-anytomarkdown/) |
| [⟦T124⟧](https://undatas.io) | [  ⟦T223⟧](https://pypi.org/project/langchain-undatasio/) |
| [⟦T125⟧](https://docs.plasmate.app/integration-langchain) | [  ⟦T224⟧](https://pypi.org/project/langchain-plasmate/) |
| [⟦T126⟧](https://comment-scraper.com/langchain) | [  ⟦T225⟧](https://pypi.org/project/langchain-comment-scraper/) |
| [⟦T127⟧](https://github.com/casperkwok/pdfmuse) | [  ⟦T226⟧](https://pypi.org/project/langchain-pdfmuse/) |
| [⟦T128⟧](https://github.com/agentmail-to/langchain-agentmail) | [  ⟦T227⟧](https://pypi.org/project/langchain-agentmail/) |
| [⟦T129⟧](https://proxmint.com/docs/langchain) | [  ⟦T228⟧](https://pypi.org/project/langchain-proxmint/) |
| [⟦T130⟧](https://github.com/enconvert/langchain-enconvert) | [  ⟦T229⟧](https://pypi.org/project/langchain-enconvert/) |
| [⟦T131⟧](https://quanticdata.io/docs/) | [  ⟦T230⟧](https://pypi.org/project/langchain-quanticdata/) |
| [⟦T132⟧](https://github.com/bzsanti/oxidize-pdf-integrations/tree/main/langchain) | [  ⟦T231⟧](https://pypi.org/project/langchain-oxidize-pdf/) |
| [⟦T133⟧](https://github.com/googleapis/langchain-google-el-carro-python/) | [  ⟦T232⟧](https://pypi.org/project/langchain-google-el-carro/) |
| [⟦T134⟧](https://capslane.com/integrations/langchain) | [  ⟦T233⟧](https://pypi.org/project/capslane/) |
| [⟦T135⟧](/oss/python/integrations/document_loaders/powerscale) | [  ⟦T234⟧](https://pypi.org/project/powerscale-rag-connector/) |
| [⟦T136⟧](https://github.com/kanavsingla28/web2md-clients/tree/main/python#readme) | [  ⟦T235⟧](https://pypi.org/project/web2md-client/) |
| [⟦T137⟧](/oss/python/integrations/document_loaders/langsmith) |不适用 |

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/document_loaders/index.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。