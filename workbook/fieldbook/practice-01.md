# 加练 · Practice　越用越准的提示词 · Improving prompts by testing

[按任务找课 · Menu](README.md)　/　[术语图解 · Terms](TERMS.md)　/　[旧课加练 · Practice](PRACTICE.md)　/　[离线选词 · Picker](README.md#picker)

先把方括号换成自己的材料。图中箭头指示阅读顺序，双箭头用于对照，问号表示待核。例值只用来演示。多轮对话请在需要你作选择时暂停。<br>
Replace bracketed inputs. Arrows guide reading, double arrows compare and question marks flag checks. Keep illustrative values separate. Pause at user decisions in multi-turn tasks.

[M001 下一问怎样最省事 · Choose the most informative question](#m001)　/　[M002 老板和客户的要求互相冲突 · Conflicting stakeholder requests](#m002)　/　[M003 让 AI 忘掉过时偏好 · Retire an outdated preference](#m003)　/　[M004 同一条提示词反复跑偏 · Diagnose inconsistent answers](#m004)　/　[M005 评分器偏爱更长的答案 · Check whether judges favor length](#m005)

<a id="m001"></a>

## M001　下一问怎样最省事 · Choose the most informative question

原课 · Related lesson　[08.01　让 AI 反问并帮我选 · Guided prompting through questions](../studio-08.md#t08-01)

**先试一句 · Try this**

> 对[几个可能的需求]，列出每个问题能排除哪些选项。先问最能缩小范围且我最容易回答的一题，答完重排。

> For [possible needs], show what each question rules out. Ask the easiest high-value question first and rerank after my answer.

### 信息增益 · Information gain

回答能减少多少不确定性。<br>
Reduction in uncertainty from an answer.

图例 · Example　`8 options → 2 left`

![信息增益 · Information gain — 8 options → 2 left](fig/M001.svg)

**初阶 · Beginner**

> 看[几个可能的需求]，用一句大白话解释“信息增益”。哪一问最能排除备选？请指出我能自己核对的一处细节。

> Explain “Information gain” in plain language using [possible needs]. Which question eliminates most alternatives? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 对[几个可能的需求]，列出每个问题能排除哪些选项。先问最能缩小范围且我最容易回答的一题，答完重排。重点检查“信息增益”。哪一问最能排除备选？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> For [possible needs], show what each question rules out. Ask the easiest high-value question first and rerank after my answer. Focus on “Information gain”. Which question eliminates most alternatives? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 对[几个可能的需求]，列出每个问题能排除哪些选项。先问最能缩小范围且我最容易回答的一题，答完重排。请按“信息增益”（回答能减少多少不确定性）核验。哪一问最能排除备选？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> For [possible needs], show what each question rules out. Ask the easiest high-value question first and rerank after my answer. Audit “Information gain” using this definition — Reduction in uncertainty from an answer. Which question eliminates most alternatives? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

先问能区分多个方案的问题，减少来回确认。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Discriminating questions reduce follow-ups. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-01.md)

<a id="m002"></a>

## M002　老板和客户的要求互相冲突 · Conflicting stakeholder requests

原课 · Related lesson　[08.08　处理互相冲突的要求 · Resolving conflicting constraints](../studio-08.md#t08-08)

**先试一句 · Try this**

> 对[两份要求]按来源、硬约束、偏好分栏。只问会改变方案的冲突，等确认后再合成一版。

> Separate sources, constraints and preferences in [two briefs]. Ask only about conflicts affecting the result before combining them.

### 约束冲突 · Constraint conflict

两项要求无法同时满足。<br>
Incompatible requirements.

图例 · Example　`Under 20 ↔ At least 30`

![约束冲突 · Constraint conflict — Under 20 ↔ At least 30](fig/M002.svg)

**初阶 · Beginner**

> 看[两份要求]，用一句大白话解释“约束冲突”。谁有权决定舍弃哪项？请指出我能自己核对的一处细节。

> Explain “Constraint conflict” in plain language using [two briefs]. Who can authorize a trade-off? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 对[两份要求]按来源、硬约束、偏好分栏。只问会改变方案的冲突，等确认后再合成一版。重点检查“约束冲突”。谁有权决定舍弃哪项？并排列出两种情况，标明共同条件、关键差别和出处。

> Separate sources, constraints and preferences in [two briefs]. Ask only about conflicts affecting the result before combining them. Focus on “Constraint conflict”. Who can authorize a trade-off? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 对[两份要求]按来源、硬约束、偏好分栏。只问会改变方案的冲突，等确认后再合成一版。请按“约束冲突”（两项要求无法同时满足）核验。谁有权决定舍弃哪项？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Separate sources, constraints and preferences in [two briefs]. Ask only about conflicts affecting the result before combining them. Audit “Constraint conflict” using this definition — Incompatible requirements. Who can authorize a trade-off? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

只有让决策者看到取舍才能确认优先级。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Expose trade-offs for the decision owner. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-01.md)

<a id="m003"></a>

## M003　让 AI 忘掉过时偏好 · Retire an outdated preference

原课 · Related lesson　[C579　长期记忆管理与用户更正 · Editable assistant memory](../prompts/cases-04.md#c579)

**先试一句 · Try this**

> 对[偏好记录]区分仅本次例外和长期变更。给出待修改清单，未确认前不要声称已经更新记忆。

> Separate one-off exceptions from lasting changes in [preferences]. List proposed edits without claiming a memory update.

### 偏好失效 · Preference expiry

旧选择不再适用的时间或条件。<br>
Point when an earlier choice lapses.

图例 · Example　`Until Friday → Ask again`

![偏好失效 · Preference expiry — Until Friday → Ask again](fig/M003.svg)

**初阶 · Beginner**

> 看[偏好记录]，用一句大白话解释“偏好失效”。旧偏好何时停止适用？请指出我能自己核对的一处细节。

> Explain “Preference expiry” in plain language using [preferences]. When does the old preference expire? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 对[偏好记录]区分仅本次例外和长期变更。给出待修改清单，未确认前不要声称已经更新记忆。重点检查“偏好失效”。旧偏好何时停止适用？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Separate one-off exceptions from lasting changes in [preferences]. List proposed edits without claiming a memory update. Focus on “Preference expiry”. When does the old preference expire? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 对[偏好记录]区分仅本次例外和长期变更。给出待修改清单，未确认前不要声称已经更新记忆。请按“偏好失效”（旧选择不再适用的时间或条件）核验。旧偏好何时停止适用？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Separate one-off exceptions from lasting changes in [preferences]. List proposed edits without claiming a memory update. Audit “Preference expiry” using this definition — Point when an earlier choice lapses. When does the old preference expire? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

临时例外可能被错误沿用。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Temporary exceptions can persist by mistake. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-01.md)

<a id="m004"></a>

## M004　同一条提示词反复跑偏 · Diagnose inconsistent answers

原课 · Related lesson　[08.11　分析提示词失效原因 · Diagnosing failed prompts](../studio-08.md#t08-11)

**先试一句 · Try this**

> 对[三次回答]找共同误读，逐次只改目标、材料或格式中的一项，标出哪一改动解决了问题。

> Compare [three replies]. Vary only goal, evidence or format per test and identify the change that fixed the error.

### 回归样例 · Regression case

改提示词后要重跑的旧例。<br>
Prior case rerun after an edit.

图例 · Example　`v1 fail ↔ v2 pass`

![回归样例 · Regression case — v1 fail ↔ v2 pass](fig/M004.svg)

**初阶 · Beginner**

> 看[三次回答]，用一句大白话解释“回归样例”。改写后哪条旧例又失败？请指出我能自己核对的一处细节。

> Explain “Regression case” in plain language using [three replies]. Which old case now fails? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 对[三次回答]找共同误读，逐次只改目标、材料或格式中的一项，标出哪一改动解决了问题。重点检查“回归样例”。改写后哪条旧例又失败？并排列出两种情况，标明共同条件、关键差别和出处。

> Compare [three replies]. Vary only goal, evidence or format per test and identify the change that fixed the error. Focus on “Regression case”. Which old case now fails? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 对[三次回答]找共同误读，逐次只改目标、材料或格式中的一项，标出哪一改动解决了问题。请按“回归样例”（改提示词后要重跑的旧例）核验。改写后哪条旧例又失败？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Compare [three replies]. Vary only goal, evidence or format per test and identify the change that fixed the error. Audit “Regression case” using this definition — Prior case rerun after an edit. Which old case now fails? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

固定输入才能定位哪次改写生效。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Fixed inputs isolate the effect of a revision. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-01.md)

<a id="m005"></a>

## M005　评分器偏爱更长的答案 · Check whether judges favor length

原课 · Related lesson　[C576　模型裁判与人类评分校准 · Human calibration of AI judges](../prompts/cases-04.md#c576)

**先试一句 · Try this**

> 把[两个回答]等长改写并交换次序，按原量表盲评，列出随位置或篇幅改变的分数。

> Match the lengths of [two answers], swap order and rescore blindly. Show changes by order and length.

### 长度偏差 · Verbosity bias

偏爱篇幅而非信息的倾向。<br>
Preference for length over substance.

图例 · Example　`80 words ↔ 160 words`

![长度偏差 · Verbosity bias — 80 words ↔ 160 words](fig/M005.svg)

**初阶 · Beginner**

> 看[两个回答]，用一句大白话解释“长度偏差”。等长后排序会反转吗？请指出我能自己核对的一处细节。

> Explain “Verbosity bias” in plain language using [two answers]. Does matching length reverse the ranking? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 把[两个回答]等长改写并交换次序，按原量表盲评，列出随位置或篇幅改变的分数。重点检查“长度偏差”。等长后排序会反转吗？并排列出两种情况，标明共同条件、关键差别和出处。

> Match the lengths of [two answers], swap order and rescore blindly. Show changes by order and length. Focus on “Verbosity bias”. Does matching length reverse the ranking? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 把[两个回答]等长改写并交换次序，按原量表盲评，列出随位置或篇幅改变的分数。请按“长度偏差”（偏爱篇幅而非信息的倾向）核验。等长后排序会反转吗？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Match the lengths of [two answers], swap order and rescore blindly. Show changes by order and length. Audit “Verbosity bias” using this definition — Preference for length over substance. Does matching length reverse the ranking? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

相同事实的长短版能暴露评分偏好。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Match facts to expose length preference. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-01.md)
