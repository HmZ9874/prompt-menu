<a id="start"></a>

# 71　电商独立站搭建 · E-commerce storefronts

[61–90 总目录 · Projects](PROJECTS.md)　/　[验收 · Test](#check)　/　[课程 · Courses](#study)　/　[术语菜单 · Menu](#menu)

**给手工书签做可试购的小店 · Launch a trial bookmark shop**

18 个小分区 · units　/　134 张图解卡 · illustrated cards　/　[71.01–71.15](cards-71-1.md) · [71.16–71.18](cards-71-2.md)

## 从零到交付 · From scratch to handover

1. **备料 · Prepare**　为两款书签各填尺寸、库存、价格、图片和配送限制。<br>
   Give two bookmarks dimensions, stock, prices, images and delivery limits.

2. **试作 · Prototype**　从分类页选规格，进入购物车，用测试结账完成下单和订单查询。<br>
   Choose a variant, add it to the cart and use sandbox checkout through order lookup.

3. **测试 · Test**　最后一件售出后再下单不能承诺现货。测试取消、重复通知和部分退款的账目。<br>
   Try ordering the last item twice. Reconcile cancellation, duplicate notices and a partial refund.

4. **交付 · Deliver**　可预览店铺、商品主档、测试订单、退换流程和上线前支付核验记录<br>
   store preview, catalogue, test orders, returns flow and payment readiness log

## 三档项目提示词 · Project prompts

**初阶 · Beginner**　我是新手，想给手工书签做可试购的小店。为两款书签各填尺寸、库存、价格、图片和配送限制。带我做第一个样例，标出需要我提供的材料。

I am new to this. Help me with this goal — Launch a trial bookmark shop. Give two bookmarks dimensions, stock, prices, images and delivery limits. Walk through the first example and identify inputs I need to supply.

**中阶 · Intermediate**　根据[我的初稿]，从分类页选规格，进入购物车，用测试结账完成下单和订单查询。逐步列出输入、操作、预期结果，说明哪一步能交给别人独立试用。

Use [my draft]. Choose a variant, add it to the cart and use sandbox checkout through order lookup. List inputs, actions and expected results. Identify when an independent tester can start.

**高阶 · Advanced**　你是电商运营负责人，请复核[试作与原始记录]。最后一件售出后再下单不能承诺现货。测试取消、重复通知和部分退款的账目。再考虑一个变化——实付 80 后退款 20，暂未收回实物。解释为什么这样测试，区分预测和实测，列出通过、返工或暂停的依据。验收材料包括可预览店铺、商品主档、测试订单、退换流程和上线前支付核验记录。

Act as an E-commerce manager. Review [prototype and raw notes]. Try ordering the last item twice. Reconcile cancellation, duplicate notices and a partial refund. Add a stress case — Refund 20 on 80 paid before goods return. Justify the test, separate predictions from observations and define acceptance, revision and stop criteria. Review store preview, catalogue, test orders, returns flow and payment readiness log.

**专业判断 · Professional reasoning**　资金和实物的移动时间不同。用退款自动补库存会承诺尚未取回的商品。

Money and goods move at different times. Restocking on refund can promise unavailable stock.

<a id="check"></a>

## 换一个条件 · Change one condition

**练习情境 · Scenario**　实付 80 后退款 20，暂未收回实物 · Refund 20 on 80 paid before goods return

<details><summary>先自己推演，再看参考答案 · Try first, then reveal the worked answer</summary>

净收 60，可售库存仍不增加。收到退件并检验后另记库存变动。

Net receipts are 60. Available stock stays unchanged until return and inspection.

**为什么 · Why**　资金和实物的移动时间不同。用退款自动补库存会承诺尚未取回的商品。 · Money and goods move at different times. Restocking on refund can promise unavailable stock.

</details>

<a id="study"></a>

## 课程与论文怎样改变做法 · From teaching and research to practice

- [宾夕法尼亚大学沃顿商学院数字营销与电商 · Wharton digital marketing and e-commerce](https://executiveeducation.wharton.upenn.edu/for-individuals/all-programs/fundamentals-of-digital-marketing-social-media-and-e-commerce/)
- [哈佛商学院在线课程 · 数字营销战略 / Harvard Business School Online · Digital marketing strategy](https://online.hbs.edu/courses/digital-marketing-strategy)
- [麻省理工学院 MITx · 供应链微硕士课程体系 / MITx · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)

从电商课程的顾客旅程进入供应链。商品页上的每条交付承诺都要能找到库存状态、订单事件和负责答复的人。

Follow the customer journey into supply. Each delivery claim needs a stock state, order event and response owner.

**[P71](PROJECT-RESEARCH.md#p71)** · [AgenticShop: Benchmarking Agentic Product Curation for Personalized Web Shopping](https://arxiv.org/abs/2602.12315) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2602.12315)

AgenticShop 研究多来源选品。让两名买家分别限定尺寸和交期，保存被排除商品的依据。比较成功无法证明真实订单能够履约。

AgenticShop studies curation across sources. Vary size and delivery requirements and record exclusions. A comparison cannot establish fulfilment.

**对读 · Compare**　[R32 购物需求遗漏 · Missing shopping constraints](STUDIO-RESEARCH.md#r32)　·　[R36 库存动态 · Inventory dynamics](STUDIO-RESEARCH.md#r36)　·　[R67 新鲜度信息 · Freshness information](STUDIO-RESEARCH.md#r67)　·　[R62 评论与偏好 · Review histories](STUDIO-RESEARCH.md#r62)

<a id="menu"></a>

## 术语菜单 · Unit and term menu

沿上面的四步完成首版。按需求选下方专题。点击术语打开图、白话解释、三档提示词和判断依据。<br>
Build a first version in the four steps above. Pick relevant units below. Each linked card includes a diagram, definition, prompts and reasoning.

[71.01 客群与购买阻力 · Buyer needs](#s01) · [71.02 类目与商品组 · Catalogue structure](#s02) · [71.03 规格与变体 · Variants and sizing](#s03) · [71.04 商品摄影 · Product images](#s04) · [71.05 详情页与可信度 · Product pages](#s05) · [71.06 价格与组合 · Pricing and bundles](#s06) · [71.07 库存与预留 · Inventory reservation](#s07) · [71.08 购物车与结账 · Cart and checkout](#s08) · [71.09 支付通知 · Payment events](#s09) · [71.10 运费与地区 · Shipping zones](#s10) · [71.11 拣货和履约 · Picking and dispatch](#s11) · [71.12 退换与退款 · Returns and refunds](#s12) · [71.13 订单后台 · Order administration](#s13) · [71.14 独立站与域名 · Hosting and domains](#s14) · [71.15 本地化与搜索 · Localisation and search](#s15) · [71.16 引流与复购 · Acquisition and retention](#s16) · [71.17 试单与对账 · Test order and reconciliation](#s17) · [71.18 上线与复盘 · Release and review](#s18)

<a id="s01"></a>

### 71.01　客群与购买阻力 · Buyer needs

**作业 · Evidence**　购买顾虑清单 · buyer concerns

用“理想客户画像（ICP）”完成购买顾虑清单，再用“购买障碍”指出一处需要复查的决定。

Use ideal customer profile to produce this evidence — buyer concerns. Use purchase barrier to flag one decision for review.

[理想客户画像（ICP） · Ideal customer profile](cards-71-1.md#05-03)　·　[适配性 · Fit](cards-71-1.md#o15-1)　·　[差异化 · Differentiation](cards-71-1.md#o15-2)　·　[使用场景 · Use case](cards-71-1.md#o15-4)　·　[目标人群 · Target segment](cards-71-1.md#o15-21)　·　[购买障碍 · Purchase barrier](cards-71-1.md#o15-24)

<a id="s02"></a>

### 71.02　类目与商品组 · Catalogue structure

**作业 · Evidence**　商品与货号表 · catalogue table

用“类目映射”完成商品与货号表，再用“属性值”指出一处需要复查的决定。

Use category mapping to produce this evidence — catalogue table. Use attribute value to flag one decision for review.

[类目映射 · Category mapping](cards-71-1.md#32-02)　·　[SKU · Stock keeping unit](cards-71-1.md#32-03)　·　[必填属性 · Required attributes](cards-71-1.md#32-04)　·　[品类词 · Product category keyword](cards-71-1.md#o15-6)　·　[库存单位 · Stock keeping unit · SKU](cards-71-1.md#o15-19)　·　[商品组标识 · Item group ID](cards-71-1.md#o15-34)　·　[全球贸易项目代码 · GTIN](cards-71-1.md#o15-35)　·　[制造商零件号 · MPN](cards-71-1.md#o15-36)　·　[商品分类 · Product taxonomy](cards-71-1.md#o15-37)　·　[属性值 · Attribute value](cards-71-1.md#o15-38)

<a id="s03"></a>

### 71.03　规格与变体 · Variants and sizing

**作业 · Evidence**　两款规格对照 · variant comparison

用“商品变体”完成两款规格对照，再用“毛重”指出一处需要复查的决定。

Use product variant to produce this evidence — variant comparison. Use gross weight to flag one decision for review.

[商品变体 · Product variant](cards-71-1.md#t71-01)　·　[净尺寸 · Clear dimension](cards-71-1.md#o15-5)　·　[规格限制 · Specification limit](cards-71-1.md#o15-9)　·　[计量单位换算 · Unit conversion](cards-71-1.md#o15-18)　·　[公差 · Tolerance](cards-71-1.md#o15-22)　·　[参照物 · Scale reference](cards-71-1.md#o15-25)　·　[尺寸图 · Dimension drawing](cards-71-1.md#o15-29)　·　[材质成分 · Material composition](cards-71-1.md#o15-39)　·　[净重 · Net weight](cards-71-1.md#o15-40)　·　[毛重 · Gross weight](cards-71-1.md#o15-41)

<a id="s04"></a>

### 71.04　商品摄影 · Product images

**作业 · Evidence**　同角度主图 · matched main images

用“曝光锁定”完成同角度主图，再用“细节图”指出一处需要复查的决定。

Use exposure lock to produce this evidence — matched main images. Use detail shot to flag one decision for review.

[曝光锁定 · Exposure lock](cards-71-1.md#12-01)　·　[手动对焦 · Manual focus](cards-71-1.md#12-02)　·　[主光方位 · Key light position](cards-71-1.md#12-05)　·　[白平衡 · White balance](cards-71-1.md#12-12)　·　[正对取景 · Straight-on view](cards-71-1.md#o15-15)　·　[主图 · Hero image](cards-71-1.md#o15-59)　·　[场景图 · Lifestyle image](cards-71-1.md#o15-60)　·　[细节图 · Detail image](cards-71-1.md#o15-61)　·　[商品展示照 · Packshot](cards-71-1.md#o39-1)　·　[主视觉 · Key visual · KV](cards-71-1.md#o39-2)　·　[细节图 · Detail shot](cards-71-1.md#o39-3)

<a id="s05"></a>

### 71.05　详情页与可信度 · Product pages

**作业 · Evidence**　详情页证据清单 · claim evidence

用“信息架构”完成详情页证据清单，再用“替代文字”指出一处需要复查的决定。

Use information architecture to produce this evidence — claim evidence. Use alt text to flag one decision for review.

[信息架构 · Information architecture](cards-71-1.md#o15-7)　·　[主张佐证 · Claim substantiation](cards-71-1.md#o15-10)　·　[描述性标题 · Descriptive title](cards-71-1.md#o15-13)　·　[利益点 · Benefit](cards-71-1.md#o15-23)　·　[常见问题 · Frequently asked questions · FAQ](cards-71-1.md#o15-26)　·　[证据链 · Evidence trail](cards-71-1.md#o15-27)　·　[卖点排序 · Benefit hierarchy](cards-71-1.md#o15-32)　·　[特征、优势、利益 · FAB](cards-71-1.md#o15-44)　·　[注意兴趣欲望行动 · AIDA](cards-71-1.md#o15-45)　·　[问题放大解决 · PAS](cards-71-1.md#o15-46)　·　[独特卖点 · USP](cards-71-1.md#o15-47)　·　[利益阶梯 · Benefit ladder](cards-71-1.md#o15-48)　·　[具体化 · Specificity](cards-71-1.md#o15-49)　·　[微文案 · Microcopy](cards-71-1.md#o15-50)　·　[异议化解 · Objection handling](cards-71-1.md#o15-51)　·　[社会认同 · Social proof](cards-71-1.md#o15-52)　·　[限定声明 · Qualification](cards-71-1.md#o15-53)　·　[替代文字 · Alt text](cards-71-1.md#56-01)

[↑ 菜单 · Menu](#menu)

<a id="s06"></a>

### 71.06　价格与组合 · Pricing and bundles

**作业 · Evidence**　套装单价试算 · bundle unit price

用“单位经济模型”完成套装单价试算，再用“可选配件”指出一处需要复查的决定。

Use unit economics model to produce this evidence — bundle unit price. Use optional accessory to flag one decision for review.

[单位经济模型 · Unit economics model](cards-71-1.md#05-04)　·　[边际贡献 · Contribution margin](cards-71-1.md#05-07)　·　[价格锚点 · Price anchor](cards-71-1.md#05-08)　·　[满减门槛 · Spend threshold](cards-71-1.md#32-07)　·　[赠品成本 · Gift cost](cards-71-1.md#x32-5a)　·　[试用品成本 · Sample cost](cards-71-1.md#x32-5b)　·　[组合装 · Bundle](cards-71-1.md#o15-54)　·　[多件装 · Multipack](cards-71-1.md#o15-55)　·　[单位价格 · Unit price](cards-71-1.md#o15-56)　·　[计价单位 · Pricing unit](cards-71-1.md#o15-57)　·　[可选配件 · Optional accessory](cards-71-1.md#o15-58)

<a id="s07"></a>

### 71.07　库存与预留 · Inventory reservation

**作业 · Evidence**　最后一件库存轨迹 · last unit trace

用“库存预留”完成最后一件库存轨迹，再用“悲观锁”指出一处需要复查的决定。

Use stock reservation to produce this evidence — last unit trace. Use pessimistic locking to flag one decision for review.

[库存预留 · Stock reservation](cards-71-1.md#t71-03)　·　[安全库存 · Safety stock](cards-71-1.md#36-05)　·　[账实差异 · Book-to-stock variance](cards-71-1.md#36-07)　·　[库存周转天数 · Days of inventory](cards-71-1.md#x32-6a)　·　[补货提前期 · Replenishment lead time](cards-71-1.md#x32-6b)　·　[乐观锁 · Optimistic locking](cards-71-1.md#x06-4a)　·　[悲观锁 · Pessimistic locking](cards-71-1.md#x06-4b)

<a id="s08"></a>

### 71.08　购物车与结账 · Cart and checkout

**作业 · Evidence**　试购路径 · test checkout

用“结账流程”完成试购路径，再用“弃购挽回”指出一处需要复查的决定。

Use checkout to produce this evidence — test checkout. Use cart abandonment recovery to flag one decision for review.

[结账流程 · Checkout](cards-71-1.md#t71-02)　·　[字段级校验 · Field-level validation](cards-71-1.md#37-06)　·　[空状态 · Empty state](cards-71-1.md#37-08)　·　[微文案 · Microcopy](cards-71-1.md#x37-8a)　·　[弃购挽回 · Cart abandonment recovery](cards-71-1.md#32-08)

<a id="s09"></a>

### 71.09　支付通知 · Payment events

**作业 · Evidence**　重复通知记录 · event replay

用“支付回调”完成重复通知记录，再用“幂等性”指出一处需要复查的决定。

Use webhook notification to produce this evidence — event replay. Use idempotency to flag one decision for review.

[支付回调 · Webhook notification](cards-71-1.md#t61-27)　·　[幂等性 · Idempotency](cards-71-1.md#06-04)　·　[原子写入 · Atomic write](cards-71-1.md#06-10)　·　[幂等性 · Idempotency](cards-71-1.md#11-11)

<a id="s10"></a>

### 71.10　运费与地区 · Shipping zones

**作业 · Evidence**　不可配送示例 · excluded zone

用“运费模板”完成不可配送示例，再用“时效承诺”指出一处需要复查的决定。

Use shipping template to produce this evidence — excluded zone. Use service level to flag one decision for review.

[运费模板 · Shipping template](cards-71-1.md#x32-4a)　·　[包邮区 · Free-shipping zone](cards-71-1.md#x32-4b)　·　[妥投时效 · Delivery time](cards-71-1.md#32-10)　·　[申报价值 · Declared value](cards-71-1.md#32-15)　·　[时效承诺 · Service level](cards-71-1.md#36-10)

[↑ 菜单 · Menu](#menu)

<a id="s11"></a>

### 71.11　拣货和履约 · Picking and dispatch

**作业 · Evidence**　出库单样本 · dispatch slip

用“订单履约”完成出库单样本，再用“履约时效”指出一处需要复查的决定。

Use order fulfilment to produce this evidence — dispatch slip. Use fulfillment time to flag one decision for review.

[订单履约 · Order fulfilment](cards-71-1.md#t71-05)　·　[拣货路径 · Pick path](cards-71-1.md#36-08)　·　[批次追溯 · Lot traceability](cards-71-1.md#42-11)　·　[包装清单 · Package contents](cards-71-1.md#o15-30)　·　[履约时效 · Fulfillment time](cards-71-1.md#o15-62)

<a id="s12"></a>

### 71.12　退换与退款 · Returns and refunds

**作业 · Evidence**　部分退回明细 · partial return ledger

用“部分退款”完成部分退回明细，再用“首解率”指出一处需要复查的决定。

Use partial refund to produce this evidence — partial return ledger. Use first-contact resolution to flag one decision for review.

[部分退款 · Partial refund](cards-71-1.md#t71-04)　·　[退货原因码 · Return reason code](cards-71-1.md#32-11)　·　[差评关键词 · Negative review keywords](cards-71-1.md#32-12)　·　[工单优先级 · Ticket priority](cards-71-1.md#33-11)　·　[升级路径 · Escalation path](cards-71-1.md#33-12)　·　[首解率 · First-contact resolution](cards-71-1.md#33-13)

<a id="s13"></a>

### 71.13　订单后台 · Order administration

**作业 · Evidence**　客服只读视图 · support view

用“管理后台”完成客服只读视图，再用“二次确认”指出一处需要复查的决定。

Use admin dashboard to produce this evidence — support view. Use secondary verification to flag one decision for review.

[管理后台 · Admin dashboard](cards-71-1.md#x37-7a)　·　[角色访问控制 · RBAC](cards-71-1.md#t61-26)　·　[最小权限 · Least privilege](cards-71-1.md#40-10)　·　[数据最小化 · Data minimization](cards-71-1.md#40-12)　·　[二次确认 · Secondary verification](cards-71-1.md#40-13)

<a id="s14"></a>

### 71.14　独立站与域名 · Hosting and domains

**作业 · Evidence**　域名和站点关系图 · site map

用“域名”完成域名和站点关系图，再用“内容分发网络”指出一处需要复查的决定。

Use domain name to produce this evidence — site map. Use CDN to flag one decision for review.

[域名 · Domain name](cards-71-1.md#t61-01)　·　[域名系统 · DNS](cards-71-1.md#t61-02)　·　[内容管理系统 · CMS](cards-71-1.md#t61-04)　·　[无代码搭建 · No-code building](cards-71-1.md#t61-05)　·　[前后端分离 · Decoupled frontend and backend](cards-71-1.md#t61-16)　·　[内容分发网络 · CDN](cards-71-1.md#t61-30)

<a id="s15"></a>

### 71.15　本地化与搜索 · Localisation and search

**作业 · Evidence**　两地商品标题 · local titles

用“国际化”完成两地商品标题，再用“本地化文案”指出一处需要复查的决定。

Use internationalisation to produce this evidence — local titles. Use localized copy to flag one decision for review.

[国际化 · Internationalisation](cards-71-1.md#t61-29)　·　[规范网址 · Canonical URL](cards-71-1.md#t61-35)　·　[永久重定向 · Permanent redirect](cards-71-1.md#t61-36)　·　[长尾词 · Long-tail keyword](cards-71-1.md#x32-1a)　·　[大词 · Head term](cards-71-1.md#x32-1b)　·　[本地化文案 · Localized copy](cards-71-1.md#32-06)

[↑ 菜单 · Menu](#menu)

<a id="s16"></a>

### 71.16　引流与复购 · Acquisition and retention

**作业 · Evidence**　来源分组转化表 · channel conversion

用“主图点击率”完成来源分组转化表，再用“对照组”指出一处需要复查的决定。

Use main image CTR to produce this evidence — channel conversion. Use control group to flag one decision for review.

[主图点击率 · Main image CTR](cards-71-2.md#32-05)　·　[流量结构 · Traffic mix](cards-71-2.md#x32-7a)　·　[转化漏斗 · Conversion funnel](cards-71-2.md#x32-7b)　·　[客单价 · Average order value](cards-71-2.md#x32-8a)　·　[件单量 · Units per transaction](cards-71-2.md#x32-8b)　·　[复购周期 · Repurchase cycle](cards-71-2.md#32-14)　·　[渠道组合 · Channel mix](cards-71-2.md#30-11)　·　[对照组 · Control group](cards-71-2.md#30-14)

<a id="s17"></a>

### 71.17　试单与对账 · Test order and reconciliation

**作业 · Evidence**　收付核对表 · payment reconciliation

用“银行对账单”完成收付核对表，再用“恢复演练”指出一处需要复查的决定。

Use bank statement to produce this evidence — payment reconciliation. Use recovery drill to flag one decision for review.

[银行对账单 · Bank statement](cards-71-2.md#53-03)　·　[未达账项 · Outstanding item](cards-71-2.md#53-04)　·　[勾稽关系 · Cross-check relationship](cards-71-2.md#53-05)　·　[用户验收测试 · UAT](cards-71-2.md#t70-04)　·　[恢复演练 · Recovery drill](cards-71-2.md#40-08)

<a id="s18"></a>

### 71.18　上线与复盘 · Release and review

**作业 · Evidence**　停止接单预案 · pause plan

用“持续部署”完成停止接单预案，再用“事后复盘”指出一处需要复查的决定。

Use continuous deployment to produce this evidence — pause plan. Use post-incident review to flag one decision for review.

[持续部署 · Continuous deployment](cards-71-2.md#t61-31)　·　[最大内容绘制 · LCP](cards-71-2.md#t61-33)　·　[累积布局偏移 · CLS](cards-71-2.md#t61-34)　·　[功能开关 · Feature flag](cards-71-2.md#t61-37)　·　[告警阈值 · Alert threshold](cards-71-2.md#40-05)　·　[事后复盘 · Post-incident review](cards-71-2.md#40-07)

## 交付前 · Before handover

请另一人只看交付包，重做“实付 80 后退款 20，暂未收回实物”这一题。记录实际结果、未解决的风险、负责人和下一次检查日期。

Give another reader only the handover package. Ask them to repeat “Refund 20 on 80 paid before goods return”. Record observations, unresolved risks, owners and next review date.

[70　企业数字化系统 · Enterprise systems](project-70.md) · [72　个人品牌打造 · Personal branding](project-72.md)　·　[总目录 · Projects](PROJECTS.md)
