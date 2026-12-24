<a id="start"></a>

# 39　机器学习与模型开发 · Machine learning & model development　/　工作室 · Studio

[全部工作室 · All studios](STUDIOS.md)　/　[原分区 · Original](39.md)　/　[13 项练习 · Labs](#tasks)　/　[研究 · Research](#reading)　/　[评分 · Review](STUDIOS.md#review)

**模型基线 · Baseline**　遮住图底的结论，先写下 A、B 分别支持什么判断。
Cover the conclusion. What can you infer from A and B separately?

![模型基线 · Baseline — 100 例 · 100 cases · A 正确 95 · 95 correct · B 稀有类 0/5 · Rare 0 of 5 · 总准确率可能掩盖整类漏判。 · Overall accuracy can conceal an entire missed class.](figures/studio-39.png)

<a id="courses"></a>

## 两份资料怎样一起用 · Reading two teaching resources together

**斯坦福大学 · Stanford University**　[CS229 机器学习项目 · CS229 machine learning project](https://cs229.stanford.edu/projects-backup-spring2020.html)

以一个实际问题组织项目，并用报告和演示沟通方法及结果。
Develop a real problem as a project and communicate methods and results through a report and presentation.

**加州大学伯克利分校 Data 8 · UC Berkeley Data 8**　[配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。
Link computation to inference, experiments and causal questions.

**课程分析 · Analysis**

模型报告要解释改进来自哪里，推断训练会追问测试集来自哪里。先排除同源样本，再解释分数变化。
A model report must explain gains. Inference asks where the test set comes from. Check shared origins before interpreting a score change.

**课堂评议 · Critique**

把简单基线和新模型放到同一留出集。总体提升时，哪类错误可能增加？
Compare a baseline and new model on the same holdout. Which errors could rise while the aggregate improves?

**两轮提交 · Two submissions**

1. 给出一组可复核的对照实验和记录格式。
   Specify a reproducible comparison and recording format.
2. 检查测试数据是否泄漏，列出分组误差和不适合上线的条件。
   Check leakage, subgroup errors and what would block deployment.

本页的变式、数据和评议由本项目设计。图示用于理解术语，练习可以另换场景。研究只提供方法参考。
The variants, data and critiques are original teaching examples. Diagrams illustrate concepts and may use a different scene. Readings inform the method.

<a id="tasks"></a>

## 选一项练习 · Choose a lab

| ID | 任务 · Task | 只改一件事 · Change one condition |
| --- | --- | --- |
| 39.01 | [问题定义与基线模型 · Problem framing and baselines](#t39-01) | 对照模型只报多数类 · Majority-only baseline |
| 39.02 | [训练数据整理与标注 · Training data and annotation](#t39-02) | 两位标注者争议一例 · One disputed label |
| 39.03 | [特征设计与数据泄漏检查 · Features and leakage checks](#t39-03) | 同源样本跨数据集 · Related records cross splits |
| 39.04 | [训练集划分与交叉验证 · Splits and cross-validation](#t39-04) | 稀有类别只剩一例 · One rare example |
| 39.05 | [分类、回归与聚类 · Classification, regression and clustering](#t39-05) | 验证误差连续上升 · Validation error rises |
| 39.06 | [文本分类、检索与摘要 · Text classification, retrieval and summarization](#t39-06) | 同词位于不同语境 · Same term, different contexts |
| 39.07 | [图像识别与目标检测 · Image classification and detection](#t39-07) | 目标部分遮挡 · Partial occlusion |
| 39.08 | [推荐与排序系统 · Recommendations and ranking](#t39-08) | 漏掉少数类 · Minority missed |
| 39.09 | [模型微调与实验对比 · Fine-tuning experiments](#t39-09) | 步长缩小十倍 · Tenth of the step size |
| 39.10 | [评估指标与错误分析 · Metrics and error analysis](#t39-10) | 类别极不均衡 · Severe imbalance |
| 39.11 | [模型解释与偏差评估 · Explainability and bias reviews](#t39-11) | 特征高度相关 · Correlated features |
| 39.12 | [模型部署、漂移与监测 · Deployment and drift monitoring](#t39-12) | 使用环境换季 · Season change |
| 39.13 | [推理速度与资源预算 · Inference performance and costs](#t39-13) | 并发用户翻倍 · Concurrency doubles |

<a id="reading"></a>

## 研究怎样改变练习 · Research into practice

先选一篇，写下你愿意借用的一种方法和不能套用的一个结论。把这两句附在高阶提示词后。
Choose a reading. Append one method you can borrow and one inference you would withhold to the advanced prompt.

- [R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　研究用自然与合成的近义重复样本检验模型泛化，区分表面改写和真正的新问题。 **课堂应用与边界**　将同源变体放在同一数据划分内。换措辞并不自动构成独立测试。
  - The study uses natural and synthetic semantic duplicates to examine shallow generalisation. **Application and limits**　Group related variants in the same split. Rewording alone cannot ensure independence.
- [R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11)　智能体评估研究考察辅助条件和判分标准怎样改变基准解读。 **课堂应用与边界**　分别记录工具权限、提示与完成判据。条件改变后分数不可直接比较。
  - An agent evaluation study examines how scaffolding and scoring criteria affect benchmark interpretation. **Application and limits**　Log tools, hints and completion criteria. Scores across different setups need qualification.

---

<a id="t39-01"></a>

## 39.01　问题定义与基线模型 · Problem framing and baselines

[本章目录 · Tasks](#tasks)　/　[原课中文](39.md#zh-39-01) · [Original EN](39.md#en-39-01)　/　[课程对读 · Courses](#courses)

**基线模型 · Baseline model**　不依赖复杂算法的简单参照模型。 A simple reference model without complex algorithms.

![基线模型 · Baseline model — 不依赖复杂算法的简单参照模型。 A simple reference model without complex algorithms.](figures/39-01.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“基线模型”检查多数类基线的逐类召回。
Link computation to inference, experiments and causal questions. For this exercise, use Baseline model to examine recall by class at baseline.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 先跑随机猜测或均值预测再比较改进幅度 | 对照模型只报多数类 | 多数类基线的逐类召回 |
| Run a random guess or mean prediction before comparing improvements | Majority-only baseline | recall by class at baseline |

**初阶 · Beginner**

> 我在做「问题定义与基线模型」。用一个虚构小例子教我什么是“基线模型”。先跑随机猜测或均值预测再比较改进幅度。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Problem framing and baselines. Teach me “Baseline model” with a small fictional example. Run a random guess or mean prediction before comparing improvements. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「问题定义与基线模型」的基线模型。A 版先这样做。先跑随机猜测或均值预测再比较改进幅度。B 版只改这个条件——对照模型只报多数类。把变化与不变量分列。提交多数类基线的逐类召回。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Baseline model in Problem framing and baselines. Version A — Run a random guess or mean prediction before comparing improvements. Change only this condition in B — Majority-only baseline. Compare what changes and what holds. Document recall by class at baseline. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以机器学习工程师的视角评审「问题定义与基线模型」。材料为[任务定义、数据划分、基线与误差样本]。本题要检查基线模型。先跑随机猜测或均值预测再比较改进幅度。先记录原判断，再引入情境“对照模型只报多数类”。检查测试数据是否泄漏，列出分组误差和不适合上线的条件。给出一组可复核的对照实验和记录格式。重点复核多数类基线的逐类召回。解释取舍时考虑这一点——没有参照就无法判断新模型是否真的有效。未实测的部分写成待验证假设。

> Review Problem framing and baselines in the role of the machine learning engineer using fictional or redacted material. Use [Objective, splits, baseline and error samples]. Focus on Baseline model. Run a random guess or mean prediction before comparing improvements. Record the initial decision before the change “Majority-only baseline”. Check leakage, subgroup errors and what would block deployment. Specify a reproducible comparison and recording format. Verify recall by class at baseline. Justify your decision in light of this observation — Without a reference you cannot judge if a new model truly helps. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

没有参照就无法判断新模型是否真的有效。
Without a reference you cannot judge if a new model truly helps.

**方法借鉴 · Method transfer**　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12413)

将同源变体放在同一数据划分内。换措辞并不自动构成独立测试。 哪一点也适用于“对照模型只报多数类”的情境？
Group related variants in the same split. Rewording alone cannot ensure independence. Which part transfers to the variation “Majority-only baseline”?


---

<a id="t39-02"></a>

## 39.02　训练数据整理与标注 · Training data and annotation

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C573　数据标注团队与质控 · Annotation operations](prompts/cases-04.md#c573)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-04.md#c573)

> 把[标签定义]改成互斥判断题，给边界例子和双人分歧仲裁步骤。
>
> Turn [labels] into exclusive tests with edge cases and adjudication.

[本章目录 · Tasks](#tasks)　/　[原课中文](39.md#zh-39-02) · [Original EN](39.md#en-39-02)　/　[课程对读 · Courses](#courses)

**标注一致性 · Label consistency**　不同标注者对同一样本给出相同标签的程度。 How often different annotators assign the same label to the same sample.

![标注一致性 · Label consistency — 不同标注者对同一样本给出相同标签的程度。 How often different annotators assign the same label to the same sample.](figures/39-02.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“标注一致性”检查争议样本与标注准则。
Link computation to inference, experiments and causal questions. For this exercise, use Label consistency to examine disputed example and rule.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用同一批样本让两人独立标注并计算一致率 | 两位标注者争议一例 | 争议样本与标注准则 |
| Have two people label the same samples and compute agreement | One disputed label | disputed example and rule |

**初阶 · Beginner**

> 我在做「训练数据整理与标注」。用一个虚构小例子教我什么是“标注一致性”。用同一批样本让两人独立标注并计算一致率。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Training data and annotation. Teach me “Label consistency” with a small fictional example. Have two people label the same samples and compute agreement. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「训练数据整理与标注」的标注一致性。A 版先这样做。用同一批样本让两人独立标注并计算一致率。B 版只改这个条件——两位标注者争议一例。把变化与不变量分列。提交争议样本与标注准则。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Label consistency in Training data and annotation. Version A — Have two people label the same samples and compute agreement. Change only this condition in B — One disputed label. Compare what changes and what holds. Document disputed example and rule. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以机器学习工程师的视角评审「训练数据整理与标注」。材料为[任务定义、数据划分、基线与误差样本]。本题要检查标注一致性。用同一批样本让两人独立标注并计算一致率。先记录原判断，再引入情境“两位标注者争议一例”。检查测试数据是否泄漏，列出分组误差和不适合上线的条件。给出一组可复核的对照实验和记录格式。重点复核争议样本与标注准则。解释取舍时考虑这一点——标签混乱会让模型学到互相矛盾的规则。未实测的部分写成待验证假设。

> Review Training data and annotation in the role of the machine learning engineer using fictional or redacted material. Use [Objective, splits, baseline and error samples]. Focus on Label consistency. Have two people label the same samples and compute agreement. Record the initial decision before the change “One disputed label”. Check leakage, subgroup errors and what would block deployment. Specify a reproducible comparison and recording format. Verify disputed example and rule. Justify your decision in light of this observation — Conflicting labels teach the model contradictory rules. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

标签混乱会让模型学到互相矛盾的规则。
Conflicting labels teach the model contradictory rules.

**方法借鉴 · Method transfer**　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12413)

将同源变体放在同一数据划分内。换措辞并不自动构成独立测试。 哪一点也适用于“两位标注者争议一例”的情境？
Group related variants in the same split. Rewording alone cannot ensure independence. Which part transfers to the variation “One disputed label”?


---

<a id="t39-03"></a>

## 39.03　特征设计与数据泄漏检查 · Features and leakage checks

[本章目录 · Tasks](#tasks)　/　[原课中文](39.md#zh-39-03) · [Original EN](39.md#en-39-03)　/　[课程对读 · Courses](#courses)

**数据泄漏 · Data leakage**　测试信息在训练阶段提前进入模型。 Test information entering training before evaluation.

![数据泄漏 · Data leakage — 测试信息在训练阶段提前进入模型。 Test information entering training before evaluation.](figures/39-03.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“数据泄漏”检查跨集合的同源编号。
Link computation to inference, experiments and causal questions. For this exercise, use Data leakage to examine shared origin IDs across splits.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 检查特征是否由未来时间戳或目标变量生成 | 同源样本跨数据集 | 跨集合的同源编号 |
| Check whether features come from future timestamps or the target variable | Related records cross splits | shared origin IDs across splits |

**初阶 · Beginner**

> 我在做「特征设计与数据泄漏检查」。用一个虚构小例子教我什么是“数据泄漏”。检查特征是否由未来时间戳或目标变量生成。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Features and leakage checks. Teach me “Data leakage” with a small fictional example. Check whether features come from future timestamps or the target variable. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「特征设计与数据泄漏检查」的数据泄漏。A 版先这样做。检查特征是否由未来时间戳或目标变量生成。B 版只改这个条件——同源样本跨数据集。把变化与不变量分列。提交跨集合的同源编号。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Data leakage in Features and leakage checks. Version A — Check whether features come from future timestamps or the target variable. Change only this condition in B — Related records cross splits. Compare what changes and what holds. Document shared origin IDs across splits. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以机器学习工程师的视角评审「特征设计与数据泄漏检查」。材料为[任务定义、数据划分、基线与误差样本]。本题要检查数据泄漏。检查特征是否由未来时间戳或目标变量生成。先记录原判断，再引入情境“同源样本跨数据集”。检查测试数据是否泄漏，列出分组误差和不适合上线的条件。给出一组可复核的对照实验和记录格式。重点复核跨集合的同源编号。解释取舍时考虑这一点——泄漏会让离线分数虚高上线后骤降。未实测的部分写成待验证假设。

> Review Features and leakage checks in the role of the machine learning engineer using fictional or redacted material. Use [Objective, splits, baseline and error samples]. Focus on Data leakage. Check whether features come from future timestamps or the target variable. Record the initial decision before the change “Related records cross splits”. Check leakage, subgroup errors and what would block deployment. Specify a reproducible comparison and recording format. Verify shared origin IDs across splits. Justify your decision in light of this observation — Leakage inflates offline scores then collapses after launch. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

泄漏会让离线分数虚高上线后骤降。
Leakage inflates offline scores then collapses after launch.

**方法借鉴 · Method transfer**　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12413)

将同源变体放在同一数据划分内。换措辞并不自动构成独立测试。 哪一点也适用于“同源样本跨数据集”的情境？
Group related variants in the same split. Rewording alone cannot ensure independence. Which part transfers to the variation “Related records cross splits”?


---

<a id="t39-04"></a>

## 39.04　训练集划分与交叉验证 · Splits and cross-validation

[本章目录 · Tasks](#tasks)　/　[原课中文](39.md#zh-39-04) · [Original EN](39.md#en-39-04)　/　[课程对读 · Courses](#courses)

**分层抽样 · Stratified sampling**　先按类别分组，再在每组内抽样。 Sampling within groups defined before the draw.

![分层抽样 · Stratified sampling — 先按类别分组，再在每组内抽样。 Sampling within groups defined before the draw.](figures/39-04.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“分层抽样”检查稀有类无法分层的记录。
Link computation to inference, experiments and causal questions. For this exercise, use Stratified sampling to examine rare class split limitation.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 按类别比例随机分配训练验证测试集 | 稀有类别只剩一例 | 稀有类无法分层的记录 |
| Randomly split train, validation, and test sets by class ratio | One rare example | rare class split limitation |

**初阶 · Beginner**

> 我在做「训练集划分与交叉验证」。用一个虚构小例子教我什么是“分层抽样”。按类别比例随机分配训练验证测试集。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Splits and cross-validation. Teach me “Stratified sampling” with a small fictional example. Randomly split train, validation, and test sets by class ratio. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「训练集划分与交叉验证」的分层抽样。A 版先这样做。按类别比例随机分配训练验证测试集。B 版只改这个条件——稀有类别只剩一例。把变化与不变量分列。提交稀有类无法分层的记录。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Stratified sampling in Splits and cross-validation. Version A — Randomly split train, validation, and test sets by class ratio. Change only this condition in B — One rare example. Compare what changes and what holds. Document rare class split limitation. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以机器学习工程师的视角评审「训练集划分与交叉验证」。材料为[任务定义、数据划分、基线与误差样本]。本题要检查分层抽样。按类别比例随机分配训练验证测试集。先记录原判断，再引入情境“稀有类别只剩一例”。检查测试数据是否泄漏，列出分组误差和不适合上线的条件。给出一组可复核的对照实验和记录格式。重点复核稀有类无法分层的记录。解释取舍时考虑这一点——小类被抽走过多时模型学不到少数情况。未实测的部分写成待验证假设。

> Review Splits and cross-validation in the role of the machine learning engineer using fictional or redacted material. Use [Objective, splits, baseline and error samples]. Focus on Stratified sampling. Randomly split train, validation, and test sets by class ratio. Record the initial decision before the change “One rare example”. Check leakage, subgroup errors and what would block deployment. Specify a reproducible comparison and recording format. Verify rare class split limitation. Justify your decision in light of this observation — Oversampling away rare classes leaves them underrepresented. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

小类被抽走过多时模型学不到少数情况。
Oversampling away rare classes leaves them underrepresented.

**方法借鉴 · Method transfer**　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12413)

将同源变体放在同一数据划分内。换措辞并不自动构成独立测试。 哪一点也适用于“稀有类别只剩一例”的情境？
Group related variants in the same split. Rewording alone cannot ensure independence. Which part transfers to the variation “One rare example”?


---

<a id="t39-05"></a>

## 39.05　分类、回归与聚类 · Classification, regression and clustering

[本章目录 · Tasks](#tasks)　/　[原课中文](39.md#zh-39-05) · [Original EN](39.md#en-39-05)　/　[课程对读 · Courses](#courses)

**过拟合 · Overfitting**　模型记住训练噪声而非学习规律。 Memorizing training noise instead of learning patterns.

![过拟合 · Overfitting — 模型记住训练噪声而非学习规律。 Memorizing training noise instead of learning patterns.](figures/39-05.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“过拟合”检查训练与验证误差拐点。
Link computation to inference, experiments and causal questions. For this exercise, use Overfitting to examine training and validation turning points.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 比较训练误差与验证误差的差距 | 验证误差连续上升 | 训练与验证误差拐点 |
| Compare the gap between training and validation error | Validation error rises | training and validation turning points |

**初阶 · Beginner**

> 我在做「分类、回归与聚类」。用一个虚构小例子教我什么是“过拟合”。比较训练误差与验证误差的差距。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Classification, regression and clustering. Teach me “Overfitting” with a small fictional example. Compare the gap between training and validation error. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「分类、回归与聚类」的过拟合。A 版先这样做。比较训练误差与验证误差的差距。B 版只改这个条件——验证误差连续上升。把变化与不变量分列。提交训练与验证误差拐点。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Overfitting in Classification, regression and clustering. Version A — Compare the gap between training and validation error. Change only this condition in B — Validation error rises. Compare what changes and what holds. Document training and validation turning points. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以机器学习工程师的视角评审「分类、回归与聚类」。材料为[任务定义、数据划分、基线与误差样本]。本题要检查过拟合。比较训练误差与验证误差的差距。先记录原判断，再引入情境“验证误差连续上升”。检查测试数据是否泄漏，列出分组误差和不适合上线的条件。给出一组可复核的对照实验和记录格式。重点复核训练与验证误差拐点。解释取舍时考虑这一点——训练误差持续下降而验证误差回升，是泛化变差的信号。未实测的部分写成待验证假设。

> Review Classification, regression and clustering in the role of the machine learning engineer using fictional or redacted material. Use [Objective, splits, baseline and error samples]. Focus on Overfitting. Compare the gap between training and validation error. Record the initial decision before the change “Validation error rises”. Check leakage, subgroup errors and what would block deployment. Specify a reproducible comparison and recording format. Verify training and validation turning points. Justify your decision in light of this observation — Falling training error alongside rising validation error signals poorer generalization. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

训练误差持续下降而验证误差回升，是泛化变差的信号。
Falling training error alongside rising validation error signals poorer generalization.

**方法借鉴 · Method transfer**　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12413)

将同源变体放在同一数据划分内。换措辞并不自动构成独立测试。 哪一点也适用于“验证误差连续上升”的情境？
Group related variants in the same split. Rewording alone cannot ensure independence. Which part transfers to the variation “Validation error rises”?


---

<a id="t39-06"></a>

## 39.06　文本分类、检索与摘要 · Text classification, retrieval and summarization

[本章目录 · Tasks](#tasks)　/　[原课中文](39.md#zh-39-06) · [Original EN](39.md#en-39-06)　/　[课程对读 · Courses](#courses)

**嵌入向量 · Embedding vector**　把词语映射到连续数值空间的表示。 A continuous numeric representation of a word.

![嵌入向量 · Embedding vector — 把词语映射到连续数值空间的表示。 A continuous numeric representation of a word.](figures/39-06.png)

**课程方法 · Course lens**　[斯坦福大学 · Stanford University — CS229 机器学习项目 · CS229 machine learning project](https://cs229.stanford.edu/projects-backup-spring2020.html)

以一个实际问题组织项目，并用报告和演示沟通方法及结果。 本题用“嵌入向量”检查同词不同上下文的近邻。
Develop a real problem as a project and communicate methods and results through a report and presentation. For this exercise, use Embedding vector to examine neighbours by word context.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 对比词频检索和向量检索对同义改写的命中结果 | 同词位于不同语境 | 同词不同上下文的近邻 |
| Compare word-count and vector retrieval on paraphrases | Same term, different contexts | neighbours by word context |

**初阶 · Beginner**

> 我在做「文本分类、检索与摘要」。用一个虚构小例子教我什么是“嵌入向量”。对比词频检索和向量检索对同义改写的命中结果。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Text classification, retrieval and summarization. Teach me “Embedding vector” with a small fictional example. Compare word-count and vector retrieval on paraphrases. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「文本分类、检索与摘要」的嵌入向量。A 版先这样做。对比词频检索和向量检索对同义改写的命中结果。B 版只改这个条件——同词位于不同语境。把变化与不变量分列。提交同词不同上下文的近邻。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Embedding vector in Text classification, retrieval and summarization. Version A — Compare word-count and vector retrieval on paraphrases. Change only this condition in B — Same term, different contexts. Compare what changes and what holds. Document neighbours by word context. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以机器学习工程师的视角评审「文本分类、检索与摘要」。材料为[任务定义、数据划分、基线与误差样本]。本题要检查嵌入向量。对比词频检索和向量检索对同义改写的命中结果。先记录原判断，再引入情境“同词位于不同语境”。检查测试数据是否泄漏，列出分组误差和不适合上线的条件。给出一组可复核的对照实验和记录格式。重点复核同词不同上下文的近邻。解释取舍时考虑这一点——没有共同关键词的句子也可能在说同一件事。未实测的部分写成待验证假设。

> Review Text classification, retrieval and summarization in the role of the machine learning engineer using fictional or redacted material. Use [Objective, splits, baseline and error samples]. Focus on Embedding vector. Compare word-count and vector retrieval on paraphrases. Record the initial decision before the change “Same term, different contexts”. Check leakage, subgroup errors and what would block deployment. Specify a reproducible comparison and recording format. Verify neighbours by word context. Justify your decision in light of this observation — Two sentences can mean the same thing without sharing keywords. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

没有共同关键词的句子也可能在说同一件事。
Two sentences can mean the same thing without sharing keywords.

**方法借鉴 · Method transfer**　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12413)

将同源变体放在同一数据划分内。换措辞并不自动构成独立测试。 哪一点也适用于“同词位于不同语境”的情境？
Group related variants in the same split. Rewording alone cannot ensure independence. Which part transfers to the variation “Same term, different contexts”?


---

<a id="t39-07"></a>

## 39.07　图像识别与目标检测 · Image classification and detection

[本章目录 · Tasks](#tasks)　/　[原课中文](39.md#zh-39-07) · [Original EN](39.md#en-39-07)　/　[课程对读 · Courses](#courses)

**边界框 · Bounding box**　包围目标的矩形坐标区域。 The rectangular coordinates enclosing a target.

![边界框 · Bounding box — 包围目标的矩形坐标区域。 The rectangular coordinates enclosing a target.](figures/39-07.png)

**课程方法 · Course lens**　[斯坦福大学 · Stanford University — CS229 机器学习项目 · CS229 machine learning project](https://cs229.stanford.edu/projects-backup-spring2020.html)

以一个实际问题组织项目，并用报告和演示沟通方法及结果。 本题用“边界框”检查可见部分与标框边界。
Develop a real problem as a project and communicate methods and results through a report and presentation. For this exercise, use Bounding box to examine visible extent and box.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 标注时画紧目标边缘避免包含背景 | 目标部分遮挡 | 可见部分与标框边界 |
| Draw tight boxes around targets without extra background | Partial occlusion | visible extent and box |

**初阶 · Beginner**

> 我在做「图像识别与目标检测」。用一个虚构小例子教我什么是“边界框”。标注时画紧目标边缘避免包含背景。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Image classification and detection. Teach me “Bounding box” with a small fictional example. Draw tight boxes around targets without extra background. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「图像识别与目标检测」的边界框。A 版先这样做。标注时画紧目标边缘避免包含背景。B 版只改这个条件——目标部分遮挡。把变化与不变量分列。提交可见部分与标框边界。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Bounding box in Image classification and detection. Version A — Draw tight boxes around targets without extra background. Change only this condition in B — Partial occlusion. Compare what changes and what holds. Document visible extent and box. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以机器学习工程师的视角评审「图像识别与目标检测」。材料为[任务定义、数据划分、基线与误差样本]。本题要检查边界框。标注时画紧目标边缘避免包含背景。先记录原判断，再引入情境“目标部分遮挡”。检查测试数据是否泄漏，列出分组误差和不适合上线的条件。给出一组可复核的对照实验和记录格式。重点复核可见部分与标框边界。解释取舍时考虑这一点——框太松会把背景误判为物体的一部分。未实测的部分写成待验证假设。

> Review Image classification and detection in the role of the machine learning engineer using fictional or redacted material. Use [Objective, splits, baseline and error samples]. Focus on Bounding box. Draw tight boxes around targets without extra background. Record the initial decision before the change “Partial occlusion”. Check leakage, subgroup errors and what would block deployment. Specify a reproducible comparison and recording format. Verify visible extent and box. Justify your decision in light of this observation — Loose boxes make background part of the object. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

框太松会把背景误判为物体的一部分。
Loose boxes make background part of the object.

**方法借鉴 · Method transfer**　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12413)

将同源变体放在同一数据划分内。换措辞并不自动构成独立测试。 哪一点也适用于“目标部分遮挡”的情境？
Group related variants in the same split. Rewording alone cannot ensure independence. Which part transfers to the variation “Partial occlusion”?


---

<a id="t39-08"></a>

## 39.08　推荐与排序系统 · Recommendations and ranking

[本章目录 · Tasks](#tasks)　/　[原课中文](39.md#zh-39-08) · [Original EN](39.md#en-39-08)　/　[课程对读 · Courses](#courses)

**召回率 · Recall**　相关项目中被正确找出的比例。 The fraction of relevant items correctly retrieved.

![召回率 · Recall — 相关项目中被正确找出的比例。 The fraction of relevant items correctly retrieved.](figures/39-08.png)

**课程方法 · Course lens**　[斯坦福大学 · Stanford University — CS229 机器学习项目 · CS229 machine learning project](https://cs229.stanford.edu/projects-backup-spring2020.html)

以一个实际问题组织项目，并用报告和演示沟通方法及结果。 本题用“召回率”检查少数类漏判的数量。
Develop a real problem as a project and communicate methods and results through a report and presentation. For this exercise, use Recall to examine minority false negatives.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 调整阈值直到召回率达到业务要求 | 漏掉少数类 | 少数类漏判的数量 |
| Adjust the threshold until recall meets the business requirement | Minority missed | minority false negatives |

**初阶 · Beginner**

> 我在做「推荐与排序系统」。用一个虚构小例子教我什么是“召回率”。调整阈值直到召回率达到业务要求。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Recommendations and ranking. Teach me “Recall” with a small fictional example. Adjust the threshold until recall meets the business requirement. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「推荐与排序系统」的召回率。A 版先这样做。调整阈值直到召回率达到业务要求。B 版只改这个条件——漏掉少数类。把变化与不变量分列。提交少数类漏判的数量。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Recall in Recommendations and ranking. Version A — Adjust the threshold until recall meets the business requirement. Change only this condition in B — Minority missed. Compare what changes and what holds. Document minority false negatives. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以机器学习工程师的视角评审「推荐与排序系统」。材料为[任务定义、数据划分、基线与误差样本]。本题要检查召回率。调整阈值直到召回率达到业务要求。先记录原判断，再引入情境“漏掉少数类”。检查测试数据是否泄漏，列出分组误差和不适合上线的条件。给出一组可复核的对照实验和记录格式。重点复核少数类漏判的数量。解释取舍时考虑这一点——只看准确率会漏掉用户真正需要的内容。未实测的部分写成待验证假设。

> Review Recommendations and ranking in the role of the machine learning engineer using fictional or redacted material. Use [Objective, splits, baseline and error samples]. Focus on Recall. Adjust the threshold until recall meets the business requirement. Record the initial decision before the change “Minority missed”. Check leakage, subgroup errors and what would block deployment. Specify a reproducible comparison and recording format. Verify minority false negatives. Justify your decision in light of this observation — Accuracy alone misses content users actually need. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只看准确率会漏掉用户真正需要的内容。
Accuracy alone misses content users actually need.

**方法借鉴 · Method transfer**　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12413)

将同源变体放在同一数据划分内。换措辞并不自动构成独立测试。 哪一点也适用于“漏掉少数类”的情境？
Group related variants in the same split. Rewording alone cannot ensure independence. Which part transfers to the variation “Minority missed”?


---

<a id="t39-09"></a>

## 39.09　模型微调与实验对比 · Fine-tuning experiments

[本章目录 · Tasks](#tasks)　/　[原课中文](39.md#zh-39-09) · [Original EN](39.md#en-39-09)　/　[课程对读 · Courses](#courses)

**学习率 · Learning rate**　每次参数更新步长的大小。 The step size for each parameter update.

![学习率 · Learning rate — 每次参数更新步长的大小。 The step size for each parameter update.](figures/39-09.png)

**课程方法 · Course lens**　[斯坦福大学 · Stanford University — CS229 机器学习项目 · CS229 machine learning project](https://cs229.stanford.edu/projects-backup-spring2020.html)

以一个实际问题组织项目，并用报告和演示沟通方法及结果。 本题用“学习率”检查同一训练轮次的损失值。
Develop a real problem as a project and communicate methods and results through a report and presentation. For this exercise, use Learning rate to examine loss at matched steps.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 从较小值开始逐步放大观察损失曲线 | 步长缩小十倍 | 同一训练轮次的损失值 |
| Start small and increase while watching the loss curve | Tenth of the step size | loss at matched steps |

**初阶 · Beginner**

> 我在做「模型微调与实验对比」。用一个虚构小例子教我什么是“学习率”。从较小值开始逐步放大观察损失曲线。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Fine-tuning experiments. Teach me “Learning rate” with a small fictional example. Start small and increase while watching the loss curve. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「模型微调与实验对比」的学习率。A 版先这样做。从较小值开始逐步放大观察损失曲线。B 版只改这个条件——步长缩小十倍。把变化与不变量分列。提交同一训练轮次的损失值。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Learning rate in Fine-tuning experiments. Version A — Start small and increase while watching the loss curve. Change only this condition in B — Tenth of the step size. Compare what changes and what holds. Document loss at matched steps. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以机器学习工程师的视角评审「模型微调与实验对比」。材料为[任务定义、数据划分、基线与误差样本]。本题要检查学习率。从较小值开始逐步放大观察损失曲线。先记录原判断，再引入情境“步长缩小十倍”。检查测试数据是否泄漏，列出分组误差和不适合上线的条件。给出一组可复核的对照实验和记录格式。重点复核同一训练轮次的损失值。解释取舍时考虑这一点——步长过大导致震荡甚至发散。未实测的部分写成待验证假设。

> Review Fine-tuning experiments in the role of the machine learning engineer using fictional or redacted material. Use [Objective, splits, baseline and error samples]. Focus on Learning rate. Start small and increase while watching the loss curve. Record the initial decision before the change “Tenth of the step size”. Check leakage, subgroup errors and what would block deployment. Specify a reproducible comparison and recording format. Verify loss at matched steps. Justify your decision in light of this observation — Too large a step causes oscillation or divergence. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

步长过大导致震荡甚至发散。
Too large a step causes oscillation or divergence.

**方法借鉴 · Method transfer**　[R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11)　/　[研究原文 · Source](https://arxiv.org/abs/2609.09218)

分别记录工具权限、提示与完成判据。条件改变后分数不可直接比较。 哪一点也适用于“步长缩小十倍”的情境？
Log tools, hints and completion criteria. Scores across different setups need qualification. Which part transfers to the variation “Tenth of the step size”?


---

<a id="t39-10"></a>

## 39.10　评估指标与错误分析 · Metrics and error analysis

**[加练 M155　分类器什么时候应该多报少漏 · Set a classification threshold for a queue · Practice](fieldbook/practice-26.md#m155)**

> 用[虚构工单分数、人工标签与每日复核容量]试三个阈值。列误报、漏报和排队量，找哪些阈值超过承接能力。

> Try three cutoffs on [fictional tickets, human labels and review capacity]. Report false alarms, misses and queue load against capacity.

[本章目录 · Tasks](#tasks)　/　[原课中文](39.md#zh-39-10) · [Original EN](39.md#en-39-10)　/　[课程对读 · Courses](#courses)

**混淆矩阵 · Confusion matrix**　展示各类别预测与实际对应关系的表格。 A table showing predicted versus actual categories.

![混淆矩阵 · Confusion matrix — 展示各类别预测与实际对应关系的表格。 A table showing predicted versus actual categories.](figures/39-10.png)

**课程方法 · Course lens**　[加州大学伯克利分校 Data 8 · UC Berkeley Data 8 — 配套开放教材 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

把计算方法、统计推断、实验与因果问题结合起来。 本题用“混淆矩阵”检查每类真实数与预测数。
Link computation to inference, experiments and causal questions. For this exercise, use Confusion matrix to examine true and predicted counts by class.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 逐格查看哪两类最容易被搞混 | 类别极不均衡 | 每类真实数与预测数 |
| Inspect which two classes are most often confused | Severe imbalance | true and predicted counts by class |

**初阶 · Beginner**

> 我在做「评估指标与错误分析」。用一个虚构小例子教我什么是“混淆矩阵”。逐格查看哪两类最容易被搞混。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Metrics and error analysis. Teach me “Confusion matrix” with a small fictional example. Inspect which two classes are most often confused. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「评估指标与错误分析」的混淆矩阵。A 版先这样做。逐格查看哪两类最容易被搞混。B 版只改这个条件——类别极不均衡。把变化与不变量分列。提交每类真实数与预测数。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Confusion matrix in Metrics and error analysis. Version A — Inspect which two classes are most often confused. Change only this condition in B — Severe imbalance. Compare what changes and what holds. Document true and predicted counts by class. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以机器学习工程师的视角评审「评估指标与错误分析」。材料为[任务定义、数据划分、基线与误差样本]。本题要检查混淆矩阵。逐格查看哪两类最容易被搞混。先记录原判断，再引入情境“类别极不均衡”。检查测试数据是否泄漏，列出分组误差和不适合上线的条件。给出一组可复核的对照实验和记录格式。重点复核每类真实数与预测数。解释取舍时考虑这一点——只看总体准确率会掩盖关键类别的错误。未实测的部分写成待验证假设。

> Review Metrics and error analysis in the role of the machine learning engineer using fictional or redacted material. Use [Objective, splits, baseline and error samples]. Focus on Confusion matrix. Inspect which two classes are most often confused. Record the initial decision before the change “Severe imbalance”. Check leakage, subgroup errors and what would block deployment. Specify a reproducible comparison and recording format. Verify true and predicted counts by class. Justify your decision in light of this observation — Overall accuracy hides errors in critical classes. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只看总体准确率会掩盖关键类别的错误。
Overall accuracy hides errors in critical classes.

**方法借鉴 · Method transfer**　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12413)

将同源变体放在同一数据划分内。换措辞并不自动构成独立测试。 哪一点也适用于“类别极不均衡”的情境？
Group related variants in the same split. Rewording alone cannot ensure independence. Which part transfers to the variation “Severe imbalance”?


---

<a id="t39-11"></a>

## 39.11　模型解释与偏差评估 · Explainability and bias reviews

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C575　AI 公平性与群体差异评审 · AI fairness review](prompts/cases-04.md#c575)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-04.md#c575)

> 用[分组误差表]比较漏判与误判，标出样本太少而无法下结论的组。
>
> Compare misses and false alarms in [group errors] and flag undersampled groups.

[本章目录 · Tasks](#tasks)　/　[原课中文](39.md#zh-39-11) · [Original EN](39.md#en-39-11)　/　[课程对读 · Courses](#courses)

**SHAP值 · SHAP value**　相对于参考预测分配给各特征的贡献值。 A feature’s contribution relative to a reference prediction.

![SHAP值 · SHAP value — 相对于参考预测分配给各特征的贡献值。 A feature’s contribution relative to a reference prediction.](figures/39-11.png)

**课程方法 · Course lens**　[斯坦福大学 · Stanford University — CS229 机器学习项目 · CS229 machine learning project](https://cs229.stanford.edu/projects-backup-spring2020.html)

以一个实际问题组织项目，并用报告和演示沟通方法及结果。 本题用“SHAP值”检查相关特征的归因变化。
Develop a real problem as a project and communicate methods and results through a report and presentation. For this exercise, use SHAP value to examine attribution shift across correlated features.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 列出影响最大的特征、贡献方向和参考值，避免因果用语 | 特征高度相关 | 相关特征的归因变化 |
| Show the top features, signed contributions and reference value without causal wording | Correlated features | attribution shift across correlated features |

**初阶 · Beginner**

> 我在做「模型解释与偏差评估」。用一个虚构小例子教我什么是“SHAP值”。列出影响最大的特征、贡献方向和参考值，避免因果用语。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Explainability and bias reviews. Teach me “SHAP value” with a small fictional example. Show the top features, signed contributions and reference value without causal wording. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「模型解释与偏差评估」的SHAP值。A 版先这样做。列出影响最大的特征、贡献方向和参考值，避免因果用语。B 版只改这个条件——特征高度相关。把变化与不变量分列。提交相关特征的归因变化。缺少材料时写明怎样核实。

> Use [my material and goal] to practise SHAP value in Explainability and bias reviews. Version A — Show the top features, signed contributions and reference value without causal wording. Change only this condition in B — Correlated features. Compare what changes and what holds. Document attribution shift across correlated features. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以机器学习工程师的视角评审「模型解释与偏差评估」。材料为[任务定义、数据划分、基线与误差样本]。本题要检查SHAP值。列出影响最大的特征、贡献方向和参考值，避免因果用语。先记录原判断，再引入情境“特征高度相关”。检查测试数据是否泄漏，列出分组误差和不适合上线的条件。给出一组可复核的对照实验和记录格式。重点复核相关特征的归因变化。解释取舍时考虑这一点——解释模型使用了什么信息，不能据此断言现实中的因果关系。未实测的部分写成待验证假设。

> Review Explainability and bias reviews in the role of the machine learning engineer using fictional or redacted material. Use [Objective, splits, baseline and error samples]. Focus on SHAP value. Show the top features, signed contributions and reference value without causal wording. Record the initial decision before the change “Correlated features”. Check leakage, subgroup errors and what would block deployment. Specify a reproducible comparison and recording format. Verify attribution shift across correlated features. Justify your decision in light of this observation — Attribution explains a prediction, not causation in the world. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

解释模型使用了什么信息，不能据此断言现实中的因果关系。
Attribution explains a prediction, not causation in the world.

**方法借鉴 · Method transfer**　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12413)

将同源变体放在同一数据划分内。换措辞并不自动构成独立测试。 哪一点也适用于“特征高度相关”的情境？
Group related variants in the same split. Rewording alone cannot ensure independence. Which part transfers to the variation “Correlated features”?


---

<a id="t39-12"></a>

## 39.12　模型部署、漂移与监测 · Deployment and drift monitoring

[本章目录 · Tasks](#tasks)　/　[原课中文](39.md#zh-39-12) · [Original EN](39.md#en-39-12)　/　[课程对读 · Courses](#courses)

**概念漂移 · Concept drift**　相同输入条件下，实际结果的概率随时间改变。 A shift over time in outcome probabilities for the same inputs.

![概念漂移 · Concept drift — 相同输入条件下，实际结果的概率随时间改变。 A shift over time in outcome probabilities for the same inputs.](figures/39-12.png)

**课程方法 · Course lens**　[斯坦福大学 · Stanford University — CS229 机器学习项目 · CS229 machine learning project](https://cs229.stanford.edu/projects-backup-spring2020.html)

以一个实际问题组织项目，并用报告和演示沟通方法及结果。 本题用“概念漂移”检查跨季节的分组误差。
Develop a real problem as a project and communicate methods and results through a report and presentation. For this exercise, use Concept drift to examine error by season.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在相同特征区间内分月核对后来得到的真实标签 | 使用环境换季 | 跨季节的分组误差 |
| Compare observed labels over time within comparable feature groups | Season change | error by season |

**初阶 · Beginner**

> 我在做「模型部署、漂移与监测」。用一个虚构小例子教我什么是“概念漂移”。在相同特征区间内分月核对后来得到的真实标签。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Deployment and drift monitoring. Teach me “Concept drift” with a small fictional example. Compare observed labels over time within comparable feature groups. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「模型部署、漂移与监测」的概念漂移。A 版先这样做。在相同特征区间内分月核对后来得到的真实标签。B 版只改这个条件——使用环境换季。把变化与不变量分列。提交跨季节的分组误差。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Concept drift in Deployment and drift monitoring. Version A — Compare observed labels over time within comparable feature groups. Change only this condition in B — Season change. Compare what changes and what holds. Document error by season. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以机器学习工程师的视角评审「模型部署、漂移与监测」。材料为[任务定义、数据划分、基线与误差样本]。本题要检查概念漂移。在相同特征区间内分月核对后来得到的真实标签。先记录原判断，再引入情境“使用环境换季”。检查测试数据是否泄漏，列出分组误差和不适合上线的条件。给出一组可复核的对照实验和记录格式。重点复核跨季节的分组误差。解释取舍时考虑这一点——只看输入或预测分布不能确认结果规律已经改变。未实测的部分写成待验证假设。

> Review Deployment and drift monitoring in the role of the machine learning engineer using fictional or redacted material. Use [Objective, splits, baseline and error samples]. Focus on Concept drift. Compare observed labels over time within comparable feature groups. Record the initial decision before the change “Season change”. Check leakage, subgroup errors and what would block deployment. Specify a reproducible comparison and recording format. Verify error by season. Justify your decision in light of this observation — Changes in inputs or predictions alone cannot establish a changed outcome relationship. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只看输入或预测分布不能确认结果规律已经改变。
Changes in inputs or predictions alone cannot establish a changed outcome relationship.

**方法借鉴 · Method transfer**　[R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11)　/　[研究原文 · Source](https://arxiv.org/abs/2609.09218)

分别记录工具权限、提示与完成判据。条件改变后分数不可直接比较。 哪一点也适用于“使用环境换季”的情境？
Log tools, hints and completion criteria. Scores across different setups need qualification. Which part transfers to the variation “Season change”?


---

<a id="t39-13"></a>

## 39.13　推理速度与资源预算 · Inference performance and costs

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C577　模型推理成本与延迟优化 · Inference cost engineering](prompts/cases-04.md#c577)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-04.md#c577)

> 对照[基准记录]分开报告首响应、吞吐和单次成功成本，固定输入长度。
>
> Report first response, throughput and cost per success from [benchmark] at equal input lengths.

[本章目录 · Tasks](#tasks)　/　[原课中文](39.md#zh-39-13) · [Original EN](39.md#en-39-13)　/　[课程对读 · Courses](#courses)

**推理延迟 · Inference latency**　单次请求从输入到输出的耗时。 Time from input to output for one request.

![推理延迟 · Inference latency — 单次请求从输入到输出的耗时。 Time from input to output for one request.](figures/39-13.png)

**课程方法 · Course lens**　[斯坦福大学 · Stanford University — CS229 机器学习项目 · CS229 machine learning project](https://cs229.stanford.edu/projects-backup-spring2020.html)

以一个实际问题组织项目，并用报告和演示沟通方法及结果。 本题用“推理延迟”检查两档并发的尾部延迟。
Develop a real problem as a project and communicate methods and results through a report and presentation. For this exercise, use Inference latency to examine tail latency at both loads.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在目标硬件上实测P95延迟 | 并发用户翻倍 | 两档并发的尾部延迟 |
| Measure P95 latency on the target hardware | Concurrency doubles | tail latency at both loads |

**初阶 · Beginner**

> 我在做「推理速度与资源预算」。用一个虚构小例子教我什么是“推理延迟”。在目标硬件上实测P95延迟。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Inference performance and costs. Teach me “Inference latency” with a small fictional example. Measure P95 latency on the target hardware. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「推理速度与资源预算」的推理延迟。A 版先这样做。在目标硬件上实测P95延迟。B 版只改这个条件——并发用户翻倍。把变化与不变量分列。提交两档并发的尾部延迟。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Inference latency in Inference performance and costs. Version A — Measure P95 latency on the target hardware. Change only this condition in B — Concurrency doubles. Compare what changes and what holds. Document tail latency at both loads. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以机器学习工程师的视角评审「推理速度与资源预算」。材料为[任务定义、数据划分、基线与误差样本]。本题要检查推理延迟。在目标硬件上实测P95延迟。先记录原判断，再引入情境“并发用户翻倍”。检查测试数据是否泄漏，列出分组误差和不适合上线的条件。给出一组可复核的对照实验和记录格式。重点复核两档并发的尾部延迟。解释取舍时考虑这一点——平均速度达标但尾部请求仍会超时。未实测的部分写成待验证假设。

> Review Inference performance and costs in the role of the machine learning engineer using fictional or redacted material. Use [Objective, splits, baseline and error samples]. Focus on Inference latency. Measure P95 latency on the target hardware. Record the initial decision before the change “Concurrency doubles”. Check leakage, subgroup errors and what would block deployment. Specify a reproducible comparison and recording format. Verify tail latency at both loads. Justify your decision in light of this observation — Average speed passes while tail requests still time out. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

平均速度达标但尾部请求仍会超时。
Average speed passes while tail requests still time out.

**方法借鉴 · Method transfer**　[R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11)　/　[研究原文 · Source](https://arxiv.org/abs/2609.09218)

分别记录工具权限、提示与完成判据。条件改变后分数不可直接比较。 哪一点也适用于“并发用户翻倍”的情境？
Log tools, hints and completion criteria. Scores across different setups need qualification. Which part transfers to the variation “Concurrency doubles”?

[回到本章 · Top](#start)　/　[全部工作室 · All studios](STUDIOS.md)　/　[**40　云服务、运维与数字安全 · Infrastructure, operations & digital safety**](studio-40.md)
