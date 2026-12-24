<a id="start"></a>

# 41　机械、电子与硬件开发 · Mechanical, electronic & hardware design　/　工作室 · Studio

[全部工作室 · All studios](STUDIOS.md)　/　[原分区 · Original](41.md)　/　[14 项练习 · Labs](#tasks)　/　[研究 · Research](#reading)　/　[评分 · Review](STUDIOS.md#review)

**尺寸统一 · Units**　遮住图底的结论，先写下 A、B 分别支持什么判断。
Cover the conclusion. What can you infer from A and B separately?

![尺寸统一 · Units — 1.2 cm · 12 mm · A 图纸甲 · Drawing A · B 图纸乙 · Drawing B · 换算后相等，再单独核对公差。 · Equal after conversion. Tolerances still need checking.](figures/studio-41.png)

<a id="courses"></a>

## 两份资料怎样一起用 · Reading two teaching resources together

**麻省理工学院 · MIT**　[工程设计与快速原型作业 · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)

用手绘和初步尺寸探索构思，再用需求与接口文档连接各组件。
Explore concepts and rough dimensions by hand and connect components through requirements and interface records.

**麻省理工学院 · MIT**　[家具制作作业 · Furniture Making](https://ocw.mit.edu/courses/4-296-furniture-making-spring-2005/pages/assignments/)

从家具制作的实物交付推回试样。先给部件标方向，再看装配接口，分开检查比例和配合。
Work backwards from a furniture project to a sample. Mark orientation and inspect interfaces separately from proportions.

**课程分析 · Analysis**

系统设计强调接口，家具课让接口成为可观察的实物。把部件图与组合图并排，检查配合方向和可用空间。
System design specifies interfaces. Furniture makes them tangible. Compare part and assembly views for orientation and space.

**课堂评议 · Critique**

用一张纸面装配图核对两个部件的接口。单件都符合要求时，组合起来为什么仍可能不合用？
Check two interfaces on a paper assembly drawing. How could two individually conforming parts still fail together?

**两轮提交 · Two submissions**

1. 标明基准、单位和需验证的配合关系，限概念评审。
   Mark references, units and fits to verify in a concept review.
2. 用极限尺寸或故障状态检查假设，需工程确认的项目保持开放。
   Test assumptions against limit dimensions or failure states and flag engineering signoff.

本页的变式、数据和评议由本项目设计。图示用于理解术语，练习可以另换场景。研究只提供方法参考。
The variants, data and critiques are original teaching examples. Diagrams illustrate concepts and may use a different scene. Readings inform the method.

<a id="tasks"></a>

## 选一项练习 · Choose a lab

| ID | 任务 · Task | 只改一件事 · Change one condition |
| --- | --- | --- |
| 41.01 | [工业设计与产品形态 · Industrial design and form](#t41-01) | 两视图边角标注不一致 · Corner callouts disagree |
| 41.02 | [人机尺寸与握持体验 · Ergonomics and fit](#t41-02) | 改为单手观察握持 · One-handed use case |
| 41.03 | [计算机辅助设计（CAD） · CAD drafting](#t41-03) | 上游尺寸被修改 · Upstream dimension changes |
| 41.04 | [零件尺寸与公差标注 · Dimensioning and tolerances](#t41-04) | 公差取相反极值 · Opposing tolerance extremes |
| 41.05 | [机械装配与干涉检查 · Assembly and clearance checks](#t41-05) | 装配图缺一个约束 · One missing constraint |
| 41.06 | [材料选型与成本比较 · Materials and cost trade-offs](#t41-06) | 牌号相似但后缀不同 · Grade suffix differs |
| 41.07 | [3D 打印与切片预览 · 3D printing and slicing](#t41-07) | 悬空区域扩大 · More overhang in model |
| 41.08 | [电子元件与原理图识读 · Components and schematics](#t41-08) | 两份引脚标签方向相反 · Pin labels reversed in drawings |
| 41.09 | [电路板布局评审 · PCB layout reviews](#t41-09) | 图中两条路径交叉 · Diagram routes cross |
| 41.10 | [嵌入式软件与传感器 · Embedded software and sensors](#t41-10) | 记录间隔加倍 · Double sampling interval |
| 41.11 | [物联网设备与状态设计 · IoT device states](#t41-11) | 两种状态共用同一图标 · States share a symbol |
| 41.12 | [机器人运动与仿真 · Robot motion and simulation](#t41-12) | 模型边界多一个障碍 · Extra obstacle in model |
| 41.13 | [样机测试与改版记录 · Prototyping and test logs](#t41-13) | 单点故障影响全局 · Single point affects whole |
| 41.14 | [物料清单与版本控制 · Bills of materials and revisions](#t41-14) | 清单漏一项替代件 · Alternative part missing |

<a id="reading"></a>

## 研究怎样改变练习 · Research into practice

先选一篇，写下你愿意借用的一种方法和不能套用的一个结论。把这两句附在高阶提示词后。
Choose a reading. Append one method you can borrow and one inference you would withhold to the advanced prompt.

- [R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　MATE-CAD 在保持参考结构的条件下比较不同描述，关注装配连接和运动关系。 **课堂应用与边界**　核对连接表与外观图。渲染正确无法证明装配或承载合格。
  - MATE-CAD varies descriptions against a fixed reference and examines assembly connections and motion. **Application and limits**　Compare connection records with renders. Appearance cannot establish fit or structural suitability.
- [R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73)　研究比较初学者在并行原型试验前后如何为选择辩护，涉及吸引力、可行性及成本。 **课堂应用与边界**　保存被放弃的版本及触发改动的证据。新手的理由不代表用户偏好。
  - A study considers how novices justify choices before and after parallel prototyping across appeal, feasibility and cost. **Application and limits**　Keep a rejected option and evidence that prompted change. Novice reasoning cannot stand for user preference.

---

<a id="t41-01"></a>

## 41.01　工业设计与产品形态 · Industrial design and form

[本章目录 · Tasks](#tasks)　/　[原课中文](41.md#zh-41-01) · [Original EN](41.md#en-41-01)　/　[课程对读 · Courses](#courses)

**倒角 · Chamfer**　棱边斜切掉锐角的面。 A flat cut that removes a sharp edge.

![倒角 · Chamfer — 棱边斜切掉锐角的面。 A flat cut that removes a sharp edge.](figures/41-01.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 工程设计与快速原型作业 · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)

用手绘和初步尺寸探索构思，再用需求与接口文档连接各组件。 本题用“倒角”检查两视图的倒角尺寸标注。
Explore concepts and rough dimensions by hand and connect components through requirements and interface records. For this exercise, use Chamfer to examine chamfer callouts in both views.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在概念轮廓图上标出直角和切去一角后形成的斜边 | 两视图边角标注不一致 | 两视图的倒角尺寸标注 |
| Mark the right angle and the sloping edge after a corner is cut away | Corner callouts disagree | chamfer callouts in both views |

**初阶 · Beginner**

> 我在做「工业设计与产品形态」。用一个虚构小例子教我什么是“倒角”。在概念轮廓图上标出直角和切去一角后形成的斜边。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Industrial design and form. Teach me “Chamfer” with a small fictional example. Mark the right angle and the sloping edge after a corner is cut away. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「工业设计与产品形态」的倒角。A 版先这样做。在概念轮廓图上标出直角和切去一角后形成的斜边。B 版只改这个条件——两视图边角标注不一致。把变化与不变量分列。提交两视图的倒角尺寸标注。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Chamfer in Industrial design and form. Version A — Mark the right angle and the sloping edge after a corner is cut away. Change only this condition in B — Corner callouts disagree. Compare what changes and what holds. Document chamfer callouts in both views. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以硬件工程师的视角评审「工业设计与产品形态」。材料为[示意图、尺寸、接口与用途]。本题要检查倒角。在概念轮廓图上标出直角和切去一角后形成的斜边。先记录原判断，再引入情境“两视图边角标注不一致”。用极限尺寸或故障状态检查假设，需工程确认的项目保持开放。标明基准、单位和需验证的配合关系，限概念评审。重点复核两视图的倒角尺寸标注。解释取舍时考虑这一点——用斜边和圆弧区分倒角与圆角，避免把两种加工意图混淆。未实测的部分写成待验证假设。

> Review Industrial design and form in the role of the hardware engineer using fictional or redacted material. Use [Drawing, dimensions, interfaces and use]. Focus on Chamfer. Mark the right angle and the sloping edge after a corner is cut away. Record the initial decision before the change “Corner callouts disagree”. Test assumptions against limit dimensions or failure states and flag engineering signoff. Mark references, units and fits to verify in a concept review. Verify chamfer callouts in both views. Justify your decision in light of this observation — Distinguishing a flat bevel from a radius prevents a mix-up in design intent. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

用斜边和圆弧区分倒角与圆角，避免把两种加工意图混淆。
Distinguishing a flat bevel from a radius prevents a mix-up in design intent.

**方法借鉴 · Method transfer**　[R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73)　/　[研究原文 · Source](https://dl.designresearchsociety.org/drs-conference-papers/drs2026/researchpapers/588)

保存被放弃的版本及触发改动的证据。新手的理由不代表用户偏好。 哪一点也适用于“两视图边角标注不一致”的情境？
Keep a rejected option and evidence that prompted change. Novice reasoning cannot stand for user preference. Which part transfers to the variation “Corner callouts disagree”?


---

<a id="t41-02"></a>

## 41.02　人机尺寸与握持体验 · Ergonomics and fit

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C926　工业产品人机尺寸验证 · Ergonomic product trials](prompts/cases-30.md#c926)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-30.md#c926)

> 从[手部尺寸]写握持、触达和姿势样本差异。
>
> Compare grip, reach and posture across [hand sizes].

[本章目录 · Tasks](#tasks)　/　[原课中文](41.md#zh-41-02) · [Original EN](41.md#en-41-02)　/　[课程对读 · Courses](#courses)

**抓握区 · Grip zone**　手掌自然包覆的持握区域。 The area the hand naturally wraps around.

![抓握区 · Grip zone — 手掌自然包覆的持握区域。 The area the hand naturally wraps around.](figures/41-02.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 工程设计与快速原型作业 · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)

用手绘和初步尺寸探索构思，再用需求与接口文档连接各组件。 本题用“抓握区”检查单手接触区域与盲区。
Explore concepts and rough dimensions by hand and connect components through requirements and interface records. For this exercise, use Grip zone to examine one-handed contact and hidden areas.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把按键放在拇指可及的握持区内 | 改为单手观察握持 | 单手接触区域与盲区 |
| Place buttons within thumb reach of the grip zone | One-handed use case | one-handed contact and hidden areas |

**初阶 · Beginner**

> 我在做「人机尺寸与握持体验」。用一个虚构小例子教我什么是“抓握区”。把按键放在拇指可及的握持区内。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Ergonomics and fit. Teach me “Grip zone” with a small fictional example. Place buttons within thumb reach of the grip zone. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「人机尺寸与握持体验」的抓握区。A 版先这样做。把按键放在拇指可及的握持区内。B 版只改这个条件——改为单手观察握持。把变化与不变量分列。提交单手接触区域与盲区。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Grip zone in Ergonomics and fit. Version A — Place buttons within thumb reach of the grip zone. Change only this condition in B — One-handed use case. Compare what changes and what holds. Document one-handed contact and hidden areas. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以硬件工程师的视角评审「人机尺寸与握持体验」。材料为[示意图、尺寸、接口与用途]。本题要检查抓握区。把按键放在拇指可及的握持区内。先记录原判断，再引入情境“改为单手观察握持”。用极限尺寸或故障状态检查假设，需工程确认的项目保持开放。标明基准、单位和需验证的配合关系，限概念评审。重点复核单手接触区域与盲区。解释取舍时考虑这一点——按键太远用户要换手才能操作。未实测的部分写成待验证假设。

> Review Ergonomics and fit in the role of the hardware engineer using fictional or redacted material. Use [Drawing, dimensions, interfaces and use]. Focus on Grip zone. Place buttons within thumb reach of the grip zone. Record the initial decision before the change “One-handed use case”. Test assumptions against limit dimensions or failure states and flag engineering signoff. Mark references, units and fits to verify in a concept review. Verify one-handed contact and hidden areas. Justify your decision in light of this observation — Buttons too far force users to reposition their hand. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

按键太远用户要换手才能操作。
Buttons too far force users to reposition their hand.

**方法借鉴 · Method transfer**　[R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73)　/　[研究原文 · Source](https://dl.designresearchsociety.org/drs-conference-papers/drs2026/researchpapers/588)

保存被放弃的版本及触发改动的证据。新手的理由不代表用户偏好。 哪一点也适用于“改为单手观察握持”的情境？
Keep a rejected option and evidence that prompted change. Novice reasoning cannot stand for user preference. Which part transfers to the variation “One-handed use case”?


---

<a id="t41-03"></a>

## 41.03　计算机辅助设计（CAD） · CAD drafting

[本章目录 · Tasks](#tasks)　/　[原课中文](41.md#zh-41-03) · [Original EN](41.md#en-41-03)　/　[课程对读 · Courses](#courses)

**特征树 · Feature tree**　建模时各步骤的层级记录。 The step-by-step history of model features.

![特征树 · Feature tree — 建模时各步骤的层级记录。 The step-by-step history of model features.](figures/41-03.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 家具制作作业 · Furniture Making](https://ocw.mit.edu/courses/4-296-furniture-making-spring-2005/pages/assignments/)

从家具制作的实物交付推回试样。先给部件标方向，再看装配接口，分开检查比例和配合。 本题用“特征树”检查受尺寸连带影响的特征。
Work backwards from a furniture project to a sample. Mark orientation and inspect interfaces separately from proportions. For this exercise, use Feature tree to examine features downstream of the dimension.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 改底座后检查特征树有无报错 | 上游尺寸被修改 | 受尺寸连带影响的特征 |
| Check the feature tree for errors after editing the base | Upstream dimension changes | features downstream of the dimension |

**初阶 · Beginner**

> 我在做「计算机辅助设计（CAD）」。用一个虚构小例子教我什么是“特征树”。改底座后检查特征树有无报错。指出新手最容易看错的一处，用一句话教我检查。

> I am working on CAD drafting. Teach me “Feature tree” with a small fictional example. Check the feature tree for errors after editing the base. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「计算机辅助设计（CAD）」的特征树。A 版先这样做。改底座后检查特征树有无报错。B 版只改这个条件——上游尺寸被修改。把变化与不变量分列。提交受尺寸连带影响的特征。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Feature tree in CAD drafting. Version A — Check the feature tree for errors after editing the base. Change only this condition in B — Upstream dimension changes. Compare what changes and what holds. Document features downstream of the dimension. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以硬件工程师的视角评审「计算机辅助设计（CAD）」。材料为[示意图、尺寸、接口与用途]。本题要检查特征树。改底座后检查特征树有无报错。先记录原判断，再引入情境“上游尺寸被修改”。用极限尺寸或故障状态检查假设，需工程确认的项目保持开放。标明基准、单位和需验证的配合关系，限概念评审。重点复核受尺寸连带影响的特征。解释取舍时考虑这一点——跳过报错会让后续零件尺寸错乱。未实测的部分写成待验证假设。

> Review CAD drafting in the role of the hardware engineer using fictional or redacted material. Use [Drawing, dimensions, interfaces and use]. Focus on Feature tree. Check the feature tree for errors after editing the base. Record the initial decision before the change “Upstream dimension changes”. Test assumptions against limit dimensions or failure states and flag engineering signoff. Mark references, units and fits to verify in a concept review. Verify features downstream of the dimension. Justify your decision in light of this observation — Ignoring errors corrupts downstream part dimensions. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

跳过报错会让后续零件尺寸错乱。
Ignoring errors corrupts downstream part dimensions.

**方法借鉴 · Method transfer**　[R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　/　[研究原文 · Source](https://arxiv.org/abs/2612.24648)

核对连接表与外观图。渲染正确无法证明装配或承载合格。 哪一点也适用于“上游尺寸被修改”的情境？
Compare connection records with renders. Appearance cannot establish fit or structural suitability. Which part transfers to the variation “Upstream dimension changes”?


---

<a id="t41-04"></a>

## 41.04　零件尺寸与公差标注 · Dimensioning and tolerances

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C927　机械装配公差链分析 · Tolerance stack analysis](prompts/cases-30.md#c927)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-30.md#c927)

> 对[装配图]标尺寸基准、公差方向和最坏组合假设。
>
> Mark datums, tolerance signs and worst-case assumptions on [drawing].

[本章目录 · Tasks](#tasks)　/　[原课中文](41.md#zh-41-04) · [Original EN](41.md#en-41-04)　/　[课程对读 · Courses](#courses)

**配合间隙 · Fit clearance**　两零件之间预留的活动空间。 Intentional space between mating parts.

![配合间隙 · Fit clearance — 两零件之间预留的活动空间。 Intentional space between mating parts.](figures/41-04.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 家具制作作业 · Furniture Making](https://ocw.mit.edu/courses/4-296-furniture-making-spring-2005/pages/assignments/)

从家具制作的实物交付推回试样。先给部件标方向，再看装配接口，分开检查比例和配合。 本题用“配合间隙”检查极限组合下的间隙区间。
Work backwards from a furniture project to a sample. Mark orientation and inspect interfaces separately from proportions. For this exercise, use Fit clearance to examine clearance range at tolerance extremes.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用虚构尺寸将孔径减去轴径，注明是直径差 | 公差取相反极值 | 极限组合下的间隙区间 |
| Subtract the shaft diameter from the bore diameter in a fictional fit | Opposing tolerance extremes | clearance range at tolerance extremes |

**初阶 · Beginner**

> 我在做「零件尺寸与公差标注」。用一个虚构小例子教我什么是“配合间隙”。用虚构尺寸将孔径减去轴径，注明是直径差。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Dimensioning and tolerances. Teach me “Fit clearance” with a small fictional example. Subtract the shaft diameter from the bore diameter in a fictional fit. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「零件尺寸与公差标注」的配合间隙。A 版先这样做。用虚构尺寸将孔径减去轴径，注明是直径差。B 版只改这个条件——公差取相反极值。把变化与不变量分列。提交极限组合下的间隙区间。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Fit clearance in Dimensioning and tolerances. Version A — Subtract the shaft diameter from the bore diameter in a fictional fit. Change only this condition in B — Opposing tolerance extremes. Compare what changes and what holds. Document clearance range at tolerance extremes. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以硬件工程师的视角评审「零件尺寸与公差标注」。材料为[示意图、尺寸、接口与用途]。本题要检查配合间隙。用虚构尺寸将孔径减去轴径，注明是直径差。先记录原判断，再引入情境“公差取相反极值”。用极限尺寸或故障状态检查假设，需工程确认的项目保持开放。标明基准、单位和需验证的配合关系，限概念评审。重点复核极限组合下的间隙区间。解释取舍时考虑这一点——名义差值为正时，极限尺寸组合仍可能改变结果，需另查公差。未实测的部分写成待验证假设。

> Review Dimensioning and tolerances in the role of the hardware engineer using fictional or redacted material. Use [Drawing, dimensions, interfaces and use]. Focus on Fit clearance. Subtract the shaft diameter from the bore diameter in a fictional fit. Record the initial decision before the change “Opposing tolerance extremes”. Test assumptions against limit dimensions or failure states and flag engineering signoff. Mark references, units and fits to verify in a concept review. Verify clearance range at tolerance extremes. Justify your decision in light of this observation — A positive nominal gap may disappear at size limits. Check tolerances separately. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

名义差值为正时，极限尺寸组合仍可能改变结果，需另查公差。
A positive nominal gap may disappear at size limits. Check tolerances separately.

**方法借鉴 · Method transfer**　[R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　/　[研究原文 · Source](https://arxiv.org/abs/2612.24648)

核对连接表与外观图。渲染正确无法证明装配或承载合格。 哪一点也适用于“公差取相反极值”的情境？
Compare connection records with renders. Appearance cannot establish fit or structural suitability. Which part transfers to the variation “Opposing tolerance extremes”?


---

<a id="t41-05"></a>

## 41.05　机械装配与干涉检查 · Assembly and clearance checks

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C928　传动机构运动与干涉仿真 · Mechanism simulation](prompts/cases-30.md#c928)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-30.md#c928)

> 依据[运动草图]列极限位置与潜在干涉，要求仿真截图。
>
> List endpoints and potential clashes for [motion sketch]. Request simulation views.

[本章目录 · Tasks](#tasks)　/　[原课中文](41.md#zh-41-05) · [Original EN](41.md#en-41-05)　/　[课程对读 · Courses](#courses)

**装配体 · Assembly**　多个零件组合成的总成模型。 Multiple parts combined into one model.

![装配体 · Assembly — 多个零件组合成的总成模型。 Multiple parts combined into one model.](figures/41-05.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 家具制作作业 · Furniture Making](https://ocw.mit.edu/courses/4-296-furniture-making-spring-2005/pages/assignments/)

从家具制作的实物交付推回试样。先给部件标方向，再看装配接口，分开检查比例和配合。 本题用“装配体”检查缺少约束后的自由度。
Work backwards from a furniture project to a sample. Mark orientation and inspect interfaces separately from proportions. For this exercise, use Assembly to examine unconstrained degrees of freedom.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 打开装配体做旋转干涉检查 | 装配图缺一个约束 | 缺少约束后的自由度 |
| Open the assembly and run a rotation interference check | One missing constraint | unconstrained degrees of freedom |

**初阶 · Beginner**

> 我在做「机械装配与干涉检查」。用一个虚构小例子教我什么是“装配体”。打开装配体做旋转干涉检查。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Assembly and clearance checks. Teach me “Assembly” with a small fictional example. Open the assembly and run a rotation interference check. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「机械装配与干涉检查」的装配体。A 版先这样做。打开装配体做旋转干涉检查。B 版只改这个条件——装配图缺一个约束。把变化与不变量分列。提交缺少约束后的自由度。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Assembly in Assembly and clearance checks. Version A — Open the assembly and run a rotation interference check. Change only this condition in B — One missing constraint. Compare what changes and what holds. Document unconstrained degrees of freedom. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以硬件工程师的视角评审「机械装配与干涉检查」。材料为[示意图、尺寸、接口与用途]。本题要检查装配体。打开装配体做旋转干涉检查。先记录原判断，再引入情境“装配图缺一个约束”。用极限尺寸或故障状态检查假设，需工程确认的项目保持开放。标明基准、单位和需验证的配合关系，限概念评审。重点复核缺少约束后的自由度。解释取舍时考虑这一点——单看零件看不出运动时互相碰撞。未实测的部分写成待验证假设。

> Review Assembly and clearance checks in the role of the hardware engineer using fictional or redacted material. Use [Drawing, dimensions, interfaces and use]. Focus on Assembly. Open the assembly and run a rotation interference check. Record the initial decision before the change “One missing constraint”. Test assumptions against limit dimensions or failure states and flag engineering signoff. Mark references, units and fits to verify in a concept review. Verify unconstrained degrees of freedom. Justify your decision in light of this observation — Parts look fine alone but collide during motion. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

单看零件看不出运动时互相碰撞。
Parts look fine alone but collide during motion.

**方法借鉴 · Method transfer**　[R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　/　[研究原文 · Source](https://arxiv.org/abs/2612.24648)

核对连接表与外观图。渲染正确无法证明装配或承载合格。 哪一点也适用于“装配图缺一个约束”的情境？
Compare connection records with renders. Appearance cannot establish fit or structural suitability. Which part transfers to the variation “One missing constraint”?


---

<a id="t41-06"></a>

## 41.06　材料选型与成本比较 · Materials and cost trade-offs

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C931　材料选择与可回收性评估 · Materials selection](prompts/cases-30.md#c931)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-30.md#c931)

> 按[选材要求]同时比较性能、成本和回收限制。
>
> Compare performance, cost and recovery for [materials].

[本章目录 · Tasks](#tasks)　/　[原课中文](41.md#zh-41-06) · [Original EN](41.md#en-41-06)　/　[课程对读 · Courses](#courses)

**材料牌号 · Material grade**　标识成分与性能的材料代码。 Code identifying composition and properties.

![材料牌号 · Material grade — 标识成分与性能的材料代码。 Code identifying composition and properties.](figures/41-06.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 工程设计与快速原型作业 · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)

用手绘和初步尺寸探索构思，再用需求与接口文档连接各组件。 本题用“材料牌号”检查完整牌号和规格表出处。
Explore concepts and rough dimensions by hand and connect components through requirements and interface records. For this exercise, use Material grade to examine full grade and specification source.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 按牌号查屈服强度和单价 | 牌号相似但后缀不同 | 完整牌号和规格表出处 |
| Look up yield strength and price by material grade | Grade suffix differs | full grade and specification source |

**初阶 · Beginner**

> 我在做「材料选型与成本比较」。用一个虚构小例子教我什么是“材料牌号”。按牌号查屈服强度和单价。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Materials and cost trade-offs. Teach me “Material grade” with a small fictional example. Look up yield strength and price by material grade. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「材料选型与成本比较」的材料牌号。A 版先这样做。按牌号查屈服强度和单价。B 版只改这个条件——牌号相似但后缀不同。把变化与不变量分列。提交完整牌号和规格表出处。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Material grade in Materials and cost trade-offs. Version A — Look up yield strength and price by material grade. Change only this condition in B — Grade suffix differs. Compare what changes and what holds. Document full grade and specification source. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以硬件工程师的视角评审「材料选型与成本比较」。材料为[示意图、尺寸、接口与用途]。本题要检查材料牌号。按牌号查屈服强度和单价。先记录原判断，再引入情境“牌号相似但后缀不同”。用极限尺寸或故障状态检查假设，需工程确认的项目保持开放。标明基准、单位和需验证的配合关系，限概念评审。重点复核完整牌号和规格表出处。解释取舍时考虑这一点——只看名称会选错强度等级。未实测的部分写成待验证假设。

> Review Materials and cost trade-offs in the role of the hardware engineer using fictional or redacted material. Use [Drawing, dimensions, interfaces and use]. Focus on Material grade. Look up yield strength and price by material grade. Record the initial decision before the change “Grade suffix differs”. Test assumptions against limit dimensions or failure states and flag engineering signoff. Mark references, units and fits to verify in a concept review. Verify full grade and specification source. Justify your decision in light of this observation — Choosing by name alone picks the wrong strength class. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只看名称会选错强度等级。
Choosing by name alone picks the wrong strength class.

**方法借鉴 · Method transfer**　[R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73)　/　[研究原文 · Source](https://dl.designresearchsociety.org/drs-conference-papers/drs2026/researchpapers/588)

保存被放弃的版本及触发改动的证据。新手的理由不代表用户偏好。 哪一点也适用于“牌号相似但后缀不同”的情境？
Keep a rejected option and evidence that prompted change. Novice reasoning cannot stand for user preference. Which part transfers to the variation “Grade suffix differs”?


---

<a id="t41-07"></a>

## 41.07　3D 打印与切片预览 · 3D printing and slicing

[本章目录 · Tasks](#tasks)　/　[原课中文](41.md#zh-41-07) · [Original EN](41.md#en-41-07)　/　[课程对读 · Courses](#courses)

**支撑结构 · Support structure**　悬空部分下方生成的托架。 Generated scaffolding under overhanging areas.

![支撑结构 · Support structure — 悬空部分下方生成的托架。 Generated scaffolding under overhanging areas.](figures/41-07.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 工程设计与快速原型作业 · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)

用手绘和初步尺寸探索构思，再用需求与接口文档连接各组件。 本题用“支撑结构”检查预览中的新增悬空范围。
Explore concepts and rough dimensions by hand and connect components through requirements and interface records. For this exercise, use Support structure to examine new overhang in preview.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 对比两份切片预览，标出接触面数量和不同位置 | 悬空区域扩大 | 预览中的新增悬空范围 |
| Compare two slice previews and mark the number and location of support contacts | More overhang in model | new overhang in preview |

**初阶 · Beginner**

> 我在做「3D 打印与切片预览」。用一个虚构小例子教我什么是“支撑结构”。对比两份切片预览，标出接触面数量和不同位置。指出新手最容易看错的一处，用一句话教我检查。

> I am working on 3D printing and slicing. Teach me “Support structure” with a small fictional example. Compare two slice previews and mark the number and location of support contacts. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「3D 打印与切片预览」的支撑结构。A 版先这样做。对比两份切片预览，标出接触面数量和不同位置。B 版只改这个条件——悬空区域扩大。把变化与不变量分列。提交预览中的新增悬空范围。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Support structure in 3D printing and slicing. Version A — Compare two slice previews and mark the number and location of support contacts. Change only this condition in B — More overhang in model. Compare what changes and what holds. Document new overhang in preview. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以硬件工程师的视角评审「3D 打印与切片预览」。材料为[示意图、尺寸、接口与用途]。本题要检查支撑结构。对比两份切片预览，标出接触面数量和不同位置。先记录原判断，再引入情境“悬空区域扩大”。用极限尺寸或故障状态检查假设，需工程确认的项目保持开放。标明基准、单位和需验证的配合关系，限概念评审。重点复核预览中的新增悬空范围。解释取舍时考虑这一点——支撑太多拆掉会留下疤痕。未实测的部分写成待验证假设。

> Review 3D printing and slicing in the role of the hardware engineer using fictional or redacted material. Use [Drawing, dimensions, interfaces and use]. Focus on Support structure. Compare two slice previews and mark the number and location of support contacts. Record the initial decision before the change “More overhang in model”. Test assumptions against limit dimensions or failure states and flag engineering signoff. Mark references, units and fits to verify in a concept review. Verify new overhang in preview. Justify your decision in light of this observation — Too many supports leave scars when removed. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

支撑太多拆掉会留下疤痕。
Too many supports leave scars when removed.

**方法借鉴 · Method transfer**　[R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73)　/　[研究原文 · Source](https://dl.designresearchsociety.org/drs-conference-papers/drs2026/researchpapers/588)

保存被放弃的版本及触发改动的证据。新手的理由不代表用户偏好。 哪一点也适用于“悬空区域扩大”的情境？
Keep a rejected option and evidence that prompted change. Novice reasoning cannot stand for user preference. Which part transfers to the variation “More overhang in model”?


---

<a id="t41-08"></a>

## 41.08　电子元件与原理图识读 · Components and schematics

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C917　模拟电路与测量误差仿真 · Analog circuit simulation](prompts/cases-29.md#c917)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-29.md#c917)

> 按[模拟电路图]说明输入、响应、容差与误差对照。
>
> Explain input, response and tolerance in [virtual circuit].

[本章目录 · Tasks](#tasks)　/　[原课中文](41.md#zh-41-08) · [Original EN](41.md#en-41-08)　/　[课程对读 · Courses](#courses)

**引脚 · Pin**　芯片上与外部电路连接的端子。 Terminal connecting a chip to external circuitry.

![引脚 · Pin — 芯片上与外部电路连接的端子。 Terminal connecting a chip to external circuitry.](figures/41-08.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 工程设计与快速原型作业 · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)

用手绘和初步尺寸探索构思，再用需求与接口文档连接各组件。 本题用“引脚”检查引脚编号的观察方向。
Explore concepts and rough dimensions by hand and connect components through requirements and interface records. For this exercise, use Pin to examine view orientation for pin numbering.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 按示例元件手册的视图方向核对引脚编号与标签 | 两份引脚标签方向相反 | 引脚编号的观察方向 |
| Check pin numbers and labels against the orientation in the example data sheet | Pin labels reversed in drawings | view orientation for pin numbering |

**初阶 · Beginner**

> 我在做「电子元件与原理图识读」。用一个虚构小例子教我什么是“引脚”。按示例元件手册的视图方向核对引脚编号与标签。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Components and schematics. Teach me “Pin” with a small fictional example. Check pin numbers and labels against the orientation in the example data sheet. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「电子元件与原理图识读」的引脚。A 版先这样做。按示例元件手册的视图方向核对引脚编号与标签。B 版只改这个条件——两份引脚标签方向相反。把变化与不变量分列。提交引脚编号的观察方向。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Pin in Components and schematics. Version A — Check pin numbers and labels against the orientation in the example data sheet. Change only this condition in B — Pin labels reversed in drawings. Compare what changes and what holds. Document view orientation for pin numbering. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以硬件工程师的视角评审「电子元件与原理图识读」。材料为[示意图、尺寸、接口与用途]。本题要检查引脚。按示例元件手册的视图方向核对引脚编号与标签。先记录原判断，再引入情境“两份引脚标签方向相反”。用极限尺寸或故障状态检查假设，需工程确认的项目保持开放。标明基准、单位和需验证的配合关系，限概念评审。重点复核引脚编号的观察方向。解释取舍时考虑这一点——接反引脚可能烧坏芯片。未实测的部分写成待验证假设。

> Review Components and schematics in the role of the hardware engineer using fictional or redacted material. Use [Drawing, dimensions, interfaces and use]. Focus on Pin. Check pin numbers and labels against the orientation in the example data sheet. Record the initial decision before the change “Pin labels reversed in drawings”. Test assumptions against limit dimensions or failure states and flag engineering signoff. Mark references, units and fits to verify in a concept review. Verify view orientation for pin numbering. Justify your decision in light of this observation — Reversed pins can destroy the chip. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

接反引脚可能烧坏芯片。
Reversed pins can destroy the chip.

**方法借鉴 · Method transfer**　[R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　/　[研究原文 · Source](https://arxiv.org/abs/2612.24648)

核对连接表与外观图。渲染正确无法证明装配或承载合格。 哪一点也适用于“两份引脚标签方向相反”的情境？
Compare connection records with renders. Appearance cannot establish fit or structural suitability. Which part transfers to the variation “Pin labels reversed in drawings”?


---

<a id="t41-09"></a>

## 41.09　电路板布局评审 · PCB layout reviews

[本章目录 · Tasks](#tasks)　/　[原课中文](41.md#zh-41-09) · [Original EN](41.md#en-41-09)　/　[课程对读 · Courses](#courses)

**走线 · Trace**　铜箔上连接元件的导电路径。 Conductive copper path linking components.

![走线 · Trace — 铜箔上连接元件的导电路径。 Conductive copper path linking components.](figures/41-09.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 工程设计与快速原型作业 · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)

用手绘和初步尺寸探索构思，再用需求与接口文档连接各组件。 本题用“走线”检查交叉处的连接标记。
Explore concepts and rough dimensions by hand and connect components through requirements and interface records. For this exercise, use Trace to examine connection marking at the crossing.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在概念图中用不同线型区分两条走线的起点与终点 | 图中两条路径交叉 | 交叉处的连接标记 |
| Distinguish two traces by line style and mark their endpoints in a concept drawing | Diagram routes cross | connection marking at the crossing |

**初阶 · Beginner**

> 我在做「电路板布局评审」。用一个虚构小例子教我什么是“走线”。在概念图中用不同线型区分两条走线的起点与终点。指出新手最容易看错的一处，用一句话教我检查。

> I am working on PCB layout reviews. Teach me “Trace” with a small fictional example. Distinguish two traces by line style and mark their endpoints in a concept drawing. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「电路板布局评审」的走线。A 版先这样做。在概念图中用不同线型区分两条走线的起点与终点。B 版只改这个条件——图中两条路径交叉。把变化与不变量分列。提交交叉处的连接标记。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Trace in PCB layout reviews. Version A — Distinguish two traces by line style and mark their endpoints in a concept drawing. Change only this condition in B — Diagram routes cross. Compare what changes and what holds. Document connection marking at the crossing. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以硬件工程师的视角评审「电路板布局评审」。材料为[示意图、尺寸、接口与用途]。本题要检查走线。在概念图中用不同线型区分两条走线的起点与终点。先记录原判断，再引入情境“图中两条路径交叉”。用极限尺寸或故障状态检查假设，需工程确认的项目保持开放。标明基准、单位和需验证的配合关系，限概念评审。重点复核交叉处的连接标记。解释取舍时考虑这一点——串扰会让信号抖动误触发。未实测的部分写成待验证假设。

> Review PCB layout reviews in the role of the hardware engineer using fictional or redacted material. Use [Drawing, dimensions, interfaces and use]. Focus on Trace. Distinguish two traces by line style and mark their endpoints in a concept drawing. Record the initial decision before the change “Diagram routes cross”. Test assumptions against limit dimensions or failure states and flag engineering signoff. Mark references, units and fits to verify in a concept review. Verify connection marking at the crossing. Justify your decision in light of this observation — Crosstalk causes signal jitter and false triggers. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

串扰会让信号抖动误触发。
Crosstalk causes signal jitter and false triggers.

**方法借鉴 · Method transfer**　[R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　/　[研究原文 · Source](https://arxiv.org/abs/2612.24648)

核对连接表与外观图。渲染正确无法证明装配或承载合格。 哪一点也适用于“图中两条路径交叉”的情境？
Compare connection records with renders. Appearance cannot establish fit or structural suitability. Which part transfers to the variation “Diagram routes cross”?


---

<a id="t41-10"></a>

## 41.10　嵌入式软件与传感器 · Embedded software and sensors

[本章目录 · Tasks](#tasks)　/　[原课中文](41.md#zh-41-10) · [Original EN](41.md#en-41-10)　/　[课程对读 · Courses](#courses)

**采样率 · Sample rate**　每秒读取传感器的次数。 Readings taken per second.

![采样率 · Sample rate — 每秒读取传感器的次数。 Readings taken per second.](figures/41-10.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 工程设计与快速原型作业 · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)

用手绘和初步尺寸探索构思，再用需求与接口文档连接各组件。 本题用“采样率”检查相同时间内记录的样本数。
Explore concepts and rough dimensions by hand and connect components through requirements and interface records. For this exercise, use Sample rate to examine sample counts over equal time.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 数出一秒时间窗内的读数，比较两段记录的采样率 | 记录间隔加倍 | 相同时间内记录的样本数 |
| Count readings in one-second windows and compare sample rates | Double sampling interval | sample counts over equal time |

**初阶 · Beginner**

> 我在做「嵌入式软件与传感器」。用一个虚构小例子教我什么是“采样率”。数出一秒时间窗内的读数，比较两段记录的采样率。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Embedded software and sensors. Teach me “Sample rate” with a small fictional example. Count readings in one-second windows and compare sample rates. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「嵌入式软件与传感器」的采样率。A 版先这样做。数出一秒时间窗内的读数，比较两段记录的采样率。B 版只改这个条件——记录间隔加倍。把变化与不变量分列。提交相同时间内记录的样本数。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Sample rate in Embedded software and sensors. Version A — Count readings in one-second windows and compare sample rates. Change only this condition in B — Double sampling interval. Compare what changes and what holds. Document sample counts over equal time. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以硬件工程师的视角评审「嵌入式软件与传感器」。材料为[示意图、尺寸、接口与用途]。本题要检查采样率。数出一秒时间窗内的读数，比较两段记录的采样率。先记录原判断，再引入情境“记录间隔加倍”。用极限尺寸或故障状态检查假设，需工程确认的项目保持开放。标明基准、单位和需验证的配合关系，限概念评审。重点复核相同时间内记录的样本数。解释取舍时考虑这一点——采样太低会漏掉快速振动。未实测的部分写成待验证假设。

> Review Embedded software and sensors in the role of the hardware engineer using fictional or redacted material. Use [Drawing, dimensions, interfaces and use]. Focus on Sample rate. Count readings in one-second windows and compare sample rates. Record the initial decision before the change “Double sampling interval”. Test assumptions against limit dimensions or failure states and flag engineering signoff. Mark references, units and fits to verify in a concept review. Verify sample counts over equal time. Justify your decision in light of this observation — Low sampling misses rapid vibration events. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

采样太低会漏掉快速振动。
Low sampling misses rapid vibration events.

**方法借鉴 · Method transfer**　[R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　/　[研究原文 · Source](https://arxiv.org/abs/2612.24648)

核对连接表与外观图。渲染正确无法证明装配或承载合格。 哪一点也适用于“记录间隔加倍”的情境？
Compare connection records with renders. Appearance cannot establish fit or structural suitability. Which part transfers to the variation “Double sampling interval”?


---

<a id="t41-11"></a>

## 41.11　物联网设备与状态设计 · IoT device states

[本章目录 · Tasks](#tasks)　/　[原课中文](41.md#zh-41-11) · [Original EN](41.md#en-41-11)　/　[课程对读 · Courses](#courses)

**状态指示 · Status indication**　用灯光或声音传达设备状态。 Light or sound showing device condition.

![状态指示 · Status indication — 用灯光或声音传达设备状态。 Light or sound showing device condition.](figures/41-11.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 工程设计与快速原型作业 · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)

用手绘和初步尺寸探索构思，再用需求与接口文档连接各组件。 本题用“状态指示”检查同图标下补充的文字状态。
Explore concepts and rough dimensions by hand and connect components through requirements and interface records. For this exercise, use Status indication to examine text differentiating shared icons.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用文字和图形区分在线、离线和未知三种状态 | 两种状态共用同一图标 | 同图标下补充的文字状态 |
| Distinguish online, offline and unknown states with text and icons | States share a symbol | text differentiating shared icons |

**初阶 · Beginner**

> 我在做「物联网设备与状态设计」。用一个虚构小例子教我什么是“状态指示”。用文字和图形区分在线、离线和未知三种状态。指出新手最容易看错的一处，用一句话教我检查。

> I am working on IoT device states. Teach me “Status indication” with a small fictional example. Distinguish online, offline and unknown states with text and icons. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「物联网设备与状态设计」的状态指示。A 版先这样做。用文字和图形区分在线、离线和未知三种状态。B 版只改这个条件——两种状态共用同一图标。把变化与不变量分列。提交同图标下补充的文字状态。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Status indication in IoT device states. Version A — Distinguish online, offline and unknown states with text and icons. Change only this condition in B — States share a symbol. Compare what changes and what holds. Document text differentiating shared icons. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以硬件工程师的视角评审「物联网设备与状态设计」。材料为[示意图、尺寸、接口与用途]。本题要检查状态指示。用文字和图形区分在线、离线和未知三种状态。先记录原判断，再引入情境“两种状态共用同一图标”。用极限尺寸或故障状态检查假设，需工程确认的项目保持开放。标明基准、单位和需验证的配合关系，限概念评审。重点复核同图标下补充的文字状态。解释取舍时考虑这一点——没有反馈用户不知道设备已断开。未实测的部分写成待验证假设。

> Review IoT device states in the role of the hardware engineer using fictional or redacted material. Use [Drawing, dimensions, interfaces and use]. Focus on Status indication. Distinguish online, offline and unknown states with text and icons. Record the initial decision before the change “States share a symbol”. Test assumptions against limit dimensions or failure states and flag engineering signoff. Mark references, units and fits to verify in a concept review. Verify text differentiating shared icons. Justify your decision in light of this observation — Without feedback users cannot tell the device is offline. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

没有反馈用户不知道设备已断开。
Without feedback users cannot tell the device is offline.

**方法借鉴 · Method transfer**　[R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　/　[研究原文 · Source](https://arxiv.org/abs/2612.24648)

核对连接表与外观图。渲染正确无法证明装配或承载合格。 哪一点也适用于“两种状态共用同一图标”的情境？
Compare connection records with renders. Appearance cannot establish fit or structural suitability. Which part transfers to the variation “States share a symbol”?


---

<a id="t41-12"></a>

## 41.12　机器人运动与仿真 · Robot motion and simulation

[本章目录 · Tasks](#tasks)　/　[原课中文](41.md#zh-41-12) · [Original EN](41.md#en-41-12)　/　[课程对读 · Courses](#courses)

**工作包络 · Workspace envelope**　末端执行器可达的空间范围。 Reachable volume of the end effector.

![工作包络 · Workspace envelope — 末端执行器可达的空间范围。 Reachable volume of the end effector.](figures/41-12.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 工程设计与快速原型作业 · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)

用手绘和初步尺寸探索构思，再用需求与接口文档连接各组件。 本题用“工作包络”检查模拟包络与障碍重叠位置。
Explore concepts and rough dimensions by hand and connect components through requirements and interface records. For this exercise, use Workspace envelope to examine simulated envelope overlap.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在仿真图上区分可达范围内外的两个标记点 | 模型边界多一个障碍 | 模拟包络与障碍重叠位置 |
| Distinguish simulated targets inside and outside the reach envelope | Extra obstacle in model | simulated envelope overlap |

**初阶 · Beginner**

> 我在做「机器人运动与仿真」。用一个虚构小例子教我什么是“工作包络”。在仿真图上区分可达范围内外的两个标记点。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Robot motion and simulation. Teach me “Workspace envelope” with a small fictional example. Distinguish simulated targets inside and outside the reach envelope. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「机器人运动与仿真」的工作包络。A 版先这样做。在仿真图上区分可达范围内外的两个标记点。B 版只改这个条件——模型边界多一个障碍。把变化与不变量分列。提交模拟包络与障碍重叠位置。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Workspace envelope in Robot motion and simulation. Version A — Distinguish simulated targets inside and outside the reach envelope. Change only this condition in B — Extra obstacle in model. Compare what changes and what holds. Document simulated envelope overlap. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以硬件工程师的视角评审「机器人运动与仿真」。材料为[示意图、尺寸、接口与用途]。本题要检查工作包络。在仿真图上区分可达范围内外的两个标记点。先记录原判断，再引入情境“模型边界多一个障碍”。用极限尺寸或故障状态检查假设，需工程确认的项目保持开放。标明基准、单位和需验证的配合关系，限概念评审。重点复核模拟包络与障碍重叠位置。解释取舍时考虑这一点——几何可达性无法单独证明路径无碰撞，还需检查姿态和障碍。未实测的部分写成待验证假设。

> Review Robot motion and simulation in the role of the hardware engineer using fictional or redacted material. Use [Drawing, dimensions, interfaces and use]. Focus on Workspace envelope. Distinguish simulated targets inside and outside the reach envelope. Record the initial decision before the change “Extra obstacle in model”. Test assumptions against limit dimensions or failure states and flag engineering signoff. Mark references, units and fits to verify in a concept review. Verify simulated envelope overlap. Justify your decision in light of this observation — Reach alone does not establish a collision-free path. Orientation and obstacles still matter. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

几何可达性无法单独证明路径无碰撞，还需检查姿态和障碍。
Reach alone does not establish a collision-free path. Orientation and obstacles still matter.

**方法借鉴 · Method transfer**　[R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　/　[研究原文 · Source](https://arxiv.org/abs/2612.24648)

核对连接表与外观图。渲染正确无法证明装配或承载合格。 哪一点也适用于“模型边界多一个障碍”的情境？
Compare connection records with renders. Appearance cannot establish fit or structural suitability. Which part transfers to the variation “Extra obstacle in model”?


---

<a id="t41-13"></a>

## 41.13　样机测试与改版记录 · Prototyping and test logs

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C919　硬件在环测试台仿真 · Hardware-in-the-loop test model](prompts/cases-29.md#c919)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-29.md#c919)

> 由[模拟接口]构造正常、延迟与失联三组预期日志。
>
> Draft expected logs for normal, delayed and missing [signals].

[本章目录 · Tasks](#tasks)　/　[原课中文](41.md#zh-41-13) · [Original EN](41.md#en-41-13)　/　[课程对读 · Courses](#courses)

**失效模式 · Failure mode**　样机损坏的具体表现方式。 Specific way a prototype fails.

![失效模式 · Failure mode — 样机损坏的具体表现方式。 Specific way a prototype fails.](figures/41-13.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 工程设计与快速原型作业 · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)

用手绘和初步尺寸探索构思，再用需求与接口文档连接各组件。 本题用“失效模式”检查故障影响的下游功能。
Explore concepts and rough dimensions by hand and connect components through requirements and interface records. For this exercise, use Failure mode to examine downstream functions affected.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 记录断裂位置并拍照存档 | 单点故障影响全局 | 故障影响的下游功能 |
| Record the fracture location with photos | Single point affects whole | downstream functions affected |

**初阶 · Beginner**

> 我在做「样机测试与改版记录」。用一个虚构小例子教我什么是“失效模式”。记录断裂位置并拍照存档。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Prototyping and test logs. Teach me “Failure mode” with a small fictional example. Record the fracture location with photos. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「样机测试与改版记录」的失效模式。A 版先这样做。记录断裂位置并拍照存档。B 版只改这个条件——单点故障影响全局。把变化与不变量分列。提交故障影响的下游功能。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Failure mode in Prototyping and test logs. Version A — Record the fracture location with photos. Change only this condition in B — Single point affects whole. Compare what changes and what holds. Document downstream functions affected. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以硬件工程师的视角评审「样机测试与改版记录」。材料为[示意图、尺寸、接口与用途]。本题要检查失效模式。记录断裂位置并拍照存档。先记录原判断，再引入情境“单点故障影响全局”。用极限尺寸或故障状态检查假设，需工程确认的项目保持开放。标明基准、单位和需验证的配合关系，限概念评审。重点复核故障影响的下游功能。解释取舍时考虑这一点——不记录就无法判断改版是否有效。未实测的部分写成待验证假设。

> Review Prototyping and test logs in the role of the hardware engineer using fictional or redacted material. Use [Drawing, dimensions, interfaces and use]. Focus on Failure mode. Record the fracture location with photos. Record the initial decision before the change “Single point affects whole”. Test assumptions against limit dimensions or failure states and flag engineering signoff. Mark references, units and fits to verify in a concept review. Verify downstream functions affected. Justify your decision in light of this observation — Without records you cannot judge if the redesign worked. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

不记录就无法判断改版是否有效。
Without records you cannot judge if the redesign worked.

**方法借鉴 · Method transfer**　[R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73)　/　[研究原文 · Source](https://dl.designresearchsociety.org/drs-conference-papers/drs2026/researchpapers/588)

保存被放弃的版本及触发改动的证据。新手的理由不代表用户偏好。 哪一点也适用于“单点故障影响全局”的情境？
Keep a rejected option and evidence that prompted change. Novice reasoning cannot stand for user preference. Which part transfers to the variation “Single point affects whole”?


---

<a id="t41-14"></a>

## 41.14　物料清单与版本控制 · Bills of materials and revisions

[本章目录 · Tasks](#tasks)　/　[原课中文](41.md#zh-41-14) · [Original EN](41.md#en-41-14)　/　[课程对读 · Courses](#courses)

**物料清单 · Bill of materials**　列出所有零件数量的清单。 List of all parts with quantities.

![物料清单 · Bill of materials — 列出所有零件数量的清单。 List of all parts with quantities.](figures/41-14.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 工程设计与快速原型作业 · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)

用手绘和初步尺寸探索构思，再用需求与接口文档连接各组件。 本题用“物料清单”检查替代件编号和适用版本。
Explore concepts and rough dimensions by hand and connect components through requirements and interface records. For this exercise, use Bill of materials to examine substitute ID and applicable version.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 更新清单后核对版本号 | 清单漏一项替代件 | 替代件编号和适用版本 |
| Verify the version number after updating the list | Alternative part missing | substitute ID and applicable version |

**初阶 · Beginner**

> 我在做「物料清单与版本控制」。用一个虚构小例子教我什么是“物料清单”。更新清单后核对版本号。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Bills of materials and revisions. Teach me “Bill of materials” with a small fictional example. Verify the version number after updating the list. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「物料清单与版本控制」的物料清单。A 版先这样做。更新清单后核对版本号。B 版只改这个条件——清单漏一项替代件。把变化与不变量分列。提交替代件编号和适用版本。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Bill of materials in Bills of materials and revisions. Version A — Verify the version number after updating the list. Change only this condition in B — Alternative part missing. Compare what changes and what holds. Document substitute ID and applicable version. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以硬件工程师的视角评审「物料清单与版本控制」。材料为[示意图、尺寸、接口与用途]。本题要检查物料清单。更新清单后核对版本号。先记录原判断，再引入情境“清单漏一项替代件”。用极限尺寸或故障状态检查假设，需工程确认的项目保持开放。标明基准、单位和需验证的配合关系，限概念评审。重点复核替代件编号和适用版本。解释取舍时考虑这一点——旧清单会漏买新增零件。未实测的部分写成待验证假设。

> Review Bills of materials and revisions in the role of the hardware engineer using fictional or redacted material. Use [Drawing, dimensions, interfaces and use]. Focus on Bill of materials. Verify the version number after updating the list. Record the initial decision before the change “Alternative part missing”. Test assumptions against limit dimensions or failure states and flag engineering signoff. Mark references, units and fits to verify in a concept review. Verify substitute ID and applicable version. Justify your decision in light of this observation — An old list omits newly added parts. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

旧清单会漏买新增零件。
An old list omits newly added parts.

**方法借鉴 · Method transfer**　[R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　/　[研究原文 · Source](https://arxiv.org/abs/2612.24648)

核对连接表与外观图。渲染正确无法证明装配或承载合格。 哪一点也适用于“清单漏一项替代件”的情境？
Compare connection records with renders. Appearance cannot establish fit or structural suitability. Which part transfers to the variation “Alternative part missing”?

[回到本章 · Top](#start)　/　[全部工作室 · All studios](STUDIOS.md)　/　[**42　生产制造与质量管理 · Manufacturing & quality**](studio-42.md)
