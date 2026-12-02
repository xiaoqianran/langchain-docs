<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Evaluation quickstart | https://docs.langchain.com/langsmith/evaluation-quickstart -->

# 评估快速入门

[*Evaluations*](/langsmith/evaluation-concepts)是衡量LLM申请表现的定量方法。法学硕士的行为可能难以预测，即使提示、模型或输入的微小变化也会显着影响结果。评估提供了一种结构化的方法来识别故障、比较版本和构建更可靠的人工智能应用程序。

在 LangSmith 中运行评估需要三个关键组件：

* [*Dataset*](/langsmith/evaluation-concepts#datasets)：一组测试输入（以及可选的预期输出）。
* [*Target function*](/langsmith/define-target-function)：您想要测试的应用程序部分 - 这可能是带有新提示的单个 LLM 调用、一个模块或您的整个工作流程。
* [*Evaluators*](/langsmith/evaluation-concepts#evaluators)：对目标函数的输出进行评分的函数。

本快速入门将指导您使用 LangSmith SDK 或 UI 运行入门评估，检查 LLM 响应的正确性。

## 先决条件

在开始之前，请确保您拥有：

* **LangSmith账户**：在[smith.langchain.com](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-evaluation-quickstart)注册或登录。
* **A LangSmith API 密钥**：遵循 [Create an API key](/langsmith/create-account-api-key) 指南。
* **OpenAI API 密钥**：从 [OpenAI dashboard](https://platform.openai.com/account/api-keys) 生成。> [!提示]
>
> **使用 AI 编码助手？** 安装 [LangSmith skills](/langsmith/skills)，以便您的代理可以构建数据集、编写评估器并运行实验。
>
> 安装LangChain技能
>
> 为我的编码代理安装 LangChain 技能，以便它可以更好地执行 LangChain、LangGraph、Deep Agents 和 LangSmith 跟踪和评估任务。
>
> 检测我正在使用的编码代理，然后从 [https://github.com/langchain-ai/langchain-skills](https://github.com/langchain-ai/langchain-skills) 安装。
>
> 更喜欢该插件。它将技能与 LangChain 文档和 API 参考 MCP 服务器捆绑在一起：
>
> * 克劳德代码：运行`claude plugin install langchain-skills --marketplace langchain-ai/langchain-skills`。在 v2.1.292 之前的 Claude Code 版本上，在会话中运行 `/plugin marketplace add langchain-ai/langchain-skills`，然后运行 ​​`/plugin install langchain-skills@langchain-skills`。
> * Codex：运行`codex plugin marketplace add langchain-ai/langchain-skills`，然后运行`codex plugin add langchain-skills@langchain-skills`。
> * Deep Agents 代码：运行`dcode plugin marketplace add langchain-ai/langchain-skills`，然后运行`dcode plugin install langchain-skills@langchain-skills`。
>
> 对于支持代理技能的任何其他代理，仅安装技能：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npx skills add langchain-ai/langchain-skills --skill '*' --yes
> ```
>
> 如果我要求全局安装，请添加`--global`。如果我已经拥有已弃用的 `langsmith-skills` 存储库中的技能，请首先按照存储库自述文件中的迁移步骤删除它们。
>
> 不要发明备用技能包名称或安装 URL。安装后，告诉我启动新的代理会话，然后确认技能可用。

**选择 UI 或 SDK 过滤器以获取说明：**> [选项卡] 用户界面
>
> ## 1. 设置工作区机密
>
> 在 [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=snippets-langsmith-set-workspace-secrets) 中，添加模型提供者的 API 密钥作为工作区密钥：
>
> 1. 打开**设置**。如果您的组织有工作区，请选择侧边栏顶部的“**工作区**”，然后选择需要密钥的工作区。在“**配置**”下，选择“**机密**”。
> 2. 单击**+ 秘密**。在 **Provider** 下，选择您的模型提供商，输入您的 API 密钥，然后单击 **Save**。
>
> 如果您使用自托管 LangSmith，您的提供商未列出，或者您无法添加机密，请参阅 [Workspace secrets](/langsmith/workspace-secrets)。
>
> ## 2. 创建提示
>
> [Playground](/langsmith/prompt-engineering-concepts#playground) 可以对不同的提示、新模型进行评估，或测试不同的模型配置。
>
> 1. 在[LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-evaluation-quickstart)中，点击侧边栏的**游乐场**。
> 2. 在 **Prompts** 面板下，将 **system** 提示符修改为：
>
> ```
>    Answer the following question accurately:
>    ```
>
> 保留 **人类** 消息不变：`{question}`。
>
> ## 3. 创建数据集
>
> 1. 单击**设置评估**，这将在页面底部打开**新实验**表。
>
> 2. 在 **选择或创建新数据集** 下拉列表中，单击 **+ 新建** 按钮以创建新数据集。
>
> ![Playground with the edited system prompt and new experiment with the dropdown for creating a new dataset.](https://mintcdn.com/langchain-5e9cc07a/hVPHwyb3hetqtQnG/langsmith/images/playground-system-prompt-light.png?fit=max\&auto=format\&n=hVPHwyb3hetqtQnG\&q=85\&s=b068f4407a83e31403da9a5473960fee)
>
> 3. 将以下示例添加到数据集中：
>> |输入 |参考输出|
> | - | - |
> |问：乞力马扎罗山位于哪个国家？ |输出：乞力马扎罗山位于坦桑尼亚。 |
> |问题：地球的最低点是哪里？ |输出：地球的最低点是死海。 |
>
> 4. 单击 **保存** 并输入名称以保存新创建的数据集。
>
> ## 4.添加评估者
>
> 1. 单击 **+ Evaluator** 并从 **Prebuilt Evaluator** 选项中选择 **正确性**。
> 2. 在 **正确性** 面板中，单击 **保存**。
>
> ## 5. 运行您的评估
>
> 1. 选择右上角的 **开始** 来运行评估。这将创建一个 [*experiment*](/langsmith/evaluation-concepts#experiment)，并在 **新实验** 表中进行预览。您可以通过单击实验名称来查看完整内容。
>
> ![Full experiment view of the results that used the example dataset.](https://mintcdn.com/langchain-5e9cc07a/3SZlGm2zGXjJWzA5/langsmith/images/full-experiment-view-light.png?fit=max\&auto=format\&n=3SZlGm2zGXjJWzA5\&q=85\&s=efa004b4032d0e439a58d08567b75478)
>
> ## 后续步骤
>
>> [!提示]
>>
>> 要了解有关在LangSmith中运行实验的更多信息，请阅读[evaluation conceptual guide](/langsmith/evaluation-concepts)。
>
> * 有关评估的更多详细信息，请参阅[Evaluation documentation](/langsmith/evaluation)。
> * 了解如何[create and manage datasets in the UI](/langsmith/manage-datasets-in-application#create-a-dataset-and-add-examples)。
> * 了解如何[run an evaluation from the Playground](/langsmith/run-evaluation-from-playground)。> [标签] SDK
>
>> [!提示]
>>
>> 本指南使用开源 [⟦T29⟧](https://github.com/langchain-ai/openevals) 包中预构建的 LLM 作为法官评估器。 OpenEvals 包含一组常用的评估器，如果您是评估新手，那么这是一个很好的起点。如果您希望更灵活地评估应用程序，您也可以[define completely custom evaluators](/langsmith/code-evaluator-ui)。
>
> ## 1.安装依赖
>
> 在终端中，为您的项目创建一个目录并在您的环境中安装依赖项：
>
> ```bash Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> mkdir ls-evaluation-quickstart && cd ls-evaluation-quickstart
> python -m venv .venv && source .venv/bin/activate
> python -m pip install --upgrade pip
> pip install -U langsmith openevals openai
> ```
>
> ```bash TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> mkdir ls-evaluation-quickstart-ts && cd ls-evaluation-quickstart-ts
> npm init -y
> npm install langsmith openevals openai
> npx tsc --init
> ```
>
>> [!注意]
>>
>> 如果您使用 `yarn` 作为包管理器，您还需要手动安装 `@langchain/core` 作为 `openevals` 的对等依赖项。一般来说，这对于 LangSmith 评估不是必需的，您可以定义评估器 [using arbitrary custom code](/langsmith/code-evaluator-ui)。
>
> ## 2.设置环境变量
>
> 设置以下环境变量：
>
> * `LANGSMITH_TRACING`
> * `LANGSMITH_API_KEY`
> * `OPENAI_API_KEY`（或您的 LLM 提供商的 API 密钥）
> *（可选）`LANGSMITH_WORKSPACE_ID`：如果您的LangSmith API 密钥链接到多个[workspaces](/langsmith/administration-overview#workspaces)，请设置此变量以指定要使用的工作区。
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> export LANGSMITH_TRACING=true
> export LANGSMITH_API_KEY="<your-langsmith-api-key>"
> export OPENAI_API_KEY="<your-openai-api-key>"
> export LANGSMITH_WORKSPACE_ID="<your-workspace-id>"
> ```
>
>> [!注意]
>>
>> 如果您使用 Anthropic，请使用 [Anthropic wrapper](/langsmith/trace-anthropic) 来跟踪您的呼叫。对于其他提供商，请使用[the traceable wrapper](/langsmith/annotate-code#use-%40traceable-%2F-traceable)。
>
> ## 3. 创建数据集
>
> 1. 创建一个文件并添加以下代码，该代码将：
>> * 导入`Client`以连接到LangSmith。
> * 创建数据集。
> * 定义示例[*inputs* and *outputs*](/langsmith/evaluation-concepts#examples)。
> * 将输入和输出对与 LangSmith 中的数据集关联起来，以便它们可以用于评估。
>
> ```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
>    # dataset.py
>    from langsmith import Client
>
>    def main():
>        client = Client()
>
>        # Programmatically create a dataset in LangSmith
>        dataset = client.create_dataset(
>            dataset_name="Sample dataset",
>            description="A sample dataset in LangSmith."
>        )
>
>        # Create examples
>        examples = [
>            {
>                "inputs": {"question": "Which country is Mount Kilimanjaro located in?"},
>                "outputs": {"answer": "Mount Kilimanjaro is located in Tanzania."},
>            },
>            {
>                "inputs": {"question": "What is Earth's lowest point?"},
>                "outputs": {"answer": "Earth's lowest point is The Dead Sea."},
>            },
>        ]
>
>        # Add examples to the dataset
>        client.create_examples(dataset_id=dataset.id, examples=examples)
>        print("Created dataset:", dataset.name)
>
>    if __name__ == "__main__":
>        main()
>    ```
>
> ```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
>    // dataset.ts
>    import { Client } from "langsmith";
>
>    async function main() {
>    const client = new Client();
>
>    const dataset = await client.createDataset(
>        "Sample dataset",
>        { description: "A sample dataset in LangSmith." }
>    );
>
>    // Define examples
>    const inputs = [
>        { question: "Which country is Mount Kilimanjaro located in?" },
>        { question: "What is Earth's lowest point?" },
>    ];
>    const outputs = [
>        { answer: "Mount Kilimanjaro is located in Tanzania." },
>        { answer: "Earth's lowest point is The Dead Sea." },
>    ];
>
>    await client.createExamples({
>        datasetId: dataset.id,
>        inputs,
>        outputs,
>    });
>
>    console.log("Created dataset:", dataset.name);
>    }
>
>    main().catch((e) => {
>        console.error(e);
>        process.exit(1);
>    });
>    ```
>
> 2. 在您的终端中，运行 `dataset` 文件来创建用于评估应用程序的数据集：
>
> ```bash Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
>    python dataset.py
>    ```
>
> ```bash TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
>    npx ts-node dataset.ts
>    ```
>
> 您将看到以下输出：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
>    Created dataset: Sample dataset
>    ```
>
> ## 4. 创建目标函数
>
> 定义一个包含您正在评估的内容的[target function](/langsmith/define-target-function)。在本指南中，您将定义一个目标函数，其中包含单个 LLM 调用来回答问题。
>
> 将以下内容添加到 `eval` 文件中：
>
> ```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> # eval.py
> from langsmith import Client, wrappers
> from openai import OpenAI
>
> # Wrap the OpenAI client for LangSmith tracing
> openai_client = wrappers.wrap_openai(OpenAI())
>
> # Define the application logic you want to evaluate inside a target function
> # The SDK will automatically send the inputs from the dataset to your target function
> def target(inputs: dict) -> dict:
>     response = openai_client.chat.completions.create(
>         model="gpt-6-luna",
>         messages=[
>             {"role": "system", "content": "Answer the following question accurately"},
>             {"role": "user", "content": inputs["question"]},
>         ],
>     )
>     return {"answer": response.choices[0].message.content.strip()}
> ```
>
> ```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> // eval.ts
> import { evaluate } from "langsmith/evaluation";
> import { wrapOpenAI } from "langsmith/wrappers/openai";
> import OpenAI from "openai";
>
> const openaiClient = wrapOpenAI(new OpenAI());
>
> async function target(inputs: Record<string, any>): Promise<Record<string, any>> {
>   const question = String(inputs.question ?? "");
>   const resp = await openaiClient.chat.completions.create({
>     model: "gpt-6-luna",
>     messages: [
>       { role: "system", content: "Answer the following question accurately" },
>       { role: "user", content: question },
>     ],
>   });
>   return { answer: resp.choices[0].message.content?.trim() ?? "" };
> }
> ```
>
> ## 5. 定义评估器
>
> 在此步骤中，您将告诉 LangSmith 如何对您的应用程序生成的答案进行评分。
>
> 从 [⟦T41⟧](https://github.com/langchain-ai/openevals) 导入预构建的评估提示 (`CORRECTNESS_PROMPT`) 以及将其包装到 [*LLM-as-judge evaluator*](/langsmith/evaluation-concepts#llm-as-judge) 中的帮助程序，这将对应用程序的输出进行评分。
>
>> [!注意]
>>
>> `CORRECTNESS_PROMPT` 只是一个 f 字符串，其中包含 `"inputs"`、`"outputs"` 和 `"reference_outputs"` 的变量。请参阅[customizing OpenEvals prompts](https://github.com/langchain-ai/openevals#customizing-prompts)了解更多信息。
>
> 评估者比较：
>
> * `inputs`：传递到目标函数的内容（例如问题文本）。> * `outputs`：目标函数返回的内容（例如模型的答案）。
> * `reference_outputs`：您附加到[Step 3](#3-create-a-dataset)中每个数据集示例的基本事实答案。
>
> 将以下突出显示的代码添加到您的 `eval` 文件中：
>
> ```python Python highlight={3,4,21-31} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langsmith import Client, wrappers
> from openai import OpenAI
> from openevals.llm import create_llm_as_judge
> from openevals.prompts import CORRECTNESS_PROMPT
>
> # Wrap the OpenAI client for LangSmith tracing
> openai_client = wrappers.wrap_openai(OpenAI())
>
> # Define the application logic you want to evaluate inside a target function
> # The SDK will automatically send the inputs from the dataset to your target function
> def target(inputs: dict) -> dict:
>     response = openai_client.chat.completions.create(
>         model="gpt-6-luna",
>         messages=[
>             {"role": "system", "content": "Answer the following question accurately"},
>             {"role": "user", "content": inputs["question"]},
>         ],
>     )
>     return {"answer": response.choices[0].message.content.strip()}
>
> def correctness_evaluator(inputs: dict, outputs: dict, reference_outputs: dict):
>     evaluator = create_llm_as_judge(
>         prompt=CORRECTNESS_PROMPT,
>         model="openai:gpt-6.1-sol",
>         feedback_key="correctness",
>     )
>     return evaluator(
>         inputs=inputs,
>         outputs=outputs,
>         reference_outputs=reference_outputs
>     )
> ```
>
> ```ts TypeScript highlight={4,20-37} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { evaluate } from "langsmith/evaluation";
> import { wrapOpenAI } from "langsmith/wrappers/openai";
> import OpenAI from "openai";
> import { createLLMAsJudge, CORRECTNESS_PROMPT } from "openevals";
>
> const openaiClient = wrapOpenAI(new OpenAI());
>
> async function target(inputs: Record<string, any>): Promise<Record<string, any>> {
>   const question = String(inputs.question ?? "");
>   const resp = await openaiClient.chat.completions.create({
>     model: "gpt-6-luna",
>     messages: [
>       { role: "system", content: "Answer the following question accurately" },
>       { role: "user", content: question },
>     ],
>   });
>   return { answer: resp.choices[0].message.content?.trim() ?? "" };
> }
>
> const judge = createLLMAsJudge({
>   prompt: CORRECTNESS_PROMPT,
>   model: "openai:gpt-6.1-sol",
>   feedbackKey: "correctness",
> });
>
> async function correctnessEvaluator(run: {
>   inputs: Record<string, any>;
>   outputs: Record<string, any>;
>   referenceOutputs?: Record<string, any>;
> }) {
>   return judge({
>     inputs: run.inputs,
>     outputs: run.outputs,
>     // OpenEvals expects snake_case here:
>     reference_outputs: run.referenceOutputs,
>   });
> }
> ```
>
> ## 6.运行并查看结果
>
> 要运行评估实验，您将调用 `evaluate(...)`，其中：
>
> * 从您在 [Step 3](#3-create-a-dataset) 中创建的数据集中提取示例。
>
> * 将每个示例的输入从 [Step 4](#4-add-an-evaluator) 发送到您的目标函数。
>
> * 收集输出（模型的答案）。
>
> * 将输出连同 `reference_outputs` 从 [Step 5](#5-define-an-evaluator) 传递到评估器。
>
> * 将LangSmith中的所有结果记录为实验，以便您可以在UI中查看它们。
>
> 1. 将突出显示的代码添加到您的 `eval` 文件中：
>
> ```python Python highlight={33-49} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
>    from langsmith import Client, wrappers
>    from openai import OpenAI
>    from openevals.llm import create_llm_as_judge
>    from openevals.prompts import CORRECTNESS_PROMPT
>
>    # Wrap the OpenAI client for LangSmith tracing
>    openai_client = wrappers.wrap_openai(OpenAI())
>
>    # Define the application logic you want to evaluate inside a target function
>    # The SDK will automatically send the inputs from the dataset to your target function
>    def target(inputs: dict) -> dict:
>        response = openai_client.chat.completions.create(
>            model="gpt-6-luna",
>            messages=[
>                {"role": "system", "content": "Answer the following question accurately"},
>                {"role": "user", "content": inputs["question"]},
>            ],
>        )
>        return {"answer": response.choices[0].message.content.strip()}
>
>    def correctness_evaluator(inputs: dict, outputs: dict, reference_outputs: dict):
>        evaluator = create_llm_as_judge(
>            prompt=CORRECTNESS_PROMPT,
>            model="openai:gpt-6.1-sol",
>            feedback_key="correctness",
>        )
>        return evaluator(
>            inputs=inputs,
>            outputs=outputs,
>            reference_outputs=reference_outputs
>        )
>
>    # After running the evaluation, a link will be provided to view the results in langsmith
>    def main():
>        client = Client()
>        experiment_results = client.evaluate(
>            target,
>            data="Sample dataset",
>            evaluators=[
>                correctness_evaluator,
>                # can add multiple evaluators here
>            ],
>            experiment_prefix="first-eval-in-langsmith",
>            max_concurrency=2,
>        )
>        print(experiment_results)
>
>    if __name__ == "__main__":
>        main()
>    ```
>
> ```ts TypeScript highlight={39-55} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
>    import { evaluate } from "langsmith/evaluation";
>    import { wrapOpenAI } from "langsmith/wrappers/openai";   // helper to wrap OpenAI client
>    import OpenAI from "openai";                              // model provider
>    import { createLLMAsJudge, CORRECTNESS_PROMPT } from "openevals"; // evaluator tools
>
>    const openaiClient = wrapOpenAI(new OpenAI());
>
>    async function target(inputs: Record<string, any>): Promise<Record<string, any>> {
>    const question = String(inputs.question ?? "");
>    const resp = await openaiClient.chat.completions.create({
>        model: "gpt-6-luna",
>        messages: [
>        { role: "system", content: "Answer the following question accurately" },
>        { role: "user", content: question },
>        ],
>    });
>    return { answer: resp.choices[0].message.content?.trim() ?? "" };
>    }
>
>    const judge = createLLMAsJudge({
>    prompt: CORRECTNESS_PROMPT,
>    model: "openai:gpt-6.1-sol",
>    feedbackKey: "correctness",
>    });
>
>    async function correctnessEvaluator(run: {
>    inputs: Record<string, any>;
>    outputs: Record<string, any>;
>    referenceOutputs?: Record<string, any>;
>    }) {
>    return judge({
>        inputs: run.inputs,
>        outputs: run.outputs,
>        // OpenEvals expects snake_case here:
>        reference_outputs: run.referenceOutputs,
>    });
>    }
>
>    async function main() {
>    const datasetName = process.env.DATASET_NAME ?? "Sample dataset";
>
>    const results = await evaluate(target, {
>        data: datasetName,
>        evaluators: [correctnessEvaluator],
>        experimentPrefix: "first-eval-in-langsmith",
>        maxConcurrency: 2,
>    });
>
>    console.log(results);
>    }
>
>    main().catch((e) => {
>    console.error(e);
>    process.exit(1);
>    });
>    ```
>
> 2. 运行评估器：
>
> ```bash Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
>    python eval.py
>    ```
>
> ```bash TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
>    npx ts-node eval.ts
>    ```
>
> 3.您将收到一个链接，用于查看评估结果和实验结果的元数据：
>
> ```
>    View the evaluation results for experiment: 'first-eval-in-langsmith-00000000' at: https://smith.langchain.com/o/6551f9c4-2685-4a08-86b9-1b29643deb3d/datasets/e5fde557-c274-4e49-b39d-000000000000/compare?selectedSessions=70b11778-6a28-4cdb-be81-000000000000
>
>    <ExperimentResults first-eval-in-langsmith-00000000>
>    ```
>> 4. 按照评估运行输出中的链接访问 [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-evaluation-quickstart) 中的 **数据集和实验** 页面，并探索实验结果。这将引导您进入创建的实验，其中有一个表格显示**输入**、**参考输出**和**输出**。您可以选择一个数据集来打开结果的扩展视图。
>
> ![Experiment results in the UI after following the link.](https://mintcdn.com/langchain-5e9cc07a/DDMvkseOvrCjx9sx/langsmith/images/experiment-results-link-light.png?fit=max\&auto=format\&n=DDMvkseOvrCjx9sx\&q=85\&s=94341c15219e46866589140d87efb8f6)
>
> ## 后续步骤
>
> 以下是您接下来可能想要探索的一些主题：
>
> * [Evaluation concepts](/langsmith/evaluation-concepts) 提供了LangSmith 中评估关键术语的描述。
> * [OpenEvals README](https://github.com/langchain-ai/openevals) 查看所有可用的预构建评估器以及如何自定义它们。
> * [Define custom evaluators](/langsmith/code-evaluator-ui)。
> * [Python](https://reference.langchain.com/python/langsmith) 或 [TypeScript](https://reference.langchain.com/javascript/langsmith) SDK 参考，提供每个类和函数的全面描述。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/evaluation-quickstart.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。