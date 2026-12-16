<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Self-hosted shared responsibility model | https://docs.langchain.com/langsmith/self-hosted-shared-responsibility -->

# 自托管共享责任模型

LangChain 和您的组织如何在软件、基础设施、安全性和运营方面划分自托管 LangSmith 部署的责任。

在自托管部署中，您可以在自己的 Kubernetes 集群和云帐户中运行所有 LangSmith。 LangChain 提供软件、文档和支持。 LangChain无法访问您的环境，因此该环境中的每个操作任务都是您的。这与[BYOC](/langsmith/byoc-shared-responsibility)不同，其中LangChain通过委派访问来操作数据平面。

> [!提示]
>
> 对于其他托管选项，请参阅 [Cloud](/langsmith/shared-responsibility-model) 和 [BYOC](/langsmith/byoc-shared-responsibility) 共担责任模型。

## 访问模型* **无常设访问权限**：LangChain 不持有云帐户、集群或数据存储的凭证、IAM 角色或网络路径。例外是[LangSmith Managed ClickHouse](/langsmith/langsmith-managed-clickhouse)。如果您使用它，LangChain 会操作 ClickHouse 集群，包括备份和复制，并且您可以维护与其的专用网络连接。
* **仅限客户发起的共享**：LangChain 仅查看您选择发送的内容：支持票证、诊断包、日志、指标和屏幕共享。如果您在 LangSmith Intelligence 上运行 [Engine](/langsmith/engine-self-hosted)，引擎还会将其所需的跟踪内容和代码发送到 LangChain 托管模型，后者会对其进行处理而不保留。
* **仅出站遥测数据**：您的实例将遥测数据发送到`beacon.langchain.com`。需要计费遥测（许可证验证和使用报告）。操作和使用遥测是可选的并且可以关闭。其中都不含有微量成分。详情请参见[Egress for billing and operational telemetry](/langsmith/self-host-egress)。 [Engine](/langsmith/engine-self-hosted)向LangSmith智能添加单独的出站连接：当引擎在LangSmith智能上运行时，`https://beacon.aws.langchain.com/intelligence`，或当引擎使用您自己的模型提供程序时，`https://beacon.langchain.com/intelligence`用于使用情况报告。参见[LangSmith Intelligence for Engine](/langsmith/self-host-egress#langsmith-intelligence-for-engine)。* **您仍然对您的环境负责**：您拥有集群、数据存储、网络、身份和部署中的所有数据。

## 支持边界

* **终止版本**：早于 N-1 的版本没有补丁。这些版本的问题的修复方法是升级。
* **不支持的依赖项**：不支持[minimum versions](/langsmith/self-host-dependency-versions)以下的数据存储。
* **基础设施故障**：LangChain 有助于诊断，但您可以修复集群、网络或数据存储中的问题。
* **缺失数据**：当您发送诊断包和请求的日志或指标时，LangChain 开始分类。

## 软件和版本|面积 | LangChain 职责 |您的责任 |
| :- | :- | :- |
| **软件** | <ul><li>发布版本、错误修复、安全补丁和经过测试的升级路径</li></ul> | <ul><li>在支持的版本窗口内应用升级</li></ul> |
| **发布节奏** | <ul><li>大约每 6 周发布一个新的稳定主要版本，每周仅提供关键修复和安全修复的稳定补丁</li><li>发布下一个主要版本的预览通道</li></ul> | <ul><li>在生产中稳定运行</li><li>首先在非生产环境中测试预览通道或每个新的主要版本（如果可用）</li><li>如果没有，请在每次重大升级之前查看变更日志并备份所有数据存储</li></ul> |
| **版本支持** | <ul><li>支持当前主要版本 (N) 和上一个版本（N-1，仅限关键修复和安全修复）</li><li>将早于 N-1 的版本视为生命周期结束，没有补丁或向后移植</li></ul> | <ul><li>保留版本 N 或 N-1</li><li>在当前版本生命周期结束之前，在发布后约 6 周内计划每次重大升级</li></ul> || **升级** | <ul><li>在[self-hosted changelog](/langsmith/self-hosted-changelog)</li><li>中发布每个版本的升级说明、重大更改和迁移，保持稳定补丁版本中的重大更改、服务添加或删除以及数据迁移。这些仅在新的主要版本中提供。</li><li>通过票证支持您解决升级问题。不支持回滚，因为数据库迁移只会向前推进，因此LangChain支持可以帮助您向前修复。</li><li>对于[premium support](https://www.langchain.com/support-plans)客户，在重大升级之前查看升级计划，并提前协调维护窗口，以便出现问题时有人随叫随到</li></ul> | <ul><li>固定准确的图表版本</li><li>安排并宣布升级维护时段</li><li>在重大升级之前备份数据存储</li><li>运行升级并验证如果您想要LangChain待命</li></ul>，那就</li><li>在重大升级前开票吧 || **安全补丁** | <ul><li>在LangChain基础设施和运营安全策略第7.2节规定的时间范围内修复LangSmith代码和图像中的漏洞，可在[LangChain Trust Center](https://trust.langchain.com)</li><li>以稳定补丁的形式发布修复发布</li><li>向通过[usage telemetry](/langsmith/self-host-egress#usage-telemetry)</li></ul>收到的组织安全联系人LangChain发送安全通知 | <ul><li>及时应用安全补丁</li><li>拥有部署到代理服务器的代理代码的安全性，包括其依赖项和机密</li><li>保持[organization security contacts](/langsmith/set-up-hierarchy#manage-security-contacts)最新（LangSmith v0.18 或稍后）。关闭使用遥测或离线许可证后，LangChain 会停止接收这些联系人的更新，但会保留已收到的任何更新。要清除它们，请参阅[Usage telemetry](/langsmith/self-host-egress#usage-telemetry)。要在保持使用遥测开启的同时保留它们，请参阅[Disable security contact reporting](/langsmith/self-host-egress#disable-security-contact-reporting)。</li></ul> |
| **图像和供应链** | <ul><li>发布图像、图像签名和SBOM证明</li><li>发布[FIPS image variants](/langsmith/self-host-fips)</li></ul> | <ul><li>[Mirror images](/langsmith/self-host-mirroring-images) 如果需要，放入私有注册表，包括每次升级前的新镜像</li><li>根据您自己的策略验证签名和扫描镜像</li></ul> || **许可** | <ul><li>颁发许可证密钥（在线`lcl_`密钥或离线签名许可证）及其权利</li><li>在许可证密钥过期之前续订</li></ul> | <ul><li>将密钥存储在秘密存储中</li><li>如果您使用在线许可证，则允许出口到 Beacon</li></ul> |

发布渠道和版本编号请参见[release policy](/langsmith/release-versions)。升级步骤请参见[Upgrade an installation](/langsmith/self-host-upgrades)。

## 平台和基础设施

|面积 | LangChain 职责 |您的责任 |
| :- | :- | :- |
| **尺寸和容量** | <ul><li>发布参考架构和 [scale profiles](/langsmith/self-host-scale) 以及副本计数和数据存储大小</li><li>在入职时完成规模评估</li></ul> | <ul><li>根据您的预期规模配置基础设施</li><li>自己的云配额和成本</li></ul> |
| **基础设施** | <ul><li>发布支持的配置和[minimum versions](/langsmith/self-host-dependency-versions)</li></ul> | <ul><li>管理 Kubernetes 集群、节点、存储、网络、备份和灾难恢复</li><li>提供可选组件所需的额外基础设施。例如：[Sandboxes](/langsmith/enable-self-hosted-sandboxes) 支持 KVM 的节点和 JuiceFS，以及 [Agent Server](/langsmith/enable-self-hosted-agent-server).</li></ul> 的 KEDA 和入口 || **Kubernetes** | <ul><li>支持[minimum versions](/langsmith/self-host-dependency-versions#compute-and-orchestration)</li><li>在EKS、GKE和AKS上进行测试</li><li>针对AWS发布Helm图表和参考[Terraform modules](/langsmith/self-host-terraform)， GCP 和 Azure</li></ul> | <ul><li>配置、升级和修补集群、节点映像和附加组件</li><li>保持集群策略（例如准入控制、配额和安全上下文）与LangSmith</li></ul> |
| **数据存储** | <ul><li>记录外部数据存储设置</li><li>维持对PostgreSQL、Redis或Valkey以及ClickHouse的[minimum versions](/langsmith/self-host-dependency-versions)的支持（LangSmith之前） v0.19)</li></ul> | <ul><li>配置并运行 PostgreSQL、Redis 或 Valkey、blob 存储以及跟踪存储：LangSmith v0.19 之前的 ClickHouse，或 [SmithDB](/langsmith/self-host-smithdb) 及其 [PostgreSQL metastore, object storage, and cache storage](/langsmith/self-host-smithdb-infrastructure)</li><li> 拥有每个组件的完整生命周期数据存储：维护、升级、修补和扩展。这包括高可用性、备份、灾难恢复、磁盘增长和连接限制。</li></ul> || **网络** | <ul><li>文档[ingress](/langsmith/self-host-ingress)、[custom TLS certificates](/langsmith/self-host-custom-tls-certificates)，以及所需出口</li></ul> | <ul><li>拥有负载均衡器或入口、DNS、TLS 证书、Web 应用程序防火墙 (WAF)、专用连接、网络策略以及出口代理或防火墙规则</li></ul> |
| **缩放** | <ul><li>在 Helm 图表中设置默认资源和自动缩放范围</li><li>为每个负载配置文件提供缩放指导</li></ul> | <ul><li>调整副本和自动扩展</li><li>随着负载的增长扩展数据存储和节点</li></ul> |
| **配置** | <ul><li>记录 Helm 值和 [environment variables](/langsmith/self-host-environment-variables)</li></ul> | <ul><li>在源代码管理中保留`values.yaml`和每个环境的覆盖</li><li>如果需要，运行您自己的基础设施即代码或GitOps管道</li></ul> |

## 数据和安全|面积 | LangChain 职责 |您的责任 |
| :- | :- | :- |
| **客户数据** | <ul><li>不要访问、存储或处理客户数据，但有两个例外：LangSmith托管 ClickHouse，其中LangChain操作跟踪存储，以及[Engine](/langsmith/engine-self-hosted)在LangSmith智能上，处理引擎发送的跟踪内容而不保留it</li><li>使跟踪输入、输出、提示和其他敏感数据远离遥测</li></ul> | <ul><li>自己的数据分类、访问、法律义务以及将数据导出到LangChain，例如在诊断包中</li></ul> |
| **数据保留** | <ul><li>提供[TTL and data retention](/langsmith/self-host-ttl)控制</li></ul> | <ul><li>启用并设置保留策略</li><li>监控存储增长</li><li>在 Blob 存储上应用生命周期规则</li></ul> |
| **身份和访问** | <ul><li>产品中支持基本身份验证、OIDC SSO、SCIM、RBAC 和 ABAC</li></ul> | <ul><li>选择登录方法：基本身份验证或[SSO](/langsmith/self-host-sso)</li><li>对于 SSO，在身份提供商中注册和管理 OIDC 客户端，并配置 SCIM</li><li>管理组织管理员、用户注销、API 密钥、和[SSO recovery](/langsmith/self-host-sso-recovery)</li></ul>|| **秘密和加密** | <ul><li>支持[existing Kubernetes secrets](/langsmith/self-host-using-an-existing-secret)、数据存储的 TLS 和 mTLS 以及自定义 CA</li></ul> | <ul><li>生成、存储和轮换所有机密，例如 API 密钥盐、JWT 机密、加密密钥和数据存储凭据</li><li>数据存储和存储桶的自己的静态加密以及您的 KMS 策略</li></ul> |
| **模型提供商访问** | <ul><li>连接到您为 Playground、Insights、Chat 和评估器配置的模型提供程序</li></ul> | <ul><li>提供和管理LLM提供商凭证、模型许可名单和提供商数据协议</li></ul> |
| **基础设施安全** | <ul><li>无。 LangChain 无法访问您的基础设施。</li></ul> | <ul><li>对集群和节点进行加固</li><li>自有网络隔离、运行时安全、基础设施漏洞扫描、云和Kubernetes审计日志</li></ul> |
| **审核日志** | <ul><li>在LangSmith</li></ul>中记录应用级[audit events](/langsmith/audit-logs) | <ul><li>如果需要，保留审核事件、云日志和 Kubernetes 审核日志并将其转发到您的 SIEM</li><li>自己的警报和升级</li></ul> || **遥测出口** | <ul><li>记录发送到 Beacon 的每个有效负载</li></ul> | <ul><li>白名单`beacon.langchain.com`，或使用离线许可证</li><li>使用引擎，还将`engine.intelligenceBaseUrl`</li><li>中设置的LangSmith智能端点列入白名单</li><li>关闭可选遥测如果您的保单需要</li></ul> |
| **安全事件** | <ul><li>向LangChain收到的安全联系人报告LangSmith中已确认的漏洞，并发布修复</li></ul> | <ul><li>运行您自己的安全监控和事件响应</li><li>向LangChain</li></ul>报告可疑的产品漏洞 |
| **合规性** | <ul><li>提供产品安全文档、SBOM、FIPS镜像</li></ul> | <ul><li>针对您的环境进行自己的合规性和审核</li></ul> |

## 运营和支持|面积 | LangChain 职责 |您的责任 |
| :- | :- | :- |
| **可观察性** | <ul><li>提供指标、仪表板、警报定义和诊断捆绑工具</li><li>发布[telemetry metrics reference](/langsmith/self-host-telemetry-metrics)、[Datadog and Grafana dashboards](/langsmith/self-host-observability-dashboards)和[Mission Control](/langsmith/self-hosted-mission-control)</li></ul> | <ul><li>运行监控堆栈并保持警报</li><li>在需要时通过操作遥测或诊断包与LangChain共享指标和日志</li></ul> |
| **运营** | <ul><li>发布常见操作问题的操作手册和知识库</li><li>培训操作员入职</li></ul> | <ul><li>指定一名经过培训的操作员作为来自集群、网络和数据存储的警报的一线响应</li></ul> |
| **事件** | <ul><li>发送所需数据后进行分类</li><li>提供产品缺陷修复</li><li>针对关键客户问题发布临时补丁</li></ul> | <ul><li>检测并解决集群、网络和数据存储中的事件</li><li>在需要时打开票证，其中包含诊断包、受影响的时间窗口和部署的图表版本</li></ul> || **备份和灾难恢复** | <ul><li>发布带有 RPO 和 RTO 配置文件的 [disaster recovery guide](/langsmith/self-host-disaster-recovery)</li></ul> | <ul><li>设置 RPO 和 RTO</li><li>将 PostgreSQL、ClickHouse 和 Blob 存储一起备份到协调的时间点</li><li>使用 SmithDB，备份其 PostgreSQL 元存储和对象存储，其中包含所有 SmithDB数据</li><li>备份 Helm 值、机密、TLS 材料和许可证密钥</li><li>使用沙箱，还备份 JuiceFS 元数据 Redis，它保存持久数据</li><li>运行灾难恢复钻头</li></ul> |
| **维护窗口** | <ul><li>不要安排环境变化</li></ul> | <ul><li>选择何时升级</li><li>向您的用户宣布维护时段和更改冻结</li></ul> |
| **离职** | <ul><li>结束许可和支持</li>​​</ul> | <ul><li>卸载LangSmith，并根据您自己的策略删除或保留数据</li></ul> |

## 另请参阅

* [Self-hosted LangSmith](/langsmith/self-hosted)
* [Release policy](/langsmith/release-versions)
* [Disaster recovery for self-hosted LangSmith](/langsmith/self-host-disaster-recovery)
* [BYOC shared responsibility model](/langsmith/byoc-shared-responsibility)
* [Cloud shared responsibility model](/langsmith/shared-responsibility-model)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时答案。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-hosted-shared-responsibility.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。