<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Customize Agent Server autoscaling | https://docs.langchain.com/langsmith/self-hosted-autoscaling-overrides -->

# 自定义代理服务器自动缩放

在自托管 LangSmith 上启用自动缩放覆盖。为每个代理服务器部署设置 CPU 目标、CPU 限制以及扩展和缩减规则。

自动扩展会覆盖更改单个代理服务器部署在 [self-hosted](/langsmith/self-hosted) LangSmith 和 [Agent Server hosting](/langsmith/enable-self-hosted-agent-server) 上扩展的方式。对于每个部署，您可以更改 CPU 目标、关闭基于 CPU 的扩展或 CPU 限制，并设置 Horizo​​ntalPodAutoscaler (HPA) 规则来控制 API 服务器和队列工作线程扩展和缩减的速度。管理员启用该功能后，创建或编辑部署的用户可以在 UI 中或使用控制平面 API 设置覆盖。没有覆盖的部署使用操作员默认值。

> [!注意]
>
> 自动缩放覆盖在 [LangSmith Cloud](/langsmith/cloud)、[Hybrid](/langsmith/hybrid) 或 [BYOC](/langsmith/byoc) 上不可用。
>
> 此设置与 `uncappedResourcesEnabled` 分开，后者提高了 CPU 和内存大小上限，但不改变自动缩放行为。

