<a id="start"></a>

# 83　餐饮品牌搭建 · Food-service brand

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C1015　单品研发与餐饮菜单工程 · Menu engineering](prompts/cases-36.md#c1015)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-36.md#c1015)

> 依[成本与销量]按受欢迎度和单份贡献分类，给菜单调整理由。
>
> Group [menu items] by popularity and contribution. Justify changes.

**[C1024　移动餐车与市集经营 · Food truck operations](prompts/cases-36.md#c1024)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-36.md#c1024)

> 按[市集摊位]给出品速度假设、缺货替代和收档复盘题。
>
> Estimate throughput, substitutions and closing checks for [stall].

[61–90 总目录 · Projects](PROJECTS.md)　/　[验收 · Test](#check)　/　[课程 · Courses](#study)　/　[术语菜单 · Menu](#menu)

**验证一份午间外带菜单 · Test a lunch takeaway concept**

17 个小分区 · units　/　127 张图解卡 · illustrated cards　/　[83.01–83.14](cards-83-1.md) · [83.15–83.17](cards-83-2.md)

## 从零到交付 · From scratch to handover

1. **备料 · Prepare**　写三款菜品的卖点、份量依据、配料来源和待确认事项。<br>
   Draft three menu items with benefits, portion basis, ingredient provenance and open questions.

2. **试作 · Prototype**　用纸面订单模拟从点餐到取餐，按份计算已知成本，记录排队与漏单。<br>
   Simulate ordering through pickup. Calculate known cost per portion and log waits and omissions.

3. **测试 · Test**　十分钟内到十二单，检查首个拥堵点。资料缺页时标为待核，不猜配料或过敏原。<br>
   Run twelve orders in ten minutes. Locate the first bottleneck. Mark missing ingredient or allergen evidence as unknown.

4. **交付 · Deliver**　品牌简报、试菜单、成本卡、服务走查和当地专业复核清单<br>
   brand brief, trial menu, costing cards, service walkthrough and local review list

## 三档项目提示词 · Project prompts

**初阶 · Beginner**　我是新手，想验证一份午间外带菜单。写三款菜品的卖点、份量依据、配料来源和待确认事项。带我做第一个样例，标出需要我提供的材料。

I am new to this. Help me with this goal — Test a lunch takeaway concept. Draft three menu items with benefits, portion basis, ingredient provenance and open questions. Walk through the first example and identify inputs I need to supply.

**中阶 · Intermediate**　根据[我的初稿]，用纸面订单模拟从点餐到取餐，按份计算已知成本，记录排队与漏单。逐步列出输入、操作、预期结果，说明哪一步能交给别人独立试用。

Use [my draft]. Simulate ordering through pickup. Calculate known cost per portion and log waits and omissions. List inputs, actions and expected results. Identify when an independent tester can start.

**高阶 · Advanced**　你是餐饮运营经理，请复核[试作与原始记录]。十分钟内到十二单，检查首个拥堵点。资料缺页时标为待核，不猜配料或过敏原。再考虑一个变化——十分钟来十二单，打包台每分钟最多一单。解释为什么这样测试，区分预测和实测，列出通过、返工或暂停的依据。验收材料包括品牌简报、试菜单、成本卡、服务走查和当地专业复核清单。

Act as a food service manager. Review [prototype and raw notes]. Run twelve orders in ten minutes. Locate the first bottleneck. Mark missing ingredient or allergen evidence as unknown. Add a stress case — Twelve orders arrive in ten minutes with one packing slot per minute. Justify the test, separate predictions from observations and define acceptance, revision and stop criteria. Review brand brief, trial menu, costing cards, service walkthrough and local review list.

**专业判断 · Professional reasoning**　平均产能只能给出下界。集中到达和上游延误都会拉长实际等待。

Average capacity gives a bound. Bursts and upstream delays can increase waits.

<a id="check"></a>

## 换一个条件 · Change one condition

**练习情境 · Scenario**　十分钟来十二单，打包台每分钟最多一单 · Twelve orders arrive in ten minutes with one packing slot per minute

<details><summary>先自己推演，再看参考答案 · Try first, then reveal the worked answer</summary>

从空队列开始，最多打包十单，至少两单未完。画到达时间表再估等待。

Starting empty, at most ten finish and at least two remain. Plot arrivals before estimating waits.

**为什么 · Why**　平均产能只能给出下界。集中到达和上游延误都会拉长实际等待。 · Average capacity gives a bound. Bursts and upstream delays can increase waits.

</details>

<a id="study"></a>

## 课程与论文怎样改变做法 · From teaching and research to practice

- [康奈尔大学餐饮菜单优化 · Cornell menu optimisation](https://ecornell.cornell.edu/courses/hospitality-and-foodservice-management/optimizing-your-food-and-beverage-menu/)
- [康奈尔大学 · 烹饪科学课程 / Cornell University · Culinary science](https://ecornell.cornell.edu/courses/food-and-plant-science/culinary-science-essentials/)
- [康奈尔大学 · 特别活动管理课程 / Cornell University · Special events course](https://ecornell.cornell.edu/courses/hospitality-and-foodservice-management/adding-value-with-special-events/)

结合菜单价值分析、厨房记录和到店顺序。每道菜同时记录出品耗时、每份成本、余量和顾客是否看懂描述。

Combine menu analysis, kitchen records and service sequence. Track time, portion cost, surplus and customer comprehension per item.

**[P83](PROJECT-RESEARCH.md#p83)** · [Synergy in messaging: A multi-component approach reduces food Waste in German cafeterias](https://doi.org/10.1016/j.resconrec.2025.108599) · Resources, Conservation and Recycling · 2026

德国食堂研究将近四万次餐盘观察与问卷结合，比较不同信息干预。分开记录餐盘剩余和备料损耗，场所差异限制了外推。

A German canteen study combines nearly 40,000 tray observations with surveys of messaging interventions. Separate plate waste and prep losses. Context limits transfer.

**对读 · Compare**　[R44 家庭食物浪费 · Household food waste](STUDIO-RESEARCH.md#r44)　·　[R35 节庆记忆 · Festival memory](STUDIO-RESEARCH.md#r35)　·　[R67 新鲜度信息 · Freshness information](STUDIO-RESEARCH.md#r67)

<a id="menu"></a>

## 术语菜单 · Unit and term menu

沿上面的四步完成首版。按需求选下方专题。点击术语打开图、白话解释、三档提示词和判断依据。<br>
Build a first version in the four steps above. Pick relevant units below. Each linked card includes a diagram, definition, prompts and reasoning.

[83.01 就餐场景 · Meal context](#s01) · [83.02 品牌和菜单 · Brand and menu](#s02) · [83.03 原料规格与替代 · Ingredients](#s03) · [83.04 标准化与份量 · Standardisation](#s04) · [83.05 刀工与形状 · Cuts and shapes](#s05) · [83.06 工艺比较 · Methods](#s06) · [83.07 质地与风味 · Flavour study](#s07) · [83.08 工位与排程 · Station planning](#s08) · [83.09 食材成本 · Ingredient costing](#s09) · [83.10 销量和贡献 · Menu economics](#s10) · [83.11 采购与备料 · Sourcing and prep](#s11) · [83.12 组合与包装 · Assembly and packaging](#s12) · [83.13 餐品图与文案 · Menu imagery](#s13) · [83.14 接单与交付 · Order handoff](#s14) · [83.15 高峰和缺货 · Peak demand](#s15) · [83.16 试卖与差评 · Trial and feedback](#s16) · [83.17 收档和调整 · Close and revise](#s17)

<a id="s01"></a>

### 83.01　就餐场景 · Meal context

**作业 · Evidence**　午间顾客任务卡 · lunch task

用“目标人群”完成午间顾客任务卡，再用“问题频率”指出一处需要复查的决定。

Use target audience to produce this evidence — lunch task. Use problem frequency to flag one decision for review.

[目标人群 · Target audience](cards-83-1.md#30-04)　·　[理想客户画像（ICP） · Ideal customer profile](cards-83-1.md#05-03)　·　[问题访谈 · Problem interview](cards-83-1.md#o13-1)　·　[触发事件 · Trigger event](cards-83-1.md#o13-34)　·　[问题频率 · Problem frequency](cards-83-1.md#o13-35)

<a id="s02"></a>

### 83.02　品牌和菜单 · Brand and menu

**作业 · Evidence**　三款菜单稿 · menu draft

用“品牌名”完成三款菜单稿，再用“行动号召”指出一处需要复查的决定。

Use brand name to produce this evidence — menu draft. Use call to action · CTA to flag one decision for review.

[品牌名 · Brand name](cards-83-1.md#30-01)　·　[品牌故事 · Brand story](cards-83-1.md#30-02)　·　[语气指南 · Tone guide](cards-83-1.md#30-03)　·　[字重 · Font weight](cards-83-1.md#01-05)　·　[信息层级 · Visual hierarchy](cards-83-1.md#o2-4)　·　[行动号召 · Call to action · CTA](cards-83-1.md#o2-9)

<a id="s03"></a>

### 83.03　原料规格与替代 · Ingredients

**作业 · Evidence**　缺项和替代清单 · ingredient gaps

用“备料清单”完成缺项和替代清单，再用“过敏原声明”指出一处需要复查的决定。

Use prep list to produce this evidence — ingredient gaps. Use allergen statement to flag one decision for review.

[备料清单 · Prep list](cards-83-1.md#44-01)　·　[食材功能替代 · Functional ingredient substitution](cards-83-1.md#44-06)　·　[技术规格书 · Technical specification](cards-83-1.md#36-01)　·　[资质核查 · Qualification check](cards-83-1.md#36-02)　·　[双源策略 · Dual sourcing](cards-83-1.md#36-11)　·　[批次号 · Lot number](cards-83-1.md#58-11)　·　[过敏原声明 · Allergen statement](cards-83-1.md#58-12)

<a id="s04"></a>

### 83.04　标准化与份量 · Standardisation

**作业 · Evidence**　单份与批量换算表 · yield table

用“标准配方卡”完成单份与批量换算表，再用“份量系数”指出一处需要复查的决定。

Use standard recipe card to produce this evidence — yield table. Use portion factor to flag one decision for review.

[标准配方卡 · Standard recipe card](cards-83-1.md#t83-01)　·　[备料 · Mise en place](cards-83-1.md#o21-1)　·　[份量控制 · Portion control](cards-83-1.md#o21-5)　·　[分餐 · Individual portioning](cards-83-1.md#o21-12)　·　[出成率 · Yield percentage](cards-83-1.md#o21-22)　·　[毛料 · As-purchased weight](cards-83-1.md#o21-28)　·　[分量换算 · Recipe scaling](cards-83-1.md#o21-32)　·　[修整 · Trimming](cards-83-1.md#o21-42)　·　[份量系数 · Portion factor](cards-83-1.md#o21-80)

<a id="s05"></a>

### 83.05　刀工与形状 · Cuts and shapes

**作业 · Evidence**　规格切面图 · cut shapes

用“刀工”完成规格切面图，再用“刨丝”指出一处需要复查的决定。

Use knife cuts to produce this evidence — cut shapes. Use grating to flag one decision for review.

[刀工 · Knife cuts](cards-83-1.md#o21-3)　·　[切片厚度 · Slice thickness](cards-83-1.md#o21-6)　·　[切丝 · Julienne](cards-83-1.md#o21-23)　·　[切丁 · Dice](cards-83-1.md#o21-33)　·　[细丁 · Brunoise](cards-83-1.md#o21-34)　·　[粗条 · Batonnet](cards-83-1.md#o21-35)　·　[滚刀块 · Roll cut](cards-83-1.md#o21-36)　·　[斜切片 · Bias slice](cards-83-1.md#o21-37)　·　[半月片 · Half-moon slice](cards-83-1.md#o21-38)　·　[切末 · Mince](cards-83-1.md#o21-39)　·　[叶菜切带 · Chiffonade](cards-83-1.md#o21-40)　·　[刨丝 · Grating](cards-83-1.md#o21-41)

[↑ 菜单 · Menu](#menu)

<a id="s06"></a>

### 83.06　工艺比较 · Methods

**作业 · Evidence**　工序对照样本 · method samples

用“烹调方法”完成工序对照样本，再用“炒软”指出一处需要复查的决定。

Use cooking method to produce this evidence — method samples. Use sweating to flag one decision for review.

[烹调方法 · Cooking method](cards-83-1.md#o21-4)　·　[下锅顺序 · Cooking sequence](cards-83-1.md#o21-7)　·　[吸水性 · Absorption](cards-83-1.md#o21-11)　·　[焯水 · Blanching](cards-83-1.md#o21-43)　·　[过凉 · Shocking](cards-83-1.md#o21-44)　·　[蒸 · Steaming](cards-83-1.md#o21-45)　·　[煮沸 · Boiling](cards-83-1.md#o21-46)　·　[微沸 · Simmering](cards-83-1.md#o21-47)　·　[焖 · Covered low-heat cooking](cards-83-1.md#o21-48)　·　[炖 · Stewing](cards-83-1.md#o21-49)　·　[煨 · Gentle slow cooking](cards-83-1.md#o21-50)　·　[煸炒 · Sautéing](cards-83-1.md#o21-51)　·　[爆炒 · High-heat stir-frying](cards-83-1.md#o21-52)　·　[煎 · Pan-frying](cards-83-1.md#o21-53)　·　[干煸 · Dry-frying](cards-83-1.md#o21-54)　·　[烘烤 · Roasting](cards-83-1.md#o21-55)　·　[上火炙烤 · Broiling](cards-83-1.md#o21-56)　·　[炒软 · Sweating](cards-83-1.md#o21-57)

<a id="s07"></a>

### 83.07　质地与风味 · Flavour study

**作业 · Evidence**　风味比较表 · flavour notes

用“风味平衡”完成风味比较表，再用“挂勺”指出一处需要复查的决定。

Use flavor balance to produce this evidence — flavour notes. Use coating consistency to flag one decision for review.

[风味平衡 · Flavor balance](cards-83-1.md#44-05)　·　[调味浓度 · Seasoning concentration](cards-83-1.md#o21-9)　·　[收汁 · Reduction](cards-83-1.md#o21-16)　·　[校味 · Final seasoning check](cards-83-1.md#o21-31)　·　[美拉德反应 · Maillard reaction](cards-83-1.md#o21-58)　·　[焦糖化 · Caramelization](cards-83-1.md#o21-59)　·　[乳化 · Emulsification](cards-83-1.md#o21-60)　·　[破乳 · Emulsion breaking](cards-83-1.md#o21-61)　·　[乳化剂 · Emulsifier](cards-83-1.md#o21-62)　·　[油醋汁 · Vinaigrette](cards-83-1.md#o21-63)　·　[酸度平衡 · Acid balance](cards-83-1.md#o21-64)　·　[鲜味 · Umami](cards-83-1.md#o21-65)　·　[香味底料 · Aromatics](cards-83-1.md#o21-66)　·　[刮锅溶汁 · Deglazing](cards-83-1.md#o21-67)　·　[糊化 · Gelatinization](cards-83-1.md#o21-68)　·　[挂勺 · Coating consistency](cards-83-1.md#o21-69)

<a id="s08"></a>

### 83.08　工位与排程 · Station planning

**作业 · Evidence**　十二单排队图 · order queue

用“出餐时长”完成十二单排队图，再用“错峰用具”指出一处需要复查的决定。

Use ticket time to produce this evidence — order queue. Use equipment scheduling to flag one decision for review.

[出餐时长 · Ticket time](cards-83-1.md#t83-03)　·　[出餐顺序 · Service sequence](cards-83-1.md#o21-10)　·　[并行工序 · Parallel tasks](cards-83-1.md#o21-14)　·　[关键路径 · Critical path](cards-83-1.md#o21-24)　·　[主动工时 · Active time](cards-83-1.md#o21-74)　·　[被动工时 · Passive time](cards-83-1.md#o21-75)　·　[工序依赖 · Task dependency](cards-83-1.md#o21-76)　·　[批量备餐 · Batch preparation](cards-83-1.md#o21-77)　·　[出菜窗口 · Serving window](cards-83-1.md#o21-78)　·　[错峰用具 · Equipment scheduling](cards-83-1.md#o21-79)

<a id="s09"></a>

### 83.09　食材成本 · Ingredient costing

**作业 · Evidence**　每份已知成本 · known unit cost

用“食材成本率”完成每份已知成本，再用“分摊基础”指出一处需要复查的决定。

Use food cost percentage to produce this evidence — known unit cost. Use allocation base to flag one decision for review.

[食材成本率 · Food cost percentage](cards-83-1.md#t83-04)　·　[单份成本 · Cost per serving](cards-83-1.md#44-10)　·　[重量损耗率 · Shrinkage rate](cards-83-1.md#58-09)　·　[分摊基础 · Allocation base](cards-83-1.md#53-08)

<a id="s10"></a>

### 83.10　销量和贡献 · Menu economics

**作业 · Evidence**　销量与贡献四象限 · menu matrix

用“菜单工程”完成销量与贡献四象限，再用“平台佣金”指出一处需要复查的决定。

Use menu engineering to produce this evidence — menu matrix. Use platform commission to flag one decision for review.

[菜单工程 · Menu engineering](cards-83-1.md#t83-02)　·　[边际贡献 · Contribution margin](cards-83-1.md#05-07)　·　[价格锚点 · Price anchor](cards-83-1.md#05-08)　·　[盈亏平衡点 · Break-even point](cards-83-1.md#53-09)　·　[平台佣金 · Platform commission](cards-83-1.md#32-09)

[↑ 菜单 · Menu](#menu)

<a id="s11"></a>

### 83.11　采购与备料 · Sourcing and prep

**作业 · Evidence**　批次与余量表 · batch balances

用“交货承诺”完成批次与余量表，再用“预订单”指出一处需要复查的决定。

Use delivery commitment to produce this evidence — batch balances. Use preorder to flag one decision for review.

[交货承诺 · Delivery commitment](cards-83-1.md#36-04)　·　[安全库存 · Safety stock](cards-83-1.md#36-05)　·　[账实差异 · Book-to-stock variance](cards-83-1.md#36-07)　·　[先进先出 · First in first out](cards-83-1.md#44-02)　·　[预订单 · Preorder](cards-83-1.md#58-13)

<a id="s12"></a>

### 83.12　组合与包装 · Assembly and packaging

**作业 · Evidence**　装盒顺序图 · packing order

用“临上桌组合”完成装盒顺序图，再用“包装清单”指出一处需要复查的决定。

Use final assembly to produce this evidence — packing order. Use package contents to flag one decision for review.

[临上桌组合 · Final assembly](cards-83-1.md#o21-17)　·　[分开摆放 · Component separation](cards-83-1.md#o21-18)　·　[色彩分区 · Color blocking](cards-83-1.md#o21-19)　·　[干湿搭配 · Moisture balance](cards-83-1.md#o21-21)　·　[装盘 · Plating](cards-83-1.md#o21-27)　·　[点缀 · Garnish](cards-83-1.md#o21-73)　·　[刀模线 · Dieline](cards-83-1.md#01-02)　·　[包装清单 · Package contents](cards-83-1.md#o15-30)

<a id="s13"></a>

### 83.13　餐品图与文案 · Menu imagery

**作业 · Evidence**　成品和描述对照 · photo and description

用“主光方位”完成成品和描述对照，再用“场景图”指出一处需要复查的决定。

Use key light position to produce this evidence — photo and description. Use lifestyle image to flag one decision for review.

[主光方位 · Key light position](cards-83-1.md#12-05)　·　[食物温度 · Food temperature](cards-83-1.md#12-06)　·　[白平衡 · White balance](cards-83-1.md#12-12)　·　[主张佐证 · Claim substantiation](cards-83-1.md#o15-10)　·　[描述性标题 · Descriptive title](cards-83-1.md#o15-13)　·　[主图 · Hero image](cards-83-1.md#o15-59)　·　[场景图 · Lifestyle image](cards-83-1.md#o15-60)

<a id="s14"></a>

### 83.14　接单与交付 · Order handoff

**作业 · Evidence**　票号到取餐记录 · ticket history

用“结账流程”完成票号到取餐记录，再用“排班表”指出一处需要复查的决定。

Use checkout to produce this evidence — ticket history. Use shift schedule to flag one decision for review.

[结账流程 · Checkout](cards-83-1.md#t71-02)　·　[订单履约 · Order fulfilment](cards-83-1.md#t71-05)　·　[时效承诺 · Service level](cards-83-1.md#36-10)　·　[排班表 · Shift schedule](cards-83-1.md#35-09)

<a id="s15"></a>

### 83.15　高峰和缺货 · Peak demand

**作业 · Evidence**　暂停接单条件 · pause criteria

用“资源冲突”完成暂停接单条件，再用“库存预留”指出一处需要复查的决定。

Use resource conflict to produce this evidence — pause criteria. Use stock reservation to flag one decision for review.

[资源冲突 · Resource conflict](cards-83-2.md#21-05)　·　[应急预案 · Contingency plan](cards-83-2.md#35-10)　·　[升级路径 · Escalation path](cards-83-2.md#33-12)　·　[库存预留 · Stock reservation](cards-83-2.md#t71-03)

[↑ 菜单 · Menu](#menu)

<a id="s16"></a>

### 83.16　试卖与差评 · Trial and feedback

**作业 · Evidence**　意见分类表 · feedback categories

用“试点”完成意见分类表，再用“反馈聚类”指出一处需要复查的决定。

Use pilot to produce this evidence — feedback categories. Use feedback clustering to flag one decision for review.

[试点 · Pilot](cards-83-2.md#t81-02)　·　[差评关键词 · Negative review keywords](cards-83-2.md#32-12)　·　[反馈聚类 · Feedback clustering](cards-83-2.md#05-16)

<a id="s17"></a>

### 83.17　收档和调整 · Close and revise

**作业 · Evidence**　剩余与损耗分表 · waste split

用“日结”完成剩余与损耗分表，再用“工作规程”指出一处需要复查的决定。

Use end-of-day close to produce this evidence — waste split. Use work procedure to flag one decision for review.

[日结 · End-of-day close](cards-83-2.md#t82-04)　·　[剩余量记录 · Plate waste tracking](cards-83-2.md#o21-20)　·　[计划、执行、检查、处理循环 · Plan–Do–Check–Act (PDCA)](cards-83-2.md#42-13)　·　[工作规程 · Work procedure](cards-83-2.md#23-12)

## 交付前 · Before handover

请另一人只看交付包，重做“十分钟来十二单，打包台每分钟最多一单”这一题。记录实际结果、未解决的风险、负责人和下一次检查日期。

Give another reader only the handover package. Ask them to repeat “Twelve orders arrive in ten minutes with one packing slot per minute”. Record observations, unresolved risks, owners and next review date.

[82　实体店开设与运营 · Physical retail](project-82.md) · [84　独立产品设计与量产 · Product design and manufacturing](project-84.md)　·　[总目录 · Projects](PROJECTS.md)
