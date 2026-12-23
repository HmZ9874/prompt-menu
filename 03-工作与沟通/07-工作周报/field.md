<a id="zh"></a>

[English](#english) · [工作周报](README.md#zh) · [TERMS](../../TERMS.md#zh-t07) · [图解 · Visual guide](../../GUIDE.md#f07)

# 工作周报 · 图解与专业术语 (31)

[流动与排程](#zh-g1) · [挣值与偏差](#zh-g2) · [责任与风险](#zh-g3)

![计划60点，完成价值45点，花了50点。进度偏差为负15点，成本偏差为负5点。](guide.svg)

计划60点，完成价值45点，花了50点。进度偏差为负15点，成本偏差为负5点。　[进度偏差](field.md#zh-p16)

先点分组，再按术语找练习。初阶从例子入手，中阶指定操作，高阶要求判断与取舍。复制任意一档时换成自己的材料。

延伸阅读　[Kanban Guide](https://kanbanguides.org/the-kanban-guide) · [PMI · Earned value](https://www.pmi.org/learning/library/practical-calculation-evm-6774)

<a id="zh-g1"></a>

## 1　流动与排程 · 11

**案例**　本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，B周二9时开工，周五9时仍未交。

| 术语 | English | 通俗解释 |
| --- | --- | --- |
| [积压量](#zh-p01) | Backlog size | 尚未完成的需求数 |
| [吞吐量](#zh-p02) | Throughput | 单位时间完成件数 |
| [周期时间](#zh-p03) | Cycle time | 开工到完成的用时 |
| [前置时间](#zh-p04) | Lead time | 提出到交付的时间 |
| [工作项年龄](#zh-p05) | Work item age | 未完事项已持续的时间 |
| [在制品上限](#zh-p06) | WIP limit | 同时进行件数的限制 |
| [净消化量](#zh-p07) | Net backlog reduction | 完成数减新增数 |
| [返工率](#zh-p08) | Rework rate | 需重做事项占比 |
| [准时交付率](#zh-p09) | On-time delivery rate | 按约交付的比例 |
| [燃尽图](#zh-p10) | Burndown | 剩余量随时间变化 |
| [燃起图](#zh-p11) | Burnup | 累计完成与总范围走势 |

<a id="zh-check1"></a>

**专业核对**　期末未结为12加5减8，共9件。A用了48小时，B已进行72小时但仍未完成。

<a id="zh-g2"></a>

## 2　挣值与偏差 · 10

**案例**　项目总预算100点，截至周五按计划应完成预算价值60点，已验收工作预算价值45点，实际投入50点。

| 术语 | English | 通俗解释 |
| --- | --- | --- |
| [完工预算](#zh-p12) | Budget at completion (BAC) | 全部批准工作的预算 |
| [计划价值](#zh-p13) | Planned value (PV) | 截至目前计划工作的预算 |
| [挣值](#zh-p14) | Earned value (EV) | 完成工作的预算价值 |
| [实际成本](#zh-p15) | Actual cost (AC) | 完成相关工作已用资源 |
| [进度偏差](#zh-p16) | Schedule variance (SV) | 挣值减计划价值 |
| [成本偏差](#zh-p17) | Cost variance (CV) | 挣值减实际成本 |
| [进度绩效指数](#zh-p18) | Schedule performance index (SPI) | 挣值除以计划价值 |
| [成本绩效指数](#zh-p19) | Cost performance index (CPI) | 挣值除以实际成本 |
| [完工估算](#zh-p20) | Estimate at completion (EAC) | 预计最终总投入 |
| [尚需估算](#zh-p21) | Estimate to complete (ETC) | 完成余项预计再花的量 |

<a id="zh-check2"></a>

**专业核对**　挣值低于计划15点，又低于实际投入5点。两个差额回答不同问题。

<a id="zh-g3"></a>

## 3　责任与风险 · 10

**案例**　校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。

| 术语 | English | 通俗解释 |
| --- | --- | --- |
| [问题日志](#zh-p22) | Issue log | 跟踪已发生事项 |
| [风险登记册](#zh-p23) | Risk register | 记录潜在事件和应对 |
| [风险责任人](#zh-p24) | Risk owner | 持续跟踪风险的人 |
| [触发条件](#zh-p25) | Trigger | 启动应对的信号 |
| [缓解措施](#zh-p26) | Mitigation | 提前降低概率或影响 |
| [决策日志](#zh-p27) | Decision log | 记录决定及依据 |
| [责任分配矩阵](#zh-p28) | RACI matrix | 执行、负责、咨询、知会的分工表 |
| [关键依赖](#zh-p29) | Critical dependency | 会制约交付的条件 |
| [纠正措施](#zh-p30) | Corrective action | 针对问题原因的改进 |
| [经验教训](#zh-p31) | Lessons learned | 可复用的项目经验 |

<a id="zh-check3"></a>

**专业核对**　缺图已经发生，延期仍有可能避免，周四回复也不等于周四交图。

<a id="zh-p01"></a>

### 01　积压量 · Backlog size

[English](#en-p01) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　尚未完成的需求数。

![积压量示意图，尚未完成的需求数](figures/07-33.png)

**初阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。用「积压量」做一个简单示范。
```

**中阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。围绕「积压量」，算期末未结量。
展示关键一步和预期结果。
```

**高阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。算期末未结量。写周报一句和核对算式，
按自然时长计，明确哪些数字未知。结合本例解释为什么这样用「积压量」，
再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　存量随进出同时变化。 [核对本组案例](#zh-check1)

<a id="zh-p02"></a>

### 02　吞吐量 · Throughput

[English](#en-p02) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　单位时间完成件数。

![吞吐量示意图，单位时间完成件数](figures/07-34.png)

**初阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。用「吞吐量」做一个简单示范。
```

**中阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。围绕「吞吐量」，只计本周关闭。
展示关键一步和预期结果。
```

**高阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。只计本周关闭。写周报一句和核对算式，
按自然时长计，明确哪些数字未知。结合本例解释为什么这样用「吞吐量」，
再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　开工不能兑现交付。 [核对本组案例](#zh-check1)

<a id="zh-p03"></a>

### 03　周期时间 · Cycle time

[English](#en-p03) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　开工到完成的用时。

![周期时间示意图，开工到完成的用时](figures/07-35.png)

**初阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。用「周期时间」做一个简单示范。
```

**中阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。围绕「周期时间」，算A耗时。
展示关键一步和预期结果。
```

**高阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。算A耗时。写周报一句和核对算式，
按自然时长计，明确哪些数字未知。结合本例解释为什么这样用「周期时间」，
再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　未完工件不能混算。 [核对本组案例](#zh-check1)

<a id="zh-p04"></a>

### 04　前置时间 · Lead time

[English](#en-p04) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　提出到交付的时间。

![前置时间示意图，提出到交付的时间](figures/07-36.png)

**初阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。用「前置时间」做一个简单示范。
```

**中阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。围绕「前置时间」，索取A提出日。
展示关键一步和预期结果。
```

**高阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。索取A提出日。写周报一句和核对算式，
按自然时长计，明确哪些数字未知。结合本例解释为什么这样用「前置时间」，
再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　等待也影响客户。 [核对本组案例](#zh-check1)

<a id="zh-p05"></a>

### 05　工作项年龄 · Work item age

[English](#en-p05) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　未完事项已持续的时间。

![工作项年龄示意图，未完事项已持续的时间](figures/07-37.png)

**初阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。用「工作项年龄」做一个简单示范。
```

**中阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。围绕「工作项年龄」，算B截至周五的年龄。
展示关键一步和预期结果。
```

**高阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。算B截至周五的年龄。写周报一句和核对算式，
按自然时长计，明确哪些数字未知。结合本例解释为什么这样用「工作项年龄」，
再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　早识别滞留项。 [核对本组案例](#zh-check1)

<a id="zh-p06"></a>

### 06　在制品上限 · WIP limit

[English](#en-p06) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　同时进行件数的限制。

![在制品上限示意图，同时进行件数的限制](figures/07-38.png)

**初阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。用「在制品上限」做一个简单示范。
```

**中阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。围绕「在制品上限」，询问实际在做件数。
展示关键一步和预期结果。
```

**高阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。询问实际在做件数。写周报一句和核对算式，
按自然时长计，明确哪些数字未知。结合本例解释为什么这样用「在制品上限」，
再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　待办不全在制。 [核对本组案例](#zh-check1)

<a id="zh-p07"></a>

### 07　净消化量 · Net backlog reduction

[English](#en-p07) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　完成数减新增数。

![净消化量示意图，完成数减新增数](figures/07-39.png)

**初阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。用「净消化量」做一个简单示范。
```

**中阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。围绕「净消化量」，标本周净减少。
展示关键一步和预期结果。
```

**高阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。标本周净减少。写周报一句和核对算式，
按自然时长计，明确哪些数字未知。结合本例解释为什么这样用「净消化量」，
再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　只报关闭会夸大消化。 [核对本组案例](#zh-check1)

<a id="zh-p08"></a>

### 08　返工率 · Rework rate

[English](#en-p08) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　需重做事项占比。

![返工率示意图，需重做事项占比](figures/07-40.png)

**初阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。用「返工率」做一个简单示范。
```

**中阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。围绕「返工率」，索取返工件数和基数。
展示关键一步和预期结果。
```

**高阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。索取返工件数和基数。写周报一句和核对算式，
按自然时长计，明确哪些数字未知。结合本例解释为什么这样用「返工率」，
再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　交付快可能靠返工。 [核对本组案例](#zh-check1)

<a id="zh-p09"></a>

### 09　准时交付率 · On-time delivery rate

[English](#en-p09) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　按约交付的比例。

![准时交付率示意图，按约交付的比例](figures/07-41.png)

**初阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。用「准时交付率」做一个简单示范。
```

**中阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。围绕「准时交付率」，索取承诺日期。
展示关键一步和预期结果。
```

**高阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。索取承诺日期。写周报一句和核对算式，
按自然时长计，明确哪些数字未知。结合本例解释为什么这样用「准时交付率」，
再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　完成不代表准时。 [核对本组案例](#zh-check1)

<a id="zh-p10"></a>

### 10　燃尽图 · Burndown

[English](#en-p10) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　剩余量随时间变化。

![燃尽图示意图，剩余量随时间变化](figures/07-42.png)

**初阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。用「燃尽图」做一个简单示范。
```

**中阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。围绕「燃尽图」，标出首尾和缺失日期。
展示关键一步和预期结果。
```

**高阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。标出首尾和缺失日期。写周报一句和核对算式，
按自然时长计，明确哪些数字未知。结合本例解释为什么这样用「燃尽图」，
再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　连线可能虚构日进度。 [核对本组案例](#zh-check1)

<a id="zh-p11"></a>

### 11　燃起图 · Burnup

[English](#en-p11) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　累计完成与总范围走势。

![燃起图示意图，累计完成与总范围走势](figures/07-43.png)

**初阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。用「燃起图」做一个简单示范。
```

**中阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。围绕「燃起图」，分画范围与累计完成。
展示关键一步和预期结果。
```

**高阶**

```text
本周初待办12件，新增5件，关闭8件。A周一9时开工、周三9时交付，
B周二9时开工，周五9时仍未交。分画范围与累计完成。写周报一句和核对算式，
按自然时长计，明确哪些数字未知。结合本例解释为什么这样用「燃起图」，
再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　新增范围影响进度。 [核对本组案例](#zh-check1)

<a id="zh-p12"></a>

### 12　完工预算 · Budget at completion (BAC)

[English](#en-p12) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　全部批准工作的预算。

![完工预算示意图，全部批准工作的预算](figures/07-44.png)

**初阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。用「完工预算」做一个简单示范。
```

**中阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。围绕「完工预算」，找出100点。
展示关键一步和预期结果。
```

**高阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。找出100点。列公式、
代入值和一句经理能用的解释，区分预算单位与工期天数。
结合本例解释为什么这样用「完工预算」，再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　区别全期与当期。 [核对本组案例](#zh-check2)

<a id="zh-p13"></a>

### 13　计划价值 · Planned value (PV)

[English](#en-p13) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　截至目前计划工作的预算。

![计划价值示意图，截至目前计划工作的预算](figures/07-45.png)

**初阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。用「计划价值」做一个简单示范。
```

**中阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。围绕「计划价值」，标出60点。
展示关键一步和预期结果。
```

**高阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。标出60点。列公式、
代入值和一句经理能用的解释，区分预算单位与工期天数。
结合本例解释为什么这样用「计划价值」，再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　进度要对照同期计划。 [核对本组案例](#zh-check2)

<a id="zh-p14"></a>

### 14　挣值 · Earned value (EV)

[English](#en-p14) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　完成工作的预算价值。

![挣值示意图，完成工作的预算价值](figures/07-46.png)

**初阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。用「挣值」做一个简单示范。
```

**中阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。围绕「挣值」，只取已验收45点。
展示关键一步和预期结果。
```

**高阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。只取已验收45点。列公式、
代入值和一句经理能用的解释，区分预算单位与工期天数。
结合本例解释为什么这样用「挣值」，再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　付出不代表产出。 [核对本组案例](#zh-check2)

<a id="zh-p15"></a>

### 15　实际成本 · Actual cost (AC)

[English](#en-p15) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　完成相关工作已用资源。

![实际成本示意图，完成相关工作已用资源](figures/07-47.png)

**初阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。用「实际成本」做一个简单示范。
```

**中阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。围绕「实际成本」，
确认50点范围。展示关键一步和预期结果。
```

**高阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。确认50点范围。列公式、
代入值和一句经理能用的解释，区分预算单位与工期天数。
结合本例解释为什么这样用「实际成本」，再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　成本要匹配工作范围。 [核对本组案例](#zh-check2)

<a id="zh-p16"></a>

### 16　进度偏差 · Schedule variance (SV)

[English](#en-p16) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　挣值减计划价值。

![进度偏差示意图，挣值减计划价值](figures/07-48.png)

**初阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。用「进度偏差」做一个简单示范。
```

**中阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。围绕「进度偏差」，解释负15点。
展示关键一步和预期结果。
```

**高阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。解释负15点。列公式、
代入值和一句经理能用的解释，区分预算单位与工期天数。
结合本例解释为什么这样用「进度偏差」，再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　价值差不能直接当延误天数。 [核对本组案例](#zh-check2)

<a id="zh-p17"></a>

### 17　成本偏差 · Cost variance (CV)

[English](#en-p17) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　挣值减实际成本。

![成本偏差示意图，挣值减实际成本](figures/07-49.png)

**初阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。用「成本偏差」做一个简单示范。
```

**中阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。围绕「成本偏差」，解释负5点。
展示关键一步和预期结果。
```

**高阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。解释负5点。列公式、
代入值和一句经理能用的解释，区分预算单位与工期天数。
结合本例解释为什么这样用「成本偏差」，再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　比较同一批已完成工作。 [核对本组案例](#zh-check2)

<a id="zh-p18"></a>

### 18　进度绩效指数 · Schedule performance index (SPI)

[English](#en-p18) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　挣值除以计划价值。

![进度绩效指数示意图，挣值除以计划价值](figures/07-50.png)

**初阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。
用「进度绩效指数」做一个简单示范。
```

**中阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。围绕「进度绩效指数」，
核对0.75。展示关键一步和预期结果。
```

**高阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。核对0.75。列公式、
代入值和一句经理能用的解释，区分预算单位与工期天数。
结合本例解释为什么这样用「进度绩效指数」，再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　比值反映计划达成。 [核对本组案例](#zh-check2)

<a id="zh-p19"></a>

### 19　成本绩效指数 · Cost performance index (CPI)

[English](#en-p19) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　挣值除以实际成本。

![成本绩效指数示意图，挣值除以实际成本](figures/07-51.png)

**初阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。
用「成本绩效指数」做一个简单示范。
```

**中阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。围绕「成本绩效指数」，
说明每点换回多少。展示关键一步和预期结果。
```

**高阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。说明每点换回多少。列公式、
代入值和一句经理能用的解释，区分预算单位与工期天数。
结合本例解释为什么这样用「成本绩效指数」，再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　效率影响后续预测。 [核对本组案例](#zh-check2)

<a id="zh-p20"></a>

### 20　完工估算 · Estimate at completion (EAC)

[English](#en-p20) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　预计最终总投入。

![完工估算示意图，预计最终总投入](figures/07-52.png)

**初阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。用「完工估算」做一个简单示范。
```

**中阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。围绕「完工估算」，
假设效率不变用总预算除CPI。展示关键一步和预期结果。
```

**高阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。假设效率不变用总预算除CPI。
列公式、代入值和一句经理能用的解释，区分预算单位与工期天数。
结合本例解释为什么这样用「完工估算」，再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　预测取决于假设。 [核对本组案例](#zh-check2)

<a id="zh-p21"></a>

### 21　尚需估算 · Estimate to complete (ETC)

[English](#en-p21) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　完成余项预计再花的量。

![尚需估算示意图，完成余项预计再花的量](figures/07-53.png)

**初阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。用「尚需估算」做一个简单示范。
```

**中阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。围绕「尚需估算」，
按总预算除CPI再减实际。展示关键一步和预期结果。
```

**高阶**

```text
项目总预算100点，截至周五按计划应完成预算价值60点，
已验收工作预算价值45点，实际投入50点。按总预算除CPI再减实际。
列公式、代入值和一句经理能用的解释，区分预算单位与工期天数。
结合本例解释为什么这样用「尚需估算」，再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　已花部分不应再申请。 [核对本组案例](#zh-check2)

<a id="zh-p22"></a>

### 22　问题日志 · Issue log

[English](#en-p22) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　跟踪已发生事项。

![问题日志示意图，跟踪已发生事项](figures/07-54.png)

**初阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
用「问题日志」做一个简单示范。
```

**中阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
围绕「问题日志」，登记三张缺图。展示关键一步和预期结果。
```

**高阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
登记三张缺图。交付跟进表，区分已发生、可能发生和待授权，逐条留证据。
结合本例解释为什么这样用「问题日志」，再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　已发生须处理。 [核对本组案例](#zh-check3)

<a id="zh-p23"></a>

### 23　风险登记册 · Risk register

[English](#en-p23) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　记录潜在事件和应对。

![风险登记册示意图，记录潜在事件和应对](figures/07-55.png)

**初阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
用「风险登记册」做一个简单示范。
```

**中阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
围绕「风险登记册」，记录延期可能。展示关键一步和预期结果。
```

**高阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
记录延期可能。交付跟进表，区分已发生、可能发生和待授权，逐条留证据。
结合本例解释为什么这样用「风险登记册」，再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　未定不写成事实。 [核对本组案例](#zh-check3)

<a id="zh-p24"></a>

### 24　风险责任人 · Risk owner

[English](#en-p24) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　持续跟踪风险的人。

![风险责任人示意图，持续跟踪风险的人](figures/07-56.png)

**初阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
用「风险责任人」做一个简单示范。
```

**中阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
围绕「风险责任人」，提议跟催人。展示关键一步和预期结果。
```

**高阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
提议跟催人。交付跟进表，区分已发生、可能发生和待授权，逐条留证据。
结合本例解释为什么这样用「风险责任人」，再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　有人监控触发点。 [核对本组案例](#zh-check3)

<a id="zh-p25"></a>

### 25　触发条件 · Trigger

[English](#en-p25) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　启动应对的信号。

![触发条件示意图，启动应对的信号](figures/07-57.png)

**初阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
用「触发条件」做一个简单示范。
```

**中阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
围绕「触发条件」，以周四未回作条件。展示关键一步和预期结果。
```

**高阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
以周四未回作条件。交付跟进表，区分已发生、可能发生和待授权，逐条留证据。
结合本例解释为什么这样用「触发条件」，再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　减少等待歧义。 [核对本组案例](#zh-check3)

<a id="zh-p26"></a>

### 26　缓解措施 · Mitigation

[English](#en-p26) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　提前降低概率或影响。

![缓解措施示意图，提前降低概率或影响](figures/07-58.png)

**初阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
用「缓解措施」做一个简单示范。
```

**中阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
围绕「缓解措施」，提前找备图。展示关键一步和预期结果。
```

**高阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
提前找备图。交付跟进表，区分已发生、可能发生和待授权，逐条留证据。
结合本例解释为什么这样用「缓解措施」，再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　缩短临时替换时间。 [核对本组案例](#zh-check3)

<a id="zh-p27"></a>

### 27　决策日志 · Decision log

[English](#en-p27) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　记录决定及依据。

![决策日志示意图，记录决定及依据](figures/07-59.png)

**初阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
用「决策日志」做一个简单示范。
```

**中阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
围绕「决策日志」，预留周五结论位。展示关键一步和预期结果。
```

**高阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
预留周五结论位。交付跟进表，区分已发生、可能发生和待授权，逐条留证据。
结合本例解释为什么这样用「决策日志」，再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　建议需与批准分开。 [核对本组案例](#zh-check3)

<a id="zh-p28"></a>

### 28　责任分配矩阵 · RACI matrix

[English](#en-p28) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　执行、负责、咨询、知会的分工表。

![责任分配矩阵示意图，执行、负责、咨询、知会的分工表](figures/07-60.png)

**初阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
用「责任分配矩阵」做一个简单示范。
```

**中阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
围绕「责任分配矩阵」，对齐主编和校对员职责。展示关键一步和预期结果。
```

**高阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
对齐主编和校对员职责。交付跟进表，区分已发生、可能发生和待授权，
逐条留证据。结合本例解释为什么这样用「责任分配矩阵」，
再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　执行和拍板权可分离。 [核对本组案例](#zh-check3)

<a id="zh-p29"></a>

### 29　关键依赖 · Critical dependency

[English](#en-p29) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　会制约交付的条件。

![关键依赖示意图，会制约交付的条件](figures/07-61.png)

**初阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
用「关键依赖」做一个简单示范。
```

**中阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
围绕「关键依赖」，画缺图到发稿链。展示关键一步和预期结果。
```

**高阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
画缺图到发稿链。交付跟进表，区分已发生、可能发生和待授权，逐条留证据。
结合本例解释为什么这样用「关键依赖」，再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　明确追踪顺序。 [核对本组案例](#zh-check3)

<a id="zh-p30"></a>

### 30　纠正措施 · Corrective action

[English](#en-p30) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　针对问题原因的改进。

![纠正措施示意图，针对问题原因的改进](figures/07-62.png)

**初阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
用「纠正措施」做一个简单示范。
```

**中阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
围绕「纠正措施」，先查缺图原因再改流程。展示关键一步和预期结果。
```

**高阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
先查缺图原因再改流程。交付跟进表，区分已发生、可能发生和待授权，
逐条留证据。结合本例解释为什么这样用「纠正措施」，
再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　补图未必防复发。 [核对本组案例](#zh-check3)

<a id="zh-p31"></a>

### 31　经验教训 · Lessons learned

[English](#en-p31) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　可复用的项目经验。

![经验教训示意图，可复用的项目经验](figures/07-63.png)

**初阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
用「经验教训」做一个简单示范。
```

**中阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
围绕「经验教训」，提出交稿检查项。展示关键一步和预期结果。
```

**高阶**

```text
校对员周二发现三张缺图，供图方预计周四回复，主编周五决定是否延期。
提出交稿检查项。交付跟进表，区分已发生、可能发生和待授权，逐条留证据。
结合本例解释为什么这样用「经验教训」，再给出一个做法需要改变的条件。
```

**项目经理为什么这样做**　下次能提前发现。 [核对本组案例](#zh-check3)

[English](#english) · [工作周报](README.md#zh) · [TERMS](../../TERMS.md#zh-t07) · [图解 · Visual guide](../../GUIDE.md#f07)

---

<a id="english"></a>

[简体中文](#zh) · [Weekly updates](README.md#english) · [TERMS](../../TERMS.md#en-t07) · [图解 · Visual guide](../../GUIDE.md#f07)

# Weekly updates · Illustrated terms (31)

[Flow and scheduling](#en-g1) · [Earned value](#en-g2) · [Ownership and risk](#en-g3)

![Planned 60, earned 45, spent 50. Schedule variance is −15 budget units and cost variance is −5.](guide.svg)

Planned 60, earned 45, spent 50. Schedule variance is −15 budget units and cost variance is −5.　[Schedule variance (SV)](field.md#en-p16)

Choose a group and a term. Start with an example, specify the operation, then ask for a decision and its limits. Replace the practice material with your own.

Further reading　[Kanban Guide](https://kanbanguides.org/the-kanban-guide) · [PMI · Earned value](https://www.pmi.org/learning/library/practical-calculation-evm-6774)

<a id="en-g1"></a>

## 1　Flow and scheduling · 11

**Practice case**　Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends Wed 9. B starts Tue 9 and remains open Fri 9.

| Term | 中文 | Plain meaning |
| --- | --- | --- |
| [Backlog size](#en-p01) | 积压量 | Outstanding requests |
| [Throughput](#en-p02) | 吞吐量 | Completions per period |
| [Cycle time](#en-p03) | 周期时间 | Start-to-finish duration |
| [Lead time](#en-p04) | 前置时间 | Request-to-delivery time |
| [Work item age](#en-p05) | 工作项年龄 | Elapsed time of active work |
| [WIP limit](#en-p06) | 在制品上限 | Cap on active work |
| [Net backlog reduction](#en-p07) | 净消化量 | Closures less arrivals |
| [Rework rate](#en-p08) | 返工率 | Share needing repeat work |
| [On-time delivery rate](#en-p09) | 准时交付率 | Share delivered on time |
| [Burndown](#en-p10) | 燃尽图 | Remaining work over time |
| [Burnup](#en-p11) | 燃起图 | Cumulative delivery against scope |

<a id="en-check1"></a>

**Case check**　The closing count is 12 plus 5 minus 8, or 9. A took 48 hours. B is still open after 72.

<a id="en-g2"></a>

## 2　Earned value · 10

**Practice case**　Project budget 100 units. By Friday planned work is worth 60, accepted work 45, actual spend 50.

| Term | 中文 | Plain meaning |
| --- | --- | --- |
| [Budget at completion (BAC)](#en-p12) | 完工预算 | Total authorized work budget |
| [Planned value (PV)](#en-p13) | 计划价值 | Budgeted work scheduled |
| [Earned value (EV)](#en-p14) | 挣值 | Budgeted value completed |
| [Actual cost (AC)](#en-p15) | 实际成本 | Actual resources spent |
| [Schedule variance (SV)](#en-p16) | 进度偏差 | EV minus PV |
| [Cost variance (CV)](#en-p17) | 成本偏差 | EV minus AC |
| [Schedule performance index (SPI)](#en-p18) | 进度绩效指数 | EV divided by PV |
| [Cost performance index (CPI)](#en-p19) | 成本绩效指数 | EV divided by AC |
| [Estimate at completion (EAC)](#en-p20) | 完工估算 | Projected total spend |
| [Estimate to complete (ETC)](#en-p21) | 尚需估算 | Expected remaining spend |

<a id="en-check2"></a>

**Case check**　Earned value trails plan by 15 and spend by 5. These gaps answer different questions.

<a id="en-g3"></a>

## 3　Ownership and risk · 10

**Practice case**　Proofreader finds three missing images Tuesday. Supplier expects to reply Thursday. Editor decides Friday on delay.

| Term | 中文 | Plain meaning |
| --- | --- | --- |
| [Issue log](#en-p22) | 问题日志 | Record of actual issues |
| [Risk register](#en-p23) | 风险登记册 | Potential events and responses |
| [Risk owner](#en-p24) | 风险责任人 | Person monitoring a risk |
| [Trigger](#en-p25) | 触发条件 | Signal to act |
| [Mitigation](#en-p26) | 缓解措施 | Action reducing likelihood or impact |
| [Decision log](#en-p27) | 决策日志 | Decision and rationale record |
| [RACI matrix](#en-p28) | 责任分配矩阵 | Responsible, accountable, consulted and informed roles |
| [Critical dependency](#en-p29) | 关键依赖 | Prerequisite constraining delivery |
| [Corrective action](#en-p30) | 纠正措施 | Change addressing a cause |
| [Lessons learned](#en-p31) | 经验教训 | Reusable project learning |

<a id="en-check3"></a>

**Case check**　The images are missing, delay is still avoidable and a Thursday reply need not include files.

<a id="en-p01"></a>

### 01　Backlog size · 积压量

[中文](#zh-p01) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Outstanding requests.

![Backlog size — Outstanding requests](figures/07-33.png)

**Beginner**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Give a simple example of
“Backlog size” here.
```

**Intermediate**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Focus on “Backlog size”.
Compute closing balance. Show the key step and its result.
```

**Advanced**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Compute closing balance. Write
one report line and supporting arithmetic in elapsed time. Mark unknowns.
Explain the choice of “Backlog size” and show where this rule could fail.
```

**Professional reasoning · Project manager**　Balance depends on both flows. [Check this case](#en-check1)

<a id="en-p02"></a>

### 02　Throughput · 吞吐量

[中文](#zh-p02) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Completions per period.

![Throughput — Completions per period](figures/07-34.png)

**Beginner**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Give a simple example of
“Throughput” here.
```

**Intermediate**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Focus on “Throughput”. Count
weekly closures. Show the key step and its result.
```

**Advanced**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Count weekly closures. Write
one report line and supporting arithmetic in elapsed time. Mark unknowns.
Explain the choice of “Throughput” and show where this rule could fail.
```

**Professional reasoning · Project manager**　Starts are not deliveries. [Check this case](#en-check1)

<a id="en-p03"></a>

### 03　Cycle time · 周期时间

[中文](#zh-p03) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Start-to-finish duration.

![Cycle time — Start-to-finish duration](figures/07-35.png)

**Beginner**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Give a simple example of
“Cycle time” here.
```

**Intermediate**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Focus on “Cycle time”. Time A.
Show the key step and its result.
```

**Advanced**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Time A. Write one report line
and supporting arithmetic in elapsed time. Mark unknowns. Explain the choice
of “Cycle time” and show where this rule could fail.
```

**Professional reasoning · Project manager**　Open items lack finish times. [Check this case](#en-check1)

<a id="en-p04"></a>

### 04　Lead time · 前置时间

[中文](#zh-p04) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Request-to-delivery time.

![Lead time — Request-to-delivery time](figures/07-36.png)

**Beginner**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Give a simple example of “Lead
time” here.
```

**Intermediate**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Focus on “Lead time”. Request
A’s submission date. Show the key step and its result.
```

**Advanced**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Request A’s submission date.
Write one report line and supporting arithmetic in elapsed time. Mark
unknowns. Explain the choice of “Lead time” and show where this rule could
fail.
```

**Professional reasoning · Project manager**　Customers experience queues. [Check this case](#en-check1)

<a id="en-p05"></a>

### 05　Work item age · 工作项年龄

[中文](#zh-p05) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Elapsed time of active work.

![Work item age — Elapsed time of active work](figures/07-37.png)

**Beginner**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Give a simple example of “Work
item age” here.
```

**Intermediate**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Focus on “Work item age”. Age
B at Friday. Show the key step and its result.
```

**Advanced**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Age B at Friday. Write one
report line and supporting arithmetic in elapsed time. Mark unknowns.
Explain the choice of “Work item age” and show where this rule could fail.
```

**Professional reasoning · Project manager**　Reveals aging work. [Check this case](#en-check1)

<a id="en-p06"></a>

### 06　WIP limit · 在制品上限

[中文](#zh-p06) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Cap on active work.

![WIP limit — Cap on active work](figures/07-38.png)

**Beginner**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Give a simple example of “WIP
limit” here.
```

**Intermediate**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Focus on “WIP limit”. Ask how
many started. Show the key step and its result.
```

**Advanced**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Ask how many started. Write
one report line and supporting arithmetic in elapsed time. Mark unknowns.
Explain the choice of “WIP limit” and show where this rule could fail.
```

**Professional reasoning · Project manager**　Backlog includes unstarted items. [Check this case](#en-check1)

<a id="en-p07"></a>

### 07　Net backlog reduction · 净消化量

[中文](#zh-p07) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Closures less arrivals.

![Net backlog reduction — Closures less arrivals](figures/07-39.png)

**Beginner**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Give a simple example of “Net
backlog reduction” here.
```

**Intermediate**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Focus on “Net backlog
reduction”. State weekly reduction. Show the key step and its result.
```

**Advanced**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. State weekly reduction. Write
one report line and supporting arithmetic in elapsed time. Mark unknowns.
Explain the choice of “Net backlog reduction” and show where this rule could
fail.
```

**Professional reasoning · Project manager**　Closures alone overstate progress. [Check this case](#en-check1)

<a id="en-p08"></a>

### 08　Rework rate · 返工率

[中文](#zh-p08) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Share needing repeat work.

![Rework rate — Share needing repeat work](figures/07-40.png)

**Beginner**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Give a simple example of
“Rework rate” here.
```

**Intermediate**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Focus on “Rework rate”.
Request rework cohort. Show the key step and its result.
```

**Advanced**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Request rework cohort. Write
one report line and supporting arithmetic in elapsed time. Mark unknowns.
Explain the choice of “Rework rate” and show where this rule could fail.
```

**Professional reasoning · Project manager**　Speed can hide repeats. [Check this case](#en-check1)

<a id="en-p09"></a>

### 09　On-time delivery rate · 准时交付率

[中文](#zh-p09) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Share delivered on time.

![On-time delivery rate — Share delivered on time](figures/07-41.png)

**Beginner**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Give a simple example of
“On-time delivery rate” here.
```

**Intermediate**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Focus on “On-time delivery
rate”. Request promised dates. Show the key step and its result.
```

**Advanced**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Request promised dates. Write
one report line and supporting arithmetic in elapsed time. Mark unknowns.
Explain the choice of “On-time delivery rate” and show where this rule could
fail.
```

**Professional reasoning · Project manager**　Finished can be late. [Check this case](#en-check1)

<a id="en-p10"></a>

### 10　Burndown · 燃尽图

[中文](#zh-p10) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Remaining work over time.

![Burndown — Remaining work over time](figures/07-42.png)

**Beginner**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Give a simple example of
“Burndown” here.
```

**Intermediate**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Focus on “Burndown”. Plot
endpoints and missing days. Show the key step and its result.
```

**Advanced**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Plot endpoints and missing
days. Write one report line and supporting arithmetic in elapsed time. Mark
unknowns. Explain the choice of “Burndown” and show where this rule could
fail.
```

**Professional reasoning · Project manager**　Lines may imply invented progress. [Check this case](#en-check1)

<a id="en-p11"></a>

### 11　Burnup · 燃起图

[中文](#zh-p11) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Cumulative delivery against scope.

![Burnup — Cumulative delivery against scope](figures/07-43.png)

**Beginner**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Give a simple example of
“Burnup” here.
```

**Intermediate**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Focus on “Burnup”. Plot scope
and delivery apart. Show the key step and its result.
```

**Advanced**

```text
Week opens with 12 tickets, 5 added and 8 closed. A starts Mon 9 and ends
Wed 9. B starts Tue 9 and remains open Fri 9. Plot scope and delivery apart.
Write one report line and supporting arithmetic in elapsed time. Mark
unknowns. Explain the choice of “Burnup” and show where this rule could
fail.
```

**Professional reasoning · Project manager**　Scope changes affect progress. [Check this case](#en-check1)

<a id="en-p12"></a>

### 12　Budget at completion (BAC) · 完工预算

[中文](#zh-p12) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Total authorized work budget.

![Budget at completion (BAC) — Total authorized work budget](figures/07-44.png)

**Beginner**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Give a simple example of “Budget at completion (BAC)”
here.
```

**Intermediate**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Focus on “Budget at completion (BAC)”. Identify the 100
units. Show the key step and its result.
```

**Advanced**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Identify the 100 units. Show formula, substitution and
a manager’s interpretation. Separate budget units from days. Explain the
choice of “Budget at completion (BAC)” and show where this rule could fail.
```

**Professional reasoning · Project manager**　Whole and current scope differ. [Check this case](#en-check2)

<a id="en-p13"></a>

### 13　Planned value (PV) · 计划价值

[中文](#zh-p13) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Budgeted work scheduled.

![Planned value (PV) — Budgeted work scheduled](figures/07-45.png)

**Beginner**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Give a simple example of “Planned value (PV)” here.
```

**Intermediate**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Focus on “Planned value (PV)”. Locate 60 units. Show
the key step and its result.
```

**Advanced**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Locate 60 units. Show formula, substitution and a
manager’s interpretation. Separate budget units from days. Explain the
choice of “Planned value (PV)” and show where this rule could fail.
```

**Professional reasoning · Project manager**　Timing needs a dated target. [Check this case](#en-check2)

<a id="en-p14"></a>

### 14　Earned value (EV) · 挣值

[中文](#zh-p14) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Budgeted value completed.

![Earned value (EV) — Budgeted value completed](figures/07-46.png)

**Beginner**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Give a simple example of “Earned value (EV)” here.
```

**Intermediate**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Focus on “Earned value (EV)”. Use accepted 45 units.
Show the key step and its result.
```

**Advanced**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Use accepted 45 units. Show formula, substitution and a
manager’s interpretation. Separate budget units from days. Explain the
choice of “Earned value (EV)” and show where this rule could fail.
```

**Professional reasoning · Project manager**　Spend does not establish delivery. [Check this case](#en-check2)

<a id="en-p15"></a>

### 15　Actual cost (AC) · 实际成本

[中文](#zh-p15) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Actual resources spent.

![Actual cost (AC) — Actual resources spent](figures/07-47.png)

**Beginner**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Give a simple example of “Actual cost (AC)” here.
```

**Intermediate**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Focus on “Actual cost (AC)”. Verify scope of 50. Show
the key step and its result.
```

**Advanced**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Verify scope of 50. Show formula, substitution and a
manager’s interpretation. Separate budget units from days. Explain the
choice of “Actual cost (AC)” and show where this rule could fail.
```

**Professional reasoning · Project manager**　Costs need matching scope. [Check this case](#en-check2)

<a id="en-p16"></a>

### 16　Schedule variance (SV) · 进度偏差

[中文](#zh-p16) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　EV minus PV.

![Schedule variance (SV) — EV minus PV](figures/07-48.png)

**Beginner**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Give a simple example of “Schedule variance (SV)” here.
```

**Intermediate**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Focus on “Schedule variance (SV)”. Interpret minus 15.
Show the key step and its result.
```

**Advanced**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Interpret minus 15. Show formula, substitution and a
manager’s interpretation. Separate budget units from days. Explain the
choice of “Schedule variance (SV)” and show where this rule could fail.
```

**Professional reasoning · Project manager**　Value gaps are not days. [Check this case](#en-check2)

<a id="en-p17"></a>

### 17　Cost variance (CV) · 成本偏差

[中文](#zh-p17) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　EV minus AC.

![Cost variance (CV) — EV minus AC](figures/07-49.png)

**Beginner**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Give a simple example of “Cost variance (CV)” here.
```

**Intermediate**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Focus on “Cost variance (CV)”. Interpret minus five.
Show the key step and its result.
```

**Advanced**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Interpret minus five. Show formula, substitution and a
manager’s interpretation. Separate budget units from days. Explain the
choice of “Cost variance (CV)” and show where this rule could fail.
```

**Professional reasoning · Project manager**　Compares the same delivered work. [Check this case](#en-check2)

<a id="en-p18"></a>

### 18　Schedule performance index (SPI) · 进度绩效指数

[中文](#zh-p18) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　EV divided by PV.

![Schedule performance index (SPI) — EV divided by PV](figures/07-50.png)

**Beginner**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Give a simple example of “Schedule performance index
(SPI)” here.
```

**Intermediate**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Focus on “Schedule performance index (SPI)”. Check
0.75. Show the key step and its result.
```

**Advanced**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Check 0.75. Show formula, substitution and a manager’s
interpretation. Separate budget units from days. Explain the choice of
“Schedule performance index (SPI)” and show where this rule could fail.
```

**Professional reasoning · Project manager**　Ratio tracks planned attainment. [Check this case](#en-check2)

<a id="en-p19"></a>

### 19　Cost performance index (CPI) · 成本绩效指数

[中文](#zh-p19) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　EV divided by AC.

![Cost performance index (CPI) — EV divided by AC](figures/07-51.png)

**Beginner**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Give a simple example of “Cost performance index (CPI)”
here.
```

**Intermediate**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Focus on “Cost performance index (CPI)”. Explain value
per unit spent. Show the key step and its result.
```

**Advanced**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Explain value per unit spent. Show formula,
substitution and a manager’s interpretation. Separate budget units from
days. Explain the choice of “Cost performance index (CPI)” and show where
this rule could fail.
```

**Professional reasoning · Project manager**　Efficiency informs projections. [Check this case](#en-check2)

<a id="en-p20"></a>

### 20　Estimate at completion (EAC) · 完工估算

[中文](#zh-p20) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Projected total spend.

![Estimate at completion (EAC) — Projected total spend](figures/07-52.png)

**Beginner**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Give a simple example of “Estimate at completion (EAC)”
here.
```

**Intermediate**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Focus on “Estimate at completion (EAC)”. Divide BAC by
CPI assuming stable efficiency. Show the key step and its result.
```

**Advanced**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Divide BAC by CPI assuming stable efficiency. Show
formula, substitution and a manager’s interpretation. Separate budget units
from days. Explain the choice of “Estimate at completion (EAC)” and show
where this rule could fail.
```

**Professional reasoning · Project manager**　Forecast hinges on assumptions. [Check this case](#en-check2)

<a id="en-p21"></a>

### 21　Estimate to complete (ETC) · 尚需估算

[中文](#zh-p21) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Expected remaining spend.

![Estimate to complete (ETC) — Expected remaining spend](figures/07-53.png)

**Beginner**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Give a simple example of “Estimate to complete (ETC)”
here.
```

**Intermediate**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Focus on “Estimate to complete (ETC)”. Subtract AC from
BAC divided by CPI. Show the key step and its result.
```

**Advanced**

```text
Project budget 100 units. By Friday planned work is worth 60, accepted work
45, actual spend 50. Subtract AC from BAC divided by CPI. Show formula,
substitution and a manager’s interpretation. Separate budget units from
days. Explain the choice of “Estimate to complete (ETC)” and show where this
rule could fail.
```

**Professional reasoning · Project manager**　Past spend needs no new request. [Check this case](#en-check2)

<a id="en-p22"></a>

### 22　Issue log · 问题日志

[中文](#zh-p22) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Record of actual issues.

![Issue log — Record of actual issues](figures/07-54.png)

**Beginner**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Give a simple example of “Issue
log” here.
```

**Intermediate**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Focus on “Issue log”. Log three
missing files. Show the key step and its result.
```

**Advanced**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Log three missing files. Deliver a
log distinguishing events, risks and pending authority with evidence.
Explain the choice of “Issue log” and show where this rule could fail.
```

**Professional reasoning · Project manager**　Actual issues need action. [Check this case](#en-check3)

<a id="en-p23"></a>

### 23　Risk register · 风险登记册

[中文](#zh-p23) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Potential events and responses.

![Risk register — Potential events and responses](figures/07-55.png)

**Beginner**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Give a simple example of “Risk
register” here.
```

**Intermediate**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Focus on “Risk register”. Record
possible delay. Show the key step and its result.
```

**Advanced**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Record possible delay. Deliver a
log distinguishing events, risks and pending authority with evidence.
Explain the choice of “Risk register” and show where this rule could fail.
```

**Professional reasoning · Project manager**　Risks remain uncertain. [Check this case](#en-check3)

<a id="en-p24"></a>

### 24　Risk owner · 风险责任人

[中文](#zh-p24) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Person monitoring a risk.

![Risk owner — Person monitoring a risk](figures/07-56.png)

**Beginner**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Give a simple example of “Risk
owner” here.
```

**Intermediate**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Focus on “Risk owner”. Propose a
follow-up owner. Show the key step and its result.
```

**Advanced**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Propose a follow-up owner. Deliver
a log distinguishing events, risks and pending authority with evidence.
Explain the choice of “Risk owner” and show where this rule could fail.
```

**Professional reasoning · Project manager**　Someone watches triggers. [Check this case](#en-check3)

<a id="en-p25"></a>

### 25　Trigger · 触发条件

[中文](#zh-p25) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Signal to act.

![Trigger — Signal to act](figures/07-57.png)

**Beginner**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Give a simple example of “Trigger”
here.
```

**Intermediate**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Focus on “Trigger”. Use no
Thursday reply. Show the key step and its result.
```

**Advanced**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Use no Thursday reply. Deliver a
log distinguishing events, risks and pending authority with evidence.
Explain the choice of “Trigger” and show where this rule could fail.
```

**Professional reasoning · Project manager**　Clarifies when to act. [Check this case](#en-check3)

<a id="en-p26"></a>

### 26　Mitigation · 缓解措施

[中文](#zh-p26) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Action reducing likelihood or impact.

![Mitigation — Action reducing likelihood or impact](figures/07-58.png)

**Beginner**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Give a simple example of
“Mitigation” here.
```

**Intermediate**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Focus on “Mitigation”. Seek backup
images. Show the key step and its result.
```

**Advanced**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Seek backup images. Deliver a log
distinguishing events, risks and pending authority with evidence. Explain
the choice of “Mitigation” and show where this rule could fail.
```

**Professional reasoning · Project manager**　Reduces replacement delay. [Check this case](#en-check3)

<a id="en-p27"></a>

### 27　Decision log · 决策日志

[中文](#zh-p27) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Decision and rationale record.

![Decision log — Decision and rationale record](figures/07-59.png)

**Beginner**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Give a simple example of “Decision
log” here.
```

**Intermediate**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Focus on “Decision log”. Reserve
Friday decision field. Show the key step and its result.
```

**Advanced**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Reserve Friday decision field.
Deliver a log distinguishing events, risks and pending authority with
evidence. Explain the choice of “Decision log” and show where this rule
could fail.
```

**Professional reasoning · Project manager**　Proposals differ from approvals. [Check this case](#en-check3)

<a id="en-p28"></a>

### 28　RACI matrix · 责任分配矩阵

[中文](#zh-p28) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Responsible, accountable, consulted and informed roles.

![RACI matrix — Responsible, accountable, consulted and informed roles](figures/07-60.png)

**Beginner**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Give a simple example of “RACI
matrix” here.
```

**Intermediate**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Focus on “RACI matrix”. Map editor
and proofreader. Show the key step and its result.
```

**Advanced**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Map editor and proofreader.
Deliver a log distinguishing events, risks and pending authority with
evidence. Explain the choice of “RACI matrix” and show where this rule could
fail.
```

**Professional reasoning · Project manager**　Execution and approval may differ. [Check this case](#en-check3)

<a id="en-p29"></a>

### 29　Critical dependency · 关键依赖

[中文](#zh-p29) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Prerequisite constraining delivery.

![Critical dependency — Prerequisite constraining delivery](figures/07-61.png)

**Beginner**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Give a simple example of “Critical
dependency” here.
```

**Intermediate**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Focus on “Critical dependency”.
Link images to release. Show the key step and its result.
```

**Advanced**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Link images to release. Deliver a
log distinguishing events, risks and pending authority with evidence.
Explain the choice of “Critical dependency” and show where this rule could
fail.
```

**Professional reasoning · Project manager**　Orders follow-up. [Check this case](#en-check3)

<a id="en-p30"></a>

### 30　Corrective action · 纠正措施

[中文](#zh-p30) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Change addressing a cause.

![Corrective action — Change addressing a cause](figures/07-62.png)

**Beginner**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Give a simple example of
“Corrective action” here.
```

**Intermediate**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Focus on “Corrective action”.
Investigate before changing workflow. Show the key step and its result.
```

**Advanced**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Investigate before changing
workflow. Deliver a log distinguishing events, risks and pending authority
with evidence. Explain the choice of “Corrective action” and show where this
rule could fail.
```

**Professional reasoning · Project manager**　Replacement alone may not prevent recurrence. [Check this case](#en-check3)

<a id="en-p31"></a>

### 31　Lessons learned · 经验教训

[中文](#zh-p31) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Reusable project learning.

![Lessons learned — Reusable project learning](figures/07-63.png)

**Beginner**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Give a simple example of “Lessons
learned” here.
```

**Intermediate**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Focus on “Lessons learned”.
Propose submission checks. Show the key step and its result.
```

**Advanced**

```text
Proofreader finds three missing images Tuesday. Supplier expects to reply
Thursday. Editor decides Friday on delay. Propose submission checks. Deliver
a log distinguishing events, risks and pending authority with evidence.
Explain the choice of “Lessons learned” and show where this rule could fail.
```

**Professional reasoning · Project manager**　Earlier checks catch repeats. [Check this case](#en-check3)

[简体中文](#zh) · [Weekly updates](README.md#english) · [TERMS](../../TERMS.md#en-t07) · [图解 · Visual guide](../../GUIDE.md#f07)
