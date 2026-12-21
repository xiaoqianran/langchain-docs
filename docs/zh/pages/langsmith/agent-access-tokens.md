<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Verify agent access tokens | https://docs.langchain.com/langsmith/agent-access-tokens -->

# 验证代理访问令牌

检查 LangSmith 代理访问令牌的签名和声明，并区分仅应用程序令牌和委托令牌。

代理访问令牌是一种短期 JSON Web 令牌 (JWT)，LangSmith 颁发给在 LangSmith 中运行的代理。每个令牌都会命名代理，委托令牌还会命名代理所代表的用户。令牌在LangSmith发行后最多5分钟过期。

> [!注意]
>
> LangSmith 尚未发行委托代币。在此之前，每个代币都是[app-only](#tell-app-only-and-delegated-tokens-apart)。现在接受这两种形状，以便您的检查在委托令牌开始时继续工作。

当您检查代理访问令牌或在 [audit log events](/langsmith/audit-logs-siem#find-agent-access-token-requests) 中阅读其声明时，请使用此页面。

## 获取签名密钥

LangSmith 在 `<LANGSMITH_ENDPOINT>/v1/agent-auth/.well-known/openid-configuration` 发布发现文档。将 `<LANGSMITH_ENDPOINT>` 替换为您的 [region](/langsmith/cloud-regions#region-urls) 的 API URL。该文档在 GCP 美国、欧盟和亚太地区提供。

从文档中读取两个值：

* `issuer`：每个token中`iss`的值。
* `jwks_uri`：公共签名密钥的 URL，作为 JSON Web 密钥集 (JWKS)。

保留密钥集的副本。当令牌命名您的副本缺少的密钥 ID (`kid`) 时，请再次获取密钥集。

## 检查每个令牌

仅当令牌通过每项检查时才接受令牌：1. 标头`alg`为`RS256`，标头`typ`为`at+jwt`。
2. 标头没有`jku`、`jwk` 或`x5u` 参数。通过 `kid` 从钥匙组副本中取出钥匙。
3. 签名对该密钥有效。
4. `iss` 等于发现文档中的`issuer`。
5. `aud` 恰好包含一个值，该值就是您服务的受众。
6. `iat` 和 `exp` 存在。 `exp` 是未来的时间，最多晚于`iat` 5 分钟。 `iat` 不是未来的，当代币有时 `nbf` 也不是。最多允许 1 分钟的时钟偏差。
7. `jti` 和 `ls_proof` 存在。
8. `ls_ver` 是 `"1"`。
9. 权利要求与[Tell app-only and delegated tokens apart](#tell-app-only-and-delegated-tokens-apart) 中的两种形状之一相匹配。
10. 令牌中的 ID 一致，如[Compare parsed values](#compare-parsed-values) 中所述。

LangSmith 使用相同的密钥对其他令牌进行签名，例如 AWS、Azure 和 Google Cloud 的代理令牌。这些令牌永远不会具有 `typ` 值 `at+jwt`，因此 `typ` 检查会拒绝它们。

## 区分仅应用程序令牌和委托令牌

`client_id` 始终以 `agent:<agent_uuid>:env:<environment>` 的形式命名 [agent environment](/langsmith/agent-environments)，环境为小写。其他身份声明取决于令牌的形状，`ls_mode` 命名为：|索赔 |仅限应用程序的令牌 |委托代币 |
| - | - | - |
| `ls_mode` | `fixed_agent_identity` | `delegated` |
| `sub` |等于 `client_id` | `user:<ls_user_id>` |
| `act` |缺席 | `sub`等于`client_id`的对象 |
| `ls_user_id` |选修的。运行所属的用户。 |必需的。代理所代表的用户。 |
| `ls_user_proof` |缺席 |必需的。 LangSmith 如何验证用户。 |

拒绝 `ls_mode` 具有任何其他值或其声明与其列不匹配的令牌。

当您读取令牌时：

* **Agent**：从`client_id`读取代理，从`ls_workspace_id`读取其工作空间。不要从 `sub` 读取代理，它将用户保存在委托令牌中。
* **用户**：仅在委托令牌中将代理视为代表用户，其中 `ls_mode` 是 `delegated` 并且存在 `act`。用户是`sub`中`user:`之后的ID，与`ls_user_id`匹配。
* **仅应用程序令牌中的用户**：`ls_user_id` 命名运行所属的用户。该令牌没有`ls_user_proof`，因此并不能证明该用户让代理为他们代理。

AWS、Azure 和 Google Cloud 代理的令牌永远不会代表用户。他们的 `sub` 始终命名代理环境，因此与 `sub` 匹配的信任策略将继续发挥作用。

## 比较解析值按照 LangSmith 的方式比较 ID：解析 UUID 声明，然后根据解析的值构建预期的文本。

* **用户**：将 `ls_user_id` 解析为 UUID。在委托令牌中，`sub`等于`user:`，后跟规范形式的 UUID，该 UUID 为小写并带有连字符。
* **代理**：将 `ls_agent_uuid` 解析为 UUID。 `client_id` 等于 `agent:<uuid>:env:<env>`，UUID 采用规范形式，`ls_env` 的值采用小写形式。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/agent-access-tokens.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。