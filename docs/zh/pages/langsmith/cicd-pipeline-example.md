<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Implement a CI/CD pipeline using LangSmith Agent Server and Evaluation | https://docs.langchain.com/langsmith/cicd-pipeline-example -->

# 使用LangSmith代理服务器和评估实现 CI/CD 管道

本指南演示了如何为LangSmith代理服务器中部署的AI代理应用程序实现全面的CI/CD管道。在此示例中，您将使用 [LangGraph](/oss/python/langgraph/overview) 开源框架来编排和构建代理，使用 [LangSmith](/langsmith/observability) 来进行可观察性和评估。该管道基于[cicd-pipeline-example repository](https://github.com/langchain-ai/cicd-pipeline-example)。

## 概述

CI/CD 管道提供：

* **自动化测试**：单元、集成和端到端测试。
* **离线评估**：使用[AgentEvals](/oss/python/langchain/test/evals)、[OpenEvals](/langsmith/openevals#setup)和[LangSmith](/langsmith/observability)进行性能评估。
* **预览和生产部署**：使用控制平面 API 进行自动暂存和质量控制的生产版本。
* **监控**：持续评估和警报。

## 管道架构

CI/CD 管道由几个关键组件组成，这些组件协同工作以确保代码质量和可靠的部署：

```mermaid theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
graph TD
    A1[Code or Graph Change] --> B1[Trigger CI Pipeline]
    A2[Prompt Commit in PromptHub] --> B1
    A3[Online Evaluation Alert] --> B1
    A4[PR Opened] --> B1

    subgraph "Testing"
        B1 --> C1[Run Unit Tests]
        B1 --> C2[Run Integration Tests]
        B1 --> C3[Run End to End Tests]
        B1 --> C4[Run Offline Evaluations]

        C4 --> D1[Evaluate with OpenEvals or AgentEvals]
        C4 --> D2[Assertions: Hard and Soft]

        C1 --> E1[Run LangGraph Dev Server Test]
        C2 --> E1
        C3 --> E1
        D1 --> E1
        D2 --> E1
    end

    E1 --> F1[Push to Staging Deployment - Deploy to LangSmith as Development Type]

    F1 --> G1[Run Online Evaluations on Live Data]
    G1 --> H1[Attach Scores to Traces]

    H1 --> I1[If Quality Below Threshold]
    I1 --> J1[Send to Annotation Queue]
    I1 --> J2[Trigger Alert via Webhook]
    I1 --> J3[Push Trace to Golden Dataset]

    F1 --> K1[Promote to Production if All Pass - Deploy to LangSmith Production]

    J2 --> L1[Slack or PagerDuty Notification]

    subgraph Manual Review
        J1 --> M1[Human Labeling]
        M1 --> J3
    end

    classDef trigger fill:#F6FFDB,stroke:#6E8900,stroke-width:2px,color:#2E3900
    classDef process fill:#E5F4FF,stroke:#006DDD,stroke-width:2px,color:#030710
    classDef decision fill:#FDF3FF,stroke:#7E65AE,stroke-width:2px,color:#504B5F
    classDef output fill:#EBD0F0,stroke:#885270,stroke-width:2px,color:#441E33
    classDef alert fill:#F8E8E6,stroke:#B27D75,stroke-width:2px,color:#634643
    classDef neutral fill:#F2FAFF,stroke:#40668D,stroke-width:2px,color:#2F4B68

    class A1,A2,A3,A4 trigger
    class B1,C1,C2,C3,C4,D1,D2,E1 process
    class H1,I1 decision
    class F1,G1,K1 output
    class J2,L1 alert
    class J1,J3,M1 neutral
```

### 触发源

您可以通过多种方式触发此管道，无论是在开发过程中还是在您的应用程序已经上线时。管道可以通过以下方式触发：* **代码更改**：推送到主/开发分支，您可以在其中修改LangGraph架构、尝试不同的模型、更新代理逻辑或进行任何代码改进。
* **PromptHub 更新**：对存储在 LangSmith PromptHub 中的提示模板进行更改 - 每当有新的提示提交时，系统都会触发 Webhook 来运行管道。
* **在线评估警报**：来自实时代理服务器的性能下降通知
* **LangSmith 跟踪 webhooks**：基于跟踪分析和性能指标的自动触发器。
* **手动触发**：手动启动管道以进行测试或紧急部署。

### 测试层

与传统软件相比，测试人工智能代理应用程序还需要评估响应质量，因此测试工作流程的每个部分非常重要。该管道实现了多个测试层：1. **单元测试**：单个节点和实用功能测试。
2. **集成测试**：组件交互测试。
3. **端到端测试**：完整的图形执行测试。
4. **离线评估**：真实场景的性能评估，包括端到端评估、单步评估、代理轨迹分析和多轮模拟。
5. **LangGraph 开发服务器测试**：使用 [langgraph-cli](/langsmith/cli) 工具启动（在 GitHub Action 内）本地服务器来运行 LangGraph 代理。这会轮询 `/ok` 服务器 API 端点，直到它可用并持续 30 秒，之后抛出错误。

## GitHub 操作工作流程

CI/CD 管道使用 GitHub Actions 以及 [Control Plane API](/langsmith/api-ref-control-plane) 和 [LangSmith API](/langsmith/smith-api-ref) 来自动化部署。帮助程序脚本管理 API 交互和部署：[https://github.com/langchain-ai/cicd-pipeline-example/blob/main/.github/scripts/langgraph_api.py](https://github.com/langchain-ai/cicd-pipeline-example/blob/main/.github/scripts/langgraph_api.py)。

工作流程包括：

* **新代理部署**：当打开新的 PR 并测试通过时，将使用 [Control Plane API](/langsmith/api-ref-control-plane) 创建新的预览代理服务器。这使您可以在升级到生产环境之前在暂存环境中测试代理。* **代理部署修订版**：当找到具有相同 ID 的现有代理服务器，或者 PR 合并到 main 时，就会发生修订。在合并到主服务器的情况下，预览代理服务器将被删除，并创建生产代理服务器。这可确保对代理的任何更新都正确部署并集成到生产基础设施中。

  ![Agent Deployment Revision Workflow](https://mintcdn.com/langchain-5e9cc07a/-UAx6PdOIJpPyTy2/langsmith/images/cicd-new-lgp-revision.png?fit=max\&auto=format\&n=-UAx6PdOIJpPyTy2\&q=85\&s=3ef7d51a322b8b5e2f9c2c70579fcc97)

* **测试和评估工作流程**：除了更传统的测试阶段（单元测试、集成测试、端到端测试等）之外，管道还包括[offline evaluations](/langsmith/evaluation-concepts#offline-evaluations)和[Agent dev server testing](/langsmith/local-dev-testing)，因为您想测试代理的质量。这些评估使用真实场景和数据对代理的性能进行全面评估。

  ![Test with Results Workflow](https://mintcdn.com/langchain-5e9cc07a/MrTet_AXQVddxOlO/langsmith/images/cicd-test-with-results.png?fit=max\&auto=format\&n=MrTet_AXQVddxOlO\&q=85\&s=477c3f5ec3d9bb9dfc354b9a57860636)

  > [手风琴] 最终反应评估
  >
  > 根据预期结果评估代理的最终输出。这是最常见的评估类型，用于检查代理的最终响应是否符合质量标准并正确回答用户的问题。> [手风琴] 单步评估
  >
  > 测试 LangGraph 工作流程中的各个步骤或节点。这使您可以单独验证代理逻辑的特定组件，确保每个步骤在测试整个管道之前正确运行。

  > [手风琴] 智能体轨迹评估
  >
  > 分析代理在图表中所采取的完整路径，包括所有中间步骤和决策点。这有助于识别代理工作流程中的瓶颈、不必要的步骤或次优路由。它还评估您的代理是否以正确的顺序或在正确的时间调用了正确的工具。

  > [手风琴] 多轮评估
  >
  > 测试代理在多个交互中维护上下文的对话流。这对于处理后续问题、澄清或与用户进行扩展对话的代理至关重要。

  有关具体测试方法，请参阅[LangGraph testing documentation](/oss/python/langgraph/test)，有关离线评估的全面概述，请参阅[evaluation approaches guide](/langsmith/evaluation-approaches)。

### 先决条件

在设置 CI/CD 管道之前，请确保您拥有：* 人工智能代理应用程序（在本例中使用[LangGraph](/oss/python/langgraph/overview)构建）
*一个[LangSmith account](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-cicd-pipeline-example)
* 部署代理和检索实验结果需要[LangSmith API key](/langsmith/create-account-api-key)
* 在存储库机密中配置的特定于项目的环境变量（例如，LLM 模型 API 密钥、向量存储凭据、数据库连接）

> [!注意]
>
> 虽然此示例使用 GitHub，但 CI/CD 管道可与其他 Git 托管平台（包括 GitLab、Bitbucket 等）配合使用。

## 部署选项

LangSmith支持多种部署方式，具体取决于您的[LangSmith instance is hosted](/langsmith/platform-setup)：

* **云LangSmith**：直接 GitHub 集成。
* **自托管/混合**：基于容器注册表的部署。

部署流程从修改代理实现开始。您的项目中至少必须有一个 [⟦T7⟧](/langsmith/application-structure) 和依赖文件（`requirements.txt` 或 `pyproject.toml`）。使用 `langgraph dev` CLI 工具检查错误 - 修复任何错误；否则部署到LangSmith代理服务器时部署成功。

```mermaid actions={false} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
graph TD
    A[Agent Implementation] --> B[langgraph.json + dependencies]
    B --> C[Test Locally with langgraph dev]
    C --> D{Errors?}
    D -->|Yes| E[Fix Issues]
    E --> C
    D -->|No| F[Choose LangSmith Instance]

    F --> G[Cloud LangSmith]
    F --> H[Self-Hosted/Hybrid LangSmith]

    subgraph "Cloud LangSmith"
        G --> I[Method 1: Connect GitHub Repo in UI]
        G --> J[Method 2: Control Plane API with GitHub Repo]
        I --> K[Deploy via LangSmith UI]
        J --> L[Deploy via Control Plane API]
    end

    subgraph "Self-Hosted/Hybrid LangSmith"
        H --> S[Build Docker Image langgraph build]
        S --> T[Push to Container Registry]
        T --> U{Deploy via?}
        U -->|UI| V[Specify Image URI in UI]
        U -->|API| W[Use Control Plane API]
        V --> X[Deploy via LangSmith UI]
        W --> Y[Deploy via Control Plane API]
    end

    K --> AA[Agent Ready for Use]
    L --> AA
    X --> AA
    Y --> AA

    AA --> BB{Connect via?}
    BB -->|LangGraph SDK| CC[Use LangGraph SDK]
    BB -->|RemoteGraph| DD[Use RemoteGraph]
    BB -->|REST API| EE[Use REST API]
    BB -->|LangGraph Studio UI| FF[Use LangGraph Studio UI]

    classDef trigger fill:#F6FFDB,stroke:#6E8900,stroke-width:2px,color:#2E3900
    classDef process fill:#E5F4FF,stroke:#006DDD,stroke-width:2px,color:#030710
    classDef decision fill:#FDF3FF,stroke:#7E65AE,stroke-width:2px,color:#504B5F
    classDef output fill:#EBD0F0,stroke:#885270,stroke-width:2px,color:#441E33

    class A trigger
    class B,C process
    class D,U,BB decision
    class E process
    class F decision
    class G,H process
    class I,J,S,T process
    class K,L,V,W process
    class X,Y,AA output
    class CC,DD,EE,FF output
```

### 手动部署的先决条件

在部署代理之前，请确保您拥有：1. **LangGraph 图**：您的代理实现（例如，`./agents/simple_text2sql.py:agent`）。
2. **依赖项**：`requirements.txt` 或 `pyproject.toml` 以及所有必需的包。
3. **配置**：`langgraph.json`文件指定：
   * 代理图的路径
   * 依赖位置
   * 环境变量
   * Python版本

示例`langgraph.json`：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
    "graphs": {
        "simple_text2sql": "./agents/simple_text2sql.py:agent"
    },
    "env": ".env",
    "python_version": "3.11",
    "dependencies": ["."],
    "image_distro": "wolfi"
}
```

### 本地开发和测试

![Studio CLI Interface](https://mintcdn.com/langchain-5e9cc07a/-UAx6PdOIJpPyTy2/langsmith/images/cicd-studio-cli.png?fit=max\&auto=format\&n=-UAx6PdOIJpPyTy2\&q=85\&s=425460d3401221ab441e21fc706c9cf1)

首先，使用 [Studio](/langsmith/studio) 在本地测试您的代理：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# Start local development server with Studio
langgraph dev
```

这将：

* 使用 Studio 启动本地服务器。
* 允许您可视化图表并与之交互。
* 在部署之前验证您的代理是否正常工作。

> [!注意]
>
> 如果您的代理在本地运行没有任何错误，则意味着部署到 LangSmith 可能会成功。此本地测试有助于在尝试部署之前捕获配置问题、依赖性问题和代理逻辑错误。

更多详情请参阅[LangGraph CLI documentation](/langsmith/cli#dev)。

### 方法 1：LangSmith 代理服务器 UI

使用 LangSmith 代理服务器 UI 部署代理：

1. 前往您的[LangSmith dashboard](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-cicd-pipeline-example)。
2. 导航到 **代理服务器** 部分。
3. 单击右上角的 **+ 代理服务器** 按钮。
4. 从下拉菜单中选择包含 LangGraph 代理的 GitHub 存储库。

**支持的部署：*** **Cloud LangSmith**：直接 GitHub 与下拉菜单集成
* **自托管/混合 LangSmith**：在图像路径字段中指定您的图像 URI（例如，`docker.io/username/my-agent:latest`）

> [!注意]
>
> **好处：**
>
> * 简单的基于UI的部署
> * 与您的 GitHub 存储库（云）直接集成
> * 无需手动 Docker 镜像管理（云）

### 方法2：控制平面API

使用控制平面 API 进行部署，针对每种部署类型采用不同的方法：

**对于云LangSmith：**

* 使用控制平面 API 通过指向 GitHub 存储库来创建部署
* 云部署无需构建 Docker 镜像

**对于自托管/混合LangSmith：**

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# Build Docker image
langgraph build -t my-agent:latest

# Push to your container registry
docker push my-agent:latest
```

您可以推送到您的部署环境有权访问的任何容器注册表（Docker Hub、AWS ECR、Azure ACR、Google GCR 等）。

**支持的部署：**

* **云LangSmith**：使用控制平面 API 从 GitHub 存储库创建部署
* **自托管/混合LangSmith**：使用控制平面 API 从容器注册表创建部署

更多详情请参阅[LangGraph CLI build documentation](/langsmith/cli#build)。

### 连接到您部署的代理* **[LangGraph SDK](/langsmith/langgraph-python-sdk)**：使用LangGraph SDK 进行编程集成。
* **[RemoteGraph](/langsmith/use-remote-graph)**：使用 RemoteGraph 进行远程图连接（以在其他图中使用您的图）。
* **[REST API](/langsmith/server-api-ref)**：与部署的代理使用基于 HTTP 的交互。
* **[Studio](/langsmith/studio)**：访问可视化界面进行测试和调试。

### 环境配置

#### 数据库和缓存配置

默认情况下，代理服务器托管为您提供 PostgreSQL 和 Redis 实例。要使用外部服务，请在新代理服务器或修订版中设置以下环境变量：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# Set environment variables for external services
export POSTGRES_URI_CUSTOM="postgresql://user:pass@host:5432/db"
export REDIS_URI_CUSTOM="redis://host:6379/0"
```

更多详情请参阅[environment variables documentation](/langsmith/env-var-self-hosted)。

## 故障排除

### 错误的 API 端点

如果您遇到连接问题，请验证您是否为 LangSmith 实例使用正确的终端节点格式。有两种不同的 API 具有不同的端点：

#### LangSmith API（痕迹、摄取等）

对于 LangSmith API 操作（跟踪、评估、数据集）：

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
        `https://api.smith.langchain.com`
      </td>
    </tr>

    <tr>
      <td>GCP 欧盟</td><td>
        `https://eu.api.smith.langchain.com`
      </td>
    </tr>

    <tr>
      <td>GCP 亚太地区</td>

      <td>
        `https://apac.api.smith.langchain.com`
      </td>
    </tr>

    <tr>
      <td>AWS 美国</td>

      <td>
        `https://aws.api.smith.langchain.com`
      </td>
    </tr>

    <tr><td>Azure US</td>
    <td>`https://azure.api.smith.langchain.com`</td></tr>
  </tbody>
</table>

对于自托管 LangSmith 实例，请使用 `http(s)://<langsmith-url>/api`，其中 `<langsmith-url>` 是您的自托管实例 URL。

> [!注意]
>
> 如果您在 `LANGSMITH_ENDPOINT` 环境变量中设置端点，请使用 API URL，例如 `https://api.smith.langchain.com` 或 `http(s)://<langsmith-url>/api`（如果是自托管）。

#### 控制平面 API（代理服务器部署）

对于控制平面操作（代理服务器部署和修订）：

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
    </tr>

    <tr>
      <td>AWS 美国</td>

      <td>
        `https://aws.api.host.langchain.com`
      </td>
    </tr><tr><td>Azure US</td>
    <td>`https://azure.api.host.langchain.com`</td></tr>
  </tbody>
</table>

对于自托管 LangSmith 实例，请使用 `http(s)://<langsmith-url>/api-host`，其中 `<langsmith-url>` 是您的自托管实例 URL。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/cicd-pipeline-example.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。