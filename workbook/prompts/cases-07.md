<a id="top"></a>

# 数据体系、算法与决策 · Data systems and decision science

[按旧分区浏览 · Destinations](CASES.md)　/　[全部分区 · Menu](README.md)

[统一指标与语义层建设 · Metrics and semantic layer](#c614)　/　[数据目录与血缘追踪 · Data catalogue and lineage](#c615)　/　[数据质量服务与契约 · Data quality contracts](#c616)　/　[客户与商品主数据合并 · Master data reconciliation](#c617)　/　[公开数据去标识与发布审查 · Open data privacy review](#c618)　/　[实时异常监测与值班台 · Anomaly monitoring desk](#c619)　/　[多实验并行与流量治理 · Concurrent experiment platform](#c620)　/　[多目标资源分配优化 · Multi-objective allocation](#c622)　/　[不确定性与情景压力测试 · Scenario stress testing](#c623)　/　[地址标准化与地名匹配 · Address matching](#c624)　/　[室内空间定位与楼层地图 · Indoor mapping](#c625)　/　[高管经营例会数据包 · Executive performance review](#c626)

<a id="c614"></a>

## C614　统一指标与语义层建设 · Metrics and semantic layer

[38.01　业务指标树与统一口径 · Metric trees and definitions](../../workbook/studio-38.md#t38-01)

**原课词卡 · Related vocabulary**　[指标口径 · Metric definition](../atlas-17.md#k38-01)　/　[时间窗 · Time window](../atlas-08.md#ko19-3)　/　[语义层 · Semantic layer](../atlas-26.md#kt88-03)

**怎么用 · How to use**　用「同名指标」练习「业务指标树与统一口径」。先从一条能核实的细节开始。<br>
Practise metric trees and definitions with [metrics]. Start with one verifiable detail.

![统一指标与语义层建设 · Metrics and semantic layer · 同名指标 · metrics](fig/c614.svg)

**初阶 · Start**

> 从[同名指标]挑一条记录或细节，演示「统一指标与语义层建设」怎么提问才具体。
>
> Select one record or detail from [metrics] and show how to make a precise request for Metrics and semantic layer.

**中阶 · Apply**

> 为[同名指标]明确分母、时间窗、粒度和复算样例。
>
> Define denominator, period, grain and test cases for [metrics].

**高阶 · Review**

> 为[同名指标]明确分母、时间窗、粒度和复算样例。 用两行同名但含义不同的样本检查是否应该合并。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Define denominator, period, grain and test cases for [metrics]. Test two similarly named rows with different meanings before merging. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

同名字段未必统计同一种对象。把「统一指标与语义层建设」放在「业务指标树与统一口径」里练，是为了让每项要求都能回到「同名指标」核实。

Identical labels can hide different units. For Metrics and semantic layer, the check in metric trees and definitions is to trace each requirement back to [metrics].

[本组目录 · Contents](#top)

<a id="c615"></a>

## C615　数据目录与血缘追踪 · Data catalogue and lineage

[350　数据仓库与数据治理 · Data warehousing and governance](../../workbook/labs-21.md#l350)

**原课词卡 · Related vocabulary**　[缓慢变化维度 · Slowly changing dimension](../labs-21.md#l350)　/　[字段映射 · Field mapping](../atlas-14.md#k10-04)

**怎么用 · How to use**　用「字段映射」练习「数据仓库与数据治理」。先从一条能核实的细节开始。<br>
Practise data warehousing and governance with [columns]. Start with one verifiable detail.

![数据目录与血缘追踪 · Data catalogue and lineage · 字段映射 · columns](fig/c615.svg)

**初阶 · Start**

> 我要处理「数据目录与血缘追踪」。只用[字段映射]给我一份最小示例，缺资料先问我。
>
> For Data catalogue and lineage, use [columns] to make a minimal example. Ask first if information is missing.

**中阶 · Apply**

> 从[字段映射]反查源表，列改名会影响的下游报告。
>
> Trace [columns] to sources and report rename impacts.

**高阶 · Review**

> 从[字段映射]反查源表，列改名会影响的下游报告。 用两行同名但含义不同的样本检查是否应该合并。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Trace [columns] to sources and report rename impacts. Test two similarly named rows with different meanings before merging. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

同名字段未必统计同一种对象。把「数据目录与血缘追踪」放在「数据仓库与数据治理」里练，是为了让每项要求都能回到「字段映射」核实。

Identical labels can hide different units. For Data catalogue and lineage, the check in data warehousing and governance is to trace each requirement back to [columns].

[本组目录 · Contents](#top)

<a id="c616"></a>

## C616　数据质量服务与契约 · Data quality contracts

[350　数据仓库与数据治理 · Data warehousing and governance](../../workbook/labs-21.md#l350)

**原课词卡 · Related vocabulary**　[缓慢变化维度 · Slowly changing dimension](../labs-21.md#l350)

**怎么用 · How to use**　用「入库字段」练习「数据仓库与数据治理」。先从一条能核实的细节开始。<br>
Practise data warehousing and governance with [fields]. Start with one verifiable detail.

![数据质量服务与契约 · Data quality contracts · 入库字段 · fields](fig/c616.svg)

**初阶 · Start**

> 根据[入库字段]，用三行写出「数据质量服务与契约」的第一版，指出我要确认的一个细节。
>
> Draft a three-line example of Data quality contracts using [fields]. Identify one detail I should confirm.

**中阶 · Apply**

> 为[入库字段]写类型、缺失阈值和异常责任人。
>
> Specify types, missingness limits and owners for [fields].

**高阶 · Review**

> 为[入库字段]写类型、缺失阈值和异常责任人。 用两行同名但含义不同的样本检查是否应该合并。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Specify types, missingness limits and owners for [fields]. Test two similarly named rows with different meanings before merging. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

同名字段未必统计同一种对象。把「数据质量服务与契约」放在「数据仓库与数据治理」里练，是为了让每项要求都能回到「入库字段」核实。

Identical labels can hide different units. For Data quality contracts, the check in data warehousing and governance is to trace each requirement back to [fields].

[本组目录 · Contents](#top)

<a id="c617"></a>

## C617　客户与商品主数据合并 · Master data reconciliation

[350　数据仓库与数据治理 · Data warehousing and governance](../../workbook/labs-21.md#l350)

**原课词卡 · Related vocabulary**　[缓慢变化维度 · Slowly changing dimension](../labs-21.md#l350)　/　[主数据 · Master data](../atlas-26.md#kt70-01)

**怎么用 · How to use**　用「重复记录」练习「数据仓库与数据治理」。先从一条能核实的细节开始。<br>
Practise data warehousing and governance with [records]. Start with one verifiable detail.

![客户与商品主数据合并 · Master data reconciliation · 重复记录 · records](fig/c617.svg)

**初阶 · Start**

> 从[重复记录]挑一条记录或细节，演示「客户与商品主数据合并」怎么提问才具体。
>
> Select one record or detail from [records] and show how to make a precise request for Master data reconciliation.

**中阶 · Apply**

> 对[重复记录]列匹配依据，疑似同名先分开，给拆分规则。
>
> Justify matches for [records], preserve namesakes and allow splits.

**高阶 · Review**

> 对[重复记录]列匹配依据，疑似同名先分开，给拆分规则。 用两行同名但含义不同的样本检查是否应该合并。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Justify matches for [records], preserve namesakes and allow splits. Test two similarly named rows with different meanings before merging. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

同名字段未必统计同一种对象。把「客户与商品主数据合并」放在「数据仓库与数据治理」里练，是为了让每项要求都能回到「重复记录」核实。

Identical labels can hide different units. For Master data reconciliation, the check in data warehousing and governance is to trace each requirement back to [records].

[本组目录 · Contents](#top)

<a id="c618"></a>

## C618　公开数据去标识与发布审查 · Open data privacy review

[359　开放数据发布 · Open data publishing](../../workbook/labs-21.md#l359)

**原课词卡 · Related vocabulary**　[数据使用许可 · Data licence](../labs-21.md#l359)

**怎么用 · How to use**　用「拟公开样本」练习「开放数据发布」。先从一条能核实的细节开始。<br>
Practise open data publishing with [release sample]. Start with one verifiable detail.

![公开数据去标识与发布审查 · Open data privacy review · 拟公开样本 · release sample](fig/c618.svg)

**初阶 · Start**

> 我要处理「公开数据去标识与发布审查」。只用[拟公开样本]给我一份最小示例，缺资料先问我。
>
> For Open data privacy review, use [release sample] to make a minimal example. Ask first if information is missing.

**中阶 · Apply**

> 对[拟公开样本]逐字段说明用途，标记可删与需复核组合。
>
> Justify fields in [release sample] and flag sensitive combinations.

**高阶 · Review**

> 对[拟公开样本]逐字段说明用途，标记可删与需复核组合。 用两行同名但含义不同的样本检查是否应该合并。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Justify fields in [release sample] and flag sensitive combinations. Test two similarly named rows with different meanings before merging. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

同名字段未必统计同一种对象。把「公开数据去标识与发布审查」放在「开放数据发布」里练，是为了让每项要求都能回到「拟公开样本」核实。

Identical labels can hide different units. For Open data privacy review, the check in open data publishing is to trace each requirement back to [release sample].

[本组目录 · Contents](#top)

<a id="c619"></a>

## C619　实时异常监测与值班台 · Anomaly monitoring desk

[351　实时数据管道 · Streaming data pipeline](../../workbook/labs-21.md#l351)

**原课词卡 · Related vocabulary**　[事件时间 · Event time](../labs-21.md#l351)

**怎么用 · How to use**　用「事件流」练习「实时数据管道」。先从一条能核实的细节开始。<br>
Practise streaming data pipeline with [events]. Start with one verifiable detail.

![实时异常监测与值班台 · Anomaly monitoring desk · 事件流 · events](fig/c619.svg)

**初阶 · Start**

> 根据[事件流]，用三行写出「实时异常监测与值班台」的第一版，指出我要确认的一个细节。
>
> Draft a three-line example of Anomaly monitoring desk using [events]. Identify one detail I should confirm.

**中阶 · Apply**

> 为[事件流]写告警窗口、重复合并与恢复标准。
>
> Define alert windows, grouping and recovery for [events].

**高阶 · Review**

> 为[事件流]写告警窗口、重复合并与恢复标准。 用两行同名但含义不同的样本检查是否应该合并。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Define alert windows, grouping and recovery for [events]. Test two similarly named rows with different meanings before merging. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

同名字段未必统计同一种对象。把「实时异常监测与值班台」放在「实时数据管道」里练，是为了让每项要求都能回到「事件流」核实。

Identical labels can hide different units. For Anomaly monitoring desk, the check in streaming data pipeline is to trace each requirement back to [events].

[本组目录 · Contents](#top)

<a id="c620"></a>

## C620　多实验并行与流量治理 · Concurrent experiment platform

[339　随机对照产品实验 · Product experimentation](../../workbook/labs-20.md#l339)

**原课词卡 · Related vocabulary**　[样本比例失配 · Sample ratio mismatch](../labs-20.md#l339)

**怎么用 · How to use**　用「并行试验」练习「随机对照产品实验」。先从一条能核实的细节开始。<br>
Practise product experimentation with [experiments]. Start with one verifiable detail.

![多实验并行与流量治理 · Concurrent experiment platform · 并行试验 · experiments](fig/c620.svg)

**初阶 · Start**

> 从[并行试验]挑一条记录或细节，演示「多实验并行与流量治理」怎么提问才具体。
>
> Select one record or detail from [experiments] and show how to make a precise request for Concurrent experiment platform.

**中阶 · Apply**

> 对[并行试验]检查人群交叠，列互斥分流和停试条件。
>
> Check [experiments] for overlap, exclusions and stop rules.

**高阶 · Review**

> 对[并行试验]检查人群交叠，列互斥分流和停试条件。 用两行同名但含义不同的样本检查是否应该合并。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Check [experiments] for overlap, exclusions and stop rules. Test two similarly named rows with different meanings before merging. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

同名字段未必统计同一种对象。把「多实验并行与流量治理」放在「随机对照产品实验」里练，是为了让每项要求都能回到「并行试验」核实。

Identical labels can hide different units. For Concurrent experiment platform, the check in product experimentation is to trace each requirement back to [experiments].

[本组目录 · Contents](#top)

<a id="c622"></a>

## C622　多目标资源分配优化 · Multi-objective allocation

[38.12　路径规划与资源优化 · Routing and allocation](../../workbook/studio-38.md#t38-12)

**原课词卡 · Related vocabulary**　[约束满足 · Constraint satisfaction](../atlas-17.md#k38-12)

**怎么用 · How to use**　用「资源上限」练习「路径规划与资源优化」。先从一条能核实的细节开始。<br>
Practise routing and allocation with [limits]. Start with one verifiable detail.

![多目标资源分配优化 · Multi-objective allocation · 资源上限 · limits](fig/c622.svg)

**初阶 · Start**

> 根据[资源上限]，用三行写出「多目标资源分配优化」的第一版，指出我要确认的一个细节。
>
> Draft a three-line example of Multi-objective allocation using [limits]. Identify one detail I should confirm.

**中阶 · Apply**

> 按[资源上限]同时比较成本、时长和公平性，列三个不能兼得的选择，说明放宽哪条约束才能改善。
>
> Compare cost, time and fairness under [limits]. Give three trade-offs and identify which constraint to relax.

**高阶 · Review**

> 按[资源上限]同时比较成本、时长和公平性，列三个不能兼得的选择，说明放宽哪条约束才能改善。 用两行同名但含义不同的样本检查是否应该合并。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Compare cost, time and fairness under [limits]. Give three trade-offs and identify which constraint to relax. Test two similarly named rows with different meanings before merging. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

同名字段未必统计同一种对象。把「多目标资源分配优化」放在「路径规划与资源优化」里练，是为了让每项要求都能回到「资源上限」核实。

Identical labels can hide different units. For Multi-objective allocation, the check in routing and allocation is to trace each requirement back to [limits].

[本组目录 · Contents](#top)

<a id="c623"></a>

## C623　不确定性与情景压力测试 · Scenario stress testing

[340　数学建模与仿真 · Mathematical modelling](../../workbook/labs-20.md#l340)

**原课词卡 · Related vocabulary**　[量纲一致性 · Dimensional consistency](../labs-20.md#l340)　/　[关键假设 · Critical assumption](../atlas-05.md#ko13-6)

**怎么用 · How to use**　用「关键假设」练习「数学建模与仿真」。先从一条能核实的细节开始。<br>
Practise mathematical modelling with [assumptions]. Start with one verifiable detail.

![不确定性与情景压力测试 · Scenario stress testing · 关键假设 · assumptions](fig/c623.svg)

**初阶 · Start**

> 从[关键假设]挑一条记录或细节，演示「不确定性与情景压力测试」怎么提问才具体。
>
> Select one record or detail from [assumptions] and show how to make a precise request for Scenario stress testing.

**中阶 · Apply**

> 让[关键假设]单独和联动变化，标出结论反转点。
>
> Vary [assumptions] alone and jointly to find reversals.

**高阶 · Review**

> 让[关键假设]单独和联动变化，标出结论反转点。 用两行同名但含义不同的样本检查是否应该合并。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Vary [assumptions] alone and jointly to find reversals. Test two similarly named rows with different meanings before merging. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

同名字段未必统计同一种对象。把「不确定性与情景压力测试」放在「数学建模与仿真」里练，是为了让每项要求都能回到「关键假设」核实。

Identical labels can hide different units. For Scenario stress testing, the check in mathematical modelling is to trace each requirement back to [assumptions].

[本组目录 · Contents](#top)

<a id="c624"></a>

## C624　地址标准化与地名匹配 · Address matching

[352　地理信息系统 GIS · GIS project](../../workbook/labs-21.md#l352)

**原课词卡 · Related vocabulary**　[坐标参考系 · Coordinate reference system](../labs-21.md#l352)

**怎么用 · How to use**　用「地址样本」练习「地理信息系统 GIS」。先从一条能核实的细节开始。<br>
Practise gis project with [addresses]. Start with one verifiable detail.

![地址标准化与地名匹配 · Address matching · 地址样本 · addresses](fig/c624.svg)

**初阶 · Start**

> 我要处理「地址标准化与地名匹配」。只用[地址样本]给我一份最小示例，缺资料先问我。
>
> For Address matching, use [addresses] to make a minimal example. Ask first if information is missing.

**中阶 · Apply**

> 从[地址样本]统一别名、保留原文，给重名地的澄清问题。
>
> Normalize [addresses], preserve originals and query ambiguous names.

**高阶 · Review**

> 从[地址样本]统一别名、保留原文，给重名地的澄清问题。 用两行同名但含义不同的样本检查是否应该合并。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Normalize [addresses], preserve originals and query ambiguous names. Test two similarly named rows with different meanings before merging. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

同名字段未必统计同一种对象。把「地址标准化与地名匹配」放在「地理信息系统 GIS」里练，是为了让每项要求都能回到「地址样本」核实。

Identical labels can hide different units. For Address matching, the check in gis project is to trace each requirement back to [addresses].

[本组目录 · Contents](#top)

<a id="c625"></a>

## C625　室内空间定位与楼层地图 · Indoor mapping

[142　交互式地图与位置服务 · Interactive mapping](../../workbook/labs-04.md#l142)

**原课词卡 · Related vocabulary**　[标记聚合 · Marker clustering](../labs-04.md#l142)

**怎么用 · How to use**　用「楼层图」练习「交互式地图与位置服务」。先从一条能核实的细节开始。<br>
Practise interactive mapping with [plans]. Start with one verifiable detail.

![室内空间定位与楼层地图 · Indoor mapping · 楼层图 · plans](fig/c625.svg)

**初阶 · Start**

> 根据[楼层图]，用三行写出「室内空间定位与楼层地图」的第一版，指出我要确认的一个细节。
>
> Draft a three-line example of Indoor mapping using [plans]. Identify one detail I should confirm.

**中阶 · Apply**

> 按[楼层图]写跨层路径，标出楼梯替代路线与定位误差。
>
> Describe floor transitions, alternatives and uncertainty on [plans].

**高阶 · Review**

> 按[楼层图]写跨层路径，标出楼梯替代路线与定位误差。 用两行同名但含义不同的样本检查是否应该合并。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Describe floor transitions, alternatives and uncertainty on [plans]. Test two similarly named rows with different meanings before merging. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

同名字段未必统计同一种对象。把「室内空间定位与楼层地图」放在「交互式地图与位置服务」里练，是为了让每项要求都能回到「楼层图」核实。

Identical labels can hide different units. For Indoor mapping, the check in interactive mapping is to trace each requirement back to [plans].

[本组目录 · Contents](#top)

<a id="c626"></a>

## C626　高管经营例会数据包 · Executive performance review

[88　数据分析平台 · Data analytics platform](../../workbook/project-88.md)

**原课词卡 · Related vocabulary**　[语义层 · Semantic layer](../atlas-26.md#kt88-03)　/　[数据新鲜度 · Data freshness](../atlas-26.md#kt88-04)　/　[下钻 · Drill-down](../atlas-26.md#kt88-05)

**怎么用 · How to use**　用「经营报表」练习「数据分析平台」。先从一条能核实的细节开始。<br>
Practise data analytics platform with [report]. Start with one verifiable detail.

![高管经营例会数据包 · Executive performance review · 经营报表 · report](fig/c626.svg)

**初阶 · Start**

> 从[经营报表]挑一条记录或细节，演示「高管经营例会数据包」怎么提问才具体。
>
> Select one record or detail from [report] and show how to make a precise request for Executive performance review.

**中阶 · Apply**

> 把[经营报表]改写成异常、解释、待决事项和追踪指标。
>
> Turn [report] into exceptions, explanations, decisions and follow-up.

**高阶 · Review**

> 把[经营报表]改写成异常、解释、待决事项和追踪指标。 用两行同名但含义不同的样本检查是否应该合并。逐项标明来源与假设，再给一条能检查结果的追问。
>
> Turn [report] into exceptions, explanations, decisions and follow-up. Test two similarly named rows with different meanings before merging. Distinguish evidence from assumptions and give one follow-up question to verify the answer.

**专业人士为什么这样写 · Why professionals specify this**

同名字段未必统计同一种对象。把「高管经营例会数据包」放在「数据分析平台」里练，是为了让每项要求都能回到「经营报表」核实。

Identical labels can hide different units. For Executive performance review, the check in data analytics platform is to trace each requirement back to [report].

[本组目录 · Contents](#top)
