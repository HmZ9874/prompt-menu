<a id="zh"></a>

**简体中文** · [English ↓](#english)

[首页](../../README.md) · [分区](../README.md) · [场景总览](../18-表格分析.md)

# 表格分析 · 123 项分级菜单

> [**图解与专业术语 · 91 项**](field.md#zh)　[汇总与统计](field.md#zh-g1) · [查找与动态数组](field.md#zh-g2) · [文本清洗与逻辑](field.md#zh-g3) · [日期与引用](field.md#zh-g4) · [数据整理与关联](field.md#zh-g5)

> [本页术语表](#zh-terms) · [扩展术语 · 12 项](#zh-more) · [直接看提示词](#zh-01) · [全库术语索引](../../TERMS.md#zh-t18)

**选一项，复制任意一档。** 初阶先试做，中阶说清交付细节，高阶加入专业检查。每题下方都解释了判断依据。示例情境与数字供练习，使用时换成自己的材料。

**从用途开始**　[异常变化](#zh-01) · [贡献拆分](#zh-02) · [两表对账](#zh-03)

**拆开做一遍**　[口径切换](#zh-04) · [数据约束](#zh-05) · [零分母](#zh-06) · [百分点](#zh-07) · [加权合并](#zh-08) · [图表误差](#zh-09) · [归因限制](#zh-10)

**换条件再试**　[接待压力](#zh-11) · [跨日归因](#zh-12) · [浏览次数](#zh-13) · [基期为零](#zh-14) · [等权日期](#zh-15) · [两天趋势](#zh-16) · [渠道同降](#zh-17)

**交付前检查**　[账面结存](#zh-18) · [差异定位](#zh-19) · [截止核对](#zh-20)

![重复键会放大行数](guide.svg)

两笔甲订单各匹配两条甲顾客记录，内连接产生四行。先查身份再算钱。　[内连接](field.md#zh-p80)

<a id="zh-terms"></a>

## 专业术语速查

点术语看对应练习。右栏是使用情境，同一概念也能用于其他情境。

| 术语 | English | 白话解释 | 对应练习 |
| --- | --- | --- | --- |
| [绝对变化量](#zh-01) | Absolute change | 本期数减基期数，保留正负方向和原单位。 | 异常变化 |
| [贡献分解](#zh-02) | Contribution analysis | 把总变化拆到各个组成部分。 | 贡献拆分 |
| [对账](#zh-03) | Reconciliation | 按同一标识和时间范围核对两组记录。 | 两表对账 |
| [转化率](#zh-04) | Conversion rate | 目标行为数占符合条件基数的比例。 | 口径切换 |
| [包含关系](#zh-05) | Subset relationship | 每个下游对象都应属于指定上游集合。 | 数据约束 |
| [零分母](#zh-06) | Zero denominator | 分母为零时比率没有定义。 | 零分母 |
| [百分点](#zh-07) | Percentage point · pp | 两个百分率直接相减所得差值的单位。 | 百分点 |
| [加权合并率](#zh-08) | Pooled rate | 同口径下合计分子除以合计分母。 | 加权合并 |
| [坐标轴基线](#zh-09) | Axis baseline | 柱形长度开始计算的参照数值。 | 图表误差 |
| [因果归因](#zh-10) | Causal attribution | 判断某因素是否真正造成观察到的变化。 | 归因限制 |
| [并发量](#zh-11) | Concurrency | 同一时刻同时需要处理的对象数量。 | 接待压力 |
| [归因窗口](#zh-12) | Attribution window | 允许把后续行为归入某次接触的时间范围。 | 跨日归因 |
| [浏览量](#zh-13) | Page views · PV | 页面被浏览的总次数，可含重复访问。 | 浏览次数 |
| [相对变化率](#zh-14) | Relative change | 差额除以非零基期值。 | 基期为零 |
| [简单平均](#zh-15) | Simple mean | 各项相加后除以项数，每项权重相同。 | 等权日期 |
| [时间趋势](#zh-16) | Time trend | 跨多个观察时点呈现的方向性变化。 | 两天趋势 |
| [分层分析](#zh-17) | Stratified analysis | 按渠道等维度分组后比较组内结果。 | 渠道同降 |
| [账面结存](#zh-18) | Book inventory | 期初加流入减流出所得的记录余额。 | 账面结存 |
| [盘点差异](#zh-19) | Inventory variance | 此处按实盘数量减账面数量计算。 | 差异定位 |
| [截止测试](#zh-20) | Cutoff testing | 核对临近截止时刻的业务是否计入正确期间。 | 截止核对 |

<a id="zh-more"></a>

**扩展术语 · 12 项**　点第一列的术语，查看中英文解释、三档独立提示词和专业判断。

| 扩展术语 | English | 白话解释 | 延伸阅读 |
| --- | --- | --- | --- |
| [统计粒度](#zh-x01) | Granularity | 每条记录所代表的最小观察单位。 | [问题与口径](01-问题与口径.md#zh) |
| [唯一键](#zh-x02) | Unique key | 能唯一区分记录的字段或字段组合。 | [数据核对](02-数据核对.md#zh) |
| [独立访客](#zh-x03) | Unique visitors · UV | 指定时段按同一身份规则去重的访客。 | [报名率](03-报名率.md#zh) |
| [基数效应](#zh-x04) | Base effect | 基期大小使相同增量对应不同相对变化。 | [变化幅度](04-变化幅度.md#zh) |
| [加权平均](#zh-x05) | Weighted average | 按各自权重合并数值并除以权重总和。 | [跨日汇总](05-跨日汇总.md#zh) |
| [双轴图](#zh-x06) | Dual-axis chart | 同一图上使用两套尺度，视觉相关需谨慎解释。 | [图表表达](06-图表表达.md#zh) |
| [辛普森悖论](#zh-x07) | Simpson’s paradox | 分组内关系在合并后可能反转。 | [原因排查](07-原因排查.md#zh) |
| [直接标准化](#zh-x08) | Direct standardization | 把各组分层率套到同一套权重下比较。 | [本页示例](#zh-x08) |
| [列联表](#zh-x09) | Contingency table | 按多个分类交叉统计频数的表。 | [本页示例](#zh-x09) |
| [边际合计](#zh-x10) | Marginal total | 沿某个维度汇总其他类别得到的合计。 | [本页示例](#zh-x10) |
| [透视表](#zh-x11) | Pivot table | 按指定字段重排并汇总数据的表。 | [本页示例](#zh-x11) |
| [长表](#zh-x12) | Long format | 把同类的不同观测放在多行中的结构。 | [本页示例](#zh-x12) |

延伸阅读 · [Berkeley Math Circle · Simpson’s paradox](https://mathcircle.berkeley.edu/sites/default/files/handouts/2019/Simpson%20Paradox%20-%20Lisa%20Goldberg%20BMC%20Dec%2015%202019_0.pdf)

[回到本页目录](#zh) · [切换到英文术语表](#en-terms) · [全库术语索引](../../TERMS.md#zh-t18)

## 先看一处修改

| 容易误解的写法 | 修改示例 | 专业判断 |
| --- | --- | --- |
| 报名增多所以报名率提高。 | 20/100到25/200，人数多5，报名率下降7.5个百分点。 | 分母翻倍使方向相反。 |

## 按专题选练习

| 专题课 | 另一种场景 | 改变一个条件 |
| --- | --- | --- |
| [问题与口径](01-问题与口径.md) | [口径切换](#zh-04) | [接待压力](#zh-11) |
| [数据核对](02-数据核对.md) | [数据约束](#zh-05) | [跨日归因](#zh-12) |
| [报名率](03-报名率.md) | [零分母](#zh-06) | [浏览次数](#zh-13) |
| [变化幅度](04-变化幅度.md) | [百分点](#zh-07) | [基期为零](#zh-14) |
| [跨日汇总](05-跨日汇总.md) | [加权合并](#zh-08) | [等权日期](#zh-15) |
| [图表表达](06-图表表达.md) | [图表误差](#zh-09) | [两天趋势](#zh-16) |
| [原因排查](07-原因排查.md) | [归因限制](#zh-10) | [渠道同降](#zh-17) |

## 从用途开始

> **店铺订单表**　练习数据，上周线上30线下20单，本周线上45线下15单，渠道互斥。

<a id="zh-01"></a>

### 01　异常变化

[English](#en-01) · [本页目录](#zh) · [贡献拆分](#zh-02)

**绝对变化量 · Absolute change**　本期数减基期数，保留正负方向和原单位。　[术语表](#zh-terms)

![绝对变化量示意图，本期数减基期数，保留正负方向和原单位](figures/18-01.png)

**适合**　找出变化方向相反的指标。

**初阶**

```text
店铺订单表。练习数据，上周线上30线下20单，本周线上45线下15单，渠道互斥。
找出变化方向相反的指标。
```

**中阶**

```text
店铺订单表。练习数据，上周线上30线下20单，本周线上45线下15单，渠道互斥。
找出变化方向相反的指标。分别算总量、线上与线下增减。
```

**高阶**

```text
店铺订单表。练习数据，上周线上30线下20单，本周线上45线下15单，渠道互斥。
找出变化方向相反的指标。分别算总量、线上与线下增减。
给可复算式和一句不能推出的结论。
先核对两种渠道与总数，再指出缺少订单明细时仍不能断定的内容。
```

**数据分析师为什么这样做**　总数上升会掩盖局部下降。汇总订单不能说明每位顾客的行为。

> **示例或检查点**　总量加10，线下减5。

<a id="zh-02"></a>

### 02　贡献拆分

[English](#en-02) · [本页目录](#zh) · [两表对账](#zh-03)

**贡献分解 · Contribution analysis**　把总变化拆到各个组成部分。　[术语表](#zh-terms)

![贡献分解示意图，把总变化拆到各个组成部分](figures/18-02.png)

**适合**　拆出净增长来自哪里。

**初阶**

```text
店铺订单表。练习数据，上周线上30线下20单，本周线上45线下15单，渠道互斥。
拆出净增长来自哪里。
```

**中阶**

```text
店铺订单表。练习数据，上周线上30线下20单，本周线上45线下15单，渠道互斥。
拆出净增长来自哪里。把两渠道增量加回总增量，解释负贡献。
```

**高阶**

```text
店铺订单表。练习数据，上周线上30线下20单，本周线上45线下15单，渠道互斥。
拆出净增长来自哪里。把两渠道增量加回总增量，解释负贡献。
给可复算式和一句不能推出的结论。
先核对两种渠道与总数，再指出缺少订单明细时仍不能断定的内容。
```

**数据分析师为什么这样做**　一个渠道可以抵消另一个。汇总订单不能说明每位顾客的行为。

> **示例或检查点**　线上加15抵消线下减5。

<a id="zh-03"></a>

### 03　两表对账

[English](#en-03) · [本页目录](#zh) · [异常变化](#zh-01)

**对账 · Reconciliation**　按同一标识和时间范围核对两组记录。　[术语表](#zh-terms)

![对账示意图，按同一标识和时间范围核对两组记录](figures/18-03.png)

**适合**　若收款表只有58单如何排查。

**初阶**

```text
店铺订单表。练习数据，上周线上30线下20单，本周线上45线下15单，渠道互斥。
若收款表只有58单如何排查。
```

**中阶**

```text
店铺订单表。练习数据，上周线上30线下20单，本周线上45线下15单，渠道互斥。
若收款表只有58单如何排查。先找订单键和时间口径，再查退款，不猜差额来源。
```

**高阶**

```text
店铺订单表。练习数据，上周线上30线下20单，本周线上45线下15单，渠道互斥。
若收款表只有58单如何排查。先找订单键和时间口径，再查退款，不猜差额来源。
给可复算式和一句不能推出的结论。
先核对两种渠道与总数，再指出缺少订单明细时仍不能断定的内容。
```

**数据分析师为什么这样做**　两单差额不能直接定位具体订单。汇总订单不能说明每位顾客的行为。

> **示例或检查点**　先取两表唯一订单号差集。

## 拆开做一遍

> **邮件报名分析**　模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人，送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。

<a id="zh-04"></a>

### 04　口径切换

[English](#en-04) · [本页目录](#zh) · [问题与口径](01-问题与口径.md) · [接待压力](#zh-11)

**转化率 · Conversion rate**　目标行为数占符合条件基数的比例。　[术语表](#zh-terms)

![转化率示意图，目标行为数占符合条件基数的比例](figures/18-04.png)

**适合**　比较发送和送达两种口径。

**初阶**

```text
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人，
送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。
比较发送和送达两种口径。
```

**中阶**

```text
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人，
送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。
比较发送和送达两种口径。分别解释运营全程和收到后的报名。
```

**高阶**

```text
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人，
送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。
比较发送和送达两种口径。分别解释运营全程和收到后的报名。
写清分子分母、单位和去重范围。
用分母变化检验比较是否公平，标出跨渠道身份无法核对时的限制。
```

**数据分析师为什么这样做**　只有按发送计算时，未送达者才计入分母。不同渠道可能触达同一人。

> **示例或检查点**　甲按发送9%，按送达10%。

<a id="zh-05"></a>

### 05　数据约束

[English](#en-05) · [本页目录](#zh) · [数据核对](02-数据核对.md) · [跨日归因](#zh-12)

**包含关系 · Subset relationship**　每个下游对象都应属于指定上游集合。　[术语表](#zh-terms)

![包含关系示意图，每个下游对象都应属于指定上游集合](figures/18-05.png)

**适合**　列逐行校验条件。

**初阶**

```text
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人，
送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。
列逐行校验条件。
```

**中阶**

```text
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人，
送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。
列逐行校验条件。检查非负整数、报名不超送达、送达不超发送。
```

**高阶**

```text
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人，
送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。
列逐行校验条件。检查非负整数、报名不超送达、送达不超发送。
写清分子分母、单位和去重范围。
用分母变化检验比较是否公平，标出跨渠道身份无法核对时的限制。
```

**数据分析师为什么这样做**　同批人才能使用包含关系。不同渠道可能触达同一人。

> **示例或检查点**　超出时先查跨期归因。

<a id="zh-06"></a>

### 06　零分母

[English](#en-06) · [本页目录](#zh) · [报名率](03-报名率.md) · [浏览次数](#zh-13)

**零分母 · Zero denominator**　分母为零时比率没有定义。　[术语表](#zh-terms)

![零分母示意图，分母为零时比率没有定义](figures/18-06.png)

**适合**　写送达为零时的处理。

**初阶**

```text
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人，
送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。
写送达为零时的处理。
```

**中阶**

```text
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人，
送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。
写送达为零时的处理。区分无样本和有送达无报名。
```

**高阶**

```text
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人，
送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。
写送达为零时的处理。区分无样本和有送达无报名。
写清分子分母、单位和去重范围。
用分母变化检验比较是否公平，标出跨渠道身份无法核对时的限制。
```

**数据分析师为什么这样做**　零除无法估计比例。不同渠道可能触达同一人。

> **示例或检查点**　无送达标不可计算。

<a id="zh-07"></a>

### 07　百分点

[English](#en-07) · [本页目录](#zh) · [变化幅度](04-变化幅度.md) · [基期为零](#zh-14)

**百分点 · Percentage point · pp**　两个百分率直接相减所得差值的单位。　[术语表](#zh-terms)

![百分点示意图，两个百分率直接相减所得差值的单位](figures/18-07.png)

**适合**　比较两个渠道按送达人数计算的报名率。

**初阶**

```text
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人，
送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。
比较两个渠道按送达人数计算的报名率。
```

**中阶**

```text
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人，
送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。
比较两个渠道按送达人数计算的报名率。同时给百分点差和以甲为基准的相对差。
```

**高阶**

```text
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人，
送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。
比较两个渠道按送达人数计算的报名率。同时给百分点差和以甲为基准的相对差。
写清分子分母、单位和去重范围。
用分母变化检验比较是否公平，标出跨渠道身份无法核对时的限制。
```

**数据分析师为什么这样做**　百分点差由两组报名率直接相减得到，相对变化还要除以基准报名率。不同渠道可能触达同一人。

> **示例或检查点**　甲为18÷180＝10%，乙为12÷80＝15%。乙高5个百分点，相对高50%。

<a id="zh-08"></a>

### 08　加权合并

[English](#en-08) · [本页目录](#zh) · [跨日汇总](05-跨日汇总.md) · [等权日期](#zh-15)

**加权合并率 · Pooled rate**　同口径下合计分子除以合计分母。　[术语表](#zh-terms)

![加权合并率示意图，同口径下合计分子除以合计分母](figures/18-08.png)

**适合**　合并两渠道送达人次。

**初阶**

```text
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人，
送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。
合并两渠道送达人次。
```

**中阶**

```text
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人，
送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。
合并两渠道送达人次。比较简单平均和按送达人次合并，注明不跨渠道去重。
```

**高阶**

```text
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人，
送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。
合并两渠道送达人次。比较简单平均和按送达人次合并，注明不跨渠道去重。
写清分子分母、单位和去重范围。
用分母变化检验比较是否公平，标出跨渠道身份无法核对时的限制。
```

**数据分析师为什么这样做**　较大渠道贡献更多触达。不同渠道可能触达同一人。

> **示例或检查点**　30除260约11.54%。

<a id="zh-09"></a>

### 09　图表误差

[English](#en-09) · [本页目录](#zh) · [图表表达](06-图表表达.md) · [两天趋势](#zh-16)

**坐标轴基线 · Axis baseline**　柱形长度开始计算的参照数值。　[术语表](#zh-terms)

![坐标轴基线示意图，柱形长度开始计算的参照数值](figures/18-09.png)

**适合**　做并列柱图说明。

**初阶**

```text
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人，
送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。
做并列柱图说明。
```

**中阶**

```text
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人，
送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。
做并列柱图说明。零基线，标率与分母，避免双轴。
```

**高阶**

```text
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人，
送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。
做并列柱图说明。零基线，标率与分母，避免双轴。
写清分子分母、单位和去重范围。
用分母变化检验比较是否公平，标出跨渠道身份无法核对时的限制。
```

**数据分析师为什么这样做**　相同高度差需要相同比例尺。不同渠道可能触达同一人。

> **示例或检查点**　乙柱标12/80。

<a id="zh-10"></a>

### 10　归因限制

[English](#en-10) · [本页目录](#zh) · [原因排查](07-原因排查.md) · [渠道同降](#zh-17)

**因果归因 · Causal attribution**　判断某因素是否真正造成观察到的变化。　[术语表](#zh-terms)

![因果归因示意图，判断某因素是否真正造成观察到的变化](figures/18-10.png)

**适合**　判断乙文案是否更好。

**初阶**

```text
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人，
送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。
判断乙文案是否更好。
```

**中阶**

```text
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人，
送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。
判断乙文案是否更好。先列受众和发送时间差异，建议可比较的复测。
```

**高阶**

```text
邮件报名分析。模拟数据，甲渠道发送200人，送达180人，报名18人。乙发送100人，
送达80人，报名12人。各渠道内去重且报名来自送达者，跨渠道可能重叠。
判断乙文案是否更好。先列受众和发送时间差异，建议可比较的复测。
写清分子分母、单位和去重范围。
用分母变化检验比较是否公平，标出跨渠道身份无法核对时的限制。
```

**数据分析师为什么这样做**　渠道选择并非随机分配。不同渠道可能触达同一人。

> **示例或检查点**　只报告观察到的报名率差。

## 换条件再试

沿用专题课情境。每题给出原例和一项变化，新条件优先。想先自己试一遍，可以写完再展开参考答案。

<a id="zh-11"></a>

### 11　接待压力

[English](#en-11) · [本页目录](#zh) · [问题与口径](01-问题与口径.md) · [口径切换](#zh-04)

**并发量 · Concurrency**　同一时刻同时需要处理的对象数量。　[术语表](#zh-terms)

![并发量示意图，同一时刻同时需要处理的对象数量](figures/18-11.png)

**变化**　若目标是减少工作人员的接待压力，还需要哪列？

**初阶**

```text
原任务　模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、
报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。
参考片段　周二报名更多，周一报名率更高，两天到场人数均未知。
按以下新条件处理　若目标是减少工作人员的接待压力，还需要哪列？
```

**中阶**

```text
原任务　模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、
报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。
参考片段　周二报名更多，周一报名率更高，两天到场人数均未知。
按以下新条件处理　若目标是减少工作人员的接待压力，还需要哪列？
列实际到场、到达时段和接待时长的采集粒度。
```

**高阶**

```text
原任务　模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、
报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。
参考片段　周二报名更多，周一报名率更高，两天到场人数均未知。
按以下新条件处理　若目标是减少工作人员的接待压力，还需要哪列？
列实际到场、到达时段和接待时长的采集粒度。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
用第二种算法或总量核对，并给一条不可据此做出的因果判断。
```

**数据分析师的判断依据**　接待压力由同一时段到达且尚未接待完的人数决定。一天的总报名量会掩盖短时间的拥挤。

<details>
<summary>展开看调整方法与参考答案</summary>

需要活动日期、确认到场和各时段在场人数。两天的报名数无法推算同一时刻有多少人需要接待。

</details>

<a id="zh-12"></a>

### 12　跨日归因

[English](#en-12) · [本页目录](#zh) · [数据核对](02-数据核对.md) · [数据约束](#zh-05)

**归因窗口 · Attribution window**　允许把后续行为归入某次接触的时间范围。　[术语表](#zh-terms)

![归因窗口示意图，允许把后续行为归入某次接触的时间范围](figures/18-12.png)

**变化**　若报名允许跨日归因，原有哪条检查不能照搬？

**初阶**

```text
原任务　模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、
报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。
参考片段　20 不超过 100、25 不超过 200，仍无法从两行汇总复查重复提交。
按以下新条件处理　若报名允许跨日归因，原有哪条检查不能照搬？
```

**中阶**

```text
原任务　模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、
报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。
参考片段　20 不超过 100、25 不超过 200，仍无法从两行汇总复查重复提交。
按以下新条件处理　若报名允许跨日归因，原有哪条检查不能照搬？
用一位周一访问周二报名者演示日期错位。
```

**高阶**

```text
原任务　模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、
报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。
参考片段　20 不超过 100、25 不超过 200，仍无法从两行汇总复查重复提交。
按以下新条件处理　若报名允许跨日归因，原有哪条检查不能照搬？
用一位周一访问周二报名者演示日期错位。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
用第二种算法或总量核对，并给一条不可据此做出的因果判断。
```

**数据分析师的判断依据**　日期窗口改变后，分子未必来自当天的分母。先把访问和后续报名对应起来，再判断记录是否异常。

<details>
<summary>展开看调整方法与参考答案</summary>

如果今天的报名可以来自昨天的访问，就不能用“报名不超过当日访问”直接判错，需先对齐归因窗口。

</details>

<a id="zh-13"></a>

### 13　浏览次数

[English](#en-13) · [本页目录](#zh) · [报名率](03-报名率.md) · [零分母](#zh-06)

**浏览量 · Page views · PV**　页面被浏览的总次数，可含重复访问。　[术语表](#zh-terms)

![浏览量示意图，页面被浏览的总次数，可含重复访问](figures/18-13.png)

**变化**　若把访问改为浏览次数，指标名称应怎样调整？

**初阶**

```text
原任务　模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、
报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。
参考片段　周一 20/100 为 20%，周二 25/200 为 12.5%，
有效行可用 =C2/B2。
按以下新条件处理　若把访问改为浏览次数，指标名称应怎样调整？
```

**中阶**

```text
原任务　模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、
报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。
参考片段　周一 20/100 为 20%，周二 25/200 为 12.5%，
有效行可用 =C2/B2。
按以下新条件处理　若把访问改为浏览次数，指标名称应怎样调整？
给新指标命名，并说明为何不能直接当每人报名概率。
```

**高阶**

```text
原任务　模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、
报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。
参考片段　周一 20/100 为 20%，周二 25/200 为 12.5%，
有效行可用 =C2/B2。
按以下新条件处理　若把访问改为浏览次数，指标名称应怎样调整？
给新指标命名，并说明为何不能直接当每人报名概率。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
用第二种算法或总量核对，并给一条不可据此做出的因果判断。
```

**数据分析师的判断依据**　一个人可以浏览多次。分母换成次数后，指标描述每次曝光对应的报名量，不能解释为个人概率。

<details>
<summary>展开看调整方法与参考答案</summary>

可称“每百次浏览对应的报名人数”。同一个人能贡献多次浏览，所以它与按访客去重的报名率含义不同。

</details>

<a id="zh-14"></a>

### 14　基期为零

[English](#en-14) · [本页目录](#zh) · [变化幅度](04-变化幅度.md) · [百分点](#zh-07)

**相对变化率 · Relative change**　差额除以非零基期值。　[术语表](#zh-terms)

![相对变化率示意图，差额除以非零基期值](figures/18-14.png)

**变化**　若周一报名率为零，哪一种相对变化不能算？

**初阶**

```text
原任务　模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、
报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。
参考片段　多 5 人即增长 25%，报名率下降 7.5 个百分点，相对下降 37.5%。
按以下新条件处理　若周一报名率为零，哪一种相对变化不能算？
```

**中阶**

```text
原任务　模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、
报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。
参考片段　多 5 人即增长 25%，报名率下降 7.5 个百分点，相对下降 37.5%。
按以下新条件处理　若周一报名率为零，哪一种相对变化不能算？
保留百分点变化，标出相对增幅不可用的原因。
```

**高阶**

```text
原任务　模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、
报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。
参考片段　多 5 人即增长 25%，报名率下降 7.5 个百分点，相对下降 37.5%。
按以下新条件处理　若周一报名率为零，哪一种相对变化不能算？
保留百分点变化，标出相对增幅不可用的原因。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
用第二种算法或总量核对，并给一条不可据此做出的因果判断。
```

**数据分析师的判断依据**　百分点只需两率相减，相对变化还得除以原率。原率为零时保留可算部分能避免伪造增幅。

<details>
<summary>展开看调整方法与参考答案</summary>

报名率的相对变化没有可用的非零基数，仍可报告变化了多少个百分点。从0%到12.5%可写上升12.5个百分点，不能写相对增长12.5%。

</details>

<a id="zh-15"></a>

### 15　等权日期

[English](#en-15) · [本页目录](#zh) · [跨日汇总](05-跨日汇总.md) · [加权合并](#zh-08)

**简单平均 · Simple mean**　各项相加后除以项数，每项权重相同。　[术语表](#zh-terms)

![简单平均示意图，各项相加后除以项数，每项权重相同](figures/18-15.png)

**变化**　若两天访问人数一样，两个平均值还会不同吗？

**初阶**

```text
原任务　模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、
报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。
参考片段　两天比率均值为 16.25%，按人日合并为 45/300 即 15%。
按以下新条件处理　若两天访问人数一样，两个平均值还会不同吗？
```

**中阶**

```text
原任务　模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、
报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。
参考片段　两天比率均值为 16.25%，按人日合并为 45/300 即 15%。
按以下新条件处理　若两天访问人数一样，两个平均值还会不同吗？
假设两天均有正且相等的访问量，说明跨日去重仍缺什么？
```

**高阶**

```text
原任务　模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、
报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。
参考片段　两天比率均值为 16.25%，按人日合并为 45/300 即 15%。
按以下新条件处理　若两天访问人数一样，两个平均值还会不同吗？
假设两天均有正且相等的访问量，说明跨日去重仍缺什么？
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
用第二种算法或总量核对，并给一条不可据此做出的因果判断。
```

**数据分析师的判断依据**　相等分母让每天的权重相同。两天是否有同一个人回来，仍取决于能否跨日识别。

<details>
<summary>展开看调整方法与参考答案</summary>

在每天访问数相同且大于零时，加权和简单平均一致。跨日独立访客比例仍需要去重信息。

</details>

<a id="zh-16"></a>

### 16　两天趋势

[English](#en-16) · [本页目录](#zh) · [图表表达](06-图表表达.md) · [图表误差](#zh-09)

**时间趋势 · Time trend**　跨多个观察时点呈现的方向性变化。　[术语表](#zh-terms)

![时间趋势示意图，跨多个观察时点呈现的方向性变化](figures/18-16.png)

**变化**　只有两个日期时，哪些长期趋势词不该用？

**初阶**

```text
原任务　模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、
报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。
参考片段　上图两根柱写 20 与 25 人，下图标 20% 与 12.5%。
按以下新条件处理　只有两个日期时，哪些长期趋势词不该用？
```

**中阶**

```text
原任务　模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、
报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。
参考片段　上图两根柱写 20 与 25 人，下图标 20% 与 12.5%。
按以下新条件处理　只有两个日期时，哪些长期趋势词不该用？
各写一条允许的描述和应撤回的趋势判断。
```

**高阶**

```text
原任务　模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、
报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。
参考片段　上图两根柱写 20 与 25 人，下图标 20% 与 12.5%。
按以下新条件处理　只有两个日期时，哪些长期趋势词不该用？
各写一条允许的描述和应撤回的趋势判断。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
用第二种算法或总量核对，并给一条不可据此做出的因果判断。
```

**数据分析师的判断依据**　两个日期只能观察一次变化。缺少重复周期时，短期波动与长期走势无法分开。

<details>
<summary>展开看调整方法与参考答案</summary>

不能仅凭两天就称为持续下滑、季节性趋势或确定的长期拐点。

</details>

<a id="zh-17"></a>

### 17　渠道同降

[English](#en-17) · [本页目录](#zh) · [原因排查](07-原因排查.md) · [归因限制](#zh-10)

**分层分析 · Stratified analysis**　按渠道等维度分组后比较组内结果。　[术语表](#zh-terms)

![分层分析示意图，按渠道等维度分组后比较组内结果](figures/18-17.png)

**变化**　若每个渠道的比例也都下降，接着检查什么共同变化？

**初阶**

```text
原任务　模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、
报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。
参考片段　若各渠道比例不变而较低渠道流量占比增加，总率仍可能下降。
按以下新条件处理　若每个渠道的比例也都下降，接着检查什么共同变化？
```

**中阶**

```text
原任务　模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、
报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。
参考片段　若各渠道比例不变而较低渠道流量占比增加，总率仍可能下降。
按以下新条件处理　若每个渠道的比例也都下降，接着检查什么共同变化？
按统计变更、共同页面与受众变化列出可区分的验证。
```

**高阶**

```text
原任务　模拟活动数据。周一访问 100 人、报名 20 人，周二访问 200 人、
报名 25 人。每天按人去重，报名者都来自当日访问者，没有跨日唯一编号。
参考片段　若各渠道比例不变而较低渠道流量占比增加，总率仍可能下降。
按以下新条件处理　若每个渠道的比例也都下降，接着检查什么共同变化？
按统计变更、共同页面与受众变化列出可区分的验证。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
用第二种算法或总量核对，并给一条不可据此做出的因果判断。
```

**数据分析师的判断依据**　各渠道内部也下降时，只靠渠道占比变动解释不全。共同页面和统计规则值得先排查。

<details>
<summary>展开看调整方法与参考答案</summary>

先核对各渠道共用的报名页、统计定义、日志缺失和活动安排是否改变，再按证据继续查。

</details>

## 交付前检查

> **库存对账**　期初50件，入库20，售出12，盘点55。

<a id="zh-18"></a>

### 18　账面结存

[English](#en-18) · [本页目录](#zh) · [差异定位](#zh-19)

**账面结存 · Book inventory**　期初加流入减流出所得的记录余额。　[术语表](#zh-terms)

![账面结存示意图，期初加流入减流出所得的记录余额](figures/18-18.png)

**适合**　推算应有数量。

**初阶**

```text
库存对账。期初50件，入库20，售出12，盘点55。
推算应有数量。
```

**中阶**

```text
库存对账。期初50件，入库20，售出12，盘点55。
推算应有数量。写每类变动的符号和单位。
```

**高阶**

```text
库存对账。期初50件，入库20，售出12，盘点55。
推算应有数量。写每类变动的符号和单位。
保留原始记录，只列核对顺序。
假设找到一张未入账的领用单，说明还要核对哪些字段才能解释差额。
```

**数据分析师为什么这样做**　流入流出方向决定结存。直接覆盖会抹去差额证据。

> **示例或检查点**　账面58件。

<a id="zh-19"></a>

### 19　差异定位

[English](#en-19) · [本页目录](#zh) · [截止核对](#zh-20)

**盘点差异 · Inventory variance**　此处按实盘数量减账面数量计算。　[术语表](#zh-terms)

![盘点差异示意图，此处按实盘数量减账面数量计算](figures/18-19.png)

**适合**　列出差额方向。

**初阶**

```text
库存对账。期初50件，入库20，售出12，盘点55。
列出差额方向。
```

**中阶**

```text
库存对账。期初50件，入库20，售出12，盘点55。
列出差额方向。固定实盘减账面，区分盘亏和原因。
```

**高阶**

```text
库存对账。期初50件，入库20，售出12，盘点55。
列出差额方向。固定实盘减账面，区分盘亏和原因。
保留原始记录，只列核对顺序。
假设找到一张未入账的领用单，说明还要核对哪些字段才能解释差额。
```

**数据分析师为什么这样做**　负差不等于遗失。直接覆盖会抹去差额证据。

> **示例或检查点**　55减58等于负3。

<a id="zh-20"></a>

### 20　截止核对

[English](#en-20) · [本页目录](#zh) · [账面结存](#zh-18)

**截止测试 · Cutoff testing**　核对临近截止时刻的业务是否计入正确期间。　[术语表](#zh-terms)

![截止测试示意图，核对临近截止时刻的业务是否计入正确期间](figures/18-20.png)

**适合**　排查在途记录。

**初阶**

```text
库存对账。期初50件，入库20，售出12，盘点55。
排查在途记录。
```

**中阶**

```text
库存对账。期初50件，入库20，售出12，盘点55。
排查在途记录。先对齐盘点与系统截止点，再列跨时点单据。
```

**高阶**

```text
库存对账。期初50件，入库20，售出12，盘点55。
排查在途记录。先对齐盘点与系统截止点，再列跨时点单据。
保留原始记录，只列核对顺序。
假设找到一张未入账的领用单，说明还要核对哪些字段才能解释差额。
```

**数据分析师为什么这样做**　同一笔业务可能只进入一个截面。直接覆盖会抹去差额证据。

> **示例或检查点**　先查最后三笔的时间。

## 扩展术语分级练习

<a id="zh-x01"></a>

### 扩展 01　统计粒度 · Granularity

[English](#en-x01) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　每条记录所代表的最小观察单位。

![统计粒度示意图，每条记录所代表的最小观察单位](figures/18-21.png)

**初阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。说明每格代表什么。
```

**中阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。说明每格代表什么。
区分作答次数和答题人数。
```

**高阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。说明每格代表什么。
区分作答次数和答题人数。列出四格和两组合计，重算正确率，
解释题型比例怎样影响结论，别推断个人能力。以「统计粒度」为重点，
解释一处判断及其依据。
```

**数据分析师为什么这样做**　同一人可多次作答。

<a id="zh-x02"></a>

### 扩展 02　唯一键 · Unique key

[English](#en-x02) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　能唯一区分记录的字段或字段组合。

![唯一键示意图，能唯一区分记录的字段或字段组合](figures/18-22.png)

**初阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。选择汇总表的键。
```

**中阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。选择汇总表的键。
验证组别与难度组合能否唯一标记四行。
```

**高阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。选择汇总表的键。
验证组别与难度组合能否唯一标记四行。列出四格和两组合计，重算正确率，
解释题型比例怎样影响结论，别推断个人能力。以「唯一键」为重点，
解释一处判断及其依据。
```

**数据分析师为什么这样做**　只按组别会混在一起计算不同难度。

<a id="zh-x03"></a>

### 扩展 03　独立访客 · Unique visitors · UV

[English](#en-x03) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　指定时段按同一身份规则去重的访客。

![独立访客示意图，指定时段按同一身份规则去重的访客](figures/18-23.png)

**初阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。判断能否算独立访客。
```

**中阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。判断能否算独立访客。
列出按人去重还缺的标识和时间范围。
```

**高阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。判断能否算独立访客。
列出按人去重还缺的标识和时间范围。列出四格和两组合计，重算正确率，
解释题型比例怎样影响结论，别推断个人能力。以「独立访客」为重点，
解释一处判断及其依据。
```

**数据分析师为什么这样做**　汇总次数无法还原不同身份数。

<a id="zh-x04"></a>

### 扩展 04　基数效应 · Base effect

[English](#en-x04) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　基期大小使相同增量对应不同相对变化。

![基数效应示意图，基期大小使相同增量对应不同相对变化](figures/18-24.png)

**初阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。比较多答对一题的影响。
```

**中阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。比较多答对一题的影响。总题数固定，
分别把9和30加一，算百分点变化。
```

**高阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。比较多答对一题的影响。总题数固定，
分别把9和30加一，算百分点变化。列出四格和两组合计，重算正确率，
解释题型比例怎样影响结论，别推断个人能力。以「基数效应」为重点，
解释一处判断及其依据。
```

**数据分析师为什么这样做**　同样多答对一次在小分母上更显眼。

<a id="zh-x05"></a>

### 扩展 05　加权平均 · Weighted average

[English](#en-x05) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　按各自权重合并数值并除以权重总和。

![加权平均示意图，按各自权重合并数值并除以权重总和](figures/18-25.png)

**初阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。算两组总体正确率。
```

**中阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。算两组总体正确率。
用各难度作答数为权重，与直接相加分子分母核对。
```

**高阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。算两组总体正确率。
用各难度作答数为权重，与直接相加分子分母核对。列出四格和两组合计，
重算正确率，解释题型比例怎样影响结论，别推断个人能力。以「加权平均」为重点，
解释一处判断及其依据。
```

**数据分析师为什么这样做**　简单平均会假设两种难度占比相同。

<a id="zh-x06"></a>

### 扩展 06　双轴图 · Dual-axis chart

[English](#en-x06) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　同一图上使用两套尺度，视觉相关需谨慎解释。

![双轴图示意图，同一图上使用两套尺度，视觉相关需谨慎解释](figures/18-26.png)

**初阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。草拟次数和正确率图。
```

**中阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。草拟次数和正确率图。
比较双轴与上下两图，标出尺度造成的假关联。
```

**高阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。草拟次数和正确率图。
比较双轴与上下两图，标出尺度造成的假关联。列出四格和两组合计，重算正确率，
解释题型比例怎样影响结论，别推断个人能力。以「双轴图」为重点，
解释一处判断及其依据。
```

**数据分析师为什么这样做**　两套刻度可人为制造同步变化的印象。

<a id="zh-x07"></a>

### 扩展 07　辛普森悖论 · Simpson’s paradox

[English](#en-x07) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　分组内关系在合并后可能反转。

![辛普森悖论示意图，分组内关系在合并后可能反转](figures/18-27.png)

**初阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。比较分层和总体排名。
```

**中阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。比较分层和总体排名。先分难度比，
再比较39/110和82/110。
```

**高阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。比较分层和总体排名。先分难度比，
再比较39/110和82/110。列出四格和两组合计，重算正确率，
解释题型比例怎样影响结论，别推断个人能力。以「辛普森悖论」为重点，
解释一处判断及其依据。
```

**数据分析师为什么这样做**　A在两层都更高，但难题权重更大拉低了总率。

<a id="zh-x08"></a>

### 扩展 08　直接标准化 · Direct standardization

[English](#en-x08) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　把各组分层率套到同一套权重下比较。

![直接标准化示意图，把各组分层率套到同一套权重下比较](figures/18-28.png)

**初阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。用相同比例重算。
```

**中阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。用相同比例重算。两类题各占一半，
比较标准化结果和实际结果。
```

**高阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。用相同比例重算。两类题各占一半，
比较标准化结果和实际结果。列出四格和两组合计，重算正确率，
解释题型比例怎样影响结论，别推断个人能力。以「直接标准化」为重点，
解释一处判断及其依据。
```

**数据分析师为什么这样做**　共同权重能隔离构成差异的影响。

<a id="zh-x09"></a>

### 扩展 09　列联表 · Contingency table

[English](#en-x09) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　按多个分类交叉统计频数的表。

![列联表示意图，按多个分类交叉统计频数的表](figures/18-29.png)

**初阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。列出对错次数表。
```

**中阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。列出对错次数表。
按难度各建组别乘结果表，补算答错数。
```

**高阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。列出对错次数表。
按难度各建组别乘结果表，补算答错数。列出四格和两组合计，重算正确率，
解释题型比例怎样影响结论，别推断个人能力。以「列联表」为重点，
解释一处判断及其依据。
```

**数据分析师为什么这样做**　列齐两类结果可以反查分母。

<a id="zh-x10"></a>

### 扩展 10　边际合计 · Marginal total

[English](#en-x10) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　沿某个维度汇总其他类别得到的合计。

![边际合计示意图，沿某个维度汇总其他类别得到的合计](figures/18-30.png)

**初阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。计算行列合计。
```

**中阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。计算行列合计。
分别按组别和难度合计作答数，两路对总数。
```

**高阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。计算行列合计。
分别按组别和难度合计作答数，两路对总数。列出四格和两组合计，重算正确率，
解释题型比例怎样影响结论，别推断个人能力。以「边际合计」为重点，
解释一处判断及其依据。
```

**数据分析师为什么这样做**　不同路径合计应回到同一批观察。

<a id="zh-x11"></a>

### 扩展 11　透视表 · Pivot table

[English](#en-x11) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　按指定字段重排并汇总数据的表。

![透视表示意图，按指定字段重排并汇总数据的表](figures/18-31.png)

**初阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。写透视表配置。
```

**中阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。写透视表配置。组别放行、难度放列，
答对和作答分别求和后相除。
```

**高阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。写透视表配置。组别放行、难度放列，
答对和作答分别求和后相除。列出四格和两组合计，重算正确率，
解释题型比例怎样影响结论，别推断个人能力。以「透视表」为重点，
解释一处判断及其依据。
```

**数据分析师为什么这样做**　直接平均明细比例会扭曲小组权重。

<a id="zh-x12"></a>

### 扩展 12　长表 · Long format

[English](#en-x12) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　把同类的不同观测放在多行中的结构。

![长表示意图，把同类的不同观测放在多行中的结构](figures/18-32.png)

**初阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。改写成长表。
```

**中阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。改写成长表。用组别、难度、答对、
作答四列，一种组合一行。
```

**高阶**

```text
模拟答题表，数字为答对数/作答数。A组简单题9/10、难题30/100，
B组简单题80/100、难题2/10。改写成长表。用组别、难度、答对、
作答四列，一种组合一行。列出四格和两组合计，重算正确率，
解释题型比例怎样影响结论，别推断个人能力。以「长表」为重点，
解释一处判断及其依据。
```

**数据分析师为什么这样做**　增加新难度时只需添行，计算逻辑可复用。

[首页](../../README.md) · [分区](../README.md) · [场景总览](../18-表格分析.md)

---

<a id="english"></a>

[简体中文 ↑](#zh) · **English**

[Home](../../README.md#english) · [Category](../README.md#english) · [Task overview](../18-表格分析.md#english)

# Table analysis · 123 choices at three levels

> [**Illustrated terms · 91**](field.md#english)　[Summary formulas](field.md#en-g1) · [Lookup and arrays](field.md#en-g2) · [Text and logic](field.md#en-g3) · [Dates and references](field.md#en-g4) · [Data preparation](field.md#en-g5)

> [Glossary](#en-terms) · [12 additional terms](#en-more) · [Jump to prompts](#en-01) · [All terms](../../TERMS.md#en-t18)

**Pick a task and copy any level.** Start with a simple request, specify the deliverable, or add a professional check. Each entry explains the choice. Replace the practice scenarios and numbers with your own facts.

**Start with your goal**　[Unusual movement](#en-01) · [Contribution](#en-02) · [Reconcile](#en-03)

**Work through one case**　[Rate bases](#en-04) · [Integrity](#en-05) · [Zero denominator](#en-06) · [Percentage points](#en-07) · [Weighted aggregation](#en-08) · [Chart clarity](#en-09) · [Attribution](#en-10)

**Change a constraint**　[Staff workload](#en-11) · [Delayed conversion](#en-12) · [Page views](#en-13) · [Zero baseline](#en-14) · [Equal traffic](#en-15) · [Two dates](#en-16) · [All channels down](#en-17)

**Check before delivery**　[Book balance](#en-18) · [Variance](#en-19) · [Cutoff test](#en-20)

![Duplicate keys multiply](guide.svg)

Two orders for A each match two customer rows for A. An inner join gives four rows. Verify identity before adding amounts.　[Inner join](field.md#en-p80)

<a id="en-terms"></a>

## Terminology at a glance

Select a term for its exercise. The last column shows one application of the concept.

| Term | 中文 | Plain meaning | Exercise |
| --- | --- | --- | --- |
| [Absolute change](#en-01) | 绝对变化量 | Current minus prior value in the original unit, retaining sign. | Unusual movement |
| [Contribution analysis](#en-02) | 贡献分解 | Break total change into component contributions. | Contribution |
| [Reconciliation](#en-03) | 对账 | Match records by common keys and time window. | Reconcile |
| [Conversion rate](#en-04) | 转化率 | Share of an eligible base completing a target action. | Rate bases |
| [Subset relationship](#en-05) | 包含关系 | Every downstream member belongs to the defined upstream set. | Integrity |
| [Zero denominator](#en-06) | 零分母 | A ratio is undefined when its denominator is zero. | Zero denominator |
| [Percentage point · pp](#en-07) | 百分点 | Unit of the arithmetic difference between percentages. | Percentage points |
| [Pooled rate](#en-08) | 加权合并率 | Divide summed numerators by summed denominators on a consistent basis. | Weighted aggregation |
| [Axis baseline](#en-09) | 坐标轴基线 | The reference value from which bar lengths start. | Chart clarity |
| [Causal attribution](#en-10) | 因果归因 | Assess whether a factor caused the observed change. | Attribution |
| [Concurrency](#en-11) | 并发量 | Number of cases requiring service at the same time. | Staff workload |
| [Attribution window](#en-12) | 归因窗口 | Time within which an action may count toward a prior contact. | Delayed conversion |
| [Page views · PV](#en-13) | 浏览量 | Total page views including repeat visits. | Page views |
| [Relative change](#en-14) | 相对变化率 | Difference divided by a nonzero baseline. | Zero baseline |
| [Simple mean](#en-15) | 简单平均 | Sum divided by count with equal weights. | Equal traffic |
| [Time trend](#en-16) | 时间趋势 | A directional pattern across repeated observations. | Two dates |
| [Stratified analysis](#en-17) | 分层分析 | Compare outcomes within groups such as channels. | All channels down |
| [Book inventory](#en-18) | 账面结存 | Opening balance plus inflows less outflows. | Book balance |
| [Inventory variance](#en-19) | 盘点差异 | Here, physical count minus book quantity. | Variance |
| [Cutoff testing](#en-20) | 截止测试 | Check whether transactions near a boundary enter the proper period. | Cutoff test |

<a id="en-more"></a>

**12 additional terms**　Select a term in the first column for bilingual definitions, three standalone prompts and professional reasoning.

| Additional term | 中文 | Plain meaning | Further reading |
| --- | --- | --- | --- |
| [Granularity](#en-x01) | 统计粒度 | The observation level represented by each row. | [Defining success](01-问题与口径.md#english) |
| [Unique key](#en-x02) | 唯一键 | A field or combination identifying a record uniquely. | [Data checks](02-数据核对.md#english) |
| [Unique visitors · UV](#en-x03) | 独立访客 | Visitors deduplicated within a period by one identity rule. | [Registration rate](03-报名率.md#english) |
| [Base effect](#en-x04) | 基数效应 | Equal changes produce different rates on different bases. | [Measuring change](04-变化幅度.md#english) |
| [Weighted average](#en-x05) | 加权平均 | Sum weighted values and divide by total weight. | [Combining days](05-跨日汇总.md#english) |
| [Dual-axis chart](#en-x06) | 双轴图 | Two scales share a chart and may suggest misleading associations. | [Charts](06-图表表达.md#english) |
| [Simpson’s paradox](#en-x07) | 辛普森悖论 | An association within groups can reverse after aggregation. | [Investigating causes](07-原因排查.md#english) |
| [Direct standardization](#en-x08) | 直接标准化 | Applying each group’s stratum rates to common weights. | [Worked example](#en-x08) |
| [Contingency table](#en-x09) | 列联表 | A table of counts cross-classified by categories. | [Worked example](#en-x09) |
| [Marginal total](#en-x10) | 边际合计 | A total across the categories of another dimension. | [Worked example](#en-x10) |
| [Pivot table](#en-x11) | 透视表 | A table regrouping and aggregating data by chosen fields. | [Worked example](#en-x11) |
| [Long format](#en-x12) | 长表 | A layout storing related observations in separate rows. | [Worked example](#en-x12) |

Further reading · [Berkeley Math Circle · Simpson’s paradox](https://mathcircle.berkeley.edu/sites/default/files/handouts/2019/Simpson%20Paradox%20-%20Lisa%20Goldberg%20BMC%20Dec%2015%202019_0.pdf)

[Contents](#english) · [Chinese glossary](#zh-terms) · [All terms](../../TERMS.md#en-t18)

## One edit that matters

| Weak draft | Revision | Why it helps |
| --- | --- | --- |
| More signups mean a higher rate. | 20/100 to 25/200 adds five signups while the rate falls 7.5 points. | Doubling the denominator reverses the comparison. |

## Find a practice case by lesson

| Lesson | Applied example | New constraint |
| --- | --- | --- |
| [Defining success](01-问题与口径.md#english) | [Rate bases](#en-04) | [Staff workload](#en-11) |
| [Data checks](02-数据核对.md#english) | [Integrity](#en-05) | [Delayed conversion](#en-12) |
| [Registration rate](03-报名率.md#english) | [Zero denominator](#en-06) | [Page views](#en-13) |
| [Measuring change](04-变化幅度.md#english) | [Percentage points](#en-07) | [Zero baseline](#en-14) |
| [Combining days](05-跨日汇总.md#english) | [Weighted aggregation](#en-08) | [Equal traffic](#en-15) |
| [Charts](06-图表表达.md#english) | [Chart clarity](#en-09) | [Two dates](#en-16) |
| [Investigating causes](07-原因排查.md#english) | [Attribution](#en-10) | [All channels down](#en-17) |

## Start with your goal

> **Shop orders**　Practice data. Last week 30 web and 20 store orders, this week 45 web and 15 store. Channels exclusive.

<a id="en-01"></a>

### 01　Unusual movement

[简体中文](#zh-01) · [Contents](#english) · [Contribution](#en-02)

**Absolute change · 绝对变化量**　Current minus prior value in the original unit, retaining sign.　[Glossary](#en-terms)

![Absolute change — Current minus prior value in the original unit, retaining sign](figures/18-01.png)

**Use for**　Find opposing movements.

**Beginner**

```text
Shop orders. Practice data. Last week 30 web and 20 store orders, this week 45 web
and 15 store. Channels exclusive.
Find opposing movements.
```

**Intermediate**

```text
Shop orders. Practice data. Last week 30 web and 20 store orders, this week 45 web
and 15 store. Channels exclusive.
Find opposing movements. Compute total and channel changes.
```

**Advanced**

```text
Shop orders. Practice data. Last week 30 web and 20 store orders, this week 45 web
and 15 store. Channels exclusive.
Find opposing movements. Compute total and channel changes.
Give reproducible arithmetic and one unsupported inference.
Reconcile channel counts to totals and mark what cannot be concluded without order
records.
```

**Professional reasoning · Data analyst**　Total growth can hide local loss. Order totals cannot establish individual behavior.

> **Example or check**　Total up ten, store down five.

<a id="en-02"></a>

### 02　Contribution

[简体中文](#zh-02) · [Contents](#english) · [Reconcile](#en-03)

**Contribution analysis · 贡献分解**　Break total change into component contributions.　[Glossary](#en-terms)

![Contribution analysis — Break total change into component contributions](figures/18-02.png)

**Use for**　Decompose net growth.

**Beginner**

```text
Shop orders. Practice data. Last week 30 web and 20 store orders, this week 45 web
and 15 store. Channels exclusive.
Decompose net growth.
```

**Intermediate**

```text
Shop orders. Practice data. Last week 30 web and 20 store orders, this week 45 web
and 15 store. Channels exclusive.
Decompose net growth. Reconcile channel changes and explain negative contribution.
```

**Advanced**

```text
Shop orders. Practice data. Last week 30 web and 20 store orders, this week 45 web
and 15 store. Channels exclusive.
Decompose net growth. Reconcile channel changes and explain negative contribution.
Give reproducible arithmetic and one unsupported inference.
Reconcile channel counts to totals and mark what cannot be concluded without order
records.
```

**Professional reasoning · Data analyst**　One channel can offset another. Order totals cannot establish individual behavior.

> **Example or check**　Web gain of 15 offsets a five-order loss.

<a id="en-03"></a>

### 03　Reconcile

[简体中文](#zh-03) · [Contents](#english) · [Unusual movement](#en-01)

**Reconciliation · 对账**　Match records by common keys and time window.　[Glossary](#en-terms)

![Reconciliation — Match records by common keys and time window](figures/18-03.png)

**Use for**　Investigate a payment report with 58 orders.

**Beginner**

```text
Shop orders. Practice data. Last week 30 web and 20 store orders, this week 45 web
and 15 store. Channels exclusive.
Investigate a payment report with 58 orders.
```

**Intermediate**

```text
Shop orders. Practice data. Last week 30 web and 20 store orders, this week 45 web
and 15 store. Channels exclusive.
Investigate a payment report with 58 orders. Check keys and time scope before
refunds. Avoid guessing.
```

**Advanced**

```text
Shop orders. Practice data. Last week 30 web and 20 store orders, this week 45 web
and 15 store. Channels exclusive.
Investigate a payment report with 58 orders. Check keys and time scope before
refunds. Avoid guessing.
Give reproducible arithmetic and one unsupported inference.
Reconcile channel counts to totals and mark what cannot be concluded without order
records.
```

**Professional reasoning · Data analyst**　A gap of two does not identify missing orders. Order totals cannot establish individual behavior.

> **Example or check**　Compare unique order IDs both ways.

## Work through one case

> **Email signup analysis**　Simulated campaign A sent to 200, delivered to 180, signed up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel, signups from deliveries. Overlap unknown.

<a id="en-04"></a>

### 04　Rate bases

[简体中文](#zh-04) · [Contents](#english) · [Defining success](01-问题与口径.md#english) · [Staff workload](#en-11)

**Conversion rate · 转化率**　Share of an eligible base completing a target action.　[Glossary](#en-terms)

![Conversion rate — Share of an eligible base completing a target action](figures/18-04.png)

**Use for**　Compare sent and delivered bases.

**Beginner**

```text
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed
up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel,
signups from deliveries. Overlap unknown.
Compare sent and delivered bases.
```

**Intermediate**

```text
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed
up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel,
signups from deliveries. Overlap unknown.
Compare sent and delivered bases. Separate end-to-end performance from
post-delivery response.
```

**Advanced**

```text
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed
up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel,
signups from deliveries. Overlap unknown.
Compare sent and delivered bases. Separate end-to-end performance from
post-delivery response.
State numerator, denominator, units and deduplication scope.
Test comparability under a changed denominator and state the limit of missing
cross-channel identities.
```

**Professional reasoning · Data analyst**　Only the sent base includes failed delivery. Channels may reach the same person.

> **Example or check**　A yields 9 percent sent and 10 percent delivered.

<a id="en-05"></a>

### 05　Integrity

[简体中文](#zh-05) · [Contents](#english) · [Data checks](02-数据核对.md#english) · [Delayed conversion](#en-12)

**Subset relationship · 包含关系**　Every downstream member belongs to the defined upstream set.　[Glossary](#en-terms)

![Subset relationship — Every downstream member belongs to the defined upstream set](figures/18-05.png)

**Use for**　Define row checks.

**Beginner**

```text
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed
up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel,
signups from deliveries. Overlap unknown.
Define row checks.
```

**Intermediate**

```text
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed
up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel,
signups from deliveries. Overlap unknown.
Define row checks. Check nonnegative integers and nested counts.
```

**Advanced**

```text
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed
up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel,
signups from deliveries. Overlap unknown.
Define row checks. Check nonnegative integers and nested counts.
State numerator, denominator, units and deduplication scope.
Test comparability under a changed denominator and state the limit of missing
cross-channel identities.
```

**Professional reasoning · Data analyst**　Nesting assumes a shared cohort. Channels may reach the same person.

> **Example or check**　Check attribution windows on violation.

<a id="en-06"></a>

### 06　Zero denominator

[简体中文](#zh-06) · [Contents](#english) · [Registration rate](03-报名率.md#english) · [Page views](#en-13)

**Zero denominator · 零分母**　A ratio is undefined when its denominator is zero.　[Glossary](#en-terms)

![Zero denominator — A ratio is undefined when its denominator is zero](figures/18-06.png)

**Use for**　Handle zero deliveries.

**Beginner**

```text
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed
up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel,
signups from deliveries. Overlap unknown.
Handle zero deliveries.
```

**Intermediate**

```text
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed
up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel,
signups from deliveries. Overlap unknown.
Handle zero deliveries. Separate no exposure from no response.
```

**Advanced**

```text
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed
up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel,
signups from deliveries. Overlap unknown.
Handle zero deliveries. Separate no exposure from no response.
State numerator, denominator, units and deduplication scope.
Test comparability under a changed denominator and state the limit of missing
cross-channel identities.
```

**Professional reasoning · Data analyst**　Division by zero cannot yield a rate. Channels may reach the same person.

> **Example or check**　Mark no deliveries as unavailable.

<a id="en-07"></a>

### 07　Percentage points

[简体中文](#zh-07) · [Contents](#english) · [Measuring change](04-变化幅度.md#english) · [Zero baseline](#en-14)

**Percentage point · pp · 百分点**　Unit of the arithmetic difference between percentages.　[Glossary](#en-terms)

![Percentage point · pp — Unit of the arithmetic difference between percentages](figures/18-07.png)

**Use for**　Compare response among deliveries.

**Beginner**

```text
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed
up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel,
signups from deliveries. Overlap unknown.
Compare response among deliveries.
```

**Intermediate**

```text
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed
up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel,
signups from deliveries. Overlap unknown.
Compare response among deliveries. Report points and relative change from A.
```

**Advanced**

```text
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed
up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel,
signups from deliveries. Overlap unknown.
Compare response among deliveries. Report points and relative change from A.
State numerator, denominator, units and deduplication scope.
Test comparability under a changed denominator and state the limit of missing
cross-channel identities.
```

**Professional reasoning · Data analyst**　Relative and absolute changes use different units. Channels may reach the same person.

> **Example or check**　A is 18/180 or 10%. B is 12/80 or 15%. B exceeds A by five percentage points, or 50% relative to A.

<a id="en-08"></a>

### 08　Weighted aggregation

[简体中文](#zh-08) · [Contents](#english) · [Combining days](05-跨日汇总.md#english) · [Equal traffic](#en-15)

**Pooled rate · 加权合并率**　Divide summed numerators by summed denominators on a consistent basis.　[Glossary](#en-terms)

![Pooled rate — Divide summed numerators by summed denominators on a consistent basis](figures/18-08.png)

**Use for**　Pool channel deliveries.

**Beginner**

```text
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed
up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel,
signups from deliveries. Overlap unknown.
Pool channel deliveries.
```

**Intermediate**

```text
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed
up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel,
signups from deliveries. Overlap unknown.
Pool channel deliveries. Compare equal and delivery weights without cross-channel
deduplication.
```

**Advanced**

```text
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed
up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel,
signups from deliveries. Overlap unknown.
Pool channel deliveries. Compare equal and delivery weights without cross-channel
deduplication.
State numerator, denominator, units and deduplication scope.
Test comparability under a changed denominator and state the limit of missing
cross-channel identities.
```

**Professional reasoning · Data analyst**　Larger channels contribute more exposures. Channels may reach the same person.

> **Example or check**　30 over 260 is about 11.54 percent.

<a id="en-09"></a>

### 09　Chart clarity

[简体中文](#zh-09) · [Contents](#english) · [Charts](06-图表表达.md#english) · [Two dates](#en-16)

**Axis baseline · 坐标轴基线**　The reference value from which bar lengths start.　[Glossary](#en-terms)

![Axis baseline — The reference value from which bar lengths start](figures/18-09.png)

**Use for**　Specify paired bars.

**Beginner**

```text
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed
up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel,
signups from deliveries. Overlap unknown.
Specify paired bars.
```

**Intermediate**

```text
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed
up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel,
signups from deliveries. Overlap unknown.
Specify paired bars. Use zero baseline, rates and bases without dual axes.
```

**Advanced**

```text
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed
up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel,
signups from deliveries. Overlap unknown.
Specify paired bars. Use zero baseline, rates and bases without dual axes.
State numerator, denominator, units and deduplication scope.
Test comparability under a changed denominator and state the limit of missing
cross-channel identities.
```

**Professional reasoning · Data analyst**　Equal visual distances require a common scale. Channels may reach the same person.

> **Example or check**　Label B as 12/80.

<a id="en-10"></a>

### 10　Attribution

[简体中文](#zh-10) · [Contents](#english) · [Investigating causes](07-原因排查.md#english) · [All channels down](#en-17)

**Causal attribution · 因果归因**　Assess whether a factor caused the observed change.　[Glossary](#en-terms)

![Causal attribution — Assess whether a factor caused the observed change](figures/18-10.png)

**Use for**　Evaluate B copy.

**Beginner**

```text
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed
up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel,
signups from deliveries. Overlap unknown.
Evaluate B copy.
```

**Intermediate**

```text
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed
up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel,
signups from deliveries. Overlap unknown.
Evaluate B copy. List audience and timing differences and design a fair retest.
```

**Advanced**

```text
Email signup analysis. Simulated campaign A sent to 200, delivered to 180, signed
up 18. B sent to 100, delivered to 80, signed up 12. Unique within each channel,
signups from deliveries. Overlap unknown.
Evaluate B copy. List audience and timing differences and design a fair retest.
State numerator, denominator, units and deduplication scope.
Test comparability under a changed denominator and state the limit of missing
cross-channel identities.
```

**Professional reasoning · Data analyst**　Channel choice is not random assignment. Channels may reach the same person.

> **Example or check**　Report the observed gap only.

## Change a constraint

Each variation includes the original brief and a new condition. Let the new condition take priority. Try the task before revealing the suggested answer.

<a id="en-11"></a>

### 11　Staff workload

[简体中文](#zh-11) · [Contents](#english) · [Defining success](01-问题与口径.md#english) · [Rate bases](#en-04)

**Concurrency · 并发量**　Number of cases requiring service at the same time.　[Glossary](#en-terms)

![Concurrency — Number of cases requiring service at the same time](figures/18-11.png)

**Change**　What else would help plan staffing?

**Beginner**

```text
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups.
Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that
day's visitors. No cross-day IDs.
Reference — Tuesday had more sign-ups. Monday converted a higher share. Turnout is
unknown.
Apply this change — What else would help plan staffing?
```

**Intermediate**

```text
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups.
Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that
day's visitors. No cross-day IDs.
Reference — Tuesday had more sign-ups. Monday converted a higher share. Turnout is
unknown.
Apply this change — What else would help plan staffing?
Specify granularity for turnout, arrival window and service time.
```

**Advanced**

```text
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups.
Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that
day's visitors. No cross-day IDs.
Reference — Tuesday had more sign-ups. Monday converted a higher share. Turnout is
unknown.
Apply this change — What else would help plan staffing?
Specify granularity for turnout, arrival window and service time.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Reconcile by a second method or total and identify one unsupported causal claim.
```

**Professional reasoning · Data analyst**　Workload depends on overlapping arrivals and service times. Daily signup totals hide short bursts.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

Collect session, actual arrival time and concurrent attendance. Daily registrations don't establish peak workload.

</details>

<a id="en-12"></a>

### 12　Delayed conversion

[简体中文](#zh-12) · [Contents](#english) · [Data checks](02-数据核对.md#english) · [Integrity](#en-05)

**Attribution window · 归因窗口**　Time within which an action may count toward a prior contact.　[Glossary](#en-terms)

![Attribution window — Time within which an action may count toward a prior contact](figures/18-12.png)

**Change**　What if later sign-ups credit an earlier visit?

**Beginner**

```text
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups.
Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that
day's visitors. No cross-day IDs.
Reference — 20 ≤ 100 and 25 ≤ 200. Neither check verifies deduplication.
Apply this change — What if later sign-ups credit an earlier visit?
```

**Intermediate**

```text
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups.
Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that
day's visitors. No cross-day IDs.
Reference — 20 ≤ 100 and 25 ≤ 200. Neither check verifies deduplication.
Apply this change — What if later sign-ups credit an earlier visit?
Illustrate date misalignment with a Monday visit and Tuesday signup.
```

**Advanced**

```text
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups.
Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that
day's visitors. No cross-day IDs.
Reference — 20 ≤ 100 and 25 ≤ 200. Neither check verifies deduplication.
Apply this change — What if later sign-ups credit an earlier visit?
Illustrate date misalignment with a Monday visit and Tuesday signup.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Reconcile by a second method or total and identify one unsupported causal claim.
```

**Professional reasoning · Data analyst**　With a longer window the numerator may come from earlier visitors. Link visits to later signups before flagging anomalies.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

Align attribution windows before applying a same-day upper bound.

</details>

<a id="en-13"></a>

### 13　Page views

[简体中文](#zh-13) · [Contents](#english) · [Registration rate](03-报名率.md#english) · [Zero denominator](#en-06)

**Page views · PV · 浏览量**　Total page views including repeat visits.　[Glossary](#en-terms)

![Page views · PV — Total page views including repeat visits](figures/18-13.png)

**Change**　What if you count page views instead?

**Beginner**

```text
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups.
Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that
day's visitors. No cross-day IDs.
Reference — 20/100 gives 20%, 25/200 gives 12.5%. Use =C2/B2 for valid rows.
Apply this change — What if you count page views instead?
```

**Intermediate**

```text
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups.
Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that
day's visitors. No cross-day IDs.
Reference — 20/100 gives 20%, 25/200 gives 12.5%. Use =C2/B2 for valid rows.
Apply this change — What if you count page views instead?
Rename the ratio and explain why it is not per-person probability.
```

**Advanced**

```text
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups.
Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that
day's visitors. No cross-day IDs.
Reference — 20/100 gives 20%, 25/200 gives 12.5%. Use =C2/B2 for valid rows.
Apply this change — What if you count page views instead?
Rename the ratio and explain why it is not per-person probability.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Reconcile by a second method or total and identify one unsupported causal claim.
```

**Professional reasoning · Data analyst**　A visitor can generate multiple views. The revised ratio measures signups per view and carries no individual probability.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

Report sign-ups per 100 page views. One person can generate several views.

</details>

<a id="en-14"></a>

### 14　Zero baseline

[简体中文](#zh-14) · [Contents](#english) · [Measuring change](04-变化幅度.md#english) · [Percentage points](#en-07)

**Relative change · 相对变化率**　Difference divided by a nonzero baseline.　[Glossary](#en-terms)

![Relative change — Difference divided by a nonzero baseline](figures/18-14.png)

**Change**　What if Monday's rate were zero?

**Beginner**

```text
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups.
Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that
day's visitors. No cross-day IDs.
Reference — Five more sign-ups means 25% growth. The rate fell 7.5 percentage
points, a relative drop of 37.5%.
Apply this change — What if Monday's rate were zero?
```

**Intermediate**

```text
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups.
Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that
day's visitors. No cross-day IDs.
Reference — Five more sign-ups means 25% growth. The rate fell 7.5 percentage
points, a relative drop of 37.5%.
Apply this change — What if Monday's rate were zero?
Keep point change and explain why relative growth is unavailable.
```

**Advanced**

```text
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups.
Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that
day's visitors. No cross-day IDs.
Reference — Five more sign-ups means 25% growth. The rate fell 7.5 percentage
points, a relative drop of 37.5%.
Apply this change — What if Monday's rate were zero?
Keep point change and explain why relative growth is unavailable.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Reconcile by a second method or total and identify one unsupported causal claim.
```

**Professional reasoning · Data analyst**　A point difference uses subtraction. Relative change divides by the baseline. Report the defined comparison when that baseline is zero.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

A relative rate change would lack a nonzero baseline. The percentage-point change remains defined. A move from 0% to 12.5% adds 12.5 percentage points. Relative growth is undefined.

</details>

<a id="en-15"></a>

### 15　Equal traffic

[简体中文](#zh-15) · [Contents](#english) · [Combining days](05-跨日汇总.md#english) · [Weighted aggregation](#en-08)

**Simple mean · 简单平均**　Sum divided by count with equal weights.　[Glossary](#en-terms)

![Simple mean — Sum divided by count with equal weights](figures/18-15.png)

**Change**　What if both days had equal visitors?

**Beginner**

```text
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups.
Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that
day's visitors. No cross-day IDs.
Reference — The daily average is 16.25%. Pooled visitor-days give 45/300 or 15%.
Apply this change — What if both days had equal visitors?
```

**Intermediate**

```text
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups.
Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that
day's visitors. No cross-day IDs.
Reference — The daily average is 16.25%. Pooled visitor-days give 45/300 or 15%.
Apply this change — What if both days had equal visitors?
Assume equal positive volumes and identify remaining cross-day linkage needs.
```

**Advanced**

```text
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups.
Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that
day's visitors. No cross-day IDs.
Reference — The daily average is 16.25%. Pooled visitor-days give 45/300 or 15%.
Apply this change — What if both days had equal visitors?
Assume equal positive volumes and identify remaining cross-day linkage needs.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Reconcile by a second method or total and identify one unsupported causal claim.
```

**Professional reasoning · Data analyst**　Equal denominators give each day equal weight. Identifying repeat visitors still requires a cross-day key.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

With equal positive counts the two averages match. Unique people still require deduplication.

</details>

<a id="en-16"></a>

### 16　Two dates

[简体中文](#zh-16) · [Contents](#english) · [Charts](06-图表表达.md#english) · [Chart clarity](#en-09)

**Time trend · 时间趋势**　A directional pattern across repeated observations.　[Glossary](#en-terms)

![Time trend — A directional pattern across repeated observations](figures/18-16.png)

**Change**　What claims can't two days establish?

**Beginner**

```text
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups.
Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that
day's visitors. No cross-day IDs.
Reference — Top bars show 20 and 25 sign-ups. Bottom labels show 20% and 12.5%.
Apply this change — What claims can't two days establish?
```

**Intermediate**

```text
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups.
Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that
day's visitors. No cross-day IDs.
Reference — Top bars show 20 and 25 sign-ups. Bottom labels show 20% and 12.5%.
Apply this change — What claims can't two days establish?
Give a defensible description and one trend claim to withdraw.
```

**Advanced**

```text
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups.
Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that
day's visitors. No cross-day IDs.
Reference — Top bars show 20 and 25 sign-ups. Bottom labels show 20% and 12.5%.
Apply this change — What claims can't two days establish?
Give a defensible description and one trend claim to withdraw.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Reconcile by a second method or total and identify one unsupported causal claim.
```

**Professional reasoning · Data analyst**　Two dates give one change. Without repeated periods, a temporary fluctuation cannot be separated from a trend.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

Avoid a persistent decline, seasonal pattern or definite long-term turning point.

</details>

<a id="en-17"></a>

### 17　All channels down

[简体中文](#zh-17) · [Contents](#english) · [Investigating causes](07-原因排查.md#english) · [Attribution](#en-10)

**Stratified analysis · 分层分析**　Compare outcomes within groups such as channels.　[Glossary](#en-terms)

![Stratified analysis — Compare outcomes within groups such as channels](figures/18-17.png)

**Change**　What if all channels declined too?

**Beginner**

```text
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups.
Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that
day's visitors. No cross-day IDs.
Reference — Overall conversion can fall if a low-converting channel grows even
with every channel rate unchanged.
Apply this change — What if all channels declined too?
```

**Intermediate**

```text
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups.
Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that
day's visitors. No cross-day IDs.
Reference — Overall conversion can fall if a low-converting channel grows even
with every channel rate unchanged.
Apply this change — What if all channels declined too?
Distinguish instrumentation, shared page and audience changes with checks.
```

**Advanced**

```text
Original task — Fictional event data: Monday had 100 visitors and 20 sign-ups.
Tuesday had 200 and 25. Each day counts unique people and sign-ups came from that
day's visitors. No cross-day IDs.
Reference — Overall conversion can fall if a low-converting channel grows even
with every channel rate unchanged.
Apply this change — What if all channels declined too?
Distinguish instrumentation, shared page and audience changes with checks.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Reconcile by a second method or total and identify one unsupported causal claim.
```

**Professional reasoning · Data analyst**　When rates fall within channels, a changing channel mix alone is insufficient. Check shared pages and tracking definitions.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

Check shared registration pages, metric definitions, missing events and scheduling changes before attributing a cause.

</details>

## Check before delivery

> **Inventory reconciliation**　Opening 50 units, received 20, sold 12, counted 55.

<a id="en-18"></a>

### 18　Book balance

[简体中文](#zh-18) · [Contents](#english) · [Variance](#en-19)

**Book inventory · 账面结存**　Opening balance plus inflows less outflows.　[Glossary](#en-terms)

![Book inventory — Opening balance plus inflows less outflows](figures/18-18.png)

**Use for**　Compute expected stock.

**Beginner**

```text
Inventory reconciliation. Opening 50 units, received 20, sold 12, counted 55.
Compute expected stock.
```

**Intermediate**

```text
Inventory reconciliation. Opening 50 units, received 20, sold 12, counted 55.
Compute expected stock. Specify signs and units for each flow.
```

**Advanced**

```text
Inventory reconciliation. Opening 50 units, received 20, sold 12, counted 55.
Compute expected stock. Specify signs and units for each flow.
Preserve originals and give audit order.
If an unposted withdrawal is found, list the checks required before attributing
the difference.
```

**Professional reasoning · Data analyst**　Flow direction determines balance. Overwriting destroys discrepancy evidence.

> **Example or check**　58 expected.

<a id="en-19"></a>

### 19　Variance

[简体中文](#zh-19) · [Contents](#english) · [Cutoff test](#en-20)

**Inventory variance · 盘点差异**　Here, physical count minus book quantity.　[Glossary](#en-terms)

![Inventory variance — Here, physical count minus book quantity](figures/18-19.png)

**Use for**　Identify variance direction.

**Beginner**

```text
Inventory reconciliation. Opening 50 units, received 20, sold 12, counted 55.
Identify variance direction.
```

**Intermediate**

```text
Inventory reconciliation. Opening 50 units, received 20, sold 12, counted 55.
Identify variance direction. Use count minus book. Separate shortage from cause.
```

**Advanced**

```text
Inventory reconciliation. Opening 50 units, received 20, sold 12, counted 55.
Identify variance direction. Use count minus book. Separate shortage from cause.
Preserve originals and give audit order.
If an unposted withdrawal is found, list the checks required before attributing
the difference.
```

**Professional reasoning · Data analyst**　A short count need not mean loss. Overwriting destroys discrepancy evidence.

> **Example or check**　55 minus 58 is minus three.

<a id="en-20"></a>

### 20　Cutoff test

[简体中文](#zh-20) · [Contents](#english) · [Book balance](#en-18)

**Cutoff testing · 截止测试**　Check whether transactions near a boundary enter the proper period.　[Glossary](#en-terms)

![Cutoff testing — Check whether transactions near a boundary enter the proper period](figures/18-20.png)

**Use for**　Check timing differences.

**Beginner**

```text
Inventory reconciliation. Opening 50 units, received 20, sold 12, counted 55.
Check timing differences.
```

**Intermediate**

```text
Inventory reconciliation. Opening 50 units, received 20, sold 12, counted 55.
Check timing differences. Align physical and ledger cutoff before listing
intervening records.
```

**Advanced**

```text
Inventory reconciliation. Opening 50 units, received 20, sold 12, counted 55.
Check timing differences. Align physical and ledger cutoff before listing
intervening records.
Preserve originals and give audit order.
If an unposted withdrawal is found, list the checks required before attributing
the difference.
```

**Professional reasoning · Data analyst**　One transaction can cross a cutoff. Overwriting destroys discrepancy evidence.

> **Example or check**　Check timestamps of the last three transactions.

## Additional terms in practice

<a id="en-x01"></a>

### Extension 01　Granularity · 统计粒度

[简体中文](#zh-x01) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　The observation level represented by each row.

![Granularity — The observation level represented by each row](figures/18-21.png)

**Beginner**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Define one cell.
```

**Intermediate**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Define one cell. Distinguish attempts from people.
```

**Advanced**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Define one cell. Distinguish attempts from people. Show
four cells and both group totals, recompute accuracy and explain the task mix
without inferring individual ability. Explain one decision about Granularity
and the evidence behind it.
```

**Professional reasoning · Data analyst**　One person can submit multiple attempts.

<a id="en-x02"></a>

### Extension 02　Unique key · 唯一键

[简体中文](#zh-x02) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　A field or combination identifying a record uniquely.

![Unique key — A field or combination identifying a record uniquely](figures/18-22.png)

**Beginner**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Choose a summary key.
```

**Intermediate**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Choose a summary key. Test whether group and difficulty
together distinguish all four rows.
```

**Advanced**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Choose a summary key. Test whether group and difficulty
together distinguish all four rows. Show four cells and both group totals,
recompute accuracy and explain the task mix without inferring individual
ability. Explain one decision about Unique key and the evidence behind it.
```

**Professional reasoning · Data analyst**　Group alone merges difficulty levels.

<a id="en-x03"></a>

### Extension 03　Unique visitors · UV · 独立访客

[简体中文](#zh-x03) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Visitors deduplicated within a period by one identity rule.

![Unique visitors · UV — Visitors deduplicated within a period by one identity rule](figures/18-23.png)

**Beginner**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Assess unique visitor availability.
```

**Intermediate**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Assess unique visitor availability. Specify missing
identity and period information for deduplication.
```

**Advanced**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Assess unique visitor availability. Specify missing
identity and period information for deduplication. Show four cells and both
group totals, recompute accuracy and explain the task mix without inferring
individual ability. Explain one decision about Unique visitors · UV and the
evidence behind it.
```

**Professional reasoning · Data analyst**　Aggregates cannot recover distinct identities.

<a id="en-x04"></a>

### Extension 04　Base effect · 基数效应

[简体中文](#zh-x04) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Equal changes produce different rates on different bases.

![Base effect — Equal changes produce different rates on different bases](figures/18-24.png)

**Beginner**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Compare one more correct answer.
```

**Intermediate**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Compare one more correct answer. Hold totals fixed and
increment 9 and 30 separately in percentage points.
```

**Advanced**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Compare one more correct answer. Hold totals fixed and
increment 9 and 30 separately in percentage points. Show four cells and both
group totals, recompute accuracy and explain the task mix without inferring
individual ability. Explain one decision about Base effect and the evidence
behind it.
```

**Professional reasoning · Data analyst**　One correction has more impact on a small base.

<a id="en-x05"></a>

### Extension 05　Weighted average · 加权平均

[简体中文](#zh-x05) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Sum weighted values and divide by total weight.

![Weighted average — Sum weighted values and divide by total weight](figures/18-25.png)

**Beginner**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Compute overall group rates.
```

**Intermediate**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Compute overall group rates. Weight by attempts and verify
against pooled counts.
```

**Advanced**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Compute overall group rates. Weight by attempts and verify
against pooled counts. Show four cells and both group totals, recompute
accuracy and explain the task mix without inferring individual ability.
Explain one decision about Weighted average and the evidence behind it.
```

**Professional reasoning · Data analyst**　A simple mean gives both difficulties equal influence.

<a id="en-x06"></a>

### Extension 06　Dual-axis chart · 双轴图

[简体中文](#zh-x06) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Two scales share a chart and may suggest misleading associations.

![Dual-axis chart — Two scales share a chart and may suggest misleading associations](figures/18-26.png)

**Beginner**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Sketch attempts and accuracy.
```

**Intermediate**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Sketch attempts and accuracy. Compare dual axes with
aligned panels and flag misleading alignment.
```

**Advanced**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Sketch attempts and accuracy. Compare dual axes with
aligned panels and flag misleading alignment. Show four cells and both group
totals, recompute accuracy and explain the task mix without inferring
individual ability. Explain one decision about Dual-axis chart and the
evidence behind it.
```

**Professional reasoning · Data analyst**　Independent scales can create apparent co-movement.

<a id="en-x07"></a>

### Extension 07　Simpson’s paradox · 辛普森悖论

[简体中文](#zh-x07) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　An association within groups can reverse after aggregation.

![Simpson’s paradox — An association within groups can reverse after aggregation](figures/18-27.png)

**Beginner**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Compare subgroup and overall ranks.
```

**Intermediate**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Compare subgroup and overall ranks. Compare by difficulty
before comparing 39/110 with 82/110.
```

**Advanced**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Compare subgroup and overall ranks. Compare by difficulty
before comparing 39/110 with 82/110. Show four cells and both group totals,
recompute accuracy and explain the task mix without inferring individual
ability. Explain one decision about Simpson’s paradox and the evidence behind
it.
```

**Professional reasoning · Data analyst**　A leads in both strata yet a heavier hard-task mix pulls its overall rate down.

<a id="en-x08"></a>

### Extension 08　Direct standardization · 直接标准化

[简体中文](#zh-x08) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Applying each group’s stratum rates to common weights.

![Direct standardization — Applying each group’s stratum rates to common weights](figures/18-28.png)

**Beginner**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Recompute at a common mix.
```

**Intermediate**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Recompute at a common mix. Use half easy and half hard and
compare with observed rates.
```

**Advanced**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Recompute at a common mix. Use half easy and half hard and
compare with observed rates. Show four cells and both group totals, recompute
accuracy and explain the task mix without inferring individual ability.
Explain one decision about Direct standardization and the evidence behind it.
```

**Professional reasoning · Data analyst**　Shared weights remove the effect of differing mixes in the comparison.

<a id="en-x09"></a>

### Extension 09　Contingency table · 列联表

[简体中文](#zh-x09) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　A table of counts cross-classified by categories.

![Contingency table — A table of counts cross-classified by categories](figures/18-29.png)

**Beginner**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Tabulate correct and incorrect counts.
```

**Intermediate**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Tabulate correct and incorrect counts. Build a
group-by-outcome table per difficulty and derive misses.
```

**Advanced**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Tabulate correct and incorrect counts. Build a
group-by-outcome table per difficulty and derive misses. Show four cells and
both group totals, recompute accuracy and explain the task mix without
inferring individual ability. Explain one decision about Contingency table and
the evidence behind it.
```

**Professional reasoning · Data analyst**　Both outcomes allow denominator checks.

<a id="en-x10"></a>

### Extension 10　Marginal total · 边际合计

[简体中文](#zh-x10) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　A total across the categories of another dimension.

![Marginal total — A total across the categories of another dimension](figures/18-30.png)

**Beginner**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Calculate marginal totals.
```

**Intermediate**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Calculate marginal totals. Sum attempts separately by group
and difficulty and reconcile.
```

**Advanced**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Calculate marginal totals. Sum attempts separately by group
and difficulty and reconcile. Show four cells and both group totals, recompute
accuracy and explain the task mix without inferring individual ability.
Explain one decision about Marginal total and the evidence behind it.
```

**Professional reasoning · Data analyst**　Both paths should recover the same observations.

<a id="en-x11"></a>

### Extension 11　Pivot table · 透视表

[简体中文](#zh-x11) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　A table regrouping and aggregating data by chosen fields.

![Pivot table — A table regrouping and aggregating data by chosen fields](figures/18-31.png)

**Beginner**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Specify a pivot layout.
```

**Intermediate**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Specify a pivot layout. Put groups in rows and difficulty
in columns and divide summed counts.
```

**Advanced**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Specify a pivot layout. Put groups in rows and difficulty
in columns and divide summed counts. Show four cells and both group totals,
recompute accuracy and explain the task mix without inferring individual
ability. Explain one decision about Pivot table and the evidence behind it.
```

**Professional reasoning · Data analyst**　Averaging row rates can distort subgroup weights.

<a id="en-x12"></a>

### Extension 12　Long format · 长表

[简体中文](#zh-x12) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　A layout storing related observations in separate rows.

![Long format — A layout storing related observations in separate rows](figures/18-32.png)

**Beginner**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Convert to long form.
```

**Intermediate**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Convert to long form. Use group, difficulty, correct and
attempts with one row per pair.
```

**Advanced**

```text
Mock quiz table, correct over attempts. A easy 9/10, hard 30/100. B easy
80/100, hard 2/10. Convert to long form. Use group, difficulty, correct and
attempts with one row per pair. Show four cells and both group totals,
recompute accuracy and explain the task mix without inferring individual
ability. Explain one decision about Long format and the evidence behind it.
```

**Professional reasoning · Data analyst**　New difficulty levels can use the same calculation on added rows.

[Home](../../README.md#english) · [Category](../README.md#english) · [Task overview](../18-表格分析.md#english)
