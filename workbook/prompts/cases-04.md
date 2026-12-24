<a id="top"></a>

# AI 能力专项与人机协作 · Applied AI and human oversight

[按旧分区浏览 · Destinations](CASES.md)　/　[全部分区 · Menu](README.md)

[多模型网关与配额管理 · Multi-model gateway](#c568)　/　[智能体长任务中断恢复 · Resumable agent tasks](#c569)　/　[企业自然语言查数助手 · Conversational analytics](#c570)　/　[复杂表格与图表问答 · Chart and table reasoning](#c571)　/　[数据标注团队与质控 · Annotation operations](#c573)　/　[评测集污染与近重复检查 · Evaluation data overlap audit](#c574)　/　[AI 公平性与群体差异评审 · AI fairness review](#c575)　/　[模型裁判与人类评分校准 · Human calibration of AI judges](#c576)　/　[模型推理成本与延迟优化 · Inference cost engineering](#c577)　/　[长期记忆管理与用户更正 · Editable assistant memory](#c579)　/　[小语种语料与语言工具 · Low-resource language tools](#c580)　/　[长视频事件定位与检索 · Long-video event retrieval](#c581)　/　[会议决议溯源与任务追踪 · Meeting decision tracker](#c582)　/　[生成内容来源与编辑记录 · AI content provenance](#c584)　/　[冷启动推荐实验 · Cold-start recommendations](#c585)

<a id="c568"></a>

## C568　多模型网关与配额管理 · Multi-model gateway

[65.02　模型选择 · Model selection](../../workbook/project-65.md#s02)

**原课词卡 · Related vocabulary**　[令牌预算 · Token budget](../atlas-26.md#kt65-07)　/　[调用轨迹 · Execution trace](../atlas-26.md#kt65-06)

**怎么用 · How to use**　用「模型能力与预算」练习「模型选择」。先从一条能核实的细节开始。<br>
Practise model selection with [capabilities and budget]. Start with one verifiable detail.

![多模型网关与配额管理 · Multi-model gateway · 模型能力与预算 · capabilities and budget](fig/c568.svg)

**初阶 · Start**

> 根据[模型能力与预算]，用三行写出「多模型网关与配额管理」的第一版，指出我要确认的一个细节。
>
> Draft a three-line example of Multi-model gateway using [capabilities and budget]. Identify one detail I should confirm.

**中阶 · Apply**

> 按[模型能力与预算]写分流规则，区分额度耗尽、输入过长和需要转人工。
>
> Route by [capabilities and budget] and distinguish quota, context and human fallback.

**高阶 · Review**

> 按[模型能力与预算]写分流规则，区分额度耗尽、输入过长和需要转人工。 挑一条容易被误判的输入，注明何时交还人工判断。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Route by [capabilities and budget] and distinguish quota, context and human fallback. Test an ambiguous input and specify a human review threshold. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

流畅的回答也可能遗漏依据。把「多模型网关与配额管理」放在「模型选择」里练，是为了让每项要求都能回到「模型能力与预算」核实。

Fluent answers can lack evidence. For Multi-model gateway, the check in model selection is to trace each requirement back to [capabilities and budget].

[本组目录 · Contents](#top)

<a id="c569"></a>

## C569　智能体长任务中断恢复 · Resumable agent tasks

[11.08　多步骤状态与断点续跑 · Workflow state and resumption](../../workbook/studio-11.md#t11-08)

**原课词卡 · Related vocabulary**　[检查点 · Checkpoint](../atlas-14.md#k11-08)　/　[智能体 · Agent](../atlas-21.md#kx11-1b)

**怎么用 · How to use**　用「长任务」练习「多步骤状态与断点续跑」。先从一条能核实的细节开始。<br>
Practise workflow state and resumption with [task]. Start with one verifiable detail.

![智能体长任务中断恢复 · Resumable agent tasks · 长任务 · task](fig/c569.svg)

**初阶 · Start**

> 从[长任务]挑一条记录或细节，演示「智能体长任务中断恢复」怎么提问才具体。
>
> Select one record or detail from [task] and show how to make a precise request for Resumable agent tasks.

**中阶 · Apply**

> 把[长任务]分成可保存步骤，列重启时读取哪些证据、哪些操作不得重复。
>
> Break [task] into checkpoints. Identify resume evidence and actions that must not repeat.

**高阶 · Review**

> 把[长任务]分成可保存步骤，列重启时读取哪些证据、哪些操作不得重复。 挑一条容易被误判的输入，注明何时交还人工判断。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Break [task] into checkpoints. Identify resume evidence and actions that must not repeat. Test an ambiguous input and specify a human review threshold. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

流畅的回答也可能遗漏依据。把「智能体长任务中断恢复」放在「多步骤状态与断点续跑」里练，是为了让每项要求都能回到「长任务」核实。

Fluent answers can lack evidence. For Resumable agent tasks, the check in workflow state and resumption is to trace each requirement back to [task].

[本组目录 · Contents](#top)

<a id="c570"></a>

## C570　企业自然语言查数助手 · Conversational analytics

[06.09　SQL 查询与结果核对 · SQL queries and result checks](../../workbook/studio-06.md#t06-09)

**原课词卡 · Related vocabulary**　[关联基数 · Join cardinality](../atlas-13.md#k06-09)　/　[统计粒度 · Granularity](../atlas-08.md#ko18-21)

**怎么用 · How to use**　用「表结构和业务问题」练习「SQL 查询与结果核对」。先从一条能核实的细节开始。<br>
Practise sql queries and result checks with [schema and business question]. Start with one verifiable detail.

![企业自然语言查数助手 · Conversational analytics · 表结构和业务问题 · schema and business question](fig/c570.svg)

**初阶 · Start**

> 根据[订单表和明细表]说明一行各代表什么，再帮我写统计订单数的只读查询。
>
> Explain what each row of [orders and items] represents, then write a read-only order count query.

**中阶 · Apply**

> 依据[表结构和业务问题]先反问统计粒度，再写只读查询。用一单三行明细演示如何避免重复计数。
>
> Using [schema and business question], clarify what to count before writing a read-only query. Use one order with three line items to show how to avoid double counting.

**高阶 · Review**

> 只使用[表结构和业务口径]。先确定订单主键、退款规则和统计时间。用一单含三行明细、另一单没有明细的样本，比较连接前后行数、订单数和金额。列出预期结果，说明为什么只给订单数去重仍可能多算金额。
>
> Use [schema and counting rules]. Identify the order key, refund rule and period. Test one order with three items and another with none. Compare row counts, order counts and revenue before and after joining. Show expected results and explain why distinct order counts may still inflate revenue.

**专业人士为什么这样写 · Why professionals specify this**

一单三行会把订单总额复制三次。对订单号去重只能保护订单数，金额还要在正确粒度先汇总。加一个无明细的订单还能看出连接是否漏单。

Three item rows can repeat one order total three times. Counting distinct order IDs protects counts while revenue still needs aggregation at the right level. A no-item order reveals dropped rows.

[本组目录 · Contents](#top)

<a id="c571"></a>

## C571　复杂表格与图表问答 · Chart and table reasoning

[10.05　图片、图表与截图解读 · Reading screenshots and charts](../../workbook/studio-10.md#t10-05)

**原课词卡 · Related vocabulary**　[图注核对 · Caption check](../atlas-14.md#k10-05)

**怎么用 · How to use**　用「跨页表格」练习「图片、图表与截图解读」。先从一条能核实的细节开始。<br>
Practise reading screenshots and charts with [multi-page table]. Start with one verifiable detail.

![复杂表格与图表问答 · Chart and table reasoning · 跨页表格 · multi-page table](fig/c571.svg)

**初阶 · Start**

> 根据[跨页表格]，用三行写出「复杂表格与图表问答」的第一版，指出我要确认的一个细节。
>
> Draft a three-line example of Chart and table reasoning using [multi-page table]. Identify one detail I should confirm.

**中阶 · Apply**

> 根据[跨页表格]回答问题，给页码、行列头、单位和换算过程，空格不按零算。
>
> Answer from [multi-page table] with page, headers, units and conversion. Do not treat blanks as zero.

**高阶 · Review**

> 根据[跨页表格]回答问题，给页码、行列头、单位和换算过程，空格不按零算。 挑一条容易被误判的输入，注明何时交还人工判断。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Answer from [multi-page table] with page, headers, units and conversion. Do not treat blanks as zero. Test an ambiguous input and specify a human review threshold. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

流畅的回答也可能遗漏依据。把「复杂表格与图表问答」放在「图片、图表与截图解读」里练，是为了让每项要求都能回到「跨页表格」核实。

Fluent answers can lack evidence. For Chart and table reasoning, the check in reading screenshots and charts is to trace each requirement back to [multi-page table].

[本组目录 · Contents](#top)

<a id="c573"></a>

## C573　数据标注团队与质控 · Annotation operations

**[加练 M153　标注有争议时要不要保留多种答案 · Preserve legitimate label disagreement · Practice](../fieldbook/practice-26.md#m153)**

> 对[匿名多标注记录]区分定义缺口、证据不足和存在多种合理读法。给每类安排修订说明、补材料或多标签处理。

> Group [anonymous annotations] into unclear definitions, missing evidence and valid alternate readings. Propose guideline changes, more evidence or multiple labels.

[39.02　训练数据整理与标注 · Training data and annotation](../../workbook/studio-39.md#t39-02)

**原课词卡 · Related vocabulary**　[标注一致性 · Label consistency](../atlas-17.md#k39-02)

**怎么用 · How to use**　用「标签定义」练习「训练数据整理与标注」。先从一条能核实的细节开始。<br>
Practise training data and annotation with [labels]. Start with one verifiable detail.

![数据标注团队与质控 · Annotation operations · 标签定义 · labels](fig/c573.svg)

**初阶 · Start**

> 我要处理「数据标注团队与质控」。只用[标签定义]给我一份最小示例，缺资料先问我。
>
> For Annotation operations, use [labels] to make a minimal example. Ask first if information is missing.

**中阶 · Apply**

> 把[标签定义]改成互斥判断题，给边界例子和双人分歧仲裁步骤。
>
> Turn [labels] into exclusive tests with edge cases and adjudication.

**高阶 · Review**

> 把[标签定义]改成互斥判断题，给边界例子和双人分歧仲裁步骤。 挑一条容易被误判的输入，注明何时交还人工判断。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Turn [labels] into exclusive tests with edge cases and adjudication. Test an ambiguous input and specify a human review threshold. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

流畅的回答也可能遗漏依据。把「数据标注团队与质控」放在「训练数据整理与标注」里练，是为了让每项要求都能回到「标签定义」核实。

Fluent answers can lack evidence. For Annotation operations, the check in training data and annotation is to trace each requirement back to [labels].

[本组目录 · Contents](#top)

<a id="c574"></a>

## C574　评测集污染与近重复检查 · Evaluation data overlap audit

**[加练 M157　老题见过所以得分高 · Check for evaluation overlap · Practice](../fieldbook/practice-26.md#m157)**

> 在[练习与评估题]中对照改写、同源和近似重复，移除高度重合项后再比较结果。

> Check [practice and test items] for paraphrases, shared sources and near-duplicates. Compare results after exclusion.

[106　模型评测与回归平台 · Model evaluation platform](../../workbook/labs-02.md#l106)

**原课词卡 · Related vocabulary**　[成对盲评 · Blind paired review](../labs-02.md#l106)　/　[评测集 · Evaluation set](../atlas-26.md#kt65-05)

**怎么用 · How to use**　用「训练与测试样例」练习「模型评测与回归平台」。先从一条能核实的细节开始。<br>
Practise model evaluation platform with [train and test cases]. Start with one verifiable detail.

![评测集污染与近重复检查 · Evaluation data overlap audit · 训练与测试样例 · train and test cases](fig/c574.svg)

**初阶 · Start**

> 根据[训练与测试样例]，用三行写出「评测集污染与近重复检查」的第一版，指出我要确认的一个细节。
>
> Draft a three-line example of Evaluation data overlap audit using [train and test cases]. Identify one detail I should confirm.

**中阶 · Apply**

> 对照[训练与测试样例]找近重复和同源改写，建议按来源重划并复评。
>
> Check [train and test cases] for duplicates and paraphrases. Propose a source-based split.

**高阶 · Review**

> 对照[训练与测试样例]找近重复和同源改写，建议按来源重划并复评。 挑一条容易被误判的输入，注明何时交还人工判断。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Check [train and test cases] for duplicates and paraphrases. Propose a source-based split. Test an ambiguous input and specify a human review threshold. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

流畅的回答也可能遗漏依据。把「评测集污染与近重复检查」放在「模型评测与回归平台」里练，是为了让每项要求都能回到「训练与测试样例」核实。

Fluent answers can lack evidence. For Evaluation data overlap audit, the check in model evaluation platform is to trace each requirement back to [train and test cases].

[本组目录 · Contents](#top)

<a id="c575"></a>

## C575　AI 公平性与群体差异评审 · AI fairness review

[39.11　模型解释与偏差评估 · Explainability and bias reviews](../../workbook/studio-39.md#t39-11)

**原课词卡 · Related vocabulary**　[SHAP值 · SHAP value](../atlas-17.md#k39-11)

**怎么用 · How to use**　用「分组误差表」练习「模型解释与偏差评估」。先从一条能核实的细节开始。<br>
Practise explainability and bias reviews with [group errors]. Start with one verifiable detail.

![AI 公平性与群体差异评审 · AI fairness review · 分组误差表 · group errors](fig/c575.svg)

**初阶 · Start**

> 从[分组误差表]挑一条记录或细节，演示「AI 公平性与群体差异评审」怎么提问才具体。
>
> Select one record or detail from [group errors] and show how to make a precise request for AI fairness review.

**中阶 · Apply**

> 用[分组误差表]比较漏判与误判，标出样本太少而无法下结论的组。
>
> Compare misses and false alarms in [group errors] and flag undersampled groups.

**高阶 · Review**

> 用[分组误差表]比较漏判与误判，标出样本太少而无法下结论的组。 挑一条容易被误判的输入，注明何时交还人工判断。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Compare misses and false alarms in [group errors] and flag undersampled groups. Test an ambiguous input and specify a human review threshold. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

流畅的回答也可能遗漏依据。把「AI 公平性与群体差异评审」放在「模型解释与偏差评估」里练，是为了让每项要求都能回到「分组误差表」核实。

Fluent answers can lack evidence. For AI fairness review, the check in explainability and bias reviews is to trace each requirement back to [group errors].

[本组目录 · Contents](#top)

<a id="c576"></a>

## C576　模型裁判与人类评分校准 · Human calibration of AI judges

**[加练 M005　评分器偏爱更长的答案 · Check whether judges favor length · Practice](../fieldbook/practice-01.md#m005)**

> 把[两个回答]等长改写并交换次序，按原量表盲评，列出随位置或篇幅改变的分数。

> Match the lengths of [two answers], swap order and rescore blindly. Show changes by order and length.

[106　模型评测与回归平台 · Model evaluation platform](../../workbook/labs-02.md#l106)

**原课词卡 · Related vocabulary**　[成对盲评 · Blind paired review](../labs-02.md#l106)　/　[评分锚点 · Rating anchor](../atlas-15.md#k22-03)

**怎么用 · How to use**　用「人工评分和模型评分」练习「模型评测与回归平台」。先从一条能核实的细节开始。<br>
Practise model evaluation platform with [ratings]. Start with one verifiable detail.

![模型裁判与人类评分校准 · Human calibration of AI judges · 人工评分和模型评分 · ratings](fig/c576.svg)

**初阶 · Start**

> 我要处理「模型裁判与人类评分校准」。只用[人工评分和模型评分]给我一份最小示例，缺资料先问我。
>
> For Human calibration of AI judges, use [ratings] to make a minimal example. Ask first if information is missing.

**中阶 · Apply**

> 按[人工评分和模型评分]找系统分歧，改写评分锚点并设计匿名复评。
>
> Find systematic disagreement in [ratings], refine anchors and plan blind rescoring.

**高阶 · Review**

> 按[人工评分和模型评分]找系统分歧，改写评分锚点并设计匿名复评。 挑一条容易被误判的输入，注明何时交还人工判断。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Find systematic disagreement in [ratings], refine anchors and plan blind rescoring. Test an ambiguous input and specify a human review threshold. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

流畅的回答也可能遗漏依据。把「模型裁判与人类评分校准」放在「模型评测与回归平台」里练，是为了让每项要求都能回到「人工评分和模型评分」核实。

Fluent answers can lack evidence. For Human calibration of AI judges, the check in model evaluation platform is to trace each requirement back to [ratings].

[本组目录 · Contents](#top)

<a id="c577"></a>

## C577　模型推理成本与延迟优化 · Inference cost engineering

[39.13　推理速度与资源预算 · Inference performance and costs](../../workbook/studio-39.md#t39-13)

**原课词卡 · Related vocabulary**　[推理延迟 · Inference latency](../atlas-17.md#k39-13)

**怎么用 · How to use**　用「基准记录」练习「推理速度与资源预算」。先从一条能核实的细节开始。<br>
Practise inference performance and costs with [benchmark]. Start with one verifiable detail.

![模型推理成本与延迟优化 · Inference cost engineering · 基准记录 · benchmark](fig/c577.svg)

**初阶 · Start**

> 根据[基准记录]，用三行写出「模型推理成本与延迟优化」的第一版，指出我要确认的一个细节。
>
> Draft a three-line example of Inference cost engineering using [benchmark]. Identify one detail I should confirm.

**中阶 · Apply**

> 对照[基准记录]分开报告首响应、吞吐和单次成功成本，固定输入长度。
>
> Report first response, throughput and cost per success from [benchmark] at equal input lengths.

**高阶 · Review**

> 对照[基准记录]分开报告首响应、吞吐和单次成功成本，固定输入长度。 挑一条容易被误判的输入，注明何时交还人工判断。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Report first response, throughput and cost per success from [benchmark] at equal input lengths. Test an ambiguous input and specify a human review threshold. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

流畅的回答也可能遗漏依据。把「模型推理成本与延迟优化」放在「推理速度与资源预算」里练，是为了让每项要求都能回到「基准记录」核实。

Fluent answers can lack evidence. For Inference cost engineering, the check in inference performance and costs is to trace each requirement back to [benchmark].

[本组目录 · Contents](#top)

<a id="c579"></a>

## C579　长期记忆管理与用户更正 · Editable assistant memory

**[加练 M003　让 AI 忘掉过时偏好 · Retire an outdated preference · Practice](../fieldbook/practice-01.md#m003)**

> 对[偏好记录]区分仅本次例外和长期变更。给出待修改清单，未确认前不要声称已经更新记忆。

> Separate one-off exceptions from lasting changes in [preferences]. List proposed edits without claiming a memory update.

[65.10　状态与短期记忆 · State and working memory](../../workbook/project-65.md#s10)

**原课词卡 · Related vocabulary**　[知识过期 · Knowledge staleness](../atlas-26.md#kt69-05)　/　[来源定位符 · Source locator](../atlas-26.md#kt69-04)

**怎么用 · How to use**　用「对话」练习「状态与短期记忆」。先从一条能核实的细节开始。<br>
Practise state and working memory with [chat]. Start with one verifiable detail.

![长期记忆管理与用户更正 · Editable assistant memory · 对话 · chat](fig/c579.svg)

**初阶 · Start**

> 我要处理「长期记忆管理与用户更正」。只用[对话]给我一份最小示例，缺资料先问我。
>
> For Editable assistant memory, use [chat] to make a minimal example. Ask first if information is missing.

**中阶 · Apply**

> 从[对话]区分临时要求、经确认的偏好和不得保留的信息，写查看与纠正指令。
>
> Separate temporary requests, confirmed preferences and excluded details in [chat]. Draft review and correction commands.

**高阶 · Review**

> 从[对话]区分临时要求、经确认的偏好和不得保留的信息，写查看与纠正指令。 挑一条容易被误判的输入，注明何时交还人工判断。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Separate temporary requests, confirmed preferences and excluded details in [chat]. Draft review and correction commands. Test an ambiguous input and specify a human review threshold. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

流畅的回答也可能遗漏依据。把「长期记忆管理与用户更正」放在「状态与短期记忆」里练，是为了让每项要求都能回到「对话」核实。

Fluent answers can lack evidence. For Editable assistant memory, the check in state and working memory is to trace each requirement back to [chat].

[本组目录 · Contents](#top)

<a id="c580"></a>

## C580　小语种语料与语言工具 · Low-resource language tools

[501　少数语言与方言记录 · Community language documentation](../../workbook/labs-32.md#l501)

**原课词卡 · Related vocabulary**　[时间对齐转写 · Time-aligned transcript](../labs-32.md#l501)

**怎么用 · How to use**　用「授权语料」练习「少数语言与方言记录」。先从一条能核实的细节开始。<br>
Practise community language documentation with [approved corpus]. Start with one verifiable detail.

![小语种语料与语言工具 · Low-resource language tools · 授权语料 · approved corpus](fig/c580.svg)

**初阶 · Start**

> 根据[授权语料]，用三行写出「小语种语料与语言工具」的第一版，指出我要确认的一个细节。
>
> Draft a three-line example of Low-resource language tools using [approved corpus]. Identify one detail I should confirm.

**中阶 · Apply**

> 按[授权语料]列切词歧义、方言差别和需要母语者复核的例句。
>
> Identify segmentation issues, dialect variants and examples needing speaker review in [approved corpus].

**高阶 · Review**

> 按[授权语料]列切词歧义、方言差别和需要母语者复核的例句。 挑一条容易被误判的输入，注明何时交还人工判断。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Identify segmentation issues, dialect variants and examples needing speaker review in [approved corpus]. Test an ambiguous input and specify a human review threshold. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

流畅的回答也可能遗漏依据。把「小语种语料与语言工具」放在「少数语言与方言记录」里练，是为了让每项要求都能回到「授权语料」核实。

Fluent answers can lack evidence. For Low-resource language tools, the check in community language documentation is to trace each requirement back to [approved corpus].

[本组目录 · Contents](#top)

<a id="c581"></a>

## C581　长视频事件定位与检索 · Long-video event retrieval

[116　语音转写与检索 · Speech transcription and search](../../workbook/labs-02.md#l116)

**原课词卡 · Related vocabulary**　[说话人分段 · Speaker diarisation](../labs-02.md#l116)　/　[时间码 · Timecode](../atlas-03.md#ko6-63)

**怎么用 · How to use**　用「时间码转写」练习「语音转写与检索」。先从一条能核实的细节开始。<br>
Practise speech transcription and search with [timed transcript]. Start with one verifiable detail.

![长视频事件定位与检索 · Long-video event retrieval · 时间码转写 · timed transcript](fig/c581.svg)

**初阶 · Start**

> 从[时间码转写]挑一条记录或细节，演示「长视频事件定位与检索」怎么提问才具体。
>
> Select one record or detail from [timed transcript] and show how to make a precise request for Long-video event retrieval.

**中阶 · Apply**

> 按[时间码转写]找同一事件的多次出现，列起止、原句和无法确认的画面。
>
> Locate repeated events in [timed transcript]. Give spans, quotations and unverified visuals.

**高阶 · Review**

> 按[时间码转写]找同一事件的多次出现，列起止、原句和无法确认的画面。 挑一条容易被误判的输入，注明何时交还人工判断。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Locate repeated events in [timed transcript]. Give spans, quotations and unverified visuals. Test an ambiguous input and specify a human review threshold. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

流畅的回答也可能遗漏依据。把「长视频事件定位与检索」放在「语音转写与检索」里练，是为了让每项要求都能回到「时间码转写」核实。

Fluent answers can lack evidence. For Long-video event retrieval, the check in speech transcription and search is to trace each requirement back to [timed transcript].

[本组目录 · Contents](#top)

<a id="c582"></a>

## C582　会议决议溯源与任务追踪 · Meeting decision tracker

**[加练 M037　纪要里的任务是谁接的 · Recover meeting owners · Practice](../fieldbook/practice-06.md#m037)**

> 给[纪要]每条任务附一段原话，分开提出人、实际接受人和协助人。未确认的负责人留空。

> Attach source words to each [action]. Separate proposer, confirmed owner and helper. Leave unassigned actions open.

**[加练 M035　决议撤销后通知到哪一层 · Trace the impact of reversed decisions · Practice](../fieldbook/practice-06.md#m035)**

> 把[旧决议、通知记录和撤销消息]串起来。找已执行、仅收到、转发过和仍未收到更正的人群，分别写补救消息。

> Trace [decision, notices and reversal]. Separate acted-on, received, forwarded and uncorrected cases. Draft appropriate follow-ups.

**[加练 M034　会上一句“可以考虑”算不算承诺 · Distinguish commitments from possibilities · Practice](../fieldbook/practice-06.md#m034)**

> 从[会议原话]提取提议、意向、条件承诺和明确承诺。标出谁有权答应、前提是否达成，别把“可以考虑”写成已决定。

> Classify [meeting remarks] as proposals, intentions, conditional or firm commitments. Check authority and conditions before recording decisions.

[03.04　会议决议跟进 · Decision follow-up](../../workbook/studio-03.md#t03-04)

**原课词卡 · Related vocabulary**　[行动项 · Action item](../atlas-13.md#k03-04)

**怎么用 · How to use**　用「会议记录」练习「会议决议跟进」。先从一条能核实的细节开始。<br>
Practise decision follow-up with [minutes]. Start with one verifiable detail.

![会议决议溯源与任务追踪 · Meeting decision tracker · 会议记录 · minutes](fig/c582.svg)

**初阶 · Start**

> 我要处理「会议决议溯源与任务追踪」。只用[会议记录]给我一份最小示例，缺资料先问我。
>
> For Meeting decision tracker, use [minutes] to make a minimal example. Ask first if information is missing.

**中阶 · Apply**

> 从[会议记录]分开提议和已决事项，逐条附原话时间、责任人和未定期限。
>
> Separate proposals from decisions in [minutes] with timestamps, owners and unresolved dates.

**高阶 · Review**

> 从[会议记录]分开提议和已决事项，逐条附原话时间、责任人和未定期限。 挑一条容易被误判的输入，注明何时交还人工判断。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Separate proposals from decisions in [minutes] with timestamps, owners and unresolved dates. Test an ambiguous input and specify a human review threshold. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

流畅的回答也可能遗漏依据。把「会议决议溯源与任务追踪」放在「会议决议跟进」里练，是为了让每项要求都能回到「会议记录」核实。

Fluent answers can lack evidence. For Meeting decision tracker, the check in decision follow-up is to trace each requirement back to [minutes].

[本组目录 · Contents](#top)

<a id="c584"></a>

## C584　生成内容来源与编辑记录 · AI content provenance

[119　AI 使用治理与透明披露 · AI governance and disclosure](../../workbook/labs-02.md#l119)

**原课词卡 · Related vocabulary**　[模型卡 · Model card](../labs-02.md#l119)

**怎么用 · How to use**　用「素材与编辑历史」练习「AI 使用治理与透明披露」。先从一条能核实的细节开始。<br>
Practise ai governance and disclosure with [edit history]. Start with one verifiable detail.

![生成内容来源与编辑记录 · AI content provenance · 素材与编辑历史 · edit history](fig/c584.svg)

**初阶 · Start**

> 从[素材与编辑历史]挑一条记录或细节，演示「生成内容来源与编辑记录」怎么提问才具体。
>
> Select one record or detail from [edit history] and show how to make a precise request for AI content provenance.

**中阶 · Apply**

> 依据[素材与编辑历史]写来源说明，区分原始、生成、人工修改和未知部分。
>
> Use [edit history] to separate original, generated, human-edited and unknown elements.

**高阶 · Review**

> 依据[素材与编辑历史]写来源说明，区分原始、生成、人工修改和未知部分。 挑一条容易被误判的输入，注明何时交还人工判断。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Use [edit history] to separate original, generated, human-edited and unknown elements. Test an ambiguous input and specify a human review threshold. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

流畅的回答也可能遗漏依据。把「生成内容来源与编辑记录」放在「AI 使用治理与透明披露」里练，是为了让每项要求都能回到「素材与编辑历史」核实。

Fluent answers can lack evidence. For AI content provenance, the check in ai governance and disclosure is to trace each requirement back to [edit history].

[本组目录 · Contents](#top)

<a id="c585"></a>

## C585　冷启动推荐实验 · Cold-start recommendations

[114　个性化推荐系统 · Recommender systems](../../workbook/labs-02.md#l114)

**原课词卡 · Related vocabulary**　[冷启动 · Cold start](../labs-02.md#l114)

**怎么用 · How to use**　用「没有历史记录的用户」练习「个性化推荐系统」。先从一条能核实的细节开始。<br>
Practise recommender systems with [new users]. Start with one verifiable detail.

![冷启动推荐实验 · Cold-start recommendations · 没有历史记录的用户 · new users](fig/c585.svg)

**初阶 · Start**

> 我要处理「冷启动推荐实验」。只用[没有历史记录的用户]给我一份最小示例，缺资料先问我。
>
> For Cold-start recommendations, use [new users] to make a minimal example. Ask first if information is missing.

**中阶 · Apply**

> 为[没有历史记录的用户]设计首轮选择题，比较相关性和多样性，允许跳过。
>
> Ask optional first-use questions for [new users] and compare relevance with variety.

**高阶 · Review**

> 为[没有历史记录的用户]设计首轮选择题，比较相关性和多样性，允许跳过。 挑一条容易被误判的输入，注明何时交还人工判断。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Ask optional first-use questions for [new users] and compare relevance with variety. Test an ambiguous input and specify a human review threshold. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

流畅的回答也可能遗漏依据。把「冷启动推荐实验」放在「个性化推荐系统」里练，是为了让每项要求都能回到「没有历史记录的用户」核实。

Fluent answers can lack evidence. For Cold-start recommendations, the check in recommender systems is to trace each requirement back to [new users].

[本组目录 · Contents](#top)
