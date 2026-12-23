[菜单首页 · Home](../README.md)　/　[工作手册 · Workbook](README.md)　/　[原有 21 个场景 · Original 21 tasks](CLASSICS.md)

<a id="top"></a>

# 研究方法与高阶练习 · Research methods in practice

[60 个分区案例 · 60 cases](#cases)　/　[39 篇文献 · 39 sources](#papers)　/　[手部检查 · Inspecting hands](CLASSICS.md#task-01)

**先选一个会改变判断的问题。** 比如“一张图里有六个人”和“六个人的眼睛都看得清”需要两次检查。把条件写进提示词，给出反例，事先想好哪种证据会让自己改口。

**Start with a question that can change a decision.** Counting six people and verifying six visible pairs of eyes are separate checks. Put the conditions into the prompt, supply a near miss and decide what evidence would change your answer.

### 做一次可以复查的试验 · Run a check someone else can repeat

```text
用我的材料 [原文、图像或数据] 回答 [任务]。先列必须满足的条件和判断依据。
保留一个原始例子，再构造一个只改一处的反例。先写两个例子的预期差异，再查实际结果。
逐项给出证据位置、通过或未通过、暂时无法判断的原因。明确哪些结果只是预测。
若没有运行或观察条件，请留下空白记录表。最后给出最小修订，说明还要复查哪项原先正确的内容。
```

```text
Use my [source, image or data] for [task]. List requirements and acceptance criteria.
Keep the original and make a near miss with one change. Predict the difference before checking the outcomes.
Give evidence locations, pass or fail decisions and reasons for uncertainty. Mark predictions explicitly.
If testing is unavailable, leave an empty log. Suggest a minimal edit and name an earlier success to recheck.
```

| 版本与输入 · Version and input | 唯一改动 · Change | 预期 · Expected | 实测与依据 · Observed and evidence | 结论与待查 · Decision and gaps |
| --- | --- | --- | --- | --- |
| A | 原版 / Original | | | |
| B | | | | |
| C | 修订复查 / Retest | | | |

**如何理解来源**　这是针对具体任务的选读，依据公开论文、作者页面和摘要整理。没有进行系统综述或复现全部实验。逐条注明论文研究对象及限制。提示词、推演、示意数据和跨领域用法由本菜单设计，论文没有逐一验证这些提示词。涉及医疗、法律、财务或工程的例子用于核对资料和练习读数，实际决策需要相应专业复核。

**How to read the evidence.** This selection draws on accessible papers, author pages and abstracts. It is neither a systematic review nor an experimental replication. The entries identify the scope and limits of each source. The prompts, hypothetical cases, numbers and cross-domain applications are teaching adaptations. The papers did not validate each prompt. Medical, legal, financial and engineering examples are for reviewing records or practicing interpretation. Real decisions need appropriate professional review.

<a id="cases"></a>

## 每个分区看一道题 · One worked example per chapter

打开后看“高阶”和“推演”。841 个任务各有检查步骤，其中 60 个配有完整的假设案例。另有 [21 个原始场景](CLASSICS.md) 的加练。

Open the advanced prompt and worked example. All 841 tasks include checks, with extended cases in 60. The [21 original scenarios](CLASSICS.md) have their own exercises.

| 分区 · Chapter | 术语与推演 · Worked example | 方法出处 · Method |
| --- | --- | --- |
| 01 · 画图与设计 / Art & design | [视觉编码](01.md#zh-01-06) · [Visual encoding](01.md#en-01-06) | [Heer & Bostock 2010](EVIDENCE.md#p-percept) |
| 02 · 写作与视频 / Writing & video | [信源交叉验证](02.md#zh-02-01) · [Source triangulation](02.md#en-02-01) | [Min et al. 2023](EVIDENCE.md#p-fact) · [Gao et al. 2023](EVIDENCE.md#p-alce) |
| 03 · 工作与沟通 / Work & communication | [行动项](03.md#zh-03-04) · [Action item](03.md#en-03-04) | [Starmer et al. 2014](EVIDENCE.md#p-pass) · [Gollwitzer & Brandstätter 1997](EVIDENCE.md#p-plan) |
| 04 · 学习与研究 / Learning & research | [证据矩阵](04.md#zh-04-09) · [Evidence matrix](04.md#en-04-09) | [Page et al. 2021](EVIDENCE.md#p-prisma) · [Gao et al. 2023](EVIDENCE.md#p-alce) |
| 05 · 生意与产品 / Business & product | [RICE评分](05.md#zh-05-11) · [RICE score](05.md#en-05-11) | [Saltelli & Annoni 2010](EVIDENCE.md#p-sense) |
| 06 · 编程与数据 / Programming & data | [关联基数](06.md#zh-06-09) · [Join cardinality](06.md#en-06-09) | [Ribeiro et al. 2020](EVIDENCE.md#p-test) |
| 07 · 日常与选择 / Everyday decisions | [最小行动](07.md#zh-07-02) · [Smallest step](07.md#en-07-02) | [Gollwitzer & Brandstätter 1997](EVIDENCE.md#p-plan) |
| 08 · AI 入门与提问 / Working with AI | [对照示例](08.md#zh-08-06) · [Contrastive examples](08.md#en-08-06) | [Lu et al. 2022](EVIDENCE.md#p-order) · [Sclar et al. 2024](EVIDENCE.md#p-fmt) · [Jiang et al. 2024](EVIDENCE.md#p-follow) |
| 09 · 搜索、调研与事实核查 / Search, research & verification | [语境还原](09.md#zh-09-07) · [Context restoration](09.md#en-09-07) | [Xu et al. 2025](EVIDENCE.md#p-cite) |
| 10 · 文档处理与知识管理 / Documents & knowledge | [说话人分离](10.md#zh-10-06) · [Speaker diarization](10.md#en-10-06) | [Koenecke et al. 2020](EVIDENCE.md#p-voice) |
| 11 · AI 智能体与工作流 / AI agents & workflows | [切块](11.md#zh-11-07) · [Chunking](11.md#en-11-07) | [Liu et al. 2024](EVIDENCE.md#p-middle) · [Buchmann et al. 2024](EVIDENCE.md#p-abstain) |
| 12 · 摄影实拍与修图 / Photography & retouching | [错位站位](12.md#zh-12-04) · [Staggered rows](12.md#en-12-04) | [Cho et al. 2024](EVIDENCE.md#p-dsg) · [Ghosh et al. 2023](EVIDENCE.md#p-gen) |
| 13 · AI 视频生成与影视后期 / AI video & post-production | [角色参考图](13.md#zh-13-04) · [Character reference sheet](13.md#en-13-04) | [Huang et al. 2024](EVIDENCE.md#p-film) · [Huang et al. 2023](EVIDENCE.md#p-t2) |
| 14 · 声音、播客与音乐 / Audio, podcasts & music | [噪声门阈值](14.md#zh-14-06) · [Noise gate threshold](14.md#en-14-06) | [Ribeiro et al. 2020](EVIDENCE.md#p-test) |
| 15 · 小说、剧本与文学创作 / Fiction, scripts & literature | [核心冲突](15.md#zh-15-01) · [Central conflict](15.md#en-15-01) | [Doshi & Hauser 2024](EVIDENCE.md#p-write) |
| 16 · 三维建模与动画 / 3D modeling & animation | [权重绘制](16.md#zh-16-09) · [Weight painting](16.md#en-16-09) | [Ribeiro et al. 2020](EVIDENCE.md#p-test) |
| 17 · 游戏与互动体验 / Games & interactive experiences | [可玩性测试](17.md#zh-17-03) · [Playtest](17.md#en-17-03) | [Amershi et al. 2019](EVIDENCE.md#p-ux) |
| 18 · 时尚、美妆与造型 / Fashion, beauty & styling | [围度](18.md#zh-18-05) · [Body measurement](18.md#en-18-05) | [Bland & Altman 1986](EVIDENCE.md#p-agree) |
| 19 · 表演、舞台与展览 / Performance, stage & exhibitions | [展签](19.md#zh-19-10) · [Label](19.md#en-19-10) | [Lundgard & Satyanarayan 2022](EVIDENCE.md#p-alt) · [Gao et al. 2023](EVIDENCE.md#p-alce) |
| 20 · 求职、升职与转行 / Jobs & careers | [绩效举证](20.md#zh-20-12) · [Performance evidence](20.md#en-20-12) | [Min et al. 2023](EVIDENCE.md#p-fact) · [Xu et al. 2025](EVIDENCE.md#p-cite) |
| 21 · 项目管理与协作 / Project management | [总浮动时间](21.md#zh-21-04) · [Total float](21.md#en-21-04) | [Saltelli & Annoni 2010](EVIDENCE.md#p-sense) |
| 22 · 招聘、人事与组织管理 / Hiring, HR & management | [评分锚点](22.md#zh-22-03) · [Rating anchor](22.md#en-22-03) | [Zheng et al. 2023](EVIDENCE.md#p-judge) |
| 23 · 个人效率与思考方法 / Productivity & thinking | [决策日志](23.md#zh-23-09) · [Decision journal](23.md#en-23-09) | [Kapoor & Narayanan 2023](EVIDENCE.md#p-leak) · [Saltelli & Annoni 2010](EVIDENCE.md#p-sense) |
| 24 · 自由职业与专业服务 / Freelancing & professional services | [修改额度](24.md#zh-24-07) · [Revision allowance](24.md#en-24-07) | [Xu et al. 2025](EVIDENCE.md#p-cite) · [Buchmann et al. 2024](EVIDENCE.md#p-abstain) |
| 25 · 外语学习与翻译 / Languages & translation | [间隔重复](25.md#zh-25-05) · [Spaced repetition](25.md#en-25-05) | [Roediger & Karpicke 2006](EVIDENCE.md#p-ret) · [Cepeda et al. 2008](EVIDENCE.md#p-space) |
| 26 · 教师备课与课程开发 / Teaching & curriculum | [替代文本](26.md#zh-26-10) · [Alt text](26.md#en-26-10) | [Lundgard & Satyanarayan 2022](EVIDENCE.md#p-alt) |
| 27 · 升学、留学与校园生活 / Admissions & student life | [证据链](27.md#zh-27-04) · [Evidence chain](27.md#en-27-04) | [Min et al. 2023](EVIDENCE.md#p-fact) |
| 28 · 数理、自然科学与科普 / Math & natural sciences | [参数滑块](28.md#zh-28-14) · [Parameter slider](28.md#en-28-14) | [Ribeiro et al. 2020](EVIDENCE.md#p-test) |
| 29 · 人文、社科与文化理解 / Humanities & social sciences | [孤证](29.md#zh-29-02) · [Single evidence](29.md#en-29-02) | [Gao et al. 2023](EVIDENCE.md#p-alce) · [Xu et al. 2025](EVIDENCE.md#p-cite) |
| 30 · 品牌、营销与广告 / Branding, marketing & advertising | [对照组](30.md#zh-30-14) · [Control group](30.md#en-30-14) | [Fabijan et al. 2019](EVIDENCE.md#p-srm) · [Ribeiro et al. 2020](EVIDENCE.md#p-test) |
| 31 · 自媒体、直播与社群 / Creators, livestreams & communities | [留存曲线](31.md#zh-31-13) · [Retention curve](31.md#en-31-13) | [Weissgerber et al. 2015](EVIDENCE.md#p-dots) · [Saltelli & Annoni 2010](EVIDENCE.md#p-sense) |
| 32 · 电商与跨境零售 / E-commerce & cross-border retail | [满减门槛](32.md#zh-32-07) · [Spend threshold](32.md#en-32-07) | [Ribeiro et al. 2020](EVIDENCE.md#p-test) |
| 33 · 销售、谈判与客户服务 / Sales, negotiation & service | [首解率](33.md#zh-33-13) · [First-contact resolution](33.md#en-33-13) | [Xu et al. 2025](EVIDENCE.md#p-cite) · [Buchmann et al. 2024](EVIDENCE.md#p-abstain) |
| 34 · 公关、新闻与公共传播 / PR, news & communications | [事实限定](34.md#zh-34-07) · [Factual limitation](34.md#en-34-07) | [Buchmann et al. 2024](EVIDENCE.md#p-abstain) · [Min et al. 2023](EVIDENCE.md#p-fact) |
| 35 · 活动、会展与线下门店 / Events, venues & local business | [客流计数](35.md#zh-35-11) · [Footfall count](35.md#en-35-11) | [Groves & Peytcheva 2008](EVIDENCE.md#p-survey) · [Weissgerber et al. 2015](EVIDENCE.md#p-dots) |
| 36 · 采购、仓储与供应链 / Procurement, warehousing & logistics | [安全库存](36.md#zh-36-05) · [Safety stock](36.md#en-36-05) | [Hyndman & Koehler 2006](EVIDENCE.md#p-forecast) |
| 37 · 网站、应用与交互设计 / Web, app & UX design | [字段级校验](37.md#zh-37-06) · [Field-level validation](37.md#en-37-06) | [Amershi et al. 2019](EVIDENCE.md#p-ux) |
| 38 · 数据科学与商业分析 / Data science & business intelligence | [样本量](38.md#zh-38-09) · [Sample size](38.md#en-38-09) | [Fabijan et al. 2019](EVIDENCE.md#p-srm) |
| 39 · 机器学习与模型开发 / Machine learning & model development | [数据泄漏](39.md#zh-39-03) · [Data leakage](39.md#en-39-03) | [Kapoor & Narayanan 2023](EVIDENCE.md#p-leak) |
| 40 · 云服务、运维与数字安全 / Infrastructure, operations & digital safety | [事后复盘](40.md#zh-40-07) · [Post-incident review](40.md#en-40-07) | [Min et al. 2023](EVIDENCE.md#p-fact) · [Starmer et al. 2014](EVIDENCE.md#p-pass) |
| 41 · 机械、电子与硬件开发 / Mechanical, electronic & hardware design | [配合间隙](41.md#zh-41-04) · [Fit clearance](41.md#en-41-04) | [Saltelli & Annoni 2010](EVIDENCE.md#p-sense) |
| 42 · 生产制造与质量管理 / Manufacturing & quality | [测量重复性](42.md#zh-42-07) · [Measurement repeatability](42.md#en-42-07) | [Bland & Altman 1986](EVIDENCE.md#p-agree) |
| 43 · 买房、租房与装修 / Housing & renovation | [小样](43.md#zh-43-10) · [Material sample](43.md#en-43-10) | [Ribeiro et al. 2020](EVIDENCE.md#p-test) |
| 44 · 家务、饮食与厨房 / Housekeeping, food & cooking | [水合率](44.md#zh-44-07) · [Hydration ratio](44.md#en-44-07) | [Ribeiro et al. 2020](EVIDENCE.md#p-test) |
| 45 · 育儿、亲子与家庭照护 / Parenting & caregiving | [交接班](45.md#zh-45-12) · [Shift handover](45.md#en-45-12) | [Starmer et al. 2014](EVIDENCE.md#p-pass) · [Buchmann et al. 2024](EVIDENCE.md#p-abstain) |
| 46 · 人际关系与情绪整理 / Relationships & reflection | [复述确认](46.md#zh-46-01) · [Paraphrasing](46.md#en-46-01) | [Collins 2022](EVIDENCE.md#p-listen) |
| 47 · 宠物、植物与园艺 / Pets, plants & gardening | [日照时长](47.md#zh-47-07) · [Sunlight hours](47.md#en-47-07) | [Buchmann et al. 2024](EVIDENCE.md#p-abstain) · [Weissgerber et al. 2015](EVIDENCE.md#p-dots) |
| 48 · 运动、户外与赛事 / Sports, outdoors & competition | [爬升累计](48.md#zh-48-04) · [Cumulative elevation gain](48.md#en-48-04) | [Ribeiro et al. 2020](EVIDENCE.md#p-test) |
| 49 · 手作、收藏与生活爱好 / Crafts, collecting & hobbies | [釉色试片](49.md#zh-49-06) · [Glaze test tile](49.md#en-49-06) | [Ribeiro et al. 2020](EVIDENCE.md#p-test) · [Huang et al. 2023](EVIDENCE.md#p-t2) |
| 50 · 汽车、交通与出行服务 / Vehicles & mobility | [换乘衔接](50.md#zh-50-08) · [Transfer connection](50.md#en-50-08) | [Saltelli & Annoni 2010](EVIDENCE.md#p-sense) |
| 51 · 健康信息与就医准备 / Health information & appointments | [证据等级](51.md#zh-51-07) · [Evidence level](51.md#en-51-07) | [Zipkin et al. 2014](EVIDENCE.md#p-risk) · [Xu et al. 2025](EVIDENCE.md#p-cite) |
| 52 · 家庭财务、投资与保险 / Personal finance, investing & insurance | [通胀假设](52.md#zh-52-13) · [Inflation assumption](52.md#en-52-13) | [Saltelli & Annoni 2010](EVIDENCE.md#p-sense) |
| 53 · 企业财务、会计与审计 / Accounting, finance & audit | [银行对账单](53.md#zh-53-03) · [Bank statement](53.md#en-53-03) | [Ribeiro et al. 2020](EVIDENCE.md#p-test) · [Buchmann et al. 2024](EVIDENCE.md#p-abstain) |
| 54 · 法律、合同与合规 / Law, contracts & compliance | [施行日期](54.md#zh-54-10) · [Effective date](54.md#en-54-10) | [Dahl et al. 2024](EVIDENCE.md#p-law) · [Xu et al. 2025](EVIDENCE.md#p-cite) |
| 55 · 政务、公益与社区服务 / Public services & nonprofits | [抽样框](55.md#zh-55-06) · [Sampling frame](55.md#en-55-06) | [Groves & Peytcheva 2008](EVIDENCE.md#p-survey) |
| 56 · 无障碍与包容性沟通 / Accessibility & inclusive communication | [图表转述](56.md#zh-56-02) · [Chart transcription](56.md#en-56-02) | [Lundgard & Satyanarayan 2022](EVIDENCE.md#p-alt) · [Heer & Bostock 2010](EVIDENCE.md#p-percept) |
| 57 · 建筑、土木与城市规划 / Architecture, civil engineering & urban planning | [净使用面积](57.md#zh-57-01) · [Net usable area](57.md#en-57-01) | [Xu et al. 2025](EVIDENCE.md#p-cite) · [Ribeiro et al. 2020](EVIDENCE.md#p-test) |
| 58 · 农业、林业与食品经营 / Agriculture, forestry & food operations | [缺测值](58.md#zh-58-05) · [Missing observation](58.md#en-58-05) | [Buchmann et al. 2024](EVIDENCE.md#p-abstain) · [Weissgerber et al. 2015](EVIDENCE.md#p-dots) |
| 59 · 能源、环保与可持续发展 / Energy, environment & sustainability | [样方](59.md#zh-59-10) · [Quadrat](59.md#en-59-10) | [MacKenzie et al. 2002](EVIDENCE.md#p-eco) |
| 60 · 现场服务、维修与设施管理 / Field service, repairs & facilities | [设施开放状态](60.md#zh-60-11) · [Facility status](60.md#en-60-11) | [Buchmann et al. 2024](EVIDENCE.md#p-abstain) · [Starmer et al. 2014](EVIDENCE.md#p-pass) |

<a id="papers"></a>

## 39 篇文献的结论与边界 · Findings and limits of 39 sources

[看图、拍摄与创作 · Images, video and creative work](#group-1) · [提问、核查与模型评估 · Prompt design, evidence and model evaluation](#group-2) · [学习、表达与复核 · Learning, communication and review](#group-3) · [图表、实验与数据 · Visualization, experiments and data](#group-4)

<a id="group-1"></a>

### 看图、拍摄与创作 · Images, video and creative work

<a id="p-gen"></a>

#### [GenEval](https://proceedings.neurips.cc/paper_files/paper/2023/hash/a3bf71c7c63f0c3bcb7ff67c67b1e7b1-Abstract-Datasets_and_Benchmarks.html)

Ghosh et al. · NeurIPS 2023

**研究内容**　对象级测试分别核对共现、数量、位置、颜色。整体印象好，单项关系仍会错。

**适用边界**　检测器识别不了的物体要人工复核。它不判断美感或手部解剖。

**Study**　Object-level tests separate co-occurrence, count, position and color. Overall appeal can hide a relation error.

**Limits**　Inspect detector misses manually. These tests do not measure beauty or hand anatomy.

**练习 · Try it**　[错位站位](12.md#zh-12-04) · [Staggered rows](12.md#en-12-04)　/　[AI 绘画 · AI illustration](CLASSICS.md#task-01)　·　[↑](#papers)

<a id="p-t2"></a>

#### [T2I-CompBench](https://proceedings.neurips.cc/paper_files/paper/2023/hash/f8ad010cdd9143dbb0e9308c093aff24-Abstract.html)

Huang et al. · NeurIPS 2023

**研究内容**　6,000 条图像描述涵盖属性绑定、对象关系与复杂组合。两个颜色都出现，仍可能配错物体。

**适用边界**　评测的是组合能力，未证明某种形容词顺序对所有工具最优。

**Study**　The 6,000 prompts probe attribute binding, object relations and complex compositions. Both colors can appear on the wrong objects.

**Limits**　The benchmark does not establish one best adjective order across tools.

**练习 · Try it**　[角色参考图](13.md#zh-13-04) · [Character reference sheet](13.md#en-13-04)　/　[釉色试片](49.md#zh-49-06) · [Glaze test tile](49.md#en-49-06)　/　[AI 绘画 · AI illustration](CLASSICS.md#task-01)　·　[↑](#papers)

<a id="p-dsg"></a>

#### [Davidsonian Scene Graph](https://arxiv.org/abs/2310.18235)

Cho et al. · ICLR 2024

**研究内容**　把一段描述拆成不重复的单一问题，并表示问题间的依赖。先有杯子，才谈杯子的花纹。

**适用边界**　本菜单用“不可判定”记录遮挡，属于教学改编，未复现论文的自动评分。

**Study**　The framework breaks descriptions into unique questions with dependencies. A cup must exist before its pattern can be assessed.

**Limits**　Our “unobservable” label for occlusion is a teaching adaptation, not the paper’s automated score.

**练习 · Try it**　[错位站位](12.md#zh-12-04) · [Staggered rows](12.md#en-12-04)　/　[AI 绘画 · AI illustration](CLASSICS.md#task-01)　/　[短视频脚本 · Short video scripts](CLASSICS.md#task-06)　·　[↑](#papers)

<a id="p-cn"></a>

#### [Adding Conditional Control to Text-to-Image Diffusion Models](https://arxiv.org/abs/2302.05543)

Zhang et al. · ICCV 2023

**研究内容**　ControlNet 以边缘、深度、姿态等空间信息引导扩散模型。轮廓与远近关系可用不同输入控制。

**适用边界**　只有工具支持相应条件输入时才能实际使用。文字中写出模块名不会启动它。

**Study**　ControlNet conditions diffusion models on inputs such as edges, depth and pose. Outlines and depth order can use different signals.

**Limits**　The tool needs the relevant conditioning interface. Typing a module name does not activate it.

**练习 · Try it**　[AI 绘画 · AI illustration](CLASSICS.md#task-01)　·　[↑](#papers)

<a id="p-hand"></a>

#### [HandRefiner](https://arxiv.org/abs/2311.17957)

Lu et al. · ACM Multimedia 2024

**研究内容**　研究用手部网格估计和局部条件修复处理畸形手，目标是保留其余画面。

**适用边界**　遮挡会让姿态推断变难。握物时不能用可见指尖数代替结构检查。

**Study**　HandRefiner combines hand mesh estimation with local conditional inpainting to repair malformed hands while preserving the surrounding image.

**Limits**　Occlusion complicates pose inference. A count of visible fingertips cannot establish whether a grip is anatomically plausible.

**练习 · Try it**　[AI 绘画 · AI illustration](CLASSICS.md#task-01)　·　[↑](#papers)

<a id="p-film"></a>

#### [VBench](https://arxiv.org/abs/2311.17982)

Huang et al. · CVPR 2024

**研究内容**　视频评测拆成 16 个维度，包含主体一致性、运动平滑度、闪烁等。

**适用边界**　静止片段看起来很稳，但未必完成要求的运动。抽看几帧也不足以判定连续性。

**Study**　Sixteen dimensions separate subject consistency, motion smoothness, flicker and other video properties.

**Limits**　A still clip can look stable yet fail the action. A few frames cannot establish continuity.

**练习 · Try it**　[角色参考图](13.md#zh-13-04) · [Character reference sheet](13.md#en-13-04)　/　[短视频脚本 · Short video scripts](CLASSICS.md#task-06)　/　[画面同步点](02.md#zh-02-12) · [Visual sync point](02.md#en-02-12)　·　[↑](#papers)

<a id="p-write"></a>

#### [Generative AI enhances individual creativity but reduces the collective diversity of novel content](https://pubmed.ncbi.nlm.nih.gov/38996021/)

Doshi & Hauser · Science Advances 2024

**研究内容**　在线短篇故事实验中，获得生成式创意的作者作品平均评价提高，但作品之间也更相似。

**适用边界**　群体平均结果不能预测某位作者。分开创作再比较是本菜单的练习方案。

**Study**　In an online short-story experiment, access to generated ideas improved average ratings while stories became more similar to one another.

**Limits**　Group results cannot predict an individual writer. Independent drafting is our proposed exercise.

**练习 · Try it**　[核心冲突](15.md#zh-15-01) · [Central conflict](15.md#en-15-01)　/　[主题聚焦](02.md#zh-02-05) · [Topic focus](02.md#en-02-05)　/　[情绪曲线](02.md#zh-02-14) · [Emotional arc](02.md#en-02-14)　·　[↑](#papers)

<a id="p-voice"></a>

#### [Racial disparities in automated speech recognition](https://pubmed.ncbi.nlm.nih.gov/32205437/)

Koenecke et al. · PNAS 2020

**研究内容**　五个语音识别系统在研究所用美国英语访谈的不同说话者群体上表现有差异。

**适用边界**　不能把具体差值搬到新语言或猜测个人身份。练习按匿名音轨或场景复核。

**Study**　Across five recognition systems, word error rates varied between speaker groups in the American English interviews studied.

**Limits**　Do not transfer the measured gap across languages or infer identity. Review anonymized tracks or contexts.

**练习 · Try it**　[说话人分离](10.md#zh-10-06) · [Speaker diarization](10.md#en-10-06)　·　[↑](#papers)

<a id="group-2"></a>

### 提问、核查与模型评估 · Prompt design, evidence and model evaluation

<a id="p-follow"></a>

#### [FollowBench](https://aclanthology.org/2024.acl-long.257/)

Jiang et al. · ACL 2024

**研究内容**　研究按层级逐一加入约束，区分内容、情境、风格、格式和示例要求。

**适用边界**　首次失效的位置是排查起点。顺序和条件组合仍可能起作用。

**Study**　The benchmark adds constraints incrementally across content, situation, style, format and example requirements.

**Limits**　The first failed level is a diagnostic clue. Order and interactions can still matter.

**练习 · Try it**　[对照示例](08.md#zh-08-06) · [Contrastive examples](08.md#en-08-06)　/　[活动海报 · Event posters](CLASSICS.md#task-02)　/　[晚餐安排 · Dinner planning](CLASSICS.md#task-21)　·　[↑](#papers)

<a id="p-fmt"></a>

#### [Quantifying Language Models’ Sensitivity to Spurious Features in Prompt Design](https://arxiv.org/abs/2310.11324)

Sclar et al. · ICLR 2024

**研究内容**　等义提示的排版差异能够改变所测模型的表现。论文比较一组合理格式下的表现分布。

**适用边界**　不能从一组样例推举万能标点。应在独立材料上复测。

**Study**　Semantically equivalent formats produced different results in tested models. The work compares performance across plausible formats.

**Limits**　One sample cannot establish universal punctuation rules. Retest on held-out inputs.

**练习 · Try it**　[对照示例](08.md#zh-08-06) · [Contrastive examples](08.md#en-08-06)　·　[↑](#papers)

<a id="p-order"></a>

#### [Fantastically Ordered Prompts and Where to Find Them](https://aclanthology.org/2022.acl-long.556/)

Lu et al. · ACL 2022

**研究内容**　少样本任务里，同一批例子的不同排列会显著改变表现。有效顺序未必跨模型通用。

**适用边界**　处理有真实时间先后的素材时，不能为了实验打乱事实顺序。

**Study**　Reordering the same few-shot examples changed performance. A good ordering for one model did not reliably transfer to others.

**Limits**　Do not reorder the facts of an actual chronology to run this test.

**练习 · Try it**　[对照示例](08.md#zh-08-06) · [Contrastive examples](08.md#en-08-06)　·　[↑](#papers)

<a id="p-middle"></a>

#### [Lost in the Middle](https://aclanthology.org/2024.tacl-1.9/)

Liu et al. · TACL 2024

**研究内容**　多文档问答和键值检索中，相关信息所在位置影响表现。多个受测模型在中段表现较差。

**适用边界**　用等长材料做位置测试。真实资料找不到时，先排除缺页和文字提取错误。

**Study**　In document QA and key retrieval, evidence position affected performance. Several models struggled with information in the middle.

**Limits**　Test with matched lengths. Check for missing pages and extraction errors before blaming position.

**练习 · Try it**　[切块](11.md#zh-11-07) · [Chunking](11.md#en-11-07)　/　[依据材料作答](08.md#zh-08-04) · [Grounding](08.md#en-08-04)　/　[检索增强生成](11.md#zh-11-06) · [Retrieval-augmented generation (RAG)](11.md#en-11-06)　·　[↑](#papers)

<a id="p-test"></a>

#### [Beyond Accuracy · CheckList](https://aclanthology.org/2020.acl-main.442/)

Ribeiro et al. · ACL 2020

**研究内容**　按能力检查最小功能、无关变化下的不变性和有方向的变化，能暴露总分掩盖的缺陷。

**适用边界**　只有事先说明为什么答案应该变或不变，变体才有诊断价值。

**Study**　Minimum functionality, invariance and directional tests can expose failures hidden by aggregate scores.

**Limits**　A variant is diagnostic only if the expected response to the change is justified in advance.

**练习 · Try it**　[关联基数](06.md#zh-06-09) · [Join cardinality](06.md#en-06-09)　/　[噪声门阈值](14.md#zh-14-06) · [Noise gate threshold](14.md#en-14-06)　/　[权重绘制](16.md#zh-16-09) · [Weight painting](16.md#en-16-09)　·　[↑](#papers)

<a id="p-judge"></a>

#### [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685)

Zheng et al. · NeurIPS 2023

**研究内容**　模型裁判可能偏好某一位置、较长回答或自身风格。交换展示顺序可以发现部分不稳定判断。

**适用边界**　换序后相同也不保证判断正确。需要独立标准与人工复核。

**Study**　Model judges can favor position, verbosity or their own style. Swapping presentation order can reveal some unstable decisions.

**Limits**　Order stability does not guarantee correctness. Keep independent criteria and human review.

**练习 · Try it**　[评分锚点](22.md#zh-22-03) · [Rating anchor](22.md#en-22-03)　/　[选购比较 · Product comparisons](CLASSICS.md#task-20)　/　[追问预案](04.md#zh-04-18) · [Follow-up preparation](04.md#en-04-18)　·　[↑](#papers)

<a id="p-fact"></a>

#### [FActScore](https://aclanthology.org/2023.emnlp-main.741/)

Min et al. · EMNLP 2023

**研究内容**　把长回答拆成可独立查证的事实，再逐项核对可靠资料的支持度。

**适用边界**　只写一条真话也能有很高精度。另查漏答项，资料未提及也不能直接判假。

**Study**　The method breaks long text into atomic facts and checks each against a knowledge source.

**Limits**　One correct statement may score well. Check omissions separately and distinguish missing evidence from contradiction.

**练习 · Try it**　[信源交叉验证](02.md#zh-02-01) · [Source triangulation](02.md#en-02-01)　/　[绩效举证](20.md#zh-20-12) · [Performance evidence](20.md#en-20-12)　/　[证据链](27.md#zh-27-04) · [Evidence chain](27.md#en-27-04)　·　[↑](#papers)

<a id="p-alce"></a>

#### [Enabling Large Language Models to Generate Text with Citations](https://aclanthology.org/2023.emnlp-main.398/)

Gao et al. · EMNLP 2023

**研究内容**　ALCE 分开评价流畅度、正确性和引用质量。既看主张有无支持，也看引文是否真正有用。

**适用边界**　来源有链接不保证结论可靠。多条引用可能都转载同一份材料。

**Study**　ALCE separates fluency, correctness and citation quality. Check whether claims have support and whether each citation contributes.

**Limits**　A link alone cannot establish reliability. Several citations can repeat one source.

**练习 · Try it**　[信源交叉验证](02.md#zh-02-01) · [Source triangulation](02.md#en-02-01)　/　[证据矩阵](04.md#zh-04-09) · [Evidence matrix](04.md#en-04-09)　/　[展签](19.md#zh-19-10) · [Label](19.md#en-19-10)　·　[↑](#papers)

<a id="p-cite"></a>

#### [CiteEval](https://aclanthology.org/2025.acl-long.1574/)

Xu et al. · ACL 2025

**研究内容**　细粒度引文评估同时考虑问题、生成内容、引文及完整检索背景。

**适用边界**　只对单句做相似度比较会漏掉范围限定。缺失的上下文应明确列出。

**Study**　Fine-grained citation evaluation considers the question, generated text, cited evidence and broader retrieval context.

**Limits**　Sentence similarity can miss scope restrictions. Name any missing context.

**练习 · Try it**　[语境还原](09.md#zh-09-07) · [Context restoration](09.md#en-09-07)　/　[绩效举证](20.md#zh-20-12) · [Performance evidence](20.md#en-20-12)　/　[修改额度](24.md#zh-24-07) · [Revision allowance](24.md#en-24-07)　·　[↑](#papers)

<a id="p-abstain"></a>

#### [Attribute or Abstain](https://aclanthology.org/2024.emnlp-main.463/)

Buchmann et al. · EMNLP 2024

**研究内容**　LAB 以六类长文档任务考查回答与证据定位，研究归因和拒答能力。

**适用边界**　区分“材料没说”“材料有冲突”和“尚未查到”，否则会把检索失败当作事实。

**Study**　LAB examines answers, attribution and abstention across six long-document tasks.

**Limits**　Keep absence, conflict and incomplete search distinct to avoid mistaking a retrieval failure for a fact.

**练习 · Try it**　[切块](11.md#zh-11-07) · [Chunking](11.md#en-11-07)　/　[修改额度](24.md#zh-24-07) · [Revision allowance](24.md#en-24-07)　/　[首解率](33.md#zh-33-13) · [First-contact resolution](33.md#en-33-13)　·　[↑](#papers)

<a id="p-verif"></a>

#### [VerIF · Verification Engineering for Reinforcement Learning in Instruction Following](https://aclanthology.org/2025.emnlp-main.1542/)

Peng et al. · EMNLP 2025

**研究内容**　论文研究如何为指令遵循训练设计验证信号。本菜单借用可程序核对与需要语义判断的区别。

**适用边界**　通过格式测试不能证明语义正确。这里不推断训练收益能复制到普通聊天。

**Study**　The paper studies verification signals for instruction-following training. Our exercises separate mechanical checks from judgments of meaning.

**Limits**　Passing a format test does not prove meaning. Training gains are not estimates for everyday prompting.

**练习 · Try it**　[权限清单](03.md#zh-03-08) · [Access list](03.md#en-03-08)　/　[版本标记](03.md#zh-03-15) · [Version tag](03.md#en-03-15)　/　[票据分类](03.md#zh-03-16) · [Receipt sorting](03.md#en-03-16)　·　[↑](#papers)

<a id="p-ux"></a>

#### [Guidelines for Human-AI Interaction](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/)

Amershi et al. · CHI 2019

**研究内容**　作者整理 18 条人机交互设计指南并进行多轮评估，包括由 49 名从业者检查 20 款产品。

**适用边界**　指南帮助提出界面问题。目标用户是否能真正纠错仍需任务测试。

**Study**　The authors consolidated 18 interaction guidelines and evaluated them in several rounds, including 49 practitioners examining 20 products.

**Limits**　Guidelines help pose interface questions. Test whether intended users can actually correct an error.

**练习 · Try it**　[可玩性测试](17.md#zh-17-03) · [Playtest](17.md#en-17-03)　/　[字段级校验](37.md#zh-37-06) · [Field-level validation](37.md#en-37-06)　/　[小工具开发 · Building a utility](CLASSICS.md#task-16)　·　[↑](#papers)

<a id="group-3"></a>

### 学习、表达与复核 · Learning, communication and review

<a id="p-ret"></a>

#### [Test-Enhanced Learning](https://pubmed.ncbi.nlm.nih.gov/16507066/)

Roediger & Karpicke · Psychological Science 2006

**研究内容**　学习短文后，反复阅读在五分钟后的测试中有优势。两天或一周后，先前做过回忆练习的学生表现更好。

**适用边界**　只测眼前熟练度会改变结论。文章记忆实验不能直接说明动作技能的最佳练法。

**Study**　With prose passages, restudy helped on a five-minute test. Prior recall practice led to better retention after two days or a week.

**Limits**　Immediate fluency can change the verdict. The prose study does not prescribe motor training.

**练习 · Try it**　[间隔重复](25.md#zh-25-05) · [Spaced repetition](25.md#en-25-05)　/　[概念理解 · Understanding concepts](CLASSICS.md#task-10)　/　[技能学习 · Learning a skill](CLASSICS.md#task-11)　·　[↑](#papers)

<a id="p-space"></a>

#### [Spacing Effects in Learning](https://pubmed.ncbi.nlm.nih.gov/19076480/)

Cepeda et al. · Psychological Science 2008

**研究内容**　事实学习实验改变复习间隔与最终测试延迟。能较好保持记忆的间隔随目标时距变化。

**适用边界**　给定日期只是练习设计，不能把固定复习日历说成普遍最优。

**Study**　The study varied review gaps and final test delays for learned facts. A useful gap depended on the retention horizon.

**Limits**　Example dates are design choices. No fixed review calendar is universally optimal.

**练习 · Try it**　[间隔重复](25.md#zh-25-05) · [Spaced repetition](25.md#en-25-05)　/　[技能学习 · Learning a skill](CLASSICS.md#task-11)　·　[↑](#papers)

<a id="p-plan"></a>

#### [Implementation Intentions and Effective Goal Pursuit](https://sparq.stanford.edu/sites/g/files/sbiybj19021/files/media/file/gollwitzer_brandstatter_1997_-_implementation_intentions_effective_goal_pursuit.pdf)

Gollwitzer & Brandstätter · JPSP 1997

**研究内容**　研究将具体情境和行动联系起来，考查机会出现时能否启动计划。

**适用边界**　启动行动和完成目标分开记录。条件不可控时要重新选择线索。

**Study**　The studies linked situations to intended actions and examined initiation when an opportunity arose.

**Limits**　Record starting and completing separately. An unreliable cue may need replacement.

**练习 · Try it**　[行动项](03.md#zh-03-04) · [Action item](03.md#en-03-04)　/　[最小行动](07.md#zh-07-02) · [Smallest step](07.md#en-07-02)　/　[工作周报 · Weekly updates](CLASSICS.md#task-07)　·　[↑](#papers)

<a id="p-prisma"></a>

#### [The PRISMA 2020 statement](https://pmc.ncbi.nlm.nih.gov/articles/PMC8007028/)

Page et al. · PLOS Medicine 2021

**研究内容**　报告规范用 27 项清单、流程图等记录系统综述过程。检索记录、报告和研究有不同计数单位。

**适用边界**　只借用筛选记录格式，不能据此声称完成系统综述或研究质量合格。

**Study**　The reporting guideline uses a 27-item checklist and flow diagrams. Records, reports and studies are distinct counting units.

**Limits**　A screening log alone establishes neither a systematic review nor high study quality.

**练习 · Try it**　[证据矩阵](04.md#zh-04-09) · [Evidence matrix](04.md#en-04-09)　/　[论文阅读 · Reading papers](CLASSICS.md#task-12)　/　[布尔检索](04.md#zh-04-08) · [Boolean search](04.md#en-04-08)　·　[↑](#papers)

<a id="p-trans"></a>

#### [Experts, Errors, and Context](https://aclanthology.org/2021.tacl-1.87/)

Freitag et al. · TACL 2021

**研究内容**　专业译者在文档语境中标注具体翻译错误，所测系统的排序与原众包评价出现明显差异。

**适用边界**　两组语言对的结果不能推出任意语种的固定错误权重。先说明目标读者和用途。

**Study**　Professional translators annotated specific errors with document context. Resulting system rankings differed substantially from the original crowd evaluation.

**Limits**　Two language pairs cannot set universal error weights. Specify readers and purpose.

**练习 · Try it**　[小红书笔记 · Xiaohongshu posts](CLASSICS.md#task-05)　/　[立场标注](02.md#zh-02-02) · [Position disclosure](02.md#en-02-02)　/　[段落节奏](02.md#zh-02-06) · [Paragraph rhythm](02.md#en-02-06)　·　[↑](#papers)

<a id="p-listen"></a>

#### [When listening is spoken](https://pubmed.ncbi.nlm.nih.gov/35841883/)

Collins · Current Opinion in Psychology 2022

**研究内容**　这篇综述讨论说话人如何判断对方在听，强调能体现对谈话内容理解的言语回应。

**适用边界**　复述内容后留出纠正机会。措辞无法证明对方的真实感受或意图。

**Study**　This review examines perceived listening and highlights verbal responses that demonstrate engagement with what was said.

**Limits**　Invite correction after a paraphrase. Wording cannot establish another person’s feelings or intent.

**练习 · Try it**　[复述确认](46.md#zh-46-01) · [Paraphrasing](46.md#en-46-01)　/　[沟通消息 · Difficult messages](CLASSICS.md#task-09)　/　[顾客访谈 · Customer interviews](CLASSICS.md#task-14)　·　[↑](#papers)

<a id="p-pass"></a>

#### [Changes in Medical Errors after Implementation of a Handoff Program](https://pubmed.ncbi.nlm.nih.gov/25372088/)

Starmer et al. · NEJM 2014

**研究内容**　九家医院的前瞻性干预研究考查含口头与书面交接、培训和观察的组合方案，观察到错误率下降。

**适用边界**　不能把效果归给单张表格。工作交接练习仅借鉴信息接续方式，不涉及临床处置。

**Study**　A prospective study at nine hospitals observed fewer errors after a program combining written and verbal handoffs, training and observation.

**Limits**　The effect cannot be assigned to a form alone. Our exercises adapt information transfer only.

**练习 · Try it**　[行动项](03.md#zh-03-04) · [Action item](03.md#en-03-04)　/　[事后复盘](40.md#zh-40-07) · [Post-incident review](40.md#en-40-07)　/　[交接班](45.md#zh-45-12) · [Shift handover](45.md#en-45-12)　·　[↑](#papers)

<a id="group-4"></a>

### 图表、实验与数据 · Visualization, experiments and data

<a id="p-percept"></a>

#### [Crowdsourcing Graphical Perception](https://idl.cs.washington.edu/files/2010-MTurk-CHI.pdf)

Heer & Bostock · CHI 2010

**研究内容**　研究通过在线感知实验检验图形读数，包括面积判断、图表尺寸和网格间隔。

**适用边界**　本菜单用读者能否读出指定差值做测试。实际设备、字号与读者不同，应重新测试。

**Study**　Online graphical-perception experiments investigated area judgments, chart size and grid spacing.

**Limits**　Our reading task tests a specified difference. Retest with the intended device, type size and audience.

**练习 · Try it**　[视觉编码](01.md#zh-01-06) · [Visual encoding](01.md#en-01-06)　/　[图表转述](56.md#zh-56-02) · [Chart transcription](56.md#en-56-02)　/　[活动海报 · Event posters](CLASSICS.md#task-02)　·　[↑](#papers)

<a id="p-dots"></a>

#### [Beyond Bar and Line Graphs](https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.1002128)

Weissgerber et al. · PLOS Biology 2015

**研究内容**　同样的汇总图可以隐藏不同分布和配对关系。文章讨论小样本连续数据的展示。

**适用边界**　只拿到均值时不能反推原始散点。真实个体记录还需考虑隐私。

**Study**　Identical summaries can hide distributions or pairing in small continuous datasets.

**Limits**　Means cannot reconstruct individual points. Protect privacy when plotting observations.

**练习 · Try it**　[留存曲线](31.md#zh-31-13) · [Retention curve](31.md#en-31-13)　/　[客流计数](35.md#zh-35-11) · [Footfall count](35.md#en-35-11)　/　[日照时长](47.md#zh-47-07) · [Sunlight hours](47.md#en-47-07)　·　[↑](#papers)

<a id="p-alt"></a>

#### [Accessible Visualization via Natural Language Descriptions](https://pubmed.ncbi.nlm.nih.gov/34591762/)

Lundgard & Satyanarayan · IEEE TVCG 2022

**研究内容**　基于 2,147 个句子的分析，作者区分图表构造、统计关系、模式与领域解释，并向盲人及明眼读者评估描述。

**适用边界**　描述分层便于选择内容。解释层需要背景证据，不能把原因写成画面事实。

**Study**　Analysis of 2,147 sentences distinguished chart construction, statistical relations, patterns and domain insights. Blind and sighted readers evaluated descriptions.

**Limits**　Select layers to suit the task. Contextual explanations require evidence beyond the marks.

**练习 · Try it**　[展签](19.md#zh-19-10) · [Label](19.md#en-19-10)　/　[替代文本](26.md#zh-26-10) · [Alt text](26.md#en-26-10)　/　[图表转述](56.md#zh-56-02) · [Chart transcription](56.md#en-56-02)　·　[↑](#papers)

<a id="p-srm"></a>

#### [Diagnosing Sample Ratio Mismatch in Online Controlled Experiments](https://www.microsoft.com/en-us/research/publication/diagnosing-sample-ratio-mismatch-in-online-controlled-experiments-a-taxonomy-and-rules-of-thumb-for-practitioners/)

Fabijan et al. · KDD 2019

**研究内容**　样本比例失配是实验数据质量问题的信号。分配、埋点和分析流程都有必要排查。

**适用边界**　比例偏离不自动等于故障。先核对随机化单位、设计比例、样本量和统计检验。

**Study**　A sample ratio mismatch is a warning about data quality. Look at assignment, instrumentation and analysis.

**Limits**　A deviation alone does not establish a bug. Check the unit, planned split, sample size and statistical test.

**练习 · Try it**　[对照组](30.md#zh-30-14) · [Control group](30.md#en-30-14)　/　[样本量](38.md#zh-38-09) · [Sample size](38.md#en-38-09)　·　[↑](#papers)

<a id="p-leak"></a>

#### [Leakage and the reproducibility crisis in machine-learning-based science](https://doi.org/10.1016/j.patter.2023.100804)

Kapoor & Narayanan · Patterns 2023

**研究内容**　研究整理数据泄漏的多种成因，说明训练或评估过程中不应出现的信息如何造成过度乐观的结果。

**适用边界**　先明确部署场景。预测新用户和预测老用户的下一次行为需要不同的数据划分。

**Study**　The authors catalog leakage mechanisms through which unavailable information can inflate apparent performance.

**Limits**　Define the deployment target. New users and future actions by known users may require different splits.

**练习 · Try it**　[决策日志](23.md#zh-23-09) · [Decision journal](23.md#en-23-09)　/　[数据泄漏](39.md#zh-39-03) · [Data leakage](39.md#en-39-03)　/　[线索评分](33.md#zh-33-01) · [Lead scoring](33.md#en-33-01)　·　[↑](#papers)

<a id="p-agree"></a>

#### [Statistical methods for assessing agreement between two methods of clinical measurement](https://pubmed.ncbi.nlm.nih.gov/2868172/)

Bland & Altman · The Lancet 1986

**研究内容**　两个方法即使高度相关也可能不一致。对每一对读数，检查差值及其随测量大小的变化。

**适用边界**　玩具数据只演示偏移。不能据此宣布方法可互换，容许偏差要事先确定。

**Study**　Highly correlated methods can disagree. Examine paired differences and how they vary with measurement magnitude.

**Limits**　Toy data illustrate bias only. Interchangeability requires a justified tolerance and adequate data.

**练习 · Try it**　[围度](18.md#zh-18-05) · [Body measurement](18.md#en-18-05)　/　[测量重复性](42.md#zh-42-07) · [Measurement repeatability](42.md#en-42-07)　/　[比例基准](16.md#zh-16-01) · [Scale reference](16.md#en-16-01)　·　[↑](#papers)

<a id="p-forecast"></a>

#### [Another look at measures of forecast accuracy](https://robjhyndman.com/publications/another-look-at-measures-of-forecast-accuracy/)

Hyndman & Koehler · International Journal of Forecasting 2006

**研究内容**　作者讨论常用预测误差指标失效的情形，提出用训练期朴素预测误差缩放平均绝对误差。

**适用边界**　先选季节周期。缩放分母为零时不能照算 MASE，同期测试基线也需另算。

**Study**　The paper analyzes failures of common forecast metrics and proposes scaling mean absolute error by in-sample naïve errors.

**Limits**　Choose the seasonal lag. A zero scale leaves MASE undefined. Compute a test-period baseline separately.

**练习 · Try it**　[安全库存](36.md#zh-36-05) · [Safety stock](36.md#en-36-05)　/　[基线模型](39.md#zh-39-01) · [Baseline model](39.md#en-39-01)　·　[↑](#papers)

<a id="p-survey"></a>

#### [The Impact of Nonresponse Rates on Nonresponse Bias](https://academic.oup.com/poq/article-abstract/72/2/167/1920564)

Groves & Peytcheva · Public Opinion Quarterly 2008

**研究内容**　对 59 项方法研究的综合分析考察未回应比例与偏差的关系。偏差还取决于调查指标和样本差异。

**适用边界**　单一回复率无法判断偏差大小。没有总体资料时要明确无法判断谁被遗漏。

**Study**　A meta-analysis of 59 methodological studies examined the relationship between nonresponse rates and bias. The statistic and respondent differences matter.

**Limits**　A response rate alone cannot quantify bias. Without a frame, missing groups may be unknown.

**练习 · Try it**　[客流计数](35.md#zh-35-11) · [Footfall count](35.md#en-35-11)　/　[抽样框](55.md#zh-55-06) · [Sampling frame](55.md#en-55-06)　/　[需求验证 · Testing demand](CLASSICS.md#task-13)　·　[↑](#papers)

<a id="p-sense"></a>

#### [How to avoid a perfunctory sensitivity analysis](https://doi.org/10.1016/j.envsoft.2010.04.012)

Saltelli & Annoni · Environmental Modelling & Software 2010

**研究内容**　文章讨论每次只改变一个输入的局限，尤其当不同因素共同影响模型结果时。

**适用边界**　四格情景只是筛查，不能代替完整的全局敏感性分析或给出情景概率。

**Study**　The authors discuss limits of varying one model input at a time, especially when inputs interact.

**Limits**　Four scenarios are a screen, not a global sensitivity analysis or a probability estimate.

**练习 · Try it**　[RICE评分](05.md#zh-05-11) · [RICE score](05.md#en-05-11)　/　[总浮动时间](21.md#zh-21-04) · [Total float](21.md#en-21-04)　/　[决策日志](23.md#zh-23-09) · [Decision journal](23.md#en-23-09)　·　[↑](#papers)

<a id="p-eco"></a>

#### [Estimating site occupancy rates when detection probabilities are less than one](https://www.usgs.gov/publications/estimating-site-occupancy-rates-when-detection-probabilities-are-less-one)

MacKenzie et al. · Ecology 2002

**研究内容**　研究把物种是否存在与每次访问是否检出分开建模。没有观测到，可能是漏检。

**适用边界**　多次观察也不自动满足建模条件。需检查调查期内状态稳定性和调查方法。

**Study**　The model separates occupancy from detection on each visit. A nondetection may be a miss.

**Limits**　Repeat visits alone do not meet all assumptions. Check occupancy stability and survey procedures.

**练习 · Try it**　[样方](59.md#zh-59-10) · [Quadrat](59.md#en-59-10)　·　[↑](#papers)

<a id="p-risk"></a>

#### [Evidence-based risk communication](https://pubmed.ncbi.nlm.nih.gov/25133362/)

Zipkin et al. · Annals of Internal Medicine 2014

**研究内容**　系统综述比较数字表达方式，所纳入研究中，给出绝对风险变化有助于更准确理解。

**适用边界**　虚构人数用于读数练习，不代表疾病发生率、疗效或个人风险。

**Study**　This systematic review found advantages for absolute risk changes over relative reductions in helping readers interpret quantities accurately.

**Limits**　Fictional counts teach interpretation and estimate no disease rate, treatment effect or personal risk.

**练习 · Try it**　[证据等级](51.md#zh-51-07) · [Evidence level](51.md#en-51-07)　·　[↑](#papers)

<a id="p-law"></a>

#### [Large Legal Fictions](https://academic.oup.com/jla/article/16/1/64/7699227)

Dahl et al. · Journal of Legal Analysis 2024

**研究内容**　对美国判例事实的研究记录了模型虚构信息和接受错误提问前提的情况。

**适用边界**　不能将论文的错误率外推到另一司法辖区、合同或新版模型。核对法源后仍需专业审阅。

**Study**　Experiments with US case-law facts documented hallucinations and acceptance of flawed premises.

**Limits**　Do not transfer reported rates to other jurisdictions, contracts or newer systems. Source checks still require professional review.

**练习 · Try it**　[施行日期](54.md#zh-54-10) · [Effective date](54.md#en-54-10)　/　[案例授权书](24.md#zh-24-10) · [Case study consent](24.md#en-24-10)　/　[租约条款](43.md#zh-43-03) · [Lease terms](43.md#en-43-03)　·　[↑](#papers)
