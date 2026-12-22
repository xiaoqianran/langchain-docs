<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Sandbox auth proxy | https://docs.langchain.com/langsmith/sandbox-auth-proxy -->

# 沙盒身份验证代理

将凭据或公共归因标头注入出站请求并控制沙箱可以到达的目的地。

身份验证代理允许沙箱代码调用外部 API（OpenAI、Anthropic、GitHub 等），而无需硬编码凭据。在沙箱上配置时，在沙箱外部运行的出口代理会使用您的工作区机密或您在代理配置中提供的只写凭据自动将身份验证标头注入到匹配的出站请求中。

> [!警告]
>
> 在创建引用它们的沙箱之前，您必须在 LangSmith [workspace](/langsmith/administration-overview#workspaces) 设置中配置您的机密（例如 `OPENAI_API_KEY`）。

> [!注意]
>
> 本页上的 LangSmith 沙箱示例需要 `langsmith>=0.18.0` (Python) 或 `langsmith>=0.16.0` (TypeScript)。要升级现有安装，请运行 `pip install -U langsmith` 或 `npm install langsmith@latest`。如果您的代码使用`SandboxClient`，请参阅[Migrate from ⟦T36⟧](/langsmith/sandbox-sdk#migrate-from-sandboxclient)。

## 委托LangSmith访问

访问委托允许沙箱代码调用 LangSmith API，而无需沙箱内的 API 密钥。身份验证代理将请求的凭据注入到您的 LangSmith API 主机。

使用 `POST /v2/sandboxes/boxes` 创建沙箱时，在顶级请求正文中设置 `access_delegation`：* **`INHERIT`**：设置`{"mode": "INHERIT"}`继承调用者当前的可委派权限。不包括`permissions`。
* **`EXPLICIT`**：设置`{"mode": "EXPLICIT", "permissions": ["sandboxes:read"]}`以限制对您拥有的特定权限的访问。该列表必须非空。

这两种模式仍然受到调用者对每个请求的当前权限的限制。工作空间和组织管理权限无法委派。工作区服务密钥还可以委派访问权限；缩小其角色范围会缩小沙箱的访问范围，而删除密钥则会撤销它。

在沙箱内，调用 HTTPS LangSmith API 端点，而无需提供您自己的凭据。在委派授权下运行的沙箱无法授予对另一个沙箱的访问权限。

## 出口和网络访问控制

注入凭证的相同`proxy_config`还控制沙箱可以到达的目的地。沙箱主机上的每个连接都强制执行访问控制，因此对 `access_control` 的更改会立即生效。

### 出口如何工作* **访问控制适用于每个出站 TCP 连接**，无论是否为 HTTP。
* **到与规则或回调匹配的主机的 HTTPS 由代理解密**，以便它可以注入标头；沙箱信任代理的 CA。活动的 [attribution rule or callback](#add-public-attribution-headers) 还会触发对每个代理处理的 HTTPS 目标的拦截。如果没有归属，到不匹配主机的 HTTPS 会原封不动地通过。直接非 HTTP 连接（包括 PostgreSQL、SSH 和 Redis）在其正常端口上保持不变。端口 80 和 443 保留用于 HTTP 和 TLS；任一端口上的非 HTTP 协议都不起作用。
* **默认情况下使用主机名进行直接连接。** 到公共文字 IP 的原始 TCP 需要 `allow_list` 中显式匹配的 IP 或 CIDR 条目，并且在拒绝列表模式下不可用。由于代理在 TLS 握手中需要主机名，因此放弃了到文字 IP 的 HTTPS。端口 80 上的明文 HTTP 可以使用文字 IP。
* **只有 TCP 离开沙箱。** UDP（包括 QUIC）和 ICMP 被丢弃。

### 默认出口姿势如果没有 `access_control`，**每个主机名都可以在每个 TCP 端口上访问**，除非您的组织位于 [restricted egress](#organization-level-restricted-egress)。唯一的例外是解析为私有、环回或云元数据地址的主机，代理拒绝拨打这些地址。对于使用 `access_delegation` 创建的沙箱，您的 LangSmith API 主机不受私有地址检查，因此主机名解析为私有地址的自托管安装（例如内部负载均衡器）仍然可以服务委托请求。没有其他私有目的地被打开，并且环回和云元数据地址保持被阻止。在自托管安装中，与私有目标匹配的 `allow_list` 条目也会打开它；参见[Reach private services directly](/langsmith/self-host-sandbox-egress-proxy#reach-private-services-directly)。添加 `access_control` 来限制这一点。* **允许到任何主机名的 HTTP 和 HTTPS（端口 80 和 443）。** 出站 HTTP(S) 通过代理透明路由，您的 `rules` 和 `callbacks` 注入凭据。
* **允许使用原始 TCP 到主机名。** 与非 HTTP 端口的连接，例如数据库（5432 上的`psql` 或 `dbt`）、SSH (22) 和 Redis (6379)，无需协议拦截即可通过。
* **到文字公共 IP 地址的原始 TCP 需要 `allow_list` 中的显式 IP 或 CIDR 条目。** 私有、保留、环回、链路本地和云元数据目的地仍然受到 SSRF 保护；请参阅上面的自托管和委托例外情况。

要允许任何主机使用 HTTP 和 HTTPS，同时阻止所有其他端口，请使用端口限定的允许列表。 `*` 匹配每个主机名：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "access_control": {
    "allow_list": ["*:80", "*:443"]
  }
}
```

添加 `host:PORT` 条目以打开特定的原始 TCP 目标，例如 `db.example.com:5432`。

在自托管安装中，此列表还允许沙箱到达端口 80 和 443 上的专用目标。当沙箱不得到达您的内部网络时，请列出特定的公共主机。

### 允许和拒绝列表

将 `access_control` 对象添加到 `proxy_config`，并使用**或** `allow_list` **或** `deny_list`（不能同时设置，如果两者都设置，则请求将被拒绝）：|模式|行为 |
| - | - |
| `allow_list` | **默认拒绝。** 在任何协议上都只能访问列出的目的地。列出沙箱所需的每个主机，包括您的 `rules` 和 `callbacks` 目标的 HTTP(S) 主机。 |
| `deny_list` | **默认允许主机名。** 基于主机名的 HTTP、HTTPS 和原始 TCP 保持可访问，除非匹配条目阻止它们。即使目标 IP 与拒绝列表条目不匹配，也无法在拒绝列表模式下使用直接 IP 连接。 |

> [!注意]
>
> 要启用原始 TCP 到文字公共 IP 地址，请使用允许列表模式并允许每个端口或特定端口上的 IP，例如 `8.8.8.8` 或 `8.8.8.8:53`。包含 CIDR 还允许该范围内的每个端口。主机名、glob 和正则表达式条目不会授权连接到文字 IP 地址的应用程序。

评估 HTTP、HTTPS 和与主机名的原始 TCP 连接的访问​​控制条目。使用端口后缀将条目限制为一个端口。直接 IP 连接需要允许列表模式和显式 IP 或 CIDR 条目。> [!警告]
>
> A `deny_list` 仅阻止您列出的主机名。 `{"deny_list": ["example.com"]}` 在每个端口上阻止 `example.com` 并让每个其他主机名在每个端口上均可访问，包括 DNS、SSH 和数据库端口。要在各处关闭原始 TCP，请使用 `allow_list`，例如 `["*:80", "*:443"]`。

### 模式语法

每个`allow_list`/`deny_list`条目使用以下形式：

|图案|意义|
| - | - |
| `host` |每个端口上的裸主机。 |
| `host:PORT` |正好在 `PORT` 上主持。 `:22` 仅授予 22，而不是 80 或 443。如果需要其他端口，请单独列出主机。 |
| `*.example.com` | Glob（RFC 1034 样式）。 **不**包括顶点 (`example.com`)。可以携带一个端口。 |
| `~regex` |正则表达式与主机名、每个端口相匹配。不解析端口后缀。 |
| `1.2.3.4` / `1.2.3.4:443` / `[::1]` / `[::1]:22` |文字 IP，可选地通过端口限定。 |
| `10.0.0.0/8` | CIDR。无法携带端口。私有和保留的目的地仍然受到 SSRF 保护的阻止。 |匹配的目的地与沙箱所寻址的完全相同。主机名条目与对该主机名发出的请求相匹配； IP 或 CIDR 条目与对文字 IP 地址发出的请求相匹配。两者都没有被解析：即使它解析到该范围，`deny_list: ["203.0.113.0/24"]`也不会阻止`foo.example.com`，并且`allow_list: ["203.0.113.7"]`也不允许它。在允许列表模式下，IP 或 CIDR 条目还允许原始 TCP 到匹配的公共文字 IP。直接 IP 连接在拒绝列表模式下不可用，并且到文本 IP 的 HTTPS 会被丢弃，因为代理在 TLS 握手中需要主机名。当主动访问控制允许时，端口 80 上的明文 HTTP 可以使用文字 IP。

创建或更新沙箱时，无法解析的条目（`example.com:abc`、`example.com:99999` 或带有端口的 CIDR）将被拒绝。

### 组织级限制出站

受限制的出站限制了与LangSmith管理的主机和端口白名单的沙箱连接。默认情况下，它适用于非企业组织以及有要求的组织。获得批准豁免的组织可以使用不受限制的出口。允许列表支持常见的开发任务，包括安装包、访问源存储库和调用模型 API。它包括 PyPI、npm、GitHub、OpenAI、Anthropic 和 LangSmith，主要通过端口 443 上的 HTTPS。选定的包存储库还允许端口 80 上的 HTTP。

当您的组织启用限制出站时，LangSmith 会阻止此允许列表之外的目的地。组织策略替换调用者提供的 `access_control` 设置并禁用 `no_proxy` 绕过。将目标添加到沙箱的 `allow_list` 或为其配置凭据不会授予超出组织策略的访问权限。

组织策略更改不会自动更新现有沙箱。启动或唤醒现有沙箱会重用其存储的网络配置。

### 请求无限制访问

如果您的沙箱需要托管允许列表之外的目的地，请[file a support ticket](https://support.langchain.com) 为您的组织请求不受限制的出站。包括以下详细信息：* **组织**：您的组织或工作区 ID 和部署区域。
* **网络要求**：目标主机名、端口和用例描述。
* **受影响的沙箱**：对于现有沙箱，其 ID 和连接错误。

批准的豁免消除了组织管理的许可名单要求。您的沙箱自身的访问控制和平台针对私有或保留 IP 地址的访问保护仍然适用。现有的沙箱配置不会因豁免而自动更改。

### 连接到数据库（原始 TCP）

如果您的组织限制出站，请在连接到托管允许列表之外的数据库之前[request unrestricted access](#request-unrestricted-access)。

要让沙箱代码通过 `psql`、`dbt` 或任何驱动程序到达外部 PostgreSQL 数据库，请将主机的端口列入白名单。由于 `allow_list` 是默认拒绝的，因此还要列出沙箱所需的任何 HTTP(S) 主机。将它们固定到 `:443` 除非您还需要其他端口：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X POST "$LANGSMITH_ENDPOINT/v2/sandboxes/boxes" \
  -H "x-api-key: $LANGSMITH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "db-sandbox",
    "proxy_config": {
      "access_control": {
        "allow_list": [
          "db.example.com:5432",
          "api.openai.com:443"
        ]
      }
    }
  }'
```

与`db.example.com:5432`的连接在 TCP 层传递，不会被拦截，因此 PostgreSQL 有线协议以及 TLS、主机密钥检查以及其上的任何其他端到端协议都保持不变。> [!注意]
>
> 创建沙箱会启动它，并在报告 `ready` 后返回，因此无需添加等待步骤。如果您稍后需要重新检查，`GET /api/v2/sandboxes/boxes/{name}/status` 会报告当前状态。

### 通过SDK配置

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith.sandbox import Sandboxes

sandboxes = Sandboxes()

sandboxes.create_sandbox(
    name="db-sandbox",
    proxy_config={
        "access_control": {
            "allow_list": ["db.example.com:5432", "api.openai.com:443"]
        }
    },
)
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Client } from "langsmith";

const { sandboxes } = new Client();

await sandboxes.createSandbox({
  name: "db-sandbox",
  proxyConfig: {
    access_control: {
      allow_list: ["db.example.com:5432", "api.openai.com:443"],
    },
  },
});
```

## 配置授权代理规则

创建沙箱时添加`proxy_config`，或通过修补其`proxy_config`来更新现有沙箱。 `proxy_config` 具有：

|领域 |描述 |
| - | - |
| `rules` |标头注入、提供者身份验证、中继和归因规则。启用的标头规则按列表顺序匹配首场比赛获胜； `aws` 和 `gcp` 规则与其提供商的主机相匹配，无论位置如何。归因添加独立于普通规则匹配的公共标头 |
| `callbacks` |动态凭证或选定的归因标头；请参阅 [Callback credential example](#callback-credential-example) 和 [callback attribution](#refresh-attribution-through-a-callback) |
| `access_control` | `allow_list`或`deny_list`；参见 [Allow and deny lists](#allow-and-deny-lists) |
| `no_proxy` |绕过代理处理的目标。归因处于活动状态时必须为空。组织级限制出口禁用这些旁路 |
| `description` |可选，最多 1024 个字符。此配置让沙箱能够达到什么目的，以交给代理|

每条规则指定：|领域 |描述 |
| - | - |
| `name` |必需的。规则的标识符 |
| `type` |省略标头注入； `aws` 或 `gcp` 用于提供商身份验证； `relay` 通过[relay](/langsmith/relays) 发送匹配的连接； `attribution` 用于公共元数据 |
| `match_hosts` |标头规则必需的；归因规则不支持。对于 `aws` 和 `gcp` 规则是可选的，它会缩小默认主机集的范围。对于 `aws` 规则，参赛作品必须在 `amazonaws.com` 范围内；对于 `gcp` 规则，参赛作品必须在 `googleapis.com` 范围内。有关验证 GCS 安装的 GCP 工作负载身份规则，请参阅 [Use a regional endpoint](/langsmith/sandbox-mounts#use-a-regional-endpoint)。裸主机名，或可注册域前面的前导 `*.` 通配符（`*.github.com`，而不是 `*.com` 或 `*`）。没有方案、路径或端口。通配符与顶级域不匹配 |
| `match_paths` |要匹配的路径（空=所有路径）。仅标头规则。模式与不带查询字符串的请求路径进行匹配；参见[Match rules by path or header](#match-rules-by-path-or-header)|
| `match_headers` |必须全部存在的请求标头，每个标头都写为 `"name: value"`，并带有小写名称和精确值。仅标头规则；参见[Match rules by path or header](#match-rules-by-path-or-header)|
| `headers` |要注入的标头，每个标头都有 `name`、`type` 和 `value`。仅标题和归属规则；归属需要 `plaintext` || `aws` / `gcp` |提供者凭证；请参阅 [Authenticate AWS requests](#authenticate-aws-requests) 和 [Authenticate GCP requests](#authenticate-gcp-requests) |
| `env_vars` |启用规则时在沙箱中设置的环境变量。不受归因规则支持 |
| `enabled` |默认为 `true` |
| `description` |可选，最多 1024 个字符。这个规则让沙箱达到什么目的 |

### 标头类型

每个标头都有一个必需的 `type` 来控制其值的存储和显示方式：

|类型 |描述 |
| - | - |
| `workspace_secret` |使用 `{KEY}` 语法引用工作区机密。应用代理配置后即可解决。 |
| `plaintext` |值按原样存储和返回。用于非敏感标头。 |
| `opaque` |只写。值在静态时被加密，并且永远不会通过 API 返回。 |

### 限制工作区机密的发送位置

在 LangSmith Cloud 上，引用 [workspace secret](/langsmith/workspace-secrets) 的已启用标头规则仅将其注入 HTTPS 请求中。普通 HTTP 请求不会收到密钥。每个 `match_hosts` 条目必须被秘密允许的主机覆盖。此检查不会取代沙箱的网络访问控制。已知的提供商机密（例如 `OPENAI_API_KEY`）具有内置允许的主机。对于自定义机密，请要求工作区管理员[edit the secret](/langsmith/workspace-secrets#edit-or-delete-a-secret)并将目标添加到**允许的主机**。现有规则可能已经记录了其主机。优先选择精确的主机名而不是通配符。

LangSmith 在应用其配置时（包括沙箱启动时）检查启用的规则。如果启用的规则没有允许的主机作为其机密或指定了允许列表之外的主机，则它可以返回`422`。错误消息包含规则和秘密名称，例如`rule "<rule-name>": workspace secret '<secret-name>' has no allowed hosts`，但不包含秘密值。更正 `match_hosts` 或要求工作区管理员更新密钥允许的主机，然后重试。

### 按路径或标头匹配规则

`match_hosts` 单独通过一条规则将每个请求发送到主机。添加 `match_paths` 或 `match_headers` 为同一主机提供不同的请求不同的凭据。代理按列表顺序检查启用的标头规则，并应用主机、路径和标头全部匹配的第一条规则，因此将更具体的规则放在前面。

`match_paths` 模式与请求路径进行比较，而不是与查询字符串进行比较：|图案|比赛|
| - | - |
| `/v1/runs` |正是`/v1/runs`|
| `/v1/*` 或 `/v1/**` |以 `/v1` 开头的任何路径。匹配的是`/*`之前的文本，因此`/v1/*`也匹配`/v10` |
| `*/runs` |以斜线后的文本 `runs` 结尾的任何路径。它还匹配 `/v1/xruns` |
| `*` 或 `**` |每条路|

模式不能在路径中间放置通配符，例如 `/v1/*/runs`。

同一主机可以在每个路由上使用不同的凭证。此示例为 `/ingest` 下的请求发送一个机密，为 `/query` 下的请求发送另一个机密。在应用这些规则之前，将 `api.example.com` 添加到 `INGEST_API_KEY` 和 `QUERY_API_KEY` 的 **允许的主机**：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "rules": [
    {
      "name": "ingest",
      "match_hosts": ["api.example.com"],
      "match_paths": ["/ingest/*"],
      "headers": [
        {"name": "x-api-key", "type": "workspace_secret", "value": "{INGEST_API_KEY}"}
      ]
    },
    {
      "name": "query",
      "match_hosts": ["api.example.com"],
      "match_paths": ["/query/*"],
      "headers": [
        {"name": "x-api-key", "type": "workspace_secret", "value": "{QUERY_API_KEY}"}
      ]
    }
  ]
}
```

当路由共享路径或凭据取决于代码所代表的帐户时，请改为打开请求标头。每个`match_headers`条目都是`"name: value"`，具有小写名称和精确值，并且仅当请求携带每个列出的标头时该规则才匹配。让沙箱发送一个占位符，规则将其替换为真实凭证。将 `api.example.com` 添加到 `ACCOUNT_A_TOKEN` 和 `ACCOUNT_B_TOKEN` 的 **允许的主机**：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "rules": [
    {
      "name": "account-a",
      "match_hosts": ["api.example.com"],
      "match_headers": ["authorization: Bearer account-a"],
      "headers": [
        {"name": "Authorization", "type": "workspace_secret", "value": "Bearer {ACCOUNT_A_TOKEN}"}
      ]
    },
    {
      "name": "account-b",
      "match_hosts": ["api.example.com"],
      "match_headers": ["authorization: Bearer account-b"],
      "headers": [
        {"name": "Authorization", "type": "workspace_secret", "value": "Bearer {ACCOUNT_B_TOKEN}"}
      ]
    }
  ]
}
```

`match_paths` 和 `match_headers` 仅在标头规则中接受。 `aws`、`gcp` 和 `relay` 规则均拒绝。

### 根据规则设置环境变量规则的 `env_vars` 是在启用该规则时为沙箱中的每个命令设置的纯文本环境变量。将它们用于拒绝运行的工具，除非存在凭证变量，即使代理在线路上注入真实凭证：为变量提供一个占位符值，以便命令启动，并且代理提供真实凭证。

值是明文并由 API 返回，因此切勿在 `env_vars` 中放置秘密。请改用 `workspace_secret` 或 `opaque` 类型的标头。

环境变量按以下顺序解析，从最低优先级到最高优先级：

1. **当沙箱选择使用 `apply_image_config` 时，快照图像为 `ENV`**。
2. **启用的代理规则**：当两个启用的规则声明相同名称时，`rules`中较晚的规则获胜。
3. **沙箱自己的`env_vars`**：显式的每个沙箱值会覆盖规则中的值。

由已启用的 AWS 或 GCP 身份验证规则（`AWS_ACCESS_KEY_ID`、`AWS_SECRET_ACCESS_KEY`、`AWS_EC2_METADATA_DISABLED`、`AWS_CA_BUNDLE`、`CLOUDSDK_AUTH_ACCESS_TOKEN`、`CLOUDSDK_CORE_CUSTOM_CA_CERTS_FILE`）管理的变量不符合此顺序：声明其中之一被拒绝的规则或沙箱 `env_vars` 条目同时启用匹配的身份验证规则。每个沙箱还具有指向系统信任存储的通用 CA 捆绑包环境变量，其中包括代理的 CA，因此固定其自己的捆绑包的工具仍然会验证代理注入的主机。自己设置其中任何一个来覆盖。

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "name": "github-api",
  "match_hosts": ["api.github.com"],
  "headers": [
    {"name": "Authorization", "type": "opaque", "value": "Bearer <github-token>"}
  ],
  "env_vars": {"GH_TOKEN": "proxy-injected"}
}
```

## 添加公共归因标头

归因规则将公共元数据（例如 `X-Agent-ID` 或 `X-Cost-Center`）添加到代理处理的每个出站 HTTP(S) 请求。当您的出口网关或目标需要识别哪个代理发送了请求时，请使用它。归因与特定于目的地的凭证一起运行。> [!注意]
>
> 自托管文字和回调属性需要 LangSmith API 和沙箱主机版本 0.18.26rc1 或更高版本。 LangSmith Helm Chart 0.18.0-rc.72 是第一个默认使用此版本的 Chart。对于单独的沙箱集群，请使用 `langsmith-sandbox` 图表 0.18.0-rc.7 或更高版本，以及与 LangSmith 图表匹配的 `appVersion`。
>
> 这些最低版本是候选版本，而不是普遍可用的版本。 0.17 版本不包括归属支持。如果您覆盖映像标签，请验证 API 和沙箱主机映像是否满足版本要求。
>
> 对于自托管或 BYOC 部署，请在启用归因之前升级每个沙盒主机。较旧的主机拒绝主动归因规则，并且可以拒绝整个代理配置，包括凭据和访问控制。 API 不会向主机发送禁用或空的归因规则。> [!警告]
>
> 每个代理目的地（包括第三方服务）都会收到这些值。尽管配置在静态时已加密，但 API 仍会原封不动地返回它们。请勿使用令牌、个人数据或其他敏感值。 API 不拒绝令牌形状的字符串，例如 JWT。属性标签不是经过身份验证的身份，并且不强制执行出口策略。

创建或更新沙箱时，向`proxy_config.rules`添加归因规则：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "proxy_config": {
    "rules": [
      {
        "name": "agent-attribution",
        "type": "attribution",
        "headers": [
          {"name": "X-Agent-ID", "type": "plaintext", "value": "agent_123"}
        ]
      }
    ]
  }
}
```

该规则默认为`enabled: true`。设置`enabled: false`以保留标签而不注入它们。删除规则或设置 `headers: []` 也会禁用归因。

归因是附加的，而不是通配符凭证规则。普通的头规则仍然采用首胜匹配。代理在静态和回调标头之后以及提供者签名之前应用归因，替换同名标头（不考虑大小写）。

更新 `proxy_config` 替换整个配置。它不附加规则。在替换中保留现有规则、`access_control`、`callbacks` 和其他设置。

对于[CLI](/langsmith/sandbox-cli#proxy-configuration)，将内部`proxy_config`对象保存到文件中并传递`--proxy-config @proxy.json`。

### 验证归因设置即使禁用归因规则，也具有以下限制：

* **规则计数**：每个配置最多一条归因规则，包括禁用的规则。
* **标头数量**：最多 16 个标头。
* **标头名称**：3 到 128 个 ASCII 字符之间，以 `X-` 开头。仅使用字母、数字和连字符。名称必须是唯一的，忽略大小写。
* **标头值**：最多 1024 字节的文字 `plaintext` 值。允许使用空值。值不能包含换行符、大括号或秘密模板。不支持工作空间秘密引用和不透明值。
* **匹配和凭据**：请勿在归因规则本身上设置 `match_hosts`、`match_paths`、`match_headers`、`env_vars` 或提供商、中继或重写设置。将凭证规则分开。

保留名称检查不区分大小写。除了确切的名称 `X-Sandbox-ID` 之外，如果标头名称满足以下任何条件，则会被拒绝：* 包含 `auth`、`token`、`secret`、`credential`、`cookie`、`session`、`signature`、`apikey`、`csrf`，或`xsrf` 名称中的任何位置。
* 包含一个连字符分隔的段，等于 `key`，如 `X-Api-Key`。
* 以下表中的任何保留前缀开头。每个前缀都是文字，包括是否以连字符结尾。

|类别 |保留前缀 |
| - | - |
|路由和协议| `X-Forward`、`X-Real-`、`X-Envoy-`、`X-Original-`、`X-Rewrite-`、`X-Http-`、`X-Method-`、`X-Proxy-`、`X-Upstream-`、 `X-Ingress-`、`X-Remote-`、`X-Client-Cert`、`X-Ssl-`、`X-Host`、`X-Url` |
|供应商| `X-Amz-`、`X-Aws-`、`X-Goog-`、`X-Gcp-`、`X-Ms-`、`X-Azure-` |
|平台| `X-LangSmith-`、`X-LangChain-`、`X-Ls-`、`X-Sandbox-`、`X-Tenant-`、`X-Organization-`、`X-User-` |

例如，`X-Session-ID`和`X-Tenant-ID`被拒绝。请改用公共标签，例如 `X-Agent-ID` 或 `X-Cost-Center`。

具有非空标头的启用归因规则不能与非空 `no_proxy` 列表或启用的中继规则共存。消除冲突或禁用归因。禁用归因和空标题列表不会造成这些冲突。

### 通过回调刷新归因具有 `attribution_headers` 的回调为每个代理处理的 HTTP(S) 请求提供选定的标头。对于过期的非敏感元数据使用此模式，而不是重复更新文字配置。它与目标凭据一起运行，不仅是在普通规则无法匹配时。

> [!注意]
>
> 回调归因与文字归因具有相同的版本要求。在启用此模式之前升级主机。较旧的主机拒绝该配置，在实时更新失败时使先前的配置保持活动状态。在依赖归因之前验证传播是否成功。

要配置回调归属，请向 `proxy_config.callbacks` 添加回调：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "proxy_config": {
    "callbacks": [{
      "url": "https://callback.example.com/attribution",
      "ttl_seconds": 240,
      "request_headers": [{"name": "Authorization", "type": "opaque", "value": "callback-verification-secret"}],
      "attribution_headers": ["X-Agent-ID"]
    }]
  }
}
```

回调必须省略 `match_hosts` 和 `full_request`。普通的凭证回调仍然需要范围主机模式；裸露的`*`仍然无效。最多配置 1 个归因回调，最多可配置 16 个组合回调和活动文字标头名称。名称必须是唯一的，忽略大小写。回拨归因也与 `no_proxy` 和活动中继规则冲突。删除回调以禁用它。所选名称遵循与文字名称相同的限制。 API 和代理拒绝 `X-LangSmith-Agent-Access-Token`，包括大小写变体。对身份验证标头使用特定于目标的凭据回调。

回调响应必须准确包含选定的标头及其最早的绝对到期时间：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "headers": {"X-Agent-ID": "build-runner"},
  "expires_at": "2026-11-10T12:05:00Z"
}
```

代理强制执行这些响应约束：

* **值**：非空、有效的 HTTP 字段值，每个值最多 8192 字节。
* **响应大小**：最多 64 KiB，没有丢失、额外或大小写重复的标头名称。
* **过期**：未来超过 30 秒的 RFC 3339 `expires_at`。
* **缓存**：每个沙箱、回调配置、目标主机和端口。参赛作品在`ttl_seconds`之后或`expires_at`之前30秒过期，以先到者为准。
* **失败**：回调错误、无效响应和失败的刷新会阻止所覆盖的请求。代理绝不会重用过时的值或在没有所需归属的情况下转发请求。刷新发生在缓存过期后的下一个请求上，而不是在后台发生。返回值保留在代理内存中，而不是成为 API 可读的文字配置。回调接收目标主机和端口以及签名的沙箱身份，而不是请求标头或正文预览。在发出值之前验证回调请求签名、受众、正文和沙箱身份。

> [!警告]
>
> 这些标头在原始绑定的 HTTP 请求内传输，而不是在外部 `CONNECT` 请求内传输。覆盖的目标可以将这些标头回显给沙箱代码。名称限制无法检测放置在允许的元数据名称下的机密。不要在归因标头中返回机密。归因不会强制执行网关路由或在目标之前剥离标头。

通过 API 或 CLI JSON 配置创建或更新归因回调。

在降级沙箱主机之前，请删除文字归因和归因回调。在降级之前验证更新的配置是否已成功传播到每个受影响的沙箱。被拒绝的实时更新会使先前的配置保持活动状态。

### 了解连接覆盖范围归因涵盖端口 80 上的透明 HTTP 和端口 443 上基于主机名的 HTTPS。它还涵盖通过显式代理的 HTTP 和 HTTPS，包括非标准端口上的 HTTPS `CONNECT` 请求。

涵盖了 HTTP/1.1 和 HTTP/2 请求。对于 WebSocket，归因适用于 HTTP/1.1 升级握手，而不是后续的 WebSocket 帧。将配置的属性名称声明为预告片的请求将被拒绝并显示 `400 Bad Request`。

HTTPS 拦截要求客户端信任代理 CA，并且代理主机信任目标证书。仅在沙箱内部受信任的私有 CA 不会建立主机端信任。证书固定的客户端可能会失败。当归因处于活动状态时，不支持显式 `CONNECT` 上的非 TLS 协议（例如 SSH 或 PostgreSQL）。当拦截失败时，代理不会回退到未标记的隧道。归因不会标记原始 TCP、直接沙箱链接或绕过 HTTP(S) 处理的流量，例如其他端口上的透明连接。重写到沙箱目标的 HTTP 代理请求在授权检查后仍然被覆盖。归因不会扩展网络策略允许的协议或目标。启用归因后，重新连接现有的不透明隧道，或重新启动沙箱。

## 验证 AWS 请求

当沙箱代码需要使用 AWS 开发工具包或 CLI 调用 AWS 服务时，请使用 AWS 身份验证规则。代理将真实的 AWS 凭证保留在沙箱之外，然后使用 AWS SigV4 将出站 HTTPS 请求签署到 `*.amazonaws.com` 终端节点。当代理代码需要检查 S3 对象、调用 Bedrock 或使用另一个 AWS 终端节点而不暴露沙箱文件、环境变量、shell 历史记录或日志中的长期 AWS 访问密钥时，这非常有用。沙箱接收占位符 `AWS_ACCESS_KEY_ID` 和 `AWS_SECRET_ACCESS_KEY` 值（加上 `AWS_EC2_METADATA_DISABLED=true` 和 `AWS_CA_BUNDLE`），因此 SDK 凭证检测可以正常工作，而代理会用真实的 SigV4 签名替换请求携带的任何内容。仅对`service.region.amazonaws.com`主机、S3虚拟托管和路径式主机以及一些全局端点（例如`iam`、`sts`和`s3`）进行签名；发送到匹配的 AWS 主机的纯文本 HTTP 会被拒绝，并显示 `403`。

> [!警告]
>
> 不要将真实的 AWS 访问密钥设置为沙箱环境变量。将它们配置为 `workspace_secret` 或 `opaque` 代理值。明文 AWS 凭证值被拒绝。

AWS 身份验证规则与标头注入规则不同：* 将`type`设置为`aws`。
* 将凭证放在 `aws` 对象下。
* 设置`match_hosts`以缩小代理覆盖的AWS主机范围。验证 S3 挂载的缩小规则必须覆盖存储桶的主机，例如 `<bucket>.s3.<region>.amazonaws.com`。对于路径式安装，请覆盖端点主机。如果规则未覆盖装载主机，LangSmith 会拒绝创建沙箱。
* 请勿设置`match_paths`或`headers`。
* 每个沙箱最多配置一个 AWS 身份验证规则。该限制计算每个 AWS 规则，包括禁用的规则。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X POST "$LANGSMITH_ENDPOINT/v2/sandboxes/boxes" \
  -H "x-api-key: $LANGSMITH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "aws-sandbox",
    "proxy_config": {
      "rules": [
        {
          "name": "aws",
          "type": "aws",
          "enabled": true,
          "aws": {
            "access_key_id": {
              "type": "workspace_secret",
              "value": "{AWS_ACCESS_KEY_ID}"
            },
            "secret_access_key": {
              "type": "workspace_secret",
              "value": "{AWS_SECRET_ACCESS_KEY}"
            }
          }
        }
      ]
    }
  }'
```

### 通过 SDK 配置 AWS 身份验证

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith.sandbox import (
    Sandboxes,
    aws_auth,
    proxy_config,
    workspace_secret,
)

sandboxes = Sandboxes()

sandboxes.create_sandbox(
    name="aws-sandbox",
    proxy_config=proxy_config(
        rules=[
            aws_auth(
                access_key_id=workspace_secret("AWS_ACCESS_KEY_ID"),
                secret_access_key=workspace_secret("AWS_SECRET_ACCESS_KEY"),
            )
        ]
    ),
)
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Client } from "langsmith";
import {
  awsAuth,
  proxyConfig,
  workspaceSecret,
} from "langsmith/sandbox";

const { sandboxes } = new Client();

await sandboxes.createSandbox({
  name: "aws-sandbox",
  proxyConfig: proxyConfig({
    rules: [
      awsAuth({
        accessKeyId: workspaceSecret("AWS_ACCESS_KEY_ID"),
        secretAccessKey: workspaceSecret("AWS_SECRET_ACCESS_KEY"),
      }),
    ],
  }),
});
```

沙箱准备就绪后，在沙箱内正常使用 AWS 开发工具包或 CLI。开发工具包或 CLI 发现占位符 AWS 环境变量，并且代理将真实的 SigV4 签名应用于出站 AWS 请求。代理不设置区域：通过沙箱的 `env_vars` 或规则的 `env_vars` 设置`AWS_REGION`，否则大多数 SDK 和 CLI 调用在到达代理之前就会失败。

> [!注意]
>
> 静态 AWS 身份验证接受访问密钥 ID 和秘密访问密钥，但不接受调用者提供的会话令牌。启用了 AWS 代理角色身份验证的部署还支持 IAM 角色，如下所述。

### 使用 IAM 角色进行身份验证AWS 代理角色让 LangSmith 承担客户 IAM 角色，并使用可更新的临时凭证签署支持的 AWS HTTPS 请求。不管有没有[S3 mounts](/langsmith/sandbox-mounts#authenticate-with-an-iam-role)，它都可以工作，不会将真实的凭据暴露给沙箱代码。

此选项需要对 AWS 代理角色身份验证的部署支持。 ECR 注册表角色身份验证是一项单独的功能。在 **创建沙箱 > 网络** 中，启用 AWS 身份验证并选择 **AWS IAM 角色**。该表单显示客户角色必须信任的确切 LangSmith 主体和工作区外部 ID。按照链接的设置说明配置信任和权限策略，然后在 **AWS 角色 ARN** 中输入客户角色。

> [!注意]
>
> 下面的 SDK 示例需要支持 Python 中的 `aws_auth(role_arn=...)` 或 TypeScript 中的 `awsAuth({ roleArn })` 的版本。仅后端支持不会将这些帮助程序添加到较旧的 SDK 版本中。

要配置不带挂载的角色，请将其传递到代理配置中：

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith.sandbox import Sandboxes, aws_auth, proxy_config

sandboxes = Sandboxes()

sandbox = sandboxes.create_sandbox(
    name="aws-role-sandbox",
    proxy_config=proxy_config(
        rules=[
            aws_auth(role_arn="arn:aws:iam::123456789012:role/LangSmithSandbox")
        ]
    ),
)
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Client } from "langsmith";
import { awsAuth, proxyConfig } from "langsmith/sandbox";

const { sandboxes } = new Client();

const sandbox = await sandboxes.createSandbox({
  name: "aws-role-sandbox",
  proxyConfig: proxyConfig({
    rules: [
      awsAuth({ roleArn: "arn:aws:iam::123456789012:role/LangSmithSandbox" }),
    ],
  }),
});
```

对于 HTTP API，提供 `aws.role_arn` 而不是静态凭证字段：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X POST "$LANGSMITH_ENDPOINT/v2/sandboxes/boxes" \
  -H "x-api-key: $LANGSMITH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "aws-role-sandbox",
    "proxy_config": {
      "rules": [
        {
          "name": "aws",
          "type": "aws",
          "enabled": true,
          "aws": {
            "role_arn": "arn:aws:iam::123456789012:role/LangSmithSandbox"
          }
        }
      ]
    }
  }'
```将示例 ARN 替换为您配置的客户角色。单一规则限制仍然适用。角色身份验证在创建时配置：更新可以保留现有角色，但不能添加、删除、更改或禁用它。创建一个新的沙箱来更改角色身份验证。

该角色的有效 AWS 权限适用于所有支持的请求。 LangSmith 不会将挂载派生的会话策略添加到此规则。只读 S3 挂载会阻止文件系统写入，而不是 IAM 允许的直接 S3 API 写入。将客户角色限制为沙箱所需的服务、资源和操作。

LangSmith 按需更新临时凭证并在停止/启动后重新获取它们。如果续订暂时不可用，则缓存的凭据仅在过期之前保持可用。拒绝授权或过期失败会关闭，而不会退回到静态密钥。

## 验证 GCP 请求

当沙箱代码需要使用 Google SDK 或 CLI 调用 Google API 时，请使用 GCP 身份验证规则。代理将服务帐户 JSON 保留在沙箱之外，然后对 `googleapis.com` 及其子域的出站 HTTPS 请求进行身份验证。当代理代码需要检查 GCS 对象或调用另一个 Google API 而不在沙箱文件、环境变量、shell 历史记录或日志中公开服务帐户 JSON 时，这非常有用。沙箱接收占位符 `CLOUDSDK_AUTH_ACCESS_TOKEN`（加上 `CLOUDSDK_CORE_CUSTOM_CA_CERTS_FILE`），因此 `gcloud` 运行，而代理会使用从配置的服务帐户创建的令牌替换请求携带的任何授权。通过应用程序默认凭据发现凭据的 Google 客户端库不会读取这些变量，因此无法找到凭据；仅支持`gcloud`和直接HTTPS调用。

> [!警告]
>
> 不要将真实服务帐户 JSON 设置为沙箱环境变量。将其配置为 `workspace_secret` 或 `opaque` 代理值。明文 GCP 凭证值被拒绝。

要配置使用服务帐户密钥的 GCP 代理规则：* 将`type`设置为`gcp`。
* 将凭据放在`gcp.service_account_json`下。
* 将 `gcp.scopes` 设置为 OAuth 范围的非空列表。
* 默认情况下，代理匹配`googleapis.com`及其子域。设置 `match_hosts` 来缩小该集合的范围。 `google.com`下的主机不匹配。发送至匹配主机的纯文本 HTTP 会被拒绝，并显示 `403`。
* 每个沙箱最多配置一个 GCP 身份验证规则。该限制计算每个 GCP 规则，包括已禁用的规则。

SDK `gcp_auth` 和 `gcpAuth` 帮助程序构建了相同的规则形状。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X POST "$LANGSMITH_ENDPOINT/v2/sandboxes/boxes" \
  -H "x-api-key: $LANGSMITH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "gcp-sandbox",
    "proxy_config": {
      "rules": [
        {
          "name": "gcp",
          "type": "gcp",
          "enabled": true,
          "gcp": {
            "service_account_json": {
              "type": "workspace_secret",
              "value": "{GCP_SERVICE_ACCOUNT_JSON}"
            },
            "scopes": [
              "https://www.googleapis.com/auth/devstorage.read_only"
            ]
          }
        }
      ]
    }
  }'
```

### 通过 SDK 配置 GCP 身份验证

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith.sandbox import (
    Sandboxes,
    gcp_auth,
    proxy_config,
    workspace_secret,
)

sandboxes = Sandboxes()

sandboxes.create_sandbox(
    name="gcp-sandbox",
    proxy_config=proxy_config(
        rules=[
            gcp_auth(
                service_account_json=workspace_secret("GCP_SERVICE_ACCOUNT_JSON"),
                scopes=["https://www.googleapis.com/auth/devstorage.read_only"],
            )
        ]
    ),
)
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Client } from "langsmith";
import {
  gcpAuth,
  proxyConfig,
  workspaceSecret,
} from "langsmith/sandbox";

const { sandboxes } = new Client();

await sandboxes.createSandbox({
  name: "gcp-sandbox",
  proxyConfig: proxyConfig({
    rules: [
      gcpAuth({
        serviceAccountJson: workspaceSecret("GCP_SERVICE_ACCOUNT_JSON"),
        scopes: ["https://www.googleapis.com/auth/devstorage.read_only"],
      }),
    ],
  }),
});
```

沙箱准备就绪后，使用`gcloud`或直接HTTPS调用`googleapis.com`正常在沙箱内的主机。代理应用真正的 GCP 身份验证，而不在沙箱内公开服务帐户 JSON。

### 使用工作负载身份验证 GCS 安装

要与 GCS 安装共享 GCP 代理凭据，请在 [Create a sandbox API](/langsmith/smith-api/sandboxes/create-a-sandbox) 中配置启用的 `gcp` 规则以及 `gcp.workload_identity_provider`。使用服务帐户 JSON 的 GCP 代理规则不会对装载进行身份验证。

规则的 OAuth 范围必须允许装载的访问模式。默认的 `https://www.googleapis.com/auth/cloud-platform` 范围涵盖只读和可写挂载。仅包含 `https://www.googleapis.com/auth/devstorage.read_only` 的规则仅涵盖只读挂载。

## 单个 API 示例创建一个沙箱，自动将 OpenAI API 密钥注入出站请求中：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X POST "$LANGSMITH_ENDPOINT/v2/sandboxes/boxes" \
  -H "x-api-key: $LANGSMITH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "openai-sandbox",
    "proxy_config": {
      "rules": [
        {
          "name": "openai-api",
          "match_hosts": ["api.openai.com"],
          "headers": [
            {
              "name": "Authorization",
              "type": "workspace_secret",
              "value": "Bearer {OPENAI_API_KEY}"
            }
          ]
        }
      ]
    }
  }'
```

对`api.openai.com`的请求现在由代理进行身份验证；沙箱中没有存储真正的密钥。拒绝在没有 API 密钥的情况下启动的 SDK 仍然需要一个占位符 - 使用规则的 `env_vars` 设置一个占位符，如 [GitHub example](#github-example) 中所示。

## 多个API示例

添加多个规则以同时对多个服务进行身份验证。在应用这些规则之前，请将 `api.github.com` 添加到 `GITHUB_TOKEN` 的 **允许的主机**：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X POST "$LANGSMITH_ENDPOINT/v2/sandboxes/boxes" \
  -H "x-api-key: $LANGSMITH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "multi-api-sandbox",
    "proxy_config": {
      "rules": [
        {
          "name": "openai-api",
          "match_hosts": ["api.openai.com"],
          "headers": [
            {
              "name": "Authorization",
              "type": "workspace_secret",
              "value": "Bearer {OPENAI_API_KEY}"
            }
          ]
        },
        {
          "name": "anthropic-api",
          "match_hosts": ["api.anthropic.com"],
          "headers": [
            {
              "name": "x-api-key",
              "type": "workspace_secret",
              "value": "{ANTHROPIC_API_KEY}"
            },
            {
              "name": "anthropic-version",
              "type": "plaintext",
              "value": "2023-06-01"
            }
          ]
        },
        {
          "name": "github-api",
          "match_hosts": ["api.github.com"],
          "match_paths": ["/repos/*", "/user"],
          "headers": [
            {
              "name": "Authorization",
              "type": "workspace_secret",
              "value": "Bearer {GITHUB_TOKEN}"
            }
          ]
        }
      ]
    }
  }'
```

## GitHub 示例

[Open SWE](https://github.com/langchain-ai/open-swe/blob/main/openswe/sandboxes/providers/langsmith.py) 通过在沙箱外创建短期 GitHub 应用程序安装令牌来验证 GitHub 访问，然后使用只写 `opaque` 代理规则修补沙箱。这使得短暂的 GitHub 访问令牌远离沙箱文件系统和部署环境变量。

配置两条规则：

|主持人|标题 |
| - | - |
| `api.github.com` | `Authorization: Bearer <github-token>` 用于 `gh` 和 REST API 调用 |
| `github.com`、`*.github.com` | `Authorization: Basic <base64("x-access-token:<github-token>")>` 用于通过 HTTPS 操作的 Git，例如克隆、获取和推送 |

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import base64
import os
from typing import Any

import httpx


def github_proxy_rules(github_token: str) -> list[dict[str, Any]]:
    basic_auth = base64.b64encode(
        f"x-access-token:{github_token}".encode()
    ).decode()

    return [
        {
            "name": "github-api",
            "match_hosts": ["api.github.com"],
            "headers": [
                {
                    "name": "Authorization",
                    "type": "opaque",
                    "value": f"Bearer {github_token}",
                }
            ],
            "env_vars": {"GH_TOKEN": "proxy-injected"},
        },
        {
            "name": "github",
            "match_hosts": ["github.com", "*.github.com"],
            "headers": [
                {
                    "name": "Authorization",
                    "type": "opaque",
                    "value": f"Basic {basic_auth}",
                }
            ],
        },
    ]


def configure_github_proxy(sandbox_name: str, github_token: str) -> None:
    endpoint = os.environ.get(
        "LANGSMITH_ENDPOINT", "https://api.smith.langchain.com"
    )
    response = httpx.patch(
        f"{endpoint}/v2/sandboxes/boxes/{sandbox_name}",
        headers={"x-api-key": os.environ["LANGSMITH_API_KEY"]},
        json={"proxy_config": {"rules": github_proxy_rules(github_token)}},
        timeout=180.0,
    )
    response.raise_for_status()
```

创建或重新附加到沙箱后调用`configure_github_proxy`。 GitHub 应用程序安装令牌会过期，因此每当您重新使用沙箱进行新运行时，请刷新代理配置。> [!警告]
>
> `PATCH` 替换存储的 `proxy_config` 批发。如果沙箱还使用`access_control`或`callbacks`，请将它们包含在每次更新中，否则它们将被删除。您留空的不透明标头值将从当前配置中继承。

`github-api` 规则将 `GH_TOKEN` 设置为非秘密占位符，这满足 `gh` CLI 的本地凭证检查。然后命令在没有每个命令前缀的情况下运行：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
gh repo view langchain-ai/langchain
gh pr list --repo langchain-ai/langchain
gh repo clone langchain-ai/langchain
```

占位符永远不会离开沙箱。代理将真实的 `Authorization` 标头注入出站请求中。

## 通过SDK配置

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith.sandbox import Sandboxes

sandboxes = Sandboxes()

sandboxes.create_sandbox(
    name="openai-sandbox",
    proxy_config={
        "rules": [
            {
                "name": "openai-api",
                "match_hosts": ["api.openai.com"],
                "headers": [
                    {
                        "name": "Authorization",
                        "type": "workspace_secret",
                        "value": "Bearer {OPENAI_API_KEY}",
                    }
                ],
            }
        ]
    },
)
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Client } from "langsmith";

const { sandboxes } = new Client();

await sandboxes.createSandbox({
  name: "openai-sandbox",
  proxyConfig: {
    rules: [
      {
        name: "openai-api",
        match_hosts: ["api.openai.com"],
        headers: [
          {
            name: "Authorization",
            type: "workspace_secret",
            value: "Bearer {OPENAI_API_KEY}",
          },
        ],
      },
    ],
  },
});
```

## 回调凭证示例

应用代理配置时，静态 `workspace_secret` 规则会从您的工作区中提取凭据，而 `opaque` 规则可让您的应用程序修补短期凭据，例如 [GitHub token example](#github-example)。对于必须由您自己的服务在代理时解析的凭据，请使用 **回调**。代理 POST 到您提供的 URL，您的端点返回要注入的标头，代理缓存结果。

回调与`proxy_config`下的规则一起配置：|领域 |描述 |
| - | - |
| `match_hosts` |凭据回调所需。要拦截的主机（与规则相同的语法；支持像`*.github.com`这样的通配符）。在归因回调中省略它。 |
| `url` |您的回调端点。必须是解析为公共地址的 `http://` 或 `https://` URL；私有、环回、Kubernetes 内部和云元数据目标被拒绝。 |
| `request_headers` |附加到代理 → 回调请求的标头，例如端点用于验证请求的 HMAC 或共享密钥。仅允许使用 `plaintext` 和 `opaque` 类型（不允许使用 `workspace_secret`）。 |
| `ttl_seconds` |必需的。在重新调用回调之前，已解析的标头会被缓存多长时间。必须介于 60 和 3600 之间。
| `attribution_headers` |用于解析每个代理处理的 HTTP(S) 请求的标头名称，而不是匹配主机的凭据。有关单独的规则和响应合同，请参阅[Refresh attribution through a callback](#refresh-attribution-through-a-callback)。 |
| `full_request` |当`true`时，对匹配主机的每个请求都会调用回调（不缓存任何内容），并且正文包含`request`快照：`method`，`url`，`scheme`，`host`，`path`， `query`、`headers`，以及最多 1 MiB 的正文作为 `body_base64`（`body_truncated` 标记剪切）。 |**静态规则获胜。** 对于凭证回调，如果启用的标头注入规则与主机和路径均匹配，则将跳过该请求的回调。在规则范围内，首场获胜；如果多个匹配，这同样适用于凭证回调之间。永远不会以这种方式跳过归因回调；它们与目的地凭证一起运行。

### 回调合约

该合同涵盖凭证回调。归因回调接收相同的请求，但必须准确返回所选标头和 `expires_at`；参见[Refresh attribution through a callback](#refresh-attribution-through-a-callback)。

每当代理需要在缓存未命中时解析匹配主机的凭据时，都会发出以下请求：

```
POST <callback.url>
Content-Type: application/json
X-LangSmith-Signature-JWT: <signature>
<request_headers from your config, attached verbatim except Content-Type and X-LangSmith-Signature-JWT, which the proxy always sets>

{
  "host": "api.example.com",
  "port": 443,
  "identity": {
    "tenant_id": "<workspace-uuid>",
    "sandbox_id": "<sandbox-uuid>",
    "organization_id": "<organization-uuid>",
    "ls_user_id": "<creator-uuid>"
  }
}
```

`identity` 告诉您的端点哪个沙箱正在请求，因此一个回调 URL 可以为多个沙箱提供服务，并为每个沙箱或每个用户生成凭据。 `ls_user_id` 是创建用户，当使用工作区或服务密钥创建沙箱时，该用户被省略。忽略您不认识的字段和标题；代理可能会添加更多。

您的端点必须使用 JSON 正文响应 `2xx`：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "headers": {
    "Authorization": "Bearer <token>",
    "X-Org-Id": "..."
  }
}
```代理将响应中的每个标头注入沙箱的出站请求中，并缓存`ttl_seconds`的响应。任何非 2xx 响应、传输错误或格式错误的 JSON 都会失败关闭：沙箱的请求被拒绝，并显示 `502 callback resolution failed`（未注入标头，未缓存响应）。不遵循重定向并视为失败。

### 验证回调请求

`request_headers` 让您的端点检查您选择的共享密钥。要验证请求是否来自 LangSmith 并且在传输过程中未被更改，请检查 `X-LangSmith-Signature-JWT` 标头。它是使用 Ed25519 密钥 (`alg: EdDSA`) 签名的 JWT，其公共部分发布在沙箱回调 JWKS 中，由令牌的 `kid` 选择。 LangSmith 在 LangSmith API 主机上的 `/api/v2/sandboxes/jwks.json` 上提供沙箱回调 JWKS，无需身份验证，例如 `https://api.smith.langchain.com/api/v2/sandboxes/jwks.json`。它仅列出签署沙箱回调的密钥。v0.19 之前的自托管 LangSmith 版本不提供沙箱回调 JWKS：对其的请求返回 HTTP 401、403 或 404。在这些版本上，从同一主机上`/.well-known/jwks.json` 处的平台 JWKS 读取回调密钥。要在任何版本上工作，请首先请求沙箱回调 JWKS，并仅当该请求返回这些状态之一时才读取平台 JWKS。 SDK 验证器执行此操作。

> [!警告]
>
> 沙盒回调密钥将在`/.well-known/jwks.json`离开平台 JWKS，其中列出了签署 LangSmith 登录名和用户令牌的密钥：
>
> * **云**：JWKS 平台将在 UTC 时间 2026 年 12 月 10 日 16:00 之前停止列出沙箱回调密钥。一旦发生这种情况，根据平台 JWKS 检查的回调签名就会失败。
> * **自托管**：从 LangSmith v0.19 开始，平台 JWKS 不列出沙箱回调密钥。参见[Update callback verifiers for v0.19](/langsmith/enable-self-hosted-sandboxes#update-callback-verifiers-for-v0-19)。
>
> 在更改到达您之前，从沙箱回调 JWKS 读取回调密钥，或升级到 `SandboxTokenVerifier` 的 SDK 版本。当您验证 LangSmith 登录名或用户令牌时，切勿接受来自沙箱回调 JWKS 的密钥。|索赔 |预期值|
| - | - |
| `iss` |您的 LangSmith 端点来源，例如`https://api.smith.langchain.com` |
| `sub` | `langsmith-sandbox-callback` |
| `aud` |您的回调 URL，与配置完全一致 |
| `exp` |发出后五分钟；拒绝过期令牌 |
| `body_sha256` |原始请求正文的十六进制 SHA-256 |

根据沙箱回调 JWKS 验证签名，检查上面的每个声明，对您收到的正文进行哈希处理，并将其与 `body_sha256` 进行比较。然后相信身体中的`identity`​​。

LangSmith SDK 使用 `SandboxTokenVerifier` 运行这些检查：Python 中的 `verify_callback`（安装 `langsmith[sandbox-auth]`）、JavaScript 中的 `verifyCallback` 和 Go 中的 `VerifyCallback`。 Python SDK `langsmith` 0.16.8 或更高版本、JavaScript SDK `langsmith` 0.14.5 或更高版本以及 Go SDK `langsmith-go` v0.35.0 或更高版本从沙箱回调 JWKS 读取回调键：* **URL**：源自您的 API URL（默认为`LANGSMITH_ENDPOINT`）。如果仅传递路径为 `/.well-known/jwks.json` 的平台 JWKS URL，验证器将使用相同的源。要自行设置 URL，请在 Python 中传递 `callback_jwks_url`，在 JavaScript 中传递 `callbackJwksUrl`，或在 Go 中传递 `CallbackJWKSURL`。
* **较旧的 LangSmith 版本**：在不提供沙箱回调 JWKS 服务的 LangSmith 版本上，验证者会从平台 JWKS 读取回调密钥。
* **用户令牌**：`verify_user_token`、`verifyUserToken`和`VerifyUserToken`拒绝沙箱回调JWKS中列出的`kid`的令牌。

### 示例

当您自己的服务按需创建 OAuth 令牌时，请使用回调：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X POST "$LANGSMITH_ENDPOINT/v2/sandboxes/boxes" \
  -H "x-api-key: $LANGSMITH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "snapshot_id": "<snapshot-uuid>",
    "name": "callback-sandbox",
    "proxy_config": {
      "callbacks": [
        {
          "match_hosts": ["api.github.com", "*.githubusercontent.com"],
          "url": "https://auth.your-app.example.com/sandbox-credentials",
          "request_headers": [
            {
              "name": "X-Integrator-Secret",
              "type": "opaque",
              "value": "<shared-secret-your-endpoint-verifies>"
            }
          ],
          "ttl_seconds": 300
        }
      ]
    }
  }'
```

### 通过SDK配置

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith.sandbox import Sandboxes

sandboxes = Sandboxes()

sandboxes.create_sandbox(
    name="callback-sandbox",
    proxy_config={
        "callbacks": [
            {
                "match_hosts": ["api.github.com", "*.githubusercontent.com"],
                "url": "https://auth.your-app.example.com/sandbox-credentials",
                "request_headers": [
                    {
                        "name": "X-Integrator-Secret",
                        "type": "opaque",
                        "value": "<shared-secret-your-endpoint-verifies>",
                    }
                ],
                "ttl_seconds": 300,
            }
        ]
    },
)
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Client } from "langsmith";

const { sandboxes } = new Client();

await sandboxes.createSandbox({
  name: "callback-sandbox",
  proxyConfig: {
    callbacks: [
      {
        match_hosts: ["api.github.com", "*.githubusercontent.com"],
        url: "https://auth.your-app.example.com/sandbox-credentials",
        request_headers: [
          {
            name: "X-Integrator-Secret",
            type: "opaque",
            value: "<shared-secret-your-endpoint-verifies>",
          },
        ],
        ttl_seconds: 300,
      },
    ],
  },
});
```

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/sandbox-auth-proxy.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。