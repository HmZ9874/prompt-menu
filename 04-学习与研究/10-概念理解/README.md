<a id="zh"></a>

**简体中文** · [English ↓](#english)

[首页](../../README.md) · [分区](../README.md) · [场景总览](../10-概念理解.md)

# 概念理解 · 67 项分级菜单

> [**图解与专业术语 · 35 项**](field.md#zh)　[定义与推理](field.md#zh-g1) · [概率语言](field.md#zh-g2) · [模型与表征](field.md#zh-g3)

> [本页术语表](#zh-terms) · [扩展术语 · 12 项](#zh-more) · [直接看提示词](#zh-01) · [全库术语索引](../../TERMS.md#zh-t10)

**选一项，复制任意一档。** 初阶先试做，中阶说清交付细节，高阶加入专业检查。每题下方都解释了判断依据。示例情境与数字供练习，使用时换成自己的材料。

**从用途开始**　[白话入门](#zh-01) · [概念辨别](#zh-02) · [实际应用](#zh-03)

**拆开做一遍**　[直觉模型](#zh-04) · [逐步计算](#zh-05) · [两种平均](#zh-06) · [极端测试](#zh-07) · [零人数](#zh-08) · [错误诊断](#zh-09) · [迁移练习](#zh-10)

**换条件再试**　[打乱顺序](#zh-11) · [整体平移](#zh-12) · [同值反例](#zh-13) · [连续替换](#zh-14) · [两个观测](#zh-15) · [超时人数](#zh-16) · [六笔订单](#zh-17)

**交付前检查**　[正向变化](#zh-18) · [反向变化](#zh-19) · [全程核对](#zh-20)

![正方形在哪里](guide.svg)

矩形和菱形重叠处是正方形。左侧和右侧的例子只属于其中一类。　[交集](field.md#zh-p12)

<a id="zh-terms"></a>

## 专业术语速查

点术语看对应练习。右栏是使用情境，同一概念也能用于其他情境。

| 术语 | English | 白话解释 | 对应练习 |
| --- | --- | --- | --- |
| [连续折扣](#zh-01) | Successive discounts | 每次折扣都作用于上一步的价格。 | 白话入门 |
| [等效折扣](#zh-02) | Equivalent discount | 一次应用就能得到相同终价的折扣。 | 概念辨别 |
| [差额](#zh-03) | Shortfall | 所需金额超过可用金额的部分。 | 实际应用 |
| [均分模型](#zh-04) | Equal sharing model | 把总量平均分配给每个成员来理解均值。 | 直觉模型 |
| [加权算术平均数](#zh-05) | Weighted arithmetic mean | 各数值乘权重求和再除以总权重。 | 逐步计算 |
| [等权平均](#zh-06) | Unweighted mean | 每个参加平均的单位权重相同。 | 两种平均 |
| [敏感性分析](#zh-07) | Sensitivity analysis | 改变一个输入看结果会变化多少。 | 极端测试 |
| [空集](#zh-08) | Empty set | 没有任何成员的集合，通常不定义其算术平均数。 | 零人数 |
| [范围检验](#zh-09) | Range check | 用合法上下界排除不可能的结果。 | 错误诊断 |
| [知识迁移](#zh-10) | Transfer of learning | 把已学规则用到不同题材的问题中。 | 迁移练习 |
| [置换不变性](#zh-11) | Permutation invariance | 重排同一批数据不会改变指定统计量。 | 打乱顺序 |
| [平移等变性](#zh-12) | Translation equivariance | 每个数加同一常数，均值也加该常数。 | 整体平移 |
| [反例法](#zh-13) | Disproof by counterexample | 用一个不符合断言的例子推翻普遍判断。 | 同值反例 |
| [顺序统计量](#zh-14) | Order statistic | 数据从小到大排列后指定位置的值。 | 连续替换 |
| [偶数样本中位数](#zh-15) | Even-sample median | 通常取排序后中央两个数的平均。 | 两个观测 |
| [超阈值计数](#zh-16) | Exceedance count | 统计严格超过给定界限的观测数量。 | 超时人数 |
| [中间秩次](#zh-17) | Central ranks | 偶数个数排序后中间的两个位置。 | 六笔订单 |
| [增长率](#zh-18) | Growth rate | 增加量除以非零基期值。 | 正向变化 |
| [降幅](#zh-19) | Percentage decrease | 减少量占原正数值的百分比。 | 反向变化 |
| [累计变化率](#zh-20) | Cumulative change | 各期变化倍率相乘后减一。 | 全程核对 |

<a id="zh-more"></a>

**扩展术语 · 12 项**　点第一列的术语，查看中英文解释、三档独立提示词和专业判断。

| 扩展术语 | English | 白话解释 | 延伸阅读 |
| --- | --- | --- | --- |
| [算术平均数](#zh-x01) | Arithmetic mean | 全部数值的和除以非零个数。 | [白话定义](01-白话定义.md#zh) |
| [总和](#zh-x02) | Sum | 把全部观察值相加的结果。 | [动手计算](02-动手计算.md#zh) |
| [中位数](#zh-x03) | Median | 排序后的中间值，偶数项通常取中间两项均值。 | [概念对比](03-概念对比.md#zh) |
| [离群值](#zh-x04) | Outlier | 与大多数观测相距很远的值。 | [极端值](04-极端值.md#zh) |
| [样本量](#zh-x05) | Sample size | 进入分析的观察个数。 | [边界情况](05-边界情况.md#zh) |
| [分位数](#zh-x06) | Quantile | 对应指定累计比例的数据位置或取值。 | [选择指标](06-选择指标.md#zh) |
| [众数](#zh-x07) | Mode | 出现频次最高的值，可能不止一个。 | [迁移检验](07-迁移检验.md#zh) |
| [极差](#zh-x08) | Range | 最大值与最小值的差。 | [本页示例](#zh-x08) |
| [四分位距](#zh-x09) | Interquartile range | 上四分位数减下四分位数。 | [本页示例](#zh-x09) |
| [总体方差](#zh-x10) | Population variance | 所有值与总体均值的偏差平方的平均数。 | [本页示例](#zh-x10) |
| [经验累积分布](#zh-x11) | Empirical cumulative distribution | 每个门槛下不超过该值的观察占比。 | [本页示例](#zh-x11) |
| [截尾均值](#zh-x12) | Trimmed mean | 两端各去掉约定比例后算的均值。 | [本页示例](#zh-x12) |

延伸阅读 · [NIST · Outlier fences](https://www.itl.nist.gov/div898/handbook/prc/section1/prc16.htm)

[回到本页目录](#zh) · [切换到英文术语表](#en-terms) · [全库术语索引](../../TERMS.md#zh-t10)

## 先看一处修改

| 容易误解的写法 | 修改示例 | 专业判断 |
| --- | --- | --- |
| 一般都等8分钟。 | 五人平均8分钟，中位数3分钟，其中一人等28分钟。 | 典型位置和总耗时对应不同问题。 |

## 按专题选练习

| 专题课 | 另一种场景 | 改变一个条件 |
| --- | --- | --- |
| [白话定义](01-白话定义.md) | [直觉模型](#zh-04) | [打乱顺序](#zh-11) |
| [动手计算](02-动手计算.md) | [逐步计算](#zh-05) | [整体平移](#zh-12) |
| [概念对比](03-概念对比.md) | [两种平均](#zh-06) | [同值反例](#zh-13) |
| [极端值](04-极端值.md) | [极端测试](#zh-07) | [连续替换](#zh-14) |
| [边界情况](05-边界情况.md) | [零人数](#zh-08) | [两个观测](#zh-15) |
| [选择指标](06-选择指标.md) | [错误诊断](#zh-09) | [超时人数](#zh-16) |
| [迁移检验](07-迁移检验.md) | [迁移练习](#zh-10) | [六笔订单](#zh-17) |

## 从用途开始

> **理解折扣**　原价100元先打八折再打九折。

<a id="zh-01"></a>

### 01　白话入门

[English](#en-01) · [本页目录](#zh) · [概念辨别](#zh-02)

**连续折扣 · Successive discounts**　每次折扣都作用于上一步的价格。　[术语表](#zh-terms)

![连续折扣示意图，每次折扣都作用于上一步的价格](figures/10-01.png)

**适合**　用购物小票解释。

**初阶**

```text
理解折扣。原价100元先打八折再打九折。
用购物小票解释。
```

**中阶**

```text
理解折扣。原价100元先打八折再打九折。
用购物小票解释。每一步只写当前价格、少付多少、还剩多少。
```

**高阶**

```text
理解折扣。原价100元先打八折再打九折。
用购物小票解释。每一步只写当前价格、少付多少、还剩多少。
标出每次计算的基数，最后反向核对。
再给一个直接把两次降幅相加的错误解法，标出第一步错在哪。
```

**数学教师为什么这样做**　可见金额比连续百分号更直观。两次折扣作用于不同金额。

> **示例或检查点**　先省20，再省8。

<a id="zh-02"></a>

### 02　概念辨别

[English](#en-02) · [本页目录](#zh) · [实际应用](#zh-03)

**等效折扣 · Equivalent discount**　一次应用就能得到相同终价的折扣。　[术语表](#zh-terms)

![等效折扣示意图，一次应用就能得到相同终价的折扣](figures/10-02.png)

**适合**　和直接七折比较。

**初阶**

```text
理解折扣。原价100元先打八折再打九折。
和直接七折比较。
```

**中阶**

```text
理解折扣。原价100元先打八折再打九折。
和直接七折比较。写相同原价下的两条计算路径。
```

**高阶**

```text
理解折扣。原价100元先打八折再打九折。
和直接七折比较。写相同原价下的两条计算路径。
标出每次计算的基数，最后反向核对。
再给一个直接把两次降幅相加的错误解法，标出第一步错在哪。
```

**数学教师为什么这样做**　固定原价才能比较优惠。两次折扣作用于不同金额。

> **示例或检查点**　72比70多2。

<a id="zh-03"></a>

### 03　实际应用

[English](#en-03) · [本页目录](#zh) · [白话入门](#zh-01)

**差额 · Shortfall**　所需金额超过可用金额的部分。　[术语表](#zh-terms)

![差额示意图，所需金额超过可用金额的部分](figures/10-03.png)

**适合**　判断71元能否买到。

**初阶**

```text
理解折扣。原价100元先打八折再打九折。
判断71元能否买到。
```

**中阶**

```text
理解折扣。原价100元先打八折再打九折。
判断71元能否买到。让学生先估算再核账，指出误差后果。
```

**高阶**

```text
理解折扣。原价100元先打八折再打九折。
判断71元能否买到。让学生先估算再核账，指出误差后果。
标出每次计算的基数，最后反向核对。
再给一个直接把两次降幅相加的错误解法，标出第一步错在哪。
```

**数学教师为什么这样做**　差一元也可能改变选择。两次折扣作用于不同金额。

> **示例或检查点**　连续两次折扣后还差1元。

## 拆开做一遍

> **学习加权平均**　甲组2人均分90，乙组8人均分70，求十人均分。

<a id="zh-04"></a>

### 04　直觉模型

[English](#en-04) · [本页目录](#zh) · [白话定义](01-白话定义.md) · [打乱顺序](#zh-11)

**均分模型 · Equal sharing model**　把总量平均分配给每个成员来理解均值。　[术语表](#zh-terms)

![均分模型示意图，把总量平均分配给每个成员来理解均值](figures/10-04.png)

**适合**　用十个座位解释。

**初阶**

```text
学习加权平均。甲组2人均分90，乙组8人均分70，求十人均分。
用十个座位解释。
```

**中阶**

```text
学习加权平均。甲组2人均分90，乙组8人均分70，求十人均分。
用十个座位解释。把组均分暂时写到组内每个座位并说明是假想。
```

**高阶**

```text
学习加权平均。甲组2人均分90，乙组8人均分70，求十人均分。
用十个座位解释。把组均分暂时写到组内每个座位并说明是假想。
用总分法复算，再给一道只改人数的题。
让学生先估答案更接近哪组，若算成80则指出实际给了谁相同权重。
```

**数学教师为什么这样做**　均分替代保总量但丢失差异。固定分数可以单独观察权重的作用。

> **示例或检查点**　不能说每人真考了这个分数。

<a id="zh-05"></a>

### 05　逐步计算

[English](#en-05) · [本页目录](#zh) · [动手计算](02-动手计算.md) · [整体平移](#zh-12)

**加权算术平均数 · Weighted arithmetic mean**　各数值乘权重求和再除以总权重。　[术语表](#zh-terms)

![加权算术平均数示意图，各数值乘权重求和再除以总权重](figures/10-05.png)

**适合**　求合并均分。

**初阶**

```text
学习加权平均。甲组2人均分90，乙组8人均分70，求十人均分。
求合并均分。
```

**中阶**

```text
学习加权平均。甲组2人均分90，乙组8人均分70，求十人均分。
求合并均分。每一步带上人数、总分和单位。
```

**高阶**

```text
学习加权平均。甲组2人均分90，乙组8人均分70，求十人均分。
求合并均分。每一步带上人数、总分和单位。
用总分法复算，再给一道只改人数的题。
让学生先估答案更接近哪组，若算成80则指出实际给了谁相同权重。
```

**数学教师为什么这样做**　带单位容易发现除错分母。固定分数可以单独观察权重的作用。

> **示例或检查点**　180加560再除10得74。

<a id="zh-06"></a>

### 06　两种平均

[English](#en-06) · [本页目录](#zh) · [概念对比](03-概念对比.md) · [同值反例](#zh-13)

**等权平均 · Unweighted mean**　每个参加平均的单位权重相同。　[术语表](#zh-terms)

![等权平均示意图，每个参加平均的单位权重相同](figures/10-06.png)

**适合**　比较74与80。

**初阶**

```text
学习加权平均。甲组2人均分90，乙组8人均分70，求十人均分。
比较74与80。
```

**中阶**

```text
学习加权平均。甲组2人均分90，乙组8人均分70，求十人均分。
比较74与80。说明随机选一组和随机选一人的区别。
```

**高阶**

```text
学习加权平均。甲组2人均分90，乙组8人均分70，求十人均分。
比较74与80。说明随机选一组和随机选一人的区别。
用总分法复算，再给一道只改人数的题。
让学生先估答案更接近哪组，若算成80则指出实际给了谁相同权重。
```

**数学教师为什么这样做**　平均对象决定权重。固定分数可以单独观察权重的作用。

> **示例或检查点**　80对应两组等权。

<a id="zh-07"></a>

### 07　极端测试

[English](#en-07) · [本页目录](#zh) · [极端值](04-极端值.md) · [连续替换](#zh-14)

**敏感性分析 · Sensitivity analysis**　改变一个输入看结果会变化多少。　[术语表](#zh-terms)

![敏感性分析示意图，改变一个输入看结果会变化多少](figures/10-07.png)

**适合**　把乙组改为98人。

**初阶**

```text
学习加权平均。甲组2人均分90，乙组8人均分70，求十人均分。
把乙组改为98人。
```

**中阶**

```text
学习加权平均。甲组2人均分90，乙组8人均分70，求十人均分。
把乙组改为98人。先判断靠近哪组，再算精确值。
```

**高阶**

```text
学习加权平均。甲组2人均分90，乙组8人均分70，求十人均分。
把乙组改为98人。先判断靠近哪组，再算精确值。
用总分法复算，再给一道只改人数的题。
让学生先估答案更接近哪组，若算成80则指出实际给了谁相同权重。
```

**数学教师为什么这样做**　大组主导可用作方向检查。固定分数可以单独观察权重的作用。

> **示例或检查点**　合并得70.4。

<a id="zh-08"></a>

### 08　零人数

[English](#en-08) · [本页目录](#zh) · [边界情况](05-边界情况.md) · [两个观测](#zh-15)

**空集 · Empty set**　没有任何成员的集合，通常不定义其算术平均数。　[术语表](#zh-terms)

![空集示意图，没有任何成员的集合，通常不定义其算术平均数](figures/10-08.png)

**适合**　讨论乙组没有人时怎么办。

**初阶**

```text
学习加权平均。甲组2人均分90，乙组8人均分70，求十人均分。
讨论乙组没有人时怎么办。
```

**中阶**

```text
学习加权平均。甲组2人均分90，乙组8人均分70，求十人均分。
讨论乙组没有人时怎么办。区分空组均分未定义和总分贡献为零。
```

**高阶**

```text
学习加权平均。甲组2人均分90，乙组8人均分70，求十人均分。
讨论乙组没有人时怎么办。区分空组均分未定义和总分贡献为零。
用总分法复算，再给一道只改人数的题。
让学生先估答案更接近哪组，若算成80则指出实际给了谁相同权重。
```

**数学教师为什么这样做**　把空组当零分会拉低结果。固定分数可以单独观察权重的作用。

> **示例或检查点**　只剩甲组，均分90。

<a id="zh-09"></a>

### 09　错误诊断

[English](#en-09) · [本页目录](#zh) · [选择指标](06-选择指标.md) · [超时人数](#zh-16)

**范围检验 · Range check**　用合法上下界排除不可能的结果。　[术语表](#zh-terms)

![范围检验示意图，用合法上下界排除不可能的结果](figures/10-09.png)

**适合**　找出把160除10的错误。

**初阶**

```text
学习加权平均。甲组2人均分90，乙组8人均分70，求十人均分。
找出把160除10的错误。
```

**中阶**

```text
学习加权平均。甲组2人均分90，乙组8人均分70，求十人均分。
找出把160除10的错误。让学生指出遗漏的乘法并用范围检查。
```

**高阶**

```text
学习加权平均。甲组2人均分90，乙组8人均分70，求十人均分。
找出把160除10的错误。让学生指出遗漏的乘法并用范围检查。
用总分法复算，再给一道只改人数的题。
让学生先估答案更接近哪组，若算成80则指出实际给了谁相同权重。
```

**数学教师为什么这样做**　正权平均应在两组均值之间。固定分数可以单独观察权重的作用。

> **示例或检查点**　16小于70，必有错。

<a id="zh-10"></a>

### 10　迁移练习

[English](#en-10) · [本页目录](#zh) · [迁移检验](07-迁移检验.md) · [六笔订单](#zh-17)

**知识迁移 · Transfer of learning**　把已学规则用到不同题材的问题中。　[术语表](#zh-terms)

![知识迁移示意图，把已学规则用到不同题材的问题中](figures/10-10.png)

**适合**　换成两批包裹的均重题。

**初阶**

```text
学习加权平均。甲组2人均分90，乙组8人均分70，求十人均分。
换成两批包裹的均重题。
```

**中阶**

```text
学习加权平均。甲组2人均分90，乙组8人均分70，求十人均分。
换成两批包裹的均重题。造两组不同件数的例子，先出题再折叠答案。
```

**高阶**

```text
学习加权平均。甲组2人均分90，乙组8人均分70，求十人均分。
换成两批包裹的均重题。造两组不同件数的例子，先出题再折叠答案。
用总分法复算，再给一道只改人数的题。
让学生先估答案更接近哪组，若算成80则指出实际给了谁相同权重。
```

**数学教师为什么这样做**　换领域能检查是否只记算式。固定分数可以单独观察权重的作用。

> **示例或检查点**　2件均重5和8件均重2得2.6。

## 换条件再试

沿用专题课情境。每题给出原例和一项变化，新条件优先。想先自己试一遍，可以写完再展开参考答案。

<a id="zh-11"></a>

### 11　打乱顺序

[English](#en-11) · [本页目录](#zh) · [白话定义](01-白话定义.md) · [直觉模型](#zh-04)

**置换不变性 · Permutation invariance**　重排同一批数据不会改变指定统计量。　[术语表](#zh-terms)

![置换不变性示意图，重排同一批数据不会改变指定统计量](figures/10-11.png)

**变化**　让等 28 分钟的人最先到，结论变吗？

**初阶**

```text
原任务　五位顾客依次等了 2、3、3、4、28 分钟。我要理解中位数和平均数。
参考片段　按时长排序后第三张是 3 分钟，与它属于哪位客人无关。
按以下新条件处理　让等 28 分钟的人最先到，结论变吗？
```

**中阶**

```text
原任务　五位顾客依次等了 2、3、3、4、28 分钟。我要理解中位数和平均数。
参考片段　按时长排序后第三张是 3 分钟，与它属于哪位客人无关。
按以下新条件处理　让等 28 分钟的人最先到，结论变吗？
列原始顺序与排序位置，对两种统计量分别复核。
```

**高阶**

```text
原任务　五位顾客依次等了 2、3、3、4、28 分钟。我要理解中位数和平均数。
参考片段　按时长排序后第三张是 3 分钟，与它属于哪位客人无关。
按以下新条件处理　让等 28 分钟的人最先到，结论变吗？
列原始顺序与排序位置，对两种统计量分别复核。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
用一个反例挑战最常见的误解，再给带答案的自测题。
```

**数学教师的判断依据**　同一组时长换了到达次序，求和与按大小排序的结果都不变。让学生亲手重排能暴露把顺序当排名的错误。

<details>
<summary>展开看调整方法与参考答案</summary>

按时长重新排序，仍是 2、3、3、4、28，第三项还是 3 分钟。到店顺序不参与计算。

</details>

<a id="zh-12"></a>

### 12　整体平移

[English](#en-12) · [本页目录](#zh) · [动手计算](02-动手计算.md) · [逐步计算](#zh-05)

**平移等变性 · Translation equivariance**　每个数加同一常数，均值也加该常数。　[术语表](#zh-terms)

![平移等变性示意图，每个数加同一常数，均值也加该常数](figures/10-12.png)

**变化**　把所有人的时间都加一分钟，平均数怎么动？

**初阶**

```text
原任务　五位顾客依次等了 2、3、3、4、28 分钟。我要理解中位数和平均数。
参考片段　共 40 分钟，均分给 5 人是 8 分钟，5 × 8 又得到 40。
按以下新条件处理　把所有人的时间都加一分钟，平均数怎么动？
```

**中阶**

```text
原任务　五位顾客依次等了 2、3、3、4、28 分钟。我要理解中位数和平均数。
参考片段　共 40 分钟，均分给 5 人是 8 分钟，5 × 8 又得到 40。
按以下新条件处理　把所有人的时间都加一分钟，平均数怎么动？
用逐个加一和总和变化两种方法交叉验算。
```

**高阶**

```text
原任务　五位顾客依次等了 2、3、3、4、28 分钟。我要理解中位数和平均数。
参考片段　共 40 分钟，均分给 5 人是 8 分钟，5 × 8 又得到 40。
按以下新条件处理　把所有人的时间都加一分钟，平均数怎么动？
用逐个加一和总和变化两种方法交叉验算。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
用一个反例挑战最常见的误解，再给带答案的自测题。
```

**数学教师的判断依据**　每人多等一分钟，变化要先累加到总时长，再除回相同人数。检查总量能发现只加了一次的错误。

<details>
<summary>展开看调整方法与参考答案</summary>

总共增加 5 分钟，分给 5 人，每人的平均数增加 1 分钟，从 8 到 9。

</details>

<a id="zh-13"></a>

### 13　同值反例

[English](#en-13) · [本页目录](#zh) · [概念对比](03-概念对比.md) · [两种平均](#zh-06)

**反例法 · Disproof by counterexample**　用一个不符合断言的例子推翻普遍判断。　[术语表](#zh-terms)

![反例法示意图，用一个不符合断言的例子推翻普遍判断](figures/10-13.png)

**变化**　如果每个人都等 3 分钟，两个结果相同意味着定义相同吗？

**初阶**

```text
原任务　五位顾客依次等了 2、3、3、4、28 分钟。我要理解中位数和平均数。
参考片段　平均数 8 分钟，但其中 4 人只等了 4 分钟或更少。
按以下新条件处理　如果每个人都等 3 分钟，两个结果相同意味着定义相同吗？
```

**中阶**

```text
原任务　五位顾客依次等了 2、3、3、4、28 分钟。我要理解中位数和平均数。
参考片段　平均数 8 分钟，但其中 4 人只等了 4 分钟或更少。
按以下新条件处理　如果每个人都等 3 分钟，两个结果相同意味着定义相同吗？
再构造一组结果不同的数据，说明一次相等能证明什么？
```

**高阶**

```text
原任务　五位顾客依次等了 2、3、3、4、28 分钟。我要理解中位数和平均数。
参考片段　平均数 8 分钟，但其中 4 人只等了 4 分钟或更少。
按以下新条件处理　如果每个人都等 3 分钟，两个结果相同意味着定义相同吗？
再构造一组结果不同的数据，说明一次相等能证明什么？
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
用一个反例挑战最常见的误解，再给带答案的自测题。
```

**数学教师的判断依据**　要说明两种算法不同，只需一个结果分离的反例。全相等的数据恰好遮住了这种差别。

<details>
<summary>展开看调整方法与参考答案</summary>

定义不同。所有数相等时两个结果恰好一致，换回带极端值的数据就能看出差别。

</details>

<a id="zh-14"></a>

### 14　连续替换

[English](#en-14) · [本页目录](#zh) · [极端值](04-极端值.md) · [极端测试](#zh-07)

**顺序统计量 · Order statistic**　数据从小到大排列后指定位置的值。　[术语表](#zh-terms)

![顺序统计量示意图，数据从小到大排列后指定位置的值](figures/10-14.png)

**变化**　把 28 改成 1，再把其中一个 3 改成 9。分别排序，观察中位数。

**初阶**

```text
原任务　五位顾客依次等了 2、3、3、4、28 分钟。我要理解中位数和平均数。
参考片段　原始数据是 2、3、3、4、28。每次修改都以上一次结果为起点。
按以下新条件处理　把 28 改成 1，再把其中一个 3 改成 9。分别排序，观察中位数。
```

**中阶**

```text
原任务　五位顾客依次等了 2、3、3、4、28 分钟。我要理解中位数和平均数。
参考片段　原始数据是 2、3、3、4、28。每次修改都以上一次结果为起点。
按以下新条件处理　把 28 改成 1，再把其中一个 3 改成 9。分别排序，观察中位数。
每次只替换一个数并重排，标出第三个数是谁。
```

**高阶**

```text
原任务　五位顾客依次等了 2、3、3、4、28 分钟。我要理解中位数和平均数。
参考片段　原始数据是 2、3、3、4、28。每次修改都以上一次结果为起点。
按以下新条件处理　把 28 改成 1，再把其中一个 3 改成 9。分别排序，观察中位数。
每次只替换一个数并重排，标出第三个数是谁。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
用一个反例挑战最常见的误解，再给带答案的自测题。
```

**数学教师的判断依据**　替换大数会显著改变总和，却未必改变排在正中的值。每次重排才能看出重复的3怎样占住中间位置。

<details>
<summary>展开看调整方法与参考答案</summary>

28 换成 1 后排序为 1、2、3、3、4，中位数仍是 3。再把一个 3 换成 9，排序为 1、2、3、4、9，中位数仍是 3。要看变化，可另试 1、2、3、4、5 中把 5 换成 0。

</details>

<a id="zh-15"></a>

### 15　两个观测

[English](#en-15) · [本页目录](#zh) · [边界情况](05-边界情况.md) · [零人数](#zh-08)

**偶数样本中位数 · Even-sample median**　通常取排序后中央两个数的平均。　[术语表](#zh-terms)

![偶数样本中位数示意图，通常取排序后中央两个数的平均](figures/10-15.png)

**变化**　只保留 2 和 28，两种算法各得到什么？

**初阶**

```text
原任务　五位顾客依次等了 2、3、3、4、28 分钟。我要理解中位数和平均数。
参考片段　原来五个数的中位数是3，平均数是8。
按以下新条件处理　只保留 2 和 28，两种算法各得到什么？
```

**中阶**

```text
原任务　五位顾客依次等了 2、3、3、4、28 分钟。我要理解中位数和平均数。
参考片段　原来五个数的中位数是3，平均数是8。
按以下新条件处理　只保留 2 和 28，两种算法各得到什么？
分别写中间两项与全体两项的算法，指出重合的原因。
```

**高阶**

```text
原任务　五位顾客依次等了 2、3、3、4、28 分钟。我要理解中位数和平均数。
参考片段　原来五个数的中位数是3，平均数是8。
按以下新条件处理　只保留 2 和 28，两种算法各得到什么？
分别写中间两项与全体两项的算法，指出重合的原因。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
用一个反例挑战最常见的误解，再给带答案的自测题。
```

**数学教师的判断依据**　两项数据时，中间两项刚好覆盖整个样本。增加第三个数再比较，可以判断学生是否过度推广。

<details>
<summary>展开看调整方法与参考答案</summary>

平均数和中位数都为 15 分钟。样本只有两个时，这两个计算恰好相同。

</details>

<a id="zh-16"></a>

### 16　超时人数

[English](#en-16) · [本页目录](#zh) · [选择指标](06-选择指标.md) · [错误诊断](#zh-09)

**超阈值计数 · Exceedance count**　统计严格超过给定界限的观测数量。　[术语表](#zh-terms)

![超阈值计数示意图，统计严格超过给定界限的观测数量](figures/10-16.png)

**变化**　目标改为检查是否有人超过十分钟，直接统计什么？

**初阶**

```text
原任务　五位顾客依次等了 2、3、3、4、28 分钟。我要理解中位数和平均数。
参考片段　中位数 3 分钟，同时注明最长 28 分钟，样本只有 5 人。
按以下新条件处理　目标改为检查是否有人超过十分钟，直接统计什么？
```

**中阶**

```text
原任务　五位顾客依次等了 2、3、3、4、28 分钟。我要理解中位数和平均数。
参考片段　中位数 3 分钟，同时注明最长 28 分钟，样本只有 5 人。
按以下新条件处理　目标改为检查是否有人超过十分钟，直接统计什么？
列大于十与至少十的边界区别，加一个恰好十的测试值。
```

**高阶**

```text
原任务　五位顾客依次等了 2、3、3、4、28 分钟。我要理解中位数和平均数。
参考片段　中位数 3 分钟，同时注明最长 28 分钟，样本只有 5 人。
按以下新条件处理　目标改为检查是否有人超过十分钟，直接统计什么？
列大于十与至少十的边界区别，加一个恰好十的测试值。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
用一个反例挑战最常见的误解，再给带答案的自测题。
```

**数学教师的判断依据**　询问超时针对每一次等待。均值相同的两组可能有不同超时人数，还要分清是否包含十分钟。

<details>
<summary>展开看调整方法与参考答案</summary>

直接数等待超过十分钟的人。原样本中有一位，占 1/5，还可以列出最长等待 28 分钟。

</details>

<a id="zh-17"></a>

### 17　六笔订单

[English](#en-17) · [本页目录](#zh) · [迁移检验](07-迁移检验.md) · [迁移练习](#zh-10)

**中间秩次 · Central ranks**　偶数个数排序后中间的两个位置。　[术语表](#zh-terms)

![中间秩次示意图，偶数个数排序后中间的两个位置](figures/10-17.png)

**变化**　出一道六笔订单的题，观察哪一步需要新增操作。

**初阶**

```text
原任务　五位顾客依次等了 2、3、3、4、28 分钟。我要理解中位数和平均数。
参考片段　遇到 9、2、7、1、6，若直接选 7，先提示“纸条摆对了吗”。
按以下新条件处理　出一道六笔订单的题，观察哪一步需要新增操作。
```

**中阶**

```text
原任务　五位顾客依次等了 2、3、3、4、28 分钟。我要理解中位数和平均数。
参考片段　遇到 9、2、7、1、6，若直接选 7，先提示“纸条摆对了吗”。
按以下新条件处理　出一道六笔订单的题，观察哪一步需要新增操作。
给乱序数据、排序步骤和偶数样本中间位置，再附答案。
```

**高阶**

```text
原任务　五位顾客依次等了 2、3、3、4、28 分钟。我要理解中位数和平均数。
参考片段　遇到 9、2、7、1、6，若直接选 7，先提示“纸条摆对了吗”。
按以下新条件处理　出一道六笔订单的题，观察哪一步需要新增操作。
给乱序数据、排序步骤和偶数样本中间位置，再附答案。
以新条件为准，列出一项沿用的判断和一项需要重查的判断，分别说明依据。
用一个反例挑战最常见的误解，再给带答案的自测题。
```

**数学教师的判断依据**　从五项改为六项后，没有唯一的中间位置。先让学生圈出两个位置，再算它们的平均值。

<details>
<summary>展开看调整方法与参考答案</summary>

例如 9、2、7、1、6、4，排序后中间两项是 4 和 6，要多做一步取平均，结果为 5。

</details>

## 交付前检查

> **读懂增长率**　社团人数从40到50再回40。

<a id="zh-18"></a>

### 18　正向变化

[English](#en-18) · [本页目录](#zh) · [反向变化](#zh-19)

**增长率 · Growth rate**　增加量除以非零基期值。　[术语表](#zh-terms)

![增长率示意图，增加量除以非零基期值](figures/10-18.png)

**适合**　解释增加多少。

**初阶**

```text
读懂增长率。社团人数从40到50再回40。
解释增加多少。
```

**中阶**

```text
读懂增长率。社团人数从40到50再回40。
解释增加多少。分开写人数差与相对增幅。
```

**高阶**

```text
读懂增长率。社团人数从40到50再回40。
解释增加多少。分开写人数差与相对增幅。
每个比例附基期和方向。
若有人把两段百分比相加，回到人数说明误差从哪一步产生。
```

**数学教师为什么这样做**　增量与百分比单位不同。反向变化会更换参照量。

> **示例或检查点**　多10人，增长25%。

<a id="zh-19"></a>

### 19　反向变化

[English](#en-19) · [本页目录](#zh) · [全程核对](#zh-20)

**降幅 · Percentage decrease**　减少量占原正数值的百分比。　[术语表](#zh-terms)

![降幅示意图，减少量占原正数值的百分比](figures/10-19.png)

**适合**　算回落幅度。

**初阶**

```text
读懂增长率。社团人数从40到50再回40。
算回落幅度。
```

**中阶**

```text
读懂增长率。社团人数从40到50再回40。
算回落幅度。用50作分母并解释不能用40。
```

**高阶**

```text
读懂增长率。社团人数从40到50再回40。
算回落幅度。用50作分母并解释不能用40。
每个比例附基期和方向。
若有人把两段百分比相加，回到人数说明误差从哪一步产生。
```

**数学教师为什么这样做**　降幅从较大的起点算。反向变化会更换参照量。

> **示例或检查点**　减少20%。

<a id="zh-20"></a>

### 20　全程核对

[English](#en-20) · [本页目录](#zh) · [正向变化](#zh-18)

**累计变化率 · Cumulative change**　各期变化倍率相乘后减一。　[术语表](#zh-terms)

![累计变化率示意图，各期变化倍率相乘后减一](figures/10-20.png)

**适合**　解释为何回到原点。

**初阶**

```text
读懂增长率。社团人数从40到50再回40。
解释为何回到原点。
```

**中阶**

```text
读懂增长率。社团人数从40到50再回40。
解释为何回到原点。用两个倍率相乘核对，指出不能相加。
```

**高阶**

```text
读懂增长率。社团人数从40到50再回40。
解释为何回到原点。用两个倍率相乘核对，指出不能相加。
每个比例附基期和方向。
若有人把两段百分比相加，回到人数说明误差从哪一步产生。
```

**数学教师为什么这样做**　每段增减作用在上段结果上。反向变化会更换参照量。

> **示例或检查点**　1.25乘0.8等于1。

## 扩展术语分级练习

<a id="zh-x01"></a>

### 扩展 01　算术平均数 · Arithmetic mean

[English](#en-x01) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　全部数值的和除以非零个数。

![算术平均数示意图，全部数值的和除以非零个数](figures/10-21.png)

**初阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。算平均等待时间。
```

**中阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。算平均等待时间。先合计再平分，
说明每次权重。
```

**高阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。算平均等待时间。先合计再平分，
说明每次权重。给出算式、单位和验算，再把8换成18说明结果是否改变。
以「算术平均数」为重点，解释一处判断及其依据。
```

**数学教师为什么这样做**　等权时每次多等一分钟都按相同比例影响均值。

<a id="zh-x02"></a>

### 扩展 02　总和 · Sum

[English](#en-x02) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　把全部观察值相加的结果。

![总和示意图，把全部观察值相加的结果](figures/10-22.png)

**初阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。算累计时长。
```

**中阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。算累计时长。按次数逐项加，
保留两个3。
```

**高阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。算累计时长。按次数逐项加，
保留两个3。给出算式、单位和验算，再把8换成18说明结果是否改变。
以「总和」为重点，解释一处判断及其依据。
```

**数学教师为什么这样做**　相同观测值可能来自不同事件。

<a id="zh-x03"></a>

### 扩展 03　中位数 · Median

[English](#en-x03) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　排序后的中间值，偶数项通常取中间两项均值。

![中位数示意图，排序后的中间值，偶数项通常取中间两项均值](figures/10-23.png)

**初阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。找排在中间的时间。
```

**中阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。找排在中间的时间。
排序并圈出第三个数，与平均数对比。
```

**高阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。找排在中间的时间。
排序并圈出第三个数，与平均数对比。给出算式、单位和验算，
再把8换成18说明结果是否改变。以「中位数」为重点，解释一处判断及其依据。
```

**数学教师为什么这样做**　极端时长变化时中间位置可能保持稳定。

<a id="zh-x04"></a>

### 扩展 04　离群值 · Outlier

[English](#en-x04) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　与大多数观测相距很远的值。

![离群值示意图，与大多数观测相距很远的值](figures/10-24.png)

**初阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。找值得复查的一次。
```

**中阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。找值得复查的一次。
用含中央值的上下半组中位数求四分位数，再用1.5倍四分位距围栏筛查。
```

**高阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。找值得复查的一次。
用含中央值的上下半组中位数求四分位数，再用1.5倍四分位距围栏筛查。
给出算式、单位和验算，再把8换成18说明结果是否改变。以「离群值」为重点，
解释一处判断及其依据。
```

**数学教师为什么这样做**　围栏只提示复查，排队确实可能很久。

<a id="zh-x05"></a>

### 扩展 05　样本量 · Sample size

[English](#en-x05) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　进入分析的观察个数。

![样本量示意图，进入分析的观察个数](figures/10-25.png)

**初阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。数有几次观察。
```

**中阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。数有几次观察。
解释重复值为何各计一次，别推断人数。
```

**高阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。数有几次观察。
解释重复值为何各计一次，别推断人数。给出算式、单位和验算，
再把8换成18说明结果是否改变。以「样本量」为重点，解释一处判断及其依据。
```

**数学教师为什么这样做**　记录条数不能说明不同人的数量。

<a id="zh-x06"></a>

### 扩展 06　分位数 · Quantile

[English](#en-x06) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　对应指定累计比例的数据位置或取值。

![分位数示意图，对应指定累计比例的数据位置或取值](figures/10-26.png)

**初阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。解释第三四分位数。
```

**中阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。解释第三四分位数。
采用含中位数的上半组三项，找其中位数。
```

**高阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。解释第三四分位数。
采用含中位数的上半组三项，找其中位数。给出算式、单位和验算，
再把8换成18说明结果是否改变。以「分位数」为重点，解释一处判断及其依据。
```

**数学教师为什么这样做**　小样本不同算法会给出不同分位数。

<a id="zh-x07"></a>

### 扩展 07　众数 · Mode

[English](#en-x07) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　出现频次最高的值，可能不止一个。

![众数示意图，出现频次最高的值，可能不止一个](figures/10-27.png)

**初阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。找最常见的时长。
```

**中阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。找最常见的时长。逐值列频数，
区分最常见和占多数。
```

**高阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。找最常见的时长。逐值列频数，
区分最常见和占多数。给出算式、单位和验算，再把8换成18说明结果是否改变。
以「众数」为重点，解释一处判断及其依据。
```

**数学教师为什么这样做**　出现最多也可能不到一半。

<a id="zh-x08"></a>

### 扩展 08　极差 · Range

[English](#en-x08) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　最大值与最小值的差。

![极差示意图，最大值与最小值的差](figures/10-28.png)

**初阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。计算跨度。
```

**中阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。计算跨度。
只标出决定结果的两个端点。
```

**高阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。计算跨度。
只标出决定结果的两个端点。给出算式、单位和验算，
再把8换成18说明结果是否改变。以「极差」为重点，解释一处判断及其依据。
```

**数学教师为什么这样做**　只看两端会忽略中间的集中程度。

<a id="zh-x09"></a>

### 扩展 09　四分位距 · Interquartile range

[English](#en-x09) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　上四分位数减下四分位数。

![四分位距示意图，上四分位数减下四分位数](figures/10-29.png)

**初阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。算中间一半的跨度。
```

**中阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。算中间一半的跨度。
上下半组都含中间项，用上半组中位数减下半组中位数。
```

**高阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。算中间一半的跨度。
上下半组都含中间项，用上半组中位数减下半组中位数。给出算式、单位和验算，
再把8换成18说明结果是否改变。以「四分位距」为重点，解释一处判断及其依据。
```

**数学教师为什么这样做**　中段跨度受极端数值的直接影响较小。

<a id="zh-x10"></a>

### 扩展 10　总体方差 · Population variance

[English](#en-x10) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　所有值与总体均值的偏差平方的平均数。

![总体方差示意图，所有值与总体均值的偏差平方的平均数](figures/10-30.png)

**初阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。把五次看作完整总体算方差。
```

**中阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。把五次看作完整总体算方差。
列各偏差平方再除以五，写平方分钟。
```

**高阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。把五次看作完整总体算方差。
列各偏差平方再除以五，写平方分钟。给出算式、单位和验算，
再把8换成18说明结果是否改变。以「总体方差」为重点，解释一处判断及其依据。
```

**数学教师为什么这样做**　平方可避免正负偏差抵消，但改变单位。

<a id="zh-x11"></a>

### 扩展 11　经验累积分布 · Empirical cumulative distribution

[English](#en-x11) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　每个门槛下不超过该值的观察占比。

![经验累积分布示意图，每个门槛下不超过该值的观察占比](figures/10-31.png)

**初阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。算不超过三分钟的比例。
```

**中阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。算不超过三分钟的比例。
按不同等待时长列出阶梯表，包含等号。
```

**高阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。算不超过三分钟的比例。
按不同等待时长列出阶梯表，包含等号。给出算式、单位和验算，
再把8换成18说明结果是否改变。以「经验累积分布」为重点，
解释一处判断及其依据。
```

**数学教师为什么这样做**　同值记录会让阶梯一次上升多格。

<a id="zh-x12"></a>

### 扩展 12　截尾均值 · Trimmed mean

[English](#en-x12) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　两端各去掉约定比例后算的均值。

![截尾均值示意图，两端各去掉约定比例后算的均值](figures/10-32.png)

**初阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。算两端各去一项的均值。
```

**中阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。算两端各去一项的均值。
说明每端去掉20%，另报原始均值。
```

**高阶**

```text
用五次排队时长2、3、3、4、8分钟教新手。算两端各去一项的均值。
说明每端去掉20%，另报原始均值。给出算式、单位和验算，
再把8换成18说明结果是否改变。以「截尾均值」为重点，解释一处判断及其依据。
```

**数学教师为什么这样做**　小样本截尾会丢掉相当多的信息。

[首页](../../README.md) · [分区](../README.md) · [场景总览](../10-概念理解.md)

---

<a id="english"></a>

[简体中文 ↑](#zh) · **English**

[Home](../../README.md#english) · [Category](../README.md#english) · [Task overview](../10-概念理解.md#english)

# Understanding concepts · 67 choices at three levels

> [**Illustrated terms · 35**](field.md#english)　[Definitions and logic](field.md#en-g1) · [Probability](field.md#en-g2) · [Models and representations](field.md#en-g3)

> [Glossary](#en-terms) · [12 additional terms](#en-more) · [Jump to prompts](#en-01) · [All terms](../../TERMS.md#en-t10)

**Pick a task and copy any level.** Start with a simple request, specify the deliverable, or add a professional check. Each entry explains the choice. Replace the practice scenarios and numbers with your own facts.

**Start with your goal**　[Plain language](#en-01) · [Distinguish](#en-02) · [Apply](#en-03)

**Work through one case**　[Intuition](#en-04) · [Arithmetic](#en-05) · [Two averages](#en-06) · [Stress test](#en-07) · [Empty group](#en-08) · [Error diagnosis](#en-09) · [Transfer](#en-10)

**Change a constraint**　[Reordered data](#en-11) · [Equal shift](#en-12) · [Equal values](#en-13) · [Successive edits](#en-14) · [Two observations](#en-15) · [Threshold count](#en-16) · [Six orders](#en-17)

**Check before delivery**　[Forward rate](#en-18) · [Reverse rate](#en-19) · [Round trip](#en-20)

![Where squares belong](guide.svg)

Squares occupy the overlap between rectangles and rhombi. The outer examples meet just one condition each.　[Intersection](field.md#en-p12)

<a id="en-terms"></a>

## Terminology at a glance

Select a term for its exercise. The last column shows one application of the concept.

| Term | 中文 | Plain meaning | Exercise |
| --- | --- | --- | --- |
| [Successive discounts](#en-01) | 连续折扣 | Each discount applies to the previous price. | Plain language |
| [Equivalent discount](#en-02) | 等效折扣 | A single discount yielding the same final price. | Distinguish |
| [Shortfall](#en-03) | 差额 | Amount by which cost exceeds available funds. | Apply |
| [Equal sharing model](#en-04) | 均分模型 | Represent a mean by sharing the total equally. | Intuition |
| [Weighted arithmetic mean](#en-05) | 加权算术平均数 | Divide the sum of weighted values by total weight. | Arithmetic |
| [Unweighted mean](#en-06) | 等权平均 | Give each unit in the calculation equal weight. | Two averages |
| [Sensitivity analysis](#en-07) | 敏感性分析 | Vary one input to measure changes in output. | Stress test |
| [Empty set](#en-08) | 空集 | A set with no members has no ordinary arithmetic mean. | Empty group |
| [Range check](#en-09) | 范围检验 | Reject results outside permissible bounds. | Error diagnosis |
| [Transfer of learning](#en-10) | 知识迁移 | Apply a learned rule in a new context. | Transfer |
| [Permutation invariance](#en-11) | 置换不变性 | Reordering observations leaves the statistic unchanged. | Reordered data |
| [Translation equivariance](#en-12) | 平移等变性 | Adding a constant to all values shifts the mean equally. | Equal shift |
| [Disproof by counterexample](#en-13) | 反例法 | A single exception disproves a universal claim. | Equal values |
| [Order statistic](#en-14) | 顺序统计量 | Value at a given rank after sorting. | Successive edits |
| [Even-sample median](#en-15) | 偶数样本中位数 | Conventionally the average of the middle pair. | Two observations |
| [Exceedance count](#en-16) | 超阈值计数 | Count observations strictly above a specified bound. | Threshold count |
| [Central ranks](#en-17) | 中间秩次 | The two central positions in an even-sized ordered sample. | Six orders |
| [Growth rate](#en-18) | 增长率 | Increase divided by a nonzero starting value. | Forward rate |
| [Percentage decrease](#en-19) | 降幅 | Reduction as a fraction of a positive starting value. | Reverse rate |
| [Cumulative change](#en-20) | 累计变化率 | Multiply successive growth factors and subtract one. | Round trip |

<a id="en-more"></a>

**12 additional terms**　Select a term in the first column for bilingual definitions, three standalone prompts and professional reasoning.

| Additional term | 中文 | Plain meaning | Further reading |
| --- | --- | --- | --- |
| [Arithmetic mean](#en-x01) | 算术平均数 | Sum divided by a positive count. | [Plain definitions](01-白话定义.md#english) |
| [Sum](#en-x02) | 总和 | Result of adding all observations. | [Calculating the mean](02-动手计算.md#english) |
| [Median](#en-x03) | 中位数 | Center of ordered data, averaging the middle pair for even counts. | [Choosing words carefully](03-概念对比.md#english) |
| [Outlier](#en-x04) | 离群值 | An observation unusually far from most others. | [Extreme values](04-极端值.md#english) |
| [Sample size](#en-x05) | 样本量 | Number of observations analyzed. | [Even samples](05-边界情况.md#english) |
| [Quantile](#en-x06) | 分位数 | Value corresponding to a specified cumulative proportion. | [Picking a measure](06-选择指标.md#english) |
| [Mode](#en-x07) | 众数 | A most frequent value, possibly tied. | [Transfer test](07-迁移检验.md#english) |
| [Range](#en-x08) | 极差 | Maximum minus minimum. | [Worked example](#en-x08) |
| [Interquartile range](#en-x09) | 四分位距 | Upper quartile minus lower quartile. | [Worked example](#en-x09) |
| [Population variance](#en-x10) | 总体方差 | Mean squared deviation from the population mean. | [Worked example](#en-x10) |
| [Empirical cumulative distribution](#en-x11) | 经验累积分布 | Observed share at or below each threshold. | [Worked example](#en-x11) |
| [Trimmed mean](#en-x12) | 截尾均值 | Mean after trimming a specified share from each end. | [Worked example](#en-x12) |

Further reading · [NIST · Outlier fences](https://www.itl.nist.gov/div898/handbook/prc/section1/prc16.htm)

[Contents](#english) · [Chinese glossary](#zh-terms) · [All terms](../../TERMS.md#en-t10)

## One edit that matters

| Weak draft | Revision | Why it helps |
| --- | --- | --- |
| People usually wait eight minutes. | Five waited eight minutes on average. Median three, longest 28. | Typical position and total delay answer different questions. |

## Find a practice case by lesson

| Lesson | Applied example | New constraint |
| --- | --- | --- |
| [Plain definitions](01-白话定义.md#english) | [Intuition](#en-04) | [Reordered data](#en-11) |
| [Calculating the mean](02-动手计算.md#english) | [Arithmetic](#en-05) | [Equal shift](#en-12) |
| [Choosing words carefully](03-概念对比.md#english) | [Two averages](#en-06) | [Equal values](#en-13) |
| [Extreme values](04-极端值.md#english) | [Stress test](#en-07) | [Successive edits](#en-14) |
| [Even samples](05-边界情况.md#english) | [Empty group](#en-08) | [Two observations](#en-15) |
| [Picking a measure](06-选择指标.md#english) | [Error diagnosis](#en-09) | [Threshold count](#en-16) |
| [Transfer test](07-迁移检验.md#english) | [Transfer](#en-10) | [Six orders](#en-17) |

## Start with your goal

> **Understanding discounts**　An item costs 100 before successive discounts of 20 and 10 percent.

<a id="en-01"></a>

### 01　Plain language

[简体中文](#zh-01) · [Contents](#english) · [Distinguish](#en-02)

**Successive discounts · 连续折扣**　Each discount applies to the previous price.　[Glossary](#en-terms)

![Successive discounts — Each discount applies to the previous price](figures/10-01.png)

**Use for**　Explain with a receipt.

**Beginner**

```text
Understanding discounts. An item costs 100 before successive discounts of 20 and
10 percent.
Explain with a receipt.
```

**Intermediate**

```text
Understanding discounts. An item costs 100 before successive discounts of 20 and
10 percent.
Explain with a receipt. Show current price, saving and balance at each step.
```

**Advanced**

```text
Understanding discounts. An item costs 100 before successive discounts of 20 and
10 percent.
Explain with a receipt. Show current price, saving and balance at each step.
Label each base and check backward.
Show where a solution adding the two percentage discounts first goes wrong.
```

**Professional reasoning · Math teacher**　Amounts make successive percentages visible. Each reduction uses a different base.

> **Example or check**　Save 20 then eight.

<a id="en-02"></a>

### 02　Distinguish

[简体中文](#zh-02) · [Contents](#english) · [Apply](#en-03)

**Equivalent discount · 等效折扣**　A single discount yielding the same final price.　[Glossary](#en-terms)

![Equivalent discount — A single discount yielding the same final price](figures/10-02.png)

**Use for**　Compare with 30 percent off.

**Beginner**

```text
Understanding discounts. An item costs 100 before successive discounts of 20 and
10 percent.
Compare with 30 percent off.
```

**Intermediate**

```text
Understanding discounts. An item costs 100 before successive discounts of 20 and
10 percent.
Compare with 30 percent off. Show both paths from the same price.
```

**Advanced**

```text
Understanding discounts. An item costs 100 before successive discounts of 20 and
10 percent.
Compare with 30 percent off. Show both paths from the same price.
Label each base and check backward.
Show where a solution adding the two percentage discounts first goes wrong.
```

**Professional reasoning · Math teacher**　Equal starting prices isolate the discount. Each reduction uses a different base.

> **Example or check**　72 costs two more than 70.

<a id="en-03"></a>

### 03　Apply

[简体中文](#zh-03) · [Contents](#english) · [Plain language](#en-01)

**Shortfall · 差额**　Amount by which cost exceeds available funds.　[Glossary](#en-terms)

![Shortfall — Amount by which cost exceeds available funds](figures/10-03.png)

**Use for**　Check a budget of 71.

**Beginner**

```text
Understanding discounts. An item costs 100 before successive discounts of 20 and
10 percent.
Check a budget of 71.
```

**Intermediate**

```text
Understanding discounts. An item costs 100 before successive discounts of 20 and
10 percent.
Check a budget of 71. Estimate first, verify and explain the consequence.
```

**Advanced**

```text
Understanding discounts. An item costs 100 before successive discounts of 20 and
10 percent.
Check a budget of 71. Estimate first, verify and explain the consequence.
Label each base and check backward.
Show where a solution adding the two percentage discounts first goes wrong.
```

**Professional reasoning · Math teacher**　A one-unit difference changes the decision. Each reduction uses a different base.

> **Example or check**　One short after both discounts.

## Work through one case

> **Learning weighted means**　Two students average 90 and eight average 70. Find the ten-person mean.

<a id="en-04"></a>

### 04　Intuition

[简体中文](#zh-04) · [Contents](#english) · [Plain definitions](01-白话定义.md#english) · [Reordered data](#en-11)

**Equal sharing model · 均分模型**　Represent a mean by sharing the total equally.　[Glossary](#en-terms)

![Equal sharing model — Represent a mean by sharing the total equally](figures/10-04.png)

**Use for**　Explain with ten seats.

**Beginner**

```text
Learning weighted means. Two students average 90 and eight average 70. Find the
ten-person mean.
Explain with ten seats.
```

**Intermediate**

```text
Learning weighted means. Two students average 90 and eight average 70. Find the
ten-person mean.
Explain with ten seats. Label each seat with its group mean as an illustration.
```

**Advanced**

```text
Learning weighted means. Two students average 90 and eight average 70. Find the
ten-person mean.
Explain with ten seats. Label each seat with its group mean as an illustration.
Recheck using totals and change only group sizes for practice.
Ask for a directional estimate and identify what an answer of 80 weights equally.
```

**Professional reasoning · Math teacher**　Equalization preserves totals but hides spread. Fixed scores isolate weight effects.

> **Example or check**　These are not individual scores.

<a id="en-05"></a>

### 05　Arithmetic

[简体中文](#zh-05) · [Contents](#english) · [Calculating the mean](02-动手计算.md#english) · [Equal shift](#en-12)

**Weighted arithmetic mean · 加权算术平均数**　Divide the sum of weighted values by total weight.　[Glossary](#en-terms)

![Weighted arithmetic mean — Divide the sum of weighted values by total weight](figures/10-05.png)

**Use for**　Find pooled mean.

**Beginner**

```text
Learning weighted means. Two students average 90 and eight average 70. Find the
ten-person mean.
Find pooled mean.
```

**Intermediate**

```text
Learning weighted means. Two students average 90 and eight average 70. Find the
ten-person mean.
Find pooled mean. Show counts, totals and units.
```

**Advanced**

```text
Learning weighted means. Two students average 90 and eight average 70. Find the
ten-person mean.
Find pooled mean. Show counts, totals and units.
Recheck using totals and change only group sizes for practice.
Ask for a directional estimate and identify what an answer of 80 weights equally.
```

**Professional reasoning · Math teacher**　Units expose wrong divisors. Fixed scores isolate weight effects.

> **Example or check**　180 plus 560 over ten gives 74.

<a id="en-06"></a>

### 06　Two averages

[简体中文](#zh-06) · [Contents](#english) · [Choosing words carefully](03-概念对比.md#english) · [Equal values](#en-13)

**Unweighted mean · 等权平均**　Give each unit in the calculation equal weight.　[Glossary](#en-terms)

![Unweighted mean — Give each unit in the calculation equal weight](figures/10-06.png)

**Use for**　Compare 74 and 80.

**Beginner**

```text
Learning weighted means. Two students average 90 and eight average 70. Find the
ten-person mean.
Compare 74 and 80.
```

**Intermediate**

```text
Learning weighted means. Two students average 90 and eight average 70. Find the
ten-person mean.
Compare 74 and 80. Distinguish selecting a group from a student uniformly.
```

**Advanced**

```text
Learning weighted means. Two students average 90 and eight average 70. Find the
ten-person mean.
Compare 74 and 80. Distinguish selecting a group from a student uniformly.
Recheck using totals and change only group sizes for practice.
Ask for a directional estimate and identify what an answer of 80 weights equally.
```

**Professional reasoning · Math teacher**　The sampling unit determines weights. Fixed scores isolate weight effects.

> **Example or check**　80 gives equal weight to groups.

<a id="en-07"></a>

### 07　Stress test

[简体中文](#zh-07) · [Contents](#english) · [Extreme values](04-极端值.md#english) · [Successive edits](#en-14)

**Sensitivity analysis · 敏感性分析**　Vary one input to measure changes in output.　[Glossary](#en-terms)

![Sensitivity analysis — Vary one input to measure changes in output](figures/10-07.png)

**Use for**　Change the second group to 98.

**Beginner**

```text
Learning weighted means. Two students average 90 and eight average 70. Find the
ten-person mean.
Change the second group to 98.
```

**Intermediate**

```text
Learning weighted means. Two students average 90 and eight average 70. Find the
ten-person mean.
Change the second group to 98. Predict the closer mean and then calculate.
```

**Advanced**

```text
Learning weighted means. Two students average 90 and eight average 70. Find the
ten-person mean.
Change the second group to 98. Predict the closer mean and then calculate.
Recheck using totals and change only group sizes for practice.
Ask for a directional estimate and identify what an answer of 80 weights equally.
```

**Professional reasoning · Math teacher**　Dominant weight checks direction. Fixed scores isolate weight effects.

> **Example or check**　Pooled mean is 70.4.

<a id="en-08"></a>

### 08　Empty group

[简体中文](#zh-08) · [Contents](#english) · [Even samples](05-边界情况.md#english) · [Two observations](#en-15)

**Empty set · 空集**　A set with no members has no ordinary arithmetic mean.　[Glossary](#en-terms)

![Empty set — A set with no members has no ordinary arithmetic mean](figures/10-08.png)

**Use for**　Consider an empty second group.

**Beginner**

```text
Learning weighted means. Two students average 90 and eight average 70. Find the
ten-person mean.
Consider an empty second group.
```

**Intermediate**

```text
Learning weighted means. Two students average 90 and eight average 70. Find the
ten-person mean.
Consider an empty second group. Distinguish undefined group mean from zero
contribution.
```

**Advanced**

```text
Learning weighted means. Two students average 90 and eight average 70. Find the
ten-person mean.
Consider an empty second group. Distinguish undefined group mean from zero
contribution.
Recheck using totals and change only group sizes for practice.
Ask for a directional estimate and identify what an answer of 80 weights equally.
```

**Professional reasoning · Math teacher**　Treating absence as a score biases results. Fixed scores isolate weight effects.

> **Example or check**　Only group A remains, mean 90.

<a id="en-09"></a>

### 09　Error diagnosis

[简体中文](#zh-09) · [Contents](#english) · [Picking a measure](06-选择指标.md#english) · [Threshold count](#en-16)

**Range check · 范围检验**　Reject results outside permissible bounds.　[Glossary](#en-terms)

![Range check — Reject results outside permissible bounds](figures/10-09.png)

**Use for**　Diagnose dividing 160 by ten.

**Beginner**

```text
Learning weighted means. Two students average 90 and eight average 70. Find the
ten-person mean.
Diagnose dividing 160 by ten.
```

**Intermediate**

```text
Learning weighted means. Two students average 90 and eight average 70. Find the
ten-person mean.
Diagnose dividing 160 by ten. Identify missing multiplication and check bounds.
```

**Advanced**

```text
Learning weighted means. Two students average 90 and eight average 70. Find the
ten-person mean.
Diagnose dividing 160 by ten. Identify missing multiplication and check bounds.
Recheck using totals and change only group sizes for practice.
Ask for a directional estimate and identify what an answer of 80 weights equally.
```

**Professional reasoning · Math teacher**　Positive weights bound the mean. Fixed scores isolate weight effects.

> **Example or check**　16 falls below 70.

<a id="en-10"></a>

### 10　Transfer

[简体中文](#zh-10) · [Contents](#english) · [Transfer test](07-迁移检验.md#english) · [Six orders](#en-17)

**Transfer of learning · 知识迁移**　Apply a learned rule in a new context.　[Glossary](#en-terms)

![Transfer of learning — Apply a learned rule in a new context](figures/10-10.png)

**Use for**　Transfer to parcel weights.

**Beginner**

```text
Learning weighted means. Two students average 90 and eight average 70. Find the
ten-person mean.
Transfer to parcel weights.
```

**Intermediate**

```text
Learning weighted means. Two students average 90 and eight average 70. Find the
ten-person mean.
Transfer to parcel weights. Choose unequal batch sizes and separate answer from
question.
```

**Advanced**

```text
Learning weighted means. Two students average 90 and eight average 70. Find the
ten-person mean.
Transfer to parcel weights. Choose unequal batch sizes and separate answer from
question.
Recheck using totals and change only group sizes for practice.
Ask for a directional estimate and identify what an answer of 80 weights equally.
```

**Professional reasoning · Math teacher**　A new domain tests structural understanding. Fixed scores isolate weight effects.

> **Example or check**　Two at five and eight at two average 2.6.

## Change a constraint

Each variation includes the original brief and a new condition. Let the new condition take priority. Try the task before revealing the suggested answer.

<a id="en-11"></a>

### 11　Reordered data

[简体中文](#zh-11) · [Contents](#english) · [Plain definitions](01-白话定义.md#english) · [Intuition](#en-04)

**Permutation invariance · 置换不变性**　Reordering observations leaves the statistic unchanged.　[Glossary](#en-terms)

![Permutation invariance — Reordering observations leaves the statistic unchanged](figures/10-11.png)

**Change**　Move the longest wait to the start of the queue. What changes?

**Beginner**

```text
Original task — Five customers waited 2, 3, 3, 4 and 28 minutes. Teach me the
median and arithmetic mean.
Reference — The third sorted card reads 3 minutes, regardless of who held it.
Apply this change — Move the longest wait to the start of the queue. What changes?
```

**Intermediate**

```text
Original task — Five customers waited 2, 3, 3, 4 and 28 minutes. Teach me the
median and arithmetic mean.
Reference — The third sorted card reads 3 minutes, regardless of who held it.
Apply this change — Move the longest wait to the start of the queue. What changes?
Show raw order and ranks and verify both statistics.
```

**Advanced**

```text
Original task — Five customers waited 2, 3, 3, 4 and 28 minutes. Teach me the
median and arithmetic mean.
Reference — The third sorted card reads 3 minutes, regardless of who held it.
Apply this change — Move the longest wait to the start of the queue. What changes?
Show raw order and ranks and verify both statistics.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Challenge a likely misconception with a counterexample and provide a self-test
with key.
```

**Professional reasoning · Math teacher**　Changing arrival order preserves both sum and sorted values. Reordering by hand reveals confusion between arrival and rank.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

Sorting still yields 2, 3, 3, 4, 28. The median stays at 3.

</details>

<a id="en-12"></a>

### 12　Equal shift

[简体中文](#zh-12) · [Contents](#english) · [Calculating the mean](02-动手计算.md#english) · [Arithmetic](#en-05)

**Translation equivariance · 平移等变性**　Adding a constant to all values shifts the mean equally.　[Glossary](#en-terms)

![Translation equivariance — Adding a constant to all values shifts the mean equally](figures/10-12.png)

**Change**　Add one minute to each wait. What happens?

**Beginner**

```text
Original task — Five customers waited 2, 3, 3, 4 and 28 minutes. Teach me the
median and arithmetic mean.
Reference — 40 minutes divided among five people gives 8 each. Five times eight
returns 40.
Apply this change — Add one minute to each wait. What happens?
```

**Intermediate**

```text
Original task — Five customers waited 2, 3, 3, 4 and 28 minutes. Teach me the
median and arithmetic mean.
Reference — 40 minutes divided among five people gives 8 each. Five times eight
returns 40.
Apply this change — Add one minute to each wait. What happens?
Cross-check adding one per person against the change in total.
```

**Advanced**

```text
Original task — Five customers waited 2, 3, 3, 4 and 28 minutes. Teach me the
median and arithmetic mean.
Reference — 40 minutes divided among five people gives 8 each. Five times eight
returns 40.
Apply this change — Add one minute to each wait. What happens?
Cross-check adding one per person against the change in total.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Challenge a likely misconception with a counterexample and provide a self-test
with key.
```

**Professional reasoning · Math teacher**　Each extra minute enters the total before division by the same count. Check the total to catch adding only once.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

The total increases by five. The mean rises by one to 9.

</details>

<a id="en-13"></a>

### 13　Equal values

[简体中文](#zh-13) · [Contents](#english) · [Choosing words carefully](03-概念对比.md#english) · [Two averages](#en-06)

**Disproof by counterexample · 反例法**　A single exception disproves a universal claim.　[Glossary](#en-terms)

![Disproof by counterexample — A single exception disproves a universal claim](figures/10-13.png)

**Change**　What if everyone waits three minutes? Are the definitions identical?

**Beginner**

```text
Original task — Five customers waited 2, 3, 3, 4 and 28 minutes. Teach me the
median and arithmetic mean.
Reference — The mean is 8 minutes, although four people waited no more than 4.
Apply this change — What if everyone waits three minutes? Are the definitions
identical?
```

**Intermediate**

```text
Original task — Five customers waited 2, 3, 3, 4 and 28 minutes. Teach me the
median and arithmetic mean.
Reference — The mean is 8 minutes, although four people waited no more than 4.
Apply this change — What if everyone waits three minutes? Are the definitions
identical?
Construct unequal results on a second dataset and limit the equality claim.
```

**Advanced**

```text
Original task — Five customers waited 2, 3, 3, 4 and 28 minutes. Teach me the
median and arithmetic mean.
Reference — The mean is 8 minutes, although four people waited no more than 4.
Apply this change — What if everyone waits three minutes? Are the definitions
identical?
Construct unequal results on a second dataset and limit the equality claim.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Challenge a likely misconception with a counterexample and provide a self-test
with key.
```

**Professional reasoning · Math teacher**　One counterexample can separate the two rules. A constant sample hides their difference.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

Both give 3 in this case. The original data show how they can differ.

</details>

<a id="en-14"></a>

### 14　Successive edits

[简体中文](#zh-14) · [Contents](#english) · [Extreme values](04-极端值.md#english) · [Stress test](#en-07)

**Order statistic · 顺序统计量**　Value at a given rank after sorting.　[Glossary](#en-terms)

![Order statistic — Value at a given rank after sorting](figures/10-14.png)

**Change**　Replace 28 with 1, then change one 3 to 9. Re-sort each time.

**Beginner**

```text
Original task — Five customers waited 2, 3, 3, 4 and 28 minutes. Teach me the
median and arithmetic mean.
Reference — Use 2, 3, 3, 4 and 28. Apply both changes in sequence.
Apply this change — Replace 28 with 1, then change one 3 to 9. Re-sort each time.
```

**Intermediate**

```text
Original task — Five customers waited 2, 3, 3, 4 and 28 minutes. Teach me the
median and arithmetic mean.
Reference — Use 2, 3, 3, 4 and 28. Apply both changes in sequence.
Apply this change — Replace 28 with 1, then change one 3 to 9. Re-sort each time.
Replace one observation at a time, sort and mark the third.
```

**Advanced**

```text
Original task — Five customers waited 2, 3, 3, 4 and 28 minutes. Teach me the
median and arithmetic mean.
Reference — Use 2, 3, 3, 4 and 28. Apply both changes in sequence.
Apply this change — Replace 28 with 1, then change one 3 to 9. Re-sort each time.
Replace one observation at a time, sort and mark the third.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Challenge a likely misconception with a counterexample and provide a self-test
with key.
```

**Professional reasoning · Math teacher**　Replacing a large value changes the sum substantially. Sorting after each edit shows how a remaining three holds the center.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

Both new medians remain 3. To see a change, replace 5 with 0 in 1, 2, 3, 4, 5. The median falls to 2.

</details>

<a id="en-15"></a>

### 15　Two observations

[简体中文](#zh-15) · [Contents](#english) · [Even samples](05-边界情况.md#english) · [Empty group](#en-08)

**Even-sample median · 偶数样本中位数**　Conventionally the average of the middle pair.　[Glossary](#en-terms)

![Even-sample median — Conventionally the average of the middle pair](figures/10-15.png)

**Change**　Keep only 2 and 28. What do both methods give?

**Beginner**

```text
Original task — Five customers waited 2, 3, 3, 4 and 28 minutes. Teach me the
median and arithmetic mean.
Reference — The original five values have median 3 and mean 8.
Apply this change — Keep only 2 and 28. What do both methods give?
```

**Intermediate**

```text
Original task — Five customers waited 2, 3, 3, 4 and 28 minutes. Teach me the
median and arithmetic mean.
Reference — The original five values have median 3 and mean 8.
Apply this change — Keep only 2 and 28. What do both methods give?
Compare the central pair with the entire sample and explain coincidence.
```

**Advanced**

```text
Original task — Five customers waited 2, 3, 3, 4 and 28 minutes. Teach me the
median and arithmetic mean.
Reference — The original five values have median 3 and mean 8.
Apply this change — Keep only 2 and 28. What do both methods give?
Compare the central pair with the entire sample and explain coincidence.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Challenge a likely misconception with a counterexample and provide a self-test
with key.
```

**Professional reasoning · Math teacher**　With two observations the middle pair is the entire sample. A third value tests whether the learner overgeneralized.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

Both give 15 minutes because the two middle observations are the entire sample.

</details>

<a id="en-16"></a>

### 16　Threshold count

[简体中文](#zh-16) · [Contents](#english) · [Picking a measure](06-选择指标.md#english) · [Error diagnosis](#en-09)

**Exceedance count · 超阈值计数**　Count observations strictly above a specified bound.　[Glossary](#en-terms)

![Exceedance count — Count observations strictly above a specified bound](figures/10-16.png)

**Change**　What if the question is whether anyone exceeded ten minutes?

**Beginner**

```text
Original task — Five customers waited 2, 3, 3, 4 and 28 minutes. Teach me the
median and arithmetic mean.
Reference — Report a 3-minute median alongside a 28-minute maximum and the sample
size of five.
Apply this change — What if the question is whether anyone exceeded ten minutes?
```

**Intermediate**

```text
Original task — Five customers waited 2, 3, 3, 4 and 28 minutes. Teach me the
median and arithmetic mean.
Reference — Report a 3-minute median alongside a 28-minute maximum and the sample
size of five.
Apply this change — What if the question is whether anyone exceeded ten minutes?
Distinguish above ten from at least ten and test an exact ten.
```

**Advanced**

```text
Original task — Five customers waited 2, 3, 3, 4 and 28 minutes. Teach me the
median and arithmetic mean.
Reference — Report a 3-minute median alongside a 28-minute maximum and the sample
size of five.
Apply this change — What if the question is whether anyone exceeded ten minutes?
Distinguish above ten from at least ten and test an exact ten.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Challenge a likely misconception with a counterexample and provide a self-test
with key.
```

**Professional reasoning · Math teacher**　Thresholds apply to individual waits. Groups with equal means can have different counts, and including exactly ten changes the rule.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

Count directly. One of five exceeded ten minutes. The longest wait was 28.

</details>

<a id="en-17"></a>

### 17　Six orders

[简体中文](#zh-17) · [Contents](#english) · [Transfer test](07-迁移检验.md#english) · [Transfer](#en-10)

**Central ranks · 中间秩次**　The two central positions in an even-sized ordered sample.　[Glossary](#en-terms)

![Central ranks — The two central positions in an even-sized ordered sample](figures/10-17.png)

**Change**　Try six deliveries. What extra step appears?

**Beginner**

```text
Original task — Five customers waited 2, 3, 3, 4 and 28 minutes. Teach me the
median and arithmetic mean.
Reference — If I pick 7 from 9, 2, 7, 1, 6, ask whether I've sorted the cards.
Apply this change — Try six deliveries. What extra step appears?
```

**Intermediate**

```text
Original task — Five customers waited 2, 3, 3, 4 and 28 minutes. Teach me the
median and arithmetic mean.
Reference — If I pick 7 from 9, 2, 7, 1, 6, ask whether I've sorted the cards.
Apply this change — Try six deliveries. What extra step appears?
Provide unsorted data, sorted ranks, middle pair and answer.
```

**Advanced**

```text
Original task — Five customers waited 2, 3, 3, 4 and 28 minutes. Teach me the
median and arithmetic mean.
Reference — If I pick 7 from 9, 2, 7, 1, 6, ask whether I've sorted the cards.
Apply this change — Try six deliveries. What extra step appears?
Provide unsorted data, sorted ranks, middle pair and answer.
Let the new condition take priority. Justify one decision to retain and one to
revisit.
Challenge a likely misconception with a counterexample and provide a self-test
with key.
```

**Professional reasoning · Math teacher**　With six entries there is no single middle rank. Mark both positions before taking their mean.

<details>
<summary>Reveal the adjustment and suggested answer</summary>

For 9, 2, 7, 1, 6, 4, the two middle values after sorting are 4 and 6. Average them to get 5.

</details>

## Check before delivery

> **Reading growth rates**　Club size goes from 40 to 50 and back to 40.

<a id="en-18"></a>

### 18　Forward rate

[简体中文](#zh-18) · [Contents](#english) · [Reverse rate](#en-19)

**Growth rate · 增长率**　Increase divided by a nonzero starting value.　[Glossary](#en-terms)

![Growth rate — Increase divided by a nonzero starting value](figures/10-18.png)

**Use for**　Explain the gain.

**Beginner**

```text
Reading growth rates. Club size goes from 40 to 50 and back to 40.
Explain the gain.
```

**Intermediate**

```text
Reading growth rates. Club size goes from 40 to 50 and back to 40.
Explain the gain. Separate count difference and relative gain.
```

**Advanced**

```text
Reading growth rates. Club size goes from 40 to 50 and back to 40.
Explain the gain. Separate count difference and relative gain.
State baseline and direction for every rate.
If the rates are added, trace the error back to the actual headcounts.
```

**Professional reasoning · Math teacher**　Counts and percentages differ. Reversal changes the reference.

> **Example or check**　Up ten, a 25 percent increase.

<a id="en-19"></a>

### 19　Reverse rate

[简体中文](#zh-19) · [Contents](#english) · [Round trip](#en-20)

**Percentage decrease · 降幅**　Reduction as a fraction of a positive starting value.　[Glossary](#en-terms)

![Percentage decrease — Reduction as a fraction of a positive starting value](figures/10-19.png)

**Use for**　Calculate the drop.

**Beginner**

```text
Reading growth rates. Club size goes from 40 to 50 and back to 40.
Calculate the drop.
```

**Intermediate**

```text
Reading growth rates. Club size goes from 40 to 50 and back to 40.
Calculate the drop. Explain why to divide by 50 rather than 40.
```

**Advanced**

```text
Reading growth rates. Club size goes from 40 to 50 and back to 40.
Calculate the drop. Explain why to divide by 50 rather than 40.
State baseline and direction for every rate.
If the rates are added, trace the error back to the actual headcounts.
```

**Professional reasoning · Math teacher**　The decline starts higher. Reversal changes the reference.

> **Example or check**　Down 20 percent.

<a id="en-20"></a>

### 20　Round trip

[简体中文](#zh-20) · [Contents](#english) · [Forward rate](#en-18)

**Cumulative change · 累计变化率**　Multiply successive growth factors and subtract one.　[Glossary](#en-terms)

![Cumulative change — Multiply successive growth factors and subtract one](figures/10-20.png)

**Use for**　Explain the return.

**Beginner**

```text
Reading growth rates. Club size goes from 40 to 50 and back to 40.
Explain the return.
```

**Intermediate**

```text
Reading growth rates. Club size goes from 40 to 50 and back to 40.
Explain the return. Multiply both factors and explain why adding fails.
```

**Advanced**

```text
Reading growth rates. Club size goes from 40 to 50 and back to 40.
Explain the return. Multiply both factors and explain why adding fails.
State baseline and direction for every rate.
If the rates are added, trace the error back to the actual headcounts.
```

**Professional reasoning · Math teacher**　Each factor acts on the previous result. Reversal changes the reference.

> **Example or check**　1.25 times 0.8 equals one.

## Additional terms in practice

<a id="en-x01"></a>

### Extension 01　Arithmetic mean · 算术平均数

[简体中文](#zh-x01) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Sum divided by a positive count.

![Arithmetic mean — Sum divided by a positive count](figures/10-21.png)

**Beginner**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Find the mean
wait.
```

**Intermediate**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Find the mean
wait. Sum then divide equally and explain each weight.
```

**Advanced**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Find the mean
wait. Sum then divide equally and explain each weight. Show arithmetic, units
and a check. Replace 8 with 18 and explain any change. Explain one decision
about Arithmetic mean and the evidence behind it.
```

**Professional reasoning · Math teacher**　Each extra minute contributes equally to an unweighted mean.

<a id="en-x02"></a>

### Extension 02　Sum · 总和

[简体中文](#zh-x02) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Result of adding all observations.

![Sum — Result of adding all observations](figures/10-22.png)

**Beginner**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Find total
wait.
```

**Intermediate**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Find total
wait. Add every observation including both threes.
```

**Advanced**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Find total
wait. Add every observation including both threes. Show arithmetic, units and
a check. Replace 8 with 18 and explain any change. Explain one decision about
Sum and the evidence behind it.
```

**Professional reasoning · Math teacher**　Identical values can belong to separate events.

<a id="en-x03"></a>

### Extension 03　Median · 中位数

[简体中文](#zh-x03) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Center of ordered data, averaging the middle pair for even counts.

![Median — Center of ordered data, averaging the middle pair for even counts](figures/10-23.png)

**Beginner**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Find the middle
wait.
```

**Intermediate**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Find the middle
wait. Sort and circle the third value and compare with the mean.
```

**Advanced**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Find the middle
wait. Sort and circle the third value and compare with the mean. Show
arithmetic, units and a check. Replace 8 with 18 and explain any change.
Explain one decision about Median and the evidence behind it.
```

**Professional reasoning · Math teacher**　The middle rank can remain stable as the tail changes.

<a id="en-x04"></a>

### Extension 04　Outlier · 离群值

[简体中文](#zh-x04) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　An observation unusually far from most others.

![Outlier — An observation unusually far from most others](figures/10-24.png)

**Beginner**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Flag a wait
worth checking.
```

**Intermediate**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Flag a wait
worth checking. Include the median in each half for quartiles and apply 1.5
IQR fences.
```

**Advanced**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Flag a wait
worth checking. Include the median in each half for quartiles and apply 1.5
IQR fences. Show arithmetic, units and a check. Replace 8 with 18 and explain
any change. Explain one decision about Outlier and the evidence behind it.
```

**Professional reasoning · Math teacher**　A flag calls for review and a long wait may be real.

<a id="en-x05"></a>

### Extension 05　Sample size · 样本量

[简体中文](#zh-x05) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Number of observations analyzed.

![Sample size — Number of observations analyzed](figures/10-25.png)

**Beginner**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Count
observations.
```

**Intermediate**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Count
observations. Count repeats separately without inferring the number of people.
```

**Advanced**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Count
observations. Count repeats separately without inferring the number of people.
Show arithmetic, units and a check. Replace 8 with 18 and explain any change.
Explain one decision about Sample size and the evidence behind it.
```

**Professional reasoning · Math teacher**　Record counts do not establish distinct participants.

<a id="en-x06"></a>

### Extension 06　Quantile · 分位数

[简体中文](#zh-x06) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Value corresponding to a specified cumulative proportion.

![Quantile — Value corresponding to a specified cumulative proportion](figures/10-26.png)

**Beginner**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Explain the
third quartile.
```

**Intermediate**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Explain the
third quartile. Take the median of the upper three including the overall
median.
```

**Advanced**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Explain the
third quartile. Take the median of the upper three including the overall
median. Show arithmetic, units and a check. Replace 8 with 18 and explain any
change. Explain one decision about Quantile and the evidence behind it.
```

**Professional reasoning · Math teacher**　Small samples make convention differences conspicuous.

<a id="en-x07"></a>

### Extension 07　Mode · 众数

[简体中文](#zh-x07) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　A most frequent value, possibly tied.

![Mode — A most frequent value, possibly tied](figures/10-27.png)

**Beginner**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Find the mode.
```

**Intermediate**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Find the mode.
Tabulate counts and separate most frequent from majority.
```

**Advanced**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Find the mode.
Tabulate counts and separate most frequent from majority. Show arithmetic,
units and a check. Replace 8 with 18 and explain any change. Explain one
decision about Mode and the evidence behind it.
```

**Professional reasoning · Math teacher**　The most frequent value can occur less than half the time.

<a id="en-x08"></a>

### Extension 08　Range · 极差

[简体中文](#zh-x08) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Maximum minus minimum.

![Range — Maximum minus minimum](figures/10-28.png)

**Beginner**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Find the span.
```

**Intermediate**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Find the span.
Mark the two decisive endpoints.
```

**Advanced**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Find the span.
Mark the two decisive endpoints. Show arithmetic, units and a check. Replace 8
with 18 and explain any change. Explain one decision about Range and the
evidence behind it.
```

**Professional reasoning · Math teacher**　Endpoints hide clustering in the middle.

<a id="en-x09"></a>

### Extension 09　Interquartile range · 四分位距

[简体中文](#zh-x09) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Upper quartile minus lower quartile.

![Interquartile range — Upper quartile minus lower quartile](figures/10-29.png)

**Beginner**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Measure the
middle spread.
```

**Intermediate**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Measure the
middle spread. Include the center in both halves and subtract the lower median
from the upper.
```

**Advanced**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Measure the
middle spread. Include the center in both halves and subtract the lower median
from the upper. Show arithmetic, units and a check. Replace 8 with 18 and
explain any change. Explain one decision about Interquartile range and the
evidence behind it.
```

**Professional reasoning · Math teacher**　The central spread is less sensitive to extremes.

<a id="en-x10"></a>

### Extension 10　Population variance · 总体方差

[简体中文](#zh-x10) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Mean squared deviation from the population mean.

![Population variance — Mean squared deviation from the population mean](figures/10-30.png)

**Beginner**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Treat all five
as the population and compute variance.
```

**Intermediate**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Treat all five
as the population and compute variance. List squared deviations and divide
their sum by five in minutes squared.
```

**Advanced**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Treat all five
as the population and compute variance. List squared deviations and divide
their sum by five in minutes squared. Show arithmetic, units and a check.
Replace 8 with 18 and explain any change. Explain one decision about
Population variance and the evidence behind it.
```

**Professional reasoning · Math teacher**　Squaring prevents cancellation and changes units.

<a id="en-x11"></a>

### Extension 11　Empirical cumulative distribution · 经验累积分布

[简体中文](#zh-x11) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Observed share at or below each threshold.

![Empirical cumulative distribution — Observed share at or below each threshold](figures/10-31.png)

**Beginner**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Find the share
waiting at most three minutes.
```

**Intermediate**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Find the share
waiting at most three minutes. Tabulate inclusive shares at every distinct
duration.
```

**Advanced**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Find the share
waiting at most three minutes. Tabulate inclusive shares at every distinct
duration. Show arithmetic, units and a check. Replace 8 with 18 and explain
any change. Explain one decision about Empirical cumulative distribution and
the evidence behind it.
```

**Professional reasoning · Math teacher**　Ties increase a step by multiple observations.

<a id="en-x12"></a>

### Extension 12　Trimmed mean · 截尾均值

[简体中文](#zh-x12) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Mean after trimming a specified share from each end.

![Trimmed mean — Mean after trimming a specified share from each end](figures/10-32.png)

**Beginner**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Average after
dropping one value per tail.
```

**Intermediate**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Average after
dropping one value per tail. Specify 20 percent per tail and report the
original mean too.
```

**Advanced**

```text
Teach a beginner using five waits of 2, 3, 3, 4 and 8 minutes. Average after
dropping one value per tail. Specify 20 percent per tail and report the
original mean too. Show arithmetic, units and a check. Replace 8 with 18 and
explain any change. Explain one decision about Trimmed mean and the evidence
behind it.
```

**Professional reasoning · Math teacher**　Trimming a small sample discards substantial information.

[Home](../../README.md#english) · [Category](../README.md#english) · [Task overview](../10-概念理解.md#english)
