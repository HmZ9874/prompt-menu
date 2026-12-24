<a id="start"></a>

# 53　企业财务、会计与审计 · Accounting, finance & audit　/　工作室 · Studio

[全部工作室 · All studios](STUDIOS.md)　/　[原分区 · Original](53.md)　/　[14 项练习 · Labs](#tasks)　/　[研究 · Research](#reading)　/　[评分 · Review](STUDIOS.md#review)

**对账日期 · Reconciliation**　遮住图底的结论，先写下 A、B 分别支持什么判断。
Cover the conclusion. What can you infer from A and B separately?

![对账日期 · Reconciliation — 12 月 31 日 · 1 月 2 日 · A 内部登记 · Ledger · B 银行记账 · Bank · 先检查跨期再判断是否缺笔。 · Check timing before inferring a missing item.](figures/studio-53.png)

<a id="courses"></a>

## 两份资料怎样一起用 · Reading two teaching resources together

**宾夕法尼亚大学沃顿商学院 · Wharton, University of Pennsylvania**　[财务会计导论 · Financial accounting](https://www.coursera.org/learn/wharton-accounting/)

从财务报表与披露理解会计记录如何支持分析。
Trace how reporting and disclosures support analysis of financial statements.

**加州大学伯克利分校 Data 8 · UC Berkeley Data 8**　[配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。
Link computation to inference, experiments and causal questions.

**课程分析 · Analysis**

报表阅读从披露理解数字，数据分析从原始记录复算。把一项合计拆到行级，检查相互抵消的错误。
Read disclosure for meaning and recompute from rows for verification. Break down a total to look for offsetting mistakes.

**课堂评议 · Critique**

在虚构报表中把一项合计追到原凭证。跨期、单位和重复入账分别会造成什么表面差异？
Trace a total in fictional statements to a source record. What differences could reflect timing, units or duplicate entries?

**两轮提交 · Two submissions**

1. 把每项金额连到来源、计算和需确认的口径。
   Trace each amount to a source, calculation and open accounting question.
2. 按同一期间勾稽两项记录，保留未解释差额交由会计人员复核。
   Reconcile two records for the same period and flag unresolved differences for accounting review.

本页的变式、数据和评议由本项目设计。图示用于理解术语，练习可以另换场景。研究只提供方法参考。
The variants, data and critiques are original teaching examples. Diagrams illustrate concepts and may use a different scene. Readings inform the method.

<a id="tasks"></a>

## 选一项练习 · Choose a lab

| ID | 任务 · Task | 只改一件事 · Change one condition |
| --- | --- | --- |
| 53.01 | [记账分类与凭证整理 · Bookkeeping and source documents](#t53-01) | 同一凭证登记两次 · Duplicate posting |
| 53.02 | [应收、应付与账龄 · Receivables, payables and aging](#t53-02) | 账龄跨过分组边界 · Age crosses bucket |
| 53.03 | [银行流水与账务核对 · Bank reconciliation](#t53-03) | 流水与记账相差一天 · One-day posting lag |
| 53.04 | [月结与期末核对 · Period closing](#t53-04) | 次月才入账 · Clears next month |
| 53.05 | [三张财务报表勾稽 · Financial statement linkages](#t53-05) | 总表与明细单位不同 · Summary unit differs |
| 53.06 | [现金流预测与资金缺口 · Cash flow forecasting](#t53-06) | 最大回款延迟 · Main receipt delayed |
| 53.07 | [部门预算与实际差异 · Budget variances](#t53-07) | 数量达标但单价改变 · Price changes only |
| 53.08 | [成本分摊与毛利分析 · Cost allocation and margins](#t53-08) | 按工时改为按件 · Units replace labour hours |
| 53.09 | [盈亏平衡与情景模型 · Break-even and scenarios](#t53-09) | 成本含一次性支出 · One-off cost included |
| 53.10 | [经营分析与管理层报告 · Management reporting](#t53-10) | 漏了一个部门 · One division absent |
| 53.11 | [报销、发票与内控 · Expenses, invoices and controls](#t53-11) | 复核记录没有日期 · Review undated |
| 53.12 | [审计证据与底稿目录 · Audit evidence and workpapers](#t53-12) | 样本找不到原件 · Original unavailable |
| 53.13 | [企业税务材料准备 · Business tax preparation files](#t53-13) | 税表对应年度不同 · Different reporting year |
| 53.14 | [融资资料与尽调问答 · Fundraising data rooms](#t53-14) | 卖方只给汇总 · Summary only |

<a id="reading"></a>

## 研究怎样改变练习 · Research into practice

先选一篇，写下你愿意借用的一种方法和不能套用的一个结论。把这两句附在高阶提示词后。
Choose a reading. Append one method you can borrow and one inference you would withhold to the advanced prompt.

- [R53 财表与规则 · Financial rules](STUDIO-RESEARCH.md#r53)　FinRule-Bench 将财务报表与规则对应，检验模型能否完整定位问题。 **课堂应用与边界**　保留合规样本和人为改错样本。学术基准不能代替审计意见。
  - FinRule-Bench pairs financial tables with rules to examine diagnostic completeness. **Application and limits**　Keep a conforming example beside a seeded error. Benchmark scores cannot stand in for an audit.
- [R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　SpreadsheetBench 2 用业务数据覆盖表格生成、查错和可视化，经过领域人员标注与复核。 **课堂应用与边界**　验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。
  - SpreadsheetBench 2 uses expert-checked business tasks across generation, debugging and visualisation. **Application and limits**　Check values, formulas and charts separately. Offsetting errors can preserve a total.

---

<a id="t53-01"></a>

## 53.01　记账分类与凭证整理 · Bookkeeping and source documents

[本章目录 · Tasks](#tasks)　/　[原课中文](53.md#zh-53-01) · [Original EN](53.md#en-53-01)　/　[课程对读 · Courses](#courses)

**原始凭证 · Source document**　交易发生时产生的第一手记录。 The first-hand record created at the time of a transaction.

![原始凭证 · Source document — 交易发生时产生的第一手记录。 The first-hand record created at the time of a transaction.](figures/53-01.png)

**课程方法 · Course lens**　[宾夕法尼亚大学沃顿商学院 · Wharton, University of Pennsylvania — 财务会计导论 · Financial accounting](https://www.coursera.org/learn/wharton-accounting/)

从财务报表与披露理解会计记录如何支持分析。 本题用“原始凭证”检查关联同一凭证的两笔记录。
Trace how reporting and disclosures support analysis of financial statements. For this exercise, use Source document to examine entries tied to one document.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把发票合同和签收单归入同一笔分录 | 同一凭证登记两次 | 关联同一凭证的两笔记录 |
| File the invoice, contract and receipt with the same journal entry | Duplicate posting | entries tied to one document |

**初阶 · Beginner**

> 我在做「记账分类与凭证整理」。用一个虚构小例子教我什么是“原始凭证”。把发票合同和签收单归入同一笔分录。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Bookkeeping and source documents. Teach me “Source document” with a small fictional example. File the invoice, contract and receipt with the same journal entry. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「记账分类与凭证整理」的原始凭证。A 版先这样做。把发票合同和签收单归入同一笔分录。B 版只改这个条件——同一凭证登记两次。把变化与不变量分列。提交关联同一凭证的两笔记录。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Source document in Bookkeeping and source documents. Version A — File the invoice, contract and receipt with the same journal entry. Change only this condition in B — Duplicate posting. Compare what changes and what holds. Document entries tied to one document. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以财务分析员的视角评审「记账分类与凭证整理」。材料为[已脱敏台账、期间、币种和原始凭证]。本题要检查原始凭证。把发票合同和签收单归入同一笔分录。先记录原判断，再引入情境“同一凭证登记两次”。按同一期间勾稽两项记录，保留未解释差额交由会计人员复核。把每项金额连到来源、计算和需确认的口径。重点复核关联同一凭证的两笔记录。解释取舍时考虑这一点——缺少原始凭证会让这笔账无法复核。未实测的部分写成待验证假设。

> Review Bookkeeping and source documents in the role of the financial analyst using fictional or redacted material. Use [Redacted ledger, period, currency and source records]. Focus on Source document. File the invoice, contract and receipt with the same journal entry. Record the initial decision before the change “Duplicate posting”. Reconcile two records for the same period and flag unresolved differences for accounting review. Trace each amount to a source, calculation and open accounting question. Verify entries tied to one document. Justify your decision in light of this observation — Missing source documents make the entry impossible to verify. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

缺少原始凭证会让这笔账无法复核。
Missing source documents make the entry impossible to verify.

**方法借鉴 · Method transfer**　[R53 财表与规则 · Financial rules](STUDIO-RESEARCH.md#r53)　/　[研究原文 · Source](https://arxiv.org/abs/2603.11339)

保留合规样本和人为改错样本。学术基准不能代替审计意见。 哪一点也适用于“同一凭证登记两次”的情境？
Keep a conforming example beside a seeded error. Benchmark scores cannot stand in for an audit. Which part transfers to the variation “Duplicate posting”?


---

<a id="t53-02"></a>

## 53.02　应收、应付与账龄 · Receivables, payables and aging

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C818　应收账款与逾期协商 · Receivables management](prompts/cases-22.md#c818)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-22.md#c818)

> 从[账龄表]分开已逾期和有争议款，写两种跟进语气。
>
> Distinguish overdue and disputed [invoices]. Draft two follow-ups.

[本章目录 · Tasks](#tasks)　/　[原课中文](53.md#zh-53-02) · [Original EN](53.md#en-53-02)　/　[课程对读 · Courses](#courses)

**账龄分析 · Aging analysis**　按欠款时间分段统计余额的报表。 A report that groups balances by how long they are overdue.

![账龄分析 · Aging analysis — 按欠款时间分段统计余额的报表。 A report that groups balances by how long they are overdue.](figures/53-02.png)

**课程方法 · Course lens**　[宾夕法尼亚大学沃顿商学院 · Wharton, University of Pennsylvania — 财务会计导论 · Financial accounting](https://www.coursera.org/learn/wharton-accounting/)

从财务报表与披露理解会计记录如何支持分析。 本题用“账龄分析”检查账龄天数与分组边界。
Trace how reporting and disclosures support analysis of financial statements. For this exercise, use Aging analysis to examine age and bucket boundary.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 先写明起算日和截止日，把逾期天数分段汇总 | 账龄跨过分组边界 | 账龄天数与分组边界 |
| State the due date basis and cutoff, then group amounts by days overdue | Age crosses bucket | age and bucket boundary |

**初阶 · Beginner**

> 我在做「应收、应付与账龄」。用一个虚构小例子教我什么是“账龄分析”。先写明起算日和截止日，把逾期天数分段汇总。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Receivables, payables and aging. Teach me “Aging analysis” with a small fictional example. State the due date basis and cutoff, then group amounts by days overdue. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「应收、应付与账龄」的账龄分析。A 版先这样做。先写明起算日和截止日，把逾期天数分段汇总。B 版只改这个条件——账龄跨过分组边界。把变化与不变量分列。提交账龄天数与分组边界。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Aging analysis in Receivables, payables and aging. Version A — State the due date basis and cutoff, then group amounts by days overdue. Change only this condition in B — Age crosses bucket. Compare what changes and what holds. Document age and bucket boundary. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以财务分析员的视角评审「应收、应付与账龄」。材料为[已脱敏台账、期间、币种和原始凭证]。本题要检查账龄分析。先写明起算日和截止日，把逾期天数分段汇总。先记录原判断，再引入情境“账龄跨过分组边界”。按同一期间勾稽两项记录，保留未解释差额交由会计人员复核。把每项金额连到来源、计算和需确认的口径。重点复核账龄天数与分组边界。解释取舍时考虑这一点——分组让长期未收款与近期余额分别可见，账龄本身不能确定是否违约。未实测的部分写成待验证假设。

> Review Receivables, payables and aging in the role of the financial analyst using fictional or redacted material. Use [Redacted ledger, period, currency and source records]. Focus on Aging analysis. State the due date basis and cutoff, then group amounts by days overdue. Record the initial decision before the change “Age crosses bucket”. Reconcile two records for the same period and flag unresolved differences for accounting review. Trace each amount to a source, calculation and open accounting question. Verify age and bucket boundary. Justify your decision in light of this observation — Aging separates older balances from recent ones without determining default. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

分组让长期未收款与近期余额分别可见，账龄本身不能确定是否违约。
Aging separates older balances from recent ones without determining default.

**方法借鉴 · Method transfer**　[R53 财表与规则 · Financial rules](STUDIO-RESEARCH.md#r53)　/　[研究原文 · Source](https://arxiv.org/abs/2603.11339)

保留合规样本和人为改错样本。学术基准不能代替审计意见。 哪一点也适用于“账龄跨过分组边界”的情境？
Keep a conforming example beside a seeded error. Benchmark scores cannot stand in for an audit. Which part transfers to the variation “Age crosses bucket”?


---

<a id="t53-03"></a>

## 53.03　银行流水与账务核对 · Bank reconciliation

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C824　多门店收银日结对账 · Retail settlement audit](prompts/cases-22.md#c824)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-22.md#c824)

> 按[门店日结单]比对支付渠道、入账日与未达款。
>
> Reconcile channels, dates and pending receipts from [daily settlements].

[本章目录 · Tasks](#tasks)　/　[原课中文](53.md#zh-53-03) · [Original EN](53.md#en-53-03)　/　[课程对读 · Courses](#courses)

**银行对账单 · Bank statement**　银行出具的账户收支明细。 The bank’s own record of deposits and withdrawals.

![银行对账单 · Bank statement — 银行出具的账户收支明细。 The bank’s own record of deposits and withdrawals.](figures/53-03.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“银行对账单”检查流水日与登记日的配对记录。
Link computation to inference, experiments and causal questions. For this exercise, use Bank statement to examine matched bank and ledger dates.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 逐笔比对银行流水与公司账面记录 | 流水与记账相差一天 | 流水日与登记日的配对记录 |
| Match each bank line against the company ledger one by one | One-day posting lag | matched bank and ledger dates |

**初阶 · Beginner**

> 我在做「银行流水与账务核对」。用一个虚构小例子教我什么是“银行对账单”。逐笔比对银行流水与公司账面记录。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Bank reconciliation. Teach me “Bank statement” with a small fictional example. Match each bank line against the company ledger one by one. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「银行流水与账务核对」的银行对账单。A 版先这样做。逐笔比对银行流水与公司账面记录。B 版只改这个条件——流水与记账相差一天。把变化与不变量分列。提交流水日与登记日的配对记录。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Bank statement in Bank reconciliation. Version A — Match each bank line against the company ledger one by one. Change only this condition in B — One-day posting lag. Compare what changes and what holds. Document matched bank and ledger dates. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以财务分析员的视角评审「银行流水与账务核对」。材料为[已脱敏台账、期间、币种和原始凭证]。本题要检查银行对账单。逐笔比对银行流水与公司账面记录。先记录原判断，再引入情境“流水与记账相差一天”。按同一期间勾稽两项记录，保留未解释差额交由会计人员复核。把每项金额连到来源、计算和需确认的口径。重点复核流水日与登记日的配对记录。解释取舍时考虑这一点——未记录的手续费可能造成余额差异，逐笔匹配有助于定位。未实测的部分写成待验证假设。

> Review Bank reconciliation in the role of the financial analyst using fictional or redacted material. Use [Redacted ledger, period, currency and source records]. Focus on Bank statement. Match each bank line against the company ledger one by one. Record the initial decision before the change “One-day posting lag”. Reconcile two records for the same period and flag unresolved differences for accounting review. Trace each amount to a source, calculation and open accounting question. Verify matched bank and ledger dates. Justify your decision in light of this observation — An unrecorded fee may explain a balance difference. Line matching helps locate it. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

未记录的手续费可能造成余额差异，逐笔匹配有助于定位。
An unrecorded fee may explain a balance difference. Line matching helps locate it.

**方法借鉴 · Method transfer**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　/　[研究原文 · Source](https://arxiv.org/abs/2606.29955)

验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。 哪一点也适用于“流水与记账相差一天”的情境？
Check values, formulas and charts separately. Offsetting errors can preserve a total. Which part transfers to the variation “One-day posting lag”?


---

<a id="t53-04"></a>

## 53.04　月结与期末核对 · Period closing

[本章目录 · Tasks](#tasks)　/　[原课中文](53.md#zh-53-04) · [Original EN](53.md#en-53-04)　/　[课程对读 · Courses](#courses)

**未达账项 · Outstanding item**　一方已记另一方尚未入账的交易。 A transaction recorded by one party but not yet by the other.

![未达账项 · Outstanding item — 一方已记另一方尚未入账的交易。 A transaction recorded by one party but not yet by the other.](figures/53-04.png)

**课程方法 · Course lens**　[宾夕法尼亚大学沃顿商学院 · Wharton, University of Pennsylvania — 财务会计导论 · Financial accounting](https://www.coursera.org/learn/wharton-accounting/)

从财务报表与披露理解会计记录如何支持分析。 本题用“未达账项”检查次月结清的匹配依据。
Trace how reporting and disclosures support analysis of financial statements. For this exercise, use Outstanding item to examine evidence of next-period clearance.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在调节表里列出公司已付银行未扣的支票 | 次月才入账 | 次月结清的匹配依据 |
| List checks written but not yet cleared by the bank | Clears next month | evidence of next-period clearance |

**初阶 · Beginner**

> 我在做「月结与期末核对」。用一个虚构小例子教我什么是“未达账项”。在调节表里列出公司已付银行未扣的支票。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Period closing. Teach me “Outstanding item” with a small fictional example. List checks written but not yet cleared by the bank. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「月结与期末核对」的未达账项。A 版先这样做。在调节表里列出公司已付银行未扣的支票。B 版只改这个条件——次月才入账。把变化与不变量分列。提交次月结清的匹配依据。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Outstanding item in Period closing. Version A — List checks written but not yet cleared by the bank. Change only this condition in B — Clears next month. Compare what changes and what holds. Document evidence of next-period clearance. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以财务分析员的视角评审「月结与期末核对」。材料为[已脱敏台账、期间、币种和原始凭证]。本题要检查未达账项。在调节表里列出公司已付银行未扣的支票。先记录原判断，再引入情境“次月才入账”。按同一期间勾稽两项记录，保留未解释差额交由会计人员复核。把每项金额连到来源、计算和需确认的口径。重点复核次月结清的匹配依据。解释取舍时考虑这一点——不列出来会把正常时差误判为差错。未实测的部分写成待验证假设。

> Review Period closing in the role of the financial analyst using fictional or redacted material. Use [Redacted ledger, period, currency and source records]. Focus on Outstanding item. List checks written but not yet cleared by the bank. Record the initial decision before the change “Clears next month”. Reconcile two records for the same period and flag unresolved differences for accounting review. Trace each amount to a source, calculation and open accounting question. Verify evidence of next-period clearance. Justify your decision in light of this observation — Omitting them turns normal timing gaps into apparent errors. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

不列出来会把正常时差误判为差错。
Omitting them turns normal timing gaps into apparent errors.

**方法借鉴 · Method transfer**　[R53 财表与规则 · Financial rules](STUDIO-RESEARCH.md#r53)　/　[研究原文 · Source](https://arxiv.org/abs/2603.11339)

保留合规样本和人为改错样本。学术基准不能代替审计意见。 哪一点也适用于“次月才入账”的情境？
Keep a conforming example beside a seeded error. Benchmark scores cannot stand in for an audit. Which part transfers to the variation “Clears next month”?


---

<a id="t53-05"></a>

## 53.05　三张财务报表勾稽 · Financial statement linkages

[本章目录 · Tasks](#tasks)　/　[原课中文](53.md#zh-53-05) · [Original EN](53.md#en-53-05)　/　[课程对读 · Courses](#courses)

**勾稽关系 · Cross-check relationship**　报表之间必须成立的数学联系。 The mathematical links that must hold between statements.

![勾稽关系 · Cross-check relationship — 报表之间必须成立的数学联系。 The mathematical links that must hold between statements.](figures/53-05.png)

**课程方法 · Course lens**　[宾夕法尼亚大学沃顿商学院 · Wharton, University of Pennsylvania — 财务会计导论 · Financial accounting](https://www.coursera.org/learn/wharton-accounting/)

从财务报表与披露理解会计记录如何支持分析。 本题用“勾稽关系”检查统一单位后的未解释差额。
Trace how reporting and disclosures support analysis of financial statements. For this exercise, use Cross-check relationship to examine residual after unit conversion.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 比较现金流量表期末余额与资产负债表对应口径 | 总表与明细单位不同 | 统一单位后的未解释差额 |
| Compare ending cash with the matching balance sheet amount on a consistent basis | Summary unit differs | residual after unit conversion |

**初阶 · Beginner**

> 我在做「三张财务报表勾稽」。用一个虚构小例子教我什么是“勾稽关系”。比较现金流量表期末余额与资产负债表对应口径。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Financial statement linkages. Teach me “Cross-check relationship” with a small fictional example. Compare ending cash with the matching balance sheet amount on a consistent basis. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「三张财务报表勾稽」的勾稽关系。A 版先这样做。比较现金流量表期末余额与资产负债表对应口径。B 版只改这个条件——总表与明细单位不同。把变化与不变量分列。提交统一单位后的未解释差额。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Cross-check relationship in Financial statement linkages. Version A — Compare ending cash with the matching balance sheet amount on a consistent basis. Change only this condition in B — Summary unit differs. Compare what changes and what holds. Document residual after unit conversion. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以财务分析员的视角评审「三张财务报表勾稽」。材料为[已脱敏台账、期间、币种和原始凭证]。本题要检查勾稽关系。比较现金流量表期末余额与资产负债表对应口径。先记录原判断，再引入情境“总表与明细单位不同”。按同一期间勾稽两项记录，保留未解释差额交由会计人员复核。把每项金额连到来源、计算和需确认的口径。重点复核统一单位后的未解释差额。解释取舍时考虑这一点——差异可能来自期间、范围或列报口径，先做调节再调查。未实测的部分写成待验证假设。

> Review Financial statement linkages in the role of the financial analyst using fictional or redacted material. Use [Redacted ledger, period, currency and source records]. Focus on Cross-check relationship. Compare ending cash with the matching balance sheet amount on a consistent basis. Record the initial decision before the change “Summary unit differs”. Reconcile two records for the same period and flag unresolved differences for accounting review. Trace each amount to a source, calculation and open accounting question. Verify residual after unit conversion. Justify your decision in light of this observation — Periods, scope and presentation can differ. Reconcile before drawing conclusions. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

差异可能来自期间、范围或列报口径，先做调节再调查。
Periods, scope and presentation can differ. Reconcile before drawing conclusions.

**方法借鉴 · Method transfer**　[R53 财表与规则 · Financial rules](STUDIO-RESEARCH.md#r53)　/　[研究原文 · Source](https://arxiv.org/abs/2603.11339)

保留合规样本和人为改错样本。学术基准不能代替审计意见。 哪一点也适用于“总表与明细单位不同”的情境？
Keep a conforming example beside a seeded error. Benchmark scores cannot stand in for an audit. Which part transfers to the variation “Summary unit differs”?


---

<a id="t53-06"></a>

## 53.06　现金流预测与资金缺口 · Cash flow forecasting

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C817　小企业十三周现金流预警 · 13-week cash forecast](prompts/cases-22.md#c817)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-22.md#c817)

> 把[模拟流水]排成十三周现金表，将一笔回款推迟两周，找最早缺口。
>
> Build a 13-week [cash forecast]. Delay one receipt two weeks and locate the first shortfall.

[本章目录 · Tasks](#tasks)　/　[原课中文](53.md#zh-53-06) · [Original EN](53.md#en-53-06)　/　[课程对读 · Courses](#courses)

**资金缺口 · Cash shortfall**　给定时点可用现金不足以覆盖付款的差额。 Amount by which available cash falls short of payments at a given time.

![资金缺口 · Cash shortfall — 给定时点可用现金不足以覆盖付款的差额。 Amount by which available cash falls short of payments at a given time.](figures/53-06.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“资金缺口”检查延迟期间最低现金余额。
Link computation to inference, experiments and causal questions. For this exercise, use Cash shortfall to examine lowest balance during delay.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用期初余额加流入再扣流出，标出首次出现的缺口 | 最大回款延迟 | 延迟期间最低现金余额 |
| Add receipts to opening cash and subtract payments to locate the first shortfall | Main receipt delayed | lowest balance during delay |

**初阶 · Beginner**

> 我在做「现金流预测与资金缺口」。用一个虚构小例子教我什么是“资金缺口”。用期初余额加流入再扣流出，标出首次出现的缺口。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Cash flow forecasting. Teach me “Cash shortfall” with a small fictional example. Add receipts to opening cash and subtract payments to locate the first shortfall. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「现金流预测与资金缺口」的资金缺口。A 版先这样做。用期初余额加流入再扣流出，标出首次出现的缺口。B 版只改这个条件——最大回款延迟。把变化与不变量分列。提交延迟期间最低现金余额。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Cash shortfall in Cash flow forecasting. Version A — Add receipts to opening cash and subtract payments to locate the first shortfall. Change only this condition in B — Main receipt delayed. Compare what changes and what holds. Document lowest balance during delay. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以财务分析员的视角评审「现金流预测与资金缺口」。材料为[已脱敏台账、期间、币种和原始凭证]。本题要检查资金缺口。用期初余额加流入再扣流出，标出首次出现的缺口。先记录原判断，再引入情境“最大回款延迟”。按同一期间勾稽两项记录，保留未解释差额交由会计人员复核。把每项金额连到来源、计算和需确认的口径。重点复核延迟期间最低现金余额。解释取舍时考虑这一点——同一期间的收支总数可能掩盖先付款后收款的时点差。未实测的部分写成待验证假设。

> Review Cash flow forecasting in the role of the financial analyst using fictional or redacted material. Use [Redacted ledger, period, currency and source records]. Focus on Cash shortfall. Add receipts to opening cash and subtract payments to locate the first shortfall. Record the initial decision before the change “Main receipt delayed”. Reconcile two records for the same period and flag unresolved differences for accounting review. Trace each amount to a source, calculation and open accounting question. Verify lowest balance during delay. Justify your decision in light of this observation — Period totals can hide payments falling due before receipts arrive. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

同一期间的收支总数可能掩盖先付款后收款的时点差。
Period totals can hide payments falling due before receipts arrive.

**方法借鉴 · Method transfer**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　/　[研究原文 · Source](https://arxiv.org/abs/2606.29955)

验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。 哪一点也适用于“最大回款延迟”的情境？
Check values, formulas and charts separately. Offsetting errors can preserve a total. Which part transfers to the variation “Main receipt delayed”?


---

<a id="t53-07"></a>

## 53.07　部门预算与实际差异 · Budget variances

[本章目录 · Tasks](#tasks)　/　[原课中文](53.md#zh-53-07) · [Original EN](53.md#en-53-07)　/　[课程对读 · Courses](#courses)

**预算差异 · Budget variance**　实际数与预算数的差额及原因。 The difference between actual and budgeted figures with its cause.

![预算差异 · Budget variance — 实际数与预算数的差额及原因。 The difference between actual and budgeted figures with its cause.](figures/53-07.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“预算差异”检查价格和数量影响分解。
Link computation to inference, experiments and causal questions. For this exercise, use Budget variance to examine price and volume effects.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把超支科目按价格因素和数量因素拆分 | 数量达标但单价改变 | 价格和数量影响分解 |
| Split the overrun into price and volume components | Price changes only | price and volume effects |

**初阶 · Beginner**

> 我在做「部门预算与实际差异」。用一个虚构小例子教我什么是“预算差异”。把超支科目按价格因素和数量因素拆分。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Budget variances. Teach me “Budget variance” with a small fictional example. Split the overrun into price and volume components. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「部门预算与实际差异」的预算差异。A 版先这样做。把超支科目按价格因素和数量因素拆分。B 版只改这个条件——数量达标但单价改变。把变化与不变量分列。提交价格和数量影响分解。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Budget variance in Budget variances. Version A — Split the overrun into price and volume components. Change only this condition in B — Price changes only. Compare what changes and what holds. Document price and volume effects. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以财务分析员的视角评审「部门预算与实际差异」。材料为[已脱敏台账、期间、币种和原始凭证]。本题要检查预算差异。把超支科目按价格因素和数量因素拆分。先记录原判断，再引入情境“数量达标但单价改变”。按同一期间勾稽两项记录，保留未解释差额交由会计人员复核。把每项金额连到来源、计算和需确认的口径。重点复核价格和数量影响分解。解释取舍时考虑这一点——笼统说超了钱无法判断该找采购还是生产。未实测的部分写成待验证假设。

> Review Budget variances in the role of the financial analyst using fictional or redacted material. Use [Redacted ledger, period, currency and source records]. Focus on Budget variance. Split the overrun into price and volume components. Record the initial decision before the change “Price changes only”. Reconcile two records for the same period and flag unresolved differences for accounting review. Trace each amount to a source, calculation and open accounting question. Verify price and volume effects. Justify your decision in light of this observation — A vague overrun cannot be traced to procurement or production. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

笼统说超了钱无法判断该找采购还是生产。
A vague overrun cannot be traced to procurement or production.

**方法借鉴 · Method transfer**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　/　[研究原文 · Source](https://arxiv.org/abs/2606.29955)

验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。 哪一点也适用于“数量达标但单价改变”的情境？
Check values, formulas and charts separately. Offsetting errors can preserve a total. Which part transfers to the variation “Price changes only”?


---

<a id="t53-08"></a>

## 53.08　成本分摊与毛利分析 · Cost allocation and margins

**[加练 M122　多个成本动因如何分摊 · Allocate costs across activities · Practice](fieldbook/practice-21.md#m122)**

> 从[订单、工时、换线与检验记录]按活动分费用池。比较按件数与按作业量分摊，核对总额并解释产品排名变化。

> Pool [orders, labor, setups and inspections] by activity. Compare unit and activity allocations, reconcile totals and explain product rank shifts.

[本章目录 · Tasks](#tasks)　/　[原课中文](53.md#zh-53-08) · [Original EN](53.md#en-53-08)　/　[课程对读 · Courses](#courses)

**分摊基础 · Allocation base**　把共同成本分配到各对象的依据。 The criterion used to spread shared costs across units.

![分摊基础 · Allocation base — 把共同成本分配到各对象的依据。 The criterion used to spread shared costs across units.](figures/53-08.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“分摊基础”检查两套分摊下总额勾稽。
Link computation to inference, experiments and causal questions. For this exercise, use Allocation base to examine reconciliation under both allocations.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 按各部门实际用电度数分配水电费 | 按工时改为按件 | 两套分摊下总额勾稽 |
| Allocate utilities by each department’s metered usage | Units replace labour hours | reconciliation under both allocations |

**初阶 · Beginner**

> 我在做「成本分摊与毛利分析」。用一个虚构小例子教我什么是“分摊基础”。按各部门实际用电度数分配水电费。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Cost allocation and margins. Teach me “Allocation base” with a small fictional example. Allocate utilities by each department’s metered usage. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「成本分摊与毛利分析」的分摊基础。A 版先这样做。按各部门实际用电度数分配水电费。B 版只改这个条件——按工时改为按件。把变化与不变量分列。提交两套分摊下总额勾稽。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Allocation base in Cost allocation and margins. Version A — Allocate utilities by each department’s metered usage. Change only this condition in B — Units replace labour hours. Compare what changes and what holds. Document reconciliation under both allocations. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以财务分析员的视角评审「成本分摊与毛利分析」。材料为[已脱敏台账、期间、币种和原始凭证]。本题要检查分摊基础。按各部门实际用电度数分配水电费。先记录原判断，再引入情境“按工时改为按件”。按同一期间勾稽两项记录，保留未解释差额交由会计人员复核。把每项金额连到来源、计算和需确认的口径。重点复核两套分摊下总额勾稽。解释取舍时考虑这一点——按人头均摊会让用电少的部门多承担。未实测的部分写成待验证假设。

> Review Cost allocation and margins in the role of the financial analyst using fictional or redacted material. Use [Redacted ledger, period, currency and source records]. Focus on Allocation base. Allocate utilities by each department’s metered usage. Record the initial decision before the change “Units replace labour hours”. Reconcile two records for the same period and flag unresolved differences for accounting review. Trace each amount to a source, calculation and open accounting question. Verify reconciliation under both allocations. Justify your decision in light of this observation — Equal per-head splits make low-usage departments pay more than they consume. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

按人头均摊会让用电少的部门多承担。
Equal per-head splits make low-usage departments pay more than they consume.

**方法借鉴 · Method transfer**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　/　[研究原文 · Source](https://arxiv.org/abs/2606.29955)

验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。 哪一点也适用于“按工时改为按件”的情境？
Check values, formulas and charts separately. Offsetting errors can preserve a total. Which part transfers to the variation “Units replace labour hours”?


---

<a id="t53-09"></a>

## 53.09　盈亏平衡与情景模型 · Break-even and scenarios

[本章目录 · Tasks](#tasks)　/　[原课中文](53.md#zh-53-09) · [Original EN](53.md#en-53-09)　/　[课程对读 · Courses](#courses)

**盈亏平衡点 · Break-even point**　总收入恰好等于总成本的销量。 The sales volume where total revenue equals total cost.

![盈亏平衡点 · Break-even point — 总收入恰好等于总成本的销量。 The sales volume where total revenue equals total cost.](figures/53-09.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“盈亏平衡点”检查含与不含一次性成本的情境。
Link computation to inference, experiments and causal questions. For this exercise, use Break-even point to examine scenarios with and without one-off cost.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在单一产品且单位贡献毛利为正时，用固定成本除以单位贡献毛利 | 成本含一次性支出 | 含与不含一次性成本的情境 |
| For one product with positive unit contribution, divide fixed cost by unit contribution | One-off cost included | scenarios with and without one-off cost |

**初阶 · Beginner**

> 我在做「盈亏平衡与情景模型」。用一个虚构小例子教我什么是“盈亏平衡点”。在单一产品且单位贡献毛利为正时，用固定成本除以单位贡献毛利。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Break-even and scenarios. Teach me “Break-even point” with a small fictional example. For one product with positive unit contribution, divide fixed cost by unit contribution. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「盈亏平衡与情景模型」的盈亏平衡点。A 版先这样做。在单一产品且单位贡献毛利为正时，用固定成本除以单位贡献毛利。B 版只改这个条件——成本含一次性支出。把变化与不变量分列。提交含与不含一次性成本的情境。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Break-even point in Break-even and scenarios. Version A — For one product with positive unit contribution, divide fixed cost by unit contribution. Change only this condition in B — One-off cost included. Compare what changes and what holds. Document scenarios with and without one-off cost. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以财务分析员的视角评审「盈亏平衡与情景模型」。材料为[已脱敏台账、期间、币种和原始凭证]。本题要检查盈亏平衡点。在单一产品且单位贡献毛利为正时，用固定成本除以单位贡献毛利。先记录原判断，再引入情境“成本含一次性支出”。按同一期间勾稽两项记录，保留未解释差额交由会计人员复核。把每项金额连到来源、计算和需确认的口径。重点复核含与不含一次性成本的情境。解释取舍时考虑这一点——每件贡献先抵固定成本，单位贡献或售价变化时要重算。未实测的部分写成待验证假设。

> Review Break-even and scenarios in the role of the financial analyst using fictional or redacted material. Use [Redacted ledger, period, currency and source records]. Focus on Break-even point. For one product with positive unit contribution, divide fixed cost by unit contribution. Record the initial decision before the change “One-off cost included”. Reconcile two records for the same period and flag unresolved differences for accounting review. Trace each amount to a source, calculation and open accounting question. Verify scenarios with and without one-off cost. Justify your decision in light of this observation — Each unit contributes toward fixed costs. Changes in price or unit contribution require recalculation. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

每件贡献先抵固定成本，单位贡献或售价变化时要重算。
Each unit contributes toward fixed costs. Changes in price or unit contribution require recalculation.

**方法借鉴 · Method transfer**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　/　[研究原文 · Source](https://arxiv.org/abs/2606.29955)

验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。 哪一点也适用于“成本含一次性支出”的情境？
Check values, formulas and charts separately. Offsetting errors can preserve a total. Which part transfers to the variation “One-off cost included”?


---

<a id="t53-10"></a>

## 53.10　经营分析与管理层报告 · Management reporting

[本章目录 · Tasks](#tasks)　/　[原课中文](53.md#zh-53-10) · [Original EN](53.md#en-53-10)　/　[课程对读 · Courses](#courses)

**管理会计报告 · Management report**　面向内部决策编制的财务分析文件。 A financial analysis prepared for internal decision-making.

![管理会计报告 · Management report — 面向内部决策编制的财务分析文件。 A financial analysis prepared for internal decision-making.](figures/53-10.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“管理会计报告”检查缺失部门对应的汇总项目。
Link computation to inference, experiments and causal questions. For this exercise, use Management report to examine total affected by omitted department.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把毛利率变化拆成有证据的因素和待验证假设 | 漏了一个部门 | 缺失部门对应的汇总项目 |
| Separate supported drivers of margin changes from hypotheses | One division absent | total affected by omitted department |

**初阶 · Beginner**

> 我在做「经营分析与管理层报告」。用一个虚构小例子教我什么是“管理会计报告”。把毛利率变化拆成有证据的因素和待验证假设。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Management reporting. Teach me “Management report” with a small fictional example. Separate supported drivers of margin changes from hypotheses. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「经营分析与管理层报告」的管理会计报告。A 版先这样做。把毛利率变化拆成有证据的因素和待验证假设。B 版只改这个条件——漏了一个部门。把变化与不变量分列。提交缺失部门对应的汇总项目。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Management report in Management reporting. Version A — Separate supported drivers of margin changes from hypotheses. Change only this condition in B — One division absent. Compare what changes and what holds. Document total affected by omitted department. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以财务分析员的视角评审「经营分析与管理层报告」。材料为[已脱敏台账、期间、币种和原始凭证]。本题要检查管理会计报告。把毛利率变化拆成有证据的因素和待验证假设。先记录原判断，再引入情境“漏了一个部门”。按同一期间勾稽两项记录，保留未解释差额交由会计人员复核。把每项金额连到来源、计算和需确认的口径。重点复核缺失部门对应的汇总项目。解释取舍时考虑这一点——只报数字不给原因管理层无法决定下一步动作。未实测的部分写成待验证假设。

> Review Management reporting in the role of the financial analyst using fictional or redacted material. Use [Redacted ledger, period, currency and source records]. Focus on Management report. Separate supported drivers of margin changes from hypotheses. Record the initial decision before the change “One division absent”. Reconcile two records for the same period and flag unresolved differences for accounting review. Trace each amount to a source, calculation and open accounting question. Verify total affected by omitted department. Justify your decision in light of this observation — Numbers without causes leave management unable to act. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只报数字不给原因管理层无法决定下一步动作。
Numbers without causes leave management unable to act.

**方法借鉴 · Method transfer**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　/　[研究原文 · Source](https://arxiv.org/abs/2606.29955)

验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。 哪一点也适用于“漏了一个部门”的情境？
Check values, formulas and charts separately. Offsetting errors can preserve a total. Which part transfers to the variation “One division absent”?


---

<a id="t53-11"></a>

## 53.11　报销、发票与内控 · Expenses, invoices and controls

[本章目录 · Tasks](#tasks)　/　[原课中文](53.md#zh-53-11) · [Original EN](53.md#en-53-11)　/　[课程对读 · Courses](#courses)

**内控缺陷 · Control deficiency**　未能有效防止或发现错报的流程漏洞。 A process gap that fails to prevent or detect misstatements.

![内控缺陷 · Control deficiency — 未能有效防止或发现错报的流程漏洞。 A process gap that fails to prevent or detect misstatements.](figures/53-11.png)

**课程方法 · Course lens**　[宾夕法尼亚大学沃顿商学院 · Wharton, University of Pennsylvania — 财务会计导论 · Financial accounting](https://www.coursera.org/learn/wharton-accounting/)

从财务报表与披露理解会计记录如何支持分析。 本题用“内控缺陷”检查欠缺日期的复核环节。
Trace how reporting and disclosures support analysis of financial statements. For this exercise, use Control deficiency to examine undated review stage.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 按给定规则对照申请、审批记录和例外授权 | 复核记录没有日期 | 欠缺日期的复核环节 |
| Compare requests, approvals and documented exceptions with the supplied policy | Review undated | undated review stage |

**初阶 · Beginner**

> 我在做「报销、发票与内控」。用一个虚构小例子教我什么是“内控缺陷”。按给定规则对照申请、审批记录和例外授权。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Expenses, invoices and controls. Teach me “Control deficiency” with a small fictional example. Compare requests, approvals and documented exceptions with the supplied policy. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「报销、发票与内控」的内控缺陷。A 版先这样做。按给定规则对照申请、审批记录和例外授权。B 版只改这个条件——复核记录没有日期。把变化与不变量分列。提交欠缺日期的复核环节。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Control deficiency in Expenses, invoices and controls. Version A — Compare requests, approvals and documented exceptions with the supplied policy. Change only this condition in B — Review undated. Compare what changes and what holds. Document undated review stage. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以财务分析员的视角评审「报销、发票与内控」。材料为[已脱敏台账、期间、币种和原始凭证]。本题要检查内控缺陷。按给定规则对照申请、审批记录和例外授权。先记录原判断，再引入情境“复核记录没有日期”。按同一期间勾稽两项记录，保留未解释差额交由会计人员复核。把每项金额连到来源、计算和需确认的口径。重点复核欠缺日期的复核环节。解释取舍时考虑这一点——缺签可能是证据不全，不能直接认定存在违规。未实测的部分写成待验证假设。

> Review Expenses, invoices and controls in the role of the financial analyst using fictional or redacted material. Use [Redacted ledger, period, currency and source records]. Focus on Control deficiency. Compare requests, approvals and documented exceptions with the supplied policy. Record the initial decision before the change “Review undated”. Reconcile two records for the same period and flag unresolved differences for accounting review. Trace each amount to a source, calculation and open accounting question. Verify undated review stage. Justify your decision in light of this observation — A missing sign-off may reflect incomplete records and does not prove misconduct. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

缺签可能是证据不全，不能直接认定存在违规。
A missing sign-off may reflect incomplete records and does not prove misconduct.

**方法借鉴 · Method transfer**　[R53 财表与规则 · Financial rules](STUDIO-RESEARCH.md#r53)　/　[研究原文 · Source](https://arxiv.org/abs/2603.11339)

保留合规样本和人为改错样本。学术基准不能代替审计意见。 哪一点也适用于“复核记录没有日期”的情境？
Keep a conforming example beside a seeded error. Benchmark scores cannot stand in for an audit. Which part transfers to the variation “Review undated”?


---

<a id="t53-12"></a>

## 53.12　审计证据与底稿目录 · Audit evidence and workpapers

[本章目录 · Tasks](#tasks)　/　[原课中文](53.md#zh-53-12) · [Original EN](53.md#en-53-12)　/　[课程对读 · Courses](#courses)

**审计底稿 · Audit working paper**　记录审计程序执行过程和结论的文件。 Documentation of audit procedures performed and conclusions reached.

![审计底稿 · Audit working paper — 记录审计程序执行过程和结论的文件。 Documentation of audit procedures performed and conclusions reached.](figures/53-12.png)

**课程方法 · Course lens**　[宾夕法尼亚大学沃顿商学院 · Wharton, University of Pennsylvania — 财务会计导论 · Financial accounting](https://www.coursera.org/learn/wharton-accounting/)

从财务报表与披露理解会计记录如何支持分析。 本题用“审计底稿”检查样本编号与原始文件缺口。
Trace how reporting and disclosures support analysis of financial statements. For this exercise, use Audit working paper to examine sample ID and missing source.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用索引号关联程序、证据、结论和复核状态 | 样本找不到原件 | 样本编号与原始文件缺口 |
| Link the procedure, evidence, conclusion and review status by reference ID | Original unavailable | sample ID and missing source |

**初阶 · Beginner**

> 我在做「审计证据与底稿目录」。用一个虚构小例子教我什么是“审计底稿”。用索引号关联程序、证据、结论和复核状态。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Audit evidence and workpapers. Teach me “Audit working paper” with a small fictional example. Link the procedure, evidence, conclusion and review status by reference ID. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「审计证据与底稿目录」的审计底稿。A 版先这样做。用索引号关联程序、证据、结论和复核状态。B 版只改这个条件——样本找不到原件。把变化与不变量分列。提交样本编号与原始文件缺口。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Audit working paper in Audit evidence and workpapers. Version A — Link the procedure, evidence, conclusion and review status by reference ID. Change only this condition in B — Original unavailable. Compare what changes and what holds. Document sample ID and missing source. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以财务分析员的视角评审「审计证据与底稿目录」。材料为[已脱敏台账、期间、币种和原始凭证]。本题要检查审计底稿。用索引号关联程序、证据、结论和复核状态。先记录原判断，再引入情境“样本找不到原件”。按同一期间勾稽两项记录，保留未解释差额交由会计人员复核。把每项金额连到来源、计算和需确认的口径。重点复核样本编号与原始文件缺口。解释取舍时考虑这一点——没有底稿支撑的结论在复核时会被推翻。未实测的部分写成待验证假设。

> Review Audit evidence and workpapers in the role of the financial analyst using fictional or redacted material. Use [Redacted ledger, period, currency and source records]. Focus on Audit working paper. Link the procedure, evidence, conclusion and review status by reference ID. Record the initial decision before the change “Original unavailable”. Reconcile two records for the same period and flag unresolved differences for accounting review. Trace each amount to a source, calculation and open accounting question. Verify sample ID and missing source. Justify your decision in light of this observation — Conclusions without supporting papers get overturned during review. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

没有底稿支撑的结论在复核时会被推翻。
Conclusions without supporting papers get overturned during review.

**方法借鉴 · Method transfer**　[R53 财表与规则 · Financial rules](STUDIO-RESEARCH.md#r53)　/　[研究原文 · Source](https://arxiv.org/abs/2603.11339)

保留合规样本和人为改错样本。学术基准不能代替审计意见。 哪一点也适用于“样本找不到原件”的情境？
Keep a conforming example beside a seeded error. Benchmark scores cannot stand in for an audit. Which part transfers to the variation “Original unavailable”?


---

<a id="t53-13"></a>

## 53.13　企业税务材料准备 · Business tax preparation files

[本章目录 · Tasks](#tasks)　/　[原课中文](53.md#zh-53-13) · [Original EN](53.md#en-53-13)　/　[课程对读 · Courses](#courses)

**纳税申报 · Tax filing**　向税务机关报送税款计算和缴纳的行为。 Submitting tax calculations and payments to the authority.

![纳税申报 · Tax filing — 向税务机关报送税款计算和缴纳的行为。 Submitting tax calculations and payments to the authority.](figures/53-13.png)

**课程方法 · Course lens**　[宾夕法尼亚大学沃顿商学院 · Wharton, University of Pennsylvania — 财务会计导论 · Financial accounting](https://www.coursera.org/learn/wharton-accounting/)

从财务报表与披露理解会计记录如何支持分析。 本题用“纳税申报”检查表格适用年度与凭证年份。
Trace how reporting and disclosures support analysis of financial statements. For this exercise, use Tax filing to examine form year and record year.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 编制账面金额与申报材料差异表，注明待核原因 | 税表对应年度不同 | 表格适用年度与凭证年份 |
| Build a reconciliation of book and filing figures with reasons pending review | Different reporting year | form year and record year |

**初阶 · Beginner**

> 我在做「企业税务材料准备」。用一个虚构小例子教我什么是“纳税申报”。编制账面金额与申报材料差异表，注明待核原因。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Business tax preparation files. Teach me “Tax filing” with a small fictional example. Build a reconciliation of book and filing figures with reasons pending review. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「企业税务材料准备」的纳税申报。A 版先这样做。编制账面金额与申报材料差异表，注明待核原因。B 版只改这个条件——税表对应年度不同。把变化与不变量分列。提交表格适用年度与凭证年份。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Tax filing in Business tax preparation files. Version A — Build a reconciliation of book and filing figures with reasons pending review. Change only this condition in B — Different reporting year. Compare what changes and what holds. Document form year and record year. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以财务分析员的视角评审「企业税务材料准备」。材料为[已脱敏台账、期间、币种和原始凭证]。本题要检查纳税申报。编制账面金额与申报材料差异表，注明待核原因。先记录原判断，再引入情境“税表对应年度不同”。按同一期间勾稽两项记录，保留未解释差额交由会计人员复核。把每项金额连到来源、计算和需确认的口径。重点复核表格适用年度与凭证年份。解释取舍时考虑这一点——适用口径不同可能产生合理差异，应保留调整依据给税务人员确认。未实测的部分写成待验证假设。

> Review Business tax preparation files in the role of the financial analyst using fictional or redacted material. Use [Redacted ledger, period, currency and source records]. Focus on Tax filing. Build a reconciliation of book and filing figures with reasons pending review. Record the initial decision before the change “Different reporting year”. Reconcile two records for the same period and flag unresolved differences for accounting review. Trace each amount to a source, calculation and open accounting question. Verify form year and record year. Justify your decision in light of this observation — Different bases may explain variances. Retain support for tax review. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

适用口径不同可能产生合理差异，应保留调整依据给税务人员确认。
Different bases may explain variances. Retain support for tax review.

**方法借鉴 · Method transfer**　[R53 财表与规则 · Financial rules](STUDIO-RESEARCH.md#r53)　/　[研究原文 · Source](https://arxiv.org/abs/2603.11339)

保留合规样本和人为改错样本。学术基准不能代替审计意见。 哪一点也适用于“税表对应年度不同”的情境？
Keep a conforming example beside a seeded error. Benchmark scores cannot stand in for an audit. Which part transfers to the variation “Different reporting year”?


---

<a id="t53-14"></a>

## 53.14　融资资料与尽调问答 · Fundraising data rooms

[本章目录 · Tasks](#tasks)　/　[原课中文](53.md#zh-53-14) · [Original EN](53.md#en-53-14)　/　[课程对读 · Courses](#courses)

**尽职调查 · Due diligence**　投资方对目标公司全面核查的过程。 An investor’s comprehensive examination of a target company.

![尽职调查 · Due diligence — 投资方对目标公司全面核查的过程。 An investor’s comprehensive examination of a target company.](figures/53-14.png)

**课程方法 · Course lens**　[宾夕法尼亚大学沃顿商学院 · Wharton, University of Pennsylvania — 财务会计导论 · Financial accounting](https://www.coursera.org/learn/wharton-accounting/)

从财务报表与披露理解会计记录如何支持分析。 本题用“尽职调查”检查汇总数字待索取的明细。
Trace how reporting and disclosures support analysis of financial statements. For this exercise, use Due diligence to examine breakdown required for summary.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 只按授权清单编排脱敏文件、版本和待答问题 | 卖方只给汇总 | 汇总数字待索取的明细 |
| Index redacted files, versions and open questions according to an authorized list | Summary only | breakdown required for summary |

**初阶 · Beginner**

> 我在做「融资资料与尽调问答」。用一个虚构小例子教我什么是“尽职调查”。只按授权清单编排脱敏文件、版本和待答问题。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Fundraising data rooms. Teach me “Due diligence” with a small fictional example. Index redacted files, versions and open questions according to an authorized list. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「融资资料与尽调问答」的尽职调查。A 版先这样做。只按授权清单编排脱敏文件、版本和待答问题。B 版只改这个条件——卖方只给汇总。把变化与不变量分列。提交汇总数字待索取的明细。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Due diligence in Fundraising data rooms. Version A — Index redacted files, versions and open questions according to an authorized list. Change only this condition in B — Summary only. Compare what changes and what holds. Document breakdown required for summary. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以财务分析员的视角评审「融资资料与尽调问答」。材料为[已脱敏台账、期间、币种和原始凭证]。本题要检查尽职调查。只按授权清单编排脱敏文件、版本和待答问题。先记录原判断，再引入情境“卖方只给汇总”。按同一期间勾稽两项记录，保留未解释差额交由会计人员复核。把每项金额连到来源、计算和需确认的口径。重点复核汇总数字待索取的明细。解释取舍时考虑这一点——记录授权范围和版本，有助于避免误用旧材料或超范围披露。未实测的部分写成待验证假设。

> Review Fundraising data rooms in the role of the financial analyst using fictional or redacted material. Use [Redacted ledger, period, currency and source records]. Focus on Due diligence. Index redacted files, versions and open questions according to an authorized list. Record the initial decision before the change “Summary only”. Reconcile two records for the same period and flag unresolved differences for accounting review. Trace each amount to a source, calculation and open accounting question. Verify breakdown required for summary. Justify your decision in light of this observation — Tracking scope and versions reduces outdated evidence and excessive disclosure. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

记录授权范围和版本，有助于避免误用旧材料或超范围披露。
Tracking scope and versions reduces outdated evidence and excessive disclosure.

**方法借鉴 · Method transfer**　[R53 财表与规则 · Financial rules](STUDIO-RESEARCH.md#r53)　/　[研究原文 · Source](https://arxiv.org/abs/2603.11339)

保留合规样本和人为改错样本。学术基准不能代替审计意见。 哪一点也适用于“卖方只给汇总”的情境？
Keep a conforming example beside a seeded error. Benchmark scores cannot stand in for an audit. Which part transfers to the variation “Summary only”?

[回到本章 · Top](#start)　/　[全部工作室 · All studios](STUDIOS.md)　/　[**54　法律、合同与合规 · Law, contracts & compliance**](studio-54.md)
