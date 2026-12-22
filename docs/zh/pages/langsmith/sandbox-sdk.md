<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Sandbox SDK usage | https://docs.langchain.com/langsmith/sandbox-sdk -->

# 沙盒SDK使用

使用 Python 或 TypeScript SDK 以编程方式创建和管理沙箱。

[LangSmith SDK](/langsmith/reference) 提供了一个编程接口来创建沙箱并与沙箱交互。

## 安装

```bash Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# uv
uv add langsmith

# pip
pip install langsmith
```

```bash TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npm install langsmith
# or
yarn add langsmith
```

Python SDK 包括支持实时流的`websockets` 和`timeout=0`。对于 TypeScript，安装用于 WebSocket 流的可选 `ws` 包：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npm install ws
```

## 创建并运行沙箱

沙箱是主要 LangSmith 客户端的一部分。在Python中，`langsmith.sandbox`中的`Sandboxes`是同步接口，`Client`和`AsyncClient`上的`client.sandboxes`是异步接口。在 TypeScript 中，在 `Client` 上使用 `client.sandboxes`。

> [!注意]
>
> 本页上的 LangSmith 沙箱示例需要 `langsmith>=0.18.0` (Python) 或 `langsmith>=0.16.0` (TypeScript)。要升级现有安装，请运行 `pip install -U langsmith` 或 `npm install langsmith@latest`。如果您的代码使用`SandboxClient`，请参阅[Migrate from ⟦T65⟧](/langsmith/sandbox-sdk#migrate-from-sandboxclient)。

客户端从环境中读取 `LANGSMITH_API_KEY` 和 `LANGSMITH_ENDPOINT`，因此在创建沙箱之前将两者导出：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
export LANGSMITH_API_KEY="<LANGSMITH_API_KEY>"
export LANGSMITH_ENDPOINT="<LANGSMITH_ENDPOINT>"
```

`LANGSMITH_ENDPOINT` 默认为 `https://api.smith.langchain.com` (GCP US)。将其设置为 [BYOC](/langsmith/byoc) 上的数据平面 URL、[self-hosted](/langsmith/self-hosted) 上的实例 URL 或其他云区域上的 [API URL for your region](/langsmith/create-account-api-key#configure-the-sdk)。

如果您未设置 API 密钥，客户端将使用 `langsmith auth login` 创建的配置文件。当您想要从可重用的自定义文件系统映像启动时，传递快照 ID 或名称；有关该流程，请参阅[Snapshots](/langsmith/sandbox-snapshots)。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith.sandbox import Sandboxes

# Client uses LANGSMITH_ENDPOINT and LANGSMITH_API_KEY from environment
sandboxes = Sandboxes()

# Create a sandbox with the default runtime and run code
with sandboxes.sandbox() as sb:
    result = sb.run("python3 -c 'print(2 + 2)'")
    print(result.stdout)  # "4\n"
    print(result.success)  # True
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Client } from "langsmith";

// Client uses LANGSMITH_ENDPOINT and LANGSMITH_API_KEY from environment
const { sandboxes } = new Client();

// Create a sandbox with the default runtime and run code
const sandbox = await sandboxes.createSandbox();
const result = await sandbox.run("node -e 'console.log(2 + 2)'");
console.log(result.stdout); // "4\n"

// Don't forget to clean up
await sandbox.delete();
```

## 运行命令

每个 `run()` 调用都会返回一个 `ExecutionResult`，其中包含 `stdout`、`stderr`、`exit_code` 和 `success`。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
with sandboxes.sandbox() as sb:
    result = sb.run("echo 'Hello, World!'")

    print(result.stdout)     # "Hello, World!\n"
    print(result.stderr)     # ""
    print(result.exit_code)  # 0
    print(result.success)    # True

    # Commands that fail return non-zero exit codes
    result = sb.run("exit 1")
    print(result.success)    # False
    print(result.exit_code)  # 1
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const sandbox = await sandboxes.createSandbox();
try {
  const result = await sandbox.run("echo 'Hello, World!'");

  console.log(result.stdout);     // "Hello, World!\n"
  console.log(result.stderr);     // ""
  console.log(result.exit_code);  // 0

  // Pass environment variables and working directory
  const envResult = await sandbox.run("echo $MY_VAR", {
    env: { MY_VAR: "test-value" },
    cwd: "/tmp",
  });
} finally {
  await sandbox.delete();
}
```

## 流输出

对于长时间运行的命令，使用回调或`CommandHandle`实时流式输出。

### 带有回调的流

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import sys

