<a id="toc"></a>

# 图解术语 · Illustrated vocabulary　8 / 26

[项目 · Labs](LABS.md)　·　[总索引 · Index](LAB-INDEX.md)　·　[上一卷 · Previous](atlas-07.md)　·　[下一卷 · Next](atlas-09.md)

[模块未找到 · ModuleNotFoundError](#ko17-51)　·　[断言错误 · AssertionError](#ko17-52)　·　[迭代结束 · StopIteration](#ko17-53)　·　[递归深度错误 · RecursionError](#ko17-54)　·　[输入结束 · EOFError](#ko17-55)　·　[断点 · Breakpoint](#ko17-56)　·　[条件断点 · Conditional breakpoint](#ko17-57)　·　[单步进入 · Step into](#ko17-58)　·　[单步跳过 · Step over](#ko17-59)　·　[监视表达式 · Watch expression](#ko17-60)　·　[日志级别 · Log level](#ko17-61)　·　[结构化日志 · Structured logging](#ko17-62)　·　[二分定位 · Bisection](#ko17-63)　·　[差分测试 · Differential testing](#ko17-64)　·　[最小失败输入 · Minimal failing input](#ko17-65)　·　[偏一错误 · Off-by-one error](#ko17-66)　·　[橡皮鸭调试 · Rubber duck debugging](#ko17-67)　·　[偶发失败 · Flaky test](#ko17-68)　·　[共享可变状态 · Shared mutable state](#ko17-69)　·　[测试隔离 · Test isolation](#ko17-70)　·　[清理阶段 · Teardown](#ko17-71)　·　[版本锁定 · Version pinning](#ko17-72)　·　[随机种子 · Random seed](#ko17-73)　·　[超时 · Timeout](#ko17-74)　·　[根因分析 · Root cause analysis](#ko17-75)　·　[绝对变化量 · Absolute change](#ko18-1)　·　[贡献分解 · Contribution analysis](#ko18-2)　·　[对账 · Reconciliation](#ko18-3)　·　[转化率 · Conversion rate](#ko18-4)　·　[包含关系 · Subset relationship](#ko18-5)　·　[零分母 · Zero denominator](#ko18-6)　·　[百分点 · Percentage point · pp](#ko18-7)　·　[加权合并率 · Pooled rate](#ko18-8)　·　[坐标轴基线 · Axis baseline](#ko18-9)　·　[因果归因 · Causal attribution](#ko18-10)　·　[并发量 · Concurrency](#ko18-11)　·　[归因窗口 · Attribution window](#ko18-12)　·　[浏览量 · Page views · PV](#ko18-13)　·　[相对变化率 · Relative change](#ko18-14)　·　[简单平均 · Simple mean](#ko18-15)　·　[时间趋势 · Time trend](#ko18-16)　·　[分层分析 · Stratified analysis](#ko18-17)　·　[账面结存 · Book inventory](#ko18-18)　·　[盘点差异 · Inventory variance](#ko18-19)　·　[截止测试 · Cutoff testing](#ko18-20)　·　[统计粒度 · Granularity](#ko18-21)　·　[唯一键 · Unique key](#ko18-22)　·　[独立访客 · Unique visitors · UV](#ko18-23)　·　[基数效应 · Base effect](#ko18-24)　·　[加权平均 · Weighted average](#ko18-25)　·　[双轴图 · Dual-axis chart](#ko18-26)　·　[辛普森悖论 · Simpson’s paradox](#ko18-27)　·　[直接标准化 · Direct standardization](#ko18-28)　·　[列联表 · Contingency table](#ko18-29)　·　[边际合计 · Marginal total](#ko18-30)　·　[透视表 · Pivot table](#ko18-31)　·　[长表 · Long format](#ko18-32)　·　[求和 · SUM](#ko18-33)　·　[均值 · AVERAGE](#ko18-34)　·　[计数 · COUNT](#ko18-35)　·　[非空计数 · COUNTA](#ko18-36)　·　[空白计数 · COUNTBLANK](#ko18-37)　·　[最大值 · MAX](#ko18-38)　·　[最小值 · MIN](#ko18-39)　·　[第K大值 · LARGE](#ko18-40)　·　[第K小值 · SMALL](#ko18-41)　·　[中位数函数 · MEDIAN](#ko18-42)　·　[单众数 · MODE.SNGL](#ko18-43)　·　[样本标准差 · STDEV.S](#ko18-44)　·　[总体标准差 · STDEV.P](#ko18-45)　·　[包含端点的分位数 · PERCENTILE.INC](#ko18-46)　·　[包含端点的四分位数 · QUARTILE.INC](#ko18-47)　·　[并列排名 · RANK.EQ](#ko18-48)　·　[乘积求和 · SUMPRODUCT](#ko18-49)　·　[条件计数 · COUNTIF](#ko18-50)　·　[多条件计数 · COUNTIFS](#ko18-51)　·　[条件求和 · SUMIF](#ko18-52)　·　[多条件求和 · SUMIFS](#ko18-53)　·　[条件平均 · AVERAGEIF](#ko18-54)　·　[多条件平均 · AVERAGEIFS](#ko18-55)　·　[条件最大值 · MAXIFS](#ko18-56)　·　[条件最小值 · MINIFS](#ko18-57)　·　[分类汇总 · SUBTOTAL](#ko18-58)　·　[横向或纵向查找 · XLOOKUP](#ko18-59)　·　[纵向查找 · VLOOKUP](#ko18-60)　·　[索引取值 · INDEX](#ko18-61)　·　[位置匹配 · MATCH](#ko18-62)　·　[扩展位置匹配 · XMATCH](#ko18-63)　·　[筛选函数 · FILTER](#ko18-64)　·　[去重函数 · UNIQUE](#ko18-65)　·　[排序函数 · SORT](#ko18-66)　·　[按数组排序 · SORTBY](#ko18-67)　·　[选列 · CHOOSECOLS](#ko18-68)　·　[取行 · TAKE](#ko18-69)　·　[舍弃行列 · DROP](#ko18-70)　·　[纵向堆叠 · VSTACK](#ko18-71)　·　[横向堆叠 · HSTACK](#ko18-72)　·　[计行 · ROWS](#ko18-73)　·　[查无匹配处理 · IFNA](#ko18-74)　·　[去除多余空格 · TRIM](#ko18-75)　·　[清除控制字符 · CLEAN](#ko18-76)　·　[文本长度 · LEN](#ko18-77)　·　[左侧截取 · LEFT](#ko18-78)　·　[右侧截取 · RIGHT](#ko18-79)　·　[中段截取 · MID](#ko18-80)　·　[区分大小写定位 · FIND](#ko18-81)　·　[忽略大小写定位 · SEARCH](#ko18-82)　·　[按内容替换 · SUBSTITUTE](#ko18-83)　·　[分列 · TEXTSPLIT](#ko18-84)　·　[文本合并 · TEXTJOIN](#ko18-85)　·　[统一大写 · UPPER](#ko18-86)　·　[精确文本比较 · EXACT](#ko18-87)　·　[文本转数值 · VALUE](#ko18-88)　·　[数字格式化 · TEXT](#ko18-89)　·　[四舍五入 · ROUND](#ko18-90)　·　[向外舍入 · ROUNDUP](#ko18-91)　·　[向内舍入 · ROUNDDOWN](#ko18-92)　·　[条件判断 · IF](#ko18-93)　·　[多分支判断 · IFS](#ko18-94)　·　[逻辑与 · AND](#ko18-95)　·　[逻辑或 · OR](#ko18-96)　·　[错误处理 · IFERROR](#ko18-97)　·　[局部命名 · LET](#ko18-98)　·　[自定义函数 · LAMBDA](#ko18-99)　·　[构造日期 · DATE](#ko18-100)　·　[提取年份 · YEAR](#ko18-101)　·　[提取月份 · MONTH](#ko18-102)　·　[提取日号 · DAY](#ko18-103)　·　[星期序号 · WEEKDAY](#ko18-104)　·　[月末日期 · EOMONTH](#ko18-105)　·　[整月偏移 · EDATE](#ko18-106)　·　[工作日计数 · NETWORKDAYS](#ko18-107)　·　[工作日平移 · WORKDAY](#ko18-108)　·　[相对引用 · Relative reference](#ko18-109)　·　[绝对引用 · Absolute reference](#ko18-110)　·　[混合引用 · Mixed reference](#ko18-111)　·　[内连接 · Inner join](#ko18-112)　·　[左连接 · Left join](#ko18-113)　·　[全外连接 · Full outer join](#ko18-114)　·　[反连接 · Anti join](#ko18-115)　·　[一对多 · One-to-many](#ko18-116)　·　[多对多 · Many-to-many](#ko18-117)　·　[复合键 · Composite key](#ko18-118)　·　[数据字典 · Data dictionary](#ko18-119)　·　[缺失值填补 · Imputation](#ko18-120)　·　[数据血缘 · Data lineage](#ko18-121)　·　[宽表 · Wide format](#ko18-122)　·　[逆透视 · Unpivot](#ko18-123)　·　[边际路程 · Incremental distance](#ko19-1)　·　[停留时间 · Dwell time](#ko19-2)　·　[时间窗 · Time window](#ko19-3)　·　[硬约束 · Hard constraint](#ko19-4)　·　[往返距离 · Round-trip distance](#ko19-5)　·　[行程时间估算 · Travel time estimation](#ko19-6)　·　[剩余里程 · Remaining distance allowance](#ko19-7)　·　[配速 · Pace](#ko19-8)　·　[备选行程 · Contingency itinerary](#ko19-9)

<a id="ko17-51"></a>

## o17.51　模块未找到 · ModuleNotFoundError

无法定位指定模块

Module cannot be located

![模块未找到 · ModuleNotFoundError · 模块未找到 · ModuleNotFoundError](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-51.png)

**初阶 · Start**

在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。 用一个小例子解释 ModuleNotFoundError（模块未找到）。

Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Explain ModuleNotFoundError in plain language with a tiny example.

**中阶 · Compare**

在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。演示 ModuleNotFoundError（模块未找到）。 比较解释器与安装环境，标出触发位置和当时的状态。

Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Illustrate ModuleNotFoundError. Compare interpreter and installation. Point out the line that triggers it.

**高阶 · Review**

在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。排查 ModuleNotFoundError（模块未找到）。 比较解释器与安装环境。给最短可复现片段、修正和一条回归断言， 禁止改真实文件。与一种相似错误对照，解释如何分辨。

Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Diagnose ModuleNotFoundError. Compare interpreter and installation. Show minimal reproduction, fix and regression assertion without touching original files. Distinguish it from one similar failure.

**专业判断 · Why it matters**

环境可能不一致。

Environments may differ.

[回目录 · Contents](#toc)

<a id="ko17-52"></a>

## o17.52　断言错误 · AssertionError

启用的断言条件为假

Enabled assertion failed

![断言错误 · AssertionError · 断言错误 · AssertionError](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-52.png)

**初阶 · Start**

在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。用一个小例子解释 AssertionError（断言错误）。

Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Explain AssertionError in plain language with a tiny example.

**中阶 · Compare**

在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。演示 AssertionError（断言错误）。 比较预期与实际行数，标出触发位置和当时的状态。

Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Illustrate AssertionError. Compare expected and actual rows. Point out the line that triggers it.

**高阶 · Review**

在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。排查 AssertionError（断言错误）。 比较预期与实际行数。给最短可复现片段、修正和一条回归断言，禁止改真实文件。 与一种相似错误对照，解释如何分辨。

Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Diagnose AssertionError. Compare expected and actual rows. Show minimal reproduction, fix and regression assertion without touching original files. Distinguish it from one similar failure.

**专业判断 · Why it matters**

先核实预期。

Expectations may be wrong.

[回目录 · Contents](#toc)

<a id="ko17-53"></a>

## o17.53　迭代结束 · StopIteration

迭代器没有下一项

Iterator exhausted

![迭代结束 · StopIteration · 迭代结束 · StopIteration](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-53.png)

**初阶 · Start**

在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。用一个小例子解释 StopIteration（迭代结束）。

Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Explain StopIteration in plain language with a tiny example.

**中阶 · Compare**

在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。演示 StopIteration（迭代结束）。 对空迭代器调用next，标出触发位置和当时的状态。

Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Illustrate StopIteration. Call next on an empty iterator. Point out the line that triggers it.

**高阶 · Review**

在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。排查 StopIteration（迭代结束）。 对空迭代器调用next。给最短可复现片段、修正和一条回归断言， 禁止改真实文件。与一种相似错误对照，解释如何分辨。

Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Diagnose StopIteration. Call next on an empty iterator. Show minimal reproduction, fix and regression assertion without touching original files. Distinguish it from one similar failure.

**专业判断 · Why it matters**

正常结束也有信号。

Exhaustion is a normal signal.

[回目录 · Contents](#toc)

<a id="ko17-54"></a>

## o17.54　递归深度错误 · RecursionError

超出递归限制

Exceeded recursion limit

![递归深度错误 · RecursionError · 递归深度错误 · RecursionError](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-54.png)

**初阶 · Start**

在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。 用一个小例子解释 RecursionError（递归深度错误）。

Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Explain RecursionError in plain language with a tiny example.

**中阶 · Compare**

在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。演示 RecursionError（递归深度错误）。 检查嵌套名单停止条件，标出触发位置和当时的状态。

Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Illustrate RecursionError. Inspect recursive base case. Point out the line that triggers it.

**高阶 · Review**

在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。排查 RecursionError（递归深度错误）。 检查嵌套名单停止条件。给最短可复现片段、修正和一条回归断言， 禁止改真实文件。与一种相似错误对照，解释如何分辨。

Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Diagnose RecursionError. Inspect recursive base case. Show minimal reproduction, fix and regression assertion without touching original files. Distinguish it from one similar failure.

**专业判断 · Why it matters**

缺终止条件会不断调用。

Missing base case prolongs calls.

[回目录 · Contents](#toc)

<a id="ko17-55"></a>

## o17.55　输入结束 · EOFError

请求输入时已无可读内容

Input requested past end

![输入结束 · EOFError · 输入结束 · EOFError](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-55.png)

**初阶 · Start**

在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。用一个小例子解释 EOFError（输入结束）。

Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Explain EOFError in plain language with a tiny example.

**中阶 · Compare**

在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。演示 EOFError（输入结束）。模拟input无输入， 标出触发位置和当时的状态。

Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Illustrate EOFError. Simulate exhausted input. Point out the line that triggers it.

**高阶 · Review**

在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。排查 EOFError（输入结束）。模拟input无输入。 给最短可复现片段、修正和一条回归断言，禁止改真实文件。与一种相似错误对照， 解释如何分辨。

Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Diagnose EOFError. Simulate exhausted input. Show minimal reproduction, fix and regression assertion without touching original files. Distinguish it from one similar failure.

**专业判断 · Why it matters**

空行与结束不同。

Blank lines differ from EOF.

[回目录 · Contents](#toc)

<a id="ko17-56"></a>

## o17.56　断点 · Breakpoint

运行暂停位置

Execution pause location

![断点 · Breakpoint · 断点 · Breakpoint](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-56.png)

**初阶 · Start**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 用「断点」做一个简单示范。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Give a simple example of “Breakpoint” here.

**中阶 · Compare**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 围绕「断点」，暂停在筛选前。展示关键一步和预期结果。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Focus on “Breakpoint”. Pause before filtering. Show the key step and its result.

**高阶 · Review**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 暂停在筛选前。列两个竞争解释、最小区分实验和预期观察，先不要改数据。 结合本例解释为什么这样用「断点」，再给出一个做法需要改变的条件。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Pause before filtering. Give competing hypotheses, a discriminating test and predicted observations before edits. Explain the choice of “Breakpoint” and show where this rule could fail.

**专业判断 · Why it matters**

保留原始状态。

Preserves prior state.

[回目录 · Contents](#toc)

<a id="ko17-57"></a>

## o17.57　条件断点 · Conditional breakpoint

条件成立才暂停

Pause when condition holds

![条件断点 · Conditional breakpoint · 条件断点 · Conditional breakpoint](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-57.png)

**初阶 · Start**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 用「条件断点」做一个简单示范。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Give a simple example of “Conditional breakpoint” here.

**中阶 · Compare**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 围绕「条件断点」，只停第二行。展示关键一步和预期结果。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Focus on “Conditional breakpoint”. Stop on row two. Show the key step and its result.

**高阶 · Review**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 只停第二行。列两个竞争解释、最小区分实验和预期观察，先不要改数据。 结合本例解释为什么这样用「条件断点」，再给出一个做法需要改变的条件。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Stop on row two. Give competing hypotheses, a discriminating test and predicted observations before edits. Explain the choice of “Conditional breakpoint” and show where this rule could fail.

**专业判断 · Why it matters**

减少无关暂停。

Skips unrelated iterations.

[回目录 · Contents](#toc)

<a id="ko17-58"></a>

## o17.58　单步进入 · Step into

进入被调函数执行

Follow a function call

![单步进入 · Step into · 单步进入 · Step into](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-58.png)

**初阶 · Start**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 用「单步进入」做一个简单示范。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Give a simple example of “Step into” here.

**中阶 · Compare**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 围绕「单步进入」，进入清洗函数。展示关键一步和预期结果。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Focus on “Step into”. Enter cleaner. Show the key step and its result.

**高阶 · Review**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 进入清洗函数。列两个竞争解释、最小区分实验和预期观察，先不要改数据。 结合本例解释为什么这样用「单步进入」，再给出一个做法需要改变的条件。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Enter cleaner. Give competing hypotheses, a discriminating test and predicted observations before edits. Explain the choice of “Step into” and show where this rule could fail.

**专业判断 · Why it matters**

定位转换过程。

Exposes transformations.

[回目录 · Contents](#toc)

<a id="ko17-59"></a>

## o17.59　单步跳过 · Step over

执行调用后停在下一行

Run past a call

![单步跳过 · Step over · 单步跳过 · Step over](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-59.png)

**初阶 · Start**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 用「单步跳过」做一个简单示范。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Give a simple example of “Step over” here.

**中阶 · Compare**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 围绕「单步跳过」，比较调用前后。展示关键一步和预期结果。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Focus on “Step over”. Compare before and after. Show the key step and its result.

**高阶 · Review**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 比较调用前后。列两个竞争解释、最小区分实验和预期观察，先不要改数据。 结合本例解释为什么这样用「单步跳过」，再给出一个做法需要改变的条件。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Compare before and after. Give competing hypotheses, a discriminating test and predicted observations before edits. Explain the choice of “Step over” and show where this rule could fail.

**专业判断 · Why it matters**

快速缩小范围。

Narrows scope quickly.

[回目录 · Contents](#toc)

<a id="ko17-60"></a>

## o17.60　监视表达式 · Watch expression

持续查看指定值

Expression inspected across stops

![监视表达式 · Watch expression · 监视表达式 · Watch expression](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-60.png)

**初阶 · Start**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 用「监视表达式」做一个简单示范。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Give a simple example of “Watch expression” here.

**中阶 · Compare**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 围绕「监视表达式」，监看列表长度。展示关键一步和预期结果。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Focus on “Watch expression”. Watch list length. Show the key step and its result.

**高阶 · Review**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 监看列表长度。列两个竞争解释、最小区分实验和预期观察，先不要改数据。 结合本例解释为什么这样用「监视表达式」，再给出一个做法需要改变的条件。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Watch list length. Give competing hypotheses, a discriminating test and predicted observations before edits. Explain the choice of “Watch expression” and show where this rule could fail.

**专业判断 · Why it matters**

找到首次变化。

Finds first divergence.

[回目录 · Contents](#toc)

<a id="ko17-61"></a>

## o17.61　日志级别 · Log level

按用途或严重性区分记录

Message severity or purpose

![日志级别 · Log level · 日志级别 · Log level](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-61.png)

**初阶 · Start**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 用「日志级别」做一个简单示范。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Give a simple example of “Log level” here.

**中阶 · Compare**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 围绕「日志级别」，区分调试与错误。展示关键一步和预期结果。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Focus on “Log level”. Separate debug and error. Show the key step and its result.

**高阶 · Review**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 区分调试与错误。列两个竞争解释、最小区分实验和预期观察，先不要改数据。 结合本例解释为什么这样用「日志级别」，再给出一个做法需要改变的条件。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Separate debug and error. Give competing hypotheses, a discriminating test and predicted observations before edits. Explain the choice of “Log level” and show where this rule could fail.

**专业判断 · Why it matters**

规则未知不宜报错。

Unknown policy may be valid.

[回目录 · Contents](#toc)

<a id="ko17-62"></a>

## o17.62　结构化日志 · Structured logging

固定字段的事件记录

Events with stable fields

![结构化日志 · Structured logging · 结构化日志 · Structured logging](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-62.png)

**初阶 · Start**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 用「结构化日志」做一个简单示范。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Give a simple example of “Structured logging” here.

**中阶 · Compare**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 围绕「结构化日志」，只记行号和状态。展示关键一步和预期结果。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Focus on “Structured logging”. Log row ID and status only. Show the key step and its result.

**高阶 · Review**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 只记行号和状态。列两个竞争解释、最小区分实验和预期观察，先不要改数据。 结合本例解释为什么这样用「结构化日志」，再给出一个做法需要改变的条件。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Log row ID and status only. Give competing hypotheses, a discriminating test and predicted observations before edits. Explain the choice of “Structured logging” and show where this rule could fail.

**专业判断 · Why it matters**

可筛查且少暴露内容。

Enables filtering with less exposure.

[回目录 · Contents](#toc)

<a id="ko17-63"></a>

## o17.63　二分定位 · Bisection

逐次缩小问题范围

Halving the search interval

![二分定位 · Bisection · 二分定位 · Bisection](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-63.png)

**初阶 · Start**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 用「二分定位」做一个简单示范。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Give a simple example of “Bisection” here.

**中阶 · Compare**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 围绕「二分定位」，从处理中段检查计数。展示关键一步和预期结果。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Focus on “Bisection”. Check midpoint count. Show the key step and its result.

**高阶 · Review**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 从处理中段检查计数。列两个竞争解释、最小区分实验和预期观察，先不要改数据。 结合本例解释为什么这样用「二分定位」，再给出一个做法需要改变的条件。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Check midpoint count. Give competing hypotheses, a discriminating test and predicted observations before edits. Explain the choice of “Bisection” and show where this rule could fail.

**专业判断 · Why it matters**

定位首次丢行阶段。

Narrows the loss stage.

[回目录 · Contents](#toc)

<a id="ko17-64"></a>

## o17.64　差分测试 · Differential testing

比较两实现同输入输出

Compare implementations on shared input

![差分测试 · Differential testing · 差分测试 · Differential testing](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-64.png)

**初阶 · Start**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 用「差分测试」做一个简单示范。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Give a simple example of “Differential testing” here.

**中阶 · Compare**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 围绕「差分测试」，对比旧版结果。展示关键一步和预期结果。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Focus on “Differential testing”. Compare older implementation. Show the key step and its result.

**高阶 · Review**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 对比旧版结果。列两个竞争解释、最小区分实验和预期观察，先不要改数据。 结合本例解释为什么这样用「差分测试」，再给出一个做法需要改变的条件。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Compare older implementation. Give competing hypotheses, a discriminating test and predicted observations before edits. Explain the choice of “Differential testing” and show where this rule could fail.

**专业判断 · Why it matters**

差异仍需规格裁决。

Differences need adjudication.

[回目录 · Contents](#toc)

<a id="ko17-65"></a>

## o17.65　最小失败输入 · Minimal failing input

仍能暴露问题的最小样本

Smallest case exhibiting failure

![最小失败输入 · Minimal failing input · 最小失败输入 · Minimal failing input](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-65.png)

**初阶 · Start**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 用「最小失败输入」做一个简单示范。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Give a simple example of “Minimal failing input” here.

**中阶 · Compare**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 围绕「最小失败输入」，只留空行重试。展示关键一步和预期结果。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Focus on “Minimal failing input”. Retry only blank row. Show the key step and its result.

**高阶 · Review**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 只留空行重试。列两个竞争解释、最小区分实验和预期观察，先不要改数据。 结合本例解释为什么这样用「最小失败输入」，再给出一个做法需要改变的条件。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Retry only blank row. Give competing hypotheses, a discriminating test and predicted observations before edits. Explain the choice of “Minimal failing input” and show where this rule could fail.

**专业判断 · Why it matters**

排除无关变量。

Removes distractions.

[回目录 · Contents](#toc)

<a id="ko17-66"></a>

## o17.66　偏一错误 · Off-by-one error

边界多或少一步

Boundary shifted by one

![偏一错误 · Off-by-one error · 偏一错误 · Off-by-one error](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-66.png)

**初阶 · Start**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 用「偏一错误」做一个简单示范。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Give a simple example of “Off-by-one error” here.

**中阶 · Compare**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 围绕「偏一错误」，检查最后一行是否处理。展示关键一步和预期结果。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Focus on “Off-by-one error”. Check last row processing. Show the key step and its result.

**高阶 · Review**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 检查最后一行是否处理。列两个竞争解释、最小区分实验和预期观察， 先不要改数据。结合本例解释为什么这样用「偏一错误」， 再给出一个做法需要改变的条件。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Check last row processing. Give competing hypotheses, a discriminating test and predicted observations before edits. Explain the choice of “Off-by-one error” and show where this rule could fail.

**专业判断 · Why it matters**

少一行可能无关空行。

Missing one may be unrelated to blanks.

[回目录 · Contents](#toc)

<a id="ko17-67"></a>

## o17.67　橡皮鸭调试 · Rubber duck debugging

逐句解释代码找矛盾

Explaining code to uncover contradictions

![橡皮鸭调试 · Rubber duck debugging · 橡皮鸭调试 · Rubber duck debugging](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-67.png)

**初阶 · Start**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 用「橡皮鸭调试」做一个简单示范。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Give a simple example of “Rubber duck debugging” here.

**中阶 · Compare**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 围绕「橡皮鸭调试」，口述每步行数。展示关键一步和预期结果。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Focus on “Rubber duck debugging”. Narrate counts at each step. Show the key step and its result.

**高阶 · Review**

本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 口述每步行数。列两个竞争解释、最小区分实验和预期观察，先不要改数据。 结合本例解释为什么这样用「橡皮鸭调试」，再给出一个做法需要改变的条件。

Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Narrate counts at each step. Give competing hypotheses, a discriminating test and predicted observations before edits. Explain the choice of “Rubber duck debugging” and show where this rule could fail.

**专业判断 · Why it matters**

隐含假设浮现。

Surfaces assumptions.

[回目录 · Contents](#toc)

<a id="ko17-68"></a>

## o17.68　偶发失败 · Flaky test

同一版本结果不稳定

Inconsistent outcome without code changes

![偶发失败 · Flaky test · 偶发失败 · Flaky test](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-68.png)

**初阶 · Start**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。 用「偶发失败」做一个简单示范。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Give a simple example of “Flaky test” here.

**中阶 · Compare**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「偶发失败」， 记录重复运行结果。展示关键一步和预期结果。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Focus on “Flaky test”. Repeat and log outcomes. Show the key step and its result.

**高阶 · Review**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。记录重复运行结果。 用隔离目录设计修复前后对照，记录失败次数和顺序。 结合本例解释为什么这样用「偶发失败」，再给出一个做法需要改变的条件。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Repeat and log outcomes. Design before-and-after trials in isolated directories and record order and failures. Explain the choice of “Flaky test” and show where this rule could fail.

**专业判断 · Why it matters**

一次通过不足以结案。

One pass cannot close the issue.

[回目录 · Contents](#toc)

<a id="ko17-69"></a>

## o17.69　共享可变状态 · Shared mutable state

多处能修改同一对象

State writable from multiple places

![共享可变状态 · Shared mutable state · 共享可变状态 · Shared mutable state](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-69.png)

**初阶 · Start**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。 用「共享可变状态」做一个简单示范。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Give a simple example of “Shared mutable state” here.

**中阶 · Compare**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。 围绕「共享可变状态」，跟踪文件写入方。展示关键一步和预期结果。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Focus on “Shared mutable state”. Trace file writers. Show the key step and its result.

**高阶 · Review**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。跟踪文件写入方。 用隔离目录设计修复前后对照，记录失败次数和顺序。 结合本例解释为什么这样用「共享可变状态」，再给出一个做法需要改变的条件。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Trace file writers. Design before-and-after trials in isolated directories and record order and failures. Explain the choice of “Shared mutable state” and show where this rule could fail.

**专业判断 · Why it matters**

相互影响难复现。

Interference depends on order.

[回目录 · Contents](#toc)

<a id="ko17-70"></a>

## o17.70　测试隔离 · Test isolation

不同用例互不影响

Independent test state

![测试隔离 · Test isolation · 测试隔离 · Test isolation](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-70.png)

**初阶 · Start**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。 用「测试隔离」做一个简单示范。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Give a simple example of “Test isolation” here.

**中阶 · Compare**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「测试隔离」， 为每例分配目录。展示关键一步和预期结果。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Focus on “Test isolation”. Give each test a directory. Show the key step and its result.

**高阶 · Review**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。为每例分配目录。 用隔离目录设计修复前后对照，记录失败次数和顺序。 结合本例解释为什么这样用「测试隔离」，再给出一个做法需要改变的条件。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Give each test a directory. Design before-and-after trials in isolated directories and record order and failures. Explain the choice of “Test isolation” and show where this rule could fail.

**专业判断 · Why it matters**

防止文件重名。

Avoids name collisions.

[回目录 · Contents](#toc)

<a id="ko17-71"></a>

## o17.71　清理阶段 · Teardown

测试结束释放资源

Post-test cleanup

![清理阶段 · Teardown · 清理阶段 · Teardown](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-71.png)

**初阶 · Start**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。 用「清理阶段」做一个简单示范。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Give a simple example of “Teardown” here.

**中阶 · Compare**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「清理阶段」， 异常时也清理样例。展示关键一步和预期结果。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Focus on “Teardown”. Clean fixtures after failure. Show the key step and its result.

**高阶 · Review**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。异常时也清理样例。 用隔离目录设计修复前后对照，记录失败次数和顺序。 结合本例解释为什么这样用「清理阶段」，再给出一个做法需要改变的条件。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Clean fixtures after failure. Design before-and-after trials in isolated directories and record order and failures. Explain the choice of “Teardown” and show where this rule could fail.

**专业判断 · Why it matters**

残留会污染下轮。

Leftovers affect later runs.

[回目录 · Contents](#toc)

<a id="ko17-72"></a>

## o17.72　版本锁定 · Version pinning

固定依赖版本

Fixing dependency versions

![版本锁定 · Version pinning · 版本锁定 · Version pinning](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-72.png)

**初阶 · Start**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。 用「版本锁定」做一个简单示范。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Give a simple example of “Version pinning” here.

**中阶 · Compare**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「版本锁定」， 比较依赖清单。展示关键一步和预期结果。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Focus on “Version pinning”. Compare dependency lists. Show the key step and its result.

**高阶 · Review**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。比较依赖清单。 用隔离目录设计修复前后对照，记录失败次数和顺序。 结合本例解释为什么这样用「版本锁定」，再给出一个做法需要改变的条件。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Compare dependency lists. Design before-and-after trials in isolated directories and record order and failures. Explain the choice of “Version pinning” and show where this rule could fail.

**专业判断 · Why it matters**

排除环境漂移。

Controls drift.

[回目录 · Contents](#toc)

<a id="ko17-73"></a>

## o17.73　随机种子 · Random seed

可复现伪随机序列的起点

Starting value for pseudorandom sequence

![随机种子 · Random seed · 随机种子 · Random seed](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-73.png)

**初阶 · Start**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。 用「随机种子」做一个简单示范。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Give a simple example of “Random seed” here.

**中阶 · Compare**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「随机种子」， 保留打乱顺序的种子。展示关键一步和预期结果。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Focus on “Random seed”. Record shuffle seed. Show the key step and its result.

**高阶 · Review**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。 保留打乱顺序的种子。用隔离目录设计修复前后对照，记录失败次数和顺序。 结合本例解释为什么这样用「随机种子」，再给出一个做法需要改变的条件。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Record shuffle seed. Design before-and-after trials in isolated directories and record order and failures. Explain the choice of “Random seed” and show where this rule could fail.

**专业判断 · Why it matters**

有助重现测试顺序。

Helps reproduce order.

[回目录 · Contents](#toc)

<a id="ko17-74"></a>

## o17.74　超时 · Timeout

等待超过设定期限

Wait exceeded a limit

![超时 · Timeout · 超时 · Timeout](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-74.png)

**初阶 · Start**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。 用「超时」做一个简单示范。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Give a simple example of “Timeout” here.

**中阶 · Compare**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「超时」， 记录超时前最后步骤。展示关键一步和预期结果。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Focus on “Timeout”. Log last completed step. Show the key step and its result.

**高阶 · Review**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。 记录超时前最后步骤。用隔离目录设计修复前后对照，记录失败次数和顺序。 结合本例解释为什么这样用「超时」，再给出一个做法需要改变的条件。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Log last completed step. Design before-and-after trials in isolated directories and record order and failures. Explain the choice of “Timeout” and show where this rule could fail.

**专业判断 · Why it matters**

延长等待可能遮住问题。

Longer waits can hide faults.

[回目录 · Contents](#toc)

<a id="ko17-75"></a>

## o17.75　根因分析 · Root cause analysis

追查导致现象的机制

Tracing the mechanism behind failure

![根因分析 · Root cause analysis · 根因分析 · Root cause analysis](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/17-%E6%8A%A5%E9%94%99%E6%8E%92%E6%9F%A5/figures/17-75.png)

**初阶 · Start**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。 用「根因分析」做一个简单示范。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Give a simple example of “Root cause analysis” here.

**中阶 · Compare**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「根因分析」， 只换文件名重跑。展示关键一步和预期结果。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Focus on “Root cause analysis”. Change filenames only. Show the key step and its result.

**高阶 · Review**

本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。只换文件名重跑。 用隔离目录设计修复前后对照，记录失败次数和顺序。 结合本例解释为什么这样用「根因分析」，再给出一个做法需要改变的条件。

A local export test passes alone but sometimes fails in the suite using a shared temp name. Change filenames only. Design before-and-after trials in isolated directories and record order and failures. Explain the choice of “Root cause analysis” and show where this rule could fail.

**专业判断 · Why it matters**

单改变量有助验证。

Isolates a candidate cause.

[回目录 · Contents](#toc)

<a id="ko18-1"></a>

## o18.1　绝对变化量 · Absolute change

本期数减基期数，保留正负方向和原单位

Current minus prior value in the original unit, retaining sign

![绝对变化量 · Absolute change · 绝对变化量 · Absolute change](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-01.png)

**初阶 · Start**

店铺订单表。练习数据，上周线上30线下20单，本周线上45线下15单，渠道互斥。 找出变化方向相反的指标。

Shop orders. Practice data. Last week 30 web and 20 store orders, this week 45 web and 15 store. Channels exclusive. Find opposing movements.

**中阶 · Compare**

店铺订单表。练习数据，上周线上30线下20单，本周线上45线下15单，渠道互斥。 找出变化方向相反的指标。分别算总量、线上与线下增减。

Shop orders. Practice data. Last week 30 web and 20 store orders, this week 45 web and 15 store. Channels exclusive. Find opposing movements. Compute total and channel changes.

**高阶 · Review**

店铺订单表。练习数据，上周线上30线下20单，本周线上45线下15单，渠道互斥。 找出变化方向相反的指标。分别算总量、线上与线下增减。 给可复算式和一句不能推出的结论。 先核对两种渠道与总数，再指出缺少订单明细时仍不能断定的内容。

Shop orders. Practice data. Last week 30 web and 20 store orders, this week 45 web and 15 store. Channels exclusive. Find opposing movements. Compute total and channel changes. Give reproducible arithmetic and one unsupported inference. Reconcile channel counts to totals and mark what cannot be concluded without order records.

**专业判断 · Why it matters**

总数上升会掩盖局部下降。汇总订单不能说明每位顾客的行为。

Total growth can hide local loss. Order totals cannot establish individual behavior.

[回目录 · Contents](#toc)

<a id="ko18-2"></a>

## o18.2　贡献分解 · Contribution analysis

把总变化拆到各个组成部分

Break total change into component contributions

![贡献分解 · Contribution analysis · 贡献分解 · Contribution analysis](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-02.png)

**初阶 · Start**

店铺订单表。练习数据，上周线上30线下20单，本周线上45线下15单，渠道互斥。 拆出净增长来自哪里。

Shop orders. Practice data. Last week 30 web and 20 store orders, this week 45 web and 15 store. Channels exclusive. Decompose net growth.

**中阶 · Compare**

店铺订单表。练习数据，上周线上30线下20单，本周线上45线下15单，渠道互斥。 拆出净增长来自哪里。把两渠道增量加回总增量，解释负贡献。

Shop orders. Practice data. Last week 30 web and 20 store orders, this week 45 web and 15 store. Channels exclusive. Decompose net growth. Reconcile channel changes and explain negative contribution.

**高阶 · Review**

店铺订单表。练习数据，上周线上30线下20单，本周线上45线下15单，渠道互斥。 拆出净增长来自哪里。把两渠道增量加回总增量，解释负贡献。 给可复算式和一句不能推出的结论。 先核对两种渠道与总数，再指出缺少订单明细时仍不能断定的内容。

Shop orders. Practice data. Last week 30 web and 20 store orders, this week 45 web and 15 store. Channels exclusive. Decompose net growth. Reconcile channel changes and explain negative contribution. Give reproducible arithmetic and one unsupported inference. Reconcile channel counts to totals and mark what cannot be concluded without order records.

**专业判断 · Why it matters**

一个渠道可以抵消另一个。汇总订单不能说明每位顾客的行为。

One channel can offset another. Order totals cannot establish individual behavior.

[回目录 · Contents](#toc)

<a id="ko18-3"></a>

## o18.3　对账 · Reconciliation

按同一标识和时间范围核对两组记录

Match records by common keys and time window

![对账 · Reconciliation · 对账 · Reconciliation](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-03.png)

**初阶 · Start**

店铺订单表。练习数据，上周线上30线下20单，本周线上45线下15单，渠道互斥。 若收款表只有58单如何排查。

Shop orders. Practice data. Last week 30 web and 20 store orders, this week 45 web and 15 store. Channels exclusive. Investigate a payment report with 58 orders.

**中阶 · Compare**

店铺订单表。练习数据，上周线上30线下20单，本周线上45线下15单，渠道互斥。 若收款表只有58单如何排查。先找订单键和时间口径，再查退款，不猜差额来源。

Shop orders. Practice data. Last week 30 web and 20 store orders, this week 45 web and 15 store. Channels exclusive. Investigate a payment report with 58 orders. Check keys and time scope before refunds. Avoid guessing.

**高阶 · Review**

店铺订单表。练习数据，上周线上30线下20单，本周线上45线下15单，渠道互斥。 若收款表只有58单如何排查。先找订单键和时间口径，再查退款，不猜差额来源。 给可复算式和一句不能推出的结论。 先核对两种渠道与总数，再指出缺少订单明细时仍不能断定的内容。

Shop orders. Practice data. Last week 30 web and 20 store orders, this week 45 web and 15 store. Channels exclusive. Investigate a payment report with 58 orders. Check keys and time scope before refunds. Avoid guessing. Give reproducible arithmetic and one unsupported inference. Reconcile channel counts to totals and mark what cannot be concluded without order records.

**专业判断 · Why it matters**

两单差额不能直接定位具体订单。汇总订单不能说明每位顾客的行为。

A gap of two does not identify missing orders. Order totals cannot establish individual behavior.

[回目录 · Contents](#toc)

<a id="ko18-4"></a>

## o18.4　转化率 · Conversion rate

目标行为数占符合条件基数的比例

Share of an eligible base completing a target action

![转化率 · Conversion rate · 转化率 · Conversion rate](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-04.png)

**初阶 · Start**

邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 比较发送和送达两种口径。

Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Compare sent and delivered bases.

**中阶 · Compare**

邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 比较发送和送达两种口径。分别解释运营全程和收到后的报名。

Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Compare sent and delivered bases. Separate end-to-end performance from post-delivery response.

**高阶 · Review**

邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 比较发送和送达两种口径。分别解释运营全程和收到后的报名。 写清分子分母、单位和去重范围。 用分母变化检验比较是否公平，标出跨渠道身份无法核对时的限制。

Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Compare sent and delivered bases. Separate end-to-end performance from post-delivery response. State numerator, denominator, units and deduplication scope. Test comparability under a changed denominator and state the limit of missing cross-channel identities.

**专业判断 · Why it matters**

只有按发送计算时，未送达者才计入分母。不同渠道可能触达同一人。

Only the sent base includes failed delivery. Channels may reach the same person.

[回目录 · Contents](#toc)

<a id="ko18-5"></a>

## o18.5　包含关系 · Subset relationship

每个下游对象都应属于指定上游集合

Every downstream member belongs to the defined upstream set

![包含关系 · Subset relationship · 包含关系 · Subset relationship](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-05.png)

**初阶 · Start**

邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 列逐行校验条件。

Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Define row checks.

**中阶 · Compare**

邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 列逐行校验条件。检查非负整数、报名不超送达、送达不超发送。

Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Define row checks. Check nonnegative integers and nested counts.

**高阶 · Review**

邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 列逐行校验条件。检查非负整数、报名不超送达、送达不超发送。 写清分子分母、单位和去重范围。 用分母变化检验比较是否公平，标出跨渠道身份无法核对时的限制。

Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Define row checks. Check nonnegative integers and nested counts. State numerator, denominator, units and deduplication scope. Test comparability under a changed denominator and state the limit of missing cross-channel identities.

**专业判断 · Why it matters**

同批人才能使用包含关系。不同渠道可能触达同一人。

Nesting assumes a shared cohort. Channels may reach the same person.

[回目录 · Contents](#toc)

<a id="ko18-6"></a>

## o18.6　零分母 · Zero denominator

分母为零时比率没有定义

A ratio is undefined when its denominator is zero

![零分母 · Zero denominator · 零分母 · Zero denominator](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-06.png)

**初阶 · Start**

邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 写送达为零时的处理。

Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Handle zero deliveries.

**中阶 · Compare**

邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 写送达为零时的处理。区分无样本和有送达无报名。

Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Handle zero deliveries. Separate no exposure from no response.

**高阶 · Review**

邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 写送达为零时的处理。区分无样本和有送达无报名。 写清分子分母、单位和去重范围。 用分母变化检验比较是否公平，标出跨渠道身份无法核对时的限制。

Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Handle zero deliveries. Separate no exposure from no response. State numerator, denominator, units and deduplication scope. Test comparability under a changed denominator and state the limit of missing cross-channel identities.

**专业判断 · Why it matters**

零除无法估计比例。不同渠道可能触达同一人。

Division by zero cannot yield a rate. Channels may reach the same person.

[回目录 · Contents](#toc)

<a id="ko18-7"></a>

## o18.7　百分点 · Percentage point · pp

两个百分率直接相减所得差值的单位

Unit of the arithmetic difference between percentages

![百分点 · Percentage point · pp · 百分点 · Percentage point · pp](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-07.png)

**初阶 · Start**

邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 比较两个渠道按送达人数计算的报名率。

Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Compare response among deliveries.

**中阶 · Compare**

邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 比较两个渠道按送达人数计算的报名率。同时给百分点差和以甲为基准的相对差。

Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Compare response among deliveries. Report points and relative change from A.

**高阶 · Review**

邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 比较两个渠道按送达人数计算的报名率。同时给百分点差和以甲为基准的相对差。 写清分子分母、单位和去重范围。 用分母变化检验比较是否公平，标出跨渠道身份无法核对时的限制。

Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Compare response among deliveries. Report points and relative change from A. State numerator, denominator, units and deduplication scope. Test comparability under a changed denominator and state the limit of missing cross-channel identities.

**专业判断 · Why it matters**

百分点差由两组报名率直接相减得到，相对变化还要除以基准报名率。不同渠道可能触达同一人。

Relative and absolute changes use different units. Channels may reach the same person.

[回目录 · Contents](#toc)

<a id="ko18-8"></a>

## o18.8　加权合并率 · Pooled rate

同口径下合计分子除以合计分母

Divide summed numerators by summed denominators on a consistent basis

![加权合并率 · Pooled rate · 加权合并率 · Pooled rate](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-08.png)

**初阶 · Start**

邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 合并两渠道送达人次。

Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Pool channel deliveries.

**中阶 · Compare**

邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 合并两渠道送达人次。比较简单平均和按送达人次合并，注明不跨渠道去重。

Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Pool channel deliveries. Compare equal and delivery weights without cross-channel deduplication.

**高阶 · Review**

邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 合并两渠道送达人次。比较简单平均和按送达人次合并，注明不跨渠道去重。 写清分子分母、单位和去重范围。 用分母变化检验比较是否公平，标出跨渠道身份无法核对时的限制。

Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Pool channel deliveries. Compare equal and delivery weights without cross-channel deduplication. State numerator, denominator, units and deduplication scope. Test comparability under a changed denominator and state the limit of missing cross-channel identities.

**专业判断 · Why it matters**

较大渠道贡献更多触达。不同渠道可能触达同一人。

Larger channels contribute more exposures. Channels may reach the same person.

[回目录 · Contents](#toc)

<a id="ko18-9"></a>

## o18.9　坐标轴基线 · Axis baseline

柱形长度开始计算的参照数值

The reference value from which bar lengths start

![坐标轴基线 · Axis baseline · 坐标轴基线 · Axis baseline](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-09.png)

**初阶 · Start**

邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 做并列柱图说明。

Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Specify paired bars.

**中阶 · Compare**

邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 做并列柱图说明。零基线，标率与分母，避免双轴。

Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Specify paired bars. Use zero baseline, rates and bases without dual axes.

**高阶 · Review**

邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 做并列柱图说明。零基线，标率与分母，避免双轴。 写清分子分母、单位和去重范围。 用分母变化检验比较是否公平，标出跨渠道身份无法核对时的限制。

Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Specify paired bars. Use zero baseline, rates and bases without dual axes. State numerator, denominator, units and deduplication scope. Test comparability under a changed denominator and state the limit of missing cross-channel identities.

**专业判断 · Why it matters**

相同高度差需要相同比例尺。不同渠道可能触达同一人。

Equal visual distances require a common scale. Channels may reach the same person.

[回目录 · Contents](#toc)

<a id="ko18-10"></a>

## o18.10　因果归因 · Causal attribution

判断某因素是否真正造成观察到的变化

Assess whether a factor caused the observed change

![因果归因 · Causal attribution · 因果归因 · Causal attribution](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-10.png)

**初阶 · Start**

邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 判断乙文案是否更好。

Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Evaluate B copy.

**中阶 · Compare**

邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 判断乙文案是否更好。先列受众和发送时间差异，建议可比较的复测。

Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Evaluate B copy. List audience and timing differences and design a fair retest.

**高阶 · Review**

邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人， 送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。 判断乙文案是否更好。先列受众和发送时间差异，建议可比较的复测。 写清分子分母、单位和去重范围。 用分母变化检验比较是否公平，标出跨渠道身份无法核对时的限制。

Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown. Evaluate B copy. List audience and timing differences and design a fair retest. State numerator, denominator, units and deduplication scope. Test comparability under a changed denominator and state the limit of missing cross-channel identities.

**专业判断 · Why it matters**

渠道选择并非随机分配。不同渠道可能触达同一人。

Channel choice is not random assignment. Channels may reach the same person.

[回目录 · Contents](#toc)

<a id="ko18-11"></a>

## o18.11　并发量 · Concurrency

同一时刻同时需要处理的对象数量

Number of cases requiring service at the same time

![并发量 · Concurrency · 并发量 · Concurrency](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-11.png)

**初阶 · Start**

原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 周二报名更多，周一报名率更高，两天到场人数均未知。 按以下新条件处理 若目标是减少工作人员的接待压力，还需要哪列？

Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — Tuesday had more sign-ups. Monday converted a higher share. Turnout is unknown. Apply this change — What else would help plan staffing?

**中阶 · Compare**

原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 周二报名更多，周一报名率更高，两天到场人数均未知。 按以下新条件处理 若目标是减少工作人员的接待压力，还需要哪列？ 列实际到场、到达时段和接待时长的采集粒度。

Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — Tuesday had more sign-ups. Monday converted a higher share. Turnout is unknown. Apply this change — What else would help plan staffing? Specify granularity for turnout, arrival window and service time.

**高阶 · Review**

原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 周二报名更多，周一报名率更高，两天到场人数均未知。 按以下新条件处理 若目标是减少工作人员的接待压力，还需要哪列？ 列实际到场、到达时段和接待时长的采集粒度。 以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。 用第二种算法或总量核对，并给一条不可据此做出的因果判断。

Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — Tuesday had more sign-ups. Monday converted a higher share. Turnout is unknown. Apply this change — What else would help plan staffing? Specify granularity for turnout, arrival window and service time. Let the new condition take priority. Justify one decision to retain and one to revisit. Reconcile by a second method or total and identify one unsupported causal claim.

**专业判断 · Why it matters**

接待压力由同一时段到达且尚未接待完的人数决定。一天的总报名量会掩盖短时间的拥挤。

Workload depends on overlapping arrivals and service times. Daily signup totals hide short bursts.

[回目录 · Contents](#toc)

<a id="ko18-12"></a>

## o18.12　归因窗口 · Attribution window

允许把后续行为归入某次接触的时间范围

Time within which an action may count toward a prior contact

![归因窗口 · Attribution window · 归因窗口 · Attribution window](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-12.png)

**初阶 · Start**

原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 20 不超过 100、25 不超过 200，仍无法从两行汇总复查重复提交。 按以下新条件处理 若报名允许跨日归因，原有哪条检查不能照搬？

Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — 20 ≤ 100 and 25 ≤ 200. Neither check verifies deduplication. Apply this change — What if later sign-ups credit an earlier visit?

**中阶 · Compare**

原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 20 不超过 100、25 不超过 200，仍无法从两行汇总复查重复提交。 按以下新条件处理 若报名允许跨日归因，原有哪条检查不能照搬？ 用一位周一访问周二报名者演示日期错位。

Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — 20 ≤ 100 and 25 ≤ 200. Neither check verifies deduplication. Apply this change — What if later sign-ups credit an earlier visit? Illustrate date misalignment with a Monday visit and Tuesday signup.

**高阶 · Review**

原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 20 不超过 100、25 不超过 200，仍无法从两行汇总复查重复提交。 按以下新条件处理 若报名允许跨日归因，原有哪条检查不能照搬？ 用一位周一访问周二报名者演示日期错位。 以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。 用第二种算法或总量核对，并给一条不可据此做出的因果判断。

Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — 20 ≤ 100 and 25 ≤ 200. Neither check verifies deduplication. Apply this change — What if later sign-ups credit an earlier visit? Illustrate date misalignment with a Monday visit and Tuesday signup. Let the new condition take priority. Justify one decision to retain and one to revisit. Reconcile by a second method or total and identify one unsupported causal claim.

**专业判断 · Why it matters**

日期窗口改变后，分子未必来自当天的分母。先把访问和后续报名对应起来，再判断记录是否异常。

With a longer window the numerator may come from earlier visitors. Link visits to later signups before flagging anomalies.

[回目录 · Contents](#toc)

<a id="ko18-13"></a>

## o18.13　浏览量 · Page views · PV

页面被浏览的总次数，可含重复访问

Total page views including repeat visits

![浏览量 · Page views · PV · 浏览量 · Page views · PV](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-13.png)

**初阶 · Start**

原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 周一 20/100 为 20%，周二 25/200 为 12.5%， 有效行可用 =C2/B2。 按以下新条件处理 若把访问改为浏览次数，指标名称应怎样调整？

Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — 20/100 gives 20%, 25/200 gives 12.5%. Use =C2/B2 for valid rows. Apply this change — What if you count page views instead?

**中阶 · Compare**

原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 周一 20/100 为 20%，周二 25/200 为 12.5%， 有效行可用 =C2/B2。 按以下新条件处理 若把访问改为浏览次数，指标名称应怎样调整？ 给新指标命名，并说明为何不能直接当每人报名概率。

Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — 20/100 gives 20%, 25/200 gives 12.5%. Use =C2/B2 for valid rows. Apply this change — What if you count page views instead? Rename the ratio and explain why it is not per-person probability.

**高阶 · Review**

原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 周一 20/100 为 20%，周二 25/200 为 12.5%， 有效行可用 =C2/B2。 按以下新条件处理 若把访问改为浏览次数，指标名称应怎样调整？ 给新指标命名，并说明为何不能直接当每人报名概率。 以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。 用第二种算法或总量核对，并给一条不可据此做出的因果判断。

Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — 20/100 gives 20%, 25/200 gives 12.5%. Use =C2/B2 for valid rows. Apply this change — What if you count page views instead? Rename the ratio and explain why it is not per-person probability. Let the new condition take priority. Justify one decision to retain and one to revisit. Reconcile by a second method or total and identify one unsupported causal claim.

**专业判断 · Why it matters**

一个人可以浏览多次。分母换成次数后，指标描述每次曝光对应的报名量，不能解释为个人概率。

A visitor can generate multiple views. The revised ratio measures signups per view and carries no individual probability.

[回目录 · Contents](#toc)

<a id="ko18-14"></a>

## o18.14　相对变化率 · Relative change

差额除以非零基期值

Difference divided by a nonzero baseline

![相对变化率 · Relative change · 相对变化率 · Relative change](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-14.png)

**初阶 · Start**

原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 多 5 人即增长 25%，报名率下降 7.5 个百分点，相对下降 37.5%。 按以下新条件处理 若周一报名率为零，哪一种相对变化不能算？

Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — Five more sign-ups means 25% growth. The rate fell 7.5 percentage points, a relative drop of 37.5%. Apply this change — What if Monday's rate were zero?

**中阶 · Compare**

原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 多 5 人即增长 25%，报名率下降 7.5 个百分点，相对下降 37.5%。 按以下新条件处理 若周一报名率为零，哪一种相对变化不能算？ 保留百分点变化，标出相对增幅不可用的原因。

Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — Five more sign-ups means 25% growth. The rate fell 7.5 percentage points, a relative drop of 37.5%. Apply this change — What if Monday's rate were zero? Keep point change and explain why relative growth is unavailable.

**高阶 · Review**

原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 多 5 人即增长 25%，报名率下降 7.5 个百分点，相对下降 37.5%。 按以下新条件处理 若周一报名率为零，哪一种相对变化不能算？ 保留百分点变化，标出相对增幅不可用的原因。 以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。 用第二种算法或总量核对，并给一条不可据此做出的因果判断。

Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — Five more sign-ups means 25% growth. The rate fell 7.5 percentage points, a relative drop of 37.5%. Apply this change — What if Monday's rate were zero? Keep point change and explain why relative growth is unavailable. Let the new condition take priority. Justify one decision to retain and one to revisit. Reconcile by a second method or total and identify one unsupported causal claim.

**专业判断 · Why it matters**

百分点只需两率相减，相对变化还得除以原率。原率为零时保留可算部分能避免伪造增幅。

A point difference uses subtraction. Relative change divides by the baseline. Report the defined comparison when that baseline is zero.

[回目录 · Contents](#toc)

<a id="ko18-15"></a>

## o18.15　简单平均 · Simple mean

各项相加后除以项数，每项权重相同

Sum divided by count with equal weights

![简单平均 · Simple mean · 简单平均 · Simple mean](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-15.png)

**初阶 · Start**

原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 两天比率均值为 16.25%，按人日合并为 45/300 即 15%。 按以下新条件处理 若两天访问人数一样，两个平均值还会不同吗？

Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — The daily average is 16.25%. Pooled visitor-days give 45/300 or 15%. Apply this change — What if both days had equal visitors?

**中阶 · Compare**

原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 两天比率均值为 16.25%，按人日合并为 45/300 即 15%。 按以下新条件处理 若两天访问人数一样，两个平均值还会不同吗？ 假设两天均有正且相等的访问量，说明跨日去重仍缺什么？

Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — The daily average is 16.25%. Pooled visitor-days give 45/300 or 15%. Apply this change — What if both days had equal visitors? Assume equal positive volumes and identify remaining cross-day linkage needs.

**高阶 · Review**

原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 两天比率均值为 16.25%，按人日合并为 45/300 即 15%。 按以下新条件处理 若两天访问人数一样，两个平均值还会不同吗？ 假设两天均有正且相等的访问量，说明跨日去重仍缺什么？ 以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。 用第二种算法或总量核对，并给一条不可据此做出的因果判断。

Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — The daily average is 16.25%. Pooled visitor-days give 45/300 or 15%. Apply this change — What if both days had equal visitors? Assume equal positive volumes and identify remaining cross-day linkage needs. Let the new condition take priority. Justify one decision to retain and one to revisit. Reconcile by a second method or total and identify one unsupported causal claim.

**专业判断 · Why it matters**

相等分母让每天的权重相同。两天是否有同一个人回来，仍取决于能否跨日识别。

Equal denominators give each day equal weight. Identifying repeat visitors still requires a cross-day key.

[回目录 · Contents](#toc)

<a id="ko18-16"></a>

## o18.16　时间趋势 · Time trend

跨多个观察时点呈现的方向性变化

A directional pattern across repeated observations

![时间趋势 · Time trend · 时间趋势 · Time trend](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-16.png)

**初阶 · Start**

原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 上图两根柱写 20 与 25 人，下图标 20% 与 12.5%。 按以下新条件处理 只有两个日期时，哪些长期趋势词不该用？

Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — Top bars show 20 and 25 sign-ups. Bottom labels show 20% and 12.5%. Apply this change — What claims can't two days establish?

**中阶 · Compare**

原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 上图两根柱写 20 与 25 人，下图标 20% 与 12.5%。 按以下新条件处理 只有两个日期时，哪些长期趋势词不该用？ 各写一条允许的描述和应撤回的趋势判断。

Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — Top bars show 20 and 25 sign-ups. Bottom labels show 20% and 12.5%. Apply this change — What claims can't two days establish? Give a defensible description and one trend claim to withdraw.

**高阶 · Review**

原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 上图两根柱写 20 与 25 人，下图标 20% 与 12.5%。 按以下新条件处理 只有两个日期时，哪些长期趋势词不该用？ 各写一条允许的描述和应撤回的趋势判断。 以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。 用第二种算法或总量核对，并给一条不可据此做出的因果判断。

Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — Top bars show 20 and 25 sign-ups. Bottom labels show 20% and 12.5%. Apply this change — What claims can't two days establish? Give a defensible description and one trend claim to withdraw. Let the new condition take priority. Justify one decision to retain and one to revisit. Reconcile by a second method or total and identify one unsupported causal claim.

**专业判断 · Why it matters**

两个日期只能观察一次变化。缺少重复周期时，短期波动与长期走势无法分开。

Two dates give one change. Without repeated periods, a temporary fluctuation cannot be separated from a trend.

[回目录 · Contents](#toc)

<a id="ko18-17"></a>

## o18.17　分层分析 · Stratified analysis

按渠道等维度分组后比较组内结果

Compare outcomes within groups such as channels

![分层分析 · Stratified analysis · 分层分析 · Stratified analysis](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-17.png)

**初阶 · Start**

原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 若各渠道比例不变而较低渠道流量占比增加，总率仍可能下降。 按以下新条件处理 若每个渠道的比例也都下降，接着检查什么共同变化？

Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — Overall conversion can fall if a low-converting channel grows even with every channel rate unchanged. Apply this change — What if all channels declined too?

**中阶 · Compare**

原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 若各渠道比例不变而较低渠道流量占比增加，总率仍可能下降。 按以下新条件处理 若每个渠道的比例也都下降，接着检查什么共同变化？ 按统计变更、共同页面与受众变化列出可区分的验证。

Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — Overall conversion can fall if a low-converting channel grows even with every channel rate unchanged. Apply this change — What if all channels declined too? Distinguish instrumentation, shared page and audience changes with checks.

**高阶 · Review**

原任务 模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、 报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。 参考片段 若各渠道比例不变而较低渠道流量占比增加，总率仍可能下降。 按以下新条件处理 若每个渠道的比例也都下降，接着检查什么共同变化？ 按统计变更、共同页面与受众变化列出可区分的验证。 以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。 用第二种算法或总量核对，并给一条不可据此做出的因果判断。

Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups. Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that day's visitors. No cross-day IDs. Reference — Overall conversion can fall if a low-converting channel grows even with every channel rate unchanged. Apply this change — What if all channels declined too? Distinguish instrumentation, shared page and audience changes with checks. Let the new condition take priority. Justify one decision to retain and one to revisit. Reconcile by a second method or total and identify one unsupported causal claim.

**专业判断 · Why it matters**

各渠道内部也下降时，只靠渠道占比变动解释不全。共同页面和统计规则值得先排查。

When rates fall within channels, a changing channel mix alone is insufficient. Check shared pages and tracking definitions.

[回目录 · Contents](#toc)

<a id="ko18-18"></a>

## o18.18　账面结存 · Book inventory

期初加流入减流出所得的记录余额

Opening balance plus inflows less outflows

![账面结存 · Book inventory · 账面结存 · Book inventory](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-18.png)

**初阶 · Start**

库存对账。期初50件，入库20，售出12，盘点55。 推算应有数量。

Inventory reconciliation. Opening 50 units, received 20, sold 12, counted 55. Compute expected stock.

**中阶 · Compare**

库存对账。期初50件，入库20，售出12，盘点55。 推算应有数量。写每类变动的符号和单位。

Inventory reconciliation. Opening 50 units, received 20, sold 12, counted 55. Compute expected stock. Specify signs and units for each flow.

**高阶 · Review**

库存对账。期初50件，入库20，售出12，盘点55。 推算应有数量。写每类变动的符号和单位。 保留原始记录，只列核对顺序。 假设找到一张未入账的领用单，说明还要核对哪些字段才能解释差额。

Inventory reconciliation. Opening 50 units, received 20, sold 12, counted 55. Compute expected stock. Specify signs and units for each flow. Preserve originals and give audit order. If an unposted withdrawal is found, list the checks required before attributing the difference.

**专业判断 · Why it matters**

流入流出方向决定结存。直接覆盖会抹去差额证据。

Flow direction determines balance. Overwriting destroys discrepancy evidence.

[回目录 · Contents](#toc)

<a id="ko18-19"></a>

## o18.19　盘点差异 · Inventory variance

此处按实盘数量减账面数量计算

Here, physical count minus book quantity

![盘点差异 · Inventory variance · 盘点差异 · Inventory variance](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-19.png)

**初阶 · Start**

库存对账。期初50件，入库20，售出12，盘点55。 列出差额方向。

Inventory reconciliation. Opening 50 units, received 20, sold 12, counted 55. Identify variance direction.

**中阶 · Compare**

库存对账。期初50件，入库20，售出12，盘点55。 列出差额方向。固定实盘减账面，区分盘亏和原因。

Inventory reconciliation. Opening 50 units, received 20, sold 12, counted 55. Identify variance direction. Use count minus book. Separate shortage from cause.

**高阶 · Review**

库存对账。期初50件，入库20，售出12，盘点55。 列出差额方向。固定实盘减账面，区分盘亏和原因。 保留原始记录，只列核对顺序。 假设找到一张未入账的领用单，说明还要核对哪些字段才能解释差额。

Inventory reconciliation. Opening 50 units, received 20, sold 12, counted 55. Identify variance direction. Use count minus book. Separate shortage from cause. Preserve originals and give audit order. If an unposted withdrawal is found, list the checks required before attributing the difference.

**专业判断 · Why it matters**

负差不等于遗失。直接覆盖会抹去差额证据。

A short count need not mean loss. Overwriting destroys discrepancy evidence.

[回目录 · Contents](#toc)

<a id="ko18-20"></a>

## o18.20　截止测试 · Cutoff testing

核对临近截止时刻的业务是否计入正确期间

Check whether transactions near a boundary enter the proper period

![截止测试 · Cutoff testing · 截止测试 · Cutoff testing](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-20.png)

**初阶 · Start**

库存对账。期初50件，入库20，售出12，盘点55。 排查在途记录。

Inventory reconciliation. Opening 50 units, received 20, sold 12, counted 55. Check timing differences.

**中阶 · Compare**

库存对账。期初50件，入库20，售出12，盘点55。 排查在途记录。先对齐盘点与系统截止点，再列跨时点单据。

Inventory reconciliation. Opening 50 units, received 20, sold 12, counted 55. Check timing differences. Align physical and ledger cutoff before listing intervening records.

**高阶 · Review**

库存对账。期初50件，入库20，售出12，盘点55。 排查在途记录。先对齐盘点与系统截止点，再列跨时点单据。 保留原始记录，只列核对顺序。 假设找到一张未入账的领用单，说明还要核对哪些字段才能解释差额。

Inventory reconciliation. Opening 50 units, received 20, sold 12, counted 55. Check timing differences. Align physical and ledger cutoff before listing intervening records. Preserve originals and give audit order. If an unposted withdrawal is found, list the checks required before attributing the difference.

**专业判断 · Why it matters**

同一笔业务可能只进入一个截面。直接覆盖会抹去差额证据。

One transaction can cross a cutoff. Overwriting destroys discrepancy evidence.

[回目录 · Contents](#toc)

<a id="ko18-21"></a>

## o18.21　统计粒度 · Granularity

每条记录所代表的最小观察单位

The observation level represented by each row

![统计粒度 · Granularity · 统计粒度 · Granularity](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-21.png)

**初阶 · Start**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。说明每格代表什么。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Define one cell.

**中阶 · Compare**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。说明每格代表什么。 区分作答次数和答题人数。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Define one cell. Distinguish attempts from people.

**高阶 · Review**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。说明每格代表什么。 区分作答次数和答题人数。列出四格和两组合计，重算正确率， 解释题型比例怎样影响结论，别推断个人能力。以「统计粒度」为重点， 解释一处判断及其依据。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Define one cell. Distinguish attempts from people. Show four cells and both group totals, recompute accuracy and explain the task mix without inferring individual ability. Explain one decision about Granularity and the evidence behind it.

**专业判断 · Why it matters**

同一人可多次作答。

One person can submit multiple attempts.

[回目录 · Contents](#toc)

<a id="ko18-22"></a>

## o18.22　唯一键 · Unique key

能唯一区分记录的字段或字段组合

A field or combination identifying a record uniquely

![唯一键 · Unique key · 唯一键 · Unique key](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-22.png)

**初阶 · Start**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。选择汇总表的键。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Choose a summary key.

**中阶 · Compare**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。选择汇总表的键。 验证组别与难度组合能否唯一标记四行。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Choose a summary key. Test whether group and difficulty together distinguish all four rows.

**高阶 · Review**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。选择汇总表的键。 验证组别与难度组合能否唯一标记四行。列出四格和两组合计，重算正确率， 解释题型比例怎样影响结论，别推断个人能力。以「唯一键」为重点， 解释一处判断及其依据。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Choose a summary key. Test whether group and difficulty together distinguish all four rows. Show four cells and both group totals, recompute accuracy and explain the task mix without inferring individual ability. Explain one decision about Unique key and the evidence behind it.

**专业判断 · Why it matters**

只按组别会混在一起计算不同难度。

Group alone merges difficulty levels.

[回目录 · Contents](#toc)

<a id="ko18-23"></a>

## o18.23　独立访客 · Unique visitors · UV

指定时段按同一身份规则去重的访客

Visitors deduplicated within a period by one identity rule

![独立访客 · Unique visitors · UV · 独立访客 · Unique visitors · UV](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-23.png)

**初阶 · Start**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。判断能否算独立访客。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Assess unique visitor availability.

**中阶 · Compare**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。判断能否算独立访客。 列出按人去重还缺的标识和时间范围。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Assess unique visitor availability. Specify missing identity and period information for deduplication.

**高阶 · Review**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。判断能否算独立访客。 列出按人去重还缺的标识和时间范围。列出四格和两组合计，重算正确率， 解释题型比例怎样影响结论，别推断个人能力。以「独立访客」为重点， 解释一处判断及其依据。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Assess unique visitor availability. Specify missing identity and period information for deduplication. Show four cells and both group totals, recompute accuracy and explain the task mix without inferring individual ability. Explain one decision about Unique visitors · UV and the evidence behind it.

**专业判断 · Why it matters**

汇总次数无法还原不同身份数。

Aggregates cannot recover distinct identities.

[回目录 · Contents](#toc)

<a id="ko18-24"></a>

## o18.24　基数效应 · Base effect

基期大小使相同增量对应不同相对变化

Equal changes produce different rates on different bases

![基数效应 · Base effect · 基数效应 · Base effect](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-24.png)

**初阶 · Start**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。比较多答对一题的影响。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Compare one more correct answer.

**中阶 · Compare**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。比较多答对一题的影响。总题数固定， 分别把9和30加一，算百分点变化。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Compare one more correct answer. Hold totals fixed and increment 9 and 30 separately in percentage points.

**高阶 · Review**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。比较多答对一题的影响。总题数固定， 分别把9和30加一，算百分点变化。列出四格和两组合计，重算正确率， 解释题型比例怎样影响结论，别推断个人能力。以「基数效应」为重点， 解释一处判断及其依据。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Compare one more correct answer. Hold totals fixed and increment 9 and 30 separately in percentage points. Show four cells and both group totals, recompute accuracy and explain the task mix without inferring individual ability. Explain one decision about Base effect and the evidence behind it.

**专业判断 · Why it matters**

同样多答对一次在小分母上更显眼。

One correction has more impact on a small base.

[回目录 · Contents](#toc)

<a id="ko18-25"></a>

## o18.25　加权平均 · Weighted average

按各自权重合并数值并除以权重总和

Sum weighted values and divide by total weight

![加权平均 · Weighted average · 加权平均 · Weighted average](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-25.png)

**初阶 · Start**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。算两组总体正确率。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Compute overall group rates.

**中阶 · Compare**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。算两组总体正确率。 用各难度作答数为权重，与直接相加分子分母核对。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Compute overall group rates. Weight by attempts and verify against pooled counts.

**高阶 · Review**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。算两组总体正确率。 用各难度作答数为权重，与直接相加分子分母核对。列出四格和两组合计， 重算正确率，解释题型比例怎样影响结论，别推断个人能力。以「加权平均」为重点， 解释一处判断及其依据。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Compute overall group rates. Weight by attempts and verify against pooled counts. Show four cells and both group totals, recompute accuracy and explain the task mix without inferring individual ability. Explain one decision about Weighted average and the evidence behind it.

**专业判断 · Why it matters**

简单平均会假设两种难度占比相同。

A simple mean gives both difficulties equal influence.

[回目录 · Contents](#toc)

<a id="ko18-26"></a>

## o18.26　双轴图 · Dual-axis chart

同一图上使用两套尺度，视觉相关需谨慎解释

Two scales share a chart and may suggest misleading associations

![双轴图 · Dual-axis chart · 双轴图 · Dual-axis chart](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-26.png)

**初阶 · Start**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。草拟次数和正确率图。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Sketch attempts and accuracy.

**中阶 · Compare**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。草拟次数和正确率图。 比较双轴与上下两图，标出尺度造成的假关联。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Sketch attempts and accuracy. Compare dual axes with aligned panels and flag misleading alignment.

**高阶 · Review**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。草拟次数和正确率图。 比较双轴与上下两图，标出尺度造成的假关联。列出四格和两组合计，重算正确率， 解释题型比例怎样影响结论，别推断个人能力。以「双轴图」为重点， 解释一处判断及其依据。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Sketch attempts and accuracy. Compare dual axes with aligned panels and flag misleading alignment. Show four cells and both group totals, recompute accuracy and explain the task mix without inferring individual ability. Explain one decision about Dual-axis chart and the evidence behind it.

**专业判断 · Why it matters**

两套刻度可人为制造同步变化的印象。

Independent scales can create apparent co-movement.

[回目录 · Contents](#toc)

<a id="ko18-27"></a>

## o18.27　辛普森悖论 · Simpson’s paradox

分组内关系在合并后可能反转

An association within groups can reverse after aggregation

![辛普森悖论 · Simpson’s paradox · 辛普森悖论 · Simpson’s paradox](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-27.png)

**初阶 · Start**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。比较分层和总体排名。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Compare subgroup and overall ranks.

**中阶 · Compare**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。比较分层和总体排名。先分难度比， 再比较39/110和82/110。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Compare subgroup and overall ranks. Compare by difficulty before comparing 39/110 with 82/110.

**高阶 · Review**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。比较分层和总体排名。先分难度比， 再比较39/110和82/110。列出四格和两组合计，重算正确率， 解释题型比例怎样影响结论，别推断个人能力。以「辛普森悖论」为重点， 解释一处判断及其依据。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Compare subgroup and overall ranks. Compare by difficulty before comparing 39/110 with 82/110. Show four cells and both group totals, recompute accuracy and explain the task mix without inferring individual ability. Explain one decision about Simpson’s paradox and the evidence behind it.

**专业判断 · Why it matters**

A在两层都更高，但难题权重更大拉低了总率。

A leads in both strata yet a heavier hard-task mix pulls its overall rate down.

[回目录 · Contents](#toc)

<a id="ko18-28"></a>

## o18.28　直接标准化 · Direct standardization

把各组分层率套到同一套权重下比较

Applying each group’s stratum rates to common weights

![直接标准化 · Direct standardization · 直接标准化 · Direct standardization](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-28.png)

**初阶 · Start**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。用相同比例重算。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Recompute at a common mix.

**中阶 · Compare**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。用相同比例重算。两类题各占一半， 比较标准化结果和实际结果。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Recompute at a common mix. Use half easy and half hard and compare with observed rates.

**高阶 · Review**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。用相同比例重算。两类题各占一半， 比较标准化结果和实际结果。列出四格和两组合计，重算正确率， 解释题型比例怎样影响结论，别推断个人能力。以「直接标准化」为重点， 解释一处判断及其依据。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Recompute at a common mix. Use half easy and half hard and compare with observed rates. Show four cells and both group totals, recompute accuracy and explain the task mix without inferring individual ability. Explain one decision about Direct standardization and the evidence behind it.

**专业判断 · Why it matters**

共同权重能隔离构成差异的影响。

Shared weights remove the effect of differing mixes in the comparison.

[回目录 · Contents](#toc)

<a id="ko18-29"></a>

## o18.29　列联表 · Contingency table

按多个分类交叉统计频数的表

A table of counts cross-classified by categories

![列联表 · Contingency table · 列联表 · Contingency table](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-29.png)

**初阶 · Start**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。列出对错次数表。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Tabulate correct and incorrect counts.

**中阶 · Compare**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。列出对错次数表。 按难度各建组别乘结果表，补算答错数。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Tabulate correct and incorrect counts. Build a group-by-outcome table per difficulty and derive misses.

**高阶 · Review**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。列出对错次数表。 按难度各建组别乘结果表，补算答错数。列出四格和两组合计，重算正确率， 解释题型比例怎样影响结论，别推断个人能力。以「列联表」为重点， 解释一处判断及其依据。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Tabulate correct and incorrect counts. Build a group-by-outcome table per difficulty and derive misses. Show four cells and both group totals, recompute accuracy and explain the task mix without inferring individual ability. Explain one decision about Contingency table and the evidence behind it.

**专业判断 · Why it matters**

列齐两类结果可以反查分母。

Both outcomes allow denominator checks.

[回目录 · Contents](#toc)

<a id="ko18-30"></a>

## o18.30　边际合计 · Marginal total

沿某个维度汇总其他类别得到的合计

A total across the categories of another dimension

![边际合计 · Marginal total · 边际合计 · Marginal total](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-30.png)

**初阶 · Start**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。计算行列合计。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Calculate marginal totals.

**中阶 · Compare**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。计算行列合计。 分别按组别和难度合计作答数，两路对总数。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Calculate marginal totals. Sum attempts separately by group and difficulty and reconcile.

**高阶 · Review**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。计算行列合计。 分别按组别和难度合计作答数，两路对总数。列出四格和两组合计，重算正确率， 解释题型比例怎样影响结论，别推断个人能力。以「边际合计」为重点， 解释一处判断及其依据。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Calculate marginal totals. Sum attempts separately by group and difficulty and reconcile. Show four cells and both group totals, recompute accuracy and explain the task mix without inferring individual ability. Explain one decision about Marginal total and the evidence behind it.

**专业判断 · Why it matters**

不同路径合计应回到同一批观察。

Both paths should recover the same observations.

[回目录 · Contents](#toc)

<a id="ko18-31"></a>

## o18.31　透视表 · Pivot table

按指定字段重排并汇总数据的表

A table regrouping and aggregating data by chosen fields

![透视表 · Pivot table · 透视表 · Pivot table](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-31.png)

**初阶 · Start**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。写透视表配置。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Specify a pivot layout.

**中阶 · Compare**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。写透视表配置。组别放行、难度放列， 答对和作答分别求和后相除。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Specify a pivot layout. Put groups in rows and difficulty in columns and divide summed counts.

**高阶 · Review**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。写透视表配置。组别放行、难度放列， 答对和作答分别求和后相除。列出四格和两组合计，重算正确率， 解释题型比例怎样影响结论，别推断个人能力。以「透视表」为重点， 解释一处判断及其依据。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Specify a pivot layout. Put groups in rows and difficulty in columns and divide summed counts. Show four cells and both group totals, recompute accuracy and explain the task mix without inferring individual ability. Explain one decision about Pivot table and the evidence behind it.

**专业判断 · Why it matters**

直接平均明细比例会扭曲小组权重。

Averaging row rates can distort subgroup weights.

[回目录 · Contents](#toc)

<a id="ko18-32"></a>

## o18.32　长表 · Long format

把同类的不同观测放在多行中的结构

A layout storing related observations in separate rows

![长表 · Long format · 长表 · Long format](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-32.png)

**初阶 · Start**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。改写成长表。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Convert to long form.

**中阶 · Compare**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。改写成长表。用组别、难度、答对、 作答四列，一种组合一行。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Convert to long form. Use group, difficulty, correct and attempts with one row per pair.

**高阶 · Review**

模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100， B组简单题80/100、难题2/10。改写成长表。用组别、难度、答对、 作答四列，一种组合一行。列出四格和两组合计，重算正确率， 解释题型比例怎样影响结论，别推断个人能力。以「长表」为重点， 解释一处判断及其依据。

Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy 80/100, hard 2/10. Convert to long form. Use group, difficulty, correct and attempts with one row per pair. Show four cells and both group totals, recompute accuracy and explain the task mix without inferring individual ability. Explain one decision about Long format and the evidence behind it.

**专业判断 · Why it matters**

增加新难度时只需添行，计算逻辑可复用。

New difficulty levels can use the same calculation on added rows.

[回目录 · Contents](#toc)

<a id="ko18-33"></a>

## o18.33　求和 · SUM

合计数值

Sum numeric values

![求和 · SUM · 求和 · SUM](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-33.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 SUM（求和）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of SUM with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 SUM 完成任务。求B合计，标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use SUM. Total B. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 SUM 完成任务。求B合计。用英文函数名给公式和手算核对， 把B6改为空白再解释差别。说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use SUM. Total B. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

合计应为20，可据此排查范围是否漏掉最后一格。

A total of 20 helps catch a range that omitted the last cell.

[回目录 · Contents](#toc)

<a id="ko18-34"></a>

## o18.34　均值 · AVERAGE

数值之和除数值个数

Mean of numeric cells

![均值 · AVERAGE · 均值 · AVERAGE](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-34.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 AVERAGE（均值）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of AVERAGE with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 AVERAGE 完成任务。求B均值，标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use AVERAGE. Average B. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 AVERAGE 完成任务。求B均值。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use AVERAGE. Average B. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

空白和零分母不同。

Blanks and zeros affect counts differently.

[回目录 · Contents](#toc)

<a id="ko18-35"></a>

## o18.35　计数 · COUNT

统计数值单元格

Count numeric cells

![计数 · COUNT · 计数 · COUNT](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-35.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 COUNT（计数）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of COUNT with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 COUNT 完成任务。数C列数字，标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use COUNT. Count numeric C entries. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 COUNT 完成任务。数C列数字。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use COUNT. Count numeric C entries. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

零也计数。

Zeros count.

[回目录 · Contents](#toc)

<a id="ko18-36"></a>

## o18.36　非空计数 · COUNTA

统计不为空的值

Count nonempty values

![非空计数 · COUNTA · 非空计数 · COUNTA](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-36.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 COUNTA（非空计数）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of COUNTA with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 COUNTA 完成任务。比较B列清空前后， 标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use COUNTA. Compare B before clearing. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 COUNTA 完成任务。比较B列清空前后。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use COUNTA. Compare B before clearing. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

空串公式也会计入。

Empty-string formulas count.

[回目录 · Contents](#toc)

<a id="ko18-37"></a>

## o18.37　空白计数 · COUNTBLANK

计空格子及空串结果

Count blanks and empty-string results

![空白计数 · COUNTBLANK · 空白计数 · COUNTBLANK](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-37.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 COUNTBLANK（空白计数）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of COUNTBLANK with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 COUNTBLANK 完成任务。查B缺口， 标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use COUNTBLANK. Check B gaps. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 COUNTBLANK 完成任务。查B缺口。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use COUNTBLANK. Check B gaps. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

区别零和缺失。

Distinguishes zero from missing.

[回目录 · Contents](#toc)

<a id="ko18-38"></a>

## o18.38　最大值 · MAX

最大数字

Largest value

![最大值 · MAX · 最大值 · MAX](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-38.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 MAX（最大值）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of MAX with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 MAX 完成任务。找B峰值，标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use MAX. Find peak B. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 MAX 完成任务。找B峰值。用英文函数名给公式和手算核对， 把B6改为空白再解释差别。说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use MAX. Find peak B. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

检视极端值。

Identifies extremes.

[回目录 · Contents](#toc)

<a id="ko18-39"></a>

## o18.39　最小值 · MIN

最小数字

Smallest value

![最小值 · MIN · 最小值 · MIN](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-39.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 MIN（最小值）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of MIN with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 MIN 完成任务。找C最低，标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use MIN. Find minimum C. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 MIN 完成任务。找C最低。用英文函数名给公式和手算核对， 把B6改为空白再解释差别。说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use MIN. Find minimum C. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

零是有效记录。

Zero is valid.

[回目录 · Contents](#toc)

<a id="ko18-40"></a>

## o18.40　第K大值 · LARGE

按降序取指定位置

Kth largest value

![第K大值 · LARGE · 第K大值 · LARGE](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-40.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 LARGE（第K大值）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of LARGE with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 LARGE 完成任务。求B第二大，标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use LARGE. Find second-largest B. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 LARGE 完成任务。求B第二大。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use LARGE. Find second-largest B. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

保留并列项。

Ties occupy positions.

[回目录 · Contents](#toc)

<a id="ko18-41"></a>

## o18.41　第K小值 · SMALL

按升序取指定位置

Kth smallest value

![第K小值 · SMALL · 第K小值 · SMALL](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-41.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 SMALL（第K小值）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of SMALL with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 SMALL 完成任务。求B第三小，标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use SMALL. Find third-smallest B. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 SMALL 完成任务。求B第三小。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use SMALL. Find third-smallest B. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

重复值不去重。

Duplicates retain ranks.

[回目录 · Contents](#toc)

<a id="ko18-42"></a>

## o18.42　中位数函数 · MEDIAN

返回中间值

Compute middle value

![中位数函数 · MEDIAN · 中位数函数 · MEDIAN](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-42.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 MEDIAN（中位数函数）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of MEDIAN with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 MEDIAN 完成任务。求B中心，标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use MEDIAN. Find middle B. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 MEDIAN 完成任务。求B中心。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use MEDIAN. Find middle B. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

对极端值较稳健。

Less sensitive to extremes.

[回目录 · Contents](#toc)

<a id="ko18-43"></a>

## o18.43　单众数 · MODE.SNGL

返回一个最常见数

Return one mode

![单众数 · MODE.SNGL · 单众数 · MODE.SNGL](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-43.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 MODE.SNGL（单众数）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of MODE.SNGL with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 MODE.SNGL 完成任务。找B众数， 标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use MODE.SNGL. Find B mode. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 MODE.SNGL 完成任务。找B众数。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use MODE.SNGL. Find B mode. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

本例3重复。

Three recurs here.

[回目录 · Contents](#toc)

<a id="ko18-44"></a>

## o18.44　样本标准差 · STDEV.S

用样本估计离散程度

Sample spread estimate

![样本标准差 · STDEV.S · 样本标准差 · STDEV.S](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-44.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 STDEV.S（样本标准差）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of STDEV.S with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 STDEV.S 完成任务。按样本算B，标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use STDEV.S. Treat B as sample. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 STDEV.S 完成任务。按样本算B。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use STDEV.S. Treat B as sample. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

方差分母减一。

Variance uses n minus one.

[回目录 · Contents](#toc)

<a id="ko18-45"></a>

## o18.45　总体标准差 · STDEV.P

完整总体的离散尺度

Population spread

![总体标准差 · STDEV.P · 总体标准差 · STDEV.P](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-45.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 STDEV.P（总体标准差）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of STDEV.P with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 STDEV.P 完成任务。把B看作全部， 标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use STDEV.P. Treat B as population. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 STDEV.P 完成任务。把B看作全部。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use STDEV.P. Treat B as population. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

方差除总体数。

Variance uses population size.

[回目录 · Contents](#toc)

<a id="ko18-46"></a>

## o18.46　包含端点的分位数 · PERCENTILE.INC

允许0与1的分位算法

Percentile including endpoints

![包含端点的分位数 · PERCENTILE.INC · 包含端点的分位数 · PERCENTILE.INC](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-46.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。 用这些单元格举例说明 PERCENTILE.INC（包含端点的分位数）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of PERCENTILE.INC with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 PERCENTILE.INC 完成任务。求B的75%分位， 标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use PERCENTILE.INC. Find 75th percentile of B. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 PERCENTILE.INC 完成任务。求B的75%分位。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use PERCENTILE.INC. Find 75th percentile of B. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

算法影响插值。

Convention affects interpolation.

[回目录 · Contents](#toc)

<a id="ko18-47"></a>

## o18.47　包含端点的四分位数 · QUARTILE.INC

按含端点规则分四份

Quartiles including endpoints

![包含端点的四分位数 · QUARTILE.INC · 包含端点的四分位数 · QUARTILE.INC](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-47.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。 用这些单元格举例说明 QUARTILE.INC（包含端点的四分位数）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of QUARTILE.INC with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 QUARTILE.INC 完成任务。取B第一四分位， 标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use QUARTILE.INC. Find lower B quartile. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 QUARTILE.INC 完成任务。取B第一四分位。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use QUARTILE.INC. Find lower B quartile. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

方便复算箱体。

Supports box checks.

[回目录 · Contents](#toc)

<a id="ko18-48"></a>

## o18.48　并列排名 · RANK.EQ

相同值取相同名次

Equal rank for ties

![并列排名 · RANK.EQ · 并列排名 · RANK.EQ](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-48.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 RANK.EQ（并列排名）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of RANK.EQ with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 RANK.EQ 完成任务。按降序排B3， 标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use RANK.EQ. Rank B3 descending. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 RANK.EQ 完成任务。按降序排B3。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use RANK.EQ. Rank B3 descending. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

下个名次可能跳号。

Subsequent ranks can skip.

[回目录 · Contents](#toc)

<a id="ko18-49"></a>

## o18.49　乘积求和 · SUMPRODUCT

对应相乘再求和

Sum paired products

![乘积求和 · SUMPRODUCT · 乘积求和 · SUMPRODUCT](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-49.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 SUMPRODUCT（乘积求和）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of SUMPRODUCT with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 SUMPRODUCT 完成任务。算B乘C总和， 标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use SUMPRODUCT. Total B times C. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 SUMPRODUCT 完成任务。算B乘C总和。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use SUMPRODUCT. Total B times C. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

权重必须逐行对应。

Weights must align.

[回目录 · Contents](#toc)

<a id="ko18-50"></a>

## o18.50　条件计数 · COUNTIF

按一项条件数格子

Count matches to one test

![条件计数 · COUNTIF · 条件计数 · COUNTIF](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-50.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 COUNTIF（条件计数）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of COUNTIF with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 COUNTIF 完成任务。数B大于3，标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use COUNTIF. Count B above three. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 COUNTIF 完成任务。数B大于3。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use COUNTIF. Count B above three. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

严格大于排除3。

Strict comparison excludes three.

[回目录 · Contents](#toc)

<a id="ko18-51"></a>

## o18.51　多条件计数 · COUNTIFS

同时满足条件的行数

Count rows meeting all tests

![多条件计数 · COUNTIFS · 多条件计数 · COUNTIFS](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-51.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 COUNTIFS（多条件计数）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of COUNTIFS with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 COUNTIFS 完成任务。数B至少3且C大于0， 标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use COUNTIFS. Count B at least three with positive C. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 COUNTIFS 完成任务。数B至少3且C大于0。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use COUNTIFS. Count B at least three with positive C. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

条件按同行相交。

Criteria intersect by row.

[回目录 · Contents](#toc)

<a id="ko18-52"></a>

## o18.52　条件求和 · SUMIF

合计符合条件的行

Sum rows passing one test

![条件求和 · SUMIF · 条件求和 · SUMIF](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-52.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 SUMIF（条件求和）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of SUMIF with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 SUMIF 完成任务。合计C为1的B，标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use SUMIF. Sum B where C equals one. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 SUMIF 完成任务。合计C为1的B。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use SUMIF. Sum B where C equals one. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

筛选列和合计列有别。

Filter and sum columns differ.

[回目录 · Contents](#toc)

<a id="ko18-53"></a>

## o18.53　多条件求和 · SUMIFS

按多项条件合计

Conditional sum across tests

![多条件求和 · SUMIFS · 多条件求和 · SUMIFS](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-53.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 SUMIFS（多条件求和）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of SUMIFS with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 SUMIFS 完成任务。合计C正且B不小于3的B， 标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use SUMIFS. Sum B for positive C and B at least three. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 SUMIFS 完成任务。合计C正且B不小于3的B。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use SUMIFS. Sum B for positive C and B at least three. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

先写合计范围。

Sum range comes first.

[回目录 · Contents](#toc)

<a id="ko18-54"></a>

## o18.54　条件平均 · AVERAGEIF

匹配项的均值

Mean of matching rows

![条件平均 · AVERAGEIF · 条件平均 · AVERAGEIF](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-54.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 AVERAGEIF（条件平均）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of AVERAGEIF with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 AVERAGEIF 完成任务。求C为1的B均值， 标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use AVERAGEIF. Average B where C equals one. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 AVERAGEIF 完成任务。求C为1的B均值。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use AVERAGEIF. Average B where C equals one. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

分母仅匹配数字。

Only matching numbers count.

[回目录 · Contents](#toc)

<a id="ko18-55"></a>

## o18.55　多条件平均 · AVERAGEIFS

按多条件求均值

Mean across multiple tests

![多条件平均 · AVERAGEIFS · 多条件平均 · AVERAGEIFS](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-55.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 AVERAGEIFS（多条件平均）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of AVERAGEIFS with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 AVERAGEIFS 完成任务。求C为1且B大于2的B均值， 标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use AVERAGEIFS. Average B for C one and B above two. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 AVERAGEIFS 完成任务。求C为1且B大于2的B均值。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use AVERAGEIFS. Average B for C one and B above two. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

无匹配要提示。

No matches require handling.

[回目录 · Contents](#toc)

<a id="ko18-56"></a>

## o18.56　条件最大值 · MAXIFS

匹配项最大数字

Maximum across matching rows

![条件最大值 · MAXIFS · 条件最大值 · MAXIFS](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-56.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 MAXIFS（条件最大值）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of MAXIFS with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 MAXIFS 完成任务。求C为1的最大B， 标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use MAXIFS. Find peak B for C one. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 MAXIFS 完成任务。求C为1的最大B。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use MAXIFS. Find peak B for C one. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

先核实匹配数。

Check match count first.

[回目录 · Contents](#toc)

<a id="ko18-57"></a>

## o18.57　条件最小值 · MINIFS

匹配项最小数字

Minimum across matching rows

![条件最小值 · MINIFS · 条件最小值 · MINIFS](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-57.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 MINIFS（条件最小值）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of MINIFS with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 MINIFS 完成任务。求C为1的最小B， 标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use MINIFS. Find lowest B for C one. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 MINIFS 完成任务。求C为1的最小B。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use MINIFS. Find lowest B for C one. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

无匹配的零易误读。

Zero can mask no matches.

[回目录 · Contents](#toc)

<a id="ko18-58"></a>

## o18.58　分类汇总 · SUBTOTAL

按指定算法汇总可见记录

Summarize filtered records

![分类汇总 · SUBTOTAL · 分类汇总 · SUBTOTAL](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-58.png)

**初阶 · Start**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用这些单元格举例说明 SUBTOTAL（分类汇总）怎么用。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Show a simple use of SUBTOTAL with the cells above.

**中阶 · Compare**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 SUBTOTAL 完成任务。筛C为1后用109求和B， 标出引用范围和预期结果。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use SUBTOTAL. Filter C to one and total B using 109. Show the cell references and expected result.

**高阶 · Review**

Excel示例B2至B6依次为2、3、3、4、8，C2至C6为1、2、1、 1、0。用 SUBTOTAL 完成任务。筛C为1后用109求和B。 用英文函数名给公式和手算核对，把B6改为空白再解释差别。 说明一个容易误判结果的条件和修正理由。

Excel sample B2:B6 contains 2,3,3,4,8 and C2:C6 contains 1,2,1,1,0. Use SUBTOTAL. Filter C to one and total B using 109. Show formula with English names and a manual check. Clear B6 and explain the change. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

忽略筛除和手动隐藏行。

Excludes filtered and manually hidden rows.

[回目录 · Contents](#toc)

<a id="ko18-59"></a>

## o18.59　横向或纵向查找 · XLOOKUP

按匹配位置返回值

Return values at a match

![横向或纵向查找 · XLOOKUP · 横向或纵向查找 · XLOOKUP](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-59.png)

**初阶 · Start**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用这些单元格举例说明 XLOOKUP（横向或纵向查找）怎么用。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Show a simple use of XLOOKUP with the cells above.

**中阶 · Compare**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 XLOOKUP 完成任务。比较首末K2，标出引用范围和预期结果。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use XLOOKUP. Compare first and last K2. Show the cell references and expected result.

**高阶 · Review**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 XLOOKUP 完成任务。比较首末K2。给公式、 预期行和缺少K3时的处理，说明版本要求。 说明一个容易误判结果的条件和修正理由。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use XLOOKUP. Compare first and last K2. Show formulas, expected rows and missing K3 behavior. Note version needs. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

重复键改变返回值。

Repeated keys change results.

[回目录 · Contents](#toc)

<a id="ko18-60"></a>

## o18.60　纵向查找 · VLOOKUP

查首列后按列号返回

Search first column and return by index

![纵向查找 · VLOOKUP · 纵向查找 · VLOOKUP](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-60.png)

**初阶 · Start**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用这些单元格举例说明 VLOOKUP（纵向查找）怎么用。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Show a simple use of VLOOKUP with the cells above.

**中阶 · Compare**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 VLOOKUP 完成任务。精确查K2，标出引用范围和预期结果。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use VLOOKUP. Match K2 exactly. Show the cell references and expected result.

**高阶 · Review**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 VLOOKUP 完成任务。精确查K2。给公式、 预期行和缺少K3时的处理，说明版本要求。 说明一个容易误判结果的条件和修正理由。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use VLOOKUP. Match K2 exactly. Show formulas, expected rows and missing K3 behavior. Note version needs. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

省略模式可能近似。

Omission can allow approximation.

[回目录 · Contents](#toc)

<a id="ko18-61"></a>

## o18.61　索引取值 · INDEX

按行列位置取值

Retrieve by position

![索引取值 · INDEX · 索引取值 · INDEX](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-61.png)

**初阶 · Start**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用这些单元格举例说明 INDEX（索引取值）怎么用。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Show a simple use of INDEX with the cells above.

**中阶 · Compare**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 INDEX 完成任务。取范围第三行第二列，标出引用范围和预期结果。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use INDEX. Get range row three column two. Show the cell references and expected result.

**高阶 · Review**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 INDEX 完成任务。取范围第三行第二列。给公式、 预期行和缺少K3时的处理，说明版本要求。 说明一个容易误判结果的条件和修正理由。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use INDEX. Get range row three column two. Show formulas, expected rows and missing K3 behavior. Note version needs. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

相对行不同于工作表行。

Range and sheet rows differ.

[回目录 · Contents](#toc)

<a id="ko18-62"></a>

## o18.62　位置匹配 · MATCH

查值在范围中的位置

Locate value in range

![位置匹配 · MATCH · 位置匹配 · MATCH](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-62.png)

**初阶 · Start**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用这些单元格举例说明 MATCH（位置匹配）怎么用。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Show a simple use of MATCH with the cells above.

**中阶 · Compare**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 MATCH 完成任务。用0精确定位K4，标出引用范围和预期结果。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use MATCH. Locate K4 with mode zero. Show the cell references and expected result.

**高阶 · Review**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 MATCH 完成任务。用0精确定位K4。给公式、 预期行和缺少K3时的处理，说明版本要求。 说明一个容易误判结果的条件和修正理由。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use MATCH. Locate K4 with mode zero. Show formulas, expected rows and missing K3 behavior. Note version needs. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

返回位置而非内容。

Returns position, not content.

[回目录 · Contents](#toc)

<a id="ko18-63"></a>

## o18.63　扩展位置匹配 · XMATCH

可改变搜索方向的定位

Position lookup with direction

![扩展位置匹配 · XMATCH · 扩展位置匹配 · XMATCH](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-63.png)

**初阶 · Start**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用这些单元格举例说明 XMATCH（扩展位置匹配）怎么用。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Show a simple use of XMATCH with the cells above.

**中阶 · Compare**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 XMATCH 完成任务。倒序找K2，标出引用范围和预期结果。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use XMATCH. Reverse-search K2. Show the cell references and expected result.

**高阶 · Review**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 XMATCH 完成任务。倒序找K2。给公式、预期行和缺少K3时的处理， 说明版本要求。说明一个容易误判结果的条件和修正理由。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use XMATCH. Reverse-search K2. Show formulas, expected rows and missing K3 behavior. Note version needs. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

可取最后一次出现。

Finds last occurrence.

[回目录 · Contents](#toc)

<a id="ko18-64"></a>

## o18.64　筛选函数 · FILTER

返回满足条件的记录

Return matching records

![筛选函数 · FILTER · 筛选函数 · FILTER](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-64.png)

**初阶 · Start**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用这些单元格举例说明 FILTER（筛选函数）怎么用。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Show a simple use of FILTER with the cells above.

**中阶 · Compare**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 FILTER 完成任务。列出两个K2，标出引用范围和预期结果。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use FILTER. Return both K2 rows. Show the cell references and expected result.

**高阶 · Review**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 FILTER 完成任务。列出两个K2。给公式、 预期行和缺少K3时的处理，说明版本要求。 说明一个容易误判结果的条件和修正理由。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use FILTER. Return both K2 rows. Show formulas, expected rows and missing K3 behavior. Note version needs. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

保留一对多。

Preserves one-to-many.

[回目录 · Contents](#toc)

<a id="ko18-65"></a>

## o18.65　去重函数 · UNIQUE

返回不同值或只出现一次的值

Return distinct or singleton values

![去重函数 · UNIQUE · 去重函数 · UNIQUE](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-65.png)

**初阶 · Start**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用这些单元格举例说明 UNIQUE（去重函数）怎么用。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Show a simple use of UNIQUE with the cells above.

**中阶 · Compare**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 UNIQUE 完成任务。比较两种键清单，标出引用范围和预期结果。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use UNIQUE. Compare both key lists. Show the cell references and expected result.

**高阶 · Review**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 UNIQUE 完成任务。比较两种键清单。给公式、 预期行和缺少K3时的处理，说明版本要求。 说明一个容易误判结果的条件和修正理由。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use UNIQUE. Compare both key lists. Show formulas, expected rows and missing K3 behavior. Note version needs. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

不同值不等于只出现一次。

Distinct differs from singleton.

[回目录 · Contents](#toc)

<a id="ko18-66"></a>

## o18.66　排序函数 · SORT

按指定列排序

Sort on a field

![排序函数 · SORT · 排序函数 · SORT](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-66.png)

**初阶 · Start**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用这些单元格举例说明 SORT（排序函数）怎么用。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Show a simple use of SORT with the cells above.

**中阶 · Compare**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 SORT 完成任务。按编号降序排整行，标出引用范围和预期结果。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use SORT. Sort whole rows by descending ID. Show the cell references and expected result.

**高阶 · Review**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 SORT 完成任务。按编号降序排整行。给公式、 预期行和缺少K3时的处理，说明版本要求。 说明一个容易误判结果的条件和修正理由。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use SORT. Sort whole rows by descending ID. Show formulas, expected rows and missing K3 behavior. Note version needs. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

保持键值配对。

Preserves pairing.

[回目录 · Contents](#toc)

<a id="ko18-67"></a>

## o18.67　按数组排序 · SORTBY

按对应数组排序

Sort using aligned keys

![按数组排序 · SORTBY · 按数组排序 · SORTBY](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-67.png)

**初阶 · Start**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用这些单元格举例说明 SORTBY（按数组排序）怎么用。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Show a simple use of SORTBY with the cells above.

**中阶 · Compare**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 SORTBY 完成任务。用编号给颜色排序，标出引用范围和预期结果。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use SORTBY. Sort colors by ID. Show the cell references and expected result.

**高阶 · Review**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 SORTBY 完成任务。用编号给颜色排序。给公式、 预期行和缺少K3时的处理，说明版本要求。 说明一个容易误判结果的条件和修正理由。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use SORTBY. Sort colors by ID. Show formulas, expected rows and missing K3 behavior. Note version needs. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

不必输出排序键。

Sort keys may stay hidden.

[回目录 · Contents](#toc)

<a id="ko18-68"></a>

## o18.68　选列 · CHOOSECOLS

按顺序提取列

Select and reorder columns

![选列 · CHOOSECOLS · 选列 · CHOOSECOLS](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-68.png)

**初阶 · Start**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用这些单元格举例说明 CHOOSECOLS（选列）怎么用。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Show a simple use of CHOOSECOLS with the cells above.

**中阶 · Compare**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 CHOOSECOLS 完成任务。先颜色后编号，标出引用范围和预期结果。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use CHOOSECOLS. Put colors before IDs. Show the cell references and expected result.

**高阶 · Review**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 CHOOSECOLS 完成任务。先颜色后编号。给公式、 预期行和缺少K3时的处理，说明版本要求。 说明一个容易误判结果的条件和修正理由。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use CHOOSECOLS. Put colors before IDs. Show formulas, expected rows and missing K3 behavior. Note version needs. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

不用改原表。

Leaves source intact.

[回目录 · Contents](#toc)

<a id="ko18-69"></a>

## o18.69　取行 · TAKE

从一端取若干行列

Keep rows or columns from one end

![取行 · TAKE · 取行 · TAKE](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-69.png)

**初阶 · Start**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用这些单元格举例说明 TAKE（取行）怎么用。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Show a simple use of TAKE with the cells above.

**中阶 · Compare**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 TAKE 完成任务。取最后两行，标出引用范围和预期结果。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use TAKE. Take last two rows. Show the cell references and expected result.

**高阶 · Review**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 TAKE 完成任务。取最后两行。给公式、预期行和缺少K3时的处理， 说明版本要求。说明一个容易误判结果的条件和修正理由。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use TAKE. Take last two rows. Show formulas, expected rows and missing K3 behavior. Note version needs. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

明确起算方向。

Direction matters.

[回目录 · Contents](#toc)

<a id="ko18-70"></a>

## o18.70　舍弃行列 · DROP

从一端跳过行列

Exclude edge rows or columns

![舍弃行列 · DROP · 舍弃行列 · DROP](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-70.png)

**初阶 · Start**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用这些单元格举例说明 DROP（舍弃行列）怎么用。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Show a simple use of DROP with the cells above.

**中阶 · Compare**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 DROP 完成任务。去掉第一行记录，标出引用范围和预期结果。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use DROP. Skip first record. Show the cell references and expected result.

**高阶 · Review**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 DROP 完成任务。去掉第一行记录。给公式、预期行和缺少K3时的处理， 说明版本要求。说明一个容易误判结果的条件和修正理由。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use DROP. Skip first record. Show formulas, expected rows and missing K3 behavior. Note version needs. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

避免误删源数据。

Non-destructive exclusion.

[回目录 · Contents](#toc)

<a id="ko18-71"></a>

## o18.71　纵向堆叠 · VSTACK

将区域上下拼接

Stack arrays vertically

![纵向堆叠 · VSTACK · 纵向堆叠 · VSTACK](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-71.png)

**初阶 · Start**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用这些单元格举例说明 VSTACK（纵向堆叠）怎么用。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Show a simple use of VSTACK with the cells above.

**中阶 · Compare**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 VSTACK 完成任务。合并前后两段，标出引用范围和预期结果。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use VSTACK. Stack the two halves. Show the cell references and expected result.

**高阶 · Review**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 VSTACK 完成任务。合并前后两段。给公式、 预期行和缺少K3时的处理，说明版本要求。 说明一个容易误判结果的条件和修正理由。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use VSTACK. Stack the two halves. Show formulas, expected rows and missing K3 behavior. Note version needs. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

列次序必须一致。

Columns must align.

[回目录 · Contents](#toc)

<a id="ko18-72"></a>

## o18.72　横向堆叠 · HSTACK

将区域并排拼接

Join arrays side by side

![横向堆叠 · HSTACK · 横向堆叠 · HSTACK](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-72.png)

**初阶 · Start**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用这些单元格举例说明 HSTACK（横向堆叠）怎么用。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Show a simple use of HSTACK with the cells above.

**中阶 · Compare**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 HSTACK 完成任务。拼回编号颜色，标出引用范围和预期结果。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use HSTACK. Recombine ID and color. Show the cell references and expected result.

**高阶 · Review**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 HSTACK 完成任务。拼回编号颜色。给公式、 预期行和缺少K3时的处理，说明版本要求。 说明一个容易误判结果的条件和修正理由。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use HSTACK. Recombine ID and color. Show formulas, expected rows and missing K3 behavior. Note version needs. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

按位置而非键连接。

Joins by position.

[回目录 · Contents](#toc)

<a id="ko18-73"></a>

## o18.73　计行 · ROWS

返回区域行数

Count rows in a range

![计行 · ROWS · 计行 · ROWS](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-73.png)

**初阶 · Start**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用这些单元格举例说明 ROWS（计行）怎么用。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Show a simple use of ROWS with the cells above.

**中阶 · Compare**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 ROWS 完成任务。统计筛选行数，标出引用范围和预期结果。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use ROWS. Count filtered matches. Show the cell references and expected result.

**高阶 · Review**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 ROWS 完成任务。统计筛选行数。给公式、预期行和缺少K3时的处理， 说明版本要求。说明一个容易误判结果的条件和修正理由。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use ROWS. Count filtered matches. Show formulas, expected rows and missing K3 behavior. Note version needs. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

空结果占位可能误计。

Fallbacks may count as rows.

[回目录 · Contents](#toc)

<a id="ko18-74"></a>

## o18.74　查无匹配处理 · IFNA

只处理缺值错误

Catch only #N/A

![查无匹配处理 · IFNA · 查无匹配处理 · IFNA](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-74.png)

**初阶 · Start**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用这些单元格举例说明 IFNA（查无匹配处理）怎么用。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Show a simple use of IFNA with the cells above.

**中阶 · Compare**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 IFNA 完成任务。精确查K3时提示未找到，标出引用范围和预期结果。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use IFNA. Report K3 as missing. Show the cell references and expected result.

**高阶 · Review**

Excel A2:B5四行为K1蓝、K2绿、K2灰、K4白。 用 IFNA 完成任务。精确查K3时提示未找到。给公式、 预期行和缺少K3时的处理，说明版本要求。 说明一个容易误判结果的条件和修正理由。

Excel rows A2:B5 are K1 blue, K2 green, K2 gray, K4 white. Use IFNA. Report K3 as missing. Show formulas, expected rows and missing K3 behavior. Note version needs. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

保留其他错误。

Preserves other errors.

[回目录 · Contents](#toc)

<a id="ko18-75"></a>

## o18.75　去除多余空格 · TRIM

处理首尾和多余普通空格

Trim and collapse ordinary spaces

![去除多余空格 · TRIM · 去除多余空格 · TRIM](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-75.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用这些单元格举例说明 TRIM（去除多余空格）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of TRIM with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 TRIM 完成任务。清理A2， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use TRIM. Trim A2. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 TRIM 完成任务。清理A2。给可下拉公式、 清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use TRIM. Trim A2. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

特殊空格需另查。

Special spaces can remain.

[回目录 · Contents](#toc)

<a id="ko18-76"></a>

## o18.76　清除控制字符 · CLEAN

移除部分不可打印字符

Remove some nonprinting characters

![清除控制字符 · CLEAN · 清除控制字符 · CLEAN](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-76.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用这些单元格举例说明 CLEAN（清除控制字符）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of CLEAN with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 CLEAN 完成任务。模拟制表符， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use CLEAN. Test a tab. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 CLEAN 完成任务。模拟制表符。给可下拉公式、 清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use CLEAN. Test a tab. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

普通空格仍可能存在。

Spaces may remain.

[回目录 · Contents](#toc)

<a id="ko18-77"></a>

## o18.77　文本长度 · LEN

字符计数

Count characters

![文本长度 · LEN · 文本长度 · LEN](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-77.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用这些单元格举例说明 LEN（文本长度）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of LEN with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 LEN 完成任务。比较去空格前后， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use LEN. Compare before and after trim. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 LEN 完成任务。比较去空格前后。给可下拉公式、 清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use LEN. Compare before and after trim. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

发现隐形差异。

Shows invisible differences.

[回目录 · Contents](#toc)

<a id="ko18-78"></a>

## o18.78　左侧截取 · LEFT

从左取字符

Extract leading text

![左侧截取 · LEFT · 左侧截取 · LEFT](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-78.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用这些单元格举例说明 LEFT（左侧截取）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of LEFT with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 LEFT 完成任务。取清洗后前两位， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use LEFT. Take two cleaned prefix letters. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 LEFT 完成任务。取清洗后前两位。给可下拉公式、 清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use LEFT. Take two cleaned prefix letters. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

前空格干扰位置。

Padding shifts positions.

[回目录 · Contents](#toc)

<a id="ko18-79"></a>

## o18.79　右侧截取 · RIGHT

从右取字符

Extract trailing text

![右侧截取 · RIGHT · 右侧截取 · RIGHT](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-79.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用这些单元格举例说明 RIGHT（右侧截取）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of RIGHT with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 RIGHT 完成任务。取清洗后末三位， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use RIGHT. Take three cleaned suffix digits. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 RIGHT 完成任务。取清洗后末三位。给可下拉公式、 清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use RIGHT. Take three cleaned suffix digits. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

保留007。

Preserves 007.

[回目录 · Contents](#toc)

<a id="ko18-80"></a>

## o18.80　中段截取 · MID

从指定位置取字符

Extract from a position

![中段截取 · MID · 中段截取 · MID](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-80.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用这些单元格举例说明 MID（中段截取）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of MID with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 MID 完成任务。取清洗后第4位起三位， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use MID. Take three from position four after trim. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 MID 完成任务。取清洗后第4位起三位。 给可下拉公式、清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use MID. Take three from position four after trim. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

起点从一算。

Positions start at one.

[回目录 · Contents](#toc)

<a id="ko18-81"></a>

## o18.81　区分大小写定位 · FIND

区分大小写找位置

Locate with case sensitivity

![区分大小写定位 · FIND · 区分大小写定位 · FIND](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-81.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用这些单元格举例说明 FIND（区分大小写定位）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of FIND with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 FIND 完成任务。在A2找大写A， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use FIND. Find uppercase A in A2. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 FIND 完成任务。在A2找大写A。给可下拉公式、 清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use FIND. Find uppercase A in A2. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

能发现大小写不合。

Detects case mismatch.

[回目录 · Contents](#toc)

<a id="ko18-82"></a>

## o18.82　忽略大小写定位 · SEARCH

不分大小写找位置

Case-insensitive location

![忽略大小写定位 · SEARCH · 忽略大小写定位 · SEARCH](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-82.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。 用这些单元格举例说明 SEARCH（忽略大小写定位）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of SEARCH with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 SEARCH 完成任务。查大写AB， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use SEARCH. Locate uppercase AB. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 SEARCH 完成任务。查大写AB。给可下拉公式、 清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use SEARCH. Locate uppercase AB. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

可处理混合输入。

Handles mixed case.

[回目录 · Contents](#toc)

<a id="ko18-83"></a>

## o18.83　按内容替换 · SUBSTITUTE

替换匹配文本

Replace matching text

![按内容替换 · SUBSTITUTE · 按内容替换 · SUBSTITUTE](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-83.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。 用这些单元格举例说明 SUBSTITUTE（按内容替换）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of SUBSTITUTE with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 SUBSTITUTE 完成任务。把短横换斜杠， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use SUBSTITUTE. Replace dash with slash. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 SUBSTITUTE 完成任务。把短横换斜杠。 给可下拉公式、清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use SUBSTITUTE. Replace dash with slash. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

位置变化也能匹配。

Matches despite shifts.

[回目录 · Contents](#toc)

<a id="ko18-84"></a>

## o18.84　分列 · TEXTSPLIT

按分隔符拆文本

Split by delimiter

![分列 · TEXTSPLIT · 分列 · TEXTSPLIT](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-84.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用这些单元格举例说明 TEXTSPLIT（分列）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of TEXTSPLIT with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 TEXTSPLIT 完成任务。按短横拆两列， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use TEXTSPLIT. Split at dash. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 TEXTSPLIT 完成任务。按短横拆两列。 给可下拉公式、清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use TEXTSPLIT. Split at dash. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

可变长度更稳。

Handles changing lengths.

[回目录 · Contents](#toc)

<a id="ko18-85"></a>

## o18.85　文本合并 · TEXTJOIN

带分隔符合并

Join with delimiter

![文本合并 · TEXTJOIN · 文本合并 · TEXTJOIN](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-85.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。 用这些单元格举例说明 TEXTJOIN（文本合并）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of TEXTJOIN with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 TEXTJOIN 完成任务。用竖线拼两格， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use TEXTJOIN. Join both with vertical bar. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 TEXTJOIN 完成任务。用竖线拼两格。 给可下拉公式、清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use TEXTJOIN. Join both with vertical bar. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

边界清楚。

Marks boundaries.

[回目录 · Contents](#toc)

<a id="ko18-86"></a>

## o18.86　统一大写 · UPPER

字母转大写

Convert letters to capitals

![统一大写 · UPPER · 统一大写 · UPPER](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-86.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用这些单元格举例说明 UPPER（统一大写）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of UPPER with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 UPPER 完成任务。规范前缀， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use UPPER. Normalize prefix. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 UPPER 完成任务。规范前缀。给可下拉公式、 清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use UPPER. Normalize prefix. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

减少写法差异。

Reduces variants.

[回目录 · Contents](#toc)

<a id="ko18-87"></a>

## o18.87　精确文本比较 · EXACT

区分大小写比较文本

Case-sensitive text equality

![精确文本比较 · EXACT · 精确文本比较 · EXACT](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-87.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用这些单元格举例说明 EXACT（精确文本比较）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of EXACT with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 EXACT 完成任务。比较原始与清洗值， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use EXACT. Compare raw and clean. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 EXACT 完成任务。比较原始与清洗值。 给可下拉公式、清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use EXACT. Compare raw and clean. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

发现空格污染。

Detects stray spaces.

[回目录 · Contents](#toc)

<a id="ko18-88"></a>

## o18.88　文本转数值 · VALUE

把数字文本变成数

Parse numeric text

![文本转数值 · VALUE · 文本转数值 · VALUE](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-88.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用这些单元格举例说明 VALUE（文本转数值）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of VALUE with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 VALUE 完成任务。演示007转7， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use VALUE. Convert 007 to seven. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 VALUE 完成任务。演示007转7。给可下拉公式、 清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use VALUE. Convert 007 to seven. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

编号可能丢零。

Identifiers lose padding.

[回目录 · Contents](#toc)

<a id="ko18-89"></a>

## o18.89　数字格式化 · TEXT

按格式输出字符串

Format a number as text

![数字格式化 · TEXT · 数字格式化 · TEXT](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-89.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用这些单元格举例说明 TEXT（数字格式化）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of TEXT with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 TEXT 完成任务。把B2显示两位小数， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use TEXT. Show B2 to two decimals. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 TEXT 完成任务。把B2显示两位小数。 给可下拉公式、清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use TEXT. Show B2 to two decimals. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

结果变成文本。

Output type changes.

[回目录 · Contents](#toc)

<a id="ko18-90"></a>

## o18.90　四舍五入 · ROUND

按指定位数舍入

Round to chosen digits

![四舍五入 · ROUND · 四舍五入 · ROUND](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-90.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用这些单元格举例说明 ROUND（四舍五入）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of ROUND with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 ROUND 完成任务。B2保留两位， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use ROUND. Round B2 to hundredths. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 ROUND 完成任务。B2保留两位。给可下拉公式、 清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use ROUND. Round B2 to hundredths. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

改变计算值。

Changes numeric result.

[回目录 · Contents](#toc)

<a id="ko18-91"></a>

## o18.91　向外舍入 · ROUNDUP

远离零舍入

Round away from zero

![向外舍入 · ROUNDUP · 向外舍入 · ROUNDUP](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-91.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用这些单元格举例说明 ROUNDUP（向外舍入）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of ROUNDUP with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 ROUNDUP 完成任务。比较正负B2， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use ROUNDUP. Compare B2 and its negative. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 ROUNDUP 完成任务。比较正负B2。 给可下拉公式、清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use ROUNDUP. Compare B2 and its negative. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

负数绝对值增大。

Negative magnitude grows.

[回目录 · Contents](#toc)

<a id="ko18-92"></a>

## o18.92　向内舍入 · ROUNDDOWN

朝零舍入

Round toward zero

![向内舍入 · ROUNDDOWN · 向内舍入 · ROUNDDOWN](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-92.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。 用这些单元格举例说明 ROUNDDOWN（向内舍入）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of ROUNDDOWN with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 ROUNDDOWN 完成任务。比较负数截断， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use ROUNDDOWN. Test truncating negatives. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 ROUNDDOWN 完成任务。比较负数截断。 给可下拉公式、清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use ROUNDDOWN. Test truncating negatives. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

与向下取整有别。

Differs from floor.

[回目录 · Contents](#toc)

<a id="ko18-93"></a>

## o18.93　条件判断 · IF

按真假分支

Choose by a condition

![条件判断 · IF · 条件判断 · IF](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-93.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用这些单元格举例说明 IF（条件判断）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of IF with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 IF 完成任务。B2超过3时标记， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use IF. Flag B2 above three. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 IF 完成任务。B2超过3时标记。给可下拉公式、 清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use IF. Flag B2 above three. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

边界需明确。

Threshold inclusion matters.

[回目录 · Contents](#toc)

<a id="ko18-94"></a>

## o18.94　多分支判断 · IFS

返回首个真条件的结果

Use first true condition

![多分支判断 · IFS · 多分支判断 · IFS](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-94.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用这些单元格举例说明 IFS（多分支判断）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of IFS with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 IFS 完成任务。先测大于4再测大于3， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use IFS. Test above four before three. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 IFS 完成任务。先测大于4再测大于3。 给可下拉公式、清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use IFS. Test above four before three. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

顺序影响命中。

Order controls match.

[回目录 · Contents](#toc)

<a id="ko18-95"></a>

## o18.95　逻辑与 · AND

所有条件均成立

All tests true

![逻辑与 · AND · 逻辑与 · AND](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-95.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用这些单元格举例说明 AND（逻辑与）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of AND with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 AND 完成任务。要求A非空且B正， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use AND. Require A present and B positive. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 AND 完成任务。要求A非空且B正。给可下拉公式、 清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use AND. Require A present and B positive. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

同时约束。

Enforces both.

[回目录 · Contents](#toc)

<a id="ko18-96"></a>

## o18.96　逻辑或 · OR

至少一个条件成立

Any test true

![逻辑或 · OR · 逻辑或 · OR](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-96.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用这些单元格举例说明 OR（逻辑或）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of OR with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 OR 完成任务。任一缺失就提示， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use OR. Flag either missing. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 OR 完成任务。任一缺失就提示。给可下拉公式、 清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use OR. Flag either missing. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

避免漏掉单项。

Catches partial gaps.

[回目录 · Contents](#toc)

<a id="ko18-97"></a>

## o18.97　错误处理 · IFERROR

公式错误时给替代结果

Fallback on formula error

![错误处理 · IFERROR · 错误处理 · IFERROR](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-97.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用这些单元格举例说明 IFERROR（错误处理）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of IFERROR with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 IFERROR 完成任务。区分错误和合法零， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use IFERROR. Separate errors from valid zero. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 IFERROR 完成任务。区分错误和合法零。 给可下拉公式、清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use IFERROR. Separate errors from valid zero. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

全吞错误会掩盖缺陷。

Broad fallback masks bugs.

[回目录 · Contents](#toc)

<a id="ko18-98"></a>

## o18.98　局部命名 · LET

命名公式中间值

Name intermediate results

![局部命名 · LET · 局部命名 · LET](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-98.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用这些单元格举例说明 LET（局部命名）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of LET with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 LET 完成任务。只清洗一次再复用， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use LET. Reuse cleaned value. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 LET 完成任务。只清洗一次再复用。给可下拉公式、 清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use LET. Reuse cleaned value. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

便于检查步骤。

Makes steps auditable.

[回目录 · Contents](#toc)

<a id="ko18-99"></a>

## o18.99　自定义函数 · LAMBDA

把公式封成有参数的函数

Parameterized reusable formula

![自定义函数 · LAMBDA · 自定义函数 · LAMBDA](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-99.png)

**初阶 · Start**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用这些单元格举例说明 LAMBDA（自定义函数）怎么用。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Show a simple use of LAMBDA with the cells above.

**中阶 · Compare**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 LAMBDA 完成任务。封装提取后三位， 标出引用范围和预期结果。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use LAMBDA. Wrap suffix extraction. Show the cell references and expected result.

**高阶 · Review**

Excel A2内容是首尾各有一个空格的“ ab-007 ”， B2为3.456。用 LAMBDA 完成任务。封装提取后三位。 给可下拉公式、清洗前后对照和空值测试，保留编号前导零。 说明一个容易误判结果的条件和修正理由。

Excel A2 holds ab-007 with one space on each side. B2 is 3.456. Use LAMBDA. Wrap suffix extraction. Give fill-down formula, before and after and a blank test. Preserve leading zeros. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

统一多处规则。

Centralizes repeated rules.

[回目录 · Contents](#toc)

<a id="ko18-100"></a>

## o18.100　构造日期 · DATE

按年月日生成日期

Construct a calendar date

![构造日期 · DATE · 构造日期 · DATE](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-100.png)

**初阶 · Start**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用这些单元格举例说明 DATE（构造日期）怎么用。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Show a simple use of DATE with the cells above.

**中阶 · Compare**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 DATE 完成任务。重建A2， 标出引用范围和预期结果。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use DATE. Recreate A2. Show the cell references and expected result.

**高阶 · Review**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 DATE 完成任务。重建A2。写公式与手算检查， 注明是否包含端点，默认周六日休息且无额外假日。 说明一个容易误判结果的条件和修正理由。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use DATE. Recreate A2. Give formula and manual check. State endpoints. Assume weekends off and no extra holidays. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

避免文本歧义。

Avoids ambiguous strings.

[回目录 · Contents](#toc)

<a id="ko18-101"></a>

## o18.101　提取年份 · YEAR

日期所属年份

Year of a date

![提取年份 · YEAR · 提取年份 · YEAR](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-101.png)

**初阶 · Start**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用这些单元格举例说明 YEAR（提取年份）怎么用。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Show a simple use of YEAR with the cells above.

**中阶 · Compare**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 YEAR 完成任务。取A2年份， 标出引用范围和预期结果。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use YEAR. Extract A2 year. Show the cell references and expected result.

**高阶 · Review**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 YEAR 完成任务。取A2年份。写公式与手算检查， 注明是否包含端点，默认周六日休息且无额外假日。 说明一个容易误判结果的条件和修正理由。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use YEAR. Extract A2 year. Give formula and manual check. State endpoints. Assume weekends off and no extra holidays. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

用于跨年分组。

Supports cross-year groups.

[回目录 · Contents](#toc)

<a id="ko18-102"></a>

## o18.102　提取月份 · MONTH

日期月份数字

Month number

![提取月份 · MONTH · 提取月份 · MONTH](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-102.png)

**初阶 · Start**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用这些单元格举例说明 MONTH（提取月份）怎么用。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Show a simple use of MONTH with the cells above.

**中阶 · Compare**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 MONTH 完成任务。比较两月， 标出引用范围和预期结果。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use MONTH. Compare months. Show the cell references and expected result.

**高阶 · Review**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 MONTH 完成任务。比较两月。写公式与手算检查， 注明是否包含端点，默认周六日休息且无额外假日。 说明一个容易误判结果的条件和修正理由。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use MONTH. Compare months. Give formula and manual check. State endpoints. Assume weekends off and no extra holidays. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

跨月不可直接减日号。

Day numbers fail across months.

[回目录 · Contents](#toc)

<a id="ko18-103"></a>

## o18.103　提取日号 · DAY

当月第几日

Day of month

![提取日号 · DAY · 提取日号 · DAY](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-103.png)

**初阶 · Start**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用这些单元格举例说明 DAY（提取日号）怎么用。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Show a simple use of DAY with the cells above.

**中阶 · Compare**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 DAY 完成任务。解释B2日号， 标出引用范围和预期结果。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use DAY. Interpret day of B2. Show the cell references and expected result.

**高阶 · Review**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 DAY 完成任务。解释B2日号。写公式与手算检查， 注明是否包含端点，默认周六日休息且无额外假日。 说明一个容易误判结果的条件和修正理由。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use DAY. Interpret day of B2. Give formula and manual check. State endpoints. Assume weekends off and no extra holidays. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

日号不是时长。

Not elapsed days.

[回目录 · Contents](#toc)

<a id="ko18-104"></a>

## o18.104　星期序号 · WEEKDAY

按规则返回周几

Weekday using specified convention

![星期序号 · WEEKDAY · 星期序号 · WEEKDAY](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-104.png)

**初阶 · Start**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用这些单元格举例说明 WEEKDAY（星期序号）怎么用。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Show a simple use of WEEKDAY with the cells above.

**中阶 · Compare**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 WEEKDAY 完成任务。以周一为一， 标出引用范围和预期结果。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use WEEKDAY. Start at Monday one. Show the cell references and expected result.

**高阶 · Review**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 WEEKDAY 完成任务。以周一为一。 写公式与手算检查，注明是否包含端点，默认周六日休息且无额外假日。 说明一个容易误判结果的条件和修正理由。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use WEEKDAY. Start at Monday one. Give formula and manual check. State endpoints. Assume weekends off and no extra holidays. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

起点影响编号。

Origin changes numbering.

[回目录 · Contents](#toc)

<a id="ko18-105"></a>

## o18.105　月末日期 · EOMONTH

偏移后月份末日

Last day of a shifted month

![月末日期 · EOMONTH · 月末日期 · EOMONTH](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-105.png)

**初阶 · Start**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用这些单元格举例说明 EOMONTH（月末日期）怎么用。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Show a simple use of EOMONTH with the cells above.

**中阶 · Compare**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 EOMONTH 完成任务。求次月月末， 标出引用范围和预期结果。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use EOMONTH. Find next month end. Show the cell references and expected result.

**高阶 · Review**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 EOMONTH 完成任务。求次月月末。 写公式与手算检查，注明是否包含端点，默认周六日休息且无额外假日。 说明一个容易误判结果的条件和修正理由。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use EOMONTH. Find next month end. Give formula and manual check. State endpoints. Assume weekends off and no extra holidays. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

月份长短不同。

Month lengths vary.

[回目录 · Contents](#toc)

<a id="ko18-106"></a>

## o18.106　整月偏移 · EDATE

移动指定月份

Shift by whole months

![整月偏移 · EDATE · 整月偏移 · EDATE](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-106.png)

**初阶 · Start**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用这些单元格举例说明 EDATE（整月偏移）怎么用。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Show a simple use of EDATE with the cells above.

**中阶 · Compare**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 EDATE 完成任务。给A2加一月， 标出引用范围和预期结果。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use EDATE. Add one month to A2. Show the cell references and expected result.

**高阶 · Review**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 EDATE 完成任务。给A2加一月。 写公式与手算检查，注明是否包含端点，默认周六日休息且无额外假日。 说明一个容易误判结果的条件和修正理由。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use EDATE. Add one month to A2. Give formula and manual check. State endpoints. Assume weekends off and no extra holidays. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

月末可能需截短。

Short months clamp days.

[回目录 · Contents](#toc)

<a id="ko18-107"></a>

## o18.107　工作日计数 · NETWORKDAYS

含两端的工作日数

Inclusive workday count

![工作日计数 · NETWORKDAYS · 工作日计数 · NETWORKDAYS](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-107.png)

**初阶 · Start**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。 用这些单元格举例说明 NETWORKDAYS（工作日计数）怎么用。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Show a simple use of NETWORKDAYS with the cells above.

**中阶 · Compare**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 NETWORKDAYS 完成任务。算期间产能， 标出引用范围和预期结果。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use NETWORKDAYS. Compute period capacity. Show the cell references and expected result.

**高阶 · Review**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 NETWORKDAYS 完成任务。算期间产能。 写公式与手算检查，注明是否包含端点，默认周六日休息且无额外假日。 说明一个容易误判结果的条件和修正理由。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use NETWORKDAYS. Compute period capacity. Give formula and manual check. State endpoints. Assume weekends off and no extra holidays. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

周末不计产出。

Weekends excluded.

[回目录 · Contents](#toc)

<a id="ko18-108"></a>

## o18.108　工作日平移 · WORKDAY

从起点偏移工作日

Offset by business days

![工作日平移 · WORKDAY · 工作日平移 · WORKDAY](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-108.png)

**初阶 · Start**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。 用这些单元格举例说明 WORKDAY（工作日平移）怎么用。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Show a simple use of WORKDAY with the cells above.

**中阶 · Compare**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 WORKDAY 完成任务。算A2后两工作日， 标出引用范围和预期结果。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use WORKDAY. Move two workdays past A2. Show the cell references and expected result.

**高阶 · Review**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用 WORKDAY 完成任务。算A2后两工作日。 写公式与手算检查，注明是否包含端点，默认周六日休息且无额外假日。 说明一个容易误判结果的条件和修正理由。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Use WORKDAY. Move two workdays past A2. Give formula and manual check. State endpoints. Assume weekends off and no extra holidays. Explain one condition that would make the result misleading.

**专业判断 · Why it matters**

起点不当第一天。

Start is excluded.

[回目录 · Contents](#toc)

<a id="ko18-109"></a>

## o18.109　相对引用 · Relative reference

复制后地址随位置变化

References shift when copied

![相对引用 · Relative reference · 相对引用 · Relative reference](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-109.png)

**初阶 · Start**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。 用「Relative reference」做一个简单示范。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Give a simple example of “Relative reference” here.

**中阶 · Compare**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。围绕「Relative reference」， 向下复制日期公式。展示关键一步和预期结果。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Focus on “Relative reference”. Fill date formula down. Show the key step and its result.

**高阶 · Review**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。向下复制日期公式。写公式与手算检查，注明是否包含端点， 默认周六日休息且无额外假日。 结合本例解释为什么这样用「Relative reference」， 再给出一个做法需要改变的条件。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Fill date formula down. Give formula and manual check. State endpoints. Assume weekends off and no extra holidays. Explain the choice of “Relative reference” and show where this rule could fail.

**专业判断 · Why it matters**

逐行引用不同日期。

Rows need separate dates.

[回目录 · Contents](#toc)

<a id="ko18-110"></a>

## o18.110　绝对引用 · Absolute reference

行列均锁定

Fixed row and column

![绝对引用 · Absolute reference · 绝对引用 · Absolute reference](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-110.png)

**初阶 · Start**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。 用「Absolute reference」做一个简单示范。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Give a simple example of “Absolute reference” here.

**中阶 · Compare**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。围绕「Absolute reference」， 固定每日件数E1。展示关键一步和预期结果。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Focus on “Absolute reference”. Lock daily rate E1. Show the key step and its result.

**高阶 · Review**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。固定每日件数E1。写公式与手算检查，注明是否包含端点， 默认周六日休息且无额外假日。 结合本例解释为什么这样用「Absolute reference」， 再给出一个做法需要改变的条件。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Lock daily rate E1. Give formula and manual check. State endpoints. Assume weekends off and no extra holidays. Explain the choice of “Absolute reference” and show where this rule could fail.

**专业判断 · Why it matters**

复制仍用同一参数。

Copies share one input.

[回目录 · Contents](#toc)

<a id="ko18-111"></a>

## o18.111　混合引用 · Mixed reference

只锁行或列

Fix one coordinate

![混合引用 · Mixed reference · 混合引用 · Mixed reference](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-111.png)

**初阶 · Start**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。用「Mixed reference」做一个简单示范。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Give a simple example of “Mixed reference” here.

**中阶 · Compare**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。围绕「Mixed reference」， 让截止日沿列变化，起始日沿行变化。展示关键一步和预期结果。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Focus on “Mixed reference”. Vary end dates across columns and start dates down rows. Show the key step and its result.

**高阶 · Review**

Excel A2为2026年1月30日，B2为2月3日，E1为每天8件， 日期是真实日期值。让截止日沿列变化，起始日沿行变化。写公式与手算检查， 注明是否包含端点，默认周六日休息且无额外假日。 结合本例解释为什么这样用「Mixed reference」， 再给出一个做法需要改变的条件。

Excel dates A2 Jan 30 and B2 Feb 3 of 2026, E1 is 8 items per day. Vary end dates across columns and start dates down rows. Give formula and manual check. State endpoints. Assume weekends off and no extra holidays. Explain the choice of “Mixed reference” and show where this rule could fail.

**专业判断 · Why it matters**

横竖复制需要不同锁定。

Each direction needs a different lock.

[回目录 · Contents](#toc)

<a id="ko18-112"></a>

## o18.112　内连接 · Inner join

仅保留匹配组合

Matching pairs only

![内连接 · Inner join · 内连接 · Inner join](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-112.png)

**初阶 · Start**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 用「内连接」做一个简单示范。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Give a simple example of “Inner join” here.

**中阶 · Compare**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。围绕「内连接」， 算甲配对行数。展示关键一步和预期结果。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Inner join”. Count A pairs. Show the key step and its result.

**高阶 · Review**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。算甲配对行数。 列出输出行数或缺失字段，保留原表并检查金额是否重复。 结合本例解释为什么这样用「内连接」，再给出一个做法需要改变的条件。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Count A pairs. Predict row count or missing inputs. Preserve sources and audit repeated amounts. Explain the choice of “Inner join” and show where this rule could fail.

**专业判断 · Why it matters**

重复键会相乘。

Repeated keys multiply.

[回目录 · Contents](#toc)

<a id="ko18-113"></a>

## o18.113　左连接 · Left join

保留左表所有记录

Retain every left row

![左连接 · Left join · 左连接 · Left join](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-113.png)

**初阶 · Start**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 用「左连接」做一个简单示范。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Give a simple example of “Left join” here.

**中阶 · Compare**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。围绕「左连接」， 订单作左表。展示关键一步和预期结果。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Left join”. Keep all orders. Show the key step and its result.

**高阶 · Review**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。订单作左表。 列出输出行数或缺失字段，保留原表并检查金额是否重复。 结合本例解释为什么这样用「左连接」，再给出一个做法需要改变的条件。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Keep all orders. Predict row count or missing inputs. Preserve sources and audit repeated amounts. Explain the choice of “Left join” and show where this rule could fail.

**专业判断 · Why it matters**

乙没有匹配仍需保留。

B has no match.

[回目录 · Contents](#toc)

<a id="ko18-114"></a>

## o18.114　全外连接 · Full outer join

两侧未匹配项都保留

Also retain unmatched rows on both sides

![全外连接 · Full outer join · 全外连接 · Full outer join](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-114.png)

**初阶 · Start**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 用「全外连接」做一个简单示范。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Give a simple example of “Full outer join” here.

**中阶 · Compare**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 围绕「全外连接」，找出乙与丙。展示关键一步和预期结果。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Full outer join”. Identify B and C. Show the key step and its result.

**高阶 · Review**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。找出乙与丙。 列出输出行数或缺失字段，保留原表并检查金额是否重复。 结合本例解释为什么这样用「全外连接」，再给出一个做法需要改变的条件。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Identify B and C. Predict row count or missing inputs. Preserve sources and audit repeated amounts. Explain the choice of “Full outer join” and show where this rule could fail.

**专业判断 · Why it matters**

两边都需对账。

Both sides need review.

[回目录 · Contents](#toc)

<a id="ko18-115"></a>

## o18.115　反连接 · Anti join

仅留没有匹配的记录

Keep unmatched rows only

![反连接 · Anti join · 反连接 · Anti join](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-115.png)

**初阶 · Start**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 用「反连接」做一个简单示范。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Give a simple example of “Anti join” here.

**中阶 · Compare**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。围绕「反连接」， 找缺顾客的订单。展示关键一步和预期结果。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Anti join”. Find unmatched orders. Show the key step and its result.

**高阶 · Review**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。找缺顾客的订单。 列出输出行数或缺失字段，保留原表并检查金额是否重复。 结合本例解释为什么这样用「反连接」，再给出一个做法需要改变的条件。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Find unmatched orders. Predict row count or missing inputs. Preserve sources and audit repeated amounts. Explain the choice of “Anti join” and show where this rule could fail.

**专业判断 · Why it matters**

隔离异常。

Isolates exceptions.

[回目录 · Contents](#toc)

<a id="ko18-116"></a>

## o18.116　一对多 · One-to-many

一个键对应多条明细

One key links to several rows

![一对多 · One-to-many · 一对多 · One-to-many](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-116.png)

**初阶 · Start**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 用「一对多」做一个简单示范。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Give a simple example of “One-to-many” here.

**中阶 · Compare**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。围绕「一对多」， 先核实甲身份。展示关键一步和预期结果。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “One-to-many”. Verify A identity first. Show the key step and its result.

**高阶 · Review**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。先核实甲身份。 列出输出行数或缺失字段，保留原表并检查金额是否重复。 结合本例解释为什么这样用「一对多」，再给出一个做法需要改变的条件。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Verify A identity first. Predict row count or missing inputs. Preserve sources and audit repeated amounts. Explain the choice of “One-to-many” and show where this rule could fail.

**专业判断 · Why it matters**

同名未必同人。

Names need not be unique.

[回目录 · Contents](#toc)

<a id="ko18-117"></a>

## o18.117　多对多 · Many-to-many

两边同键均重复

Matches repeated on both sides

![多对多 · Many-to-many · 多对多 · Many-to-many](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-117.png)

**初阶 · Start**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 用「多对多」做一个简单示范。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Give a simple example of “Many-to-many” here.

**中阶 · Compare**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。围绕「多对多」， 解释甲变四行。展示关键一步和预期结果。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Many-to-many”. Explain four A rows. Show the key step and its result.

**高阶 · Review**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。解释甲变四行。 列出输出行数或缺失字段，保留原表并检查金额是否重复。 结合本例解释为什么这样用「多对多」，再给出一个做法需要改变的条件。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Explain four A rows. Predict row count or missing inputs. Preserve sources and audit repeated amounts. Explain the choice of “Many-to-many” and show where this rule could fail.

**专业判断 · Why it matters**

汇总可能翻倍。

Totals may inflate.

[回目录 · Contents](#toc)

<a id="ko18-118"></a>

## o18.118　复合键 · Composite key

多个字段联合识别

Combined identifying fields

![复合键 · Composite key · 复合键 · Composite key](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-118.png)

**初阶 · Start**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 用「复合键」做一个简单示范。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Give a simple example of “Composite key” here.

**中阶 · Compare**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。围绕「复合键」， 索取稳定附加字段。展示关键一步和预期结果。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Composite key”. Request a stable discriminator. Show the key step and its result.

**高阶 · Review**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 索取稳定附加字段。列出输出行数或缺失字段，保留原表并检查金额是否重复。 结合本例解释为什么这样用「复合键」，再给出一个做法需要改变的条件。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Request a stable discriminator. Predict row count or missing inputs. Preserve sources and audit repeated amounts. Explain the choice of “Composite key” and show where this rule could fail.

**专业判断 · Why it matters**

姓名单独不足。

Name alone fails.

[回目录 · Contents](#toc)

<a id="ko18-119"></a>

## o18.119　数据字典 · Data dictionary

字段定义和取值规则

Field definitions and allowed values

![数据字典 · Data dictionary · 数据字典 · Data dictionary](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-119.png)

**初阶 · Start**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 用「数据字典」做一个简单示范。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Give a simple example of “Data dictionary” here.

**中阶 · Compare**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 围绕「数据字典」，定义订单编号。展示关键一步和预期结果。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Data dictionary”. Define order ID. Show the key step and its result.

**高阶 · Review**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。定义订单编号。 列出输出行数或缺失字段，保留原表并检查金额是否重复。 结合本例解释为什么这样用「数据字典」，再给出一个做法需要改变的条件。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Define order ID. Predict row count or missing inputs. Preserve sources and audit repeated amounts. Explain the choice of “Data dictionary” and show where this rule could fail.

**专业判断 · Why it matters**

避免混淆客户编号。

Prevents customer-ID confusion.

[回目录 · Contents](#toc)

<a id="ko18-120"></a>

## o18.120　缺失值填补 · Imputation

用估计值补空缺

Replacing missing values with estimates

![缺失值填补 · Imputation · 缺失值填补 · Imputation](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-120.png)

**初阶 · Start**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 用「缺失值填补」做一个简单示范。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Give a simple example of “Imputation” here.

**中阶 · Compare**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 围绕「缺失值填补」，说明身份字段为何不猜。展示关键一步和预期结果。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Imputation”. Explain why IDs stay unknown. Show the key step and its result.

**高阶 · Review**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 说明身份字段为何不猜。列出输出行数或缺失字段，保留原表并检查金额是否重复。 结合本例解释为什么这样用「缺失值填补」，再给出一个做法需要改变的条件。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Explain why IDs stay unknown. Predict row count or missing inputs. Preserve sources and audit repeated amounts. Explain the choice of “Imputation” and show where this rule could fail.

**专业判断 · Why it matters**

猜测将错误关联。

Guesses can mislink records.

[回目录 · Contents](#toc)

<a id="ko18-121"></a>

## o18.121　数据血缘 · Data lineage

来源到结果的转换路径

Path from source to result

![数据血缘 · Data lineage · 数据血缘 · Data lineage](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-121.png)

**初阶 · Start**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 用「数据血缘」做一个简单示范。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Give a simple example of “Data lineage” here.

**中阶 · Compare**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 围绕「数据血缘」，追踪甲的四行。展示关键一步和预期结果。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Data lineage”. Trace A’s four rows. Show the key step and its result.

**高阶 · Review**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。追踪甲的四行。 列出输出行数或缺失字段，保留原表并检查金额是否重复。 结合本例解释为什么这样用「数据血缘」，再给出一个做法需要改变的条件。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Trace A’s four rows. Predict row count or missing inputs. Preserve sources and audit repeated amounts. Explain the choice of “Data lineage” and show where this rule could fail.

**专业判断 · Why it matters**

可定位重复来源。

Reveals duplication stage.

[回目录 · Contents](#toc)

<a id="ko18-122"></a>

## o18.122　宽表 · Wide format

把相关观测分放多列

Related measurements in separate columns

![宽表 · Wide format · 宽表 · Wide format](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-122.png)

**初阶 · Start**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 用「宽表」做一个简单示范。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Give a simple example of “Wide format” here.

**中阶 · Compare**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。围绕「宽表」， 按订单次序展开。展示关键一步和预期结果。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Wide format”. Spread orders by sequence. Show the key step and its result.

**高阶 · Review**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。按订单次序展开。 列出输出行数或缺失字段，保留原表并检查金额是否重复。 结合本例解释为什么这样用「宽表」，再给出一个做法需要改变的条件。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Spread orders by sequence. Predict row count or missing inputs. Preserve sources and audit repeated amounts. Explain the choice of “Wide format” and show where this rule could fail.

**专业判断 · Why it matters**

便于同客横比。

Supports within-customer comparison.

[回目录 · Contents](#toc)

<a id="ko18-123"></a>

## o18.123　逆透视 · Unpivot

把多列展开为属性和值

Convert columns to attribute-value rows

![逆透视 · Unpivot · 逆透视 · Unpivot](../06-%E7%BC%96%E7%A8%8B%E4%B8%8E%E6%95%B0%E6%8D%AE/18-%E8%A1%A8%E6%A0%BC%E5%88%86%E6%9E%90/figures/18-123.png)

**初阶 · Start**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 用「逆透视」做一个简单示范。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Give a simple example of “Unpivot” here.

**中阶 · Compare**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。围绕「逆透视」， 还原按次序分列的表。展示关键一步和预期结果。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Focus on “Unpivot”. Restore an order-per-column table. Show the key step and its result.

**高阶 · Review**

订单表含甲两单、乙一单，顾客表甲两行、丙一行，按姓名关联。 还原按次序分列的表。列出输出行数或缺失字段，保留原表并检查金额是否重复。 结合本例解释为什么这样用「逆透视」，再给出一个做法需要改变的条件。

Orders contain two A and one B. Customers contain two A and one C. Join by name. Restore an order-per-column table. Predict row count or missing inputs. Preserve sources and audit repeated amounts. Explain the choice of “Unpivot” and show where this rule could fail.

**专业判断 · Why it matters**

方便按次汇总。

Enables grouping by occasion.

[回目录 · Contents](#toc)

<a id="ko19-1"></a>

## o19.1　边际路程 · Incremental distance

新增一个停靠点后多出的总路程

Extra travel caused by inserting a stop

![边际路程 · Incremental distance · 边际路程 · Incremental distance](../07-%E6%97%A5%E5%B8%B8%E4%B8%8E%E9%80%89%E6%8B%A9/19-%E6%97%85%E8%A1%8C%E8%A7%84%E5%88%92/figures/19-01.png)

**初阶 · Start**

虚构河城半日游。9点出发12点原地结束，总步行4公里，保留30分钟机动，所有距离需另核。 安排三个可删节点。

Fictional River Town walk. Start at 9 and return by noon. Walk at most 4 km and reserve 30 minutes. Distances unverified. Plan three optional stops.

**中阶 · Compare**

虚构河城半日游。9点出发12点原地结束，总步行4公里，保留30分钟机动，所有距离需另核。 安排三个可删节点。按额外往返距离排序，超时先删绕路最多的点。

Fictional River Town walk. Start at 9 and return by noon. Walk at most 4 km and reserve 30 minutes. Distances unverified. Plan three optional stops. Rank extra round-trip distance and drop longest detour first.

**高阶 · Review**

虚构河城半日游。9点出发12点原地结束，总步行4公里，保留30分钟机动，所有距离需另核。 安排三个可删节点。按额外往返距离排序，超时先删绕路最多的点。 只给假设路线，写触发折返的条件。 假设途中临时多停十五分钟，重排一个可取消点并说明怎么守住返程。

Fictional River Town walk. Start at 9 and return by noon. Walk at most 4 km and reserve 30 minutes. Distances unverified. Plan three optional stops. Rank extra round-trip distance and drop longest detour first. Give a hypothetical route with turnaround triggers. Absorb a 15-minute delay by revising an optional stop while protecting the return.

**专业判断 · Why it matters**

点数多时绕行积累。未经核实的路程不能当导航。

Detours accumulate across stops. Unverified distances cannot serve as directions.

[回目录 · Contents](#toc)

<a id="ko19-2"></a>

## o19.2　停留时间 · Dwell time

到达某地点至离开之间的时间

Time between arrival at and departure from a place

![停留时间 · Dwell time · 停留时间 · Dwell time](../07-%E6%97%A5%E5%B8%B8%E4%B8%8E%E9%80%89%E6%8B%A9/19-%E6%97%85%E8%A1%8C%E8%A7%84%E5%88%92/figures/19-02.png)

**初阶 · Start**

虚构河城半日游。9点出发12点原地结束，总步行4公里，保留30分钟机动，所有距离需另核。 做一街区慢游表。

Fictional River Town walk. Start at 9 and return by noon. Walk at most 4 km and reserve 30 minutes. Distances unverified. Plan one slow neighborhood.

**中阶 · Compare**

虚构河城半日游。9点出发12点原地结束，总步行4公里，保留30分钟机动，所有距离需另核。 做一街区慢游表。把停留与步行分开，留座椅核实项。

Fictional River Town walk. Start at 9 and return by noon. Walk at most 4 km and reserve 30 minutes. Distances unverified. Plan one slow neighborhood. Separate dwelling and walking and flag seating checks.

**高阶 · Review**

虚构河城半日游。9点出发12点原地结束，总步行4公里，保留30分钟机动，所有距离需另核。 做一街区慢游表。把停留与步行分开，留座椅核实项。 只给假设路线，写触发折返的条件。 假设途中临时多停十五分钟，重排一个可取消点并说明怎么守住返程。

Fictional River Town walk. Start at 9 and return by noon. Walk at most 4 km and reserve 30 minutes. Distances unverified. Plan one slow neighborhood. Separate dwelling and walking and flag seating checks. Give a hypothetical route with turnaround triggers. Absorb a 15-minute delay by revising an optional stop while protecting the return.

**专业判断 · Why it matters**

慢逛仍消耗时间。未经核实的路程不能当导航。

Lingering still consumes time. Unverified distances cannot serve as directions.

[回目录 · Contents](#toc)

<a id="ko19-3"></a>

## o19.3　时间窗 · Time window

某活动可以开始或完成的时间区间

Interval available to start or finish an activity

![时间窗 · Time window · 时间窗 · Time window](../07-%E6%97%A5%E5%B8%B8%E4%B8%8E%E9%80%89%E6%8B%A9/19-%E6%97%85%E8%A1%8C%E8%A7%84%E5%88%92/figures/19-03.png)

**初阶 · Start**

虚构河城半日游。9点出发12点原地结束，总步行4公里，保留30分钟机动，所有距离需另核。 以10点半早午餐倒排。

Fictional River Town walk. Start at 9 and return by noon. Walk at most 4 km and reserve 30 minutes. Distances unverified. Plan around a 10.30 brunch.

**中阶 · Compare**

虚构河城半日游。9点出发12点原地结束，总步行4公里，保留30分钟机动，所有距离需另核。 以10点半早午餐倒排。就餐地点待定，设最大等位和替代方案。

Fictional River Town walk. Start at 9 and return by noon. Walk at most 4 km and reserve 30 minutes. Distances unverified. Plan around a 10.30 brunch. Venue pending. Cap waiting and offer a fallback.

**高阶 · Review**

虚构河城半日游。9点出发12点原地结束，总步行4公里，保留30分钟机动，所有距离需另核。 以10点半早午餐倒排。就餐地点待定，设最大等位和替代方案。 只给假设路线，写触发折返的条件。 假设途中临时多停十五分钟，重排一个可取消点并说明怎么守住返程。

Fictional River Town walk. Start at 9 and return by noon. Walk at most 4 km and reserve 30 minutes. Distances unverified. Plan around a 10.30 brunch. Venue pending. Cap waiting and offer a fallback. Give a hypothetical route with turnaround triggers. Absorb a 15-minute delay by revising an optional stop while protecting the return.

**专业判断 · Why it matters**

排队会挤压返程。未经核实的路程不能当导航。

Queues eat into return time. Unverified distances cannot serve as directions.

[回目录 · Contents](#toc)

<a id="ko19-4"></a>

## o19.4　硬约束 · Hard constraint

所有可行行程都必须满足的条件

A requirement every feasible itinerary must satisfy

![硬约束 · Hard constraint · 硬约束 · Hard constraint](../07-%E6%97%A5%E5%B8%B8%E4%B8%8E%E9%80%89%E6%8B%A9/19-%E6%97%85%E8%A1%8C%E8%A7%84%E5%88%92/figures/19-04.png)

**初阶 · Start**

模拟海边步道。14点到17点，留30分钟机动。入口到灯塔单程1.2公里， 岔路观景台往返另加0.8公里。最多走3公里，按每小时3公里估算。 列可用行程资源。

Mock coastal walk. 2 to 5 pm with 30 minutes spare. Lighthouse 1.2 km one way, lookout adds 0.8 km round trip. Limit 3 km at assumed 3 km/h. List usable resources.

**中阶 · Compare**

模拟海边步道。14点到17点，留30分钟机动。入口到灯塔单程1.2公里， 岔路观景台往返另加0.8公里。最多走3公里，按每小时3公里估算。 列可用行程资源。从结束点倒扣缓冲，标出目标和上限。

Mock coastal walk. 2 to 5 pm with 30 minutes spare. Lighthouse 1.2 km one way, lookout adds 0.8 km round trip. Limit 3 km at assumed 3 km/h. List usable resources. Subtract reserve and separate goals from limits.

**高阶 · Review**

模拟海边步道。14点到17点，留30分钟机动。入口到灯塔单程1.2公里， 岔路观景台往返另加0.8公里。最多走3公里，按每小时3公里估算。 列可用行程资源。从结束点倒扣缓冲，标出目标和上限。 分别核算时间与距离，以先触及的限制决定。 给同行人一个能现场判断能否去观景台的计算，列出放弃支路的理由。

Mock coastal walk. 2 to 5 pm with 30 minutes spare. Lighthouse 1.2 km one way, lookout adds 0.8 km round trip. Limit 3 km at assumed 3 km/h. List usable resources. Subtract reserve and separate goals from limits. Check time and distance independently. Respect the tighter limit. Give a calculation travelers can use on site to decide about the lookout and explain when to skip it.

**专业判断 · Why it matters**

先保护回程再谈游览。有时间不代表还有步行额度。

Return comes before sightseeing. Spare time is not spare distance.

[回目录 · Contents](#toc)

<a id="ko19-5"></a>

## o19.5　往返距离 · Round-trip distance

实际去程和回程路程之和

Sum of actual outbound and return distances

![往返距离 · Round-trip distance · 往返距离 · Round-trip distance](../07-%E6%97%A5%E5%B8%B8%E4%B8%8E%E9%80%89%E6%8B%A9/19-%E6%97%85%E8%A1%8C%E8%A7%84%E5%88%92/figures/19-05.png)

**初阶 · Start**

模拟海边步道。14点到17点，留30分钟机动。入口到灯塔单程1.2公里， 岔路观景台往返另加0.8公里。最多走3公里，按每小时3公里估算。 判断能否兼顾两点。

Mock coastal walk. 2 to 5 pm with 30 minutes spare. Lighthouse 1.2 km one way, lookout adds 0.8 km round trip. Limit 3 km at assumed 3 km/h. Can both stops fit.

**中阶 · Compare**

模拟海边步道。14点到17点，留30分钟机动。入口到灯塔单程1.2公里， 岔路观景台往返另加0.8公里。最多走3公里，按每小时3公里估算。 判断能否兼顾两点。分别列主路和支路往返，超标给删减版。

Mock coastal walk. 2 to 5 pm with 30 minutes spare. Lighthouse 1.2 km one way, lookout adds 0.8 km round trip. Limit 3 km at assumed 3 km/h. Can both stops fit. Total main and branch returns and trim excess.

**高阶 · Review**

模拟海边步道。14点到17点，留30分钟机动。入口到灯塔单程1.2公里， 岔路观景台往返另加0.8公里。最多走3公里，按每小时3公里估算。 判断能否兼顾两点。分别列主路和支路往返，超标给删减版。 分别核算时间与距离，以先触及的限制决定。 给同行人一个能现场判断能否去观景台的计算，列出放弃支路的理由。

Mock coastal walk. 2 to 5 pm with 30 minutes spare. Lighthouse 1.2 km one way, lookout adds 0.8 km round trip. Limit 3 km at assumed 3 km/h. Can both stops fit. Total main and branch returns and trim excess. Check time and distance independently. Respect the tighter limit. Give a calculation travelers can use on site to decide about the lookout and explain when to skip it.

**专业判断 · Why it matters**

支路通常还要走回来。有时间不代表还有步行额度。

Branches often require retracing. Spare time is not spare distance.

[回目录 · Contents](#toc)

<a id="ko19-6"></a>

## o19.6　行程时间估算 · Travel time estimation

按各段距离与速度推算移动用时

Estimate movement time from segment distances and speeds

![行程时间估算 · Travel time estimation · 行程时间估算 · Travel time estimation](../07-%E6%97%A5%E5%B8%B8%E4%B8%8E%E9%80%89%E6%8B%A9/19-%E6%97%85%E8%A1%8C%E8%A7%84%E5%88%92/figures/19-06.png)

**初阶 · Start**

模拟海边步道。14点到17点，留30分钟机动。入口到灯塔单程1.2公里， 岔路观景台往返另加0.8公里。最多走3公里，按每小时3公里估算。 计算灯塔往返用时。

Mock coastal walk. 2 to 5 pm with 30 minutes spare. Lighthouse 1.2 km one way, lookout adds 0.8 km round trip. Limit 3 km at assumed 3 km/h. Time the lighthouse walk.

**中阶 · Compare**

模拟海边步道。14点到17点，留30分钟机动。入口到灯塔单程1.2公里， 岔路观景台往返另加0.8公里。最多走3公里，按每小时3公里估算。 计算灯塔往返用时。先统一单位，再列可用于拍照和休息的余量。

Mock coastal walk. 2 to 5 pm with 30 minutes spare. Lighthouse 1.2 km one way, lookout adds 0.8 km round trip. Limit 3 km at assumed 3 km/h. Time the lighthouse walk. Normalize units and show time left for stops.

**高阶 · Review**

模拟海边步道。14点到17点，留30分钟机动。入口到灯塔单程1.2公里， 岔路观景台往返另加0.8公里。最多走3公里，按每小时3公里估算。 计算灯塔往返用时。先统一单位，再列可用于拍照和休息的余量。 分别核算时间与距离，以先触及的限制决定。 给同行人一个能现场判断能否去观景台的计算，列出放弃支路的理由。

Mock coastal walk. 2 to 5 pm with 30 minutes spare. Lighthouse 1.2 km one way, lookout adds 0.8 km round trip. Limit 3 km at assumed 3 km/h. Time the lighthouse walk. Normalize units and show time left for stops. Check time and distance independently. Respect the tighter limit. Give a calculation travelers can use on site to decide about the lookout and explain when to skip it.

**专业判断 · Why it matters**

速度是估计，不能写成到达保证。有时间不代表还有步行额度。

Assumed speed cannot guarantee arrival. Spare time is not spare distance.

[回目录 · Contents](#toc)

<a id="ko19-7"></a>

## o19.7　剩余里程 · Remaining distance allowance

总限额扣去已走与必须走的距离

Limit minus traveled and essential future distance

![剩余里程 · Remaining distance allowance · 剩余里程 · Remaining distance allowance](../07-%E6%97%A5%E5%B8%B8%E4%B8%8E%E9%80%89%E6%8B%A9/19-%E6%97%85%E8%A1%8C%E8%A7%84%E5%88%92/figures/19-07.png)

**初阶 · Start**

模拟海边步道。14点到17点，留30分钟机动。入口到灯塔单程1.2公里， 岔路观景台往返另加0.8公里。最多走3公里，按每小时3公里估算。 到灯塔后还能多走多远。

Mock coastal walk. 2 to 5 pm with 30 minutes spare. Lighthouse 1.2 km one way, lookout adds 0.8 km round trip. Limit 3 km at assumed 3 km/h. Find remaining walk allowance at lighthouse.

**中阶 · Compare**

模拟海边步道。14点到17点，留30分钟机动。入口到灯塔单程1.2公里， 岔路观景台往返另加0.8公里。最多走3公里，按每小时3公里估算。 到灯塔后还能多走多远。先扣回程，求新增原路往返的单程上限。

Mock coastal walk. 2 to 5 pm with 30 minutes spare. Lighthouse 1.2 km one way, lookout adds 0.8 km round trip. Limit 3 km at assumed 3 km/h. Find remaining walk allowance at lighthouse. Reserve return, then halve extra out-and-back capacity.

**高阶 · Review**

模拟海边步道。14点到17点，留30分钟机动。入口到灯塔单程1.2公里， 岔路观景台往返另加0.8公里。最多走3公里，按每小时3公里估算。 到灯塔后还能多走多远。先扣回程，求新增原路往返的单程上限。 分别核算时间与距离，以先触及的限制决定。 给同行人一个能现场判断能否去观景台的计算，列出放弃支路的理由。

Mock coastal walk. 2 to 5 pm with 30 minutes spare. Lighthouse 1.2 km one way, lookout adds 0.8 km round trip. Limit 3 km at assumed 3 km/h. Find remaining walk allowance at lighthouse. Reserve return, then halve extra out-and-back capacity. Check time and distance independently. Respect the tighter limit. Give a calculation travelers can use on site to decide about the lookout and explain when to skip it.

**专业判断 · Why it matters**

每多走一步还要返回。有时间不代表还有步行额度。

Every added step must be retraced. Spare time is not spare distance.

[回目录 · Contents](#toc)

<a id="ko19-8"></a>

## o19.8　配速 · Pace

走完单位距离所用时间

Time taken per unit of distance

![配速 · Pace · 配速 · Pace](../07-%E6%97%A5%E5%B8%B8%E4%B8%8E%E9%80%89%E6%8B%A9/19-%E6%97%85%E8%A1%8C%E8%A7%84%E5%88%92/figures/19-08.png)

**初阶 · Start**

模拟海边步道。14点到17点，留30分钟机动。入口到灯塔单程1.2公里， 岔路观景台往返另加0.8公里。最多走3公里，按每小时3公里估算。 速度降至每小时2公里怎么办。

Mock coastal walk. 2 to 5 pm with 30 minutes spare. Lighthouse 1.2 km one way, lookout adds 0.8 km round trip. Limit 3 km at assumed 3 km/h. Replan at 2 km per hour.

**中阶 · Compare**

模拟海边步道。14点到17点，留30分钟机动。入口到灯塔单程1.2公里， 岔路观景台往返另加0.8公里。最多走3公里，按每小时3公里估算。 速度降至每小时2公里怎么办。仍保留机动时间，重算步行和停留。

Mock coastal walk. 2 to 5 pm with 30 minutes spare. Lighthouse 1.2 km one way, lookout adds 0.8 km round trip. Limit 3 km at assumed 3 km/h. Replan at 2 km per hour. Retain reserve and recalculate walking and stops.

**高阶 · Review**

模拟海边步道。14点到17点，留30分钟机动。入口到灯塔单程1.2公里， 岔路观景台往返另加0.8公里。最多走3公里，按每小时3公里估算。 速度降至每小时2公里怎么办。仍保留机动时间，重算步行和停留。 分别核算时间与距离，以先触及的限制决定。 给同行人一个能现场判断能否去观景台的计算，列出放弃支路的理由。

Mock coastal walk. 2 to 5 pm with 30 minutes spare. Lighthouse 1.2 km one way, lookout adds 0.8 km round trip. Limit 3 km at assumed 3 km/h. Replan at 2 km per hour. Retain reserve and recalculate walking and stops. Check time and distance independently. Respect the tighter limit. Give a calculation travelers can use on site to decide about the lookout and explain when to skip it.

**专业判断 · Why it matters**

降速改变时间但不缩短里程。有时间不代表还有步行额度。

Slowing changes time, not distance. Spare time is not spare distance.

[回目录 · Contents](#toc)

<a id="ko19-9"></a>

## o19.9　备选行程 · Contingency itinerary

特定条件出现时启用的替代路线

An alternative route triggered by changed conditions

![备选行程 · Contingency itinerary · 备选行程 · Contingency itinerary](../07-%E6%97%A5%E5%B8%B8%E4%B8%8E%E9%80%89%E6%8B%A9/19-%E6%97%85%E8%A1%8C%E8%A7%84%E5%88%92/figures/19-09.png)

**初阶 · Start**

模拟海边步道。14点到17点，留30分钟机动。入口到灯塔单程1.2公里， 岔路观景台往返另加0.8公里。最多走3公里，按每小时3公里估算。 拟雨天短线。

Mock coastal walk. 2 to 5 pm with 30 minutes spare. Lighthouse 1.2 km one way, lookout adds 0.8 km round trip. Limit 3 km at assumed 3 km/h. Offer a short rainy-day alternative.

**中阶 · Compare**

模拟海边步道。14点到17点，留30分钟机动。入口到灯塔单程1.2公里， 岔路观景台往返另加0.8公里。最多走3公里，按每小时3公里估算。 拟雨天短线。没有开放资料时列核实顺序和不出发选项。

Mock coastal walk. 2 to 5 pm with 30 minutes spare. Lighthouse 1.2 km one way, lookout adds 0.8 km round trip. Limit 3 km at assumed 3 km/h. Offer a short rainy-day alternative. Check access before offering shelter and allow cancellation.

**高阶 · Review**

模拟海边步道。14点到17点，留30分钟机动。入口到灯塔单程1.2公里， 岔路观景台往返另加0.8公里。最多走3公里，按每小时3公里估算。 拟雨天短线。没有开放资料时列核实顺序和不出发选项。 分别核算时间与距离，以先触及的限制决定。 给同行人一个能现场判断能否去观景台的计算，列出放弃支路的理由。

Mock coastal walk. 2 to 5 pm with 30 minutes spare. Lighthouse 1.2 km one way, lookout adds 0.8 km round trip. Limit 3 km at assumed 3 km/h. Offer a short rainy-day alternative. Check access before offering shelter and allow cancellation. Check time and distance independently. Respect the tighter limit. Give a calculation travelers can use on site to decide about the lookout and explain when to skip it.

**专业判断 · Why it matters**

虚构避雨点会误导行程。有时间不代表还有步行额度。

Invented shelter misleads travelers. Spare time is not spare distance.

[回目录 · Contents](#toc)
