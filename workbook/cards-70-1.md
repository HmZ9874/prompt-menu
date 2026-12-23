# 70　企业数字化系统 · Enterprise systems　·　1/1

[70　企业数字化系统 · Enterprise systems](project-70.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p70)

**图解分册 · Illustrated volumes**　[70.01–70.17](cards-70-1.md)

把纸面采购转成可追踪的审批流程 · Turn purchasing forms into a traceable workflow

原有图例保留原练习场景。先看图理解原理，再把自己的材料带入分级提示词。每张卡可独立练习。<br>
Earlier illustrations retain their own cases. Use them to read the principle, then bring your project to the prompts. Each card can be studied separately.

[70.01 现状调研 · Current process](#70-01) · [70.02 职责与审批 · Approval roles](#70-02) · [70.03 流程图 · Process modelling](#70-03) · [70.04 主数据与编码 · Reference data](#70-04) · [70.05 采购申请 · Purchase request](#70-05) · [70.06 供应商与交期 · Vendors and delivery](#70-06) · [70.07 收货与验收 · Receipt and acceptance](#70-07) · [70.08 发票与付款 · Invoice and payment](#70-08) · [70.09 例外队列 · Exception queue](#70-09) · [70.10 权限与日志 · Permissions and logs](#70-10) · [70.11 接口与重复提交 · Integration and duplicates](#70-11) · [70.12 历史数据迁移 · Data migration](#70-12) · [70.13 运营报表 · Operations reporting](#70-13) · [70.14 用户走查 · User walkthrough](#70-14) · [70.15 新旧系统核对 · Dual operation](#70-15) · [70.16 培训与切换 · Training and cutover](#70-16) · [70.17 恢复与追踪 · Recovery and tracking](#70-17)

<a id="70-01"></a>

## 70.01　现状调研 · Current process

**本节交付 · Deliverable**　纸单流转图 · paper trail

[触点清单 · Touchpoint inventory](#37-02) · [服务蓝图 · Service blueprint](#x37-2b) · [工作规程 · Work procedure](#23-12)

<a id="37-02"></a>

### 触点清单 · Touchpoint inventory

[70.01　现状调研 · Current process](project-70.md#s01)　·　`37.02`

记录用户完成目标时接触的所有环节。<br>
List every point where the user interacts while completing a goal.

![触点清单 · Touchpoint inventory](figures/37-02.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“现状调研”这一步，用一个小例子说明触点清单。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show touchpoint inventory in a small example for current process. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出纸单流转图，标出触点清单的依据。原练习是“列出从搜索到售后客服的全部接触点”。写出迁移到现状调研时必须改动的一个假设。

Use [my inputs] to produce this evidence — paper trail. Mark an example of touchpoint inventory. Compare with the reference exercise “List all contact points from search through after-sale support”. Which assumption changes for current process?

**高阶 · Advanced**　请以业务分析师的视角审查[我的纸单流转图]。按“记录用户完成目标时接触的所有环节”判断触点清单是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my paper trail] for touchpoint inventory. Apply this definition — List every point where the user interacts while completing a goal. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　漏掉线下门店会遗漏真实抱怨来源。

Missing the store visit misses real complaint sources.

[↑ 70.01](#70-01) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-2b"></a>

### 服务蓝图 · Service blueprint

[70.01　现状调研 · Current process](project-70.md#s01)　·　`x37-2b`

拆解前台后台支持系统的协作。<br>
Breaking down frontstage, backstage, and support processes.

![服务蓝图 · Service blueprint](figures/x37-2b.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。以现状调研为例，用两句话对比“服务蓝图 / 用户旅程图”。哪一处体现服务蓝图？

Turn purchasing forms into a traceable workflow. Contrast “Service blueprint / User journey map” in current process in two sentences. Point to service blueprint.

**中阶 · Intermediate**　为现状调研做一份纸单流转图。把[我的材料]按“服务蓝图 / 用户旅程图”分列，标出需要同时考虑两者的地方。

Produce this evidence for current process — paper trail. Sort [my material] under “Service blueprint / User journey map”. Flag a decision that needs both.

**高阶 · Advanced**　作为业务分析师复核[我的纸单流转图]。如果把“服务蓝图 / 用户旅程图”混用，哪项判断会变？用一个边界例、一项可观察证据解释服务蓝图的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my paper trail]. Which decision changes if “Service blueprint / User journey map” are confused? Give a borderline case, an observable test for service blueprint and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　服务蓝图 / 用户旅程图。加入后台步骤才能定位等待发生在哪个交接处。

Service blueprint / User journey map. Backstage steps reveal which handoff creates a delay.

[↑ 70.01](#70-01) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="23-12"></a>

### 工作规程 · Work procedure

[70.01　现状调研 · Current process](project-70.md#s01)　·　`23.12`

把反复做的事情记录成可重复的步骤。<br>
A repeatable sequence for a recurring activity.

![工作规程 · Work procedure](figures/23-12.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“现状调研”这一步，用一个小例子说明工作规程。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show work procedure in a small example for current process. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出纸单流转图，标出工作规程的依据。原练习是“从一次真实工作中提取输入、顺序、完成标准和例外”。写出迁移到现状调研时必须改动的一个假设。

Use [my inputs] to produce this evidence — paper trail. Mark an example of work procedure. Compare with the reference exercise “Document inputs, steps, completion criteria and exceptions from a real run”. Which assumption changes for current process?

**高阶 · Advanced**　请以业务分析师的视角审查[我的纸单流转图]。按“把反复做的事情记录成可重复的步骤”判断工作规程是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my paper trail] for work procedure. Apply this definition — A repeatable sequence for a recurring activity. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　保留例外能避免下一次遇到特殊情况仍机械照搬。

Explicit exceptions help prevent blind reuse.

[↑ 70.01](#70-01) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="70-02"></a>

## 70.02　职责与审批 · Approval roles

**本节交付 · Deliverable**　四岗权限表 · role matrix

[RACI矩阵 · RACI matrix](#21-06) · [决策权边界 · Decision authority](#22-09) · [权限清单 · Access list](#03-08)

<a id="21-06"></a>

### RACI矩阵 · RACI matrix

[70.02　职责与审批 · Approval roles](project-70.md#s02)　·　`21.06`

标明执行、最终负责、征询和知会关系的表。<br>
A map of responsible, accountable, consulted and informed roles.

![RACI矩阵 · RACI matrix](figures/21-06.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“职责与审批”这一步，用一个小例子说明RACI矩阵。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show RACI matrix in a small example for approval roles. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出四岗权限表，标出RACI矩阵的依据。原练习是“为每个成果明确谁执行、谁最终负责、问谁和通知谁”。写出迁移到职责与审批时必须改动的一个假设。

Use [my inputs] to produce this evidence — role matrix. Mark an example of RACI matrix. Compare with the reference exercise “Identify who does the work, owns the outcome, advises and receives updates”. Which assumption changes for approval roles?

**高阶 · Advanced**　请以业务分析师的视角审查[我的四岗权限表]。按“标明执行、最终负责、征询和知会关系的表”判断RACI矩阵是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my role matrix] for RACI matrix. Apply this definition — A map of responsible, accountable, consulted and informed roles. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　把执行和拍板分开，可以减少等待错误审批人的情况。

Separating work from accountability helps route decisions to the right person.

[↑ 70.02](#70-02) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="22-09"></a>

### 决策权边界 · Decision authority

[70.02　职责与审批 · Approval roles](project-70.md#s02)　·　`22.09`

员工无需请示可自行决定的范围。<br>
Scope employees can decide without approval.

![决策权边界 · Decision authority](figures/22-09.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“职责与审批”这一步，用一个小例子说明决策权边界。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show decision authority in a small example for approval roles. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出四岗权限表，标出决策权边界的依据。原练习是“明确哪些采购金额可以自行批准”。写出迁移到职责与审批时必须改动的一个假设。

Use [my inputs] to produce this evidence — role matrix. Mark an example of decision authority. Compare with the reference exercise “Specify which purchase amounts need no approval”. Which assumption changes for approval roles?

**高阶 · Advanced**　请以业务分析师的视角审查[我的四岗权限表]。按“员工无需请示可自行决定的范围”判断决策权边界是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my role matrix] for decision authority. Apply this definition — Scope employees can decide without approval. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　边界不清导致事事请示或擅自行动。

Unclear boundaries cause either over-approval or unauthorized actions.

[↑ 70.02](#70-02) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="03-08"></a>

### 权限清单 · Access list

[70.02　职责与审批 · Approval roles](project-70.md#s02)　·　`03.08`

交接时列出的系统账号与访问级别。<br>
System accounts and access levels in handover.

![权限清单 · Access list](figures/03-08.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“职责与审批”这一步，用一个小例子说明权限清单。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show access list in a small example for approval roles. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出四岗权限表，标出权限清单的依据。原练习是“逐项确认哪些权限已移交哪些仍保留”。写出迁移到职责与审批时必须改动的一个假设。

Use [my inputs] to produce this evidence — role matrix. Mark an example of access list. Compare with the reference exercise “Confirm which permissions transferred and which remain”. Which assumption changes for approval roles?

**高阶 · Advanced**　请以业务分析师的视角审查[我的四岗权限表]。按“交接时列出的系统账号与访问级别”判断权限清单是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my role matrix] for access list. Apply this definition — System accounts and access levels in handover. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　遗漏权限会导致接手人卡在关键流程上。

Missed permissions block the successor at critical steps.

[↑ 70.02](#70-02) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="70-03"></a>

## 70.03　流程图 · Process modelling

**本节交付 · Deliverable**　审批分支图 · approval branches

[业务流程模型与标记法 · BPMN](#t70-02) · [触发器 · Trigger](#11-02) · [人工确认 · Human approval](#11-09) · [交接协议 · Handoff protocol](#11-10)

<a id="t70-02"></a>

### 业务流程模型与标记法 · BPMN

[70.03　流程图 · Process modelling](project-70.md#s03)　·　`T70.02`

用约定图形表示事件、活动和分支。<br>
Represent process events, tasks and gateways.

![业务流程模型与标记法 · BPMN](figures/px-70-02.png)

申请 → 已批准 → 采购 · Request → Approved? → Buy

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。用“申请 → 已批准 → 采购”演示业务流程模型与标记法，让我指出在哪一步可以看出效果。

Turn purchasing forms into a traceable workflow. Show BPMN with “Request → Approved? → Buy”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对流程图，把“申请 → 已批准 → 采购”换成[我的材料]里的例子。保留业务流程模型与标记法的关键关系，做出审批分支图并标一处可能失败的地方。

For process modelling, adapt “Request → Approved? → Buy” to [my material]. Show how BPMN works in the new case. Produce this evidence — approval branches. Mark one possible failure.

**高阶 · Advanced**　作为业务分析师，审查[我的审批分支图]中的业务流程模型与标记法。已知“明确分支后才能追踪异常由谁处理”。标出驳回、补件与通过三个出口和责任岗位。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a business analyst, review BPMN in [my approval branches]. Use this criterion — Explicit paths assign exception ownership. Map rejection, resubmission and approval to responsible roles. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　明确分支后才能追踪异常由谁处理。

Explicit paths assign exception ownership.

[↑ 70.03](#70-03) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-02"></a>

### 触发器 · Trigger

[70.03　流程图 · Process modelling](project-70.md#s03)　·　`11.02`

让流程在指定条件满足时自动启动的规则。<br>
A rule that starts a process when its condition is met.

![触发器 · Trigger](figures/11-02.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“流程图”这一步，用一个小例子说明触发器。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show trigger in a small example for process modelling. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出审批分支图，标出触发器的依据。原练习是“给新工单创建事件挂上自动分派触发器”。写出迁移到流程图时必须改动的一个假设。

Use [my inputs] to produce this evidence — approval branches. Mark an example of trigger. Compare with the reference exercise “Attach an auto-assignment trigger to new ticket creation events”. Which assumption changes for process modelling?

**高阶 · Advanced**　请以业务分析师的视角审查[我的审批分支图]。按“让流程在指定条件满足时自动启动的规则”判断触发器是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my approval branches] for trigger. Apply this definition — A rule that starts a process when its condition is met. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　漏配触发器会让本该自动流转的任务停在收件箱。

Missing triggers leave tasks that should flow automatically sitting in inboxes.

[↑ 70.03](#70-03) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-09"></a>

### 人工确认 · Human approval

[70.03　流程图 · Process modelling](project-70.md#s03)　·　`11.09`

高风险动作执行前由人点头放行。<br>
A person authorizing a high-risk action before it runs.

![人工确认 · Human approval](figures/11-09.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“流程图”这一步，用一个小例子说明人工确认。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show human approval in a small example for process modelling. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出审批分支图，标出人工确认的依据。原练习是“让外发邮件停在草稿阶段，列清收件人和附件供复核”。写出迁移到流程图时必须改动的一个假设。

Use [my inputs] to produce this evidence — approval branches. Mark an example of human approval. Compare with the reference exercise “Keep outgoing mail in drafts and list recipients and attachments for review”. Which assumption changes for process modelling?

**高阶 · Advanced**　请以业务分析师的视角审查[我的审批分支图]。按“高风险动作执行前由人点头放行”判断人工确认是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my approval branches] for human approval. Apply this definition — A person authorizing a high-risk action before it runs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　地址自动补全可能选中同名的其他人。

Autocomplete can pick a different recipient with the same name.

[↑ 70.03](#70-03) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-10"></a>

### 交接协议 · Handoff protocol

[70.03　流程图 · Process modelling](project-70.md#s03)　·　`11.10`

一个智能体把上下文移交给下一个的约定。<br>
The agreement for passing context from one agent to another.

![交接协议 · Handoff protocol](figures/11-10.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“流程图”这一步，用一个小例子说明交接协议。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show handoff protocol in a small example for process modelling. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出审批分支图，标出交接协议的依据。原练习是“在转交时附上已完成步骤摘要与待办清单”。写出迁移到流程图时必须改动的一个假设。

Use [my inputs] to produce this evidence — approval branches. Mark an example of handoff protocol. Compare with the reference exercise “Include a summary of completed steps and remaining tasks when handing off”. Which assumption changes for process modelling?

**高阶 · Advanced**　请以业务分析师的视角审查[我的审批分支图]。按“一个智能体把上下文移交给下一个的约定”判断交接协议是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my approval branches] for handoff protocol. Apply this definition — The agreement for passing context from one agent to another. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　缺少交接说明接手方会重复劳动或遗漏关键信息。

Without handoff notes the receiving agent duplicates work or misses key details.

[↑ 70.03](#70-03) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="70-04"></a>

## 70.04　主数据与编码 · Reference data

**本节交付 · Deliverable**　物料编码对照 · item code map

[主数据 · Master data](#t70-01) · [字段映射 · Field mapping](#10-04) · [受控词表 · Controlled vocabulary](#10-12) · [技术规格书 · Technical specification](#36-01) · [资质核查 · Qualification check](#36-02)

<a id="t70-01"></a>

### 主数据 · Master data

[70.04　主数据与编码 · Reference data](project-70.md#s04)　·　`T70.01`

各流程共用的实体基础记录。<br>
Core entity records shared by processes.

![主数据 · Master data](figures/px-70-01.png)

供应方 → 编号 → 订单 · Supplier → S04 → Order

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。用“供应方 → 编号 → 订单”演示主数据，让我指出在哪一步可以看出效果。

Turn purchasing forms into a traceable workflow. Show master data with “Supplier → S04 → Order”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对主数据与编码，把“供应方 → 编号 → 订单”换成[我的材料]里的例子。保留主数据的关键关系，做出物料编码对照并标一处可能失败的地方。

For reference data, adapt “Supplier → S04 → Order” to [my material]. Show how master data works in the new case. Produce this evidence — item code map. Mark one possible failure.

**高阶 · Advanced**　作为业务分析师，审查[我的物料编码对照]中的主数据。已知“统一编号能避免把别名当新对象”。合并同一供应商的两个别名，订单号保持不变。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a business analyst, review master data in [my item code map]. Use this criterion — Stable IDs prevent duplicate entities. Merge supplier aliases without changing order IDs. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　统一编号能避免把别名当新对象。

Stable IDs prevent duplicate entities.

[↑ 70.04](#70-04) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="10-04"></a>

### 字段映射 · Field mapping

[70.04　主数据与编码 · Reference data](project-70.md#s04)　·　`10.04`

把文档内容对应到固定数据项。<br>
Matching document content to fixed data fields.

![字段映射 · Field mapping](figures/10-04.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“主数据与编码”这一步，用一个小例子说明字段映射。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show field mapping in a small example for reference data. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出物料编码对照，标出字段映射的依据。原练习是“把发票上的金额填入指定金额栏”。写出迁移到主数据与编码时必须改动的一个假设。

Use [my inputs] to produce this evidence — item code map. Mark an example of field mapping. Compare with the reference exercise “Place the invoice amount into the designated field”. Which assumption changes for reference data?

**高阶 · Advanced**　请以业务分析师的视角审查[我的物料编码对照]。按“把文档内容对应到固定数据项”判断字段映射是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my item code map] for field mapping. Apply this definition — Matching document content to fixed data fields. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　把备注里的数字当成金额会造成错账。

Note text can be misread as the payable amount.

[↑ 70.04](#70-04) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="10-12"></a>

### 受控词表 · Controlled vocabulary

[70.04　主数据与编码 · Reference data](project-70.md#s04)　·　`10.12`

限定可用的标签集合。<br>
A fixed set of allowed tags.

![受控词表 · Controlled vocabulary](figures/10-12.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“主数据与编码”这一步，用一个小例子说明受控词表。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show controlled vocabulary in a small example for reference data. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出物料编码对照，标出受控词表的依据。原练习是“新建标签前先查现有词表”。写出迁移到主数据与编码时必须改动的一个假设。

Use [my inputs] to produce this evidence — item code map. Mark an example of controlled vocabulary. Compare with the reference exercise “Check the existing tag list before creating one”. Which assumption changes for reference data?

**高阶 · Advanced**　请以业务分析师的视角审查[我的物料编码对照]。按“限定可用的标签集合”判断受控词表是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my item code map] for controlled vocabulary. Apply this definition — A fixed set of allowed tags. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　同义标签会让同一资料分散各处。

Synonymous tags scatter related materials.

[↑ 70.04](#70-04) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="36-01"></a>

### 技术规格书 · Technical specification

[70.04　主数据与编码 · Reference data](project-70.md#s04)　·　`36.01`

写明材料尺寸公差与验收标准的文件。<br>
A document stating materials, dimensions, tolerances and acceptance criteria.

![技术规格书 · Technical specification](figures/36-01.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“主数据与编码”这一步，用一个小例子说明技术规格书。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show technical specification in a small example for reference data. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出物料编码对照，标出技术规格书的依据。原练习是“把图纸公差和检测方式写进询价附件”。写出迁移到主数据与编码时必须改动的一个假设。

Use [my inputs] to produce this evidence — item code map. Mark an example of technical specification. Compare with the reference exercise “Attach drawing tolerances and test methods to the RFQ”. Which assumption changes for reference data?

**高阶 · Advanced**　请以业务分析师的视角审查[我的物料编码对照]。按“写明材料尺寸公差与验收标准的文件”判断技术规格书是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my item code map] for technical specification. Apply this definition — A document stating materials, dimensions, tolerances and acceptance criteria. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　口头约定尺寸会让来料无法判定合格。

Verbal size agreements make incoming parts hard to judge as conforming.

[↑ 70.04](#70-04) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="36-02"></a>

### 资质核查 · Qualification check

[70.04　主数据与编码 · Reference data](project-70.md#s04)　·　`36.02`

确认供应商证照保险与质量体系有效。<br>
Verify that supplier licenses, insurance and quality systems are current.

![资质核查 · Qualification check](figures/36-02.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“主数据与编码”这一步，用一个小例子说明资质核查。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show qualification check in a small example for reference data. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出物料编码对照，标出资质核查的依据。原练习是“按采购要求核对证照有效期和适用范围，隐去个人资料”。写出迁移到主数据与编码时必须改动的一个假设。

Use [my inputs] to produce this evidence — item code map. Mark an example of qualification check. Compare with the reference exercise “Check expiry and scope against purchasing requirements and redact personal details”. Which assumption changes for reference data?

**高阶 · Advanced**　请以业务分析师的视角审查[我的物料编码对照]。按“确认供应商证照保险与质量体系有效”判断资质核查是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my item code map] for qualification check. Apply this definition — Verify that supplier licenses, insurance and quality systems are current. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　过期资质在索赔时可能不被认可。

Expired credentials may not be accepted during a claim.

[↑ 70.04](#70-04) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="70-05"></a>

## 70.05　采购申请 · Purchase request

**本节交付 · Deliverable**　超额申请反馈 · over-budget response

[必填字段 · Required field](#55-04) · [字段级校验 · Field-level validation](#37-06) · [内联校验 · Inline validation](#x37-6a) · [提交后校验 · Post-submission validation](#x37-6b) · [预算差异 · Budget variance](#53-07)

<a id="55-04"></a>

### 必填字段 · Required field

[70.05　采购申请 · Purchase request](project-70.md#s05)　·　`55.04`

表单说明中标为必须填写的项目。<br>
An entry the form instructions identify as mandatory.

![必填字段 · Required field](figures/55-04.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“采购申请”这一步，用一个小例子说明必填字段。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show required field in a small example for purchase request. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出超额申请反馈，标出必填字段的依据。原练习是“区分必填、选填与满足条件后才必填的栏目”。写出迁移到采购申请时必须改动的一个假设。

Use [my inputs] to produce this evidence — over-budget response. Mark an example of required field. Compare with the reference exercise “Separate required, optional and conditionally required entries”. Which assumption changes for purchase request?

**高阶 · Advanced**　请以业务分析师的视角审查[我的超额申请反馈]。按“表单说明中标为必须填写的项目”判断必填字段是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my over-budget response] for required field. Apply this definition — An entry the form instructions identify as mandatory. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　先看触发条件可以避免多交无关个人信息。

Checking triggers first helps avoid disclosing unrelated personal data.

[↑ 70.05](#70-05) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-06"></a>

### 字段级校验 · Field-level validation

[70.05　采购申请 · Purchase request](project-70.md#s05)　·　`37.06`

在具体输入项旁检查并说明错误。<br>
Checking an individual field and explaining its error in context.

![字段级校验 · Field-level validation](figures/37-06.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“采购申请”这一步，用一个小例子说明字段级校验。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show field-level validation in a small example for purchase request. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出超额申请反馈，标出字段级校验的依据。原练习是“邮箱格式错误时在该框下方显示原因”。写出迁移到采购申请时必须改动的一个假设。

Use [my inputs] to produce this evidence — over-budget response. Mark an example of field-level validation. Compare with the reference exercise “Show the reason below the box when email format fails”. Which assumption changes for purchase request?

**高阶 · Advanced**　请以业务分析师的视角审查[我的超额申请反馈]。按“在具体输入项旁检查并说明错误”判断字段级校验是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my over-budget response] for field-level validation. Apply this definition — Checking an individual field and explaining its error in context. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　提交后才报错会让用户怀疑已填内容。

Reporting only after submit makes users doubt earlier entries.

[↑ 70.05](#70-05) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-6a"></a>

### 内联校验 · Inline validation

[70.05　采购申请 · Purchase request](project-70.md#s05)　·　`x37-6a`

输入时即时提示单个字段问题。<br>
Real-time feedback on a single field as you type.

![内联校验 · Inline validation](figures/x37-6a.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。以采购申请为例，用两句话对比“内联校验 / 提交后校验”。哪一处体现内联校验？

Turn purchasing forms into a traceable workflow. Contrast “Inline validation / Post-submission validation” in purchase request in two sentences. Point to inline validation.

**中阶 · Intermediate**　为采购申请做一份超额申请反馈。把[我的材料]按“内联校验 / 提交后校验”分列，标出需要同时考虑两者的地方。

Produce this evidence for purchase request — over-budget response. Sort [my material] under “Inline validation / Post-submission validation”. Flag a decision that needs both.

**高阶 · Advanced**　作为业务分析师复核[我的超额申请反馈]。如果把“内联校验 / 提交后校验”混用，哪项判断会变？用一个边界例、一项可观察证据解释内联校验的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my over-budget response]. Which decision changes if “Inline validation / Post-submission validation” are confused? Give a borderline case, an observable test for inline validation and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　内联校验 / 提交后校验。提示时机影响打断频率和返工范围。

Inline validation / Post-submission validation. Validation timing changes interruption frequency and rework.

[↑ 70.05](#70-05) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-6b"></a>

### 提交后校验 · Post-submission validation

[70.05　采购申请 · Purchase request](project-70.md#s05)　·　`x37-6b`

点击提交后才统一报错。<br>
Errors reported only after clicking submit.

![提交后校验 · Post-submission validation](figures/x37-6b.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。以采购申请为例，用两句话对比“提交后校验 / 内联校验”。哪一处体现提交后校验？

Turn purchasing forms into a traceable workflow. Contrast “Post-submission validation / Inline validation” in purchase request in two sentences. Point to post-submission validation.

**中阶 · Intermediate**　为采购申请做一份超额申请反馈。把[我的材料]按“提交后校验 / 内联校验”分列，标出需要同时考虑两者的地方。

Produce this evidence for purchase request — over-budget response. Sort [my material] under “Post-submission validation / Inline validation”. Flag a decision that needs both.

**高阶 · Advanced**　作为业务分析师复核[我的超额申请反馈]。如果把“提交后校验 / 内联校验”混用，哪项判断会变？用一个边界例、一项可观察证据解释提交后校验的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my over-budget response]. Which decision changes if “Post-submission validation / Inline validation” are confused? Give a borderline case, an observable test for post-submission validation and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　提交后校验 / 内联校验。提示时机影响打断频率和返工范围。

Post-submission validation / Inline validation. Validation timing changes interruption frequency and rework.

[↑ 70.05](#70-05) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="53-07"></a>

### 预算差异 · Budget variance

[70.05　采购申请 · Purchase request](project-70.md#s05)　·　`53.07`

实际数与预算数的差额及原因。<br>
The difference between actual and budgeted figures with its cause.

![预算差异 · Budget variance](figures/53-07.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“采购申请”这一步，用一个小例子说明预算差异。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show budget variance in a small example for purchase request. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出超额申请反馈，标出预算差异的依据。原练习是“把超支科目按价格因素和数量因素拆分”。写出迁移到采购申请时必须改动的一个假设。

Use [my inputs] to produce this evidence — over-budget response. Mark an example of budget variance. Compare with the reference exercise “Split the overrun into price and volume components”. Which assumption changes for purchase request?

**高阶 · Advanced**　请以业务分析师的视角审查[我的超额申请反馈]。按“实际数与预算数的差额及原因”判断预算差异是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my over-budget response] for budget variance. Apply this definition — The difference between actual and budgeted figures with its cause. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　笼统说超了钱无法判断该找采购还是生产。

A vague overrun cannot be traced to procurement or production.

[↑ 70.05](#70-05) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="70-06"></a>

## 70.06　供应商与交期 · Vendors and delivery

**本节交付 · Deliverable**　交货计划 · receiving schedule

[到岸成本 · Landed cost](#36-03) · [交货承诺 · Delivery commitment](#36-04) · [时效承诺 · Service level](#36-10) · [双源策略 · Dual sourcing](#36-11)

<a id="36-03"></a>

### 到岸成本 · Landed cost

[70.06　供应商与交期 · Vendors and delivery](project-70.md#s06)　·　`36.03`

含运费关税税费的总取得成本。<br>
Total acquisition cost including freight, duties and taxes.

![到岸成本 · Landed cost](figures/36-03.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“供应商与交期”这一步，用一个小例子说明到岸成本。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show landed cost in a small example for vendors and delivery. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出交货计划，标出到岸成本的依据。原练习是“把海运费关税港杂费加进单价再比较”。写出迁移到供应商与交期时必须改动的一个假设。

Use [my inputs] to produce this evidence — receiving schedule. Mark an example of landed cost. Compare with the reference exercise “Add ocean freight, duties and port charges before comparing unit prices”. Which assumption changes for vendors and delivery?

**高阶 · Advanced**　请以业务分析师的视角审查[我的交货计划]。按“含运费关税税费的总取得成本”判断到岸成本是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my receiving schedule] for landed cost. Apply this definition — Total acquisition cost including freight, duties and taxes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看出厂价会低估真实成本。

Comparing ex-works prices alone underestimates true cost.

[↑ 70.06](#70-06) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="36-04"></a>

### 交货承诺 · Delivery commitment

[70.06　供应商与交期 · Vendors and delivery](project-70.md#s06)　·　`36.04`

双方约定的交付日期、地点与判定节点。<br>
The agreed delivery date, place and event that counts as delivery.

![交货承诺 · Delivery commitment](figures/36-04.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“供应商与交期”这一步，用一个小例子说明交货承诺。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show delivery commitment in a small example for vendors and delivery. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出交货计划，标出交货承诺的依据。原练习是“对照承诺到货日和预计到货日，标记超期项”。写出迁移到供应商与交期时必须改动的一个假设。

Use [my inputs] to produce this evidence — receiving schedule. Mark an example of delivery commitment. Compare with the reference exercise “Flag projected arrivals later than the promised arrival date”. Which assumption changes for vendors and delivery?

**高阶 · Advanced**　请以业务分析师的视角审查[我的交货计划]。按“双方约定的交付日期、地点与判定节点”判断交货承诺是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my receiving schedule] for delivery commitment. Apply this definition — The agreed delivery date, place and event that counts as delivery. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　口头交期没有凭证难追责。

An unwritten delivery promise is hard to enforce.

[↑ 70.06](#70-06) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="36-10"></a>

### 时效承诺 · Service level

[70.06　供应商与交期 · Vendors and delivery](project-70.md#s06)　·　`36.10`

对客户承诺的送达时间窗口。<br>
The promised delivery window given to customers.

![时效承诺 · Service level](figures/36-10.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“供应商与交期”这一步，用一个小例子说明时效承诺。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show service level in a small example for vendors and delivery. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出交货计划，标出时效承诺的依据。原练习是“核对承诺时段，把预计错过窗口的订单列为待处理”。写出迁移到供应商与交期时必须改动的一个假设。

Use [my inputs] to produce this evidence — receiving schedule. Mark an example of service level. Compare with the reference exercise “Compare against the stated window and flag likely late orders”. Which assumption changes for vendors and delivery?

**高阶 · Advanced**　请以业务分析师的视角审查[我的交货计划]。按“对客户承诺的送达时间窗口”判断时效承诺是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my receiving schedule] for service level. Apply this definition — The promised delivery window given to customers. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　超时才发现会错过补救窗口。

Finding lateness too late closes the recovery window.

[↑ 70.06](#70-06) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="36-11"></a>

### 双源策略 · Dual sourcing

[70.06　供应商与交期 · Vendors and delivery](project-70.md#s06)　·　`36.11`

同时保留两家合格供应商的安排。<br>
Keeping two qualified suppliers active at once.

![双源策略 · Dual sourcing](figures/36-11.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“供应商与交期”这一步，用一个小例子说明双源策略。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show dual sourcing in a small example for vendors and delivery. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出交货计划，标出双源策略的依据。原练习是“为主料指定一家备用供应商并做小批量试产”。写出迁移到供应商与交期时必须改动的一个假设。

Use [my inputs] to produce this evidence — receiving schedule. Mark an example of dual sourcing. Compare with the reference exercise “Name a backup supplier for key material and run a small trial”. Which assumption changes for vendors and delivery?

**高阶 · Advanced**　请以业务分析师的视角审查[我的交货计划]。按“同时保留两家合格供应商的安排”判断双源策略是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my receiving schedule] for dual sourcing. Apply this definition — Keeping two qualified suppliers active at once. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　单一来源断供会让产线全停。

Single sourcing halts production when supply breaks.

[↑ 70.06](#70-06) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="70-07"></a>

## 70.07　收货与验收 · Receipt and acceptance

**本节交付 · Deliverable**　部分到货明细 · partial receipts

[账实差异 · Book-to-stock variance](#36-07) · [首件检验 · First article inspection](#42-05) · [批次追溯 · Lot traceability](#42-11) · [验收签字 · Acceptance sign-off](#60-09)

<a id="36-07"></a>

### 账实差异 · Book-to-stock variance

[70.07　收货与验收 · Receipt and acceptance](project-70.md#s07)　·　`36.07`

系统数量与实物数量的差额。<br>
The gap between system quantity and physical count.

![账实差异 · Book-to-stock variance](figures/36-07.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“收货与验收”这一步，用一个小例子说明账实差异。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show book-to-stock variance in a small example for receipt and acceptance. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出部分到货明细，标出账实差异的依据。原练习是“比较账面数和实盘数，对异常库位安排复点”。写出迁移到收货与验收时必须改动的一个假设。

Use [my inputs] to produce this evidence — partial receipts. Mark an example of book-to-stock variance. Compare with the reference exercise “Compare book and physical counts and schedule recounts for discrepancies”. Which assumption changes for receipt and acceptance?

**高阶 · Advanced**　请以业务分析师的视角审查[我的部分到货明细]。按“系统数量与实物数量的差额”判断账实差异是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my partial receipts] for book-to-stock variance. Apply this definition — The gap between system quantity and physical count. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　不追原因会让损耗持续累积。

Ignoring causes lets shrinkage keep growing.

[↑ 70.07](#70-07) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="42-05"></a>

### 首件检验 · First article inspection

[70.07　收货与验收 · Receipt and acceptance](project-70.md#s07)　·　`42.05`

按要求核对首件样品的特性并留下记录。<br>
A documented check of initial sample characteristics against specified requirements.

![首件检验 · First article inspection](figures/42-05.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“收货与验收”这一步，用一个小例子说明首件检验。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show first article inspection in a small example for receipt and acceptance. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出部分到货明细，标出首件检验的依据。原练习是“把图纸要求和首件实测值对应，标明待复核项”。写出迁移到收货与验收时必须改动的一个假设。

Use [my inputs] to produce this evidence — partial receipts. Mark an example of first article inspection. Compare with the reference exercise “Match drawing requirements to first article results and flag items for review”. Which assumption changes for receipt and acceptance?

**高阶 · Advanced**　请以业务分析师的视角审查[我的部分到货明细]。按“按要求核对首件样品的特性并留下记录”判断首件检验是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my partial receipts] for first article inspection. Apply this definition — A documented check of initial sample characteristics against specified requirements. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　首件能较早暴露设定错误，但不能代替批次检验。

An initial check can expose setup errors early but cannot replace lot checks.

[↑ 70.07](#70-07) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="42-11"></a>

### 批次追溯 · Lot traceability

[70.07　收货与验收 · Receipt and acceptance](project-70.md#s07)　·　`42.11`

能查到某成品用了哪批原料何时谁做的。<br>
Trace which raw batch went into a product when and who made it.

![批次追溯 · Lot traceability](figures/42-11.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“收货与验收”这一步，用一个小例子说明批次追溯。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show lot traceability in a small example for receipt and acceptance. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出部分到货明细，标出批次追溯的依据。原练习是“给每箱贴唯一码关联投料记录”。写出迁移到收货与验收时必须改动的一个假设。

Use [my inputs] to produce this evidence — partial receipts. Mark an example of lot traceability. Compare with the reference exercise “Tag each box with unique code linked to input records”. Which assumption changes for receipt and acceptance?

**高阶 · Advanced**　请以业务分析师的视角审查[我的部分到货明细]。按“能查到某成品用了哪批原料何时谁做的”判断批次追溯是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my partial receipts] for lot traceability. Apply this definition — Trace which raw batch went into a product when and who made it. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有追溯就无法界定召回范围扩大损失。

Without traceability recall scope widens and losses grow.

[↑ 70.07](#70-07) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="60-09"></a>

### 验收签字 · Acceptance sign-off

[70.07　收货与验收 · Receipt and acceptance](project-70.md#s07)　·　`60.09`

客户确认故障消除后在工单上签名。<br>
Customer signature confirming the fault is resolved.

![验收签字 · Acceptance sign-off](figures/60-09.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“收货与验收”这一步，用一个小例子说明验收签字。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show acceptance sign-off in a small example for receipt and acceptance. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出部分到货明细，标出验收签字的依据。原练习是“对照事先约定的验收项目、实测记录与签认状态”。写出迁移到收货与验收时必须改动的一个假设。

Use [my inputs] to produce this evidence — partial receipts. Mark an example of acceptance sign-off. Compare with the reference exercise “Match agreed checks to recorded results and sign-off status”. Which assumption changes for receipt and acceptance?

**高阶 · Advanced**　请以业务分析师的视角审查[我的部分到货明细]。按“客户确认故障消除后在工单上签名”判断验收签字是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my partial receipts] for acceptance sign-off. Apply this definition — Customer signature confirming the fault is resolved. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　单独的签字没有说明验证范围，还要保留结果和未完成事项。

A signature does not show test scope. Retain results and open items.

[↑ 70.07](#70-07) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="70-08"></a>

## 70.08　发票与付款 · Invoice and payment

**本节交付 · Deliverable**　未匹配发票清单 · unmatched invoices

[三单匹配 · Three-way matching](#t70-03) · [原始凭证 · Source document](#53-01) · [勾稽关系 · Cross-check relationship](#53-05) · [内控缺陷 · Control deficiency](#53-11) · [审计底稿 · Audit working paper](#53-12)

<a id="t70-03"></a>

### 三单匹配 · Three-way matching

[70.08　发票与付款 · Invoice and payment](project-70.md#s08)　·　`T70.03`

核对订单、收货记录和发票。<br>
Compare order, receipt and invoice.

![三单匹配 · Three-way matching](figures/px-70-03.png)

订单 → 收到 → 发票 · 10 → 6 → 10

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。用“订单 → 收到 → 发票”演示三单匹配，让我指出在哪一步可以看出效果。

Turn purchasing forms into a traceable workflow. Show three-way matching with “10 → 6 → 10”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对发票与付款，把“订单 → 收到 → 发票”换成[我的材料]里的例子。保留三单匹配的关键关系，做出未匹配发票清单并标一处可能失败的地方。

For invoice and payment, adapt “10 → 6 → 10” to [my material]. Show how three-way matching works in the new case. Produce this evidence — unmatched invoices. Mark one possible failure.

**高阶 · Advanced**　作为业务分析师，审查[我的未匹配发票清单]中的三单匹配。已知“差额需先查部分到货”。发票开十件但只收六件，列未配数量。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a business analyst, review three-way matching in [my unmatched invoices]. Use this criterion — Investigate partial delivery before explaining gaps. Match an invoice for ten against six received. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　差额需先查部分到货。

Investigate partial delivery before explaining gaps.

[↑ 70.08](#70-08) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="53-01"></a>

### 原始凭证 · Source document

[70.08　发票与付款 · Invoice and payment](project-70.md#s08)　·　`53.01`

交易发生时产生的第一手记录。<br>
The first-hand record created at the time of a transaction.

![原始凭证 · Source document](figures/53-01.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“发票与付款”这一步，用一个小例子说明原始凭证。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show source document in a small example for invoice and payment. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出未匹配发票清单，标出原始凭证的依据。原练习是“把发票合同和签收单归入同一笔分录”。写出迁移到发票与付款时必须改动的一个假设。

Use [my inputs] to produce this evidence — unmatched invoices. Mark an example of source document. Compare with the reference exercise “File the invoice, contract and receipt with the same journal entry”. Which assumption changes for invoice and payment?

**高阶 · Advanced**　请以业务分析师的视角审查[我的未匹配发票清单]。按“交易发生时产生的第一手记录”判断原始凭证是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my unmatched invoices] for source document. Apply this definition — The first-hand record created at the time of a transaction. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　缺少原始凭证会让这笔账无法复核。

Missing source documents make the entry impossible to verify.

[↑ 70.08](#70-08) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="53-05"></a>

### 勾稽关系 · Cross-check relationship

[70.08　发票与付款 · Invoice and payment](project-70.md#s08)　·　`53.05`

报表之间必须成立的数学联系。<br>
The mathematical links that must hold between statements.

![勾稽关系 · Cross-check relationship](figures/53-05.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“发票与付款”这一步，用一个小例子说明勾稽关系。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show cross-check relationship in a small example for invoice and payment. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出未匹配发票清单，标出勾稽关系的依据。原练习是“比较现金流量表期末余额与资产负债表对应口径”。写出迁移到发票与付款时必须改动的一个假设。

Use [my inputs] to produce this evidence — unmatched invoices. Mark an example of cross-check relationship. Compare with the reference exercise “Compare ending cash with the matching balance sheet amount on a consistent basis”. Which assumption changes for invoice and payment?

**高阶 · Advanced**　请以业务分析师的视角审查[我的未匹配发票清单]。按“报表之间必须成立的数学联系”判断勾稽关系是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my unmatched invoices] for cross-check relationship. Apply this definition — The mathematical links that must hold between statements. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　差异可能来自期间、范围或列报口径，先做调节再调查。

Periods, scope and presentation can differ. Reconcile before drawing conclusions.

[↑ 70.08](#70-08) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="53-11"></a>

### 内控缺陷 · Control deficiency

[70.08　发票与付款 · Invoice and payment](project-70.md#s08)　·　`53.11`

未能有效防止或发现错报的流程漏洞。<br>
A process gap that fails to prevent or detect misstatements.

![内控缺陷 · Control deficiency](figures/53-11.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“发票与付款”这一步，用一个小例子说明内控缺陷。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show control deficiency in a small example for invoice and payment. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出未匹配发票清单，标出内控缺陷的依据。原练习是“按给定规则对照申请、审批记录和例外授权”。写出迁移到发票与付款时必须改动的一个假设。

Use [my inputs] to produce this evidence — unmatched invoices. Mark an example of control deficiency. Compare with the reference exercise “Compare requests, approvals and documented exceptions with the supplied policy”. Which assumption changes for invoice and payment?

**高阶 · Advanced**　请以业务分析师的视角审查[我的未匹配发票清单]。按“未能有效防止或发现错报的流程漏洞”判断内控缺陷是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my unmatched invoices] for control deficiency. Apply this definition — A process gap that fails to prevent or detect misstatements. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　缺签可能是证据不全，不能直接认定存在违规。

A missing sign-off may reflect incomplete records and does not prove misconduct.

[↑ 70.08](#70-08) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="53-12"></a>

### 审计底稿 · Audit working paper

[70.08　发票与付款 · Invoice and payment](project-70.md#s08)　·　`53.12`

记录审计程序执行过程和结论的文件。<br>
Documentation of audit procedures performed and conclusions reached.

![审计底稿 · Audit working paper](figures/53-12.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“发票与付款”这一步，用一个小例子说明审计底稿。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show audit working paper in a small example for invoice and payment. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出未匹配发票清单，标出审计底稿的依据。原练习是“用索引号关联程序、证据、结论和复核状态”。写出迁移到发票与付款时必须改动的一个假设。

Use [my inputs] to produce this evidence — unmatched invoices. Mark an example of audit working paper. Compare with the reference exercise “Link the procedure, evidence, conclusion and review status by reference ID”. Which assumption changes for invoice and payment?

**高阶 · Advanced**　请以业务分析师的视角审查[我的未匹配发票清单]。按“记录审计程序执行过程和结论的文件”判断审计底稿是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my unmatched invoices] for audit working paper. Apply this definition — Documentation of audit procedures performed and conclusions reached. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有底稿支撑的结论在复核时会被推翻。

Conclusions without supporting papers get overturned during review.

[↑ 70.08](#70-08) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="70-09"></a>

## 70.09　例外队列 · Exception queue

**本节交付 · Deliverable**　异常归属表 · exception owners

[人工复核队列 · Human review queue](#t87-01) · [异常分流 · Exception routing](#t87-04) · [工单优先级 · Ticket priority](#33-11) · [升级路径 · Escalation path](#33-12)

<a id="t87-01"></a>

### 人工复核队列 · Human review queue

[70.09　例外队列 · Exception queue](project-70.md#s09)　·　`T87.01`

集中保存自动流程无法判定的项目。<br>
Hold unresolved items for human review.

![人工复核队列 · Human review queue](figures/px-87-01.png)

缺票据 → 待审 → 复核 · Gap → Queue → Review

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。用“缺票据 → 待审 → 复核”演示人工复核队列，让我指出在哪一步可以看出效果。

Turn purchasing forms into a traceable workflow. Show human review queue with “Gap → Queue → Review”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对例外队列，把“缺票据 → 待审 → 复核”换成[我的材料]里的例子。保留人工复核队列的关键关系，做出异常归属表并标一处可能失败的地方。

For exception queue, adapt “Gap → Queue → Review” to [my material]. Show how human review queue works in the new case. Produce this evidence — exception owners. Mark one possible failure.

**高阶 · Advanced**　作为业务分析师，审查[我的异常归属表]中的人工复核队列。已知“异常不能混入已完成列表”。给缺票据的记录指定责任人和返回条件。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a business analyst, review human review queue in [my exception owners]. Use this criterion — Keep exceptions out of completed work. Assign an owner and re-entry rule to missing receipts. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　异常不能混入已完成列表。

Keep exceptions out of completed work.

[↑ 70.09](#70-09) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="t87-04"></a>

### 异常分流 · Exception routing

[70.09　例外队列 · Exception queue](project-70.md#s09)　·　`T87.04`

把不合格输入送到单独路径。<br>
Route invalid input to a separate path.

![异常分流 · Exception routing](figures/px-87-04.png)

十行 → 合格 → 待核 · 10 rows → 9 pass → 1 review

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。用“十行 → 合格 → 待核”演示异常分流，让我指出在哪一步可以看出效果。

Turn purchasing forms into a traceable workflow. Show exception routing with “10 rows → 9 pass → 1 review”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对例外队列，把“十行 → 合格 → 待核”换成[我的材料]里的例子。保留异常分流的关键关系，做出异常归属表并标一处可能失败的地方。

For exception queue, adapt “10 rows → 9 pass → 1 review” to [my material]. Show how exception routing works in the new case. Produce this evidence — exception owners. Mark one possible failure.

**高阶 · Advanced**　作为业务分析师，审查[我的异常归属表]中的异常分流。已知“错误行要能追到来源”。把十行中一条坏记录隔离，核对两路合计。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a business analyst, review exception routing in [my exception owners]. Use this criterion — Keep source references for rejected rows. Quarantine one of ten rows and reconcile both paths. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　错误行要能追到来源。

Keep source references for rejected rows.

[↑ 70.09](#70-09) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="33-11"></a>

### 工单优先级 · Ticket priority

[70.09　例外队列 · Exception queue](project-70.md#s09)　·　`33.11`

按影响范围和紧急度排定的处理顺序。<br>
Handling order set by impact and urgency.

![工单优先级 · Ticket priority](figures/33-11.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“例外队列”这一步，用一个小例子说明工单优先级。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show ticket priority in a small example for exception queue. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出异常归属表，标出工单优先级的依据。原练习是“先标出影响多用户的故障再分派”。写出迁移到例外队列时必须改动的一个假设。

Use [my inputs] to produce this evidence — exception owners. Mark an example of ticket priority. Compare with the reference exercise “Flag multi-user outages first before assigning agents”. Which assumption changes for exception queue?

**高阶 · Advanced**　请以业务分析师的视角审查[我的异常归属表]。按“按影响范围和紧急度排定的处理顺序”判断工单优先级是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my exception owners] for ticket priority. Apply this definition — Handling order set by impact and urgency. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　平均排队会让关键业务停摆等太久。

Even queuing leaves critical outages waiting too long.

[↑ 70.09](#70-09) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="33-12"></a>

### 升级路径 · Escalation path

[70.09　例外队列 · Exception queue](project-70.md#s09)　·　`33.12`

一线无法解决时转交专家的规则。<br>
The rule for handing unresolved cases to experts.

![升级路径 · Escalation path](figures/33-12.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“例外队列”这一步，用一个小例子说明升级路径。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show escalation path in a small example for exception queue. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出异常归属表，标出升级路径的依据。原练习是“按给定服务规则标出升级条件和接手人，附已尝试步骤”。写出迁移到例外队列时必须改动的一个假设。

Use [my inputs] to produce this evidence — exception owners. Mark an example of escalation path. Compare with the reference exercise “Use the service policy to mark escalation triggers, the next owner and steps already tried”. Which assumption changes for exception queue?

**高阶 · Advanced**　请以业务分析师的视角审查[我的异常归属表]。按“一线无法解决时转交专家的规则”判断升级路径是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my exception owners] for escalation path. Apply this definition — The rule for handing unresolved cases to experts. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　反复踢皮球会放大客户的不满情绪。

Repeated hand-offs amplify customer frustration.

[↑ 70.09](#70-09) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="70-10"></a>

## 70.10　权限与日志 · Permissions and logs

**本节交付 · Deliverable**　审批追踪页 · approval history

[角色访问控制 · RBAC](#t61-26) · [身份验证 · Authentication](#x40-2a) · [授权 · Authorization](#x40-2b) · [日志 · Log](#x40-3a) · [最小权限 · Least privilege](#40-10) · [二次确认 · Secondary verification](#40-13)

<a id="t61-26"></a>

### 角色访问控制 · RBAC

[70.10　权限与日志 · Permissions and logs](project-70.md#s10)　·　`T61.26`

按职责集中分配操作权限。<br>
Group permissions by role.

![角色访问控制 · RBAC](figures/px-61-26.png)

校对员 → 可评论 → 发布受限 · Reviewer → Comment → No publish

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。用“校对员 → 可评论 → 发布受限”演示角色访问控制，让我指出在哪一步可以看出效果。

Turn purchasing forms into a traceable workflow. Show RBAC with “Reviewer → Comment → No publish”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对权限与日志，把“校对员 → 可评论 → 发布受限”换成[我的材料]里的例子。保留角色访问控制的关键关系，做出审批追踪页并标一处可能失败的地方。

For permissions and logs, adapt “Reviewer → Comment → No publish” to [my material]. Show how RBAC works in the new case. Produce this evidence — approval history. Mark one possible failure.

**高阶 · Advanced**　作为业务分析师，审查[我的审批追踪页]中的角色访问控制。已知“编辑界面隐藏按钮仍要有服务端校验”。让校对员分别试评论与发布，对照界面提示和实际保存状态。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a business analyst, review RBAC in [my approval history]. Use this criterion — Hidden controls still require server checks. Compare reviewer comments and publishing against actual stored state. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　编辑界面隐藏按钮仍要有服务端校验。

Hidden controls still require server checks.

[↑ 70.10](#70-10) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="x40-2a"></a>

### 身份验证 · Authentication

[70.10　权限与日志 · Permissions and logs](project-70.md#s10)　·　`x40-2a`

核实访问者所声明的身份。<br>
Checking a claimed identity.

![身份验证 · Authentication](figures/x40-2a.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。以权限与日志为例，用两句话对比“身份验证 / 授权”。哪一处体现身份验证？

Turn purchasing forms into a traceable workflow. Contrast “Authentication / Authorization” in permissions and logs in two sentences. Point to authentication.

**中阶 · Intermediate**　为权限与日志做一份审批追踪页。把[我的材料]按“身份验证 / 授权”分列，标出需要同时考虑两者的地方。

Produce this evidence for permissions and logs — approval history. Sort [my material] under “Authentication / Authorization”. Flag a decision that needs both.

**高阶 · Advanced**　作为业务分析师复核[我的审批追踪页]。如果把“身份验证 / 授权”混用，哪项判断会变？用一个边界例、一项可观察证据解释身份验证的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my approval history]. Which decision changes if “Authentication / Authorization” are confused? Give a borderline case, an observable test for authentication and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　身份验证 / 授权。核实身份之后仍要检查所请求动作的权限。

Authentication / Authorization. A verified identity still needs permission for a requested action.

[↑ 70.10](#70-10) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="x40-2b"></a>

### 授权 · Authorization

[70.10　权限与日志 · Permissions and logs](project-70.md#s10)　·　`x40-2b`

确认该身份可以进行哪些操作。<br>
Determining which actions an identity may perform.

![授权 · Authorization](figures/x40-2b.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。以权限与日志为例，用两句话对比“授权 / 身份验证”。哪一处体现授权？

Turn purchasing forms into a traceable workflow. Contrast “Authorization / Authentication” in permissions and logs in two sentences. Point to authorization.

**中阶 · Intermediate**　为权限与日志做一份审批追踪页。把[我的材料]按“授权 / 身份验证”分列，标出需要同时考虑两者的地方。

Produce this evidence for permissions and logs — approval history. Sort [my material] under “Authorization / Authentication”. Flag a decision that needs both.

**高阶 · Advanced**　作为业务分析师复核[我的审批追踪页]。如果把“授权 / 身份验证”混用，哪项判断会变？用一个边界例、一项可观察证据解释授权的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my approval history]. Which decision changes if “Authorization / Authentication” are confused? Give a borderline case, an observable test for authorization and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　授权 / 身份验证。核实身份之后仍要检查所请求动作的权限。

Authorization / Authentication. A verified identity still needs permission for a requested action.

[↑ 70.10](#70-10) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="x40-3a"></a>

### 日志 · Log

[70.10　权限与日志 · Permissions and logs](project-70.md#s10)　·　`x40-3a`

按事件保留的记录。<br>
Records of individual events.

![日志 · Log](figures/x40-3a.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。以权限与日志为例，用两句话对比“日志 / 指标”。哪一处体现日志？

Turn purchasing forms into a traceable workflow. Contrast “Log / Metric” in permissions and logs in two sentences. Point to log.

**中阶 · Intermediate**　为权限与日志做一份审批追踪页。把[我的材料]按“日志 / 指标”分列，标出需要同时考虑两者的地方。

Produce this evidence for permissions and logs — approval history. Sort [my material] under “Log / Metric”. Flag a decision that needs both.

**高阶 · Advanced**　作为业务分析师复核[我的审批追踪页]。如果把“日志 / 指标”混用，哪项判断会变？用一个边界例、一项可观察证据解释日志的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my approval history]. Which decision changes if “Log / Metric” are confused? Give a borderline case, an observable test for log and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　日志 / 指标。汇总值用于识别趋势，单条记录用于回查细节。

Log / Metric. Aggregates show trends while event records preserve detail.

[↑ 70.10](#70-10) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-10"></a>

### 最小权限 · Least privilege

[70.10　权限与日志 · Permissions and logs](project-70.md#s10)　·　`40.10`

只授予完成工作所需的最小访问权。<br>
Granting only the access needed to complete the work.

![最小权限 · Least privilege](figures/40-10.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“权限与日志”这一步，用一个小例子说明最小权限。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show least privilege in a small example for permissions and logs. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出审批追踪页，标出最小权限的依据。原练习是“每季度审查一次各角色实际使用的权限”。写出迁移到权限与日志时必须改动的一个假设。

Use [my inputs] to produce this evidence — approval history. Mark an example of least privilege. Compare with the reference exercise “Review each role’s actually used permissions quarterly”. Which assumption changes for permissions and logs?

**高阶 · Advanced**　请以业务分析师的视角审查[我的审批追踪页]。按“只授予完成工作所需的最小访问权”判断最小权限是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my approval history] for least privilege. Apply this definition — Granting only the access needed to complete the work. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　长期积累的多余权限会成为横向移动通道。

Accumulated excess permissions become lateral-movement paths.

[↑ 70.10](#70-10) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-13"></a>

### 二次确认 · Secondary verification

[70.10　权限与日志 · Permissions and logs](project-70.md#s10)　·　`40.13`

通过独立渠道核实可疑请求。<br>
Checking a suspicious request through an independent channel.

![二次确认 · Secondary verification](figures/40-13.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“权限与日志”这一步，用一个小例子说明二次确认。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show secondary verification in a small example for permissions and logs. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出审批追踪页，标出二次确认的依据。原练习是“使用自己从官方渠道独立查到的联系方式核实请求”。写出迁移到权限与日志时必须改动的一个假设。

Use [my inputs] to produce this evidence — approval history. Mark an example of secondary verification. Compare with the reference exercise “Verify requests using contact details independently obtained from the official source”. Which assumption changes for permissions and logs?

**高阶 · Advanced**　请以业务分析师的视角审查[我的审批追踪页]。按“通过独立渠道核实可疑请求”判断二次确认是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my approval history] for secondary verification. Apply this definition — Checking a suspicious request through an independent channel. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　单凭来电信息容易落入仿冒账户陷阱。

Relying on one incoming message invites spoofed-account traps.

[↑ 70.10](#70-10) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="70-11"></a>

## 70.11　接口与重复提交 · Integration and duplicates

**本节交付 · Deliverable**　重放导入结果 · import replay

[接口端点 · API endpoint](#t61-23) · [幂等性 · Idempotency](#06-04) · [契约测试 · Contract test](#06-14) · [幂等性 · Idempotency](#11-11)

<a id="t61-23"></a>

### 接口端点 · API endpoint

[70.11　接口与重复提交 · Integration and duplicates](project-70.md#s11)　·　`T61.23`

服务为某种操作提供的具体地址。<br>
An address for a service operation.

![接口端点 · API endpoint](figures/px-61-23.png)

读取 → 书目 → 列表 · GET → Books → List

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。用“读取 → 书目 → 列表”演示接口端点，让我指出在哪一步可以看出效果。

Turn purchasing forms into a traceable workflow. Show API endpoint with “GET → Books → List”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对接口与重复提交，把“读取 → 书目 → 列表”换成[我的材料]里的例子。保留接口端点的关键关系，做出重放导入结果并标一处可能失败的地方。

For integration and duplicates, adapt “GET → Books → List” to [my material]. Show how API endpoint works in the new case. Produce this evidence — import replay. Mark one possible failure.

**高阶 · Advanced**　作为业务分析师，审查[我的重放导入结果]中的接口端点。已知“同一路径的不同动作需要区分”。为无记录、请求失败和合法空列表分别写响应与前端文案。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a business analyst, review API endpoint in [my import replay]. Use this criterion — Separate actions sharing one path. Specify missing records, failed requests and valid empty lists with corresponding UI copy. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　同一路径的不同动作需要区分。

Separate actions sharing one path.

[↑ 70.11](#70-11) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-04"></a>

### 幂等性 · Idempotency

[70.11　接口与重复提交 · Integration and duplicates](project-70.md#s11)　·　`06.04`

同一请求重复发送产生相同结果。<br>
Repeating a request yields the same result.

![幂等性 · Idempotency](figures/06-04.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“接口与重复提交”这一步，用一个小例子说明幂等性。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show idempotency in a small example for integration and duplicates. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出重放导入结果，标出幂等性的依据。原练习是“给写操作加唯一键防止重复提交”。写出迁移到接口与重复提交时必须改动的一个假设。

Use [my inputs] to produce this evidence — import replay. Mark an example of idempotency. Compare with the reference exercise “Add unique keys to writes to prevent duplicate submissions”. Which assumption changes for integration and duplicates?

**高阶 · Advanced**　请以业务分析师的视角审查[我的重放导入结果]。按“同一请求重复发送产生相同结果”判断幂等性是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my import replay] for idempotency. Apply this definition — Repeating a request yields the same result. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　网络重试造成重复扣款或重复记录。

Network retries cause duplicate charges or records.

[↑ 70.11](#70-11) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-14"></a>

### 契约测试 · Contract test

[70.11　接口与重复提交 · Integration and duplicates](project-70.md#s11)　·　`06.14`

验证提供方与消费方约定一致的测试。<br>
Test verifying provider and consumer agree on contract.

![契约测试 · Contract test](figures/06-14.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“接口与重复提交”这一步，用一个小例子说明契约测试。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show contract test in a small example for integration and duplicates. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出重放导入结果，标出契约测试的依据。原练习是“用 OpenAPI 规范生成客户端桩做集成校验”。写出迁移到接口与重复提交时必须改动的一个假设。

Use [my inputs] to produce this evidence — import replay. Mark an example of contract test. Compare with the reference exercise “Generate client stubs from OpenAPI spec for integration checks”. Which assumption changes for integration and duplicates?

**高阶 · Advanced**　请以业务分析师的视角审查[我的重放导入结果]。按“验证提供方与消费方约定一致的测试”判断契约测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my import replay] for contract test. Apply this definition — Test verifying provider and consumer agree on contract. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　接口悄悄改字段名导致线上调用静默失败。

Silent field renames cause silent production call failures.

[↑ 70.11](#70-11) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-11"></a>

### 幂等性 · Idempotency

[70.11　接口与重复提交 · Integration and duplicates](project-70.md#s11)　·　`11.11`

同一操作重复执行结果不变的特性。<br>
The property that repeating an operation yields the same result.

![幂等性 · Idempotency](figures/11-11.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“接口与重复提交”这一步，用一个小例子说明幂等性。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show idempotency in a small example for integration and duplicates. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出重放导入结果，标出幂等性的依据。原练习是“以表单提交编号为唯一键，重试时返回已有记录”。写出迁移到接口与重复提交时必须改动的一个假设。

Use [my inputs] to produce this evidence — import replay. Mark an example of idempotency. Compare with the reference exercise “Use the submission ID as a unique key and return the existing row on retries”. Which assumption changes for integration and duplicates?

**高阶 · Advanced**　请以业务分析师的视角审查[我的重放导入结果]。按“同一操作重复执行结果不变的特性”判断幂等性是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my import replay] for idempotency. Apply this definition — The property that repeating an operation yields the same result. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　重试不应把一个报名者登记两次。

A retry should not create two registrations.

[↑ 70.11](#70-11) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="70-12"></a>

## 70.12　历史数据迁移 · Data migration

**本节交付 · Deliverable**　迁移差异清单 · migration diff

[数据迁移 · Schema migration](#t61-24) · [外键约束 · Foreign key constraint](#06-08) · [脏数据标记 · Dirty flag](#06-15) · [差异清单 · Delta list](#10-03)

<a id="t61-24"></a>

### 数据迁移 · Schema migration

[70.12　历史数据迁移 · Data migration](project-70.md#s12)　·　`T61.24`

按版本逐步改变数据结构。<br>
Change a data structure in versioned steps.

![数据迁移 · Schema migration](figures/px-61-24.png)

旧表 → 补语言列 → 新表 · v1 → Locale → v2

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。用“旧表 → 补语言列 → 新表”演示数据迁移，让我指出在哪一步可以看出效果。

Turn purchasing forms into a traceable workflow. Show schema migration with “v1 → Locale → v2”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对历史数据迁移，把“旧表 → 补语言列 → 新表”换成[我的材料]里的例子。保留数据迁移的关键关系，做出迁移差异清单并标一处可能失败的地方。

For data migration, adapt “v1 → Locale → v2” to [my material]. Show how schema migration works in the new case. Produce this evidence — migration diff. Mark one possible failure.

**高阶 · Advanced**　作为业务分析师，审查[我的迁移差异清单]中的数据迁移。已知“旧记录也要有可解释的默认值”。给旧记录补充语言字段，列出迁移前后条数与缺译处理。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a business analyst, review schema migration in [my migration diff]. Use this criterion — Old rows need a meaningful default. Add a language field to legacy rows. Reconcile counts and handle missing translations. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　旧记录也要有可解释的默认值。

Old rows need a meaningful default.

[↑ 70.12](#70-12) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-08"></a>

### 外键约束 · Foreign key constraint

[70.12　历史数据迁移 · Data migration](project-70.md#s12)　·　`06.08`

强制子表引用值必须存在于父表。<br>
Enforcing child table references exist in parent table.

![外键约束 · Foreign key constraint](figures/06-08.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“历史数据迁移”这一步，用一个小例子说明外键约束。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show foreign key constraint in a small example for data migration. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出迁移差异清单，标出外键约束的依据。原练习是“用订单和顾客的示例核对引用关系，列出找不到父记录的行，勿修改数据”。写出迁移到历史数据迁移时必须改动的一个假设。

Use [my inputs] to produce this evidence — migration diff. Mark an example of foreign key constraint. Compare with the reference exercise “Use a sample of orders and customers to find missing parent rows without changing data”. Which assumption changes for data migration?

**高阶 · Advanced**　请以业务分析师的视角审查[我的迁移差异清单]。按“强制子表引用值必须存在于父表”判断外键约束是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my migration diff] for foreign key constraint. Apply this definition — Enforcing child table references exist in parent table. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　迁移时漏掉父记录会使订单失去可追溯的归属。

A missing parent record can make orders impossible to trace.

[↑ 70.12](#70-12) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-15"></a>

### 脏数据标记 · Dirty flag

[70.12　历史数据迁移 · Data migration](project-70.md#s12)　·　`06.15`

标识某行存在异常需人工复核的字段。<br>
Field marking a row as anomalous for manual review.

![脏数据标记 · Dirty flag](figures/06-15.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“历史数据迁移”这一步，用一个小例子说明脏数据标记。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show dirty flag in a small example for data migration. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出迁移差异清单，标出脏数据标记的依据。原练习是“按列定义有效范围，保留原值，把超出范围的记录单列复核”。写出迁移到历史数据迁移时必须改动的一个假设。

Use [my inputs] to produce this evidence — migration diff. Mark an example of dirty flag. Compare with the reference exercise “Define a valid range per field and preserve original values while flagging exceptions”. Which assumption changes for data migration?

**高阶 · Advanced**　请以业务分析师的视角审查[我的迁移差异清单]。按“标识某行存在异常需人工复核的字段”判断脏数据标记是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my migration diff] for dirty flag. Apply this definition — Field marking a row as anomalous for manual review. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直接删除异常行丢失了可追溯的证据。

Deleting anomalies loses traceable evidence.

[↑ 70.12](#70-12) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="10-03"></a>

### 差异清单 · Delta list

[70.12　历史数据迁移 · Data migration](project-70.md#s12)　·　`10.03`

逐条列出两份文件的增删改。<br>
Itemized additions, deletions and changes between files.

![差异清单 · Delta list](figures/10-03.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“历史数据迁移”这一步，用一个小例子说明差异清单。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show delta list in a small example for data migration. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出迁移差异清单，标出差异清单的依据。原练习是“按条款编号并列两版并标出改动”。写出迁移到历史数据迁移时必须改动的一个假设。

Use [my inputs] to produce this evidence — migration diff. Mark an example of delta list. Compare with the reference exercise “Align clauses by number and mark every change”. Which assumption changes for data migration?

**高阶 · Advanced**　请以业务分析师的视角审查[我的迁移差异清单]。按“逐条列出两份文件的增删改”判断差异清单是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my migration diff] for delta list. Apply this definition — Itemized additions, deletions and changes between files. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　漏掉被移动而非删除的条款会误判。

Moved clauses can be mistaken for deletions.

[↑ 70.12](#70-12) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="70-13"></a>

## 70.13　运营报表 · Operations reporting

**本节交付 · Deliverable**　未结订单报表 · open orders

[数据血缘 · Data lineage](#t88-01) · [数据粒度 · Data grain](#t88-02) · [下钻 · Drill-down](#t88-05) · [指标口径 · Metric definition](#38-01)

<a id="t88-01"></a>

### 数据血缘 · Data lineage

[70.13　运营报表 · Operations reporting](project-70.md#s13)　·　`T88.01`

展示从原始来源到指标的变换链。<br>
Trace transformations from source to metric.

![数据血缘 · Data lineage](figures/px-88-01.png)

明细 → 按周 → 看板 · Rows → Group → Chart

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。用“明细 → 按周 → 看板”演示数据血缘，让我指出在哪一步可以看出效果。

Turn purchasing forms into a traceable workflow. Show data lineage with “Rows → Group → Chart”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对运营报表，把“明细 → 按周 → 看板”换成[我的材料]里的例子。保留数据血缘的关键关系，做出未结订单报表并标一处可能失败的地方。

For operations reporting, adapt “Rows → Group → Chart” to [my material]. Show how data lineage works in the new case. Produce this evidence — open orders. Mark one possible failure.

**高阶 · Advanced**　作为业务分析师，审查[我的未结订单报表]中的数据血缘。已知“指标异常时能定位受影响步骤”。从周报数字回查到被排除的取消记录。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a business analyst, review data lineage in [my open orders]. Use this criterion — Locate the first affected transformation. Trace a weekly total to the excluded cancellation. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　指标异常时能定位受影响步骤。

Locate the first affected transformation.

[↑ 70.13](#70-13) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="t88-02"></a>

### 数据粒度 · Data grain

[70.13　运营报表 · Operations reporting](project-70.md#s13)　·　`T88.02`

说明一行代表的最小业务单位。<br>
Define the unit represented by a row.

![数据粒度 · Data grain](figures/px-88-02.png)

一人 → 两次 → 两行 · 1 user → 2 loans → 2 rows

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。用“一人 → 两次 → 两行”演示数据粒度，让我指出在哪一步可以看出效果。

Turn purchasing forms into a traceable workflow. Show data grain with “1 user → 2 loans → 2 rows”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对运营报表，把“一人 → 两次 → 两行”换成[我的材料]里的例子。保留数据粒度的关键关系，做出未结订单报表并标一处可能失败的地方。

For operations reporting, adapt “1 user → 2 loans → 2 rows” to [my material]. Show how data grain works in the new case. Produce this evidence — open orders. Mark one possible failure.

**高阶 · Advanced**　作为业务分析师，审查[我的未结订单报表]中的数据粒度。已知“数行与数人回答不同问题”。把同一人两次借阅按人和按笔分别统计。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a business analyst, review data grain in [my open orders]. Use this criterion — Rows and people answer different questions. Count a repeat borrower by person and by loan. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　数行与数人回答不同问题。

Rows and people answer different questions.

[↑ 70.13](#70-13) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="t88-05"></a>

### 下钻 · Drill-down

[70.13　运营报表 · Operations reporting](project-70.md#s13)　·　`T88.05`

从汇总逐级进入组成明细。<br>
Move from totals into underlying detail.

![下钻 · Drill-down](figures/px-88-05.png)

月份 → 周 → 借阅 · Month → Week → Loan

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。用“月份 → 周 → 借阅”演示下钻，让我指出在哪一步可以看出效果。

Turn purchasing forms into a traceable workflow. Show drill-down with “Month → Week → Loan”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对运营报表，把“月份 → 周 → 借阅”换成[我的材料]里的例子。保留下钻的关键关系，做出未结订单报表并标一处可能失败的地方。

For operations reporting, adapt “Month → Week → Loan” to [my material]. Show how drill-down works in the new case. Produce this evidence — open orders. Mark one possible failure.

**高阶 · Advanced**　作为业务分析师，审查[我的未结订单报表]中的下钻。已知“要保留上一层筛选条件”。从月切到周再到明细，保留站点筛选。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a business analyst, review drill-down in [my open orders]. Use this criterion — Preserve parent filters. Preserve the site filter from month to week to records. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　要保留上一层筛选条件。

Preserve parent filters.

[↑ 70.13](#70-13) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="38-01"></a>

### 指标口径 · Metric definition

[70.13　运营报表 · Operations reporting](project-70.md#s13)　·　`38.01`

同一指标在各部门的统一定义与计算规则。<br>
The shared definition and calculation rule for a metric across teams.

![指标口径 · Metric definition](figures/38-01.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“运营报表”这一步，用一个小例子说明指标口径。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show metric definition in a small example for operations reporting. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出未结订单报表，标出指标口径的依据。原练习是“把每个指标的分子分母和过滤条件写进指标字典”。写出迁移到运营报表时必须改动的一个假设。

Use [my inputs] to produce this evidence — open orders. Mark an example of metric definition. Compare with the reference exercise “Document numerator, denominator, and filters in a metric dictionary”. Which assumption changes for operations reporting?

**高阶 · Advanced**　请以业务分析师的视角审查[我的未结订单报表]。按“同一指标在各部门的统一定义与计算规则”判断指标口径是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my open orders] for metric definition. Apply this definition — The shared definition and calculation rule for a metric across teams. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　口径不一致会让同一数字在不同报表里互相矛盾。

Inconsistent definitions make the same number disagree across reports.

[↑ 70.13](#70-13) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="70-14"></a>

## 70.14　用户走查 · User walkthrough

**本节交付 · Deliverable**　岗位验收签注 · user sign-off notes

[用户验收测试 · UAT](#t70-04) · [验收标准 · Acceptance criteria](#21-12) · [端到端测试 · End-to-end test](#o16-68)

<a id="t70-04"></a>

### 用户验收测试 · UAT

[70.14　用户走查 · User walkthrough](project-70.md#s14)　·　`T70.04`

业务使用者按真实任务检验系统。<br>
Business users verify actual task outcomes.

![用户验收测试 · UAT](figures/px-70-04.png)

用户 → 收货 → 签收 · Clerk → Receive → Sign-off

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。用“用户 → 收货 → 签收”演示用户验收测试，让我指出在哪一步可以看出效果。

Turn purchasing forms into a traceable workflow. Show UAT with “Clerk → Receive → Sign-off”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对用户走查，把“用户 → 收货 → 签收”换成[我的材料]里的例子。保留用户验收测试的关键关系，做出岗位验收签注并标一处可能失败的地方。

For user walkthrough, adapt “Clerk → Receive → Sign-off” to [my material]. Show how UAT works in the new case. Produce this evidence — user sign-off notes. Mark one possible failure.

**高阶 · Advanced**　作为业务分析师，审查[我的岗位验收签注]中的用户验收测试。已知“技术通过不能回答流程是否好用”。让实际收货岗位独立录入一次部分到货。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a business analyst, review UAT in [my user sign-off notes]. Use this criterion — Technical tests cannot establish workflow fit. Ask a receiver to record a partial receipt unassisted. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　技术通过不能回答流程是否好用。

Technical tests cannot establish workflow fit.

[↑ 70.14](#70-14) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="21-12"></a>

### 验收标准 · Acceptance criteria

[70.14　用户走查 · User walkthrough](project-70.md#s14)　·　`21.12`

交付物必须满足的可验证条件清单。<br>
Verifiable conditions a deliverable must meet.

![验收标准 · Acceptance criteria](figures/21-12.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“用户走查”这一步，用一个小例子说明验收标准。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show acceptance criteria in a small example for user walkthrough. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出岗位验收签注，标出验收标准的依据。原练习是“在合同附件里逐条写明可测试的指标”。写出迁移到用户走查时必须改动的一个假设。

Use [my inputs] to produce this evidence — user sign-off notes. Mark an example of acceptance criteria. Compare with the reference exercise “Write testable metrics as contract annex items”. Which assumption changes for user walkthrough?

**高阶 · Advanced**　请以业务分析师的视角审查[我的岗位验收签注]。按“交付物必须满足的可验证条件清单”判断验收标准是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my user sign-off notes] for acceptance criteria. Apply this definition — Verifiable conditions a deliverable must meet. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　模糊的验收描述会在付款时引发争议。

Vague acceptance language invites payment disputes later.

[↑ 70.14](#70-14) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-68"></a>

### 端到端测试 · End-to-end test

[70.14　用户走查 · User walkthrough](project-70.md#s14)　·　`o16.68`

从用户操作到最终结果。<br>
Full user journey test.

![端到端测试 · End-to-end test](../06-编程与数据/16-小工具开发/figures/16-68.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「端到端测试」，验证最后显示文件名。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “End-to-end test”. Check last visible filename. Show the key step and its result.

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“用户走查”这一步，用一个小例子说明端到端测试。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show end-to-end test in a small example for user walkthrough. Name a clue I can find in the result.

**中阶 · Intermediate**　把“从用户操作到最终结果”用在[我的岗位验收签注]里。给出运用端到端测试之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my user sign-off notes] — Full user journey test. Show before and after versions for end-to-end test. Mark one change and explain how to check it.

**高阶 · Advanced**　请以业务分析师的视角审查[我的岗位验收签注]。按“从用户操作到最终结果”判断端到端测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my user sign-off notes] for end-to-end test. Apply this definition — Full user journey test. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 内部通过仍可能显示错。

In the illustrated case — Internal success can misrender.

[↑ 70.14](#70-14) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="70-15"></a>

## 70.15　新旧系统核对 · Dual operation

**本节交付 · Deliverable**　并行期差额表 · parallel run differences

[并行运行 · Parallel run](#t70-05) · [空跑 · Dry run](#t87-03)

<a id="t70-05"></a>

### 并行运行 · Parallel run

[70.15　新旧系统核对 · Dual operation](project-70.md#s15)　·　`T70.05`

新旧流程短期处理同一批样例。<br>
Run old and new processes side by side.

![并行运行 · Parallel run](figures/px-70-05.png)

同批 → 两套表 → 差异 · Batch → A + B → Diff

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。用“同批 → 两套表 → 差异”演示并行运行，让我指出在哪一步可以看出效果。

Turn purchasing forms into a traceable workflow. Show parallel run with “Batch → A + B → Diff”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对新旧系统核对，把“同批 → 两套表 → 差异”换成[我的材料]里的例子。保留并行运行的关键关系，做出并行期差额表并标一处可能失败的地方。

For dual operation, adapt “Batch → A + B → Diff” to [my material]. Show how parallel run works in the new case. Produce this evidence — parallel run differences. Mark one possible failure.

**高阶 · Advanced**　作为业务分析师，审查[我的并行期差额表]中的并行运行。已知“同批数据便于发现迁移遗漏”。给新旧系统同一张冲销单，核对余额。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a business analyst, review parallel run in [my parallel run differences]. Use this criterion — Matched batches reveal migration gaps. Post the same reversal to both systems and reconcile. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　同批数据便于发现迁移遗漏。

Matched batches reveal migration gaps.

[↑ 70.15](#70-15) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="t87-03"></a>

### 空跑 · Dry run

[70.15　新旧系统核对 · Dual operation](project-70.md#s15)　·　`T87.03`

只预演拟发生的变化而不实际写入。<br>
Preview proposed changes without applying them.

![空跑 · Dry run](figures/px-87-03.png)

样本 → 预演 → 零写入 · Input → Preview → 0 writes

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。用“样本 → 预演 → 零写入”演示空跑，让我指出在哪一步可以看出效果。

Turn purchasing forms into a traceable workflow. Show dry run with “Input → Preview → 0 writes”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对新旧系统核对，把“样本 → 预演 → 零写入”换成[我的材料]里的例子。保留空跑的关键关系，做出并行期差额表并标一处可能失败的地方。

For dual operation, adapt “Input → Preview → 0 writes” to [my material]. Show how dry run works in the new case. Produce this evidence — parallel run differences. Mark one possible failure.

**高阶 · Advanced**　作为业务分析师，审查[我的并行期差额表]中的空跑。已知“先看影响范围可避免批量误改”。列出将写入的文件与收件人，保持发送关闭。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a business analyst, review dry run in [my parallel run differences]. Use this criterion — Inspect scope before bulk changes. Preview output files and recipients with sending disabled. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　先看影响范围可避免批量误改。

Inspect scope before bulk changes.

[↑ 70.15](#70-15) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="70-16"></a>

## 70.16　培训与切换 · Training and cutover

**本节交付 · Deliverable**　切换责任表 · cutover owners

[切换窗口 · Cutover window](#t70-06) · [迁移窗口 · Migration window](#05-17) · [培训记录 · Training record](#54-11) · [交接清单 · Handover checklist](#20-14)

<a id="t70-06"></a>

### 切换窗口 · Cutover window

[70.16　培训与切换 · Training and cutover](project-70.md#s16)　·　`T70.06`

约定旧流程结束和新流程接管的时段。<br>
Plan the handover period between systems.

![切换窗口 · Cutover window](figures/px-70-06.png)

冻结 → 核对 → 接管 · Freeze → Check → Switch

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。用“冻结 → 核对 → 接管”演示切换窗口，让我指出在哪一步可以看出效果。

Turn purchasing forms into a traceable workflow. Show cutover window with “Freeze → Check → Switch”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对培训与切换，把“冻结 → 核对 → 接管”换成[我的材料]里的例子。保留切换窗口的关键关系，做出切换责任表并标一处可能失败的地方。

For training and cutover, adapt “Freeze → Check → Switch” to [my material]. Show how cutover window works in the new case. Produce this evidence — cutover owners. Mark one possible failure.

**高阶 · Advanced**　作为业务分析师，审查[我的切换责任表]中的切换窗口。已知“明确时间可避免双重记账”。指定最后一张旧单和第一张新单，防止重记。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a business analyst, review cutover window in [my cutover owners]. Use this criterion — Precise timing helps prevent double posting. Name the last legacy order and first new order to prevent overlap. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　明确时间可避免双重记账。

Precise timing helps prevent double posting.

[↑ 70.16](#70-16) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-17"></a>

### 迁移窗口 · Migration window

[70.16　培训与切换 · Training and cutover](project-70.md#s16)　·　`05.17`

旧产品停止服务前给用户搬家的时间段。<br>
The period before sunset when users can move data.

![迁移窗口 · Migration window](figures/05-17.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“培训与切换”这一步，用一个小例子说明迁移窗口。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show migration window in a small example for training and cutover. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出切换责任表，标出迁移窗口的依据。原练习是“发邮件告知最后导出日期并提供模板”。写出迁移到培训与切换时必须改动的一个假设。

Use [my inputs] to produce this evidence — cutover owners. Mark an example of migration window. Compare with the reference exercise “Email the final export date and attach a template”. Which assumption changes for training and cutover?

**高阶 · Advanced**　请以业务分析师的视角审查[我的切换责任表]。按“旧产品停止服务前给用户搬家的时间段”判断迁移窗口是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my cutover owners] for migration window. Apply this definition — The period before sunset when users can move data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　窗口太短会让大客户数据丢失引发纠纷。

Too short a window risks data loss and client disputes.

[↑ 70.16](#70-16) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="54-11"></a>

### 培训记录 · Training record

[70.16　培训与切换 · Training and cutover](project-70.md#s16)　·　`54.11`

按角色和版本保留完成情况的记录。<br>
A log of completion by role and version.

![培训记录 · Training record](figures/54-11.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“培训与切换”这一步，用一个小例子说明培训记录。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show training record in a small example for training and cutover. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出切换责任表，标出培训记录的依据。原练习是“按岗位分配学习材料并留存完成记录”。写出迁移到培训与切换时必须改动的一个假设。

Use [my inputs] to produce this evidence — cutover owners. Mark an example of training record. Compare with the reference exercise “Assign role-based materials and keep completion records”. Which assumption changes for training and cutover?

**高阶 · Advanced**　请以业务分析师的视角审查[我的切换责任表]。按“按角色和版本保留完成情况的记录”判断培训记录是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my cutover owners] for training record. Apply this definition — A log of completion by role and version. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　缺少岗位针对性培训会让高风险环节无人把关。

Generic training leaves high-risk steps unmonitored.

[↑ 70.16](#70-16) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="20-14"></a>

### 交接清单 · Handover checklist

[70.16　培训与切换 · Training and cutover](project-70.md#s16)　·　`20.14`

确保工作平稳移交的文档。<br>
Documentation ensuring smooth work transfer.

![交接清单 · Handover checklist](figures/20-14.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“培训与切换”这一步，用一个小例子说明交接清单。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show handover checklist in a small example for training and cutover. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出切换责任表，标出交接清单的依据。原练习是“逐项写明未完成事项与对接人”。写出迁移到培训与切换时必须改动的一个假设。

Use [my inputs] to produce this evidence — cutover owners. Mark an example of handover checklist. Compare with the reference exercise “List open items and contact owners”. Which assumption changes for training and cutover?

**高阶 · Advanced**　请以业务分析师的视角审查[我的切换责任表]。按“确保工作平稳移交的文档”判断交接清单是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my cutover owners] for handover checklist. Apply this definition — Documentation ensuring smooth work transfer. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　遗漏交接会造成责任真空。

Missed handover creates accountability gaps.

[↑ 70.16](#70-16) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="70-17"></a>

## 70.17　恢复与追踪 · Recovery and tracking

**本节交付 · Deliverable**　回退后核对表 · post-rollback checks

[事后复盘 · Post-incident review](#40-07) · [恢复演练 · Recovery drill](#40-08) · [恢复验证 · Restore verification](#t86-04) · [经验教训库 · Lessons learned repository](#21-13)

<a id="40-07"></a>

### 事后复盘 · Post-incident review

[70.17　恢复与追踪 · Recovery and tracking](project-70.md#s17)　·　`40.07`

事故结束后分析原因与改进措施。<br>
Analyzing causes and improvements after an incident ends.

![事后复盘 · Post-incident review](figures/40-07.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“恢复与追踪”这一步，用一个小例子说明事后复盘。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show post-incident review in a small example for recovery and tracking. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出回退后核对表，标出事后复盘的依据。原练习是“让当事工程师陈述时间线再讨论对策”。写出迁移到恢复与追踪时必须改动的一个假设。

Use [my inputs] to produce this evidence — post-rollback checks. Mark an example of post-incident review. Compare with the reference exercise “Have the involved engineer present the timeline before discussing actions”. Which assumption changes for recovery and tracking?

**高阶 · Advanced**　请以业务分析师的视角审查[我的回退后核对表]。按“事故结束后分析原因与改进措施”判断事后复盘是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my post-rollback checks] for post-incident review. Apply this definition — Analyzing causes and improvements after an incident ends. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　先追责会让关键细节在复盘中被隐瞒。

Assigning blame first hides critical details during review.

[↑ 70.17](#70-17) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-08"></a>

### 恢复演练 · Recovery drill

[70.17　恢复与追踪 · Recovery and tracking](project-70.md#s17)　·　`40.08`

定期验证备份能否真正还原的过程。<br>
Periodically verifying that backups can actually be restored.

![恢复演练 · Recovery drill](figures/40-08.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“恢复与追踪”这一步，用一个小例子说明恢复演练。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show recovery drill in a small example for recovery and tracking. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出回退后核对表，标出恢复演练的依据。原练习是“根据隔离测试环境的还原记录核对完整性与耗时”。写出迁移到恢复与追踪时必须改动的一个假设。

Use [my inputs] to produce this evidence — post-rollback checks. Mark an example of recovery drill. Compare with the reference exercise “Review integrity and elapsed time in an isolated test restore log”. Which assumption changes for recovery and tracking?

**高阶 · Advanced**　请以业务分析师的视角审查[我的回退后核对表]。按“定期验证备份能否真正还原的过程”判断恢复演练是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my post-rollback checks] for recovery drill. Apply this definition — Periodically verifying that backups can actually be restored. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　从未演练的备份可能在关键时刻无法读取。

Undrilled backups may fail to read at the critical moment.

[↑ 70.17](#70-17) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="t86-04"></a>

### 恢复验证 · Restore verification

[70.17　恢复与追踪 · Recovery and tracking](project-70.md#s17)　·　`T86.04`

把副本恢复到隔离位置并检查是否可用。<br>
Restore to an isolated location and verify usability.

![恢复验证 · Restore verification](figures/px-86-04.png)

副本 → 空目录 → 打开 · Copy → Empty → Open

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。用“副本 → 空目录 → 打开”演示恢复验证，让我指出在哪一步可以看出效果。

Turn purchasing forms into a traceable workflow. Show restore verification with “Copy → Empty → Open”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对恢复与追踪，把“副本 → 空目录 → 打开”换成[我的材料]里的例子。保留恢复验证的关键关系，做出回退后核对表并标一处可能失败的地方。

For recovery and tracking, adapt “Copy → Empty → Open” to [my material]. Show how restore verification works in the new case. Produce this evidence — post-rollback checks. Mark one possible failure.

**高阶 · Advanced**　作为业务分析师，审查[我的回退后核对表]中的恢复验证。已知“有备份记录不代表内容可读”。还原三份样图后逐一打开并比对版本。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a business analyst, review restore verification in [my post-rollback checks]. Use this criterion — Backup logs cannot prove readability. Open all three restored images and compare versions. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　有备份记录不代表内容可读。

Backup logs cannot prove readability.

[↑ 70.17](#70-17) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

<a id="21-13"></a>

### 经验教训库 · Lessons learned repository

[70.17　恢复与追踪 · Recovery and tracking](project-70.md#s17)　·　`21.13`

记录项目成败原因供后续复用的文档集。<br>
A document set capturing why things worked or failed.

![经验教训库 · Lessons learned repository](figures/21-13.png)

**初阶 · Beginner**　把纸面采购转成可追踪的审批流程。在“恢复与追踪”这一步，用一个小例子说明经验教训库。指出我能在成品中找到的线索。

Turn purchasing forms into a traceable workflow. Show lessons learned repository in a small example for recovery and tracking. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出回退后核对表，标出经验教训库的依据。原练习是“结项会上让每位成员写一条改进建议”。写出迁移到恢复与追踪时必须改动的一个假设。

Use [my inputs] to produce this evidence — post-rollback checks. Mark an example of lessons learned repository. Compare with the reference exercise “Ask every member to write one improvement note at closure”. Which assumption changes for recovery and tracking?

**高阶 · Advanced**　请以业务分析师的视角审查[我的回退后核对表]。按“记录项目成败原因供后续复用的文档集”判断经验教训库是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a business analyst, review [my post-rollback checks] for lessons learned repository. Apply this definition — A document set capturing why things worked or failed. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　不复盘同类错误会在下一个项目重演。

Without retrospectives the same mistakes repeat next cycle.

[↑ 70.17](#70-17) · [项目 · Project](project-70.md) · [总目录 · All studios](PROJECTS.md)

[70　企业数字化系统 · Enterprise systems](project-70.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p70)

[70.01–70.17](cards-70-1.md)