with sandboxes.sandbox() as sb:
    result = sb.run(
        "make build",
        timeout=600,
        on_stdout=lambda s: print(s, end=""),
        on_stderr=lambda s: print(s, end="", file=sys.stderr),
    )
    print(f"\nBuild {'succeeded' if result.success else 'failed'}")
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const result = await sandbox.run("make build", {
  timeout: 600,
  onStdout: (data) => process.stdout.write(data),
  onStderr: (data) => process.stderr.write(data),
});
console.log(`Exit code: ${result.exit_code}`);
```

### 使用 CommandHandle 进行流式传输

设置 `wait=False` 以获得 `CommandHandle` 以完全控制输出流。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
with sandboxes.sandbox() as sb:
    handle = sb.run("make build", timeout=600, wait=False)

    print(f"Command ID: {handle.command_id}")

    for chunk in handle:
        prefix = "OUT" if chunk.stream == "stdout" else "ERR"
        print(f"[{prefix}] {chunk.data}", end="")

    result = handle.result
    print(f"\nExit code: {result.exit_code}")
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const handle = await sandbox.run("python train.py", {
  wait: false,
  timeout: 600,
});

console.log(`Command ID: ${handle.commandId}`);
console.log(`PID: ${handle.pid}`);

for await (const chunk of handle) {
  if (chunk.stream === "stdout") {
    process.stdout.write(chunk.data);
  } else {
    process.stderr.write(chunk.data);
  }
}

const result = await handle.result;
console.log(`Exit code: ${result.exit_code}`);
```

### 发送 stdin 和终止命令

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
with sandboxes.sandbox() as sb:
    handle = sb.run(
        "python -c 'name = input(\"Name: \"); print(f\"Hello {name}\")'",
        timeout=30,
        wait=False,
    )

    for chunk in handle:
        if "Name:" in chunk.data:
            handle.send_input("World\n")
        print(chunk.data, end="")

    result = handle.result
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const handle = await sandbox.run("python -i", { wait: false });

// Send input to stdin
handle.sendInput("print(2 + 2)\n");
handle.sendInput("exit()\n");

for await (const chunk of handle) {
  process.stdout.write(chunk.data);
}
```

终止正在运行的命令：

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
with sandboxes.sandbox() as sb:
    handle = sb.run("python server.py", timeout=0, wait=False)

    for chunk in handle:
        print(chunk.data, end="")
        if "Ready" in chunk.data:
            break

    handle.kill()
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const handle = await sandbox.run("sleep 300", { wait: false });
handle.kill();

const result = await handle.result;
console.log(result.exit_code); // non-zero
```

### 重新连接到正在运行的命令

如果客户端断开连接，请使用命令 ID 重新连接：

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
with sandboxes.sandbox() as sb:
    handle = sb.run("make build", timeout=600, wait=False)
    command_id = handle.command_id

    # Later, possibly in a different process
    handle = sb.reconnect(command_id)
    for chunk in handle:
        print(chunk.data, end="")
    result = handle.result
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const handle = await sandbox.run("long-task", { wait: false });
const commandId = handle.commandId;

// Later, or from a different client
const newHandle = await sandbox.reconnect(commandId);
for await (const chunk of newHandle) {
  process.stdout.write(chunk.data);
}
```

## 文件操作

在沙箱中读写文件：

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
with sandboxes.sandbox() as sb:
    # Write a file
    sb.write("/app/script.py", "print('Hello from file!')")

    # Run the script
    result = sb.run("python /app/script.py")
    print(result.stdout)  # "Hello from file!\n"

    # Read a file (returns bytes)
    content = sb.read("/app/script.py")
    print(content.decode())  # "print('Hello from file!')"

    # Write binary files
    sb.write("/app/data.bin", b"\x00\x01\x02\x03")
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const sandbox = await sandboxes.createSandbox();
try {
  // Write a file (string content)
  await sandbox.write("/app/script.py", "print('Hello from file!')");

  // Run the script
  const result = await sandbox.run("python /app/script.py");
  console.log(result.stdout);  // "Hello from file!\n"

  // Read a file (returns Uint8Array)
  const content = await sandbox.read("/app/script.py");
  console.log(new TextDecoder().decode(content));

  // Write binary files
  await sandbox.write("/app/data.bin", new Uint8Array([0x00, 0x01, 0x02, 0x03]));
} finally {
  await sandbox.delete();
}
```

### 将文件共享为链接

