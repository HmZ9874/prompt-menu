# 加练 · Practice　日历、旅行、场馆与票务 · Calendars, travel and seating

[按任务找课 · Menu](README.md)　/　[术语图解 · Terms](TERMS.md)　/　[旧课加练 · Practice](PRACTICE.md)　/　[离线选词 · Picker](README.md#picker)

先把方括号换成自己的材料。图中箭头指示阅读顺序，双箭头用于对照，问号表示待核。例值只用来演示。多轮对话请在需要你作选择时暂停。<br>
Replace bracketed inputs. Arrows guide reading, double arrows compare and question marks flag checks. Keep illustrative values separate. Pause at user decisions in multi-turn tasks.

[M022 大站换乘时间够不够 · Check a connection from platform to platform](#m022)　/　[M023 远程团队跨夏令时开会 · Schedule through clock changes](#m023)　/　[M024 旅行临时去掉一站 · Remove a stop mid-trip](#m024)　/　[M025 校车临时调整站点 · Explain a temporary shuttle stop](#m025)

<a id="m022"></a>

## M022　大站换乘时间够不够 · Check a connection from platform to platform

原课 · Related lesson　[50.08　通勤方式与换乘比较 · Commuting options](../studio-50.md#t50-08)

**先试一句 · Try this**

> 按[站内地图、车次和停止检票时间]分段计步行、等电梯、换层与检票。比较理论换乘和留有缓冲的版本，未知时长列区间。

> Trace [station map, trains and gate cutoff] through walks, lifts, levels and checks. Compare minimum and buffered transfers with time ranges.

### 换乘余量 · Transfer slack

可用时间扣除各段耗时后的余额。<br>
Available time minus transfer tasks.

图例 · Example　`20−16 = 4 min`

![换乘余量 · Transfer slack — 20−16 = 4 min](fig/M022.svg)

**初阶 · Beginner**

> 看[站内地图、车次和停止检票时间]，用一句大白话解释“换乘余量”。扣除换乘步骤还剩几分钟？请指出我能自己核对的一处细节。

> Explain “Transfer slack” in plain language using [station map, trains and gate cutoff]. How many transfer minutes remain? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 按[站内地图、车次和停止检票时间]分段计步行、等电梯、换层与检票。比较理论换乘和留有缓冲的版本，未知时长列区间。重点检查“换乘余量”。扣除换乘步骤还剩几分钟？列出输入、单位或适用范围、推导和复核结果。把假设与实测值分开，缺的数据留空。

> Trace [station map, trains and gate cutoff] through walks, lifts, levels and checks. Compare minimum and buffered transfers with time ranges. Focus on “Transfer slack”. How many transfer minutes remain? Report inputs, units or scope, derivation and a check. Separate assumptions from observations and leave missing entries blank.

**高阶 · Advanced**

> 按[站内地图、车次和停止检票时间]分段计步行、等电梯、换层与检票。比较理论换乘和留有缓冲的版本，未知时长列区间。请按“换乘余量”（可用时间扣除各段耗时后的余额）核验。扣除换乘步骤还剩几分钟？先声明计算或判断成立的条件，正向推一次，再反向代回或用第二种方法核对。指出舍入、单位或边界如何影响结论。

> Trace [station map, trains and gate cutoff] through walks, lifts, levels and checks. Compare minimum and buffered transfers with time ranges. Audit “Transfer slack” using this definition — Available time minus transfer tasks. How many transfer minutes remain? State the assumptions, derive the result, then check by substitution or a second method. Assess sensitivity to rounding, units or boundaries where relevant.

**专业人士为什么这样写 · Why professionals ask this way**

换站台和排队会消耗表面空档。保留原始口径和中间量，复核时就能找到分歧发生在哪一步。<br>
Platform changes and queues consume the gap. Keeping the conventions and intermediate results makes discrepancies traceable.

[↑ 组内目录 · Group index](practice-04.md)

<a id="m023"></a>

## M023　远程团队跨夏令时开会 · Schedule through clock changes

原课 · Related lesson　[C1171　跨时区日历与预约协调 · Cross-zone scheduling](../prompts/cases-47.md#c1171)

**先试一句 · Try this**

> 按[地点、日期和本地工作时间]分别计算换时前后两周的重叠时段，写明以哪个地区时钟为准。

> Compare overlap before and after clock changes using [places, dates and hours]. State which local clock anchors the meeting.

### 墙钟时间 · Wall time

所在地钟表显示的时刻。<br>
Local civil clock reading.

图例 · Example　`09 local ↔ UTC?`

![墙钟时间 · Wall time — 09 local ↔ UTC?](fig/M023.svg)

**初阶 · Beginner**

> 看[地点、日期和本地工作时间]，用一句大白话解释“墙钟时间”。改时那周谁的本地时间变了？请指出我能自己核对的一处细节。

> Explain “Wall time” in plain language using [places, dates and hours]. Whose local hour shifts that week? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 按[地点、日期和本地工作时间]分别计算换时前后两周的重叠时段，写明以哪个地区时钟为准。重点检查“墙钟时间”。改时那周谁的本地时间变了？并排列出两种情况，标明共同条件、关键差别和出处。

> Compare overlap before and after clock changes using [places, dates and hours]. State which local clock anchors the meeting. Focus on “Wall time”. Whose local hour shifts that week? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 按[地点、日期和本地工作时间]分别计算换时前后两周的重叠时段，写明以哪个地区时钟为准。请按“墙钟时间”（所在地钟表显示的时刻）核验。改时那周谁的本地时间变了？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Compare overlap before and after clock changes using [places, dates and hours]. State which local clock anchors the meeting. Audit “Wall time” using this definition — Local civil clock reading. Whose local hour shifts that week? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

不同地点可能在不同日期改时。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Clocks can change on different dates. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-04.md)

<a id="m024"></a>

## M024　旅行临时去掉一站 · Remove a stop mid-trip

原课 · Related lesson　[409　多代与无障碍旅行 · Accessible family travel](../labs-25.md#l409)

**先试一句 · Try this**

> 从[行程和预订]删去一站，重新核对受影响的住宿、接驳和已付款项目，保留未受影响部分。

> Remove one stop from [bookings] and recheck affected stays, transfers and payments. Preserve the unaffected plan.

### 路线重连 · Route reconnection

删除停靠点后重查前后连接。<br>
Rechecking links after removing a stop.

图例 · Example　`A B C → A to C?`

![路线重连 · Route reconnection — A B C → A to C?](fig/M024.svg)

**初阶 · Beginner**

> 看[行程和预订]，用一句大白话解释“路线重连”。删除中间站后能直达吗？请指出我能自己核对的一处细节。

> Explain “Route reconnection” in plain language using [bookings]. Is a direct route available after removal? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 从[行程和预订]删去一站，重新核对受影响的住宿、接驳和已付款项目，保留未受影响部分。重点检查“路线重连”。删除中间站后能直达吗？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Remove one stop from [bookings] and recheck affected stays, transfers and payments. Preserve the unaffected plan. Focus on “Route reconnection”. Is a direct route available after removal? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 从[行程和预订]删去一站，重新核对受影响的住宿、接驳和已付款项目，保留未受影响部分。请按“路线重连”（删除停靠点后重查前后连接）核验。删除中间站后能直达吗？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Remove one stop from [bookings] and recheck affected stays, transfers and payments. Preserve the unaffected plan. Audit “Route reconnection” using this definition — Rechecking links after removing a stop. Is a direct route available after removal? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

删一站后未必仍有直达车。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Direct service may disappear. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-04.md)

<a id="m025"></a>

## M025　校车临时调整站点 · Explain a temporary shuttle stop

原课 · Related lesson　[413　校园与园区接驳 · Shuttle service design](../labs-25.md#l413)

**先试一句 · Try this**

> 依据[原站和新站地图]写出变动日期、方向、临时地标和恢复条件，另列需要向运营方确认的空白。

> Use [two maps] to describe dates, direction, temporary landmarks and resumption conditions. List missing operator information.

### 站点替换 · Stop substitution

把旧停靠点映射到临时站点。<br>
Mapping a regular stop to a temporary one.

图例 · Example　`Stop B → Temp C`

![站点替换 · Stop substitution — Stop B → Temp C](fig/M025.svg)

**初阶 · Beginner**

> 看[原站和新站地图]，用一句大白话解释“站点替换”。哪一天恢复原站点？请指出我能自己核对的一处细节。

> Explain “Stop substitution” in plain language using [two maps]. When does the original stop return? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 依据[原站和新站地图]写出变动日期、方向、临时地标和恢复条件，另列需要向运营方确认的空白。重点检查“站点替换”。哪一天恢复原站点？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Use [two maps] to describe dates, direction, temporary landmarks and resumption conditions. List missing operator information. Focus on “Stop substitution”. When does the original stop return? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 依据[原站和新站地图]写出变动日期、方向、临时地标和恢复条件，另列需要向运营方确认的空白。请按“站点替换”（把旧停靠点映射到临时站点）核验。哪一天恢复原站点？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Use [two maps] to describe dates, direction, temporary landmarks and resumption conditions. List missing operator information. Audit “Stop substitution” using this definition — Mapping a regular stop to a temporary one. When does the original stop return? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

临时变化有生效日和恢复日。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Temporary changes have start and end dates. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-04.md)
