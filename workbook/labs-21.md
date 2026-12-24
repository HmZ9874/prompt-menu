<a id="top"></a>

# 350–359　数据产品与决策分析 · Data products and decision support

[全部项目 · Labs](LABS.md)　·　[课程与研究 · Seminar](LAB-RESEARCH.md#f21)　·　[图解词库 · Vocabulary](LAB-INDEX.md)

- [350　数据仓库与数据治理 · Data warehousing and governance](labs-21.md#l350)
- [351　实时数据管道 · Streaming data pipeline](labs-21.md#l351)
- [352　地理信息系统 GIS · GIS project](labs-21.md#l352)
- [353　遥感与土地变化研究 · Remote sensing](labs-21.md#l353)
- [354　销量预测与补货策略 · Demand forecasting](labs-21.md#l354)
- [355　配送路径与资源优化 · Routing and resource planning](labs-21.md#l355)
- [356　营销效果与因果分析 · Marketing effectiveness](labs-21.md#l356)
- [357　客户分群与价值分析 · Customer analytics](labs-21.md#l357)
- [358　经济数据观察与解读 · Economic data observatory](labs-21.md#l358)
- [359　开放数据发布 · Open data publishing](labs-21.md#l359)

先做项目中的小样，再从下表选需要的技能。主词直达图解与三级提示词。点击小分区可展开辨析和专题词组，原课案例用于练习方法，应用时换成本项目的材料和交付目标。

Start with the project sample. Select skills as needed. Each focus term opens its diagram and three prompts. Open a unit for comparisons and topic vocabulary. Adapt the source exercise to the materials and deliverable of your project.

只使用自有、获准或虚构材料。涉及发布、账户或批量改动时，先做可回退的样本，记录版本和授权范围。

Use original, authorized or fictional materials. For publishing, accounts or bulk changes, make a reversible sample and keep version and permission records.

**入门练习 · Warm-up**

复制一张匿名表，手标可疑行和应保留的罕见值。让另一人盲查清洗前后差异。

Copy a de-identified table and tag suspect rows and rare valid values. Blind-review changes.

**论文与适用范围 · Research and limits**　[CleanBench: A Real-World Benchmark for Unsupervised Data Cleaning](https://arxiv.org/abs/2612.17791)

CleanBench 从真实清洗任务讨论评估。同步统计漏纠和误删，合成错字测验未必覆盖实际异常。

CleanBench focuses on real data cleaning. Count both missed errors and false removals because synthetic typos can miss real anomalies.

<a id="l350"></a>

## 350　数据仓库与数据治理 · Data warehousing and governance

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C615　数据目录与血缘追踪 · Data catalogue and lineage](prompts/cases-07.md#c615)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-07.md#c615)

> 从[字段映射]反查源表，列改名会影响的下游报告。
>
> Trace [columns] to sources and report rename impacts.

**[C616　数据质量服务与契约 · Data quality contracts](prompts/cases-07.md#c616)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-07.md#c616)

> 为[入库字段]写类型、缺失阈值和异常责任人。
>
> Specify types, missingness limits and owners for [fields].

**[C617　客户与商品主数据合并 · Master data reconciliation](prompts/cases-07.md#c617)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-07.md#c617)

> 对[重复记录]列匹配依据，疑似同名先分开，给拆分规则。
>
> Justify matches for [records], preserve namesakes and allow splits.

**交付 · Deliverable**　统一数据模型、字典、血缘和质量规则 · Models, catalogue, lineage and quality rules

20 个技能分区 · units　/　62 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f21)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备原始表、字段定义和一条已知结果，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A source table, field definitions and one known result.

2. **试作 · Prototype**　把“统一数据模型、字典、血缘和质量规则”缩成能单独检查的一个样本，用“缓慢变化维度”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Models, catalogue, lineage and quality rules). Annotate the first decision involving Slowly changing dimension. Save the original.

3. **变式 · Stress test**　加入“客户换城后去年销售被挪走”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Past sales move with a customer. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　按交易时点关联历史版本以保留原归属。按同一方法完成其余部分，交付“统一数据模型、字典、血缘和质量规则”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Join the version valid at transaction time. Apply the check across the full deliverable (Models, catalogue, lineage and quality rules). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 缓慢变化维度 · Slowly changing dimension

记录属性随时间的变化

Track attributes over time

![缓慢变化维度 · Slowly changing dimension · 客户换城后去年销售被挪走 · Past sales move with a customer → 按交易时点关联历史版本以保留原归属 · Join the version valid at transaction time](figures/lab-350.png)

**初阶 · Start**

我是第一次做「数据仓库与数据治理」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“缓慢变化维度”（记录属性随时间的变化），让我指出它在哪里起作用。说明离完成“统一数据模型、字典、血缘和质量规则”还差哪一步。

I am new to Data warehousing and governance. Ask who will use the result and what materials I have. Demonstrate Slowly changing dimension (Track attributes over time) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Models, catalogue, lineage and quality rules.

**中阶 · Compare**

为「数据仓库与数据治理」准备两版“统一数据模型、字典、血缘和质量规则”。先列所需材料（原始表、字段定义和一条已知结果），缺项留空。A 按正常条件试作，B 只引入“客户换城后去年销售被挪走”。对照“缓慢变化维度”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Data warehousing and governance. Target — Models, catalogue, lineage and quality rules. Gather the inputs (A source table, field definitions and one known result) and mark gaps. Build a baseline, then vary only this condition — Past sales move with a customer. Use Slowly changing dimension to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「数据仓库与数据治理」的交付评审，审查[我的样稿与原始记录]。验收对象为“统一数据模型、字典、血缘和质量规则”。先独立判断，再处理“客户换城后去年销售被挪走”。用“缓慢变化维度”复核这一方案——按交易时点关联历史版本以保留原归属。把聚合值追到样本原行。分母漂移和重复关联往往能通过表面格式检查。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Data warehousing and governance. Deliverable — Models, catalogue, lineage and quality rules. Record your judgment before testing this change — Past sales move with a customer. Evaluate the following proposal using Slowly changing dimension — Join the version valid at transaction time. Trace aggregates to raw rows. Denominator drift and duplicate joins can pass format checks. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

客户换城后去年销售被挪走。按交易时点关联历史版本以保留原归属。把聚合值追到样本原行。分母漂移和重复关联往往能通过表面格式检查。

Past sales move with a customer. Join the version valid at transaction time. Trace aggregates to raw rows. Denominator drift and duplicate joins can pass format checks.

### 350　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[管理问题与指标树 · Decisions and metrics](unit-20.md#k88-01) | [指标口径 · Metric definition](atlas-17.md#k38-01) <br>[指标树 · Metric tree](atlas-23.md#kx38-1a) <br>[指标字典 · Metric dictionary](atlas-23.md#kx38-1b) <br>[指标分解 · Metric decomposition](atlas-13.md#k03-06) | [借阅指标树<br>loan metrics](project-88.md#s01) |
| 02　[来源与血缘 · Lineage](unit-20.md#k88-02) | [数据血缘 · Data lineage](atlas-26.md#kt88-01) <br>[数据溯源 · Data provenance](atlas-17.md#k34-11) <br>[字段映射 · Field mapping](atlas-14.md#k10-04) <br>[统计口径 · Statistical scope](atlas-14.md#k09-06) | [原始行到图表路径<br>row-to-chart trace](project-88.md#s02) |
| 03　[事实粒度 · Fact grain](unit-20.md#k88-03) | [数据粒度 · Data grain](atlas-26.md#kt88-02) <br>[维度建模 · Dimensional modeling](atlas-17.md#k38-03) <br>[事实表 · Fact table](atlas-23.md#kx38-3a) <br>[维度表 · Dimension table](atlas-24.md#kx38-3b) <br>[唯一键 · Unique key](atlas-08.md#ko18-22) <br>[复合键 · Composite key](atlas-08.md#ko18-118) | [六笔借阅事实表<br>loan fact table](project-88.md#s03) |
| 04　[采集与埋点 · Instrumentation](unit-20.md#k88-04) | [事件埋点 · Event tracking](atlas-17.md#k38-02) <br>[埋点方案 · Tracking plan](atlas-23.md#kx38-2a) <br>[埋点实现 · Instrumentation implementation](atlas-23.md#kx38-2b) <br>[连接器 · Connector](atlas-14.md#k11-01) | [事件样本<br>event sample](project-88.md#s04) |
| 05　[更新与历史 · Refresh and history](unit-20.md#k88-05) | [数据新鲜度 · Data freshness](atlas-26.md#kt88-04) <br>[数据断流 · Data outage](atlas-17.md#k38-04) <br>[刷新频率 · Refresh cadence](atlas-17.md#k38-06) <br>[拉链表 · Type 2 slowly changing dimension](atlas-24.md#kx38-4a) <br>[快照表 · Snapshot table](atlas-24.md#kx38-4b) | [最近刷新记录<br>refresh log](project-88.md#s05) |
| 06　[缺失和异常 · Data quality](unit-20.md#k88-06) | [缺失模式 · Missingness pattern](atlas-17.md#k38-05) <br>[脏数据标记 · Dirty flag](atlas-13.md#k06-15) <br>[零分母 · Zero denominator](atlas-08.md#ko18-6) <br>[非空计数 · COUNTA](atlas-08.md#ko18-36) <br>[空白计数 · COUNTBLANK](atlas-08.md#ko18-37) <br>[缺失值填补 · Imputation](atlas-08.md#ko18-120) | [空白和零对比<br>blank vs zero](project-88.md#s06) |
| 07　[关联与重复 · Join multiplicity](unit-20.md#k88-07) | [外键约束 · Foreign key constraint](atlas-13.md#k06-08) <br>[关联基数 · Join cardinality](atlas-13.md#k06-09) <br>[内连接 · Inner join](atlas-08.md#ko18-112) <br>[左连接 · Left join](atlas-08.md#ko18-113) <br>[全外连接 · Full outer join](atlas-08.md#ko18-114) <br>[反连接 · Anti join](atlas-08.md#ko18-115) <br>[一对多 · One-to-many](atlas-08.md#ko18-116) <br>[多对多 · Many-to-many](atlas-08.md#ko18-117) | [关联前后行数<br>join counts](project-88.md#s07) |
| 08　[整形和透视 · Reshaping](unit-20.md#k88-08) | [透视表 · Pivot table](atlas-08.md#ko18-31) <br>[长表 · Long format](atlas-08.md#ko18-32) <br>[分类汇总 · SUBTOTAL](atlas-08.md#ko18-58) <br>[纵向堆叠 · VSTACK](atlas-08.md#ko18-71) <br>[横向堆叠 · HSTACK](atlas-08.md#ko18-72) <br>[宽表 · Wide format](atlas-08.md#ko18-122) <br>[逆透视 · Unpivot](atlas-08.md#ko18-123) | [周度宽长表<br>weekly tables](project-88.md#s08) |
| 09　[语义层与权限 · Semantics and access](unit-20.md#k88-09) | [语义层 · Semantic layer](atlas-26.md#kt88-03) <br>[角色访问控制 · RBAC](atlas-25.md#kt61-26) <br>[最小权限 · Least privilege](atlas-18.md#k40-10) <br>[数据最小化 · Data minimization](atlas-18.md#k40-12) | [按角色可见字段<br>visible fields](project-88.md#s09) |
| 10　[查询与性能 · Query performance](unit-20.md#k88-16) | [时间复杂度 · Time complexity](atlas-13.md#k06-02) <br>[倒排索引 · Inverted index](atlas-26.md#kt69-02) <br>[批处理 · Batch processing](atlas-21.md#kx11-3a) <br>[实时处理 · Real-time processing](atlas-21.md#kx11-3b) | [查询计时表<br>query timings](project-88.md#s16) |
| 11　[对账与发布 · Reconcile and release](unit-20.md#k88-17) | [勾稽关系 · Cross-check relationship](atlas-19.md#k53-05) <br>[用户验收测试 · UAT](atlas-26.md#kt70-04) <br>[并行运行 · Parallel run](atlas-26.md#kt70-05) <br>[流水线门禁 · Pipeline gate](atlas-17.md#k40-03) | [独立手算结果<br>manual audit](project-88.md#s17) |
| 12　[告警和变更 · Monitoring and change](unit-20.md#k88-18) | [告警阈值 · Alert threshold](atlas-17.md#k40-05) <br>[事后复盘 · Post-incident review](atlas-18.md#k40-07) <br>[数据漂移 · Data drift](atlas-24.md#kx38-6a) <br>[概念漂移 · Concept drift](atlas-24.md#kx38-6b) <br>[变更日志 · Changelog](atlas-13.md#k05-14) | [断流告警和处理单<br>stale data response](project-88.md#s18) |
| 13　[业务指标树与统一口径 · Metric trees and definitions](unit-12.md#k38-01) | [指标口径 · Metric definition](atlas-17.md#k38-01) | [退款进入分子或分母的规则<br>refund policy for both counts](studio-38.md#t38-01) |
| 14　[数据采集与埋点方案 · Analytics instrumentation](unit-12.md#k38-02) | [事件埋点 · Event tracking](atlas-17.md#k38-02) | [唯一事件键与重复次数<br>event key and repeat count](studio-38.md#t38-02) |
| 15　[数据管道与仓库建模 · Data pipelines and warehouses](unit-12.md#k38-03) | [维度建模 · Dimensional modeling](atlas-17.md#k38-03) | [账户到个人的聚合规则<br>account-to-person aggregation](studio-38.md#t38-03) |
| 16　[数据质量与异常监测 · Data quality monitoring](unit-12.md#k38-04) | [数据断流 · Data outage](atlas-17.md#k38-04) | [缺失时段与真零区分<br>missing interval versus real zero](studio-38.md#t38-04) |
| 17　[探索性数据分析 · Exploratory data analysis](unit-12.md#k38-05) | [缺失模式 · Missingness pattern](atlas-17.md#k38-05) | [分层后的缺失比例<br>missingness by stratum](studio-38.md#t38-05) |
| 18　[经营看板与自动报告 · BI dashboards and reporting](unit-12.md#k38-06) | [刷新频率 · Refresh cadence](atlas-17.md#k38-06) | [最近完整数据对应时间<br>latest complete observation time](studio-38.md#t38-06) |
| 19　[权限清单与离职回收 · Access reviews and offboarding](unit-13.md#k40-10) | [最小权限 · Least privilege](atlas-18.md#k40-10) | [到期授权的撤销记录<br>revocation record for expired grant](studio-40.md#t40-10) |
| 20　[隐私设置与个人数据管理 · Privacy settings and personal data](unit-13.md#k40-12) | [数据最小化 · Data minimization](atlas-18.md#k40-12) | [用途未说明的字段<br>fields lacking a stated purpose](studio-40.md#t40-12) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f21)　·　[加州大学伯克利分校 · Data 8 课程大纲 · UC Berkeley · Data 8 syllabus](https://data8.org/su26/syllabus/)　·　[华盛顿大学 CSE442 交互可视化 · University of Washington CSE442](https://courses.cs.washington.edu/courses/cse442/26wi/a3.html)

**延伸阅读 · Companion studies**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　·　[P88 DashboardQA: Benchmarking Multimodal Agents for Question Answering on Interactive Dashboards](PROJECT-RESEARCH.md#p88)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-20.md#l349)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-21.md#l351)

---

<a id="l351"></a>

## 351　实时数据管道 · Streaming data pipeline

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C619　实时异常监测与值班台 · Anomaly monitoring desk](prompts/cases-07.md#c619)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-07.md#c619)

> 为[事件流]写告警窗口、重复合并与恢复标准。
>
> Define alert windows, grouping and recovery for [events].

**交付 · Deliverable**　可回放事件、延迟监测与补数测试 · Replayable events, latency and backfill tests

21 个技能分区 · units　/　47 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f21)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备原始表、字段定义和一条已知结果，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A source table, field definitions and one known result.

2. **试作 · Prototype**　把“可回放事件、延迟监测与补数测试”缩成能单独检查的一个样本，用“事件时间”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Replayable events, latency and backfill tests). Annotate the first decision involving Event time. Save the original.

3. **变式 · Stress test**　加入“午夜前订单凌晨到达”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Order arrives after midnight. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　按发生时间归日并留补算路径。按同一方法完成其余部分，交付“可回放事件、延迟监测与补数测试”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Use original time and recompute late arrivals. Apply the check across the full deliverable (Replayable events, latency and backfill tests). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 事件时间 · Event time

事件实际发生时刻

When an event actually occurred

![事件时间 · Event time · 午夜前订单凌晨到达 · Order arrives after midnight → 按发生时间归日并留补算路径 · Use original time and recompute late arrivals](figures/lab-351.png)

**初阶 · Start**

我是第一次做「实时数据管道」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“事件时间”（事件实际发生时刻），让我指出它在哪里起作用。说明离完成“可回放事件、延迟监测与补数测试”还差哪一步。

I am new to Streaming data pipeline. Ask who will use the result and what materials I have. Demonstrate Event time (When an event actually occurred) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Replayable events, latency and backfill tests.

**中阶 · Compare**

为「实时数据管道」准备两版“可回放事件、延迟监测与补数测试”。先列所需材料（原始表、字段定义和一条已知结果），缺项留空。A 按正常条件试作，B 只引入“午夜前订单凌晨到达”。对照“事件时间”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Streaming data pipeline. Target — Replayable events, latency and backfill tests. Gather the inputs (A source table, field definitions and one known result) and mark gaps. Build a baseline, then vary only this condition — Order arrives after midnight. Use Event time to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「实时数据管道」的交付评审，审查[我的样稿与原始记录]。验收对象为“可回放事件、延迟监测与补数测试”。先独立判断，再处理“午夜前订单凌晨到达”。用“事件时间”复核这一方案——按发生时间归日并留补算路径。把聚合值追到样本原行。分母漂移和重复关联往往能通过表面格式检查。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Streaming data pipeline. Deliverable — Replayable events, latency and backfill tests. Record your judgment before testing this change — Order arrives after midnight. Evaluate the following proposal using Event time — Use original time and recompute late arrivals. Trace aggregates to raw rows. Denominator drift and duplicate joins can pass format checks. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

午夜前订单凌晨到达。按发生时间归日并留补算路径。把聚合值追到样本原行。分母漂移和重复关联往往能通过表面格式检查。

Order arrives after midnight. Use original time and recompute late arrivals. Trace aggregates to raw rows. Denominator drift and duplicate joins can pass format checks.

### 351　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[业务指标树与统一口径 · Metric trees and definitions](unit-12.md#k38-01) | [指标口径 · Metric definition](atlas-17.md#k38-01) | [退款进入分子或分母的规则<br>refund policy for both counts](studio-38.md#t38-01) |
| 02　[数据采集与埋点方案 · Analytics instrumentation](unit-12.md#k38-02) | [事件埋点 · Event tracking](atlas-17.md#k38-02) | [唯一事件键与重复次数<br>event key and repeat count](studio-38.md#t38-02) |
| 03　[数据管道与仓库建模 · Data pipelines and warehouses](unit-12.md#k38-03) | [维度建模 · Dimensional modeling](atlas-17.md#k38-03) | [账户到个人的聚合规则<br>account-to-person aggregation](studio-38.md#t38-03) |
| 04　[数据质量与异常监测 · Data quality monitoring](unit-12.md#k38-04) | [数据断流 · Data outage](atlas-17.md#k38-04) | [缺失时段与真零区分<br>missing interval versus real zero](studio-38.md#t38-04) |
| 05　[探索性数据分析 · Exploratory data analysis](unit-12.md#k38-05) | [缺失模式 · Missingness pattern](atlas-17.md#k38-05) | [分层后的缺失比例<br>missingness by stratum](studio-38.md#t38-05) |
| 06　[经营看板与自动报告 · BI dashboards and reporting](unit-12.md#k38-06) | [刷新频率 · Refresh cadence](atlas-17.md#k38-06) | [最近完整数据对应时间<br>latest complete observation time](studio-38.md#t38-06) |
| 07　[无代码跨应用自动化 · No-code app automation](unit-04.md#k11-01) | [连接器 · Connector](atlas-14.md#k11-01) | [只读连接的停止位置<br>read-only stopping point](studio-11.md#t11-01) |
| 08　[定时任务与事件触发 · Schedules and event triggers](unit-04.md#k11-02) | [触发器 · Trigger](atlas-14.md#k11-02) | [两次通知的事件编号<br>event IDs on both notices](studio-11.md#t11-02) |
| 09　[批量任务与队列 · Batch tasks and queues](unit-04.md#k11-03) | [队列 · Queue](atlas-14.md#k11-03) | [阻塞任务和可执行任务<br>blocked and eligible tasks](studio-11.md#t11-03) |
| 10　[工具调用与参数约束 · Tool calls and parameter rules](unit-04.md#k11-05) | [参数校验 · Parameter validation](atlas-14.md#k11-05) | [缺参后的拒绝原因<br>reason for rejecting incomplete input](studio-11.md#t11-05) |
| 11　[多步骤状态与断点续跑 · Workflow state and resumption](unit-04.md#k11-08) | [检查点 · Checkpoint](atlas-14.md#k11-08) | [可恢复的最近状态<br>last recoverable state](studio-11.md#t11-08) |
| 12　[异常重试与重复执行检查 · Retries and duplicate prevention](unit-04.md#k11-11) | [幂等性 · Idempotency](atlas-14.md#k11-11) | [重试后的唯一结果数<br>distinct outcomes after retries](studio-11.md#t11-11) |
| 13　[模型效果评测与回归 · Model evaluations and regression](unit-04.md#k11-12) | [回归测试 · Regression test](atlas-14.md#k11-12) | [修复前后同组测试记录<br>matched regression results](studio-11.md#t11-12) |
| 14　[运行日志与成本估算 · Run logs and cost estimates](unit-04.md#k11-13) | [令牌用量 · Token usage](atlas-14.md#k11-13) | [删减前后的必要上下文<br>essential context retained](studio-11.md#t11-13) |
| 15　[来源与血缘 · Lineage](unit-20.md#k88-02) | [数据血缘 · Data lineage](atlas-26.md#kt88-01) <br>[数据溯源 · Data provenance](atlas-17.md#k34-11) <br>[字段映射 · Field mapping](atlas-14.md#k10-04) <br>[统计口径 · Statistical scope](atlas-14.md#k09-06) | [原始行到图表路径<br>row-to-chart trace](project-88.md#s02) |
| 16　[事实粒度 · Fact grain](unit-20.md#k88-03) | [数据粒度 · Data grain](atlas-26.md#kt88-02) <br>[维度建模 · Dimensional modeling](atlas-17.md#k38-03) <br>[事实表 · Fact table](atlas-23.md#kx38-3a) <br>[维度表 · Dimension table](atlas-24.md#kx38-3b) <br>[唯一键 · Unique key](atlas-08.md#ko18-22) <br>[复合键 · Composite key](atlas-08.md#ko18-118) | [六笔借阅事实表<br>loan fact table](project-88.md#s03) |
| 17　[采集与埋点 · Instrumentation](unit-20.md#k88-04) | [事件埋点 · Event tracking](atlas-17.md#k38-02) <br>[埋点方案 · Tracking plan](atlas-23.md#kx38-2a) <br>[埋点实现 · Instrumentation implementation](atlas-23.md#kx38-2b) <br>[连接器 · Connector](atlas-14.md#k11-01) | [事件样本<br>event sample](project-88.md#s04) |
| 18　[更新与历史 · Refresh and history](unit-20.md#k88-05) | [数据新鲜度 · Data freshness](atlas-26.md#kt88-04) <br>[数据断流 · Data outage](atlas-17.md#k38-04) <br>[刷新频率 · Refresh cadence](atlas-17.md#k38-06) <br>[拉链表 · Type 2 slowly changing dimension](atlas-24.md#kx38-4a) <br>[快照表 · Snapshot table](atlas-24.md#kx38-4b) | [最近刷新记录<br>refresh log](project-88.md#s05) |
| 19　[缺失和异常 · Data quality](unit-20.md#k88-06) | [缺失模式 · Missingness pattern](atlas-17.md#k38-05) <br>[脏数据标记 · Dirty flag](atlas-13.md#k06-15) <br>[零分母 · Zero denominator](atlas-08.md#ko18-6) <br>[非空计数 · COUNTA](atlas-08.md#ko18-36) <br>[空白计数 · COUNTBLANK](atlas-08.md#ko18-37) <br>[缺失值填补 · Imputation](atlas-08.md#ko18-120) | [空白和零对比<br>blank vs zero](project-88.md#s06) |
| 20　[关联与重复 · Join multiplicity](unit-20.md#k88-07) | [外键约束 · Foreign key constraint](atlas-13.md#k06-08) <br>[关联基数 · Join cardinality](atlas-13.md#k06-09) <br>[内连接 · Inner join](atlas-08.md#ko18-112) <br>[左连接 · Left join](atlas-08.md#ko18-113) <br>[全外连接 · Full outer join](atlas-08.md#ko18-114) <br>[反连接 · Anti join](atlas-08.md#ko18-115) <br>[一对多 · One-to-many](atlas-08.md#ko18-116) <br>[多对多 · Many-to-many](atlas-08.md#ko18-117) | [关联前后行数<br>join counts](project-88.md#s07) |
| 21　[告警和变更 · Monitoring and change](unit-20.md#k88-18) | [告警阈值 · Alert threshold](atlas-17.md#k40-05) <br>[事后复盘 · Post-incident review](atlas-18.md#k40-07) <br>[数据漂移 · Data drift](atlas-24.md#kx38-6a) <br>[概念漂移 · Concept drift](atlas-24.md#kx38-6b) <br>[变更日志 · Changelog](atlas-13.md#k05-14) | [断流告警和处理单<br>stale data response](project-88.md#s18) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f21)　·　[加州大学伯克利分校 · Data 8 课程大纲 · UC Berkeley · Data 8 syllabus](https://data8.org/su26/syllabus/)　·　[加州大学伯克利分校 · 大语言模型智能体课程 · UC Berkeley · LLM agents course](https://rdi.berkeley.edu/llm-agents/f24)

**延伸阅读 · Companion studies**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　·　[R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-21.md#l350)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-21.md#l352)

---

<a id="l352"></a>

## 352　地理信息系统 GIS · GIS project

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C624　地址标准化与地名匹配 · Address matching](prompts/cases-07.md#c624)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-07.md#c624)

> 从[地址样本]统一别名、保留原文，给重名地的澄清问题。
>
> Normalize [addresses], preserve originals and query ambiguous names.

**[C987　工程测量与地形底图 · Survey and terrain mapping](prompts/cases-34.md#c987)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-34.md#c987)

> 依据[模拟测点]写坐标系、高程基准和闭合误差检查。
>
> Specify reference system, datum and closure checks for [survey points].

**[C1104　社区健康服务可及性地图 · Health access atlas](prompts/cases-42.md#c1104)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-42.md#c1104)

> 用[公共服务点]估算交通时间，标明覆盖和缺数据区域。
>
> Estimate travel times to [public services] and map data gaps.

**交付 · Deliverable**　空间数据层、专题地图与精度说明 · Spatial layers, maps and accuracy notes

15 个技能分区 · units　/　16 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f21)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备原始表、字段定义和一条已知结果，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A source table, field definitions and one known result.

2. **试作 · Prototype**　把“空间数据层、专题地图与精度说明”缩成能单独检查的一个样本，用“坐标参考系”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Spatial layers, maps and accuracy notes). Annotate the first decision involving Coordinate reference system. Save the original.

3. **变式 · Stress test**　加入“两层道路整体错位”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Road layers are offset. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　核来源坐标并转换，直接改标签无效。按同一方法完成其余部分，交付“空间数据层、专题地图与精度说明”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Transform coordinates rather than relabelling values. Apply the check across the full deliverable (Spatial layers, maps and accuracy notes). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 坐标参考系 · Coordinate reference system

把坐标数值对应至地表的约定

How coordinates refer to Earth

![坐标参考系 · Coordinate reference system · 两层道路整体错位 · Road layers are offset → 核来源坐标并转换，直接改标签无效 · Transform coordinates rather than relabelling values](figures/lab-352.png)

**初阶 · Start**

我是第一次做「地理信息系统 GIS」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“坐标参考系”（把坐标数值对应至地表的约定），让我指出它在哪里起作用。说明离完成“空间数据层、专题地图与精度说明”还差哪一步。

I am new to GIS project. Ask who will use the result and what materials I have. Demonstrate Coordinate reference system (How coordinates refer to Earth) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Spatial layers, maps and accuracy notes.

**中阶 · Compare**

为「地理信息系统 GIS」准备两版“空间数据层、专题地图与精度说明”。先列所需材料（原始表、字段定义和一条已知结果），缺项留空。A 按正常条件试作，B 只引入“两层道路整体错位”。对照“坐标参考系”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for GIS project. Target — Spatial layers, maps and accuracy notes. Gather the inputs (A source table, field definitions and one known result) and mark gaps. Build a baseline, then vary only this condition — Road layers are offset. Use Coordinate reference system to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「地理信息系统 GIS」的交付评审，审查[我的样稿与原始记录]。验收对象为“空间数据层、专题地图与精度说明”。先独立判断，再处理“两层道路整体错位”。用“坐标参考系”复核这一方案——核来源坐标并转换，直接改标签无效。把聚合值追到样本原行。分母漂移和重复关联往往能通过表面格式检查。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for GIS project. Deliverable — Spatial layers, maps and accuracy notes. Record your judgment before testing this change — Road layers are offset. Evaluate the following proposal using Coordinate reference system — Transform coordinates rather than relabelling values. Trace aggregates to raw rows. Denominator drift and duplicate joins can pass format checks. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

两层道路整体错位。核来源坐标并转换，直接改标签无效。把聚合值追到样本原行。分母漂移和重复关联往往能通过表面格式检查。

Road layers are offset. Transform coordinates rather than relabelling values. Trace aggregates to raw rows. Denominator drift and duplicate joins can pass format checks.

### 352　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[业务指标树与统一口径 · Metric trees and definitions](unit-12.md#k38-01) | [指标口径 · Metric definition](atlas-17.md#k38-01) | [退款进入分子或分母的规则<br>refund policy for both counts](studio-38.md#t38-01) |
| 02　[数据管道与仓库建模 · Data pipelines and warehouses](unit-12.md#k38-03) | [维度建模 · Dimensional modeling](atlas-17.md#k38-03) | [账户到个人的聚合规则<br>account-to-person aggregation](studio-38.md#t38-03) |
| 03　[探索性数据分析 · Exploratory data analysis](unit-12.md#k38-05) | [缺失模式 · Missingness pattern](atlas-17.md#k38-05) | [分层后的缺失比例<br>missingness by stratum](studio-38.md#t38-05) |
| 04　[地理信息与空间分析 · GIS and spatial analytics](unit-12.md#k38-13) | [空间自相关 · Spatial autocorrelation](atlas-17.md#k38-13) | [跨区重复样本清单<br>observations shared across regions](studio-38.md#t38-13) |
| 05　[数据故事与可视化选择 · Data storytelling](unit-12.md#k38-14) | [图表类型匹配 · Chart-type fit](atlas-17.md#k38-14) | [十二项的排序与可读标签<br>ordered legible labels for twelve items](studio-38.md#t38-14) |
| 06　[场地分析与日照资料 · Site and daylight studies](unit-17.md#k57-02) | [建筑间距 · Building separation](atlas-20.md#k57-02) | [各自量距的起止基准<br>measurement reference points](studio-57.md#t57-02) |
| 07　[概念体块与功能分区 · Massing and zoning concepts](unit-18.md#k57-03) | [功能分区 · Functional zoning](atlas-20.md#k57-03) | [共享时段的相互冲突需求<br>competing needs during shared hours](studio-57.md#t57-03) |
| 08　[建筑平立剖图识读 · Plans, elevations and sections](unit-18.md#k57-04) | [轴网 · Grid](atlas-20.md#k57-04) | [轴号和楼层的唯一对应<br>unique grid and floor references](studio-57.md#t57-04) |
| 09　[建筑效果图与视角 · Architectural visualization](unit-18.md#k57-05) | [视点高度 · Eye level](atlas-20.md#k57-05) | [坐姿下新增的遮挡范围<br>extra occlusion at seated height](studio-57.md#t57-05) |
| 10　[街区更新与公共空间评估 · Neighborhood renewal](unit-18.md#k57-11) | [街道界面 · Street frontage](atlas-20.md#k57-11) | [营业与闭店时的界面变化<br>frontage during and after opening](studio-57.md#t57-11) |
| 11　[城市交通与步行可达性 · Urban mobility and walkability](unit-18.md#k57-12) | [过街设施 · Crossing facility](atlas-20.md#k57-12) | [绕行距离与待核过街条件<br>detour and unverified crossing conditions](studio-57.md#t57-12) |
| 12　[景观设计与场地叙事 · Landscape architecture](unit-18.md#k57-13) | [场所记忆 · Place memory](atlas-20.md#k57-13) | [口述地点与图上位置差异<br>oral account versus map location](studio-57.md#t57-13) |
| 13　[信息图设计 · Infographics](unit-01.md#k01-06) | [视觉编码 · Visual encoding](atlas-12.md#k01-06) | [去色后的类别识别结果<br>greyscale category recognition](studio-01.md#t01-06) |
| 14　[地图与导视系统 · Maps and wayfinding](unit-01.md#k01-07) | [图例 · Legend](atlas-12.md#k01-07) | [符号与图例的逐项配对<br>symbol-to-key matches](studio-01.md#t01-07) |
| 15　[地质、地理与地形判读 · Geology and terrain](unit-09.md#k28-10) | [等高线 · Contour line](atlas-16.md#k28-10) | [图上相邻线的实际高差<br>height difference across contours](studio-28.md#t28-10) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f21)　·　[加州大学伯克利分校 · Data 8 课程大纲 · UC Berkeley · Data 8 syllabus](https://data8.org/su26/syllabus/)　·　[麻省理工学院 · 城市设计现场观察课 · MIT · Urban design field observation](https://ocw.mit.edu/courses/11-328j-urban-design-skills-observing-interpreting-and-representing-the-city-fall-2004/)

**延伸阅读 · Companion studies**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　·　[R57 街道实测与感知 · Street use and perception](STUDIO-RESEARCH.md#r57)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-21.md#l351)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-21.md#l353)

---

<a id="l353"></a>

## 353　遥感与土地变化研究 · Remote sensing

**[加练 M109　同一片地颜色变了是不是变化 · Check apparent changes in satellite images · Practice](fieldbook/practice-19.md#m109)**

> 对齐[两期影像的日期、波段和分辨率]，先标云影、季节和错位。用不变地物复核后再列可能变化的区域。

> Compare [two image dates, bands and resolution]. Mask cloud, seasonal and alignment issues. Verify stable landmarks before listing possible changes.

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C1046　海滩侵蚀与岸线变化 · Coastal erosion observation](prompts/cases-38.md#c1046)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-38.md#c1046)

> 对[多期岸线图]统一潮位参考，标出位置误差带。
>
> Align [shorelines] to tidal reference and map uncertainty.

**[C1212　地球观测数据产品交付 · Earth observation data products](prompts/cases-51.md#c1212)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-51.md#c1212)

> 根据[遥感产品]写覆盖日期、质量掩膜和不可判读区域说明。
>
> Describe coverage, quality masks and unobservable areas in [imagery].

**交付 · Deliverable**　跨期影像对照、分类结果与误差表 · Change maps, classification and error matrix

17 个技能分区 · units　/　18 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f21)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备原始表、字段定义和一条已知结果，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A source table, field definitions and one known result.

2. **试作 · Prototype**　把“跨期影像对照、分类结果与误差表”缩成能单独检查的一个样本，用“影像配准”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Change maps, classification and error matrix). Annotate the first decision involving Image registration. Save the original.

3. **变式 · Stress test**　加入“河岸出现双重边缘”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Double edge along river. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　先测固定地物偏差再判变化。按同一方法完成其余部分，交付“跨期影像对照、分类结果与误差表”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Check fixed landmarks before declaring change. Apply the check across the full deliverable (Change maps, classification and error matrix). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 影像配准 · Image registration

对齐多期影像中的相同位置

Align corresponding sites across images

![影像配准 · Image registration · 河岸出现双重边缘 · Double edge along river → 先测固定地物偏差再判变化 · Check fixed landmarks before declaring change](figures/lab-353.png)

**初阶 · Start**

我是第一次做「遥感与土地变化研究」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“影像配准”（对齐多期影像中的相同位置），让我指出它在哪里起作用。说明离完成“跨期影像对照、分类结果与误差表”还差哪一步。

I am new to Remote sensing. Ask who will use the result and what materials I have. Demonstrate Image registration (Align corresponding sites across images) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Change maps, classification and error matrix.

**中阶 · Compare**

为「遥感与土地变化研究」准备两版“跨期影像对照、分类结果与误差表”。先列所需材料（原始表、字段定义和一条已知结果），缺项留空。A 按正常条件试作，B 只引入“河岸出现双重边缘”。对照“影像配准”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Remote sensing. Target — Change maps, classification and error matrix. Gather the inputs (A source table, field definitions and one known result) and mark gaps. Build a baseline, then vary only this condition — Double edge along river. Use Image registration to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「遥感与土地变化研究」的交付评审，审查[我的样稿与原始记录]。验收对象为“跨期影像对照、分类结果与误差表”。先独立判断，再处理“河岸出现双重边缘”。用“影像配准”复核这一方案——先测固定地物偏差再判变化。把聚合值追到样本原行。分母漂移和重复关联往往能通过表面格式检查。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Remote sensing. Deliverable — Change maps, classification and error matrix. Record your judgment before testing this change — Double edge along river. Evaluate the following proposal using Image registration — Check fixed landmarks before declaring change. Trace aggregates to raw rows. Denominator drift and duplicate joins can pass format checks. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

河岸出现双重边缘。先测固定地物偏差再判变化。把聚合值追到样本原行。分母漂移和重复关联往往能通过表面格式检查。

Double edge along river. Check fixed landmarks before declaring change. Trace aggregates to raw rows. Denominator drift and duplicate joins can pass format checks.

### 353　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[数据管道与仓库建模 · Data pipelines and warehouses](unit-12.md#k38-03) | [维度建模 · Dimensional modeling](atlas-17.md#k38-03) | [账户到个人的聚合规则<br>account-to-person aggregation](studio-38.md#t38-03) |
| 02　[数据质量与异常监测 · Data quality monitoring](unit-12.md#k38-04) | [数据断流 · Data outage](atlas-17.md#k38-04) | [缺失时段与真零区分<br>missing interval versus real zero](studio-38.md#t38-04) |
| 03　[探索性数据分析 · Exploratory data analysis](unit-12.md#k38-05) | [缺失模式 · Missingness pattern](atlas-17.md#k38-05) | [分层后的缺失比例<br>missingness by stratum](studio-38.md#t38-05) |
| 04　[回归分析与因果推断 · Regression and causal analysis](unit-12.md#k38-10) | [混杂变量 · Confounding variable](atlas-17.md#k38-10) | [干预前的组间差异<br>pre-intervention group gap](studio-38.md#t38-10) |
| 05　[地理信息与空间分析 · GIS and spatial analytics](unit-12.md#k38-13) | [空间自相关 · Spatial autocorrelation](atlas-17.md#k38-13) | [跨区重复样本清单<br>observations shared across regions](studio-38.md#t38-13) |
| 06　[数据故事与可视化选择 · Data storytelling](unit-12.md#k38-14) | [图表类型匹配 · Chart-type fit](atlas-17.md#k38-14) | [十二项的排序与可读标签<br>ordered legible labels for twelve items](studio-38.md#t38-14) |
| 07　[水电账单与能耗基线 · Utility bills and baselines](unit-18.md#k59-01) | [基线年 · Baseline year](atlas-20.md#k59-01) | [含与不含异常值的基线<br>baseline sensitivity to outlier](studio-59.md#t59-01) |
| 08　[环境监测与趋势图表 · Environmental monitoring](unit-18.md#k59-09) | [时间序列 · Time series](atlas-20.md#k59-09) | [中断日期与趋势图断点<br>missing day and break on chart](studio-59.md#t59-09) |
| 09　[生态调查与物种记录 · Ecological observations](unit-18.md#k59-10) | [样方 · Quadrat](atlas-20.md#k59-10) | [移动前后样方的共同覆盖区<br>shared area of both quadrats](studio-59.md#t59-10) |
| 10　[气候影响与适应规划资料 · Climate adaptation briefs](unit-18.md#k59-11) | [气候情景 · Climate scenario](atlas-20.md#k59-11) | [新增十年的情景假设<br>scenario assumptions for the added decade](studio-59.md#t59-11) |
| 11　[问题定义与基线模型 · Problem framing and baselines](unit-12.md#k39-01) | [基线模型 · Baseline model](atlas-17.md#k39-01) | [多数类基线的逐类召回<br>recall by class at baseline](studio-39.md#t39-01) |
| 12　[训练数据整理与标注 · Training data and annotation](unit-12.md#k39-02) | [标注一致性 · Label consistency](atlas-17.md#k39-02) | [争议样本与标注准则<br>disputed example and rule](studio-39.md#t39-02) |
| 13　[特征设计与数据泄漏检查 · Features and leakage checks](unit-12.md#k39-03) | [数据泄漏 · Data leakage](atlas-17.md#k39-03) | [跨集合的同源编号<br>shared origin IDs across splits](studio-39.md#t39-03) |
| 14　[训练集划分与交叉验证 · Splits and cross-validation](unit-12.md#k39-04) | [分层抽样 · Stratified sampling](atlas-17.md#k39-04) | [稀有类无法分层的记录<br>rare class split limitation](studio-39.md#t39-04) |
| 15　[分类、回归与聚类 · Classification, regression and clustering](unit-13.md#k39-05) | [过拟合 · Overfitting](atlas-17.md#k39-05) | [训练与验证误差拐点<br>training and validation turning points](studio-39.md#t39-05) |
| 16　[图像识别与目标检测 · Image classification and detection](unit-13.md#k39-07) | [边界框 · Bounding box](atlas-17.md#k39-07) | [可见部分与标框边界<br>visible extent and box](studio-39.md#t39-07) |
| 17　[评估指标与错误分析 · Metrics and error analysis](unit-13.md#k39-10) | [混淆矩阵 · Confusion matrix](atlas-17.md#k39-10) | [每类真实数与预测数<br>true and predicted counts by class](studio-39.md#t39-10) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f21)　·　[加州大学伯克利分校 · Data 8 课程大纲 · UC Berkeley · Data 8 syllabus](https://data8.org/su26/syllabus/)　·　[麻省理工学院 · 可持续设计课程 · MIT · Design for sustainability](https://ocw.mit.edu/courses/1-964-design-for-sustainability-fall-2006/)

**延伸阅读 · Companion studies**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　·　[R59 碳核算不确定性 · Carbon uncertainty](STUDIO-RESEARCH.md#r59)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-21.md#l352)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-21.md#l354)

---

<a id="l354"></a>

## 354　销量预测与补货策略 · Demand forecasting

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C748　时尚商品企划与季末清货 · Fashion merchandising](prompts/cases-17.md#c748)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-17.md#c748)

> 对[款色码销量]区分真滞销与缺码，按剩余季长比较折扣。
>
> Separate slow stock from missing sizes in [sales]. Compare markdowns.

**交付 · Deliverable**　回测、预测区间与订货模拟 · Backtests, intervals and order simulation

19 个技能分区 · units　/　20 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f21)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备原始表、字段定义和一条已知结果，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A source table, field definitions and one known result.

2. **试作 · Prototype**　把“回测、预测区间与订货模拟”缩成能单独检查的一个样本，用“滚动回测”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Backtests, intervals and order simulation). Annotate the first decision involving Rolling backtest. Save the original.

3. **变式 · Stress test**　加入“节后数据参与节前预测”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Post-holiday data leaks into forecast. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　冻结每轮可见日期防止偷看未来。按同一方法完成其余部分，交付“回测、预测区间与订货模拟”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Freeze each data cutoff to avoid hindsight. Apply the check across the full deliverable (Backtests, intervals and order simulation). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 滚动回测 · Rolling backtest

沿时间轴重复模拟当时预测

Repeat forecasts at successive dates

![滚动回测 · Rolling backtest · 节后数据参与节前预测 · Post-holiday data leaks into forecast → 冻结每轮可见日期防止偷看未来 · Freeze each data cutoff to avoid hindsight](figures/lab-354.png)

**初阶 · Start**

我是第一次做「销量预测与补货策略」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“滚动回测”（沿时间轴重复模拟当时预测），让我指出它在哪里起作用。说明离完成“回测、预测区间与订货模拟”还差哪一步。

I am new to Demand forecasting. Ask who will use the result and what materials I have. Demonstrate Rolling backtest (Repeat forecasts at successive dates) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Backtests, intervals and order simulation.

**中阶 · Compare**

为「销量预测与补货策略」准备两版“回测、预测区间与订货模拟”。先列所需材料（原始表、字段定义和一条已知结果），缺项留空。A 按正常条件试作，B 只引入“节后数据参与节前预测”。对照“滚动回测”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Demand forecasting. Target — Backtests, intervals and order simulation. Gather the inputs (A source table, field definitions and one known result) and mark gaps. Build a baseline, then vary only this condition — Post-holiday data leaks into forecast. Use Rolling backtest to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「销量预测与补货策略」的交付评审，审查[我的样稿与原始记录]。验收对象为“回测、预测区间与订货模拟”。先独立判断，再处理“节后数据参与节前预测”。用“滚动回测”复核这一方案——冻结每轮可见日期防止偷看未来。把聚合值追到样本原行。分母漂移和重复关联往往能通过表面格式检查。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Demand forecasting. Deliverable — Backtests, intervals and order simulation. Record your judgment before testing this change — Post-holiday data leaks into forecast. Evaluate the following proposal using Rolling backtest — Freeze each data cutoff to avoid hindsight. Trace aggregates to raw rows. Denominator drift and duplicate joins can pass format checks. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

节后数据参与节前预测。冻结每轮可见日期防止偷看未来。把聚合值追到样本原行。分母漂移和重复关联往往能通过表面格式检查。

Post-holiday data leaks into forecast. Freeze each data cutoff to avoid hindsight. Trace aggregates to raw rows. Denominator drift and duplicate joins can pass format checks.

### 354　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[业务指标树与统一口径 · Metric trees and definitions](unit-12.md#k38-01) | [指标口径 · Metric definition](atlas-17.md#k38-01) | [退款进入分子或分母的规则<br>refund policy for both counts](studio-38.md#t38-01) |
| 02　[数据管道与仓库建模 · Data pipelines and warehouses](unit-12.md#k38-03) | [维度建模 · Dimensional modeling](atlas-17.md#k38-03) | [账户到个人的聚合规则<br>account-to-person aggregation](studio-38.md#t38-03) |
| 03　[数据质量与异常监测 · Data quality monitoring](unit-12.md#k38-04) | [数据断流 · Data outage](atlas-17.md#k38-04) | [缺失时段与真零区分<br>missing interval versus real zero](studio-38.md#t38-04) |
| 04　[探索性数据分析 · Exploratory data analysis](unit-12.md#k38-05) | [缺失模式 · Missingness pattern](atlas-17.md#k38-05) | [分层后的缺失比例<br>missingness by stratum](studio-38.md#t38-05) |
| 05　[经营看板与自动报告 · BI dashboards and reporting](unit-12.md#k38-06) | [刷新频率 · Refresh cadence](atlas-17.md#k38-06) | [最近完整数据对应时间<br>latest complete observation time](studio-38.md#t38-06) |
| 06　[漏斗、留存与同期群分析 · Funnels, retention and cohorts](unit-12.md#k38-07) | [同期群 · Cohort](atlas-17.md#k38-07) | [两种分组下的入组人次<br>cohort membership under both rules](studio-38.md#t38-07) |
| 07　[A/B 测试设计与解读 · A/B tests](unit-12.md#k38-09) | [样本量 · Sample size](atlas-17.md#k38-09) | [流失后独立观测单位数与原功效假设<br>independent units remaining and original power assumptions](studio-38.md#t38-09) |
| 08　[回归分析与因果推断 · Regression and causal analysis](unit-12.md#k38-10) | [混杂变量 · Confounding variable](atlas-17.md#k38-10) | [干预前的组间差异<br>pre-intervention group gap](studio-38.md#t38-10) |
| 09　[时间序列与销量预测 · Time series and demand forecasts](unit-12.md#k38-11) | [季节性分解 · Seasonal decomposition](atlas-17.md#k38-11) | [节庆对齐后的月度残差<br>residuals after holiday alignment](studio-38.md#t38-11) |
| 10　[路径规划与资源优化 · Routing and allocation](unit-12.md#k38-12) | [约束满足 · Constraint satisfaction](atlas-17.md#k38-12) | [不能同时满足的约束子集<br>incompatible constraint subset](studio-38.md#t38-12) |
| 11　[采购订单与交期跟踪 · Purchase orders and lead times](unit-12.md#k36-04) | [交货承诺 · Delivery commitment](atlas-17.md#k36-04) | [未交数量与下次日期<br>outstanding quantity and date](studio-36.md#t36-04) |
| 12　[需求预测与补货计划 · Demand and replenishment plans](unit-12.md#k36-05) | [安全库存 · Safety stock](atlas-17.md#k36-05) | [交期分布与缺货假设<br>lead time spread and shortage assumptions](studio-36.md#t36-05) |
| 13　[库存分类与周转分析 · Inventory segmentation and turnover](unit-12.md#k36-06) | [ABC分类 · ABC classification](atlas-17.md#k36-06) | [不可替代物料的缺货影响<br>impact of unavailable critical stock](studio-36.md#t36-06) |
| 14　[盘点与差异追查 · Inventory reconciliation](unit-12.md#k36-07) | [账实差异 · Book-to-stock variance](atlas-17.md#k36-07) | [每箱件数与差异件数<br>units per case and discrepancy](studio-36.md#t36-07) |
| 15　[配送排程与异常处理 · Dispatch and exceptions](unit-12.md#k36-10) | [时效承诺 · Service level](atlas-17.md#k36-10) | [承诺与签收时差<br>promised versus actual receipt](studio-36.md#t36-10) |
| 16　[供应中断与备选来源 · Continuity and alternate suppliers](unit-12.md#k36-11) | [双源策略 · Dual sourcing](atlas-17.md#k36-11) | [两家共有的上游环节<br>shared upstream dependency](studio-36.md#t36-11) |
| 17　[店铺结构与商品分类 · Storefront navigation](unit-10.md#k32-02) | [类目映射 · Category mapping](atlas-16.md#k32-02) | [两个类目的选择依据<br>category choice criteria](studio-32.md#t32-02) |
| 18　[多规格商品建档 · Variant catalogs](unit-10.md#k32-03) | [SKU · Stock keeping unit](atlas-16.md#k32-03) | [颜色与单品编号对应表<br>colour-to-SKU mapping](studio-32.md#t32-03) |
| 19　[独立站转化与复购 · Direct-to-consumer retention](unit-11.md#k32-14) | [复购周期 · Repurchase cycle](atlas-17.md#k32-14) | [节前节后的购买间隔<br>purchase intervals around the holiday](studio-32.md#t32-14) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f21)　·　[加州大学伯克利分校 · Data 8 课程大纲 · UC Berkeley · Data 8 syllabus](https://data8.org/su26/syllabus/)　·　[麻省理工学院 MITx · 供应链微硕士课程体系 · MITx · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)

**延伸阅读 · Companion studies**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　·　[R67 新鲜度信息 · Freshness information](STUDIO-RESEARCH.md#r67)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-21.md#l353)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-21.md#l355)

---

<a id="l355"></a>

## 355　配送路径与资源优化 · Routing and resource planning

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C959　偏远地区共同配送 · Rural pooled logistics](prompts/cases-32.md#c959)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-32.md#c959)

> 对[村镇订单]比较合并站点和上门配送的等待与成本。
>
> Compare collection and home delivery for [rural orders].

**[C967　共享单车站点再平衡 · Bike-share rebalancing](prompts/cases-32.md#c967)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-32.md#c967)

> 由[借还差值]排调度优先级，说明早晚高峰怎样反转。
>
> Prioritize redistribution using [bike flows] and compare peaks.

**[C1040　城市生活垃圾收运规划 · Waste collection planning](prompts/cases-37.md#c1040)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-37.md#c1040)

> 依据[垃圾点位]比较装载、车次和溢满风险。
>
> Compare capacity, routes and overflow at [collection points].

**交付 · Deliverable**　约束清单、候选路线与异常调度 · Constraints, routes and exception handling

18 个技能分区 · units　/　19 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f21)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备原始表、字段定义和一条已知结果，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A source table, field definitions and one known result.

2. **试作 · Prototype**　把“约束清单、候选路线与异常调度”缩成能单独检查的一个样本，用“服务时间窗”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Constraints, routes and exception handling). Annotate the first decision involving Service window. Save the original.

3. **变式 · Stress test**　加入“最短路线错过关门前收货”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Shortest route misses closing. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　先核时间可行性再比里程。按同一方法完成其余部分，交付“约束清单、候选路线与异常调度”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Check timing feasibility before distance. Apply the check across the full deliverable (Constraints, routes and exception handling). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 服务时间窗 · Service window

允许到达或完成交付的时段

Permitted delivery interval

![服务时间窗 · Service window · 最短路线错过关门前收货 · Shortest route misses closing → 先核时间可行性再比里程 · Check timing feasibility before distance](figures/lab-355.png)

**初阶 · Start**

我是第一次做「配送路径与资源优化」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“服务时间窗”（允许到达或完成交付的时段），让我指出它在哪里起作用。说明离完成“约束清单、候选路线与异常调度”还差哪一步。

I am new to Routing and resource planning. Ask who will use the result and what materials I have. Demonstrate Service window (Permitted delivery interval) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Constraints, routes and exception handling.

**中阶 · Compare**

为「配送路径与资源优化」准备两版“约束清单、候选路线与异常调度”。先列所需材料（原始表、字段定义和一条已知结果），缺项留空。A 按正常条件试作，B 只引入“最短路线错过关门前收货”。对照“服务时间窗”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Routing and resource planning. Target — Constraints, routes and exception handling. Gather the inputs (A source table, field definitions and one known result) and mark gaps. Build a baseline, then vary only this condition — Shortest route misses closing. Use Service window to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「配送路径与资源优化」的交付评审，审查[我的样稿与原始记录]。验收对象为“约束清单、候选路线与异常调度”。先独立判断，再处理“最短路线错过关门前收货”。用“服务时间窗”复核这一方案——先核时间可行性再比里程。把聚合值追到样本原行。分母漂移和重复关联往往能通过表面格式检查。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Routing and resource planning. Deliverable — Constraints, routes and exception handling. Record your judgment before testing this change — Shortest route misses closing. Evaluate the following proposal using Service window — Check timing feasibility before distance. Trace aggregates to raw rows. Denominator drift and duplicate joins can pass format checks. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

最短路线错过关门前收货。先核时间可行性再比里程。把聚合值追到样本原行。分母漂移和重复关联往往能通过表面格式检查。

Shortest route misses closing. Check timing feasibility before distance. Trace aggregates to raw rows. Denominator drift and duplicate joins can pass format checks.

### 355　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[采购订单与交期跟踪 · Purchase orders and lead times](unit-12.md#k36-04) | [交货承诺 · Delivery commitment](atlas-17.md#k36-04) | [未交数量与下次日期<br>outstanding quantity and date](studio-36.md#t36-04) |
| 02　[盘点与差异追查 · Inventory reconciliation](unit-12.md#k36-07) | [账实差异 · Book-to-stock variance](atlas-17.md#k36-07) | [每箱件数与差异件数<br>units per case and discrepancy](studio-36.md#t36-07) |
| 03　[仓库货位与拣货路径 · Slotting and pick routes](unit-12.md#k36-08) | [拣货路径 · Pick path](atlas-17.md#k36-08) | [绕行增加的距离<br>extra picking distance](studio-36.md#t36-08) |
| 04　[包装装载与运费测算 · Packing and freight estimates](unit-12.md#k36-09) | [装载率 · Load utilization](atlas-17.md#k36-09) | [先触及的装载限制<br>first binding load constraint](studio-36.md#t36-09) |
| 05　[配送排程与异常处理 · Dispatch and exceptions](unit-12.md#k36-10) | [时效承诺 · Service level](atlas-17.md#k36-10) | [承诺与签收时差<br>promised versus actual receipt](studio-36.md#t36-10) |
| 06　[供应中断与备选来源 · Continuity and alternate suppliers](unit-12.md#k36-11) | [双源策略 · Dual sourcing](atlas-17.md#k36-11) | [两家共有的上游环节<br>shared upstream dependency](studio-36.md#t36-11) |
| 07　[业务指标树与统一口径 · Metric trees and definitions](unit-12.md#k38-01) | [指标口径 · Metric definition](atlas-17.md#k38-01) | [退款进入分子或分母的规则<br>refund policy for both counts](studio-38.md#t38-01) |
| 08　[数据管道与仓库建模 · Data pipelines and warehouses](unit-12.md#k38-03) | [维度建模 · Dimensional modeling](atlas-17.md#k38-03) | [账户到个人的聚合规则<br>account-to-person aggregation](studio-38.md#t38-03) |
| 09　[回归分析与因果推断 · Regression and causal analysis](unit-12.md#k38-10) | [混杂变量 · Confounding variable](atlas-17.md#k38-10) | [干预前的组间差异<br>pre-intervention group gap](studio-38.md#t38-10) |
| 10　[时间序列与销量预测 · Time series and demand forecasts](unit-12.md#k38-11) | [季节性分解 · Seasonal decomposition](atlas-17.md#k38-11) | [节庆对齐后的月度残差<br>residuals after holiday alignment](studio-38.md#t38-11) |
| 11　[路径规划与资源优化 · Routing and allocation](unit-12.md#k38-12) | [约束满足 · Constraint satisfaction](atlas-17.md#k38-12) | [不能同时满足的约束子集<br>incompatible constraint subset](studio-38.md#t38-12) |
| 12　[地理信息与空间分析 · GIS and spatial analytics](unit-12.md#k38-13) | [空间自相关 · Spatial autocorrelation](atlas-17.md#k38-13) | [跨区重复样本清单<br>observations shared across regions](studio-38.md#t38-13) |
| 13　[数据故事与可视化选择 · Data storytelling](unit-12.md#k38-14) | [图表类型匹配 · Chart-type fit](atlas-17.md#k38-14) | [十二项的排序与可读标签<br>ordered legible labels for twelve items](studio-38.md#t38-14) |
| 14　[新能源车充电与行程预算 · EV charging plans](unit-16.md#k50-06) | [续航折算 · Range estimate](atlas-19.md#k50-06) | [温度、能耗与估计续航的对应关系<br>matched temperature, consumption and range estimates](studio-50.md#t50-06) |
| 15　[通勤方式与换乘比较 · Commuting options](unit-16.md#k50-08) | [换乘衔接 · Transfer connection](atlas-19.md#k50-08) | [晚点后的可用换乘分钟数<br>remaining transfer minutes](studio-50.md#t50-08) |
| 16　[多地接送与顺路安排 · Pickup coordination](unit-16.md#k50-09) | [拼车顺路 · Ride pooling](atlas-19.md#k50-09) | [增加一站造成的绕行时间<br>detour time for another stop](studio-50.md#t50-09) |
| 17　[停车、过路与出行费用 · Parking and toll budgets](unit-16.md#k50-10) | [停车费 · Parking fee](atlas-19.md#k50-10) | [跨时段的分段计费明细<br>charges by rate period](studio-50.md#t50-10) |
| 18　[人力排班与产能 · Staffing and capacity](unit-07.md#k21-05) | [资源冲突 · Resource conflict](atlas-15.md#k21-05) | [设备预订冲突区间<br>equipment booking overlap](studio-21.md#t21-05) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f21)　·　[加州大学伯克利分校 · Data 8 课程大纲 · UC Berkeley · Data 8 syllabus](https://data8.org/su26/syllabus/)　·　[麻省理工学院 MITx · 供应链微硕士课程体系 · MITx · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)

**延伸阅读 · Companion studies**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　·　[R67 新鲜度信息 · Freshness information](STUDIO-RESEARCH.md#r67)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-21.md#l354)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-21.md#l356)

---

<a id="l356"></a>

## 356　营销效果与因果分析 · Marketing effectiveness

**[加练 M146　新广告抢走旧渠道了吗 · Check channel cannibalization · Practice](fieldbook/practice-25.md#m146)**

> 针对[新旧渠道上线前后数据]区分总量增量、来源迁移和重复归因，设计能识别替代效应的留出比较。

> Use [before and after channel data] to separate net growth, migration and duplicated credit. Propose a holdout comparison for substitution.

**交付 · Deliverable**　对照设计、增量估计与局限说明 · Comparison design, lift and limitations

18 个技能分区 · units　/　42 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f21)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备原始表、字段定义和一条已知结果，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A source table, field definitions and one known result.

2. **试作 · Prototype**　把“对照设计、增量估计与局限说明”缩成能单独检查的一个样本，用“双重差分”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Comparison design, lift and limitations). Annotate the first decision involving Difference in differences. Save the original.

3. **变式 · Stress test**　加入“试点涨十对照涨六”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Pilot up ten, control up six. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　差四单位，核对共同趋势等假设再解释。按同一方法完成其余部分，交付“对照设计、增量估计与局限说明”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Check parallel trends before interpreting four units. Apply the check across the full deliverable (Comparison design, lift and limitations). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 双重差分 · Difference in differences

比较两组前后变化的差

Compare changes across groups

![双重差分 · Difference in differences · 试点涨十对照涨六 · Pilot up ten, control up six → 差四单位，核对共同趋势等假设再解释 · Check parallel trends before interpreting four units](figures/lab-356.png)

**初阶 · Start**

我是第一次做「营销效果与因果分析」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“双重差分”（比较两组前后变化的差），让我指出它在哪里起作用。说明离完成“对照设计、增量估计与局限说明”还差哪一步。

I am new to Marketing effectiveness. Ask who will use the result and what materials I have. Demonstrate Difference in differences (Compare changes across groups) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Comparison design, lift and limitations.

**中阶 · Compare**

为「营销效果与因果分析」准备两版“对照设计、增量估计与局限说明”。先列所需材料（原始表、字段定义和一条已知结果），缺项留空。A 按正常条件试作，B 只引入“试点涨十对照涨六”。对照“双重差分”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Marketing effectiveness. Target — Comparison design, lift and limitations. Gather the inputs (A source table, field definitions and one known result) and mark gaps. Build a baseline, then vary only this condition — Pilot up ten, control up six. Use Difference in differences to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「营销效果与因果分析」的交付评审，审查[我的样稿与原始记录]。验收对象为“对照设计、增量估计与局限说明”。先独立判断，再处理“试点涨十对照涨六”。用“双重差分”复核这一方案——差四单位，核对共同趋势等假设再解释。把聚合值追到样本原行。分母漂移和重复关联往往能通过表面格式检查。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Marketing effectiveness. Deliverable — Comparison design, lift and limitations. Record your judgment before testing this change — Pilot up ten, control up six. Evaluate the following proposal using Difference in differences — Check parallel trends before interpreting four units. Trace aggregates to raw rows. Denominator drift and duplicate joins can pass format checks. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

试点涨十对照涨六。差四单位，核对共同趋势等假设再解释。把聚合值追到样本原行。分母漂移和重复关联往往能通过表面格式检查。

Pilot up ten, control up six. Check parallel trends before interpreting four units. Trace aggregates to raw rows. Denominator drift and duplicate joins can pass format checks.

### 356　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[业务指标树与统一口径 · Metric trees and definitions](unit-12.md#k38-01) | [指标口径 · Metric definition](atlas-17.md#k38-01) | [退款进入分子或分母的规则<br>refund policy for both counts](studio-38.md#t38-01) |
| 02　[数据采集与埋点方案 · Analytics instrumentation](unit-12.md#k38-02) | [事件埋点 · Event tracking](atlas-17.md#k38-02) | [唯一事件键与重复次数<br>event key and repeat count](studio-38.md#t38-02) |
| 03　[数据质量与异常监测 · Data quality monitoring](unit-12.md#k38-04) | [数据断流 · Data outage](atlas-17.md#k38-04) | [缺失时段与真零区分<br>missing interval versus real zero](studio-38.md#t38-04) |
| 04　[探索性数据分析 · Exploratory data analysis](unit-12.md#k38-05) | [缺失模式 · Missingness pattern](atlas-17.md#k38-05) | [分层后的缺失比例<br>missingness by stratum](studio-38.md#t38-05) |
| 05　[漏斗、留存与同期群分析 · Funnels, retention and cohorts](unit-12.md#k38-07) | [同期群 · Cohort](atlas-17.md#k38-07) | [两种分组下的入组人次<br>cohort membership under both rules](studio-38.md#t38-07) |
| 06　[用户分群与价值分析 · Segmentation and customer value](unit-12.md#k38-08) | [客户生命周期价值 · Customer lifetime value](atlas-17.md#k38-08) | [售后成本纳入后的净值<br>net value including support costs](studio-38.md#t38-08) |
| 07　[A/B 测试设计与解读 · A/B tests](unit-12.md#k38-09) | [样本量 · Sample size](atlas-17.md#k38-09) | [流失后独立观测单位数与原功效假设<br>independent units remaining and original power assumptions](studio-38.md#t38-09) |
| 08　[回归分析与因果推断 · Regression and causal analysis](unit-12.md#k38-10) | [混杂变量 · Confounding variable](atlas-17.md#k38-10) | [干预前的组间差异<br>pre-intervention group gap](studio-38.md#t38-10) |
| 09　[时间序列与销量预测 · Time series and demand forecasts](unit-12.md#k38-11) | [季节性分解 · Seasonal decomposition](atlas-17.md#k38-11) | [节庆对齐后的月度残差<br>residuals after holiday alignment](studio-38.md#t38-11) |
| 10　[受众细分与营销目标 · Campaign goals and segments](unit-10.md#k30-04) | [目标人群 · Target audience](atlas-16.md#k30-04) | [使用者和付款人的差别<br>user and payer distinction](studio-30.md#t30-04) |
| 11　[整合营销方案 · Integrated campaigns](unit-10.md#k30-05) | [媒介计划 · Media plan](atlas-16.md#k30-05) | [跨渠道去重后的触达人数<br>unduplicated cross-channel reach](studio-30.md#t30-05) |
| 12　[新品上市传播 · Go-to-market communication](unit-10.md#k30-06) | [上市节奏 · Launch cadence](atlas-16.md#k30-06) | [提前后尚未就绪的素材<br>assets missing at the earlier date](studio-30.md#t30-06) |
| 13　[搜索与展示广告 · Search and display ads](unit-10.md#k30-08) | [出价策略 · Bidding strategy](atlas-16.md#k30-08) | [同口径单位流量成本<br>cost per matched traffic unit](studio-30.md#t30-08) |
| 14　[渠道组合与预算分配 · Channel mix and media budgets](unit-10.md#k30-11) | [渠道组合 · Channel mix](atlas-16.md#k30-11) | [剩余渠道的独立覆盖<br>remaining unique reach](studio-30.md#t30-11) |
| 15　[广告对照测试与复盘 · Ad experiments and reviews](unit-10.md#k30-14) | [对照组 · Control group](atlas-16.md#k30-14) | [对照组实际曝光记录<br>control group exposure](studio-30.md#t30-14) |
| 16　[观察性设计 · Observational design](unit-20.md#k89-07) | [自愿应答偏差 · Voluntary response bias](atlas-05.md#ko12-2) <br>[混杂 · Confounding](atlas-05.md#ko12-8) <br>[观察性研究 · Observational study](atlas-05.md#ko12-22) <br>[因变量 · Dependent variable](atlas-05.md#ko12-23) <br>[选择偏差 · Selection bias](atlas-05.md#ko12-25) <br>[协变量 · Covariate](atlas-05.md#ko12-28) <br>[混杂变量 · Confounding variable](atlas-17.md#k38-10) | [变量关系图<br>variable map](project-89.md#s07) |
| 17　[实验设计对照 · Experimental alternatives](unit-20.md#k89-08) | [分配单位 · Unit of allocation](atlas-05.md#ko12-5) <br>[随机分配 · Random allocation](atlas-05.md#ko12-12) <br>[练习效应 · Practice effect](atlas-05.md#ko12-13) <br>[基线可比性 · Baseline comparability](atlas-05.md#ko12-15) <br>[随机对照试验 · Randomized controlled trial](atlas-05.md#ko12-33) <br>[整群随机 · Cluster randomization](atlas-05.md#ko12-34) <br>[分配隐藏 · Allocation concealment](atlas-05.md#ko12-35) <br>[盲法 · Blinding](atlas-05.md#ko12-36) <br>[对照组 · Control group](atlas-05.md#ko12-37) <br>[干预污染 · Contamination](atlas-05.md#ko12-38) <br>[失访 · Loss to follow-up](atlas-05.md#ko12-39) <br>[意向性分析 · Intention-to-treat analysis](atlas-05.md#ko12-40) <br>[符合方案分析 · Per-protocol analysis](atlas-05.md#ko12-41) <br>[内部效度 · Internal validity](atlas-05.md#ko12-43) | [假想试验对照表<br>hypothetical design](project-89.md#s08) |
| 18　[抽样和功效 · Sampling and power](unit-20.md#k89-09) | [抽样框 · Sampling frame](atlas-19.md#k55-06) <br>[样本量 · Sample size](atlas-17.md#k38-09) <br>[分层抽样 · Stratified sampling](atlas-17.md#k39-04) <br>[组内相关系数 · Intraclass correlation (ICC)](atlas-05.md#ko12-45) <br>[一类错误 · Type I error](atlas-05.md#ko12-50) <br>[二类错误 · Type II error](atlas-05.md#ko12-51) <br>[统计功效 · Power](atlas-05.md#ko12-52) | [抽样与功效假设<br>power assumptions](project-89.md#s09) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f21)　·　[加州大学伯克利分校 · Data 8 课程大纲 · UC Berkeley · Data 8 syllabus](https://data8.org/su26/syllabus/)　·　[宾夕法尼亚大学沃顿商学院 · 营销学导论 · Wharton, University of Pennsylvania · Marketing introduction](https://www.coursera.org/learn/wharton-marketing)

**延伸阅读 · Companion studies**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　·　[R30 广告披露 · Advertising disclosures](STUDIO-RESEARCH.md#r30)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-21.md#l355)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-21.md#l357)

---

<a id="l357"></a>

## 357　客户分群与价值分析 · Customer analytics

**交付 · Deliverable**　分群画像、行为证据与复购验证 · Segments, behavioural evidence and repeat sales

18 个技能分区 · units　/　19 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f21)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备原始表、字段定义和一条已知结果，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A source table, field definitions and one known result.

2. **试作 · Prototype**　把“分群画像、行为证据与复购验证”缩成能单独检查的一个样本，用“最近频次金额分析”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Segments, behavioural evidence and repeat sales). Annotate the first decision involving RFM analysis. Save the original.

3. **变式 · Stress test**　加入“高金额源自一次团购”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — One bulk order drives spend. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　分开频率与金额避免误判忠诚。按同一方法完成其余部分，交付“分群画像、行为证据与复购验证”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Distinguish frequency from spend before inferring loyalty. Apply the check across the full deliverable (Segments, behavioural evidence and repeat sales). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 最近频次金额分析 · RFM analysis

按最近消费、频次和金额分组

Group by recency, frequency and spend

![最近频次金额分析 · RFM analysis · 高金额源自一次团购 · One bulk order drives spend → 分开频率与金额避免误判忠诚 · Distinguish frequency from spend before inferring loyalty](figures/lab-357.png)

**初阶 · Start**

我是第一次做「客户分群与价值分析」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“最近频次金额分析”（按最近消费、频次和金额分组），让我指出它在哪里起作用。说明离完成“分群画像、行为证据与复购验证”还差哪一步。

I am new to Customer analytics. Ask who will use the result and what materials I have. Demonstrate RFM analysis (Group by recency, frequency and spend) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Segments, behavioural evidence and repeat sales.

**中阶 · Compare**

为「客户分群与价值分析」准备两版“分群画像、行为证据与复购验证”。先列所需材料（原始表、字段定义和一条已知结果），缺项留空。A 按正常条件试作，B 只引入“高金额源自一次团购”。对照“最近频次金额分析”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Customer analytics. Target — Segments, behavioural evidence and repeat sales. Gather the inputs (A source table, field definitions and one known result) and mark gaps. Build a baseline, then vary only this condition — One bulk order drives spend. Use RFM analysis to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「客户分群与价值分析」的交付评审，审查[我的样稿与原始记录]。验收对象为“分群画像、行为证据与复购验证”。先独立判断，再处理“高金额源自一次团购”。用“最近频次金额分析”复核这一方案——分开频率与金额避免误判忠诚。把聚合值追到样本原行。分母漂移和重复关联往往能通过表面格式检查。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Customer analytics. Deliverable — Segments, behavioural evidence and repeat sales. Record your judgment before testing this change — One bulk order drives spend. Evaluate the following proposal using RFM analysis — Distinguish frequency from spend before inferring loyalty. Trace aggregates to raw rows. Denominator drift and duplicate joins can pass format checks. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

高金额源自一次团购。分开频率与金额避免误判忠诚。把聚合值追到样本原行。分母漂移和重复关联往往能通过表面格式检查。

One bulk order drives spend. Distinguish frequency from spend before inferring loyalty. Trace aggregates to raw rows. Denominator drift and duplicate joins can pass format checks.

### 357　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[业务指标树与统一口径 · Metric trees and definitions](unit-12.md#k38-01) | [指标口径 · Metric definition](atlas-17.md#k38-01) | [退款进入分子或分母的规则<br>refund policy for both counts](studio-38.md#t38-01) |
| 02　[数据采集与埋点方案 · Analytics instrumentation](unit-12.md#k38-02) | [事件埋点 · Event tracking](atlas-17.md#k38-02) | [唯一事件键与重复次数<br>event key and repeat count](studio-38.md#t38-02) |
| 03　[数据管道与仓库建模 · Data pipelines and warehouses](unit-12.md#k38-03) | [维度建模 · Dimensional modeling](atlas-17.md#k38-03) | [账户到个人的聚合规则<br>account-to-person aggregation](studio-38.md#t38-03) |
| 04　[数据质量与异常监测 · Data quality monitoring](unit-12.md#k38-04) | [数据断流 · Data outage](atlas-17.md#k38-04) | [缺失时段与真零区分<br>missing interval versus real zero](studio-38.md#t38-04) |
| 05　[探索性数据分析 · Exploratory data analysis](unit-12.md#k38-05) | [缺失模式 · Missingness pattern](atlas-17.md#k38-05) | [分层后的缺失比例<br>missingness by stratum](studio-38.md#t38-05) |
| 06　[经营看板与自动报告 · BI dashboards and reporting](unit-12.md#k38-06) | [刷新频率 · Refresh cadence](atlas-17.md#k38-06) | [最近完整数据对应时间<br>latest complete observation time](studio-38.md#t38-06) |
| 07　[漏斗、留存与同期群分析 · Funnels, retention and cohorts](unit-12.md#k38-07) | [同期群 · Cohort](atlas-17.md#k38-07) | [两种分组下的入组人次<br>cohort membership under both rules](studio-38.md#t38-07) |
| 08　[用户分群与价值分析 · Segmentation and customer value](unit-12.md#k38-08) | [客户生命周期价值 · Customer lifetime value](atlas-17.md#k38-08) | [售后成本纳入后的净值<br>net value including support costs](studio-38.md#t38-08) |
| 09　[A/B 测试设计与解读 · A/B tests](unit-12.md#k38-09) | [样本量 · Sample size](atlas-17.md#k38-09) | [流失后独立观测单位数与原功效假设<br>independent units remaining and original power assumptions](studio-38.md#t38-09) |
| 10　[回归分析与因果推断 · Regression and causal analysis](unit-12.md#k38-10) | [混杂变量 · Confounding variable](atlas-17.md#k38-10) | [干预前的组间差异<br>pre-intervention group gap](studio-38.md#t38-10) |
| 11　[选品与品类机会 · Product sourcing and categories](unit-10.md#k32-01) | [市场容量 · Market size](atlas-16.md#k32-01) | [可服务地区内的需求量<br>eligible regional demand](studio-32.md#t32-01) |
| 12　[店铺利润与平台费用 · Store margins and fees](unit-10.md#k32-09) | [平台佣金 · Platform commission](atlas-17.md#k32-09) | [固定费用后的每单结余<br>per-order margin after fixed charges](studio-32.md#t32-09) |
| 13　[退货原因与逆向物流 · Returns and reverse logistics](unit-10.md#k32-11) | [退货原因码 · Return reason code](atlas-17.md#k32-11) | [订单与多条退因的对应关系<br>returns mapped to the same order](studio-32.md#t32-11) |
| 14　[评价分析与商品改进 · Review mining](unit-10.md#k32-12) | [差评关键词 · Negative review keywords](atlas-17.md#k32-12) | [评价涉及的具体商品版本<br>reviewed product version](studio-32.md#t32-12) |
| 15　[独立站转化与复购 · Direct-to-consumer retention](unit-11.md#k32-14) | [复购周期 · Repurchase cycle](atlas-17.md#k32-14) | [节前节后的购买间隔<br>purchase intervals around the holiday](studio-32.md#t32-14) |
| 16　[销售线索筛选与分级 · Lead qualification](unit-11.md#k33-01) | [线索评分 · Lead scoring](atlas-17.md#k33-01) | [合并前后的线索数<br>lead count after deduplication](studio-33.md#t33-01) |
| 17　[销售预测与机会复盘 · Pipeline forecasting and reviews](unit-11.md#k33-09) | [赢率校准 · Win-rate calibration](atlas-17.md#k33-09) | [胜场数和总机会数<br>wins and opportunity count](studio-33.md#t33-09) |
| 18　[客户续费、流失与挽回 · Renewals and churn](unit-11.md#k33-14) | [流失预警 · Churn signal](atlas-17.md#k33-14) | [同期季节性停用记录<br>historical seasonal pauses](studio-33.md#t33-14) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f21)　·　[加州大学伯克利分校 · Data 8 课程大纲 · UC Berkeley · Data 8 syllabus](https://data8.org/su26/syllabus/)　·　[哈佛商学院在线课程 · 数字营销战略 · Harvard Business School Online · Digital marketing strategy](https://online.hbs.edu/courses/digital-marketing-strategy)

**延伸阅读 · Companion studies**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　·　[R32 购物需求遗漏 · Missing shopping constraints](STUDIO-RESEARCH.md#r32)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-21.md#l356)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-21.md#l358)

---

<a id="l358"></a>

## 358　经济数据观察与解读 · Economic data observatory

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C910　城市住房可负担性研究 · Housing affordability study](prompts/cases-28.md#c910)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-28.md#c910)

> 按[租金和收入分位]比较区域负担，统一家庭规模。
>
> Compare rent burdens by [income group] at matched household size.

**交付 · Deliverable**　指标口径、修订记录与季度解读 · Definitions, revisions and quarterly commentary

18 个技能分区 · units　/　19 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f21)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备原始表、字段定义和一条已知结果，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A source table, field definitions and one known result.

2. **试作 · Prototype**　把“指标口径、修订记录与季度解读”缩成能单独检查的一个样本，用“数据版本期”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Definitions, revisions and quarterly commentary). Annotate the first decision involving Data vintage. Save the original.

3. **变式 · Stress test**　加入“后续修订改变增长方向”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Revision reverses growth. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　保留首发与修订版以复原当时判断。按同一方法完成其余部分，交付“指标口径、修订记录与季度解读”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Preserve both releases to reconstruct decisions. Apply the check across the full deliverable (Definitions, revisions and quarterly commentary). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 数据版本期 · Data vintage

某次发布时可见的数据版本

Data available at a release date

![数据版本期 · Data vintage · 后续修订改变增长方向 · Revision reverses growth → 保留首发与修订版以复原当时判断 · Preserve both releases to reconstruct decisions](figures/lab-358.png)

**初阶 · Start**

我是第一次做「经济数据观察与解读」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“数据版本期”（某次发布时可见的数据版本），让我指出它在哪里起作用。说明离完成“指标口径、修订记录与季度解读”还差哪一步。

I am new to Economic data observatory. Ask who will use the result and what materials I have. Demonstrate Data vintage (Data available at a release date) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Definitions, revisions and quarterly commentary.

**中阶 · Compare**

为「经济数据观察与解读」准备两版“指标口径、修订记录与季度解读”。先列所需材料（原始表、字段定义和一条已知结果），缺项留空。A 按正常条件试作，B 只引入“后续修订改变增长方向”。对照“数据版本期”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Economic data observatory. Target — Definitions, revisions and quarterly commentary. Gather the inputs (A source table, field definitions and one known result) and mark gaps. Build a baseline, then vary only this condition — Revision reverses growth. Use Data vintage to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「经济数据观察与解读」的交付评审，审查[我的样稿与原始记录]。验收对象为“指标口径、修订记录与季度解读”。先独立判断，再处理“后续修订改变增长方向”。用“数据版本期”复核这一方案——保留首发与修订版以复原当时判断。把聚合值追到样本原行。分母漂移和重复关联往往能通过表面格式检查。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Economic data observatory. Deliverable — Definitions, revisions and quarterly commentary. Record your judgment before testing this change — Revision reverses growth. Evaluate the following proposal using Data vintage — Preserve both releases to reconstruct decisions. Trace aggregates to raw rows. Denominator drift and duplicate joins can pass format checks. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

后续修订改变增长方向。保留首发与修订版以复原当时判断。把聚合值追到样本原行。分母漂移和重复关联往往能通过表面格式检查。

Revision reverses growth. Preserve both releases to reconstruct decisions. Trace aggregates to raw rows. Denominator drift and duplicate joins can pass format checks.

### 358　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[社会现象与理论比较 · Social theory and case analysis](unit-09.md#k29-10) | [变量 · Variable](atlas-16.md#k29-10) | [遗漏变量的可能影响路径<br>plausible omitted-variable pathway](studio-29.md#t29-10) |
| 02　[经济学现象与模型 · Economic concepts and models](unit-09.md#k29-11) | [边际 · Marginal](atlas-16.md#k29-11) | [新增一单位带来的变化<br>change from one extra unit](studio-29.md#t29-11) |
| 03　[公共议题与政策分析 · Public issues and policy](unit-10.md#k29-12) | [外部性 · Externality](atlas-16.md#k29-12) | [第三方承担的具体成本<br>cost borne by a third party](studio-29.md#t29-12) |
| 04　[带出处的专题调研 · Sourced research briefs](unit-03.md#k09-01) | [引证溯源 · Citation tracing](atlas-13.md#k09-01) | [三条引用的共同源头<br>common citation root](studio-09.md#t09-01) |
| 05　[追溯原始出处 · Tracing original sources](unit-03.md#k09-03) | [一手来源 · Primary source](atlas-13.md#k09-03) | [更正前后的关键原句<br>corrected source wording](studio-09.md#t09-03) |
| 06　[交叉核验多个来源 · Cross-checking sources](unit-03.md#k09-04) | [独立信源 · Independent source](atlas-13.md#k09-04) | [两人独立见到的部分<br>independently witnessed details](studio-09.md#t09-04) |
| 07　[时效、版本与地域核查 · Date, version and region checks](unit-03.md#k09-05) | [时效标注 · Currency check](atlas-14.md#k09-05) | [资料采集时间<br>data collection date](studio-09.md#t09-05) |
| 08　[统计口径冲突排查 · Reconciling conflicting metrics](unit-03.md#k09-06) | [统计口径 · Statistical scope](atlas-14.md#k09-06) | [两套分母的纳入边界<br>denominator inclusion rules](studio-09.md#t09-06) |
| 09　[引文与上下文核对 · Verifying quotations in context](unit-03.md#k09-07) | [语境还原 · Context restoration](atlas-14.md#k09-07) | [上文补回的限定<br>restored qualification](studio-09.md#t09-07) |
| 10　[行业动态追踪 · Industry monitoring](unit-03.md#k09-10) | [动态监测 · Ongoing monitoring](atlas-14.md#k09-10) | [首次发现与重复时间<br>first and repeated timestamps](studio-09.md#t09-10) |
| 11　[业务指标树与统一口径 · Metric trees and definitions](unit-12.md#k38-01) | [指标口径 · Metric definition](atlas-17.md#k38-01) | [退款进入分子或分母的规则<br>refund policy for both counts](studio-38.md#t38-01) |
| 12　[数据管道与仓库建模 · Data pipelines and warehouses](unit-12.md#k38-03) | [维度建模 · Dimensional modeling](atlas-17.md#k38-03) | [账户到个人的聚合规则<br>account-to-person aggregation](studio-38.md#t38-03) |
| 13　[数据质量与异常监测 · Data quality monitoring](unit-12.md#k38-04) | [数据断流 · Data outage](atlas-17.md#k38-04) | [缺失时段与真零区分<br>missing interval versus real zero](studio-38.md#t38-04) |
| 14　[探索性数据分析 · Exploratory data analysis](unit-12.md#k38-05) | [缺失模式 · Missingness pattern](atlas-17.md#k38-05) | [分层后的缺失比例<br>missingness by stratum](studio-38.md#t38-05) |
| 15　[经营看板与自动报告 · BI dashboards and reporting](unit-12.md#k38-06) | [刷新频率 · Refresh cadence](atlas-17.md#k38-06) | [最近完整数据对应时间<br>latest complete observation time](studio-38.md#t38-06) |
| 16　[回归分析与因果推断 · Regression and causal analysis](unit-12.md#k38-10) | [混杂变量 · Confounding variable](atlas-17.md#k38-10) | [干预前的组间差异<br>pre-intervention group gap](studio-38.md#t38-10) |
| 17　[时间序列与销量预测 · Time series and demand forecasts](unit-12.md#k38-11) | [季节性分解 · Seasonal decomposition](atlas-17.md#k38-11) | [节庆对齐后的月度残差<br>residuals after holiday alignment](studio-38.md#t38-11) |
| 18　[数据故事与可视化选择 · Data storytelling](unit-12.md#k38-14) | [图表类型匹配 · Chart-type fit](atlas-17.md#k38-14) | [十二项的排序与可读标签<br>ordered legible labels for twelve items](studio-38.md#t38-14) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f21)　·　[加州大学伯克利分校 · Data 8 课程大纲 · UC Berkeley · Data 8 syllabus](https://data8.org/su26/syllabus/)　·　[加州大学伯克利分校 Data 8 · 配套开放教材 · UC Berkeley Data 8 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

**延伸阅读 · Companion studies**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　·　[R72 公共讨论与信任 · Public deliberation](STUDIO-RESEARCH.md#r72)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-21.md#l357)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-21.md#l359)

---

<a id="l359"></a>

## 359　开放数据发布 · Open data publishing

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C549　公共数据查询与下载门户 · Public data portal](prompts/cases-02.md#c549)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-02.md#c549)

> 按[数据字典]写字段检索、版本选择和下载提示，保留更新时间及缺失值含义。
>
> Write search, version and download copy from [schema], preserving dates and missing-value meanings.

**[C618　公开数据去标识与发布审查 · Open data privacy review](prompts/cases-07.md#c618)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-07.md#c618)

> 对[拟公开样本]逐字段说明用途，标记可删与需复核组合。
>
> Justify fields in [release sample] and flag sensitive combinations.

**交付 · Deliverable**　去标识样本、数据字典与复用示例 · De-identified dataset, dictionary and examples

17 个技能分区 · units　/　33 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f21)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备原始表、字段定义和一条已知结果，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A source table, field definitions and one known result.

2. **试作 · Prototype**　把“去标识样本、数据字典与复用示例”缩成能单独检查的一个样本，用“数据使用许可”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (De-identified dataset, dictionary and examples). Annotate the first decision involving Data licence. Save the original.

3. **变式 · Stress test**　加入“公开网页未写再分发条件”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Public page lacks redistribution terms. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　先核授权再列可用字段，公开可见不代表可转发。按同一方法完成其余部分，交付“去标识样本、数据字典与复用示例”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Check terms because visibility alone grants no redistribution. Apply the check across the full deliverable (De-identified dataset, dictionary and examples). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 数据使用许可 · Data licence

说明数据可如何被复用

Terms governing dataset reuse

![数据使用许可 · Data licence · 公开网页未写再分发条件 · Public page lacks redistribution terms → 先核授权再列可用字段，公开可见不代表可转发 · Check terms because visibility alone grants no redistribution](figures/lab-359.png)

**初阶 · Start**

我是第一次做「开放数据发布」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“数据使用许可”（说明数据可如何被复用），让我指出它在哪里起作用。说明离完成“去标识样本、数据字典与复用示例”还差哪一步。

I am new to Open data publishing. Ask who will use the result and what materials I have. Demonstrate Data licence (Terms governing dataset reuse) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — De-identified dataset, dictionary and examples.

**中阶 · Compare**

为「开放数据发布」准备两版“去标识样本、数据字典与复用示例”。先列所需材料（原始表、字段定义和一条已知结果），缺项留空。A 按正常条件试作，B 只引入“公开网页未写再分发条件”。对照“数据使用许可”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Open data publishing. Target — De-identified dataset, dictionary and examples. Gather the inputs (A source table, field definitions and one known result) and mark gaps. Build a baseline, then vary only this condition — Public page lacks redistribution terms. Use Data licence to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「开放数据发布」的交付评审，审查[我的样稿与原始记录]。验收对象为“去标识样本、数据字典与复用示例”。先独立判断，再处理“公开网页未写再分发条件”。用“数据使用许可”复核这一方案——先核授权再列可用字段，公开可见不代表可转发。把聚合值追到样本原行。分母漂移和重复关联往往能通过表面格式检查。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Open data publishing. Deliverable — De-identified dataset, dictionary and examples. Record your judgment before testing this change — Public page lacks redistribution terms. Evaluate the following proposal using Data licence — Check terms because visibility alone grants no redistribution. Trace aggregates to raw rows. Denominator drift and duplicate joins can pass format checks. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

公开网页未写再分发条件。先核授权再列可用字段，公开可见不代表可转发。把聚合值追到样本原行。分母漂移和重复关联往往能通过表面格式检查。

Public page lacks redistribution terms. Check terms because visibility alone grants no redistribution. Trace aggregates to raw rows. Denominator drift and duplicate joins can pass format checks.

### 359　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[多份文档对照找差异 · Document comparison](unit-04.md#k10-03) | [差异清单 · Delta list](atlas-14.md#k10-03) | [同单位换算后的差额<br>difference after unit conversion](studio-10.md#t10-03) |
| 02　[合同、发票与表单字段提取 · Form and invoice extraction](unit-04.md#k10-04) | [字段映射 · Field mapping](atlas-14.md#k10-04) | [拆分字段的回拼结果<br>recombined field value](studio-10.md#t10-04) |
| 03　[图片、图表与截图解读 · Reading screenshots and charts](unit-04.md#k10-05) | [图注核对 · Caption check](atlas-14.md#k10-05) | [页码、图号与原图标题<br>page, figure and caption](studio-10.md#t10-05) |
| 04　[文档格式转换与重排 · Document conversion and reflow](unit-04.md#k10-07) | [样式保留 · Style preservation](atlas-14.md#k10-07) | [首个文字溢出位置<br>first overflow location](studio-10.md#t10-07) |
| 05　[文档脱敏与共享版本 · Redacted sharing copies](unit-04.md#k10-08) | [敏感字段遮蔽 · Sensitive field masking](atlas-14.md#k10-08) | [页眉检查结果<br>header redaction check](studio-10.md#t10-08) |
| 06　[文件命名、归档与去重 · File naming, filing and deduplication](unit-04.md#k10-09) | [内容哈希 · Content hash](atlas-14.md#k10-09) | [同名文件的内容校验结果<br>content comparison for namesakes](studio-10.md#t10-09) |
| 07　[资料标签与检索目录 · Tags and finding aids](unit-04.md#k10-12) | [受控词表 · Controlled vocabulary](atlas-14.md#k10-12) | [同形词的两个概念编号<br>distinct concept identifiers](studio-10.md#t10-12) |
| 08　[知识库过期内容清理 · Stale content reviews](unit-04.md#k10-13) | [时效标记 · Expiry marker](atlas-14.md#k10-13) | [过期条目的接替版本<br>superseding version](studio-10.md#t10-13) |
| 09　[著作权、商标与许可清单 · Copyright, trademark and licenses](unit-17.md#k54-07) | [权利清单 · Rights register](atlas-19.md#k54-07) | [各版本的权利来源与日期<br>source and date of each version](studio-54.md#t54-07) |
| 10　[隐私告知与数据流程梳理 · Privacy notices and data maps](unit-17.md#k54-09) | [数据流图 · Data flow diagram](atlas-19.md#k54-09) | [新增接收方与涉及字段<br>new recipient and affected fields](studio-54.md#t54-09) |
| 11　[公共服务办事指南 · Public service instructions](unit-17.md#k55-01) | [受理条件 · Eligibility criteria](atlas-19.md#k55-01) | [新旧公告的受理条件差异<br>changed eligibility wording](studio-55.md#t55-01) |
| 12　[办事表格释义与填表准备 · Understanding official forms](unit-17.md#k55-04) | [必填字段 · Required field](atlas-19.md#k55-04) | [字段适用的触发条件<br>condition activating the field](studio-55.md#t55-04) |
| 13　[政策征求意见与建议书 · Public comments and proposals](unit-17.md#k55-05) | [公开征求意见 · Public consultation](atlas-19.md#k55-05) | [新截止时点的正式通知<br>official revised deadline](studio-55.md#t55-05) |
| 14　[来源与血缘 · Lineage](unit-20.md#k88-02) | [数据血缘 · Data lineage](atlas-26.md#kt88-01) <br>[数据溯源 · Data provenance](atlas-17.md#k34-11) <br>[字段映射 · Field mapping](atlas-14.md#k10-04) <br>[统计口径 · Statistical scope](atlas-14.md#k09-06) | [原始行到图表路径<br>row-to-chart trace](project-88.md#s02) |
| 15　[事实粒度 · Fact grain](unit-20.md#k88-03) | [数据粒度 · Data grain](atlas-26.md#kt88-02) <br>[维度建模 · Dimensional modeling](atlas-17.md#k38-03) <br>[事实表 · Fact table](atlas-23.md#kx38-3a) <br>[维度表 · Dimension table](atlas-24.md#kx38-3b) <br>[唯一键 · Unique key](atlas-08.md#ko18-22) <br>[复合键 · Composite key](atlas-08.md#ko18-118) | [六笔借阅事实表<br>loan fact table](project-88.md#s03) |
| 16　[缺失和异常 · Data quality](unit-20.md#k88-06) | [缺失模式 · Missingness pattern](atlas-17.md#k38-05) <br>[脏数据标记 · Dirty flag](atlas-13.md#k06-15) <br>[零分母 · Zero denominator](atlas-08.md#ko18-6) <br>[非空计数 · COUNTA](atlas-08.md#ko18-36) <br>[空白计数 · COUNTBLANK](atlas-08.md#ko18-37) <br>[缺失值填补 · Imputation](atlas-08.md#ko18-120) | [空白和零对比<br>blank vs zero](project-88.md#s06) |
| 17　[语义层与权限 · Semantics and access](unit-20.md#k88-09) | [语义层 · Semantic layer](atlas-26.md#kt88-03) <br>[角色访问控制 · RBAC](atlas-25.md#kt61-26) <br>[最小权限 · Least privilege](atlas-18.md#k40-10) <br>[数据最小化 · Data minimization](atlas-18.md#k40-12) | [按角色可见字段<br>visible fields](project-88.md#s09) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f21)　·　[斯坦福大学图书馆 · 研究元数据教学指南 · Stanford Libraries · Metadata teaching guide](https://guides.library.stanford.edu/research-metadata)　·　[哈佛肯尼迪学院 · 公共政策实施 · Harvard Kennedy School · Implementing Public Policy](https://bsc.hks.harvard.edu/our-work/training/implementing-public-policy/)

**延伸阅读 · Companion studies**　[R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10)　·　[R55 公共服务共创 · Public co-design](STUDIO-RESEARCH.md#r55)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-21.md#l358)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-22.md#l360)

---
