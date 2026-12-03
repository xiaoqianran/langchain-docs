<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Deployment namespaces for self-hosted Agent Server | https://docs.langchain.com/langsmith/self-hosted-deployment-namespaces -->

# 自托管代理服务器的部署命名空间

使用 Helm 图表、UI 和控制平面 API 为自托管 LangSmith 代理服务器部署配置每个工作空间 Kubernetes 命名空间。

部署命名空间允许管理员为每个工作区的 [Agent Server](/langsmith/agent-server) 部署分配专用的 Kubernetes 命名空间。使用它们来分离工作负载并应用每个命名空间的资源配额、网络策略和基于角色的访问控制 (RBAC)。

> [!注意]
>
> 独立自托管安装需要 `langsmith` Helm 图表版本 `0.19.0-rc.2` 或更高版本以及 LangSmith 后端和前端映像 `0.19.2rc1` 或更高版本。

|托管选项 |支持|
| :- | :- |
| [Standalone self-hosted](/langsmith/deploy-to-self-hosted-overview) |支持无需远程侦听器。请按照以下 Helm 步骤操作。 |
| [BYOC](/langsmith/byoc) |在没有远程侦听器的数据平面上受支持。要求 LangChain 团队配置允许的命名空间。以下 Helm 步骤不适用。 |
| LangSmith 云 |不支持。 |

分配给远程侦听器 (`source_config.listener_id`) 的部署和缩放至零部署不支持部署命名空间。

## 先决条件在独立自托管安装中，将 `images.backendImage.tag` 和 `images.frontendImage.tag` 设置为 `0.19.2rc1` 或更高版本。图表通过 `0.19.0-rc.6` 发布，默认为 `0.18.29rc1`，独立安装时不支持此配置。

在继续之前准备好集群和 Helm 值：

