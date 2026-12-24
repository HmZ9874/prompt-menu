<a id="start"></a>

# 50　汽车、交通与出行服务 · Vehicles & mobility　/　工作室 · Studio

[全部工作室 · All studios](STUDIOS.md)　/　[原分区 · Original](50.md)　/　[11 项练习 · Labs](#tasks)　/　[研究 · Research](#reading)　/　[评分 · Review](STUDIOS.md#review)

**交通衔接 · Connections**　遮住图底的结论，先写下 A、B 分别支持什么判断。
Cover the conclusion. What can you infer from A and B separately?

![交通衔接 · Connections — 08:57 · 09:00 · A 到达 · Arrival · B 下一班发车 · Departure · 仅有三分钟间隔，换乘用时尚未核实。 · Three minutes remain. Transfer time is unverified.](figures/studio-50.png)

<a id="courses"></a>

## 两份资料怎样一起用 · Reading two teaching resources together

**麻省理工学院 · MIT**　[交通系统课程大纲 · Transportation systems syllabus](https://ocw.mit.edu/courses/1-221j-transportation-systems-fall-2004/pages/syllabus/)

比较不同运输方式及其衔接的运营特征。
Compare operating characteristics of individual modes and their connections.

**亚利桑那州立大学 · Arizona State University**　[电池与电动车 · Batteries and Electric Vehicles](https://www.coursera.org/learn/batteries-and-electric-vehicles)

从电池到整车的关系提醒我们分开记录部件参数和使用表现。把手册标称条件放回比较表。
Distinguish component ratings from vehicle behaviour. Restore the manual’s stated conditions to the comparison.

**课程分析 · Analysis**

交通课分析全程衔接，电动车课补上车辆条件。把行程时间与车辆参数分栏，标出需要另行核实的停留。
Transport analysis follows the trip. Electric vehicle study adds vehicle constraints. Separate travel time from specifications and flag unverified stops.

**课堂评议 · Critique**

把总时间拆成移动、等待与换乘。若只缩短车程而错过衔接，哪一段决定实际到达时刻？
Separate motion, waiting and transfer times. With a shorter ride but a missed connection, what determines actual arrival?

**两轮提交 · Two submissions**

1. 给出便于比较的时间、费用或信息记录。
   Summarize comparable time, cost or information records.
2. 改变一个出行条件，标出结论变化和需要现场或专业核实的事项。
   Vary a travel condition and flag changes and items requiring inspection.

本页的变式、数据和评议由本项目设计。图示用于理解术语，练习可以另换场景。研究只提供方法参考。
The variants, data and critiques are original teaching examples. Diagrams illustrate concepts and may use a different scene. Readings inform the method.

<a id="tasks"></a>

## 选一项练习 · Choose a lab

| ID | 任务 · Task | 只改一件事 · Change one condition |
| --- | --- | --- |
| 50.01 | [选车与使用成本比较 · Vehicle ownership costs](#t50-01) | 年里程增加一倍 · Annual distance doubles |
| 50.02 | [二手车资料与看车清单 · Used vehicle records](#t50-02) | 上次服务没有凭据 · Service record missing |
| 50.03 | [保养手册与维修记录 · Service manuals and maintenance logs](#t50-03) | 时间与里程记录不一致 · Time and mileage disagree |
| 50.04 | [维修报价与询问清单 · Repair estimate reviews](#t50-04) | 报价未列工时数 · Hours omitted |
| 50.05 | [车辆故障现象描述 · Describing vehicle symptoms](#t50-05) | 描述没有出现条件 · Onset context missing |
| 50.06 | [新能源车充电与行程预算 · EV charging plans](#t50-06) | 记录温度不同 · Conditions differ in temperature |
| 50.07 | [租车、取车与还车记录 · Rental car handovers](#t50-07) | 旧损伤没有照片 · No photo of prior damage |
| 50.08 | [通勤方式与换乘比较 · Commuting options](#t50-08) | 第一班到达晚十分钟 · First connection ten minutes late |
| 50.09 | [多地接送与顺路安排 · Pickup coordination](#t50-09) | 临时增加一处接送站 · Extra pickup |
| 50.10 | [停车、过路与出行费用 · Parking and toll budgets](#t50-10) | 跨过计费时段 · Rate period changes |
| 50.11 | [交通事件材料整理 · Travel incident records](#t50-11) | 两份记录时间不一致 · Conflicting timestamps |

<a id="reading"></a>

## 研究怎样改变练习 · Research into practice

先选一篇，写下你愿意借用的一种方法和不能套用的一个结论。把这两句附在高阶提示词后。
Choose a reading. Append one method you can borrow and one inference you would withhold to the advanced prompt.

- [R50 公交路线偏好 · Transit preferences](STUDIO-RESEARCH.md#r50)　ChatPlanner 将自然语言里的偏好转换为公共交通路线规划参数。 **课堂应用与边界**　先请使用者核对偏好转写。计算得出的路线仍需核对当日运营信息。
  - ChatPlanner translates preferences expressed in conversation into public transport routing parameters. **Application and limits**　Confirm the translated preferences before checking the route against live service.
- [R07 旅行偏好 · Travel preferences](STUDIO-RESEARCH.md#r07)　研究观察行程规划中偏好与条件如何随选择变化。 **课堂应用与边界**　允许把偏好改为硬条件，重新比较。研究无法确认当天班次。
  - A planning study examines how constraints and preferences shift while people construct itineraries. **Application and limits**　Promote a preference to a constraint and compare again. Verify timetables separately.
- [R60 工单调度 · Work-order assignment](STUDIO-RESEARCH.md#r60)　园区案例把工单清洗、优先级和人员分派放入决策支持流程。 **课堂应用与边界**　把分派成功和验收通过分开统计。调度模型无法证明设备已经恢复。
  - Campus cases combine record preparation, priorities and staff allocation in decision support. **Application and limits**　Count assignment and acceptance separately. Scheduling cannot certify restoration.
- [R63 多人日程 · Group scheduling](STUDIO-RESEARCH.md#r63)　Togedule 的初步研究与受控实验考察怎样调整候选时间和呈现方式。 **课堂应用与边界**　记录没有被展示的候选时间。选中一项不能证明所有人都同意。
  - Formative work and controlled experiments with Togedule examine how meeting options are selected and displayed. **Application and limits**　Log omitted slots. A selection cannot establish unanimous agreement.

---

<a id="t50-01"></a>

## 50.01　选车与使用成本比较 · Vehicle ownership costs

[本章目录 · Tasks](#tasks)　/　[原课中文](50.md#zh-50-01) · [Original EN](50.md#en-50-01)　/　[课程对读 · Courses](#courses)

**总持有成本 · Total cost of ownership**　购入和使用成本的总和减去处置时的残值。 Purchase and running costs less residual value at disposal.

![总持有成本 · Total cost of ownership — 购入和使用成本的总和减去处置时的残值。 Purchase and running costs less residual value at disposal.](figures/50-01.png)

**课程方法 · Course lens**　[亚利桑那州立大学 · Arizona State University — 电池与电动车 · Batteries and Electric Vehicles](https://www.coursera.org/learn/batteries-and-electric-vehicles)

从电池到整车的关系提醒我们分开记录部件参数和使用表现。把手册标称条件放回比较表。 本题用“总持有成本”检查里程相关与固定费用分项。
Distinguish component ratings from vehicle behaviour. Restore the manual’s stated conditions to the comparison. For this exercise, use Total cost of ownership to examine distance-dependent and fixed costs.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把每月油费保险保养和预计残值折成同年限再比 | 年里程增加一倍 | 里程相关与固定费用分项 |
| Convert monthly fuel insurance maintenance and expected resale value to the same period before comparing | Annual distance doubles | distance-dependent and fixed costs |

**初阶 · Beginner**

> 我在做「选车与使用成本比较」。用一个虚构小例子教我什么是“总持有成本”。把每月油费保险保养和预计残值折成同年限再比。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Vehicle ownership costs. Teach me “Total cost of ownership” with a small fictional example. Convert monthly fuel insurance maintenance and expected resale value to the same period before comparing. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「选车与使用成本比较」的总持有成本。A 版先这样做。把每月油费保险保养和预计残值折成同年限再比。B 版只改这个条件——年里程增加一倍。把变化与不变量分列。提交里程相关与固定费用分项。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Total cost of ownership in Vehicle ownership costs. Version A — Convert monthly fuel insurance maintenance and expected resale value to the same period before comparing. Change only this condition in B — Annual distance doubles. Compare what changes and what holds. Document distance-dependent and fixed costs. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以出行规划人的视角评审「选车与使用成本比较」。材料为[路线、时段、车型或已有单据]。本题要检查总持有成本。把每月油费保险保养和预计残值折成同年限再比。先记录原判断，再引入情境“年里程增加一倍”。改变一个出行条件，标出结论变化和需要现场或专业核实的事项。给出便于比较的时间、费用或信息记录。重点复核里程相关与固定费用分项。解释取舍时考虑这一点——只看裸车价会漏掉长期支出差异。未实测的部分写成待验证假设。

> Review Vehicle ownership costs in the role of the mobility planner using fictional or redacted material. Use [Route, timing, vehicle or records]. Focus on Total cost of ownership. Convert monthly fuel insurance maintenance and expected resale value to the same period before comparing. Record the initial decision before the change “Annual distance doubles”. Vary a travel condition and flag changes and items requiring inspection. Summarize comparable time, cost or information records. Verify distance-dependent and fixed costs. Justify your decision in light of this observation — Comparing sticker prices alone misses long-term spending differences. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只看裸车价会漏掉长期支出差异。
Comparing sticker prices alone misses long-term spending differences.

**方法借鉴 · Method transfer**　[R60 工单调度 · Work-order assignment](STUDIO-RESEARCH.md#r60)　/　[研究原文 · Source](https://www.mdpi.com/2075-5309/16/14/2862)

把分派成功和验收通过分开统计。调度模型无法证明设备已经恢复。 哪一点也适用于“年里程增加一倍”的情境？
Count assignment and acceptance separately. Scheduling cannot certify restoration. Which part transfers to the variation “Annual distance doubles”?


---

<a id="t50-02"></a>

## 50.02　二手车资料与看车清单 · Used vehicle records

[本章目录 · Tasks](#tasks)　/　[原课中文](50.md#zh-50-02) · [Original EN](50.md#en-50-02)　/　[课程对读 · Courses](#courses)

**维保记录 · Service history**　可追溯日期、里程和项目的保养维修记录。 Service records showing dates, mileage and work performed.

![维保记录 · Service history — 可追溯日期、里程和项目的保养维修记录。 Service records showing dates, mileage and work performed.](figures/50-02.png)

**课程方法 · Course lens**　[康奈尔大学 · Cornell University — 物业运营课程 · Property management operations](https://ecornell.cornell.edu/corporate-programs/courses/hospitality-and-foodservice-management/property-management-operations/)

比较不同维护方式及运营中的资源使用问题。 本题用“维保记录”检查没有凭据的服务事项。
Compare maintenance approaches and resource use in property operations. For this exercise, use Service history to examine service item lacking proof.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 按日期整理已获授权的脱敏记录并标出空档 | 上次服务没有凭据 | 没有凭据的服务事项 |
| Order authorized, redacted records by date and flag gaps | Service record missing | service item lacking proof |

**初阶 · Beginner**

> 我在做「二手车资料与看车清单」。用一个虚构小例子教我什么是“维保记录”。按日期整理已获授权的脱敏记录并标出空档。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Used vehicle records. Teach me “Service history” with a small fictional example. Order authorized, redacted records by date and flag gaps. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「二手车资料与看车清单」的维保记录。A 版先这样做。按日期整理已获授权的脱敏记录并标出空档。B 版只改这个条件——上次服务没有凭据。把变化与不变量分列。提交没有凭据的服务事项。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Service history in Used vehicle records. Version A — Order authorized, redacted records by date and flag gaps. Change only this condition in B — Service record missing. Compare what changes and what holds. Document service item lacking proof. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以出行规划人的视角评审「二手车资料与看车清单」。材料为[路线、时段、车型或已有单据]。本题要检查维保记录。按日期整理已获授权的脱敏记录并标出空档。先记录原判断，再引入情境“上次服务没有凭据”。改变一个出行条件，标出结论变化和需要现场或专业核实的事项。给出便于比较的时间、费用或信息记录。重点复核没有凭据的服务事项。解释取舍时考虑这一点——缺记录时无法判断是否按时换油或修过事故件。未实测的部分写成待验证假设。

> Review Used vehicle records in the role of the mobility planner using fictional or redacted material. Use [Route, timing, vehicle or records]. Focus on Service history. Order authorized, redacted records by date and flag gaps. Record the initial decision before the change “Service record missing”. Vary a travel condition and flag changes and items requiring inspection. Summarize comparable time, cost or information records. Verify service item lacking proof. Justify your decision in light of this observation — Without records you cannot verify oil changes or accident repairs. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

缺记录时无法判断是否按时换油或修过事故件。
Without records you cannot verify oil changes or accident repairs.

**方法借鉴 · Method transfer**　[R60 工单调度 · Work-order assignment](STUDIO-RESEARCH.md#r60)　/　[研究原文 · Source](https://www.mdpi.com/2075-5309/16/14/2862)

把分派成功和验收通过分开统计。调度模型无法证明设备已经恢复。 哪一点也适用于“上次服务没有凭据”的情境？
Count assignment and acceptance separately. Scheduling cannot certify restoration. Which part transfers to the variation “Service record missing”?


---

<a id="t50-03"></a>

## 50.03　保养手册与维修记录 · Service manuals and maintenance logs

[本章目录 · Tasks](#tasks)　/　[原课中文](50.md#zh-50-03) · [Original EN](50.md#en-50-03)　/　[课程对读 · Courses](#courses)

**保养周期 · Service interval**　手册约定的保养时间或里程条件。 Time or distance conditions specified in the manual.

![保养周期 · Service interval — 手册约定的保养时间或里程条件。 Time or distance conditions specified in the manual.](figures/50-03.png)

**课程方法 · Course lens**　[康奈尔大学 · Cornell University — 物业运营课程 · Property management operations](https://ecornell.cornell.edu/corporate-programs/courses/hospitality-and-foodservice-management/property-management-operations/)

比较不同维护方式及运营中的资源使用问题。 本题用“保养周期”检查时间与里程的原始记录。
Compare maintenance approaches and resource use in property operations. For this exercise, use Service interval to examine original date and mileage entries.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 照录给定手册的时间、里程条件及其适用关系 | 时间与里程记录不一致 | 时间与里程的原始记录 |
| Transcribe the manual’s time and mileage conditions and how they interact | Time and mileage disagree | original date and mileage entries |

**初阶 · Beginner**

> 我在做「保养手册与维修记录」。用一个虚构小例子教我什么是“保养周期”。照录给定手册的时间、里程条件及其适用关系。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Service manuals and maintenance logs. Teach me “Service interval” with a small fictional example. Transcribe the manual’s time and mileage conditions and how they interact. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「保养手册与维修记录」的保养周期。A 版先这样做。照录给定手册的时间、里程条件及其适用关系。B 版只改这个条件——时间与里程记录不一致。把变化与不变量分列。提交时间与里程的原始记录。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Service interval in Service manuals and maintenance logs. Version A — Transcribe the manual’s time and mileage conditions and how they interact. Change only this condition in B — Time and mileage disagree. Compare what changes and what holds. Document original date and mileage entries. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以出行规划人的视角评审「保养手册与维修记录」。材料为[路线、时段、车型或已有单据]。本题要检查保养周期。照录给定手册的时间、里程条件及其适用关系。先记录原判断，再引入情境“时间与里程记录不一致”。改变一个出行条件，标出结论变化和需要现场或专业核实的事项。给出便于比较的时间、费用或信息记录。重点复核时间与里程的原始记录。解释取舍时考虑这一点——不同项目可能按不同条件触发，不能把一项的周期套给全部。未实测的部分写成待验证假设。

> Review Service manuals and maintenance logs in the role of the mobility planner using fictional or redacted material. Use [Route, timing, vehicle or records]. Focus on Service interval. Transcribe the manual’s time and mileage conditions and how they interact. Record the initial decision before the change “Time and mileage disagree”. Vary a travel condition and flag changes and items requiring inspection. Summarize comparable time, cost or information records. Verify original date and mileage entries. Justify your decision in light of this observation — Service items may have different triggers, so one interval cannot cover them all. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

不同项目可能按不同条件触发，不能把一项的周期套给全部。
Service items may have different triggers, so one interval cannot cover them all.

**方法借鉴 · Method transfer**　[R60 工单调度 · Work-order assignment](STUDIO-RESEARCH.md#r60)　/　[研究原文 · Source](https://www.mdpi.com/2075-5309/16/14/2862)

把分派成功和验收通过分开统计。调度模型无法证明设备已经恢复。 哪一点也适用于“时间与里程记录不一致”的情境？
Count assignment and acceptance separately. Scheduling cannot certify restoration. Which part transfers to the variation “Time and mileage disagree”?


---

<a id="t50-04"></a>

## 50.04　维修报价与询问清单 · Repair estimate reviews

[本章目录 · Tasks](#tasks)　/　[原课中文](50.md#zh-50-04) · [Original EN](50.md#en-50-04)　/　[课程对读 · Courses](#courses)

**工时费 · Labor charge**　按维修项目工时定额计算的技师人工费。 Technician labor fee calculated by standard hours per repair task.

![工时费 · Labor charge — 按维修项目工时定额计算的技师人工费。 Technician labor fee calculated by standard hours per repair task.](figures/50-04.png)

**课程方法 · Course lens**　[康奈尔大学 · Cornell University — 物业运营课程 · Property management operations](https://ecornell.cornell.edu/corporate-programs/courses/hospitality-and-foodservice-management/property-management-operations/)

比较不同维护方式及运营中的资源使用问题。 本题用“工时费”检查工时费缺少的数量依据。
Compare maintenance approaches and resource use in property operations. For this exercise, use Labor charge to examine missing labour hours.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 要求报价单列明工时单价和每个项目的工时数 | 报价未列工时数 | 工时费缺少的数量依据 |
| Request a quote listing the hourly rate and hours for each task | Hours omitted | missing labour hours |

**初阶 · Beginner**

> 我在做「维修报价与询问清单」。用一个虚构小例子教我什么是“工时费”。要求报价单列明工时单价和每个项目的工时数。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Repair estimate reviews. Teach me “Labor charge” with a small fictional example. Request a quote listing the hourly rate and hours for each task. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「维修报价与询问清单」的工时费。A 版先这样做。要求报价单列明工时单价和每个项目的工时数。B 版只改这个条件——报价未列工时数。把变化与不变量分列。提交工时费缺少的数量依据。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Labor charge in Repair estimate reviews. Version A — Request a quote listing the hourly rate and hours for each task. Change only this condition in B — Hours omitted. Compare what changes and what holds. Document missing labour hours. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以出行规划人的视角评审「维修报价与询问清单」。材料为[路线、时段、车型或已有单据]。本题要检查工时费。要求报价单列明工时单价和每个项目的工时数。先记录原判断，再引入情境“报价未列工时数”。改变一个出行条件，标出结论变化和需要现场或专业核实的事项。给出便于比较的时间、费用或信息记录。重点复核工时费缺少的数量依据。解释取舍时考虑这一点——不拆项容易被打包加价或虚增工时。未实测的部分写成待验证假设。

> Review Repair estimate reviews in the role of the mobility planner using fictional or redacted material. Use [Route, timing, vehicle or records]. Focus on Labor charge. Request a quote listing the hourly rate and hours for each task. Record the initial decision before the change “Hours omitted”. Vary a travel condition and flag changes and items requiring inspection. Summarize comparable time, cost or information records. Verify missing labour hours. Justify your decision in light of this observation — Unitemized quotes invite padded rates or inflated hours. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

不拆项容易被打包加价或虚增工时。
Unitemized quotes invite padded rates or inflated hours.

**方法借鉴 · Method transfer**　[R60 工单调度 · Work-order assignment](STUDIO-RESEARCH.md#r60)　/　[研究原文 · Source](https://www.mdpi.com/2075-5309/16/14/2862)

把分派成功和验收通过分开统计。调度模型无法证明设备已经恢复。 哪一点也适用于“报价未列工时数”的情境？
Count assignment and acceptance separately. Scheduling cannot certify restoration. Which part transfers to the variation “Hours omitted”?


---

<a id="t50-05"></a>

## 50.05　车辆故障现象描述 · Describing vehicle symptoms

[本章目录 · Tasks](#tasks)　/　[原课中文](50.md#zh-50-05) · [Original EN](50.md#en-50-05)　/　[课程对读 · Courses](#courses)

**异响 · Abnormal noise**　行驶中出现的非正常声音如敲击摩擦尖啸。 Unusual sounds while driving such as knocking grinding or squealing.

![异响 · Abnormal noise — 行驶中出现的非正常声音如敲击摩擦尖啸。 Unusual sounds while driving such as knocking grinding or squealing.](figures/50-05.png)

**课程方法 · Course lens**　[康奈尔大学 · Cornell University — 物业运营课程 · Property management operations](https://ecornell.cornell.edu/corporate-programs/courses/hospitality-and-foodservice-management/property-management-operations/)

比较不同维护方式及运营中的资源使用问题。 本题用“异响”检查异响出现时的已知条件。
Compare maintenance approaches and resource use in property operations. For this exercise, use Abnormal noise to examine known context of reported noise.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 从既有记录提取车速、路面和异响时间，不安排重现 | 描述没有出现条件 | 异响出现时的已知条件 |
| Extract speed, surface and timing from existing records without recreating the event | Onset context missing | known context of reported noise |

**初阶 · Beginner**

> 我在做「车辆故障现象描述」。用一个虚构小例子教我什么是“异响”。从既有记录提取车速、路面和异响时间，不安排重现。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Describing vehicle symptoms. Teach me “Abnormal noise” with a small fictional example. Extract speed, surface and timing from existing records without recreating the event. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「车辆故障现象描述」的异响。A 版先这样做。从既有记录提取车速、路面和异响时间，不安排重现。B 版只改这个条件——描述没有出现条件。把变化与不变量分列。提交异响出现时的已知条件。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Abnormal noise in Describing vehicle symptoms. Version A — Extract speed, surface and timing from existing records without recreating the event. Change only this condition in B — Onset context missing. Compare what changes and what holds. Document known context of reported noise. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以出行规划人的视角评审「车辆故障现象描述」。材料为[路线、时段、车型或已有单据]。本题要检查异响。从既有记录提取车速、路面和异响时间，不安排重现。先记录原判断，再引入情境“描述没有出现条件”。改变一个出行条件，标出结论变化和需要现场或专业核实的事项。给出便于比较的时间、费用或信息记录。重点复核异响出现时的已知条件。解释取舍时考虑这一点——描述模糊会让技师误判为轮胎或悬挂问题。未实测的部分写成待验证假设。

> Review Describing vehicle symptoms in the role of the mobility planner using fictional or redacted material. Use [Route, timing, vehicle or records]. Focus on Abnormal noise. Extract speed, surface and timing from existing records without recreating the event. Record the initial decision before the change “Onset context missing”. Vary a travel condition and flag changes and items requiring inspection. Summarize comparable time, cost or information records. Verify known context of reported noise. Justify your decision in light of this observation — Vague descriptions can lead technicians to misdiagnose tires or suspension. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

描述模糊会让技师误判为轮胎或悬挂问题。
Vague descriptions can lead technicians to misdiagnose tires or suspension.

**方法借鉴 · Method transfer**　[R60 工单调度 · Work-order assignment](STUDIO-RESEARCH.md#r60)　/　[研究原文 · Source](https://www.mdpi.com/2075-5309/16/14/2862)

把分派成功和验收通过分开统计。调度模型无法证明设备已经恢复。 哪一点也适用于“描述没有出现条件”的情境？
Count assignment and acceptance separately. Scheduling cannot certify restoration. Which part transfers to the variation “Onset context missing”?


---

<a id="t50-06"></a>

## 50.06　新能源车充电与行程预算 · EV charging plans

[本章目录 · Tasks](#tasks)　/　[原课中文](50.md#zh-50-06) · [Original EN](50.md#en-50-06)　/　[课程对读 · Courses](#courses)

**续航折算 · Range estimate**　按电池容量和能耗推算的满电行驶里程。 Estimated full-charge driving distance based on battery capacity and consumption.

![续航折算 · Range estimate — 按电池容量和能耗推算的满电行驶里程。 Estimated full-charge driving distance based on battery capacity and consumption.](figures/50-06.png)

**课程方法 · Course lens**　[亚利桑那州立大学 · Arizona State University — 电池与电动车 · Batteries and Electric Vehicles](https://www.coursera.org/learn/batteries-and-electric-vehicles)

从电池到整车的关系提醒我们分开记录部件参数和使用表现。把手册标称条件放回比较表。 本题用“续航折算”检查温度、能耗与估计续航的对应关系。
Distinguish component ratings from vehicle behaviour. Restore the manual’s stated conditions to the comparison. For this exercise, use Range estimate to examine matched temperature, consumption and range estimates.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 以可用电量除以每百公里耗电量，再乘 100 公里 | 记录温度不同 | 温度、能耗与估计续航的对应关系 |
| Divide usable energy by energy per 100 km, then multiply by 100 km | Conditions differ in temperature | matched temperature, consumption and range estimates |

**初阶 · Beginner**

> 我在做「新能源车充电与行程预算」。用一个虚构小例子教我什么是“续航折算”。以可用电量除以每百公里耗电量，再乘 100 公里。指出新手最容易看错的一处，用一句话教我检查。

> I am working on EV charging plans. Teach me “Range estimate” with a small fictional example. Divide usable energy by energy per 100 km, then multiply by 100 km. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「新能源车充电与行程预算」的续航折算。A 版先这样做。以可用电量除以每百公里耗电量，再乘 100 公里。B 版只改这个条件——记录温度不同。把变化与不变量分列。提交温度、能耗与估计续航的对应关系。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Range estimate in EV charging plans. Version A — Divide usable energy by energy per 100 km, then multiply by 100 km. Change only this condition in B — Conditions differ in temperature. Compare what changes and what holds. Document matched temperature, consumption and range estimates. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以出行规划人的视角评审「新能源车充电与行程预算」。材料为[路线、时段、车型或已有单据]。本题要检查续航折算。以可用电量除以每百公里耗电量，再乘 100 公里。先记录原判断，再引入情境“记录温度不同”。改变一个出行条件，标出结论变化和需要现场或专业核实的事项。给出便于比较的时间、费用或信息记录。重点复核温度、能耗与估计续航的对应关系。解释取舍时考虑这一点——示例中 60 kWh 和 20 kWh/100 km 对应 300 km，实际能耗随工况变化，不能把估算当保证。未实测的部分写成待验证假设。

> Review EV charging plans in the role of the mobility planner using fictional or redacted material. Use [Route, timing, vehicle or records]. Focus on Range estimate. Divide usable energy by energy per 100 km, then multiply by 100 km. Record the initial decision before the change “Conditions differ in temperature”. Vary a travel condition and flag changes and items requiring inspection. Summarize comparable time, cost or information records. Verify matched temperature, consumption and range estimates. Justify your decision in light of this observation — At 20 kWh per 100 km, 60 kWh implies 300 km. Consumption varies, so this estimate is not a guarantee. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

示例中 60 kWh 和 20 kWh/100 km 对应 300 km，实际能耗随工况变化，不能把估算当保证。
At 20 kWh per 100 km, 60 kWh implies 300 km. Consumption varies, so this estimate is not a guarantee.

**方法借鉴 · Method transfer**　[R07 旅行偏好 · Travel preferences](STUDIO-RESEARCH.md#r07)　/　[研究原文 · Source](https://arxiv.org/abs/2609.26968)

允许把偏好改为硬条件，重新比较。研究无法确认当天班次。 哪一点也适用于“记录温度不同”的情境？
Promote a preference to a constraint and compare again. Verify timetables separately. Which part transfers to the variation “Conditions differ in temperature”?


---

<a id="t50-07"></a>

## 50.07　租车、取车与还车记录 · Rental car handovers

[本章目录 · Tasks](#tasks)　/　[原课中文](50.md#zh-50-07) · [Original EN](50.md#en-50-07)　/　[课程对读 · Courses](#courses)

**取车验车 · Vehicle inspection at pickup**　提车前逐项核对车况并拍照留证的过程。 Step-by-step condition check with photos before accepting a rental car.

![取车验车 · Vehicle inspection at pickup — 提车前逐项核对车况并拍照留证的过程。 Step-by-step condition check with photos before accepting a rental car.](figures/50-07.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 交通系统课程大纲 · Transportation systems syllabus](https://ocw.mit.edu/courses/1-221j-transportation-systems-fall-2004/pages/syllabus/)

比较不同运输方式及其衔接的运营特征。 本题用“取车验车”检查未获影像证实的旧损伤。
Compare operating characteristics of individual modes and their connections. For this exercise, use Vehicle inspection at pickup to examine undocumented existing damage.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 绕车一圈拍划痕凹坑并录仪表盘里程油量 | 旧损伤没有照片 | 未获影像证实的旧损伤 |
| Circle the car photographing dents scratches and recording odometer and fuel level | No photo of prior damage | undocumented existing damage |

**初阶 · Beginner**

> 我在做「租车、取车与还车记录」。用一个虚构小例子教我什么是“取车验车”。绕车一圈拍划痕凹坑并录仪表盘里程油量。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Rental car handovers. Teach me “Vehicle inspection at pickup” with a small fictional example. Circle the car photographing dents scratches and recording odometer and fuel level. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「租车、取车与还车记录」的取车验车。A 版先这样做。绕车一圈拍划痕凹坑并录仪表盘里程油量。B 版只改这个条件——旧损伤没有照片。把变化与不变量分列。提交未获影像证实的旧损伤。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Vehicle inspection at pickup in Rental car handovers. Version A — Circle the car photographing dents scratches and recording odometer and fuel level. Change only this condition in B — No photo of prior damage. Compare what changes and what holds. Document undocumented existing damage. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以出行规划人的视角评审「租车、取车与还车记录」。材料为[路线、时段、车型或已有单据]。本题要检查取车验车。绕车一圈拍划痕凹坑并录仪表盘里程油量。先记录原判断，再引入情境“旧损伤没有照片”。改变一个出行条件，标出结论变化和需要现场或专业核实的事项。给出便于比较的时间、费用或信息记录。重点复核未获影像证实的旧损伤。解释取舍时考虑这一点——未记录的旧伤会在还车时被算作你的损坏。未实测的部分写成待验证假设。

> Review Rental car handovers in the role of the mobility planner using fictional or redacted material. Use [Route, timing, vehicle or records]. Focus on Vehicle inspection at pickup. Circle the car photographing dents scratches and recording odometer and fuel level. Record the initial decision before the change “No photo of prior damage”. Vary a travel condition and flag changes and items requiring inspection. Summarize comparable time, cost or information records. Verify undocumented existing damage. Justify your decision in light of this observation — Unrecorded prior damage may be charged to you at return. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

未记录的旧伤会在还车时被算作你的损坏。
Unrecorded prior damage may be charged to you at return.

**方法借鉴 · Method transfer**　[R50 公交路线偏好 · Transit preferences](STUDIO-RESEARCH.md#r50)　/　[研究原文 · Source](https://arxiv.org/abs/2606.15315)

先请使用者核对偏好转写。计算得出的路线仍需核对当日运营信息。 哪一点也适用于“旧损伤没有照片”的情境？
Confirm the translated preferences before checking the route against live service. Which part transfers to the variation “No photo of prior damage”?


---

<a id="t50-08"></a>

## 50.08　通勤方式与换乘比较 · Commuting options

**[加练 M022　大站换乘时间够不够 · Check a connection from platform to platform · Practice](fieldbook/practice-04.md#m022)**

> 按[站内地图、车次和停止检票时间]分段计步行、等电梯、换层与检票。比较理论换乘和留有缓冲的版本，未知时长列区间。

> Trace [station map, trains and gate cutoff] through walks, lifts, levels and checks. Compare minimum and buffered transfers with time ranges.

[本章目录 · Tasks](#tasks)　/　[原课中文](50.md#zh-50-08) · [Original EN](50.md#en-50-08)　/　[课程对读 · Courses](#courses)

**换乘衔接 · Transfer connection**　同一行程内不同交通工具之间的等待与步行时间。 Waiting and walking time between modes within one trip.

![换乘衔接 · Transfer connection — 同一行程内不同交通工具之间的等待与步行时间。 Waiting and walking time between modes within one trip.](figures/50-08.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 交通系统课程大纲 · Transportation systems syllabus](https://ocw.mit.edu/courses/1-221j-transportation-systems-fall-2004/pages/syllabus/)

比较不同运输方式及其衔接的运营特征。 本题用“换乘衔接”检查晚点后的可用换乘分钟数。
Compare operating characteristics of individual modes and their connections. For this exercise, use Transfer connection to examine remaining transfer minutes.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 从到站和发车的时间差里扣去步行时间 | 第一班到达晚十分钟 | 晚点后的可用换乘分钟数 |
| Subtract walking time from the gap between arrival and departure | First connection ten minutes late | remaining transfer minutes |

**初阶 · Beginner**

> 我在做「通勤方式与换乘比较」。用一个虚构小例子教我什么是“换乘衔接”。从到站和发车的时间差里扣去步行时间。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Commuting options. Teach me “Transfer connection” with a small fictional example. Subtract walking time from the gap between arrival and departure. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「通勤方式与换乘比较」的换乘衔接。A 版先这样做。从到站和发车的时间差里扣去步行时间。B 版只改这个条件——第一班到达晚十分钟。把变化与不变量分列。提交晚点后的可用换乘分钟数。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Transfer connection in Commuting options. Version A — Subtract walking time from the gap between arrival and departure. Change only this condition in B — First connection ten minutes late. Compare what changes and what holds. Document remaining transfer minutes. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以出行规划人的视角评审「通勤方式与换乘比较」。材料为[路线、时段、车型或已有单据]。本题要检查换乘衔接。从到站和发车的时间差里扣去步行时间。先记录原判断，再引入情境“第一班到达晚十分钟”。改变一个出行条件，标出结论变化和需要现场或专业核实的事项。给出便于比较的时间、费用或信息记录。重点复核晚点后的可用换乘分钟数。解释取舍时考虑这一点——衔接断裂会让你迟到或被迫改打车。未实测的部分写成待验证假设。

> Review Commuting options in the role of the mobility planner using fictional or redacted material. Use [Route, timing, vehicle or records]. Focus on Transfer connection. Subtract walking time from the gap between arrival and departure. Record the initial decision before the change “First connection ten minutes late”. Vary a travel condition and flag changes and items requiring inspection. Summarize comparable time, cost or information records. Verify remaining transfer minutes. Justify your decision in light of this observation — Broken connections cause lateness or force a taxi fallback. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

衔接断裂会让你迟到或被迫改打车。
Broken connections cause lateness or force a taxi fallback.

**方法借鉴 · Method transfer**　[R50 公交路线偏好 · Transit preferences](STUDIO-RESEARCH.md#r50)　/　[研究原文 · Source](https://arxiv.org/abs/2606.15315)

先请使用者核对偏好转写。计算得出的路线仍需核对当日运营信息。 哪一点也适用于“第一班到达晚十分钟”的情境？
Confirm the translated preferences before checking the route against live service. Which part transfers to the variation “First connection ten minutes late”?


---

<a id="t50-09"></a>

## 50.09　多地接送与顺路安排 · Pickup coordination

[本章目录 · Tasks](#tasks)　/　[原课中文](50.md#zh-50-09) · [Original EN](50.md#en-50-09)　/　[课程对读 · Courses](#courses)

**拼车顺路 · Ride pooling**　多人共享一段重叠路线以分摊车费。 Sharing overlapping route segments to split fares.

![拼车顺路 · Ride pooling — 多人共享一段重叠路线以分摊车费。 Sharing overlapping route segments to split fares.](figures/50-09.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 交通系统课程大纲 · Transportation systems syllabus](https://ocw.mit.edu/courses/1-221j-transportation-systems-fall-2004/pages/syllabus/)

比较不同运输方式及其衔接的运营特征。 本题用“拼车顺路”检查增加一站造成的绕行时间。
Compare operating characteristics of individual modes and their connections. For this exercise, use Ride pooling to examine detour time for another stop.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用虚构站点找出共用路段并比较各人绕行时间 | 临时增加一处接送站 | 增加一站造成的绕行时间 |
| Find shared legs between fictional stops and compare each rider’s detour | Extra pickup | detour time for another stop |

**初阶 · Beginner**

> 我在做「多地接送与顺路安排」。用一个虚构小例子教我什么是“拼车顺路”。用虚构站点找出共用路段并比较各人绕行时间。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Pickup coordination. Teach me “Ride pooling” with a small fictional example. Find shared legs between fictional stops and compare each rider’s detour. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「多地接送与顺路安排」的拼车顺路。A 版先这样做。用虚构站点找出共用路段并比较各人绕行时间。B 版只改这个条件——临时增加一处接送站。把变化与不变量分列。提交增加一站造成的绕行时间。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Ride pooling in Pickup coordination. Version A — Find shared legs between fictional stops and compare each rider’s detour. Change only this condition in B — Extra pickup. Compare what changes and what holds. Document detour time for another stop. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以出行规划人的视角评审「多地接送与顺路安排」。材料为[路线、时段、车型或已有单据]。本题要检查拼车顺路。用虚构站点找出共用路段并比较各人绕行时间。先记录原判断，再引入情境“临时增加一处接送站”。改变一个出行条件，标出结论变化和需要现场或专业核实的事项。给出便于比较的时间、费用或信息记录。重点复核增加一站造成的绕行时间。解释取舍时考虑这一点——随意插队会让某人绕远且总时长失控。未实测的部分写成待验证假设。

> Review Pickup coordination in the role of the mobility planner using fictional or redacted material. Use [Route, timing, vehicle or records]. Focus on Ride pooling. Find shared legs between fictional stops and compare each rider’s detour. Record the initial decision before the change “Extra pickup”. Vary a travel condition and flag changes and items requiring inspection. Summarize comparable time, cost or information records. Verify detour time for another stop. Justify your decision in light of this observation — Random insertion lengthens someone’s detour and derails total time. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

随意插队会让某人绕远且总时长失控。
Random insertion lengthens someone’s detour and derails total time.

**方法借鉴 · Method transfer**　[R63 多人日程 · Group scheduling](STUDIO-RESEARCH.md#r63)　/　[研究原文 · Source](https://arxiv.org/abs/2505.01000)

记录没有被展示的候选时间。选中一项不能证明所有人都同意。 哪一点也适用于“临时增加一处接送站”的情境？
Log omitted slots. A selection cannot establish unanimous agreement. Which part transfers to the variation “Extra pickup”?


---

<a id="t50-10"></a>

## 50.10　停车、过路与出行费用 · Parking and toll budgets

[本章目录 · Tasks](#tasks)　/　[原课中文](50.md#zh-50-10) · [Original EN](50.md#en-50-10)　/　[课程对读 · Courses](#courses)

**停车费 · Parking fee**　按停放时段和场地规则收取的费用。 Fee charged by duration and lot rules for parking.

![停车费 · Parking fee — 按停放时段和场地规则收取的费用。 Fee charged by duration and lot rules for parking.](figures/50-10.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 交通系统课程大纲 · Transportation systems syllabus](https://ocw.mit.edu/courses/1-221j-transportation-systems-fall-2004/pages/syllabus/)

比较不同运输方式及其衔接的运营特征。 本题用“停车费”检查跨时段的分段计费明细。
Compare operating characteristics of individual modes and their connections. For this exercise, use Parking fee to examine charges by rate period.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 出发前查目的地收费标准和封顶规则 | 跨过计费时段 | 跨时段的分段计费明细 |
| Check destination rates and daily caps before leaving | Rate period changes | charges by rate period |

**初阶 · Beginner**

> 我在做「停车、过路与出行费用」。用一个虚构小例子教我什么是“停车费”。出发前查目的地收费标准和封顶规则。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Parking and toll budgets. Teach me “Parking fee” with a small fictional example. Check destination rates and daily caps before leaving. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「停车、过路与出行费用」的停车费。A 版先这样做。出发前查目的地收费标准和封顶规则。B 版只改这个条件——跨过计费时段。把变化与不变量分列。提交跨时段的分段计费明细。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Parking fee in Parking and toll budgets. Version A — Check destination rates and daily caps before leaving. Change only this condition in B — Rate period changes. Compare what changes and what holds. Document charges by rate period. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以出行规划人的视角评审「停车、过路与出行费用」。材料为[路线、时段、车型或已有单据]。本题要检查停车费。出发前查目的地收费标准和封顶规则。先记录原判断，再引入情境“跨过计费时段”。改变一个出行条件，标出结论变化和需要现场或专业核实的事项。给出便于比较的时间、费用或信息记录。重点复核跨时段的分段计费明细。解释取舍时考虑这一点——分清按次、按时和封顶条款，可以避免把计费周期算错。未实测的部分写成待验证假设。

> Review Parking and toll budgets in the role of the mobility planner using fictional or redacted material. Use [Route, timing, vehicle or records]. Focus on Parking fee. Check destination rates and daily caps before leaving. Record the initial decision before the change “Rate period changes”. Vary a travel condition and flag changes and items requiring inspection. Summarize comparable time, cost or information records. Verify charges by rate period. Justify your decision in light of this observation — Checking flat rates, hourly rates and caps prevents mixing billing periods. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

分清按次、按时和封顶条款，可以避免把计费周期算错。
Checking flat rates, hourly rates and caps prevents mixing billing periods.

**方法借鉴 · Method transfer**　[R50 公交路线偏好 · Transit preferences](STUDIO-RESEARCH.md#r50)　/　[研究原文 · Source](https://arxiv.org/abs/2606.15315)

先请使用者核对偏好转写。计算得出的路线仍需核对当日运营信息。 哪一点也适用于“跨过计费时段”的情境？
Confirm the translated preferences before checking the route against live service. Which part transfers to the variation “Rate period changes”?


---

<a id="t50-11"></a>

## 50.11　交通事件材料整理 · Travel incident records

[本章目录 · Tasks](#tasks)　/　[原课中文](50.md#zh-50-11) · [Original EN](50.md#en-50-11)　/　[课程对读 · Courses](#courses)

**事件记录 · Incident record**　按出处保存事件时间、地点和已有材料的记录。 An account of time, location and materials with their sources.

![事件记录 · Incident record — 按出处保存事件时间、地点和已有材料的记录。 An account of time, location and materials with their sources.](figures/50-11.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 交通系统课程大纲 · Transportation systems syllabus](https://ocw.mit.edu/courses/1-221j-transportation-systems-fall-2004/pages/syllabus/)

比较不同运输方式及其衔接的运营特征。 本题用“事件记录”检查两份时间记录的来源与时区。
Compare operating characteristics of individual modes and their connections. For this exercise, use Incident record to examine time sources and zones.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用代号编排已有文档，分栏记录原话、出处和待核事项 | 两份记录时间不一致 | 两份时间记录的来源与时区 |
| Index existing documents by alias with separate fields for quotes, sources and open questions | Conflicting timestamps | time sources and zones |

**初阶 · Beginner**

> 我在做「交通事件材料整理」。用一个虚构小例子教我什么是“事件记录”。用代号编排已有文档，分栏记录原话、出处和待核事项。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Travel incident records. Teach me “Incident record” with a small fictional example. Index existing documents by alias with separate fields for quotes, sources and open questions. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「交通事件材料整理」的事件记录。A 版先这样做。用代号编排已有文档，分栏记录原话、出处和待核事项。B 版只改这个条件——两份记录时间不一致。把变化与不变量分列。提交两份时间记录的来源与时区。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Incident record in Travel incident records. Version A — Index existing documents by alias with separate fields for quotes, sources and open questions. Change only this condition in B — Conflicting timestamps. Compare what changes and what holds. Document time sources and zones. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以出行规划人的视角评审「交通事件材料整理」。材料为[路线、时段、车型或已有单据]。本题要检查事件记录。用代号编排已有文档，分栏记录原话、出处和待核事项。先记录原判断，再引入情境“两份记录时间不一致”。改变一个出行条件，标出结论变化和需要现场或专业核实的事项。给出便于比较的时间、费用或信息记录。重点复核两份时间记录的来源与时区。解释取舍时考虑这一点——区分亲历和转述，便于专业人员核对，不在目录中推定责任。未实测的部分写成待验证假设。

> Review Travel incident records in the role of the mobility planner using fictional or redacted material. Use [Route, timing, vehicle or records]. Focus on Incident record. Index existing documents by alias with separate fields for quotes, sources and open questions. Record the initial decision before the change “Conflicting timestamps”. Vary a travel condition and flag changes and items requiring inspection. Summarize comparable time, cost or information records. Verify time sources and zones. Justify your decision in light of this observation — Distinguishing observation from hearsay aids professional review without assigning liability. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

区分亲历和转述，便于专业人员核对，不在目录中推定责任。
Distinguishing observation from hearsay aids professional review without assigning liability.

**方法借鉴 · Method transfer**　[R50 公交路线偏好 · Transit preferences](STUDIO-RESEARCH.md#r50)　/　[研究原文 · Source](https://arxiv.org/abs/2606.15315)

先请使用者核对偏好转写。计算得出的路线仍需核对当日运营信息。 哪一点也适用于“两份记录时间不一致”的情境？
Confirm the translated preferences before checking the route against live service. Which part transfers to the variation “Conflicting timestamps”?

[回到本章 · Top](#start)　/　[全部工作室 · All studios](STUDIOS.md)　/　[**51　健康信息与就医准备 · Health information & appointments**](studio-51.md)
