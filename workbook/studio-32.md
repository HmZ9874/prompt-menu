<a id="start"></a>

# 32　电商与跨境零售 · E-commerce & cross-border retail　/　工作室 · Studio

[全部工作室 · All studios](STUDIOS.md)　/　[原分区 · Original](32.md)　/　[15 项练习 · Labs](#tasks)　/　[研究 · Research](#reading)　/　[评分 · Review](STUDIOS.md#review)

**商品转化 · Shopping**　遮住图底的结论，先写下 A、B 分别支持什么判断。
Cover the conclusion. What can you infer from A and B separately?

![商品转化 · Shopping — 10 单 · 10 orders · A 退回 2 单 · 2 returned · B 退回 4 单 · 4 returned · 对齐退货观察窗再比较留存订单。 · Match return windows before comparing kept orders.](figures/studio-32.png)

<a id="courses"></a>

## 两份资料怎样一起用 · Reading two teaching resources together

**哈佛商学院在线课程 · Harvard Business School Online**　[数字营销战略 · Digital marketing strategy](https://online.hbs.edu/courses/digital-marketing-strategy)

把目标、受众、价值主张和衡量指标放在同一决策中。
Connect objectives, audiences, value propositions and measures.

**麻省理工学院 MITx · MITx**　[供应链微硕士课程体系 · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)

将分析、基本原理、供应链设计与动态变化组织为连续课程。
The sequence connects analytics, fundamentals, supply chain design and dynamics.

**课程分析 · Analysis**

数字营销决定顾客看见的承诺，供应链决定能否兑现。把每句时效承诺连到一个库存或运输状态。
Marketing states the promise. Logistics determines whether it can be kept. Link delivery claims to inventory or transport status.

**课堂评议 · Critique**

访问量不变但退款增加时，从下单、履约、售后三处寻找相互竞争的解释。哪个字段能区分它们？
With flat visits and more refunds, consider checkout, fulfilment and support explanations. Which field could distinguish them?

**两轮提交 · Two submissions**

1. 用一个商品或订单演示从输入到展示结果的关系。
   Use one product or order to show how the source data reaches the storefront.
2. 换一个规格或地区复查价格、单位和适用范围，缺失规则不猜。
   Change the variant or region and recheck costs, units and scope without guessing missing rules.

本页的变式、数据和评议由本项目设计。图示用于理解术语，练习可以另换场景。研究只提供方法参考。
The variants, data and critiques are original teaching examples. Diagrams illustrate concepts and may use a different scene. Readings inform the method.

<a id="tasks"></a>

## 选一项练习 · Choose a lab

| ID | 任务 · Task | 只改一件事 · Change one condition |
| --- | --- | --- |
| 32.01 | [选品与品类机会 · Product sourcing and categories](#t32-01) | 可售范围仅限一地 · One market only |
| 32.02 | [店铺结构与商品分类 · Storefront navigation](#t32-02) | 同一物品匹配两类 · Two possible categories |
| 32.03 | [多规格商品建档 · Variant catalogs](#t32-03) | 同款新增两种颜色 · Two colour variants |
| 32.04 | [商品上架与属性校验 · Listing checks](#t32-04) | 计量单位缺失 · Missing unit |
| 32.05 | [商品主图与详情页编排 · Product galleries and detail pages](#t32-05) | 点击升但下单降 · Clicks up, orders down |
| 32.06 | [跨境多语种商品页 · Localized listings](#t32-06) | 当地尺码体系不同 · Local sizing differs |
| 32.07 | [促销、满减与优惠核算 · Promotions and discount math](#t32-07) | 金额刚好差一元 · One unit below threshold |
| 32.08 | [购物车流失与结算优化 · Cart and checkout analysis](#t32-08) | 用户已在其他渠道购买 · Purchased elsewhere |
| 32.09 | [店铺利润与平台费用 · Store margins and fees](#t32-09) | 新增固定费用 · New flat fee |
| 32.10 | [订单履约与物流跟踪 · Order fulfillment and tracking](#t32-10) | 跨时区显示到货日 · Delivery date across zones |
| 32.11 | [退货原因与逆向物流 · Returns and reverse logistics](#t32-11) | 一笔订单有两种退因 · Two return reasons |
| 32.12 | [评价分析与商品改进 · Review mining](#t32-12) | 差评引用的是旧款 · Review refers to earlier model |
| 32.13 | [直播带货选品与排品 · Live shopping lineups](#t32-13) | 第一项商品售罄 · First item sold out |
| 32.14 | [独立站转化与复购 · Direct-to-consumer retention](#t32-14) | 节日拉长复购间隔 · Holiday delays repeat orders |
| 32.15 | [跨境单证与申报资料整理 · Cross-border paperwork](#t32-15) | 原始票据币种不同 · Mixed invoice currencies |

<a id="reading"></a>

## 研究怎样改变练习 · Research into practice

先选一篇，写下你愿意借用的一种方法和不能套用的一个结论。把这两句附在高阶提示词后。
Choose a reading. Append one method you can borrow and one inference you would withhold to the advanced prompt.

- [R32 购物需求遗漏 · Missing shopping constraints](STUDIO-RESEARCH.md#r32)　EComAgentBench 以商品和评论为依据构造 662 项任务，将需求分散在多个信息位置。 **课堂应用与边界**　列出每个条件来自哪里。基准商品资料不能验证实时库存与退换政策。
  - EComAgentBench grounds 662 tasks in products and reviews with requirements spread across information sources. **Application and limits**　Trace each requirement. Benchmark records cannot establish live stock or returns.
- [R67 新鲜度信息 · Freshness information](STUDIO-RESEARCH.md#r67)　农食供应链分析模型同时考虑新鲜度信息不对称与数字追溯投入。 **课堂应用与边界**　区分有记录和记录真实。模型结论依赖假设，无法认证具体批次。
  - An analytical model considers asymmetric freshness information and investment in digital traceability. **Application and limits**　Distinguish logging from truth. A model cannot certify an individual lot.
- [R62 评论与偏好 · Review histories](STUDIO-RESEARCH.md#r62)　研究用公开评论历史构建个体检索材料，探讨模型能否近似偏好。 **课堂应用与边界**　用虚构记录检查哪些偏好被漏掉。旧评价无法保证今天仍这样选择。
  - The study constructs retrieval material from review histories to explore modelling preferences. **Application and limits**　Use fictional histories to find omissions. An earlier review cannot guarantee a current preference.

---

<a id="t32-01"></a>

## 32.01　选品与品类机会 · Product sourcing and categories

[本章目录 · Tasks](#tasks)　/　[原课中文](32.md#zh-32-01) · [Original EN](32.md#en-32-01)　/　[课程对读 · Courses](#courses)

**市场容量 · Market size**　某品类在目标市场的年销售额。 Annual sales of a category in a target market.

![市场容量 · Market size — 某品类在目标市场的年销售额。 Annual sales of a category in a target market.](figures/32-01.png)

**课程方法 · Course lens**　[哈佛商学院在线课程 · Harvard Business School Online — 数字营销战略 · Digital marketing strategy](https://online.hbs.edu/courses/digital-marketing-strategy)

把目标、受众、价值主张和衡量指标放在同一决策中。 本题用“市场容量”检查可服务地区内的需求量。
Connect objectives, audiences, value propositions and measures. For this exercise, use Market size to examine eligible regional demand.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 并列类目销量、搜索量和统计期间，分清曝光与实际购买 | 可售范围仅限一地 | 可服务地区内的需求量 |
| Compare sales and searches over the same period and separate attention from purchases | One market only | eligible regional demand |

**初阶 · Beginner**

> 我在做「选品与品类机会」。用一个虚构小例子教我什么是“市场容量”。并列类目销量、搜索量和统计期间，分清曝光与实际购买。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Product sourcing and categories. Teach me “Market size” with a small fictional example. Compare sales and searches over the same period and separate attention from purchases. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「选品与品类机会」的市场容量。A 版先这样做。并列类目销量、搜索量和统计期间，分清曝光与实际购买。B 版只改这个条件——可售范围仅限一地。把变化与不变量分列。提交可服务地区内的需求量。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Market size in Product sourcing and categories. Version A — Compare sales and searches over the same period and separate attention from purchases. Change only this condition in B — One market only. Compare what changes and what holds. Document eligible regional demand. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以电商运营人员的视角评审「选品与品类机会」。材料为[商品资料、站点规则、订单样本]。本题要检查市场容量。并列类目销量、搜索量和统计期间，分清曝光与实际购买。先记录原判断，再引入情境“可售范围仅限一地”。换一个规格或地区复查价格、单位和适用范围，缺失规则不猜。用一个商品或订单演示从输入到展示结果的关系。重点复核可服务地区内的需求量。解释取舍时考虑这一点——搜索次数包含重复搜索，不能直接换算成销量。未实测的部分写成待验证假设。

> Review Product sourcing and categories in the role of the store operator using fictional or redacted material. Use [Product details, marketplace rules and sample orders]. Focus on Market size. Compare sales and searches over the same period and separate attention from purchases. Record the initial decision before the change “One market only”. Change the variant or region and recheck costs, units and scope without guessing missing rules. Use one product or order to show how the source data reaches the storefront. Verify eligible regional demand. Justify your decision in light of this observation — Repeated queries cannot be counted as sales. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

搜索次数包含重复搜索，不能直接换算成销量。
Repeated queries cannot be counted as sales.

**方法借鉴 · Method transfer**　[R32 购物需求遗漏 · Missing shopping constraints](STUDIO-RESEARCH.md#r32)　/　[研究原文 · Source](https://arxiv.org/abs/2606.17698)

列出每个条件来自哪里。基准商品资料不能验证实时库存与退换政策。 哪一点也适用于“可售范围仅限一地”的情境？
Trace each requirement. Benchmark records cannot establish live stock or returns. Which part transfers to the variation “One market only”?


---

<a id="t32-02"></a>

## 32.02　店铺结构与商品分类 · Storefront navigation

[本章目录 · Tasks](#tasks)　/　[原课中文](32.md#zh-32-02) · [Original EN](32.md#en-32-02)　/　[课程对读 · Courses](#courses)

**类目映射 · Category mapping**　把本地商品归入平台官方类目的对应关系。 Matching local products to the platform’s official categories.

![类目映射 · Category mapping — 把本地商品归入平台官方类目的对应关系。 Matching local products to the platform’s official categories.](figures/32-02.png)

**课程方法 · Course lens**　[哈佛商学院在线课程 · Harvard Business School Online — 数字营销战略 · Digital marketing strategy](https://online.hbs.edu/courses/digital-marketing-strategy)

把目标、受众、价值主张和衡量指标放在同一决策中。 本题用“类目映射”检查两个类目的选择依据。
Connect objectives, audiences, value propositions and measures. For this exercise, use Category mapping to examine category choice criteria.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 对照平台类目树逐层确认叶子节点再提交 | 同一物品匹配两类 | 两个类目的选择依据 |
| Verify the leaf node against the platform tree before submitting | Two possible categories | category choice criteria |

**初阶 · Beginner**

> 我在做「店铺结构与商品分类」。用一个虚构小例子教我什么是“类目映射”。对照平台类目树逐层确认叶子节点再提交。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Storefront navigation. Teach me “Category mapping” with a small fictional example. Verify the leaf node against the platform tree before submitting. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「店铺结构与商品分类」的类目映射。A 版先这样做。对照平台类目树逐层确认叶子节点再提交。B 版只改这个条件——同一物品匹配两类。把变化与不变量分列。提交两个类目的选择依据。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Category mapping in Storefront navigation. Version A — Verify the leaf node against the platform tree before submitting. Change only this condition in B — Two possible categories. Compare what changes and what holds. Document category choice criteria. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以电商运营人员的视角评审「店铺结构与商品分类」。材料为[商品资料、站点规则、订单样本]。本题要检查类目映射。对照平台类目树逐层确认叶子节点再提交。先记录原判断，再引入情境“同一物品匹配两类”。换一个规格或地区复查价格、单位和适用范围，缺失规则不猜。用一个商品或订单演示从输入到展示结果的关系。重点复核两个类目的选择依据。解释取舍时考虑这一点——错挂类目会让搜索流量和广告位全部错位。未实测的部分写成待验证假设。

> Review Storefront navigation in the role of the store operator using fictional or redacted material. Use [Product details, marketplace rules and sample orders]. Focus on Category mapping. Verify the leaf node against the platform tree before submitting. Record the initial decision before the change “Two possible categories”. Change the variant or region and recheck costs, units and scope without guessing missing rules. Use one product or order to show how the source data reaches the storefront. Verify category choice criteria. Justify your decision in light of this observation — Wrong category placement misaligns search traffic and ad slots. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

错挂类目会让搜索流量和广告位全部错位。
Wrong category placement misaligns search traffic and ad slots.

**方法借鉴 · Method transfer**　[R32 购物需求遗漏 · Missing shopping constraints](STUDIO-RESEARCH.md#r32)　/　[研究原文 · Source](https://arxiv.org/abs/2606.17698)

列出每个条件来自哪里。基准商品资料不能验证实时库存与退换政策。 哪一点也适用于“同一物品匹配两类”的情境？
Trace each requirement. Benchmark records cannot establish live stock or returns. Which part transfers to the variation “Two possible categories”?


---

<a id="t32-03"></a>

## 32.03　多规格商品建档 · Variant catalogs

[本章目录 · Tasks](#tasks)　/　[原课中文](32.md#zh-32-03) · [Original EN](32.md#en-32-03)　/　[课程对读 · Courses](#courses)

**SKU · Stock keeping unit**　库存管理中最小的可售单元。 The smallest sellable unit in inventory control.

![SKU · Stock keeping unit — 库存管理中最小的可售单元。 The smallest sellable unit in inventory control.](figures/32-03.png)

**课程方法 · Course lens**　[哈佛商学院在线课程 · Harvard Business School Online — 数字营销战略 · Digital marketing strategy](https://online.hbs.edu/courses/digital-marketing-strategy)

把目标、受众、价值主张和衡量指标放在同一决策中。 本题用“SKU”检查颜色与单品编号对应表。
Connect objectives, audiences, value propositions and measures. For this exercise, use Stock keeping unit to examine colour-to-SKU mapping.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 为每个颜色尺码组合单独建一条SKU记录 | 同款新增两种颜色 | 颜色与单品编号对应表 |
| Create a separate SKU record for every color-size combination | Two colour variants | colour-to-SKU mapping |

**初阶 · Beginner**

> 我在做「多规格商品建档」。用一个虚构小例子教我什么是“SKU”。为每个颜色尺码组合单独建一条SKU记录。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Variant catalogs. Teach me “Stock keeping unit” with a small fictional example. Create a separate SKU record for every color-size combination. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「多规格商品建档」的SKU。A 版先这样做。为每个颜色尺码组合单独建一条SKU记录。B 版只改这个条件——同款新增两种颜色。把变化与不变量分列。提交颜色与单品编号对应表。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Stock keeping unit in Variant catalogs. Version A — Create a separate SKU record for every color-size combination. Change only this condition in B — Two colour variants. Compare what changes and what holds. Document colour-to-SKU mapping. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以电商运营人员的视角评审「多规格商品建档」。材料为[商品资料、站点规则、订单样本]。本题要检查SKU。为每个颜色尺码组合单独建一条SKU记录。先记录原判断，再引入情境“同款新增两种颜色”。换一个规格或地区复查价格、单位和适用范围，缺失规则不猜。用一个商品或订单演示从输入到展示结果的关系。重点复核颜色与单品编号对应表。解释取舍时考虑这一点——混用SKU会导致库存扣减和退货定位全乱。未实测的部分写成待验证假设。

> Review Variant catalogs in the role of the store operator using fictional or redacted material. Use [Product details, marketplace rules and sample orders]. Focus on Stock keeping unit. Create a separate SKU record for every color-size combination. Record the initial decision before the change “Two colour variants”. Change the variant or region and recheck costs, units and scope without guessing missing rules. Use one product or order to show how the source data reaches the storefront. Verify colour-to-SKU mapping. Justify your decision in light of this observation — Mixed SKUs scramble stock deduction and return tracking. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

混用SKU会导致库存扣减和退货定位全乱。
Mixed SKUs scramble stock deduction and return tracking.

**方法借鉴 · Method transfer**　[R32 购物需求遗漏 · Missing shopping constraints](STUDIO-RESEARCH.md#r32)　/　[研究原文 · Source](https://arxiv.org/abs/2606.17698)

列出每个条件来自哪里。基准商品资料不能验证实时库存与退换政策。 哪一点也适用于“同款新增两种颜色”的情境？
Trace each requirement. Benchmark records cannot establish live stock or returns. Which part transfers to the variation “Two colour variants”?


---

<a id="t32-04"></a>

## 32.04　商品上架与属性校验 · Listing checks

[本章目录 · Tasks](#tasks)　/　[原课中文](32.md#zh-32-04) · [Original EN](32.md#en-32-04)　/　[课程对读 · Courses](#courses)

**必填属性 · Required attributes**　平台上架前必须填写的商品字段。 Product fields that must be filled before listing.

![必填属性 · Required attributes — 平台上架前必须填写的商品字段。 Product fields that must be filled before listing.](figures/32-04.png)

**课程方法 · Course lens**　[哈佛商学院在线课程 · Harvard Business School Online — 数字营销战略 · Digital marketing strategy](https://online.hbs.edu/courses/digital-marketing-strategy)

把目标、受众、价值主张和衡量指标放在同一决策中。 本题用“必填属性”检查缺少单位的商品字段。
Connect objectives, audiences, value propositions and measures. For this exercise, use Required attributes to examine field lacking a unit.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 按平台模板逐项核对缺失的必填属性再发布 | 计量单位缺失 | 缺少单位的商品字段 |
| Review missing required attributes against the template before publishing | Missing unit | field lacking a unit |

**初阶 · Beginner**

> 我在做「商品上架与属性校验」。用一个虚构小例子教我什么是“必填属性”。按平台模板逐项核对缺失的必填属性再发布。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Listing checks. Teach me “Required attributes” with a small fictional example. Review missing required attributes against the template before publishing. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「商品上架与属性校验」的必填属性。A 版先这样做。按平台模板逐项核对缺失的必填属性再发布。B 版只改这个条件——计量单位缺失。把变化与不变量分列。提交缺少单位的商品字段。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Required attributes in Listing checks. Version A — Review missing required attributes against the template before publishing. Change only this condition in B — Missing unit. Compare what changes and what holds. Document field lacking a unit. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以电商运营人员的视角评审「商品上架与属性校验」。材料为[商品资料、站点规则、订单样本]。本题要检查必填属性。按平台模板逐项核对缺失的必填属性再发布。先记录原判断，再引入情境“计量单位缺失”。换一个规格或地区复查价格、单位和适用范围，缺失规则不猜。用一个商品或订单演示从输入到展示结果的关系。重点复核缺少单位的商品字段。解释取舍时考虑这一点——漏填关键属性会被搜索过滤或触发审核驳回。未实测的部分写成待验证假设。

> Review Listing checks in the role of the store operator using fictional or redacted material. Use [Product details, marketplace rules and sample orders]. Focus on Required attributes. Review missing required attributes against the template before publishing. Record the initial decision before the change “Missing unit”. Change the variant or region and recheck costs, units and scope without guessing missing rules. Use one product or order to show how the source data reaches the storefront. Verify field lacking a unit. Justify your decision in light of this observation — Missing key attributes trigger search filters or review rejections. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

漏填关键属性会被搜索过滤或触发审核驳回。
Missing key attributes trigger search filters or review rejections.

**方法借鉴 · Method transfer**　[R32 购物需求遗漏 · Missing shopping constraints](STUDIO-RESEARCH.md#r32)　/　[研究原文 · Source](https://arxiv.org/abs/2606.17698)

列出每个条件来自哪里。基准商品资料不能验证实时库存与退换政策。 哪一点也适用于“计量单位缺失”的情境？
Trace each requirement. Benchmark records cannot establish live stock or returns. Which part transfers to the variation “Missing unit”?


---

<a id="t32-05"></a>

## 32.05　商品主图与详情页编排 · Product galleries and detail pages

[本章目录 · Tasks](#tasks)　/　[原课中文](32.md#zh-32-05) · [Original EN](32.md#en-32-05)　/　[课程对读 · Courses](#courses)

**主图点击率 · Main image CTR**　商品列表页主图被点击的比例。 Click-through rate of the main image in listings.

![主图点击率 · Main image CTR — 商品列表页主图被点击的比例。 Click-through rate of the main image in listings.](figures/32-05.png)

**课程方法 · Course lens**　[哈佛商学院在线课程 · Harvard Business School Online — 数字营销战略 · Digital marketing strategy](https://online.hbs.edu/courses/digital-marketing-strategy)

把目标、受众、价值主张和衡量指标放在同一决策中。 本题用“主图点击率”检查同批曝光到下单的转化。
Connect objectives, audiences, value propositions and measures. For this exercise, use Main image CTR to examine orders per matched exposure.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| A/B测试两张主图并比较七天的点击率差异 | 点击升但下单降 | 同批曝光到下单的转化 |
| A/B test two main images and compare seven-day click rates | Clicks up, orders down | orders per matched exposure |

**初阶 · Beginner**

> 我在做「商品主图与详情页编排」。用一个虚构小例子教我什么是“主图点击率”。A/B测试两张主图并比较七天的点击率差异。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Product galleries and detail pages. Teach me “Main image CTR” with a small fictional example. A/B test two main images and compare seven-day click rates. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「商品主图与详情页编排」的主图点击率。A 版先这样做。A/B测试两张主图并比较七天的点击率差异。B 版只改这个条件——点击升但下单降。把变化与不变量分列。提交同批曝光到下单的转化。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Main image CTR in Product galleries and detail pages. Version A — A/B test two main images and compare seven-day click rates. Change only this condition in B — Clicks up, orders down. Compare what changes and what holds. Document orders per matched exposure. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以电商运营人员的视角评审「商品主图与详情页编排」。材料为[商品资料、站点规则、订单样本]。本题要检查主图点击率。A/B测试两张主图并比较七天的点击率差异。先记录原判断，再引入情境“点击升但下单降”。换一个规格或地区复查价格、单位和适用范围，缺失规则不猜。用一个商品或订单演示从输入到展示结果的关系。重点复核同批曝光到下单的转化。解释取舍时考虑这一点——主图不达标时详情页做得再好也无人看到。未实测的部分写成待验证假设。

> Review Product galleries and detail pages in the role of the store operator using fictional or redacted material. Use [Product details, marketplace rules and sample orders]. Focus on Main image CTR. A/B test two main images and compare seven-day click rates. Record the initial decision before the change “Clicks up, orders down”. Change the variant or region and recheck costs, units and scope without guessing missing rules. Use one product or order to show how the source data reaches the storefront. Verify orders per matched exposure. Justify your decision in light of this observation — A weak main image hides even the best detail page. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

主图不达标时详情页做得再好也无人看到。
A weak main image hides even the best detail page.

**方法借鉴 · Method transfer**　[R32 购物需求遗漏 · Missing shopping constraints](STUDIO-RESEARCH.md#r32)　/　[研究原文 · Source](https://arxiv.org/abs/2606.17698)

列出每个条件来自哪里。基准商品资料不能验证实时库存与退换政策。 哪一点也适用于“点击升但下单降”的情境？
Trace each requirement. Benchmark records cannot establish live stock or returns. Which part transfers to the variation “Clicks up, orders down”?


---

<a id="t32-06"></a>

## 32.06　跨境多语种商品页 · Localized listings

[本章目录 · Tasks](#tasks)　/　[原课中文](32.md#zh-32-06) · [Original EN](32.md#en-32-06)　/　[课程对读 · Courses](#courses)

**本地化文案 · Localized copy**　按目标市场语言习惯重写的商品描述。 Product copy rewritten for the target market’s language habits.

![本地化文案 · Localized copy — 按目标市场语言习惯重写的商品描述。 Product copy rewritten for the target market’s language habits.](figures/32-06.png)

**课程方法 · Course lens**　[哈佛商学院在线课程 · Harvard Business School Online — 数字营销战略 · Digital marketing strategy](https://online.hbs.edu/courses/digital-marketing-strategy)

把目标、受众、价值主张和衡量指标放在同一决策中。 本题用“本地化文案”检查当地与原尺码对应范围。
Connect objectives, audiences, value propositions and measures. For this exercise, use Localized copy to examine local size mapping.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 请母语审校员改写直译句式和计量单位 | 当地尺码体系不同 | 当地与原尺码对应范围 |
| Have a native reviewer rewrite literal phrasing and units | Local sizing differs | local size mapping |

**初阶 · Beginner**

> 我在做「跨境多语种商品页」。用一个虚构小例子教我什么是“本地化文案”。请母语审校员改写直译句式和计量单位。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Localized listings. Teach me “Localized copy” with a small fictional example. Have a native reviewer rewrite literal phrasing and units. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「跨境多语种商品页」的本地化文案。A 版先这样做。请母语审校员改写直译句式和计量单位。B 版只改这个条件——当地尺码体系不同。把变化与不变量分列。提交当地与原尺码对应范围。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Localized copy in Localized listings. Version A — Have a native reviewer rewrite literal phrasing and units. Change only this condition in B — Local sizing differs. Compare what changes and what holds. Document local size mapping. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以电商运营人员的视角评审「跨境多语种商品页」。材料为[商品资料、站点规则、订单样本]。本题要检查本地化文案。请母语审校员改写直译句式和计量单位。先记录原判断，再引入情境“当地尺码体系不同”。换一个规格或地区复查价格、单位和适用范围，缺失规则不猜。用一个商品或订单演示从输入到展示结果的关系。重点复核当地与原尺码对应范围。解释取舍时考虑这一点——直译文案会让买家怀疑商品质量和售后能力。未实测的部分写成待验证假设。

> Review Localized listings in the role of the store operator using fictional or redacted material. Use [Product details, marketplace rules and sample orders]. Focus on Localized copy. Have a native reviewer rewrite literal phrasing and units. Record the initial decision before the change “Local sizing differs”. Change the variant or region and recheck costs, units and scope without guessing missing rules. Use one product or order to show how the source data reaches the storefront. Verify local size mapping. Justify your decision in light of this observation — Literal translation makes buyers doubt quality and support. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

直译文案会让买家怀疑商品质量和售后能力。
Literal translation makes buyers doubt quality and support.

**方法借鉴 · Method transfer**　[R32 购物需求遗漏 · Missing shopping constraints](STUDIO-RESEARCH.md#r32)　/　[研究原文 · Source](https://arxiv.org/abs/2606.17698)

列出每个条件来自哪里。基准商品资料不能验证实时库存与退换政策。 哪一点也适用于“当地尺码体系不同”的情境？
Trace each requirement. Benchmark records cannot establish live stock or returns. Which part transfers to the variation “Local sizing differs”?


---

<a id="t32-07"></a>

## 32.07　促销、满减与优惠核算 · Promotions and discount math

**[加练 M006　叠券后只退一件，优惠如何重算 · Stack coupons and recalculate returns · Practice](fieldbook/practice-02.md#m006)**

> 按[购物车与活动细则]列门槛按折前还是折后算、互斥券和跨店分摊。逐步算实付，模拟退一件后哪些优惠失效。

> Use [cart and rules] to order thresholds, exclusions and shared discounts. Show checkout totals and which discounts reverse after one return.

[本章目录 · Tasks](#tasks)　/　[原课中文](32.md#zh-32-07) · [Original EN](32.md#en-32-07)　/　[课程对读 · Courses](#courses)

**满减门槛 · Spend threshold**　触发折扣所需的最低消费金额。 Minimum spend needed to unlock a discount.

![满减门槛 · Spend threshold — 触发折扣所需的最低消费金额。 Minimum spend needed to unlock a discount.](figures/32-07.png)

**课程方法 · Course lens**　[哈佛商学院在线课程 · Harvard Business School Online — 数字营销战略 · Digital marketing strategy](https://online.hbs.edu/courses/digital-marketing-strategy)

把目标、受众、价值主张和衡量指标放在同一决策中。 本题用“满减门槛”检查差一元时的结算金额。
Connect objectives, audiences, value propositions and measures. For this exercise, use Spend threshold to examine checkout amount below threshold.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用历史客单价分布确定满减门槛落在哪个区间 | 金额刚好差一元 | 差一元时的结算金额 |
| Set the threshold using historical average order value distribution | One unit below threshold | checkout amount below threshold |

**初阶 · Beginner**

> 我在做「促销、满减与优惠核算」。用一个虚构小例子教我什么是“满减门槛”。用历史客单价分布确定满减门槛落在哪个区间。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Promotions and discount math. Teach me “Spend threshold” with a small fictional example. Set the threshold using historical average order value distribution. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「促销、满减与优惠核算」的满减门槛。A 版先这样做。用历史客单价分布确定满减门槛落在哪个区间。B 版只改这个条件——金额刚好差一元。把变化与不变量分列。提交差一元时的结算金额。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Spend threshold in Promotions and discount math. Version A — Set the threshold using historical average order value distribution. Change only this condition in B — One unit below threshold. Compare what changes and what holds. Document checkout amount below threshold. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以电商运营人员的视角评审「促销、满减与优惠核算」。材料为[商品资料、站点规则、订单样本]。本题要检查满减门槛。用历史客单价分布确定满减门槛落在哪个区间。先记录原判断，再引入情境“金额刚好差一元”。换一个规格或地区复查价格、单位和适用范围，缺失规则不猜。用一个商品或订单演示从输入到展示结果的关系。重点复核差一元时的结算金额。解释取舍时考虑这一点——门槛过高会让多数订单够不到而放弃凑单。未实测的部分写成待验证假设。

> Review Promotions and discount math in the role of the store operator using fictional or redacted material. Use [Product details, marketplace rules and sample orders]. Focus on Spend threshold. Set the threshold using historical average order value distribution. Record the initial decision before the change “One unit below threshold”. Change the variant or region and recheck costs, units and scope without guessing missing rules. Use one product or order to show how the source data reaches the storefront. Verify checkout amount below threshold. Justify your decision in light of this observation — Too high a threshold pushes most orders below the discount. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

门槛过高会让多数订单够不到而放弃凑单。
Too high a threshold pushes most orders below the discount.

**方法借鉴 · Method transfer**　[R32 购物需求遗漏 · Missing shopping constraints](STUDIO-RESEARCH.md#r32)　/　[研究原文 · Source](https://arxiv.org/abs/2606.17698)

列出每个条件来自哪里。基准商品资料不能验证实时库存与退换政策。 哪一点也适用于“金额刚好差一元”的情境？
Trace each requirement. Benchmark records cannot establish live stock or returns. Which part transfers to the variation “One unit below threshold”?


---

<a id="t32-08"></a>

## 32.08　购物车流失与结算优化 · Cart and checkout analysis

[本章目录 · Tasks](#tasks)　/　[原课中文](32.md#zh-32-08) · [Original EN](32.md#en-32-08)　/　[课程对读 · Courses](#courses)

**弃购挽回 · Cart abandonment recovery**　针对未付款购物车发出的提醒与激励。 Reminders and incentives sent for unpaid carts.

![弃购挽回 · Cart abandonment recovery — 针对未付款购物车发出的提醒与激励。 Reminders and incentives sent for unpaid carts.](figures/32-08.png)

**课程方法 · Course lens**　[哈佛商学院在线课程 · Harvard Business School Online — 数字营销战略 · Digital marketing strategy](https://online.hbs.edu/courses/digital-marketing-strategy)

把目标、受众、价值主张和衡量指标放在同一决策中。 本题用“弃购挽回”检查停止提醒的订单证据。
Connect objectives, audiences, value propositions and measures. For this exercise, use Cart abandonment recovery to examine purchase evidence to suppress reminders.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在模拟流程中先核对联系许可，再设计写明总价的提醒草稿 | 用户已在其他渠道购买 | 停止提醒的订单证据 |
| In a mock workflow, check contact permission before drafting a total-cost reminder | Purchased elsewhere | purchase evidence to suppress reminders |

**初阶 · Beginner**

> 我在做「购物车流失与结算优化」。用一个虚构小例子教我什么是“弃购挽回”。在模拟流程中先核对联系许可，再设计写明总价的提醒草稿。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Cart and checkout analysis. Teach me “Cart abandonment recovery” with a small fictional example. In a mock workflow, check contact permission before drafting a total-cost reminder. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「购物车流失与结算优化」的弃购挽回。A 版先这样做。在模拟流程中先核对联系许可，再设计写明总价的提醒草稿。B 版只改这个条件——用户已在其他渠道购买。把变化与不变量分列。提交停止提醒的订单证据。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Cart abandonment recovery in Cart and checkout analysis. Version A — In a mock workflow, check contact permission before drafting a total-cost reminder. Change only this condition in B — Purchased elsewhere. Compare what changes and what holds. Document purchase evidence to suppress reminders. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以电商运营人员的视角评审「购物车流失与结算优化」。材料为[商品资料、站点规则、订单样本]。本题要检查弃购挽回。在模拟流程中先核对联系许可，再设计写明总价的提醒草稿。先记录原判断，再引入情境“用户已在其他渠道购买”。换一个规格或地区复查价格、单位和适用范围，缺失规则不猜。用一个商品或订单演示从输入到展示结果的关系。重点复核停止提醒的订单证据。解释取舍时考虑这一点——顾客可能是因额外费用离开，重复催单并未解决问题。未实测的部分写成待验证假设。

> Review Cart and checkout analysis in the role of the store operator using fictional or redacted material. Use [Product details, marketplace rules and sample orders]. Focus on Cart abandonment recovery. In a mock workflow, check contact permission before drafting a total-cost reminder. Record the initial decision before the change “Purchased elsewhere”. Change the variant or region and recheck costs, units and scope without guessing missing rules. Use one product or order to show how the source data reaches the storefront. Verify purchase evidence to suppress reminders. Justify your decision in light of this observation — Reminders alone do not resolve unexpected fees. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

顾客可能是因额外费用离开，重复催单并未解决问题。
Reminders alone do not resolve unexpected fees.

**方法借鉴 · Method transfer**　[R32 购物需求遗漏 · Missing shopping constraints](STUDIO-RESEARCH.md#r32)　/　[研究原文 · Source](https://arxiv.org/abs/2606.17698)

列出每个条件来自哪里。基准商品资料不能验证实时库存与退换政策。 哪一点也适用于“用户已在其他渠道购买”的情境？
Trace each requirement. Benchmark records cannot establish live stock or returns. Which part transfers to the variation “Purchased elsewhere”?


---

<a id="t32-09"></a>

## 32.09　店铺利润与平台费用 · Store margins and fees

[本章目录 · Tasks](#tasks)　/　[原课中文](32.md#zh-32-09) · [Original EN](32.md#en-32-09)　/　[课程对读 · Courses](#courses)

**平台佣金 · Platform commission**　平台从每笔成交中抽取的服务费。 Service fee the platform takes from each sale.

![平台佣金 · Platform commission — 平台从每笔成交中抽取的服务费。 Service fee the platform takes from each sale.](figures/32-09.png)

**课程方法 · Course lens**　[哈佛商学院在线课程 · Harvard Business School Online — 数字营销战略 · Digital marketing strategy](https://online.hbs.edu/courses/digital-marketing-strategy)

把目标、受众、价值主张和衡量指标放在同一决策中。 本题用“平台佣金”检查固定费用后的每单结余。
Connect objectives, audiences, value propositions and measures. For this exercise, use Platform commission to examine per-order margin after fixed charges.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把佣金比例计入定价模型后再设售价 | 新增固定费用 | 固定费用后的每单结余 |
| Include the commission rate in pricing before setting the price | New flat fee | per-order margin after fixed charges |

**初阶 · Beginner**

> 我在做「店铺利润与平台费用」。用一个虚构小例子教我什么是“平台佣金”。把佣金比例计入定价模型后再设售价。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Store margins and fees. Teach me “Platform commission” with a small fictional example. Include the commission rate in pricing before setting the price. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「店铺利润与平台费用」的平台佣金。A 版先这样做。把佣金比例计入定价模型后再设售价。B 版只改这个条件——新增固定费用。把变化与不变量分列。提交固定费用后的每单结余。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Platform commission in Store margins and fees. Version A — Include the commission rate in pricing before setting the price. Change only this condition in B — New flat fee. Compare what changes and what holds. Document per-order margin after fixed charges. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以电商运营人员的视角评审「店铺利润与平台费用」。材料为[商品资料、站点规则、订单样本]。本题要检查平台佣金。把佣金比例计入定价模型后再设售价。先记录原判断，再引入情境“新增固定费用”。换一个规格或地区复查价格、单位和适用范围，缺失规则不猜。用一个商品或订单演示从输入到展示结果的关系。重点复核固定费用后的每单结余。解释取舍时考虑这一点——忽略佣金会在大促补贴后直接亏损。未实测的部分写成待验证假设。

> Review Store margins and fees in the role of the store operator using fictional or redacted material. Use [Product details, marketplace rules and sample orders]. Focus on Platform commission. Include the commission rate in pricing before setting the price. Record the initial decision before the change “New flat fee”. Change the variant or region and recheck costs, units and scope without guessing missing rules. Use one product or order to show how the source data reaches the storefront. Verify per-order margin after fixed charges. Justify your decision in light of this observation — Ignoring commission turns promotions into direct losses. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

忽略佣金会在大促补贴后直接亏损。
Ignoring commission turns promotions into direct losses.

**方法借鉴 · Method transfer**　[R32 购物需求遗漏 · Missing shopping constraints](STUDIO-RESEARCH.md#r32)　/　[研究原文 · Source](https://arxiv.org/abs/2606.17698)

列出每个条件来自哪里。基准商品资料不能验证实时库存与退换政策。 哪一点也适用于“新增固定费用”的情境？
Trace each requirement. Benchmark records cannot establish live stock or returns. Which part transfers to the variation “New flat fee”?


---

<a id="t32-10"></a>

## 32.10　订单履约与物流跟踪 · Order fulfillment and tracking

[本章目录 · Tasks](#tasks)　/　[原课中文](32.md#zh-32-10) · [Original EN](32.md#en-32-10)　/　[课程对读 · Courses](#courses)

**妥投时效 · Delivery time**　从发货到买家签收的实际天数。 Actual days from dispatch to buyer receipt.

![妥投时效 · Delivery time — 从发货到买家签收的实际天数。 Actual days from dispatch to buyer receipt.](figures/32-10.png)

**课程方法 · Course lens**　[麻省理工学院 MITx · MITx — 供应链微硕士课程体系 · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)

将分析、基本原理、供应链设计与动态变化组织为连续课程。 本题用“妥投时效”检查统一时区的妥投时间。
The sequence connects analytics, fundamentals, supply chain design and dynamics. For this exercise, use Delivery time to examine delivery in one time zone.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 按物流商承诺时效设置页面展示的预期送达日 | 跨时区显示到货日 | 统一时区的妥投时间 |
| Set the displayed ETA using the carrier’s promised transit time | Delivery date across zones | delivery in one time zone |

**初阶 · Beginner**

> 我在做「订单履约与物流跟踪」。用一个虚构小例子教我什么是“妥投时效”。按物流商承诺时效设置页面展示的预期送达日。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Order fulfillment and tracking. Teach me “Delivery time” with a small fictional example. Set the displayed ETA using the carrier’s promised transit time. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「订单履约与物流跟踪」的妥投时效。A 版先这样做。按物流商承诺时效设置页面展示的预期送达日。B 版只改这个条件——跨时区显示到货日。把变化与不变量分列。提交统一时区的妥投时间。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Delivery time in Order fulfillment and tracking. Version A — Set the displayed ETA using the carrier’s promised transit time. Change only this condition in B — Delivery date across zones. Compare what changes and what holds. Document delivery in one time zone. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以电商运营人员的视角评审「订单履约与物流跟踪」。材料为[商品资料、站点规则、订单样本]。本题要检查妥投时效。按物流商承诺时效设置页面展示的预期送达日。先记录原判断，再引入情境“跨时区显示到货日”。换一个规格或地区复查价格、单位和适用范围，缺失规则不猜。用一个商品或订单演示从输入到展示结果的关系。重点复核统一时区的妥投时间。解释取舍时考虑这一点——时效虚标会引发差评和平台超时处罚。未实测的部分写成待验证假设。

> Review Order fulfillment and tracking in the role of the store operator using fictional or redacted material. Use [Product details, marketplace rules and sample orders]. Focus on Delivery time. Set the displayed ETA using the carrier’s promised transit time. Record the initial decision before the change “Delivery date across zones”. Change the variant or region and recheck costs, units and scope without guessing missing rules. Use one product or order to show how the source data reaches the storefront. Verify delivery in one time zone. Justify your decision in light of this observation — Overstated ETAs invite bad reviews and late-delivery penalties. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

时效虚标会引发差评和平台超时处罚。
Overstated ETAs invite bad reviews and late-delivery penalties.

**方法借鉴 · Method transfer**　[R67 新鲜度信息 · Freshness information](STUDIO-RESEARCH.md#r67)　/　[研究原文 · Source](https://www.mdpi.com/2071-1050/18/4/2066)

区分有记录和记录真实。模型结论依赖假设，无法认证具体批次。 哪一点也适用于“跨时区显示到货日”的情境？
Distinguish logging from truth. A model cannot certify an individual lot. Which part transfers to the variation “Delivery date across zones”?


---

<a id="t32-11"></a>

## 32.11　退货原因与逆向物流 · Returns and reverse logistics

[本章目录 · Tasks](#tasks)　/　[原课中文](32.md#zh-32-11) · [Original EN](32.md#en-32-11)　/　[课程对读 · Courses](#courses)

**退货原因码 · Return reason code**　平台记录的买家退货选择类别。 The category a buyer selects when returning an item.

![退货原因码 · Return reason code — 平台记录的买家退货选择类别。 The category a buyer selects when returning an item.](figures/32-11.png)

**课程方法 · Course lens**　[麻省理工学院 MITx · MITx — 供应链微硕士课程体系 · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)

将分析、基本原理、供应链设计与动态变化组织为连续课程。 本题用“退货原因码”检查订单与多条退因的对应关系。
The sequence connects analytics, fundamentals, supply chain design and dynamics. For this exercise, use Return reason code to examine returns mapped to the same order.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 每周汇总退货原因码并定位最高频问题 | 一笔订单有两种退因 | 订单与多条退因的对应关系 |
| Aggregate weekly return codes and identify the top issue | Two return reasons | returns mapped to the same order |

**初阶 · Beginner**

> 我在做「退货原因与逆向物流」。用一个虚构小例子教我什么是“退货原因码”。每周汇总退货原因码并定位最高频问题。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Returns and reverse logistics. Teach me “Return reason code” with a small fictional example. Aggregate weekly return codes and identify the top issue. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「退货原因与逆向物流」的退货原因码。A 版先这样做。每周汇总退货原因码并定位最高频问题。B 版只改这个条件——一笔订单有两种退因。把变化与不变量分列。提交订单与多条退因的对应关系。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Return reason code in Returns and reverse logistics. Version A — Aggregate weekly return codes and identify the top issue. Change only this condition in B — Two return reasons. Compare what changes and what holds. Document returns mapped to the same order. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以电商运营人员的视角评审「退货原因与逆向物流」。材料为[商品资料、站点规则、订单样本]。本题要检查退货原因码。每周汇总退货原因码并定位最高频问题。先记录原判断，再引入情境“一笔订单有两种退因”。换一个规格或地区复查价格、单位和适用范围，缺失规则不猜。用一个商品或订单演示从输入到展示结果的关系。重点复核订单与多条退因的对应关系。解释取舍时考虑这一点——只看退货率会掩盖尺码表不准这类可修复缺陷。未实测的部分写成待验证假设。

> Review Returns and reverse logistics in the role of the store operator using fictional or redacted material. Use [Product details, marketplace rules and sample orders]. Focus on Return reason code. Aggregate weekly return codes and identify the top issue. Record the initial decision before the change “Two return reasons”. Change the variant or region and recheck costs, units and scope without guessing missing rules. Use one product or order to show how the source data reaches the storefront. Verify returns mapped to the same order. Justify your decision in light of this observation — Tracking only the rate hides fixable issues like sizing charts. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只看退货率会掩盖尺码表不准这类可修复缺陷。
Tracking only the rate hides fixable issues like sizing charts.

**方法借鉴 · Method transfer**　[R67 新鲜度信息 · Freshness information](STUDIO-RESEARCH.md#r67)　/　[研究原文 · Source](https://www.mdpi.com/2071-1050/18/4/2066)

区分有记录和记录真实。模型结论依赖假设，无法认证具体批次。 哪一点也适用于“一笔订单有两种退因”的情境？
Distinguish logging from truth. A model cannot certify an individual lot. Which part transfers to the variation “Two return reasons”?


---

<a id="t32-12"></a>

## 32.12　评价分析与商品改进 · Review mining

[本章目录 · Tasks](#tasks)　/　[原课中文](32.md#zh-32-12) · [Original EN](32.md#en-32-12)　/　[课程对读 · Courses](#courses)

**差评关键词 · Negative review keywords**　低分评价中反复出现的具体词语。 Specific words repeated across low-rated reviews.

![差评关键词 · Negative review keywords — 低分评价中反复出现的具体词语。 Specific words repeated across low-rated reviews.](figures/32-12.png)

**课程方法 · Course lens**　[哈佛商学院在线课程 · Harvard Business School Online — 数字营销战略 · Digital marketing strategy](https://online.hbs.edu/courses/digital-marketing-strategy)

把目标、受众、价值主张和衡量指标放在同一决策中。 本题用“差评关键词”检查评价涉及的具体商品版本。
Connect objectives, audiences, value propositions and measures. For this exercise, use Negative review keywords to examine reviewed product version.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 导出近三十天差评并统计高频负面词 | 差评引用的是旧款 | 评价涉及的具体商品版本 |
| Export thirty-day negative reviews and count recurring words | Review refers to earlier model | reviewed product version |

**初阶 · Beginner**

> 我在做「评价分析与商品改进」。用一个虚构小例子教我什么是“差评关键词”。导出近三十天差评并统计高频负面词。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Review mining. Teach me “Negative review keywords” with a small fictional example. Export thirty-day negative reviews and count recurring words. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「评价分析与商品改进」的差评关键词。A 版先这样做。导出近三十天差评并统计高频负面词。B 版只改这个条件——差评引用的是旧款。把变化与不变量分列。提交评价涉及的具体商品版本。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Negative review keywords in Review mining. Version A — Export thirty-day negative reviews and count recurring words. Change only this condition in B — Review refers to earlier model. Compare what changes and what holds. Document reviewed product version. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以电商运营人员的视角评审「评价分析与商品改进」。材料为[商品资料、站点规则、订单样本]。本题要检查差评关键词。导出近三十天差评并统计高频负面词。先记录原判断，再引入情境“差评引用的是旧款”。换一个规格或地区复查价格、单位和适用范围，缺失规则不猜。用一个商品或订单演示从输入到展示结果的关系。重点复核评价涉及的具体商品版本。解释取舍时考虑这一点——忽略差评共性会让同一缺陷持续消耗新品流量。未实测的部分写成待验证假设。

> Review Review mining in the role of the store operator using fictional or redacted material. Use [Product details, marketplace rules and sample orders]. Focus on Negative review keywords. Export thirty-day negative reviews and count recurring words. Record the initial decision before the change “Review refers to earlier model”. Change the variant or region and recheck costs, units and scope without guessing missing rules. Use one product or order to show how the source data reaches the storefront. Verify reviewed product version. Justify your decision in light of this observation — Ignoring common complaints lets one defect drain new-product traffic. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

忽略差评共性会让同一缺陷持续消耗新品流量。
Ignoring common complaints lets one defect drain new-product traffic.

**方法借鉴 · Method transfer**　[R62 评论与偏好 · Review histories](STUDIO-RESEARCH.md#r62)　/　[研究原文 · Source](https://arxiv.org/abs/2604.22756)

用虚构记录检查哪些偏好被漏掉。旧评价无法保证今天仍这样选择。 哪一点也适用于“差评引用的是旧款”的情境？
Use fictional histories to find omissions. An earlier review cannot guarantee a current preference. Which part transfers to the variation “Review refers to earlier model”?


---

<a id="t32-13"></a>

## 32.13　直播带货选品与排品 · Live shopping lineups

[本章目录 · Tasks](#tasks)　/　[原课中文](32.md#zh-32-13) · [Original EN](32.md#en-32-13)　/　[课程对读 · Courses](#courses)

**排品顺序 · Product sequence**　直播中商品出场的先后安排。 The order in which products appear in a live stream.

![排品顺序 · Product sequence — 直播中商品出场的先后安排。 The order in which products appear in a live stream.](figures/32-13.png)

**课程方法 · Course lens**　[哈佛商学院在线课程 · Harvard Business School Online — 数字营销战略 · Digital marketing strategy](https://online.hbs.edu/courses/digital-marketing-strategy)

把目标、受众、价值主张和衡量指标放在同一决策中。 本题用“排品顺序”检查下一个可售商品和库存。
Connect objectives, audiences, value propositions and measures. For this exercise, use Product sequence to examine next eligible item and stock.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 按使用场景衔接演示，给需要比较的相似商品留出时间 | 第一项商品售罄 | 下一个可售商品和库存 |
| Group demos by use case and leave time to compare similar items | First item sold out | next eligible item and stock |

**初阶 · Beginner**

> 我在做「直播带货选品与排品」。用一个虚构小例子教我什么是“排品顺序”。按使用场景衔接演示，给需要比较的相似商品留出时间。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Live shopping lineups. Teach me “Product sequence” with a small fictional example. Group demos by use case and leave time to compare similar items. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「直播带货选品与排品」的排品顺序。A 版先这样做。按使用场景衔接演示，给需要比较的相似商品留出时间。B 版只改这个条件——第一项商品售罄。把变化与不变量分列。提交下一个可售商品和库存。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Product sequence in Live shopping lineups. Version A — Group demos by use case and leave time to compare similar items. Change only this condition in B — First item sold out. Compare what changes and what holds. Document next eligible item and stock. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以电商运营人员的视角评审「直播带货选品与排品」。材料为[商品资料、站点规则、订单样本]。本题要检查排品顺序。按使用场景衔接演示，给需要比较的相似商品留出时间。先记录原判断，再引入情境“第一项商品售罄”。换一个规格或地区复查价格、单位和适用范围，缺失规则不猜。用一个商品或订单演示从输入到展示结果的关系。重点复核下一个可售商品和库存。解释取舍时考虑这一点——如果连续切换无关品类，观众难以跟上比较依据。未实测的部分写成待验证假设。

> Review Live shopping lineups in the role of the store operator using fictional or redacted material. Use [Product details, marketplace rules and sample orders]. Focus on Product sequence. Group demos by use case and leave time to compare similar items. Record the initial decision before the change “First item sold out”. Change the variant or region and recheck costs, units and scope without guessing missing rules. Use one product or order to show how the source data reaches the storefront. Verify next eligible item and stock. Justify your decision in light of this observation — Switching unrelated categories can obscure the comparison. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

如果连续切换无关品类，观众难以跟上比较依据。
Switching unrelated categories can obscure the comparison.

**方法借鉴 · Method transfer**　[R32 购物需求遗漏 · Missing shopping constraints](STUDIO-RESEARCH.md#r32)　/　[研究原文 · Source](https://arxiv.org/abs/2606.17698)

列出每个条件来自哪里。基准商品资料不能验证实时库存与退换政策。 哪一点也适用于“第一项商品售罄”的情境？
Trace each requirement. Benchmark records cannot establish live stock or returns. Which part transfers to the variation “First item sold out”?


---

<a id="t32-14"></a>

## 32.14　独立站转化与复购 · Direct-to-consumer retention

[本章目录 · Tasks](#tasks)　/　[原课中文](32.md#zh-32-14) · [Original EN](32.md#en-32-14)　/　[课程对读 · Courses](#courses)

**复购周期 · Repurchase cycle**　同一买家两次购买同类商品的平均间隔。 Average gap between two purchases of the same category.

![复购周期 · Repurchase cycle — 同一买家两次购买同类商品的平均间隔。 Average gap between two purchases of the same category.](figures/32-14.png)

**课程方法 · Course lens**　[哈佛商学院在线课程 · Harvard Business School Online — 数字营销战略 · Digital marketing strategy](https://online.hbs.edu/courses/digital-marketing-strategy)

把目标、受众、价值主张和衡量指标放在同一决策中。 本题用“复购周期”检查节前节后的购买间隔。
Connect objectives, audiences, value propositions and measures. For this exercise, use Repurchase cycle to examine purchase intervals around the holiday.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 按品类看两次购买的间隔分布，排除同日拆单 | 节日拉长复购间隔 | 节前节后的购买间隔 |
| Inspect intervals between purchases by category and exclude split orders | Holiday delays repeat orders | purchase intervals around the holiday |

**初阶 · Beginner**

> 我在做「独立站转化与复购」。用一个虚构小例子教我什么是“复购周期”。按品类看两次购买的间隔分布，排除同日拆单。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Direct-to-consumer retention. Teach me “Repurchase cycle” with a small fictional example. Inspect intervals between purchases by category and exclude split orders. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「独立站转化与复购」的复购周期。A 版先这样做。按品类看两次购买的间隔分布，排除同日拆单。B 版只改这个条件——节日拉长复购间隔。把变化与不变量分列。提交节前节后的购买间隔。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Repurchase cycle in Direct-to-consumer retention. Version A — Inspect intervals between purchases by category and exclude split orders. Change only this condition in B — Holiday delays repeat orders. Compare what changes and what holds. Document purchase intervals around the holiday. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以电商运营人员的视角评审「独立站转化与复购」。材料为[商品资料、站点规则、订单样本]。本题要检查复购周期。按品类看两次购买的间隔分布，排除同日拆单。先记录原判断，再引入情境“节日拉长复购间隔”。换一个规格或地区复查价格、单位和适用范围，缺失规则不猜。用一个商品或订单演示从输入到展示结果的关系。重点复核节前节后的购买间隔。解释取舍时考虑这一点——拆单可能被误当作立即复购。未实测的部分写成待验证假设。

> Review Direct-to-consumer retention in the role of the store operator using fictional or redacted material. Use [Product details, marketplace rules and sample orders]. Focus on Repurchase cycle. Inspect intervals between purchases by category and exclude split orders. Record the initial decision before the change “Holiday delays repeat orders”. Change the variant or region and recheck costs, units and scope without guessing missing rules. Use one product or order to show how the source data reaches the storefront. Verify purchase intervals around the holiday. Justify your decision in light of this observation — Split orders can look like instant repeat purchases. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

拆单可能被误当作立即复购。
Split orders can look like instant repeat purchases.

**方法借鉴 · Method transfer**　[R62 评论与偏好 · Review histories](STUDIO-RESEARCH.md#r62)　/　[研究原文 · Source](https://arxiv.org/abs/2604.22756)

用虚构记录检查哪些偏好被漏掉。旧评价无法保证今天仍这样选择。 哪一点也适用于“节日拉长复购间隔”的情境？
Use fictional histories to find omissions. An earlier review cannot guarantee a current preference. Which part transfers to the variation “Holiday delays repeat orders”?


---

<a id="t32-15"></a>

## 32.15　跨境单证与申报资料整理 · Cross-border paperwork

[本章目录 · Tasks](#tasks)　/　[原课中文](32.md#zh-32-15) · [Original EN](32.md#en-32-15)　/　[课程对读 · Courses](#courses)

**申报价值 · Declared value**　按适用规则在申报文件中填报的货物价值。 The goods value reported under the applicable customs rules.

![申报价值 · Declared value — 按适用规则在申报文件中填报的货物价值。 The goods value reported under the applicable customs rules.](figures/32-15.png)

**课程方法 · Course lens**　[麻省理工学院 MITx · MITx — 供应链微硕士课程体系 · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)

将分析、基本原理、供应链设计与动态变化组织为连续课程。 本题用“申报价值”检查原币金额与汇率日期。
The sequence connects analytics, fundamentals, supply chain design and dynamics. For this exercise, use Declared value to examine source currency and rate date.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把发票、运费和保险分别列出，标明需要向报关人员核实的项目 | 原始票据币种不同 | 原币金额与汇率日期 |
| Separate invoice, freight and insurance amounts and flag questions for a customs specialist | Mixed invoice currencies | source currency and rate date |

**初阶 · Beginner**

> 我在做「跨境单证与申报资料整理」。用一个虚构小例子教我什么是“申报价值”。把发票、运费和保险分别列出，标明需要向报关人员核实的项目。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Cross-border paperwork. Teach me “Declared value” with a small fictional example. Separate invoice, freight and insurance amounts and flag questions for a customs specialist. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「跨境单证与申报资料整理」的申报价值。A 版先这样做。把发票、运费和保险分别列出，标明需要向报关人员核实的项目。B 版只改这个条件——原始票据币种不同。把变化与不变量分列。提交原币金额与汇率日期。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Declared value in Cross-border paperwork. Version A — Separate invoice, freight and insurance amounts and flag questions for a customs specialist. Change only this condition in B — Mixed invoice currencies. Compare what changes and what holds. Document source currency and rate date. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以电商运营人员的视角评审「跨境单证与申报资料整理」。材料为[商品资料、站点规则、订单样本]。本题要检查申报价值。把发票、运费和保险分别列出，标明需要向报关人员核实的项目。先记录原判断，再引入情境“原始票据币种不同”。换一个规格或地区复查价格、单位和适用范围，缺失规则不猜。用一个商品或订单演示从输入到展示结果的关系。重点复核原币金额与汇率日期。解释取舍时考虑这一点——不同申报情境的计价依据可能不同，不能自行套用统一公式。未实测的部分写成待验证假设。

> Review Cross-border paperwork in the role of the store operator using fictional or redacted material. Use [Product details, marketplace rules and sample orders]. Focus on Declared value. Separate invoice, freight and insurance amounts and flag questions for a customs specialist. Record the initial decision before the change “Mixed invoice currencies”. Change the variant or region and recheck costs, units and scope without guessing missing rules. Use one product or order to show how the source data reaches the storefront. Verify source currency and rate date. Justify your decision in light of this observation — Valuation depends on the applicable rules, so a single assumed formula may be wrong. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

不同申报情境的计价依据可能不同，不能自行套用统一公式。
Valuation depends on the applicable rules, so a single assumed formula may be wrong.

**方法借鉴 · Method transfer**　[R67 新鲜度信息 · Freshness information](STUDIO-RESEARCH.md#r67)　/　[研究原文 · Source](https://www.mdpi.com/2071-1050/18/4/2066)

区分有记录和记录真实。模型结论依赖假设，无法认证具体批次。 哪一点也适用于“原始票据币种不同”的情境？
Distinguish logging from truth. A model cannot certify an individual lot. Which part transfers to the variation “Mixed invoice currencies”?

[回到本章 · Top](#start)　/　[全部工作室 · All studios](STUDIOS.md)　/　[**33　销售、谈判与客户服务 · Sales, negotiation & service**](studio-33.md)
