# 加练 · Practice　网页、应用与数字交互 · Web and app interaction

[按任务找课 · Menu](README.md)　/　[术语图解 · Terms](TERMS.md)　/　[旧课加练 · Practice](PRACTICE.md)　/　[离线选词 · Picker](README.md#picker)

先把方括号换成自己的材料。图中箭头指示阅读顺序，双箭头用于对照，问号表示待核。例值只用来演示。多轮对话请在需要你作选择时暂停。<br>
Replace bracketed inputs. Arrows guide reading, double arrows compare and question marks flag checks. Keep illustrative values separate. Pause at user decisions in multi-turn tasks.

[M040 多人同时抢最后一个名额 · Explain competing reservations](#m040)　/　[M041 主题切换时语义色怎么保留 · Maintain meaning across UI themes](#m041)　/　[M042 一张截图变响应式页面 · Infer responsive behavior from one screenshot](#m042)　/　[M043 长按和滑动经常误触 · Resolve long-press conflicts](#m043)　/　[M044 离线编辑重新联网 · Reconcile offline changes](#m044)

<a id="m040"></a>

## M040　多人同时抢最后一个名额 · Explain competing reservations

原课 · Related lesson　[144　预约排班平台 · Booking platforms](../labs-04.md#l144)

**先试一句 · Try this**

> 用[预约时间线]模拟两人同时选最后一位、一人支付超时。标明何时占位、释放、确认，给双方各写一版可见状态。

> Simulate two people claiming the last slot in [timeline] and one timeout. Mark hold, release and confirmation and show each person’s view.

### 原子扣减 · Atomic decrement

检查余额和扣减作为同一步操作。<br>
Checking and reducing capacity in one operation.

图例 · Example　`1 seat → 1 success`

![原子扣减 · Atomic decrement — 1 seat → 1 success](fig/M040.svg)

**初阶 · Beginner**

> 看[预约时间线]，用一句大白话解释“原子扣减”。两个请求同时到达谁能成功？请指出我能自己核对的一处细节。

> Explain “Atomic decrement” in plain language using [timeline]. Which simultaneous request gets the slot? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 用[预约时间线]模拟两人同时选最后一位、一人支付超时。标明何时占位、释放、确认，给双方各写一版可见状态。重点检查“原子扣减”。两个请求同时到达谁能成功？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Simulate two people claiming the last slot in [timeline] and one timeout. Mark hold, release and confirmation and show each person’s view. Focus on “Atomic decrement”. Which simultaneous request gets the slot? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 用[预约时间线]模拟两人同时选最后一位、一人支付超时。标明何时占位、释放、确认，给双方各写一版可见状态。请按“原子扣减”（检查余额和扣减作为同一步操作）核验。两个请求同时到达谁能成功？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Simulate two people claiming the last slot in [timeline] and one timeout. Mark hold, release and confirmation and show each person’s view. Audit “Atomic decrement” using this definition — Checking and reducing capacity in one operation. Which simultaneous request gets the slot? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

分开检查时两人可能都看到最后一席。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Separate checks can see the same seat. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-07.md)

<a id="m041"></a>

## M041　主题切换时语义色怎么保留 · Maintain meaning across UI themes

原课 · Related lesson　[37.11　深色主题与配色适配 · Dark themes and color modes](../studio-37.md#t37-11)

**先试一句 · Try this**

> 把[浅色页面]的警告、禁用、选中、链接状态改到深色和高对比主题。逐项写颜色之外需要保留的形状或文字。

> Map warning, disabled, selected and link states in [screen] to dark and high-contrast themes. Specify non-color cues for each.

### 语义色 · Semantic color

用颜色表达功能或状态。<br>
Color assigned by role.

图例 · Example　`Error light ↔ Error dark`

![语义色 · Semantic color — Error light ↔ Error dark](fig/M041.svg)

**初阶 · Beginner**

> 看[浅色页面]，用一句大白话解释“语义色”。换主题后错误仍可识别吗？请指出我能自己核对的一处细节。

> Explain “Semantic color” in plain language using [screen]. Is the error recognizable in both themes? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 把[浅色页面]的警告、禁用、选中、链接状态改到深色和高对比主题。逐项写颜色之外需要保留的形状或文字。重点检查“语义色”。换主题后错误仍可识别吗？并排列出两种情况，标明共同条件、关键差别和出处。

> Map warning, disabled, selected and link states in [screen] to dark and high-contrast themes. Specify non-color cues for each. Focus on “Semantic color”. Is the error recognizable in both themes? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 把[浅色页面]的警告、禁用、选中、链接状态改到深色和高对比主题。逐项写颜色之外需要保留的形状或文字。请按“语义色”（用颜色表达功能或状态）核验。换主题后错误仍可识别吗？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Map warning, disabled, selected and link states in [screen] to dark and high-contrast themes. Specify non-color cues for each. Audit “Semantic color” using this definition — Color assigned by role. Is the error recognizable in both themes? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

主题变化仍应保持含义和可辨性。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Meaning and legibility must survive theme changes. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-07.md)

<a id="m042"></a>

## M042　一张截图变响应式页面 · Infer responsive behavior from one screenshot

原课 · Related lesson　[610　网页截图拆成响应式组件 · Screenshots to responsive components](../guides/610.md)

**先试一句 · Try this**

> 给[截图]分可见事实、候选布局和必须补测的宽度。只交代证据支持的样式，断点另给验证计划。

> Separate observed styling, layout hypotheses and widths to test in [screen]. Give a breakpoint validation plan.

### 布局断点 · Layout breakpoint

内容需要切换排布的宽度。<br>
Width where content changes layout.

图例 · Example　`3 columns → 1 column`

![布局断点 · Layout breakpoint — 3 columns → 1 column](fig/M042.svg)

**初阶 · Beginner**

> 看[截图]，用一句大白话解释“布局断点”。最先在哪个宽度挤压？请指出我能自己核对的一处细节。

> Explain “Layout breakpoint” in plain language using [screen]. Where does crowding begin? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 给[截图]分可见事实、候选布局和必须补测的宽度。只交代证据支持的样式，断点另给验证计划。重点检查“布局断点”。最先在哪个宽度挤压？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Separate observed styling, layout hypotheses and widths to test in [screen]. Give a breakpoint validation plan. Focus on “Layout breakpoint”. Where does crowding begin? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 给[截图]分可见事实、候选布局和必须补测的宽度。只交代证据支持的样式，断点另给验证计划。请按“布局断点”（内容需要切换排布的宽度）核验。最先在哪个宽度挤压？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Separate observed styling, layout hypotheses and widths to test in [screen]. Give a breakpoint validation plan. Audit “Layout breakpoint” using this definition — Width where content changes layout. Where does crowding begin? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

截图只能证明一个宽度下的行为。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
A screenshot shows just one width. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-07.md)

<a id="m043"></a>

## M043　长按和滑动经常误触 · Resolve long-press conflicts

原课 · Related lesson　[613　多种手势抢同一个动作 · Competing gestures](../guides/613.md)

**先试一句 · Try this**

> 依据[动作记录]标出触发时长、移动距离、取消点和替代按钮，推演斜滑时哪个动作生效。

> Use [gestures] to mark duration, distance, cancellation and alternatives. Trace which gesture wins on a diagonal move.

### 手势仲裁 · Gesture arbitration

多个识别条件竞争时选定动作。<br>
Choosing between competing gestures.

图例 · Example　`Hold ↔ Drag`

![手势仲裁 · Gesture arbitration — Hold ↔ Drag](fig/M043.svg)

**初阶 · Beginner**

> 看[动作记录]，用一句大白话解释“手势仲裁”。移动多远应取消长按？请指出我能自己核对的一处细节。

> Explain “Gesture arbitration” in plain language using [gestures]. What movement cancels a hold? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 依据[动作记录]标出触发时长、移动距离、取消点和替代按钮，推演斜滑时哪个动作生效。重点检查“手势仲裁”。移动多远应取消长按？并排列出两种情况，标明共同条件、关键差别和出处。

> Use [gestures] to mark duration, distance, cancellation and alternatives. Trace which gesture wins on a diagonal move. Focus on “Gesture arbitration”. What movement cancels a hold? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 依据[动作记录]标出触发时长、移动距离、取消点和替代按钮，推演斜滑时哪个动作生效。请按“手势仲裁”（多个识别条件竞争时选定动作）核验。移动多远应取消长按？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Use [gestures] to mark duration, distance, cancellation and alternatives. Trace which gesture wins on a diagonal move. Audit “Gesture arbitration” using this definition — Choosing between competing gestures. What movement cancels a hold? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

时间与位移要一起看才能解释误触。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Timing and displacement jointly explain mistakes. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-07.md)

