# 加练 · Practice　调查、统计与证据判断 · Survey design and quantitative evidence

[按任务找课 · Menu](README.md)　/　[术语图解 · Terms](TERMS.md)　/　[旧课加练 · Practice](PRACTICE.md)　/　[离线选词 · Picker](README.md#picker)

先把方括号换成自己的材料。图中箭头指示阅读顺序，双箭头用于对照，问号表示待核。例值只用来演示。多轮对话请在需要你作选择时暂停。<br>
Replace bracketed inputs. Arrows guide reading, double arrows compare and question marks flag checks. Keep illustrative values separate. Pause at user decisions in multi-turn tasks.

[M093 总体趋势为什么与分组相反 · Explain Simpson’s paradox](#m093)　/　[M094 同时比较几十项指标 · Control a family of comparisons](#m094)　/　[M095 缺失值为什么会缺 · Model different kinds of missingness](#m095)　/　[M096 不同研究能不能合并一个数字 · Assess heterogeneity across studies](#m096)　/　[M097 同一批人发了三篇文章 · Spot multiple reports of one cohort](#m097)　/　[M098 控制变量选错怎么办 · Question a proposed adjustment](#m098)　/　[M099 失联和退订怎么区分 · Separate lost contact from cancellation](#m099)

<a id="m093"></a>

## M093　总体趋势为什么与分组相反 · Explain Simpson’s paradox

原课 · Related lesson　[88.12　拆分与归因 · Segmentation](../project-88.md#s12)

**先试一句 · Try this**

> 从[分组人数和成功数]计算各组与总体比例，固定组别权重重算。说明反转来自组内表现还是构成变化，不自动解释因果。

> Compute group and pooled rates in [counts]. Hold group weights fixed and recompute. Separate composition from performance without assuming causation.

### 辛普森悖论 · Simpson's paradox

分组与总体关联方向发生反转。<br>
Reversal of association after aggregation.

图例 · Example　`Groups up ↔ Total down`

![辛普森悖论 · Simpson's paradox — Groups up ↔ Total down](fig/M093.svg)

**初阶 · Beginner**

> 看[分组人数和成功数]，用一句大白话解释“辛普森悖论”。固定组别权重后还会反转吗？请指出我能自己核对的一处细节。

> Explain “Simpson's paradox” in plain language using [counts]. Does reversal survive fixed weights? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 从[分组人数和成功数]计算各组与总体比例，固定组别权重重算。说明反转来自组内表现还是构成变化，不自动解释因果。重点检查“辛普森悖论”。固定组别权重后还会反转吗？并排列出两种情况，标明共同条件、关键差别和出处。

> Compute group and pooled rates in [counts]. Hold group weights fixed and recompute. Separate composition from performance without assuming causation. Focus on “Simpson's paradox”. Does reversal survive fixed weights? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 从[分组人数和成功数]计算各组与总体比例，固定组别权重重算。说明反转来自组内表现还是构成变化，不自动解释因果。请按“辛普森悖论”（分组与总体关联方向发生反转）核验。固定组别权重后还会反转吗？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Compute group and pooled rates in [counts]. Hold group weights fixed and recompute. Separate composition from performance without assuming causation. Audit “Simpson's paradox” using this definition — Reversal of association after aggregation. Does reversal survive fixed weights? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

组别权重改变可反转总体趋势。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Shifting weights can reverse an aggregate. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-16.md)

<a id="m094"></a>

## M094　同时比较几十项指标 · Control a family of comparisons

原课 · Related lesson　[38.09　A/B 测试设计与解读 · A/B tests](../studio-38.md#t38-09)

**先试一句 · Try this**

> 把[指标和试验假设]分成主次与探索性，说明哪些比较算同一组。按给定校正规则列出调整前后变化，保留所有未通过项。

> Group [metrics and hypotheses] as primary, secondary or exploratory. Define comparison families and apply the supplied adjustment. Retain all results.

### 多重比较 · Multiple comparisons

对同一批数据同时提出多项检验。<br>
Several tests on related data.

图例 · Example　`1 test ↔ 40 tests`

![多重比较 · Multiple comparisons — 1 test ↔ 40 tests](fig/M094.svg)

**初阶 · Beginner**

> 看[指标和试验假设]，用一句大白话解释“多重比较”。一共做了多少次比较？请指出我能自己核对的一处细节。

> Explain “Multiple comparisons” in plain language using [metrics and hypotheses]. How many comparisons were attempted? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 把[指标和试验假设]分成主次与探索性，说明哪些比较算同一组。按给定校正规则列出调整前后变化，保留所有未通过项。重点检查“多重比较”。一共做了多少次比较？并排列出两种情况，标明共同条件、关键差别和出处。

> Group [metrics and hypotheses] as primary, secondary or exploratory. Define comparison families and apply the supplied adjustment. Retain all results. Focus on “Multiple comparisons”. How many comparisons were attempted? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 把[指标和试验假设]分成主次与探索性，说明哪些比较算同一组。按给定校正规则列出调整前后变化，保留所有未通过项。请按“多重比较”（对同一批数据同时提出多项检验）核验。一共做了多少次比较？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Group [metrics and hypotheses] as primary, secondary or exploratory. Define comparison families and apply the supplied adjustment. Retain all results. Audit “Multiple comparisons” using this definition — Several tests on related data. How many comparisons were attempted? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

尝试越多越易出现偶然显著。并排核对可以防止把条件变化误读为对象本身的差别。<br>
More attempts create more chances for false positives. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-16.md)

<a id="m095"></a>

## M095　缺失值为什么会缺 · Model different kinds of missingness

原课 · Related lesson　[338　社会调查与问卷研究 · Survey research](../labs-20.md#l338)

**先试一句 · Try this**

> 给[问卷缺失记录]区分设计跳题、拒答、漏填和失联。提出两种缺失机制，说明同一结论在两种假设下会怎样变。

> Separate skips, refusals, omissions and loss in [survey data]. Compare conclusions under two plausible missingness assumptions.

### 缺失机制 · Missingness mechanism

数据未出现的原因与其他变量的关系。<br>
How missingness depends on variables.

图例 · Example　`Observed ↔ Missing`

![缺失机制 · Missingness mechanism — Observed ↔ Missing](fig/M095.svg)

**初阶 · Beginner**

> 看[问卷缺失记录]，用一句大白话解释“缺失机制”。缺失概率可能取决于什么？请指出我能自己核对的一处细节。

> Explain “Missingness mechanism” in plain language using [survey data]. What might predict missingness? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 给[问卷缺失记录]区分设计跳题、拒答、漏填和失联。提出两种缺失机制，说明同一结论在两种假设下会怎样变。重点检查“缺失机制”。缺失概率可能取决于什么？并排列出两种情况，标明共同条件、关键差别和出处。

> Separate skips, refusals, omissions and loss in [survey data]. Compare conclusions under two plausible missingness assumptions. Focus on “Missingness mechanism”. What might predict missingness? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 给[问卷缺失记录]区分设计跳题、拒答、漏填和失联。提出两种缺失机制，说明同一结论在两种假设下会怎样变。请按“缺失机制”（数据未出现的原因与其他变量的关系）核验。缺失概率可能取决于什么？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Separate skips, refusals, omissions and loss in [survey data]. Compare conclusions under two plausible missingness assumptions. Audit “Missingness mechanism” using this definition — How missingness depends on variables. What might predict missingness? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

只分析完整行可能改变样本构成。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Complete cases may be unrepresentative. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-16.md)

<a id="m096"></a>

## M096　不同研究能不能合并一个数字 · Assess heterogeneity across studies

原课 · Related lesson　[334　系统综述与证据综合 · Systematic evidence review](../labs-20.md#l334)

**先试一句 · Try this**

> 按[公开研究摘要和效应表]统一方向、单位、对象和观察期。标出不能合并的理由，解释预测区间与总体均值区间分别回答什么。

> Align direction, units, populations and windows in [study summaries]. Identify reasons to avoid pooling and distinguish prediction from mean intervals.

### 研究异质性 · Study heterogeneity

研究间对象方法或结果的差别。<br>
Differences across study populations, methods or results.

图例 · Example　`Week 1 ↔ Year 1`

![研究异质性 · Study heterogeneity — Week 1 ↔ Year 1](fig/M096.svg)

**初阶 · Beginner**

> 看[公开研究摘要和效应表]，用一句大白话解释“研究异质性”。结局与随访期能对齐吗？请指出我能自己核对的一处细节。

> Explain “Study heterogeneity” in plain language using [study summaries]. Do outcomes and follow-up align? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 按[公开研究摘要和效应表]统一方向、单位、对象和观察期。标出不能合并的理由，解释预测区间与总体均值区间分别回答什么。重点检查“研究异质性”。结局与随访期能对齐吗？并排列出两种情况，标明共同条件、关键差别和出处。

> Align direction, units, populations and windows in [study summaries]. Identify reasons to avoid pooling and distinguish prediction from mean intervals. Focus on “Study heterogeneity”. Do outcomes and follow-up align? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 按[公开研究摘要和效应表]统一方向、单位、对象和观察期。标出不能合并的理由，解释预测区间与总体均值区间分别回答什么。请按“研究异质性”（研究间对象方法或结果的差别）核验。结局与随访期能对齐吗？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Align direction, units, populations and windows in [study summaries]. Identify reasons to avoid pooling and distinguish prediction from mean intervals. Audit “Study heterogeneity” using this definition — Differences across study populations, methods or results. Do outcomes and follow-up align? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

随访时间不同会改变效应含义。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Follow-up length changes the interpretation. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-16.md)

<a id="m097"></a>

## M097　同一批人发了三篇文章 · Spot multiple reports of one cohort

原课 · Related lesson　[659　研究样本重叠与重复计数 · Overlapping study samples](../guides/659.md)

**先试一句 · Try this**

> 核对[论文]的登记号、地点、日期和随访波次，给出不重复的人数范围。

> Match registration, sites, dates and waves in [papers]. Bound unique participant counts.

### 样本重叠 · Sample overlap

多篇结果使用部分或全部相同对象。<br>
Multiple reports sharing participants.

图例 · Example　`3 papers → 1 cohort?`

![样本重叠 · Sample overlap — 3 papers → 1 cohort?](fig/M097.svg)

**初阶 · Beginner**

> 看[论文]，用一句大白话解释“样本重叠”。各文共用了多少参与者？请指出我能自己核对的一处细节。

> Explain “Sample overlap” in plain language using [papers]. How many participants overlap? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 核对[论文]的登记号、地点、日期和随访波次，给出不重复的人数范围。重点检查“样本重叠”。各文共用了多少参与者？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Match registration, sites, dates and waves in [papers]. Bound unique participant counts. Focus on “Sample overlap”. How many participants overlap? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 核对[论文]的登记号、地点、日期和随访波次，给出不重复的人数范围。请按“样本重叠”（多篇结果使用部分或全部相同对象）核验。各文共用了多少参与者？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Match registration, sites, dates and waves in [papers]. Bound unique participant counts. Audit “Sample overlap” using this definition — Multiple reports sharing participants. How many participants overlap? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

篇数会夸大独立信息量。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Paper counts can inflate independent evidence. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-16.md)

<a id="m098"></a>

## M098　控制变量选错怎么办 · Question a proposed adjustment

原课 · Related lesson　[B13　因果图与变量选择 · Causal diagrams and variable selection](../guides/PRACTICE.md#b13)

**先试一句 · Try this**

> 给[假设]画两种因果结构，说明同一个变量在两种图里扮演什么角色，哪些依据不足。

> Draw two causal structures for [hypothesis]. Compare the role of one variable and flag unsupported assumptions.

### 碰撞点 · Collider

同时受两个变量影响的共同结果。<br>
A shared effect of two variables.

图例 · Example　`A and B → C`

![碰撞点 · Collider — A and B → C](fig/M098.svg)

**初阶 · Beginner**

> 看[假设]，用一句大白话解释“碰撞点”。控制它是否引入新关联？请指出我能自己核对的一处细节。

> Explain “Collider” in plain language using [hypothesis]. Could adjustment induce association? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 给[假设]画两种因果结构，说明同一个变量在两种图里扮演什么角色，哪些依据不足。重点检查“碰撞点”。控制它是否引入新关联？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Draw two causal structures for [hypothesis]. Compare the role of one variable and flag unsupported assumptions. Focus on “Collider”. Could adjustment induce association? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 给[假设]画两种因果结构，说明同一个变量在两种图里扮演什么角色，哪些依据不足。请按“碰撞点”（同时受两个变量影响的共同结果）核验。控制它是否引入新关联？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Draw two causal structures for [hypothesis]. Compare the role of one variable and flag unsupported assumptions. Audit “Collider” using this definition — A shared effect of two variables. Could adjustment induce association? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

按共同结果筛选可能引入虚假关联。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Conditioning on a common effect can induce association. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-16.md)

<a id="m099"></a>

## M099　失联和退订怎么区分 · Separate lost contact from cancellation

原课 · Related lesson　[661　事件发生时间与删失数据 · Time-to-event data and censoring](../guides/661.md)

**先试一句 · Try this**

> 按[模拟会员日志]标最后确认使用日和确切退订日，未知日期不强填。

> Mark last confirmed use and observed cancellation in [mock logs]. Keep unknown dates open.

### 竞争事件 · Competing event

出现后妨碍目标事件发生的另一事件。<br>
Event precluding the target outcome.

图例 · Example　`Lost contact ↔ Opted out`

![竞争事件 · Competing event — Lost contact ↔ Opted out](fig/M099.svg)

**初阶 · Beginner**

> 看[模拟会员日志]，用一句大白话解释“竞争事件”。何时失去追踪何时明确退出？请指出我能自己核对的一处细节。

> Explain “Competing event” in plain language using [mock logs]. When did contact stop or withdrawal occur? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 按[模拟会员日志]标最后确认使用日和确切退订日，未知日期不强填。重点检查“竞争事件”。何时失去追踪何时明确退出？并排列出两种情况，标明共同条件、关键差别和出处。

> Mark last confirmed use and observed cancellation in [mock logs]. Keep unknown dates open. Focus on “Competing event”. When did contact stop or withdrawal occur? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 按[模拟会员日志]标最后确认使用日和确切退订日，未知日期不强填。请按“竞争事件”（出现后妨碍目标事件发生的另一事件）核验。何时失去追踪何时明确退出？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Mark last confirmed use and observed cancellation in [mock logs]. Keep unknown dates open. Audit “Competing event” using this definition — Event precluding the target outcome. When did contact stop or withdrawal occur? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

无法再观察和确定退出含义不同。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Lack of observation differs from confirmed exit. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-16.md)
