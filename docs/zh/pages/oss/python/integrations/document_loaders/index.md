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
| [ProxyHatLoader](https://github.com/ProxyHatCom/langchain-proxyhat#readme) |通过 ProxyHat 住宅代理加载网页作为文档 |应用程序接口 || [AgentQL](https://docs.agentql.com/) |使用 AgentQL 查询或自然语言提示从任何网页进行 Web 交互和结构化数据提取 |应用程序接口 |
| [CRW](https://fastcrw.com) |通过本地二进制文件或 fastcrw.com 云实现与 Firecrawl 兼容的开源网络抓取工具 |套餐 |
| [Plasmate](https://docs.plasmate.app/integration-langchain) |具有标记集 (SOM) 结构化 UI 提取功能的代理原生无头浏览器 |套餐 |
| [Spidra](https://docs.spidra.io) |具有真实浏览器、验证码解决和结构化数据提取的人工智能网络抓取工具 |应用程序接口 |
| [⟦T7⟧](https://github.com/langchain-ai/langchain-community/blob/f425a3ed1933173fb3694b81359d1519c4f82d36/libs/community/langchain_community/document_loaders/scrapfly.py) |已弃用。通过 Scrapfly API 将网页加载为 Markdown 或文本 (`langchain-community`) |社区 |

> [!注意]
>
> `PyPDFLoader`、`PyMuPDFLoader`、`PDFMinerLoader` 和 `PDFPlumberLoader` 位于未维护的 [⟦T13⟧](https://pypi.org/project/langchain-community/) 包中，但不应再使用。对于新工作，首选上述合作伙伴包之一。请参阅[LangChain Community sunset notice](https://github.com/langchain-ai/langchain-community/issues/674)。

### PDF

PDF 文件的合作伙伴和社区加载程序。首先列出托管合作伙伴指南。随后是来自 [⟦T14⟧](https://pypi.org/project/langchain-community/) 的经典加载器和其他社区包。如需完整下载分类目录，请参阅[All document loaders](#all-document-loaders)。|文档加载器|描述 |包/API |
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
| [ReadAnyDoc](https://readanydoc.com/docs/guides/integrations/) |将 PDF、扫描件和照片加载为带有页码的 Markdown，由您选择的视觉模型读取 |套餐 |### 云提供商

下面的文档加载器允许您从您最喜欢的云提供商加载文档。

|文档加载器|描述 |合作伙伴套餐 | API 参考/来源 |
| - | - | - | - |
| [Azure Blob Storage](/oss/python/integrations/document_loaders/azure_blob_storage) |从 Azure Blob 存储容器或单个 Blob 加载文档 | ✅ | [⟦T24⟧](https://github.com/langchain-ai/langchain-azure/tree/main/libs/azure-storage) |
| [Google Cloud Storage Directory](/oss/python/integrations/document_loaders/google_cloud_storage_directory) |从 GCS 存储桶加载文档 | ✅ | [⟦T25⟧](https://reference.langchain.com/python/langchain-google-community/gcs_directory/GCSDirectoryLoader) |
| [Google Cloud Storage File](/oss/python/integrations/document_loaders/google_cloud_storage_file) |从 GCS 文件对象加载文档 | ✅ | [⟦T26⟧](https://reference.langchain.com/python/langchain-google-community/gcs_file/GCSFileLoader) |
| [Google Drive](/oss/python/integrations/document_loaders/google_drive) |从 Google 云端硬盘加载文档（仅限 Google 文档）| ✅ | [⟦T27⟧](https://reference.langchain.com/python/langchain-google-community/drive/GoogleDriveLoader) |

### 数据库

|文档加载器|描述 |包/API |
| - | - | - |
| [⟦T28⟧](https://github.com/langchain-ai/langchain-community/blob/f425a3ed1933173fb3694b81359d1519c4f82d36/libs/community/langchain_community/document_loaders/duckdb_loader.py) |已弃用。将 DuckDB 查询结果加载为每行一个文档 (`langchain-community`) |社区 |

### 常见文件类型

以下文档加载器允许您从常见数据格式加载数据。

|文档加载器|数据类型 |
| - | - |
| [⟦T30⟧](/oss/python/integrations/document_loaders/unstructured_file) |许多文件类型（请参阅[https://docs.unstructured.io/platform/supported-file-types](https://docs.unstructured.io/platform/supported-file-types)）|
| [⟦T31⟧](https://github.com/jaypakdevkr/HWP-Loader) | HWP/HWPX 文件 |
| [⟦T32⟧](/oss/python/integrations/document_loaders/docling) |各种文件类型（参见[https://docling-project.github.io/docling/](https://docling-project.github.io/docling/)）|
| [⟦T33⟧](https://datainsight.polarisoffice.com/playground) |各种文件类型（参见[https://datainsight.polarisoffice.com/documentation?docType=doc_extract](https://datainsight.polarisoffice.com/documentation?docType=doc_extract)）|
| [⟦T34⟧](https://readanydoc.com/docs/guides/integrations/) | PDF、图像、DOCX、XLSX、PPTX、CSV 和电子邮件文件（请参阅 [https://readanydoc.com/docs/guides/file-types/](https://readanydoc.com/docs/guides/file-types/)）|> [!注意]
>
> 较旧的教程通常从 `langchain_community` 导入 `TextLoader` 和 `JSONLoader`。这些类仍然在未维护的 [⟦T38⟧](https://pypi.org/project/langchain-community/) 包中提供，但不应再使用。对于新工作，首选上述合作伙伴包之一。请参阅[LangChain Community sunset notice](https://github.com/langchain-ai/langchain-community/issues/674)。

## 所有文档加载器

|整合 |下载 |
| :- | :- |
| [⟦T39⟧](/oss/python/integrations/document_loaders/google_bigquery) | [  ⟦T137⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T40⟧](/oss/python/integrations/document_loaders/google_cloud_storage_directory) | [  ⟦T138⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T41⟧](/oss/python/integrations/document_loaders/google_cloud_storage_file) | [  ⟦T139⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T42⟧](/oss/python/integrations/document_loaders/google_drive) | [  ⟦T140⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T43⟧](/oss/python/integrations/document_loaders/google_speech_to_text) | [  ⟦T141⟧](https://pypi.org/project/langchain-google-community/) |
| [⟦T44⟧](/oss/python/integrations/document_loaders/astradb) | [  ⟦T142⟧](https://pypi.org/project/langchain-astradb/) |
| [⟦T45⟧](/oss/python/integrations/document_loaders/oracleai) | [  ⟦T143⟧](https://pypi.org/project/langchain-oracledb/) |
| [⟦T46⟧](/oss/python/integrations/document_loaders/oracleadb_loader) | [  ⟦T144⟧](https://pypi.org/project/langchain-oracledb/) |
| [⟦T47⟧](/oss/python/integrations/document_loaders/unstructured_file) | [  ⟦T145⟧](https://pypi.org/project/langchain-unstructured/) |
| [⟦T48⟧](/oss/python/integrations/document_loaders/google_alloydb) | [  ⟦T146⟧](https://pypi.org/project/langchain-google-alloydb-pg/) |
| [⟦T49⟧](/oss/python/integrations/document_loaders/docling) | [  ⟦T147⟧](https://pypi.org/project/langchain-docling/) |
| [⟦T50⟧](/oss/python/integrations/document_loaders/upstage) | [  ⟦T148⟧](https://pypi.org/project/langchain-upstage/) |
| [⟦T51⟧](https://github.com/pymupdf/langchain-pymupdf4llm) | [  ⟦T149⟧](https://pypi.org/project/langchain-pymupdf4llm/) |
| [⟦T52⟧](https://docs.cloud.google.com/sql/docs/postgres) | [  ⟦T150⟧](https://pypi.org/project/langchain-google-cloud-sql-pg/) |
| [⟦T53⟧](https://docs.apify.com/integrations/langchain) | [  ⟦T151⟧](https://pypi.org/project/langchain-apify/) |
| [⟦T54⟧](https://docs.apify.com/integrations/langchain) | [  ⟦T152⟧](https://pypi.org/project/langchain-apify/) |
| [⟦T55⟧](/oss/python/integrations/document_loaders/google_firestore) | [  ⟦T153⟧](https://pypi.org/project/langchain-google-firestore/) |
| [⟦T56⟧](https://github.com/hyeonsang010716/OpenDocKit/blob/main/docs/integrations.md#langchain) | [  ⟦T154⟧](https://pypi.org/project/opendockit/) |
| [⟦T57⟧](https://docs.firecrawl.dev) | [  ⟦T155⟧](https://pypi.org/project/langchain-firecrawl/) |
| [⟦T58⟧](https://github.com/docling-project/docling.rs/blob/master/crates/docling-py/README.md#langchain) | [  ⟦T156⟧](https://pypi.org/project/langchain-docling-rs/) |
| [⟦T59⟧](/oss/python/integrations/document_loaders/google_spanner) | [  ⟦T157⟧](https://pypi.org/project/langchain-google-spanner/) |
| [⟦T60⟧](/oss/python/integrations/document_loaders/azure_blob_storage) | [  ⟦T158⟧](https://pypi.org/project/langchain-azure-storage/) |
| [⟦T61⟧](https://github.com/opendataloader-project/langchain-opendataloader-pdf) | [  ⟦T159⟧](https://pypi.org/project/langchain-opendataloader-pdf/) |
| [⟦T62⟧](https://dev.writer.com/api-reference/tool-api/pdf-parser#parse-pdf) | [  ⟦T160⟧](https://pypi.org/project/langchain-writer/) |
| [⟦T63⟧](/oss/python/integrations/document_loaders/docugami) | [  ⟦T161⟧](https://pypi.org/project/docugami-langchain/) |
| [⟦T64⟧](https://github.com/flatmark-dev/flatmark-integrations/blob/main/langchain/README.md) | [  ⟦T162⟧](https://pypi.org/project/langchain-flatmark/) |
| [⟦T65⟧](https://www.hyperbrowser.ai/docs/home) | [  ⟦T163⟧](https://pypi.org/project/langchain-hyperbrowser/) |
| [⟦T66⟧](https://www.importly.io/docs/integrations/langchain) | [  ⟦T164⟧](https://pypi.org/project/langchain-importly/) |
| [⟦T67⟧](https://pymupdf.readthedocs.io/en/latest/langchain) | [  ⟦T165⟧](https://pypi.org/project/langchain-pymupdf-layout/) |
| [⟦T68⟧](https://github.com/arsbr/Veritensor) | [  ⟦T166⟧](https://pypi.org/project/veritensor/) |
| [⟦T69⟧](https://github.com/singlestore-labs/langchain-singlestore/) | [  ⟦T167⟧](https://pypi.org/project/langchain-singlestore/) |
| [⟦T70⟧](https://docs.spidra.io) | [  ⟦T168⟧](https://pypi.org/project/langchain-spidra/) |
| [⟦T71⟧](https://github.com/aqib0770/langchain-yt-dlp) | [  ⟦T169⟧](https://pypi.org/project/langchain-yt-dlp/) |
| [⟦T72⟧](https://github.com/agentreader-xyz/agentreader-python/tree/main/langchain-agentreader) | [  ⟦T170⟧](https://pypi.org/project/langchain-agentreader/) |
| [⟦T73⟧](https://cellprose.com/guide/) | [  ⟦T171⟧](https://pypi.org/project/langchain-cellprose/) |
| [⟦T74⟧](https://fastcrw.com) | [  ⟦T172⟧](https://pypi.org/project/langchain-crw/) |
| [⟦T75⟧](https://github.com/diffbot/langchain-diffbot#crawl-a-site) | [  ⟦T173⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T76⟧](https://github.com/diffbot/langchain-diffbot#extract-a-url) | [  ⟦T174⟧](https://pypi.org/project/langchain-diffbot/) |
| [⟦T77⟧](https://developer.box.com/) | [  ⟦T175⟧](https://pypi.org/project/langchain-box/) |
| [⟦T78⟧](https://docs.otari.ai/guides/integrations/langchain#images-and-audio) | [  ⟦T176⟧](https://pypi.org/project/langchain-otari/) |
| [⟦T79⟧](https://docs.otari.ai/guides/integrations/langchain#retrieve-snippets-and-load-pages) | [  ⟦T177⟧](https://pypi.org/project/langchain-otari/) |
| [⟦T80⟧](https://readanydoc.com/docs/guides/integrations/) | [  ⟦T178⟧](https://pypi.org/project/langchain-readanydoc/) |
| [⟦T81⟧](https://github.com/Omniwot/section-anything/tree/main/packages/langchain-section-anything) | [  ⟦T179⟧](https://pypi.org/project/langchain-section-anything/) |
| [⟦T82⟧](https://docs.xns.tech) | [  ⟦T180⟧](https://pypi.org/project/langchain-xns/) |
| [⟦T83⟧](https://docs.xns.tech) | [  ⟦T181⟧](https://pypi.org/project/langchain-xns/) || [⟦T84⟧](/oss/python/integrations/document_loaders/google_bigtable) | [  ⟦T182⟧](https://pypi.org/project/langchain-google-bigtable/) |
| [⟦T85⟧](https://transcriptfetch.com/docs/langchain) | [  ⟦T183⟧](https://pypi.org/project/langchain-transcriptfetch/) |
| [⟦T86⟧](https://github.com/nace-ai/langchain-nace#documents-ndi) | [  ⟦T184⟧](https://pypi.org/project/langchain-nace/) |
| [⟦T87⟧](https://github.com/10Pines/langchain-outline) | [  ⟦T185⟧](https://pypi.org/project/langchain-outline/) |
| [⟦T88⟧](/oss/python/integrations/document_loaders/google_cloud_sql_mysql) | [  ⟦T186⟧](https://pypi.org/project/langchain-google-cloud-sql-mysql/) |
| [⟦T89⟧](https://mineru.net) | [  ⟦T187⟧](https://pypi.org/project/langchain-mineru/) |
| [⟦T90⟧](https://datainsight.polarisoffice.com/playground) | [  ⟦T188⟧](https://pypi.org/project/langchain-polaris-ai-datainsight/) |
| [⟦T91⟧](https://opedd.com/for-ai-agents) | [  ⟦T189⟧](https://pypi.org/project/langchain-opedd/) |
| [⟦T92⟧](https://replylayer.ai/docs/guides/langchain) | [  ⟦T190⟧](https://pypi.org/project/langchain-replylayer/) |
| [⟦T93⟧](https://docs.hydrafetch.com) | [  ⟦T191⟧](https://pypi.org/project/langchain-hydrafetch/)​​ |
| [⟦T94⟧](https://github.com/fastocr-org/langchain-fastocr#readme) | [  ⟦T192⟧](https://pypi.org/project/langchain-fastocr/) |
| [⟦T95⟧](https://anakin.io/docs/documentation) | [  ⟦T193⟧](https://pypi.org/project/langchain-anakin/) |
| [⟦T96⟧](https://github.com/dong7812/dompruner-py) | [  ⟦T194⟧](https://pypi.org/project/dompruner/) |
| [⟦T97⟧](https://github.com/jaypakdevkr/HWP-Loader) | [  ⟦T195⟧](https://pypi.org/project/langchain-hwp-hwpx-loader/) |
| [⟦T98⟧](https://www.easytranscriber.com/docs/langchain) | [  ⟦T196⟧](https://pypi.org/project/langchain-easytranscriber/) |
| [⟦T99⟧](/oss/python/integrations/document_loaders/google_classroom) | [  ⟦T197⟧](https://pypi.org/project/langchain-google-classroom/) |
| [⟦T100⟧](https://www.paddleocr.com) | [  ⟦T198⟧](https://pypi.org/project/langchain-paddleocr/) |
| [⟦T101⟧](https://github.com/undacmic/langchain-pdf-inspector) | [  ⟦T199⟧](https://pypi.org/project/langchain-pdf-inspector/) |
| [⟦T102⟧](https://github.com/kineticadb/langchain-kinetica) | [  ⟦T200⟧](https://pypi.org/project/langchain-kinetica/) |
| [⟦T103⟧](/oss/python/integrations/document_loaders/google_datastore) | [  ⟦T201⟧](https://pypi.org/project/langchain-google-datastore/) |
| [⟦T104⟧](/oss/python/integrations/document_loaders/google_cloud_sql_mssql) | [  ⟦T202⟧](https://pypi.org/project/langchain-google-cloud-sql-mssql/) |
| [⟦T105⟧](https://github.com/tubeagentkit/langchain-getyoutubetranscript#document-loader) | [  ⟦T203⟧](https://pypi.org/project/langchain-getyoutubetranscript/) |
| [⟦T106⟧](/oss/python/integrations/document_loaders/google_memorystore_redis) | [  ⟦T204⟧](https://pypi.org/project/langchain-google-memorystore-redis/) |
| [⟦T107⟧](https://lyrenth.com/docs/integrations) | [  ⟦T205⟧](https://pypi.org/project/langchain-lyrenth/) |
| [⟦T108⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Loader.md#alfrescoloader) | [  ⟦T206⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T109⟧](https://github.com/OpenDMA/langchain-opendma/blob/main/docs/Loader.md) | [  ⟦T207⟧](https://pypi.org/project/langchain-opendma/) |
| [⟦T110⟧](https://webcrawlerapi.com/docs/sdk/langchain) | [  ⟦T208⟧](https://pypi.org/project/webcrawlerapi-langchain/) |
| [⟦T111⟧](https://docs.agentql.com/home) | [  ⟦T209⟧](https://pypi.org/project/langchain-agentql/) |
| [⟦T112⟧](https://superpdf.ai/docs/python/langchain-llamaindex#langchain) | [  ⟦T210⟧](https://pypi.org/project/langchain-superpdf/) |
| [⟦T113⟧](https://github.com/pdfluent/pdfluent-sdk/tree/main/integrations/langchain-pdfluent#readme) | [  ⟦T211⟧](https://pypi.org/project/langchain-pdfluent/) |
| [⟦T114⟧](https://github.com/lfpalomaresg/tablewise-integrations/tree/main/langchain-tablewise) | [  ⟦T212⟧](https://pypi.org/project/langchain-tablewise/) |
| [⟦T115⟧](https://cvfile.org) | [  ⟦T213⟧](https://pypi.org/project/langchain-cvfile/) |
| [⟦T116⟧](https://mesharc.dev/docs/langchain) | [  ⟦T214⟧](https://pypi.org/project/langchain-mesharc/) |
| [⟦T117⟧](https://docs.airbyte.com/integrations/) | [  ⟦T215⟧](https://pypi.org/project/langchain-airbyte/) |
| [⟦T118⟧](https://pypi.org/project/langchain-anytomarkdown/) | [  ⟦T216⟧](https://pypi.org/project/langchain-anytomarkdown/) |
| [⟦T119⟧](https://soniox.com/docs/stt/concepts/supported-languages) | [  ⟦T217⟧](https://pypi.org/project/langchain-soniox/) |
| [⟦T120⟧](https://undatas.io) | [  ⟦T218⟧](https://pypi.org/project/langchain-undatasio/) |
| [⟦T121⟧](https://docs.plasmate.app/integration-langchain) | [  ⟦T219⟧](https://pypi.org/project/langchain-plasmate/) |
| [⟦T122⟧](https://github.com/agentmail-to/langchain-agentmail) | [  ⟦T220⟧](https://pypi.org/project/langchain-agentmail/) |
| [⟦T123⟧](https://comment-scraper.com/langchain) | [  ⟦T221⟧](https://pypi.org/project/langchain-comment-scraper/) |
| [⟦T124⟧](https://github.com/casperkwok/pdfmuse) | [  ⟦T222⟧](https://pypi.org/project/langchain-pdfmuse/) |
| [⟦T125⟧](https://quanticdata.io/docs/) | [  ⟦T223⟧](https://pypi.org/project/langchain-quanticdata/) |
| [⟦T126⟧](https://github.com/enconvert/langchain-enconvert) | [  ⟦T224⟧](https://pypi.org/project/langchain-enconvert/) |
| [⟦T127⟧](https://proxmint.com/docs/langchain) | [  ⟦T225⟧](https://pypi.org/project/langchain-proxmint/) |
| [⟦T128⟧](https://github.com/bzsanti/oxidize-pdf-integrations/tree/main/langchain) | [  ⟦T226⟧](https://pypi.org/project/langchain-oxidize-pdf/) |
| [⟦T129⟧](https://github.com/ProxyHatCom/langchain-proxyhat#readme) | [  ⟦T227⟧](https://pypi.org/project/langchain-proxyhat/) |
| [⟦T130⟧](https://github.com/googleapis/langchain-google-el-carro-python/) | [  ⟦T228⟧](https://pypi.org/project/langchain-google-el-carro/) |
| [⟦T131⟧](https://capslane.com/integrations/langchain) | [  ⟦T229⟧](https://pypi.org/project/capslane/) |
| [⟦T132⟧](https://github.com/KrushnaVardhanReddy/PaperPilot/tree/main/integrations/langchain-paperpilot#readme) | [  ⟦T230⟧](https://pypi.org/project/langchain-paperpilot/) |
| [⟦T133⟧](https://github.com/guptaprakhariitr/citrel-reader-python#langchain) | [  ⟦T231⟧](https://pypi.org/project/citrel-reader/) |
| [⟦T134⟧](/oss/python/integrations/document_loaders/powerscale) | [  ⟦T232⟧](https://pypi.org/project/powerscale-rag-connector/) |
| [⟦T135⟧](https://github.com/kanavsingla28/web2md-clients/tree/main/python#readme) | [  ⟦T233⟧](https://pypi.org/project/web2md-client/) |
| [⟦T136⟧](/oss/python/integrations/document_loaders/langsmith) |不适用 |

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/integrations/document_loaders/index.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。