<a id="m044"></a>

## M044　离线编辑重新联网 · Reconcile offline changes

原课 · Related lesson　[141　离线优先应用 · Offline-first applications](../labs-04.md#l141)

**先试一句 · Try this**

> 比较[本地和服务端版本]，逐字段保留共同修改、单侧修改和冲突，写需要人选的最少问题。

> Compare [local and server revisions] field by field and flag shared, one-sided and conflicting edits. Ask only necessary questions.

### 并发编辑 · Concurrent edits

基于同一旧版做出的不同更改。<br>
Separate changes from one base.

图例 · Example　`v1 → v2A v2B`

![并发编辑 · Concurrent edits — v1 → v2A v2B](fig/M044.svg)

**初阶 · Beginner**

> 看[本地和服务端版本]，用一句大白话解释“并发编辑”。两台设备改了同一字段吗？请指出我能自己核对的一处细节。

> Explain “Concurrent edits” in plain language using [local and server revisions]. Did both devices change one field? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 比较[本地和服务端版本]，逐字段保留共同修改、单侧修改和冲突，写需要人选的最少问题。重点检查“并发编辑”。两台设备改了同一字段吗？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Compare [local and server revisions] field by field and flag shared, one-sided and conflicting edits. Ask only necessary questions. Focus on “Concurrent edits”. Did both devices change one field? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 比较[本地和服务端版本]，逐字段保留共同修改、单侧修改和冲突，写需要人选的最少问题。请按“并发编辑”（基于同一旧版做出的不同更改）核验。两台设备改了同一字段吗？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Compare [local and server revisions] field by field and flag shared, one-sided and conflicting edits. Ask only necessary questions. Audit “Concurrent edits” using this definition — Separate changes from one base. Did both devices change one field? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

直接覆盖会丢掉另一方的修改。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Overwriting can discard another edit. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-07.md)
