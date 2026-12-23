<a id="zh"></a>

**简体中文** · [English ↓](#english)

[首页](../../README.md) · [分区](../README.md) · [场景总览](../16-小工具开发.md)

# 小工具开发 · 72 项分级菜单

> [**图解与专业术语 · 40 项**](field.md#zh)　[界面与交互](field.md#zh-g1) · [数据与事件](field.md#zh-g2) · [异步与工程验证](field.md#zh-g3)

> [本页术语表](#zh-terms) · [扩展术语 · 12 项](#zh-more) · [直接看提示词](#zh-01) · [全库术语索引](../../TERMS.md#zh-t16)

**选一项，复制任意一档。** 初阶先试做，中阶说清交付细节，高阶加入专业检查。每题下方都解释了判断依据。示例情境与数字供练习，使用时换成自己的材料。

**从用途开始**　[重复录入](#zh-01) · [手工整理](#zh-02) · [重复计算](#zh-03)

**拆开做一遍**　[功能切片](#zh-04) · [换行规范](#zh-05) · [状态过期](#zh-06) · [分配逻辑](#zh-07) · [数据最小化](#zh-08) · [错误恢复](#zh-09) · [交付测试](#zh-10)

**换条件再试**　[只统计人数](#zh-11) · [姓名含逗号](#zh-12) · [实时更新](#zh-13) · [三位编号](#zh-14) · [刷新后恢复](#zh-15) · [无法选中](#zh-16) · [撤销后重贴](#zh-17)

**交付前检查**　[整数边界](#zh-18) · [空值处理](#zh-19) · [可访问性](#zh-20)

![后选的先读完](guide.svg)

先选A再选B。B先完成并显示，迟到的A不能覆盖它。　[竞态条件](field.md#zh-p30)

<a id="zh-terms"></a>

## 专业术语速查

点术语看对应练习。右栏是使用情境，同一概念也能用于其他情境。

| 术语 | English | 白话解释 | 对应练习 |
| --- | --- | --- | --- |
| [表单重置](#zh-01) | Form reset | 明确提交后哪些值恢复初始状态。 | 重复录入 |
| [输入规范化](#zh-02) | Input normalization | 按约定把等价输入整理成一致形式。 | 手工整理 |
| [类型转换](#zh-03) | Type conversion | 在计算前把输入文本转为所需数值类型。 | 重复计算 |
| [纵向切片](#zh-04) | Vertical slice | 打通一项从输入到输出的完整小功能。 | 功能切片 |
| [换行符](#zh-05) | Line ending | 用于标记一行结束的字符，如 LF 或 CRLF。 | 换行规范 |
| [过期状态](#zh-06) | Stale state | 显示的结果仍对应上一次输入。 | 状态过期 |
| [轮询分配](#zh-07) | Round-robin assignment | 按固定顺序循环把项目分给各组。 | 分配逻辑 |
| [数据最小化](#zh-08) | Data minimization | 仅处理完成任务确实需要的数据。 | 数据最小化 |
| [可撤销操作](#zh-09) | Undoable action | 允许用户恢复到改动前的状态。 | 错误恢复 |
| [验收测试](#zh-10) | Acceptance testing | 按事先定义的用户需求检验交付结果。 | 交付测试 |
| [范围裁剪](#zh-11) | Scope reduction | 删掉不影响目标的功能。 | 只统计人数 |
| [分隔符](#zh-12) | Delimiter | 标出相邻字段或记录边界的字符。 | 姓名含逗号 |
| [响应式更新](#zh-13) | Reactive update | 输入变动后自动刷新依赖它的结果。 | 实时更新 |
| [前导零填充](#zh-14) | Zero padding | 在数字左侧补零达到最小显示宽度。 | 三位编号 |
| [本地持久化](#zh-15) | Local persistence | 让数据留在设备上并跨页面刷新保存。 | 刷新后恢复 |
| [降级方案](#zh-16) | Graceful degradation | 主要功能不可用时保留基本操作。 | 无法选中 |
| [状态一致性](#zh-17) | State consistency | 输入、显示结果和复制内容对应同一版本。 | 撤销后重贴 |
| [边界值分析](#zh-18) | Boundary value analysis | 在规则切换点及其两侧选取测试输入。 | 整数边界 |
| [空值校验](#zh-19) | Missing input validation | 区分未填写、纯空白和合法零值。 | 空值处理 |
| [无障碍访问](#zh-20) | Accessibility | 让不同能力和交互方式的用户都能完成任务。 | 可访问性 |

<a id="zh-more"></a>

**扩展术语 · 12 项**　点第一列的术语，查看中英文解释、三档独立提示词和专业判断。

| 扩展术语 | English | 白话解释 | 延伸阅读 |
| --- | --- | --- | --- |
| [最小可行产品](#zh-x01) | Minimum viable product · MVP | 足以验证关键使用假设的最小可用版本。 | [最小功能](01-最小功能.md#zh) |
| [空白字符](#zh-x02) | Whitespace | 包括空格、制表符和换行等字符。 | [输入规则](02-输入规则.md#zh) |
| [空状态](#zh-x03) | Empty state | 没有可展示数据时的界面。 | [界面状态](03-界面状态.md#zh) |
| [取余](#zh-x04) | Remainder | 整数相除后余下的部分。 | [数据处理](04-数据处理.md#zh) |
| [内存状态](#zh-x05) | In-memory state | 只在当前运行环境中保留的数据。 | [数据边界](05-数据边界.md#zh) |
| [只读控件](#zh-x06) | Read-only control | 允许查看内容但限制直接修改的控件。 | [错误与恢复](06-错误与恢复.md#zh) |
| [测试用例](#zh-x07) | Test case | 一组前提、操作、输入和预期结果。 | [交付验收](07-交付验收.md#zh) |
| [纯函数](#zh-x08) | Pure function | 同样输入得到相同结果且不改动外部状态的函数。 | [本页示例](#zh-x08) |
| [幂等性](#zh-x09) | Idempotence | 相同操作重复执行后状态与执行一次一致。 | [本页示例](#zh-x09) |
| [事件驱动](#zh-x10) | Event-driven design | 由点击等事件触发相应处理。 | [本页示例](#zh-x10) |
| [语义化标记](#zh-x11) | Semantic HTML | 选择能表达内容角色的网页元素。 | [本页示例](#zh-x11) |
| [时间复杂度](#zh-x12) | Time complexity | 输入规模增加时计算工作量的变化趋势。 | [本页示例](#zh-x12) |

[回到本页目录](#zh) · [切换到英文术语表](#en-terms) · [全库术语索引](../../TERMS.md#zh-t16)

## 先看一处修改

| 容易误解的写法 | 修改示例 | 专业判断 |
| --- | --- | --- |
| 把姓名去重再编号。 | 只去空白行，两个同名者分别编号。 | 姓名不一定唯一，去重会少算人。 |

## 按专题选练习

| 专题课 | 另一种场景 | 改变一个条件 |
| --- | --- | --- |
| [最小功能](01-最小功能.md) | [功能切片](#zh-04) | [只统计人数](#zh-11) |
| [输入规则](02-输入规则.md) | [换行规范](#zh-05) | [姓名含逗号](#zh-12) |
| [界面状态](03-界面状态.md) | [状态过期](#zh-06) | [实时更新](#zh-13) |
| [数据处理](04-数据处理.md) | [分配逻辑](#zh-07) | [三位编号](#zh-14) |
| [数据边界](05-数据边界.md) | [数据最小化](#zh-08) | [刷新后恢复](#zh-15) |
| [错误与恢复](06-错误与恢复.md) | [错误恢复](#zh-09) | [无法选中](#zh-16) |
| [交付验收](07-交付验收.md) | [交付测试](#zh-10) | [撤销后重贴](#zh-17) |

## 从用途开始

> **读书记录小工具**　离线网页，输入书名和当天阅读分钟数，不保存到服务器。

<a id="zh-01"></a>

### 01　重复录入

[English](#en-01) · [本页目录](#zh) · [手工整理](#zh-02)

**表单重置 · Form reset**　明确提交后哪些值恢复初始状态。　[术语表](#zh-terms)

![表单重置示意图，明确提交后哪些值恢复初始状态](figures/16-01.png)

**适合**　减少重复输入书名。

**初阶**

```text
读书记录小工具。离线网页，输入书名和当天阅读分钟数，不保存到服务器。
减少重复输入书名。
```

**中阶**

```text
读书记录小工具。离线网页，输入书名和当天阅读分钟数，不保存到服务器。
减少重复输入书名。提交后只清分钟，显式切换书名，刷新丢失先告知。
```

**高阶**

```text
读书记录小工具。离线网页，输入书名和当天阅读分钟数，不保存到服务器。
减少重复输入书名。提交后只清分钟，显式切换书名，刷新丢失先告知。
给最小实现和一组手工测试，区分预期与实测。
提供同一本书连续录两次和中途换书的测试，核对分钟归属。
```

**软件工程师为什么这样做**　保留所有字段会导致误提交。代码生成不表示已通过测试。

> **示例或检查点**　第二次提交前分钟框应为空。

<a id="zh-02"></a>

### 02　手工整理

[English](#en-02) · [本页目录](#zh) · [重复计算](#zh-03)

**输入规范化 · Input normalization**　按约定把等价输入整理成一致形式。　[术语表](#zh-terms)

![输入规范化示意图，按约定把等价输入整理成一致形式](figures/16-02.png)

**适合**　按书名整理记录。

**初阶**

```text
读书记录小工具。离线网页，输入书名和当天阅读分钟数，不保存到服务器。
按书名整理记录。
```

**中阶**

```text
读书记录小工具。离线网页，输入书名和当天阅读分钟数，不保存到服务器。
按书名整理记录。明确仅去首尾空格，保留原始行顺序。
```

**高阶**

```text
读书记录小工具。离线网页，输入书名和当天阅读分钟数，不保存到服务器。
按书名整理记录。明确仅去首尾空格，保留原始行顺序。
给最小实现和一组手工测试，区分预期与实测。
提供同一本书连续录两次和中途换书的测试，核对分钟归属。
```

**软件工程师为什么这样做**　自动合并近似书名可能混书。代码生成不表示已通过测试。

> **示例或检查点**　上册与下册分开统计。

<a id="zh-03"></a>

### 03　重复计算

[English](#en-03) · [本页目录](#zh) · [重复录入](#zh-01)

**类型转换 · Type conversion**　在计算前把输入文本转为所需数值类型。　[术语表](#zh-terms)

![类型转换示意图，在计算前把输入文本转为所需数值类型](figures/16-03.png)

**适合**　自动算每日总分钟。

**初阶**

```text
读书记录小工具。离线网页，输入书名和当天阅读分钟数，不保存到服务器。
自动算每日总分钟。
```

**中阶**

```text
读书记录小工具。离线网页，输入书名和当天阅读分钟数，不保存到服务器。
自动算每日总分钟。限定非负整数，整行校验后再求和。
```

**高阶**

```text
读书记录小工具。离线网页，输入书名和当天阅读分钟数，不保存到服务器。
自动算每日总分钟。限定非负整数，整行校验后再求和。
给最小实现和一组手工测试，区分预期与实测。
提供同一本书连续录两次和中途换书的测试，核对分钟归属。
```

**软件工程师为什么这样做**　字符串拼接会把10和5变成105。代码生成不表示已通过测试。

> **示例或检查点**　预期15分钟。

## 拆开做一遍

> **离线分组器**　名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。

<a id="zh-04"></a>

### 04　功能切片

[English](#en-04) · [本页目录](#zh) · [最小功能](01-最小功能.md) · [只统计人数](#zh-11)

**纵向切片 · Vertical slice**　打通一项从输入到输出的完整小功能。　[术语表](#zh-terms)

![纵向切片示意图，打通一项从输入到输出的完整小功能](figures/16-04.png)

**适合**　写最小功能清单。

**初阶**

```text
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。
写最小功能清单。
```

**中阶**

```text
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。
写最小功能清单。从粘贴到两组展示走通，撤掉随机和导出。
```

**高阶**

```text
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。
写最小功能清单。从粘贴到两组展示走通，撤掉随机和导出。
给实现片段、输入输出例和失败时保留项。
用甲、空行、乙、甲四行走一遍，核对两个同名者的实际位置。
```

**软件工程师为什么这样做**　固定顺序才能复核结果。可重复的输入让回归检查有基准。

> **示例或检查点**　甲乙丙应分成甲丙和乙。

<a id="zh-05"></a>

### 05　换行规范

[English](#en-05) · [本页目录](#zh) · [输入规则](02-输入规则.md) · [姓名含逗号](#zh-12)

**换行符 · Line ending**　用于标记一行结束的字符，如 LF 或 CRLF。　[术语表](#zh-terms)

![换行符示意图，用于标记一行结束的字符，如 LF 或 CRLF](figures/16-05.png)

**适合**　处理不同系统的换行。

**初阶**

```text
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。
处理不同系统的换行。
```

**中阶**

```text
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。
处理不同系统的换行。覆盖回车换行、空行和只有空格的行。
```

**高阶**

```text
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。
处理不同系统的换行。覆盖回车换行、空行和只有空格的行。
给实现片段、输入输出例和失败时保留项。
用甲、空行、乙、甲四行走一遍，核对两个同名者的实际位置。
```

**软件工程师为什么这样做**　空行若参与轮换会改变分组。可重复的输入让回归检查有基准。

> **示例或检查点**　先过滤空行再计算序号。

<a id="zh-06"></a>

### 06　状态过期

[English](#en-06) · [本页目录](#zh) · [界面状态](03-界面状态.md) · [实时更新](#zh-13)

**过期状态 · Stale state**　显示的结果仍对应上一次输入。　[术语表](#zh-terms)

![过期状态示意图，显示的结果仍对应上一次输入](figures/16-06.png)

**适合**　避免名单改了仍见旧组。

**初阶**

```text
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。
避免名单改了仍见旧组。
```

**中阶**

```text
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。
避免名单改了仍见旧组。画输入变化到重算之间的状态和按钮条件。
```

**高阶**

```text
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。
避免名单改了仍见旧组。画输入变化到重算之间的状态和按钮条件。
给实现片段、输入输出例和失败时保留项。
用甲、空行、乙、甲四行走一遍，核对两个同名者的实际位置。
```

**软件工程师为什么这样做**　旧结果看似有效时易被复制。可重复的输入让回归检查有基准。

> **示例或检查点**　名单一改就标待更新。

<a id="zh-07"></a>

### 07　分配逻辑

[English](#en-07) · [本页目录](#zh) · [数据处理](04-数据处理.md) · [三位编号](#zh-14)

**轮询分配 · Round-robin assignment**　按固定顺序循环把项目分给各组。　[术语表](#zh-terms)

![轮询分配示意图，按固定顺序循环把项目分给各组](figures/16-07.png)

**适合**　写循环分配函数。

**初阶**

```text
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。
写循环分配函数。
```

**中阶**

```text
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。
写循环分配函数。按有效行从零编号取余，测试奇数人数。
```

**高阶**

```text
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。
写循环分配函数。按有效行从零编号取余，测试奇数人数。
给实现片段、输入输出例和失败时保留项。
用甲、空行、乙、甲四行走一遍，核对两个同名者的实际位置。
```

**软件工程师为什么这样做**　下标起点决定谁进入第一组。可重复的输入让回归检查有基准。

> **示例或检查点**　5人应为3和2。

<a id="zh-08"></a>

### 08　数据最小化

[English](#en-08) · [本页目录](#zh) · [数据边界](05-数据边界.md) · [刷新后恢复](#zh-15)

**数据最小化 · Data minimization**　仅处理完成任务确实需要的数据。　[术语表](#zh-terms)

![数据最小化示意图，仅处理完成任务确实需要的数据](figures/16-08.png)

**适合**　说明姓名留在哪里。

**初阶**

```text
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。
说明姓名留在哪里。
```

**中阶**

```text
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。
说明姓名留在哪里。检查网络请求、浏览器存储和调试输出。
```

**高阶**

```text
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。
说明姓名留在哪里。检查网络请求、浏览器存储和调试输出。
给实现片段、输入输出例和失败时保留项。
用甲、空行、乙、甲四行走一遍，核对两个同名者的实际位置。
```

**软件工程师为什么这样做**　不联网仍可能在本地留痕。可重复的输入让回归检查有基准。

> **示例或检查点**　不把姓名写入日志。

<a id="zh-09"></a>

### 09　错误恢复

[English](#en-09) · [本页目录](#zh) · [错误与恢复](06-错误与恢复.md) · [无法选中](#zh-16)

**可撤销操作 · Undoable action**　允许用户恢复到改动前的状态。　[术语表](#zh-terms)

![可撤销操作示意图，允许用户恢复到改动前的状态](figures/16-09.png)

**适合**　处理空名单与误清空。

**初阶**

```text
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。
处理空名单与误清空。
```

**中阶**

```text
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。
处理空名单与误清空。空名单显示提示，非空清除前允许取消。
```

**高阶**

```text
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。
处理空名单与误清空。空名单显示提示，非空清除前允许取消。
给实现片段、输入输出例和失败时保留项。
用甲、空行、乙、甲四行走一遍，核对两个同名者的实际位置。
```

**软件工程师为什么这样做**　取消比事后恢复更少依赖备份。可重复的输入让回归检查有基准。

> **示例或检查点**　取消后保留原文与结果。

<a id="zh-10"></a>

### 10　交付测试

[English](#en-10) · [本页目录](#zh) · [交付验收](07-交付验收.md) · [撤销后重贴](#zh-17)

**验收测试 · Acceptance testing**　按事先定义的用户需求检验交付结果。　[术语表](#zh-terms)

![验收测试示意图，按事先定义的用户需求检验交付结果](figures/16-10.png)

**适合**　列三组验收用例。

**初阶**

```text
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。
列三组验收用例。
```

**中阶**

```text
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。
列三组验收用例。含重名、空白和连续修改，核对总人数守恒。
```

**高阶**

```text
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。
列三组验收用例。含重名、空白和连续修改，核对总人数守恒。
给实现片段、输入输出例和失败时保留项。
用甲、空行、乙、甲四行走一遍，核对两个同名者的实际位置。
```

**软件工程师为什么这样做**　人数相加可发现漏行但无法验证顺序。可重复的输入让回归检查有基准。

> **示例或检查点**　还要逐组核对成员位置。

## 换条件再试

沿用专题课情境。每题给出原例和一项变化，新条件优先。想先自己试一遍，可以写完再展开参考答案。

<a id="zh-11"></a>

### 11　只统计人数

[English](#en-11) · [本页目录](#zh) · [最小功能](01-最小功能.md) · [功能切片](#zh-04)

**范围裁剪 · Scope reduction**　删掉不影响目标的功能。　[术语表](#zh-terms)

![范围裁剪示意图，删掉不影响目标的功能](figures/16-11.png)

**变化**　若只要人数，哪些操作可以删去？

**初阶**

```text
原任务　做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号，
同名者都保留，显示总人数。不要联网。
参考片段　输入小禾、空行、小禾，最终必须有两行，编号 1 和 2。
按以下新条件处理　若只要人数，哪些操作可以删去？
```

**中阶**

```text
原任务　做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号，
同名者都保留，显示总人数。不要联网。
参考片段　输入小禾、空行、小禾，最终必须有两行，编号 1 和 2。
按以下新条件处理　若只要人数，哪些操作可以删去？
保留输入清理和重名规则，列出可删界面与回归测试。
```

**高阶**

```text
原任务　做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号，
同名者都保留，显示总人数。不要联网。
参考片段　输入小禾、空行、小禾，最终必须有两行，编号 1 和 2。
按以下新条件处理　若只要人数，哪些操作可以删去？
保留输入清理和重名规则，列出可删界面与回归测试。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
给一个最小输入、精确预期和一个会使粗糙实现失败的用例。
```

**软件工程师的判断依据**　人数统计仍依赖逐行清理与保留重名。去掉无关操作能缩小测试范围，核心计数规则仍要覆盖。

<details>
<summary>展开看调整方法与参考答案</summary>

可去掉编号排版与复制整份名单，仍要处理空行、同名者和总人数。

</details>

<a id="zh-12"></a>

### 12　姓名含逗号

[English](#en-12) · [本页目录](#zh) · [输入规则](02-输入规则.md) · [换行规范](#zh-05)

**分隔符 · Delimiter**　标出相邻字段或记录边界的字符。　[术语表](#zh-terms)

![分隔符示意图，标出相邻字段或记录边界的字符](figures/16-12.png)

**变化**　如果名字里允许逗号，还能按逗号拆分吗？

**初阶**

```text
原任务　做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号，
同名者都保留，显示总人数。不要联网。
参考片段　“ 林 小雨 ”去首尾后仍是“林 小雨”，不改成“林小雨”。
按以下新条件处理　如果名字里允许逗号，还能按逗号拆分吗？
```

**中阶**

```text
原任务　做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号，
同名者都保留，显示总人数。不要联网。
参考片段　“ 林 小雨 ”去首尾后仍是“林 小雨”，不改成“林小雨”。
按以下新条件处理　如果名字里允许逗号，还能按逗号拆分吗？
给一个含逗号、一个含空格的样本和逐行输出。
```

**高阶**

```text
原任务　做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号，
同名者都保留，显示总人数。不要联网。
参考片段　“ 林 小雨 ”去首尾后仍是“林 小雨”，不改成“林小雨”。
按以下新条件处理　如果名字里允许逗号，还能按逗号拆分吗？
给一个含逗号、一个含空格的样本和逐行输出。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
给一个最小输入、精确预期和一个会使粗糙实现失败的用例。
```

**软件工程师的判断依据**　一行一人的输入约定已经确定分隔符。再按逗号切一次会把同一个人的姓名拆成两条。

<details>
<summary>展开看调整方法与参考答案</summary>

不要额外按逗号拆分。每行一人的约定已经给出边界，逗号应当按姓名内容保留。

</details>

<a id="zh-13"></a>

### 13　实时更新

[English](#en-13) · [本页目录](#zh) · [界面状态](03-界面状态.md) · [状态过期](#zh-06)

**响应式更新 · Reactive update**　输入变动后自动刷新依赖它的结果。　[术语表](#zh-terms)

![响应式更新示意图，输入变动后自动刷新依赖它的结果](figures/16-13.png)

**变化**　若改成输入时自动更新，还需要哪个状态？

**初阶**

```text
原任务　做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号，
同名者都保留，显示总人数。不要联网。
参考片段　修改输入后显示“请重新整理”，暂时停用复制。
按以下新条件处理　若改成输入时自动更新，还需要哪个状态？
```

**中阶**

```text
原任务　做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号，
同名者都保留，显示总人数。不要联网。
参考片段　修改输入后显示“请重新整理”，暂时停用复制。
按以下新条件处理　若改成输入时自动更新，还需要哪个状态？
列空输入、输入中、已更新与清空四个状态。
```

**高阶**

```text
原任务　做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号，
同名者都保留，显示总人数。不要联网。
参考片段　修改输入后显示“请重新整理”，暂时停用复制。
按以下新条件处理　若改成输入时自动更新，还需要哪个状态？
列空输入、输入中、已更新与清空四个状态。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
给一个最小输入、精确预期和一个会使粗糙实现失败的用例。
```

**软件工程师的判断依据**　实时计算会缩短等待过程，空值和复制失败仍会发生。要让使用者知道当前结果对应哪次输入。

<details>
<summary>展开看调整方法与参考答案</summary>

可省去“原文已改且未整理”的等待态，但仍需要没有有效输入、复制成功和复制失败的状态。

</details>

<a id="zh-14"></a>

### 14　三位编号

[English](#en-14) · [本页目录](#zh) · [数据处理](04-数据处理.md) · [分配逻辑](#zh-07)

**前导零填充 · Zero padding**　在数字左侧补零达到最小显示宽度。　[术语表](#zh-terms)

![前导零填充示意图，在数字左侧补零达到最小显示宽度](figures/16-14.png)

**变化**　要把编号改成三位数，哪些测试结果不应变？

**初阶**

```text
原任务　做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号，
同名者都保留，显示总人数。不要联网。
参考片段　只输入空行会得到空数组、空字符串和人数 0。
按以下新条件处理　要把编号改成三位数，哪些测试结果不应变？
```

**中阶**

```text
原任务　做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号，
同名者都保留，显示总人数。不要联网。
参考片段　只输入空行会得到空数组、空字符串和人数 0。
按以下新条件处理　要把编号改成三位数，哪些测试结果不应变？
测试1、99、100和1000，明确不允许截断。
```

**高阶**

```text
原任务　做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号，
同名者都保留，显示总人数。不要联网。
参考片段　只输入空行会得到空数组、空字符串和人数 0。
按以下新条件处理　要把编号改成三位数，哪些测试结果不应变？
测试1、99、100和1000，明确不允许截断。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
给一个最小输入、精确预期和一个会使粗糙实现失败的用例。
```

**软件工程师的判断依据**　补零只改展示。用第1000项检验实现是否错误截断，也能防止产生看似相同的编号。

<details>
<summary>展开看调整方法与参考答案</summary>

姓名顺序、人数、同名记录和内部空格都不应改变。只更新编号文本的预期值。若规则为至少三位，则1、99、100、1000分别显示001、099、100、1000。

</details>

<a id="zh-15"></a>

### 15　刷新后恢复

[English](#en-15) · [本页目录](#zh) · [数据边界](05-数据边界.md) · [数据最小化](#zh-08)

**本地持久化 · Local persistence**　让数据留在设备上并跨页面刷新保存。　[术语表](#zh-terms)

![本地持久化示意图，让数据留在设备上并跨页面刷新保存](figures/16-15.png)

**变化**　若需要刷新后恢复，必须重新说明哪项存储约定？

**初阶**

```text
原任务　做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号，
同名者都保留，显示总人数。不要联网。
参考片段　清空后可撤销一次，选择彻底清除后同时丢弃撤销缓存。
按以下新条件处理　若需要刷新后恢复，必须重新说明哪项存储约定？
```

**中阶**

```text
原任务　做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号，
同名者都保留，显示总人数。不要联网。
参考片段　清空后可撤销一次，选择彻底清除后同时丢弃撤销缓存。
按以下新条件处理　若需要刷新后恢复，必须重新说明哪项存储约定？
对照仅内存和本地保存的清除入口、期限和说明。
```

**高阶**

```text
原任务　做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号，
同名者都保留，显示总人数。不要联网。
参考片段　清空后可撤销一次，选择彻底清除后同时丢弃撤销缓存。
按以下新条件处理　若需要刷新后恢复，必须重新说明哪项存储约定？
对照仅内存和本地保存的清除入口、期限和说明。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
给一个最小输入、精确预期和一个会使粗糙实现失败的用例。
```

**软件工程师的判断依据**　跨刷新恢复意味着数据比当前页面活得更久。使用者需要知道谁还能看到名单以及怎样清除。

<details>
<summary>展开看调整方法与参考答案</summary>

重写保存位置、保留期限和删除方式，并说明刷新后谁还能读取保存的内容。

</details>

<a id="zh-16"></a>

### 16　无法选中

[English](#en-16) · [本页目录](#zh) · [错误与恢复](06-错误与恢复.md) · [错误恢复](#zh-09)

**降级方案 · Graceful degradation**　主要功能不可用时保留基本操作。　[术语表](#zh-terms)

![降级方案示意图，主要功能不可用时保留基本操作](figures/16-16.png)

**变化**　若结果框也不能选中，该怎样提供备用路径？

**初阶**

```text
原任务　做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号，
同名者都保留，显示总人数。不要联网。
参考片段　“未能自动复制。名单仍在下方，请选中后手动复制。”
按以下新条件处理　若结果框也不能选中，该怎样提供备用路径？
```

**中阶**

```text
原任务　做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号，
同名者都保留，显示总人数。不要联网。
参考片段　“未能自动复制。名单仍在下方，请选中后手动复制。”
按以下新条件处理　若结果框也不能选中，该怎样提供备用路径？
给纯文本备用出口与键盘验证步骤，不引入网络传输。
```

**高阶**

```text
原任务　做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号，
同名者都保留，显示总人数。不要联网。
参考片段　“未能自动复制。名单仍在下方，请选中后手动复制。”
按以下新条件处理　若结果框也不能选中，该怎样提供备用路径？
给纯文本备用出口与键盘验证步骤，不引入网络传输。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
给一个最小输入、精确预期和一个会使粗糙实现失败的用例。
```

**软件工程师的判断依据**　复制按钮与文本选择若依赖同一故障控件，备用操作也会失败。用可聚焦的独立文本区域复测。

<details>
<summary>展开看调整方法与参考答案</summary>

可把结果放到可选中的只读文本框，提供全选操作并保留原始输入，别在失败时清空。

</details>

<a id="zh-17"></a>

### 17　撤销后重贴

[English](#en-17) · [本页目录](#zh) · [交付验收](07-交付验收.md) · [交付测试](#zh-10)

**状态一致性 · State consistency**　输入、显示结果和复制内容对应同一版本。　[术语表](#zh-terms)

![状态一致性示意图，输入、显示结果和复制内容对应同一版本](figures/16-17.png)

**变化**　撤销后再粘贴新名单，旧的结果还能被复制吗？

**初阶**

```text
原任务　做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号，
同名者都保留，显示总人数。不要联网。
参考片段　依次输入“小安”“A&B”“小安”，核对人数 3、顺序不变、符号原样显示。
按以下新条件处理　撤销后再粘贴新名单，旧的结果还能被复制吗？
```

**中阶**

```text
原任务　做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号，
同名者都保留，显示总人数。不要联网。
参考片段　依次输入“小安”“A&B”“小安”，核对人数 3、顺序不变、符号原样显示。
按以下新条件处理　撤销后再粘贴新名单，旧的结果还能被复制吗？
写按键序列、当前有效内容与复制结果三列验收表。
```

**高阶**

```text
原任务　做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号，
同名者都保留，显示总人数。不要联网。
参考片段　依次输入“小安”“A&B”“小安”，核对人数 3、顺序不变、符号原样显示。
按以下新条件处理　撤销后再粘贴新名单，旧的结果还能被复制吗？
写按键序列、当前有效内容与复制结果三列验收表。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
给一个最小输入、精确预期和一个会使粗糙实现失败的用例。
```

**软件工程师的判断依据**　撤销和粘贴都会改变当前输入。每次变化后都核对可复制内容，才能发现屏幕和剪贴板的版本差。

<details>
<summary>展开看调整方法与参考答案</summary>

只能复制与当前输入一致的新名单。若旧结果仍显示，应先标记过期并停用复制。

</details>

## 交付前检查

> **时长换算器**　将非负整数分钟转成小时和余下分钟，纯前端。

<a id="zh-18"></a>

### 18　整数边界

[English](#en-18) · [本页目录](#zh) · [空值处理](#zh-19)

**边界值分析 · Boundary value analysis**　在规则切换点及其两侧选取测试输入。　[术语表](#zh-terms)

![边界值分析示意图，在规则切换点及其两侧选取测试输入](figures/16-18.png)

**适合**　写换算函数。

**初阶**

```text
时长换算器。将非负整数分钟转成小时和余下分钟，纯前端。
写换算函数。
```

**中阶**

```text
时长换算器。将非负整数分钟转成小时和余下分钟，纯前端。
写换算函数。用59、60、61验证商和余数。
```

**高阶**

```text
时长换算器。将非负整数分钟转成小时和余下分钟，纯前端。
写换算函数。用59、60、61验证商和余数。
给边界输入与明确预期，不声称已经运行。
把空输入、零、六十与负数分开验收，指出界面应该保留或清掉的旧结果。
```

**软件工程师为什么这样做**　整点容易出现60分钟余数。示例是规格的一部分。

> **示例或检查点**　60应为1小时0分。

<a id="zh-19"></a>

### 19　空值处理

[English](#en-19) · [本页目录](#zh) · [可访问性](#zh-20)

**空值校验 · Missing input validation**　区分未填写、纯空白和合法零值。　[术语表](#zh-terms)

![空值校验示意图，区分未填写、纯空白和合法零值](figures/16-19.png)

**适合**　区分空白与零。

**初阶**

```text
时长换算器。将非负整数分钟转成小时和余下分钟，纯前端。
区分空白与零。
```

**中阶**

```text
时长换算器。将非负整数分钟转成小时和余下分钟，纯前端。
区分空白与零。先查原始输入再转数字，保留合法零。
```

**高阶**

```text
时长换算器。将非负整数分钟转成小时和余下分钟，纯前端。
区分空白与零。先查原始输入再转数字，保留合法零。
给边界输入与明确预期，不声称已经运行。
把空输入、零、六十与负数分开验收，指出界面应该保留或清掉的旧结果。
```

**软件工程师为什么这样做**　自动转换可能吞掉空值。示例是规格的一部分。

> **示例或检查点**　空白提示输入，零显示0分。

<a id="zh-20"></a>

### 20　可访问性

[English](#en-20) · [本页目录](#zh) · [整数边界](#zh-18)

**无障碍访问 · Accessibility**　让不同能力和交互方式的用户都能完成任务。　[术语表](#zh-terms)

![无障碍访问示意图，让不同能力和交互方式的用户都能完成任务](figures/16-20.png)

**适合**　设计键盘操作。

**初阶**

```text
时长换算器。将非负整数分钟转成小时和余下分钟，纯前端。
设计键盘操作。
```

**中阶**

```text
时长换算器。将非负整数分钟转成小时和余下分钟，纯前端。
设计键盘操作。关联输入标签和错误文本，检查焦点与结果通知。
```

**高阶**

```text
时长换算器。将非负整数分钟转成小时和余下分钟，纯前端。
设计键盘操作。关联输入标签和错误文本，检查焦点与结果通知。
给边界输入与明确预期，不声称已经运行。
把空输入、零、六十与负数分开验收，指出界面应该保留或清掉的旧结果。
```

**软件工程师为什么这样做**　只靠红色无法说明错误原因。示例是规格的一部分。

> **示例或检查点**　写明请输入非负整数。

## 扩展术语分级练习

<a id="zh-x01"></a>

### 扩展 01　最小可行产品 · Minimum viable product · MVP

[English](#en-x01) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　足以验证关键使用假设的最小可用版本。

![最小可行产品示意图，足以验证关键使用假设的最小可用版本](figures/16-21.png)

**初阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
限定第一版范围。
```

**中阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
限定第一版范围。只做输入、分组和结果区，说明为何不用账号。
```

**高阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
限定第一版范围。只做输入、分组和结果区，说明为何不用账号。
提供可运行的单页代码，以甲、空行、乙、甲测试，
写出两组预期结果并检查重复点击。以「最小可行产品」为重点，
解释一处判断及其依据。
```

**开发者为什么这样做**　先验证核心流程可避免为未知需求增加负担。

<a id="zh-x02"></a>

### 扩展 02　空白字符 · Whitespace

[English](#en-x02) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　包括空格、制表符和换行等字符。

![空白字符示意图，包括空格、制表符和换行等字符](figures/16-22.png)

**初阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
清理多余空格。
```

**中阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
清理多余空格。去掉行首尾空白，保留姓名内部空格。
```

**高阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
清理多余空格。去掉行首尾空白，保留姓名内部空格。提供可运行的单页代码，以甲、
空行、乙、甲测试，写出两组预期结果并检查重复点击。以「空白字符」为重点，
解释一处判断及其依据。
```

**开发者为什么这样做**　按所有空格拆分会破坏复姓或多词姓名。

<a id="zh-x03"></a>

### 扩展 03　空状态 · Empty state

[English](#en-x03) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　没有可展示数据时的界面。

![空状态示意图，没有可展示数据时的界面](figures/16-23.png)

**初阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
处理无人输入。
```

**中阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
处理无人输入。纯空白时清空旧名单并显示输入提示。
```

**高阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
处理无人输入。纯空白时清空旧名单并显示输入提示。提供可运行的单页代码，以甲、
空行、乙、甲测试，写出两组预期结果并检查重复点击。以「空状态」为重点，
解释一处判断及其依据。
```

**开发者为什么这样做**　旧名单会让用户误认新分组已成功。

<a id="zh-x04"></a>

### 扩展 04　取余 · Remainder

[English](#en-x04) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　整数相除后余下的部分。

![取余示意图，整数相除后余下的部分](figures/16-24.png)

**初阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
计算分组下标。
```

**中阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
计算分组下标。过滤空行后从零编号，用序号除二的余数选组。
```

**高阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
计算分组下标。过滤空行后从零编号，用序号除二的余数选组。
提供可运行的单页代码，以甲、空行、乙、甲测试，
写出两组预期结果并检查重复点击。以「取余」为重点，解释一处判断及其依据。
```

**开发者为什么这样做**　先编号会让空行占掉轮次。

<a id="zh-x05"></a>

### 扩展 05　内存状态 · In-memory state

[English](#en-x05) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　只在当前运行环境中保留的数据。

![内存状态示意图，只在当前运行环境中保留的数据](figures/16-25.png)

**初阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
说明名单保存在哪。
```

**中阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
说明名单保存在哪。仅在当前页面变量中维护结果，不写持久存储。
```

**高阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
说明名单保存在哪。仅在当前页面变量中维护结果，不写持久存储。
提供可运行的单页代码，以甲、空行、乙、甲测试，
写出两组预期结果并检查重复点击。以「内存状态」为重点，解释一处判断及其依据。
```

**开发者为什么这样做**　短期任务无需跨会话保留名单。

<a id="zh-x06"></a>

### 扩展 06　只读控件 · Read-only control

[English](#en-x06) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　允许查看内容但限制直接修改的控件。

![只读控件示意图，允许查看内容但限制直接修改的控件](figures/16-26.png)

**初阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
让结果可复制。
```

**中阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
让结果可复制。用带标签的只读文本框并保留键盘选择。
```

**高阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
让结果可复制。用带标签的只读文本框并保留键盘选择。提供可运行的单页代码，
以甲、空行、乙、甲测试，写出两组预期结果并检查重复点击。
以「只读控件」为重点，解释一处判断及其依据。
```

**开发者为什么这样做**　只读可减少误改，同时允许选择内容。

<a id="zh-x07"></a>

### 扩展 07　测试用例 · Test case

[English](#en-x07) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　一组前提、操作、输入和预期结果。

![测试用例示意图，一组前提、操作、输入和预期结果](figures/16-27.png)

**初阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
列三个功能测试。
```

**中阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
列三个功能测试。覆盖全空、奇数行和同名，分别列输入输出。
```

**高阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
列三个功能测试。覆盖全空、奇数行和同名，分别列输入输出。
提供可运行的单页代码，以甲、空行、乙、甲测试，
写出两组预期结果并检查重复点击。以「测试用例」为重点，解释一处判断及其依据。
```

**开发者为什么这样做**　只有明确预期才能判断行为有没有变。

<a id="zh-x08"></a>

### 扩展 08　纯函数 · Pure function

[English](#en-x08) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　同样输入得到相同结果且不改动外部状态的函数。

![纯函数示意图，同样输入得到相同结果且不改动外部状态的函数](figures/16-28.png)

**初阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
抽出分组函数。
```

**中阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
抽出分组函数。以字符串为输入返回新数组，函数内不读页面。
```

**高阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
抽出分组函数。以字符串为输入返回新数组，函数内不读页面。
提供可运行的单页代码，以甲、空行、乙、甲测试，
写出两组预期结果并检查重复点击。以「纯函数」为重点，解释一处判断及其依据。
```

**开发者为什么这样做**　计算与界面分离便于独立测试。

<a id="zh-x09"></a>

### 扩展 09　幂等性 · Idempotence

[English](#en-x09) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　相同操作重复执行后状态与执行一次一致。

![幂等性示意图，相同操作重复执行后状态与执行一次一致](figures/16-29.png)

**初阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
防止重复追加。
```

**中阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
防止重复追加。每次重新计算并替换结果，不去重姓名。
```

**高阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
防止重复追加。每次重新计算并替换结果，不去重姓名。提供可运行的单页代码，
以甲、空行、乙、甲测试，写出两组预期结果并检查重复点击。以「幂等性」为重点，
解释一处判断及其依据。
```

**开发者为什么这样做**　重复操作和重复输入代表不同问题。

<a id="zh-x10"></a>

### 扩展 10　事件驱动 · Event-driven design

[English](#en-x10) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　由点击等事件触发相应处理。

![事件驱动示意图，由点击等事件触发相应处理](figures/16-30.png)

**初阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
绑定分组动作。
```

**中阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
绑定分组动作。只初始化一次处理器，让按键提交也走同一路径。
```

**高阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
绑定分组动作。只初始化一次处理器，让按键提交也走同一路径。
提供可运行的单页代码，以甲、空行、乙、甲测试，
写出两组预期结果并检查重复点击。以「事件驱动」为重点，解释一处判断及其依据。
```

**开发者为什么这样做**　两条独立路径容易产生不同结果。

<a id="zh-x11"></a>

### 扩展 11　语义化标记 · Semantic HTML

[English](#en-x11) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　选择能表达内容角色的网页元素。

![语义化标记示意图，选择能表达内容角色的网页元素](figures/16-31.png)

**初阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
改进表单结构。
```

**中阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
改进表单结构。使用标签、提交按钮和两组标题。
```

**高阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
改进表单结构。使用标签、提交按钮和两组标题。提供可运行的单页代码，以甲、
空行、乙、甲测试，写出两组预期结果并检查重复点击。以「语义化标记」为重点，
解释一处判断及其依据。
```

**开发者为什么这样做**　清楚的元素角色帮助辅助技术识别控件。

<a id="zh-x12"></a>

### 扩展 12　时间复杂度 · Time complexity

[English](#en-x12) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　输入规模增加时计算工作量的变化趋势。

![时间复杂度示意图，输入规模增加时计算工作量的变化趋势](figures/16-32.png)

**初阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
分析分组效率。
```

**中阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
分析分组效率。区分字符总数和行数，逐步计算扫描与分配成本。
```

**高阶**

```text
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。
分析分组效率。区分字符总数和行数，逐步计算扫描与分配成本。
提供可运行的单页代码，以甲、空行、乙、甲测试，
写出两组预期结果并检查重复点击。以「时间复杂度」为重点，
解释一处判断及其依据。
```

**开发者为什么这样做**　超长姓名让行数无法完全表示输入大小。

[首页](../../README.md) · [分区](../README.md) · [场景总览](../16-小工具开发.md)

---

<a id="english"></a>

[简体中文 ↑](#zh) · **English**

[Home](../../README.md#english) · [Category](../README.md#english) · [Task overview](../16-小工具开发.md#english)

# Building a utility · 72 choices at three levels

> [**Illustrated terms · 40**](field.md#english)　[UI and interaction](field.md#en-g1) · [Data and events](field.md#en-g2) · [Async and testing](field.md#en-g3)

> [Glossary](#en-terms) · [12 additional terms](#en-more) · [Jump to prompts](#en-01) · [All terms](../../TERMS.md#en-t16)

**Pick a task and copy any level.** Start with a simple request, specify the deliverable, or add a professional check. Each entry explains the choice. Replace the practice scenarios and numbers with your own facts.

**Start with your goal**　[Repeated entry](#en-01) · [Manual sorting](#en-02) · [Recalculation](#en-03)

**Work through one case**　[Vertical slice](#en-04) · [Line endings](#en-05) · [Stale output](#en-06) · [Assignment](#en-07) · [Data scope](#en-08) · [Recovery](#en-09) · [Acceptance](#en-10)

**Change a constraint**　[Count only](#en-11) · [Embedded commas](#en-12) · [Live update](#en-13) · [Padded numbering](#en-14) · [Restore on reload](#en-15) · [Unselectable output](#en-16) · [Paste after undo](#en-17)

**Check before delivery**　[Integer boundary](#en-18) · [Empty input](#en-19) · [Accessibility](#en-20)

![Out-of-order results](guide.svg)

A starts before B. B finishes first and is displayed. Discard the late result from A.　[Race condition](field.md#en-p30)

<a id="en-terms"></a>

## Terminology at a glance

Select a term for its exercise. The last column shows one application of the concept.

| Term | 中文 | Plain meaning | Exercise |
| --- | --- | --- | --- |
| [Form reset](#en-01) | 表单重置 | Determine which fields return to defaults after submission. | Repeated entry |
| [Input normalization](#en-02) | 输入规范化 | Convert equivalent inputs into a consistent representation. | Manual sorting |
| [Type conversion](#en-03) | 类型转换 | Convert input strings to numeric values before calculation. | Recalculation |
| [Vertical slice](#en-04) | 纵向切片 | Implement one thin end-to-end feature. | Vertical slice |
| [Line ending](#en-05) | 换行符 | Characters marking a line boundary, such as LF or CRLF. | Line endings |
| [Stale state](#en-06) | 过期状态 | Displayed output still corresponds to earlier input. | Stale output |
| [Round-robin assignment](#en-07) | 轮询分配 | Assign items to groups in repeating order. | Assignment |
| [Data minimization](#en-08) | 数据最小化 | Handle only data needed for the task. | Data scope |
| [Undoable action](#en-09) | 可撤销操作 | Allow restoration of the prior state. | Recovery |
| [Acceptance testing](#en-10) | 验收测试 | Check delivered behavior against agreed needs. | Acceptance |
| [Scope reduction](#en-11) | 范围裁剪 | Remove features unnecessary for the goal. | Count only |
| [Delimiter](#en-12) | 分隔符 | A character marking field or record boundaries. | Embedded commas |
| [Reactive update](#en-13) | 响应式更新 | Refresh dependent output when the input changes. | Live update |
| [Zero padding](#en-14) | 前导零填充 | Add leading zeros to reach a minimum display width. | Padded numbering |
| [Local persistence](#en-15) | 本地持久化 | Store data on the device across page reloads. | Restore on reload |
| [Graceful degradation](#en-16) | 降级方案 | Keep a basic workflow when a preferred feature fails. | Unselectable output |
| [State consistency](#en-17) | 状态一致性 | Input, display and copied output match one version. | Paste after undo |
| [Boundary value analysis](#en-18) | 边界值分析 | Test at a transition and on either side. | Integer boundary |
| [Missing input validation](#en-19) | 空值校验 | Distinguish missing input, whitespace and valid zero. | Empty input |
| [Accessibility](#en-20) | 无障碍访问 | Support people with different abilities and input methods. | Accessibility |

<a id="en-more"></a>

**12 additional terms**　Select a term in the first column for bilingual definitions, three standalone prompts and professional reasoning.

| Additional term | 中文 | Plain meaning | Further reading |
| --- | --- | --- | --- |
| [Minimum viable product · MVP](#en-x01) | 最小可行产品 | Smallest usable version that tests an important assumption. | [Minimum feature set](01-最小功能.md#english) |
| [Whitespace](#en-x02) | 空白字符 | Characters such as spaces, tabs and line breaks. | [Input rules](02-输入规则.md#english) |
| [Empty state](#en-x03) | 空状态 | Interface shown when no data is available. | [Interface states](03-界面状态.md#english) |
| [Remainder](#en-x04) | 取余 | Amount left after integer division. | [Processing logic](04-数据处理.md#english) |
| [In-memory state](#en-x05) | 内存状态 | Data retained in the current running instance. | [Data boundaries](05-数据边界.md#english) |
| [Read-only control](#en-x06) | 只读控件 | A control that displays content without direct editing. | [Copy recovery](06-错误与恢复.md#english) |
| [Test case](#en-x07) | 测试用例 | A set of conditions, actions, inputs and expected results. | [Acceptance tests](07-交付验收.md#english) |
| [Pure function](#en-x08) | 纯函数 | A function with deterministic output and no side effects. | [Worked example](#en-x08) |
| [Idempotence](#en-x09) | 幂等性 | Repeating an operation leaves the same state as applying it once. | [Worked example](#en-x09) |
| [Event-driven design](#en-x10) | 事件驱动 | Handling work in response to events such as clicks. | [Worked example](#en-x10) |
| [Semantic HTML](#en-x11) | 语义化标记 | Using elements that convey the role of content. | [Worked example](#en-x11) |
| [Time complexity](#en-x12) | 时间复杂度 | How computation grows with input size. | [Worked example](#en-x12) |

[Contents](#english) · [Chinese glossary](#zh-terms) · [All terms](../../TERMS.md#en-t16)

## One edit that matters

| Weak draft | Revision | Why it helps |
| --- | --- | --- |
| Deduplicate names before numbering. | Remove blank lines and number both entries sharing a name. | Names need not be unique and deduplication may erase people. |

## Find a practice case by lesson

| Lesson | Applied example | New constraint |
| --- | --- | --- |
| [Minimum feature set](01-最小功能.md#english) | [Vertical slice](#en-04) | [Count only](#en-11) |
| [Input rules](02-输入规则.md#english) | [Line endings](#en-05) | [Embedded commas](#en-12) |
| [Interface states](03-界面状态.md#english) | [Stale output](#en-06) | [Live update](#en-13) |
| [Processing logic](04-数据处理.md#english) | [Assignment](#en-07) | [Padded numbering](#en-14) |
| [Data boundaries](05-数据边界.md#english) | [Data scope](#en-08) | [Restore on reload](#en-15) |
| [Copy recovery](06-错误与恢复.md#english) | [Recovery](#en-09) | [Unselectable output](#en-16) |
| [Acceptance tests](07-交付验收.md#english) | [Acceptance](#en-10) | [Paste after undo](#en-17) |

## Start with your goal

> **Reading log utility**　Offline page for title and daily reading minutes. No server storage.

<a id="en-01"></a>

### 01　Repeated entry

[简体中文](#zh-01) · [Contents](#english) · [Manual sorting](#en-02)

**Form reset · 表单重置**　Determine which fields return to defaults after submission.　[Glossary](#en-terms)

![Form reset — Determine which fields return to defaults after submission](figures/16-01.png)

**Use for**　Avoid retyping the title.

**Beginner**

```text
Reading log utility. Offline page for title and daily reading minutes. No server
storage.
Avoid retyping the title.
```

**Intermediate**

```text
Reading log utility. Offline page for title and daily reading minutes. No server
storage.
Avoid retyping the title. Clear minutes after save, allow title change and warn
about refresh loss.
```

**Advanced**

```text
Reading log utility. Offline page for title and daily reading minutes. No server
storage.
Avoid retyping the title. Clear minutes after save, allow title change and warn
about refresh loss.
Provide minimal implementation and one manual test. Separate expected and
observed.
Test repeated entry for one book and a midstream title change. Verify which
minutes belong to which book.
```

**Professional reasoning · Software engineer**　Keeping all fields invites stale input. Generated code has not necessarily been tested.

> **Example or check**　Minutes should clear before entry two.

<a id="en-02"></a>

### 02　Manual sorting

[简体中文](#zh-02) · [Contents](#english) · [Recalculation](#en-03)

**Input normalization · 输入规范化**　Convert equivalent inputs into a consistent representation.　[Glossary](#en-terms)

![Input normalization — Convert equivalent inputs into a consistent representation](figures/16-02.png)

**Use for**　Group entries by title.

**Beginner**

```text
Reading log utility. Offline page for title and daily reading minutes. No server
storage.
Group entries by title.
```

**Intermediate**

```text
Reading log utility. Offline page for title and daily reading minutes. No server
storage.
Group entries by title. Trim outer spaces only and retain source order.
```

**Advanced**

```text
Reading log utility. Offline page for title and daily reading minutes. No server
storage.
Group entries by title. Trim outer spaces only and retain source order.
Provide minimal implementation and one manual test. Separate expected and
observed.
Test repeated entry for one book and a midstream title change. Verify which
minutes belong to which book.
```

**Professional reasoning · Software engineer**　Fuzzy matching may merge distinct books. Generated code has not necessarily been tested.

> **Example or check**　Keep volume one and two separate.

<a id="en-03"></a>

### 03　Recalculation

[简体中文](#zh-03) · [Contents](#english) · [Repeated entry](#en-01)

**Type conversion · 类型转换**　Convert input strings to numeric values before calculation.　[Glossary](#en-terms)

![Type conversion — Convert input strings to numeric values before calculation](figures/16-03.png)

**Use for**　Total daily minutes.

**Beginner**

```text
Reading log utility. Offline page for title and daily reading minutes. No server
storage.
Total daily minutes.
```

**Intermediate**

```text
Reading log utility. Offline page for title and daily reading minutes. No server
storage.
Total daily minutes. Require nonnegative integers. Validate each row before
summing.
```

**Advanced**

```text
Reading log utility. Offline page for title and daily reading minutes. No server
storage.
Total daily minutes. Require nonnegative integers. Validate each row before
summing.
Provide minimal implementation and one manual test. Separate expected and
observed.
Test repeated entry for one book and a midstream title change. Verify which
minutes belong to which book.
```

**Professional reasoning · Software engineer**　Joining strings makes 10 and 5 into 105. Generated code has not necessarily been tested.

> **Example or check**　Expect 15 minutes.

## Work through one case

> **Offline group maker**　Names by line, alternating into two groups. Allow duplicates. Offline, no persistence.

<a id="en-04"></a>

### 04　Vertical slice

[简体中文](#zh-04) · [Contents](#english) · [Minimum feature set](01-最小功能.md#english) · [Count only](#en-11)

**Vertical slice · 纵向切片**　Implement one thin end-to-end feature.　[Glossary](#en-terms)

![Vertical slice — Implement one thin end-to-end feature](figures/16-04.png)

**Use for**　Scope a working slice.

**Beginner**

```text
Offline group maker. Names by line, alternating into two groups. Allow duplicates.
Offline, no persistence.
Scope a working slice.
```

**Intermediate**

```text
Offline group maker. Names by line, alternating into two groups. Allow duplicates.
Offline, no persistence.
Scope a working slice. Cover paste through display. Exclude randomization and
export.
```

**Advanced**

```text
Offline group maker. Names by line, alternating into two groups. Allow duplicates.
Offline, no persistence.
Scope a working slice. Cover paste through display. Exclude randomization and
export.
Give a snippet, input-output fixture and state to retain on failure.
Trace four lines containing A, blank, B, A. Verify where both A entries land.
```

**Professional reasoning · Software engineer**　Deterministic order makes output auditable. Repeatable inputs provide a regression baseline.

> **Example or check**　A B C becomes A C and B.

<a id="en-05"></a>

### 05　Line endings

[简体中文](#zh-05) · [Contents](#english) · [Input rules](02-输入规则.md#english) · [Embedded commas](#en-12)

**Line ending · 换行符**　Characters marking a line boundary, such as LF or CRLF.　[Glossary](#en-terms)

![Line ending — Characters marking a line boundary, such as LF or CRLF](figures/16-05.png)

**Use for**　Handle mixed line endings.

**Beginner**

```text
Offline group maker. Names by line, alternating into two groups. Allow duplicates.
Offline, no persistence.
Handle mixed line endings.
```

**Intermediate**

```text
Offline group maker. Names by line, alternating into two groups. Allow duplicates.
Offline, no persistence.
Handle mixed line endings. Cover CRLF, blank and whitespace-only lines.
```

**Advanced**

```text
Offline group maker. Names by line, alternating into two groups. Allow duplicates.
Offline, no persistence.
Handle mixed line endings. Cover CRLF, blank and whitespace-only lines.
Give a snippet, input-output fixture and state to retain on failure.
Trace four lines containing A, blank, B, A. Verify where both A entries land.
```

**Professional reasoning · Software engineer**　Empty turns change assignment. Repeatable inputs provide a regression baseline.

> **Example or check**　Filter blanks before indexing.

<a id="en-06"></a>

### 06　Stale output

[简体中文](#zh-06) · [Contents](#english) · [Interface states](03-界面状态.md#english) · [Live update](#en-13)

**Stale state · 过期状态**　Displayed output still corresponds to earlier input.　[Glossary](#en-terms)

![Stale state — Displayed output still corresponds to earlier input](figures/16-06.png)

**Use for**　Prevent stale groups after edits.

**Beginner**

```text
Offline group maker. Names by line, alternating into two groups. Allow duplicates.
Offline, no persistence.
Prevent stale groups after edits.
```

**Intermediate**

```text
Offline group maker. Names by line, alternating into two groups. Allow duplicates.
Offline, no persistence.
Prevent stale groups after edits. Map edit to recompute states and button rules.
```

**Advanced**

```text
Offline group maker. Names by line, alternating into two groups. Allow duplicates.
Offline, no persistence.
Prevent stale groups after edits. Map edit to recompute states and button rules.
Give a snippet, input-output fixture and state to retain on failure.
Trace four lines containing A, blank, B, A. Verify where both A entries land.
```

**Professional reasoning · Software engineer**　Stale results look usable. Repeatable inputs provide a regression baseline.

> **Example or check**　Mark stale immediately on edit.

<a id="en-07"></a>

### 07　Assignment

[简体中文](#zh-07) · [Contents](#english) · [Processing logic](04-数据处理.md#english) · [Padded numbering](#en-14)

**Round-robin assignment · 轮询分配**　Assign items to groups in repeating order.　[Glossary](#en-terms)

![Round-robin assignment — Assign items to groups in repeating order](figures/16-07.png)

**Use for**　Write alternating assignment.

**Beginner**

```text
Offline group maker. Names by line, alternating into two groups. Allow duplicates.
Offline, no persistence.
Write alternating assignment.
```

**Intermediate**

```text
Offline group maker. Names by line, alternating into two groups. Allow duplicates.
Offline, no persistence.
Write alternating assignment. Use zero-based parity and test odd counts.
```

**Advanced**

```text
Offline group maker. Names by line, alternating into two groups. Allow duplicates.
Offline, no persistence.
Write alternating assignment. Use zero-based parity and test odd counts.
Give a snippet, input-output fixture and state to retain on failure.
Trace four lines containing A, blank, B, A. Verify where both A entries land.
```

**Professional reasoning · Software engineer**　Index origin determines the first group. Repeatable inputs provide a regression baseline.

> **Example or check**　Five should split three and two.

<a id="en-08"></a>

### 08　Data scope

[简体中文](#zh-08) · [Contents](#english) · [Data boundaries](05-数据边界.md#english) · [Restore on reload](#en-15)

**Data minimization · 数据最小化**　Handle only data needed for the task.　[Glossary](#en-terms)

![Data minimization — Handle only data needed for the task](figures/16-08.png)

**Use for**　Explain where names remain.

**Beginner**

```text
Offline group maker. Names by line, alternating into two groups. Allow duplicates.
Offline, no persistence.
Explain where names remain.
```

**Intermediate**

```text
Offline group maker. Names by line, alternating into two groups. Allow duplicates.
Offline, no persistence.
Explain where names remain. Review network, browser storage and logs.
```

**Advanced**

```text
Offline group maker. Names by line, alternating into two groups. Allow duplicates.
Offline, no persistence.
Explain where names remain. Review network, browser storage and logs.
Give a snippet, input-output fixture and state to retain on failure.
Trace four lines containing A, blank, B, A. Verify where both A entries land.
```

**Professional reasoning · Software engineer**　Offline use can still leave local traces. Repeatable inputs provide a regression baseline.

> **Example or check**　Keep names out of logs.

<a id="en-09"></a>

### 09　Recovery

[简体中文](#zh-09) · [Contents](#english) · [Copy recovery](06-错误与恢复.md#english) · [Unselectable output](#en-16)

**Undoable action · 可撤销操作**　Allow restoration of the prior state.　[Glossary](#en-terms)

![Undoable action — Allow restoration of the prior state](figures/16-09.png)

**Use for**　Handle empty input and accidental clear.

**Beginner**

```text
Offline group maker. Names by line, alternating into two groups. Allow duplicates.
Offline, no persistence.
Handle empty input and accidental clear.
```

**Intermediate**

```text
Offline group maker. Names by line, alternating into two groups. Allow duplicates.
Offline, no persistence.
Handle empty input and accidental clear. Explain empty input and let users cancel
clearing.
```

**Advanced**

```text
Offline group maker. Names by line, alternating into two groups. Allow duplicates.
Offline, no persistence.
Handle empty input and accidental clear. Explain empty input and let users cancel
clearing.
Give a snippet, input-output fixture and state to retain on failure.
Trace four lines containing A, blank, B, A. Verify where both A entries land.
```

**Professional reasoning · Software engineer**　Canceling avoids relying on backups. Repeatable inputs provide a regression baseline.

> **Example or check**　Keep input and results after cancellation.

<a id="en-10"></a>

### 10　Acceptance

[简体中文](#zh-10) · [Contents](#english) · [Acceptance tests](07-交付验收.md#english) · [Paste after undo](#en-17)

**Acceptance testing · 验收测试**　Check delivered behavior against agreed needs.　[Glossary](#en-terms)

![Acceptance testing — Check delivered behavior against agreed needs](figures/16-10.png)

**Use for**　Draft three acceptance cases.

**Beginner**

```text
Offline group maker. Names by line, alternating into two groups. Allow duplicates.
Offline, no persistence.
Draft three acceptance cases.
```

**Intermediate**

```text
Offline group maker. Names by line, alternating into two groups. Allow duplicates.
Offline, no persistence.
Draft three acceptance cases. Cover duplicates, blanks and edits. Check total
preservation.
```

**Advanced**

```text
Offline group maker. Names by line, alternating into two groups. Allow duplicates.
Offline, no persistence.
Draft three acceptance cases. Cover duplicates, blanks and edits. Check total
preservation.
Give a snippet, input-output fixture and state to retain on failure.
Trace four lines containing A, blank, B, A. Verify where both A entries land.
```

**Professional reasoning · Software engineer**　Totals detect omissions but not order. Repeatable inputs provide a regression baseline.

> **Example or check**　Check member positions too.

## Change a constraint

Each variation includes the original brief and a new condition. Let the new condition take priority. Try the task before revealing the suggested answer.

<a id="en-11"></a>

### 11　Count only

[简体中文](#zh-11) · [Contents](#english) · [Minimum feature set](01-最小功能.md#english) · [Vertical slice](#en-04)

**Scope reduction · 范围裁剪**　Remove features unnecessary for the goal.　[Glossary](#en-terms)

![Scope reduction — Remove features unnecessary for the goal](figures/16-11.png)

**Change**　What if only the count matters?

**Beginner**

```text
Original task — Build an offline single-file web page. Paste one name per line.
Trim outer whitespace, ignore blank lines, number in order, retain identical names
and show a total. No network calls.
Reference — Alex, a blank line and Alex yield two numbered entries.
Apply this change — What if only the count matters?
```

**Intermediate**

```text
Original task — Build an offline single-file web page. Paste one name per line.
Trim outer whitespace, ignore blank lines, number in order, retain identical names
and show a total. No network calls.
Reference — Alex, a blank line and Alex yield two numbered entries.
Apply this change — What if only the count matters?
Retain cleanup and duplicate rules. Identify removable controls and regression
tests.
```

**Advanced**

```text
Original task — Build an offline single-file web page. Paste one name per line.
Trim outer whitespace, ignore blank lines, number in order, retain identical names
and show a total. No network calls.
Reference — Alex, a blank line and Alex yield two numbered entries.
Apply this change — What if only the count matters?
Retain cleanup and duplicate rules. Identify removable controls and regression
tests.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Give minimal input, exact expected output and a case that would break a naive
implementation.
```

**Professional reasoning · Software engineer**　Counts still depend on blank lines and duplicate names. Dropping unrelated features narrows testing while preserving core checks.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

Drop formatted numbering and copying the full list. Keep blank handling, duplicate preservation and total.

</details>

<a id="en-12"></a>

### 12　Embedded commas

[简体中文](#zh-12) · [Contents](#english) · [Input rules](02-输入规则.md#english) · [Line endings](#en-05)

**Delimiter · 分隔符**　A character marking field or record boundaries.　[Glossary](#en-terms)

![Delimiter — A character marking field or record boundaries](figures/16-12.png)

**Change**　Should commas start new names?

**Beginner**

```text
Original task — Build an offline single-file web page. Paste one name per line.
Trim outer whitespace, ignore blank lines, number in order, retain identical names
and show a total. No network calls.
Reference — “ Lin Yu ” becomes “Lin Yu,” preserving the space inside.
Apply this change — Should commas start new names?
```

**Intermediate**

```text
Original task — Build an offline single-file web page. Paste one name per line.
Trim outer whitespace, ignore blank lines, number in order, retain identical names
and show a total. No network calls.
Reference — “ Lin Yu ” becomes “Lin Yu,” preserving the space inside.
Apply this change — Should commas start new names?
Provide comma and space examples and exact row outputs.
```

**Advanced**

```text
Original task — Build an offline single-file web page. Paste one name per line.
Trim outer whitespace, ignore blank lines, number in order, retain identical names
and show a total. No network calls.
Reference — “ Lin Yu ” becomes “Lin Yu,” preserving the space inside.
Apply this change — Should commas start new names?
Provide comma and space examples and exact row outputs.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Give minimal input, exact expected output and a case that would break a naive
implementation.
```

**Professional reasoning · Software engineer**　One person per line already defines the delimiter. A second split on commas can turn one name into two records.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

No. One line defines one name. Commas can be part of it.

</details>

<a id="en-13"></a>

### 13　Live update

[简体中文](#zh-13) · [Contents](#english) · [Interface states](03-界面状态.md#english) · [Stale output](#en-06)

**Reactive update · 响应式更新**　Refresh dependent output when the input changes.　[Glossary](#en-terms)

![Reactive update — Refresh dependent output when the input changes](figures/16-13.png)

**Change**　What changes with live updates?

**Beginner**

```text
Original task — Build an offline single-file web page. Paste one name per line.
Trim outer whitespace, ignore blank lines, number in order, retain identical names
and show a total. No network calls.
Reference — After editing, show “Process again” and disable copy temporarily.
Apply this change — What changes with live updates?
```

**Intermediate**

```text
Original task — Build an offline single-file web page. Paste one name per line.
Trim outer whitespace, ignore blank lines, number in order, retain identical names
and show a total. No network calls.
Reference — After editing, show “Process again” and disable copy temporarily.
Apply this change — What changes with live updates?
Cover empty, editing, current and cleared states.
```

**Advanced**

```text
Original task — Build an offline single-file web page. Paste one name per line.
Trim outer whitespace, ignore blank lines, number in order, retain identical names
and show a total. No network calls.
Reference — After editing, show “Process again” and disable copy temporarily.
Apply this change — What changes with live updates?
Cover empty, editing, current and cleared states.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Give minimal input, exact expected output and a case that would break a naive
implementation.
```

**Professional reasoning · Software engineer**　Live computation shortens waiting, while empty input and copy failure remain. Show which input the current output reflects.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

The waiting state can disappear. Empty, copy success and copy failure states remain.

</details>

<a id="en-14"></a>

### 14　Padded numbering

[简体中文](#zh-14) · [Contents](#english) · [Processing logic](04-数据处理.md#english) · [Assignment](#en-07)

**Zero padding · 前导零填充**　Add leading zeros to reach a minimum display width.　[Glossary](#en-terms)

![Zero padding — Add leading zeros to reach a minimum display width](figures/16-14.png)

**Change**　What should survive a move to three-digit numbers?

**Beginner**

```text
Original task — Build an offline single-file web page. Paste one name per line.
Trim outer whitespace, ignore blank lines, number in order, retain identical names
and show a total. No network calls.
Reference — Blank lines alone yield an empty array, empty string and zero.
Apply this change — What should survive a move to three-digit numbers?
```

**Intermediate**

```text
Original task — Build an offline single-file web page. Paste one name per line.
Trim outer whitespace, ignore blank lines, number in order, retain identical names
and show a total. No network calls.
Reference — Blank lines alone yield an empty array, empty string and zero.
Apply this change — What should survive a move to three-digit numbers?
Test 1, 99, 100 and 1000 without truncation.
```

**Advanced**

```text
Original task — Build an offline single-file web page. Paste one name per line.
Trim outer whitespace, ignore blank lines, number in order, retain identical names
and show a total. No network calls.
Reference — Blank lines alone yield an empty array, empty string and zero.
Apply this change — What should survive a move to three-digit numbers?
Test 1, 99, 100 and 1000 without truncation.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Give minimal input, exact expected output and a case that would break a naive
implementation.
```

**Professional reasoning · Software engineer**　Padding affects display. Entry 1000 reveals truncation that could produce indistinguishable labels.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

Order, count, duplicates and internal spaces. Update only the expected numbering format. For a minimum width of three, display 1, 99, 100 and 1000 as 001, 099, 100 and 1000.

</details>

<a id="en-15"></a>

### 15　Restore on reload

[简体中文](#zh-15) · [Contents](#english) · [Data boundaries](05-数据边界.md#english) · [Data scope](#en-08)

**Local persistence · 本地持久化**　Store data on the device across page reloads.　[Glossary](#en-terms)

![Local persistence — Store data on the device across page reloads](figures/16-15.png)

**Change**　What if refreshing must restore the list?

**Beginner**

```text
Original task — Build an offline single-file web page. Paste one name per line.
Trim outer whitespace, ignore blank lines, number in order, retain identical names
and show a total. No network calls.
Reference — A normal clear can be undone once. A full page purge discards the undo
buffer too.
Apply this change — What if refreshing must restore the list?
```

**Intermediate**

```text
Original task — Build an offline single-file web page. Paste one name per line.
Trim outer whitespace, ignore blank lines, number in order, retain identical names
and show a total. No network calls.
Reference — A normal clear can be undone once. A full page purge discards the undo
buffer too.
Apply this change — What if refreshing must restore the list?
Compare memory-only and local retention with deletion controls, duration and
notice.
```

**Advanced**

```text
Original task — Build an offline single-file web page. Paste one name per line.
Trim outer whitespace, ignore blank lines, number in order, retain identical names
and show a total. No network calls.
Reference — A normal clear can be undone once. A full page purge discards the undo
buffer too.
Apply this change — What if refreshing must restore the list?
Compare memory-only and local retention with deletion controls, duration and
notice.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Give minimal input, exact expected output and a case that would break a naive
implementation.
```

**Professional reasoning · Software engineer**　Restoration outlives the page. Users need to know who can still see the list and how to clear it.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

Specify storage location, retention period, access and deletion behavior.

</details>

<a id="en-16"></a>

### 16　Unselectable output

[简体中文](#zh-16) · [Contents](#english) · [Copy recovery](06-错误与恢复.md#english) · [Recovery](#en-09)

**Graceful degradation · 降级方案**　Keep a basic workflow when a preferred feature fails.　[Glossary](#en-terms)

![Graceful degradation — Keep a basic workflow when a preferred feature fails](figures/16-16.png)

**Change**　What if the result isn't selectable?

**Beginner**

```text
Original task — Build an offline single-file web page. Paste one name per line.
Trim outer whitespace, ignore blank lines, number in order, retain identical names
and show a total. No network calls.
Reference — “Automatic copy failed. Select the list below and copy it manually.”
Apply this change — What if the result isn't selectable?
```

**Intermediate**

```text
Original task — Build an offline single-file web page. Paste one name per line.
Trim outer whitespace, ignore blank lines, number in order, retain identical names
and show a total. No network calls.
Reference — “Automatic copy failed. Select the list below and copy it manually.”
Apply this change — What if the result isn't selectable?
Give a plain-text fallback and keyboard check without network transfer.
```

**Advanced**

```text
Original task — Build an offline single-file web page. Paste one name per line.
Trim outer whitespace, ignore blank lines, number in order, retain identical names
and show a total. No network calls.
Reference — “Automatic copy failed. Select the list below and copy it manually.”
Apply this change — What if the result isn't selectable?
Give a plain-text fallback and keyboard check without network transfer.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Give minimal input, exact expected output and a case that would break a naive
implementation.
```

**Professional reasoning · Software engineer**　If copying and selection rely on the same broken control, the fallback fails too. Test an independently focusable text area.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

Provide a selectable read-only text area and select-all action. Preserve the input.

</details>

<a id="en-17"></a>

### 17　Paste after undo

[简体中文](#zh-17) · [Contents](#english) · [Acceptance tests](07-交付验收.md#english) · [Acceptance](#en-10)

**State consistency · 状态一致性**　Input, display and copied output match one version.　[Glossary](#en-terms)

![State consistency — Input, display and copied output match one version](figures/16-17.png)

**Change**　After undo and a new paste, can you copy the old result?

**Beginner**

```text
Original task — Build an offline single-file web page. Paste one name per line.
Trim outer whitespace, ignore blank lines, number in order, retain identical names
and show a total. No network calls.
Reference — Enter “Ana”, “A&B”, “Ana” on separate lines. Expect three rows in
order and literal symbols.
Apply this change — After undo and a new paste, can you copy the old result?
```

**Intermediate**

```text
Original task — Build an offline single-file web page. Paste one name per line.
Trim outer whitespace, ignore blank lines, number in order, retain identical names
and show a total. No network calls.
Reference — Enter “Ana”, “A&B”, “Ana” on separate lines. Expect three rows in
order and literal symbols.
Apply this change — After undo and a new paste, can you copy the old result?
Tabulate actions, active text and expected clipboard content.
```

**Advanced**

```text
Original task — Build an offline single-file web page. Paste one name per line.
Trim outer whitespace, ignore blank lines, number in order, retain identical names
and show a total. No network calls.
Reference — Enter “Ana”, “A&B”, “Ana” on separate lines. Expect three rows in
order and literal symbols.
Apply this change — After undo and a new paste, can you copy the old result?
Tabulate actions, active text and expected clipboard content.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Give minimal input, exact expected output and a case that would break a naive
implementation.
```

**Professional reasoning · Software engineer**　Undo and paste both change input. Check the copy result after each transition to detect stale clipboard output.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

Only the current result should be eligible. Mark any older result stale and disable copying it.

</details>

## Check before delivery

> **Duration converter**　Convert nonnegative whole minutes into hours and remainder on device.

<a id="en-18"></a>

### 18　Integer boundary

[简体中文](#zh-18) · [Contents](#english) · [Empty input](#en-19)

**Boundary value analysis · 边界值分析**　Test at a transition and on either side.　[Glossary](#en-terms)

![Boundary value analysis — Test at a transition and on either side](figures/16-18.png)

**Use for**　Write the conversion.

**Beginner**

```text
Duration converter. Convert nonnegative whole minutes into hours and remainder on
device.
Write the conversion.
```

**Intermediate**

```text
Duration converter. Convert nonnegative whole minutes into hours and remainder on
device.
Write the conversion. Check quotient and remainder at 59, 60 and 61.
```

**Advanced**

```text
Duration converter. Convert nonnegative whole minutes into hours and remainder on
device.
Write the conversion. Check quotient and remainder at 59, 60 and 61.
List boundary inputs and expected results without claiming execution.
Check blank, zero, sixty and a negative separately. Specify what should happen to
a prior result.
```

**Professional reasoning · Software engineer**　Hour boundaries expose incorrect remainders. Examples help define the contract.

> **Example or check**　60 gives one hour and zero minutes.

<a id="en-19"></a>

### 19　Empty input

[简体中文](#zh-19) · [Contents](#english) · [Accessibility](#en-20)

**Missing input validation · 空值校验**　Distinguish missing input, whitespace and valid zero.　[Glossary](#en-terms)

![Missing input validation — Distinguish missing input, whitespace and valid zero](figures/16-19.png)

**Use for**　Distinguish blank from zero.

**Beginner**

```text
Duration converter. Convert nonnegative whole minutes into hours and remainder on
device.
Distinguish blank from zero.
```

**Intermediate**

```text
Duration converter. Convert nonnegative whole minutes into hours and remainder on
device.
Distinguish blank from zero. Inspect raw input before numeric conversion. Preserve
zero.
```

**Advanced**

```text
Duration converter. Convert nonnegative whole minutes into hours and remainder on
device.
Distinguish blank from zero. Inspect raw input before numeric conversion. Preserve
zero.
List boundary inputs and expected results without claiming execution.
Check blank, zero, sixty and a negative separately. Specify what should happen to
a prior result.
```

**Professional reasoning · Software engineer**　Coercion can erase missing values. Examples help define the contract.

> **Example or check**　Prompt on blank, show zero for zero.

<a id="en-20"></a>

### 20　Accessibility

[简体中文](#zh-20) · [Contents](#english) · [Integer boundary](#en-18)

**Accessibility · 无障碍访问**　Support people with different abilities and input methods.　[Glossary](#en-terms)

![Accessibility — Support people with different abilities and input methods](figures/16-20.png)

**Use for**　Design keyboard use.

**Beginner**

```text
Duration converter. Convert nonnegative whole minutes into hours and remainder on
device.
Design keyboard use.
```

**Intermediate**

```text
Duration converter. Convert nonnegative whole minutes into hours and remainder on
device.
Design keyboard use. Link labels and errors. Check focus and result announcements.
```

**Advanced**

```text
Duration converter. Convert nonnegative whole minutes into hours and remainder on
device.
Design keyboard use. Link labels and errors. Check focus and result announcements.
List boundary inputs and expected results without claiming execution.
Check blank, zero, sixty and a negative separately. Specify what should happen to
a prior result.
```

**Professional reasoning · Software engineer**　Color alone cannot explain failure. Examples help define the contract.

> **Example or check**　Say enter a nonnegative integer.

## Additional terms in practice

<a id="en-x01"></a>

### Extension 01　Minimum viable product · MVP · 最小可行产品

[简体中文](#zh-x01) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Smallest usable version that tests an important assumption.

![Minimum viable product · MVP — Smallest usable version that tests an important assumption](figures/16-21.png)

**Beginner**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Scope the first version.
```

**Intermediate**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Scope the first version. Limit
it to input, grouping and results and explain skipping accounts.
```

**Advanced**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Scope the first version. Limit
it to input, grouping and results and explain skipping accounts. Provide
runnable single-page code. Test A, blank, B, A on separate lines. State both
expected groups and check repeated clicks. Explain one decision about Minimum
viable product · MVP and the evidence behind it.
```

**Professional reasoning · Developer**　Testing the core flow first avoids speculative features.

<a id="en-x02"></a>

### Extension 02　Whitespace · 空白字符

[简体中文](#zh-x02) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Characters such as spaces, tabs and line breaks.

![Whitespace — Characters such as spaces, tabs and line breaks](figures/16-22.png)

**Beginner**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Clean extra spaces.
```

**Intermediate**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Clean extra spaces. Trim line
ends and retain spaces inside names.
```

**Advanced**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Clean extra spaces. Trim line
ends and retain spaces inside names. Provide runnable single-page code. Test
A, blank, B, A on separate lines. State both expected groups and check
repeated clicks. Explain one decision about Whitespace and the evidence behind
it.
```

**Professional reasoning · Developer**　Splitting on all whitespace breaks multiword names.

<a id="en-x03"></a>

### Extension 03　Empty state · 空状态

[简体中文](#zh-x03) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Interface shown when no data is available.

![Empty state — Interface shown when no data is available](figures/16-23.png)

**Beginner**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Handle no entries.
```

**Intermediate**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Handle no entries. Clear old
lists and show guidance on whitespace only.
```

**Advanced**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Handle no entries. Clear old
lists and show guidance on whitespace only. Provide runnable single-page code.
Test A, blank, B, A on separate lines. State both expected groups and check
repeated clicks. Explain one decision about Empty state and the evidence
behind it.
```

**Professional reasoning · Developer**　Stale results can suggest a successful new run.

<a id="en-x04"></a>

### Extension 04　Remainder · 取余

[简体中文](#zh-x04) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Amount left after integer division.

![Remainder — Amount left after integer division](figures/16-24.png)

**Beginner**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Compute the group index.
```

**Intermediate**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Compute the group index. Index
filtered rows from zero and use the remainder modulo two.
```

**Advanced**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Compute the group index. Index
filtered rows from zero and use the remainder modulo two. Provide runnable
single-page code. Test A, blank, B, A on separate lines. State both expected
groups and check repeated clicks. Explain one decision about Remainder and the
evidence behind it.
```

**Professional reasoning · Developer**　Indexing before filtering gives blank rows a turn.

<a id="en-x05"></a>

### Extension 05　In-memory state · 内存状态

[简体中文](#zh-x05) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Data retained in the current running instance.

![In-memory state — Data retained in the current running instance](figures/16-25.png)

**Beginner**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Explain where names live.
```

**Intermediate**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Explain where names live. Keep
results in page variables without persistent storage.
```

**Advanced**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Explain where names live. Keep
results in page variables without persistent storage. Provide runnable
single-page code. Test A, blank, B, A on separate lines. State both expected
groups and check repeated clicks. Explain one decision about In-memory state
and the evidence behind it.
```

**Professional reasoning · Developer**　A short task needs no cross-session roster.

<a id="en-x06"></a>

### Extension 06　Read-only control · 只读控件

[简体中文](#zh-x06) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　A control that displays content without direct editing.

![Read-only control — A control that displays content without direct editing](figures/16-26.png)

**Beginner**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Make output copyable.
```

**Intermediate**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Make output copyable. Use
labeled read-only fields with keyboard selection.
```

**Advanced**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Make output copyable. Use
labeled read-only fields with keyboard selection. Provide runnable single-page
code. Test A, blank, B, A on separate lines. State both expected groups and
check repeated clicks. Explain one decision about Read-only control and the
evidence behind it.
```

**Professional reasoning · Developer**　Read-only output limits edits while allowing selection.

<a id="en-x07"></a>

### Extension 07　Test case · 测试用例

[简体中文](#zh-x07) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　A set of conditions, actions, inputs and expected results.

![Test case — A set of conditions, actions, inputs and expected results](figures/16-27.png)

**Beginner**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. List three functional tests.
```

**Intermediate**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. List three functional tests.
Cover all blanks, odd counts and duplicates with expected outputs.
```

**Advanced**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. List three functional tests.
Cover all blanks, odd counts and duplicates with expected outputs. Provide
runnable single-page code. Test A, blank, B, A on separate lines. State both
expected groups and check repeated clicks. Explain one decision about Test
case and the evidence behind it.
```

**Professional reasoning · Developer**　Explicit expectations expose changed behavior.

<a id="en-x08"></a>

### Extension 08　Pure function · 纯函数

[简体中文](#zh-x08) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　A function with deterministic output and no side effects.

![Pure function — A function with deterministic output and no side effects](figures/16-28.png)

**Beginner**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Extract a grouping function.
```

**Intermediate**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Extract a grouping function.
Return new arrays from a string without reading the page.
```

**Advanced**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Extract a grouping function.
Return new arrays from a string without reading the page. Provide runnable
single-page code. Test A, blank, B, A on separate lines. State both expected
groups and check repeated clicks. Explain one decision about Pure function and
the evidence behind it.
```

**Professional reasoning · Developer**　Isolated logic can be tested independently.

<a id="en-x09"></a>

### Extension 09　Idempotence · 幂等性

[简体中文](#zh-x09) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Repeating an operation leaves the same state as applying it once.

![Idempotence — Repeating an operation leaves the same state as applying it once](figures/16-29.png)

**Beginner**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Prevent duplicate appends.
```

**Intermediate**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Prevent duplicate appends.
Recompute and replace output without deduplicating names.
```

**Advanced**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Prevent duplicate appends.
Recompute and replace output without deduplicating names. Provide runnable
single-page code. Test A, blank, B, A on separate lines. State both expected
groups and check repeated clicks. Explain one decision about Idempotence and
the evidence behind it.
```

**Professional reasoning · Developer**　Repeated actions and repeated names are different cases.

<a id="en-x10"></a>

### Extension 10　Event-driven design · 事件驱动

[简体中文](#zh-x10) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Handling work in response to events such as clicks.

![Event-driven design — Handling work in response to events such as clicks](figures/16-30.png)

**Beginner**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Connect the grouping action.
```

**Intermediate**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Connect the grouping action.
Bind once and route keyboard submission through the same path.
```

**Advanced**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Connect the grouping action.
Bind once and route keyboard submission through the same path. Provide
runnable single-page code. Test A, blank, B, A on separate lines. State both
expected groups and check repeated clicks. Explain one decision about
Event-driven design and the evidence behind it.
```

**Professional reasoning · Developer**　Independent paths can drift apart.

<a id="en-x11"></a>

### Extension 11　Semantic HTML · 语义化标记

[简体中文](#zh-x11) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Using elements that convey the role of content.

![Semantic HTML — Using elements that convey the role of content](figures/16-31.png)

**Beginner**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Improve form structure.
```

**Intermediate**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Improve form structure. Use
labels, a submit button and two group headings.
```

**Advanced**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Improve form structure. Use
labels, a submit button and two group headings. Provide runnable single-page
code. Test A, blank, B, A on separate lines. State both expected groups and
check repeated clicks. Explain one decision about Semantic HTML and the
evidence behind it.
```

**Professional reasoning · Developer**　Element roles help assistive tools identify controls.

<a id="en-x12"></a>

### Extension 12　Time complexity · 时间复杂度

[简体中文](#zh-x12) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　How computation grows with input size.

![Time complexity — How computation grows with input size](figures/16-32.png)

**Beginner**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Analyze grouping work.
```

**Intermediate**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Analyze grouping work.
Distinguish characters from lines and count scanning and assignment work.
```

**Advanced**

```text
Build an offline web grouper. Take one name per line, skip blanks and
alternate between two groups. Keep duplicates. Analyze grouping work.
Distinguish characters from lines and count scanning and assignment work.
Provide runnable single-page code. Test A, blank, B, A on separate lines.
State both expected groups and check repeated clicks. Explain one decision
about Time complexity and the evidence behind it.
```

**Professional reasoning · Developer**　Long names make row count an incomplete size measure.

[Home](../../README.md#english) · [Category](../README.md#english) · [Task overview](../16-小工具开发.md#english)
