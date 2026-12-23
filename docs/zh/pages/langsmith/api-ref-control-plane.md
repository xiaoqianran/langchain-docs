<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Control plane API reference for Agent Server hosting | https://docs.langchain.com/langsmith/api-ref-control-plane -->

# 用于代理服务器托管的控制平面 API 参考

使用 LangSmith 控制平面 API 以编程方式创建、管理和自动化代理服务器部署。

控制平面 API 管理[Agent Server hosting](/langsmith/deploy-overview)。通过控制平面 API，您可以以编程方式创建、管理和自动化您的 [Agent Server](/langsmith/agent-server) 部署，例如，作为自定义 CI/CD 工作流程的一部分。

浏览侧边栏 **控制平面 API** 部分中的完整 API 参考，或参阅端点组：

* [Integrations (v1)](/api-reference/integrations-v1/list-github-integrations)：GitHub 集成和存储库列表
* [Deployments (v2)](/api-reference/deployments-v2)：创建、管理和更新代理服务器部署
* [Listeners (v2)](/api-reference/listeners-v2)：自托管企业组织的监听器资源
* [Auth Service (v2)](/api-reference/auth-service-v2)：OAuth 提供者配置和身份验证流程

## 主持人

云数据区域的控制平面托管：

<table>
  <thead>
    <tr>
      <th>LangSmith地区</th>

      <th>
        网址
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>GCP 美国</td>

      <td>
        `https://api.host.langchain.com`
      </td>
    </tr>

    <tr>
      <td>GCP 欧盟</td>

      <td>
        `https://eu.api.host.langchain.com`
      </td>
    </tr>

    <tr>
      <td>GCP 亚太地区</td>

      <td>
        `https://apac.api.host.langchain.com`
      </td>
    </tr><tr>
      <td>AWS 美国</td>

      <td>
        `https://aws.api.host.langchain.com`
      </td>
    </tr>

    <tr><td>Azure US</td>
    <td>`https://azure.api.host.langchain.com`</td></tr>
  </tbody>
</table>

