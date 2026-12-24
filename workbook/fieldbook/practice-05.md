# 加练 · Practice　办公表格、文书与批量核对 · Office records and spreadsheets

[按任务找课 · Menu](README.md)　/　[术语图解 · Terms](TERMS.md)　/　[旧课加练 · Practice](PRACTICE.md)　/　[离线选词 · Picker](README.md#picker)

先把方括号换成自己的材料。图中箭头指示阅读顺序，双箭头用于对照，问号表示待核。例值只用来演示。多轮对话请在需要你作选择时暂停。<br>
Replace bracketed inputs. Arrows guide reading, double arrows compare and question marks flag checks. Keep illustrative values separate. Pause at user decisions in multi-turn tasks.

[M026 多层表头与空白格还原 · Reconstruct multi-level headers](#m026)　/　[M027 表格拖拽哪部分应该锁住 · Trace copied spreadsheet references](#m027)　/　[M028 为什么两张表一连接金额就翻倍 · Explain totals inflated by joins](#m028)　/　[M029 透视表里的百分比到底除以什么 · Trace pivot table denominators](#m029)　/　[M030 一个收件人多条明细怎样套打 · Handle one-to-many document merges](#m030)　/　[M031 公开版文件有没有把信息遮干净 · Check a redacted copy](#m031)　/　[M032 循环引用到底从哪里开始 · Trace a circular formula](#m032)　/　[M033 文件名排序与错号 · Sort versions across inconsistent filenames](#m033)

<a id="m026"></a>

## M026　多层表头与空白格还原 · Reconstruct multi-level headers

原课 · Related lesson　[10.01　扫描件识字与表格还原 · OCR and table reconstruction](../studio-10.md#t10-01)

**先试一句 · Try this**

> 把[跨页合并表]展开成长表。每个数保留行列标题路径，区分空白继承、确实为空和不适用，按原页核回总数。

> Flatten [merged table] with full header paths. Separate inherited blanks, unknowns and inapplicable cells. Reconcile totals by page.

### 层级表头 · Hierarchical header

多行标题共同定义一列。<br>
Multiple labels defining one column.

图例 · Example　`2025 and Q1 → 2025 Q1`

![层级表头 · Hierarchical header — 2025 and Q1 → 2025 Q1](fig/M026.svg)

**初阶 · Beginner**

> 看[跨页合并表]，用一句大白话解释“层级表头”。空白属于合并格还是缺值？请指出我能自己核对的一处细节。

> Explain “Hierarchical header” in plain language using [merged table]. Is the blank merged or missing? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 把[跨页合并表]展开成长表。每个数保留行列标题路径，区分空白继承、确实为空和不适用，按原页核回总数。重点检查“层级表头”。空白属于合并格还是缺值？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Flatten [merged table] with full header paths. Separate inherited blanks, unknowns and inapplicable cells. Reconcile totals by page. Focus on “Hierarchical header”. Is the blank merged or missing? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 把[跨页合并表]展开成长表。每个数保留行列标题路径，区分空白继承、确实为空和不适用，按原页核回总数。请按“层级表头”（多行标题共同定义一列）核验。空白属于合并格还是缺值？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Flatten [merged table] with full header paths. Separate inherited blanks, unknowns and inapplicable cells. Reconcile totals by page. Audit “Hierarchical header” using this definition — Multiple labels defining one column. Is the blank merged or missing? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

只看末行会混淆重复列名。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Leaf headers may repeat. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-05.md)

<a id="m027"></a>

## M027　表格拖拽哪部分应该锁住 · Trace copied spreadsheet references

原课 · Related lesson　[506　可交付的电子表格模板 · Reusable spreadsheet product](../labs-33.md#l506)

**先试一句 · Try this**

> 在[原公式]上模拟向右和向下各复制两格。列出每个引用变到哪里，给出只锁行、只锁列或都锁的理由。

> Copy [formula] two cells down and right. Trace each reference and explain which row or column must stay fixed.

### 混合引用 · Mixed reference

行或列单独锁定的单元格地址。<br>
Cell reference fixing only row or column.

图例 · Example　`$A1 → $A2`

![混合引用 · Mixed reference — $A1 → $A2](fig/M027.svg)

**初阶 · Beginner**

> 看[原公式]，用一句大白话解释“混合引用”。横向填充时哪一列要固定？请指出我能自己核对的一处细节。

> Explain “Mixed reference” in plain language using [formula]. Which column stays fixed when filling across? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 在[原公式]上模拟向右和向下各复制两格。列出每个引用变到哪里，给出只锁行、只锁列或都锁的理由。重点检查“混合引用”。横向填充时哪一列要固定？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Copy [formula] two cells down and right. Trace each reference and explain which row or column must stay fixed. Focus on “Mixed reference”. Which column stays fixed when filling across? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 在[原公式]上模拟向右和向下各复制两格。列出每个引用变到哪里，给出只锁行、只锁列或都锁的理由。请按“混合引用”（行或列单独锁定的单元格地址）核验。横向填充时哪一列要固定？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Copy [formula] two cells down and right. Trace each reference and explain which row or column must stay fixed. Audit “Mixed reference” using this definition — Cell reference fixing only row or column. Which column stays fixed when filling across? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

两个方向填充时变化规律不同。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Filling across and down has different effects. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-05.md)

<a id="m028"></a>

## M028　为什么两张表一连接金额就翻倍 · Explain totals inflated by joins

原课 · Related lesson　[88.07　关联与重复 · Join multiplicity](../project-88.md#s07)

**先试一句 · Try this**

> 用[两份匿名明细]列连接键的出现次数。预测每个键会展开几行，指出金额重复来自哪一边，再核对汇总前后结果。

> Profile key counts in [two tables]. Predict rows per key, identify duplicated amounts and reconcile totals before and after aggregation.

### 连接基数 · Join cardinality

同一键在两侧可配出的行数。<br>
Number of matching pairs per key.

图例 · Example　`2×3 = 6 rows`

![连接基数 · Join cardinality — 2×3 = 6 rows](fig/M028.svg)

**初阶 · Beginner**

> 看[两份匿名明细]，用一句大白话解释“连接基数”。同一键能配出多少行？请指出我能自己核对的一处细节。

> Explain “Join cardinality” in plain language using [two tables]. How many matches arise per key? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 用[两份匿名明细]列连接键的出现次数。预测每个键会展开几行，指出金额重复来自哪一边，再核对汇总前后结果。重点检查“连接基数”。同一键能配出多少行？列出输入、单位或适用范围、推导和复核结果。把假设与实测值分开，缺的数据留空。

> Profile key counts in [two tables]. Predict rows per key, identify duplicated amounts and reconcile totals before and after aggregation. Focus on “Join cardinality”. How many matches arise per key? Report inputs, units or scope, derivation and a check. Separate assumptions from observations and leave missing entries blank.

**高阶 · Advanced**

> 用[两份匿名明细]列连接键的出现次数。预测每个键会展开几行，指出金额重复来自哪一边，再核对汇总前后结果。请按“连接基数”（同一键在两侧可配出的行数）核验。同一键能配出多少行？先声明计算或判断成立的条件，正向推一次，再反向代回或用第二种方法核对。指出舍入、单位或边界如何影响结论。

> Profile key counts in [two tables]. Predict rows per key, identify duplicated amounts and reconcile totals before and after aggregation. Audit “Join cardinality” using this definition — Number of matching pairs per key. How many matches arise per key? State the assumptions, derive the result, then check by substitution or a second method. Assess sensitivity to rounding, units or boundaries where relevant.

**专业人士为什么这样写 · Why professionals ask this way**

汇总前先数匹配行能发现乘倍。保留原始口径和中间量，复核时就能找到分歧发生在哪一步。<br>
Counting matches reveals multiplication. Keeping the conventions and intermediate results makes discrepancies traceable.

[↑ 组内目录 · Group index](practice-05.md)

<a id="m029"></a>

## M029　透视表里的百分比到底除以什么 · Trace pivot table denominators

原课 · Related lesson　[88.11　比率和分母 · Rates and bases](../project-88.md#s11)

**先试一句 · Try this**

> 为[同一份明细]分别做按行、按列和按总计的占比。加一个筛选条件，标哪些分母重算、哪些仍保留全量。

> Compute row, column and grand-total shares from [records]. Apply a filter and show which denominators change or remain fixed.

### 分母范围 · Denominator scope

百分比选用的合计范围。<br>
Total used as a percentage base.

图例 · Example　`Row total ↔ Grand total`

![分母范围 · Denominator scope — Row total ↔ Grand total](fig/M029.svg)

**初阶 · Beginner**

> 看[同一份明细]，用一句大白话解释“分母范围”。分母是行合计还是总计？请指出我能自己核对的一处细节。

> Explain “Denominator scope” in plain language using [records]. Is the denominator row or grand total? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 为[同一份明细]分别做按行、按列和按总计的占比。加一个筛选条件，标哪些分母重算、哪些仍保留全量。重点检查“分母范围”。分母是行合计还是总计？并排列出两种情况，标明共同条件、关键差别和出处。

> Compute row, column and grand-total shares from [records]. Apply a filter and show which denominators change or remain fixed. Focus on “Denominator scope”. Is the denominator row or grand total? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 为[同一份明细]分别做按行、按列和按总计的占比。加一个筛选条件，标哪些分母重算、哪些仍保留全量。请按“分母范围”（百分比选用的合计范围）核验。分母是行合计还是总计？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Compute row, column and grand-total shares from [records]. Apply a filter and show which denominators change or remain fixed. Audit “Denominator scope” using this definition — Total used as a percentage base. Is the denominator row or grand total? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

不同分母回答不同问题。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Each base answers a different question. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-05.md)

<a id="m030"></a>

## M030　一个收件人多条明细怎样套打 · Handle one-to-many document merges

原课 · Related lesson　[507　批量文档与报告生成 · Report generation system](../labs-33.md#l507)

**先试一句 · Try this**

> 按[客户和多笔订单]每人生成一封样稿。检查换页时表头、跨页小计和下一位收件人的边界，先用虚构姓名试跑。

> Merge [customers and orders] into one letter per recipient. Test repeated headers, page subtotals and recipient boundaries with fictional names.

### 主从合并 · Parent-child merge

一份主记录容纳多行明细。<br>
One parent with multiple line items.

图例 · Example　`3 lines → 1 letter`

![主从合并 · Parent-child merge — 3 lines → 1 letter](fig/M030.svg)

**初阶 · Beginner**

> 看[客户和多笔订单]，用一句大白话解释“主从合并”。同一收件人只生成一封吗？请指出我能自己核对的一处细节。

> Explain “Parent-child merge” in plain language using [customers and orders]. Does each recipient get one letter? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 按[客户和多笔订单]每人生成一封样稿。检查换页时表头、跨页小计和下一位收件人的边界，先用虚构姓名试跑。重点检查“主从合并”。同一收件人只生成一封吗？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Merge [customers and orders] into one letter per recipient. Test repeated headers, page subtotals and recipient boundaries with fictional names. Focus on “Parent-child merge”. Does each recipient get one letter? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 按[客户和多笔订单]每人生成一封样稿。检查换页时表头、跨页小计和下一位收件人的边界，先用虚构姓名试跑。请按“主从合并”（一份主记录容纳多行明细）核验。同一收件人只生成一封吗？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Merge [customers and orders] into one letter per recipient. Test repeated headers, page subtotals and recipient boundaries with fictional names. Audit “Parent-child merge” using this definition — One parent with multiple line items. Does each recipient get one letter? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

逐行套打会让收件人收到多份。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Row-wise merges can duplicate letters. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-05.md)

<a id="m031"></a>

## M031　公开版文件有没有把信息遮干净 · Check a redacted copy

原课 · Related lesson　[10.08　文档脱敏与共享版本 · Redacted sharing copies](../studio-10.md#t10-08)

**先试一句 · Try this**

> 按[脱敏标准]列出正文、批注、隐藏页和文件属性的检查项。逐项说明哪些实际看过，哪些需要我在原软件里核对。

> Apply [redaction rules] to text, comments, hidden sheets and properties. Identify what was inspected and what requires the source application.

### 隐藏信息 · Hidden content

正文外仍随文件保留的信息。<br>
Information retained outside visible text.

图例 · Example　`Page ↔ Comments`

![隐藏信息 · Hidden content — Page ↔ Comments](fig/M031.svg)

**初阶 · Beginner**

> 看[脱敏标准]，用一句大白话解释“隐藏信息”。导出版本是否还带批注？请指出我能自己核对的一处细节。

> Explain “Hidden content” in plain language using [redaction rules]. Are comments retained in the export? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 按[脱敏标准]列出正文、批注、隐藏页和文件属性的检查项。逐项说明哪些实际看过，哪些需要我在原软件里核对。重点检查“隐藏信息”。导出版本是否还带批注？并排列出两种情况，标明共同条件、关键差别和出处。

> Apply [redaction rules] to text, comments, hidden sheets and properties. Identify what was inspected and what requires the source application. Focus on “Hidden content”. Are comments retained in the export? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 按[脱敏标准]列出正文、批注、隐藏页和文件属性的检查项。逐项说明哪些实际看过，哪些需要我在原软件里核对。请按“隐藏信息”（正文外仍随文件保留的信息）核验。导出版本是否还带批注？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Apply [redaction rules] to text, comments, hidden sheets and properties. Identify what was inspected and what requires the source application. Audit “Hidden content” using this definition — Information retained outside visible text. Are comments retained in the export? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

视觉遮挡可能保留可检索文字。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Obscured text may remain searchable. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-05.md)

<a id="m032"></a>

## M032　循环引用到底从哪里开始 · Trace a circular formula

原课 · Related lesson　[564　公式依赖与增量重算 · Formula dependency and recalculation](../prompts/564.md)

**先试一句 · Try this**

> 从[报错单元格]沿依赖逐项走一圈，标出第一次返回原单元格的位置，比较两种断开方式会改变哪些输出。

> Follow [cell references] back to the starting cell. Mark the first return and compare two ways to break the cycle.

### 依赖环 · Dependency cycle

公式沿依赖链又回到自身。<br>
Formula chain returning to its start.

图例 · Example　`A B C → A`

![依赖环 · Dependency cycle — A B C → A](fig/M032.svg)

**初阶 · Beginner**

> 看[报错单元格]，用一句大白话解释“依赖环”。沿哪条链回到原公式？请指出我能自己核对的一处细节。

> Explain “Dependency cycle” in plain language using [cell references]. Which chain returns to the original formula? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 从[报错单元格]沿依赖逐项走一圈，标出第一次返回原单元格的位置，比较两种断开方式会改变哪些输出。重点检查“依赖环”。沿哪条链回到原公式？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Follow [cell references] back to the starting cell. Mark the first return and compare two ways to break the cycle. Focus on “Dependency cycle”. Which chain returns to the original formula? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 从[报错单元格]沿依赖逐项走一圈，标出第一次返回原单元格的位置，比较两种断开方式会改变哪些输出。请按“依赖环”（公式沿依赖链又回到自身）核验。沿哪条链回到原公式？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Follow [cell references] back to the starting cell. Mark the first return and compare two ways to break the cycle. Audit “Dependency cycle” using this definition — Formula chain returning to its start. Which chain returns to the original formula? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

改显示结果无法解除循环。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Changing the display leaves the cycle. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-05.md)

<a id="m033"></a>

## M033　文件名排序与错号 · Sort versions across inconsistent filenames

原课 · Related lesson　[10.09　文件命名、归档与去重 · File naming, filing and deduplication](../studio-10.md#t10-09)

**先试一句 · Try this**

> 把[杂乱文件名]拆成项目、日期、版号和状态，先出新旧名称映射，标出重名和无法确定先后的文件。

> Split [filenames] into project, date, version and state. Preview the mapping and flag collisions or ambiguous order.

### 自然排序 · Natural sort

把连续数字按数值比较。<br>
Comparing numeric runs by value.

图例 · Example　`1 10 2 → 1 2 10`

![自然排序 · Natural sort — 1 10 2 → 1 2 10](fig/M033.svg)

**初阶 · Beginner**

> 看[杂乱文件名]，用一句大白话解释“自然排序”。编号十排在二之后吗？请指出我能自己核对的一处细节。

> Explain “Natural sort” in plain language using [filenames]. Does ten follow two? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 把[杂乱文件名]拆成项目、日期、版号和状态，先出新旧名称映射，标出重名和无法确定先后的文件。重点检查“自然排序”。编号十排在二之后吗？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Split [filenames] into project, date, version and state. Preview the mapping and flag collisions or ambiguous order. Focus on “Natural sort”. Does ten follow two? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 把[杂乱文件名]拆成项目、日期、版号和状态，先出新旧名称映射，标出重名和无法确定先后的文件。请按“自然排序”（把连续数字按数值比较）核验。编号十排在二之后吗？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Split [filenames] into project, date, version and state. Preview the mapping and flag collisions or ambiguous order. Audit “Natural sort” using this definition — Comparing numeric runs by value. Does ten follow two? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

字典序会把两位数插入一位数之间。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Lexical order can interleave numeric ranges. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-05.md)
