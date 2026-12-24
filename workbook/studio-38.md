<a id="start"></a>

# 38　数据科学与商业分析 · Data science & business intelligence　/　工作室 · Studio

[全部工作室 · All studios](STUDIOS.md)　/　[原分区 · Original](38.md)　/　[14 项练习 · Labs](#tasks)　/　[研究 · Research](#reading)　/　[评分 · Review](STUDIOS.md#review)

**加权汇总 · Aggregation**　遮住图底的结论，先写下 A、B 分别支持什么判断。
Cover the conclusion. What can you infer from A and B separately?

![加权汇总 · Aggregation — 1 / 2 · 9 / 90 · A 组内 50% · 50% within · B 组内 10% · 10% within · 合并为 10/92，不能直接平均成 30%。 · Pooled rate is 10/92. Equal weights yield 30%.](figures/studio-38.png)

<a id="courses"></a>

## 两份资料怎样一起用 · Reading two teaching resources together

**加州大学伯克利分校 Data 8 · UC Berkeley Data 8**　[配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。
Link computation to inference, experiments and causal questions.

**加州大学伯克利分校 · UC Berkeley**　[Data 8 课程大纲 · Data 8 syllabus](https://data8.org/su26/syllabus/)

对照数据科学课程的学习安排，分开提交探索过程和用于检验的材料，注明哪些选择曾看过结果。
Use the course sequence to separate exploration from testing. Record which decisions followed a look at the outcome.

**课程分析 · Analysis**

教材讲解推断逻辑，课程安排提供分阶段练习。先冻结问题和分母，再让同伴用原始行重建图表。
Pair inferential reasoning with staged practice. Freeze the question and denominator before a peer reconstructs the chart from raw rows.

**课堂评议 · Critique**

改变一项纳入规则，重新计算分母。趋势如果反转，应回到哪一行原记录确认？
Change an inclusion rule and recompute the denominator. If the trend reverses, which original row needs checking?

**两轮提交 · Two submissions**

1. 用几行数据示范计算，说明每行代表什么。
   Work a small example and state what each row represents.
2. 换一个分组或统计窗口复算，分开相关、因果与暂时无法解释的部分。
   Recompute under a different grouping or time window. Separate association, causation and open questions.

本页的变式、数据和评议由本项目设计。图示用于理解术语，练习可以另换场景。研究只提供方法参考。
The variants, data and critiques are original teaching examples. Diagrams illustrate concepts and may use a different scene. Readings inform the method.

<a id="tasks"></a>

## 选一项练习 · Choose a lab

| ID | 任务 · Task | 只改一件事 · Change one condition |
| --- | --- | --- |
| 38.01 | [业务指标树与统一口径 · Metric trees and definitions](#t38-01) | 指标范围排除退款 · Refunds excluded |
| 38.02 | [数据采集与埋点方案 · Analytics instrumentation](#t38-02) | 同一事件重复上报 · Event sent twice |
| 38.03 | [数据管道与仓库建模 · Data pipelines and warehouses](#t38-03) | 一人关联多个账户 · Multiple accounts per person |
| 38.04 | [数据质量与异常监测 · Data quality monitoring](#t38-04) | 缺失连续两小时 · Two-hour gap |
| 38.05 | [探索性数据分析 · Exploratory data analysis](#t38-05) | 高值更易缺失 · High values missing more often |
| 38.06 | [经营看板与自动报告 · BI dashboards and reporting](#t38-06) | 延后一轮刷新 · Refresh delayed |
| 38.07 | [漏斗、留存与同期群分析 · Funnels, retention and cohorts](#t38-07) | 按首购而非注册分组 · Group by first purchase |
| 38.08 | [用户分群与价值分析 · Segmentation and customer value](#t38-08) | 成本口径加入售后 · Support cost included |
| 38.09 | [A/B 测试设计与解读 · A/B tests](#t38-09) | 中途流失四分之一 · One quarter of the sample drops out |
| 38.10 | [回归分析与因果推断 · Regression and causal analysis](#t38-10) | 两组基线差异大 · Baselines differ |
| 38.11 | [时间序列与销量预测 · Time series and demand forecasts](#t38-11) | 节庆日期跨月 · Holiday crosses months |
| 38.12 | [路径规划与资源优化 · Routing and allocation](#t38-12) | 约束相互冲突 · Constraints conflict |
| 38.13 | [地理信息与空间分析 · GIS and spatial analytics](#t38-13) | 相邻区域共享样本 · Adjacent areas share observations |
| 38.14 | [数据故事与可视化选择 · Data storytelling](#t38-14) | 比较对象增加到十二个 · Twelve groups now |

<a id="reading"></a>

## 研究怎样改变练习 · Research into practice

先选一篇，写下你愿意借用的一种方法和不能套用的一个结论。把这两句附在高阶提示词后。
Choose a reading. Append one method you can borrow and one inference you would withhold to the advanced prompt.

- [R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　SpreadsheetBench 2 用业务数据覆盖表格生成、查错和可视化，经过领域人员标注与复核。 **课堂应用与边界**　验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。
  - SpreadsheetBench 2 uses expert-checked business tasks across generation, debugging and visualisation. **Application and limits**　Check values, formulas and charts separately. Offsetting errors can preserve a total.
- [R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　研究用自然与合成的近义重复样本检验模型泛化，区分表面改写和真正的新问题。 **课堂应用与边界**　将同源变体放在同一数据划分内。换措辞并不自动构成独立测试。
  - The study uses natural and synthetic semantic duplicates to examine shallow generalisation. **Application and limits**　Group related variants in the same split. Rewording alone cannot ensure independence.

---

<a id="t38-01"></a>

## 38.01　业务指标树与统一口径 · Metric trees and definitions

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C614　统一指标与语义层建设 · Metrics and semantic layer](prompts/cases-07.md#c614)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-07.md#c614)

> 为[同名指标]明确分母、时间窗、粒度和复算样例。
>
> Define denominator, period, grain and test cases for [metrics].

[本章目录 · Tasks](#tasks)　/　[原课中文](38.md#zh-38-01) · [Original EN](38.md#en-38-01)　/　[课程对读 · Courses](#courses)

**指标口径 · Metric definition**　同一指标在各部门的统一定义与计算规则。 The shared definition and calculation rule for a metric across teams.

![指标口径 · Metric definition — 同一指标在各部门的统一定义与计算规则。 The shared definition and calculation rule for a metric across teams.](figures/38-01.png)

**课程方法 · Course lens**　[加州大学伯克利分校 · UC Berkeley — Data 8 课程大纲 · Data 8 syllabus](https://data8.org/su26/syllabus/)

对照数据科学课程的学习安排，分开提交探索过程和用于检验的材料，注明哪些选择曾看过结果。 本题用“指标口径”检查退款进入分子或分母的规则。
Use the course sequence to separate exploration from testing. Record which decisions followed a look at the outcome. For this exercise, use Metric definition to examine refund policy for both counts.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把每个指标的分子分母和过滤条件写进指标字典 | 指标范围排除退款 | 退款进入分子或分母的规则 |
| Document numerator, denominator, and filters in a metric dictionary | Refunds excluded | refund policy for both counts |

**初阶 · Beginner**

> 我在做「业务指标树与统一口径」。用一个虚构小例子教我什么是“指标口径”。把每个指标的分子分母和过滤条件写进指标字典。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Metric trees and definitions. Teach me “Metric definition” with a small fictional example. Document numerator, denominator, and filters in a metric dictionary. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「业务指标树与统一口径」的指标口径。A 版先这样做。把每个指标的分子分母和过滤条件写进指标字典。B 版只改这个条件——指标范围排除退款。把变化与不变量分列。提交退款进入分子或分母的规则。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Metric definition in Metric trees and definitions. Version A — Document numerator, denominator, and filters in a metric dictionary. Change only this condition in B — Refunds excluded. Compare what changes and what holds. Document refund policy for both counts. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以数据分析师的视角评审「业务指标树与统一口径」。材料为[字段说明、匿名样本、观察期]。本题要检查指标口径。把每个指标的分子分母和过滤条件写进指标字典。先记录原判断，再引入情境“指标范围排除退款”。先写可比条件，再用一个边界样本复核。若趋势反转，指出哪条记录能区分真实变化和计算偏差。用几行数据示范计算，说明每行代表什么。重点复核退款进入分子或分母的规则。解释取舍时考虑这一点——口径不一致会让同一数字在不同报表里互相矛盾。未实测的部分写成待验证假设。

> Review Metric trees and definitions in the role of the data analyst using fictional or redacted material. Use [Data dictionary, anonymized sample and period]. Focus on Metric definition. Document numerator, denominator, and filters in a metric dictionary. Record the initial decision before the change “Refunds excluded”. Declare comparability conditions and check one boundary case. If the trend reverses, identify a record separating a real change from a calculation artefact. Work a small example and state what each row represents. Verify refund policy for both counts. Justify your decision in light of this observation — Inconsistent definitions make the same number disagree across reports. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

口径不一致会让同一数字在不同报表里互相矛盾。
Inconsistent definitions make the same number disagree across reports.

**方法借鉴 · Method transfer**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　/　[研究原文 · Source](https://arxiv.org/abs/2606.29955)

验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。 哪一点也适用于“指标范围排除退款”的情境？
Check values, formulas and charts separately. Offsetting errors can preserve a total. Which part transfers to the variation “Refunds excluded”?


---

<a id="t38-02"></a>

## 38.02　数据采集与埋点方案 · Analytics instrumentation

[本章目录 · Tasks](#tasks)　/　[原课中文](38.md#zh-38-02) · [Original EN](38.md#en-38-02)　/　[课程对读 · Courses](#courses)

**事件埋点 · Event tracking**　记录用户行为的数据采集点设计。 Design of data capture points for user behavior.

![事件埋点 · Event tracking — 记录用户行为的数据采集点设计。 Design of data capture points for user behavior.](figures/38-02.png)

**课程方法 · Course lens**　[加州大学伯克利分校 · UC Berkeley — Data 8 课程大纲 · Data 8 syllabus](https://data8.org/su26/syllabus/)

对照数据科学课程的学习安排，分开提交探索过程和用于检验的材料，注明哪些选择曾看过结果。 本题用“事件埋点”检查唯一事件键与重复次数。
Use the course sequence to separate exploration from testing. Record which decisions followed a look at the outcome. For this exercise, use Event tracking to examine event key and repeat count.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 为关键转化动作定义事件名、参数和触发时机 | 同一事件重复上报 | 唯一事件键与重复次数 |
| Define event names, parameters, and trigger timing for key actions | Event sent twice | event key and repeat count |

**初阶 · Beginner**

> 我在做「数据采集与埋点方案」。用一个虚构小例子教我什么是“事件埋点”。为关键转化动作定义事件名、参数和触发时机。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Analytics instrumentation. Teach me “Event tracking” with a small fictional example. Define event names, parameters, and trigger timing for key actions. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「数据采集与埋点方案」的事件埋点。A 版先这样做。为关键转化动作定义事件名、参数和触发时机。B 版只改这个条件——同一事件重复上报。把变化与不变量分列。提交唯一事件键与重复次数。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Event tracking in Analytics instrumentation. Version A — Define event names, parameters, and trigger timing for key actions. Change only this condition in B — Event sent twice. Compare what changes and what holds. Document event key and repeat count. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以数据分析师的视角评审「数据采集与埋点方案」。材料为[字段说明、匿名样本、观察期]。本题要检查事件埋点。为关键转化动作定义事件名、参数和触发时机。先记录原判断，再引入情境“同一事件重复上报”。先写可比条件，再用一个边界样本复核。若趋势反转，指出哪条记录能区分真实变化和计算偏差。用几行数据示范计算，说明每行代表什么。重点复核唯一事件键与重复次数。解释取舍时考虑这一点——漏埋或错埋会让后续分析缺少必要字段。未实测的部分写成待验证假设。

> Review Analytics instrumentation in the role of the data analyst using fictional or redacted material. Use [Data dictionary, anonymized sample and period]. Focus on Event tracking. Define event names, parameters, and trigger timing for key actions. Record the initial decision before the change “Event sent twice”. Declare comparability conditions and check one boundary case. If the trend reverses, identify a record separating a real change from a calculation artefact. Work a small example and state what each row represents. Verify event key and repeat count. Justify your decision in light of this observation — Missing or wrong events leave later analysis without needed fields. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

漏埋或错埋会让后续分析缺少必要字段。
Missing or wrong events leave later analysis without needed fields.

**方法借鉴 · Method transfer**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　/　[研究原文 · Source](https://arxiv.org/abs/2606.29955)

验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。 哪一点也适用于“同一事件重复上报”的情境？
Check values, formulas and charts separately. Offsetting errors can preserve a total. Which part transfers to the variation “Event sent twice”?


---

<a id="t38-03"></a>

## 38.03　数据管道与仓库建模 · Data pipelines and warehouses

[本章目录 · Tasks](#tasks)　/　[原课中文](38.md#zh-38-03) · [Original EN](38.md#en-38-03)　/　[课程对读 · Courses](#courses)

**维度建模 · Dimensional modeling**　面向查询的星型或雪花式数据组织方式。 Star or snowflake schema design for query workloads.

![维度建模 · Dimensional modeling — 面向查询的星型或雪花式数据组织方式。 Star or snowflake schema design for query workloads.](figures/38-03.png)

**课程方法 · Course lens**　[加州大学伯克利分校 · UC Berkeley — Data 8 课程大纲 · Data 8 syllabus](https://data8.org/su26/syllabus/)

对照数据科学课程的学习安排，分开提交探索过程和用于检验的材料，注明哪些选择曾看过结果。 本题用“维度建模”检查账户到个人的聚合规则。
Use the course sequence to separate exploration from testing. Record which decisions followed a look at the outcome. For this exercise, use Dimensional modeling to examine account-to-person aggregation.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把事实表和维度表按业务过程分层建好 | 一人关联多个账户 | 账户到个人的聚合规则 |
| Build fact and dimension tables by business process | Multiple accounts per person | account-to-person aggregation |

**初阶 · Beginner**

> 我在做「数据管道与仓库建模」。用一个虚构小例子教我什么是“维度建模”。把事实表和维度表按业务过程分层建好。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Data pipelines and warehouses. Teach me “Dimensional modeling” with a small fictional example. Build fact and dimension tables by business process. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「数据管道与仓库建模」的维度建模。A 版先这样做。把事实表和维度表按业务过程分层建好。B 版只改这个条件——一人关联多个账户。把变化与不变量分列。提交账户到个人的聚合规则。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Dimensional modeling in Data pipelines and warehouses. Version A — Build fact and dimension tables by business process. Change only this condition in B — Multiple accounts per person. Compare what changes and what holds. Document account-to-person aggregation. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以数据分析师的视角评审「数据管道与仓库建模」。材料为[字段说明、匿名样本、观察期]。本题要检查维度建模。把事实表和维度表按业务过程分层建好。先记录原判断，再引入情境“一人关联多个账户”。先写可比条件，再用一个边界样本复核。若趋势反转，指出哪条记录能区分真实变化和计算偏差。用几行数据示范计算，说明每行代表什么。重点复核账户到个人的聚合规则。解释取舍时考虑这一点——直接查原始日志会让聚合慢且口径难维护。未实测的部分写成待验证假设。

> Review Data pipelines and warehouses in the role of the data analyst using fictional or redacted material. Use [Data dictionary, anonymized sample and period]. Focus on Dimensional modeling. Build fact and dimension tables by business process. Record the initial decision before the change “Multiple accounts per person”. Declare comparability conditions and check one boundary case. If the trend reverses, identify a record separating a real change from a calculation artefact. Work a small example and state what each row represents. Verify account-to-person aggregation. Justify your decision in light of this observation — Querying raw logs makes aggregation slow and hard to maintain. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

直接查原始日志会让聚合慢且口径难维护。
Querying raw logs makes aggregation slow and hard to maintain.

**方法借鉴 · Method transfer**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　/　[研究原文 · Source](https://arxiv.org/abs/2606.29955)

验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。 哪一点也适用于“一人关联多个账户”的情境？
Check values, formulas and charts separately. Offsetting errors can preserve a total. Which part transfers to the variation “Multiple accounts per person”?


---

<a id="t38-04"></a>

## 38.04　数据质量与异常监测 · Data quality monitoring

[本章目录 · Tasks](#tasks)　/　[原课中文](38.md#zh-38-04) · [Original EN](38.md#en-38-04)　/　[课程对读 · Courses](#courses)

**数据断流 · Data outage**　上游停止向下游发送数据的故障状态。 A state where upstream stops sending data downstream.

![数据断流 · Data outage — 上游停止向下游发送数据的故障状态。 A state where upstream stops sending data downstream.](figures/38-04.png)

**课程方法 · Course lens**　[加州大学伯克利分校 · UC Berkeley — Data 8 课程大纲 · Data 8 syllabus](https://data8.org/su26/syllabus/)

对照数据科学课程的学习安排，分开提交探索过程和用于检验的材料，注明哪些选择曾看过结果。 本题用“数据断流”检查缺失时段与真零区分。
Use the course sequence to separate exploration from testing. Record which decisions followed a look at the outcome. For this exercise, use Data outage to examine missing interval versus real zero.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 监控每个管道的最后到达时间和行数波动 | 缺失连续两小时 | 缺失时段与真零区分 |
| Monitor last arrival time and row count drift per pipeline | Two-hour gap | missing interval versus real zero |

**初阶 · Beginner**

> 我在做「数据质量与异常监测」。用一个虚构小例子教我什么是“数据断流”。监控每个管道的最后到达时间和行数波动。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Data quality monitoring. Teach me “Data outage” with a small fictional example. Monitor last arrival time and row count drift per pipeline. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「数据质量与异常监测」的数据断流。A 版先这样做。监控每个管道的最后到达时间和行数波动。B 版只改这个条件——缺失连续两小时。把变化与不变量分列。提交缺失时段与真零区分。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Data outage in Data quality monitoring. Version A — Monitor last arrival time and row count drift per pipeline. Change only this condition in B — Two-hour gap. Compare what changes and what holds. Document missing interval versus real zero. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以数据分析师的视角评审「数据质量与异常监测」。材料为[字段说明、匿名样本、观察期]。本题要检查数据断流。监控每个管道的最后到达时间和行数波动。先记录原判断，再引入情境“缺失连续两小时”。先写可比条件，再用一个边界样本复核。若趋势反转，指出哪条记录能区分真实变化和计算偏差。用几行数据示范计算，说明每行代表什么。重点复核缺失时段与真零区分。解释取舍时考虑这一点——断流未被发现会让看板显示陈旧但看似正常的数。未实测的部分写成待验证假设。

> Review Data quality monitoring in the role of the data analyst using fictional or redacted material. Use [Data dictionary, anonymized sample and period]. Focus on Data outage. Monitor last arrival time and row count drift per pipeline. Record the initial decision before the change “Two-hour gap”. Declare comparability conditions and check one boundary case. If the trend reverses, identify a record separating a real change from a calculation artefact. Work a small example and state what each row represents. Verify missing interval versus real zero. Justify your decision in light of this observation — Undetected outages show stale but seemingly normal dashboard values. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

断流未被发现会让看板显示陈旧但看似正常的数。
Undetected outages show stale but seemingly normal dashboard values.

**方法借鉴 · Method transfer**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　/　[研究原文 · Source](https://arxiv.org/abs/2606.29955)

验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。 哪一点也适用于“缺失连续两小时”的情境？
Check values, formulas and charts separately. Offsetting errors can preserve a total. Which part transfers to the variation “Two-hour gap”?


---

<a id="t38-05"></a>

## 38.05　探索性数据分析 · Exploratory data analysis

[本章目录 · Tasks](#tasks)　/　[原课中文](38.md#zh-38-05) · [Original EN](38.md#en-38-05)　/　[课程对读 · Courses](#courses)

**缺失模式 · Missingness pattern**　数据中缺失值出现的系统性规律。 Systematic patterns behind missing values.

![缺失模式 · Missingness pattern — 数据中缺失值出现的系统性规律。 Systematic patterns behind missing values.](figures/38-05.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“缺失模式”检查分层后的缺失比例。
Link computation to inference, experiments and causal questions. For this exercise, use Missingness pattern to examine missingness by stratum.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 比较不同来源、时间段和人群的缺失比例并标记差异 | 高值更易缺失 | 分层后的缺失比例 |
| Compare missing rates by source, period and group | High values missing more often | missingness by stratum |

**初阶 · Beginner**

> 我在做「探索性数据分析」。用一个虚构小例子教我什么是“缺失模式”。比较不同来源、时间段和人群的缺失比例并标记差异。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Exploratory data analysis. Teach me “Missingness pattern” with a small fictional example. Compare missing rates by source, period and group. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「探索性数据分析」的缺失模式。A 版先这样做。比较不同来源、时间段和人群的缺失比例并标记差异。B 版只改这个条件——高值更易缺失。把变化与不变量分列。提交分层后的缺失比例。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Missingness pattern in Exploratory data analysis. Version A — Compare missing rates by source, period and group. Change only this condition in B — High values missing more often. Compare what changes and what holds. Document missingness by stratum. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以数据分析师的视角评审「探索性数据分析」。材料为[字段说明、匿名样本、观察期]。本题要检查缺失模式。比较不同来源、时间段和人群的缺失比例并标记差异。先记录原判断，再引入情境“高值更易缺失”。先写可比条件，再用一个边界样本复核。若趋势反转，指出哪条记录能区分真实变化和计算偏差。用几行数据示范计算，说明每行代表什么。重点复核分层后的缺失比例。解释取舍时考虑这一点——观测到的差异能提供线索，单看现有记录未必能判定缺失机制。未实测的部分写成待验证假设。

> Review Exploratory data analysis in the role of the data analyst using fictional or redacted material. Use [Data dictionary, anonymized sample and period]. Focus on Missingness pattern. Compare missing rates by source, period and group. Record the initial decision before the change “High values missing more often”. Declare comparability conditions and check one boundary case. If the trend reverses, identify a record separating a real change from a calculation artefact. Work a small example and state what each row represents. Verify missingness by stratum. Justify your decision in light of this observation — Observed differences are clues, but the records may not identify the missingness mechanism. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

观测到的差异能提供线索，单看现有记录未必能判定缺失机制。
Observed differences are clues, but the records may not identify the missingness mechanism.

**方法借鉴 · Method transfer**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　/　[研究原文 · Source](https://arxiv.org/abs/2606.29955)

验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。 哪一点也适用于“高值更易缺失”的情境？
Check values, formulas and charts separately. Offsetting errors can preserve a total. Which part transfers to the variation “High values missing more often”?


---

<a id="t38-06"></a>

## 38.06　经营看板与自动报告 · BI dashboards and reporting

[本章目录 · Tasks](#tasks)　/　[原课中文](38.md#zh-38-06) · [Original EN](38.md#en-38-06)　/　[课程对读 · Courses](#courses)

**刷新频率 · Refresh cadence**　看板数据更新的周期设定。 The scheduled interval for dashboard data updates.

![刷新频率 · Refresh cadence — 看板数据更新的周期设定。 The scheduled interval for dashboard data updates.](figures/38-06.png)

**课程方法 · Course lens**　[加州大学伯克利分校 · UC Berkeley — Data 8 课程大纲 · Data 8 syllabus](https://data8.org/su26/syllabus/)

对照数据科学课程的学习安排，分开提交探索过程和用于检验的材料，注明哪些选择曾看过结果。 本题用“刷新频率”检查最近完整数据对应时间。
Use the course sequence to separate exploration from testing. Record which decisions followed a look at the outcome. For this exercise, use Refresh cadence to examine latest complete observation time.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 根据决策时效选择实时、小时级或日更 | 延后一轮刷新 | 最近完整数据对应时间 |
| Choose real-time, hourly, or daily refresh based on decision needs | Refresh delayed | latest complete observation time |

**初阶 · Beginner**

> 我在做「经营看板与自动报告」。用一个虚构小例子教我什么是“刷新频率”。根据决策时效选择实时、小时级或日更。指出新手最容易看错的一处，用一句话教我检查。

> I am working on BI dashboards and reporting. Teach me “Refresh cadence” with a small fictional example. Choose real-time, hourly, or daily refresh based on decision needs. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「经营看板与自动报告」的刷新频率。A 版先这样做。根据决策时效选择实时、小时级或日更。B 版只改这个条件——延后一轮刷新。把变化与不变量分列。提交最近完整数据对应时间。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Refresh cadence in BI dashboards and reporting. Version A — Choose real-time, hourly, or daily refresh based on decision needs. Change only this condition in B — Refresh delayed. Compare what changes and what holds. Document latest complete observation time. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以数据分析师的视角评审「经营看板与自动报告」。材料为[字段说明、匿名样本、观察期]。本题要检查刷新频率。根据决策时效选择实时、小时级或日更。先记录原判断，再引入情境“延后一轮刷新”。先写可比条件，再用一个边界样本复核。若趋势反转，指出哪条记录能区分真实变化和计算偏差。用几行数据示范计算，说明每行代表什么。重点复核最近完整数据对应时间。解释取舍时考虑这一点——更新太慢会错过干预窗口，太快则成本高。未实测的部分写成待验证假设。

> Review BI dashboards and reporting in the role of the data analyst using fictional or redacted material. Use [Data dictionary, anonymized sample and period]. Focus on Refresh cadence. Choose real-time, hourly, or daily refresh based on decision needs. Record the initial decision before the change “Refresh delayed”. Declare comparability conditions and check one boundary case. If the trend reverses, identify a record separating a real change from a calculation artefact. Work a small example and state what each row represents. Verify latest complete observation time. Justify your decision in light of this observation — Too slow misses intervention windows, too fast raises cost. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

更新太慢会错过干预窗口，太快则成本高。
Too slow misses intervention windows, too fast raises cost.

**方法借鉴 · Method transfer**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　/　[研究原文 · Source](https://arxiv.org/abs/2606.29955)

验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。 哪一点也适用于“延后一轮刷新”的情境？
Check values, formulas and charts separately. Offsetting errors can preserve a total. Which part transfers to the variation “Refresh delayed”?


---

<a id="t38-07"></a>

## 38.07　漏斗、留存与同期群分析 · Funnels, retention and cohorts

[本章目录 · Tasks](#tasks)　/　[原课中文](38.md#zh-38-07) · [Original EN](38.md#en-38-07)　/　[课程对读 · Courses](#courses)

**同期群 · Cohort**　按首次行为时间划分的用户分组。 Users grouped by their first-action timestamp.

![同期群 · Cohort — 按首次行为时间划分的用户分组。 Users grouped by their first-action timestamp.](figures/38-07.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“同期群”检查两种分组下的入组人次。
Link computation to inference, experiments and causal questions. For this exercise, use Cohort to examine cohort membership under both rules.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 按注册月份分组再追踪各期留存曲线 | 按首购而非注册分组 | 两种分组下的入组人次 |
| Group by signup month and track retention curves per cohort | Group by first purchase | cohort membership under both rules |

**初阶 · Beginner**

> 我在做「漏斗、留存与同期群分析」。用一个虚构小例子教我什么是“同期群”。按注册月份分组再追踪各期留存曲线。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Funnels, retention and cohorts. Teach me “Cohort” with a small fictional example. Group by signup month and track retention curves per cohort. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「漏斗、留存与同期群分析」的同期群。A 版先这样做。按注册月份分组再追踪各期留存曲线。B 版只改这个条件——按首购而非注册分组。把变化与不变量分列。提交两种分组下的入组人次。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Cohort in Funnels, retention and cohorts. Version A — Group by signup month and track retention curves per cohort. Change only this condition in B — Group by first purchase. Compare what changes and what holds. Document cohort membership under both rules. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以数据分析师的视角评审「漏斗、留存与同期群分析」。材料为[字段说明、匿名样本、观察期]。本题要检查同期群。按注册月份分组再追踪各期留存曲线。先记录原判断，再引入情境“按首购而非注册分组”。先写可比条件，再用一个边界样本复核。若趋势反转，指出哪条记录能区分真实变化和计算偏差。用几行数据示范计算，说明每行代表什么。重点复核两种分组下的入组人次。解释取舍时考虑这一点——混在一起看平均留存会掩盖不同时期的真实差异。未实测的部分写成待验证假设。

> Review Funnels, retention and cohorts in the role of the data analyst using fictional or redacted material. Use [Data dictionary, anonymized sample and period]. Focus on Cohort. Group by signup month and track retention curves per cohort. Record the initial decision before the change “Group by first purchase”. Declare comparability conditions and check one boundary case. If the trend reverses, identify a record separating a real change from a calculation artefact. Work a small example and state what each row represents. Verify cohort membership under both rules. Justify your decision in light of this observation — Blended average retention hides true differences between periods. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

混在一起看平均留存会掩盖不同时期的真实差异。
Blended average retention hides true differences between periods.

**方法借鉴 · Method transfer**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　/　[研究原文 · Source](https://arxiv.org/abs/2606.29955)

验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。 哪一点也适用于“按首购而非注册分组”的情境？
Check values, formulas and charts separately. Offsetting errors can preserve a total. Which part transfers to the variation “Group by first purchase”?


---

<a id="t38-08"></a>

## 38.08　用户分群与价值分析 · Segmentation and customer value

[本章目录 · Tasks](#tasks)　/　[原课中文](38.md#zh-38-08) · [Original EN](38.md#en-38-08)　/　[课程对读 · Courses](#courses)

**客户生命周期价值 · Customer lifetime value**　单个客户在整个关系期内贡献的预期利润。 Expected profit from one customer over the full relationship.

![客户生命周期价值 · Customer lifetime value — 单个客户在整个关系期内贡献的预期利润。 Expected profit from one customer over the full relationship.](figures/38-08.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“客户生命周期价值”检查售后成本纳入后的净值。
Link computation to inference, experiments and causal questions. For this exercise, use Customer lifetime value to examine net value including support costs.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用历史毛利和流失率估算每位客户的未来贡献 | 成本口径加入售后 | 售后成本纳入后的净值 |
| Estimate future contribution per customer using historical margin and churn | Support cost included | net value including support costs |

**初阶 · Beginner**

> 我在做「用户分群与价值分析」。用一个虚构小例子教我什么是“客户生命周期价值”。用历史毛利和流失率估算每位客户的未来贡献。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Segmentation and customer value. Teach me “Customer lifetime value” with a small fictional example. Estimate future contribution per customer using historical margin and churn. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「用户分群与价值分析」的客户生命周期价值。A 版先这样做。用历史毛利和流失率估算每位客户的未来贡献。B 版只改这个条件——成本口径加入售后。把变化与不变量分列。提交售后成本纳入后的净值。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Customer lifetime value in Segmentation and customer value. Version A — Estimate future contribution per customer using historical margin and churn. Change only this condition in B — Support cost included. Compare what changes and what holds. Document net value including support costs. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以数据分析师的视角评审「用户分群与价值分析」。材料为[字段说明、匿名样本、观察期]。本题要检查客户生命周期价值。用历史毛利和流失率估算每位客户的未来贡献。先记录原判断，再引入情境“成本口径加入售后”。先写可比条件，再用一个边界样本复核。若趋势反转，指出哪条记录能区分真实变化和计算偏差。用几行数据示范计算，说明每行代表什么。重点复核售后成本纳入后的净值。解释取舍时考虑这一点——只看首单金额会低估长期高价值客户。未实测的部分写成待验证假设。

> Review Segmentation and customer value in the role of the data analyst using fictional or redacted material. Use [Data dictionary, anonymized sample and period]. Focus on Customer lifetime value. Estimate future contribution per customer using historical margin and churn. Record the initial decision before the change “Support cost included”. Declare comparability conditions and check one boundary case. If the trend reverses, identify a record separating a real change from a calculation artefact. Work a small example and state what each row represents. Verify net value including support costs. Justify your decision in light of this observation — Focusing only on first-order value undervalues long-term customers. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只看首单金额会低估长期高价值客户。
Focusing only on first-order value undervalues long-term customers.

**方法借鉴 · Method transfer**　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12413)

将同源变体放在同一数据划分内。换措辞并不自动构成独立测试。 哪一点也适用于“成本口径加入售后”的情境？
Group related variants in the same split. Rewording alone cannot ensure independence. Which part transfers to the variation “Support cost included”?


---

<a id="t38-09"></a>

## 38.09　A/B 测试设计与解读 · A/B tests

**[加练 M094　同时比较几十项指标 · Control a family of comparisons · Practice](fieldbook/practice-16.md#m094)**

> 把[指标和试验假设]分成主次与探索性，说明哪些比较算同一组。按给定校正规则列出调整前后变化，保留所有未通过项。

> Group [metrics and hypotheses] as primary, secondary or exploratory. Define comparison families and apply the supplied adjustment. Retain all results.

[本章目录 · Tasks](#tasks)　/　[原课中文](38.md#zh-38-09) · [Original EN](38.md#en-38-09)　/　[课程对读 · Courses](#courses)

**样本量 · Sample size**　检测特定效应所需的最小观测数。 Minimum observations needed to detect a given effect.

![样本量 · Sample size — 检测特定效应所需的最小观测数。 Minimum observations needed to detect a given effect.](figures/38-09.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“样本量”检查流失后独立观测单位数与原功效假设。
Link computation to inference, experiments and causal questions. For this exercise, use Sample size to examine independent units remaining and original power assumptions.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 列出基线、最小可检测差异、显著性水平和功效，核对分组方式 | 中途流失四分之一 | 流失后独立观测单位数与原功效假设 |
| List baseline, minimum detectable effect, significance level and power, then check the allocation scheme | One quarter of the sample drops out | independent units remaining and original power assumptions |

**初阶 · Beginner**

> 我在做「A/B 测试设计与解读」。用一个虚构小例子教我什么是“样本量”。列出基线、最小可检测差异、显著性水平和功效，核对分组方式。指出新手最容易看错的一处，用一句话教我检查。

> I am working on A/B tests. Teach me “Sample size” with a small fictional example. List baseline, minimum detectable effect, significance level and power, then check the allocation scheme. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「A/B 测试设计与解读」的样本量。A 版先这样做。列出基线、最小可检测差异、显著性水平和功效，核对分组方式。B 版只改这个条件——中途流失四分之一。把变化与不变量分列。提交流失后独立观测单位数与原功效假设。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Sample size in A/B tests. Version A — List baseline, minimum detectable effect, significance level and power, then check the allocation scheme. Change only this condition in B — One quarter of the sample drops out. Compare what changes and what holds. Document independent units remaining and original power assumptions. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以数据分析师的视角评审「A/B 测试设计与解读」。材料为[字段说明、匿名样本、观察期]。本题要检查样本量。列出基线、最小可检测差异、显著性水平和功效，核对分组方式。先记录原判断，再引入情境“中途流失四分之一”。按分配单位重算留存数量，区分功效下降与选择偏差，说明为何简单补足人数不能排除两者。把依据、判断、未决项放在同一张核对表里。重点复核流失后独立观测单位数与原功效假设。解释取舍时考虑这一点——忽略功效或相关的观测单位会低估所需数据量。未实测的部分写成待验证假设。

> Review A/B tests in the role of the data analyst using fictional or redacted material. Use [Data dictionary, anonymized sample and period]. Focus on Sample size. List baseline, minimum detectable effect, significance level and power, then check the allocation scheme. Record the initial decision before the change “One quarter of the sample drops out”. Recount retained allocation units, separate power loss from selection bias and explain why adding observations alone cannot rule out both. Group evidence, judgments and unresolved questions in a single checklist. Verify independent units remaining and original power assumptions. Justify your decision in light of this observation — Ignoring power or correlated observations can understate sample needs. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

忽略功效或相关的观测单位会低估所需数据量。
Ignoring power or correlated observations can understate sample needs.

**方法借鉴 · Method transfer**　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12413)

将同源变体放在同一数据划分内。换措辞并不自动构成独立测试。 哪一点也适用于“中途流失四分之一”的情境？
Group related variants in the same split. Rewording alone cannot ensure independence. Which part transfers to the variation “One quarter of the sample drops out”?


---

<a id="t38-10"></a>

## 38.10　回归分析与因果推断 · Regression and causal analysis

**[加练 B13　因果图与变量选择 · Causal diagrams and variable selection · Practice](guides/PRACTICE.md#b13)**

> 针对[研究问题]画两种可能的因果图，逐条注明箭头依据。比较同一变量在不同假设下适不适合作为控制项。

> Draw two causal diagrams for [question]. State the basis for each arrow and compare whether the same variable should be controlled under each assumption.

[本章目录 · Tasks](#tasks)　/　[原课中文](38.md#zh-38-10) · [Original EN](38.md#en-38-10)　/　[课程对读 · Courses](#courses)

**混杂变量 · Confounding variable**　同时影响处理组和结果的外部因素。 An external factor affecting both treatment and outcome.

![混杂变量 · Confounding variable — 同时影响处理组和结果的外部因素。 An external factor affecting both treatment and outcome.](figures/38-10.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“混杂变量”检查干预前的组间差异。
Link computation to inference, experiments and causal questions. For this exercise, use Confounding variable to examine pre-intervention group gap.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在设计阶段识别并控制可能的混杂因素 | 两组基线差异大 | 干预前的组间差异 |
| Identify and control potential confounders during design | Baselines differ | pre-intervention group gap |

**初阶 · Beginner**

> 我在做「回归分析与因果推断」。用一个虚构小例子教我什么是“混杂变量”。在设计阶段识别并控制可能的混杂因素。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Regression and causal analysis. Teach me “Confounding variable” with a small fictional example. Identify and control potential confounders during design. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「回归分析与因果推断」的混杂变量。A 版先这样做。在设计阶段识别并控制可能的混杂因素。B 版只改这个条件——两组基线差异大。把变化与不变量分列。提交干预前的组间差异。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Confounding variable in Regression and causal analysis. Version A — Identify and control potential confounders during design. Change only this condition in B — Baselines differ. Compare what changes and what holds. Document pre-intervention group gap. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以数据分析师的视角评审「回归分析与因果推断」。材料为[字段说明、匿名样本、观察期]。本题要检查混杂变量。在设计阶段识别并控制可能的混杂因素。先记录原判断，再引入情境“两组基线差异大”。先写可比条件，再用一个边界样本复核。若趋势反转，指出哪条记录能区分真实变化和计算偏差。用几行数据示范计算，说明每行代表什么。重点复核干预前的组间差异。解释取舍时考虑这一点——忽略混杂会把相关性错误当作因果。未实测的部分写成待验证假设。

> Review Regression and causal analysis in the role of the data analyst using fictional or redacted material. Use [Data dictionary, anonymized sample and period]. Focus on Confounding variable. Identify and control potential confounders during design. Record the initial decision before the change “Baselines differ”. Declare comparability conditions and check one boundary case. If the trend reverses, identify a record separating a real change from a calculation artefact. Work a small example and state what each row represents. Verify pre-intervention group gap. Justify your decision in light of this observation — Ignoring confounders mistakes correlation for causation. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

忽略混杂会把相关性错误当作因果。
Ignoring confounders mistakes correlation for causation.

**方法借鉴 · Method transfer**　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12413)

将同源变体放在同一数据划分内。换措辞并不自动构成独立测试。 哪一点也适用于“两组基线差异大”的情境？
Group related variants in the same split. Rewording alone cannot ensure independence. Which part transfers to the variation “Baselines differ”?


---

<a id="t38-11"></a>

## 38.11　时间序列与销量预测 · Time series and demand forecasts

[本章目录 · Tasks](#tasks)　/　[原课中文](38.md#zh-38-11) · [Original EN](38.md#en-38-11)　/　[课程对读 · Courses](#courses)

**季节性分解 · Seasonal decomposition**　把序列拆成趋势、季节和残差成分。 Splitting a series into trend, seasonal, and residual parts.

![季节性分解 · Seasonal decomposition — 把序列拆成趋势、季节和残差成分。 Splitting a series into trend, seasonal, and residual parts.](figures/38-11.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“季节性分解”检查节庆对齐后的月度残差。
Link computation to inference, experiments and causal questions. For this exercise, use Seasonal decomposition to examine residuals after holiday alignment.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 并列原序列、趋势、季节分量与剩余波动，回测预测误差 | 节庆日期跨月 | 节庆对齐后的月度残差 |
| Compare the series, trend, seasonal component and remainder and backtest forecasts | Holiday crosses months | residuals after holiday alignment |

**初阶 · Beginner**

> 我在做「时间序列与销量预测」。用一个虚构小例子教我什么是“季节性分解”。并列原序列、趋势、季节分量与剩余波动，回测预测误差。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Time series and demand forecasts. Teach me “Seasonal decomposition” with a small fictional example. Compare the series, trend, seasonal component and remainder and backtest forecasts. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「时间序列与销量预测」的季节性分解。A 版先这样做。并列原序列、趋势、季节分量与剩余波动，回测预测误差。B 版只改这个条件——节庆日期跨月。把变化与不变量分列。提交节庆对齐后的月度残差。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Seasonal decomposition in Time series and demand forecasts. Version A — Compare the series, trend, seasonal component and remainder and backtest forecasts. Change only this condition in B — Holiday crosses months. Compare what changes and what holds. Document residuals after holiday alignment. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以数据分析师的视角评审「时间序列与销量预测」。材料为[字段说明、匿名样本、观察期]。本题要检查季节性分解。并列原序列、趋势、季节分量与剩余波动，回测预测误差。先记录原判断，再引入情境“节庆日期跨月”。先写可比条件，再用一个边界样本复核。若趋势反转，指出哪条记录能区分真实变化和计算偏差。用几行数据示范计算，说明每行代表什么。重点复核节庆对齐后的月度残差。解释取舍时考虑这一点——直接拟合会把周期性当成趋势外推。未实测的部分写成待验证假设。

> Review Time series and demand forecasts in the role of the data analyst using fictional or redacted material. Use [Data dictionary, anonymized sample and period]. Focus on Seasonal decomposition. Compare the series, trend, seasonal component and remainder and backtest forecasts. Record the initial decision before the change “Holiday crosses months”. Declare comparability conditions and check one boundary case. If the trend reverses, identify a record separating a real change from a calculation artefact. Work a small example and state what each row represents. Verify residuals after holiday alignment. Justify your decision in light of this observation — Direct fitting treats cycles as trend and extrapolates wrongly. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

直接拟合会把周期性当成趋势外推。
Direct fitting treats cycles as trend and extrapolates wrongly.

**方法借鉴 · Method transfer**　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12413)

将同源变体放在同一数据划分内。换措辞并不自动构成独立测试。 哪一点也适用于“节庆日期跨月”的情境？
Group related variants in the same split. Rewording alone cannot ensure independence. Which part transfers to the variation “Holiday crosses months”?


---

<a id="t38-12"></a>

## 38.12　路径规划与资源优化 · Routing and allocation

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C622　多目标资源分配优化 · Multi-objective allocation](prompts/cases-07.md#c622)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-07.md#c622)

> 按[资源上限]同时比较成本、时长和公平性，列三个不能兼得的选择，说明放宽哪条约束才能改善。
>
> Compare cost, time and fairness under [limits]. Give three trade-offs and identify which constraint to relax.

[本章目录 · Tasks](#tasks)　/　[原课中文](38.md#zh-38-12) · [Original EN](38.md#en-38-12)　/　[课程对读 · Courses](#courses)

**约束满足 · Constraint satisfaction**　在可行解空间中寻找满足全部限制的方案。 Finding a solution that meets all restrictions within feasible space.

![约束满足 · Constraint satisfaction — 在可行解空间中寻找满足全部限制的方案。 Finding a solution that meets all restrictions within feasible space.](figures/38-12.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“约束满足”检查不能同时满足的约束子集。
Link computation to inference, experiments and causal questions. For this exercise, use Constraint satisfaction to examine incompatible constraint subset.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把硬约束写入模型而非事后人工调整 | 约束相互冲突 | 不能同时满足的约束子集 |
| Encode hard constraints in the model instead of manual post-fixing | Constraints conflict | incompatible constraint subset |

**初阶 · Beginner**

> 我在做「路径规划与资源优化」。用一个虚构小例子教我什么是“约束满足”。把硬约束写入模型而非事后人工调整。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Routing and allocation. Teach me “Constraint satisfaction” with a small fictional example. Encode hard constraints in the model instead of manual post-fixing. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「路径规划与资源优化」的约束满足。A 版先这样做。把硬约束写入模型而非事后人工调整。B 版只改这个条件——约束相互冲突。把变化与不变量分列。提交不能同时满足的约束子集。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Constraint satisfaction in Routing and allocation. Version A — Encode hard constraints in the model instead of manual post-fixing. Change only this condition in B — Constraints conflict. Compare what changes and what holds. Document incompatible constraint subset. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以数据分析师的视角评审「路径规划与资源优化」。材料为[字段说明、匿名样本、观察期]。本题要检查约束满足。把硬约束写入模型而非事后人工调整。先记录原判断，再引入情境“约束相互冲突”。先写可比条件，再用一个边界样本复核。若趋势反转，指出哪条记录能区分真实变化和计算偏差。用几行数据示范计算，说明每行代表什么。重点复核不能同时满足的约束子集。解释取舍时考虑这一点——事后调整容易违反产能或库存上限。未实测的部分写成待验证假设。

> Review Routing and allocation in the role of the data analyst using fictional or redacted material. Use [Data dictionary, anonymized sample and period]. Focus on Constraint satisfaction. Encode hard constraints in the model instead of manual post-fixing. Record the initial decision before the change “Constraints conflict”. Declare comparability conditions and check one boundary case. If the trend reverses, identify a record separating a real change from a calculation artefact. Work a small example and state what each row represents. Verify incompatible constraint subset. Justify your decision in light of this observation — Post-hoc adjustments can violate capacity or inventory limits. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

事后调整容易违反产能或库存上限。
Post-hoc adjustments can violate capacity or inventory limits.

**方法借鉴 · Method transfer**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　/　[研究原文 · Source](https://arxiv.org/abs/2606.29955)

验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。 哪一点也适用于“约束相互冲突”的情境？
Check values, formulas and charts separately. Offsetting errors can preserve a total. Which part transfers to the variation “Constraints conflict”?


---

<a id="t38-13"></a>

## 38.13　地理信息与空间分析 · GIS and spatial analytics

[本章目录 · Tasks](#tasks)　/　[原课中文](38.md#zh-38-13) · [Original EN](38.md#en-38-13)　/　[课程对读 · Courses](#courses)

**空间自相关 · Spatial autocorrelation**　相邻区域数值趋于相似的现象。 Tendency for nearby areas to have similar values.

![空间自相关 · Spatial autocorrelation — 相邻区域数值趋于相似的现象。 Tendency for nearby areas to have similar values.](figures/38-13.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“空间自相关”检查跨区重复样本清单。
Link computation to inference, experiments and causal questions. For this exercise, use Spatial autocorrelation to examine observations shared across regions.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 先定义邻接规则，再比较不同空间权重下的莫兰指数 | 相邻区域共享样本 | 跨区重复样本清单 |
| Define neighbors and compare Moran’s I across spatial weighting schemes | Adjacent areas share observations | observations shared across regions |

**初阶 · Beginner**

> 我在做「地理信息与空间分析」。用一个虚构小例子教我什么是“空间自相关”。先定义邻接规则，再比较不同空间权重下的莫兰指数。指出新手最容易看错的一处，用一句话教我检查。

> I am working on GIS and spatial analytics. Teach me “Spatial autocorrelation” with a small fictional example. Define neighbors and compare Moran’s I across spatial weighting schemes. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「地理信息与空间分析」的空间自相关。A 版先这样做。先定义邻接规则，再比较不同空间权重下的莫兰指数。B 版只改这个条件——相邻区域共享样本。把变化与不变量分列。提交跨区重复样本清单。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Spatial autocorrelation in GIS and spatial analytics. Version A — Define neighbors and compare Moran’s I across spatial weighting schemes. Change only this condition in B — Adjacent areas share observations. Compare what changes and what holds. Document observations shared across regions. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以数据分析师的视角评审「地理信息与空间分析」。材料为[字段说明、匿名样本、观察期]。本题要检查空间自相关。先定义邻接规则，再比较不同空间权重下的莫兰指数。先记录原判断，再引入情境“相邻区域共享样本”。先写可比条件，再用一个边界样本复核。若趋势反转，指出哪条记录能区分真实变化和计算偏差。用几行数据示范计算，说明每行代表什么。重点复核跨区重复样本清单。解释取舍时考虑这一点——忽略空间依赖会让标准误偏小、显著性虚高。未实测的部分写成待验证假设。

> Review GIS and spatial analytics in the role of the data analyst using fictional or redacted material. Use [Data dictionary, anonymized sample and period]. Focus on Spatial autocorrelation. Define neighbors and compare Moran’s I across spatial weighting schemes. Record the initial decision before the change “Adjacent areas share observations”. Declare comparability conditions and check one boundary case. If the trend reverses, identify a record separating a real change from a calculation artefact. Work a small example and state what each row represents. Verify observations shared across regions. Justify your decision in light of this observation — Ignoring spatial dependence understates standard errors and inflates significance. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

忽略空间依赖会让标准误偏小、显著性虚高。
Ignoring spatial dependence understates standard errors and inflates significance.

**方法借鉴 · Method transfer**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　/　[研究原文 · Source](https://arxiv.org/abs/2606.29955)

验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。 哪一点也适用于“相邻区域共享样本”的情境？
Check values, formulas and charts separately. Offsetting errors can preserve a total. Which part transfers to the variation “Adjacent areas share observations”?


---

<a id="t38-14"></a>

## 38.14　数据故事与可视化选择 · Data storytelling

[本章目录 · Tasks](#tasks)　/　[原课中文](38.md#zh-38-14) · [Original EN](38.md#en-38-14)　/　[课程对读 · Courses](#courses)

**图表类型匹配 · Chart-type fit**　根据数据结构和目的选择合适图形。 Choosing the right graphic for the data structure and purpose.

![图表类型匹配 · Chart-type fit — 根据数据结构和目的选择合适图形。 Choosing the right graphic for the data structure and purpose.](figures/38-14.png)

**课程方法 · Course lens**　[加州大学伯克利分校 · UC Berkeley — Data 8 课程大纲 · Data 8 syllabus](https://data8.org/su26/syllabus/)

对照数据科学课程的学习安排，分开提交探索过程和用于检验的材料，注明哪些选择曾看过结果。 本题用“图表类型匹配”检查十二项的排序与可读标签。
Use the course sequence to separate exploration from testing. Record which decisions followed a look at the outcome. For this exercise, use Chart-type fit to examine ordered legible labels for twelve items.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 比较类别用条形图而非饼图 | 比较对象增加到十二个 | 十二项的排序与可读标签 |
| Use bar charts instead of pie charts for category comparison | Twelve groups now | ordered legible labels for twelve items |

**初阶 · Beginner**

> 我在做「数据故事与可视化选择」。用一个虚构小例子教我什么是“图表类型匹配”。比较类别用条形图而非饼图。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Data storytelling. Teach me “Chart-type fit” with a small fictional example. Use bar charts instead of pie charts for category comparison. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「数据故事与可视化选择」的图表类型匹配。A 版先这样做。比较类别用条形图而非饼图。B 版只改这个条件——比较对象增加到十二个。把变化与不变量分列。提交十二项的排序与可读标签。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Chart-type fit in Data storytelling. Version A — Use bar charts instead of pie charts for category comparison. Change only this condition in B — Twelve groups now. Compare what changes and what holds. Document ordered legible labels for twelve items. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以数据分析师的视角评审「数据故事与可视化选择」。材料为[字段说明、匿名样本、观察期]。本题要检查图表类型匹配。比较类别用条形图而非饼图。先记录原判断，再引入情境“比较对象增加到十二个”。先写可比条件，再用一个边界样本复核。若趋势反转，指出哪条记录能区分真实变化和计算偏差。用几行数据示范计算，说明每行代表什么。重点复核十二项的排序与可读标签。解释取舍时考虑这一点——饼图难以精确比较多个扇区大小。未实测的部分写成待验证假设。

> Review Data storytelling in the role of the data analyst using fictional or redacted material. Use [Data dictionary, anonymized sample and period]. Focus on Chart-type fit. Use bar charts instead of pie charts for category comparison. Record the initial decision before the change “Twelve groups now”. Declare comparability conditions and check one boundary case. If the trend reverses, identify a record separating a real change from a calculation artefact. Work a small example and state what each row represents. Verify ordered legible labels for twelve items. Justify your decision in light of this observation — Pie slices are hard to compare precisely when there are many categories. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

饼图难以精确比较多个扇区大小。
Pie slices are hard to compare precisely when there are many categories.

**方法借鉴 · Method transfer**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　/　[研究原文 · Source](https://arxiv.org/abs/2606.29955)

验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。 哪一点也适用于“比较对象增加到十二个”的情境？
Check values, formulas and charts separately. Offsetting errors can preserve a total. Which part transfers to the variation “Twelve groups now”?

[回到本章 · Top](#start)　/　[全部工作室 · All studios](STUDIOS.md)　/　[**39　机器学习与模型开发 · Machine learning & model development**](studio-39.md)
