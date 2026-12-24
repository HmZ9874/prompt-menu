<a id="start"></a>

# 88　数据分析平台 · Data analytics platform

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C626　高管经营例会数据包 · Executive performance review](prompts/cases-07.md#c626)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-07.md#c626)

> 把[经营报表]改写成异常、解释、待决事项和追踪指标。
>
> Turn [report] into exceptions, explanations, decisions and follow-up.

[61–90 总目录 · Projects](PROJECTS.md)　/　[验收 · Test](#check)　/　[课程 · Courses](#study)　/　[术语菜单 · Menu](#menu)

**建立可追溯的借阅运营看板 · Build a traceable lending dashboard**

18 个小分区 · units　/　116 张图解卡 · illustrated cards　/　[88.01–88.18](cards-88-1.md)

## 从零到交付 · From scratch to handover

1. **备料 · Prepare**　准备六笔虚构借阅，含一笔取消、一人多借和一次迟还。说明每行是什么。<br>
   Create six mock loans with a cancellation, repeat borrower and late return. Define row grain.

2. **试作 · Prototype**　从原始表生成清洗层、按周统计和可筛选页面，保留返回原始行的入口。<br>
   Build a clean layer, weekly roll-up and filtered view with a path back to rows.

3. **测试 · Test**　过滤到无借阅的一周，区分零、无记录与未刷新。任选一周独立复算人数和笔数。<br>
   Filter to an empty week. Distinguish zero, absent and stale data. Recompute people and loans independently.

4. **交付 · Deliver**　指标字典、数据模型、仪表盘、刷新日志、权限与异常处理单<br>
   metric dictionary, model, dashboard, refresh log, access and exception process

## 三档项目提示词 · Project prompts

**初阶 · Beginner**　我是新手，想建立可追溯的借阅运营看板。准备六笔虚构借阅，含一笔取消、一人多借和一次迟还。说明每行是什么。带我做第一个样例，标出需要我提供的材料。

I am new to this. Help me with this goal — Build a traceable lending dashboard. Create six mock loans with a cancellation, repeat borrower and late return. Define row grain. Walk through the first example and identify inputs I need to supply.

**中阶 · Intermediate**　根据[我的初稿]，从原始表生成清洗层、按周统计和可筛选页面，保留返回原始行的入口。逐步列出输入、操作、预期结果，说明哪一步能交给别人独立试用。

Use [my draft]. Build a clean layer, weekly roll-up and filtered view with a path back to rows. List inputs, actions and expected results. Identify when an independent tester can start.

**高阶 · Advanced**　你是分析工程师，请复核[试作与原始记录]。过滤到无借阅的一周，区分零、无记录与未刷新。任选一周独立复算人数和笔数。再考虑一个变化——六行借阅人为甲甲乙丙丙丁，最后一笔取消。解释为什么这样测试，区分预测和实测，列出通过、返工或暂停的依据。验收材料包括指标字典、数据模型、仪表盘、刷新日志、权限与异常处理单。

Act as an analytics engineer. Review [prototype and raw notes]. Filter to an empty week. Distinguish zero, absent and stale data. Recompute people and loans independently. Add a stress case — Borrowers A A B C C D, last loan cancelled. Justify the test, separate predictions from observations and define acceptance, revision and stop criteria. Review metric dictionary, model, dashboard, refresh log, access and exception process.

**专业判断 · Professional reasoning**　按笔评估流程与按人评估覆盖需要不同分母。看板应让使用者回查行级证据。

Process volume and reach need different denominators. Row-level drill-through makes them auditable.

<a id="check"></a>

## 换一个条件 · Change one condition

**练习情境 · Scenario**　六行借阅人为甲甲乙丙丙丁，最后一笔取消 · Borrowers A A B C C D, last loan cancelled

<details><summary>先自己推演，再看参考答案 · Try first, then reveal the worked answer</summary>

有效 5 笔，独立借阅人 3 位。若一笔迟还，以全部有效借阅为分母得到 20%。

Five valid loans and three borrowers. With one late loan, the share among all valid loans is 20%.

**为什么 · Why**　按笔评估流程与按人评估覆盖需要不同分母。看板应让使用者回查行级证据。 · Process volume and reach need different denominators. Row-level drill-through makes them auditable.

</details>

<a id="study"></a>

## 课程与论文怎样改变做法 · From teaching and research to practice

- [华盛顿大学 CSE442 交互可视化 · University of Washington CSE442](https://courses.cs.washington.edu/courses/cse442/26wi/a3.html)
- [加州大学伯克利分校 Data 8 · 配套开放教材 / UC Berkeley Data 8 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)
- [加州大学伯克利分校 · Data 8 课程大纲 / UC Berkeley · Data 8 syllabus](https://data8.org/su26/syllabus/)

把交互可视化作业与数据推断结合。给同伴一个业务问题和一张可筛选图表，观察其复原分母和筛选条件的过程。

Combine interactive visualisation with inference. Give a peer a decision and filterable chart. Observe how they reconstruct denominator and filter state.

**[P88](PROJECT-RESEARCH.md#p88)** · [DashboardQA: Benchmarking Multimodal Agents for Question Answering on Interactive Dashboards](https://arxiv.org/abs/2508.17398) · arXiv · 2025 · [DOI](https://doi.org/10.48550/arxiv.2508.17398)

DashboardQA 把图表交互引入问答。为同一指标记录初始视图、筛选序列和结果。答对一次不能证明刷新后仍然正确。

DashboardQA tests questions on interactive charts. Record initial view, filter sequence and result. One answer cannot establish correctness after refresh.

**对读 · Compare**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　·　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　·　[R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56)

<a id="menu"></a>

## 术语菜单 · Unit and term menu

沿上面的四步完成首版。按需求选下方专题。点击术语打开图、白话解释、三档提示词和判断依据。<br>
Build a first version in the four steps above. Pick relevant units below. Each linked card includes a diagram, definition, prompts and reasoning.

[88.01 管理问题与指标树 · Decisions and metrics](#s01) · [88.02 来源与血缘 · Lineage](#s02) · [88.03 事实粒度 · Fact grain](#s03) · [88.04 采集与埋点 · Instrumentation](#s04) · [88.05 更新与历史 · Refresh and history](#s05) · [88.06 缺失和异常 · Data quality](#s06) · [88.07 关联与重复 · Join multiplicity](#s07) · [88.08 整形和透视 · Reshaping](#s08) · [88.09 语义层与权限 · Semantics and access](#s09) · [88.10 描述与分位数 · Descriptive summaries](#s10) · [88.11 比率和分母 · Rates and bases](#s11) · [88.12 拆分与归因 · Segmentation](#s12) · [88.13 时间和留存 · Time and retention](#s13) · [88.14 图表和注释 · Chart design](#s14) · [88.15 仪表盘与下钻 · Drill-down](#s15) · [88.16 查询与性能 · Query performance](#s16) · [88.17 对账与发布 · Reconcile and release](#s17) · [88.18 告警和变更 · Monitoring and change](#s18)

<a id="s01"></a>

### 88.01　管理问题与指标树 · Decisions and metrics

**作业 · Evidence**　借阅指标树 · loan metrics

用“指标口径”完成借阅指标树，再用“指标分解”指出一处需要复查的决定。

Use metric definition to produce this evidence — loan metrics. Use metric decomposition to flag one decision for review.

[指标口径 · Metric definition](cards-88-1.md#38-01)　·　[指标树 · Metric tree](cards-88-1.md#x38-1a)　·　[指标字典 · Metric dictionary](cards-88-1.md#x38-1b)　·　[指标分解 · Metric decomposition](cards-88-1.md#03-06)

<a id="s02"></a>

### 88.02　来源与血缘 · Lineage

**作业 · Evidence**　原始行到图表路径 · row-to-chart trace

用“数据血缘”完成原始行到图表路径，再用“统计口径”指出一处需要复查的决定。

Use data lineage to produce this evidence — row-to-chart trace. Use statistical scope to flag one decision for review.

[数据血缘 · Data lineage](cards-88-1.md#t88-01)　·　[数据溯源 · Data provenance](cards-88-1.md#34-11)　·　[字段映射 · Field mapping](cards-88-1.md#10-04)　·　[统计口径 · Statistical scope](cards-88-1.md#09-06)

<a id="s03"></a>

### 88.03　事实粒度 · Fact grain

**作业 · Evidence**　六笔借阅事实表 · loan fact table

用“数据粒度”完成六笔借阅事实表，再用“复合键”指出一处需要复查的决定。

Use data grain to produce this evidence — loan fact table. Use composite key to flag one decision for review.

[数据粒度 · Data grain](cards-88-1.md#t88-02)　·　[维度建模 · Dimensional modeling](cards-88-1.md#38-03)　·　[事实表 · Fact table](cards-88-1.md#x38-3a)　·　[维度表 · Dimension table](cards-88-1.md#x38-3b)　·　[唯一键 · Unique key](cards-88-1.md#o18-22)　·　[复合键 · Composite key](cards-88-1.md#o18-118)

<a id="s04"></a>

### 88.04　采集与埋点 · Instrumentation

**作业 · Evidence**　事件样本 · event sample

用“事件埋点”完成事件样本，再用“连接器”指出一处需要复查的决定。

Use event tracking to produce this evidence — event sample. Use connector to flag one decision for review.

[事件埋点 · Event tracking](cards-88-1.md#38-02)　·　[埋点方案 · Tracking plan](cards-88-1.md#x38-2a)　·　[埋点实现 · Instrumentation implementation](cards-88-1.md#x38-2b)　·　[连接器 · Connector](cards-88-1.md#11-01)

<a id="s05"></a>

### 88.05　更新与历史 · Refresh and history

**作业 · Evidence**　最近刷新记录 · refresh log

用“数据新鲜度”完成最近刷新记录，再用“快照表”指出一处需要复查的决定。

Use data freshness to produce this evidence — refresh log. Use snapshot table to flag one decision for review.

[数据新鲜度 · Data freshness](cards-88-1.md#t88-04)　·　[数据断流 · Data outage](cards-88-1.md#38-04)　·　[刷新频率 · Refresh cadence](cards-88-1.md#38-06)　·　[拉链表 · Type 2 slowly changing dimension](cards-88-1.md#x38-4a)　·　[快照表 · Snapshot table](cards-88-1.md#x38-4b)

[↑ 菜单 · Menu](#menu)

<a id="s06"></a>

### 88.06　缺失和异常 · Data quality

**作业 · Evidence**　空白和零对比 · blank vs zero

用“缺失模式”完成空白和零对比，再用“缺失值填补”指出一处需要复查的决定。

Use missingness pattern to produce this evidence — blank vs zero. Use imputation to flag one decision for review.

[缺失模式 · Missingness pattern](cards-88-1.md#38-05)　·　[脏数据标记 · Dirty flag](cards-88-1.md#06-15)　·　[零分母 · Zero denominator](cards-88-1.md#o18-6)　·　[非空计数 · COUNTA](cards-88-1.md#o18-36)　·　[空白计数 · COUNTBLANK](cards-88-1.md#o18-37)　·　[缺失值填补 · Imputation](cards-88-1.md#o18-120)

<a id="s07"></a>

### 88.07　关联与重复 · Join multiplicity

**[加练 M028　为什么两张表一连接金额就翻倍 · Explain totals inflated by joins · Practice](fieldbook/practice-05.md#m028)**

> 用[两份匿名明细]列连接键的出现次数。预测每个键会展开几行，指出金额重复来自哪一边，再核对汇总前后结果。

> Profile key counts in [two tables]. Predict rows per key, identify duplicated amounts and reconcile totals before and after aggregation.

**作业 · Evidence**　关联前后行数 · join counts

用“外键约束”完成关联前后行数，再用“多对多”指出一处需要复查的决定。

Use foreign key constraint to produce this evidence — join counts. Use many-to-many to flag one decision for review.

[外键约束 · Foreign key constraint](cards-88-1.md#06-08)　·　[关联基数 · Join cardinality](cards-88-1.md#06-09)　·　[内连接 · Inner join](cards-88-1.md#o18-112)　·　[左连接 · Left join](cards-88-1.md#o18-113)　·　[全外连接 · Full outer join](cards-88-1.md#o18-114)　·　[反连接 · Anti join](cards-88-1.md#o18-115)　·　[一对多 · One-to-many](cards-88-1.md#o18-116)　·　[多对多 · Many-to-many](cards-88-1.md#o18-117)

<a id="s08"></a>

### 88.08　整形和透视 · Reshaping

**作业 · Evidence**　周度宽长表 · weekly tables

用“透视表”完成周度宽长表，再用“逆透视”指出一处需要复查的决定。

Use pivot table to produce this evidence — weekly tables. Use unpivot to flag one decision for review.

[透视表 · Pivot table](cards-88-1.md#o18-31)　·　[长表 · Long format](cards-88-1.md#o18-32)　·　[分类汇总 · SUBTOTAL](cards-88-1.md#o18-58)　·　[纵向堆叠 · VSTACK](cards-88-1.md#o18-71)　·　[横向堆叠 · HSTACK](cards-88-1.md#o18-72)　·　[宽表 · Wide format](cards-88-1.md#o18-122)　·　[逆透视 · Unpivot](cards-88-1.md#o18-123)

<a id="s09"></a>

### 88.09　语义层与权限 · Semantics and access

**作业 · Evidence**　按角色可见字段 · visible fields

用“语义层”完成按角色可见字段，再用“数据最小化”指出一处需要复查的决定。

Use semantic layer to produce this evidence — visible fields. Use data minimization to flag one decision for review.

[语义层 · Semantic layer](cards-88-1.md#t88-03)　·　[角色访问控制 · RBAC](cards-88-1.md#t61-26)　·　[最小权限 · Least privilege](cards-88-1.md#40-10)　·　[数据最小化 · Data minimization](cards-88-1.md#40-12)

<a id="s10"></a>

### 88.10　描述与分位数 · Descriptive summaries

**作业 · Evidence**　时长分布 · duration distribution

用“求和”完成时长分布，再用“并列排名”指出一处需要复查的决定。

Use SUM to produce this evidence — duration distribution. Use RANK.EQ to flag one decision for review.

[求和 · SUM](cards-88-1.md#o18-33)　·　[均值 · AVERAGE](cards-88-1.md#o18-34)　·　[计数 · COUNT](cards-88-1.md#o18-35)　·　[非空计数 · COUNTA](cards-88-1.md#o18-36)　·　[空白计数 · COUNTBLANK](cards-88-1.md#o18-37)　·　[最大值 · MAX](cards-88-1.md#o18-38)　·　[最小值 · MIN](cards-88-1.md#o18-39)　·　[第K大值 · LARGE](cards-88-1.md#o18-40)　·　[第K小值 · SMALL](cards-88-1.md#o18-41)　·　[中位数函数 · MEDIAN](cards-88-1.md#o18-42)　·　[单众数 · MODE.SNGL](cards-88-1.md#o18-43)　·　[样本标准差 · STDEV.S](cards-88-1.md#o18-44)　·　[总体标准差 · STDEV.P](cards-88-1.md#o18-45)　·　[包含端点的分位数 · PERCENTILE.INC](cards-88-1.md#o18-46)　·　[包含端点的四分位数 · QUARTILE.INC](cards-88-1.md#o18-47)　·　[并列排名 · RANK.EQ](cards-88-1.md#o18-48)

[↑ 菜单 · Menu](#menu)

<a id="s11"></a>

### 88.11　比率和分母 · Rates and bases

**[加练 M029　透视表里的百分比到底除以什么 · Trace pivot table denominators · Practice](fieldbook/practice-05.md#m029)**

> 为[同一份明细]分别做按行、按列和按总计的占比。加一个筛选条件，标哪些分母重算、哪些仍保留全量。

> Compute row, column and grand-total shares from [records]. Apply a filter and show which denominators change or remain fixed.

**作业 · Evidence**　借阅率分母说明 · rate denominator

用“绝对变化量”完成借阅率分母说明，再用“加权平均”指出一处需要复查的决定。

Use absolute change to produce this evidence — rate denominator. Use weighted average to flag one decision for review.

[绝对变化量 · Absolute change](cards-88-1.md#o18-1)　·　[转化率 · Conversion rate](cards-88-1.md#o18-4)　·　[包含关系 · Subset relationship](cards-88-1.md#o18-5)　·　[零分母 · Zero denominator](cards-88-1.md#o18-6)　·　[百分点 · Percentage point · pp](cards-88-1.md#o18-7)　·　[加权合并率 · Pooled rate](cards-88-1.md#o18-8)　·　[相对变化率 · Relative change](cards-88-1.md#o18-14)　·　[简单平均 · Simple mean](cards-88-1.md#o18-15)　·　[基数效应 · Base effect](cards-88-1.md#o18-24)　·　[加权平均 · Weighted average](cards-88-1.md#o18-25)

<a id="s12"></a>

### 88.12　拆分与归因 · Segmentation

**[加练 M093　总体趋势为什么与分组相反 · Explain Simpson’s paradox · Practice](fieldbook/practice-16.md#m093)**

> 从[分组人数和成功数]计算各组与总体比例，固定组别权重重算。说明反转来自组内表现还是构成变化，不自动解释因果。

> Compute group and pooled rates in [counts]. Hold group weights fixed and recompute. Separate composition from performance without assuming causation.

**作业 · Evidence**　人群拆分明细 · segment breakdown

用“贡献分解”完成人群拆分明细，再用“混杂变量”指出一处需要复查的决定。

Use contribution analysis to produce this evidence — segment breakdown. Use confounding variable to flag one decision for review.

[贡献分解 · Contribution analysis](cards-88-1.md#o18-2)　·　[因果归因 · Causal attribution](cards-88-1.md#o18-10)　·　[归因窗口 · Attribution window](cards-88-1.md#o18-12)　·　[分层分析 · Stratified analysis](cards-88-1.md#o18-17)　·　[辛普森悖论 · Simpson’s paradox](cards-88-1.md#o18-27)　·　[直接标准化 · Direct standardization](cards-88-1.md#o18-28)　·　[列联表 · Contingency table](cards-88-1.md#o18-29)　·　[边际合计 · Marginal total](cards-88-1.md#o18-30)　·　[混杂变量 · Confounding variable](cards-88-1.md#38-10)

<a id="s13"></a>

### 88.13　时间和留存 · Time and retention

**作业 · Evidence**　复借分组曲线 · return cohorts

用“同期群”完成复借分组曲线，再用“整月偏移”指出一处需要复查的决定。

Use cohort to produce this evidence — return cohorts. Use EDATE to flag one decision for review.

[同期群 · Cohort](cards-88-1.md#38-07)　·　[季节性分解 · Seasonal decomposition](cards-88-1.md#38-11)　·　[时间趋势 · Time trend](cards-88-1.md#o18-16)　·　[构造日期 · DATE](cards-88-1.md#o18-100)　·　[提取年份 · YEAR](cards-88-1.md#o18-101)　·　[提取月份 · MONTH](cards-88-1.md#o18-102)　·　[提取日号 · DAY](cards-88-1.md#o18-103)　·　[星期序号 · WEEKDAY](cards-88-1.md#o18-104)　·　[月末日期 · EOMONTH](cards-88-1.md#o18-105)　·　[整月偏移 · EDATE](cards-88-1.md#o18-106)

<a id="s14"></a>

### 88.14　图表和注释 · Chart design

**作业 · Evidence**　图表注释稿 · annotated chart

用“图表类型匹配”完成图表注释稿，再用“双轴图”指出一处需要复查的决定。

Use chart-type fit to produce this evidence — annotated chart. Use dual-axis chart to flag one decision for review.

[图表类型匹配 · Chart-type fit](cards-88-1.md#38-14)　·　[视觉编码 · Visual encoding](cards-88-1.md#01-06)　·　[图例 · Legend](cards-88-1.md#01-07)　·　[坐标轴标签 · Axis label](cards-88-1.md#04-15)　·　[坐标轴基线 · Axis baseline](cards-88-1.md#o18-9)　·　[双轴图 · Dual-axis chart](cards-88-1.md#o18-26)

<a id="s15"></a>

### 88.15　仪表盘与下钻 · Drill-down

**作业 · Evidence**　筛选后原始明细 · filtered rows

用“下钻”完成筛选后原始明细，再用“对比度”指出一处需要复查的决定。

Use drill-down to produce this evidence — filtered rows. Use contrast ratio to flag one decision for review.

[下钻 · Drill-down](cards-88-1.md#t88-05)　·　[用户仪表盘 · User dashboard](cards-88-1.md#x37-7b)　·　[空状态 · Empty state](cards-88-1.md#37-08)　·　[断点策略 · Breakpoint strategy](cards-88-1.md#37-09)　·　[组件变体 · Component variant](cards-88-1.md#37-10)　·　[图表转述 · Chart transcription](cards-88-1.md#56-02)　·　[对比度 · Contrast ratio](cards-88-1.md#56-07)

[↑ 菜单 · Menu](#menu)

<a id="s16"></a>

### 88.16　查询与性能 · Query performance

**作业 · Evidence**　查询计时表 · query timings

用“时间复杂度”完成查询计时表，再用“实时处理”指出一处需要复查的决定。

Use time complexity to produce this evidence — query timings. Use real-time processing to flag one decision for review.

[时间复杂度 · Time complexity](cards-88-1.md#06-02)　·　[倒排索引 · Inverted index](cards-88-1.md#t69-02)　·　[批处理 · Batch processing](cards-88-1.md#x11-3a)　·　[实时处理 · Real-time processing](cards-88-1.md#x11-3b)

<a id="s17"></a>

### 88.17　对账与发布 · Reconcile and release

**作业 · Evidence**　独立手算结果 · manual audit

用“勾稽关系”完成独立手算结果，再用“流水线门禁”指出一处需要复查的决定。

Use cross-check relationship to produce this evidence — manual audit. Use pipeline gate to flag one decision for review.

[勾稽关系 · Cross-check relationship](cards-88-1.md#53-05)　·　[用户验收测试 · UAT](cards-88-1.md#t70-04)　·　[并行运行 · Parallel run](cards-88-1.md#t70-05)　·　[流水线门禁 · Pipeline gate](cards-88-1.md#40-03)

<a id="s18"></a>

### 88.18　告警和变更 · Monitoring and change

**作业 · Evidence**　断流告警和处理单 · stale data response

用“告警阈值”完成断流告警和处理单，再用“变更日志”指出一处需要复查的决定。

Use alert threshold to produce this evidence — stale data response. Use changelog to flag one decision for review.

[告警阈值 · Alert threshold](cards-88-1.md#40-05)　·　[事后复盘 · Post-incident review](cards-88-1.md#40-07)　·　[数据漂移 · Data drift](cards-88-1.md#x38-6a)　·　[概念漂移 · Concept drift](cards-88-1.md#x38-6b)　·　[变更日志 · Changelog](cards-88-1.md#05-14)

## 交付前 · Before handover

请另一人只看交付包，重做“六行借阅人为甲甲乙丙丙丁，最后一笔取消”这一题。记录实际结果、未解决的风险、负责人和下一次检查日期。

Give another reader only the handover package. Ask them to repeat “Borrowers A A B C C D, last loan cancelled”. Record observations, unresolved risks, owners and next review date.

[87　自动化办公系统 · Office automation](project-87.md) · [89　科研项目完整流程 · Research projects](project-89.md)　·　[总目录 · Projects](PROJECTS.md)
