<a id="top"></a>

# 103–119　模型、数据与 AI 工程 · Models, data and AI engineering

[全部项目 · Labs](LABS.md)　·　[课程与研究 · Seminar](LAB-RESEARCH.md#f02)　·　[图解词库 · Vocabulary](LAB-INDEX.md)

- [103　本地大模型部署与选型 · Local language model deployment](labs-02.md#l103)
- [104　训练数据集建设 · Dataset production](labs-02.md#l104)
- [105　小模型微调与对照试验 · Small-model fine-tuning](labs-02.md#l105)
- [106　模型评测与回归平台 · Model evaluation platform](labs-02.md#l106)
- [107　模型上线与持续监测 · MLOps](labs-02.md#l107)
- [108　企业知识问答与引用审计 · Enterprise retrieval and citation audit](labs-02.md#l108)
- [109　多智能体协作系统 · Multi-agent coordination](labs-02.md#l109)
- [110　AI 工具连接器开发 · AI tool connectors](labs-02.md#l110)
- [111　提示词团队协作平台 · Prompt operations](labs-02.md#l111)
- [112　扫描件识别与人工校对 · Document recognition and review](labs-02.md#l112)
- [113　计算机视觉质检 · Computer vision inspection](labs-02.md#l113)
- [114　个性化推荐系统 · Recommender systems](labs-02.md#l114)
- [115　垂直搜索引擎 · Domain search engine](labs-02.md#l115)
- [116　语音转写与检索 · Speech transcription and search](labs-02.md#l116)
- [117　实时语音助手 · Real-time voice assistant](labs-02.md#l117)
- [118　端侧智能应用 · On-device AI](labs-02.md#l118)
- [119　AI 使用治理与透明披露 · AI governance and disclosure](labs-02.md#l119)

先做项目中的小样，再从下表选需要的技能。主词直达图解与三级提示词。点击小分区可展开辨析和专题词组，原课案例用于练习方法，应用时换成本项目的材料和交付目标。

Start with the project sample. Select skills as needed. Each focus term opens its diagram and three prompts. Open a unit for comparisons and topic vocabulary. Adapt the source exercise to the materials and deliverable of your project.

只使用自有、获准或虚构材料。涉及发布、账户或批量改动时，先做可回退的样本，记录版本和授权范围。

Use original, authorized or fictional materials. For publishing, accounts or bulk changes, make a reversible sample and keep version and permission records.

**入门练习 · Warm-up**

在两台性能不同的设备上跑同一批已授权样例，分开记录首次等待、完成时间和错误样本。

Use identical permitted cases on two devices. Separate first response, completion time and incorrect cases.

**论文与适用范围 · Research and limits**　[MobiBench: Benchmarking LLMs for On-Device Performance](https://arxiv.org/abs/2609.13159)

MobiBench 按设备评估模型表现。保留硬件和输入长度，同一平均速度无法代表长输入下的等待。

MobiBench measures models across devices. Keep hardware and input length visible because mean speed can hide long-input delays.

<a id="l103"></a>

## 103　本地大模型部署与选型 · Local language model deployment

**交付 · Deliverable**　离线演示、硬件占用与质量对照 · Offline demo, resource use and quality comparison

17 个技能分区 · units　/　35 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f02)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备去标识样例、预期结果、设备和成本约束，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — De-identified cases, expected outputs, hardware and cost limits.

2. **试作 · Prototype**　把“离线演示、硬件占用与质量对照”缩成能单独检查的一个样本，用“量化推理”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Offline demo, resource use and quality comparison). Annotate the first decision involving Quantised inference. Save the original.

3. **变式 · Stress test**　加入“模型能装下却漏读小数”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Model fits but misses decimals. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　同机同题比精度和内存，识别质量代价。按同一方法完成其余部分，交付“离线演示、硬件占用与质量对照”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Hold hardware and tests fixed to expose trade-offs. Apply the check across the full deliverable (Offline demo, resource use and quality comparison). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 量化推理 · Quantised inference

用低精度表示减少资源占用

Use lower precision to reduce resource needs

![量化推理 · Quantised inference · 模型能装下却漏读小数 · Model fits but misses decimals → 同机同题比精度和内存，识别质量代价 · Hold hardware and tests fixed to expose trade-offs](figures/lab-103.png)

**初阶 · Start**

我是第一次做「本地大模型部署与选型」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“量化推理”（用低精度表示减少资源占用），让我指出它在哪里起作用。说明离完成“离线演示、硬件占用与质量对照”还差哪一步。

I am new to Local language model deployment. Ask who will use the result and what materials I have. Demonstrate Quantised inference (Use lower precision to reduce resource needs) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Offline demo, resource use and quality comparison.

**中阶 · Compare**

为「本地大模型部署与选型」准备两版“离线演示、硬件占用与质量对照”。先列所需材料（去标识样例、预期结果、设备和成本约束），缺项留空。A 按正常条件试作，B 只引入“模型能装下却漏读小数”。对照“量化推理”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Local language model deployment. Target — Offline demo, resource use and quality comparison. Gather the inputs (De-identified cases, expected outputs, hardware and cost limits) and mark gaps. Build a baseline, then vary only this condition — Model fits but misses decimals. Use Quantised inference to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「本地大模型部署与选型」的交付评审，审查[我的样稿与原始记录]。验收对象为“离线演示、硬件占用与质量对照”。先独立判断，再处理“模型能装下却漏读小数”。用“量化推理”复核这一方案——同机同题比精度和内存，识别质量代价。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Local language model deployment. Deliverable — Offline demo, resource use and quality comparison. Record your judgment before testing this change — Model fits but misses decimals. Evaluate the following proposal using Quantised inference — Hold hardware and tests fixed to expose trade-offs. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

模型能装下却漏读小数。同机同题比精度和内存，识别质量代价。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。

Model fits but misses decimals. Hold hardware and tests fixed to expose trade-offs. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs.

### 103　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[系统架构图与技术选型 · Architecture diagrams and trade-offs](unit-13.md#k40-01) | [技术选型 · Technology selection](atlas-17.md#k40-01) | [旧系统必须支持的接口<br>required legacy interface](studio-40.md#t40-01) |
| 02　[开发环境与容器配置 · Environments and containers](unit-13.md#k40-02) | [镜像构建 · Image build](atlas-17.md#k40-02) | [基础版本与制品记录<br>base version and artefact record](studio-40.md#t40-02) |
| 03　[持续集成与部署流水线 · CI/CD pipelines](unit-13.md#k40-03) | [流水线门禁 · Pipeline gate](atlas-17.md#k40-03) | [尚未完成的必检项目<br>pending required check](studio-40.md#t40-03) |
| 04　[日志、指标与告警 · Logs, metrics and alerts](unit-13.md#k40-05) | [告警阈值 · Alert threshold](atlas-17.md#k40-05) | [越界持续时间与恢复记录<br>breach duration and recovery](studio-40.md#t40-05) |
| 05　[容量规划与云成本 · Capacity and cloud spending](unit-13.md#k40-06) | [预留实例 · Reserved instance](atlas-17.md#k40-06) | [承诺容量与实际用量差<br>committed versus actual usage](studio-40.md#t40-06) |
| 06　[安全更新与依赖维护 · Patching and dependency hygiene](unit-13.md#k40-11) | [依赖锁定 · Dependency lock](atlas-18.md#k40-11) | [组件锁定版本差异<br>locked component version gap](studio-40.md#t40-11) |
| 07　[问题定义与基线模型 · Problem framing and baselines](unit-12.md#k39-01) | [基线模型 · Baseline model](atlas-17.md#k39-01) | [多数类基线的逐类召回<br>recall by class at baseline](studio-39.md#t39-01) |
| 08　[模型微调与实验对比 · Fine-tuning experiments](unit-13.md#k39-09) | [学习率 · Learning rate](atlas-17.md#k39-09) | [同一训练轮次的损失值<br>loss at matched steps](studio-39.md#t39-09) |
| 09　[评估指标与错误分析 · Metrics and error analysis](unit-13.md#k39-10) | [混淆矩阵 · Confusion matrix](atlas-17.md#k39-10) | [每类真实数与预测数<br>true and predicted counts by class](studio-39.md#t39-10) |
| 10　[模型解释与偏差评估 · Explainability and bias reviews](unit-13.md#k39-11) | [SHAP值 · SHAP value](atlas-17.md#k39-11) | [相关特征的归因变化<br>attribution shift across correlated features](studio-39.md#t39-11) |
| 11　[模型部署、漂移与监测 · Deployment and drift monitoring](unit-13.md#k39-12) | [概念漂移 · Concept drift](atlas-17.md#k39-12) | [跨季节的分组误差<br>error by season](studio-39.md#t39-12) |
| 12　[推理速度与资源预算 · Inference performance and costs](unit-13.md#k39-13) | [推理延迟 · Inference latency](atlas-17.md#k39-13) | [两档并发的尾部延迟<br>tail latency at both loads](studio-39.md#t39-13) |
| 13　[模型选择 · Model selection](unit-19.md#k65-02) | [模型匹配 · Model fit](atlas-13.md#k08-03) <br>[评估基准 · Benchmark](atlas-21.md#kx08-8a) <br>[基线模型 · Baseline model](atlas-17.md#k39-01) <br>[混淆矩阵 · Confusion matrix](atlas-17.md#k39-10) <br>[推理延迟 · Inference latency](atlas-17.md#k39-13) | [同题模型比较<br>model comparison](project-65.md#s02) |
| 14　[提示与上下文 · Instructions and context](unit-19.md#k65-03) | [提示词 · Prompt](atlas-21.md#kx08-1a) <br>[系统提示 · System prompt](atlas-21.md#kx08-1b) <br>[用户消息 · User message](atlas-21.md#kx08-2a) <br>[上下文窗口 · Context window](atlas-21.md#kx08-2b) <br>[角色限定 · Role scoping](atlas-13.md#k08-05) <br>[对照示例 · Contrastive examples](atlas-13.md#k08-06) <br>[优先级排序 · Priority ordering](atlas-13.md#k08-08) | [带段号的上下文样本<br>numbered context](project-65.md#s03) |
| 15　[采样与输出控制 · Sampling controls](unit-19.md#k65-04) | [温度参数 · Temperature](atlas-21.md#kx08-3a) <br>[最大生成长度 · Max tokens](atlas-21.md#kx08-3b) <br>[停止序列 · Stop sequence](atlas-21.md#kx08-4a) <br>[采样方法 · Sampling method](atlas-21.md#kx08-4b) <br>[结构化输出 · Structured output](atlas-13.md#k08-09) | [两次输出差异表<br>output diff](project-65.md#s04) |
| 16　[盲测与回归 · Blind and regression tests](unit-19.md#k65-16) | [评测集 · Evaluation set](atlas-26.md#kt65-05) <br>[回归测试 · Regression test](atlas-14.md#k11-12) <br>[回归测试 · Regression testing](atlas-21.md#kx08-8b) <br>[差异比对 · Diff comparison](atlas-13.md#k08-10) <br>[数据泄漏 · Data leakage](atlas-17.md#k39-03) <br>[分层抽样 · Stratified sampling](atlas-17.md#k39-04) | [留出题评分表<br>held-out rubric](project-65.md#s16) |
| 17　[成本与延迟 · Cost and latency](unit-19.md#k65-18) | [令牌预算 · Token budget](atlas-26.md#kt65-07) <br>[令牌用量 · Token usage](atlas-14.md#k11-13) <br>[推理延迟 · Inference latency](atlas-17.md#k39-13) | [逐题成本与耗时<br>per-query cost and time](project-65.md#s18) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f02)　·　[加州大学伯克利分校 Data 8 · 配套开放教材 · UC Berkeley Data 8 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)　·　[哈佛大学 CS50 · 网络安全导论 · Harvard CS50 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)

**延伸阅读 · Companion studies**　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　·　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-01.md#l102)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-02.md#l104)

---

<a id="l104"></a>

## 104　训练数据集建设 · Dataset production

**交付 · Deliverable**　分层样本、标注规则、版本说明 · Stratified samples, annotation guide and versions

15 个技能分区 · units　/　16 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f02)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备去标识样例、预期结果、设备和成本约束，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — De-identified cases, expected outputs, hardware and cost limits.

2. **试作 · Prototype**　把“分层样本、标注规则、版本说明”缩成能单独检查的一个样本，用“标注仲裁”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Stratified samples, annotation guide and versions). Annotate the first decision involving Annotation adjudication. Save the original.

3. **变式 · Stress test**　加入“同一退款请求分到两类”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — One refund request gets two labels. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　保留分歧样例修订边界，投票会隐藏歧义。按同一方法完成其余部分，交付“分层样本、标注规则、版本说明”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Revise boundaries because voting masks ambiguity. Apply the check across the full deliverable (Stratified samples, annotation guide and versions). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 标注仲裁 · Annotation adjudication

按规则解决标签分歧

Resolve contested labels against rules

![标注仲裁 · Annotation adjudication · 同一退款请求分到两类 · One refund request gets two labels → 保留分歧样例修订边界，投票会隐藏歧义 · Revise boundaries because voting masks ambiguity](figures/lab-104.png)

**初阶 · Start**

我是第一次做「训练数据集建设」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“标注仲裁”（按规则解决标签分歧），让我指出它在哪里起作用。说明离完成“分层样本、标注规则、版本说明”还差哪一步。

I am new to Dataset production. Ask who will use the result and what materials I have. Demonstrate Annotation adjudication (Resolve contested labels against rules) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Stratified samples, annotation guide and versions.

**中阶 · Compare**

为「训练数据集建设」准备两版“分层样本、标注规则、版本说明”。先列所需材料（去标识样例、预期结果、设备和成本约束），缺项留空。A 按正常条件试作，B 只引入“同一退款请求分到两类”。对照“标注仲裁”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Dataset production. Target — Stratified samples, annotation guide and versions. Gather the inputs (De-identified cases, expected outputs, hardware and cost limits) and mark gaps. Build a baseline, then vary only this condition — One refund request gets two labels. Use Annotation adjudication to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「训练数据集建设」的交付评审，审查[我的样稿与原始记录]。验收对象为“分层样本、标注规则、版本说明”。先独立判断，再处理“同一退款请求分到两类”。用“标注仲裁”复核这一方案——保留分歧样例修订边界，投票会隐藏歧义。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Dataset production. Deliverable — Stratified samples, annotation guide and versions. Record your judgment before testing this change — One refund request gets two labels. Evaluate the following proposal using Annotation adjudication — Revise boundaries because voting masks ambiguity. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

同一退款请求分到两类。保留分歧样例修订边界，投票会隐藏歧义。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。

One refund request gets two labels. Revise boundaries because voting masks ambiguity. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs.

### 104　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[问题定义与基线模型 · Problem framing and baselines](unit-12.md#k39-01) | [基线模型 · Baseline model](atlas-17.md#k39-01) | [多数类基线的逐类召回<br>recall by class at baseline](studio-39.md#t39-01) |
| 02　[训练数据整理与标注 · Training data and annotation](unit-12.md#k39-02) | [标注一致性 · Label consistency](atlas-17.md#k39-02) | [争议样本与标注准则<br>disputed example and rule](studio-39.md#t39-02) |
| 03　[特征设计与数据泄漏检查 · Features and leakage checks](unit-12.md#k39-03) | [数据泄漏 · Data leakage](atlas-17.md#k39-03) | [跨集合的同源编号<br>shared origin IDs across splits](studio-39.md#t39-03) |
| 04　[训练集划分与交叉验证 · Splits and cross-validation](unit-12.md#k39-04) | [分层抽样 · Stratified sampling](atlas-17.md#k39-04) | [稀有类无法分层的记录<br>rare class split limitation](studio-39.md#t39-04) |
| 05　[分类、回归与聚类 · Classification, regression and clustering](unit-13.md#k39-05) | [过拟合 · Overfitting](atlas-17.md#k39-05) | [训练与验证误差拐点<br>training and validation turning points](studio-39.md#t39-05) |
| 06　[评估指标与错误分析 · Metrics and error analysis](unit-13.md#k39-10) | [混淆矩阵 · Confusion matrix](atlas-17.md#k39-10) | [每类真实数与预测数<br>true and predicted counts by class](studio-39.md#t39-10) |
| 07　[模型解释与偏差评估 · Explainability and bias reviews](unit-13.md#k39-11) | [SHAP值 · SHAP value](atlas-17.md#k39-11) | [相关特征的归因变化<br>attribution shift across correlated features](studio-39.md#t39-11) |
| 08　[多份文档对照找差异 · Document comparison](unit-04.md#k10-03) | [差异清单 · Delta list](atlas-14.md#k10-03) | [同单位换算后的差额<br>difference after unit conversion](studio-10.md#t10-03) |
| 09　[合同、发票与表单字段提取 · Form and invoice extraction](unit-04.md#k10-04) | [字段映射 · Field mapping](atlas-14.md#k10-04) | [拆分字段的回拼结果<br>recombined field value](studio-10.md#t10-04) |
| 10　[文档脱敏与共享版本 · Redacted sharing copies](unit-04.md#k10-08) | [敏感字段遮蔽 · Sensitive field masking](atlas-14.md#k10-08) | [页眉检查结果<br>header redaction check](studio-10.md#t10-08) |
| 11　[文件命名、归档与去重 · File naming, filing and deduplication](unit-04.md#k10-09) | [内容哈希 · Content hash](atlas-14.md#k10-09) | [同名文件的内容校验结果<br>content comparison for namesakes](studio-10.md#t10-09) |
| 12　[资料标签与检索目录 · Tags and finding aids](unit-04.md#k10-12) | [受控词表 · Controlled vocabulary](atlas-14.md#k10-12) | [同形词的两个概念编号<br>distinct concept identifiers](studio-10.md#t10-12) |
| 13　[质性资料分析 · Qualitative analysis](unit-02.md#k04-12) | [编码框架 · Coding framework](atlas-13.md#k04-12) | [分歧语段和编码定义<br>disputed excerpt and code rule](studio-04.md#t04-12) |
| 14　[用示例和反例描述标准 · Examples and counterexamples](unit-03.md#k08-06) | [对照示例 · Contrastive examples](atlas-13.md#k08-06) | [正反例的最小差别<br>minimal contrast](studio-08.md#t08-06) |
| 15　[隐私脱敏与上传前检查 · Redaction before upload](unit-03.md#k08-15) | [脱敏审查 · Redaction review](atlas-13.md#k08-15) | [可联合识别的剩余字段<br>remaining identifying combination](studio-08.md#t08-15) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f02)　·　[加州大学伯克利分校 Data 8 · 配套开放教材 · UC Berkeley Data 8 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)　·　[斯坦福大学图书馆 · 研究元数据教学指南 · Stanford Libraries · Metadata teaching guide](https://guides.library.stanford.edu/research-metadata)

**延伸阅读 · Companion studies**　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　·　[R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-02.md#l103)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-02.md#l105)

---

<a id="l105"></a>

## 105　小模型微调与对照试验 · Small-model fine-tuning

**交付 · Deliverable**　基线、候选模型和盲评报告 · Baseline, candidate model and blind review

17 个技能分区 · units　/　20 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f02)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备去标识样例、预期结果、设备和成本约束，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — De-identified cases, expected outputs, hardware and cost limits.

2. **试作 · Prototype**　把“基线、候选模型和盲评报告”缩成能单独检查的一个样本，用“灾难性遗忘”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Baseline, candidate model and blind review). Annotate the first decision involving Catastrophic forgetting. Save the original.

3. **变式 · Stress test**　加入“新术语答对却忘记通用问答”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Domain gains but weaker general answers. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　新旧题分开回测，均分会遮住退步。按同一方法完成其余部分，交付“基线、候选模型和盲评报告”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Separate test sets reveal hidden regressions. Apply the check across the full deliverable (Baseline, candidate model and blind review). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 灾难性遗忘 · Catastrophic forgetting

新训练削弱旧技能

New training erodes previous skills

![灾难性遗忘 · Catastrophic forgetting · 新术语答对却忘记通用问答 · Domain gains but weaker general answers → 新旧题分开回测，均分会遮住退步 · Separate test sets reveal hidden regressions](figures/lab-105.png)

**初阶 · Start**

我是第一次做「小模型微调与对照试验」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“灾难性遗忘”（新训练削弱旧技能），让我指出它在哪里起作用。说明离完成“基线、候选模型和盲评报告”还差哪一步。

I am new to Small-model fine-tuning. Ask who will use the result and what materials I have. Demonstrate Catastrophic forgetting (New training erodes previous skills) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Baseline, candidate model and blind review.

**中阶 · Compare**

为「小模型微调与对照试验」准备两版“基线、候选模型和盲评报告”。先列所需材料（去标识样例、预期结果、设备和成本约束），缺项留空。A 按正常条件试作，B 只引入“新术语答对却忘记通用问答”。对照“灾难性遗忘”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Small-model fine-tuning. Target — Baseline, candidate model and blind review. Gather the inputs (De-identified cases, expected outputs, hardware and cost limits) and mark gaps. Build a baseline, then vary only this condition — Domain gains but weaker general answers. Use Catastrophic forgetting to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「小模型微调与对照试验」的交付评审，审查[我的样稿与原始记录]。验收对象为“基线、候选模型和盲评报告”。先独立判断，再处理“新术语答对却忘记通用问答”。用“灾难性遗忘”复核这一方案——新旧题分开回测，均分会遮住退步。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Small-model fine-tuning. Deliverable — Baseline, candidate model and blind review. Record your judgment before testing this change — Domain gains but weaker general answers. Evaluate the following proposal using Catastrophic forgetting — Separate test sets reveal hidden regressions. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

新术语答对却忘记通用问答。新旧题分开回测，均分会遮住退步。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。

Domain gains but weaker general answers. Separate test sets reveal hidden regressions. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs.

### 105　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[问题定义与基线模型 · Problem framing and baselines](unit-12.md#k39-01) | [基线模型 · Baseline model](atlas-17.md#k39-01) | [多数类基线的逐类召回<br>recall by class at baseline](studio-39.md#t39-01) |
| 02　[训练数据整理与标注 · Training data and annotation](unit-12.md#k39-02) | [标注一致性 · Label consistency](atlas-17.md#k39-02) | [争议样本与标注准则<br>disputed example and rule](studio-39.md#t39-02) |
| 03　[特征设计与数据泄漏检查 · Features and leakage checks](unit-12.md#k39-03) | [数据泄漏 · Data leakage](atlas-17.md#k39-03) | [跨集合的同源编号<br>shared origin IDs across splits](studio-39.md#t39-03) |
| 04　[训练集划分与交叉验证 · Splits and cross-validation](unit-12.md#k39-04) | [分层抽样 · Stratified sampling](atlas-17.md#k39-04) | [稀有类无法分层的记录<br>rare class split limitation](studio-39.md#t39-04) |
| 05　[分类、回归与聚类 · Classification, regression and clustering](unit-13.md#k39-05) | [过拟合 · Overfitting](atlas-17.md#k39-05) | [训练与验证误差拐点<br>training and validation turning points](studio-39.md#t39-05) |
| 06　[文本分类、检索与摘要 · Text classification, retrieval and summarization](unit-13.md#k39-06) | [嵌入向量 · Embedding vector](atlas-17.md#k39-06) | [同词不同上下文的近邻<br>neighbours by word context](studio-39.md#t39-06) |
| 07　[模型微调与实验对比 · Fine-tuning experiments](unit-13.md#k39-09) | [学习率 · Learning rate](atlas-17.md#k39-09) | [同一训练轮次的损失值<br>loss at matched steps](studio-39.md#t39-09) |
| 08　[评估指标与错误分析 · Metrics and error analysis](unit-13.md#k39-10) | [混淆矩阵 · Confusion matrix](atlas-17.md#k39-10) | [每类真实数与预测数<br>true and predicted counts by class](studio-39.md#t39-10) |
| 09　[模型解释与偏差评估 · Explainability and bias reviews](unit-13.md#k39-11) | [SHAP值 · SHAP value](atlas-17.md#k39-11) | [相关特征的归因变化<br>attribution shift across correlated features](studio-39.md#t39-11) |
| 10　[模型部署、漂移与监测 · Deployment and drift monitoring](unit-13.md#k39-12) | [概念漂移 · Concept drift](atlas-17.md#k39-12) | [跨季节的分组误差<br>error by season](studio-39.md#t39-12) |
| 11　[推理速度与资源预算 · Inference performance and costs](unit-13.md#k39-13) | [推理延迟 · Inference latency](atlas-17.md#k39-13) | [两档并发的尾部延迟<br>tail latency at both loads](studio-39.md#t39-13) |
| 12　[按任务选择模型与工具 · Matching tools to tasks](unit-03.md#k08-03) | [模型匹配 · Model fit](atlas-13.md#k08-03) | [相同样本的质量和成本<br>matched quality and cost](studio-08.md#t08-03) |
| 13　[用示例和反例描述标准 · Examples and counterexamples](unit-03.md#k08-06) | [对照示例 · Contrastive examples](atlas-13.md#k08-06) | [正反例的最小差别<br>minimal contrast](studio-08.md#t08-06) |
| 14　[对比两版结果与修改 · Comparing and revising outputs](unit-03.md#k08-10) | [差异比对 · Diff comparison](atlas-13.md#k08-10) | [限定词影响的那一行<br>line affected by qualifier](studio-08.md#t08-10) |
| 15　[分析提示词失效原因 · Diagnosing failed prompts](unit-03.md#k08-11) | [失效归因 · Failure attribution](atlas-13.md#k08-11) | [新旧样例的共同失败点<br>shared failure across examples](studio-08.md#t08-11) |
| 16　[提示词模板与版本管理 · Prompt templates and versioning](unit-03.md#k08-13) | [版本控制 · Version control](atlas-13.md#k08-13) | [旧版提示对应输出<br>prior version output](studio-08.md#t08-13) |
| 17　[盲测与回归 · Blind and regression tests](unit-19.md#k65-16) | [评测集 · Evaluation set](atlas-26.md#kt65-05) <br>[回归测试 · Regression test](atlas-14.md#k11-12) <br>[回归测试 · Regression testing](atlas-21.md#kx08-8b) <br>[差异比对 · Diff comparison](atlas-13.md#k08-10) <br>[数据泄漏 · Data leakage](atlas-17.md#k39-03) <br>[分层抽样 · Stratified sampling](atlas-17.md#k39-04) | [留出题评分表<br>held-out rubric](project-65.md#s16) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f02)　·　[加州大学伯克利分校 Data 8 · 配套开放教材 · UC Berkeley Data 8 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)　·　[哈佛大学职业与终身学习 · 大语言模型与提示课 · Harvard Professional & Lifelong Learning · LLM and prompting course](https://pll.harvard.edu/course/large-language-models-and-prompt-engineering-ai-fundamentals)

**延伸阅读 · Companion studies**　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　·　[R08 提问能力与成绩 · Prompting versus attainment](STUDIO-RESEARCH.md#r08)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-02.md#l104)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-02.md#l106)

---

<a id="l106"></a>

## 106　模型评测与回归平台 · Model evaluation platform

**[加练 M154　结果相同，过程有没有违反要求 · Check a tool-use trace against constraints · Practice](fieldbook/practice-26.md#m154)**

> 把[模拟工具记录]与任务约定逐步对齐。分别检查最终结果、有没有多做一步、是否漏了授权与是否能从日志证明做过。

> Align [simulated tool log] with the task. Score outcome, extra actions, missing approval and whether the log proves execution separately.

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C574　评测集污染与近重复检查 · Evaluation data overlap audit](prompts/cases-04.md#c574)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-04.md#c574)

> 对照[训练与测试样例]找近重复和同源改写，建议按来源重划并复评。
>
> Check [train and test cases] for duplicates and paraphrases. Propose a source-based split.

**[C576　模型裁判与人类评分校准 · Human calibration of AI judges](prompts/cases-04.md#c576)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-04.md#c576)

> 按[人工评分和模型评分]找系统分歧，改写评分锚点并设计匿名复评。
>
> Find systematic disagreement in [ratings], refine anchors and plan blind rescoring.

**交付 · Deliverable**　固定题库、误差分析与上线门槛 · Test suite, error analysis and release criteria

17 个技能分区 · units　/　19 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f02)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备去标识样例、预期结果、设备和成本约束，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — De-identified cases, expected outputs, hardware and cost limits.

2. **试作 · Prototype**　把“固定题库、误差分析与上线门槛”缩成能单独检查的一个样本，用“成对盲评”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Test suite, error analysis and release criteria). Annotate the first decision involving Blind paired review. Save the original.

3. **变式 · Stress test**　加入“总分相同但新版关键题退步”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Equal totals hide critical regressions. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　随机左右顺序并单列关键题，控制位置偏差。按同一方法完成其余部分，交付“固定题库、误差分析与上线门槛”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Randomise sides and isolate critical losses. Apply the check across the full deliverable (Test suite, error analysis and release criteria). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 成对盲评 · Blind paired review

隐藏版本名逐题比较

Compare anonymous versions by item

![成对盲评 · Blind paired review · 总分相同但新版关键题退步 · Equal totals hide critical regressions → 随机左右顺序并单列关键题，控制位置偏差 · Randomise sides and isolate critical losses](figures/lab-106.png)

**初阶 · Start**

我是第一次做「模型评测与回归平台」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“成对盲评”（隐藏版本名逐题比较），让我指出它在哪里起作用。说明离完成“固定题库、误差分析与上线门槛”还差哪一步。

I am new to Model evaluation platform. Ask who will use the result and what materials I have. Demonstrate Blind paired review (Compare anonymous versions by item) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Test suite, error analysis and release criteria.

**中阶 · Compare**

为「模型评测与回归平台」准备两版“固定题库、误差分析与上线门槛”。先列所需材料（去标识样例、预期结果、设备和成本约束），缺项留空。A 按正常条件试作，B 只引入“总分相同但新版关键题退步”。对照“成对盲评”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Model evaluation platform. Target — Test suite, error analysis and release criteria. Gather the inputs (De-identified cases, expected outputs, hardware and cost limits) and mark gaps. Build a baseline, then vary only this condition — Equal totals hide critical regressions. Use Blind paired review to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「模型评测与回归平台」的交付评审，审查[我的样稿与原始记录]。验收对象为“固定题库、误差分析与上线门槛”。先独立判断，再处理“总分相同但新版关键题退步”。用“成对盲评”复核这一方案——随机左右顺序并单列关键题，控制位置偏差。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Model evaluation platform. Deliverable — Test suite, error analysis and release criteria. Record your judgment before testing this change — Equal totals hide critical regressions. Evaluate the following proposal using Blind paired review — Randomise sides and isolate critical losses. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

总分相同但新版关键题退步。随机左右顺序并单列关键题，控制位置偏差。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。

Equal totals hide critical regressions. Randomise sides and isolate critical losses. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs.

### 106　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[问题定义与基线模型 · Problem framing and baselines](unit-12.md#k39-01) | [基线模型 · Baseline model](atlas-17.md#k39-01) | [多数类基线的逐类召回<br>recall by class at baseline](studio-39.md#t39-01) |
| 02　[训练数据整理与标注 · Training data and annotation](unit-12.md#k39-02) | [标注一致性 · Label consistency](atlas-17.md#k39-02) | [争议样本与标注准则<br>disputed example and rule](studio-39.md#t39-02) |
| 03　[特征设计与数据泄漏检查 · Features and leakage checks](unit-12.md#k39-03) | [数据泄漏 · Data leakage](atlas-17.md#k39-03) | [跨集合的同源编号<br>shared origin IDs across splits](studio-39.md#t39-03) |
| 04　[训练集划分与交叉验证 · Splits and cross-validation](unit-12.md#k39-04) | [分层抽样 · Stratified sampling](atlas-17.md#k39-04) | [稀有类无法分层的记录<br>rare class split limitation](studio-39.md#t39-04) |
| 05　[分类、回归与聚类 · Classification, regression and clustering](unit-13.md#k39-05) | [过拟合 · Overfitting](atlas-17.md#k39-05) | [训练与验证误差拐点<br>training and validation turning points](studio-39.md#t39-05) |
| 06　[模型微调与实验对比 · Fine-tuning experiments](unit-13.md#k39-09) | [学习率 · Learning rate](atlas-17.md#k39-09) | [同一训练轮次的损失值<br>loss at matched steps](studio-39.md#t39-09) |
| 07　[评估指标与错误分析 · Metrics and error analysis](unit-13.md#k39-10) | [混淆矩阵 · Confusion matrix](atlas-17.md#k39-10) | [每类真实数与预测数<br>true and predicted counts by class](studio-39.md#t39-10) |
| 08　[模型解释与偏差评估 · Explainability and bias reviews](unit-13.md#k39-11) | [SHAP值 · SHAP value](atlas-17.md#k39-11) | [相关特征的归因变化<br>attribution shift across correlated features](studio-39.md#t39-11) |
| 09　[模型部署、漂移与监测 · Deployment and drift monitoring](unit-13.md#k39-12) | [概念漂移 · Concept drift](atlas-17.md#k39-12) | [跨季节的分组误差<br>error by season](studio-39.md#t39-12) |
| 10　[推理速度与资源预算 · Inference performance and costs](unit-13.md#k39-13) | [推理延迟 · Inference latency](atlas-17.md#k39-13) | [两档并发的尾部延迟<br>tail latency at both loads](studio-39.md#t39-13) |
| 11　[多步骤状态与断点续跑 · Workflow state and resumption](unit-04.md#k11-08) | [检查点 · Checkpoint](atlas-14.md#k11-08) | [可恢复的最近状态<br>last recoverable state](studio-11.md#t11-08) |
| 12　[模型效果评测与回归 · Model evaluations and regression](unit-04.md#k11-12) | [回归测试 · Regression test](atlas-14.md#k11-12) | [修复前后同组测试记录<br>matched regression results](studio-11.md#t11-12) |
| 13　[运行日志与成本估算 · Run logs and cost estimates](unit-04.md#k11-13) | [令牌用量 · Token usage](atlas-14.md#k11-13) | [删减前后的必要上下文<br>essential context retained](studio-11.md#t11-13) |
| 14　[用示例和反例描述标准 · Examples and counterexamples](unit-03.md#k08-06) | [对照示例 · Contrastive examples](atlas-13.md#k08-06) | [正反例的最小差别<br>minimal contrast](studio-08.md#t08-06) |
| 15　[对比两版结果与修改 · Comparing and revising outputs](unit-03.md#k08-10) | [差异比对 · Diff comparison](atlas-13.md#k08-10) | [限定词影响的那一行<br>line affected by qualifier](studio-08.md#t08-10) |
| 16　[分析提示词失效原因 · Diagnosing failed prompts](unit-03.md#k08-11) | [失效归因 · Failure attribution](atlas-13.md#k08-11) | [新旧样例的共同失败点<br>shared failure across examples](studio-08.md#t08-11) |
| 17　[盲测与回归 · Blind and regression tests](unit-19.md#k65-16) | [评测集 · Evaluation set](atlas-26.md#kt65-05) <br>[回归测试 · Regression test](atlas-14.md#k11-12) <br>[回归测试 · Regression testing](atlas-21.md#kx08-8b) <br>[差异比对 · Diff comparison](atlas-13.md#k08-10) <br>[数据泄漏 · Data leakage](atlas-17.md#k39-03) <br>[分层抽样 · Stratified sampling](atlas-17.md#k39-04) | [留出题评分表<br>held-out rubric](project-65.md#s16) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f02)　·　[哈佛大学 CS50 · Python 单元测试讲义 · Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)　·　[加州大学伯克利分校 Data 8 · 配套开放教材 · UC Berkeley Data 8 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

**延伸阅读 · Companion studies**　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)　·　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-02.md#l105)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-02.md#l107)

---

<a id="l107"></a>

## 107　模型上线与持续监测 · MLOps

**交付 · Deliverable**　模型登记表、漂移告警与回退演练 · Registry, drift alerts and rollback drill

17 个技能分区 · units　/　20 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f02)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备去标识样例、预期结果、设备和成本约束，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — De-identified cases, expected outputs, hardware and cost limits.

2. **试作 · Prototype**　把“模型登记表、漂移告警与回退演练”缩成能单独检查的一个样本，用“影子部署”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Registry, drift alerts and rollback drill). Annotate the first decision involving Shadow deployment. Save the original.

3. **变式 · Stress test**　加入“新旧模型在晚高峰耗时分化”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Latency diverges at peak. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　用同批脱敏请求对照，隔离流量差异。按同一方法完成其余部分，交付“模型登记表、漂移告警与回退演练”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Replay matched redacted inputs to isolate load. Apply the check across the full deliverable (Registry, drift alerts and rollback drill). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 影子部署 · Shadow deployment

新模型旁路运行不影响用户

Run a candidate off the response path

![影子部署 · Shadow deployment · 新旧模型在晚高峰耗时分化 · Latency diverges at peak → 用同批脱敏请求对照，隔离流量差异 · Replay matched redacted inputs to isolate load](figures/lab-107.png)

**初阶 · Start**

我是第一次做「模型上线与持续监测」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“影子部署”（新模型旁路运行不影响用户），让我指出它在哪里起作用。说明离完成“模型登记表、漂移告警与回退演练”还差哪一步。

I am new to MLOps. Ask who will use the result and what materials I have. Demonstrate Shadow deployment (Run a candidate off the response path) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Registry, drift alerts and rollback drill.

**中阶 · Compare**

为「模型上线与持续监测」准备两版“模型登记表、漂移告警与回退演练”。先列所需材料（去标识样例、预期结果、设备和成本约束），缺项留空。A 按正常条件试作，B 只引入“新旧模型在晚高峰耗时分化”。对照“影子部署”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for MLOps. Target — Registry, drift alerts and rollback drill. Gather the inputs (De-identified cases, expected outputs, hardware and cost limits) and mark gaps. Build a baseline, then vary only this condition — Latency diverges at peak. Use Shadow deployment to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「模型上线与持续监测」的交付评审，审查[我的样稿与原始记录]。验收对象为“模型登记表、漂移告警与回退演练”。先独立判断，再处理“新旧模型在晚高峰耗时分化”。用“影子部署”复核这一方案——用同批脱敏请求对照，隔离流量差异。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for MLOps. Deliverable — Registry, drift alerts and rollback drill. Record your judgment before testing this change — Latency diverges at peak. Evaluate the following proposal using Shadow deployment — Replay matched redacted inputs to isolate load. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

新旧模型在晚高峰耗时分化。用同批脱敏请求对照，隔离流量差异。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。

Latency diverges at peak. Replay matched redacted inputs to isolate load. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs.

### 107　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[问题定义与基线模型 · Problem framing and baselines](unit-12.md#k39-01) | [基线模型 · Baseline model](atlas-17.md#k39-01) | [多数类基线的逐类召回<br>recall by class at baseline](studio-39.md#t39-01) |
| 02　[训练集划分与交叉验证 · Splits and cross-validation](unit-12.md#k39-04) | [分层抽样 · Stratified sampling](atlas-17.md#k39-04) | [稀有类无法分层的记录<br>rare class split limitation](studio-39.md#t39-04) |
| 03　[模型微调与实验对比 · Fine-tuning experiments](unit-13.md#k39-09) | [学习率 · Learning rate](atlas-17.md#k39-09) | [同一训练轮次的损失值<br>loss at matched steps](studio-39.md#t39-09) |
| 04　[评估指标与错误分析 · Metrics and error analysis](unit-13.md#k39-10) | [混淆矩阵 · Confusion matrix](atlas-17.md#k39-10) | [每类真实数与预测数<br>true and predicted counts by class](studio-39.md#t39-10) |
| 05　[模型解释与偏差评估 · Explainability and bias reviews](unit-13.md#k39-11) | [SHAP值 · SHAP value](atlas-17.md#k39-11) | [相关特征的归因变化<br>attribution shift across correlated features](studio-39.md#t39-11) |
| 06　[模型部署、漂移与监测 · Deployment and drift monitoring](unit-13.md#k39-12) | [概念漂移 · Concept drift](atlas-17.md#k39-12) | [跨季节的分组误差<br>error by season](studio-39.md#t39-12) |
| 07　[推理速度与资源预算 · Inference performance and costs](unit-13.md#k39-13) | [推理延迟 · Inference latency](atlas-17.md#k39-13) | [两档并发的尾部延迟<br>tail latency at both loads](studio-39.md#t39-13) |
| 08　[系统架构图与技术选型 · Architecture diagrams and trade-offs](unit-13.md#k40-01) | [技术选型 · Technology selection](atlas-17.md#k40-01) | [旧系统必须支持的接口<br>required legacy interface](studio-40.md#t40-01) |
| 09　[开发环境与容器配置 · Environments and containers](unit-13.md#k40-02) | [镜像构建 · Image build](atlas-17.md#k40-02) | [基础版本与制品记录<br>base version and artefact record](studio-40.md#t40-02) |
| 10　[持续集成与部署流水线 · CI/CD pipelines](unit-13.md#k40-03) | [流水线门禁 · Pipeline gate](atlas-17.md#k40-03) | [尚未完成的必检项目<br>pending required check](studio-40.md#t40-03) |
| 11　[日志、指标与告警 · Logs, metrics and alerts](unit-13.md#k40-05) | [告警阈值 · Alert threshold](atlas-17.md#k40-05) | [越界持续时间与恢复记录<br>breach duration and recovery](studio-40.md#t40-05) |
| 12　[容量规划与云成本 · Capacity and cloud spending](unit-13.md#k40-06) | [预留实例 · Reserved instance](atlas-17.md#k40-06) | [承诺容量与实际用量差<br>committed versus actual usage](studio-40.md#t40-06) |
| 13　[事故响应与复盘 · Incident response and postmortems](unit-13.md#k40-07) | [事后复盘 · Post-incident review](atlas-18.md#k40-07) | [事件发生与日志写入时间<br>event and ingestion timestamps](studio-40.md#t40-07) |
| 14　[备份、恢复与容灾演练 · Backup and recovery drills](unit-13.md#k40-08) | [恢复演练 · Recovery drill](atlas-18.md#k40-08) | [缺少验收的恢复步骤<br>recovery step lacking sign-off](studio-40.md#t40-08) |
| 15　[安全更新与依赖维护 · Patching and dependency hygiene](unit-13.md#k40-11) | [依赖锁定 · Dependency lock](atlas-18.md#k40-11) | [组件锁定版本差异<br>locked component version gap](studio-40.md#t40-11) |
| 16　[试用与上线 · Pilot and launch](unit-19.md#k65-20) | [试点 · Pilot](atlas-26.md#kt81-02) <br>[功能开关 · Feature flag](atlas-25.md#kt61-37) <br>[流水线门禁 · Pipeline gate](atlas-17.md#k40-03) <br>[变更日志 · Changelog](atlas-13.md#k05-14) | [试用退出条件<br>pilot exit rule](project-65.md#s20) |
| 17　[监测与停用 · Monitoring and retirement](unit-19.md#k65-21) | [概念漂移 · Concept drift](atlas-17.md#k39-12) <br>[告警阈值 · Alert threshold](atlas-17.md#k40-05) <br>[事后复盘 · Post-incident review](atlas-18.md#k40-07) <br>[迁移窗口 · Migration window](atlas-13.md#k05-17) | [下线后替代查询路径<br>fallback lookup](project-65.md#s21) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f02)　·　[加州大学伯克利分校 Data 8 · 配套开放教材 · UC Berkeley Data 8 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)　·　[哈佛大学 CS50 · 网络安全导论 · Harvard CS50 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)

**延伸阅读 · Companion studies**　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　·　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-02.md#l106)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-02.md#l108)

---

<a id="l108"></a>

## 108　企业知识问答与引用审计 · Enterprise retrieval and citation audit

**[加练 M150　引用支持的是整句话还是半句话 · Audit citation support at claim level · Practice](fieldbook/practice-26.md#m150)**

> 把[带引用的回答]拆成最小事实，每个事实指向原文短段，分充分支持、仅部分相关、相反和无证据。只改过度延伸的部分。

> Split [cited answer] into atomic claims. Map each to a passage as supported, partial, contradicted or absent. Revise only overreach.

**交付 · Deliverable**　按权限检索的问答库与引文抽检 · Access-aware answers and citation audit

18 个技能分区 · units　/　36 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f02)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备去标识样例、预期结果、设备和成本约束，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — De-identified cases, expected outputs, hardware and cost limits.

2. **试作 · Prototype**　把“按权限检索的问答库与引文抽检”缩成能单独检查的一个样本，用“检索前授权”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Access-aware answers and citation audit). Annotate the first decision involving Pre-retrieval authorisation. Save the original.

3. **变式 · Stress test**　加入“访客搜到内部文档标题”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Guest sees an internal title. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　用虚构角色核对候选集，标题也可能泄露信息。按同一方法完成其余部分，交付“按权限检索的问答库与引文抽检”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Test candidate lists because titles also disclose data. Apply the check across the full deliverable (Access-aware answers and citation audit). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 检索前授权 · Pre-retrieval authorisation

先按权限确定可查资料

Filter permitted sources before search

![检索前授权 · Pre-retrieval authorisation · 访客搜到内部文档标题 · Guest sees an internal title → 用虚构角色核对候选集，标题也可能泄露信息 · Test candidate lists because titles also disclose data](figures/lab-108.png)

**初阶 · Start**

我是第一次做「企业知识问答与引用审计」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“检索前授权”（先按权限确定可查资料），让我指出它在哪里起作用。说明离完成“按权限检索的问答库与引文抽检”还差哪一步。

I am new to Enterprise retrieval and citation audit. Ask who will use the result and what materials I have. Demonstrate Pre-retrieval authorisation (Filter permitted sources before search) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Access-aware answers and citation audit.

**中阶 · Compare**

为「企业知识问答与引用审计」准备两版“按权限检索的问答库与引文抽检”。先列所需材料（去标识样例、预期结果、设备和成本约束），缺项留空。A 按正常条件试作，B 只引入“访客搜到内部文档标题”。对照“检索前授权”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Enterprise retrieval and citation audit. Target — Access-aware answers and citation audit. Gather the inputs (De-identified cases, expected outputs, hardware and cost limits) and mark gaps. Build a baseline, then vary only this condition — Guest sees an internal title. Use Pre-retrieval authorisation to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「企业知识问答与引用审计」的交付评审，审查[我的样稿与原始记录]。验收对象为“按权限检索的问答库与引文抽检”。先独立判断，再处理“访客搜到内部文档标题”。用“检索前授权”复核这一方案——用虚构角色核对候选集，标题也可能泄露信息。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Enterprise retrieval and citation audit. Deliverable — Access-aware answers and citation audit. Record your judgment before testing this change — Guest sees an internal title. Evaluate the following proposal using Pre-retrieval authorisation — Test candidate lists because titles also disclose data. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

访客搜到内部文档标题。用虚构角色核对候选集，标题也可能泄露信息。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。

Guest sees an internal title. Test candidate lists because titles also disclose data. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs.

### 108　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[长 PDF 摘要与逐页定位 · Long PDF summaries with page references](unit-04.md#k10-02) | [文本锚点 · Text anchor](atlas-14.md#k10-02) | [页码和相邻词<br>page and neighbouring words](studio-10.md#t10-02) |
| 02　[多份文档对照找差异 · Document comparison](unit-04.md#k10-03) | [差异清单 · Delta list](atlas-14.md#k10-03) | [同单位换算后的差额<br>difference after unit conversion](studio-10.md#t10-03) |
| 03　[合同、发票与表单字段提取 · Form and invoice extraction](unit-04.md#k10-04) | [字段映射 · Field mapping](atlas-14.md#k10-04) | [拆分字段的回拼结果<br>recombined field value](studio-10.md#t10-04) |
| 04　[图片、图表与截图解读 · Reading screenshots and charts](unit-04.md#k10-05) | [图注核对 · Caption check](atlas-14.md#k10-05) | [页码、图号与原图标题<br>page, figure and caption](studio-10.md#t10-05) |
| 05　[文档脱敏与共享版本 · Redacted sharing copies](unit-04.md#k10-08) | [敏感字段遮蔽 · Sensitive field masking](atlas-14.md#k10-08) | [页眉检查结果<br>header redaction check](studio-10.md#t10-08) |
| 06　[内部知识库与常见问题 · Knowledge bases and FAQs](unit-04.md#k10-11) | [答案溯源 · Answer sourcing](atlas-14.md#k10-11) | [未获支持的后半句<br>unsupported second clause](studio-10.md#t10-11) |
| 07　[资料标签与检索目录 · Tags and finding aids](unit-04.md#k10-12) | [受控词表 · Controlled vocabulary](atlas-14.md#k10-12) | [同形词的两个概念编号<br>distinct concept identifiers](studio-10.md#t10-12) |
| 08　[知识库过期内容清理 · Stale content reviews](unit-04.md#k10-13) | [时效标记 · Expiry marker](atlas-14.md#k10-13) | [过期条目的接替版本<br>superseding version](studio-10.md#t10-13) |
| 09　[知识库问答与检索增强（RAG） · Retrieval-augmented Q&A](unit-04.md#k11-06) | [检索增强生成 · Retrieval-augmented generation (RAG)](atlas-14.md#k11-06) | [相互冲突的原文位置<br>conflicting passages](studio-11.md#t11-06) |
| 10　[文档切块与引用回查 · Chunking and citation tracing](unit-04.md#k11-07) | [切块 · Chunking](atlas-14.md#k11-07) | [主条款与例外的相邻关系<br>clause and neighbouring exception](studio-11.md#t11-07) |
| 11　[人工复核与授权边界 · Human review and approvals](unit-04.md#k11-09) | [人工确认 · Human approval](atlas-14.md#k11-09) | [确认前待办项<br>pending action awaiting consent](studio-11.md#t11-09) |
| 12　[不可信输入与权限隔离 · Untrusted content and permission boundaries](unit-04.md#k11-14) | [沙箱 · Sandbox](atlas-14.md#k11-14) | [模拟与真实操作的边界<br>simulation boundary](studio-11.md#t11-14) |
| 13　[资料入库 · Source ingestion](unit-19.md#k65-05) | [版面分析 · Layout analysis](atlas-14.md#k10-01) <br>[文本锚点 · Text anchor](atlas-14.md#k10-02) <br>[敏感字段遮蔽 · Sensitive field masking](atlas-14.md#k10-08) <br>[时效标记 · Expiry marker](atlas-14.md#k10-13) <br>[切块 · Chunking](atlas-14.md#k11-07) | [带版本的段落集<br>versioned passages](project-65.md#s05) |
| 14　[文本表示 · Representations](unit-19.md#k65-06) | [向量嵌入 · Embedding](atlas-26.md#kt65-02) <br>[嵌入向量 · Embedding vector](atlas-17.md#k39-06) <br>[语义相似度 · Semantic similarity](atlas-21.md#kx10-3a) <br>[编辑距离 · Edit distance](atlas-21.md#kx10-3b) | [相近问法样本<br>paraphrase set](project-65.md#s06) |
| 15　[检索和重排 · Retrieval and ranking](unit-19.md#k65-07) | [检索增强生成 · Retrieval-augmented generation (RAG)](atlas-14.md#k11-06) <br>[语义检索 · Semantic search](atlas-21.md#kx11-5a) <br>[关键词检索 · Keyword search](atlas-21.md#kx11-5b) <br>[重排序 · Re-ranking](atlas-21.md#kx11-6a) <br>[召回 · Retrieval](atlas-21.md#kx11-6b) <br>[倒排索引 · Inverted index](atlas-26.md#kt69-02) <br>[混合检索 · Hybrid search](atlas-26.md#kt69-03) | [前五段检索记录<br>top five hits](project-65.md#s07) |
| 16　[来源与拒答 · Attribution and abstention](unit-19.md#k65-08) | [依据性 · Groundedness](atlas-26.md#kt65-03) <br>[拒答条件 · Abstention rule](atlas-26.md#kt65-04) <br>[依据材料作答 · Grounding](atlas-13.md#k08-04) <br>[幻觉检测 · Hallucination detection](atlas-13.md#k08-14) <br>[答案溯源 · Answer sourcing](atlas-14.md#k10-11) | [应答与拒答对照<br>answer and abstention pair](project-65.md#s08) |
| 17　[盲测与回归 · Blind and regression tests](unit-19.md#k65-16) | [评测集 · Evaluation set](atlas-26.md#kt65-05) <br>[回归测试 · Regression test](atlas-14.md#k11-12) <br>[回归测试 · Regression testing](atlas-21.md#kx08-8b) <br>[差异比对 · Diff comparison](atlas-13.md#k08-10) <br>[数据泄漏 · Data leakage](atlas-17.md#k39-03) <br>[分层抽样 · Stratified sampling](atlas-17.md#k39-04) | [留出题评分表<br>held-out rubric](project-65.md#s16) |
| 18　[共享和脱敏 · Sharing and redaction](unit-19.md#k69-14) | [脱敏审查 · Redaction review](atlas-13.md#k08-15) <br>[敏感字段遮蔽 · Sensitive field masking](atlas-14.md#k10-08) <br>[角色访问控制 · RBAC](atlas-25.md#kt61-26) | [共享前遮蔽样本<br>redacted sample](project-69.md#s14) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f02)　·　[斯坦福大学图书馆 · 研究元数据教学指南 · Stanford Libraries · Metadata teaching guide](https://guides.library.stanford.edu/research-metadata)　·　[加州大学伯克利分校 · 大语言模型智能体课程 / UC Berkeley · LLM agents course](https://rdi.berkeley.edu/llm-agents/f24)

**延伸阅读 · Companion studies**　[R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10)　·　[P65 Towards a Science of AI Agent Reliability](PROJECT-RESEARCH.md#p65)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-02.md#l107)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-02.md#l109)

---

<a id="l109"></a>

## 109　多智能体协作系统 · Multi-agent coordination

**交付 · Deliverable**　分工、交接、人工接管与成本回放 · Role handoffs, overrides and cost traces

19 个技能分区 · units　/　33 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f02)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备去标识样例、预期结果、设备和成本约束，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — De-identified cases, expected outputs, hardware and cost limits.

2. **试作 · Prototype**　把“分工、交接、人工接管与成本回放”缩成能单独检查的一个样本，用“交接契约”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Role handoffs, overrides and cost traces). Annotate the first decision involving Handoff contract. Save the original.

3. **变式 · Stress test**　加入“两位助手都改同一份定稿”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Two assistants edit one final draft. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　指定一个写入者与版本号，避免相互覆盖。按同一方法完成其余部分，交付“分工、交接、人工接管与成本回放”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Assign one writer and version to prevent overwrites. Apply the check across the full deliverable (Role handoffs, overrides and cost traces). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 交接契约 · Handoff contract

明确上下游输入与完成条件

Agreed inputs and completion rules

![交接契约 · Handoff contract · 两位助手都改同一份定稿 · Two assistants edit one final draft → 指定一个写入者与版本号，避免相互覆盖 · Assign one writer and version to prevent overwrites](figures/lab-109.png)

**初阶 · Start**

我是第一次做「多智能体协作系统」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“交接契约”（明确上下游输入与完成条件），让我指出它在哪里起作用。说明离完成“分工、交接、人工接管与成本回放”还差哪一步。

I am new to Multi-agent coordination. Ask who will use the result and what materials I have. Demonstrate Handoff contract (Agreed inputs and completion rules) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Role handoffs, overrides and cost traces.

**中阶 · Compare**

为「多智能体协作系统」准备两版“分工、交接、人工接管与成本回放”。先列所需材料（去标识样例、预期结果、设备和成本约束），缺项留空。A 按正常条件试作，B 只引入“两位助手都改同一份定稿”。对照“交接契约”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Multi-agent coordination. Target — Role handoffs, overrides and cost traces. Gather the inputs (De-identified cases, expected outputs, hardware and cost limits) and mark gaps. Build a baseline, then vary only this condition — Two assistants edit one final draft. Use Handoff contract to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「多智能体协作系统」的交付评审，审查[我的样稿与原始记录]。验收对象为“分工、交接、人工接管与成本回放”。先独立判断，再处理“两位助手都改同一份定稿”。用“交接契约”复核这一方案——指定一个写入者与版本号，避免相互覆盖。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Multi-agent coordination. Deliverable — Role handoffs, overrides and cost traces. Record your judgment before testing this change — Two assistants edit one final draft. Evaluate the following proposal using Handoff contract — Assign one writer and version to prevent overwrites. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

两位助手都改同一份定稿。指定一个写入者与版本号，避免相互覆盖。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。

Two assistants edit one final draft. Assign one writer and version to prevent overwrites. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs.

### 109　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[无代码跨应用自动化 · No-code app automation](unit-04.md#k11-01) | [连接器 · Connector](atlas-14.md#k11-01) | [只读连接的停止位置<br>read-only stopping point](studio-11.md#t11-01) |
| 02　[定时任务与事件触发 · Schedules and event triggers](unit-04.md#k11-02) | [触发器 · Trigger](atlas-14.md#k11-02) | [两次通知的事件编号<br>event IDs on both notices](studio-11.md#t11-02) |
| 03　[批量任务与队列 · Batch tasks and queues](unit-04.md#k11-03) | [队列 · Queue](atlas-14.md#k11-03) | [阻塞任务和可执行任务<br>blocked and eligible tasks](studio-11.md#t11-03) |
| 04　[智能体职责与工具选择 · Agent responsibilities and tools](unit-04.md#k11-04) | [角色提示 · Role prompt](atlas-14.md#k11-04) | [超出只读职责的请求<br>request outside the read-only role](studio-11.md#t11-04) |
| 05　[工具调用与参数约束 · Tool calls and parameter rules](unit-04.md#k11-05) | [参数校验 · Parameter validation](atlas-14.md#k11-05) | [缺参后的拒绝原因<br>reason for rejecting incomplete input](studio-11.md#t11-05) |
| 06　[多步骤状态与断点续跑 · Workflow state and resumption](unit-04.md#k11-08) | [检查点 · Checkpoint](atlas-14.md#k11-08) | [可恢复的最近状态<br>last recoverable state](studio-11.md#t11-08) |
| 07　[人工复核与授权边界 · Human review and approvals](unit-04.md#k11-09) | [人工确认 · Human approval](atlas-14.md#k11-09) | [确认前待办项<br>pending action awaiting consent](studio-11.md#t11-09) |
| 08　[多智能体分工与交接 · Multi-agent handoffs](unit-04.md#k11-10) | [交接协议 · Handoff protocol](atlas-14.md#k11-10) | [交接中缺失的附件<br>missing handover attachment](studio-11.md#t11-10) |
| 09　[异常重试与重复执行检查 · Retries and duplicate prevention](unit-04.md#k11-11) | [幂等性 · Idempotency](atlas-14.md#k11-11) | [重试后的唯一结果数<br>distinct outcomes after retries](studio-11.md#t11-11) |
| 10　[模型效果评测与回归 · Model evaluations and regression](unit-04.md#k11-12) | [回归测试 · Regression test](atlas-14.md#k11-12) | [修复前后同组测试记录<br>matched regression results](studio-11.md#t11-12) |
| 11　[运行日志与成本估算 · Run logs and cost estimates](unit-04.md#k11-13) | [令牌用量 · Token usage](atlas-14.md#k11-13) | [删减前后的必要上下文<br>essential context retained](studio-11.md#t11-13) |
| 12　[不可信输入与权限隔离 · Untrusted content and permission boundaries](unit-04.md#k11-14) | [沙箱 · Sandbox](atlas-14.md#k11-14) | [模拟与真实操作的边界<br>simulation boundary](studio-11.md#t11-14) |
| 13　[状态与短期记忆 · State and working memory](unit-19.md#k65-10) | [检查点 · Checkpoint](atlas-14.md#k11-08) <br>[上下文交接 · Context handoff](atlas-13.md#k08-12) <br>[内存状态 · In-memory state](atlas-07.md#ko16-25) <br>[状态机 · State machine](atlas-07.md#ko16-64) | [跨轮状态表<br>turn history](project-65.md#s10) |
| 14　[多步任务规划 · Planning](unit-19.md#k65-11) | [检查点 · Checkpoint](atlas-13.md#k08-07) <br>[优先级排序 · Priority ordering](atlas-13.md#k08-08) <br>[触发器 · Trigger](atlas-14.md#k11-02) <br>[队列 · Queue](atlas-14.md#k11-03) <br>[断点续跑 · Resume from checkpoint](atlas-21.md#kx11-8a) <br>[从头重跑 · Rerun from scratch](atlas-21.md#kx11-8b) | [每步停止条件<br>stop rules](project-65.md#s11) |
| 15　[人工确认 · Human approval](unit-19.md#k65-12) | [人工确认 · Human approval](atlas-14.md#k11-09) <br>[最小权限 · Least privilege](atlas-18.md#k40-10) <br>[二次确认 · Secondary verification](atlas-18.md#k40-13) <br>[人工复核队列 · Human review queue](atlas-26.md#kt87-01) | [待确认草稿<br>approval draft](project-65.md#s12) |
| 16　[多角色交接 · Agent handovers](unit-19.md#k65-13) | [角色提示 · Role prompt](atlas-14.md#k11-04) <br>[交接协议 · Handoff protocol](atlas-14.md#k11-10) <br>[RACI矩阵 · RACI matrix](atlas-15.md#k21-06) | [交接字段表<br>handoff fields](project-65.md#s13) |
| 17　[超时、重试与幂等 · Timeouts and retries](unit-19.md#k65-14) | [超时 · Timeout](atlas-08.md#ko17-74) <br>[幂等性 · Idempotency](atlas-14.md#k11-11) <br>[幂等性 · Idempotency](atlas-13.md#k06-04) | [超时后调用次数<br>retry count](project-65.md#s14) |
| 18　[受限运行环境 · Bounded execution](unit-19.md#k65-15) | [沙箱 · Sandbox](atlas-14.md#k11-14) <br>[最小权限原则 · Least privilege](atlas-13.md#k06-07) <br>[脱敏审查 · Redaction review](atlas-13.md#k08-15) <br>[数据最小化 · Data minimization](atlas-18.md#k40-12) | [最少数据清单<br>minimum inputs](project-65.md#s15) |
| 19　[调用轨迹与故障归因 · Traces and diagnosis](unit-19.md#k65-17) | [调用轨迹 · Execution trace](atlas-26.md#kt65-06) <br>[失效归因 · Failure attribution](atlas-13.md#k08-11) <br>[结构化日志 · Structured logging](atlas-08.md#ko17-62) <br>[根因分析 · Root cause analysis](atlas-08.md#ko17-75) | [失败步骤标记<br>failure annotation](project-65.md#s17) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f02)　·　[加州大学伯克利分校 · 大语言模型智能体课程 · UC Berkeley · LLM agents course](https://rdi.berkeley.edu/llm-agents/f24)　·　[加州大学伯克利分校 · 大语言模型智能体课程 / UC Berkeley · LLM agents course](https://rdi.berkeley.edu/llm-agents/f24)

**延伸阅读 · Companion studies**　[R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11)　·　[P65 Towards a Science of AI Agent Reliability](PROJECT-RESEARCH.md#p65)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-02.md#l108)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-02.md#l110)

---

<a id="l110"></a>

## 110　AI 工具连接器开发 · AI tool connectors

**交付 · Deliverable**　只读工具、参数约定与兼容测试 · Read-only integration and compatibility tests

17 个技能分区 · units　/　22 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f02)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备去标识样例、预期结果、设备和成本约束，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — De-identified cases, expected outputs, hardware and cost limits.

2. **试作 · Prototype**　把“只读工具、参数约定与兼容测试”缩成能单独检查的一个样本，用“模式版本”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Read-only integration and compatibility tests). Annotate the first decision involving Schema version. Save the original.

3. **变式 · Stress test**　加入“日期从文本改为数字”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Date changes from text to number. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　旧样本回放后再升级，能解析不等于含义一致。按同一方法完成其余部分，交付“只读工具、参数约定与兼容测试”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Replay old inputs because parsing can hide semantic changes. Apply the check across the full deliverable (Read-only integration and compatibility tests). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 模式版本 · Schema version

标明字段约定的版本

Version of a data contract

![模式版本 · Schema version · 日期从文本改为数字 · Date changes from text to number → 旧样本回放后再升级，能解析不等于含义一致 · Replay old inputs because parsing can hide semantic changes](figures/lab-110.png)

**初阶 · Start**

我是第一次做「AI 工具连接器开发」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“模式版本”（标明字段约定的版本），让我指出它在哪里起作用。说明离完成“只读工具、参数约定与兼容测试”还差哪一步。

I am new to AI tool connectors. Ask who will use the result and what materials I have. Demonstrate Schema version (Version of a data contract) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Read-only integration and compatibility tests.

**中阶 · Compare**

为「AI 工具连接器开发」准备两版“只读工具、参数约定与兼容测试”。先列所需材料（去标识样例、预期结果、设备和成本约束），缺项留空。A 按正常条件试作，B 只引入“日期从文本改为数字”。对照“模式版本”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for AI tool connectors. Target — Read-only integration and compatibility tests. Gather the inputs (De-identified cases, expected outputs, hardware and cost limits) and mark gaps. Build a baseline, then vary only this condition — Date changes from text to number. Use Schema version to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「AI 工具连接器开发」的交付评审，审查[我的样稿与原始记录]。验收对象为“只读工具、参数约定与兼容测试”。先独立判断，再处理“日期从文本改为数字”。用“模式版本”复核这一方案——旧样本回放后再升级，能解析不等于含义一致。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for AI tool connectors. Deliverable — Read-only integration and compatibility tests. Record your judgment before testing this change — Date changes from text to number. Evaluate the following proposal using Schema version — Replay old inputs because parsing can hide semantic changes. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

日期从文本改为数字。旧样本回放后再升级，能解析不等于含义一致。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。

Date changes from text to number. Replay old inputs because parsing can hide semantic changes. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs.

### 110　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[后端服务与接口设计 · Back ends and APIs](unit-02.md#k06-04) | [幂等性 · Idempotency](atlas-13.md#k06-04) | [重放后的新增记录数<br>new records after replay](studio-06.md#t06-04) |
| 02　[代码审查与重构 · Code reviews and refactoring](unit-03.md#k06-11) | [圈复杂度 · Cyclomatic complexity](atlas-13.md#k06-11) | [新增独立判断分支数<br>new independent branches](studio-06.md#t06-11) |
| 03　[测试设计与回归用例 · Test planning and regression suites](unit-03.md#k06-12) | [边界条件 · Edge case](atlas-13.md#k06-12) | [空输入的预期返回值<br>expected empty result](studio-06.md#t06-12) |
| 04　[Git 协作与版本发布 · Git workflows and releases](unit-03.md#k06-13) | [语义化版本 · Semantic versioning](atlas-13.md#k06-13) | [受影响的调用方字段<br>affected client field](studio-06.md#t06-13) |
| 05　[开发文档与接口示例 · Developer docs and API examples](unit-03.md#k06-14) | [契约测试 · Contract test](atlas-13.md#k06-14) | [空值下消费方预期<br>consumer expectation for null](studio-06.md#t06-14) |
| 06　[旧系统升级与兼容性 · Legacy modernization and compatibility](unit-03.md#k06-17) | [向后兼容 · Backward compatibility](atlas-13.md#k06-17) | [旧版载入时的默认行为<br>legacy loading defaults](studio-06.md#t06-17) |
| 07　[无代码跨应用自动化 · No-code app automation](unit-04.md#k11-01) | [连接器 · Connector](atlas-14.md#k11-01) | [只读连接的停止位置<br>read-only stopping point](studio-11.md#t11-01) |
| 08　[智能体职责与工具选择 · Agent responsibilities and tools](unit-04.md#k11-04) | [角色提示 · Role prompt](atlas-14.md#k11-04) | [超出只读职责的请求<br>request outside the read-only role](studio-11.md#t11-04) |
| 09　[工具调用与参数约束 · Tool calls and parameter rules](unit-04.md#k11-05) | [参数校验 · Parameter validation](atlas-14.md#k11-05) | [缺参后的拒绝原因<br>reason for rejecting incomplete input](studio-11.md#t11-05) |
| 10　[人工复核与授权边界 · Human review and approvals](unit-04.md#k11-09) | [人工确认 · Human approval](atlas-14.md#k11-09) | [确认前待办项<br>pending action awaiting consent](studio-11.md#t11-09) |
| 11　[异常重试与重复执行检查 · Retries and duplicate prevention](unit-04.md#k11-11) | [幂等性 · Idempotency](atlas-14.md#k11-11) | [重试后的唯一结果数<br>distinct outcomes after retries](studio-11.md#t11-11) |
| 12　[模型效果评测与回归 · Model evaluations and regression](unit-04.md#k11-12) | [回归测试 · Regression test](atlas-14.md#k11-12) | [修复前后同组测试记录<br>matched regression results](studio-11.md#t11-12) |
| 13　[运行日志与成本估算 · Run logs and cost estimates](unit-04.md#k11-13) | [令牌用量 · Token usage](atlas-14.md#k11-13) | [删减前后的必要上下文<br>essential context retained](studio-11.md#t11-13) |
| 14　[不可信输入与权限隔离 · Untrusted content and permission boundaries](unit-04.md#k11-14) | [沙箱 · Sandbox](atlas-14.md#k11-14) | [模拟与真实操作的边界<br>simulation boundary](studio-11.md#t11-14) |
| 15　[调用协议 · Tool interfaces](unit-19.md#k65-09) | [工具契约 · Tool contract](atlas-26.md#kt65-01) <br>[连接器 · Connector](atlas-14.md#k11-01) <br>[工具选择 · Tool selection](atlas-21.md#kx11-4a) <br>[工具调用 · Tool invocation](atlas-21.md#kx11-4b) <br>[参数校验 · Parameter validation](atlas-14.md#k11-05) <br>[契约测试 · Contract test](atlas-13.md#k06-14) | [只读调用样例<br>read-only request](project-65.md#s09) |
| 16　[超时、重试与幂等 · Timeouts and retries](unit-19.md#k65-14) | [超时 · Timeout](atlas-08.md#ko17-74) <br>[幂等性 · Idempotency](atlas-14.md#k11-11) <br>[幂等性 · Idempotency](atlas-13.md#k06-04) | [超时后调用次数<br>retry count](project-65.md#s14) |
| 17　[受限运行环境 · Bounded execution](unit-19.md#k65-15) | [沙箱 · Sandbox](atlas-14.md#k11-14) <br>[最小权限原则 · Least privilege](atlas-13.md#k06-07) <br>[脱敏审查 · Redaction review](atlas-13.md#k08-15) <br>[数据最小化 · Data minimization](atlas-18.md#k40-12) | [最少数据清单<br>minimum inputs](project-65.md#s15) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f02)　·　[加州大学伯克利分校 · 大语言模型智能体课程 · UC Berkeley · LLM agents course](https://rdi.berkeley.edu/llm-agents/f24)　·　[哈佛大学 CS50 · Python 单元测试讲义 · Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

**延伸阅读 · Companion studies**　[R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11)　·　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-02.md#l109)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-02.md#l111)

---

<a id="l111"></a>

## 111　提示词团队协作平台 · Prompt operations

**交付 · Deliverable**　多人审稿、版本对比和回归题库 · Review workflow, version comparison and tests

19 个技能分区 · units　/　20 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f02)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备去标识样例、预期结果、设备和成本约束，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — De-identified cases, expected outputs, hardware and cost limits.

2. **试作 · Prototype**　把“多人审稿、版本对比和回归题库”缩成能单独检查的一个样本，用“提示词差异审查”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Review workflow, version comparison and tests). Annotate the first decision involving Prompt diff review. Save the original.

3. **变式 · Stress test**　加入“删一句后不再标未知项”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — One deletion drops uncertainty labels. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　用缺资料题复测，完整样本看不出遗漏。按同一方法完成其余部分，交付“多人审稿、版本对比和回归题库”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Retest incomplete inputs to expose omissions. Apply the check across the full deliverable (Review workflow, version comparison and tests). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 提示词差异审查 · Prompt diff review

逐项核对指令改动

Inspect changes to instructions

![提示词差异审查 · Prompt diff review · 删一句后不再标未知项 · One deletion drops uncertainty labels → 用缺资料题复测，完整样本看不出遗漏 · Retest incomplete inputs to expose omissions](figures/lab-111.png)

**初阶 · Start**

我是第一次做「提示词团队协作平台」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“提示词差异审查”（逐项核对指令改动），让我指出它在哪里起作用。说明离完成“多人审稿、版本对比和回归题库”还差哪一步。

I am new to Prompt operations. Ask who will use the result and what materials I have. Demonstrate Prompt diff review (Inspect changes to instructions) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Review workflow, version comparison and tests.

**中阶 · Compare**

为「提示词团队协作平台」准备两版“多人审稿、版本对比和回归题库”。先列所需材料（去标识样例、预期结果、设备和成本约束），缺项留空。A 按正常条件试作，B 只引入“删一句后不再标未知项”。对照“提示词差异审查”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Prompt operations. Target — Review workflow, version comparison and tests. Gather the inputs (De-identified cases, expected outputs, hardware and cost limits) and mark gaps. Build a baseline, then vary only this condition — One deletion drops uncertainty labels. Use Prompt diff review to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「提示词团队协作平台」的交付评审，审查[我的样稿与原始记录]。验收对象为“多人审稿、版本对比和回归题库”。先独立判断，再处理“删一句后不再标未知项”。用“提示词差异审查”复核这一方案——用缺资料题复测，完整样本看不出遗漏。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Prompt operations. Deliverable — Review workflow, version comparison and tests. Record your judgment before testing this change — One deletion drops uncertainty labels. Evaluate the following proposal using Prompt diff review — Retest incomplete inputs to expose omissions. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

删一句后不再标未知项。用缺资料题复测，完整样本看不出遗漏。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。

One deletion drops uncertainty labels. Retest incomplete inputs to expose omissions. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs.

### 111　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[让 AI 反问并帮我选 · Guided prompting through questions](unit-03.md#k08-01) | [澄清式提问 · Clarifying questions](atlas-13.md#k08-01) | [一个回答能排除的选项<br>options excluded by one answer](studio-08.md#t08-01) |
| 02　[模糊需求变任务说明 · Turning vague goals into briefs](unit-03.md#k08-02) | [任务规格化 · Task specification](atlas-13.md#k08-02) | [格式变化前后的字段映射<br>output field mapping](studio-08.md#t08-02) |
| 03　[按任务选择模型与工具 · Matching tools to tasks](unit-03.md#k08-03) | [模型匹配 · Model fit](atlas-13.md#k08-03) | [相同样本的质量和成本<br>matched quality and cost](studio-08.md#t08-03) |
| 04　[准备背景与参考材料 · Context and reference packs](unit-03.md#k08-04) | [依据材料作答 · Grounding](atlas-13.md#k08-04) | [无法从材料推出的主张<br>unsupported claim](studio-08.md#t08-04) |
| 05　[指定受众与角色边界 · Audience and role boundaries](unit-03.md#k08-05) | [角色限定 · Role scoping](atlas-13.md#k08-05) | [去掉角色后缺失的要求<br>lost role requirement](studio-08.md#t08-05) |
| 06　[用示例和反例描述标准 · Examples and counterexamples](unit-03.md#k08-06) | [对照示例 · Contrastive examples](atlas-13.md#k08-06) | [正反例的最小差别<br>minimal contrast](studio-08.md#t08-06) |
| 07　[拆解长任务与检查点 · Task breakdown and checkpoints](unit-03.md#k08-07) | [检查点 · Checkpoint](atlas-13.md#k08-07) | [恢复所需的最后结果<br>last state needed to resume](studio-08.md#t08-07) |
| 08　[处理互相冲突的要求 · Resolving conflicting constraints](unit-03.md#k08-08) | [优先级排序 · Priority ordering](atlas-13.md#k08-08) | [无法同时满足的条件对<br>incompatible constraints](studio-08.md#t08-08) |
| 09　[指定表格、清单与 JSON 输出 · Tables, checklists and JSON output](unit-03.md#k08-09) | [结构化输出 · Structured output](atlas-13.md#k08-09) | [两类空值的输出样例<br>null and empty outputs](studio-08.md#t08-09) |
| 10　[对比两版结果与修改 · Comparing and revising outputs](unit-03.md#k08-10) | [差异比对 · Diff comparison](atlas-13.md#k08-10) | [限定词影响的那一行<br>line affected by qualifier](studio-08.md#t08-10) |
| 11　[分析提示词失效原因 · Diagnosing failed prompts](unit-03.md#k08-11) | [失效归因 · Failure attribution](atlas-13.md#k08-11) | [新旧样例的共同失败点<br>shared failure across examples](studio-08.md#t08-11) |
| 12　[多轮对话与上下文交接 · Conversation handoffs](unit-03.md#k08-12) | [上下文交接 · Context handoff](atlas-13.md#k08-12) | [接手人缺的必要上下文<br>context missing at handover](studio-08.md#t08-12) |
| 13　[提示词模板与版本管理 · Prompt templates and versioning](unit-03.md#k08-13) | [版本控制 · Version control](atlas-13.md#k08-13) | [旧版提示对应输出<br>prior version output](studio-08.md#t08-13) |
| 14　[识别不确定回答与编造 · Detecting unsupported answers](unit-03.md#k08-14) | [幻觉检测 · Hallucination detection](atlas-13.md#k08-14) | [出处与主张逐句对照<br>claim-to-source alignment](studio-08.md#t08-14) |
| 15　[隐私脱敏与上传前检查 · Redaction before upload](unit-03.md#k08-15) | [脱敏审查 · Redaction review](atlas-13.md#k08-15) | [可联合识别的剩余字段<br>remaining identifying combination](studio-08.md#t08-15) |
| 16　[人工复核与授权边界 · Human review and approvals](unit-04.md#k11-09) | [人工确认 · Human approval](atlas-14.md#k11-09) | [确认前待办项<br>pending action awaiting consent](studio-11.md#t11-09) |
| 17　[模型效果评测与回归 · Model evaluations and regression](unit-04.md#k11-12) | [回归测试 · Regression test](atlas-14.md#k11-12) | [修复前后同组测试记录<br>matched regression results](studio-11.md#t11-12) |
| 18　[运行日志与成本估算 · Run logs and cost estimates](unit-04.md#k11-13) | [令牌用量 · Token usage](atlas-14.md#k11-13) | [删减前后的必要上下文<br>essential context retained](studio-11.md#t11-13) |
| 19　[工作交接包 · Handover packets](unit-01.md#k03-08) | [权限清单 · Access list](atlas-13.md#k03-08) | [离组后的访问复核记录<br>access review after departure](studio-03.md#t03-08) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f02)　·　[哈佛大学职业与终身学习 · 大语言模型与提示课 · Harvard Professional & Lifelong Learning · LLM and prompting course](https://pll.harvard.edu/course/large-language-models-and-prompt-engineering-ai-fundamentals)　·　[加州大学伯克利分校 · 大语言模型智能体课程 · UC Berkeley · LLM agents course](https://rdi.berkeley.edu/llm-agents/f24)

**延伸阅读 · Companion studies**　[R08 提问能力与成绩 · Prompting versus attainment](STUDIO-RESEARCH.md#r08)　·　[R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-02.md#l110)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-02.md#l112)

---

<a id="l112"></a>

## 112　扫描件识别与人工校对 · Document recognition and review

**交付 · Deliverable**　票据样本、字段结果和校对队列 · Document samples, extracted fields and review queue

17 个技能分区 · units　/　44 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f02)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备去标识样例、预期结果、设备和成本约束，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — De-identified cases, expected outputs, hardware and cost limits.

2. **试作 · Prototype**　把“票据样本、字段结果和校对队列”缩成能单独检查的一个样本，用“字符错误率”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Document samples, extracted fields and review queue). Annotate the first decision involving Character error rate. Save the original.

3. **变式 · Stress test**　加入“百字错一位发票金额”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — One wrong amount digit among 100 characters. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　总体百分之一仍须复查金额，字段风险不同。按同一方法完成其余部分，交付“票据样本、字段结果和校对队列”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Audit amounts separately despite one percent error. Apply the check across the full deliverable (Document samples, extracted fields and review queue). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 字符错误率 · Character error rate

增删改字符数除以参考长度

Character edits divided by reference length

![字符错误率 · Character error rate · 百字错一位发票金额 · One wrong amount digit among 100 characters → 总体百分之一仍须复查金额，字段风险不同 · Audit amounts separately despite one percent error](figures/lab-112.png)

**初阶 · Start**

我是第一次做「扫描件识别与人工校对」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“字符错误率”（增删改字符数除以参考长度），让我指出它在哪里起作用。说明离完成“票据样本、字段结果和校对队列”还差哪一步。

I am new to Document recognition and review. Ask who will use the result and what materials I have. Demonstrate Character error rate (Character edits divided by reference length) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Document samples, extracted fields and review queue.

**中阶 · Compare**

为「扫描件识别与人工校对」准备两版“票据样本、字段结果和校对队列”。先列所需材料（去标识样例、预期结果、设备和成本约束），缺项留空。A 按正常条件试作，B 只引入“百字错一位发票金额”。对照“字符错误率”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Document recognition and review. Target — Document samples, extracted fields and review queue. Gather the inputs (De-identified cases, expected outputs, hardware and cost limits) and mark gaps. Build a baseline, then vary only this condition — One wrong amount digit among 100 characters. Use Character error rate to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「扫描件识别与人工校对」的交付评审，审查[我的样稿与原始记录]。验收对象为“票据样本、字段结果和校对队列”。先独立判断，再处理“百字错一位发票金额”。用“字符错误率”复核这一方案——总体百分之一仍须复查金额，字段风险不同。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Document recognition and review. Deliverable — Document samples, extracted fields and review queue. Record your judgment before testing this change — One wrong amount digit among 100 characters. Evaluate the following proposal using Character error rate — Audit amounts separately despite one percent error. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

百字错一位发票金额。总体百分之一仍须复查金额，字段风险不同。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。

One wrong amount digit among 100 characters. Audit amounts separately despite one percent error. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs.

### 112　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[扫描件识字与表格还原 · OCR and table reconstruction](unit-04.md#k10-01) | [版面分析 · Layout analysis](atlas-14.md#k10-01) | [双栏文本阅读顺序<br>two-column reading order](studio-10.md#t10-01) |
| 02　[长 PDF 摘要与逐页定位 · Long PDF summaries with page references](unit-04.md#k10-02) | [文本锚点 · Text anchor](atlas-14.md#k10-02) | [页码和相邻词<br>page and neighbouring words](studio-10.md#t10-02) |
| 03　[多份文档对照找差异 · Document comparison](unit-04.md#k10-03) | [差异清单 · Delta list](atlas-14.md#k10-03) | [同单位换算后的差额<br>difference after unit conversion](studio-10.md#t10-03) |
| 04　[合同、发票与表单字段提取 · Form and invoice extraction](unit-04.md#k10-04) | [字段映射 · Field mapping](atlas-14.md#k10-04) | [拆分字段的回拼结果<br>recombined field value](studio-10.md#t10-04) |
| 05　[图片、图表与截图解读 · Reading screenshots and charts](unit-04.md#k10-05) | [图注核对 · Caption check](atlas-14.md#k10-05) | [页码、图号与原图标题<br>page, figure and caption](studio-10.md#t10-05) |
| 06　[文档格式转换与重排 · Document conversion and reflow](unit-04.md#k10-07) | [样式保留 · Style preservation](atlas-14.md#k10-07) | [首个文字溢出位置<br>first overflow location](studio-10.md#t10-07) |
| 07　[文档脱敏与共享版本 · Redacted sharing copies](unit-04.md#k10-08) | [敏感字段遮蔽 · Sensitive field masking](atlas-14.md#k10-08) | [页眉检查结果<br>header redaction check](studio-10.md#t10-08) |
| 08　[文件命名、归档与去重 · File naming, filing and deduplication](unit-04.md#k10-09) | [内容哈希 · Content hash](atlas-14.md#k10-09) | [同名文件的内容校验结果<br>content comparison for namesakes](studio-10.md#t10-09) |
| 09　[资料标签与检索目录 · Tags and finding aids](unit-04.md#k10-12) | [受控词表 · Controlled vocabulary](atlas-14.md#k10-12) | [同形词的两个概念编号<br>distinct concept identifiers](studio-10.md#t10-12) |
| 10　[训练数据整理与标注 · Training data and annotation](unit-12.md#k39-02) | [标注一致性 · Label consistency](atlas-17.md#k39-02) | [争议样本与标注准则<br>disputed example and rule](studio-39.md#t39-02) |
| 11　[图像识别与目标检测 · Image classification and detection](unit-13.md#k39-07) | [边界框 · Bounding box](atlas-17.md#k39-07) | [可见部分与标框边界<br>visible extent and box](studio-39.md#t39-07) |
| 12　[评估指标与错误分析 · Metrics and error analysis](unit-13.md#k39-10) | [混淆矩阵 · Confusion matrix](atlas-17.md#k39-10) | [每类真实数与预测数<br>true and predicted counts by class](studio-39.md#t39-10) |
| 13　[文档提取 · Document intake](unit-20.md#k87-04) | [版面分析 · Layout analysis](atlas-14.md#k10-01) <br>[文本锚点 · Text anchor](atlas-14.md#k10-02) <br>[差异清单 · Delta list](atlas-14.md#k10-03) <br>[字段映射 · Field mapping](atlas-14.md#k10-04) <br>[图注核对 · Caption check](atlas-14.md#k10-05) <br>[样式保留 · Style preservation](atlas-14.md#k10-07) <br>[敏感字段遮蔽 · Sensitive field masking](atlas-14.md#k10-08) | [原文定位样本<br>source sample](project-87.md#s04) |
| 14　[字段字典 · Field dictionary](unit-20.md#k87-05) | [受控词表 · Controlled vocabulary](atlas-14.md#k10-12) <br>[统计粒度 · Granularity](atlas-08.md#ko18-21) <br>[唯一键 · Unique key](atlas-08.md#ko18-22) <br>[复合键 · Composite key](atlas-08.md#ko18-118) <br>[数据字典 · Data dictionary](atlas-08.md#ko18-119) | [列名映射表<br>column map](project-87.md#s05) |
| 15　[清洗与规范化 · Text cleanup](unit-20.md#k87-06) | [去除多余空格 · TRIM](atlas-08.md#ko18-75) <br>[清除控制字符 · CLEAN](atlas-08.md#ko18-76) <br>[文本长度 · LEN](atlas-08.md#ko18-77) <br>[左侧截取 · LEFT](atlas-08.md#ko18-78) <br>[右侧截取 · RIGHT](atlas-08.md#ko18-79) <br>[中段截取 · MID](atlas-08.md#ko18-80) <br>[区分大小写定位 · FIND](atlas-08.md#ko18-81) <br>[忽略大小写定位 · SEARCH](atlas-08.md#ko18-82) <br>[按内容替换 · SUBSTITUTE](atlas-08.md#ko18-83) <br>[分列 · TEXTSPLIT](atlas-08.md#ko18-84) <br>[文本合并 · TEXTJOIN](atlas-08.md#ko18-85) <br>[统一大写 · UPPER](atlas-08.md#ko18-86) <br>[精确文本比较 · EXACT](atlas-08.md#ko18-87) <br>[文本转数值 · VALUE](atlas-08.md#ko18-88) <br>[脏数据标记 · Dirty flag](atlas-13.md#k06-15) | [脏数据改动表<br>cleanup diff](project-87.md#s06) |
| 16　[异常分流 · Exceptions](unit-20.md#k87-15) | [异常分流 · Exception routing](atlas-26.md#kt87-04) <br>[参数校验 · Parameter validation](atlas-14.md#k11-05) <br>[断点续跑 · Resume from checkpoint](atlas-21.md#kx11-8a) <br>[从头重跑 · Rerun from scratch](atlas-21.md#kx11-8b) <br>[错误消息 · Error message](atlas-07.md#ko17-21) <br>[异常处理 · Exception handling](atlas-07.md#ko17-25) <br>[超时 · Timeout](atlas-08.md#ko17-74) | [待核记录表<br>exceptions](project-87.md#s15) |
| 17　[人工复核 · Review](unit-20.md#k87-16) | [人工复核队列 · Human review queue](atlas-26.md#kt87-01) <br>[人工确认 · Human approval](atlas-14.md#k11-09) <br>[交接协议 · Handoff protocol](atlas-14.md#k11-10) <br>[最小权限 · Least privilege](atlas-18.md#k40-10) <br>[二次确认 · Secondary verification](atlas-18.md#k40-13) | [审批留痕<br>approval trail](project-87.md#s16) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f02)　·　[斯坦福大学图书馆 · 研究元数据教学指南 · Stanford Libraries · Metadata teaching guide](https://guides.library.stanford.edu/research-metadata)　·　[加州大学伯克利分校 Data 8 · 配套开放教材 · UC Berkeley Data 8 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

**延伸阅读 · Companion studies**　[R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10)　·　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-02.md#l111)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-02.md#l113)

---

<a id="l113"></a>

## 113　计算机视觉质检 · Computer vision inspection

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C924　机器视觉光学选型与标定 · Machine vision optics](prompts/cases-29.md#c924)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-29.md#c924)

> 用[标定板数据]写视场要求、误差分布和重标条件。
>
> Specify field of view, residuals and recalibration from [target data].

**交付 · Deliverable**　缺陷样本集与误检漏检清单 · Defect samples and error catalogue

17 个技能分区 · units　/　18 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f02)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备去标识样例、预期结果、设备和成本约束，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — De-identified cases, expected outputs, hardware and cost limits.

2. **试作 · Prototype**　把“缺陷样本集与误检漏检清单”缩成能单独检查的一个样本，用“交并比”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Defect samples and error catalogue). Annotate the first decision involving Intersection over union. Save the original.

3. **变式 · Stress test**　加入“预测框包住缺陷也包住半块板”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Box includes half the board. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　检查并集惩罚过大框，另统计漏检。按同一方法完成其余部分，交付“缺陷样本集与误检漏检清单”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Use union to penalise loose boxes and count misses. Apply the check across the full deliverable (Defect samples and error catalogue). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 交并比 · Intersection over union

重合面积除以并集面积

Overlap area divided by union area

![交并比 · Intersection over union · 预测框包住缺陷也包住半块板 · Box includes half the board → 检查并集惩罚过大框，另统计漏检 · Use union to penalise loose boxes and count misses](figures/lab-113.png)

**初阶 · Start**

我是第一次做「计算机视觉质检」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“交并比”（重合面积除以并集面积），让我指出它在哪里起作用。说明离完成“缺陷样本集与误检漏检清单”还差哪一步。

I am new to Computer vision inspection. Ask who will use the result and what materials I have. Demonstrate Intersection over union (Overlap area divided by union area) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Defect samples and error catalogue.

**中阶 · Compare**

为「计算机视觉质检」准备两版“缺陷样本集与误检漏检清单”。先列所需材料（去标识样例、预期结果、设备和成本约束），缺项留空。A 按正常条件试作，B 只引入“预测框包住缺陷也包住半块板”。对照“交并比”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Computer vision inspection. Target — Defect samples and error catalogue. Gather the inputs (De-identified cases, expected outputs, hardware and cost limits) and mark gaps. Build a baseline, then vary only this condition — Box includes half the board. Use Intersection over union to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「计算机视觉质检」的交付评审，审查[我的样稿与原始记录]。验收对象为“缺陷样本集与误检漏检清单”。先独立判断，再处理“预测框包住缺陷也包住半块板”。用“交并比”复核这一方案——检查并集惩罚过大框，另统计漏检。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Computer vision inspection. Deliverable — Defect samples and error catalogue. Record your judgment before testing this change — Box includes half the board. Evaluate the following proposal using Intersection over union — Use union to penalise loose boxes and count misses. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

预测框包住缺陷也包住半块板。检查并集惩罚过大框，另统计漏检。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。

Box includes half the board. Use union to penalise loose boxes and count misses. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs.

### 113　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[问题定义与基线模型 · Problem framing and baselines](unit-12.md#k39-01) | [基线模型 · Baseline model](atlas-17.md#k39-01) | [多数类基线的逐类召回<br>recall by class at baseline](studio-39.md#t39-01) |
| 02　[训练数据整理与标注 · Training data and annotation](unit-12.md#k39-02) | [标注一致性 · Label consistency](atlas-17.md#k39-02) | [争议样本与标注准则<br>disputed example and rule](studio-39.md#t39-02) |
| 03　[特征设计与数据泄漏检查 · Features and leakage checks](unit-12.md#k39-03) | [数据泄漏 · Data leakage](atlas-17.md#k39-03) | [跨集合的同源编号<br>shared origin IDs across splits](studio-39.md#t39-03) |
| 04　[训练集划分与交叉验证 · Splits and cross-validation](unit-12.md#k39-04) | [分层抽样 · Stratified sampling](atlas-17.md#k39-04) | [稀有类无法分层的记录<br>rare class split limitation](studio-39.md#t39-04) |
| 05　[分类、回归与聚类 · Classification, regression and clustering](unit-13.md#k39-05) | [过拟合 · Overfitting](atlas-17.md#k39-05) | [训练与验证误差拐点<br>training and validation turning points](studio-39.md#t39-05) |
| 06　[图像识别与目标检测 · Image classification and detection](unit-13.md#k39-07) | [边界框 · Bounding box](atlas-17.md#k39-07) | [可见部分与标框边界<br>visible extent and box](studio-39.md#t39-07) |
| 07　[评估指标与错误分析 · Metrics and error analysis](unit-13.md#k39-10) | [混淆矩阵 · Confusion matrix](atlas-17.md#k39-10) | [每类真实数与预测数<br>true and predicted counts by class](studio-39.md#t39-10) |
| 08　[模型解释与偏差评估 · Explainability and bias reviews](unit-13.md#k39-11) | [SHAP值 · SHAP value](atlas-17.md#k39-11) | [相关特征的归因变化<br>attribution shift across correlated features](studio-39.md#t39-11) |
| 09　[模型部署、漂移与监测 · Deployment and drift monitoring](unit-13.md#k39-12) | [概念漂移 · Concept drift](atlas-17.md#k39-12) | [跨季节的分组误差<br>error by season](studio-39.md#t39-12) |
| 10　[推理速度与资源预算 · Inference performance and costs](unit-13.md#k39-13) | [推理延迟 · Inference latency](atlas-17.md#k39-13) | [两档并发的尾部延迟<br>tail latency at both loads](studio-39.md#t39-13) |
| 11　[首件确认与来料检验 · First article and incoming inspections](unit-13.md#k42-05) | [首件检验 · First article inspection](atlas-18.md#k42-05) | [首件未记录的检验项<br>missing first-article field](studio-42.md#t42-05) |
| 12　[检验计划与抽样记录 · Inspection and sampling plans](unit-13.md#k42-06) | [样本量 · Sample size](atlas-18.md#k42-06) | [样本未覆盖的时段<br>time windows outside the sample](studio-42.md#t42-06) |
| 13　[量具校验与测量一致性 · Measurement system checks](unit-13.md#k42-07) | [测量重复性 · Measurement repeatability](atlas-18.md#k42-07) | [同件重复测量的离散程度<br>spread of repeated readings](studio-42.md#t42-07) |
| 14　[过程控制图与变异分析 · Process control charts](unit-13.md#k42-08) | [控制界限 · Control limits](atlas-18.md#k42-08) | [控制限和规格限各自来源<br>sources of control and specification limits](studio-42.md#t42-08) |
| 15　[失效模式与影响分析 · Failure mode and effects analysis](unit-14.md#k42-09) | [失效模式与影响分析 · Failure mode and effects analysis (FMEA)](atlas-18.md#k42-09) | [严重度与发生频次分项<br>separate severity and frequency](studio-42.md#t42-09) |
| 16　[质量异常与纠正措施 · Nonconformities and corrective actions](unit-14.md#k42-10) | [临时遏制措施 · Interim containment](atlas-18.md#k42-10) | [缺少隔离凭据的批次<br>lot lacking containment record](studio-42.md#t42-10) |
| 17　[批次追溯与召回资料 · Lot traceability and recall records](unit-14.md#k42-11) | [批次追溯 · Lot traceability](atlas-18.md#k42-11) | [重复批号对应的时间记录<br>timestamps separating duplicate lot IDs](studio-42.md#t42-11) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f02)　·　[加州大学伯克利分校 Data 8 · 配套开放教材 · UC Berkeley Data 8 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)　·　[麻省理工学院 · 统计过程控制讲义 · MIT · Statistical process control lecture](https://ocw.mit.edu/courses/2-008-design-and-manufacturing-ii-spring-2025/mit2_008_s25_lec12.pdf)

**延伸阅读 · Companion studies**　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　·　[R42 稀缺缺陷样本 · Scarce defect data](STUDIO-RESEARCH.md#r42)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-02.md#l112)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-02.md#l114)

---

<a id="l114"></a>

## 114　个性化推荐系统 · Recommender systems

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C585　冷启动推荐实验 · Cold-start recommendations](prompts/cases-04.md#c585)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-04.md#c585)

> 为[没有历史记录的用户]设计首轮选择题，比较相关性和多样性，允许跳过。
>
> Ask optional first-use questions for [new users] and compare relevance with variety.

**交付 · Deliverable**　冷启动方案和推荐清单对照 · Cold-start strategy and ranked lists

19 个技能分区 · units　/　20 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f02)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备去标识样例、预期结果、设备和成本约束，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — De-identified cases, expected outputs, hardware and cost limits.

2. **试作 · Prototype**　把“冷启动方案和推荐清单对照”缩成能单独检查的一个样本，用“冷启动”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Cold-start strategy and ranked lists). Annotate the first decision involving Cold start. Save the original.

3. **变式 · Stress test**　加入“新书从未进入推荐位”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — New books never appear. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　按上架时长分组，热销总分会掩盖新品缺席。按同一方法完成其余部分，交付“冷启动方案和推荐清单对照”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Split by item age to reveal missing new releases. Apply the check across the full deliverable (Cold-start strategy and ranked lists). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 冷启动 · Cold start

新用户或商品缺少历史

Little history for new users or items

![冷启动 · Cold start · 新书从未进入推荐位 · New books never appear → 按上架时长分组，热销总分会掩盖新品缺席 · Split by item age to reveal missing new releases](figures/lab-114.png)

**初阶 · Start**

我是第一次做「个性化推荐系统」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“冷启动”（新用户或商品缺少历史），让我指出它在哪里起作用。说明离完成“冷启动方案和推荐清单对照”还差哪一步。

I am new to Recommender systems. Ask who will use the result and what materials I have. Demonstrate Cold start (Little history for new users or items) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Cold-start strategy and ranked lists.

**中阶 · Compare**

为「个性化推荐系统」准备两版“冷启动方案和推荐清单对照”。先列所需材料（去标识样例、预期结果、设备和成本约束），缺项留空。A 按正常条件试作，B 只引入“新书从未进入推荐位”。对照“冷启动”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Recommender systems. Target — Cold-start strategy and ranked lists. Gather the inputs (De-identified cases, expected outputs, hardware and cost limits) and mark gaps. Build a baseline, then vary only this condition — New books never appear. Use Cold start to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「个性化推荐系统」的交付评审，审查[我的样稿与原始记录]。验收对象为“冷启动方案和推荐清单对照”。先独立判断，再处理“新书从未进入推荐位”。用“冷启动”复核这一方案——按上架时长分组，热销总分会掩盖新品缺席。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Recommender systems. Deliverable — Cold-start strategy and ranked lists. Record your judgment before testing this change — New books never appear. Evaluate the following proposal using Cold start — Split by item age to reveal missing new releases. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

新书从未进入推荐位。按上架时长分组，热销总分会掩盖新品缺席。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。

New books never appear. Split by item age to reveal missing new releases. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs.

### 114　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[问题定义与基线模型 · Problem framing and baselines](unit-12.md#k39-01) | [基线模型 · Baseline model](atlas-17.md#k39-01) | [多数类基线的逐类召回<br>recall by class at baseline](studio-39.md#t39-01) |
| 02　[训练数据整理与标注 · Training data and annotation](unit-12.md#k39-02) | [标注一致性 · Label consistency](atlas-17.md#k39-02) | [争议样本与标注准则<br>disputed example and rule](studio-39.md#t39-02) |
| 03　[特征设计与数据泄漏检查 · Features and leakage checks](unit-12.md#k39-03) | [数据泄漏 · Data leakage](atlas-17.md#k39-03) | [跨集合的同源编号<br>shared origin IDs across splits](studio-39.md#t39-03) |
| 04　[训练集划分与交叉验证 · Splits and cross-validation](unit-12.md#k39-04) | [分层抽样 · Stratified sampling](atlas-17.md#k39-04) | [稀有类无法分层的记录<br>rare class split limitation](studio-39.md#t39-04) |
| 05　[推荐与排序系统 · Recommendations and ranking](unit-13.md#k39-08) | [召回率 · Recall](atlas-17.md#k39-08) | [少数类漏判的数量<br>minority false negatives](studio-39.md#t39-08) |
| 06　[评估指标与错误分析 · Metrics and error analysis](unit-13.md#k39-10) | [混淆矩阵 · Confusion matrix](atlas-17.md#k39-10) | [每类真实数与预测数<br>true and predicted counts by class](studio-39.md#t39-10) |
| 07　[模型解释与偏差评估 · Explainability and bias reviews](unit-13.md#k39-11) | [SHAP值 · SHAP value](atlas-17.md#k39-11) | [相关特征的归因变化<br>attribution shift across correlated features](studio-39.md#t39-11) |
| 08　[模型部署、漂移与监测 · Deployment and drift monitoring](unit-13.md#k39-12) | [概念漂移 · Concept drift](atlas-17.md#k39-12) | [跨季节的分组误差<br>error by season](studio-39.md#t39-12) |
| 09　[推理速度与资源预算 · Inference performance and costs](unit-13.md#k39-13) | [推理延迟 · Inference latency](atlas-17.md#k39-13) | [两档并发的尾部延迟<br>tail latency at both loads](studio-39.md#t39-13) |
| 10　[选品与品类机会 · Product sourcing and categories](unit-10.md#k32-01) | [市场容量 · Market size](atlas-16.md#k32-01) | [可服务地区内的需求量<br>eligible regional demand](studio-32.md#t32-01) |
| 11　[店铺结构与商品分类 · Storefront navigation](unit-10.md#k32-02) | [类目映射 · Category mapping](atlas-16.md#k32-02) | [两个类目的选择依据<br>category choice criteria](studio-32.md#t32-02) |
| 12　[多规格商品建档 · Variant catalogs](unit-10.md#k32-03) | [SKU · Stock keeping unit](atlas-16.md#k32-03) | [颜色与单品编号对应表<br>colour-to-SKU mapping](studio-32.md#t32-03) |
| 13　[商品上架与属性校验 · Listing checks](unit-10.md#k32-04) | [必填属性 · Required attributes](atlas-16.md#k32-04) | [缺少单位的商品字段<br>field lacking a unit](studio-32.md#t32-04) |
| 14　[评价分析与商品改进 · Review mining](unit-10.md#k32-12) | [差评关键词 · Negative review keywords](atlas-17.md#k32-12) | [评价涉及的具体商品版本<br>reviewed product version](studio-32.md#t32-12) |
| 15　[独立站转化与复购 · Direct-to-consumer retention](unit-11.md#k32-14) | [复购周期 · Repurchase cycle](atlas-17.md#k32-14) | [节前节后的购买间隔<br>purchase intervals around the holiday](studio-32.md#t32-14) |
| 16　[漏斗、留存与同期群分析 · Funnels, retention and cohorts](unit-12.md#k38-07) | [同期群 · Cohort](atlas-17.md#k38-07) | [两种分组下的入组人次<br>cohort membership under both rules](studio-38.md#t38-07) |
| 17　[用户分群与价值分析 · Segmentation and customer value](unit-12.md#k38-08) | [客户生命周期价值 · Customer lifetime value](atlas-17.md#k38-08) | [售后成本纳入后的净值<br>net value including support costs](studio-38.md#t38-08) |
| 18　[A/B 测试设计与解读 · A/B tests](unit-12.md#k38-09) | [样本量 · Sample size](atlas-17.md#k38-09) | [流失后独立观测单位数与原功效假设<br>independent units remaining and original power assumptions](studio-38.md#t38-09) |
| 19　[回归分析与因果推断 · Regression and causal analysis](unit-12.md#k38-10) | [混杂变量 · Confounding variable](atlas-17.md#k38-10) | [干预前的组间差异<br>pre-intervention group gap](studio-38.md#t38-10) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f02)　·　[加州大学伯克利分校 Data 8 · 配套开放教材 · UC Berkeley Data 8 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)　·　[哈佛商学院在线课程 · 数字营销战略 · Harvard Business School Online · Digital marketing strategy](https://online.hbs.edu/courses/digital-marketing-strategy)

**延伸阅读 · Companion studies**　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　·　[R32 购物需求遗漏 · Missing shopping constraints](STUDIO-RESEARCH.md#r32)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-02.md#l113)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-02.md#l115)

---

<a id="l115"></a>

## 115　垂直搜索引擎 · Domain search engine

**[加练 M152　搜索要找一个答案还是尽量不漏 · Evaluate different search goals · Practice](fieldbook/practice-26.md#m152)**

> 把[查询和人工相关性标签]分成唯一答案、多个合格结果与全面搜集三类。分别检查首个正确位置、前几条质量与漏检项。

> Group [queries and relevance labels] by single answer, acceptable options or exhaustive search. Measure first hit, top results and omissions separately.

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C546　垂直资源导航与收录平台 · Curated resource directory](prompts/cases-02.md#c546)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-02.md#c546)

> 给[资源列表]设计收录条件、同义标签和过期链接的处置提示。
>
> Define inclusion, synonyms and stale-link handling for [resources].

**交付 · Deliverable**　行业索引、相关性题库与排序评估 · Index, relevance set and ranking evaluation

17 个技能分区 · units　/　45 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f02)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备去标识样例、预期结果、设备和成本约束，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — De-identified cases, expected outputs, hardware and cost limits.

2. **试作 · Prototype**　把“行业索引、相关性题库与排序评估”缩成能单独检查的一个样本，用“平均倒数排名”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Index, relevance set and ranking evaluation). Annotate the first decision involving Mean reciprocal rank. Save the original.

3. **变式 · Stress test**　加入“两题首条命中排一和四”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — First hits rank one and four. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　均值为0.625，另查多答案覆盖率。按同一方法完成其余部分，交付“行业索引、相关性题库与排序评估”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Score 0.625 and check coverage beyond first hits. Apply the check across the full deliverable (Index, relevance set and ranking evaluation). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 平均倒数排名 · Mean reciprocal rank

首个相关结果名次倒数的均值

Average reciprocal rank of the first relevant result

![平均倒数排名 · Mean reciprocal rank · 两题首条命中排一和四 · First hits rank one and four → 均值为0.625，另查多答案覆盖率 · Score 0.625 and check coverage beyond first hits](figures/lab-115.png)

**初阶 · Start**

我是第一次做「垂直搜索引擎」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“平均倒数排名”（首个相关结果名次倒数的均值），让我指出它在哪里起作用。说明离完成“行业索引、相关性题库与排序评估”还差哪一步。

I am new to Domain search engine. Ask who will use the result and what materials I have. Demonstrate Mean reciprocal rank (Average reciprocal rank of the first relevant result) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Index, relevance set and ranking evaluation.

**中阶 · Compare**

为「垂直搜索引擎」准备两版“行业索引、相关性题库与排序评估”。先列所需材料（去标识样例、预期结果、设备和成本约束），缺项留空。A 按正常条件试作，B 只引入“两题首条命中排一和四”。对照“平均倒数排名”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Domain search engine. Target — Index, relevance set and ranking evaluation. Gather the inputs (De-identified cases, expected outputs, hardware and cost limits) and mark gaps. Build a baseline, then vary only this condition — First hits rank one and four. Use Mean reciprocal rank to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「垂直搜索引擎」的交付评审，审查[我的样稿与原始记录]。验收对象为“行业索引、相关性题库与排序评估”。先独立判断，再处理“两题首条命中排一和四”。用“平均倒数排名”复核这一方案——均值为0.625，另查多答案覆盖率。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Domain search engine. Deliverable — Index, relevance set and ranking evaluation. Record your judgment before testing this change — First hits rank one and four. Evaluate the following proposal using Mean reciprocal rank — Score 0.625 and check coverage beyond first hits. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

两题首条命中排一和四。均值为0.625，另查多答案覆盖率。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。

First hits rank one and four. Score 0.625 and check coverage beyond first hits. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs.

### 115　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[素材清单 · Source inventory](unit-19.md#k69-02) | [一手来源 · Primary source](atlas-13.md#k09-03) <br>[时效标注 · Currency check](atlas-14.md#k09-05) <br>[素材溯源 · Asset provenance](atlas-14.md#k09-08) <br>[素材清单 · Asset checklist](atlas-15.md#k24-06) | [文献台账<br>source index](project-69.md#s02) |
| 02　[出处与页码 · Source locations](unit-19.md#k69-05) | [来源定位符 · Source locator](atlas-26.md#kt69-04) <br>[引文漂移 · Citation drift](atlas-13.md#k04-14) <br>[引证溯源 · Citation tracing](atlas-13.md#k09-01) <br>[答案溯源 · Answer sourcing](atlas-14.md#k10-11) | [可回跳的引文<br>linked quotation](project-69.md#s05) |
| 03　[标签与同义词 · Tags and synonyms](unit-19.md#k69-06) | [受控词表 · Controlled vocabulary](atlas-14.md#k10-12) <br>[术语一致性 · Terminology consistency](atlas-16.md#k25-09) <br>[卡片分类 · Card sorting](atlas-17.md#k37-01) | [同义词表<br>synonym list](project-69.md#s06) |
| 04　[关联和索引 · Links and indexes](unit-19.md#k69-07) | [反向链接 · Backlink](atlas-26.md#kt69-01) <br>[倒排索引 · Inverted index](atlas-26.md#kt69-02) <br>[信息架构 · Information architecture](atlas-23.md#kx37-1a) <br>[关键词检索 · Keyword search](atlas-21.md#kx11-5b) | [孤立笔记清单<br>orphan notes](project-69.md#s07) |
| 05　[文本分段 · Passages](unit-19.md#k69-08) | [切块 · Chunking](atlas-14.md#k11-07) <br>[向量嵌入 · Embedding](atlas-26.md#kt65-02) <br>[嵌入向量 · Embedding vector](atlas-17.md#k39-06) | [跨段问题样本<br>cross-passage query](project-69.md#s08) |
| 06　[混合搜索 · Hybrid search](unit-19.md#k69-09) | [混合检索 · Hybrid search](atlas-26.md#kt69-03) <br>[语义检索 · Semantic search](atlas-21.md#kx11-5a) <br>[重排序 · Re-ranking](atlas-21.md#kx11-6a) <br>[召回 · Retrieval](atlas-21.md#kx11-6b) | [两种检索前五条<br>ranked lists](project-69.md#s09) |
| 07　[检索测试 · Retrieval tests](unit-19.md#k69-12) | [评测集 · Evaluation set](atlas-26.md#kt65-05) <br>[基线模型 · Baseline model](atlas-17.md#k39-01) <br>[召回率 · Recall](atlas-17.md#k39-08) <br>[混淆矩阵 · Confusion matrix](atlas-17.md#k39-10) | [手标相关段落集<br>relevance labels](project-69.md#s12) |
| 08　[冲突与去重 · Conflicts and duplicates](unit-19.md#k69-13) | [差异清单 · Delta list](atlas-14.md#k10-03) <br>[内容哈希 · Content hash](atlas-14.md#k10-09) <br>[冲突解决 · Conflict resolution](atlas-25.md#kt62-06) | [同名版本对照<br>version comparison](project-69.md#s13) |
| 09　[失效与更正 · Stale knowledge](unit-19.md#k69-16) | [知识过期 · Knowledge staleness](atlas-26.md#kt69-05) <br>[动态监测 · Ongoing monitoring](atlas-14.md#k09-10) <br>[更正留痕 · Correction log](atlas-14.md#k09-13) <br>[时效标记 · Expiry marker](atlas-14.md#k10-13) | [失效引用清单<br>stale citations](project-69.md#s16) |
| 10　[训练数据整理与标注 · Training data and annotation](unit-12.md#k39-02) | [标注一致性 · Label consistency](atlas-17.md#k39-02) | [争议样本与标注准则<br>disputed example and rule](studio-39.md#t39-02) |
| 11　[文本分类、检索与摘要 · Text classification, retrieval and summarization](unit-13.md#k39-06) | [嵌入向量 · Embedding vector](atlas-17.md#k39-06) | [同词不同上下文的近邻<br>neighbours by word context](studio-39.md#t39-06) |
| 12　[推荐与排序系统 · Recommendations and ranking](unit-13.md#k39-08) | [召回率 · Recall](atlas-17.md#k39-08) | [少数类漏判的数量<br>minority false negatives](studio-39.md#t39-08) |
| 13　[评估指标与错误分析 · Metrics and error analysis](unit-13.md#k39-10) | [混淆矩阵 · Confusion matrix](atlas-17.md#k39-10) | [每类真实数与预测数<br>true and predicted counts by class](studio-39.md#t39-10) |
| 14　[资料入库 · Source ingestion](unit-19.md#k65-05) | [版面分析 · Layout analysis](atlas-14.md#k10-01) <br>[文本锚点 · Text anchor](atlas-14.md#k10-02) <br>[敏感字段遮蔽 · Sensitive field masking](atlas-14.md#k10-08) <br>[时效标记 · Expiry marker](atlas-14.md#k10-13) <br>[切块 · Chunking](atlas-14.md#k11-07) | [带版本的段落集<br>versioned passages](project-65.md#s05) |
| 15　[文本表示 · Representations](unit-19.md#k65-06) | [向量嵌入 · Embedding](atlas-26.md#kt65-02) <br>[嵌入向量 · Embedding vector](atlas-17.md#k39-06) <br>[语义相似度 · Semantic similarity](atlas-21.md#kx10-3a) <br>[编辑距离 · Edit distance](atlas-21.md#kx10-3b) | [相近问法样本<br>paraphrase set](project-65.md#s06) |
| 16　[检索和重排 · Retrieval and ranking](unit-19.md#k65-07) | [检索增强生成 · Retrieval-augmented generation (RAG)](atlas-14.md#k11-06) <br>[语义检索 · Semantic search](atlas-21.md#kx11-5a) <br>[关键词检索 · Keyword search](atlas-21.md#kx11-5b) <br>[重排序 · Re-ranking](atlas-21.md#kx11-6a) <br>[召回 · Retrieval](atlas-21.md#kx11-6b) <br>[倒排索引 · Inverted index](atlas-26.md#kt69-02) <br>[混合检索 · Hybrid search](atlas-26.md#kt69-03) | [前五段检索记录<br>top five hits](project-65.md#s07) |
| 17　[来源与拒答 · Attribution and abstention](unit-19.md#k65-08) | [依据性 · Groundedness](atlas-26.md#kt65-03) <br>[拒答条件 · Abstention rule](atlas-26.md#kt65-04) <br>[依据材料作答 · Grounding](atlas-13.md#k08-04) <br>[幻觉检测 · Hallucination detection](atlas-13.md#k08-14) <br>[答案溯源 · Answer sourcing](atlas-14.md#k10-11) | [应答与拒答对照<br>answer and abstention pair](project-65.md#s08) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f02)　·　[加州大学伯克利分校 Data 8 · 配套开放教材 · UC Berkeley Data 8 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)　·　[斯坦福大学 CS276 · Stanford CS276](https://web.stanford.edu/class/cs276/index.html)

**延伸阅读 · Companion studies**　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　·　[P69 The Bottleneck Is Retrieval, Not Reading: Diagnosing Evidence-Based Generation with RAG for Long Context Question Answering](PROJECT-RESEARCH.md#p69)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-02.md#l114)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-02.md#l116)

---

<a id="l116"></a>

## 116　语音转写与检索 · Speech transcription and search

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C581　长视频事件定位与检索 · Long-video event retrieval](prompts/cases-04.md#c581)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-04.md#c581)

> 按[时间码转写]找同一事件的多次出现，列起止、原句和无法确认的画面。
>
> Locate repeated events in [timed transcript]. Give spans, quotations and unverified visuals.

**交付 · Deliverable**　带时间码、说话人和可回听索引的档案 · Timed transcript with speaker and playback index

17 个技能分区 · units　/　21 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f02)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备去标识样例、预期结果、设备和成本约束，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — De-identified cases, expected outputs, hardware and cost limits.

2. **试作 · Prototype**　把“带时间码、说话人和可回听索引的档案”缩成能单独检查的一个样本，用“说话人分段”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Timed transcript with speaker and playback index). Annotate the first decision involving Speaker diarisation. Save the original.

3. **变式 · Stress test**　加入“两人同时回答一声好”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Two voices overlap on yes. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　单列重叠时间段，避免错归发言人。按同一方法完成其余部分，交付“带时间码、说话人和可回听索引的档案”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Mark overlaps separately to prevent false attribution. Apply the check across the full deliverable (Timed transcript with speaker and playback index). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 说话人分段 · Speaker diarisation

给时间段标记谁在发言

Label who spoke when

![说话人分段 · Speaker diarisation · 两人同时回答一声好 · Two voices overlap on yes → 单列重叠时间段，避免错归发言人 · Mark overlaps separately to prevent false attribution](figures/lab-116.png)

**初阶 · Start**

我是第一次做「语音转写与检索」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“说话人分段”（给时间段标记谁在发言），让我指出它在哪里起作用。说明离完成“带时间码、说话人和可回听索引的档案”还差哪一步。

I am new to Speech transcription and search. Ask who will use the result and what materials I have. Demonstrate Speaker diarisation (Label who spoke when) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Timed transcript with speaker and playback index.

**中阶 · Compare**

为「语音转写与检索」准备两版“带时间码、说话人和可回听索引的档案”。先列所需材料（去标识样例、预期结果、设备和成本约束），缺项留空。A 按正常条件试作，B 只引入“两人同时回答一声好”。对照“说话人分段”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Speech transcription and search. Target — Timed transcript with speaker and playback index. Gather the inputs (De-identified cases, expected outputs, hardware and cost limits) and mark gaps. Build a baseline, then vary only this condition — Two voices overlap on yes. Use Speaker diarisation to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「语音转写与检索」的交付评审，审查[我的样稿与原始记录]。验收对象为“带时间码、说话人和可回听索引的档案”。先独立判断，再处理“两人同时回答一声好”。用“说话人分段”复核这一方案——单列重叠时间段，避免错归发言人。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Speech transcription and search. Deliverable — Timed transcript with speaker and playback index. Record your judgment before testing this change — Two voices overlap on yes. Evaluate the following proposal using Speaker diarisation — Mark overlaps separately to prevent false attribution. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

两人同时回答一声好。单列重叠时间段，避免错归发言人。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。

Two voices overlap on yes. Mark overlaps separately to prevent false attribution. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs.

### 116　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[长 PDF 摘要与逐页定位 · Long PDF summaries with page references](unit-04.md#k10-02) | [文本锚点 · Text anchor](atlas-14.md#k10-02) | [页码和相邻词<br>page and neighbouring words](studio-10.md#t10-02) |
| 02　[音视频转录与发言人区分 · Transcription and speaker labels](unit-04.md#k10-06) | [说话人分离 · Speaker diarization](atlas-14.md#k10-06) | [重叠区间的未知发言者<br>unidentified speaker in overlap](studio-10.md#t10-06) |
| 03　[文档脱敏与共享版本 · Redacted sharing copies](unit-04.md#k10-08) | [敏感字段遮蔽 · Sensitive field masking](atlas-14.md#k10-08) | [页眉检查结果<br>header redaction check](studio-10.md#t10-08) |
| 04　[文件命名、归档与去重 · File naming, filing and deduplication](unit-04.md#k10-09) | [内容哈希 · Content hash](atlas-14.md#k10-09) | [同名文件的内容校验结果<br>content comparison for namesakes](studio-10.md#t10-09) |
| 05　[资料标签与检索目录 · Tags and finding aids](unit-04.md#k10-12) | [受控词表 · Controlled vocabulary](atlas-14.md#k10-12) | [同形词的两个概念编号<br>distinct concept identifiers](studio-10.md#t10-12) |
| 06　[播客栏目与单集策划 · Podcast and episode planning](unit-05.md#k14-01) | [选题卡 · Episode brief](atlas-14.md#k14-01) | [新听众缺少的背景<br>context newcomers lack](studio-14.md#t14-01) |
| 07　[播客访谈大纲 · Podcast interview guides](unit-05.md#k14-02) | [追问链 · Follow-up chain](atlas-14.md#k14-02) | [要求具体事例的追问<br>request for a concrete episode](studio-14.md#t14-02) |
| 08　[旁白、配音与停连标注 · Voice-over direction and pauses](unit-05.md#k14-03) | [停顿标记 · Pause mark](atlas-14.md#k14-03) | [两处停顿产生的语义差异<br>meaning across pauses](studio-14.md#t14-03) |
| 09　[有声书角色与章节统筹 · Audiobook direction and chapters](unit-05.md#k14-04) | [角色表 · Character sheet](atlas-14.md#k14-04) | [同音角色辨识线索<br>character disambiguation cue](studio-14.md#t14-04) |
| 10　[录音环境与麦克风摆位 · Recording setup and mic placement](unit-05.md#k14-05) | [指向性 · Polar pattern](atlas-14.md#k14-05) | [转头前后的可懂度记录<br>intelligibility across the turn](studio-14.md#t14-05) |
| 11　[人声降噪与杂音修整 · Speech cleanup](unit-05.md#k14-06) | [噪声门阈值 · Noise gate threshold](atlas-14.md#k14-06) | [语尾丢失的时间范围<br>lost ending interval](studio-14.md#t14-06) |
| 12　[对白剪辑与响度匹配 · Dialogue editing and loudness matching](unit-05.md#k14-07) | [响度差 · Loudness gap](atlas-14.md#k14-07) | [两位讲者的可比响度记录<br>matched loudness readings for both speakers](studio-14.md#t14-07) |
| 13　[节目章节与发布文案 · Show notes and chapters](unit-05.md#k14-15) | [章节点 · Chapter marker](atlas-14.md#k14-15) | [重剪后的章节起点<br>revised chapter start](studio-14.md#t14-15) |
| 14　[听力分级与精听 · Graded listening](unit-08.md#k25-03) | [逐句转写 · Verbatim transcript](atlas-16.md#k25-03) | [无法拆分的重叠时段<br>unresolved overlap span](studio-25.md#t25-03) |
| 15　[商务与旅行口语 · Business and travel conversations](unit-08.md#k25-09) | [术语一致性 · Terminology consistency](atlas-16.md#k25-09) | [两种译法所处语境<br>context of competing translations](studio-25.md#t25-09) |
| 16　[多语种术语表与译文审校 · Multilingual glossaries and QA](unit-08.md#k25-11) | [断句 · Segmentation](atlas-16.md#k25-11) | [被拆开的完整词组<br>intact phrase spanning the break](studio-25.md#t25-11) |
| 17　[混合搜索 · Hybrid search](unit-19.md#k69-09) | [混合检索 · Hybrid search](atlas-26.md#kt69-03) <br>[语义检索 · Semantic search](atlas-21.md#kx11-5a) <br>[重排序 · Re-ranking](atlas-21.md#kx11-6a) <br>[召回 · Retrieval](atlas-21.md#kx11-6b) | [两种检索前五条<br>ranked lists](project-69.md#s09) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f02)　·　[哥伦比亚大学新闻学院 · 多媒体报道课程 · Columbia Journalism School · Multimedia journalism](https://journalism.columbia.edu/multimedia-journalism)　·　[加州大学伯克利分校 Data 8 · 配套开放教材 · UC Berkeley Data 8 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)

**延伸阅读 · Companion studies**　[R02 地方新闻编辑室 · Local reporting](STUDIO-RESEARCH.md#r02)　·　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-02.md#l115)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-02.md#l117)

---

<a id="l117"></a>

## 117　实时语音助手 · Real-time voice assistant

**[加练 M172　语音助手被打断后接着说 · Resume after interruption · Practice](fieldbook/practice-29.md#m172)**

> 根据[对话时间线]标用户插话处、系统已经播出的词和取消的动作，写恢复时的一句最短确认。

> Use [turn timeline] to mark interruptions, spoken words and canceled actions. Draft the shortest confirmation to resume.

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C535　语音引导的无键盘提示词菜单 · Hands-free prompt menu](prompts/cases-01.md#c535)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-01.md#c535)

> 将[选项]改成每轮两个口头选择，允许说“上一步”，提交前逐项回读。
>
> Offer [options] two at a time by voice, support going back and read choices aloud before confirmation.

**交付 · Deliverable**　可打断、复述确认和转人工的样机 · Interruptible prototype with confirmation and handoff

18 个技能分区 · units　/　48 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f02)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备去标识样例、预期结果、设备和成本约束，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — De-identified cases, expected outputs, hardware and cost limits.

2. **试作 · Prototype**　把“可打断、复述确认和转人工的样机”缩成能单独检查的一个样本，用“插话打断”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Interruptible prototype with confirmation and handoff). Annotate the first decision involving Barge-in. Save the original.

3. **变式 · Stress test**　加入“用户说取消时助手仍播报确认”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — User cancels during confirmation. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　打断后重核状态，停声不代表操作已撤回。按同一方法完成其余部分，交付“可打断、复述确认和转人工的样机”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Verify state because silence does not confirm cancellation. Apply the check across the full deliverable (Interruptible prototype with confirmation and handoff). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 插话打断 · Barge-in

助手播放时允许用户接话

Allow interruption during playback

![插话打断 · Barge-in · 用户说取消时助手仍播报确认 · User cancels during confirmation → 打断后重核状态，停声不代表操作已撤回 · Verify state because silence does not confirm cancellation](figures/lab-117.png)

**初阶 · Start**

我是第一次做「实时语音助手」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“插话打断”（助手播放时允许用户接话），让我指出它在哪里起作用。说明离完成“可打断、复述确认和转人工的样机”还差哪一步。

I am new to Real-time voice assistant. Ask who will use the result and what materials I have. Demonstrate Barge-in (Allow interruption during playback) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Interruptible prototype with confirmation and handoff.

**中阶 · Compare**

为「实时语音助手」准备两版“可打断、复述确认和转人工的样机”。先列所需材料（去标识样例、预期结果、设备和成本约束），缺项留空。A 按正常条件试作，B 只引入“用户说取消时助手仍播报确认”。对照“插话打断”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Real-time voice assistant. Target — Interruptible prototype with confirmation and handoff. Gather the inputs (De-identified cases, expected outputs, hardware and cost limits) and mark gaps. Build a baseline, then vary only this condition — User cancels during confirmation. Use Barge-in to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「实时语音助手」的交付评审，审查[我的样稿与原始记录]。验收对象为“可打断、复述确认和转人工的样机”。先独立判断，再处理“用户说取消时助手仍播报确认”。用“插话打断”复核这一方案——打断后重核状态，停声不代表操作已撤回。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Real-time voice assistant. Deliverable — Interruptible prototype with confirmation and handoff. Record your judgment before testing this change — User cancels during confirmation. Evaluate the following proposal using Barge-in — Verify state because silence does not confirm cancellation. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

用户说取消时助手仍播报确认。打断后重核状态，停声不代表操作已撤回。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。

User cancels during confirmation. Verify state because silence does not confirm cancellation. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs.

### 117　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[旁白、配音与停连标注 · Voice-over direction and pauses](unit-05.md#k14-03) | [停顿标记 · Pause mark](atlas-14.md#k14-03) | [两处停顿产生的语义差异<br>meaning across pauses](studio-14.md#t14-03) |
| 02　[录音环境与麦克风摆位 · Recording setup and mic placement](unit-05.md#k14-05) | [指向性 · Polar pattern](atlas-14.md#k14-05) | [转头前后的可懂度记录<br>intelligibility across the turn](studio-14.md#t14-05) |
| 03　[人声降噪与杂音修整 · Speech cleanup](unit-05.md#k14-06) | [噪声门阈值 · Noise gate threshold](atlas-14.md#k14-06) | [语尾丢失的时间范围<br>lost ending interval](studio-14.md#t14-06) |
| 04　[对白剪辑与响度匹配 · Dialogue editing and loudness matching](unit-05.md#k14-07) | [响度差 · Loudness gap](atlas-14.md#k14-07) | [两位讲者的可比响度记录<br>matched loudness readings for both speakers](studio-14.md#t14-07) |
| 05　[客户上手与交付培训 · Customer onboarding](unit-11.md#k33-10) | [验收清单 · Acceptance checklist](atlas-17.md#k33-10) | [新验收人确认的交付范围<br>scope confirmed by new reviewer](studio-33.md#t33-10) |
| 06　[客服工单分流与回复 · Support ticket triage](unit-11.md#k33-11) | [工单优先级 · Ticket priority](atlas-17.md#k33-11) | [受阻业务与可替代路径<br>blocked work and fallback](studio-33.md#t33-11) |
| 07　[投诉安抚与升级处理 · Complaint resolution and escalation](unit-11.md#k33-12) | [升级路径 · Escalation path](atlas-17.md#k33-12) | [每次转交的责任人与回执<br>owner and receipt at each transfer](studio-33.md#t33-12) |
| 08　[客服知识库与质检 · Support knowledge and QA](unit-11.md#k33-13) | [首解率 · First-contact resolution](atlas-17.md#k33-13) | [重开工单后的首解率<br>resolution rate after reopening](studio-33.md#t33-13) |
| 09　[客户续费、流失与挽回 · Renewals and churn](unit-11.md#k33-14) | [流失预警 · Churn signal](atlas-17.md#k33-14) | [同期季节性停用记录<br>historical seasonal pauses](studio-33.md#t33-14) |
| 10　[任务边界和转人工 · Scope and escalation](unit-19.md#k65-01) | [工作流 · Workflow](atlas-21.md#kx11-1a) <br>[智能体 · Agent](atlas-21.md#kx11-1b) <br>[角色提示 · Role prompt](atlas-14.md#k11-04) <br>[任务规格化 · Task specification](atlas-13.md#k08-02) <br>[升级路径 · Escalation path](atlas-17.md#k33-12) | [允许与禁止动作清单<br>allowed and excluded actions](project-65.md#s01) |
| 11　[调用协议 · Tool interfaces](unit-19.md#k65-09) | [工具契约 · Tool contract](atlas-26.md#kt65-01) <br>[连接器 · Connector](atlas-14.md#k11-01) <br>[工具选择 · Tool selection](atlas-21.md#kx11-4a) <br>[工具调用 · Tool invocation](atlas-21.md#kx11-4b) <br>[参数校验 · Parameter validation](atlas-14.md#k11-05) <br>[契约测试 · Contract test](atlas-13.md#k06-14) | [只读调用样例<br>read-only request](project-65.md#s09) |
| 12　[状态与短期记忆 · State and working memory](unit-19.md#k65-10) | [检查点 · Checkpoint](atlas-14.md#k11-08) <br>[上下文交接 · Context handoff](atlas-13.md#k08-12) <br>[内存状态 · In-memory state](atlas-07.md#ko16-25) <br>[状态机 · State machine](atlas-07.md#ko16-64) | [跨轮状态表<br>turn history](project-65.md#s10) |
| 13　[多步任务规划 · Planning](unit-19.md#k65-11) | [检查点 · Checkpoint](atlas-13.md#k08-07) <br>[优先级排序 · Priority ordering](atlas-13.md#k08-08) <br>[触发器 · Trigger](atlas-14.md#k11-02) <br>[队列 · Queue](atlas-14.md#k11-03) <br>[断点续跑 · Resume from checkpoint](atlas-21.md#kx11-8a) <br>[从头重跑 · Rerun from scratch](atlas-21.md#kx11-8b) | [每步停止条件<br>stop rules](project-65.md#s11) |
| 14　[人工确认 · Human approval](unit-19.md#k65-12) | [人工确认 · Human approval](atlas-14.md#k11-09) <br>[最小权限 · Least privilege](atlas-18.md#k40-10) <br>[二次确认 · Secondary verification](atlas-18.md#k40-13) <br>[人工复核队列 · Human review queue](atlas-26.md#kt87-01) | [待确认草稿<br>approval draft](project-65.md#s12) |
| 15　[超时、重试与幂等 · Timeouts and retries](unit-19.md#k65-14) | [超时 · Timeout](atlas-08.md#ko17-74) <br>[幂等性 · Idempotency](atlas-14.md#k11-11) <br>[幂等性 · Idempotency](atlas-13.md#k06-04) | [超时后调用次数<br>retry count](project-65.md#s14) |
| 16　[调用轨迹与故障归因 · Traces and diagnosis](unit-19.md#k65-17) | [调用轨迹 · Execution trace](atlas-26.md#kt65-06) <br>[失效归因 · Failure attribution](atlas-13.md#k08-11) <br>[结构化日志 · Structured logging](atlas-08.md#ko17-62) <br>[根因分析 · Root cause analysis](atlas-08.md#ko17-75) | [失败步骤标记<br>failure annotation](project-65.md#s17) |
| 17　[成本与延迟 · Cost and latency](unit-19.md#k65-18) | [令牌预算 · Token budget](atlas-26.md#kt65-07) <br>[令牌用量 · Token usage](atlas-14.md#k11-13) <br>[推理延迟 · Inference latency](atlas-17.md#k39-13) | [逐题成本与耗时<br>per-query cost and time](project-65.md#s18) |
| 18　[界面反馈 · Response UI](unit-19.md#k65-19) | [空状态 · Empty state](atlas-17.md#k37-08) <br>[微文案 · Microcopy](atlas-23.md#kx37-8a) <br>[短句改写 · Short sentence rewrite](atlas-20.md#k56-09) <br>[动态播报区 · ARIA live region](atlas-07.md#ko16-40) | [无答案状态文案<br>no-answer copy](project-65.md#s19) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f02)　·　[加州大学伯克利分校 · 大语言模型智能体课程 / UC Berkeley · LLM agents course](https://rdi.berkeley.edu/llm-agents/f24)　·　[麻省理工斯隆管理学院 · 管理沟通作业 · MIT Sloan · Managerial communication assignments](https://ocw.mit.edu/courses/15-280-communication-for-managers-fall-2016/pages/assignments/)

**延伸阅读 · Companion studies**　[P65 Towards a Science of AI Agent Reliability](PROJECT-RESEARCH.md#p65)　·　[R03 语气与行动 · Tone and action](STUDIO-RESEARCH.md#r03)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-02.md#l116)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-02.md#l118)

---

<a id="l118"></a>

## 118　端侧智能应用 · On-device AI

**交付 · Deliverable**　离线识别样机与延迟耗电记录 · Offline inference demo and device measurements

18 个技能分区 · units　/　53 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f02)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备去标识样例、预期结果、设备和成本约束，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — De-identified cases, expected outputs, hardware and cost limits.

2. **试作 · Prototype**　把“离线识别样机与延迟耗电记录”缩成能单独检查的一个样本，用“端侧延迟”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Offline inference demo and device measurements). Annotate the first decision involving On-device latency. Save the original.

3. **变式 · Stress test**　加入“首张慢后九张快”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — First image slow then nine fast. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　冷启动与连续运行分报，均值掩盖等待。按同一方法完成其余部分，交付“离线识别样机与延迟耗电记录”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Separate cold and warm runs to expose initial delay. Apply the check across the full deliverable (Offline inference demo and device measurements). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 端侧延迟 · On-device latency

设备从输入到可见结果的耗时

Device input to visible result time

![端侧延迟 · On-device latency · 首张慢后九张快 · First image slow then nine fast → 冷启动与连续运行分报，均值掩盖等待 · Separate cold and warm runs to expose initial delay](figures/lab-118.png)

**初阶 · Start**

我是第一次做「端侧智能应用」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“端侧延迟”（设备从输入到可见结果的耗时），让我指出它在哪里起作用。说明离完成“离线识别样机与延迟耗电记录”还差哪一步。

I am new to On-device AI. Ask who will use the result and what materials I have. Demonstrate On-device latency (Device input to visible result time) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Offline inference demo and device measurements.

**中阶 · Compare**

为「端侧智能应用」准备两版“离线识别样机与延迟耗电记录”。先列所需材料（去标识样例、预期结果、设备和成本约束），缺项留空。A 按正常条件试作，B 只引入“首张慢后九张快”。对照“端侧延迟”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for On-device AI. Target — Offline inference demo and device measurements. Gather the inputs (De-identified cases, expected outputs, hardware and cost limits) and mark gaps. Build a baseline, then vary only this condition — First image slow then nine fast. Use On-device latency to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「端侧智能应用」的交付评审，审查[我的样稿与原始记录]。验收对象为“离线识别样机与延迟耗电记录”。先独立判断，再处理“首张慢后九张快”。用“端侧延迟”复核这一方案——冷启动与连续运行分报，均值掩盖等待。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for On-device AI. Deliverable — Offline inference demo and device measurements. Record your judgment before testing this change — First image slow then nine fast. Evaluate the following proposal using On-device latency — Separate cold and warm runs to expose initial delay. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

首张慢后九张快。冷启动与连续运行分报，均值掩盖等待。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。

First image slow then nine fast. Separate cold and warm runs to expose initial delay. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs.

### 118　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[问题定义与基线模型 · Problem framing and baselines](unit-12.md#k39-01) | [基线模型 · Baseline model](atlas-17.md#k39-01) | [多数类基线的逐类召回<br>recall by class at baseline](studio-39.md#t39-01) |
| 02　[训练集划分与交叉验证 · Splits and cross-validation](unit-12.md#k39-04) | [分层抽样 · Stratified sampling](atlas-17.md#k39-04) | [稀有类无法分层的记录<br>rare class split limitation](studio-39.md#t39-04) |
| 03　[图像识别与目标检测 · Image classification and detection](unit-13.md#k39-07) | [边界框 · Bounding box](atlas-17.md#k39-07) | [可见部分与标框边界<br>visible extent and box](studio-39.md#t39-07) |
| 04　[模型微调与实验对比 · Fine-tuning experiments](unit-13.md#k39-09) | [学习率 · Learning rate](atlas-17.md#k39-09) | [同一训练轮次的损失值<br>loss at matched steps](studio-39.md#t39-09) |
| 05　[评估指标与错误分析 · Metrics and error analysis](unit-13.md#k39-10) | [混淆矩阵 · Confusion matrix](atlas-17.md#k39-10) | [每类真实数与预测数<br>true and predicted counts by class](studio-39.md#t39-10) |
| 06　[模型解释与偏差评估 · Explainability and bias reviews](unit-13.md#k39-11) | [SHAP值 · SHAP value](atlas-17.md#k39-11) | [相关特征的归因变化<br>attribution shift across correlated features](studio-39.md#t39-11) |
| 07　[模型部署、漂移与监测 · Deployment and drift monitoring](unit-13.md#k39-12) | [概念漂移 · Concept drift](atlas-17.md#k39-12) | [跨季节的分组误差<br>error by season](studio-39.md#t39-12) |
| 08　[推理速度与资源预算 · Inference performance and costs](unit-13.md#k39-13) | [推理延迟 · Inference latency](atlas-17.md#k39-13) | [两档并发的尾部延迟<br>tail latency at both loads](studio-39.md#t39-13) |
| 09　[原生与跨平台 · Native and cross-platform](unit-19.md#k62-02) | [原生应用 · Native app](atlas-25.md#kt62-01) <br>[跨平台框架 · Cross-platform framework](atlas-25.md#kt62-02) <br>[技术选型 · Technology selection](atlas-17.md#k40-01) | [设备覆盖表<br>device coverage](project-62.md#s02) |
| 10　[开发环境与依赖 · Build environment](unit-19.md#k62-08) | [运行时依赖 · Runtime dependency](atlas-13.md#k06-06) <br>[依赖锁定 · Dependency lock](atlas-18.md#k40-11) <br>[运行环境 · Runtime environment](atlas-07.md#ko17-1) <br>[模块未找到 · ModuleNotFoundError](atlas-08.md#ko17-51) | [可复现构建记录<br>build record](project-62.md#s08) |
| 11　[设备能力与许可 · Device features and consent](unit-19.md#k62-12) | [最小权限原则 · Least privilege](atlas-13.md#k06-07) <br>[数据最小化 · Data minimization](atlas-18.md#k40-12) <br>[降级方案 · Graceful degradation](atlas-07.md#ko16-16) <br>[替代文字 · Alt text](atlas-20.md#k56-01) | [拒绝相机后的界面<br>denial fallback](project-62.md#s12) |
| 12　[数据持久化 · Persistence](unit-19.md#k62-13) | [离线优先 · Offline first](atlas-25.md#kt62-05) <br>[本地持久化 · Local persistence](atlas-07.md#ko16-15) <br>[原子写入 · Atomic write](atlas-13.md#k06-10) <br>[向后兼容 · Backward compatibility](atlas-13.md#k06-17) | [断网重开记录<br>offline reopen trace](project-62.md#s13) |
| 13　[电量与性能 · Battery and performance](unit-19.md#k62-17) | [时间复杂度 · Time complexity](atlas-13.md#k06-02) <br>[节流 · Throttle](atlas-21.md#kx06-3b) <br>[空间复杂度 · Space complexity](atlas-07.md#ko16-72) <br>[资源释放 · Resource cleanup](atlas-07.md#ko17-32) | [待机资源记录<br>idle resource log](project-62.md#s17) |
| 14　[单元与用户测试 · Automated and user tests](unit-19.md#k62-18) | [测试用例 · Test case](atlas-07.md#ko16-27) <br>[单元测试 · Unit test](atlas-07.md#ko16-66) <br>[集成测试 · Integration test](atlas-07.md#ko16-67) <br>[端到端测试 · End-to-end test](atlas-07.md#ko16-68) <br>[测试替身 · Test double](atlas-07.md#ko16-69) <br>[任务完成率 · Task success rate](atlas-17.md#k37-13) | [重复保存测试用例<br>duplicate-save test](project-62.md#s18) |
| 15　[故障定位 · Crash triage](unit-19.md#k62-19) | [崩溃报告 · Crash report](atlas-25.md#kt62-09) <br>[实际行为 · Actual behavior](atlas-07.md#ko17-4) <br>[调用栈 · Call stack](atlas-07.md#ko17-5) <br>[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6) <br>[回归测试 · Regression testing](atlas-07.md#ko17-9) <br>[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10) <br>[堆栈回溯 · Traceback](atlas-07.md#ko17-12) <br>[结构化日志 · Structured logging](atlas-08.md#ko17-62) <br>[偶发失败 · Flaky test](atlas-08.md#ko17-68) | [崩溃复现脚本<br>crash reproduction](project-62.md#s19) |
| 16　[测试包与上架准备 · Beta and submission](unit-19.md#k62-20) | [应用签名 · App signing](atlas-25.md#kt62-08) <br>[语义化版本 · Semantic versioning](atlas-13.md#k06-13) <br>[变更日志 · Changelog](atlas-13.md#k05-14) <br>[验收标准 · Acceptance criteria](atlas-15.md#k21-12) | [测试版说明<br>beta notes](project-62.md#s20) |
| 17　[升级、迁移与支持 · Upgrades and support](unit-19.md#k62-21) | [数据迁移 · Schema migration](atlas-25.md#kt61-24) <br>[迁移窗口 · Migration window](atlas-13.md#k05-17) <br>[向后兼容 · Backward compatibility](atlas-13.md#k06-17) <br>[回滚 · Rollback](atlas-07.md#ko17-27) <br>[工单优先级 · Ticket priority](atlas-17.md#k33-11) <br>[升级路径 · Escalation path](atlas-17.md#k33-12) | [跨版本数据核对<br>upgrade reconciliation](project-62.md#s21) |
| 18　[嵌入式软件与传感器 · Embedded software and sensors](unit-13.md#k41-10) | [采样率 · Sample rate](atlas-18.md#k41-10) | [相同时间内记录的样本数<br>sample counts over equal time](studio-41.md#t41-10) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f02)　·　[加州大学伯克利分校 Data 8 · 配套开放教材 · UC Berkeley Data 8 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)　·　[麻省理工学院 · 工程设计与快速原型作业 · MIT · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)

**延伸阅读 · Companion studies**　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　·　[R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-02.md#l117)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-02.md#l119)

---

<a id="l119"></a>

## 119　AI 使用治理与透明披露 · AI governance and disclosure

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C584　生成内容来源与编辑记录 · AI content provenance](prompts/cases-04.md#c584)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-04.md#c584)

> 依据[素材与编辑历史]写来源说明，区分原始、生成、人工修改和未知部分。
>
> Use [edit history] to separate original, generated, human-edited and unknown elements.

**交付 · Deliverable**　用途清单、评审表与公开说明 · Use register, review form and public disclosure

18 个技能分区 · units　/　19 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f02)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备去标识样例、预期结果、设备和成本约束，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — De-identified cases, expected outputs, hardware and cost limits.

2. **试作 · Prototype**　把“用途清单、评审表与公开说明”缩成能单独检查的一个样本，用“模型卡”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Use register, review form and public disclosure). Annotate the first decision involving Model card. Save the original.

3. **变式 · Stress test**　加入“只测英文却要发布中文入口”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Chinese launch after English-only tests. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　把未验证语言标明，避免越界承诺。按同一方法完成其余部分，交付“用途清单、评审表与公开说明”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Disclose untested languages to avoid unsupported claims. Apply the check across the full deliverable (Use register, review form and public disclosure). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 模型卡 · Model card

记录模型用途与局限的说明

Record of model uses and limits

![模型卡 · Model card · 只测英文却要发布中文入口 · Chinese launch after English-only tests → 把未验证语言标明，避免越界承诺 · Disclose untested languages to avoid unsupported claims](figures/lab-119.png)

**初阶 · Start**

我是第一次做「AI 使用治理与透明披露」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“模型卡”（记录模型用途与局限的说明），让我指出它在哪里起作用。说明离完成“用途清单、评审表与公开说明”还差哪一步。

I am new to AI governance and disclosure. Ask who will use the result and what materials I have. Demonstrate Model card (Record of model uses and limits) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Use register, review form and public disclosure.

**中阶 · Compare**

为「AI 使用治理与透明披露」准备两版“用途清单、评审表与公开说明”。先列所需材料（去标识样例、预期结果、设备和成本约束），缺项留空。A 按正常条件试作，B 只引入“只测英文却要发布中文入口”。对照“模型卡”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for AI governance and disclosure. Target — Use register, review form and public disclosure. Gather the inputs (De-identified cases, expected outputs, hardware and cost limits) and mark gaps. Build a baseline, then vary only this condition — Chinese launch after English-only tests. Use Model card to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「AI 使用治理与透明披露」的交付评审，审查[我的样稿与原始记录]。验收对象为“用途清单、评审表与公开说明”。先独立判断，再处理“只测英文却要发布中文入口”。用“模型卡”复核这一方案——把未验证语言标明，避免越界承诺。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for AI governance and disclosure. Deliverable — Use register, review form and public disclosure. Record your judgment before testing this change — Chinese launch after English-only tests. Evaluate the following proposal using Model card — Disclose untested languages to avoid unsupported claims. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

只测英文却要发布中文入口。把未验证语言标明，避免越界承诺。封存一组未参与调试的例子，分别列失败类型。只用调试集验收会低估新输入的风险。

Chinese launch after English-only tests. Disclose untested languages to avoid unsupported claims. Reserve unseen cases and label failure types. Reusing tuning examples understates risk on new inputs.

### 119　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[按任务选择模型与工具 · Matching tools to tasks](unit-03.md#k08-03) | [模型匹配 · Model fit](atlas-13.md#k08-03) | [相同样本的质量和成本<br>matched quality and cost](studio-08.md#t08-03) |
| 02　[准备背景与参考材料 · Context and reference packs](unit-03.md#k08-04) | [依据材料作答 · Grounding](atlas-13.md#k08-04) | [无法从材料推出的主张<br>unsupported claim](studio-08.md#t08-04) |
| 03　[指定受众与角色边界 · Audience and role boundaries](unit-03.md#k08-05) | [角色限定 · Role scoping](atlas-13.md#k08-05) | [去掉角色后缺失的要求<br>lost role requirement](studio-08.md#t08-05) |
| 04　[用示例和反例描述标准 · Examples and counterexamples](unit-03.md#k08-06) | [对照示例 · Contrastive examples](atlas-13.md#k08-06) | [正反例的最小差别<br>minimal contrast](studio-08.md#t08-06) |
| 05　[对比两版结果与修改 · Comparing and revising outputs](unit-03.md#k08-10) | [差异比对 · Diff comparison](atlas-13.md#k08-10) | [限定词影响的那一行<br>line affected by qualifier](studio-08.md#t08-10) |
| 06　[分析提示词失效原因 · Diagnosing failed prompts](unit-03.md#k08-11) | [失效归因 · Failure attribution](atlas-13.md#k08-11) | [新旧样例的共同失败点<br>shared failure across examples](studio-08.md#t08-11) |
| 07　[多轮对话与上下文交接 · Conversation handoffs](unit-03.md#k08-12) | [上下文交接 · Context handoff](atlas-13.md#k08-12) | [接手人缺的必要上下文<br>context missing at handover](studio-08.md#t08-12) |
| 08　[提示词模板与版本管理 · Prompt templates and versioning](unit-03.md#k08-13) | [版本控制 · Version control](atlas-13.md#k08-13) | [旧版提示对应输出<br>prior version output](studio-08.md#t08-13) |
| 09　[识别不确定回答与编造 · Detecting unsupported answers](unit-03.md#k08-14) | [幻觉检测 · Hallucination detection](atlas-13.md#k08-14) | [出处与主张逐句对照<br>claim-to-source alignment](studio-08.md#t08-14) |
| 10　[隐私脱敏与上传前检查 · Redaction before upload](unit-03.md#k08-15) | [脱敏审查 · Redaction review](atlas-13.md#k08-15) | [可联合识别的剩余字段<br>remaining identifying combination](studio-08.md#t08-15) |
| 11　[人工复核与授权边界 · Human review and approvals](unit-04.md#k11-09) | [人工确认 · Human approval](atlas-14.md#k11-09) | [确认前待办项<br>pending action awaiting consent](studio-11.md#t11-09) |
| 12　[模型效果评测与回归 · Model evaluations and regression](unit-04.md#k11-12) | [回归测试 · Regression test](atlas-14.md#k11-12) | [修复前后同组测试记录<br>matched regression results](studio-11.md#t11-12) |
| 13　[不可信输入与权限隔离 · Untrusted content and permission boundaries](unit-04.md#k11-14) | [沙箱 · Sandbox](atlas-14.md#k11-14) | [模拟与真实操作的边界<br>simulation boundary](studio-11.md#t11-14) |
| 14　[著作权、商标与许可清单 · Copyright, trademark and licenses](unit-17.md#k54-07) | [权利清单 · Rights register](atlas-19.md#k54-07) | [各版本的权利来源与日期<br>source and date of each version](studio-54.md#t54-07) |
| 15　[素材使用与肖像授权记录 · Media and image releases](unit-17.md#k54-08) | [肖像授权书 · Model release](atlas-19.md#k54-08) | [拟用渠道与授权原文的差异<br>channel versus permission wording](studio-54.md#t54-08) |
| 16　[隐私告知与数据流程梳理 · Privacy notices and data maps](unit-17.md#k54-09) | [数据流图 · Data flow diagram](atlas-19.md#k54-09) | [新增接收方与涉及字段<br>new recipient and affected fields](studio-54.md#t54-09) |
| 17　[政策法规原文检索与版本对照 · Regulatory source comparison](unit-17.md#k54-10) | [施行日期 · Effective date](atlas-19.md#k54-10) | [公布、施行与过渡条文出处<br>publication, commencement and transition sources](studio-54.md#t54-10) |
| 18　[企业合规培训与内部清单 · Compliance training](unit-17.md#k54-11) | [培训记录 · Training record](atlas-19.md#k54-11) | [培训完成时间的待核记录<br>open question about completion date](studio-54.md#t54-11) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f02)　·　[哈佛大学职业与终身学习 · 大语言模型与提示课 · Harvard Professional & Lifelong Learning · LLM and prompting course](https://pll.harvard.edu/course/large-language-models-and-prompt-engineering-ai-fundamentals)　·　[麻省理工学院 MITx · 网络信息判断课程 · MITx · Civic online reasoning course](https://openlearninglibrary.mit.edu/courses/course-v1%3AMITx%2B0.504x%2B3T2020/about)

**延伸阅读 · Companion studies**　[R08 提问能力与成绩 · Prompting versus attainment](STUDIO-RESEARCH.md#r08)　·　[R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-02.md#l118)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-03.md#l120)

---
