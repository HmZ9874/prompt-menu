# 加练 · Practice　AI 输出的可靠性与检索质量 · AI answer reliability and retrieval

[按任务找课 · Menu](README.md)　/　[术语图解 · Terms](TERMS.md)　/　[旧课加练 · Practice](PRACTICE.md)　/　[离线选词 · Picker](README.md#picker)

先把方括号换成自己的材料。图中箭头指示阅读顺序，双箭头用于对照，问号表示待核。例值只用来演示。多轮对话请在需要你作选择时暂停。<br>
Replace bracketed inputs. Arrows guide reading, double arrows compare and question marks flag checks. Keep illustrative values separate. Pause at user decisions in multi-turn tasks.

[M150 引用支持的是整句话还是半句话 · Audit citation support at claim level](#m150)　/　[M151 答错是因为没搜到还是读错了 · Isolate retrieval and reading errors](#m151)　/　[M152 搜索要找一个答案还是尽量不漏 · Evaluate different search goals](#m152)　/　[M153 标注有争议时要不要保留多种答案 · Preserve legitimate label disagreement](#m153)　/　[M154 结果相同，过程有没有违反要求 · Check a tool-use trace against constraints](#m154)　/　[M155 分类器什么时候应该多报少漏 · Set a classification threshold for a queue](#m155)　/　[M156 只让 AI 写草稿，不发送 · Draft without sending](#m156)　/　[M157 老题见过所以得分高 · Check for evaluation overlap](#m157)　/　[M158 把一条提示词搬到别的模型 · Port a prompt between models](#m158)

<a id="m150"></a>

## M150　引用支持的是整句话还是半句话 · Audit citation support at claim level

原课 · Related lesson　[108　企业知识问答与引用审计 · Enterprise retrieval and citation audit](../labs-02.md#l108)

**先试一句 · Try this**

> 把[带引用的回答]拆成最小事实，每个事实指向原文短段，分充分支持、仅部分相关、相反和无证据。只改过度延伸的部分。

> Split [cited answer] into atomic claims. Map each to a passage as supported, partial, contradicted or absent. Revise only overreach.

### 引用覆盖 · Citation coverage

出处实际支持的主张范围。<br>
Portion of a claim supported by a source.

图例 · Example　`A and B → A only`

![引用覆盖 · Citation coverage — A and B → A only](fig/M150.svg)

**初阶 · Beginner**

> 看[带引用的回答]，用一句大白话解释“引用覆盖”。哪半句仍无直接依据？请指出我能自己核对的一处细节。

> Explain “Citation coverage” in plain language using [cited answer]. Which clause lacks direct support? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 把[带引用的回答]拆成最小事实，每个事实指向原文短段，分充分支持、仅部分相关、相反和无证据。只改过度延伸的部分。重点检查“引用覆盖”。哪半句仍无直接依据？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Split [cited answer] into atomic claims. Map each to a passage as supported, partial, contradicted or absent. Revise only overreach. Focus on “Citation coverage”. Which clause lacks direct support? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 把[带引用的回答]拆成最小事实，每个事实指向原文短段，分充分支持、仅部分相关、相反和无证据。只改过度延伸的部分。请按“引用覆盖”（出处实际支持的主张范围）核验。哪半句仍无直接依据？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Split [cited answer] into atomic claims. Map each to a passage as supported, partial, contradicted or absent. Revise only overreach. Audit “Citation coverage” using this definition — Portion of a claim supported by a source. Which clause lacks direct support? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

复合句常把多个事实放进一条引用。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Compound claims can exceed one citation. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-26.md)

<a id="m151"></a>

## M151　答错是因为没搜到还是读错了 · Isolate retrieval and reading errors

原课 · Related lesson　[11.06　知识库问答与检索增强（RAG） · Retrieval-augmented Q&A](../studio-11.md#t11-06)

**先试一句 · Try this**

> 对[问题、实际返回片段与答案]先查关键材料是否出现，再把正确片段直接提供给模型重试。区分漏检、错排和有依据仍答错。

> Inspect [query, retrieved passages and answer]. Retest with the correct passage supplied. Separate retrieval misses, ranking errors and misreading.

### 检索归因 · Retrieval diagnosis

区分没取得证据与读错证据。<br>
Separating missing evidence from misreading.

图例 · Example　`Absent ↔ Misread`

![检索归因 · Retrieval diagnosis — Absent ↔ Misread](fig/M151.svg)

**初阶 · Beginner**

> 看[问题、实际返回片段与答案]，用一句大白话解释“检索归因”。证据当时在检索结果里吗？请指出我能自己核对的一处细节。

> Explain “Retrieval diagnosis” in plain language using [query, retrieved passages and answer]. Was the evidence retrieved? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 对[问题、实际返回片段与答案]先查关键材料是否出现，再把正确片段直接提供给模型重试。区分漏检、错排和有依据仍答错。重点检查“检索归因”。证据当时在检索结果里吗？并排列出两种情况，标明共同条件、关键差别和出处。

> Inspect [query, retrieved passages and answer]. Retest with the correct passage supplied. Separate retrieval misses, ranking errors and misreading. Focus on “Retrieval diagnosis”. Was the evidence retrieved? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 对[问题、实际返回片段与答案]先查关键材料是否出现，再把正确片段直接提供给模型重试。区分漏检、错排和有依据仍答错。请按“检索归因”（区分没取得证据与读错证据）核验。证据当时在检索结果里吗？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Inspect [query, retrieved passages and answer]. Retest with the correct passage supplied. Separate retrieval misses, ranking errors and misreading. Audit “Retrieval diagnosis” using this definition — Separating missing evidence from misreading. Was the evidence retrieved? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

两类错误需要改动不同环节。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Each failure needs a different fix. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-26.md)

<a id="m152"></a>

## M152　搜索要找一个答案还是尽量不漏 · Evaluate different search goals

原课 · Related lesson　[115　垂直搜索引擎 · Domain search engine](../labs-02.md#l115)

**先试一句 · Try this**

> 把[查询和人工相关性标签]分成唯一答案、多个合格结果与全面搜集三类。分别检查首个正确位置、前几条质量与漏检项。

> Group [queries and relevance labels] by single answer, acceptable options or exhaustive search. Measure first hit, top results and omissions separately.

### 召回率 · Recall

全部相关项中找回的比例。<br>
Fraction of relevant items retrieved.

图例 · Example　`8/10 = 80%`

![召回率 · Recall — 8/10 = 80%](fig/M152.svg)

**初阶 · Beginner**

> 看[查询和人工相关性标签]，用一句大白话解释“召回率”。遗漏项从哪个对照集查到？请指出我能自己核对的一处细节。

> Explain “Recall” in plain language using [queries and relevance labels]. Which reference set reveals omissions? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 把[查询和人工相关性标签]分成唯一答案、多个合格结果与全面搜集三类。分别检查首个正确位置、前几条质量与漏检项。重点检查“召回率”。遗漏项从哪个对照集查到？列出输入、单位或适用范围、推导和复核结果。把假设与实测值分开，缺的数据留空。

> Group [queries and relevance labels] by single answer, acceptable options or exhaustive search. Measure first hit, top results and omissions separately. Focus on “Recall”. Which reference set reveals omissions? Report inputs, units or scope, derivation and a check. Separate assumptions from observations and leave missing entries blank.

**高阶 · Advanced**

> 把[查询和人工相关性标签]分成唯一答案、多个合格结果与全面搜集三类。分别检查首个正确位置、前几条质量与漏检项。请按“召回率”（全部相关项中找回的比例）核验。遗漏项从哪个对照集查到？先声明计算或判断成立的条件，正向推一次，再反向代回或用第二种方法核对。指出舍入、单位或边界如何影响结论。

> Group [queries and relevance labels] by single answer, acceptable options or exhaustive search. Measure first hit, top results and omissions separately. Audit “Recall” using this definition — Fraction of relevant items retrieved. Which reference set reveals omissions? State the assumptions, derive the result, then check by substitution or a second method. Assess sensitivity to rounding, units or boundaries where relevant.

**专业人士为什么这样写 · Why professionals ask this way**

只看返回结果无法直接数漏项。保留原始口径和中间量，复核时就能找到分歧发生在哪一步。<br>
Returned items alone cannot reveal misses. Keeping the conventions and intermediate results makes discrepancies traceable.

[↑ 组内目录 · Group index](practice-26.md)

<a id="m153"></a>

## M153　标注有争议时要不要保留多种答案 · Preserve legitimate label disagreement

原课 · Related lesson　[C573　数据标注团队与质控 · Annotation operations](../prompts/cases-04.md#c573)

**先试一句 · Try this**

> 对[匿名多标注记录]区分定义缺口、证据不足和存在多种合理读法。给每类安排修订说明、补材料或多标签处理。

> Group [anonymous annotations] into unclear definitions, missing evidence and valid alternate readings. Propose guideline changes, more evidence or multiple labels.

### 标注分歧 · Annotation disagreement

同一材料有不同合理判断。<br>
Different plausible labels for one item.

图例 · Example　`A 2 votes ↔ B 2 votes`

![标注分歧 · Annotation disagreement — A 2 votes ↔ B 2 votes](fig/M153.svg)

**初阶 · Beginner**

> 看[匿名多标注记录]，用一句大白话解释“标注分歧”。分歧是规则含糊还是材料不足？请指出我能自己核对的一处细节。

> Explain “Annotation disagreement” in plain language using [anonymous annotations]. Are rules ambiguous or evidence incomplete? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 对[匿名多标注记录]区分定义缺口、证据不足和存在多种合理读法。给每类安排修订说明、补材料或多标签处理。重点检查“标注分歧”。分歧是规则含糊还是材料不足？并排列出两种情况，标明共同条件、关键差别和出处。

> Group [anonymous annotations] into unclear definitions, missing evidence and valid alternate readings. Propose guideline changes, more evidence or multiple labels. Focus on “Annotation disagreement”. Are rules ambiguous or evidence incomplete? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 对[匿名多标注记录]区分定义缺口、证据不足和存在多种合理读法。给每类安排修订说明、补材料或多标签处理。请按“标注分歧”（同一材料有不同合理判断）核验。分歧是规则含糊还是材料不足？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Group [anonymous annotations] into unclear definitions, missing evidence and valid alternate readings. Propose guideline changes, more evidence or multiple labels. Audit “Annotation disagreement” using this definition — Different plausible labels for one item. Are rules ambiguous or evidence incomplete? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

多数票会掩盖边界案例。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Majority voting can hide boundary cases. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-26.md)

<a id="m154"></a>

## M154　结果相同，过程有没有违反要求 · Check a tool-use trace against constraints

原课 · Related lesson　[106　模型评测与回归平台 · Model evaluation platform](../labs-02.md#l106)

**先试一句 · Try this**

> 把[模拟工具记录]与任务约定逐步对齐。分别检查最终结果、有没有多做一步、是否漏了授权与是否能从日志证明做过。

> Align [simulated tool log] with the task. Score outcome, extra actions, missing approval and whether the log proves execution separately.

### 过程合规 · Process compliance

实际步骤是否符合任务约束。<br>
Whether observed steps satisfy constraints.

图例 · Example　`Right result ↔ Allowed path?`

![过程合规 · Process compliance — Right result ↔ Allowed path?](fig/M154.svg)

**初阶 · Beginner**

> 看[模拟工具记录]，用一句大白话解释“过程合规”。可见记录能证明遵守要求吗？请指出我能自己核对的一处细节。

> Explain “Process compliance” in plain language using [simulated tool log]. Do observed actions establish compliance? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 把[模拟工具记录]与任务约定逐步对齐。分别检查最终结果、有没有多做一步、是否漏了授权与是否能从日志证明做过。重点检查“过程合规”。可见记录能证明遵守要求吗？并排列出两种情况，标明共同条件、关键差别和出处。

> Align [simulated tool log] with the task. Score outcome, extra actions, missing approval and whether the log proves execution separately. Focus on “Process compliance”. Do observed actions establish compliance? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 把[模拟工具记录]与任务约定逐步对齐。分别检查最终结果、有没有多做一步、是否漏了授权与是否能从日志证明做过。请按“过程合规”（实际步骤是否符合任务约束）核验。可见记录能证明遵守要求吗？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Align [simulated tool log] with the task. Score outcome, extra actions, missing approval and whether the log proves execution separately. Audit “Process compliance” using this definition — Whether observed steps satisfy constraints. Do observed actions establish compliance? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

相同答案可以经由不同操作得到。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Many workflows can yield one answer. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-26.md)

<a id="m155"></a>

## M155　分类器什么时候应该多报少漏 · Set a classification threshold for a queue

原课 · Related lesson　[39.10　评估指标与错误分析 · Metrics and error analysis](../studio-39.md#t39-10)

**先试一句 · Try this**

> 用[虚构工单分数、人工标签与每日复核容量]试三个阈值。列误报、漏报和排队量，找哪些阈值超过承接能力。

> Try three cutoffs on [fictional tickets, human labels and review capacity]. Report false alarms, misses and queue load against capacity.

### 判定阈值 · Decision threshold

把分数转换为类别的分界线。<br>
Score boundary used for classification.

图例 · Example　`0.4 ↔ 0.7`

![判定阈值 · Decision threshold — 0.4 ↔ 0.7](fig/M155.svg)

**初阶 · Beginner**

> 看[虚构工单分数、人工标签与每日复核容量]，用一句大白话解释“判定阈值”。门槛下降后误报增加多少？请指出我能自己核对的一处细节。

> Explain “Decision threshold” in plain language using [fictional tickets, human labels and review capacity]. How many extra false alarms follow a lower cutoff? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 用[虚构工单分数、人工标签与每日复核容量]试三个阈值。列误报、漏报和排队量，找哪些阈值超过承接能力。重点检查“判定阈值”。门槛下降后误报增加多少？并排列出两种情况，标明共同条件、关键差别和出处。

> Try three cutoffs on [fictional tickets, human labels and review capacity]. Report false alarms, misses and queue load against capacity. Focus on “Decision threshold”. How many extra false alarms follow a lower cutoff? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 用[虚构工单分数、人工标签与每日复核容量]试三个阈值。列误报、漏报和排队量，找哪些阈值超过承接能力。请按“判定阈值”（把分数转换为类别的分界线）核验。门槛下降后误报增加多少？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Try three cutoffs on [fictional tickets, human labels and review capacity]. Report false alarms, misses and queue load against capacity. Audit “Decision threshold” using this definition — Score boundary used for classification. How many extra false alarms follow a lower cutoff? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

降低门槛可能同时增加命中和误报。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Lower cutoffs can increase both hits and false alarms. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-26.md)

<a id="m156"></a>

## M156　只让 AI 写草稿，不发送 · Draft without sending

原课 · Related lesson　[11.09　人工复核与授权边界 · Human review and approvals](../studio-11.md#t11-09)

**先试一句 · Try this**

> 把[目标与允许动作]写成只读、可起草、必须确认三档。到需要外发或更改线上内容时停下来展示预览。

> Separate reading, drafting and approval in [task]. Stop at a preview before sending or changing live content.

### 执行边界 · Action boundary

明确允许生成草稿到哪一步。<br>
Last permitted action when drafting.

图例 · Example　`Draft → Stop`

![执行边界 · Action boundary — Draft → Stop](fig/M156.svg)

**初阶 · Beginner**

> 看[目标与允许动作]，用一句大白话解释“执行边界”。交付草稿后在哪一步停？请指出我能自己核对的一处细节。

> Explain “Action boundary” in plain language using [task]. Where must work stop after drafting? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 把[目标与允许动作]写成只读、可起草、必须确认三档。到需要外发或更改线上内容时停下来展示预览。重点检查“执行边界”。交付草稿后在哪一步停？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。等我确认后再给下一步。

> Separate reading, drafting and approval in [task]. Stop at a preview before sending or changing live content. Focus on “Action boundary”. Where must work stop after drafting? List the source clues, judgments and missing information with locations I can revisit. Wait for my confirmation before continuing.

**高阶 · Advanced**

> 把[目标与允许动作]写成只读、可起草、必须确认三档。到需要外发或更改线上内容时停下来展示预览。请按“执行边界”（明确允许生成草稿到哪一步）核验。交付草稿后在哪一步停？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。等我确认后再给下一步。

> Separate reading, drafting and approval in [task]. Stop at a preview before sending or changing live content. Audit “Action boundary” using this definition — Last permitted action when drafting. Where must work stop after drafting? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it. Wait for my confirmation before continuing.

**专业人士为什么这样写 · Why professionals ask this way**

生成内容和对外发送需要分别授权。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Drafting and sending require separate authorization. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-26.md)

<a id="m157"></a>

## M157　老题见过所以得分高 · Check for evaluation overlap

原课 · Related lesson　[C574　评测集污染与近重复检查 · Evaluation data overlap audit](../prompts/cases-04.md#c574)

**先试一句 · Try this**

> 在[练习与评估题]中对照改写、同源和近似重复，移除高度重合项后再比较结果。

> Check [practice and test items] for paraphrases, shared sources and near-duplicates. Compare results after exclusion.

### 测试污染 · Test contamination

评测材料已在先前阶段出现。<br>
Prior exposure to evaluation items.

图例 · Example　`Seen ↔ Fresh`

![测试污染 · Test contamination — Seen ↔ Fresh](fig/M157.svg)

**初阶 · Beginner**

> 看[练习与评估题]，用一句大白话解释“测试污染”。换成新题后成绩怎样？请指出我能自己核对的一处细节。

> Explain “Test contamination” in plain language using [practice and test items]. How do scores change on fresh items? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 在[练习与评估题]中对照改写、同源和近似重复，移除高度重合项后再比较结果。重点检查“测试污染”。换成新题后成绩怎样？并排列出两种情况，标明共同条件、关键差别和出处。

> Check [practice and test items] for paraphrases, shared sources and near-duplicates. Compare results after exclusion. Focus on “Test contamination”. How do scores change on fresh items? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 在[练习与评估题]中对照改写、同源和近似重复，移除高度重合项后再比较结果。请按“测试污染”（评测材料已在先前阶段出现）核验。换成新题后成绩怎样？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Check [practice and test items] for paraphrases, shared sources and near-duplicates. Compare results after exclusion. Audit “Test contamination” using this definition — Prior exposure to evaluation items. How do scores change on fresh items? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

记住旧题会高估迁移能力。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Memorization can inflate transfer scores. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-26.md)

<a id="m158"></a>

## M158　把一条提示词搬到别的模型 · Port a prompt between models

原课 · Related lesson　[533　跨模型与跨语言改写提示词 · Prompt adaptation across models and languages](../prompts/533.md)

**先试一句 · Try this**

> 按[两套工具实际能力]保留目标与验收标准，逐项转换图片输入、输出限制和不支持的参数。

> Preserve intent and tests across [two tools]. Translate media inputs and limits, and flag unsupported parameters.

### 跨模型迁移 · Prompt portability

同一要求在不同模型上的表现复现。<br>
Reproducing task requirements across models.

图例 · Example　`Model A ↔ Model B`

![跨模型迁移 · Prompt portability — Model A ↔ Model B](fig/M158.svg)

**初阶 · Beginner**

> 看[两套工具实际能力]，用一句大白话解释“跨模型迁移”。目标模型支持相同工具吗？请指出我能自己核对的一处细节。

> Explain “Prompt portability” in plain language using [two tools]. Does the target model support the same tools? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 按[两套工具实际能力]保留目标与验收标准，逐项转换图片输入、输出限制和不支持的参数。重点检查“跨模型迁移”。目标模型支持相同工具吗？并排列出两种情况，标明共同条件、关键差别和出处。

> Preserve intent and tests across [two tools]. Translate media inputs and limits, and flag unsupported parameters. Focus on “Prompt portability”. Does the target model support the same tools? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 按[两套工具实际能力]保留目标与验收标准，逐项转换图片输入、输出限制和不支持的参数。请按“跨模型迁移”（同一要求在不同模型上的表现复现）核验。目标模型支持相同工具吗？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Preserve intent and tests across [two tools]. Translate media inputs and limits, and flag unsupported parameters. Audit “Prompt portability” using this definition — Reproducing task requirements across models. Does the target model support the same tools? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

输出格式和工具支持可能不同。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Output conventions and tools can differ. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-26.md)
