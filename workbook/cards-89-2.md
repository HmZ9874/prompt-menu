# 89　科研项目完整流程 · Research projects　·　2/2

[89　科研项目完整流程 · Research projects](project-89.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p89)

**图解分册 · Illustrated volumes**　[89.01–89.14](cards-89-1.md) · [89.15–89.20](cards-89-2.md)

用开放出行数据研究周末时长差异 · Study weekend trip duration using open data

原有图例保留原练习场景。先看图理解原理，再把自己的材料带入分级提示词。每张卡可独立练习。<br>
Earlier illustrations retain their own cases. Use them to read the principle, then bring your project to the prompts. Each card can be studied separately.

[89.15 敏感性与稳健性 · Sensitivity and robustness](#89-15) · [89.16 复现和计算环境 · Reproducibility](#89-16) · [89.17 图表与可访问性 · Figures](#89-17) · [89.18 写作和局限 · Manuscript and limits](#89-18) · [89.19 同行评阅与修订 · Review and revision](#89-19) · [89.20 发布与更正 · Archive and correction](#89-20)

<a id="89-15"></a>

## 89.15　敏感性与稳健性 · Sensitivity and robustness

**本节交付 · Deliverable**　排除假日后的复算 · holiday check

[敏感性分析 · Sensitivity analysis](#t89-02) · [稳健性检验 · Robustness check](#t89-04) · [外部效度 · External validity](#o12-11) · [季节性分解 · Seasonal decomposition](#38-11) · [空间自相关 · Spatial autocorrelation](#38-13)

<a id="t89-02"></a>

### 敏感性分析 · Sensitivity analysis

[89.15　敏感性与稳健性 · Sensitivity and robustness](project-89.md#s15)　·　`T89.02`

改变一项合理假设再核对结论。<br>
Vary a plausible assumption and recheck the conclusion.

![敏感性分析 · Sensitivity analysis](figures/px-89-02.png)

全样本 → 去节假日 → 再估计 · All → Subset → Refit

**初阶 · Beginner**　用开放出行数据研究周末时长差异。用“全样本 → 去节假日 → 再估计”演示敏感性分析，让我指出在哪一步可以看出效果。

Study weekend trip duration using open data. Show sensitivity analysis with “All → Subset → Refit”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对敏感性与稳健性，把“全样本 → 去节假日 → 再估计”换成[我的材料]里的例子。保留敏感性分析的关键关系，做出排除假日后的复算并标一处可能失败的地方。

For sensitivity and robustness, adapt “All → Subset → Refit” to [my material]. Show how sensitivity analysis works in the new case. Produce this evidence — holiday check. Mark one possible failure.

**高阶 · Advanced**　作为研究方法审稿人，审查[我的排除假日后的复算]中的敏感性分析。已知“方向反转时应报告依赖条件”。去掉节假日记录，再报告变化的方向和量级。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a methods reviewer, review sensitivity analysis in [my holiday check]. Use this criterion — Report conditions when direction reverses. Exclude holidays and report direction and magnitude of change. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　方向反转时应报告依赖条件。

Report conditions when direction reverses.

[↑ 89.15](#89-15) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="t89-04"></a>

### 稳健性检验 · Robustness check

[89.15　敏感性与稳健性 · Sensitivity and robustness](project-89.md#s15)　·　`T89.04`

用合理替代分析观察主结论是否保持。<br>
Test a finding under a defensible alternative.

![稳健性检验 · Robustness check](figures/px-89-04.png)

均值 → 中位数 → 对照 · Mean → Median → Compare

**初阶 · Beginner**　用开放出行数据研究周末时长差异。用“均值 → 中位数 → 对照”演示稳健性检验，让我指出在哪一步可以看出效果。

Study weekend trip duration using open data. Show robustness check with “Mean → Median → Compare”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对敏感性与稳健性，把“均值 → 中位数 → 对照”换成[我的材料]里的例子。保留稳健性检验的关键关系，做出排除假日后的复算并标一处可能失败的地方。

For sensitivity and robustness, adapt “Mean → Median → Compare” to [my material]. Show how robustness check works in the new case. Produce this evidence — holiday check. Mark one possible failure.

**高阶 · Advanced**　作为研究方法审稿人，审查[我的排除假日后的复算]中的稳健性检验。已知“两种统计量不同要解释各自目标”。把均值改为中位数，解释比较对象有何改变。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a methods reviewer, review robustness check in [my holiday check]. Use this criterion — Explain the estimand behind each statistic. Switch from mean to median and explain the change in estimand. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　两种统计量不同要解释各自目标。

Explain the estimand behind each statistic.

[↑ 89.15](#89-15) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="o12-11"></a>

### 外部效度 · External validity

[89.15　敏感性与稳健性 · Sensitivity and robustness](project-89.md#s15)　·　`o12.11`

研究结果能否推广到其他人群或环境。<br>
How far findings generalize beyond the study setting.

![外部效度 · External validity](../04-学习与研究/12-论文阅读/figures/12-11.png)

图例练习 · Illustration exercise<br>
原任务 练习用虚构摘要。某校 60 名自愿参加者自行选择阅读组或练习组，各 30 人。 两周后同一测验中，练习组平均 82 分，阅读组 76 分。未报告前测或分数离散程度。 参考片段 能问“两组末测平均差多少”，不能直接问“练习让每个人提高了多少”。 按以下新条件处理 若研究对象改为全校学生，还缺什么信息？ 分开讨论样本如何进入研究和组别如何形成。<br>
Original task — Fictional abstract: 60 student volunteers at one school chose practice or reading, 30 per group. Two weeks later mean scores on one test were 82 and 76 respectively. No baseline or spread is reported. Reference — We can ask about the final mean difference. We cannot establish how much each student improved. Apply this change — Can this stand for the whole school? Separate recruitment from group assignment.

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“敏感性与稳健性”这一步，用一个小例子说明外部效度。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show external validity in a small example for sensitivity and robustness. Name a clue I can find in the result.

**中阶 · Intermediate**　把“研究结果能否推广到其他人群或环境”用在[我的排除假日后的复算]里。给出运用外部效度之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my holiday check] — How far findings generalize beyond the study setting. Show before and after versions for external validity. Mark one change and explain how to check it.

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的排除假日后的复算]。按“研究结果能否推广到其他人群或环境”判断外部效度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my holiday check] for external validity. Apply this definition — How far findings generalize beyond the study setting. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 想把结论推广到全校，先要知道哪些学生有机会入样。组内人数相等也无法修复招募遗漏。

In the illustrated case — Schoolwide claims depend on who could enter the sample. Balanced groups cannot fill gaps in recruitment.

[↑ 89.15](#89-15) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="38-11"></a>

### 季节性分解 · Seasonal decomposition

[89.15　敏感性与稳健性 · Sensitivity and robustness](project-89.md#s15)　·　`38.11`

把序列拆成趋势、季节和残差成分。<br>
Splitting a series into trend, seasonal, and residual parts.

![季节性分解 · Seasonal decomposition](figures/38-11.png)

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“敏感性与稳健性”这一步，用一个小例子说明季节性分解。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show seasonal decomposition in a small example for sensitivity and robustness. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出排除假日后的复算，标出季节性分解的依据。原练习是“并列原序列、趋势、季节分量与剩余波动，回测预测误差”。写出迁移到敏感性与稳健性时必须改动的一个假设。

Use [my inputs] to produce this evidence — holiday check. Mark an example of seasonal decomposition. Compare with the reference exercise “Compare the series, trend, seasonal component and remainder and backtest forecasts”. Which assumption changes for sensitivity and robustness?

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的排除假日后的复算]。按“把序列拆成趋势、季节和残差成分”判断季节性分解是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my holiday check] for seasonal decomposition. Apply this definition — Splitting a series into trend, seasonal, and residual parts. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直接拟合会把周期性当成趋势外推。

Direct fitting treats cycles as trend and extrapolates wrongly.

[↑ 89.15](#89-15) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="38-13"></a>

### 空间自相关 · Spatial autocorrelation

[89.15　敏感性与稳健性 · Sensitivity and robustness](project-89.md#s15)　·　`38.13`

相邻区域数值趋于相似的现象。<br>
Tendency for nearby areas to have similar values.

![空间自相关 · Spatial autocorrelation](figures/38-13.png)

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“敏感性与稳健性”这一步，用一个小例子说明空间自相关。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show spatial autocorrelation in a small example for sensitivity and robustness. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出排除假日后的复算，标出空间自相关的依据。原练习是“先定义邻接规则，再比较不同空间权重下的莫兰指数”。写出迁移到敏感性与稳健性时必须改动的一个假设。

Use [my inputs] to produce this evidence — holiday check. Mark an example of spatial autocorrelation. Compare with the reference exercise “Define neighbors and compare Moran’s I across spatial weighting schemes”. Which assumption changes for sensitivity and robustness?

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的排除假日后的复算]。按“相邻区域数值趋于相似的现象”判断空间自相关是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my holiday check] for spatial autocorrelation. Apply this definition — Tendency for nearby areas to have similar values. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　忽略空间依赖会让标准误偏小、显著性虚高。

Ignoring spatial dependence understates standard errors and inflates significance.

[↑ 89.15](#89-15) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="89-16"></a>

## 89.16　复现和计算环境 · Reproducibility

**本节交付 · Deliverable**　一键复算说明 · rerun guide

[复现包 · Reproduction package](#t89-01) · [随机种子 · Random seed](#28-04) · [依赖锁定 · Dependency lock](#40-11) · [版本控制 · Version control](#08-13) · [测试夹具 · Test fixture](#o17-26) · [断言 · Assertion](#o17-31)

<a id="t89-01"></a>

### 复现包 · Reproduction package

[89.16　复现和计算环境 · Reproducibility](project-89.md#s16)　·　`T89.01`

汇集数据出处、环境和重建步骤。<br>
Bundle provenance, environment and rebuild steps.

![复现包 · Reproduction package](figures/px-89-01.png)

输入 → 代码 → 表格 · Data → Code → Table

**初阶 · Beginner**　用开放出行数据研究周末时长差异。用“输入 → 代码 → 表格”演示复现包，让我指出在哪一步可以看出效果。

Study weekend trip duration using open data. Show reproduction package with “Data → Code → Table”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对复现和计算环境，把“输入 → 代码 → 表格”换成[我的材料]里的例子。保留复现包的关键关系，做出一键复算说明并标一处可能失败的地方。

For reproducibility, adapt “Data → Code → Table” to [my material]. Show how reproduction package works in the new case. Produce this evidence — rerun guide. Mark one possible failure.

**高阶 · Advanced**　作为研究方法审稿人，审查[我的一键复算说明]中的复现包。已知“别人需要知道具体输入版本”。让同伴只依据说明在干净环境重建第一张表。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a methods reviewer, review reproduction package in [my rerun guide]. Use this criterion — Specify exact inputs for independent reruns. Ask a peer to rebuild table one in a clean environment. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　别人需要知道具体输入版本。

Specify exact inputs for independent reruns.

[↑ 89.16](#89-16) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="28-04"></a>

### 随机种子 · Random seed

[89.16　复现和计算环境 · Reproducibility](project-89.md#s16)　·　`28.04`

控制伪随机序列起始值的整数。<br>
Integer that sets the pseudo-random sequence.

![随机种子 · Random seed](figures/28-04.png)

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“复现和计算环境”这一步，用一个小例子说明随机种子。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show random seed in a small example for reproducibility. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出一键复算说明，标出随机种子的依据。原练习是“固定种子后重跑同一组抽样实验”。写出迁移到复现和计算环境时必须改动的一个假设。

Use [my inputs] to produce this evidence — rerun guide. Mark an example of random seed. Compare with the reference exercise “Rerun sampling with the same fixed seed”. Which assumption changes for reproducibility?

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的一键复算说明]。按“控制伪随机序列起始值的整数”判断随机种子是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my rerun guide] for random seed. Apply this definition — Integer that sets the pseudo-random sequence. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　先固定算法、种子与调用顺序，才容易区分代码变化和抽样波动。

Holding the algorithm, seed and draw order fixed helps separate code changes from sampling noise.

[↑ 89.16](#89-16) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-11"></a>

### 依赖锁定 · Dependency lock

[89.16　复现和计算环境 · Reproducibility](project-89.md#s16)　·　`40.11`

固定第三方组件版本的记录文件。<br>
A record file pinning third-party component versions.

![依赖锁定 · Dependency lock](figures/40-11.png)

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“复现和计算环境”这一步，用一个小例子说明依赖锁定。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show dependency lock in a small example for reproducibility. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出一键复算说明，标出依赖锁定的依据。原练习是“对比示例锁文件的版本变化，列出需要重测的项目”。写出迁移到复现和计算环境时必须改动的一个假设。

Use [my inputs] to produce this evidence — rerun guide. Mark an example of dependency lock. Compare with the reference exercise “Compare version changes in sample lockfiles and list items to retest”. Which assumption changes for reproducibility?

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的一键复算说明]。按“固定第三方组件版本的记录文件”判断依赖锁定是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my rerun guide] for dependency lock. Apply this definition — A record file pinning third-party component versions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　未锁版本会在某天突然引入不兼容变更。

Unlocked versions can suddenly introduce breaking changes.

[↑ 89.16](#89-16) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-13"></a>

### 版本控制 · Version control

[89.16　复现和计算环境 · Reproducibility](project-89.md#s16)　·　`08.13`

对提示词做编号存档便于回溯。<br>
Numbering and archiving prompts for traceability.

![版本控制 · Version control](figures/08-13.png)

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“复现和计算环境”这一步，用一个小例子说明版本控制。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show version control in a small example for reproducibility. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出一键复算说明，标出版本控制的依据。原练习是“每次修改保存为新版本号并记录改动”。写出迁移到复现和计算环境时必须改动的一个假设。

Use [my inputs] to produce this evidence — rerun guide. Mark an example of version control. Compare with the reference exercise “Save each edit as a new version noting changes”. Which assumption changes for reproducibility?

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的一键复算说明]。按“对提示词做编号存档便于回溯”判断版本控制是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my rerun guide] for version control. Apply this definition — Numbering and archiving prompts for traceability. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　覆盖旧版后无法复现曾经有效的配置。

Overwriting loses the configuration that once worked.

[↑ 89.16](#89-16) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-26"></a>

### 测试夹具 · Test fixture

[89.16　复现和计算环境 · Reproducibility](project-89.md#s16)　·　`o17.26`

复测需要的已知数据和环境。<br>
Known data and environment for repeated tests.

![测试夹具 · Test fixture](../06-编程与数据/17-报错排查/figures/17-26.png)

图例练习 · Illustration exercise<br>
本地Python练习。项目里有data/list.txt， 脚本放在项目根目录， 换目录运行时读取相对路径报FileNotFoundError。搭建临时样例。 在临时目录建立同样层级并写入一行已知内容。<br>
Local Python exercise. The project contains data/list.txt and a root-level script. Reading the relative path from another directory raises FileNotFoundError. Create a temporary fixture. Mirror the tree in a temporary directory with one known line.

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“复现和计算环境”这一步，用一个小例子说明测试夹具。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show test fixture in a small example for reproducibility. Name a clue I can find in the result.

**中阶 · Intermediate**　把“复测需要的已知数据和环境”用在[我的一键复算说明]里。给出运用测试夹具之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my rerun guide] — Known data and environment for repeated tests. Show before and after versions for test fixture. Mark one change and explain how to check it.

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的一键复算说明]。按“复测需要的已知数据和环境”判断测试夹具是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my rerun guide] for test fixture. Apply this definition — Known data and environment for repeated tests. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 可控数据便于区分路径错和内容错。

In the illustrated case — Controlled input isolates location from data problems.

[↑ 89.16](#89-16) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-31"></a>

### 断言 · Assertion

[89.16　复现和计算环境 · Reproducibility](project-89.md#s16)　·　`o17.31`

把预期条件写成可自动检查的表达式。<br>
An automatically checked expectation.

![断言 · Assertion](../06-编程与数据/17-报错排查/figures/17-31.png)

图例练习 · Illustration exercise<br>
本地Python练习。项目里有data/list.txt， 脚本放在项目根目录， 换目录运行时读取相对路径报FileNotFoundError。 验证读出的名单。在测试中比较两处启动的完整结果与预期。<br>
Local Python exercise. The project contains data/list.txt and a root-level script. Reading the relative path from another directory raises FileNotFoundError. Verify the loaded list. Assert both launches match the full expected output.

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“复现和计算环境”这一步，用一个小例子说明断言。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show assertion in a small example for reproducibility. Name a clue I can find in the result.

**中阶 · Intermediate**　把“把预期条件写成可自动检查的表达式”用在[我的一键复算说明]里。给出运用断言之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my rerun guide] — An automatically checked expectation. Show before and after versions for assertion. Mark one change and explain how to check it.

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的一键复算说明]。按“把预期条件写成可自动检查的表达式”判断断言是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my rerun guide] for assertion. Apply this definition — An automatically checked expectation. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 两次都读空也可能彼此相同。

In the illustrated case — Two empty outputs can match each other.

[↑ 89.16](#89-16) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="89-17"></a>

## 89.17　图表与可访问性 · Figures

**本节交付 · Deliverable**　可读图注 · accessible caption

[坐标轴标签 · Axis label](#04-15) · [图表类型匹配 · Chart-type fit](#38-14) · [替代文字 · Alt text](#56-01) · [图表转述 · Chart transcription](#56-02) · [视觉编码 · Visual encoding](#01-06) · [图例 · Legend](#01-07)

<a id="04-15"></a>

### 坐标轴标签 · Axis label

[89.17　图表与可访问性 · Figures](project-89.md#s17)　·　`04.15`

图表横纵轴所代表的变量与单位。<br>
Variables and units shown on chart axes.

![坐标轴标签 · Axis label](figures/04-15.png)

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“图表与可访问性”这一步，用一个小例子说明坐标轴标签。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show axis label in a small example for figures. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出可读图注，标出坐标轴标签的依据。原练习是“给每个轴加上变量名单位和测量工具”。写出迁移到图表与可访问性时必须改动的一个假设。

Use [my inputs] to produce this evidence — accessible caption. Mark an example of axis label. Compare with the reference exercise “Add variable name unit and instrument to each axis”. Which assumption changes for figures?

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的可读图注]。按“图表横纵轴所代表的变量与单位”判断坐标轴标签是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my accessible caption] for axis label. Apply this definition — Variables and units shown on chart axes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　缺单位的图让审稿人无法复现数值含义。

Missing units prevent reviewers from interpreting values.

[↑ 89.17](#89-17) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="38-14"></a>

### 图表类型匹配 · Chart-type fit

[89.17　图表与可访问性 · Figures](project-89.md#s17)　·　`38.14`

根据数据结构和目的选择合适图形。<br>
Choosing the right graphic for the data structure and purpose.

![图表类型匹配 · Chart-type fit](figures/38-14.png)

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“图表与可访问性”这一步，用一个小例子说明图表类型匹配。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show chart-type fit in a small example for figures. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出可读图注，标出图表类型匹配的依据。原练习是“比较类别用条形图而非饼图”。写出迁移到图表与可访问性时必须改动的一个假设。

Use [my inputs] to produce this evidence — accessible caption. Mark an example of chart-type fit. Compare with the reference exercise “Use bar charts instead of pie charts for category comparison”. Which assumption changes for figures?

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的可读图注]。按“根据数据结构和目的选择合适图形”判断图表类型匹配是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my accessible caption] for chart-type fit. Apply this definition — Choosing the right graphic for the data structure and purpose. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　饼图难以精确比较多个扇区大小。

Pie slices are hard to compare precisely when there are many categories.

[↑ 89.17](#89-17) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-01"></a>

### 替代文字 · Alt text

[89.17　图表与可访问性 · Figures](project-89.md#s17)　·　`56.01`

替图片写的简短文字说明。<br>
A short written description of an image.

![替代文字 · Alt text](figures/56-01.png)

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“图表与可访问性”这一步，用一个小例子说明替代文字。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show alt text in a small example for figures. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出可读图注，标出替代文字的依据。原练习是“为信息图写一句说明并另附长描述”。写出迁移到图表与可访问性时必须改动的一个假设。

Use [my inputs] to produce this evidence — accessible caption. Mark an example of alt text. Compare with the reference exercise “Write a concise alt label and add a long description for the infographic”. Which assumption changes for figures?

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的可读图注]。按“替图片写的简短文字说明”判断替代文字是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my accessible caption] for alt text. Apply this definition — A short written description of an image. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　关键信息要有文字等价物，复杂图表的一句话通常无法保留全部比较关系。

Key information needs a text equivalent. A single line rarely preserves every comparison in a complex chart.

[↑ 89.17](#89-17) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-02"></a>

### 图表转述 · Chart transcription

[89.17　图表与可访问性 · Figures](project-89.md#s17)　·　`56.02`

把图表数据改写成文字。<br>
Rewriting chart data as text.

![图表转述 · Chart transcription](figures/56-02.png)

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“图表与可访问性”这一步，用一个小例子说明图表转述。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show chart transcription in a small example for figures. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出可读图注，标出图表转述的依据。原练习是“列出标题、坐标轴和关键数值”。写出迁移到图表与可访问性时必须改动的一个假设。

Use [my inputs] to produce this evidence — accessible caption. Mark an example of chart transcription. Compare with the reference exercise “List the title, axes, and key values”. Which assumption changes for figures?

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的可读图注]。按“把图表数据改写成文字”判断图表转述是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my accessible caption] for chart transcription. Apply this definition — Rewriting chart data as text. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看图形会漏掉趋势与异常。

Reading only the graphic misses trends and outliers.

[↑ 89.17](#89-17) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="01-06"></a>

### 视觉编码 · Visual encoding

[89.17　图表与可访问性 · Figures](project-89.md#s17)　·　`01.06`

用位置、长度或形状等属性表达数据。<br>
Representing data through position, length or shape.

![视觉编码 · Visual encoding](figures/01-06.png)

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“图表与可访问性”这一步，用一个小例子说明视觉编码。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show visual encoding in a small example for figures. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出可读图注，标出视觉编码的依据。原练习是“把数量映射为共用零点的长度，把类别另用符号表示”。写出迁移到图表与可访问性时必须改动的一个假设。

Use [my inputs] to produce this evidence — accessible caption. Mark an example of visual encoding. Compare with the reference exercise “Map quantities to lengths on a common baseline and categories to symbols”. Which assumption changes for figures?

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的可读图注]。按“用位置、长度或形状等属性表达数据”判断视觉编码是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my accessible caption] for visual encoding. Apply this definition — Representing data through position, length or shape. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　用同一视觉属性同时表示两种含义容易误读。

Using the same channel for different meanings invites confusion.

[↑ 89.17](#89-17) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="01-07"></a>

### 图例 · Legend

[89.17　图表与可访问性 · Figures](project-89.md#s17)　·　`01.07`

说明地图符号含义的对照表。<br>
Key explaining map symbols.

![图例 · Legend](figures/01-07.png)

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“图表与可访问性”这一步，用一个小例子说明图例。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show legend in a small example for figures. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出可读图注，标出图例的依据。原练习是“在角落放图例并逐项对应符号”。写出迁移到图表与可访问性时必须改动的一个假设。

Use [my inputs] to produce this evidence — accessible caption. Mark an example of legend. Compare with the reference exercise “Place a legend in the corner matching each symbol”. Which assumption changes for figures?

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的可读图注]。按“说明地图符号含义的对照表”判断图例是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my accessible caption] for legend. Apply this definition — Key explaining map symbols. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有图例读者猜不出符号代表什么。

Without a legend readers cannot decode the symbols.

[↑ 89.17](#89-17) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="89-18"></a>

## 89.18　写作和局限 · Manuscript and limits

**本节交付 · Deliverable**　主张与局限对照 · claim boundaries

[研究局限 · Study limitations](#o12-3) · [逻辑流 · Logical flow](#04-13) · [引文漂移 · Citation drift](#04-14) · [事实限定 · Factual limitation](#34-07)

<a id="o12-3"></a>

### 研究局限 · Study limitations

[89.18　写作和局限 · Manuscript and limits](project-89.md#s18)　·　`o12.3`

限制结论解释和适用范围的条件。<br>
Conditions limiting interpretation and applicability.

![研究局限 · Study limitations](../04-学习与研究/12-论文阅读/figures/12-03.png)

图例练习 · Illustration exercise<br>
阅读一份虚构调查。80名自愿答卷者中48人偏好电子书，未提供发放总量。 做一页汇报。写一句观察和一个能改变解读的追问。<br>
Read a fictional survey. 48 of 80 volunteers prefer ebooks. Invitation count unknown. Draft one slide. Pair one observation with a question that could change interpretation.

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“写作和局限”这一步，用一个小例子说明研究局限。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show study limitations in a small example for manuscript and limits. Name a clue I can find in the result.

**中阶 · Intermediate**　把“限制结论解释和适用范围的条件”用在[我的主张与局限对照]里。给出运用研究局限之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my claim boundaries] — Conditions limiting interpretation and applicability. Show before and after versions for study limitations. Mark one change and explain how to check it.

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的主张与局限对照]。按“限制结论解释和适用范围的条件”判断研究局限是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my claim boundaries] for study limitations. Apply this definition — Conditions limiting interpretation and applicability. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 提问聚焦证据缺口。推算值需要可追溯的分母。

In the illustrated case — Focused questions surface missing evidence. Derived values need traceable denominators.

[↑ 89.18](#89-18) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="04-13"></a>

### 逻辑流 · Logical flow

[89.18　写作和局限 · Manuscript and limits](project-89.md#s18)　·　`04.13`

段落之间承接推进的论证链条。<br>
Argument chain linking paragraphs forward.

![逻辑流 · Logical flow](figures/04-13.png)

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“写作和局限”这一步，用一个小例子说明逻辑流。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show logical flow in a small example for manuscript and limits. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出主张与局限对照，标出逻辑流的依据。原练习是“写完初稿后只读每段首句检查是否连贯”。写出迁移到写作和局限时必须改动的一个假设。

Use [my inputs] to produce this evidence — claim boundaries. Mark an example of logical flow. Compare with the reference exercise “Read only first sentences of each paragraph to check coherence”. Which assumption changes for manuscript and limits?

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的主张与局限对照]。按“段落之间承接推进的论证链条”判断逻辑流是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my claim boundaries] for logical flow. Apply this definition — Argument chain linking paragraphs forward. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　跳读发现断裂说明读者也会迷失主线。

Jumps reveal breaks that also confuse readers.

[↑ 89.18](#89-18) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="04-14"></a>

### 引文漂移 · Citation drift

[89.18　写作和局限 · Manuscript and limits](project-89.md#s18)　·　`04.14`

转引过程中作者年份或页码逐渐失真。<br>
Author year or page numbers drifting through secondary citation.

![引文漂移 · Citation drift](figures/04-14.png)

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“写作和局限”这一步，用一个小例子说明引文漂移。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show citation drift in a small example for manuscript and limits. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出主张与局限对照，标出引文漂移的依据。原练习是“回到原始文献逐条核对引文、原句的限定条件和具体位置”。写出迁移到写作和局限时必须改动的一个假设。

Use [my inputs] to produce this evidence — claim boundaries. Mark an example of citation drift. Compare with the reference exercise “Verify each citation, its qualifiers and its exact location in the original work”. Which assumption changes for manuscript and limits?

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的主张与局限对照]。按“转引过程中作者年份或页码逐渐失真”判断引文漂移是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my claim boundaries] for citation drift. Apply this definition — Author year or page numbers drifting through secondary citation. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　二手转引会把别人的笔误带进你的论文。

Secondary citations propagate others typos into your paper.

[↑ 89.18](#89-18) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="34-07"></a>

### 事实限定 · Factual limitation

[89.18　写作和局限 · Manuscript and limits](project-89.md#s18)　·　`34.07`

声明中只陈述已确认内容。<br>
Stating only confirmed facts in a statement.

![事实限定 · Factual limitation](figures/34-07.png)

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“写作和局限”这一步，用一个小例子说明事实限定。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show factual limitation in a small example for manuscript and limits. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出主张与局限对照，标出事实限定的依据。原练习是“拆分已证实、待核实的信息，写明下次更新安排”。写出迁移到写作和局限时必须改动的一个假设。

Use [my inputs] to produce this evidence — claim boundaries. Mark an example of factual limitation. Compare with the reference exercise “Separate verified facts from open questions and indicate the next update”. Which assumption changes for manuscript and limits?

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的主张与局限对照]。按“声明中只陈述已确认内容”判断事实限定是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my claim boundaries] for factual limitation. Apply this definition — Stating only confirmed facts in a statement. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　过度承诺会在后续进展中反噬信任。

Overcommitting damages trust when progress lags.

[↑ 89.18](#89-18) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="89-19"></a>

## 89.19　同行评阅与修订 · Review and revision

**本节交付 · Deliverable**　逐条回复稿 · rebuttal

[逐条回复 · Point-by-point response](#04-16) · [追问预案 · Follow-up preparation](#04-18) · [修订标记 · Redline](#54-02) · [差异清单 · Delta list](#10-03)

<a id="04-16"></a>

### 逐条回复 · Point-by-point response

[89.19　同行评阅与修订 · Review and revision](project-89.md#s19)　·　`04.16`

针对审稿人每条意见逐一回应。<br>
Addressing each reviewer comment individually.

![逐条回复 · Point-by-point response](figures/04-16.png)

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“同行评阅与修订”这一步，用一个小例子说明逐条回复。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show point-by-point response in a small example for review and revision. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出逐条回复稿，标出逐条回复的依据。原练习是“把审稿意见编号后逐条写出修改位置与理由”。写出迁移到同行评阅与修订时必须改动的一个假设。

Use [my inputs] to produce this evidence — rebuttal. Mark an example of point-by-point response. Compare with the reference exercise “Number each comment and state revision location plus rationale”. Which assumption changes for review and revision?

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的逐条回复稿]。按“针对审稿人每条意见逐一回应”判断逐条回复是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my rebuttal] for point-by-point response. Apply this definition — Addressing each reviewer comment individually. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　笼统说已修改会让编辑怀疑遗漏了某条。

Vague replies make editors suspect some comments were ignored.

[↑ 89.19](#89-19) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="04-18"></a>

### 追问预案 · Follow-up preparation

[89.19　同行评阅与修订 · Review and revision](project-89.md#s19)　·　`04.18`

答辩前预判评委可能提出的质疑点。<br>
Anticipating likely examiner challenges in advance.

![追问预案 · Follow-up preparation](figures/04-18.png)

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“同行评阅与修订”这一步，用一个小例子说明追问预案。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show follow-up preparation in a small example for review and revision. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出逐条回复稿，标出追问预案的依据。原练习是“把方法局限和替代解释写成三张提示卡”。写出迁移到同行评阅与修订时必须改动的一个假设。

Use [my inputs] to produce this evidence — rebuttal. Mark an example of follow-up preparation. Compare with the reference exercise “Write three cue cards covering limitations and alternative explanations”. Which assumption changes for review and revision?

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的逐条回复稿]。按“答辩前预判评委可能提出的质疑点”判断追问预案是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my rebuttal] for follow-up preparation. Apply this definition — Anticipating likely examiner challenges in advance. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　临场编造解释会暴露准备不足。

Improvised answers expose insufficient preparation.

[↑ 89.19](#89-19) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="54-02"></a>

### 修订标记 · Redline

[89.19　同行评阅与修订 · Review and revision](project-89.md#s19)　·　`54.02`

并列显示新旧合同条款的差异。<br>
A side-by-side list showing changes between versions.

![修订标记 · Redline](figures/54-02.png)

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“同行评阅与修订”这一步，用一个小例子说明修订标记。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show redline in a small example for review and revision. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出逐条回复稿，标出修订标记的依据。原练习是“标记删除、新增和修改的条款并附页码”。写出迁移到同行评阅与修订时必须改动的一个假设。

Use [my inputs] to produce this evidence — rebuttal. Mark an example of redline. Compare with the reference exercise “Mark deleted, added and revised clauses with page numbers”. Which assumption changes for review and revision?

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的逐条回复稿]。按“并列显示新旧合同条款的差异”判断修订标记是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my rebuttal] for redline. Apply this definition — A side-by-side list showing changes between versions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　一个条件词的增删也可能改变读法，应保留两版原句和位置。

One qualifier can change the reading. Keep both versions and locations.

[↑ 89.19](#89-19) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="10-03"></a>

### 差异清单 · Delta list

[89.19　同行评阅与修订 · Review and revision](project-89.md#s19)　·　`10.03`

逐条列出两份文件的增删改。<br>
Itemized additions, deletions and changes between files.

![差异清单 · Delta list](figures/10-03.png)

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“同行评阅与修订”这一步，用一个小例子说明差异清单。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show delta list in a small example for review and revision. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出逐条回复稿，标出差异清单的依据。原练习是“按条款编号并列两版并标出改动”。写出迁移到同行评阅与修订时必须改动的一个假设。

Use [my inputs] to produce this evidence — rebuttal. Mark an example of delta list. Compare with the reference exercise “Align clauses by number and mark every change”. Which assumption changes for review and revision?

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的逐条回复稿]。按“逐条列出两份文件的增删改”判断差异清单是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my rebuttal] for delta list. Apply this definition — Itemized additions, deletions and changes between files. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　漏掉被移动而非删除的条款会误判。

Moved clauses can be mistaken for deletions.

[↑ 89.19](#89-19) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="89-20"></a>

## 89.20　发布与更正 · Archive and correction

**本节交付 · Deliverable**　更正和归档清单 · archive record

[版本标记 · Version tag](#03-15) · [引证溯源 · Citation tracing](#09-01) · [更正留痕 · Correction log](#09-13) · [来源定位符 · Source locator](#t69-04) · [恢复验证 · Restore verification](#t86-04)

<a id="03-15"></a>

### 版本标记 · Version tag

[89.20　发布与更正 · Archive and correction](project-89.md#s20)　·　`03.15`

文档修改处标注的变更标识。<br>
A marker showing what changed in a document.

![版本标记 · Version tag](figures/03-15.png)

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“发布与更正”这一步，用一个小例子说明版本标记。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show version tag in a small example for archive and correction. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出更正和归档清单，标出版本标记的依据。原练习是“每次改动在行尾加上作者和日期”。写出迁移到发布与更正时必须改动的一个假设。

Use [my inputs] to produce this evidence — archive record. Mark an example of version tag. Compare with the reference exercise “Add author and date at the end of every edit”. Which assumption changes for archive and correction?

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的更正和归档清单]。按“文档修改处标注的变更标识”判断版本标记是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my archive record] for version tag. Apply this definition — A marker showing what changed in a document. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有版本标记就无法追溯谁改了什么。

Without version tags nobody can trace who changed what.

[↑ 89.20](#89-20) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="09-01"></a>

### 引证溯源 · Citation tracing

[89.20　发布与更正 · Archive and correction](project-89.md#s20)　·　`09.01`

为每个论断标注可复核的出处。<br>
Attach a verifiable source to every claim.

![引证溯源 · Citation tracing](figures/09-01.png)

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“发布与更正”这一步，用一个小例子说明引证溯源。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show citation tracing in a small example for archive and correction. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出更正和归档清单，标出引证溯源的依据。原练习是“在笔记里逐条记录作者、日期和链接”。写出迁移到发布与更正时必须改动的一个假设。

Use [my inputs] to produce this evidence — archive record. Mark an example of citation tracing. Compare with the reference exercise “Log author, date and URL for each note”. Which assumption changes for archive and correction?

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的更正和归档清单]。按“为每个论断标注可复核的出处”判断引证溯源是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my archive record] for citation tracing. Apply this definition — Attach a verifiable source to every claim. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有出处的结论无法被复核。把主张连回原始材料。多次转载可能全部来自同一份报告。

Claims without sources cannot be verified. Trace each claim to its origin. Several stories can cite a single report.

[↑ 89.20](#89-20) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="09-13"></a>

### 更正留痕 · Correction log

[89.20　发布与更正 · Archive and correction](project-89.md#s20)　·　`09.13`

记录错误发现与修正过程的清单。<br>
A record of errors found and fixes made.

![更正留痕 · Correction log](figures/09-13.png)

**初阶 · Beginner**　用开放出行数据研究周末时长差异。在“发布与更正”这一步，用一个小例子说明更正留痕。指出我能在成品中找到的线索。

Study weekend trip duration using open data. Show correction log in a small example for archive and correction. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出更正和归档清单，标出更正留痕的依据。原练习是“在文末写明更正时间与内容”。写出迁移到发布与更正时必须改动的一个假设。

Use [my inputs] to produce this evidence — archive record. Mark an example of correction log. Compare with the reference exercise “State what was corrected and when”. Which assumption changes for archive and correction?

**高阶 · Advanced**　请以研究方法审稿人的视角审查[我的更正和归档清单]。按“记录错误发现与修正过程的清单”判断更正留痕是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a methods reviewer, review [my archive record] for correction log. Apply this definition — A record of errors found and fixes made. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　不留痕的修改让读者无从查证。

Unlogged edits leave readers unable to verify.

[↑ 89.20](#89-20) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="t69-04"></a>

### 来源定位符 · Source locator

[89.20　发布与更正 · Archive and correction](project-89.md#s20)　·　`T69.04`

把引文定位到固定版本的段落。<br>
Locate a passage in a stated edition.

![来源定位符 · Source locator](figures/px-69-04.png)

版本 → 页码 → 段落 · v3 → 12 → 4

**初阶 · Beginner**　用开放出行数据研究周末时长差异。用“版本 → 页码 → 段落”演示来源定位符，让我指出在哪一步可以看出效果。

Study weekend trip duration using open data. Show source locator with “v3 → 12 → 4”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对发布与更正，把“版本 → 页码 → 段落”换成[我的材料]里的例子。保留来源定位符的关键关系，做出更正和归档清单并标一处可能失败的地方。

For archive and correction, adapt “v3 → 12 → 4” to [my material]. Show how source locator works in the new case. Produce this evidence — archive record. Mark one possible failure.

**高阶 · Advanced**　作为研究方法审稿人，审查[我的更正和归档清单]中的来源定位符。已知“仅有标题很难重现原引用”。新版多一页前言，检查旧引文跳到哪里。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a methods reviewer, review source locator in [my archive record]. Use this criterion — Titles alone rarely recover a passage. Add a preface page and follow the old citation. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　仅有标题很难重现原引用。

Titles alone rarely recover a passage.

[↑ 89.20](#89-20) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

<a id="t86-04"></a>

### 恢复验证 · Restore verification

[89.20　发布与更正 · Archive and correction](project-89.md#s20)　·　`T86.04`

把副本恢复到隔离位置并检查是否可用。<br>
Restore to an isolated location and verify usability.

![恢复验证 · Restore verification](figures/px-86-04.png)

副本 → 空目录 → 打开 · Copy → Empty → Open

**初阶 · Beginner**　用开放出行数据研究周末时长差异。用“副本 → 空目录 → 打开”演示恢复验证，让我指出在哪一步可以看出效果。

Study weekend trip duration using open data. Show restore verification with “Copy → Empty → Open”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对发布与更正，把“副本 → 空目录 → 打开”换成[我的材料]里的例子。保留恢复验证的关键关系，做出更正和归档清单并标一处可能失败的地方。

For archive and correction, adapt “Copy → Empty → Open” to [my material]. Show how restore verification works in the new case. Produce this evidence — archive record. Mark one possible failure.

**高阶 · Advanced**　作为研究方法审稿人，审查[我的更正和归档清单]中的恢复验证。已知“有备份记录不代表内容可读”。还原三份样图后逐一打开并比对版本。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a methods reviewer, review restore verification in [my archive record]. Use this criterion — Backup logs cannot prove readability. Open all three restored images and compare versions. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　有备份记录不代表内容可读。

Backup logs cannot prove readability.

[↑ 89.20](#89-20) · [项目 · Project](project-89.md) · [总目录 · All studios](PROJECTS.md)

[89　科研项目完整流程 · Research projects](project-89.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p89)

[89.01–89.14](cards-89-1.md) · [89.15–89.20](cards-89-2.md)
