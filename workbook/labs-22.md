<a id="top"></a>

# 360–373　电子、机器人与工程原型 · Electronics, robotics and prototyping

[全部项目 · Labs](LABS.md)　·　[课程与研究 · Seminar](LAB-RESEARCH.md#f22)　·　[图解词库 · Vocabulary](LAB-INDEX.md)

- [360　嵌入式设备原型 · Embedded device prototype](labs-22.md#l360)
- [361　电路板设计与打样 · PCB prototyping](labs-22.md#l361)
- [362　物联网监测系统 · IoT monitoring](labs-22.md#l362)
- [363　机器人运动仿真 · Robotics simulation](labs-22.md#l363)
- [364　移动机器人导航 · Mobile robot navigation](labs-22.md#l364)
- [365　工业自动化仿真 · Industrial automation simulation](labs-22.md#l365)
- [366　参数化 CAD 机械设计 · Parametric CAD](labs-22.md#l366)
- [367　3D 打印从模型到实物 · 3D printing](labs-22.md#l367)
- [368　结构受力模拟 · Structural simulation](labs-22.md#l368)
- [369　辅助器具共创 · Assistive design](labs-22.md#l369)
- [370　可穿戴交互设备 · Wearable interaction](labs-22.md#l370)
- [371　环境监测仪器与校准 · Environmental instrumentation](labs-22.md#l371)
- [372　电动出行产品概念设计 · Electric mobility concepts](labs-22.md#l372)
- [373　航天任务与卫星数据模拟 · Space mission simulation](labs-22.md#l373)

先做项目中的小样，再从下表选需要的技能。主词直达图解与三级提示词。点击小分区可展开辨析和专题词组，原课案例用于练习方法，应用时换成本项目的材料和交付目标。

Start with the project sample. Select skills as needed. Each focus term opens its diagram and three prompts. Open a unit for comparisons and topic vocabulary. Adapt the source exercise to the materials and deliverable of your project.

使用虚构或脱敏材料，先在纸样、记录或仿真中练习。实地操作、临床、工程、法律和财务决定应核对当地要求并交由合适的专业人员复核。

Use fictional or de-identified data in records, mock-ups or simulations. Verify local requirements and obtain appropriate professional review before real-world, clinical, engineering, legal or financial decisions.

**入门练习 · Warm-up**

提交纸样、接口图和仿真日志，逐次改变负载假设或观测噪声，标出需实体复核之处。

Submit a mock-up, interface diagram and simulation log. Vary load assumptions or noise and mark needs for physical review.

**论文与适用范围 · Research and limits**　[X2Real: an eXtensive simulation benchmark for real-world generalist policies](https://arxiv.org/abs/2609.27449)

X2Real 讨论机器人仿真与实际表现的差距。比较多种场景中的失效方式，仿真通过仍需实体测试。

X2Real studies gaps between simulation and real behaviour. Compare failure modes across scenarios and require physical tests for deployment claims.

<a id="l360"></a>

## 360　嵌入式设备原型 · Embedded device prototype

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C918　嵌入式实时任务调度 · Real-time task scheduling](prompts/cases-29.md#c918)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-29.md#c918)

> 根据[任务周期]写优先级、截止时间和超时示例。
>
> Specify priorities, deadlines and overruns for [tasks].

**[C920　设备固件升级与版本回退 · Firmware update lifecycle](prompts/cases-29.md#c920)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-29.md#c920)

> 按[设备版本]写兼容表和中断后恢复测试。
>
> Map compatibility and interrupted-update tests for [device versions].

**交付 · Deliverable**　低压演示样机、状态图与测试记录 · Low-voltage demonstrator, states and tests

18 个技能分区 · units　/　36 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f22)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备接口草图、仿真输入和失效边界，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — An interface sketch, simulated inputs and failure limits.

2. **试作 · Prototype**　把“低压演示样机、状态图与测试记录”缩成能单独检查的一个样本，用“有限状态机”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Low-voltage demonstrator, states and tests). Annotate the first decision involving Finite-state machine. Save the original.

3. **变式 · Stress test**　加入“按键连触发两次”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — One press triggers twice. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　回放时间戳区分输入抖动与状态错误。按同一方法完成其余部分，交付“低压演示样机、状态图与测试记录”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Replay timestamps to isolate input bounce. Apply the check across the full deliverable (Low-voltage demonstrator, states and tests). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 有限状态机 · Finite-state machine

有限状态按事件切换

Events drive transitions among finite states

![有限状态机 · Finite-state machine · 按键连触发两次 · One press triggers twice → 回放时间戳区分输入抖动与状态错误 · Replay timestamps to isolate input bounce](figures/lab-360.png)

**初阶 · Start**

我是第一次做「嵌入式设备原型」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“有限状态机”（有限状态按事件切换），让我指出它在哪里起作用。说明离完成“低压演示样机、状态图与测试记录”还差哪一步。

I am new to Embedded device prototype. Ask who will use the result and what materials I have. Demonstrate Finite-state machine (Events drive transitions among finite states) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Low-voltage demonstrator, states and tests.

**中阶 · Compare**

为「嵌入式设备原型」准备两版“低压演示样机、状态图与测试记录”。先列所需材料（接口草图、仿真输入和失效边界），缺项留空。A 按正常条件试作，B 只引入“按键连触发两次”。对照“有限状态机”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Embedded device prototype. Target — Low-voltage demonstrator, states and tests. Gather the inputs (An interface sketch, simulated inputs and failure limits) and mark gaps. Build a baseline, then vary only this condition — One press triggers twice. Use Finite-state machine to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「嵌入式设备原型」的交付评审，审查[我的样稿与原始记录]。验收对象为“低压演示样机、状态图与测试记录”。先独立判断，再处理“按键连触发两次”。用“有限状态机”复核这一方案——回放时间戳区分输入抖动与状态错误。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Embedded device prototype. Deliverable — Low-voltage demonstrator, states and tests. Record your judgment before testing this change — One press triggers twice. Evaluate the following proposal using Finite-state machine — Replay timestamps to isolate input bounce. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

按键连触发两次。回放时间戳区分输入抖动与状态错误。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。

One press triggers twice. Replay timestamps to isolate input bounce. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour.

### 360　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[工业设计与产品形态 · Industrial design and form](unit-13.md#k41-01) | [倒角 · Chamfer](atlas-18.md#k41-01) | [两视图的倒角尺寸标注<br>chamfer callouts in both views](studio-41.md#t41-01) |
| 02　[人机尺寸与握持体验 · Ergonomics and fit](unit-13.md#k41-02) | [抓握区 · Grip zone](atlas-18.md#k41-02) | [单手接触区域与盲区<br>one-handed contact and hidden areas](studio-41.md#t41-02) |
| 03　[计算机辅助设计（CAD） · CAD drafting](unit-13.md#k41-03) | [特征树 · Feature tree](atlas-18.md#k41-03) | [受尺寸连带影响的特征<br>features downstream of the dimension](studio-41.md#t41-03) |
| 04　[零件尺寸与公差标注 · Dimensioning and tolerances](unit-13.md#k41-04) | [配合间隙 · Fit clearance](atlas-18.md#k41-04) | [极限组合下的间隙区间<br>clearance range at tolerance extremes](studio-41.md#t41-04) |
| 05　[电子元件与原理图识读 · Components and schematics](unit-13.md#k41-08) | [引脚 · Pin](atlas-18.md#k41-08) | [引脚编号的观察方向<br>view orientation for pin numbering](studio-41.md#t41-08) |
| 06　[电路板布局评审 · PCB layout reviews](unit-13.md#k41-09) | [走线 · Trace](atlas-18.md#k41-09) | [交叉处的连接标记<br>connection marking at the crossing](studio-41.md#t41-09) |
| 07　[嵌入式软件与传感器 · Embedded software and sensors](unit-13.md#k41-10) | [采样率 · Sample rate](atlas-18.md#k41-10) | [相同时间内记录的样本数<br>sample counts over equal time](studio-41.md#t41-10) |
| 08　[物联网设备与状态设计 · IoT device states](unit-13.md#k41-11) | [状态指示 · Status indication](atlas-18.md#k41-11) | [同图标下补充的文字状态<br>text differentiating shared icons](studio-41.md#t41-11) |
| 09　[机器人运动与仿真 · Robot motion and simulation](unit-13.md#k41-12) | [工作包络 · Workspace envelope](atlas-18.md#k41-12) | [模拟包络与障碍重叠位置<br>simulated envelope overlap](studio-41.md#t41-12) |
| 10　[样机测试与改版记录 · Prototyping and test logs](unit-13.md#k41-13) | [失效模式 · Failure mode](atlas-18.md#k41-13) | [故障影响的下游功能<br>downstream functions affected](studio-41.md#t41-13) |
| 11　[物料清单与版本控制 · Bills of materials and revisions](unit-13.md#k41-14) | [物料清单 · Bill of materials](atlas-18.md#k41-14) | [替代件编号和适用版本<br>substitute ID and applicable version](studio-41.md#t41-14) |
| 12　[传感与输出 · Sensing and output](unit-20.md#k85-03) | [采样率 · Sample rate](atlas-18.md#k41-10) <br>[状态指示 · Status indication](atlas-18.md#k41-11) <br>[输入 · Input](atlas-24.md#kx41-3a) <br>[输出 · Output](atlas-24.md#kx41-3b) <br>[反馈回路 · Feedback loop](atlas-16.md#k28-08) | [虚拟输入表<br>mock inputs](project-85.md#s03) |
| 13　[设备清单 · Device inventory](unit-20.md#k85-04) | [资产台账 · Asset register](atlas-20.md#k60-02) <br>[型号核对 · Model verification](atlas-20.md#k60-04) <br>[技术选型 · Technology selection](atlas-17.md#k40-01) <br>[连接状态 · Connection status](atlas-18.md#k40-14) | [设备能力表<br>device capabilities](project-85.md#s04) |
| 14　[场景规则 · Rules](unit-20.md#k85-05) | [场景联动 · Automation scene](atlas-26.md#kt85-01) <br>[定时触发 · Scheduled trigger](atlas-21.md#kx11-2a) <br>[事件触发 · Event trigger](atlas-21.md#kx11-2b) <br>[状态机 · State machine](atlas-07.md#ko16-64) | [触发真值表<br>truth table](project-85.md#s05) |
| 15　[状态与重试 · State and retries](unit-20.md#k85-09) | [设备可用性 · Device availability](atlas-26.md#kt85-05) <br>[幂等性 · Idempotency](atlas-13.md#k06-04) <br>[过期状态 · Stale state](atlas-07.md#ko16-6) <br>[状态一致性 · State consistency](atlas-07.md#ko16-17) <br>[竞态条件 · Race condition](atlas-07.md#ko16-62) <br>[超时 · Timeout](atlas-08.md#ko17-74) | [重复事件结果<br>event replay](project-85.md#s09) |
| 16　[故障模拟 · Fault simulation](unit-20.md#k85-12) | [失效模式 · Failure mode](atlas-18.md#k41-13) <br>[告警阈值 · Alert threshold](atlas-17.md#k40-05) <br>[恢复演练 · Recovery drill](atlas-18.md#k40-08) <br>[故障时间线 · Fault timeline](atlas-20.md#k60-03) | [离线故障脚本<br>failure simulation](project-85.md#s12) |
| 17　[轨迹与复测 · Logs and tests](unit-20.md#k85-13) | [日志 · Log](atlas-24.md#kx40-3a) <br>[回归测试 · Regression test](atlas-14.md#k11-12) <br>[用户验收测试 · UAT](atlas-26.md#kt70-04) | [场景复测日志<br>retest log](project-85.md#s13) |
| 18　[测试设计与回归用例 · Test planning and regression suites](unit-03.md#k06-12) | [边界条件 · Edge case](atlas-13.md#k06-12) | [空输入的预期返回值<br>expected empty result](studio-06.md#t06-12) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f22)　·　[麻省理工学院 · 工程设计与快速原型作业 · MIT · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)　·　[麻省理工学院产品设计与开发 · MIT Product Design and Development](https://live.ocw.mit.edu/courses/15-783j-product-design-and-development-spring-2006/pages/assignments/)

**延伸阅读 · Companion studies**　[R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73)　·　[P84 Uncertainty in the studio: AI as a material in the design of tangible products](PROJECT-RESEARCH.md#p84)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-21.md#l359)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-22.md#l361)

---

<a id="l361"></a>

## 361　电路板设计与打样 · PCB prototyping

**交付 · Deliverable**　原理图、板图、物料表与打样评审 · Schematic, layout, parts and prototype review

17 个技能分区 · units　/　23 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f22)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备接口草图、仿真输入和失效边界，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — An interface sketch, simulated inputs and failure limits.

2. **试作 · Prototype**　把“原理图、板图、物料表与打样评审”缩成能单独检查的一个样本，用“封装映射”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Schematic, layout, parts and prototype review). Annotate the first decision involving Footprint mapping. Save the original.

3. **变式 · Stress test**　加入“连接器方向与外壳相反”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Connector orientation reversed. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　用实尺寸纸样核对朝向避免返工。按同一方法完成其余部分，交付“原理图、板图、物料表与打样评审”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Check orientation on a true-size print. Apply the check across the full deliverable (Schematic, layout, parts and prototype review). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 封装映射 · Footprint mapping

原理图引脚对应实际焊盘

Map schematic pins to physical pads

![封装映射 · Footprint mapping · 连接器方向与外壳相反 · Connector orientation reversed → 用实尺寸纸样核对朝向避免返工 · Check orientation on a true-size print](figures/lab-361.png)

**初阶 · Start**

我是第一次做「电路板设计与打样」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“封装映射”（原理图引脚对应实际焊盘），让我指出它在哪里起作用。说明离完成“原理图、板图、物料表与打样评审”还差哪一步。

I am new to PCB prototyping. Ask who will use the result and what materials I have. Demonstrate Footprint mapping (Map schematic pins to physical pads) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Schematic, layout, parts and prototype review.

**中阶 · Compare**

为「电路板设计与打样」准备两版“原理图、板图、物料表与打样评审”。先列所需材料（接口草图、仿真输入和失效边界），缺项留空。A 按正常条件试作，B 只引入“连接器方向与外壳相反”。对照“封装映射”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for PCB prototyping. Target — Schematic, layout, parts and prototype review. Gather the inputs (An interface sketch, simulated inputs and failure limits) and mark gaps. Build a baseline, then vary only this condition — Connector orientation reversed. Use Footprint mapping to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「电路板设计与打样」的交付评审，审查[我的样稿与原始记录]。验收对象为“原理图、板图、物料表与打样评审”。先独立判断，再处理“连接器方向与外壳相反”。用“封装映射”复核这一方案——用实尺寸纸样核对朝向避免返工。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for PCB prototyping. Deliverable — Schematic, layout, parts and prototype review. Record your judgment before testing this change — Connector orientation reversed. Evaluate the following proposal using Footprint mapping — Check orientation on a true-size print. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

连接器方向与外壳相反。用实尺寸纸样核对朝向避免返工。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。

Connector orientation reversed. Check orientation on a true-size print. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour.

### 361　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[计算机辅助设计（CAD） · CAD drafting](unit-13.md#k41-03) | [特征树 · Feature tree](atlas-18.md#k41-03) | [受尺寸连带影响的特征<br>features downstream of the dimension](studio-41.md#t41-03) |
| 02　[零件尺寸与公差标注 · Dimensioning and tolerances](unit-13.md#k41-04) | [配合间隙 · Fit clearance](atlas-18.md#k41-04) | [极限组合下的间隙区间<br>clearance range at tolerance extremes](studio-41.md#t41-04) |
| 03　[机械装配与干涉检查 · Assembly and clearance checks](unit-13.md#k41-05) | [装配体 · Assembly](atlas-18.md#k41-05) | [缺少约束后的自由度<br>unconstrained degrees of freedom](studio-41.md#t41-05) |
| 04　[材料选型与成本比较 · Materials and cost trade-offs](unit-13.md#k41-06) | [材料牌号 · Material grade](atlas-18.md#k41-06) | [完整牌号和规格表出处<br>full grade and specification source](studio-41.md#t41-06) |
| 05　[电子元件与原理图识读 · Components and schematics](unit-13.md#k41-08) | [引脚 · Pin](atlas-18.md#k41-08) | [引脚编号的观察方向<br>view orientation for pin numbering](studio-41.md#t41-08) |
| 06　[电路板布局评审 · PCB layout reviews](unit-13.md#k41-09) | [走线 · Trace](atlas-18.md#k41-09) | [交叉处的连接标记<br>connection marking at the crossing](studio-41.md#t41-09) |
| 07　[嵌入式软件与传感器 · Embedded software and sensors](unit-13.md#k41-10) | [采样率 · Sample rate](atlas-18.md#k41-10) | [相同时间内记录的样本数<br>sample counts over equal time](studio-41.md#t41-10) |
| 08　[物联网设备与状态设计 · IoT device states](unit-13.md#k41-11) | [状态指示 · Status indication](atlas-18.md#k41-11) | [同图标下补充的文字状态<br>text differentiating shared icons](studio-41.md#t41-11) |
| 09　[样机测试与改版记录 · Prototyping and test logs](unit-13.md#k41-13) | [失效模式 · Failure mode](atlas-18.md#k41-13) | [故障影响的下游功能<br>downstream functions affected](studio-41.md#t41-13) |
| 10　[物料清单与版本控制 · Bills of materials and revisions](unit-13.md#k41-14) | [物料清单 · Bill of materials](atlas-18.md#k41-14) | [替代件编号和适用版本<br>substitute ID and applicable version](studio-41.md#t41-14) |
| 11　[可制造性评审 · Design for manufacturing](unit-13.md#k42-01) | [可制造性 · Manufacturability](atlas-18.md#k42-01) | [批量情境新增的重复性要求<br>repeatability requirement at scale](studio-42.md#t42-01) |
| 12　[首件确认与来料检验 · First article and incoming inspections](unit-13.md#k42-05) | [首件检验 · First article inspection](atlas-18.md#k42-05) | [首件未记录的检验项<br>missing first-article field](studio-42.md#t42-05) |
| 13　[量具校验与测量一致性 · Measurement system checks](unit-13.md#k42-07) | [测量重复性 · Measurement repeatability](atlas-18.md#k42-07) | [同件重复测量的离散程度<br>spread of repeated readings](studio-42.md#t42-07) |
| 14　[失效模式与影响分析 · Failure mode and effects analysis](unit-14.md#k42-09) | [失效模式与影响分析 · Failure mode and effects analysis (FMEA)](atlas-18.md#k42-09) | [严重度与发生频次分项<br>separate severity and frequency](studio-42.md#t42-09) |
| 15　[批次追溯与召回资料 · Lot traceability and recall records](unit-14.md#k42-11) | [批次追溯 · Lot traceability](atlas-18.md#k42-11) | [重复批号对应的时间记录<br>timestamps separating duplicate lot IDs](studio-42.md#t42-11) |
| 16　[工装和首件 · Setup and first article](unit-20.md#k84-13) | [首件检验 · First article inspection](atlas-18.md#k42-05) <br>[资质核查 · Qualification check](atlas-17.md#k36-02) <br>[采购订单 · Purchase order](atlas-23.md#kx36-4a) <br>[交货计划 · Delivery schedule](atlas-23.md#kx36-4b) | [首件照片和尺寸<br>first article report](project-84.md#s13) |
| 17　[工程变更 · Engineering changes](unit-20.md#k84-14) | [工程变更单 · Engineering change order](atlas-26.md#kt84-03) <br>[变更影响分析 · Change impact analysis](atlas-15.md#k21-11) <br>[版本标记 · Version tag](atlas-13.md#k03-15) <br>[变更日志 · Changelog](atlas-13.md#k05-14) | [变更前后对照<br>change comparison](project-84.md#s14) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f22)　·　[麻省理工学院 · 家具制作作业 · MIT · Furniture Making](https://ocw.mit.edu/courses/4-296-furniture-making-spring-2005/pages/assignments/)　·　[麻省理工学院 · 制造过程控制大纲 · MIT · Control of manufacturing processes](https://ocw.mit.edu/courses/2-830j-control-of-manufacturing-processes-sma-6303-spring-2008/pages/syllabus/)

**延伸阅读 · Companion studies**　[R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　·　[R42 稀缺缺陷样本 · Scarce defect data](STUDIO-RESEARCH.md#r42)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-22.md#l360)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-22.md#l362)

---

<a id="l362"></a>

## 362　物联网监测系统 · IoT monitoring

**[加练 M171　传感器离线与数值没变 · Distinguish stale sensor readings · Practice](fieldbook/practice-29.md#m171)**

> 把[模拟遥测记录]的采样时间、到达时间和最后心跳分开。判断哪些曲线平坦是有新读数，哪些只是重复旧值。

> Separate measurement, arrival and heartbeat times in [mock telemetry]. Distinguish fresh constant values from repeated stale readings.

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C921　低功耗传感网络规划 · Low-power sensor networks](prompts/cases-29.md#c921)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-29.md#c921)

> 根据[采样计划]比较采样频次、耗电与丢失细节。
>
> Compare frequency, energy and lost detail in [sampling plan].

**[C925　远程设备异常诊断界面 · Device diagnostics console](prompts/cases-29.md#c925)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-29.md#c925)

> 将[设备状态]写成在线、数据过期和失联三种界面反馈。
>
> Distinguish online, stale and offline states in [device UI].

**交付 · Deliverable**　传感器模拟、看板和掉线补传测试 · Sensor simulation, dashboard and recovery tests

19 个技能分区 · units　/　68 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f22)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备接口草图、仿真输入和失效边界，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — An interface sketch, simulated inputs and failure limits.

2. **试作 · Prototype**　把“传感器模拟、看板和掉线补传测试”缩成能单独检查的一个样本，用“心跳消息”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Sensor simulation, dashboard and recovery tests). Annotate the first decision involving Heartbeat message. Save the original.

3. **变式 · Stress test**　加入“温度连续不变三小时”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Temperature unchanged for three hours. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　同时检查心跳和读数时间以识别冻结。按同一方法完成其余部分，交付“传感器模拟、看板和掉线补传测试”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Check heartbeat and sample time for stale sensors. Apply the check across the full deliverable (Sensor simulation, dashboard and recovery tests). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 心跳消息 · Heartbeat message

定期报告节点仍在工作

Periodic liveness signal

![心跳消息 · Heartbeat message · 温度连续不变三小时 · Temperature unchanged for three hours → 同时检查心跳和读数时间以识别冻结 · Check heartbeat and sample time for stale sensors](figures/lab-362.png)

**初阶 · Start**

我是第一次做「物联网监测系统」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“心跳消息”（定期报告节点仍在工作），让我指出它在哪里起作用。说明离完成“传感器模拟、看板和掉线补传测试”还差哪一步。

I am new to IoT monitoring. Ask who will use the result and what materials I have. Demonstrate Heartbeat message (Periodic liveness signal) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Sensor simulation, dashboard and recovery tests.

**中阶 · Compare**

为「物联网监测系统」准备两版“传感器模拟、看板和掉线补传测试”。先列所需材料（接口草图、仿真输入和失效边界），缺项留空。A 按正常条件试作，B 只引入“温度连续不变三小时”。对照“心跳消息”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for IoT monitoring. Target — Sensor simulation, dashboard and recovery tests. Gather the inputs (An interface sketch, simulated inputs and failure limits) and mark gaps. Build a baseline, then vary only this condition — Temperature unchanged for three hours. Use Heartbeat message to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「物联网监测系统」的交付评审，审查[我的样稿与原始记录]。验收对象为“传感器模拟、看板和掉线补传测试”。先独立判断，再处理“温度连续不变三小时”。用“心跳消息”复核这一方案——同时检查心跳和读数时间以识别冻结。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for IoT monitoring. Deliverable — Sensor simulation, dashboard and recovery tests. Record your judgment before testing this change — Temperature unchanged for three hours. Evaluate the following proposal using Heartbeat message — Check heartbeat and sample time for stale sensors. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

温度连续不变三小时。同时检查心跳和读数时间以识别冻结。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。

Temperature unchanged for three hours. Check heartbeat and sample time for stale sensors. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour.

### 362　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[电子元件与原理图识读 · Components and schematics](unit-13.md#k41-08) | [引脚 · Pin](atlas-18.md#k41-08) | [引脚编号的观察方向<br>view orientation for pin numbering](studio-41.md#t41-08) |
| 02　[电路板布局评审 · PCB layout reviews](unit-13.md#k41-09) | [走线 · Trace](atlas-18.md#k41-09) | [交叉处的连接标记<br>connection marking at the crossing](studio-41.md#t41-09) |
| 03　[嵌入式软件与传感器 · Embedded software and sensors](unit-13.md#k41-10) | [采样率 · Sample rate](atlas-18.md#k41-10) | [相同时间内记录的样本数<br>sample counts over equal time](studio-41.md#t41-10) |
| 04　[物联网设备与状态设计 · IoT device states](unit-13.md#k41-11) | [状态指示 · Status indication](atlas-18.md#k41-11) | [同图标下补充的文字状态<br>text differentiating shared icons](studio-41.md#t41-11) |
| 05　[机器人运动与仿真 · Robot motion and simulation](unit-13.md#k41-12) | [工作包络 · Workspace envelope](atlas-18.md#k41-12) | [模拟包络与障碍重叠位置<br>simulated envelope overlap](studio-41.md#t41-12) |
| 06　[样机测试与改版记录 · Prototyping and test logs](unit-13.md#k41-13) | [失效模式 · Failure mode](atlas-18.md#k41-13) | [故障影响的下游功能<br>downstream functions affected](studio-41.md#t41-13) |
| 07　[物料清单与版本控制 · Bills of materials and revisions](unit-13.md#k41-14) | [物料清单 · Bill of materials](atlas-18.md#k41-14) | [替代件编号和适用版本<br>substitute ID and applicable version](studio-41.md#t41-14) |
| 08　[来源与血缘 · Lineage](unit-20.md#k88-02) | [数据血缘 · Data lineage](atlas-26.md#kt88-01) <br>[数据溯源 · Data provenance](atlas-17.md#k34-11) <br>[字段映射 · Field mapping](atlas-14.md#k10-04) <br>[统计口径 · Statistical scope](atlas-14.md#k09-06) | [原始行到图表路径<br>row-to-chart trace](project-88.md#s02) |
| 09　[事实粒度 · Fact grain](unit-20.md#k88-03) | [数据粒度 · Data grain](atlas-26.md#kt88-02) <br>[维度建模 · Dimensional modeling](atlas-17.md#k38-03) <br>[事实表 · Fact table](atlas-23.md#kx38-3a) <br>[维度表 · Dimension table](atlas-24.md#kx38-3b) <br>[唯一键 · Unique key](atlas-08.md#ko18-22) <br>[复合键 · Composite key](atlas-08.md#ko18-118) | [六笔借阅事实表<br>loan fact table](project-88.md#s03) |
| 10　[采集与埋点 · Instrumentation](unit-20.md#k88-04) | [事件埋点 · Event tracking](atlas-17.md#k38-02) <br>[埋点方案 · Tracking plan](atlas-23.md#kx38-2a) <br>[埋点实现 · Instrumentation implementation](atlas-23.md#kx38-2b) <br>[连接器 · Connector](atlas-14.md#k11-01) | [事件样本<br>event sample](project-88.md#s04) |
| 11　[更新与历史 · Refresh and history](unit-20.md#k88-05) | [数据新鲜度 · Data freshness](atlas-26.md#kt88-04) <br>[数据断流 · Data outage](atlas-17.md#k38-04) <br>[刷新频率 · Refresh cadence](atlas-17.md#k38-06) <br>[拉链表 · Type 2 slowly changing dimension](atlas-24.md#kx38-4a) <br>[快照表 · Snapshot table](atlas-24.md#kx38-4b) | [最近刷新记录<br>refresh log](project-88.md#s05) |
| 12　[缺失和异常 · Data quality](unit-20.md#k88-06) | [缺失模式 · Missingness pattern](atlas-17.md#k38-05) <br>[脏数据标记 · Dirty flag](atlas-13.md#k06-15) <br>[零分母 · Zero denominator](atlas-08.md#ko18-6) <br>[非空计数 · COUNTA](atlas-08.md#ko18-36) <br>[空白计数 · COUNTBLANK](atlas-08.md#ko18-37) <br>[缺失值填补 · Imputation](atlas-08.md#ko18-120) | [空白和零对比<br>blank vs zero](project-88.md#s06) |
| 13　[语义层与权限 · Semantics and access](unit-20.md#k88-09) | [语义层 · Semantic layer](atlas-26.md#kt88-03) <br>[角色访问控制 · RBAC](atlas-25.md#kt61-26) <br>[最小权限 · Least privilege](atlas-18.md#k40-10) <br>[数据最小化 · Data minimization](atlas-18.md#k40-12) | [按角色可见字段<br>visible fields](project-88.md#s09) |
| 14　[图表和注释 · Chart design](unit-20.md#k88-14) | [图表类型匹配 · Chart-type fit](atlas-17.md#k38-14) <br>[视觉编码 · Visual encoding](atlas-12.md#k01-06) <br>[图例 · Legend](atlas-12.md#k01-07) <br>[坐标轴标签 · Axis label](atlas-13.md#k04-15) <br>[坐标轴基线 · Axis baseline](atlas-08.md#ko18-9) <br>[双轴图 · Dual-axis chart](atlas-08.md#ko18-26) | [图表注释稿<br>annotated chart](project-88.md#s14) |
| 15　[仪表盘与下钻 · Drill-down](unit-20.md#k88-15) | [下钻 · Drill-down](atlas-26.md#kt88-05) <br>[用户仪表盘 · User dashboard](atlas-23.md#kx37-7b) <br>[空状态 · Empty state](atlas-17.md#k37-08) <br>[断点策略 · Breakpoint strategy](atlas-17.md#k37-09) <br>[组件变体 · Component variant](atlas-17.md#k37-10) <br>[图表转述 · Chart transcription](atlas-20.md#k56-02) <br>[对比度 · Contrast ratio](atlas-20.md#k56-07) | [筛选后原始明细<br>filtered rows](project-88.md#s15) |
| 16　[告警和变更 · Monitoring and change](unit-20.md#k88-18) | [告警阈值 · Alert threshold](atlas-17.md#k40-05) <br>[事后复盘 · Post-incident review](atlas-18.md#k40-07) <br>[数据漂移 · Data drift](atlas-24.md#kx38-6a) <br>[概念漂移 · Concept drift](atlas-24.md#kx38-6b) <br>[变更日志 · Changelog](atlas-13.md#k05-14) | [断流告警和处理单<br>stale data response](project-88.md#s18) |
| 17　[场景规则 · Rules](unit-20.md#k85-05) | [场景联动 · Automation scene](atlas-26.md#kt85-01) <br>[定时触发 · Scheduled trigger](atlas-21.md#kx11-2a) <br>[事件触发 · Event trigger](atlas-21.md#kx11-2b) <br>[状态机 · State machine](atlas-07.md#ko16-64) | [触发真值表<br>truth table](project-85.md#s05) |
| 18　[本地和远程 · Local and remote](unit-20.md#k85-08) | [本地控制 · Local control](atlas-26.md#kt85-04) <br>[接口端点 · API endpoint](atlas-25.md#kt61-23) <br>[连接状态 · Connection status](atlas-18.md#k40-14) | [断网可用功能<br>offline functions](project-85.md#s08) |
| 19　[状态与重试 · State and retries](unit-20.md#k85-09) | [设备可用性 · Device availability](atlas-26.md#kt85-05) <br>[幂等性 · Idempotency](atlas-13.md#k06-04) <br>[过期状态 · Stale state](atlas-07.md#ko16-6) <br>[状态一致性 · State consistency](atlas-07.md#ko16-17) <br>[竞态条件 · Race condition](atlas-07.md#ko16-62) <br>[超时 · Timeout](atlas-08.md#ko17-74) | [重复事件结果<br>event replay](project-85.md#s09) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f22)　·　[麻省理工学院 · 工程设计与快速原型作业 · MIT · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)　·　[华盛顿大学 CSE442 交互可视化 · University of Washington CSE442](https://courses.cs.washington.edu/courses/cse442/26wi/a3.html)

**延伸阅读 · Companion studies**　[R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　·　[P88 DashboardQA: Benchmarking Multimodal Agents for Question Answering on Interactive Dashboards](PROJECT-RESEARCH.md#p88)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-22.md#l361)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-22.md#l363)

---

<a id="l363"></a>

## 363　机器人运动仿真 · Robotics simulation

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C941　机械臂取放工作站仿真 · Robotic pick-and-place cell](prompts/cases-31.md#c941)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-31.md#c941)

> 在[仿真工位]改变零件尺寸，比较可达性和节拍，注明未实测。
>
> Vary part size in [simulation]. Compare reach and timing as estimates.

**[C943　服务机器人交互与人工接管 · Service robot handoff](prompts/cases-31.md#c943)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-31.md#c943)

> 给[服务场景]写机器人提示、暂停和请求人工协助的触发条件。
>
> Describe prompts, pauses and human handoff for [service robot].

**[C944　仿生步态与平衡教学 · Legged motion simulation](prompts/cases-31.md#c944)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-31.md#c944)

> 对[虚拟步态]逐帧标支撑区、重心和失衡迹象。
>
> Annotate support, centre of mass and imbalance in [simulated gait].

**交付 · Deliverable**　虚拟机械臂、抓取任务与误差记录 · Virtual arm, pick task and error log

17 个技能分区 · units　/　18 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f22)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备接口草图、仿真输入和失效边界，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — An interface sketch, simulated inputs and failure limits.

2. **试作 · Prototype**　把“虚拟机械臂、抓取任务与误差记录”缩成能单独检查的一个样本，用“逆运动学”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Virtual arm, pick task and error log). Annotate the first decision involving Inverse kinematics. Save the original.

3. **变式 · Stress test**　加入“末端可达但肘部碰桌”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Tool reaches but elbow hits table. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　仿真整段轨迹，终点不能代表途中安全。按同一方法完成其余部分，交付“虚拟机械臂、抓取任务与误差记录”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Simulate the whole path beyond endpoint reach. Apply the check across the full deliverable (Virtual arm, pick task and error log). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 逆运动学 · Inverse kinematics

由目标位姿求关节配置

Find joints for a target pose

![逆运动学 · Inverse kinematics · 末端可达但肘部碰桌 · Tool reaches but elbow hits table → 仿真整段轨迹，终点不能代表途中安全 · Simulate the whole path beyond endpoint reach](figures/lab-363.png)

**初阶 · Start**

我是第一次做「机器人运动仿真」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“逆运动学”（由目标位姿求关节配置），让我指出它在哪里起作用。说明离完成“虚拟机械臂、抓取任务与误差记录”还差哪一步。

I am new to Robotics simulation. Ask who will use the result and what materials I have. Demonstrate Inverse kinematics (Find joints for a target pose) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Virtual arm, pick task and error log.

**中阶 · Compare**

为「机器人运动仿真」准备两版“虚拟机械臂、抓取任务与误差记录”。先列所需材料（接口草图、仿真输入和失效边界），缺项留空。A 按正常条件试作，B 只引入“末端可达但肘部碰桌”。对照“逆运动学”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Robotics simulation. Target — Virtual arm, pick task and error log. Gather the inputs (An interface sketch, simulated inputs and failure limits) and mark gaps. Build a baseline, then vary only this condition — Tool reaches but elbow hits table. Use Inverse kinematics to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「机器人运动仿真」的交付评审，审查[我的样稿与原始记录]。验收对象为“虚拟机械臂、抓取任务与误差记录”。先独立判断，再处理“末端可达但肘部碰桌”。用“逆运动学”复核这一方案——仿真整段轨迹，终点不能代表途中安全。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Robotics simulation. Deliverable — Virtual arm, pick task and error log. Record your judgment before testing this change — Tool reaches but elbow hits table. Evaluate the following proposal using Inverse kinematics — Simulate the whole path beyond endpoint reach. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

末端可达但肘部碰桌。仿真整段轨迹，终点不能代表途中安全。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。

Tool reaches but elbow hits table. Simulate the whole path beyond endpoint reach. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour.

### 363　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[工业设计与产品形态 · Industrial design and form](unit-13.md#k41-01) | [倒角 · Chamfer](atlas-18.md#k41-01) | [两视图的倒角尺寸标注<br>chamfer callouts in both views](studio-41.md#t41-01) |
| 02　[人机尺寸与握持体验 · Ergonomics and fit](unit-13.md#k41-02) | [抓握区 · Grip zone](atlas-18.md#k41-02) | [单手接触区域与盲区<br>one-handed contact and hidden areas](studio-41.md#t41-02) |
| 03　[计算机辅助设计（CAD） · CAD drafting](unit-13.md#k41-03) | [特征树 · Feature tree](atlas-18.md#k41-03) | [受尺寸连带影响的特征<br>features downstream of the dimension](studio-41.md#t41-03) |
| 04　[零件尺寸与公差标注 · Dimensioning and tolerances](unit-13.md#k41-04) | [配合间隙 · Fit clearance](atlas-18.md#k41-04) | [极限组合下的间隙区间<br>clearance range at tolerance extremes](studio-41.md#t41-04) |
| 05　[机械装配与干涉检查 · Assembly and clearance checks](unit-13.md#k41-05) | [装配体 · Assembly](atlas-18.md#k41-05) | [缺少约束后的自由度<br>unconstrained degrees of freedom](studio-41.md#t41-05) |
| 06　[嵌入式软件与传感器 · Embedded software and sensors](unit-13.md#k41-10) | [采样率 · Sample rate](atlas-18.md#k41-10) | [相同时间内记录的样本数<br>sample counts over equal time](studio-41.md#t41-10) |
| 07　[物联网设备与状态设计 · IoT device states](unit-13.md#k41-11) | [状态指示 · Status indication](atlas-18.md#k41-11) | [同图标下补充的文字状态<br>text differentiating shared icons](studio-41.md#t41-11) |
| 08　[机器人运动与仿真 · Robot motion and simulation](unit-13.md#k41-12) | [工作包络 · Workspace envelope](atlas-18.md#k41-12) | [模拟包络与障碍重叠位置<br>simulated envelope overlap](studio-41.md#t41-12) |
| 09　[样机测试与改版记录 · Prototyping and test logs](unit-13.md#k41-13) | [失效模式 · Failure mode](atlas-18.md#k41-13) | [故障影响的下游功能<br>downstream functions affected](studio-41.md#t41-13) |
| 10　[物料清单与版本控制 · Bills of materials and revisions](unit-13.md#k41-14) | [物料清单 · Bill of materials](atlas-18.md#k41-14) | [替代件编号和适用版本<br>substitute ID and applicable version](studio-41.md#t41-14) |
| 11　[参考图与比例设定 · Reference sheets and scale](unit-05.md#k16-01) | [比例基准 · Scale reference](atlas-14.md#k16-01) | [同一参照物的实际尺度<br>reference object scale](studio-16.md#t16-01) |
| 12　[场景搭建与模块化资产 · Modular environments](unit-06.md#k16-04) | [模块拼接 · Modular assembly](atlas-14.md#k16-04) | [旋转后接口方向<br>connector direction after rotation](studio-16.md#t16-04) |
| 13　[骨骼绑定与蒙皮 · Rigging and skinning](unit-06.md#k16-09) | [权重绘制 · Weight painting](atlas-14.md#k16-09) | [两个关节共同影响的顶点<br>vertices shared by two joints](studio-16.md#t16-09) |
| 14　[动作关键帧与曲线 · Keyframes and motion curves](unit-06.md#k16-10) | [缓动曲线 · Easing curve](atlas-14.md#k16-10) | [中点速度与总时长<br>midpoint speed and duration](studio-16.md#t16-10) |
| 15　[布料、粒子与物理模拟 · Cloth, particles and simulation](unit-06.md#k16-13) | [碰撞体积 · Collision volume](atlas-15.md#k16-13) | [碰撞边界与外形的偏差<br>collider-to-mesh gap](studio-16.md#t16-13) |
| 16　[动作捕捉与清理 · Motion capture cleanup](unit-06.md#k16-14) | [滤波平滑 · Filter smoothing](atlas-15.md#k16-14) | [平滑后丢失的动作峰值<br>motion peak lost to smoothing](studio-16.md#t16-14) |
| 17　[力学受力图与运动分析 · Force diagrams and motion](unit-09.md#k28-05) | [自由体图 · Free-body diagram](atlas-16.md#k28-05) | [新增接触对应的力箭头<br>additional contact force arrow](studio-28.md#t28-05) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f22)　·　[麻省理工学院 · 工程设计与快速原型作业 · MIT · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)　·　[卡内基梅隆大学 · 计算机图形学 · Carnegie Mellon · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)

**延伸阅读 · Companion studies**　[R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73)　·　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-22.md#l362)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-22.md#l364)

---

<a id="l364"></a>

## 364　移动机器人导航 · Mobile robot navigation

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C942　仓储机器人多车调度 · Warehouse robot fleet](prompts/cases-31.md#c942)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-31.md#c942)

> 根据[仓库模型]描述多车让行、堵塞与等待热点。
>
> Model yielding, bottlenecks and waits in [warehouse simulation].

**交付 · Deliverable**　室内仿真地图、避障与到达率测试 · Simulated map, obstacle trials and arrival rate

14 个技能分区 · units　/　15 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f22)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备接口草图、仿真输入和失效边界，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — An interface sketch, simulated inputs and failure limits.

2. **试作 · Prototype**　把“室内仿真地图、避障与到达率测试”缩成能单独检查的一个样本，用“代价地图”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Simulated map, obstacle trials and arrival rate). Annotate the first decision involving Costmap. Save the original.

3. **变式 · Stress test**　加入“最短路径贴墙”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Shortest path hugs wall. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　在仿真中加入机身轮廓再查余量。按同一方法完成其余部分，交付“室内仿真地图、避障与到达率测试”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Model body extent to check clearance. Apply the check across the full deliverable (Simulated map, obstacle trials and arrival rate). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 代价地图 · Costmap

按通行代价标出可行空间

Assign traversal costs in space

![代价地图 · Costmap · 最短路径贴墙 · Shortest path hugs wall → 在仿真中加入机身轮廓再查余量 · Model body extent to check clearance](figures/lab-364.png)

**初阶 · Start**

我是第一次做「移动机器人导航」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“代价地图”（按通行代价标出可行空间），让我指出它在哪里起作用。说明离完成“室内仿真地图、避障与到达率测试”还差哪一步。

I am new to Mobile robot navigation. Ask who will use the result and what materials I have. Demonstrate Costmap (Assign traversal costs in space) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Simulated map, obstacle trials and arrival rate.

**中阶 · Compare**

为「移动机器人导航」准备两版“室内仿真地图、避障与到达率测试”。先列所需材料（接口草图、仿真输入和失效边界），缺项留空。A 按正常条件试作，B 只引入“最短路径贴墙”。对照“代价地图”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Mobile robot navigation. Target — Simulated map, obstacle trials and arrival rate. Gather the inputs (An interface sketch, simulated inputs and failure limits) and mark gaps. Build a baseline, then vary only this condition — Shortest path hugs wall. Use Costmap to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「移动机器人导航」的交付评审，审查[我的样稿与原始记录]。验收对象为“室内仿真地图、避障与到达率测试”。先独立判断，再处理“最短路径贴墙”。用“代价地图”复核这一方案——在仿真中加入机身轮廓再查余量。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Mobile robot navigation. Deliverable — Simulated map, obstacle trials and arrival rate. Record your judgment before testing this change — Shortest path hugs wall. Evaluate the following proposal using Costmap — Model body extent to check clearance. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

最短路径贴墙。在仿真中加入机身轮廓再查余量。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。

Shortest path hugs wall. Model body extent to check clearance. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour.

### 364　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[机械装配与干涉检查 · Assembly and clearance checks](unit-13.md#k41-05) | [装配体 · Assembly](atlas-18.md#k41-05) | [缺少约束后的自由度<br>unconstrained degrees of freedom](studio-41.md#t41-05) |
| 02　[嵌入式软件与传感器 · Embedded software and sensors](unit-13.md#k41-10) | [采样率 · Sample rate](atlas-18.md#k41-10) | [相同时间内记录的样本数<br>sample counts over equal time](studio-41.md#t41-10) |
| 03　[物联网设备与状态设计 · IoT device states](unit-13.md#k41-11) | [状态指示 · Status indication](atlas-18.md#k41-11) | [同图标下补充的文字状态<br>text differentiating shared icons](studio-41.md#t41-11) |
| 04　[机器人运动与仿真 · Robot motion and simulation](unit-13.md#k41-12) | [工作包络 · Workspace envelope](atlas-18.md#k41-12) | [模拟包络与障碍重叠位置<br>simulated envelope overlap](studio-41.md#t41-12) |
| 05　[样机测试与改版记录 · Prototyping and test logs](unit-13.md#k41-13) | [失效模式 · Failure mode](atlas-18.md#k41-13) | [故障影响的下游功能<br>downstream functions affected](studio-41.md#t41-13) |
| 06　[参考图与比例设定 · Reference sheets and scale](unit-05.md#k16-01) | [比例基准 · Scale reference](atlas-14.md#k16-01) | [同一参照物的实际尺度<br>reference object scale](studio-16.md#t16-01) |
| 07　[场景搭建与模块化资产 · Modular environments](unit-06.md#k16-04) | [模块拼接 · Modular assembly](atlas-14.md#k16-04) | [旋转后接口方向<br>connector direction after rotation](studio-16.md#t16-04) |
| 08　[布料、粒子与物理模拟 · Cloth, particles and simulation](unit-06.md#k16-13) | [碰撞体积 · Collision volume](atlas-15.md#k16-13) | [碰撞边界与外形的偏差<br>collider-to-mesh gap](studio-16.md#t16-13) |
| 09　[路径规划与资源优化 · Routing and allocation](unit-12.md#k38-12) | [约束满足 · Constraint satisfaction](atlas-17.md#k38-12) | [不能同时满足的约束子集<br>incompatible constraint subset](studio-38.md#t38-12) |
| 10　[地理信息与空间分析 · GIS and spatial analytics](unit-12.md#k38-13) | [空间自相关 · Spatial autocorrelation](atlas-17.md#k38-13) | [跨区重复样本清单<br>observations shared across regions](studio-38.md#t38-13) |
| 11　[关卡地图与难度曲线 · Levels and difficulty curves](unit-06.md#k17-04) | [难度曲线 · Difficulty curve](atlas-15.md#k17-04) | [首次遇见机制时的已有技能<br>skills available at introduction](studio-17.md#t17-04) |
| 12　[非玩家角色行为 · NPC behavior](unit-06.md#k17-08) | [行为树 · Behavior tree](atlas-15.md#k17-08) | [冲突条件的执行顺序<br>priority under simultaneous conditions](studio-17.md#t17-08) |
| 13　[游戏引擎场景与交互 · Engine scenes and interactions](unit-06.md#k17-11) | [碰撞体 · Collider](atlas-15.md#k17-11) | [图形外缘的未响应区<br>unresponsive visible edge](studio-17.md#t17-11) |
| 14　[测试设计与回归用例 · Test planning and regression suites](unit-03.md#k06-12) | [边界条件 · Edge case](atlas-13.md#k06-12) | [空输入的预期返回值<br>expected empty result](studio-06.md#t06-12) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f22)　·　[麻省理工学院 · 家具制作作业 · MIT · Furniture Making](https://ocw.mit.edu/courses/4-296-furniture-making-spring-2005/pages/assignments/)　·　[哈佛大学 CS50 · Python 单元测试讲义 · Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

**延伸阅读 · Companion studies**　[R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　·　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-22.md#l363)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-22.md#l365)

---

<a id="l365"></a>

## 365　工业自动化仿真 · Industrial automation simulation

**交付 · Deliverable**　虚拟输送线、联锁状态与故障回放 · Virtual line, interlocks and fault playback

20 个技能分区 · units　/　32 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f22)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备接口草图、仿真输入和失效边界，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — An interface sketch, simulated inputs and failure limits.

2. **试作 · Prototype**　把“虚拟输送线、联锁状态与故障回放”缩成能单独检查的一个样本，用“互锁”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Virtual line, interlocks and fault playback). Annotate the first decision involving Interlock. Save the original.

3. **变式 · Stress test**　加入“虚拟下游占用上游仍送料”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Simulated downstream station busy. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　在仿真枚举禁止组合以查冲突。按同一方法完成其余部分，交付“虚拟输送线、联锁状态与故障回放”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Enumerate forbidden simulated states to find conflicts. Apply the check across the full deliverable (Virtual line, interlocks and fault playback). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 互锁 · Interlock

用前置状态限制动作

Block actions until prerequisites hold

![互锁 · Interlock · 虚拟下游占用上游仍送料 · Simulated downstream station busy → 在仿真枚举禁止组合以查冲突 · Enumerate forbidden simulated states to find conflicts](figures/lab-365.png)

**初阶 · Start**

我是第一次做「工业自动化仿真」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“互锁”（用前置状态限制动作），让我指出它在哪里起作用。说明离完成“虚拟输送线、联锁状态与故障回放”还差哪一步。

I am new to Industrial automation simulation. Ask who will use the result and what materials I have. Demonstrate Interlock (Block actions until prerequisites hold) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Virtual line, interlocks and fault playback.

**中阶 · Compare**

为「工业自动化仿真」准备两版“虚拟输送线、联锁状态与故障回放”。先列所需材料（接口草图、仿真输入和失效边界），缺项留空。A 按正常条件试作，B 只引入“虚拟下游占用上游仍送料”。对照“互锁”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Industrial automation simulation. Target — Virtual line, interlocks and fault playback. Gather the inputs (An interface sketch, simulated inputs and failure limits) and mark gaps. Build a baseline, then vary only this condition — Simulated downstream station busy. Use Interlock to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「工业自动化仿真」的交付评审，审查[我的样稿与原始记录]。验收对象为“虚拟输送线、联锁状态与故障回放”。先独立判断，再处理“虚拟下游占用上游仍送料”。用“互锁”复核这一方案——在仿真枚举禁止组合以查冲突。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Industrial automation simulation. Deliverable — Virtual line, interlocks and fault playback. Record your judgment before testing this change — Simulated downstream station busy. Evaluate the following proposal using Interlock — Enumerate forbidden simulated states to find conflicts. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

虚拟下游占用上游仍送料。在仿真枚举禁止组合以查冲突。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。

Simulated downstream station busy. Enumerate forbidden simulated states to find conflicts. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour.

### 365　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[可制造性评审 · Design for manufacturing](unit-13.md#k42-01) | [可制造性 · Manufacturability](atlas-18.md#k42-01) | [批量情境新增的重复性要求<br>repeatability requirement at scale](studio-42.md#t42-01) |
| 02　[工艺路线与工序卡 · Process routes and work instructions](unit-13.md#k42-02) | [工艺路线 · Process routing](atlas-18.md#k42-02) | [调序后缺少的前置输入<br>missing input after reordering](studio-42.md#t42-02) |
| 03　[生产排程与瓶颈分析 · Production schedules and bottlenecks](unit-13.md#k42-03) | [瓶颈工序 · Bottleneck operation](atlas-18.md#k42-03) | [产能受限的首个环节<br>first capacity bottleneck](studio-42.md#t42-03) |
| 04　[车间布局与工位平衡 · Factory layout and line balancing](unit-13.md#k42-04) | [价值流图 · Value stream map](atlas-18.md#k42-04) | [未计入总时长的等待段<br>unrecorded waiting interval](studio-42.md#t42-04) |
| 05　[首件确认与来料检验 · First article and incoming inspections](unit-13.md#k42-05) | [首件检验 · First article inspection](atlas-18.md#k42-05) | [首件未记录的检验项<br>missing first-article field](studio-42.md#t42-05) |
| 06　[过程控制图与变异分析 · Process control charts](unit-13.md#k42-08) | [控制界限 · Control limits](atlas-18.md#k42-08) | [控制限和规格限各自来源<br>sources of control and specification limits](studio-42.md#t42-08) |
| 07　[失效模式与影响分析 · Failure mode and effects analysis](unit-14.md#k42-09) | [失效模式与影响分析 · Failure mode and effects analysis (FMEA)](atlas-18.md#k42-09) | [严重度与发生频次分项<br>separate severity and frequency](studio-42.md#t42-09) |
| 08　[质量异常与纠正措施 · Nonconformities and corrective actions](unit-14.md#k42-10) | [临时遏制措施 · Interim containment](atlas-18.md#k42-10) | [缺少隔离凭据的批次<br>lot lacking containment record](studio-42.md#t42-10) |
| 09　[批次追溯与召回资料 · Lot traceability and recall records](unit-14.md#k42-11) | [批次追溯 · Lot traceability](atlas-18.md#k42-11) | [重复批号对应的时间记录<br>timestamps separating duplicate lot IDs](studio-42.md#t42-11) |
| 10　[设备保养与停机分析 · Maintenance and downtime analysis](unit-14.md#k42-12) | [停机时间 · Downtime](atlas-18.md#k42-12) | [跨班次停机的去重时长<br>downtime excluding shift overlap](studio-42.md#t42-12) |
| 11　[电子元件与原理图识读 · Components and schematics](unit-13.md#k41-08) | [引脚 · Pin](atlas-18.md#k41-08) | [引脚编号的观察方向<br>view orientation for pin numbering](studio-41.md#t41-08) |
| 12　[电路板布局评审 · PCB layout reviews](unit-13.md#k41-09) | [走线 · Trace](atlas-18.md#k41-09) | [交叉处的连接标记<br>connection marking at the crossing](studio-41.md#t41-09) |
| 13　[嵌入式软件与传感器 · Embedded software and sensors](unit-13.md#k41-10) | [采样率 · Sample rate](atlas-18.md#k41-10) | [相同时间内记录的样本数<br>sample counts over equal time](studio-41.md#t41-10) |
| 14　[物联网设备与状态设计 · IoT device states](unit-13.md#k41-11) | [状态指示 · Status indication](atlas-18.md#k41-11) | [同图标下补充的文字状态<br>text differentiating shared icons](studio-41.md#t41-11) |
| 15　[机器人运动与仿真 · Robot motion and simulation](unit-13.md#k41-12) | [工作包络 · Workspace envelope](atlas-18.md#k41-12) | [模拟包络与障碍重叠位置<br>simulated envelope overlap](studio-41.md#t41-12) |
| 16　[样机测试与改版记录 · Prototyping and test logs](unit-13.md#k41-13) | [失效模式 · Failure mode](atlas-18.md#k41-13) | [故障影响的下游功能<br>downstream functions affected](studio-41.md#t41-13) |
| 17　[物料清单与版本控制 · Bills of materials and revisions](unit-13.md#k41-14) | [物料清单 · Bill of materials](atlas-18.md#k41-14) | [替代件编号和适用版本<br>substitute ID and applicable version](studio-41.md#t41-14) |
| 18　[场景规则 · Rules](unit-20.md#k85-05) | [场景联动 · Automation scene](atlas-26.md#kt85-01) <br>[定时触发 · Scheduled trigger](atlas-21.md#kx11-2a) <br>[事件触发 · Event trigger](atlas-21.md#kx11-2b) <br>[状态机 · State machine](atlas-07.md#ko16-64) | [触发真值表<br>truth table](project-85.md#s05) |
| 19　[阈值与防抖 · Thresholds](unit-20.md#k85-06) | [迟滞 · Hysteresis](atlas-26.md#kt85-03) <br>[防抖 · Debounce](atlas-07.md#ko16-43) <br>[节流 · Throttle](atlas-07.md#ko16-44) <br>[边界条件 · Edge case](atlas-13.md#k06-12) | [临界亮度变化曲线<br>threshold trace](project-85.md#s06) |
| 20　[状态与重试 · State and retries](unit-20.md#k85-09) | [设备可用性 · Device availability](atlas-26.md#kt85-05) <br>[幂等性 · Idempotency](atlas-13.md#k06-04) <br>[过期状态 · Stale state](atlas-07.md#ko16-6) <br>[状态一致性 · State consistency](atlas-07.md#ko16-17) <br>[竞态条件 · Race condition](atlas-07.md#ko16-62) <br>[超时 · Timeout](atlas-08.md#ko17-74) | [重复事件结果<br>event replay](project-85.md#s09) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f22)　·　[麻省理工学院 · 工程设计与快速原型作业 · MIT · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)　·　[麻省理工学院 · 制造过程控制大纲 · MIT · Control of manufacturing processes](https://ocw.mit.edu/courses/2-830j-control-of-manufacturing-processes-sma-6303-spring-2008/pages/syllabus/)

**延伸阅读 · Companion studies**　[R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　·　[R42 稀缺缺陷样本 · Scarce defect data](STUDIO-RESEARCH.md#r42)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-22.md#l364)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-22.md#l366)

---

<a id="l366"></a>

## 366　参数化 CAD 机械设计 · Parametric CAD

**交付 · Deliverable**　参数零件、装配图与干涉检查 · Parametric parts, assembly and interference check

18 个技能分区 · units　/　42 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f22)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备接口草图、仿真输入和失效边界，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — An interface sketch, simulated inputs and failure limits.

2. **试作 · Prototype**　把“参数零件、装配图与干涉检查”缩成能单独检查的一个样本，用“参数约束”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Parametric parts, assembly and interference check). Annotate the first decision involving Parametric constraint. Save the original.

3. **变式 · Stress test**　加入“改板宽孔位跑出边界”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Hole leaves resized plate. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　联动边距后测极限宽度以防失效。按同一方法完成其余部分，交付“参数零件、装配图与干涉检查”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Constrain offsets and test width limits. Apply the check across the full deliverable (Parametric parts, assembly and interference check). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 参数约束 · Parametric constraint

把尺寸关系写成联动规则

Link dimensions through rules

![参数约束 · Parametric constraint · 改板宽孔位跑出边界 · Hole leaves resized plate → 联动边距后测极限宽度以防失效 · Constrain offsets and test width limits](figures/lab-366.png)

**初阶 · Start**

我是第一次做「参数化 CAD 机械设计」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“参数约束”（把尺寸关系写成联动规则），让我指出它在哪里起作用。说明离完成“参数零件、装配图与干涉检查”还差哪一步。

I am new to Parametric CAD. Ask who will use the result and what materials I have. Demonstrate Parametric constraint (Link dimensions through rules) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Parametric parts, assembly and interference check.

**中阶 · Compare**

为「参数化 CAD 机械设计」准备两版“参数零件、装配图与干涉检查”。先列所需材料（接口草图、仿真输入和失效边界），缺项留空。A 按正常条件试作，B 只引入“改板宽孔位跑出边界”。对照“参数约束”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Parametric CAD. Target — Parametric parts, assembly and interference check. Gather the inputs (An interface sketch, simulated inputs and failure limits) and mark gaps. Build a baseline, then vary only this condition — Hole leaves resized plate. Use Parametric constraint to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「参数化 CAD 机械设计」的交付评审，审查[我的样稿与原始记录]。验收对象为“参数零件、装配图与干涉检查”。先独立判断，再处理“改板宽孔位跑出边界”。用“参数约束”复核这一方案——联动边距后测极限宽度以防失效。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Parametric CAD. Deliverable — Parametric parts, assembly and interference check. Record your judgment before testing this change — Hole leaves resized plate. Evaluate the following proposal using Parametric constraint — Constrain offsets and test width limits. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

改板宽孔位跑出边界。联动边距后测极限宽度以防失效。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。

Hole leaves resized plate. Constrain offsets and test width limits. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour.

### 366　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[工业设计与产品形态 · Industrial design and form](unit-13.md#k41-01) | [倒角 · Chamfer](atlas-18.md#k41-01) | [两视图的倒角尺寸标注<br>chamfer callouts in both views](studio-41.md#t41-01) |
| 02　[人机尺寸与握持体验 · Ergonomics and fit](unit-13.md#k41-02) | [抓握区 · Grip zone](atlas-18.md#k41-02) | [单手接触区域与盲区<br>one-handed contact and hidden areas](studio-41.md#t41-02) |
| 03　[计算机辅助设计（CAD） · CAD drafting](unit-13.md#k41-03) | [特征树 · Feature tree](atlas-18.md#k41-03) | [受尺寸连带影响的特征<br>features downstream of the dimension](studio-41.md#t41-03) |
| 04　[零件尺寸与公差标注 · Dimensioning and tolerances](unit-13.md#k41-04) | [配合间隙 · Fit clearance](atlas-18.md#k41-04) | [极限组合下的间隙区间<br>clearance range at tolerance extremes](studio-41.md#t41-04) |
| 05　[机械装配与干涉检查 · Assembly and clearance checks](unit-13.md#k41-05) | [装配体 · Assembly](atlas-18.md#k41-05) | [缺少约束后的自由度<br>unconstrained degrees of freedom](studio-41.md#t41-05) |
| 06　[材料选型与成本比较 · Materials and cost trade-offs](unit-13.md#k41-06) | [材料牌号 · Material grade](atlas-18.md#k41-06) | [完整牌号和规格表出处<br>full grade and specification source](studio-41.md#t41-06) |
| 07　[3D 打印与切片预览 · 3D printing and slicing](unit-13.md#k41-07) | [支撑结构 · Support structure](atlas-18.md#k41-07) | [预览中的新增悬空范围<br>new overhang in preview](studio-41.md#t41-07) |
| 08　[机器人运动与仿真 · Robot motion and simulation](unit-13.md#k41-12) | [工作包络 · Workspace envelope](atlas-18.md#k41-12) | [模拟包络与障碍重叠位置<br>simulated envelope overlap](studio-41.md#t41-12) |
| 09　[样机测试与改版记录 · Prototyping and test logs](unit-13.md#k41-13) | [失效模式 · Failure mode](atlas-18.md#k41-13) | [故障影响的下游功能<br>downstream functions affected](studio-41.md#t41-13) |
| 10　[物料清单与版本控制 · Bills of materials and revisions](unit-13.md#k41-14) | [物料清单 · Bill of materials](atlas-18.md#k41-14) | [替代件编号和适用版本<br>substitute ID and applicable version](studio-41.md#t41-14) |
| 11　[纸模与折线 · Paper model](unit-20.md#k84-04) | [折痕 · Crease](atlas-19.md#k49-02) <br>[刀模线 · Dieline](atlas-12.md#k01-02) <br>[三视图 · Turnaround](atlas-12.md#k01-09) <br>[支撑结构 · Support structure](atlas-18.md#k41-07) | [折线刀模图<br>crease layout](project-84.md#s04) |
| 12　[几何与参数 · Parametric design](unit-20.md#k84-05) | [倒角 · Chamfer](atlas-18.md#k41-01) <br>[特征树 · Feature tree](atlas-18.md#k41-03) <br>[布尔运算 · Boolean operation](atlas-14.md#k16-02) <br>[倒角 · Bevel](atlas-21.md#kx16-3a) <br>[圆角 · Fillet](atlas-21.md#kx16-3b) <br>[参数滑块 · Parameter slider](atlas-16.md#k28-14) | [参数草图<br>dimension sketch](project-84.md#s05) |
| 13　[装配和剖视 · Assembly](unit-20.md#k84-06) | [配合间隙 · Fit clearance](atlas-18.md#k41-04) <br>[装配体 · Assembly](atlas-18.md#k41-05) <br>[爆炸图 · Exploded view](atlas-24.md#kx41-2a) <br>[剖视图 · Section view](atlas-24.md#kx41-2b) <br>[爆炸路径 · Exploded path](atlas-15.md#k16-15) | [装配顺序图<br>assembly order](project-84.md#s06) |
| 14　[尺寸公差 · Tolerances](unit-20.md#k84-07) | [公差叠加 · Tolerance stack-up](atlas-26.md#kt84-02) <br>[公称尺寸 · Nominal dimension](atlas-24.md#kx41-1a) <br>[极限尺寸 · Limit dimensions](atlas-24.md#kx41-1b) <br>[测量误差 · Measurement error](atlas-06.md#ko15-11) <br>[最小间隙 · Minimum clearance](atlas-06.md#ko15-28) <br>[尺寸图 · Dimension drawing](atlas-06.md#ko15-29) | [最大最小间隙表<br>clearance limits](project-84.md#s07) |
| 15　[材料与替换 · Materials](unit-20.md#k84-08) | [材料牌号 · Material grade](atlas-18.md#k41-06) <br>[小样 · Material sample](atlas-18.md#k43-10) <br>[功能单位 · Functional unit](atlas-20.md#k59-07) <br>[可回收物 · Recyclable waste](atlas-20.md#k59-08) | [纸厚替换试片<br>material trials](project-84.md#s08) |
| 16　[失效和验证 · Failure analysis](unit-20.md#k84-11) | [失效模式 · Failure mode](atlas-18.md#k41-13) <br>[失效模式与影响分析 · Failure mode and effects analysis (FMEA)](atlas-18.md#k42-09) <br>[临时遏制措施 · Interim containment](atlas-18.md#k42-10) <br>[事前失败分析 · Premortem](atlas-15.md#k23-10) | [失稳情形记录<br>failure cases](project-84.md#s11) |
| 17　[测量与样本 · Metrology](unit-20.md#k84-12) | [样本量 · Sample size](atlas-18.md#k42-06) <br>[测量重复性 · Measurement repeatability](atlas-18.md#k42-07) <br>[控制界限 · Control limits](atlas-18.md#k42-08) <br>[准确度 · Accuracy](atlas-24.md#kx42-1a) <br>[精密度 · Precision](atlas-24.md#kx42-1b) | [重复量测表<br>repeat readings](project-84.md#s12) |
| 18　[工程变更 · Engineering changes](unit-20.md#k84-14) | [工程变更单 · Engineering change order](atlas-26.md#kt84-03) <br>[变更影响分析 · Change impact analysis](atlas-15.md#k21-11) <br>[版本标记 · Version tag](atlas-13.md#k03-15) <br>[变更日志 · Changelog](atlas-13.md#k05-14) | [变更前后对照<br>change comparison](project-84.md#s14) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f22)　·　[麻省理工学院 · 工程设计与快速原型作业 · MIT · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)　·　[卡内基梅隆大学 · 计算机图形学 · Carnegie Mellon · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)

**延伸阅读 · Companion studies**　[R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73)　·　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-22.md#l365)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-22.md#l367)

---

<a id="l367"></a>

## 367　3D 打印从模型到实物 · 3D printing

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C936　增材制造批次一致性 · Additive manufacturing consistency](prompts/cases-30.md#c936)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-30.md#c936)

> 对[打印样本]控制材料和方向，比较批次尺寸偏差。
>
> Compare [print lots] at matched material and orientation.

**交付 · Deliverable**　切片对照、试件与尺寸检验 · Slicer comparison, prints and dimensional checks

18 个技能分区 · units　/　49 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f22)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备接口草图、仿真输入和失效边界，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — An interface sketch, simulated inputs and failure limits.

2. **试作 · Prototype**　把“切片对照、试件与尺寸检验”缩成能单独检查的一个样本，用“切片层高”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Slicer comparison, prints and dimensional checks). Annotate the first decision involving Layer height. Save the original.

3. **变式 · Stress test**　加入“曲面出现台阶”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Visible steps on curves. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　固定方向试两层高，对照耗时和表面。按同一方法完成其余部分，交付“切片对照、试件与尺寸检验”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Compare time and finish at fixed orientation. Apply the check across the full deliverable (Slicer comparison, prints and dimensional checks). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 切片层高 · Layer height

打印时每层的标称厚度

Nominal thickness of each printed layer

![切片层高 · Layer height · 曲面出现台阶 · Visible steps on curves → 固定方向试两层高，对照耗时和表面 · Compare time and finish at fixed orientation](figures/lab-367.png)

**初阶 · Start**

我是第一次做「3D 打印从模型到实物」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“切片层高”（打印时每层的标称厚度），让我指出它在哪里起作用。说明离完成“切片对照、试件与尺寸检验”还差哪一步。

I am new to 3D printing. Ask who will use the result and what materials I have. Demonstrate Layer height (Nominal thickness of each printed layer) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Slicer comparison, prints and dimensional checks.

**中阶 · Compare**

为「3D 打印从模型到实物」准备两版“切片对照、试件与尺寸检验”。先列所需材料（接口草图、仿真输入和失效边界），缺项留空。A 按正常条件试作，B 只引入“曲面出现台阶”。对照“切片层高”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for 3D printing. Target — Slicer comparison, prints and dimensional checks. Gather the inputs (An interface sketch, simulated inputs and failure limits) and mark gaps. Build a baseline, then vary only this condition — Visible steps on curves. Use Layer height to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「3D 打印从模型到实物」的交付评审，审查[我的样稿与原始记录]。验收对象为“切片对照、试件与尺寸检验”。先独立判断，再处理“曲面出现台阶”。用“切片层高”复核这一方案——固定方向试两层高，对照耗时和表面。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for 3D printing. Deliverable — Slicer comparison, prints and dimensional checks. Record your judgment before testing this change — Visible steps on curves. Evaluate the following proposal using Layer height — Compare time and finish at fixed orientation. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

曲面出现台阶。固定方向试两层高，对照耗时和表面。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。

Visible steps on curves. Compare time and finish at fixed orientation. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour.

### 367　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[工业设计与产品形态 · Industrial design and form](unit-13.md#k41-01) | [倒角 · Chamfer](atlas-18.md#k41-01) | [两视图的倒角尺寸标注<br>chamfer callouts in both views](studio-41.md#t41-01) |
| 02　[计算机辅助设计（CAD） · CAD drafting](unit-13.md#k41-03) | [特征树 · Feature tree](atlas-18.md#k41-03) | [受尺寸连带影响的特征<br>features downstream of the dimension](studio-41.md#t41-03) |
| 03　[零件尺寸与公差标注 · Dimensioning and tolerances](unit-13.md#k41-04) | [配合间隙 · Fit clearance](atlas-18.md#k41-04) | [极限组合下的间隙区间<br>clearance range at tolerance extremes](studio-41.md#t41-04) |
| 04　[机械装配与干涉检查 · Assembly and clearance checks](unit-13.md#k41-05) | [装配体 · Assembly](atlas-18.md#k41-05) | [缺少约束后的自由度<br>unconstrained degrees of freedom](studio-41.md#t41-05) |
| 05　[材料选型与成本比较 · Materials and cost trade-offs](unit-13.md#k41-06) | [材料牌号 · Material grade](atlas-18.md#k41-06) | [完整牌号和规格表出处<br>full grade and specification source](studio-41.md#t41-06) |
| 06　[3D 打印与切片预览 · 3D printing and slicing](unit-13.md#k41-07) | [支撑结构 · Support structure](atlas-18.md#k41-07) | [预览中的新增悬空范围<br>new overhang in preview](studio-41.md#t41-07) |
| 07　[样机测试与改版记录 · Prototyping and test logs](unit-13.md#k41-13) | [失效模式 · Failure mode](atlas-18.md#k41-13) | [故障影响的下游功能<br>downstream functions affected](studio-41.md#t41-13) |
| 08　[物料清单与版本控制 · Bills of materials and revisions](unit-13.md#k41-14) | [物料清单 · Bill of materials](atlas-18.md#k41-14) | [替代件编号和适用版本<br>substitute ID and applicable version](studio-41.md#t41-14) |
| 09　[纸模与折线 · Paper model](unit-20.md#k84-04) | [折痕 · Crease](atlas-19.md#k49-02) <br>[刀模线 · Dieline](atlas-12.md#k01-02) <br>[三视图 · Turnaround](atlas-12.md#k01-09) <br>[支撑结构 · Support structure](atlas-18.md#k41-07) | [折线刀模图<br>crease layout](project-84.md#s04) |
| 10　[几何与参数 · Parametric design](unit-20.md#k84-05) | [倒角 · Chamfer](atlas-18.md#k41-01) <br>[特征树 · Feature tree](atlas-18.md#k41-03) <br>[布尔运算 · Boolean operation](atlas-14.md#k16-02) <br>[倒角 · Bevel](atlas-21.md#kx16-3a) <br>[圆角 · Fillet](atlas-21.md#kx16-3b) <br>[参数滑块 · Parameter slider](atlas-16.md#k28-14) | [参数草图<br>dimension sketch](project-84.md#s05) |
| 11　[装配和剖视 · Assembly](unit-20.md#k84-06) | [配合间隙 · Fit clearance](atlas-18.md#k41-04) <br>[装配体 · Assembly](atlas-18.md#k41-05) <br>[爆炸图 · Exploded view](atlas-24.md#kx41-2a) <br>[剖视图 · Section view](atlas-24.md#kx41-2b) <br>[爆炸路径 · Exploded path](atlas-15.md#k16-15) | [装配顺序图<br>assembly order](project-84.md#s06) |
| 12　[尺寸公差 · Tolerances](unit-20.md#k84-07) | [公差叠加 · Tolerance stack-up](atlas-26.md#kt84-02) <br>[公称尺寸 · Nominal dimension](atlas-24.md#kx41-1a) <br>[极限尺寸 · Limit dimensions](atlas-24.md#kx41-1b) <br>[测量误差 · Measurement error](atlas-06.md#ko15-11) <br>[最小间隙 · Minimum clearance](atlas-06.md#ko15-28) <br>[尺寸图 · Dimension drawing](atlas-06.md#ko15-29) | [最大最小间隙表<br>clearance limits](project-84.md#s07) |
| 13　[材料与替换 · Materials](unit-20.md#k84-08) | [材料牌号 · Material grade](atlas-18.md#k41-06) <br>[小样 · Material sample](atlas-18.md#k43-10) <br>[功能单位 · Functional unit](atlas-20.md#k59-07) <br>[可回收物 · Recyclable waste](atlas-20.md#k59-08) | [纸厚替换试片<br>material trials](project-84.md#s08) |
| 14　[失效和验证 · Failure analysis](unit-20.md#k84-11) | [失效模式 · Failure mode](atlas-18.md#k41-13) <br>[失效模式与影响分析 · Failure mode and effects analysis (FMEA)](atlas-18.md#k42-09) <br>[临时遏制措施 · Interim containment](atlas-18.md#k42-10) <br>[事前失败分析 · Premortem](atlas-15.md#k23-10) | [失稳情形记录<br>failure cases](project-84.md#s11) |
| 15　[测量与样本 · Metrology](unit-20.md#k84-12) | [样本量 · Sample size](atlas-18.md#k42-06) <br>[测量重复性 · Measurement repeatability](atlas-18.md#k42-07) <br>[控制界限 · Control limits](atlas-18.md#k42-08) <br>[准确度 · Accuracy](atlas-24.md#kx42-1a) <br>[精密度 · Precision](atlas-24.md#kx42-1b) | [重复量测表<br>repeat readings](project-84.md#s12) |
| 16　[工装和首件 · Setup and first article](unit-20.md#k84-13) | [首件检验 · First article inspection](atlas-18.md#k42-05) <br>[资质核查 · Qualification check](atlas-17.md#k36-02) <br>[采购订单 · Purchase order](atlas-23.md#kx36-4a) <br>[交货计划 · Delivery schedule](atlas-23.md#kx36-4b) | [首件照片和尺寸<br>first article report](project-84.md#s13) |
| 17　[小批试产 · Pilot batch](unit-20.md#k84-15) | [试产 · Pilot production](atlas-26.md#kt84-04) <br>[批次追溯 · Lot traceability](atlas-18.md#k42-11) <br>[停机时间 · Downtime](atlas-18.md#k42-12) <br>[用户验收测试 · UAT](atlas-26.md#kt70-04) | [批次追溯卡<br>batch record](project-84.md#s15) |
| 18　[良率与纠偏 · Yield and corrections](unit-20.md#k84-16) | [良率 · Yield](atlas-26.md#kt84-05) <br>[纠正 · Correction](atlas-24.md#kx42-2a) <br>[纠正措施 · Corrective action](atlas-24.md#kx42-2b) <br>[计划、执行、检查、处理循环 · Plan–Do–Check–Act (PDCA)](atlas-18.md#k42-13) <br>[纠正措施 · Corrective action](atlas-17.md#k36-13) | [良率与返工分表<br>yield and rework](project-84.md#s16) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f22)　·　[麻省理工学院 · 工程设计与快速原型作业 · MIT · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)　·　[伦敦艺术大学切尔西艺术学院 · 手工装帧短课 · Chelsea College of Arts / UAL · Bookbinding short course](https://www.arts.ac.uk/subjects/fine-art/short-courses/book-arts/bookbinding-short-course-chelsea)

**延伸阅读 · Companion studies**　[R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73)　·　[R49 材料与创作 · Material dialogue](STUDIO-RESEARCH.md#r49)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-22.md#l366)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-22.md#l368)

---

<a id="l368"></a>

## 368　结构受力模拟 · Structural simulation

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C916　芯片封装与散热概念评估 · Chip packaging and thermal concepts](prompts/cases-29.md#c916)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-29.md#c916)

> 针对[芯片封装剖面]标热路径、材料边界与假设。
>
> Map heat paths and assumptions on [package section].

**[C988　桥梁结构概念比选 · Bridge concept comparison](prompts/cases-34.md#c988)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-34.md#c988)

> 用[桥型模型]比较跨度、支承与传力路径，标出仿真假设。
>
> Compare spans, supports and load paths in [bridge models].

**交付 · Deliverable**　教学模型、载荷假设与变形对照 · Teaching model, load assumptions and deformation

18 个技能分区 · units　/　30 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f22)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备接口草图、仿真输入和失效边界，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — An interface sketch, simulated inputs and failure limits.

2. **试作 · Prototype**　把“教学模型、载荷假设与变形对照”缩成能单独检查的一个样本，用“网格收敛”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Teaching model, load assumptions and deformation). Annotate the first decision involving Mesh convergence. Save the original.

3. **变式 · Stress test**　加入“网格减半位移仍变”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Displacement changes with refinement. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　逐级比较同点位移，颜色相似不足为证。按同一方法完成其余部分，交付“教学模型、载荷假设与变形对照”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Compare the same point across refinements. Apply the check across the full deliverable (Teaching model, load assumptions and deformation). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 网格收敛 · Mesh convergence

加密网格后关注量趋于稳定

Tracked result stabilises under refinement

![网格收敛 · Mesh convergence · 网格减半位移仍变 · Displacement changes with refinement → 逐级比较同点位移，颜色相似不足为证 · Compare the same point across refinements](figures/lab-368.png)

**初阶 · Start**

我是第一次做「结构受力模拟」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“网格收敛”（加密网格后关注量趋于稳定），让我指出它在哪里起作用。说明离完成“教学模型、载荷假设与变形对照”还差哪一步。

I am new to Structural simulation. Ask who will use the result and what materials I have. Demonstrate Mesh convergence (Tracked result stabilises under refinement) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Teaching model, load assumptions and deformation.

**中阶 · Compare**

为「结构受力模拟」准备两版“教学模型、载荷假设与变形对照”。先列所需材料（接口草图、仿真输入和失效边界），缺项留空。A 按正常条件试作，B 只引入“网格减半位移仍变”。对照“网格收敛”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Structural simulation. Target — Teaching model, load assumptions and deformation. Gather the inputs (An interface sketch, simulated inputs and failure limits) and mark gaps. Build a baseline, then vary only this condition — Displacement changes with refinement. Use Mesh convergence to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「结构受力模拟」的交付评审，审查[我的样稿与原始记录]。验收对象为“教学模型、载荷假设与变形对照”。先独立判断，再处理“网格减半位移仍变”。用“网格收敛”复核这一方案——逐级比较同点位移，颜色相似不足为证。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Structural simulation. Deliverable — Teaching model, load assumptions and deformation. Record your judgment before testing this change — Displacement changes with refinement. Evaluate the following proposal using Mesh convergence — Compare the same point across refinements. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

网格减半位移仍变。逐级比较同点位移，颜色相似不足为证。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。

Displacement changes with refinement. Compare the same point across refinements. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour.

### 368　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[代数与函数图像 · Algebra and function plots](unit-09.md#k28-01) | [零点 · Zero](atlas-16.md#k28-01) | [平移后零点坐标<br>translated root coordinates](studio-28.md#t28-01) |
| 02　[几何作图与空间想象 · Geometry and spatial reasoning](unit-09.md#k28-02) | [辅助线 · Construction line](atlas-16.md#k28-02) | [失去推导依据的角或边<br>angle or side losing its derivation](studio-28.md#t28-02) |
| 03　[微积分与线性代数直觉 · Calculus and linear algebra intuition](unit-09.md#k28-03) | [梯度 · Gradient](atlas-16.md#k28-03) | [缩放前后对应偏导数<br>partial derivative under rescaling](studio-28.md#t28-03) |
| 04　[概率与统计模拟 · Probability and statistics simulations](unit-09.md#k28-04) | [随机种子 · Random seed](atlas-16.md#k28-04) | [随机种子对应的两次结果<br>paired seeds and outcomes](studio-28.md#t28-04) |
| 05　[力学受力图与运动分析 · Force diagrams and motion](unit-09.md#k28-05) | [自由体图 · Free-body diagram](atlas-16.md#k28-05) | [新增接触对应的力箭头<br>additional contact force arrow](studio-28.md#t28-05) |
| 06　[科学史与发现过程 · History of science](unit-09.md#k28-12) | [可证伪性 · Falsifiability](atlas-16.md#k28-12) | [两假说给出不同预期的条件<br>condition separating predictions](studio-28.md#t28-12) |
| 07　[单位换算与数量级估算 · Units and orders of magnitude](unit-09.md#k28-13) | [数量级 · Order of magnitude](atlas-16.md#k28-13) | [统一前缀后的数值<br>values under a common prefix](studio-28.md#t28-13) |
| 08　[虚拟科学演示与读图练习 · Virtual demonstrations and diagram reading](unit-09.md#k28-14) | [参数滑块 · Parameter slider](atlas-16.md#k28-14) | [端点与邻近值的表现<br>endpoint versus neighbouring values](studio-28.md#t28-14) |
| 09　[计算机辅助设计（CAD） · CAD drafting](unit-13.md#k41-03) | [特征树 · Feature tree](atlas-18.md#k41-03) | [受尺寸连带影响的特征<br>features downstream of the dimension](studio-41.md#t41-03) |
| 10　[零件尺寸与公差标注 · Dimensioning and tolerances](unit-13.md#k41-04) | [配合间隙 · Fit clearance](atlas-18.md#k41-04) | [极限组合下的间隙区间<br>clearance range at tolerance extremes](studio-41.md#t41-04) |
| 11　[机械装配与干涉检查 · Assembly and clearance checks](unit-13.md#k41-05) | [装配体 · Assembly](atlas-18.md#k41-05) | [缺少约束后的自由度<br>unconstrained degrees of freedom](studio-41.md#t41-05) |
| 12　[材料选型与成本比较 · Materials and cost trade-offs](unit-13.md#k41-06) | [材料牌号 · Material grade](atlas-18.md#k41-06) | [完整牌号和规格表出处<br>full grade and specification source](studio-41.md#t41-06) |
| 13　[3D 打印与切片预览 · 3D printing and slicing](unit-13.md#k41-07) | [支撑结构 · Support structure](atlas-18.md#k41-07) | [预览中的新增悬空范围<br>new overhang in preview](studio-41.md#t41-07) |
| 14　[机器人运动与仿真 · Robot motion and simulation](unit-13.md#k41-12) | [工作包络 · Workspace envelope](atlas-18.md#k41-12) | [模拟包络与障碍重叠位置<br>simulated envelope overlap](studio-41.md#t41-12) |
| 15　[样机测试与改版记录 · Prototyping and test logs](unit-13.md#k41-13) | [失效模式 · Failure mode](atlas-18.md#k41-13) | [故障影响的下游功能<br>downstream functions affected](studio-41.md#t41-13) |
| 16　[尺寸公差 · Tolerances](unit-20.md#k84-07) | [公差叠加 · Tolerance stack-up](atlas-26.md#kt84-02) <br>[公称尺寸 · Nominal dimension](atlas-24.md#kx41-1a) <br>[极限尺寸 · Limit dimensions](atlas-24.md#kx41-1b) <br>[测量误差 · Measurement error](atlas-06.md#ko15-11) <br>[最小间隙 · Minimum clearance](atlas-06.md#ko15-28) <br>[尺寸图 · Dimension drawing](atlas-06.md#ko15-29) | [最大最小间隙表<br>clearance limits](project-84.md#s07) |
| 17　[失效和验证 · Failure analysis](unit-20.md#k84-11) | [失效模式 · Failure mode](atlas-18.md#k41-13) <br>[失效模式与影响分析 · Failure mode and effects analysis (FMEA)](atlas-18.md#k42-09) <br>[临时遏制措施 · Interim containment](atlas-18.md#k42-10) <br>[事前失败分析 · Premortem](atlas-15.md#k23-10) | [失稳情形记录<br>failure cases](project-84.md#s11) |
| 18　[测量与样本 · Metrology](unit-20.md#k84-12) | [样本量 · Sample size](atlas-18.md#k42-06) <br>[测量重复性 · Measurement repeatability](atlas-18.md#k42-07) <br>[控制界限 · Control limits](atlas-18.md#k42-08) <br>[准确度 · Accuracy](atlas-24.md#kx42-1a) <br>[精密度 · Precision](atlas-24.md#kx42-1b) | [重复量测表<br>repeat readings](project-84.md#s12) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f22)　·　[麻省理工学院 · 家具制作作业 · MIT · Furniture Making](https://ocw.mit.edu/courses/4-296-furniture-making-spring-2005/pages/assignments/)　·　[加州大学伯克利分校 Data 8 · 配套开放教材 · UC Berkeley Data 8 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

**延伸阅读 · Companion studies**　[R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　·　[R04 即时学习 · Immediate learning](STUDIO-RESEARCH.md#r04)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-22.md#l367)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-22.md#l369)

---

<a id="l369"></a>

## 369　辅助器具共创 · Assistive design

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C1106　辅具借用与随访服务 · Assistive device lending](prompts/cases-42.md#c1106)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-42.md#c1106)

> 按[辅具借用流程]起草归还、转介与使用反馈问题。
>
> Write return, referral and follow-up questions for [loan process].

**交付 · Deliverable**　用户任务、非临床模型和反馈 · User tasks, nonclinical mock-up and feedback

19 个技能分区 · units　/　20 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f22)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备接口草图、仿真输入和失效边界，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — An interface sketch, simulated inputs and failure limits.

2. **试作 · Prototype**　把“用户任务、非临床模型和反馈”缩成能单独检查的一个样本，用“参与式原型”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (User tasks, nonclinical mock-up and feedback). Annotate the first decision involving Participatory prototype. Save the original.

3. **变式 · Stress test**　加入“单手使用时无法握稳”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Grip unstable with one hand. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　由使用者比较两种握位，避免代替判断。按同一方法完成其余部分，交付“用户任务、非临床模型和反馈”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Have intended users compare mock grips. Apply the check across the full deliverable (User tasks, nonclinical mock-up and feedback). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 参与式原型 · Participatory prototype

使用者共同改变试作方案

Users shape the trial design

![参与式原型 · Participatory prototype · 单手使用时无法握稳 · Grip unstable with one hand → 由使用者比较两种握位，避免代替判断 · Have intended users compare mock grips](figures/lab-369.png)

**初阶 · Start**

我是第一次做「辅助器具共创」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“参与式原型”（使用者共同改变试作方案），让我指出它在哪里起作用。说明离完成“用户任务、非临床模型和反馈”还差哪一步。

I am new to Assistive design. Ask who will use the result and what materials I have. Demonstrate Participatory prototype (Users shape the trial design) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — User tasks, nonclinical mock-up and feedback.

**中阶 · Compare**

为「辅助器具共创」准备两版“用户任务、非临床模型和反馈”。先列所需材料（接口草图、仿真输入和失效边界），缺项留空。A 按正常条件试作，B 只引入“单手使用时无法握稳”。对照“参与式原型”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Assistive design. Target — User tasks, nonclinical mock-up and feedback. Gather the inputs (An interface sketch, simulated inputs and failure limits) and mark gaps. Build a baseline, then vary only this condition — Grip unstable with one hand. Use Participatory prototype to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「辅助器具共创」的交付评审，审查[我的样稿与原始记录]。验收对象为“用户任务、非临床模型和反馈”。先独立判断，再处理“单手使用时无法握稳”。用“参与式原型”复核这一方案——由使用者比较两种握位，避免代替判断。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Assistive design. Deliverable — User tasks, nonclinical mock-up and feedback. Record your judgment before testing this change — Grip unstable with one hand. Evaluate the following proposal using Participatory prototype — Have intended users compare mock grips. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

单手使用时无法握稳。由使用者比较两种握位，避免代替判断。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。

Grip unstable with one hand. Have intended users compare mock grips. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour.

### 369　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[键盘操作与焦点检查 · Keyboard and focus audits](unit-17.md#k56-05) | [焦点顺序 · Focus order](atlas-20.md#k56-05) | [关闭后实际返回的焦点<br>focus destination after dismissal](studio-56.md#t56-05) |
| 02　[色觉差异与对比度检查 · Color and contrast checks](unit-17.md#k56-07) | [对比度 · Contrast ratio](atlas-20.md#k56-07) | [去色后仍可辨认的状态<br>state recognisable without colour](studio-56.md#t56-07) |
| 03　[易读版与低识字门槛表达 · Easy-read communication](unit-17.md#k56-09) | [短句改写 · Short sentence rewrite](atlas-20.md#k56-09) | [短句中必须保留的限定<br>qualification retained in the short version](studio-56.md#t56-09) |
| 04　[适老界面与大字版 · Large print and age-friendly interfaces](unit-17.md#k56-10) | [触控目标 · Touch target](atlas-20.md#k56-10) | [相邻目标的间距与误触记录<br>spacing and accidental hits](studio-56.md#t56-10) |
| 05　[无障碍活动与路线说明 · Accessible event and travel information](unit-17.md#k56-11) | [路线提示 · Route cues](atlas-20.md#k56-11) | [颜色之外的方向或地标<br>direction or landmark beyond colour](studio-56.md#t56-11) |
| 06　[工业设计与产品形态 · Industrial design and form](unit-13.md#k41-01) | [倒角 · Chamfer](atlas-18.md#k41-01) | [两视图的倒角尺寸标注<br>chamfer callouts in both views](studio-41.md#t41-01) |
| 07　[人机尺寸与握持体验 · Ergonomics and fit](unit-13.md#k41-02) | [抓握区 · Grip zone](atlas-18.md#k41-02) | [单手接触区域与盲区<br>one-handed contact and hidden areas](studio-41.md#t41-02) |
| 08　[计算机辅助设计（CAD） · CAD drafting](unit-13.md#k41-03) | [特征树 · Feature tree](atlas-18.md#k41-03) | [受尺寸连带影响的特征<br>features downstream of the dimension](studio-41.md#t41-03) |
| 09　[零件尺寸与公差标注 · Dimensioning and tolerances](unit-13.md#k41-04) | [配合间隙 · Fit clearance](atlas-18.md#k41-04) | [极限组合下的间隙区间<br>clearance range at tolerance extremes](studio-41.md#t41-04) |
| 10　[机械装配与干涉检查 · Assembly and clearance checks](unit-13.md#k41-05) | [装配体 · Assembly](atlas-18.md#k41-05) | [缺少约束后的自由度<br>unconstrained degrees of freedom](studio-41.md#t41-05) |
| 11　[材料选型与成本比较 · Materials and cost trade-offs](unit-13.md#k41-06) | [材料牌号 · Material grade](atlas-18.md#k41-06) | [完整牌号和规格表出处<br>full grade and specification source](studio-41.md#t41-06) |
| 12　[3D 打印与切片预览 · 3D printing and slicing](unit-13.md#k41-07) | [支撑结构 · Support structure](atlas-18.md#k41-07) | [预览中的新增悬空范围<br>new overhang in preview](studio-41.md#t41-07) |
| 13　[物联网设备与状态设计 · IoT device states](unit-13.md#k41-11) | [状态指示 · Status indication](atlas-18.md#k41-11) | [同图标下补充的文字状态<br>text differentiating shared icons](studio-41.md#t41-11) |
| 14　[样机测试与改版记录 · Prototyping and test logs](unit-13.md#k41-13) | [失效模式 · Failure mode](atlas-18.md#k41-13) | [故障影响的下游功能<br>downstream functions affected](studio-41.md#t41-13) |
| 15　[物料清单与版本控制 · Bills of materials and revisions](unit-13.md#k41-14) | [物料清单 · Bill of materials](atlas-18.md#k41-14) | [替代件编号和适用版本<br>substitute ID and applicable version](studio-41.md#t41-14) |
| 16　[用户旅程与服务蓝图 · Journey maps and service blueprints](unit-12.md#k37-02) | [触点清单 · Touchpoint inventory](atlas-17.md#k37-02) | [线上交接的确认信号<br>digital handover confirmation](studio-37.md#t37-02) |
| 17　[关键任务流程与线框图 · Task flows and wireframes](unit-12.md#k37-03) | [关键用户路径 · Critical user journey](atlas-17.md#k37-03) | [首次被要求登录的位置<br>first authentication prompt](studio-37.md#t37-03) |
| 18　[交互原型与微动效 · Prototypes and microinteractions](unit-12.md#k37-12) | [过渡时长 · Transition duration](atlas-17.md#k37-12) | [减动后剩余的状态反馈<br>state cue under reduced motion](studio-37.md#t37-12) |
| 19　[可用性测试与改版 · Usability studies and redesign](unit-12.md#k37-13) | [任务完成率 · Task success rate](atlas-17.md#k37-13) | [独立完成和求助完成的人数<br>assisted and independent completions](studio-37.md#t37-13) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f22)　·　[麻省理工学院 · 工程设计与快速原型作业 · MIT · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)　·　[哈佛大学数字无障碍团队 · 设计系统审查 · Harvard Digital Accessibility · Design system audit](https://accessibility.huit.harvard.edu/auditing-design-systems-accessibility)

**延伸阅读 · Companion studies**　[R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73)　·　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-22.md#l368)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-22.md#l370)

---

<a id="l370"></a>

## 370　可穿戴交互设备 · Wearable interaction

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C557　手表端独立应用 · Standalone watch app](prompts/cases-03.md#c557)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-03.md#c557)

> 把[手机任务]缩成手表一屏，限制操作次数，给误触撤销和无网状态。
>
> Adapt [phone task] to a watch screen with a tap limit, undo and offline states.

**交付 · Deliverable**　佩戴样机与舒适度、续航记录 · Wearable prototype, comfort and battery log

17 个技能分区 · units　/　21 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f22)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备接口草图、仿真输入和失效边界，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — An interface sketch, simulated inputs and failure limits.

2. **试作 · Prototype**　把“佩戴样机与舒适度、续航记录”缩成能单独检查的一个样本，用“佩戴负担”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Wearable prototype, comfort and battery log). Annotate the first decision involving Wear burden. Save the original.

3. **变式 · Stress test**　加入“静坐舒适走动滑落”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Comfortable seated but slips walking. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　分活动记录体验，静态试戴不足。按同一方法完成其余部分，交付“佩戴样机与舒适度、续航记录”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Log use by activity beyond static fitting. Apply the check across the full deliverable (Wearable prototype, comfort and battery log). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 佩戴负担 · Wear burden

长时佩戴带来的实际不便

Practical discomfort across wear time

![佩戴负担 · Wear burden · 静坐舒适走动滑落 · Comfortable seated but slips walking → 分活动记录体验，静态试戴不足 · Log use by activity beyond static fitting](figures/lab-370.png)

**初阶 · Start**

我是第一次做「可穿戴交互设备」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“佩戴负担”（长时佩戴带来的实际不便），让我指出它在哪里起作用。说明离完成“佩戴样机与舒适度、续航记录”还差哪一步。

I am new to Wearable interaction. Ask who will use the result and what materials I have. Demonstrate Wear burden (Practical discomfort across wear time) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Wearable prototype, comfort and battery log.

**中阶 · Compare**

为「可穿戴交互设备」准备两版“佩戴样机与舒适度、续航记录”。先列所需材料（接口草图、仿真输入和失效边界），缺项留空。A 按正常条件试作，B 只引入“静坐舒适走动滑落”。对照“佩戴负担”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Wearable interaction. Target — Wearable prototype, comfort and battery log. Gather the inputs (An interface sketch, simulated inputs and failure limits) and mark gaps. Build a baseline, then vary only this condition — Comfortable seated but slips walking. Use Wear burden to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「可穿戴交互设备」的交付评审，审查[我的样稿与原始记录]。验收对象为“佩戴样机与舒适度、续航记录”。先独立判断，再处理“静坐舒适走动滑落”。用“佩戴负担”复核这一方案——分活动记录体验，静态试戴不足。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Wearable interaction. Deliverable — Wearable prototype, comfort and battery log. Record your judgment before testing this change — Comfortable seated but slips walking. Evaluate the following proposal using Wear burden — Log use by activity beyond static fitting. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

静坐舒适走动滑落。分活动记录体验，静态试戴不足。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。

Comfortable seated but slips walking. Log use by activity beyond static fitting. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour.

### 370　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[工业设计与产品形态 · Industrial design and form](unit-13.md#k41-01) | [倒角 · Chamfer](atlas-18.md#k41-01) | [两视图的倒角尺寸标注<br>chamfer callouts in both views](studio-41.md#t41-01) |
| 02　[人机尺寸与握持体验 · Ergonomics and fit](unit-13.md#k41-02) | [抓握区 · Grip zone](atlas-18.md#k41-02) | [单手接触区域与盲区<br>one-handed contact and hidden areas](studio-41.md#t41-02) |
| 03　[计算机辅助设计（CAD） · CAD drafting](unit-13.md#k41-03) | [特征树 · Feature tree](atlas-18.md#k41-03) | [受尺寸连带影响的特征<br>features downstream of the dimension](studio-41.md#t41-03) |
| 04　[零件尺寸与公差标注 · Dimensioning and tolerances](unit-13.md#k41-04) | [配合间隙 · Fit clearance](atlas-18.md#k41-04) | [极限组合下的间隙区间<br>clearance range at tolerance extremes](studio-41.md#t41-04) |
| 05　[机械装配与干涉检查 · Assembly and clearance checks](unit-13.md#k41-05) | [装配体 · Assembly](atlas-18.md#k41-05) | [缺少约束后的自由度<br>unconstrained degrees of freedom](studio-41.md#t41-05) |
| 06　[材料选型与成本比较 · Materials and cost trade-offs](unit-13.md#k41-06) | [材料牌号 · Material grade](atlas-18.md#k41-06) | [完整牌号和规格表出处<br>full grade and specification source](studio-41.md#t41-06) |
| 07　[电子元件与原理图识读 · Components and schematics](unit-13.md#k41-08) | [引脚 · Pin](atlas-18.md#k41-08) | [引脚编号的观察方向<br>view orientation for pin numbering](studio-41.md#t41-08) |
| 08　[电路板布局评审 · PCB layout reviews](unit-13.md#k41-09) | [走线 · Trace](atlas-18.md#k41-09) | [交叉处的连接标记<br>connection marking at the crossing](studio-41.md#t41-09) |
| 09　[嵌入式软件与传感器 · Embedded software and sensors](unit-13.md#k41-10) | [采样率 · Sample rate](atlas-18.md#k41-10) | [相同时间内记录的样本数<br>sample counts over equal time](studio-41.md#t41-10) |
| 10　[物联网设备与状态设计 · IoT device states](unit-13.md#k41-11) | [状态指示 · Status indication](atlas-18.md#k41-11) | [同图标下补充的文字状态<br>text differentiating shared icons](studio-41.md#t41-11) |
| 11　[机器人运动与仿真 · Robot motion and simulation](unit-13.md#k41-12) | [工作包络 · Workspace envelope](atlas-18.md#k41-12) | [模拟包络与障碍重叠位置<br>simulated envelope overlap](studio-41.md#t41-12) |
| 12　[样机测试与改版记录 · Prototyping and test logs](unit-13.md#k41-13) | [失效模式 · Failure mode](atlas-18.md#k41-13) | [故障影响的下游功能<br>downstream functions affected](studio-41.md#t41-13) |
| 13　[物料清单与版本控制 · Bills of materials and revisions](unit-13.md#k41-14) | [物料清单 · Bill of materials](atlas-18.md#k41-14) | [替代件编号和适用版本<br>substitute ID and applicable version](studio-41.md#t41-14) |
| 14　[运动目标与训练日志 · Exercise goals and training logs](unit-15.md#k48-01) | [训练负荷 · Training load](atlas-18.md#k48-01) | [同时长的感受与场地记录<br>effort and terrain at equal duration](studio-48.md#t48-01) |
| 15　[瑜伽与活动度练习记录 · Yoga and mobility journals](unit-15.md#k48-06) | [活动范围 · Range of motion](atlas-19.md#k48-06) | [机位改变的可见角度差<br>apparent angle across viewpoints](studio-48.md#t48-06) |
| 16　[运动录像动作分解 · Movement review from video](unit-15.md#k48-08) | [动作相位 · Movement phase](atlas-19.md#k48-08) | [原速时码对应动作阶段<br>movement phase at original timecode](studio-48.md#t48-08) |
| 17　[电量与性能 · Battery and performance](unit-19.md#k62-17) | [时间复杂度 · Time complexity](atlas-13.md#k06-02) <br>[节流 · Throttle](atlas-21.md#kx06-3b) <br>[空间复杂度 · Space complexity](atlas-07.md#ko16-72) <br>[资源释放 · Resource cleanup](atlas-07.md#ko17-32) | [待机资源记录<br>idle resource log](project-62.md#s17) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f22)　·　[麻省理工学院 · 工程设计与快速原型作业 · MIT · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)　·　[佛罗里达大学 · 青少年运动科学课程 · University of Florida · Science of training young athletes](https://www.coursera.org/learn/youth-sports)

**延伸阅读 · Companion studies**　[R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73)　·　[R48 运动负荷记录 · Monitoring load](STUDIO-RESEARCH.md#r48)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-22.md#l369)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-22.md#l371)

---

<a id="l371"></a>

## 371　环境监测仪器与校准 · Environmental instrumentation

**交付 · Deliverable**　设备校准记录与测量不确定性说明 · Calibration record and measurement uncertainty

16 个技能分区 · units　/　17 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f22)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备接口草图、仿真输入和失效边界，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — An interface sketch, simulated inputs and failure limits.

2. **试作 · Prototype**　把“设备校准记录与测量不确定性说明”缩成能单独检查的一个样本，用“零点漂移”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Calibration record and measurement uncertainty). Annotate the first decision involving Zero drift. Save the original.

3. **变式 · Stress test**　加入“同一参照前后差两格”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Reference moves two divisions. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　记录前后校验以区分环境变化。按同一方法完成其余部分，交付“设备校准记录与测量不确定性说明”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Bracket readings with reference checks. Apply the check across the full deliverable (Calibration record and measurement uncertainty). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 零点漂移 · Zero drift

相同零输入随时间出现读数变化

Changing reading at constant zero input

![零点漂移 · Zero drift · 同一参照前后差两格 · Reference moves two divisions → 记录前后校验以区分环境变化 · Bracket readings with reference checks](figures/lab-371.png)

**初阶 · Start**

我是第一次做「环境监测仪器与校准」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“零点漂移”（相同零输入随时间出现读数变化），让我指出它在哪里起作用。说明离完成“设备校准记录与测量不确定性说明”还差哪一步。

I am new to Environmental instrumentation. Ask who will use the result and what materials I have. Demonstrate Zero drift (Changing reading at constant zero input) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Calibration record and measurement uncertainty.

**中阶 · Compare**

为「环境监测仪器与校准」准备两版“设备校准记录与测量不确定性说明”。先列所需材料（接口草图、仿真输入和失效边界），缺项留空。A 按正常条件试作，B 只引入“同一参照前后差两格”。对照“零点漂移”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Environmental instrumentation. Target — Calibration record and measurement uncertainty. Gather the inputs (An interface sketch, simulated inputs and failure limits) and mark gaps. Build a baseline, then vary only this condition — Reference moves two divisions. Use Zero drift to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「环境监测仪器与校准」的交付评审，审查[我的样稿与原始记录]。验收对象为“设备校准记录与测量不确定性说明”。先独立判断，再处理“同一参照前后差两格”。用“零点漂移”复核这一方案——记录前后校验以区分环境变化。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Environmental instrumentation. Deliverable — Calibration record and measurement uncertainty. Record your judgment before testing this change — Reference moves two divisions. Evaluate the following proposal using Zero drift — Bracket readings with reference checks. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

同一参照前后差两格。记录前后校验以区分环境变化。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。

Reference moves two divisions. Bracket readings with reference checks. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour.

### 371　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[电子元件与原理图识读 · Components and schematics](unit-13.md#k41-08) | [引脚 · Pin](atlas-18.md#k41-08) | [引脚编号的观察方向<br>view orientation for pin numbering](studio-41.md#t41-08) |
| 02　[电路板布局评审 · PCB layout reviews](unit-13.md#k41-09) | [走线 · Trace](atlas-18.md#k41-09) | [交叉处的连接标记<br>connection marking at the crossing](studio-41.md#t41-09) |
| 03　[嵌入式软件与传感器 · Embedded software and sensors](unit-13.md#k41-10) | [采样率 · Sample rate](atlas-18.md#k41-10) | [相同时间内记录的样本数<br>sample counts over equal time](studio-41.md#t41-10) |
| 04　[物联网设备与状态设计 · IoT device states](unit-13.md#k41-11) | [状态指示 · Status indication](atlas-18.md#k41-11) | [同图标下补充的文字状态<br>text differentiating shared icons](studio-41.md#t41-11) |
| 05　[机器人运动与仿真 · Robot motion and simulation](unit-13.md#k41-12) | [工作包络 · Workspace envelope](atlas-18.md#k41-12) | [模拟包络与障碍重叠位置<br>simulated envelope overlap](studio-41.md#t41-12) |
| 06　[样机测试与改版记录 · Prototyping and test logs](unit-13.md#k41-13) | [失效模式 · Failure mode](atlas-18.md#k41-13) | [故障影响的下游功能<br>downstream functions affected](studio-41.md#t41-13) |
| 07　[物料清单与版本控制 · Bills of materials and revisions](unit-13.md#k41-14) | [物料清单 · Bill of materials](atlas-18.md#k41-14) | [替代件编号和适用版本<br>substitute ID and applicable version](studio-41.md#t41-14) |
| 08　[首件确认与来料检验 · First article and incoming inspections](unit-13.md#k42-05) | [首件检验 · First article inspection](atlas-18.md#k42-05) | [首件未记录的检验项<br>missing first-article field](studio-42.md#t42-05) |
| 09　[检验计划与抽样记录 · Inspection and sampling plans](unit-13.md#k42-06) | [样本量 · Sample size](atlas-18.md#k42-06) | [样本未覆盖的时段<br>time windows outside the sample](studio-42.md#t42-06) |
| 10　[量具校验与测量一致性 · Measurement system checks](unit-13.md#k42-07) | [测量重复性 · Measurement repeatability](atlas-18.md#k42-07) | [同件重复测量的离散程度<br>spread of repeated readings](studio-42.md#t42-07) |
| 11　[过程控制图与变异分析 · Process control charts](unit-13.md#k42-08) | [控制界限 · Control limits](atlas-18.md#k42-08) | [控制限和规格限各自来源<br>sources of control and specification limits](studio-42.md#t42-08) |
| 12　[失效模式与影响分析 · Failure mode and effects analysis](unit-14.md#k42-09) | [失效模式与影响分析 · Failure mode and effects analysis (FMEA)](atlas-18.md#k42-09) | [严重度与发生频次分项<br>separate severity and frequency](studio-42.md#t42-09) |
| 13　[环境监测与趋势图表 · Environmental monitoring](unit-18.md#k59-09) | [时间序列 · Time series](atlas-20.md#k59-09) | [中断日期与趋势图断点<br>missing day and break on chart](studio-59.md#t59-09) |
| 14　[气象数据与气候图 · Weather and climate charts](unit-09.md#k28-11) | [等压线 · Isobar](atlas-16.md#k28-11) | [仍有依据的压力范围<br>remaining supported pressure range](studio-28.md#t28-11) |
| 15　[单位换算与数量级估算 · Units and orders of magnitude](unit-09.md#k28-13) | [数量级 · Order of magnitude](atlas-16.md#k28-13) | [统一前缀后的数值<br>values under a common prefix](studio-28.md#t28-13) |
| 16　[探索性数据分析 · Exploratory data analysis](unit-12.md#k38-05) | [缺失模式 · Missingness pattern](atlas-17.md#k38-05) | [分层后的缺失比例<br>missingness by stratum](studio-38.md#t38-05) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f22)　·　[麻省理工学院 · 工程设计与快速原型作业 · MIT · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)　·　[麻省理工学院 · 城市设计现场观察课 · MIT · Urban design field observation](https://ocw.mit.edu/courses/11-328j-urban-design-skills-observing-interpreting-and-representing-the-city-fall-2004/)

**延伸阅读 · Companion studies**　[R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　·　[R58 遥感与产量 · Remote observations](STUDIO-RESEARCH.md#r58)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-22.md#l370)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-22.md#l372)

---

<a id="l372"></a>

## 372　电动出行产品概念设计 · Electric mobility concepts

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C945　汽车座舱空间与人机评估 · Vehicle cabin ergonomics](prompts/cases-31.md#c945)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-31.md#c945)

> 用[座舱模型]说明视野、按键可达性与上下车空间。
>
> Describe visibility, reach and access in [cabin model].

**[C946　电动车续航与热管理仿真 · EV range modelling](prompts/cases-31.md#c946)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-31.md#c946)

> 对[模拟工况]固定路程，比较温度对能耗估算的影响。
>
> Compare temperature effects over equal [simulated trips].

**交付 · Deliverable**　乘坐模型、使用场景与续航情景 · Ergonomic mock-up, use cases and range scenarios

17 个技能分区 · units　/　18 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f22)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备接口草图、仿真输入和失效边界，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — An interface sketch, simulated inputs and failure limits.

2. **试作 · Prototype**　把“乘坐模型、使用场景与续航情景”缩成能单独检查的一个样本，用“工况循环”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Ergonomic mock-up, use cases and range scenarios). Annotate the first decision involving Duty cycle. Save the original.

3. **变式 · Stress test**　加入“平路估算用于多坡通勤”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Flat trip used for hills. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　分坡度和停走情景，避免外推单程估算。按同一方法完成其余部分，交付“乘坐模型、使用场景与续航情景”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Model slopes and stops before extrapolation. Apply the check across the full deliverable (Ergonomic mock-up, use cases and range scenarios). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 工况循环 · Duty cycle

用典型运行阶段描述使用强度

Representative sequence of operating conditions

![工况循环 · Duty cycle · 平路估算用于多坡通勤 · Flat trip used for hills → 分坡度和停走情景，避免外推单程估算 · Model slopes and stops before extrapolation](figures/lab-372.png)

**初阶 · Start**

我是第一次做「电动出行产品概念设计」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“工况循环”（用典型运行阶段描述使用强度），让我指出它在哪里起作用。说明离完成“乘坐模型、使用场景与续航情景”还差哪一步。

I am new to Electric mobility concepts. Ask who will use the result and what materials I have. Demonstrate Duty cycle (Representative sequence of operating conditions) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Ergonomic mock-up, use cases and range scenarios.

**中阶 · Compare**

为「电动出行产品概念设计」准备两版“乘坐模型、使用场景与续航情景”。先列所需材料（接口草图、仿真输入和失效边界），缺项留空。A 按正常条件试作，B 只引入“平路估算用于多坡通勤”。对照“工况循环”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Electric mobility concepts. Target — Ergonomic mock-up, use cases and range scenarios. Gather the inputs (An interface sketch, simulated inputs and failure limits) and mark gaps. Build a baseline, then vary only this condition — Flat trip used for hills. Use Duty cycle to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「电动出行产品概念设计」的交付评审，审查[我的样稿与原始记录]。验收对象为“乘坐模型、使用场景与续航情景”。先独立判断，再处理“平路估算用于多坡通勤”。用“工况循环”复核这一方案——分坡度和停走情景，避免外推单程估算。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Electric mobility concepts. Deliverable — Ergonomic mock-up, use cases and range scenarios. Record your judgment before testing this change — Flat trip used for hills. Evaluate the following proposal using Duty cycle — Model slopes and stops before extrapolation. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

平路估算用于多坡通勤。分坡度和停走情景，避免外推单程估算。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。

Flat trip used for hills. Model slopes and stops before extrapolation. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour.

### 372　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[工业设计与产品形态 · Industrial design and form](unit-13.md#k41-01) | [倒角 · Chamfer](atlas-18.md#k41-01) | [两视图的倒角尺寸标注<br>chamfer callouts in both views](studio-41.md#t41-01) |
| 02　[人机尺寸与握持体验 · Ergonomics and fit](unit-13.md#k41-02) | [抓握区 · Grip zone](atlas-18.md#k41-02) | [单手接触区域与盲区<br>one-handed contact and hidden areas](studio-41.md#t41-02) |
| 03　[计算机辅助设计（CAD） · CAD drafting](unit-13.md#k41-03) | [特征树 · Feature tree](atlas-18.md#k41-03) | [受尺寸连带影响的特征<br>features downstream of the dimension](studio-41.md#t41-03) |
| 04　[零件尺寸与公差标注 · Dimensioning and tolerances](unit-13.md#k41-04) | [配合间隙 · Fit clearance](atlas-18.md#k41-04) | [极限组合下的间隙区间<br>clearance range at tolerance extremes](studio-41.md#t41-04) |
| 05　[机械装配与干涉检查 · Assembly and clearance checks](unit-13.md#k41-05) | [装配体 · Assembly](atlas-18.md#k41-05) | [缺少约束后的自由度<br>unconstrained degrees of freedom](studio-41.md#t41-05) |
| 06　[材料选型与成本比较 · Materials and cost trade-offs](unit-13.md#k41-06) | [材料牌号 · Material grade](atlas-18.md#k41-06) | [完整牌号和规格表出处<br>full grade and specification source](studio-41.md#t41-06) |
| 07　[3D 打印与切片预览 · 3D printing and slicing](unit-13.md#k41-07) | [支撑结构 · Support structure](atlas-18.md#k41-07) | [预览中的新增悬空范围<br>new overhang in preview](studio-41.md#t41-07) |
| 08　[嵌入式软件与传感器 · Embedded software and sensors](unit-13.md#k41-10) | [采样率 · Sample rate](atlas-18.md#k41-10) | [相同时间内记录的样本数<br>sample counts over equal time](studio-41.md#t41-10) |
| 09　[物联网设备与状态设计 · IoT device states](unit-13.md#k41-11) | [状态指示 · Status indication](atlas-18.md#k41-11) | [同图标下补充的文字状态<br>text differentiating shared icons](studio-41.md#t41-11) |
| 10　[机器人运动与仿真 · Robot motion and simulation](unit-13.md#k41-12) | [工作包络 · Workspace envelope](atlas-18.md#k41-12) | [模拟包络与障碍重叠位置<br>simulated envelope overlap](studio-41.md#t41-12) |
| 11　[样机测试与改版记录 · Prototyping and test logs](unit-13.md#k41-13) | [失效模式 · Failure mode](atlas-18.md#k41-13) | [故障影响的下游功能<br>downstream functions affected](studio-41.md#t41-13) |
| 12　[物料清单与版本控制 · Bills of materials and revisions](unit-13.md#k41-14) | [物料清单 · Bill of materials](atlas-18.md#k41-14) | [替代件编号和适用版本<br>substitute ID and applicable version](studio-41.md#t41-14) |
| 13　[选车与使用成本比较 · Vehicle ownership costs](unit-16.md#k50-01) | [总持有成本 · Total cost of ownership](atlas-19.md#k50-01) | [里程相关与固定费用分项<br>distance-dependent and fixed costs](studio-50.md#t50-01) |
| 14　[保养手册与维修记录 · Service manuals and maintenance logs](unit-16.md#k50-03) | [保养周期 · Service interval](atlas-19.md#k50-03) | [时间与里程的原始记录<br>original date and mileage entries](studio-50.md#t50-03) |
| 15　[新能源车充电与行程预算 · EV charging plans](unit-16.md#k50-06) | [续航折算 · Range estimate](atlas-19.md#k50-06) | [温度、能耗与估计续航的对应关系<br>matched temperature, consumption and range estimates](studio-50.md#t50-06) |
| 16　[通勤方式与换乘比较 · Commuting options](unit-16.md#k50-08) | [换乘衔接 · Transfer connection](atlas-19.md#k50-08) | [晚点后的可用换乘分钟数<br>remaining transfer minutes](studio-50.md#t50-08) |
| 17　[电池与储能规格对照 · Storage specifications](unit-18.md#k59-04) | [往返效率 · Round-trip efficiency](atlas-20.md#k59-04) | [输入与输出的计量位置<br>input and output metering locations](studio-59.md#t59-04) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f22)　·　[麻省理工学院 · 工程设计与快速原型作业 · MIT · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)　·　[亚利桑那州立大学 · 电池与电动车 · Arizona State University · Batteries and Electric Vehicles](https://www.coursera.org/learn/batteries-and-electric-vehicles)

**延伸阅读 · Companion studies**　[R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73)　·　[R60 工单调度 · Work-order assignment](STUDIO-RESEARCH.md#r60)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-22.md#l371)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-22.md#l373)

---

<a id="l373"></a>

## 373　航天任务与卫星数据模拟 · Space mission simulation

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C901　卫星影像覆盖与观测排期 · Satellite coverage planning](prompts/cases-27.md#c901)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-27.md#c901)

> 用[公开覆盖表]标观测时间窗、重访间隔和空缺。
>
> Identify observation windows and revisit gaps in [coverage table].

**交付 · Deliverable**　观测任务书、可见窗口与模拟数据 · Mission brief, visibility windows and mock data

17 个技能分区 · units　/　18 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f22)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备接口草图、仿真输入和失效边界，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — An interface sketch, simulated inputs and failure limits.

2. **试作 · Prototype**　把“观测任务书、可见窗口与模拟数据”缩成能单独检查的一个样本，用“可见窗口”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Mission brief, visibility windows and mock data). Annotate the first decision involving Visibility window. Save the original.

3. **变式 · Stress test**　加入“观测窗口与记录不同步”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Observation time misses recording. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　统一时标再比可见区间以免误报缺测。按同一方法完成其余部分，交付“观测任务书、可见窗口与模拟数据”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Align clocks before declaring missing observations. Apply the check across the full deliverable (Mission brief, visibility windows and mock data). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 可见窗口 · Visibility window

观测对象满足指定视线条件的时段

Interval meeting line-of-sight criteria

![可见窗口 · Visibility window · 观测窗口与记录不同步 · Observation time misses recording → 统一时标再比可见区间以免误报缺测 · Align clocks before declaring missing observations](figures/lab-373.png)

**初阶 · Start**

我是第一次做「航天任务与卫星数据模拟」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“可见窗口”（观测对象满足指定视线条件的时段），让我指出它在哪里起作用。说明离完成“观测任务书、可见窗口与模拟数据”还差哪一步。

I am new to Space mission simulation. Ask who will use the result and what materials I have. Demonstrate Visibility window (Interval meeting line-of-sight criteria) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Mission brief, visibility windows and mock data.

**中阶 · Compare**

为「航天任务与卫星数据模拟」准备两版“观测任务书、可见窗口与模拟数据”。先列所需材料（接口草图、仿真输入和失效边界），缺项留空。A 按正常条件试作，B 只引入“观测窗口与记录不同步”。对照“可见窗口”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Space mission simulation. Target — Mission brief, visibility windows and mock data. Gather the inputs (An interface sketch, simulated inputs and failure limits) and mark gaps. Build a baseline, then vary only this condition — Observation time misses recording. Use Visibility window to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「航天任务与卫星数据模拟」的交付评审，审查[我的样稿与原始记录]。验收对象为“观测任务书、可见窗口与模拟数据”。先独立判断，再处理“观测窗口与记录不同步”。用“可见窗口”复核这一方案——统一时标再比可见区间以免误报缺测。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Space mission simulation. Deliverable — Mission brief, visibility windows and mock data. Record your judgment before testing this change — Observation time misses recording. Evaluate the following proposal using Visibility window — Align clocks before declaring missing observations. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

观测窗口与记录不同步。统一时标再比可见区间以免误报缺测。标出计算假设与尚未实测的条件。模型未包含的公差或环境因素会改变实体表现。

Observation time misses recording. Align clocks before declaring missing observations. Mark assumptions and untested conditions. Missing tolerances and environmental effects can change physical behaviour.

### 373　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[代数与函数图像 · Algebra and function plots](unit-09.md#k28-01) | [零点 · Zero](atlas-16.md#k28-01) | [平移后零点坐标<br>translated root coordinates](studio-28.md#t28-01) |
| 02　[微积分与线性代数直觉 · Calculus and linear algebra intuition](unit-09.md#k28-03) | [梯度 · Gradient](atlas-16.md#k28-03) | [缩放前后对应偏导数<br>partial derivative under rescaling](studio-28.md#t28-03) |
| 03　[概率与统计模拟 · Probability and statistics simulations](unit-09.md#k28-04) | [随机种子 · Random seed](atlas-16.md#k28-04) | [随机种子对应的两次结果<br>paired seeds and outcomes](studio-28.md#t28-04) |
| 04　[力学受力图与运动分析 · Force diagrams and motion](unit-09.md#k28-05) | [自由体图 · Free-body diagram](atlas-16.md#k28-05) | [新增接触对应的力箭头<br>additional contact force arrow](studio-28.md#t28-05) |
| 05　[电磁与波动概念 · Electricity and waves](unit-09.md#k28-06) | [相位差 · Phase difference](atlas-16.md#k28-06) | [同一周期的相对时差<br>relative delay within a period](studio-28.md#t28-06) |
| 06　[天文观测与星图 · Astronomy and sky maps](unit-09.md#k28-09) | [赤纬 · Declination](atlas-16.md#k28-09) | [两日期对应的星表记录<br>catalogue entries for both dates](studio-28.md#t28-09) |
| 07　[地质、地理与地形判读 · Geology and terrain](unit-09.md#k28-10) | [等高线 · Contour line](atlas-16.md#k28-10) | [图上相邻线的实际高差<br>height difference across contours](studio-28.md#t28-10) |
| 08　[科学史与发现过程 · History of science](unit-09.md#k28-12) | [可证伪性 · Falsifiability](atlas-16.md#k28-12) | [两假说给出不同预期的条件<br>condition separating predictions](studio-28.md#t28-12) |
| 09　[单位换算与数量级估算 · Units and orders of magnitude](unit-09.md#k28-13) | [数量级 · Order of magnitude](atlas-16.md#k28-13) | [统一前缀后的数值<br>values under a common prefix](studio-28.md#t28-13) |
| 10　[虚拟科学演示与读图练习 · Virtual demonstrations and diagram reading](unit-09.md#k28-14) | [参数滑块 · Parameter slider](atlas-16.md#k28-14) | [端点与邻近值的表现<br>endpoint versus neighbouring values](studio-28.md#t28-14) |
| 11　[业务指标树与统一口径 · Metric trees and definitions](unit-12.md#k38-01) | [指标口径 · Metric definition](atlas-17.md#k38-01) | [退款进入分子或分母的规则<br>refund policy for both counts](studio-38.md#t38-01) |
| 12　[探索性数据分析 · Exploratory data analysis](unit-12.md#k38-05) | [缺失模式 · Missingness pattern](atlas-17.md#k38-05) | [分层后的缺失比例<br>missingness by stratum](studio-38.md#t38-05) |
| 13　[经营看板与自动报告 · BI dashboards and reporting](unit-12.md#k38-06) | [刷新频率 · Refresh cadence](atlas-17.md#k38-06) | [最近完整数据对应时间<br>latest complete observation time](studio-38.md#t38-06) |
| 14　[路径规划与资源优化 · Routing and allocation](unit-12.md#k38-12) | [约束满足 · Constraint satisfaction](atlas-17.md#k38-12) | [不能同时满足的约束子集<br>incompatible constraint subset](studio-38.md#t38-12) |
| 15　[地理信息与空间分析 · GIS and spatial analytics](unit-12.md#k38-13) | [空间自相关 · Spatial autocorrelation](atlas-17.md#k38-13) | [跨区重复样本清单<br>observations shared across regions](studio-38.md#t38-13) |
| 16　[数据故事与可视化选择 · Data storytelling](unit-12.md#k38-14) | [图表类型匹配 · Chart-type fit](atlas-17.md#k38-14) | [十二项的排序与可读标签<br>ordered legible labels for twelve items](studio-38.md#t38-14) |
| 17　[嵌入式软件与传感器 · Embedded software and sensors](unit-13.md#k41-10) | [采样率 · Sample rate](atlas-18.md#k41-10) | [相同时间内记录的样本数<br>sample counts over equal time](studio-41.md#t41-10) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f22)　·　[麻省理工学院 · 工程设计与快速原型作业 · MIT · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)　·　[加州大学伯克利分校 Data 8 · 配套开放教材 · UC Berkeley Data 8 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

**延伸阅读 · Companion studies**　[R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　·　[R04 即时学习 · Immediate learning](STUDIO-RESEARCH.md#r04)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-22.md#l372)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-23.md#l374)

---
