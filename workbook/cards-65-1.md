# 65　AI 应用与智能体开发 · AI apps and agents　·　1/1

[65　AI 应用与智能体开发 · AI apps and agents](project-65.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p65)

**图解分册 · Illustrated volumes**　[65.01–65.21](cards-65-1.md)

开发带出处的展览问答助手 · Build a source-grounded exhibition assistant

原有图例保留原练习场景。先看图理解原理，再把自己的材料带入分级提示词。每张卡可独立练习。<br>
Earlier illustrations retain their own cases. Use them to read the principle, then bring your project to the prompts. Each card can be studied separately.

[65.01 任务边界和转人工 · Scope and escalation](#65-01) · [65.02 模型选择 · Model selection](#65-02) · [65.03 提示与上下文 · Instructions and context](#65-03) · [65.04 采样与输出控制 · Sampling controls](#65-04) · [65.05 资料入库 · Source ingestion](#65-05) · [65.06 文本表示 · Representations](#65-06) · [65.07 检索和重排 · Retrieval and ranking](#65-07) · [65.08 来源与拒答 · Attribution and abstention](#65-08) · [65.09 调用协议 · Tool interfaces](#65-09) · [65.10 状态与短期记忆 · State and working memory](#65-10) · [65.11 多步任务规划 · Planning](#65-11) · [65.12 人工确认 · Human approval](#65-12) · [65.13 多角色交接 · Agent handovers](#65-13) · [65.14 超时、重试与幂等 · Timeouts and retries](#65-14) · [65.15 受限运行环境 · Bounded execution](#65-15) · [65.16 盲测与回归 · Blind and regression tests](#65-16) · [65.17 调用轨迹与故障归因 · Traces and diagnosis](#65-17) · [65.18 成本与延迟 · Cost and latency](#65-18) · [65.19 界面反馈 · Response UI](#65-19) · [65.20 试用与上线 · Pilot and launch](#65-20) · [65.21 监测与停用 · Monitoring and retirement](#65-21)

<a id="65-01"></a>

## 65.01　任务边界和转人工 · Scope and escalation

**本节交付 · Deliverable**　允许与禁止动作清单 · allowed and excluded actions

[工作流 · Workflow](#x11-1a) · [智能体 · Agent](#x11-1b) · [角色提示 · Role prompt](#11-04) · [任务规格化 · Task specification](#08-02) · [升级路径 · Escalation path](#33-12)

<a id="x11-1a"></a>

### 工作流 · Workflow

[65.01　任务边界和转人工 · Scope and escalation](project-65.md#s01)　·　`x11-1a`

按固定顺序串起多个步骤。<br>
A fixed sequence of steps executed in order.

![工作流 · Workflow](figures/x11-1a.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以任务边界和转人工为例，用两句话对比“工作流 / 智能体”。哪一处体现工作流？

Build a source-grounded exhibition assistant. Contrast “Workflow / Agent” in scope and escalation in two sentences. Point to workflow.

**中阶 · Intermediate**　为任务边界和转人工做一份允许与禁止动作清单。把[我的材料]按“工作流 / 智能体”分列，标出需要同时考虑两者的地方。

Produce this evidence for scope and escalation — allowed and excluded actions. Sort [my material] under “Workflow / Agent”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的允许与禁止动作清单]。如果把“工作流 / 智能体”混用，哪项判断会变？用一个边界例、一项可观察证据解释工作流的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my allowed and excluded actions]. Which decision changes if “Workflow / Agent” are confused? Give a borderline case, an observable test for workflow and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　工作流 / 智能体。固定顺序利于复现，动态选路需要明确授权范围。

Workflow / Agent. Fixed steps support repeatability while dynamic choices need explicit bounds.

[↑ 65.01](#65-01) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-1b"></a>

### 智能体 · Agent

[65.01　任务边界和转人工 · Scope and escalation](project-65.md#s01)　·　`x11-1b`

能自主判断下一步并调用工具。<br>
An entity that decides next actions and uses tools.

![智能体 · Agent](figures/x11-1b.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以任务边界和转人工为例，用两句话对比“智能体 / 工作流”。哪一处体现智能体？

Build a source-grounded exhibition assistant. Contrast “Agent / Workflow” in scope and escalation in two sentences. Point to agent.

**中阶 · Intermediate**　为任务边界和转人工做一份允许与禁止动作清单。把[我的材料]按“智能体 / 工作流”分列，标出需要同时考虑两者的地方。

Produce this evidence for scope and escalation — allowed and excluded actions. Sort [my material] under “Agent / Workflow”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的允许与禁止动作清单]。如果把“智能体 / 工作流”混用，哪项判断会变？用一个边界例、一项可观察证据解释智能体的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my allowed and excluded actions]. Which decision changes if “Agent / Workflow” are confused? Give a borderline case, an observable test for agent and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　智能体 / 工作流。固定顺序利于复现，动态选路需要明确授权范围。

Agent / Workflow. Fixed steps support repeatability while dynamic choices need explicit bounds.

[↑ 65.01](#65-01) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-04"></a>

### 角色提示 · Role prompt

[65.01　任务边界和转人工 · Scope and escalation](project-65.md#s01)　·　`11.04`

限定智能体身份与能力边界的指令文本。<br>
Instruction text that bounds an agent’s identity and capabilities.

![角色提示 · Role prompt](figures/11-04.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“任务边界和转人工”这一步，用一个小例子说明角色提示。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show role prompt in a small example for scope and escalation. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出允许与禁止动作清单，标出角色提示的依据。原练习是“写明仅查询日程，同时把工具权限设为只读”。写出迁移到任务边界和转人工时必须改动的一个假设。

Use [my inputs] to produce this evidence — allowed and excluded actions. Mark an example of role prompt. Compare with the reference exercise “Specify calendar lookup only and set tool access to read-only”. Which assumption changes for scope and escalation?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的允许与禁止动作清单]。按“限定智能体身份与能力边界的指令文本”判断角色提示是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my allowed and excluded actions] for role prompt. Apply this definition — Instruction text that bounds an agent’s identity and capabilities. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　文字说明能引导回答，实际限制写入还需要权限控制。

Instructions guide behavior, while permissions enforce the write boundary.

[↑ 65.01](#65-01) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-02"></a>

### 任务规格化 · Task specification

[65.01　任务边界和转人工 · Scope and escalation](project-65.md#s01)　·　`08.02`

把模糊想法写成可执行说明。<br>
Turning a vague idea into an actionable brief.

![任务规格化 · Task specification](figures/08-02.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“任务边界和转人工”这一步，用一个小例子说明任务规格化。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show task specification in a small example for scope and escalation. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出允许与禁止动作清单，标出任务规格化的依据。原练习是“列出目标、输入、约束和验收标准”。写出迁移到任务边界和转人工时必须改动的一个假设。

Use [my inputs] to produce this evidence — allowed and excluded actions. Mark an example of task specification. Compare with the reference exercise “List goal, inputs, constraints, and acceptance criteria”. Which assumption changes for scope and escalation?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的允许与禁止动作清单]。按“把模糊想法写成可执行说明”判断任务规格化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my allowed and excluded actions] for task specification. Apply this definition — Turning a vague idea into an actionable brief. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　缺少边界时 AI 会自行补全错误条件。

Without limits the AI fills gaps with wrong assumptions.

[↑ 65.01](#65-01) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="33-12"></a>

### 升级路径 · Escalation path

[65.01　任务边界和转人工 · Scope and escalation](project-65.md#s01)　·　`33.12`

一线无法解决时转交专家的规则。<br>
The rule for handing unresolved cases to experts.

![升级路径 · Escalation path](figures/33-12.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“任务边界和转人工”这一步，用一个小例子说明升级路径。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show escalation path in a small example for scope and escalation. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出允许与禁止动作清单，标出升级路径的依据。原练习是“按给定服务规则标出升级条件和接手人，附已尝试步骤”。写出迁移到任务边界和转人工时必须改动的一个假设。

Use [my inputs] to produce this evidence — allowed and excluded actions. Mark an example of escalation path. Compare with the reference exercise “Use the service policy to mark escalation triggers, the next owner and steps already tried”. Which assumption changes for scope and escalation?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的允许与禁止动作清单]。按“一线无法解决时转交专家的规则”判断升级路径是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my allowed and excluded actions] for escalation path. Apply this definition — The rule for handing unresolved cases to experts. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　反复踢皮球会放大客户的不满情绪。

Repeated hand-offs amplify customer frustration.

[↑ 65.01](#65-01) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="65-02"></a>

## 65.02　模型选择 · Model selection

**本节交付 · Deliverable**　同题模型比较 · model comparison

[模型匹配 · Model fit](#08-03) · [评估基准 · Benchmark](#x08-8a) · [基线模型 · Baseline model](#39-01) · [混淆矩阵 · Confusion matrix](#39-10) · [推理延迟 · Inference latency](#39-13)

<a id="08-03"></a>

### 模型匹配 · Model fit

[65.02　模型选择 · Model selection](project-65.md#s02)　·　`08.03`

按任务难度选择合适模型。<br>
Choosing the model that matches task difficulty.

![模型匹配 · Model fit](figures/08-03.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“模型选择”这一步，用一个小例子说明模型匹配。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show model fit in a small example for model selection. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出同题模型比较，标出模型匹配的依据。原练习是“让候选工具处理同一页带表格的扫描件，比较错列数与耗时”。写出迁移到模型选择时必须改动的一个假设。

Use [my inputs] to produce this evidence — model comparison. Mark an example of model fit. Compare with the reference exercise “Run the same scanned table through each tool and compare column errors and elapsed time”. Which assumption changes for model selection?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的同题模型比较]。按“按任务难度选择合适模型”判断模型匹配是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my model comparison] for model fit. Apply this definition — Choosing the model that matches task difficulty. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　模型大小不能直接预测特定表格的还原效果。

Model size alone cannot predict performance on a particular layout.

[↑ 65.02](#65-02) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="x08-8a"></a>

### 评估基准 · Benchmark

[65.02　模型选择 · Model selection](project-65.md#s02)　·　`x08-8a`

衡量模型能力的标准化测试集。<br>
Standardized test set measuring model capabilities.

![评估基准 · Benchmark](figures/x08-8a.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以模型选择为例，用两句话对比“评估基准 / 回归测试”。哪一处体现评估基准？

Build a source-grounded exhibition assistant. Contrast “Benchmark / Regression testing” in model selection in two sentences. Point to benchmark.

**中阶 · Intermediate**　为模型选择做一份同题模型比较。把[我的材料]按“评估基准 / 回归测试”分列，标出需要同时考虑两者的地方。

Produce this evidence for model selection — model comparison. Sort [my material] under “Benchmark / Regression testing”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的同题模型比较]。如果把“评估基准 / 回归测试”混用，哪项判断会变？用一个边界例、一项可观察证据解释评估基准的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my model comparison]. Which decision changes if “Benchmark / Regression testing” are confused? Give a borderline case, an observable test for benchmark and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　评估基准 / 回归测试。综合分数改善时旧用例仍可能退步。

Benchmark / Regression testing. A higher aggregate score can hide a newly broken case.

[↑ 65.02](#65-02) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="39-01"></a>

### 基线模型 · Baseline model

[65.02　模型选择 · Model selection](project-65.md#s02)　·　`39.01`

不依赖复杂算法的简单参照模型。<br>
A simple reference model without complex algorithms.

![基线模型 · Baseline model](figures/39-01.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“模型选择”这一步，用一个小例子说明基线模型。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show baseline model in a small example for model selection. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出同题模型比较，标出基线模型的依据。原练习是“先跑随机猜测或均值预测再比较改进幅度”。写出迁移到模型选择时必须改动的一个假设。

Use [my inputs] to produce this evidence — model comparison. Mark an example of baseline model. Compare with the reference exercise “Run a random guess or mean prediction before comparing improvements”. Which assumption changes for model selection?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的同题模型比较]。按“不依赖复杂算法的简单参照模型”判断基线模型是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my model comparison] for baseline model. Apply this definition — A simple reference model without complex algorithms. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有参照就无法判断新模型是否真的有效。

Without a reference you cannot judge if a new model truly helps.

[↑ 65.02](#65-02) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="39-10"></a>

### 混淆矩阵 · Confusion matrix

[65.02　模型选择 · Model selection](project-65.md#s02)　·　`39.10`

展示各类别预测与实际对应关系的表格。<br>
A table showing predicted versus actual categories.

![混淆矩阵 · Confusion matrix](figures/39-10.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“模型选择”这一步，用一个小例子说明混淆矩阵。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show confusion matrix in a small example for model selection. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出同题模型比较，标出混淆矩阵的依据。原练习是“逐格查看哪两类最容易被搞混”。写出迁移到模型选择时必须改动的一个假设。

Use [my inputs] to produce this evidence — model comparison. Mark an example of confusion matrix. Compare with the reference exercise “Inspect which two classes are most often confused”. Which assumption changes for model selection?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的同题模型比较]。按“展示各类别预测与实际对应关系的表格”判断混淆矩阵是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my model comparison] for confusion matrix. Apply this definition — A table showing predicted versus actual categories. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看总体准确率会掩盖关键类别的错误。

Overall accuracy hides errors in critical classes.

[↑ 65.02](#65-02) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="39-13"></a>

### 推理延迟 · Inference latency

[65.02　模型选择 · Model selection](project-65.md#s02)　·　`39.13`

单次请求从输入到输出的耗时。<br>
Time from input to output for one request.

![推理延迟 · Inference latency](figures/39-13.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“模型选择”这一步，用一个小例子说明推理延迟。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show inference latency in a small example for model selection. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出同题模型比较，标出推理延迟的依据。原练习是“在目标硬件上实测P95延迟”。写出迁移到模型选择时必须改动的一个假设。

Use [my inputs] to produce this evidence — model comparison. Mark an example of inference latency. Compare with the reference exercise “Measure P95 latency on the target hardware”. Which assumption changes for model selection?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的同题模型比较]。按“单次请求从输入到输出的耗时”判断推理延迟是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my model comparison] for inference latency. Apply this definition — Time from input to output for one request. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　平均速度达标但尾部请求仍会超时。

Average speed passes while tail requests still time out.

[↑ 65.02](#65-02) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="65-03"></a>

## 65.03　提示与上下文 · Instructions and context

**本节交付 · Deliverable**　带段号的上下文样本 · numbered context

[提示词 · Prompt](#x08-1a) · [系统提示 · System prompt](#x08-1b) · [用户消息 · User message](#x08-2a) · [上下文窗口 · Context window](#x08-2b) · [角色限定 · Role scoping](#08-05) · [对照示例 · Contrastive examples](#08-06) · [优先级排序 · Priority ordering](#08-08)

<a id="x08-1a"></a>

### 提示词 · Prompt

[65.03　提示与上下文 · Instructions and context](project-65.md#s03)　·　`x08-1a`

给模型的任务指令文本。<br>
The instruction text given to the model.

![提示词 · Prompt](figures/x08-1a.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以提示与上下文为例，用两句话对比“提示词 / 系统提示”。哪一处体现提示词？

Build a source-grounded exhibition assistant. Contrast “Prompt / System prompt” in instructions and context in two sentences. Point to prompt.

**中阶 · Intermediate**　为提示与上下文做一份带段号的上下文样本。把[我的材料]按“提示词 / 系统提示”分列，标出需要同时考虑两者的地方。

Produce this evidence for instructions and context — numbered context. Sort [my material] under “Prompt / System prompt”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的带段号的上下文样本]。如果把“提示词 / 系统提示”混用，哪项判断会变？用一个边界例、一项可观察证据解释提示词的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my numbered context]. Which decision changes if “Prompt / System prompt” are confused? Give a borderline case, an observable test for prompt and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　提示词 / 系统提示。任务文字和预设约束的作用范围不同。

Prompt / System prompt. Task text and preset constraints operate at different scopes.

[↑ 65.03](#65-03) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="x08-1b"></a>

### 系统提示 · System prompt

[65.03　提示与上下文 · Instructions and context](project-65.md#s03)　·　`x08-1b`

预设的角色与规则设定。<br>
Predefined role and rule settings.

![系统提示 · System prompt](figures/x08-1b.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以提示与上下文为例，用两句话对比“系统提示 / 提示词”。哪一处体现系统提示？

Build a source-grounded exhibition assistant. Contrast “System prompt / Prompt” in instructions and context in two sentences. Point to system prompt.

**中阶 · Intermediate**　为提示与上下文做一份带段号的上下文样本。把[我的材料]按“系统提示 / 提示词”分列，标出需要同时考虑两者的地方。

Produce this evidence for instructions and context — numbered context. Sort [my material] under “System prompt / Prompt”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的带段号的上下文样本]。如果把“系统提示 / 提示词”混用，哪项判断会变？用一个边界例、一项可观察证据解释系统提示的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my numbered context]. Which decision changes if “System prompt / Prompt” are confused? Give a borderline case, an observable test for system prompt and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　系统提示 / 提示词。任务文字和预设约束的作用范围不同。

System prompt / Prompt. Task text and preset constraints operate at different scopes.

[↑ 65.03](#65-03) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="x08-2a"></a>

### 用户消息 · User message

[65.03　提示与上下文 · Instructions and context](project-65.md#s03)　·　`x08-2a`

当前这轮你输入的内容。<br>
Content you input in the current turn.

![用户消息 · User message](figures/x08-2a.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以提示与上下文为例，用两句话对比“用户消息 / 上下文窗口”。哪一处体现用户消息？

Build a source-grounded exhibition assistant. Contrast “User message / Context window” in instructions and context in two sentences. Point to user message.

**中阶 · Intermediate**　为提示与上下文做一份带段号的上下文样本。把[我的材料]按“用户消息 / 上下文窗口”分列，标出需要同时考虑两者的地方。

Produce this evidence for instructions and context — numbered context. Sort [my material] under “User message / Context window”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的带段号的上下文样本]。如果把“用户消息 / 上下文窗口”混用，哪项判断会变？用一个边界例、一项可观察证据解释用户消息的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my numbered context]. Which decision changes if “User message / Context window” are confused? Give a borderline case, an observable test for user message and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　用户消息 / 上下文窗口。长对话会占用容量，不能只统计最后一句。

User message / Context window. A long conversation takes space beyond the final message.

[↑ 65.03](#65-03) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="x08-2b"></a>

### 上下文窗口 · Context window

[65.03　提示与上下文 · Instructions and context](project-65.md#s03)　·　`x08-2b`

单次请求能容纳的上下文规模，按词元计。<br>
Maximum context length for one request, measured in tokens.

![上下文窗口 · Context window](figures/x08-2b.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以提示与上下文为例，用两句话对比“上下文窗口 / 用户消息”。哪一处体现上下文窗口？

Build a source-grounded exhibition assistant. Contrast “Context window / User message” in instructions and context in two sentences. Point to context window.

**中阶 · Intermediate**　为提示与上下文做一份带段号的上下文样本。把[我的材料]按“上下文窗口 / 用户消息”分列，标出需要同时考虑两者的地方。

Produce this evidence for instructions and context — numbered context. Sort [my material] under “Context window / User message”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的带段号的上下文样本]。如果把“上下文窗口 / 用户消息”混用，哪项判断会变？用一个边界例、一项可观察证据解释上下文窗口的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my numbered context]. Which decision changes if “Context window / User message” are confused? Give a borderline case, an observable test for context window and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　上下文窗口 / 用户消息。长对话会占用容量，不能只统计最后一句。

Context window / User message. A long conversation takes space beyond the final message.

[↑ 65.03](#65-03) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-05"></a>

### 角色限定 · Role scoping

[65.03　提示与上下文 · Instructions and context](project-65.md#s03)　·　`08.05`

限定 AI 的身份与能力范围。<br>
Defining the AI identity and capability boundary.

![角色限定 · Role scoping](figures/08-05.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“提示与上下文”这一步，用一个小例子说明角色限定。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show role scoping in a small example for instructions and context. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出带段号的上下文样本，标出角色限定的依据。原练习是“写明“你是面向新手的科普作者””。写出迁移到提示与上下文时必须改动的一个假设。

Use [my inputs] to produce this evidence — numbered context. Mark an example of role scoping. Compare with the reference exercise “Write “You are a science writer for beginners””. Which assumption changes for instructions and context?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的带段号的上下文样本]。按“限定 AI 的身份与能力范围”判断角色限定是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my numbered context] for role scoping. Apply this definition — Defining the AI identity and capability boundary. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　不限定角色时语气和专业度会漂移。

Without role limits tone and expertise drift.

[↑ 65.03](#65-03) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-06"></a>

### 对照示例 · Contrastive examples

[65.03　提示与上下文 · Instructions and context](project-65.md#s03)　·　`08.06`

用正确和错误样例界定标准。<br>
Setting standards with correct and wrong examples.

![对照示例 · Contrastive examples](figures/08-06.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“提示与上下文”这一步，用一个小例子说明对照示例。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show contrastive examples in a small example for instructions and context. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出带段号的上下文样本，标出对照示例的依据。原练习是“对照一句模糊要求和一句可检验的要求”。写出迁移到提示与上下文时必须改动的一个假设。

Use [my inputs] to produce this evidence — numbered context. Mark an example of contrastive examples. Compare with the reference exercise “Compare one vague instruction and one testable instruction”. Which assumption changes for instructions and context?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的带段号的上下文样本]。按“用正确和错误样例界定标准”判断对照示例是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my numbered context] for contrastive examples. Apply this definition — Setting standards with correct and wrong examples. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只说要求而不举例时理解会偏差。

Stating rules without examples leads to misinterpretation.

[↑ 65.03](#65-03) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-08"></a>

### 优先级排序 · Priority ordering

[65.03　提示与上下文 · Instructions and context](project-65.md#s03)　·　`08.08`

明确冲突要求中哪个优先。<br>
Declaring which conflicting requirement wins.

![优先级排序 · Priority ordering](figures/08-08.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“提示与上下文”这一步，用一个小例子说明优先级排序。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show priority ordering in a small example for instructions and context. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出带段号的上下文样本，标出优先级排序的依据。原练习是“写明“准确性高于简洁性””。写出迁移到提示与上下文时必须改动的一个假设。

Use [my inputs] to produce this evidence — numbered context. Mark an example of priority ordering. Compare with the reference exercise “State “Accuracy takes priority over brevity””. Which assumption changes for instructions and context?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的带段号的上下文样本]。按“明确冲突要求中哪个优先”判断优先级排序是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my numbered context] for priority ordering. Apply this definition — Declaring which conflicting requirement wins. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　不排序时模型随机取舍导致结果不稳定。

Without ranking the model picks arbitrarily and results vary.

[↑ 65.03](#65-03) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="65-04"></a>

## 65.04　采样与输出控制 · Sampling controls

**本节交付 · Deliverable**　两次输出差异表 · output diff

[温度参数 · Temperature](#x08-3a) · [最大生成长度 · Max tokens](#x08-3b) · [停止序列 · Stop sequence](#x08-4a) · [采样方法 · Sampling method](#x08-4b) · [结构化输出 · Structured output](#08-09)

<a id="x08-3a"></a>

### 温度参数 · Temperature

[65.04　采样与输出控制 · Sampling controls](project-65.md#s04)　·　`x08-3a`

控制输出随机性的数值设置。<br>
Numeric setting controlling output randomness.

![温度参数 · Temperature](figures/x08-3a.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以采样与输出控制为例，用两句话对比“温度参数 / 最大生成长度”。哪一处体现温度参数？

Build a source-grounded exhibition assistant. Contrast “Temperature / Max tokens” in sampling controls in two sentences. Point to temperature.

**中阶 · Intermediate**　为采样与输出控制做一份两次输出差异表。把[我的材料]按“温度参数 / 最大生成长度”分列，标出需要同时考虑两者的地方。

Produce this evidence for sampling controls — output diff. Sort [my material] under “Temperature / Max tokens”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的两次输出差异表]。如果把“温度参数 / 最大生成长度”混用，哪项判断会变？用一个边界例、一项可观察证据解释温度参数的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my output diff]. Which decision changes if “Temperature / Max tokens” are confused? Give a borderline case, an observable test for temperature and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　温度参数 / 最大生成长度。限制长度和调节随机性影响输出的不同方面。

Temperature / Max tokens. Length and randomness controls affect different properties.

[↑ 65.04](#65-04) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="x08-3b"></a>

### 最大生成长度 · Max tokens

[65.04　采样与输出控制 · Sampling controls](project-65.md#s04)　·　`x08-3b`

一次生成允许使用的词元数上限。<br>
Upper limit on generated tokens.

![最大生成长度 · Max tokens](figures/x08-3b.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以采样与输出控制为例，用两句话对比“最大生成长度 / 温度参数”。哪一处体现最大生成长度？

Build a source-grounded exhibition assistant. Contrast “Max tokens / Temperature” in sampling controls in two sentences. Point to max tokens.

**中阶 · Intermediate**　为采样与输出控制做一份两次输出差异表。把[我的材料]按“最大生成长度 / 温度参数”分列，标出需要同时考虑两者的地方。

Produce this evidence for sampling controls — output diff. Sort [my material] under “Max tokens / Temperature”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的两次输出差异表]。如果把“最大生成长度 / 温度参数”混用，哪项判断会变？用一个边界例、一项可观察证据解释最大生成长度的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my output diff]. Which decision changes if “Max tokens / Temperature” are confused? Give a borderline case, an observable test for max tokens and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　最大生成长度 / 温度参数。限制长度和调节随机性影响输出的不同方面。

Max tokens / Temperature. Length and randomness controls affect different properties.

[↑ 65.04](#65-04) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="x08-4a"></a>

### 停止序列 · Stop sequence

[65.04　采样与输出控制 · Sampling controls](project-65.md#s04)　·　`x08-4a`

遇到特定文字就提前结束。<br>
End early upon encountering specific text.

![停止序列 · Stop sequence](figures/x08-4a.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以采样与输出控制为例，用两句话对比“停止序列 / 采样方法”。哪一处体现停止序列？

Build a source-grounded exhibition assistant. Contrast “Stop sequence / Sampling method” in sampling controls in two sentences. Point to stop sequence.

**中阶 · Intermediate**　为采样与输出控制做一份两次输出差异表。把[我的材料]按“停止序列 / 采样方法”分列，标出需要同时考虑两者的地方。

Produce this evidence for sampling controls — output diff. Sort [my material] under “Stop sequence / Sampling method”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的两次输出差异表]。如果把“停止序列 / 采样方法”混用，哪项判断会变？用一个边界例、一项可观察证据解释停止序列的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my output diff]. Which decision changes if “Stop sequence / Sampling method” are confused? Give a borderline case, an observable test for stop sequence and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　停止序列 / 采样方法。选取下一个词元和决定何时结束是两个判断。

Stop sequence / Sampling method. Token selection and termination answer different questions.

[↑ 65.04](#65-04) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="x08-4b"></a>

### 采样方法 · Sampling method

[65.04　采样与输出控制 · Sampling controls](project-65.md#s04)　·　`x08-4b`

挑选下一个词的具体算法。<br>
Specific algorithm for selecting the next word.

![采样方法 · Sampling method](figures/x08-4b.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以采样与输出控制为例，用两句话对比“采样方法 / 停止序列”。哪一处体现采样方法？

Build a source-grounded exhibition assistant. Contrast “Sampling method / Stop sequence” in sampling controls in two sentences. Point to sampling method.

**中阶 · Intermediate**　为采样与输出控制做一份两次输出差异表。把[我的材料]按“采样方法 / 停止序列”分列，标出需要同时考虑两者的地方。

Produce this evidence for sampling controls — output diff. Sort [my material] under “Sampling method / Stop sequence”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的两次输出差异表]。如果把“采样方法 / 停止序列”混用，哪项判断会变？用一个边界例、一项可观察证据解释采样方法的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my output diff]. Which decision changes if “Sampling method / Stop sequence” are confused? Give a borderline case, an observable test for sampling method and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　采样方法 / 停止序列。选取下一个词元和决定何时结束是两个判断。

Sampling method / Stop sequence. Token selection and termination answer different questions.

[↑ 65.04](#65-04) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-09"></a>

### 结构化输出 · Structured output

[65.04　采样与输出控制 · Sampling controls](project-65.md#s04)　·　`08.09`

指定机器可读的返回格式。<br>
Requiring machine readable return format.

![结构化输出 · Structured output](figures/08-09.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“采样与输出控制”这一步，用一个小例子说明结构化输出。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show structured output in a small example for sampling controls. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出两次输出差异表，标出结构化输出的依据。原练习是“返回对象组成的 JSON 数组，每个对象都按给定字段名填写”。写出迁移到采样与输出控制时必须改动的一个假设。

Use [my inputs] to produce this evidence — output diff. Mark an example of structured output. Compare with the reference exercise “Return a JSON array of objects with the specified field names”. Which assumption changes for sampling controls?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的两次输出差异表]。按“指定机器可读的返回格式”判断结构化输出是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my output diff] for structured output. Apply this definition — Requiring machine readable return format. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　自由文本需要额外解析且易出错。

Free text needs extra parsing and is error prone.

[↑ 65.04](#65-04) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="65-05"></a>

## 65.05　资料入库 · Source ingestion

**本节交付 · Deliverable**　带版本的段落集 · versioned passages

[版面分析 · Layout analysis](#10-01) · [文本锚点 · Text anchor](#10-02) · [敏感字段遮蔽 · Sensitive field masking](#10-08) · [时效标记 · Expiry marker](#10-13) · [切块 · Chunking](#11-07)

<a id="10-01"></a>

### 版面分析 · Layout analysis

[65.05　资料入库 · Source ingestion](project-65.md#s05)　·　`10.01`

识别文字块、表格线和阅读顺序。<br>
Detecting text blocks, table lines and reading order.

![版面分析 · Layout analysis](figures/10-01.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“资料入库”这一步，用一个小例子说明版面分析。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show layout analysis in a small example for source ingestion. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出带版本的段落集，标出版面分析的依据。原练习是“先框出表格区域再逐格录入数字”。写出迁移到资料入库时必须改动的一个假设。

Use [my inputs] to produce this evidence — versioned passages. Mark an example of layout analysis. Compare with the reference exercise “Isolate the table region before transcribing each cell”. Which assumption changes for source ingestion?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的带版本的段落集]。按“识别文字块、表格线和阅读顺序”判断版面分析是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my versioned passages] for layout analysis. Apply this definition — Detecting text blocks, table lines and reading order. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直接线性读取会把行列数字错位。保留页码、列标题和原始单位。错列会让正确的数字也失去意义。

Linear reading misaligns row and column values. Keep page numbers, headers and units. A correct number in the wrong column is still misleading.

[↑ 65.05](#65-05) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="10-02"></a>

### 文本锚点 · Text anchor

[65.05　资料入库 · Source ingestion](project-65.md#s05)　·　`10.02`

能唯一指向某段内容的特征句。<br>
A distinctive phrase that pinpoints a passage.

![文本锚点 · Text anchor](figures/10-02.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“资料入库”这一步，用一个小例子说明文本锚点。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show text anchor in a small example for source ingestion. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出带版本的段落集，标出文本锚点的依据。原练习是“用原文关键短语做书签定位段落”。写出迁移到资料入库时必须改动的一个假设。

Use [my inputs] to produce this evidence — versioned passages. Mark an example of text anchor. Compare with the reference exercise “Bookmark the paragraph with its exact key phrase”. Which assumption changes for source ingestion?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的带版本的段落集]。按“能唯一指向某段内容的特征句”判断文本锚点是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my versioned passages] for text anchor. Apply this definition — A distinctive phrase that pinpoints a passage. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　靠页码定位在重排后会失效。

Page numbers break after reflow or repagination.

[↑ 65.05](#65-05) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="10-08"></a>

### 敏感字段遮蔽 · Sensitive field masking

[65.05　资料入库 · Source ingestion](project-65.md#s05)　·　`10.08`

隐藏姓名、证件号等个人信息。<br>
Hiding names, IDs and other personal data.

![敏感字段遮蔽 · Sensitive field masking](figures/10-08.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“资料入库”这一步，用一个小例子说明敏感字段遮蔽。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show sensitive field masking in a small example for source ingestion. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出带版本的段落集，标出敏感字段遮蔽的依据。原练习是“在共享副本中移除证件号并检查复制文字时能否取回”。写出迁移到资料入库时必须改动的一个假设。

Use [my inputs] to produce this evidence — versioned passages. Mark an example of sensitive field masking. Compare with the reference exercise “Remove ID numbers from the shared copy and check whether copying the text recovers them”. Which assumption changes for source ingestion?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的带版本的段落集]。按“隐藏姓名、证件号等个人信息”判断敏感字段遮蔽是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my versioned passages] for sensitive field masking. Apply this definition — Hiding names, IDs and other personal data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直接转发原文件会泄露个人信息。

Forwarding the original leaks personal information.

[↑ 65.05](#65-05) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="10-13"></a>

### 时效标记 · Expiry marker

[65.05　资料入库 · Source ingestion](project-65.md#s05)　·　`10.13`

注明内容有效截止日期。<br>
Stating when content stops being valid.

![时效标记 · Expiry marker](figures/10-13.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“资料入库”这一步，用一个小例子说明时效标记。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show expiry marker in a small example for source ingestion. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出带版本的段落集，标出时效标记的依据。原练习是“给每条知识加上复核日期”。写出迁移到资料入库时必须改动的一个假设。

Use [my inputs] to produce this evidence — versioned passages. Mark an example of expiry marker. Compare with the reference exercise “Add a review date to every entry”. Which assumption changes for source ingestion?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的带版本的段落集]。按“注明内容有效截止日期”判断时效标记是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my versioned passages] for expiry marker. Apply this definition — Stating when content stops being valid. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　过期规则继续被引用会引发错误。

Outdated rules keep getting applied by mistake.

[↑ 65.05](#65-05) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-07"></a>

### 切块 · Chunking

[65.05　资料入库 · Source ingestion](project-65.md#s05)　·　`11.07`

把长文档拆成适合检索的小段。<br>
Splitting long documents into small retrievable segments.

![切块 · Chunking](figures/11-07.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“资料入库”这一步，用一个小例子说明切块。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show chunking in a small example for source ingestion. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出带版本的段落集，标出切块的依据。原练习是“按段落和标题层级切分手册并保留上下文”。写出迁移到资料入库时必须改动的一个假设。

Use [my inputs] to produce this evidence — versioned passages. Mark an example of chunking. Compare with the reference exercise “Split the manual by paragraphs and headings while keeping context”. Which assumption changes for source ingestion?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的带版本的段落集]。按“把长文档拆成适合检索的小段”判断切块是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my versioned passages] for chunking. Apply this definition — Splitting long documents into small retrievable segments. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　整篇塞进检索会稀释关键词匹配精度。

Feeding whole documents into retrieval dilutes keyword match precision.

[↑ 65.05](#65-05) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="65-06"></a>

## 65.06　文本表示 · Representations

**本节交付 · Deliverable**　相近问法样本 · paraphrase set

[向量嵌入 · Embedding](#t65-02) · [嵌入向量 · Embedding vector](#39-06) · [语义相似度 · Semantic similarity](#x10-3a) · [编辑距离 · Edit distance](#x10-3b)

<a id="t65-02"></a>

### 向量嵌入 · Embedding

[65.06　文本表示 · Representations](project-65.md#s06)　·　`T65.02`

把内容表示为可比较的数值向量。<br>
Represent content as comparable vectors.

![向量嵌入 · Embedding](figures/px-65-02.png)

展签 → 向量 → 近邻 · Label → Vector → Neighbours

**初阶 · Beginner**　开发带出处的展览问答助手。用“展签 → 向量 → 近邻”演示向量嵌入，让我指出在哪一步可以看出效果。

Build a source-grounded exhibition assistant. Show embedding with “Label → Vector → Neighbours”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对文本表示，把“展签 → 向量 → 近邻”换成[我的材料]里的例子。保留向量嵌入的关键关系，做出相近问法样本并标一处可能失败的地方。

For representations, adapt “Label → Vector → Neighbours” to [my material]. Show how embedding works in the new case. Produce this evidence — paraphrase set. Mark one possible failure.

**高阶 · Advanced**　作为AI 评测工程师，审查[我的相近问法样本]中的向量嵌入。已知“距离接近仍需核对实体与日期”。比较“几点关门”和“闭馆时间”能否召回同一展签。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an AI evaluator, review embedding in [my paraphrase set]. Use this criterion — Similarity cannot confirm identity or date. Compare retrieval for two paraphrases of closing time. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　距离接近仍需核对实体与日期。

Similarity cannot confirm identity or date.

[↑ 65.06](#65-06) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="39-06"></a>

### 嵌入向量 · Embedding vector

[65.06　文本表示 · Representations](project-65.md#s06)　·　`39.06`

把词语映射到连续数值空间的表示。<br>
A continuous numeric representation of a word.

![嵌入向量 · Embedding vector](figures/39-06.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“文本表示”这一步，用一个小例子说明嵌入向量。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show embedding vector in a small example for representations. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出相近问法样本，标出嵌入向量的依据。原练习是“对比词频检索和向量检索对同义改写的命中结果”。写出迁移到文本表示时必须改动的一个假设。

Use [my inputs] to produce this evidence — paraphrase set. Mark an example of embedding vector. Compare with the reference exercise “Compare word-count and vector retrieval on paraphrases”. Which assumption changes for representations?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的相近问法样本]。按“把词语映射到连续数值空间的表示”判断嵌入向量是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my paraphrase set] for embedding vector. Apply this definition — A continuous numeric representation of a word. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有共同关键词的句子也可能在说同一件事。

Two sentences can mean the same thing without sharing keywords.

[↑ 65.06](#65-06) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="x10-3a"></a>

### 语义相似度 · Semantic similarity

[65.06　文本表示 · Representations](project-65.md#s06)　·　`x10-3a`

两句话意思接近的程度。<br>
How close two sentences are in meaning.

![语义相似度 · Semantic similarity](figures/x10-3a.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以文本表示为例，用两句话对比“语义相似度 / 编辑距离”。哪一处体现语义相似度？

Build a source-grounded exhibition assistant. Contrast “Semantic similarity / Edit distance” in representations in two sentences. Point to semantic similarity.

**中阶 · Intermediate**　为文本表示做一份相近问法样本。把[我的材料]按“语义相似度 / 编辑距离”分列，标出需要同时考虑两者的地方。

Produce this evidence for representations — paraphrase set. Sort [my material] under “Semantic similarity / Edit distance”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的相近问法样本]。如果把“语义相似度 / 编辑距离”混用，哪项判断会变？用一个边界例、一项可观察证据解释语义相似度的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my paraphrase set]. Which decision changes if “Semantic similarity / Edit distance” are confused? Give a borderline case, an observable test for semantic similarity and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　语义相似度 / 编辑距离。拼写相近可能意思不同，同义词也可能字形相差很大。

Semantic similarity / Edit distance. Close spellings can differ in meaning and synonyms can look unrelated.

[↑ 65.06](#65-06) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="x10-3b"></a>

### 编辑距离 · Edit distance

[65.06　文本表示 · Representations](project-65.md#s06)　·　`x10-3b`

增删改字符的最小操作数。<br>
Minimum character operations to transform one string.

![编辑距离 · Edit distance](figures/x10-3b.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以文本表示为例，用两句话对比“编辑距离 / 语义相似度”。哪一处体现编辑距离？

Build a source-grounded exhibition assistant. Contrast “Edit distance / Semantic similarity” in representations in two sentences. Point to edit distance.

**中阶 · Intermediate**　为文本表示做一份相近问法样本。把[我的材料]按“编辑距离 / 语义相似度”分列，标出需要同时考虑两者的地方。

Produce this evidence for representations — paraphrase set. Sort [my material] under “Edit distance / Semantic similarity”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的相近问法样本]。如果把“编辑距离 / 语义相似度”混用，哪项判断会变？用一个边界例、一项可观察证据解释编辑距离的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my paraphrase set]. Which decision changes if “Edit distance / Semantic similarity” are confused? Give a borderline case, an observable test for edit distance and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　编辑距离 / 语义相似度。拼写相近可能意思不同，同义词也可能字形相差很大。

Edit distance / Semantic similarity. Close spellings can differ in meaning and synonyms can look unrelated.

[↑ 65.06](#65-06) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="65-07"></a>

## 65.07　检索和重排 · Retrieval and ranking

**本节交付 · Deliverable**　前五段检索记录 · top five hits

[检索增强生成 · Retrieval-augmented generation (RAG)](#11-06) · [语义检索 · Semantic search](#x11-5a) · [关键词检索 · Keyword search](#x11-5b) · [重排序 · Re-ranking](#x11-6a) · [召回 · Retrieval](#x11-6b) · [倒排索引 · Inverted index](#t69-02) · [混合检索 · Hybrid search](#t69-03)

<a id="11-06"></a>

### 检索增强生成 · Retrieval-augmented generation (RAG)

[65.07　检索和重排 · Retrieval and ranking](project-65.md#s07)　·　`11.06`

先查资料库再据此作答的技术。<br>
A technique that retrieves documents before generating answers.

![检索增强生成 · Retrieval-augmented generation (RAG)](figures/11-06.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“检索和重排”这一步，用一个小例子说明检索增强生成。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show retrieval-augmented generation (RAG) in a small example for retrieval and ranking. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出前五段检索记录，标出检索增强生成的依据。原练习是“把政策文档接入向量库供客服智能体检索”。写出迁移到检索和重排时必须改动的一个假设。

Use [my inputs] to produce this evidence — top five hits. Mark an example of retrieval-augmented generation (RAG). Compare with the reference exercise “Index policy documents into a vector store for the support agent”. Which assumption changes for retrieval and ranking?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的前五段检索记录]。按“先查资料库再据此作答的技术”判断检索增强生成是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my top five hits] for retrieval-augmented generation (RAG). Apply this definition — A technique that retrieves documents before generating answers. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　纯靠模型记忆回答容易编造不存在的条款。

Answering from model memory alone risks inventing nonexistent clauses.

[↑ 65.07](#65-07) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-5a"></a>

### 语义检索 · Semantic search

[65.07　检索和重排 · Retrieval and ranking](project-65.md#s07)　·　`x11-5a`

按意思相近找内容。<br>
Finds content by meaning similarity.

![语义检索 · Semantic search](figures/x11-5a.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以检索和重排为例，用两句话对比“语义检索 / 关键词检索”。哪一处体现语义检索？

Build a source-grounded exhibition assistant. Contrast “Semantic search / Keyword search” in retrieval and ranking in two sentences. Point to semantic search.

**中阶 · Intermediate**　为检索和重排做一份前五段检索记录。把[我的材料]按“语义检索 / 关键词检索”分列，标出需要同时考虑两者的地方。

Produce this evidence for retrieval and ranking — top five hits. Sort [my material] under “Semantic search / Keyword search”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的前五段检索记录]。如果把“语义检索 / 关键词检索”混用，哪项判断会变？用一个边界例、一项可观察证据解释语义检索的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my top five hits]. Which decision changes if “Semantic search / Keyword search” are confused? Give a borderline case, an observable test for semantic search and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　语义检索 / 关键词检索。语义检索覆盖近义表达，关键词便于保留确切编号。

Semantic search / Keyword search. Meaning helps find paraphrases while terms help preserve exact IDs.

[↑ 65.07](#65-07) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-5b"></a>

### 关键词检索 · Keyword search

[65.07　检索和重排 · Retrieval and ranking](project-65.md#s07)　·　`x11-5b`

按字面匹配找内容。<br>
Finds content by exact word matching.

![关键词检索 · Keyword search](figures/x11-5b.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以检索和重排为例，用两句话对比“关键词检索 / 语义检索”。哪一处体现关键词检索？

Build a source-grounded exhibition assistant. Contrast “Keyword search / Semantic search” in retrieval and ranking in two sentences. Point to keyword search.

**中阶 · Intermediate**　为检索和重排做一份前五段检索记录。把[我的材料]按“关键词检索 / 语义检索”分列，标出需要同时考虑两者的地方。

Produce this evidence for retrieval and ranking — top five hits. Sort [my material] under “Keyword search / Semantic search”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的前五段检索记录]。如果把“关键词检索 / 语义检索”混用，哪项判断会变？用一个边界例、一项可观察证据解释关键词检索的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my top five hits]. Which decision changes if “Keyword search / Semantic search” are confused? Give a borderline case, an observable test for keyword search and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　关键词检索 / 语义检索。语义检索覆盖近义表达，关键词便于保留确切编号。

Keyword search / Semantic search. Meaning helps find paraphrases while terms help preserve exact IDs.

[↑ 65.07](#65-07) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-6a"></a>

### 重排序 · Re-ranking

[65.07　检索和重排 · Retrieval and ranking](project-65.md#s07)　·　`x11-6a`

对初筛结果再精排。<br>
Refines an initial result list by relevance.

![重排序 · Re-ranking](figures/x11-6a.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以检索和重排为例，用两句话对比“重排序 / 召回”。哪一处体现重排序？

Build a source-grounded exhibition assistant. Contrast “Re-ranking / Retrieval” in retrieval and ranking in two sentences. Point to re-ranking.

**中阶 · Intermediate**　为检索和重排做一份前五段检索记录。把[我的材料]按“重排序 / 召回”分列，标出需要同时考虑两者的地方。

Produce this evidence for retrieval and ranking — top five hits. Sort [my material] under “Re-ranking / Retrieval”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的前五段检索记录]。如果把“重排序 / 召回”混用，哪项判断会变？用一个边界例、一项可观察证据解释重排序的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my top five hits]. Which decision changes if “Re-ranking / Retrieval” are confused? Give a borderline case, an observable test for re-ranking and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　重排序 / 召回。初选漏掉的材料无法靠重排找回。

Re-ranking / Retrieval. Reranking cannot recover an absent candidate.

[↑ 65.07](#65-07) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-6b"></a>

### 召回 · Retrieval

[65.07　检索和重排 · Retrieval and ranking](project-65.md#s07)　·　`x11-6b`

先粗筛出一批候选。<br>
Coarsely pulls a candidate set from the corpus.

![召回 · Retrieval](figures/x11-6b.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以检索和重排为例，用两句话对比“召回 / 重排序”。哪一处体现召回？

Build a source-grounded exhibition assistant. Contrast “Retrieval / Re-ranking” in retrieval and ranking in two sentences. Point to retrieval.

**中阶 · Intermediate**　为检索和重排做一份前五段检索记录。把[我的材料]按“召回 / 重排序”分列，标出需要同时考虑两者的地方。

Produce this evidence for retrieval and ranking — top five hits. Sort [my material] under “Retrieval / Re-ranking”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的前五段检索记录]。如果把“召回 / 重排序”混用，哪项判断会变？用一个边界例、一项可观察证据解释召回的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my top five hits]. Which decision changes if “Retrieval / Re-ranking” are confused? Give a borderline case, an observable test for retrieval and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　召回 / 重排序。初选漏掉的材料无法靠重排找回。

Retrieval / Re-ranking. Reranking cannot recover an absent candidate.

[↑ 65.07](#65-07) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="t69-02"></a>

### 倒排索引 · Inverted index

[65.07　检索和重排 · Retrieval and ranking](project-65.md#s07)　·　`T69.02`

从词项反查含它的文档。<br>
Map a term to matching documents.

![倒排索引 · Inverted index](figures/px-69-02.png)

关键词 → 文档号 → 定位 · Map → 2, 5 → Passage

**初阶 · Beginner**　开发带出处的展览问答助手。用“关键词 → 文档号 → 定位”演示倒排索引，让我指出在哪一步可以看出效果。

Build a source-grounded exhibition assistant. Show inverted index with “Map → 2, 5 → Passage”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对检索和重排，把“关键词 → 文档号 → 定位”换成[我的材料]里的例子。保留倒排索引的关键关系，做出前五段检索记录并标一处可能失败的地方。

For retrieval and ranking, adapt “Map → 2, 5 → Passage” to [my material]. Show how inverted index works in the new case. Produce this evidence — top five hits. Mark one possible failure.

**高阶 · Advanced**　作为AI 评测工程师，审查[我的前五段检索记录]中的倒排索引。已知“检索速度和结果相关性须分开测”。手工为三段文字建词到段号的表。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an AI evaluator, review inverted index in [my top five hits]. Use this criterion — Test speed and relevance separately. Build a term-to-passage table for three paragraphs. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　检索速度和结果相关性须分开测。

Test speed and relevance separately.

[↑ 65.07](#65-07) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="t69-03"></a>

### 混合检索 · Hybrid search

[65.07　检索和重排 · Retrieval and ranking](project-65.md#s07)　·　`T69.03`

合并词面匹配与语义结果。<br>
Combine lexical and semantic matches.

![混合检索 · Hybrid search](figures/px-69-03.png)

两路 → 合并 → 去重 · Two lists → Merge → Unique

**初阶 · Beginner**　开发带出处的展览问答助手。用“两路 → 合并 → 去重”演示混合检索，让我指出在哪一步可以看出效果。

Build a source-grounded exhibition assistant. Show hybrid search with “Two lists → Merge → Unique”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对检索和重排，把“两路 → 合并 → 去重”换成[我的材料]里的例子。保留混合检索的关键关系，做出前五段检索记录并标一处可能失败的地方。

For retrieval and ranking, adapt “Two lists → Merge → Unique” to [my material]. Show how hybrid search works in the new case. Produce this evidence — top five hits. Mark one possible failure.

**高阶 · Advanced**　作为AI 评测工程师，审查[我的前五段检索记录]中的混合检索。已知“精确编号与模糊问法需要不同匹配”。比较关键词和向量两路命中交集并去重。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an AI evaluator, review hybrid search in [my top five hits]. Use this criterion — IDs and paraphrases need different signals. Compare lexical and vector overlap and merge duplicates. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　精确编号与模糊问法需要不同匹配。

IDs and paraphrases need different signals.

[↑ 65.07](#65-07) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="65-08"></a>

## 65.08　来源与拒答 · Attribution and abstention

**本节交付 · Deliverable**　应答与拒答对照 · answer and abstention pair

[依据性 · Groundedness](#t65-03) · [拒答条件 · Abstention rule](#t65-04) · [依据材料作答 · Grounding](#08-04) · [幻觉检测 · Hallucination detection](#08-14) · [答案溯源 · Answer sourcing](#10-11)

<a id="t65-03"></a>

### 依据性 · Groundedness

[65.08　来源与拒答 · Attribution and abstention](project-65.md#s08)　·　`T65.03`

回答中每个断言在材料中有支持。<br>
Check support for each claim in supplied evidence.

![依据性 · Groundedness](figures/px-65-03.png)

回答 → 主张 → 原句 · Answer → Claim → Passage

**初阶 · Beginner**　开发带出处的展览问答助手。用“回答 → 主张 → 原句”演示依据性，让我指出在哪一步可以看出效果。

Build a source-grounded exhibition assistant. Show groundedness with “Answer → Claim → Passage”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对来源与拒答，把“回答 → 主张 → 原句”换成[我的材料]里的例子。保留依据性的关键关系，做出应答与拒答对照并标一处可能失败的地方。

For attribution and abstention, adapt “Answer → Claim → Passage” to [my material]. Show how groundedness works in the new case. Produce this evidence — answer and abstention pair. Mark one possible failure.

**高阶 · Advanced**　作为AI 评测工程师，审查[我的应答与拒答对照]中的依据性。已知“引用存在不等于主张成立”。把回答拆成两项主张，逐项连到段号。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an AI evaluator, review groundedness in [my answer and abstention pair]. Use this criterion — A citation may not support the claim. Split the answer into two claims and attach evidence to each. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　引用存在不等于主张成立。

A citation may not support the claim.

[↑ 65.08](#65-08) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="t65-04"></a>

### 拒答条件 · Abstention rule

[65.08　来源与拒答 · Attribution and abstention](project-65.md#s08)　·　`T65.04`

事先约定何时保留未知。<br>
Decide when to withhold an answer.

![拒答条件 · Abstention rule](figures/px-65-04.png)

缺资料 → 说明 → 转交 · Gap → Explain → Refer

**初阶 · Beginner**　开发带出处的展览问答助手。用“缺资料 → 说明 → 转交”演示拒答条件，让我指出在哪一步可以看出效果。

Build a source-grounded exhibition assistant. Show abstention rule with “Gap → Explain → Refer”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对来源与拒答，把“缺资料 → 说明 → 转交”换成[我的材料]里的例子。保留拒答条件的关键关系，做出应答与拒答对照并标一处可能失败的地方。

For attribution and abstention, adapt “Gap → Explain → Refer” to [my material]. Show how abstention rule works in the new case. Produce this evidence — answer and abstention pair. Mark one possible failure.

**高阶 · Advanced**　作为AI 评测工程师，审查[我的应答与拒答对照]中的拒答条件。已知“能明确表达不确定性有助于复核”。两份展签的时间冲突，明确待核实的来源。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an AI evaluator, review abstention rule in [my answer and abstention pair]. Use this criterion — Explicit uncertainty helps review. Identify what must be verified when two schedules disagree. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　能明确表达不确定性有助于复核。

Explicit uncertainty helps review.

[↑ 65.08](#65-08) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-04"></a>

### 依据材料作答 · Grounding

[65.08　来源与拒答 · Attribution and abstention](project-65.md#s08)　·　`08.04`

用可核对的材料约束回答。<br>
Tying an answer to verifiable evidence.

![依据材料作答 · Grounding](figures/08-04.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“来源与拒答”这一步，用一个小例子说明依据材料作答。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show grounding in a small example for attribution and abstention. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出应答与拒答对照，标出依据材料作答的依据。原练习是“粘贴产品手册段落并要求据此回答”。写出迁移到来源与拒答时必须改动的一个假设。

Use [my inputs] to produce this evidence — answer and abstention pair. Mark an example of grounding. Compare with the reference exercise “Paste the manual section and require answers based on it”. Which assumption changes for attribution and abstention?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的应答与拒答对照]。按“用可核对的材料约束回答”判断依据材料作答是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my answer and abstention pair] for grounding. Apply this definition — Tying an answer to verifiable evidence. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　缺少依据时容易把常见参数误当成本品规格。

Without evidence, a typical specification can be mistaken for this product’s actual value.

[↑ 65.08](#65-08) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-14"></a>

### 幻觉检测 · Hallucination detection

[65.08　来源与拒答 · Attribution and abstention](project-65.md#s08)　·　`08.14`

识别模型编造的不可靠内容。<br>
Spotting fabricated unreliable content.

![幻觉检测 · Hallucination detection](figures/08-14.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“来源与拒答”这一步，用一个小例子说明幻觉检测。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show hallucination detection in a small example for attribution and abstention. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出应答与拒答对照，标出幻觉检测的依据。原练习是“核对引用来源和数据是否真实存在”。写出迁移到来源与拒答时必须改动的一个假设。

Use [my inputs] to produce this evidence — answer and abstention pair. Mark an example of hallucination detection. Compare with the reference exercise “Verify cited sources and figures actually exist”. Which assumption changes for attribution and abstention?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的应答与拒答对照]。按“识别模型编造的不可靠内容”判断幻觉检测是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my answer and abstention pair] for hallucination detection. Apply this definition — Spotting fabricated unreliable content. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　未核实就采纳会把假数据写进报告。

Adopting unchecked facts puts fake data into reports.

[↑ 65.08](#65-08) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="10-11"></a>

### 答案溯源 · Answer sourcing

[65.08　来源与拒答 · Attribution and abstention](project-65.md#s08)　·　`10.11`

标明回答来自哪份文档。<br>
Citing which document supports the answer.

![答案溯源 · Answer sourcing](figures/10-11.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“来源与拒答”这一步，用一个小例子说明答案溯源。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show answer sourcing in a small example for attribution and abstention. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出应答与拒答对照，标出答案溯源的依据。原练习是“在每条答复后附来源文件名”。写出迁移到来源与拒答时必须改动的一个假设。

Use [my inputs] to produce this evidence — answer and abstention pair. Mark an example of answer sourcing. Compare with the reference exercise “Append the source filename after each reply”. Which assumption changes for attribution and abstention?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的应答与拒答对照]。按“标明回答来自哪份文档”判断答案溯源是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my answer and abstention pair] for answer sourcing. Apply this definition — Citing which document supports the answer. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有出处就无法验证和更新。

Uncited answers are hard to verify and update.

[↑ 65.08](#65-08) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="65-09"></a>

## 65.09　调用协议 · Tool interfaces

**本节交付 · Deliverable**　只读调用样例 · read-only request

[工具契约 · Tool contract](#t65-01) · [连接器 · Connector](#11-01) · [工具选择 · Tool selection](#x11-4a) · [工具调用 · Tool invocation](#x11-4b) · [参数校验 · Parameter validation](#11-05) · [契约测试 · Contract test](#06-14)

<a id="t65-01"></a>

### 工具契约 · Tool contract

[65.09　调用协议 · Tool interfaces](project-65.md#s09)　·　`T65.01`

明确调用所需参数、结果和错误。<br>
Define arguments, results and errors.

![工具契约 · Tool contract](figures/px-65-01.png)

展品号 → 查询 → 记录 · ID → Lookup → Record

**初阶 · Beginner**　开发带出处的展览问答助手。用“展品号 → 查询 → 记录”演示工具契约，让我指出在哪一步可以看出效果。

Build a source-grounded exhibition assistant. Show tool contract with “ID → Lookup → Record”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对调用协议，把“展品号 → 查询 → 记录”换成[我的材料]里的例子。保留工具契约的关键关系，做出只读调用样例并标一处可能失败的地方。

For tool interfaces, adapt “ID → Lookup → Record” to [my material]. Show how tool contract works in the new case. Produce this evidence — read-only request. Mark one possible failure.

**高阶 · Advanced**　作为AI 评测工程师，审查[我的只读调用样例]中的工具契约。已知“说明缺参时如何停下可避免臆造值”。给只读查询传入缺编号的对象，说明拒绝发生在哪层。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an AI evaluator, review tool contract in [my read-only request]. Use this criterion — Explicit missing-input handling prevents guessed values. Pass a missing ID to the read-only lookup and locate rejection. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　说明缺参时如何停下可避免臆造值。

Explicit missing-input handling prevents guessed values.

[↑ 65.09](#65-09) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-01"></a>

### 连接器 · Connector

[65.09　调用协议 · Tool interfaces](project-65.md#s09)　·　`11.01`

把两个软件接口对接起来的中间件。<br>
The middleware that links two software APIs.

![连接器 · Connector](figures/11-01.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“调用协议”这一步，用一个小例子说明连接器。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show connector in a small example for tool interfaces. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出只读调用样例，标出连接器的依据。原练习是“在流程平台里添加 CRM 与邮件的连接器”。写出迁移到调用协议时必须改动的一个假设。

Use [my inputs] to produce this evidence — read-only request. Mark an example of connector. Compare with the reference exercise “Add a connector between the CRM and email in the workflow platform”. Which assumption changes for tool interfaces?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的只读调用样例]。按“把两个软件接口对接起来的中间件”判断连接器是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my read-only request] for connector. Apply this definition — The middleware that links two software APIs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　预先核对对接字段和授权范围，可以减少录入错误与多余访问。明确唯一标识、重试和人工复核条件。重复运行不能产生重复记录。

Checking field mappings and permissions reduces entry errors and unnecessary access. Define a unique key, retry behavior and review conditions to prevent duplicate rows.

[↑ 65.09](#65-09) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-4a"></a>

### 工具选择 · Tool selection

[65.09　调用协议 · Tool interfaces](project-65.md#s09)　·　`x11-4a`

从可用工具里挑出该用的。<br>
Choosing which available tool to use.

![工具选择 · Tool selection](figures/x11-4a.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以调用协议为例，用两句话对比“工具选择 / 工具调用”。哪一处体现工具选择？

Build a source-grounded exhibition assistant. Contrast “Tool selection / Tool invocation” in tool interfaces in two sentences. Point to tool selection.

**中阶 · Intermediate**　为调用协议做一份只读调用样例。把[我的材料]按“工具选择 / 工具调用”分列，标出需要同时考虑两者的地方。

Produce this evidence for tool interfaces — read-only request. Sort [my material] under “Tool selection / Tool invocation”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的只读调用样例]。如果把“工具选择 / 工具调用”混用，哪项判断会变？用一个边界例、一项可观察证据解释工具选择的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my read-only request]. Which decision changes if “Tool selection / Tool invocation” are confused? Give a borderline case, an observable test for tool selection and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　工具选择 / 工具调用。选对工具之后还要核对输入参数。

Tool selection / Tool invocation. Choosing the tool does not validate its arguments.

[↑ 65.09](#65-09) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-4b"></a>

### 工具调用 · Tool invocation

[65.09　调用协议 · Tool interfaces](project-65.md#s09)　·　`x11-4b`

实际发起调用并传入参数。<br>
Actually calling the tool with its parameters.

![工具调用 · Tool invocation](figures/x11-4b.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以调用协议为例，用两句话对比“工具调用 / 工具选择”。哪一处体现工具调用？

Build a source-grounded exhibition assistant. Contrast “Tool invocation / Tool selection” in tool interfaces in two sentences. Point to tool invocation.

**中阶 · Intermediate**　为调用协议做一份只读调用样例。把[我的材料]按“工具调用 / 工具选择”分列，标出需要同时考虑两者的地方。

Produce this evidence for tool interfaces — read-only request. Sort [my material] under “Tool invocation / Tool selection”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的只读调用样例]。如果把“工具调用 / 工具选择”混用，哪项判断会变？用一个边界例、一项可观察证据解释工具调用的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my read-only request]. Which decision changes if “Tool invocation / Tool selection” are confused? Give a borderline case, an observable test for tool invocation and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　工具调用 / 工具选择。选对工具之后还要核对输入参数。

Tool invocation / Tool selection. Choosing the tool does not validate its arguments.

[↑ 65.09](#65-09) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-05"></a>

### 参数校验 · Parameter validation

[65.09　调用协议 · Tool interfaces](project-65.md#s09)　·　`11.05`

检查工具入参类型取值范围是否合法。<br>
Checking that tool inputs have valid types and ranges.

![参数校验 · Parameter validation](figures/11-05.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“调用协议”这一步，用一个小例子说明参数校验。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show parameter validation in a small example for tool interfaces. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出只读调用样例，标出参数校验的依据。原练习是“在调用前用模式校验日期格式与必填字段”。写出迁移到调用协议时必须改动的一个假设。

Use [my inputs] to produce this evidence — read-only request. Mark an example of parameter validation. Compare with the reference exercise “Validate date formats and required fields against a schema before calling”. Which assumption changes for tool interfaces?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的只读调用样例]。按“检查工具入参类型取值范围是否合法”判断参数校验是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my read-only request] for parameter validation. Apply this definition — Checking that tool inputs have valid types and ranges. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　非法参数会让工具报错或写入脏数据。

Invalid parameters cause tool errors or dirty data writes.

[↑ 65.09](#65-09) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-14"></a>

### 契约测试 · Contract test

[65.09　调用协议 · Tool interfaces](project-65.md#s09)　·　`06.14`

验证提供方与消费方约定一致的测试。<br>
Test verifying provider and consumer agree on contract.

![契约测试 · Contract test](figures/06-14.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“调用协议”这一步，用一个小例子说明契约测试。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show contract test in a small example for tool interfaces. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出只读调用样例，标出契约测试的依据。原练习是“用 OpenAPI 规范生成客户端桩做集成校验”。写出迁移到调用协议时必须改动的一个假设。

Use [my inputs] to produce this evidence — read-only request. Mark an example of contract test. Compare with the reference exercise “Generate client stubs from OpenAPI spec for integration checks”. Which assumption changes for tool interfaces?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的只读调用样例]。按“验证提供方与消费方约定一致的测试”判断契约测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my read-only request] for contract test. Apply this definition — Test verifying provider and consumer agree on contract. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　接口悄悄改字段名导致线上调用静默失败。

Silent field renames cause silent production call failures.

[↑ 65.09](#65-09) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="65-10"></a>

## 65.10　状态与短期记忆 · State and working memory

**本节交付 · Deliverable**　跨轮状态表 · turn history

[检查点 · Checkpoint](#11-08) · [上下文交接 · Context handoff](#08-12) · [内存状态 · In-memory state](#o16-25) · [状态机 · State machine](#o16-64)

<a id="11-08"></a>

### 检查点 · Checkpoint

[65.10　状态与短期记忆 · State and working memory](project-65.md#s10)　·　`11.08`

记录流程已完成的步骤以便中断后恢复。<br>
A record of completed steps so a run can resume after interruption.

![检查点 · Checkpoint](figures/11-08.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“状态与短期记忆”这一步，用一个小例子说明检查点。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show checkpoint in a small example for state and working memory. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出跨轮状态表，标出检查点的依据。原练习是“每步完成后把状态写入持久化存储”。写出迁移到状态与短期记忆时必须改动的一个假设。

Use [my inputs] to produce this evidence — turn history. Mark an example of checkpoint. Compare with the reference exercise “Write state to durable storage after each step completes”. Which assumption changes for state and working memory?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的跨轮状态表]。按“记录流程已完成的步骤以便中断后恢复”判断检查点是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my turn history] for checkpoint. Apply this definition — A record of completed steps so a run can resume after interruption. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　中途失败后从头重跑会重复执行副作用操作。

Re-running from scratch after failure repeats side-effectful operations.

[↑ 65.10](#65-10) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-12"></a>

### 上下文交接 · Context handoff

[65.10　状态与短期记忆 · State and working memory](project-65.md#s10)　·　`08.12`

跨会话传递必要背景信息。<br>
Carrying essential context across sessions.

![上下文交接 · Context handoff](figures/08-12.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“状态与短期记忆”这一步，用一个小例子说明上下文交接。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show context handoff in a small example for state and working memory. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出跨轮状态表，标出上下文交接的依据。原练习是“在新对话开头附上上一轮结论摘要”。写出迁移到状态与短期记忆时必须改动的一个假设。

Use [my inputs] to produce this evidence — turn history. Mark an example of context handoff. Compare with the reference exercise “Start the new chat with a summary of prior conclusions”. Which assumption changes for state and working memory?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的跨轮状态表]。按“跨会话传递必要背景信息”判断上下文交接是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my turn history] for context handoff. Apply this definition — Carrying essential context across sessions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　丢失上下文会让 AI 重复已否定的方案。

Lost context makes the AI repeat rejected options.

[↑ 65.10](#65-10) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-25"></a>

### 内存状态 · In-memory state

[65.10　状态与短期记忆 · State and working memory](project-65.md#s10)　·　`o16.25`

只在当前运行环境中保留的数据。<br>
Data retained in the current running instance.

![内存状态 · In-memory state](../06-编程与数据/16-小工具开发/figures/16-25.png)

图例练习 · Illustration exercise<br>
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。 说明名单保存在哪。仅在当前页面变量中维护结果，不写持久存储。<br>
Build an offline web grouper. Take one name per line, skip blanks and alternate between two groups. Keep duplicates. Explain where names live. Keep results in page variables without persistent storage.

**初阶 · Beginner**　开发带出处的展览问答助手。在“状态与短期记忆”这一步，用一个小例子说明内存状态。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show in-memory state in a small example for state and working memory. Name a clue I can find in the result.

**中阶 · Intermediate**　把“只在当前运行环境中保留的数据”用在[我的跨轮状态表]里。给出运用内存状态之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my turn history] — Data retained in the current running instance. Show before and after versions for in-memory state. Mark one change and explain how to check it.

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的跨轮状态表]。按“只在当前运行环境中保留的数据”判断内存状态是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my turn history] for in-memory state. Apply this definition — Data retained in the current running instance. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 短期任务无需跨会话保留名单。

In the illustrated case — A short task needs no cross-session roster.

[↑ 65.10](#65-10) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-64"></a>

### 状态机 · State machine

[65.10　状态与短期记忆 · State and working memory](project-65.md#s10)　·　`o16.64`

允许的状态及转换。<br>
Allowed states and transitions.

![状态机 · State machine](../06-编程与数据/16-小工具开发/figures/16-64.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「状态机」，列空闲读取成功失败。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “State machine”. List idle loading success failure. Show the key step and its result.

**初阶 · Beginner**　开发带出处的展览问答助手。在“状态与短期记忆”这一步，用一个小例子说明状态机。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show state machine in a small example for state and working memory. Name a clue I can find in the result.

**中阶 · Intermediate**　把“允许的状态及转换”用在[我的跨轮状态表]里。给出运用状态机之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my turn history] — Allowed states and transitions. Show before and after versions for state machine. Mark one change and explain how to check it.

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的跨轮状态表]。按“允许的状态及转换”判断状态机是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my turn history] for state machine. Apply this definition — Allowed states and transitions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 防止状态冲突。

In the illustrated case — Prevents contradictions.

[↑ 65.10](#65-10) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="65-11"></a>

## 65.11　多步任务规划 · Planning

**本节交付 · Deliverable**　每步停止条件 · stop rules

[检查点 · Checkpoint](#08-07) · [触发器 · Trigger](#11-02) · [队列 · Queue](#11-03) · [断点续跑 · Resume from checkpoint](#x11-8a) · [从头重跑 · Rerun from scratch](#x11-8b)

<a id="08-07"></a>

### 检查点 · Checkpoint

[65.11　多步任务规划 · Planning](project-65.md#s11)　·　`08.07`

把长任务切成带验证的小步。<br>
Breaking a long task into verifiable substeps.

![检查点 · Checkpoint](figures/08-07.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“多步任务规划”这一步，用一个小例子说明检查点。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show checkpoint in a small example for planning. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出每步停止条件，标出检查点的依据。原练习是“每完成一步让我确认后再继续下一步”。写出迁移到多步任务规划时必须改动的一个假设。

Use [my inputs] to produce this evidence — stop rules. Mark an example of checkpoint. Compare with the reference exercise “Ask me to confirm each step before proceeding”. Which assumption changes for planning?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的每步停止条件]。按“把长任务切成带验证的小步”判断检查点是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my stop rules] for checkpoint. Apply this definition — Breaking a long task into verifiable substeps. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　一口气跑完出错后难以定位哪步坏了。

Running all at once makes it hard to find the failure point.

[↑ 65.11](#65-11) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-02"></a>

### 触发器 · Trigger

[65.11　多步任务规划 · Planning](project-65.md#s11)　·　`11.02`

让流程在指定条件满足时自动启动的规则。<br>
A rule that starts a process when its condition is met.

![触发器 · Trigger](figures/11-02.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“多步任务规划”这一步，用一个小例子说明触发器。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show trigger in a small example for planning. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出每步停止条件，标出触发器的依据。原练习是“给新工单创建事件挂上自动分派触发器”。写出迁移到多步任务规划时必须改动的一个假设。

Use [my inputs] to produce this evidence — stop rules. Mark an example of trigger. Compare with the reference exercise “Attach an auto-assignment trigger to new ticket creation events”. Which assumption changes for planning?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的每步停止条件]。按“让流程在指定条件满足时自动启动的规则”判断触发器是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my stop rules] for trigger. Apply this definition — A rule that starts a process when its condition is met. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　漏配触发器会让本该自动流转的任务停在收件箱。

Missing triggers leave tasks that should flow automatically sitting in inboxes.

[↑ 65.11](#65-11) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-03"></a>

### 队列 · Queue

[65.11　多步任务规划 · Planning](project-65.md#s11)　·　`11.03`

按先后顺序排队等待处理的请求列表。<br>
An ordered list of requests waiting to be processed.

![队列 · Queue](figures/11-03.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“多步任务规划”这一步，用一个小例子说明队列。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show queue in a small example for planning. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出每步停止条件，标出队列的依据。原练习是“把导出报表任务放进夜间批处理队列”。写出迁移到多步任务规划时必须改动的一个假设。

Use [my inputs] to produce this evidence — stop rules. Mark an example of queue. Compare with the reference exercise “Put report export jobs into the overnight batch queue”. Which assumption changes for planning?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的每步停止条件]。按“按先后顺序排队等待处理的请求列表”判断队列是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my stop rules] for queue. Apply this definition — An ordered list of requests waiting to be processed. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直接并发跑大批任务会挤占在线服务的资源。

Running bulk jobs concurrently starves online services of resources.

[↑ 65.11](#65-11) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-8a"></a>

### 断点续跑 · Resume from checkpoint

[65.11　多步任务规划 · Planning](project-65.md#s11)　·　`x11-8a`

中断后从上次进度接着跑。<br>
Continues from the last saved progress after interruption.

![断点续跑 · Resume from checkpoint](figures/x11-8a.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以多步任务规划为例，用两句话对比“断点续跑 / 从头重跑”。哪一处体现断点续跑？

Build a source-grounded exhibition assistant. Contrast “Resume from checkpoint / Rerun from scratch” in planning in two sentences. Point to resume from checkpoint.

**中阶 · Intermediate**　为多步任务规划做一份每步停止条件。把[我的材料]按“断点续跑 / 从头重跑”分列，标出需要同时考虑两者的地方。

Produce this evidence for planning — stop rules. Sort [my material] under “Resume from checkpoint / Rerun from scratch”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的每步停止条件]。如果把“断点续跑 / 从头重跑”混用，哪项判断会变？用一个边界例、一项可观察证据解释断点续跑的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my stop rules]. Which decision changes if “Resume from checkpoint / Rerun from scratch” are confused? Give a borderline case, an observable test for resume from checkpoint and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　断点续跑 / 从头重跑。已执行的外部动作如果重复可能产生多份结果。

Resume from checkpoint / Rerun from scratch. Replaying completed external steps can create duplicates.

[↑ 65.11](#65-11) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-8b"></a>

### 从头重跑 · Rerun from scratch

[65.11　多步任务规划 · Planning](project-65.md#s11)　·　`x11-8b`

放弃进度整条流程重新执行。<br>
Discards progress and executes the whole flow again.

![从头重跑 · Rerun from scratch](figures/x11-8b.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以多步任务规划为例，用两句话对比“从头重跑 / 断点续跑”。哪一处体现从头重跑？

Build a source-grounded exhibition assistant. Contrast “Rerun from scratch / Resume from checkpoint” in planning in two sentences. Point to rerun from scratch.

**中阶 · Intermediate**　为多步任务规划做一份每步停止条件。把[我的材料]按“从头重跑 / 断点续跑”分列，标出需要同时考虑两者的地方。

Produce this evidence for planning — stop rules. Sort [my material] under “Rerun from scratch / Resume from checkpoint”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的每步停止条件]。如果把“从头重跑 / 断点续跑”混用，哪项判断会变？用一个边界例、一项可观察证据解释从头重跑的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my stop rules]. Which decision changes if “Rerun from scratch / Resume from checkpoint” are confused? Give a borderline case, an observable test for rerun from scratch and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　从头重跑 / 断点续跑。已执行的外部动作如果重复可能产生多份结果。

Rerun from scratch / Resume from checkpoint. Replaying completed external steps can create duplicates.

[↑ 65.11](#65-11) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="65-12"></a>

## 65.12　人工确认 · Human approval

**本节交付 · Deliverable**　待确认草稿 · approval draft

[人工确认 · Human approval](#11-09) · [最小权限 · Least privilege](#40-10) · [二次确认 · Secondary verification](#40-13) · [人工复核队列 · Human review queue](#t87-01)

<a id="11-09"></a>

### 人工确认 · Human approval

[65.12　人工确认 · Human approval](project-65.md#s12)　·　`11.09`

高风险动作执行前由人点头放行。<br>
A person authorizing a high-risk action before it runs.

![人工确认 · Human approval](figures/11-09.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“人工确认”这一步，用一个小例子说明人工确认。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show human approval in a small example for human approval. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出待确认草稿，标出人工确认的依据。原练习是“让外发邮件停在草稿阶段，列清收件人和附件供复核”。写出迁移到人工确认时必须改动的一个假设。

Use [my inputs] to produce this evidence — approval draft. Mark an example of human approval. Compare with the reference exercise “Keep outgoing mail in drafts and list recipients and attachments for review”. Which assumption changes for human approval?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的待确认草稿]。按“高风险动作执行前由人点头放行”判断人工确认是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my approval draft] for human approval. Apply this definition — A person authorizing a high-risk action before it runs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　地址自动补全可能选中同名的其他人。

Autocomplete can pick a different recipient with the same name.

[↑ 65.12](#65-12) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-10"></a>

### 最小权限 · Least privilege

[65.12　人工确认 · Human approval](project-65.md#s12)　·　`40.10`

只授予完成工作所需的最小访问权。<br>
Granting only the access needed to complete the work.

![最小权限 · Least privilege](figures/40-10.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“人工确认”这一步，用一个小例子说明最小权限。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show least privilege in a small example for human approval. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出待确认草稿，标出最小权限的依据。原练习是“每季度审查一次各角色实际使用的权限”。写出迁移到人工确认时必须改动的一个假设。

Use [my inputs] to produce this evidence — approval draft. Mark an example of least privilege. Compare with the reference exercise “Review each role’s actually used permissions quarterly”. Which assumption changes for human approval?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的待确认草稿]。按“只授予完成工作所需的最小访问权”判断最小权限是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my approval draft] for least privilege. Apply this definition — Granting only the access needed to complete the work. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　长期积累的多余权限会成为横向移动通道。

Accumulated excess permissions become lateral-movement paths.

[↑ 65.12](#65-12) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-13"></a>

### 二次确认 · Secondary verification

[65.12　人工确认 · Human approval](project-65.md#s12)　·　`40.13`

通过独立渠道核实可疑请求。<br>
Checking a suspicious request through an independent channel.

![二次确认 · Secondary verification](figures/40-13.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“人工确认”这一步，用一个小例子说明二次确认。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show secondary verification in a small example for human approval. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出待确认草稿，标出二次确认的依据。原练习是“使用自己从官方渠道独立查到的联系方式核实请求”。写出迁移到人工确认时必须改动的一个假设。

Use [my inputs] to produce this evidence — approval draft. Mark an example of secondary verification. Compare with the reference exercise “Verify requests using contact details independently obtained from the official source”. Which assumption changes for human approval?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的待确认草稿]。按“通过独立渠道核实可疑请求”判断二次确认是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my approval draft] for secondary verification. Apply this definition — Checking a suspicious request through an independent channel. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　单凭来电信息容易落入仿冒账户陷阱。

Relying on one incoming message invites spoofed-account traps.

[↑ 65.12](#65-12) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="t87-01"></a>

### 人工复核队列 · Human review queue

[65.12　人工确认 · Human approval](project-65.md#s12)　·　`T87.01`

集中保存自动流程无法判定的项目。<br>
Hold unresolved items for human review.

![人工复核队列 · Human review queue](figures/px-87-01.png)

缺票据 → 待审 → 复核 · Gap → Queue → Review

**初阶 · Beginner**　开发带出处的展览问答助手。用“缺票据 → 待审 → 复核”演示人工复核队列，让我指出在哪一步可以看出效果。

Build a source-grounded exhibition assistant. Show human review queue with “Gap → Queue → Review”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对人工确认，把“缺票据 → 待审 → 复核”换成[我的材料]里的例子。保留人工复核队列的关键关系，做出待确认草稿并标一处可能失败的地方。

For human approval, adapt “Gap → Queue → Review” to [my material]. Show how human review queue works in the new case. Produce this evidence — approval draft. Mark one possible failure.

**高阶 · Advanced**　作为AI 评测工程师，审查[我的待确认草稿]中的人工复核队列。已知“异常不能混入已完成列表”。给缺票据的记录指定责任人和返回条件。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an AI evaluator, review human review queue in [my approval draft]. Use this criterion — Keep exceptions out of completed work. Assign an owner and re-entry rule to missing receipts. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　异常不能混入已完成列表。

Keep exceptions out of completed work.

[↑ 65.12](#65-12) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="65-13"></a>

## 65.13　多角色交接 · Agent handovers

**本节交付 · Deliverable**　交接字段表 · handoff fields

[交接协议 · Handoff protocol](#11-10) · [RACI矩阵 · RACI matrix](#21-06)

<a id="11-10"></a>

### 交接协议 · Handoff protocol

[65.13　多角色交接 · Agent handovers](project-65.md#s13)　·　`11.10`

一个智能体把上下文移交给下一个的约定。<br>
The agreement for passing context from one agent to another.

![交接协议 · Handoff protocol](figures/11-10.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“多角色交接”这一步，用一个小例子说明交接协议。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show handoff protocol in a small example for agent handovers. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出交接字段表，标出交接协议的依据。原练习是“在转交时附上已完成步骤摘要与待办清单”。写出迁移到多角色交接时必须改动的一个假设。

Use [my inputs] to produce this evidence — handoff fields. Mark an example of handoff protocol. Compare with the reference exercise “Include a summary of completed steps and remaining tasks when handing off”. Which assumption changes for agent handovers?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的交接字段表]。按“一个智能体把上下文移交给下一个的约定”判断交接协议是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my handoff fields] for handoff protocol. Apply this definition — The agreement for passing context from one agent to another. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　缺少交接说明接手方会重复劳动或遗漏关键信息。

Without handoff notes the receiving agent duplicates work or misses key details.

[↑ 65.13](#65-13) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="21-06"></a>

### RACI矩阵 · RACI matrix

[65.13　多角色交接 · Agent handovers](project-65.md#s13)　·　`21.06`

标明执行、最终负责、征询和知会关系的表。<br>
A map of responsible, accountable, consulted and informed roles.

![RACI矩阵 · RACI matrix](figures/21-06.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“多角色交接”这一步，用一个小例子说明RACI矩阵。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show RACI matrix in a small example for agent handovers. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出交接字段表，标出RACI矩阵的依据。原练习是“为每个成果明确谁执行、谁最终负责、问谁和通知谁”。写出迁移到多角色交接时必须改动的一个假设。

Use [my inputs] to produce this evidence — handoff fields. Mark an example of RACI matrix. Compare with the reference exercise “Identify who does the work, owns the outcome, advises and receives updates”. Which assumption changes for agent handovers?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的交接字段表]。按“标明执行、最终负责、征询和知会关系的表”判断RACI矩阵是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my handoff fields] for RACI matrix. Apply this definition — A map of responsible, accountable, consulted and informed roles. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　把执行和拍板分开，可以减少等待错误审批人的情况。

Separating work from accountability helps route decisions to the right person.

[↑ 65.13](#65-13) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="65-14"></a>

## 65.14　超时、重试与幂等 · Timeouts and retries

**本节交付 · Deliverable**　超时后调用次数 · retry count

[超时 · Timeout](#o17-74) · [幂等性 · Idempotency](#11-11) · [幂等性 · Idempotency](#06-04)

<a id="o17-74"></a>

### 超时 · Timeout

[65.14　超时、重试与幂等 · Timeouts and retries](project-65.md#s14)　·　`o17.74`

等待超过设定期限。<br>
Wait exceeded a limit.

![超时 · Timeout](../06-编程与数据/17-报错排查/figures/17-74.png)

图例练习 · Illustration exercise<br>
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「超时」， 记录超时前最后步骤。展示关键一步和预期结果。<br>
A local export test passes alone but sometimes fails in the suite using a shared temp name. Focus on “Timeout”. Log last completed step. Show the key step and its result.

**初阶 · Beginner**　开发带出处的展览问答助手。在“超时、重试与幂等”这一步，用一个小例子说明超时。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show timeout in a small example for timeouts and retries. Name a clue I can find in the result.

**中阶 · Intermediate**　把“等待超过设定期限”用在[我的超时后调用次数]里。给出运用超时之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my retry count] — Wait exceeded a limit. Show before and after versions for timeout. Mark one change and explain how to check it.

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的超时后调用次数]。按“等待超过设定期限”判断超时是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my retry count] for timeout. Apply this definition — Wait exceeded a limit. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 延长等待可能遮住问题。

In the illustrated case — Longer waits can hide faults.

[↑ 65.14](#65-14) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-11"></a>

### 幂等性 · Idempotency

[65.14　超时、重试与幂等 · Timeouts and retries](project-65.md#s14)　·　`11.11`

同一操作重复执行结果不变的特性。<br>
The property that repeating an operation yields the same result.

![幂等性 · Idempotency](figures/11-11.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“超时、重试与幂等”这一步，用一个小例子说明幂等性。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show idempotency in a small example for timeouts and retries. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出超时后调用次数，标出幂等性的依据。原练习是“以表单提交编号为唯一键，重试时返回已有记录”。写出迁移到超时、重试与幂等时必须改动的一个假设。

Use [my inputs] to produce this evidence — retry count. Mark an example of idempotency. Compare with the reference exercise “Use the submission ID as a unique key and return the existing row on retries”. Which assumption changes for timeouts and retries?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的超时后调用次数]。按“同一操作重复执行结果不变的特性”判断幂等性是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my retry count] for idempotency. Apply this definition — The property that repeating an operation yields the same result. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　重试不应把一个报名者登记两次。

A retry should not create two registrations.

[↑ 65.14](#65-14) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-04"></a>

### 幂等性 · Idempotency

[65.14　超时、重试与幂等 · Timeouts and retries](project-65.md#s14)　·　`06.04`

同一请求重复发送产生相同结果。<br>
Repeating a request yields the same result.

![幂等性 · Idempotency](figures/06-04.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“超时、重试与幂等”这一步，用一个小例子说明幂等性。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show idempotency in a small example for timeouts and retries. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出超时后调用次数，标出幂等性的依据。原练习是“给写操作加唯一键防止重复提交”。写出迁移到超时、重试与幂等时必须改动的一个假设。

Use [my inputs] to produce this evidence — retry count. Mark an example of idempotency. Compare with the reference exercise “Add unique keys to writes to prevent duplicate submissions”. Which assumption changes for timeouts and retries?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的超时后调用次数]。按“同一请求重复发送产生相同结果”判断幂等性是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my retry count] for idempotency. Apply this definition — Repeating a request yields the same result. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　网络重试造成重复扣款或重复记录。

Network retries cause duplicate charges or records.

[↑ 65.14](#65-14) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="65-15"></a>

## 65.15　受限运行环境 · Bounded execution

**本节交付 · Deliverable**　最少数据清单 · minimum inputs

[沙箱 · Sandbox](#11-14) · [最小权限原则 · Least privilege](#06-07) · [脱敏审查 · Redaction review](#08-15) · [数据最小化 · Data minimization](#40-12)

<a id="11-14"></a>

### 沙箱 · Sandbox

[65.15　受限运行环境 · Bounded execution](project-65.md#s15)　·　`11.14`

限制程序访问范围的隔离运行环境。<br>
An isolated runtime that limits what a program can access.

![沙箱 · Sandbox](figures/11-14.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“受限运行环境”这一步，用一个小例子说明沙箱。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show sandbox in a small example for bounded execution. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出最少数据清单，标出沙箱的依据。原练习是“把解析用户上传文件的代码跑在无外网的沙箱里”。写出迁移到受限运行环境时必须改动的一个假设。

Use [my inputs] to produce this evidence — minimum inputs. Mark an example of sandbox. Compare with the reference exercise “Run user-file parsing code in a sandbox with no external network”. Which assumption changes for bounded execution?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的最少数据清单]。按“限制程序访问范围的隔离运行环境”判断沙箱是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my minimum inputs] for sandbox. Apply this definition — An isolated runtime that limits what a program can access. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　不可信文件里的恶意脚本可能读到密钥或外传数据。

Malicious scripts in untrusted files could read secrets or exfiltrate data.

[↑ 65.15](#65-15) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-07"></a>

### 最小权限原则 · Least privilege

[65.15　受限运行环境 · Bounded execution](project-65.md#s15)　·　`06.07`

只授予当前任务必需的访问范围。<br>
Granting only the access a task needs.

![最小权限原则 · Least privilege](figures/06-07.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“受限运行环境”这一步，用一个小例子说明最小权限原则。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show least privilege in a small example for bounded execution. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出最少数据清单，标出最小权限原则的依据。原练习是“将每个功能与申请的权限对应，标记可移除项”。写出迁移到受限运行环境时必须改动的一个假设。

Use [my inputs] to produce this evidence — minimum inputs. Mark an example of least privilege. Compare with the reference exercise “Map each feature to requested permissions and flag unnecessary ones”. Which assumption changes for bounded execution?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的最少数据清单]。按“只授予当前任务必需的访问范围”判断最小权限原则是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my minimum inputs] for least privilege. Apply this definition — Granting only the access a task needs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　无关权限会让操作失误影响更大范围。

Unneeded access widens the effects of mistakes.

[↑ 65.15](#65-15) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-15"></a>

### 脱敏审查 · Redaction review

[65.15　受限运行环境 · Bounded execution](project-65.md#s15)　·　`08.15`

上传前移除敏感个人信息。<br>
Removing sensitive personal data before upload.

![脱敏审查 · Redaction review](figures/08-15.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“受限运行环境”这一步，用一个小例子说明脱敏审查。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show redaction review in a small example for bounded execution. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出最少数据清单，标出脱敏审查的依据。原练习是“扫描文本替换姓名电话和账号为占位符”。写出迁移到受限运行环境时必须改动的一个假设。

Use [my inputs] to produce this evidence — minimum inputs. Mark an example of redaction review. Compare with the reference exercise “Scan the text and replace names phones and IDs with placeholders”. Which assumption changes for bounded execution?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的最少数据清单]。按“上传前移除敏感个人信息”判断脱敏审查是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my minimum inputs] for redaction review. Apply this definition — Removing sensitive personal data before upload. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　敏感信息进入云端可能被日志留存。

Sensitive data in the cloud may persist in logs.

[↑ 65.15](#65-15) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-12"></a>

### 数据最小化 · Data minimization

[65.15　受限运行环境 · Bounded execution](project-65.md#s15)　·　`40.12`

只收集实现目的所必需的数据。<br>
Collecting only data necessary for the stated purpose.

![数据最小化 · Data minimization](figures/40-12.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“受限运行环境”这一步，用一个小例子说明数据最小化。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show data minimization in a small example for bounded execution. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出最少数据清单，标出数据最小化的依据。原练习是“找出注册表单中没有明确用途的字段，说明理由”。写出迁移到受限运行环境时必须改动的一个假设。

Use [my inputs] to produce this evidence — minimum inputs. Mark an example of data minimization. Compare with the reference exercise “Identify sign-up fields lacking a clear purpose and explain why”. Which assumption changes for bounded execution?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的最少数据清单]。按“只收集实现目的所必需的数据”判断数据最小化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my minimum inputs] for data minimization. Apply this definition — Collecting only data necessary for the stated purpose. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　保留无关字段会增加泄露时的影响面。

Keeping irrelevant fields widens the exposure if leaked.

[↑ 65.15](#65-15) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="65-16"></a>

## 65.16　盲测与回归 · Blind and regression tests

**本节交付 · Deliverable**　留出题评分表 · held-out rubric

[评测集 · Evaluation set](#t65-05) · [回归测试 · Regression test](#11-12) · [回归测试 · Regression testing](#x08-8b) · [差异比对 · Diff comparison](#08-10) · [数据泄漏 · Data leakage](#39-03) · [分层抽样 · Stratified sampling](#39-04)

<a id="t65-05"></a>

### 评测集 · Evaluation set

[65.16　盲测与回归 · Blind and regression tests](project-65.md#s16)　·　`T65.05`

用一组固定问题重复检验系统。<br>
Repeat a fixed set of evaluation tasks.

![评测集 · Evaluation set](figures/px-65-05.png)

正例 → 缺失 → 冲突 · Valid → Missing → Conflict

**初阶 · Beginner**　开发带出处的展览问答助手。用“正例 → 缺失 → 冲突”演示评测集，让我指出在哪一步可以看出效果。

Build a source-grounded exhibition assistant. Show evaluation set with “Valid → Missing → Conflict”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对盲测与回归，把“正例 → 缺失 → 冲突”换成[我的材料]里的例子。保留评测集的关键关系，做出留出题评分表并标一处可能失败的地方。

For blind and regression tests, adapt “Valid → Missing → Conflict” to [my material]. Show how evaluation set works in the new case. Produce this evidence — held-out rubric. Mark one possible failure.

**高阶 · Advanced**　作为AI 评测工程师，审查[我的留出题评分表]中的评测集。已知“只考简单问题会高估可靠性”。把近义题分到同一组，避免训练和留出题重复。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an AI evaluator, review evaluation set in [my held-out rubric]. Use this criterion — Easy cases hide reliability failures. Group paraphrases to prevent overlap with held-out questions. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　只考简单问题会高估可靠性。

Easy cases hide reliability failures.

[↑ 65.16](#65-16) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-12"></a>

### 回归测试 · Regression test

[65.16　盲测与回归 · Blind and regression tests](project-65.md#s16)　·　`11.12`

改动后验证旧功能未被破坏的测试。<br>
A test verifying old features still work after changes.

![回归测试 · Regression test](figures/11-12.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“盲测与回归”这一步，用一个小例子说明回归测试。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show regression test in a small example for blind and regression tests. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出留出题评分表，标出回归测试的依据。原练习是“每次改提示词后跑一遍标准问答集”。写出迁移到盲测与回归时必须改动的一个假设。

Use [my inputs] to produce this evidence — held-out rubric. Mark an example of regression test. Compare with the reference exercise “Run the standard QA suite after every prompt change”. Which assumption changes for blind and regression tests?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的留出题评分表]。按“改动后验证旧功能未被破坏的测试”判断回归测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my held-out rubric] for regression test. Apply this definition — A test verifying old features still work after changes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看新案例会忽略改动对原有能力的副作用。

Focusing only on new cases misses regressions in existing capabilities.

[↑ 65.16](#65-16) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="x08-8b"></a>

### 回归测试 · Regression testing

[65.16　盲测与回归 · Blind and regression tests](project-65.md#s16)　·　`x08-8b`

确认改动没破坏原有功能。<br>
Confirm changes haven't broken existing functions.

![回归测试 · Regression testing](figures/x08-8b.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以盲测与回归为例，用两句话对比“回归测试 / 评估基准”。哪一处体现回归测试？

Build a source-grounded exhibition assistant. Contrast “Regression testing / Benchmark” in blind and regression tests in two sentences. Point to regression testing.

**中阶 · Intermediate**　为盲测与回归做一份留出题评分表。把[我的材料]按“回归测试 / 评估基准”分列，标出需要同时考虑两者的地方。

Produce this evidence for blind and regression tests — held-out rubric. Sort [my material] under “Regression testing / Benchmark”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的留出题评分表]。如果把“回归测试 / 评估基准”混用，哪项判断会变？用一个边界例、一项可观察证据解释回归测试的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my held-out rubric]. Which decision changes if “Regression testing / Benchmark” are confused? Give a borderline case, an observable test for regression testing and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　回归测试 / 评估基准。综合分数改善时旧用例仍可能退步。

Regression testing / Benchmark. A higher aggregate score can hide a newly broken case.

[↑ 65.16](#65-16) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-10"></a>

### 差异比对 · Diff comparison

[65.16　盲测与回归 · Blind and regression tests](project-65.md#s16)　·　`08.10`

逐条对比两版输出的改动。<br>
Comparing two outputs change by change.

![差异比对 · Diff comparison](figures/08-10.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“盲测与回归”这一步，用一个小例子说明差异比对。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show diff comparison in a small example for blind and regression tests. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出留出题评分表，标出差异比对的依据。原练习是“把新旧版本并列标注增删改位置”。写出迁移到盲测与回归时必须改动的一个假设。

Use [my inputs] to produce this evidence — held-out rubric. Mark an example of diff comparison. Compare with the reference exercise “Place old and new versions side by side marking edits”. Which assumption changes for blind and regression tests?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的留出题评分表]。按“逐条对比两版输出的改动”判断差异比对是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my held-out rubric] for diff comparison. Apply this definition — Comparing two outputs change by change. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看新版会忽略被悄悄删除的内容。

Reading only the new version misses silently removed content.

[↑ 65.16](#65-16) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="39-03"></a>

### 数据泄漏 · Data leakage

[65.16　盲测与回归 · Blind and regression tests](project-65.md#s16)　·　`39.03`

测试信息在训练阶段提前进入模型。<br>
Test information entering training before evaluation.

![数据泄漏 · Data leakage](figures/39-03.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“盲测与回归”这一步，用一个小例子说明数据泄漏。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show data leakage in a small example for blind and regression tests. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出留出题评分表，标出数据泄漏的依据。原练习是“检查特征是否由未来时间戳或目标变量生成”。写出迁移到盲测与回归时必须改动的一个假设。

Use [my inputs] to produce this evidence — held-out rubric. Mark an example of data leakage. Compare with the reference exercise “Check whether features come from future timestamps or the target variable”. Which assumption changes for blind and regression tests?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的留出题评分表]。按“测试信息在训练阶段提前进入模型”判断数据泄漏是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my held-out rubric] for data leakage. Apply this definition — Test information entering training before evaluation. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　泄漏会让离线分数虚高上线后骤降。

Leakage inflates offline scores then collapses after launch.

[↑ 65.16](#65-16) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="39-04"></a>

### 分层抽样 · Stratified sampling

[65.16　盲测与回归 · Blind and regression tests](project-65.md#s16)　·　`39.04`

先按类别分组，再在每组内抽样。<br>
Sampling within groups defined before the draw.

![分层抽样 · Stratified sampling](figures/39-04.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“盲测与回归”这一步，用一个小例子说明分层抽样。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show stratified sampling in a small example for blind and regression tests. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出留出题评分表，标出分层抽样的依据。原练习是“按类别比例随机分配训练验证测试集”。写出迁移到盲测与回归时必须改动的一个假设。

Use [my inputs] to produce this evidence — held-out rubric. Mark an example of stratified sampling. Compare with the reference exercise “Randomly split train, validation, and test sets by class ratio”. Which assumption changes for blind and regression tests?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的留出题评分表]。按“先按类别分组，再在每组内抽样”判断分层抽样是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my held-out rubric] for stratified sampling. Apply this definition — Sampling within groups defined before the draw. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　小类被抽走过多时模型学不到少数情况。

Oversampling away rare classes leaves them underrepresented.

[↑ 65.16](#65-16) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="65-17"></a>

## 65.17　调用轨迹与故障归因 · Traces and diagnosis

**本节交付 · Deliverable**　失败步骤标记 · failure annotation

[调用轨迹 · Execution trace](#t65-06) · [失效归因 · Failure attribution](#08-11) · [结构化日志 · Structured logging](#o17-62) · [根因分析 · Root cause analysis](#o17-75)

<a id="t65-06"></a>

### 调用轨迹 · Execution trace

[65.17　调用轨迹与故障归因 · Traces and diagnosis](project-65.md#s17)　·　`T65.06`

按时间串起一次运行的关键步骤。<br>
Record the steps of a single run.

![调用轨迹 · Execution trace](figures/px-65-06.png)

计划 → 只读查找 → 答复 · Plan → Read → Reply

**初阶 · Beginner**　开发带出处的展览问答助手。用“计划 → 只读查找 → 答复”演示调用轨迹，让我指出在哪一步可以看出效果。

Build a source-grounded exhibition assistant. Show execution trace with “Plan → Read → Reply”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对调用轨迹与故障归因，把“计划 → 只读查找 → 答复”换成[我的材料]里的例子。保留调用轨迹的关键关系，做出失败步骤标记并标一处可能失败的地方。

For traces and diagnosis, adapt “Plan → Read → Reply” to [my material]. Show how execution trace works in the new case. Produce this evidence — failure annotation. Mark one possible failure.

**高阶 · Advanced**　作为AI 评测工程师，审查[我的失败步骤标记]中的调用轨迹。已知“失败时可区分查错资料和解释错误”。区分未发起、超时、返回空值和答案遗漏。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an AI evaluator, review execution trace in [my failure annotation]. Use this criterion — Distinguish retrieval errors from reading errors. Distinguish no call, timeout, empty response and omitted answer. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　失败时可区分查错资料和解释错误。

Distinguish retrieval errors from reading errors.

[↑ 65.17](#65-17) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-11"></a>

### 失效归因 · Failure attribution

[65.17　调用轨迹与故障归因 · Traces and diagnosis](project-65.md#s17)　·　`08.11`

定位提示词哪部分导致坏结果。<br>
Identifying which prompt part caused the bad result.

![失效归因 · Failure attribution](figures/08-11.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“调用轨迹与故障归因”这一步，用一个小例子说明失效归因。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show failure attribution in a small example for traces and diagnosis. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出失败步骤标记，标出失效归因的依据。原练习是“每次只改一句要求，用同样的输入复测并记录差异”。写出迁移到调用轨迹与故障归因时必须改动的一个假设。

Use [my inputs] to produce this evidence — failure annotation. Mark an example of failure attribution. Compare with the reference exercise “Change one instruction at a time and repeat the test on the same input”. Which assumption changes for traces and diagnosis?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的失败步骤标记]。按“定位提示词哪部分导致坏结果”判断失效归因是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my failure annotation] for failure attribution. Apply this definition — Identifying which prompt part caused the bad result. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　笼统重跑无法知道真正原因。

Vague reruns never reveal the real cause.

[↑ 65.17](#65-17) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-62"></a>

### 结构化日志 · Structured logging

[65.17　调用轨迹与故障归因 · Traces and diagnosis](project-65.md#s17)　·　`o17.62`

固定字段的事件记录。<br>
Events with stable fields.

![结构化日志 · Structured logging](../06-编程与数据/17-报错排查/figures/17-62.png)

图例练习 · Illustration exercise<br>
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 围绕「结构化日志」，只记行号和状态。展示关键一步和预期结果。<br>
Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Focus on “Structured logging”. Log row ID and status only. Show the key step and its result.

**初阶 · Beginner**　开发带出处的展览问答助手。在“调用轨迹与故障归因”这一步，用一个小例子说明结构化日志。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show structured logging in a small example for traces and diagnosis. Name a clue I can find in the result.

**中阶 · Intermediate**　把“固定字段的事件记录”用在[我的失败步骤标记]里。给出运用结构化日志之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my failure annotation] — Events with stable fields. Show before and after versions for structured logging. Mark one change and explain how to check it.

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的失败步骤标记]。按“固定字段的事件记录”判断结构化日志是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my failure annotation] for structured logging. Apply this definition — Events with stable fields. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 可筛查且少暴露内容。

In the illustrated case — Enables filtering with less exposure.

[↑ 65.17](#65-17) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-75"></a>

### 根因分析 · Root cause analysis

[65.17　调用轨迹与故障归因 · Traces and diagnosis](project-65.md#s17)　·　`o17.75`

追查导致现象的机制。<br>
Tracing the mechanism behind failure.

![根因分析 · Root cause analysis](../06-编程与数据/17-报错排查/figures/17-75.png)

图例练习 · Illustration exercise<br>
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「根因分析」， 只换文件名重跑。展示关键一步和预期结果。<br>
A local export test passes alone but sometimes fails in the suite using a shared temp name. Focus on “Root cause analysis”. Change filenames only. Show the key step and its result.

**初阶 · Beginner**　开发带出处的展览问答助手。在“调用轨迹与故障归因”这一步，用一个小例子说明根因分析。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show root cause analysis in a small example for traces and diagnosis. Name a clue I can find in the result.

**中阶 · Intermediate**　把“追查导致现象的机制”用在[我的失败步骤标记]里。给出运用根因分析之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my failure annotation] — Tracing the mechanism behind failure. Show before and after versions for root cause analysis. Mark one change and explain how to check it.

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的失败步骤标记]。按“追查导致现象的机制”判断根因分析是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my failure annotation] for root cause analysis. Apply this definition — Tracing the mechanism behind failure. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 单改变量有助验证。

In the illustrated case — Isolates a candidate cause.

[↑ 65.17](#65-17) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="65-18"></a>

## 65.18　成本与延迟 · Cost and latency

**本节交付 · Deliverable**　逐题成本与耗时 · per-query cost and time

[令牌预算 · Token budget](#t65-07) · [令牌用量 · Token usage](#11-13)

<a id="t65-07"></a>

### 令牌预算 · Token budget

[65.18　成本与延迟 · Cost and latency](project-65.md#s18)　·　`T65.07`

限制每次任务消耗的文本处理量。<br>
Allocate a text-processing allowance per task.

![令牌预算 · Token budget](figures/px-65-07.png)

输入 → 证据 → 输出 · 600 → 300 → 100

**初阶 · Beginner**　开发带出处的展览问答助手。用“输入 → 证据 → 输出”演示令牌预算，让我指出在哪一步可以看出效果。

Build a source-grounded exhibition assistant. Show token budget with “600 → 300 → 100”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对成本与延迟，把“输入 → 证据 → 输出”换成[我的材料]里的例子。保留令牌预算的关键关系，做出逐题成本与耗时并标一处可能失败的地方。

For cost and latency, adapt “600 → 300 → 100” to [my material]. Show how token budget works in the new case. Produce this evidence — per-query cost and time. Mark one possible failure.

**高阶 · Advanced**　作为AI 评测工程师，审查[我的逐题成本与耗时]中的令牌预算。已知“要先为回答预留空间”。缩短上下文后检查关键段落和引用是否仍在。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an AI evaluator, review token budget in [my per-query cost and time]. Use this criterion — Reserve room for the answer. Shorten context and recheck decisive passages and citations. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　要先为回答预留空间。

Reserve room for the answer.

[↑ 65.18](#65-18) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-13"></a>

### 令牌用量 · Token usage

[65.18　成本与延迟 · Cost and latency](project-65.md#s18)　·　`11.13`

模型处理的输入与输出文本单位数量。<br>
The number of text units processed as input and output.

![令牌用量 · Token usage](figures/11-13.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“成本与延迟”这一步，用一个小例子说明令牌用量。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show token usage in a small example for cost and latency. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出逐题成本与耗时，标出令牌用量的依据。原练习是“统计每日各智能体的输入输出令牌数”。写出迁移到成本与延迟时必须改动的一个假设。

Use [my inputs] to produce this evidence — per-query cost and time. Mark an example of token usage. Compare with the reference exercise “Track daily input and output token counts per agent”. Which assumption changes for cost and latency?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的逐题成本与耗时]。按“模型处理的输入与输出文本单位数量”判断令牌用量是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my per-query cost and time] for token usage. Apply this definition — The number of text units processed as input and output. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　不看用量就无法发现某个环节在悄悄烧钱。

Ignoring usage hides which stage is quietly burning budget.

[↑ 65.18](#65-18) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="65-19"></a>

## 65.19　界面反馈 · Response UI

**本节交付 · Deliverable**　无答案状态文案 · no-answer copy

[空状态 · Empty state](#37-08) · [微文案 · Microcopy](#x37-8a) · [短句改写 · Short sentence rewrite](#56-09) · [动态播报区 · ARIA live region](#o16-40)

<a id="37-08"></a>

### 空状态 · Empty state

[65.19　界面反馈 · Response UI](project-65.md#s19)　·　`37.08`

列表没有数据时告诉用户下一步做什么。<br>
Tell users what to do next when a list has no data.

![空状态 · Empty state](figures/37-08.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“界面反馈”这一步，用一个小例子说明空状态。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show empty state in a small example for response UI. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出无答案状态文案，标出空状态的依据。原练习是“在新建项目页给出创建按钮和示例”。写出迁移到界面反馈时必须改动的一个假设。

Use [my inputs] to produce this evidence — no-answer copy. Mark an example of empty state. Compare with the reference exercise “Offer a create button and sample on the new project page”. Which assumption changes for response UI?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的无答案状态文案]。按“列表没有数据时告诉用户下一步做什么”判断空状态是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my no-answer copy] for empty state. Apply this definition — Tell users what to do next when a list has no data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　空白屏幕会让用户以为系统故障。

A blank screen looks like a system failure.

[↑ 65.19](#65-19) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-8a"></a>

### 微文案 · Microcopy

[65.19　界面反馈 · Response UI](project-65.md#s19)　·　`x37-8a`

按钮提示等短文本的措辞。<br>
Wording of short texts like buttons and hints.

![微文案 · Microcopy](figures/x37-8a.png)

**初阶 · Beginner**　开发带出处的展览问答助手。以界面反馈为例，用两句话对比“微文案 / 新手引导”。哪一处体现微文案？

Build a source-grounded exhibition assistant. Contrast “Microcopy / Onboarding tour” in response UI in two sentences. Point to microcopy.

**中阶 · Intermediate**　为界面反馈做一份无答案状态文案。把[我的材料]按“微文案 / 新手引导”分列，标出需要同时考虑两者的地方。

Produce this evidence for response UI — no-answer copy. Sort [my material] under “Microcopy / Onboarding tour”. Flag a decision that needs both.

**高阶 · Advanced**　作为AI 评测工程师复核[我的无答案状态文案]。如果把“微文案 / 新手引导”混用，哪项判断会变？用一个边界例、一项可观察证据解释微文案的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my no-answer copy]. Which decision changes if “Microcopy / Onboarding tour” are confused? Give a borderline case, an observable test for microcopy and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　微文案 / 新手引导。局部文字解释眼前动作，完整引导还要安排顺序。

Microcopy / Onboarding tour. Local copy explains one action while onboarding sequences several.

[↑ 65.19](#65-19) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-09"></a>

### 短句改写 · Short sentence rewrite

[65.19　界面反馈 · Response UI](project-65.md#s19)　·　`56.09`

把长句拆成简单句。<br>
Breaking long sentences into simple ones.

![短句改写 · Short sentence rewrite](figures/56-09.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“界面反馈”这一步，用一个小例子说明短句改写。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show short sentence rewrite in a small example for response UI. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出无答案状态文案，标出短句改写的依据。原练习是“把复合从句改成两个短句”。写出迁移到界面反馈时必须改动的一个假设。

Use [my inputs] to produce this evidence — no-answer copy. Mark an example of short sentence rewrite. Compare with the reference exercise “Turn the compound clause into two short sentences”. Which assumption changes for response UI?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的无答案状态文案]。按“把长句拆成简单句”判断短句改写是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my no-answer copy] for short sentence rewrite. Apply this definition — Breaking long sentences into simple ones. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　长句增加工作记忆负担。

Long sentences overload working memory.

[↑ 65.19](#65-19) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-40"></a>

### 动态播报区 · ARIA live region

[65.19　界面反馈 · Response UI](project-65.md#s19)　·　`o16.40`

辅助技术可获知更新的区域。<br>
Region announcing updates.

![动态播报区 · ARIA live region](../06-编程与数据/16-小工具开发/figures/16-40.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「动态播报区」， 用礼貌级别提示剩余数。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “ARIA live region”. Announce remaining count politely. Show the key step and its result.

**初阶 · Beginner**　开发带出处的展览问答助手。在“界面反馈”这一步，用一个小例子说明动态播报区。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show ARIA live region in a small example for response UI. Name a clue I can find in the result.

**中阶 · Intermediate**　把“辅助技术可获知更新的区域”用在[我的无答案状态文案]里。给出运用动态播报区之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my no-answer copy] — Region announcing updates. Show before and after versions for ARIA live region. Mark one change and explain how to check it.

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的无答案状态文案]。按“辅助技术可获知更新的区域”判断动态播报区是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my no-answer copy] for ARIA live region. Apply this definition — Region announcing updates. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 不必夺取焦点。

In the illustrated case — Avoids stealing focus.

[↑ 65.19](#65-19) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="65-20"></a>

## 65.20　试用与上线 · Pilot and launch

**本节交付 · Deliverable**　试用退出条件 · pilot exit rule

[试点 · Pilot](#t81-02) · [功能开关 · Feature flag](#t61-37) · [流水线门禁 · Pipeline gate](#40-03) · [变更日志 · Changelog](#05-14)

<a id="t81-02"></a>

### 试点 · Pilot

[65.20　试用与上线 · Pilot and launch](project-65.md#s20)　·　`T81.02`

用有限范围验证完整服务流程。<br>
Test the whole service on a small scale.

![试点 · Pilot](figures/px-81-02.png)

三人 → 借还 → 复盘 · 3 users → Loans → Review

**初阶 · Beginner**　开发带出处的展览问答助手。用“三人 → 借还 → 复盘”演示试点，让我指出在哪一步可以看出效果。

Build a source-grounded exhibition assistant. Show pilot with “3 users → Loans → Review”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对试用与上线，把“三人 → 借还 → 复盘”换成[我的材料]里的例子。保留试点的关键关系，做出试用退出条件并标一处可能失败的地方。

For pilot and launch, adapt “3 users → Loans → Review” to [my material]. Show how pilot works in the new case. Produce this evidence — pilot exit rule. Mark one possible failure.

**高阶 · Advanced**　作为AI 评测工程师，审查[我的试用退出条件]中的试点。已知“先发现交接成本再决定扩大规模”。用一件工具模拟同一时段的两个请求。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an AI evaluator, review pilot in [my pilot exit rule]. Use this criterion — Find handover costs before scaling. Simulate two simultaneous requests for one tool. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　先发现交接成本再决定扩大规模。

Find handover costs before scaling.

[↑ 65.20](#65-20) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-37"></a>

### 功能开关 · Feature flag

[65.20　试用与上线 · Pilot and launch](project-65.md#s20)　·　`T61.37`

保持同一版本而切换某项功能。<br>
Turn a feature on or off within a release.

![功能开关 · Feature flag](figures/px-61-37.png)

已部署 → 小组开放 → 关闭 · Shipped → Pilot → Off

**初阶 · Beginner**　开发带出处的展览问答助手。用“已部署 → 小组开放 → 关闭”演示功能开关，让我指出在哪一步可以看出效果。

Build a source-grounded exhibition assistant. Show feature flag with “Shipped → Pilot → Off”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对试用与上线，把“已部署 → 小组开放 → 关闭”换成[我的材料]里的例子。保留功能开关的关键关系，做出试用退出条件并标一处可能失败的地方。

For pilot and launch, adapt “Shipped → Pilot → Off” to [my material]. Show how feature flag works in the new case. Produce this evidence — pilot exit rule. Mark one possible failure.

**高阶 · Advanced**　作为AI 评测工程师，审查[我的试用退出条件]中的功能开关。已知“可在出现问题时限定影响范围”。只给试用组开启新搜索，关闭后检查旧入口与已存记录。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an AI evaluator, review feature flag in [my pilot exit rule]. Use this criterion — Selective exposure can contain failures. Enable new search for a pilot group and inspect existing links and records after disabling. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　可在出现问题时限定影响范围。

Selective exposure can contain failures.

[↑ 65.20](#65-20) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-03"></a>

### 流水线门禁 · Pipeline gate

[65.20　试用与上线 · Pilot and launch](project-65.md#s20)　·　`40.03`

阻止不合格构建进入下一步的检查点。<br>
A checkpoint that blocks an unqualified build from advancing.

![流水线门禁 · Pipeline gate](figures/40-03.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“试用与上线”这一步，用一个小例子说明流水线门禁。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show pipeline gate in a small example for pilot and launch. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出试用退出条件，标出流水线门禁的依据。原练习是“把失败测试设为阻断合并的强制条件”。写出迁移到试用与上线时必须改动的一个假设。

Use [my inputs] to produce this evidence — pilot exit rule. Mark an example of pipeline gate. Compare with the reference exercise “Make failed tests a mandatory condition blocking merge”. Which assumption changes for pilot and launch?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的试用退出条件]。按“阻止不合格构建进入下一步的检查点”判断流水线门禁是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my pilot exit rule] for pipeline gate. Apply this definition — A checkpoint that blocks an unqualified build from advancing. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　跳过门禁会把缺陷带入生产并扩大修复范围。

Skipping gates lets defects reach production and widen the fix scope.

[↑ 65.20](#65-20) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-14"></a>

### 变更日志 · Changelog

[65.20　试用与上线 · Pilot and launch](project-65.md#s20)　·　`05.14`

每次版本更新对用户可见的改动说明。<br>
User-visible change notes for each release.

![变更日志 · Changelog](figures/05-14.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“试用与上线”这一步，用一个小例子说明变更日志。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show changelog in a small example for pilot and launch. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出试用退出条件，标出变更日志的依据。原练习是“在应用商店更新页列出新增与修复项”。写出迁移到试用与上线时必须改动的一个假设。

Use [my inputs] to produce this evidence — pilot exit rule. Mark an example of changelog. Compare with the reference exercise “List new and fixed items on the store update page”. Which assumption changes for pilot and launch?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的试用退出条件]。按“每次版本更新对用户可见的改动说明”判断变更日志是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my pilot exit rule] for changelog. Apply this definition — User-visible change notes for each release. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　用户不知道改了什么就不会重新打开。

Users who see no changes won’t reopen the app.

[↑ 65.20](#65-20) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="65-21"></a>

## 65.21　监测与停用 · Monitoring and retirement

**本节交付 · Deliverable**　下线后替代查询路径 · fallback lookup

[概念漂移 · Concept drift](#39-12) · [告警阈值 · Alert threshold](#40-05) · [事后复盘 · Post-incident review](#40-07) · [迁移窗口 · Migration window](#05-17)

<a id="39-12"></a>

### 概念漂移 · Concept drift

[65.21　监测与停用 · Monitoring and retirement](project-65.md#s21)　·　`39.12`

相同输入条件下，实际结果的概率随时间改变。<br>
A shift over time in outcome probabilities for the same inputs.

![概念漂移 · Concept drift](figures/39-12.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“监测与停用”这一步，用一个小例子说明概念漂移。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show concept drift in a small example for monitoring and retirement. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出下线后替代查询路径，标出概念漂移的依据。原练习是“在相同特征区间内分月核对后来得到的真实标签”。写出迁移到监测与停用时必须改动的一个假设。

Use [my inputs] to produce this evidence — fallback lookup. Mark an example of concept drift. Compare with the reference exercise “Compare observed labels over time within comparable feature groups”. Which assumption changes for monitoring and retirement?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的下线后替代查询路径]。按“相同输入条件下，实际结果的概率随时间改变”判断概念漂移是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my fallback lookup] for concept drift. Apply this definition — A shift over time in outcome probabilities for the same inputs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看输入或预测分布不能确认结果规律已经改变。

Changes in inputs or predictions alone cannot establish a changed outcome relationship.

[↑ 65.21](#65-21) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-05"></a>

### 告警阈值 · Alert threshold

[65.21　监测与停用 · Monitoring and retirement](project-65.md#s21)　·　`40.05`

触发通知的指标临界值。<br>
The metric boundary that triggers a notification.

![告警阈值 · Alert threshold](figures/40-05.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“监测与停用”这一步，用一个小例子说明告警阈值。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show alert threshold in a small example for monitoring and retirement. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出下线后替代查询路径，标出告警阈值的依据。原练习是“按业务影响而非机器数量设定阈值”。写出迁移到监测与停用时必须改动的一个假设。

Use [my inputs] to produce this evidence — fallback lookup. Mark an example of alert threshold. Compare with the reference exercise “Set thresholds by business impact rather than machine count”. Which assumption changes for monitoring and retirement?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的下线后替代查询路径]。按“触发通知的指标临界值”判断告警阈值是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my fallback lookup] for alert threshold. Apply this definition — The metric boundary that triggers a notification. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看CPU会漏掉慢查询造成的用户卡顿。

Watching only CPU misses user lag caused by slow queries.

[↑ 65.21](#65-21) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-07"></a>

### 事后复盘 · Post-incident review

[65.21　监测与停用 · Monitoring and retirement](project-65.md#s21)　·　`40.07`

事故结束后分析原因与改进措施。<br>
Analyzing causes and improvements after an incident ends.

![事后复盘 · Post-incident review](figures/40-07.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“监测与停用”这一步，用一个小例子说明事后复盘。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show post-incident review in a small example for monitoring and retirement. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出下线后替代查询路径，标出事后复盘的依据。原练习是“让当事工程师陈述时间线再讨论对策”。写出迁移到监测与停用时必须改动的一个假设。

Use [my inputs] to produce this evidence — fallback lookup. Mark an example of post-incident review. Compare with the reference exercise “Have the involved engineer present the timeline before discussing actions”. Which assumption changes for monitoring and retirement?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的下线后替代查询路径]。按“事故结束后分析原因与改进措施”判断事后复盘是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my fallback lookup] for post-incident review. Apply this definition — Analyzing causes and improvements after an incident ends. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　先追责会让关键细节在复盘中被隐瞒。

Assigning blame first hides critical details during review.

[↑ 65.21](#65-21) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-17"></a>

### 迁移窗口 · Migration window

[65.21　监测与停用 · Monitoring and retirement](project-65.md#s21)　·　`05.17`

旧产品停止服务前给用户搬家的时间段。<br>
The period before sunset when users can move data.

![迁移窗口 · Migration window](figures/05-17.png)

**初阶 · Beginner**　开发带出处的展览问答助手。在“监测与停用”这一步，用一个小例子说明迁移窗口。指出我能在成品中找到的线索。

Build a source-grounded exhibition assistant. Show migration window in a small example for monitoring and retirement. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出下线后替代查询路径，标出迁移窗口的依据。原练习是“发邮件告知最后导出日期并提供模板”。写出迁移到监测与停用时必须改动的一个假设。

Use [my inputs] to produce this evidence — fallback lookup. Mark an example of migration window. Compare with the reference exercise “Email the final export date and attach a template”. Which assumption changes for monitoring and retirement?

**高阶 · Advanced**　请以AI 评测工程师的视角审查[我的下线后替代查询路径]。按“旧产品停止服务前给用户搬家的时间段”判断迁移窗口是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an AI evaluator, review [my fallback lookup] for migration window. Apply this definition — The period before sunset when users can move data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　窗口太短会让大客户数据丢失引发纠纷。

Too short a window risks data loss and client disputes.

[↑ 65.21](#65-21) · [项目 · Project](project-65.md) · [总目录 · All studios](PROJECTS.md)

[65　AI 应用与智能体开发 · AI apps and agents](project-65.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p65)

[65.01–65.21](cards-65-1.md)
