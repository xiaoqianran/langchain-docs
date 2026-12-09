<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Configure per-deployment identities and SecretProviderClasses | https://docs.langchain.com/langsmith/self-hosted-deployment-identities -->

# 配置每个部署的身份和 SecretProviderClasses

为每个自托管 LangSmith 部署创建一个 Kubernetes ServiceAccount 和一个 Secrets Store CSI SecretProviderClass，以便每个代理获得自己的云身份和已安装的机密。

每个[self-hosted Agent Server deployment](/langsmith/deploy-to-self-hosted-overview)可以定义一个Kubernetes`ServiceAccount`和Secrets Store CSI`SecretProviderClass`。这些资源为部署提供了自己的云身份，并将云机密挂载为文件。操作员在部署的命名空间中创建它们。

此功能需要与捆绑运营商进行完全自托管的LangSmith安装。它不适用于 LangSmith 云、独立代理服务器或远程侦听器上的部署。对于 BYOC，请参阅[Add per-deployment identities and SecretProviderClasses](/langsmith/byoc-namespaces-identities#add-per-deployment-identities-and-secretproviderclasses)。

> [!注意]
>
> 每个部署身份需要 LangSmith Helm 图表版本 [0.18.0](https://github.com/langchain-ai/helm/releases/tag/langsmith-0.18.0) 或更高版本。如果您覆盖图表的图像，请保留 `langgraph-operator` 0.1.66 或更高版本。

## 它是如何工作的

您可以在 LangSmith UI 中或通过 [control plane API](/langsmith/api-ref-control-plane) 将最多 16 个清单添加到部署。 LangSmith 接受两种资源类型：

* `v1` `ServiceAccount`，携带您的云的工作负载身份注释。
* `secrets-store.csi.x-k8s.io/v1` `SecretProviderClass`，它告诉 Secrets Store CSI 驱动程序要获取哪些机密。操作员以部署作为其所有者来创建每个对象。它拒绝采用或更新部署无法控制的现有对象。它还拒绝推出使用由不同部署创建的 `ServiceAccount` 或 `SecretProviderClass` 的部署。

保存清单会重新部署部署。回滚不会恢复早期的清单，因为它们属于部署而不是修订。

LangSmith 将清单以纯文本形式存储在其数据库和部署的自定义资源中。请勿将凭据放入标签、注释或参数中。启用该功能后，部署详细信息 API 仅将保存的清单返回给可以更新部署的用户。服务主体、列表响应和旧部署响应不会收到它们。

## 先决条件

* 在您的安装中启用代理服务器托管。参见[Enable Agent Server hosting](/langsmith/enable-self-hosted-agent-server)。
* 更新部署的权限。
* [Secrets Store CSI driver](https://secrets-store-csi-driver.sigs.k8s.io/getting-started/installation) 和您的云的提供程序，安装在集群上。 LangSmith 图表也无法安装。
* 为您的集群配置的工作负载身份。

## 启用该功能

默认情况下，每次部署清单处于关闭状态。在 [⟦T16⟧](/langsmith/kubernetes#configure-your-helm-charts) 中将 `config.deployment.extraManifestsEnabled` 设置为 `true`：

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
config:
  deployment:
    enabled: true
    extraManifestsEnabled: true
operator:
  enabled: true
```该图表在 LangSmith 后端和操作员中启用该功能。它还授予操作员 `get`、`create`、`patch` 和 `delete` 对 `secretproviderclasses` 的权限。当您将 `operator.rbac.create` 设置为 `false` 时，请自行授予这些权限。

除非 `config.deployment.enabled` 和 `operator.enabled` 也是 `true`，否则后端设置保持关闭状态。使用图表设置而不是覆盖环境变量，以便后端和操作员保持同步。

## 将清单添加到部署中

首先创建部署。配置其身份和秘密安装：

**1.打开部署设置**

打开部署的 **部署设置** 并找到 **Kubernetes 资源** 部分。

**2.编写清单**

在 **Extra Kubernetes Manifests** 中，输入以 `---` 分隔的 YAML 文档。使用编辑器中显示的前缀开始每个 `metadata.name`：部署的资源名称后跟 `-`。

不要设置`metadata.namespace`。操作员始终使用部署的命名空间。

**3.安装秘密**

在**秘密安装**下，编辑器中的每个`SecretProviderClass`都有一个**安装路径**。设置路径，例如`/mnt/secrets`。每个秘密都显示为该路径下的一个文件。

**4.选择服务帐户**将 **服务帐户名称** 设置为清单中定义的帐户。当您恰好定义一个 `ServiceAccount` 时，LangSmith 会建议名称，但会保留您手动输入的任何名称。

**5.保存并重新部署**

选择 **保存并重新部署** 以将清单、秘密安装和服务帐户一起应用。

![Add ServiceAccount and SecretProviderClass manifests, confirm the automatically selected service account, set the mount path to /mnt/secrets, and save the deployment settings](https://mintcdn.com/langchain-5e9cc07a/-yiHqxBr3fbBZbqV/images/self-hosted-deployment-identities.gif?s=fc1c56fed451620f2f373682e4c79df9)

在本地 LangSmith 实例中配置清单和秘密挂载。该记录使用占位符云值，并且不显示 Kubernetes 部署。

## 示例

每个示例都使用 `my-agent-0123abcd-` 作为前缀。将其替换为编辑器为您的部署显示的前缀。将尖括号中的所有其他值替换为您自己的值。

云上的工作负载身份绑定必须指定准确的 `ServiceAccount` 和部署的命名空间。找到带有`kubectl get lgp -A`的命名空间。

> [选项卡] Azure 密钥保管库
>
> 安装[Azure Key Vault provider](https://azure.github.io/secrets-store-csi-driver-provider-azure/docs/getting-started/installation/)并设置[Microsoft Entra Workload ID](https://learn.microsoft.com/en-us/azure/aks/workload-identity-overview)：
>
> 1. 创建用户分配的托管身份，并在保管库上授予它 `Key Vault Secrets User`。
> 2. 将联合身份凭证添加到托管身份。将颁发者设置为集群的 OIDC 颁发者 URL，将主题设置为 `system:serviceaccount:<namespace>:my-agent-0123abcd-kv`，将受众设置为 `api://AzureADTokenExchange`。
>
> ```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> apiVersion: v1
> kind: ServiceAccount
> metadata:
>   name: my-agent-0123abcd-kv
>   annotations:
>     azure.workload.identity/client-id: <managed-identity-client-id>
> ---
> apiVersion: secrets-store.csi.x-k8s.io/v1
> kind: SecretProviderClass
> metadata:
>   name: my-agent-0123abcd-kv
> spec:
>   provider: azure
>   parameters:
>     clientID: <managed-identity-client-id>
>     tenantId: <tenant-id>
>     keyvaultName: <vault-name>
>     objects: |
>       array:
>         - |
>           objectName: <secret-name>
>           objectType: secret
> ```
>
> 需要`clientID`。 `usePodIdentity` 和`useVMManagedIdentity` 只能是`"false"`。> [选项卡] AWS Secrets Manager
>
> 安装[AWS Secrets and Configuration Provider](https://docs.aws.amazon.com/secretsmanager/latest/userguide/integrating_csi_driver.html)。通过 [IAM roles for service accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html) 或 [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html) 为 `ServiceAccount` 提供可以读取密钥的 IAM 角色。
>
> 对于服务账户的 IAM 角色，使用角色注释 `ServiceAccount`：
>
> ```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> apiVersion: v1
> kind: ServiceAccount
> metadata:
>   name: my-agent-0123abcd-aws
>   annotations:
>     eks.amazonaws.com/role-arn: arn:aws:iam::<account-id>:role/<role-name>
> ---
> apiVersion: secrets-store.csi.x-k8s.io/v1
> kind: SecretProviderClass
> metadata:
>   name: my-agent-0123abcd-aws
> spec:
>   provider: aws
>   parameters:
>     region: <region>
>     objects: |
>       - objectName: "<secret-name>"
>         objectType: "secretsmanager"
> ```
>
> 使用 EKS Pod Identity，为 `ServiceAccount` 而不是注释创建 Pod 身份关联，并将 `usePodIdentity: "true"` 添加到 `parameters`。

> [选项卡] Google 秘密管理器
>
> 在集群和节点池上安装 [Google Secret Manager provider](https://github.com/GoogleCloudPlatform/secrets-store-csi-driver-provider-gcp) 并启用 [Workload Identity Federation for GKE](https://cloud.google.com/kubernetes-engine/docs/how-to/workload-identity)。该示例将 Kubernetes `ServiceAccount` 链接到 Google IAM 服务帐户：
>
> 1. 创建 Google IAM 服务帐户。仅在秘密上授予`roles/secretmanager.secretAccessor`。
> 2. 将该 IAM 服务账户上的 `roles/iam.workloadIdentityUser` 授予 `serviceAccount:<project-id>.svc.id.goog[<namespace>/my-agent-0123abcd-gcp]`。
> 3. 将 `iam.gke.io/gcp-service-account` 设置为该 IAM 服务账户的电子邮件，如下所示。
>
> ```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> apiVersion: v1
> kind: ServiceAccount
> metadata:
>   name: my-agent-0123abcd-gcp
>   annotations:
>     iam.gke.io/gcp-service-account: <gsa-name>@<project-id>.iam.gserviceaccount.com
> ---
> apiVersion: secrets-store.csi.x-k8s.io/v1
> kind: SecretProviderClass
> metadata:
>   name: my-agent-0123abcd-gcp
> spec:
>   provider: gcp
>   parameters:
>     secrets: |
>       - resourceName: "projects/<project-id>/secrets/<secret-name>/versions/latest"
>         path: "<file-name>"
> ```
>
> 需要`gcp` 提供商。 GKE Secret Manager 插件使用 `gke` 提供商，LangSmith 不接受。当您设置`auth`时，它必须是`pod-adc`。

## 清单规则

LangSmith 拒绝违反这些规则的保存。操作员在应用清单之前再次验证清单：* **名称**：使用带有所需前缀的小写 Kubernetes DNS 子域名。同类中不要重复名称。
* **元数据**：`metadata`只能设置`name`、`labels`、`annotations`。标签和注释键必须是有效的 Kubernetes 限定名称，并且它们的值必须是字符串。标签值还必须是有效的 Kubernetes 标签值。以 `lgp-operator.io/` 或 `apps.langchain.ai/` 开头的键被保留。
* **服务帐号**：`ServiceAccount`除了`apiVersion`、`kind`、`metadata`之外，只能设置`automountServiceAccountToken`。将 `automountServiceAccountToken` 设置为布尔值。
* **秘密提供者类**：`SecretProviderClass` `spec` 只能包含 `provider` 和 `parameters`。 LangSmith 拒绝 `secretObjects`，因此提供者不会同步 Kubernetes `Secret`。
* **参数**：所有值必须是字符串。每个提供商仅接受以下密钥。

|供应商|允许 `parameters` |
| - | - |
| `aws` | `objects`、`region`、`failoverRegion`、`pathTranslation`、`usePodIdentity`、`preferredAddressType` |
| `azure` | `clientID`、`tenantId`、`keyvaultName`、`cloudName`、`objects`、`usePodIdentity`、`useVMManagedIdentity` |
| `gcp` | `secrets`、`auth` |

## 更新或删除清单

在 **部署设置** 中编辑清单并保存。清除编辑器会删除所有清单。在删除 `ServiceAccount` 之前，请清除 **服务帐户名称** 或选择其他帐户。清除该字段将返回安装的默认服务帐户配置。

仅在转出完成并且不保留任何引用后，操作员才会删除已删除的对象。它检查当前服务器配置、命名空间中的所有部署模板以及所有现有 Pod。这包括缩放至零模板和终止 Pod。删除剩余的引用以允许删除。

当清单中缺少具有挂载的已保存`SecretProviderClass`时，**部署设置**会在保存之前显示警告。保存会删除该安装。当您重命名`SecretProviderClass`时，请在保存之前为新名称设置**安装路径**。

删除部署会通过 Kubernetes 垃圾收集删除其对象。这可以在部署的 Pod 仍在耗尽时删除对象。

要删除对象，请在禁用该功能之前清除清单及其引用。将 `config.deployment.extraManifestsEnabled` 设置为 `false` 会使现有对象保持不变。禁用时，API 拒绝对 `extra_manifests` 进行更改。省略该字段或重新发送存储列表的更新仍然会成功。在降级到不保留额外清单的版本之前，请禁用该功能。在再次启用之前恢复支持版本和预期清单。

## 检查状态

操作员报告部署的 `LGP` 资源上的 `ExtraManifestsReady` 状况的进度：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl get lgp <name> -n <namespace> \
  -o jsonpath='{.status.conditions[?(@.type=="ExtraManifestsReady")]}'
```

|原因 |意义|
| - | - |
| `Applied` |每个清单都会被应用。 |
| `InvalidManifests` |清单违反了规则。修复清单。 |
| `ReferenceForbidden` |该部署使用另一个部署创建的 `ServiceAccount` 或 `SecretProviderClass`。 |
| `ApplyFailed` |操作员无法应用清单，例如因为未安装 `SecretProviderClass` CRD。修复集群或清单。 |
| `ApplyRetrying` |操作员重试错误，例如超时或字段所有权冲突。冲突可能需要您解决字段所有权问题。 |
| `PrunePending` |转出或删除处于挂起状态，或者已删除的对象仍然具有引用。删除剩余的引用并等待推出和 Pod 终止。 |
| `PruneFailed` |操作员无法删除已移除的对象。 |
| `Disabled` |该功能在操作员中关闭，而部署仍然声明清单。 |`InvalidManifests`、`ReferenceForbidden`、`ApplyFailed` 和 `ApplyRetrying` 保持先前版本运行。 `PrunePending` 和 `PruneFailed` 不会阻止推出。当没有清单、库存或禁止引用剩余时，该条件不存在。

当 Pod 停留在 `ContainerCreating` 时，运行 `kubectl describe pod`。检查`FailedMount`事件消息。检查驱动程序和提供程序安装、工作负载身份绑定和权限以及秘密名称和位置。

## 另请参阅

* [Enable Agent Server hosting](/langsmith/enable-self-hosted-agent-server)
* [Self-hosted platform features](/langsmith/self-hosted-platform-features)
* [Configure IAM authentication for data stores](/langsmith/configure-iam-auth)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-hosted-deployment-identities.mdx) 或[file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。