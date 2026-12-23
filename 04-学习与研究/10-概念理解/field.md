<a id="zh"></a>

[English](#english) · [概念理解](README.md#zh) · [TERMS](../../TERMS.md#zh-t10) · [图解 · Visual guide](../../GUIDE.md#f10)

# 概念理解 · 图解与专业术语 (35)

[定义与推理](#zh-g1) · [概率语言](#zh-g2) · [模型与表征](#zh-g3)

![矩形和菱形重叠处是正方形。左侧和右侧的例子只属于其中一类。](guide.svg)

矩形和菱形重叠处是正方形。左侧和右侧的例子只属于其中一类。　[交集](field.md#zh-p12)

先点分组，再按术语找练习。初阶从例子入手，中阶指定操作，高阶要求判断与取舍。复制任意一档时换成自己的材料。

<a id="zh-g1"></a>

## 1　定义与推理 · 14

**案例**　用正方形、长方形和菱形教学，长方形包含正方形。

| 术语 | English | 通俗解释 |
| --- | --- | --- |
| [内涵](#zh-p01) | Intension | 概念要求的属性 |
| [外延](#zh-p02) | Extension | 符合概念的全部对象 |
| [上位概念](#zh-p03) | Superordinate concept | 包含它的较大类别 |
| [种差](#zh-p04) | Differentia | 区分同类成员的特征 |
| [必要条件](#zh-p05) | Necessary condition | 缺少就不能成立 |
| [充分条件](#zh-p06) | Sufficient condition | 具备就保证成立 |
| [充要条件](#zh-p07) | Necessary and sufficient condition | 两个方向都能推出 |
| [全称命题](#zh-p08) | Universal statement | 针对全部对象的判断 |
| [存在命题](#zh-p09) | Existential statement | 至少一个对象成立 |
| [逆命题](#zh-p10) | Converse | 交换条件和结论 |
| [逆否命题](#zh-p11) | Contrapositive | 对调并同时否定 |
| [交集](#zh-p12) | Intersection | 两组共同成员 |
| [并集](#zh-p13) | Union | 至少属于一组 |
| [补集](#zh-p14) | Complement | 限定范围中其余对象 |

<a id="zh-check1"></a>

**专业核对**　用长2宽1的矩形和非直角菱形，分别检查是否把单项条件误当充分条件。

<a id="zh-g2"></a>

## 2　概率语言 · 12

**案例**　袋中3红2蓝，等可能随机抽两球，默认不放回。

| 术语 | English | 通俗解释 |
| --- | --- | --- |
| [样本空间](#zh-p15) | Sample space | 全部可能结果 |
| [事件](#zh-p16) | Event | 满足条件的一组结果 |
| [互斥事件](#zh-p17) | Mutually exclusive events | 不能同时发生 |
| [独立事件](#zh-p18) | Independent events | 一个不改变另一个的概率 |
| [条件概率](#zh-p19) | Conditional probability | 已知条件后的概率 |
| [联合概率](#zh-p20) | Joint probability | 多个事件同时发生的概率 |
| [边缘概率](#zh-p21) | Marginal probability | 忽略另一变量的概率 |
| [全概率公式](#zh-p22) | Law of total probability | 按互斥完备情形加权 |
| [贝叶斯公式](#zh-p23) | Bayes’ rule | 用观察反推条件概率 |
| [随机变量](#zh-p24) | Random variable | 把结果映射为数值 |
| [期望值](#zh-p25) | Expected value | 按概率加权的平均 |
| [补事件](#zh-p26) | Complementary event | 原事件没发生 |

<a id="zh-check2"></a>

**专业核对**　不放回时连续抽红为3/5乘2/4。放回时第二个因子变成3/5。

<a id="zh-g3"></a>

## 3　模型与表征 · 9

**案例**　租车解锁费3元，每小时2元，按整小时租1至5小时。

| 术语 | English | 通俗解释 |
| --- | --- | --- |
| [自变量](#zh-p27) | Independent variable | 选定的输入量 |
| [常数项](#zh-p28) | Constant term | 不随输入变的部分 |
| [斜率](#zh-p29) | Slope | 单位输入变化对应的输出变化 |
| [定义域](#zh-p30) | Domain | 允许输入的集合 |
| [值域](#zh-p31) | Range of a function | 可能输出的集合 |
| [正比例](#zh-p32) | Direct proportion | 输出与输入比值恒定 |
| [量纲分析](#zh-p33) | Dimensional analysis | 通过单位关系检查运算 |
| [离散变量](#zh-p34) | Discrete variable | 只能取分立数值的量 |
| [逆向求解](#zh-p35) | Inverse problem | 由结果找输入 |

<a id="zh-check3"></a>

**专业核对**　一小时5元，两小时7元。零小时不在这份价目表允许范围内。

<a id="zh-p01"></a>

### 01　内涵 · Intension

[English](#en-p01) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　概念要求的属性。

![内涵示意图，概念要求的属性](figures/10-33.png)

**初阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。用「内涵」做一个简单示范。
```

**中阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。围绕「内涵」，列正方形条件。
展示关键一步和预期结果。
```

**高阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。列正方形条件。
给一个成立例和一个近似反例，画集合关系并核对方向。
结合本例解释为什么这样用「内涵」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　决定如何判断。 [核对本组案例](#zh-check1)

<a id="zh-p02"></a>

### 02　外延 · Extension

[English](#en-p02) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　符合概念的全部对象。

![外延示意图，符合概念的全部对象](figures/10-34.png)

**初阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。用「外延」做一个简单示范。
```

**中阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。围绕「外延」，
列不同大小正方形。展示关键一步和预期结果。
```

**高阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。列不同大小正方形。
给一个成立例和一个近似反例，画集合关系并核对方向。
结合本例解释为什么这样用「外延」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　大小无关类别。 [核对本组案例](#zh-check1)

<a id="zh-p03"></a>

### 03　上位概念 · Superordinate concept

[English](#en-p03) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　包含它的较大类别。

![上位概念示意图，包含它的较大类别](figures/10-35.png)

**初阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。
用「上位概念」做一个简单示范。
```

**中阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。围绕「上位概念」，
把正方形归入四边形。展示关键一步和预期结果。
```

**高阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。把正方形归入四边形。
给一个成立例和一个近似反例，画集合关系并核对方向。
结合本例解释为什么这样用「上位概念」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　共享上层属性。 [核对本组案例](#zh-check1)

<a id="zh-p04"></a>

### 04　种差 · Differentia

[English](#en-p04) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　区分同类成员的特征。

![种差示意图，区分同类成员的特征](figures/10-36.png)

**初阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。用「种差」做一个简单示范。
```

**中阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。围绕「种差」，
从矩形加等边条件。展示关键一步和预期结果。
```

**高阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。从矩形加等边条件。
给一个成立例和一个近似反例，画集合关系并核对方向。
结合本例解释为什么这样用「种差」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　精确定义边界。 [核对本组案例](#zh-check1)

<a id="zh-p05"></a>

### 05　必要条件 · Necessary condition

[English](#en-p05) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　缺少就不能成立。

![必要条件示意图，缺少就不能成立](figures/10-37.png)

**初阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。
用「必要条件」做一个简单示范。
```

**中阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。围绕「必要条件」，
去掉一个直角。展示关键一步和预期结果。
```

**高阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。去掉一个直角。
给一个成立例和一个近似反例，画集合关系并核对方向。
结合本例解释为什么这样用「必要条件」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　能排除不合格者。 [核对本组案例](#zh-check1)

<a id="zh-p06"></a>

### 06　充分条件 · Sufficient condition

[English](#en-p06) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　具备就保证成立。

![充分条件示意图，具备就保证成立](figures/10-38.png)

**初阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。
用「充分条件」做一个简单示范。
```

**中阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。围绕「充分条件」，
检验等边矩形。展示关键一步和预期结果。
```

**高阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。检验等边矩形。
给一个成立例和一个近似反例，画集合关系并核对方向。
结合本例解释为什么这样用「充分条件」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　由条件推出结论。 [核对本组案例](#zh-check1)

<a id="zh-p07"></a>

### 07　充要条件 · Necessary and sufficient condition

[English](#en-p07) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　两个方向都能推出。

![充要条件示意图，两个方向都能推出](figures/10-39.png)

**初阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。
用「充要条件」做一个简单示范。
```

**中阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。围绕「充要条件」，
证明正方形等价于等边矩形。展示关键一步和预期结果。
```

**高阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。证明正方形等价于等边矩形。
给一个成立例和一个近似反例，画集合关系并核对方向。
结合本例解释为什么这样用「充要条件」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　单向可能遗漏对象。 [核对本组案例](#zh-check1)

<a id="zh-p08"></a>

### 08　全称命题 · Universal statement

[English](#en-p08) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　针对全部对象的判断。

![全称命题示意图，针对全部对象的判断](figures/10-40.png)

**初阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。
用「全称命题」做一个简单示范。
```

**中阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。围绕「全称命题」，
检查所有矩形等边。展示关键一步和预期结果。
```

**高阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。检查所有矩形等边。
给一个成立例和一个近似反例，画集合关系并核对方向。
结合本例解释为什么这样用「全称命题」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　一个反例就能推翻。 [核对本组案例](#zh-check1)

<a id="zh-p09"></a>

### 09　存在命题 · Existential statement

[English](#en-p09) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　至少一个对象成立。

![存在命题示意图，至少一个对象成立](figures/10-41.png)

**初阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。
用「存在命题」做一个简单示范。
```

**中阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。围绕「存在命题」，
找既是菱形又是矩形的例子。展示关键一步和预期结果。
```

**高阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。找既是菱形又是矩形的例子。
给一个成立例和一个近似反例，画集合关系并核对方向。
结合本例解释为什么这样用「存在命题」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　举例就能证明存在。 [核对本组案例](#zh-check1)

<a id="zh-p10"></a>

### 10　逆命题 · Converse

[English](#en-p10) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　交换条件和结论。

![逆命题示意图，交换条件和结论](figures/10-42.png)

**初阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。用「逆命题」做一个简单示范。
```

**中阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。围绕「逆命题」，
反转正方形必是矩形。展示关键一步和预期结果。
```

**高阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。反转正方形必是矩形。
给一个成立例和一个近似反例，画集合关系并核对方向。
结合本例解释为什么这样用「逆命题」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　逆向未必成立。 [核对本组案例](#zh-check1)

<a id="zh-p11"></a>

### 11　逆否命题 · Contrapositive

[English](#en-p11) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　对调并同时否定。

![逆否命题示意图，对调并同时否定](figures/10-43.png)

**初阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。
用「逆否命题」做一个简单示范。
```

**中阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。围绕「逆否命题」，
从不是矩形推出不是正方形。展示关键一步和预期结果。
```

**高阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。从不是矩形推出不是正方形。
给一个成立例和一个近似反例，画集合关系并核对方向。
结合本例解释为什么这样用「逆否命题」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　保留原命题真假。 [核对本组案例](#zh-check1)

<a id="zh-p12"></a>

### 12　交集 · Intersection

[English](#en-p12) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　两组共同成员。

![交集示意图，两组共同成员](figures/10-44.png)

**初阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。用「交集」做一个简单示范。
```

**中阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。围绕「交集」，
标出菱形与矩形重合处。展示关键一步和预期结果。
```

**高阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。标出菱形与矩形重合处。
给一个成立例和一个近似反例，画集合关系并核对方向。
结合本例解释为什么这样用「交集」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　同时满足两组条件。 [核对本组案例](#zh-check1)

<a id="zh-p13"></a>

### 13　并集 · Union

[English](#en-p13) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　至少属于一组。

![并集示意图，至少属于一组](figures/10-45.png)

**初阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。用「并集」做一个简单示范。
```

**中阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。围绕「并集」，
合并两类并去重。展示关键一步和预期结果。
```

**高阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。合并两类并去重。
给一个成立例和一个近似反例，画集合关系并核对方向。
结合本例解释为什么这样用「并集」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　防止重算正方形。 [核对本组案例](#zh-check1)

<a id="zh-p14"></a>

### 14　补集 · Complement

[English](#en-p14) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　限定范围中其余对象。

![补集示意图，限定范围中其余对象](figures/10-46.png)

**初阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。用「补集」做一个简单示范。
```

**中阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。围绕「补集」，
限定全集为四边形。展示关键一步和预期结果。
```

**高阶**

```text
用正方形、长方形和菱形教学，长方形包含正方形。限定全集为四边形。
给一个成立例和一个近似反例，画集合关系并核对方向。
结合本例解释为什么这样用「补集」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　换范围会改变答案。 [核对本组案例](#zh-check1)

<a id="zh-p15"></a>

### 15　样本空间 · Sample space

[English](#en-p15) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　全部可能结果。

![样本空间示意图，全部可能结果](figures/10-47.png)

**初阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。用「样本空间」做一个简单示范。
```

**中阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。围绕「样本空间」，
给五球编号列有序结果。展示关键一步和预期结果。
```

**高阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。给五球编号列有序结果。
列分支概率并求和验算，改为放回后指出改变的分支。
结合本例解释为什么这样用「样本空间」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　颜色组合未必等可能。 [核对本组案例](#zh-check2)

<a id="zh-p16"></a>

### 16　事件 · Event

[English](#en-p16) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　满足条件的一组结果。

![事件示意图，满足条件的一组结果](figures/10-48.png)

**初阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。用「事件」做一个简单示范。
```

**中阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。围绕「事件」，列至少一红。
展示关键一步和预期结果。
```

**高阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。列至少一红。
列分支概率并求和验算，改为放回后指出改变的分支。
结合本例解释为什么这样用「事件」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　包括两红。 [核对本组案例](#zh-check2)

<a id="zh-p17"></a>

### 17　互斥事件 · Mutually exclusive events

[English](#en-p17) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　不能同时发生。

![互斥事件示意图，不能同时发生](figures/10-49.png)

**初阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。用「互斥事件」做一个简单示范。
```

**中阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。围绕「互斥事件」，
比较首球红与首球蓝。展示关键一步和预期结果。
```

**高阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。比较首球红与首球蓝。
列分支概率并求和验算，改为放回后指出改变的分支。
结合本例解释为什么这样用「互斥事件」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　交集为空。 [核对本组案例](#zh-check2)

<a id="zh-p18"></a>

### 18　独立事件 · Independent events

[English](#en-p18) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　一个不改变另一个的概率。

![独立事件示意图，一个不改变另一个的概率](figures/10-50.png)

**初阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。用「独立事件」做一个简单示范。
```

**中阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。围绕「独立事件」，
比较两次抽红。展示关键一步和预期结果。
```

**高阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。比较两次抽红。
列分支概率并求和验算，改为放回后指出改变的分支。
结合本例解释为什么这样用「独立事件」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　不放回会变比例。 [核对本组案例](#zh-check2)

<a id="zh-p19"></a>

### 19　条件概率 · Conditional probability

[English](#en-p19) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　已知条件后的概率。

![条件概率示意图，已知条件后的概率](figures/10-51.png)

**初阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。用「条件概率」做一个简单示范。
```

**中阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。围绕「条件概率」，
算首红后再红。展示关键一步和预期结果。
```

**高阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。算首红后再红。
列分支概率并求和验算，改为放回后指出改变的分支。
结合本例解释为什么这样用「条件概率」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　剩余只有四球。 [核对本组案例](#zh-check2)

<a id="zh-p20"></a>

### 20　联合概率 · Joint probability

[English](#en-p20) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　多个事件同时发生的概率。

![联合概率示意图，多个事件同时发生的概率](figures/10-52.png)

**初阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。用「联合概率」做一个简单示范。
```

**中阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。围绕「联合概率」，算先红后蓝。
展示关键一步和预期结果。
```

**高阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。算先红后蓝。
列分支概率并求和验算，改为放回后指出改变的分支。
结合本例解释为什么这样用「联合概率」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　第二次要按剩余更新。 [核对本组案例](#zh-check2)

<a id="zh-p21"></a>

### 21　边缘概率 · Marginal probability

[English](#en-p21) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　忽略另一变量的概率。

![边缘概率示意图，忽略另一变量的概率](figures/10-53.png)

**初阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。用「边缘概率」做一个简单示范。
```

**中阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。围绕「边缘概率」，
合计第二球红的分支。展示关键一步和预期结果。
```

**高阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。合计第二球红的分支。
列分支概率并求和验算，改为放回后指出改变的分支。
结合本例解释为什么这样用「边缘概率」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　覆盖所有首球情况。 [核对本组案例](#zh-check2)

<a id="zh-p22"></a>

### 22　全概率公式 · Law of total probability

[English](#en-p22) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　按互斥完备情形加权。

![全概率公式示意图，按互斥完备情形加权](figures/10-54.png)

**初阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。
用「全概率公式」做一个简单示范。
```

**中阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。围绕「全概率公式」，
按首球颜色展开。展示关键一步和预期结果。
```

**高阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。按首球颜色展开。
列分支概率并求和验算，改为放回后指出改变的分支。
结合本例解释为什么这样用「全概率公式」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　避免漏算路径。 [核对本组案例](#zh-check2)

<a id="zh-p23"></a>

### 23　贝叶斯公式 · Bayes’ rule

[English](#en-p23) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　用观察反推条件概率。

![贝叶斯公式示意图，用观察反推条件概率](figures/10-55.png)

**初阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。
用「贝叶斯公式」做一个简单示范。
```

**中阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。围绕「贝叶斯公式」，
已知次红反推首红。展示关键一步和预期结果。
```

**高阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。已知次红反推首红。
列分支概率并求和验算，改为放回后指出改变的分支。
结合本例解释为什么这样用「贝叶斯公式」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　条件方向不能随意互换。 [核对本组案例](#zh-check2)

<a id="zh-p24"></a>

### 24　随机变量 · Random variable

[English](#en-p24) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　把结果映射为数值。

![随机变量示意图，把结果映射为数值](figures/10-56.png)

**初阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。用「随机变量」做一个简单示范。
```

**中阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。围绕「随机变量」，
令X为红球数。展示关键一步和预期结果。
```

**高阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。令X为红球数。
列分支概率并求和验算，改为放回后指出改变的分支。
结合本例解释为什么这样用「随机变量」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　数字便于合并结果。 [核对本组案例](#zh-check2)

<a id="zh-p25"></a>

### 25　期望值 · Expected value

[English](#en-p25) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　按概率加权的平均。

![期望值示意图，按概率加权的平均](figures/10-57.png)

**初阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。用「期望值」做一个简单示范。
```

**中阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。围绕「期望值」，算红球数期望。
展示关键一步和预期结果。
```

**高阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。算红球数期望。
列分支概率并求和验算，改为放回后指出改变的分支。
结合本例解释为什么这样用「期望值」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　长期均值无需是整数。 [核对本组案例](#zh-check2)

<a id="zh-p26"></a>

### 26　补事件 · Complementary event

[English](#en-p26) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　原事件没发生。

![补事件示意图，原事件没发生](figures/10-58.png)

**初阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。用「补事件」做一个简单示范。
```

**中阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。围绕「补事件」，
用全蓝反算至少一红。展示关键一步和预期结果。
```

**高阶**

```text
袋中3红2蓝，等可能随机抽两球，默认不放回。用全蓝反算至少一红。
列分支概率并求和验算，改为放回后指出改变的分支。
结合本例解释为什么这样用「补事件」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　少列多个分支。 [核对本组案例](#zh-check2)

<a id="zh-p27"></a>

### 27　自变量 · Independent variable

[English](#en-p27) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　选定的输入量。

![自变量示意图，选定的输入量](figures/10-59.png)

**初阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。
用「自变量」做一个简单示范。
```

**中阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。围绕「自变量」，
让小时数变化。展示关键一步和预期结果。
```

**高阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。让小时数变化。给式子、
表格与图的对应关系，检查0小时是否可代入。
结合本例解释为什么这样用「自变量」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　固定单价再改变时长，才能看出时长的影响。 [核对本组案例](#zh-check3)

<a id="zh-p28"></a>

### 28　常数项 · Constant term

[English](#en-p28) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　不随输入变的部分。

![常数项示意图，不随输入变的部分](figures/10-60.png)

**初阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。
用「常数项」做一个简单示范。
```

**中阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。围绕「常数项」，
指出3元。展示关键一步和预期结果。
```

**高阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。指出3元。给式子、
表格与图的对应关系，检查0小时是否可代入。
结合本例解释为什么这样用「常数项」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　区分一次收费与逐时收费。 [核对本组案例](#zh-check3)

<a id="zh-p29"></a>

### 29　斜率 · Slope

[English](#en-p29) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　单位输入变化对应的输出变化。

![斜率示意图，单位输入变化对应的输出变化](figures/10-61.png)

**初阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。
用「斜率」做一个简单示范。
```

**中阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。围绕「斜率」，
算多一小时的增量。展示关键一步和预期结果。
```

**高阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。算多一小时的增量。
给式子、表格与图的对应关系，检查0小时是否可代入。
结合本例解释为什么这样用「斜率」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　揭示变化速度。 [核对本组案例](#zh-check3)

<a id="zh-p30"></a>

### 30　定义域 · Domain

[English](#en-p30) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　允许输入的集合。

![定义域示意图，允许输入的集合](figures/10-62.png)

**初阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。
用「定义域」做一个简单示范。
```

**中阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。围绕「定义域」，
列五个有效输入。展示关键一步和预期结果。
```

**高阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。列五个有效输入。给式子、
表格与图的对应关系，检查0小时是否可代入。
结合本例解释为什么这样用「定义域」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　阻止越界推断。 [核对本组案例](#zh-check3)

<a id="zh-p31"></a>

### 31　值域 · Range of a function

[English](#en-p31) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　可能输出的集合。

![值域示意图，可能输出的集合](figures/10-63.png)

**初阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。
用「值域」做一个简单示范。
```

**中阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。围绕「值域」，
列可付金额。展示关键一步和预期结果。
```

**高阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。列可付金额。给式子、
表格与图的对应关系，检查0小时是否可代入。
结合本例解释为什么这样用「值域」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　整数条件会留下空档。 [核对本组案例](#zh-check3)

<a id="zh-p32"></a>

### 32　正比例 · Direct proportion

[English](#en-p32) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　输出与输入比值恒定。

![正比例示意图，输出与输入比值恒定](figures/10-64.png)

**初阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。
用「正比例」做一个简单示范。
```

**中阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。围绕「正比例」，
比较一小时与两小时单价。展示关键一步和预期结果。
```

**高阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。比较一小时与两小时单价。
给式子、表格与图的对应关系，检查0小时是否可代入。
结合本例解释为什么这样用「正比例」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　固定费破坏正比例。 [核对本组案例](#zh-check3)

<a id="zh-p33"></a>

### 33　量纲分析 · Dimensional analysis

[English](#en-p33) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　通过单位关系检查运算。

![量纲分析示意图，通过单位关系检查运算](figures/10-65.png)

**初阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。
用「量纲分析」做一个简单示范。
```

**中阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。围绕「量纲分析」，
检查元每小时乘小时。展示关键一步和预期结果。
```

**高阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。检查元每小时乘小时。
给式子、表格与图的对应关系，检查0小时是否可代入。
结合本例解释为什么这样用「量纲分析」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　避免把单价直接相加。 [核对本组案例](#zh-check3)

<a id="zh-p34"></a>

### 34　离散变量 · Discrete variable

[English](#en-p34) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　只能取分立数值的量。

![离散变量示意图，只能取分立数值的量](figures/10-66.png)

**初阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。
用「离散变量」做一个简单示范。
```

**中阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。围绕「离散变量」，
画点不补中间价格。展示关键一步和预期结果。
```

**高阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。画点不补中间价格。
给式子、表格与图的对应关系，检查0小时是否可代入。
结合本例解释为什么这样用「离散变量」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　连线暗示可租半小时。 [核对本组案例](#zh-check3)

<a id="zh-p35"></a>

### 35　逆向求解 · Inverse problem

[English](#en-p35) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　由结果找输入。

![逆向求解示意图，由结果找输入](figures/10-67.png)

**初阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。
用「逆向求解」做一个简单示范。
```

**中阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。围绕「逆向求解」，
由9元反推时长。展示关键一步和预期结果。
```

**高阶**

```text
租车解锁费3元，每小时2元，按整小时租1至5小时。由9元反推时长。给式子、
表格与图的对应关系，检查0小时是否可代入。
结合本例解释为什么这样用「逆向求解」，再给出一个做法需要改变的条件。
```

**数学教师为什么这样做**　回代能验算。 [核对本组案例](#zh-check3)

[English](#english) · [概念理解](README.md#zh) · [TERMS](../../TERMS.md#zh-t10) · [图解 · Visual guide](../../GUIDE.md#f10)

---

<a id="english"></a>

[简体中文](#zh) · [Understanding concepts](README.md#english) · [TERMS](../../TERMS.md#en-t10) · [图解 · Visual guide](../../GUIDE.md#f10)

# Understanding concepts · Illustrated terms (35)

[Definitions and logic](#en-g1) · [Probability](#en-g2) · [Models and representations](#en-g3)

![Squares occupy the overlap between rectangles and rhombi. The outer examples meet just one condition each.](guide.svg)

Squares occupy the overlap between rectangles and rhombi. The outer examples meet just one condition each.　[Intersection](field.md#en-p12)

Choose a group and a term. Start with an example, specify the operation, then ask for a decision and its limits. Replace the practice material with your own.

<a id="en-g1"></a>

## 1　Definitions and logic · 14

**Practice case**　Teach squares, rectangles and rhombi using inclusive definitions.

| Term | 中文 | Plain meaning |
| --- | --- | --- |
| [Intension](#en-p01) | 内涵 | Defining properties |
| [Extension](#en-p02) | 外延 | All qualifying objects |
| [Superordinate concept](#en-p03) | 上位概念 | Broader containing class |
| [Differentia](#en-p04) | 种差 | Distinguishing attribute |
| [Necessary condition](#en-p05) | 必要条件 | Required property |
| [Sufficient condition](#en-p06) | 充分条件 | A guarantee |
| [Necessary and sufficient condition](#en-p07) | 充要条件 | Implication in both directions |
| [Universal statement](#en-p08) | 全称命题 | Claim about every member |
| [Existential statement](#en-p09) | 存在命题 | Claim about at least one member |
| [Converse](#en-p10) | 逆命题 | Reversed implication |
| [Contrapositive](#en-p11) | 逆否命题 | Reversed and negated implication |
| [Intersection](#en-p12) | 交集 | Members shared by sets |
| [Union](#en-p13) | 并集 | Membership in either set |
| [Complement](#en-p14) | 补集 | Everything else in a universe |

<a id="en-check1"></a>

**Case check**　Use a 2 by 1 rectangle and an oblique rhombus to test one-condition shortcuts.

<a id="en-g2"></a>

## 2　Probability · 12

**Practice case**　Draw twice uniformly from three red and two blue balls without replacement by default.

| Term | 中文 | Plain meaning |
| --- | --- | --- |
| [Sample space](#en-p15) | 样本空间 | All possible outcomes |
| [Event](#en-p16) | 事件 | Subset of outcomes |
| [Mutually exclusive events](#en-p17) | 互斥事件 | Events that cannot coincide |
| [Independent events](#en-p18) | 独立事件 | One leaves the other’s probability unchanged |
| [Conditional probability](#en-p19) | 条件概率 | Probability given information |
| [Joint probability](#en-p20) | 联合概率 | Probability of both events |
| [Marginal probability](#en-p21) | 边缘概率 | Probability across other outcomes |
| [Law of total probability](#en-p22) | 全概率公式 | Weighted sum across a partition |
| [Bayes’ rule](#en-p23) | 贝叶斯公式 | Updating probabilities from evidence |
| [Random variable](#en-p24) | 随机变量 | Numeric function of outcomes |
| [Expected value](#en-p25) | 期望值 | Probability-weighted average |
| [Complementary event](#en-p26) | 补事件 | Event failing to occur |

<a id="en-check2"></a>

**Case check**　Two reds without replacement gives 3/5 times 2/4. With replacement the second factor becomes 3/5.

<a id="en-g3"></a>

## 3　Models and representations · 9

**Practice case**　Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5.

| Term | 中文 | Plain meaning |
| --- | --- | --- |
| [Independent variable](#en-p27) | 自变量 | Chosen input |
| [Constant term](#en-p28) | 常数项 | Fixed additive term |
| [Slope](#en-p29) | 斜率 | Output change per input unit |
| [Domain](#en-p30) | 定义域 | Allowed inputs |
| [Range of a function](#en-p31) | 值域 | Attainable outputs |
| [Direct proportion](#en-p32) | 正比例 | Constant output-to-input ratio |
| [Dimensional analysis](#en-p33) | 量纲分析 | Checking operations through units |
| [Discrete variable](#en-p34) | 离散变量 | Variable with separate possible values |
| [Inverse problem](#en-p35) | 逆向求解 | Recovering input from outcome |

<a id="en-check3"></a>

**Case check**　One hour costs 5 yuan and two cost 7. The stated domain excludes zero hours.

<a id="en-p01"></a>

### 01　Intension · 内涵

[中文](#zh-p01) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Defining properties.

![Intension — Defining properties](figures/10-33.png)

**Beginner**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Give a
simple example of “Intension” here.
```

**Intermediate**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Focus on
“Intension”. List square criteria. Show the key step and its result.
```

**Advanced**

```text
Teach squares, rectangles and rhombi using inclusive definitions. List
square criteria. Show a valid case and a near miss, sketch set relations and
check direction. Explain the choice of “Intension” and show where this rule
could fail.
```

**Professional reasoning · Math teacher**　Properties guide classification. [Check this case](#en-check1)

<a id="en-p02"></a>

### 02　Extension · 外延

[中文](#zh-p02) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　All qualifying objects.

![Extension — All qualifying objects](figures/10-34.png)

**Beginner**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Give a
simple example of “Extension” here.
```

**Intermediate**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Focus on
“Extension”. Show varied squares. Show the key step and its result.
```

**Advanced**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Show
varied squares. Show a valid case and a near miss, sketch set relations and
check direction. Explain the choice of “Extension” and show where this rule
could fail.
```

**Professional reasoning · Math teacher**　Size does not define class. [Check this case](#en-check1)

<a id="en-p03"></a>

### 03　Superordinate concept · 上位概念

[中文](#zh-p03) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Broader containing class.

![Superordinate concept — Broader containing class](figures/10-35.png)

**Beginner**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Give a
simple example of “Superordinate concept” here.
```

**Intermediate**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Focus on
“Superordinate concept”. Classify squares as quadrilaterals. Show the key
step and its result.
```

**Advanced**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Classify
squares as quadrilaterals. Show a valid case and a near miss, sketch set
relations and check direction. Explain the choice of “Superordinate concept”
and show where this rule could fail.
```

**Professional reasoning · Math teacher**　Properties transfer downward. [Check this case](#en-check1)

<a id="en-p04"></a>

### 04　Differentia · 种差

[中文](#zh-p04) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Distinguishing attribute.

![Differentia — Distinguishing attribute](figures/10-36.png)

**Beginner**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Give a
simple example of “Differentia” here.
```

**Intermediate**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Focus on
“Differentia”. Add equal sides to rectangles. Show the key step and its
result.
```

**Advanced**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Add equal
sides to rectangles. Show a valid case and a near miss, sketch set relations
and check direction. Explain the choice of “Differentia” and show where this
rule could fail.
```

**Professional reasoning · Math teacher**　Narrows membership. [Check this case](#en-check1)

<a id="en-p05"></a>

### 05　Necessary condition · 必要条件

[中文](#zh-p05) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Required property.

![Necessary condition — Required property](figures/10-37.png)

**Beginner**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Give a
simple example of “Necessary condition” here.
```

**Intermediate**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Focus on
“Necessary condition”. Remove a right angle. Show the key step and its
result.
```

**Advanced**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Remove a
right angle. Show a valid case and a near miss, sketch set relations and
check direction. Explain the choice of “Necessary condition” and show where
this rule could fail.
```

**Professional reasoning · Math teacher**　Absence rules out membership. [Check this case](#en-check1)

<a id="en-p06"></a>

### 06　Sufficient condition · 充分条件

[中文](#zh-p06) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　A guarantee.

![Sufficient condition — A guarantee](figures/10-38.png)

**Beginner**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Give a
simple example of “Sufficient condition” here.
```

**Intermediate**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Focus on
“Sufficient condition”. Test equilateral rectangles. Show the key step and
its result.
```

**Advanced**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Test
equilateral rectangles. Show a valid case and a near miss, sketch set
relations and check direction. Explain the choice of “Sufficient condition”
and show where this rule could fail.
```

**Professional reasoning · Math teacher**　Supports a forward inference. [Check this case](#en-check1)

<a id="en-p07"></a>

### 07　Necessary and sufficient condition · 充要条件

[中文](#zh-p07) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Implication in both directions.

![Necessary and sufficient condition — Implication in both directions](figures/10-39.png)

**Beginner**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Give a
simple example of “Necessary and sufficient condition” here.
```

**Intermediate**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Focus on
“Necessary and sufficient condition”. Prove both directions. Show the key
step and its result.
```

**Advanced**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Prove both
directions. Show a valid case and a near miss, sketch set relations and
check direction. Explain the choice of “Necessary and sufficient condition”
and show where this rule could fail.
```

**Professional reasoning · Math teacher**　One direction may miss cases. [Check this case](#en-check1)

<a id="en-p08"></a>

### 08　Universal statement · 全称命题

[中文](#zh-p08) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Claim about every member.

![Universal statement — Claim about every member](figures/10-40.png)

**Beginner**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Give a
simple example of “Universal statement” here.
```

**Intermediate**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Focus on
“Universal statement”. Test all rectangles having equal sides. Show the key
step and its result.
```

**Advanced**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Test all
rectangles having equal sides. Show a valid case and a near miss, sketch set
relations and check direction. Explain the choice of “Universal statement”
and show where this rule could fail.
```

**Professional reasoning · Math teacher**　One counterexample suffices. [Check this case](#en-check1)

<a id="en-p09"></a>

### 09　Existential statement · 存在命题

[中文](#zh-p09) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Claim about at least one member.

![Existential statement — Claim about at least one member](figures/10-41.png)

**Beginner**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Give a
simple example of “Existential statement” here.
```

**Intermediate**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Focus on
“Existential statement”. Find a rectangular rhombus. Show the key step and
its result.
```

**Advanced**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Find a
rectangular rhombus. Show a valid case and a near miss, sketch set relations
and check direction. Explain the choice of “Existential statement” and show
where this rule could fail.
```

**Professional reasoning · Math teacher**　A witness proves existence. [Check this case](#en-check1)

<a id="en-p10"></a>

### 10　Converse · 逆命题

[中文](#zh-p10) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Reversed implication.

![Converse — Reversed implication](figures/10-42.png)

**Beginner**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Give a
simple example of “Converse” here.
```

**Intermediate**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Focus on
“Converse”. Reverse square implies rectangle. Show the key step and its
result.
```

**Advanced**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Reverse
square implies rectangle. Show a valid case and a near miss, sketch set
relations and check direction. Explain the choice of “Converse” and show
where this rule could fail.
```

**Professional reasoning · Math teacher**　Converse may fail. [Check this case](#en-check1)

<a id="en-p11"></a>

### 11　Contrapositive · 逆否命题

[中文](#zh-p11) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Reversed and negated implication.

![Contrapositive — Reversed and negated implication](figures/10-43.png)

**Beginner**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Give a
simple example of “Contrapositive” here.
```

**Intermediate**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Focus on
“Contrapositive”. Infer non-square from non-rectangle. Show the key step and
its result.
```

**Advanced**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Infer
non-square from non-rectangle. Show a valid case and a near miss, sketch set
relations and check direction. Explain the choice of “Contrapositive” and
show where this rule could fail.
```

**Professional reasoning · Math teacher**　Preserves truth. [Check this case](#en-check1)

<a id="en-p12"></a>

### 12　Intersection · 交集

[中文](#zh-p12) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Members shared by sets.

![Intersection — Members shared by sets](figures/10-44.png)

**Beginner**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Give a
simple example of “Intersection” here.
```

**Intermediate**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Focus on
“Intersection”. Mark shared shapes. Show the key step and its result.
```

**Advanced**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Mark
shared shapes. Show a valid case and a near miss, sketch set relations and
check direction. Explain the choice of “Intersection” and show where this
rule could fail.
```

**Professional reasoning · Math teacher**　Both tests must pass. [Check this case](#en-check1)

<a id="en-p13"></a>

### 13　Union · 并集

[中文](#zh-p13) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Membership in either set.

![Union — Membership in either set](figures/10-45.png)

**Beginner**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Give a
simple example of “Union” here.
```

**Intermediate**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Focus on
“Union”. Combine without repeats. Show the key step and its result.
```

**Advanced**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Combine
without repeats. Show a valid case and a near miss, sketch set relations and
check direction. Explain the choice of “Union” and show where this rule
could fail.
```

**Professional reasoning · Math teacher**　Prevents duplicate squares. [Check this case](#en-check1)

<a id="en-p14"></a>

### 14　Complement · 补集

[中文](#zh-p14) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Everything else in a universe.

![Complement — Everything else in a universe](figures/10-46.png)

**Beginner**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Give a
simple example of “Complement” here.
```

**Intermediate**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Focus on
“Complement”. Restrict to quadrilaterals. Show the key step and its result.
```

**Advanced**

```text
Teach squares, rectangles and rhombi using inclusive definitions. Restrict
to quadrilaterals. Show a valid case and a near miss, sketch set relations
and check direction. Explain the choice of “Complement” and show where this
rule could fail.
```

**Professional reasoning · Math teacher**　Universe changes membership. [Check this case](#en-check1)

<a id="en-p15"></a>

### 15　Sample space · 样本空间

[中文](#zh-p15) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　All possible outcomes.

![Sample space — All possible outcomes](figures/10-47.png)

**Beginner**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Give a simple example of “Sample space” here.
```

**Intermediate**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Focus on “Sample space”. Label balls and list ordered draws.
Show the key step and its result.
```

**Advanced**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Label balls and list ordered draws. List and reconcile branch
probabilities and identify changes with replacement. Explain the choice of
“Sample space” and show where this rule could fail.
```

**Professional reasoning · Math teacher**　Color patterns differ in probability. [Check this case](#en-check2)

<a id="en-p16"></a>

### 16　Event · 事件

[中文](#zh-p16) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Subset of outcomes.

![Event — Subset of outcomes](figures/10-48.png)

**Beginner**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Give a simple example of “Event” here.
```

**Intermediate**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Focus on “Event”. List at least one red. Show the key step and
its result.
```

**Advanced**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. List at least one red. List and reconcile branch probabilities
and identify changes with replacement. Explain the choice of “Event” and
show where this rule could fail.
```

**Professional reasoning · Math teacher**　Includes two reds. [Check this case](#en-check2)

<a id="en-p17"></a>

### 17　Mutually exclusive events · 互斥事件

[中文](#zh-p17) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Events that cannot coincide.

![Mutually exclusive events — Events that cannot coincide](figures/10-49.png)

**Beginner**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Give a simple example of “Mutually exclusive events” here.
```

**Intermediate**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Focus on “Mutually exclusive events”. Compare first red and
first blue. Show the key step and its result.
```

**Advanced**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Compare first red and first blue. List and reconcile branch
probabilities and identify changes with replacement. Explain the choice of
“Mutually exclusive events” and show where this rule could fail.
```

**Professional reasoning · Math teacher**　No outcome overlaps. [Check this case](#en-check2)

<a id="en-p18"></a>

### 18　Independent events · 独立事件

[中文](#zh-p18) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　One leaves the other’s probability unchanged.

![Independent events — One leaves the other’s probability unchanged](figures/10-50.png)

**Beginner**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Give a simple example of “Independent events” here.
```

**Intermediate**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Focus on “Independent events”. Compare red on each draw. Show
the key step and its result.
```

**Advanced**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Compare red on each draw. List and reconcile branch
probabilities and identify changes with replacement. Explain the choice of
“Independent events” and show where this rule could fail.
```

**Professional reasoning · Math teacher**　Removal changes proportions. [Check this case](#en-check2)

<a id="en-p19"></a>

### 19　Conditional probability · 条件概率

[中文](#zh-p19) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Probability given information.

![Conditional probability — Probability given information](figures/10-51.png)

**Beginner**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Give a simple example of “Conditional probability” here.
```

**Intermediate**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Focus on “Conditional probability”. Find red given first red.
Show the key step and its result.
```

**Advanced**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Find red given first red. List and reconcile branch
probabilities and identify changes with replacement. Explain the choice of
“Conditional probability” and show where this rule could fail.
```

**Professional reasoning · Math teacher**　Only four balls remain. [Check this case](#en-check2)

<a id="en-p20"></a>

### 20　Joint probability · 联合概率

[中文](#zh-p20) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Probability of both events.

![Joint probability — Probability of both events](figures/10-52.png)

**Beginner**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Give a simple example of “Joint probability” here.
```

**Intermediate**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Focus on “Joint probability”. Compute red then blue. Show the
key step and its result.
```

**Advanced**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Compute red then blue. List and reconcile branch probabilities
and identify changes with replacement. Explain the choice of “Joint
probability” and show where this rule could fail.
```

**Professional reasoning · Math teacher**　Second factor depends on the first. [Check this case](#en-check2)

<a id="en-p21"></a>

### 21　Marginal probability · 边缘概率

[中文](#zh-p21) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Probability across other outcomes.

![Marginal probability — Probability across other outcomes](figures/10-53.png)

**Beginner**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Give a simple example of “Marginal probability” here.
```

**Intermediate**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Focus on “Marginal probability”. Sum second-red branches. Show
the key step and its result.
```

**Advanced**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Sum second-red branches. List and reconcile branch probabilities
and identify changes with replacement. Explain the choice of “Marginal
probability” and show where this rule could fail.
```

**Professional reasoning · Math teacher**　Accounts for every first draw. [Check this case](#en-check2)

<a id="en-p22"></a>

### 22　Law of total probability · 全概率公式

[中文](#zh-p22) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Weighted sum across a partition.

![Law of total probability — Weighted sum across a partition](figures/10-54.png)

**Beginner**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Give a simple example of “Law of total probability” here.
```

**Intermediate**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Focus on “Law of total probability”. Partition by first color.
Show the key step and its result.
```

**Advanced**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Partition by first color. List and reconcile branch
probabilities and identify changes with replacement. Explain the choice of
“Law of total probability” and show where this rule could fail.
```

**Professional reasoning · Math teacher**　Avoids missing paths. [Check this case](#en-check2)

<a id="en-p23"></a>

### 23　Bayes’ rule · 贝叶斯公式

[中文](#zh-p23) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Updating probabilities from evidence.

![Bayes’ rule — Updating probabilities from evidence](figures/10-55.png)

**Beginner**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Give a simple example of “Bayes’ rule” here.
```

**Intermediate**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Focus on “Bayes’ rule”. Infer first red given second red. Show
the key step and its result.
```

**Advanced**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Infer first red given second red. List and reconcile branch
probabilities and identify changes with replacement. Explain the choice of
“Bayes’ rule” and show where this rule could fail.
```

**Professional reasoning · Math teacher**　Conditioning direction matters. [Check this case](#en-check2)

<a id="en-p24"></a>

### 24　Random variable · 随机变量

[中文](#zh-p24) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Numeric function of outcomes.

![Random variable — Numeric function of outcomes](figures/10-56.png)

**Beginner**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Give a simple example of “Random variable” here.
```

**Intermediate**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Focus on “Random variable”. Let X count reds. Show the key step
and its result.
```

**Advanced**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Let X count reds. List and reconcile branch probabilities and
identify changes with replacement. Explain the choice of “Random variable”
and show where this rule could fail.
```

**Professional reasoning · Math teacher**　Numbers group outcomes. [Check this case](#en-check2)

<a id="en-p25"></a>

### 25　Expected value · 期望值

[中文](#zh-p25) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Probability-weighted average.

![Expected value — Probability-weighted average](figures/10-57.png)

**Beginner**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Give a simple example of “Expected value” here.
```

**Intermediate**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Focus on “Expected value”. Compute expected reds. Show the key
step and its result.
```

**Advanced**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Compute expected reds. List and reconcile branch probabilities
and identify changes with replacement. Explain the choice of “Expected
value” and show where this rule could fail.
```

**Professional reasoning · Math teacher**　An expectation need not be attainable. [Check this case](#en-check2)

<a id="en-p26"></a>

### 26　Complementary event · 补事件

[中文](#zh-p26) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Event failing to occur.

![Complementary event — Event failing to occur](figures/10-58.png)

**Beginner**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Give a simple example of “Complementary event” here.
```

**Intermediate**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Focus on “Complementary event”. Use all-blue for at least one
red. Show the key step and its result.
```

**Advanced**

```text
Draw twice uniformly from three red and two blue balls without replacement
by default. Use all-blue for at least one red. List and reconcile branch
probabilities and identify changes with replacement. Explain the choice of
“Complementary event” and show where this rule could fail.
```

**Professional reasoning · Math teacher**　Saves branch counting. [Check this case](#en-check2)

<a id="en-p27"></a>

### 27　Independent variable · 自变量

[中文](#zh-p27) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Chosen input.

![Independent variable — Chosen input](figures/10-59.png)

**Beginner**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5. Give
a simple example of “Independent variable” here.
```

**Intermediate**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5.
Focus on “Independent variable”. Vary hours. Show the key step and its
result.
```

**Advanced**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5. Vary
hours. Connect formula, table and graph and check whether zero hours is
valid. Explain the choice of “Independent variable” and show where this rule
could fail.
```

**Professional reasoning · Math teacher**　Isolates one input. [Check this case](#en-check3)

<a id="en-p28"></a>

### 28　Constant term · 常数项

[中文](#zh-p28) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Fixed additive term.

![Constant term — Fixed additive term](figures/10-60.png)

**Beginner**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5. Give
a simple example of “Constant term” here.
```

**Intermediate**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5.
Focus on “Constant term”. Identify the three yuan. Show the key step and its
result.
```

**Advanced**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5.
Identify the three yuan. Connect formula, table and graph and check whether
zero hours is valid. Explain the choice of “Constant term” and show where
this rule could fail.
```

**Professional reasoning · Math teacher**　Separates fixed and hourly fees. [Check this case](#en-check3)

<a id="en-p29"></a>

### 29　Slope · 斜率

[中文](#zh-p29) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Output change per input unit.

![Slope — Output change per input unit](figures/10-61.png)

**Beginner**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5. Give
a simple example of “Slope” here.
```

**Intermediate**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5.
Focus on “Slope”. Compute one extra hour. Show the key step and its result.
```

**Advanced**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5.
Compute one extra hour. Connect formula, table and graph and check whether
zero hours is valid. Explain the choice of “Slope” and show where this rule
could fail.
```

**Professional reasoning · Math teacher**　Shows rate of change. [Check this case](#en-check3)

<a id="en-p30"></a>

### 30　Domain · 定义域

[中文](#zh-p30) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Allowed inputs.

![Domain — Allowed inputs](figures/10-62.png)

**Beginner**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5. Give
a simple example of “Domain” here.
```

**Intermediate**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5.
Focus on “Domain”. List five inputs. Show the key step and its result.
```

**Advanced**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5. List
five inputs. Connect formula, table and graph and check whether zero hours
is valid. Explain the choice of “Domain” and show where this rule could
fail.
```

**Professional reasoning · Math teacher**　Avoids unsupported extrapolation. [Check this case](#en-check3)

<a id="en-p31"></a>

### 31　Range of a function · 值域

[中文](#zh-p31) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Attainable outputs.

![Range of a function — Attainable outputs](figures/10-63.png)

**Beginner**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5. Give
a simple example of “Range of a function” here.
```

**Intermediate**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5.
Focus on “Range of a function”. List payable amounts. Show the key step and
its result.
```

**Advanced**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5. List
payable amounts. Connect formula, table and graph and check whether zero
hours is valid. Explain the choice of “Range of a function” and show where
this rule could fail.
```

**Professional reasoning · Math teacher**　Discrete inputs create gaps. [Check this case](#en-check3)

<a id="en-p32"></a>

### 32　Direct proportion · 正比例

[中文](#zh-p32) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Constant output-to-input ratio.

![Direct proportion — Constant output-to-input ratio](figures/10-64.png)

**Beginner**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5. Give
a simple example of “Direct proportion” here.
```

**Intermediate**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5.
Focus on “Direct proportion”. Compare unit rates at one and two hours. Show
the key step and its result.
```

**Advanced**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5.
Compare unit rates at one and two hours. Connect formula, table and graph
and check whether zero hours is valid. Explain the choice of “Direct
proportion” and show where this rule could fail.
```

**Professional reasoning · Math teacher**　A fixed fee changes the ratio. [Check this case](#en-check3)

<a id="en-p33"></a>

### 33　Dimensional analysis · 量纲分析

[中文](#zh-p33) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Checking operations through units.

![Dimensional analysis — Checking operations through units](figures/10-65.png)

**Beginner**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5. Give
a simple example of “Dimensional analysis” here.
```

**Intermediate**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5.
Focus on “Dimensional analysis”. Check rate times hours. Show the key step
and its result.
```

**Advanced**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5.
Check rate times hours. Connect formula, table and graph and check whether
zero hours is valid. Explain the choice of “Dimensional analysis” and show
where this rule could fail.
```

**Professional reasoning · Math teacher**　Prevents mixing rates and totals. [Check this case](#en-check3)

<a id="en-p34"></a>

### 34　Discrete variable · 离散变量

[中文](#zh-p34) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Variable with separate possible values.

![Discrete variable — Variable with separate possible values](figures/10-66.png)

**Beginner**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5. Give
a simple example of “Discrete variable” here.
```

**Intermediate**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5.
Focus on “Discrete variable”. Plot points without intermediate prices. Show
the key step and its result.
```

**Advanced**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5. Plot
points without intermediate prices. Connect formula, table and graph and
check whether zero hours is valid. Explain the choice of “Discrete variable”
and show where this rule could fail.
```

**Professional reasoning · Math teacher**　Lines imply fractional rentals. [Check this case](#en-check3)

<a id="en-p35"></a>

### 35　Inverse problem · 逆向求解

[中文](#zh-p35) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Recovering input from outcome.

![Inverse problem — Recovering input from outcome](figures/10-67.png)

**Beginner**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5. Give
a simple example of “Inverse problem” here.
```

**Intermediate**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5.
Focus on “Inverse problem”. Recover hours from nine yuan. Show the key step
and its result.
```

**Advanced**

```text
Bike rental costs 3 yuan to unlock plus 2 per hour for whole hours 1–5.
Recover hours from nine yuan. Connect formula, table and graph and check
whether zero hours is valid. Explain the choice of “Inverse problem” and
show where this rule could fail.
```

**Professional reasoning · Math teacher**　Substitution checks the solution. [Check this case](#en-check3)

[简体中文](#zh) · [Understanding concepts](README.md#english) · [TERMS](../../TERMS.md#en-t10) · [图解 · Visual guide](../../GUIDE.md#f10)
