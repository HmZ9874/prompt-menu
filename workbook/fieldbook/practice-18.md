# 加练 · Practice　工程读图、仪器和信号 · Engineering diagrams and signals

[按任务找课 · Menu](README.md)　/　[术语图解 · Terms](TERMS.md)　/　[旧课加练 · Practice](PRACTICE.md)　/　[离线选词 · Picker](README.md#picker)

先把方括号换成自己的材料。图中箭头指示阅读顺序，双箭头用于对照，问号表示待核。例值只用来演示。多轮对话请在需要你作选择时暂停。<br>
Replace bracketed inputs. Arrows guide reading, double arrows compare and question marks flag checks. Keep illustrative values separate. Pause at user decisions in multi-turn tasks.

[M104 波形触发点为何一直跑 · Interpret oscilloscope screenshots](#m104)　/　[M105 量具小数位越多越准吗 · Explain excessive decimal precision](#m105)　/　[M106 备用设备共用一个开关 · Trace a shared failure](#m106)

<a id="m104"></a>

## M104　波形触发点为何一直跑 · Interpret oscilloscope screenshots

原课 · Related lesson　[C917　模拟电路与测量误差仿真 · Analog circuit simulation](../prompts/cases-29.md#c917)

**先试一句 · Try this**

> 用[教学波形截图]标每格时间、电压和触发条件。按格估周期和峰峰值，说明哪种变化只会移动显示起点。

> Read [teaching waveform] for time, volts per division and trigger. Estimate period and peak-to-peak value. Explain what shifts the displayed start.

### 触发沿 · Trigger edge

使采样记录对齐的上升或下降变化。<br>
Rising or falling transition used for alignment.

图例 · Example　`Rising ↔ Falling`

![触发沿 · Trigger edge — Rising ↔ Falling](fig/M104.svg)

**初阶 · Beginner**

> 看[教学波形截图]，用一句大白话解释“触发沿”。触发在上升沿还是下降沿？请指出我能自己核对的一处细节。

> Explain “Trigger edge” in plain language using [teaching waveform]. Does the trigger use a rising or falling edge? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 用[教学波形截图]标每格时间、电压和触发条件。按格估周期和峰峰值，说明哪种变化只会移动显示起点。重点检查“触发沿”。触发在上升沿还是下降沿？并排列出两种情况，标明共同条件、关键差别和出处。

> Read [teaching waveform] for time, volts per division and trigger. Estimate period and peak-to-peak value. Explain what shifts the displayed start. Focus on “Trigger edge”. Does the trigger use a rising or falling edge? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 用[教学波形截图]标每格时间、电压和触发条件。按格估周期和峰峰值，说明哪种变化只会移动显示起点。请按“触发沿”（使采样记录对齐的上升或下降变化）核验。触发在上升沿还是下降沿？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Read [teaching waveform] for time, volts per division and trigger. Estimate period and peak-to-peak value. Explain what shifts the displayed start. Audit “Trigger edge” using this definition — Rising or falling transition used for alignment. Does the trigger use a rising or falling edge? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

相同电平可被不同方向穿越。并排核对可以防止把条件变化误读为对象本身的差别。<br>
The same level may be crossed in either direction. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-18.md)

<a id="m105"></a>

## M105　量具小数位越多越准吗 · Explain excessive decimal precision

原课 · Related lesson　[589　测量不确定度表达 · Measurement uncertainty](../prompts/589.md)

**先试一句 · Try this**

> 对[测量与仪器资料]分辨显示分辨率、重复波动和已知偏差，按给定规则给出报告位数。

> Distinguish resolution, repeatability and known bias in [instrument data]. Apply the supplied rounding rule.

### 分辨力 · Resolution

仪器能分开的最小读数变化。<br>
Smallest distinguishable reading change.

图例 · Example　`0.1 ↔ 0.01`

![分辨力 · Resolution — 0.1 ↔ 0.01](fig/M105.svg)

**初阶 · Beginner**

> 看[测量与仪器资料]，用一句大白话解释“分辨力”。读数精细能证明偏差小吗？请指出我能自己核对的一处细节。

> Explain “Resolution” in plain language using [instrument data]. Does fine resolution imply low bias? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 对[测量与仪器资料]分辨显示分辨率、重复波动和已知偏差，按给定规则给出报告位数。重点检查“分辨力”。读数精细能证明偏差小吗？并排列出两种情况，标明共同条件、关键差别和出处。

> Distinguish resolution, repeatability and known bias in [instrument data]. Apply the supplied rounding rule. Focus on “Resolution”. Does fine resolution imply low bias? Compare the cases side by side. Show constants, differences and sources.

**高阶 · Advanced**

> 对[测量与仪器资料]分辨显示分辨率、重复波动和已知偏差，按给定规则给出报告位数。请按“分辨力”（仪器能分开的最小读数变化）核验。读数精细能证明偏差小吗？只改变一个条件，写出两种情况下分别预期看到的结果。指出什么证据能区分两种解释，无法区分时都保留。

> Distinguish resolution, repeatability and known bias in [instrument data]. Apply the supplied rounding rule. Audit “Resolution” using this definition — Smallest distinguishable reading change. Does fine resolution imply low bias? Change one condition at a time. Predict both outcomes and identify evidence distinguishing the alternatives. Keep both readings if unresolved.

**专业人士为什么这样写 · Why professionals ask this way**

显示精细仍可能有系统偏差。并排核对可以防止把条件变化误读为对象本身的差别。<br>
Fine increments can coexist with bias. Matched comparisons separate changes in conditions from differences in the subject.

[↑ 组内目录 · Group index](practice-18.md)

<a id="m106"></a>

## M106　备用设备共用一个开关 · Trace a shared failure

原课 · Related lesson　[647　可靠性框图与失效路径 · Reliability block diagrams](../guides/647.md)

**先试一句 · Try this**

> 在[模拟框图]单独标共用开关，先让它失效再逐支路测试，说明备用为何可能一起中断。

> Mark a shared switch in [mock diagram]. Test its loss before branch failures and explain common interruption.

### 共因失效 · Common-cause failure

同一原因让多个备用路径同时失效。<br>
One cause disabling multiple redundant paths.

图例 · Example　`Shared switch → A and B`

![共因失效 · Common-cause failure — Shared switch → A and B](fig/M106.svg)

**初阶 · Beginner**

> 看[模拟框图]，用一句大白话解释“共因失效”。两个备用路径共用什么？请指出我能自己核对的一处细节。

> Explain “Common-cause failure” in plain language using [mock diagram]. What do redundant paths share? Show me one detail I can verify myself.

**中阶 · Intermediate**

> 在[模拟框图]单独标共用开关，先让它失效再逐支路测试，说明备用为何可能一起中断。重点检查“共因失效”。两个备用路径共用什么？逐项写出原始线索、判断和仍缺的信息，附上能回查的位置。

> Mark a shared switch in [mock diagram]. Test its loss before branch failures and explain common interruption. Focus on “Common-cause failure”. What do redundant paths share? List the source clues, judgments and missing information with locations I can revisit.

**高阶 · Advanced**

> 在[模拟框图]单独标共用开关，先让它失效再逐支路测试，说明备用为何可能一起中断。请按“共因失效”（同一原因让多个备用路径同时失效）核验。两个备用路径共用什么？区分可观察事实、适用规则和推断。构造一个会改变判断的边界例，说明要补查哪一处材料才能排除它。

> Mark a shared switch in [mock diagram]. Test its loss before branch failures and explain common interruption. Audit “Common-cause failure” using this definition — One cause disabling multiple redundant paths. What do redundant paths share? Separate observations, rules and inferences. Construct one boundary case that could change the answer and locate the missing evidence needed to resolve it.

**专业人士为什么这样写 · Why professionals ask this way**

共享依赖会削弱冗余。要求回答指回材料，可以把有依据的判断与待确认的猜测分开。<br>
Shared dependencies weaken redundancy. Requiring a source location distinguishes supported judgments from open assumptions.

[↑ 组内目录 · Group index](practice-18.md)
