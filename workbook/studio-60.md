<a id="start"></a>

# 60　现场服务、维修与设施管理 · Field service, repairs & facilities　/　工作室 · Studio

[全部工作室 · All studios](STUDIOS.md)　/　[原分区 · Original](60.md)　/　[11 项练习 · Labs](#tasks)　/　[研究 · Research](#reading)　/　[评分 · Review](STUDIOS.md#review)

**工单验收 · Service acceptance**　遮住图底的结论，先写下 A、B 分别支持什么判断。
Cover the conclusion. What can you infer from A and B separately?

![工单验收 · Service acceptance — 工单 24 · Ticket 24 · A 已派单 · Assigned · B 未验收 · Not signed off · 派工记录只能支持“已安排”这一判断。 · Assignment alone supports only a scheduling claim.](figures/studio-60.png)

<a id="courses"></a>

## 两份资料怎样一起用 · Reading two teaching resources together

**康奈尔大学 · Cornell University**　[物业运营课程 · Property management operations](https://ecornell.cornell.edu/corporate-programs/courses/hospitality-and-foodservice-management/property-management-operations/)

比较不同维护方式及运营中的资源使用问题。
Compare maintenance approaches and resource use in property operations.

**麻省理工学院 · MIT**　[项目管理课表 · Project management calendar](https://ocw.mit.edu/courses/1-040-project-management-spring-2004/pages/calendar/)

课表从确定性排程推进到概率排程，再涉及风险与质量监控。
Deterministic and probabilistic scheduling lead into risk and quality monitoring.

**课程分析 · Analysis**

设施运营用完工状态跟踪服务，项目排程解释等待。拆出等件、等人和等验收的时间，找出仍缺记录的一段。
Operations tracks service state. Scheduling explains delays. Split waits for parts, staff and sign-off and identify unrecorded time.

**课堂评议 · Critique**

只看已有的工单和验收记录。报修、完成和恢复可用是三个时点，哪项记录能证明最后一步？
Use existing work orders and sign-off records only. Reporting, completion and restored use are distinct times. What documents the last step?

**两轮提交 · Two submissions**

1. 输出可交接的记录，区分已观察现象和原因假设。
   Prepare a handover separating observations from possible causes.
2. 用工单号追踪接报、现场核实和回访，不在缺少诊断时建议拆修。
   Trace intake, inspection and follow-up by ticket ID. Do not suggest disassembly without diagnosis.

本页的变式、数据和评议由本项目设计。图示用于理解术语，练习可以另换场景。研究只提供方法参考。
The variants, data and critiques are original teaching examples. Diagrams illustrate concepts and may use a different scene. Readings inform the method.

<a id="tasks"></a>

## 选一项练习 · Choose a lab

| ID | 任务 · Task | 只改一件事 · Change one condition |
| --- | --- | --- |
| 60.01 | [报修受理与现象澄清 · Service intake and triage](#t60-01) | 两位报修人描述不同 · Two reports disagree |
| 60.02 | [设备档案与保修记录 · Equipment and warranty files](#t60-02) | 设备编号重复 · Asset ID repeated |
| 60.03 | [故障时间线与复现记录 · Incident and reproduction logs](#t60-03) | 重启时间没有记录 · Restart time missing |
| 60.04 | [说明书检索与型号核对 · Manual and model lookup](#t60-04) | 型号后缀差一位 · Model suffix differs |
| 60.05 | [巡检路线与检查记录 · Inspection routes and logs](#t60-05) | 记录缺巡检人 · Inspector not listed |
| 60.06 | [备件库存与领用记录 · Spare part records](#t60-06) | 同一备件领用两次 · Duplicate parts entry |
| 60.07 | [现场派工与预约协调 · Dispatch and scheduling](#t60-07) | 预约与场地开放冲突 · Access window conflicts |
| 60.08 | [维修报价与客户确认 · Service quotes and signoff](#t60-08) | 同项服务两种计价 · Two price bases |
| 60.09 | [完工验收与回访 · Completion and follow-up](#t60-09) | 签字但未记录结果 · Signature without outcome |
| 60.10 | [物业工单与住户通知 · Property tickets and notices](#t60-10) | 公告未标明结束时间 · End time missing |
| 60.11 | [场馆开放与设施维护 · Venue maintenance](#t60-11) | 现场状态晚于线上更新 · Online status leads site |

<a id="reading"></a>

## 研究怎样改变练习 · Research into practice

先选一篇，写下你愿意借用的一种方法和不能套用的一个结论。把这两句附在高阶提示词后。
Choose a reading. Append one method you can borrow and one inference you would withhold to the advanced prompt.

- [R60 工单调度 · Work-order assignment](STUDIO-RESEARCH.md#r60)　园区案例把工单清洗、优先级和人员分派放入决策支持流程。 **课堂应用与边界**　把分派成功和验收通过分开统计。调度模型无法证明设备已经恢复。
  - Campus cases combine record preparation, priorities and staff allocation in decision support. **Application and limits**　Count assignment and acceptance separately. Scheduling cannot certify restoration.
- [R36 库存动态 · Inventory dynamics](STUDIO-RESEARCH.md#r36)　ISOMORPH 将需求、在途货物、积压与补货放入模拟网络。 **课堂应用与边界**　为相同需求改变到货时点。模型轨迹不代表供应商实际承诺。
  - ISOMORPH connects demand, shipments, backlogs and replenishment in a simulated network. **Application and limits**　Shift arrival timing under fixed demand. Simulated paths cannot guarantee supplier delivery.

---

<a id="t60-01"></a>

## 60.01　报修受理与现象澄清 · Service intake and triage

[本章目录 · Tasks](#tasks)　/　[原课中文](60.md#zh-60-01) · [Original EN](60.md#en-60-01)　/　[课程对读 · Courses](#courses)

**故障现象描述 · Fault description**　用户口述的异常表现与触发条件。 The abnormal behavior and trigger conditions as reported by the user.

![故障现象描述 · Fault description — 用户口述的异常表现与触发条件。 The abnormal behavior and trigger conditions as reported by the user.](figures/60-01.png)

**课程方法 · Course lens**　[康奈尔大学 · Cornell University — 物业运营课程 · Property management operations](https://ecornell.cornell.edu/corporate-programs/courses/hospitality-and-foodservice-management/property-management-operations/)

比较不同维护方式及运营中的资源使用问题。 本题用“故障现象描述”检查两人一致与不同的现象。
Compare maintenance approaches and resource use in property operations. For this exercise, use Fault description to examine agreements and differences between reports.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 请用户复述何时何地出现什么异常并记录原话 | 两位报修人描述不同 | 两人一致与不同的现象 |
| Ask the user to repeat when and where the fault appears and record their exact words | Two reports disagree | agreements and differences between reports |

**初阶 · Beginner**

> 我在做「报修受理与现象澄清」。用一个虚构小例子教我什么是“故障现象描述”。请用户复述何时何地出现什么异常并记录原话。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Service intake and triage. Teach me “Fault description” with a small fictional example. Ask the user to repeat when and where the fault appears and record their exact words. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「报修受理与现象澄清」的故障现象描述。A 版先这样做。请用户复述何时何地出现什么异常并记录原话。B 版只改这个条件——两位报修人描述不同。把变化与不变量分列。提交两人一致与不同的现象。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Fault description in Service intake and triage. Version A — Ask the user to repeat when and where the fault appears and record their exact words. Change only this condition in B — Two reports disagree. Compare what changes and what holds. Document agreements and differences between reports. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以现场服务协调人的视角评审「报修受理与现象澄清」。材料为[工单、设备编号、现象与服务范围]。本题要检查故障现象描述。请用户复述何时何地出现什么异常并记录原话。先记录原判断，再引入情境“两位报修人描述不同”。用工单号追踪接报、现场核实和回访，不在缺少诊断时建议拆修。输出可交接的记录，区分已观察现象和原因假设。重点复核两人一致与不同的现象。解释取舍时考虑这一点——跳过现象澄清直接拆机可能修错部件。未实测的部分写成待验证假设。

> Review Service intake and triage in the role of the field service coordinator using fictional or redacted material. Use [Ticket, equipment ID, observations and service scope]. Focus on Fault description. Ask the user to repeat when and where the fault appears and record their exact words. Record the initial decision before the change “Two reports disagree”. Trace intake, inspection and follow-up by ticket ID. Do not suggest disassembly without diagnosis. Prepare a handover separating observations from possible causes. Verify agreements and differences between reports. Justify your decision in light of this observation — Skipping symptom clarification risks repairing the wrong component. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

跳过现象澄清直接拆机可能修错部件。
Skipping symptom clarification risks repairing the wrong component.

**方法借鉴 · Method transfer**　[R60 工单调度 · Work-order assignment](STUDIO-RESEARCH.md#r60)　/　[研究原文 · Source](https://www.mdpi.com/2075-5309/16/14/2862)

把分派成功和验收通过分开统计。调度模型无法证明设备已经恢复。 哪一点也适用于“两位报修人描述不同”的情境？
Count assignment and acceptance separately. Scheduling cannot certify restoration. Which part transfers to the variation “Two reports disagree”?


---

<a id="t60-02"></a>

## 60.02　设备档案与保修记录 · Equipment and warranty files

[本章目录 · Tasks](#tasks)　/　[原课中文](60.md#zh-60-02) · [Original EN](60.md#en-60-02)　/　[课程对读 · Courses](#courses)

**资产台账 · Asset register**　记录设备型号序列号位置与保修期的内部清单。 Internal list recording equipment model, serial number, location, and warranty period.

![资产台账 · Asset register — 记录设备型号序列号位置与保修期的内部清单。 Internal list recording equipment model, serial number, location, and warranty period.](figures/60-02.png)

**课程方法 · Course lens**　[康奈尔大学 · Cornell University — 物业运营课程 · Property management operations](https://ecornell.cornell.edu/corporate-programs/courses/hospitality-and-foodservice-management/property-management-operations/)

比较不同维护方式及运营中的资源使用问题。 本题用“资产台账”检查同号设备的地点与型号。
Compare maintenance approaches and resource use in property operations. For this exercise, use Asset register to examine location and model for duplicate IDs.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 从脱敏台账中匹配虚构设备编号和保修到期日 | 设备编号重复 | 同号设备的地点与型号 |
| Match a fictional device ID to the warranty date in a redacted register | Asset ID repeated | location and model for duplicate IDs |

**初阶 · Beginner**

> 我在做「设备档案与保修记录」。用一个虚构小例子教我什么是“资产台账”。从脱敏台账中匹配虚构设备编号和保修到期日。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Equipment and warranty files. Teach me “Asset register” with a small fictional example. Match a fictional device ID to the warranty date in a redacted register. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「设备档案与保修记录」的资产台账。A 版先这样做。从脱敏台账中匹配虚构设备编号和保修到期日。B 版只改这个条件——设备编号重复。把变化与不变量分列。提交同号设备的地点与型号。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Asset register in Equipment and warranty files. Version A — Match a fictional device ID to the warranty date in a redacted register. Change only this condition in B — Asset ID repeated. Compare what changes and what holds. Document location and model for duplicate IDs. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以现场服务协调人的视角评审「设备档案与保修记录」。材料为[工单、设备编号、现象与服务范围]。本题要检查资产台账。从脱敏台账中匹配虚构设备编号和保修到期日。先记录原判断，再引入情境“设备编号重复”。用工单号追踪接报、现场核实和回访，不在缺少诊断时建议拆修。输出可交接的记录，区分已观察现象和原因假设。重点复核同号设备的地点与型号。解释取舍时考虑这一点——漏查保修期可能让免费维修变成自费。未实测的部分写成待验证假设。

> Review Equipment and warranty files in the role of the field service coordinator using fictional or redacted material. Use [Ticket, equipment ID, observations and service scope]. Focus on Asset register. Match a fictional device ID to the warranty date in a redacted register. Record the initial decision before the change “Asset ID repeated”. Trace intake, inspection and follow-up by ticket ID. Do not suggest disassembly without diagnosis. Prepare a handover separating observations from possible causes. Verify location and model for duplicate IDs. Justify your decision in light of this observation — Missing the warranty date turns a free repair into a paid one. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

漏查保修期可能让免费维修变成自费。
Missing the warranty date turns a free repair into a paid one.

**方法借鉴 · Method transfer**　[R60 工单调度 · Work-order assignment](STUDIO-RESEARCH.md#r60)　/　[研究原文 · Source](https://www.mdpi.com/2075-5309/16/14/2862)

把分派成功和验收通过分开统计。调度模型无法证明设备已经恢复。 哪一点也适用于“设备编号重复”的情境？
Count assignment and acceptance separately. Scheduling cannot certify restoration. Which part transfers to the variation “Asset ID repeated”?


---

<a id="t60-03"></a>

## 60.03　故障时间线与复现记录 · Incident and reproduction logs

[本章目录 · Tasks](#tasks)　/　[原课中文](60.md#zh-60-03) · [Original EN](60.md#en-60-03)　/　[课程对读 · Courses](#courses)

**故障时间线 · Fault timeline**　按时序列出的操作、状态与异常记录。 A chronological account of actions, states and reported faults.

![故障时间线 · Fault timeline — 按时序列出的操作、状态与异常记录。 A chronological account of actions, states and reported faults.](figures/60-03.png)

**课程方法 · Course lens**　[康奈尔大学 · Cornell University — 物业运营课程 · Property management operations](https://ecornell.cornell.edu/corporate-programs/courses/hospitality-and-foodservice-management/property-management-operations/)

比较不同维护方式及运营中的资源使用问题。 本题用“故障时间线”检查未知重启时点的前后记录。
Compare maintenance approaches and resource use in property operations. For this exercise, use Fault timeline to examine observations bracketing unknown restart.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 仅凭已有记录还原发生顺序，缺失步骤标未知 | 重启时间没有记录 | 未知重启时点的前后记录 |
| Reconstruct the sequence from records only and mark missing steps unknown | Restart time missing | observations bracketing unknown restart |

**初阶 · Beginner**

> 我在做「故障时间线与复现记录」。用一个虚构小例子教我什么是“故障时间线”。仅凭已有记录还原发生顺序，缺失步骤标未知。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Incident and reproduction logs. Teach me “Fault timeline” with a small fictional example. Reconstruct the sequence from records only and mark missing steps unknown. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「故障时间线与复现记录」的故障时间线。A 版先这样做。仅凭已有记录还原发生顺序，缺失步骤标未知。B 版只改这个条件——重启时间没有记录。把变化与不变量分列。提交未知重启时点的前后记录。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Fault timeline in Incident and reproduction logs. Version A — Reconstruct the sequence from records only and mark missing steps unknown. Change only this condition in B — Restart time missing. Compare what changes and what holds. Document observations bracketing unknown restart. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以现场服务协调人的视角评审「故障时间线与复现记录」。材料为[工单、设备编号、现象与服务范围]。本题要检查故障时间线。仅凭已有记录还原发生顺序，缺失步骤标未知。先记录原判断，再引入情境“重启时间没有记录”。用工单号追踪接报、现场核实和回访，不在缺少诊断时建议拆修。输出可交接的记录，区分已观察现象和原因假设。重点复核未知重启时点的前后记录。解释取舍时考虑这一点——先后顺序提供调查线索，不能仅凭顺序认定原因或要求重现危险现象。未实测的部分写成待验证假设。

> Review Incident and reproduction logs in the role of the field service coordinator using fictional or redacted material. Use [Ticket, equipment ID, observations and service scope]. Focus on Fault timeline. Reconstruct the sequence from records only and mark missing steps unknown. Record the initial decision before the change “Restart time missing”. Trace intake, inspection and follow-up by ticket ID. Do not suggest disassembly without diagnosis. Prepare a handover separating observations from possible causes. Verify observations bracketing unknown restart. Justify your decision in light of this observation — Order provides clues but cannot establish cause or justify recreating a hazardous event. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

先后顺序提供调查线索，不能仅凭顺序认定原因或要求重现危险现象。
Order provides clues but cannot establish cause or justify recreating a hazardous event.

**方法借鉴 · Method transfer**　[R60 工单调度 · Work-order assignment](STUDIO-RESEARCH.md#r60)　/　[研究原文 · Source](https://www.mdpi.com/2075-5309/16/14/2862)

把分派成功和验收通过分开统计。调度模型无法证明设备已经恢复。 哪一点也适用于“重启时间没有记录”的情境？
Count assignment and acceptance separately. Scheduling cannot certify restoration. Which part transfers to the variation “Restart time missing”?


---

<a id="t60-04"></a>

## 60.04　说明书检索与型号核对 · Manual and model lookup

[本章目录 · Tasks](#tasks)　/　[原课中文](60.md#zh-60-04) · [Original EN](60.md#en-60-04)　/　[课程对读 · Courses](#courses)

**型号核对 · Model verification**　确认现场设备铭牌与工单型号一致。 Confirming the nameplate matches the ticket model.

![型号核对 · Model verification — 确认现场设备铭牌与工单型号一致。 Confirming the nameplate matches the ticket model.](figures/60-04.png)

**课程方法 · Course lens**　[康奈尔大学 · Cornell University — 物业运营课程 · Property management operations](https://ecornell.cornell.edu/corporate-programs/courses/hospitality-and-foodservice-management/property-management-operations/)

比较不同维护方式及运营中的资源使用问题。 本题用“型号核对”检查手册适用的完整型号。
Compare maintenance approaches and resource use in property operations. For this exercise, use Model verification to examine full model covered by manual.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 对照设备铭牌上的型号和工单填写的型号 | 型号后缀差一位 | 手册适用的完整型号 |
| Compare the model on the nameplate with the one on the ticket | Model suffix differs | full model covered by manual |

**初阶 · Beginner**

> 我在做「说明书检索与型号核对」。用一个虚构小例子教我什么是“型号核对”。对照设备铭牌上的型号和工单填写的型号。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Manual and model lookup. Teach me “Model verification” with a small fictional example. Compare the model on the nameplate with the one on the ticket. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「说明书检索与型号核对」的型号核对。A 版先这样做。对照设备铭牌上的型号和工单填写的型号。B 版只改这个条件——型号后缀差一位。把变化与不变量分列。提交手册适用的完整型号。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Model verification in Manual and model lookup. Version A — Compare the model on the nameplate with the one on the ticket. Change only this condition in B — Model suffix differs. Compare what changes and what holds. Document full model covered by manual. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以现场服务协调人的视角评审「说明书检索与型号核对」。材料为[工单、设备编号、现象与服务范围]。本题要检查型号核对。对照设备铭牌上的型号和工单填写的型号。先记录原判断，再引入情境“型号后缀差一位”。用工单号追踪接报、现场核实和回访，不在缺少诊断时建议拆修。输出可交接的记录，区分已观察现象和原因假设。重点复核手册适用的完整型号。解释取舍时考虑这一点——型号填错会导致备件不匹配或误操作。未实测的部分写成待验证假设。

> Review Manual and model lookup in the role of the field service coordinator using fictional or redacted material. Use [Ticket, equipment ID, observations and service scope]. Focus on Model verification. Compare the model on the nameplate with the one on the ticket. Record the initial decision before the change “Model suffix differs”. Trace intake, inspection and follow-up by ticket ID. Do not suggest disassembly without diagnosis. Prepare a handover separating observations from possible causes. Verify full model covered by manual. Justify your decision in light of this observation — A wrong model leads to mismatched parts or incorrect handling. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

型号填错会导致备件不匹配或误操作。
A wrong model leads to mismatched parts or incorrect handling.

**方法借鉴 · Method transfer**　[R60 工单调度 · Work-order assignment](STUDIO-RESEARCH.md#r60)　/　[研究原文 · Source](https://www.mdpi.com/2075-5309/16/14/2862)

把分派成功和验收通过分开统计。调度模型无法证明设备已经恢复。 哪一点也适用于“型号后缀差一位”的情境？
Count assignment and acceptance separately. Scheduling cannot certify restoration. Which part transfers to the variation “Model suffix differs”?


---

<a id="t60-05"></a>

## 60.05　巡检路线与检查记录 · Inspection routes and logs

[本章目录 · Tasks](#tasks)　/　[原课中文](60.md#zh-60-05) · [Original EN](60.md#en-60-05)　/　[课程对读 · Courses](#courses)

**巡检记录 · Inspection log**　按计划路线逐项检查后留下的书面痕迹。 Written record left after checking items along a planned route.

![巡检记录 · Inspection log — 按计划路线逐项检查后留下的书面痕迹。 Written record left after checking items along a planned route.](figures/60-05.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 项目管理课表 · Project management calendar](https://ocw.mit.edu/courses/1-040-project-management-spring-2004/pages/calendar/)

课表从确定性排程推进到概率排程，再涉及风险与质量监控。 本题用“巡检记录”检查缺少巡检人的记录条目。
Deterministic and probabilistic scheduling lead into risk and quality monitoring. For this exercise, use Inspection log to examine inspection entry without reviewer.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在已有巡检表中查找缺失的站点、时间和签认栏 | 记录缺巡检人 | 缺少巡检人的记录条目 |
| Check the supplied log for missing locations, times and sign-offs | Inspector not listed | inspection entry without reviewer |

**初阶 · Beginner**

> 我在做「巡检路线与检查记录」。用一个虚构小例子教我什么是“巡检记录”。在已有巡检表中查找缺失的站点、时间和签认栏。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Inspection routes and logs. Teach me “Inspection log” with a small fictional example. Check the supplied log for missing locations, times and sign-offs. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「巡检路线与检查记录」的巡检记录。A 版先这样做。在已有巡检表中查找缺失的站点、时间和签认栏。B 版只改这个条件——记录缺巡检人。把变化与不变量分列。提交缺少巡检人的记录条目。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Inspection log in Inspection routes and logs. Version A — Check the supplied log for missing locations, times and sign-offs. Change only this condition in B — Inspector not listed. Compare what changes and what holds. Document inspection entry without reviewer. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以现场服务协调人的视角评审「巡检路线与检查记录」。材料为[工单、设备编号、现象与服务范围]。本题要检查巡检记录。在已有巡检表中查找缺失的站点、时间和签认栏。先记录原判断，再引入情境“记录缺巡检人”。用工单号追踪接报、现场核实和回访，不在缺少诊断时建议拆修。输出可交接的记录，区分已观察现象和原因假设。重点复核缺少巡检人的记录条目。解释取舍时考虑这一点——漏检某台设备可能在下次巡检前持续跑偏。未实测的部分写成待验证假设。

> Review Inspection routes and logs in the role of the field service coordinator using fictional or redacted material. Use [Ticket, equipment ID, observations and service scope]. Focus on Inspection log. Check the supplied log for missing locations, times and sign-offs. Record the initial decision before the change “Inspector not listed”. Trace intake, inspection and follow-up by ticket ID. Do not suggest disassembly without diagnosis. Prepare a handover separating observations from possible causes. Verify inspection entry without reviewer. Justify your decision in light of this observation — A missed unit may keep drifting until the next inspection. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

漏检某台设备可能在下次巡检前持续跑偏。
A missed unit may keep drifting until the next inspection.

**方法借鉴 · Method transfer**　[R36 库存动态 · Inventory dynamics](STUDIO-RESEARCH.md#r36)　/　[研究原文 · Source](https://arxiv.org/abs/2605.12768)

为相同需求改变到货时点。模型轨迹不代表供应商实际承诺。 哪一点也适用于“记录缺巡检人”的情境？
Shift arrival timing under fixed demand. Simulated paths cannot guarantee supplier delivery. Which part transfers to the variation “Inspector not listed”?


---

<a id="t60-06"></a>

## 60.06　备件库存与领用记录 · Spare part records

[本章目录 · Tasks](#tasks)　/　[原课中文](60.md#zh-60-06) · [Original EN](60.md#en-60-06)　/　[课程对读 · Courses](#courses)

**备件领用单 · Parts requisition form**　记录领用人日期数量与用途的出库凭证。 Outbound voucher listing requester, date, quantity, and purpose.

![备件领用单 · Parts requisition form — 记录领用人日期数量与用途的出库凭证。 Outbound voucher listing requester, date, quantity, and purpose.](figures/60-06.png)

**课程方法 · Course lens**　[麻省理工学院 MITx · MITx — 供应链微硕士课程体系 · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)

将分析、基本原理、供应链设计与动态变化组织为连续课程。 本题用“备件领用单”检查两次领用的单号和用途。
The sequence connects analytics, fundamentals, supply chain design and dynamics. For this exercise, use Parts requisition form to examine issue references and uses.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 从仓库领用轴承时填写领用单并附工单号 | 同一备件领用两次 | 两次领用的单号和用途 |
| Fill out the requisition form with the ticket number when picking up bearings | Duplicate parts entry | issue references and uses |

**初阶 · Beginner**

> 我在做「备件库存与领用记录」。用一个虚构小例子教我什么是“备件领用单”。从仓库领用轴承时填写领用单并附工单号。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Spare part records. Teach me “Parts requisition form” with a small fictional example. Fill out the requisition form with the ticket number when picking up bearings. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「备件库存与领用记录」的备件领用单。A 版先这样做。从仓库领用轴承时填写领用单并附工单号。B 版只改这个条件——同一备件领用两次。把变化与不变量分列。提交两次领用的单号和用途。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Parts requisition form in Spare part records. Version A — Fill out the requisition form with the ticket number when picking up bearings. Change only this condition in B — Duplicate parts entry. Compare what changes and what holds. Document issue references and uses. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以现场服务协调人的视角评审「备件库存与领用记录」。材料为[工单、设备编号、现象与服务范围]。本题要检查备件领用单。从仓库领用轴承时填写领用单并附工单号。先记录原判断，再引入情境“同一备件领用两次”。用工单号追踪接报、现场核实和回访，不在缺少诊断时建议拆修。输出可交接的记录，区分已观察现象和原因假设。重点复核两次领用的单号和用途。解释取舍时考虑这一点——没有领用记录会让库存账实不符。未实测的部分写成待验证假设。

> Review Spare part records in the role of the field service coordinator using fictional or redacted material. Use [Ticket, equipment ID, observations and service scope]. Focus on Parts requisition form. Fill out the requisition form with the ticket number when picking up bearings. Record the initial decision before the change “Duplicate parts entry”. Trace intake, inspection and follow-up by ticket ID. Do not suggest disassembly without diagnosis. Prepare a handover separating observations from possible causes. Verify issue references and uses. Justify your decision in light of this observation — No requisition record causes inventory records to diverge from stock. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

没有领用记录会让库存账实不符。
No requisition record causes inventory records to diverge from stock.

**方法借鉴 · Method transfer**　[R36 库存动态 · Inventory dynamics](STUDIO-RESEARCH.md#r36)　/　[研究原文 · Source](https://arxiv.org/abs/2605.12768)

为相同需求改变到货时点。模型轨迹不代表供应商实际承诺。 哪一点也适用于“同一备件领用两次”的情境？
Shift arrival timing under fixed demand. Simulated paths cannot guarantee supplier delivery. Which part transfers to the variation “Duplicate parts entry”?


---

<a id="t60-07"></a>

## 60.07　现场派工与预约协调 · Dispatch and scheduling

[本章目录 · Tasks](#tasks)　/　[原课中文](60.md#zh-60-07) · [Original EN](60.md#en-60-07)　/　[课程对读 · Courses](#courses)

**预约窗口 · Appointment window**　客户同意且技师有空的可上门时间段。 Time slot when both customer and technician are available.

![预约窗口 · Appointment window — 客户同意且技师有空的可上门时间段。 Time slot when both customer and technician are available.](figures/60-07.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 项目管理课表 · Project management calendar](https://ocw.mit.edu/courses/1-040-project-management-spring-2004/pages/calendar/)

课表从确定性排程推进到概率排程，再涉及风险与质量监控。 本题用“预约窗口”检查可预约与开放时段的交集。
Deterministic and probabilistic scheduling lead into risk and quality monitoring. For this exercise, use Appointment window to examine overlap of appointment and opening hours.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 与客户确认周三上午九点到十一点之间上门 | 预约与场地开放冲突 | 可预约与开放时段的交集 |
| Confirm with the customer a visit between 9 and 11 am on Wednesday | Access window conflicts | overlap of appointment and opening hours |

**初阶 · Beginner**

> 我在做「现场派工与预约协调」。用一个虚构小例子教我什么是“预约窗口”。与客户确认周三上午九点到十一点之间上门。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Dispatch and scheduling. Teach me “Appointment window” with a small fictional example. Confirm with the customer a visit between 9 and 11 am on Wednesday. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「现场派工与预约协调」的预约窗口。A 版先这样做。与客户确认周三上午九点到十一点之间上门。B 版只改这个条件——预约与场地开放冲突。把变化与不变量分列。提交可预约与开放时段的交集。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Appointment window in Dispatch and scheduling. Version A — Confirm with the customer a visit between 9 and 11 am on Wednesday. Change only this condition in B — Access window conflicts. Compare what changes and what holds. Document overlap of appointment and opening hours. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以现场服务协调人的视角评审「现场派工与预约协调」。材料为[工单、设备编号、现象与服务范围]。本题要检查预约窗口。与客户确认周三上午九点到十一点之间上门。先记录原判断，再引入情境“预约与场地开放冲突”。用工单号追踪接报、现场核实和回访，不在缺少诊断时建议拆修。输出可交接的记录，区分已观察现象和原因假设。重点复核可预约与开放时段的交集。解释取舍时考虑这一点——未锁定时间窗导致技师到场客户不在家。未实测的部分写成待验证假设。

> Review Dispatch and scheduling in the role of the field service coordinator using fictional or redacted material. Use [Ticket, equipment ID, observations and service scope]. Focus on Appointment window. Confirm with the customer a visit between 9 and 11 am on Wednesday. Record the initial decision before the change “Access window conflicts”. Trace intake, inspection and follow-up by ticket ID. Do not suggest disassembly without diagnosis. Prepare a handover separating observations from possible causes. Verify overlap of appointment and opening hours. Justify your decision in light of this observation — An unconfirmed window means the technician arrives to find no one home. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

未锁定时间窗导致技师到场客户不在家。
An unconfirmed window means the technician arrives to find no one home.

**方法借鉴 · Method transfer**　[R36 库存动态 · Inventory dynamics](STUDIO-RESEARCH.md#r36)　/　[研究原文 · Source](https://arxiv.org/abs/2605.12768)

为相同需求改变到货时点。模型轨迹不代表供应商实际承诺。 哪一点也适用于“预约与场地开放冲突”的情境？
Shift arrival timing under fixed demand. Simulated paths cannot guarantee supplier delivery. Which part transfers to the variation “Access window conflicts”?


---

<a id="t60-08"></a>

## 60.08　维修报价与客户确认 · Service quotes and signoff

[本章目录 · Tasks](#tasks)　/　[原课中文](60.md#zh-60-08) · [Original EN](60.md#en-60-08)　/　[课程对读 · Courses](#courses)

**报价单 · Quotation**　列明工时配件费与总价供客户签认的文件。 Document listing labor, parts cost, and total for customer approval.

![报价单 · Quotation — 列明工时配件费与总价供客户签认的文件。 Document listing labor, parts cost, and total for customer approval.](figures/60-08.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 项目管理课表 · Project management calendar](https://ocw.mit.edu/courses/1-040-project-management-spring-2004/pages/calendar/)

课表从确定性排程推进到概率排程，再涉及风险与质量监控。 本题用“报价单”检查两种计价的单位与包含项。
Deterministic and probabilistic scheduling lead into risk and quality monitoring. For this exercise, use Quotation to examine units and inclusions under both quotes.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把工时费和配件单价逐项列清再让客户签字 | 同项服务两种计价 | 两种计价的单位与包含项 |
| Itemize labor and each part price before asking the customer to sign | Two price bases | units and inclusions under both quotes |

**初阶 · Beginner**

> 我在做「维修报价与客户确认」。用一个虚构小例子教我什么是“报价单”。把工时费和配件单价逐项列清再让客户签字。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Service quotes and signoff. Teach me “Quotation” with a small fictional example. Itemize labor and each part price before asking the customer to sign. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「维修报价与客户确认」的报价单。A 版先这样做。把工时费和配件单价逐项列清再让客户签字。B 版只改这个条件——同项服务两种计价。把变化与不变量分列。提交两种计价的单位与包含项。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Quotation in Service quotes and signoff. Version A — Itemize labor and each part price before asking the customer to sign. Change only this condition in B — Two price bases. Compare what changes and what holds. Document units and inclusions under both quotes. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以现场服务协调人的视角评审「维修报价与客户确认」。材料为[工单、设备编号、现象与服务范围]。本题要检查报价单。把工时费和配件单价逐项列清再让客户签字。先记录原判断，再引入情境“同项服务两种计价”。用工单号追踪接报、现场核实和回访，不在缺少诊断时建议拆修。输出可交接的记录，区分已观察现象和原因假设。重点复核两种计价的单位与包含项。解释取舍时考虑这一点——笼统报一个总数容易引发事后争议。未实测的部分写成待验证假设。

> Review Service quotes and signoff in the role of the field service coordinator using fictional or redacted material. Use [Ticket, equipment ID, observations and service scope]. Focus on Quotation. Itemize labor and each part price before asking the customer to sign. Record the initial decision before the change “Two price bases”. Trace intake, inspection and follow-up by ticket ID. Do not suggest disassembly without diagnosis. Prepare a handover separating observations from possible causes. Verify units and inclusions under both quotes. Justify your decision in light of this observation — A lump-sum quote invites disputes after the job is done. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

笼统报一个总数容易引发事后争议。
A lump-sum quote invites disputes after the job is done.

**方法借鉴 · Method transfer**　[R36 库存动态 · Inventory dynamics](STUDIO-RESEARCH.md#r36)　/　[研究原文 · Source](https://arxiv.org/abs/2605.12768)

为相同需求改变到货时点。模型轨迹不代表供应商实际承诺。 哪一点也适用于“同项服务两种计价”的情境？
Shift arrival timing under fixed demand. Simulated paths cannot guarantee supplier delivery. Which part transfers to the variation “Two price bases”?


---

<a id="t60-09"></a>

## 60.09　完工验收与回访 · Completion and follow-up

[本章目录 · Tasks](#tasks)　/　[原课中文](60.md#zh-60-09) · [Original EN](60.md#en-60-09)　/　[课程对读 · Courses](#courses)

**验收签字 · Acceptance sign-off**　客户确认故障消除后在工单上签名。 Customer signature confirming the fault is resolved.

![验收签字 · Acceptance sign-off — 客户确认故障消除后在工单上签名。 Customer signature confirming the fault is resolved.](figures/60-09.png)

**课程方法 · Course lens**　[康奈尔大学 · Cornell University — 物业运营课程 · Property management operations](https://ecornell.cornell.edu/corporate-programs/courses/hospitality-and-foodservice-management/property-management-operations/)

比较不同维护方式及运营中的资源使用问题。 本题用“验收签字”检查签字之外的功能验收记录。
Compare maintenance approaches and resource use in property operations. For this exercise, use Acceptance sign-off to examine functional evidence beyond a signature.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 对照事先约定的验收项目、实测记录与签认状态 | 签字但未记录结果 | 签字之外的功能验收记录 |
| Match agreed checks to recorded results and sign-off status | Signature without outcome | functional evidence beyond a signature |

**初阶 · Beginner**

> 我在做「完工验收与回访」。用一个虚构小例子教我什么是“验收签字”。对照事先约定的验收项目、实测记录与签认状态。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Completion and follow-up. Teach me “Acceptance sign-off” with a small fictional example. Match agreed checks to recorded results and sign-off status. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「完工验收与回访」的验收签字。A 版先这样做。对照事先约定的验收项目、实测记录与签认状态。B 版只改这个条件——签字但未记录结果。把变化与不变量分列。提交签字之外的功能验收记录。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Acceptance sign-off in Completion and follow-up. Version A — Match agreed checks to recorded results and sign-off status. Change only this condition in B — Signature without outcome. Compare what changes and what holds. Document functional evidence beyond a signature. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以现场服务协调人的视角评审「完工验收与回访」。材料为[工单、设备编号、现象与服务范围]。本题要检查验收签字。对照事先约定的验收项目、实测记录与签认状态。先记录原判断，再引入情境“签字但未记录结果”。用工单号追踪接报、现场核实和回访，不在缺少诊断时建议拆修。把依据、判断、未决项放在同一张核对表里。重点复核签字之外的功能验收记录。解释取舍时考虑这一点——单独的签字没有说明验证范围，还要保留结果和未完成事项。未实测的部分写成待验证假设。

> Review Completion and follow-up in the role of the field service coordinator using fictional or redacted material. Use [Ticket, equipment ID, observations and service scope]. Focus on Acceptance sign-off. Match agreed checks to recorded results and sign-off status. Record the initial decision before the change “Signature without outcome”. Trace intake, inspection and follow-up by ticket ID. Do not suggest disassembly without diagnosis. Group evidence, judgments and unresolved questions in a single checklist. Verify functional evidence beyond a signature. Justify your decision in light of this observation — A signature does not show test scope. Retain results and open items. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

单独的签字没有说明验证范围，还要保留结果和未完成事项。
A signature does not show test scope. Retain results and open items.

**方法借鉴 · Method transfer**　[R60 工单调度 · Work-order assignment](STUDIO-RESEARCH.md#r60)　/　[研究原文 · Source](https://www.mdpi.com/2075-5309/16/14/2862)

把分派成功和验收通过分开统计。调度模型无法证明设备已经恢复。 哪一点也适用于“签字但未记录结果”的情境？
Count assignment and acceptance separately. Scheduling cannot certify restoration. Which part transfers to the variation “Signature without outcome”?


---

<a id="t60-10"></a>

## 60.10　物业工单与住户通知 · Property tickets and notices

[本章目录 · Tasks](#tasks)　/　[原课中文](60.md#zh-60-10) · [Original EN](60.md#en-60-10)　/　[课程对读 · Courses](#courses)

**公共区域公告 · Common-area notice**　张贴在楼道或电梯厅告知施工时间的告示。 Notice posted in corridors or lobbies about maintenance timing.

![公共区域公告 · Common-area notice — 张贴在楼道或电梯厅告知施工时间的告示。 Notice posted in corridors or lobbies about maintenance timing.](figures/60-10.png)

**课程方法 · Course lens**　[康奈尔大学 · Cornell University — 物业运营课程 · Property management operations](https://ecornell.cornell.edu/corporate-programs/courses/hospitality-and-foodservice-management/property-management-operations/)

比较不同维护方式及运营中的资源使用问题。 本题用“公共区域公告”检查缺少结束时点的影响范围。
Compare maintenance approaches and resource use in property operations. For this exercise, use Common-area notice to examine impact of an unspecified end time.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 按给定的时间、影响范围和联系方式起草通知 | 公告未标明结束时间 | 缺少结束时点的影响范围 |
| Draft a notice using the specified times, affected areas and contact | End time missing | impact of an unspecified end time |

**初阶 · Beginner**

> 我在做「物业工单与住户通知」。用一个虚构小例子教我什么是“公共区域公告”。按给定的时间、影响范围和联系方式起草通知。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Property tickets and notices. Teach me “Common-area notice” with a small fictional example. Draft a notice using the specified times, affected areas and contact. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「物业工单与住户通知」的公共区域公告。A 版先这样做。按给定的时间、影响范围和联系方式起草通知。B 版只改这个条件——公告未标明结束时间。把变化与不变量分列。提交缺少结束时点的影响范围。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Common-area notice in Property tickets and notices. Version A — Draft a notice using the specified times, affected areas and contact. Change only this condition in B — End time missing. Compare what changes and what holds. Document impact of an unspecified end time. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以现场服务协调人的视角评审「物业工单与住户通知」。材料为[工单、设备编号、现象与服务范围]。本题要检查公共区域公告。按给定的时间、影响范围和联系方式起草通知。先记录原判断，再引入情境“公告未标明结束时间”。用工单号追踪接报、现场核实和回访，不在缺少诊断时建议拆修。输出可交接的记录，区分已观察现象和原因假设。重点复核缺少结束时点的影响范围。解释取舍时考虑这一点——临时通知让住户措手不及影响生活安排。未实测的部分写成待验证假设。

> Review Property tickets and notices in the role of the field service coordinator using fictional or redacted material. Use [Ticket, equipment ID, observations and service scope]. Focus on Common-area notice. Draft a notice using the specified times, affected areas and contact. Record the initial decision before the change “End time missing”. Trace intake, inspection and follow-up by ticket ID. Do not suggest disassembly without diagnosis. Prepare a handover separating observations from possible causes. Verify impact of an unspecified end time. Justify your decision in light of this observation — Last-minute notice catches residents off guard and disrupts daily plans. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

临时通知让住户措手不及影响生活安排。
Last-minute notice catches residents off guard and disrupts daily plans.

**方法借鉴 · Method transfer**　[R60 工单调度 · Work-order assignment](STUDIO-RESEARCH.md#r60)　/　[研究原文 · Source](https://www.mdpi.com/2075-5309/16/14/2862)

把分派成功和验收通过分开统计。调度模型无法证明设备已经恢复。 哪一点也适用于“公告未标明结束时间”的情境？
Count assignment and acceptance separately. Scheduling cannot certify restoration. Which part transfers to the variation “End time missing”?


---

<a id="t60-11"></a>

## 60.11　场馆开放与设施维护 · Venue maintenance

[本章目录 · Tasks](#tasks)　/　[原课中文](60.md#zh-60-11) · [Original EN](60.md#en-60-11)　/　[课程对读 · Courses](#courses)

**设施开放状态 · Facility status**　记录场馆各区域当前可进入或封闭的状态。 Record of which venue areas are open or closed now.

![设施开放状态 · Facility status — 记录场馆各区域当前可进入或封闭的状态。 Record of which venue areas are open or closed now.](figures/60-11.png)

**课程方法 · Course lens**　[康奈尔大学 · Cornell University — 物业运营课程 · Property management operations](https://ecornell.cornell.edu/corporate-programs/courses/hospitality-and-foodservice-management/property-management-operations/)

比较不同维护方式及运营中的资源使用问题。 本题用“设施开放状态”检查现场和线上状态的时间戳。
Compare maintenance approaches and resource use in property operations. For this exercise, use Facility status to examine site and online status timestamps.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在控制室白板更新泳池已开放更衣室维护中 | 现场状态晚于线上更新 | 现场和线上状态的时间戳 |
| Update the control-room board showing pool open and locker room under maintenance | Online status leads site | site and online status timestamps |

**初阶 · Beginner**

> 我在做「场馆开放与设施维护」。用一个虚构小例子教我什么是“设施开放状态”。在控制室白板更新泳池已开放更衣室维护中。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Venue maintenance. Teach me “Facility status” with a small fictional example. Update the control-room board showing pool open and locker room under maintenance. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「场馆开放与设施维护」的设施开放状态。A 版先这样做。在控制室白板更新泳池已开放更衣室维护中。B 版只改这个条件——现场状态晚于线上更新。把变化与不变量分列。提交现场和线上状态的时间戳。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Facility status in Venue maintenance. Version A — Update the control-room board showing pool open and locker room under maintenance. Change only this condition in B — Online status leads site. Compare what changes and what holds. Document site and online status timestamps. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以现场服务协调人的视角评审「场馆开放与设施维护」。材料为[工单、设备编号、现象与服务范围]。本题要检查设施开放状态。在控制室白板更新泳池已开放更衣室维护中。先记录原判断，再引入情境“现场状态晚于线上更新”。用工单号追踪接报、现场核实和回访，不在缺少诊断时建议拆修。输出可交接的记录，区分已观察现象和原因假设。重点复核现场和线上状态的时间戳。解释取舍时考虑这一点——状态不清会让游客走进正在保养的区域。未实测的部分写成待验证假设。

> Review Venue maintenance in the role of the field service coordinator using fictional or redacted material. Use [Ticket, equipment ID, observations and service scope]. Focus on Facility status. Update the control-room board showing pool open and locker room under maintenance. Record the initial decision before the change “Online status leads site”. Trace intake, inspection and follow-up by ticket ID. Do not suggest disassembly without diagnosis. Prepare a handover separating observations from possible causes. Verify site and online status timestamps. Justify your decision in light of this observation — Unclear status lets visitors walk into an area being serviced. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

状态不清会让游客走进正在保养的区域。
Unclear status lets visitors walk into an area being serviced.

**方法借鉴 · Method transfer**　[R60 工单调度 · Work-order assignment](STUDIO-RESEARCH.md#r60)　/　[研究原文 · Source](https://www.mdpi.com/2075-5309/16/14/2862)

把分派成功和验收通过分开统计。调度模型无法证明设备已经恢复。 哪一点也适用于“现场状态晚于线上更新”的情境？
Count assignment and acceptance separately. Scheduling cannot certify restoration. Which part transfers to the variation “Online status leads site”?

[回到本章 · Top](#start)　/　[全部工作室 · All studios](STUDIOS.md)
