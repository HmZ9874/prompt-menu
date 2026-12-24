<a id="start"></a>

# 82　实体店开设与运营 · Physical retail

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C753　美发沙龙开业与预约经营 · Hair salon launch](prompts/cases-17.md#c753)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-17.md#c753)

> 按[项目时长和工位]列预约间隔、延误通知和复约问句。
>
> Use [durations and stations] for booking gaps, delays and rebooking.

**[C778　无人零售与智能售货柜 · Unattended retail](prompts/cases-19.md#c778)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-19.md#c778)

> 给[无人售货柜]写扣款未出货、缺货和现场求助提示。
>
> Write charge errors, stockouts and support prompts for [vending unit].

**[C779　快闪店与短期商业验证 · Pop-up retail](prompts/cases-19.md#c779)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-19.md#c779)

> 为[快闪店]写短期客流假设、日销测试与撤场条件。
>
> Specify traffic assumptions, daily sales tests and closure conditions for [pop-up].

**[C781　独立书店与读者活动 · Independent bookshop](prompts/cases-19.md#c781)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-19.md#c781)

> 用[读者画像]写选书理由、退书触发条件和阅读活动主题。
>
> Suggest titles, returns criteria and events for [reader profiles].

**[C782　花店订阅与损耗控制 · Florist subscription service](prompts/cases-19.md#c782)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-19.md#c782)

> 以[花材库存]写订阅替代规则、损耗提示与顾客确认语。
>
> Specify substitutions, spoilage notes and confirmations from [flower stock].

**[C783　洗衣护理与取送服务 · Laundry pickup service](prompts/cases-19.md#c783)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-19.md#c783)

> 按[衣物标签]写接收检查、原有污损和取送交接确认。
>
> Use [care labels] for intake, prior damage and pickup confirmation.

**[C797　小店转让与经营交接 · Small-business transfer](prompts/cases-20.md#c797)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-20.md#c797)

> 按[店铺交接]核对库存、储值余额和未兑现承诺。
>
> Reconcile stock, credits and commitments in [store transfer].

**[C1094　宠物服务门店运营 · Pet service business](prompts/cases-41.md#c1094)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-41.md#c1094)

> 按[服务范围]写宠物接收、主人确认和拒接说明。
>
> Use [scope] to draft pet intake, consent and referral messages.

[61–90 总目录 · Projects](PROJECTS.md)　/　[验收 · Test](#check)　/　[课程 · Courses](#study)　/　[术语菜单 · Menu](#menu)

**开一间周末快闪文具店 · Plan a weekend stationery pop-up**

17 个小分区 · units　/　91 张图解卡 · illustrated cards　/　[82.01–82.17](cards-82-1.md)

## 从零到交付 · From scratch to handover

1. **备料 · Prepare**　对两处候选点按同一时段计数。标入口、展示、收银与退换位置。<br>
   Count two sites at matched times. Map entry, shelves, checkout and returns.

2. **试作 · Prototype**　用十个虚构货号演练开店、销售、补货和关账。用纸卡代替实物与现金。<br>
   Rehearse opening, sales, replenishment and close with ten mock SKUs and paper tokens.

3. **测试 · Test**　同一访客两次进店并退回一件。分别核查独立访客、交易笔数和剩余库存。<br>
   One visitor enters twice and returns one item. Reconcile unique visitors, transactions and stock.

4. **交付 · Deliver**　选址表、布局图、试营业记录、交班单、证照待核清单和日结表<br>
   site comparison, floor plan, trial log, handover, permit questions and daily close

## 三档项目提示词 · Project prompts

**初阶 · Beginner**　我是新手，想开一间周末快闪文具店。对两处候选点按同一时段计数。标入口、展示、收银与退换位置。带我做第一个样例，标出需要我提供的材料。

I am new to this. Help me with this goal — Plan a weekend stationery pop-up. Count two sites at matched times. Map entry, shelves, checkout and returns. Walk through the first example and identify inputs I need to supply.

**中阶 · Intermediate**　根据[我的初稿]，用十个虚构货号演练开店、销售、补货和关账。用纸卡代替实物与现金。逐步列出输入、操作、预期结果，说明哪一步能交给别人独立试用。

Use [my draft]. Rehearse opening, sales, replenishment and close with ten mock SKUs and paper tokens. List inputs, actions and expected results. Identify when an independent tester can start.

**高阶 · Advanced**　你是店长，请复核[试作与原始记录]。同一访客两次进店并退回一件。分别核查独立访客、交易笔数和剩余库存。再考虑一个变化——同一时段 100 人次路过，20 人次进店，含一人重入。解释为什么这样测试，区分预测和实测，列出通过、返工或暂停的依据。验收材料包括选址表、布局图、试营业记录、交班单、证照待核清单和日结表。

Act as a store manager. Review [prototype and raw notes]. One visitor enters twice and returns one item. Reconcile unique visitors, transactions and stock. Add a stress case — 100 passes, 20 entries, one repeat entry. Justify the test, separate predictions from observations and define acceptance, revision and stop criteria. Review site comparison, floor plan, trial log, handover, permit questions and daily close.

**专业判断 · Professional reasoning**　人和人次是两种统计单位。分母没有去重时不能推算独立人群的转化率。

People and events differ. A denominator of passes cannot yield conversion by unique person.

<a id="check"></a>

## 换一个条件 · Change one condition

**练习情境 · Scenario**　同一时段 100 人次路过，20 人次进店，含一人重入 · 100 passes, 20 entries, one repeat entry

<details><summary>先自己推演，再看参考答案 · Try first, then reveal the worked answer</summary>

按人次算进店率为 20%。可确认的独立进店者为 19 人，独立路人总数未知。

Entry rate is 20% by event. Count 19 distinct entrants. Unique passers-by remain unknown.

**为什么 · Why**　人和人次是两种统计单位。分母没有去重时不能推算独立人群的转化率。 · People and events differ. A denominator of passes cannot yield conversion by unique person.

</details>

<a id="study"></a>

## 课程与论文怎样改变做法 · From teaching and research to practice

- [宾夕法尼亚大学沃顿商学院营销分析 · Wharton marketing analytics](https://executiveeducation.wharton.upenn.edu/for-individuals/all-programs/marketing-analytics-data-tools-and-techniques/)
- [康奈尔大学 · 特别活动管理课程 / Cornell University · Special events course](https://ecornell.cornell.edu/courses/hospitality-and-foodservice-management/adding-value-with-special-events/)
- [麻省理工学院 · 城市设计现场观察课 / MIT · Urban design field observation](https://ocw.mit.edu/courses/11-328j-urban-design-skills-observing-interpreting-and-representing-the-city-fall-2004/)

把顾客分析和现场服务连接起来。同一时段记录路过、进店、结账三个计数，再标注动线和活动日期。

Link customer analytics to service. Count passersby, entries and purchases over the same window and map paths and event dates.

**[P82](PROJECT-RESEARCH.md#p82)** · [Proximity Dimensions and Retail Location Choice: Evidence from Urban Supermarkets in Tangier, Morocco](https://www.mdpi.com/2413-8851/10/4/181) · Urban Science · 2026 · [DOI](https://doi.org/10.3390/urbansci10040181)

丹吉尔超市选址研究讨论多维邻近性。将步行时间与主观便利分开问。城市样本和业态不同，不能照搬门店半径。

A Tangier supermarket study examines dimensions of proximity. Separate walking time and perceived convenience. A different city and format need local evidence.

**对读 · Compare**　[R35 节庆记忆 · Festival memory](STUDIO-RESEARCH.md#r35)　·　[R68 活动质量维度 · Event quality](STUDIO-RESEARCH.md#r68)　·　[R57 街道实测与感知 · Street use and perception](STUDIO-RESEARCH.md#r57)

<a id="menu"></a>

## 术语菜单 · Unit and term menu

沿上面的四步完成首版。按需求选下方专题。点击术语打开图、白话解释、三档提示词和判断依据。<br>
Build a first version in the four steps above. Pick relevant units below. Each linked card includes a diagram, definition, prompts and reasoning.

[82.01 商圈与客群 · Catchment](#s01) · [82.02 现场人流 · Foot traffic](#s02) · [82.03 铺位和条款 · Site selection](#s03) · [82.04 开业预算 · Opening budget](#s04) · [82.05 定位和招牌 · Positioning and signage](#s05) · [82.06 选品与组合 · Assortment](#s06) · [82.07 询价与进货 · Sourcing](#s07) · [82.08 动线和可达性 · Access and flow](#s08) · [82.09 陈列与货架 · Merchandising](#s09) · [82.10 库存与补货 · Stock control](#s10) · [82.11 排班与迎宾 · Staffing](#s11) · [82.12 标价、组合与赠品 · Prices and promotions](#s12) · [82.13 试营业 · Pilot opening](#s13) · [82.14 结账与退货 · Checkout and returns](#s14) · [82.15 日结与盘点 · Close and count](#s15) · [82.16 复购和反馈 · Repeat purchase](#s16) · [82.17 撤店与复盘 · Teardown and review](#s17)

<a id="s01"></a>

### 82.01　商圈与客群 · Catchment

**作业 · Evidence**　两个候选点步行图 · walking maps

用“商圈”完成两个候选点步行图，再用“目标人群”指出一处需要复查的决定。

Use catchment area to produce this evidence — walking maps. Use target audience to flag one decision for review.

[商圈 · Catchment area](cards-82-1.md#t82-01)　·　[街道界面 · Street frontage](cards-82-1.md#57-11)　·　[过街设施 · Crossing facility](cards-82-1.md#57-12)　·　[直线距离 · Straight-line distance](cards-82-1.md#x57-3a)　·　[步行距离 · Walking distance](cards-82-1.md#x57-3b)　·　[目标人群 · Target audience](cards-82-1.md#30-04)

<a id="s02"></a>

### 82.02　现场人流 · Foot traffic

**作业 · Evidence**　分时计数表 · traffic counts

用“进店率”完成分时计数表，再用“混杂变量”指出一处需要复查的决定。

Use entry rate to produce this evidence — traffic counts. Use confounding variable to flag one decision for review.

[进店率 · Entry rate](cards-82-1.md#t82-02)　·　[客流计数 · Footfall count](cards-82-1.md#35-11)　·　[指标口径 · Metric definition](cards-82-1.md#38-01)　·　[样本量 · Sample size](cards-82-1.md#38-09)　·　[混杂变量 · Confounding variable](cards-82-1.md#38-10)

<a id="s03"></a>

### 82.03　铺位和条款 · Site selection

**作业 · Evidence**　交接条件清单 · site checks

用“房源台账”完成交接条件清单，再用“押金条款”指出一处需要复查的决定。

Use listing log to produce this evidence — site checks. Use deposit clause to flag one decision for review.

[房源台账 · Listing log](cards-82-1.md#43-02)　·　[租约条款 · Lease terms](cards-82-1.md#43-03)　·　[交接清单 · Handover checklist](cards-82-1.md#43-04)　·　[开间与进深 · Bay width and depth](cards-82-1.md#43-05)　·　[权利义务清单 · Rights and obligations matrix](cards-82-1.md#54-01)　·　[履约期限 · Performance deadline](cards-82-1.md#54-03)　·　[押金条款 · Deposit clause](cards-82-1.md#54-04)

<a id="s04"></a>

### 82.04　开业预算 · Opening budget

**作业 · Evidence**　周末固定开支表 · fixed costs

用“活动预算”完成周末固定开支表，再用“变动成本”指出一处需要复查的决定。

Use event budget to produce this evidence — fixed costs. Use variable cost to flag one decision for review.

[活动预算 · Event budget](cards-82-1.md#35-01)　·　[资金缺口 · Cash shortfall](cards-82-1.md#53-06)　·　[预算差异 · Budget variance](cards-82-1.md#53-07)　·　[盈亏平衡点 · Break-even point](cards-82-1.md#53-09)　·　[固定成本 · Fixed cost](cards-82-1.md#x53-3a)　·　[变动成本 · Variable cost](cards-82-1.md#x53-3b)

<a id="s05"></a>

### 82.05　定位和招牌 · Positioning and signage

**作业 · Evidence**　远距招牌试读 · sign test

用“品牌名”完成远距招牌试读，再用“对比度”指出一处需要复查的决定。

Use brand name to produce this evidence — sign test. Use contrast ratio to flag one decision for review.

[品牌名 · Brand name](cards-82-1.md#30-01)　·　[品牌故事 · Brand story](cards-82-1.md#30-02)　·　[远距识别 · Distance recognition](cards-82-1.md#o3-1)　·　[标志保护区 · Clear space](cards-82-1.md#o3-3)　·　[反白标志 · Reversed logo](cards-82-1.md#o3-9)　·　[最小使用尺寸 · Minimum size](cards-82-1.md#o3-25)　·　[对比度 · Contrast ratio](cards-82-1.md#56-07)

[↑ 菜单 · Menu](#menu)

<a id="s06"></a>

### 82.06　选品与组合 · Assortment

**作业 · Evidence**　十个试售货号 · ten trial items

用“类目映射”完成十个试售货号，再用“ABC分类”指出一处需要复查的决定。

Use category mapping to produce this evidence — ten trial items. Use ABC classification to flag one decision for review.

[类目映射 · Category mapping](cards-82-1.md#32-02)　·　[SKU · Stock keeping unit](cards-82-1.md#32-03)　·　[必填属性 · Required attributes](cards-82-1.md#32-04)　·　[动销率（按款） · Active SKU share](cards-82-1.md#x32-2a)　·　[售罄率（按件） · Sell-through rate](cards-82-1.md#x32-2b)　·　[ABC分类 · ABC classification](cards-82-1.md#36-06)

<a id="s07"></a>

### 82.07　询价与进货 · Sourcing

**作业 · Evidence**　交期与报价比较 · quotes and dates

用“采购规格书”完成交期与报价比较，再用“交货计划”指出一处需要复查的决定。

Use purchase specification to produce this evidence — quotes and dates. Use delivery schedule to flag one decision for review.

[采购规格书 · Purchase specification](cards-82-1.md#x36-1a)　·　[询价单 · Request for quotation](cards-82-1.md#x36-1b)　·　[合格供应商名录 · Approved supplier list](cards-82-1.md#x36-2a)　·　[潜在供应商池 · Potential supplier pool](cards-82-1.md#x36-2b)　·　[采购订单 · Purchase order](cards-82-1.md#x36-4a)　·　[交货计划 · Delivery schedule](cards-82-1.md#x36-4b)

<a id="s08"></a>

### 82.08　动线和可达性 · Access and flow

**作业 · Evidence**　入口到退换处路径 · return route

用“动线”完成入口到退换处路径，再用“无障碍设计”指出一处需要复查的决定。

Use guest flow to produce this evidence — return route. Use accessible design to flag one decision for review.

[动线 · Guest flow](cards-82-1.md#35-03)　·　[展位图 · Booth layout plan](cards-82-1.md#35-07)　·　[动线 · Circulation path](cards-82-1.md#43-06)　·　[路线提示 · Route cues](cards-82-1.md#56-11)　·　[无障碍设计 · Accessible design](cards-82-1.md#55-12)

<a id="s09"></a>

### 82.09　陈列与货架 · Merchandising

**作业 · Evidence**　货架正面图 · shelf elevation

用“陈列面”完成货架正面图，再用“台面高度”指出一处需要复查的决定。

Use facings to produce this evidence — shelf elevation. Use countertop height to flag one decision for review.

[陈列面 · Facings](cards-82-1.md#t82-03)　·　[端架 · End cap](cards-82-1.md#35-12)　·　[排品顺序 · Product sequence](cards-82-1.md#32-13)　·　[色温 · Color temperature](cards-82-1.md#43-08)　·　[台面高度 · Countertop height](cards-82-1.md#43-09)

<a id="s10"></a>

### 82.10　库存与补货 · Stock control

**作业 · Evidence**　补货卡 · reorder card

用“安全库存”完成补货卡，再用“随机存储”指出一处需要复查的决定。

Use safety stock to produce this evidence — reorder card. Use random storage to flag one decision for review.

[安全库存 · Safety stock](cards-82-1.md#36-05)　·　[需求预测 · Demand forecast](cards-82-1.md#x36-5a)　·　[补货计划 · Replenishment plan](cards-82-1.md#x36-5b)　·　[周转天数 · Days of inventory turnover](cards-82-1.md#x36-6a)　·　[呆滞库存 · Slow-moving inventory](cards-82-1.md#x36-6b)　·　[固定货位 · Fixed location](cards-82-1.md#x36-8a)　·　[随机存储 · Random storage](cards-82-1.md#x36-8b)

[↑ 菜单 · Menu](#menu)

<a id="s11"></a>

### 82.11　排班与迎宾 · Staffing

**作业 · Evidence**　高峰岗位表 · peak roster

用“分钟流程单”完成高峰岗位表，再用“带教计划”指出一处需要复查的决定。

Use rundown to produce this evidence — peak roster. Use mentorship plan to flag one decision for review.

[分钟流程单 · Rundown](cards-82-1.md#35-04)　·　[排班表 · Shift schedule](cards-82-1.md#35-09)　·　[应急预案 · Contingency plan](cards-82-1.md#35-10)　·　[迎宾话术 · Greeting script](cards-82-1.md#35-13)　·　[带教计划 · Mentorship plan](cards-82-1.md#22-05)

<a id="s12"></a>

### 82.12　标价、组合与赠品 · Prices and promotions

**作业 · Evidence**　组合价签 · bundle tags

用“边际贡献”完成组合价签，再用“件单量”指出一处需要复查的决定。

Use contribution margin to produce this evidence — bundle tags. Use units per transaction to flag one decision for review.

[边际贡献 · Contribution margin](cards-82-1.md#05-07)　·　[价格锚点 · Price anchor](cards-82-1.md#05-08)　·　[满减门槛 · Spend threshold](cards-82-1.md#32-07)　·　[赠品成本 · Gift cost](cards-82-1.md#x32-5a)　·　[客单价 · Average order value](cards-82-1.md#x32-8a)　·　[件单量 · Units per transaction](cards-82-1.md#x32-8b)

<a id="s13"></a>

### 82.13　试营业 · Pilot opening

**作业 · Evidence**　开门前走查 · opening rehearsal

用“试点”完成开门前走查，再用“验收标准”指出一处需要复查的决定。

Use pilot to produce this evidence — opening rehearsal. Use acceptance criteria to flag one decision for review.

[试点 · Pilot](cards-82-1.md#t81-02)　·　[上市节奏 · Launch cadence](cards-82-1.md#30-06)　·　[验收标准 · Acceptance criteria](cards-82-1.md#21-12)

<a id="s14"></a>

### 82.14　结账与退货 · Checkout and returns

**作业 · Evidence**　退货凭据 · return receipt

用“结账流程”完成退货凭据，再用“原始凭证”指出一处需要复查的决定。

Use checkout to produce this evidence — return receipt. Use source document to flag one decision for review.

[结账流程 · Checkout](cards-82-1.md#t71-02)　·　[部分退款 · Partial refund](cards-82-1.md#t71-04)　·　[退货原因码 · Return reason code](cards-82-1.md#32-11)　·　[原始凭证 · Source document](cards-82-1.md#53-01)

<a id="s15"></a>

### 82.15　日结与盘点 · Close and count

**作业 · Evidence**　账实差异表 · stock variance

用“日结”完成账实差异表，再用“勾稽关系”指出一处需要复查的决定。

Use end-of-day close to produce this evidence — stock variance. Use cross-check relationship to flag one decision for review.

[日结 · End-of-day close](cards-82-1.md#t82-04)　·　[账实差异 · Book-to-stock variance](cards-82-1.md#36-07)　·　[循环盘点 · Cycle counting](cards-82-1.md#x36-7a)　·　[全面盘点 · Full physical count](cards-82-1.md#x36-7b)　·　[银行对账单 · Bank statement](cards-82-1.md#53-03)　·　[未达账项 · Outstanding item](cards-82-1.md#53-04)　·　[勾稽关系 · Cross-check relationship](cards-82-1.md#53-05)

[↑ 菜单 · Menu](#menu)

<a id="s16"></a>

### 82.16　复购和反馈 · Repeat purchase

**作业 · Evidence**　回访问题 · follow-up question

用“复购周期”完成回访问题，再用“反馈聚类”指出一处需要复查的决定。

Use repurchase cycle to produce this evidence — follow-up question. Use feedback clustering to flag one decision for review.

[复购周期 · Repurchase cycle](cards-82-1.md#32-14)　·　[净推荐值 · Net promoter score](cards-82-1.md#30-15)　·　[反馈聚类 · Feedback clustering](cards-82-1.md#05-16)

<a id="s17"></a>

### 82.17　撤店与复盘 · Teardown and review

**作业 · Evidence**　撤场核对单 · teardown list

用“交付清单”完成撤场核对单，再用“经验教训库”指出一处需要复查的决定。

Use delivery checklist to produce this evidence — teardown list. Use lessons learned repository to flag one decision for review.

[交付清单 · Delivery checklist](cards-82-1.md#24-08)　·　[交接清单 · Handover checklist](cards-82-1.md#43-04)　·　[整改单 · Rectification list](cards-82-1.md#43-13)　·　[经验教训库 · Lessons learned repository](cards-82-1.md#21-13)

## 交付前 · Before handover

请另一人只看交付包，重做“同一时段 100 人次路过，20 人次进店，含一人重入”这一题。记录实际结果、未解决的风险、负责人和下一次检查日期。

Give another reader only the handover package. Ask them to repeat “100 passes, 20 entries, one repeat entry”. Record observations, unresolved risks, owners and next review date.

[81　创业项目落地 · Startup launch](project-81.md) · [83　餐饮品牌搭建 · Food-service brand](project-83.md)　·　[总目录 · Projects](PROJECTS.md)