要将一个文件交给无法发送 API 密钥的设备（例如浏览器选项卡、`<a href>` 或 Webhook 使用者），请创建一个下载链接，而不是自己读取字节：

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
link = sb.generate_download_url("/app/report.csv", expires_in_seconds=3600)
print(link.download_url)
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const link = await sandbox.generateDownloadURL("/app/report.csv", {
  expiresInSeconds: 3600,
});
console.log(link.download_url);
```在 LangSmith Cloud 上，该链接提供文件的副本。要共享更新，请在文件完成写入后生成新链接。当链接过期或沙箱被删除时，LangSmith 停止提供副本。缓存或下载的副本仍然可以访问。有关限制和遗留行为，请参阅[Sandbox download links](/langsmith/sandbox-download-links)。

## 安装 Context Hub 存储库

安装 [Context Hub](/langsmith/use-the-context-hub) 存储库，为沙箱代码文件系统提供对您的代理和技能的访问权限。存储库的最新提交树被镜像到挂载路径中，并在沙箱的生命周期内保持同步，因此新的提交会显示在正在运行的沙箱中，而无需重新启动。

> [!警告]
>
> Context Hub 安装是**只读**。同步是单向的，从存储库到沙箱：代理在挂载路径下写入的文件永远不会被推回到存储库，并且下一次同步会覆盖它们。将沙箱输出写入挂载外部的路径，以及 [push it with the SDK](/langsmith/manage-contexts-sdk)（如果它属于存储库）。

将安装座穿过`mount_config`。创建沙箱的 API 密钥必须有权访问存储库，否则创建会失败并显示 `403`。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith import AsyncClient
from langsmith.sandbox import context_hub_mount, mount_config


async def main():
    async with AsyncClient() as client:
        async with await client.sandboxes.sandbox(
            name="context-hub-mount-sandbox",
            mount_config=mount_config(
                mounts=[
                    context_hub_mount(
                        id="memories",
                        mount_path="/memories",
                        repo="-/my-agent",
                    )
                ],
            ),
        ) as sb:
            result = await sb.run("ls /memories")
            print(result.stdout)
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Client } from "langsmith";
import {
  contextHubMount,
  mountConfig,
} from "langsmith/sandbox";

const { sandboxes } = new Client();

const sandbox = await sandboxes.createSandbox({
  name: "context-hub-mount-sandbox",
  mountConfig: mountConfig({
    mounts: [
      contextHubMount({
        id: "memories",
        mountPath: "/memories",
        repo: "-/my-agent",
      }),
    ],
  }),
});

try {
  const result = await sandbox.run("ls /memories");
  console.log(result.stdout);
} finally {
  await sandbox.delete();
}
````repo` 是存储库句柄，可以选择限定为 `owner/repo`，其中 `-` 是当前工作区。 `mount_path` 必须是系统目录之外的绝对、干净路径，并且与存储桶和 Git 挂载不同，它不限于 `/mnt/mounts`。

有关同步行为、同步限制以及将存储桶和 Git 存储库与存储库一起安装的信息，请参阅 [Sandbox mounts](/langsmith/sandbox-mounts#mount-a-context-hub-repo)。

## 调整沙箱大小

在创建时传递 `vcpus`、`mem_bytes` 和 `fs_capacity_bytes`（在 TypeScript 中为 `vCpus`、`memBytes`、`fsCapacityBytes`）以调整沙箱的大小。省略它们，沙箱将获得以下默认值。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
sb = sandboxes.create_sandbox(
    name="big-vm",
    vcpus=4,
    mem_bytes=16 * 1024**3,        # 16 GiB
    fs_capacity_bytes=32 * 1024**3, # 32 GiB
)
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const sb = await sandboxes.createSandbox({
  name: "big-vm",
  vCpus: 4,
  memBytes: 17_179_869_184,        // 16 GiB
  fsCapacityBytes: 34_359_738_368, // 32 GiB
});
```

|资源 |默认|范围 |
| - | - | - |
|中央处理器| 0.5 个 vCPU | 0.05 至 16 个 vCPU。使用`cpu_millicores`进行子核请求（`500`为0.5 vCPU）；它优先于`vcpus`。 |
|内存|每个 vCPU 4 GiB |高达 64 GiB。必须保持在每个 vCPU 目标的 50% 以内，因此 1 个 vCPU 沙箱可接受 2 到 6 GiB。设定内存不带CPU与CPU是相同比例得出的。 |
|文件系统 |快照容量|高达 64 GiB，并且永远不会小于其启动的快照。 |当主机有空闲容量时，沙箱会爆发到其请求的 CPU 的两倍。使用 `update_sandbox` / `updateSandbox` 调整现有沙箱的大小会在下次启动时生效，并且调整大小仅强制执行 64 GiB 上限，而不是每个 vCPU 的比率。

> [!注意]
>
> 可以在创建时通过 REST API 设置自由格式 `labels`（每个沙箱最多 128 个，每个键 256 字节，每个值 4096 字节）。沙箱继承其快照的标签，除非被覆盖。 `langsmith.sandbox` 客户端尚未公开此字段。

## 选择CPU架构

沙盒在 `amd64` (x86-64) 或 `arm64` 主机上运行。创建沙箱时设置`architecture`来选择一个。省略时，沙箱将在其快照架构上运行。默认运行时和其他[system snapshots](/langsmith/sandbox-snapshots#understand-system-snapshots)使用部署的默认架构，即LangSmith云上的`amd64`。> [!注意]
>
> 在 LangSmith 云上，`arm64` 沙盒仅在 AWS 美国区域 (`aws.api.smith.langchain.com`) 可用。其他所有云区域仅运行 `amd64` 沙箱并拒绝对 `arm64` 的请求，[BYOC](/langsmith/byoc) 数据平面也是如此。在自托管部署中，可用的架构取决于您运行的沙箱主机。
>
> `architecture` 需要 Python `langsmith` 版本 0.16.9 或更高版本、TypeScript `langsmith` 版本 0.14.6 或更高版本、Go `github.com/langchain-ai/langsmith-go` v0.35.1 或更高版本、或者 Java `com.langchain.smith:langsmith-java` 版本 0.1.0-beta.31 或更高版本。

以下示例请求`arm64`。在 LangSmith 云上，使用该区域的 API 密钥针对 AWS 美国区域运行它们：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
export LANGSMITH_ENDPOINT="https://aws.api.smith.langchain.com"
```

在自托管部署中，将 `LANGSMITH_ENDPOINT` 设置为您的实例 URL。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith.sandbox import Sandboxes

sandboxes = Sandboxes()
with sandboxes.sandbox(architecture="arm64") as sandbox:
    result = sandbox.run("uname -m")
    print(result.stdout)  # aarch64
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Client } from "langsmith";