> [!提示]
>
> 关闭覆盖后，操作员将使用其内置 CPU 目标（默认情况下为 CPU 限制的 50%）。参见[Data plane autoscaling](/langsmith/data-plane#autoscaling)。当覆盖启用时，此页面上的字段将替换这些默认值。

＃＃ 要求自动扩展覆盖需要代理服务器托管 (`config.deployment.enabled: true`) 和以下最低版本：

|组件|最低版本 |
| :- | :- |
| LangSmith 头盔图表 (`langsmith`) | 0.18.0 或更高版本。对于 v0.18 预览版，0.18.0-rc.43 或更高版本。这些图表包括 Operator 0.1.64 或更高版本。 |
| `langgraph-dataplane` 头盔图（仅限[additional data planes](#additional-data-planes)）| 0.2.27 或更高版本，侦听器图像设置为 0.18.14rc1 或更高版本。 |

Helm Chart 0.17 及更早版本不包含此功能。

## 启用该功能

默认情况下，自动缩放覆盖处于关闭状态。仅在控制平面 Helm 版本上启用该标志：

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
config:
  deployment:
    enabled: true
    scalingOverridesEnabled: true
```

这会在 `host-backend` 和其他 LangSmith 后端服务上设置 `ENABLE_LGP_SCALING_OVERRIDES=true`。当 `GET /api/v1/info` 返回 `instance_flags.lgp_scaling_overrides_enabled: true` 时，UI 显示自动缩放控件。

### 推荐升级顺序

打开标志之前升级组件：

**1.关闭旗帜后升级图表**

升级到[Requirements](#requirements)中的版本。保留`scalingOverridesEnabled: false`。

**2.等待推出**

等待 CRD、操作员、`host-backend` 和前端部署完成。

**3.启用覆盖**

设置`scalingOverridesEnabled: true`并再次升级。

如果 CRD 或操作员落后于控制平面 API，Kubernetes 会从 LangGraph 自定义资源中剥离新字段，或者操作员会忽略它们，直到版本对齐。### 附加数据平面

如果您使用 `langgraph-dataplane` 图运行 [additional data planes](/langsmith/enable-self-hosted-agent-server#configure-additional-data-planes)，则仅在控制平面上设置标志。 `langgraph-dataplane`图表没有这样的设置。

将每个附加数据平面升级到 `langgraph-dataplane` 0.2.27 或更高版本，并将其侦听器映像设置为 0.18.14rc1 或更高版本。图表 0.2.27 到 0.2.29 默认监听器 0.16.36 或 0.17.53，它们忽略覆盖字段：

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# langgraph-dataplane values
images:
  listenerImage:
    tag: "0.18.14rc1" # or the application version of your control plane
```

有关更多信息，请参阅[Listener version requirements](/langsmith/self-hosted-platform-features#listener-version-requirements)。

### 禁用该功能

要关闭该功能，请在控制平面 Helm 发布和升级上设置 `scalingOverridesEnabled: false`。

现有修订保留其覆盖。标志关闭后：

* **UI**：自动缩放控件被隐藏。您在 UI 中保存的下一个修订版本将删除覆盖，并且部署将返回到操作员默认值。
* **控制平面 API**：添加或更改覆盖值的请求返回`400`。对于哪些请求被拒绝，请参阅[API behavior](#api-behavior-and-example)。

要在标志仍处于打开状态时清除覆盖，请关闭 UI 中的 **自定义自动缩放** 并保存。使用 API，发送完整的 `resource_spec`，并将所有八个覆盖字段设置为 `null`。

## 在 UI 中配置覆盖

要在创建部署或新修订时自定义自动缩放：1. 打开容器资源部分并滚动到 **自动缩放（可选）**。
2. 打开**自定义自动缩放**。
3. 配置 **API 服务器** 和 **队列** 选项卡：
   * **CPU**：切换 **CPU 缩放**，设置 **CPU 目标**（当 CPU 缩放打开时），并切换 **设置 CPU 限制**。关闭**设置 CPU 限制**会禁用并清除上面资源部分中匹配的 CPU 限制字段。
   * **放大**和**缩小**：设置**稳定窗口**、**当限制不一致时**，以及**限制**下至少一行（**单位**、**金额**和**时间窗口**）。
4. 或者，选择 **使用默认值填充空字段**，以使用内置运算符默认值填充每个空字段（`50%` CPU 目标；按比例增加 `0` 秒、`Max`、`100%` 每 `15` 秒；按比例缩小 `900` 秒、`Min`、 `10%` 每 `120` 秒）。

当**自定义自动缩放**启用时，必须先填写两个选项卡上的每个必填字段，然后才能提交。该表单将所有八个覆盖字段一起发送，或者在自定义关闭时忽略所有这些字段。

## 字段参考

八个缩放覆盖字段存在于 `source_config.resource_spec` (v2) 和 `container_spec` (v1) 上：|领域 |描述 |
| :- | :- |
| `cpu_scaling_enabled` / `queue_cpu_scaling_enabled` |必需的布尔值。当`false`时，删除该组件的CPU触发器。如果没有其他触发器，操作员将删除自动缩放器并将当前副本计数保持在配置的最小/最大范围内。在启用了 KEDA 的队列上，队列深度触发器保持活动状态。 |
| `cpu_target_percent` / `queue_cpu_target_percent` |从 `1` 到 `100` 的整数。当匹配`*_cpu_scaling_enabled`为`true`时为必填项，为`false`时必须为`null`（或省略）。设置限制时 CPU 限制的百分比，或无限制时 CPU 请求的百分比。覆盖运算符默认值（`50%`，或`LS_AUTOSCALING_CPU_TARGET_PERCENT_OF_LIMIT`，如果设置）。 |
| `cpu_limit_enabled` / `queue_cpu_limit_enabled` |必需的布尔值。当 `false` 时，运算符会忽略该容器的 `limits.cpu` 并将 CPU 目标应用于 CPU 请求。匹配的 `cpu_limit` 或 `queue_cpu_limit` 字段必须是 `null` （或省略）。 |
| `autoscaling_behavior` / `queue_autoscaling_behavior` |同时具有 `scale_up` 和 `scale_down` 规则的必需对象（`stabilization_window_seconds`、`select_policy` 以及 `policies` 中的至少一个条目）。覆盖运算符的默认缩小行为和任何运算符范围的`--autoscaling-scale-down-stabilization-seconds`标志。 |

队列字段是独立的，不会继承控制平面 API 中的 API 服务器值。明确设置双方。`autoscaling_behavior`和`queue_autoscaling_behavior`的验证规则：

* **`stabilization_window_seconds`**：从`0`到`3600`（一小时）的整数。
* **`select_policy`**：`"Max"`、`"Min"` 或 `"Disabled"` 之一。
* **`policies`**：策略对象的非空列表，每个策略对象都有`type`（`"Pods"`或`"Percent"`）、`value`（`1`到`1000`）和`period_seconds`（`1`到`1800`）。
* **未知密钥**：被 API 拒绝（包括 Kubernetes HPA `tolerance`）。

## API 行为和示例

[control plane API](/langsmith/api-ref-control-plane) 将这些规则应用于覆盖字段：

* **全有或全无**：如果将任何覆盖字段设置为非空值，请按照 [field reference](#field-reference) 中的说明设置所有八个字段。不完整的请求返回 `400` 以及缺失或无效字段的列表。
* **功能关闭**：`POST /v2/deployments` 和 `POST /v2/deployments/{deployment_id}/revisions` 拒绝任何非空覆盖字段。 `PATCH /v2/deployments/{deployment_id}` 拒绝与存储值不同的覆盖值。两者都返回 `400` (`Scaling overrides (...) are not enabled on this control plane`)。 `PATCH` 仍然可以重新发送未更改的存储值，或者将所有八个字段设置为 `null` 以清除它们。
* **`PATCH` 替换整个 `resource_spec`**：您忽略的字段重置为默认值，包括 Redis 和 PostgreSQL 大小调整、`volumes`、`volume_mounts`、`sidecars` 和 `service_account_name`。欲了解更多信息，请参阅[Resource spec](/langsmith/api-ref-control-plane#resource-spec)。

要使用 `PATCH` 添加覆盖到现有部署：1. 调用`GET /v2/deployments/{deployment_id}`并从响应中复制`source_config.resource_spec`。
2. 将八个覆盖字段添加到该对象。保留所有其他字段。
3. 将完整对象作为`PATCH /v2/deployments/{deployment_id}`中的`source_config.resource_spec`发送。

以下示例仅显示八个覆盖字段，而不是完整的`resource_spec`。它将 API 服务器 CPU 目标设置为 80%，并关闭 CPU 扩展和队列工作线程的 CPU 限制。 KEDA 队列深度扩展保持活动状态。因为`queue_cpu_limit_enabled`是`false`，所以在完整的`resource_spec`中也将`queue_cpu_limit`设置为`null`。

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "cpu_scaling_enabled": true,
  "cpu_target_percent": 80,
  "cpu_limit_enabled": true,
  "autoscaling_behavior": {
    "scale_up": {
      "stabilization_window_seconds": 0,
      "select_policy": "Max",
      "policies": [
        { "type": "Percent", "value": 100, "period_seconds": 15 }
      ]
    },
    "scale_down": {
      "stabilization_window_seconds": 1800,
      "select_policy": "Min",
      "policies": [
        { "type": "Percent", "value": 10, "period_seconds": 120 }
      ]
    }
  },
  "queue_cpu_scaling_enabled": false,
  "queue_cpu_target_percent": null,
  "queue_cpu_limit_enabled": false,
  "queue_autoscaling_behavior": {
    "scale_up": {
      "stabilization_window_seconds": 0,
      "select_policy": "Max",
      "policies": [
        { "type": "Percent", "value": 100, "period_seconds": 15 }
      ]
    },
    "scale_down": {
      "stabilization_window_seconds": 300,
      "select_policy": "Min",
      "policies": [
        { "type": "Percent", "value": 10, "period_seconds": 120 }
      ]
    }
  }
}
```

## 检查集群策略

部署命名空间中的 Kubernetes 策略可以阻止某些覆盖。在禁用 CPU 限制之前，或者在关闭队列工作线程的 CPU 扩展并单独依赖队列深度扩展之前，请检查它们：|集群政策|影响 |
| :- | :- |
| `ResourceQuota` 设置 `limits.cpu` | Kubernetes 拒绝没有 CPU 限制的 Pod (`must specify limits.cpu`)。将 `cpu_limit_enabled` 或 `queue_cpu_limit_enabled` 设置为 `false` 会阻止新的 Pod，并且修订会在 `DEPLOYING` 或 `QUEUED` 中停止。 |
| `LimitRange` 具有默认 CPU 限制 |准入将命名空间默认限制添加到任何没有限制的容器。即使 `cpu_limit_enabled` 是 `false`，容器也会保持 CPU 限制。 |
| `NetworkPolicy` 阻塞 `keda` 命名空间 | KEDA 无法通过端口 `5432` 访问部署的 PostgreSQL 来读取队列深度。 `ScaledObject` 报告 `KEDAScalerFailed`，并且队列工作线程停止扩展队列深度。 API 服务器 CPU 扩展仍然有效。要修复此问题，请允许从 TCP 端口 `5432` 上的 `keda` 命名空间进入。 |

如果您安装了[reference Terraform modules](/langsmith/self-host-terraform)，请检查以下策略：

* **GCP**：`langsmith-default` NetworkPolicy 仅允许来自 LangSmith 和 Envoy Gateway 命名空间的流量，因此它会阻止 KEDA。在端口 `5432` 上为`keda`命名空间添加入口规则。
* **Azure**：v0.17.54 之前的模块创建一个设置 CPU 限制的 `ResourceQuota` 和一个具有默认限制的 `LimitRange`。 v0.17.59 之前的模块不允许 KEDA 到达端口 `5432`。升级模块，或对集群进行相同的更改。## 故障排除

|症状|可能的原因 |
| :- | :- |
| UI 中没有自动缩放控件 | `scalingOverridesEnabled` 是 `false`，或者安装是 LangSmith 云、混合或 BYOC。等待`/api/v1/info`加载，然后再打开修订模式。 |
| `400` 保存 |功能已关闭，未设置所有八个覆盖字段，设置了`cpu_limit`，而`cpu_limit_enabled`为`false`，或设置了`cpu_target_percent`，而`cpu_scaling_enabled`为`false`。 |
|覆盖已保存但没有效果 | Operator 早于 `0.1.64`，LangGraph CRD 已过时，或者数据平面侦听器映像早于 `0.18.14rc1`。 |
|禁用 CPU 限制后修订永远不会完成 |设置 `limits.cpu` 的命名空间 `ResourceQuota` 拒绝创建 pod。检查部署 Pod 的 Kubernetes 事件。参见[Check cluster policies](#check-cluster-policies)。 |
|队列伸缩失败或`ScaledObject`报告`KEDAScalerFailed` | KEDA 无法通过端口 `5432` 到达 PostgreSQL，通常是因为 `NetworkPolicy`。参见[Check cluster policies](#check-cluster-policies)。 |

## 验证

针对您的控制平面命名空间运行这些命令以确认该标志处于活动状态：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# Find the host-backend Deployment (usually <helm-release>-langsmith-host-backend)
kubectl get deploy -n <namespace> | grep host-backend

# Confirm the environment variable on the control plane
kubectl exec -n <namespace> deploy/<helm-release>-langsmith-host-backend -- printenv ENABLE_LGP_SCALING_OVERRIDES

# Confirm the flag the UI reads (/api/v1/info is unauthenticated unless FF_INFO_ENDPOINT_AUTH_REQUIRED is set)
curl -sS https://<host>/api/v1/info | jq '.instance_flags.lgp_scaling_overrides_enabled'
```

## 另请参阅

* [Enable Agent Server hosting](/langsmith/enable-self-hosted-agent-server)
* [Configure Agent Server for scale](/langsmith/agent-server-scale)
* [Self-hosted platform features](/langsmith/self-hosted-platform-features)
* [Control plane API](/langsmith/api-ref-control-plane#resource-spec)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-hosted-autoscaling-overrides.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。