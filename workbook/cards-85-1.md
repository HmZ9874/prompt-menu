# 85　智能家居系统搭建 · Smart home systems　·　1/1

[85　智能家居系统搭建 · Smart home systems](project-85.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p85)

**图解分册 · Illustrated volumes**　[85.01–85.14](cards-85-1.md)

搭一个能手动接管的虚拟阅读灯 · Simulate a reading light with manual override

原有图例保留原练习场景。先看图理解原理，再把自己的材料带入分级提示词。每张卡可独立练习。<br>
Earlier illustrations retain their own cases. Use them to read the principle, then bring your project to the prompts. Each card can be studied separately.

[85.01 使用者与触发条件 · People and triggers](#85-01) · [85.02 住宅空间与灯位 · Room and lighting](#85-02) · [85.03 传感与输出 · Sensing and output](#85-03) · [85.04 设备清单 · Device inventory](#85-04) · [85.05 场景规则 · Rules](#85-05) · [85.06 阈值与防抖 · Thresholds](#85-06) · [85.07 优先级与接管 · Overrides](#85-07) · [85.08 本地和远程 · Local and remote](#85-08) · [85.09 状态与重试 · State and retries](#85-09) · [85.10 家庭成员权限 · Household access](#85-10) · [85.11 控制面板 · Controls](#85-11) · [85.12 故障模拟 · Fault simulation](#85-12) · [85.13 轨迹与复测 · Logs and tests](#85-13) · [85.14 交接与维护 · Handover](#85-14)

<a id="85-01"></a>

## 85.01　使用者与触发条件 · People and triggers

**本节交付 · Deliverable**　住户偏好表 · household preferences

[用户故事 · User story](#05-10) · [触发条件 · Trigger condition](#03-09) · [触点清单 · Touchpoint inventory](#37-02)

<a id="05-10"></a>

### 用户故事 · User story

[85.01　使用者与触发条件 · People and triggers](project-85.md#s01)　·　`05.10`

以角色身份描述一个具体使用场景。<br>
A specific use case told from a role’s perspective.

![用户故事 · User story](figures/05-10.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“使用者与触发条件”这一步，用一个小例子说明用户故事。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show user story in a small example for people and triggers. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出住户偏好表，标出用户故事的依据。原练习是“写成作为仓库管理员我要扫码入库”。写出迁移到使用者与触发条件时必须改动的一个假设。

Use [my inputs] to produce this evidence — household preferences. Mark an example of user story. Compare with the reference exercise “Write as a warehouse manager I want to scan items in”. Which assumption changes for people and triggers?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的住户偏好表]。按“以角色身份描述一个具体使用场景”判断用户故事是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my household preferences] for user story. Apply this definition — A specific use case told from a role’s perspective. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　脱离角色的需求容易变成技术自嗨。

Role-free requirements become tech self-indulgence.

[↑ 85.01](#85-01) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="03-09"></a>

### 触发条件 · Trigger condition

[85.01　使用者与触发条件 · People and triggers](project-85.md#s01)　·　`03.09`

启动某步骤的前置判断标准。<br>
The precondition that starts a step.

![触发条件 · Trigger condition](figures/03-09.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“使用者与触发条件”这一步，用一个小例子说明触发条件。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show trigger condition in a small example for people and triggers. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出住户偏好表，标出触发条件的依据。原练习是“用现有规则说明哪种投诉应转交哪位负责人，缺少阈值就标为待定”。写出迁移到使用者与触发条件时必须改动的一个假设。

Use [my inputs] to produce this evidence — household preferences. Mark an example of trigger condition. Compare with the reference exercise “Use the supplied rules to route complaints and flag any missing threshold”. Which assumption changes for people and triggers?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的住户偏好表]。按“启动某步骤的前置判断标准”判断触发条件是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my household preferences] for trigger condition. Apply this definition — The precondition that starts a step. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有触发条件的流程靠个人判断执行。

Without triggers the process depends on personal judgment.

[↑ 85.01](#85-01) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-02"></a>

### 触点清单 · Touchpoint inventory

[85.01　使用者与触发条件 · People and triggers](project-85.md#s01)　·　`37.02`

记录用户完成目标时接触的所有环节。<br>
List every point where the user interacts while completing a goal.

![触点清单 · Touchpoint inventory](figures/37-02.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“使用者与触发条件”这一步，用一个小例子说明触点清单。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show touchpoint inventory in a small example for people and triggers. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出住户偏好表，标出触点清单的依据。原练习是“列出从搜索到售后客服的全部接触点”。写出迁移到使用者与触发条件时必须改动的一个假设。

Use [my inputs] to produce this evidence — household preferences. Mark an example of touchpoint inventory. Compare with the reference exercise “List all contact points from search through after-sale support”. Which assumption changes for people and triggers?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的住户偏好表]。按“记录用户完成目标时接触的所有环节”判断触点清单是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my household preferences] for touchpoint inventory. Apply this definition — List every point where the user interacts while completing a goal. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　漏掉线下门店会遗漏真实抱怨来源。

Missing the store visit misses real complaint sources.

[↑ 85.01](#85-01) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="85-02"></a>

## 85.02　住宅空间与灯位 · Room and lighting

**本节交付 · Deliverable**　阅读灯位置图 · light placement

[动线 · Circulation path](#43-06) · [色温 · Color temperature](#43-08) · [夜灯 · Night light](#45-13) · [功能分区 · Functional zoning](#57-03)

<a id="43-06"></a>

### 动线 · Circulation path

[85.02　住宅空间与灯位 · Room and lighting](project-85.md#s02)　·　`43.06`

人在房间内行走的主要路线。<br>
The main walking route inside a room.

![动线 · Circulation path](figures/43-06.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“住宅空间与灯位”这一步，用一个小例子说明动线。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show circulation path in a small example for room and lighting. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出阅读灯位置图，标出动线的依据。原练习是“沿日常路线走一遍确认门开关不挡通道”。写出迁移到住宅空间与灯位时必须改动的一个假设。

Use [my inputs] to produce this evidence — light placement. Mark an example of circulation path. Compare with the reference exercise “Walk the daily route and confirm doors do not block passage”. Which assumption changes for room and lighting?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的阅读灯位置图]。按“人在房间内行走的主要路线”判断动线是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my light placement] for circulation path. Apply this definition — The main walking route inside a room. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　通道被家具挡住会让日常使用变得别扭。按实测尺寸画平面图，叠加开门范围和通道，避免只靠效果图判断。

Furniture blocking the path makes daily use awkward. Use measured dimensions, door swings and circulation paths to check fit.

[↑ 85.02](#85-02) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="43-08"></a>

### 色温 · Color temperature

[85.02　住宅空间与灯位 · Room and lighting](project-85.md#s02)　·　`43.08`

光源偏暖黄或偏冷白的程度。<br>
How warm yellow or cool white a light source appears.

![色温 · Color temperature](figures/43-08.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“住宅空间与灯位”这一步，用一个小例子说明色温。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show color temperature in a small example for room and lighting. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出阅读灯位置图，标出色温的依据。原练习是“在同一面墙试3000K和4000K灯泡看效果”。写出迁移到住宅空间与灯位时必须改动的一个假设。

Use [my inputs] to produce this evidence — light placement. Mark an example of color temperature. Compare with the reference exercise “Test 3000K and 4000K bulbs on the same wall”. Which assumption changes for room and lighting?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的阅读灯位置图]。按“光源偏暖黄或偏冷白的程度”判断色温是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my light placement] for color temperature. Apply this definition — How warm yellow or cool white a light source appears. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　光源变化会改变同一块材料的显色观感。

The same surface may look different under different light sources.

[↑ 85.02](#85-02) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="45-13"></a>

### 夜灯 · Night light

[85.02　住宅空间与灯位 · Room and lighting](project-85.md#s02)　·　`45.13`

夜间走廊的低亮度照明。<br>
Low-level lighting in hallways at night.

![夜灯 · Night light](figures/45-13.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“住宅空间与灯位”这一步，用一个小例子说明夜灯。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show night light in a small example for room and lighting. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出阅读灯位置图，标出夜灯的依据。原练习是“在夜间动线图上标出使用者觉得照明不足的位置”。写出迁移到住宅空间与灯位时必须改动的一个假设。

Use [my inputs] to produce this evidence — light placement. Mark an example of night light. Compare with the reference exercise “Mark locations where the user reports insufficient lighting on a night route”. Which assumption changes for room and lighting?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的阅读灯位置图]。按“夜间走廊的低亮度照明”判断夜灯是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my light placement] for night light. Apply this definition — Low-level lighting in hallways at night. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　摸黑起身容易踩到地毯卷边。

Stumbling in dark catches carpet edges.

[↑ 85.02](#85-02) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="57-03"></a>

### 功能分区 · Functional zoning

[85.02　住宅空间与灯位 · Room and lighting](project-85.md#s02)　·　`57.03`

把互不干扰的用途划入不同区域的做法。<br>
Separating incompatible uses into distinct areas.

![功能分区 · Functional zoning](figures/57-03.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“住宅空间与灯位”这一步，用一个小例子说明功能分区。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show functional zoning in a small example for room and lighting. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出阅读灯位置图，标出功能分区的依据。原练习是“将厨房与卧室之间插入走廊作缓冲”。写出迁移到住宅空间与灯位时必须改动的一个假设。

Use [my inputs] to produce this evidence — light placement. Mark an example of functional zoning. Compare with the reference exercise “Insert a corridor buffer between kitchen and bedrooms”. Which assumption changes for room and lighting?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的阅读灯位置图]。按“把互不干扰的用途划入不同区域的做法”判断功能分区是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my light placement] for functional zoning. Apply this definition — Separating incompatible uses into distinct areas. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　湿区气味和噪声会直接侵入休息空间。

Moisture smells and noise would invade rest areas directly.

[↑ 85.02](#85-02) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="85-03"></a>

## 85.03　传感与输出 · Sensing and output

**本节交付 · Deliverable**　虚拟输入表 · mock inputs

[采样率 · Sample rate](#41-10) · [状态指示 · Status indication](#41-11) · [输入 · Input](#x41-3a) · [输出 · Output](#x41-3b) · [反馈回路 · Feedback loop](#28-08)

<a id="41-10"></a>

### 采样率 · Sample rate

[85.03　传感与输出 · Sensing and output](project-85.md#s03)　·　`41.10`

每秒读取传感器的次数。<br>
Readings taken per second.

![采样率 · Sample rate](figures/41-10.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“传感与输出”这一步，用一个小例子说明采样率。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show sample rate in a small example for sensing and output. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出虚拟输入表，标出采样率的依据。原练习是“数出一秒时间窗内的读数，比较两段记录的采样率”。写出迁移到传感与输出时必须改动的一个假设。

Use [my inputs] to produce this evidence — mock inputs. Mark an example of sample rate. Compare with the reference exercise “Count readings in one-second windows and compare sample rates”. Which assumption changes for sensing and output?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的虚拟输入表]。按“每秒读取传感器的次数”判断采样率是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my mock inputs] for sample rate. Apply this definition — Readings taken per second. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　采样太低会漏掉快速振动。

Low sampling misses rapid vibration events.

[↑ 85.03](#85-03) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="41-11"></a>

### 状态指示 · Status indication

[85.03　传感与输出 · Sensing and output](project-85.md#s03)　·　`41.11`

用灯光或声音传达设备状态。<br>
Light or sound showing device condition.

![状态指示 · Status indication](figures/41-11.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“传感与输出”这一步，用一个小例子说明状态指示。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show status indication in a small example for sensing and output. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出虚拟输入表，标出状态指示的依据。原练习是“用文字和图形区分在线、离线和未知三种状态”。写出迁移到传感与输出时必须改动的一个假设。

Use [my inputs] to produce this evidence — mock inputs. Mark an example of status indication. Compare with the reference exercise “Distinguish online, offline and unknown states with text and icons”. Which assumption changes for sensing and output?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的虚拟输入表]。按“用灯光或声音传达设备状态”判断状态指示是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my mock inputs] for status indication. Apply this definition — Light or sound showing device condition. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有反馈用户不知道设备已断开。

Without feedback users cannot tell the device is offline.

[↑ 85.03](#85-03) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="x41-3a"></a>

### 输入 · Input

[85.03　传感与输出 · Sensing and output](project-85.md#s03)　·　`x41-3a`

系统接收的信号或数据。<br>
Signal or data received by a system.

![输入 · Input](figures/x41-3a.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。以传感与输出为例，用两句话对比“输入 / 输出”。哪一处体现输入？

Simulate a reading light with manual override. Contrast “Input / Output” in sensing and output in two sentences. Point to input.

**中阶 · Intermediate**　为传感与输出做一份虚拟输入表。把[我的材料]按“输入 / 输出”分列，标出需要同时考虑两者的地方。

Produce this evidence for sensing and output — mock inputs. Sort [my material] under “Input / Output”. Flag a decision that needs both.

**高阶 · Advanced**　作为交互系统设计师复核[我的虚拟输入表]。如果把“输入 / 输出”混用，哪项判断会变？用一个边界例、一项可观察证据解释输入的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my mock inputs]. Which decision changes if “Input / Output” are confused? Give a borderline case, an observable test for input and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　输入 / 输出。说明系统边界后才知道信号从哪端进入。

Input / Output. A defined system boundary clarifies signal direction.

[↑ 85.03](#85-03) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="x41-3b"></a>

### 输出 · Output

[85.03　传感与输出 · Sensing and output](project-85.md#s03)　·　`x41-3b`

系统给出的信号或数据。<br>
Signal or data produced by a system.

![输出 · Output](figures/x41-3b.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。以传感与输出为例，用两句话对比“输出 / 输入”。哪一处体现输出？

Simulate a reading light with manual override. Contrast “Output / Input” in sensing and output in two sentences. Point to output.

**中阶 · Intermediate**　为传感与输出做一份虚拟输入表。把[我的材料]按“输出 / 输入”分列，标出需要同时考虑两者的地方。

Produce this evidence for sensing and output — mock inputs. Sort [my material] under “Output / Input”. Flag a decision that needs both.

**高阶 · Advanced**　作为交互系统设计师复核[我的虚拟输入表]。如果把“输出 / 输入”混用，哪项判断会变？用一个边界例、一项可观察证据解释输出的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my mock inputs]. Which decision changes if “Output / Input” are confused? Give a borderline case, an observable test for output and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　输出 / 输入。说明系统边界后才知道信号从哪端进入。

Output / Input. A defined system boundary clarifies signal direction.

[↑ 85.03](#85-03) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="28-08"></a>

### 反馈回路 · Feedback loop

[85.03　传感与输出 · Sensing and output](project-85.md#s03)　·　`28.08`

输出反过来影响输入的过程。<br>
Output that influences its own input.

![反馈回路 · Feedback loop](figures/28-08.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“传感与输出”这一步，用一个小例子说明反馈回路。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show feedback loop in a small example for sensing and output. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出虚拟输入表，标出反馈回路的依据。原练习是“用虚构生态图展示食物量和取食量之间的负反馈”。写出迁移到传感与输出时必须改动的一个假设。

Use [my inputs] to produce this evidence — mock inputs. Mark an example of feedback loop. Compare with the reference exercise “Sketch negative feedback between food supply and consumption”. Which assumption changes for sensing and output?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的虚拟输入表]。按“输出反过来影响输入的过程”判断反馈回路是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my mock inputs] for feedback loop. Apply this definition — Output that influences its own input. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　回路中既有促进也有抑制，必须标出方向才能判断变化会放大还是减弱。

Labeling positive and negative links shows whether a change is amplified or damped.

[↑ 85.03](#85-03) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="85-04"></a>

## 85.04　设备清单 · Device inventory

**本节交付 · Deliverable**　设备能力表 · device capabilities

[资产台账 · Asset register](#60-02) · [型号核对 · Model verification](#60-04) · [技术选型 · Technology selection](#40-01) · [连接状态 · Connection status](#40-14)

<a id="60-02"></a>

### 资产台账 · Asset register

[85.04　设备清单 · Device inventory](project-85.md#s04)　·　`60.02`

记录设备型号序列号位置与保修期的内部清单。<br>
Internal list recording equipment model, serial number, location, and warranty period.

![资产台账 · Asset register](figures/60-02.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“设备清单”这一步，用一个小例子说明资产台账。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show asset register in a small example for device inventory. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出设备能力表，标出资产台账的依据。原练习是“从脱敏台账中匹配虚构设备编号和保修到期日”。写出迁移到设备清单时必须改动的一个假设。

Use [my inputs] to produce this evidence — device capabilities. Mark an example of asset register. Compare with the reference exercise “Match a fictional device ID to the warranty date in a redacted register”. Which assumption changes for device inventory?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的设备能力表]。按“记录设备型号序列号位置与保修期的内部清单”判断资产台账是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my device capabilities] for asset register. Apply this definition — Internal list recording equipment model, serial number, location, and warranty period. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　漏查保修期可能让免费维修变成自费。

Missing the warranty date turns a free repair into a paid one.

[↑ 85.04](#85-04) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="60-04"></a>

### 型号核对 · Model verification

[85.04　设备清单 · Device inventory](project-85.md#s04)　·　`60.04`

确认现场设备铭牌与工单型号一致。<br>
Confirming the nameplate matches the ticket model.

![型号核对 · Model verification](figures/60-04.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“设备清单”这一步，用一个小例子说明型号核对。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show model verification in a small example for device inventory. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出设备能力表，标出型号核对的依据。原练习是“对照设备铭牌上的型号和工单填写的型号”。写出迁移到设备清单时必须改动的一个假设。

Use [my inputs] to produce this evidence — device capabilities. Mark an example of model verification. Compare with the reference exercise “Compare the model on the nameplate with the one on the ticket”. Which assumption changes for device inventory?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的设备能力表]。按“确认现场设备铭牌与工单型号一致”判断型号核对是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my device capabilities] for model verification. Apply this definition — Confirming the nameplate matches the ticket model. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　型号填错会导致备件不匹配或误操作。

A wrong model leads to mismatched parts or incorrect handling.

[↑ 85.04](#85-04) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-01"></a>

### 技术选型 · Technology selection

[85.04　设备清单 · Device inventory](project-85.md#s04)　·　`40.01`

为某项功能选定具体产品或服务。<br>
Choosing a concrete product or service for a function.

![技术选型 · Technology selection](figures/40-01.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“设备清单”这一步，用一个小例子说明技术选型。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show technology selection in a small example for device inventory. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出设备能力表，标出技术选型的依据。原练习是“在方案文档中写明所选服务及替代理由”。写出迁移到设备清单时必须改动的一个假设。

Use [my inputs] to produce this evidence — device capabilities. Mark an example of technology selection. Compare with the reference exercise “Record the chosen service and why alternatives were rejected”. Which assumption changes for device inventory?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的设备能力表]。按“为某项功能选定具体产品或服务”判断技术选型是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my device capabilities] for technology selection. Apply this definition — Choosing a concrete product or service for a function. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有依据的选型会在迁移时暴露隐性限制。

Unjustified choices surface hidden limits during migration.

[↑ 85.04](#85-04) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-14"></a>

### 连接状态 · Connection status

[85.04　设备清单 · Device inventory](project-85.md#s04)　·　`40.14`

设备与网络各段是否可用的记录。<br>
A record of which parts of a device’s network connection are available.

![连接状态 · Connection status](figures/40-14.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“设备清单”这一步，用一个小例子说明连接状态。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show connection status in a small example for device inventory. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出设备能力表，标出连接状态的依据。原练习是“把虚构设备的无线连接状态和联网状态分列”。写出迁移到设备清单时必须改动的一个假设。

Use [my inputs] to produce this evidence — device capabilities. Mark an example of connection status. Compare with the reference exercise “Separate Wi-Fi status from internet availability for fictional devices”. Which assumption changes for device inventory?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的设备能力表]。按“设备与网络各段是否可用的记录”判断连接状态是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my device capabilities] for connection status. Apply this definition — A record of which parts of a device’s network connection are available. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　连上路由器不代表有外网，分列可以避免把两段故障混为一谈。

Joining Wi-Fi does not imply internet access. Separate fields prevent misidentifying the failing segment.

[↑ 85.04](#85-04) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="85-05"></a>

## 85.05　场景规则 · Rules

**本节交付 · Deliverable**　触发真值表 · truth table

[场景联动 · Automation scene](#t85-01) · [定时触发 · Scheduled trigger](#x11-2a) · [事件触发 · Event trigger](#x11-2b) · [状态机 · State machine](#o16-64)

<a id="t85-01"></a>

### 场景联动 · Automation scene

[85.05　场景规则 · Rules](project-85.md#s05)　·　`T85.01`

让一组设备按条件共同改变状态。<br>
Coordinate device states under a rule.

![场景联动 · Automation scene](figures/px-85-01.png)

有人 → 偏暗 → 模拟亮灯 · Present → Dim → On

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。用“有人 → 偏暗 → 模拟亮灯”演示场景联动，让我指出在哪一步可以看出效果。

Simulate a reading light with manual override. Show automation scene with “Present → Dim → On”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对场景规则，把“有人 → 偏暗 → 模拟亮灯”换成[我的材料]里的例子。保留场景联动的关键关系，做出触发真值表并标一处可能失败的地方。

For rules, adapt “Present → Dim → On” to [my material]. Show how automation scene works in the new case. Produce this evidence — truth table. Mark one possible failure.

**高阶 · Advanced**　作为交互系统设计师，审查[我的触发真值表]中的场景联动。已知“分开触发事件和允许条件”。分别输入无人、有人但明亮和有人且暗。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an interaction designer, review automation scene in [my truth table]. Use this criterion — Separate trigger from enabling conditions. Test vacancy, occupied and bright, and occupied and dark. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　分开触发事件和允许条件。

Separate trigger from enabling conditions.

[↑ 85.05](#85-05) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-2a"></a>

### 定时触发 · Scheduled trigger

[85.05　场景规则 · Rules](project-85.md#s05)　·　`x11-2a`

到点自动启动流程。<br>
Starts the process at a set time.

![定时触发 · Scheduled trigger](figures/x11-2a.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。以场景规则为例，用两句话对比“定时触发 / 事件触发”。哪一处体现定时触发？

Simulate a reading light with manual override. Contrast “Scheduled trigger / Event trigger” in rules in two sentences. Point to scheduled trigger.

**中阶 · Intermediate**　为场景规则做一份触发真值表。把[我的材料]按“定时触发 / 事件触发”分列，标出需要同时考虑两者的地方。

Produce this evidence for rules — truth table. Sort [my material] under “Scheduled trigger / Event trigger”. Flag a decision that needs both.

**高阶 · Advanced**　作为交互系统设计师复核[我的触发真值表]。如果把“定时触发 / 事件触发”混用，哪项判断会变？用一个边界例、一项可观察证据解释定时触发的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my truth table]. Which decision changes if “Scheduled trigger / Event trigger” are confused? Give a borderline case, an observable test for scheduled trigger and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　定时触发 / 事件触发。触发条件决定空跑、积压和重复执行的可能性。

Scheduled trigger / Event trigger. The trigger affects idle runs, backlogs and duplicate work.

[↑ 85.05](#85-05) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-2b"></a>

### 事件触发 · Event trigger

[85.05　场景规则 · Rules](project-85.md#s05)　·　`x11-2b`

外部事件发生时才启动。<br>
Starts only when an external event occurs.

![事件触发 · Event trigger](figures/x11-2b.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。以场景规则为例，用两句话对比“事件触发 / 定时触发”。哪一处体现事件触发？

Simulate a reading light with manual override. Contrast “Event trigger / Scheduled trigger” in rules in two sentences. Point to event trigger.

**中阶 · Intermediate**　为场景规则做一份触发真值表。把[我的材料]按“事件触发 / 定时触发”分列，标出需要同时考虑两者的地方。

Produce this evidence for rules — truth table. Sort [my material] under “Event trigger / Scheduled trigger”. Flag a decision that needs both.

**高阶 · Advanced**　作为交互系统设计师复核[我的触发真值表]。如果把“事件触发 / 定时触发”混用，哪项判断会变？用一个边界例、一项可观察证据解释事件触发的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my truth table]. Which decision changes if “Event trigger / Scheduled trigger” are confused? Give a borderline case, an observable test for event trigger and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　事件触发 / 定时触发。触发条件决定空跑、积压和重复执行的可能性。

Event trigger / Scheduled trigger. The trigger affects idle runs, backlogs and duplicate work.

[↑ 85.05](#85-05) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-64"></a>

### 状态机 · State machine

[85.05　场景规则 · Rules](project-85.md#s05)　·　`o16.64`

允许的状态及转换。<br>
Allowed states and transitions.

![状态机 · State machine](../06-编程与数据/16-小工具开发/figures/16-64.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「状态机」，列空闲读取成功失败。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “State machine”. List idle loading success failure. Show the key step and its result.

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“场景规则”这一步，用一个小例子说明状态机。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show state machine in a small example for rules. Name a clue I can find in the result.

**中阶 · Intermediate**　把“允许的状态及转换”用在[我的触发真值表]里。给出运用状态机之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my truth table] — Allowed states and transitions. Show before and after versions for state machine. Mark one change and explain how to check it.

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的触发真值表]。按“允许的状态及转换”判断状态机是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my truth table] for state machine. Apply this definition — Allowed states and transitions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 防止状态冲突。

In the illustrated case — Prevents contradictions.

[↑ 85.05](#85-05) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="85-06"></a>

## 85.06　阈值与防抖 · Thresholds

**本节交付 · Deliverable**　临界亮度变化曲线 · threshold trace

[迟滞 · Hysteresis](#t85-03) · [防抖 · Debounce](#o16-43) · [节流 · Throttle](#o16-44) · [边界条件 · Edge case](#06-12)

<a id="t85-03"></a>

### 迟滞 · Hysteresis

[85.06　阈值与防抖 · Thresholds](project-85.md#s06)　·　`T85.03`

让开和关使用不同阈值。<br>
Use separate switch-on and switch-off thresholds.

![迟滞 · Hysteresis](figures/px-85-03.png)

低于 → 保持 → 高于 · 20 → 20–30 → 30

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。用“低于 → 保持 → 高于”演示迟滞，让我指出在哪一步可以看出效果。

Simulate a reading light with manual override. Show hysteresis with “20 → 20–30 → 30”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对阈值与防抖，把“低于 → 保持 → 高于”换成[我的材料]里的例子。保留迟滞的关键关系，做出临界亮度变化曲线并标一处可能失败的地方。

For thresholds, adapt “20 → 20–30 → 30” to [my material]. Show how hysteresis works in the new case. Produce this evidence — threshold trace. Mark one possible failure.

**高阶 · Advanced**　作为交互系统设计师，审查[我的临界亮度变化曲线]中的迟滞。已知“阈值附近的小波动不应反复触发”。让读数在两个阈值之间往返，列出灯的状态。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an interaction designer, review hysteresis in [my threshold trace]. Use this criterion — Small fluctuations need not cause repeated switching. Sweep between thresholds and log each lamp state. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　阈值附近的小波动不应反复触发。

Small fluctuations need not cause repeated switching.

[↑ 85.06](#85-06) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-43"></a>

### 防抖 · Debounce

[85.06　阈值与防抖 · Thresholds](project-85.md#s06)　·　`o16.43`

等输入暂停再执行。<br>
Run after activity pauses.

![防抖 · Debounce](../06-编程与数据/16-小工具开发/figures/16-43.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「防抖」， 停止输入后再筛选。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Debounce”. Filter after typing pauses. Show the key step and its result.

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“阈值与防抖”这一步，用一个小例子说明防抖。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show debounce in a small example for thresholds. Name a clue I can find in the result.

**中阶 · Intermediate**　把“等输入暂停再执行”用在[我的临界亮度变化曲线]里。给出运用防抖之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my threshold trace] — Run after activity pauses. Show before and after versions for debounce. Mark one change and explain how to check it.

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的临界亮度变化曲线]。按“等输入暂停再执行”判断防抖是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my threshold trace] for debounce. Apply this definition — Run after activity pauses. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 合并连续触发。

In the illustrated case — Coalesces bursts.

[↑ 85.06](#85-06) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-44"></a>

### 节流 · Throttle

[85.06　阈值与防抖 · Thresholds](project-85.md#s06)　·　`o16.44`

限制单位时间调用频率。<br>
Limit invocation rate.

![节流 · Throttle](../06-编程与数据/16-小工具开发/figures/16-44.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「节流」， 限制滚动统计刷新。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Throttle”. Limit scroll updates. Show the key step and its result.

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“阈值与防抖”这一步，用一个小例子说明节流。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show throttle in a small example for thresholds. Name a clue I can find in the result.

**中阶 · Intermediate**　把“限制单位时间调用频率”用在[我的临界亮度变化曲线]里。给出运用节流之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my threshold trace] — Limit invocation rate. Show before and after versions for throttle. Mark one change and explain how to check it.

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的临界亮度变化曲线]。按“限制单位时间调用频率”判断节流是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my threshold trace] for throttle. Apply this definition — Limit invocation rate. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 连续滚动仍有反馈。

In the illustrated case — Maintains periodic feedback.

[↑ 85.06](#85-06) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-12"></a>

### 边界条件 · Edge case

[85.06　阈值与防抖 · Thresholds](project-85.md#s06)　·　`06.12`

输入处于极值或空集时的行为。<br>
Behavior when inputs hit extremes or empty sets.

![边界条件 · Edge case](figures/06-12.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“阈值与防抖”这一步，用一个小例子说明边界条件。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show edge case in a small example for thresholds. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出临界亮度变化曲线，标出边界条件的依据。原练习是“为空列表和单元素各写一条断言”。写出迁移到阈值与防抖时必须改动的一个假设。

Use [my inputs] to produce this evidence — threshold trace. Mark an example of edge case. Compare with the reference exercise “Write assertions for empty list and single element”. Which assumption changes for thresholds?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的临界亮度变化曲线]。按“输入处于极值或空集时的行为”判断边界条件是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my threshold trace] for edge case. Apply this definition — Behavior when inputs hit extremes or empty sets. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只测正常路径上线后空数据直接报错。

Testing only normal paths breaks on empty production data.

[↑ 85.06](#85-06) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="85-07"></a>

## 85.07　优先级与接管 · Overrides

**本节交付 · Deliverable**　手动优先表 · priority table

[手动覆盖 · Manual override](#t85-02) · [操作优先级 · Action priority](#37-07) · [优先级排序 · Prioritization](#21-08)

<a id="t85-02"></a>

### 手动覆盖 · Manual override

[85.07　优先级与接管 · Overrides](project-85.md#s07)　·　`T85.02`

允许住户暂时接管自动规则。<br>
Let residents supersede automation temporarily.

![手动覆盖 · Manual override](figures/px-85-02.png)

自动 → 手动关 → 保持 · Auto → Off → Hold

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。用“自动 → 手动关 → 保持”演示手动覆盖，让我指出在哪一步可以看出效果。

Simulate a reading light with manual override. Show manual override with “Auto → Off → Hold”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对优先级与接管，把“自动 → 手动关 → 保持”换成[我的材料]里的例子。保留手动覆盖的关键关系，做出手动优先表并标一处可能失败的地方。

For overrides, adapt “Auto → Off → Hold” to [my material]. Show how manual override works in the new case. Produce this evidence — priority table. Mark one possible failure.

**高阶 · Advanced**　作为交互系统设计师，审查[我的手动优先表]中的手动覆盖。已知“防止下一信号立即撤销人的选择”。手动关闭后连续收到两次感应事件。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an interaction designer, review manual override in [my priority table]. Use this criterion — Prevent immediate reversal of user intent. Replay two sensor events following manual off. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　防止下一信号立即撤销人的选择。

Prevent immediate reversal of user intent.

[↑ 85.07](#85-07) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-07"></a>

### 操作优先级 · Action priority

[85.07　优先级与接管 · Overrides](project-85.md#s07)　·　`37.07`

把高频高影响按钮放在最显眼位置。<br>
Place high-frequency high-impact buttons in the most visible spot.

![操作优先级 · Action priority](figures/37-07.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“优先级与接管”这一步，用一个小例子说明操作优先级。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show action priority in a small example for overrides. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出手动优先表，标出操作优先级的依据。原练习是“把批量导出放在表格工具栏左侧”。写出迁移到优先级与接管时必须改动的一个假设。

Use [my inputs] to produce this evidence — priority table. Mark an example of action priority. Compare with the reference exercise “Put bulk export on the left side of the table toolbar”. Which assumption changes for overrides?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的手动优先表]。按“把高频高影响按钮放在最显眼位置”判断操作优先级是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my priority table] for action priority. Apply this definition — Place high-frequency high-impact buttons in the most visible spot. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　把删除放最前容易误触清空数据。

Leading with delete invites accidental mass removal.

[↑ 85.07](#85-07) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="21-08"></a>

### 优先级排序 · Prioritization

[85.07　优先级与接管 · Overrides](project-85.md#s07)　·　`21.08`

按价值和紧急度决定先做哪个项目。<br>
Deciding which project comes first by value and urgency.

![优先级排序 · Prioritization](figures/21-08.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“优先级与接管”这一步，用一个小例子说明优先级排序。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show prioritization in a small example for overrides. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出手动优先表，标出优先级排序的依据。原练习是“用收益成本比给候选项目打分排序”。写出迁移到优先级与接管时必须改动的一个假设。

Use [my inputs] to produce this evidence — priority table. Mark an example of prioritization. Compare with the reference exercise “Score candidate projects by benefit-to-cost ratio”. Which assumption changes for overrides?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的手动优先表]。按“按价值和紧急度决定先做哪个项目”判断优先级排序是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my priority table] for prioritization. Apply this definition — Deciding which project comes first by value and urgency. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　凭直觉选项目会把资源耗在低价值工作上。

Gut-driven selection wastes budget on low-value work.

[↑ 85.07](#85-07) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="85-08"></a>

## 85.08　本地和远程 · Local and remote

**本节交付 · Deliverable**　断网可用功能 · offline functions

[本地控制 · Local control](#t85-04) · [接口端点 · API endpoint](#t61-23)

<a id="t85-04"></a>

### 本地控制 · Local control

[85.08　本地和远程 · Local and remote](project-85.md#s08)　·　`T85.04`

在家庭网络内完成操作。<br>
Handle a command within the home network.

![本地控制 · Local control](figures/px-85-04.png)

开关 → 本地中枢 → 虚拟灯 · Switch → Hub → Lamp

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。用“开关 → 本地中枢 → 虚拟灯”演示本地控制，让我指出在哪一步可以看出效果。

Simulate a reading light with manual override. Show local control with “Switch → Hub → Lamp”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对本地和远程，把“开关 → 本地中枢 → 虚拟灯”换成[我的材料]里的例子。保留本地控制的关键关系，做出断网可用功能并标一处可能失败的地方。

For local and remote, adapt “Switch → Hub → Lamp” to [my material]. Show how local control works in the new case. Produce this evidence — offline functions. Mark one possible failure.

**高阶 · Advanced**　作为交互系统设计师，审查[我的断网可用功能]中的本地控制。已知“外部连接中断时要核实剩余功能”。无外网时仅用本地开关完成一次控制循环。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an interaction designer, review local control in [my offline functions]. Use this criterion — Check what survives loss of connectivity. Run a control cycle locally without internet access. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　外部连接中断时要核实剩余功能。

Check what survives loss of connectivity.

[↑ 85.08](#85-08) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-23"></a>

### 接口端点 · API endpoint

[85.08　本地和远程 · Local and remote](project-85.md#s08)　·　`T61.23`

服务为某种操作提供的具体地址。<br>
An address for a service operation.

![接口端点 · API endpoint](figures/px-61-23.png)

读取 → 书目 → 列表 · GET → Books → List

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。用“读取 → 书目 → 列表”演示接口端点，让我指出在哪一步可以看出效果。

Simulate a reading light with manual override. Show API endpoint with “GET → Books → List”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对本地和远程，把“读取 → 书目 → 列表”换成[我的材料]里的例子。保留接口端点的关键关系，做出断网可用功能并标一处可能失败的地方。

For local and remote, adapt “GET → Books → List” to [my material]. Show how API endpoint works in the new case. Produce this evidence — offline functions. Mark one possible failure.

**高阶 · Advanced**　作为交互系统设计师，审查[我的断网可用功能]中的接口端点。已知“同一路径的不同动作需要区分”。为无记录、请求失败和合法空列表分别写响应与前端文案。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an interaction designer, review API endpoint in [my offline functions]. Use this criterion — Separate actions sharing one path. Specify missing records, failed requests and valid empty lists with corresponding UI copy. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　同一路径的不同动作需要区分。

Separate actions sharing one path.

[↑ 85.08](#85-08) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="85-09"></a>

## 85.09　状态与重试 · State and retries

**本节交付 · Deliverable**　重复事件结果 · event replay

[设备可用性 · Device availability](#t85-05) · [幂等性 · Idempotency](#06-04) · [过期状态 · Stale state](#o16-6) · [状态一致性 · State consistency](#o16-17) · [竞态条件 · Race condition](#o16-62) · [超时 · Timeout](#o17-74)

<a id="t85-05"></a>

### 设备可用性 · Device availability

[85.09　状态与重试 · State and retries](project-85.md#s09)　·　`T85.05`

区分在线、离线与未知状态。<br>
Distinguish online, offline and unknown.

![设备可用性 · Device availability](figures/px-85-05.png)

上次有值 → 超时 → 未知 · Last seen → Timeout → Unknown

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。用“上次有值 → 超时 → 未知”演示设备可用性，让我指出在哪一步可以看出效果。

Simulate a reading light with manual override. Show device availability with “Last seen → Timeout → Unknown”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对状态与重试，把“上次有值 → 超时 → 未知”换成[我的材料]里的例子。保留设备可用性的关键关系，做出重复事件结果并标一处可能失败的地方。

For state and retries, adapt “Last seen → Timeout → Unknown” to [my material]. Show how device availability works in the new case. Produce this evidence — event replay. Mark one possible failure.

**高阶 · Advanced**　作为交互系统设计师，审查[我的重复事件结果]中的设备可用性。已知“失去连接不能当作设备已关闭”。区分未检测到人和传感器超时。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an interaction designer, review device availability in [my event replay]. Use this criterion — Loss of contact does not establish an off state. Separate no occupancy from a sensor timeout. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　失去连接不能当作设备已关闭。

Loss of contact does not establish an off state.

[↑ 85.09](#85-09) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-04"></a>

### 幂等性 · Idempotency

[85.09　状态与重试 · State and retries](project-85.md#s09)　·　`06.04`

同一请求重复发送产生相同结果。<br>
Repeating a request yields the same result.

![幂等性 · Idempotency](figures/06-04.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“状态与重试”这一步，用一个小例子说明幂等性。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show idempotency in a small example for state and retries. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出重复事件结果，标出幂等性的依据。原练习是“给写操作加唯一键防止重复提交”。写出迁移到状态与重试时必须改动的一个假设。

Use [my inputs] to produce this evidence — event replay. Mark an example of idempotency. Compare with the reference exercise “Add unique keys to writes to prevent duplicate submissions”. Which assumption changes for state and retries?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的重复事件结果]。按“同一请求重复发送产生相同结果”判断幂等性是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my event replay] for idempotency. Apply this definition — Repeating a request yields the same result. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　网络重试造成重复扣款或重复记录。

Network retries cause duplicate charges or records.

[↑ 85.09](#85-09) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-6"></a>

### 过期状态 · Stale state

[85.09　状态与重试 · State and retries](project-85.md#s09)　·　`o16.6`

显示的结果仍对应上一次输入。<br>
Displayed output still corresponds to earlier input.

![过期状态 · Stale state](../06-编程与数据/16-小工具开发/figures/16-06.png)

图例练习 · Illustration exercise<br>
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。 避免名单改了仍见旧组。画输入变化到重算之间的状态和按钮条件。<br>
Offline group maker. Names by line, alternating into two groups. Allow duplicates. Offline, no persistence. Prevent stale groups after edits. Map edit to recompute states and button rules.

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“状态与重试”这一步，用一个小例子说明过期状态。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show stale state in a small example for state and retries. Name a clue I can find in the result.

**中阶 · Intermediate**　把“显示的结果仍对应上一次输入”用在[我的重复事件结果]里。给出运用过期状态之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my event replay] — Displayed output still corresponds to earlier input. Show before and after versions for stale state. Mark one change and explain how to check it.

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的重复事件结果]。按“显示的结果仍对应上一次输入”判断过期状态是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my event replay] for stale state. Apply this definition — Displayed output still corresponds to earlier input. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 旧结果看似有效时易被复制。可重复的输入让回归检查有基准。

In the illustrated case — Stale results look usable. Repeatable inputs provide a regression baseline.

[↑ 85.09](#85-09) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-17"></a>

### 状态一致性 · State consistency

[85.09　状态与重试 · State and retries](project-85.md#s09)　·　`o16.17`

输入、显示结果和复制内容对应同一版本。<br>
Input, display and copied output match one version.

![状态一致性 · State consistency](../06-编程与数据/16-小工具开发/figures/16-17.png)

图例练习 · Illustration exercise<br>
原任务 做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号， 同名者都保留，显示总人数。不要联网。 参考片段 依次输入“小安”“A&B”“小安”，核对人数 3、顺序不变、符号原样显示。 按以下新条件处理 撤销后再粘贴新名单，旧的结果还能被复制吗？ 写按键序列、当前有效内容与复制结果三列验收表。<br>
Original task — Build an offline single-file web page. Paste one name per line. Trim outer whitespace, ignore blank lines, number in order, retain identical names and show a total. No network calls. Reference — Enter “Ana”, “A&B”, “Ana” on separate lines. Expect three rows in order and literal symbols. Apply this change — After undo and a new paste, can you copy the old result? Tabulate actions, active text and expected clipboard content.

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“状态与重试”这一步，用一个小例子说明状态一致性。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show state consistency in a small example for state and retries. Name a clue I can find in the result.

**中阶 · Intermediate**　把“输入、显示结果和复制内容对应同一版本”用在[我的重复事件结果]里。给出运用状态一致性之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my event replay] — Input, display and copied output match one version. Show before and after versions for state consistency. Mark one change and explain how to check it.

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的重复事件结果]。按“输入、显示结果和复制内容对应同一版本”判断状态一致性是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my event replay] for state consistency. Apply this definition — Input, display and copied output match one version. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 撤销和粘贴都会改变当前输入。每次变化后都核对可复制内容，才能发现屏幕和剪贴板的版本差。

In the illustrated case — Undo and paste both change input. Check the copy result after each transition to detect stale clipboard output.

[↑ 85.09](#85-09) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-62"></a>

### 竞态条件 · Race condition

[85.09　状态与重试 · State and retries](project-85.md#s09)　·　`o16.62`

结果依赖非确定顺序。<br>
Outcome depends on timing.

![竞态条件 · Race condition](../06-编程与数据/16-小工具开发/figures/16-62.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「竞态条件」，强制首个读取较慢。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Race condition”. Delay the first read. Show the key step and its result.

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“状态与重试”这一步，用一个小例子说明竞态条件。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show race condition in a small example for state and retries. Name a clue I can find in the result.

**中阶 · Intermediate**　把“结果依赖非确定顺序”用在[我的重复事件结果]里。给出运用竞态条件之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my event replay] — Outcome depends on timing. Show before and after versions for race condition. Mark one change and explain how to check it.

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的重复事件结果]。按“结果依赖非确定顺序”判断竞态条件是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my event replay] for race condition. Apply this definition — Outcome depends on timing. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 暴露过期覆盖。

In the illustrated case — Reveals stale overwrite.

[↑ 85.09](#85-09) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-74"></a>

### 超时 · Timeout

[85.09　状态与重试 · State and retries](project-85.md#s09)　·　`o17.74`

等待超过设定期限。<br>
Wait exceeded a limit.

![超时 · Timeout](../06-编程与数据/17-报错排查/figures/17-74.png)

图例练习 · Illustration exercise<br>
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「超时」， 记录超时前最后步骤。展示关键一步和预期结果。<br>
A local export test passes alone but sometimes fails in the suite using a shared temp name. Focus on “Timeout”. Log last completed step. Show the key step and its result.

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“状态与重试”这一步，用一个小例子说明超时。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show timeout in a small example for state and retries. Name a clue I can find in the result.

**中阶 · Intermediate**　把“等待超过设定期限”用在[我的重复事件结果]里。给出运用超时之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my event replay] — Wait exceeded a limit. Show before and after versions for timeout. Mark one change and explain how to check it.

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的重复事件结果]。按“等待超过设定期限”判断超时是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my event replay] for timeout. Apply this definition — Wait exceeded a limit. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 延长等待可能遮住问题。

In the illustrated case — Longer waits can hide faults.

[↑ 85.09](#85-09) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="85-10"></a>

## 85.10　家庭成员权限 · Household access

**本节交付 · Deliverable**　角色可控范围 · role access

[角色访问控制 · RBAC](#t61-26) · [多因素认证 · MFA](#40-09) · [最小权限 · Least privilege](#40-10) · [数据最小化 · Data minimization](#40-12)

<a id="t61-26"></a>

### 角色访问控制 · RBAC

[85.10　家庭成员权限 · Household access](project-85.md#s10)　·　`T61.26`

按职责集中分配操作权限。<br>
Group permissions by role.

![角色访问控制 · RBAC](figures/px-61-26.png)

校对员 → 可评论 → 发布受限 · Reviewer → Comment → No publish

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。用“校对员 → 可评论 → 发布受限”演示角色访问控制，让我指出在哪一步可以看出效果。

Simulate a reading light with manual override. Show RBAC with “Reviewer → Comment → No publish”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对家庭成员权限，把“校对员 → 可评论 → 发布受限”换成[我的材料]里的例子。保留角色访问控制的关键关系，做出角色可控范围并标一处可能失败的地方。

For household access, adapt “Reviewer → Comment → No publish” to [my material]. Show how RBAC works in the new case. Produce this evidence — role access. Mark one possible failure.

**高阶 · Advanced**　作为交互系统设计师，审查[我的角色可控范围]中的角色访问控制。已知“编辑界面隐藏按钮仍要有服务端校验”。让校对员分别试评论与发布，对照界面提示和实际保存状态。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an interaction designer, review RBAC in [my role access]. Use this criterion — Hidden controls still require server checks. Compare reviewer comments and publishing against actual stored state. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　编辑界面隐藏按钮仍要有服务端校验。

Hidden controls still require server checks.

[↑ 85.10](#85-10) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-09"></a>

### 多因素认证 · MFA

[85.10　家庭成员权限 · Household access](project-85.md#s10)　·　`40.09`

登录时组合两类或更多不同的验证因素。<br>
Combining two or more distinct factor types at sign-in.

![多因素认证 · MFA](figures/40-09.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“家庭成员权限”这一步，用一个小例子说明多因素认证。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show MFA in a small example for household access. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出角色可控范围，标出多因素认证的依据。原练习是“用示意图说明密码与实体安全密钥如何代表两类因素”。写出迁移到家庭成员权限时必须改动的一个假设。

Use [my inputs] to produce this evidence — role access. Mark an example of MFA. Compare with the reference exercise “Show how a password and physical security key represent two different factors”. Which assumption changes for household access?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的角色可控范围]。按“登录时组合两类或更多不同的验证因素”判断多因素认证是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my role access] for MFA. Apply this definition — Combining two or more distinct factor types at sign-in. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　当一个因素泄露时，第二种独立的因素仍能提供保护。

An independent second factor can offer protection if the first is exposed.

[↑ 85.10](#85-10) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-10"></a>

### 最小权限 · Least privilege

[85.10　家庭成员权限 · Household access](project-85.md#s10)　·　`40.10`

只授予完成工作所需的最小访问权。<br>
Granting only the access needed to complete the work.

![最小权限 · Least privilege](figures/40-10.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“家庭成员权限”这一步，用一个小例子说明最小权限。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show least privilege in a small example for household access. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出角色可控范围，标出最小权限的依据。原练习是“每季度审查一次各角色实际使用的权限”。写出迁移到家庭成员权限时必须改动的一个假设。

Use [my inputs] to produce this evidence — role access. Mark an example of least privilege. Compare with the reference exercise “Review each role’s actually used permissions quarterly”. Which assumption changes for household access?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的角色可控范围]。按“只授予完成工作所需的最小访问权”判断最小权限是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my role access] for least privilege. Apply this definition — Granting only the access needed to complete the work. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　长期积累的多余权限会成为横向移动通道。

Accumulated excess permissions become lateral-movement paths.

[↑ 85.10](#85-10) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-12"></a>

### 数据最小化 · Data minimization

[85.10　家庭成员权限 · Household access](project-85.md#s10)　·　`40.12`

只收集实现目的所必需的数据。<br>
Collecting only data necessary for the stated purpose.

![数据最小化 · Data minimization](figures/40-12.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“家庭成员权限”这一步，用一个小例子说明数据最小化。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show data minimization in a small example for household access. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出角色可控范围，标出数据最小化的依据。原练习是“找出注册表单中没有明确用途的字段，说明理由”。写出迁移到家庭成员权限时必须改动的一个假设。

Use [my inputs] to produce this evidence — role access. Mark an example of data minimization. Compare with the reference exercise “Identify sign-up fields lacking a clear purpose and explain why”. Which assumption changes for household access?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的角色可控范围]。按“只收集实现目的所必需的数据”判断数据最小化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my role access] for data minimization. Apply this definition — Collecting only data necessary for the stated purpose. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　保留无关字段会增加泄露时的影响面。

Keeping irrelevant fields widens the exposure if leaked.

[↑ 85.10](#85-10) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="85-11"></a>

## 85.11　控制面板 · Controls

**本节交付 · Deliverable**　状态界面样稿 · panel mock

[用户仪表盘 · User dashboard](#x37-7b) · [空状态 · Empty state](#37-08) · [组件变体 · Component variant](#37-10) · [对比度 · Contrast ratio](#56-07) · [触控目标 · Touch target](#56-10)

<a id="x37-7b"></a>

### 用户仪表盘 · User dashboard

[85.11　控制面板 · Controls](project-85.md#s11)　·　`x37-7b`

面向终端用户的个人数据视图。<br>
Personal data view for end users.

![用户仪表盘 · User dashboard](figures/x37-7b.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。以控制面板为例，用两句话对比“用户仪表盘 / 管理后台”。哪一处体现用户仪表盘？

Simulate a reading light with manual override. Contrast “User dashboard / Admin dashboard” in controls in two sentences. Point to user dashboard.

**中阶 · Intermediate**　为控制面板做一份状态界面样稿。把[我的材料]按“用户仪表盘 / 管理后台”分列，标出需要同时考虑两者的地方。

Produce this evidence for controls — panel mock. Sort [my material] under “User dashboard / Admin dashboard”. Flag a decision that needs both.

**高阶 · Advanced**　作为交互系统设计师复核[我的状态界面样稿]。如果把“用户仪表盘 / 管理后台”混用，哪项判断会变？用一个边界例、一项可观察证据解释用户仪表盘的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my panel mock]. Which decision changes if “User dashboard / Admin dashboard” are confused? Give a borderline case, an observable test for user dashboard and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　用户仪表盘 / 管理后台。不同角色的可见范围和允许操作需要分开验证。

User dashboard / Admin dashboard. Role visibility and allowed actions require separate checks.

[↑ 85.11](#85-11) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-08"></a>

### 空状态 · Empty state

[85.11　控制面板 · Controls](project-85.md#s11)　·　`37.08`

列表没有数据时告诉用户下一步做什么。<br>
Tell users what to do next when a list has no data.

![空状态 · Empty state](figures/37-08.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“控制面板”这一步，用一个小例子说明空状态。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show empty state in a small example for controls. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出状态界面样稿，标出空状态的依据。原练习是“在新建项目页给出创建按钮和示例”。写出迁移到控制面板时必须改动的一个假设。

Use [my inputs] to produce this evidence — panel mock. Mark an example of empty state. Compare with the reference exercise “Offer a create button and sample on the new project page”. Which assumption changes for controls?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的状态界面样稿]。按“列表没有数据时告诉用户下一步做什么”判断空状态是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my panel mock] for empty state. Apply this definition — Tell users what to do next when a list has no data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　空白屏幕会让用户以为系统故障。

A blank screen looks like a system failure.

[↑ 85.11](#85-11) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-10"></a>

### 组件变体 · Component variant

[85.11　控制面板 · Controls](project-85.md#s11)　·　`37.10`

同一控件在不同状态下的外观集合。<br>
All visual states of the same control.

![组件变体 · Component variant](figures/37-10.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“控制面板”这一步，用一个小例子说明组件变体。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show component variant in a small example for controls. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出状态界面样稿，标出组件变体的依据。原练习是“为按钮定义默认悬停禁用加载四态”。写出迁移到控制面板时必须改动的一个假设。

Use [my inputs] to produce this evidence — panel mock. Mark an example of component variant. Compare with the reference exercise “Define default hover disabled loading states for the button”. Which assumption changes for controls?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的状态界面样稿]。按“同一控件在不同状态下的外观集合”判断组件变体是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my panel mock] for component variant. Apply this definition — All visual states of the same control. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只画正常态会让开发自行猜测异常样式。

Drawing only normal state forces developers to guess error styles.

[↑ 85.11](#85-11) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-07"></a>

### 对比度 · Contrast ratio

[85.11　控制面板 · Controls](project-85.md#s11)　·　`56.07`

依据两种颜色的相对亮度计算的比值。<br>
Ratio computed from the relative luminances of two colors.

![对比度 · Contrast ratio](figures/56-07.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“控制面板”这一步，用一个小例子说明对比度。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show contrast ratio in a small example for controls. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出状态界面样稿，标出对比度的依据。原练习是“比较同一背景上两种文字颜色，记录实测比值”。写出迁移到控制面板时必须改动的一个假设。

Use [my inputs] to produce this evidence — panel mock. Mark an example of contrast ratio. Compare with the reference exercise “Compare two text colors on one background and record measured ratios”. Which assumption changes for controls?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的状态界面样稿]。按“依据两种颜色的相对亮度计算的比值”判断对比度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my panel mock] for contrast ratio. Apply this definition — Ratio computed from the relative luminances of two colors. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　低对比让弱视者费力辨认。

Low contrast strains low-vision readers.

[↑ 85.11](#85-11) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-10"></a>

### 触控目标 · Touch target

[85.11　控制面板 · Controls](project-85.md#s11)　·　`56.10`

屏幕上响应触摸的区域。<br>
An area on screen that responds to touch.

![触控目标 · Touch target](figures/56-10.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“控制面板”这一步，用一个小例子说明触控目标。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show touch target in a small example for controls. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出状态界面样稿，标出触控目标的依据。原练习是“画出图标与可点击边界，检查相邻区域是否重叠”。写出迁移到控制面板时必须改动的一个假设。

Use [my inputs] to produce this evidence — panel mock. Mark an example of touch target. Compare with the reference exercise “Outline icons and their hit areas and check neighboring targets for overlap”. Which assumption changes for controls?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的状态界面样稿]。按“屏幕上响应触摸的区域”判断触控目标是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my panel mock] for touch target. Apply this definition — An area on screen that responds to touch. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　目标太小会误触相邻项。

Targets that are too small cause accidental taps.

[↑ 85.11](#85-11) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="85-12"></a>

## 85.12　故障模拟 · Fault simulation

**本节交付 · Deliverable**　离线故障脚本 · failure simulation

[失效模式 · Failure mode](#41-13) · [告警阈值 · Alert threshold](#40-05) · [恢复演练 · Recovery drill](#40-08) · [故障时间线 · Fault timeline](#60-03)

<a id="41-13"></a>

### 失效模式 · Failure mode

[85.12　故障模拟 · Fault simulation](project-85.md#s12)　·　`41.13`

样机损坏的具体表现方式。<br>
Specific way a prototype fails.

![失效模式 · Failure mode](figures/41-13.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“故障模拟”这一步，用一个小例子说明失效模式。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show failure mode in a small example for fault simulation. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出离线故障脚本，标出失效模式的依据。原练习是“记录断裂位置并拍照存档”。写出迁移到故障模拟时必须改动的一个假设。

Use [my inputs] to produce this evidence — failure simulation. Mark an example of failure mode. Compare with the reference exercise “Record the fracture location with photos”. Which assumption changes for fault simulation?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的离线故障脚本]。按“样机损坏的具体表现方式”判断失效模式是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my failure simulation] for failure mode. Apply this definition — Specific way a prototype fails. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　不记录就无法判断改版是否有效。

Without records you cannot judge if the redesign worked.

[↑ 85.12](#85-12) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-05"></a>

### 告警阈值 · Alert threshold

[85.12　故障模拟 · Fault simulation](project-85.md#s12)　·　`40.05`

触发通知的指标临界值。<br>
The metric boundary that triggers a notification.

![告警阈值 · Alert threshold](figures/40-05.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“故障模拟”这一步，用一个小例子说明告警阈值。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show alert threshold in a small example for fault simulation. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出离线故障脚本，标出告警阈值的依据。原练习是“按业务影响而非机器数量设定阈值”。写出迁移到故障模拟时必须改动的一个假设。

Use [my inputs] to produce this evidence — failure simulation. Mark an example of alert threshold. Compare with the reference exercise “Set thresholds by business impact rather than machine count”. Which assumption changes for fault simulation?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的离线故障脚本]。按“触发通知的指标临界值”判断告警阈值是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my failure simulation] for alert threshold. Apply this definition — The metric boundary that triggers a notification. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看CPU会漏掉慢查询造成的用户卡顿。

Watching only CPU misses user lag caused by slow queries.

[↑ 85.12](#85-12) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-08"></a>

### 恢复演练 · Recovery drill

[85.12　故障模拟 · Fault simulation](project-85.md#s12)　·　`40.08`

定期验证备份能否真正还原的过程。<br>
Periodically verifying that backups can actually be restored.

![恢复演练 · Recovery drill](figures/40-08.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“故障模拟”这一步，用一个小例子说明恢复演练。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show recovery drill in a small example for fault simulation. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出离线故障脚本，标出恢复演练的依据。原练习是“根据隔离测试环境的还原记录核对完整性与耗时”。写出迁移到故障模拟时必须改动的一个假设。

Use [my inputs] to produce this evidence — failure simulation. Mark an example of recovery drill. Compare with the reference exercise “Review integrity and elapsed time in an isolated test restore log”. Which assumption changes for fault simulation?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的离线故障脚本]。按“定期验证备份能否真正还原的过程”判断恢复演练是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my failure simulation] for recovery drill. Apply this definition — Periodically verifying that backups can actually be restored. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　从未演练的备份可能在关键时刻无法读取。

Undrilled backups may fail to read at the critical moment.

[↑ 85.12](#85-12) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="60-03"></a>

### 故障时间线 · Fault timeline

[85.12　故障模拟 · Fault simulation](project-85.md#s12)　·　`60.03`

按时序列出的操作、状态与异常记录。<br>
A chronological account of actions, states and reported faults.

![故障时间线 · Fault timeline](figures/60-03.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“故障模拟”这一步，用一个小例子说明故障时间线。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show fault timeline in a small example for fault simulation. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出离线故障脚本，标出故障时间线的依据。原练习是“仅凭已有记录还原发生顺序，缺失步骤标未知”。写出迁移到故障模拟时必须改动的一个假设。

Use [my inputs] to produce this evidence — failure simulation. Mark an example of fault timeline. Compare with the reference exercise “Reconstruct the sequence from records only and mark missing steps unknown”. Which assumption changes for fault simulation?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的离线故障脚本]。按“按时序列出的操作、状态与异常记录”判断故障时间线是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my failure simulation] for fault timeline. Apply this definition — A chronological account of actions, states and reported faults. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　先后顺序提供调查线索，不能仅凭顺序认定原因或要求重现危险现象。

Order provides clues but cannot establish cause or justify recreating a hazardous event.

[↑ 85.12](#85-12) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="85-13"></a>

## 85.13　轨迹与复测 · Logs and tests

**本节交付 · Deliverable**　场景复测日志 · retest log

[日志 · Log](#x40-3a) · [回归测试 · Regression test](#11-12) · [用户验收测试 · UAT](#t70-04)

<a id="x40-3a"></a>

### 日志 · Log

[85.13　轨迹与复测 · Logs and tests](project-85.md#s13)　·　`x40-3a`

按事件保留的记录。<br>
Records of individual events.

![日志 · Log](figures/x40-3a.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。以轨迹与复测为例，用两句话对比“日志 / 指标”。哪一处体现日志？

Simulate a reading light with manual override. Contrast “Log / Metric” in logs and tests in two sentences. Point to log.

**中阶 · Intermediate**　为轨迹与复测做一份场景复测日志。把[我的材料]按“日志 / 指标”分列，标出需要同时考虑两者的地方。

Produce this evidence for logs and tests — retest log. Sort [my material] under “Log / Metric”. Flag a decision that needs both.

**高阶 · Advanced**　作为交互系统设计师复核[我的场景复测日志]。如果把“日志 / 指标”混用，哪项判断会变？用一个边界例、一项可观察证据解释日志的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my retest log]. Which decision changes if “Log / Metric” are confused? Give a borderline case, an observable test for log and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　日志 / 指标。汇总值用于识别趋势，单条记录用于回查细节。

Log / Metric. Aggregates show trends while event records preserve detail.

[↑ 85.13](#85-13) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-12"></a>

### 回归测试 · Regression test

[85.13　轨迹与复测 · Logs and tests](project-85.md#s13)　·　`11.12`

改动后验证旧功能未被破坏的测试。<br>
A test verifying old features still work after changes.

![回归测试 · Regression test](figures/11-12.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“轨迹与复测”这一步，用一个小例子说明回归测试。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show regression test in a small example for logs and tests. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出场景复测日志，标出回归测试的依据。原练习是“每次改提示词后跑一遍标准问答集”。写出迁移到轨迹与复测时必须改动的一个假设。

Use [my inputs] to produce this evidence — retest log. Mark an example of regression test. Compare with the reference exercise “Run the standard QA suite after every prompt change”. Which assumption changes for logs and tests?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的场景复测日志]。按“改动后验证旧功能未被破坏的测试”判断回归测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my retest log] for regression test. Apply this definition — A test verifying old features still work after changes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看新案例会忽略改动对原有能力的副作用。

Focusing only on new cases misses regressions in existing capabilities.

[↑ 85.13](#85-13) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="t70-04"></a>

### 用户验收测试 · UAT

[85.13　轨迹与复测 · Logs and tests](project-85.md#s13)　·　`T70.04`

业务使用者按真实任务检验系统。<br>
Business users verify actual task outcomes.

![用户验收测试 · UAT](figures/px-70-04.png)

用户 → 收货 → 签收 · Clerk → Receive → Sign-off

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。用“用户 → 收货 → 签收”演示用户验收测试，让我指出在哪一步可以看出效果。

Simulate a reading light with manual override. Show UAT with “Clerk → Receive → Sign-off”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对轨迹与复测，把“用户 → 收货 → 签收”换成[我的材料]里的例子。保留用户验收测试的关键关系，做出场景复测日志并标一处可能失败的地方。

For logs and tests, adapt “Clerk → Receive → Sign-off” to [my material]. Show how UAT works in the new case. Produce this evidence — retest log. Mark one possible failure.

**高阶 · Advanced**　作为交互系统设计师，审查[我的场景复测日志]中的用户验收测试。已知“技术通过不能回答流程是否好用”。让实际收货岗位独立录入一次部分到货。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an interaction designer, review UAT in [my retest log]. Use this criterion — Technical tests cannot establish workflow fit. Ask a receiver to record a partial receipt unassisted. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　技术通过不能回答流程是否好用。

Technical tests cannot establish workflow fit.

[↑ 85.13](#85-13) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="85-14"></a>

## 85.14　交接与维护 · Handover

**本节交付 · Deliverable**　接管与维护卡 · override guide

[交接清单 · Handover checklist](#20-14) · [维护周期 · Maintenance interval](#44-14) · [巡检记录 · Inspection log](#60-05) · [恢复验证 · Restore verification](#t86-04)

<a id="20-14"></a>

### 交接清单 · Handover checklist

[85.14　交接与维护 · Handover](project-85.md#s14)　·　`20.14`

确保工作平稳移交的文档。<br>
Documentation ensuring smooth work transfer.

![交接清单 · Handover checklist](figures/20-14.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“交接与维护”这一步，用一个小例子说明交接清单。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show handover checklist in a small example for handover. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出接管与维护卡，标出交接清单的依据。原练习是“逐项写明未完成事项与对接人”。写出迁移到交接与维护时必须改动的一个假设。

Use [my inputs] to produce this evidence — override guide. Mark an example of handover checklist. Compare with the reference exercise “List open items and contact owners”. Which assumption changes for handover?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的接管与维护卡]。按“确保工作平稳移交的文档”判断交接清单是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my override guide] for handover checklist. Apply this definition — Documentation ensuring smooth work transfer. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　遗漏交接会造成责任真空。

Missed handover creates accountability gaps.

[↑ 85.14](#85-14) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="44-14"></a>

### 维护周期 · Maintenance interval

[85.14　交接与维护 · Handover](project-85.md#s14)　·　`44.14`

两次例行检查或保养之间的时间或使用量。<br>
Time or usage between routine checks.

![维护周期 · Maintenance interval](figures/44-14.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“交接与维护”这一步，用一个小例子说明维护周期。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show maintenance interval in a small example for handover. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出接管与维护卡，标出维护周期的依据。原练习是“按对应型号的说明书列出检查项目、周期和下次提醒日期”。写出迁移到交接与维护时必须改动的一个假设。

Use [my inputs] to produce this evidence — override guide. Mark an example of maintenance interval. Compare with the reference exercise “Use the model-specific manual to list checks, intervals and next reminders”. Which assumption changes for handover?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的接管与维护卡]。按“两次例行检查或保养之间的时间或使用量”判断维护周期是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my override guide] for maintenance interval. Apply this definition — Time or usage between routine checks. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　不同部件的保养条件不同，统一处理可能损坏部件。

Different components have different care requirements.

[↑ 85.14](#85-14) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="60-05"></a>

### 巡检记录 · Inspection log

[85.14　交接与维护 · Handover](project-85.md#s14)　·　`60.05`

按计划路线逐项检查后留下的书面痕迹。<br>
Written record left after checking items along a planned route.

![巡检记录 · Inspection log](figures/60-05.png)

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。在“交接与维护”这一步，用一个小例子说明巡检记录。指出我能在成品中找到的线索。

Simulate a reading light with manual override. Show inspection log in a small example for handover. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出接管与维护卡，标出巡检记录的依据。原练习是“在已有巡检表中查找缺失的站点、时间和签认栏”。写出迁移到交接与维护时必须改动的一个假设。

Use [my inputs] to produce this evidence — override guide. Mark an example of inspection log. Compare with the reference exercise “Check the supplied log for missing locations, times and sign-offs”. Which assumption changes for handover?

**高阶 · Advanced**　请以交互系统设计师的视角审查[我的接管与维护卡]。按“按计划路线逐项检查后留下的书面痕迹”判断巡检记录是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an interaction designer, review [my override guide] for inspection log. Apply this definition — Written record left after checking items along a planned route. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　漏检某台设备可能在下次巡检前持续跑偏。

A missed unit may keep drifting until the next inspection.

[↑ 85.14](#85-14) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

<a id="t86-04"></a>

### 恢复验证 · Restore verification

[85.14　交接与维护 · Handover](project-85.md#s14)　·　`T86.04`

把副本恢复到隔离位置并检查是否可用。<br>
Restore to an isolated location and verify usability.

![恢复验证 · Restore verification](figures/px-86-04.png)

副本 → 空目录 → 打开 · Copy → Empty → Open

**初阶 · Beginner**　搭一个能手动接管的虚拟阅读灯。用“副本 → 空目录 → 打开”演示恢复验证，让我指出在哪一步可以看出效果。

Simulate a reading light with manual override. Show restore verification with “Copy → Empty → Open”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对交接与维护，把“副本 → 空目录 → 打开”换成[我的材料]里的例子。保留恢复验证的关键关系，做出接管与维护卡并标一处可能失败的地方。

For handover, adapt “Copy → Empty → Open” to [my material]. Show how restore verification works in the new case. Produce this evidence — override guide. Mark one possible failure.

**高阶 · Advanced**　作为交互系统设计师，审查[我的接管与维护卡]中的恢复验证。已知“有备份记录不代表内容可读”。还原三份样图后逐一打开并比对版本。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an interaction designer, review restore verification in [my override guide]. Use this criterion — Backup logs cannot prove readability. Open all three restored images and compare versions. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　有备份记录不代表内容可读。

Backup logs cannot prove readability.

[↑ 85.14](#85-14) · [项目 · Project](project-85.md) · [总目录 · All studios](PROJECTS.md)

[85　智能家居系统搭建 · Smart home systems](project-85.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p85)

[85.01–85.14](cards-85-1.md)