const { sandboxes } = new Client();
const sandbox = await sandboxes.createSandbox({ architecture: "arm64" });
try {
  const result = await sandbox.run("uname -m");
  console.log(result.stdout); // aarch64
} finally {
  await sandbox.delete();
}
```

```go Go theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
package main

import (
	"context"
	"fmt"
	"log"

	langsmith "github.com/langchain-ai/langsmith-go"
)

func main() {
	ctx := context.Background()
	client := langsmith.NewClient()
	sandbox, err := client.Sandboxes.Boxes.NewSandbox(ctx, langsmith.SandboxBoxNewParams{
		Architecture: langsmith.F(langsmith.SandboxBoxNewParamsArchitectureArm64),
	})
	if err != nil {
		log.Fatal(err)
	}
	defer sandbox.Delete(ctx)

	result, err := sandbox.Run(ctx, langsmith.SandboxBoxRunParams{
		Command: langsmith.F("uname -m"),
	})
	if err != nil {
		log.Print(err)
		return
	}
	fmt.Print(result.Stdout) // aarch64
}
```

```java Java theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import com.langchain.smith.client.okhttp.OkHttpClient;
import com.langchain.smith.core.ClientOptions;
import com.langchain.smith.models.sandboxes.boxes.BoxCreateParams;
import com.langchain.smith.sandbox.Sandbox;
import com.langchain.smith.sandbox.SandboxClient;

public class Arm64Sandbox {
    public static void main(String[] args) {
        ClientOptions options = ClientOptions.builder()
            .fromEnv()
            .httpClient(OkHttpClient.builder().build())
            .build();
        try {
            SandboxClient client = SandboxClient.of(options);
            Sandbox sandbox = client.create(
                BoxCreateParams.builder()
                    .architecture(BoxCreateParams.Architecture.ARM64)
                    .build()
            );
            try {
                System.out.print(sandbox.run("uname -m").stdoutString()); // aarch64
            } finally {
                sandbox.delete();
            }
        } finally {
            options.close();
        }
    }
}
```

系统快照针对部署运行的每种架构都有一个构建，因此沙箱会为您请求的架构启动构建。任何其他快照都是为单一架构构建的，对不同架构的请求会失败并出现 `422` 错误。在 `arm64`、[build a snapshot for that architecture](/langsmith/sandbox-snapshots#build-for-a-cpu-architecture) 上运行您自己的映像。

不运行所请求架构的主机的部署也会返回 `422`，就像除 AWS US 之外的每个云区域和每个 BYOC 数据平面都会返回 `arm64` 一样。沙箱和快照响应报告`architecture`。对于LangSmith记录的架构之前构建的快照、从它们创建的沙箱以及快照已删除的沙箱，它可能不存在。不报告体系结构的快照仅接受没有体系结构的创建请求。嵌套虚拟化 (`nested_virtualization`) 仅在 `amd64` 沙箱上可用。

## 创建一个非持久沙箱

非持久性沙箱仅在运行时保留文件系统写入。将其用于一次性代码执行或停止后不需要文件的评估。非持久性沙箱不产生存储费用；计算使用仍然适用。

默认情况下启用持久性。创建沙箱时将 `persistent` 设置为 `false` 以选择退出。此设置适用于新沙箱，而不适用于现有沙箱。

> [!注意]
>
> 这些示例使用 Python `langsmith` 版本 0.14.17 或更高版本、TypeScript `langsmith` 版本 0.11.7 或更高版本、Go `github.com/langchain-ai/langsmith-go` v0.29.3 和 Java `com.langchain.smith:langsmith-java` 版本 0.1.0-beta.28。

按照 [Create and run a sandbox](#create-and-run-a-sandbox) 中的说明设置 `LANGSMITH_API_KEY` 和 `LANGSMITH_ENDPOINT`。当沙箱运行时，文件在命令之间保持可用：

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith.sandbox import Sandboxes

sandboxes = Sandboxes()
with sandboxes.sandbox(persistent=False) as sandbox:
    sandbox.run("echo hello > /tmp/example.txt")
    result = sandbox.run("cat /tmp/example.txt")
    print(result.stdout)
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Client } from "langsmith";

const { sandboxes } = new Client();
const sandbox = await sandboxes.createSandbox({ persistent: false });
try {
  await sandbox.run("echo hello > /tmp/example.txt");
  const result = await sandbox.run("cat /tmp/example.txt");
  console.log(result.stdout);
} finally {
  await sandbox.delete();
}
```

