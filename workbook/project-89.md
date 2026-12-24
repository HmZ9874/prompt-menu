<a id="start"></a>

# 89　科研项目完整流程 · Research projects

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C878　研究组日常管理与新人训练 · Research group onboarding](prompts/cases-26.md#c878)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-26.md#c878)

> 从[组内规范]提炼新人复现练习与求助路径。
>
> Draft a replication exercise and support path from [lab norms].

[61–90 总目录 · Projects](PROJECTS.md)　/　[验收 · Test](#check)　/　[课程 · Courses](#study)　/　[术语菜单 · Menu](#menu)

**用开放出行数据研究周末时长差异 · Study weekend trip duration using open data**

20 个小分区 · units　/　147 张图解卡 · illustrated cards　/　[89.01–89.14](cards-89-1.md) · [89.15–89.20](cards-89-2.md)

## 从零到交付 · From scratch to handover

1. **备料 · Prepare**　确定城市、日期、出行单位与可用许可，先写问题和排除规则。<br>
   Specify city, date, trip unit and permissions. Record the question and exclusions first.

2. **试作 · Prototype**　做小样本复算，再按冻结的口径生成分组表与不确定性说明，保留数据版本。<br>
   Recompute a small sample, then produce grouped results and uncertainty under frozen rules. Retain versions.

3. **测试 · Test**　排除节假日后再算一次，说明哪些变化可能来自样本构成。不得从观察数据断言因果。<br>
   Exclude holidays and repeat. Discuss composition effects without claiming causation from observation.

4. **交付 · Deliver**　方案、数据出处、可重跑分析、图表、局限段落和复现说明<br>
   protocol, provenance, rerunnable analysis, figures, limitations and replication guide

## 三档项目提示词 · Project prompts

**初阶 · Beginner**　我是新手，想用开放出行数据研究周末时长差异。确定城市、日期、出行单位与可用许可，先写问题和排除规则。带我做第一个样例，标出需要我提供的材料。

I am new to this. Help me with this goal — Study weekend trip duration using open data. Specify city, date, trip unit and permissions. Record the question and exclusions first. Walk through the first example and identify inputs I need to supply.

**中阶 · Intermediate**　根据[我的初稿]，做小样本复算，再按冻结的口径生成分组表与不确定性说明，保留数据版本。逐步列出输入、操作、预期结果，说明哪一步能交给别人独立试用。

Use [my draft]. Recompute a small sample, then produce grouped results and uncertainty under frozen rules. Retain versions. List inputs, actions and expected results. Identify when an independent tester can start.

**高阶 · Advanced**　你是研究方法审稿人，请复核[试作与原始记录]。排除节假日后再算一次，说明哪些变化可能来自样本构成。不得从观察数据断言因果。再考虑一个变化——工作日 10、14 分钟，周末 12、16、44 分钟，44 属节日。解释为什么这样测试，区分预测和实测，列出通过、返工或暂停的依据。验收材料包括方案、数据出处、可重跑分析、图表、局限段落和复现说明。

Act as a methods reviewer. Review [prototype and raw notes]. Exclude holidays and repeat. Discuss composition effects without claiming causation from observation. Add a stress case — Weekdays 10 and 14 minutes. Weekend 12, 16 and holiday 44. Justify the test, separate predictions from observations and define acceptance, revision and stop criteria. Review protocol, provenance, rerunnable analysis, figures, limitations and replication guide.

**专业判断 · Professional reasoning**　口径选择会改变差值。两种结果并列能暴露敏感性，五条虚构记录不能证明群体因果。

Inclusion rules change the estimate. Report both. Five fictional observations cannot identify population effects.

<a id="check"></a>

## 换一个条件 · Change one condition

**练习情境 · Scenario**　工作日 10、14 分钟，周末 12、16、44 分钟，44 属节日 · Weekdays 10 and 14 minutes. Weekend 12, 16 and holiday 44

<details><summary>先自己推演，再看参考答案 · Try first, then reveal the worked answer</summary>

工作日均值 12，周末均值 24，差 12 分钟。排除节日后周末均值 14，差 2 分钟。

Means are 12 and 24, a gap of 12 minutes. Excluding the holiday yields 14 for weekends and a gap of 2.

**为什么 · Why**　口径选择会改变差值。两种结果并列能暴露敏感性，五条虚构记录不能证明群体因果。 · Inclusion rules change the estimate. Report both. Five fictional observations cannot identify population effects.

</details>

<a id="study"></a>

## 课程与论文怎样改变做法 · From teaching and research to practice

- [哈佛大学可复现数据科学 · Harvard reproducible data science](https://harvardonline.harvard.edu/course/principles-statistical-computational-tools-reproducible-data-science)
- [哈佛学院写作中心 · 反方论证指南 / Harvard College Writing Center · Writing guide](https://writingcenter.fas.harvard.edu/counterargument)
- [加州大学伯克利分校 Data 8 · 配套开放教材 / UC Berkeley Data 8 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把可复现流程与反方论证合并。另一人从公开教学数据重建表格，随后换一个合理的纳入规则，分开报告复算和稳健性。

Pair reproducibility with counterargument. Ask a peer to rebuild a table from public teaching data, then vary an inclusion rule. Distinguish recomputation from robustness.

**[P89](PROJECT-RESEARCH.md#p89)** · [Investigating the replicability of the social and behavioural sciences](https://www.nature.com/articles/s41586-025-10078-y) · Nature · 2026 · [DOI](https://doi.org/10.1038/s41586-025-10078-y)

Nature 研究复核 164 篇文章中的 274 项主张。先明确一篇文章包含几个可检验结论。跨研究统计不能裁决某一篇论文。

A Nature study examines 274 claims from 164 papers. Identify how many testable claims each paper contains. Aggregate results cannot settle an individual claim.

**对读 · Compare**　[R04 即时学习 · Immediate learning](STUDIO-RESEARCH.md#r04)　·　[R29 历史概念测量 · Historical constructs](STUDIO-RESEARCH.md#r29)　·　[R64 教师作业归因 · Teaching portfolios](STUDIO-RESEARCH.md#r64)　·　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)

<a id="menu"></a>

## 术语菜单 · Unit and term menu

沿上面的四步完成首版。按需求选下方专题。点击术语打开图、白话解释、三档提示词和判断依据。<br>
Build a first version in the four steps above. Pick relevant units below. Each linked card includes a diagram, definition, prompts and reasoning.

[89.01 问题与可证伪性 · Research question](#s01) · [89.02 检索与筛选 · Search and selection](#s02) · [89.03 文献评价 · Critical appraisal](#s03) · [89.04 定量综合 · Evidence synthesis](#s04) · [89.05 方案与预注册 · Protocol](#s05) · [89.06 数据管理与伦理 · Data stewardship](#s06) · [89.07 观察性设计 · Observational design](#s07) · [89.08 实验设计对照 · Experimental alternatives](#s08) · [89.09 抽样和功效 · Sampling and power](#s09) · [89.10 质性支线 · Qualitative extension](#s10) · [89.11 清洗与缺失处理 · Missingness](#s11) · [89.12 描述性探索 · Exploration](#s12) · [89.13 估计与不确定性 · Estimation](#s13) · [89.14 假设与多重比较 · Inference](#s14) · [89.15 敏感性与稳健性 · Sensitivity and robustness](#s15) · [89.16 复现和计算环境 · Reproducibility](#s16) · [89.17 图表与可访问性 · Figures](#s17) · [89.18 写作和局限 · Manuscript and limits](#s18) · [89.19 同行评阅与修订 · Review and revision](#s19) · [89.20 发布与更正 · Archive and correction](#s20)

<a id="s01"></a>

### 89.01　问题与可证伪性 · Research question

**作业 · Evidence**　可检验问题 · testable question

用“研究问题”完成可检验问题，再用“研究假设”指出一处需要复查的决定。

Use research question to produce this evidence — testable question. Use research hypothesis to flag one decision for review.

[研究问题 · Research question](cards-89-1.md#04-07)　·　[可证伪性 · Falsifiability](cards-89-1.md#28-12)　·　[操作化 · Operationalization](cards-89-1.md#o12-4)　·　[构念效度 · Construct validity](cards-89-1.md#o12-6)　·　[研究假设 · Research hypothesis](cards-89-1.md#o12-21)

<a id="s02"></a>

### 89.02　检索与筛选 · Search and selection

**作业 · Evidence**　检索记录 · search log

用“布尔检索”完成检索记录，再用“数据提取”指出一处需要复查的决定。

Use boolean search to produce this evidence — search log. Use data extraction to flag one decision for review.

[布尔检索 · Boolean search](cards-89-1.md#04-08)　·　[检索式构建 · Query construction](cards-89-1.md#09-02)　·　[一手来源 · Primary source](cards-89-1.md#09-03)　·　[独立信源 · Independent source](cards-89-1.md#09-04)　·　[时效标注 · Currency check](cards-89-1.md#09-05)　·　[原始研究 · Primary study](cards-89-1.md#o12-26)　·　[系统综述 · Systematic review](cards-89-1.md#o12-59)　·　[纳入标准 · Eligibility criteria](cards-89-1.md#o12-60)　·　[检索式 · Search strategy](cards-89-1.md#o12-61)　·　[文献去重 · Deduplication](cards-89-1.md#o12-62)　·　[数据提取 · Data extraction](cards-89-1.md#o12-63)

<a id="s03"></a>

### 89.03　文献评价 · Critical appraisal

**作业 · Evidence**　证据矩阵 · evidence matrix

用“证据矩阵”完成证据矩阵，再用“发表偏倚”指出一处需要复查的决定。

Use evidence matrix to produce this evidence — evidence matrix. Use publication bias to flag one decision for review.

[证据矩阵 · Evidence matrix](cards-89-1.md#04-09)　·　[证据溯源 · Evidence tracing](cards-89-1.md#o12-9)　·　[批判性评价 · Critical appraisal](cards-89-1.md#o12-10)　·　[方法学核查 · Methods appraisal](cards-89-1.md#o12-16)　·　[适用性 · Applicability](cards-89-1.md#o12-17)　·　[叙述性综合 · Narrative synthesis](cards-89-1.md#o12-20)　·　[偏倚风险 · Risk of bias](cards-89-1.md#o12-64)　·　[发表偏倚 · Publication bias](cards-89-1.md#o12-68)

<a id="s04"></a>

### 89.04　定量综合 · Evidence synthesis

**作业 · Evidence**　合并或分列说明 · pooling decision

用“异质性”完成合并或分列说明，再用“漏斗图”指出一处需要复查的决定。

Use heterogeneity to produce this evidence — pooling decision. Use funnel plot to flag one decision for review.

[异质性 · Heterogeneity](cards-89-1.md#o12-19)　·　[荟萃分析 · Meta-analysis](cards-89-1.md#o12-65)　·　[逆方差加权 · Inverse-variance weighting](cards-89-1.md#o12-66)　·　[森林图 · Forest plot](cards-89-1.md#o12-67)　·　[固定效应模型 · Fixed-effect model](cards-89-1.md#o12-69)　·　[随机效应模型 · Random-effects model](cards-89-1.md#o12-70)　·　[漏斗图 · Funnel plot](cards-89-1.md#o12-71)

<a id="s05"></a>

### 89.05　方案与预注册 · Protocol

**作业 · Evidence**　纳排规则草案 · eligibility rules

用“预注册”完成纳排规则草案，再用“分析单位”指出一处需要复查的决定。

Use preregistration to produce this evidence — eligibility rules. Use unit of analysis to flag one decision for review.

[预注册 · Preregistration](cards-89-1.md#04-10)　·　[预算合理性 · Budget justification](cards-89-1.md#04-17)　·　[结局指标 · Outcome measure](cards-89-1.md#o12-18)　·　[选择性报告 · Selective reporting](cards-89-1.md#o12-42)　·　[分析单位 · Unit of analysis](cards-89-1.md#o12-44)

[↑ 菜单 · Menu](#menu)

<a id="s06"></a>

### 89.06　数据管理与伦理 · Data stewardship

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C875　研究伦理送审与知情同意 · Research ethics submissions](prompts/cases-26.md#c875)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-26.md#c875)

> 将[研究说明]改写为参与者易懂的同意、退出和资料使用说明。
>
> Explain consent, withdrawal and data use plainly from [protocol].

**[C876　科研数据管理与长期归档 · Research data stewardship](prompts/cases-26.md#c876)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-26.md#c876)

> 依据[数据文件]生成字段、许可、版本和复用限制说明。
>
> Describe fields, rights, versions and reuse limits for [files].

**作业 · Evidence**　数据出处和许可表 · licence log

用“数据管理计划”完成数据出处和许可表，再用“匿名化”指出一处需要复查的决定。

Use data management plan to produce this evidence — licence log. Use anonymization to flag one decision for review.

[数据管理计划 · Data management plan](cards-89-1.md#t89-03)　·　[数据流图 · Data flow diagram](cards-89-1.md#54-09)　·　[数据最小化 · Data minimization](cards-89-1.md#40-12)　·　[知情同意 · Informed consent](cards-89-1.md#o14-5)　·　[退出权 · Right to withdraw](cards-89-1.md#o14-12)　·　[参与者说明 · Participant information](cards-89-1.md#o14-22)　·　[匿名化 · Anonymization](cards-89-1.md#o14-53)

<a id="s07"></a>

### 89.07　观察性设计 · Observational design

**作业 · Evidence**　变量关系图 · variable map

用“自愿应答偏差”完成变量关系图，再用“混杂变量”指出一处需要复查的决定。

Use voluntary response bias to produce this evidence — variable map. Use confounding variable to flag one decision for review.

[自愿应答偏差 · Voluntary response bias](cards-89-1.md#o12-2)　·　[混杂 · Confounding](cards-89-1.md#o12-8)　·　[观察性研究 · Observational study](cards-89-1.md#o12-22)　·　[因变量 · Dependent variable](cards-89-1.md#o12-23)　·　[选择偏差 · Selection bias](cards-89-1.md#o12-25)　·　[协变量 · Covariate](cards-89-1.md#o12-28)　·　[混杂变量 · Confounding variable](cards-89-1.md#38-10)

<a id="s08"></a>

### 89.08　实验设计对照 · Experimental alternatives

**作业 · Evidence**　假想试验对照表 · hypothetical design

用“分配单位”完成假想试验对照表，再用“内部效度”指出一处需要复查的决定。

Use unit of allocation to produce this evidence — hypothetical design. Use internal validity to flag one decision for review.

[分配单位 · Unit of allocation](cards-89-1.md#o12-5)　·　[随机分配 · Random allocation](cards-89-1.md#o12-12)　·　[练习效应 · Practice effect](cards-89-1.md#o12-13)　·　[基线可比性 · Baseline comparability](cards-89-1.md#o12-15)　·　[随机对照试验 · Randomized controlled trial](cards-89-1.md#o12-33)　·　[整群随机 · Cluster randomization](cards-89-1.md#o12-34)　·　[分配隐藏 · Allocation concealment](cards-89-1.md#o12-35)　·　[盲法 · Blinding](cards-89-1.md#o12-36)　·　[对照组 · Control group](cards-89-1.md#o12-37)　·　[干预污染 · Contamination](cards-89-1.md#o12-38)　·　[失访 · Loss to follow-up](cards-89-1.md#o12-39)　·　[意向性分析 · Intention-to-treat analysis](cards-89-1.md#o12-40)　·　[符合方案分析 · Per-protocol analysis](cards-89-1.md#o12-41)　·　[内部效度 · Internal validity](cards-89-1.md#o12-43)

<a id="s09"></a>

### 89.09　抽样和功效 · Sampling and power

**作业 · Evidence**　抽样与功效假设 · power assumptions

用“抽样框”完成抽样与功效假设，再用“统计功效”指出一处需要复查的决定。

Use sampling frame to produce this evidence — power assumptions. Use power to flag one decision for review.

[抽样框 · Sampling frame](cards-89-1.md#55-06)　·　[样本量 · Sample size](cards-89-1.md#38-09)　·　[分层抽样 · Stratified sampling](cards-89-1.md#39-04)　·　[组内相关系数 · Intraclass correlation (ICC)](cards-89-1.md#o12-45)　·　[一类错误 · Type I error](cards-89-1.md#o12-50)　·　[二类错误 · Type II error](cards-89-1.md#o12-51)　·　[统计功效 · Power](cards-89-1.md#o12-52)

<a id="s10"></a>

### 89.10　质性支线 · Qualitative extension

**作业 · Evidence**　访谈编码小样 · coding sample

用“编码框架”完成访谈编码小样，再用“分析轨迹”指出一处需要复查的决定。

Use coding framework to produce this evidence — coding sample. Use audit trail to flag one decision for review.

[编码框架 · Coding framework](cards-89-1.md#04-12)　·　[逐字稿 · Verbatim transcript](cards-89-1.md#o14-26)　·　[主题分析 · Thematic analysis](cards-89-1.md#o14-27)　·　[受访者核对 · Member checking](cards-89-1.md#o14-29)　·　[编码本 · Codebook](cards-89-1.md#o14-30)　·　[反思备忘录 · Reflexive memo](cards-89-1.md#o14-31)　·　[资料三角验证 · Data triangulation](cards-89-1.md#o14-32)　·　[最大差异抽样 · Maximum variation sampling](cards-89-1.md#o14-36)　·　[极端个案 · Extreme case](cards-89-1.md#o14-37)　·　[半结构访谈 · Semi-structured interview](cards-89-1.md#o14-38)　·　[情境访谈 · Contextual inquiry](cards-89-1.md#o14-39)　·　[焦点小组 · Focus group](cards-89-1.md#o14-40)　·　[日记研究 · Diary study](cards-89-1.md#o14-41)　·　[现场笔记 · Field notes](cards-89-1.md#o14-52)　·　[原词编码 · In vivo coding](cards-89-1.md#o14-54)　·　[开放编码 · Open coding](cards-89-1.md#o14-55)　·　[演绎编码 · Deductive coding](cards-89-1.md#o14-56)　·　[持续比较法 · Constant comparison](cards-89-1.md#o14-57)　·　[资料饱和 · Data saturation](cards-89-1.md#o14-58)　·　[分析轨迹 · Audit trail](cards-89-1.md#o14-59)

[↑ 菜单 · Menu](#menu)

<a id="s11"></a>

### 89.11　清洗与缺失处理 · Missingness

**作业 · Evidence**　排除流水表 · exclusion log

用“缺失模式”完成排除流水表，再用“缺失值填补”指出一处需要复查的决定。

Use missingness pattern to produce this evidence — exclusion log. Use imputation to flag one decision for review.

[缺失模式 · Missingness pattern](cards-89-1.md#38-05)　·　[脏数据标记 · Dirty flag](cards-89-1.md#06-15)　·　[缺失机制 · Missingness mechanism](cards-89-1.md#o12-29)　·　[失访 · Loss to follow-up](cards-89-1.md#o12-39)　·　[缺失值填补 · Imputation](cards-89-1.md#o18-120)

<a id="s12"></a>

### 89.12　描述性探索 · Exploration

**作业 · Evidence**　分组分布图 · group distributions

用“探索性分析”完成分组分布图，再用“包含端点的分位数”指出一处需要复查的决定。

Use exploratory analysis to produce this evidence — group distributions. Use PERCENTILE.INC to flag one decision for review.

[探索性分析 · Exploratory analysis](cards-89-1.md#x38-7a)　·　[验证性分析 · Confirmatory analysis](cards-89-1.md#x38-7b)　·　[描述性统计 · Descriptive statistics](cards-89-1.md#o12-1)　·　[均值差 · Mean difference](cards-89-1.md#o12-7)　·　[标准差 · Standard deviation · SD](cards-89-1.md#o12-14)　·　[分层分析 · Stratified analysis](cards-89-1.md#o18-17)　·　[加权平均 · Weighted average](cards-89-1.md#o18-25)　·　[中位数函数 · MEDIAN](cards-89-1.md#o18-42)　·　[包含端点的分位数 · PERCENTILE.INC](cards-89-1.md#o18-46)

<a id="s13"></a>

### 89.13　估计与不确定性 · Estimation

**作业 · Evidence**　差异和区间估计 · estimate and interval

用“置信区间”完成差异和区间估计，再用“预测区间”指出一处需要复查的决定。

Use confidence interval to produce this evidence — estimate and interval. Use prediction interval to flag one decision for review.

[置信区间 · Confidence interval](cards-89-1.md#o12-24)　·　[效应量 · Effect size](cards-89-1.md#o12-27)　·　[实际意义 · Practical significance](cards-89-1.md#o12-32)　·　[标准误 · Standard error](cards-89-1.md#o12-53)　·　[交互作用 · Interaction](cards-89-1.md#o12-56)　·　[非劣效界值 · Noninferiority margin](cards-89-1.md#o12-57)　·　[预测区间 · Prediction interval](cards-89-1.md#o12-58)

<a id="s14"></a>

### 89.14　假设与多重比较 · Inference

**作业 · Evidence**　检验族清单 · test families

用“零假设”完成检验族清单，再用“样本量”指出一处需要复查的决定。

Use null hypothesis to produce this evidence — test families. Use sample size to flag one decision for review.

[零假设 · Null hypothesis](cards-89-1.md#o12-46)　·　[备择假设 · Alternative hypothesis](cards-89-1.md#o12-47)　·　[显著性水平 · Significance level](cards-89-1.md#o12-48)　·　[p 值 · p-value](cards-89-1.md#o12-49)　·　[多重比较 · Multiple comparisons](cards-89-1.md#o12-54)　·　[邦费罗尼校正 · Bonferroni correction](cards-89-1.md#o12-55)　·　[样本量 · Sample size](cards-89-1.md#38-09)

<a id="s15"></a>

### 89.15　敏感性与稳健性 · Sensitivity and robustness

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C885　统计方法稳健性比较 · Statistical robustness lab](prompts/cases-26.md#c885)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-26.md#c885)

> 对[分析结果]替换模型和样本范围，标明结论何时反转。
>
> Vary model and sample for [results]. Mark reversals.

**作业 · Evidence**　排除假日后的复算 · holiday check

用“敏感性分析”完成排除假日后的复算，再用“空间自相关”指出一处需要复查的决定。

Use sensitivity analysis to produce this evidence — holiday check. Use spatial autocorrelation to flag one decision for review.

[敏感性分析 · Sensitivity analysis](cards-89-2.md#t89-02)　·　[稳健性检验 · Robustness check](cards-89-2.md#t89-04)　·　[外部效度 · External validity](cards-89-2.md#o12-11)　·　[异质性 · Heterogeneity](cards-89-1.md#o12-19)　·　[季节性分解 · Seasonal decomposition](cards-89-2.md#38-11)　·　[空间自相关 · Spatial autocorrelation](cards-89-2.md#38-13)

[↑ 菜单 · Menu](#menu)

<a id="s16"></a>

### 89.16　复现和计算环境 · Reproducibility

**作业 · Evidence**　一键复算说明 · rerun guide

用“复现包”完成一键复算说明，再用“断言”指出一处需要复查的决定。

Use reproduction package to produce this evidence — rerun guide. Use assertion to flag one decision for review.

[复现包 · Reproduction package](cards-89-2.md#t89-01)　·　[随机种子 · Random seed](cards-89-2.md#28-04)　·　[依赖锁定 · Dependency lock](cards-89-2.md#40-11)　·　[版本控制 · Version control](cards-89-2.md#08-13)　·　[测试夹具 · Test fixture](cards-89-2.md#o17-26)　·　[断言 · Assertion](cards-89-2.md#o17-31)

<a id="s17"></a>

### 89.17　图表与可访问性 · Figures

**作业 · Evidence**　可读图注 · accessible caption

用“坐标轴标签”完成可读图注，再用“图例”指出一处需要复查的决定。

Use axis label to produce this evidence — accessible caption. Use legend to flag one decision for review.

[坐标轴标签 · Axis label](cards-89-2.md#04-15)　·　[图表类型匹配 · Chart-type fit](cards-89-2.md#38-14)　·　[替代文字 · Alt text](cards-89-2.md#56-01)　·　[图表转述 · Chart transcription](cards-89-2.md#56-02)　·　[视觉编码 · Visual encoding](cards-89-2.md#01-06)　·　[图例 · Legend](cards-89-2.md#01-07)

<a id="s18"></a>

### 89.18　写作和局限 · Manuscript and limits

**作业 · Evidence**　主张与局限对照 · claim boundaries

用“研究局限”完成主张与局限对照，再用“事实限定”指出一处需要复查的决定。

Use study limitations to produce this evidence — claim boundaries. Use factual limitation to flag one decision for review.

[研究局限 · Study limitations](cards-89-2.md#o12-3)　·　[外部效度 · External validity](cards-89-2.md#o12-11)　·　[逻辑流 · Logical flow](cards-89-2.md#04-13)　·　[引文漂移 · Citation drift](cards-89-2.md#04-14)　·　[事实限定 · Factual limitation](cards-89-2.md#34-07)

<a id="s19"></a>

### 89.19　同行评阅与修订 · Review and revision

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C873　学术论文投稿、返修与转投 · Journal submission and revision](prompts/cases-26.md#c873)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-26.md#c873)

> 对[评审意见]逐条写回应、修改位置和未能补证时的降调表述。
>
> Answer [reviews] point by point with revision locations and narrower claims.

**作业 · Evidence**　逐条回复稿 · rebuttal

用“逐条回复”完成逐条回复稿，再用“差异清单”指出一处需要复查的决定。

Use point-by-point response to produce this evidence — rebuttal. Use delta list to flag one decision for review.

[逐条回复 · Point-by-point response](cards-89-2.md#04-16)　·　[追问预案 · Follow-up preparation](cards-89-2.md#04-18)　·　[修订标记 · Redline](cards-89-2.md#54-02)　·　[差异清单 · Delta list](cards-89-2.md#10-03)

<a id="s20"></a>

### 89.20　发布与更正 · Archive and correction

**作业 · Evidence**　更正和归档清单 · archive record

用“版本标记”完成更正和归档清单，再用“恢复验证”指出一处需要复查的决定。

Use version tag to produce this evidence — archive record. Use restore verification to flag one decision for review.

[版本标记 · Version tag](cards-89-2.md#03-15)　·　[引证溯源 · Citation tracing](cards-89-2.md#09-01)　·　[更正留痕 · Correction log](cards-89-2.md#09-13)　·　[来源定位符 · Source locator](cards-89-2.md#t69-04)　·　[恢复验证 · Restore verification](cards-89-2.md#t86-04)

[↑ 菜单 · Menu](#menu)

## 交付前 · Before handover

请另一人只看交付包，重做“工作日 10、14 分钟，周末 12、16、44 分钟，44 属节日”这一题。记录实际结果、未解决的风险、负责人和下一次检查日期。

Give another reader only the handover package. Ask them to repeat “Weekdays 10 and 14 minutes. Weekend 12, 16 and holiday 44”. Record observations, unresolved risks, owners and next review date.

[88　数据分析平台 · Data analytics platform](project-88.md) · [90　建筑与室内设计项目 · Architecture and interiors](project-90.md)　·　[总目录 · Projects](PROJECTS.md)
