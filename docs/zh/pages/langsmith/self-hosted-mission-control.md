<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Mission Control | https://docs.langchain.com/langsmith/self-hosted-mission-control -->

# 任务控制

安装和使用 Mission Control，这是一个集群内控制台，用于在 Kubernetes 上安装、升级和监控自托管 LangSmith。

Mission Control 是一个集群内控制台，用于在 Kubernetes 上安装、监控、配置和操作 LangSmith。它在集群内部运行，默认使用 `kubectl port-forward` 访问，因此不需要入口。

要进行设置，您有两个选择：

* A [mode](#choose-a-mode)，它决定任务控制可以在集群中执行哪些操作。
* [install method](#choose-an-install-method)，这就是您将任务控制放在那里的方式。

## 选择一种模式

任务控制以三种模式之一运行：|模式|它有什么作用 |
| - | - |
| [Install](#install-langsmith-with-the-guided-install)（插件默认）|引导您完成安装LangSmith：许可证密钥、集群检查、一组简短的问题和部署。它会监视部署，直到 LangSmith 运行正常。安装后，它还处理许可证更改、升级和回滚。 |
| [Manage existing LangSmith](#manage-existing-langsmith) |对于已安装的 LangSmith，使用 Helm 或任何其他方式。阅读其运行状况、诊断和部署历史记录。一旦您[turn on deploy permissions](#turn-on-deploy-permissions)，还可以升级它，更改其许可证密钥，并部署配置更改。 |
| [Observability](#watch-langsmith-in-observability-mode) |适用于现有 Helm 安装的 LangSmith 的只读控制台：运行状况、诊断、飞行前检查、警报和见解。它没有对您的集群的写访问权限。 |

您可以在安装 Mission Control 时选择模式：带有插件的 `--mode install`、`--mode manage` 或 `--mode observability`，或者带有 Helm 的 `config.mode`。 Helm 路径将 `config.mode` 留空，其行为类似于管理现有 LangSmith。该模式是在安装时设置的，而不是通过控制台中的按钮设置的。要更改它，请重新安装 Mission Control：[uninstall it](#uninstall-mission-control)，然后使用新模式再次安装。

## 选择安装方法您可以使用 `kubectl langsmith` 插件或 Helm 安装 Mission Control。每种方法都支持每种模式，因此请选择适合您的组织批准集群更改的方式的方法：

|方法|最适合 |
| - | - |
| [kubectl plugin](#install-with-the-kubectl-plugin) |大多数顾客。一条命令即可安装 Mission Control 并在浏览器中将其打开。 |
| [Helm quick install](#quick-install) |可以运行经过审查的 shell 安装程序并更喜欢 Helm 的客户。 |
| [Helm manual install](#manual-install) |不允许安装程序脚本或需要审查每个 Kubernetes 命令的组织。 |

## 使用 kubectl 插件安装

`kubectl langsmith` 插件将 Mission Control 安装到您的集群中并在浏览器中打开它。在安装模式下，任务控制将引导您完成安装LangSmith，因此您无需自己编写`values.yaml`或运行`helm`。 Helm 仍然做底层的工作，你可以随时将发布交给 Helm。

＃＃＃ 要求* 一个 Kubernetes 集群和一个可以访问它的 kubeconfig。 Kubernetes 1.24 或更高版本。
* 创建安装所需内容的权限。该插件首先检查并告诉您到底缺少什么。如果缺少某些东西，也不会改变什么。
* LangSmith 许可证密钥，用于安装模式。
* macOS 或 Linux。在 Windows 上，使用 WSL2 或 Linux 跳线盒。
* 从集群到 Helm 存储库、Docker Hub（或您自己的注册表）和 `beacon.langchain.com` 的出站 HTTPS。

### 安装插件

使用 Homebrew 安装插件（macOS 和 Linux）：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
brew tap langchain-ai/tap
brew trust langchain-ai/tap
brew install --cask langchain-ai/tap/langsmith-mission-control
```

最新版本的 Homebrew 会拒绝来自您不信任的水龙头的木桶。旧版本没有 `brew trust` 命令，因此请跳过该行。木桶将 `kubectl-langsmith` 链接到 Homebrew 的 `bin` 目录，`kubectl` 可以在其中找到它。用`brew upgrade --cask langsmith-mission-control`升级，用`brew uninstall --cask langsmith-mission-control`删除。

或者从 [releases page](https://github.com/langchain-ai/homebrew-tap/releases) 下载您系统的存档并将其解压到您的 `PATH` 上。 `kubectl` 查找任何名为 `kubectl-langsmith` 的程序。例如，在 Apple Silicon Mac 上（对其他设备使用 `darwin_amd64`、`linux_amd64` 或 `linux_arm64`）：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -fsSL -O https://github.com/langchain-ai/homebrew-tap/releases/download/v2.0.0/kubectl-langsmith_darwin_arm64.tar.gz
tar xzf kubectl-langsmith_darwin_arm64.tar.gz
sudo mv kubectl-langsmith /usr/local/bin/
```

每个版本都包含一个校验和文件`kubectl-langsmith_<version>_checksums.txt`。使用 `sha256sum --check --ignore-missing` 检查下载，然后检查插件是否有效：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl langsmith version
```

### 安装任务控制

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl langsmith install --namespace langsmith
```该命令显示它将使用哪个集群和命名空间、检查权限并要求您确认。然后，它会创建命名空间，要求您选择控制台密码，安装 Mission Control，等待其准备就绪，并在控制台应答后在浏览器中将其打开。使用您选择的密码以 `admin` 身份登录。如果您在确认时回答“否”，它会询问要使用哪个命名空间，检查名称，然后重新启动该命名空间。不输入名称按 Enter 键即可取消。

使用控制台时让命令保持运行，因为它是与集群的连接。按 `Ctrl-C` 停止它，稍后使用 `kubectl langsmith console` 重新打开控制台。

在现有安装上再次运行 `install` 不会有任何改变。它会打开控制台或将您指向`kubectl langsmith upgrade`。

> [!注意]
>
> 集群运行一个任务控制，因为它创建集群范围的 ClusterRole 和 ClusterRoleBinding。如果您使用不同的 `--namespace` 再次运行 `install`，该插件会告诉您它的安装位置并且不会进行任何更改。控制台中的命名空间下拉列表在任何命名空间中显示 LangSmith。

### 安装标志|旗帜|意义|
| - | - |
| `-n`、`--namespace` |任务控制的命名空间（默认`langsmith`）。 |
| `--langsmith-namespace` | LangSmith 的命名空间（默认：与 `--namespace` 相同）。 |
| `--mode` | `install`（默认）、`manage`（管理现有LangSmith）或`observability`。 |
| `--release` |任务控制的 Helm 版本名称（默认为 `mission-control`）。 |
| `--registry` |您的映像注册表，用于任务控制的映像并在安装中预先填写。 |
| `--registry-username`、`--registry-password-stdin` |使用从标准输入读取的密码登录该注册表。 |
| `--username`、`--password-stdin` |控制台用户名（默认`admin`），并从标准输入读取控制台密码而不是询问。 |
| `--chart-version` |任务控制图版本（默认值：与此插件一起发布的版本）。 |
| `--chart-path` |从本地图表目录而不是已发布的图表安装。 |
| `--helm-repo` | Helm 存储库 URL（默认值：LangChain）。 |
| `--allow-rbac-escalation` |让 Mission Control 创建 ClusterRoles 来授予其不持有的权限，这是 LangSmith 部署所需要的。它仅在安装模式下生效，该模式打开集群范围的部署。使用`--mode manage`或`--mode observability`它不会改变任何东西。参见[Permissions reference](#permissions-reference)。 |
| `--port` |控制台的本地端口（默认 `3000`；`0` 选择一个空闲端口）。 || `--no-open` |打印地址而不是打开浏览器。 |
| `--timeout` |等待任务控制准备就绪的时间（默认 5 分钟）。 |
| `--dry-run` |展示会发生什么，但不会改变任何事情。 |
| `--upgrade` |更新现有的任务控制安装，与`kubectl langsmith upgrade`相同。 |
| `-y`、`--yes` |不要要求确认。 |
| `--kubeconfig`、`--context` |使用哪个集群。 |

## 使用 Helm 安装

两种 Helm 方法都安装相同的图表。已发布的`values.yaml`以默认模式启动任务控制，该模式与[Manage existing LangSmith](#manage-existing-langsmith)相同的控制台。它的部署权限已关闭 (`config.features.deploy: false`)，因此如果您希望控制台升级 LangSmith 或更改其许可证密钥，请将其设置为 `true`。要获得引导式安装，请在 `values.yaml` 中设置 `config.mode: install`，或使用 [kubectl plugin](#install-with-the-kubectl-plugin)。

Helm 路径的公共安装资产是：

* `install-script.sh`：一个安装程序，具有单独的 `prereqs`、`namespace`、`secret`、`values`、`install` 和 `forward` 步骤。
* `values.yaml`：仅端口转发安装的默认 Helm 值。

Mission Control 镜像发布到两个 Docker Hub 存储库：`langchain/mission-control-backend` 和 `langchain/mission-control-frontend`。最新的图像可以通过以下方式检查：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
docker pull langchain/mission-control-backend:latest
docker pull langchain/mission-control-frontend:latest
```

浏览器审核链接：

* `https://github.com/langchain-ai/helm/blob/main/charts/mission-control/install-script.sh`
* `https://github.com/langchain-ai/helm/blob/main/charts/mission-control/values.yaml`以下命令使用原始 GitHub URL，因此 `curl` 可以直接下载文件。如果您从不同的存储库或分支发布这些文件，请替换下面的原始基本 URL。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
MC_RAW_BASE=https://raw.githubusercontent.com/langchain-ai/helm/main/charts/mission-control
```

### 先决条件

|工具|最低版本 |安装示例 |
| - | - | - |
| `kubectl` | 1.24+ | `brew install kubectl` |
| `helm` | 3.x | `brew install helm` |
| `curl` |任何当前版本 |通常预装 |

您必须针对已安装或将要安装 LangSmith 的 Kubernetes 集群运行安装程序。在继续之前确认活动上下文：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl config current-context
```

安装程序身份需要创建任务控制命名空间资源和集群范围的 RBAC 的权限：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl auth can-i create clusterrole
kubectl auth can-i create clusterrolebinding
kubectl auth can-i create serviceaccount -n langsmith
kubectl auth can-i create deployment -n langsmith
kubectl auth can-i create secret -n langsmith
```

所有五个命令都应返回`yes`。有关授予任务控制的运行时权限，请参阅[Permissions reference](#permissions-reference)。

### 快速安装

运行这三个命令。前两个命令下载脚本和值文件，因此您可以在第三个命令运行任何内容之前查看这两个文件：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -fsSLO https://raw.githubusercontent.com/langchain-ai/helm/main/charts/mission-control/install-script.sh && chmod +x install-script.sh
curl -fsSL https://raw.githubusercontent.com/langchain-ai/helm/main/charts/mission-control/values.yaml -o values.yaml
./install-script.sh all -f values.yaml
```

`all`步骤：* 检查所需的工具和 RBAC。
* 创建`langsmith`命名空间。
* 提示输入任务控制用户名和密码。
* 将这些凭证存储在 `mission-control-auth` Kubernetes Secret 中。
* 如果尚不存在，则写入 `values.yaml`。
* 如果您没有从本地图表签出运行，则从公共 Helm 图表存储库安装。
* 安装带有 Helm 的任务控制。

RBAC 检查运行：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl auth can-i create clusterrole
kubectl auth can-i create clusterrolebinding
kubectl auth can-i create serviceaccount -n langsmith
kubectl auth can-i create deployment -n langsmith
kubectl auth can-i create secret -n langsmith
```

如果您的组织故意阻止 `kubectl auth can-i` 但 Helm 安装是通过另一个控制路径批准的，请运行：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
./install-script.sh all -f values.yaml --skip-rbac-check
```

#### 访问用户界面

安装完成后，启动本地端口转发：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
./install-script.sh forward
```

打开[http://localhost:3000](http://localhost:3000/)并使用您输入的用户名和密码登录。

#### 安装前编辑值

快速安装路径还会在运行安装程序之前下载`values.yaml`。如果您需要更改命名空间、资源、入口、功能标志或诊断持久性，请在第三个命令之前查看或编辑该文件。

常见编辑：|设置|何时更改 |
| - | - |
| `namespace` |将任务控制安装在 `langsmith` 以外的位置。还将 `-n <namespace>` 传递给脚本。 |
| `resources` |您的命名空间有 `ResourceQuota` 或者您的平台需要特定的请求/限制。 |
| `ingress.enabled` 和 `ingress.host` |您希望通过入口控制器而不是端口转发来公开任务控制。 |
| `config.mode` |你得到哪个控制台。将其留空或设置 `manage` 来管理现有 LangSmith，设置 `install` 进行指导安装，或设置 `observability` 进行只读控制台。 `install` 和 `manage` 需要 `config.auth.enabled: true`。要升级LangSmith或从空或`manage`模式更改其许可证密钥，还需设置`config.features.deploy: true`。 |
| `config.features.*` |您需要删除特定的写入权限或外部出口功能。 |
| `diagnostics.persistence.enabled` |您希望诊断包能够在 Pod 重新启动和 Helm 升级后继续存在。 |
| `backend.podSecurityContext` 和 `frontend.podSecurityContext` |您的平台要求容器作为特定的非根 UID 运行，例如 `1001`。 |

具有自定义命名空间的示例：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -fsSLO https://raw.githubusercontent.com/langchain-ai/helm/main/charts/mission-control/install-script.sh && chmod +x install-script.sh
curl -fsSL https://raw.githubusercontent.com/langchain-ai/helm/main/charts/mission-control/values.yaml -o values.yaml
./install-script.sh all -n mission-control -f values.yaml
```

#### 脚本命令参考

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
./install-script.sh prereqs
./install-script.sh namespace
./install-script.sh secret
./install-script.sh values
./install-script.sh install
./install-script.sh forward
./install-script.sh all
```

有用的标志：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
./install-script.sh all -n langsmith -f values.yaml
./install-script.sh all -u admin
printf '%s\n' 'your-password' | ./install-script.sh secret -u admin --password-stdin
./install-script.sh all -f values.yaml --skip-rbac-check
./install-script.sh install --chart-ref langchain/mission-control
./install-script.sh install --chart-path /path/to/mission-control
./install-script.sh forward --port 3001:3000
```

### 手动安装

当不允许安装程序脚本时使用此路径。这些步骤仅使用普通的 `kubectl`、`helm` 和 `curl` 命令。**1.添加 Helm 存储库并获取值文件**

添加 LangChain Helm 存储库：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
helm repo add langchain https://langchain-ai.github.io/helm
helm repo update langchain
```

下载客户价值文件：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -fsSL https://raw.githubusercontent.com/langchain-ai/helm/main/charts/mission-control/values.yaml -o values.yaml
```

安装前查看`values.yaml`。保留`config.auth.enabled: true`用于生产。

如果您的平台需要非根容器，Mission Control 可以作为 UID `1001` 运行。安装前将其添加到`values.yaml`：

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
backend:
  podSecurityContext:
    runAsNonRoot: true
    runAsUser: 1001
    runAsGroup: 1001
    fsGroup: 1001
  securityContext:
    allowPrivilegeEscalation: false
    capabilities:
      drop:
        - ALL
  extraEnv:
    - name: HOME
      value: /tmp
    - name: HELM_CACHE_HOME
      value: /tmp/.cache/helm
    - name: HELM_CONFIG_HOME
      value: /tmp/.config/helm
    - name: HELM_DATA_HOME
      value: /tmp/.local/share/helm

frontend:
  podSecurityContext:
    runAsNonRoot: true
    runAsUser: 1001
    runAsGroup: 1001
  securityContext:
    allowPrivilegeEscalation: false
    capabilities:
      drop:
        - ALL
```

**2.创建命名空间**

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl create namespace langsmith --dry-run=client -o yaml | kubectl apply -f -
```

**3.创建身份验证凭据 Secret**

凭证存储在 Kubernetes Secret 中。它们不是写给`values.yaml`的。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
read -r -p "Username: " MC_USER
read -r -s -p "Password: " MC_PASS; echo

kubectl create secret generic mission-control-auth \
  --namespace=langsmith \
  --from-literal=username="$MC_USER" \
  --from-literal=password="$MC_PASS" \
  --dry-run=client -o yaml | kubectl apply -f -
```

如果您跳过此步骤，任务控制将显示首次运行设置表单。 Helm 打印读取一次性设置令牌的命令：`kubectl get secret mission-control-setup-token -n langsmith -o jsonpath='{.data.token}' | base64 -d && echo`。

默认情况下，图表会生成会话签名密钥一次，在升级过程中保留它，并与每个后端副本共享。如果您在没有集群访问的情况下渲染图表，就像 `helm template` 和一些 GitOps 工具（例如 Argo CD）所做的那样，每个渲染都会创建一个新密钥并将所有人注销。在这种情况下，请在同一个 Secret 中包含您自己的签名密钥，并在 `values.yaml` 中设置 `config.auth.jwtSecretKey: jwtSecret`：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
JWT_SECRET="$(openssl rand -base64 32)"

kubectl create secret generic mission-control-auth \
  --namespace=langsmith \
  --from-literal=username="$MC_USER" \
  --from-literal=password="$MC_PASS" \
  --from-literal=jwtSecret="$JWT_SECRET" \
  --dry-run=client -o yaml | kubectl apply -f -
```

**4.使用 Helm 安装**

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
helm upgrade --install mission-control langchain/mission-control \
  --namespace langsmith \
  --create-namespace \
  --values values.yaml \
  --rollback-on-failure
```

等待两个工作负载准备就绪（后端作为 StatefulSet 运行，前端作为 Deployment 运行）：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl rollout status statefulset/mission-control-backend -n langsmith
kubectl rollout status deployment/mission-control-frontend -n langsmith
```您还可以直接检查 pod：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl get pods -n langsmith
```

**5.访问用户界面**

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl port-forward svc/mission-control-frontend 3000:3000 -n langsmith
```

打开 [http://localhost:3000](http://localhost:3000/) 并使用步骤 3 中的凭据登录。

## 使用任务控制

控制台提供的功能取决于您安装它的[mode](#choose-a-mode)。以下部分适用于您使用的安装方法。

### 使用引导安装安装LangSmith

在安装模式下（默认插件，或使用 Helm 的 `config.mode: install`），控制台将在 **Install** 上打开。您的进度保存在集群中，因此重新加载、关闭浏览器或重新启动将从您上次停下的地方继续。1. **选择一种模式。** 选择**安装LangSmith**继续。此处选择可观察性不会切换控制台：该模式是在安装 Mission Control 时设置的，因此该页面仅显示如何以只读方式重新安装它（请参阅[observability mode](#watch-langsmith-in-observability-mode)），并且不会进行任何更改。
2. **许可证密钥。** 该密钥存储在 Kubernetes Secret 中，并且仅显示为最后四个字符。控制台检查`beacon.langchain.com`是否可达。这并不能证明密钥是有效的。
3. **集群检查。** 这些检查 Kubernetes API 和版本、默认 StorageClass、足够的容量（16 vCPU 和 64 GB）、创建 LangSmith 资源的权限、可用的 LangSmith 命名空间以及您的注册表（如果您选择其中之一）。它们永远不会阻止你继续，并且在最后一步再次检查硬性要求。如果您更了解，例如测试集群小于建议的规模，请选择 **忽略这​​些警告并继续部署**。 LangSmith 可能无法安装或运行。如果您的节点自动缩放，容量检查可以计算：在大小计算器中输入集群可以增长到的最大数量（vCPU 和内存总数），并且当每个池设置它们时，Mission Control 还会读取 Karpenter NodePool 限制。然后检查通过并表示它依赖于集群添加节点，因此 Pod 在节点启动时等待`Pending`。
4. **配置。** 一组简短的问题。您必须提供管理员电子邮件、密码以及 S3、GCS 或 Azure 中的 Blob 存储桶。可选功能、外部数据库、单点登录和映像注册表都是开关。其他一切都使用默认值，并且为您生成所需的秘密LangSmith。
5. **审查并部署。** 摘要，生成的`values.yaml`（只读，隐藏秘密），并检查您指定的服务是否可以访问。然后部署。日志实时流式传输，控制台等待，直到 LangSmith 的每个部分都准备好。

如果出现问题，控制台会用简单的文字进行解释并提供合适的解决方案：重试、清理未完成的安装并重新开始，或打开诊断程序。> [!注意]
>
> 引导式安装支持 LangSmith 0.18 及更高版本，它们仅将跟踪存储在 SmithDB 中。在开始之前，请为 SmithDB（版本 18 或更高版本）提供专用的 Postgres 元存储、SmithDB 的存储桶以及 S3、GCS 或 Azure 中的 Blob 存储的存储桶。引导式安装需要 blob 存储，并且在未设置任何设置时不会回退到 LangSmith 图表部署的 RustFS。要管理或观看现有的 0.16 或 0.17 安装，请改用 [Manage existing LangSmith](#manage-existing-langsmith) 或 [observability mode](#watch-langsmith-in-observability-mode)。

Helm 价值观中没有秘密。 Mission Control 将凭证写入 LangSmith 命名空间中的 Kubernetes Secret，LangSmith 图表从那里读取它们。如果您稍后更改凭证或替换许可证密钥，Mission Control 会重写 Secret 并在下次部署或升级时重新启动 LangSmith 的工作负载。

### 管理现有LangSmith

如果已安装LangSmith，请在管理模式下安装 Mission Control：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl langsmith install --mode manage --namespace langsmith
```在 LangSmith 所在的命名空间中运行它。Mission Control 安装到该命名空间中并管理它在那里找到的 LangSmith。需要登录，因为控制台可以升级LangSmith并更改其许可证密钥。没有指导安装：您保留已有的配置和值。

使用 Helm，将 `config.mode: manage` 设置为 `values.yaml`。管理模式需要`config.auth.enabled: true`。

#### 开启部署权限

管理模式不会打开升级和许可证更改所需的部署权限 (`config.features.deploy`)。在您打开它们之前，**许可证和升级**页面上的升级或许可证更改将失败并出现 403 错误。

使用 Helm，将 `config.features.deploy: true` 设置在 `values.yaml` 和 `config.mode: manage` 中。如果您安装了该插件，请将其设置在 Mission Control 版本上：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
helm upgrade mission-control mission-control \
  --repo https://langchain-ai.github.io/helm \
  --version 2.0.0 \
  --namespace langsmith \
  --reuse-values \
  --set config.features.deploy=true
```

使用随安装的版本名称、命名空间和图表版本（`helm list --namespace langsmith` 显示图表版本）。 `kubectl langsmith upgrade` 保留设置，因为它重用了版本中已有的每个值。该标志授予 [Permissions reference](#feature-gated-permissions) 中`config.features.deploy` 下列出的写入权限。`config.features.deploy` 仅授予对命名空间资源的写访问权限。如果您的 LangSmith 版本包含集群范围的对象，例如 LangSmith 部署安装的 ClusterRoles 和 ClusterRoleBindings，Mission Control 将拒绝使用 `Rendered chart includes cluster-scoped resources` 进行升级，并且消息会命名每个对象。任务控制始终设置`operator.createCRDs: false`，因此操作员的 CRD 不是该检查的一部分。当部署开启且 CRD 丢失时，任务控制会自行安装 CRD，这需要 `deployClusterScopedResources`。如果没有它，操作员将无法启动，并且其日志显示为`no matches for apps.langchain.ai/v1alpha1`。您有两个选择：

* **建议：** 让集群管理员提前安装集群范围的对象：操作员的 CRD (`lgps.apps.langchain.ai`)、操作员的 RBAC 以及拒绝消息名称的任何其他对象。在 LangSmith 值中设置 `operator.rbac.create: false`，以便升级不会再次尝试创建 RBAC。
* **选择加入：** 设置 `config.features.deployClusterScopedResources: true`。操作员的 ClusterRole 也需要`config.features.allowRbacEscalation: true`。该标志在 ClusterRoles 上授予 `escalate` 和 `bind`，这使得 Mission Control 可以向自己授予任何权限，因此仅在交易可接受时才使用它。 `--allow-rbac-escalation` 插件标志未将其设置为管理模式，因此请使用 Helm 进行设置。

参见[Feature-gated permissions](#feature-gated-permissions)。

#### 使用许可证和升级**许可证和升级**页面的布局与安装模式相同，有两个选项卡：

* **许可证** 显示许可证密钥的保存位置以及管理人员，并且仅显示密钥的最后四个字符。它仅在没有其他方法可以管理它的情况下更改密钥。如果密钥位于普通的 Kubernetes Secret 中，Mission Control 会更新该 Secret 并重新启动读取它的 LangSmith 工作负载。如果 Helm 版本根据其值创建 Secret，Mission Control 将在其所在版本重新部署 LangSmith，仅更改密钥。如果 Argo CD、Flux、External Secrets、Sealed Secrets、Vault 或其他 Helm 版本管理该 Secret，则该密钥将显示为只读，并说明如何在管理它的位置更改它，因为此处所做的更改将被放回。
* **升级** 是版本列表、发行说明、部署历史记录和升级本身，如[Upgrade LangSmith and change its license](#upgrade-langsmith-and-change-its-license) 中所述。它适用于任何版本的现有安装，例如 0.16 版本。> [!注意]
>
> 如果 Helm 版本创建了 Secret，请在更改密钥之前确认其值中设置了 `config.apiKeySalt`。
>
> 通过任务控制更换许可证密钥仅更新 LangSmith 的工作负载。如果您的安装运行 [Agent Server hosting](/langsmith/enable-self-hosted-agent-server#enable-langsmith-deployment)，请在 LangSmith 重新启动后为每个现有代理服务器创建一个新修订版，以便它接收新密钥。参见[Propagate a replaced license key](/langsmith/deploy-with-control-plane#propagate-a-replaced-license-key)。

### 在可观察模式下观看 LangSmith

要查看 LangSmith 的现有 Helm 安装而不对其进行更改，请在可观察模式下安装 Mission Control。如果您还想升级LangSmith或更改其许可证密钥，请改用[Manage existing LangSmith](#manage-existing-langsmith)。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl langsmith install --mode observability --namespace langsmith
```

使用 Helm，设置`config.mode: observability`。可观测性模式支持 LangSmith 0.13 及更高版本。

### 升级LangSmith并更改其许可证

安装LangSmith后，侧栏中的**许可证和升级**页面可让您替换许可证密钥、升级LangSmith，并在升级失败后回滚到之前的工作版本。该页面处于安装模式和管理模式。在管理模式下，升级和许可证更改需要[deploy permissions](#turn-on-deploy-permissions)。可观察性模式是只读的，因此也无法更改。当您选择的版本比已安装的版本多于一个版本时，Mission Control 一次升级一行。例如，从 0.18 到 0.20，它首先经历最新的 0.19 版本。在进行任何更改之前，它会针对您的集群运行第一步的试运行，并显示将应用哪些内容以及将拒绝哪些内容，并且您仅在试运行通过后进行确认。它会在您确认之前显示每个步骤，在开始下一步之前等待LangSmith在每个步骤后保持健康，并在第一个问题处停止，将LangSmith留在最后一个有效的版本上。您可以在当前步骤之后停止。如果 Mission Control 中途重新启动，请再次询问目标版本，然后从 LangSmith 现在的位置继续。如果 LangSmith 本身拒绝某个步骤，例如进行升级前检查，则该步骤的日志会显示该消息，并且 LangSmith 保留在最后一个有效的版本上。

### 转向 Helm当 LangSmith 正常时，使用 **Helm** 选项卡将版本交给 Helm。然后，任务控制中心仅监视：其部署、采用、修复和保存控件关闭。您将获得一个没有秘密的值文件以及要运行的 `helm upgrade` 命令。该版本不断读取任务控制中心编写的秘密，因此普通的`helm upgrade`可以继续工作。

## 升级任务控制

升级 Mission Control 会更新控制台，而不是LangSmith。要升级LangSmith，请参阅[Upgrade LangSmith and change its license](#upgrade-langsmith-and-change-its-license)。使用与安装时相同的方法进行升级。

### 使用 kubectl 插件升级

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl langsmith upgrade
```

该命令保留控制台的模式、命名空间、注册表、登录名以及版本中的所有其他值。它永远不会安装新的控制台，也不会触及LangSmith。当发布更新的任务控制时，控制台还会显示通知，但它永远不会自行升级。

### 使用 Helm 升级从 2.0.0 之前的版本升级后，所有人都会退出一次，因为会话签名密钥现在是图表生成的随机密钥。如果您使用渲染时不读取集群的工具（例如 Argo CD）进行部署，请设置您自己的 `config.auth.jwtSecretKey`。现在，以带引号字符串形式编写的开关（例如 `"false"`）会被拒绝，并显示明确的消息，而不是被读取为 true。

下载最新的公共值文件，合并您需要的任何本地更改，然后运行：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
helm repo update langchain

helm upgrade --install mission-control langchain/mission-control \
  --namespace langsmith \
  --values values.yaml \
  --rollback-on-failure
```

如果您使用本地图表结账：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
helm upgrade --install mission-control . \
  --namespace langsmith \
  --values values.yaml \
  --rollback-on-failure
```

如果您使用快速脚本安装并将其保存在本地：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
./install-script.sh install -f values.yaml
```

## 卸载任务控制

卸载 Mission Control 将删除控制台并保留 LangSmith 及其数据。使用与安装相同的方法卸载。

### 使用 kubectl 插件卸载

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl langsmith uninstall --namespace langsmith
```

这将删除任务控制版本及其为自己创建的 Secrets。它保留 LangSmith、其所有数据和卷以及命名空间。它显示列表并首先询问。添加 `--keep-secrets` 以保留任务控制的秘密，以便重新安装从上次停止的地方继续。要同时删除 LangSmith，请运行 `helm uninstall langsmith -n <namespace>`。

### 使用 Helm 卸载

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
helm uninstall mission-control -n langsmith
```这将删除任务控制版本。它不会删除您的命名空间或不相关的 LangSmith 资源。

可选择清理任务控制中心拥有的秘密：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl delete secret -n langsmith \
  mission-control-auth \
  mission-control-draft \
  mission-control-deployed \
  mission-control-backup \
  mission-control-history \
  mission-control-alerts-config \
  mission-control-alerts-log \
  mission-control-alerts-key \
  mission-control-setup-token \
  mission-control-values-overrides \
  mission-control-install-state \
  mission-control-license \
  mission-control-install-config \
  --ignore-not-found
```

最后三个仅存在于安装模式下，并保存引导安装的进度、许可证密钥和答案。如果您打算重新安装任务控制并从上次停止的地方继续，请保留它们。

## 故障排除

下表列出了安装和运行 Mission Control 时的常见问题以及针对每个问题要检查的内容。|症状|检查什么 |
| - | - |
| `kubectl auth can-i ...` 返回 `no` |请求集群管理员授予安装时 RBAC 或为您运行安装。 |
|豆荚停留 `Pending` |使用`kubectl describe pod -n langsmith <pod>`检查命名空间`ResourceQuota`、节点容量和PVC/存储类事件。 |
|图像拉取错误 |确认集群可以在您的图表版本的标签处拉取 `langchain/mission-control-backend` 和 `langchain/mission-control-frontend`（图像遵循图表的 `appVersion`），或者从您自己的注册表（如果您设置了）。 |
| 0.18 升级停止，因为升级前的 pod 无法启动，`secret "langsmith-rustfs" not found` | LangSmith 0.18 将 blob 保留在捆绑的 RustFS 中，除非您配置 blob 存储，并且在升级之前运行的检查会读取该存储的凭证 Secret。该图表仅在检查后创建 Secret，因此从 0.17 升级后它还不存在。 LangSmith 保留最后一个有效的版本。在您的值中配置 blob 存储（`config.blobStorage`；0.18 需要它），或者首先创建 Secret，`kubectl create secret generic langsmith-rustfs -n <namespace> --from-literal=access_key=langsmith --from-literal=secret_key="$(openssl rand -hex 20)"`，在您的值中设置 `rustfs.existingSecretName: langsmith-rustfs`，然后重试。 |
| “无法到达任务控制后端” |后端可能需要一分钟才能启动。该页面重试约 90 秒，然后提供 **重试**。如果问题仍然存在，请检查 `kubectl get pods -n langsmith` 和后端 pod 的日志。 || LangSmith 升级停在一个步骤 |打开该步骤的日志。 LangSmith自己的升级前检查会打印他们拒绝的原因。 LangSmith 保留在最后一个有效的版本上，并且在启动失败的步骤后没有任何内容。如果日志显示 `last_successful_app_version` 标记丢失，则 LangSmith 尚未记录其运行的版本已成功启动，这是其升级检查在允许下一个版本行之前需要的。全新安装时可能会发生这种情况。重新启动平台后端 Pod (`kubectl rollout restart deploy/<release>-platform-backend -n <namespace>`)，等待推出，然后重试。 |
|登录失败 |确认 `mission-control-auth` 存在于同一命名空间中，并且具有 `username` 和 `password` 键。 |
|浏览器无法连接 |确认 port-forward 命令仍在运行，并且没有其他本地进程正在使用端口 `3000`。 |

## 权限参考

Helm 图表创建一个名为 `mission-control` 的 `ServiceAccount`、`ClusterRole` 和 `ClusterRoleBinding`。大多数权限是只读的。写动词是狭窄的并且由特征标志控制。安装或升级需要能够创建集群范围的 RBAC（`ClusterRole` 和 `ClusterRoleBinding`），通常是 `cluster-admin` 或自定义等效项。最广泛的运行时权限集仅在 `config.features.deploy: true` 时使用。该标志默认处于关闭状态。安装模式将其打开。管理模式和空的`config.mode`将其关闭，除非您设置它。

### 按模式划分的权限

`config.mode` 选择任务控制的运行方式。将其留空（Helm 的默认值），`config.features.*` 和 `config.strictReadOnly` 决定一切。该模式是图表设置，而不是按钮：任务控制无法扩大或缩小其自身的权限。| `config.mode` |控制台可以做什么 |权限|
| - | - | - |
| `""`（默认）|无论 `config.features.*` 能够实现什么 |如下所述|
| `manage` |管理现有的LangSmith。使用 `config.features.deploy: true`，还可以升级它、更改其许可证密钥并进行部署。需要登录 |与`""`相同：除非您设置，否则`config.features.deploy`将关闭 |
| `observability` |只读，同`config.strictReadOnly: true` |仅只读基础：在任何地方都不能创建、更新、修补或删除动词 |
| `install` |运行引导安装并管理版本。需要登录 | `features.deploy`、`features.deployClusterScopedResources`、`features.configSave` 强制开启。命名空间 Role 还允许它按名称（`mission-control-install-state`、`-license`、`-install-config`）更新和删除自己的 Secret，以及镜像拉取 Secret `langsmith-registry-pull` |

`install` 不能与 `strictReadOnly: true` 组合，`install` 和 `manage` 需要`config.auth.enabled: true`。否则图表将拒绝呈现。如果 LangSmith 与 Mission Control 位于不同的命名空间中，安装模式还会在那里创建相同的命名空间范围的 Role 和 RoleBinding，绑定到 Mission Control ServiceAccount。该命名空间必须已经存在。在管理模式下更改许可证密钥需要`config.features.deploy: true`，它允许更新 Secret 并修补 Deployments 和 StatefulSet，以便它们重新启动。无论权限允许什么，另一个工具管理的 Secret 永远不会被写入。

将版本交给 Helm 后，部署、采用、修复和保存功能将在控制台中关闭，并且无论 RBAC 允许什么，更改内容的路由都会返回 403。读书还是有作用的。

### 始终存在的只读权限

|资源组|资源 |动词|
| - | - | - |
|工作负载 | Pod、Pod/日志、部署、有状态集、副本集、守护进程集、作业、cronjobs |获取、列出、观看 |
|网络|服务、端点、入口、入口类 |获取、列出、观看 |
|存储|持久卷声明、存储类 |获取、列出、观看 |
|集群|节点、命名空间、事件、服务帐户、资源配额 |获取、列出、观看 |
|配置|配置映射，秘密|获取、列出 |
|指标| |metrics.k8s.io pod/节点 |获取、列出、观看 |
|角色控制 |角色、角色绑定、集群角色、集群角色绑定 |获取、列出、观看 || CRD 和扩展 |自定义资源定义、租赁、缩放对象、节点池 (Karpenter)、httproutes、虚拟服务、lgps |获取、列出、观看 |

### 功能门控权限

|功能标志|资源 |额外动词|
| - | - | - |
| `config.features.configSave` |秘密 (`mission-control-draft`) |创建、更新、删除 |
| `config.features.alerts` |秘密 (`mission-control-alerts-*`) |创建、更新、删除 |
| `config.features.fixIssue` |豆荚 |删除 |
| `config.features.allowRbacEscalation`（默认关闭）|集群角色 |升级、绑定（仅适用于 `deploy` 和 `deployClusterScopedResources`）|
| `config.features.adopt` |秘密、配置映射、服务帐户、部署、状态集 |补丁|
| `config.auth.enabled` |秘密（`mission-control-auth`，设置令牌），后端状态集 |创建、更新、删除、修补 |
| `config.features.valuesOverride` |秘密 (`mission-control-values-overrides`) |创建、更新、删除 |
| `config.features.deploy` |仅命名空间：工作负载、网络、角色、角色绑定、自定义资源、Helm 发布机密 |创建、更新、修补、删除 |
| `config.features.deployClusterScopedResources`（默认关闭；在安装模式下打开）|命名空间、集群角色、集群角色绑定、自定义资源定义 |创建（命名空间）；创建、更新、修补、删除（其他）。仅限`deploy` |LangSmith 部署安装一个 Operator，其 ClusterRole 授予对 Pod、服务、部署等的写入权限。 Kubernetes 只允许已经拥有这些权限或具有 `escalate` 和 `bind` 动词的人创建角色，因此默认情况下，包含该权限的部署会被拒绝，并显示“尝试授予当前未持有的 RBAC 权限”。 `kubectl langsmith install --allow-rbac-escalation`（或`config.features.allowRbacEscalation: true`）为任务控制提供了这两个动词。这让它可以创建任何 ClusterRole，这与能够授予自己任何权限相同，因此仅在可接受的情况下使用它。另一种方法不需要扩展：集群管理员安装操作员的 RBAC 一次，然后您在 LangSmith 值中设置 `operator.rbac.create: false`。

将`values.yaml`中的功能标志设置为`false`以删除相应的写入动词。禁用所有功能标志后，任务控制实际上是只读的，除了 `config.auth.enabled: true` 时的身份验证设置权限之外。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/self-hosted-mission-control.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。