```go Go theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
package main

import (
	"context"
	"fmt"
	"log"

	langsmith "github.com/langchain-ai/langsmith-go"
)

func main() {
	ctx := context.Background()
	client := langsmith.NewClient()
	sandbox, err := client.Sandboxes.Boxes.NewSandbox(ctx, langsmith.SandboxBoxNewParams{
		Persistent: langsmith.F(false),
	})
	if err != nil {
		log.Fatal(err)
	}
	defer sandbox.Delete(ctx)

	result, err := sandbox.Run(ctx, langsmith.SandboxBoxRunParams{
		Command: langsmith.F("echo hello > /tmp/example.txt && cat /tmp/example.txt"),
	})
	if err != nil {
		log.Print(err)
		return
	}
	fmt.Print(result.Stdout)
}
```

```java Java theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import com.langchain.smith.client.okhttp.OkHttpClient;
import com.langchain.smith.core.ClientOptions;
import com.langchain.smith.models.sandboxes.boxes.BoxCreateParams;
import com.langchain.smith.sandbox.Sandbox;
import com.langchain.smith.sandbox.SandboxClient;

public class NonPersistentSandbox {
    public static void main(String[] args) {
        ClientOptions options = ClientOptions.builder()
            .fromEnv()
            .httpClient(OkHttpClient.builder().build())
            .build();
        try {
            SandboxClient client = SandboxClient.of(options);
            Sandbox sandbox = client.create(
                BoxCreateParams.builder().persistent(false).build()
            );
            try {
                sandbox.run("echo hello > /tmp/example.txt");
                System.out.print(sandbox.run("cat /tmp/example.txt").stdoutString());
            } finally {
                sandbox.delete();
            }
        } finally {
            options.close();
        }
    }
}
```当块退出时，Python 上下文管理器会删除沙箱。对于手动清理，请使用`sandboxes.create_sandbox(persistent=False)`并在完成后调用`sandbox.delete()`。即使命令失败，TypeScript `finally` 块也会删除沙箱。

> [!警告]
>
> 空闲超时和显式停止丢弃文件系统写入。下次启动将从快照中全新启动。在停止之前将输出保存在沙箱外部。设置 `delete_after_stop_seconds` 不会保留这些写入。

非持久性沙箱无法在停止时保留内存或捕获其文件系统作为快照。从其他沙箱捕获的某些快照无法启动非持久沙箱。使用默认快照或兼容的[custom snapshot](/langsmith/sandbox-snapshots)。每个 vCPU 的磁盘容量限制为 16 GiB。

## 沙盒寿命和保留

沙箱由固定于**空闲的两阶段保留模型控制
活动**和**`stopped`**状态。|领域 |它控制什么 |当它发生时 |
| - | - | - |
| `idle_ttl_seconds` |在闲置这么多秒后，启动器会停止沙箱。任何命令执行或文件 I/O 都会重置计时器。 `0` 禁用怠速停止。 |省略时默认为 `600`（10 分钟）。 |
| `delete_after_stop_seconds` |一旦沙箱进入`stopped`状态，该计时器就会启动。过了一段时间后，沙箱行+文件系统克隆将被服务器端扫描永久删除。 `0` 禁用停止锚定删除（需要手动清理）。 |如果省略，服务器将应用其配置的默认值（通常为 14 天）。 |

