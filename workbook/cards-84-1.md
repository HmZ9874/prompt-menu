# 84　独立产品设计与量产 · Product design and manufacturing　·　1/1

[84　独立产品设计与量产 · Product design and manufacturing](project-84.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p84)

**图解分册 · Illustrated volumes**　[84.01–84.18](cards-84-1.md)

开发一款可折叠纸质书架模型 · Develop a folding paper bookstand model

原有图例保留原练习场景。先看图理解原理，再把自己的材料带入分级提示词。每张卡可独立练习。<br>
Earlier illustrations retain their own cases. Use them to read the principle, then bring your project to the prompts. Each card can be studied separately.

[84.01 使用姿势与负载 · Use and load](#84-01) · [84.02 设计约束 · Design brief](#84-02) · [84.03 方案与概念验证 · Concept exploration](#84-03) · [84.04 纸模与折线 · Paper model](#84-04) · [84.05 几何与参数 · Parametric design](#84-05) · [84.06 装配和剖视 · Assembly](#84-06) · [84.07 尺寸公差 · Tolerances](#84-07) · [84.08 材料与替换 · Materials](#84-08) · [84.09 物料与报价 · Sourcing and costs](#84-09) · [84.10 可制造性 · Manufacturability](#84-10) · [84.11 失效和验证 · Failure analysis](#84-11) · [84.12 测量与样本 · Metrology](#84-12) · [84.13 工装和首件 · Setup and first article](#84-13) · [84.14 工程变更 · Engineering changes](#84-14) · [84.15 小批试产 · Pilot batch](#84-15) · [84.16 良率与纠偏 · Yield and corrections](#84-16) · [84.17 包装与交付 · Pack and ship](#84-17) · [84.18 售后与留样 · Support and samples](#84-18)

<a id="84-01"></a>

## 84.01　使用姿势与负载 · Use and load

**本节交付 · Deliverable**　两本样书尺寸表 · book measurements

[抓握区 · Grip zone](#41-02) · [自由体图 · Free-body diagram](#28-05) · [使用场景 · Use case](#o15-4) · [规格限制 · Specification limit](#o15-9) · [测试条件 · Test conditions](#o15-20)

<a id="41-02"></a>

### 抓握区 · Grip zone

[84.01　使用姿势与负载 · Use and load](project-84.md#s01)　·　`41.02`

手掌自然包覆的持握区域。<br>
The area the hand naturally wraps around.

![抓握区 · Grip zone](figures/41-02.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“使用姿势与负载”这一步，用一个小例子说明抓握区。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show grip zone in a small example for use and load. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出两本样书尺寸表，标出抓握区的依据。原练习是“把按键放在拇指可及的握持区内”。写出迁移到使用姿势与负载时必须改动的一个假设。

Use [my inputs] to produce this evidence — book measurements. Mark an example of grip zone. Compare with the reference exercise “Place buttons within thumb reach of the grip zone”. Which assumption changes for use and load?

**高阶 · Advanced**　请以产品工程师的视角审查[我的两本样书尺寸表]。按“手掌自然包覆的持握区域”判断抓握区是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my book measurements] for grip zone. Apply this definition — The area the hand naturally wraps around. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　按键太远用户要换手才能操作。

Buttons too far force users to reposition their hand.

[↑ 84.01](#84-01) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="28-05"></a>

### 自由体图 · Free-body diagram

[84.01　使用姿势与负载 · Use and load](project-84.md#s01)　·　`28.05`

隔离物体并画出全部外力的示意图。<br>
Isolated object with all external forces drawn.

![自由体图 · Free-body diagram](figures/28-05.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“使用姿势与负载”这一步，用一个小例子说明自由体图。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show free-body diagram in a small example for use and load. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出两本样书尺寸表，标出自由体图的依据。原练习是“只画静止在水平桌面上的书，标出重力和支持力”。写出迁移到使用姿势与负载时必须改动的一个假设。

Use [my inputs] to produce this evidence — book measurements. Mark an example of free-body diagram. Compare with the reference exercise “Isolate a book at rest on a level table and mark weight and normal force”. Which assumption changes for use and load?

**高阶 · Advanced**　请以产品工程师的视角审查[我的两本样书尺寸表]。按“隔离物体并画出全部外力的示意图”判断自由体图是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my book measurements] for free-body diagram. Apply this definition — Isolated object with all external forces drawn. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　这两支力作用在同一本书上，相互平衡，书对桌面的压力要另画在桌子的受力图上。

Both forces act on the book and balance. The force the book exerts on the desk belongs on the desk diagram.

[↑ 84.01](#84-01) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="o15-4"></a>

### 使用场景 · Use case

[84.01　使用姿势与负载 · Use and load](project-84.md#s01)　·　`o15.4`

交代谁在什么条件下要完成什么。<br>
Identify the user, conditions and task.

![使用场景 · Use case](../05-生意与产品/15-商品文案/figures/15-04.png)

图例练习 · Illustration exercise<br>
桌面收纳架详情页。两层木架外宽32厘米、高18厘米，层间净高12厘米， 无承重与材质等级报告。 给小书桌写一句定位。先提示测可用宽度，再描述两层分类。<br>
Desktop organizer listing. Two-tier wooden rack, 32 cm outside width, 18 cm height, 12 cm vertical clearance. No load or grade report. Position for a small desk. Ask buyers to measure available width before promising organization.

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“使用姿势与负载”这一步，用一个小例子说明使用场景。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show use case in a small example for use and load. Name a clue I can find in the result.

**中阶 · Intermediate**　把“交代谁在什么条件下要完成什么”用在[我的两本样书尺寸表]里。给出运用使用场景之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my book measurements] — Identify the user, conditions and task. Show before and after versions for use case. Mark one change and explain how to check it.

**高阶 · Advanced**　请以产品工程师的视角审查[我的两本样书尺寸表]。按“交代谁在什么条件下要完成什么”判断使用场景是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my book measurements] for use case. Apply this definition — Identify the user, conditions and task. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 桌面净空决定能否摆下。不确定属性要在上架前单独处理。

In the illustrated case — Usable clearance determines fit. Uncertain features need explicit review.

[↑ 84.01](#84-01) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="o15-9"></a>

### 规格限制 · Specification limit

[84.01　使用姿势与负载 · Use and load](project-84.md#s01)　·　`o15.9`

现有证据能够支持的适用范围。<br>
The supported range of a documented specification.

![规格限制 · Specification limit](../05-生意与产品/15-商品文案/figures/15-09.png)

图例练习 · Illustration exercise<br>
桌面收纳架详情页。两层木架外宽32厘米、高18厘米，层间净高12厘米， 无承重与材质等级报告。 回答能放重型打印机吗？分别说明缺承重、深度和支撑面证据。<br>
Desktop organizer listing. Two-tier wooden rack, 32 cm outside width, 18 cm height, 12 cm vertical clearance. No load or grade report. Answer a heavy printer question. Flag unknown load rating, depth and footprint.

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“使用姿势与负载”这一步，用一个小例子说明规格限制。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show specification limit in a small example for use and load. Name a clue I can find in the result.

**中阶 · Intermediate**　把“现有证据能够支持的适用范围”用在[我的两本样书尺寸表]里。给出运用规格限制之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my book measurements] — The supported range of a documented specification. Show before and after versions for specification limit. Mark one change and explain how to check it.

**高阶 · Advanced**　请以产品工程师的视角审查[我的两本样书尺寸表]。按“现有证据能够支持的适用范围”判断规格限制是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my book measurements] for specification limit. Apply this definition — The supported range of a documented specification. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 外宽符合不足以证明能承受重量。不确定属性要在上架前单独处理。

In the illustrated case — Width alone cannot establish load capacity. Uncertain features need explicit review.

[↑ 84.01](#84-01) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="o15-20"></a>

### 测试条件 · Test conditions

[84.01　使用姿势与负载 · Use and load](project-84.md#s01)　·　`o15.20`

记录测试材料、方法和观察时间。<br>
Document materials, procedure and observation time.

![测试条件 · Test conditions](../05-生意与产品/15-商品文案/figures/15-20.png)

图例练习 · Illustration exercise<br>
手账本上架。A5横线本，80张纸，封面两色，未测钢笔渗透。 设计钢笔试写记录。记录笔尖、墨水、正反面和干燥时间。<br>
Notebook launch. A5 ruled notebook, 80 sheets, two cover colors. Fountain pen bleed untested. Plan a fountain pen trial. Record nib, ink, both sides and drying time.

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“使用姿势与负载”这一步，用一个小例子说明测试条件。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show test conditions in a small example for use and load. Name a clue I can find in the result.

**中阶 · Intermediate**　把“记录测试材料、方法和观察时间”用在[我的两本样书尺寸表]里。给出运用测试条件之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my book measurements] — Document materials, procedure and observation time. Show before and after versions for test conditions. Mark one change and explain how to check it.

**高阶 · Advanced**　请以产品工程师的视角审查[我的两本样书尺寸表]。按“记录测试材料、方法和观察时间”判断测试条件是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my book measurements] for test conditions. Apply this definition — Document materials, procedure and observation time. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 一种笔的测试不能覆盖所有墨水。客服和详情页应使用相同口径。

In the illustrated case — One test cannot cover every ink. Support and listing must agree.

[↑ 84.01](#84-01) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="84-02"></a>

## 84.02　设计约束 · Design brief

**本节交付 · Deliverable**　折叠后尺寸目标 · folded target

[需求简报 · Brief](#24-02) · [技术规格书 · Technical specification](#36-01) · [验收标准 · Acceptance criteria](#05-09)

<a id="24-02"></a>

### 需求简报 · Brief

[84.02　设计约束 · Design brief](project-84.md#s02)　·　`24.02`

客户书面说明目标受众与交付物。<br>
Client’s written statement of goals and deliverables.

![需求简报 · Brief](figures/24-02.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“设计约束”这一步，用一个小例子说明需求简报。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show brief in a small example for design brief. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出折叠后尺寸目标，标出需求简报的依据。原练习是“用固定模板让客户填写用途场景与截止时间”。写出迁移到设计约束时必须改动的一个假设。

Use [my inputs] to produce this evidence — folded target. Mark an example of brief. Compare with the reference exercise “Send a fixed template asking for use case and deadline”. Which assumption changes for design brief?

**高阶 · Advanced**　请以产品工程师的视角审查[我的折叠后尺寸目标]。按“客户书面说明目标受众与交付物”判断需求简报是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my folded target] for brief. Apply this definition — Client’s written statement of goals and deliverables. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　口头描述模糊会导致返工和双方理解偏差。

Vague verbal requests cause rework and misaligned expectations.

[↑ 84.02](#84-02) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="36-01"></a>

### 技术规格书 · Technical specification

[84.02　设计约束 · Design brief](project-84.md#s02)　·　`36.01`

写明材料尺寸公差与验收标准的文件。<br>
A document stating materials, dimensions, tolerances and acceptance criteria.

![技术规格书 · Technical specification](figures/36-01.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“设计约束”这一步，用一个小例子说明技术规格书。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show technical specification in a small example for design brief. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出折叠后尺寸目标，标出技术规格书的依据。原练习是“把图纸公差和检测方式写进询价附件”。写出迁移到设计约束时必须改动的一个假设。

Use [my inputs] to produce this evidence — folded target. Mark an example of technical specification. Compare with the reference exercise “Attach drawing tolerances and test methods to the RFQ”. Which assumption changes for design brief?

**高阶 · Advanced**　请以产品工程师的视角审查[我的折叠后尺寸目标]。按“写明材料尺寸公差与验收标准的文件”判断技术规格书是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my folded target] for technical specification. Apply this definition — A document stating materials, dimensions, tolerances and acceptance criteria. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　口头约定尺寸会让来料无法判定合格。

Verbal size agreements make incoming parts hard to judge as conforming.

[↑ 84.02](#84-02) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-09"></a>

### 验收标准 · Acceptance criteria

[84.02　设计约束 · Design brief](project-84.md#s02)　·　`05.09`

功能完成与否的可测试判定条件。<br>
Testable pass-fail conditions for a feature.

![验收标准 · Acceptance criteria](figures/05-09.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“设计约束”这一步，用一个小例子说明验收标准。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show acceptance criteria in a small example for design brief. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出折叠后尺寸目标，标出验收标准的依据。原练习是“用导出订单举例，写明字段、权限、空数据时的行为与验收步骤”。写出迁移到设计约束时必须改动的一个假设。

Use [my inputs] to produce this evidence — folded target. Mark an example of acceptance criteria. Compare with the reference exercise “Use an order export to specify fields, permissions, behavior with no data and acceptance steps”. Which assumption changes for design brief?

**高阶 · Advanced**　请以产品工程师的视角审查[我的折叠后尺寸目标]。按“功能完成与否的可测试判定条件”判断验收标准是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my folded target] for acceptance criteria. Apply this definition — Testable pass-fail conditions for a feature. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　模糊描述会让开发与测试各说各话。列出字段、权限、空数据和失败时的反馈。边界条件能把一句需求变成可验收行为。

Vague wording causes dev and QA to disagree. Define fields, permissions, empty data and failure states to make a request testable.

[↑ 84.02](#84-02) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="84-03"></a>

## 84.03　方案与概念验证 · Concept exploration

**本节交付 · Deliverable**　两种纸样草图 · paper variants

[概念验证 · Proof of concept](#t84-01) · [发散思维 · Divergent thinking](#23-05) · [参考图 · Reference image](#x16-1a) · [比例尺 · Scale reference](#x16-1b)

<a id="t84-01"></a>

### 概念验证 · Proof of concept

[84.03　方案与概念验证 · Concept exploration](project-84.md#s03)　·　`T84.01`

用最小试验验证关键原理。<br>
Test a critical principle with a minimal trial.

![概念验证 · Proof of concept](figures/px-84-01.png)

纸样 → 试配 → 记录 · Mock-up → Fit → Note

**初阶 · Beginner**　开发一款可折叠纸质书架模型。用“纸样 → 试配 → 记录”演示概念验证，让我指出在哪一步可以看出效果。

Develop a folding paper bookstand model. Show proof of concept with “Mock-up → Fit → Note”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对方案与概念验证，把“纸样 → 试配 → 记录”换成[我的材料]里的例子。保留概念验证的关键关系，做出两种纸样草图并标一处可能失败的地方。

For concept exploration, adapt “Mock-up → Fit → Note” to [my material]. Show how proof of concept works in the new case. Produce this evidence — paper variants. Mark one possible failure.

**高阶 · Advanced**　作为产品工程师，审查[我的两种纸样草图]中的概念验证。已知“验证原理不代表长期耐用”。用一张纸只验证卡槽能否咬合，列仍未知的风险。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review proof of concept in [my paper variants]. Use this criterion — A concept test cannot establish durability. Test only slot fit with one sheet and list remaining risks. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　验证原理不代表长期耐用。

A concept test cannot establish durability.

[↑ 84.03](#84-03) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="23-05"></a>

### 发散思维 · Divergent thinking

[84.03　方案与概念验证 · Concept exploration](project-84.md#s03)　·　`23.05`

先把可能性向不同方向展开，再做筛选。<br>
Generating different possibilities before narrowing the choice.

![发散思维 · Divergent thinking](figures/23-05.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“方案与概念验证”这一步，用一个小例子说明发散思维。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show divergent thinking in a small example for concept exploration. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出两种纸样草图，标出发散思维的依据。原练习是“分别从材料、受众、时间三个方向各想一个解法”。写出迁移到方案与概念验证时必须改动的一个假设。

Use [my inputs] to produce this evidence — paper variants. Mark an example of divergent thinking. Compare with the reference exercise “Generate alternatives by changing materials, audience and timing separately”. Which assumption changes for concept exploration?

**高阶 · Advanced**　请以产品工程师的视角审查[我的两种纸样草图]。按“先把可能性向不同方向展开，再做筛选”判断发散思维是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my paper variants] for divergent thinking. Apply this definition — Generating different possibilities before narrowing the choice. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　先评判第一个想法容易让后续方案都围绕它打转。

Judging the first idea too early can anchor later suggestions.

[↑ 84.03](#84-03) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="x16-1a"></a>

### 参考图 · Reference image

[84.03　方案与概念验证 · Concept exploration](project-84.md#s03)　·　`x16-1a`

提供造型和细节依据的图片。<br>
Image used as a visual guide for modeling.

![参考图 · Reference image](figures/x16-1a.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。以方案与概念验证为例，用两句话对比“参考图 / 比例尺”。哪一处体现参考图？

Develop a folding paper bookstand model. Contrast “Reference image / Scale reference” in concept exploration in two sentences. Point to reference image.

**中阶 · Intermediate**　为方案与概念验证做一份两种纸样草图。把[我的材料]按“参考图 / 比例尺”分列，标出需要同时考虑两者的地方。

Produce this evidence for concept exploration — paper variants. Sort [my material] under “Reference image / Scale reference”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品工程师复核[我的两种纸样草图]。如果把“参考图 / 比例尺”混用，哪项判断会变？用一个边界例、一项可观察证据解释参考图的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my paper variants]. Which decision changes if “Reference image / Scale reference” are confused? Give a borderline case, an observable test for reference image and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　参考图 / 比例尺。单张透视图不能直接确定真实尺寸。

Reference image / Scale reference. A single perspective view does not determine real dimensions.

[↑ 84.03](#84-03) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="x16-1b"></a>

### 比例尺 · Scale reference

[84.03　方案与概念验证 · Concept exploration](project-84.md#s03)　·　`x16-1b`

用来校准物体真实大小的参照物。<br>
Object or marker that sets real-world size.

![比例尺 · Scale reference](figures/x16-1b.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。以方案与概念验证为例，用两句话对比“比例尺 / 参考图”。哪一处体现比例尺？

Develop a folding paper bookstand model. Contrast “Scale reference / Reference image” in concept exploration in two sentences. Point to scale reference.

**中阶 · Intermediate**　为方案与概念验证做一份两种纸样草图。把[我的材料]按“比例尺 / 参考图”分列，标出需要同时考虑两者的地方。

Produce this evidence for concept exploration — paper variants. Sort [my material] under “Scale reference / Reference image”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品工程师复核[我的两种纸样草图]。如果把“比例尺 / 参考图”混用，哪项判断会变？用一个边界例、一项可观察证据解释比例尺的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my paper variants]. Which decision changes if “Scale reference / Reference image” are confused? Give a borderline case, an observable test for scale reference and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　比例尺 / 参考图。单张透视图不能直接确定真实尺寸。

Scale reference / Reference image. A single perspective view does not determine real dimensions.

[↑ 84.03](#84-03) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="84-04"></a>

## 84.04　纸模与折线 · Paper model

**本节交付 · Deliverable**　折线刀模图 · crease layout

[折痕 · Crease](#49-02) · [刀模线 · Dieline](#01-02) · [三视图 · Turnaround](#01-09) · [支撑结构 · Support structure](#41-07)

<a id="49-02"></a>

### 折痕 · Crease

[84.04　纸模与折线 · Paper model](project-84.md#s04)　·　`49.02`

纸张被压出的固定折线。<br>
A fixed fold line pressed into paper.

![折痕 · Crease](figures/49-02.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“纸模与折线”这一步，用一个小例子说明折痕。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show crease in a small example for paper model. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出折线刀模图，标出折痕的依据。原练习是“在展开图标出卡片对折后的中心线和两侧对应点”。写出迁移到纸模与折线时必须改动的一个假设。

Use [my inputs] to produce this evidence — crease layout. Mark an example of crease. Compare with the reference exercise “Mark the center crease and matching points on an unfolded card”. Which assumption changes for paper model?

**高阶 · Advanced**　请以产品工程师的视角审查[我的折线刀模图]。按“纸张被压出的固定折线”判断折痕是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my crease layout] for crease. Apply this definition — A fixed fold line pressed into paper. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　折痕不直会导致卡片合拢后歪斜。

An unsharp crease makes the card close crooked.

[↑ 84.04](#84-04) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="01-02"></a>

### 刀模线 · Dieline

[84.04　纸模与折线 · Paper model](project-84.md#s04)　·　`01.02`

包装盒展开后各折线与切口的位置图。<br>
Layout showing folds and cuts of an unfolded box.

![刀模线 · Dieline](figures/01-02.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“纸模与折线”这一步，用一个小例子说明刀模线。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show dieline in a small example for paper model. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出折线刀模图，标出刀模线的依据。原练习是“把印刷内容对齐刀模线再导出生产文件”。写出迁移到纸模与折线时必须改动的一个假设。

Use [my inputs] to produce this evidence — crease layout. Mark an example of dieline. Compare with the reference exercise “Align artwork to the dieline before exporting production files”. Which assumption changes for paper model?

**高阶 · Advanced**　请以产品工程师的视角审查[我的折线刀模图]。按“包装盒展开后各折线与切口的位置图”判断刀模线是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my crease layout] for dieline. Apply this definition — Layout showing folds and cuts of an unfolded box. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　内容压到折线会被折叠处吃掉。

Content on fold lines gets hidden when the box is folded.

[↑ 84.04](#84-04) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="01-09"></a>

### 三视图 · Turnaround

[84.04　纸模与折线 · Paper model](project-84.md#s04)　·　`01.09`

角色正面侧面背面同时展示的标准图。<br>
Standard front side and back views of a character.

![三视图 · Turnaround](figures/01-09.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“纸模与折线”这一步，用一个小例子说明三视图。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show turnaround in a small example for paper model. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出折线刀模图，标出三视图的依据。原练习是“按统一比例画出正侧背三张设定图”。写出迁移到纸模与折线时必须改动的一个假设。

Use [my inputs] to produce this evidence — crease layout. Mark an example of turnaround. Compare with the reference exercise “Draw front side and back views at the same scale”. Which assumption changes for paper model?

**高阶 · Advanced**　请以产品工程师的视角审查[我的折线刀模图]。按“角色正面侧面背面同时展示的标准图”判断三视图是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my crease layout] for turnaround. Apply this definition — Standard front side and back views of a character. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有背面造型时，后续制作容易给服装添上互相矛盾的细节。

A missing rear view can lead to inconsistent costume details.

[↑ 84.04](#84-04) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="41-07"></a>

### 支撑结构 · Support structure

[84.04　纸模与折线 · Paper model](project-84.md#s04)　·　`41.07`

悬空部分下方生成的托架。<br>
Generated scaffolding under overhanging areas.

![支撑结构 · Support structure](figures/41-07.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“纸模与折线”这一步，用一个小例子说明支撑结构。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show support structure in a small example for paper model. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出折线刀模图，标出支撑结构的依据。原练习是“对比两份切片预览，标出接触面数量和不同位置”。写出迁移到纸模与折线时必须改动的一个假设。

Use [my inputs] to produce this evidence — crease layout. Mark an example of support structure. Compare with the reference exercise “Compare two slice previews and mark the number and location of support contacts”. Which assumption changes for paper model?

**高阶 · Advanced**　请以产品工程师的视角审查[我的折线刀模图]。按“悬空部分下方生成的托架”判断支撑结构是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my crease layout] for support structure. Apply this definition — Generated scaffolding under overhanging areas. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　支撑太多拆掉会留下疤痕。

Too many supports leave scars when removed.

[↑ 84.04](#84-04) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="84-05"></a>

## 84.05　几何与参数 · Parametric design

**本节交付 · Deliverable**　参数草图 · dimension sketch

[倒角 · Chamfer](#41-01) · [特征树 · Feature tree](#41-03) · [布尔运算 · Boolean operation](#16-02) · [倒角 · Bevel](#x16-3a) · [圆角 · Fillet](#x16-3b) · [参数滑块 · Parameter slider](#28-14)

<a id="41-01"></a>

### 倒角 · Chamfer

[84.05　几何与参数 · Parametric design](project-84.md#s05)　·　`41.01`

棱边斜切掉锐角的面。<br>
A flat cut that removes a sharp edge.

![倒角 · Chamfer](figures/41-01.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“几何与参数”这一步，用一个小例子说明倒角。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show chamfer in a small example for parametric design. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出参数草图，标出倒角的依据。原练习是“在概念轮廓图上标出直角和切去一角后形成的斜边”。写出迁移到几何与参数时必须改动的一个假设。

Use [my inputs] to produce this evidence — dimension sketch. Mark an example of chamfer. Compare with the reference exercise “Mark the right angle and the sloping edge after a corner is cut away”. Which assumption changes for parametric design?

**高阶 · Advanced**　请以产品工程师的视角审查[我的参数草图]。按“棱边斜切掉锐角的面”判断倒角是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my dimension sketch] for chamfer. Apply this definition — A flat cut that removes a sharp edge. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　用斜边和圆弧区分倒角与圆角，避免把两种加工意图混淆。

Distinguishing a flat bevel from a radius prevents a mix-up in design intent.

[↑ 84.05](#84-05) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="41-03"></a>

### 特征树 · Feature tree

[84.05　几何与参数 · Parametric design](project-84.md#s05)　·　`41.03`

建模时各步骤的层级记录。<br>
The step-by-step history of model features.

![特征树 · Feature tree](figures/41-03.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“几何与参数”这一步，用一个小例子说明特征树。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show feature tree in a small example for parametric design. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出参数草图，标出特征树的依据。原练习是“改底座后检查特征树有无报错”。写出迁移到几何与参数时必须改动的一个假设。

Use [my inputs] to produce this evidence — dimension sketch. Mark an example of feature tree. Compare with the reference exercise “Check the feature tree for errors after editing the base”. Which assumption changes for parametric design?

**高阶 · Advanced**　请以产品工程师的视角审查[我的参数草图]。按“建模时各步骤的层级记录”判断特征树是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my dimension sketch] for feature tree. Apply this definition — The step-by-step history of model features. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　跳过报错会让后续零件尺寸错乱。

Ignoring errors corrupts downstream part dimensions.

[↑ 84.05](#84-05) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="16-02"></a>

### 布尔运算 · Boolean operation

[84.05　几何与参数 · Parametric design](project-84.md#s05)　·　`16.02`

用几何体相加减生成形状。<br>
Subtract or add solids to form shapes.

![布尔运算 · Boolean operation](figures/16-02.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“几何与参数”这一步，用一个小例子说明布尔运算。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show boolean operation in a small example for parametric design. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出参数草图，标出布尔运算的依据。原练习是“用切割体从外壳上挖出按键凹槽”。写出迁移到几何与参数时必须改动的一个假设。

Use [my inputs] to produce this evidence — dimension sketch. Mark an example of boolean operation. Compare with the reference exercise “Cut button recesses from the shell with a cutter”. Which assumption changes for parametric design?

**高阶 · Advanced**　请以产品工程师的视角审查[我的参数草图]。按“用几何体相加减生成形状”判断布尔运算是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my dimension sketch] for boolean operation. Apply this definition — Subtract or add solids to form shapes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　手工拉顶点做孔洞会产生碎面。

Hand-drawn holes leave messy geometry.

[↑ 84.05](#84-05) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="x16-3a"></a>

### 倒角 · Bevel

[84.05　几何与参数 · Parametric design](project-84.md#s05)　·　`x16-3a`

在棱边上切出斜面过渡。<br>
Chamfered edge transition on sharp corners.

![倒角 · Bevel](figures/x16-3a.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。以几何与参数为例，用两句话对比“倒角 / 圆角”。哪一处体现倒角？

Develop a folding paper bookstand model. Contrast “Bevel / Fillet” in parametric design in two sentences. Point to bevel.

**中阶 · Intermediate**　为几何与参数做一份参数草图。把[我的材料]按“倒角 / 圆角”分列，标出需要同时考虑两者的地方。

Produce this evidence for parametric design — dimension sketch. Sort [my material] under “Bevel / Fillet”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品工程师复核[我的参数草图]。如果把“倒角 / 圆角”混用，哪项判断会变？用一个边界例、一项可观察证据解释倒角的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my dimension sketch]. Which decision changes if “Bevel / Fillet” are confused? Give a borderline case, an observable test for bevel and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　倒角 / 圆角。平切面和连续曲面会形成不同高光。

Bevel / Fillet. A flat cut and a curved edge produce different highlights.

[↑ 84.05](#84-05) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="x16-3b"></a>

### 圆角 · Fillet

[84.05　几何与参数 · Parametric design](project-84.md#s05)　·　`x16-3b`

把直角磨成圆弧过渡。<br>
Rounded corner smoothing.

![圆角 · Fillet](figures/x16-3b.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。以几何与参数为例，用两句话对比“圆角 / 倒角”。哪一处体现圆角？

Develop a folding paper bookstand model. Contrast “Fillet / Bevel” in parametric design in two sentences. Point to fillet.

**中阶 · Intermediate**　为几何与参数做一份参数草图。把[我的材料]按“圆角 / 倒角”分列，标出需要同时考虑两者的地方。

Produce this evidence for parametric design — dimension sketch. Sort [my material] under “Fillet / Bevel”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品工程师复核[我的参数草图]。如果把“圆角 / 倒角”混用，哪项判断会变？用一个边界例、一项可观察证据解释圆角的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my dimension sketch]. Which decision changes if “Fillet / Bevel” are confused? Give a borderline case, an observable test for fillet and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　圆角 / 倒角。平切面和连续曲面会形成不同高光。

Fillet / Bevel. A flat cut and a curved edge produce different highlights.

[↑ 84.05](#84-05) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="28-14"></a>

### 参数滑块 · Parameter slider

[84.05　几何与参数 · Parametric design](project-84.md#s05)　·　`28.14`

交互模型中连续改变数值的控件。<br>
Control that continuously changes a model value.

![参数滑块 · Parameter slider](figures/28-14.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“几何与参数”这一步，用一个小例子说明参数滑块。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show parameter slider in a small example for parametric design. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出参数草图，标出参数滑块的依据。原练习是“拖动滑块观察抛物线开口随a值变化”。写出迁移到几何与参数时必须改动的一个假设。

Use [my inputs] to produce this evidence — dimension sketch. Mark an example of parameter slider. Compare with the reference exercise “Drag the slider to see parabola width change with a”. Which assumption changes for parametric design?

**高阶 · Advanced**　请以产品工程师的视角审查[我的参数草图]。按“交互模型中连续改变数值的控件”判断参数滑块是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my dimension sketch] for parameter slider. Apply this definition — Control that continuously changes a model value. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　固定数值无法展示变量间的动态关系。

Fixed values hide how variables interact dynamically.

[↑ 84.05](#84-05) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="84-06"></a>

## 84.06　装配和剖视 · Assembly

**本节交付 · Deliverable**　装配顺序图 · assembly order

[配合间隙 · Fit clearance](#41-04) · [装配体 · Assembly](#41-05) · [爆炸图 · Exploded view](#x41-2a) · [剖视图 · Section view](#x41-2b) · [爆炸路径 · Exploded path](#16-15)

<a id="41-04"></a>

### 配合间隙 · Fit clearance

[84.06　装配和剖视 · Assembly](project-84.md#s06)　·　`41.04`

两零件之间预留的活动空间。<br>
Intentional space between mating parts.

![配合间隙 · Fit clearance](figures/41-04.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“装配和剖视”这一步，用一个小例子说明配合间隙。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show fit clearance in a small example for assembly. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出装配顺序图，标出配合间隙的依据。原练习是“用虚构尺寸将孔径减去轴径，注明是直径差”。写出迁移到装配和剖视时必须改动的一个假设。

Use [my inputs] to produce this evidence — assembly order. Mark an example of fit clearance. Compare with the reference exercise “Subtract the shaft diameter from the bore diameter in a fictional fit”. Which assumption changes for assembly?

**高阶 · Advanced**　请以产品工程师的视角审查[我的装配顺序图]。按“两零件之间预留的活动空间”判断配合间隙是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my assembly order] for fit clearance. Apply this definition — Intentional space between mating parts. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　名义差值为正时，极限尺寸组合仍可能改变结果，需另查公差。

A positive nominal gap may disappear at size limits. Check tolerances separately.

[↑ 84.06](#84-06) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="41-05"></a>

### 装配体 · Assembly

[84.06　装配和剖视 · Assembly](project-84.md#s06)　·　`41.05`

多个零件组合成的总成模型。<br>
Multiple parts combined into one model.

![装配体 · Assembly](figures/41-05.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“装配和剖视”这一步，用一个小例子说明装配体。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show assembly in a small example for assembly. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出装配顺序图，标出装配体的依据。原练习是“打开装配体做旋转干涉检查”。写出迁移到装配和剖视时必须改动的一个假设。

Use [my inputs] to produce this evidence — assembly order. Mark an example of assembly. Compare with the reference exercise “Open the assembly and run a rotation interference check”. Which assumption changes for assembly?

**高阶 · Advanced**　请以产品工程师的视角审查[我的装配顺序图]。按“多个零件组合成的总成模型”判断装配体是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my assembly order] for assembly. Apply this definition — Multiple parts combined into one model. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　单看零件看不出运动时互相碰撞。

Parts look fine alone but collide during motion.

[↑ 84.06](#84-06) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="x41-2a"></a>

### 爆炸图 · Exploded view

[84.06　装配和剖视 · Assembly](project-84.md#s06)　·　`x41-2a`

把零件分开展示装配关系的视图。<br>
Separated view showing how parts relate.

![爆炸图 · Exploded view](figures/x41-2a.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。以装配和剖视为例，用两句话对比“爆炸图 / 剖视图”。哪一处体现爆炸图？

Develop a folding paper bookstand model. Contrast “Exploded view / Section view” in assembly in two sentences. Point to exploded view.

**中阶 · Intermediate**　为装配和剖视做一份装配顺序图。把[我的材料]按“爆炸图 / 剖视图”分列，标出需要同时考虑两者的地方。

Produce this evidence for assembly — assembly order. Sort [my material] under “Exploded view / Section view”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品工程师复核[我的装配顺序图]。如果把“爆炸图 / 剖视图”混用，哪项判断会变？用一个边界例、一项可观察证据解释爆炸图的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my assembly order]. Which decision changes if “Exploded view / Section view” are confused? Give a borderline case, an observable test for exploded view and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　爆炸图 / 剖视图。装配顺序和内腔轮廓需要不同的观察方式。

Exploded view / Section view. Assembly relationships and cavity geometry require different views.

[↑ 84.06](#84-06) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="x41-2b"></a>

### 剖视图 · Section view

[84.06　装配和剖视 · Assembly](project-84.md#s06)　·　`x41-2b`

假想切开物体以显示内部的图。<br>
A view exposing the interior with an imaginary cut.

![剖视图 · Section view](figures/x41-2b.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。以装配和剖视为例，用两句话对比“剖视图 / 爆炸图”。哪一处体现剖视图？

Develop a folding paper bookstand model. Contrast “Section view / Exploded view” in assembly in two sentences. Point to section view.

**中阶 · Intermediate**　为装配和剖视做一份装配顺序图。把[我的材料]按“剖视图 / 爆炸图”分列，标出需要同时考虑两者的地方。

Produce this evidence for assembly — assembly order. Sort [my material] under “Section view / Exploded view”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品工程师复核[我的装配顺序图]。如果把“剖视图 / 爆炸图”混用，哪项判断会变？用一个边界例、一项可观察证据解释剖视图的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my assembly order]. Which decision changes if “Section view / Exploded view” are confused? Give a borderline case, an observable test for section view and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　剖视图 / 爆炸图。装配顺序和内腔轮廓需要不同的观察方式。

Section view / Exploded view. Assembly relationships and cavity geometry require different views.

[↑ 84.06](#84-06) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="16-15"></a>

### 爆炸路径 · Exploded path

[84.06　装配和剖视 · Assembly](project-84.md#s06)　·　`16.15`

零件分离时沿指定方向移动。<br>
Parts move along set directions.

![爆炸路径 · Exploded path](figures/16-15.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“装配和剖视”这一步，用一个小例子说明爆炸路径。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show exploded path in a small example for assembly. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出装配顺序图，标出爆炸路径的依据。原练习是“为每个零件设置向外散开的偏移”。写出迁移到装配和剖视时必须改动的一个假设。

Use [my inputs] to produce this evidence — assembly order. Mark an example of exploded path. Compare with the reference exercise “Set outward offsets for each part”. Which assumption changes for assembly?

**高阶 · Advanced**　请以产品工程师的视角审查[我的装配顺序图]。按“零件分离时沿指定方向移动”判断爆炸路径是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my assembly order] for exploded path. Apply this definition — Parts move along set directions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　所有零件朝同一方向飞会撞在一起。

Parts flying one way collide together.

[↑ 84.06](#84-06) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="84-07"></a>

## 84.07　尺寸公差 · Tolerances

**本节交付 · Deliverable**　最大最小间隙表 · clearance limits

[公差叠加 · Tolerance stack-up](#t84-02) · [公称尺寸 · Nominal dimension](#x41-1a) · [极限尺寸 · Limit dimensions](#x41-1b) · [测量误差 · Measurement error](#o15-11) · [最小间隙 · Minimum clearance](#o15-28) · [尺寸图 · Dimension drawing](#o15-29)

<a id="t84-02"></a>

### 公差叠加 · Tolerance stack-up

[84.07　尺寸公差 · Tolerances](project-84.md#s07)　·　`T84.02`

多个尺寸偏差共同影响装配。<br>
Combine dimensional variations affecting fit.

![公差叠加 · Tolerance stack-up](figures/px-84-02.png)

偏差 → 再加 → 同向 · 0.2 mm → 0.1 mm → 0.3 mm

**初阶 · Beginner**　开发一款可折叠纸质书架模型。用“偏差 → 再加 → 同向”演示公差叠加，让我指出在哪一步可以看出效果。

Develop a folding paper bookstand model. Show tolerance stack-up with “0.2 mm → 0.1 mm → 0.3 mm”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对尺寸公差，把“偏差 → 再加 → 同向”换成[我的材料]里的例子。保留公差叠加的关键关系，做出最大最小间隙表并标一处可能失败的地方。

For tolerances, adapt “0.2 mm → 0.1 mm → 0.3 mm” to [my material]. Show how tolerance stack-up works in the new case. Produce this evidence — clearance limits. Mark one possible failure.

**高阶 · Advanced**　作为产品工程师，审查[我的最大最小间隙表]中的公差叠加。已知“单件合格仍可能组合不合适”。将槽宽下限与片厚上限组合，检查干涉。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review tolerance stack-up in [my clearance limits]. Use this criterion — Conforming parts can still misfit. Pair minimum slot width with maximum tab thickness. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　单件合格仍可能组合不合适。

Conforming parts can still misfit.

[↑ 84.07](#84-07) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="x41-1a"></a>

### 公称尺寸 · Nominal dimension

[84.07　尺寸公差 · Tolerances](project-84.md#s07)　·　`x41-1a`

图纸用于指代某个尺寸的标称值。<br>
Designated reference size on a drawing.

![公称尺寸 · Nominal dimension](figures/x41-1a.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。以尺寸公差为例，用两句话对比“公称尺寸 / 极限尺寸”。哪一处体现公称尺寸？

Develop a folding paper bookstand model. Contrast “Nominal dimension / Limit dimensions” in tolerances in two sentences. Point to nominal dimension.

**中阶 · Intermediate**　为尺寸公差做一份最大最小间隙表。把[我的材料]按“公称尺寸 / 极限尺寸”分列，标出需要同时考虑两者的地方。

Produce this evidence for tolerances — clearance limits. Sort [my material] under “Nominal dimension / Limit dimensions”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品工程师复核[我的最大最小间隙表]。如果把“公称尺寸 / 极限尺寸”混用，哪项判断会变？用一个边界例、一项可观察证据解释公称尺寸的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my clearance limits]. Which decision changes if “Nominal dimension / Limit dimensions” are confused? Give a borderline case, an observable test for nominal dimension and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　公称尺寸 / 极限尺寸。标称值不能单独说明可接受的变化范围。

Nominal dimension / Limit dimensions. A nominal value alone does not specify allowed variation.

[↑ 84.07](#84-07) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="x41-1b"></a>

### 极限尺寸 · Limit dimensions

[84.07　尺寸公差 · Tolerances](project-84.md#s07)　·　`x41-1b`

允许范围的最大与最小尺寸。<br>
Largest and smallest permitted sizes.

![极限尺寸 · Limit dimensions](figures/x41-1b.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。以尺寸公差为例，用两句话对比“极限尺寸 / 公称尺寸”。哪一处体现极限尺寸？

Develop a folding paper bookstand model. Contrast “Limit dimensions / Nominal dimension” in tolerances in two sentences. Point to limit dimensions.

**中阶 · Intermediate**　为尺寸公差做一份最大最小间隙表。把[我的材料]按“极限尺寸 / 公称尺寸”分列，标出需要同时考虑两者的地方。

Produce this evidence for tolerances — clearance limits. Sort [my material] under “Limit dimensions / Nominal dimension”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品工程师复核[我的最大最小间隙表]。如果把“极限尺寸 / 公称尺寸”混用，哪项判断会变？用一个边界例、一项可观察证据解释极限尺寸的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my clearance limits]. Which decision changes if “Limit dimensions / Nominal dimension” are confused? Give a borderline case, an observable test for limit dimensions and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　极限尺寸 / 公称尺寸。标称值不能单独说明可接受的变化范围。

Limit dimensions / Nominal dimension. A nominal value alone does not specify allowed variation.

[↑ 84.07](#84-07) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="o15-11"></a>

### 测量误差 · Measurement error

[84.07　尺寸公差 · Tolerances](project-84.md#s07)　·　`o15.11`

测得值与参照值之间的差。<br>
Difference between a measured and reference value.

![测量误差 · Measurement error](../05-生意与产品/15-商品文案/figures/15-11.png)

图例练习 · Illustration exercise<br>
原任务 商品是一只标称容量 350 毫升的透明带刻度玻璃杯，面向在家调饮料的人。 没有耐热、刻度精度、洗碗机适用性或销量资料。 参考片段 “倒入果汁时能对照杯身刻度”不等于“精确到每一毫升”。 按以下新条件处理 把读者换成需要严格配比的烘焙新手，哪些词应撤掉？ 逐词核对量杯、精准和刻度三者分别需要的证据。<br>
Original task — A clear glass with volume markings has a nominal capacity of 350 mL. It is for mixing drinks at home. Heat tolerance, measurement accuracy, dishwasher suitability and sales are unverified. Reference — “Watch the juice reach the line” makes a narrower claim than “accurate to a milliliter.” Apply this change — What would you cut for precise baking? Audit the evidence required for measuring cup, precision and markings.

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“尺寸公差”这一步，用一个小例子说明测量误差。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show measurement error in a small example for tolerances. Name a clue I can find in the result.

**中阶 · Intermediate**　把“测得值与参照值之间的差”用在[我的最大最小间隙表]里。给出运用测量误差之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my clearance limits] — Difference between a measured and reference value. Show before and after versions for measurement error. Mark one change and explain how to check it.

**高阶 · Advanced**　请以产品工程师的视角审查[我的最大最小间隙表]。按“测得值与参照值之间的差”判断测量误差是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my clearance limits] for measurement error. Apply this definition — Difference between a measured and reference value. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 严格配比关心允许误差。外观照片只能证明存在刻度，宣称精度还需对应的测量证据。

In the illustrated case — Precise ratios depend on tolerance. A photo shows markings. Accuracy requires measurement evidence.

[↑ 84.07](#84-07) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="o15-28"></a>

### 最小间隙 · Minimum clearance

[84.07　尺寸公差 · Tolerances](project-84.md#s07)　·　`o15.28`

在给定条件下可保证的最小剩余空间。<br>
Smallest remaining gap under stated assumptions.

![最小间隙 · Minimum clearance](../05-生意与产品/15-商品文案/figures/15-28.png)

图例练习 · Illustration exercise<br>
写收纳盒详情。内宽30厘米，制造公差正负0.3厘米，外宽32厘米， 图示摆了一本宽29厘米的册子。算示例剩余宽度。用最小内宽减册宽， 区分总余量和居中单边值。<br>
Write copy for a storage box. Inside width 30 cm with a manufacturing tolerance of ±0.3 cm. Outside width 32 cm. Photo shows a 29 cm wide booklet. Calculate spare width. Subtract booklet width from minimum inside width and halve only if centered.

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“尺寸公差”这一步，用一个小例子说明最小间隙。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show minimum clearance in a small example for tolerances. Name a clue I can find in the result.

**中阶 · Intermediate**　把“在给定条件下可保证的最小剩余空间”用在[我的最大最小间隙表]里。给出运用最小间隙之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my clearance limits] — Smallest remaining gap under stated assumptions. Show before and after versions for minimum clearance. Mark one change and explain how to check it.

**高阶 · Advanced**　请以产品工程师的视角审查[我的最大最小间隙表]。按“在给定条件下可保证的最小剩余空间”判断最小间隙是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my clearance limits] for minimum clearance. Apply this definition — Smallest remaining gap under stated assumptions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 总空隙不能当每侧空隙。

In the illustrated case — Total clearance cannot be assigned to each side.

[↑ 84.07](#84-07) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="o15-29"></a>

### 尺寸图 · Dimension drawing

[84.07　尺寸公差 · Tolerances](project-84.md#s07)　·　`o15.29`

用标线说明测量起点和终点的图。<br>
A drawing indicating measurement endpoints.

![尺寸图 · Dimension drawing](../05-生意与产品/15-商品文案/figures/15-29.png)

图例练习 · Illustration exercise<br>
写收纳盒详情。内宽30厘米，制造公差正负0.3厘米，外宽32厘米， 图示摆了一本宽29厘米的册子。规划尺寸示意图。分别用箭头指到内壁和外壁， 标单位。<br>
Write copy for a storage box. Inside width 30 cm with a manufacturing tolerance of ±0.3 cm. Outside width 32 cm. Photo shows a 29 cm wide booklet. Plan a dimension drawing. Point arrows to inner and outer surfaces and label units.

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“尺寸公差”这一步，用一个小例子说明尺寸图。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show dimension drawing in a small example for tolerances. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用标线说明测量起点和终点的图”用在[我的最大最小间隙表]里。给出运用尺寸图之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my clearance limits] — A drawing indicating measurement endpoints. Show before and after versions for dimension drawing. Mark one change and explain how to check it.

**高阶 · Advanced**　请以产品工程师的视角审查[我的最大最小间隙表]。按“用标线说明测量起点和终点的图”判断尺寸图是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my clearance limits] for dimension drawing. Apply this definition — A drawing indicating measurement endpoints. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 相近数值很容易被读反。

In the illustrated case — Similar numbers are easy to swap.

[↑ 84.07](#84-07) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="84-08"></a>

## 84.08　材料与替换 · Materials

**本节交付 · Deliverable**　纸厚替换试片 · material trials

[材料牌号 · Material grade](#41-06) · [小样 · Material sample](#43-10) · [功能单位 · Functional unit](#59-07) · [可回收物 · Recyclable waste](#59-08)

<a id="41-06"></a>

### 材料牌号 · Material grade

[84.08　材料与替换 · Materials](project-84.md#s08)　·　`41.06`

标识成分与性能的材料代码。<br>
Code identifying composition and properties.

![材料牌号 · Material grade](figures/41-06.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“材料与替换”这一步，用一个小例子说明材料牌号。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show material grade in a small example for materials. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出纸厚替换试片，标出材料牌号的依据。原练习是“按牌号查屈服强度和单价”。写出迁移到材料与替换时必须改动的一个假设。

Use [my inputs] to produce this evidence — material trials. Mark an example of material grade. Compare with the reference exercise “Look up yield strength and price by material grade”. Which assumption changes for materials?

**高阶 · Advanced**　请以产品工程师的视角审查[我的纸厚替换试片]。按“标识成分与性能的材料代码”判断材料牌号是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my material trials] for material grade. Apply this definition — Code identifying composition and properties. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看名称会选错强度等级。

Choosing by name alone picks the wrong strength class.

[↑ 84.08](#84-08) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="43-10"></a>

### 小样 · Material sample

[84.08　材料与替换 · Materials](project-84.md#s08)　·　`43.10`

用于比较颜色纹理和质感的材料小块。<br>
A small piece used to compare color texture and feel.

![小样 · Material sample](figures/43-10.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“材料与替换”这一步，用一个小例子说明小样。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show material sample in a small example for materials. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出纸厚替换试片，标出小样的依据。原练习是“把候选瓷砖放在自然光和室内灯下各看一次”。写出迁移到材料与替换时必须改动的一个假设。

Use [my inputs] to produce this evidence — material trials. Mark an example of material sample. Compare with the reference exercise “View candidate tiles once in daylight and once under indoor light”. Which assumption changes for materials?

**高阶 · Advanced**　请以产品工程师的视角审查[我的纸厚替换试片]。按“用于比较颜色纹理和质感的材料小块”判断小样是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my material trials] for material sample. Apply this definition — A small piece used to compare color texture and feel. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只在展厅灯光下选择回家后会发现色差。

Choosing only under showroom lights reveals color differences at home.

[↑ 84.08](#84-08) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="59-07"></a>

### 功能单位 · Functional unit

[84.08　材料与替换 · Materials](project-84.md#s08)　·　`59.07`

生命周期评估中衡量产品服务的基准量。<br>
The reference quantity used to compare products in LCA.

![功能单位 · Functional unit](figures/59-07.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“材料与替换”这一步，用一个小例子说明功能单位。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show functional unit in a small example for materials. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出纸厚替换试片，标出功能单位的依据。原练习是“把两款包装的功能单位统一为承载一升饮料”。写出迁移到材料与替换时必须改动的一个假设。

Use [my inputs] to produce this evidence — material trials. Mark an example of functional unit. Compare with the reference exercise “Set both packaging options to the function of holding one litre of drink”. Which assumption changes for materials?

**高阶 · Advanced**　请以产品工程师的视角审查[我的纸厚替换试片]。按“生命周期评估中衡量产品服务的基准量”判断功能单位是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my material trials] for functional unit. Apply this definition — The reference quantity used to compare products in LCA. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　功能单位不一致会让材料重量差异被误读为环境影响差异。

Mismatched functional units turn weight differences into false impact claims.

[↑ 84.08](#84-08) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="59-08"></a>

### 可回收物 · Recyclable waste

[84.08　材料与替换 · Materials](project-84.md#s08)　·　`59.08`

经分拣后可进入再生流程的材料类别。<br>
Materials that can enter recycling streams after sorting.

![可回收物 · Recyclable waste](figures/59-08.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“材料与替换”这一步，用一个小例子说明可回收物。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show recyclable waste in a small example for materials. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出纸厚替换试片，标出可回收物的依据。原练习是“对照当地公开分类指南，把各材料的接收条件列成表”。写出迁移到材料与替换时必须改动的一个假设。

Use [my inputs] to produce this evidence — material trials. Mark an example of recyclable waste. Compare with the reference exercise “Use local guidance to list acceptance conditions for each material”. Which assumption changes for materials?

**高阶 · Advanced**　请以产品工程师的视角审查[我的纸厚替换试片]。按“经分拣后可进入再生流程的材料类别”判断可回收物是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my material trials] for recyclable waste. Apply this definition — Materials that can enter recycling streams after sorting. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　混入污染物的回收料会被降级处理甚至退回填埋。

Contaminated recyclables get downgraded or sent back to landfill.

[↑ 84.08](#84-08) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="84-09"></a>

## 84.09　物料与报价 · Sourcing and costs

**本节交付 · Deliverable**　物料与单价表 · parts and prices

[物料清单 · Bill of materials](#41-14) · [采购规格书 · Purchase specification](#x36-1a) · [询价单 · Request for quotation](#x36-1b) · [到岸成本 · Landed cost](#36-03) · [交货承诺 · Delivery commitment](#36-04) · [双源策略 · Dual sourcing](#36-11)

<a id="41-14"></a>

### 物料清单 · Bill of materials

[84.09　物料与报价 · Sourcing and costs](project-84.md#s09)　·　`41.14`

列出所有零件数量的清单。<br>
List of all parts with quantities.

![物料清单 · Bill of materials](figures/41-14.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“物料与报价”这一步，用一个小例子说明物料清单。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show bill of materials in a small example for sourcing and costs. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出物料与单价表，标出物料清单的依据。原练习是“更新清单后核对版本号”。写出迁移到物料与报价时必须改动的一个假设。

Use [my inputs] to produce this evidence — parts and prices. Mark an example of bill of materials. Compare with the reference exercise “Verify the version number after updating the list”. Which assumption changes for sourcing and costs?

**高阶 · Advanced**　请以产品工程师的视角审查[我的物料与单价表]。按“列出所有零件数量的清单”判断物料清单是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my parts and prices] for bill of materials. Apply this definition — List of all parts with quantities. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　旧清单会漏买新增零件。

An old list omits newly added parts.

[↑ 84.09](#84-09) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="x36-1a"></a>

### 采购规格书 · Purchase specification

[84.09　物料与报价 · Sourcing and costs](project-84.md#s09)　·　`x36-1a`

买家定好买什么的标准。<br>
Buyer's standard defining what to buy.

![采购规格书 · Purchase specification](figures/x36-1a.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。以物料与报价为例，用两句话对比“采购规格书 / 询价单”。哪一处体现采购规格书？

Develop a folding paper bookstand model. Contrast “Purchase specification / Request for quotation” in sourcing and costs in two sentences. Point to purchase specification.

**中阶 · Intermediate**　为物料与报价做一份物料与单价表。把[我的材料]按“采购规格书 / 询价单”分列，标出需要同时考虑两者的地方。

Produce this evidence for sourcing and costs — parts and prices. Sort [my material] under “Purchase specification / Request for quotation”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品工程师复核[我的物料与单价表]。如果把“采购规格书 / 询价单”混用，哪项判断会变？用一个边界例、一项可观察证据解释采购规格书的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my parts and prices]. Which decision changes if “Purchase specification / Request for quotation” are confused? Give a borderline case, an observable test for purchase specification and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　采购规格书 / 询价单。把同一份规格附给各供应商能提高报价可比性。

Purchase specification / Request for quotation. Sharing a common specification improves quote comparability.

[↑ 84.09](#84-09) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="x36-1b"></a>

### 询价单 · Request for quotation

[84.09　物料与报价 · Sourcing and costs](project-84.md#s09)　·　`x36-1b`

发给供应商问价的文件。<br>
Document sent to suppliers asking for prices.

![询价单 · Request for quotation](figures/x36-1b.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。以物料与报价为例，用两句话对比“询价单 / 采购规格书”。哪一处体现询价单？

Develop a folding paper bookstand model. Contrast “Request for quotation / Purchase specification” in sourcing and costs in two sentences. Point to request for quotation.

**中阶 · Intermediate**　为物料与报价做一份物料与单价表。把[我的材料]按“询价单 / 采购规格书”分列，标出需要同时考虑两者的地方。

Produce this evidence for sourcing and costs — parts and prices. Sort [my material] under “Request for quotation / Purchase specification”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品工程师复核[我的物料与单价表]。如果把“询价单 / 采购规格书”混用，哪项判断会变？用一个边界例、一项可观察证据解释询价单的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my parts and prices]. Which decision changes if “Request for quotation / Purchase specification” are confused? Give a borderline case, an observable test for request for quotation and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　询价单 / 采购规格书。把同一份规格附给各供应商能提高报价可比性。

Request for quotation / Purchase specification. Sharing a common specification improves quote comparability.

[↑ 84.09](#84-09) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="36-03"></a>

### 到岸成本 · Landed cost

[84.09　物料与报价 · Sourcing and costs](project-84.md#s09)　·　`36.03`

含运费关税税费的总取得成本。<br>
Total acquisition cost including freight, duties and taxes.

![到岸成本 · Landed cost](figures/36-03.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“物料与报价”这一步，用一个小例子说明到岸成本。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show landed cost in a small example for sourcing and costs. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出物料与单价表，标出到岸成本的依据。原练习是“把海运费关税港杂费加进单价再比较”。写出迁移到物料与报价时必须改动的一个假设。

Use [my inputs] to produce this evidence — parts and prices. Mark an example of landed cost. Compare with the reference exercise “Add ocean freight, duties and port charges before comparing unit prices”. Which assumption changes for sourcing and costs?

**高阶 · Advanced**　请以产品工程师的视角审查[我的物料与单价表]。按“含运费关税税费的总取得成本”判断到岸成本是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my parts and prices] for landed cost. Apply this definition — Total acquisition cost including freight, duties and taxes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看出厂价会低估真实成本。

Comparing ex-works prices alone underestimates true cost.

[↑ 84.09](#84-09) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="36-04"></a>

### 交货承诺 · Delivery commitment

[84.09　物料与报价 · Sourcing and costs](project-84.md#s09)　·　`36.04`

双方约定的交付日期、地点与判定节点。<br>
The agreed delivery date, place and event that counts as delivery.

![交货承诺 · Delivery commitment](figures/36-04.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“物料与报价”这一步，用一个小例子说明交货承诺。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show delivery commitment in a small example for sourcing and costs. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出物料与单价表，标出交货承诺的依据。原练习是“对照承诺到货日和预计到货日，标记超期项”。写出迁移到物料与报价时必须改动的一个假设。

Use [my inputs] to produce this evidence — parts and prices. Mark an example of delivery commitment. Compare with the reference exercise “Flag projected arrivals later than the promised arrival date”. Which assumption changes for sourcing and costs?

**高阶 · Advanced**　请以产品工程师的视角审查[我的物料与单价表]。按“双方约定的交付日期、地点与判定节点”判断交货承诺是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my parts and prices] for delivery commitment. Apply this definition — The agreed delivery date, place and event that counts as delivery. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　口头交期没有凭证难追责。

An unwritten delivery promise is hard to enforce.

[↑ 84.09](#84-09) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="36-11"></a>

### 双源策略 · Dual sourcing

[84.09　物料与报价 · Sourcing and costs](project-84.md#s09)　·　`36.11`

同时保留两家合格供应商的安排。<br>
Keeping two qualified suppliers active at once.

![双源策略 · Dual sourcing](figures/36-11.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“物料与报价”这一步，用一个小例子说明双源策略。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show dual sourcing in a small example for sourcing and costs. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出物料与单价表，标出双源策略的依据。原练习是“为主料指定一家备用供应商并做小批量试产”。写出迁移到物料与报价时必须改动的一个假设。

Use [my inputs] to produce this evidence — parts and prices. Mark an example of dual sourcing. Compare with the reference exercise “Name a backup supplier for key material and run a small trial”. Which assumption changes for sourcing and costs?

**高阶 · Advanced**　请以产品工程师的视角审查[我的物料与单价表]。按“同时保留两家合格供应商的安排”判断双源策略是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my parts and prices] for dual sourcing. Apply this definition — Keeping two qualified suppliers active at once. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　单一来源断供会让产线全停。

Single sourcing halts production when supply breaks.

[↑ 84.09](#84-09) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="84-10"></a>

## 84.10　可制造性 · Manufacturability

**本节交付 · Deliverable**　瓶颈工序图 · process map

[可制造性 · Manufacturability](#42-01) · [工艺路线 · Process routing](#42-02) · [瓶颈工序 · Bottleneck operation](#42-03) · [价值流图 · Value stream map](#42-04) · [节拍时间 · Takt time](#x42-3a) · [周期时间 · Cycle time](#x42-3b)

<a id="42-01"></a>

### 可制造性 · Manufacturability

[84.10　可制造性 · Manufacturability](project-84.md#s10)　·　`42.01`

设计阶段核对零件能否用现有工艺做出。<br>
Check at design stage whether parts can be made with current processes.

![可制造性 · Manufacturability](figures/42-01.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“可制造性”这一步，用一个小例子说明可制造性。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show manufacturability in a small example for manufacturability. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出瓶颈工序图，标出可制造性的依据。原练习是“对照图纸公差与刀具能力逐项打分”。写出迁移到可制造性时必须改动的一个假设。

Use [my inputs] to produce this evidence — process map. Mark an example of manufacturability. Compare with the reference exercise “Score each drawing tolerance against tool capability”. Which assumption changes for manufacturability?

**高阶 · Advanced**　请以产品工程师的视角审查[我的瓶颈工序图]。按“设计阶段核对零件能否用现有工艺做出”判断可制造性是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my process map] for manufacturability. Apply this definition — Check at design stage whether parts can be made with current processes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　忽略装配间隙会在量产时批量报废。

Ignoring assembly clearances causes mass scrap in production.

[↑ 84.10](#84-10) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="42-02"></a>

### 工艺路线 · Process routing

[84.10　可制造性 · Manufacturability](project-84.md#s10)　·　`42.02`

产品依次经过哪些工序的规定。<br>
The ordered sequence of operations for a product.

![工艺路线 · Process routing](figures/42-02.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“可制造性”这一步，用一个小例子说明工艺路线。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show process routing in a small example for manufacturability. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出瓶颈工序图，标出工艺路线的依据。原练习是“在示例路线卡上给每一步关联工序号和责任工位”。写出迁移到可制造性时必须改动的一个假设。

Use [my inputs] to produce this evidence — process map. Mark an example of process routing. Compare with the reference exercise “Link each step on a sample routing card to an operation ID and station”. Which assumption changes for manufacturability?

**高阶 · Advanced**　请以产品工程师的视角审查[我的瓶颈工序图]。按“产品依次经过哪些工序的规定”判断工艺路线是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my process map] for process routing. Apply this definition — The ordered sequence of operations for a product. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　工序颠倒会让已精磨面被夹伤。

Reversing operations damages already ground surfaces.

[↑ 84.10](#84-10) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="42-03"></a>

### 瓶颈工序 · Bottleneck operation

[84.10　可制造性 · Manufacturability](project-84.md#s10)　·　`42.03`

限制整体产出的环节。<br>
The step limiting overall throughput.

![瓶颈工序 · Bottleneck operation](figures/42-03.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“可制造性”这一步，用一个小例子说明瓶颈工序。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show bottleneck operation in a small example for manufacturability. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出瓶颈工序图，标出瓶颈工序的依据。原练习是“在单机串联且无停机的例子中比较各站每件用时”。写出迁移到可制造性时必须改动的一个假设。

Use [my inputs] to produce this evidence — process map. Mark an example of bottleneck operation. Compare with the reference exercise “Compare time per item on a serial line with one machine per step and no downtime”. Which assumption changes for manufacturability?

**高阶 · Advanced**　请以产品工程师的视角审查[我的瓶颈工序图]。按“限制整体产出的环节”判断瓶颈工序是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my process map] for bottleneck operation. Apply this definition — The step limiting overall throughput. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　按平均产能排产会在瓶颈处堆积在制品。

Scheduling by average capacity builds WIP at the bottleneck.

[↑ 84.10](#84-10) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="42-04"></a>

### 价值流图 · Value stream map

[84.10　可制造性 · Manufacturability](project-84.md#s10)　·　`42.04`

同时呈现物料、信息流转和等待的流程图。<br>
Map showing material, information and waits across a process.

![价值流图 · Value stream map](figures/42-04.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“可制造性”这一步，用一个小例子说明价值流图。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show value stream map in a small example for manufacturability. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出瓶颈工序图，标出价值流图的依据。原练习是“在图中分别标出处理时间和等候时间”。写出迁移到可制造性时必须改动的一个假设。

Use [my inputs] to produce this evidence — process map. Mark an example of value stream map. Compare with the reference exercise “Mark processing and waiting times separately”. Which assumption changes for manufacturability?

**高阶 · Advanced**　请以产品工程师的视角审查[我的瓶颈工序图]。按“同时呈现物料、信息流转和等待的流程图”判断价值流图是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my process map] for value stream map. Apply this definition — Map showing material, information and waits across a process. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　长距离搬运增加磕碰和等待浪费。

Long transport adds handling damage and waiting waste.

[↑ 84.10](#84-10) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="x42-3a"></a>

### 节拍时间 · Takt time

[84.10　可制造性 · Manufacturability](project-84.md#s10)　·　`x42-3a`

按需求计算的每件可用生产时间。<br>
Available production time per unit of demand.

![节拍时间 · Takt time](figures/x42-3a.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。以可制造性为例，用两句话对比“节拍时间 / 周期时间”。哪一处体现节拍时间？

Develop a folding paper bookstand model. Contrast “Takt time / Cycle time” in manufacturability in two sentences. Point to takt time.

**中阶 · Intermediate**　为可制造性做一份瓶颈工序图。把[我的材料]按“节拍时间 / 周期时间”分列，标出需要同时考虑两者的地方。

Produce this evidence for manufacturability — process map. Sort [my material] under “Takt time / Cycle time”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品工程师复核[我的瓶颈工序图]。如果把“节拍时间 / 周期时间”混用，哪项判断会变？用一个边界例、一项可观察证据解释节拍时间的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my process map]. Which decision changes if “Takt time / Cycle time” are confused? Give a borderline case, an observable test for takt time and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　节拍时间 / 周期时间。区分需求与实测速度，才能看出产能差距。

Takt time / Cycle time. Comparing required and observed pace reveals a capacity gap.

[↑ 84.10](#84-10) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="x42-3b"></a>

### 周期时间 · Cycle time

[84.10　可制造性 · Manufacturability](project-84.md#s10)　·　`x42-3b`

某个环节实际完成一轮所用时间。<br>
Observed time per cycle at a process step.

![周期时间 · Cycle time](figures/x42-3b.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。以可制造性为例，用两句话对比“周期时间 / 节拍时间”。哪一处体现周期时间？

Develop a folding paper bookstand model. Contrast “Cycle time / Takt time” in manufacturability in two sentences. Point to cycle time.

**中阶 · Intermediate**　为可制造性做一份瓶颈工序图。把[我的材料]按“周期时间 / 节拍时间”分列，标出需要同时考虑两者的地方。

Produce this evidence for manufacturability — process map. Sort [my material] under “Cycle time / Takt time”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品工程师复核[我的瓶颈工序图]。如果把“周期时间 / 节拍时间”混用，哪项判断会变？用一个边界例、一项可观察证据解释周期时间的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my process map]. Which decision changes if “Cycle time / Takt time” are confused? Give a borderline case, an observable test for cycle time and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　周期时间 / 节拍时间。区分需求与实测速度，才能看出产能差距。

Cycle time / Takt time. Comparing required and observed pace reveals a capacity gap.

[↑ 84.10](#84-10) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="84-11"></a>

## 84.11　失效和验证 · Failure analysis

**本节交付 · Deliverable**　失稳情形记录 · failure cases

[失效模式 · Failure mode](#41-13) · [失效模式与影响分析 · Failure mode and effects analysis (FMEA)](#42-09) · [临时遏制措施 · Interim containment](#42-10) · [事前失败分析 · Premortem](#23-10)

<a id="41-13"></a>

### 失效模式 · Failure mode

[84.11　失效和验证 · Failure analysis](project-84.md#s11)　·　`41.13`

样机损坏的具体表现方式。<br>
Specific way a prototype fails.

![失效模式 · Failure mode](figures/41-13.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“失效和验证”这一步，用一个小例子说明失效模式。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show failure mode in a small example for failure analysis. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出失稳情形记录，标出失效模式的依据。原练习是“记录断裂位置并拍照存档”。写出迁移到失效和验证时必须改动的一个假设。

Use [my inputs] to produce this evidence — failure cases. Mark an example of failure mode. Compare with the reference exercise “Record the fracture location with photos”. Which assumption changes for failure analysis?

**高阶 · Advanced**　请以产品工程师的视角审查[我的失稳情形记录]。按“样机损坏的具体表现方式”判断失效模式是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my failure cases] for failure mode. Apply this definition — Specific way a prototype fails. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　不记录就无法判断改版是否有效。

Without records you cannot judge if the redesign worked.

[↑ 84.11](#84-11) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="42-09"></a>

### 失效模式与影响分析 · Failure mode and effects analysis (FMEA)

[84.11　失效和验证 · Failure analysis](project-84.md#s11)　·　`42.09`

系统列出可能出错点及其后果和对策。<br>
Systematically list possible errors their consequences and countermeasures.

![失效模式与影响分析 · Failure mode and effects analysis (FMEA)](figures/42-09.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“失效和验证”这一步，用一个小例子说明失效模式与影响分析。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show failure mode and effects analysis (FMEA) in a small example for failure analysis. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出失稳情形记录，标出失效模式与影响分析的依据。原练习是“对每个工序填FMEA表评严重度频度探测度”。写出迁移到失效和验证时必须改动的一个假设。

Use [my inputs] to produce this evidence — failure cases. Mark an example of failure mode and effects analysis (FMEA). Compare with the reference exercise “Fill FMEA sheet per operation rating severity occurrence detection”. Which assumption changes for failure analysis?

**高阶 · Advanced**　请以产品工程师的视角审查[我的失稳情形记录]。按“系统列出可能出错点及其后果和对策”判断失效模式与影响分析是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my failure cases] for failure mode and effects analysis (FMEA). Apply this definition — Systematically list possible errors their consequences and countermeasures. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　低探测度的隐患会在客户手中才暴露。

Low detectability risks surface only at customer site.

[↑ 84.11](#84-11) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="42-10"></a>

### 临时遏制措施 · Interim containment

[84.11　失效和验证 · Failure analysis](project-84.md#s11)　·　`42.10`

根因尚未消除前临时阻止问题扩散的安排。<br>
A temporary step to limit spread while the cause remains open.

![临时遏制措施 · Interim containment](figures/42-10.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“失效和验证”这一步，用一个小例子说明临时遏制措施。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show interim containment in a small example for failure analysis. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出失稳情形记录，标出临时遏制措施的依据。原练习是“把临时隔离、根因验证和长期纠正分成三个节点”。写出迁移到失效和验证时必须改动的一个假设。

Use [my inputs] to produce this evidence — failure cases. Mark an example of interim containment. Compare with the reference exercise “Separate temporary isolation, cause verification and permanent correction”. Which assumption changes for failure analysis?

**高阶 · Advanced**　请以产品工程师的视角审查[我的失稳情形记录]。按“根因尚未消除前临时阻止问题扩散的安排”判断临时遏制措施是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my failure cases] for interim containment. Apply this definition — A temporary step to limit spread while the cause remains open. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只换料不查根因会让同一缺陷反复出现。

Replacing material without root cause lets same defect recur.

[↑ 84.11](#84-11) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="23-10"></a>

### 事前失败分析 · Premortem

[84.11　失效和验证 · Failure analysis](project-84.md#s11)　·　`23.10`

假设计划已经失败，反推可能的原因。<br>
Imagining that a plan has failed to identify plausible causes.

![事前失败分析 · Premortem](figures/23-10.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“失效和验证”这一步，用一个小例子说明事前失败分析。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show premortem in a small example for failure analysis. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出失稳情形记录，标出事前失败分析的依据。原练习是“对每个失败原因列出一个预警信号和备选做法”。写出迁移到失效和验证时必须改动的一个假设。

Use [my inputs] to produce this evidence — failure cases. Mark an example of premortem. Compare with the reference exercise “Pair each possible cause with a warning sign and a fallback”. Which assumption changes for failure analysis?

**高阶 · Advanced**　请以产品工程师的视角审查[我的失稳情形记录]。按“假设计划已经失败，反推可能的原因”判断事前失败分析是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my failure cases] for premortem. Apply this definition — Imagining that a plan has failed to identify plausible causes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　提前约定信号可以在损失扩大前重新评估。

Early warning signs make timely review possible.

[↑ 84.11](#84-11) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="84-12"></a>

## 84.12　测量与样本 · Metrology

**本节交付 · Deliverable**　重复量测表 · repeat readings

[样本量 · Sample size](#42-06) · [测量重复性 · Measurement repeatability](#42-07) · [控制界限 · Control limits](#42-08) · [准确度 · Accuracy](#x42-1a) · [精密度 · Precision](#x42-1b)

<a id="42-06"></a>

### 样本量 · Sample size

[84.12　测量与样本 · Metrology](project-84.md#s12)　·　`42.06`

从批次中实际抽出检查的件数。<br>
Number of units sampled from the lot.

![样本量 · Sample size](figures/42-06.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“测量与样本”这一步，用一个小例子说明样本量。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show sample size in a small example for metrology. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出重复量测表，标出样本量的依据。原练习是“对比计划和记录中的抽样件数，标记差额”。写出迁移到测量与样本时必须改动的一个假设。

Use [my inputs] to produce this evidence — repeat readings. Mark an example of sample size. Compare with the reference exercise “Compare planned and recorded sample counts and flag gaps”. Which assumption changes for metrology?

**高阶 · Advanced**　请以产品工程师的视角审查[我的重复量测表]。按“从批次中实际抽出检查的件数”判断样本量是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my repeat readings] for sample size. Apply this definition — Number of units sampled from the lot. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　缺少抽样数量就无法判断检验记录是否符合既定计划。

Sample counts show whether the inspection followed the stated plan.

[↑ 84.12](#84-12) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="42-07"></a>

### 测量重复性 · Measurement repeatability

[84.12　测量与样本 · Metrology](project-84.md#s12)　·　`42.07`

在相同条件下反复测同一件时读数的接近程度。<br>
Closeness of repeated measurements of one item under the same conditions.

![测量重复性 · Measurement repeatability](figures/42-07.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“测量与样本”这一步，用一个小例子说明测量重复性。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show measurement repeatability in a small example for metrology. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出重复量测表，标出测量重复性的依据。原练习是“比较同一人用同一量具重复测量的三次读数”。写出迁移到测量与样本时必须改动的一个假设。

Use [my inputs] to produce this evidence — repeat readings. Mark an example of measurement repeatability. Compare with the reference exercise “Compare three repeated readings by one person using one gauge”. Which assumption changes for metrology?

**高阶 · Advanced**　请以产品工程师的视角审查[我的重复量测表]。按“在相同条件下反复测同一件时读数的接近程度”判断测量重复性是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my repeat readings] for measurement repeatability. Apply this definition — Closeness of repeated measurements of one item under the same conditions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　重复性好仍可能存在系统偏差，需要另与参考值比对。

A repeatable gauge may still be biased. Compare against a separate reference.

[↑ 84.12](#84-12) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="42-08"></a>

### 控制界限 · Control limits

[84.12　测量与样本 · Metrology](project-84.md#s12)　·　`42.08`

依据过程数据估计的正常波动边界。<br>
Bounds estimated from process data to describe routine variation.

![控制界限 · Control limits](figures/42-08.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“测量与样本”这一步，用一个小例子说明控制界限。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show control limits in a small example for metrology. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出重复量测表，标出控制界限的依据。原练习是“在时间图中标出给定的上下控制限和越界点”。写出迁移到测量与样本时必须改动的一个假设。

Use [my inputs] to produce this evidence — repeat readings. Mark an example of control limits. Compare with the reference exercise “Mark supplied control limits and outlying points on a time plot”. Which assumption changes for metrology?

**高阶 · Advanced**　请以产品工程师的视角审查[我的重复量测表]。按“依据过程数据估计的正常波动边界”判断控制界限是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my repeat readings] for control limits. Apply this definition — Bounds estimated from process data to describe routine variation. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　控制限反映过程表现，不能拿来替代客户的规格限。

Control limits describe process behavior. They do not replace customer specifications.

[↑ 84.12](#84-12) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="x42-1a"></a>

### 准确度 · Accuracy

[84.12　测量与样本 · Metrology](project-84.md#s12)　·　`x42-1a`

结果与参考值接近的程度。<br>
Closeness to a reference value.

![准确度 · Accuracy](figures/x42-1a.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。以测量与样本为例，用两句话对比“准确度 / 精密度”。哪一处体现准确度？

Develop a folding paper bookstand model. Contrast “Accuracy / Precision” in metrology in two sentences. Point to accuracy.

**中阶 · Intermediate**　为测量与样本做一份重复量测表。把[我的材料]按“准确度 / 精密度”分列，标出需要同时考虑两者的地方。

Produce this evidence for metrology — repeat readings. Sort [my material] under “Accuracy / Precision”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品工程师复核[我的重复量测表]。如果把“准确度 / 精密度”混用，哪项判断会变？用一个边界例、一项可观察证据解释准确度的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my repeat readings]. Which decision changes if “Accuracy / Precision” are confused? Give a borderline case, an observable test for accuracy and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　准确度 / 精密度。读数可以非常一致却同时偏离参考值。

Accuracy / Precision. Readings can agree closely while missing the reference.

[↑ 84.12](#84-12) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="x42-1b"></a>

### 精密度 · Precision

[84.12　测量与样本 · Metrology](project-84.md#s12)　·　`x42-1b`

多次结果相互接近的程度。<br>
Closeness of repeated results to each other.

![精密度 · Precision](figures/x42-1b.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。以测量与样本为例，用两句话对比“精密度 / 准确度”。哪一处体现精密度？

Develop a folding paper bookstand model. Contrast “Precision / Accuracy” in metrology in two sentences. Point to precision.

**中阶 · Intermediate**　为测量与样本做一份重复量测表。把[我的材料]按“精密度 / 准确度”分列，标出需要同时考虑两者的地方。

Produce this evidence for metrology — repeat readings. Sort [my material] under “Precision / Accuracy”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品工程师复核[我的重复量测表]。如果把“精密度 / 准确度”混用，哪项判断会变？用一个边界例、一项可观察证据解释精密度的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my repeat readings]. Which decision changes if “Precision / Accuracy” are confused? Give a borderline case, an observable test for precision and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　精密度 / 准确度。读数可以非常一致却同时偏离参考值。

Precision / Accuracy. Readings can agree closely while missing the reference.

[↑ 84.12](#84-12) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="84-13"></a>

## 84.13　工装和首件 · Setup and first article

**本节交付 · Deliverable**　首件照片和尺寸 · first article report

[首件检验 · First article inspection](#42-05) · [资质核查 · Qualification check](#36-02) · [采购订单 · Purchase order](#x36-4a) · [交货计划 · Delivery schedule](#x36-4b)

<a id="42-05"></a>

### 首件检验 · First article inspection

[84.13　工装和首件 · Setup and first article](project-84.md#s13)　·　`42.05`

按要求核对首件样品的特性并留下记录。<br>
A documented check of initial sample characteristics against specified requirements.

![首件检验 · First article inspection](figures/42-05.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“工装和首件”这一步，用一个小例子说明首件检验。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show first article inspection in a small example for setup and first article. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出首件照片和尺寸，标出首件检验的依据。原练习是“把图纸要求和首件实测值对应，标明待复核项”。写出迁移到工装和首件时必须改动的一个假设。

Use [my inputs] to produce this evidence — first article report. Mark an example of first article inspection. Compare with the reference exercise “Match drawing requirements to first article results and flag items for review”. Which assumption changes for setup and first article?

**高阶 · Advanced**　请以产品工程师的视角审查[我的首件照片和尺寸]。按“按要求核对首件样品的特性并留下记录”判断首件检验是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my first article report] for first article inspection. Apply this definition — A documented check of initial sample characteristics against specified requirements. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　首件能较早暴露设定错误，但不能代替批次检验。

An initial check can expose setup errors early but cannot replace lot checks.

[↑ 84.13](#84-13) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="36-02"></a>

### 资质核查 · Qualification check

[84.13　工装和首件 · Setup and first article](project-84.md#s13)　·　`36.02`

确认供应商证照保险与质量体系有效。<br>
Verify that supplier licenses, insurance and quality systems are current.

![资质核查 · Qualification check](figures/36-02.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“工装和首件”这一步，用一个小例子说明资质核查。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show qualification check in a small example for setup and first article. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出首件照片和尺寸，标出资质核查的依据。原练习是“按采购要求核对证照有效期和适用范围，隐去个人资料”。写出迁移到工装和首件时必须改动的一个假设。

Use [my inputs] to produce this evidence — first article report. Mark an example of qualification check. Compare with the reference exercise “Check expiry and scope against purchasing requirements and redact personal details”. Which assumption changes for setup and first article?

**高阶 · Advanced**　请以产品工程师的视角审查[我的首件照片和尺寸]。按“确认供应商证照保险与质量体系有效”判断资质核查是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my first article report] for qualification check. Apply this definition — Verify that supplier licenses, insurance and quality systems are current. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　过期资质在索赔时可能不被认可。

Expired credentials may not be accepted during a claim.

[↑ 84.13](#84-13) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="x36-4a"></a>

### 采购订单 · Purchase order

[84.13　工装和首件 · Setup and first article](project-84.md#s13)　·　`x36-4a`

买方发出的正式购买指令。<br>
Formal buying instruction issued by buyer.

![采购订单 · Purchase order](figures/x36-4a.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。以工装和首件为例，用两句话对比“采购订单 / 交货计划”。哪一处体现采购订单？

Develop a folding paper bookstand model. Contrast “Purchase order / Delivery schedule” in setup and first article in two sentences. Point to purchase order.

**中阶 · Intermediate**　为工装和首件做一份首件照片和尺寸。把[我的材料]按“采购订单 / 交货计划”分列，标出需要同时考虑两者的地方。

Produce this evidence for setup and first article — first article report. Sort [my material] under “Purchase order / Delivery schedule”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品工程师复核[我的首件照片和尺寸]。如果把“采购订单 / 交货计划”混用，哪项判断会变？用一个边界例、一项可观察证据解释采购订单的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my first article report]. Which decision changes if “Purchase order / Delivery schedule” are confused? Give a borderline case, an observable test for purchase order and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　采购订单 / 交货计划。总量一致不代表各期都能满足需求。

Purchase order / Delivery schedule. Matching totals can hide a shortage in one period.

[↑ 84.13](#84-13) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="x36-4b"></a>

### 交货计划 · Delivery schedule

[84.13　工装和首件 · Setup and first article](project-84.md#s13)　·　`x36-4b`

约定分批到货的时间安排。<br>
Agreed timing plan for staged deliveries.

![交货计划 · Delivery schedule](figures/x36-4b.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。以工装和首件为例，用两句话对比“交货计划 / 采购订单”。哪一处体现交货计划？

Develop a folding paper bookstand model. Contrast “Delivery schedule / Purchase order” in setup and first article in two sentences. Point to delivery schedule.

**中阶 · Intermediate**　为工装和首件做一份首件照片和尺寸。把[我的材料]按“交货计划 / 采购订单”分列，标出需要同时考虑两者的地方。

Produce this evidence for setup and first article — first article report. Sort [my material] under “Delivery schedule / Purchase order”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品工程师复核[我的首件照片和尺寸]。如果把“交货计划 / 采购订单”混用，哪项判断会变？用一个边界例、一项可观察证据解释交货计划的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my first article report]. Which decision changes if “Delivery schedule / Purchase order” are confused? Give a borderline case, an observable test for delivery schedule and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　交货计划 / 采购订单。总量一致不代表各期都能满足需求。

Delivery schedule / Purchase order. Matching totals can hide a shortage in one period.

[↑ 84.13](#84-13) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="84-14"></a>

## 84.14　工程变更 · Engineering changes

**本节交付 · Deliverable**　变更前后对照 · change comparison

[工程变更单 · Engineering change order](#t84-03) · [变更影响分析 · Change impact analysis](#21-11) · [版本标记 · Version tag](#03-15) · [变更日志 · Changelog](#05-14)

<a id="t84-03"></a>

### 工程变更单 · Engineering change order

[84.14　工程变更 · Engineering changes](project-84.md#s14)　·　`T84.03`

记录设计改动及受影响版本。<br>
Record a design change and affected versions.

![工程变更单 · Engineering change order](figures/px-84-03.png)

原图 → 改槽 → 新图 · A → Slot → B

**初阶 · Beginner**　开发一款可折叠纸质书架模型。用“原图 → 改槽 → 新图”演示工程变更单，让我指出在哪一步可以看出效果。

Develop a folding paper bookstand model. Show engineering change order with “A → Slot → B”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对工程变更，把“原图 → 改槽 → 新图”换成[我的材料]里的例子。保留工程变更单的关键关系，做出变更前后对照并标一处可能失败的地方。

For engineering changes, adapt “A → Slot → B” to [my material]. Show how engineering change order works in the new case. Produce this evidence — change comparison. Mark one possible failure.

**高阶 · Advanced**　作为产品工程师，审查[我的变更前后对照]中的工程变更单。已知“旧物料可能与新图不再匹配”。槽宽变更后追到刀模、检验表和旧料。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review engineering change order in [my change comparison]. Use this criterion — Old stock may not fit the new drawing. Trace a width change to cutting patterns, checks and old stock. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　旧物料可能与新图不再匹配。

Old stock may not fit the new drawing.

[↑ 84.14](#84-14) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="21-11"></a>

### 变更影响分析 · Change impact analysis

[84.14　工程变更 · Engineering changes](project-84.md#s14)　·　`21.11`

评估新需求对工期成本和质量的连锁效应。<br>
Assessing how a new requirement ripples through schedule cost and quality.

![变更影响分析 · Change impact analysis](figures/21-11.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“工程变更”这一步，用一个小例子说明变更影响分析。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show change impact analysis in a small example for engineering changes. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出变更前后对照，标出变更影响分析的依据。原练习是“收到变更请求后先列出受影响的任务再报价”。写出迁移到工程变更时必须改动的一个假设。

Use [my inputs] to produce this evidence — change comparison. Mark an example of change impact analysis. Compare with the reference exercise “List affected tasks before quoting a price for any change”. Which assumption changes for engineering changes?

**高阶 · Advanced**　请以产品工程师的视角审查[我的变更前后对照]。按“评估新需求对工期成本和质量的连锁效应”判断变更影响分析是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my change comparison] for change impact analysis. Apply this definition — Assessing how a new requirement ripples through schedule cost and quality. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　跳过影响分析会低估返工量导致亏损。

Skipping impact analysis underestimates rework and erodes margin.

[↑ 84.14](#84-14) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="03-15"></a>

### 版本标记 · Version tag

[84.14　工程变更 · Engineering changes](project-84.md#s14)　·　`03.15`

文档修改处标注的变更标识。<br>
A marker showing what changed in a document.

![版本标记 · Version tag](figures/03-15.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“工程变更”这一步，用一个小例子说明版本标记。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show version tag in a small example for engineering changes. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出变更前后对照，标出版本标记的依据。原练习是“每次改动在行尾加上作者和日期”。写出迁移到工程变更时必须改动的一个假设。

Use [my inputs] to produce this evidence — change comparison. Mark an example of version tag. Compare with the reference exercise “Add author and date at the end of every edit”. Which assumption changes for engineering changes?

**高阶 · Advanced**　请以产品工程师的视角审查[我的变更前后对照]。按“文档修改处标注的变更标识”判断版本标记是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my change comparison] for version tag. Apply this definition — A marker showing what changed in a document. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有版本标记就无法追溯谁改了什么。

Without version tags nobody can trace who changed what.

[↑ 84.14](#84-14) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-14"></a>

### 变更日志 · Changelog

[84.14　工程变更 · Engineering changes](project-84.md#s14)　·　`05.14`

每次版本更新对用户可见的改动说明。<br>
User-visible change notes for each release.

![变更日志 · Changelog](figures/05-14.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“工程变更”这一步，用一个小例子说明变更日志。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show changelog in a small example for engineering changes. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出变更前后对照，标出变更日志的依据。原练习是“在应用商店更新页列出新增与修复项”。写出迁移到工程变更时必须改动的一个假设。

Use [my inputs] to produce this evidence — change comparison. Mark an example of changelog. Compare with the reference exercise “List new and fixed items on the store update page”. Which assumption changes for engineering changes?

**高阶 · Advanced**　请以产品工程师的视角审查[我的变更前后对照]。按“每次版本更新对用户可见的改动说明”判断变更日志是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my change comparison] for changelog. Apply this definition — User-visible change notes for each release. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　用户不知道改了什么就不会重新打开。

Users who see no changes won’t reopen the app.

[↑ 84.14](#84-14) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="84-15"></a>

## 84.15　小批试产 · Pilot batch

**本节交付 · Deliverable**　批次追溯卡 · batch record

[试产 · Pilot production](#t84-04) · [批次追溯 · Lot traceability](#42-11) · [停机时间 · Downtime](#42-12) · [用户验收测试 · UAT](#t70-04)

<a id="t84-04"></a>

### 试产 · Pilot production

[84.15　小批试产 · Pilot batch](project-84.md#s15)　·　`T84.04`

在放量前用小批检查重复性。<br>
Check repeatability on a small run.

![试产 · Pilot production](figures/px-84-04.png)

样机 → 小批 → 复核 · One → Batch → Inspect

**初阶 · Beginner**　开发一款可折叠纸质书架模型。用“样机 → 小批 → 复核”演示试产，让我指出在哪一步可以看出效果。

Develop a folding paper bookstand model. Show pilot production with “One → Batch → Inspect”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对小批试产，把“样机 → 小批 → 复核”换成[我的材料]里的例子。保留试产的关键关系，做出批次追溯卡并标一处可能失败的地方。

For pilot batch, adapt “One → Batch → Inspect” to [my material]. Show how pilot production works in the new case. Produce this evidence — batch record. Mark one possible failure.

**高阶 · Advanced**　作为产品工程师，审查[我的批次追溯卡]中的试产。已知“一件成功不能估计整批波动”。同一版纸样分两批制作，分别登记异常。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review pilot production in [my batch record]. Use this criterion — One unit cannot reveal lot variation. Build two batches from one revision and log exceptions. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　一件成功不能估计整批波动。

One unit cannot reveal lot variation.

[↑ 84.15](#84-15) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="42-11"></a>

### 批次追溯 · Lot traceability

[84.15　小批试产 · Pilot batch](project-84.md#s15)　·　`42.11`

能查到某成品用了哪批原料何时谁做的。<br>
Trace which raw batch went into a product when and who made it.

![批次追溯 · Lot traceability](figures/42-11.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“小批试产”这一步，用一个小例子说明批次追溯。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show lot traceability in a small example for pilot batch. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出批次追溯卡，标出批次追溯的依据。原练习是“给每箱贴唯一码关联投料记录”。写出迁移到小批试产时必须改动的一个假设。

Use [my inputs] to produce this evidence — batch record. Mark an example of lot traceability. Compare with the reference exercise “Tag each box with unique code linked to input records”. Which assumption changes for pilot batch?

**高阶 · Advanced**　请以产品工程师的视角审查[我的批次追溯卡]。按“能查到某成品用了哪批原料何时谁做的”判断批次追溯是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my batch record] for lot traceability. Apply this definition — Trace which raw batch went into a product when and who made it. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有追溯就无法界定召回范围扩大损失。

Without traceability recall scope widens and losses grow.

[↑ 84.15](#84-15) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="42-12"></a>

### 停机时间 · Downtime

[84.15　小批试产 · Pilot batch](project-84.md#s15)　·　`42.12`

按约定口径统计设备不可用的时长。<br>
Time that equipment is unavailable under a stated definition.

![停机时间 · Downtime](figures/42-12.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“小批试产”这一步，用一个小例子说明停机时间。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show downtime in a small example for pilot batch. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出批次追溯卡，标出停机时间的依据。原练习是“分别汇总计划停机和故障停机分钟数”。写出迁移到小批试产时必须改动的一个假设。

Use [my inputs] to produce this evidence — batch record. Mark an example of downtime. Compare with the reference exercise “Total planned and unplanned downtime in minutes separately”. Which assumption changes for pilot batch?

**高阶 · Advanced**　请以产品工程师的视角审查[我的批次追溯卡]。按“按约定口径统计设备不可用的时长”判断停机时间是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my batch record] for downtime. Apply this definition — Time that equipment is unavailable under a stated definition. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　把计划保养和故障合计会掩盖非计划停机的变化。

Mixing maintenance and breakdowns hides changes in unplanned downtime.

[↑ 84.15](#84-15) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="t70-04"></a>

### 用户验收测试 · UAT

[84.15　小批试产 · Pilot batch](project-84.md#s15)　·　`T70.04`

业务使用者按真实任务检验系统。<br>
Business users verify actual task outcomes.

![用户验收测试 · UAT](figures/px-70-04.png)

用户 → 收货 → 签收 · Clerk → Receive → Sign-off

**初阶 · Beginner**　开发一款可折叠纸质书架模型。用“用户 → 收货 → 签收”演示用户验收测试，让我指出在哪一步可以看出效果。

Develop a folding paper bookstand model. Show UAT with “Clerk → Receive → Sign-off”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对小批试产，把“用户 → 收货 → 签收”换成[我的材料]里的例子。保留用户验收测试的关键关系，做出批次追溯卡并标一处可能失败的地方。

For pilot batch, adapt “Clerk → Receive → Sign-off” to [my material]. Show how UAT works in the new case. Produce this evidence — batch record. Mark one possible failure.

**高阶 · Advanced**　作为产品工程师，审查[我的批次追溯卡]中的用户验收测试。已知“技术通过不能回答流程是否好用”。让实际收货岗位独立录入一次部分到货。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review UAT in [my batch record]. Use this criterion — Technical tests cannot establish workflow fit. Ask a receiver to record a partial receipt unassisted. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　技术通过不能回答流程是否好用。

Technical tests cannot establish workflow fit.

[↑ 84.15](#84-15) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="84-16"></a>

## 84.16　良率与纠偏 · Yield and corrections

**本节交付 · Deliverable**　良率与返工分表 · yield and rework

[良率 · Yield](#t84-05) · [纠正 · Correction](#x42-2a) · [纠正措施 · Corrective action](#x42-2b) · [计划、执行、检查、处理循环 · Plan–Do–Check–Act (PDCA)](#42-13) · [纠正措施 · Corrective action](#36-13)

<a id="t84-05"></a>

### 良率 · Yield

[84.16　良率与纠偏 · Yield and corrections](project-84.md#s16)　·　`T84.05`

按预先定义的标准统计合格占比。<br>
Fraction passing stated criteria.

![良率 · Yield](figures/px-84-05.png)

检查 → 合格 → 比例 · 50 → 47 → 94%

**初阶 · Beginner**　开发一款可折叠纸质书架模型。用“检查 → 合格 → 比例”演示良率，让我指出在哪一步可以看出效果。

Develop a folding paper bookstand model. Show yield with “50 → 47 → 94%”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对良率与纠偏，把“检查 → 合格 → 比例”换成[我的材料]里的例子。保留良率的关键关系，做出良率与返工分表并标一处可能失败的地方。

For yield and corrections, adapt “50 → 47 → 94%” to [my material]. Show how yield works in the new case. Produce this evidence — yield and rework. Mark one possible failure.

**高阶 · Advanced**　作为产品工程师，审查[我的良率与返工分表]中的良率。已知“需说清是否包括返工后通过的件”。把一次通过和返工后合格分列。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review yield in [my yield and rework]. Use this criterion — State how reworked units are counted. Separate first-pass and post-rework acceptance. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　需说清是否包括返工后通过的件。

State how reworked units are counted.

[↑ 84.16](#84-16) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="x42-2a"></a>

### 纠正 · Correction

[84.16　良率与纠偏 · Yield and corrections](project-84.md#s16)　·　`x42-2a`

解决已经发现的具体不合格。<br>
Addressing a detected nonconformity.

![纠正 · Correction](figures/x42-2a.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。以良率与纠偏为例，用两句话对比“纠正 / 纠正措施”。哪一处体现纠正？

Develop a folding paper bookstand model. Contrast “Correction / Corrective action” in yield and corrections in two sentences. Point to correction.

**中阶 · Intermediate**　为良率与纠偏做一份良率与返工分表。把[我的材料]按“纠正 / 纠正措施”分列，标出需要同时考虑两者的地方。

Produce this evidence for yield and corrections — yield and rework. Sort [my material] under “Correction / Corrective action”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品工程师复核[我的良率与返工分表]。如果把“纠正 / 纠正措施”混用，哪项判断会变？用一个边界例、一项可观察证据解释纠正的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my yield and rework]. Which decision changes if “Correction / Corrective action” are confused? Give a borderline case, an observable test for correction and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　纠正 / 纠正措施。修复当前样本不能证明源头错误已消除。

Correction / Corrective action. Repairing one sample does not establish removal of the cause.

[↑ 84.16](#84-16) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="x42-2b"></a>

### 纠正措施 · Corrective action

[84.16　良率与纠偏 · Yield and corrections](project-84.md#s16)　·　`x42-2b`

针对成因降低同类问题再发的可能。<br>
Addressing the cause to reduce recurrence.

![纠正措施 · Corrective action](figures/x42-2b.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。以良率与纠偏为例，用两句话对比“纠正措施 / 纠正”。哪一处体现纠正措施？

Develop a folding paper bookstand model. Contrast “Corrective action / Correction” in yield and corrections in two sentences. Point to corrective action.

**中阶 · Intermediate**　为良率与纠偏做一份良率与返工分表。把[我的材料]按“纠正措施 / 纠正”分列，标出需要同时考虑两者的地方。

Produce this evidence for yield and corrections — yield and rework. Sort [my material] under “Corrective action / Correction”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品工程师复核[我的良率与返工分表]。如果把“纠正措施 / 纠正”混用，哪项判断会变？用一个边界例、一项可观察证据解释纠正措施的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my yield and rework]. Which decision changes if “Corrective action / Correction” are confused? Give a borderline case, an observable test for corrective action and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　纠正措施 / 纠正。修复当前样本不能证明源头错误已消除。

Corrective action / Correction. Repairing one sample does not establish removal of the cause.

[↑ 84.16](#84-16) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="42-13"></a>

### 计划、执行、检查、处理循环 · Plan–Do–Check–Act (PDCA)

[84.16　良率与纠偏 · Yield and corrections](project-84.md#s16)　·　`42.13`

先试行再用结果决定是否采用的改进循环。<br>
A cycle that uses evidence from a trial to guide adoption.

![计划、执行、检查、处理循环 · Plan–Do–Check–Act (PDCA)](figures/42-13.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“良率与纠偏”这一步，用一个小例子说明计划、执行、检查、处理循环。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show plan–Do–Check–Act (PDCA) in a small example for yield and corrections. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出良率与返工分表，标出计划、执行、检查、处理循环的依据。原练习是“为每个阶段写一项产物，检查未通过则返回计划”。写出迁移到良率与纠偏时必须改动的一个假设。

Use [my inputs] to produce this evidence — yield and rework. Mark an example of plan–Do–Check–Act (PDCA). Compare with the reference exercise “Name one output per stage and return to planning if the check fails”. Which assumption changes for yield and corrections?

**高阶 · Advanced**　请以产品工程师的视角审查[我的良率与返工分表]。按“先试行再用结果决定是否采用的改进循环”判断计划、执行、检查、处理循环是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my yield and rework] for plan–Do–Check–Act (PDCA). Apply this definition — A cycle that uses evidence from a trial to guide adoption. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　零散改善无法累积效益需系统化推进。

Scattered improvements fail to compound gains need systematic drive.

[↑ 84.16](#84-16) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="36-13"></a>

### 纠正措施 · Corrective action

[84.16　良率与纠偏 · Yield and corrections](project-84.md#s16)　·　`36.13`

针对已发生问题制定的防再发方案。<br>
A plan to prevent recurrence after a failure.

![纠正措施 · Corrective action](figures/36-13.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“良率与纠偏”这一步，用一个小例子说明纠正措施。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show corrective action in a small example for yield and corrections. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出良率与返工分表，标出纠正措施的依据。原练习是“要求供应商提交根因分析和验证记录”。写出迁移到良率与纠偏时必须改动的一个假设。

Use [my inputs] to produce this evidence — yield and rework. Mark an example of corrective action. Compare with the reference exercise “Ask the supplier for root-cause analysis and verification records”. Which assumption changes for yield and corrections?

**高阶 · Advanced**　请以产品工程师的视角审查[我的良率与返工分表]。按“针对已发生问题制定的防再发方案”判断纠正措施是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my yield and rework] for corrective action. Apply this definition — A plan to prevent recurrence after a failure. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只换一批货而不改流程会重犯。

Replacing one lot without fixing the process repeats the failure.

[↑ 84.16](#84-16) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="84-17"></a>

## 84.17　包装与交付 · Pack and ship

**本节交付 · Deliverable**　折叠包装样本 · pack sample

[包装清单 · Package contents](#o15-30) · [净重 · Net weight](#o15-40) · [毛重 · Gross weight](#o15-41) · [履约时效 · Fulfillment time](#o15-62) · [装载率 · Load utilization](#36-09) · [交付清单 · Delivery checklist](#24-08)

<a id="o15-30"></a>

### 包装清单 · Package contents

[84.17　包装与交付 · Pack and ship](project-84.md#s17)　·　`o15.30`

买家实际收到的物品列表。<br>
Items included in the purchase.

![包装清单 · Package contents](../05-生意与产品/15-商品文案/figures/15-30.png)

图例练习 · Illustration exercise<br>
写收纳盒详情。内宽30厘米，制造公差正负0.3厘米，外宽32厘米， 图示摆了一本宽29厘米的册子。列需核实的随箱物。把展示册子标为待确认， 未证实不写赠品。<br>
Write copy for a storage box. Inside width 30 cm with a manufacturing tolerance of ±0.3 cm. Outside width 32 cm. Photo shows a 29 cm wide booklet. List contents to verify. Flag booklet inclusion as unknown and avoid a free-gift claim.

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“包装与交付”这一步，用一个小例子说明包装清单。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show package contents in a small example for pack and ship. Name a clue I can find in the result.

**中阶 · Intermediate**　把“买家实际收到的物品列表”用在[我的折叠包装样本]里。给出运用包装清单之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my pack sample] — Items included in the purchase. Show before and after versions for package contents. Mark one change and explain how to check it.

**高阶 · Advanced**　请以产品工程师的视角审查[我的折叠包装样本]。按“买家实际收到的物品列表”判断包装清单是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my pack sample] for package contents. Apply this definition — Items included in the purchase. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 陈列道具可能被误认成随附品。

In the illustrated case — Props can be mistaken for included items.

[↑ 84.17](#84-17) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="o15-40"></a>

### 净重 · Net weight

[84.17　包装与交付 · Pack and ship](project-84.md#s17)　·　`o15.40`

不含包装的重量。<br>
Weight excluding packaging.

![净重 · Net weight](../05-生意与产品/15-商品文案/figures/15-40.png)

图例练习 · Illustration exercise<br>
虚构品牌松丘帆布袋，有蓝灰两色和大小两号，已知蓝小号净重180克， 其余待查。围绕「净重」，只填蓝小号。展示关键一步和预期结果。<br>
Pine Hill canvas tote in blue or gray and small or large. Only small blue weight known at 180 g. Focus on “Net weight”. Fill small blue only. Show the key step and its result.

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“包装与交付”这一步，用一个小例子说明净重。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show net weight in a small example for pack and ship. Name a clue I can find in the result.

**中阶 · Intermediate**　把“不含包装的重量”用在[我的折叠包装样本]里。给出运用净重之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my pack sample] — Weight excluding packaging. Show before and after versions for net weight. Mark one change and explain how to check it.

**高阶 · Advanced**　请以产品工程师的视角审查[我的折叠包装样本]。按“不含包装的重量”判断净重是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my pack sample] for net weight. Apply this definition — Weight excluding packaging. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 不同尺寸耗料不同。

In the illustrated case — Sizes use different material amounts.

[↑ 84.17](#84-17) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="o15-41"></a>

### 毛重 · Gross weight

[84.17　包装与交付 · Pack and ship](project-84.md#s17)　·　`o15.41`

含包装的重量。<br>
Weight including packaging.

![毛重 · Gross weight](../05-生意与产品/15-商品文案/figures/15-41.png)

图例练习 · Illustration exercise<br>
虚构品牌松丘帆布袋，有蓝灰两色和大小两号，已知蓝小号净重180克， 其余待查。围绕「毛重」，另索包装后重量。展示关键一步和预期结果。<br>
Pine Hill canvas tote in blue or gray and small or large. Only small blue weight known at 180 g. Focus on “Gross weight”. Request packed weight. Show the key step and its result.

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“包装与交付”这一步，用一个小例子说明毛重。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show gross weight in a small example for pack and ship. Name a clue I can find in the result.

**中阶 · Intermediate**　把“含包装的重量”用在[我的折叠包装样本]里。给出运用毛重之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my pack sample] — Weight including packaging. Show before and after versions for gross weight. Mark one change and explain how to check it.

**高阶 · Advanced**　请以产品工程师的视角审查[我的折叠包装样本]。按“含包装的重量”判断毛重是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my pack sample] for gross weight. Apply this definition — Weight including packaging. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 净重不能代替运输重量。

In the illustrated case — Shipping includes packaging.

[↑ 84.17](#84-17) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="o15-62"></a>

### 履约时效 · Fulfillment time

[84.17　包装与交付 · Pack and ship](project-84.md#s17)　·　`o15.62`

接单到约定交付节点的时间。<br>
Order-to-milestone duration.

![履约时效 · Fulfillment time](../05-生意与产品/15-商品文案/figures/15-62.png)

图例练习 · Illustration exercise<br>
商品页卖一套两只收纳篮，共48元，图有另售盖子，运费待查。 围绕「履约时效」，分清发货与到货。展示关键一步和预期结果。<br>
Two baskets cost 48 yuan together. Lid pictured separately sold. Shipping unknown. Focus on “Fulfillment time”. Separate dispatch and arrival. Show the key step and its result.

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“包装与交付”这一步，用一个小例子说明履约时效。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show fulfillment time in a small example for pack and ship. Name a clue I can find in the result.

**中阶 · Intermediate**　把“接单到约定交付节点的时间”用在[我的折叠包装样本]里。给出运用履约时效之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my pack sample] — Order-to-milestone duration. Show before and after versions for fulfillment time. Mark one change and explain how to check it.

**高阶 · Advanced**　请以产品工程师的视角审查[我的折叠包装样本]。按“接单到约定交付节点的时间”判断履约时效是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my pack sample] for fulfillment time. Apply this definition — Order-to-milestone duration. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 避免错误承诺。

In the illustrated case — Prevents false deadlines.

[↑ 84.17](#84-17) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="36-09"></a>

### 装载率 · Load utilization

[84.17　包装与交付 · Pack and ship](project-84.md#s17)　·　`36.09`

实际占用体积占车厢容积的比例。<br>
The share of truck volume actually used.

![装载率 · Load utilization](figures/36-09.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“包装与交付”这一步，用一个小例子说明装载率。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show load utilization in a small example for pack and ship. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出折叠包装样本，标出装载率的依据。原练习是“比较给定货物体积与可用空间，另列重量限制待核”。写出迁移到包装与交付时必须改动的一个假设。

Use [my inputs] to produce this evidence — pack sample. Mark an example of load utilization. Compare with the reference exercise “Compare cargo volume with usable space and flag weight limits for separate review”. Which assumption changes for pack and ship?

**高阶 · Advanced**　请以产品工程师的视角审查[我的折叠包装样本]。按“实际占用体积占车厢容积的比例”判断装载率是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my pack sample] for load utilization. Apply this definition — The share of truck volume actually used. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　半车发货会摊高每件运费。

Shipping half-loaded trucks raises cost per unit.

[↑ 84.17](#84-17) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="24-08"></a>

### 交付清单 · Delivery checklist

[84.17　包装与交付 · Pack and ship](project-84.md#s17)　·　`24.08`

最终提交前逐项核对的文件与格式。<br>
Item-by-item check of files and formats before sending.

![交付清单 · Delivery checklist](figures/24-08.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“包装与交付”这一步，用一个小例子说明交付清单。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show delivery checklist in a small example for pack and ship. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出折叠包装样本，标出交付清单的依据。原练习是“对照清单确认分辨率命名规范和字体嵌入”。写出迁移到包装与交付时必须改动的一个假设。

Use [my inputs] to produce this evidence — pack sample. Mark an example of delivery checklist. Compare with the reference exercise “Verify resolution naming conventions and font embedding against the list”. Which assumption changes for pack and ship?

**高阶 · Advanced**　请以产品工程师的视角审查[我的折叠包装样本]。按“最终提交前逐项核对的文件与格式”判断交付清单是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my pack sample] for delivery checklist. Apply this definition — Item-by-item check of files and formats before sending. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　漏检一项格式错误就会让客户退回整批文件。

One missed format error sends the whole batch back.

[↑ 84.17](#84-17) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="84-18"></a>

## 84.18　售后与留样 · Support and samples

**本节交付 · Deliverable**　退回样件记录 · return log

[退货原因码 · Return reason code](#32-11) · [工单优先级 · Ticket priority](#33-11) · [升级路径 · Escalation path](#33-12) · [故障现象描述 · Fault description](#60-01) · [资产台账 · Asset register](#60-02)

<a id="32-11"></a>

### 退货原因码 · Return reason code

[84.18　售后与留样 · Support and samples](project-84.md#s18)　·　`32.11`

平台记录的买家退货选择类别。<br>
The category a buyer selects when returning an item.

![退货原因码 · Return reason code](figures/32-11.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“售后与留样”这一步，用一个小例子说明退货原因码。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show return reason code in a small example for support and samples. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出退回样件记录，标出退货原因码的依据。原练习是“每周汇总退货原因码并定位最高频问题”。写出迁移到售后与留样时必须改动的一个假设。

Use [my inputs] to produce this evidence — return log. Mark an example of return reason code. Compare with the reference exercise “Aggregate weekly return codes and identify the top issue”. Which assumption changes for support and samples?

**高阶 · Advanced**　请以产品工程师的视角审查[我的退回样件记录]。按“平台记录的买家退货选择类别”判断退货原因码是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my return log] for return reason code. Apply this definition — The category a buyer selects when returning an item. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看退货率会掩盖尺码表不准这类可修复缺陷。

Tracking only the rate hides fixable issues like sizing charts.

[↑ 84.18](#84-18) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="33-11"></a>

### 工单优先级 · Ticket priority

[84.18　售后与留样 · Support and samples](project-84.md#s18)　·　`33.11`

按影响范围和紧急度排定的处理顺序。<br>
Handling order set by impact and urgency.

![工单优先级 · Ticket priority](figures/33-11.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“售后与留样”这一步，用一个小例子说明工单优先级。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show ticket priority in a small example for support and samples. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出退回样件记录，标出工单优先级的依据。原练习是“先标出影响多用户的故障再分派”。写出迁移到售后与留样时必须改动的一个假设。

Use [my inputs] to produce this evidence — return log. Mark an example of ticket priority. Compare with the reference exercise “Flag multi-user outages first before assigning agents”. Which assumption changes for support and samples?

**高阶 · Advanced**　请以产品工程师的视角审查[我的退回样件记录]。按“按影响范围和紧急度排定的处理顺序”判断工单优先级是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my return log] for ticket priority. Apply this definition — Handling order set by impact and urgency. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　平均排队会让关键业务停摆等太久。

Even queuing leaves critical outages waiting too long.

[↑ 84.18](#84-18) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="33-12"></a>

### 升级路径 · Escalation path

[84.18　售后与留样 · Support and samples](project-84.md#s18)　·　`33.12`

一线无法解决时转交专家的规则。<br>
The rule for handing unresolved cases to experts.

![升级路径 · Escalation path](figures/33-12.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“售后与留样”这一步，用一个小例子说明升级路径。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show escalation path in a small example for support and samples. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出退回样件记录，标出升级路径的依据。原练习是“按给定服务规则标出升级条件和接手人，附已尝试步骤”。写出迁移到售后与留样时必须改动的一个假设。

Use [my inputs] to produce this evidence — return log. Mark an example of escalation path. Compare with the reference exercise “Use the service policy to mark escalation triggers, the next owner and steps already tried”. Which assumption changes for support and samples?

**高阶 · Advanced**　请以产品工程师的视角审查[我的退回样件记录]。按“一线无法解决时转交专家的规则”判断升级路径是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my return log] for escalation path. Apply this definition — The rule for handing unresolved cases to experts. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　反复踢皮球会放大客户的不满情绪。

Repeated hand-offs amplify customer frustration.

[↑ 84.18](#84-18) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="60-01"></a>

### 故障现象描述 · Fault description

[84.18　售后与留样 · Support and samples](project-84.md#s18)　·　`60.01`

用户口述的异常表现与触发条件。<br>
The abnormal behavior and trigger conditions as reported by the user.

![故障现象描述 · Fault description](figures/60-01.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“售后与留样”这一步，用一个小例子说明故障现象描述。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show fault description in a small example for support and samples. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出退回样件记录，标出故障现象描述的依据。原练习是“请用户复述何时何地出现什么异常并记录原话”。写出迁移到售后与留样时必须改动的一个假设。

Use [my inputs] to produce this evidence — return log. Mark an example of fault description. Compare with the reference exercise “Ask the user to repeat when and where the fault appears and record their exact words”. Which assumption changes for support and samples?

**高阶 · Advanced**　请以产品工程师的视角审查[我的退回样件记录]。按“用户口述的异常表现与触发条件”判断故障现象描述是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my return log] for fault description. Apply this definition — The abnormal behavior and trigger conditions as reported by the user. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　跳过现象澄清直接拆机可能修错部件。

Skipping symptom clarification risks repairing the wrong component.

[↑ 84.18](#84-18) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

<a id="60-02"></a>

### 资产台账 · Asset register

[84.18　售后与留样 · Support and samples](project-84.md#s18)　·　`60.02`

记录设备型号序列号位置与保修期的内部清单。<br>
Internal list recording equipment model, serial number, location, and warranty period.

![资产台账 · Asset register](figures/60-02.png)

**初阶 · Beginner**　开发一款可折叠纸质书架模型。在“售后与留样”这一步，用一个小例子说明资产台账。指出我能在成品中找到的线索。

Develop a folding paper bookstand model. Show asset register in a small example for support and samples. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出退回样件记录，标出资产台账的依据。原练习是“从脱敏台账中匹配虚构设备编号和保修到期日”。写出迁移到售后与留样时必须改动的一个假设。

Use [my inputs] to produce this evidence — return log. Mark an example of asset register. Compare with the reference exercise “Match a fictional device ID to the warranty date in a redacted register”. Which assumption changes for support and samples?

**高阶 · Advanced**　请以产品工程师的视角审查[我的退回样件记录]。按“记录设备型号序列号位置与保修期的内部清单”判断资产台账是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my return log] for asset register. Apply this definition — Internal list recording equipment model, serial number, location, and warranty period. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　漏查保修期可能让免费维修变成自费。

Missing the warranty date turns a free repair into a paid one.

[↑ 84.18](#84-18) · [项目 · Project](project-84.md) · [总目录 · All studios](PROJECTS.md)

[84　独立产品设计与量产 · Product design and manufacturing](project-84.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p84)

[84.01–84.18](cards-84-1.md)
