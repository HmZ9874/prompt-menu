# 加练 · Practice　程序行为与软件质量 · Software behavior and quality

[按任务找课 · Menu](README.md)　/　[术语图解 · Terms](TERMS.md)　/　[旧课加练 · Practice](PRACTICE.md)　/　[离线选词 · Picker](README.md#picker)

先把方括号换成自己的材料。图中箭头指示阅读顺序，双箭头用于对照，问号表示待核。例值只用来演示。多轮对话请在需要你作选择时暂停。<br>
Replace bracketed inputs. Arrows guide reading, double arrows compare and question marks flag checks. Keep illustrative values separate. Pause at user decisions in multi-turn tasks.

[M045 把失败例子缩到最小 · Minimize a failing input](#m045)　/　[M046 分页时数据在变怎么办 · Trace pagination over changing data](#m046)　/　[M047 找出哪次改动第一次引入错误 · Locate the first failing revision](#m047)　/　[M048 重复点击会不会下两次单 · Check repeated submissions](#m048)　/　[M049 插件升级连带哪些版本 · Explain cascading plugin updates](#m049)　/　[M050 给旧代码改名还要保持行为 · Rename without behavior changes](#m050)

<a id="m045"></a>

## M045　把失败例子缩到最小 · Minimize a failing input

原课 · Related lesson　[06.12　测试设计与回归用例 · Test planning and regression suites](../studio-06.md#t06-12)

**先试一句 · Try this**

> 从[有问题的示例文档]每次去掉一部分，按同一失败判据复测。输出最小可复现样例和还没确认能否删除的片段。

> Reduce [failing document] one part at a time under the same failure test. Return a minimal reproducer and any untested removals.

### 最小复现 · Minimal reproducer

仍能触发同一问题的精简输入。<br>
Reduced input preserving a failure.

图例 · Example　`20 lines → 3 lines`

![最小复现 · Minimal reproducer — 20 lines → 3 lines](fig/M045.svg)

**初阶 · Beginner**

> 看[有问题的示例文档]，用一句大白话解释“最小复现”。删到哪一步仍能复现？请指出我能自己核对的一处细节。

> Explain “Minimal reproducer” in plain language using [failing document]. How small is the reproducer? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 从[有问题的示例文档]每次去掉一部分，按同一失败判据复测。输出最小可复现样例和还没确认能否删除的片段。重点检查“最小复现”。删到哪一步仍能复现？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Reduce [failing document] one part at a time under the same failure test. Return a minimal reproducer and any untested removals. Focus on “Minimal reproducer”. How small is the reproducer? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 从[有问题的示例文档]每次去掉一部分，按同一失败判据复测。输出最小可复现样例和还没确认能否删除的片段。请按“最小复现”（仍能触发同一问题的精简输入）核验。删到哪一步仍能复现？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Reduce [failing document] one part at a time under the same failure test. Return a minimal reproducer and any untested removals. Audit “Minimal reproducer” using this definition — Reduced input preserving a failure. How small is the reproducer? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

每删一步复验能避免换成别的问题。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Retesting preserves failure identity. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-08.md)

<a id="m046"></a>

## M046　分页时数据在变怎么办 · Trace pagination over changing data

原课 · Related lesson　[121　后端 API 服务 · API service engineering](../labs-03.md#l121)

**先试一句 · Try this**

> 用[有同分项的列表]模拟翻页期间插入和删除。比较页码和游标两种返回序列，逐个标漏项、重项和排序冲突。

> Insert and remove items between pages of [list with ties]. Compare offset and cursor results for missing, duplicate and unstable items.

### 游标分页 · Cursor pagination

以已读位置标记下一页起点。<br>
Paging from a recorded sort key.

图例 · Example　`Last 18 → After 18`

![游标分页 · Cursor pagination — Last 18 → After 18](fig/M046.svg)

**初阶 · Beginner**

> 看[有同分项的列表]，用一句大白话解释“游标分页”。新增记录会使哪行重复？请指出我能自己核对的一处细节。

> Explain “Cursor pagination” in plain language using [list with ties]. Which inserted row causes repetition? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 用[有同分项的列表]模拟翻页期间插入和删除。比较页码和游标两种返回序列，逐个标漏项、重项和排序冲突。重点检查“游标分页”。新增记录会使哪行重复？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Insert and remove items between pages of [list with ties]. Compare offset and cursor results for missing, duplicate and unstable items. Focus on “Cursor pagination”. Which inserted row causes repetition? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 用[有同分项的列表]模拟翻页期间插入和删除。比较页码和游标两种返回序列，逐个标漏项、重项和排序冲突。请按“游标分页”（以已读位置标记下一页起点）核验。新增记录会使哪行重复？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Insert and remove items between pages of [list with ties]. Compare offset and cursor results for missing, duplicate and unstable items. Audit “Cursor pagination” using this definition — Paging from a recorded sort key. Which inserted row causes repetition? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

新增行会推移固定偏移量。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
New rows can shift offsets. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-08.md)

<a id="m047"></a>

## M047　找出哪次改动第一次引入错误 · Locate the first failing revision

原课 · Related lesson　[06.13　Git 协作与版本发布 · Git workflows and releases](../studio-06.md#t06-13)

**先试一句 · Try this**

> 给[一串版本与可重复检查]选下一次要测的中间版本。画出已知正常和异常边界，遇到无法运行的版本保留不确定范围。

> Choose the next midpoint in [revisions with a repeatable check]. Track known-good and bad bounds and retain uncertainty for untestable revisions.

### 二分定位 · Bisection

在有序范围中反复折半排查。<br>
Repeatedly halving an ordered range.

图例 · Example　`16 builds → 8 left`

![二分定位 · Bisection — 16 builds → 8 left](fig/M047.svg)

**初阶 · Beginner**

> 看[一串版本与可重复检查]，用一句大白话解释“二分定位”。第一次失败前后都可复测吗？请指出我能自己核对的一处细节。

> Explain “Bisection” in plain language using [revisions with a repeatable check]. Can both sides of the first failure be reproduced? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 给[一串版本与可重复检查]选下一次要测的中间版本。画出已知正常和异常边界，遇到无法运行的版本保留不确定范围。重点检查“二分定位”。第一次失败前后都可复测吗？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Choose the next midpoint in [revisions with a repeatable check]. Track known-good and bad bounds and retain uncertainty for untestable revisions. Focus on “Bisection”. Can both sides of the first failure be reproduced? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 给[一串版本与可重复检查]选下一次要测的中间版本。画出已知正常和异常边界，遇到无法运行的版本保留不确定范围。请按“二分定位”（在有序范围中反复折半排查）核验。第一次失败前后都可复测吗？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Choose the next midpoint in [revisions with a repeatable check]. Track known-good and bad bounds and retain uncertainty for untestable revisions. Audit “Bisection” using this definition — Repeatedly halving an ordered range. Can both sides of the first failure be reproduced? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

只有判定稳定且分界清楚才可排除半边。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
A reliable boundary justifies discarding half. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-08.md)

<a id="m048"></a>

## M048　重复点击会不会下两次单 · Check repeated submissions

原课 · Related lesson　[11.11　异常重试与重复执行检查 · Retries and duplicate prevention](../studio-11.md#t11-11)

**先试一句 · Try this**

> 用[模拟订单]重放双击、超时后重试和晚到确认，列应出现的唯一结果和重复记录识别办法。

> Replay a double click, timeout retry and late confirmation for [mock order]. Specify a single intended outcome and duplicate checks.

### 幂等性 · Idempotency

重复同一操作仍保持一次效果。<br>
Repetition has the effect of one operation.

图例 · Example　`2 retries → 1 order`

![幂等性 · Idempotency — 2 retries → 1 order](fig/M048.svg)

**初阶 · Beginner**

> 看[模拟订单]，用一句大白话解释“幂等性”。相同请求会创建第二单吗？请指出我能自己核对的一处细节。

> Explain “Idempotency” in plain language using [mock order]. Can the same request create another order? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 用[模拟订单]重放双击、超时后重试和晚到确认，列应出现的唯一结果和重复记录识别办法。重点检查“幂等性”。相同请求会创建第二单吗？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Replay a double click, timeout retry and late confirmation for [mock order]. Specify a single intended outcome and duplicate checks. Focus on “Idempotency”. Can the same request create another order? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 用[模拟订单]重放双击、超时后重试和晚到确认，列应出现的唯一结果和重复记录识别办法。请按“幂等性”（重复同一操作仍保持一次效果）核验。相同请求会创建第二单吗？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Replay a double click, timeout retry and late confirmation for [mock order]. Specify a single intended outcome and duplicate checks. Audit “Idempotency” using this definition — Repetition has the effect of one operation. Can the same request create another order? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

重试未必表示用户又下了一单。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Retries may represent a single intent. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-08.md)

<a id="m049"></a>

## M049　插件升级连带哪些版本 · Explain cascading plugin updates

原课 · Related lesson　[566　依赖版本与兼容性推理 · Dependency resolution](../prompts/566.md)

**先试一句 · Try this**

> 用[插件依赖表]列可同时安装的组合，找出最小冲突集，注明哪一项缺兼容资料。

> Find installable combinations in [plugin dependencies]. Isolate conflicting requirements and identify missing compatibility evidence.

### 传递依赖 · Transitive dependency

经其他组件间接引入的依赖。<br>
Indirect dependency via another component.

图例 · Example　`A uses B → B needs C`

![传递依赖 · Transitive dependency — A uses B → B needs C](fig/M049.svg)

**初阶 · Beginner**

> 看[插件依赖表]，用一句大白话解释“传递依赖”。哪条间接依赖限制升级？请指出我能自己核对的一处细节。

> Explain “Transitive dependency” in plain language using [plugin dependencies]. Which indirect dependency blocks upgrading? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 用[插件依赖表]列可同时安装的组合，找出最小冲突集，注明哪一项缺兼容资料。重点检查“传递依赖”。哪条间接依赖限制升级？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Find installable combinations in [plugin dependencies]. Isolate conflicting requirements and identify missing compatibility evidence. Focus on “Transitive dependency”. Which indirect dependency blocks upgrading? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 用[插件依赖表]列可同时安装的组合，找出最小冲突集，注明哪一项缺兼容资料。请按“传递依赖”（经其他组件间接引入的依赖）核验。哪条间接依赖限制升级？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Find installable combinations in [plugin dependencies]. Isolate conflicting requirements and identify missing compatibility evidence. Audit “Transitive dependency” using this definition — Indirect dependency via another component. Which indirect dependency blocks upgrading? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

顶层可升级仍可能与下游版本冲突。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Top-level compatibility can hide nested conflicts. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-08.md)

<a id="m050"></a>

## M050　给旧代码改名还要保持行为 · Rename without behavior changes

原课 · Related lesson　[06.11　代码审查与重构 · Code reviews and refactoring](../studio-06.md#t06-11)

**先试一句 · Try this**

> 用[重构前后代码]列对外接口、边界输入和输出不变量，指出最小回归检查。

> Compare [before and after code] for public interfaces, boundary inputs and output invariants. Give minimal regression checks.

### 行为等价 · Behavioral equivalence

改动前后外部观察结果一致。<br>
Same observable outcomes after a change.

图例 · Example　`Before ↔ After`

![行为等价 · Behavioral equivalence — Before ↔ After](fig/M050.svg)

**初阶 · Beginner**

> 看[重构前后代码]，用一句大白话解释“行为等价”。外部调用结果是否一致？请指出我能自己核对的一处细节。

> Explain “Behavioral equivalence” in plain language using [before and after code]. Do callers see the same result? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 用[重构前后代码]列对外接口、边界输入和输出不变量，指出最小回归检查。重点检查“行为等价”。外部调用结果是否一致？并排列出两种情况，标明共同条件、关键差别和出处。

> Compare [before and after code] for public interfaces, boundary inputs and output invariants. Give minimal regression checks. Focus on “Behavioral equivalence”. Do callers see the same result? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 用[重构前后代码]列对外接口、边界输入和输出不变量，指出最小回归检查。请按“行为等价”（改动前后外部观察结果一致）核验。外部调用结果是否一致？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Compare [before and after code] for public interfaces, boundary inputs and output invariants. Give minimal regression checks. Audit “Behavioral equivalence” using this definition — Same observable outcomes after a change. Do callers see the same result? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

仅检查编译会漏掉输出差异。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Compilation can miss changed results. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-08.md)
