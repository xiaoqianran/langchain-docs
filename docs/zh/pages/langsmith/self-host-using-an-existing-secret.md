<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Use an existing secret for your installation (Kubernetes) | https://docs.langchain.com/langsmith/self-host-using-an-existing-secret -->

# 使用现有的密钥进行安装 (Kubernetes)

默认情况下，LangSmith 将提供多个 Kubernetes 密钥来存储敏感信息，例如许可证密钥、盐和其他配置参数。但是，您可能希望使用已在 Kubernetes 集群中创建的现有密钥（或通过某种密钥运算符配置）。如果您想要以集中方式管理敏感信息或者您有特定的安全要求，这可能会很有用。

默认情况下，我们将提供与LangSmith的不同组件相对应的以下秘密：

* `langsmith-secrets`：此秘密包含许可证密钥和其他一些基本配置参数。首先，请使用 [secrets template](https://github.com/langchain-ai/helm/blob/main/charts/langsmith/templates/secrets.yaml)。
* `langsmith-redis`：此密钥包含 Redis 连接字符串（或节点 URI，如果使用 Redis 集群）和密码。首先，请使用 [Redis secrets template](https://github.com/langchain-ai/helm/blob/main/charts/langsmith/templates/redis/secrets.yaml)。
* `langsmith-postgres`：此秘密包含 Postgres 连接字符串和密码。首先，请使用 [Postgres secrets template](https://github.com/langchain-ai/helm/blob/main/charts/langsmith/templates/postgres/secrets.yaml)。
* `langsmith-clickhouse`：此秘密包含 ClickHouse 连接字符串和密码。首先，请使用 [ClickHouse secrets template](https://github.com/langchain-ai/helm/blob/main/charts/langsmith/templates/clickhouse/secrets.yaml)。

＃＃ 要求* 现有的 Kubernetes 集群
* 一种在集群中创建 Kubernetes 机密的方法。这可以使用 `kubectl`、Helm 图表或像 [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) 这样的秘密运算符来完成

## 参数

您需要创建自己的 Kubernetes 密钥，这些密钥遵循 LangSmith Helm Chart 提供的密钥结构。

> [!警告]
>
> 密钥必须与 LangSmith Helm Chart 提供的密钥具有相同的结构（请参阅上面的链接以查看具体密钥）。如果您错过任何必需的密钥，您的 LangSmith 实例可能无法正常工作。

一个秘密示例可能如下所示：

> [!警告]
>
> 设置`api_key_salt`一次，请勿更改。 LangSmith 使用该值对所有 API 密钥进行哈希处理，并从中派生加密工作区机密的密钥。更改它会使每个现有的 API 密钥失效，因此所有用户都必须重新生成其密钥。它还使存储的工作区机密不可读：例如，Playground 在加载它们时会返回 `500` 错误和 `InvalidToken`。如果盐值意外改变，请恢复其之前的值。

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
apiVersion: v1
kind: Secret
metadata:
  name: langsmith-secrets
  namespace: langsmith
stringData:
  oauth_client_id: foo
  oauth_client_secret: foo
  oauth_issuer_url: foo
  langsmith_license_key: foo
  langgraph_cloud_license_key: foo
  api_key_salt: foo
  jwt_secret: foo
  initial_org_admin_password: foo
  # Required only when enabling recovery admin login. A PBKDF2-SHA256 hash
  # generated with `langsmith auth hash-password`, never a plaintext password.
  # See /langsmith/self-host-sso-recovery.
  recovery_admin_password_hash: foo
  blob_storage_access_key: foo
  blob_storage_access_key_secret: foo
  azure_storage_account_key: foo
  azure_storage_connection_string: foo
  agent_builder_encryption_key: foo
  insights_encryption_key: foo
  # Engine chat (formerly LangSmith Chat and Polly)
  polly_encryption_key: foo
  # Required only when enabling Engine.
  engine_encryption_key: foo
  # Optional; include only while rotating engine_encryption_key. Accepted for
  # decryption only, so runs encrypted just before the swap still complete.
  engine_encryption_key_previous: foo
  # Required only when enabling Engine. Signs Engine's usage reports; at least
  # 32 random characters.
  engine_usage_signing_secret: foo
  # Optional. Ed25519/OKP JWKS (JSON) that signs OAuth Authorization Server and
  # LLM auth proxy tokens. Required for self-hosted OAuth login, Remote MCP, and
  # the LLM auth proxy (see /langsmith/kubernetes#configure-a-signing-jwks).
  langsmith_signing_jwks: foo
  # Required only when enabling LangSmith Sandboxes. Ed25519 private JWK.
  sandbox_callback_signing_jwk: '<ed25519-private-jwk>'
  # A dedicated sandbox service-auth secret; name this key in
  # sandboxes.serviceAuth.secretKey (chart 0.18.0-rc.51 or later; earlier charts
  # sign sandbox calls with api_key_salt). Required when
  # sandboxes.external.enabled is true. Without it, the embedded sandbox runtime
  # uses api_key_salt.
  sandbox_service_auth_secret: foo
  # Optional; include only while rotating the sandbox service-auth secret, and
  # name this key in sandboxes.serviceAuth.previousSecretKey.
  sandbox_service_auth_secret_previous: foo
```

## 配置预配这些机密后，您可以将 LangSmith 实例配置为直接使用这些机密，以避免通过明文传递机密值。您可以通过修改 LangSmith Helm Chart 安装的 `langsmith_config.yaml` 文件来完成此操作。

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
config:
  existingSecretName: "langsmith-secrets" # The name of the secret that contains the license key and other basic configuration parameters
redis:
  external:
    enabled: true # Set to true to use an external Redis instance. This secret is only needed if you are using an external Redis instance
    existingSecretName: "langsmith-redis" # The name of the secret that contains the Redis connection string and password
postgres:
  external:
    enabled: true # Set to true to use an external Postgres instance. This secret is only needed if you are using an external Postgres instance
    existingSecretName: "langsmith-postgres" # The name of the secret that contains the Postgres connection string and password
clickhouse:
  external:
    enabled: true # Set to true to use an external ClickHouse instance. This secret is only needed if you are using an external ClickHouse instance
    existingSecretName: "langsmith-clickhouse" # The name of the secret that contains the ClickHouse connection string and password
```

配置完成后，您将需要更新您的 LangSmith 安装。您可以按照[upgrade guide](/langsmith/self-host-upgrades)。如果一切配置正确，您的 LangSmith 实例现在应该可以通过 Ingress 访问。您可以运行以下命令来检查您的机密是否被正确使用：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl describe deployment langsmith-backend | grep -i <secret-name>
```

您应该在输出中看到类似这样的内容：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
POSTGRES_DATABASE_URI:                    <set to the key 'connection_url' in secret <your-secret-name>  Optional: false
CLICKHOUSE_DB:                            <set to the key 'clickhouse_db' in secret <your-secret-name>   Optional: false
```

## 更新 Secret 中的值

当设置`config.existingSecretName`时，图表不会创建自己的Secret。它忽略 `langsmith_config.yaml` 中属于该 Secret 的值，例如 `config.signingJwks`。将它们设置为您的 Secret 中的密钥。

当您的 Secret 更改时，Helm 也不会重新启动 pod。当图表自己的 Secret 更改时，图表会滚动 pod，但当现有 Secret 更改时则不会。更改 Secret 中的值后，重新启动读取该值的 LangSmith 部署，以便它们加载新的环境变量。例如，添加 `langsmith_signing_jwks` 后，重新启动 `platform-backend` Pod。这同样适用于`redis.external.existingSecretName`、`postgres.external.existingSecretName`和`clickhouse.external.existingSecretName`命名的秘密。## 替换许可证密钥

当您将现有 Secret 中的 `langsmith_license_key` 替换为新的密钥值（例如离线续订或新颁发的密钥）时：

1. 更新`config.existingSecretName`命名的Secret中的`langsmith_license_key`。如果外部机密、密封机密或保管库等控制器管理该机密，请改为在其源更新该值。保持`api_key_salt`不变。
2. 重新启动读取 Secret 的 LangSmith 工作负载，以便它们加载更新的环境变量，并等待部署完成。
3. 如果您的安装启用了[Agent Server hosting](/langsmith/enable-self-hosted-agent-server#enable-langsmith-deployment)，请在控制平面重新启动后为每个现有代理服务器创建新修订版。单独重新启动 Pod 不会更新现有代理服务器上的许可证密钥。参见[Propagate a replaced license key](/langsmith/deploy-with-control-plane#propagate-a-replaced-license-key)。

如果您的续订保留相同的许可证密钥值，则无需更新 Secret 或创建新的修订。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-host-using-an-existing-secret.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。