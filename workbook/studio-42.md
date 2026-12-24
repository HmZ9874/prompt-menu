<a id="start"></a>

# 42　生产制造与质量管理 · Manufacturing & quality　/　工作室 · Studio

[全部工作室 · All studios](STUDIOS.md)　/　[原分区 · Original](42.md)　/　[13 项练习 · Labs](#tasks)　/　[研究 · Research](#reading)　/　[评分 · Review](STUDIOS.md#review)

**制造波动 · Variation**　遮住图底的结论，先写下 A、B 分别支持什么判断。
Cover the conclusion. What can you infer from A and B separately?

![制造波动 · Variation — 4, 5, 6 · 1, 5, 9 · A 均值 5 · Mean 5 · B 均值 5 · Mean 5 · 平均值相同，极差分别为 2 和 8。 · Equal means, ranges of two and eight.](figures/studio-42.png)

<a id="courses"></a>

## 两份资料怎样一起用 · Reading two teaching resources together

**麻省理工学院 · MIT**　[制造过程控制大纲 · Control of manufacturing processes](https://ocw.mit.edu/courses/2-830j-control-of-manufacturing-processes-sma-6303-spring-2008/pages/syllabus/)

把统计质量控制与制造过程分析放在同一课程内。
Study statistical quality control alongside manufacturing process analysis.

**麻省理工学院 · MIT**　[统计过程控制讲义 · Statistical process control lecture](https://ocw.mit.edu/courses/2-008-design-and-manufacturing-ii-spring-2025/mit2_008_s25_lec12.pdf)

借过程控制视角恢复观测顺序。把相同数值重新排序，哪些关于持续偏移的说法会变？
Restore observation order for a process view. Reorder the same values and see which claims about persistent drift change.

**课程分析 · Analysis**

课程大纲给出质量控制的整体位置，专题讲义提供按序观察的入口。把均值相同的两批样本按原顺序展开。
Pair the wider manufacturing syllabus with the control lecture. Restore the original sequences of two batches with the same mean.

**课堂评议 · Critique**

保留样本次序和批次。相同平均值可能来自持续漂移或偶然离群，哪种附加记录能区分？
Retain lot and time order. Which additional record distinguishes gradual drift from an outlier at the same mean?

**两轮提交 · Two submissions**

1. 做一份从发现到复核都能追踪的记录。
   Create a record traceable from discovery to review.
2. 换一批次或测量人复核，区分过程异常与测量误差。
   Recheck another batch or operator to separate process variation from measurement error.

本页的变式、数据和评议由本项目设计。图示用于理解术语，练习可以另换场景。研究只提供方法参考。
The variants, data and critiques are original teaching examples. Diagrams illustrate concepts and may use a different scene. Readings inform the method.

<a id="tasks"></a>

## 选一项练习 · Choose a lab

| ID | 任务 · Task | 只改一件事 · Change one condition |
| --- | --- | --- |
| 42.01 | [可制造性评审 · Design for manufacturing](#t42-01) | 样件改为批量情形 · Prototype becomes a batch |
| 42.02 | [工艺路线与工序卡 · Process routes and work instructions](#t42-02) | 两步顺序互换 · Two operations swap |
| 42.03 | [生产排程与瓶颈分析 · Production schedules and bottlenecks](#t42-03) | 上游速度翻倍 · Upstream rate doubles |
| 42.04 | [车间布局与工位平衡 · Factory layout and line balancing](#t42-04) | 等待时间未记录 · Waiting time omitted |
| 42.05 | [首件确认与来料检验 · First article and incoming inspections](#t42-05) | 首件记录缺一项 · One field missing |
| 42.06 | [检验计划与抽样记录 · Inspection and sampling plans](#t42-06) | 样本来自同一时段 · Samples from one shift |
| 42.07 | [量具校验与测量一致性 · Measurement system checks](#t42-07) | 同件测量结果不同 · Repeated readings differ |
| 42.08 | [过程控制图与变异分析 · Process control charts](#t42-08) | 控制限被写成规格限 · Control and specification mixed |
| 42.09 | [失效模式与影响分析 · Failure mode and effects analysis](#t42-09) | 低频但后果严重 · Rare high-impact failure |
| 42.10 | [质量异常与纠正措施 · Nonconformities and corrective actions](#t42-10) | 隔离记录缺一批 · Missing lot in register |
| 42.11 | [批次追溯与召回资料 · Lot traceability and recall records](#t42-11) | 批号跨两批复用 · Lot identifier reused |
| 42.12 | [设备保养与停机分析 · Maintenance and downtime analysis](#t42-12) | 停机跨越交班 · Downtime spans shifts |
| 42.13 | [持续改进与精益生产 · Lean production and improvement](#t42-13) | 下一轮没有复测 · Retest absent |

<a id="reading"></a>

## 研究怎样改变练习 · Research into practice

先选一篇，写下你愿意借用的一种方法和不能套用的一个结论。把这两句附在高阶提示词后。
Choose a reading. Append one method you can borrow and one inference you would withhold to the advanced prompt.

- [R42 稀缺缺陷样本 · Scarce defect data](STUDIO-RESEARCH.md#r42)　初步研究把合成缺陷与表达不确定性的分类结合，讨论误收和误拒的不同代价。 **课堂应用与边界**　将存疑样品单列复核。模拟缺陷的表现不能替代现场验收。
  - Preliminary work combines synthetic defects with uncertainty-aware inspection and considers asymmetric error costs. **Application and limits**　Route uncertain items for review. Synthetic performance cannot replace field acceptance.
- [R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　MATE-CAD 在保持参考结构的条件下比较不同描述，关注装配连接和运动关系。 **课堂应用与边界**　核对连接表与外观图。渲染正确无法证明装配或承载合格。
  - MATE-CAD varies descriptions against a fixed reference and examines assembly connections and motion. **Application and limits**　Compare connection records with renders. Appearance cannot establish fit or structural suitability.

---

<a id="t42-01"></a>

## 42.01　可制造性评审 · Design for manufacturing

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C932　注塑件设计与模具评审 · Injection moulding review](prompts/cases-30.md#c932)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-30.md#c932)

> 由[注塑件草图]列分型、脱模方向与外观风险问题。
>
> Ask about parting, release direction and finish for [moulding].

**[C933　钣金展开与折弯设计评审 · Sheet metal design](prompts/cases-30.md#c933)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-30.md#c933)

> 核对[钣金展开图]折弯标记、尺寸来源和干涉疑点。
>
> Review folds, dimensions and clashes on [flat pattern].

[本章目录 · Tasks](#tasks)　/　[原课中文](42.md#zh-42-01) · [Original EN](42.md#en-42-01)　/　[课程对读 · Courses](#courses)

**可制造性 · Manufacturability**　设计阶段核对零件能否用现有工艺做出。 Check at design stage whether parts can be made with current processes.

![可制造性 · Manufacturability — 设计阶段核对零件能否用现有工艺做出。 Check at design stage whether parts can be made with current processes.](figures/42-01.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 制造过程控制大纲 · Control of manufacturing processes](https://ocw.mit.edu/courses/2-830j-control-of-manufacturing-processes-sma-6303-spring-2008/pages/syllabus/)

把统计质量控制与制造过程分析放在同一课程内。 本题用“可制造性”检查批量情境新增的重复性要求。
Study statistical quality control alongside manufacturing process analysis. For this exercise, use Manufacturability to examine repeatability requirement at scale.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 对照图纸公差与刀具能力逐项打分 | 样件改为批量情形 | 批量情境新增的重复性要求 |
| Score each drawing tolerance against tool capability | Prototype becomes a batch | repeatability requirement at scale |

**初阶 · Beginner**

> 我在做「可制造性评审」。用一个虚构小例子教我什么是“可制造性”。对照图纸公差与刀具能力逐项打分。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Design for manufacturing. Teach me “Manufacturability” with a small fictional example. Score each drawing tolerance against tool capability. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「可制造性评审」的可制造性。A 版先这样做。对照图纸公差与刀具能力逐项打分。B 版只改这个条件——样件改为批量情形。把变化与不变量分列。提交批量情境新增的重复性要求。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Manufacturability in Design for manufacturing. Version A — Score each drawing tolerance against tool capability. Change only this condition in B — Prototype becomes a batch. Compare what changes and what holds. Document repeatability requirement at scale. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以质量工程师的视角评审「可制造性评审」。材料为[工序、批次、测量记录与判定标准]。本题要检查可制造性。对照图纸公差与刀具能力逐项打分。先记录原判断，再引入情境“样件改为批量情形”。换一批次或测量人复核，区分过程异常与测量误差。做一份从发现到复核都能追踪的记录。重点复核批量情境新增的重复性要求。解释取舍时考虑这一点——忽略装配间隙会在量产时批量报废。未实测的部分写成待验证假设。

> Review Design for manufacturing in the role of the quality engineer using fictional or redacted material. Use [Process, lot, measurements and criteria]. Focus on Manufacturability. Score each drawing tolerance against tool capability. Record the initial decision before the change “Prototype becomes a batch”. Recheck another batch or operator to separate process variation from measurement error. Create a record traceable from discovery to review. Verify repeatability requirement at scale. Justify your decision in light of this observation — Ignoring assembly clearances causes mass scrap in production. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

忽略装配间隙会在量产时批量报废。
Ignoring assembly clearances causes mass scrap in production.

**方法借鉴 · Method transfer**　[R42 稀缺缺陷样本 · Scarce defect data](STUDIO-RESEARCH.md#r42)　/　[研究原文 · Source](https://arxiv.org/abs/2608.21967)

将存疑样品单列复核。模拟缺陷的表现不能替代现场验收。 哪一点也适用于“样件改为批量情形”的情境？
Route uncertain items for review. Synthetic performance cannot replace field acceptance. Which part transfers to the variation “Prototype becomes a batch”?


---

<a id="t42-02"></a>

## 42.02　工艺路线与工序卡 · Process routes and work instructions

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C934　机加工工艺与数控仿真 · Machining process simulation](prompts/cases-30.md#c934)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-30.md#c934)

> 把[零件图]改成虚拟工序卡，逐道写余量和检查点。
>
> Draft a simulated process sheet with stock allowances for [part].

[本章目录 · Tasks](#tasks)　/　[原课中文](42.md#zh-42-02) · [Original EN](42.md#en-42-02)　/　[课程对读 · Courses](#courses)

**工艺路线 · Process routing**　产品依次经过哪些工序的规定。 The ordered sequence of operations for a product.

![工艺路线 · Process routing — 产品依次经过哪些工序的规定。 The ordered sequence of operations for a product.](figures/42-02.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 制造过程控制大纲 · Control of manufacturing processes](https://ocw.mit.edu/courses/2-830j-control-of-manufacturing-processes-sma-6303-spring-2008/pages/syllabus/)

把统计质量控制与制造过程分析放在同一课程内。 本题用“工艺路线”检查调序后缺少的前置输入。
Study statistical quality control alongside manufacturing process analysis. For this exercise, use Process routing to examine missing input after reordering.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在示例路线卡上给每一步关联工序号和责任工位 | 两步顺序互换 | 调序后缺少的前置输入 |
| Link each step on a sample routing card to an operation ID and station | Two operations swap | missing input after reordering |

**初阶 · Beginner**

> 我在做「工艺路线与工序卡」。用一个虚构小例子教我什么是“工艺路线”。在示例路线卡上给每一步关联工序号和责任工位。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Process routes and work instructions. Teach me “Process routing” with a small fictional example. Link each step on a sample routing card to an operation ID and station. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「工艺路线与工序卡」的工艺路线。A 版先这样做。在示例路线卡上给每一步关联工序号和责任工位。B 版只改这个条件——两步顺序互换。把变化与不变量分列。提交调序后缺少的前置输入。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Process routing in Process routes and work instructions. Version A — Link each step on a sample routing card to an operation ID and station. Change only this condition in B — Two operations swap. Compare what changes and what holds. Document missing input after reordering. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以质量工程师的视角评审「工艺路线与工序卡」。材料为[工序、批次、测量记录与判定标准]。本题要检查工艺路线。在示例路线卡上给每一步关联工序号和责任工位。先记录原判断，再引入情境“两步顺序互换”。换一批次或测量人复核，区分过程异常与测量误差。做一份从发现到复核都能追踪的记录。重点复核调序后缺少的前置输入。解释取舍时考虑这一点——工序颠倒会让已精磨面被夹伤。未实测的部分写成待验证假设。

> Review Process routes and work instructions in the role of the quality engineer using fictional or redacted material. Use [Process, lot, measurements and criteria]. Focus on Process routing. Link each step on a sample routing card to an operation ID and station. Record the initial decision before the change “Two operations swap”. Recheck another batch or operator to separate process variation from measurement error. Create a record traceable from discovery to review. Verify missing input after reordering. Justify your decision in light of this observation — Reversing operations damages already ground surfaces. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

工序颠倒会让已精磨面被夹伤。
Reversing operations damages already ground surfaces.

**方法借鉴 · Method transfer**　[R42 稀缺缺陷样本 · Scarce defect data](STUDIO-RESEARCH.md#r42)　/　[研究原文 · Source](https://arxiv.org/abs/2608.21967)

将存疑样品单列复核。模拟缺陷的表现不能替代现场验收。 哪一点也适用于“两步顺序互换”的情境？
Route uncertain items for review. Synthetic performance cannot replace field acceptance. Which part transfers to the variation “Two operations swap”?


---

<a id="t42-03"></a>

## 42.03　生产排程与瓶颈分析 · Production schedules and bottlenecks

[本章目录 · Tasks](#tasks)　/　[原课中文](42.md#zh-42-03) · [Original EN](42.md#en-42-03)　/　[课程对读 · Courses](#courses)

**瓶颈工序 · Bottleneck operation**　限制整体产出的环节。 The step limiting overall throughput.

![瓶颈工序 · Bottleneck operation — 限制整体产出的环节。 The step limiting overall throughput.](figures/42-03.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 制造过程控制大纲 · Control of manufacturing processes](https://ocw.mit.edu/courses/2-830j-control-of-manufacturing-processes-sma-6303-spring-2008/pages/syllabus/)

把统计质量控制与制造过程分析放在同一课程内。 本题用“瓶颈工序”检查产能受限的首个环节。
Study statistical quality control alongside manufacturing process analysis. For this exercise, use Bottleneck operation to examine first capacity bottleneck.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在单机串联且无停机的例子中比较各站每件用时 | 上游速度翻倍 | 产能受限的首个环节 |
| Compare time per item on a serial line with one machine per step and no downtime | Upstream rate doubles | first capacity bottleneck |

**初阶 · Beginner**

> 我在做「生产排程与瓶颈分析」。用一个虚构小例子教我什么是“瓶颈工序”。在单机串联且无停机的例子中比较各站每件用时。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Production schedules and bottlenecks. Teach me “Bottleneck operation” with a small fictional example. Compare time per item on a serial line with one machine per step and no downtime. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「生产排程与瓶颈分析」的瓶颈工序。A 版先这样做。在单机串联且无停机的例子中比较各站每件用时。B 版只改这个条件——上游速度翻倍。把变化与不变量分列。提交产能受限的首个环节。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Bottleneck operation in Production schedules and bottlenecks. Version A — Compare time per item on a serial line with one machine per step and no downtime. Change only this condition in B — Upstream rate doubles. Compare what changes and what holds. Document first capacity bottleneck. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以质量工程师的视角评审「生产排程与瓶颈分析」。材料为[工序、批次、测量记录与判定标准]。本题要检查瓶颈工序。在单机串联且无停机的例子中比较各站每件用时。先记录原判断，再引入情境“上游速度翻倍”。换一批次或测量人复核，区分过程异常与测量误差。做一份从发现到复核都能追踪的记录。重点复核产能受限的首个环节。解释取舍时考虑这一点——按平均产能排产会在瓶颈处堆积在制品。未实测的部分写成待验证假设。

> Review Production schedules and bottlenecks in the role of the quality engineer using fictional or redacted material. Use [Process, lot, measurements and criteria]. Focus on Bottleneck operation. Compare time per item on a serial line with one machine per step and no downtime. Record the initial decision before the change “Upstream rate doubles”. Recheck another batch or operator to separate process variation from measurement error. Create a record traceable from discovery to review. Verify first capacity bottleneck. Justify your decision in light of this observation — Scheduling by average capacity builds WIP at the bottleneck. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

按平均产能排产会在瓶颈处堆积在制品。
Scheduling by average capacity builds WIP at the bottleneck.

**方法借鉴 · Method transfer**　[R42 稀缺缺陷样本 · Scarce defect data](STUDIO-RESEARCH.md#r42)　/　[研究原文 · Source](https://arxiv.org/abs/2608.21967)

将存疑样品单列复核。模拟缺陷的表现不能替代现场验收。 哪一点也适用于“上游速度翻倍”的情境？
Route uncertain items for review. Synthetic performance cannot replace field acceptance. Which part transfers to the variation “Upstream rate doubles”?


---

<a id="t42-04"></a>

## 42.04　车间布局与工位平衡 · Factory layout and line balancing

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C935　夹具治具与工位防错 · Fixture and error-proofing design](prompts/cases-30.md#c935)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-30.md#c935)

> 根据[误装案例]写定位提示、反装识别与复核要求。
>
> Use [assembly error] to specify orientation cues and review.

[本章目录 · Tasks](#tasks)　/　[原课中文](42.md#zh-42-04) · [Original EN](42.md#en-42-04)　/　[课程对读 · Courses](#courses)

**价值流图 · Value stream map**　同时呈现物料、信息流转和等待的流程图。 Map showing material, information and waits across a process.

![价值流图 · Value stream map — 同时呈现物料、信息流转和等待的流程图。 Map showing material, information and waits across a process.](figures/42-04.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 制造过程控制大纲 · Control of manufacturing processes](https://ocw.mit.edu/courses/2-830j-control-of-manufacturing-processes-sma-6303-spring-2008/pages/syllabus/)

把统计质量控制与制造过程分析放在同一课程内。 本题用“价值流图”检查未计入总时长的等待段。
Study statistical quality control alongside manufacturing process analysis. For this exercise, use Value stream map to examine unrecorded waiting interval.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在图中分别标出处理时间和等候时间 | 等待时间未记录 | 未计入总时长的等待段 |
| Mark processing and waiting times separately | Waiting time omitted | unrecorded waiting interval |

**初阶 · Beginner**

> 我在做「车间布局与工位平衡」。用一个虚构小例子教我什么是“价值流图”。在图中分别标出处理时间和等候时间。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Factory layout and line balancing. Teach me “Value stream map” with a small fictional example. Mark processing and waiting times separately. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「车间布局与工位平衡」的价值流图。A 版先这样做。在图中分别标出处理时间和等候时间。B 版只改这个条件——等待时间未记录。把变化与不变量分列。提交未计入总时长的等待段。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Value stream map in Factory layout and line balancing. Version A — Mark processing and waiting times separately. Change only this condition in B — Waiting time omitted. Compare what changes and what holds. Document unrecorded waiting interval. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以质量工程师的视角评审「车间布局与工位平衡」。材料为[工序、批次、测量记录与判定标准]。本题要检查价值流图。在图中分别标出处理时间和等候时间。先记录原判断，再引入情境“等待时间未记录”。换一批次或测量人复核，区分过程异常与测量误差。做一份从发现到复核都能追踪的记录。重点复核未计入总时长的等待段。解释取舍时考虑这一点——长距离搬运增加磕碰和等待浪费。未实测的部分写成待验证假设。

> Review Factory layout and line balancing in the role of the quality engineer using fictional or redacted material. Use [Process, lot, measurements and criteria]. Focus on Value stream map. Mark processing and waiting times separately. Record the initial decision before the change “Waiting time omitted”. Recheck another batch or operator to separate process variation from measurement error. Create a record traceable from discovery to review. Verify unrecorded waiting interval. Justify your decision in light of this observation — Long transport adds handling damage and waiting waste. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

长距离搬运增加磕碰和等待浪费。
Long transport adds handling damage and waiting waste.

**方法借鉴 · Method transfer**　[R42 稀缺缺陷样本 · Scarce defect data](STUDIO-RESEARCH.md#r42)　/　[研究原文 · Source](https://arxiv.org/abs/2608.21967)

将存疑样品单列复核。模拟缺陷的表现不能替代现场验收。 哪一点也适用于“等待时间未记录”的情境？
Route uncertain items for review. Synthetic performance cannot replace field acceptance. Which part transfers to the variation “Waiting time omitted”?


---

<a id="t42-05"></a>

## 42.05　首件确认与来料检验 · First article and incoming inspections

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C950　供应商首件与样品批准 · First article approval](prompts/cases-31.md#c950)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-31.md#c950)

> 按[首件标准]逐项配对结果、偏差和复验要求。
>
> Pair [first-article criteria] with results, deviations and retests.

[本章目录 · Tasks](#tasks)　/　[原课中文](42.md#zh-42-05) · [Original EN](42.md#en-42-05)　/　[课程对读 · Courses](#courses)

**首件检验 · First article inspection**　按要求核对首件样品的特性并留下记录。 A documented check of initial sample characteristics against specified requirements.

![首件检验 · First article inspection — 按要求核对首件样品的特性并留下记录。 A documented check of initial sample characteristics against specified requirements.](figures/42-05.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 统计过程控制讲义 · Statistical process control lecture](https://ocw.mit.edu/courses/2-008-design-and-manufacturing-ii-spring-2025/mit2_008_s25_lec12.pdf)

借过程控制视角恢复观测顺序。把相同数值重新排序，哪些关于持续偏移的说法会变？ 本题用“首件检验”检查首件未记录的检验项。
Restore observation order for a process view. Reorder the same values and see which claims about persistent drift change. For this exercise, use First article inspection to examine missing first-article field.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把图纸要求和首件实测值对应，标明待复核项 | 首件记录缺一项 | 首件未记录的检验项 |
| Match drawing requirements to first article results and flag items for review | One field missing | missing first-article field |

**初阶 · Beginner**

> 我在做「首件确认与来料检验」。用一个虚构小例子教我什么是“首件检验”。把图纸要求和首件实测值对应，标明待复核项。指出新手最容易看错的一处，用一句话教我检查。

> I am working on First article and incoming inspections. Teach me “First article inspection” with a small fictional example. Match drawing requirements to first article results and flag items for review. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「首件确认与来料检验」的首件检验。A 版先这样做。把图纸要求和首件实测值对应，标明待复核项。B 版只改这个条件——首件记录缺一项。把变化与不变量分列。提交首件未记录的检验项。缺少材料时写明怎样核实。

> Use [my material and goal] to practise First article inspection in First article and incoming inspections. Version A — Match drawing requirements to first article results and flag items for review. Change only this condition in B — One field missing. Compare what changes and what holds. Document missing first-article field. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以质量工程师的视角评审「首件确认与来料检验」。材料为[工序、批次、测量记录与判定标准]。本题要检查首件检验。把图纸要求和首件实测值对应，标明待复核项。先记录原判断，再引入情境“首件记录缺一项”。换一批次或测量人复核，区分过程异常与测量误差。做一份从发现到复核都能追踪的记录。重点复核首件未记录的检验项。解释取舍时考虑这一点——首件能较早暴露设定错误，但不能代替批次检验。未实测的部分写成待验证假设。

> Review First article and incoming inspections in the role of the quality engineer using fictional or redacted material. Use [Process, lot, measurements and criteria]. Focus on First article inspection. Match drawing requirements to first article results and flag items for review. Record the initial decision before the change “One field missing”. Recheck another batch or operator to separate process variation from measurement error. Create a record traceable from discovery to review. Verify missing first-article field. Justify your decision in light of this observation — An initial check can expose setup errors early but cannot replace lot checks. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

首件能较早暴露设定错误，但不能代替批次检验。
An initial check can expose setup errors early but cannot replace lot checks.

**方法借鉴 · Method transfer**　[R42 稀缺缺陷样本 · Scarce defect data](STUDIO-RESEARCH.md#r42)　/　[研究原文 · Source](https://arxiv.org/abs/2608.21967)

将存疑样品单列复核。模拟缺陷的表现不能替代现场验收。 哪一点也适用于“首件记录缺一项”的情境？
Route uncertain items for review. Synthetic performance cannot replace field acceptance. Which part transfers to the variation “One field missing”?


---

<a id="t42-06"></a>

## 42.06　检验计划与抽样记录 · Inspection and sampling plans

[本章目录 · Tasks](#tasks)　/　[原课中文](42.md#zh-42-06) · [Original EN](42.md#en-42-06)　/　[课程对读 · Courses](#courses)

**样本量 · Sample size**　从批次中实际抽出检查的件数。 Number of units sampled from the lot.

![样本量 · Sample size — 从批次中实际抽出检查的件数。 Number of units sampled from the lot.](figures/42-06.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 统计过程控制讲义 · Statistical process control lecture](https://ocw.mit.edu/courses/2-008-design-and-manufacturing-ii-spring-2025/mit2_008_s25_lec12.pdf)

借过程控制视角恢复观测顺序。把相同数值重新排序，哪些关于持续偏移的说法会变？ 本题用“样本量”检查样本未覆盖的时段。
Restore observation order for a process view. Reorder the same values and see which claims about persistent drift change. For this exercise, use Sample size to examine time windows outside the sample.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 对比计划和记录中的抽样件数，标记差额 | 样本来自同一时段 | 样本未覆盖的时段 |
| Compare planned and recorded sample counts and flag gaps | Samples from one shift | time windows outside the sample |

**初阶 · Beginner**

> 我在做「检验计划与抽样记录」。用一个虚构小例子教我什么是“样本量”。对比计划和记录中的抽样件数，标记差额。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Inspection and sampling plans. Teach me “Sample size” with a small fictional example. Compare planned and recorded sample counts and flag gaps. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「检验计划与抽样记录」的样本量。A 版先这样做。对比计划和记录中的抽样件数，标记差额。B 版只改这个条件——样本来自同一时段。把变化与不变量分列。提交样本未覆盖的时段。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Sample size in Inspection and sampling plans. Version A — Compare planned and recorded sample counts and flag gaps. Change only this condition in B — Samples from one shift. Compare what changes and what holds. Document time windows outside the sample. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以质量工程师的视角评审「检验计划与抽样记录」。材料为[工序、批次、测量记录与判定标准]。本题要检查样本量。对比计划和记录中的抽样件数，标记差额。先记录原判断，再引入情境“样本来自同一时段”。换一批次或测量人复核，区分过程异常与测量误差。做一份从发现到复核都能追踪的记录。重点复核样本未覆盖的时段。解释取舍时考虑这一点——缺少抽样数量就无法判断检验记录是否符合既定计划。未实测的部分写成待验证假设。

> Review Inspection and sampling plans in the role of the quality engineer using fictional or redacted material. Use [Process, lot, measurements and criteria]. Focus on Sample size. Compare planned and recorded sample counts and flag gaps. Record the initial decision before the change “Samples from one shift”. Recheck another batch or operator to separate process variation from measurement error. Create a record traceable from discovery to review. Verify time windows outside the sample. Justify your decision in light of this observation — Sample counts show whether the inspection followed the stated plan. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

缺少抽样数量就无法判断检验记录是否符合既定计划。
Sample counts show whether the inspection followed the stated plan.

**方法借鉴 · Method transfer**　[R42 稀缺缺陷样本 · Scarce defect data](STUDIO-RESEARCH.md#r42)　/　[研究原文 · Source](https://arxiv.org/abs/2608.21967)

将存疑样品单列复核。模拟缺陷的表现不能替代现场验收。 哪一点也适用于“样本来自同一时段”的情境？
Route uncertain items for review. Synthetic performance cannot replace field acceptance. Which part transfers to the variation “Samples from one shift”?


---

<a id="t42-07"></a>

## 42.07　量具校验与测量一致性 · Measurement system checks

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C949　量具测量系统能力评估 · Measurement system analysis](prompts/cases-31.md#c949)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-31.md#c949)

> 将[重复测量]拆分为同人重复、人员间差异和样件差异。
>
> Separate repeat, operator and part effects in [measurements].

**[C1221　计量参考件与溯源档案 · Metrology traceability](prompts/cases-51.md#c1221)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-51.md#c1221)

> 依据[参考件证书]追溯编号、测量范围和复校日期，标缺失证据。
>
> Trace [reference certificates] to IDs, ranges, recalibration and gaps.

[本章目录 · Tasks](#tasks)　/　[原课中文](42.md#zh-42-07) · [Original EN](42.md#en-42-07)　/　[课程对读 · Courses](#courses)

**测量重复性 · Measurement repeatability**　在相同条件下反复测同一件时读数的接近程度。 Closeness of repeated measurements of one item under the same conditions.

![测量重复性 · Measurement repeatability — 在相同条件下反复测同一件时读数的接近程度。 Closeness of repeated measurements of one item under the same conditions.](figures/42-07.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 统计过程控制讲义 · Statistical process control lecture](https://ocw.mit.edu/courses/2-008-design-and-manufacturing-ii-spring-2025/mit2_008_s25_lec12.pdf)

借过程控制视角恢复观测顺序。把相同数值重新排序，哪些关于持续偏移的说法会变？ 本题用“测量重复性”检查同件重复测量的离散程度。
Restore observation order for a process view. Reorder the same values and see which claims about persistent drift change. For this exercise, use Measurement repeatability to examine spread of repeated readings.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 比较同一人用同一量具重复测量的三次读数 | 同件测量结果不同 | 同件重复测量的离散程度 |
| Compare three repeated readings by one person using one gauge | Repeated readings differ | spread of repeated readings |

**初阶 · Beginner**

> 我在做「量具校验与测量一致性」。用一个虚构小例子教我什么是“测量重复性”。比较同一人用同一量具重复测量的三次读数。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Measurement system checks. Teach me “Measurement repeatability” with a small fictional example. Compare three repeated readings by one person using one gauge. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「量具校验与测量一致性」的测量重复性。A 版先这样做。比较同一人用同一量具重复测量的三次读数。B 版只改这个条件——同件测量结果不同。把变化与不变量分列。提交同件重复测量的离散程度。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Measurement repeatability in Measurement system checks. Version A — Compare three repeated readings by one person using one gauge. Change only this condition in B — Repeated readings differ. Compare what changes and what holds. Document spread of repeated readings. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以质量工程师的视角评审「量具校验与测量一致性」。材料为[工序、批次、测量记录与判定标准]。本题要检查测量重复性。比较同一人用同一量具重复测量的三次读数。先记录原判断，再引入情境“同件测量结果不同”。换一批次或测量人复核，区分过程异常与测量误差。做一份从发现到复核都能追踪的记录。重点复核同件重复测量的离散程度。解释取舍时考虑这一点——重复性好仍可能存在系统偏差，需要另与参考值比对。未实测的部分写成待验证假设。

> Review Measurement system checks in the role of the quality engineer using fictional or redacted material. Use [Process, lot, measurements and criteria]. Focus on Measurement repeatability. Compare three repeated readings by one person using one gauge. Record the initial decision before the change “Repeated readings differ”. Recheck another batch or operator to separate process variation from measurement error. Create a record traceable from discovery to review. Verify spread of repeated readings. Justify your decision in light of this observation — A repeatable gauge may still be biased. Compare against a separate reference. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

重复性好仍可能存在系统偏差，需要另与参考值比对。
A repeatable gauge may still be biased. Compare against a separate reference.

**方法借鉴 · Method transfer**　[R42 稀缺缺陷样本 · Scarce defect data](STUDIO-RESEARCH.md#r42)　/　[研究原文 · Source](https://arxiv.org/abs/2608.21967)

将存疑样品单列复核。模拟缺陷的表现不能替代现场验收。 哪一点也适用于“同件测量结果不同”的情境？
Route uncertain items for review. Synthetic performance cannot replace field acceptance. Which part transfers to the variation “Repeated readings differ”?


---

<a id="t42-08"></a>

## 42.08　过程控制图与变异分析 · Process control charts

[本章目录 · Tasks](#tasks)　/　[原课中文](42.md#zh-42-08) · [Original EN](42.md#en-42-08)　/　[课程对读 · Courses](#courses)

**控制界限 · Control limits**　依据过程数据估计的正常波动边界。 Bounds estimated from process data to describe routine variation.

![控制界限 · Control limits — 依据过程数据估计的正常波动边界。 Bounds estimated from process data to describe routine variation.](figures/42-08.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 统计过程控制讲义 · Statistical process control lecture](https://ocw.mit.edu/courses/2-008-design-and-manufacturing-ii-spring-2025/mit2_008_s25_lec12.pdf)

借过程控制视角恢复观测顺序。把相同数值重新排序，哪些关于持续偏移的说法会变？ 本题用“控制界限”检查控制限和规格限各自来源。
Restore observation order for a process view. Reorder the same values and see which claims about persistent drift change. For this exercise, use Control limits to examine sources of control and specification limits.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在时间图中标出给定的上下控制限和越界点 | 控制限被写成规格限 | 控制限和规格限各自来源 |
| Mark supplied control limits and outlying points on a time plot | Control and specification mixed | sources of control and specification limits |

**初阶 · Beginner**

> 我在做「过程控制图与变异分析」。用一个虚构小例子教我什么是“控制界限”。在时间图中标出给定的上下控制限和越界点。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Process control charts. Teach me “Control limits” with a small fictional example. Mark supplied control limits and outlying points on a time plot. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「过程控制图与变异分析」的控制界限。A 版先这样做。在时间图中标出给定的上下控制限和越界点。B 版只改这个条件——控制限被写成规格限。把变化与不变量分列。提交控制限和规格限各自来源。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Control limits in Process control charts. Version A — Mark supplied control limits and outlying points on a time plot. Change only this condition in B — Control and specification mixed. Compare what changes and what holds. Document sources of control and specification limits. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以质量工程师的视角评审「过程控制图与变异分析」。材料为[工序、批次、测量记录与判定标准]。本题要检查控制界限。在时间图中标出给定的上下控制限和越界点。先记录原判断，再引入情境“控制限被写成规格限”。换一批次或测量人复核，区分过程异常与测量误差。做一份从发现到复核都能追踪的记录。重点复核控制限和规格限各自来源。解释取舍时考虑这一点——控制限反映过程表现，不能拿来替代客户的规格限。未实测的部分写成待验证假设。

> Review Process control charts in the role of the quality engineer using fictional or redacted material. Use [Process, lot, measurements and criteria]. Focus on Control limits. Mark supplied control limits and outlying points on a time plot. Record the initial decision before the change “Control and specification mixed”. Recheck another batch or operator to separate process variation from measurement error. Create a record traceable from discovery to review. Verify sources of control and specification limits. Justify your decision in light of this observation — Control limits describe process behavior. They do not replace customer specifications. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

控制限反映过程表现，不能拿来替代客户的规格限。
Control limits describe process behavior. They do not replace customer specifications.

**方法借鉴 · Method transfer**　[R42 稀缺缺陷样本 · Scarce defect data](STUDIO-RESEARCH.md#r42)　/　[研究原文 · Source](https://arxiv.org/abs/2608.21967)

将存疑样品单列复核。模拟缺陷的表现不能替代现场验收。 哪一点也适用于“控制限被写成规格限”的情境？
Route uncertain items for review. Synthetic performance cannot replace field acceptance. Which part transfers to the variation “Control and specification mixed”?


---

<a id="t42-09"></a>

## 42.09　失效模式与影响分析 · Failure mode and effects analysis

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C938　消费产品耐用性测试设计 · Durability test planning](prompts/cases-30.md#c938)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-30.md#c938)

> 就[消费品]列失效模式、样本限制和提前停止标准。
>
> List failure modes, sample limits and stop criteria for [product].

[本章目录 · Tasks](#tasks)　/　[原课中文](42.md#zh-42-09) · [Original EN](42.md#en-42-09)　/　[课程对读 · Courses](#courses)

**失效模式与影响分析 · Failure mode and effects analysis (FMEA)**　系统列出可能出错点及其后果和对策。 Systematically list possible errors their consequences and countermeasures.

![失效模式与影响分析 · Failure mode and effects analysis (FMEA) — 系统列出可能出错点及其后果和对策。 Systematically list possible errors their consequences and countermeasures.](figures/42-09.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 统计过程控制讲义 · Statistical process control lecture](https://ocw.mit.edu/courses/2-008-design-and-manufacturing-ii-spring-2025/mit2_008_s25_lec12.pdf)

借过程控制视角恢复观测顺序。把相同数值重新排序，哪些关于持续偏移的说法会变？ 本题用“失效模式与影响分析”检查严重度与发生频次分项。
Restore observation order for a process view. Reorder the same values and see which claims about persistent drift change. For this exercise, use Failure mode and effects analysis (FMEA) to examine separate severity and frequency.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 对每个工序填FMEA表评严重度频度探测度 | 低频但后果严重 | 严重度与发生频次分项 |
| Fill FMEA sheet per operation rating severity occurrence detection | Rare high-impact failure | separate severity and frequency |

**初阶 · Beginner**

> 我在做「失效模式与影响分析」。用一个虚构小例子教我什么是“失效模式与影响分析”。对每个工序填FMEA表评严重度频度探测度。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Failure mode and effects analysis. Teach me “Failure mode and effects analysis (FMEA)” with a small fictional example. Fill FMEA sheet per operation rating severity occurrence detection. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「失效模式与影响分析」的失效模式与影响分析。A 版先这样做。对每个工序填FMEA表评严重度频度探测度。B 版只改这个条件——低频但后果严重。把变化与不变量分列。提交严重度与发生频次分项。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Failure mode and effects analysis (FMEA) in Failure mode and effects analysis. Version A — Fill FMEA sheet per operation rating severity occurrence detection. Change only this condition in B — Rare high-impact failure. Compare what changes and what holds. Document separate severity and frequency. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以质量工程师的视角评审「失效模式与影响分析」。材料为[工序、批次、测量记录与判定标准]。本题要检查失效模式与影响分析。对每个工序填FMEA表评严重度频度探测度。先记录原判断，再引入情境“低频但后果严重”。换一批次或测量人复核，区分过程异常与测量误差。做一份从发现到复核都能追踪的记录。重点复核严重度与发生频次分项。解释取舍时考虑这一点——低探测度的隐患会在客户手中才暴露。未实测的部分写成待验证假设。

> Review Failure mode and effects analysis in the role of the quality engineer using fictional or redacted material. Use [Process, lot, measurements and criteria]. Focus on Failure mode and effects analysis (FMEA). Fill FMEA sheet per operation rating severity occurrence detection. Record the initial decision before the change “Rare high-impact failure”. Recheck another batch or operator to separate process variation from measurement error. Create a record traceable from discovery to review. Verify separate severity and frequency. Justify your decision in light of this observation — Low detectability risks surface only at customer site. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

低探测度的隐患会在客户手中才暴露。
Low detectability risks surface only at customer site.

**方法借鉴 · Method transfer**　[R42 稀缺缺陷样本 · Scarce defect data](STUDIO-RESEARCH.md#r42)　/　[研究原文 · Source](https://arxiv.org/abs/2608.21967)

将存疑样品单列复核。模拟缺陷的表现不能替代现场验收。 哪一点也适用于“低频但后果严重”的情境？
Route uncertain items for review. Synthetic performance cannot replace field acceptance. Which part transfers to the variation “Rare high-impact failure”?


---

<a id="t42-10"></a>

## 42.10　质量异常与纠正措施 · Nonconformities and corrective actions

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C951　客诉根因与纠正措施 · Corrective action management](prompts/cases-31.md#c951)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-31.md#c951)

> 从[投诉记录]区分现象、根因假设、临时处置与效果复查。
>
> Separate symptoms, cause hypotheses, containment and review in [complaints].

[本章目录 · Tasks](#tasks)　/　[原课中文](42.md#zh-42-10) · [Original EN](42.md#en-42-10)　/　[课程对读 · Courses](#courses)

**临时遏制措施 · Interim containment**　根因尚未消除前临时阻止问题扩散的安排。 A temporary step to limit spread while the cause remains open.

![临时遏制措施 · Interim containment — 根因尚未消除前临时阻止问题扩散的安排。 A temporary step to limit spread while the cause remains open.](figures/42-10.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 统计过程控制讲义 · Statistical process control lecture](https://ocw.mit.edu/courses/2-008-design-and-manufacturing-ii-spring-2025/mit2_008_s25_lec12.pdf)

借过程控制视角恢复观测顺序。把相同数值重新排序，哪些关于持续偏移的说法会变？ 本题用“临时遏制措施”检查缺少隔离凭据的批次。
Restore observation order for a process view. Reorder the same values and see which claims about persistent drift change. For this exercise, use Interim containment to examine lot lacking containment record.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把临时隔离、根因验证和长期纠正分成三个节点 | 隔离记录缺一批 | 缺少隔离凭据的批次 |
| Separate temporary isolation, cause verification and permanent correction | Missing lot in register | lot lacking containment record |

**初阶 · Beginner**

> 我在做「质量异常与纠正措施」。用一个虚构小例子教我什么是“临时遏制措施”。把临时隔离、根因验证和长期纠正分成三个节点。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Nonconformities and corrective actions. Teach me “Interim containment” with a small fictional example. Separate temporary isolation, cause verification and permanent correction. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「质量异常与纠正措施」的临时遏制措施。A 版先这样做。把临时隔离、根因验证和长期纠正分成三个节点。B 版只改这个条件——隔离记录缺一批。把变化与不变量分列。提交缺少隔离凭据的批次。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Interim containment in Nonconformities and corrective actions. Version A — Separate temporary isolation, cause verification and permanent correction. Change only this condition in B — Missing lot in register. Compare what changes and what holds. Document lot lacking containment record. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以质量工程师的视角评审「质量异常与纠正措施」。材料为[工序、批次、测量记录与判定标准]。本题要检查临时遏制措施。把临时隔离、根因验证和长期纠正分成三个节点。先记录原判断，再引入情境“隔离记录缺一批”。换一批次或测量人复核，区分过程异常与测量误差。做一份从发现到复核都能追踪的记录。重点复核缺少隔离凭据的批次。解释取舍时考虑这一点——只换料不查根因会让同一缺陷反复出现。未实测的部分写成待验证假设。

> Review Nonconformities and corrective actions in the role of the quality engineer using fictional or redacted material. Use [Process, lot, measurements and criteria]. Focus on Interim containment. Separate temporary isolation, cause verification and permanent correction. Record the initial decision before the change “Missing lot in register”. Recheck another batch or operator to separate process variation from measurement error. Create a record traceable from discovery to review. Verify lot lacking containment record. Justify your decision in light of this observation — Replacing material without root cause lets same defect recur. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只换料不查根因会让同一缺陷反复出现。
Replacing material without root cause lets same defect recur.

**方法借鉴 · Method transfer**　[R42 稀缺缺陷样本 · Scarce defect data](STUDIO-RESEARCH.md#r42)　/　[研究原文 · Source](https://arxiv.org/abs/2608.21967)

将存疑样品单列复核。模拟缺陷的表现不能替代现场验收。 哪一点也适用于“隔离记录缺一批”的情境？
Route uncertain items for review. Synthetic performance cannot replace field acceptance. Which part transfers to the variation “Missing lot in register”?


---

<a id="t42-11"></a>

## 42.11　批次追溯与召回资料 · Lot traceability and recall records

[本章目录 · Tasks](#tasks)　/　[原课中文](42.md#zh-42-11) · [Original EN](42.md#en-42-11)　/　[课程对读 · Courses](#courses)

**批次追溯 · Lot traceability**　能查到某成品用了哪批原料何时谁做的。 Trace which raw batch went into a product when and who made it.

![批次追溯 · Lot traceability — 能查到某成品用了哪批原料何时谁做的。 Trace which raw batch went into a product when and who made it.](figures/42-11.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 制造过程控制大纲 · Control of manufacturing processes](https://ocw.mit.edu/courses/2-830j-control-of-manufacturing-processes-sma-6303-spring-2008/pages/syllabus/)

把统计质量控制与制造过程分析放在同一课程内。 本题用“批次追溯”检查重复批号对应的时间记录。
Study statistical quality control alongside manufacturing process analysis. For this exercise, use Lot traceability to examine timestamps separating duplicate lot IDs.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 给每箱贴唯一码关联投料记录 | 批号跨两批复用 | 重复批号对应的时间记录 |
| Tag each box with unique code linked to input records | Lot identifier reused | timestamps separating duplicate lot IDs |

**初阶 · Beginner**

> 我在做「批次追溯与召回资料」。用一个虚构小例子教我什么是“批次追溯”。给每箱贴唯一码关联投料记录。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Lot traceability and recall records. Teach me “Lot traceability” with a small fictional example. Tag each box with unique code linked to input records. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「批次追溯与召回资料」的批次追溯。A 版先这样做。给每箱贴唯一码关联投料记录。B 版只改这个条件——批号跨两批复用。把变化与不变量分列。提交重复批号对应的时间记录。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Lot traceability in Lot traceability and recall records. Version A — Tag each box with unique code linked to input records. Change only this condition in B — Lot identifier reused. Compare what changes and what holds. Document timestamps separating duplicate lot IDs. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以质量工程师的视角评审「批次追溯与召回资料」。材料为[工序、批次、测量记录与判定标准]。本题要检查批次追溯。给每箱贴唯一码关联投料记录。先记录原判断，再引入情境“批号跨两批复用”。换一批次或测量人复核，区分过程异常与测量误差。做一份从发现到复核都能追踪的记录。重点复核重复批号对应的时间记录。解释取舍时考虑这一点——没有追溯就无法界定召回范围扩大损失。未实测的部分写成待验证假设。

> Review Lot traceability and recall records in the role of the quality engineer using fictional or redacted material. Use [Process, lot, measurements and criteria]. Focus on Lot traceability. Tag each box with unique code linked to input records. Record the initial decision before the change “Lot identifier reused”. Recheck another batch or operator to separate process variation from measurement error. Create a record traceable from discovery to review. Verify timestamps separating duplicate lot IDs. Justify your decision in light of this observation — Without traceability recall scope widens and losses grow. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

没有追溯就无法界定召回范围扩大损失。
Without traceability recall scope widens and losses grow.

**方法借鉴 · Method transfer**　[R42 稀缺缺陷样本 · Scarce defect data](STUDIO-RESEARCH.md#r42)　/　[研究原文 · Source](https://arxiv.org/abs/2608.21967)

将存疑样品单列复核。模拟缺陷的表现不能替代现场验收。 哪一点也适用于“批号跨两批复用”的情境？
Route uncertain items for review. Synthetic performance cannot replace field acceptance. Which part transfers to the variation “Lot identifier reused”?


---

<a id="t42-12"></a>

## 42.12　设备保养与停机分析 · Maintenance and downtime analysis

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C954　设备停机与产能损失分析 · Downtime analytics](prompts/cases-31.md#c954)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-31.md#c954)

> 从[停机日志]按原因统计损失时长，扣除重叠区间。
>
> Sum downtime by cause in [logs] removing overlaps.

[本章目录 · Tasks](#tasks)　/　[原课中文](42.md#zh-42-12) · [Original EN](42.md#en-42-12)　/　[课程对读 · Courses](#courses)

**停机时间 · Downtime**　按约定口径统计设备不可用的时长。 Time that equipment is unavailable under a stated definition.

![停机时间 · Downtime — 按约定口径统计设备不可用的时长。 Time that equipment is unavailable under a stated definition.](figures/42-12.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 制造过程控制大纲 · Control of manufacturing processes](https://ocw.mit.edu/courses/2-830j-control-of-manufacturing-processes-sma-6303-spring-2008/pages/syllabus/)

把统计质量控制与制造过程分析放在同一课程内。 本题用“停机时间”检查跨班次停机的去重时长。
Study statistical quality control alongside manufacturing process analysis. For this exercise, use Downtime to examine downtime excluding shift overlap.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 分别汇总计划停机和故障停机分钟数 | 停机跨越交班 | 跨班次停机的去重时长 |
| Total planned and unplanned downtime in minutes separately | Downtime spans shifts | downtime excluding shift overlap |

**初阶 · Beginner**

> 我在做「设备保养与停机分析」。用一个虚构小例子教我什么是“停机时间”。分别汇总计划停机和故障停机分钟数。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Maintenance and downtime analysis. Teach me “Downtime” with a small fictional example. Total planned and unplanned downtime in minutes separately. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「设备保养与停机分析」的停机时间。A 版先这样做。分别汇总计划停机和故障停机分钟数。B 版只改这个条件——停机跨越交班。把变化与不变量分列。提交跨班次停机的去重时长。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Downtime in Maintenance and downtime analysis. Version A — Total planned and unplanned downtime in minutes separately. Change only this condition in B — Downtime spans shifts. Compare what changes and what holds. Document downtime excluding shift overlap. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以质量工程师的视角评审「设备保养与停机分析」。材料为[工序、批次、测量记录与判定标准]。本题要检查停机时间。分别汇总计划停机和故障停机分钟数。先记录原判断，再引入情境“停机跨越交班”。换一批次或测量人复核，区分过程异常与测量误差。做一份从发现到复核都能追踪的记录。重点复核跨班次停机的去重时长。解释取舍时考虑这一点——把计划保养和故障合计会掩盖非计划停机的变化。未实测的部分写成待验证假设。

> Review Maintenance and downtime analysis in the role of the quality engineer using fictional or redacted material. Use [Process, lot, measurements and criteria]. Focus on Downtime. Total planned and unplanned downtime in minutes separately. Record the initial decision before the change “Downtime spans shifts”. Recheck another batch or operator to separate process variation from measurement error. Create a record traceable from discovery to review. Verify downtime excluding shift overlap. Justify your decision in light of this observation — Mixing maintenance and breakdowns hides changes in unplanned downtime. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

把计划保养和故障合计会掩盖非计划停机的变化。
Mixing maintenance and breakdowns hides changes in unplanned downtime.

**方法借鉴 · Method transfer**　[R42 稀缺缺陷样本 · Scarce defect data](STUDIO-RESEARCH.md#r42)　/　[研究原文 · Source](https://arxiv.org/abs/2608.21967)

将存疑样品单列复核。模拟缺陷的表现不能替代现场验收。 哪一点也适用于“停机跨越交班”的情境？
Route uncertain items for review. Synthetic performance cannot replace field acceptance. Which part transfers to the variation “Downtime spans shifts”?


---

<a id="t42-13"></a>

## 42.13　持续改进与精益生产 · Lean production and improvement

[本章目录 · Tasks](#tasks)　/　[原课中文](42.md#zh-42-13) · [Original EN](42.md#en-42-13)　/　[课程对读 · Courses](#courses)

**计划、执行、检查、处理循环 · Plan–Do–Check–Act (PDCA)**　先试行再用结果决定是否采用的改进循环。 A cycle that uses evidence from a trial to guide adoption.

![计划、执行、检查、处理循环 · Plan–Do–Check–Act (PDCA) — 先试行再用结果决定是否采用的改进循环。 A cycle that uses evidence from a trial to guide adoption.](figures/42-13.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 统计过程控制讲义 · Statistical process control lecture](https://ocw.mit.edu/courses/2-008-design-and-manufacturing-ii-spring-2025/mit2_008_s25_lec12.pdf)

借过程控制视角恢复观测顺序。把相同数值重新排序，哪些关于持续偏移的说法会变？ 本题用“计划、执行、检查、处理循环”检查未完成的下一轮复查。
Restore observation order for a process view. Reorder the same values and see which claims about persistent drift change. For this exercise, use Plan–Do–Check–Act (PDCA) to examine missing follow-up check.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 为每个阶段写一项产物，检查未通过则返回计划 | 下一轮没有复测 | 未完成的下一轮复查 |
| Name one output per stage and return to planning if the check fails | Retest absent | missing follow-up check |

**初阶 · Beginner**

> 我在做「持续改进与精益生产」。用一个虚构小例子教我什么是“计划、执行、检查、处理循环”。为每个阶段写一项产物，检查未通过则返回计划。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Lean production and improvement. Teach me “Plan–Do–Check–Act (PDCA)” with a small fictional example. Name one output per stage and return to planning if the check fails. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「持续改进与精益生产」的计划、执行、检查、处理循环。A 版先这样做。为每个阶段写一项产物，检查未通过则返回计划。B 版只改这个条件——下一轮没有复测。把变化与不变量分列。提交未完成的下一轮复查。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Plan–Do–Check–Act (PDCA) in Lean production and improvement. Version A — Name one output per stage and return to planning if the check fails. Change only this condition in B — Retest absent. Compare what changes and what holds. Document missing follow-up check. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以质量工程师的视角评审「持续改进与精益生产」。材料为[工序、批次、测量记录与判定标准]。本题要检查计划、执行、检查、处理循环。为每个阶段写一项产物，检查未通过则返回计划。先记录原判断，再引入情境“下一轮没有复测”。换一批次或测量人复核，区分过程异常与测量误差。做一份从发现到复核都能追踪的记录。重点复核未完成的下一轮复查。解释取舍时考虑这一点——零散改善无法累积效益需系统化推进。未实测的部分写成待验证假设。

> Review Lean production and improvement in the role of the quality engineer using fictional or redacted material. Use [Process, lot, measurements and criteria]. Focus on Plan–Do–Check–Act (PDCA). Name one output per stage and return to planning if the check fails. Record the initial decision before the change “Retest absent”. Recheck another batch or operator to separate process variation from measurement error. Create a record traceable from discovery to review. Verify missing follow-up check. Justify your decision in light of this observation — Scattered improvements fail to compound gains need systematic drive. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

零散改善无法累积效益需系统化推进。
Scattered improvements fail to compound gains need systematic drive.

**方法借鉴 · Method transfer**　[R42 稀缺缺陷样本 · Scarce defect data](STUDIO-RESEARCH.md#r42)　/　[研究原文 · Source](https://arxiv.org/abs/2608.21967)

将存疑样品单列复核。模拟缺陷的表现不能替代现场验收。 哪一点也适用于“下一轮没有复测”的情境？
Route uncertain items for review. Synthetic performance cannot replace field acceptance. Which part transfers to the variation “Retest absent”?

[回到本章 · Top](#start)　/　[全部工作室 · All studios](STUDIOS.md)　/　[**43　买房、租房与装修 · Housing & renovation**](studio-43.md)