两个值都必须是 60（分钟分辨率）的倍数，并且 `delete_after_stop_seconds` 上限为 7776000（90 天）。完整的生命周期是：

```
running ──(idle for idle_ttl_seconds)──▶ stopped ──(delete_after_stop_seconds)──▶ deleted
```

您还可以显式调用 `stop_sandbox` / `stopSandbox` 在空闲超时触发之前释放资源；它还会填充`stopped_at`并启动删除计时器。之后您无需再次启动它：停止的沙箱会在下一个命令、文件操作或服务 URL 请求时唤醒。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# Default retention (server defaults: 10-min idle stop, 14-day delete)
with sandboxes.sandbox() as sb:
    sb.run("echo hello")

# Aggressive: stop after 5 min idle, delete 1 hour after stop
sb = sandboxes.create_sandbox(
    idle_ttl_seconds=300,
    delete_after_stop_seconds=3600,
)

# Long-running: never auto-stop, delete 7 days after manual stop
sb = sandboxes.create_sandbox(
    idle_ttl_seconds=0,
    delete_after_stop_seconds=604800,
)

# Update retention on an existing sandbox
sb = sandboxes.update_sandbox(
    sb.name,
    idle_ttl_seconds=1800,
    delete_after_stop_seconds=2592000,  # 30 days
)
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
// Default retention (server defaults applied)
const sandbox = await sandboxes.createSandbox();

// Aggressive: stop after 5 min idle, delete 1 hour after stop
const sb = await sandboxes.createSandbox({
  idleTtlSeconds: 300,
  deleteAfterStopSeconds: 3600,
});

// Long-running: never auto-stop, delete 7 days after manual stop
const longRunning = await sandboxes.createSandbox({
  idleTtlSeconds: 0,
  deleteAfterStopSeconds: 604800,
});

// Update retention on an existing sandbox
await sandboxes.updateSandbox(sb.name, {
  idleTtlSeconds: 1800,
  deleteAfterStopSeconds: 2592000, // 30 days
});
```

## 命令生命周期和 TTL

沙箱守护进程使用两种超时机制来管理命令会话生命周期：* **会话 TTL（已完成的命令）**：命令完成后，其会话会在内存中保留一段 TTL 时间（默认值：5 分钟）。在此窗口期间，您可以重新连接以检索输出。 TTL 过期后，会话将被清除。将 `ttl_seconds` 设置为 `-1` 以无限期地保持会话。
* **空闲超时（运行命令）**：在空闲超时（默认值：1 小时）后，没有连接客户端的运行命令将被终止。每次客户端连接时，空闲计时器都会重置。将 `idle_timeout` 设置为 `-1` 即可无空闲超时。

### 组合生命周期选项

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
with sandboxes.sandbox() as sb:
    # Long-running task: 30-min idle timeout, 1-hour session TTL
    handle = sb.run(
        "python train.py",
        timeout=0,              # No command timeout
        idle_timeout=1800,      # Kill after 30min with no clients
        ttl_seconds=3600,       # Keep session for 1 hour after exit
        wait=False,
    )

    # Fire-and-forget: no idle timeout, infinite TTL
    handle = sb.run(
        "python background_job.py",
        timeout=0,
        idle_timeout=-1,        # Never kill due to idle
        ttl_seconds=-1,         # Keep session forever
        wait=False,
    )
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const sandbox = await sandboxes.createSandbox();
try {
  // Long-running task: 30-min idle timeout, 1-hour session TTL
  const handle = await sandbox.run("python train.py", {
    timeout: 0,              // No command timeout
    idleTimeout: 1800,       // Kill after 30min with no clients
    ttlSeconds: 3600,        // Keep session for 1 hour after exit
    wait: false,
  });

  // Fire-and-forget: no idle timeout, infinite TTL
  const bg = await sandbox.run("python background_job.py", {
    timeout: 0,
    idleTimeout: -1,         // Never kill due to idle
    ttlSeconds: -1,          // Keep session forever
    wait: false,
  });
} finally {
  await sandbox.delete();
}
```

设置 `kill_on_disconnect=True` (Python) 或 `killOnDisconnect: true` (TypeScript) 以在最后一个客户端断开连接时立即终止该命令，而不是等待空闲超时。

## 服务 URL (Python)

通过经过身份验证的 URL 访问在沙箱内运行的 HTTP 服务。您可以在浏览器中打开它，从代码中调用它，或者与团队成员共享它。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
with sandboxes.sandbox() as sb:
    sb.run("python -m http.server 8000", timeout=0, wait=False)

    svc = sb.service(port=8000)

    # Open in a browser
    print(svc.browser_url)

    # Or make requests with built-in helpers (auth is injected automatically)
    resp = svc.get("/api/data")
    resp = svc.post("/api/data", json={"key": "value"})
