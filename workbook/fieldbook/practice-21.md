# 加练 · Practice　商业机制、采购与履约 · Commerce, procurement and fulfillment

[按任务找课 · Menu](README.md)　/　[术语图解 · Terms](TERMS.md)　/　[旧课加练 · Practice](PRACTICE.md)　/　[离线选词 · Picker](README.md#picker)

先把方括号换成自己的材料。图中箭头指示阅读顺序，双箭头用于对照，问号表示待核。例值只用来演示。多轮对话请在需要你作选择时暂停。<br>
Replace bracketed inputs. Arrows guide reading, double arrows compare and question marks flag checks. Keep illustrative values separate. Pause at user decisions in multi-turn tasks.

[M119 最小起订量与整箱补货 · Round replenishment to order constraints](#m119)　/　[M120 拼箱计费重与拆包比较 · Compare dimensional shipping charges](#m120)　/　[M121 多件套只退其中一件 · Trace a partial bundle return](#m121)　/　[M122 多个成本动因如何分摊 · Allocate costs across activities](#m122)　/　[M123 退货后达人佣金变化 · Explain affiliate reversals](#m123)　/　[M124 到港后不同计费时钟 · Compare container fee clocks](#m124)

<a id="m119"></a>

## M119　最小起订量与整箱补货 · Round replenishment to order constraints

原课 · Related lesson　[36.05　需求预测与补货计划 · Demand and replenishment plans](../studio-36.md#t36-05)

**先试一句 · Try this**

> 把[净需求、箱规、起订量和保质期]分成理论需求与可下单数量。逐步标出每次取整多出的库存，比较合单和延期。

> Convert [net demand, case size, minimum order and shelf life] to feasible orders. Track rounding surplus and compare pooling with delay.

### 订货倍数 · Order multiple

允许下单的包装单位步长。<br>
Pack increment allowed for orders.

图例 · Example　`Need 13 → 2 × 10`

![订货倍数 · Order multiple — Need 13 → 2 × 10](fig/M119.svg)

**初阶 · Beginner**

> 看[净需求、箱规、起订量和保质期]，用一句大白话解释“订货倍数”。满足整箱后要多订几件？请指出我能自己核对的一处细节。

> Explain “Order multiple” in plain language using [net demand, case size, minimum order and shelf life]. How many extra units complete the case? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 把[净需求、箱规、起订量和保质期]分成理论需求与可下单数量。逐步标出每次取整多出的库存，比较合单和延期。重点检查“订货倍数”。满足整箱后要多订几件？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Convert [net demand, case size, minimum order and shelf life] to feasible orders. Track rounding surplus and compare pooling with delay. Focus on “Order multiple”. How many extra units complete the case? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 把[净需求、箱规、起订量和保质期]分成理论需求与可下单数量。逐步标出每次取整多出的库存，比较合单和延期。请按“订货倍数”（允许下单的包装单位步长）核验。满足整箱后要多订几件？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Convert [net demand, case size, minimum order and shelf life] to feasible orders. Track rounding surplus and compare pooling with delay. Audit “Order multiple” using this definition — Pack increment allowed for orders. How many extra units complete the case? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

达到最小量仍可能不够整箱。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
A minimum quantity may violate pack increments. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-21.md)

<a id="m120"></a>

## M120　拼箱计费重与拆包比较 · Compare dimensional shipping charges

原课 · Related lesson　[36.09　包装装载与运费测算 · Packing and freight estimates](../studio-36.md#t36-09)

**先试一句 · Try this**

> 按[承运规则和包裹尺寸]分别算每件实重、体积重、最低计费及进位。对照合箱和拆箱，标明先逐件还是先求和。

> Use [carrier rules and dimensions] to compare actual weight, volumetric weight, minima and rounding per parcel versus combined shipment.

### 计费重量 · Chargeable weight

按给定规则选择的计价重量。<br>
Weight used by the stated tariff.

图例 · Example　`Actual 5 ↔ Volume 8`

![计费重量 · Chargeable weight — Actual 5 ↔ Volume 8](fig/M120.svg)

**初阶 · Beginner**

> 看[承运规则和包裹尺寸]，用一句大白话解释“计费重量”。拆包后每件如何取整？请指出我能自己核对的一处细节。

> Explain “Chargeable weight” in plain language using [carrier rules and dimensions]. How is each parcel rounded? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 按[承运规则和包裹尺寸]分别算每件实重、体积重、最低计费及进位。对照合箱和拆箱，标明先逐件还是先求和。重点检查“计费重量”。拆包后每件如何取整？并排列出两种情况，标明共同条件、关键差别和出处。

> Use [carrier rules and dimensions] to compare actual weight, volumetric weight, minima and rounding per parcel versus combined shipment. Focus on “Chargeable weight”. How is each parcel rounded? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 按[承运规则和包裹尺寸]分别算每件实重、体积重、最低计费及进位。对照合箱和拆箱，标明先逐件还是先求和。请按“计费重量”（按给定规则选择的计价重量）核验。拆包后每件如何取整？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Use [carrier rules and dimensions] to compare actual weight, volumetric weight, minima and rounding per parcel versus combined shipment. Audit “Chargeable weight” using this definition — Weight used by the stated tariff. How is each parcel rounded? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

拆包后取整和最低费用可能重复发生。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Rounding and minimums may recur per parcel. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-21.md)

<a id="m121"></a>

## M121　多件套只退其中一件 · Trace a partial bundle return

原课 · Related lesson　[381　退货与逆向物流 · Reverse logistics](../labs-23.md#l381)

**先试一句 · Try this**

> 按[套装明细和退回规则]追踪主体、赠品、组合折扣和运费。列整套退与缺件退的不同结果，不替商家补未写的规则。

> Apply [bundle return terms] to main items, gifts, discounts and shipping. Compare complete and incomplete returns without inventing policy.

### 套装分摊 · Bundle allocation

把组合成交额分给各单件。<br>
Distributing a bundle price across items.

图例 · Example　`90 → 60 + 30`

![套装分摊 · Bundle allocation — 90 → 60 + 30](fig/M121.svg)

**初阶 · Beginner**

> 看[套装明细和退回规则]，用一句大白话解释“套装分摊”。单件按哪一比例分配优惠？请指出我能自己核对的一处细节。

> Explain “Bundle allocation” in plain language using [bundle return terms]. What discount share belongs to this item? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 按[套装明细和退回规则]追踪主体、赠品、组合折扣和运费。列整套退与缺件退的不同结果，不替商家补未写的规则。重点检查“套装分摊”。单件按哪一比例分配优惠？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Apply [bundle return terms] to main items, gifts, discounts and shipping. Compare complete and incomplete returns without inventing policy. Focus on “Bundle allocation”. What discount share belongs to this item? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 按[套装明细和退回规则]追踪主体、赠品、组合折扣和运费。列整套退与缺件退的不同结果，不替商家补未写的规则。请按“套装分摊”（把组合成交额分给各单件）核验。单件按哪一比例分配优惠？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Apply [bundle return terms] to main items, gifts, discounts and shipping. Compare complete and incomplete returns without inventing policy. Audit “Bundle allocation” using this definition — Distributing a bundle price across items. What discount share belongs to this item? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

按单件原价退会漏算组合优惠。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
List prices can ignore a bundle discount. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-21.md)

<a id="m122"></a>

## M122　多个成本动因如何分摊 · Allocate costs across activities

原课 · Related lesson　[53.08　成本分摊与毛利分析 · Cost allocation and margins](../studio-53.md#t53-08)

**先试一句 · Try this**

> 从[订单、工时、换线与检验记录]按活动分费用池。比较按件数与按作业量分摊，核对总额并解释产品排名变化。

> Pool [orders, labor, setups and inspections] by activity. Compare unit and activity allocations, reconcile totals and explain product rank shifts.

### 成本动因 · Cost driver

用于解释或分配费用的业务量。<br>
Activity measure used to assign cost.

图例 · Example　`Orders ↔ Hours`

![成本动因 · Cost driver — Orders ↔ Hours](fig/M122.svg)

**初阶 · Beginner**

> 看[订单、工时、换线与检验记录]，用一句大白话解释“成本动因”。换分摊基准后谁承担更多？请指出我能自己核对的一处细节。

> Explain “Cost driver” in plain language using [orders, labor, setups and inspections]. Who pays more under another driver? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 从[订单、工时、换线与检验记录]按活动分费用池。比较按件数与按作业量分摊，核对总额并解释产品排名变化。重点检查“成本动因”。换分摊基准后谁承担更多？并排列出两种情况，标明共同条件、关键差别和出处。

> Pool [orders, labor, setups and inspections] by activity. Compare unit and activity allocations, reconcile totals and explain product rank shifts. Focus on “Cost driver”. Who pays more under another driver? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 从[订单、工时、换线与检验记录]按活动分费用池。比较按件数与按作业量分摊，核对总额并解释产品排名变化。请按“成本动因”（用于解释或分配费用的业务量）核验。换分摊基准后谁承担更多？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Pool [orders, labor, setups and inspections] by activity. Compare unit and activity allocations, reconcile totals and explain product rank shifts. Audit “Cost driver” using this definition — Activity measure used to assign cost. Who pays more under another driver? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

单一基准可能让一组替另一组分担。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Single drivers can cross-subsidize groups. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-21.md)

<a id="m123"></a>

## M123　退货后达人佣金变化 · Explain affiliate reversals

原课 · Related lesson　[573　推荐归因与佣金冲正 · Referral attribution and reversals](../prompts/573.md)

**先试一句 · Try this**

> 把[订单、归因记录和退货时间]按原订单串起，重算受影响的佣金和未结余额。

> Trace [attribution and returns] to original orders. Recalculate affected commissions and unsettled balances.

### 有效成交额 · Eligible sales

扣除不计佣部分后可提成的金额。<br>
Sales qualifying for commission after adjustments.

图例 · Example　`120−20 = 100`

![有效成交额 · Eligible sales — 120−20 = 100](fig/M123.svg)

**初阶 · Beginner**

> 看[订单、归因记录和退货时间]，用一句大白话解释“有效成交额”。退回金额是否还在基数里？请指出我能自己核对的一处细节。

> Explain “Eligible sales” in plain language using [attribution and returns]. Is refunded revenue still included? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 把[订单、归因记录和退货时间]按原订单串起，重算受影响的佣金和未结余额。重点检查“有效成交额”。退回金额是否还在基数里？列出输入、单位或适用范围、推导和复核结果。把假设与实测值分开，缺的数据留空。

> Trace [attribution and returns] to original orders. Recalculate affected commissions and unsettled balances. Focus on “Eligible sales”. Is refunded revenue still included? Report inputs, units or scope, derivation and a check. Separate assumptions from observations and leave missing entries blank.

**高阶 · Advanced**

> 把[订单、归因记录和退货时间]按原订单串起，重算受影响的佣金和未结余额。请按“有效成交额”（扣除不计佣部分后可提成的金额）核验。退回金额是否还在基数里？先声明计算或判断成立的条件，正向推一次，再反向代回或用第二种方法核对。指出舍入、单位或边界如何影响结论。

> Trace [attribution and returns] to original orders. Recalculate affected commissions and unsettled balances. Audit “Eligible sales” using this definition — Sales qualifying for commission after adjustments. Is refunded revenue still included? State the assumptions, derive the result, then check by substitution or a second method. Assess sensitivity to rounding, units or boundaries where relevant.

**专业人士为什么这样写 · Why professionals ask this way**

已退金额可能仍在旧报表内。保留原始口径和中间量，复核时就能找到分歧发生在哪一步。<br>
Past reports may retain refunded amounts. Keeping the conventions and intermediate results makes discrepancies traceable.

[↑ 组内目录 · Group index](practice-21.md)

<a id="m124"></a>

## M124　到港后不同计费时钟 · Compare container fee clocks

原课 · Related lesson　[570　集装箱时间窗与费用核对 · Container time windows and charges](../prompts/570.md)

**先试一句 · Try this**

> 依据[给定合同和节点]分别列免费期起止、实际占用和待核日期，标出重复计入的天数。

> Use [supplied terms and dates] to separate free periods, actual use and unverified dates. Flag days counted twice.

### 免费期 · Free time

指定收费开始前的免计区间。<br>
Allowed period before a charge accrues.

图例 · Example　`Clock A ↔ Clock B`

![免费期 · Free time — Clock A ↔ Clock B](fig/M124.svg)

**初阶 · Beginner**

> 看[给定合同和节点]，用一句大白话解释“免费期”。每种费用从哪个事件计时？请指出我能自己核对的一处细节。

> Explain “Free time” in plain language using [supplied terms and dates]. Which event starts each clock? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 依据[给定合同和节点]分别列免费期起止、实际占用和待核日期，标出重复计入的天数。重点检查“免费期”。每种费用从哪个事件计时？并排列出两种情况，标明共同条件、关键差别和出处。

> Use [supplied terms and dates] to separate free periods, actual use and unverified dates. Flag days counted twice. Focus on “Free time”. Which event starts each clock? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 依据[给定合同和节点]分别列免费期起止、实际占用和待核日期，标出重复计入的天数。请按“免费期”（指定收费开始前的免计区间）核验。每种费用从哪个事件计时？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Use [supplied terms and dates] to separate free periods, actual use and unverified dates. Flag days counted twice. Audit “Free time” using this definition — Allowed period before a charge accrues. Which event starts each clock? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

不同费用可能从不同事件开始。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Separate charges can have different start events. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-21.md)
