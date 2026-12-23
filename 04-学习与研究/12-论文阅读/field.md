<a id="zh"></a>

[English](#english) · [论文阅读](README.md#zh) · [TERMS](../../TERMS.md#zh-t12) · [图解 · Visual guide](../../GUIDE.md#f12)

# 论文阅读 · 图解与专业术语 (39)

[设计与偏差](#zh-g1) · [统计推断](#zh-g2) · [证据综合](#zh-g3)

![估计值3分，区间0.4到5.6分。区间排除了零，但跨过假设的5分实用门槛。](guide.svg)

估计值3分，区间0.4到5.6分。区间排除了零，但跨过假设的5分实用门槛。　[置信区间](README.md#zh-x04)

先点分组，再按术语找练习。初阶从例子入手，中阶指定操作，高阶要求判断与取舍。复制任意一档时换成自己的材料。

延伸阅读　[Cochrane · Bias](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-08) · [Cochrane · Meta-analysis](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-10) · [Penn State · Tests](https://online.stat.psu.edu/stat415/Lesson10)

<a id="zh-g1"></a>

## 1　设计与偏差 · 13

**案例**　模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。

| 术语 | English | 通俗解释 |
| --- | --- | --- |
| [随机对照试验](#zh-p01) | Randomized controlled trial | 随机分配后比较结果 |
| [整群随机](#zh-p02) | Cluster randomization | 按现成群体随机分配 |
| [分配隐藏](#zh-p03) | Allocation concealment | 纳入前看不到下一分组 |
| [盲法](#zh-p04) | Blinding | 隐藏已分配组别 |
| [对照组](#zh-p05) | Control group | 提供比较基准的一组 |
| [干预污染](#zh-p06) | Contamination | 组间接触导致条件混入 |
| [失访](#zh-p07) | Loss to follow-up | 未能取得后续结果 |
| [意向性分析](#zh-p08) | Intention-to-treat analysis | 按最初分组分析 |
| [符合方案分析](#zh-p09) | Per-protocol analysis | 按预定依从规则分析 |
| [选择性报告](#zh-p10) | Selective reporting | 按结果选择公布内容 |
| [内部效度](#zh-p11) | Internal validity | 研究内因果判断可信度 |
| [分析单位](#zh-p12) | Unit of analysis | 进入统计比较的对象 |
| [组内相关系数](#zh-p13) | Intraclass correlation (ICC) | 同组观测相似程度 |

<a id="zh-check1"></a>

**专业核对**　240人来自8个班。需要核实分组与统计方法，并查20名缺测者属于哪些班。

<a id="zh-g2"></a>

## 2　统计推断 · 13

**案例**　模拟研究估计两组均值差3分，95%置信区间0.4至5.6，双侧p约0.024，预设显著性水平0.05。

| 术语 | English | 通俗解释 |
| --- | --- | --- |
| [零假设](#zh-p14) | Null hypothesis | 检验用的基准命题 |
| [备择假设](#zh-p15) | Alternative hypothesis | 与零假设相对的命题 |
| [显著性水平](#zh-p16) | Significance level | 事先设定的一类错误控制水平 |
| [p 值](#zh-p17) | p-value | 零假设及模型成立时同样或更极端结果的概率 |
| [一类错误](#zh-p18) | Type I error | 错误拒绝真的零假设 |
| [二类错误](#zh-p19) | Type II error | 未拒绝错误的零假设 |
| [统计功效](#zh-p20) | Power | 指定备择下拒绝零假设的概率 |
| [标准误](#zh-p21) | Standard error | 估计量抽样波动的尺度 |
| [多重比较](#zh-p22) | Multiple comparisons | 同时进行多项检验 |
| [邦费罗尼校正](#zh-p23) | Bonferroni correction | 按检验数分摊总体显著性水平 |
| [交互作用](#zh-p24) | Interaction | 一种效应随另一变量变化 |
| [非劣效界值](#zh-p25) | Noninferiority margin | 事前允许的最大损失 |
| [预测区间](#zh-p26) | Prediction interval | 预测未来观测的范围 |

<a id="zh-check2"></a>

**专业核对**　区间排除零，但跨过假设的5分实用门槛。两种标准会得到不同判断。

<a id="zh-g3"></a>

## 3　证据综合 · 13

**案例**　三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。

| 术语 | English | 通俗解释 |
| --- | --- | --- |
| [系统综述](#zh-p27) | Systematic review | 按预定问题和方法综合证据 |
| [纳入标准](#zh-p28) | Eligibility criteria | 文献进入综述的条件 |
| [检索式](#zh-p29) | Search strategy | 组合关键词的查询规则 |
| [文献去重](#zh-p30) | Deduplication | 识别重复记录 |
| [数据提取](#zh-p31) | Data extraction | 按统一表格摘录数据 |
| [偏倚风险](#zh-p32) | Risk of bias | 方法偏离真实结果的可能性 |
| [荟萃分析](#zh-p33) | Meta-analysis | 统计合并多项研究 |
| [逆方差加权](#zh-p34) | Inverse-variance weighting | 方差较小的估计权重较大 |
| [森林图](#zh-p35) | Forest plot | 各研究估计与区间的图 |
| [发表偏倚](#zh-p36) | Publication bias | 能否发表与结果有关 |
| [固定效应模型](#zh-p37) | Fixed-effect model | 此处假定共同真实效应 |
| [随机效应模型](#zh-p38) | Random-effects model | 允许研究间真实效应不同 |
| [漏斗图](#zh-p39) | Funnel plot | 效应与精度关系图 |

<a id="zh-check3"></a>

**专业核对**　三篇分差方向不完全一致，研究权重与量表可比性都需另行核实。

<a id="zh-p01"></a>

### 01　随机对照试验 · Randomized controlled trial

[English](#en-p01) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　随机分配后比较结果。

![随机对照试验示意图，随机分配后比较结果](figures/12-33.png)

**初阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
用「随机对照试验」做一个简单示范。
```

**中阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
围绕「随机对照试验」，核实分组方式。展示关键一步和预期结果。
```

**高阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
核实分组方式。列已知、未知和回查位置，区分班级与个人。
结合本例解释为什么这样用「随机对照试验」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　随机抽样与分配不同。 [核对本组案例](#zh-check1)

<a id="zh-p02"></a>

### 02　整群随机 · Cluster randomization

[English](#en-p02) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　按现成群体随机分配。

![整群随机示意图，按现成群体随机分配](figures/12-34.png)

**初阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
用「整群随机」做一个简单示范。
```

**中阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
围绕「整群随机」，指出只有八个班。展示关键一步和预期结果。
```

**高阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
指出只有八个班。列已知、未知和回查位置，区分班级与个人。
结合本例解释为什么这样用「整群随机」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　同班成绩可能相关。 [核对本组案例](#zh-check1)

<a id="zh-p03"></a>

### 03　分配隐藏 · Allocation concealment

[English](#en-p03) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　纳入前看不到下一分组。

![分配隐藏示意图，纳入前看不到下一分组](figures/12-35.png)

**初阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
用「分配隐藏」做一个简单示范。
```

**中阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
围绕「分配隐藏」，查谁知道分配表。展示关键一步和预期结果。
```

**高阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
查谁知道分配表。列已知、未知和回查位置，区分班级与个人。
结合本例解释为什么这样用「分配隐藏」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　防止预知影响招募。 [核对本组案例](#zh-check1)

<a id="zh-p04"></a>

### 04　盲法 · Blinding

[English](#en-p04) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　隐藏已分配组别。

![盲法示意图，隐藏已分配组别](figures/12-36.png)

**初阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
用「盲法」做一个简单示范。
```

**中阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
围绕「盲法」，查阅卷者是否知组。展示关键一步和预期结果。
```

**高阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
查阅卷者是否知组。列已知、未知和回查位置，区分班级与个人。
结合本例解释为什么这样用「盲法」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　预期可能影响打分。 [核对本组案例](#zh-check1)

<a id="zh-p05"></a>

### 05　对照组 · Control group

[English](#en-p05) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　提供比较基准的一组。

![对照组示意图，提供比较基准的一组](figures/12-37.png)

**初阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
用「对照组」做一个简单示范。
```

**中阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
围绕「对照组」，说明旧讲义条件。展示关键一步和预期结果。
```

**高阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
说明旧讲义条件。列已知、未知和回查位置，区分班级与个人。
结合本例解释为什么这样用「对照组」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　对照也可能有教学。 [核对本组案例](#zh-check1)

<a id="zh-p06"></a>

### 06　干预污染 · Contamination

[English](#en-p06) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　组间接触导致条件混入。

![干预污染示意图，组间接触导致条件混入](figures/12-38.png)

**初阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
用「干预污染」做一个简单示范。
```

**中阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
围绕「干预污染」，查跨班分享。展示关键一步和预期结果。
```

**高阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。查跨班分享。
列已知、未知和回查位置，区分班级与个人。
结合本例解释为什么这样用「干预污染」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　组间差异会被稀释。 [核对本组案例](#zh-check1)

<a id="zh-p07"></a>

### 07　失访 · Loss to follow-up

[English](#en-p07) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　未能取得后续结果。

![失访示意图，未能取得后续结果](figures/12-39.png)

**初阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
用「失访」做一个简单示范。
```

**中阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
围绕「失访」，索取各组缺测原因。展示关键一步和预期结果。
```

**高阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
索取各组缺测原因。列已知、未知和回查位置，区分班级与个人。
结合本例解释为什么这样用「失访」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　两组缺失可能不同。 [核对本组案例](#zh-check1)

<a id="zh-p08"></a>

### 08　意向性分析 · Intention-to-treat analysis

[English](#en-p08) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　按最初分组分析。

![意向性分析示意图，按最初分组分析](figures/12-40.png)

**初阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
用「意向性分析」做一个简单示范。
```

**中阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
围绕「意向性分析」，追踪换组及缺失处理。展示关键一步和预期结果。
```

**高阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
追踪换组及缺失处理。列已知、未知和回查位置，区分班级与个人。
结合本例解释为什么这样用「意向性分析」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　保持原比较框架。 [核对本组案例](#zh-check1)

<a id="zh-p09"></a>

### 09　符合方案分析 · Per-protocol analysis

[English](#en-p09) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　按预定依从规则分析。

![符合方案分析示意图，按预定依从规则分析](figures/12-41.png)

**初阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
用「符合方案分析」做一个简单示范。
```

**中阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
围绕「符合方案分析」，查排除条件。展示关键一步和预期结果。
```

**高阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。查排除条件。
列已知、未知和回查位置，区分班级与个人。
结合本例解释为什么这样用「符合方案分析」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　依从者可能本就不同。 [核对本组案例](#zh-check1)

<a id="zh-p10"></a>

### 10　选择性报告 · Selective reporting

[English](#en-p10) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　按结果选择公布内容。

![选择性报告示意图，按结果选择公布内容](figures/12-42.png)

**初阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
用「选择性报告」做一个简单示范。
```

**中阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
围绕「选择性报告」，比对计划与结果表。展示关键一步和预期结果。
```

**高阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
比对计划与结果表。列已知、未知和回查位置，区分班级与个人。
结合本例解释为什么这样用「选择性报告」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　未报指标可能改变解读。 [核对本组案例](#zh-check1)

<a id="zh-p11"></a>

### 11　内部效度 · Internal validity

[English](#en-p11) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　研究内因果判断可信度。

![内部效度示意图，研究内因果判断可信度](figures/12-43.png)

**初阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
用「内部效度」做一个简单示范。
```

**中阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
围绕「内部效度」，列两种替代解释。展示关键一步和预期结果。
```

**高阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
列两种替代解释。列已知、未知和回查位置，区分班级与个人。
结合本例解释为什么这样用「内部效度」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　设计缺陷影响归因。 [核对本组案例](#zh-check1)

<a id="zh-p12"></a>

### 12　分析单位 · Unit of analysis

[English](#en-p12) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　进入统计比较的对象。

![分析单位示意图，进入统计比较的对象](figures/12-44.png)

**初阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
用「分析单位」做一个简单示范。
```

**中阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
围绕「分析单位」，检查是否考虑班级聚集。展示关键一步和预期结果。
```

**高阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
检查是否考虑班级聚集。列已知、未知和回查位置，区分班级与个人。
结合本例解释为什么这样用「分析单位」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　忽略关联会误估精度。 [核对本组案例](#zh-check1)

<a id="zh-p13"></a>

### 13　组内相关系数 · Intraclass correlation (ICC)

[English](#en-p13) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　同组观测相似程度。

![组内相关系数示意图，同组观测相似程度](figures/12-45.png)

**初阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
用「组内相关系数」做一个简单示范。
```

**中阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
围绕「组内相关系数」，索取班内相关估计。展示关键一步和预期结果。
```

**高阶**

```text
模拟论文按班随机分配8班共240人使用新旧讲义，20人缺后测。
索取班内相关估计。列已知、未知和回查位置，区分班级与个人。
结合本例解释为什么这样用「组内相关系数」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　样本有效信息受影响。 [核对本组案例](#zh-check1)

<a id="zh-p14"></a>

### 14　零假设 · Null hypothesis

[English](#en-p14) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　检验用的基准命题。

![零假设示意图，检验用的基准命题](figures/12-46.png)

**初阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。用「零假设」做一个简单示范。
```

**中阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。围绕「零假设」，
写出均值差为零。展示关键一步和预期结果。
```

**高阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。写出均值差为零。
写读者版解释和一个容易误读的说法，未报的检验细节不补造。
结合本例解释为什么这样用「零假设」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　确定比较基准。 [核对本组案例](#zh-check2)

<a id="zh-p15"></a>

### 15　备择假设 · Alternative hypothesis

[English](#en-p15) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　与零假设相对的命题。

![备择假设示意图，与零假设相对的命题](figures/12-47.png)

**初阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。用「备择假设」做一个简单示范。
```

**中阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。围绕「备择假设」，
写出双侧差异。展示关键一步和预期结果。
```

**高阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。写出双侧差异。
写读者版解释和一个容易误读的说法，未报的检验细节不补造。
结合本例解释为什么这样用「备择假设」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　方向决定检验范围。 [核对本组案例](#zh-check2)

<a id="zh-p16"></a>

### 16　显著性水平 · Significance level

[English](#en-p16) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　事先设定的一类错误控制水平。

![显著性水平示意图，事先设定的一类错误控制水平](figures/12-48.png)

**初阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。
用「显著性水平」做一个简单示范。
```

**中阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。围绕「显著性水平」，
对照0.05。展示关键一步和预期结果。
```

**高阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。对照0.05。
写读者版解释和一个容易误读的说法，未报的检验细节不补造。
结合本例解释为什么这样用「显著性水平」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　事后挑阈值会扭曲判断。 [核对本组案例](#zh-check2)

<a id="zh-p17"></a>

### 17　p 值 · p-value

[English](#en-p17) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　零假设及模型成立时同样或更极端结果的概率。

![p 值示意图，零假设及模型成立时同样或更极端结果的概率](figures/12-49.png)

**初阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。用「p 值」做一个简单示范。
```

**中阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。围绕「p 值」，
纠正零假设为真的概率说法。展示关键一步和预期结果。
```

**高阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。纠正零假设为真的概率说法。
写读者版解释和一个容易误读的说法，未报的检验细节不补造。
结合本例解释为什么这样用「p 值」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　条件方向相反。 [核对本组案例](#zh-check2)

<a id="zh-p18"></a>

### 18　一类错误 · Type I error

[English](#en-p18) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　错误拒绝真的零假设。

![一类错误示意图，错误拒绝真的零假设](figures/12-50.png)

**初阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。用「一类错误」做一个简单示范。
```

**中阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。围绕「一类错误」，
描述误报情形。展示关键一步和预期结果。
```

**高阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。描述误报情形。
写读者版解释和一个容易误读的说法，未报的检验细节不补造。
结合本例解释为什么这样用「一类错误」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　单次真相未知。 [核对本组案例](#zh-check2)

<a id="zh-p19"></a>

### 19　二类错误 · Type II error

[English](#en-p19) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　未拒绝错误的零假设。

![二类错误示意图，未拒绝错误的零假设](figures/12-51.png)

**初阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。用「二类错误」做一个简单示范。
```

**中阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。围绕「二类错误」，
假设有真差异却未检出。展示关键一步和预期结果。
```

**高阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。假设有真差异却未检出。
写读者版解释和一个容易误读的说法，未报的检验细节不补造。
结合本例解释为什么这样用「二类错误」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　未检出未必无差异。 [核对本组案例](#zh-check2)

<a id="zh-p20"></a>

### 20　统计功效 · Power

[English](#en-p20) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　指定备择下拒绝零假设的概率。

![统计功效示意图，指定备择下拒绝零假设的概率](figures/12-52.png)

**初阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。用「统计功效」做一个简单示范。
```

**中阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。围绕「统计功效」，
列设计所需效应和波动。展示关键一步和预期结果。
```

**高阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。列设计所需效应和波动。
写读者版解释和一个容易误读的说法，未报的检验细节不补造。
结合本例解释为什么这样用「统计功效」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　功效随假定效应变化。 [核对本组案例](#zh-check2)

<a id="zh-p21"></a>

### 21　标准误 · Standard error

[English](#en-p21) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　估计量抽样波动的尺度。

![标准误示意图，估计量抽样波动的尺度](figures/12-53.png)

**初阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。用「标准误」做一个简单示范。
```

**中阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。围绕「标准误」，
区分学生分数离散度。展示关键一步和预期结果。
```

**高阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。区分学生分数离散度。
写读者版解释和一个容易误读的说法，未报的检验细节不补造。
结合本例解释为什么这样用「标准误」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　精度与个体差异不同。 [核对本组案例](#zh-check2)

<a id="zh-p22"></a>

### 22　多重比较 · Multiple comparisons

[English](#en-p22) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　同时进行多项检验。

![多重比较示意图，同时进行多项检验](figures/12-54.png)

**初阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。用「多重比较」做一个简单示范。
```

**中阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。围绕「多重比较」，
询问检验总数。展示关键一步和预期结果。
```

**高阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。询问检验总数。
写读者版解释和一个容易误读的说法，未报的检验细节不补造。
结合本例解释为什么这样用「多重比较」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　重复检验增加误报机会。 [核对本组案例](#zh-check2)

<a id="zh-p23"></a>

### 23　邦费罗尼校正 · Bonferroni correction

[English](#en-p23) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　按检验数分摊总体显著性水平。

![邦费罗尼校正示意图，按检验数分摊总体显著性水平](figures/12-55.png)

**初阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。
用「邦费罗尼校正」做一个简单示范。
```

**中阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。围绕「邦费罗尼校正」，
假设五次检验重判。展示关键一步和预期结果。
```

**高阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。假设五次检验重判。
写读者版解释和一个容易误读的说法，未报的检验细节不补造。
结合本例解释为什么这样用「邦费罗尼校正」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　控制整组误报风险。 [核对本组案例](#zh-check2)

<a id="zh-p24"></a>

### 24　交互作用 · Interaction

[English](#en-p24) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　一种效应随另一变量变化。

![交互作用示意图，一种效应随另一变量变化](figures/12-56.png)

**初阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。用「交互作用」做一个简单示范。
```

**中阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。围绕「交互作用」，
索取分年级交互检验。展示关键一步和预期结果。
```

**高阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。索取分年级交互检验。
写读者版解释和一个容易误读的说法，未报的检验细节不补造。
结合本例解释为什么这样用「交互作用」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　两组显著性不同不足为证。 [核对本组案例](#zh-check2)

<a id="zh-p25"></a>

### 25　非劣效界值 · Noninferiority margin

[English](#en-p25) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　事前允许的最大损失。

![非劣效界值示意图，事前允许的最大损失](figures/12-57.png)

**初阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。
用「非劣效界值」做一个简单示范。
```

**中阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。围绕「非劣效界值」，
询问差值方向和预定界值。展示关键一步和预期结果。
```

**高阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。询问差值方向和预定界值。
写读者版解释和一个容易误读的说法，未报的检验细节不补造。
结合本例解释为什么这样用「非劣效界值」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　不能事后改研究目的。 [核对本组案例](#zh-check2)

<a id="zh-p26"></a>

### 26　预测区间 · Prediction interval

[English](#en-p26) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　预测未来观测的范围。

![预测区间示意图，预测未来观测的范围](figures/12-58.png)

**初阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。用「预测区间」做一个简单示范。
```

**中阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。围绕「预测区间」，
说明预测个体还缺什么。展示关键一步和预期结果。
```

**高阶**

```text
模拟研究估计两组均值差3分，95%置信区间0.4至5.6，
双侧p约0.024，预设显著性水平0.05。说明预测个体还缺什么。
写读者版解释和一个容易误读的说法，未报的检验细节不补造。
结合本例解释为什么这样用「预测区间」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　均值区间不能代替个体预测。 [核对本组案例](#zh-check2)

<a id="zh-p27"></a>

### 27　系统综述 · Systematic review

[English](#en-p27) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　按预定问题和方法综合证据。

![系统综述示意图，按预定问题和方法综合证据](figures/12-59.png)

**初阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。
用「系统综述」做一个简单示范。
```

**中阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。围绕「系统综述」，
查检索和筛选策略。展示关键一步和预期结果。
```

**高阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。查检索和筛选策略。
列可做的描述与暂不能做的合并，给出补查清单。
结合本例解释为什么这样用「系统综述」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　三篇未必覆盖全体。 [核对本组案例](#zh-check3)

<a id="zh-p28"></a>

### 28　纳入标准 · Eligibility criteria

[English](#en-p28) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　文献进入综述的条件。

![纳入标准示意图，文献进入综述的条件](figures/12-60.png)

**初阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。
用「纳入标准」做一个简单示范。
```

**中阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。围绕「纳入标准」，
先限定年级与结局。展示关键一步和预期结果。
```

**高阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。先限定年级与结局。
列可做的描述与暂不能做的合并，给出补查清单。
结合本例解释为什么这样用「纳入标准」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　避免按结果挑论文。 [核对本组案例](#zh-check3)

<a id="zh-p29"></a>

### 29　检索式 · Search strategy

[English](#en-p29) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　组合关键词的查询规则。

![检索式示意图，组合关键词的查询规则](figures/12-61.png)

**初阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。
用「检索式」做一个简单示范。
```

**中阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。围绕「检索式」，
列讲义同义词。展示关键一步和预期结果。
```

**高阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。列讲义同义词。
列可做的描述与暂不能做的合并，给出补查清单。
结合本例解释为什么这样用「检索式」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　不同作者用词不同。 [核对本组案例](#zh-check3)

<a id="zh-p30"></a>

### 30　文献去重 · Deduplication

[English](#en-p30) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　识别重复记录。

![文献去重示意图，识别重复记录](figures/12-62.png)

**初阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。
用「文献去重」做一个简单示范。
```

**中阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。围绕「文献去重」，
核对题名和标识。展示关键一步和预期结果。
```

**高阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。核对题名和标识。
列可做的描述与暂不能做的合并，给出补查清单。
结合本例解释为什么这样用「文献去重」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　防止重复筛选。 [核对本组案例](#zh-check3)

<a id="zh-p31"></a>

### 31　数据提取 · Data extraction

[English](#en-p31) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　按统一表格摘录数据。

![数据提取示意图，按统一表格摘录数据](figures/12-63.png)

**初阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。
用「数据提取」做一个简单示范。
```

**中阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。围绕「数据提取」，
记录分差方向与页码。展示关键一步和预期结果。
```

**高阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。
记录分差方向与页码。列可做的描述与暂不能做的合并，给出补查清单。
结合本例解释为什么这样用「数据提取」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　反向量表会颠倒结论。 [核对本组案例](#zh-check3)

<a id="zh-p32"></a>

### 32　偏倚风险 · Risk of bias

[English](#en-p32) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　方法偏离真实结果的可能性。

![偏倚风险示意图，方法偏离真实结果的可能性](figures/12-64.png)

**初阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。
用「偏倚风险」做一个简单示范。
```

**中阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。围绕「偏倚风险」，
逐篇查缺测处理。展示关键一步和预期结果。
```

**高阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。逐篇查缺测处理。
列可做的描述与暂不能做的合并，给出补查清单。
结合本例解释为什么这样用「偏倚风险」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　数量无法抵消系统误差。 [核对本组案例](#zh-check3)

<a id="zh-p33"></a>

### 33　荟萃分析 · Meta-analysis

[English](#en-p33) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　统计合并多项研究。

![荟萃分析示意图，统计合并多项研究](figures/12-65.png)

**初阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。
用「荟萃分析」做一个简单示范。
```

**中阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。围绕「荟萃分析」，
先查尺度与方差。展示关键一步和预期结果。
```

**高阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。先查尺度与方差。
列可做的描述与暂不能做的合并，给出补查清单。
结合本例解释为什么这样用「荟萃分析」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　简单平均会忽略精度。 [核对本组案例](#zh-check3)

<a id="zh-p34"></a>

### 34　逆方差加权 · Inverse-variance weighting

[English](#en-p34) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　方差较小的估计权重较大。

![逆方差加权示意图，方差较小的估计权重较大](figures/12-66.png)

**初阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。
用「逆方差加权」做一个简单示范。
```

**中阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。
围绕「逆方差加权」，列计算所缺方差。展示关键一步和预期结果。
```

**高阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。列计算所缺方差。
列可做的描述与暂不能做的合并，给出补查清单。
结合本例解释为什么这样用「逆方差加权」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　精度决定贡献。 [核对本组案例](#zh-check3)

<a id="zh-p35"></a>

### 35　森林图 · Forest plot

[English](#en-p35) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　各研究估计与区间的图。

![森林图示意图，各研究估计与区间的图](figures/12-67.png)

**初阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。
用「森林图」做一个简单示范。
```

**中阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。围绕「森林图」，
只画已有点估计。展示关键一步和预期结果。
```

**高阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。只画已有点估计。
列可做的描述与暂不能做的合并，给出补查清单。
结合本例解释为什么这样用「森林图」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　不能捏造误差线。 [核对本组案例](#zh-check3)

<a id="zh-p36"></a>

### 36　发表偏倚 · Publication bias

[English](#en-p36) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　能否发表与结果有关。

![发表偏倚示意图，能否发表与结果有关](figures/12-68.png)

**初阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。
用「发表偏倚」做一个简单示范。
```

**中阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。围绕「发表偏倚」，
补查未发表研究。展示关键一步和预期结果。
```

**高阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。补查未发表研究。
列可做的描述与暂不能做的合并，给出补查清单。
结合本例解释为什么这样用「发表偏倚」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　可见结果可能偏向正面。 [核对本组案例](#zh-check3)

<a id="zh-p37"></a>

### 37　固定效应模型 · Fixed-effect model

[English](#en-p37) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　此处假定共同真实效应。

![固定效应模型示意图，此处假定共同真实效应](figures/12-69.png)

**初阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。
用「固定效应模型」做一个简单示范。
```

**中阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。
围绕「固定效应模型」，核对共同效应假设。展示关键一步和预期结果。
```

**高阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。核对共同效应假设。
列可做的描述与暂不能做的合并，给出补查清单。
结合本例解释为什么这样用「固定效应模型」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　不同教学情境可能不符。 [核对本组案例](#zh-check3)

<a id="zh-p38"></a>

### 38　随机效应模型 · Random-effects model

[English](#en-p38) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　允许研究间真实效应不同。

![随机效应模型示意图，允许研究间真实效应不同](figures/12-70.png)

**初阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。
用「随机效应模型」做一个简单示范。
```

**中阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。
围绕「随机效应模型」，说明研究间方差作用。展示关键一步和预期结果。
```

**高阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。
说明研究间方差作用。列可做的描述与暂不能做的合并，给出补查清单。
结合本例解释为什么这样用「随机效应模型」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　总体平均可能掩盖差别。 [核对本组案例](#zh-check3)

<a id="zh-p39"></a>

### 39　漏斗图 · Funnel plot

[English](#en-p39) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　效应与精度关系图。

![漏斗图示意图，效应与精度关系图](figures/12-71.png)

**初阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。
用「漏斗图」做一个简单示范。
```

**中阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。围绕「漏斗图」，
说明仅三篇的局限。展示关键一步和预期结果。
```

**高阶**

```text
三篇讲义研究报告分差2、4、负1，缺方差和完整检索记录。说明仅三篇的局限。
列可做的描述与暂不能做的合并，给出补查清单。
结合本例解释为什么这样用「漏斗图」，再给出一个做法需要改变的条件。
```

**研究者为什么这样做**　不对称不能单独证明偏倚。 [核对本组案例](#zh-check3)

[English](#english) · [论文阅读](README.md#zh) · [TERMS](../../TERMS.md#zh-t12) · [图解 · Visual guide](../../GUIDE.md#f12)

---

<a id="english"></a>

[简体中文](#zh) · [Reading papers](README.md#english) · [TERMS](../../TERMS.md#en-t12) · [图解 · Visual guide](../../GUIDE.md#f12)

# Reading papers · Illustrated terms (39)

[Design and bias](#en-g1) · [Statistical inference](#en-g2) · [Evidence synthesis](#en-g3)

![The estimate is 3 points, with an interval of 0.4 to 5.6. It excludes zero but crosses a proposed five-point target.](guide.svg)

The estimate is 3 points, with an interval of 0.4 to 5.6. It excludes zero but crosses a proposed five-point target.　[Confidence interval](README.md#en-x04)

Choose a group and a term. Start with an example, specify the operation, then ask for a decision and its limits. Replace the practice material with your own.

Further reading　[Cochrane · Bias](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-08) · [Cochrane · Meta-analysis](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-10) · [Penn State · Tests](https://online.stat.psu.edu/stat415/Lesson10)

<a id="en-g1"></a>

## 1　Design and bias · 13

**Practice case**　Mock paper randomizes eight classes totaling 240 learners to new or old notes. Twenty miss the post-test.

| Term | 中文 | Plain meaning |
| --- | --- | --- |
| [Randomized controlled trial](#en-p01) | 随机对照试验 | Comparison after random assignment |
| [Cluster randomization](#en-p02) | 整群随机 | Randomizing intact groups |
| [Allocation concealment](#en-p03) | 分配隐藏 | Concealing upcoming assignment at enrollment |
| [Blinding](#en-p04) | 盲法 | Masking assigned groups |
| [Control group](#en-p05) | 对照组 | Reference group |
| [Contamination](#en-p06) | 干预污染 | Exposure leaking across groups |
| [Loss to follow-up](#en-p07) | 失访 | Missing follow-up observations |
| [Intention-to-treat analysis](#en-p08) | 意向性分析 | Analysis by original assignment |
| [Per-protocol analysis](#en-p09) | 符合方案分析 | Analysis under protocol adherence criteria |
| [Selective reporting](#en-p10) | 选择性报告 | Choosing what to report based on results |
| [Internal validity](#en-p11) | 内部效度 | Credibility of within-study causal inference |
| [Unit of analysis](#en-p12) | 分析单位 | Entity entering the analysis |
| [Intraclass correlation (ICC)](#en-p13) | 组内相关系数 | Similarity within clusters |

<a id="en-check1"></a>

**Case check**　The 240 learners share eight classes. Check assignment, clustering and the 20 missing outcomes.

<a id="en-g2"></a>

## 2　Statistical inference · 13

**Practice case**　Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024, prespecified alpha 0.05.

| Term | 中文 | Plain meaning |
| --- | --- | --- |
| [Null hypothesis](#en-p14) | 零假设 | Reference hypothesis for testing |
| [Alternative hypothesis](#en-p15) | 备择假设 | Competing statistical proposition |
| [Significance level](#en-p16) | 显著性水平 | Prespecified type I error level |
| [p-value](#en-p17) | p 值 | Probability of a result at least as extreme under the null model |
| [Type I error](#en-p18) | 一类错误 | Rejecting a true null |
| [Type II error](#en-p19) | 二类错误 | Failing to reject a false null |
| [Power](#en-p20) | 统计功效 | Rejection probability under a specified alternative |
| [Standard error](#en-p21) | 标准误 | Sampling variability of an estimate |
| [Multiple comparisons](#en-p22) | 多重比较 | Testing several contrasts |
| [Bonferroni correction](#en-p23) | 邦费罗尼校正 | Dividing family alpha by test count |
| [Interaction](#en-p24) | 交互作用 | Effect varying by another variable |
| [Noninferiority margin](#en-p25) | 非劣效界值 | Prespecified maximum acceptable loss |
| [Prediction interval](#en-p26) | 预测区间 | Interval for a future observation |

<a id="en-check2"></a>

**Case check**　The interval excludes zero but straddles a hypothetical five-point practical threshold.

<a id="en-g3"></a>

## 3　Evidence synthesis · 13

**Practice case**　Three studies report gains of 2, 4 and minus 1 with missing variances and search history.

| Term | 中文 | Plain meaning |
| --- | --- | --- |
| [Systematic review](#en-p27) | 系统综述 | Protocol-driven evidence synthesis |
| [Eligibility criteria](#en-p28) | 纳入标准 | Rules for study inclusion |
| [Search strategy](#en-p29) | 检索式 | Structured search terms |
| [Deduplication](#en-p30) | 文献去重 | Detecting duplicate records |
| [Data extraction](#en-p31) | 数据提取 | Structured collection of study values |
| [Risk of bias](#en-p32) | 偏倚风险 | Potential systematic distortion |
| [Meta-analysis](#en-p33) | 荟萃分析 | Statistical pooling of studies |
| [Inverse-variance weighting](#en-p34) | 逆方差加权 | More precise estimates get more weight |
| [Forest plot](#en-p35) | 森林图 | Study estimates with intervals |
| [Publication bias](#en-p36) | 发表偏倚 | Publication depends on results |
| [Fixed-effect model](#en-p37) | 固定效应模型 | Here assuming a shared true effect |
| [Random-effects model](#en-p38) | 随机效应模型 | Allows varying true effects |
| [Funnel plot](#en-p39) | 漏斗图 | Effect versus precision plot |

<a id="en-check3"></a>

**Case check**　The three estimates differ in sign. Verify weights and comparable scales.

<a id="en-p01"></a>

### 01　Randomized controlled trial · 随机对照试验

[中文](#zh-p01) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Comparison after random assignment.

![Randomized controlled trial — Comparison after random assignment](figures/12-33.png)

**Beginner**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Give a simple example of “Randomized
controlled trial” here.
```

**Intermediate**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Focus on “Randomized controlled trial”.
Verify assignment. Show the key step and its result.
```

**Advanced**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Verify assignment. List facts, gaps and
where to check. Separate classes from individuals. Explain the choice of
“Randomized controlled trial” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Sampling differs from assignment. [Check this case](#en-check1)

<a id="en-p02"></a>

### 02　Cluster randomization · 整群随机

[中文](#zh-p02) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Randomizing intact groups.

![Cluster randomization — Randomizing intact groups](figures/12-34.png)

**Beginner**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Give a simple example of “Cluster
randomization” here.
```

**Intermediate**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Focus on “Cluster randomization”. Count
eight clusters. Show the key step and its result.
```

**Advanced**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Count eight clusters. List facts, gaps and
where to check. Separate classes from individuals. Explain the choice of
“Cluster randomization” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Classmates may correlate. [Check this case](#en-check1)

<a id="en-p03"></a>

### 03　Allocation concealment · 分配隐藏

[中文](#zh-p03) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Concealing upcoming assignment at enrollment.

![Allocation concealment — Concealing upcoming assignment at enrollment](figures/12-35.png)

**Beginner**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Give a simple example of “Allocation
concealment” here.
```

**Intermediate**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Focus on “Allocation concealment”. Check
sequence access. Show the key step and its result.
```

**Advanced**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Check sequence access. List facts, gaps
and where to check. Separate classes from individuals. Explain the choice of
“Allocation concealment” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Foreknowledge can influence enrollment. [Check this case](#en-check1)

<a id="en-p04"></a>

### 04　Blinding · 盲法

[中文](#zh-p04) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Masking assigned groups.

![Blinding — Masking assigned groups](figures/12-36.png)

**Beginner**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Give a simple example of “Blinding” here.
```

**Intermediate**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Focus on “Blinding”. Check grader
awareness. Show the key step and its result.
```

**Advanced**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Check grader awareness. List facts, gaps
and where to check. Separate classes from individuals. Explain the choice of
“Blinding” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Expectations may influence grading. [Check this case](#en-check1)

<a id="en-p05"></a>

### 05　Control group · 对照组

[中文](#zh-p05) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Reference group.

![Control group — Reference group](figures/12-37.png)

**Beginner**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Give a simple example of “Control group”
here.
```

**Intermediate**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Focus on “Control group”. Describe old
notes. Show the key step and its result.
```

**Advanced**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Describe old notes. List facts, gaps and
where to check. Separate classes from individuals. Explain the choice of
“Control group” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Controls may receive instruction. [Check this case](#en-check1)

<a id="en-p06"></a>

### 06　Contamination · 干预污染

[中文](#zh-p06) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Exposure leaking across groups.

![Contamination — Exposure leaking across groups](figures/12-38.png)

**Beginner**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Give a simple example of “Contamination”
here.
```

**Intermediate**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Focus on “Contamination”. Check sharing
across classes. Show the key step and its result.
```

**Advanced**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Check sharing across classes. List facts,
gaps and where to check. Separate classes from individuals. Explain the
choice of “Contamination” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Leakage can dilute differences. [Check this case](#en-check1)

<a id="en-p07"></a>

### 07　Loss to follow-up · 失访

[中文](#zh-p07) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Missing follow-up observations.

![Loss to follow-up — Missing follow-up observations](figures/12-39.png)

**Beginner**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Give a simple example of “Loss to
follow-up” here.
```

**Intermediate**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Focus on “Loss to follow-up”. Request
reasons by arm. Show the key step and its result.
```

**Advanced**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Request reasons by arm. List facts, gaps
and where to check. Separate classes from individuals. Explain the choice of
“Loss to follow-up” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Missingness may differ. [Check this case](#en-check1)

<a id="en-p08"></a>

### 08　Intention-to-treat analysis · 意向性分析

[中文](#zh-p08) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Analysis by original assignment.

![Intention-to-treat analysis — Analysis by original assignment](figures/12-40.png)

**Beginner**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Give a simple example of
“Intention-to-treat analysis” here.
```

**Intermediate**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Focus on “Intention-to-treat analysis”.
Trace switching and missing data. Show the key step and its result.
```

**Advanced**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Trace switching and missing data. List
facts, gaps and where to check. Separate classes from individuals. Explain
the choice of “Intention-to-treat analysis” and show where this rule could
fail.
```

**Professional reasoning · Researcher**　Preserves assignment contrast. [Check this case](#en-check1)

<a id="en-p09"></a>

### 09　Per-protocol analysis · 符合方案分析

[中文](#zh-p09) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Analysis under protocol adherence criteria.

![Per-protocol analysis — Analysis under protocol adherence criteria](figures/12-41.png)

**Beginner**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Give a simple example of “Per-protocol
analysis” here.
```

**Intermediate**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Focus on “Per-protocol analysis”. Examine
exclusions. Show the key step and its result.
```

**Advanced**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Examine exclusions. List facts, gaps and
where to check. Separate classes from individuals. Explain the choice of
“Per-protocol analysis” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Adherers may differ initially. [Check this case](#en-check1)

<a id="en-p10"></a>

### 10　Selective reporting · 选择性报告

[中文](#zh-p10) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Choosing what to report based on results.

![Selective reporting — Choosing what to report based on results](figures/12-42.png)

**Beginner**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Give a simple example of “Selective
reporting” here.
```

**Intermediate**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Focus on “Selective reporting”. Compare
protocol and tables. Show the key step and its result.
```

**Advanced**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Compare protocol and tables. List facts,
gaps and where to check. Separate classes from individuals. Explain the
choice of “Selective reporting” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Omissions may change interpretation. [Check this case](#en-check1)

<a id="en-p11"></a>

### 11　Internal validity · 内部效度

[中文](#zh-p11) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Credibility of within-study causal inference.

![Internal validity — Credibility of within-study causal inference](figures/12-43.png)

**Beginner**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Give a simple example of “Internal
validity” here.
```

**Intermediate**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Focus on “Internal validity”. List
alternative explanations. Show the key step and its result.
```

**Advanced**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. List alternative explanations. List facts,
gaps and where to check. Separate classes from individuals. Explain the
choice of “Internal validity” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Design flaws limit attribution. [Check this case](#en-check1)

<a id="en-p12"></a>

### 12　Unit of analysis · 分析单位

[中文](#zh-p12) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Entity entering the analysis.

![Unit of analysis — Entity entering the analysis](figures/12-44.png)

**Beginner**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Give a simple example of “Unit of
analysis” here.
```

**Intermediate**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Focus on “Unit of analysis”. Check
clustering adjustment. Show the key step and its result.
```

**Advanced**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Check clustering adjustment. List facts,
gaps and where to check. Separate classes from individuals. Explain the
choice of “Unit of analysis” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Dependence affects precision. [Check this case](#en-check1)

<a id="en-p13"></a>

### 13　Intraclass correlation (ICC) · 组内相关系数

[中文](#zh-p13) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Similarity within clusters.

![Intraclass correlation (ICC) — Similarity within clusters](figures/12-45.png)

**Beginner**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Give a simple example of “Intraclass
correlation (ICC)” here.
```

**Intermediate**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Focus on “Intraclass correlation (ICC)”.
Request class-level ICC. Show the key step and its result.
```

**Advanced**

```text
Mock paper randomizes eight classes totaling 240 learners to new or old
notes. Twenty miss the post-test. Request class-level ICC. List facts, gaps
and where to check. Separate classes from individuals. Explain the choice of
“Intraclass correlation (ICC)” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Clustering affects effective information. [Check this case](#en-check1)

<a id="en-p14"></a>

### 14　Null hypothesis · 零假设

[中文](#zh-p14) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Reference hypothesis for testing.

![Null hypothesis — Reference hypothesis for testing](figures/12-46.png)

**Beginner**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Give a simple example of “Null hypothesis” here.
```

**Intermediate**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Focus on “Null hypothesis”. State zero mean
difference. Show the key step and its result.
```

**Advanced**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. State zero mean difference. Provide a plain reading
and correct one misconception without inventing test details. Explain the
choice of “Null hypothesis” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Defines the comparison. [Check this case](#en-check2)

<a id="en-p15"></a>

### 15　Alternative hypothesis · 备择假设

[中文](#zh-p15) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Competing statistical proposition.

![Alternative hypothesis — Competing statistical proposition](figures/12-47.png)

**Beginner**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Give a simple example of “Alternative hypothesis”
here.
```

**Intermediate**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Focus on “Alternative hypothesis”. State a
two-sided alternative. Show the key step and its result.
```

**Advanced**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. State a two-sided alternative. Provide a plain
reading and correct one misconception without inventing test details.
Explain the choice of “Alternative hypothesis” and show where this rule
could fail.
```

**Professional reasoning · Researcher**　Direction sets the tails. [Check this case](#en-check2)

<a id="en-p16"></a>

### 16　Significance level · 显著性水平

[中文](#zh-p16) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Prespecified type I error level.

![Significance level — Prespecified type I error level](figures/12-48.png)

**Beginner**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Give a simple example of “Significance level” here.
```

**Intermediate**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Focus on “Significance level”. Compare with 0.05.
Show the key step and its result.
```

**Advanced**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Compare with 0.05. Provide a plain reading and
correct one misconception without inventing test details. Explain the choice
of “Significance level” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Post hoc cutoffs bias decisions. [Check this case](#en-check2)

<a id="en-p17"></a>

### 17　p-value · p 值

[中文](#zh-p17) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Probability of a result at least as extreme under the null model.

![p-value — Probability of a result at least as extreme under the null model](figures/12-49.png)

**Beginner**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Give a simple example of “p-value” here.
```

**Intermediate**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Focus on “p-value”. Correct a posterior-probability
reading. Show the key step and its result.
```

**Advanced**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Correct a posterior-probability reading. Provide a
plain reading and correct one misconception without inventing test details.
Explain the choice of “p-value” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Conditioning is reversed. [Check this case](#en-check2)

<a id="en-p18"></a>

### 18　Type I error · 一类错误

[中文](#zh-p18) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Rejecting a true null.

![Type I error — Rejecting a true null](figures/12-50.png)

**Beginner**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Give a simple example of “Type I error” here.
```

**Intermediate**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Focus on “Type I error”. Describe false detection.
Show the key step and its result.
```

**Advanced**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Describe false detection. Provide a plain reading
and correct one misconception without inventing test details. Explain the
choice of “Type I error” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Truth remains unknown. [Check this case](#en-check2)

<a id="en-p19"></a>

### 19　Type II error · 二类错误

[中文](#zh-p19) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Failing to reject a false null.

![Type II error — Failing to reject a false null](figures/12-51.png)

**Beginner**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Give a simple example of “Type II error” here.
```

**Intermediate**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Focus on “Type II error”. Suppose a real
difference. Show the key step and its result.
```

**Advanced**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Suppose a real difference. Provide a plain reading
and correct one misconception without inventing test details. Explain the
choice of “Type II error” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Non-detection need not mean equality. [Check this case](#en-check2)

<a id="en-p20"></a>

### 20　Power · 统计功效

[中文](#zh-p20) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Rejection probability under a specified alternative.

![Power — Rejection probability under a specified alternative](figures/12-52.png)

**Beginner**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Give a simple example of “Power” here.
```

**Intermediate**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Focus on “Power”. List target effect and
variability. Show the key step and its result.
```

**Advanced**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. List target effect and variability. Provide a plain
reading and correct one misconception without inventing test details.
Explain the choice of “Power” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Power depends on effect size. [Check this case](#en-check2)

<a id="en-p21"></a>

### 21　Standard error · 标准误

[中文](#zh-p21) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Sampling variability of an estimate.

![Standard error — Sampling variability of an estimate](figures/12-53.png)

**Beginner**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Give a simple example of “Standard error” here.
```

**Intermediate**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Focus on “Standard error”. Distinguish student
spread. Show the key step and its result.
```

**Advanced**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Distinguish student spread. Provide a plain reading
and correct one misconception without inventing test details. Explain the
choice of “Standard error” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Precision differs from individual spread. [Check this case](#en-check2)

<a id="en-p22"></a>

### 22　Multiple comparisons · 多重比较

[中文](#zh-p22) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Testing several contrasts.

![Multiple comparisons — Testing several contrasts](figures/12-54.png)

**Beginner**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Give a simple example of “Multiple comparisons”
here.
```

**Intermediate**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Focus on “Multiple comparisons”. Ask number of
tests. Show the key step and its result.
```

**Advanced**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Ask number of tests. Provide a plain reading and
correct one misconception without inventing test details. Explain the choice
of “Multiple comparisons” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Repeated testing increases false alarms. [Check this case](#en-check2)

<a id="en-p23"></a>

### 23　Bonferroni correction · 邦费罗尼校正

[中文](#zh-p23) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Dividing family alpha by test count.

![Bonferroni correction — Dividing family alpha by test count](figures/12-55.png)

**Beginner**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Give a simple example of “Bonferroni correction”
here.
```

**Intermediate**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Focus on “Bonferroni correction”. Reassess for five
tests. Show the key step and its result.
```

**Advanced**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Reassess for five tests. Provide a plain reading
and correct one misconception without inventing test details. Explain the
choice of “Bonferroni correction” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Controls familywise error. [Check this case](#en-check2)

<a id="en-p24"></a>

### 24　Interaction · 交互作用

[中文](#zh-p24) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Effect varying by another variable.

![Interaction — Effect varying by another variable](figures/12-56.png)

**Beginner**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Give a simple example of “Interaction” here.
```

**Intermediate**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Focus on “Interaction”. Request a grade interaction
test. Show the key step and its result.
```

**Advanced**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Request a grade interaction test. Provide a plain
reading and correct one misconception without inventing test details.
Explain the choice of “Interaction” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Different significance calls are insufficient. [Check this case](#en-check2)

<a id="en-p25"></a>

### 25　Noninferiority margin · 非劣效界值

[中文](#zh-p25) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Prespecified maximum acceptable loss.

![Noninferiority margin — Prespecified maximum acceptable loss](figures/12-57.png)

**Beginner**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Give a simple example of “Noninferiority margin”
here.
```

**Intermediate**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Focus on “Noninferiority margin”. Ask contrast
direction and margin. Show the key step and its result.
```

**Advanced**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Ask contrast direction and margin. Provide a plain
reading and correct one misconception without inventing test details.
Explain the choice of “Noninferiority margin” and show where this rule could
fail.
```

**Professional reasoning · Researcher**　Retrofit changes the question. [Check this case](#en-check2)

<a id="en-p26"></a>

### 26　Prediction interval · 预测区间

[中文](#zh-p26) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Interval for a future observation.

![Prediction interval — Interval for a future observation](figures/12-58.png)

**Beginner**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Give a simple example of “Prediction interval”
here.
```

**Intermediate**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Focus on “Prediction interval”. Identify missing
prediction inputs. Show the key step and its result.
```

**Advanced**

```text
Mock mean difference 3 points, 95% CI 0.4 to 5.6, two-sided p about 0.024,
prespecified alpha 0.05. Identify missing prediction inputs. Provide a plain
reading and correct one misconception without inventing test details.
Explain the choice of “Prediction interval” and show where this rule could
fail.
```

**Professional reasoning · Researcher**　Mean uncertainty is not individual prediction. [Check this case](#en-check2)

<a id="en-p27"></a>

### 27　Systematic review · 系统综述

[中文](#zh-p27) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Protocol-driven evidence synthesis.

![Systematic review — Protocol-driven evidence synthesis](figures/12-59.png)

**Beginner**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Give a simple example of “Systematic review” here.
```

**Intermediate**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Focus on “Systematic review”. Check search and screening.
Show the key step and its result.
```

**Advanced**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Check search and screening. Separate description from
unsupported pooling and list retrieval needs. Explain the choice of
“Systematic review” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Three studies may be incomplete. [Check this case](#en-check3)

<a id="en-p28"></a>

### 28　Eligibility criteria · 纳入标准

[中文](#zh-p28) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Rules for study inclusion.

![Eligibility criteria — Rules for study inclusion](figures/12-60.png)

**Beginner**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Give a simple example of “Eligibility criteria” here.
```

**Intermediate**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Focus on “Eligibility criteria”. Specify grades and
outcomes. Show the key step and its result.
```

**Advanced**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Specify grades and outcomes. Separate description from
unsupported pooling and list retrieval needs. Explain the choice of
“Eligibility criteria” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Reduces outcome-driven selection. [Check this case](#en-check3)

<a id="en-p29"></a>

### 29　Search strategy · 检索式

[中文](#zh-p29) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Structured search terms.

![Search strategy — Structured search terms](figures/12-61.png)

**Beginner**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Give a simple example of “Search strategy” here.
```

**Intermediate**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Focus on “Search strategy”. List handout synonyms. Show the
key step and its result.
```

**Advanced**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. List handout synonyms. Separate description from unsupported
pooling and list retrieval needs. Explain the choice of “Search strategy”
and show where this rule could fail.
```

**Professional reasoning · Researcher**　Terminology varies. [Check this case](#en-check3)

<a id="en-p30"></a>

### 30　Deduplication · 文献去重

[中文](#zh-p30) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Detecting duplicate records.

![Deduplication — Detecting duplicate records](figures/12-62.png)

**Beginner**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Give a simple example of “Deduplication” here.
```

**Intermediate**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Focus on “Deduplication”. Check titles and IDs. Show the key
step and its result.
```

**Advanced**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Check titles and IDs. Separate description from unsupported
pooling and list retrieval needs. Explain the choice of “Deduplication” and
show where this rule could fail.
```

**Professional reasoning · Researcher**　Avoids screening duplicates. [Check this case](#en-check3)

<a id="en-p31"></a>

### 31　Data extraction · 数据提取

[中文](#zh-p31) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Structured collection of study values.

![Data extraction — Structured collection of study values](figures/12-63.png)

**Beginner**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Give a simple example of “Data extraction” here.
```

**Intermediate**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Focus on “Data extraction”. Record direction and page. Show
the key step and its result.
```

**Advanced**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Record direction and page. Separate description from
unsupported pooling and list retrieval needs. Explain the choice of “Data
extraction” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Reverse scales invert interpretation. [Check this case](#en-check3)

<a id="en-p32"></a>

### 32　Risk of bias · 偏倚风险

[中文](#zh-p32) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Potential systematic distortion.

![Risk of bias — Potential systematic distortion](figures/12-64.png)

**Beginner**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Give a simple example of “Risk of bias” here.
```

**Intermediate**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Focus on “Risk of bias”. Check missingness by paper. Show
the key step and its result.
```

**Advanced**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Check missingness by paper. Separate description from
unsupported pooling and list retrieval needs. Explain the choice of “Risk of
bias” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Volume cannot cancel systematic error. [Check this case](#en-check3)

<a id="en-p33"></a>

### 33　Meta-analysis · 荟萃分析

[中文](#zh-p33) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Statistical pooling of studies.

![Meta-analysis — Statistical pooling of studies](figures/12-65.png)

**Beginner**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Give a simple example of “Meta-analysis” here.
```

**Intermediate**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Focus on “Meta-analysis”. Check scale and variance. Show the
key step and its result.
```

**Advanced**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Check scale and variance. Separate description from
unsupported pooling and list retrieval needs. Explain the choice of
“Meta-analysis” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Simple means ignore precision. [Check this case](#en-check3)

<a id="en-p34"></a>

### 34　Inverse-variance weighting · 逆方差加权

[中文](#zh-p34) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　More precise estimates get more weight.

![Inverse-variance weighting — More precise estimates get more weight](figures/12-66.png)

**Beginner**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Give a simple example of “Inverse-variance weighting” here.
```

**Intermediate**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Focus on “Inverse-variance weighting”. List missing
variances. Show the key step and its result.
```

**Advanced**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. List missing variances. Separate description from
unsupported pooling and list retrieval needs. Explain the choice of
“Inverse-variance weighting” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Precision drives contribution. [Check this case](#en-check3)

<a id="en-p35"></a>

### 35　Forest plot · 森林图

[中文](#zh-p35) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Study estimates with intervals.

![Forest plot — Study estimates with intervals](figures/12-67.png)

**Beginner**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Give a simple example of “Forest plot” here.
```

**Intermediate**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Focus on “Forest plot”. Plot known points only. Show the key
step and its result.
```

**Advanced**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Plot known points only. Separate description from
unsupported pooling and list retrieval needs. Explain the choice of “Forest
plot” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Intervals require data. [Check this case](#en-check3)

<a id="en-p36"></a>

### 36　Publication bias · 发表偏倚

[中文](#zh-p36) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Publication depends on results.

![Publication bias — Publication depends on results](figures/12-68.png)

**Beginner**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Give a simple example of “Publication bias” here.
```

**Intermediate**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Focus on “Publication bias”. Seek unpublished studies. Show
the key step and its result.
```

**Advanced**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Seek unpublished studies. Separate description from
unsupported pooling and list retrieval needs. Explain the choice of
“Publication bias” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Visible findings may skew positive. [Check this case](#en-check3)

<a id="en-p37"></a>

### 37　Fixed-effect model · 固定效应模型

[中文](#zh-p37) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Here assuming a shared true effect.

![Fixed-effect model — Here assuming a shared true effect](figures/12-69.png)

**Beginner**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Give a simple example of “Fixed-effect model” here.
```

**Intermediate**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Focus on “Fixed-effect model”. Check common-effect
assumption. Show the key step and its result.
```

**Advanced**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Check common-effect assumption. Separate description from
unsupported pooling and list retrieval needs. Explain the choice of
“Fixed-effect model” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Contexts may differ. [Check this case](#en-check3)

<a id="en-p38"></a>

### 38　Random-effects model · 随机效应模型

[中文](#zh-p38) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Allows varying true effects.

![Random-effects model — Allows varying true effects](figures/12-70.png)

**Beginner**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Give a simple example of “Random-effects model” here.
```

**Intermediate**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Focus on “Random-effects model”. Explain between-study
variance. Show the key step and its result.
```

**Advanced**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Explain between-study variance. Separate description from
unsupported pooling and list retrieval needs. Explain the choice of
“Random-effects model” and show where this rule could fail.
```

**Professional reasoning · Researcher**　A mean may mask variation. [Check this case](#en-check3)

<a id="en-p39"></a>

### 39　Funnel plot · 漏斗图

[中文](#zh-p39) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Effect versus precision plot.

![Funnel plot — Effect versus precision plot](figures/12-71.png)

**Beginner**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Give a simple example of “Funnel plot” here.
```

**Intermediate**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Focus on “Funnel plot”. Explain three-study limits. Show the
key step and its result.
```

**Advanced**

```text
Three studies report gains of 2, 4 and minus 1 with missing variances and
search history. Explain three-study limits. Separate description from
unsupported pooling and list retrieval needs. Explain the choice of “Funnel
plot” and show where this rule could fail.
```

**Professional reasoning · Researcher**　Asymmetry alone cannot prove bias. [Check this case](#en-check3)

[简体中文](#zh) · [Reading papers](README.md#english) · [TERMS](../../TERMS.md#en-t12) · [图解 · Visual guide](../../GUIDE.md#f12)
