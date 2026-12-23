<a id="zh"></a>

**简体中文** · [English ↓](#english)

[首页](../../README.md) · [分区](../README.md) · [场景总览](../17-报错排查.md)

# 报错排查 · 20 项分级菜单

> [本页术语表](#zh-terms) · [直接看提示词](#zh-01) · [全库术语索引](../../TERMS.md#zh-t17)

**选一项，复制任意一档。** 初阶先试做，中阶说清交付细节，高阶加入专业检查。每题下方都解释了判断依据。示例情境与数字供练习，使用时换成自己的材料。

**从用途开始**　[无法启动](#zh-01) · [中途报错](#zh-02) · [运行但算错](#zh-03)

**拆开做一遍**　[现象记录](#zh-04) · [堆栈定位](#zh-05) · [控制变量](#zh-06) · [歧义验证](#zh-07) · [最小修复](#zh-08) · [回归样本](#zh-09) · [交接说明](#zh-10)

**换条件再试**　[两处均失败](#zh-11) · [配置文件报错](#zh-12) · [同名文件](#zh-13) · [路径一致](#zh-14) · [用户选文件](#zh-15) · [缺失不回退](#zh-16) · [仅编辑器通过](#zh-17)

**交付前检查**　[触发序列](#zh-18) · [事件计数](#zh-19) · [修复验收](#zh-20)

<a id="zh-terms"></a>

## 专业术语速查

点术语看对应练习。右栏是使用情境，同一概念也能用于其他情境。

| 术语 | English | 白话解释 | 对应练习 |
| --- | --- | --- | --- |
| [运行环境](#zh-01) | Runtime environment | 程序实际使用的解释器、依赖和启动设置。 | 无法启动 |
| [异常](#zh-02) | Exception | 打断正常执行流程并交给错误处理逻辑的事件。 | 中途报错 |
| [逻辑错误](#zh-03) | Logic error | 程序能执行却产生不符合要求的结果。 | 运行但算错 |
| [实际行为](#zh-04) | Actual behavior | 指定输入下真正观察到的结果。 | 现象记录 |
| [调用栈](#zh-05) | Call stack | 当前操作所经过的嵌套函数调用。 | 堆栈定位 |
| [最小可复现示例](#zh-06) | Minimal reproducible example · MRE | 仍能稳定触发同一问题的精简样例。 | 控制变量 |
| [输入歧义](#zh-07) | Ambiguous input | 同一段输入可能对应多种解释。 | 歧义验证 |
| [输入校验](#zh-08) | Input validation | 检查数据是否符合约定格式与取值。 | 最小修复 |
| [回归测试](#zh-09) | Regression testing | 改动后复查已有行为是否仍然正确。 | 回归样本 |
| [复现步骤](#zh-10) | Steps to reproduce | 他人从初始状态重现现象的操作顺序。 | 交接说明 |
| [假设检验](#zh-11) | Hypothesis testing in debugging | 设计能支持或推翻原因猜想的检查。 | 两处均失败 |
| [堆栈回溯](#zh-12) | Traceback | 异常发生时记录下来的调用路径。 | 配置文件报错 |
| [路径解析](#zh-13) | Path resolution | 按基准目录等规则确定实际目标。 | 同名文件 |
| [文件扩展名](#zh-14) | File extension | 文件名末尾常用于标识格式的部分。 | 路径一致 |
| [显式参数](#zh-15) | Explicit argument | 由调用方直接传入的值。 | 用户选文件 |
| [快速失败](#zh-16) | Fail fast | 必要条件不满足时立即给出明确错误。 | 缺失不回退 |
| [工作目录](#zh-17) | Working directory | 进程解释许多相对路径时的起点。 | 仅编辑器通过 |
| [生命周期](#zh-18) | Lifecycle | 组件从创建、打开到关闭或销毁的过程。 | 触发序列 |
| [事件监听器](#zh-19) | Event listener | 事件发生时被通知执行的函数或对象。 | 事件计数 |
| [不变量](#zh-20) | Invariant | 操作前后必须始终成立的规则。 | 修复验收 |

<a id="zh-more"></a>

**相关术语**　用于补充条件或分辨近义概念。

| 补充概念 | English | 白话解释 | 专题课 |
| --- | --- | --- | --- |
| 错误消息 | Error message | 程序对失败情况给出的可见说明。 | [描述现象](01-描述现象.md#zh) |
| 调用点 | Call site | 代码中发起某次函数调用的位置。 | [阅读堆栈](02-阅读堆栈.md#zh) |
| 相对路径 | Relative path | 需结合基准目录才能解释的路径。 | [复现条件](03-复现条件.md#zh) |
| 绝对路径 | Absolute path | 从文件系统根位置指定的完整路径。 | [验证假设](04-验证假设.md#zh) |
| 异常处理 | Exception handling | 发生异常后报告、恢复或中止的逻辑。 | [最小修复](05-最小修复.md#zh) |
| 测试夹具 | Test fixture | 复测需要的已知数据和环境。 | [回归测试](06-回归测试.md#zh) |
| 回滚 | Rollback | 把改动恢复到之前可用的版本或状态。 | [交接记录](07-交接记录.md#zh) |

[回到本页目录](#zh) · [切换到英文术语表](#en-terms) · [全库术语索引](../../TERMS.md#zh-t17)

## 先看一处修改

| 容易误解的写法 | 修改示例 | 专业判断 |
| --- | --- | --- |
| 找不到文件就重装。 | 先比较启动目录与脚本目录，区分查找位置和文件存在性。 | 只读检查可以先缩小原因范围。 |

## 按专题选练习

| 专题课 | 另一种场景 | 改变一个条件 |
| --- | --- | --- |
| [描述现象](01-描述现象.md) | [现象记录](#zh-04) | [两处均失败](#zh-11) |
| [阅读堆栈](02-阅读堆栈.md) | [堆栈定位](#zh-05) | [配置文件报错](#zh-12) |
| [复现条件](03-复现条件.md) | [控制变量](#zh-06) | [同名文件](#zh-13) |
| [验证假设](04-验证假设.md) | [歧义验证](#zh-07) | [路径一致](#zh-14) |
| [最小修复](05-最小修复.md) | [最小修复](#zh-08) | [用户选文件](#zh-15) |
| [回归测试](06-回归测试.md) | [回归样本](#zh-09) | [缺失不回退](#zh-16) |
| [交接记录](07-交接记录.md) | [交接说明](#zh-10) | [仅编辑器通过](#zh-17) |

## 从用途开始

> **本地记账脚本排查**　练习脚本读取虚构账单，只用副本，不改原文件。

<a id="zh-01"></a>

### 01　无法启动

[English](#en-01) · [本页目录](#zh) · [中途报错](#zh-02)

**运行环境 · Runtime environment**　程序实际使用的解释器、依赖和启动设置。　[术语表](#zh-terms)

**适合**　处理启动时找不到模块。

**初阶**

```text
本地记账脚本排查。练习脚本读取虚构账单，只用副本，不改原文件。
处理启动时找不到模块。
```

**中阶**

```text
本地记账脚本排查。练习脚本读取虚构账单，只用副本，不改原文件。
处理启动时找不到模块。先对照启动方式和解释器位置，不直接重装。
```

**高阶**

```text
本地记账脚本排查。练习脚本读取虚构账单，只用副本，不改原文件。
处理启动时找不到模块。先对照启动方式和解释器位置，不直接重装。
列一个最小检查和两种可能结果，不声称已经运行。
若检验结果与最初猜测相反，写出下一步只改动的一个条件。
```

**软件维护工程师为什么这样做**　编辑器和终端可能使用不同环境。可证伪的检查能减少盲改。

> **示例或检查点**　先记录运行时解释器路径。

<a id="zh-02"></a>

### 02　中途报错

[English](#en-02) · [本页目录](#zh) · [运行但算错](#zh-03)

**异常 · Exception**　打断正常执行流程并交给错误处理逻辑的事件。　[术语表](#zh-terms)

**适合**　定位金额转换失败。

**初阶**

```text
本地记账脚本排查。练习脚本读取虚构账单，只用副本，不改原文件。
定位金额转换失败。
```

**中阶**

```text
本地记账脚本排查。练习脚本读取虚构账单，只用副本，不改原文件。
定位金额转换失败。用虚构样本逐行缩小到空字符串或货币符号。
```

**高阶**

```text
本地记账脚本排查。练习脚本读取虚构账单，只用副本，不改原文件。
定位金额转换失败。用虚构样本逐行缩小到空字符串或货币符号。
列一个最小检查和两种可能结果，不声称已经运行。
若检验结果与最初猜测相反，写出下一步只改动的一个条件。
```

**软件维护工程师为什么这样做**　输入形态决定修复层级。可证伪的检查能减少盲改。

> **示例或检查点**　报告行号与类型即可。

<a id="zh-03"></a>

### 03　运行但算错

[English](#en-03) · [本页目录](#zh) · [无法启动](#zh-01)

**逻辑错误 · Logic error**　程序能执行却产生不符合要求的结果。　[术语表](#zh-terms)

**适合**　排查合计重复。

**初阶**

```text
本地记账脚本排查。练习脚本读取虚构账单，只用副本，不改原文件。
排查合计重复。
```

**中阶**

```text
本地记账脚本排查。练习脚本读取虚构账单，只用副本，不改原文件。
排查合计重复。用两行已知金额分别记录读取数和累加次数。
```

**高阶**

```text
本地记账脚本排查。练习脚本读取虚构账单，只用副本，不改原文件。
排查合计重复。用两行已知金额分别记录读取数和累加次数。
列一个最小检查和两种可能结果，不声称已经运行。
若检验结果与最初猜测相反，写出下一步只改动的一个条件。
```

**软件维护工程师为什么这样做**　程序退出正常不保证业务正确。可证伪的检查能减少盲改。

> **示例或检查点**　读两行加四次就查循环。

## 拆开做一遍

> **日期解析问题**　本地示例约定输入年-月-日，2026-04-07可读，07/04/2026报格式错误。

<a id="zh-04"></a>

### 04　现象记录

[English](#en-04) · [本页目录](#zh) · [描述现象](01-描述现象.md) · [两处均失败](#zh-11)

**实际行为 · Actual behavior**　指定输入下真正观察到的结果。　[术语表](#zh-terms)

**适合**　写一条报错工单。

**初阶**

```text
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读，
07/04/2026报格式错误。
写一条报错工单。
```

**中阶**

```text
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读，
07/04/2026报格式错误。
写一条报错工单。分列原始字符串、期望格式与失败阶段。
```

**高阶**

```text
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读，
07/04/2026报格式错误。
写一条报错工单。分列原始字符串、期望格式与失败阶段。
给最小复现、预期与待验证项，不猜日月顺序。
区分不合格式、无效日历日期和格式正确但意思未明的样本，禁止静默猜测。
```

**软件维护工程师为什么这样做**　用户看到日期不代表程序收到同样字符串。日期解析成功也可能写错月份。

> **示例或检查点**　先核实解析前的样本。

<a id="zh-05"></a>

### 05　堆栈定位

[English](#en-05) · [本页目录](#zh) · [阅读堆栈](02-阅读堆栈.md) · [配置文件报错](#zh-12)

**调用栈 · Call stack**　当前操作所经过的嵌套函数调用。　[术语表](#zh-terms)

**适合**　说明该找哪一行。

**初阶**

```text
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读，
07/04/2026报格式错误。
说明该找哪一行。
```

**中阶**

```text
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读，
07/04/2026报格式错误。
说明该找哪一行。没有堆栈就要最小片段，区分调用点和抛错点。
```

**高阶**

```text
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读，
07/04/2026报格式错误。
说明该找哪一行。没有堆栈就要最小片段，区分调用点和抛错点。
给最小复现、预期与待验证项，不猜日月顺序。
区分不合格式、无效日历日期和格式正确但意思未明的样本，禁止静默猜测。
```

**软件维护工程师为什么这样做**　库函数抛错可能源自上游格式。日期解析成功也可能写错月份。

> **示例或检查点**　不编造文件名和行号。

<a id="zh-06"></a>

### 06　控制变量

[English](#en-06) · [本页目录](#zh) · [复现条件](03-复现条件.md) · [同名文件](#zh-13)

**最小可复现示例 · Minimal reproducible example · MRE**　仍能稳定触发同一问题的精简样例。　[术语表](#zh-terms)

**适合**　设计两轮测试。

**初阶**

```text
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读，
07/04/2026报格式错误。
设计两轮测试。
```

**中阶**

```text
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读，
07/04/2026报格式错误。
设计两轮测试。先只换分隔符，再只换字段顺序。
```

**高阶**

```text
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读，
07/04/2026报格式错误。
设计两轮测试。先只换分隔符，再只换字段顺序。
给最小复现、预期与待验证项，不猜日月顺序。
区分不合格式、无效日历日期和格式正确但意思未明的样本，禁止静默猜测。
```

**软件维护工程师为什么这样做**　原例同时改变了两个因素。日期解析成功也可能写错月份。

> **示例或检查点**　先试2026/04/07。

<a id="zh-07"></a>

### 07　歧义验证

[English](#en-07) · [本页目录](#zh) · [验证假设](04-验证假设.md) · [路径一致](#zh-14)

**输入歧义 · Ambiguous input**　同一段输入可能对应多种解释。　[术语表](#zh-terms)

**适合**　用新日期判断日月顺序。

**初阶**

```text
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读，
07/04/2026报格式错误。
用新日期判断日月顺序。
```

**中阶**

```text
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读，
07/04/2026报格式错误。
用新日期判断日月顺序。选日大于12的已知样本，仍需对照数据规范。
```

**高阶**

```text
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读，
07/04/2026报格式错误。
用新日期判断日月顺序。选日大于12的已知样本，仍需对照数据规范。
给最小复现、预期与待验证项，不猜日月顺序。
区分不合格式、无效日历日期和格式正确但意思未明的样本，禁止静默猜测。
```

**软件维护工程师为什么这样做**　两个字段都小于13时互换也可能合法。日期解析成功也可能写错月份。

> **示例或检查点**　已知4月23日可作对照。

<a id="zh-08"></a>

### 08　最小修复

[English](#en-08) · [本页目录](#zh) · [最小修复](05-最小修复.md) · [用户选文件](#zh-15)

**输入校验 · Input validation**　检查数据是否符合约定格式与取值。　[术语表](#zh-terms)

**适合**　给校验错误文案。

**初阶**

```text
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读，
07/04/2026报格式错误。
给校验错误文案。
```

**中阶**

```text
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读，
07/04/2026报格式错误。
给校验错误文案。保持原规范，给格式例和不自动纠正的原因。
```

**高阶**

```text
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读，
07/04/2026报格式错误。
给校验错误文案。保持原规范，给格式例和不自动纠正的原因。
给最小复现、预期与待验证项，不猜日月顺序。
区分不合格式、无效日历日期和格式正确但意思未明的样本，禁止静默猜测。
```

**软件维护工程师为什么这样做**　擅自解析会把拒绝变成错误数据。日期解析成功也可能写错月份。

> **示例或检查点**　请输入年-月-日，例如2026-04-07。

<a id="zh-09"></a>

### 09　回归样本

[English](#en-09) · [本页目录](#zh) · [回归测试](06-回归测试.md) · [缺失不回退](#zh-16)

**回归测试 · Regression testing**　改动后复查已有行为是否仍然正确。　[术语表](#zh-terms)

**适合**　覆盖闰年和非法日期。

**初阶**

```text
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读，
07/04/2026报格式错误。
覆盖闰年和非法日期。
```

**中阶**

```text
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读，
07/04/2026报格式错误。
覆盖闰年和非法日期。用2024与2025年2月29日区分格式和日历合法性。
```

**高阶**

```text
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读，
07/04/2026报格式错误。
覆盖闰年和非法日期。用2024与2025年2月29日区分格式和日历合法性。
给最小复现、预期与待验证项，不猜日月顺序。
区分不合格式、无效日历日期和格式正确但意思未明的样本，禁止静默猜测。
```

**软件维护工程师为什么这样做**　格式匹配不代表日期存在。日期解析成功也可能写错月份。

> **示例或检查点**　2024通过，2025拒绝。

<a id="zh-10"></a>

### 10　交接说明

[English](#en-10) · [本页目录](#zh) · [交接记录](07-交接记录.md) · [仅编辑器通过](#zh-17)

**复现步骤 · Steps to reproduce**　他人从初始状态重现现象的操作顺序。　[术语表](#zh-terms)

**适合**　总结排查结果。

**初阶**

```text
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读，
07/04/2026报格式错误。
总结排查结果。
```

**中阶**

```text
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读，
07/04/2026报格式错误。
总结排查结果。分别记录已知复现、候选改动和未跑用例。
```

**高阶**

```text
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读，
07/04/2026报格式错误。
总结排查结果。分别记录已知复现、候选改动和未跑用例。
给最小复现、预期与待验证项，不猜日月顺序。
区分不合格式、无效日历日期和格式正确但意思未明的样本，禁止静默猜测。
```

**软件维护工程师为什么这样做**　接手者要知道还不能宣告什么？日期解析成功也可能写错月份。

> **示例或检查点**　未执行的测试不得写通过。

## 换条件再试

沿用专题课情境。每题给出原例和一项变化，新条件优先。想先自己试一遍，可以写完再展开参考答案。

<a id="zh-11"></a>

### 11　两处均失败

[English](#en-11) · [本页目录](#zh) · [描述现象](01-描述现象.md) · [现象记录](#zh-04)

**假设检验 · Hypothesis testing in debugging**　设计能支持或推翻原因猜想的检查。　[术语表](#zh-terms)

**变化**　如果两个位置都失败，哪条线索会变弱？

**初阶**

```text
原任务　Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。
从脚本目录启动能运行，
从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。
参考片段　可以说“本次查找失败”，不能直接说“数据文件已经被删除”。
按以下新条件处理　如果两个位置都失败，哪条线索会变弱？
```

**中阶**

```text
原任务　Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。
从脚本目录启动能运行，
从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。
参考片段　可以说“本次查找失败”，不能直接说“数据文件已经被删除”。
按以下新条件处理　如果两个位置都失败，哪条线索会变弱？
比较路径、文件名与文件存在性三种解释的证据。
```

**高阶**

```text
原任务　Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。
从脚本目录启动能运行，
从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。
参考片段　可以说“本次查找失败”，不能直接说“数据文件已经被删除”。
按以下新条件处理　如果两个位置都失败，哪条线索会变弱？
比较路径、文件名与文件存在性三种解释的证据。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
分别写观察、假设、验证与撤回方式。只用虚构数据，不改真实记录。
```

**软件维护工程师的判断依据**　两个启动位置都失败，就缺少仅改变目录便能成功的对照。先查共同依赖，再回头检验目录差异。

<details>
<summary>展开看调整方法与参考答案</summary>

“仅启动位置导致失败”的解释变弱。接着核对文件名、大小写、扩展名和文件实际所在位置。

</details>

<a id="zh-12"></a>

### 12　配置文件报错

[English](#en-12) · [本页目录](#zh) · [阅读堆栈](02-阅读堆栈.md) · [堆栈定位](#zh-05)

**堆栈回溯 · Traceback**　异常发生时记录下来的调用路径。　[术语表](#zh-terms)

**变化**　若错误来自另一个配置文件，应优先检查哪条调用？

**初阶**

```text
原任务　Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。
从脚本目录启动能运行，
从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。
参考片段　保留 run.py 中 open 的那行、异常类型和 data.csv，
用户目录可换成代称。
按以下新条件处理　若错误来自另一个配置文件，应优先检查哪条调用？
```

**中阶**

```text
原任务　Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。
从脚本目录启动能运行，
从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。
参考片段　保留 run.py 中 open 的那行、异常类型和 data.csv，
用户目录可换成代称。
按以下新条件处理　若错误来自另一个配置文件，应优先检查哪条调用？
优先找堆栈里实际失败的读操作，未知路径用别名。
```

**高阶**

```text
原任务　Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。
从脚本目录启动能运行，
从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。
参考片段　保留 run.py 中 open 的那行、异常类型和 data.csv，
用户目录可换成代称。
按以下新条件处理　若错误来自另一个配置文件，应优先检查哪条调用？
优先找堆栈里实际失败的读操作，未知路径用别名。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
分别写观察、假设、验证与撤回方式。只用虚构数据，不改真实记录。
```

**软件维护工程师的判断依据**　一次运行可以先后读取多个文件。堆栈指向哪个读操作，第一轮检查就围绕那次调用。

<details>
<summary>展开看调整方法与参考答案</summary>

沿堆栈找到实际打开配置文件的调用，核对传入的配置路径，别先改读取 CSV 的那一行。

</details>

<a id="zh-13"></a>

### 13　同名文件

[English](#en-13) · [本页目录](#zh) · [复现条件](03-复现条件.md) · [控制变量](#zh-06)

**路径解析 · Path resolution**　按基准目录等规则确定实际目标。　[术语表](#zh-terms)

**变化**　如果上级目录也有同名文件，成功运行能证明读对了吗？

**初阶**

```text
原任务　Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。
从脚本目录启动能运行，
从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。
参考片段　在 demo 目录运行 python3 run.py，
再回上层运行 python3 demo/run.py。
按以下新条件处理　如果上级目录也有同名文件，成功运行能证明读对了吗？
```

**中阶**

```text
原任务　Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。
从脚本目录启动能运行，
从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。
参考片段　在 demo 目录运行 python3 run.py，
再回上层运行 python3 demo/run.py。
按以下新条件处理　如果上级目录也有同名文件，成功运行能证明读对了吗？
在两个临时目录中使用不同虚构标记，列出预期来源。
```

**高阶**

```text
原任务　Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。
从脚本目录启动能运行，
从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。
参考片段　在 demo 目录运行 python3 run.py，
再回上层运行 python3 demo/run.py。
按以下新条件处理　如果上级目录也有同名文件，成功运行能证明读对了吗？
在两个临时目录中使用不同虚构标记，列出预期来源。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
分别写观察、假设、验证与撤回方式。只用虚构数据，不改真实记录。
```

**软件维护工程师的判断依据**　同名文件会让读错数据的程序也正常退出。不同的样本标记能证明本次真正使用了哪一份。

<details>
<summary>展开看调整方法与参考答案</summary>

不能。上一级同名文件可能让错误隐藏。记录解析后的路径，再用样例标记验证。

</details>

<a id="zh-14"></a>

### 14　路径一致

[English](#en-14) · [本页目录](#zh) · [验证假设](04-验证假设.md) · [歧义验证](#zh-07)

**文件扩展名 · File extension**　文件名末尾常用于标识格式的部分。　[术语表](#zh-terms)

**变化**　若两个候选位置完全相同，接下来检查文件名的哪处差异？

**初阶**

```text
原任务　Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。
从脚本目录启动能运行，
从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。
参考片段　当前目录为项目根时，相对路径指向根目录的 data.csv，
脚本旁则在 demo 内。
按以下新条件处理　若两个候选位置完全相同，接下来检查文件名的哪处差异？
```

**中阶**

```text
原任务　Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。
从脚本目录启动能运行，
从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。
参考片段　当前目录为项目根时，相对路径指向根目录的 data.csv，
脚本旁则在 demo 内。
按以下新条件处理　若两个候选位置完全相同，接下来检查文件名的哪处差异？
核对大小写、完整扩展名和文件类型，不读取真实内容。
```

**高阶**

```text
原任务　Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。
从脚本目录启动能运行，
从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。
参考片段　当前目录为项目根时，相对路径指向根目录的 data.csv，
脚本旁则在 demo 内。
按以下新条件处理　若两个候选位置完全相同，接下来检查文件名的哪处差异？
核对大小写、完整扩展名和文件类型，不读取真实内容。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
分别写观察、假设、验证与撤回方式。只用虚构数据，不改真实记录。
```

**软件维护工程师的判断依据**　两个路径解析到同一点，就无法用启动目录解释差异。完整名称与对象类型比界面显示名更有用。

<details>
<summary>展开看调整方法与参考答案</summary>

检查完整文件名，包括可能被隐藏的扩展名、大小写、尾部空格，以及是否真是文件而非目录。

</details>

<a id="zh-15"></a>

### 15　用户选文件

[English](#en-15) · [本页目录](#zh) · [最小修复](05-最小修复.md) · [最小修复](#zh-08)

**显式参数 · Explicit argument**　由调用方直接传入的值。　[术语表](#zh-terms)

**变化**　如果文件是用户每次选择的输入，路径应由谁提供？

**初阶**

```text
原任务　Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。
从脚本目录启动能运行，
从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。
参考片段　脚本文件中可用 Path(__file__).resolve().parent / "data.csv"，
记得导入 Path。
按以下新条件处理　如果文件是用户每次选择的输入，路径应由谁提供？
```

**中阶**

```text
原任务　Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。
从脚本目录启动能运行，
从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。
参考片段　脚本文件中可用 Path(__file__).resolve().parent / "data.csv"，
记得导入 Path。
按以下新条件处理　如果文件是用户每次选择的输入，路径应由谁提供？
分别说明调用者参数与脚本自带资源的定位规则。
```

**高阶**

```text
原任务　Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。
从脚本目录启动能运行，
从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。
参考片段　脚本文件中可用 Path(__file__).resolve().parent / "data.csv"，
记得导入 Path。
按以下新条件处理　如果文件是用户每次选择的输入，路径应由谁提供？
分别说明调用者参数与脚本自带资源的定位规则。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
分别写观察、假设、验证与撤回方式。只用虚构数据，不改真实记录。
```

**软件维护工程师的判断依据**　用户输入随每次任务改变，脚本自带资源则随程序放置。先明确谁拥有选择权，再定路径规则。

<details>
<summary>展开看调整方法与参考答案</summary>

由使用者通过文件选择器或参数指定。文档里说明相对路径以哪一个工作目录为准。

</details>

<a id="zh-16"></a>

### 16　缺失不回退

[English](#en-16) · [本页目录](#zh) · [回归测试](06-回归测试.md) · [回归样本](#zh-09)

**快速失败 · Fail fast**　必要条件不满足时立即给出明确错误。　[术语表](#zh-terms)

**变化**　若目标文件不存在，是否应该悄悄使用上层同名文件？

**初阶**

```text
原任务　Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。
从脚本目录启动能运行，
从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。
参考片段　根目录样例写 OUTER，脚本旁写 INNER，两次均应读取 INNER。
按以下新条件处理　若目标文件不存在，是否应该悄悄使用上层同名文件？
```

**中阶**

```text
原任务　Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。
从脚本目录启动能运行，
从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。
参考片段　根目录样例写 OUTER，脚本旁写 INNER，两次均应读取 INNER。
按以下新条件处理　若目标文件不存在，是否应该悄悄使用上层同名文件？
设计目标缺失但另一处有同名文件的反例，写预期错误。
```

**高阶**

```text
原任务　Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。
从脚本目录启动能运行，
从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。
参考片段　根目录样例写 OUTER，脚本旁写 INNER，两次均应读取 INNER。
按以下新条件处理　若目标文件不存在，是否应该悄悄使用上层同名文件？
设计目标缺失但另一处有同名文件的反例，写预期错误。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
分别写观察、假设、验证与撤回方式。只用虚构数据，不改真实记录。
```

**软件维护工程师的判断依据**　静默回退会把清楚的缺失错误变成难察觉的错误结果。故意放一份同名样本才能检出这种行为。

<details>
<summary>展开看调整方法与参考答案</summary>

若约定只读取脚本旁的文件，就应明确报告缺失。静默回退可能读取不相关的旧数据。

</details>

<a id="zh-17"></a>

### 17　仅编辑器通过

[English](#en-17) · [本页目录](#zh) · [交接记录](07-交接记录.md) · [交接说明](#zh-10)

**工作目录 · Working directory**　进程解释许多相对路径时的起点。　[术语表](#zh-terms)

**变化**　如果只有编辑器内验证通过，记录里还要留哪项？

**初阶**

```text
原任务　Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。
从脚本目录启动能运行，
从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。
参考片段　“待执行两处启动测试”比“已全面修复”更准确。
按以下新条件处理　如果只有编辑器内验证通过，记录里还要留哪项？
```

**中阶**

```text
原任务　Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。
从脚本目录启动能运行，
从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。
参考片段　“待执行两处启动测试”比“已全面修复”更准确。
按以下新条件处理　如果只有编辑器内验证通过，记录里还要留哪项？
给交接清单补运行目录、命令和未验证终端用例。
```

**高阶**

```text
原任务　Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。
从脚本目录启动能运行，
从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。
参考片段　“待执行两处启动测试”比“已全面修复”更准确。
按以下新条件处理　如果只有编辑器内验证通过，记录里还要留哪项？
给交接清单补运行目录、命令和未验证终端用例。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
分别写观察、假设、验证与撤回方式。只用虚构数据，不改真实记录。
```

**软件维护工程师的判断依据**　编辑器能单独指定工作目录，可能遮住原故障。按原启动方式复测才知道问题是否真正解除。

<details>
<summary>展开看调整方法与参考答案</summary>

仍需记录从上一级目录启动的复测，以及实际读到的路径。编辑器的工作目录可能经过单独配置。

</details>

## 交付前检查

> **计数器重复加一**　本地练习页，首次点击加一，第二次打开面板后每点加二。

<a id="zh-18"></a>

### 18　触发序列

[English](#en-18) · [本页目录](#zh) · [事件计数](#zh-19)

**生命周期 · Lifecycle**　组件从创建、打开到关闭或销毁的过程。　[术语表](#zh-terms)

**适合**　写最短重现步骤。

**初阶**

```text
计数器重复加一。本地练习页，首次点击加一，第二次打开面板后每点加二。
写最短重现步骤。
```

**中阶**

```text
计数器重复加一。本地练习页，首次点击加一，第二次打开面板后每点加二。
写最短重现步骤。对照只点击与先重开再点击。
```

**高阶**

```text
计数器重复加一。本地练习页，首次点击加一，第二次打开面板后每点加二。
写最短重现步骤。对照只点击与先重开再点击。
只用模拟计数，列撤回改动的方法。
用只重开不点和只点不重开两条路径排除一个解释。
```

**软件维护工程师为什么这样做**　面板生命周期可能改变绑定次数。保留原行为便于对照。

> **示例或检查点**　每轮重置同一初值。

<a id="zh-19"></a>

### 19　事件计数

[English](#en-19) · [本页目录](#zh) · [修复验收](#zh-20)

**事件监听器 · Event listener**　事件发生时被通知执行的函数或对象。　[术语表](#zh-terms)

**适合**　检查监听与更新次数。

**初阶**

```text
计数器重复加一。本地练习页，首次点击加一，第二次打开面板后每点加二。
检查监听与更新次数。
```

**中阶**

```text
计数器重复加一。本地练习页，首次点击加一，第二次打开面板后每点加二。
检查监听与更新次数。分别记录一次点击进入处理器几次和写入几次。
```

**高阶**

```text
计数器重复加一。本地练习页，首次点击加一，第二次打开面板后每点加二。
检查监听与更新次数。分别记录一次点击进入处理器几次和写入几次。
只用模拟计数，列撤回改动的方法。
用只重开不点和只点不重开两条路径排除一个解释。
```

**软件维护工程师为什么这样做**　只看结果分不清重复绑定与重复计算。保留原行为便于对照。

> **示例或检查点**　进一次写两次先查处理器内部。

<a id="zh-20"></a>

### 20　修复验收

[English](#en-20) · [本页目录](#zh) · [触发序列](#zh-18)

**不变量 · Invariant**　操作前后必须始终成立的规则。　[术语表](#zh-terms)

**适合**　制定多次重开测试。

**初阶**

```text
计数器重复加一。本地练习页，首次点击加一，第二次打开面板后每点加二。
制定多次重开测试。
```

**中阶**

```text
计数器重复加一。本地练习页，首次点击加一，第二次打开面板后每点加二。
制定多次重开测试。连续重开三次后只点击一次，再检查关闭时行为。
```

**高阶**

```text
计数器重复加一。本地练习页，首次点击加一，第二次打开面板后每点加二。
制定多次重开测试。连续重开三次后只点击一次，再检查关闭时行为。
只用模拟计数，列撤回改动的方法。
用只重开不点和只点不重开两条路径排除一个解释。
```

**软件维护工程师为什么这样做**　修复一次不代表生命周期稳定。保留原行为便于对照。

> **示例或检查点**　每次有效点击仅增加1。

[首页](../../README.md) · [分区](../README.md) · [场景总览](../17-报错排查.md)

---

<a id="english"></a>

[简体中文 ↑](#zh) · **English**

[Home](../../README.md#english) · [Category](../README.md#english) · [Task overview](../17-报错排查.md#english)

# Debugging · 20 choices at three levels

> [Glossary](#en-terms) · [Jump to prompts](#en-01) · [All terms](../../TERMS.md#en-t17)

**Pick a task and copy any level.** Start with a simple request, specify the deliverable, or add a professional check. Each entry explains the choice. Replace the practice scenarios and numbers with your own facts.

**Start with your goal**　[Will not start](#en-01) · [Fails midway](#en-02) · [Wrong result](#en-03)

**Work through one case**　[Symptom log](#en-04) · [Trace location](#en-05) · [One variable](#en-06) · [Ambiguity](#en-07) · [Narrow fix](#en-08) · [Regression set](#en-09) · [Handoff](#en-10)

**Change a constraint**　[Both fail](#en-11) · [Config failure](#en-12) · [Same name](#en-13) · [Paths agree](#en-14) · [User-selected input](#en-15) · [No silent fallback](#en-16) · [Editor only](#en-17)

**Check before delivery**　[Trigger sequence](#en-18) · [Event counts](#en-19) · [Retest](#en-20)

<a id="en-terms"></a>

## Terminology at a glance

Select a term for its exercise. The last column shows one application of the concept.

| Term | 中文 | Plain meaning | Exercise |
| --- | --- | --- | --- |
| [Runtime environment](#en-01) | 运行环境 | Interpreter, dependencies and settings actually in use. | Will not start |
| [Exception](#en-02) | 异常 | An event interrupting normal execution for error handling. | Fails midway |
| [Logic error](#en-03) | 逻辑错误 | The program runs but produces the wrong result. | Wrong result |
| [Actual behavior](#en-04) | 实际行为 | What was observed for a given input. | Symptom log |
| [Call stack](#en-05) | 调用栈 | The nested calls leading to the current operation. | Trace location |
| [Minimal reproducible example · MRE](#en-06) | 最小可复现示例 | A reduced example that still triggers the issue. | One variable |
| [Ambiguous input](#en-07) | 输入歧义 | One input admits multiple interpretations. | Ambiguity |
| [Input validation](#en-08) | 输入校验 | Check values against the agreed format and range. | Narrow fix |
| [Regression testing](#en-09) | 回归测试 | Recheck existing behavior after a change. | Regression set |
| [Steps to reproduce](#en-10) | 复现步骤 | Actions that recreate the behavior from a known state. | Handoff |
| [Hypothesis testing in debugging](#en-11) | 假设检验 | Design a check that can support or refute a suspected cause. | Both fail |
| [Traceback](#en-12) | 堆栈回溯 | A recorded path of calls leading to an exception. | Config failure |
| [Path resolution](#en-13) | 路径解析 | Determine the actual target from a path and its base. | Same name |
| [File extension](#en-14) | 文件扩展名 | A filename suffix often indicating format. | Paths agree |
| [Explicit argument](#en-15) | 显式参数 | A value supplied directly by the caller. | User-selected input |
| [Fail fast](#en-16) | 快速失败 | Report a missing prerequisite immediately. | No silent fallback |
| [Working directory](#en-17) | 工作目录 | The process location used to resolve many relative paths. | Editor only |
| [Lifecycle](#en-18) | 生命周期 | Stages from creation and opening to closure or disposal. | Trigger sequence |
| [Event listener](#en-19) | 事件监听器 | A function or object notified when an event occurs. | Event counts |
| [Invariant](#en-20) | 不变量 | A property that must hold across operations. | Retest |

<a id="en-more"></a>

**Related terms**　Use these to refine a prompt or distinguish nearby concepts.

| Related concept | 中文 | Plain meaning | Lesson |
| --- | --- | --- | --- |
| Error message | 错误消息 | A program's visible description of a failure. | [Describe the symptom](01-描述现象.md#english) |
| Call site | 调用点 | Location in code where a function is invoked. | [Reading the traceback](02-阅读堆栈.md#english) |
| Relative path | 相对路径 | A path interpreted from a base directory. | [Controlled reproduction](03-复现条件.md#english) |
| Absolute path | 绝对路径 | A complete path starting from a filesystem root. | [Testing a hypothesis](04-验证假设.md#english) |
| Exception handling | 异常处理 | Logic for reporting, recovering or stopping after exceptions. | [Minimal fix](05-最小修复.md#english) |
| Test fixture | 测试夹具 | Known data and environment for repeated tests. | [Regression testing](06-回归测试.md#english) |
| Rollback | 回滚 | Restore a prior working state or version. | [Handoff notes](07-交接记录.md#english) |

[Contents](#english) · [Chinese glossary](#zh-terms) · [All terms](../../TERMS.md#en-t17)

## One edit that matters

| Weak draft | Revision | Why it helps |
| --- | --- | --- |
| Reinstall when a file is missing. | Compare working and script folders to separate lookup from existence. | A read-only check narrows causes before edits. |

## Find a practice case by lesson

| Lesson | Applied example | New constraint |
| --- | --- | --- |
| [Describe the symptom](01-描述现象.md#english) | [Symptom log](#en-04) | [Both fail](#en-11) |
| [Reading the traceback](02-阅读堆栈.md#english) | [Trace location](#en-05) | [Config failure](#en-12) |
| [Controlled reproduction](03-复现条件.md#english) | [One variable](#en-06) | [Same name](#en-13) |
| [Testing a hypothesis](04-验证假设.md#english) | [Ambiguity](#en-07) | [Paths agree](#en-14) |
| [Minimal fix](05-最小修复.md#english) | [Narrow fix](#en-08) | [User-selected input](#en-15) |
| [Regression testing](06-回归测试.md#english) | [Regression set](#en-09) | [No silent fallback](#en-16) |
| [Handoff notes](07-交接记录.md#english) | [Handoff](#en-10) | [Editor only](#en-17) |

## Start with your goal

> **Local expense script diagnosis**　Practice script reading fictional expenses from copies. Leave originals alone.

<a id="en-01"></a>

### 01　Will not start

[简体中文](#zh-01) · [Contents](#english) · [Fails midway](#en-02)

**Runtime environment · 运行环境**　Interpreter, dependencies and settings actually in use.　[Glossary](#en-terms)

**Use for**　Investigate missing module at startup.

**Beginner**

```text
Local expense script diagnosis. Practice script reading fictional expenses from
copies. Leave originals alone.
Investigate missing module at startup.
```

**Intermediate**

```text
Local expense script diagnosis. Practice script reading fictional expenses from
copies. Leave originals alone.
Investigate missing module at startup. Compare launch method and interpreter
before reinstalling.
```

**Advanced**

```text
Local expense script diagnosis. Practice script reading fictional expenses from
copies. Leave originals alone.
Investigate missing module at startup. Compare launch method and interpreter
before reinstalling.
Give a minimal check and two possible outcomes without claiming execution.
If the check contradicts the first guess, choose just one condition to change
next.
```

**Professional reasoning · Software maintainer**　Editor and terminal may use different environments. Falsifiable checks prevent blind edits.

> **Example or check**　Record the runtime interpreter.

<a id="en-02"></a>

### 02　Fails midway

[简体中文](#zh-02) · [Contents](#english) · [Wrong result](#en-03)

**Exception · 异常**　An event interrupting normal execution for error handling.　[Glossary](#en-terms)

**Use for**　Locate a failed amount conversion.

**Beginner**

```text
Local expense script diagnosis. Practice script reading fictional expenses from
copies. Leave originals alone.
Locate a failed amount conversion.
```

**Intermediate**

```text
Local expense script diagnosis. Practice script reading fictional expenses from
copies. Leave originals alone.
Locate a failed amount conversion. Reduce synthetic rows to blank or currency
symbol cases.
```

**Advanced**

```text
Local expense script diagnosis. Practice script reading fictional expenses from
copies. Leave originals alone.
Locate a failed amount conversion. Reduce synthetic rows to blank or currency
symbol cases.
Give a minimal check and two possible outcomes without claiming execution.
If the check contradicts the first guess, choose just one condition to change
next.
```

**Professional reasoning · Software maintainer**　Input shape determines where to fix. Falsifiable checks prevent blind edits.

> **Example or check**　Report row number and type only.

<a id="en-03"></a>

### 03　Wrong result

[简体中文](#zh-03) · [Contents](#english) · [Will not start](#en-01)

**Logic error · 逻辑错误**　The program runs but produces the wrong result.　[Glossary](#en-terms)

**Use for**　Investigate a doubled total.

**Beginner**

```text
Local expense script diagnosis. Practice script reading fictional expenses from
copies. Leave originals alone.
Investigate a doubled total.
```

**Intermediate**

```text
Local expense script diagnosis. Practice script reading fictional expenses from
copies. Leave originals alone.
Investigate a doubled total. Track reads and additions for two known amounts.
```

**Advanced**

```text
Local expense script diagnosis. Practice script reading fictional expenses from
copies. Leave originals alone.
Investigate a doubled total. Track reads and additions for two known amounts.
Give a minimal check and two possible outcomes without claiming execution.
If the check contradicts the first guess, choose just one condition to change
next.
```

**Professional reasoning · Software maintainer**　Successful exit does not establish correct output. Falsifiable checks prevent blind edits.

> **Example or check**　Two reads and four adds implicate iteration.

## Work through one case

> **Date parsing issue**　Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026 fails.

<a id="en-04"></a>

### 04　Symptom log

[简体中文](#zh-04) · [Contents](#english) · [Describe the symptom](01-描述现象.md#english) · [Both fail](#en-11)

**Actual behavior · 实际行为**　What was observed for a given input.　[Glossary](#en-terms)

**Use for**　Draft a bug ticket.

**Beginner**

```text
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026
fails.
Draft a bug ticket.
```

**Intermediate**

```text
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026
fails.
Draft a bug ticket. Record raw token, expected format and failure stage.
```

**Advanced**

```text
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026
fails.
Draft a bug ticket. Record raw token, expected format and failure stage.
Supply reproduction, expectation and unknowns. Never guess day order.
Separate invalid format, impossible dates and ambiguous inputs. Avoid silent
guesses.
```

**Professional reasoning · Software maintainer**　Displayed dates may differ from input. Parsing may silently swap month and day.

> **Example or check**　Check the pre-parse sample.

<a id="en-05"></a>

### 05　Trace location

[简体中文](#zh-05) · [Contents](#english) · [Reading the traceback](02-阅读堆栈.md#english) · [Config failure](#en-12)

**Call stack · 调用栈**　The nested calls leading to the current operation.　[Glossary](#en-terms)

**Use for**　Explain which frame matters.

**Beginner**

```text
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026
fails.
Explain which frame matters.
```

**Intermediate**

```text
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026
fails.
Explain which frame matters. Request a minimal trace if missing and distinguish
caller from throw site.
```

**Advanced**

```text
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026
fails.
Explain which frame matters. Request a minimal trace if missing and distinguish
caller from throw site.
Supply reproduction, expectation and unknowns. Never guess day order.
Separate invalid format, impossible dates and ambiguous inputs. Avoid silent
guesses.
```

**Professional reasoning · Software maintainer**　Library failures can originate upstream. Parsing may silently swap month and day.

> **Example or check**　Never invent stack locations.

<a id="en-06"></a>

### 06　One variable

[简体中文](#zh-06) · [Contents](#english) · [Controlled reproduction](03-复现条件.md#english) · [Same name](#en-13)

**Minimal reproducible example · MRE · 最小可复现示例**　A reduced example that still triggers the issue.　[Glossary](#en-terms)

**Use for**　Design two test rounds.

**Beginner**

```text
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026
fails.
Design two test rounds.
```

**Intermediate**

```text
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026
fails.
Design two test rounds. Vary delimiter then order separately.
```

**Advanced**

```text
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026
fails.
Design two test rounds. Vary delimiter then order separately.
Supply reproduction, expectation and unknowns. Never guess day order.
Separate invalid format, impossible dates and ambiguous inputs. Avoid silent
guesses.
```

**Professional reasoning · Software maintainer**　The original changes two variables. Parsing may silently swap month and day.

> **Example or check**　Try 2026/04/07 first.

<a id="en-07"></a>

### 07　Ambiguity

[简体中文](#zh-07) · [Contents](#english) · [Testing a hypothesis](04-验证假设.md#english) · [Paths agree](#en-14)

**Ambiguous input · 输入歧义**　One input admits multiple interpretations.　[Glossary](#en-terms)

**Use for**　Probe day order with another date.

**Beginner**

```text
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026
fails.
Probe day order with another date.
```

**Intermediate**

```text
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026
fails.
Probe day order with another date. Use a known day above 12 and check the
contract.
```

**Advanced**

```text
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026
fails.
Probe day order with another date. Use a known day above 12 and check the
contract.
Supply reproduction, expectation and unknowns. Never guess day order.
Separate invalid format, impossible dates and ambiguous inputs. Avoid silent
guesses.
```

**Professional reasoning · Software maintainer**　Small values can parse in either order. Parsing may silently swap month and day.

> **Example or check**　Use a known April 23.

<a id="en-08"></a>

### 08　Narrow fix

[简体中文](#zh-08) · [Contents](#english) · [Minimal fix](05-最小修复.md#english) · [User-selected input](#en-15)

**Input validation · 输入校验**　Check values against the agreed format and range.　[Glossary](#en-terms)

**Use for**　Write validation feedback.

**Beginner**

```text
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026
fails.
Write validation feedback.
```

**Intermediate**

```text
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026
fails.
Write validation feedback. Keep the format. Show an example and reason against
automatic fixes.
```

**Advanced**

```text
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026
fails.
Write validation feedback. Keep the format. Show an example and reason against
automatic fixes.
Supply reproduction, expectation and unknowns. Never guess day order.
Separate invalid format, impossible dates and ambiguous inputs. Avoid silent
guesses.
```

**Professional reasoning · Software maintainer**　Guessing turns rejection into bad data. Parsing may silently swap month and day.

> **Example or check**　Use YYYY-MM-DD such as 2026-04-07.

<a id="en-09"></a>

### 09　Regression set

[简体中文](#zh-09) · [Contents](#english) · [Regression testing](06-回归测试.md#english) · [No silent fallback](#en-16)

**Regression testing · 回归测试**　Recheck existing behavior after a change.　[Glossary](#en-terms)

**Use for**　Cover leap and invalid dates.

**Beginner**

```text
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026
fails.
Cover leap and invalid dates.
```

**Intermediate**

```text
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026
fails.
Cover leap and invalid dates. Compare February 29 in 2024 and 2025 for shape
versus validity.
```

**Advanced**

```text
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026
fails.
Cover leap and invalid dates. Compare February 29 in 2024 and 2025 for shape
versus validity.
Supply reproduction, expectation and unknowns. Never guess day order.
Separate invalid format, impossible dates and ambiguous inputs. Avoid silent
guesses.
```

**Professional reasoning · Software maintainer**　A valid pattern may be an impossible date. Parsing may silently swap month and day.

> **Example or check**　Accept 2024 and reject 2025.

<a id="en-10"></a>

### 10　Handoff

[简体中文](#zh-10) · [Contents](#english) · [Handoff notes](07-交接记录.md#english) · [Editor only](#en-17)

**Steps to reproduce · 复现步骤**　Actions that recreate the behavior from a known state.　[Glossary](#en-terms)

**Use for**　Summarize findings.

**Beginner**

```text
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026
fails.
Summarize findings.
```

**Intermediate**

```text
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026
fails.
Summarize findings. Separate known report, proposed patch and unrun tests.
```

**Advanced**

```text
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026
fails.
Summarize findings. Separate known report, proposed patch and unrun tests.
Supply reproduction, expectation and unknowns. Never guess day order.
Separate invalid format, impossible dates and ambiguous inputs. Avoid silent
guesses.
```

**Professional reasoning · Software maintainer**　A maintainer needs unresolved limits. Parsing may silently swap month and day.

> **Example or check**　Never mark unrun tests passed.

## Change a constraint

Each variation includes the original brief and a new condition. Let the new condition take priority. Try the task before revealing the suggested answer.

<a id="en-11"></a>

### 11　Both fail

[简体中文](#zh-11) · [Contents](#english) · [Describe the symptom](01-描述现象.md#english) · [Symptom log](#en-04)

**Hypothesis testing in debugging · 假设检验**　Design a check that can support or refute a suspected cause.　[Glossary](#en-terms)

**Change**　What if both launch locations fail?

**Beginner**

```text
Original task — In Python, run.py uses open("data.csv") for a file beside the
script. It works from the script folder but running python3 demo/run.py from its
parent raises FileNotFoundError.
Reference — “This lookup failed” is supported. “The data was erased” is not.
Apply this change — What if both launch locations fail?
```

**Intermediate**

```text
Original task — In Python, run.py uses open("data.csv") for a file beside the
script. It works from the script folder but running python3 demo/run.py from its
parent raises FileNotFoundError.
Reference — “This lookup failed” is supported. “The data was erased” is not.
Apply this change — What if both launch locations fail?
Compare evidence for directory, file name and existence.
```

**Advanced**

```text
Original task — In Python, run.py uses open("data.csv") for a file beside the
script. It works from the script folder but running python3 demo/run.py from its
parent raises FileNotFoundError.
Reference — “This lookup failed” is supported. “The data was erased” is not.
Apply this change — What if both launch locations fail?
Compare evidence for directory, file name and existence.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Separate observation, hypothesis, verification and rollback. Use synthetic data
only.
```

**Professional reasoning · Software maintainer**　If both starts fail, changing directories no longer produces a successful control. Check shared dependencies before revisiting location.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

A purely location-dependent explanation weakens. Check the full filename, extension, case and actual location.

</details>

<a id="en-12"></a>

### 12　Config failure

[简体中文](#zh-12) · [Contents](#english) · [Reading the traceback](02-阅读堆栈.md#english) · [Trace location](#en-05)

**Traceback · 堆栈回溯**　A recorded path of calls leading to an exception.　[Glossary](#en-terms)

**Change**　What if the exception names a configuration file?

**Beginner**

```text
Original task — In Python, run.py uses open("data.csv") for a file beside the
script. It works from the script folder but running python3 demo/run.py from its
parent raises FileNotFoundError.
Reference — Retain the call, exception and data.csv. Replace the personal folder
with a placeholder.
Apply this change — What if the exception names a configuration file?
```

**Intermediate**

```text
Original task — In Python, run.py uses open("data.csv") for a file beside the
script. It works from the script folder but running python3 demo/run.py from its
parent raises FileNotFoundError.
Reference — Retain the call, exception and data.csv. Replace the personal folder
with a placeholder.
Apply this change — What if the exception names a configuration file?
Prioritize the failing read and use aliases for private paths.
```

**Advanced**

```text
Original task — In Python, run.py uses open("data.csv") for a file beside the
script. It works from the script folder but running python3 demo/run.py from its
parent raises FileNotFoundError.
Reference — Retain the call, exception and data.csv. Replace the personal folder
with a placeholder.
Apply this change — What if the exception names a configuration file?
Prioritize the failing read and use aliases for private paths.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Separate observation, hypothesis, verification and rollback. Use synthetic data
only.
```

**Professional reasoning · Software maintainer**　A run may open several files. Follow the failing read in the traceback to focus the first check on the relevant call.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

Trace the call that opens that configuration file before editing the CSV reader.

</details>

<a id="en-13"></a>

### 13　Same name

[简体中文](#zh-13) · [Contents](#english) · [Controlled reproduction](03-复现条件.md#english) · [One variable](#en-06)

**Path resolution · 路径解析**　Determine the actual target from a path and its base.　[Glossary](#en-terms)

**Change**　What if both directories contain a data.csv?

**Beginner**

```text
Original task — In Python, run.py uses open("data.csv") for a file beside the
script. It works from the script folder but running python3 demo/run.py from its
parent raises FileNotFoundError.
Reference — Run python3 run.py in demo, then python3 demo/run.py from its parent.
Apply this change — What if both directories contain a data.csv?
```

**Intermediate**

```text
Original task — In Python, run.py uses open("data.csv") for a file beside the
script. It works from the script folder but running python3 demo/run.py from its
parent raises FileNotFoundError.
Reference — Run python3 run.py in demo, then python3 demo/run.py from its parent.
Apply this change — What if both directories contain a data.csv?
Use distinct dummy markers in temporary folders and predict the source.
```

**Advanced**

```text
Original task — In Python, run.py uses open("data.csv") for a file beside the
script. It works from the script folder but running python3 demo/run.py from its
parent raises FileNotFoundError.
Reference — Run python3 run.py in demo, then python3 demo/run.py from its parent.
Apply this change — What if both directories contain a data.csv?
Use distinct dummy markers in temporary folders and predict the source.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Separate observation, hypothesis, verification and rollback. Use synthetic data
only.
```

**Professional reasoning · Software maintainer**　Identically named files can hide a wrong read behind a successful exit. Distinct markers identify the actual source.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

Success may conceal the wrong file. Check the resolved path and distinct sample markers.

</details>

<a id="en-14"></a>

### 14　Paths agree

[简体中文](#zh-14) · [Contents](#english) · [Testing a hypothesis](04-验证假设.md#english) · [Ambiguity](#en-07)

**File extension · 文件扩展名**　A filename suffix often indicating format.　[Glossary](#en-terms)

**Change**　What if both paths coincide?

**Beginner**

```text
Original task — In Python, run.py uses open("data.csv") for a file beside the
script. It works from the script folder but running python3 demo/run.py from its
parent raises FileNotFoundError.
Reference — From the project root, the relative path points to its data.csv. The
script's neighbor is inside demo.
Apply this change — What if both paths coincide?
```

**Intermediate**

```text
Original task — In Python, run.py uses open("data.csv") for a file beside the
script. It works from the script folder but running python3 demo/run.py from its
parent raises FileNotFoundError.
Reference — From the project root, the relative path points to its data.csv. The
script's neighbor is inside demo.
Apply this change — What if both paths coincide?
Check case, full extension and file type without reading actual contents.
```

**Advanced**

```text
Original task — In Python, run.py uses open("data.csv") for a file beside the
script. It works from the script folder but running python3 demo/run.py from its
parent raises FileNotFoundError.
Reference — From the project root, the relative path points to its data.csv. The
script's neighbor is inside demo.
Apply this change — What if both paths coincide?
Check case, full extension and file type without reading actual contents.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Separate observation, hypothesis, verification and rollback. Use synthetic data
only.
```

**Professional reasoning · Software maintainer**　If both paths resolve to one target, the working directory cannot explain the difference. Inspect the full name and object type.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

Check full extension, case, trailing spaces and whether the target is a regular file.

</details>

<a id="en-15"></a>

### 15　User-selected input

[简体中文](#zh-15) · [Contents](#english) · [Minimal fix](05-最小修复.md#english) · [Narrow fix](#en-08)

**Explicit argument · 显式参数**　A value supplied directly by the caller.　[Glossary](#en-terms)

**Change**　Who specifies an input that changes every run?

**Beginner**

```text
Original task — In Python, run.py uses open("data.csv") for a file beside the
script. It works from the script folder but running python3 demo/run.py from its
parent raises FileNotFoundError.
Reference — In a script, import Path from pathlib and use
Path(__file__).resolve().parent / "data.csv".
Apply this change — Who specifies an input that changes every run?
```

**Intermediate**

```text
Original task — In Python, run.py uses open("data.csv") for a file beside the
script. It works from the script folder but running python3 demo/run.py from its
parent raises FileNotFoundError.
Reference — In a script, import Path from pathlib and use
Path(__file__).resolve().parent / "data.csv".
Apply this change — Who specifies an input that changes every run?
Specify resolution rules for caller input and bundled resources.
```

**Advanced**

```text
Original task — In Python, run.py uses open("data.csv") for a file beside the
script. It works from the script folder but running python3 demo/run.py from its
parent raises FileNotFoundError.
Reference — In a script, import Path from pathlib and use
Path(__file__).resolve().parent / "data.csv".
Apply this change — Who specifies an input that changes every run?
Specify resolution rules for caller input and bundled resources.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Separate observation, hypothesis, verification and rollback. Use synthetic data
only.
```

**Professional reasoning · Software maintainer**　User input varies per run while bundled resources travel with the program. Define who chooses before fixing the lookup rule.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

Let the caller supply a path via argument or file picker. Document how relative paths resolve.

</details>

<a id="en-16"></a>

### 16　No silent fallback

[简体中文](#zh-16) · [Contents](#english) · [Regression testing](06-回归测试.md#english) · [Regression set](#en-09)

**Fail fast · 快速失败**　Report a missing prerequisite immediately.　[Glossary](#en-terms)

**Change**　Should missing input trigger an automatic parent fallback?

**Beginner**

```text
Original task — In Python, run.py uses open("data.csv") for a file beside the
script. It works from the script folder but running python3 demo/run.py from its
parent raises FileNotFoundError.
Reference — Use OUTER in the parent and INNER beside the script. Expect INNER from
both launches.
Apply this change — Should missing input trigger an automatic parent fallback?
```

**Intermediate**

```text
Original task — In Python, run.py uses open("data.csv") for a file beside the
script. It works from the script folder but running python3 demo/run.py from its
parent raises FileNotFoundError.
Reference — Use OUTER in the parent and INNER beside the script. Expect INNER from
both launches.
Apply this change — Should missing input trigger an automatic parent fallback?
Test missing target with a namesake elsewhere and specify expected failure.
```

**Advanced**

```text
Original task — In Python, run.py uses open("data.csv") for a file beside the
script. It works from the script folder but running python3 demo/run.py from its
parent raises FileNotFoundError.
Reference — Use OUTER in the parent and INNER beside the script. Expect INNER from
both launches.
Apply this change — Should missing input trigger an automatic parent fallback?
Test missing target with a namesake elsewhere and specify expected failure.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Separate observation, hypothesis, verification and rollback. Use synthetic data
only.
```

**Professional reasoning · Software maintainer**　A silent fallback turns an explicit missing file into a plausible wrong result. A same-name decoy in a test fixture exposes this behavior.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

For a fixed script resource, report it missing. A fallback could silently use stale data.

</details>

<a id="en-17"></a>

### 17　Editor only

[简体中文](#zh-17) · [Contents](#english) · [Handoff notes](07-交接记录.md#english) · [Handoff](#en-10)

**Working directory · 工作目录**　The process location used to resolve many relative paths.　[Glossary](#en-terms)

**Change**　What if only the editor run passed?

**Beginner**

```text
Original task — In Python, run.py uses open("data.csv") for a file beside the
script. It works from the script folder but running python3 demo/run.py from its
parent raises FileNotFoundError.
Reference — “Both launch tests pending” is more accurate than “fully fixed.”
Apply this change — What if only the editor run passed?
```

**Intermediate**

```text
Original task — In Python, run.py uses open("data.csv") for a file beside the
script. It works from the script folder but running python3 demo/run.py from its
parent raises FileNotFoundError.
Reference — “Both launch tests pending” is more accurate than “fully fixed.”
Apply this change — What if only the editor run passed?
Add working folder, command and unverified terminal cases to the handoff.
```

**Advanced**

```text
Original task — In Python, run.py uses open("data.csv") for a file beside the
script. It works from the script folder but running python3 demo/run.py from its
parent raises FileNotFoundError.
Reference — “Both launch tests pending” is more accurate than “fully fixed.”
Apply this change — What if only the editor run passed?
Add working folder, command and unverified terminal cases to the handoff.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Separate observation, hypothesis, verification and rollback. Use synthetic data
only.
```

**Professional reasoning · Software maintainer**　An editor may set its own working directory and hide the failure. Recheck the original launch procedure before closing the issue.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

Record the outstanding parent-directory test and actual path check. Editors can override the working directory.

</details>

## Check before delivery

> **Double increment**　Local demo. One click adds one until panel reopens, then adds two.

<a id="en-18"></a>

### 18　Trigger sequence

[简体中文](#zh-18) · [Contents](#english) · [Event counts](#en-19)

**Lifecycle · 生命周期**　Stages from creation and opening to closure or disposal.　[Glossary](#en-terms)

**Use for**　Write minimal repro steps.

**Beginner**

```text
Double increment. Local demo. One click adds one until panel reopens, then adds
two.
Write minimal repro steps.
```

**Intermediate**

```text
Double increment. Local demo. One click adds one until panel reopens, then adds
two.
Write minimal repro steps. Compare click only with reopen then click.
```

**Advanced**

```text
Double increment. Local demo. One click adds one until panel reopens, then adds
two.
Write minimal repro steps. Compare click only with reopen then click.
Use a dummy counter and give rollback steps.
Compare reopening without clicking and clicking without reopening to test one
explanation.
```

**Professional reasoning · Software maintainer**　Panel lifecycle may change bindings. Preserved behavior supports comparison.

> **Example or check**　Reset each run to one initial value.

<a id="en-19"></a>

### 19　Event counts

[简体中文](#zh-19) · [Contents](#english) · [Retest](#en-20)

**Event listener · 事件监听器**　A function or object notified when an event occurs.　[Glossary](#en-terms)

**Use for**　Count callbacks and updates.

**Beginner**

```text
Double increment. Local demo. One click adds one until panel reopens, then adds
two.
Count callbacks and updates.
```

**Intermediate**

```text
Double increment. Local demo. One click adds one until panel reopens, then adds
two.
Count callbacks and updates. Count handler entries and writes per click.
```

**Advanced**

```text
Double increment. Local demo. One click adds one until panel reopens, then adds
two.
Count callbacks and updates. Count handler entries and writes per click.
Use a dummy counter and give rollback steps.
Compare reopening without clicking and clicking without reopening to test one
explanation.
```

**Professional reasoning · Software maintainer**　Output alone cannot separate double binding from double calculation. Preserved behavior supports comparison.

> **Example or check**　One entry with two writes points inside.

<a id="en-20"></a>

### 20　Retest

[简体中文](#zh-20) · [Contents](#english) · [Trigger sequence](#en-18)

**Invariant · 不变量**　A property that must hold across operations.　[Glossary](#en-terms)

**Use for**　Plan repeated reopening tests.

**Beginner**

```text
Double increment. Local demo. One click adds one until panel reopens, then adds
two.
Plan repeated reopening tests.
```

**Intermediate**

```text
Double increment. Local demo. One click adds one until panel reopens, then adds
two.
Plan repeated reopening tests. Reopen three times, click once and test the closed
state.
```

**Advanced**

```text
Double increment. Local demo. One click adds one until panel reopens, then adds
two.
Plan repeated reopening tests. Reopen three times, click once and test the closed
state.
Use a dummy counter and give rollback steps.
Compare reopening without clicking and clicking without reopening to test one
explanation.
```

**Professional reasoning · Software maintainer**　One pass may miss accumulated state. Preserved behavior supports comparison.

> **Example or check**　Each valid click adds exactly one.

[Home](../../README.md#english) · [Category](../README.md#english) · [Task overview](../17-报错排查.md#english)
