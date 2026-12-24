# 加练 · Practice　新型交互、设备与空间计算 · Sensors, devices and spatial interaction

[按任务找课 · Menu](README.md)　/　[术语图解 · Terms](TERMS.md)　/　[旧课加练 · Practice](PRACTICE.md)　/　[离线选词 · Picker](README.md#picker)

先把方括号换成自己的材料。图中箭头指示阅读顺序，双箭头用于对照，问号表示待核。例值只用来演示。多轮对话请在需要你作选择时暂停。<br>
Replace bracketed inputs. Arrows guide reading, double arrows compare and question marks flag checks. Keep illustrative values separate. Pause at user decisions in multi-turn tasks.

[M169 同一盏灯收到相反指令 · Arbitrate smart-home rules](#m169)　/　[M170 虚拟标注怎样固定在真实物体上 · Trace spatial anchor drift](#m170)　/　[M171 传感器离线与数值没变 · Distinguish stale sensor readings](#m171)　/　[M172 语音助手被打断后接着说 · Resume after interruption](#m172)　/　[M173 手机改一半换电脑继续 · Resume work on a second device](#m173)

<a id="m169"></a>

## M169　同一盏灯收到相反指令 · Arbitrate smart-home rules

原课 · Related lesson　[85.07　优先级与接管 · Overrides](../project-85.md#s07)

**先试一句 · Try this**

> 把[传感器、手动开关和定时规则]排成事件线。模拟人刚关灯又触发感应，写明手动优先持续多久、何时恢复自动。

> Interleave [sensor, manual and scheduled commands]. After a manual switch-off, trigger motion. Define the override duration and when automation resumes.

### 指令仲裁 · Command arbitration

处理同时冲突的控制要求。<br>
Rule resolving competing commands.

图例 · Example　`On ↔ Off`

![指令仲裁 · Command arbitration — On ↔ Off](fig/M169.svg)

**初阶 · Beginner**

> 看[传感器、手动开关和定时规则]，用一句大白话解释“指令仲裁”。相反命令由哪一条优先？请指出我能自己核对的一处细节。

> Explain “Command arbitration” in plain language using [sensor, manual and scheduled commands]. Which conflicting command takes precedence? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 把[传感器、手动开关和定时规则]排成事件线。模拟人刚关灯又触发感应，写明手动优先持续多久、何时恢复自动。重点检查“指令仲裁”。相反命令由哪一条优先？并排列出两种情况，标明共同条件、关键差别和出处。

> Interleave [sensor, manual and scheduled commands]. After a manual switch-off, trigger motion. Define the override duration and when automation resumes. Focus on “Command arbitration”. Which conflicting command takes precedence? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 把[传感器、手动开关和定时规则]排成事件线。模拟人刚关灯又触发感应，写明手动优先持续多久、何时恢复自动。请按“指令仲裁”（处理同时冲突的控制要求）核验。相反命令由哪一条优先？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Interleave [sensor, manual and scheduled commands]. After a manual switch-off, trigger motion. Define the override duration and when automation resumes. Audit “Command arbitration” using this definition — Rule resolving competing commands. Which conflicting command takes precedence? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

只看最终状态会漏掉冲突来源。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Final state alone hides competing triggers. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-29.md)

<a id="m170"></a>

## M170　虚拟标注怎样固定在真实物体上 · Trace spatial anchor drift

原课 · Related lesson　[17.15　增强现实与虚拟现实体验 · AR and VR experiences](../studio-17.md#t17-15)

**先试一句 · Try this**

> 拿[授权实景标注录屏]中三个稳定参照物，逐帧比较视角改变、暂时遮挡和重新进入后的锚点位移。区分目标移动与跟踪漂移。

> Use three landmarks in [annotated footage]. Track anchors through camera motion, occlusion and return. Separate object motion from tracking drift.

### 空间锚点 · Spatial anchor

将虚拟内容绑定到环境参照的标记。<br>
Reference tying virtual content to a location.

图例 · Example　`Room point → Label`

![空间锚点 · Spatial anchor — Room point → Label](fig/M170.svg)

**初阶 · Beginner**

> 看[授权实景标注录屏]，用一句大白话解释“空间锚点”。移动视角后标记还贴合吗？请指出我能自己核对的一处细节。

> Explain “Spatial anchor” in plain language using [annotated footage]. Does the marker stay aligned after moving? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 拿[授权实景标注录屏]中三个稳定参照物，逐帧比较视角改变、暂时遮挡和重新进入后的锚点位移。区分目标移动与跟踪漂移。重点检查“空间锚点”。移动视角后标记还贴合吗？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Use three landmarks in [annotated footage]. Track anchors through camera motion, occlusion and return. Separate object motion from tracking drift. Focus on “Spatial anchor”. Does the marker stay aligned after moving? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 拿[授权实景标注录屏]中三个稳定参照物，逐帧比较视角改变、暂时遮挡和重新进入后的锚点位移。区分目标移动与跟踪漂移。请按“空间锚点”（将虚拟内容绑定到环境参照的标记）核验。移动视角后标记还贴合吗？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Use three landmarks in [annotated footage]. Track anchors through camera motion, occlusion and return. Separate object motion from tracking drift. Audit “Spatial anchor” using this definition — Reference tying virtual content to a location. Does the marker stay aligned after moving? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

相机移动可暴露标注漂移。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Camera motion reveals drift. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-29.md)

<a id="m171"></a>

## M171　传感器离线与数值没变 · Distinguish stale sensor readings

原课 · Related lesson　[362　物联网监测系统 · IoT monitoring](../labs-22.md#l362)

**先试一句 · Try this**

> 把[模拟遥测记录]的采样时间、到达时间和最后心跳分开。判断哪些曲线平坦是有新读数，哪些只是重复旧值。

> Separate measurement, arrival and heartbeat times in [mock telemetry]. Distinguish fresh constant values from repeated stale readings.

### 数据新鲜度 · Data freshness

距最近有效更新经过多久。<br>
Age of the latest valid update.

图例 · Example　`Value 20 ↔ Last seen?`

![数据新鲜度 · Data freshness — Value 20 ↔ Last seen?](fig/M171.svg)

**初阶 · Beginner**

> 看[模拟遥测记录]，用一句大白话解释“数据新鲜度”。最后一次有效上报在何时？请指出我能自己核对的一处细节。

> Explain “Data freshness” in plain language using [mock telemetry]. When was the last valid report? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 把[模拟遥测记录]的采样时间、到达时间和最后心跳分开。判断哪些曲线平坦是有新读数，哪些只是重复旧值。重点检查“数据新鲜度”。最后一次有效上报在何时？并排列出两种情况，标明共同条件、关键差别和出处。

> Separate measurement, arrival and heartbeat times in [mock telemetry]. Distinguish fresh constant values from repeated stale readings. Focus on “Data freshness”. When was the last valid report? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 把[模拟遥测记录]的采样时间、到达时间和最后心跳分开。判断哪些曲线平坦是有新读数，哪些只是重复旧值。请按“数据新鲜度”（距最近有效更新经过多久）核验。最后一次有效上报在何时？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Separate measurement, arrival and heartbeat times in [mock telemetry]. Distinguish fresh constant values from repeated stale readings. Audit “Data freshness” using this definition — Age of the latest valid update. When was the last valid report? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

旧读数会伪装成环境稳定。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Stale data can look like stability. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-29.md)

<a id="m172"></a>

## M172　语音助手被打断后接着说 · Resume after interruption

原课 · Related lesson　[117　实时语音助手 · Real-time voice assistant](../labs-02.md#l117)

**先试一句 · Try this**

> 根据[对话时间线]标用户插话处、系统已经播出的词和取消的动作，写恢复时的一句最短确认。

> Use [turn timeline] to mark interruptions, spoken words and canceled actions. Draft the shortest confirmation to resume.

### 中断恢复 · Interruption recovery

从已确认位置继续被打断的交互。<br>
Resuming from a confirmed point.

图例 · Example　`Step 2 → Resume 3?`

![中断恢复 · Interruption recovery — Step 2 → Resume 3?](fig/M172.svg)

**初阶 · Beginner**

> 看[对话时间线]，用一句大白话解释“中断恢复”。哪一步已经确认完成？请指出我能自己核对的一处细节。

> Explain “Interruption recovery” in plain language using [turn timeline]. Which step has confirmed completion? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 根据[对话时间线]标用户插话处、系统已经播出的词和取消的动作，写恢复时的一句最短确认。重点检查“中断恢复”。哪一步已经确认完成？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Use [turn timeline] to mark interruptions, spoken words and canceled actions. Draft the shortest confirmation to resume. Focus on “Interruption recovery”. Which step has confirmed completion? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 根据[对话时间线]标用户插话处、系统已经播出的词和取消的动作，写恢复时的一句最短确认。请按“中断恢复”（从已确认位置继续被打断的交互）核验。哪一步已经确认完成？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Use [turn timeline] to mark interruptions, spoken words and canceled actions. Draft the shortest confirmation to resume. Audit “Interruption recovery” using this definition — Resuming from a confirmed point. Which step has confirmed completion? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

重复执行已完成步骤可能产生副作用。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Repeating finished actions can have side effects. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-29.md)

<a id="m173"></a>

## M173　手机改一半换电脑继续 · Resume work on a second device

原课 · Related lesson　[C562　手机与电脑跨端接力 · Phone-to-desktop continuity](../prompts/cases-03.md#c562)

**先试一句 · Try this**

> 按[两端记录]核对页面位置、已保存版本和草稿差异。给出继续、另存与请求确认三条分支。

> Compare location, saved version and drafts in [two device logs]. Offer resume, save separately and ask-first branches.

### 跨端接续 · Cross-device handoff

把未完成的任务状态转移到另一设备。<br>
Moving unfinished task state between devices.

图例 · Example　`Phone draft → Desktop`

![跨端接续 · Cross-device handoff — Phone draft → Desktop](fig/M173.svg)

**初阶 · Beginner**

> 看[两端记录]，用一句大白话解释“跨端接续”。换设备后草稿是哪一版？请指出我能自己核对的一处细节。

> Explain “Cross-device handoff” in plain language using [two device logs]. Which draft version appears after switching? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 按[两端记录]核对页面位置、已保存版本和草稿差异。给出继续、另存与请求确认三条分支。重点检查“跨端接续”。换设备后草稿是哪一版？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Compare location, saved version and drafts in [two device logs]. Offer resume, save separately and ask-first branches. Focus on “Cross-device handoff”. Which draft version appears after switching? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 按[两端记录]核对页面位置、已保存版本和草稿差异。给出继续、另存与请求确认三条分支。请按“跨端接续”（把未完成的任务状态转移到另一设备）核验。换设备后草稿是哪一版？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Compare location, saved version and drafts in [two device logs]. Offer resume, save separately and ask-first branches. Audit “Cross-device handoff” using this definition — Moving unfinished task state between devices. Which draft version appears after switching? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

只同步正文可能漏掉选项和版本。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Text sync may omit selections and versions. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-29.md)