* **启用代理服务器托管**：在 Helm 值中设置 `config.deployment.enabled: true`。参见[Enable Agent Server hosting](/langsmith/enable-self-hosted-agent-server)。
* **网关 API 或 Istio 网关**：启用 `gateway.enabled: true` ([Gateway API](/langsmith/self-host-ingress#option-2%3A-gateway-api)) 或 `istioGateway.enabled: true` ([Istio Gateway](/langsmith/self-host-ingress#option-3%3A-istio-gateway))。共享 Kubernetes Ingress（仅`ingress.enabled: true`）不支持部署命名空间。
* **跨命名空间路由允许（网关 API）**：使用 `gateway.enabled: true` 时，配置 Kubernetes `Gateway` 监听器以允许来自目标命名空间的 `HTTPRoute` 资源。例如，设置 `allowedRoutes.namespaces.from: All` 或匹配标签 `Selector`。
* **预先存在的命名空间**：在升级图表之前创建每个目标 Kubernetes 命名空间。该图表不创建命名空间。
* **每个目标命名空间中的图像拉取秘密**：当`images.imagePullSecrets`或`operator.templates.deployment`指定拉取秘密时，在每个目标命名空间中创建匹配的`Secret`对象。 Kubernetes 在 Pod 自己的命名空间中解析拉取机密，而图表不会创建或复制它们。参见[Configure authentication for private registries](/langsmith/enable-self-hosted-agent-server#configure-authentication-for-private-registries)。* **工作空间 ID**：收集接收允许的命名空间的每个 LangSmith 工作空间的 UUID。

## 配置允许的命名空间

将每个工作区 UUID 映射到 [⟦T30⟧](/langsmith/kubernetes#configure-your-helm-charts) 文件中 `config.deployment.namespaces` 下允许的 Kubernetes 命名空间。

配置部署命名空间：

**1.创建目标命名空间并提取机密**

在集群中创建每个目标命名空间。如果您的安装使用 `images.imagePullSecrets`，请在每个目标命名空间中创建匹配的拉取机密。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl create namespace agents-production
kubectl create namespace agents-staging
```

**2.将 config.deployment.namespaces 添加到您的 Helm 值**

将工作空间到命名空间的映射和图像标签添加到 `config.deployment.enabled: true` 以及 `gateway.enabled: true` 或 `istioGateway.enabled: true` 旁边。将工作区 ID、网关名称和命名空间替换为您的值：

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
config:
  deployment:
    enabled: true
    namespaces:
      "00000000-0000-0000-0000-000000000001":
        - "agents-production"
        - "agents-staging"

images:
  backendImage:
    tag: "0.19.2rc1"
  frontendImage:
    tag: "0.19.2rc1"

gateway:
  enabled: true
  name: "my-gateway"
  namespace: "gateway-system"
```

**3.升级 LangSmith Helm 版本**

将更新后的值应用到您的 LangSmith 版本。将 `<version>` 和 `<namespace>` 替换为您的图表版本和安装命名空间：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
helm upgrade -i langsmith langchain/langsmith \
  --values langsmith_config.yaml \
  --version <version> \
  -n <namespace> \
  --wait --debug
```

### 查看 Helm 图表配置

当`config.deployment.enabled`为`true`且`config.deployment.namespaces`非空时，图表创建并更新以下资源：* **Allowlist environment variable**: Sets `HOST_DEPLOYMENT_NAMESPACES` as a JSON object in the shared ConfigMap read by `host-backend` and the in-cluster deployment worker (`listener`).为了向后兼容，`host-backend`还读取`HOST_BYOC_DEPLOYMENT_NAMESPACES`作为后备别名；两者均设置时，`HOST_DEPLOYMENT_NAMESPACES` 优先。
* **控制平面和工作线程 RBAC**：当 `hostBackend.rbac.create` 为 `true`（默认）时，图表将创建一个名为 `<release-fullname>-<release-namespace>-deployment-namespaces` 的 `ClusterRole`。 It also creates a `RoleBinding` in each listed namespace outside the release namespace, binding both the `host-backend` and `listener` ServiceAccounts from the release namespace.该图表会跳过发布命名空​​间，因为两个 ServiceAccount 都已具有那里的访问权限。
* **Operator watch scope**: When `operator.watchNamespaces` is a non-empty comma-separated list, the chart appends the deduplicated namespaces from `config.deployment.namespaces` to `WATCH_NAMESPACE`.当 `operator.rbac.create` 为 `true` 时，它还会为每个监视命名空间中的操作员创建每个命名空间 `Role` 和 `RoleBinding` 资源。当 `operator.watchNamespaces` 为空（默认）时，`WATCH_NAMESPACE` 保持为空，并且操作员监视集群范围内的所有命名空间。

该图表的 `ClusterRole` 通过每个 `RoleBinding` 授予以下命名空间范围的权限：| API组|资源 |动词|
| :- | :- | :- |
| `""`（核心）| `pods` | `list` |
| `""`（核心）| `pods/log` | `get` |
| `""`（核心）| `secrets` | `get`、`create`、`update`、`delete` |
| `""`（核心）| `services` | `delete` |
| `""`（核心）| `persistentvolumeclaims` | `list`、`delete` |
| `apps` | `replicasets`、`deployments/status` | `get` |
| `apps` | `deployments` | `get`、`delete` |
| `apps` | `statefulsets` | `delete` |
| `apps.langchain.ai` | `lgps` | `get`、`create`、`update`、`delete` |

如果您设置 `hostBackend.rbac.create: false`，请在创建部署之前在每个目标命名空间中为 `host-backend` 和 `listener` ServiceAccount 创建等效的 `RoleBinding` 授权。

### 检查命名空间约束

Helm 图表和 `host-backend` 强制执行以下约束。即使 `config.skipValidation` 为 `true`，图表验证也会运行。* **有效的工作区 UUID**：`config.deployment.namespaces` 中的每个键都必须是有效的工作区 UUID。
* **每个命名空间一个工作空间**：每个命名空间最多属于一个工作空间。如果同一命名空间出现在多个工作区下，则 Helm 模板渲染会失败。在运行时，`host-backend` 拒绝部署到 `HOST_DEPLOYMENT_NAMESPACES` 中多个工作空间下列出的所有命名空间。
* **保留的系统命名空间**：图表和`host-backend`都拒绝以`kube-`、`gke-`或`gmp-`开头的命名空间。他们还拒绝`default`，`crossplane-system`，`istio-system`，`istio-ingress`，`buildkit-system`，`cert-manager`，`external-secrets`，`gatekeeper-system`，`keda`， `karpenter`、`observability`、`sandbox`、`sandbox-workloads`。
* **有效的 DNS 标签**：传递给 API 的命名空间名称必须匹配 `^[a-z0-9](?:[a-z0-9-]*[a-z0-9])?$` 并且最多包含 63 个字符。
* **Cross-workspace conflict check**: Creating a deployment in a namespace fails with `409` if another workspace still has any deployment there.这包括当前正在删除的部署。
* **创建后不可变**：部署的命名空间在创建时是固定的，以后无法更改。

## 了解工作负载和构建布局Selecting a deployment namespace changes where runtime resources run, while image builds stay in the LangSmith installation namespace:

* **Runtime resources**: The selected namespace runs the `LGP` custom resource, API server and queue worker pods, and managed PostgreSQL and Redis pods. Services, Secrets, PersistentVolumeClaims, and `HTTPRoute` or `VirtualService` objects also live there.
* **Build jobs**: When builds are configured on your installation, build jobs still run in the LangSmith installation namespace rather than the selected deployment namespace.
* **Runtime logs**: `host-backend` reads deployment pod logs directly from the selected namespace using the RBAC bindings configured by the chart.

## 选择一个命名空间

Users with deployment creation permissions can choose from the namespaces allowed for their workspace through the LangSmith UI or the [control plane API](/langsmith/api-ref-control-plane).

### 使用LangSmith UI

When your workspace has allowed namespaces, the deployment creation form shows a **Kubernetes namespace** dropdown. It appears for Docker image deployments and, when GitHub builds are enabled, GitHub repository deployments.

To place a new deployment in an allowed namespace:1. 在 LangSmith 中，打开工作区的部署创建表单。
2. 从**Kubernetes命名空间**中选择允许的命名空间。将其保留为未设置以使用安装命名空间。要清除选择，请再次选择相同的命名空间。
3. 完成剩余的部署设置并提交。

如果命名空间请求失败或返回不允许的命名空间，LangSmith 会隐藏下拉列表。当您选择远程侦听器或缩放到零部署时，它还会隐藏下拉列表。

### Use the control plane API

对于独立的自托管安装，请使用 `https://<host>/api-host` 作为控制平面 API 基本 URL。对于 BYOC，请使用具有相同 `/api-host` 前缀的 [data plane endpoint](/langsmith/byoc-usage#route-api-requests)。在每个请求中包含 `X-Api-Key` 和 `X-Tenant-Id` 标头。

#### List allowed namespaces

调用 `GET /v2/deployments/namespaces` 检索工作区允许的命名空间，按名称字母顺序排序：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -sS "https://<host>/api-host/v2/deployments/namespaces" \
  -H "X-Api-Key: $LANGSMITH_API_KEY" \
  -H "X-Tenant-Id: $WORKSPACE_ID"
```

响应示例：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "items": [
    { "name": "agents-production" },
    { "name": "agents-staging" }
  ]
}
```

当LangSmith云上或侦听器支持的安装上的工作区不允许使用命名空间时，端点将返回空的`items`数组。

#### Create a deployment in a namespace

Set `source_config.k8s_namespace` on `POST /v2/deployments`.省略该字段或传递 `null` 将部署放置在安装命名空间中：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "name": "my-agent",
  "source": "external_docker",
  "source_config": {
    "k8s_namespace": "agents-production",
    "resource_spec": {}
  },
  "source_revision_config": {
    "image_uri": "myregistry.example.com/my-agent:v1.0.0"
  },
  "secrets": []
}
```在创建部署记录之前，`host-backend` 在目标命名空间中运行 Kubernetes `SelfSubjectAccessReview` 检查。该检查确认 `host-backend` 可以列出 pod、读取 pod 日志并在那里进行部署。在部署期间，工作人员检查工作空间的命名空间是否仍在`HOST_DEPLOYMENT_NAMESPACES`中。然后，它运行 `SelfSubjectAccessReview` 以获得全套部署权限。

当部署在安装命名空间中运行时，`GET /v2/deployments/{deployment_id}` 返回`source_config.k8s_namespace` 或`null` 中选定的命名空间。

在 `PATCH /v2/deployments/{deployment_id}` 上发送非空 `source_config.k8s_namespace` 返回 `400` (`'source_config.k8s_namespace' cannot be updated.`)。要将部署移动到另一个命名空间，请在目标命名空间中创建新部署并删除旧部署。

## 删除或重新分配命名空间

删除命名空间中的所有部署，然后将其从`config.deployment.namespaces`中删除或将其重新分配到另一个工作区。

在部署仍在运行时删除命名空间会产生以下影响：* **新修订失败**：部署工作线程拒绝在 `HOST_DEPLOYMENT_NAMESPACES` 中不再为该工作区列出的命名空间，而无需重试。
* **作用域运算符停止协调**：当设置`operator.watchNamespaces`时，删除命名空间会将其从`WATCH_NAMESPACE`中删除。升级还会删除该命名空间中运算符的 `Role` 和 `RoleBinding`。
* **重新分配冲突**：如果先前工作区中的部署仍然存在（包括被删除的部署），则在新工作区中调用`POST /v2/deployments`将返回`409`。

## 验证配置

升级 Helm 版本后运行这些命令以确认允许列表、RBAC 绑定和 API 端点处于活动状态。将 `<fullname>` 替换为图表的完整版本名称（例如，当版本名称包含 `langsmith` 时，使用 `langsmith`，否则使用 `<release>-langsmith`）：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# Look up the host-backend Deployment and ServiceAccount names in your release namespace
kubectl get deploy,sa -n <namespace> | grep -E 'host-backend|listener'

# Confirm HOST_DEPLOYMENT_NAMESPACES on host-backend
kubectl exec -n <namespace> deploy/<fullname>-host-backend -- printenv HOST_DEPLOYMENT_NAMESPACES

# Confirm the RoleBinding exists in the target namespace
kubectl get rolebinding -n <target-namespace> | grep deployment-namespaces

# Confirm the host-backend and listener ServiceAccounts have access in the target namespace
kubectl auth can-i get pods/log -n <target-namespace> \
  --as=system:serviceaccount:<namespace>:<fullname>-host-backend
kubectl auth can-i create lgps.apps.langchain.ai -n <target-namespace> \
  --as=system:serviceaccount:<namespace>:<fullname>-listener

# Confirm the control plane API returns the workspace's allowed namespaces
curl -sS "https://<host>/api-host/v2/deployments/namespaces" \
  -H "X-Api-Key: $LANGSMITH_API_KEY" \
  -H "X-Tenant-Id: $WORKSPACE_ID"
```

在 `<target-namespace>` 中创建部署后，确认其自定义资源和 pod 落在该命名空间中：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl get lgp,pods -n <target-namespace>
```

## 故障排除|症状|原因及解决方法 |
| :- | :- |
| Helm upgrade fails mentioning `gateway.enabled` or `istioGateway.enabled` | Deployment namespaces cannot use the shared Ingress. Enable `gateway.enabled` or `istioGateway.enabled` before setting `config.deployment.namespaces`. |
| Helm upgrade fails mentioning workspace IDs, system namespaces, or duplicate namespaces |确认`config.deployment.namespaces`中的每个键都是有效的工作区UUID，未列出保留的系统命名空间，并且每个命名空间仅出现在一个工作区下。 |
| **Kubernetes namespace** dropdown is missing in the UI | On standalone self-hosted installations, check the image versions above. Confirm `GET /v2/deployments/namespaces` succeeds and returns allowed namespaces for your workspace. Clear any remote listener selection and use a deployment type without scale-to-zero. |
| `POST /v2/deployments` 返回 `403` | The requested namespace is not allowed for the workspace in `HOST_DEPLOYMENT_NAMESPACES`, or it is listed under more than one workspace. |
| `POST /v2/deployments` returns `400` mentioning missing permissions | The target namespace does not exist, or the `host-backend` ServiceAccount lacks `list pods`, `get pods/log`, or `get deployments` in that namespace. Confirm the namespace exists and check its `RoleBinding`. || `POST /v2/deployments` 返回 `409` |安装中的另一个工作区在该命名空间中仍然有部署，其中一个已被删除。首先删除之前工作区中的所有部署。 |
|修订立即失败，并出现名称空间访问错误 | `listener` ServiceAccount 在目标命名空间中缺少所需的权限，或者该命名空间已从 `config.deployment.namespaces` 中删除。检查`RoleBinding`和`HOST_DEPLOYMENT_NAMESPACES`。 |
|部署 Pod 在目标命名空间中输入`ImagePullBackOff` | `images.imagePullSecrets`（或`operator.templates.deployment`）中命名的机密存在于发布命名空​​间中，但不存在于目标命名空间中。在目标命名空间中创建匹配的 Secret。 |
|已部署的代理服务器返回 `404` 或无法访问 |使用网关 API (`gateway.enabled: true`)，确认 `Gateway` 侦听器的 `allowedRoutes.namespaces` 允许来自目标命名空间的 `HTTPRoute` 资源。 |

## 另请参阅

* [Enable Agent Server hosting](/langsmith/enable-self-hosted-agent-server)
* [Create an Ingress for installations (Kubernetes)](/langsmith/self-host-ingress)
* [Self-hosted platform features](/langsmith/self-hosted-platform-features)
* [Control plane API](/langsmith/api-ref-control-plane)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-hosted-deployment-namespaces.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。