```

有关更多详细信息，包括用例、REST API 访问和完整的 FastAPI 示例，请参阅 [Service URLs](/langsmith/sandbox-service-urls)。

## TCP 隧道 (Python)访问沙箱内运行的任何 TCP 服务，就好像它是本地服务一样。隧道打开本地 TCP 端口，并通过 WebSocket 将连接转发到沙箱内的目标端口。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import psycopg2

# Snapshot built from the official postgres:16 image
sb = sandboxes.create_sandbox(snapshot_id=postgres_snapshot_id)
pg_handle = sb.run(
    "POSTGRES_HOST_AUTH_METHOD=trust docker-entrypoint.sh postgres",
    timeout=0,
    wait=False,
)
import time; time.sleep(6)  # Wait for Postgres to start

try:
    with sb.tunnel(remote_port=5432, local_port=25432) as t:
        conn = psycopg2.connect(
            host="127.0.0.1",
            port=t.local_port,
            user="postgres",
        )
        cursor = conn.cursor()
        cursor.execute("SELECT version()")
        print(cursor.fetchone())
        conn.close()
finally:
    pg_handle.kill()
    sandboxes.delete_sandbox(sb.name)
```

隧道可与任何 TCP 服务（Redis、HTTP 服务器等）配合使用，并且您可以同时打开多个隧道：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
with sb.tunnel(remote_port=5432, local_port=25432) as t1, \
     sb.tunnel(remote_port=6379, local_port=26379) as t2:
    # Use both Postgres and Redis simultaneously
    pass
```

## 异步支持 (Python)

在Python中，`client.sandboxes`在`Client`和`AsyncClient`上都是异步的，并且与`Sandboxes`具有相同的方法：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith import AsyncClient

async def main():
    async with AsyncClient() as client:
        async with await client.sandboxes.sandbox() as sb:
            result = await sb.run("python -c 'print(1 + 1)'")
            print(result.stdout)  # "2\n"

            await sb.write("/app/test.txt", "async content")
            content = await sb.read("/app/test.txt")
            print(content.decode())

            # Async streaming
            handle = await sb.run("make build", timeout=600, wait=False)
            async for chunk in handle:
                print(chunk.data, end="")
            result = await handle.result

            # Async service URLs
            svc = await sb.service(port=8000)
            resp = await svc.get("/api/data")
            url = await svc.get_service_url()
            token = await svc.get_token()
```

## 从 `SandboxClient` 迁移

自 `langsmith` 0.18.0 (Python) 和 0.16.0 (TypeScript) 起，`SandboxClient` 和 `AsyncSandboxClient` (Python) 和 `SandboxClient` (TypeScript) 已弃用。它们继续工作，每个进程发出一次弃用警告，并且不接收任何新功能。未来的主要版本将删除它们。

替换具有相同的方法，因此仅结构发生变化：

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# Before
from langsmith.sandbox import SandboxClient

client = SandboxClient()
sb = client.create_sandbox()

# After
from langsmith.sandbox import Sandboxes

sandboxes = Sandboxes()
sb = sandboxes.create_sandbox()
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
// Before
import { SandboxClient } from "langsmith/sandbox";

const legacy = new SandboxClient();
const sandbox = await legacy.createSandbox();

// After
import { Client } from "langsmith";

