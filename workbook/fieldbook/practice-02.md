# 加练 · Practice　日常购物、账单与消费选择 · Shopping, bills and everyday choices

[按任务找课 · Menu](README.md)　/　[术语图解 · Terms](TERMS.md)　/　[旧课加练 · Practice](PRACTICE.md)　/　[离线选词 · Picker](README.md#picker)

先把方括号换成自己的材料。图中箭头指示阅读顺序，双箭头用于对照，问号表示待核。例值只用来演示。多轮对话请在需要你作选择时暂停。<br>
Replace bracketed inputs. Arrows guide reading, double arrows compare and question marks flag checks. Keep illustrative values separate. Pause at user decisions in multi-turn tasks.

[M006 叠券后只退一件，优惠如何重算 · Stack coupons and recalculate returns](#m006)　/　[M007 大包装到底有没有省钱 · Compare usable cost rather than pack size](#m007)　/　[M008 配件能不能互相替用 · Check accessory compatibility](#m008)　/　[M009 宣传参数的测试条件一样吗 · Normalize product claims by test conditions](#m009)　/　[M010 扫码拼单里谁该付哪笔 · Allocate a mixed group order](#m010)　/　[M011 二手平台货不对板 · Document a secondhand listing discrepancy](#m011)　/　[M012 租用与买断的费用分界 · Find a rental break-even point](#m012)　/　[M013 送礼又不暴露价格 · Choose gifts with private budget limits](#m013)

<a id="m006"></a>

## M006　叠券后只退一件，优惠如何重算 · Stack coupons and recalculate returns

原课 · Related lesson　[32.07　促销、满减与优惠核算 · Promotions and discount math](../studio-32.md#t32-07)

**先试一句 · Try this**

> 按[购物车与活动细则]列门槛按折前还是折后算、互斥券和跨店分摊。逐步算实付，模拟退一件后哪些优惠失效。

> Use [cart and rules] to order thresholds, exclusions and shared discounts. Show checkout totals and which discounts reverse after one return.

### 优惠回算 · Discount recalculation

按退后条件重算折扣。<br>
Repricing retained items under return rules.

图例 · Example　`100−30 = 70`

![优惠回算 · Discount recalculation — 100−30 = 70](fig/M006.svg)

**初阶 · Beginner**

> 看[购物车与活动细则]，用一句大白话解释“优惠回算”。退货后还满足满减吗？请指出我能自己核对的一处细节。

> Explain “Discount recalculation” in plain language using [cart and rules]. Does the remaining basket qualify? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 按[购物车与活动细则]列门槛按折前还是折后算、互斥券和跨店分摊。逐步算实付，模拟退一件后哪些优惠失效。重点检查“优惠回算”。退货后还满足满减吗？列出输入、单位或适用范围、推导和复核结果。把假设与实测值分开，缺的数据留空。

> Use [cart and rules] to order thresholds, exclusions and shared discounts. Show checkout totals and which discounts reverse after one return. Focus on “Discount recalculation”. Does the remaining basket qualify? Report inputs, units or scope, derivation and a check. Separate assumptions from observations and leave missing entries blank.

**高阶 · Advanced**

> 按[购物车与活动细则]列门槛按折前还是折后算、互斥券和跨店分摊。逐步算实付，模拟退一件后哪些优惠失效。请按“优惠回算”（按退后条件重算折扣）核验。退货后还满足满减吗？先声明计算或判断成立的条件，正向推一次，再反向代回或用第二种方法核对。指出舍入、单位或边界如何影响结论。

> Use [cart and rules] to order thresholds, exclusions and shared discounts. Show checkout totals and which discounts reverse after one return. Audit “Discount recalculation” using this definition — Repricing retained items under return rules. Does the remaining basket qualify? State the assumptions, derive the result, then check by substitution or a second method. Assess sensitivity to rounding, units or boundaries where relevant.

**专业人士为什么这样写 · Why professionals ask this way**

余下商品可能不再达到优惠门槛。保留原始口径和中间量，复核时就能找到分歧发生在哪一步。<br>
Remaining spend may miss the threshold. Keeping the conventions and intermediate results makes discrepancies traceable.

[↑ 组内目录 · Group index](practice-02.md)

<a id="m007"></a>

## M007　大包装到底有没有省钱 · Compare usable cost rather than pack size

原课 · Related lesson　[C1069　家庭采购大件比选 · Major purchase comparison](../prompts/cases-40.md#c1069)

**先试一句 · Try this**

> 按[包装规格、净含量、使用速度与保质期]折算每次实际可用成本。区分标价便宜、单价低和用不完的损耗。

> Use [pack sizes, usable quantity, consumption and shelf life] to compare cost per use, including likely waste.

### 单位净价 · Unit cost

每个可用单位的实际价格。<br>
Price per usable unit.

图例 · Example　`12/8 = 1.50`

![单位净价 · Unit cost — 12/8 = 1.50](fig/M007.svg)

**初阶 · Beginner**

> 看[包装规格、净含量、使用速度与保质期]，用一句大白话解释“单位净价”。每个可用单位省多少？请指出我能自己核对的一处细节。

> Explain “Unit cost” in plain language using [pack sizes, usable quantity, consumption and shelf life]. What is saved per usable unit? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 按[包装规格、净含量、使用速度与保质期]折算每次实际可用成本。区分标价便宜、单价低和用不完的损耗。重点检查“单位净价”。每个可用单位省多少？列出输入、单位或适用范围、推导和复核结果。把假设与实测值分开，缺的数据留空。

> Use [pack sizes, usable quantity, consumption and shelf life] to compare cost per use, including likely waste. Focus on “Unit cost”. What is saved per usable unit? Report inputs, units or scope, derivation and a check. Separate assumptions from observations and leave missing entries blank.

**高阶 · Advanced**

> 按[包装规格、净含量、使用速度与保质期]折算每次实际可用成本。区分标价便宜、单价低和用不完的损耗。请按“单位净价”（每个可用单位的实际价格）核验。每个可用单位省多少？先声明计算或判断成立的条件，正向推一次，再反向代回或用第二种方法核对。指出舍入、单位或边界如何影响结论。

> Use [pack sizes, usable quantity, consumption and shelf life] to compare cost per use, including likely waste. Audit “Unit cost” using this definition — Price per usable unit. What is saved per usable unit? State the assumptions, derive the result, then check by substitution or a second method. Assess sensitivity to rounding, units or boundaries where relevant.

**专业人士为什么这样写 · Why professionals ask this way**

包装和损耗都会改变可用数量。保留原始口径和中间量，复核时就能找到分歧发生在哪一步。<br>
Waste and packaging affect usable quantity. Keeping the conventions and intermediate results makes discrepancies traceable.

[↑ 组内目录 · Group index](practice-02.md)

<a id="m008"></a>

## M008　配件能不能互相替用 · Check accessory compatibility

原课 · Related lesson　[385　备件与维修网点管理 · Service parts network](../labs-23.md#l385)

**先试一句 · Try this**

> 从[主机铭牌和配件规格]分开核对接口形状、协议、代际、尺寸和功能限制。列出能接上但缺功能的组合，缺原厂资料就标未知。

> Compare [device and accessory sheets] for connector, protocol, generation, fit and functions. Flag physical fits with missing features and unverified combinations.

### 接口兼容 · Interface compatibility

连接双方所需条件能否相配。<br>
Match between interface requirements.

图例 · Example　`Fit ↔ Function`

![接口兼容 · Interface compatibility — Fit ↔ Function](fig/M008.svg)

**初阶 · Beginner**

> 看[主机铭牌和配件规格]，用一句大白话解释“接口兼容”。接口之外还差哪项规格？请指出我能自己核对的一处细节。

> Explain “Interface compatibility” in plain language using [device and accessory sheets]. Which specification remains unchecked? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 从[主机铭牌和配件规格]分开核对接口形状、协议、代际、尺寸和功能限制。列出能接上但缺功能的组合，缺原厂资料就标未知。重点检查“接口兼容”。接口之外还差哪项规格？并排列出两种情况，标明共同条件、关键差别和出处。

> Compare [device and accessory sheets] for connector, protocol, generation, fit and functions. Flag physical fits with missing features and unverified combinations. Focus on “Interface compatibility”. Which specification remains unchecked? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 从[主机铭牌和配件规格]分开核对接口形状、协议、代际、尺寸和功能限制。列出能接上但缺功能的组合，缺原厂资料就标未知。请按“接口兼容”（连接双方所需条件能否相配）核验。接口之外还差哪项规格？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Compare [device and accessory sheets] for connector, protocol, generation, fit and functions. Flag physical fits with missing features and unverified combinations. Audit “Interface compatibility” using this definition — Match between interface requirements. Which specification remains unchecked? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

外观吻合仍可能规格不同。并排核对可以防止把条件变化误读为对象本身的差别。<br>
A physical fit can hide specification differences. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-02.md)

<a id="m009"></a>

## M009　宣传参数的测试条件一样吗 · Normalize product claims by test conditions

原课 · Related lesson　[C1069　家庭采购大件比选 · Major purchase comparison](../prompts/cases-40.md#c1069)

**先试一句 · Try this**

> 把[三款设备的续航宣传页]还原成负载、亮度、环境与停止条件表。圈出同口径项目，再问商家补缺失数据。

> Normalize [battery-life claims] by load, brightness, environment and stopping rule. Compare matched tests and draft questions for missing conditions.

### 测试基线 · Test baseline

比较前约定的共同条件。<br>
Common comparison conditions.

图例 · Example　`At 20° ↔ At 35°`

![测试基线 · Test baseline — At 20° ↔ At 35°](fig/M009.svg)

**初阶 · Beginner**

> 看[三款设备的续航宣传页]，用一句大白话解释“测试基线”。两份数据在相同环境测得吗？请指出我能自己核对的一处细节。

> Explain “Test baseline” in plain language using [battery-life claims]. Were both readings taken under matched conditions? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 把[三款设备的续航宣传页]还原成负载、亮度、环境与停止条件表。圈出同口径项目，再问商家补缺失数据。重点检查“测试基线”。两份数据在相同环境测得吗？并排列出两种情况，标明共同条件、关键差别和出处。

> Normalize [battery-life claims] by load, brightness, environment and stopping rule. Compare matched tests and draft questions for missing conditions. Focus on “Test baseline”. Were both readings taken under matched conditions? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 把[三款设备的续航宣传页]还原成负载、亮度、环境与停止条件表。圈出同口径项目，再问商家补缺失数据。请按“测试基线”（比较前约定的共同条件）核验。两份数据在相同环境测得吗？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Normalize [battery-life claims] by load, brightness, environment and stopping rule. Compare matched tests and draft questions for missing conditions. Audit “Test baseline” using this definition — Common comparison conditions. Were both readings taken under matched conditions? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

环境差异会混进产品差异。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Conditions can confound a product comparison. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-02.md)

<a id="m010"></a>

## M010　扫码拼单里谁该付哪笔 · Allocate a mixed group order

原课 · Related lesson　[671　多人合租分账与搬入搬出 · Shared bills across move dates](../guides/671.md)

**先试一句 · Try this**

> 按[点单记录和事先约定]处理多人共享菜、加料、满减、配送和退款。列出每个人的项目和金额，最后核回订单总额。

> Use [group order and agreed rules] to assign shared dishes, extras, discounts, delivery and refunds. Reconcile individual shares to the receipt.

### 分账归属 · Expense allocation

把每项费用分给实际承担者。<br>
Assigning each charge to its payers.

图例 · Example　`12 → 8 + 4`

![分账归属 · Expense allocation — 12 → 8 + 4](fig/M010.svg)

**初阶 · Beginner**

> 看[点单记录和事先约定]，用一句大白话解释“分账归属”。共享费用有没有重复分配？请指出我能自己核对的一处细节。

> Explain “Expense allocation” in plain language using [group order and agreed rules]. Were shared charges allocated twice? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 按[点单记录和事先约定]处理多人共享菜、加料、满减、配送和退款。列出每个人的项目和金额，最后核回订单总额。重点检查“分账归属”。共享费用有没有重复分配？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Use [group order and agreed rules] to assign shared dishes, extras, discounts, delivery and refunds. Reconcile individual shares to the receipt. Focus on “Expense allocation”. Were shared charges allocated twice? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 按[点单记录和事先约定]处理多人共享菜、加料、满减、配送和退款。列出每个人的项目和金额，最后核回订单总额。请按“分账归属”（把每项费用分给实际承担者）核验。共享费用有没有重复分配？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Use [group order and agreed rules] to assign shared dishes, extras, discounts, delivery and refunds. Reconcile individual shares to the receipt. Audit “Expense allocation” using this definition — Assigning each charge to its payers. Were shared charges allocated twice? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

共享费用容易重复计入。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Shared charges can be counted twice. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-02.md)

<a id="m011"></a>

## M011　二手平台货不对板 · Document a secondhand listing discrepancy

原课 · Related lesson　[07.11　退换货与消费申诉 · Returns and complaints](../studio-07.md#t07-11)

**先试一句 · Try this**

> 把[原描述、聊天与实物照片]按承诺、可见差异和待核实项排列，起草一段能让卖家逐项回应的消息。

> Compare [listing, messages and photos]. Separate promises, visible gaps and open questions in a reply the seller can address point by point.

### 差异证据 · Discrepancy evidence

能对照承诺与实物的记录。<br>
Record comparing claims with delivery.

图例 · Example　`Listing ↔ Received`

![差异证据 · Discrepancy evidence — Listing ↔ Received](fig/M011.svg)

**初阶 · Beginner**

> 看[原描述、聊天与实物照片]，用一句大白话解释“差异证据”。实物与承诺具体差在哪？请指出我能自己核对的一处细节。

> Explain “Discrepancy evidence” in plain language using [listing, messages and photos]. Where does delivery diverge from the listing? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 把[原描述、聊天与实物照片]按承诺、可见差异和待核实项排列，起草一段能让卖家逐项回应的消息。重点检查“差异证据”。实物与承诺具体差在哪？并排列出两种情况，标明共同条件、关键差别和出处。

> Compare [listing, messages and photos]. Separate promises, visible gaps and open questions in a reply the seller can address point by point. Focus on “Discrepancy evidence”. Where does delivery diverge from the listing? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 把[原描述、聊天与实物照片]按承诺、可见差异和待核实项排列，起草一段能让卖家逐项回应的消息。请按“差异证据”（能对照承诺与实物的记录）核验。实物与承诺具体差在哪？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Compare [listing, messages and photos]. Separate promises, visible gaps and open questions in a reply the seller can address point by point. Audit “Discrepancy evidence” using this definition — Record comparing claims with delivery. Where does delivery diverge from the listing? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

同一角度的照片便于区分磨损和光影。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Matching views help separate wear from shadows. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-02.md)

<a id="m012"></a>

## M012　租用与买断的费用分界 · Find a rental break-even point

原课 · Related lesson　[52.05　贷款报价与总成本对照 · Loan quote comparisons](../studio-52.md#t52-05)

**先试一句 · Try this**

> 按[两张报价]列固定费、使用费、退还条件和缺项，比较不同使用月数下总成本何时换序。

> Break [two offers] into fixed and variable fees, returns and unknowns. Find where total costs change order across durations.

### 盈亏平衡次数 · Break-even uses

两种总成本相等的使用次数。<br>
Use count where costs match.

图例 · Example　`60/5 = 12 uses`

![盈亏平衡次数 · Break-even uses — 60/5 = 12 uses](fig/M012.svg)

**初阶 · Beginner**

> 看[两张报价]，用一句大白话解释“盈亏平衡次数”。第几次使用后买断更便宜？请指出我能自己核对的一处细节。

> Explain “Break-even uses” in plain language using [two offers]. When does buying become cheaper? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 按[两张报价]列固定费、使用费、退还条件和缺项，比较不同使用月数下总成本何时换序。重点检查“盈亏平衡次数”。第几次使用后买断更便宜？列出输入、单位或适用范围、推导和复核结果。把假设与实测值分开，缺的数据留空。

> Break [two offers] into fixed and variable fees, returns and unknowns. Find where total costs change order across durations. Focus on “Break-even uses”. When does buying become cheaper? Report inputs, units or scope, derivation and a check. Separate assumptions from observations and leave missing entries blank.

**高阶 · Advanced**

> 按[两张报价]列固定费、使用费、退还条件和缺项，比较不同使用月数下总成本何时换序。请按“盈亏平衡次数”（两种总成本相等的使用次数）核验。第几次使用后买断更便宜？先声明计算或判断成立的条件，正向推一次，再反向代回或用第二种方法核对。指出舍入、单位或边界如何影响结论。

> Break [two offers] into fixed and variable fees, returns and unknowns. Find where total costs change order across durations. Audit “Break-even uses” using this definition — Use count where costs match. When does buying become cheaper? State the assumptions, derive the result, then check by substitution or a second method. Assess sensitivity to rounding, units or boundaries where relevant.

**专业人士为什么这样写 · Why professionals ask this way**

固定费用和按次费用随使用量表现不同。保留原始口径和中间量，复核时就能找到分歧发生在哪一步。<br>
Fixed and per-use costs scale differently. Keeping the conventions and intermediate results makes discrepancies traceable.

[↑ 组内目录 · Group index](practice-02.md)

<a id="m013"></a>

## M013　送礼又不暴露价格 · Choose gifts with private budget limits

原课 · Related lesson　[07.12　礼物挑选与祝福 · Gift selection and notes](../studio-07.md#t07-12)

**先试一句 · Try this**

> 用[公开偏好和私下预算]生成给家人的无价格清单和自己看的预算表，检查两版是否泄露私密备注。

> Turn [preferences and private budget] into a public shortlist and private cost sheet. Check for leaked notes.

### 受众隔离 · Audience separation

按接收人划分可见内容。<br>
Different views for different recipients.

图例 · Example　`Buyer ↔ Recipient`

![受众隔离 · Audience separation — Buyer ↔ Recipient](fig/M013.svg)

**初阶 · Beginner**

> 看[公开偏好和私下预算]，用一句大白话解释“受众隔离”。附件里是否还留着价格？请指出我能自己核对的一处细节。

> Explain “Audience separation” in plain language using [preferences and private budget]. Do attachments reveal prices? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 用[公开偏好和私下预算]生成给家人的无价格清单和自己看的预算表，检查两版是否泄露私密备注。重点检查“受众隔离”。附件里是否还留着价格？并排列出两种情况，标明共同条件、关键差别和出处。

> Turn [preferences and private budget] into a public shortlist and private cost sheet. Check for leaked notes. Focus on “Audience separation”. Do attachments reveal prices? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 用[公开偏好和私下预算]生成给家人的无价格清单和自己看的预算表，检查两版是否泄露私密备注。请按“受众隔离”（按接收人划分可见内容）核验。附件里是否还留着价格？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Turn [preferences and private budget] into a public shortlist and private cost sheet. Check for leaked notes. Audit “Audience separation” using this definition — Different views for different recipients. Do attachments reveal prices? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

价格可能留在附件或文件名里。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Prices may survive in attachments or filenames. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-02.md)
