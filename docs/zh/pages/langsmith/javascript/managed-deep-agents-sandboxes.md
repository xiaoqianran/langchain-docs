<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Add a sandbox to Managed Deep Agents | https://docs.langchain.com/langsmith/javascript/managed-deep-agents-sandboxes -->

# 将沙箱添加到托管Deep Agents

为托管深度代理配置隔离的文件系统和 shell。

沙箱为托管深度代理提供了一个隔离的文件系统和 shell，用于处理文件、运行代码和执行命令。

> [!注意]
>
> 托管 Deep Agents 位于 [LangSmith Cloud](/langsmith/cloud) 和 [Bring Your Own Cloud (BYOC)](/langsmith/byoc) 上的 [beta](/langsmith/release-stages)。使用托管 Deep Agents CLI 和 SDK v0.10 或更高版本进行 BYOC。

将沙箱声明放在`sandbox/`下。要配置快照，请添加 `sandbox/setup.sh` 或 [build from ⟦T16⟧](#build-from-a-dockerfile)。仅使用这些文件之一。

```text theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
my-agent/
  agent.ts
  sandbox/
    index.ts
    setup.sh   # optional
```

完整的项目布局，请参阅[Project structure](/langsmith/javascript/managed-deep-agents-project-structure)。

## 配置沙箱

当代理需要写入文件、运行代码或执行 shell 命令时，请使用沙箱。

`mda init` 搭建沙箱声明。托管 Deep Agents 仅在 `sandbox/` 目录存在时启用沙箱。

`mda init` 不会创建 `setup.sh`。如果快照要安装包、克隆树或以其他方式更改映像，请自行添加该文件。

托管 Deep Agents 为此后端使用 [LangSmith Sandboxes](/langsmith/sandboxes)。重用是线程范围的。一旦线程绑定到沙箱，托管Deep Agents就不会替换它。如果从外部删除或替换该沙箱，则后续沙箱操作将失败并显示 `SandboxMissingError`。为新工作区启动新线程。使用 `defineSandbox` 声明沙箱：

```ts sandbox/index.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { defineSandbox } from "managed-deepagents";

export const sandbox = defineSandbox({
  idleTtlSeconds: 600,
  defaultTimeout: 600,
});
```

|选项 |默认 |描述 |
| - | - | - |
| `idleTtlSeconds` | `600` |沙箱及其内容被删除之前不活动的秒数。删除是不可恢复的。 |
| `defaultTimeout` | `600` |每个命令允许的秒数。 |

## 每次运行的解析选项

沙箱解析器从当前运行的运行时选择创建选项和代理配置。当运行共享编译图但需要不同的沙箱资源时使用它。

> [!注意]
>
> 沙盒`resolve`需要`managed-deepagents>=0.10.7`。

托管 Deep Agents 在运行的第一次沙箱使用时调用 `resolve`，包括其第一次模型调用以确定是否提供 `execute`。它缓存该运行的结果，而不是在编译的图中。模式和状态检查不调用解析器。沙箱本身仅在操作需要时打开。

此示例在运行上下文设置 `large` 时添加资源。否则，它保留声明的选项。在代理的 [context schema](/langsmith/javascript/managed-deep-agents-agent-definition#select-configuration-per-run) 中声明 `large`。

```ts sandbox/index.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { defineSandbox } from "managed-deepagents";

export const sandbox = defineSandbox({
  idleTtlSeconds: 600,
  defaultTimeout: 600,
  resolve: (runtime) =>
    runtime.executionRuntime?.context?.large
      ? defineSandbox({ vCpus: 8, memBytes: 16 * 1024 ** 3 })
      : defineSandbox(),
});
```

解析器接收与[agent factory](/langsmith/javascript/managed-deep-agents-agent-definition#select-configuration-per-run)相同的运行时，包括当前运行上下文和通道。它必须是同步的。返回沙箱定义，而不是普通选项对象。返回 `null` 以禁用该运行的沙箱。在声明 `defineSandbox` 上设置 `defaultTimeout` 和 `apiKey`，而不是返回的定义。返回的 `proxyConfig` 替换声明的代理配置，而不是合并其规则。

其他返回的选项会覆盖按键声明的选项。返回的定义不能声明另一个 `resolve` 或将用户拥有的连接引用添加到其代理。将这些引用保留在外部声明中。当解析器禁用沙箱时，模型没有`execute`工具，并且文件系统操作使用运行状态。

创建选项不会调整线程的现有沙箱大小或替换线程的现有沙箱。当稍后运行选择不同的资源时，托管 Deep Agents 会重用现有沙箱并记录警告。启动一个新线程以使用新的创建选项。更改坐骑会选择单独的沙箱绑定。

当项目具有`sandbox/setup.sh`时，返回的烘焙基数必须与声明的基数匹配。省略烘焙底料以使用烘焙配方快照。不同的基础会导致运行失败，而不是跳过安装脚本。

## 配置沙箱代理沙箱代理将标头注入匹配的出站请求并控制沙箱可以到达的目的地。代理在沙箱外部运行，因此沙箱代码可以调用经过身份验证的 API，而无需处理凭据。

例如，要从沙箱调用 OpenAI API，请将 `OPENAI_API_KEY` 存储在 LangSmith 工作区密钥中并配置此代理规则：

```ts sandbox/index.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { defineSandbox } from "managed-deepagents";

export const sandbox = defineSandbox({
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

有关配置选项和网络限制，请参阅[Sandbox auth proxy](/langsmith/sandbox-auth-proxy)。

### 在代理标头中使用连接

在沙箱中使用[Connections](/langsmith/javascript/managed-deep-agents-connections)来验证CLI命令和API请求。

例如，要以当前用户身份从沙箱调用 GitHub API，请先创建 `github` 连接，然后配置代理：

```ts sandbox/index.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { bearer, connections, defineSandbox } from "managed-deepagents";

const github = connections.get("github", { type: "user" });

export const sandbox = defineSandbox({
  proxyConfig: {
    rules: [
      {
        name: "github-api",
        match_hosts: ["api.github.com"],
        headers: [{ name: "Authorization", value: bearer(github) }],
      },
    ],
    access_control: { allow_list: ["api.github.com"] },
  },
});
```

使用连接引用作为标头值，或使用 `bearer(ref)` 或 `basic(username, ref)` 对其进行格式化。对于连接值，省略标头的 `type`。托管 Deep Agents 将其设置为 `opaque`。

## 配置快照如果 `sandbox/setup.sh` 存在，`mda deploy` 和 `mda dev` 运行脚本一次并将生成的环境保存为快照。该运行的修改（例如克隆的存储库和安装的包）会保留在快照中。新线程克隆该快照而不是运行`setup.sh`。快照将被重复使用，直到 `setup.sh` 发生变化，此时它会被重建。

该脚本使用 `bash -e` 运行。非零退出会使快照和部署或`mda dev`会话失败。 LangSmith 不会将实时部署更新到失败的快照。任何先前成功的快照都将继续提供服务。

```bash sandbox/setup.sh theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
#!/usr/bin/env bash
set -euo pipefail

apt-get update && apt-get install -y jq
mkdir -p /workspace
```

当 `setup.sh` 运行时，向前部署的项目 `.env` 值可用作环境变量，例如用于克隆私有存储库的令牌。克隆快照的线程沙箱不会继承这些变量。 `setup.sh` 运行时不要将机密写入文件系统；磁盘上的任何内容都是每个线程映像的一部分。

编辑 `setup.sh` 并重新部署不会擦除活动线程上的 `/workspace`。这些盒子保存着他们已有的文件。新线程克隆新快照。

## 从 Dockerfile 构建`sandbox/Dockerfile` 构建新线程沙箱使用的快照。当您需要 Docker 构建步骤或将文件复制到映像中时，请使用它而不是 `setup.sh`。

> [!注意]
>
> 沙盒 Dockerfile 构建和私有 `FROM` 映像需要托管 Deep Agents CLI v0.10.7 或更高版本。使用`managed-deepagents>=0.10.7`进行以下声明。

保留沙箱声明并添加 Dockerfile：

```dockerfile sandbox/Dockerfile theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
FROM python:3.12-slim
RUN apt-get update && apt-get install -y jq
RUN mkdir -p /workspace
```

运行 `mda deploy` 或 `mda dev` 来构建配方。托管 Deep Agents 将 `sandbox/` 构建上下文上传到临时 LangSmith 构建器，构建映像并捕获快照。您不需要本地 Docker 守护程序或注册表来发布构建的映像。

Dockerfile 是整个配方。它不能与 `sandbox/setup.sh` 或显式快照或 Docker 镜像烘焙库共存。将设置命令放在`RUN`指令中，并用`FROM`选择底座。

### 准备构建上下文

`COPY` 和 `ADD` 路径是相对于 `sandbox/` 的，而不是项目根目录。将所有需要的文件放在该目录下。* **忽略文件**：使用 `sandbox/.dockerignore` 从上传和配方摘要中排除文件。如果存在，`sandbox/Dockerfile.dockerignore` 优先。
* **环境文件**：托管 Deep Agents 不上传 `.env` 文件和选定的环境文件。不要将其他机密放入构建上下文或 Dockerfile 中。
* **上传大小**：上下文文件内容的默认限制为 200 MiB。设置 `MDA_SANDBOX_MAX_UPLOAD_MB` 以更改整个 MiB 中的限制。
* **文件系统容量**：如果在 Python 中设置 `fs_capacity_bytes` 或在 TypeScript 中设置 `fsCapacityBytes`，请使用整数文字或顶级常量。这会调整构建快照的大小。

更改包含文件的内容、路径或可执行位会更改配方摘要并触发重建。未更改的配方会重用其快照。重新部署不会替换已绑定到现有线程的沙箱。

### 拉取私有基础镜像

`registry` 声明可验证私有 `FROM` 镜像的拉取。在 Dockerfile 中设置基数，而不是在沙箱声明中：

```dockerfile sandbox/Dockerfile theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
FROM ghcr.io/acme/agent-base:1
RUN mkdir -p /workspace
```

```ts sandbox/index.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { defineSandbox } from "managed-deepagents";

export const sandbox = defineSandbox({
  registry: {
    url: "ghcr.io",
    username: "octocat",
    passwordEnv: "GHCR_TOKEN",
  },
});
```将`GHCR_TOKEN`放入项目`.env`或流程环境中。托管 Deep Agents 将凭证发送到临时构建器的 Docker 配置，而不是作为构建参数或命令行值。它在构建后删除构建器。该凭据不是导出映像的一部分，也不是转发到正在运行的代理服务器的一部分。 Dockerfile 构建不会创建部署拥有的主机注册表。

## 选择烘焙底料

在没有烘焙基础的情况下，LangSmith的默认沙箱模板是起点。要从其他内容开始，请准确设置其中之一：

|选项 |使用 |
| - | - |
| `snapshotName` | LangSmith 快照名称。允许使用标签。 |
| `snapshotId` | LangSmith 快照 ID。 |
| `dockerImage` |发布的 Docker 镜像。 |

```ts sandbox/index.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { defineSandbox } from "managed-deepagents";

export const sandbox = defineSandbox({
  idleTtlSeconds: 600,
  dockerImage: "python:3.12-slim",
});
```

对于私有图像，请传递图像和`registry`。托管 Deep Agents 在烘焙时创建或更新部署拥有的主机注册表。仅编译变量名；凭证值不会进入构建或快照。

在`passwordEnv`中命名密码：

```ts sandbox/index.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { defineSandbox } from "managed-deepagents";

export const sandbox = defineSandbox({
  dockerImage: "ghcr.io/acme/agent-base:1",
  registry: {
    url: "ghcr.io",
    username: "octocat",
    passwordEnv: "GHCR_TOKEN",
  },
});
```

将`GHCR_TOKEN`放入项目`.env`或流程环境中。烘焙后，托管Deep Agents 不会将该值转发到正在运行的代理服务器。

## 代理如何使用沙箱该代理使用内置文件系统工具，例如[⟦T89⟧](/oss/javascript/deepagents/tools#built-in-harness-tools)、[⟦T90⟧](/oss/javascript/deepagents/tools#built-in-harness-tools)、[⟦T91⟧](/oss/javascript/deepagents/tools#built-in-harness-tools)、[⟦T92⟧](/oss/javascript/deepagents/tools#built-in-harness-tools)、[⟦T93⟧](/oss/javascript/deepagents/tools#built-in-harness-tools)、[⟦T94⟧](/oss/javascript/deepagents/tools#built-in-harness-tools)和[⟦T95⟧](/oss/javascript/deepagents/tools#built-in-harness-tools)，并使用[⟦T96⟧](/oss/javascript/deepagents/tools#built-in-harness-tools)运行shell命令。使用[instructions](/langsmith/javascript/managed-deep-agents-instructions)指定代理应该在哪里工作以及不能修改什么。

## 从代码中读取和写入沙箱文件

[Authored tools](/langsmith/javascript/managed-deep-agents-tools)和[middleware](/langsmith/javascript/managed-deep-agents-middleware)通过`runtime.backend`到达沙箱文件系统。当您自己的代码需要文件时使用它，而不是提示代理为您获取文件。

> [!注意]
>
> `runtime.backend` 需要 `managed-deepagents>=0.8.0`。

注释 `runtime` 参数以接收类型表面：

```ts tools/report.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { tool } from "langchain";
import type { ManagedDeepAgentRuntime } from "managed-deepagents";
import { z } from "zod";

export const writeReport = tool(
  async ({ summary }, runtime: ManagedDeepAgentRuntime) => {
    if (!runtime.backend) {
      throw new Error("write_report requires a sandbox");
    }
    const result = await runtime.backend.write("/workspace/report.txt", summary);
    if (result.error) {
      throw new Error(result.error);
    }
    return "/workspace/report.txt";
  },
  {
    name: "write_report",
    description: "Write a summary to the sandbox and return its path.",
    schema: z.object({
      summary: z.string().describe("Report body to store."),
    }),
  },
);
```

每个操作都绑定到处理当前运行的线程的沙箱，因此读取 `/workspace/report.txt` 的两个线程会看到自己的副本。后端会延迟解析，并且从不接触后端的工具永远不会提供沙箱。

### 可用操作|方法|目的|
| - | - |
| `ls(path)` |列出一个目录。 |
| `read(filePath, offset, limit)` |读取文本，默认2000行。 |
| `readRaw(filePath)` |读取没有行格式的文件。 |
| `write(filePath, content)` |写入文本，替换任何现有文件。 |
| `edit(filePath, oldString, newString, replaceAll)` |就地替换子字符串。 |
| `delete(filePath)` |删除一个文件。 |
| `grep(pattern, path, glob, maxCount)` |搜索文件内容。 |
| `glob(pattern, path)` |匹配路径。 |
| `execute(command)` |运行外壳命令。 |
| `uploadFiles(files)` |从`[path, content]`对中写入`Uint8Array`内容。 |
| `downloadFiles(paths)` |将每条路径读取为`Uint8Array`。 |

每个方法都会返回一个承诺。

参数和返回类型来自 Deep Agents 后端合约。参见[Backends](/oss/javascript/deepagents/backends)。

### 传输二进制文件

`upload_files` 和 `download_files` 移动原始字节，因此它们适合图像、档案以及文本操作可能损坏的任何其他文件。下载返回每个请求路径的字节：

```ts tools/checksum.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createHash } from "node:crypto";

import { tool } from "langchain";
import type { ManagedDeepAgentRuntime } from "managed-deepagents";
import { z } from "zod";

export const checksumFile = tool(
  async ({ filePath }, runtime: ManagedDeepAgentRuntime) => {
    if (!runtime.backend) {
      throw new Error("checksum_file requires a sandbox");
    }
    const [result] = await runtime.backend.downloadFiles([filePath]);
    if (result.error || !result.content) {
      throw new Error(result.error ?? "file_not_found");
    }
    return createHash("sha256").update(result.content).digest("hex");
  },
  {
    name: "checksum_file",
    description: "Return the SHA-256 checksum of a sandbox file.",
    schema: z.object({
      filePath: z.string().describe("Absolute path inside the sandbox."),
    }),
  },
);
```

上传采用路径和内容对，每个文件一对：

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const [uploaded] = await runtime.backend.uploadFiles([
  ["/workspace/logo.png", payload],
]);
if (uploaded.error) {
  throw new Error(uploaded.error);
}
```

每个结果都带有`path`和`error`，下载还带有`content`。失败时，`error`为`file_not_found`、`permission_denied`、`is_directory`或`invalid_path`之一，并且下载的`content`为空。检查`error`而不是假设传输成功。

### 限制`runtime.backend` 仅涵盖沙箱。它没有到 [Context Hub](/langsmith/javascript/managed-deep-agents-context-hub) 的路由，因此无法通过它到达 [skills](/langsmith/javascript/managed-deep-agents-skills)、[instructions](/langsmith/javascript/managed-deep-agents-instructions) 和 [memory](/langsmith/javascript/managed-deep-agents-memory)。

如果没有沙箱，`runtime.backend` 就是`undefined`。在每次调用之前对其进行保护，因为项目可以在工具发布后删除`sandbox/`。

`delete`、`uploadFiles` 和 `downloadFiles` 取决于已安装的后端，并在未实现它们时抛出异常。根`glob`返回错误而不是配置沙箱。

## 禁用沙箱

删除 `sandbox/` 目录以选择退出，例如仅需要提示、内存和工具的代理。

对于现有部署，使用 `mda delete` 删除部署还会删除与其关联的托管沙箱、`{deployment}--setup-*` 配方快照以及部署拥有的注册表（如果存在）。

## 部署

托管Deep Agents拥有沙箱命名、配方烘焙、重用、恢复和清理。每个持久线程都有自己的沙箱，从当前配方快照克隆。有关平台级生命周期的详细信息，请参阅[Sandboxes](/langsmith/sandboxes)。

## 何时使用沙箱|目标|使用 |
| - | - |
|隔离地写入文件、运行代码或执行 shell 命令 |沙盒|
|跨线程存储持久知识 | [Memory](/langsmith/javascript/managed-deep-agents-memory) |
|无需文件系统即可实现始终在线的行为 | [Instructions](/langsmith/javascript/managed-deep-agents-instructions) |

欲了解更多信息，请参阅[Project structure](/langsmith/javascript/managed-deep-agents-project-structure)。对于在部署之前发布更大沙箱快照的项目，请参阅[design agent template](/langsmith/javascript/managed-deep-agents-design-agent)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-deep-agents-sandboxes.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。