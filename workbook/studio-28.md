<a id="start"></a>

# 28　数理、自然科学与科普 · Math & natural sciences　/　工作室 · Studio

[全部工作室 · All studios](STUDIOS.md)　/　[原分区 · Original](28.md)　/　[14 项练习 · Labs](#tasks)　/　[研究 · Research](#reading)　/　[评分 · Review](STUDIOS.md#review)

**数量级 · Scale**　遮住图底的结论，先写下 A、B 分别支持什么判断。
Cover the conclusion. What can you infer from A and B separately?

![数量级 · Scale — 2.5 m · 250 cm · A 以米记 · Metres · B 以厘米记 · Centimetres · 统一单位后再判断有没有变化。 · Convert units before inferring change.](figures/studio-28.png)

<a id="courses"></a>

## 两份资料怎样一起用 · Reading two teaching resources together

**麻省理工学院物理系 · MIT Physics**　[高年级实验课大纲 · Junior Lab syllabus](https://ocw.mit.edu/courses/8-13-14-experimental-physics-i-ii-junior-lab-fall-2016-spring-2017/pages/syllabus/)

将物理实验、数据解释和实验成果的交流结合起来。
Combine experiments, interpretation and communication of results.

**加州大学伯克利分校 Data 8 · UC Berkeley Data 8**　[配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。
Link computation to inference, experiments and causal questions.

**课程分析 · Analysis**

实验课追问量是怎么测到的，数据课追问能从样本推到哪里。分别标出测量误差和抽样限制。
The lab asks how quantities were measured. Data science asks how far they generalise. Mark measurement and sampling limits separately.

**课堂评议 · Critique**

给出同一份课堂数据的两种解释。哪种测量误差会同时影响它们，怎样在另一张图上看出来？
Interpret one classroom dataset in two ways. What measurement error could affect both and how might a different plot expose it?

**两轮提交 · Two submissions**

1. 先画概念关系，再用小例子说明符号与量的含义。
   Sketch the relationship and use a small example to unpack symbols and quantities.
2. 用量纲、边界或反例检验解释，说明模型简化了什么。
   Check units, boundaries or a counterexample and identify what the model leaves out.

本页的变式、数据和评议由本项目设计。图示用于理解术语，练习可以另换场景。研究只提供方法参考。
The variants, data and critiques are original teaching examples. Diagrams illustrate concepts and may use a different scene. Readings inform the method.

<a id="tasks"></a>

## 选一项练习 · Choose a lab

| ID | 任务 · Task | 只改一件事 · Change one condition |
| --- | --- | --- |
| 28.01 | [代数与函数图像 · Algebra and function plots](#t28-01) | 原点移动 · Origin shifts |
| 28.02 | [几何作图与空间想象 · Geometry and spatial reasoning](#t28-02) | 去掉一条辅助线 · Auxiliary line removed |
| 28.03 | [微积分与线性代数直觉 · Calculus and linear algebra intuition](#t28-03) | 单个变量尺度扩大十倍 · One scale multiplied by ten |
| 28.04 | [概率与统计模拟 · Probability and statistics simulations](#t28-04) | 两次随机种子不同 · Random seed changes |
| 28.05 | [力学受力图与运动分析 · Force diagrams and motion](#t28-05) | 多一个接触点 · New contact point |
| 28.06 | [电磁与波动概念 · Electricity and waves](#t28-06) | 时间轴平移 · Time axis shifted |
| 28.07 | [化学方程式与分子结构识读 · Chemical equations and molecular diagrams](#t28-07) | 同元素位于不同化合物 · Same element, different compounds |
| 28.08 | [生命科学概念图 · Life science concept maps](#t28-08) | 反馈滞后一轮 · Feedback lags by one step |
| 28.09 | [天文观测与星图 · Astronomy and sky maps](#t28-09) | 改换观测日期 · Observation date changes |
| 28.10 | [地质、地理与地形判读 · Geology and terrain](#t28-10) | 等高距加倍 · Contour interval doubles |
| 28.11 | [气象数据与气候图 · Weather and climate charts](#t28-11) | 去掉一处气压标签 · Pressure label missing |
| 28.12 | [科学史与发现过程 · History of science](#t28-12) | 结果同时符合两种假说 · Two hypotheses fit |
| 28.13 | [单位换算与数量级估算 · Units and orders of magnitude](#t28-13) | 单位前缀改变 · Unit prefix changes |
| 28.14 | [虚拟科学演示与读图练习 · Virtual demonstrations and diagram reading](#t28-14) | 滑块移至端点 · Slider at endpoint |

<a id="reading"></a>

## 研究怎样改变练习 · Research into practice

先选一篇，写下你愿意借用的一种方法和不能套用的一个结论。把这两句附在高阶提示词后。
Choose a reading. Append one method you can borrow and one inference you would withhold to the advanced prompt.

- [R28 科学过程读图 · Scientific observations](STUDIO-RESEARCH.md#r28)　InSitu-Bench 用三百多段实验视频和 1,451 个专家复核问题考察模型对过程变化的理解。 **课堂应用与边界**　只读已给出的非敏感课堂图表，区分看到的变化和推测的机制。基准成绩不说明现实实验的可靠性。
  - InSitu-Bench tests process understanding using over 300 videos and 1,451 expert-checked questions. **Application and limits**　Interpret supplied classroom graphs and separate observation from mechanism. Model scores cannot certify real experiments.
- [R04 即时学习 · Immediate learning](STUDIO-RESEARCH.md#r04)　一项针对 194 名大学物理学生的随机实验比较专门设计的 AI 辅导和课堂主动学习，辅导组在该任务上学习增益较大。 **课堂应用与边界**　加一道延迟迁移题。原任务的增益不能保证跨学科长期保持。
  - A randomised comparison with 194 physics students found greater gains for a purpose-built tutor than classroom active learning on the studied lessons. **Application and limits**　Add a delayed transfer task. Retention across disciplines remains open.
- [R29 历史概念测量 · Historical constructs](STUDIO-RESEARCH.md#r29)　HistCaliper 以学者校准和史料回溯处理长时段历史概念的量化问题。 **课堂应用与边界**　抽查两个时代的同一词。频次变化可能源于存档范围和词义漂移。
  - HistCaliper brings scholarly calibration and source tracing to quantifying historical concepts over time. **Application and limits**　Check the same term in two periods. Coverage and semantic drift can affect frequency.

---

<a id="t28-01"></a>

## 28.01　代数与函数图像 · Algebra and function plots

[本章目录 · Tasks](#tasks)　/　[原课中文](28.md#zh-28-01) · [Original EN](28.md#en-28-01)　/　[课程对读 · Courses](#courses)

**零点 · Zero**　函数值等于零的横坐标位置。 x-value where the function equals zero.

![零点 · Zero — 函数值等于零的横坐标位置。 x-value where the function equals zero.](figures/28-01.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“零点”检查平移后零点坐标。
Link computation to inference, experiments and causal questions. For this exercise, use Zero to examine translated root coordinates.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 找出 y=x² 与横轴相接的点，包括只相切不穿过的点 | 原点移动 | 平移后零点坐标 |
| Find where y=x² meets the axis, including a touch without a crossing | Origin shifts | translated root coordinates |

**初阶 · Beginner**

> 我在做「代数与函数图像」。用一个虚构小例子教我什么是“零点”。找出 y=x² 与横轴相接的点，包括只相切不穿过的点。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Algebra and function plots. Teach me “Zero” with a small fictional example. Find where y=x² meets the axis, including a touch without a crossing. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「代数与函数图像」的零点。A 版先这样做。找出 y=x² 与横轴相接的点，包括只相切不穿过的点。B 版只改这个条件——原点移动。把变化与不变量分列。提交平移后零点坐标。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Zero in Algebra and function plots. Version A — Find where y=x² meets the axis, including a touch without a crossing. Change only this condition in B — Origin shifts. Compare what changes and what holds. Document translated root coordinates. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以科学教师的视角评审「代数与函数图像」。材料为[年级、原题或观察、已知条件]。本题要检查零点。找出 y=x² 与横轴相接的点，包括只相切不穿过的点。先记录原判断，再引入情境“原点移动”。用量纲、边界或反例检验解释，说明模型简化了什么。先画概念关系，再用小例子说明符号与量的含义。重点复核平移后零点坐标。解释取舍时考虑这一点——只数穿过横轴的次数会漏掉 x=0 这样的偶重根。未实测的部分写成待验证假设。

> Review Algebra and function plots in the role of the science teacher using fictional or redacted material. Use [Level, problem or observation and known conditions]. Focus on Zero. Find where y=x² meets the axis, including a touch without a crossing. Record the initial decision before the change “Origin shifts”. Check units, boundaries or a counterexample and identify what the model leaves out. Sketch the relationship and use a small example to unpack symbols and quantities. Verify translated root coordinates. Justify your decision in light of this observation — Counting only crossings misses even-multiplicity roots such as x=0. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只数穿过横轴的次数会漏掉 x=0 这样的偶重根。
Counting only crossings misses even-multiplicity roots such as x=0.

**方法借鉴 · Method transfer**　[R04 即时学习 · Immediate learning](STUDIO-RESEARCH.md#r04)　/　[研究原文 · Source](https://www.nature.com/articles/s41598-025-97652-6)

加一道延迟迁移题。原任务的增益不能保证跨学科长期保持。 哪一点也适用于“原点移动”的情境？
Add a delayed transfer task. Retention across disciplines remains open. Which part transfers to the variation “Origin shifts”?


---

<a id="t28-02"></a>

## 28.02　几何作图与空间想象 · Geometry and spatial reasoning

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C888　交互式几何与证明作图 · Interactive geometry proofs](prompts/cases-27.md#c888)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-27.md#c888)

> 根据[几何命题]区分已知、辅助线与待证明结论，要求反例检查。
>
> Separate givens, constructions and claims in [geometry]. Test counterexamples.

[本章目录 · Tasks](#tasks)　/　[原课中文](28.md#zh-28-02) · [Original EN](28.md#en-28-02)　/　[课程对读 · Courses](#courses)

**辅助线 · Construction line**　为证明而添加的非原图线段。 Extra segment added for proof.

![辅助线 · Construction line — 为证明而添加的非原图线段。 Extra segment added for proof.](figures/28-02.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“辅助线”检查失去推导依据的角或边。
Link computation to inference, experiments and causal questions. For this exercise, use Construction line to examine angle or side losing its derivation.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 连接矩形的一对对角顶点，在两侧标出相等的边 | 去掉一条辅助线 | 失去推导依据的角或边 |
| Draw a diagonal of a rectangle and mark matching sides | Auxiliary line removed | angle or side losing its derivation |

**初阶 · Beginner**

> 我在做「几何作图与空间想象」。用一个虚构小例子教我什么是“辅助线”。连接矩形的一对对角顶点，在两侧标出相等的边。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Geometry and spatial reasoning. Teach me “Construction line” with a small fictional example. Draw a diagonal of a rectangle and mark matching sides. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「几何作图与空间想象」的辅助线。A 版先这样做。连接矩形的一对对角顶点，在两侧标出相等的边。B 版只改这个条件——去掉一条辅助线。把变化与不变量分列。提交失去推导依据的角或边。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Construction line in Geometry and spatial reasoning. Version A — Draw a diagonal of a rectangle and mark matching sides. Change only this condition in B — Auxiliary line removed. Compare what changes and what holds. Document angle or side losing its derivation. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以科学教师的视角评审「几何作图与空间想象」。材料为[年级、原题或观察、已知条件]。本题要检查辅助线。连接矩形的一对对角顶点，在两侧标出相等的边。先记录原判断，再引入情境“去掉一条辅助线”。用量纲、边界或反例检验解释，说明模型简化了什么。先画概念关系，再用小例子说明符号与量的含义。重点复核失去推导依据的角或边。解释取舍时考虑这一点——两组对边分别相等，加上公共边就能按三边对应证明全等。未实测的部分写成待验证假设。

> Review Geometry and spatial reasoning in the role of the science teacher using fictional or redacted material. Use [Level, problem or observation and known conditions]. Focus on Construction line. Draw a diagonal of a rectangle and mark matching sides. Record the initial decision before the change “Auxiliary line removed”. Check units, boundaries or a counterexample and identify what the model leaves out. Sketch the relationship and use a small example to unpack symbols and quantities. Verify angle or side losing its derivation. Justify your decision in light of this observation — Each pair of opposite sides is equal and the diagonal is shared, so SSS applies. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

两组对边分别相等，加上公共边就能按三边对应证明全等。
Each pair of opposite sides is equal and the diagonal is shared, so SSS applies.

**方法借鉴 · Method transfer**　[R04 即时学习 · Immediate learning](STUDIO-RESEARCH.md#r04)　/　[研究原文 · Source](https://www.nature.com/articles/s41598-025-97652-6)

加一道延迟迁移题。原任务的增益不能保证跨学科长期保持。 哪一点也适用于“去掉一条辅助线”的情境？
Add a delayed transfer task. Retention across disciplines remains open. Which part transfers to the variation “Auxiliary line removed”?


---

<a id="t28-03"></a>

## 28.03　微积分与线性代数直觉 · Calculus and linear algebra intuition

[本章目录 · Tasks](#tasks)　/　[原课中文](28.md#zh-28-03) · [Original EN](28.md#en-28-03)　/　[课程对读 · Courses](#courses)

**梯度 · Gradient**　各偏导数组成的向量，非零时指向局部上升最快的方向。 Vector of partial derivatives pointing steepest uphill when nonzero.

![梯度 · Gradient — 各偏导数组成的向量，非零时指向局部上升最快的方向。 Vector of partial derivatives pointing steepest uphill when nonzero.](figures/28-03.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“梯度”检查缩放前后对应偏导数。
Link computation to inference, experiments and causal questions. For this exercise, use Gradient to examine partial derivative under rescaling.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 沿等高线法向画箭头表示上升方向 | 单个变量尺度扩大十倍 | 缩放前后对应偏导数 |
| Draw arrows normal to contour lines upward | One scale multiplied by ten | partial derivative under rescaling |

**初阶 · Beginner**

> 我在做「微积分与线性代数直觉」。用一个虚构小例子教我什么是“梯度”。沿等高线法向画箭头表示上升方向。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Calculus and linear algebra intuition. Teach me “Gradient” with a small fictional example. Draw arrows normal to contour lines upward. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「微积分与线性代数直觉」的梯度。A 版先这样做。沿等高线法向画箭头表示上升方向。B 版只改这个条件——单个变量尺度扩大十倍。把变化与不变量分列。提交缩放前后对应偏导数。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Gradient in Calculus and linear algebra intuition. Version A — Draw arrows normal to contour lines upward. Change only this condition in B — One scale multiplied by ten. Compare what changes and what holds. Document partial derivative under rescaling. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以科学教师的视角评审「微积分与线性代数直觉」。材料为[年级、原题或观察、已知条件]。本题要检查梯度。沿等高线法向画箭头表示上升方向。先记录原判断，再引入情境“单个变量尺度扩大十倍”。用量纲、边界或反例检验解释，说明模型简化了什么。先画概念关系，再用小例子说明符号与量的含义。重点复核缩放前后对应偏导数。解释取舍时考虑这一点——忽略梯度方向会把最陡路径当成任意路径。未实测的部分写成待验证假设。

> Review Calculus and linear algebra intuition in the role of the science teacher using fictional or redacted material. Use [Level, problem or observation and known conditions]. Focus on Gradient. Draw arrows normal to contour lines upward. Record the initial decision before the change “One scale multiplied by ten”. Check units, boundaries or a counterexample and identify what the model leaves out. Sketch the relationship and use a small example to unpack symbols and quantities. Verify partial derivative under rescaling. Justify your decision in light of this observation — Ignoring gradient treats any path as steepest. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

忽略梯度方向会把最陡路径当成任意路径。
Ignoring gradient treats any path as steepest.

**方法借鉴 · Method transfer**　[R04 即时学习 · Immediate learning](STUDIO-RESEARCH.md#r04)　/　[研究原文 · Source](https://www.nature.com/articles/s41598-025-97652-6)

加一道延迟迁移题。原任务的增益不能保证跨学科长期保持。 哪一点也适用于“单个变量尺度扩大十倍”的情境？
Add a delayed transfer task. Retention across disciplines remains open. Which part transfers to the variation “One scale multiplied by ten”?


---

<a id="t28-04"></a>

## 28.04　概率与统计模拟 · Probability and statistics simulations

**[加练 M101　随机抽取里哪些情况等可能 · Compare sample spaces in draws · Practice](fieldbook/practice-17.md#m101)**

> 给[摸球题]列带编号的基本结果。分别改成有放回、无放回、计顺序和不计顺序，解释分母为什么变化。

> Enumerate labeled outcomes for [draw]. Toggle replacement and order separately. Explain changing denominators and unequal probabilities.

[本章目录 · Tasks](#tasks)　/　[原课中文](28.md#zh-28-04) · [Original EN](28.md#en-28-04)　/　[课程对读 · Courses](#courses)

**随机种子 · Random seed**　控制伪随机序列起始值的整数。 Integer that sets the pseudo-random sequence.

![随机种子 · Random seed — 控制伪随机序列起始值的整数。 Integer that sets the pseudo-random sequence.](figures/28-04.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“随机种子”检查随机种子对应的两次结果。
Link computation to inference, experiments and causal questions. For this exercise, use Random seed to examine paired seeds and outcomes.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 固定种子后重跑同一组抽样实验 | 两次随机种子不同 | 随机种子对应的两次结果 |
| Rerun sampling with the same fixed seed | Random seed changes | paired seeds and outcomes |

**初阶 · Beginner**

> 我在做「概率与统计模拟」。用一个虚构小例子教我什么是“随机种子”。固定种子后重跑同一组抽样实验。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Probability and statistics simulations. Teach me “Random seed” with a small fictional example. Rerun sampling with the same fixed seed. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「概率与统计模拟」的随机种子。A 版先这样做。固定种子后重跑同一组抽样实验。B 版只改这个条件——两次随机种子不同。把变化与不变量分列。提交随机种子对应的两次结果。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Random seed in Probability and statistics simulations. Version A — Rerun sampling with the same fixed seed. Change only this condition in B — Random seed changes. Compare what changes and what holds. Document paired seeds and outcomes. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以科学教师的视角评审「概率与统计模拟」。材料为[年级、原题或观察、已知条件]。本题要检查随机种子。固定种子后重跑同一组抽样实验。先记录原判断，再引入情境“两次随机种子不同”。用量纲、边界或反例检验解释，说明模型简化了什么。先画概念关系，再用小例子说明符号与量的含义。重点复核随机种子对应的两次结果。解释取舍时考虑这一点——先固定算法、种子与调用顺序，才容易区分代码变化和抽样波动。未实测的部分写成待验证假设。

> Review Probability and statistics simulations in the role of the science teacher using fictional or redacted material. Use [Level, problem or observation and known conditions]. Focus on Random seed. Rerun sampling with the same fixed seed. Record the initial decision before the change “Random seed changes”. Check units, boundaries or a counterexample and identify what the model leaves out. Sketch the relationship and use a small example to unpack symbols and quantities. Verify paired seeds and outcomes. Justify your decision in light of this observation — Holding the algorithm, seed and draw order fixed helps separate code changes from sampling noise. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

先固定算法、种子与调用顺序，才容易区分代码变化和抽样波动。
Holding the algorithm, seed and draw order fixed helps separate code changes from sampling noise.

**方法借鉴 · Method transfer**　[R04 即时学习 · Immediate learning](STUDIO-RESEARCH.md#r04)　/　[研究原文 · Source](https://www.nature.com/articles/s41598-025-97652-6)

加一道延迟迁移题。原任务的增益不能保证跨学科长期保持。 哪一点也适用于“两次随机种子不同”的情境？
Add a delayed transfer task. Retention across disciplines remains open. Which part transfers to the variation “Random seed changes”?


---

<a id="t28-05"></a>

## 28.05　力学受力图与运动分析 · Force diagrams and motion

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C890　计算物理与力学虚拟实验 · Computational mechanics lab](prompts/cases-27.md#c890)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-27.md#c890)

> 给[运动模型]写受力假设、单位和守恒核对。
>
> State forces, units and conservation checks for [motion].

[本章目录 · Tasks](#tasks)　/　[原课中文](28.md#zh-28-05) · [Original EN](28.md#en-28-05)　/　[课程对读 · Courses](#courses)

**自由体图 · Free-body diagram**　隔离物体并画出全部外力的示意图。 Isolated object with all external forces drawn.

![自由体图 · Free-body diagram — 隔离物体并画出全部外力的示意图。 Isolated object with all external forces drawn.](figures/28-05.png)

**课程方法 · Course lens**　[麻省理工学院物理系 · MIT Physics — 高年级实验课大纲 · Junior Lab syllabus](https://ocw.mit.edu/courses/8-13-14-experimental-physics-i-ii-junior-lab-fall-2016-spring-2017/pages/syllabus/)

将物理实验、数据解释和实验成果的交流结合起来。 本题用“自由体图”检查新增接触对应的力箭头。
Combine experiments, interpretation and communication of results. For this exercise, use Free-body diagram to examine additional contact force arrow.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 只画静止在水平桌面上的书，标出重力和支持力 | 多一个接触点 | 新增接触对应的力箭头 |
| Isolate a book at rest on a level table and mark weight and normal force | New contact point | additional contact force arrow |

**初阶 · Beginner**

> 我在做「力学受力图与运动分析」。用一个虚构小例子教我什么是“自由体图”。只画静止在水平桌面上的书，标出重力和支持力。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Force diagrams and motion. Teach me “Free-body diagram” with a small fictional example. Isolate a book at rest on a level table and mark weight and normal force. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「力学受力图与运动分析」的自由体图。A 版先这样做。只画静止在水平桌面上的书，标出重力和支持力。B 版只改这个条件——多一个接触点。把变化与不变量分列。提交新增接触对应的力箭头。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Free-body diagram in Force diagrams and motion. Version A — Isolate a book at rest on a level table and mark weight and normal force. Change only this condition in B — New contact point. Compare what changes and what holds. Document additional contact force arrow. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以科学教师的视角评审「力学受力图与运动分析」。材料为[年级、原题或观察、已知条件]。本题要检查自由体图。只画静止在水平桌面上的书，标出重力和支持力。先记录原判断，再引入情境“多一个接触点”。用量纲、边界或反例检验解释，说明模型简化了什么。先画概念关系，再用小例子说明符号与量的含义。重点复核新增接触对应的力箭头。解释取舍时考虑这一点——这两支力作用在同一本书上，相互平衡，书对桌面的压力要另画在桌子的受力图上。未实测的部分写成待验证假设。

> Review Force diagrams and motion in the role of the science teacher using fictional or redacted material. Use [Level, problem or observation and known conditions]. Focus on Free-body diagram. Isolate a book at rest on a level table and mark weight and normal force. Record the initial decision before the change “New contact point”. Check units, boundaries or a counterexample and identify what the model leaves out. Sketch the relationship and use a small example to unpack symbols and quantities. Verify additional contact force arrow. Justify your decision in light of this observation — Both forces act on the book and balance. The force the book exerts on the desk belongs on the desk diagram. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

这两支力作用在同一本书上，相互平衡，书对桌面的压力要另画在桌子的受力图上。
Both forces act on the book and balance. The force the book exerts on the desk belongs on the desk diagram.

**方法借鉴 · Method transfer**　[R28 科学过程读图 · Scientific observations](STUDIO-RESEARCH.md#r28)　/　[研究原文 · Source](https://arxiv.org/abs/2612.08676)

只读已给出的非敏感课堂图表，区分看到的变化和推测的机制。基准成绩不说明现实实验的可靠性。 哪一点也适用于“多一个接触点”的情境？
Interpret supplied classroom graphs and separate observation from mechanism. Model scores cannot certify real experiments. Which part transfers to the variation “New contact point”?


---

<a id="t28-06"></a>

## 28.06　电磁与波动概念 · Electricity and waves

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C891　几何光学与成像模拟 · Geometric optics](prompts/cases-27.md#c891)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-27.md#c891)

> 按[透镜位置]标光轴、焦点、光线走向和像差来源。
>
> Label axis, focus, rays and aberrations for [lens diagram].

**[C892　声学与波动可视化 · Wave and acoustics visualization](prompts/cases-27.md#c892)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-27.md#c892)

> 对[波形图]标振幅、相位与驻波节点，说明改变频率的预期。
>
> Label amplitude, phase and nodes on [waves]. Predict frequency effects.

[本章目录 · Tasks](#tasks)　/　[原课中文](28.md#zh-28-06) · [Original EN](28.md#en-28-06)　/　[课程对读 · Courses](#courses)

**相位差 · Phase difference**　两个同频波在周期中相差的角度。 Angular offset between two waves of equal frequency.

![相位差 · Phase difference — 两个同频波在周期中相差的角度。 Angular offset between two waves of equal frequency.](figures/28-06.png)

**课程方法 · Course lens**　[麻省理工学院物理系 · MIT Physics — 高年级实验课大纲 · Junior Lab syllabus](https://ocw.mit.edu/courses/8-13-14-experimental-physics-i-ii-junior-lab-fall-2016-spring-2017/pages/syllabus/)

将物理实验、数据解释和实验成果的交流结合起来。 本题用“相位差”检查同一周期的相对时差。
Combine experiments, interpretation and communication of results. For this exercise, use Phase difference to examine relative delay within a period.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把两波峰的时间差除以周期再乘 360°，标清谁滞后 | 时间轴平移 | 同一周期的相对时差 |
| Divide the peak delay by the period and multiply by 360°. Label the lagging wave | Time axis shifted | relative delay within a period |

**初阶 · Beginner**

> 我在做「电磁与波动概念」。用一个虚构小例子教我什么是“相位差”。把两波峰的时间差除以周期再乘 360°，标清谁滞后。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Electricity and waves. Teach me “Phase difference” with a small fictional example. Divide the peak delay by the period and multiply by 360°. Label the lagging wave. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「电磁与波动概念」的相位差。A 版先这样做。把两波峰的时间差除以周期再乘 360°，标清谁滞后。B 版只改这个条件——时间轴平移。把变化与不变量分列。提交同一周期的相对时差。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Phase difference in Electricity and waves. Version A — Divide the peak delay by the period and multiply by 360°. Label the lagging wave. Change only this condition in B — Time axis shifted. Compare what changes and what holds. Document relative delay within a period. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以科学教师的视角评审「电磁与波动概念」。材料为[年级、原题或观察、已知条件]。本题要检查相位差。把两波峰的时间差除以周期再乘 360°，标清谁滞后。先记录原判断，再引入情境“时间轴平移”。用量纲、边界或反例检验解释，说明模型简化了什么。先画概念关系，再用小例子说明符号与量的含义。重点复核同一周期的相对时差。解释取舍时考虑这一点——相位差错误会误判干涉是加强还是抵消。未实测的部分写成待验证假设。

> Review Electricity and waves in the role of the science teacher using fictional or redacted material. Use [Level, problem or observation and known conditions]. Focus on Phase difference. Divide the peak delay by the period and multiply by 360°. Label the lagging wave. Record the initial decision before the change “Time axis shifted”. Check units, boundaries or a counterexample and identify what the model leaves out. Sketch the relationship and use a small example to unpack symbols and quantities. Verify relative delay within a period. Justify your decision in light of this observation — Wrong phase predicts interference incorrectly. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

相位差错误会误判干涉是加强还是抵消。
Wrong phase predicts interference incorrectly.

**方法借鉴 · Method transfer**　[R28 科学过程读图 · Scientific observations](STUDIO-RESEARCH.md#r28)　/　[研究原文 · Source](https://arxiv.org/abs/2612.08676)

只读已给出的非敏感课堂图表，区分看到的变化和推测的机制。基准成绩不说明现实实验的可靠性。 哪一点也适用于“时间轴平移”的情境？
Interpret supplied classroom graphs and separate observation from mechanism. Model scores cannot certify real experiments. Which part transfers to the variation “Time axis shifted”?


---

<a id="t28-07"></a>

## 28.07　化学方程式与分子结构识读 · Chemical equations and molecular diagrams

[本章目录 · Tasks](#tasks)　/　[原课中文](28.md#zh-28-07) · [Original EN](28.md#en-28-07)　/　[课程对读 · Courses](#courses)

**氧化数 · Oxidation number**　依规则把成键电子分配给原子后得到的假想电荷数。 Hypothetical charge after assigning bonding electrons by oxidation-state rules.

![氧化数 · Oxidation number — 依规则把成键电子分配给原子后得到的假想电荷数。 Hypothetical charge after assigning bonding electrons by oxidation-state rules.](figures/28-07.png)

**课程方法 · Course lens**　[麻省理工学院物理系 · MIT Physics — 高年级实验课大纲 · Junior Lab syllabus](https://ocw.mit.edu/courses/8-13-14-experimental-physics-i-ii-junior-lab-fall-2016-spring-2017/pages/syllabus/)

将物理实验、数据解释和实验成果的交流结合起来。 本题用“氧化数”检查给定化学式中的价态比较。
Combine experiments, interpretation and communication of results. For this exercise, use Oxidation number to examine oxidation states in supplied formulae.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在 MnO₂ 中把每个氧按 −2 计，根据电中性求锰的氧化数 | 同元素位于不同化合物 | 给定化学式中的价态比较 |
| Assign −2 to each O in MnO₂ and use neutrality to find the oxidation state of Mn | Same element, different compounds | oxidation states in supplied formulae |

**初阶 · Beginner**

> 我在做「化学方程式与分子结构识读」。用一个虚构小例子教我什么是“氧化数”。在 MnO₂ 中把每个氧按 −2 计，根据电中性求锰的氧化数。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Chemical equations and molecular diagrams. Teach me “Oxidation number” with a small fictional example. Assign −2 to each O in MnO₂ and use neutrality to find the oxidation state of Mn. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「化学方程式与分子结构识读」的氧化数。A 版先这样做。在 MnO₂ 中把每个氧按 −2 计，根据电中性求锰的氧化数。B 版只改这个条件——同元素位于不同化合物。把变化与不变量分列。提交给定化学式中的价态比较。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Oxidation number in Chemical equations and molecular diagrams. Version A — Assign −2 to each O in MnO₂ and use neutrality to find the oxidation state of Mn. Change only this condition in B — Same element, different compounds. Compare what changes and what holds. Document oxidation states in supplied formulae. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以科学教师的视角评审「化学方程式与分子结构识读」。材料为[年级、原题或观察、已知条件]。本题要检查氧化数。在 MnO₂ 中把每个氧按 −2 计，根据电中性求锰的氧化数。先记录原判断，再引入情境“同元素位于不同化合物”。用量纲、边界或反例检验解释，说明模型简化了什么。先画概念关系，再用小例子说明符号与量的含义。重点复核给定化学式中的价态比较。解释取舍时考虑这一点——两个氧合计 −4，锰应为 +4。形式电荷按另一套规则分电子，两者不能混用。未实测的部分写成待验证假设。

> Review Chemical equations and molecular diagrams in the role of the science teacher using fictional or redacted material. Use [Level, problem or observation and known conditions]. Focus on Oxidation number. Assign −2 to each O in MnO₂ and use neutrality to find the oxidation state of Mn. Record the initial decision before the change “Same element, different compounds”. Check units, boundaries or a counterexample and identify what the model leaves out. Sketch the relationship and use a small example to unpack symbols and quantities. Verify oxidation states in supplied formulae. Justify your decision in light of this observation — Two oxygens contribute −4, requiring Mn at +4. Formal charge uses a different electron allocation rule. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

两个氧合计 −4，锰应为 +4。形式电荷按另一套规则分电子，两者不能混用。
Two oxygens contribute −4, requiring Mn at +4. Formal charge uses a different electron allocation rule.

**方法借鉴 · Method transfer**　[R28 科学过程读图 · Scientific observations](STUDIO-RESEARCH.md#r28)　/　[研究原文 · Source](https://arxiv.org/abs/2612.08676)

只读已给出的非敏感课堂图表，区分看到的变化和推测的机制。基准成绩不说明现实实验的可靠性。 哪一点也适用于“同元素位于不同化合物”的情境？
Interpret supplied classroom graphs and separate observation from mechanism. Model scores cannot certify real experiments. Which part transfers to the variation “Same element, different compounds”?


---

<a id="t28-08"></a>

## 28.08　生命科学概念图 · Life science concept maps

[本章目录 · Tasks](#tasks)　/　[原课中文](28.md#zh-28-08) · [Original EN](28.md#en-28-08)　/　[课程对读 · Courses](#courses)

**反馈回路 · Feedback loop**　输出反过来影响输入的过程。 Output that influences its own input.

![反馈回路 · Feedback loop — 输出反过来影响输入的过程。 Output that influences its own input.](figures/28-08.png)

**课程方法 · Course lens**　[麻省理工学院物理系 · MIT Physics — 高年级实验课大纲 · Junior Lab syllabus](https://ocw.mit.edu/courses/8-13-14-experimental-physics-i-ii-junior-lab-fall-2016-spring-2017/pages/syllabus/)

将物理实验、数据解释和实验成果的交流结合起来。 本题用“反馈回路”检查反馈传回的时刻与方向。
Combine experiments, interpretation and communication of results. For this exercise, use Feedback loop to examine delay and sign of feedback.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用虚构生态图展示食物量和取食量之间的负反馈 | 反馈滞后一轮 | 反馈传回的时刻与方向 |
| Sketch negative feedback between food supply and consumption | Feedback lags by one step | delay and sign of feedback |

**初阶 · Beginner**

> 我在做「生命科学概念图」。用一个虚构小例子教我什么是“反馈回路”。用虚构生态图展示食物量和取食量之间的负反馈。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Life science concept maps. Teach me “Feedback loop” with a small fictional example. Sketch negative feedback between food supply and consumption. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「生命科学概念图」的反馈回路。A 版先这样做。用虚构生态图展示食物量和取食量之间的负反馈。B 版只改这个条件——反馈滞后一轮。把变化与不变量分列。提交反馈传回的时刻与方向。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Feedback loop in Life science concept maps. Version A — Sketch negative feedback between food supply and consumption. Change only this condition in B — Feedback lags by one step. Compare what changes and what holds. Document delay and sign of feedback. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以科学教师的视角评审「生命科学概念图」。材料为[年级、原题或观察、已知条件]。本题要检查反馈回路。用虚构生态图展示食物量和取食量之间的负反馈。先记录原判断，再引入情境“反馈滞后一轮”。用量纲、边界或反例检验解释，说明模型简化了什么。先画概念关系，再用小例子说明符号与量的含义。重点复核反馈传回的时刻与方向。解释取舍时考虑这一点——回路中既有促进也有抑制，必须标出方向才能判断变化会放大还是减弱。未实测的部分写成待验证假设。

> Review Life science concept maps in the role of the science teacher using fictional or redacted material. Use [Level, problem or observation and known conditions]. Focus on Feedback loop. Sketch negative feedback between food supply and consumption. Record the initial decision before the change “Feedback lags by one step”. Check units, boundaries or a counterexample and identify what the model leaves out. Sketch the relationship and use a small example to unpack symbols and quantities. Verify delay and sign of feedback. Justify your decision in light of this observation — Labeling positive and negative links shows whether a change is amplified or damped. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

回路中既有促进也有抑制，必须标出方向才能判断变化会放大还是减弱。
Labeling positive and negative links shows whether a change is amplified or damped.

**方法借鉴 · Method transfer**　[R28 科学过程读图 · Scientific observations](STUDIO-RESEARCH.md#r28)　/　[研究原文 · Source](https://arxiv.org/abs/2612.08676)

只读已给出的非敏感课堂图表，区分看到的变化和推测的机制。基准成绩不说明现实实验的可靠性。 哪一点也适用于“反馈滞后一轮”的情境？
Interpret supplied classroom graphs and separate observation from mechanism. Model scores cannot certify real experiments. Which part transfers to the variation “Feedback lags by one step”?


---

<a id="t28-09"></a>

## 28.09　天文观测与星图 · Astronomy and sky maps

**[加练 B11　月相、日食与月食的视角 · Moon phases and eclipses · Practice](guides/PRACTICE.md#b11)**

> 把[天体位置图]分成俯视图和地面所见两栏，标明光照方向、观察位置与遮挡，指出示意图中未按比例的部分。

> Show [orbital diagram] from above and from the ground. Label light, observer and occlusion, and mark departures from scale.

[本章目录 · Tasks](#tasks)　/　[原课中文](28.md#zh-28-09) · [Original EN](28.md#en-28-09)　/　[课程对读 · Courses](#courses)

**赤纬 · Declination**　天体在天球上的南北角坐标。 North-south angular coordinate on the celestial sphere.

![赤纬 · Declination — 天体在天球上的南北角坐标。 North-south angular coordinate on the celestial sphere.](figures/28-09.png)

**课程方法 · Course lens**　[麻省理工学院物理系 · MIT Physics — 高年级实验课大纲 · Junior Lab syllabus](https://ocw.mit.edu/courses/8-13-14-experimental-physics-i-ii-junior-lab-fall-2016-spring-2017/pages/syllabus/)

将物理实验、数据解释和实验成果的交流结合起来。 本题用“赤纬”检查两日期对应的星表记录。
Combine experiments, interpretation and communication of results. For this exercise, use Declination to examine catalogue entries for both dates.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在星图上找到北极星附近的赤纬刻度 | 改换观测日期 | 两日期对应的星表记录 |
| Locate declination marks near Polaris on a star chart | Observation date changes | catalogue entries for both dates |

**初阶 · Beginner**

> 我在做「天文观测与星图」。用一个虚构小例子教我什么是“赤纬”。在星图上找到北极星附近的赤纬刻度。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Astronomy and sky maps. Teach me “Declination” with a small fictional example. Locate declination marks near Polaris on a star chart. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「天文观测与星图」的赤纬。A 版先这样做。在星图上找到北极星附近的赤纬刻度。B 版只改这个条件——改换观测日期。把变化与不变量分列。提交两日期对应的星表记录。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Declination in Astronomy and sky maps. Version A — Locate declination marks near Polaris on a star chart. Change only this condition in B — Observation date changes. Compare what changes and what holds. Document catalogue entries for both dates. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以科学教师的视角评审「天文观测与星图」。材料为[年级、原题或观察、已知条件]。本题要检查赤纬。在星图上找到北极星附近的赤纬刻度。先记录原判断，再引入情境“改换观测日期”。用量纲、边界或反例检验解释，说明模型简化了什么。先画概念关系，再用小例子说明符号与量的含义。重点复核两日期对应的星表记录。解释取舍时考虑这一点——赤纬从天赤道量起，把地平线当作起点会把它误读成地平高度。未实测的部分写成待验证假设。

> Review Astronomy and sky maps in the role of the science teacher using fictional or redacted material. Use [Level, problem or observation and known conditions]. Focus on Declination. Locate declination marks near Polaris on a star chart. Record the initial decision before the change “Observation date changes”. Check units, boundaries or a counterexample and identify what the model leaves out. Sketch the relationship and use a small example to unpack symbols and quantities. Verify catalogue entries for both dates. Justify your decision in light of this observation — Declination starts at the celestial equator. Measuring from the horizon gives altitude instead. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

赤纬从天赤道量起，把地平线当作起点会把它误读成地平高度。
Declination starts at the celestial equator. Measuring from the horizon gives altitude instead.

**方法借鉴 · Method transfer**　[R28 科学过程读图 · Scientific observations](STUDIO-RESEARCH.md#r28)　/　[研究原文 · Source](https://arxiv.org/abs/2612.08676)

只读已给出的非敏感课堂图表，区分看到的变化和推测的机制。基准成绩不说明现实实验的可靠性。 哪一点也适用于“改换观测日期”的情境？
Interpret supplied classroom graphs and separate observation from mechanism. Model scores cannot certify real experiments. Which part transfers to the variation “Observation date changes”?


---

<a id="t28-10"></a>

## 28.10　地质、地理与地形判读 · Geology and terrain

**[加练 M108　海拔剖面为什么与地图不一样 · Explain terrain profiles · Practice](fieldbook/practice-19.md#m108)**

> 沿[等高线图指定路线]逐点标里程和高程，画纵剖面。说明垂直放大倍数，找出看似陡峭但由比例造成的地方。

> Sample distance and elevation along [contour route]. Draw a profile, state vertical exaggeration and identify misleading slopes.

[本章目录 · Tasks](#tasks)　/　[原课中文](28.md#zh-28-10) · [Original EN](28.md#en-28-10)　/　[课程对读 · Courses](#courses)

**等高线 · Contour line**　图上连接海拔相同地点的线。 A map line joining points of equal elevation.

![等高线 · Contour line — 图上连接海拔相同地点的线。 A map line joining points of equal elevation.](figures/28-10.png)

**课程方法 · Course lens**　[麻省理工学院物理系 · MIT Physics — 高年级实验课大纲 · Junior Lab syllabus](https://ocw.mit.edu/courses/8-13-14-experimental-physics-i-ii-junior-lab-fall-2016-spring-2017/pages/syllabus/)

将物理实验、数据解释和实验成果的交流结合起来。 本题用“等高线”检查图上相邻线的实际高差。
Combine experiments, interpretation and communication of results. For this exercise, use Contour line to examine height difference across contours.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 比较相同等高距、相同比例尺下的线距，标出陡坡 | 等高距加倍 | 图上相邻线的实际高差 |
| Compare contour spacing at the same scale and contour interval to locate steeper slopes | Contour interval doubles | height difference across contours |

**初阶 · Beginner**

> 我在做「地质、地理与地形判读」。用一个虚构小例子教我什么是“等高线”。比较相同等高距、相同比例尺下的线距，标出陡坡。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Geology and terrain. Teach me “Contour line” with a small fictional example. Compare contour spacing at the same scale and contour interval to locate steeper slopes. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「地质、地理与地形判读」的等高线。A 版先这样做。比较相同等高距、相同比例尺下的线距，标出陡坡。B 版只改这个条件——等高距加倍。把变化与不变量分列。提交图上相邻线的实际高差。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Contour line in Geology and terrain. Version A — Compare contour spacing at the same scale and contour interval to locate steeper slopes. Change only this condition in B — Contour interval doubles. Compare what changes and what holds. Document height difference across contours. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以科学教师的视角评审「地质、地理与地形判读」。材料为[年级、原题或观察、已知条件]。本题要检查等高线。比较相同等高距、相同比例尺下的线距，标出陡坡。先记录原判断，再引入情境“等高距加倍”。用量纲、边界或反例检验解释，说明模型简化了什么。先画概念关系，再用小例子说明符号与量的含义。重点复核图上相邻线的实际高差。解释取舍时考虑这一点——等高线间距误读会把缓坡当陡崖。未实测的部分写成待验证假设。

> Review Geology and terrain in the role of the science teacher using fictional or redacted material. Use [Level, problem or observation and known conditions]. Focus on Contour line. Compare contour spacing at the same scale and contour interval to locate steeper slopes. Record the initial decision before the change “Contour interval doubles”. Check units, boundaries or a counterexample and identify what the model leaves out. Sketch the relationship and use a small example to unpack symbols and quantities. Verify height difference across contours. Justify your decision in light of this observation — Misreading spacing confuses gentle slopes with cliffs. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

等高线间距误读会把缓坡当陡崖。
Misreading spacing confuses gentle slopes with cliffs.

**方法借鉴 · Method transfer**　[R28 科学过程读图 · Scientific observations](STUDIO-RESEARCH.md#r28)　/　[研究原文 · Source](https://arxiv.org/abs/2612.08676)

只读已给出的非敏感课堂图表，区分看到的变化和推测的机制。基准成绩不说明现实实验的可靠性。 哪一点也适用于“等高距加倍”的情境？
Interpret supplied classroom graphs and separate observation from mechanism. Model scores cannot certify real experiments. Which part transfers to the variation “Contour interval doubles”?


---

<a id="t28-11"></a>

## 28.11　气象数据与气候图 · Weather and climate charts

[本章目录 · Tasks](#tasks)　/　[原课中文](28.md#zh-28-11) · [Original EN](28.md#en-28-11)　/　[课程对读 · Courses](#courses)

**等压线 · Isobar**　天气图上气压相等的连线。 Line joining equal pressure values on a weather map.

![等压线 · Isobar — 天气图上气压相等的连线。 Line joining equal pressure values on a weather map.](figures/28-11.png)

**课程方法 · Course lens**　[麻省理工学院物理系 · MIT Physics — 高年级实验课大纲 · Junior Lab syllabus](https://ocw.mit.edu/courses/8-13-14-experimental-physics-i-ii-junior-lab-fall-2016-spring-2017/pages/syllabus/)

将物理实验、数据解释和实验成果的交流结合起来。 本题用“等压线”检查仍有依据的压力范围。
Combine experiments, interpretation and communication of results. For this exercise, use Isobar to examine remaining supported pressure range.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 保持比例尺与等压距相同，比较气压梯度大小 | 去掉一处气压标签 | 仍有依据的压力范围 |
| Compare pressure gradients at equal map scales and pressure intervals | Pressure label missing | remaining supported pressure range |

**初阶 · Beginner**

> 我在做「气象数据与气候图」。用一个虚构小例子教我什么是“等压线”。保持比例尺与等压距相同，比较气压梯度大小。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Weather and climate charts. Teach me “Isobar” with a small fictional example. Compare pressure gradients at equal map scales and pressure intervals. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「气象数据与气候图」的等压线。A 版先这样做。保持比例尺与等压距相同，比较气压梯度大小。B 版只改这个条件——去掉一处气压标签。把变化与不变量分列。提交仍有依据的压力范围。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Isobar in Weather and climate charts. Version A — Compare pressure gradients at equal map scales and pressure intervals. Change only this condition in B — Pressure label missing. Compare what changes and what holds. Document remaining supported pressure range. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以科学教师的视角评审「气象数据与气候图」。材料为[年级、原题或观察、已知条件]。本题要检查等压线。保持比例尺与等压距相同，比较气压梯度大小。先记录原判断，再引入情境“去掉一处气压标签”。用量纲、边界或反例检验解释，说明模型简化了什么。先画概念关系，再用小例子说明符号与量的含义。重点复核仍有依据的压力范围。解释取舍时考虑这一点——同样的气压差跨越距离越短，梯度越大，单凭线距不能确定实际风速。未实测的部分写成待验证假设。

> Review Weather and climate charts in the role of the science teacher using fictional or redacted material. Use [Level, problem or observation and known conditions]. Focus on Isobar. Compare pressure gradients at equal map scales and pressure intervals. Record the initial decision before the change “Pressure label missing”. Check units, boundaries or a counterexample and identify what the model leaves out. Sketch the relationship and use a small example to unpack symbols and quantities. Verify remaining supported pressure range. Justify your decision in light of this observation — A shorter distance for the same pressure drop implies a stronger gradient. Spacing alone does not determine actual wind speed. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

同样的气压差跨越距离越短，梯度越大，单凭线距不能确定实际风速。
A shorter distance for the same pressure drop implies a stronger gradient. Spacing alone does not determine actual wind speed.

**方法借鉴 · Method transfer**　[R28 科学过程读图 · Scientific observations](STUDIO-RESEARCH.md#r28)　/　[研究原文 · Source](https://arxiv.org/abs/2612.08676)

只读已给出的非敏感课堂图表，区分看到的变化和推测的机制。基准成绩不说明现实实验的可靠性。 哪一点也适用于“去掉一处气压标签”的情境？
Interpret supplied classroom graphs and separate observation from mechanism. Model scores cannot certify real experiments. Which part transfers to the variation “Pressure label missing”?


---

<a id="t28-12"></a>

## 28.12　科学史与发现过程 · History of science

[本章目录 · Tasks](#tasks)　/　[原课中文](28.md#zh-28-12) · [Original EN](28.md#en-28-12)　/　[课程对读 · Courses](#courses)

**可证伪性 · Falsifiability**　理论能被某个观察推翻的性质。 A theory can be refuted by some observation.

![可证伪性 · Falsifiability — 理论能被某个观察推翻的性质。 A theory can be refuted by some observation.](figures/28-12.png)

**课程方法 · Course lens**　[哈佛大学历史系 · Harvard History — 史料使用教学读本 · Historical evidence guide](https://history.fas.harvard.edu/resource/historypdfpdf)

细读史料，追问创作者、目的及其所处的语境。 本题用“可证伪性”检查两假说给出不同预期的条件。
Read sources closely and question authorship, purpose and historical context. For this exercise, use Falsifiability to examine condition separating predictions.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 列出能否定该假说的具体实验结果 | 结果同时符合两种假说 | 两假说给出不同预期的条件 |
| List specific observations that would refute the hypothesis | Two hypotheses fit | condition separating predictions |

**初阶 · Beginner**

> 我在做「科学史与发现过程」。用一个虚构小例子教我什么是“可证伪性”。列出能否定该假说的具体实验结果。指出新手最容易看错的一处，用一句话教我检查。

> I am working on History of science. Teach me “Falsifiability” with a small fictional example. List specific observations that would refute the hypothesis. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「科学史与发现过程」的可证伪性。A 版先这样做。列出能否定该假说的具体实验结果。B 版只改这个条件——结果同时符合两种假说。把变化与不变量分列。提交两假说给出不同预期的条件。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Falsifiability in History of science. Version A — List specific observations that would refute the hypothesis. Change only this condition in B — Two hypotheses fit. Compare what changes and what holds. Document condition separating predictions. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以人文研究者的视角评审「科学史与发现过程」。材料为[作品或史料片段、年代、问题]。本题要检查可证伪性。列出能否定该假说的具体实验结果。先记录原判断，再引入情境“结果同时符合两种假说”。找一个竞争性解释，分别写出证据和现有材料无法判断之处。把原始表达、语境和自己的解释分开呈现。重点复核两假说给出不同预期的条件。解释取舍时考虑这一点——不可证伪的说法无法进入检验流程。未实测的部分写成待验证假设。

> Review History of science in the role of the humanities researcher using fictional or redacted material. Use [Excerpt, historical period and question]. Focus on Falsifiability. List specific observations that would refute the hypothesis. Record the initial decision before the change “Two hypotheses fit”. Compare an alternative reading and state what the sources cannot settle. Separate the source text, historical context and interpretation. Verify condition separating predictions. Justify your decision in light of this observation — Unfalsifiable claims skip empirical testing. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

不可证伪的说法无法进入检验流程。
Unfalsifiable claims skip empirical testing.

**方法借鉴 · Method transfer**　[R29 历史概念测量 · Historical constructs](STUDIO-RESEARCH.md#r29)　/　[研究原文 · Source](https://arxiv.org/abs/2612.24578)

抽查两个时代的同一词。频次变化可能源于存档范围和词义漂移。 哪一点也适用于“结果同时符合两种假说”的情境？
Check the same term in two periods. Coverage and semantic drift can affect frequency. Which part transfers to the variation “Two hypotheses fit”?


---

<a id="t28-13"></a>

## 28.13　单位换算与数量级估算 · Units and orders of magnitude

[本章目录 · Tasks](#tasks)　/　[原课中文](28.md#zh-28-13) · [Original EN](28.md#en-28-13)　/　[课程对读 · Courses](#courses)

**数量级 · Order of magnitude**　以十为底的指数规模。 Power-of-ten scale.

![数量级 · Order of magnitude — 以十为底的指数规模。 Power-of-ten scale.](figures/28-13.png)

**课程方法 · Course lens**　[麻省理工学院物理系 · MIT Physics — 高年级实验课大纲 · Junior Lab syllabus](https://ocw.mit.edu/courses/8-13-14-experimental-physics-i-ii-junior-lab-fall-2016-spring-2017/pages/syllabus/)

将物理实验、数据解释和实验成果的交流结合起来。 本题用“数量级”检查统一前缀后的数值。
Combine experiments, interpretation and communication of results. For this exercise, use Order of magnitude to examine values under a common prefix.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把光速近似为每秒三亿米做估算 | 单位前缀改变 | 统一前缀后的数值 |
| Approximate light speed as 3e8 m/s for estimation | Unit prefix changes | values under a common prefix |

**初阶 · Beginner**

> 我在做「单位换算与数量级估算」。用一个虚构小例子教我什么是“数量级”。把光速近似为每秒三亿米做估算。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Units and orders of magnitude. Teach me “Order of magnitude” with a small fictional example. Approximate light speed as 3e8 m/s for estimation. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「单位换算与数量级估算」的数量级。A 版先这样做。把光速近似为每秒三亿米做估算。B 版只改这个条件——单位前缀改变。把变化与不变量分列。提交统一前缀后的数值。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Order of magnitude in Units and orders of magnitude. Version A — Approximate light speed as 3e8 m/s for estimation. Change only this condition in B — Unit prefix changes. Compare what changes and what holds. Document values under a common prefix. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以科学教师的视角评审「单位换算与数量级估算」。材料为[年级、原题或观察、已知条件]。本题要检查数量级。把光速近似为每秒三亿米做估算。先记录原判断，再引入情境“单位前缀改变”。用量纲、边界或反例检验解释，说明模型简化了什么。先画概念关系，再用小例子说明符号与量的含义。重点复核统一前缀后的数值。解释取舍时考虑这一点——把秒换成毫秒要同时调整指数，否则光程估算会差一千倍。未实测的部分写成待验证假设。

> Review Units and orders of magnitude in the role of the science teacher using fictional or redacted material. Use [Level, problem or observation and known conditions]. Focus on Order of magnitude. Approximate light speed as 3e8 m/s for estimation. Record the initial decision before the change “Unit prefix changes”. Check units, boundaries or a counterexample and identify what the model leaves out. Sketch the relationship and use a small example to unpack symbols and quantities. Verify values under a common prefix. Justify your decision in light of this observation — Converting seconds to milliseconds requires adjusting the exponent or the distance will be off by a factor of a thousand. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

把秒换成毫秒要同时调整指数，否则光程估算会差一千倍。
Converting seconds to milliseconds requires adjusting the exponent or the distance will be off by a factor of a thousand.

**方法借鉴 · Method transfer**　[R28 科学过程读图 · Scientific observations](STUDIO-RESEARCH.md#r28)　/　[研究原文 · Source](https://arxiv.org/abs/2612.08676)

只读已给出的非敏感课堂图表，区分看到的变化和推测的机制。基准成绩不说明现实实验的可靠性。 哪一点也适用于“单位前缀改变”的情境？
Interpret supplied classroom graphs and separate observation from mechanism. Model scores cannot certify real experiments. Which part transfers to the variation “Unit prefix changes”?


---

<a id="t28-14"></a>

## 28.14　虚拟科学演示与读图练习 · Virtual demonstrations and diagram reading

[本章目录 · Tasks](#tasks)　/　[原课中文](28.md#zh-28-14) · [Original EN](28.md#en-28-14)　/　[课程对读 · Courses](#courses)

**参数滑块 · Parameter slider**　交互模型中连续改变数值的控件。 Control that continuously changes a model value.

![参数滑块 · Parameter slider — 交互模型中连续改变数值的控件。 Control that continuously changes a model value.](figures/28-14.png)

**课程方法 · Course lens**　[麻省理工学院物理系 · MIT Physics — 高年级实验课大纲 · Junior Lab syllabus](https://ocw.mit.edu/courses/8-13-14-experimental-physics-i-ii-junior-lab-fall-2016-spring-2017/pages/syllabus/)

将物理实验、数据解释和实验成果的交流结合起来。 本题用“参数滑块”检查端点与邻近值的表现。
Combine experiments, interpretation and communication of results. For this exercise, use Parameter slider to examine endpoint versus neighbouring values.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 拖动滑块观察抛物线开口随a值变化 | 滑块移至端点 | 端点与邻近值的表现 |
| Drag the slider to see parabola width change with a | Slider at endpoint | endpoint versus neighbouring values |

**初阶 · Beginner**

> 我在做「虚拟科学演示与读图练习」。用一个虚构小例子教我什么是“参数滑块”。拖动滑块观察抛物线开口随a值变化。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Virtual demonstrations and diagram reading. Teach me “Parameter slider” with a small fictional example. Drag the slider to see parabola width change with a. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「虚拟科学演示与读图练习」的参数滑块。A 版先这样做。拖动滑块观察抛物线开口随a值变化。B 版只改这个条件——滑块移至端点。把变化与不变量分列。提交端点与邻近值的表现。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Parameter slider in Virtual demonstrations and diagram reading. Version A — Drag the slider to see parabola width change with a. Change only this condition in B — Slider at endpoint. Compare what changes and what holds. Document endpoint versus neighbouring values. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以科学教师的视角评审「虚拟科学演示与读图练习」。材料为[年级、原题或观察、已知条件]。本题要检查参数滑块。拖动滑块观察抛物线开口随a值变化。先记录原判断，再引入情境“滑块移至端点”。用量纲、边界或反例检验解释，说明模型简化了什么。先画概念关系，再用小例子说明符号与量的含义。重点复核端点与邻近值的表现。解释取舍时考虑这一点——固定数值无法展示变量间的动态关系。未实测的部分写成待验证假设。

> Review Virtual demonstrations and diagram reading in the role of the science teacher using fictional or redacted material. Use [Level, problem or observation and known conditions]. Focus on Parameter slider. Drag the slider to see parabola width change with a. Record the initial decision before the change “Slider at endpoint”. Check units, boundaries or a counterexample and identify what the model leaves out. Sketch the relationship and use a small example to unpack symbols and quantities. Verify endpoint versus neighbouring values. Justify your decision in light of this observation — Fixed values hide how variables interact dynamically. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

固定数值无法展示变量间的动态关系。
Fixed values hide how variables interact dynamically.

**方法借鉴 · Method transfer**　[R28 科学过程读图 · Scientific observations](STUDIO-RESEARCH.md#r28)　/　[研究原文 · Source](https://arxiv.org/abs/2612.08676)

只读已给出的非敏感课堂图表，区分看到的变化和推测的机制。基准成绩不说明现实实验的可靠性。 哪一点也适用于“滑块移至端点”的情境？
Interpret supplied classroom graphs and separate observation from mechanism. Model scores cannot certify real experiments. Which part transfers to the variation “Slider at endpoint”?

[回到本章 · Top](#start)　/　[全部工作室 · All studios](STUDIOS.md)　/　[**29　人文、社科与文化理解 · Humanities & social sciences**](studio-29.md)
