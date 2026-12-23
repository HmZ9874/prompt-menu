# 87　自动化办公系统 · Office automation　·　1/2

[87　自动化办公系统 · Office automation](project-87.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p87)

**图解分册 · Illustrated volumes**　[87.01–87.13](cards-87-1.md) · [87.14–87.19](cards-87-2.md)

自动汇总部门月报并生成待审邮件 · Consolidate reports into draft email

原有图例保留原练习场景。先看图理解原理，再把自己的材料带入分级提示词。每张卡可独立练习。<br>
Earlier illustrations retain their own cases. Use them to read the principle, then bring your project to the prompts. Each card can be studied separately.

[87.01 流程盘点与分工 · Workflow inventory](#87-01) · [87.02 定时与事件触发 · Triggers](#87-02) · [87.03 文件与附件 · Input files](#87-03) · [87.04 文档提取 · Document intake](#87-04) · [87.05 字段字典 · Field dictionary](#87-05) · [87.06 清洗与规范化 · Text cleanup](#87-06) · [87.07 月份和工作日 · Dates and working days](#87-07) · [87.08 查找、比对和合并 · Lookups and joins](#87-08) · [87.09 筛选、去重与排序 · Filtering and sorting](#87-09) · [87.10 汇总与条件统计 · Aggregation](#87-10) · [87.11 格式、公式和引用 · Formula design](#87-11) · [87.12 自动执行 · Execution](#87-12) · [87.13 模板与批量生成 · Template merge](#87-13)

<a id="87-01"></a>

## 87.01　流程盘点与分工 · Workflow inventory

**本节交付 · Deliverable**　责任人泳道图 · workflow lanes

[工作规程 · Work procedure](#23-12) · [RACI矩阵 · RACI matrix](#21-06) · [业务流程模型与标记法 · BPMN](#t70-02)

<a id="23-12"></a>

### 工作规程 · Work procedure

[87.01　流程盘点与分工 · Workflow inventory](project-87.md#s01)　·　`23.12`

把反复做的事情记录成可重复的步骤。<br>
A repeatable sequence for a recurring activity.

![工作规程 · Work procedure](figures/23-12.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“流程盘点与分工”这一步，用一个小例子说明工作规程。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show work procedure in a small example for workflow inventory. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出责任人泳道图，标出工作规程的依据。原练习是“从一次真实工作中提取输入、顺序、完成标准和例外”。写出迁移到流程盘点与分工时必须改动的一个假设。

Use [my inputs] to produce this evidence — workflow lanes. Mark an example of work procedure. Compare with the reference exercise “Document inputs, steps, completion criteria and exceptions from a real run”. Which assumption changes for workflow inventory?

**高阶 · Advanced**　请以流程负责人的视角审查[我的责任人泳道图]。按“把反复做的事情记录成可重复的步骤”判断工作规程是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my workflow lanes] for work procedure. Apply this definition — A repeatable sequence for a recurring activity. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　保留例外能避免下一次遇到特殊情况仍机械照搬。

Explicit exceptions help prevent blind reuse.

[↑ 87.01](#87-01) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="21-06"></a>

### RACI矩阵 · RACI matrix

[87.01　流程盘点与分工 · Workflow inventory](project-87.md#s01)　·　`21.06`

标明执行、最终负责、征询和知会关系的表。<br>
A map of responsible, accountable, consulted and informed roles.

![RACI矩阵 · RACI matrix](figures/21-06.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“流程盘点与分工”这一步，用一个小例子说明RACI矩阵。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show RACI matrix in a small example for workflow inventory. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出责任人泳道图，标出RACI矩阵的依据。原练习是“为每个成果明确谁执行、谁最终负责、问谁和通知谁”。写出迁移到流程盘点与分工时必须改动的一个假设。

Use [my inputs] to produce this evidence — workflow lanes. Mark an example of RACI matrix. Compare with the reference exercise “Identify who does the work, owns the outcome, advises and receives updates”. Which assumption changes for workflow inventory?

**高阶 · Advanced**　请以流程负责人的视角审查[我的责任人泳道图]。按“标明执行、最终负责、征询和知会关系的表”判断RACI矩阵是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my workflow lanes] for RACI matrix. Apply this definition — A map of responsible, accountable, consulted and informed roles. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　把执行和拍板分开，可以减少等待错误审批人的情况。

Separating work from accountability helps route decisions to the right person.

[↑ 87.01](#87-01) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="t70-02"></a>

### 业务流程模型与标记法 · BPMN

[87.01　流程盘点与分工 · Workflow inventory](project-87.md#s01)　·　`T70.02`

用约定图形表示事件、活动和分支。<br>
Represent process events, tasks and gateways.

![业务流程模型与标记法 · BPMN](figures/px-70-02.png)

申请 → 已批准 → 采购 · Request → Approved? → Buy

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。用“申请 → 已批准 → 采购”演示业务流程模型与标记法，让我指出在哪一步可以看出效果。

Consolidate reports into draft email. Show BPMN with “Request → Approved? → Buy”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对流程盘点与分工，把“申请 → 已批准 → 采购”换成[我的材料]里的例子。保留业务流程模型与标记法的关键关系，做出责任人泳道图并标一处可能失败的地方。

For workflow inventory, adapt “Request → Approved? → Buy” to [my material]. Show how BPMN works in the new case. Produce this evidence — workflow lanes. Mark one possible failure.

**高阶 · Advanced**　作为流程负责人，审查[我的责任人泳道图]中的业务流程模型与标记法。已知“明确分支后才能追踪异常由谁处理”。标出驳回、补件与通过三个出口和责任岗位。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a workflow lead, review BPMN in [my workflow lanes]. Use this criterion — Explicit paths assign exception ownership. Map rejection, resubmission and approval to responsible roles. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　明确分支后才能追踪异常由谁处理。

Explicit paths assign exception ownership.

[↑ 87.01](#87-01) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="87-02"></a>

## 87.02　定时与事件触发 · Triggers

**本节交付 · Deliverable**　触发规则表 · trigger list

[触发条件 · Trigger condition](#03-09) · [连接器 · Connector](#11-01) · [触发器 · Trigger](#11-02) · [定时触发 · Scheduled trigger](#x11-2a) · [事件触发 · Event trigger](#x11-2b)

<a id="03-09"></a>

### 触发条件 · Trigger condition

[87.02　定时与事件触发 · Triggers](project-87.md#s02)　·　`03.09`

启动某步骤的前置判断标准。<br>
The precondition that starts a step.

![触发条件 · Trigger condition](figures/03-09.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“定时与事件触发”这一步，用一个小例子说明触发条件。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show trigger condition in a small example for triggers. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出触发规则表，标出触发条件的依据。原练习是“用现有规则说明哪种投诉应转交哪位负责人，缺少阈值就标为待定”。写出迁移到定时与事件触发时必须改动的一个假设。

Use [my inputs] to produce this evidence — trigger list. Mark an example of trigger condition. Compare with the reference exercise “Use the supplied rules to route complaints and flag any missing threshold”. Which assumption changes for triggers?

**高阶 · Advanced**　请以流程负责人的视角审查[我的触发规则表]。按“启动某步骤的前置判断标准”判断触发条件是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my trigger list] for trigger condition. Apply this definition — The precondition that starts a step. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有触发条件的流程靠个人判断执行。

Without triggers the process depends on personal judgment.

[↑ 87.02](#87-02) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-01"></a>

### 连接器 · Connector

[87.02　定时与事件触发 · Triggers](project-87.md#s02)　·　`11.01`

把两个软件接口对接起来的中间件。<br>
The middleware that links two software APIs.

![连接器 · Connector](figures/11-01.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“定时与事件触发”这一步，用一个小例子说明连接器。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show connector in a small example for triggers. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出触发规则表，标出连接器的依据。原练习是“在流程平台里添加 CRM 与邮件的连接器”。写出迁移到定时与事件触发时必须改动的一个假设。

Use [my inputs] to produce this evidence — trigger list. Mark an example of connector. Compare with the reference exercise “Add a connector between the CRM and email in the workflow platform”. Which assumption changes for triggers?

**高阶 · Advanced**　请以流程负责人的视角审查[我的触发规则表]。按“把两个软件接口对接起来的中间件”判断连接器是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my trigger list] for connector. Apply this definition — The middleware that links two software APIs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　预先核对对接字段和授权范围，可以减少录入错误与多余访问。明确唯一标识、重试和人工复核条件。重复运行不能产生重复记录。

Checking field mappings and permissions reduces entry errors and unnecessary access. Define a unique key, retry behavior and review conditions to prevent duplicate rows.

[↑ 87.02](#87-02) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-02"></a>

### 触发器 · Trigger

[87.02　定时与事件触发 · Triggers](project-87.md#s02)　·　`11.02`

让流程在指定条件满足时自动启动的规则。<br>
A rule that starts a process when its condition is met.

![触发器 · Trigger](figures/11-02.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“定时与事件触发”这一步，用一个小例子说明触发器。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show trigger in a small example for triggers. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出触发规则表，标出触发器的依据。原练习是“给新工单创建事件挂上自动分派触发器”。写出迁移到定时与事件触发时必须改动的一个假设。

Use [my inputs] to produce this evidence — trigger list. Mark an example of trigger. Compare with the reference exercise “Attach an auto-assignment trigger to new ticket creation events”. Which assumption changes for triggers?

**高阶 · Advanced**　请以流程负责人的视角审查[我的触发规则表]。按“让流程在指定条件满足时自动启动的规则”判断触发器是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my trigger list] for trigger. Apply this definition — A rule that starts a process when its condition is met. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　漏配触发器会让本该自动流转的任务停在收件箱。

Missing triggers leave tasks that should flow automatically sitting in inboxes.

[↑ 87.02](#87-02) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-2a"></a>

### 定时触发 · Scheduled trigger

[87.02　定时与事件触发 · Triggers](project-87.md#s02)　·　`x11-2a`

到点自动启动流程。<br>
Starts the process at a set time.

![定时触发 · Scheduled trigger](figures/x11-2a.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。以定时与事件触发为例，用两句话对比“定时触发 / 事件触发”。哪一处体现定时触发？

Consolidate reports into draft email. Contrast “Scheduled trigger / Event trigger” in triggers in two sentences. Point to scheduled trigger.

**中阶 · Intermediate**　为定时与事件触发做一份触发规则表。把[我的材料]按“定时触发 / 事件触发”分列，标出需要同时考虑两者的地方。

Produce this evidence for triggers — trigger list. Sort [my material] under “Scheduled trigger / Event trigger”. Flag a decision that needs both.

**高阶 · Advanced**　作为流程负责人复核[我的触发规则表]。如果把“定时触发 / 事件触发”混用，哪项判断会变？用一个边界例、一项可观察证据解释定时触发的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my trigger list]. Which decision changes if “Scheduled trigger / Event trigger” are confused? Give a borderline case, an observable test for scheduled trigger and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　定时触发 / 事件触发。触发条件决定空跑、积压和重复执行的可能性。

Scheduled trigger / Event trigger. The trigger affects idle runs, backlogs and duplicate work.

[↑ 87.02](#87-02) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-2b"></a>

### 事件触发 · Event trigger

[87.02　定时与事件触发 · Triggers](project-87.md#s02)　·　`x11-2b`

外部事件发生时才启动。<br>
Starts only when an external event occurs.

![事件触发 · Event trigger](figures/x11-2b.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。以定时与事件触发为例，用两句话对比“事件触发 / 定时触发”。哪一处体现事件触发？

Consolidate reports into draft email. Contrast “Event trigger / Scheduled trigger” in triggers in two sentences. Point to event trigger.

**中阶 · Intermediate**　为定时与事件触发做一份触发规则表。把[我的材料]按“事件触发 / 定时触发”分列，标出需要同时考虑两者的地方。

Produce this evidence for triggers — trigger list. Sort [my material] under “Event trigger / Scheduled trigger”. Flag a decision that needs both.

**高阶 · Advanced**　作为流程负责人复核[我的触发规则表]。如果把“事件触发 / 定时触发”混用，哪项判断会变？用一个边界例、一项可观察证据解释事件触发的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my trigger list]. Which decision changes if “Event trigger / Scheduled trigger” are confused? Give a borderline case, an observable test for event trigger and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　事件触发 / 定时触发。触发条件决定空跑、积压和重复执行的可能性。

Event trigger / Scheduled trigger. The trigger affects idle runs, backlogs and duplicate work.

[↑ 87.02](#87-02) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="87-03"></a>

## 87.03　文件与附件 · Input files

**本节交付 · Deliverable**　缺附件消息 · missing file notice

[文件选择器 · File picker](#t64-01) · [文件名冲突 · Name collision](#t64-02) · [路径解析 · Path resolution](#o17-13) · [文件扩展名 · File extension](#o17-14) · [文件编码 · File encoding](#o17-30) · [文件未找到 · FileNotFoundError](#o17-44) · [权限错误 · PermissionError](#o17-47)

<a id="t64-01"></a>

### 文件选择器 · File picker

[87.03　文件与附件 · Input files](project-87.md#s03)　·　`T64.01`

让用户选择本次允许处理的文件。<br>
Choose which files the operation may use.

![文件选择器 · File picker](figures/px-64-01.png)

选择 → 预览 → 确认 · Pick → Review → Confirm

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。用“选择 → 预览 → 确认”演示文件选择器，让我指出在哪一步可以看出效果。

Consolidate reports into draft email. Show file picker with “Pick → Review → Confirm”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对文件与附件，把“选择 → 预览 → 确认”换成[我的材料]里的例子。保留文件选择器的关键关系，做出缺附件消息并标一处可能失败的地方。

For input files, adapt “Pick → Review → Confirm” to [my material]. Show how file picker works in the new case. Produce this evidence — missing file notice. Mark one possible failure.

**高阶 · Advanced**　作为流程负责人，审查[我的缺附件消息]中的文件选择器。已知“取消时应保持原列表不动”。取消第二次选择，检查首次预览有无被清空。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a workflow lead, review file picker in [my missing file notice]. Use this criterion — Cancel should retain the original list. Cancel a second selection and inspect the original preview. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　取消时应保持原列表不动。

Cancel should retain the original list.

[↑ 87.03](#87-03) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="t64-02"></a>

### 文件名冲突 · Name collision

[87.03　文件与附件 · Input files](project-87.md#s03)　·　`T64.02`

多个输入指向同一输出名称。<br>
Two inputs resolve to one target name.

![文件名冲突 · Name collision](figures/px-64-02.png)

两项 → 同名 → 暂停 · A+B → X → Stop

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。用“两项 → 同名 → 暂停”演示文件名冲突，让我指出在哪一步可以看出效果。

Consolidate reports into draft email. Show name collision with “A+B → X → Stop”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对文件与附件，把“两项 → 同名 → 暂停”换成[我的材料]里的例子。保留文件名冲突的关键关系，做出缺附件消息并标一处可能失败的地方。

For input files, adapt “A+B → X → Stop” to [my material]. Show how name collision works in the new case. Produce this evidence — missing file notice. Mark one possible failure.

**高阶 · Advanced**　作为流程负责人，审查[我的缺附件消息]中的文件名冲突。已知“静默覆盖会损失原有内容”。让大小写不同的两个目标名分别在两种文件系统规则下试算。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a workflow lead, review name collision in [my missing file notice]. Use this criterion — Silent replacement can lose content. Test case-only name differences under both case policies. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　静默覆盖会损失原有内容。

Silent replacement can lose content.

[↑ 87.03](#87-03) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-13"></a>

### 路径解析 · Path resolution

[87.03　文件与附件 · Input files](project-87.md#s03)　·　`o17.13`

按基准目录等规则确定实际目标。<br>
Determine the actual target from a path and its base.

![路径解析 · Path resolution](../06-编程与数据/17-报错排查/figures/17-13.png)

图例练习 · Illustration exercise<br>
原任务 Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。 从脚本目录启动能运行， 从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。 参考片段 在 demo 目录运行 python3 run.py， 再回上层运行 python3 demo/run.py。 按以下新条件处理 如果上级目录也有同名文件，成功运行能证明读对了吗？ 在两个临时目录中使用不同虚构标记，列出预期来源。<br>
Original task — In Python, run.py uses open("data.csv") for a file beside the script. It works from the script folder but running python3 demo/run.py from its parent raises FileNotFoundError. Reference — Run python3 run.py in demo, then python3 demo/run.py from its parent. Apply this change — What if both directories contain a data.csv? Use distinct dummy markers in temporary folders and predict the source.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“文件与附件”这一步，用一个小例子说明路径解析。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show path resolution in a small example for input files. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按基准目录等规则确定实际目标”用在[我的缺附件消息]里。给出运用路径解析之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my missing file notice] — Determine the actual target from a path and its base. Show before and after versions for path resolution. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的缺附件消息]。按“按基准目录等规则确定实际目标”判断路径解析是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my missing file notice] for path resolution. Apply this definition — Determine the actual target from a path and its base. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 同名文件会让读错数据的程序也正常退出。不同的样本标记能证明本次真正使用了哪一份。

In the illustrated case — Identically named files can hide a wrong read behind a successful exit. Distinct markers identify the actual source.

[↑ 87.03](#87-03) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-14"></a>

### 文件扩展名 · File extension

[87.03　文件与附件 · Input files](project-87.md#s03)　·　`o17.14`

文件名末尾常用于标识格式的部分。<br>
A filename suffix often indicating format.

![文件扩展名 · File extension](../06-编程与数据/17-报错排查/figures/17-14.png)

图例练习 · Illustration exercise<br>
原任务 Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。 从脚本目录启动能运行， 从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。 参考片段 当前目录为项目根时，相对路径指向根目录的 data.csv， 脚本旁则在 demo 内。 按以下新条件处理 若两个候选位置完全相同，接下来检查文件名的哪处差异？ 核对大小写、完整扩展名和文件类型，不读取真实内容。<br>
Original task — In Python, run.py uses open("data.csv") for a file beside the script. It works from the script folder but running python3 demo/run.py from its parent raises FileNotFoundError. Reference — From the project root, the relative path points to its data.csv. The script's neighbor is inside demo. Apply this change — What if both paths coincide? Check case, full extension and file type without reading actual contents.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“文件与附件”这一步，用一个小例子说明文件扩展名。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show file extension in a small example for input files. Name a clue I can find in the result.

**中阶 · Intermediate**　把“文件名末尾常用于标识格式的部分”用在[我的缺附件消息]里。给出运用文件扩展名之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my missing file notice] — A filename suffix often indicating format. Show before and after versions for file extension. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的缺附件消息]。按“文件名末尾常用于标识格式的部分”判断文件扩展名是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my missing file notice] for file extension. Apply this definition — A filename suffix often indicating format. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 两个路径解析到同一点，就无法用启动目录解释差异。完整名称与对象类型比界面显示名更有用。

In the illustrated case — If both paths resolve to one target, the working directory cannot explain the difference. Inspect the full name and object type.

[↑ 87.03](#87-03) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-30"></a>

### 文件编码 · File encoding

[87.03　文件与附件 · Input files](project-87.md#s03)　·　`o17.30`

文本字符与存储字节之间的对应规则。<br>
A mapping between text and bytes.

![文件编码 · File encoding](../06-编程与数据/17-报错排查/figures/17-30.png)

图例练习 · Illustration exercise<br>
本地Python练习。项目里有data/list.txt， 脚本放在项目根目录， 换目录运行时读取相对路径报FileNotFoundError。 指定示例文本编码。读写样例统一用UTF-8，区分解码错与路径错。<br>
Local Python exercise. The project contains data/list.txt and a root-level script. Reading the relative path from another directory raises FileNotFoundError. Set the fixture encoding. Use UTF-8 for fixture I/O and separate decoding errors from lookup failures.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“文件与附件”这一步，用一个小例子说明文件编码。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show file encoding in a small example for input files. Name a clue I can find in the result.

**中阶 · Intermediate**　把“文本字符与存储字节之间的对应规则”用在[我的缺附件消息]里。给出运用文件编码之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my missing file notice] — A mapping between text and bytes. Show before and after versions for file encoding. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的缺附件消息]。按“文本字符与存储字节之间的对应规则”判断文件编码是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my missing file notice] for file encoding. Apply this definition — A mapping between text and bytes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 文件找到后才会暴露内容解码问题。

In the illustrated case — Decoding can fail after lookup succeeds.

[↑ 87.03](#87-03) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-44"></a>

### 文件未找到 · FileNotFoundError

[87.03　文件与附件 · Input files](project-87.md#s03)　·　`o17.44`

请求的文件或目录不存在。<br>
Path component cannot be found.

![文件未找到 · FileNotFoundError](../06-编程与数据/17-报错排查/figures/17-44.png)

图例练习 · Illustration exercise<br>
在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。演示 FileNotFoundError（文件未找到）。 查名单路径，标出触发位置和当时的状态。<br>
Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Illustrate FileNotFoundError. Check roster path. Point out the line that triggers it.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“文件与附件”这一步，用一个小例子说明文件未找到。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show fileNotFoundError in a small example for input files. Name a clue I can find in the result.

**中阶 · Intermediate**　把“请求的文件或目录不存在”用在[我的缺附件消息]里。给出运用文件未找到之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my missing file notice] — Path component cannot be found. Show before and after versions for fileNotFoundError. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的缺附件消息]。按“请求的文件或目录不存在”判断文件未找到是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my missing file notice] for fileNotFoundError. Apply this definition — Path component cannot be found. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 起点会改变查找。

In the illustrated case — Base path matters.

[↑ 87.03](#87-03) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-47"></a>

### 权限错误 · PermissionError

[87.03　文件与附件 · Input files](project-87.md#s03)　·　`o17.47`

系统拒绝操作。<br>
Operation denied.

![权限错误 · PermissionError](../06-编程与数据/17-报错排查/figures/17-47.png)

图例练习 · Illustration exercise<br>
在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。演示 PermissionError（权限错误）。 用模拟异常测试提示是否易懂，标出触发位置和当时的状态。<br>
Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Illustrate PermissionError. Simulate denial for error copy. Point out the line that triggers it.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“文件与附件”这一步，用一个小例子说明权限错误。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show permissionError in a small example for input files. Name a clue I can find in the result.

**中阶 · Intermediate**　把“系统拒绝操作”用在[我的缺附件消息]里。给出运用权限错误之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my missing file notice] — Operation denied. Show before and after versions for permissionError. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的缺附件消息]。按“系统拒绝操作”判断权限错误是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my missing file notice] for permissionError. Apply this definition — Operation denied. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 无需更改系统权限。

In the illustrated case — No permission change is necessary.

[↑ 87.03](#87-03) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="87-04"></a>

## 87.04　文档提取 · Document intake

**本节交付 · Deliverable**　原文定位样本 · source sample

[版面分析 · Layout analysis](#10-01) · [文本锚点 · Text anchor](#10-02) · [差异清单 · Delta list](#10-03) · [字段映射 · Field mapping](#10-04) · [图注核对 · Caption check](#10-05) · [样式保留 · Style preservation](#10-07) · [敏感字段遮蔽 · Sensitive field masking](#10-08)

<a id="10-01"></a>

### 版面分析 · Layout analysis

[87.04　文档提取 · Document intake](project-87.md#s04)　·　`10.01`

识别文字块、表格线和阅读顺序。<br>
Detecting text blocks, table lines and reading order.

![版面分析 · Layout analysis](figures/10-01.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“文档提取”这一步，用一个小例子说明版面分析。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show layout analysis in a small example for document intake. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出原文定位样本，标出版面分析的依据。原练习是“先框出表格区域再逐格录入数字”。写出迁移到文档提取时必须改动的一个假设。

Use [my inputs] to produce this evidence — source sample. Mark an example of layout analysis. Compare with the reference exercise “Isolate the table region before transcribing each cell”. Which assumption changes for document intake?

**高阶 · Advanced**　请以流程负责人的视角审查[我的原文定位样本]。按“识别文字块、表格线和阅读顺序”判断版面分析是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my source sample] for layout analysis. Apply this definition — Detecting text blocks, table lines and reading order. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直接线性读取会把行列数字错位。保留页码、列标题和原始单位。错列会让正确的数字也失去意义。

Linear reading misaligns row and column values. Keep page numbers, headers and units. A correct number in the wrong column is still misleading.

[↑ 87.04](#87-04) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="10-02"></a>

### 文本锚点 · Text anchor

[87.04　文档提取 · Document intake](project-87.md#s04)　·　`10.02`

能唯一指向某段内容的特征句。<br>
A distinctive phrase that pinpoints a passage.

![文本锚点 · Text anchor](figures/10-02.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“文档提取”这一步，用一个小例子说明文本锚点。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show text anchor in a small example for document intake. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出原文定位样本，标出文本锚点的依据。原练习是“用原文关键短语做书签定位段落”。写出迁移到文档提取时必须改动的一个假设。

Use [my inputs] to produce this evidence — source sample. Mark an example of text anchor. Compare with the reference exercise “Bookmark the paragraph with its exact key phrase”. Which assumption changes for document intake?

**高阶 · Advanced**　请以流程负责人的视角审查[我的原文定位样本]。按“能唯一指向某段内容的特征句”判断文本锚点是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my source sample] for text anchor. Apply this definition — A distinctive phrase that pinpoints a passage. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　靠页码定位在重排后会失效。

Page numbers break after reflow or repagination.

[↑ 87.04](#87-04) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="10-03"></a>

### 差异清单 · Delta list

[87.04　文档提取 · Document intake](project-87.md#s04)　·　`10.03`

逐条列出两份文件的增删改。<br>
Itemized additions, deletions and changes between files.

![差异清单 · Delta list](figures/10-03.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“文档提取”这一步，用一个小例子说明差异清单。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show delta list in a small example for document intake. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出原文定位样本，标出差异清单的依据。原练习是“按条款编号并列两版并标出改动”。写出迁移到文档提取时必须改动的一个假设。

Use [my inputs] to produce this evidence — source sample. Mark an example of delta list. Compare with the reference exercise “Align clauses by number and mark every change”. Which assumption changes for document intake?

**高阶 · Advanced**　请以流程负责人的视角审查[我的原文定位样本]。按“逐条列出两份文件的增删改”判断差异清单是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my source sample] for delta list. Apply this definition — Itemized additions, deletions and changes between files. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　漏掉被移动而非删除的条款会误判。

Moved clauses can be mistaken for deletions.

[↑ 87.04](#87-04) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="10-04"></a>

### 字段映射 · Field mapping

[87.04　文档提取 · Document intake](project-87.md#s04)　·　`10.04`

把文档内容对应到固定数据项。<br>
Matching document content to fixed data fields.

![字段映射 · Field mapping](figures/10-04.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“文档提取”这一步，用一个小例子说明字段映射。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show field mapping in a small example for document intake. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出原文定位样本，标出字段映射的依据。原练习是“把发票上的金额填入指定金额栏”。写出迁移到文档提取时必须改动的一个假设。

Use [my inputs] to produce this evidence — source sample. Mark an example of field mapping. Compare with the reference exercise “Place the invoice amount into the designated field”. Which assumption changes for document intake?

**高阶 · Advanced**　请以流程负责人的视角审查[我的原文定位样本]。按“把文档内容对应到固定数据项”判断字段映射是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my source sample] for field mapping. Apply this definition — Matching document content to fixed data fields. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　把备注里的数字当成金额会造成错账。

Note text can be misread as the payable amount.

[↑ 87.04](#87-04) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="10-05"></a>

### 图注核对 · Caption check

[87.04　文档提取 · Document intake](project-87.md#s04)　·　`10.05`

确认图题与图中数据一致。<br>
Verifying that captions match chart data.

![图注核对 · Caption check](figures/10-05.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“文档提取”这一步，用一个小例子说明图注核对。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show caption check in a small example for document intake. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出原文定位样本，标出图注核对的依据。原练习是“比对图内数值与正文引用是否相同”。写出迁移到文档提取时必须改动的一个假设。

Use [my inputs] to produce this evidence — source sample. Mark an example of caption check. Compare with the reference exercise “Compare chart values against the cited figures in text”. Which assumption changes for document intake?

**高阶 · Advanced**　请以流程负责人的视角审查[我的原文定位样本]。按“确认图题与图中数据一致”判断图注核对是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my source sample] for caption check. Apply this definition — Verifying that captions match chart data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图被替换后旧图注会误导读者。

An outdated caption misleads readers after a chart swap.

[↑ 87.04](#87-04) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="10-07"></a>

### 样式保留 · Style preservation

[87.04　文档提取 · Document intake](project-87.md#s04)　·　`10.07`

转换时维持标题层级与字体。<br>
Keeping heading levels and fonts intact.

![样式保留 · Style preservation](figures/10-07.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“文档提取”这一步，用一个小例子说明样式保留。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show style preservation in a small example for document intake. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出原文定位样本，标出样式保留的依据。原练习是“导出前检查各级标题是否仍为标题样式”。写出迁移到文档提取时必须改动的一个假设。

Use [my inputs] to produce this evidence — source sample. Mark an example of style preservation. Compare with the reference exercise “Verify heading styles survive before export”. Which assumption changes for document intake?

**高阶 · Advanced**　请以流程负责人的视角审查[我的原文定位样本]。按“转换时维持标题层级与字体”判断样式保留是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my source sample] for style preservation. Apply this definition — Keeping heading levels and fonts intact. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　转成纯文本后目录和导航会丢失。

Plain text loses navigation and structure.

[↑ 87.04](#87-04) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="10-08"></a>

### 敏感字段遮蔽 · Sensitive field masking

[87.04　文档提取 · Document intake](project-87.md#s04)　·　`10.08`

隐藏姓名、证件号等个人信息。<br>
Hiding names, IDs and other personal data.

![敏感字段遮蔽 · Sensitive field masking](figures/10-08.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“文档提取”这一步，用一个小例子说明敏感字段遮蔽。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show sensitive field masking in a small example for document intake. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出原文定位样本，标出敏感字段遮蔽的依据。原练习是“在共享副本中移除证件号并检查复制文字时能否取回”。写出迁移到文档提取时必须改动的一个假设。

Use [my inputs] to produce this evidence — source sample. Mark an example of sensitive field masking. Compare with the reference exercise “Remove ID numbers from the shared copy and check whether copying the text recovers them”. Which assumption changes for document intake?

**高阶 · Advanced**　请以流程负责人的视角审查[我的原文定位样本]。按“隐藏姓名、证件号等个人信息”判断敏感字段遮蔽是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my source sample] for sensitive field masking. Apply this definition — Hiding names, IDs and other personal data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直接转发原文件会泄露个人信息。

Forwarding the original leaks personal information.

[↑ 87.04](#87-04) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="87-05"></a>

## 87.05　字段字典 · Field dictionary

**本节交付 · Deliverable**　列名映射表 · column map

[受控词表 · Controlled vocabulary](#10-12) · [统计粒度 · Granularity](#o18-21) · [唯一键 · Unique key](#o18-22) · [复合键 · Composite key](#o18-118) · [数据字典 · Data dictionary](#o18-119)

<a id="10-12"></a>

### 受控词表 · Controlled vocabulary

[87.05　字段字典 · Field dictionary](project-87.md#s05)　·　`10.12`

限定可用的标签集合。<br>
A fixed set of allowed tags.

![受控词表 · Controlled vocabulary](figures/10-12.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“字段字典”这一步，用一个小例子说明受控词表。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show controlled vocabulary in a small example for field dictionary. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出列名映射表，标出受控词表的依据。原练习是“新建标签前先查现有词表”。写出迁移到字段字典时必须改动的一个假设。

Use [my inputs] to produce this evidence — column map. Mark an example of controlled vocabulary. Compare with the reference exercise “Check the existing tag list before creating one”. Which assumption changes for field dictionary?

**高阶 · Advanced**　请以流程负责人的视角审查[我的列名映射表]。按“限定可用的标签集合”判断受控词表是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my column map] for controlled vocabulary. Apply this definition — A fixed set of allowed tags. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　同义标签会让同一资料分散各处。

Synonymous tags scatter related materials.

[↑ 87.05](#87-05) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-21"></a>

### 统计粒度 · Granularity

[87.05　字段字典 · Field dictionary](project-87.md#s05)　·　`o18.21`

每条记录所代表的最小观察单位。<br>
The observation level represented by each row.

![统计粒度 · Granularity](../06-编程与数据/18-表格分析/figures/18-21.png)

图例练习 · Illustration exercise<br>
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。说明每格代表什么。 区分作答次数和答题人数。<br>
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Define one cell. Distinguish attempts from people.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“字段字典”这一步，用一个小例子说明统计粒度。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show granularity in a small example for field dictionary. Name a clue I can find in the result.

**中阶 · Intermediate**　把“每条记录所代表的最小观察单位”用在[我的列名映射表]里。给出运用统计粒度之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my column map] — The observation level represented by each row. Show before and after versions for granularity. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的列名映射表]。按“每条记录所代表的最小观察单位”判断统计粒度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my column map] for granularity. Apply this definition — The observation level represented by each row. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 同一人可多次作答。

In the illustrated case — One person can submit multiple attempts.

[↑ 87.05](#87-05) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-22"></a>

### 唯一键 · Unique key

[87.05　字段字典 · Field dictionary](project-87.md#s05)　·　`o18.22`

能唯一区分记录的字段或字段组合。<br>
A field or combination identifying a record uniquely.

![唯一键 · Unique key](../06-编程与数据/18-表格分析/figures/18-22.png)

图例练习 · Illustration exercise<br>
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。选择汇总表的键。 验证组别与难度组合能否唯一标记四行。<br>
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Choose a summary key. Test whether group and difficulty together distinguish all four rows.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“字段字典”这一步，用一个小例子说明唯一键。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show unique key in a small example for field dictionary. Name a clue I can find in the result.

**中阶 · Intermediate**　把“能唯一区分记录的字段或字段组合”用在[我的列名映射表]里。给出运用唯一键之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my column map] — A field or combination identifying a record uniquely. Show before and after versions for unique key. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的列名映射表]。按“能唯一区分记录的字段或字段组合”判断唯一键是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my column map] for unique key. Apply this definition — A field or combination identifying a record uniquely. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 只按组别会混在一起计算不同难度。

In the illustrated case — Group alone merges difficulty levels.

[↑ 87.05](#87-05) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-118"></a>

### 复合键 · Composite key

[87.05　字段字典 · Field dictionary](project-87.md#s05)　·　`o18.118`

多个字段联合识别。<br>
Combined identifying fields.

![复合键 · Composite key](../06-编程与数据/18-表格分析/figures/18-118.png)

图例练习 · Illustration exercise<br>
订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。围绕「复合键」， 索取稳定附加字段。展示关键一步和预期结果。<br>
Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Composite key”. Request a stable discriminator. Show the key step and its result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“字段字典”这一步，用一个小例子说明复合键。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show composite key in a small example for field dictionary. Name a clue I can find in the result.

**中阶 · Intermediate**　把“多个字段联合识别”用在[我的列名映射表]里。给出运用复合键之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my column map] — Combined identifying fields. Show before and after versions for composite key. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的列名映射表]。按“多个字段联合识别”判断复合键是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my column map] for composite key. Apply this definition — Combined identifying fields. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 姓名单独不足。

In the illustrated case — Name alone fails.

[↑ 87.05](#87-05) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-119"></a>

### 数据字典 · Data dictionary

[87.05　字段字典 · Field dictionary](project-87.md#s05)　·　`o18.119`

字段定义和取值规则。<br>
Field definitions and allowed values.

![数据字典 · Data dictionary](../06-编程与数据/18-表格分析/figures/18-119.png)

图例练习 · Illustration exercise<br>
订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 围绕「数据字典」，定义订单编号。展示关键一步和预期结果。<br>
Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Data dictionary”. Define order ID. Show the key step and its result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“字段字典”这一步，用一个小例子说明数据字典。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show data dictionary in a small example for field dictionary. Name a clue I can find in the result.

**中阶 · Intermediate**　把“字段定义和取值规则”用在[我的列名映射表]里。给出运用数据字典之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my column map] — Field definitions and allowed values. Show before and after versions for data dictionary. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的列名映射表]。按“字段定义和取值规则”判断数据字典是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my column map] for data dictionary. Apply this definition — Field definitions and allowed values. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 避免混淆客户编号。

In the illustrated case — Prevents customer-ID confusion.

[↑ 87.05](#87-05) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="87-06"></a>

## 87.06　清洗与规范化 · Text cleanup

**本节交付 · Deliverable**　脏数据改动表 · cleanup diff

[去除多余空格 · TRIM](#o18-75) · [清除控制字符 · CLEAN](#o18-76) · [文本长度 · LEN](#o18-77) · [左侧截取 · LEFT](#o18-78) · [右侧截取 · RIGHT](#o18-79) · [中段截取 · MID](#o18-80) · [区分大小写定位 · FIND](#o18-81) · [忽略大小写定位 · SEARCH](#o18-82) · [按内容替换 · SUBSTITUTE](#o18-83) · [分列 · TEXTSPLIT](#o18-84) · [文本合并 · TEXTJOIN](#o18-85) · [统一大写 · UPPER](#o18-86) · [精确文本比较 · EXACT](#o18-87) · [文本转数值 · VALUE](#o18-88) · [脏数据标记 · Dirty flag](#06-15)

<a id="o18-75"></a>

### 去除多余空格 · TRIM

[87.06　清洗与规范化 · Text cleanup](project-87.md#s06)　·　`o18.75`

处理首尾和多余普通空格。<br>
Trim and collapse ordinary spaces.

![去除多余空格 · TRIM](../06-编程与数据/18-表格分析/figures/18-75.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 TRIM 完成任务。清理A2， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use TRIM. Trim A2. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“清洗与规范化”这一步，用一个小例子说明去除多余空格。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show TRIM in a small example for text cleanup. Name a clue I can find in the result.

**中阶 · Intermediate**　把“处理首尾和多余普通空格”用在[我的脏数据改动表]里。给出运用去除多余空格之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cleanup diff] — Trim and collapse ordinary spaces. Show before and after versions for TRIM. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的脏数据改动表]。按“处理首尾和多余普通空格”判断去除多余空格是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my cleanup diff] for TRIM. Apply this definition — Trim and collapse ordinary spaces. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 特殊空格需另查。

In the illustrated case — Special spaces can remain.

[↑ 87.06](#87-06) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-76"></a>

### 清除控制字符 · CLEAN

[87.06　清洗与规范化 · Text cleanup](project-87.md#s06)　·　`o18.76`

移除部分不可打印字符。<br>
Remove some nonprinting characters.

![清除控制字符 · CLEAN](../06-编程与数据/18-表格分析/figures/18-76.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 CLEAN 完成任务。模拟制表符， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use CLEAN. Test a tab. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“清洗与规范化”这一步，用一个小例子说明清除控制字符。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show CLEAN in a small example for text cleanup. Name a clue I can find in the result.

**中阶 · Intermediate**　把“移除部分不可打印字符”用在[我的脏数据改动表]里。给出运用清除控制字符之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cleanup diff] — Remove some nonprinting characters. Show before and after versions for CLEAN. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的脏数据改动表]。按“移除部分不可打印字符”判断清除控制字符是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my cleanup diff] for CLEAN. Apply this definition — Remove some nonprinting characters. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 普通空格仍可能存在。

In the illustrated case — Spaces may remain.

[↑ 87.06](#87-06) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-77"></a>

### 文本长度 · LEN

[87.06　清洗与规范化 · Text cleanup](project-87.md#s06)　·　`o18.77`

字符计数。<br>
Count characters.

![文本长度 · LEN](../06-编程与数据/18-表格分析/figures/18-77.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 LEN 完成任务。比较去空格前后， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use LEN. Compare before and after trim. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“清洗与规范化”这一步，用一个小例子说明文本长度。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show LEN in a small example for text cleanup. Name a clue I can find in the result.

**中阶 · Intermediate**　把“字符计数”用在[我的脏数据改动表]里。给出运用文本长度之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cleanup diff] — Count characters. Show before and after versions for LEN. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的脏数据改动表]。按“字符计数”判断文本长度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my cleanup diff] for LEN. Apply this definition — Count characters. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 发现隐形差异。

In the illustrated case — Shows invisible differences.

[↑ 87.06](#87-06) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-78"></a>

### 左侧截取 · LEFT

[87.06　清洗与规范化 · Text cleanup](project-87.md#s06)　·　`o18.78`

从左取字符。<br>
Extract leading text.

![左侧截取 · LEFT](../06-编程与数据/18-表格分析/figures/18-78.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 LEFT 完成任务。取清洗后前两位， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use LEFT. Take two cleaned prefix letters. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“清洗与规范化”这一步，用一个小例子说明左侧截取。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show LEFT in a small example for text cleanup. Name a clue I can find in the result.

**中阶 · Intermediate**　把“从左取字符”用在[我的脏数据改动表]里。给出运用左侧截取之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cleanup diff] — Extract leading text. Show before and after versions for LEFT. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的脏数据改动表]。按“从左取字符”判断左侧截取是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my cleanup diff] for LEFT. Apply this definition — Extract leading text. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 前空格干扰位置。

In the illustrated case — Padding shifts positions.

[↑ 87.06](#87-06) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-79"></a>

### 右侧截取 · RIGHT

[87.06　清洗与规范化 · Text cleanup](project-87.md#s06)　·　`o18.79`

从右取字符。<br>
Extract trailing text.

![右侧截取 · RIGHT](../06-编程与数据/18-表格分析/figures/18-79.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 RIGHT 完成任务。取清洗后末三位， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use RIGHT. Take three cleaned suffix digits. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“清洗与规范化”这一步，用一个小例子说明右侧截取。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show RIGHT in a small example for text cleanup. Name a clue I can find in the result.

**中阶 · Intermediate**　把“从右取字符”用在[我的脏数据改动表]里。给出运用右侧截取之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cleanup diff] — Extract trailing text. Show before and after versions for RIGHT. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的脏数据改动表]。按“从右取字符”判断右侧截取是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my cleanup diff] for RIGHT. Apply this definition — Extract trailing text. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 保留007。

In the illustrated case — Preserves 007.

[↑ 87.06](#87-06) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-80"></a>

### 中段截取 · MID

[87.06　清洗与规范化 · Text cleanup](project-87.md#s06)　·　`o18.80`

从指定位置取字符。<br>
Extract from a position.

![中段截取 · MID](../06-编程与数据/18-表格分析/figures/18-80.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 MID 完成任务。取清洗后第4位起三位， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use MID. Take three from position four after trim. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“清洗与规范化”这一步，用一个小例子说明中段截取。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show MID in a small example for text cleanup. Name a clue I can find in the result.

**中阶 · Intermediate**　把“从指定位置取字符”用在[我的脏数据改动表]里。给出运用中段截取之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cleanup diff] — Extract from a position. Show before and after versions for MID. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的脏数据改动表]。按“从指定位置取字符”判断中段截取是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my cleanup diff] for MID. Apply this definition — Extract from a position. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 起点从一算。

In the illustrated case — Positions start at one.

[↑ 87.06](#87-06) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-81"></a>

### 区分大小写定位 · FIND

[87.06　清洗与规范化 · Text cleanup](project-87.md#s06)　·　`o18.81`

区分大小写找位置。<br>
Locate with case sensitivity.

![区分大小写定位 · FIND](../06-编程与数据/18-表格分析/figures/18-81.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 FIND 完成任务。在A2找大写A， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use FIND. Find uppercase A in A2. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“清洗与规范化”这一步，用一个小例子说明区分大小写定位。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show FIND in a small example for text cleanup. Name a clue I can find in the result.

**中阶 · Intermediate**　把“区分大小写找位置”用在[我的脏数据改动表]里。给出运用区分大小写定位之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cleanup diff] — Locate with case sensitivity. Show before and after versions for FIND. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的脏数据改动表]。按“区分大小写找位置”判断区分大小写定位是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my cleanup diff] for FIND. Apply this definition — Locate with case sensitivity. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 能发现大小写不合。

In the illustrated case — Detects case mismatch.

[↑ 87.06](#87-06) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-82"></a>

### 忽略大小写定位 · SEARCH

[87.06　清洗与规范化 · Text cleanup](project-87.md#s06)　·　`o18.82`

不分大小写找位置。<br>
Case-insensitive location.

![忽略大小写定位 · SEARCH](../06-编程与数据/18-表格分析/figures/18-82.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 SEARCH 完成任务。查大写AB， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use SEARCH. Locate uppercase AB. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“清洗与规范化”这一步，用一个小例子说明忽略大小写定位。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show SEARCH in a small example for text cleanup. Name a clue I can find in the result.

**中阶 · Intermediate**　把“不分大小写找位置”用在[我的脏数据改动表]里。给出运用忽略大小写定位之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cleanup diff] — Case-insensitive location. Show before and after versions for SEARCH. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的脏数据改动表]。按“不分大小写找位置”判断忽略大小写定位是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my cleanup diff] for SEARCH. Apply this definition — Case-insensitive location. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 可处理混合输入。

In the illustrated case — Handles mixed case.

[↑ 87.06](#87-06) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-83"></a>

### 按内容替换 · SUBSTITUTE

[87.06　清洗与规范化 · Text cleanup](project-87.md#s06)　·　`o18.83`

替换匹配文本。<br>
Replace matching text.

![按内容替换 · SUBSTITUTE](../06-编程与数据/18-表格分析/figures/18-83.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 SUBSTITUTE 完成任务。把短横换斜杠， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use SUBSTITUTE. Replace dash with slash. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“清洗与规范化”这一步，用一个小例子说明按内容替换。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show SUBSTITUTE in a small example for text cleanup. Name a clue I can find in the result.

**中阶 · Intermediate**　把“替换匹配文本”用在[我的脏数据改动表]里。给出运用按内容替换之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cleanup diff] — Replace matching text. Show before and after versions for SUBSTITUTE. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的脏数据改动表]。按“替换匹配文本”判断按内容替换是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my cleanup diff] for SUBSTITUTE. Apply this definition — Replace matching text. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 位置变化也能匹配。

In the illustrated case — Matches despite shifts.

[↑ 87.06](#87-06) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-84"></a>

### 分列 · TEXTSPLIT

[87.06　清洗与规范化 · Text cleanup](project-87.md#s06)　·　`o18.84`

按分隔符拆文本。<br>
Split by delimiter.

![分列 · TEXTSPLIT](../06-编程与数据/18-表格分析/figures/18-84.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 TEXTSPLIT 完成任务。按短横拆两列， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use TEXTSPLIT. Split at dash. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“清洗与规范化”这一步，用一个小例子说明分列。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show TEXTSPLIT in a small example for text cleanup. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按分隔符拆文本”用在[我的脏数据改动表]里。给出运用分列之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cleanup diff] — Split by delimiter. Show before and after versions for TEXTSPLIT. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的脏数据改动表]。按“按分隔符拆文本”判断分列是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my cleanup diff] for TEXTSPLIT. Apply this definition — Split by delimiter. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 可变长度更稳。

In the illustrated case — Handles changing lengths.

[↑ 87.06](#87-06) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-85"></a>

### 文本合并 · TEXTJOIN

[87.06　清洗与规范化 · Text cleanup](project-87.md#s06)　·　`o18.85`

带分隔符合并。<br>
Join with delimiter.

![文本合并 · TEXTJOIN](../06-编程与数据/18-表格分析/figures/18-85.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 TEXTJOIN 完成任务。用竖线拼两格， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use TEXTJOIN. Join both with vertical bar. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“清洗与规范化”这一步，用一个小例子说明文本合并。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show TEXTJOIN in a small example for text cleanup. Name a clue I can find in the result.

**中阶 · Intermediate**　把“带分隔符合并”用在[我的脏数据改动表]里。给出运用文本合并之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cleanup diff] — Join with delimiter. Show before and after versions for TEXTJOIN. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的脏数据改动表]。按“带分隔符合并”判断文本合并是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my cleanup diff] for TEXTJOIN. Apply this definition — Join with delimiter. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 边界清楚。

In the illustrated case — Marks boundaries.

[↑ 87.06](#87-06) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-86"></a>

### 统一大写 · UPPER

[87.06　清洗与规范化 · Text cleanup](project-87.md#s06)　·　`o18.86`

字母转大写。<br>
Convert letters to capitals.

![统一大写 · UPPER](../06-编程与数据/18-表格分析/figures/18-86.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 UPPER 完成任务。规范前缀， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use UPPER. Normalize prefix. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“清洗与规范化”这一步，用一个小例子说明统一大写。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show UPPER in a small example for text cleanup. Name a clue I can find in the result.

**中阶 · Intermediate**　把“字母转大写”用在[我的脏数据改动表]里。给出运用统一大写之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cleanup diff] — Convert letters to capitals. Show before and after versions for UPPER. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的脏数据改动表]。按“字母转大写”判断统一大写是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my cleanup diff] for UPPER. Apply this definition — Convert letters to capitals. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 减少写法差异。

In the illustrated case — Reduces variants.

[↑ 87.06](#87-06) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-87"></a>

### 精确文本比较 · EXACT

[87.06　清洗与规范化 · Text cleanup](project-87.md#s06)　·　`o18.87`

区分大小写比较文本。<br>
Case-sensitive text equality.

![精确文本比较 · EXACT](../06-编程与数据/18-表格分析/figures/18-87.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 EXACT 完成任务。比较原始与清洗值， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use EXACT. Compare raw and clean. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“清洗与规范化”这一步，用一个小例子说明精确文本比较。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show EXACT in a small example for text cleanup. Name a clue I can find in the result.

**中阶 · Intermediate**　把“区分大小写比较文本”用在[我的脏数据改动表]里。给出运用精确文本比较之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cleanup diff] — Case-sensitive text equality. Show before and after versions for EXACT. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的脏数据改动表]。按“区分大小写比较文本”判断精确文本比较是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my cleanup diff] for EXACT. Apply this definition — Case-sensitive text equality. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 发现空格污染。

In the illustrated case — Detects stray spaces.

[↑ 87.06](#87-06) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-88"></a>

### 文本转数值 · VALUE

[87.06　清洗与规范化 · Text cleanup](project-87.md#s06)　·　`o18.88`

把数字文本变成数。<br>
Parse numeric text.

![文本转数值 · VALUE](../06-编程与数据/18-表格分析/figures/18-88.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 VALUE 完成任务。演示007转7， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use VALUE. Convert 007 to seven. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“清洗与规范化”这一步，用一个小例子说明文本转数值。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show VALUE in a small example for text cleanup. Name a clue I can find in the result.

**中阶 · Intermediate**　把“把数字文本变成数”用在[我的脏数据改动表]里。给出运用文本转数值之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cleanup diff] — Parse numeric text. Show before and after versions for VALUE. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的脏数据改动表]。按“把数字文本变成数”判断文本转数值是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my cleanup diff] for VALUE. Apply this definition — Parse numeric text. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 编号可能丢零。

In the illustrated case — Identifiers lose padding.

[↑ 87.06](#87-06) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-15"></a>

### 脏数据标记 · Dirty flag

[87.06　清洗与规范化 · Text cleanup](project-87.md#s06)　·　`06.15`

标识某行存在异常需人工复核的字段。<br>
Field marking a row as anomalous for manual review.

![脏数据标记 · Dirty flag](figures/06-15.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“清洗与规范化”这一步，用一个小例子说明脏数据标记。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show dirty flag in a small example for text cleanup. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出脏数据改动表，标出脏数据标记的依据。原练习是“按列定义有效范围，保留原值，把超出范围的记录单列复核”。写出迁移到清洗与规范化时必须改动的一个假设。

Use [my inputs] to produce this evidence — cleanup diff. Mark an example of dirty flag. Compare with the reference exercise “Define a valid range per field and preserve original values while flagging exceptions”. Which assumption changes for text cleanup?

**高阶 · Advanced**　请以流程负责人的视角审查[我的脏数据改动表]。按“标识某行存在异常需人工复核的字段”判断脏数据标记是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my cleanup diff] for dirty flag. Apply this definition — Field marking a row as anomalous for manual review. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直接删除异常行丢失了可追溯的证据。

Deleting anomalies loses traceable evidence.

[↑ 87.06](#87-06) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="87-07"></a>

## 87.07　月份和工作日 · Dates and working days

**本节交付 · Deliverable**　跨月边界用例 · date boundary

[构造日期 · DATE](#o18-100) · [提取年份 · YEAR](#o18-101) · [提取月份 · MONTH](#o18-102) · [提取日号 · DAY](#o18-103) · [星期序号 · WEEKDAY](#o18-104) · [月末日期 · EOMONTH](#o18-105) · [整月偏移 · EDATE](#o18-106) · [工作日计数 · NETWORKDAYS](#o18-107) · [工作日平移 · WORKDAY](#o18-108)

<a id="o18-100"></a>

### 构造日期 · DATE

[87.07　月份和工作日 · Dates and working days](project-87.md#s07)　·　`o18.100`

按年月日生成日期。<br>
Construct a calendar date.

![构造日期 · DATE](../06-编程与数据/18-表格分析/figures/18-100.png)

图例练习 · Illustration exercise<br>
Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 DATE 完成任务。重建A2， 标出引用范围和预期结果。<br>
Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use DATE. Recreate A2. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“月份和工作日”这一步，用一个小例子说明构造日期。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show DATE in a small example for dates and working days. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按年月日生成日期”用在[我的跨月边界用例]里。给出运用构造日期之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my date boundary] — Construct a calendar date. Show before and after versions for DATE. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的跨月边界用例]。按“按年月日生成日期”判断构造日期是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my date boundary] for DATE. Apply this definition — Construct a calendar date. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 避免文本歧义。

In the illustrated case — Avoids ambiguous strings.

[↑ 87.07](#87-07) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-101"></a>

### 提取年份 · YEAR

[87.07　月份和工作日 · Dates and working days](project-87.md#s07)　·　`o18.101`

日期所属年份。<br>
Year of a date.

![提取年份 · YEAR](../06-编程与数据/18-表格分析/figures/18-101.png)

图例练习 · Illustration exercise<br>
Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 YEAR 完成任务。取A2年份， 标出引用范围和预期结果。<br>
Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use YEAR. Extract A2 year. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“月份和工作日”这一步，用一个小例子说明提取年份。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show YEAR in a small example for dates and working days. Name a clue I can find in the result.

**中阶 · Intermediate**　把“日期所属年份”用在[我的跨月边界用例]里。给出运用提取年份之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my date boundary] — Year of a date. Show before and after versions for YEAR. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的跨月边界用例]。按“日期所属年份”判断提取年份是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my date boundary] for YEAR. Apply this definition — Year of a date. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 用于跨年分组。

In the illustrated case — Supports cross-year groups.

[↑ 87.07](#87-07) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-102"></a>

### 提取月份 · MONTH

[87.07　月份和工作日 · Dates and working days](project-87.md#s07)　·　`o18.102`

日期月份数字。<br>
Month number.

![提取月份 · MONTH](../06-编程与数据/18-表格分析/figures/18-102.png)

图例练习 · Illustration exercise<br>
Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 MONTH 完成任务。比较两月， 标出引用范围和预期结果。<br>
Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use MONTH. Compare months. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“月份和工作日”这一步，用一个小例子说明提取月份。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show MONTH in a small example for dates and working days. Name a clue I can find in the result.

**中阶 · Intermediate**　把“日期月份数字”用在[我的跨月边界用例]里。给出运用提取月份之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my date boundary] — Month number. Show before and after versions for MONTH. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的跨月边界用例]。按“日期月份数字”判断提取月份是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my date boundary] for MONTH. Apply this definition — Month number. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 跨月不可直接减日号。

In the illustrated case — Day numbers fail across months.

[↑ 87.07](#87-07) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-103"></a>

### 提取日号 · DAY

[87.07　月份和工作日 · Dates and working days](project-87.md#s07)　·　`o18.103`

当月第几日。<br>
Day of month.

![提取日号 · DAY](../06-编程与数据/18-表格分析/figures/18-103.png)

图例练习 · Illustration exercise<br>
Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 DAY 完成任务。解释B2日号， 标出引用范围和预期结果。<br>
Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use DAY. Interpret day of B2. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“月份和工作日”这一步，用一个小例子说明提取日号。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show DAY in a small example for dates and working days. Name a clue I can find in the result.

**中阶 · Intermediate**　把“当月第几日”用在[我的跨月边界用例]里。给出运用提取日号之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my date boundary] — Day of month. Show before and after versions for DAY. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的跨月边界用例]。按“当月第几日”判断提取日号是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my date boundary] for DAY. Apply this definition — Day of month. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 日号不是时长。

In the illustrated case — Not elapsed days.

[↑ 87.07](#87-07) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-104"></a>

### 星期序号 · WEEKDAY

[87.07　月份和工作日 · Dates and working days](project-87.md#s07)　·　`o18.104`

按规则返回周几。<br>
Weekday using specified convention.

![星期序号 · WEEKDAY](../06-编程与数据/18-表格分析/figures/18-104.png)

图例练习 · Illustration exercise<br>
Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 WEEKDAY 完成任务。以周一为一， 标出引用范围和预期结果。<br>
Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use WEEKDAY. Start at Monday one. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“月份和工作日”这一步，用一个小例子说明星期序号。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show WEEKDAY in a small example for dates and working days. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按规则返回周几”用在[我的跨月边界用例]里。给出运用星期序号之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my date boundary] — Weekday using specified convention. Show before and after versions for WEEKDAY. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的跨月边界用例]。按“按规则返回周几”判断星期序号是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my date boundary] for WEEKDAY. Apply this definition — Weekday using specified convention. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 起点影响编号。

In the illustrated case — Origin changes numbering.

[↑ 87.07](#87-07) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-105"></a>

### 月末日期 · EOMONTH

[87.07　月份和工作日 · Dates and working days](project-87.md#s07)　·　`o18.105`

偏移后月份末日。<br>
Last day of a shifted month.

![月末日期 · EOMONTH](../06-编程与数据/18-表格分析/figures/18-105.png)

图例练习 · Illustration exercise<br>
Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 EOMONTH 完成任务。求次月月末， 标出引用范围和预期结果。<br>
Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use EOMONTH. Find next month end. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“月份和工作日”这一步，用一个小例子说明月末日期。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show EOMONTH in a small example for dates and working days. Name a clue I can find in the result.

**中阶 · Intermediate**　把“偏移后月份末日”用在[我的跨月边界用例]里。给出运用月末日期之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my date boundary] — Last day of a shifted month. Show before and after versions for EOMONTH. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的跨月边界用例]。按“偏移后月份末日”判断月末日期是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my date boundary] for EOMONTH. Apply this definition — Last day of a shifted month. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 月份长短不同。

In the illustrated case — Month lengths vary.

[↑ 87.07](#87-07) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-106"></a>

### 整月偏移 · EDATE

[87.07　月份和工作日 · Dates and working days](project-87.md#s07)　·　`o18.106`

移动指定月份。<br>
Shift by whole months.

![整月偏移 · EDATE](../06-编程与数据/18-表格分析/figures/18-106.png)

图例练习 · Illustration exercise<br>
Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 EDATE 完成任务。给A2加一月， 标出引用范围和预期结果。<br>
Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use EDATE. Add one month to A2. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“月份和工作日”这一步，用一个小例子说明整月偏移。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show EDATE in a small example for dates and working days. Name a clue I can find in the result.

**中阶 · Intermediate**　把“移动指定月份”用在[我的跨月边界用例]里。给出运用整月偏移之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my date boundary] — Shift by whole months. Show before and after versions for EDATE. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的跨月边界用例]。按“移动指定月份”判断整月偏移是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my date boundary] for EDATE. Apply this definition — Shift by whole months. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 月末可能需截短。

In the illustrated case — Short months clamp days.

[↑ 87.07](#87-07) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-107"></a>

### 工作日计数 · NETWORKDAYS

[87.07　月份和工作日 · Dates and working days](project-87.md#s07)　·　`o18.107`

含两端的工作日数。<br>
Inclusive workday count.

![工作日计数 · NETWORKDAYS](../06-编程与数据/18-表格分析/figures/18-107.png)

图例练习 · Illustration exercise<br>
Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 NETWORKDAYS 完成任务。算期间产能， 标出引用范围和预期结果。<br>
Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use NETWORKDAYS. Compute period capacity. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“月份和工作日”这一步，用一个小例子说明工作日计数。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show NETWORKDAYS in a small example for dates and working days. Name a clue I can find in the result.

**中阶 · Intermediate**　把“含两端的工作日数”用在[我的跨月边界用例]里。给出运用工作日计数之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my date boundary] — Inclusive workday count. Show before and after versions for NETWORKDAYS. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的跨月边界用例]。按“含两端的工作日数”判断工作日计数是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my date boundary] for NETWORKDAYS. Apply this definition — Inclusive workday count. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 周末不计产出。

In the illustrated case — Weekends excluded.

[↑ 87.07](#87-07) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-108"></a>

### 工作日平移 · WORKDAY

[87.07　月份和工作日 · Dates and working days](project-87.md#s07)　·　`o18.108`

从起点偏移工作日。<br>
Offset by business days.

![工作日平移 · WORKDAY](../06-编程与数据/18-表格分析/figures/18-108.png)

图例练习 · Illustration exercise<br>
Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 WORKDAY 完成任务。算A2后两工作日， 标出引用范围和预期结果。<br>
Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use WORKDAY. Move two workdays past A2. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“月份和工作日”这一步，用一个小例子说明工作日平移。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show WORKDAY in a small example for dates and working days. Name a clue I can find in the result.

**中阶 · Intermediate**　把“从起点偏移工作日”用在[我的跨月边界用例]里。给出运用工作日平移之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my date boundary] — Offset by business days. Show before and after versions for WORKDAY. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的跨月边界用例]。按“从起点偏移工作日”判断工作日平移是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my date boundary] for WORKDAY. Apply this definition — Offset by business days. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 起点不当第一天。

In the illustrated case — Start is excluded.

[↑ 87.07](#87-07) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="87-08"></a>

## 87.08　查找、比对和合并 · Lookups and joins

**本节交付 · Deliverable**　重名部门合并记录 · join trace

[横向或纵向查找 · XLOOKUP](#o18-59) · [纵向查找 · VLOOKUP](#o18-60) · [索引取值 · INDEX](#o18-61) · [位置匹配 · MATCH](#o18-62) · [扩展位置匹配 · XMATCH](#o18-63) · [纵向堆叠 · VSTACK](#o18-71) · [横向堆叠 · HSTACK](#o18-72) · [计行 · ROWS](#o18-73) · [查无匹配处理 · IFNA](#o18-74) · [内连接 · Inner join](#o18-112) · [左连接 · Left join](#o18-113) · [全外连接 · Full outer join](#o18-114) · [反连接 · Anti join](#o18-115) · [一对多 · One-to-many](#o18-116) · [多对多 · Many-to-many](#o18-117)

<a id="o18-59"></a>

### 横向或纵向查找 · XLOOKUP

[87.08　查找、比对和合并 · Lookups and joins](project-87.md#s08)　·　`o18.59`

按匹配位置返回值。<br>
Return values at a match.

![横向或纵向查找 · XLOOKUP](../06-编程与数据/18-表格分析/figures/18-59.png)

图例练习 · Illustration exercise<br>
Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 XLOOKUP 完成任务。比较首末K2，标出引用范围和预期结果。<br>
Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use XLOOKUP. Compare first and last K2. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“查找、比对和合并”这一步，用一个小例子说明横向或纵向查找。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show XLOOKUP in a small example for lookups and joins. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按匹配位置返回值”用在[我的重名部门合并记录]里。给出运用横向或纵向查找之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my join trace] — Return values at a match. Show before and after versions for XLOOKUP. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的重名部门合并记录]。按“按匹配位置返回值”判断横向或纵向查找是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my join trace] for XLOOKUP. Apply this definition — Return values at a match. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 重复键改变返回值。

In the illustrated case — Repeated keys change results.

[↑ 87.08](#87-08) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-60"></a>

### 纵向查找 · VLOOKUP

[87.08　查找、比对和合并 · Lookups and joins](project-87.md#s08)　·　`o18.60`

查首列后按列号返回。<br>
Search first column and return by index.

![纵向查找 · VLOOKUP](../06-编程与数据/18-表格分析/figures/18-60.png)

图例练习 · Illustration exercise<br>
Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 VLOOKUP 完成任务。精确查K2，标出引用范围和预期结果。<br>
Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use VLOOKUP. Match K2 exactly. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“查找、比对和合并”这一步，用一个小例子说明纵向查找。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show VLOOKUP in a small example for lookups and joins. Name a clue I can find in the result.

**中阶 · Intermediate**　把“查首列后按列号返回”用在[我的重名部门合并记录]里。给出运用纵向查找之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my join trace] — Search first column and return by index. Show before and after versions for VLOOKUP. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的重名部门合并记录]。按“查首列后按列号返回”判断纵向查找是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my join trace] for VLOOKUP. Apply this definition — Search first column and return by index. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 省略模式可能近似。

In the illustrated case — Omission can allow approximation.

[↑ 87.08](#87-08) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-61"></a>

### 索引取值 · INDEX

[87.08　查找、比对和合并 · Lookups and joins](project-87.md#s08)　·　`o18.61`

按行列位置取值。<br>
Retrieve by position.

![索引取值 · INDEX](../06-编程与数据/18-表格分析/figures/18-61.png)

图例练习 · Illustration exercise<br>
Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 INDEX 完成任务。取范围第三行第二列，标出引用范围和预期结果。<br>
Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use INDEX. Get range row three column two. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“查找、比对和合并”这一步，用一个小例子说明索引取值。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show INDEX in a small example for lookups and joins. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按行列位置取值”用在[我的重名部门合并记录]里。给出运用索引取值之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my join trace] — Retrieve by position. Show before and after versions for INDEX. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的重名部门合并记录]。按“按行列位置取值”判断索引取值是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my join trace] for INDEX. Apply this definition — Retrieve by position. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 相对行不同于工作表行。

In the illustrated case — Range and sheet rows differ.

[↑ 87.08](#87-08) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-62"></a>

### 位置匹配 · MATCH

[87.08　查找、比对和合并 · Lookups and joins](project-87.md#s08)　·　`o18.62`

查值在范围中的位置。<br>
Locate value in range.

![位置匹配 · MATCH](../06-编程与数据/18-表格分析/figures/18-62.png)

图例练习 · Illustration exercise<br>
Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 MATCH 完成任务。用0精确定位K4，标出引用范围和预期结果。<br>
Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use MATCH. Locate K4 with mode zero. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“查找、比对和合并”这一步，用一个小例子说明位置匹配。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show MATCH in a small example for lookups and joins. Name a clue I can find in the result.

**中阶 · Intermediate**　把“查值在范围中的位置”用在[我的重名部门合并记录]里。给出运用位置匹配之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my join trace] — Locate value in range. Show before and after versions for MATCH. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的重名部门合并记录]。按“查值在范围中的位置”判断位置匹配是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my join trace] for MATCH. Apply this definition — Locate value in range. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 返回位置而非内容。

In the illustrated case — Returns position, not content.

[↑ 87.08](#87-08) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-63"></a>

### 扩展位置匹配 · XMATCH

[87.08　查找、比对和合并 · Lookups and joins](project-87.md#s08)　·　`o18.63`

可改变搜索方向的定位。<br>
Position lookup with direction.

![扩展位置匹配 · XMATCH](../06-编程与数据/18-表格分析/figures/18-63.png)

图例练习 · Illustration exercise<br>
Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 XMATCH 完成任务。倒序找K2，标出引用范围和预期结果。<br>
Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use XMATCH. Reverse-search K2. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“查找、比对和合并”这一步，用一个小例子说明扩展位置匹配。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show XMATCH in a small example for lookups and joins. Name a clue I can find in the result.

**中阶 · Intermediate**　把“可改变搜索方向的定位”用在[我的重名部门合并记录]里。给出运用扩展位置匹配之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my join trace] — Position lookup with direction. Show before and after versions for XMATCH. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的重名部门合并记录]。按“可改变搜索方向的定位”判断扩展位置匹配是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my join trace] for XMATCH. Apply this definition — Position lookup with direction. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 可取最后一次出现。

In the illustrated case — Finds last occurrence.

[↑ 87.08](#87-08) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-71"></a>

### 纵向堆叠 · VSTACK

[87.08　查找、比对和合并 · Lookups and joins](project-87.md#s08)　·　`o18.71`

将区域上下拼接。<br>
Stack arrays vertically.

![纵向堆叠 · VSTACK](../06-编程与数据/18-表格分析/figures/18-71.png)

图例练习 · Illustration exercise<br>
Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 VSTACK 完成任务。合并前后两段，标出引用范围和预期结果。<br>
Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use VSTACK. Stack the two halves. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“查找、比对和合并”这一步，用一个小例子说明纵向堆叠。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show VSTACK in a small example for lookups and joins. Name a clue I can find in the result.

**中阶 · Intermediate**　把“将区域上下拼接”用在[我的重名部门合并记录]里。给出运用纵向堆叠之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my join trace] — Stack arrays vertically. Show before and after versions for VSTACK. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的重名部门合并记录]。按“将区域上下拼接”判断纵向堆叠是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my join trace] for VSTACK. Apply this definition — Stack arrays vertically. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 列次序必须一致。

In the illustrated case — Columns must align.

[↑ 87.08](#87-08) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-72"></a>

### 横向堆叠 · HSTACK

[87.08　查找、比对和合并 · Lookups and joins](project-87.md#s08)　·　`o18.72`

将区域并排拼接。<br>
Join arrays side by side.

![横向堆叠 · HSTACK](../06-编程与数据/18-表格分析/figures/18-72.png)

图例练习 · Illustration exercise<br>
Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 HSTACK 完成任务。拼回编号颜色，标出引用范围和预期结果。<br>
Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use HSTACK. Recombine ID and color. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“查找、比对和合并”这一步，用一个小例子说明横向堆叠。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show HSTACK in a small example for lookups and joins. Name a clue I can find in the result.

**中阶 · Intermediate**　把“将区域并排拼接”用在[我的重名部门合并记录]里。给出运用横向堆叠之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my join trace] — Join arrays side by side. Show before and after versions for HSTACK. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的重名部门合并记录]。按“将区域并排拼接”判断横向堆叠是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my join trace] for HSTACK. Apply this definition — Join arrays side by side. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 按位置而非键连接。

In the illustrated case — Joins by position.

[↑ 87.08](#87-08) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-73"></a>

### 计行 · ROWS

[87.08　查找、比对和合并 · Lookups and joins](project-87.md#s08)　·　`o18.73`

返回区域行数。<br>
Count rows in a range.

![计行 · ROWS](../06-编程与数据/18-表格分析/figures/18-73.png)

图例练习 · Illustration exercise<br>
Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 ROWS 完成任务。统计筛选行数，标出引用范围和预期结果。<br>
Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use ROWS. Count filtered matches. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“查找、比对和合并”这一步，用一个小例子说明计行。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show ROWS in a small example for lookups and joins. Name a clue I can find in the result.

**中阶 · Intermediate**　把“返回区域行数”用在[我的重名部门合并记录]里。给出运用计行之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my join trace] — Count rows in a range. Show before and after versions for ROWS. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的重名部门合并记录]。按“返回区域行数”判断计行是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my join trace] for ROWS. Apply this definition — Count rows in a range. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 空结果占位可能误计。

In the illustrated case — Fallbacks may count as rows.

[↑ 87.08](#87-08) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-74"></a>

### 查无匹配处理 · IFNA

[87.08　查找、比对和合并 · Lookups and joins](project-87.md#s08)　·　`o18.74`

只处理缺值错误。<br>
Catch only #N/A.

![查无匹配处理 · IFNA](../06-编程与数据/18-表格分析/figures/18-74.png)

图例练习 · Illustration exercise<br>
Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 IFNA 完成任务。精确查K3时提示未找到，标出引用范围和预期结果。<br>
Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use IFNA. Report K3 as missing. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“查找、比对和合并”这一步，用一个小例子说明查无匹配处理。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show IFNA in a small example for lookups and joins. Name a clue I can find in the result.

**中阶 · Intermediate**　把“只处理缺值错误”用在[我的重名部门合并记录]里。给出运用查无匹配处理之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my join trace] — Catch only #N/A. Show before and after versions for IFNA. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的重名部门合并记录]。按“只处理缺值错误”判断查无匹配处理是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my join trace] for IFNA. Apply this definition — Catch only #N/A. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 保留其他错误。

In the illustrated case — Preserves other errors.

[↑ 87.08](#87-08) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-112"></a>

### 内连接 · Inner join

[87.08　查找、比对和合并 · Lookups and joins](project-87.md#s08)　·　`o18.112`

仅保留匹配组合。<br>
Matching pairs only.

![内连接 · Inner join](../06-编程与数据/18-表格分析/figures/18-112.png)

图例练习 · Illustration exercise<br>
订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。围绕「内连接」， 算甲配对行数。展示关键一步和预期结果。<br>
Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Inner join”. Count A pairs. Show the key step and its result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“查找、比对和合并”这一步，用一个小例子说明内连接。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show inner join in a small example for lookups and joins. Name a clue I can find in the result.

**中阶 · Intermediate**　把“仅保留匹配组合”用在[我的重名部门合并记录]里。给出运用内连接之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my join trace] — Matching pairs only. Show before and after versions for inner join. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的重名部门合并记录]。按“仅保留匹配组合”判断内连接是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my join trace] for inner join. Apply this definition — Matching pairs only. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 重复键会相乘。

In the illustrated case — Repeated keys multiply.

[↑ 87.08](#87-08) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-113"></a>

### 左连接 · Left join

[87.08　查找、比对和合并 · Lookups and joins](project-87.md#s08)　·　`o18.113`

保留左表所有记录。<br>
Retain every left row.

![左连接 · Left join](../06-编程与数据/18-表格分析/figures/18-113.png)

图例练习 · Illustration exercise<br>
订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。围绕「左连接」， 订单作左表。展示关键一步和预期结果。<br>
Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Left join”. Keep all orders. Show the key step and its result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“查找、比对和合并”这一步，用一个小例子说明左连接。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show left join in a small example for lookups and joins. Name a clue I can find in the result.

**中阶 · Intermediate**　把“保留左表所有记录”用在[我的重名部门合并记录]里。给出运用左连接之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my join trace] — Retain every left row. Show before and after versions for left join. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的重名部门合并记录]。按“保留左表所有记录”判断左连接是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my join trace] for left join. Apply this definition — Retain every left row. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 乙没有匹配仍需保留。

In the illustrated case — B has no match.

[↑ 87.08](#87-08) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-114"></a>

### 全外连接 · Full outer join

[87.08　查找、比对和合并 · Lookups and joins](project-87.md#s08)　·　`o18.114`

两侧未匹配项都保留。<br>
Also retain unmatched rows on both sides.

![全外连接 · Full outer join](../06-编程与数据/18-表格分析/figures/18-114.png)

图例练习 · Illustration exercise<br>
订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 围绕「全外连接」，找出乙与丙。展示关键一步和预期结果。<br>
Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Full outer join”. Identify B and C. Show the key step and its result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“查找、比对和合并”这一步，用一个小例子说明全外连接。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show full outer join in a small example for lookups and joins. Name a clue I can find in the result.

**中阶 · Intermediate**　把“两侧未匹配项都保留”用在[我的重名部门合并记录]里。给出运用全外连接之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my join trace] — Also retain unmatched rows on both sides. Show before and after versions for full outer join. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的重名部门合并记录]。按“两侧未匹配项都保留”判断全外连接是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my join trace] for full outer join. Apply this definition — Also retain unmatched rows on both sides. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 两边都需对账。

In the illustrated case — Both sides need review.

[↑ 87.08](#87-08) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-115"></a>

### 反连接 · Anti join

[87.08　查找、比对和合并 · Lookups and joins](project-87.md#s08)　·　`o18.115`

仅留没有匹配的记录。<br>
Keep unmatched rows only.

![反连接 · Anti join](../06-编程与数据/18-表格分析/figures/18-115.png)

图例练习 · Illustration exercise<br>
订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。围绕「反连接」， 找缺顾客的订单。展示关键一步和预期结果。<br>
Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Anti join”. Find unmatched orders. Show the key step and its result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“查找、比对和合并”这一步，用一个小例子说明反连接。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show anti join in a small example for lookups and joins. Name a clue I can find in the result.

**中阶 · Intermediate**　把“仅留没有匹配的记录”用在[我的重名部门合并记录]里。给出运用反连接之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my join trace] — Keep unmatched rows only. Show before and after versions for anti join. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的重名部门合并记录]。按“仅留没有匹配的记录”判断反连接是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my join trace] for anti join. Apply this definition — Keep unmatched rows only. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 隔离异常。

In the illustrated case — Isolates exceptions.

[↑ 87.08](#87-08) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-116"></a>

### 一对多 · One-to-many

[87.08　查找、比对和合并 · Lookups and joins](project-87.md#s08)　·　`o18.116`

一个键对应多条明细。<br>
One key links to several rows.

![一对多 · One-to-many](../06-编程与数据/18-表格分析/figures/18-116.png)

图例练习 · Illustration exercise<br>
订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。围绕「一对多」， 先核实甲身份。展示关键一步和预期结果。<br>
Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “One-to-many”. Verify A identity first. Show the key step and its result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“查找、比对和合并”这一步，用一个小例子说明一对多。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show one-to-many in a small example for lookups and joins. Name a clue I can find in the result.

**中阶 · Intermediate**　把“一个键对应多条明细”用在[我的重名部门合并记录]里。给出运用一对多之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my join trace] — One key links to several rows. Show before and after versions for one-to-many. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的重名部门合并记录]。按“一个键对应多条明细”判断一对多是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my join trace] for one-to-many. Apply this definition — One key links to several rows. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 同名未必同人。

In the illustrated case — Names need not be unique.

[↑ 87.08](#87-08) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-117"></a>

### 多对多 · Many-to-many

[87.08　查找、比对和合并 · Lookups and joins](project-87.md#s08)　·　`o18.117`

两边同键均重复。<br>
Matches repeated on both sides.

![多对多 · Many-to-many](../06-编程与数据/18-表格分析/figures/18-117.png)

图例练习 · Illustration exercise<br>
订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。围绕「多对多」， 解释甲变四行。展示关键一步和预期结果。<br>
Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Many-to-many”. Explain four A rows. Show the key step and its result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“查找、比对和合并”这一步，用一个小例子说明多对多。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show many-to-many in a small example for lookups and joins. Name a clue I can find in the result.

**中阶 · Intermediate**　把“两边同键均重复”用在[我的重名部门合并记录]里。给出运用多对多之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my join trace] — Matches repeated on both sides. Show before and after versions for many-to-many. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的重名部门合并记录]。按“两边同键均重复”判断多对多是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my join trace] for many-to-many. Apply this definition — Matches repeated on both sides. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 汇总可能翻倍。

In the illustrated case — Totals may inflate.

[↑ 87.08](#87-08) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="87-09"></a>

## 87.09　筛选、去重与排序 · Filtering and sorting

**本节交付 · Deliverable**　重复键清单 · duplicate keys

[筛选函数 · FILTER](#o18-64) · [去重函数 · UNIQUE](#o18-65) · [排序函数 · SORT](#o18-66) · [按数组排序 · SORTBY](#o18-67) · [选列 · CHOOSECOLS](#o18-68) · [取行 · TAKE](#o18-69) · [舍弃行列 · DROP](#o18-70) · [内容哈希 · Content hash](#10-09)

<a id="o18-64"></a>

### 筛选函数 · FILTER

[87.09　筛选、去重与排序 · Filtering and sorting](project-87.md#s09)　·　`o18.64`

返回满足条件的记录。<br>
Return matching records.

![筛选函数 · FILTER](../06-编程与数据/18-表格分析/figures/18-64.png)

图例练习 · Illustration exercise<br>
Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 FILTER 完成任务。列出两个K2，标出引用范围和预期结果。<br>
Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use FILTER. Return both K2 rows. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“筛选、去重与排序”这一步，用一个小例子说明筛选函数。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show FILTER in a small example for filtering and sorting. Name a clue I can find in the result.

**中阶 · Intermediate**　把“返回满足条件的记录”用在[我的重复键清单]里。给出运用筛选函数之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duplicate keys] — Return matching records. Show before and after versions for FILTER. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的重复键清单]。按“返回满足条件的记录”判断筛选函数是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my duplicate keys] for FILTER. Apply this definition — Return matching records. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 保留一对多。

In the illustrated case — Preserves one-to-many.

[↑ 87.09](#87-09) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-65"></a>

### 去重函数 · UNIQUE

[87.09　筛选、去重与排序 · Filtering and sorting](project-87.md#s09)　·　`o18.65`

返回不同值或只出现一次的值。<br>
Return distinct or singleton values.

![去重函数 · UNIQUE](../06-编程与数据/18-表格分析/figures/18-65.png)

图例练习 · Illustration exercise<br>
Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 UNIQUE 完成任务。比较两种键清单，标出引用范围和预期结果。<br>
Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use UNIQUE. Compare both key lists. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“筛选、去重与排序”这一步，用一个小例子说明去重函数。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show UNIQUE in a small example for filtering and sorting. Name a clue I can find in the result.

**中阶 · Intermediate**　把“返回不同值或只出现一次的值”用在[我的重复键清单]里。给出运用去重函数之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duplicate keys] — Return distinct or singleton values. Show before and after versions for UNIQUE. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的重复键清单]。按“返回不同值或只出现一次的值”判断去重函数是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my duplicate keys] for UNIQUE. Apply this definition — Return distinct or singleton values. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 不同值不等于只出现一次。

In the illustrated case — Distinct differs from singleton.

[↑ 87.09](#87-09) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-66"></a>

### 排序函数 · SORT

[87.09　筛选、去重与排序 · Filtering and sorting](project-87.md#s09)　·　`o18.66`

按指定列排序。<br>
Sort on a field.

![排序函数 · SORT](../06-编程与数据/18-表格分析/figures/18-66.png)

图例练习 · Illustration exercise<br>
Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 SORT 完成任务。按编号降序排整行，标出引用范围和预期结果。<br>
Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use SORT. Sort whole rows by descending ID. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“筛选、去重与排序”这一步，用一个小例子说明排序函数。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show SORT in a small example for filtering and sorting. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按指定列排序”用在[我的重复键清单]里。给出运用排序函数之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duplicate keys] — Sort on a field. Show before and after versions for SORT. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的重复键清单]。按“按指定列排序”判断排序函数是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my duplicate keys] for SORT. Apply this definition — Sort on a field. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 保持键值配对。

In the illustrated case — Preserves pairing.

[↑ 87.09](#87-09) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-67"></a>

### 按数组排序 · SORTBY

[87.09　筛选、去重与排序 · Filtering and sorting](project-87.md#s09)　·　`o18.67`

按对应数组排序。<br>
Sort using aligned keys.

![按数组排序 · SORTBY](../06-编程与数据/18-表格分析/figures/18-67.png)

图例练习 · Illustration exercise<br>
Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 SORTBY 完成任务。用编号给颜色排序，标出引用范围和预期结果。<br>
Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use SORTBY. Sort colors by ID. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“筛选、去重与排序”这一步，用一个小例子说明按数组排序。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show SORTBY in a small example for filtering and sorting. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按对应数组排序”用在[我的重复键清单]里。给出运用按数组排序之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duplicate keys] — Sort using aligned keys. Show before and after versions for SORTBY. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的重复键清单]。按“按对应数组排序”判断按数组排序是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my duplicate keys] for SORTBY. Apply this definition — Sort using aligned keys. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 不必输出排序键。

In the illustrated case — Sort keys may stay hidden.

[↑ 87.09](#87-09) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-68"></a>

### 选列 · CHOOSECOLS

[87.09　筛选、去重与排序 · Filtering and sorting](project-87.md#s09)　·　`o18.68`

按顺序提取列。<br>
Select and reorder columns.

![选列 · CHOOSECOLS](../06-编程与数据/18-表格分析/figures/18-68.png)

图例练习 · Illustration exercise<br>
Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 CHOOSECOLS 完成任务。先颜色后编号，标出引用范围和预期结果。<br>
Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use CHOOSECOLS. Put colors before IDs. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“筛选、去重与排序”这一步，用一个小例子说明选列。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show CHOOSECOLS in a small example for filtering and sorting. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按顺序提取列”用在[我的重复键清单]里。给出运用选列之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duplicate keys] — Select and reorder columns. Show before and after versions for CHOOSECOLS. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的重复键清单]。按“按顺序提取列”判断选列是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my duplicate keys] for CHOOSECOLS. Apply this definition — Select and reorder columns. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 不用改原表。

In the illustrated case — Leaves source intact.

[↑ 87.09](#87-09) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-69"></a>

### 取行 · TAKE

[87.09　筛选、去重与排序 · Filtering and sorting](project-87.md#s09)　·　`o18.69`

从一端取若干行列。<br>
Keep rows or columns from one end.

![取行 · TAKE](../06-编程与数据/18-表格分析/figures/18-69.png)

图例练习 · Illustration exercise<br>
Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 TAKE 完成任务。取最后两行，标出引用范围和预期结果。<br>
Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use TAKE. Take last two rows. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“筛选、去重与排序”这一步，用一个小例子说明取行。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show TAKE in a small example for filtering and sorting. Name a clue I can find in the result.

**中阶 · Intermediate**　把“从一端取若干行列”用在[我的重复键清单]里。给出运用取行之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duplicate keys] — Keep rows or columns from one end. Show before and after versions for TAKE. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的重复键清单]。按“从一端取若干行列”判断取行是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my duplicate keys] for TAKE. Apply this definition — Keep rows or columns from one end. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 明确起算方向。

In the illustrated case — Direction matters.

[↑ 87.09](#87-09) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-70"></a>

### 舍弃行列 · DROP

[87.09　筛选、去重与排序 · Filtering and sorting](project-87.md#s09)　·　`o18.70`

从一端跳过行列。<br>
Exclude edge rows or columns.

![舍弃行列 · DROP](../06-编程与数据/18-表格分析/figures/18-70.png)

图例练习 · Illustration exercise<br>
Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 DROP 完成任务。去掉第一行记录，标出引用范围和预期结果。<br>
Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use DROP. Skip first record. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“筛选、去重与排序”这一步，用一个小例子说明舍弃行列。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show DROP in a small example for filtering and sorting. Name a clue I can find in the result.

**中阶 · Intermediate**　把“从一端跳过行列”用在[我的重复键清单]里。给出运用舍弃行列之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duplicate keys] — Exclude edge rows or columns. Show before and after versions for DROP. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的重复键清单]。按“从一端跳过行列”判断舍弃行列是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my duplicate keys] for DROP. Apply this definition — Exclude edge rows or columns. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 避免误删源数据。

In the illustrated case — Non-destructive exclusion.

[↑ 87.09](#87-09) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="10-09"></a>

### 内容哈希 · Content hash

[87.09　筛选、去重与排序 · Filtering and sorting](project-87.md#s09)　·　`10.09`

根据文件内容计算的指纹，可用来筛出疑似副本。<br>
A digest of file contents that helps identify possible duplicates.

![内容哈希 · Content hash](figures/10-09.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“筛选、去重与排序”这一步，用一个小例子说明内容哈希。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show content hash in a small example for filtering and sorting. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出重复键清单，标出内容哈希的依据。原练习是“比较候选文件的指纹，合并前再逐字节核对”。写出迁移到筛选、去重与排序时必须改动的一个假设。

Use [my inputs] to produce this evidence — duplicate keys. Mark an example of content hash. Compare with the reference exercise “Compare file digests, then verify matching files byte for byte before merging”. Which assumption changes for filtering and sorting?

**高阶 · Advanced**　请以流程负责人的视角审查[我的重复键清单]。按“根据文件内容计算的指纹，可用来筛出疑似副本”判断内容哈希是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my duplicate keys] for content hash. Apply this definition — A digest of file contents that helps identify possible duplicates. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　同名文件可能内容完全不同。

Same filenames can hold entirely different content.

[↑ 87.09](#87-09) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="87-10"></a>

## 87.10　汇总与条件统计 · Aggregation

**本节交付 · Deliverable**　分部门汇总表 · team totals

[透视表 · Pivot table](#o18-31) · [求和 · SUM](#o18-33) · [均值 · AVERAGE](#o18-34) · [计数 · COUNT](#o18-35) · [非空计数 · COUNTA](#o18-36) · [空白计数 · COUNTBLANK](#o18-37) · [最大值 · MAX](#o18-38) · [最小值 · MIN](#o18-39) · [乘积求和 · SUMPRODUCT](#o18-49) · [条件计数 · COUNTIF](#o18-50) · [多条件计数 · COUNTIFS](#o18-51) · [条件求和 · SUMIF](#o18-52) · [多条件求和 · SUMIFS](#o18-53) · [条件平均 · AVERAGEIF](#o18-54) · [多条件平均 · AVERAGEIFS](#o18-55) · [条件最大值 · MAXIFS](#o18-56) · [条件最小值 · MINIFS](#o18-57) · [分类汇总 · SUBTOTAL](#o18-58)

<a id="o18-31"></a>

### 透视表 · Pivot table

[87.10　汇总与条件统计 · Aggregation](project-87.md#s10)　·　`o18.31`

按指定字段重排并汇总数据的表。<br>
A table regrouping and aggregating data by chosen fields.

![透视表 · Pivot table](../06-编程与数据/18-表格分析/figures/18-31.png)

图例练习 · Illustration exercise<br>
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。写透视表配置。组别放行、难度放列， 答对和作答分别求和后相除。<br>
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Specify a pivot layout. Put groups in rows and difficulty in columns and divide summed counts.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“汇总与条件统计”这一步，用一个小例子说明透视表。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show pivot table in a small example for aggregation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按指定字段重排并汇总数据的表”用在[我的分部门汇总表]里。给出运用透视表之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my team totals] — A table regrouping and aggregating data by chosen fields. Show before and after versions for pivot table. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的分部门汇总表]。按“按指定字段重排并汇总数据的表”判断透视表是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my team totals] for pivot table. Apply this definition — A table regrouping and aggregating data by chosen fields. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 直接平均明细比例会扭曲小组权重。

In the illustrated case — Averaging row rates can distort subgroup weights.

[↑ 87.10](#87-10) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-33"></a>

### 求和 · SUM

[87.10　汇总与条件统计 · Aggregation](project-87.md#s10)　·　`o18.33`

合计数值。<br>
Sum numeric values.

![求和 · SUM](../06-编程与数据/18-表格分析/figures/18-33.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 SUM 完成任务。求B合计，标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use SUM. Total B. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“汇总与条件统计”这一步，用一个小例子说明求和。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show SUM in a small example for aggregation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“合计数值”用在[我的分部门汇总表]里。给出运用求和之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my team totals] — Sum numeric values. Show before and after versions for SUM. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的分部门汇总表]。按“合计数值”判断求和是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my team totals] for SUM. Apply this definition — Sum numeric values. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 合计应为20，可据此排查范围是否漏掉最后一格。

In the illustrated case — A total of 20 helps catch a range that omitted the last cell.

[↑ 87.10](#87-10) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-34"></a>

### 均值 · AVERAGE

[87.10　汇总与条件统计 · Aggregation](project-87.md#s10)　·　`o18.34`

数值之和除数值个数。<br>
Mean of numeric cells.

![均值 · AVERAGE](../06-编程与数据/18-表格分析/figures/18-34.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 AVERAGE 完成任务。求B均值，标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use AVERAGE. Average B. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“汇总与条件统计”这一步，用一个小例子说明均值。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show AVERAGE in a small example for aggregation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“数值之和除数值个数”用在[我的分部门汇总表]里。给出运用均值之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my team totals] — Mean of numeric cells. Show before and after versions for AVERAGE. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的分部门汇总表]。按“数值之和除数值个数”判断均值是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my team totals] for AVERAGE. Apply this definition — Mean of numeric cells. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 空白和零分母不同。

In the illustrated case — Blanks and zeros affect counts differently.

[↑ 87.10](#87-10) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-35"></a>

### 计数 · COUNT

[87.10　汇总与条件统计 · Aggregation](project-87.md#s10)　·　`o18.35`

统计数值单元格。<br>
Count numeric cells.

![计数 · COUNT](../06-编程与数据/18-表格分析/figures/18-35.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 COUNT 完成任务。数C列数字，标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use COUNT. Count numeric C entries. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“汇总与条件统计”这一步，用一个小例子说明计数。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show COUNT in a small example for aggregation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“统计数值单元格”用在[我的分部门汇总表]里。给出运用计数之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my team totals] — Count numeric cells. Show before and after versions for COUNT. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的分部门汇总表]。按“统计数值单元格”判断计数是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my team totals] for COUNT. Apply this definition — Count numeric cells. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 零也计数。

In the illustrated case — Zeros count.

[↑ 87.10](#87-10) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-36"></a>

### 非空计数 · COUNTA

[87.10　汇总与条件统计 · Aggregation](project-87.md#s10)　·　`o18.36`

统计不为空的值。<br>
Count nonempty values.

![非空计数 · COUNTA](../06-编程与数据/18-表格分析/figures/18-36.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 COUNTA 完成任务。比较B列清空前后， 标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use COUNTA. Compare B before clearing. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“汇总与条件统计”这一步，用一个小例子说明非空计数。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show COUNTA in a small example for aggregation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“统计不为空的值”用在[我的分部门汇总表]里。给出运用非空计数之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my team totals] — Count nonempty values. Show before and after versions for COUNTA. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的分部门汇总表]。按“统计不为空的值”判断非空计数是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my team totals] for COUNTA. Apply this definition — Count nonempty values. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 空串公式也会计入。

In the illustrated case — Empty-string formulas count.

[↑ 87.10](#87-10) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-37"></a>

### 空白计数 · COUNTBLANK

[87.10　汇总与条件统计 · Aggregation](project-87.md#s10)　·　`o18.37`

计空格子及空串结果。<br>
Count blanks and empty-string results.

![空白计数 · COUNTBLANK](../06-编程与数据/18-表格分析/figures/18-37.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 COUNTBLANK 完成任务。查B缺口， 标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use COUNTBLANK. Check B gaps. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“汇总与条件统计”这一步，用一个小例子说明空白计数。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show COUNTBLANK in a small example for aggregation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“计空格子及空串结果”用在[我的分部门汇总表]里。给出运用空白计数之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my team totals] — Count blanks and empty-string results. Show before and after versions for COUNTBLANK. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的分部门汇总表]。按“计空格子及空串结果”判断空白计数是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my team totals] for COUNTBLANK. Apply this definition — Count blanks and empty-string results. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 区别零和缺失。

In the illustrated case — Distinguishes zero from missing.

[↑ 87.10](#87-10) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-38"></a>

### 最大值 · MAX

[87.10　汇总与条件统计 · Aggregation](project-87.md#s10)　·　`o18.38`

最大数字。<br>
Largest value.

![最大值 · MAX](../06-编程与数据/18-表格分析/figures/18-38.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 MAX 完成任务。找B峰值，标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use MAX. Find peak B. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“汇总与条件统计”这一步，用一个小例子说明最大值。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show MAX in a small example for aggregation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“最大数字”用在[我的分部门汇总表]里。给出运用最大值之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my team totals] — Largest value. Show before and after versions for MAX. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的分部门汇总表]。按“最大数字”判断最大值是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my team totals] for MAX. Apply this definition — Largest value. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 检视极端值。

In the illustrated case — Identifies extremes.

[↑ 87.10](#87-10) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-39"></a>

### 最小值 · MIN

[87.10　汇总与条件统计 · Aggregation](project-87.md#s10)　·　`o18.39`

最小数字。<br>
Smallest value.

![最小值 · MIN](../06-编程与数据/18-表格分析/figures/18-39.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 MIN 完成任务。找C最低，标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use MIN. Find minimum C. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“汇总与条件统计”这一步，用一个小例子说明最小值。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show MIN in a small example for aggregation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“最小数字”用在[我的分部门汇总表]里。给出运用最小值之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my team totals] — Smallest value. Show before and after versions for MIN. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的分部门汇总表]。按“最小数字”判断最小值是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my team totals] for MIN. Apply this definition — Smallest value. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 零是有效记录。

In the illustrated case — Zero is valid.

[↑ 87.10](#87-10) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-49"></a>

### 乘积求和 · SUMPRODUCT

[87.10　汇总与条件统计 · Aggregation](project-87.md#s10)　·　`o18.49`

对应相乘再求和。<br>
Sum paired products.

![乘积求和 · SUMPRODUCT](../06-编程与数据/18-表格分析/figures/18-49.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 SUMPRODUCT 完成任务。算B乘C总和， 标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use SUMPRODUCT. Total B times C. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“汇总与条件统计”这一步，用一个小例子说明乘积求和。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show SUMPRODUCT in a small example for aggregation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“对应相乘再求和”用在[我的分部门汇总表]里。给出运用乘积求和之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my team totals] — Sum paired products. Show before and after versions for SUMPRODUCT. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的分部门汇总表]。按“对应相乘再求和”判断乘积求和是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my team totals] for SUMPRODUCT. Apply this definition — Sum paired products. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 权重必须逐行对应。

In the illustrated case — Weights must align.

[↑ 87.10](#87-10) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-50"></a>

### 条件计数 · COUNTIF

[87.10　汇总与条件统计 · Aggregation](project-87.md#s10)　·　`o18.50`

按一项条件数格子。<br>
Count matches to one test.

![条件计数 · COUNTIF](../06-编程与数据/18-表格分析/figures/18-50.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 COUNTIF 完成任务。数B大于3，标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use COUNTIF. Count B above three. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“汇总与条件统计”这一步，用一个小例子说明条件计数。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show COUNTIF in a small example for aggregation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按一项条件数格子”用在[我的分部门汇总表]里。给出运用条件计数之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my team totals] — Count matches to one test. Show before and after versions for COUNTIF. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的分部门汇总表]。按“按一项条件数格子”判断条件计数是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my team totals] for COUNTIF. Apply this definition — Count matches to one test. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 严格大于排除3。

In the illustrated case — Strict comparison excludes three.

[↑ 87.10](#87-10) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-51"></a>

### 多条件计数 · COUNTIFS

[87.10　汇总与条件统计 · Aggregation](project-87.md#s10)　·　`o18.51`

同时满足条件的行数。<br>
Count rows meeting all tests.

![多条件计数 · COUNTIFS](../06-编程与数据/18-表格分析/figures/18-51.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 COUNTIFS 完成任务。数B至少3且C大于0， 标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use COUNTIFS. Count B at least three with positive C. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“汇总与条件统计”这一步，用一个小例子说明多条件计数。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show COUNTIFS in a small example for aggregation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“同时满足条件的行数”用在[我的分部门汇总表]里。给出运用多条件计数之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my team totals] — Count rows meeting all tests. Show before and after versions for COUNTIFS. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的分部门汇总表]。按“同时满足条件的行数”判断多条件计数是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my team totals] for COUNTIFS. Apply this definition — Count rows meeting all tests. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 条件按同行相交。

In the illustrated case — Criteria intersect by row.

[↑ 87.10](#87-10) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-52"></a>

### 条件求和 · SUMIF

[87.10　汇总与条件统计 · Aggregation](project-87.md#s10)　·　`o18.52`

合计符合条件的行。<br>
Sum rows passing one test.

![条件求和 · SUMIF](../06-编程与数据/18-表格分析/figures/18-52.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 SUMIF 完成任务。合计C为1的B，标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use SUMIF. Sum B where C equals one. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“汇总与条件统计”这一步，用一个小例子说明条件求和。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show SUMIF in a small example for aggregation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“合计符合条件的行”用在[我的分部门汇总表]里。给出运用条件求和之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my team totals] — Sum rows passing one test. Show before and after versions for SUMIF. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的分部门汇总表]。按“合计符合条件的行”判断条件求和是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my team totals] for SUMIF. Apply this definition — Sum rows passing one test. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 筛选列和合计列有别。

In the illustrated case — Filter and sum columns differ.

[↑ 87.10](#87-10) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-53"></a>

### 多条件求和 · SUMIFS

[87.10　汇总与条件统计 · Aggregation](project-87.md#s10)　·　`o18.53`

按多项条件合计。<br>
Conditional sum across tests.

![多条件求和 · SUMIFS](../06-编程与数据/18-表格分析/figures/18-53.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 SUMIFS 完成任务。合计C正且B不小于3的B， 标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use SUMIFS. Sum B for positive C and B at least three. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“汇总与条件统计”这一步，用一个小例子说明多条件求和。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show SUMIFS in a small example for aggregation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按多项条件合计”用在[我的分部门汇总表]里。给出运用多条件求和之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my team totals] — Conditional sum across tests. Show before and after versions for SUMIFS. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的分部门汇总表]。按“按多项条件合计”判断多条件求和是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my team totals] for SUMIFS. Apply this definition — Conditional sum across tests. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 先写合计范围。

In the illustrated case — Sum range comes first.

[↑ 87.10](#87-10) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-54"></a>

### 条件平均 · AVERAGEIF

[87.10　汇总与条件统计 · Aggregation](project-87.md#s10)　·　`o18.54`

匹配项的均值。<br>
Mean of matching rows.

![条件平均 · AVERAGEIF](../06-编程与数据/18-表格分析/figures/18-54.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 AVERAGEIF 完成任务。求C为1的B均值， 标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use AVERAGEIF. Average B where C equals one. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“汇总与条件统计”这一步，用一个小例子说明条件平均。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show AVERAGEIF in a small example for aggregation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“匹配项的均值”用在[我的分部门汇总表]里。给出运用条件平均之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my team totals] — Mean of matching rows. Show before and after versions for AVERAGEIF. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的分部门汇总表]。按“匹配项的均值”判断条件平均是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my team totals] for AVERAGEIF. Apply this definition — Mean of matching rows. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 分母仅匹配数字。

In the illustrated case — Only matching numbers count.

[↑ 87.10](#87-10) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-55"></a>

### 多条件平均 · AVERAGEIFS

[87.10　汇总与条件统计 · Aggregation](project-87.md#s10)　·　`o18.55`

按多条件求均值。<br>
Mean across multiple tests.

![多条件平均 · AVERAGEIFS](../06-编程与数据/18-表格分析/figures/18-55.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 AVERAGEIFS 完成任务。求C为1且B大于2的B均值， 标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use AVERAGEIFS. Average B for C one and B above two. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“汇总与条件统计”这一步，用一个小例子说明多条件平均。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show AVERAGEIFS in a small example for aggregation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按多条件求均值”用在[我的分部门汇总表]里。给出运用多条件平均之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my team totals] — Mean across multiple tests. Show before and after versions for AVERAGEIFS. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的分部门汇总表]。按“按多条件求均值”判断多条件平均是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my team totals] for AVERAGEIFS. Apply this definition — Mean across multiple tests. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 无匹配要提示。

In the illustrated case — No matches require handling.

[↑ 87.10](#87-10) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-56"></a>

### 条件最大值 · MAXIFS

[87.10　汇总与条件统计 · Aggregation](project-87.md#s10)　·　`o18.56`

匹配项最大数字。<br>
Maximum across matching rows.

![条件最大值 · MAXIFS](../06-编程与数据/18-表格分析/figures/18-56.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 MAXIFS 完成任务。求C为1的最大B， 标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use MAXIFS. Find peak B for C one. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“汇总与条件统计”这一步，用一个小例子说明条件最大值。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show MAXIFS in a small example for aggregation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“匹配项最大数字”用在[我的分部门汇总表]里。给出运用条件最大值之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my team totals] — Maximum across matching rows. Show before and after versions for MAXIFS. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的分部门汇总表]。按“匹配项最大数字”判断条件最大值是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my team totals] for MAXIFS. Apply this definition — Maximum across matching rows. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 先核实匹配数。

In the illustrated case — Check match count first.

[↑ 87.10](#87-10) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-57"></a>

### 条件最小值 · MINIFS

[87.10　汇总与条件统计 · Aggregation](project-87.md#s10)　·　`o18.57`

匹配项最小数字。<br>
Minimum across matching rows.

![条件最小值 · MINIFS](../06-编程与数据/18-表格分析/figures/18-57.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 MINIFS 完成任务。求C为1的最小B， 标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use MINIFS. Find lowest B for C one. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“汇总与条件统计”这一步，用一个小例子说明条件最小值。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show MINIFS in a small example for aggregation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“匹配项最小数字”用在[我的分部门汇总表]里。给出运用条件最小值之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my team totals] — Minimum across matching rows. Show before and after versions for MINIFS. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的分部门汇总表]。按“匹配项最小数字”判断条件最小值是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my team totals] for MINIFS. Apply this definition — Minimum across matching rows. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 无匹配的零易误读。

In the illustrated case — Zero can mask no matches.

[↑ 87.10](#87-10) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-58"></a>

### 分类汇总 · SUBTOTAL

[87.10　汇总与条件统计 · Aggregation](project-87.md#s10)　·　`o18.58`

按指定算法汇总可见记录。<br>
Summarize filtered records.

![分类汇总 · SUBTOTAL](../06-编程与数据/18-表格分析/figures/18-58.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 SUBTOTAL 完成任务。筛C为1后用109求和B， 标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use SUBTOTAL. Filter C to one and total B using 109. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“汇总与条件统计”这一步，用一个小例子说明分类汇总。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show SUBTOTAL in a small example for aggregation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按指定算法汇总可见记录”用在[我的分部门汇总表]里。给出运用分类汇总之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my team totals] — Summarize filtered records. Show before and after versions for SUBTOTAL. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的分部门汇总表]。按“按指定算法汇总可见记录”判断分类汇总是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my team totals] for SUBTOTAL. Apply this definition — Summarize filtered records. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 忽略筛除和手动隐藏行。

In the illustrated case — Excludes filtered and manually hidden rows.

[↑ 87.10](#87-10) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="87-11"></a>

## 87.11　格式、公式和引用 · Formula design

**本节交付 · Deliverable**　复算工作表 · check sheet

[数字格式化 · TEXT](#o18-89) · [四舍五入 · ROUND](#o18-90) · [向外舍入 · ROUNDUP](#o18-91) · [向内舍入 · ROUNDDOWN](#o18-92) · [条件判断 · IF](#o18-93) · [多分支判断 · IFS](#o18-94) · [逻辑与 · AND](#o18-95) · [逻辑或 · OR](#o18-96) · [错误处理 · IFERROR](#o18-97) · [局部命名 · LET](#o18-98) · [自定义函数 · LAMBDA](#o18-99) · [相对引用 · Relative reference](#o18-109) · [绝对引用 · Absolute reference](#o18-110) · [混合引用 · Mixed reference](#o18-111)

<a id="o18-89"></a>

### 数字格式化 · TEXT

[87.11　格式、公式和引用 · Formula design](project-87.md#s11)　·　`o18.89`

按格式输出字符串。<br>
Format a number as text.

![数字格式化 · TEXT](../06-编程与数据/18-表格分析/figures/18-89.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 TEXT 完成任务。把B2显示两位小数， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use TEXT. Show B2 to two decimals. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“格式、公式和引用”这一步，用一个小例子说明数字格式化。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show TEXT in a small example for formula design. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按格式输出字符串”用在[我的复算工作表]里。给出运用数字格式化之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my check sheet] — Format a number as text. Show before and after versions for TEXT. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的复算工作表]。按“按格式输出字符串”判断数字格式化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my check sheet] for TEXT. Apply this definition — Format a number as text. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 结果变成文本。

In the illustrated case — Output type changes.

[↑ 87.11](#87-11) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-90"></a>

### 四舍五入 · ROUND

[87.11　格式、公式和引用 · Formula design](project-87.md#s11)　·　`o18.90`

按指定位数舍入。<br>
Round to chosen digits.

![四舍五入 · ROUND](../06-编程与数据/18-表格分析/figures/18-90.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 ROUND 完成任务。B2保留两位， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use ROUND. Round B2 to hundredths. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“格式、公式和引用”这一步，用一个小例子说明四舍五入。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show ROUND in a small example for formula design. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按指定位数舍入”用在[我的复算工作表]里。给出运用四舍五入之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my check sheet] — Round to chosen digits. Show before and after versions for ROUND. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的复算工作表]。按“按指定位数舍入”判断四舍五入是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my check sheet] for ROUND. Apply this definition — Round to chosen digits. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 改变计算值。

In the illustrated case — Changes numeric result.

[↑ 87.11](#87-11) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-91"></a>

### 向外舍入 · ROUNDUP

[87.11　格式、公式和引用 · Formula design](project-87.md#s11)　·　`o18.91`

远离零舍入。<br>
Round away from zero.

![向外舍入 · ROUNDUP](../06-编程与数据/18-表格分析/figures/18-91.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 ROUNDUP 完成任务。比较正负B2， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use ROUNDUP. Compare B2 and its negative. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“格式、公式和引用”这一步，用一个小例子说明向外舍入。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show ROUNDUP in a small example for formula design. Name a clue I can find in the result.

**中阶 · Intermediate**　把“远离零舍入”用在[我的复算工作表]里。给出运用向外舍入之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my check sheet] — Round away from zero. Show before and after versions for ROUNDUP. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的复算工作表]。按“远离零舍入”判断向外舍入是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my check sheet] for ROUNDUP. Apply this definition — Round away from zero. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 负数绝对值增大。

In the illustrated case — Negative magnitude grows.

[↑ 87.11](#87-11) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-92"></a>

### 向内舍入 · ROUNDDOWN

[87.11　格式、公式和引用 · Formula design](project-87.md#s11)　·　`o18.92`

朝零舍入。<br>
Round toward zero.

![向内舍入 · ROUNDDOWN](../06-编程与数据/18-表格分析/figures/18-92.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 ROUNDDOWN 完成任务。比较负数截断， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use ROUNDDOWN. Test truncating negatives. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“格式、公式和引用”这一步，用一个小例子说明向内舍入。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show ROUNDDOWN in a small example for formula design. Name a clue I can find in the result.

**中阶 · Intermediate**　把“朝零舍入”用在[我的复算工作表]里。给出运用向内舍入之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my check sheet] — Round toward zero. Show before and after versions for ROUNDDOWN. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的复算工作表]。按“朝零舍入”判断向内舍入是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my check sheet] for ROUNDDOWN. Apply this definition — Round toward zero. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 与向下取整有别。

In the illustrated case — Differs from floor.

[↑ 87.11](#87-11) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-93"></a>

### 条件判断 · IF

[87.11　格式、公式和引用 · Formula design](project-87.md#s11)　·　`o18.93`

按真假分支。<br>
Choose by a condition.

![条件判断 · IF](../06-编程与数据/18-表格分析/figures/18-93.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 IF 完成任务。B2超过3时标记， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use IF. Flag B2 above three. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“格式、公式和引用”这一步，用一个小例子说明条件判断。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show IF in a small example for formula design. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按真假分支”用在[我的复算工作表]里。给出运用条件判断之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my check sheet] — Choose by a condition. Show before and after versions for IF. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的复算工作表]。按“按真假分支”判断条件判断是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my check sheet] for IF. Apply this definition — Choose by a condition. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 边界需明确。

In the illustrated case — Threshold inclusion matters.

[↑ 87.11](#87-11) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-94"></a>

### 多分支判断 · IFS

[87.11　格式、公式和引用 · Formula design](project-87.md#s11)　·　`o18.94`

返回首个真条件的结果。<br>
Use first true condition.

![多分支判断 · IFS](../06-编程与数据/18-表格分析/figures/18-94.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 IFS 完成任务。先测大于4再测大于3， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use IFS. Test above four before three. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“格式、公式和引用”这一步，用一个小例子说明多分支判断。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show IFS in a small example for formula design. Name a clue I can find in the result.

**中阶 · Intermediate**　把“返回首个真条件的结果”用在[我的复算工作表]里。给出运用多分支判断之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my check sheet] — Use first true condition. Show before and after versions for IFS. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的复算工作表]。按“返回首个真条件的结果”判断多分支判断是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my check sheet] for IFS. Apply this definition — Use first true condition. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 顺序影响命中。

In the illustrated case — Order controls match.

[↑ 87.11](#87-11) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-95"></a>

### 逻辑与 · AND

[87.11　格式、公式和引用 · Formula design](project-87.md#s11)　·　`o18.95`

所有条件均成立。<br>
All tests true.

![逻辑与 · AND](../06-编程与数据/18-表格分析/figures/18-95.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 AND 完成任务。要求A非空且B正， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use AND. Require A present and B positive. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“格式、公式和引用”这一步，用一个小例子说明逻辑与。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show AND in a small example for formula design. Name a clue I can find in the result.

**中阶 · Intermediate**　把“所有条件均成立”用在[我的复算工作表]里。给出运用逻辑与之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my check sheet] — All tests true. Show before and after versions for AND. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的复算工作表]。按“所有条件均成立”判断逻辑与是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my check sheet] for AND. Apply this definition — All tests true. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 同时约束。

In the illustrated case — Enforces both.

[↑ 87.11](#87-11) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-96"></a>

### 逻辑或 · OR

[87.11　格式、公式和引用 · Formula design](project-87.md#s11)　·　`o18.96`

至少一个条件成立。<br>
Any test true.

![逻辑或 · OR](../06-编程与数据/18-表格分析/figures/18-96.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 OR 完成任务。任一缺失就提示， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use OR. Flag either missing. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“格式、公式和引用”这一步，用一个小例子说明逻辑或。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show OR in a small example for formula design. Name a clue I can find in the result.

**中阶 · Intermediate**　把“至少一个条件成立”用在[我的复算工作表]里。给出运用逻辑或之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my check sheet] — Any test true. Show before and after versions for OR. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的复算工作表]。按“至少一个条件成立”判断逻辑或是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my check sheet] for OR. Apply this definition — Any test true. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 避免漏掉单项。

In the illustrated case — Catches partial gaps.

[↑ 87.11](#87-11) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-97"></a>

### 错误处理 · IFERROR

[87.11　格式、公式和引用 · Formula design](project-87.md#s11)　·　`o18.97`

公式错误时给替代结果。<br>
Fallback on formula error.

![错误处理 · IFERROR](../06-编程与数据/18-表格分析/figures/18-97.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 IFERROR 完成任务。区分错误和合法零， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use IFERROR. Separate errors from valid zero. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“格式、公式和引用”这一步，用一个小例子说明错误处理。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show IFERROR in a small example for formula design. Name a clue I can find in the result.

**中阶 · Intermediate**　把“公式错误时给替代结果”用在[我的复算工作表]里。给出运用错误处理之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my check sheet] — Fallback on formula error. Show before and after versions for IFERROR. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的复算工作表]。按“公式错误时给替代结果”判断错误处理是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my check sheet] for IFERROR. Apply this definition — Fallback on formula error. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 全吞错误会掩盖缺陷。

In the illustrated case — Broad fallback masks bugs.

[↑ 87.11](#87-11) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-98"></a>

### 局部命名 · LET

[87.11　格式、公式和引用 · Formula design](project-87.md#s11)　·　`o18.98`

命名公式中间值。<br>
Name intermediate results.

![局部命名 · LET](../06-编程与数据/18-表格分析/figures/18-98.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 LET 完成任务。只清洗一次再复用， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use LET. Reuse cleaned value. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“格式、公式和引用”这一步，用一个小例子说明局部命名。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show LET in a small example for formula design. Name a clue I can find in the result.

**中阶 · Intermediate**　把“命名公式中间值”用在[我的复算工作表]里。给出运用局部命名之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my check sheet] — Name intermediate results. Show before and after versions for LET. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的复算工作表]。按“命名公式中间值”判断局部命名是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my check sheet] for LET. Apply this definition — Name intermediate results. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 便于检查步骤。

In the illustrated case — Makes steps auditable.

[↑ 87.11](#87-11) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-99"></a>

### 自定义函数 · LAMBDA

[87.11　格式、公式和引用 · Formula design](project-87.md#s11)　·　`o18.99`

把公式封成有参数的函数。<br>
Parameterized reusable formula.

![自定义函数 · LAMBDA](../06-编程与数据/18-表格分析/figures/18-99.png)

图例练习 · Illustration exercise<br>
Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 LAMBDA 完成任务。封装提取后三位， 标出引用范围和预期结果。<br>
Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use LAMBDA. Wrap suffix extraction. Show the cell references and expected result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“格式、公式和引用”这一步，用一个小例子说明自定义函数。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show LAMBDA in a small example for formula design. Name a clue I can find in the result.

**中阶 · Intermediate**　把“把公式封成有参数的函数”用在[我的复算工作表]里。给出运用自定义函数之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my check sheet] — Parameterized reusable formula. Show before and after versions for LAMBDA. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的复算工作表]。按“把公式封成有参数的函数”判断自定义函数是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my check sheet] for LAMBDA. Apply this definition — Parameterized reusable formula. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 统一多处规则。

In the illustrated case — Centralizes repeated rules.

[↑ 87.11](#87-11) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-109"></a>

### 相对引用 · Relative reference

[87.11　格式、公式和引用 · Formula design](project-87.md#s11)　·　`o18.109`

复制后地址随位置变化。<br>
References shift when copied.

![相对引用 · Relative reference](../06-编程与数据/18-表格分析/figures/18-109.png)

图例练习 · Illustration exercise<br>
Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。围绕「Relative reference」， 向下复制日期公式。展示关键一步和预期结果。<br>
Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Focus on “Relative reference”. Fill date formula down. Show the key step and its result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“格式、公式和引用”这一步，用一个小例子说明相对引用。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show relative reference in a small example for formula design. Name a clue I can find in the result.

**中阶 · Intermediate**　把“复制后地址随位置变化”用在[我的复算工作表]里。给出运用相对引用之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my check sheet] — References shift when copied. Show before and after versions for relative reference. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的复算工作表]。按“复制后地址随位置变化”判断相对引用是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my check sheet] for relative reference. Apply this definition — References shift when copied. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 逐行引用不同日期。

In the illustrated case — Rows need separate dates.

[↑ 87.11](#87-11) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-110"></a>

### 绝对引用 · Absolute reference

[87.11　格式、公式和引用 · Formula design](project-87.md#s11)　·　`o18.110`

行列均锁定。<br>
Fixed row and column.

![绝对引用 · Absolute reference](../06-编程与数据/18-表格分析/figures/18-110.png)

图例练习 · Illustration exercise<br>
Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。围绕「Absolute reference」， 固定每日件数E1。展示关键一步和预期结果。<br>
Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Focus on “Absolute reference”. Lock daily rate E1. Show the key step and its result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“格式、公式和引用”这一步，用一个小例子说明绝对引用。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show absolute reference in a small example for formula design. Name a clue I can find in the result.

**中阶 · Intermediate**　把“行列均锁定”用在[我的复算工作表]里。给出运用绝对引用之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my check sheet] — Fixed row and column. Show before and after versions for absolute reference. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的复算工作表]。按“行列均锁定”判断绝对引用是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my check sheet] for absolute reference. Apply this definition — Fixed row and column. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 复制仍用同一参数。

In the illustrated case — Copies share one input.

[↑ 87.11](#87-11) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-111"></a>

### 混合引用 · Mixed reference

[87.11　格式、公式和引用 · Formula design](project-87.md#s11)　·　`o18.111`

只锁行或列。<br>
Fix one coordinate.

![混合引用 · Mixed reference](../06-编程与数据/18-表格分析/figures/18-111.png)

图例练习 · Illustration exercise<br>
Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。围绕「Mixed reference」， 让截止日沿列变化，起始日沿行变化。展示关键一步和预期结果。<br>
Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Focus on “Mixed reference”. Vary end dates across columns and start dates down rows. Show the key step and its result.

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“格式、公式和引用”这一步，用一个小例子说明混合引用。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show mixed reference in a small example for formula design. Name a clue I can find in the result.

**中阶 · Intermediate**　把“只锁行或列”用在[我的复算工作表]里。给出运用混合引用之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my check sheet] — Fix one coordinate. Show before and after versions for mixed reference. Mark one change and explain how to check it.

**高阶 · Advanced**　请以流程负责人的视角审查[我的复算工作表]。按“只锁行或列”判断混合引用是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my check sheet] for mixed reference. Apply this definition — Fix one coordinate. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 横竖复制需要不同锁定。

In the illustrated case — Each direction needs a different lock.

[↑ 87.11](#87-11) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="87-12"></a>

## 87.12　自动执行 · Execution

**本节交付 · Deliverable**　单批运行轨迹 · batch trace

[宏录制回放 · Macro replay](#06-16) · [队列 · Queue](#11-03) · [批处理 · Batch processing](#x11-3a) · [实时处理 · Real-time processing](#x11-3b) · [检查点 · Checkpoint](#11-08)

<a id="06-16"></a>

### 宏录制回放 · Macro replay

[87.12　自动执行 · Execution](project-87.md#s12)　·　`06.16`

把手动操作序列存为可重复执行的指令。<br>
Storing manual action sequences as repeatable commands.

![宏录制回放 · Macro replay](figures/06-16.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“自动执行”这一步，用一个小例子说明宏录制回放。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show macro replay in a small example for execution. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出单批运行轨迹，标出宏录制回放的依据。原练习是“在练习副本中记录排序和筛选步骤，检查范围是否覆盖新增行”。写出迁移到自动执行时必须改动的一个假设。

Use [my inputs] to produce this evidence — batch trace. Mark an example of macro replay. Compare with the reference exercise “Record sorting and filtering in a practice copy and verify that new rows are included”. Which assumption changes for execution?

**高阶 · Advanced**　请以流程负责人的视角审查[我的单批运行轨迹]。按“把手动操作序列存为可重复执行的指令”判断宏录制回放是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my batch trace] for macro replay. Apply this definition — Storing manual action sequences as repeatable commands. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　每次手工操作不一致导致汇总数字对不上。

Inconsistent manual steps produce mismatched totals.

[↑ 87.12](#87-12) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-03"></a>

### 队列 · Queue

[87.12　自动执行 · Execution](project-87.md#s12)　·　`11.03`

按先后顺序排队等待处理的请求列表。<br>
An ordered list of requests waiting to be processed.

![队列 · Queue](figures/11-03.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“自动执行”这一步，用一个小例子说明队列。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show queue in a small example for execution. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出单批运行轨迹，标出队列的依据。原练习是“把导出报表任务放进夜间批处理队列”。写出迁移到自动执行时必须改动的一个假设。

Use [my inputs] to produce this evidence — batch trace. Mark an example of queue. Compare with the reference exercise “Put report export jobs into the overnight batch queue”. Which assumption changes for execution?

**高阶 · Advanced**　请以流程负责人的视角审查[我的单批运行轨迹]。按“按先后顺序排队等待处理的请求列表”判断队列是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my batch trace] for queue. Apply this definition — An ordered list of requests waiting to be processed. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直接并发跑大批任务会挤占在线服务的资源。

Running bulk jobs concurrently starves online services of resources.

[↑ 87.12](#87-12) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-3a"></a>

### 批处理 · Batch processing

[87.12　自动执行 · Execution](project-87.md#s12)　·　`x11-3a`

一次集中处理大量同类数据。<br>
Processes many similar items together at once.

![批处理 · Batch processing](figures/x11-3a.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。以自动执行为例，用两句话对比“批处理 / 实时处理”。哪一处体现批处理？

Consolidate reports into draft email. Contrast “Batch processing / Real-time processing” in execution in two sentences. Point to batch processing.

**中阶 · Intermediate**　为自动执行做一份单批运行轨迹。把[我的材料]按“批处理 / 实时处理”分列，标出需要同时考虑两者的地方。

Produce this evidence for execution — batch trace. Sort [my material] under “Batch processing / Real-time processing”. Flag a decision that needs both.

**高阶 · Advanced**　作为流程负责人复核[我的单批运行轨迹]。如果把“批处理 / 实时处理”混用，哪项判断会变？用一个边界例、一项可观察证据解释批处理的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my batch trace]. Which decision changes if “Batch processing / Real-time processing” are confused? Give a borderline case, an observable test for batch processing and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　批处理 / 实时处理。批次大小会影响等待时间和处理开销。

Batch processing / Real-time processing. Batch size affects waiting time and overhead.

[↑ 87.12](#87-12) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-3b"></a>

### 实时处理 · Real-time processing

[87.12　自动执行 · Execution](project-87.md#s12)　·　`x11-3b`

来一条立刻处理一条。<br>
Handles each item immediately as it arrives.

![实时处理 · Real-time processing](figures/x11-3b.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。以自动执行为例，用两句话对比“实时处理 / 批处理”。哪一处体现实时处理？

Consolidate reports into draft email. Contrast “Real-time processing / Batch processing” in execution in two sentences. Point to real-time processing.

**中阶 · Intermediate**　为自动执行做一份单批运行轨迹。把[我的材料]按“实时处理 / 批处理”分列，标出需要同时考虑两者的地方。

Produce this evidence for execution — batch trace. Sort [my material] under “Real-time processing / Batch processing”. Flag a decision that needs both.

**高阶 · Advanced**　作为流程负责人复核[我的单批运行轨迹]。如果把“实时处理 / 批处理”混用，哪项判断会变？用一个边界例、一项可观察证据解释实时处理的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my batch trace]. Which decision changes if “Real-time processing / Batch processing” are confused? Give a borderline case, an observable test for real-time processing and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　实时处理 / 批处理。批次大小会影响等待时间和处理开销。

Real-time processing / Batch processing. Batch size affects waiting time and overhead.

[↑ 87.12](#87-12) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-08"></a>

### 检查点 · Checkpoint

[87.12　自动执行 · Execution](project-87.md#s12)　·　`11.08`

记录流程已完成的步骤以便中断后恢复。<br>
A record of completed steps so a run can resume after interruption.

![检查点 · Checkpoint](figures/11-08.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“自动执行”这一步，用一个小例子说明检查点。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show checkpoint in a small example for execution. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出单批运行轨迹，标出检查点的依据。原练习是“每步完成后把状态写入持久化存储”。写出迁移到自动执行时必须改动的一个假设。

Use [my inputs] to produce this evidence — batch trace. Mark an example of checkpoint. Compare with the reference exercise “Write state to durable storage after each step completes”. Which assumption changes for execution?

**高阶 · Advanced**　请以流程负责人的视角审查[我的单批运行轨迹]。按“记录流程已完成的步骤以便中断后恢复”判断检查点是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my batch trace] for checkpoint. Apply this definition — A record of completed steps so a run can resume after interruption. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　中途失败后从头重跑会重复执行副作用操作。

Re-running from scratch after failure repeats side-effectful operations.

[↑ 87.12](#87-12) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="87-13"></a>

## 87.13　模板与批量生成 · Template merge

**本节交付 · Deliverable**　两封合并样信 · merged drafts

[文档合并 · Mail merge](#t87-02) · [版本标记 · Version tag](#03-15)

<a id="t87-02"></a>

### 文档合并 · Mail merge

[87.13　模板与批量生成 · Template merge](project-87.md#s13)　·　`T87.02`

用多条记录分别填充同一文档模板。<br>
Populate one template from separate records.

![文档合并 · Mail merge](figures/px-87-02.png)

模板 → 两条记录 → 两份信 · Draft → 2 rows → 2 letters

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。用“模板 → 两条记录 → 两份信”演示文档合并，让我指出在哪一步可以看出效果。

Consolidate reports into draft email. Show mail merge with “Draft → 2 rows → 2 letters”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对模板与批量生成，把“模板 → 两条记录 → 两份信”换成[我的材料]里的例子。保留文档合并的关键关系，做出两封合并样信并标一处可能失败的地方。

For template merge, adapt “Draft → 2 rows → 2 letters” to [my material]. Show how mail merge works in the new case. Produce this evidence — merged drafts. Mark one possible failure.

**高阶 · Advanced**　作为流程负责人，审查[我的两封合并样信]中的文档合并。已知“逐份复核收件人与附件匹配”。将两名收件人与各自附件逐一配对。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a workflow lead, review mail merge in [my merged drafts]. Use this criterion — Check recipient and attachment per draft. Match each recipient to the intended attachment. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　逐份复核收件人与附件匹配。

Check recipient and attachment per draft.

[↑ 87.13](#87-13) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

<a id="03-15"></a>

### 版本标记 · Version tag

[87.13　模板与批量生成 · Template merge](project-87.md#s13)　·　`03.15`

文档修改处标注的变更标识。<br>
A marker showing what changed in a document.

![版本标记 · Version tag](figures/03-15.png)

**初阶 · Beginner**　自动汇总部门月报并生成待审邮件。在“模板与批量生成”这一步，用一个小例子说明版本标记。指出我能在成品中找到的线索。

Consolidate reports into draft email. Show version tag in a small example for template merge. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出两封合并样信，标出版本标记的依据。原练习是“每次改动在行尾加上作者和日期”。写出迁移到模板与批量生成时必须改动的一个假设。

Use [my inputs] to produce this evidence — merged drafts. Mark an example of version tag. Compare with the reference exercise “Add author and date at the end of every edit”. Which assumption changes for template merge?

**高阶 · Advanced**　请以流程负责人的视角审查[我的两封合并样信]。按“文档修改处标注的变更标识”判断版本标记是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a workflow lead, review [my merged drafts] for version tag. Apply this definition — A marker showing what changed in a document. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有版本标记就无法追溯谁改了什么。

Without version tags nobody can trace who changed what.

[↑ 87.13](#87-13) · [项目 · Project](project-87.md) · [总目录 · All studios](PROJECTS.md)

[87　自动化办公系统 · Office automation](project-87.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p87)

[87.01–87.13](cards-87-1.md) · [87.14–87.19](cards-87-2.md)
