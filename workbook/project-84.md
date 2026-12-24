<a id="start"></a>

# 84　独立产品设计与量产 · Product design and manufacturing

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C937　可维修设计与拆解评分 · Design for repair](prompts/cases-30.md#c937)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-30.md#c937)

> 将[拆解记录]转成可替换件、工具依赖与维修时间评分。
>
> Score replaceability, tools and service time from [teardown].

[61–90 总目录 · Projects](PROJECTS.md)　/　[验收 · Test](#check)　/　[课程 · Courses](#study)　/　[术语菜单 · Menu](#menu)

**开发一款可折叠纸质书架模型 · Develop a folding paper bookstand model**

18 个小分区 · units　/　86 张图解卡 · illustrated cards　/　[84.01–84.18](cards-84-1.md)

## 从零到交付 · From scratch to handover

1. **备料 · Prepare**　挑两本不同厚度的样书，量外形，画使用姿势和收起状态。<br>
   Measure two sample books of different thicknesses. Sketch use and folded states.

2. **试作 · Prototype**　做两种纸样，只改变卡槽宽度。记录材料、版本、配合与折后尺寸。<br>
   Make two paper mock-ups varying only slot width. Record stock, revision, fit and folded dimensions.

3. **测试 · Test**　同一设计换纸厚后检查装配和公差。把一次可用与多件一致分开判定。<br>
   Change paper thickness and inspect fit and tolerance. Separate one working sample from repeatability.

4. **交付 · Deliver**　样机记录、物料与成本清单、工程复核问题、试产验收表和追溯编号<br>
   prototype log, bill of materials, cost, engineering review, pilot checks and traceability IDs

## 三档项目提示词 · Project prompts

**初阶 · Beginner**　我是新手，想开发一款可折叠纸质书架模型。挑两本不同厚度的样书，量外形，画使用姿势和收起状态。带我做第一个样例，标出需要我提供的材料。

I am new to this. Help me with this goal — Develop a folding paper bookstand model. Measure two sample books of different thicknesses. Sketch use and folded states. Walk through the first example and identify inputs I need to supply.

**中阶 · Intermediate**　根据[我的初稿]，做两种纸样，只改变卡槽宽度。记录材料、版本、配合与折后尺寸。逐步列出输入、操作、预期结果，说明哪一步能交给别人独立试用。

Use [my draft]. Make two paper mock-ups varying only slot width. Record stock, revision, fit and folded dimensions. List inputs, actions and expected results. Identify when an independent tester can start.

**高阶 · Advanced**　你是产品工程师，请复核[试作与原始记录]。同一设计换纸厚后检查装配和公差。把一次可用与多件一致分开判定。再考虑一个变化——卡槽宽 2.2±0.1 毫米，插片厚 2.0±0.2 毫米。解释为什么这样测试，区分预测和实测，列出通过、返工或暂停的依据。验收材料包括样机记录、物料与成本清单、工程复核问题、试产验收表和追溯编号。

Act as a product engineer. Review [prototype and raw notes]. Change paper thickness and inspect fit and tolerance. Separate one working sample from repeatability. Add a stress case — Slot 2.2±0.1 mm and tab 2.0±0.2 mm. Justify the test, separate predictions from observations and define acceptance, revision and stop criteria. Review prototype log, bill of materials, cost, engineering review, pilot checks and traceability IDs.

**专业判断 · Professional reasoning**　名义间隙为正仍可能过盈。极限组合揭示装配风险，不能据此预测实际良率。

Positive nominal clearance can hide interference. Limits flag risk without predicting yield.

<a id="check"></a>

## 换一个条件 · Change one condition

**练习情境 · Scenario**　卡槽宽 2.2±0.1 毫米，插片厚 2.0±0.2 毫米 · Slot 2.2±0.1 mm and tab 2.0±0.2 mm

<details><summary>先自己推演，再看参考答案 · Try first, then reveal the worked answer</summary>

最小间隙 2.1−2.2＝−0.1 毫米，最大 2.3−1.8＝0.5 毫米。另做两端样件。

Minimum clearance is 2.1−2.2 = −0.1 mm and maximum is 2.3−1.8 = 0.5 mm. Build both limits.

**为什么 · Why**　名义间隙为正仍可能过盈。极限组合揭示装配风险，不能据此预测实际良率。 · Positive nominal clearance can hide interference. Limits flag risk without predicting yield.

</details>

<a id="study"></a>

## 课程与论文怎样改变做法 · From teaching and research to practice

- [麻省理工学院产品设计与开发 · MIT Product Design and Development](https://live.ocw.mit.edu/courses/15-783j-product-design-and-development-spring-2006/pages/assignments/)
- [麻省理工学院 · 工程设计与快速原型作业 / MIT · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)
- [麻省理工学院 · 制造过程控制大纲 / MIT · Control of manufacturing processes](https://ocw.mit.edu/courses/2-830j-control-of-manufacturing-processes-sma-6303-spring-2008/pages/syllabus/)

把概念提案、接口原型和过程波动放入同一次评审。单件可用只支持继续试做，转批量前还要核对样本间差异。

Review concept proposals, interface prototypes and process variation together. One working unit supports another trial. Compare units before scaling.

**[P84](PROJECT-RESEARCH.md#p84)** · [Uncertainty in the studio: AI as a material in the design of tangible products](https://dl.designresearchsociety.org/drs-conference-papers/drs2026/researchpapers/256/) · DRS 2026 · 2026 · [DOI](https://doi.org/10.21606/drs.2026.1288)

两项设计工作室研究把 AI 的不确定性带入有形产品。为可能变化的输出制作两个可比较的模型，课堂试样不能充当量产认证。

Two studio projects investigate AI uncertainty in tangible products. Make comparable variants for uncertain outputs. Classroom samples cannot certify production.

**对读 · Compare**　[R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73)　·　[R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　·　[R42 稀缺缺陷样本 · Scarce defect data](STUDIO-RESEARCH.md#r42)　·　[R49 材料与创作 · Material dialogue](STUDIO-RESEARCH.md#r49)

<a id="menu"></a>

## 术语菜单 · Unit and term menu

沿上面的四步完成首版。按需求选下方专题。点击术语打开图、白话解释、三档提示词和判断依据。<br>
Build a first version in the four steps above. Pick relevant units below. Each linked card includes a diagram, definition, prompts and reasoning.

[84.01 使用姿势与负载 · Use and load](#s01) · [84.02 设计约束 · Design brief](#s02) · [84.03 方案与概念验证 · Concept exploration](#s03) · [84.04 纸模与折线 · Paper model](#s04) · [84.05 几何与参数 · Parametric design](#s05) · [84.06 装配和剖视 · Assembly](#s06) · [84.07 尺寸公差 · Tolerances](#s07) · [84.08 材料与替换 · Materials](#s08) · [84.09 物料与报价 · Sourcing and costs](#s09) · [84.10 可制造性 · Manufacturability](#s10) · [84.11 失效和验证 · Failure analysis](#s11) · [84.12 测量与样本 · Metrology](#s12) · [84.13 工装和首件 · Setup and first article](#s13) · [84.14 工程变更 · Engineering changes](#s14) · [84.15 小批试产 · Pilot batch](#s15) · [84.16 良率与纠偏 · Yield and corrections](#s16) · [84.17 包装与交付 · Pack and ship](#s17) · [84.18 售后与留样 · Support and samples](#s18)

<a id="s01"></a>

### 84.01　使用姿势与负载 · Use and load

**作业 · Evidence**　两本样书尺寸表 · book measurements

用“抓握区”完成两本样书尺寸表，再用“测试条件”指出一处需要复查的决定。

Use grip zone to produce this evidence — book measurements. Use test conditions to flag one decision for review.

[抓握区 · Grip zone](cards-84-1.md#41-02)　·　[自由体图 · Free-body diagram](cards-84-1.md#28-05)　·　[使用场景 · Use case](cards-84-1.md#o15-4)　·　[规格限制 · Specification limit](cards-84-1.md#o15-9)　·　[测试条件 · Test conditions](cards-84-1.md#o15-20)

<a id="s02"></a>

### 84.02　设计约束 · Design brief

**作业 · Evidence**　折叠后尺寸目标 · folded target

用“需求简报”完成折叠后尺寸目标，再用“验收标准”指出一处需要复查的决定。

Use brief to produce this evidence — folded target. Use acceptance criteria to flag one decision for review.

[需求简报 · Brief](cards-84-1.md#24-02)　·　[技术规格书 · Technical specification](cards-84-1.md#36-01)　·　[验收标准 · Acceptance criteria](cards-84-1.md#05-09)

<a id="s03"></a>

### 84.03　方案与概念验证 · Concept exploration

**作业 · Evidence**　两种纸样草图 · paper variants

用“概念验证”完成两种纸样草图，再用“比例尺”指出一处需要复查的决定。

Use proof of concept to produce this evidence — paper variants. Use scale reference to flag one decision for review.

[概念验证 · Proof of concept](cards-84-1.md#t84-01)　·　[发散思维 · Divergent thinking](cards-84-1.md#23-05)　·　[参考图 · Reference image](cards-84-1.md#x16-1a)　·　[比例尺 · Scale reference](cards-84-1.md#x16-1b)

<a id="s04"></a>

### 84.04　纸模与折线 · Paper model

**作业 · Evidence**　折线刀模图 · crease layout

用“折痕”完成折线刀模图，再用“支撑结构”指出一处需要复查的决定。

Use crease to produce this evidence — crease layout. Use support structure to flag one decision for review.

[折痕 · Crease](cards-84-1.md#49-02)　·　[刀模线 · Dieline](cards-84-1.md#01-02)　·　[三视图 · Turnaround](cards-84-1.md#01-09)　·　[支撑结构 · Support structure](cards-84-1.md#41-07)

<a id="s05"></a>

### 84.05　几何与参数 · Parametric design

**作业 · Evidence**　参数草图 · dimension sketch

用“倒角”完成参数草图，再用“参数滑块”指出一处需要复查的决定。

Use chamfer to produce this evidence — dimension sketch. Use parameter slider to flag one decision for review.

[倒角 · Chamfer](cards-84-1.md#41-01)　·　[特征树 · Feature tree](cards-84-1.md#41-03)　·　[布尔运算 · Boolean operation](cards-84-1.md#16-02)　·　[倒角 · Bevel](cards-84-1.md#x16-3a)　·　[圆角 · Fillet](cards-84-1.md#x16-3b)　·　[参数滑块 · Parameter slider](cards-84-1.md#28-14)

[↑ 菜单 · Menu](#menu)

<a id="s06"></a>

### 84.06　装配和剖视 · Assembly

**作业 · Evidence**　装配顺序图 · assembly order

用“配合间隙”完成装配顺序图，再用“爆炸路径”指出一处需要复查的决定。

Use fit clearance to produce this evidence — assembly order. Use exploded path to flag one decision for review.

[配合间隙 · Fit clearance](cards-84-1.md#41-04)　·　[装配体 · Assembly](cards-84-1.md#41-05)　·　[爆炸图 · Exploded view](cards-84-1.md#x41-2a)　·　[剖视图 · Section view](cards-84-1.md#x41-2b)　·　[爆炸路径 · Exploded path](cards-84-1.md#16-15)

<a id="s07"></a>

### 84.07　尺寸公差 · Tolerances

**作业 · Evidence**　最大最小间隙表 · clearance limits

用“公差叠加”完成最大最小间隙表，再用“尺寸图”指出一处需要复查的决定。

Use tolerance stack-up to produce this evidence — clearance limits. Use dimension drawing to flag one decision for review.

[公差叠加 · Tolerance stack-up](cards-84-1.md#t84-02)　·　[公称尺寸 · Nominal dimension](cards-84-1.md#x41-1a)　·　[极限尺寸 · Limit dimensions](cards-84-1.md#x41-1b)　·　[测量误差 · Measurement error](cards-84-1.md#o15-11)　·　[最小间隙 · Minimum clearance](cards-84-1.md#o15-28)　·　[尺寸图 · Dimension drawing](cards-84-1.md#o15-29)

<a id="s08"></a>

### 84.08　材料与替换 · Materials

**作业 · Evidence**　纸厚替换试片 · material trials

用“材料牌号”完成纸厚替换试片，再用“可回收物”指出一处需要复查的决定。

Use material grade to produce this evidence — material trials. Use recyclable waste to flag one decision for review.

[材料牌号 · Material grade](cards-84-1.md#41-06)　·　[小样 · Material sample](cards-84-1.md#43-10)　·　[功能单位 · Functional unit](cards-84-1.md#59-07)　·　[可回收物 · Recyclable waste](cards-84-1.md#59-08)

<a id="s09"></a>

### 84.09　物料与报价 · Sourcing and costs

**作业 · Evidence**　物料与单价表 · parts and prices

用“物料清单”完成物料与单价表，再用“双源策略”指出一处需要复查的决定。

Use bill of materials to produce this evidence — parts and prices. Use dual sourcing to flag one decision for review.

[物料清单 · Bill of materials](cards-84-1.md#41-14)　·　[采购规格书 · Purchase specification](cards-84-1.md#x36-1a)　·　[询价单 · Request for quotation](cards-84-1.md#x36-1b)　·　[到岸成本 · Landed cost](cards-84-1.md#36-03)　·　[交货承诺 · Delivery commitment](cards-84-1.md#36-04)　·　[双源策略 · Dual sourcing](cards-84-1.md#36-11)

<a id="s10"></a>

### 84.10　可制造性 · Manufacturability

**作业 · Evidence**　瓶颈工序图 · process map

用“可制造性”完成瓶颈工序图，再用“周期时间”指出一处需要复查的决定。

Use manufacturability to produce this evidence — process map. Use cycle time to flag one decision for review.

[可制造性 · Manufacturability](cards-84-1.md#42-01)　·　[工艺路线 · Process routing](cards-84-1.md#42-02)　·　[瓶颈工序 · Bottleneck operation](cards-84-1.md#42-03)　·　[价值流图 · Value stream map](cards-84-1.md#42-04)　·　[节拍时间 · Takt time](cards-84-1.md#x42-3a)　·　[周期时间 · Cycle time](cards-84-1.md#x42-3b)

[↑ 菜单 · Menu](#menu)

<a id="s11"></a>

### 84.11　失效和验证 · Failure analysis

**作业 · Evidence**　失稳情形记录 · failure cases

用“失效模式”完成失稳情形记录，再用“事前失败分析”指出一处需要复查的决定。

Use failure mode to produce this evidence — failure cases. Use premortem to flag one decision for review.

[失效模式 · Failure mode](cards-84-1.md#41-13)　·　[失效模式与影响分析 · Failure mode and effects analysis (FMEA)](cards-84-1.md#42-09)　·　[临时遏制措施 · Interim containment](cards-84-1.md#42-10)　·　[事前失败分析 · Premortem](cards-84-1.md#23-10)

<a id="s12"></a>

### 84.12　测量与样本 · Metrology

**作业 · Evidence**　重复量测表 · repeat readings

用“样本量”完成重复量测表，再用“精密度”指出一处需要复查的决定。

Use sample size to produce this evidence — repeat readings. Use precision to flag one decision for review.

[样本量 · Sample size](cards-84-1.md#42-06)　·　[测量重复性 · Measurement repeatability](cards-84-1.md#42-07)　·　[控制界限 · Control limits](cards-84-1.md#42-08)　·　[准确度 · Accuracy](cards-84-1.md#x42-1a)　·　[精密度 · Precision](cards-84-1.md#x42-1b)

<a id="s13"></a>

### 84.13　工装和首件 · Setup and first article

**作业 · Evidence**　首件照片和尺寸 · first article report

用“首件检验”完成首件照片和尺寸，再用“交货计划”指出一处需要复查的决定。

Use first article inspection to produce this evidence — first article report. Use delivery schedule to flag one decision for review.

[首件检验 · First article inspection](cards-84-1.md#42-05)　·　[资质核查 · Qualification check](cards-84-1.md#36-02)　·　[采购订单 · Purchase order](cards-84-1.md#x36-4a)　·　[交货计划 · Delivery schedule](cards-84-1.md#x36-4b)

<a id="s14"></a>

### 84.14　工程变更 · Engineering changes

**作业 · Evidence**　变更前后对照 · change comparison

用“工程变更单”完成变更前后对照，再用“变更日志”指出一处需要复查的决定。

Use engineering change order to produce this evidence — change comparison. Use changelog to flag one decision for review.

[工程变更单 · Engineering change order](cards-84-1.md#t84-03)　·　[变更影响分析 · Change impact analysis](cards-84-1.md#21-11)　·　[版本标记 · Version tag](cards-84-1.md#03-15)　·　[变更日志 · Changelog](cards-84-1.md#05-14)

<a id="s15"></a>

### 84.15　小批试产 · Pilot batch

**作业 · Evidence**　批次追溯卡 · batch record

用“试产”完成批次追溯卡，再用“用户验收测试”指出一处需要复查的决定。

Use pilot production to produce this evidence — batch record. Use UAT to flag one decision for review.

[试产 · Pilot production](cards-84-1.md#t84-04)　·　[批次追溯 · Lot traceability](cards-84-1.md#42-11)　·　[停机时间 · Downtime](cards-84-1.md#42-12)　·　[用户验收测试 · UAT](cards-84-1.md#t70-04)

[↑ 菜单 · Menu](#menu)

<a id="s16"></a>

### 84.16　良率与纠偏 · Yield and corrections

**作业 · Evidence**　良率与返工分表 · yield and rework

用“良率”完成良率与返工分表，再用“纠正措施”指出一处需要复查的决定。

Use yield to produce this evidence — yield and rework. Use corrective action to flag one decision for review.

[良率 · Yield](cards-84-1.md#t84-05)　·　[纠正 · Correction](cards-84-1.md#x42-2a)　·　[纠正措施 · Corrective action](cards-84-1.md#x42-2b)　·　[计划、执行、检查、处理循环 · Plan–Do–Check–Act (PDCA)](cards-84-1.md#42-13)　·　[纠正措施 · Corrective action](cards-84-1.md#36-13)

<a id="s17"></a>

### 84.17　包装与交付 · Pack and ship

**作业 · Evidence**　折叠包装样本 · pack sample

用“包装清单”完成折叠包装样本，再用“交付清单”指出一处需要复查的决定。

Use package contents to produce this evidence — pack sample. Use delivery checklist to flag one decision for review.

[包装清单 · Package contents](cards-84-1.md#o15-30)　·　[净重 · Net weight](cards-84-1.md#o15-40)　·　[毛重 · Gross weight](cards-84-1.md#o15-41)　·　[履约时效 · Fulfillment time](cards-84-1.md#o15-62)　·　[装载率 · Load utilization](cards-84-1.md#36-09)　·　[交付清单 · Delivery checklist](cards-84-1.md#24-08)

<a id="s18"></a>

### 84.18　售后与留样 · Support and samples

**作业 · Evidence**　退回样件记录 · return log

用“退货原因码”完成退回样件记录，再用“资产台账”指出一处需要复查的决定。

Use return reason code to produce this evidence — return log. Use asset register to flag one decision for review.

[退货原因码 · Return reason code](cards-84-1.md#32-11)　·　[工单优先级 · Ticket priority](cards-84-1.md#33-11)　·　[升级路径 · Escalation path](cards-84-1.md#33-12)　·　[故障现象描述 · Fault description](cards-84-1.md#60-01)　·　[资产台账 · Asset register](cards-84-1.md#60-02)

## 交付前 · Before handover

请另一人只看交付包，重做“卡槽宽 2.2±0.1 毫米，插片厚 2.0±0.2 毫米”这一题。记录实际结果、未解决的风险、负责人和下一次检查日期。

Give another reader only the handover package. Ask them to repeat “Slot 2.2±0.1 mm and tab 2.0±0.2 mm”. Record observations, unresolved risks, owners and next review date.

[83　餐饮品牌搭建 · Food-service brand](project-83.md) · [85　智能家居系统搭建 · Smart home systems](project-85.md)　·　[总目录 · Projects](PROJECTS.md)
