<a id="start"></a>

# 21　项目管理与协作 · Project management　/　工作室 · Studio

[全部工作室 · All studios](STUDIOS.md)　/　[原分区 · Original](21.md)　/　[13 项练习 · Labs](#tasks)　/　[研究 · Research](#reading)　/　[评分 · Review](STUDIOS.md#review)

**排程变化 · Scheduling**　遮住图底的结论，先写下 A、B 分别支持什么判断。
Cover the conclusion. What can you infer from A and B separately?

![排程变化 · Scheduling — 工期各 3 天、2 天 · Jobs of 3 and 2 days · A 串行 5 天 · Serial 5 days · B 并行 3 天 · Parallel 3 days · 并行需要无前置依赖且资源可用。 · Parallel work requires capacity and independence.](figures/studio-21.png)

<a id="courses"></a>

## 两份资料怎样一起用 · Reading two teaching resources together

**麻省理工学院 · MIT**　[项目管理课表 · Project management calendar](https://ocw.mit.edu/courses/1-040-project-management-spring-2004/pages/calendar/)

课表从确定性排程推进到概率排程，再涉及风险与质量监控。
Deterministic and probabilistic scheduling lead into risk and quality monitoring.

**麻省理工斯隆管理学院 · MIT Sloan**　[管理沟通作业 · Managerial communication assignments](https://ocw.mit.edu/courses/15-280-communication-for-managers-fall-2016/pages/assignments/)

从论证提纲写到配合演示的书面说明，考虑决策者还要说服哪些人。
An argument outline develops into a written companion to a presentation for decision makers and further audiences.

**课程分析 · Analysis**

排程图会显示依赖，沟通材料会揭示双方是否同意交接。把尚未答复的依赖单列为待确认。
A schedule shows dependencies. Messages reveal whether the handover was agreed. Flag dependencies without confirmation.

**课堂评议 · Critique**

同一计划分别按正常与延误情形排一次。哪里有真实余量，哪里只是没有写清依赖？
Schedule normal and delayed runs. Which spare time is real and which reflects missing dependencies?

**两轮提交 · Two submissions**

1. 交付可分配的工作表，列出责任、时间和前置条件。
   Build a work plan with owners, times and prerequisites.
2. 假设一项关键任务延期，重算受影响的节点和可用余量。
   Delay one critical activity and recompute affected milestones and available slack.

本页的变式、数据和评议由本项目设计。图示用于理解术语，练习可以另换场景。研究只提供方法参考。
The variants, data and critiques are original teaching examples. Diagrams illustrate concepts and may use a different scene. Readings inform the method.

<a id="tasks"></a>

## 选一项练习 · Choose a lab

| ID | 任务 · Task | 只改一件事 · Change one condition |
| --- | --- | --- |
| 21.01 | [项目章程与范围界定 · Project charters and scope](#t21-01) | 客户临时多要一种格式 · Extra format requested |
| 21.02 | [工作分解与估时 · Work breakdown and estimates](#t21-02) | 两个工作包共用一人 · Shared contributor |
| 21.03 | [里程碑与甘特图 · Milestones and Gantt charts](#t21-03) | 上游延期两天 · Upstream delay of two days |
| 21.04 | [关键路径与依赖排程 · Critical paths and dependency schedules](#t21-04) | 备用时间被提前用掉 · Float consumed early |
| 21.05 | [人力排班与产能 · Staffing and capacity](#t21-05) | 同一设备同时被预订 · Double-booked equipment |
| 21.06 | [责任分工与协作约定 · Roles and team agreements](#t21-06) | 两人都认为对方批准 · Approval ownership unclear |
| 21.07 | [敏捷迭代与看板 · Sprints and Kanban](#t21-07) | 中途增加工作量 · Scope increases midway |
| 21.08 | [多项目优先级 · Portfolio prioritization](#t21-08) | 第一优先项失去预算 · Top item loses funding |
| 21.09 | [工期与预算跟踪 · Schedule and budget tracking](#t21-09) | 已付款但未验收 · Paid before acceptance |
| 21.10 | [风险登记与应对预案 · Risk planning](#t21-10) | 预警阈值恰好达到 · Exactly on trigger |
| 21.11 | [需求变更评估 · Change impact analysis](#t21-11) | 变更只影响一个接口 · One interface affected |
| 21.12 | [供应商交付与验收 · Vendor deliverables](#t21-12) | 测试通过但文档缺失 · Tests pass, docs missing |
| 21.13 | [项目结项与复盘 · Closeout and retrospectives](#t21-13) | 同一问题换了名称 · Recurring issue renamed |

<a id="reading"></a>

## 研究怎样改变练习 · Research into practice

先选一篇，写下你愿意借用的一种方法和不能套用的一个结论。把这两句附在高阶提示词后。
Choose a reading. Append one method you can borrow and one inference you would withhold to the advanced prompt.

- [R21 协作痕迹 · Collaboration traces](STUDIO-RESEARCH.md#r21)　研究提出通过协作记录衡量群体呈现团队特征的程度，无需事先划定团队。 **课堂应用与边界**　补记未上线的交接。发言次数不足以衡量个人贡献。
  - A trace-based method examines team-like properties of activity without assuming fixed team boundaries. **Application and limits**　Include offline handoffs. Message counts cannot measure individual contribution.
- [R63 多人日程 · Group scheduling](STUDIO-RESEARCH.md#r63)　Togedule 的初步研究与受控实验考察怎样调整候选时间和呈现方式。 **课堂应用与边界**　记录没有被展示的候选时间。选中一项不能证明所有人都同意。
  - Formative work and controlled experiments with Togedule examine how meeting options are selected and displayed. **Application and limits**　Log omitted slots. A selection cannot establish unanimous agreement.
- [R71 线下协作 · Office contact](STUDIO-RESEARCH.md#r71)　工作论文考察每月线下办公安排及到访后同事间沟通的变化。 **课堂应用与边界**　将沟通时长与问题解决率并列。接触更多不能单独证明交付更好。
  - A working paper examines monthly office contact and subsequent communication among colleagues. **Application and limits**　Pair time spent communicating with resolution. More contact alone cannot establish better delivery.

---

<a id="t21-01"></a>

## 21.01　项目章程与范围界定 · Project charters and scope

[本章目录 · Tasks](#tasks)　/　[原课中文](21.md#zh-21-01) · [Original EN](21.md#en-21-01)　/　[课程对读 · Courses](#courses)

**范围蔓延 · Scope creep**　未走变更流程就悄悄加进的需求。 Requirements added without a change request.

![范围蔓延 · Scope creep — 未走变更流程就悄悄加进的需求。 Requirements added without a change request.](figures/21-01.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 项目管理课表 · Project management calendar](https://ocw.mit.edu/courses/1-040-project-management-spring-2004/pages/calendar/)

课表从确定性排程推进到概率排程，再涉及风险与质量监控。 本题用“范围蔓延”检查新增格式的额外工时。
Deterministic and probabilistic scheduling lead into risk and quality monitoring. For this exercise, use Scope creep to examine effort for the additional format.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在章程里写明本期不做的功能清单 | 客户临时多要一种格式 | 新增格式的额外工时 |
| List what is out of scope in the charter | Extra format requested | effort for the additional format |

**初阶 · Beginner**

> 我在做「项目章程与范围界定」。用一个虚构小例子教我什么是“范围蔓延”。在章程里写明本期不做的功能清单。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Project charters and scope. Teach me “Scope creep” with a small fictional example. List what is out of scope in the charter. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「项目章程与范围界定」的范围蔓延。A 版先这样做。在章程里写明本期不做的功能清单。B 版只改这个条件——客户临时多要一种格式。把变化与不变量分列。提交新增格式的额外工时。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Scope creep in Project charters and scope. Version A — List what is out of scope in the charter. Change only this condition in B — Extra format requested. Compare what changes and what holds. Document effort for the additional format. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以项目经理的视角评审「项目章程与范围界定」。材料为[范围、资源、承诺日期与已知依赖]。本题要检查范围蔓延。在章程里写明本期不做的功能清单。先记录原判断，再引入情境“客户临时多要一种格式”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。交付可分配的工作表，列出责任、时间和前置条件。重点复核新增格式的额外工时。解释取舍时考虑这一点——没有边界清单团队会默认接受所有新想法。未实测的部分写成待验证假设。

> Review Project charters and scope in the role of the project manager using fictional or redacted material. Use [Scope, resources, commitments and dependencies]. Focus on Scope creep. List what is out of scope in the charter. Record the initial decision before the change “Extra format requested”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Build a work plan with owners, times and prerequisites. Verify effort for the additional format. Justify your decision in light of this observation — Without a boundary list the team assumes every new idea is included. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

没有边界清单团队会默认接受所有新想法。
Without a boundary list the team assumes every new idea is included.

**方法借鉴 · Method transfer**　[R21 协作痕迹 · Collaboration traces](STUDIO-RESEARCH.md#r21)　/　[研究原文 · Source](https://arxiv.org/abs/2610.13529)

补记未上线的交接。发言次数不足以衡量个人贡献。 哪一点也适用于“客户临时多要一种格式”的情境？
Include offline handoffs. Message counts cannot measure individual contribution. Which part transfers to the variation “Extra format requested”?


---

<a id="t21-02"></a>

## 21.02　工作分解与估时 · Work breakdown and estimates

[本章目录 · Tasks](#tasks)　/　[原课中文](21.md#zh-21-02) · [Original EN](21.md#en-21-02)　/　[课程对读 · Courses](#courses)

**工作包 · Work package**　WBS最底层可独立估算的任务单元。 The smallest WBS element that can be estimated alone.

![工作包 · Work package — WBS最底层可独立估算的任务单元。 The smallest WBS element that can be estimated alone.](figures/21-02.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 项目管理课表 · Project management calendar](https://ocw.mit.edu/courses/1-040-project-management-spring-2004/pages/calendar/)

课表从确定性排程推进到概率排程，再涉及风险与质量监控。 本题用“工作包”检查共享人员的重叠时段。
Deterministic and probabilistic scheduling lead into risk and quality monitoring. For this exercise, use Work package to examine shared worker overlap.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 给工作包写明单个可验收成果、负责人、估时范围和假设 | 两个工作包共用一人 | 共享人员的重叠时段 |
| Give each package a verifiable outcome, owner, time estimate and assumptions | Shared contributor | shared worker overlap |

**初阶 · Beginner**

> 我在做「工作分解与估时」。用一个虚构小例子教我什么是“工作包”。给工作包写明单个可验收成果、负责人、估时范围和假设。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Work breakdown and estimates. Teach me “Work package” with a small fictional example. Give each package a verifiable outcome, owner, time estimate and assumptions. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「工作分解与估时」的工作包。A 版先这样做。给工作包写明单个可验收成果、负责人、估时范围和假设。B 版只改这个条件——两个工作包共用一人。把变化与不变量分列。提交共享人员的重叠时段。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Work package in Work breakdown and estimates. Version A — Give each package a verifiable outcome, owner, time estimate and assumptions. Change only this condition in B — Shared contributor. Compare what changes and what holds. Document shared worker overlap. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以项目经理的视角评审「工作分解与估时」。材料为[范围、资源、承诺日期与已知依赖]。本题要检查工作包。给工作包写明单个可验收成果、负责人、估时范围和假设。先记录原判断，再引入情境“两个工作包共用一人”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。交付可分配的工作表，列出责任、时间和前置条件。重点复核共享人员的重叠时段。解释取舍时考虑这一点——拆得太粗估时误差大且无法指派到人。未实测的部分写成待验证假设。

> Review Work breakdown and estimates in the role of the project manager using fictional or redacted material. Use [Scope, resources, commitments and dependencies]. Focus on Work package. Give each package a verifiable outcome, owner, time estimate and assumptions. Record the initial decision before the change “Shared contributor”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Build a work plan with owners, times and prerequisites. Verify shared worker overlap. Justify your decision in light of this observation — Coarse breakdowns make estimates unreliable and ownership unclear. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

拆得太粗估时误差大且无法指派到人。
Coarse breakdowns make estimates unreliable and ownership unclear.

**方法借鉴 · Method transfer**　[R21 协作痕迹 · Collaboration traces](STUDIO-RESEARCH.md#r21)　/　[研究原文 · Source](https://arxiv.org/abs/2610.13529)

补记未上线的交接。发言次数不足以衡量个人贡献。 哪一点也适用于“两个工作包共用一人”的情境？
Include offline handoffs. Message counts cannot measure individual contribution. Which part transfers to the variation “Shared contributor”?


---

<a id="t21-03"></a>

## 21.03　里程碑与甘特图 · Milestones and Gantt charts

[本章目录 · Tasks](#tasks)　/　[原课中文](21.md#zh-21-03) · [Original EN](21.md#en-21-03)　/　[课程对读 · Courses](#courses)

**前置任务 · Predecessor task**　通过依赖关系影响本任务的上游任务。 An upstream activity linked to another by a scheduling dependency.

![前置任务 · Predecessor task — 通过依赖关系影响本任务的上游任务。 An upstream activity linked to another by a scheduling dependency.](figures/21-03.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 项目管理课表 · Project management calendar](https://ocw.mit.edu/courses/1-040-project-management-spring-2004/pages/calendar/)

课表从确定性排程推进到概率排程，再涉及风险与质量监控。 本题用“前置任务”检查最早受影响的下游日期。
Deterministic and probabilistic scheduling lead into risk and quality monitoring. For this exercise, use Predecessor task to examine first affected downstream date.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在甘特图里给每个任务标出依赖的前置编号 | 上游延期两天 | 最早受影响的下游日期 |
| Tag each task with its predecessor ID in the Gantt chart | Upstream delay of two days | first affected downstream date |

**初阶 · Beginner**

> 我在做「里程碑与甘特图」。用一个虚构小例子教我什么是“前置任务”。在甘特图里给每个任务标出依赖的前置编号。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Milestones and Gantt charts. Teach me “Predecessor task” with a small fictional example. Tag each task with its predecessor ID in the Gantt chart. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「里程碑与甘特图」的前置任务。A 版先这样做。在甘特图里给每个任务标出依赖的前置编号。B 版只改这个条件——上游延期两天。把变化与不变量分列。提交最早受影响的下游日期。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Predecessor task in Milestones and Gantt charts. Version A — Tag each task with its predecessor ID in the Gantt chart. Change only this condition in B — Upstream delay of two days. Compare what changes and what holds. Document first affected downstream date. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以项目经理的视角评审「里程碑与甘特图」。材料为[范围、资源、承诺日期与已知依赖]。本题要检查前置任务。在甘特图里给每个任务标出依赖的前置编号。先记录原判断，再引入情境“上游延期两天”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。交付可分配的工作表，列出责任、时间和前置条件。重点复核最早受影响的下游日期。解释取舍时考虑这一点——漏标依赖会让并行任务撞车或空等。未实测的部分写成待验证假设。

> Review Milestones and Gantt charts in the role of the project manager using fictional or redacted material. Use [Scope, resources, commitments and dependencies]. Focus on Predecessor task. Tag each task with its predecessor ID in the Gantt chart. Record the initial decision before the change “Upstream delay of two days”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Build a work plan with owners, times and prerequisites. Verify first affected downstream date. Justify your decision in light of this observation — Missing links cause parallel work to collide or stall. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

漏标依赖会让并行任务撞车或空等。
Missing links cause parallel work to collide or stall.

**方法借鉴 · Method transfer**　[R21 协作痕迹 · Collaboration traces](STUDIO-RESEARCH.md#r21)　/　[研究原文 · Source](https://arxiv.org/abs/2610.13529)

补记未上线的交接。发言次数不足以衡量个人贡献。 哪一点也适用于“上游延期两天”的情境？
Include offline handoffs. Message counts cannot measure individual contribution. Which part transfers to the variation “Upstream delay of two days”?


---

<a id="t21-04"></a>

## 21.04　关键路径与依赖排程 · Critical paths and dependency schedules

**[加练 M127　项目先后关系里的关键链条 · Explain schedule slack · Practice](fieldbook/practice-22.md#m127)**

> 把[任务、工期和前置关系]画成网络。算最早最晚起止，延后一个非关键任务，说明什么时候它会改变最终交期。

> Map [durations and dependencies]. Compare early and late times, then delay one noncritical task and identify when completion changes.

[本章目录 · Tasks](#tasks)　/　[原课中文](21.md#zh-21-04) · [Original EN](21.md#en-21-04)　/　[课程对读 · Courses](#courses)

**总浮动时间 · Total float**　在既定计划中不推迟项目完工的可用延迟。 Time an activity may slip without delaying the scheduled finish.

![总浮动时间 · Total float — 在既定计划中不推迟项目完工的可用延迟。 Time an activity may slip without delaying the scheduled finish.](figures/21-04.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 项目管理课表 · Project management calendar](https://ocw.mit.edu/courses/1-040-project-management-spring-2004/pages/calendar/)

课表从确定性排程推进到概率排程，再涉及风险与质量监控。 本题用“总浮动时间”检查剩余浮动天数。
Deterministic and probabilistic scheduling lead into risk and quality monitoring. For this exercise, use Total float to examine remaining float days.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 比较最早和最晚开始日，复核零浮动任务的依赖 | 备用时间被提前用掉 | 剩余浮动天数 |
| Compare early and late starts and verify dependencies on zero-float tasks | Float consumed early | remaining float days |

**初阶 · Beginner**

> 我在做「关键路径与依赖排程」。用一个虚构小例子教我什么是“总浮动时间”。比较最早和最晚开始日，复核零浮动任务的依赖。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Critical paths and dependency schedules. Teach me “Total float” with a small fictional example. Compare early and late starts and verify dependencies on zero-float tasks. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「关键路径与依赖排程」的总浮动时间。A 版先这样做。比较最早和最晚开始日，复核零浮动任务的依赖。B 版只改这个条件——备用时间被提前用掉。把变化与不变量分列。提交剩余浮动天数。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Total float in Critical paths and dependency schedules. Version A — Compare early and late starts and verify dependencies on zero-float tasks. Change only this condition in B — Float consumed early. Compare what changes and what holds. Document remaining float days. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以项目经理的视角评审「关键路径与依赖排程」。材料为[范围、资源、承诺日期与已知依赖]。本题要检查总浮动时间。比较最早和最晚开始日，复核零浮动任务的依赖。先记录原判断，再引入情境“备用时间被提前用掉”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。交付可分配的工作表，列出责任、时间和前置条件。重点复核剩余浮动天数。解释取舍时考虑这一点——没有缓冲的任务如果延迟且不调整计划，就可能推迟交付。未实测的部分写成待验证假设。

> Review Critical paths and dependency schedules in the role of the project manager using fictional or redacted material. Use [Scope, resources, commitments and dependencies]. Focus on Total float. Compare early and late starts and verify dependencies on zero-float tasks. Record the initial decision before the change “Float consumed early”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Build a work plan with owners, times and prerequisites. Verify remaining float days. Justify your decision in light of this observation — A delayed activity with no slack can move delivery unless the plan changes. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

没有缓冲的任务如果延迟且不调整计划，就可能推迟交付。
A delayed activity with no slack can move delivery unless the plan changes.

**方法借鉴 · Method transfer**　[R21 协作痕迹 · Collaboration traces](STUDIO-RESEARCH.md#r21)　/　[研究原文 · Source](https://arxiv.org/abs/2610.13529)

补记未上线的交接。发言次数不足以衡量个人贡献。 哪一点也适用于“备用时间被提前用掉”的情境？
Include offline handoffs. Message counts cannot measure individual contribution. Which part transfers to the variation “Float consumed early”?


---

<a id="t21-05"></a>

## 21.05　人力排班与产能 · Staffing and capacity

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C808　员工工作量与排班公平 · Workload equity](prompts/cases-21.md#c808)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-21.md#c808)

> 依[匿名班次]比较夜班与临时加班负担，列换班方案。
>
> Compare shift burdens and propose swaps from [roster].

[本章目录 · Tasks](#tasks)　/　[原课中文](21.md#zh-21-05) · [Original EN](21.md#en-21-05)　/　[课程对读 · Courses](#courses)

**资源冲突 · Resource conflict**　同一人同一时段被排进两个任务。 One person scheduled for two tasks at the same time.

![资源冲突 · Resource conflict — 同一人同一时段被排进两个任务。 One person scheduled for two tasks at the same time.](figures/21-05.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 项目管理课表 · Project management calendar](https://ocw.mit.edu/courses/1-040-project-management-spring-2004/pages/calendar/)

课表从确定性排程推进到概率排程，再涉及风险与质量监控。 本题用“资源冲突”检查设备预订冲突区间。
Deterministic and probabilistic scheduling lead into risk and quality monitoring. For this exercise, use Resource conflict to examine equipment booking overlap.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用日历视图核对每人每周的工时上限 | 同一设备同时被预订 | 设备预订冲突区间 |
| Check each person’s weekly hours against capacity limits | Double-booked equipment | equipment booking overlap |

**初阶 · Beginner**

> 我在做「人力排班与产能」。用一个虚构小例子教我什么是“资源冲突”。用日历视图核对每人每周的工时上限。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Staffing and capacity. Teach me “Resource conflict” with a small fictional example. Check each person’s weekly hours against capacity limits. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「人力排班与产能」的资源冲突。A 版先这样做。用日历视图核对每人每周的工时上限。B 版只改这个条件——同一设备同时被预订。把变化与不变量分列。提交设备预订冲突区间。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Resource conflict in Staffing and capacity. Version A — Check each person’s weekly hours against capacity limits. Change only this condition in B — Double-booked equipment. Compare what changes and what holds. Document equipment booking overlap. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以项目经理的视角评审「人力排班与产能」。材料为[范围、资源、承诺日期与已知依赖]。本题要检查资源冲突。用日历视图核对每人每周的工时上限。先记录原判断，再引入情境“同一设备同时被预订”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。交付可分配的工作表，列出责任、时间和前置条件。重点复核设备预订冲突区间。解释取舍时考虑这一点——超负荷排班导致质量下降和离职风险。未实测的部分写成待验证假设。

> Review Staffing and capacity in the role of the project manager using fictional or redacted material. Use [Scope, resources, commitments and dependencies]. Focus on Resource conflict. Check each person’s weekly hours against capacity limits. Record the initial decision before the change “Double-booked equipment”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Build a work plan with owners, times and prerequisites. Verify equipment booking overlap. Justify your decision in light of this observation — Overloading people degrades quality and raises turnover risk. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

超负荷排班导致质量下降和离职风险。
Overloading people degrades quality and raises turnover risk.

**方法借鉴 · Method transfer**　[R63 多人日程 · Group scheduling](STUDIO-RESEARCH.md#r63)　/　[研究原文 · Source](https://arxiv.org/abs/2505.01000)

记录没有被展示的候选时间。选中一项不能证明所有人都同意。 哪一点也适用于“同一设备同时被预订”的情境？
Log omitted slots. A selection cannot establish unanimous agreement. Which part transfers to the variation “Double-booked equipment”?


---

<a id="t21-06"></a>

## 21.06　责任分工与协作约定 · Roles and team agreements

**[加练 M036　多团队交接中的责任空窗 · Identify unowned handoff periods · Practice](fieldbook/practice-06.md#m036)**

> 对[交接约定]区分发出、签收、接受责任和正式生效时间。模拟退回或无人签收，标出哪段没有明确负责人。

> Separate dispatch, receipt, acceptance and effective times in [handoff]. Simulate rejection or nonreceipt and mark unowned intervals.

[本章目录 · Tasks](#tasks)　/　[原课中文](21.md#zh-21-06) · [Original EN](21.md#en-21-06)　/　[课程对读 · Courses](#courses)

**RACI矩阵 · RACI matrix**　标明执行、最终负责、征询和知会关系的表。 A map of responsible, accountable, consulted and informed roles.

![RACI矩阵 · RACI matrix — 标明执行、最终负责、征询和知会关系的表。 A map of responsible, accountable, consulted and informed roles.](figures/21-06.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 项目管理课表 · Project management calendar](https://ocw.mit.edu/courses/1-040-project-management-spring-2004/pages/calendar/)

课表从确定性排程推进到概率排程，再涉及风险与质量监控。 本题用“RACI矩阵”检查唯一最终批准人。
Deterministic and probabilistic scheduling lead into risk and quality monitoring. For this exercise, use RACI matrix to examine accountable approver.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 为每个成果明确谁执行、谁最终负责、问谁和通知谁 | 两人都认为对方批准 | 唯一最终批准人 |
| Identify who does the work, owns the outcome, advises and receives updates | Approval ownership unclear | accountable approver |

**初阶 · Beginner**

> 我在做「责任分工与协作约定」。用一个虚构小例子教我什么是“RACI矩阵”。为每个成果明确谁执行、谁最终负责、问谁和通知谁。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Roles and team agreements. Teach me “RACI matrix” with a small fictional example. Identify who does the work, owns the outcome, advises and receives updates. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「责任分工与协作约定」的RACI矩阵。A 版先这样做。为每个成果明确谁执行、谁最终负责、问谁和通知谁。B 版只改这个条件——两人都认为对方批准。把变化与不变量分列。提交唯一最终批准人。缺少材料时写明怎样核实。

> Use [my material and goal] to practise RACI matrix in Roles and team agreements. Version A — Identify who does the work, owns the outcome, advises and receives updates. Change only this condition in B — Approval ownership unclear. Compare what changes and what holds. Document accountable approver. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以项目经理的视角评审「责任分工与协作约定」。材料为[范围、资源、承诺日期与已知依赖]。本题要检查RACI矩阵。为每个成果明确谁执行、谁最终负责、问谁和通知谁。先记录原判断，再引入情境“两人都认为对方批准”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。交付可分配的工作表，列出责任、时间和前置条件。重点复核唯一最终批准人。解释取舍时考虑这一点——把执行和拍板分开，可以减少等待错误审批人的情况。未实测的部分写成待验证假设。

> Review Roles and team agreements in the role of the project manager using fictional or redacted material. Use [Scope, resources, commitments and dependencies]. Focus on RACI matrix. Identify who does the work, owns the outcome, advises and receives updates. Record the initial decision before the change “Approval ownership unclear”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Build a work plan with owners, times and prerequisites. Verify accountable approver. Justify your decision in light of this observation — Separating work from accountability helps route decisions to the right person. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

把执行和拍板分开，可以减少等待错误审批人的情况。
Separating work from accountability helps route decisions to the right person.

**方法借鉴 · Method transfer**　[R63 多人日程 · Group scheduling](STUDIO-RESEARCH.md#r63)　/　[研究原文 · Source](https://arxiv.org/abs/2505.01000)

记录没有被展示的候选时间。选中一项不能证明所有人都同意。 哪一点也适用于“两人都认为对方批准”的情境？
Log omitted slots. A selection cannot establish unanimous agreement. Which part transfers to the variation “Approval ownership unclear”?


---

<a id="t21-07"></a>

## 21.07　敏捷迭代与看板 · Sprints and Kanban

[本章目录 · Tasks](#tasks)　/　[原课中文](21.md#zh-21-07) · [Original EN](21.md#en-21-07)　/　[课程对读 · Courses](#courses)

**燃尽图 · Burndown chart**　按日期记录还剩多少工作的曲线。 A plot of work remaining over time.

![燃尽图 · Burndown chart — 按日期记录还剩多少工作的曲线。 A plot of work remaining over time.](figures/21-07.png)

**课程方法 · Course lens**　[麻省理工斯隆管理学院 · MIT Sloan — 管理沟通作业 · Managerial communication assignments](https://ocw.mit.edu/courses/15-280-communication-for-managers-fall-2016/pages/assignments/)

从论证提纲写到配合演示的书面说明，考虑决策者还要说服哪些人。 本题用“燃尽图”检查新增范围与已完工作量。
An argument outline develops into a written companion to a presentation for decision makers and further audiences. For this exercise, use Burndown chart to examine added scope versus completed work.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 每天用同一口径更新剩余工作量，新增需求单独标注 | 中途增加工作量 | 新增范围与已完工作量 |
| Update remaining work each day on the same basis and flag changes in scope | Scope increases midway | added scope versus completed work |

**初阶 · Beginner**

> 我在做「敏捷迭代与看板」。用一个虚构小例子教我什么是“燃尽图”。每天用同一口径更新剩余工作量，新增需求单独标注。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Sprints and Kanban. Teach me “Burndown chart” with a small fictional example. Update remaining work each day on the same basis and flag changes in scope. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「敏捷迭代与看板」的燃尽图。A 版先这样做。每天用同一口径更新剩余工作量，新增需求单独标注。B 版只改这个条件——中途增加工作量。把变化与不变量分列。提交新增范围与已完工作量。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Burndown chart in Sprints and Kanban. Version A — Update remaining work each day on the same basis and flag changes in scope. Change only this condition in B — Scope increases midway. Compare what changes and what holds. Document added scope versus completed work. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以项目经理的视角评审「敏捷迭代与看板」。材料为[范围、资源、承诺日期与已知依赖]。本题要检查燃尽图。每天用同一口径更新剩余工作量，新增需求单独标注。先记录原判断，再引入情境“中途增加工作量”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。交付可分配的工作表，列出责任、时间和前置条件。重点复核新增范围与已完工作量。解释取舍时考虑这一点——不更新图表就无法及时发现进度偏差。未实测的部分写成待验证假设。

> Review Sprints and Kanban in the role of the project manager using fictional or redacted material. Use [Scope, resources, commitments and dependencies]. Focus on Burndown chart. Update remaining work each day on the same basis and flag changes in scope. Record the initial decision before the change “Scope increases midway”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Build a work plan with owners, times and prerequisites. Verify added scope versus completed work. Justify your decision in light of this observation — Stale charts hide schedule drift until it becomes critical. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

不更新图表就无法及时发现进度偏差。
Stale charts hide schedule drift until it becomes critical.

**方法借鉴 · Method transfer**　[R71 线下协作 · Office contact](STUDIO-RESEARCH.md#r71)　/　[研究原文 · Source](https://www.nber.org/papers/w35331)

将沟通时长与问题解决率并列。接触更多不能单独证明交付更好。 哪一点也适用于“中途增加工作量”的情境？
Pair time spent communicating with resolution. More contact alone cannot establish better delivery. Which part transfers to the variation “Scope increases midway”?


---

<a id="t21-08"></a>

## 21.08　多项目优先级 · Portfolio prioritization

[本章目录 · Tasks](#tasks)　/　[原课中文](21.md#zh-21-08) · [Original EN](21.md#en-21-08)　/　[课程对读 · Courses](#courses)

**优先级排序 · Prioritization**　按价值和紧急度决定先做哪个项目。 Deciding which project comes first by value and urgency.

![优先级排序 · Prioritization — 按价值和紧急度决定先做哪个项目。 Deciding which project comes first by value and urgency.](figures/21-08.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 项目管理课表 · Project management calendar](https://ocw.mit.edu/courses/1-040-project-management-spring-2004/pages/calendar/)

课表从确定性排程推进到概率排程，再涉及风险与质量监控。 本题用“优先级排序”检查预算约束下的新排序。
Deterministic and probabilistic scheduling lead into risk and quality monitoring. For this exercise, use Prioritization to examine ranking under the budget constraint.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用收益成本比给候选项目打分排序 | 第一优先项失去预算 | 预算约束下的新排序 |
| Score candidate projects by benefit-to-cost ratio | Top item loses funding | ranking under the budget constraint |

**初阶 · Beginner**

> 我在做「多项目优先级」。用一个虚构小例子教我什么是“优先级排序”。用收益成本比给候选项目打分排序。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Portfolio prioritization. Teach me “Prioritization” with a small fictional example. Score candidate projects by benefit-to-cost ratio. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「多项目优先级」的优先级排序。A 版先这样做。用收益成本比给候选项目打分排序。B 版只改这个条件——第一优先项失去预算。把变化与不变量分列。提交预算约束下的新排序。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Prioritization in Portfolio prioritization. Version A — Score candidate projects by benefit-to-cost ratio. Change only this condition in B — Top item loses funding. Compare what changes and what holds. Document ranking under the budget constraint. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以项目经理的视角评审「多项目优先级」。材料为[范围、资源、承诺日期与已知依赖]。本题要检查优先级排序。用收益成本比给候选项目打分排序。先记录原判断，再引入情境“第一优先项失去预算”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。交付可分配的工作表，列出责任、时间和前置条件。重点复核预算约束下的新排序。解释取舍时考虑这一点——凭直觉选项目会把资源耗在低价值工作上。未实测的部分写成待验证假设。

> Review Portfolio prioritization in the role of the project manager using fictional or redacted material. Use [Scope, resources, commitments and dependencies]. Focus on Prioritization. Score candidate projects by benefit-to-cost ratio. Record the initial decision before the change “Top item loses funding”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Build a work plan with owners, times and prerequisites. Verify ranking under the budget constraint. Justify your decision in light of this observation — Gut-driven selection wastes budget on low-value work. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

凭直觉选项目会把资源耗在低价值工作上。
Gut-driven selection wastes budget on low-value work.

**方法借鉴 · Method transfer**　[R63 多人日程 · Group scheduling](STUDIO-RESEARCH.md#r63)　/　[研究原文 · Source](https://arxiv.org/abs/2505.01000)

记录没有被展示的候选时间。选中一项不能证明所有人都同意。 哪一点也适用于“第一优先项失去预算”的情境？
Log omitted slots. A selection cannot establish unanimous agreement. Which part transfers to the variation “Top item loses funding”?


---

<a id="t21-09"></a>

## 21.09　工期与预算跟踪 · Schedule and budget tracking

[本章目录 · Tasks](#tasks)　/　[原课中文](21.md#zh-21-09) · [Original EN](21.md#en-21-09)　/　[课程对读 · Courses](#courses)

**挣值分析 · Earned value analysis**　对照计划值、已完工作预算值与实际成本。 Comparing planned value, earned value and actual cost.

![挣值分析 · Earned value analysis — 对照计划值、已完工作预算值与实际成本。 Comparing planned value, earned value and actual cost.](figures/21-09.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 项目管理课表 · Project management calendar](https://ocw.mit.edu/courses/1-040-project-management-spring-2004/pages/calendar/)

课表从确定性排程推进到概率排程，再涉及风险与质量监控。 本题用“挣值分析”检查已通过验收的工作价值。
Deterministic and probabilistic scheduling lead into risk and quality monitoring. For this exercise, use Earned value analysis to examine accepted work value.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用同一截止日分别计算挣值减计划值、挣值减实际成本 | 已付款但未验收 | 已通过验收的工作价值 |
| At one cutoff, subtract planned value and actual cost separately from earned value | Paid before acceptance | accepted work value |

**初阶 · Beginner**

> 我在做「工期与预算跟踪」。用一个虚构小例子教我什么是“挣值分析”。用同一截止日分别计算挣值减计划值、挣值减实际成本。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Schedule and budget tracking. Teach me “Earned value analysis” with a small fictional example. At one cutoff, subtract planned value and actual cost separately from earned value. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「工期与预算跟踪」的挣值分析。A 版先这样做。用同一截止日分别计算挣值减计划值、挣值减实际成本。B 版只改这个条件——已付款但未验收。把变化与不变量分列。提交已通过验收的工作价值。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Earned value analysis in Schedule and budget tracking. Version A — At one cutoff, subtract planned value and actual cost separately from earned value. Change only this condition in B — Paid before acceptance. Compare what changes and what holds. Document accepted work value. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以项目经理的视角评审「工期与预算跟踪」。材料为[范围、资源、承诺日期与已知依赖]。本题要检查挣值分析。用同一截止日分别计算挣值减计划值、挣值减实际成本。先记录原判断，再引入情境“已付款但未验收”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。交付可分配的工作表，列出责任、时间和前置条件。重点复核已通过验收的工作价值。解释取舍时考虑这一点——只看花了多少钱看不出是否真的推进了。未实测的部分写成待验证假设。

> Review Schedule and budget tracking in the role of the project manager using fictional or redacted material. Use [Scope, resources, commitments and dependencies]. Focus on Earned value analysis. At one cutoff, subtract planned value and actual cost separately from earned value. Record the initial decision before the change “Paid before acceptance”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Build a work plan with owners, times and prerequisites. Verify accepted work value. Justify your decision in light of this observation — Spend alone cannot reveal whether real progress was made. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只看花了多少钱看不出是否真的推进了。
Spend alone cannot reveal whether real progress was made.

**方法借鉴 · Method transfer**　[R21 协作痕迹 · Collaboration traces](STUDIO-RESEARCH.md#r21)　/　[研究原文 · Source](https://arxiv.org/abs/2610.13529)

补记未上线的交接。发言次数不足以衡量个人贡献。 哪一点也适用于“已付款但未验收”的情境？
Include offline handoffs. Message counts cannot measure individual contribution. Which part transfers to the variation “Paid before acceptance”?


---

<a id="t21-10"></a>

## 21.10　风险登记与应对预案 · Risk planning

[本章目录 · Tasks](#tasks)　/　[原课中文](21.md#zh-21-10) · [Original EN](21.md#en-21-10)　/　[课程对读 · Courses](#courses)

**风险触发器 · Risk trigger**　表明风险即将发生的可观测信号。 An observable sign that a risk is about to materialize.

![风险触发器 · Risk trigger — 表明风险即将发生的可观测信号。 An observable sign that a risk is about to materialize.](figures/21-10.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 项目管理课表 · Project management calendar](https://ocw.mit.edu/courses/1-040-project-management-spring-2004/pages/calendar/)

课表从确定性排程推进到概率排程，再涉及风险与质量监控。 本题用“风险触发器”检查达到阈值时的判定规则。
Deterministic and probabilistic scheduling lead into risk and quality monitoring. For this exercise, use Risk trigger to examine rule at threshold equality.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 为每条高风险写下具体触发条件和责任人 | 预警阈值恰好达到 | 达到阈值时的判定规则 |
| Write a concrete trigger condition and owner for each top risk | Exactly on trigger | rule at threshold equality |

**初阶 · Beginner**

> 我在做「风险登记与应对预案」。用一个虚构小例子教我什么是“风险触发器”。为每条高风险写下具体触发条件和责任人。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Risk planning. Teach me “Risk trigger” with a small fictional example. Write a concrete trigger condition and owner for each top risk. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「风险登记与应对预案」的风险触发器。A 版先这样做。为每条高风险写下具体触发条件和责任人。B 版只改这个条件——预警阈值恰好达到。把变化与不变量分列。提交达到阈值时的判定规则。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Risk trigger in Risk planning. Version A — Write a concrete trigger condition and owner for each top risk. Change only this condition in B — Exactly on trigger. Compare what changes and what holds. Document rule at threshold equality. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以项目经理的视角评审「风险登记与应对预案」。材料为[范围、资源、承诺日期与已知依赖]。本题要检查风险触发器。为每条高风险写下具体触发条件和责任人。先记录原判断，再引入情境“预警阈值恰好达到”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。交付可分配的工作表，列出责任、时间和前置条件。重点复核达到阈值时的判定规则。解释取舍时考虑这一点——没有触发条件风险只能靠事后补救。未实测的部分写成待验证假设。

> Review Risk planning in the role of the project manager using fictional or redacted material. Use [Scope, resources, commitments and dependencies]. Focus on Risk trigger. Write a concrete trigger condition and owner for each top risk. Record the initial decision before the change “Exactly on trigger”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Build a work plan with owners, times and prerequisites. Verify rule at threshold equality. Justify your decision in light of this observation — Without triggers teams react only after damage occurs. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

没有触发条件风险只能靠事后补救。
Without triggers teams react only after damage occurs.

**方法借鉴 · Method transfer**　[R21 协作痕迹 · Collaboration traces](STUDIO-RESEARCH.md#r21)　/　[研究原文 · Source](https://arxiv.org/abs/2610.13529)

补记未上线的交接。发言次数不足以衡量个人贡献。 哪一点也适用于“预警阈值恰好达到”的情境？
Include offline handoffs. Message counts cannot measure individual contribution. Which part transfers to the variation “Exactly on trigger”?


---

<a id="t21-11"></a>

## 21.11　需求变更评估 · Change impact analysis

[本章目录 · Tasks](#tasks)　/　[原课中文](21.md#zh-21-11) · [Original EN](21.md#en-21-11)　/　[课程对读 · Courses](#courses)

**变更影响分析 · Change impact analysis**　评估新需求对工期成本和质量的连锁效应。 Assessing how a new requirement ripples through schedule cost and quality.

![变更影响分析 · Change impact analysis — 评估新需求对工期成本和质量的连锁效应。 Assessing how a new requirement ripples through schedule cost and quality.](figures/21-11.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 项目管理课表 · Project management calendar](https://ocw.mit.edu/courses/1-040-project-management-spring-2004/pages/calendar/)

课表从确定性排程推进到概率排程，再涉及风险与质量监控。 本题用“变更影响分析”检查依赖此接口的交付项。
Deterministic and probabilistic scheduling lead into risk and quality monitoring. For this exercise, use Change impact analysis to examine deliverables using the interface.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 收到变更请求后先列出受影响的任务再报价 | 变更只影响一个接口 | 依赖此接口的交付项 |
| List affected tasks before quoting a price for any change | One interface affected | deliverables using the interface |

**初阶 · Beginner**

> 我在做「需求变更评估」。用一个虚构小例子教我什么是“变更影响分析”。收到变更请求后先列出受影响的任务再报价。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Change impact analysis. Teach me “Change impact analysis” with a small fictional example. List affected tasks before quoting a price for any change. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「需求变更评估」的变更影响分析。A 版先这样做。收到变更请求后先列出受影响的任务再报价。B 版只改这个条件——变更只影响一个接口。把变化与不变量分列。提交依赖此接口的交付项。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Change impact analysis in Change impact analysis. Version A — List affected tasks before quoting a price for any change. Change only this condition in B — One interface affected. Compare what changes and what holds. Document deliverables using the interface. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以项目经理的视角评审「需求变更评估」。材料为[范围、资源、承诺日期与已知依赖]。本题要检查变更影响分析。收到变更请求后先列出受影响的任务再报价。先记录原判断，再引入情境“变更只影响一个接口”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。交付可分配的工作表，列出责任、时间和前置条件。重点复核依赖此接口的交付项。解释取舍时考虑这一点——跳过影响分析会低估返工量导致亏损。未实测的部分写成待验证假设。

> Review Change impact analysis in the role of the project manager using fictional or redacted material. Use [Scope, resources, commitments and dependencies]. Focus on Change impact analysis. List affected tasks before quoting a price for any change. Record the initial decision before the change “One interface affected”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Build a work plan with owners, times and prerequisites. Verify deliverables using the interface. Justify your decision in light of this observation — Skipping impact analysis underestimates rework and erodes margin. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

跳过影响分析会低估返工量导致亏损。
Skipping impact analysis underestimates rework and erodes margin.

**方法借鉴 · Method transfer**　[R21 协作痕迹 · Collaboration traces](STUDIO-RESEARCH.md#r21)　/　[研究原文 · Source](https://arxiv.org/abs/2610.13529)

补记未上线的交接。发言次数不足以衡量个人贡献。 哪一点也适用于“变更只影响一个接口”的情境？
Include offline handoffs. Message counts cannot measure individual contribution. Which part transfers to the variation “One interface affected”?


---

<a id="t21-12"></a>

## 21.12　供应商交付与验收 · Vendor deliverables

[本章目录 · Tasks](#tasks)　/　[原课中文](21.md#zh-21-12) · [Original EN](21.md#en-21-12)　/　[课程对读 · Courses](#courses)

**验收标准 · Acceptance criteria**　交付物必须满足的可验证条件清单。 Verifiable conditions a deliverable must meet.

![验收标准 · Acceptance criteria — 交付物必须满足的可验证条件清单。 Verifiable conditions a deliverable must meet.](figures/21-12.png)

**课程方法 · Course lens**　[麻省理工斯隆管理学院 · MIT Sloan — 管理沟通作业 · Managerial communication assignments](https://ocw.mit.edu/courses/15-280-communication-for-managers-fall-2016/pages/assignments/)

从论证提纲写到配合演示的书面说明，考虑决策者还要说服哪些人。 本题用“验收标准”检查未通过的文档验收项。
An argument outline develops into a written companion to a presentation for decision makers and further audiences. For this exercise, use Acceptance criteria to examine open documentation criterion.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在合同附件里逐条写明可测试的指标 | 测试通过但文档缺失 | 未通过的文档验收项 |
| Write testable metrics as contract annex items | Tests pass, docs missing | open documentation criterion |

**初阶 · Beginner**

> 我在做「供应商交付与验收」。用一个虚构小例子教我什么是“验收标准”。在合同附件里逐条写明可测试的指标。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Vendor deliverables. Teach me “Acceptance criteria” with a small fictional example. Write testable metrics as contract annex items. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「供应商交付与验收」的验收标准。A 版先这样做。在合同附件里逐条写明可测试的指标。B 版只改这个条件——测试通过但文档缺失。把变化与不变量分列。提交未通过的文档验收项。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Acceptance criteria in Vendor deliverables. Version A — Write testable metrics as contract annex items. Change only this condition in B — Tests pass, docs missing. Compare what changes and what holds. Document open documentation criterion. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以项目经理的视角评审「供应商交付与验收」。材料为[范围、资源、承诺日期与已知依赖]。本题要检查验收标准。在合同附件里逐条写明可测试的指标。先记录原判断，再引入情境“测试通过但文档缺失”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。交付可分配的工作表，列出责任、时间和前置条件。重点复核未通过的文档验收项。解释取舍时考虑这一点——模糊的验收描述会在付款时引发争议。未实测的部分写成待验证假设。

> Review Vendor deliverables in the role of the project manager using fictional or redacted material. Use [Scope, resources, commitments and dependencies]. Focus on Acceptance criteria. Write testable metrics as contract annex items. Record the initial decision before the change “Tests pass, docs missing”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Build a work plan with owners, times and prerequisites. Verify open documentation criterion. Justify your decision in light of this observation — Vague acceptance language invites payment disputes later. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

模糊的验收描述会在付款时引发争议。
Vague acceptance language invites payment disputes later.

**方法借鉴 · Method transfer**　[R71 线下协作 · Office contact](STUDIO-RESEARCH.md#r71)　/　[研究原文 · Source](https://www.nber.org/papers/w35331)

将沟通时长与问题解决率并列。接触更多不能单独证明交付更好。 哪一点也适用于“测试通过但文档缺失”的情境？
Pair time spent communicating with resolution. More contact alone cannot establish better delivery. Which part transfers to the variation “Tests pass, docs missing”?


---

<a id="t21-13"></a>

## 21.13　项目结项与复盘 · Closeout and retrospectives

[本章目录 · Tasks](#tasks)　/　[原课中文](21.md#zh-21-13) · [Original EN](21.md#en-21-13)　/　[课程对读 · Courses](#courses)

**经验教训库 · Lessons learned repository**　记录项目成败原因供后续复用的文档集。 A document set capturing why things worked or failed.

![经验教训库 · Lessons learned repository — 记录项目成败原因供后续复用的文档集。 A document set capturing why things worked or failed.](figures/21-13.png)

**课程方法 · Course lens**　[麻省理工斯隆管理学院 · MIT Sloan — 管理沟通作业 · Managerial communication assignments](https://ocw.mit.edu/courses/15-280-communication-for-managers-fall-2016/pages/assignments/)

从论证提纲写到配合演示的书面说明，考虑决策者还要说服哪些人。 本题用“经验教训库”检查旧条目与新名称的共因。
An argument outline develops into a written companion to a presentation for decision makers and further audiences. For this exercise, use Lessons learned repository to examine common cause across aliases.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 结项会上让每位成员写一条改进建议 | 同一问题换了名称 | 旧条目与新名称的共因 |
| Ask every member to write one improvement note at closure | Recurring issue renamed | common cause across aliases |

**初阶 · Beginner**

> 我在做「项目结项与复盘」。用一个虚构小例子教我什么是“经验教训库”。结项会上让每位成员写一条改进建议。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Closeout and retrospectives. Teach me “Lessons learned repository” with a small fictional example. Ask every member to write one improvement note at closure. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「项目结项与复盘」的经验教训库。A 版先这样做。结项会上让每位成员写一条改进建议。B 版只改这个条件——同一问题换了名称。把变化与不变量分列。提交旧条目与新名称的共因。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Lessons learned repository in Closeout and retrospectives. Version A — Ask every member to write one improvement note at closure. Change only this condition in B — Recurring issue renamed. Compare what changes and what holds. Document common cause across aliases. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以项目经理的视角评审「项目结项与复盘」。材料为[范围、资源、承诺日期与已知依赖]。本题要检查经验教训库。结项会上让每位成员写一条改进建议。先记录原判断，再引入情境“同一问题换了名称”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。交付可分配的工作表，列出责任、时间和前置条件。重点复核旧条目与新名称的共因。解释取舍时考虑这一点——不复盘同类错误会在下一个项目重演。未实测的部分写成待验证假设。

> Review Closeout and retrospectives in the role of the project manager using fictional or redacted material. Use [Scope, resources, commitments and dependencies]. Focus on Lessons learned repository. Ask every member to write one improvement note at closure. Record the initial decision before the change “Recurring issue renamed”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Build a work plan with owners, times and prerequisites. Verify common cause across aliases. Justify your decision in light of this observation — Without retrospectives the same mistakes repeat next cycle. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

不复盘同类错误会在下一个项目重演。
Without retrospectives the same mistakes repeat next cycle.

**方法借鉴 · Method transfer**　[R71 线下协作 · Office contact](STUDIO-RESEARCH.md#r71)　/　[研究原文 · Source](https://www.nber.org/papers/w35331)

将沟通时长与问题解决率并列。接触更多不能单独证明交付更好。 哪一点也适用于“同一问题换了名称”的情境？
Pair time spent communicating with resolution. More contact alone cannot establish better delivery. Which part transfers to the variation “Recurring issue renamed”?

[回到本章 · Top](#start)　/　[全部工作室 · All studios](STUDIOS.md)　/　[**22　招聘、人事与组织管理 · Hiring, HR & management**](studio-22.md)
