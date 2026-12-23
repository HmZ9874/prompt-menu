# 88　数据分析平台 · Data analytics platform　·　1/1

[88　数据分析平台 · Data analytics platform](project-88.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p88)

**图解分册 · Illustrated volumes**　[88.01–88.18](cards-88-1.md)

建立可追溯的借阅运营看板 · Build a traceable lending dashboard

原有图例保留原练习场景。先看图理解原理，再把自己的材料带入分级提示词。每张卡可独立练习。<br>
Earlier illustrations retain their own cases. Use them to read the principle, then bring your project to the prompts. Each card can be studied separately.

[88.01 管理问题与指标树 · Decisions and metrics](#88-01) · [88.02 来源与血缘 · Lineage](#88-02) · [88.03 事实粒度 · Fact grain](#88-03) · [88.04 采集与埋点 · Instrumentation](#88-04) · [88.05 更新与历史 · Refresh and history](#88-05) · [88.06 缺失和异常 · Data quality](#88-06) · [88.07 关联与重复 · Join multiplicity](#88-07) · [88.08 整形和透视 · Reshaping](#88-08) · [88.09 语义层与权限 · Semantics and access](#88-09) · [88.10 描述与分位数 · Descriptive summaries](#88-10) · [88.11 比率和分母 · Rates and bases](#88-11) · [88.12 拆分与归因 · Segmentation](#88-12) · [88.13 时间和留存 · Time and retention](#88-13) · [88.14 图表和注释 · Chart design](#88-14) · [88.15 仪表盘与下钻 · Drill-down](#88-15) · [88.16 查询与性能 · Query performance](#88-16) · [88.17 对账与发布 · Reconcile and release](#88-17) · [88.18 告警和变更 · Monitoring and change](#88-18)

<a id="88-01"></a>

## 88.01　管理问题与指标树 · Decisions and metrics

**本节交付 · Deliverable**　借阅指标树 · loan metrics

[指标口径 · Metric definition](#38-01) · [指标树 · Metric tree](#x38-1a) · [指标字典 · Metric dictionary](#x38-1b) · [指标分解 · Metric decomposition](#03-06)

<a id="38-01"></a>

### 指标口径 · Metric definition

[88.01　管理问题与指标树 · Decisions and metrics](project-88.md#s01)　·　`38.01`

同一指标在各部门的统一定义与计算规则。<br>
The shared definition and calculation rule for a metric across teams.

![指标口径 · Metric definition](figures/38-01.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“管理问题与指标树”这一步，用一个小例子说明指标口径。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show metric definition in a small example for decisions and metrics. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出借阅指标树，标出指标口径的依据。原练习是“把每个指标的分子分母和过滤条件写进指标字典”。写出迁移到管理问题与指标树时必须改动的一个假设。

Use [my inputs] to produce this evidence — loan metrics. Mark an example of metric definition. Compare with the reference exercise “Document numerator, denominator, and filters in a metric dictionary”. Which assumption changes for decisions and metrics?

**高阶 · Advanced**　请以分析工程师的视角审查[我的借阅指标树]。按“同一指标在各部门的统一定义与计算规则”判断指标口径是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my loan metrics] for metric definition. Apply this definition — The shared definition and calculation rule for a metric across teams. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　口径不一致会让同一数字在不同报表里互相矛盾。

Inconsistent definitions make the same number disagree across reports.

[↑ 88.01](#88-01) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="x38-1a"></a>

### 指标树 · Metric tree

[88.01　管理问题与指标树 · Decisions and metrics](project-88.md#s01)　·　`x38-1a`

按业务逻辑拆解目标的关系图。<br>
Hierarchical breakdown of business goals into drivers.

![指标树 · Metric tree](figures/x38-1a.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。以管理问题与指标树为例，用两句话对比“指标树 / 指标字典”。哪一处体现指标树？

Build a traceable lending dashboard. Contrast “Metric tree / Metric dictionary” in decisions and metrics in two sentences. Point to metric tree.

**中阶 · Intermediate**　为管理问题与指标树做一份借阅指标树。把[我的材料]按“指标树 / 指标字典”分列，标出需要同时考虑两者的地方。

Produce this evidence for decisions and metrics — loan metrics. Sort [my material] under “Metric tree / Metric dictionary”. Flag a decision that needs both.

**高阶 · Advanced**　作为分析工程师复核[我的借阅指标树]。如果把“指标树 / 指标字典”混用，哪项判断会变？用一个边界例、一项可观察证据解释指标树的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my loan metrics]. Which decision changes if “Metric tree / Metric dictionary” are confused? Give a borderline case, an observable test for metric tree and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　指标树 / 指标字典。知道指标关系后仍要查各自的计量口径。

Metric tree / Metric dictionary. A dependency map still needs precise definitions.

[↑ 88.01](#88-01) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="x38-1b"></a>

### 指标字典 · Metric dictionary

[88.01　管理问题与指标树 · Decisions and metrics](project-88.md#s01)　·　`x38-1b`

集中登记指标定义与口径的文档库。<br>
Centralized registry of metric definitions and standards.

![指标字典 · Metric dictionary](figures/x38-1b.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。以管理问题与指标树为例，用两句话对比“指标字典 / 指标树”。哪一处体现指标字典？

Build a traceable lending dashboard. Contrast “Metric dictionary / Metric tree” in decisions and metrics in two sentences. Point to metric dictionary.

**中阶 · Intermediate**　为管理问题与指标树做一份借阅指标树。把[我的材料]按“指标字典 / 指标树”分列，标出需要同时考虑两者的地方。

Produce this evidence for decisions and metrics — loan metrics. Sort [my material] under “Metric dictionary / Metric tree”. Flag a decision that needs both.

**高阶 · Advanced**　作为分析工程师复核[我的借阅指标树]。如果把“指标字典 / 指标树”混用，哪项判断会变？用一个边界例、一项可观察证据解释指标字典的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my loan metrics]. Which decision changes if “Metric dictionary / Metric tree” are confused? Give a borderline case, an observable test for metric dictionary and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　指标字典 / 指标树。知道指标关系后仍要查各自的计量口径。

Metric dictionary / Metric tree. A dependency map still needs precise definitions.

[↑ 88.01](#88-01) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="03-06"></a>

### 指标分解 · Metric decomposition

[88.01　管理问题与指标树 · Decisions and metrics](project-88.md#s01)　·　`03.06`

把汇总指标拆成可分别核对的组成项。<br>
Breaking an aggregate into components that can be checked separately.

![指标分解 · Metric decomposition](figures/03-06.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“管理问题与指标树”这一步，用一个小例子说明指标分解。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show metric decomposition in a small example for decisions and metrics. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出借阅指标树，标出指标分解的依据。原练习是“把销售额分解成访问量、成交率与客单价并复算”。写出迁移到管理问题与指标树时必须改动的一个假设。

Use [my inputs] to produce this evidence — loan metrics. Mark an example of metric decomposition. Compare with the reference exercise “Reconstruct revenue from visits, conversion rate and average order value”. Which assumption changes for decisions and metrics?

**高阶 · Advanced**　请以分析工程师的视角审查[我的借阅指标树]。按“把汇总指标拆成可分别核对的组成项”判断指标分解是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my loan metrics] for metric decomposition. Apply this definition — Breaking an aggregate into components that can be checked separately. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　分解能指出变化发生在哪里，但不能单独证明原因。

A breakdown locates changes without establishing their causes.

[↑ 88.01](#88-01) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="88-02"></a>

## 88.02　来源与血缘 · Lineage

**本节交付 · Deliverable**　原始行到图表路径 · row-to-chart trace

[数据血缘 · Data lineage](#t88-01) · [数据溯源 · Data provenance](#34-11) · [字段映射 · Field mapping](#10-04) · [统计口径 · Statistical scope](#09-06)

<a id="t88-01"></a>

### 数据血缘 · Data lineage

[88.02　来源与血缘 · Lineage](project-88.md#s02)　·　`T88.01`

展示从原始来源到指标的变换链。<br>
Trace transformations from source to metric.

![数据血缘 · Data lineage](figures/px-88-01.png)

明细 → 按周 → 看板 · Rows → Group → Chart

**初阶 · Beginner**　建立可追溯的借阅运营看板。用“明细 → 按周 → 看板”演示数据血缘，让我指出在哪一步可以看出效果。

Build a traceable lending dashboard. Show data lineage with “Rows → Group → Chart”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对来源与血缘，把“明细 → 按周 → 看板”换成[我的材料]里的例子。保留数据血缘的关键关系，做出原始行到图表路径并标一处可能失败的地方。

For lineage, adapt “Rows → Group → Chart” to [my material]. Show how data lineage works in the new case. Produce this evidence — row-to-chart trace. Mark one possible failure.

**高阶 · Advanced**　作为分析工程师，审查[我的原始行到图表路径]中的数据血缘。已知“指标异常时能定位受影响步骤”。从周报数字回查到被排除的取消记录。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an analytics engineer, review data lineage in [my row-to-chart trace]. Use this criterion — Locate the first affected transformation. Trace a weekly total to the excluded cancellation. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　指标异常时能定位受影响步骤。

Locate the first affected transformation.

[↑ 88.02](#88-02) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="34-11"></a>

### 数据溯源 · Data provenance

[88.02　来源与血缘 · Lineage](project-88.md#s02)　·　`34.11`

说明统计数字的采集方法。<br>
Explaining how figures were collected.

![数据溯源 · Data provenance](figures/34-11.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“来源与血缘”这一步，用一个小例子说明数据溯源。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show data provenance in a small example for lineage. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出原始行到图表路径，标出数据溯源的依据。原练习是“标注样本量时间范围和计算方法”。写出迁移到来源与血缘时必须改动的一个假设。

Use [my inputs] to produce this evidence — row-to-chart trace. Mark an example of data provenance. Compare with the reference exercise “Note sample size period and calculation method”. Which assumption changes for lineage?

**高阶 · Advanced**　请以分析工程师的视角审查[我的原始行到图表路径]。按“说明统计数字的采集方法”判断数据溯源是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my row-to-chart trace] for data provenance. Apply this definition — Explaining how figures were collected. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　无法溯源的数据经不起同行复核。

Unsourced data fails peer review.

[↑ 88.02](#88-02) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="10-04"></a>

### 字段映射 · Field mapping

[88.02　来源与血缘 · Lineage](project-88.md#s02)　·　`10.04`

把文档内容对应到固定数据项。<br>
Matching document content to fixed data fields.

![字段映射 · Field mapping](figures/10-04.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“来源与血缘”这一步，用一个小例子说明字段映射。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show field mapping in a small example for lineage. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出原始行到图表路径，标出字段映射的依据。原练习是“把发票上的金额填入指定金额栏”。写出迁移到来源与血缘时必须改动的一个假设。

Use [my inputs] to produce this evidence — row-to-chart trace. Mark an example of field mapping. Compare with the reference exercise “Place the invoice amount into the designated field”. Which assumption changes for lineage?

**高阶 · Advanced**　请以分析工程师的视角审查[我的原始行到图表路径]。按“把文档内容对应到固定数据项”判断字段映射是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my row-to-chart trace] for field mapping. Apply this definition — Matching document content to fixed data fields. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　把备注里的数字当成金额会造成错账。

Note text can be misread as the payable amount.

[↑ 88.02](#88-02) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="09-06"></a>

### 统计口径 · Statistical scope

[88.02　来源与血缘 · Lineage](project-88.md#s02)　·　`09.06`

指标计算时包含与排除的范围。<br>
What the metric includes and excludes.

![统计口径 · Statistical scope](figures/09-06.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“来源与血缘”这一步，用一个小例子说明统计口径。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show statistical scope in a small example for lineage. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出原始行到图表路径，标出统计口径的依据。原练习是“核对分子分母是否使用同一人群”。写出迁移到来源与血缘时必须改动的一个假设。

Use [my inputs] to produce this evidence — row-to-chart trace. Mark an example of statistical scope. Compare with the reference exercise “Check numerator and denominator use the same population”. Which assumption changes for lineage?

**高阶 · Advanced**　请以分析工程师的视角审查[我的原始行到图表路径]。按“指标计算时包含与排除的范围”判断统计口径是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my row-to-chart trace] for statistical scope. Apply this definition — What the metric includes and excludes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　口径不一致会让比例失去意义。

Mismatched scopes make ratios meaningless.

[↑ 88.02](#88-02) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="88-03"></a>

## 88.03　事实粒度 · Fact grain

**本节交付 · Deliverable**　六笔借阅事实表 · loan fact table

[数据粒度 · Data grain](#t88-02) · [维度建模 · Dimensional modeling](#38-03) · [事实表 · Fact table](#x38-3a) · [维度表 · Dimension table](#x38-3b) · [唯一键 · Unique key](#o18-22) · [复合键 · Composite key](#o18-118)

<a id="t88-02"></a>

### 数据粒度 · Data grain

[88.03　事实粒度 · Fact grain](project-88.md#s03)　·　`T88.02`

说明一行代表的最小业务单位。<br>
Define the unit represented by a row.

![数据粒度 · Data grain](figures/px-88-02.png)

一人 → 两次 → 两行 · 1 user → 2 loans → 2 rows

**初阶 · Beginner**　建立可追溯的借阅运营看板。用“一人 → 两次 → 两行”演示数据粒度，让我指出在哪一步可以看出效果。

Build a traceable lending dashboard. Show data grain with “1 user → 2 loans → 2 rows”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对事实粒度，把“一人 → 两次 → 两行”换成[我的材料]里的例子。保留数据粒度的关键关系，做出六笔借阅事实表并标一处可能失败的地方。

For fact grain, adapt “1 user → 2 loans → 2 rows” to [my material]. Show how data grain works in the new case. Produce this evidence — loan fact table. Mark one possible failure.

**高阶 · Advanced**　作为分析工程师，审查[我的六笔借阅事实表]中的数据粒度。已知“数行与数人回答不同问题”。把同一人两次借阅按人和按笔分别统计。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an analytics engineer, review data grain in [my loan fact table]. Use this criterion — Rows and people answer different questions. Count a repeat borrower by person and by loan. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　数行与数人回答不同问题。

Rows and people answer different questions.

[↑ 88.03](#88-03) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="38-03"></a>

### 维度建模 · Dimensional modeling

[88.03　事实粒度 · Fact grain](project-88.md#s03)　·　`38.03`

面向查询的星型或雪花式数据组织方式。<br>
Star or snowflake schema design for query workloads.

![维度建模 · Dimensional modeling](figures/38-03.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“事实粒度”这一步，用一个小例子说明维度建模。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show dimensional modeling in a small example for fact grain. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出六笔借阅事实表，标出维度建模的依据。原练习是“把事实表和维度表按业务过程分层建好”。写出迁移到事实粒度时必须改动的一个假设。

Use [my inputs] to produce this evidence — loan fact table. Mark an example of dimensional modeling. Compare with the reference exercise “Build fact and dimension tables by business process”. Which assumption changes for fact grain?

**高阶 · Advanced**　请以分析工程师的视角审查[我的六笔借阅事实表]。按“面向查询的星型或雪花式数据组织方式”判断维度建模是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my loan fact table] for dimensional modeling. Apply this definition — Star or snowflake schema design for query workloads. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直接查原始日志会让聚合慢且口径难维护。

Querying raw logs makes aggregation slow and hard to maintain.

[↑ 88.03](#88-03) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="x38-3a"></a>

### 事实表 · Fact table

[88.03　事实粒度 · Fact grain](project-88.md#s03)　·　`x38-3a`

存可汇总的业务度量记录。<br>
Table holding measurable business outcomes.

![事实表 · Fact table](figures/x38-3a.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。以事实粒度为例，用两句话对比“事实表 / 维度表”。哪一处体现事实表？

Build a traceable lending dashboard. Contrast “Fact table / Dimension table” in fact grain in two sentences. Point to fact table.

**中阶 · Intermediate**　为事实粒度做一份六笔借阅事实表。把[我的材料]按“事实表 / 维度表”分列，标出需要同时考虑两者的地方。

Produce this evidence for fact grain — loan fact table. Sort [my material] under “Fact table / Dimension table”. Flag a decision that needs both.

**高阶 · Advanced**　作为分析工程师复核[我的六笔借阅事实表]。如果把“事实表 / 维度表”混用，哪项判断会变？用一个边界例、一项可观察证据解释事实表的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my loan fact table]. Which decision changes if “Fact table / Dimension table” are confused? Give a borderline case, an observable test for fact table and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　事实表 / 维度表。先核对连接键和每行含义，避免汇总重复。

Fact table / Dimension table. Checking keys and row meaning helps prevent duplicated aggregates.

[↑ 88.03](#88-03) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="x38-3b"></a>

### 维度表 · Dimension table

[88.03　事实粒度 · Fact grain](project-88.md#s03)　·　`x38-3b`

存描述性属性供筛选分组。<br>
Table holding descriptive attributes used for filtering.

![维度表 · Dimension table](figures/x38-3b.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。以事实粒度为例，用两句话对比“维度表 / 事实表”。哪一处体现维度表？

Build a traceable lending dashboard. Contrast “Dimension table / Fact table” in fact grain in two sentences. Point to dimension table.

**中阶 · Intermediate**　为事实粒度做一份六笔借阅事实表。把[我的材料]按“维度表 / 事实表”分列，标出需要同时考虑两者的地方。

Produce this evidence for fact grain — loan fact table. Sort [my material] under “Dimension table / Fact table”. Flag a decision that needs both.

**高阶 · Advanced**　作为分析工程师复核[我的六笔借阅事实表]。如果把“维度表 / 事实表”混用，哪项判断会变？用一个边界例、一项可观察证据解释维度表的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my loan fact table]. Which decision changes if “Dimension table / Fact table” are confused? Give a borderline case, an observable test for dimension table and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　维度表 / 事实表。先核对连接键和每行含义，避免汇总重复。

Dimension table / Fact table. Checking keys and row meaning helps prevent duplicated aggregates.

[↑ 88.03](#88-03) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-22"></a>

### 唯一键 · Unique key

[88.03　事实粒度 · Fact grain](project-88.md#s03)　·　`o18.22`

能唯一区分记录的字段或字段组合。<br>
A field or combination identifying a record uniquely.

![唯一键 · Unique key](../06-编程与数据/18-表格分析/figures/18-22.png)

图例练习 · Illustration exercise<br>
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。选择汇总表的键。 验证组别与难度组合能否唯一标记四行。<br>
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Choose a summary key. Test whether group and difficulty together distinguish all four rows.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“事实粒度”这一步，用一个小例子说明唯一键。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show unique key in a small example for fact grain. Name a clue I can find in the result.

**中阶 · Intermediate**　把“能唯一区分记录的字段或字段组合”用在[我的六笔借阅事实表]里。给出运用唯一键之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my loan fact table] — A field or combination identifying a record uniquely. Show before and after versions for unique key. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的六笔借阅事实表]。按“能唯一区分记录的字段或字段组合”判断唯一键是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my loan fact table] for unique key. Apply this definition — A field or combination identifying a record uniquely. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 只按组别会混在一起计算不同难度。

In the illustrated case — Group alone merges difficulty levels.

[↑ 88.03](#88-03) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-118"></a>

### 复合键 · Composite key

[88.03　事实粒度 · Fact grain](project-88.md#s03)　·　`o18.118`

多个字段联合识别。<br>
Combined identifying fields.

![复合键 · Composite key](../06-编程与数据/18-表格分析/figures/18-118.png)

图例练习 · Illustration exercise<br>
订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。围绕「复合键」， 索取稳定附加字段。展示关键一步和预期结果。<br>
Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Composite key”. Request a stable discriminator. Show the key step and its result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“事实粒度”这一步，用一个小例子说明复合键。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show composite key in a small example for fact grain. Name a clue I can find in the result.

**中阶 · Intermediate**　把“多个字段联合识别”用在[我的六笔借阅事实表]里。给出运用复合键之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my loan fact table] — Combined identifying fields. Show before and after versions for composite key. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的六笔借阅事实表]。按“多个字段联合识别”判断复合键是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my loan fact table] for composite key. Apply this definition — Combined identifying fields. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 姓名单独不足。

In the illustrated case — Name alone fails.

[↑ 88.03](#88-03) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="88-04"></a>

## 88.04　采集与埋点 · Instrumentation

**本节交付 · Deliverable**　事件样本 · event sample

[事件埋点 · Event tracking](#38-02) · [埋点方案 · Tracking plan](#x38-2a) · [埋点实现 · Instrumentation implementation](#x38-2b) · [连接器 · Connector](#11-01)

<a id="38-02"></a>

### 事件埋点 · Event tracking

[88.04　采集与埋点 · Instrumentation](project-88.md#s04)　·　`38.02`

记录用户行为的数据采集点设计。<br>
Design of data capture points for user behavior.

![事件埋点 · Event tracking](figures/38-02.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“采集与埋点”这一步，用一个小例子说明事件埋点。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show event tracking in a small example for instrumentation. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出事件样本，标出事件埋点的依据。原练习是“为关键转化动作定义事件名、参数和触发时机”。写出迁移到采集与埋点时必须改动的一个假设。

Use [my inputs] to produce this evidence — event sample. Mark an example of event tracking. Compare with the reference exercise “Define event names, parameters, and trigger timing for key actions”. Which assumption changes for instrumentation?

**高阶 · Advanced**　请以分析工程师的视角审查[我的事件样本]。按“记录用户行为的数据采集点设计”判断事件埋点是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my event sample] for event tracking. Apply this definition — Design of data capture points for user behavior. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　漏埋或错埋会让后续分析缺少必要字段。

Missing or wrong events leave later analysis without needed fields.

[↑ 88.04](#88-04) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="x38-2a"></a>

### 埋点方案 · Tracking plan

[88.04　采集与埋点 · Instrumentation](project-88.md#s04)　·　`x38-2a`

事前约定要采集哪些事件及属性。<br>
Predefined specification of events and properties to collect.

![埋点方案 · Tracking plan](figures/x38-2a.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。以采集与埋点为例，用两句话对比“埋点方案 / 埋点实现”。哪一处体现埋点方案？

Build a traceable lending dashboard. Contrast “Tracking plan / Instrumentation implementation” in instrumentation in two sentences. Point to tracking plan.

**中阶 · Intermediate**　为采集与埋点做一份事件样本。把[我的材料]按“埋点方案 / 埋点实现”分列，标出需要同时考虑两者的地方。

Produce this evidence for instrumentation — event sample. Sort [my material] under “Tracking plan / Instrumentation implementation”. Flag a decision that needs both.

**高阶 · Advanced**　作为分析工程师复核[我的事件样本]。如果把“埋点方案 / 埋点实现”混用，哪项判断会变？用一个边界例、一项可观察证据解释埋点方案的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my event sample]. Which decision changes if “Tracking plan / Instrumentation implementation” are confused? Give a borderline case, an observable test for tracking plan and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　埋点方案 / 埋点实现。计划中的字段可能没有被正确记录。

Tracking plan / Instrumentation implementation. Planned fields can be missing in recorded events.

[↑ 88.04](#88-04) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="x38-2b"></a>

### 埋点实现 · Instrumentation implementation

[88.04　采集与埋点 · Instrumentation](project-88.md#s04)　·　`x38-2b`

在代码或工具中实际写入采集逻辑。<br>
Actual coding or configuration that emits the events.

![埋点实现 · Instrumentation implementation](figures/x38-2b.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。以采集与埋点为例，用两句话对比“埋点实现 / 埋点方案”。哪一处体现埋点实现？

Build a traceable lending dashboard. Contrast “Instrumentation implementation / Tracking plan” in instrumentation in two sentences. Point to instrumentation implementation.

**中阶 · Intermediate**　为采集与埋点做一份事件样本。把[我的材料]按“埋点实现 / 埋点方案”分列，标出需要同时考虑两者的地方。

Produce this evidence for instrumentation — event sample. Sort [my material] under “Instrumentation implementation / Tracking plan”. Flag a decision that needs both.

**高阶 · Advanced**　作为分析工程师复核[我的事件样本]。如果把“埋点实现 / 埋点方案”混用，哪项判断会变？用一个边界例、一项可观察证据解释埋点实现的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my event sample]. Which decision changes if “Instrumentation implementation / Tracking plan” are confused? Give a borderline case, an observable test for instrumentation implementation and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　埋点实现 / 埋点方案。计划中的字段可能没有被正确记录。

Instrumentation implementation / Tracking plan. Planned fields can be missing in recorded events.

[↑ 88.04](#88-04) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-01"></a>

### 连接器 · Connector

[88.04　采集与埋点 · Instrumentation](project-88.md#s04)　·　`11.01`

把两个软件接口对接起来的中间件。<br>
The middleware that links two software APIs.

![连接器 · Connector](figures/11-01.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“采集与埋点”这一步，用一个小例子说明连接器。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show connector in a small example for instrumentation. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出事件样本，标出连接器的依据。原练习是“在流程平台里添加 CRM 与邮件的连接器”。写出迁移到采集与埋点时必须改动的一个假设。

Use [my inputs] to produce this evidence — event sample. Mark an example of connector. Compare with the reference exercise “Add a connector between the CRM and email in the workflow platform”. Which assumption changes for instrumentation?

**高阶 · Advanced**　请以分析工程师的视角审查[我的事件样本]。按“把两个软件接口对接起来的中间件”判断连接器是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my event sample] for connector. Apply this definition — The middleware that links two software APIs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　预先核对对接字段和授权范围，可以减少录入错误与多余访问。明确唯一标识、重试和人工复核条件。重复运行不能产生重复记录。

Checking field mappings and permissions reduces entry errors and unnecessary access. Define a unique key, retry behavior and review conditions to prevent duplicate rows.

[↑ 88.04](#88-04) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="88-05"></a>

## 88.05　更新与历史 · Refresh and history

**本节交付 · Deliverable**　最近刷新记录 · refresh log

[数据新鲜度 · Data freshness](#t88-04) · [数据断流 · Data outage](#38-04) · [刷新频率 · Refresh cadence](#38-06) · [拉链表 · Type 2 slowly changing dimension](#x38-4a) · [快照表 · Snapshot table](#x38-4b)

<a id="t88-04"></a>

### 数据新鲜度 · Data freshness

[88.05　更新与历史 · Refresh and history](project-88.md#s05)　·　`T88.04`

记录可用数据离观察时间有多久。<br>
Measure the age of available data.

![数据新鲜度 · Data freshness](figures/px-88-04.png)

更新 → 查看 → 差值 · 08:00 → 10:00 → 2 h

**初阶 · Beginner**　建立可追溯的借阅运营看板。用“更新 → 查看 → 差值”演示数据新鲜度，让我指出在哪一步可以看出效果。

Build a traceable lending dashboard. Show data freshness with “08:00 → 10:00 → 2 h”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对更新与历史，把“更新 → 查看 → 差值”换成[我的材料]里的例子。保留数据新鲜度的关键关系，做出最近刷新记录并标一处可能失败的地方。

For refresh and history, adapt “08:00 → 10:00 → 2 h” to [my material]. Show how data freshness works in the new case. Produce this evidence — refresh log. Mark one possible failure.

**高阶 · Advanced**　作为分析工程师，审查[我的最近刷新记录]中的数据新鲜度。已知“页面刚打开不代表数据刚更新”。上游断流时同时显示最后更新时间和未知值。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an analytics engineer, review data freshness in [my refresh log]. Use this criterion — A new page load may still show old data. Show the last update and unknown values during a feed outage. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　页面刚打开不代表数据刚更新。

A new page load may still show old data.

[↑ 88.05](#88-05) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="38-04"></a>

### 数据断流 · Data outage

[88.05　更新与历史 · Refresh and history](project-88.md#s05)　·　`38.04`

上游停止向下游发送数据的故障状态。<br>
A state where upstream stops sending data downstream.

![数据断流 · Data outage](figures/38-04.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“更新与历史”这一步，用一个小例子说明数据断流。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show data outage in a small example for refresh and history. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出最近刷新记录，标出数据断流的依据。原练习是“监控每个管道的最后到达时间和行数波动”。写出迁移到更新与历史时必须改动的一个假设。

Use [my inputs] to produce this evidence — refresh log. Mark an example of data outage. Compare with the reference exercise “Monitor last arrival time and row count drift per pipeline”. Which assumption changes for refresh and history?

**高阶 · Advanced**　请以分析工程师的视角审查[我的最近刷新记录]。按“上游停止向下游发送数据的故障状态”判断数据断流是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my refresh log] for data outage. Apply this definition — A state where upstream stops sending data downstream. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　断流未被发现会让看板显示陈旧但看似正常的数。

Undetected outages show stale but seemingly normal dashboard values.

[↑ 88.05](#88-05) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="38-06"></a>

### 刷新频率 · Refresh cadence

[88.05　更新与历史 · Refresh and history](project-88.md#s05)　·　`38.06`

看板数据更新的周期设定。<br>
The scheduled interval for dashboard data updates.

![刷新频率 · Refresh cadence](figures/38-06.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“更新与历史”这一步，用一个小例子说明刷新频率。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show refresh cadence in a small example for refresh and history. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出最近刷新记录，标出刷新频率的依据。原练习是“根据决策时效选择实时、小时级或日更”。写出迁移到更新与历史时必须改动的一个假设。

Use [my inputs] to produce this evidence — refresh log. Mark an example of refresh cadence. Compare with the reference exercise “Choose real-time, hourly, or daily refresh based on decision needs”. Which assumption changes for refresh and history?

**高阶 · Advanced**　请以分析工程师的视角审查[我的最近刷新记录]。按“看板数据更新的周期设定”判断刷新频率是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my refresh log] for refresh cadence. Apply this definition — The scheduled interval for dashboard data updates. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　更新太慢会错过干预窗口，太快则成本高。

Too slow misses intervention windows, too fast raises cost.

[↑ 88.05](#88-05) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="x38-4a"></a>

### 拉链表 · Type 2 slowly changing dimension

[88.05　更新与历史 · Refresh and history](project-88.md#s05)　·　`x38-4a`

保留历史版本并标注有效区间。<br>
Stores historical versions with effective date ranges.

![拉链表 · Type 2 slowly changing dimension](figures/x38-4a.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。以更新与历史为例，用两句话对比“拉链表 / 快照表”。哪一处体现拉链表？

Build a traceable lending dashboard. Contrast “Type 2 slowly changing dimension / Snapshot table” in refresh and history in two sentences. Point to type 2 slowly changing dimension.

**中阶 · Intermediate**　为更新与历史做一份最近刷新记录。把[我的材料]按“拉链表 / 快照表”分列，标出需要同时考虑两者的地方。

Produce this evidence for refresh and history — refresh log. Sort [my material] under “Type 2 slowly changing dimension / Snapshot table”. Flag a decision that needs both.

**高阶 · Advanced**　作为分析工程师复核[我的最近刷新记录]。如果把“拉链表 / 快照表”混用，哪项判断会变？用一个边界例、一项可观察证据解释拉链表的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my refresh log]. Which decision changes if “Type 2 slowly changing dimension / Snapshot table” are confused? Give a borderline case, an observable test for type 2 slowly changing dimension and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　拉链表 / 快照表。要查某天适用哪个版本，需先确认表保留的时间精度。

Type 2 slowly changing dimension / Snapshot table. A lookup for one day depends on the granularity of history retained.

[↑ 88.05](#88-05) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="x38-4b"></a>

### 快照表 · Snapshot table

[88.05　更新与历史 · Refresh and history](project-88.md#s05)　·　`x38-4b`

每个周期完整复制当前状态。<br>
Full copy of current state captured each period.

![快照表 · Snapshot table](figures/x38-4b.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。以更新与历史为例，用两句话对比“快照表 / 拉链表”。哪一处体现快照表？

Build a traceable lending dashboard. Contrast “Snapshot table / Type 2 slowly changing dimension” in refresh and history in two sentences. Point to snapshot table.

**中阶 · Intermediate**　为更新与历史做一份最近刷新记录。把[我的材料]按“快照表 / 拉链表”分列，标出需要同时考虑两者的地方。

Produce this evidence for refresh and history — refresh log. Sort [my material] under “Snapshot table / Type 2 slowly changing dimension”. Flag a decision that needs both.

**高阶 · Advanced**　作为分析工程师复核[我的最近刷新记录]。如果把“快照表 / 拉链表”混用，哪项判断会变？用一个边界例、一项可观察证据解释快照表的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my refresh log]. Which decision changes if “Snapshot table / Type 2 slowly changing dimension” are confused? Give a borderline case, an observable test for snapshot table and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　快照表 / 拉链表。要查某天适用哪个版本，需先确认表保留的时间精度。

Snapshot table / Type 2 slowly changing dimension. A lookup for one day depends on the granularity of history retained.

[↑ 88.05](#88-05) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="88-06"></a>

## 88.06　缺失和异常 · Data quality

**本节交付 · Deliverable**　空白和零对比 · blank vs zero

[缺失模式 · Missingness pattern](#38-05) · [脏数据标记 · Dirty flag](#06-15) · [零分母 · Zero denominator](#o18-6) · [非空计数 · COUNTA](#o18-36) · [空白计数 · COUNTBLANK](#o18-37) · [缺失值填补 · Imputation](#o18-120)

<a id="38-05"></a>

### 缺失模式 · Missingness pattern

[88.06　缺失和异常 · Data quality](project-88.md#s06)　·　`38.05`

数据中缺失值出现的系统性规律。<br>
Systematic patterns behind missing values.

![缺失模式 · Missingness pattern](figures/38-05.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“缺失和异常”这一步，用一个小例子说明缺失模式。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show missingness pattern in a small example for data quality. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出空白和零对比，标出缺失模式的依据。原练习是“比较不同来源、时间段和人群的缺失比例并标记差异”。写出迁移到缺失和异常时必须改动的一个假设。

Use [my inputs] to produce this evidence — blank vs zero. Mark an example of missingness pattern. Compare with the reference exercise “Compare missing rates by source, period and group”. Which assumption changes for data quality?

**高阶 · Advanced**　请以分析工程师的视角审查[我的空白和零对比]。按“数据中缺失值出现的系统性规律”判断缺失模式是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my blank vs zero] for missingness pattern. Apply this definition — Systematic patterns behind missing values. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　观测到的差异能提供线索，单看现有记录未必能判定缺失机制。

Observed differences are clues, but the records may not identify the missingness mechanism.

[↑ 88.06](#88-06) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-15"></a>

### 脏数据标记 · Dirty flag

[88.06　缺失和异常 · Data quality](project-88.md#s06)　·　`06.15`

标识某行存在异常需人工复核的字段。<br>
Field marking a row as anomalous for manual review.

![脏数据标记 · Dirty flag](figures/06-15.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“缺失和异常”这一步，用一个小例子说明脏数据标记。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show dirty flag in a small example for data quality. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出空白和零对比，标出脏数据标记的依据。原练习是“按列定义有效范围，保留原值，把超出范围的记录单列复核”。写出迁移到缺失和异常时必须改动的一个假设。

Use [my inputs] to produce this evidence — blank vs zero. Mark an example of dirty flag. Compare with the reference exercise “Define a valid range per field and preserve original values while flagging exceptions”. Which assumption changes for data quality?

**高阶 · Advanced**　请以分析工程师的视角审查[我的空白和零对比]。按“标识某行存在异常需人工复核的字段”判断脏数据标记是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my blank vs zero] for dirty flag. Apply this definition — Field marking a row as anomalous for manual review. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直接删除异常行丢失了可追溯的证据。

Deleting anomalies loses traceable evidence.

[↑ 88.06](#88-06) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-6"></a>

### 零分母 · Zero denominator

[88.06　缺失和异常 · Data quality](project-88.md#s06)　·　`o18.6`

分母为零时比率没有定义。<br>
A ratio is undefined when its denominator is zero.

![零分母 · Zero denominator](../06-编程与数据/18-表格分析/figures/18-06.png)

图例练习 · Illustration exercise<br>
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 写送达为零时的处理。区分无样本和有送达无报名。<br>
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Handle zero deliveries. Separate no exposure from no response.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“缺失和异常”这一步，用一个小例子说明零分母。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show zero denominator in a small example for data quality. Name a clue I can find in the result.

**中阶 · Intermediate**　把“分母为零时比率没有定义”用在[我的空白和零对比]里。给出运用零分母之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my blank vs zero] — A ratio is undefined when its denominator is zero. Show before and after versions for zero denominator. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的空白和零对比]。按“分母为零时比率没有定义”判断零分母是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my blank vs zero] for zero denominator. Apply this definition — A ratio is undefined when its denominator is zero. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 零除无法估计比例。不同渠道可能触达同一人。

In the illustrated case — Division by zero cannot yield a rate. Channels may reach the same person.

[↑ 88.06](#88-06) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-36"></a>

### 非空计数 · COUNTA

[88.06　缺失和异常 · Data quality](project-88.md#s06)　·　`o18.36`

统计不为空的值。<br>
Count nonempty values.

![非空计数 · COUNTA](../06-编程与数据/18-表格分析/figures/18-36.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 COUNTA 完成任务。比较B列清空前后， 标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use COUNTA. Compare B before clearing. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“缺失和异常”这一步，用一个小例子说明非空计数。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show COUNTA in a small example for data quality. Name a clue I can find in the result.

**中阶 · Intermediate**　把“统计不为空的值”用在[我的空白和零对比]里。给出运用非空计数之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my blank vs zero] — Count nonempty values. Show before and after versions for COUNTA. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的空白和零对比]。按“统计不为空的值”判断非空计数是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my blank vs zero] for COUNTA. Apply this definition — Count nonempty values. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 空串公式也会计入。

In the illustrated case — Empty-string formulas count.

[↑ 88.06](#88-06) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-37"></a>

### 空白计数 · COUNTBLANK

[88.06　缺失和异常 · Data quality](project-88.md#s06)　·　`o18.37`

计空格子及空串结果。<br>
Count blanks and empty-string results.

![空白计数 · COUNTBLANK](../06-编程与数据/18-表格分析/figures/18-37.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 COUNTBLANK 完成任务。查B缺口， 标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use COUNTBLANK. Check B gaps. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“缺失和异常”这一步，用一个小例子说明空白计数。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show COUNTBLANK in a small example for data quality. Name a clue I can find in the result.

**中阶 · Intermediate**　把“计空格子及空串结果”用在[我的空白和零对比]里。给出运用空白计数之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my blank vs zero] — Count blanks and empty-string results. Show before and after versions for COUNTBLANK. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的空白和零对比]。按“计空格子及空串结果”判断空白计数是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my blank vs zero] for COUNTBLANK. Apply this definition — Count blanks and empty-string results. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 区别零和缺失。

In the illustrated case — Distinguishes zero from missing.

[↑ 88.06](#88-06) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-120"></a>

### 缺失值填补 · Imputation

[88.06　缺失和异常 · Data quality](project-88.md#s06)　·　`o18.120`

用估计值补空缺。<br>
Replacing missing values with estimates.

![缺失值填补 · Imputation](../06-编程与数据/18-表格分析/figures/18-120.png)

图例练习 · Illustration exercise<br>
订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 围绕「缺失值填补」，说明身份字段为何不猜。展示关键一步和预期结果。<br>
Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Imputation”. Explain why IDs stay unknown. Show the key step and its result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“缺失和异常”这一步，用一个小例子说明缺失值填补。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show imputation in a small example for data quality. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用估计值补空缺”用在[我的空白和零对比]里。给出运用缺失值填补之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my blank vs zero] — Replacing missing values with estimates. Show before and after versions for imputation. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的空白和零对比]。按“用估计值补空缺”判断缺失值填补是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my blank vs zero] for imputation. Apply this definition — Replacing missing values with estimates. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 猜测将错误关联。

In the illustrated case — Guesses can mislink records.

[↑ 88.06](#88-06) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="88-07"></a>

## 88.07　关联与重复 · Join multiplicity

**本节交付 · Deliverable**　关联前后行数 · join counts

[外键约束 · Foreign key constraint](#06-08) · [关联基数 · Join cardinality](#06-09) · [内连接 · Inner join](#o18-112) · [左连接 · Left join](#o18-113) · [全外连接 · Full outer join](#o18-114) · [反连接 · Anti join](#o18-115) · [一对多 · One-to-many](#o18-116) · [多对多 · Many-to-many](#o18-117)

<a id="06-08"></a>

### 外键约束 · Foreign key constraint

[88.07　关联与重复 · Join multiplicity](project-88.md#s07)　·　`06.08`

强制子表引用值必须存在于父表。<br>
Enforcing child table references exist in parent table.

![外键约束 · Foreign key constraint](figures/06-08.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“关联与重复”这一步，用一个小例子说明外键约束。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show foreign key constraint in a small example for join multiplicity. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出关联前后行数，标出外键约束的依据。原练习是“用订单和顾客的示例核对引用关系，列出找不到父记录的行，勿修改数据”。写出迁移到关联与重复时必须改动的一个假设。

Use [my inputs] to produce this evidence — join counts. Mark an example of foreign key constraint. Compare with the reference exercise “Use a sample of orders and customers to find missing parent rows without changing data”. Which assumption changes for join multiplicity?

**高阶 · Advanced**　请以分析工程师的视角审查[我的关联前后行数]。按“强制子表引用值必须存在于父表”判断外键约束是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my join counts] for foreign key constraint. Apply this definition — Enforcing child table references exist in parent table. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　迁移时漏掉父记录会使订单失去可追溯的归属。

A missing parent record can make orders impossible to trace.

[↑ 88.07](#88-07) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-09"></a>

### 关联基数 · Join cardinality

[88.07　关联与重复 · Join multiplicity](project-88.md#s07)　·　`06.09`

连接键在两侧各自对应多少行。<br>
The number of rows matching a key on each side of a join.

![关联基数 · Join cardinality](figures/06-09.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“关联与重复”这一步，用一个小例子说明关联基数。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show join cardinality in a small example for join multiplicity. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出关联前后行数，标出关联基数的依据。原练习是“用一笔订单两件商品演示连表，比较连表前后订单总金额”。写出迁移到关联与重复时必须改动的一个假设。

Use [my inputs] to produce this evidence — join counts. Mark an example of join cardinality. Compare with the reference exercise “Join one order to two line items and compare the order total before and after”. Which assumption changes for join multiplicity?

**高阶 · Advanced**　请以分析工程师的视角审查[我的关联前后行数]。按“连接键在两侧各自对应多少行”判断关联基数是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my join counts] for join cardinality. Apply this definition — The number of rows matching a key on each side of a join. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　若两行都保留了整单金额，直接相加会把同一笔销售算两次。先确定每行代表什么，再查一对多匹配。用几行样本验证汇总前后的金额。

Summing an order total repeated on two item rows counts the same sale twice. Define row grain and check one-to-many matches. Reconcile a small sample before and after the join.

[↑ 88.07](#88-07) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-112"></a>

### 内连接 · Inner join

[88.07　关联与重复 · Join multiplicity](project-88.md#s07)　·　`o18.112`

仅保留匹配组合。<br>
Matching pairs only.

![内连接 · Inner join](../06-编程与数据/18-表格分析/figures/18-112.png)

图例练习 · Illustration exercise<br>
订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。围绕「内连接」， 算甲配对行数。展示关键一步和预期结果。<br>
Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Inner join”. Count A pairs. Show the key step and its result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“关联与重复”这一步，用一个小例子说明内连接。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show inner join in a small example for join multiplicity. Name a clue I can find in the result.

**中阶 · Intermediate**　把“仅保留匹配组合”用在[我的关联前后行数]里。给出运用内连接之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my join counts] — Matching pairs only. Show before and after versions for inner join. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的关联前后行数]。按“仅保留匹配组合”判断内连接是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my join counts] for inner join. Apply this definition — Matching pairs only. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 重复键会相乘。

In the illustrated case — Repeated keys multiply.

[↑ 88.07](#88-07) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-113"></a>

### 左连接 · Left join

[88.07　关联与重复 · Join multiplicity](project-88.md#s07)　·　`o18.113`

保留左表所有记录。<br>
Retain every left row.

![左连接 · Left join](../06-编程与数据/18-表格分析/figures/18-113.png)

图例练习 · Illustration exercise<br>
订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。围绕「左连接」， 订单作左表。展示关键一步和预期结果。<br>
Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Left join”. Keep all orders. Show the key step and its result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“关联与重复”这一步，用一个小例子说明左连接。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show left join in a small example for join multiplicity. Name a clue I can find in the result.

**中阶 · Intermediate**　把“保留左表所有记录”用在[我的关联前后行数]里。给出运用左连接之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my join counts] — Retain every left row. Show before and after versions for left join. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的关联前后行数]。按“保留左表所有记录”判断左连接是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my join counts] for left join. Apply this definition — Retain every left row. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 乙没有匹配仍需保留。

In the illustrated case — B has no match.

[↑ 88.07](#88-07) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-114"></a>

### 全外连接 · Full outer join

[88.07　关联与重复 · Join multiplicity](project-88.md#s07)　·　`o18.114`

两侧未匹配项都保留。<br>
Also retain unmatched rows on both sides.

![全外连接 · Full outer join](../06-编程与数据/18-表格分析/figures/18-114.png)

图例练习 · Illustration exercise<br>
订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 围绕「全外连接」，找出乙与丙。展示关键一步和预期结果。<br>
Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Full outer join”. Identify B and C. Show the key step and its result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“关联与重复”这一步，用一个小例子说明全外连接。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show full outer join in a small example for join multiplicity. Name a clue I can find in the result.

**中阶 · Intermediate**　把“两侧未匹配项都保留”用在[我的关联前后行数]里。给出运用全外连接之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my join counts] — Also retain unmatched rows on both sides. Show before and after versions for full outer join. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的关联前后行数]。按“两侧未匹配项都保留”判断全外连接是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my join counts] for full outer join. Apply this definition — Also retain unmatched rows on both sides. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 两边都需对账。

In the illustrated case — Both sides need review.

[↑ 88.07](#88-07) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-115"></a>

### 反连接 · Anti join

[88.07　关联与重复 · Join multiplicity](project-88.md#s07)　·　`o18.115`

仅留没有匹配的记录。<br>
Keep unmatched rows only.

![反连接 · Anti join](../06-编程与数据/18-表格分析/figures/18-115.png)

图例练习 · Illustration exercise<br>
订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。围绕「反连接」， 找缺顾客的订单。展示关键一步和预期结果。<br>
Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Anti join”. Find unmatched orders. Show the key step and its result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“关联与重复”这一步，用一个小例子说明反连接。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show anti join in a small example for join multiplicity. Name a clue I can find in the result.

**中阶 · Intermediate**　把“仅留没有匹配的记录”用在[我的关联前后行数]里。给出运用反连接之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my join counts] — Keep unmatched rows only. Show before and after versions for anti join. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的关联前后行数]。按“仅留没有匹配的记录”判断反连接是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my join counts] for anti join. Apply this definition — Keep unmatched rows only. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 隔离异常。

In the illustrated case — Isolates exceptions.

[↑ 88.07](#88-07) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-116"></a>

### 一对多 · One-to-many

[88.07　关联与重复 · Join multiplicity](project-88.md#s07)　·　`o18.116`

一个键对应多条明细。<br>
One key links to several rows.

![一对多 · One-to-many](../06-编程与数据/18-表格分析/figures/18-116.png)

图例练习 · Illustration exercise<br>
订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。围绕「一对多」， 先核实甲身份。展示关键一步和预期结果。<br>
Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “One-to-many”. Verify A identity first. Show the key step and its result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“关联与重复”这一步，用一个小例子说明一对多。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show one-to-many in a small example for join multiplicity. Name a clue I can find in the result.

**中阶 · Intermediate**　把“一个键对应多条明细”用在[我的关联前后行数]里。给出运用一对多之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my join counts] — One key links to several rows. Show before and after versions for one-to-many. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的关联前后行数]。按“一个键对应多条明细”判断一对多是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my join counts] for one-to-many. Apply this definition — One key links to several rows. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 同名未必同人。

In the illustrated case — Names need not be unique.

[↑ 88.07](#88-07) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-117"></a>

### 多对多 · Many-to-many

[88.07　关联与重复 · Join multiplicity](project-88.md#s07)　·　`o18.117`

两边同键均重复。<br>
Matches repeated on both sides.

![多对多 · Many-to-many](../06-编程与数据/18-表格分析/figures/18-117.png)

图例练习 · Illustration exercise<br>
订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。围绕「多对多」， 解释甲变四行。展示关键一步和预期结果。<br>
Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Many-to-many”. Explain four A rows. Show the key step and its result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“关联与重复”这一步，用一个小例子说明多对多。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show many-to-many in a small example for join multiplicity. Name a clue I can find in the result.

**中阶 · Intermediate**　把“两边同键均重复”用在[我的关联前后行数]里。给出运用多对多之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my join counts] — Matches repeated on both sides. Show before and after versions for many-to-many. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的关联前后行数]。按“两边同键均重复”判断多对多是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my join counts] for many-to-many. Apply this definition — Matches repeated on both sides. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 汇总可能翻倍。

In the illustrated case — Totals may inflate.

[↑ 88.07](#88-07) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="88-08"></a>

## 88.08　整形和透视 · Reshaping

**本节交付 · Deliverable**　周度宽长表 · weekly tables

[透视表 · Pivot table](#o18-31) · [长表 · Long format](#o18-32) · [分类汇总 · SUBTOTAL](#o18-58) · [纵向堆叠 · VSTACK](#o18-71) · [横向堆叠 · HSTACK](#o18-72) · [宽表 · Wide format](#o18-122) · [逆透视 · Unpivot](#o18-123)

<a id="o18-31"></a>

### 透视表 · Pivot table

[88.08　整形和透视 · Reshaping](project-88.md#s08)　·　`o18.31`

按指定字段重排并汇总数据的表。<br>
A table regrouping and aggregating data by chosen fields.

![透视表 · Pivot table](../06-编程与数据/18-表格分析/figures/18-31.png)

图例练习 · Illustration exercise<br>
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。写透视表配置。组别放行、难度放列， 答对和作答分别求和后相除。<br>
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Specify a pivot layout. Put groups in rows and difficulty in columns and divide summed counts.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“整形和透视”这一步，用一个小例子说明透视表。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show pivot table in a small example for reshaping. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按指定字段重排并汇总数据的表”用在[我的周度宽长表]里。给出运用透视表之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my weekly tables] — A table regrouping and aggregating data by chosen fields. Show before and after versions for pivot table. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的周度宽长表]。按“按指定字段重排并汇总数据的表”判断透视表是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my weekly tables] for pivot table. Apply this definition — A table regrouping and aggregating data by chosen fields. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 直接平均明细比例会扭曲小组权重。

In the illustrated case — Averaging row rates can distort subgroup weights.

[↑ 88.08](#88-08) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-32"></a>

### 长表 · Long format

[88.08　整形和透视 · Reshaping](project-88.md#s08)　·　`o18.32`

把同类的不同观测放在多行中的结构。<br>
A layout storing related observations in separate rows.

![长表 · Long format](../06-编程与数据/18-表格分析/figures/18-32.png)

图例练习 · Illustration exercise<br>
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。改写成长表。用组别、难度、答对、 作答四列，一种组合一行。<br>
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Convert to long form. Use group, difficulty, correct and attempts with one row per pair.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“整形和透视”这一步，用一个小例子说明长表。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show long format in a small example for reshaping. Name a clue I can find in the result.

**中阶 · Intermediate**　把“把同类的不同观测放在多行中的结构”用在[我的周度宽长表]里。给出运用长表之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my weekly tables] — A layout storing related observations in separate rows. Show before and after versions for long format. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的周度宽长表]。按“把同类的不同观测放在多行中的结构”判断长表是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my weekly tables] for long format. Apply this definition — A layout storing related observations in separate rows. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 增加新难度时只需添行，计算逻辑可复用。

In the illustrated case — New difficulty levels can use the same calculation on added rows.

[↑ 88.08](#88-08) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-58"></a>

### 分类汇总 · SUBTOTAL

[88.08　整形和透视 · Reshaping](project-88.md#s08)　·　`o18.58`

按指定算法汇总可见记录。<br>
Summarize filtered records.

![分类汇总 · SUBTOTAL](../06-编程与数据/18-表格分析/figures/18-58.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 SUBTOTAL 完成任务。筛C为1后用109求和B， 标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use SUBTOTAL. Filter C to one and total B using 109. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“整形和透视”这一步，用一个小例子说明分类汇总。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show SUBTOTAL in a small example for reshaping. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按指定算法汇总可见记录”用在[我的周度宽长表]里。给出运用分类汇总之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my weekly tables] — Summarize filtered records. Show before and after versions for SUBTOTAL. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的周度宽长表]。按“按指定算法汇总可见记录”判断分类汇总是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my weekly tables] for SUBTOTAL. Apply this definition — Summarize filtered records. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 忽略筛除和手动隐藏行。

In the illustrated case — Excludes filtered and manually hidden rows.

[↑ 88.08](#88-08) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-71"></a>

### 纵向堆叠 · VSTACK

[88.08　整形和透视 · Reshaping](project-88.md#s08)　·　`o18.71`

将区域上下拼接。<br>
Stack arrays vertically.

![纵向堆叠 · VSTACK](../06-编程与数据/18-表格分析/figures/18-71.png)

图例练习 · Illustration exercise<br>
Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 VSTACK 完成任务。合并前后两段，标出引用范围和预期结果。<br>
Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use VSTACK. Stack the two halves. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“整形和透视”这一步，用一个小例子说明纵向堆叠。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show VSTACK in a small example for reshaping. Name a clue I can find in the result.

**中阶 · Intermediate**　把“将区域上下拼接”用在[我的周度宽长表]里。给出运用纵向堆叠之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my weekly tables] — Stack arrays vertically. Show before and after versions for VSTACK. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的周度宽长表]。按“将区域上下拼接”判断纵向堆叠是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my weekly tables] for VSTACK. Apply this definition — Stack arrays vertically. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 列次序必须一致。

In the illustrated case — Columns must align.

[↑ 88.08](#88-08) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-72"></a>

### 横向堆叠 · HSTACK

[88.08　整形和透视 · Reshaping](project-88.md#s08)　·　`o18.72`

将区域并排拼接。<br>
Join arrays side by side.

![横向堆叠 · HSTACK](../06-编程与数据/18-表格分析/figures/18-72.png)

图例练习 · Illustration exercise<br>
Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 HSTACK 完成任务。拼回编号颜色，标出引用范围和预期结果。<br>
Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use HSTACK. Recombine ID and color. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“整形和透视”这一步，用一个小例子说明横向堆叠。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show HSTACK in a small example for reshaping. Name a clue I can find in the result.

**中阶 · Intermediate**　把“将区域并排拼接”用在[我的周度宽长表]里。给出运用横向堆叠之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my weekly tables] — Join arrays side by side. Show before and after versions for HSTACK. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的周度宽长表]。按“将区域并排拼接”判断横向堆叠是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my weekly tables] for HSTACK. Apply this definition — Join arrays side by side. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 按位置而非键连接。

In the illustrated case — Joins by position.

[↑ 88.08](#88-08) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-122"></a>

### 宽表 · Wide format

[88.08　整形和透视 · Reshaping](project-88.md#s08)　·　`o18.122`

把相关观测分放多列。<br>
Related measurements in separate columns.

![宽表 · Wide format](../06-编程与数据/18-表格分析/figures/18-122.png)

图例练习 · Illustration exercise<br>
订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。围绕「宽表」， 按订单次序展开。展示关键一步和预期结果。<br>
Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Wide format”. Spread orders by sequence. Show the key step and its result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“整形和透视”这一步，用一个小例子说明宽表。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show wide format in a small example for reshaping. Name a clue I can find in the result.

**中阶 · Intermediate**　把“把相关观测分放多列”用在[我的周度宽长表]里。给出运用宽表之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my weekly tables] — Related measurements in separate columns. Show before and after versions for wide format. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的周度宽长表]。按“把相关观测分放多列”判断宽表是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my weekly tables] for wide format. Apply this definition — Related measurements in separate columns. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 便于同客横比。

In the illustrated case — Supports within-customer comparison.

[↑ 88.08](#88-08) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-123"></a>

### 逆透视 · Unpivot

[88.08　整形和透视 · Reshaping](project-88.md#s08)　·　`o18.123`

把多列展开为属性和值。<br>
Convert columns to attribute-value rows.

![逆透视 · Unpivot](../06-编程与数据/18-表格分析/figures/18-123.png)

图例练习 · Illustration exercise<br>
订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。围绕「逆透视」， 还原按次序分列的表。展示关键一步和预期结果。<br>
Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Unpivot”. Restore an order-per-column table. Show the key step and its result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“整形和透视”这一步，用一个小例子说明逆透视。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show unpivot in a small example for reshaping. Name a clue I can find in the result.

**中阶 · Intermediate**　把“把多列展开为属性和值”用在[我的周度宽长表]里。给出运用逆透视之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my weekly tables] — Convert columns to attribute-value rows. Show before and after versions for unpivot. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的周度宽长表]。按“把多列展开为属性和值”判断逆透视是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my weekly tables] for unpivot. Apply this definition — Convert columns to attribute-value rows. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 方便按次汇总。

In the illustrated case — Enables grouping by occasion.

[↑ 88.08](#88-08) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="88-09"></a>

## 88.09　语义层与权限 · Semantics and access

**本节交付 · Deliverable**　按角色可见字段 · visible fields

[语义层 · Semantic layer](#t88-03) · [角色访问控制 · RBAC](#t61-26) · [最小权限 · Least privilege](#40-10) · [数据最小化 · Data minimization](#40-12)

<a id="t88-03"></a>

### 语义层 · Semantic layer

[88.09　语义层与权限 · Semantics and access](project-88.md#s09)　·　`T88.03`

集中定义指标和维度供多个视图共用。<br>
Share metric and dimension definitions across views.

![语义层 · Semantic layer](figures/px-88-03.png)

定义 → 指标 → 两视图 · Rules → Metric → Views

**初阶 · Beginner**　建立可追溯的借阅运营看板。用“定义 → 指标 → 两视图”演示语义层，让我指出在哪一步可以看出效果。

Build a traceable lending dashboard. Show semantic layer with “Rules → Metric → Views”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对语义层与权限，把“定义 → 指标 → 两视图”换成[我的材料]里的例子。保留语义层的关键关系，做出按角色可见字段并标一处可能失败的地方。

For semantics and access, adapt “Rules → Metric → Views” to [my material]. Show how semantic layer works in the new case. Produce this evidence — visible fields. Mark one possible failure.

**高阶 · Advanced**　作为分析工程师，审查[我的按角色可见字段]中的语义层。已知“避免不同页面各自定义活跃用户”。让两张图共用一条有效借阅定义。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an analytics engineer, review semantic layer in [my visible fields]. Use this criterion — Keep active-user definitions consistent. Apply one valid-loan definition to two charts. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　避免不同页面各自定义活跃用户。

Keep active-user definitions consistent.

[↑ 88.09](#88-09) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-26"></a>

### 角色访问控制 · RBAC

[88.09　语义层与权限 · Semantics and access](project-88.md#s09)　·　`T61.26`

按职责集中分配操作权限。<br>
Group permissions by role.

![角色访问控制 · RBAC](figures/px-61-26.png)

校对员 → 可评论 → 发布受限 · Reviewer → Comment → No publish

**初阶 · Beginner**　建立可追溯的借阅运营看板。用“校对员 → 可评论 → 发布受限”演示角色访问控制，让我指出在哪一步可以看出效果。

Build a traceable lending dashboard. Show RBAC with “Reviewer → Comment → No publish”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对语义层与权限，把“校对员 → 可评论 → 发布受限”换成[我的材料]里的例子。保留角色访问控制的关键关系，做出按角色可见字段并标一处可能失败的地方。

For semantics and access, adapt “Reviewer → Comment → No publish” to [my material]. Show how RBAC works in the new case. Produce this evidence — visible fields. Mark one possible failure.

**高阶 · Advanced**　作为分析工程师，审查[我的按角色可见字段]中的角色访问控制。已知“编辑界面隐藏按钮仍要有服务端校验”。让校对员分别试评论与发布，对照界面提示和实际保存状态。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an analytics engineer, review RBAC in [my visible fields]. Use this criterion — Hidden controls still require server checks. Compare reviewer comments and publishing against actual stored state. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　编辑界面隐藏按钮仍要有服务端校验。

Hidden controls still require server checks.

[↑ 88.09](#88-09) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-10"></a>

### 最小权限 · Least privilege

[88.09　语义层与权限 · Semantics and access](project-88.md#s09)　·　`40.10`

只授予完成工作所需的最小访问权。<br>
Granting only the access needed to complete the work.

![最小权限 · Least privilege](figures/40-10.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“语义层与权限”这一步，用一个小例子说明最小权限。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show least privilege in a small example for semantics and access. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出按角色可见字段，标出最小权限的依据。原练习是“每季度审查一次各角色实际使用的权限”。写出迁移到语义层与权限时必须改动的一个假设。

Use [my inputs] to produce this evidence — visible fields. Mark an example of least privilege. Compare with the reference exercise “Review each role’s actually used permissions quarterly”. Which assumption changes for semantics and access?

**高阶 · Advanced**　请以分析工程师的视角审查[我的按角色可见字段]。按“只授予完成工作所需的最小访问权”判断最小权限是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my visible fields] for least privilege. Apply this definition — Granting only the access needed to complete the work. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　长期积累的多余权限会成为横向移动通道。

Accumulated excess permissions become lateral-movement paths.

[↑ 88.09](#88-09) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-12"></a>

### 数据最小化 · Data minimization

[88.09　语义层与权限 · Semantics and access](project-88.md#s09)　·　`40.12`

只收集实现目的所必需的数据。<br>
Collecting only data necessary for the stated purpose.

![数据最小化 · Data minimization](figures/40-12.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“语义层与权限”这一步，用一个小例子说明数据最小化。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show data minimization in a small example for semantics and access. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出按角色可见字段，标出数据最小化的依据。原练习是“找出注册表单中没有明确用途的字段，说明理由”。写出迁移到语义层与权限时必须改动的一个假设。

Use [my inputs] to produce this evidence — visible fields. Mark an example of data minimization. Compare with the reference exercise “Identify sign-up fields lacking a clear purpose and explain why”. Which assumption changes for semantics and access?

**高阶 · Advanced**　请以分析工程师的视角审查[我的按角色可见字段]。按“只收集实现目的所必需的数据”判断数据最小化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my visible fields] for data minimization. Apply this definition — Collecting only data necessary for the stated purpose. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　保留无关字段会增加泄露时的影响面。

Keeping irrelevant fields widens the exposure if leaked.

[↑ 88.09](#88-09) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="88-10"></a>

## 88.10　描述与分位数 · Descriptive summaries

**本节交付 · Deliverable**　时长分布 · duration distribution

[求和 · SUM](#o18-33) · [均值 · AVERAGE](#o18-34) · [计数 · COUNT](#o18-35) · [最大值 · MAX](#o18-38) · [最小值 · MIN](#o18-39) · [第K大值 · LARGE](#o18-40) · [第K小值 · SMALL](#o18-41) · [中位数函数 · MEDIAN](#o18-42) · [单众数 · MODE.SNGL](#o18-43) · [样本标准差 · STDEV.S](#o18-44) · [总体标准差 · STDEV.P](#o18-45) · [包含端点的分位数 · PERCENTILE.INC](#o18-46) · [包含端点的四分位数 · QUARTILE.INC](#o18-47) · [并列排名 · RANK.EQ](#o18-48)

<a id="o18-33"></a>

### 求和 · SUM

[88.10　描述与分位数 · Descriptive summaries](project-88.md#s10)　·　`o18.33`

合计数值。<br>
Sum numeric values.

![求和 · SUM](../06-编程与数据/18-表格分析/figures/18-33.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 SUM 完成任务。求B合计，标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use SUM. Total B. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“描述与分位数”这一步，用一个小例子说明求和。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show SUM in a small example for descriptive summaries. Name a clue I can find in the result.

**中阶 · Intermediate**　把“合计数值”用在[我的时长分布]里。给出运用求和之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duration distribution] — Sum numeric values. Show before and after versions for SUM. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的时长分布]。按“合计数值”判断求和是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my duration distribution] for SUM. Apply this definition — Sum numeric values. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 合计应为20，可据此排查范围是否漏掉最后一格。

In the illustrated case — A total of 20 helps catch a range that omitted the last cell.

[↑ 88.10](#88-10) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-34"></a>

### 均值 · AVERAGE

[88.10　描述与分位数 · Descriptive summaries](project-88.md#s10)　·　`o18.34`

数值之和除数值个数。<br>
Mean of numeric cells.

![均值 · AVERAGE](../06-编程与数据/18-表格分析/figures/18-34.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 AVERAGE 完成任务。求B均值，标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use AVERAGE. Average B. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“描述与分位数”这一步，用一个小例子说明均值。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show AVERAGE in a small example for descriptive summaries. Name a clue I can find in the result.

**中阶 · Intermediate**　把“数值之和除数值个数”用在[我的时长分布]里。给出运用均值之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duration distribution] — Mean of numeric cells. Show before and after versions for AVERAGE. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的时长分布]。按“数值之和除数值个数”判断均值是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my duration distribution] for AVERAGE. Apply this definition — Mean of numeric cells. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 空白和零分母不同。

In the illustrated case — Blanks and zeros affect counts differently.

[↑ 88.10](#88-10) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-35"></a>

### 计数 · COUNT

[88.10　描述与分位数 · Descriptive summaries](project-88.md#s10)　·　`o18.35`

统计数值单元格。<br>
Count numeric cells.

![计数 · COUNT](../06-编程与数据/18-表格分析/figures/18-35.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 COUNT 完成任务。数C列数字，标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use COUNT. Count numeric C entries. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“描述与分位数”这一步，用一个小例子说明计数。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show COUNT in a small example for descriptive summaries. Name a clue I can find in the result.

**中阶 · Intermediate**　把“统计数值单元格”用在[我的时长分布]里。给出运用计数之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duration distribution] — Count numeric cells. Show before and after versions for COUNT. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的时长分布]。按“统计数值单元格”判断计数是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my duration distribution] for COUNT. Apply this definition — Count numeric cells. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 零也计数。

In the illustrated case — Zeros count.

[↑ 88.10](#88-10) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-38"></a>

### 最大值 · MAX

[88.10　描述与分位数 · Descriptive summaries](project-88.md#s10)　·　`o18.38`

最大数字。<br>
Largest value.

![最大值 · MAX](../06-编程与数据/18-表格分析/figures/18-38.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 MAX 完成任务。找B峰值，标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use MAX. Find peak B. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“描述与分位数”这一步，用一个小例子说明最大值。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show MAX in a small example for descriptive summaries. Name a clue I can find in the result.

**中阶 · Intermediate**　把“最大数字”用在[我的时长分布]里。给出运用最大值之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duration distribution] — Largest value. Show before and after versions for MAX. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的时长分布]。按“最大数字”判断最大值是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my duration distribution] for MAX. Apply this definition — Largest value. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 检视极端值。

In the illustrated case — Identifies extremes.

[↑ 88.10](#88-10) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-39"></a>

### 最小值 · MIN

[88.10　描述与分位数 · Descriptive summaries](project-88.md#s10)　·　`o18.39`

最小数字。<br>
Smallest value.

![最小值 · MIN](../06-编程与数据/18-表格分析/figures/18-39.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 MIN 完成任务。找C最低，标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use MIN. Find minimum C. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“描述与分位数”这一步，用一个小例子说明最小值。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show MIN in a small example for descriptive summaries. Name a clue I can find in the result.

**中阶 · Intermediate**　把“最小数字”用在[我的时长分布]里。给出运用最小值之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duration distribution] — Smallest value. Show before and after versions for MIN. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的时长分布]。按“最小数字”判断最小值是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my duration distribution] for MIN. Apply this definition — Smallest value. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 零是有效记录。

In the illustrated case — Zero is valid.

[↑ 88.10](#88-10) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-40"></a>

### 第K大值 · LARGE

[88.10　描述与分位数 · Descriptive summaries](project-88.md#s10)　·　`o18.40`

按降序取指定位置。<br>
Kth largest value.

![第K大值 · LARGE](../06-编程与数据/18-表格分析/figures/18-40.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 LARGE 完成任务。求B第二大，标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use LARGE. Find second-largest B. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“描述与分位数”这一步，用一个小例子说明第K大值。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show LARGE in a small example for descriptive summaries. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按降序取指定位置”用在[我的时长分布]里。给出运用第K大值之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duration distribution] — Kth largest value. Show before and after versions for LARGE. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的时长分布]。按“按降序取指定位置”判断第K大值是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my duration distribution] for LARGE. Apply this definition — Kth largest value. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 保留并列项。

In the illustrated case — Ties occupy positions.

[↑ 88.10](#88-10) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-41"></a>

### 第K小值 · SMALL

[88.10　描述与分位数 · Descriptive summaries](project-88.md#s10)　·　`o18.41`

按升序取指定位置。<br>
Kth smallest value.

![第K小值 · SMALL](../06-编程与数据/18-表格分析/figures/18-41.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 SMALL 完成任务。求B第三小，标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use SMALL. Find third-smallest B. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“描述与分位数”这一步，用一个小例子说明第K小值。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show SMALL in a small example for descriptive summaries. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按升序取指定位置”用在[我的时长分布]里。给出运用第K小值之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duration distribution] — Kth smallest value. Show before and after versions for SMALL. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的时长分布]。按“按升序取指定位置”判断第K小值是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my duration distribution] for SMALL. Apply this definition — Kth smallest value. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 重复值不去重。

In the illustrated case — Duplicates retain ranks.

[↑ 88.10](#88-10) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-42"></a>

### 中位数函数 · MEDIAN

[88.10　描述与分位数 · Descriptive summaries](project-88.md#s10)　·　`o18.42`

返回中间值。<br>
Compute middle value.

![中位数函数 · MEDIAN](../06-编程与数据/18-表格分析/figures/18-42.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 MEDIAN 完成任务。求B中心，标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use MEDIAN. Find middle B. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“描述与分位数”这一步，用一个小例子说明中位数函数。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show MEDIAN in a small example for descriptive summaries. Name a clue I can find in the result.

**中阶 · Intermediate**　把“返回中间值”用在[我的时长分布]里。给出运用中位数函数之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duration distribution] — Compute middle value. Show before and after versions for MEDIAN. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的时长分布]。按“返回中间值”判断中位数函数是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my duration distribution] for MEDIAN. Apply this definition — Compute middle value. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 对极端值较稳健。

In the illustrated case — Less sensitive to extremes.

[↑ 88.10](#88-10) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-43"></a>

### 单众数 · MODE.SNGL

[88.10　描述与分位数 · Descriptive summaries](project-88.md#s10)　·　`o18.43`

返回一个最常见数。<br>
Return one mode.

![单众数 · MODE.SNGL](../06-编程与数据/18-表格分析/figures/18-43.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 MODE.SNGL 完成任务。找B众数， 标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use MODE.SNGL. Find B mode. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“描述与分位数”这一步，用一个小例子说明单众数。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show MODE.SNGL in a small example for descriptive summaries. Name a clue I can find in the result.

**中阶 · Intermediate**　把“返回一个最常见数”用在[我的时长分布]里。给出运用单众数之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duration distribution] — Return one mode. Show before and after versions for MODE.SNGL. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的时长分布]。按“返回一个最常见数”判断单众数是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my duration distribution] for MODE.SNGL. Apply this definition — Return one mode. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 本例3重复。

In the illustrated case — Three recurs here.

[↑ 88.10](#88-10) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-44"></a>

### 样本标准差 · STDEV.S

[88.10　描述与分位数 · Descriptive summaries](project-88.md#s10)　·　`o18.44`

用样本估计离散程度。<br>
Sample spread estimate.

![样本标准差 · STDEV.S](../06-编程与数据/18-表格分析/figures/18-44.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 STDEV.S 完成任务。按样本算B，标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use STDEV.S. Treat B as sample. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“描述与分位数”这一步，用一个小例子说明样本标准差。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show STDEV.S in a small example for descriptive summaries. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用样本估计离散程度”用在[我的时长分布]里。给出运用样本标准差之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duration distribution] — Sample spread estimate. Show before and after versions for STDEV.S. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的时长分布]。按“用样本估计离散程度”判断样本标准差是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my duration distribution] for STDEV.S. Apply this definition — Sample spread estimate. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 方差分母减一。

In the illustrated case — Variance uses n minus one.

[↑ 88.10](#88-10) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-45"></a>

### 总体标准差 · STDEV.P

[88.10　描述与分位数 · Descriptive summaries](project-88.md#s10)　·　`o18.45`

完整总体的离散尺度。<br>
Population spread.

![总体标准差 · STDEV.P](../06-编程与数据/18-表格分析/figures/18-45.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 STDEV.P 完成任务。把B看作全部， 标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use STDEV.P. Treat B as population. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“描述与分位数”这一步，用一个小例子说明总体标准差。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show STDEV.P in a small example for descriptive summaries. Name a clue I can find in the result.

**中阶 · Intermediate**　把“完整总体的离散尺度”用在[我的时长分布]里。给出运用总体标准差之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duration distribution] — Population spread. Show before and after versions for STDEV.P. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的时长分布]。按“完整总体的离散尺度”判断总体标准差是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my duration distribution] for STDEV.P. Apply this definition — Population spread. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 方差除总体数。

In the illustrated case — Variance uses population size.

[↑ 88.10](#88-10) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-46"></a>

### 包含端点的分位数 · PERCENTILE.INC

[88.10　描述与分位数 · Descriptive summaries](project-88.md#s10)　·　`o18.46`

允许0与1的分位算法。<br>
Percentile including endpoints.

![包含端点的分位数 · PERCENTILE.INC](../06-编程与数据/18-表格分析/figures/18-46.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 PERCENTILE.INC 完成任务。求B的75%分位， 标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use PERCENTILE.INC. Find 75th percentile of B. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“描述与分位数”这一步，用一个小例子说明包含端点的分位数。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show PERCENTILE.INC in a small example for descriptive summaries. Name a clue I can find in the result.

**中阶 · Intermediate**　把“允许0与1的分位算法”用在[我的时长分布]里。给出运用包含端点的分位数之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duration distribution] — Percentile including endpoints. Show before and after versions for PERCENTILE.INC. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的时长分布]。按“允许0与1的分位算法”判断包含端点的分位数是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my duration distribution] for PERCENTILE.INC. Apply this definition — Percentile including endpoints. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 算法影响插值。

In the illustrated case — Convention affects interpolation.

[↑ 88.10](#88-10) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-47"></a>

### 包含端点的四分位数 · QUARTILE.INC

[88.10　描述与分位数 · Descriptive summaries](project-88.md#s10)　·　`o18.47`

按含端点规则分四份。<br>
Quartiles including endpoints.

![包含端点的四分位数 · QUARTILE.INC](../06-编程与数据/18-表格分析/figures/18-47.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 QUARTILE.INC 完成任务。取B第一四分位， 标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use QUARTILE.INC. Find lower B quartile. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“描述与分位数”这一步，用一个小例子说明包含端点的四分位数。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show QUARTILE.INC in a small example for descriptive summaries. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按含端点规则分四份”用在[我的时长分布]里。给出运用包含端点的四分位数之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duration distribution] — Quartiles including endpoints. Show before and after versions for QUARTILE.INC. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的时长分布]。按“按含端点规则分四份”判断包含端点的四分位数是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my duration distribution] for QUARTILE.INC. Apply this definition — Quartiles including endpoints. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 方便复算箱体。

In the illustrated case — Supports box checks.

[↑ 88.10](#88-10) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-48"></a>

### 并列排名 · RANK.EQ

[88.10　描述与分位数 · Descriptive summaries](project-88.md#s10)　·　`o18.48`

相同值取相同名次。<br>
Equal rank for ties.

![并列排名 · RANK.EQ](../06-编程与数据/18-表格分析/figures/18-48.png)

图例练习 · Illustration exercise<br>
Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 RANK.EQ 完成任务。按降序排B3， 标出引用范围和预期结果。<br>
Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use RANK.EQ. Rank B3 descending. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“描述与分位数”这一步，用一个小例子说明并列排名。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show RANK.EQ in a small example for descriptive summaries. Name a clue I can find in the result.

**中阶 · Intermediate**　把“相同值取相同名次”用在[我的时长分布]里。给出运用并列排名之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duration distribution] — Equal rank for ties. Show before and after versions for RANK.EQ. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的时长分布]。按“相同值取相同名次”判断并列排名是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my duration distribution] for RANK.EQ. Apply this definition — Equal rank for ties. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 下个名次可能跳号。

In the illustrated case — Subsequent ranks can skip.

[↑ 88.10](#88-10) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="88-11"></a>

## 88.11　比率和分母 · Rates and bases

**本节交付 · Deliverable**　借阅率分母说明 · rate denominator

[绝对变化量 · Absolute change](#o18-1) · [转化率 · Conversion rate](#o18-4) · [包含关系 · Subset relationship](#o18-5) · [百分点 · Percentage point · pp](#o18-7) · [加权合并率 · Pooled rate](#o18-8) · [相对变化率 · Relative change](#o18-14) · [简单平均 · Simple mean](#o18-15) · [基数效应 · Base effect](#o18-24) · [加权平均 · Weighted average](#o18-25)

<a id="o18-1"></a>

### 绝对变化量 · Absolute change

[88.11　比率和分母 · Rates and bases](project-88.md#s11)　·　`o18.1`

本期数减基期数，保留正负方向和原单位。<br>
Current minus prior value in the original unit, retaining sign.

![绝对变化量 · Absolute change](../06-编程与数据/18-表格分析/figures/18-01.png)

图例练习 · Illustration exercise<br>
店铺订单表。练习数据，上周线上30线下20单，本周线上45线下15单，渠道互斥。 找出变化方向相反的指标。分别算总量、线上与线下增减。<br>
Shop orders. Practice data. Last week 30 web and 20 store orders, this week 45 web and 15 store. Channels exclusive. Find opposing movements. Compute total and channel changes.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“比率和分母”这一步，用一个小例子说明绝对变化量。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show absolute change in a small example for rates and bases. Name a clue I can find in the result.

**中阶 · Intermediate**　把“本期数减基期数，保留正负方向和原单位”用在[我的借阅率分母说明]里。给出运用绝对变化量之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my rate denominator] — Current minus prior value in the original unit, retaining sign. Show before and after versions for absolute change. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的借阅率分母说明]。按“本期数减基期数，保留正负方向和原单位”判断绝对变化量是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my rate denominator] for absolute change. Apply this definition — Current minus prior value in the original unit, retaining sign. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 总数上升会掩盖局部下降。汇总订单不能说明每位顾客的行为。

In the illustrated case — Total growth can hide local loss. Order totals cannot establish individual behavior.

[↑ 88.11](#88-11) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-4"></a>

### 转化率 · Conversion rate

[88.11　比率和分母 · Rates and bases](project-88.md#s11)　·　`o18.4`

目标行为数占符合条件基数的比例。<br>
Share of an eligible base completing a target action.

![转化率 · Conversion rate](../06-编程与数据/18-表格分析/figures/18-04.png)

图例练习 · Illustration exercise<br>
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 比较发送和送达两种口径。分别解释运营全程和收到后的报名。<br>
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Compare sent and delivered bases. Separate end-to-end performance from post-delivery response.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“比率和分母”这一步，用一个小例子说明转化率。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show conversion rate in a small example for rates and bases. Name a clue I can find in the result.

**中阶 · Intermediate**　把“目标行为数占符合条件基数的比例”用在[我的借阅率分母说明]里。给出运用转化率之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my rate denominator] — Share of an eligible base completing a target action. Show before and after versions for conversion rate. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的借阅率分母说明]。按“目标行为数占符合条件基数的比例”判断转化率是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my rate denominator] for conversion rate. Apply this definition — Share of an eligible base completing a target action. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 只有按发送计算时，未送达者才计入分母。不同渠道可能触达同一人。

In the illustrated case — Only the sent base includes failed delivery. Channels may reach the same person.

[↑ 88.11](#88-11) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-5"></a>

### 包含关系 · Subset relationship

[88.11　比率和分母 · Rates and bases](project-88.md#s11)　·　`o18.5`

每个下游对象都应属于指定上游集合。<br>
Every downstream member belongs to the defined upstream set.

![包含关系 · Subset relationship](../06-编程与数据/18-表格分析/figures/18-05.png)

图例练习 · Illustration exercise<br>
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 列逐行校验条件。检查非负整数、报名不超送达、送达不超发送。<br>
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Define row checks. Check nonnegative integers and nested counts.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“比率和分母”这一步，用一个小例子说明包含关系。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show subset relationship in a small example for rates and bases. Name a clue I can find in the result.

**中阶 · Intermediate**　把“每个下游对象都应属于指定上游集合”用在[我的借阅率分母说明]里。给出运用包含关系之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my rate denominator] — Every downstream member belongs to the defined upstream set. Show before and after versions for subset relationship. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的借阅率分母说明]。按“每个下游对象都应属于指定上游集合”判断包含关系是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my rate denominator] for subset relationship. Apply this definition — Every downstream member belongs to the defined upstream set. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 同批人才能使用包含关系。不同渠道可能触达同一人。

In the illustrated case — Nesting assumes a shared cohort. Channels may reach the same person.

[↑ 88.11](#88-11) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-7"></a>

### 百分点 · Percentage point · pp

[88.11　比率和分母 · Rates and bases](project-88.md#s11)　·　`o18.7`

两个百分率直接相减所得差值的单位。<br>
Unit of the arithmetic difference between percentages.

![百分点 · Percentage point · pp](../06-编程与数据/18-表格分析/figures/18-07.png)

图例练习 · Illustration exercise<br>
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 比较两个渠道按送达人数计算的报名率。同时给百分点差和以甲为基准的相对差。<br>
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Compare response among deliveries. Report points and relative change from A.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“比率和分母”这一步，用一个小例子说明百分点。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show percentage point · pp in a small example for rates and bases. Name a clue I can find in the result.

**中阶 · Intermediate**　把“两个百分率直接相减所得差值的单位”用在[我的借阅率分母说明]里。给出运用百分点之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my rate denominator] — Unit of the arithmetic difference between percentages. Show before and after versions for percentage point · pp. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的借阅率分母说明]。按“两个百分率直接相减所得差值的单位”判断百分点是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my rate denominator] for percentage point · pp. Apply this definition — Unit of the arithmetic difference between percentages. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 百分点差由两组报名率直接相减得到，相对变化还要除以基准报名率。不同渠道可能触达同一人。

In the illustrated case — Relative and absolute changes use different units. Channels may reach the same person.

[↑ 88.11](#88-11) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-8"></a>

### 加权合并率 · Pooled rate

[88.11　比率和分母 · Rates and bases](project-88.md#s11)　·　`o18.8`

同口径下合计分子除以合计分母。<br>
Divide summed numerators by summed denominators on a consistent basis.

![加权合并率 · Pooled rate](../06-编程与数据/18-表格分析/figures/18-08.png)

图例练习 · Illustration exercise<br>
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 合并两渠道送达人次。比较简单平均和按送达人次合并，注明不跨渠道去重。<br>
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Pool channel deliveries. Compare equal and delivery weights without cross-channel deduplication.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“比率和分母”这一步，用一个小例子说明加权合并率。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show pooled rate in a small example for rates and bases. Name a clue I can find in the result.

**中阶 · Intermediate**　把“同口径下合计分子除以合计分母”用在[我的借阅率分母说明]里。给出运用加权合并率之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my rate denominator] — Divide summed numerators by summed denominators on a consistent basis. Show before and after versions for pooled rate. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的借阅率分母说明]。按“同口径下合计分子除以合计分母”判断加权合并率是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my rate denominator] for pooled rate. Apply this definition — Divide summed numerators by summed denominators on a consistent basis. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 较大渠道贡献更多触达。不同渠道可能触达同一人。

In the illustrated case — Larger channels contribute more exposures. Channels may reach the same person.

[↑ 88.11](#88-11) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-14"></a>

### 相对变化率 · Relative change

[88.11　比率和分母 · Rates and bases](project-88.md#s11)　·　`o18.14`

差额除以非零基期值。<br>
Difference divided by a nonzero baseline.

![相对变化率 · Relative change](../06-编程与数据/18-表格分析/figures/18-14.png)

图例练习 · Illustration exercise<br>
原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 多 5 人即增长 25%，报名率下降 7.5 个百分点，相对下降 37.5%。 按以下新条件处理 若周一报名率为零，哪一种相对变化不能算？ 保留百分点变化，标出相对增幅不可用的原因。<br>
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — Five more sign-ups means 25% growth. The rate fell 7.5 percentage points, a relative drop of 37.5%. Apply this change — What if Monday's rate were zero? Keep point change and explain why relative growth is unavailable.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“比率和分母”这一步，用一个小例子说明相对变化率。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show relative change in a small example for rates and bases. Name a clue I can find in the result.

**中阶 · Intermediate**　把“差额除以非零基期值”用在[我的借阅率分母说明]里。给出运用相对变化率之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my rate denominator] — Difference divided by a nonzero baseline. Show before and after versions for relative change. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的借阅率分母说明]。按“差额除以非零基期值”判断相对变化率是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my rate denominator] for relative change. Apply this definition — Difference divided by a nonzero baseline. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 百分点只需两率相减，相对变化还得除以原率。原率为零时保留可算部分能避免伪造增幅。

In the illustrated case — A point difference uses subtraction. Relative change divides by the baseline. Report the defined comparison when that baseline is zero.

[↑ 88.11](#88-11) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-15"></a>

### 简单平均 · Simple mean

[88.11　比率和分母 · Rates and bases](project-88.md#s11)　·　`o18.15`

各项相加后除以项数，每项权重相同。<br>
Sum divided by count with equal weights.

![简单平均 · Simple mean](../06-编程与数据/18-表格分析/figures/18-15.png)

图例练习 · Illustration exercise<br>
原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 两天比率均值为 16.25%，按人日合并为 45/300 即 15%。 按以下新条件处理 若两天访问人数一样，两个平均值还会不同吗？ 假设两天均有正且相等的访问量，说明跨日去重仍缺什么？<br>
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — The daily average is 16.25%. Pooled visitor-days give 45/300 or 15%. Apply this change — What if both days had equal visitors? Assume equal positive volumes and identify remaining cross-day linkage needs.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“比率和分母”这一步，用一个小例子说明简单平均。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show simple mean in a small example for rates and bases. Name a clue I can find in the result.

**中阶 · Intermediate**　把“各项相加后除以项数，每项权重相同”用在[我的借阅率分母说明]里。给出运用简单平均之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my rate denominator] — Sum divided by count with equal weights. Show before and after versions for simple mean. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的借阅率分母说明]。按“各项相加后除以项数，每项权重相同”判断简单平均是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my rate denominator] for simple mean. Apply this definition — Sum divided by count with equal weights. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 相等分母让每天的权重相同。两天是否有同一个人回来，仍取决于能否跨日识别。

In the illustrated case — Equal denominators give each day equal weight. Identifying repeat visitors still requires a cross-day key.

[↑ 88.11](#88-11) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-24"></a>

### 基数效应 · Base effect

[88.11　比率和分母 · Rates and bases](project-88.md#s11)　·　`o18.24`

基期大小使相同增量对应不同相对变化。<br>
Equal changes produce different rates on different bases.

![基数效应 · Base effect](../06-编程与数据/18-表格分析/figures/18-24.png)

图例练习 · Illustration exercise<br>
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。比较多答对一题的影响。总题数固定， 分别把9和30加一，算百分点变化。<br>
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Compare one more correct answer. Hold totals fixed and increment 9 and 30 separately in percentage points.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“比率和分母”这一步，用一个小例子说明基数效应。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show base effect in a small example for rates and bases. Name a clue I can find in the result.

**中阶 · Intermediate**　把“基期大小使相同增量对应不同相对变化”用在[我的借阅率分母说明]里。给出运用基数效应之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my rate denominator] — Equal changes produce different rates on different bases. Show before and after versions for base effect. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的借阅率分母说明]。按“基期大小使相同增量对应不同相对变化”判断基数效应是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my rate denominator] for base effect. Apply this definition — Equal changes produce different rates on different bases. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 同样多答对一次在小分母上更显眼。

In the illustrated case — One correction has more impact on a small base.

[↑ 88.11](#88-11) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-25"></a>

### 加权平均 · Weighted average

[88.11　比率和分母 · Rates and bases](project-88.md#s11)　·　`o18.25`

按各自权重合并数值并除以权重总和。<br>
Sum weighted values and divide by total weight.

![加权平均 · Weighted average](../06-编程与数据/18-表格分析/figures/18-25.png)

图例练习 · Illustration exercise<br>
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。算两组总体正确率。 用各难度作答数为权重，与直接相加分子分母核对。<br>
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Compute overall group rates. Weight by attempts and verify against pooled counts.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“比率和分母”这一步，用一个小例子说明加权平均。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show weighted average in a small example for rates and bases. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按各自权重合并数值并除以权重总和”用在[我的借阅率分母说明]里。给出运用加权平均之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my rate denominator] — Sum weighted values and divide by total weight. Show before and after versions for weighted average. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的借阅率分母说明]。按“按各自权重合并数值并除以权重总和”判断加权平均是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my rate denominator] for weighted average. Apply this definition — Sum weighted values and divide by total weight. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 简单平均会假设两种难度占比相同。

In the illustrated case — A simple mean gives both difficulties equal influence.

[↑ 88.11](#88-11) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="88-12"></a>

## 88.12　拆分与归因 · Segmentation

**本节交付 · Deliverable**　人群拆分明细 · segment breakdown

[贡献分解 · Contribution analysis](#o18-2) · [因果归因 · Causal attribution](#o18-10) · [归因窗口 · Attribution window](#o18-12) · [分层分析 · Stratified analysis](#o18-17) · [辛普森悖论 · Simpson’s paradox](#o18-27) · [直接标准化 · Direct standardization](#o18-28) · [列联表 · Contingency table](#o18-29) · [边际合计 · Marginal total](#o18-30) · [混杂变量 · Confounding variable](#38-10)

<a id="o18-2"></a>

### 贡献分解 · Contribution analysis

[88.12　拆分与归因 · Segmentation](project-88.md#s12)　·　`o18.2`

把总变化拆到各个组成部分。<br>
Break total change into component contributions.

![贡献分解 · Contribution analysis](../06-编程与数据/18-表格分析/figures/18-02.png)

图例练习 · Illustration exercise<br>
店铺订单表。练习数据，上周线上30线下20单，本周线上45线下15单，渠道互斥。 拆出净增长来自哪里。把两渠道增量加回总增量，解释负贡献。<br>
Shop orders. Practice data. Last week 30 web and 20 store orders, this week 45 web and 15 store. Channels exclusive. Decompose net growth. Reconcile channel changes and explain negative contribution.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“拆分与归因”这一步，用一个小例子说明贡献分解。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show contribution analysis in a small example for segmentation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“把总变化拆到各个组成部分”用在[我的人群拆分明细]里。给出运用贡献分解之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my segment breakdown] — Break total change into component contributions. Show before and after versions for contribution analysis. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的人群拆分明细]。按“把总变化拆到各个组成部分”判断贡献分解是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my segment breakdown] for contribution analysis. Apply this definition — Break total change into component contributions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 一个渠道可以抵消另一个。汇总订单不能说明每位顾客的行为。

In the illustrated case — One channel can offset another. Order totals cannot establish individual behavior.

[↑ 88.12](#88-12) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-10"></a>

### 因果归因 · Causal attribution

[88.12　拆分与归因 · Segmentation](project-88.md#s12)　·　`o18.10`

判断某因素是否真正造成观察到的变化。<br>
Assess whether a factor caused the observed change.

![因果归因 · Causal attribution](../06-编程与数据/18-表格分析/figures/18-10.png)

图例练习 · Illustration exercise<br>
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 判断乙文案是否更好。先列受众和发送时间差异，建议可比较的复测。<br>
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Evaluate B copy. List audience and timing differences and design a fair retest.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“拆分与归因”这一步，用一个小例子说明因果归因。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show causal attribution in a small example for segmentation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“判断某因素是否真正造成观察到的变化”用在[我的人群拆分明细]里。给出运用因果归因之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my segment breakdown] — Assess whether a factor caused the observed change. Show before and after versions for causal attribution. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的人群拆分明细]。按“判断某因素是否真正造成观察到的变化”判断因果归因是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my segment breakdown] for causal attribution. Apply this definition — Assess whether a factor caused the observed change. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 渠道选择并非随机分配。不同渠道可能触达同一人。

In the illustrated case — Channel choice is not random assignment. Channels may reach the same person.

[↑ 88.12](#88-12) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-12"></a>

### 归因窗口 · Attribution window

[88.12　拆分与归因 · Segmentation](project-88.md#s12)　·　`o18.12`

允许把后续行为归入某次接触的时间范围。<br>
Time within which an action may count toward a prior contact.

![归因窗口 · Attribution window](../06-编程与数据/18-表格分析/figures/18-12.png)

图例练习 · Illustration exercise<br>
原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 20 不超过 100、25 不超过 200，仍无法从两行汇总复查重复提交。 按以下新条件处理 若报名允许跨日归因，原有哪条检查不能照搬？ 用一位周一访问周二报名者演示日期错位。<br>
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — 20 ≤ 100 and 25 ≤ 200. Neither check verifies deduplication. Apply this change — What if later sign-ups credit an earlier visit? Illustrate date misalignment with a Monday visit and Tuesday signup.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“拆分与归因”这一步，用一个小例子说明归因窗口。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show attribution window in a small example for segmentation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“允许把后续行为归入某次接触的时间范围”用在[我的人群拆分明细]里。给出运用归因窗口之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my segment breakdown] — Time within which an action may count toward a prior contact. Show before and after versions for attribution window. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的人群拆分明细]。按“允许把后续行为归入某次接触的时间范围”判断归因窗口是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my segment breakdown] for attribution window. Apply this definition — Time within which an action may count toward a prior contact. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 日期窗口改变后，分子未必来自当天的分母。先把访问和后续报名对应起来，再判断记录是否异常。

In the illustrated case — With a longer window the numerator may come from earlier visitors. Link visits to later signups before flagging anomalies.

[↑ 88.12](#88-12) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-17"></a>

### 分层分析 · Stratified analysis

[88.12　拆分与归因 · Segmentation](project-88.md#s12)　·　`o18.17`

按渠道等维度分组后比较组内结果。<br>
Compare outcomes within groups such as channels.

![分层分析 · Stratified analysis](../06-编程与数据/18-表格分析/figures/18-17.png)

图例练习 · Illustration exercise<br>
原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 若各渠道比例不变而较低渠道流量占比增加，总率仍可能下降。 按以下新条件处理 若每个渠道的比例也都下降，接着检查什么共同变化？ 按统计变更、共同页面与受众变化列出可区分的验证。<br>
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — Overall conversion can fall if a low-converting channel grows even with every channel rate unchanged. Apply this change — What if all channels declined too? Distinguish instrumentation, shared page and audience changes with checks.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“拆分与归因”这一步，用一个小例子说明分层分析。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show stratified analysis in a small example for segmentation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按渠道等维度分组后比较组内结果”用在[我的人群拆分明细]里。给出运用分层分析之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my segment breakdown] — Compare outcomes within groups such as channels. Show before and after versions for stratified analysis. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的人群拆分明细]。按“按渠道等维度分组后比较组内结果”判断分层分析是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my segment breakdown] for stratified analysis. Apply this definition — Compare outcomes within groups such as channels. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 各渠道内部也下降时，只靠渠道占比变动解释不全。共同页面和统计规则值得先排查。

In the illustrated case — When rates fall within channels, a changing channel mix alone is insufficient. Check shared pages and tracking definitions.

[↑ 88.12](#88-12) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-27"></a>

### 辛普森悖论 · Simpson’s paradox

[88.12　拆分与归因 · Segmentation](project-88.md#s12)　·　`o18.27`

分组内关系在合并后可能反转。<br>
An association within groups can reverse after aggregation.

![辛普森悖论 · Simpson’s paradox](../06-编程与数据/18-表格分析/figures/18-27.png)

图例练习 · Illustration exercise<br>
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。比较分层和总体排名。先分难度比， 再比较39/110和82/110。<br>
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Compare subgroup and overall ranks. Compare by difficulty before comparing 39/110 with 82/110.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“拆分与归因”这一步，用一个小例子说明辛普森悖论。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show simpson’s paradox in a small example for segmentation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“分组内关系在合并后可能反转”用在[我的人群拆分明细]里。给出运用辛普森悖论之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my segment breakdown] — An association within groups can reverse after aggregation. Show before and after versions for simpson’s paradox. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的人群拆分明细]。按“分组内关系在合并后可能反转”判断辛普森悖论是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my segment breakdown] for simpson’s paradox. Apply this definition — An association within groups can reverse after aggregation. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · A在两层都更高，但难题权重更大拉低了总率。

In the illustrated case — A leads in both strata yet a heavier hard-task mix pulls its overall rate down.

[↑ 88.12](#88-12) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-28"></a>

### 直接标准化 · Direct standardization

[88.12　拆分与归因 · Segmentation](project-88.md#s12)　·　`o18.28`

把各组分层率套到同一套权重下比较。<br>
Applying each group’s stratum rates to common weights.

![直接标准化 · Direct standardization](../06-编程与数据/18-表格分析/figures/18-28.png)

图例练习 · Illustration exercise<br>
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。用相同比例重算。两类题各占一半， 比较标准化结果和实际结果。<br>
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Recompute at a common mix. Use half easy and half hard and compare with observed rates.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“拆分与归因”这一步，用一个小例子说明直接标准化。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show direct standardization in a small example for segmentation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“把各组分层率套到同一套权重下比较”用在[我的人群拆分明细]里。给出运用直接标准化之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my segment breakdown] — Applying each group’s stratum rates to common weights. Show before and after versions for direct standardization. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的人群拆分明细]。按“把各组分层率套到同一套权重下比较”判断直接标准化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my segment breakdown] for direct standardization. Apply this definition — Applying each group’s stratum rates to common weights. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 共同权重能隔离构成差异的影响。

In the illustrated case — Shared weights remove the effect of differing mixes in the comparison.

[↑ 88.12](#88-12) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-29"></a>

### 列联表 · Contingency table

[88.12　拆分与归因 · Segmentation](project-88.md#s12)　·　`o18.29`

按多个分类交叉统计频数的表。<br>
A table of counts cross-classified by categories.

![列联表 · Contingency table](../06-编程与数据/18-表格分析/figures/18-29.png)

图例练习 · Illustration exercise<br>
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。列出对错次数表。 按难度各建组别乘结果表，补算答错数。<br>
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Tabulate correct and incorrect counts. Build a group-by-outcome table per difficulty and derive misses.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“拆分与归因”这一步，用一个小例子说明列联表。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show contingency table in a small example for segmentation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按多个分类交叉统计频数的表”用在[我的人群拆分明细]里。给出运用列联表之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my segment breakdown] — A table of counts cross-classified by categories. Show before and after versions for contingency table. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的人群拆分明细]。按“按多个分类交叉统计频数的表”判断列联表是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my segment breakdown] for contingency table. Apply this definition — A table of counts cross-classified by categories. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 列齐两类结果可以反查分母。

In the illustrated case — Both outcomes allow denominator checks.

[↑ 88.12](#88-12) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-30"></a>

### 边际合计 · Marginal total

[88.12　拆分与归因 · Segmentation](project-88.md#s12)　·　`o18.30`

沿某个维度汇总其他类别得到的合计。<br>
A total across the categories of another dimension.

![边际合计 · Marginal total](../06-编程与数据/18-表格分析/figures/18-30.png)

图例练习 · Illustration exercise<br>
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。计算行列合计。 分别按组别和难度合计作答数，两路对总数。<br>
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Calculate marginal totals. Sum attempts separately by group and difficulty and reconcile.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“拆分与归因”这一步，用一个小例子说明边际合计。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show marginal total in a small example for segmentation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“沿某个维度汇总其他类别得到的合计”用在[我的人群拆分明细]里。给出运用边际合计之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my segment breakdown] — A total across the categories of another dimension. Show before and after versions for marginal total. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的人群拆分明细]。按“沿某个维度汇总其他类别得到的合计”判断边际合计是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my segment breakdown] for marginal total. Apply this definition — A total across the categories of another dimension. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 不同路径合计应回到同一批观察。

In the illustrated case — Both paths should recover the same observations.

[↑ 88.12](#88-12) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="38-10"></a>

### 混杂变量 · Confounding variable

[88.12　拆分与归因 · Segmentation](project-88.md#s12)　·　`38.10`

同时影响处理组和结果的外部因素。<br>
An external factor affecting both treatment and outcome.

![混杂变量 · Confounding variable](figures/38-10.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“拆分与归因”这一步，用一个小例子说明混杂变量。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show confounding variable in a small example for segmentation. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出人群拆分明细，标出混杂变量的依据。原练习是“在设计阶段识别并控制可能的混杂因素”。写出迁移到拆分与归因时必须改动的一个假设。

Use [my inputs] to produce this evidence — segment breakdown. Mark an example of confounding variable. Compare with the reference exercise “Identify and control potential confounders during design”. Which assumption changes for segmentation?

**高阶 · Advanced**　请以分析工程师的视角审查[我的人群拆分明细]。按“同时影响处理组和结果的外部因素”判断混杂变量是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my segment breakdown] for confounding variable. Apply this definition — An external factor affecting both treatment and outcome. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　忽略混杂会把相关性错误当作因果。

Ignoring confounders mistakes correlation for causation.

[↑ 88.12](#88-12) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="88-13"></a>

## 88.13　时间和留存 · Time and retention

**本节交付 · Deliverable**　复借分组曲线 · return cohorts

[同期群 · Cohort](#38-07) · [季节性分解 · Seasonal decomposition](#38-11) · [时间趋势 · Time trend](#o18-16) · [构造日期 · DATE](#o18-100) · [提取年份 · YEAR](#o18-101) · [提取月份 · MONTH](#o18-102) · [提取日号 · DAY](#o18-103) · [星期序号 · WEEKDAY](#o18-104) · [月末日期 · EOMONTH](#o18-105) · [整月偏移 · EDATE](#o18-106)

<a id="38-07"></a>

### 同期群 · Cohort

[88.13　时间和留存 · Time and retention](project-88.md#s13)　·　`38.07`

按首次行为时间划分的用户分组。<br>
Users grouped by their first-action timestamp.

![同期群 · Cohort](figures/38-07.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“时间和留存”这一步，用一个小例子说明同期群。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show cohort in a small example for time and retention. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出复借分组曲线，标出同期群的依据。原练习是“按注册月份分组再追踪各期留存曲线”。写出迁移到时间和留存时必须改动的一个假设。

Use [my inputs] to produce this evidence — return cohorts. Mark an example of cohort. Compare with the reference exercise “Group by signup month and track retention curves per cohort”. Which assumption changes for time and retention?

**高阶 · Advanced**　请以分析工程师的视角审查[我的复借分组曲线]。按“按首次行为时间划分的用户分组”判断同期群是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my return cohorts] for cohort. Apply this definition — Users grouped by their first-action timestamp. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　混在一起看平均留存会掩盖不同时期的真实差异。

Blended average retention hides true differences between periods.

[↑ 88.13](#88-13) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="38-11"></a>

### 季节性分解 · Seasonal decomposition

[88.13　时间和留存 · Time and retention](project-88.md#s13)　·　`38.11`

把序列拆成趋势、季节和残差成分。<br>
Splitting a series into trend, seasonal, and residual parts.

![季节性分解 · Seasonal decomposition](figures/38-11.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“时间和留存”这一步，用一个小例子说明季节性分解。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show seasonal decomposition in a small example for time and retention. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出复借分组曲线，标出季节性分解的依据。原练习是“并列原序列、趋势、季节分量与剩余波动，回测预测误差”。写出迁移到时间和留存时必须改动的一个假设。

Use [my inputs] to produce this evidence — return cohorts. Mark an example of seasonal decomposition. Compare with the reference exercise “Compare the series, trend, seasonal component and remainder and backtest forecasts”. Which assumption changes for time and retention?

**高阶 · Advanced**　请以分析工程师的视角审查[我的复借分组曲线]。按“把序列拆成趋势、季节和残差成分”判断季节性分解是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my return cohorts] for seasonal decomposition. Apply this definition — Splitting a series into trend, seasonal, and residual parts. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直接拟合会把周期性当成趋势外推。

Direct fitting treats cycles as trend and extrapolates wrongly.

[↑ 88.13](#88-13) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-16"></a>

### 时间趋势 · Time trend

[88.13　时间和留存 · Time and retention](project-88.md#s13)　·　`o18.16`

跨多个观察时点呈现的方向性变化。<br>
A directional pattern across repeated observations.

![时间趋势 · Time trend](../06-编程与数据/18-表格分析/figures/18-16.png)

图例练习 · Illustration exercise<br>
原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 上图两根柱写 20 与 25 人，下图标 20% 与 12.5%。 按以下新条件处理 只有两个日期时，哪些长期趋势词不该用？ 各写一条允许的描述和应撤回的趋势判断。<br>
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — Top bars show 20 and 25 sign-ups. Bottom labels show 20% and 12.5%. Apply this change — What claims can't two days establish? Give a defensible description and one trend claim to withdraw.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“时间和留存”这一步，用一个小例子说明时间趋势。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show time trend in a small example for time and retention. Name a clue I can find in the result.

**中阶 · Intermediate**　把“跨多个观察时点呈现的方向性变化”用在[我的复借分组曲线]里。给出运用时间趋势之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my return cohorts] — A directional pattern across repeated observations. Show before and after versions for time trend. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的复借分组曲线]。按“跨多个观察时点呈现的方向性变化”判断时间趋势是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my return cohorts] for time trend. Apply this definition — A directional pattern across repeated observations. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 两个日期只能观察一次变化。缺少重复周期时，短期波动与长期走势无法分开。

In the illustrated case — Two dates give one change. Without repeated periods, a temporary fluctuation cannot be separated from a trend.

[↑ 88.13](#88-13) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-100"></a>

### 构造日期 · DATE

[88.13　时间和留存 · Time and retention](project-88.md#s13)　·　`o18.100`

按年月日生成日期。<br>
Construct a calendar date.

![构造日期 · DATE](../06-编程与数据/18-表格分析/figures/18-100.png)

图例练习 · Illustration exercise<br>
Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 DATE 完成任务。重建A2， 标出引用范围和预期结果。<br>
Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use DATE. Recreate A2. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“时间和留存”这一步，用一个小例子说明构造日期。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show DATE in a small example for time and retention. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按年月日生成日期”用在[我的复借分组曲线]里。给出运用构造日期之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my return cohorts] — Construct a calendar date. Show before and after versions for DATE. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的复借分组曲线]。按“按年月日生成日期”判断构造日期是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my return cohorts] for DATE. Apply this definition — Construct a calendar date. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 避免文本歧义。

In the illustrated case — Avoids ambiguous strings.

[↑ 88.13](#88-13) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-101"></a>

### 提取年份 · YEAR

[88.13　时间和留存 · Time and retention](project-88.md#s13)　·　`o18.101`

日期所属年份。<br>
Year of a date.

![提取年份 · YEAR](../06-编程与数据/18-表格分析/figures/18-101.png)

图例练习 · Illustration exercise<br>
Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 YEAR 完成任务。取A2年份， 标出引用范围和预期结果。<br>
Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use YEAR. Extract A2 year. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“时间和留存”这一步，用一个小例子说明提取年份。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show YEAR in a small example for time and retention. Name a clue I can find in the result.

**中阶 · Intermediate**　把“日期所属年份”用在[我的复借分组曲线]里。给出运用提取年份之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my return cohorts] — Year of a date. Show before and after versions for YEAR. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的复借分组曲线]。按“日期所属年份”判断提取年份是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my return cohorts] for YEAR. Apply this definition — Year of a date. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 用于跨年分组。

In the illustrated case — Supports cross-year groups.

[↑ 88.13](#88-13) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-102"></a>

### 提取月份 · MONTH

[88.13　时间和留存 · Time and retention](project-88.md#s13)　·　`o18.102`

日期月份数字。<br>
Month number.

![提取月份 · MONTH](../06-编程与数据/18-表格分析/figures/18-102.png)

图例练习 · Illustration exercise<br>
Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 MONTH 完成任务。比较两月， 标出引用范围和预期结果。<br>
Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use MONTH. Compare months. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“时间和留存”这一步，用一个小例子说明提取月份。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show MONTH in a small example for time and retention. Name a clue I can find in the result.

**中阶 · Intermediate**　把“日期月份数字”用在[我的复借分组曲线]里。给出运用提取月份之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my return cohorts] — Month number. Show before and after versions for MONTH. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的复借分组曲线]。按“日期月份数字”判断提取月份是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my return cohorts] for MONTH. Apply this definition — Month number. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 跨月不可直接减日号。

In the illustrated case — Day numbers fail across months.

[↑ 88.13](#88-13) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-103"></a>

### 提取日号 · DAY

[88.13　时间和留存 · Time and retention](project-88.md#s13)　·　`o18.103`

当月第几日。<br>
Day of month.

![提取日号 · DAY](../06-编程与数据/18-表格分析/figures/18-103.png)

图例练习 · Illustration exercise<br>
Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 DAY 完成任务。解释B2日号， 标出引用范围和预期结果。<br>
Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use DAY. Interpret day of B2. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“时间和留存”这一步，用一个小例子说明提取日号。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show DAY in a small example for time and retention. Name a clue I can find in the result.

**中阶 · Intermediate**　把“当月第几日”用在[我的复借分组曲线]里。给出运用提取日号之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my return cohorts] — Day of month. Show before and after versions for DAY. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的复借分组曲线]。按“当月第几日”判断提取日号是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my return cohorts] for DAY. Apply this definition — Day of month. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 日号不是时长。

In the illustrated case — Not elapsed days.

[↑ 88.13](#88-13) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-104"></a>

### 星期序号 · WEEKDAY

[88.13　时间和留存 · Time and retention](project-88.md#s13)　·　`o18.104`

按规则返回周几。<br>
Weekday using specified convention.

![星期序号 · WEEKDAY](../06-编程与数据/18-表格分析/figures/18-104.png)

图例练习 · Illustration exercise<br>
Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 WEEKDAY 完成任务。以周一为一， 标出引用范围和预期结果。<br>
Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use WEEKDAY. Start at Monday one. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“时间和留存”这一步，用一个小例子说明星期序号。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show WEEKDAY in a small example for time and retention. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按规则返回周几”用在[我的复借分组曲线]里。给出运用星期序号之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my return cohorts] — Weekday using specified convention. Show before and after versions for WEEKDAY. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的复借分组曲线]。按“按规则返回周几”判断星期序号是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my return cohorts] for WEEKDAY. Apply this definition — Weekday using specified convention. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 起点影响编号。

In the illustrated case — Origin changes numbering.

[↑ 88.13](#88-13) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-105"></a>

### 月末日期 · EOMONTH

[88.13　时间和留存 · Time and retention](project-88.md#s13)　·　`o18.105`

偏移后月份末日。<br>
Last day of a shifted month.

![月末日期 · EOMONTH](../06-编程与数据/18-表格分析/figures/18-105.png)

图例练习 · Illustration exercise<br>
Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 EOMONTH 完成任务。求次月月末， 标出引用范围和预期结果。<br>
Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use EOMONTH. Find next month end. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“时间和留存”这一步，用一个小例子说明月末日期。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show EOMONTH in a small example for time and retention. Name a clue I can find in the result.

**中阶 · Intermediate**　把“偏移后月份末日”用在[我的复借分组曲线]里。给出运用月末日期之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my return cohorts] — Last day of a shifted month. Show before and after versions for EOMONTH. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的复借分组曲线]。按“偏移后月份末日”判断月末日期是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my return cohorts] for EOMONTH. Apply this definition — Last day of a shifted month. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 月份长短不同。

In the illustrated case — Month lengths vary.

[↑ 88.13](#88-13) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-106"></a>

### 整月偏移 · EDATE

[88.13　时间和留存 · Time and retention](project-88.md#s13)　·　`o18.106`

移动指定月份。<br>
Shift by whole months.

![整月偏移 · EDATE](../06-编程与数据/18-表格分析/figures/18-106.png)

图例练习 · Illustration exercise<br>
Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 EDATE 完成任务。给A2加一月， 标出引用范围和预期结果。<br>
Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use EDATE. Add one month to A2. Show the cell references and expected result.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“时间和留存”这一步，用一个小例子说明整月偏移。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show EDATE in a small example for time and retention. Name a clue I can find in the result.

**中阶 · Intermediate**　把“移动指定月份”用在[我的复借分组曲线]里。给出运用整月偏移之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my return cohorts] — Shift by whole months. Show before and after versions for EDATE. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的复借分组曲线]。按“移动指定月份”判断整月偏移是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my return cohorts] for EDATE. Apply this definition — Shift by whole months. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 月末可能需截短。

In the illustrated case — Short months clamp days.

[↑ 88.13](#88-13) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="88-14"></a>

## 88.14　图表和注释 · Chart design

**本节交付 · Deliverable**　图表注释稿 · annotated chart

[图表类型匹配 · Chart-type fit](#38-14) · [视觉编码 · Visual encoding](#01-06) · [图例 · Legend](#01-07) · [坐标轴标签 · Axis label](#04-15) · [坐标轴基线 · Axis baseline](#o18-9) · [双轴图 · Dual-axis chart](#o18-26)

<a id="38-14"></a>

### 图表类型匹配 · Chart-type fit

[88.14　图表和注释 · Chart design](project-88.md#s14)　·　`38.14`

根据数据结构和目的选择合适图形。<br>
Choosing the right graphic for the data structure and purpose.

![图表类型匹配 · Chart-type fit](figures/38-14.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“图表和注释”这一步，用一个小例子说明图表类型匹配。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show chart-type fit in a small example for chart design. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出图表注释稿，标出图表类型匹配的依据。原练习是“比较类别用条形图而非饼图”。写出迁移到图表和注释时必须改动的一个假设。

Use [my inputs] to produce this evidence — annotated chart. Mark an example of chart-type fit. Compare with the reference exercise “Use bar charts instead of pie charts for category comparison”. Which assumption changes for chart design?

**高阶 · Advanced**　请以分析工程师的视角审查[我的图表注释稿]。按“根据数据结构和目的选择合适图形”判断图表类型匹配是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my annotated chart] for chart-type fit. Apply this definition — Choosing the right graphic for the data structure and purpose. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　饼图难以精确比较多个扇区大小。

Pie slices are hard to compare precisely when there are many categories.

[↑ 88.14](#88-14) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="01-06"></a>

### 视觉编码 · Visual encoding

[88.14　图表和注释 · Chart design](project-88.md#s14)　·　`01.06`

用位置、长度或形状等属性表达数据。<br>
Representing data through position, length or shape.

![视觉编码 · Visual encoding](figures/01-06.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“图表和注释”这一步，用一个小例子说明视觉编码。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show visual encoding in a small example for chart design. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出图表注释稿，标出视觉编码的依据。原练习是“把数量映射为共用零点的长度，把类别另用符号表示”。写出迁移到图表和注释时必须改动的一个假设。

Use [my inputs] to produce this evidence — annotated chart. Mark an example of visual encoding. Compare with the reference exercise “Map quantities to lengths on a common baseline and categories to symbols”. Which assumption changes for chart design?

**高阶 · Advanced**　请以分析工程师的视角审查[我的图表注释稿]。按“用位置、长度或形状等属性表达数据”判断视觉编码是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my annotated chart] for visual encoding. Apply this definition — Representing data through position, length or shape. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　用同一视觉属性同时表示两种含义容易误读。

Using the same channel for different meanings invites confusion.

[↑ 88.14](#88-14) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="01-07"></a>

### 图例 · Legend

[88.14　图表和注释 · Chart design](project-88.md#s14)　·　`01.07`

说明地图符号含义的对照表。<br>
Key explaining map symbols.

![图例 · Legend](figures/01-07.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“图表和注释”这一步，用一个小例子说明图例。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show legend in a small example for chart design. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出图表注释稿，标出图例的依据。原练习是“在角落放图例并逐项对应符号”。写出迁移到图表和注释时必须改动的一个假设。

Use [my inputs] to produce this evidence — annotated chart. Mark an example of legend. Compare with the reference exercise “Place a legend in the corner matching each symbol”. Which assumption changes for chart design?

**高阶 · Advanced**　请以分析工程师的视角审查[我的图表注释稿]。按“说明地图符号含义的对照表”判断图例是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my annotated chart] for legend. Apply this definition — Key explaining map symbols. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有图例读者猜不出符号代表什么。

Without a legend readers cannot decode the symbols.

[↑ 88.14](#88-14) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="04-15"></a>

### 坐标轴标签 · Axis label

[88.14　图表和注释 · Chart design](project-88.md#s14)　·　`04.15`

图表横纵轴所代表的变量与单位。<br>
Variables and units shown on chart axes.

![坐标轴标签 · Axis label](figures/04-15.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“图表和注释”这一步，用一个小例子说明坐标轴标签。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show axis label in a small example for chart design. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出图表注释稿，标出坐标轴标签的依据。原练习是“给每个轴加上变量名单位和测量工具”。写出迁移到图表和注释时必须改动的一个假设。

Use [my inputs] to produce this evidence — annotated chart. Mark an example of axis label. Compare with the reference exercise “Add variable name unit and instrument to each axis”. Which assumption changes for chart design?

**高阶 · Advanced**　请以分析工程师的视角审查[我的图表注释稿]。按“图表横纵轴所代表的变量与单位”判断坐标轴标签是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my annotated chart] for axis label. Apply this definition — Variables and units shown on chart axes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　缺单位的图让审稿人无法复现数值含义。

Missing units prevent reviewers from interpreting values.

[↑ 88.14](#88-14) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-9"></a>

### 坐标轴基线 · Axis baseline

[88.14　图表和注释 · Chart design](project-88.md#s14)　·　`o18.9`

柱形长度开始计算的参照数值。<br>
The reference value from which bar lengths start.

![坐标轴基线 · Axis baseline](../06-编程与数据/18-表格分析/figures/18-09.png)

图例练习 · Illustration exercise<br>
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 做并列柱图说明。零基线，标率与分母，避免双轴。<br>
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Specify paired bars. Use zero baseline, rates and bases without dual axes.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“图表和注释”这一步，用一个小例子说明坐标轴基线。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show axis baseline in a small example for chart design. Name a clue I can find in the result.

**中阶 · Intermediate**　把“柱形长度开始计算的参照数值”用在[我的图表注释稿]里。给出运用坐标轴基线之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my annotated chart] — The reference value from which bar lengths start. Show before and after versions for axis baseline. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的图表注释稿]。按“柱形长度开始计算的参照数值”判断坐标轴基线是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my annotated chart] for axis baseline. Apply this definition — The reference value from which bar lengths start. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 相同高度差需要相同比例尺。不同渠道可能触达同一人。

In the illustrated case — Equal visual distances require a common scale. Channels may reach the same person.

[↑ 88.14](#88-14) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="o18-26"></a>

### 双轴图 · Dual-axis chart

[88.14　图表和注释 · Chart design](project-88.md#s14)　·　`o18.26`

同一图上使用两套尺度，视觉相关需谨慎解释。<br>
Two scales share a chart and may suggest misleading associations.

![双轴图 · Dual-axis chart](../06-编程与数据/18-表格分析/figures/18-26.png)

图例练习 · Illustration exercise<br>
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。草拟次数和正确率图。 比较双轴与上下两图，标出尺度造成的假关联。<br>
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Sketch attempts and accuracy. Compare dual axes with aligned panels and flag misleading alignment.

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“图表和注释”这一步，用一个小例子说明双轴图。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show dual-axis chart in a small example for chart design. Name a clue I can find in the result.

**中阶 · Intermediate**　把“同一图上使用两套尺度，视觉相关需谨慎解释”用在[我的图表注释稿]里。给出运用双轴图之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my annotated chart] — Two scales share a chart and may suggest misleading associations. Show before and after versions for dual-axis chart. Mark one change and explain how to check it.

**高阶 · Advanced**　请以分析工程师的视角审查[我的图表注释稿]。按“同一图上使用两套尺度，视觉相关需谨慎解释”判断双轴图是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my annotated chart] for dual-axis chart. Apply this definition — Two scales share a chart and may suggest misleading associations. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 两套刻度可人为制造同步变化的印象。

In the illustrated case — Independent scales can create apparent co-movement.

[↑ 88.14](#88-14) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="88-15"></a>

## 88.15　仪表盘与下钻 · Drill-down

**本节交付 · Deliverable**　筛选后原始明细 · filtered rows

[下钻 · Drill-down](#t88-05) · [用户仪表盘 · User dashboard](#x37-7b) · [空状态 · Empty state](#37-08) · [断点策略 · Breakpoint strategy](#37-09) · [组件变体 · Component variant](#37-10) · [图表转述 · Chart transcription](#56-02) · [对比度 · Contrast ratio](#56-07)

<a id="t88-05"></a>

### 下钻 · Drill-down

[88.15　仪表盘与下钻 · Drill-down](project-88.md#s15)　·　`T88.05`

从汇总逐级进入组成明细。<br>
Move from totals into underlying detail.

![下钻 · Drill-down](figures/px-88-05.png)

月份 → 周 → 借阅 · Month → Week → Loan

**初阶 · Beginner**　建立可追溯的借阅运营看板。用“月份 → 周 → 借阅”演示下钻，让我指出在哪一步可以看出效果。

Build a traceable lending dashboard. Show drill-down with “Month → Week → Loan”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对仪表盘与下钻，把“月份 → 周 → 借阅”换成[我的材料]里的例子。保留下钻的关键关系，做出筛选后原始明细并标一处可能失败的地方。

For drill-down, adapt “Month → Week → Loan” to [my material]. Show how drill-down works in the new case. Produce this evidence — filtered rows. Mark one possible failure.

**高阶 · Advanced**　作为分析工程师，审查[我的筛选后原始明细]中的下钻。已知“要保留上一层筛选条件”。从月切到周再到明细，保留站点筛选。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an analytics engineer, review drill-down in [my filtered rows]. Use this criterion — Preserve parent filters. Preserve the site filter from month to week to records. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　要保留上一层筛选条件。

Preserve parent filters.

[↑ 88.15](#88-15) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-7b"></a>

### 用户仪表盘 · User dashboard

[88.15　仪表盘与下钻 · Drill-down](project-88.md#s15)　·　`x37-7b`

面向终端用户的个人数据视图。<br>
Personal data view for end users.

![用户仪表盘 · User dashboard](figures/x37-7b.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。以仪表盘与下钻为例，用两句话对比“用户仪表盘 / 管理后台”。哪一处体现用户仪表盘？

Build a traceable lending dashboard. Contrast “User dashboard / Admin dashboard” in drill-down in two sentences. Point to user dashboard.

**中阶 · Intermediate**　为仪表盘与下钻做一份筛选后原始明细。把[我的材料]按“用户仪表盘 / 管理后台”分列，标出需要同时考虑两者的地方。

Produce this evidence for drill-down — filtered rows. Sort [my material] under “User dashboard / Admin dashboard”. Flag a decision that needs both.

**高阶 · Advanced**　作为分析工程师复核[我的筛选后原始明细]。如果把“用户仪表盘 / 管理后台”混用，哪项判断会变？用一个边界例、一项可观察证据解释用户仪表盘的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my filtered rows]. Which decision changes if “User dashboard / Admin dashboard” are confused? Give a borderline case, an observable test for user dashboard and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　用户仪表盘 / 管理后台。不同角色的可见范围和允许操作需要分开验证。

User dashboard / Admin dashboard. Role visibility and allowed actions require separate checks.

[↑ 88.15](#88-15) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-08"></a>

### 空状态 · Empty state

[88.15　仪表盘与下钻 · Drill-down](project-88.md#s15)　·　`37.08`

列表没有数据时告诉用户下一步做什么。<br>
Tell users what to do next when a list has no data.

![空状态 · Empty state](figures/37-08.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“仪表盘与下钻”这一步，用一个小例子说明空状态。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show empty state in a small example for drill-down. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出筛选后原始明细，标出空状态的依据。原练习是“在新建项目页给出创建按钮和示例”。写出迁移到仪表盘与下钻时必须改动的一个假设。

Use [my inputs] to produce this evidence — filtered rows. Mark an example of empty state. Compare with the reference exercise “Offer a create button and sample on the new project page”. Which assumption changes for drill-down?

**高阶 · Advanced**　请以分析工程师的视角审查[我的筛选后原始明细]。按“列表没有数据时告诉用户下一步做什么”判断空状态是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my filtered rows] for empty state. Apply this definition — Tell users what to do next when a list has no data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　空白屏幕会让用户以为系统故障。

A blank screen looks like a system failure.

[↑ 88.15](#88-15) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-09"></a>

### 断点策略 · Breakpoint strategy

[88.15　仪表盘与下钻 · Drill-down](project-88.md#s15)　·　`37.09`

依据内容重排而非设备宽度调整布局。<br>
Rearrange content based on its needs rather than device width.

![断点策略 · Breakpoint strategy](figures/37-09.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“仪表盘与下钻”这一步，用一个小例子说明断点策略。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show breakpoint strategy in a small example for drill-down. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出筛选后原始明细，标出断点策略的依据。原练习是“测量各模块最小可读宽度再设断点”。写出迁移到仪表盘与下钻时必须改动的一个假设。

Use [my inputs] to produce this evidence — filtered rows. Mark an example of breakpoint strategy. Compare with the reference exercise “Measure minimum readable width of each module before setting breakpoints”. Which assumption changes for drill-down?

**高阶 · Advanced**　请以分析工程师的视角审查[我的筛选后原始明细]。按“依据内容重排而非设备宽度调整布局”判断断点策略是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my filtered rows] for breakpoint strategy. Apply this definition — Rearrange content based on its needs rather than device width. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　照搬手机平板桌面三档会浪费空间。

Copying phone tablet desktop tiers wastes space.

[↑ 88.15](#88-15) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-10"></a>

### 组件变体 · Component variant

[88.15　仪表盘与下钻 · Drill-down](project-88.md#s15)　·　`37.10`

同一控件在不同状态下的外观集合。<br>
All visual states of the same control.

![组件变体 · Component variant](figures/37-10.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“仪表盘与下钻”这一步，用一个小例子说明组件变体。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show component variant in a small example for drill-down. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出筛选后原始明细，标出组件变体的依据。原练习是“为按钮定义默认悬停禁用加载四态”。写出迁移到仪表盘与下钻时必须改动的一个假设。

Use [my inputs] to produce this evidence — filtered rows. Mark an example of component variant. Compare with the reference exercise “Define default hover disabled loading states for the button”. Which assumption changes for drill-down?

**高阶 · Advanced**　请以分析工程师的视角审查[我的筛选后原始明细]。按“同一控件在不同状态下的外观集合”判断组件变体是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my filtered rows] for component variant. Apply this definition — All visual states of the same control. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只画正常态会让开发自行猜测异常样式。

Drawing only normal state forces developers to guess error styles.

[↑ 88.15](#88-15) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-02"></a>

### 图表转述 · Chart transcription

[88.15　仪表盘与下钻 · Drill-down](project-88.md#s15)　·　`56.02`

把图表数据改写成文字。<br>
Rewriting chart data as text.

![图表转述 · Chart transcription](figures/56-02.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“仪表盘与下钻”这一步，用一个小例子说明图表转述。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show chart transcription in a small example for drill-down. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出筛选后原始明细，标出图表转述的依据。原练习是“列出标题、坐标轴和关键数值”。写出迁移到仪表盘与下钻时必须改动的一个假设。

Use [my inputs] to produce this evidence — filtered rows. Mark an example of chart transcription. Compare with the reference exercise “List the title, axes, and key values”. Which assumption changes for drill-down?

**高阶 · Advanced**　请以分析工程师的视角审查[我的筛选后原始明细]。按“把图表数据改写成文字”判断图表转述是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my filtered rows] for chart transcription. Apply this definition — Rewriting chart data as text. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看图形会漏掉趋势与异常。

Reading only the graphic misses trends and outliers.

[↑ 88.15](#88-15) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-07"></a>

### 对比度 · Contrast ratio

[88.15　仪表盘与下钻 · Drill-down](project-88.md#s15)　·　`56.07`

依据两种颜色的相对亮度计算的比值。<br>
Ratio computed from the relative luminances of two colors.

![对比度 · Contrast ratio](figures/56-07.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“仪表盘与下钻”这一步，用一个小例子说明对比度。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show contrast ratio in a small example for drill-down. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出筛选后原始明细，标出对比度的依据。原练习是“比较同一背景上两种文字颜色，记录实测比值”。写出迁移到仪表盘与下钻时必须改动的一个假设。

Use [my inputs] to produce this evidence — filtered rows. Mark an example of contrast ratio. Compare with the reference exercise “Compare two text colors on one background and record measured ratios”. Which assumption changes for drill-down?

**高阶 · Advanced**　请以分析工程师的视角审查[我的筛选后原始明细]。按“依据两种颜色的相对亮度计算的比值”判断对比度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my filtered rows] for contrast ratio. Apply this definition — Ratio computed from the relative luminances of two colors. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　低对比让弱视者费力辨认。

Low contrast strains low-vision readers.

[↑ 88.15](#88-15) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="88-16"></a>

## 88.16　查询与性能 · Query performance

**本节交付 · Deliverable**　查询计时表 · query timings

[时间复杂度 · Time complexity](#06-02) · [倒排索引 · Inverted index](#t69-02) · [批处理 · Batch processing](#x11-3a) · [实时处理 · Real-time processing](#x11-3b)

<a id="06-02"></a>

### 时间复杂度 · Time complexity

[88.16　查询与性能 · Query performance](project-88.md#s16)　·　`06.02`

输入规模增长时运行步数的增长趋势。<br>
How operation count grows with input size.

![时间复杂度 · Time complexity](figures/06-02.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“查询与性能”这一步，用一个小例子说明时间复杂度。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show time complexity in a small example for query performance. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出查询计时表，标出时间复杂度的依据。原练习是“分别统计输入翻倍后两种实现的主要操作次数，解释增长阶”。写出迁移到查询与性能时必须改动的一个假设。

Use [my inputs] to produce this evidence — query timings. Mark an example of time complexity. Compare with the reference exercise “Count dominant operations when input doubles in two implementations and explain the growth order”. Which assumption changes for query performance?

**高阶 · Advanced**　请以分析工程师的视角审查[我的查询计时表]。按“输入规模增长时运行步数的增长趋势”判断时间复杂度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my query timings] for time complexity. Apply this definition — How operation count grows with input size. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看常数忽略阶数会在大数据量下误判性能。

Ignoring growth class misjudges performance at scale.

[↑ 88.16](#88-16) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="t69-02"></a>

### 倒排索引 · Inverted index

[88.16　查询与性能 · Query performance](project-88.md#s16)　·　`T69.02`

从词项反查含它的文档。<br>
Map a term to matching documents.

![倒排索引 · Inverted index](figures/px-69-02.png)

关键词 → 文档号 → 定位 · Map → 2, 5 → Passage

**初阶 · Beginner**　建立可追溯的借阅运营看板。用“关键词 → 文档号 → 定位”演示倒排索引，让我指出在哪一步可以看出效果。

Build a traceable lending dashboard. Show inverted index with “Map → 2, 5 → Passage”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对查询与性能，把“关键词 → 文档号 → 定位”换成[我的材料]里的例子。保留倒排索引的关键关系，做出查询计时表并标一处可能失败的地方。

For query performance, adapt “Map → 2, 5 → Passage” to [my material]. Show how inverted index works in the new case. Produce this evidence — query timings. Mark one possible failure.

**高阶 · Advanced**　作为分析工程师，审查[我的查询计时表]中的倒排索引。已知“检索速度和结果相关性须分开测”。手工为三段文字建词到段号的表。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an analytics engineer, review inverted index in [my query timings]. Use this criterion — Test speed and relevance separately. Build a term-to-passage table for three paragraphs. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　检索速度和结果相关性须分开测。

Test speed and relevance separately.

[↑ 88.16](#88-16) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-3a"></a>

### 批处理 · Batch processing

[88.16　查询与性能 · Query performance](project-88.md#s16)　·　`x11-3a`

一次集中处理大量同类数据。<br>
Processes many similar items together at once.

![批处理 · Batch processing](figures/x11-3a.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。以查询与性能为例，用两句话对比“批处理 / 实时处理”。哪一处体现批处理？

Build a traceable lending dashboard. Contrast “Batch processing / Real-time processing” in query performance in two sentences. Point to batch processing.

**中阶 · Intermediate**　为查询与性能做一份查询计时表。把[我的材料]按“批处理 / 实时处理”分列，标出需要同时考虑两者的地方。

Produce this evidence for query performance — query timings. Sort [my material] under “Batch processing / Real-time processing”. Flag a decision that needs both.

**高阶 · Advanced**　作为分析工程师复核[我的查询计时表]。如果把“批处理 / 实时处理”混用，哪项判断会变？用一个边界例、一项可观察证据解释批处理的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my query timings]. Which decision changes if “Batch processing / Real-time processing” are confused? Give a borderline case, an observable test for batch processing and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　批处理 / 实时处理。批次大小会影响等待时间和处理开销。

Batch processing / Real-time processing. Batch size affects waiting time and overhead.

[↑ 88.16](#88-16) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-3b"></a>

### 实时处理 · Real-time processing

[88.16　查询与性能 · Query performance](project-88.md#s16)　·　`x11-3b`

来一条立刻处理一条。<br>
Handles each item immediately as it arrives.

![实时处理 · Real-time processing](figures/x11-3b.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。以查询与性能为例，用两句话对比“实时处理 / 批处理”。哪一处体现实时处理？

Build a traceable lending dashboard. Contrast “Real-time processing / Batch processing” in query performance in two sentences. Point to real-time processing.

**中阶 · Intermediate**　为查询与性能做一份查询计时表。把[我的材料]按“实时处理 / 批处理”分列，标出需要同时考虑两者的地方。

Produce this evidence for query performance — query timings. Sort [my material] under “Real-time processing / Batch processing”. Flag a decision that needs both.

**高阶 · Advanced**　作为分析工程师复核[我的查询计时表]。如果把“实时处理 / 批处理”混用，哪项判断会变？用一个边界例、一项可观察证据解释实时处理的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my query timings]. Which decision changes if “Real-time processing / Batch processing” are confused? Give a borderline case, an observable test for real-time processing and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　实时处理 / 批处理。批次大小会影响等待时间和处理开销。

Real-time processing / Batch processing. Batch size affects waiting time and overhead.

[↑ 88.16](#88-16) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="88-17"></a>

## 88.17　对账与发布 · Reconcile and release

**本节交付 · Deliverable**　独立手算结果 · manual audit

[勾稽关系 · Cross-check relationship](#53-05) · [用户验收测试 · UAT](#t70-04) · [并行运行 · Parallel run](#t70-05) · [流水线门禁 · Pipeline gate](#40-03)

<a id="53-05"></a>

### 勾稽关系 · Cross-check relationship

[88.17　对账与发布 · Reconcile and release](project-88.md#s17)　·　`53.05`

报表之间必须成立的数学联系。<br>
The mathematical links that must hold between statements.

![勾稽关系 · Cross-check relationship](figures/53-05.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“对账与发布”这一步，用一个小例子说明勾稽关系。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show cross-check relationship in a small example for reconcile and release. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出独立手算结果，标出勾稽关系的依据。原练习是“比较现金流量表期末余额与资产负债表对应口径”。写出迁移到对账与发布时必须改动的一个假设。

Use [my inputs] to produce this evidence — manual audit. Mark an example of cross-check relationship. Compare with the reference exercise “Compare ending cash with the matching balance sheet amount on a consistent basis”. Which assumption changes for reconcile and release?

**高阶 · Advanced**　请以分析工程师的视角审查[我的独立手算结果]。按“报表之间必须成立的数学联系”判断勾稽关系是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my manual audit] for cross-check relationship. Apply this definition — The mathematical links that must hold between statements. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　差异可能来自期间、范围或列报口径，先做调节再调查。

Periods, scope and presentation can differ. Reconcile before drawing conclusions.

[↑ 88.17](#88-17) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="t70-04"></a>

### 用户验收测试 · UAT

[88.17　对账与发布 · Reconcile and release](project-88.md#s17)　·　`T70.04`

业务使用者按真实任务检验系统。<br>
Business users verify actual task outcomes.

![用户验收测试 · UAT](figures/px-70-04.png)

用户 → 收货 → 签收 · Clerk → Receive → Sign-off

**初阶 · Beginner**　建立可追溯的借阅运营看板。用“用户 → 收货 → 签收”演示用户验收测试，让我指出在哪一步可以看出效果。

Build a traceable lending dashboard. Show UAT with “Clerk → Receive → Sign-off”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对对账与发布，把“用户 → 收货 → 签收”换成[我的材料]里的例子。保留用户验收测试的关键关系，做出独立手算结果并标一处可能失败的地方。

For reconcile and release, adapt “Clerk → Receive → Sign-off” to [my material]. Show how UAT works in the new case. Produce this evidence — manual audit. Mark one possible failure.

**高阶 · Advanced**　作为分析工程师，审查[我的独立手算结果]中的用户验收测试。已知“技术通过不能回答流程是否好用”。让实际收货岗位独立录入一次部分到货。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an analytics engineer, review UAT in [my manual audit]. Use this criterion — Technical tests cannot establish workflow fit. Ask a receiver to record a partial receipt unassisted. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　技术通过不能回答流程是否好用。

Technical tests cannot establish workflow fit.

[↑ 88.17](#88-17) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="t70-05"></a>

### 并行运行 · Parallel run

[88.17　对账与发布 · Reconcile and release](project-88.md#s17)　·　`T70.05`

新旧流程短期处理同一批样例。<br>
Run old and new processes side by side.

![并行运行 · Parallel run](figures/px-70-05.png)

同批 → 两套表 → 差异 · Batch → A + B → Diff

**初阶 · Beginner**　建立可追溯的借阅运营看板。用“同批 → 两套表 → 差异”演示并行运行，让我指出在哪一步可以看出效果。

Build a traceable lending dashboard. Show parallel run with “Batch → A + B → Diff”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对对账与发布，把“同批 → 两套表 → 差异”换成[我的材料]里的例子。保留并行运行的关键关系，做出独立手算结果并标一处可能失败的地方。

For reconcile and release, adapt “Batch → A + B → Diff” to [my material]. Show how parallel run works in the new case. Produce this evidence — manual audit. Mark one possible failure.

**高阶 · Advanced**　作为分析工程师，审查[我的独立手算结果]中的并行运行。已知“同批数据便于发现迁移遗漏”。给新旧系统同一张冲销单，核对余额。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an analytics engineer, review parallel run in [my manual audit]. Use this criterion — Matched batches reveal migration gaps. Post the same reversal to both systems and reconcile. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　同批数据便于发现迁移遗漏。

Matched batches reveal migration gaps.

[↑ 88.17](#88-17) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-03"></a>

### 流水线门禁 · Pipeline gate

[88.17　对账与发布 · Reconcile and release](project-88.md#s17)　·　`40.03`

阻止不合格构建进入下一步的检查点。<br>
A checkpoint that blocks an unqualified build from advancing.

![流水线门禁 · Pipeline gate](figures/40-03.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“对账与发布”这一步，用一个小例子说明流水线门禁。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show pipeline gate in a small example for reconcile and release. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出独立手算结果，标出流水线门禁的依据。原练习是“把失败测试设为阻断合并的强制条件”。写出迁移到对账与发布时必须改动的一个假设。

Use [my inputs] to produce this evidence — manual audit. Mark an example of pipeline gate. Compare with the reference exercise “Make failed tests a mandatory condition blocking merge”. Which assumption changes for reconcile and release?

**高阶 · Advanced**　请以分析工程师的视角审查[我的独立手算结果]。按“阻止不合格构建进入下一步的检查点”判断流水线门禁是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my manual audit] for pipeline gate. Apply this definition — A checkpoint that blocks an unqualified build from advancing. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　跳过门禁会把缺陷带入生产并扩大修复范围。

Skipping gates lets defects reach production and widen the fix scope.

[↑ 88.17](#88-17) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="88-18"></a>

## 88.18　告警和变更 · Monitoring and change

**本节交付 · Deliverable**　断流告警和处理单 · stale data response

[告警阈值 · Alert threshold](#40-05) · [事后复盘 · Post-incident review](#40-07) · [数据漂移 · Data drift](#x38-6a) · [概念漂移 · Concept drift](#x38-6b) · [变更日志 · Changelog](#05-14)

<a id="40-05"></a>

### 告警阈值 · Alert threshold

[88.18　告警和变更 · Monitoring and change](project-88.md#s18)　·　`40.05`

触发通知的指标临界值。<br>
The metric boundary that triggers a notification.

![告警阈值 · Alert threshold](figures/40-05.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“告警和变更”这一步，用一个小例子说明告警阈值。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show alert threshold in a small example for monitoring and change. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出断流告警和处理单，标出告警阈值的依据。原练习是“按业务影响而非机器数量设定阈值”。写出迁移到告警和变更时必须改动的一个假设。

Use [my inputs] to produce this evidence — stale data response. Mark an example of alert threshold. Compare with the reference exercise “Set thresholds by business impact rather than machine count”. Which assumption changes for monitoring and change?

**高阶 · Advanced**　请以分析工程师的视角审查[我的断流告警和处理单]。按“触发通知的指标临界值”判断告警阈值是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my stale data response] for alert threshold. Apply this definition — The metric boundary that triggers a notification. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看CPU会漏掉慢查询造成的用户卡顿。

Watching only CPU misses user lag caused by slow queries.

[↑ 88.18](#88-18) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-07"></a>

### 事后复盘 · Post-incident review

[88.18　告警和变更 · Monitoring and change](project-88.md#s18)　·　`40.07`

事故结束后分析原因与改进措施。<br>
Analyzing causes and improvements after an incident ends.

![事后复盘 · Post-incident review](figures/40-07.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“告警和变更”这一步，用一个小例子说明事后复盘。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show post-incident review in a small example for monitoring and change. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出断流告警和处理单，标出事后复盘的依据。原练习是“让当事工程师陈述时间线再讨论对策”。写出迁移到告警和变更时必须改动的一个假设。

Use [my inputs] to produce this evidence — stale data response. Mark an example of post-incident review. Compare with the reference exercise “Have the involved engineer present the timeline before discussing actions”. Which assumption changes for monitoring and change?

**高阶 · Advanced**　请以分析工程师的视角审查[我的断流告警和处理单]。按“事故结束后分析原因与改进措施”判断事后复盘是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my stale data response] for post-incident review. Apply this definition — Analyzing causes and improvements after an incident ends. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　先追责会让关键细节在复盘中被隐瞒。

Assigning blame first hides critical details during review.

[↑ 88.18](#88-18) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="x38-6a"></a>

### 数据漂移 · Data drift

[88.18　告警和变更 · Monitoring and change](project-88.md#s18)　·　`x38-6a`

线上输入分布随时间偏离训练期。<br>
Live input distribution shifts away from training period.

![数据漂移 · Data drift](figures/x38-6a.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。以告警和变更为例，用两句话对比“数据漂移 / 概念漂移”。哪一处体现数据漂移？

Build a traceable lending dashboard. Contrast “Data drift / Concept drift” in monitoring and change in two sentences. Point to data drift.

**中阶 · Intermediate**　为告警和变更做一份断流告警和处理单。把[我的材料]按“数据漂移 / 概念漂移”分列，标出需要同时考虑两者的地方。

Produce this evidence for monitoring and change — stale data response. Sort [my material] under “Data drift / Concept drift”. Flag a decision that needs both.

**高阶 · Advanced**　作为分析工程师复核[我的断流告警和处理单]。如果把“数据漂移 / 概念漂移”混用，哪项判断会变？用一个边界例、一项可观察证据解释数据漂移的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my stale data response]. Which decision changes if “Data drift / Concept drift” are confused? Give a borderline case, an observable test for data drift and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　数据漂移 / 概念漂移。输入分布改变未必表示输入与结果之间的关系变化。

Data drift / Concept drift. A shifted input distribution need not mean a changed outcome relationship.

[↑ 88.18](#88-18) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="x38-6b"></a>

### 概念漂移 · Concept drift

[88.18　告警和变更 · Monitoring and change](project-88.md#s18)　·　`x38-6b`

标签与特征的真实关系发生变化。<br>
The true relationship between features and label changes.

![概念漂移 · Concept drift](figures/x38-6b.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。以告警和变更为例，用两句话对比“概念漂移 / 数据漂移”。哪一处体现概念漂移？

Build a traceable lending dashboard. Contrast “Concept drift / Data drift” in monitoring and change in two sentences. Point to concept drift.

**中阶 · Intermediate**　为告警和变更做一份断流告警和处理单。把[我的材料]按“概念漂移 / 数据漂移”分列，标出需要同时考虑两者的地方。

Produce this evidence for monitoring and change — stale data response. Sort [my material] under “Concept drift / Data drift”. Flag a decision that needs both.

**高阶 · Advanced**　作为分析工程师复核[我的断流告警和处理单]。如果把“概念漂移 / 数据漂移”混用，哪项判断会变？用一个边界例、一项可观察证据解释概念漂移的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my stale data response]. Which decision changes if “Concept drift / Data drift” are confused? Give a borderline case, an observable test for concept drift and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　概念漂移 / 数据漂移。输入分布改变未必表示输入与结果之间的关系变化。

Concept drift / Data drift. A shifted input distribution need not mean a changed outcome relationship.

[↑ 88.18](#88-18) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-14"></a>

### 变更日志 · Changelog

[88.18　告警和变更 · Monitoring and change](project-88.md#s18)　·　`05.14`

每次版本更新对用户可见的改动说明。<br>
User-visible change notes for each release.

![变更日志 · Changelog](figures/05-14.png)

**初阶 · Beginner**　建立可追溯的借阅运营看板。在“告警和变更”这一步，用一个小例子说明变更日志。指出我能在成品中找到的线索。

Build a traceable lending dashboard. Show changelog in a small example for monitoring and change. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出断流告警和处理单，标出变更日志的依据。原练习是“在应用商店更新页列出新增与修复项”。写出迁移到告警和变更时必须改动的一个假设。

Use [my inputs] to produce this evidence — stale data response. Mark an example of changelog. Compare with the reference exercise “List new and fixed items on the store update page”. Which assumption changes for monitoring and change?

**高阶 · Advanced**　请以分析工程师的视角审查[我的断流告警和处理单]。按“每次版本更新对用户可见的改动说明”判断变更日志是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an analytics engineer, review [my stale data response] for changelog. Apply this definition — User-visible change notes for each release. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　用户不知道改了什么就不会重新打开。

Users who see no changes won’t reopen the app.

[↑ 88.18](#88-18) · [项目 · Project](project-88.md) · [总目录 · All studios](PROJECTS.md)

[88　数据分析平台 · Data analytics platform](project-88.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p88)

[88.01–88.18](cards-88-1.md)
