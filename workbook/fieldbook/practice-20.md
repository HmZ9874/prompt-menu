# 加练 · Practice　体育、比赛与益智游戏 · Sports, tournaments and puzzles

[按任务找课 · Menu](README.md)　/　[术语图解 · Terms](TERMS.md)　/　[旧课加练 · Practice](PRACTICE.md)　/　[离线选词 · Picker](README.md#picker)

先把方括号换成自己的材料。图中箭头指示阅读顺序，双箭头用于对照，问号表示待核。例值只用来演示。多轮对话请在需要你作选择时暂停。<br>
Replace bracketed inputs. Arrows guide reading, double arrows compare and question marks flag checks. Keep illustrative values separate. Pause at user decisions in multi-turn tasks.

[M113 多人同分怎样逐级判名次 · Apply nested tiebreak rules](#m113)　/　[M114 淘汰赛的轮空、种子与回避 · Build a constrained knockout draw](#m114)　/　[M115 足球越位的时点和参与条件 · Review offside in stages](#m115)　/　[M116 追逐赛的实际用时与到线顺序 · Separate pursuit starts from elapsed time](#m116)　/　[M117 瑞士制线上棋赛重复配对 · Review repeated tournament pairings](#m117)　/　[M118 两圈赛车数据起点没对齐 · Align simulator laps](#m118)

<a id="m113"></a>

## M113　多人同分怎样逐级判名次 · Apply nested tiebreak rules

原课 · Related lesson　[472　体育赛事从报名到颁奖 · Sports event delivery](../labs-30.md#l472)

**先试一句 · Try this**

> 用[模拟赛果和给定规程]只为同分队伍重建小积分表。分出一队后核对是否要从第一条重新比较，逐步保留依据。

> Build a mini-table for tied teams using [mock results and rules]. Check whether criteria restart after one team separates. Show each step.

### 破同分规则 · Tiebreak hierarchy

依次用于区分同分者的条件。<br>
Ordered criteria used to resolve ties.

图例 · Example　`Points tied → Next rule`

![破同分规则 · Tiebreak hierarchy — Points tied → Next rule](fig/M113.svg)

**初阶 · Beginner**

> 看[模拟赛果和给定规程]，用一句大白话解释“破同分规则”。哪一级规则首次分出高下？请指出我能自己核对的一处细节。

> Explain “Tiebreak hierarchy” in plain language using [mock results and rules]. Which tiebreak first resolves the tie? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 用[模拟赛果和给定规程]只为同分队伍重建小积分表。分出一队后核对是否要从第一条重新比较，逐步保留依据。重点检查“破同分规则”。哪一级规则首次分出高下？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Build a mini-table for tied teams using [mock results and rules]. Check whether criteria restart after one team separates. Show each step. Focus on “Tiebreak hierarchy”. Which tiebreak first resolves the tie? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 用[模拟赛果和给定规程]只为同分队伍重建小积分表。分出一队后核对是否要从第一条重新比较，逐步保留依据。请按“破同分规则”（依次用于区分同分者的条件）核验。哪一级规则首次分出高下？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Build a mini-table for tied teams using [mock results and rules]. Check whether criteria restart after one team separates. Show each step. Audit “Tiebreak hierarchy” using this definition — Ordered criteria used to resolve ties. Which tiebreak first resolves the tie? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

不同顺序可能产生不同名次。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Ordering criteria can change rankings. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-20.md)

<a id="m114"></a>

## M114　淘汰赛的轮空、种子与回避 · Build a constrained knockout draw

原课 · Related lesson　[48.11　赛事策划与分组赛程 · Tournaments and fixtures](../studio-48.md#t48-11)

**先试一句 · Try this**

> 按[报名名单和抽签规则]分出种子区、轮空位与首轮回避。列出可能合法的签表及不能同时满足的两条限制。

> Map seeds, byes and first-round exclusions from [draw rules]. Give valid brackets and identify conflicting constraints.

### 轮空 · Bye

本轮无需对局便进入下一轮。<br>
Advancing without a match in that round.

图例 · Example　`8 slots−6 = 2 byes`

![轮空 · Bye — 8 slots−6 = 2 byes](fig/M114.svg)

**初阶 · Beginner**

> 看[报名名单和抽签规则]，用一句大白话解释“轮空”。谁因轮空少打一场？请指出我能自己核对的一处细节。

> Explain “Bye” in plain language using [draw rules]. Who plays one match fewer? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 按[报名名单和抽签规则]分出种子区、轮空位与首轮回避。列出可能合法的签表及不能同时满足的两条限制。重点检查“轮空”。谁因轮空少打一场？列出输入、单位或适用范围、推导和复核结果。把假设与实测值分开，缺的数据留空。

> Map seeds, byes and first-round exclusions from [draw rules]. Give valid brackets and identify conflicting constraints. Focus on “Bye”. Who plays one match fewer? Report inputs, units or scope, derivation and a check. Separate assumptions from observations and leave missing entries blank.

**高阶 · Advanced**

> 按[报名名单和抽签规则]分出种子区、轮空位与首轮回避。列出可能合法的签表及不能同时满足的两条限制。请按“轮空”（本轮无需对局便进入下一轮）核验。谁因轮空少打一场？先声明计算或判断成立的条件，正向推一次，再反向代回或用第二种方法核对。指出舍入、单位或边界如何影响结论。

> Map seeds, byes and first-round exclusions from [draw rules]. Give valid brackets and identify conflicting constraints. Audit “Bye” using this definition — Advancing without a match in that round. Who plays one match fewer? State the assumptions, derive the result, then check by substitution or a second method. Assess sensitivity to rounding, units or boundaries where relevant.

**专业人士为什么这样写 · Why professionals ask this way**

轮空会改变各选手实际场次。保留原始口径和中间量，复核时就能找到分歧发生在哪一步。<br>
Byes change the number of matches played. Keeping the conventions and intermediate results makes discrepancies traceable.

[↑ 组内目录 · Group index](practice-20.md)

<a id="m115"></a>

## M115　足球越位的时点和参与条件 · Review offside in stages

原课 · Related lesson　[664　争议判罚与录像证据 · Officiating and replay evidence](../guides/664.md)

**先试一句 · Try this**

> 按[教学片段和指定规则]锁定队友触球时点，标球、相关防守者和进攻者位置。分开说明位置和后续是否参与，遮挡处保留未知。

> Freeze [training footage] at the relevant teammate touch under [rules]. Separate position from subsequent involvement and preserve uncertainty where obscured.

### 越位位置 · Offside position

按规定时点和参照判断的空间状态。<br>
Spatial status at the specified instant.

图例 · Example　`Position ↔ Involvement`

![越位位置 · Offside position — Position ↔ Involvement](fig/M115.svg)

**初阶 · Beginner**

> 看[教学片段和指定规则]，用一句大白话解释“越位位置”。位置以外有哪些参与证据？请指出我能自己核对的一处细节。

> Explain “Offside position” in plain language using [training footage] + [rules]. What shows involvement beyond position? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 按[教学片段和指定规则]锁定队友触球时点，标球、相关防守者和进攻者位置。分开说明位置和后续是否参与，遮挡处保留未知。重点检查“越位位置”。位置以外有哪些参与证据？并排列出两种情况，标明共同条件、关键差别和出处。

> Freeze [training footage] at the relevant teammate touch under [rules]. Separate position from subsequent involvement and preserve uncertainty where obscured. Focus on “Offside position”. What shows involvement beyond position? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 按[教学片段和指定规则]锁定队友触球时点，标球、相关防守者和进攻者位置。分开说明位置和后续是否参与，遮挡处保留未知。请按“越位位置”（按规定时点和参照判断的空间状态）核验。位置以外有哪些参与证据？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Freeze [training footage] at the relevant teammate touch under [rules]. Separate position from subsequent involvement and preserve uncertainty where obscured. Audit “Offside position” using this definition — Spatial status at the specified instant. What shows involvement beyond position? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

必须另查是否发生规则规定的参与。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Relevant involvement requires a separate check. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-20.md)

<a id="m116"></a>

## M116　追逐赛的实际用时与到线顺序 · Separate pursuit starts from elapsed time

原课 · Related lesson　[C1114　赛事计时与实时比分系统 · Live scoring system](../prompts/cases-43.md#c1114)

**先试一句 · Try this**

> 把[分批起跑与分段时间]换到统一时钟。分别列赛道上先后、净用时和规则排名，找第一次真正追上的区间。

> Align [staggered starts and splits] to one clock. Compare physical order, elapsed time and official order. Locate the earliest catch interval.

### 净用时 · Elapsed time

终点时刻减去个人实际出发时刻。<br>
Finish time minus individual start time.

图例 · Example　`85−10 = 75 s`

![净用时 · Elapsed time — 85−10 = 75 s](fig/M116.svg)

**初阶 · Beginner**

> 看[分批起跑与分段时间]，用一句大白话解释“净用时”。按个人起点重算谁更快？请指出我能自己核对的一处细节。

> Explain “Elapsed time” in plain language using [staggered starts and splits]. Who is faster after start adjustments? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 把[分批起跑与分段时间]换到统一时钟。分别列赛道上先后、净用时和规则排名，找第一次真正追上的区间。重点检查“净用时”。按个人起点重算谁更快？列出输入、单位或适用范围、推导和复核结果。把假设与实测值分开，缺的数据留空。

> Align [staggered starts and splits] to one clock. Compare physical order, elapsed time and official order. Locate the earliest catch interval. Focus on “Elapsed time”. Who is faster after start adjustments? Report inputs, units or scope, derivation and a check. Separate assumptions from observations and leave missing entries blank.

**高阶 · Advanced**

> 把[分批起跑与分段时间]换到统一时钟。分别列赛道上先后、净用时和规则排名，找第一次真正追上的区间。请按“净用时”（终点时刻减去个人实际出发时刻）核验。按个人起点重算谁更快？先声明计算或判断成立的条件，正向推一次，再反向代回或用第二种方法核对。指出舍入、单位或边界如何影响结论。

> Align [staggered starts and splits] to one clock. Compare physical order, elapsed time and official order. Locate the earliest catch interval. Audit “Elapsed time” using this definition — Finish time minus individual start time. Who is faster after start adjustments? State the assumptions, derive the result, then check by substitution or a second method. Assess sensitivity to rounding, units or boundaries where relevant.

**专业人士为什么这样写 · Why professionals ask this way**

不同起点会改变到线与耗时的排序。保留原始口径和中间量，复核时就能找到分歧发生在哪一步。<br>
Staggered starts can reverse elapsed standings. Keeping the conventions and intermediate results makes discrepancies traceable.

[↑ 组内目录 · Group index](practice-20.md)

<a id="m117"></a>

## M117　瑞士制线上棋赛重复配对 · Review repeated tournament pairings

原课 · Related lesson　[C1121　在线棋赛配对与争议复盘 · Online chess tournaments](../prompts/cases-43.md#c1121)

**先试一句 · Try this**

> 用[赛制和轮次记录]检查重复对手、轮空和颜色分配，指出需要裁判确认的例外。

> Check [pairing records and format] for repeat opponents, byes and color assignments. Flag exceptions for review.

### 配对历史 · Pairing history

已发生过的对阵记录。<br>
Record of earlier opponents.

图例 · Example　`A met B → Check repeat`

![配对历史 · Pairing history — A met B → Check repeat](fig/M117.svg)

**初阶 · Beginner**

> 看[赛制和轮次记录]，用一句大白话解释“配对历史”。哪对棋手本轮已交过手？请指出我能自己核对的一处细节。

> Explain “Pairing history” in plain language using [pairing records and format]. Which proposed opponents already met? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 用[赛制和轮次记录]检查重复对手、轮空和颜色分配，指出需要裁判确认的例外。重点检查“配对历史”。哪对棋手本轮已交过手？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Check [pairing records and format] for repeat opponents, byes and color assignments. Flag exceptions for review. Focus on “Pairing history”. Which proposed opponents already met? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 用[赛制和轮次记录]检查重复对手、轮空和颜色分配，指出需要裁判确认的例外。请按“配对历史”（已发生过的对阵记录）核验。哪对棋手本轮已交过手？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Check [pairing records and format] for repeat opponents, byes and color assignments. Flag exceptions for review. Audit “Pairing history” using this definition — Record of earlier opponents. Which proposed opponents already met? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

积分相近仍可能违反避重复规则。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Similar scores can still yield a forbidden rematch. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-20.md)

<a id="m118"></a>

## M118　两圈赛车数据起点没对齐 · Align simulator laps

原课 · Related lesson　[665　赛车分段与遥测解读 · Lap telemetry comparison](../guides/665.md)

**先试一句 · Try this**

> 把[两圈日志]按相同里程和地标对齐，给出时差首次持续扩大的区间和采样误差。

> Align [lap logs] by distance and landmarks. Locate the first persistent time loss and note sampling error.

### 距离对齐 · Distance alignment

按同一路段位置比较两次记录。<br>
Matching observations at equal track positions.

图例 · Example　`Time axis ↔ Distance axis`

![距离对齐 · Distance alignment — Time axis ↔ Distance axis](fig/M118.svg)

**初阶 · Beginner**

> 看[两圈日志]，用一句大白话解释“距离对齐”。相同距离处各用时多少？请指出我能自己核对的一处细节。

> Explain “Distance alignment” in plain language using [lap logs]. What are the times at equal distance? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 把[两圈日志]按相同里程和地标对齐，给出时差首次持续扩大的区间和采样误差。重点检查“距离对齐”。相同距离处各用时多少？并排列出两种情况，标明共同条件、关键差别和出处。

> Align [lap logs] by distance and landmarks. Locate the first persistent time loss and note sampling error. Focus on “Distance alignment”. What are the times at equal distance? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 把[两圈日志]按相同里程和地标对齐，给出时差首次持续扩大的区间和采样误差。请按“距离对齐”（按同一路段位置比较两次记录）核验。相同距离处各用时多少？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Align [lap logs] by distance and landmarks. Locate the first persistent time loss and note sampling error. Audit “Distance alignment” using this definition — Matching observations at equal track positions. What are the times at equal distance? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

按时刻对齐会比较不同弯道。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Equal times can correspond to different turns. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-20.md)