const { sandboxes } = new Client();
const sandbox = await sandboxes.createSandbox();
```

在Python中，从`langsmith`导入`Client`和`AsyncClient`，从`langsmith.sandbox`导入`Sandboxes`：

|之前 |之后|
| - | - |
| `SandboxClient()` | `Sandboxes()` |
| `AsyncSandboxClient()` | `AsyncClient().sandboxes` 或 `Client().sandboxes` |
| `SandboxClient(api_key=..., api_endpoint=".../api/v2/sandboxes")` | `Sandboxes(client=Client(api_key=..., api_url="..."))` |
| `SandboxClient(timeout=..., max_retries=..., headers=...)` | `Sandboxes(client=Client(), timeout=..., max_retries=..., headers=...)` |

在 TypeScript 中，从 `langsmith` 导入 `Client`，从 `langsmith/sandbox` 导入 `Sandboxes`：

|之前 |之后|
| - | - |
| `new SandboxClient()` | `new Client().sandboxes` |
| `new SandboxClient({ apiKey, apiEndpoint: ".../api/v2/sandboxes" })` | `new Client({ apiKey, apiUrl: "..." }).sandboxes` |
| `new SandboxClient({ maxRetries, maxConcurrency, headers })` | `new Sandboxes({ client: new Client(), maxRetries, maxConcurrency, headers })` |在 Python 中，`client.sandboxes` 在 `Client` 和 `AsyncClient` 上都是异步的。对于同步代码，请使用 `Sandboxes()`、`Sandboxes(client=client)` 或 `client.sandboxes.to_sync()`。

## 跟踪沙箱活动

在运行示例之前，[create an agent and configure agent addressing](/langsmith/create-an-agent#configure-tracing-for-the-agent)。

沙箱内的代码需要 Python 中的 `langsmith>=0.14.9` 或 TypeScript 中的 `langsmith@>=0.11.0` 来将跟踪发送到代理。

通过 `run()` 上的 `env` 参数传递 LangSmith 跟踪环境变量，以发送沙箱内运行的代码的跟踪。在进程退出之前调用`flush()`以确保所有跟踪都已传递。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith.sandbox import Sandboxes

sandboxes = Sandboxes()

tracing_env = {
    "LANGSMITH_API_KEY": "lsv2_pt_...",
    "LANGSMITH_ENDPOINT": "https://api.smith.langchain.com",
    "LANGSMITH_TRACING": "true",
    "LANGSMITH_AGENT_ID": "<your-agent-id>",
    "LANGSMITH_AGENT_ENVIRONMENT": "production",
}

with sandboxes.sandbox() as sandbox:
    sandbox.run("pip install langsmith", timeout=120, env=tracing_env)
    result = sandbox.run("python3 my_agent.py", env=tracing_env)
    print(result.stdout)
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Client } from "langsmith";

const { sandboxes } = new Client();

const tracingEnv = {
  LANGSMITH_API_KEY: "lsv2_pt_...",
  LANGSMITH_ENDPOINT: "https://api.smith.langchain.com",
  LANGSMITH_TRACING: "true",
  LANGSMITH_AGENT_ID: "<your-agent-id>",
  LANGSMITH_AGENT_ENVIRONMENT: "production",
};

const sandbox = await sandboxes.createSandbox();
try {
  await sandbox.run("pip install langsmith", { timeout: 120, env: tracingEnv });
  const result = await sandbox.run("python3 my_agent.py", { env: tracingEnv });
  console.log(result.stdout);
} finally {
  await sandbox.delete();
}
```

在沙箱内，任何 LangSmith 检测代码（`@traceable`、LangChain、LangGraph）都会自动从注入的环境变量中获取跟踪配置。

> [!警告]
>
> 始终在沙箱进程退出之前调用 `flush()` — Python 中的 `langsmith.Client().flush()` 或 TypeScript 中的 `await new Client().flush()`。如果没有它，跟踪可能会丢失，因为命令完成时容器会被破坏。

## 错误处理

这两个 SDK 都提供了用于特定错误处理的类型化异常：

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith.sandbox import (
    SandboxClientError,       # Base exception
    ResourceCreationError,    # Provisioning failed
    ResourceNotFoundError,    # Resource doesn't exist
    ResourceTimeoutError,     # Operation timed out
    SandboxNotReadyError,     # Sandbox not ready yet
    SandboxConnectionError,   # Network/WebSocket error
    CommandTimeoutError,      # Command exceeded timeout
    QuotaExceededError,       # Quota limit reached
)

try:
    with sandboxes.sandbox() as sb:
        result = sb.run("sleep 999", timeout=10)
except CommandTimeoutError as e:
    print(f"Command timed out: {e}")
except ResourceNotFoundError as e:
    print(f"{e.resource_type} not found: {e}")
except SandboxClientError as e:
    print(f"Error: {e}")
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import {
  LangSmithSandboxError,
  LangSmithResourceNotFoundError,
  LangSmithResourceTimeoutError,
  LangSmithSandboxConnectionError,
  LangSmithCommandTimeoutError,
  LangSmithQuotaExceededError,
} from "langsmith/sandbox";

try {
  const sandbox = await sandboxes.createSandbox("not-a-real-snapshot");
  await sandbox.delete();
} catch (e) {
  if (e instanceof LangSmithResourceNotFoundError) {
    console.log(`${e.resourceType} not found: ${e.message}`);
  } else if (e instanceof LangSmithResourceTimeoutError) {
    console.log(`Timeout waiting for ${e.resourceType}: ${e.message}`);
  } else if (e instanceof LangSmithSandboxError) {
    console.log(`Error: ${e.message}`);
  }
}
```

> [!注意]
>
> 有关更多详细信息，请参阅 GitHub 上[Python](https://github.com/langchain-ai/langsmith-python/tree/main/src/langsmith/sandbox) 或 [TypeScript](https://github.com/langchain-ai/langsmith-javascript/tree/main/src/lib/sandbox) 的沙箱 SDK 参考。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/sandbox-sdk.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。