**注意**：LangSmith 的自托管部署将为控制平面提供一个自定义主机。控制平面API可以通过路径`/api-host`访问。例如，`http(s)://<host>/api-host/v2/deployments`。更多详情请参见[the self-host usage guide](/langsmith/self-host-usage#configuring-the-application-you-want-to-use-with-langsmith)。

## 身份验证

要使用控制平面 API 进行身份验证，请将 `X-Api-Key` 标头设置为有效的 LangSmith API 密钥，并将 `X-Tenant-Id` 标头设置为要定位的有效工作区 ID。

`curl` 命令示例：

```shell theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl --request GET \
  --url http://localhost:8124/v2/deployments \
  --header 'X-Api-Key: LANGSMITH_API_KEY'
  --header 'X-Tenant-Id': WORKSPACE_ID'
```

## 版本控制

每个端点路径都以版本为前缀（例如`v1`、`v2`）。

## 快速开始

1. 调用`POST /v2/deployments`创建部署。响应正文包含部署 ID (`id`) 和最新（也是第一个）修订版的 ID (`latest_revision_id`)。
2. 调用`GET /v2/deployments/{deployment_id}`检索部署。将 URL 中的 `deployment_id` 设置为步骤 1 中的部署 ID (`id`)。
3. 通过调用 `GET /v2/deployments/{deployment_id}/revisions/{latest_revision_id}` 轮询修订版 `status`，直到 `status` 为 `DEPLOYED`。
4. 调用`PATCH /v2/deployments/{deployment_id}`更新部署。

## 资源规范`resource_spec` 对象设置部署的 API 服务器、队列工作线程、Redis 和 PostgreSQL 的 CPU、内存和副本计数。 [Deployments (v2)](/api-reference/deployments-v2)参考文献中的字段描述列出了每个字段。以下行为适用于跨领域：

* **`PATCH` 替换整个对象**：包含 `resource_spec` 的 `PATCH` 替换存储的 `resource_spec` 并且不与其合并。您省略的字段将回退到部署类型的默认值，而不是之前的值。每个 `PATCH` 发送完整的 `resource_spec`。
* **默认限制为请求的 2 倍**：如果您设置 CPU 或内存请求并忽略其限制，则限制默认为请求的 2 倍。 Redis 内存限制是例外：`redis_memory_limit_mb` 默认为 `redis_memory_mb`。对于自托管 [autoscaling overrides](/langsmith/self-hosted-autoscaling-overrides)，将 `cpu_limit_enabled` 或 `queue_cpu_limit_enabled` 设置为 `false` 会忽略匹配的 CPU 限制。在自托管数据平面上，CPU 限制还设置[autoscaling target](/langsmith/data-plane#autoscaling)；如果没有 CPU 限制，目标将使用 CPU 请求。
* **CPU 值四舍五入到小数点后 1 位**：舍入使用浮点运算，因此某些值会向下舍入。例如，`0.25` 存储为 `0.2`。* **Redis 内存有自己的范围**：`redis_memory_mb` 和 `redis_memory_limit_mb` 接受 512 到 16384（128 的倍数）。API 在验证器中强制执行此范围，因此它不会出现在 OpenAPI 架构中。

对于自托管部署，数据平面中的侦听器使用其自己版本的规则再次验证`resource_spec`。返回 `200` 的 `PATCH` 仍然可能在旧侦听器上部署时失败。参见[Listener version requirements](/langsmith/self-hosted-platform-features#listener-version-requirements)。

要将持久存储（例如 Amazon EFS）挂载到自托管部署的 Pod 中，请在 `resource_spec` 中设置 `volumes` 和 `volume_mounts`。欲了解更多信息，请参阅[Volumes](/langsmith/self-hosted-platform-features#volumes)。

对于使用捆绑 Operator 的完全自托管安装，请使用 `extra_manifests` 定义每个部署的 `ServiceAccount` 和 `SecretProviderClass` 资源。有关要求和设置，请参阅[Per-deployment identities](/langsmith/self-hosted-deployment-identities)。此字段在支持的 BYOC 数据平面上也可用。参见[Add per-deployment identities and SecretProviderClasses](/langsmith/byoc-namespaces-identities#add-per-deployment-identities-and-secretproviderclasses)。

在配置了允许的命名空间的自托管安装和 BYOC 数据平面上，调用 `GET /v2/deployments/namespaces` 列出它们。创建部署时设置`source_config.k8s_namespace`。远程侦听器和缩放至零部署不支持此设置。版本要求和设置请参见[Deployment namespaces](/langsmith/self-hosted-deployment-namespaces)。

## 秘密`secrets` 列表包含部署的所有环境变量，无论是否秘密。每个创建修订的 `PATCH /v2/deployments/{deployment_id}` 或 `POST /v2/deployments/{deployment_id}/revisions` 请求都会按如下方式处理列表：

* **保留 `secrets` 保留当前值**：新版本保留部署现在拥有的每个环境变量。空列表的行为方式相同。要仅部署新映像，请发送 `source_revision_config.image_uri`，而不发送 `secrets`。
* **发送 `secrets` 替换整个集合**：列表不会与存储的值合并。新版本删除了您遗漏的所有变量。要更改一个变量，请发送完整列表。
* **`***` 保留存储的秘密值**： `secret` 值在未经许可的情况下对调用者读取为 `***`。发回 `***` 保留存储的值。

如果您的 CI 管道在每次重新部署时重新发送完整的部署规范，请删除 `secrets` 和 `resource_spec`，除非您打算更改它们。

在自托管安装中，新版本还会获取替换的安装许可证密钥。参见[Propagate a replaced license key](/langsmith/deploy-with-control-plane#propagate-a-replaced-license-key)。

## 示例代码

下面是示例 Python 代码，演示如何编排控制平面 API 来创建部署、更新部署和删除部署。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import os
import time

import requests
from dotenv import load_dotenv


load_dotenv()

# required environment variables
CONTROL_PLANE_HOST = os.getenv("CONTROL_PLANE_HOST")
LANGSMITH_API_KEY = os.getenv("LANGSMITH_API_KEY")
WORKSPACE_ID = os.getenv("WORKSPACE_ID")
INTEGRATION_ID = os.getenv("INTEGRATION_ID")
MAX_WAIT_TIME = 1800  # 30 mins


def get_headers() -> dict:
    """Return common headers for requests to the control plane API."""
    return {
        "X-Api-Key": LANGSMITH_API_KEY,
        "X-Tenant-Id": WORKSPACE_ID,
    }


def create_deployment() -> str:
    """Create deployment. Return deployment ID."""
    headers = get_headers()
    headers["Content-Type"] = "application/json"

    deployment_name = "my_deployment"

    request_body = {
        "name": deployment_name,
        "source": "github",
        "source_config": {
            "integration_id": INTEGRATION_ID,
            "repo_url": "https://github.com/langchain-ai/langgraph-example",
            "deployment_type": "serverless",
            "build_on_push": False,
            "custom_url": None,
            "resource_spec": None,
        },
        "source_revision_config": {
            "repo_ref": "main",
            "langgraph_config_path": "langgraph.json",
            "image_uri": None,
        },
        "secrets": [
            {
                "name": "OPENAI_API_KEY",
                "value": "test_openai_api_key",
            },
            {
                "name": "ANTHROPIC_API_KEY",
                "value": "test_anthropic_api_key",
            },
            {
                "name": "TAVILY_API_KEY",
                "value": "test_tavily_api_key",
            },
        ],
    }

    response = requests.post(
        url=f"{CONTROL_PLANE_HOST}/v2/deployments",
        headers=headers,
        json=request_body,
    )

    if response.status_code != 201:
        raise Exception(f"Failed to create deployment: {response.text}")

    deployment_id = response.json()["id"]
    print(f"Created deployment {deployment_name} ({deployment_id})")
    return deployment_id


def get_deployment(deployment_id: str) -> dict:
    """Get deployment."""
    response = requests.get(
        url=f"{CONTROL_PLANE_HOST}/v2/deployments/{deployment_id}",
        headers=get_headers(),
    )

    if response.status_code != 200:
        raise Exception(f"Failed to get deployment ID {deployment_id}: {response.text}")

    return response.json()


def list_revisions(deployment_id: str) -> list[dict]:
    """List revisions.

    Return list is sorted by created_at in descending order (latest first).
    """
    response = requests.get(
        url=f"{CONTROL_PLANE_HOST}/v2/deployments/{deployment_id}/revisions",
        headers=get_headers(),
    )

    if response.status_code != 200:
        raise Exception(
            f"Failed to list revisions for deployment ID {deployment_id}: {response.text}"
        )

    return response.json()


def get_revision(
    deployment_id: str,
    revision_id: str,
) -> dict:
    """Get revision."""
    response = requests.get(
        url=f"{CONTROL_PLANE_HOST}/v2/deployments/{deployment_id}/revisions/{revision_id}",
        headers=get_headers(),
    )

    if response.status_code != 200:
        raise Exception(f"Failed to get revision ID {revision_id}: {response.text}")

    return response.json()


def patch_deployment(deployment_id: str) -> None:
    """Patch deployment."""
    headers = get_headers()
    headers["Content-Type"] = "application/json"

    # This creates a new revision because source_revision_config is included
    response = requests.patch(
        url=f"{CONTROL_PLANE_HOST}/v2/deployments/{deployment_id}",
        headers=headers,
        json={
            "source_config": {
                "build_on_push": True,
            },
            "source_revision_config": {
                "repo_ref": "main",
                "langgraph_config_path": "langgraph.json",
            },
        },
    )

    if response.status_code != 200:
        raise Exception(f"Failed to patch deployment: {response.text}")

    print(f"Patched deployment ID {deployment_id}")


def wait_for_deployment(deployment_id: str, revision_id: str) -> None:
    """Wait for revision status to be DEPLOYED."""
    start_time = time.time()
    revision, status = None, None
    while time.time() - start_time < MAX_WAIT_TIME:
        revision = get_revision(deployment_id, revision_id)
        status = revision["status"]
        if status == "DEPLOYED":
            break
        elif "FAILED" in status:
            raise Exception(f"Revision ID {revision_id} failed: {revision}")

        print(f"Waiting for revision ID {revision_id} to be DEPLOYED...")
        time.sleep(60)

    if status != "DEPLOYED":
        raise Exception(
            f"Timeout waiting for revision ID {revision_id} to be DEPLOYED: {revision}"
        )


def delete_deployment(deployment_id: str) -> None:
    """Delete deployment."""
    response = requests.delete(
        url=f"{CONTROL_PLANE_HOST}/v2/deployments/{deployment_id}",
        headers=get_headers(),
    )

    if response.status_code != 204:
        raise Exception(
            f"Failed to delete deployment ID {deployment_id}: {response.text}"
        )

    print(f"Deployment ID {deployment_id} deleted")


if __name__ == "__main__":
    # create deployment and get the latest revision
    deployment_id = create_deployment()
    revisions = list_revisions(deployment_id)
    latest_revision = revisions["resources"][0]
    latest_revision_id = latest_revision["id"]

    # wait for latest revision to be DEPLOYED
    wait_for_deployment(deployment_id, latest_revision_id)

    # patch the deployment and get the latest revision
    patch_deployment(deployment_id)
    revisions = list_revisions(deployment_id)
    latest_revision = revisions["resources"][0]
    latest_revision_id = latest_revision["id"]

    # wait for latest revision to be DEPLOYED
    wait_for_deployment(deployment_id, latest_revision_id)

    # delete the deployment
    delete_deployment(deployment_id)
```

***[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/api-ref-control-plane.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。