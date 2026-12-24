<a id="start"></a>

# 36　采购、仓储与供应链 · Procurement, warehousing & logistics　/　工作室 · Studio

[全部工作室 · All studios](STUDIOS.md)　/　[原分区 · Original](36.md)　/　[13 项练习 · Labs](#tasks)　/　[研究 · Research](#reading)　/　[评分 · Review](STUDIOS.md#review)

**在途库存 · Inventory**　遮住图底的结论，先写下 A、B 分别支持什么判断。
Cover the conclusion. What can you infer from A and B separately?

![在途库存 · Inventory — 100 件 · 100 units · A 在库 60 · 60 on hand · B 在途 40 · 40 in transit · 在途数量不能直接充当可发数量。 · Transit stock is not immediately available.](figures/studio-36.png)

<a id="courses"></a>

## 两份资料怎样一起用 · Reading two teaching resources together

**麻省理工学院 MITx · MITx**　[供应链微硕士课程体系 · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)

将分析、基本原理、供应链设计与动态变化组织为连续课程。
The sequence connects analytics, fundamentals, supply chain design and dynamics.

**麻省理工学院 · MIT**　[制造过程控制大纲 · Control of manufacturing processes](https://ocw.mit.edu/courses/2-830j-control-of-manufacturing-processes-sma-6303-spring-2008/pages/syllabus/)

把统计质量控制与制造过程分析放在同一课程内。
Study statistical quality control alongside manufacturing process analysis.

**课程分析 · Analysis**

供应链看货物流动，过程控制看异常如何分布。给延迟件加回批次顺序，区分单次漏发与连续晚到。
Logistics follows goods. Process control follows variation. Restore batch order to distinguish a missed shipment from recurring delay.

**课堂评议 · Critique**

把一个供货日期向后移动，追踪它怎样影响库存和客户承诺。哪项成本只是被转移给了另一方？
Move one supply date back and trace stock and promises. Which cost has merely shifted to someone else?

**两轮提交 · Two submissions**

1. 给出可追溯到订单行的对照表。
   Return a comparison traceable to order lines.
2. 模拟一次部分交付，核对数量、费用归属与后续动作。
   Model partial delivery and reconcile quantities, cost ownership and follow-up.

本页的变式、数据和评议由本项目设计。图示用于理解术语，练习可以另换场景。研究只提供方法参考。
The variants, data and critiques are original teaching examples. Diagrams illustrate concepts and may use a different scene. Readings inform the method.

<a id="tasks"></a>

## 选一项练习 · Choose a lab

| ID | 任务 · Task | 只改一件事 · Change one condition |
| --- | --- | --- |
| 36.01 | [采购规格与询价单 · Specifications and RFQs](#t36-01) | 两家供应商单位不同 · Vendors use different units |
| 36.02 | [供应商筛选与尽调清单 · Supplier due diligence](#t36-02) | 证件有效期将届满 · Expiring document |
| 36.03 | [比价与到岸成本 · Landed cost comparison](#t36-03) | 运费未计入报价 · Freight omitted |
| 36.04 | [采购订单与交期跟踪 · Purchase orders and lead times](#t36-04) | 部分发货 · Partial shipment |
| 36.05 | [需求预测与补货计划 · Demand and replenishment plans](#t36-05) | 交期波动加大 · More variable lead time |
| 36.06 | [库存分类与周转分析 · Inventory segmentation and turnover](#t36-06) | 低价物料无法替代 · Irreplaceable low-cost item |
| 36.07 | [盘点与差异追查 · Inventory reconciliation](#t36-07) | 账实相差一箱 · One carton discrepancy |
| 36.08 | [仓库货位与拣货路径 · Slotting and pick routes](#t36-08) | 常用通道临时不可走 · Aisle unavailable |
| 36.09 | [包装装载与运费测算 · Packing and freight estimates](#t36-09) | 体积未满但重量已满 · Weight limit first |
| 36.10 | [配送排程与异常处理 · Dispatch and exceptions](#t36-10) | 实际签收晚一天 · One-day receipt delay |
| 36.11 | [供应中断与备选来源 · Continuity and alternate suppliers](#t36-11) | 两家共用上游 · Common upstream supplier |
| 36.12 | [外贸跟单与货运文件 · Trade and shipping documents](#t36-12) | 单据版本不一致 · Document versions differ |
| 36.13 | [供应商绩效与改进 · Supplier performance](#t36-13) | 同一缺陷复发 · Defect recurs |

<a id="reading"></a>

## 研究怎样改变练习 · Research into practice

先选一篇，写下你愿意借用的一种方法和不能套用的一个结论。把这两句附在高阶提示词后。
Choose a reading. Append one method you can borrow and one inference you would withhold to the advanced prompt.

- [R36 库存动态 · Inventory dynamics](STUDIO-RESEARCH.md#r36)　ISOMORPH 将需求、在途货物、积压与补货放入模拟网络。 **课堂应用与边界**　为相同需求改变到货时点。模型轨迹不代表供应商实际承诺。
  - ISOMORPH connects demand, shipments, backlogs and replenishment in a simulated network. **Application and limits**　Shift arrival timing under fixed demand. Simulated paths cannot guarantee supplier delivery.
- [R67 新鲜度信息 · Freshness information](STUDIO-RESEARCH.md#r67)　农食供应链分析模型同时考虑新鲜度信息不对称与数字追溯投入。 **课堂应用与边界**　区分有记录和记录真实。模型结论依赖假设，无法认证具体批次。
  - An analytical model considers asymmetric freshness information and investment in digital traceability. **Application and limits**　Distinguish logging from truth. A model cannot certify an individual lot.

---

<a id="t36-01"></a>

## 36.01　采购规格与询价单 · Specifications and RFQs

[本章目录 · Tasks](#tasks)　/　[原课中文](36.md#zh-36-01) · [Original EN](36.md#en-36-01)　/　[课程对读 · Courses](#courses)

**技术规格书 · Technical specification**　写明材料尺寸公差与验收标准的文件。 A document stating materials, dimensions, tolerances and acceptance criteria.

![技术规格书 · Technical specification — 写明材料尺寸公差与验收标准的文件。 A document stating materials, dimensions, tolerances and acceptance criteria.](figures/36-01.png)

**课程方法 · Course lens**　[麻省理工学院 MITx · MITx — 供应链微硕士课程体系 · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)

将分析、基本原理、供应链设计与动态变化组织为连续课程。 本题用“技术规格书”检查同单位的规格差异。
The sequence connects analytics, fundamentals, supply chain design and dynamics. For this exercise, use Technical specification to examine specification gap in shared units.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把图纸公差和检测方式写进询价附件 | 两家供应商单位不同 | 同单位的规格差异 |
| Attach drawing tolerances and test methods to the RFQ | Vendors use different units | specification gap in shared units |

**初阶 · Beginner**

> 我在做「采购规格与询价单」。用一个虚构小例子教我什么是“技术规格书”。把图纸公差和检测方式写进询价附件。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Specifications and RFQs. Teach me “Technical specification” with a small fictional example. Attach drawing tolerances and test methods to the RFQ. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「采购规格与询价单」的技术规格书。A 版先这样做。把图纸公差和检测方式写进询价附件。B 版只改这个条件——两家供应商单位不同。把变化与不变量分列。提交同单位的规格差异。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Technical specification in Specifications and RFQs. Version A — Attach drawing tolerances and test methods to the RFQ. Change only this condition in B — Vendors use different units. Compare what changes and what holds. Document specification gap in shared units. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以供应链专员的视角评审「采购规格与询价单」。材料为[物料编号、单位、数量、交期与条款]。本题要检查技术规格书。把图纸公差和检测方式写进询价附件。先记录原判断，再引入情境“两家供应商单位不同”。模拟一次部分交付，核对数量、费用归属与后续动作。给出可追溯到订单行的对照表。重点复核同单位的规格差异。解释取舍时考虑这一点——口头约定尺寸会让来料无法判定合格。未实测的部分写成待验证假设。

> Review Specifications and RFQs in the role of the supply planner using fictional or redacted material. Use [Item codes, units, quantities, lead times and terms]. Focus on Technical specification. Attach drawing tolerances and test methods to the RFQ. Record the initial decision before the change “Vendors use different units”. Model partial delivery and reconcile quantities, cost ownership and follow-up. Return a comparison traceable to order lines. Verify specification gap in shared units. Justify your decision in light of this observation — Verbal size agreements make incoming parts hard to judge as conforming. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

口头约定尺寸会让来料无法判定合格。
Verbal size agreements make incoming parts hard to judge as conforming.

**方法借鉴 · Method transfer**　[R67 新鲜度信息 · Freshness information](STUDIO-RESEARCH.md#r67)　/　[研究原文 · Source](https://www.mdpi.com/2071-1050/18/4/2066)

区分有记录和记录真实。模型结论依赖假设，无法认证具体批次。 哪一点也适用于“两家供应商单位不同”的情境？
Distinguish logging from truth. A model cannot certify an individual lot. Which part transfers to the variation “Vendors use different units”?


---

<a id="t36-02"></a>

## 36.02　供应商筛选与尽调清单 · Supplier due diligence

[本章目录 · Tasks](#tasks)　/　[原课中文](36.md#zh-36-02) · [Original EN](36.md#en-36-02)　/　[课程对读 · Courses](#courses)

**资质核查 · Qualification check**　确认供应商证照保险与质量体系有效。 Verify that supplier licenses, insurance and quality systems are current.

![资质核查 · Qualification check — 确认供应商证照保险与质量体系有效。 Verify that supplier licenses, insurance and quality systems are current.](figures/36-02.png)

**课程方法 · Course lens**　[麻省理工学院 MITx · MITx — 供应链微硕士课程体系 · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)

将分析、基本原理、供应链设计与动态变化组织为连续课程。 本题用“资质核查”检查证件与交期的覆盖关系。
The sequence connects analytics, fundamentals, supply chain design and dynamics. For this exercise, use Qualification check to examine validity across delivery dates.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 按采购要求核对证照有效期和适用范围，隐去个人资料 | 证件有效期将届满 | 证件与交期的覆盖关系 |
| Check expiry and scope against purchasing requirements and redact personal details | Expiring document | validity across delivery dates |

**初阶 · Beginner**

> 我在做「供应商筛选与尽调清单」。用一个虚构小例子教我什么是“资质核查”。按采购要求核对证照有效期和适用范围，隐去个人资料。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Supplier due diligence. Teach me “Qualification check” with a small fictional example. Check expiry and scope against purchasing requirements and redact personal details. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「供应商筛选与尽调清单」的资质核查。A 版先这样做。按采购要求核对证照有效期和适用范围，隐去个人资料。B 版只改这个条件——证件有效期将届满。把变化与不变量分列。提交证件与交期的覆盖关系。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Qualification check in Supplier due diligence. Version A — Check expiry and scope against purchasing requirements and redact personal details. Change only this condition in B — Expiring document. Compare what changes and what holds. Document validity across delivery dates. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以供应链专员的视角评审「供应商筛选与尽调清单」。材料为[物料编号、单位、数量、交期与条款]。本题要检查资质核查。按采购要求核对证照有效期和适用范围，隐去个人资料。先记录原判断，再引入情境“证件有效期将届满”。模拟一次部分交付，核对数量、费用归属与后续动作。给出可追溯到订单行的对照表。重点复核证件与交期的覆盖关系。解释取舍时考虑这一点——过期资质在索赔时可能不被认可。未实测的部分写成待验证假设。

> Review Supplier due diligence in the role of the supply planner using fictional or redacted material. Use [Item codes, units, quantities, lead times and terms]. Focus on Qualification check. Check expiry and scope against purchasing requirements and redact personal details. Record the initial decision before the change “Expiring document”. Model partial delivery and reconcile quantities, cost ownership and follow-up. Return a comparison traceable to order lines. Verify validity across delivery dates. Justify your decision in light of this observation — Expired credentials may not be accepted during a claim. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

过期资质在索赔时可能不被认可。
Expired credentials may not be accepted during a claim.

**方法借鉴 · Method transfer**　[R67 新鲜度信息 · Freshness information](STUDIO-RESEARCH.md#r67)　/　[研究原文 · Source](https://www.mdpi.com/2071-1050/18/4/2066)

区分有记录和记录真实。模型结论依赖假设，无法认证具体批次。 哪一点也适用于“证件有效期将届满”的情境？
Distinguish logging from truth. A model cannot certify an individual lot. Which part transfers to the variation “Expiring document”?


---

<a id="t36-03"></a>

## 36.03　比价与到岸成本 · Landed cost comparison

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C787　进口选品与到岸成本核算 · Import landed costs](prompts/cases-19.md#c787)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-19.md#c787)

> 统一[进口报价]的币种、交付口径和费用分摊，未知税费留空。
>
> Normalize [quotes] by currency, delivery terms and allocation. Leave unknown duties blank.

[本章目录 · Tasks](#tasks)　/　[原课中文](36.md#zh-36-03) · [Original EN](36.md#en-36-03)　/　[课程对读 · Courses](#courses)

**到岸成本 · Landed cost**　含运费关税税费的总取得成本。 Total acquisition cost including freight, duties and taxes.

![到岸成本 · Landed cost — 含运费关税税费的总取得成本。 Total acquisition cost including freight, duties and taxes.](figures/36-03.png)

**课程方法 · Course lens**　[麻省理工学院 MITx · MITx — 供应链微硕士课程体系 · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)

将分析、基本原理、供应链设计与动态变化组织为连续课程。 本题用“到岸成本”检查计入运输后的总额。
The sequence connects analytics, fundamentals, supply chain design and dynamics. For this exercise, use Landed cost to examine total including freight.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把海运费关税港杂费加进单价再比较 | 运费未计入报价 | 计入运输后的总额 |
| Add ocean freight, duties and port charges before comparing unit prices | Freight omitted | total including freight |

**初阶 · Beginner**

> 我在做「比价与到岸成本」。用一个虚构小例子教我什么是“到岸成本”。把海运费关税港杂费加进单价再比较。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Landed cost comparison. Teach me “Landed cost” with a small fictional example. Add ocean freight, duties and port charges before comparing unit prices. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「比价与到岸成本」的到岸成本。A 版先这样做。把海运费关税港杂费加进单价再比较。B 版只改这个条件——运费未计入报价。把变化与不变量分列。提交计入运输后的总额。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Landed cost in Landed cost comparison. Version A — Add ocean freight, duties and port charges before comparing unit prices. Change only this condition in B — Freight omitted. Compare what changes and what holds. Document total including freight. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以供应链专员的视角评审「比价与到岸成本」。材料为[物料编号、单位、数量、交期与条款]。本题要检查到岸成本。把海运费关税港杂费加进单价再比较。先记录原判断，再引入情境“运费未计入报价”。模拟一次部分交付，核对数量、费用归属与后续动作。给出可追溯到订单行的对照表。重点复核计入运输后的总额。解释取舍时考虑这一点——只看出厂价会低估真实成本。未实测的部分写成待验证假设。

> Review Landed cost comparison in the role of the supply planner using fictional or redacted material. Use [Item codes, units, quantities, lead times and terms]. Focus on Landed cost. Add ocean freight, duties and port charges before comparing unit prices. Record the initial decision before the change “Freight omitted”. Model partial delivery and reconcile quantities, cost ownership and follow-up. Return a comparison traceable to order lines. Verify total including freight. Justify your decision in light of this observation — Comparing ex-works prices alone underestimates true cost. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只看出厂价会低估真实成本。
Comparing ex-works prices alone underestimates true cost.

**方法借鉴 · Method transfer**　[R67 新鲜度信息 · Freshness information](STUDIO-RESEARCH.md#r67)　/　[研究原文 · Source](https://www.mdpi.com/2071-1050/18/4/2066)

区分有记录和记录真实。模型结论依赖假设，无法认证具体批次。 哪一点也适用于“运费未计入报价”的情境？
Distinguish logging from truth. A model cannot certify an individual lot. Which part transfers to the variation “Freight omitted”?


---

<a id="t36-04"></a>

## 36.04　采购订单与交期跟踪 · Purchase orders and lead times

[本章目录 · Tasks](#tasks)　/　[原课中文](36.md#zh-36-04) · [Original EN](36.md#en-36-04)　/　[课程对读 · Courses](#courses)

**交货承诺 · Delivery commitment**　双方约定的交付日期、地点与判定节点。 The agreed delivery date, place and event that counts as delivery.

![交货承诺 · Delivery commitment — 双方约定的交付日期、地点与判定节点。 The agreed delivery date, place and event that counts as delivery.](figures/36-04.png)

**课程方法 · Course lens**　[麻省理工学院 MITx · MITx — 供应链微硕士课程体系 · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)

将分析、基本原理、供应链设计与动态变化组织为连续课程。 本题用“交货承诺”检查未交数量与下次日期。
The sequence connects analytics, fundamentals, supply chain design and dynamics. For this exercise, use Delivery commitment to examine outstanding quantity and date.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 对照承诺到货日和预计到货日，标记超期项 | 部分发货 | 未交数量与下次日期 |
| Flag projected arrivals later than the promised arrival date | Partial shipment | outstanding quantity and date |

**初阶 · Beginner**

> 我在做「采购订单与交期跟踪」。用一个虚构小例子教我什么是“交货承诺”。对照承诺到货日和预计到货日，标记超期项。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Purchase orders and lead times. Teach me “Delivery commitment” with a small fictional example. Flag projected arrivals later than the promised arrival date. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「采购订单与交期跟踪」的交货承诺。A 版先这样做。对照承诺到货日和预计到货日，标记超期项。B 版只改这个条件——部分发货。把变化与不变量分列。提交未交数量与下次日期。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Delivery commitment in Purchase orders and lead times. Version A — Flag projected arrivals later than the promised arrival date. Change only this condition in B — Partial shipment. Compare what changes and what holds. Document outstanding quantity and date. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以供应链专员的视角评审「采购订单与交期跟踪」。材料为[物料编号、单位、数量、交期与条款]。本题要检查交货承诺。对照承诺到货日和预计到货日，标记超期项。先记录原判断，再引入情境“部分发货”。模拟一次部分交付，核对数量、费用归属与后续动作。给出可追溯到订单行的对照表。重点复核未交数量与下次日期。解释取舍时考虑这一点——口头交期没有凭证难追责。未实测的部分写成待验证假设。

> Review Purchase orders and lead times in the role of the supply planner using fictional or redacted material. Use [Item codes, units, quantities, lead times and terms]. Focus on Delivery commitment. Flag projected arrivals later than the promised arrival date. Record the initial decision before the change “Partial shipment”. Model partial delivery and reconcile quantities, cost ownership and follow-up. Return a comparison traceable to order lines. Verify outstanding quantity and date. Justify your decision in light of this observation — An unwritten delivery promise is hard to enforce. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

口头交期没有凭证难追责。
An unwritten delivery promise is hard to enforce.

**方法借鉴 · Method transfer**　[R67 新鲜度信息 · Freshness information](STUDIO-RESEARCH.md#r67)　/　[研究原文 · Source](https://www.mdpi.com/2071-1050/18/4/2066)

区分有记录和记录真实。模型结论依赖假设，无法认证具体批次。 哪一点也适用于“部分发货”的情境？
Distinguish logging from truth. A model cannot certify an individual lot. Which part transfers to the variation “Partial shipment”?


---

<a id="t36-05"></a>

## 36.05　需求预测与补货计划 · Demand and replenishment plans

**[加练 M119　最小起订量与整箱补货 · Round replenishment to order constraints · Practice](fieldbook/practice-21.md#m119)**

> 把[净需求、箱规、起订量和保质期]分成理论需求与可下单数量。逐步标出每次取整多出的库存，比较合单和延期。

> Convert [net demand, case size, minimum order and shelf life] to feasible orders. Track rounding surplus and compare pooling with delay.

[本章目录 · Tasks](#tasks)　/　[原课中文](36.md#zh-36-05) · [Original EN](36.md#en-36-05)　/　[课程对读 · Courses](#courses)

**安全库存 · Safety stock**　为吸收波动而额外持有的缓冲量。 Extra buffer held to absorb demand or lead-time variation.

![安全库存 · Safety stock — 为吸收波动而额外持有的缓冲量。 Extra buffer held to absorb demand or lead-time variation.](figures/36-05.png)

**课程方法 · Course lens**　[麻省理工学院 MITx · MITx — 供应链微硕士课程体系 · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)

将分析、基本原理、供应链设计与动态变化组织为连续课程。 本题用“安全库存”检查交期分布与缺货假设。
The sequence connects analytics, fundamentals, supply chain design and dynamics. For this exercise, use Safety stock to examine lead time spread and shortage assumptions.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 分开标出交期内预计消耗和应对波动的额外缓冲 | 交期波动加大 | 交期分布与缺货假设 |
| Separate expected demand during lead time from the extra buffer for variability | More variable lead time | lead time spread and shortage assumptions |

**初阶 · Beginner**

> 我在做「需求预测与补货计划」。用一个虚构小例子教我什么是“安全库存”。分开标出交期内预计消耗和应对波动的额外缓冲。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Demand and replenishment plans. Teach me “Safety stock” with a small fictional example. Separate expected demand during lead time from the extra buffer for variability. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「需求预测与补货计划」的安全库存。A 版先这样做。分开标出交期内预计消耗和应对波动的额外缓冲。B 版只改这个条件——交期波动加大。把变化与不变量分列。提交交期分布与缺货假设。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Safety stock in Demand and replenishment plans. Version A — Separate expected demand during lead time from the extra buffer for variability. Change only this condition in B — More variable lead time. Compare what changes and what holds. Document lead time spread and shortage assumptions. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以供应链专员的视角评审「需求预测与补货计划」。材料为[物料编号、单位、数量、交期与条款]。本题要检查安全库存。分开标出交期内预计消耗和应对波动的额外缓冲。先记录原判断，再引入情境“交期波动加大”。模拟一次部分交付，核对数量、费用归属与后续动作。给出可追溯到订单行的对照表。重点复核交期分布与缺货假设。解释取舍时考虑这一点——零库存会在断供当天停线。未实测的部分写成待验证假设。

> Review Demand and replenishment plans in the role of the supply planner using fictional or redacted material. Use [Item codes, units, quantities, lead times and terms]. Focus on Safety stock. Separate expected demand during lead time from the extra buffer for variability. Record the initial decision before the change “More variable lead time”. Model partial delivery and reconcile quantities, cost ownership and follow-up. Return a comparison traceable to order lines. Verify lead time spread and shortage assumptions. Justify your decision in light of this observation — Zero inventory stops the line the day supply breaks. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

零库存会在断供当天停线。
Zero inventory stops the line the day supply breaks.

**方法借鉴 · Method transfer**　[R36 库存动态 · Inventory dynamics](STUDIO-RESEARCH.md#r36)　/　[研究原文 · Source](https://arxiv.org/abs/2605.12768)

为相同需求改变到货时点。模型轨迹不代表供应商实际承诺。 哪一点也适用于“交期波动加大”的情境？
Shift arrival timing under fixed demand. Simulated paths cannot guarantee supplier delivery. Which part transfers to the variation “More variable lead time”?


---

<a id="t36-06"></a>

## 36.06　库存分类与周转分析 · Inventory segmentation and turnover

[本章目录 · Tasks](#tasks)　/　[原课中文](36.md#zh-36-06) · [Original EN](36.md#en-36-06)　/　[课程对读 · Courses](#courses)

**ABC分类 · ABC classification**　按金额贡献把物料分成三档的管理法。 A method ranking items into three tiers by value contribution.

![ABC分类 · ABC classification — 按金额贡献把物料分成三档的管理法。 A method ranking items into three tiers by value contribution.](figures/36-06.png)

**课程方法 · Course lens**　[麻省理工学院 MITx · MITx — 供应链微硕士课程体系 · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)

将分析、基本原理、供应链设计与动态变化组织为连续课程。 本题用“ABC分类”检查不可替代物料的缺货影响。
The sequence connects analytics, fundamentals, supply chain design and dynamics. For this exercise, use ABC classification to examine impact of unavailable critical stock.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 按年耗用金额排序，按给定的累计贡献率界限分组 | 低价物料无法替代 | 不可替代物料的缺货影响 |
| Rank annual usage value and apply the supplied cumulative contribution thresholds | Irreplaceable low-cost item | impact of unavailable critical stock |

**初阶 · Beginner**

> 我在做「库存分类与周转分析」。用一个虚构小例子教我什么是“ABC分类”。按年耗用金额排序，按给定的累计贡献率界限分组。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Inventory segmentation and turnover. Teach me “ABC classification” with a small fictional example. Rank annual usage value and apply the supplied cumulative contribution thresholds. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「库存分类与周转分析」的ABC分类。A 版先这样做。按年耗用金额排序，按给定的累计贡献率界限分组。B 版只改这个条件——低价物料无法替代。把变化与不变量分列。提交不可替代物料的缺货影响。缺少材料时写明怎样核实。

> Use [my material and goal] to practise ABC classification in Inventory segmentation and turnover. Version A — Rank annual usage value and apply the supplied cumulative contribution thresholds. Change only this condition in B — Irreplaceable low-cost item. Compare what changes and what holds. Document impact of unavailable critical stock. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以供应链专员的视角评审「库存分类与周转分析」。材料为[物料编号、单位、数量、交期与条款]。本题要检查ABC分类。按年耗用金额排序，按给定的累计贡献率界限分组。先记录原判断，再引入情境“低价物料无法替代”。模拟一次部分交付，核对数量、费用归属与后续动作。给出可追溯到订单行的对照表。重点复核不可替代物料的缺货影响。解释取舍时考虑这一点——平均管理所有物料会漏掉高价值风险。未实测的部分写成待验证假设。

> Review Inventory segmentation and turnover in the role of the supply planner using fictional or redacted material. Use [Item codes, units, quantities, lead times and terms]. Focus on ABC classification. Rank annual usage value and apply the supplied cumulative contribution thresholds. Record the initial decision before the change “Irreplaceable low-cost item”. Model partial delivery and reconcile quantities, cost ownership and follow-up. Return a comparison traceable to order lines. Verify impact of unavailable critical stock. Justify your decision in light of this observation — Treating all items equally misses high-value risks. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

平均管理所有物料会漏掉高价值风险。
Treating all items equally misses high-value risks.

**方法借鉴 · Method transfer**　[R67 新鲜度信息 · Freshness information](STUDIO-RESEARCH.md#r67)　/　[研究原文 · Source](https://www.mdpi.com/2071-1050/18/4/2066)

区分有记录和记录真实。模型结论依赖假设，无法认证具体批次。 哪一点也适用于“低价物料无法替代”的情境？
Distinguish logging from truth. A model cannot certify an individual lot. Which part transfers to the variation “Irreplaceable low-cost item”?


---

<a id="t36-07"></a>

## 36.07　盘点与差异追查 · Inventory reconciliation

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C1232　小店扫码盘点与损耗工具 · Shop stocktake utility](prompts/cases-52.md#c1232)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-52.md#c1232)

> 将[扫码与账面数]比对，区分漏扫、重复扫码和待复盘点。
>
> Reconcile [scans and ledger] for omissions, duplicates and recounts.

[本章目录 · Tasks](#tasks)　/　[原课中文](36.md#zh-36-07) · [Original EN](36.md#en-36-07)　/　[课程对读 · Courses](#courses)

**账实差异 · Book-to-stock variance**　系统数量与实物数量的差额。 The gap between system quantity and physical count.

![账实差异 · Book-to-stock variance — 系统数量与实物数量的差额。 The gap between system quantity and physical count.](figures/36-07.png)

**课程方法 · Course lens**　[麻省理工学院 MITx · MITx — 供应链微硕士课程体系 · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)

将分析、基本原理、供应链设计与动态变化组织为连续课程。 本题用“账实差异”检查每箱件数与差异件数。
The sequence connects analytics, fundamentals, supply chain design and dynamics. For this exercise, use Book-to-stock variance to examine units per case and discrepancy.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 比较账面数和实盘数，对异常库位安排复点 | 账实相差一箱 | 每箱件数与差异件数 |
| Compare book and physical counts and schedule recounts for discrepancies | One carton discrepancy | units per case and discrepancy |

**初阶 · Beginner**

> 我在做「盘点与差异追查」。用一个虚构小例子教我什么是“账实差异”。比较账面数和实盘数，对异常库位安排复点。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Inventory reconciliation. Teach me “Book-to-stock variance” with a small fictional example. Compare book and physical counts and schedule recounts for discrepancies. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「盘点与差异追查」的账实差异。A 版先这样做。比较账面数和实盘数，对异常库位安排复点。B 版只改这个条件——账实相差一箱。把变化与不变量分列。提交每箱件数与差异件数。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Book-to-stock variance in Inventory reconciliation. Version A — Compare book and physical counts and schedule recounts for discrepancies. Change only this condition in B — One carton discrepancy. Compare what changes and what holds. Document units per case and discrepancy. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以供应链专员的视角评审「盘点与差异追查」。材料为[物料编号、单位、数量、交期与条款]。本题要检查账实差异。比较账面数和实盘数，对异常库位安排复点。先记录原判断，再引入情境“账实相差一箱”。模拟一次部分交付，核对数量、费用归属与后续动作。给出可追溯到订单行的对照表。重点复核每箱件数与差异件数。解释取舍时考虑这一点——不追原因会让损耗持续累积。未实测的部分写成待验证假设。

> Review Inventory reconciliation in the role of the supply planner using fictional or redacted material. Use [Item codes, units, quantities, lead times and terms]. Focus on Book-to-stock variance. Compare book and physical counts and schedule recounts for discrepancies. Record the initial decision before the change “One carton discrepancy”. Model partial delivery and reconcile quantities, cost ownership and follow-up. Return a comparison traceable to order lines. Verify units per case and discrepancy. Justify your decision in light of this observation — Ignoring causes lets shrinkage keep growing. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

不追原因会让损耗持续累积。
Ignoring causes lets shrinkage keep growing.

**方法借鉴 · Method transfer**　[R67 新鲜度信息 · Freshness information](STUDIO-RESEARCH.md#r67)　/　[研究原文 · Source](https://www.mdpi.com/2071-1050/18/4/2066)

区分有记录和记录真实。模型结论依赖假设，无法认证具体批次。 哪一点也适用于“账实相差一箱”的情境？
Distinguish logging from truth. A model cannot certify an individual lot. Which part transfers to the variation “One carton discrepancy”?


---

<a id="t36-08"></a>

## 36.08　仓库货位与拣货路径 · Slotting and pick routes

[本章目录 · Tasks](#tasks)　/　[原课中文](36.md#zh-36-08) · [Original EN](36.md#en-36-08)　/　[课程对读 · Courses](#courses)

**拣货路径 · Pick path**　一张拣货单上的货位访问顺序。 The sequence of bin visits for a picking list.

![拣货路径 · Pick path — 一张拣货单上的货位访问顺序。 The sequence of bin visits for a picking list.](figures/36-08.png)

**课程方法 · Course lens**　[麻省理工学院 MITx · MITx — 供应链微硕士课程体系 · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)

将分析、基本原理、供应链设计与动态变化组织为连续课程。 本题用“拣货路径”检查绕行增加的距离。
The sequence connects analytics, fundamentals, supply chain design and dynamics. For this exercise, use Pick path to examine extra picking distance.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把同一巷道内的库位排在相邻位置 | 常用通道临时不可走 | 绕行增加的距离 |
| Place adjacent locations in the same aisle together | Aisle unavailable | extra picking distance |

**初阶 · Beginner**

> 我在做「仓库货位与拣货路径」。用一个虚构小例子教我什么是“拣货路径”。把同一巷道内的库位排在相邻位置。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Slotting and pick routes. Teach me “Pick path” with a small fictional example. Place adjacent locations in the same aisle together. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「仓库货位与拣货路径」的拣货路径。A 版先这样做。把同一巷道内的库位排在相邻位置。B 版只改这个条件——常用通道临时不可走。把变化与不变量分列。提交绕行增加的距离。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Pick path in Slotting and pick routes. Version A — Place adjacent locations in the same aisle together. Change only this condition in B — Aisle unavailable. Compare what changes and what holds. Document extra picking distance. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以供应链专员的视角评审「仓库货位与拣货路径」。材料为[物料编号、单位、数量、交期与条款]。本题要检查拣货路径。把同一巷道内的库位排在相邻位置。先记录原判断，再引入情境“常用通道临时不可走”。模拟一次部分交付，核对数量、费用归属与后续动作。给出可追溯到订单行的对照表。重点复核绕行增加的距离。解释取舍时考虑这一点——来回折返会拖慢整批订单。未实测的部分写成待验证假设。

> Review Slotting and pick routes in the role of the supply planner using fictional or redacted material. Use [Item codes, units, quantities, lead times and terms]. Focus on Pick path. Place adjacent locations in the same aisle together. Record the initial decision before the change “Aisle unavailable”. Model partial delivery and reconcile quantities, cost ownership and follow-up. Return a comparison traceable to order lines. Verify extra picking distance. Justify your decision in light of this observation — Backtracking slows down the whole batch. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

来回折返会拖慢整批订单。
Backtracking slows down the whole batch.

**方法借鉴 · Method transfer**　[R67 新鲜度信息 · Freshness information](STUDIO-RESEARCH.md#r67)　/　[研究原文 · Source](https://www.mdpi.com/2071-1050/18/4/2066)

区分有记录和记录真实。模型结论依赖假设，无法认证具体批次。 哪一点也适用于“常用通道临时不可走”的情境？
Distinguish logging from truth. A model cannot certify an individual lot. Which part transfers to the variation “Aisle unavailable”?


---

<a id="t36-09"></a>

## 36.09　包装装载与运费测算 · Packing and freight estimates

**[加练 M120　拼箱计费重与拆包比较 · Compare dimensional shipping charges · Practice](fieldbook/practice-21.md#m120)**

> 按[承运规则和包裹尺寸]分别算每件实重、体积重、最低计费及进位。对照合箱和拆箱，标明先逐件还是先求和。

> Use [carrier rules and dimensions] to compare actual weight, volumetric weight, minima and rounding per parcel versus combined shipment.

[本章目录 · Tasks](#tasks)　/　[原课中文](36.md#zh-36-09) · [Original EN](36.md#en-36-09)　/　[课程对读 · Courses](#courses)

**装载率 · Load utilization**　实际占用体积占车厢容积的比例。 The share of truck volume actually used.

![装载率 · Load utilization — 实际占用体积占车厢容积的比例。 The share of truck volume actually used.](figures/36-09.png)

**课程方法 · Course lens**　[麻省理工学院 MITx · MITx — 供应链微硕士课程体系 · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)

将分析、基本原理、供应链设计与动态变化组织为连续课程。 本题用“装载率”检查先触及的装载限制。
The sequence connects analytics, fundamentals, supply chain design and dynamics. For this exercise, use Load utilization to examine first binding load constraint.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 比较给定货物体积与可用空间，另列重量限制待核 | 体积未满但重量已满 | 先触及的装载限制 |
| Compare cargo volume with usable space and flag weight limits for separate review | Weight limit first | first binding load constraint |

**初阶 · Beginner**

> 我在做「包装装载与运费测算」。用一个虚构小例子教我什么是“装载率”。比较给定货物体积与可用空间，另列重量限制待核。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Packing and freight estimates. Teach me “Load utilization” with a small fictional example. Compare cargo volume with usable space and flag weight limits for separate review. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「包装装载与运费测算」的装载率。A 版先这样做。比较给定货物体积与可用空间，另列重量限制待核。B 版只改这个条件——体积未满但重量已满。把变化与不变量分列。提交先触及的装载限制。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Load utilization in Packing and freight estimates. Version A — Compare cargo volume with usable space and flag weight limits for separate review. Change only this condition in B — Weight limit first. Compare what changes and what holds. Document first binding load constraint. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以供应链专员的视角评审「包装装载与运费测算」。材料为[物料编号、单位、数量、交期与条款]。本题要检查装载率。比较给定货物体积与可用空间，另列重量限制待核。先记录原判断，再引入情境“体积未满但重量已满”。模拟一次部分交付，核对数量、费用归属与后续动作。给出可追溯到订单行的对照表。重点复核先触及的装载限制。解释取舍时考虑这一点——半车发货会摊高每件运费。未实测的部分写成待验证假设。

> Review Packing and freight estimates in the role of the supply planner using fictional or redacted material. Use [Item codes, units, quantities, lead times and terms]. Focus on Load utilization. Compare cargo volume with usable space and flag weight limits for separate review. Record the initial decision before the change “Weight limit first”. Model partial delivery and reconcile quantities, cost ownership and follow-up. Return a comparison traceable to order lines. Verify first binding load constraint. Justify your decision in light of this observation — Shipping half-loaded trucks raises cost per unit. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

半车发货会摊高每件运费。
Shipping half-loaded trucks raises cost per unit.

**方法借鉴 · Method transfer**　[R36 库存动态 · Inventory dynamics](STUDIO-RESEARCH.md#r36)　/　[研究原文 · Source](https://arxiv.org/abs/2605.12768)

为相同需求改变到货时点。模型轨迹不代表供应商实际承诺。 哪一点也适用于“体积未满但重量已满”的情境？
Shift arrival timing under fixed demand. Simulated paths cannot guarantee supplier delivery. Which part transfers to the variation “Weight limit first”?


---

<a id="t36-10"></a>

## 36.10　配送排程与异常处理 · Dispatch and exceptions

[本章目录 · Tasks](#tasks)　/　[原课中文](36.md#zh-36-10) · [Original EN](36.md#en-36-10)　/　[课程对读 · Courses](#courses)

**时效承诺 · Service level**　对客户承诺的送达时间窗口。 The promised delivery window given to customers.

![时效承诺 · Service level — 对客户承诺的送达时间窗口。 The promised delivery window given to customers.](figures/36-10.png)

**课程方法 · Course lens**　[麻省理工学院 MITx · MITx — 供应链微硕士课程体系 · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)

将分析、基本原理、供应链设计与动态变化组织为连续课程。 本题用“时效承诺”检查承诺与签收时差。
The sequence connects analytics, fundamentals, supply chain design and dynamics. For this exercise, use Service level to examine promised versus actual receipt.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 核对承诺时段，把预计错过窗口的订单列为待处理 | 实际签收晚一天 | 承诺与签收时差 |
| Compare against the stated window and flag likely late orders | One-day receipt delay | promised versus actual receipt |

**初阶 · Beginner**

> 我在做「配送排程与异常处理」。用一个虚构小例子教我什么是“时效承诺”。核对承诺时段，把预计错过窗口的订单列为待处理。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Dispatch and exceptions. Teach me “Service level” with a small fictional example. Compare against the stated window and flag likely late orders. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「配送排程与异常处理」的时效承诺。A 版先这样做。核对承诺时段，把预计错过窗口的订单列为待处理。B 版只改这个条件——实际签收晚一天。把变化与不变量分列。提交承诺与签收时差。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Service level in Dispatch and exceptions. Version A — Compare against the stated window and flag likely late orders. Change only this condition in B — One-day receipt delay. Compare what changes and what holds. Document promised versus actual receipt. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以供应链专员的视角评审「配送排程与异常处理」。材料为[物料编号、单位、数量、交期与条款]。本题要检查时效承诺。核对承诺时段，把预计错过窗口的订单列为待处理。先记录原判断，再引入情境“实际签收晚一天”。模拟一次部分交付，核对数量、费用归属与后续动作。给出可追溯到订单行的对照表。重点复核承诺与签收时差。解释取舍时考虑这一点——超时才发现会错过补救窗口。未实测的部分写成待验证假设。

> Review Dispatch and exceptions in the role of the supply planner using fictional or redacted material. Use [Item codes, units, quantities, lead times and terms]. Focus on Service level. Compare against the stated window and flag likely late orders. Record the initial decision before the change “One-day receipt delay”. Model partial delivery and reconcile quantities, cost ownership and follow-up. Return a comparison traceable to order lines. Verify promised versus actual receipt. Justify your decision in light of this observation — Finding lateness too late closes the recovery window. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

超时才发现会错过补救窗口。
Finding lateness too late closes the recovery window.

**方法借鉴 · Method transfer**　[R36 库存动态 · Inventory dynamics](STUDIO-RESEARCH.md#r36)　/　[研究原文 · Source](https://arxiv.org/abs/2605.12768)

为相同需求改变到货时点。模型轨迹不代表供应商实际承诺。 哪一点也适用于“实际签收晚一天”的情境？
Shift arrival timing under fixed demand. Simulated paths cannot guarantee supplier delivery. Which part transfers to the variation “One-day receipt delay”?


---

<a id="t36-11"></a>

## 36.11　供应中断与备选来源 · Continuity and alternate suppliers

[本章目录 · Tasks](#tasks)　/　[原课中文](36.md#zh-36-11) · [Original EN](36.md#en-36-11)　/　[课程对读 · Courses](#courses)

**双源策略 · Dual sourcing**　同时保留两家合格供应商的安排。 Keeping two qualified suppliers active at once.

![双源策略 · Dual sourcing — 同时保留两家合格供应商的安排。 Keeping two qualified suppliers active at once.](figures/36-11.png)

**课程方法 · Course lens**　[麻省理工学院 MITx · MITx — 供应链微硕士课程体系 · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)

将分析、基本原理、供应链设计与动态变化组织为连续课程。 本题用“双源策略”检查两家共有的上游环节。
The sequence connects analytics, fundamentals, supply chain design and dynamics. For this exercise, use Dual sourcing to examine shared upstream dependency.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 为主料指定一家备用供应商并做小批量试产 | 两家共用上游 | 两家共有的上游环节 |
| Name a backup supplier for key material and run a small trial | Common upstream supplier | shared upstream dependency |

**初阶 · Beginner**

> 我在做「供应中断与备选来源」。用一个虚构小例子教我什么是“双源策略”。为主料指定一家备用供应商并做小批量试产。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Continuity and alternate suppliers. Teach me “Dual sourcing” with a small fictional example. Name a backup supplier for key material and run a small trial. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「供应中断与备选来源」的双源策略。A 版先这样做。为主料指定一家备用供应商并做小批量试产。B 版只改这个条件——两家共用上游。把变化与不变量分列。提交两家共有的上游环节。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Dual sourcing in Continuity and alternate suppliers. Version A — Name a backup supplier for key material and run a small trial. Change only this condition in B — Common upstream supplier. Compare what changes and what holds. Document shared upstream dependency. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以供应链专员的视角评审「供应中断与备选来源」。材料为[物料编号、单位、数量、交期与条款]。本题要检查双源策略。为主料指定一家备用供应商并做小批量试产。先记录原判断，再引入情境“两家共用上游”。模拟一次部分交付，核对数量、费用归属与后续动作。给出可追溯到订单行的对照表。重点复核两家共有的上游环节。解释取舍时考虑这一点——单一来源断供会让产线全停。未实测的部分写成待验证假设。

> Review Continuity and alternate suppliers in the role of the supply planner using fictional or redacted material. Use [Item codes, units, quantities, lead times and terms]. Focus on Dual sourcing. Name a backup supplier for key material and run a small trial. Record the initial decision before the change “Common upstream supplier”. Model partial delivery and reconcile quantities, cost ownership and follow-up. Return a comparison traceable to order lines. Verify shared upstream dependency. Justify your decision in light of this observation — Single sourcing halts production when supply breaks. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

单一来源断供会让产线全停。
Single sourcing halts production when supply breaks.

**方法借鉴 · Method transfer**　[R36 库存动态 · Inventory dynamics](STUDIO-RESEARCH.md#r36)　/　[研究原文 · Source](https://arxiv.org/abs/2605.12768)

为相同需求改变到货时点。模型轨迹不代表供应商实际承诺。 哪一点也适用于“两家共用上游”的情境？
Shift arrival timing under fixed demand. Simulated paths cannot guarantee supplier delivery. Which part transfers to the variation “Common upstream supplier”?


---

<a id="t36-12"></a>

## 36.12　外贸跟单与货运文件 · Trade and shipping documents

[本章目录 · Tasks](#tasks)　/　[原课中文](36.md#zh-36-12) · [Original EN](36.md#en-36-12)　/　[课程对读 · Courses](#courses)

**报关单据 · Customs documents**　用于申报进出口的法定文件组。 The legal document set filed for import or export.

![报关单据 · Customs documents — 用于申报进出口的法定文件组。 The legal document set filed for import or export.](figures/36-12.png)

**课程方法 · Course lens**　[麻省理工学院 MITx · MITx — 供应链微硕士课程体系 · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)

将分析、基本原理、供应链设计与动态变化组织为连续课程。 本题用“报关单据”检查单据版本和冲突字段。
The sequence connects analytics, fundamentals, supply chain design and dynamics. For this exercise, use Customs documents to examine document versions and inconsistent fields.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 按相同单位分别核对发票、箱单和提单中可比的字段 | 单据版本不一致 | 单据版本和冲突字段 |
| Compare equivalent invoice, packing list and shipping fields in the same units | Document versions differ | document versions and inconsistent fields |

**初阶 · Beginner**

> 我在做「外贸跟单与货运文件」。用一个虚构小例子教我什么是“报关单据”。按相同单位分别核对发票、箱单和提单中可比的字段。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Trade and shipping documents. Teach me “Customs documents” with a small fictional example. Compare equivalent invoice, packing list and shipping fields in the same units. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「外贸跟单与货运文件」的报关单据。A 版先这样做。按相同单位分别核对发票、箱单和提单中可比的字段。B 版只改这个条件——单据版本不一致。把变化与不变量分列。提交单据版本和冲突字段。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Customs documents in Trade and shipping documents. Version A — Compare equivalent invoice, packing list and shipping fields in the same units. Change only this condition in B — Document versions differ. Compare what changes and what holds. Document document versions and inconsistent fields. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以供应链专员的视角评审「外贸跟单与货运文件」。材料为[物料编号、单位、数量、交期与条款]。本题要检查报关单据。按相同单位分别核对发票、箱单和提单中可比的字段。先记录原判断，再引入情境“单据版本不一致”。模拟一次部分交付，核对数量、费用归属与后续动作。给出可追溯到订单行的对照表。重点复核单据版本和冲突字段。解释取舍时考虑这一点——单证不一致会被海关扣货。未实测的部分写成待验证假设。

> Review Trade and shipping documents in the role of the supply planner using fictional or redacted material. Use [Item codes, units, quantities, lead times and terms]. Focus on Customs documents. Compare equivalent invoice, packing list and shipping fields in the same units. Record the initial decision before the change “Document versions differ”. Model partial delivery and reconcile quantities, cost ownership and follow-up. Return a comparison traceable to order lines. Verify document versions and inconsistent fields. Justify your decision in light of this observation — Mismatched documents can hold cargo at customs. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

单证不一致会被海关扣货。
Mismatched documents can hold cargo at customs.

**方法借鉴 · Method transfer**　[R67 新鲜度信息 · Freshness information](STUDIO-RESEARCH.md#r67)　/　[研究原文 · Source](https://www.mdpi.com/2071-1050/18/4/2066)

区分有记录和记录真实。模型结论依赖假设，无法认证具体批次。 哪一点也适用于“单据版本不一致”的情境？
Distinguish logging from truth. A model cannot certify an individual lot. Which part transfers to the variation “Document versions differ”?


---

<a id="t36-13"></a>

## 36.13　供应商绩效与改进 · Supplier performance

[本章目录 · Tasks](#tasks)　/　[原课中文](36.md#zh-36-13) · [Original EN](36.md#en-36-13)　/　[课程对读 · Courses](#courses)

**纠正措施 · Corrective action**　针对已发生问题制定的防再发方案。 A plan to prevent recurrence after a failure.

![纠正措施 · Corrective action — 针对已发生问题制定的防再发方案。 A plan to prevent recurrence after a failure.](figures/36-13.png)

**课程方法 · Course lens**　[麻省理工学院 MITx · MITx — 供应链微硕士课程体系 · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)

将分析、基本原理、供应链设计与动态变化组织为连续课程。 本题用“纠正措施”检查复发位置与上次纠正记录。
The sequence connects analytics, fundamentals, supply chain design and dynamics. For this exercise, use Corrective action to examine recurrence and prior correction.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 要求供应商提交根因分析和验证记录 | 同一缺陷复发 | 复发位置与上次纠正记录 |
| Ask the supplier for root-cause analysis and verification records | Defect recurs | recurrence and prior correction |

**初阶 · Beginner**

> 我在做「供应商绩效与改进」。用一个虚构小例子教我什么是“纠正措施”。要求供应商提交根因分析和验证记录。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Supplier performance. Teach me “Corrective action” with a small fictional example. Ask the supplier for root-cause analysis and verification records. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「供应商绩效与改进」的纠正措施。A 版先这样做。要求供应商提交根因分析和验证记录。B 版只改这个条件——同一缺陷复发。把变化与不变量分列。提交复发位置与上次纠正记录。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Corrective action in Supplier performance. Version A — Ask the supplier for root-cause analysis and verification records. Change only this condition in B — Defect recurs. Compare what changes and what holds. Document recurrence and prior correction. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以供应链专员的视角评审「供应商绩效与改进」。材料为[物料编号、单位、数量、交期与条款]。本题要检查纠正措施。要求供应商提交根因分析和验证记录。先记录原判断，再引入情境“同一缺陷复发”。模拟一次部分交付，核对数量、费用归属与后续动作。给出可追溯到订单行的对照表。重点复核复发位置与上次纠正记录。解释取舍时考虑这一点——只换一批货而不改流程会重犯。未实测的部分写成待验证假设。

> Review Supplier performance in the role of the supply planner using fictional or redacted material. Use [Item codes, units, quantities, lead times and terms]. Focus on Corrective action. Ask the supplier for root-cause analysis and verification records. Record the initial decision before the change “Defect recurs”. Model partial delivery and reconcile quantities, cost ownership and follow-up. Return a comparison traceable to order lines. Verify recurrence and prior correction. Justify your decision in light of this observation — Replacing one lot without fixing the process repeats the failure. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只换一批货而不改流程会重犯。
Replacing one lot without fixing the process repeats the failure.

**方法借鉴 · Method transfer**　[R67 新鲜度信息 · Freshness information](STUDIO-RESEARCH.md#r67)　/　[研究原文 · Source](https://www.mdpi.com/2071-1050/18/4/2066)

区分有记录和记录真实。模型结论依赖假设，无法认证具体批次。 哪一点也适用于“同一缺陷复发”的情境？
Distinguish logging from truth. A model cannot certify an individual lot. Which part transfers to the variation “Defect recurs”?

[回到本章 · Top](#start)　/　[全部工作室 · All studios](STUDIOS.md)　/　[**37　网站、应用与交互设计 · Web, app & UX design**](studio-37.md)
