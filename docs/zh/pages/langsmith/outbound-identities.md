<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Outbound identities | https://docs.langchain.com/langsmith/outbound-identities -->

# 出站身份

让 LangSmith 使用它作为您的工作区签名的短期令牌（而不是存储的密钥）对您的云进行身份验证。

出站身份是LangSmith将短期 OpenID Connect (OIDC) 令牌签名为的工作区记录。信任 LangSmith 身份主体的发行者的系统接受这些令牌来代替存储的密钥，或者将它们交换为自己的短期凭证。例如，Google Cloud [Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation) 将它们交换为 Google 访问令牌。

对于需要调用您的云本身的已部署代理，请参阅[Configure outbound workload identity for an agent](/langsmith/agent-workload-identity)。

## 代币声明

每个令牌携带：

|索赔 |价值|
| - | - |
| `iss` |您所在区域的 LangSmith API 主机：`https://api.smith.langchain.com`（美国）、`https://eu.api.smith.langchain.com`（GCP 欧盟）、`https://apac.api.smith.langchain.com`（GCP 亚太地区）或 `https://aws.api.smith.langchain.com`（AWS 美国）。 |
| `sub` | `ws:<workspace_id>:identity:<identity_id>` |
| `aud` |您为身份选择的受众。 |

> [!警告]
>
> 区域中的每个工作区共享 LangSmith 发行者。当您信任某个身份时，请始终固定确切的主题，并授予对该确切主题的访问权限，而不是授予发行者签名的每个主题。否则，您的云接受来自任何工作区的令牌。

## 创建出站身份创建身份需要`workspaces:integrations:manage`权限。每次使用使用一个身份，例如每个导出目的地使用一个身份，因此每个身份都有自己的主题。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl --request POST \
  --url 'https://api.smith.langchain.com/v1/agent-auth/outbound-identities' \
  --header 'Content-Type: application/json' \
  --header 'X-API-Key: YOUR_API_KEY' \
  --header 'X-Tenant-Id: YOUR_WORKSPACE_ID' \
  --data '{
    "name": "gcs-export-prod",
    "audience": "langsmith-bulk-export",
    "allowed_urls": ["https://sts.googleapis.com"]
  }'
```

响应包括要信任的身份的 `id` 和 `subject`。

* `allowed_urls` 可选。它限制 LangSmith 发送身份令牌的位置。要与 Google Cloud 交换令牌，请包含 `https://sts.googleapis.com`。
* `allowed_agent_uuids` 为选配。它将身份限制为列出的代理。对于不作为代理运行的功能（例如批量导出），请将其保留为未设置。

## 信任来自 Google Cloud 的身份

1. 创建一个工作负载身份池和一个 OIDC 提供商，该提供商信任 LangSmith 的身份主题颁发者并允许其受众。主题映射和属性条件都是必需的：

   ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   gcloud iam workload-identity-pools create langsmith --location global
   gcloud iam workload-identity-pools providers create-oidc langsmith \
     --location global --workload-identity-pool langsmith \
     --issuer-uri https://api.smith.langchain.com \
     --allowed-audiences langsmith-bulk-export \
     --attribute-mapping 'google.subject=assertion.sub' \
     --attribute-condition "assertion.sub == 'ws:<workspace_id>:identity:<identity_id>'"
   ```

   提供者的资源名称是`//iam.googleapis.com/projects/<project_number>/locations/global/workloadIdentityPools/langsmith/providers/langsmith`。

2. 授予对身份主体的访问权限。要么直接向主题授予功能所需的角色：

   ```text theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   principal://iam.googleapis.com/projects/<project_number>/locations/global/workloadIdentityPools/langsmith/subject/ws:<workspace_id>:identity:<identity_id>
   ```

   或者将这些角色授予服务帐户，并让主体模拟它：

   ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   gcloud iam service-accounts add-iam-policy-binding <service_account_email> \
     --role roles/iam.workloadIdentityUser \
     --member "principal://iam.googleapis.com/projects/<project_number>/locations/global/workloadIdentityPools/langsmith/subject/ws:<workspace_id>:identity:<identity_id>"
   ```

IAM 绑定更改可能需要几分钟才能生效。

## 自托管部署当自托管 LangSmith 的签名密钥集在 Ed25519 密钥之后包含至少 2048 位的 RS256 RSA 密钥时，会对出站身份令牌进行签名。使用 Helm 图表中的 `config.signingJwks` 或`config.existingSecretName` 中的 `langsmith_signing_jwks` 键配置键集。参见[Kubernetes setup](/langsmith/kubernetes)。如果没有该密钥，出站身份 API 将不可用，并且使用工作负载身份的功能将返回 `Workload identity is not configured on this deployment.`

Google 必须能够验证令牌。要么将发行者的`/.well-known/openid-configuration`和`/.well-known/jwks.json`公开到互联网，要么使用`--jwk-json-path`将公钥集上传到提供商，并将`--issuer-uri`设置为发行者。使用上传的密钥集，在每次密钥轮换后上传新的公钥。

当部署模拟服务帐户时，它必须能够达到 `https://sts.googleapis.com` 和 `https://iamcredentials.googleapis.com`。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时答案。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/outbound-identities.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。