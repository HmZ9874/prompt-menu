<a id="start"></a>

# 06　编程与数据 · Programming & data　/　工作室 · Studio

[全部工作室 · All studios](STUDIOS.md)　/　[原分区 · Original](06.md)　/　[20 项练习 · Labs](#tasks)　/　[研究 · Research](#reading)　/　[评分 · Review](STUDIOS.md#review)

**重复请求 · Repeated request**　遮住图底的结论，先写下 A、B 分别支持什么判断。
Cover the conclusion. What can you infer from A and B separately?

![重复请求 · Repeated request — 一次提交 · One request · A 订单 17 · Order 17 · B 再次提交 · Retry · 复核重试是否产生第二笔记录。 · Check whether the retry created a second record.](figures/studio-06.png)

<a id="courses"></a>

## 两份资料怎样一起用 · Reading two teaching resources together

**哈佛大学 CS50 · Harvard CS50**　[Python 单元测试讲义 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将函数行为写成可以反复运行的测试，单独检查正确和异常输入。
Turn expected function behaviour into repeatable tests, including exceptional inputs.

**加州大学伯克利分校 Data 8 · UC Berkeley Data 8**　[配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。
Link computation to inference, experiments and causal questions.

**课程分析 · Analysis**

函数测试能抓住实现错误，数据推断还要核对输入代表谁。为同一段正确代码准备一份会误导解释的数据。
Function tests probe implementation. Inference asks whom the rows represent. Give correct code a dataset that could mislead an analyst.

**课堂评议 · Critique**

先写预期结果，再交出能区分两个实现的最小输入。修复后哪条旧行为必须保持？
Specify expected output before producing the smallest input that distinguishes two implementations. What must survive the fix?

**两轮提交 · Two submissions**

1. 给出最小可复现例子，标出输入与预期输出。
   Give a minimal example with inputs and expected results.
2. 检验正常、空值和异常三种情况，未执行的测试标为待运行。
   Check normal, empty and invalid cases. Mark unexecuted tests as pending.

本页的变式、数据和评议由本项目设计。图示用于理解术语，练习可以另换场景。研究只提供方法参考。
The variants, data and critiques are original teaching examples. Diagrams illustrate concepts and may use a different scene. Readings inform the method.

<a id="tasks"></a>

## 选一项练习 · Choose a lab

| ID | 任务 · Task | 只改一件事 · Change one condition |
| --- | --- | --- |
| C16 | [小工具开发 · Building a utility](#tc16) | 输入前后多出空格 · Leading and trailing spaces |
| C17 | [报错排查 · Debugging](#tc17) | 问题只在另一环境出现 · Only the second environment fails |
| C18 | [表格分析 · Table analysis](#tc18) | 某组分母为零 · One group has a zero denominator |
| 06.01 | [读懂陌生代码库 · Codebase walkthroughs](#t06-01) | 从另一目录启动 · Launch from another folder |
| 06.02 | [算法讲解与复杂度比较 · Algorithm comparisons](#t06-02) | 输入扩大十倍 · Input grows tenfold |
| 06.03 | [网站前端开发 · Web front ends](#t06-03) | 屏宽少一像素 · One pixel narrower |
| 06.04 | [后端服务与接口设计 · Back ends and APIs](#t06-04) | 同一请求重放 · Replay a request |
| 06.05 | [移动应用开发 · Mobile apps](#t06-05) | 组件卸载后才返回 · Response after unmount |
| 06.06 | [桌面应用与跨平台打包 · Desktop apps and packaging](#t06-06) | 缺少可选依赖 · Optional dependency absent |
| 06.07 | [小程序与浏览器扩展 · Mini apps and browser extensions](#t06-07) | 只授予读取权限 · Read-only access |
| 06.08 | [数据库建模与迁移 · Database modeling and migrations](#t06-08) | 父记录不存在 · Parent record missing |
| 06.09 | [SQL 查询与结果核对 · SQL queries and result checks](#t06-09) | 一单对应三条明细 · Three lines per order |
| 06.10 | [批量文件处理脚本 · Batch file scripts](#t06-10) | 模拟写入中断 · Mock interrupted write |
| 06.11 | [代码审查与重构 · Code reviews and refactoring](#t06-11) | 新增一层嵌套 · Extra nesting level |
| 06.12 | [测试设计与回归用例 · Test planning and regression suites](#t06-12) | 输入为空集 · Empty input set |
| 06.13 | [Git 协作与版本发布 · Git workflows and releases](#t06-13) | 去掉一个公共字段 · Remove a public field |
| 06.14 | [开发文档与接口示例 · Developer docs and API examples](#t06-14) | 提供方允许空值 · Provider allows null |
| 06.15 | [多文件数据清洗 · Cleaning data across files](#t06-15) | 空白被填为零 · Blank becomes zero |
| 06.16 | [电子表格自动化 · Spreadsheet automation](#t06-16) | 列位置被交换 · Columns swap |
| 06.17 | [旧系统升级与兼容性 · Legacy modernization and compatibility](#t06-17) | 旧文件缺新增字段 · Old file lacks new field |

<a id="reading"></a>

## 研究怎样改变练习 · Research into practice

先选一篇，写下你愿意借用的一种方法和不能套用的一个结论。把这两句附在高阶提示词后。
Choose a reading. Append one method you can borrow and one inference you would withhold to the advanced prompt.

- [R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　应用级代码基准把功能要求和其他质量维度分开，单个程序片段的好成绩未必延伸到整个项目。 **课堂应用与边界**　加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。
  - An application benchmark separates functional and other quality dimensions. Snippet performance may not extend to repositories. **Application and limits**　Check an end-to-end path. A passing example leaves interactions untested.
- [R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　SpreadsheetBench 2 用业务数据覆盖表格生成、查错和可视化，经过领域人员标注与复核。 **课堂应用与边界**　验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。
  - SpreadsheetBench 2 uses expert-checked business tasks across generation, debugging and visualisation. **Application and limits**　Check values, formulas and charts separately. Offsetting errors can preserve a total.

---

<a id="tc16"></a>

## C16　小工具开发 · Building a utility

[本章目录 · Tasks](#tasks)　/　[原练习 · Original](CLASSICS.md#task-16)　/　[课程对读 · Courses](#courses)

**输入规范化 · Input normalization**　按约定把等价输入整理成一致形式。 Convert equivalent inputs into a consistent representation.

![输入规范化 · Input normalization — 按约定把等价输入整理成一致形式。 Convert equivalent inputs into a consistent representation.](../06-编程与数据/16-小工具开发/figures/16-02.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — Python 单元测试讲义 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 本题用“输入规范化”检查标准化前后的输入配对。
Turn expected function behaviour into repeatable tests, including exceptional inputs. For this exercise, use Input normalization to examine raw and normalised inputs.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 给出输入、标准化结果和原值的对照 | 输入前后多出空格 | 标准化前后的输入配对 |
| Show raw, normalised and retained values | Leading and trailing spaces | raw and normalised inputs |

**初阶 · Beginner**

> 我在做「小工具开发」。用一个虚构小例子教我什么是“输入规范化”。给出输入、标准化结果和原值的对照。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Building a utility. Teach me “Input normalization” with a small fictional example. Show raw, normalised and retained values. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「小工具开发」的输入规范化。A 版先这样做。给出输入、标准化结果和原值的对照。B 版只改这个条件——输入前后多出空格。把变化与不变量分列。提交标准化前后的输入配对。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Input normalization in Building a utility. Version A — Show raw, normalised and retained values. Change only this condition in B — Leading and trailing spaces. Compare what changes and what holds. Document raw and normalised inputs. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以软件工程师的视角评审「小工具开发」。材料为[脱敏样例、运行条件、预期行为]。本题要检查输入规范化。给出输入、标准化结果和原值的对照。先记录原判断，再引入情境“输入前后多出空格”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。给出最小可复现例子，标出输入与预期输出。重点复核标准化前后的输入配对。解释取舍时考虑这一点——空白有时是格式噪声，有时是有效字符。保留原值，才能追查哪次转换合并了不同输入。未实测的部分写成待验证假设。

> Review Building a utility in the role of the software engineer using fictional or redacted material. Use [Sanitized sample, environment and expected behavior]. Focus on Input normalization. Show raw, normalised and retained values. Record the initial decision before the change “Leading and trailing spaces”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Give a minimal example with inputs and expected results. Verify raw and normalised inputs. Justify your decision in light of this observation — Spaces can be noise or significant characters. Retain raw values to trace unintended collisions. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

空白有时是格式噪声，有时是有效字符。保留原值，才能追查哪次转换合并了不同输入。
Spaces can be noise or significant characters. Retain raw values to trace unintended collisions.

**方法借鉴 · Method transfer**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　/　[研究原文 · Source](https://arxiv.org/abs/2602.03462)

加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。 哪一点也适用于“输入前后多出空格”的情境？
Check an end-to-end path. A passing example leaves interactions untested. Which part transfers to the variation “Leading and trailing spaces”?


---

<a id="tc17"></a>

## C17　报错排查 · Debugging

[本章目录 · Tasks](#tasks)　/　[原练习 · Original](CLASSICS.md#task-17)　/　[课程对读 · Courses](#courses)

**最小可复现示例 · Minimal reproducible example · MRE**　仍能稳定触发同一问题的精简样例。 A reduced example that still triggers the issue.

![最小可复现示例 · Minimal reproducible example · MRE — 仍能稳定触发同一问题的精简样例。 A reduced example that still triggers the issue.](../06-编程与数据/17-报错排查/figures/17-06.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — Python 单元测试讲义 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 本题用“最小可复现示例”检查两种环境的版本、输入和输出。
Turn expected function behaviour into repeatable tests, including exceptional inputs. For this exercise, use Minimal reproducible example · MRE to examine versions, inputs and outcomes by environment.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 记录最小输入、版本及可见结果 | 问题只在另一环境出现 | 两种环境的版本、输入和输出 |
| Log minimal input, version and observed result | Only the second environment fails | versions, inputs and outcomes by environment |

**初阶 · Beginner**

> 我在做「报错排查」。用一个虚构小例子教我什么是“最小可复现示例”。记录最小输入、版本及可见结果。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Debugging. Teach me “Minimal reproducible example · MRE” with a small fictional example. Log minimal input, version and observed result. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「报错排查」的最小可复现示例。A 版先这样做。记录最小输入、版本及可见结果。B 版只改这个条件——问题只在另一环境出现。把变化与不变量分列。提交两种环境的版本、输入和输出。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Minimal reproducible example · MRE in Debugging. Version A — Log minimal input, version and observed result. Change only this condition in B — Only the second environment fails. Compare what changes and what holds. Document versions, inputs and outcomes by environment. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以软件工程师的视角评审「报错排查」。材料为[脱敏样例、运行条件、预期行为]。本题要检查最小可复现示例。记录最小输入、版本及可见结果。先记录原判断，再引入情境“问题只在另一环境出现”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。给出最小可复现例子，标出输入与预期输出。重点复核两种环境的版本、输入和输出。解释取舍时考虑这一点——在一个环境复现成功仍无法解释差异。固定输入、逐个核对版本，才能减少同时变化的因素。未实测的部分写成待验证假设。

> Review Debugging in the role of the software engineer using fictional or redacted material. Use [Sanitized sample, environment and expected behavior]. Focus on Minimal reproducible example · MRE. Log minimal input, version and observed result. Record the initial decision before the change “Only the second environment fails”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Give a minimal example with inputs and expected results. Verify versions, inputs and outcomes by environment. Justify your decision in light of this observation — One reproduction leaves the environment effect unresolved. Fix the input and compare versions one at a time. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

在一个环境复现成功仍无法解释差异。固定输入、逐个核对版本，才能减少同时变化的因素。
One reproduction leaves the environment effect unresolved. Fix the input and compare versions one at a time.

**方法借鉴 · Method transfer**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　/　[研究原文 · Source](https://arxiv.org/abs/2602.03462)

加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。 哪一点也适用于“问题只在另一环境出现”的情境？
Check an end-to-end path. A passing example leaves interactions untested. Which part transfers to the variation “Only the second environment fails”?


---

<a id="tc18"></a>

## C18　表格分析 · Table analysis

[本章目录 · Tasks](#tasks)　/　[原练习 · Original](CLASSICS.md#task-18)　/　[课程对读 · Courses](#courses)

**零分母 · Zero denominator**　分母为零时比率没有定义。 A ratio is undefined when its denominator is zero.

![零分母 · Zero denominator — 分母为零时比率没有定义。 A ratio is undefined when its denominator is zero.](../06-编程与数据/18-表格分析/figures/18-06.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“零分母”检查无样本与无事件的两组分母。
Link computation to inference, experiments and causal questions. For this exercise, use Zero denominator to examine denominators for no observations and no events.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把无定义和真实零值标成不同状态 | 某组分母为零 | 无样本与无事件的两组分母 |
| Label undefined and observed zero separately | One group has a zero denominator | denominators for no observations and no events |

**初阶 · Beginner**

> 我在做「表格分析」。用一个虚构小例子教我什么是“零分母”。把无定义和真实零值标成不同状态。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Table analysis. Teach me “Zero denominator” with a small fictional example. Label undefined and observed zero separately. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「表格分析」的零分母。A 版先这样做。把无定义和真实零值标成不同状态。B 版只改这个条件——某组分母为零。把变化与不变量分列。提交无样本与无事件的两组分母。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Zero denominator in Table analysis. Version A — Label undefined and observed zero separately. Change only this condition in B — One group has a zero denominator. Compare what changes and what holds. Document denominators for no observations and no events. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以数据分析师的视角评审「表格分析」。材料为[字段说明、匿名样本、观察期]。本题要检查零分母。把无定义和真实零值标成不同状态。先记录原判断，再引入情境“某组分母为零”。先写可比条件，再用一个边界样本复核。若趋势反转，指出哪条记录能区分真实变化和计算偏差。用几行数据示范计算，说明每行代表什么。重点复核无样本与无事件的两组分母。解释取舍时考虑这一点——没有符合条件的样本与有样本但事件为零回答不同问题。填成同一个零会扭曲排序。未实测的部分写成待验证假设。

> Review Table analysis in the role of the data analyst using fictional or redacted material. Use [Data dictionary, anonymized sample and period]. Focus on Zero denominator. Label undefined and observed zero separately. Record the initial decision before the change “One group has a zero denominator”. Declare comparability conditions and check one boundary case. If the trend reverses, identify a record separating a real change from a calculation artefact. Work a small example and state what each row represents. Verify denominators for no observations and no events. Justify your decision in light of this observation — An empty population and zero events among eligible cases answer different questions. Coding both as zero distorts ranking. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

没有符合条件的样本与有样本但事件为零回答不同问题。填成同一个零会扭曲排序。
An empty population and zero events among eligible cases answer different questions. Coding both as zero distorts ranking.

**方法借鉴 · Method transfer**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　/　[研究原文 · Source](https://arxiv.org/abs/2606.29955)

验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。 哪一点也适用于“某组分母为零”的情境？
Check values, formulas and charts separately. Offsetting errors can preserve a total. Which part transfers to the variation “One group has a zero denominator”?


---

<a id="t06-01"></a>

## 06.01　读懂陌生代码库 · Codebase walkthroughs

[本章目录 · Tasks](#tasks)　/　[原课中文](06.md#zh-06-01) · [Original EN](06.md#en-06-01)　/　[课程对读 · Courses](#courses)

**入口点 · Entry point**　程序启动时最先执行的函数或文件。 The function or file executed first at startup.

![入口点 · Entry point — 程序启动时最先执行的函数或文件。 The function or file executed first at startup.](figures/06-01.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — Python 单元测试讲义 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 本题用“入口点”检查实际解析的入口路径。
Turn expected function behaviour into repeatable tests, including exceptional inputs. For this exercise, use Entry point to examine resolved entry path.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 从 main 函数或路由注册处开始读起 | 从另一目录启动 | 实际解析的入口路径 |
| Start reading from the main function or route registration | Launch from another folder | resolved entry path |

**初阶 · Beginner**

> 我在做「读懂陌生代码库」。用一个虚构小例子教我什么是“入口点”。从 main 函数或路由注册处开始读起。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Codebase walkthroughs. Teach me “Entry point” with a small fictional example. Start reading from the main function or route registration. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「读懂陌生代码库」的入口点。A 版先这样做。从 main 函数或路由注册处开始读起。B 版只改这个条件——从另一目录启动。把变化与不变量分列。提交实际解析的入口路径。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Entry point in Codebase walkthroughs. Version A — Start reading from the main function or route registration. Change only this condition in B — Launch from another folder. Compare what changes and what holds. Document resolved entry path. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以软件工程师的视角评审「读懂陌生代码库」。材料为[脱敏样例、运行条件、预期行为]。本题要检查入口点。从 main 函数或路由注册处开始读起。先记录原判断，再引入情境“从另一目录启动”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。给出最小可复现例子，标出输入与预期输出。重点复核实际解析的入口路径。解释取舍时考虑这一点——跳过入口直接看工具函数会漏掉初始化顺序。未实测的部分写成待验证假设。

> Review Codebase walkthroughs in the role of the software engineer using fictional or redacted material. Use [Sanitized sample, environment and expected behavior]. Focus on Entry point. Start reading from the main function or route registration. Record the initial decision before the change “Launch from another folder”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Give a minimal example with inputs and expected results. Verify resolved entry path. Justify your decision in light of this observation — Skipping the entry misses initialization order. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

跳过入口直接看工具函数会漏掉初始化顺序。
Skipping the entry misses initialization order.

**方法借鉴 · Method transfer**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　/　[研究原文 · Source](https://arxiv.org/abs/2602.03462)

加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。 哪一点也适用于“从另一目录启动”的情境？
Check an end-to-end path. A passing example leaves interactions untested. Which part transfers to the variation “Launch from another folder”?


---

<a id="t06-02"></a>

## 06.02　算法讲解与复杂度比较 · Algorithm comparisons

[本章目录 · Tasks](#tasks)　/　[原课中文](06.md#zh-06-02) · [Original EN](06.md#en-06-02)　/　[课程对读 · Courses](#courses)

**时间复杂度 · Time complexity**　输入规模增长时运行步数的增长趋势。 How operation count grows with input size.

![时间复杂度 · Time complexity — 输入规模增长时运行步数的增长趋势。 How operation count grows with input size.](figures/06-02.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — Python 单元测试讲义 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 本题用“时间复杂度”检查规模与操作次数比。
Turn expected function behaviour into repeatable tests, including exceptional inputs. For this exercise, use Time complexity to examine input and operation ratios.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 分别统计输入翻倍后两种实现的主要操作次数，解释增长阶 | 输入扩大十倍 | 规模与操作次数比 |
| Count dominant operations when input doubles in two implementations and explain the growth order | Input grows tenfold | input and operation ratios |

**初阶 · Beginner**

> 我在做「算法讲解与复杂度比较」。用一个虚构小例子教我什么是“时间复杂度”。分别统计输入翻倍后两种实现的主要操作次数，解释增长阶。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Algorithm comparisons. Teach me “Time complexity” with a small fictional example. Count dominant operations when input doubles in two implementations and explain the growth order. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「算法讲解与复杂度比较」的时间复杂度。A 版先这样做。分别统计输入翻倍后两种实现的主要操作次数，解释增长阶。B 版只改这个条件——输入扩大十倍。把变化与不变量分列。提交规模与操作次数比。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Time complexity in Algorithm comparisons. Version A — Count dominant operations when input doubles in two implementations and explain the growth order. Change only this condition in B — Input grows tenfold. Compare what changes and what holds. Document input and operation ratios. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以软件工程师的视角评审「算法讲解与复杂度比较」。材料为[脱敏样例、运行条件、预期行为]。本题要检查时间复杂度。分别统计输入翻倍后两种实现的主要操作次数，解释增长阶。先记录原判断，再引入情境“输入扩大十倍”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。给出最小可复现例子，标出输入与预期输出。重点复核规模与操作次数比。解释取舍时考虑这一点——只看常数忽略阶数会在大数据量下误判性能。未实测的部分写成待验证假设。

> Review Algorithm comparisons in the role of the software engineer using fictional or redacted material. Use [Sanitized sample, environment and expected behavior]. Focus on Time complexity. Count dominant operations when input doubles in two implementations and explain the growth order. Record the initial decision before the change “Input grows tenfold”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Give a minimal example with inputs and expected results. Verify input and operation ratios. Justify your decision in light of this observation — Ignoring growth class misjudges performance at scale. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只看常数忽略阶数会在大数据量下误判性能。
Ignoring growth class misjudges performance at scale.

**方法借鉴 · Method transfer**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　/　[研究原文 · Source](https://arxiv.org/abs/2602.03462)

加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。 哪一点也适用于“输入扩大十倍”的情境？
Check an end-to-end path. A passing example leaves interactions untested. Which part transfers to the variation “Input grows tenfold”?


---

<a id="t06-03"></a>

## 06.03　网站前端开发 · Web front ends

[本章目录 · Tasks](#tasks)　/　[原课中文](06.md#zh-06-03) · [Original EN](06.md#en-06-03)　/　[课程对读 · Courses](#courses)

**响应式断点 · Responsive breakpoint**　布局切换的视口宽度阈值。 Viewport width threshold where layout changes.

![响应式断点 · Responsive breakpoint — 布局切换的视口宽度阈值。 Viewport width threshold where layout changes.](figures/06-03.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — Python 单元测试讲义 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 本题用“响应式断点”检查断点两侧布局截图。
Turn expected function behaviour into repeatable tests, including exceptional inputs. For this exercise, use Responsive breakpoint to examine layouts across the breakpoint.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在媒体查询里设置最小宽度触发重排 | 屏宽少一像素 | 断点两侧布局截图 |
| Set min-width in media queries to trigger reflow | One pixel narrower | layouts across the breakpoint |

**初阶 · Beginner**

> 我在做「网站前端开发」。用一个虚构小例子教我什么是“响应式断点”。在媒体查询里设置最小宽度触发重排。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Web front ends. Teach me “Responsive breakpoint” with a small fictional example. Set min-width in media queries to trigger reflow. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「网站前端开发」的响应式断点。A 版先这样做。在媒体查询里设置最小宽度触发重排。B 版只改这个条件——屏宽少一像素。把变化与不变量分列。提交断点两侧布局截图。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Responsive breakpoint in Web front ends. Version A — Set min-width in media queries to trigger reflow. Change only this condition in B — One pixel narrower. Compare what changes and what holds. Document layouts across the breakpoint. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以软件工程师的视角评审「网站前端开发」。材料为[脱敏样例、运行条件、预期行为]。本题要检查响应式断点。在媒体查询里设置最小宽度触发重排。先记录原判断，再引入情境“屏宽少一像素”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。给出最小可复现例子，标出输入与预期输出。重点复核断点两侧布局截图。解释取舍时考虑这一点——断点缺失会让窄屏内容溢出容器。未实测的部分写成待验证假设。

> Review Web front ends in the role of the software engineer using fictional or redacted material. Use [Sanitized sample, environment and expected behavior]. Focus on Responsive breakpoint. Set min-width in media queries to trigger reflow. Record the initial decision before the change “One pixel narrower”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Give a minimal example with inputs and expected results. Verify layouts across the breakpoint. Justify your decision in light of this observation — Missing breakpoints let content overflow on narrow screens. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

断点缺失会让窄屏内容溢出容器。
Missing breakpoints let content overflow on narrow screens.

**方法借鉴 · Method transfer**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　/　[研究原文 · Source](https://arxiv.org/abs/2602.03462)

加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。 哪一点也适用于“屏宽少一像素”的情境？
Check an end-to-end path. A passing example leaves interactions untested. Which part transfers to the variation “One pixel narrower”?


---

<a id="t06-04"></a>

## 06.04　后端服务与接口设计 · Back ends and APIs

[本章目录 · Tasks](#tasks)　/　[原课中文](06.md#zh-06-04) · [Original EN](06.md#en-06-04)　/　[课程对读 · Courses](#courses)

**幂等性 · Idempotency**　同一请求重复发送产生相同结果。 Repeating a request yields the same result.

![幂等性 · Idempotency — 同一请求重复发送产生相同结果。 Repeating a request yields the same result.](figures/06-04.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — Python 单元测试讲义 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 本题用“幂等性”检查重放后的新增记录数。
Turn expected function behaviour into repeatable tests, including exceptional inputs. For this exercise, use Idempotency to examine new records after replay.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 给写操作加唯一键防止重复提交 | 同一请求重放 | 重放后的新增记录数 |
| Add unique keys to writes to prevent duplicate submissions | Replay a request | new records after replay |

**初阶 · Beginner**

> 我在做「后端服务与接口设计」。用一个虚构小例子教我什么是“幂等性”。给写操作加唯一键防止重复提交。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Back ends and APIs. Teach me “Idempotency” with a small fictional example. Add unique keys to writes to prevent duplicate submissions. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「后端服务与接口设计」的幂等性。A 版先这样做。给写操作加唯一键防止重复提交。B 版只改这个条件——同一请求重放。把变化与不变量分列。提交重放后的新增记录数。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Idempotency in Back ends and APIs. Version A — Add unique keys to writes to prevent duplicate submissions. Change only this condition in B — Replay a request. Compare what changes and what holds. Document new records after replay. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以软件工程师的视角评审「后端服务与接口设计」。材料为[脱敏样例、运行条件、预期行为]。本题要检查幂等性。给写操作加唯一键防止重复提交。先记录原判断，再引入情境“同一请求重放”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。给出最小可复现例子，标出输入与预期输出。重点复核重放后的新增记录数。解释取舍时考虑这一点——网络重试造成重复扣款或重复记录。未实测的部分写成待验证假设。

> Review Back ends and APIs in the role of the software engineer using fictional or redacted material. Use [Sanitized sample, environment and expected behavior]. Focus on Idempotency. Add unique keys to writes to prevent duplicate submissions. Record the initial decision before the change “Replay a request”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Give a minimal example with inputs and expected results. Verify new records after replay. Justify your decision in light of this observation — Network retries cause duplicate charges or records. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

网络重试造成重复扣款或重复记录。
Network retries cause duplicate charges or records.

**方法借鉴 · Method transfer**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　/　[研究原文 · Source](https://arxiv.org/abs/2602.03462)

加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。 哪一点也适用于“同一请求重放”的情境？
Check an end-to-end path. A passing example leaves interactions untested. Which part transfers to the variation “Replay a request”?


---

<a id="t06-05"></a>

## 06.05　移动应用开发 · Mobile apps

[本章目录 · Tasks](#tasks)　/　[原课中文](06.md#zh-06-05) · [Original EN](06.md#en-06-05)　/　[课程对读 · Courses](#courses)

**生命周期钩子 · Lifecycle hook**　组件创建更新销毁时的回调时机。 Callback timing during component creation update and teardown.

![生命周期钩子 · Lifecycle hook — 组件创建更新销毁时的回调时机。 Callback timing during component creation update and teardown.](figures/06-05.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — Python 单元测试讲义 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 本题用“生命周期钩子”检查卸载与响应先后顺序。
Turn expected function behaviour into repeatable tests, including exceptional inputs. For this exercise, use Lifecycle hook to examine unmount and response order.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 标出移动应用进入后台和恢复时保存与重读草稿的位置 | 组件卸载后才返回 | 卸载与响应先后顺序 |
| Mark where the app saves and restores a draft across background and resume events | Response after unmount | unmount and response order |

**初阶 · Beginner**

> 我在做「移动应用开发」。用一个虚构小例子教我什么是“生命周期钩子”。标出移动应用进入后台和恢复时保存与重读草稿的位置。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Mobile apps. Teach me “Lifecycle hook” with a small fictional example. Mark where the app saves and restores a draft across background and resume events. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「移动应用开发」的生命周期钩子。A 版先这样做。标出移动应用进入后台和恢复时保存与重读草稿的位置。B 版只改这个条件——组件卸载后才返回。把变化与不变量分列。提交卸载与响应先后顺序。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Lifecycle hook in Mobile apps. Version A — Mark where the app saves and restores a draft across background and resume events. Change only this condition in B — Response after unmount. Compare what changes and what holds. Document unmount and response order. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以软件工程师的视角评审「移动应用开发」。材料为[脱敏样例、运行条件、预期行为]。本题要检查生命周期钩子。标出移动应用进入后台和恢复时保存与重读草稿的位置。先记录原判断，再引入情境“组件卸载后才返回”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。给出最小可复现例子，标出输入与预期输出。重点复核卸载与响应先后顺序。解释取舍时考虑这一点——过早读取未布局元素会得到零宽高。未实测的部分写成待验证假设。

> Review Mobile apps in the role of the software engineer using fictional or redacted material. Use [Sanitized sample, environment and expected behavior]. Focus on Lifecycle hook. Mark where the app saves and restores a draft across background and resume events. Record the initial decision before the change “Response after unmount”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Give a minimal example with inputs and expected results. Verify unmount and response order. Justify your decision in light of this observation — Reading unmounted elements returns zero dimensions. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

过早读取未布局元素会得到零宽高。
Reading unmounted elements returns zero dimensions.

**方法借鉴 · Method transfer**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　/　[研究原文 · Source](https://arxiv.org/abs/2602.03462)

加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。 哪一点也适用于“组件卸载后才返回”的情境？
Check an end-to-end path. A passing example leaves interactions untested. Which part transfers to the variation “Response after unmount”?


---

<a id="t06-06"></a>

## 06.06　桌面应用与跨平台打包 · Desktop apps and packaging

[本章目录 · Tasks](#tasks)　/　[原课中文](06.md#zh-06-06) · [Original EN](06.md#en-06-06)　/　[课程对读 · Courses](#courses)

**运行时依赖 · Runtime dependency**　程序启动或工作时需要的外部组件。 An external component required while an application runs.

![运行时依赖 · Runtime dependency — 程序启动或工作时需要的外部组件。 An external component required while an application runs.](figures/06-06.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — Python 单元测试讲义 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 本题用“运行时依赖”检查不可用功能和降级提示。
Turn expected function behaviour into repeatable tests, including exceptional inputs. For this exercise, use Runtime dependency to examine disabled feature and fallback.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 列出每个目标系统所需的运行库和资源，设计干净环境启动测试 | 缺少可选依赖 | 不可用功能和降级提示 |
| List runtimes and assets per platform and design a clean-environment launch test | Optional dependency absent | disabled feature and fallback |

**初阶 · Beginner**

> 我在做「桌面应用与跨平台打包」。用一个虚构小例子教我什么是“运行时依赖”。列出每个目标系统所需的运行库和资源，设计干净环境启动测试。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Desktop apps and packaging. Teach me “Runtime dependency” with a small fictional example. List runtimes and assets per platform and design a clean-environment launch test. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「桌面应用与跨平台打包」的运行时依赖。A 版先这样做。列出每个目标系统所需的运行库和资源，设计干净环境启动测试。B 版只改这个条件——缺少可选依赖。把变化与不变量分列。提交不可用功能和降级提示。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Runtime dependency in Desktop apps and packaging. Version A — List runtimes and assets per platform and design a clean-environment launch test. Change only this condition in B — Optional dependency absent. Compare what changes and what holds. Document disabled feature and fallback. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以软件工程师的视角评审「桌面应用与跨平台打包」。材料为[脱敏样例、运行条件、预期行为]。本题要检查运行时依赖。列出每个目标系统所需的运行库和资源，设计干净环境启动测试。先记录原判断，再引入情境“缺少可选依赖”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。给出最小可复现例子，标出输入与预期输出。重点复核不可用功能和降级提示。解释取舍时考虑这一点——开发机上已有的组件可能让漏打包的问题暂时不出现。未实测的部分写成待验证假设。

> Review Desktop apps and packaging in the role of the software engineer using fictional or redacted material. Use [Sanitized sample, environment and expected behavior]. Focus on Runtime dependency. List runtimes and assets per platform and design a clean-environment launch test. Record the initial decision before the change “Optional dependency absent”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Give a minimal example with inputs and expected results. Verify disabled feature and fallback. Justify your decision in light of this observation — Preinstalled components can hide packaging omissions. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

开发机上已有的组件可能让漏打包的问题暂时不出现。
Preinstalled components can hide packaging omissions.

**方法借鉴 · Method transfer**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　/　[研究原文 · Source](https://arxiv.org/abs/2602.03462)

加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。 哪一点也适用于“缺少可选依赖”的情境？
Check an end-to-end path. A passing example leaves interactions untested. Which part transfers to the variation “Optional dependency absent”?


---

<a id="t06-07"></a>

## 06.07　小程序与浏览器扩展 · Mini apps and browser extensions

[本章目录 · Tasks](#tasks)　/　[原课中文](06.md#zh-06-07) · [Original EN](06.md#en-06-07)　/　[课程对读 · Courses](#courses)

**最小权限原则 · Least privilege**　只授予当前任务必需的访问范围。 Granting only the access a task needs.

![最小权限原则 · Least privilege — 只授予当前任务必需的访问范围。 Granting only the access a task needs.](figures/06-07.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — Python 单元测试讲义 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 本题用“最小权限原则”检查读权限下应停止的写入。
Turn expected function behaviour into repeatable tests, including exceptional inputs. For this exercise, use Least privilege to examine write blocked by read-only access.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 将每个功能与申请的权限对应，标记可移除项 | 只授予读取权限 | 读权限下应停止的写入 |
| Map each feature to requested permissions and flag unnecessary ones | Read-only access | write blocked by read-only access |

**初阶 · Beginner**

> 我在做「小程序与浏览器扩展」。用一个虚构小例子教我什么是“最小权限原则”。将每个功能与申请的权限对应，标记可移除项。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Mini apps and browser extensions. Teach me “Least privilege” with a small fictional example. Map each feature to requested permissions and flag unnecessary ones. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「小程序与浏览器扩展」的最小权限原则。A 版先这样做。将每个功能与申请的权限对应，标记可移除项。B 版只改这个条件——只授予读取权限。把变化与不变量分列。提交读权限下应停止的写入。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Least privilege in Mini apps and browser extensions. Version A — Map each feature to requested permissions and flag unnecessary ones. Change only this condition in B — Read-only access. Compare what changes and what holds. Document write blocked by read-only access. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以软件工程师的视角评审「小程序与浏览器扩展」。材料为[脱敏样例、运行条件、预期行为]。本题要检查最小权限原则。将每个功能与申请的权限对应，标记可移除项。先记录原判断，再引入情境“只授予读取权限”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。给出最小可复现例子，标出输入与预期输出。重点复核读权限下应停止的写入。解释取舍时考虑这一点——无关权限会让操作失误影响更大范围。未实测的部分写成待验证假设。

> Review Mini apps and browser extensions in the role of the software engineer using fictional or redacted material. Use [Sanitized sample, environment and expected behavior]. Focus on Least privilege. Map each feature to requested permissions and flag unnecessary ones. Record the initial decision before the change “Read-only access”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Give a minimal example with inputs and expected results. Verify write blocked by read-only access. Justify your decision in light of this observation — Unneeded access widens the effects of mistakes. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

无关权限会让操作失误影响更大范围。
Unneeded access widens the effects of mistakes.

**方法借鉴 · Method transfer**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　/　[研究原文 · Source](https://arxiv.org/abs/2602.03462)

加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。 哪一点也适用于“只授予读取权限”的情境？
Check an end-to-end path. A passing example leaves interactions untested. Which part transfers to the variation “Read-only access”?


---

<a id="t06-08"></a>

## 06.08　数据库建模与迁移 · Database modeling and migrations

[本章目录 · Tasks](#tasks)　/　[原课中文](06.md#zh-06-08) · [Original EN](06.md#en-06-08)　/　[课程对读 · Courses](#courses)

**外键约束 · Foreign key constraint**　强制子表引用值必须存在于父表。 Enforcing child table references exist in parent table.

![外键约束 · Foreign key constraint — 强制子表引用值必须存在于父表。 Enforcing child table references exist in parent table.](figures/06-08.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — Python 单元测试讲义 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 本题用“外键约束”检查缺失的父键列表。
Turn expected function behaviour into repeatable tests, including exceptional inputs. For this exercise, use Foreign key constraint to examine unmatched parent keys.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用订单和顾客的示例核对引用关系，列出找不到父记录的行，勿修改数据 | 父记录不存在 | 缺失的父键列表 |
| Use a sample of orders and customers to find missing parent rows without changing data | Parent record missing | unmatched parent keys |

**初阶 · Beginner**

> 我在做「数据库建模与迁移」。用一个虚构小例子教我什么是“外键约束”。用订单和顾客的示例核对引用关系，列出找不到父记录的行，勿修改数据。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Database modeling and migrations. Teach me “Foreign key constraint” with a small fictional example. Use a sample of orders and customers to find missing parent rows without changing data. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「数据库建模与迁移」的外键约束。A 版先这样做。用订单和顾客的示例核对引用关系，列出找不到父记录的行，勿修改数据。B 版只改这个条件——父记录不存在。把变化与不变量分列。提交缺失的父键列表。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Foreign key constraint in Database modeling and migrations. Version A — Use a sample of orders and customers to find missing parent rows without changing data. Change only this condition in B — Parent record missing. Compare what changes and what holds. Document unmatched parent keys. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以软件工程师的视角评审「数据库建模与迁移」。材料为[脱敏样例、运行条件、预期行为]。本题要检查外键约束。用订单和顾客的示例核对引用关系，列出找不到父记录的行，勿修改数据。先记录原判断，再引入情境“父记录不存在”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。给出最小可复现例子，标出输入与预期输出。重点复核缺失的父键列表。解释取舍时考虑这一点——迁移时漏掉父记录会使订单失去可追溯的归属。未实测的部分写成待验证假设。

> Review Database modeling and migrations in the role of the software engineer using fictional or redacted material. Use [Sanitized sample, environment and expected behavior]. Focus on Foreign key constraint. Use a sample of orders and customers to find missing parent rows without changing data. Record the initial decision before the change “Parent record missing”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Give a minimal example with inputs and expected results. Verify unmatched parent keys. Justify your decision in light of this observation — A missing parent record can make orders impossible to trace. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

迁移时漏掉父记录会使订单失去可追溯的归属。
A missing parent record can make orders impossible to trace.

**方法借鉴 · Method transfer**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　/　[研究原文 · Source](https://arxiv.org/abs/2602.03462)

加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。 哪一点也适用于“父记录不存在”的情境？
Check an end-to-end path. A passing example leaves interactions untested. Which part transfers to the variation “Parent record missing”?


---

<a id="t06-09"></a>

## 06.09　SQL 查询与结果核对 · SQL queries and result checks

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C570　企业自然语言查数助手 · Conversational analytics](prompts/cases-04.md#c570)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-04.md#c570)

> 依据[表结构和业务问题]先反问统计粒度，再写只读查询。用一单三行明细演示如何避免重复计数。
>
> Using [schema and business question], clarify what to count before writing a read-only query. Use one order with three line items to show how to avoid double counting.

[本章目录 · Tasks](#tasks)　/　[原课中文](06.md#zh-06-09) · [Original EN](06.md#en-06-09)　/　[课程对读 · Courses](#courses)

**关联基数 · Join cardinality**　连接键在两侧各自对应多少行。 The number of rows matching a key on each side of a join.

![关联基数 · Join cardinality — 连接键在两侧各自对应多少行。 The number of rows matching a key on each side of a join.](figures/06-09.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“关联基数”检查订单匹配行数与按单总额。
Link computation to inference, experiments and causal questions. For this exercise, use Join cardinality to examine row counts and order-level totals.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用一笔订单与两条明细演示连表，比较关联前后的订单总额 | 一单对应三条明细 | 订单匹配行数与按单总额 |
| Join a single order to two items and compare order totals before and after the join | Three lines per order | row counts and order-level totals |

**初阶 · Beginner**

> 我在做「SQL 查询与结果核对」。用一个虚构小例子教我什么是“关联基数”。用一笔订单与两条明细演示连表，比较关联前后的订单总额。指出新手最容易看错的一处，用一句话教我检查。

> I am working on SQL queries and result checks. Teach me “Join cardinality” with a small fictional example. Join a single order to two items and compare order totals before and after the join. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「SQL 查询与结果核对」的关联基数。A 版先这样做。用一笔订单与两条明细演示连表，比较关联前后的订单总额。B 版只改这个条件——一单对应三条明细。把变化与不变量分列。提交订单匹配行数与按单总额。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Join cardinality in SQL queries and result checks. Version A — Join a single order to two items and compare order totals before and after the join. Change only this condition in B — Three lines per order. Compare what changes and what holds. Document row counts and order-level totals. Explain how to verify missing evidence.

**高阶 · Advanced**

> 请审阅订单汇总。虚构订单 O1 为 120 元，O2 也是 120 元，各有两条明细。把 O1 改为三条明细，订单金额不变。画出关联后的行，用订单键分别核对行数和总额，比较直接求和、按金额去重、先按订单聚合的结果。解释为什么前两种算法可能一高一低，再给一条可重复的验收断言。只做纸面推演。

> Review an order total on paper. Fictional O1 and O2 are each worth 120 and each starts with two lines. Give O1 a third line without changing its value. Draw joined rows. Check counts and totals by order key. Compare a raw sum, a distinct-value sum and aggregation at order grain. Explain why the first two can err in opposite directions and state a repeatable acceptance assertion.

**专业人士为什么这样做 · Why professionals do this**

若两行都保留了整单金额，直接相加会把同一笔销售算两次。先确定每行代表什么，再查一对多匹配。用几行样本验证汇总前后的金额。
Summing an order total repeated on two item rows counts the same sale twice. Define row grain and check one-to-many matches. Reconcile a small sample before and after the join.

**方法借鉴 · Method transfer**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　/　[研究原文 · Source](https://arxiv.org/abs/2606.29955)

验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。 哪一点也适用于“一单对应三条明细”的情境？
Check values, formulas and charts separately. Offsetting errors can preserve a total. Which part transfers to the variation “Three lines per order”?


---

<a id="t06-10"></a>

## 06.10　批量文件处理脚本 · Batch file scripts

[本章目录 · Tasks](#tasks)　/　[原课中文](06.md#zh-06-10) · [Original EN](06.md#en-06-10)　/　[课程对读 · Courses](#courses)

**原子写入 · Atomic write**　先写临时文件再改名覆盖目标。 Write temp file then rename over target.

![原子写入 · Atomic write — 先写临时文件再改名覆盖目标。 Write temp file then rename over target.](figures/06-10.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — Python 单元测试讲义 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 本题用“原子写入”检查中断后保留的完整版本。
Turn expected function behaviour into repeatable tests, including exceptional inputs. For this exercise, use Atomic write to examine intact version after interruption.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在同一文件系统用临时副本验证写入内容，在沙盒中演示原子替换 | 模拟写入中断 | 中断后保留的完整版本 |
| Verify a temporary copy on the same file system and demonstrate atomic replacement in a sandbox | Mock interrupted write | intact version after interruption |

**初阶 · Beginner**

> 我在做「批量文件处理脚本」。用一个虚构小例子教我什么是“原子写入”。在同一文件系统用临时副本验证写入内容，在沙盒中演示原子替换。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Batch file scripts. Teach me “Atomic write” with a small fictional example. Verify a temporary copy on the same file system and demonstrate atomic replacement in a sandbox. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「批量文件处理脚本」的原子写入。A 版先这样做。在同一文件系统用临时副本验证写入内容，在沙盒中演示原子替换。B 版只改这个条件——模拟写入中断。把变化与不变量分列。提交中断后保留的完整版本。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Atomic write in Batch file scripts. Version A — Verify a temporary copy on the same file system and demonstrate atomic replacement in a sandbox. Change only this condition in B — Mock interrupted write. Compare what changes and what holds. Document intact version after interruption. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以软件工程师的视角评审「批量文件处理脚本」。材料为[脱敏样例、运行条件、预期行为]。本题要检查原子写入。在同一文件系统用临时副本验证写入内容，在沙盒中演示原子替换。先记录原判断，再引入情境“模拟写入中断”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。给出最小可复现例子，标出输入与预期输出。重点复核中断后保留的完整版本。解释取舍时考虑这一点——中途崩溃留下半截文件污染下次批处理。未实测的部分写成待验证假设。

> Review Batch file scripts in the role of the software engineer using fictional or redacted material. Use [Sanitized sample, environment and expected behavior]. Focus on Atomic write. Verify a temporary copy on the same file system and demonstrate atomic replacement in a sandbox. Record the initial decision before the change “Mock interrupted write”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Give a minimal example with inputs and expected results. Verify intact version after interruption. Justify your decision in light of this observation — Crash mid-write leaves partial files corrupting next run. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

中途崩溃留下半截文件污染下次批处理。
Crash mid-write leaves partial files corrupting next run.

**方法借鉴 · Method transfer**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　/　[研究原文 · Source](https://arxiv.org/abs/2602.03462)

加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。 哪一点也适用于“模拟写入中断”的情境？
Check an end-to-end path. A passing example leaves interactions untested. Which part transfers to the variation “Mock interrupted write”?


---

<a id="t06-11"></a>

## 06.11　代码审查与重构 · Code reviews and refactoring

**[加练 M050　给旧代码改名还要保持行为 · Rename without behavior changes · Practice](fieldbook/practice-08.md#m050)**

> 用[重构前后代码]列对外接口、边界输入和输出不变量，指出最小回归检查。

> Compare [before and after code] for public interfaces, boundary inputs and output invariants. Give minimal regression checks.

[本章目录 · Tasks](#tasks)　/　[原课中文](06.md#zh-06-11) · [Original EN](06.md#en-06-11)　/　[课程对读 · Courses](#courses)

**圈复杂度 · Cyclomatic complexity**　分支路径数量的度量指标。 Metric counting independent branch paths.

![圈复杂度 · Cyclomatic complexity — 分支路径数量的度量指标。 Metric counting independent branch paths.](figures/06-11.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — Python 单元测试讲义 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 本题用“圈复杂度”检查新增独立判断分支数。
Turn expected function behaviour into repeatable tests, including exceptional inputs. For this exercise, use Cyclomatic complexity to examine new independent branches.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 对超过阈值的函数拆成小函数降低分支 | 新增一层嵌套 | 新增独立判断分支数 |
| Split functions exceeding thresholds into smaller ones | Extra nesting level | new independent branches |

**初阶 · Beginner**

> 我在做「代码审查与重构」。用一个虚构小例子教我什么是“圈复杂度”。对超过阈值的函数拆成小函数降低分支。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Code reviews and refactoring. Teach me “Cyclomatic complexity” with a small fictional example. Split functions exceeding thresholds into smaller ones. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「代码审查与重构」的圈复杂度。A 版先这样做。对超过阈值的函数拆成小函数降低分支。B 版只改这个条件——新增一层嵌套。把变化与不变量分列。提交新增独立判断分支数。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Cyclomatic complexity in Code reviews and refactoring. Version A — Split functions exceeding thresholds into smaller ones. Change only this condition in B — Extra nesting level. Compare what changes and what holds. Document new independent branches. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以软件工程师的视角评审「代码审查与重构」。材料为[脱敏样例、运行条件、预期行为]。本题要检查圈复杂度。对超过阈值的函数拆成小函数降低分支。先记录原判断，再引入情境“新增一层嵌套”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。给出最小可复现例子，标出输入与预期输出。重点复核新增独立判断分支数。解释取舍时考虑这一点——高复杂度函数难以穷举测试容易藏 bug。未实测的部分写成待验证假设。

> Review Code reviews and refactoring in the role of the software engineer using fictional or redacted material. Use [Sanitized sample, environment and expected behavior]. Focus on Cyclomatic complexity. Split functions exceeding thresholds into smaller ones. Record the initial decision before the change “Extra nesting level”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Give a minimal example with inputs and expected results. Verify new independent branches. Justify your decision in light of this observation — High-complexity functions hide bugs hard to test exhaustively. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

高复杂度函数难以穷举测试容易藏 bug。
High-complexity functions hide bugs hard to test exhaustively.

**方法借鉴 · Method transfer**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　/　[研究原文 · Source](https://arxiv.org/abs/2602.03462)

加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。 哪一点也适用于“新增一层嵌套”的情境？
Check an end-to-end path. A passing example leaves interactions untested. Which part transfers to the variation “Extra nesting level”?


---

<a id="t06-12"></a>

## 06.12　测试设计与回归用例 · Test planning and regression suites

**[加练 M045　把失败例子缩到最小 · Minimize a failing input · Practice](fieldbook/practice-08.md#m045)**

> 从[有问题的示例文档]每次去掉一部分，按同一失败判据复测。输出最小可复现样例和还没确认能否删除的片段。

> Reduce [failing document] one part at a time under the same failure test. Return a minimal reproducer and any untested removals.

[本章目录 · Tasks](#tasks)　/　[原课中文](06.md#zh-06-12) · [Original EN](06.md#en-06-12)　/　[课程对读 · Courses](#courses)

**边界条件 · Edge case**　输入处于极值或空集时的行为。 Behavior when inputs hit extremes or empty sets.

![边界条件 · Edge case — 输入处于极值或空集时的行为。 Behavior when inputs hit extremes or empty sets.](figures/06-12.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — Python 单元测试讲义 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 本题用“边界条件”检查空输入的预期返回值。
Turn expected function behaviour into repeatable tests, including exceptional inputs. For this exercise, use Edge case to examine expected empty result.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 为空列表和单元素各写一条断言 | 输入为空集 | 空输入的预期返回值 |
| Write assertions for empty list and single element | Empty input set | expected empty result |

**初阶 · Beginner**

> 我在做「测试设计与回归用例」。用一个虚构小例子教我什么是“边界条件”。为空列表和单元素各写一条断言。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Test planning and regression suites. Teach me “Edge case” with a small fictional example. Write assertions for empty list and single element. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「测试设计与回归用例」的边界条件。A 版先这样做。为空列表和单元素各写一条断言。B 版只改这个条件——输入为空集。把变化与不变量分列。提交空输入的预期返回值。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Edge case in Test planning and regression suites. Version A — Write assertions for empty list and single element. Change only this condition in B — Empty input set. Compare what changes and what holds. Document expected empty result. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以软件工程师的视角评审「测试设计与回归用例」。材料为[脱敏样例、运行条件、预期行为]。本题要检查边界条件。为空列表和单元素各写一条断言。先记录原判断，再引入情境“输入为空集”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。给出最小可复现例子，标出输入与预期输出。重点复核空输入的预期返回值。解释取舍时考虑这一点——只测正常路径上线后空数据直接报错。未实测的部分写成待验证假设。

> Review Test planning and regression suites in the role of the software engineer using fictional or redacted material. Use [Sanitized sample, environment and expected behavior]. Focus on Edge case. Write assertions for empty list and single element. Record the initial decision before the change “Empty input set”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Give a minimal example with inputs and expected results. Verify expected empty result. Justify your decision in light of this observation — Testing only normal paths breaks on empty production data. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只测正常路径上线后空数据直接报错。
Testing only normal paths breaks on empty production data.

**方法借鉴 · Method transfer**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　/　[研究原文 · Source](https://arxiv.org/abs/2602.03462)

加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。 哪一点也适用于“输入为空集”的情境？
Check an end-to-end path. A passing example leaves interactions untested. Which part transfers to the variation “Empty input set”?


---

<a id="t06-13"></a>

## 06.13　Git 协作与版本发布 · Git workflows and releases

**[加练 M047　找出哪次改动第一次引入错误 · Locate the first failing revision · Practice](fieldbook/practice-08.md#m047)**

> 给[一串版本与可重复检查]选下一次要测的中间版本。画出已知正常和异常边界，遇到无法运行的版本保留不确定范围。

> Choose the next midpoint in [revisions with a repeatable check]. Track known-good and bad bounds and retain uncertainty for untestable revisions.

[本章目录 · Tasks](#tasks)　/　[原课中文](06.md#zh-06-13) · [Original EN](06.md#en-06-13)　/　[课程对读 · Courses](#courses)

**语义化版本 · Semantic versioning**　主.次.补丁三段表达兼容变更级别。 Major.minor.patch encoding compatibility change level.

![语义化版本 · Semantic versioning — 主.次.补丁三段表达兼容变更级别。 Major.minor.patch encoding compatibility change level.](figures/06-13.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — Python 单元测试讲义 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 本题用“语义化版本”检查受影响的调用方字段。
Turn expected function behaviour into repeatable tests, including exceptional inputs. For this exercise, use Semantic versioning to examine affected client field.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 破坏 API 时升主版本号并更新 CHANGELOG | 去掉一个公共字段 | 受影响的调用方字段 |
| Bump major version and update CHANGELOG on breaking API | Remove a public field | affected client field |

**初阶 · Beginner**

> 我在做「Git 协作与版本发布」。用一个虚构小例子教我什么是“语义化版本”。破坏 API 时升主版本号并更新 CHANGELOG。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Git workflows and releases. Teach me “Semantic versioning” with a small fictional example. Bump major version and update CHANGELOG on breaking API. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「Git 协作与版本发布」的语义化版本。A 版先这样做。破坏 API 时升主版本号并更新 CHANGELOG。B 版只改这个条件——去掉一个公共字段。把变化与不变量分列。提交受影响的调用方字段。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Semantic versioning in Git workflows and releases. Version A — Bump major version and update CHANGELOG on breaking API. Change only this condition in B — Remove a public field. Compare what changes and what holds. Document affected client field. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以软件工程师的视角评审「Git 协作与版本发布」。材料为[脱敏样例、运行条件、预期行为]。本题要检查语义化版本。破坏 API 时升主版本号并更新 CHANGELOG。先记录原判断，再引入情境“去掉一个公共字段”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。给出最小可复现例子，标出输入与预期输出。重点复核受影响的调用方字段。解释取舍时考虑这一点——版本号不升会让下游误以为可以无缝升级。未实测的部分写成待验证假设。

> Review Git workflows and releases in the role of the software engineer using fictional or redacted material. Use [Sanitized sample, environment and expected behavior]. Focus on Semantic versioning. Bump major version and update CHANGELOG on breaking API. Record the initial decision before the change “Remove a public field”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Give a minimal example with inputs and expected results. Verify affected client field. Justify your decision in light of this observation — Unbumped versions mislead downstream into seamless upgrade. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

版本号不升会让下游误以为可以无缝升级。
Unbumped versions mislead downstream into seamless upgrade.

**方法借鉴 · Method transfer**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　/　[研究原文 · Source](https://arxiv.org/abs/2602.03462)

加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。 哪一点也适用于“去掉一个公共字段”的情境？
Check an end-to-end path. A passing example leaves interactions untested. Which part transfers to the variation “Remove a public field”?


---

<a id="t06-14"></a>

## 06.14　开发文档与接口示例 · Developer docs and API examples

[本章目录 · Tasks](#tasks)　/　[原课中文](06.md#zh-06-14) · [Original EN](06.md#en-06-14)　/　[课程对读 · Courses](#courses)

**契约测试 · Contract test**　验证提供方与消费方约定一致的测试。 Test verifying provider and consumer agree on contract.

![契约测试 · Contract test — 验证提供方与消费方约定一致的测试。 Test verifying provider and consumer agree on contract.](figures/06-14.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — Python 单元测试讲义 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 本题用“契约测试”检查空值下消费方预期。
Turn expected function behaviour into repeatable tests, including exceptional inputs. For this exercise, use Contract test to examine consumer expectation for null.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用 OpenAPI 规范生成客户端桩做集成校验 | 提供方允许空值 | 空值下消费方预期 |
| Generate client stubs from OpenAPI spec for integration checks | Provider allows null | consumer expectation for null |

**初阶 · Beginner**

> 我在做「开发文档与接口示例」。用一个虚构小例子教我什么是“契约测试”。用 OpenAPI 规范生成客户端桩做集成校验。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Developer docs and API examples. Teach me “Contract test” with a small fictional example. Generate client stubs from OpenAPI spec for integration checks. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「开发文档与接口示例」的契约测试。A 版先这样做。用 OpenAPI 规范生成客户端桩做集成校验。B 版只改这个条件——提供方允许空值。把变化与不变量分列。提交空值下消费方预期。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Contract test in Developer docs and API examples. Version A — Generate client stubs from OpenAPI spec for integration checks. Change only this condition in B — Provider allows null. Compare what changes and what holds. Document consumer expectation for null. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以软件工程师的视角评审「开发文档与接口示例」。材料为[脱敏样例、运行条件、预期行为]。本题要检查契约测试。用 OpenAPI 规范生成客户端桩做集成校验。先记录原判断，再引入情境“提供方允许空值”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。给出最小可复现例子，标出输入与预期输出。重点复核空值下消费方预期。解释取舍时考虑这一点——接口悄悄改字段名导致线上调用静默失败。未实测的部分写成待验证假设。

> Review Developer docs and API examples in the role of the software engineer using fictional or redacted material. Use [Sanitized sample, environment and expected behavior]. Focus on Contract test. Generate client stubs from OpenAPI spec for integration checks. Record the initial decision before the change “Provider allows null”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Give a minimal example with inputs and expected results. Verify consumer expectation for null. Justify your decision in light of this observation — Silent field renames cause silent production call failures. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

接口悄悄改字段名导致线上调用静默失败。
Silent field renames cause silent production call failures.

**方法借鉴 · Method transfer**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　/　[研究原文 · Source](https://arxiv.org/abs/2602.03462)

加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。 哪一点也适用于“提供方允许空值”的情境？
Check an end-to-end path. A passing example leaves interactions untested. Which part transfers to the variation “Provider allows null”?


---

<a id="t06-15"></a>

## 06.15　多文件数据清洗 · Cleaning data across files

[本章目录 · Tasks](#tasks)　/　[原课中文](06.md#zh-06-15) · [Original EN](06.md#en-06-15)　/　[课程对读 · Courses](#courses)

**脏数据标记 · Dirty flag**　标识某行存在异常需人工复核的字段。 Field marking a row as anomalous for manual review.

![脏数据标记 · Dirty flag — 标识某行存在异常需人工复核的字段。 Field marking a row as anomalous for manual review.](figures/06-15.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“脏数据标记”检查原始空白和真零计数。
Link computation to inference, experiments and causal questions. For this exercise, use Dirty flag to examine original blanks and actual zeros.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 按列定义有效范围，保留原值，把超出范围的记录单列复核 | 空白被填为零 | 原始空白和真零计数 |
| Define a valid range per field and preserve original values while flagging exceptions | Blank becomes zero | original blanks and actual zeros |

**初阶 · Beginner**

> 我在做「多文件数据清洗」。用一个虚构小例子教我什么是“脏数据标记”。按列定义有效范围，保留原值，把超出范围的记录单列复核。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Cleaning data across files. Teach me “Dirty flag” with a small fictional example. Define a valid range per field and preserve original values while flagging exceptions. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「多文件数据清洗」的脏数据标记。A 版先这样做。按列定义有效范围，保留原值，把超出范围的记录单列复核。B 版只改这个条件——空白被填为零。把变化与不变量分列。提交原始空白和真零计数。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Dirty flag in Cleaning data across files. Version A — Define a valid range per field and preserve original values while flagging exceptions. Change only this condition in B — Blank becomes zero. Compare what changes and what holds. Document original blanks and actual zeros. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以数据分析师的视角评审「多文件数据清洗」。材料为[字段说明、匿名样本、观察期]。本题要检查脏数据标记。按列定义有效范围，保留原值，把超出范围的记录单列复核。先记录原判断，再引入情境“空白被填为零”。先写可比条件，再用一个边界样本复核。若趋势反转，指出哪条记录能区分真实变化和计算偏差。用几行数据示范计算，说明每行代表什么。重点复核原始空白和真零计数。解释取舍时考虑这一点——直接删除异常行丢失了可追溯的证据。未实测的部分写成待验证假设。

> Review Cleaning data across files in the role of the data analyst using fictional or redacted material. Use [Data dictionary, anonymized sample and period]. Focus on Dirty flag. Define a valid range per field and preserve original values while flagging exceptions. Record the initial decision before the change “Blank becomes zero”. Declare comparability conditions and check one boundary case. If the trend reverses, identify a record separating a real change from a calculation artefact. Work a small example and state what each row represents. Verify original blanks and actual zeros. Justify your decision in light of this observation — Deleting anomalies loses traceable evidence. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

直接删除异常行丢失了可追溯的证据。
Deleting anomalies loses traceable evidence.

**方法借鉴 · Method transfer**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　/　[研究原文 · Source](https://arxiv.org/abs/2606.29955)

验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。 哪一点也适用于“空白被填为零”的情境？
Check values, formulas and charts separately. Offsetting errors can preserve a total. Which part transfers to the variation “Blank becomes zero”?


---

<a id="t06-16"></a>

## 06.16　电子表格自动化 · Spreadsheet automation

[本章目录 · Tasks](#tasks)　/　[原课中文](06.md#zh-06-16) · [Original EN](06.md#en-06-16)　/　[课程对读 · Courses](#courses)

**宏录制回放 · Macro replay**　把手动操作序列存为可重复执行的指令。 Storing manual action sequences as repeatable commands.

![宏录制回放 · Macro replay — 把手动操作序列存为可重复执行的指令。 Storing manual action sequences as repeatable commands.](figures/06-16.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“宏录制回放”检查回放后写入的列名。
Link computation to inference, experiments and causal questions. For this exercise, use Macro replay to examine column names written on replay.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在练习副本中记录排序和筛选步骤，检查范围是否覆盖新增行 | 列位置被交换 | 回放后写入的列名 |
| Record sorting and filtering in a practice copy and verify that new rows are included | Columns swap | column names written on replay |

**初阶 · Beginner**

> 我在做「电子表格自动化」。用一个虚构小例子教我什么是“宏录制回放”。在练习副本中记录排序和筛选步骤，检查范围是否覆盖新增行。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Spreadsheet automation. Teach me “Macro replay” with a small fictional example. Record sorting and filtering in a practice copy and verify that new rows are included. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「电子表格自动化」的宏录制回放。A 版先这样做。在练习副本中记录排序和筛选步骤，检查范围是否覆盖新增行。B 版只改这个条件——列位置被交换。把变化与不变量分列。提交回放后写入的列名。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Macro replay in Spreadsheet automation. Version A — Record sorting and filtering in a practice copy and verify that new rows are included. Change only this condition in B — Columns swap. Compare what changes and what holds. Document column names written on replay. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以数据分析师的视角评审「电子表格自动化」。材料为[字段说明、匿名样本、观察期]。本题要检查宏录制回放。在练习副本中记录排序和筛选步骤，检查范围是否覆盖新增行。先记录原判断，再引入情境“列位置被交换”。先写可比条件，再用一个边界样本复核。若趋势反转，指出哪条记录能区分真实变化和计算偏差。用几行数据示范计算，说明每行代表什么。重点复核回放后写入的列名。解释取舍时考虑这一点——每次手工操作不一致导致汇总数字对不上。未实测的部分写成待验证假设。

> Review Spreadsheet automation in the role of the data analyst using fictional or redacted material. Use [Data dictionary, anonymized sample and period]. Focus on Macro replay. Record sorting and filtering in a practice copy and verify that new rows are included. Record the initial decision before the change “Columns swap”. Declare comparability conditions and check one boundary case. If the trend reverses, identify a record separating a real change from a calculation artefact. Work a small example and state what each row represents. Verify column names written on replay. Justify your decision in light of this observation — Inconsistent manual steps produce mismatched totals. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

每次手工操作不一致导致汇总数字对不上。
Inconsistent manual steps produce mismatched totals.

**方法借鉴 · Method transfer**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　/　[研究原文 · Source](https://arxiv.org/abs/2606.29955)

验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。 哪一点也适用于“列位置被交换”的情境？
Check values, formulas and charts separately. Offsetting errors can preserve a total. Which part transfers to the variation “Columns swap”?


---

<a id="t06-17"></a>

## 06.17　旧系统升级与兼容性 · Legacy modernization and compatibility

[本章目录 · Tasks](#tasks)　/　[原课中文](06.md#zh-06-17) · [Original EN](06.md#en-06-17)　/　[课程对读 · Courses](#courses)

**向后兼容 · Backward compatibility**　新版本仍能正确解析旧格式数据。 New version still parses old-format data correctly.

![向后兼容 · Backward compatibility — 新版本仍能正确解析旧格式数据。 New version still parses old-format data correctly.](figures/06-17.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — Python 单元测试讲义 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 本题用“向后兼容”检查旧版载入时的默认行为。
Turn expected function behaviour into repeatable tests, including exceptional inputs. For this exercise, use Backward compatibility to examine legacy loading defaults.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 升级前备份旧配置并跑一遍旧数据导入 | 旧文件缺新增字段 | 旧版载入时的默认行为 |
| Backup old config and rerun legacy data import before upgrade | Old file lacks new field | legacy loading defaults |

**初阶 · Beginner**

> 我在做「旧系统升级与兼容性」。用一个虚构小例子教我什么是“向后兼容”。升级前备份旧配置并跑一遍旧数据导入。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Legacy modernization and compatibility. Teach me “Backward compatibility” with a small fictional example. Backup old config and rerun legacy data import before upgrade. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「旧系统升级与兼容性」的向后兼容。A 版先这样做。升级前备份旧配置并跑一遍旧数据导入。B 版只改这个条件——旧文件缺新增字段。把变化与不变量分列。提交旧版载入时的默认行为。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Backward compatibility in Legacy modernization and compatibility. Version A — Backup old config and rerun legacy data import before upgrade. Change only this condition in B — Old file lacks new field. Compare what changes and what holds. Document legacy loading defaults. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以软件工程师的视角评审「旧系统升级与兼容性」。材料为[脱敏样例、运行条件、预期行为]。本题要检查向后兼容。升级前备份旧配置并跑一遍旧数据导入。先记录原判断，再引入情境“旧文件缺新增字段”。追到第一处状态分歧。列出前一步的记录、应当暂停的条件和能确认恢复的证据。给出最小可复现例子，标出输入与预期输出。重点复核旧版载入时的默认行为。解释取舍时考虑这一点——直接覆盖旧文件会让历史报表无法复现。未实测的部分写成待验证假设。

> Review Legacy modernization and compatibility in the role of the software engineer using fictional or redacted material. Use [Sanitized sample, environment and expected behavior]. Focus on Backward compatibility. Backup old config and rerun legacy data import before upgrade. Record the initial decision before the change “Old file lacks new field”. Trace the first state divergence. Give the preceding record, a stopping condition and evidence that would establish recovery. Give a minimal example with inputs and expected results. Verify legacy loading defaults. Justify your decision in light of this observation — Overwriting old files makes historical reports unreproducible. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

直接覆盖旧文件会让历史报表无法复现。
Overwriting old files makes historical reports unreproducible.

**方法借鉴 · Method transfer**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　/　[研究原文 · Source](https://arxiv.org/abs/2602.03462)

加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。 哪一点也适用于“旧文件缺新增字段”的情境？
Check an end-to-end path. A passing example leaves interactions untested. Which part transfers to the variation “Old file lacks new field”?

[回到本章 · Top](#start)　/　[全部工作室 · All studios](STUDIOS.md)　/　[**07　日常与选择 · Everyday decisions**](studio-07.md)
