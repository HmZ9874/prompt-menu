<a id="start"></a>

# 项目工作室研究导读 · Project research notes

[61–90 项目目录 · Projects](PROJECTS.md)　·　[01–60 研究导读 · Earlier readings](STUDIO-RESEARCH.md)

**30 篇主读 + 48 篇延伸研究 · 58 个院校资源页面**

主读按链接版本计，2026 年 28 篇，2025 年 2 篇。其中 17 份 arXiv 作者稿、1 篇 NBER 工作论文、4 篇会议论文、8 篇期刊文章。R 编号指向上一册，按来源去重。院校资料包含课程、作业、教材、院系项目和教学指南，同一院校可能有多个页面。

**30 core readings + 48 related studies · 58 institutional resources**

Linked versions of core readings include 28 from 2026 and two from 2025. They span 17 arXiv manuscripts, one NBER working paper, four conference papers and eight journal articles. R numbers refer to distinct sources in the earlier volume. Institutional resources include courses, assignments, texts, programme pages and guides. Multiple pages can come from one institution.

资料核对至 2026-12-23。部分导读基于摘要、作者稿或出版方书目。预印本与工作论文的同行评审状态需另查。课程对照和课堂作业由本项目编写。练习中的数字是虚构输入，论文未验证本菜单的效果。

Checked through 23 December 2026. Some notes use abstracts, manuscripts or publication records. Peer review is not assumed for preprints or working papers. Course comparisons and exercises are editorial adaptations. Exercise numbers are fictional. The studies did not evaluate this menu.

[P61 网站搭建 · Website building](#p61) · [P62 手机 App 开发 · Mobile apps](#p62) · [P63 微信小程序开发 · WeChat mini programs](#p63) · [P64 桌面软件开发 · Desktop software](#p64) · [P65 AI 应用与智能体开发 · AI apps and agents](#p65) · [P66 SaaS 产品开发 · SaaS products](#p66) · [P67 浏览器扩展与插件 · Browser extensions](#p67) · [P68 游戏完整项目开发 · Game production](#p68) · [P69 个人知识库搭建 · Personal knowledge base](#p69) · [P70 企业数字化系统 · Enterprise systems](#p70) · [P71 电商独立站搭建 · E-commerce storefronts](#p71) · [P72 个人品牌打造 · Personal branding](#p72) · [P73 自媒体账号运营 · Creator channels](#p73) · [P74 YouTube 频道搭建与运营 · YouTube channel production](#p74) · [P75 短视频完整制作 · Short-form video](#p75) · [P76 电影与短片完整制作 · Film and short production](#p76) · [P77 动画与动漫完整制作 · Animation production](#p77) · [P78 小说创作与出版 · Novel writing and publishing](#p78) · [P79 电子书制作与发行 · E-book production](#p79) · [P80 在线课程制作与销售 · Online course production and sales](#p80) · [P81 创业项目落地 · Startup launch](#p81) · [P82 实体店开设与运营 · Physical retail](#p82) · [P83 餐饮品牌搭建 · Food-service brand](#p83) · [P84 独立产品设计与量产 · Product design and manufacturing](#p84) · [P85 智能家居系统搭建 · Smart home systems](#p85) · [P86 家庭服务器与私人云 · Home servers and private cloud](#p86) · [P87 自动化办公系统 · Office automation](#p87) · [P88 数据分析平台 · Data analytics platform](#p88) · [P89 科研项目完整流程 · Research projects](#p89) · [P90 建筑与室内设计项目 · Architecture and interiors](#p90)

<a id="p61"></a>

## P61　网站搭建 · Website building

[61　网站搭建 · Website building](project-61.md)

### 院校课程对读 · Course comparison

- [哈佛大学 CS50 Web 结课项目 · Harvard CS50 Web capstone](https://cs50.harvard.edu/web/projects/final/capstone/)

- [斯坦福大学 · CS147 项目作业 / Stanford University · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)<br>
  从需求观察、构思过渡到低保真与中保真原型。 · Move from needfinding and ideation through low- and medium-fidelity prototypes.

- [哈佛大学数字无障碍团队 · 设计系统审查 / Harvard Digital Accessibility · Design system audit](https://accessibility.huit.harvard.edu/auditing-design-systems-accessibility)<br>
  把系统级审查带到组件实例中。检查同一错误提示在键盘、视觉和读屏顺序中能否被找到。 · Follow a design-system audit down to a component. Locate the same error by keyboard, visually and in reading order.

哈佛要求独立完成动态网站并解释复杂性。先用斯坦福纸面原型确认找词过程，再把检索、收藏、刷新写成独立测试。静态目录也能作为第一版。

Harvard asks for a working dynamic site and a case for its complexity. Prototype the lookup on paper first. Test search, saving and reload separately. A static directory can be the first release.

### 主读、实验设计与局限 · Study, application and limits

[Vision2Web: A Hierarchical Benchmark for Visual Website Development with Agent Verification](https://arxiv.org/abs/2603.26648) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2603.26648)

Vision2Web 用 193 项任务区分静态、跨页和全栈能力。分别提交页面截图、操作路径和刷新后的状态，基准分数无法替代本站访客实测。

Vision2Web separates static, multi-page and full-stack work in 193 tasks. Submit a screenshot, an interaction trace and a post-refresh state. Scores cannot replace a visitor test.

**课堂验证 · Classroom check**　首次到访者把“遮挡”误当一种效果 · A first visitor thinks occlusion is an effect

同名或近义词出现在不同专业。稳定编号能保住阅读位置，翻译后的标题顺序做不到这一点。 · Related terms span disciplines. Stable IDs preserve the reader’s place even if translated titles sort differently.

### 延伸阅读 · Further reading

- [R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37) · [UXCascade: Scalable Usability Testing with Simulated User Agents](https://arxiv.org/abs/2601.15777) · 2026<br>
  把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。 · Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience.

- [R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56) · [ADCanvas: Accessible and Conversational Audio Description Authoring for Blind and Low Vision Creators](https://arxiv.org/abs/2602.07266) · 2026<br>
  连同修改和撤回一起走查。仅提供替代文字无法证明整个流程可操作。 · Test revision and undo as well. A text alternative cannot demonstrate full workflow access.

- [R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06) · [Toward Functional and Non-Functional Evaluation of Application-Level Code Generation](https://arxiv.org/abs/2602.03462) · 2026<br>
  加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。 · Check an end-to-end path. A passing example leaves interactions untested.

- [R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73) · [Designing under uncertainty: How novices rationalize prototype choices before and after parallel testing](https://dl.designresearchsociety.org/drs-conference-papers/drs2026/researchpapers/588) · 2026<br>
  保存被放弃的版本及触发改动的证据。新手的理由不代表用户偏好。 · Keep a rejected option and evidence that prompted change. Novice reasoning cannot stand for user preference.

[↑ 返回索引 · Index](#start)

<a id="p62"></a>

## P62　手机 App 开发 · Mobile apps

[62　手机 App 开发 · Mobile apps](project-62.md)

### 院校课程对读 · Course comparison

- [斯坦福大学 CS193p · Stanford CS193p](https://cs193p.sites.stanford.edu/)

- [斯坦福大学 · CS147 项目作业 / Stanford University · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)<br>
  从需求观察、构思过渡到低保真与中保真原型。 · Move from needfinding and ideation through low- and medium-fidelity prototypes.

- [哈佛大学 CS50 · Python 单元测试讲义 / Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)<br>
  将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 · Turn expected function behaviour into repeatable tests, including exceptional inputs.

SwiftUI 课程把界面与应用状态联系起来。借用单元测试方法，在进入后台、被中断和重新打开三处检查同一份记录。

Connect SwiftUI state design to unit testing. Follow one record into the background, through an interruption and back into the foreground.

### 主读、实验设计与局限 · Study, application and limits

[MobileDev-Bench: A Benchmark for Issue Resolution in Mobile Application Development](https://arxiv.org/abs/2603.24946) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arXiv.2603.24946)

MobileDev-Bench 将移动端问题与可执行测试配对。为一次故障保留一个复现输入和修复前后结果，测试覆盖不到的设备仍需实机验证。

MobileDev-Bench pairs mobile issues with executable tests. Keep an input and before-and-after results for a defect. Uncovered devices still require field checks.

**课堂验证 · Classroom check**　相机拒绝授权，相同鸟名出现两次 · Camera denied and the bird name appears twice

鸟名标识物种，记录号标识一次观察。混用两者会合并真实观察或重复写入。 · A species can appear in many observations. Conflating species and record IDs loses sightings or duplicates retries.

### 延伸阅读 · Further reading

- [R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06) · [Toward Functional and Non-Functional Evaluation of Application-Level Code Generation](https://arxiv.org/abs/2602.03462) · 2026<br>
  加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。 · Check an end-to-end path. A passing example leaves interactions untested.

- [R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37) · [UXCascade: Scalable Usability Testing with Simulated User Agents](https://arxiv.org/abs/2601.15777) · 2026<br>
  把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。 · Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience.

- [R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56) · [ADCanvas: Accessible and Conversational Audio Description Authoring for Blind and Low Vision Creators](https://arxiv.org/abs/2602.07266) · 2026<br>
  连同修改和撤回一起走查。仅提供替代文字无法证明整个流程可操作。 · Test revision and undo as well. A text alternative cannot demonstrate full workflow access.

[↑ 返回索引 · Index](#start)

<a id="p63"></a>

## P63　微信小程序开发 · WeChat mini programs

[63　微信小程序开发 · WeChat mini programs](project-63.md)

### 院校课程对读 · Course comparison

- [三亚学院微信小程序项目课 · University of Sanya mini-program project](https://iie.sanyau.edu.cn/2026/0610/c1904a456195/page.htm)

- [斯坦福大学 · CS147 项目作业 / Stanford University · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)<br>
  从需求观察、构思过渡到低保真与中保真原型。 · Move from needfinding and ideation through low- and medium-fidelity prototypes.

- [哈佛大学 CS50 · Python 单元测试讲义 / Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)<br>
  将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 · Turn expected function behaviour into repeatable tests, including exceptional inputs.

本地课程强调页面、接口与真机联调。把斯坦福的低保真任务测试提前到扫码场景，再比较首次进入和从分享返回的页面状态。

The platform course joins pages, APIs and device tests. Apply Stanford’s low-fidelity walkthrough at a scan entry and compare it with a shared link.

### 主读、实验设计与局限 · Study, application and limits

[Evaluating Digital Interaction Design in WeChat Mini-Programs for Cross-Cultural Appreciation of Nanchang Porcelain Panel Paintings](https://journal.uitm.edu.my/index.php/IJAD/article/view/9688) · International Journal of Art & Design · 2026 · [DOI](https://doi.org/10.24191/ijad.v10i1.macdyc29)

南昌瓷板画研究采用质性方法讨论跨文化交互。让不熟悉展品的人解释图标和入口，单一文化项目不能代表所有小程序。

A qualitative Nanchang porcelain study explores cross-cultural interaction. Ask newcomers to explain labels and entry points. One heritage project cannot generalise to every mini program.

**课堂验证 · Classroom check**　分享链接指向已撤展的 B02 · A shared link points to retired B02

访客可能从站外进来，页面栈里未必有上一页。明确出口能避免用户被困。 · An incoming visitor may have no previous screen. An explicit route out prevents a dead end.

### 延伸阅读 · Further reading

- [R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37) · [UXCascade: Scalable Usability Testing with Simulated User Agents](https://arxiv.org/abs/2601.15777) · 2026<br>
  把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。 · Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience.

- [R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06) · [Toward Functional and Non-Functional Evaluation of Application-Level Code Generation](https://arxiv.org/abs/2602.03462) · 2026<br>
  加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。 · Check an end-to-end path. A passing example leaves interactions untested.

- [R55 公共服务共创 · Public co-design](STUDIO-RESEARCH.md#r55) · [People-centred public innovation: A co-design model between university and state](https://dl.designresearchsociety.org/drs-conference-papers/drs2026/researchpapers/53) · 2026<br>
  让一线执行者指出中断点。异地流程、受理条件和职责都要重新核对。 · Ask front-line staff to flag handoff gaps. Local rules and responsibilities require fresh verification.

[↑ 返回索引 · Index](#start)

<a id="p64"></a>

## P64　桌面软件开发 · Desktop software

[64　桌面软件开发 · Desktop software](project-64.md)

### 院校课程对读 · Course comparison

- [麻省理工学院 6.031 图形界面 · MIT 6.031 GUI reading](https://web.mit.edu/6.031/www/sp21/ts/classes/25-graphical-user-interfaces/)

- [哈佛大学 CS50 · Python 单元测试讲义 / Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)<br>
  将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 · Turn expected function behaviour into repeatable tests, including exceptional inputs.

- [哈佛大学数字无障碍团队 · 设计系统审查 / Harvard Digital Accessibility · Design system audit](https://accessibility.huit.harvard.edu/auditing-design-systems-accessibility)<br>
  把系统级审查带到组件实例中。检查同一错误提示在键盘、视觉和读屏顺序中能否被找到。 · Follow a design-system audit down to a component. Locate the same error by keyboard, visually and in reading order.

把事件监听与函数测试放在同一条时间线上。将“打开文件”拆为用户动作、后台任务和界面反馈，单测通过后仍要试取消。

Pair event listeners with function tests. Split opening a file into action, background work and feedback. Exercise cancellation even after unit tests pass.

### 主读、实验设计与局限 · Study, application and limits

[ProgramBench Pro: Can Coding Agents Rebuild Real-World GUI Applications?](https://arxiv.org/abs/2612.33947) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2612.33947)

ProgramBench Pro 从完整界面工作流评价应用。录下一次打开、修改、另存和重开，比对实际文件。可见窗口相似并不证明格式兼容。

ProgramBench Pro evaluates full GUI workflows. Trace opening, editing, saving a copy and reopening. Compare files since window similarity cannot establish compatibility.

**课堂验证 · Classroom check**　两张副本都将改名为 01.jpg · Two copies target 01.jpg

只在写入时检查会让结果受执行顺序影响。先核对整张映射表才能发现批内冲突。 · Write-time checks make results order-dependent. A complete map exposes within-batch collisions.

### 延伸阅读 · Further reading

- [R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06) · [Toward Functional and Non-Functional Evaluation of Application-Level Code Generation](https://arxiv.org/abs/2602.03462) · 2026<br>
  加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。 · Check an end-to-end path. A passing example leaves interactions untested.

- [R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10) · [GDP.pdf: Benchmarking Grounded Multimodal Reasoning over Professional PDF Documents](https://arxiv.org/abs/2607.11192) · 2026<br>
  提交答案和可定位的页内证据。难例集的错误比例不能充当日常差错率。 · Submit answers with page evidence. A challenge set cannot estimate everyday error rates.

- [R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56) · [ADCanvas: Accessible and Conversational Audio Description Authoring for Blind and Low Vision Creators](https://arxiv.org/abs/2602.07266) · 2026<br>
  连同修改和撤回一起走查。仅提供替代文字无法证明整个流程可操作。 · Test revision and undo as well. A text alternative cannot demonstrate full workflow access.

[↑ 返回索引 · Index](#start)

<a id="p65"></a>

## P65　AI 应用与智能体开发 · AI apps and agents

[65　AI 应用与智能体开发 · AI apps and agents](project-65.md)

### 院校课程对读 · Course comparison

- [加州大学伯克利分校 · 大语言模型智能体课程 / UC Berkeley · LLM agents course](https://rdi.berkeley.edu/llm-agents/f24)<br>
  将规划和工具使用放在智能体的能力、局限和评估框架中讨论。 · Study planning and tool use alongside agent capabilities, limitations and evaluation.

- [哈佛大学 CS50 · Python 单元测试讲义 / Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)<br>
  将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 · Turn expected function behaviour into repeatable tests, including exceptional inputs.

伯克利的规划和工具调用配合哈佛的独立测试。把计划、调用意图、实际返回与是否获准分开记录，让重复试验能定位哪一步失败。

Pair Berkeley planning and tool use with Harvard tests. Log plans, intended calls, actual returns and permission separately to localise failures across runs.

### 主读、实验设计与局限 · Study, application and limits

[Towards a Science of AI Agent Reliability](https://arxiv.org/abs/2602.16666) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2602.16666)

可靠性研究把一次成功拆成多维指标。用同义请求、缺资料、工具超时各跑一组，分别记录稳定性与安全停止。课堂样本不足以估算生产故障率。

The reliability study decomposes success into multiple dimensions. Repeat paraphrases, missing inputs and timeouts. Record consistency and safe stopping separately. Small samples cannot predict production failure rates.

**课堂验证 · Classroom check**　资料说周二闭馆，却没写周三几点开 · The source says closed Tuesday and gives no Wednesday hours

检索相似度只能找到话题接近的段落。逐项核对主张能防止模型补造时间。 · Topical similarity retrieves related text. Claim-level checking prevents invented hours.

### 延伸阅读 · Further reading

- [R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11) · [The Double Measurement Confound in Agent Benchmarks: De-Scaffolding, Ground-Truth Scoring, and Reliability Beyond the Mean](https://arxiv.org/abs/2609.09218) · 2026<br>
  分别记录工具权限、提示与完成判据。条件改变后分数不可直接比较。 · Log tools, hints and completion criteria. Scores across different setups need qualification.

- [R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10) · [GDP.pdf: Benchmarking Grounded Multimodal Reasoning over Professional PDF Documents](https://arxiv.org/abs/2607.11192) · 2026<br>
  提交答案和可定位的页内证据。难例集的错误比例不能充当日常差错率。 · Submit answers with page evidence. A challenge set cannot estimate everyday error rates.

- [R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40) · [Incident-Arena: Getting agents to the last nine of reliability](https://arxiv.org/abs/2610.00648) · 2026<br>
  仅分析脱敏复盘，区分收到告警和恢复服务。受控情境无法保证线上可用性。 · Use redacted postmortems to distinguish notification from service restoration. Controlled tasks cannot certify production availability.

- [R08 提问能力与成绩 · Prompting versus attainment](STUDIO-RESEARCH.md#r08) · [Bridging GenAI policy and practice: Brief instruction improves learning-oriented prompting in an introductory programming course](https://arxiv.org/abs/2602.16033) · 2026<br>
  另做一道不给 AI 的迁移题。能写好提示与能独立完成任务要分开测。 · Test independent transfer without AI separately from prompt quality.

[↑ 返回索引 · Index](#start)

<a id="p66"></a>

## P66　SaaS 产品开发 · SaaS products

[66　SaaS 产品开发 · SaaS products](project-66.md)

### 院校课程对读 · Course comparison

- [加州大学伯克利分校 CS169A · UC Berkeley CS169A](https://cs169.org/fa26/)

- [麻省理工斯隆管理学院 · 创业课程作业 / MIT Sloan · Venture assignments](https://ocw.mit.edu/courses/15-390-new-enterprises-spring-2013/pages/assignments/)<br>
  先描述目标顾客和价值主张，后续作业单独分析如何获得顾客。 · Assignments distinguish a target customer and value proposition from customer acquisition.

- [哈佛大学 CS50 · Python 单元测试讲义 / Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)<br>
  将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 · Turn expected function behaviour into repeatable tests, including exceptional inputs.

把敏捷模块化开发与创业课的目标客户假设相连。先做一个团队的一条业务，再引入第二团队，测试隔离、续订与导出。

Connect modular agile delivery to customer assumptions. Complete one team workflow, then introduce another team and test separation, renewal and export.

### 主读、实验设计与局限 · Study, application and limits

[E2E-SWE: Benchmarking LLMs on Building Working Codebases from Scratch](https://arxiv.org/abs/2609.38335) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2609.38335)

E2E-SWE 从自然语言规格检验整个代码库。将需求改写成外部可核的行为，换实现后重跑。通过功能检查不能证明商业模式成立。

E2E-SWE tests whole repositories against written specifications. Specify observable behaviours and rerun them across implementations. Functional coverage cannot validate revenue.

**课堂验证 · Classroom check**　两个团队都创建周会并收到重复测试事件 · Both teams name a meeting Weekly and receive duplicate test events

显示名可能重复。团队范围决定可见数据，事件编号决定一次操作是否已处理。 · Display names repeat. Team scope governs visibility and event IDs govern replay.

### 延伸阅读 · Further reading

- [R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06) · [Toward Functional and Non-Functional Evaluation of Application-Level Code Generation](https://arxiv.org/abs/2602.03462) · 2026<br>
  加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。 · Check an end-to-end path. A passing example leaves interactions untested.

- [R05 平均值的盲点 · Heterogeneous outcomes](STUDIO-RESEARCH.md#r05) · [The Uneven Impact of Generative Artificial Intelligence on Entrepreneurial Performance: Evidence from a Field Experiment in Kenya](https://doi.org/10.1287/mnsc.2024.06909) · 2026<br>
  先列起点差异再读平均值。不要从组间差异给个体保证回报。 · Inspect starting conditions before averages. Group differences cannot guarantee individual returns.

- [R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11) · [The Double Measurement Confound in Agent Benchmarks: De-Scaffolding, Ground-Truth Scoring, and Reliability Beyond the Mean](https://arxiv.org/abs/2609.09218) · 2026<br>
  分别记录工具权限、提示与完成判据。条件改变后分数不可直接比较。 · Log tools, hints and completion criteria. Scores across different setups need qualification.

- [R21 协作痕迹 · Collaboration traces](STUDIO-RESEARCH.md#r21) · [Teams without teams: a trace-based method for measuring team-like organization](https://arxiv.org/abs/2610.13529) · 2026<br>
  补记未上线的交接。发言次数不足以衡量个人贡献。 · Include offline handoffs. Message counts cannot measure individual contribution.

[↑ 返回索引 · Index](#start)

<a id="p67"></a>

## P67　浏览器扩展与插件 · Browser extensions

[67　浏览器扩展与插件 · Browser extensions](project-67.md)

### 院校课程对读 · Course comparison

- [斯坦福大学 CS193X 扩展作业 · Stanford CS193X extension assignment](https://web.stanford.edu/class/archive/cs/cs193x/cs193x.1176/homework/2-quiz-ext)

- [哈佛大学 CS50 · 网络安全导论 / Harvard CS50 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)<br>
  从账户、数据、系统和隐私等角度讲解防护。 · Examine protection across accounts, data, systems and privacy.

- [哈佛大学数字无障碍团队 · 设计系统审查 / Harvard Digital Accessibility · Design system audit](https://accessibility.huit.harvard.edu/auditing-design-systems-accessibility)<br>
  把系统级审查带到组件实例中。检查同一错误提示在键盘、视觉和读屏顺序中能否被找到。 · Follow a design-system audit down to a component. Locate the same error by keyboard, visually and in reading order.

把网页交互作业与权限清单结合。先画宿主页与弹窗之间的边界，逐项说明缺少权限时仍可完成什么。历史作业用于分析职责，发布规范另查官方文档。

Combine a browser assignment with a permission inventory. Draw page and popup boundaries. Identify features still available when access is declined. Use current official release guidance for packaging.

### 主读、实验设计与局限 · Study, application and limits

[AXECC: Benchmarking the Privacy and Accessibility Impact of Browser Extensions](https://doi.org/10.1145/3805701) · ACM Transactions on Privacy and Security · 2026

AXECC 同时关注扩展对隐私与无障碍的影响。用相同样页比较开关前后的键盘路径及声明的数据使用。不能据此认证任意第三方扩展。

AXECC considers privacy and accessibility together. Compare keyboard paths and declared data use on the same fixture with the extension on and off. This cannot certify another extension.

**课堂验证 · Classroom check**　页面上有两个“方法”标题 · Two headings both read Method

标题文本无法唯一定位元素。稳定目标和可逆跳转能保住读者的位置。 · Labels alone cannot identify nodes. Stable targets and reversible jumps protect reading position.

### 延伸阅读 · Further reading

- [R66 部门差异 · Department variation](STUDIO-RESEARCH.md#r66) · [Department-Specific Security Awareness Campaigns: A Cross-Organizational Study of HR and Accounting](https://arxiv.org/abs/2511.22189) · 2025<br>
  只使用匿名分组记录检查培训覆盖。汇总差异不支持给个人贴标签。 · Use anonymous group records to audit training coverage. Aggregates cannot label individuals.

- [R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56) · [ADCanvas: Accessible and Conversational Audio Description Authoring for Blind and Low Vision Creators](https://arxiv.org/abs/2602.07266) · 2026<br>
  连同修改和撤回一起走查。仅提供替代文字无法证明整个流程可操作。 · Test revision and undo as well. A text alternative cannot demonstrate full workflow access.

- [R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06) · [Toward Functional and Non-Functional Evaluation of Application-Level Code Generation](https://arxiv.org/abs/2602.03462) · 2026<br>
  加一次完整输入到输出的检查。通过一个样例仍缺少跨组件证据。 · Check an end-to-end path. A passing example leaves interactions untested.

[↑ 返回索引 · Index](#start)

<a id="p68"></a>

## P68　游戏完整项目开发 · Game production

[68　游戏完整项目开发 · Game production](project-68.md)

### 院校课程对读 · Course comparison

- [麻省理工学院 · 游戏设计方法 / MIT · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)<br>
  学生将构思发展到可操作的原型。 · Students take a design concept through to a playable prototype.

- [斯坦福大学 · CS147 项目作业 / Stanford University · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)<br>
  从需求观察、构思过渡到低保真与中保真原型。 · Move from needfinding and ideation through low- and medium-fidelity prototypes.

麻省理工的可玩原型与斯坦福的用户观察结合。先让新手只拿纸卡走完一轮，区分看不见操作、看不懂反馈和明显优势策略。

Combine MIT playable prototypes with Stanford observation. Run a paper round. Distinguish undiscovered actions, unclear feedback and dominant strategies.

### 主读、实验设计与局限 · Study, application and limits

[3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities](https://arxiv.org/abs/2612.01413) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2612.01413)

3AGameFactory-GameBench 分解白盒、素材和试玩修订。先固定规则再换表现层。阶段验收有助于定位问题，不能代替玩家对乐趣的评价。

3AGameFactory-GameBench separates blockout, assets and iteration. Freeze rules during art changes. Stage checks localise defects but cannot measure enjoyment alone.

**课堂验证 · Classroom check**　第 2 回合后燃料为零 · Fuel runs out after turn two

缺油时还有补给动作。若零油直接判负，设计好的路线会被错误切断。 · Refuelling remains legal at zero. Declaring defeat there would break the intended route.

### 延伸阅读 · Further reading

- [R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17) · [Reflection at Design Actualization (RDA) : A Tool and Process For Research Through Game Design](https://arxiv.org/abs/2602.12887) · 2026<br>
  记录卡住的时刻和当时的解释。工具提案没有证明所有规则都更有趣。 · Pair the point of friction with its interpretation. A logging tool cannot establish enjoyment.

- [R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37) · [UXCascade: Scalable Usability Testing with Simulated User Agents](https://arxiv.org/abs/2601.15777) · 2026<br>
  把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。 · Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience.

- [R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73) · [Designing under uncertainty: How novices rationalize prototype choices before and after parallel testing](https://dl.designresearchsociety.org/drs-conference-papers/drs2026/researchpapers/588) · 2026<br>
  保存被放弃的版本及触发改动的证据。新手的理由不代表用户偏好。 · Keep a rejected option and evidence that prompted change. Novice reasoning cannot stand for user preference.

- [R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16) · [FrontierAnimation: Benchmarking the Limits of Coding Agents on Complex 2D and 3D Animation Tasks](https://arxiv.org/abs/2612.33372) · 2026<br>
  停帧和连续运动分别验收。通过几何检查不代表表演自然。 · Check still frames and motion separately. Geometry alone cannot establish expressive quality.

[↑ 返回索引 · Index](#start)

<a id="p69"></a>

## P69　个人知识库搭建 · Personal knowledge base

[69　个人知识库搭建 · Personal knowledge base](project-69.md)

### 院校课程对读 · Course comparison

- [斯坦福大学 CS276 · Stanford CS276](https://web.stanford.edu/class/cs276/index.html)

- [斯坦福大学图书馆 · 研究元数据教学指南 / Stanford Libraries · Metadata teaching guide](https://guides.library.stanford.edu/research-metadata)<br>
  用描述数据的信息支持发现、理解和长期保存。 · Document data so others can discover, interpret and preserve them.

- [麻省理工学院 · 数据管理工作坊 / MIT · Data management workshops](https://ocw.mit.edu/courses/res-str-002-data-management-spring-2016/pages/workshop-materials/)<br>
  把文件整理当成交接练习。交给同伴同名的两个版本，看哪项元数据能消除歧义。 · Treat file organisation as a handover. Give a peer identically named versions and see which metadata disambiguates them.

把检索课的相关性评估与图书馆元数据规范结合。先手工标记能回答问题的段落，再比较标题检索和全文检索，分别验收召回与引用。

Connect retrieval evaluation to library metadata. Mark answer passages by hand and compare title and full-text search. Check recall and citation separately.

### 主读、实验设计与局限 · Study, application and limits

[The Bottleneck Is Retrieval, Not Reading: Diagnosing Evidence-Based Generation with RAG for Long Context Question Answering](https://arxiv.org/abs/2610.26951) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2610.26951)

逐行证据研究要求回答能追到具体原文。对漏答题先提供正确段落再测，区分没找到和读错。正文相似不能保证版本正确。

Line-level evidence work demands traceable answers. Supply the correct passage on a missed item to separate retrieval and reading. Similar text does not establish version identity.

**课堂验证 · Classroom check**　新版删掉旧版第 3 段的结论 · Revision removes a claim from paragraph three

同名文档之间段号会漂移。版本和段落必须一起定位才能复核引用。 · Paragraph numbers drift across editions. Citations need both a version and a location.

### 延伸阅读 · Further reading

- [R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10) · [GDP.pdf: Benchmarking Grounded Multimodal Reasoning over Professional PDF Documents](https://arxiv.org/abs/2607.11192) · 2026<br>
  提交答案和可定位的页内证据。难例集的错误比例不能充当日常差错率。 · Submit answers with page evidence. A challenge set cannot estimate everyday error rates.

- [R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39) · [Soft Contamination Means Benchmarks Test Shallow Generalization](https://arxiv.org/abs/2602.12413) · 2026<br>
  将同源变体放在同一数据划分内。换措辞并不自动构成独立测试。 · Group related variants in the same split. Rewording alone cannot ensure independence.

- [R54 法律引文 · Legal citations](STUDIO-RESEARCH.md#r54) · [LegalCiteBench: Evaluating Citation Reliability in Legal Language Models](https://arxiv.org/abs/2605.10186) · 2026<br>
  回到实际原文确认版本和适用范围。找到相似引文无法决定个案适用。 · Check the source version and scope. A similar citation cannot establish legal applicability.

[↑ 返回索引 · Index](#start)

<a id="p70"></a>

## P70　企业数字化系统 · Enterprise systems

[70　企业数字化系统 · Enterprise systems](project-70.md)

### 院校课程对读 · Course comparison

- [麻省理工斯隆学院 IT 与业务转型 · MIT Sloan IT and Business Transformation](https://ocw.mit.edu/courses/15-598-it-and-business-transformation-spring-2003/pages/readings/)

- [麻省理工学院 · 项目管理课表 / MIT · Project management calendar](https://ocw.mit.edu/courses/1-040-project-management-spring-2004/pages/calendar/)<br>
  课表从确定性排程推进到概率排程，再涉及风险与质量监控。 · Deterministic and probabilistic scheduling lead into risk and quality monitoring.

- [宾夕法尼亚大学沃顿商学院 · 财务会计导论 / Wharton, University of Pennsylvania · Financial accounting](https://www.coursera.org/learn/wharton-accounting/)<br>
  从财务报表与披露理解会计记录如何支持分析。 · Trace how reporting and disclosures support analysis of financial statements.

从流程再造案例找出重复录入，再按项目管理课标依赖。每取消一个人工环节，都写清由谁接手原来的核对责任。

Find duplicate entry in transformation cases and map dependencies. For every manual step removed, assign its old verification duty.

### 主读、实验设计与局限 · Study, application and limits

[ERPBench: A State-Grounded Evaluation Paradigm for Computer-Use Agents in Enterprise Software](https://arxiv.org/abs/2609.17885) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2609.17885)

ERPBench 将企业任务的结果追到持久业务状态。完成一次审批后核对关联单据和汇总，模拟企业记录不能证明真实内控有效。

ERPBench checks persistent business state. After approval, inspect linked records and totals. Simulated records cannot establish real control effectiveness.

**课堂验证 · Classroom check**　收货单 B 被导入两遍 · Receipt B is imported twice

相同数量也可能来自不同批次。以单号和行号核对，才不会漏记正常分批到货。 · Different deliveries can have equal quantities. Receipt and line IDs protect legitimate splits.

### 延伸阅读 · Further reading

- [R21 协作痕迹 · Collaboration traces](STUDIO-RESEARCH.md#r21) · [Teams without teams: a trace-based method for measuring team-like organization](https://arxiv.org/abs/2610.13529) · 2026<br>
  补记未上线的交接。发言次数不足以衡量个人贡献。 · Include offline handoffs. Message counts cannot measure individual contribution.

- [R53 财表与规则 · Financial rules](STUDIO-RESEARCH.md#r53) · [FinRule-Bench: A Benchmark for Joint Reasoning over Financial Tables and Principles](https://arxiv.org/abs/2603.11339) · 2026<br>
  保留合规样本和人为改错样本。学术基准不能代替审计意见。 · Keep a conforming example beside a seeded error. Benchmark scores cannot stand in for an audit.

- [R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40) · [Incident-Arena: Getting agents to the last nine of reliability](https://arxiv.org/abs/2610.00648) · 2026<br>
  仅分析脱敏复盘，区分收到告警和恢复服务。受控情境无法保证线上可用性。 · Use redacted postmortems to distinguish notification from service restoration. Controlled tasks cannot certify production availability.

[↑ 返回索引 · Index](#start)

<a id="p71"></a>

## P71　电商独立站搭建 · E-commerce storefronts

[71　电商独立站搭建 · E-commerce storefronts](project-71.md)

### 院校课程对读 · Course comparison

- [宾夕法尼亚大学沃顿商学院数字营销与电商 · Wharton digital marketing and e-commerce](https://executiveeducation.wharton.upenn.edu/for-individuals/all-programs/fundamentals-of-digital-marketing-social-media-and-e-commerce/)

- [哈佛商学院在线课程 · 数字营销战略 / Harvard Business School Online · Digital marketing strategy](https://online.hbs.edu/courses/digital-marketing-strategy)<br>
  把目标、受众、价值主张和衡量指标放在同一决策中。 · Connect objectives, audiences, value propositions and measures.

- [麻省理工学院 MITx · 供应链微硕士课程体系 / MITx · Supply Chain Management MicroMasters](https://micromasters.mit.edu/scm/)<br>
  将分析、基本原理、供应链设计与动态变化组织为连续课程。 · The sequence connects analytics, fundamentals, supply chain design and dynamics.

从电商课程的顾客旅程进入供应链。商品页上的每条交付承诺都要能找到库存状态、订单事件和负责答复的人。

Follow the customer journey into supply. Each delivery claim needs a stock state, order event and response owner.

### 主读、实验设计与局限 · Study, application and limits

[AgenticShop: Benchmarking Agentic Product Curation for Personalized Web Shopping](https://arxiv.org/abs/2602.12315) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2602.12315)

AgenticShop 研究多来源选品。让两名买家分别限定尺寸和交期，保存被排除商品的依据。比较成功无法证明真实订单能够履约。

AgenticShop studies curation across sources. Vary size and delivery requirements and record exclusions. A comparison cannot establish fulfilment.

**课堂验证 · Classroom check**　实付 80 后退款 20，暂未收回实物 · Refund 20 on 80 paid before goods return

资金和实物的移动时间不同。用退款自动补库存会承诺尚未取回的商品。 · Money and goods move at different times. Restocking on refund can promise unavailable stock.

### 延伸阅读 · Further reading

- [R32 购物需求遗漏 · Missing shopping constraints](STUDIO-RESEARCH.md#r32) · [EComAgentBench: Benchmarking Shopping Agents on Long-Horizon Tasks with Distributed Hidden Intent](https://arxiv.org/abs/2606.17698) · 2026<br>
  列出每个条件来自哪里。基准商品资料不能验证实时库存与退换政策。 · Trace each requirement. Benchmark records cannot establish live stock or returns.

- [R36 库存动态 · Inventory dynamics](STUDIO-RESEARCH.md#r36) · [ISOMORPH: A Supply Chain Digital Twin for Simulation, Dataset Generation, and Forecasting Benchmarks](https://arxiv.org/abs/2605.12768) · 2026<br>
  为相同需求改变到货时点。模型轨迹不代表供应商实际承诺。 · Shift arrival timing under fixed demand. Simulated paths cannot guarantee supplier delivery.

- [R67 新鲜度信息 · Freshness information](STUDIO-RESEARCH.md#r67) · [Digital Traceability and Contract Coordination for Sustainable Agri-Food Supply Chains](https://www.mdpi.com/2071-1050/18/4/2066) · 2026<br>
  区分有记录和记录真实。模型结论依赖假设，无法认证具体批次。 · Distinguish logging from truth. A model cannot certify an individual lot.

- [R62 评论与偏好 · Review histories](STUDIO-RESEARCH.md#r62) · [Your Reviews Replicate You: LLM-Based Agents as Customer Digital Twins for Conjoint Analysis](https://arxiv.org/abs/2604.22756) · 2026<br>
  用虚构记录检查哪些偏好被漏掉。旧评价无法保证今天仍这样选择。 · Use fictional histories to find omissions. An earlier review cannot guarantee a current preference.

[↑ 返回索引 · Index](#start)

<a id="p72"></a>

## P72　个人品牌打造 · Personal branding

[72　个人品牌打造 · Personal branding](project-72.md)

### 院校课程对读 · Course comparison

- [宾夕法尼亚大学沃顿商学院 · 营销学导论 / Wharton, University of Pennsylvania · Marketing introduction](https://www.coursera.org/learn/wharton-marketing)<br>
  将品牌、以顾客为中心的思考和进入市场的选择联系起来。 · Connect branding, customer centricity and market entry choices.

- [哈佛大学职业中心 · 面试准备指南 / Harvard FAS · Interviewing guide](https://careerservices.fas.harvard.edu/resources/interviewing/)<br>
  从面试准备转到证据提取。对同一经历追问一次个人行动和一次可核对的结果。 · Turn interview preparation into evidence gathering. For one episode, probe for a personal action and a checkable outcome.

品牌定位确定想服务的人，面试课检验本人究竟贡献了什么。把个人简介中的每个能力词连到一个可展示的决定和一份获准公开的证据。

Use positioning to identify an audience and interview preparation to establish personal contribution. Tie each skill claim to a decision and shareable evidence.

### 主读、实验设计与局限 · Study, application and limits

[Real talk or posed shots? Unpacking GenZs reaction to candid vs curated brand posts on BeReal](https://www.sciencedirect.com/org/science/article/pii/S1450219426000022) · EuroMed Journal of Business · 2026 · [DOI](https://doi.org/10.1108/EMJB-09-2025-0340)

BeReal 研究比较随拍与策划图文以及产品涉入度。用同一案例改变呈现方式，分开记录理解和信任。年轻用户与特定平台限制了外推。

The BeReal study compares candid and curated posts across product involvement. Hold the case fixed and separate comprehension from trust. Audience and platform restrict transfer.

**课堂验证 · Classroom check**　一张团队成果图未获展示许可 · One team image lacks permission

客户看作品集是为了判断你能再次完成什么。把贡献和团队结果分开才可验证。 · Clients need to judge repeatable capabilities. Separate personal decisions from team outcomes.

### 延伸阅读 · Further reading

- [R30 广告披露 · Advertising disclosures](STUDIO-RESEARCH.md#r30) · [Is that your best effort? How AI-use disclosure in digital advertising affects perceived effort and engagement](https://www.sciencedirect.com/science/article/pii/S0148296326003899) · 2026<br>
  保留真实披露，分开评价创意与信息。互动程度无法证明信任和销量。 · Keep disclosures accurate and assess craft and information separately. Engagement cannot establish trust or sales.

- [R20 面试信息采集 · Interview elicitation](STUDIO-RESEARCH.md#r20) · [Voice AI in Firms: A Natural Field Experiment on Automated Job Interviews](https://arxiv.org/abs/2607.28222) · 2026<br>
  仅评估提问是否得到可核记录。不能据此推断某个应聘者的能力。 · Audit information elicitation only. No inference about an individual applicant follows.

- [R70 署名与新闻评价 · Authorship cues](STUDIO-RESEARCH.md#r70) · [Beyond Uniform Machine Heuristics: Multidimensional Audience Evaluations of AI-Labeled News](https://www.mdpi.com/2673-5172/7/2/115) · 2026<br>
  课堂样稿先隐去署名再讨论。可信度评分并不核实事实，真实发布要保留准确署名。 · Review classroom copies blind before discussion. Credibility ratings cannot verify facts. Keep real credits accurate.

[↑ 返回索引 · Index](#start)

<a id="p73"></a>

## P73　自媒体账号运营 · Creator channels

[73　自媒体账号运营 · Creator channels](project-73.md)

### 院校课程对读 · Course comparison

- [科罗拉多大学博尔德分校 · 社交媒体内容与策略 / University of Colorado Boulder · Social media content and strategy](https://www.coursera.org/learn/social-media-content-and-strategy/)<br>
  围绕目标受众调整不同平台上的图像和措辞，并考虑受众互动。 · Adapt images and language to platform audiences and consider their engagement.

- [哥伦比亚大学新闻学院 · 多媒体报道课程 / Columbia Journalism School · Multimedia journalism](https://journalism.columbia.edu/multimedia-journalism)<br>
  影像课把选题、采访和能连成段落的现场镜头放在一起训练。 · Video classes connect story selection, interviews and sequences shot in the field.

把科罗拉多大学的受众策略与新闻采编结合。每期保留证据底稿，分开做平台表达和事实复核，避免标题在改写时放大结论。

Pair audience strategy with reporting. Preserve source notes for each post and review platform phrasing separately from factual scope.

### 主读、实验设计与局限 · Study, application and limits

[Career Advice, Norms, and Aspirations on Social Media: A Qualitative Content Analysis of Short-Form TikTok Videos](https://doi.org/10.1145/3857841) · ACM Transactions on Social Computing · 2026

职业建议短视频研究使用质性内容分析。给样稿标记具体经验、普遍化主张和隐含前提，编码只能描述内容，不能证明建议有效。

A qualitative study analyses short career-advice videos. Code personal experience, general claims and assumptions. Descriptive codes cannot establish effectiveness.

**课堂验证 · Classroom check**　旧文指向的南门周末停用 · The south gate closes on weekends

读者可能经截图或旧链接进入。只改最新一篇会保留过期入口。 · Old links and screenshots circulate. Revising only the newest issue leaves obsolete directions in use.

### 延伸阅读 · Further reading

- [R31 平台与好奇心 · Curiosity by design](STUDIO-RESEARCH.md#r31) · [Can Platform Design Encourage Curiosity? Evidence from an Independent Social Media Experiment](https://arxiv.org/abs/2601.16040) · 2026<br>
  对话质量与点击数分别计量。短时研究平台不同于长期经营的真实社群。 · Separate conversation quality from clicks. A short controlled platform differs from a continuing community.

- [R02 地方新闻编辑室 · Local reporting](STUDIO-RESEARCH.md#r02) · [They Think AI Can Do More Than It Actually Can: Practices, Challenges, & Opportunities of AI-Supported Reporting In Local Journalism](https://arxiv.org/abs/2602.22887) · 2026<br>
  区分已经查到的事实与想让工具查的线索。愿望清单不能验证报道。 · Separate verified facts from leads a tool might pursue. Aspirations cannot verify a report.

- [R70 署名与新闻评价 · Authorship cues](STUDIO-RESEARCH.md#r70) · [Beyond Uniform Machine Heuristics: Multidimensional Audience Evaluations of AI-Labeled News](https://www.mdpi.com/2673-5172/7/2/115) · 2026<br>
  课堂样稿先隐去署名再讨论。可信度评分并不核实事实，真实发布要保留准确署名。 · Review classroom copies blind before discussion. Credibility ratings cannot verify facts. Keep real credits accurate.

[↑ 返回索引 · Index](#start)

<a id="p74"></a>

## P74　YouTube 频道搭建与运营 · YouTube channel production

[74　YouTube 频道搭建与运营 · YouTube channel production](project-74.md)

### 院校课程对读 · Course comparison

- [南加州大学数字媒体暑期项目 · USC Pre-College Digital Media](https://precollege.usc.edu/summer-programs/storytelling-in-the-digital-age/)

- [哥伦比亚大学新闻学院 · 多媒体报道课程 / Columbia Journalism School · Multimedia journalism](https://journalism.columbia.edu/multimedia-journalism)<br>
  影像课把选题、采访和能连成段落的现场镜头放在一起训练。 · Video classes connect story selection, interviews and sequences shot in the field.

- [科罗拉多大学博尔德分校 · 社交媒体内容与策略 / University of Colorado Boulder · Social media content and strategy](https://www.coursera.org/learn/social-media-content-and-strategy/)<br>
  围绕目标受众调整不同平台上的图像和措辞，并考虑受众互动。 · Adapt images and language to platform audiences and consider their engagement.

把数字故事练习改成三集连续节目。借哥大报道课的镜头序列，检查每张缩略图承诺的内容能否在片内定位。

Build a three-episode sequence. Use Columbia’s reporting sequences to locate every thumbnail promise inside the episode.

### 主读、实验设计与局限 · Study, application and limits

[Separating Clicks from Baits: Using Large Language Models to Detect Misleading YouTube Thumbnails](https://arxiv.org/abs/2607.23739) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2607.23739)

误导性缩略图研究整理了来自八国的 2,843 条视频。逐项匹配缩略图、标题、实际片段。研究样本中的比例不能当作整个平台的发生率。

A misleading-thumbnail study collects 2,843 videos from eight countries. Match image, title and clip. Sample composition does not estimate platform prevalence.

**课堂验证 · Classroom check**　封面写“完整修复”，画面只拍到清理 · Cover promises full restoration but footage shows cleaning

点击只能说明入口有吸引力。把承诺连到时码才能查出观众是否得到预期内容。 · Clicks show attraction. A promise mapped to timecodes reveals whether the episode delivers.

### 延伸阅读 · Further reading

- [R31 平台与好奇心 · Curiosity by design](STUDIO-RESEARCH.md#r31) · [Can Platform Design Encourage Curiosity? Evidence from an Independent Social Media Experiment](https://arxiv.org/abs/2601.16040) · 2026<br>
  对话质量与点击数分别计量。短时研究平台不同于长期经营的真实社群。 · Separate conversation quality from clicks. A short controlled platform differs from a continuing community.

- [R13 视频编辑保真 · Video fidelity](STUDIO-RESEARCH.md#r13) · [V2V-Bench: A Comprehensive Benchmark for Video-to-Video Generation Evaluation](https://arxiv.org/abs/2606.05665) · 2026<br>
  同时检查指定变化和未要求改变的背景。基准排名随任务权重而变。 · Inspect both intended change and untouched context. Rank depends on task weighting.

- [R70 署名与新闻评价 · Authorship cues](STUDIO-RESEARCH.md#r70) · [Beyond Uniform Machine Heuristics: Multidimensional Audience Evaluations of AI-Labeled News](https://www.mdpi.com/2673-5172/7/2/115) · 2026<br>
  课堂样稿先隐去署名再讨论。可信度评分并不核实事实，真实发布要保留准确署名。 · Review classroom copies blind before discussion. Credibility ratings cannot verify facts. Keep real credits accurate.

[↑ 返回索引 · Index](#start)

<a id="p75"></a>

## P75　短视频完整制作 · Short-form video

[75　短视频完整制作 · Short-form video](project-75.md)

### 院校课程对读 · Course comparison

- [麻省理工学院 · 影像入门剪辑作业 / MIT · Introductory video editing](https://ocw.mit.edu/courses/4-351-introduction-to-video-spring-2004/pages/assignments/)<br>
  对已有抽象素材重新剪辑，通过节奏和连接改变意义。 · Re-edit existing abstract footage to explore how rhythm and connections change meaning.

- [纽约大学帝势艺术学院 · 开放艺术课程目录 / NYU Tisch · Open Arts course catalogue](https://tisch.nyu.edu/open-arts/OA_Courses_AcademicYear.html)<br>
  从改编与剪辑两种训练比较同一情节。先标出叙事信息，再查剪辑是否改变首次揭示的时点。 · Compare adaptation with editing. Mark a story fact, then check whether a cut moves the moment the audience first learns it.

将麻省理工重新剪辑作业和纽约大学改编练习结合。用同一批画面分别解释步骤和讲述人物，检查重排后事实关系。

Combine MIT re-editing with NYU adaptation. Cut one set of images into a tutorial and a portrait and check factual relationships.

### 主读、实验设计与局限 · Study, application and limits

[MEDit-Bench: A Dataset for Evaluating Message-Driven Narrative Video Editing](https://arxiv.org/abs/2607.25300) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2607.25300)

MEDit-Bench 为同一素材配多种叙事目的和专业剪辑。先写本片要观众带走什么，再评选镜头。相似度指标未必代表表达准确。

MEDit-Bench pairs footage with multiple messages and professional edits. Define the takeaway before shot selection. Similarity may miss communicative accuracy.

**课堂验证 · Classroom check**　第 8 秒手指挡住折痕 · A finger covers the crease at second eight

动作剪得流畅也可能丢掉决定方向的一帧。可复做性比节奏本身更能说明示范是否有效。 · Smooth editing can remove the decisive frame. Reproduction tests instructional value.

### 延伸阅读 · Further reading

- [R13 视频编辑保真 · Video fidelity](STUDIO-RESEARCH.md#r13) · [V2V-Bench: A Comprehensive Benchmark for Video-to-Video Generation Evaluation](https://arxiv.org/abs/2606.05665) · 2026<br>
  同时检查指定变化和未要求改变的背景。基准排名随任务权重而变。 · Inspect both intended change and untouched context. Rank depends on task weighting.

- [R15 创作接力 · Creative handoffs](STUDIO-RESEARCH.md#r15) · [What Is the Role for Humans in Creative Writing? Creativity and Diversity in Human-AI Collaboration](https://arxiv.org/abs/2610.37916) · 2026<br>
  分别比较故事结构和表面措辞。短篇接力的结论不能直接推广到长篇独著。 · Compare structure and diction separately. A writing chain differs from a solo novel.

- [R65 修图顺序 · Retouching sequences](STUDIO-RESEARCH.md#r65) · [MonetGPT: Solving Puzzles Enhances MLLMs' Image Retouching Skills](https://arxiv.org/abs/2505.06176) · 2025<br>
  保留中间版本逐步回看。第一眼偏好不能取代原始内容核对。 · Retain intermediate states. Visual preference cannot replace checking the original.

[↑ 返回索引 · Index](#start)

<a id="p76"></a>

## P76　电影与短片完整制作 · Film and short production

[76　电影与短片完整制作 · Film and short production](project-76.md)

### 院校课程对读 · Course comparison

- [纽约大学帝势艺术学院电影与电视 · NYU Tisch Film and TV](https://tisch.nyu.edu/film-tv/course-offering/areas.html)

- [麻省理工学院 · 剧场灯光设计 / MIT · Lighting design for the theatre](https://ocw.mit.edu/courses/21m-734-lighting-design-for-the-theatre-fall-2003/)<br>
  从工具的使用过渡到完整设计中使用什么、如何使用以及放在哪里。 · Connect technical familiarity with decisions about how and where to use tools in a final design.

- [麻省理工学院 · 影像入门剪辑作业 / MIT · Introductory video editing](https://ocw.mit.edu/courses/4-351-introduction-to-video-spring-2004/pages/assignments/)<br>
  对已有抽象素材重新剪辑，通过节奏和连接改变意义。 · Re-edit existing abstract footage to explore how rhythm and connections change meaning.

导演训练关注表演与技术配合，剧场灯光课让机位之外的区域也有设计依据。排一场戏，先用走位决定光位和覆盖范围。

Connect direction and performance to stage lighting. Block a scene before choosing light placement and camera coverage.

### 主读、实验设计与局限 · Study, application and limits

[CANVAS: Continuity-Aware Narratives via Visual Agentic Storyboarding](https://arxiv.org/abs/2604.13452) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2604.13452)

CANVAS 用人物与背景锚点规划连续叙事。给每个切点标道具归属和人物位置，画面一致仍可能缺少情节动机。

CANVAS plans continuity through characters and background anchors. Mark prop ownership and positions at each cut. Consistency alone cannot motivate a scene.

**课堂验证 · Classroom check**　全景中右手握钥匙，特写中换成左手 · The key jumps from right in the wide to left in close-up

物件归属承载剧情。无因的换手会让观众误以为交接已经发生。 · Possession carries story information. An unexplained switch can suggest the handover already happened.

### 延伸阅读 · Further reading

- [R13 视频编辑保真 · Video fidelity](STUDIO-RESEARCH.md#r13) · [V2V-Bench: A Comprehensive Benchmark for Video-to-Video Generation Evaluation](https://arxiv.org/abs/2606.05665) · 2026<br>
  同时检查指定变化和未要求改变的背景。基准排名随任务权重而变。 · Inspect both intended change and untouched context. Rank depends on task weighting.

- [R19 叙事展览 · Narrative exhibitions](STUDIO-RESEARCH.md#r19) · [From boundaries to bindings. Reframing sound-driven design in narrative exhibitions](https://dl.designresearchsociety.org/drs-conference-papers/drs2026/researchpapers/404) · 2026<br>
  绘出提示先后与空间位置。展陈设计的讨论不能证明每位观众的感受相同。 · Map timing and space. An exhibition account cannot establish a uniform visitor response.

- [R69 展览氛围 · Exhibition atmosphere](STUDIO-RESEARCH.md#r69) · [The Atmospheric Jukebox - A sonic boundary object for multi-sensory exhibition design](https://dl.designresearchsociety.org/drs-conference-papers/drs2026/researchpapers/504) · 2026<br>
  用时间轴写出观众在各位置可能注意到的线索。团队共识仍需观众验证。 · Map cues by time and location. Team agreement still needs an audience test.

- [R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16) · [FrontierAnimation: Benchmarking the Limits of Coding Agents on Complex 2D and 3D Animation Tasks](https://arxiv.org/abs/2612.33372) · 2026<br>
  停帧和连续运动分别验收。通过几何检查不代表表演自然。 · Check still frames and motion separately. Geometry alone cannot establish expressive quality.

[↑ 返回索引 · Index](#start)

<a id="p77"></a>

## P77　动画与动漫完整制作 · Animation production

[77　动画与动漫完整制作 · Animation production](project-77.md)

### 院校课程对读 · Course comparison

- [加州艺术学院角色动画本科 · CalArts Character Animation BFA](https://calarts.edu/academics/programs-and-degrees/bfa-character-animation)

- [卡内基梅隆大学 · 计算机图形学 / Carnegie Mellon · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)<br>
  把空间变换、几何、渲染和动画与实际实现结合。 · Link spatial transformations, geometry, rendering and animation to implementation.

- [麻省理工学院 · 游戏设计方法 / MIT · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)<br>
  学生将构思发展到可操作的原型。 · Students take a design concept through to a playable prototype.

角色动画项目要求独立短片。借卡内基梅隆的几何与运动训练，先用剪影读出动作，再核关节、接触和时间，最后做细化。

Start from an individual animated short and use CMU geometry and motion to test silhouette, joints, contact and timing before polish.

### 主读、实验设计与局限 · Study, application and limits

[AnimationBench: Are Video Models Good at Character-Centric Animation?](https://arxiv.org/abs/2604.15299) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2604.15299)

AnimationBench 将角色动画和写实视频评价区分。用同一角色检查夸张动作前后身份是否稳定。动作幅度大并不自动表示角色变形出错。

AnimationBench distinguishes character animation from realism. Test identity across an exaggerated action. Large motion alone does not establish a defect.

**课堂验证 · Classroom check**　支撑脚在离地前连续漂移三帧 · The planted foot drifts for three frames before takeoff

镜头也可能在动。用地面坐标能区分滑步和摄影机运动，同时保留身体蓄力。 · A moving camera changes screen positions. Ground-relative checks isolate sliding while preserving anticipation.

### 延伸阅读 · Further reading

- [R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16) · [FrontierAnimation: Benchmarking the Limits of Coding Agents on Complex 2D and 3D Animation Tasks](https://arxiv.org/abs/2612.33372) · 2026<br>
  停帧和连续运动分别验收。通过几何检查不代表表演自然。 · Check still frames and motion separately. Geometry alone cannot establish expressive quality.

- [R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41) · [MATE-CAD: Mechanical Assembly Testing and Evaluation for CAD Generation](https://arxiv.org/abs/2612.24648) · 2026<br>
  核对连接表与外观图。渲染正确无法证明装配或承载合格。 · Compare connection records with renders. Appearance cannot establish fit or structural suitability.

- [R15 创作接力 · Creative handoffs](STUDIO-RESEARCH.md#r15) · [What Is the Role for Humans in Creative Writing? Creativity and Diversity in Human-AI Collaboration](https://arxiv.org/abs/2610.37916) · 2026<br>
  分别比较故事结构和表面措辞。短篇接力的结论不能直接推广到长篇独著。 · Compare structure and diction separately. A writing chain differs from a solo novel.

[↑ 返回索引 · Index](#start)

<a id="p78"></a>

## P78　小说创作与出版 · Novel writing and publishing

[78　小说创作与出版 · Novel writing and publishing](project-78.md)

### 院校课程对读 · Course comparison

- [斯坦福大学继续教育小说写作项目 · Stanford Continuing Studies Novel Writing](https://continuingstudies.stanford.edu/writing-certificate/novel-curriculum)

- [英国开放大学 · 小说创作入门 / The Open University · Start writing fiction](https://www.open.edu/openlearn/history-the-arts/creative-writing/start-writing-fiction)<br>
  观察作者如何塑造人物与场景，再练习创作。 · Examine how writers construct characters and settings, then practise those choices.

- [哈佛学院写作中心 · 反方论证指南 / Harvard College Writing Center · Writing guide](https://writingcenter.fas.harvard.edu/counterargument)<br>
  从合理读者可能不同意的地方出发，检验作者的论据与推理。 · Anticipate where a reasonable reader could disagree and examine the supporting argument.

将连续工作坊拆成初稿、同伴阅读和重写。借反方论证方法找一位无法相信转折的读者，保留促成修订的原句。

Stage the workshop sequence as draft, peer reading and rewrite. Use counterargument to elicit disbelief at a turning point and preserve the passage that triggered revision.

### 主读、实验设计与局限 · Study, application and limits

[From Personas to Plot: Character-Grounded Multi-Agent Story Generation for Long-Form Narratives](https://arxiv.org/abs/2607.00918) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2607.00918)

MAGNET 以人物目标组织长篇情节。给关键行动标明人物当时知道的事。模型组织的一致性不能判定作者声音是否独特。

MAGNET organises longer narratives around character goals. Mark what was known at each choice. Model consistency cannot assess authorial voice.

**课堂验证 · Classroom check**　读者比误收者早一章知道寄件人 · The reader learns the sender one chapter early

悬念可以来自读者与角色的信息差。角色行动仍须由当时可知的事实支持。 · Information gaps create suspense. A character’s actions must still follow from available knowledge.

### 延伸阅读 · Further reading

- [R15 创作接力 · Creative handoffs](STUDIO-RESEARCH.md#r15) · [What Is the Role for Humans in Creative Writing? Creativity and Diversity in Human-AI Collaboration](https://arxiv.org/abs/2610.37916) · 2026<br>
  分别比较故事结构和表面措辞。短篇接力的结论不能直接推广到长篇独著。 · Compare structure and diction separately. A writing chain differs from a solo novel.

- [R64 教师作业归因 · Teaching portfolios](STUDIO-RESEARCH.md#r64) · [Assessment of Pre-Service Teachers in Higher Education: Process-Product Evidence Under Generative AI](https://arxiv.org/abs/2612.10710) · 2026<br>
  附一份关键修改记录。小样本只能提示应查什么，不能估计普遍比例。 · Attach one consequential revision. Cases suggest what to inspect without estimating prevalence.

- [R25 文化负载词 · Cultural translation](STUDIO-RESEARCH.md#r25) · [Culture-Aware Machine Translation in Large Language Models: Benchmarking and Investigation](https://aclanthology.org/2026.acl-long.1367/) · 2026<br>
  区分意思、语域与文化提示。文学翻译结果不直接适用于合同或口译。 · Separate sense, register and cultural cues. Literary results need fresh checks for contracts or interpreting.

[↑ 返回索引 · Index](#start)

<a id="p79"></a>

## P79　电子书制作与发行 · E-book production

[79　电子书制作与发行 · E-book production](project-79.md)

### 院校课程对读 · Course comparison

- [纽约大学专业研究学院数字出版格式 · NYU SPS Digital Formats](https://www.sps.nyu.edu/courses/PUBB1-GC3450-digital-formats-audio-podcasts-and-ebooks.html)

- [华盛顿大学 · 无障碍计算课程 / University of Washington · Accessibility syllabus](https://courses.cs.washington.edu/courses/cse493e/24au/)<br>
  把应用可达性、残障体验与计算技术设计结合起来。 · Bring accessible applications and disability perspectives into computing design.

- [斯坦福大学图书馆 · 研究元数据教学指南 / Stanford Libraries · Metadata teaching guide](https://guides.library.stanford.edu/research-metadata)<br>
  用描述数据的信息支持发现、理解和长期保存。 · Document data so others can discover, interpret and preserve them.

将出版格式与无障碍走查结合。同一章分别用目录、连续阅读和脚注回跳三条路径进入，比较内容顺序与定位。

Combine format study with accessibility walkthroughs. Read a chapter by contents, sequential navigation and note return. Compare order and location.

### 主读、实验设计与局限 · Study, application and limits

[Enhancing eBook Accessibility: Exploring 2D Tactile Displays for Blind and Low-Vision Readers](https://doi.org/10.1145/3733155.3733213) · Proceedings of the 18th ACM International Conference on PErvasive Technologies Related to Assistive Environments · 2025

触觉电子书研究探索盲人及低视力读者的空间导航。保留结构地标，并分别测试定位与回到原位。特定设备的观察不能涵盖所有读屏软件。

Tactile eBook research explores spatial access for blind and low-vision readers. Retain landmarks and test finding and returning. Device-specific observations cannot cover every reader.

**课堂验证 · Classroom check**　字号加倍后第二篇脚注回错段落 · A note returns to the wrong paragraph at double type size

重排会改变页码。语义位置比固定页数更适合定位同一句话。 · Reflow changes page breaks. Semantic locations survive changes in pagination.

### 延伸阅读 · Further reading

- [R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56) · [ADCanvas: Accessible and Conversational Audio Description Authoring for Blind and Low Vision Creators](https://arxiv.org/abs/2602.07266) · 2026<br>
  连同修改和撤回一起走查。仅提供替代文字无法证明整个流程可操作。 · Test revision and undo as well. A text alternative cannot demonstrate full workflow access.

- [R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10) · [GDP.pdf: Benchmarking Grounded Multimodal Reasoning over Professional PDF Documents](https://arxiv.org/abs/2607.11192) · 2026<br>
  提交答案和可定位的页内证据。难例集的错误比例不能充当日常差错率。 · Submit answers with page evidence. A challenge set cannot estimate everyday error rates.

- [R25 文化负载词 · Cultural translation](STUDIO-RESEARCH.md#r25) · [Culture-Aware Machine Translation in Large Language Models: Benchmarking and Investigation](https://aclanthology.org/2026.acl-long.1367/) · 2026<br>
  区分意思、语域与文化提示。文学翻译结果不直接适用于合同或口译。 · Separate sense, register and cultural cues. Literary results need fresh checks for contracts or interpreting.

[↑ 返回索引 · Index](#start)

<a id="p80"></a>

## P80　在线课程制作与销售 · Online course production and sales

[80　在线课程制作与销售 · Online course production and sales](project-80.md)

### 院校课程对读 · Course comparison

- [康奈尔大学在线教学工具选择 · Cornell online teaching tools](https://teaching.cornell.edu/teaching-resources/online-teaching/selecting-online-teaching-tools)

- [康奈尔大学教学创新中心 · 课程设计指南 / Cornell Center for Teaching Innovation · Course design guide](https://teaching.cornell.edu/teaching-resources/preparing-teach/designing-your-course)<br>
  先明确学习成果，再决定用什么评估学习。 · Set outcomes before deciding how to assess learning.

- [哈佛学院写作中心 · 反方论证指南 / Harvard College Writing Center · Writing guide](https://writingcenter.fas.harvard.edu/counterargument)<br>
  从合理读者可能不同意的地方出发，检验作者的论据与推理。 · Anticipate where a reasonable reader could disagree and examine the supporting argument.

先写学生能独立完成的行为，再选视频、练习或讨论工具。用反例测试评分量规能否识别答对但理由错误的作业。

Define independent performance before selecting tools. Test the rubric with a correct answer backed by incorrect reasoning.

### 主读、实验设计与局限 · Study, application and limits

[Course-embedded AI-augmented teaching is associated with engagement and performance in software education](https://www.nature.com/articles/s41598-026-75845-x) · Scientific Reports · 2026 · [DOI](https://doi.org/10.1038/s41598-026-75845-x)

Python 课程准实验比较两个完整班级，考察参与和表现。另留一题延迟独立作答。原有班级差异限制因果推断。

A Python-course quasi-experiment compares intact classes on participation and performance. Add a delayed individual item. Baseline class differences limit causal inference.

**课堂验证 · Classroom check**　学生会背规则，却误读一张陌生柱形图 · A learner recalls a rule yet misreads a fresh bar chart

撤掉提示才能看见独立迁移。完课次数无法区分记住例图和能解释新图。 · Removing cues tests transfer. Completion records cannot separate memory for a slide from fresh interpretation.

### 延伸阅读 · Further reading

- [R04 即时学习 · Immediate learning](STUDIO-RESEARCH.md#r04) · [AI tutoring outperforms in-class active learning: an RCT introducing a novel research-based design in an authentic educational setting](https://www.nature.com/articles/s41598-025-97652-6) · 2025<br>
  加一道延迟迁移题。原任务的增益不能保证跨学科长期保持。 · Add a delayed transfer task. Retention across disciplines remains open.

- [R08 提问能力与成绩 · Prompting versus attainment](STUDIO-RESEARCH.md#r08) · [Bridging GenAI policy and practice: Brief instruction improves learning-oriented prompting in an introductory programming course](https://arxiv.org/abs/2602.16033) · 2026<br>
  另做一道不给 AI 的迁移题。能写好提示与能独立完成任务要分开测。 · Test independent transfer without AI separately from prompt quality.

- [R26 教师修订 · Teacher revisions](STUDIO-RESEARCH.md#r26) · [Understanding Teacher Revisions of Large Language Model-Generated Feedback](https://arxiv.org/abs/2603.27806) · 2026<br>
  保留修改前后的具体句子。被教师改过不代表学生已经学会。 · Keep the exact edits. Teacher revision alone cannot establish learning.

- [R64 教师作业归因 · Teaching portfolios](STUDIO-RESEARCH.md#r64) · [Assessment of Pre-Service Teachers in Higher Education: Process-Product Evidence Under Generative AI](https://arxiv.org/abs/2612.10710) · 2026<br>
  附一份关键修改记录。小样本只能提示应查什么，不能估计普遍比例。 · Attach one consequential revision. Cases suggest what to inspect without estimating prevalence.

[↑ 返回索引 · Index](#start)

<a id="p81"></a>

## P81　创业项目落地 · Startup launch

[81　创业项目落地 · Startup launch](project-81.md)

### 院校课程对读 · Course comparison

- [麻省理工斯隆管理学院 · 创业课程作业 / MIT Sloan · Venture assignments](https://ocw.mit.edu/courses/15-390-new-enterprises-spring-2013/pages/assignments/)<br>
  先描述目标顾客和价值主张，后续作业单独分析如何获得顾客。 · Assignments distinguish a target customer and value proposition from customer acquisition.

- [宾夕法尼亚大学沃顿商学院 · 营销学导论 / Wharton, University of Pennsylvania · Marketing introduction](https://www.coursera.org/learn/wharton-marketing)<br>
  将品牌、以顾客为中心的思考和进入市场的选择联系起来。 · Connect branding, customer centricity and market entry choices.

把创业课的获客作业接到营销定位。用一份小额试点提议区分礼貌赞同、预约与实际付费。先写停项条件，避免看到结果才改门槛。

Connect customer acquisition to positioning. Use a pilot offer to separate compliments, bookings and payment. Set stop conditions before results.

### 主读、实验设计与局限 · Study, application and limits

[Competitive Exposure and Entrepreneurial Experimentation](https://www.nber.org/papers/w35172) · NBER Working Paper · 2026 · [DOI](https://doi.org/10.3386/w35172)

竞争暴露工作论文用模型分析试验、披露和竞争者准备。分开内部证据与公开卖点。模型依赖假设，无法预测具体竞争对手。

A working paper models tests, disclosure and rival preparation. Separate internal evidence from public claims. Model assumptions cannot predict a specific rival.

**课堂验证 · Classroom check**　三次预约只有两次完成，试点总成本 60 · Three bookings, two completions, total trial cost 60

未到场仍占用设备和人力。用完成量核算才会暴露空等成本。 · No-shows consume capacity. Completed loans reveal the cost of idle reservations.

### 延伸阅读 · Further reading

- [R05 平均值的盲点 · Heterogeneous outcomes](STUDIO-RESEARCH.md#r05) · [The Uneven Impact of Generative Artificial Intelligence on Entrepreneurial Performance: Evidence from a Field Experiment in Kenya](https://doi.org/10.1287/mnsc.2024.06909) · 2026<br>
  先列起点差异再读平均值。不要从组间差异给个体保证回报。 · Inspect starting conditions before averages. Group differences cannot guarantee individual returns.

- [R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73) · [Designing under uncertainty: How novices rationalize prototype choices before and after parallel testing](https://dl.designresearchsociety.org/drs-conference-papers/drs2026/researchpapers/588) · 2026<br>
  保存被放弃的版本及触发改动的证据。新手的理由不代表用户偏好。 · Keep a rejected option and evidence that prompted change. Novice reasoning cannot stand for user preference.

- [R33 谈判对象 · Negotiating counterpart](STUDIO-RESEARCH.md#r33) · [Do Humans Bargain Differently with AI? Evidence from Alternating-Offer Games](https://arxiv.org/abs/2608.01212) · 2026<br>
  同时标记谁出价和谁承担结果。实验室报价行为无法预测长期合作。 · Mark proposer and beneficiary separately. A lab game cannot predict a continuing partnership.

- [R62 评论与偏好 · Review histories](STUDIO-RESEARCH.md#r62) · [Your Reviews Replicate You: LLM-Based Agents as Customer Digital Twins for Conjoint Analysis](https://arxiv.org/abs/2604.22756) · 2026<br>
  用虚构记录检查哪些偏好被漏掉。旧评价无法保证今天仍这样选择。 · Use fictional histories to find omissions. An earlier review cannot guarantee a current preference.

[↑ 返回索引 · Index](#start)

<a id="p82"></a>

## P82　实体店开设与运营 · Physical retail

[82　实体店开设与运营 · Physical retail](project-82.md)

### 院校课程对读 · Course comparison

- [宾夕法尼亚大学沃顿商学院营销分析 · Wharton marketing analytics](https://executiveeducation.wharton.upenn.edu/for-individuals/all-programs/marketing-analytics-data-tools-and-techniques/)

- [康奈尔大学 · 特别活动管理课程 / Cornell University · Special events course](https://ecornell.cornell.edu/courses/hospitality-and-foodservice-management/adding-value-with-special-events/)<br>
  从特殊活动和常规餐饮经营的差异分析服务安排。 · Examine how special events differ from ordinary food and beverage operations.

- [麻省理工学院 · 城市设计现场观察课 / MIT · Urban design field observation](https://ocw.mit.edu/courses/11-328j-urban-design-skills-observing-interpreting-and-representing-the-city-fall-2004/)<br>
  用现场观察记录、分析和评价城市环境。 · Document, analyse and assess urban space through observation.

把顾客分析和现场服务连接起来。同一时段记录路过、进店、结账三个计数，再标注动线和活动日期。

Link customer analytics to service. Count passersby, entries and purchases over the same window and map paths and event dates.

### 主读、实验设计与局限 · Study, application and limits

[Proximity Dimensions and Retail Location Choice: Evidence from Urban Supermarkets in Tangier, Morocco](https://www.mdpi.com/2413-8851/10/4/181) · Urban Science · 2026 · [DOI](https://doi.org/10.3390/urbansci10040181)

丹吉尔超市选址研究讨论多维邻近性。将步行时间与主观便利分开问。城市样本和业态不同，不能照搬门店半径。

A Tangier supermarket study examines dimensions of proximity. Separate walking time and perceived convenience. A different city and format need local evidence.

**课堂验证 · Classroom check**　同一时段 100 人次路过，20 人次进店，含一人重入 · 100 passes, 20 entries, one repeat entry

人和人次是两种统计单位。分母没有去重时不能推算独立人群的转化率。 · People and events differ. A denominator of passes cannot yield conversion by unique person.

### 延伸阅读 · Further reading

- [R35 节庆记忆 · Festival memory](STUDIO-RESEARCH.md#r35) · [When memories generate loyalty: the perceived quality of Córdoba’s Courtyards Festival and its impact on visitors’ experiences and satisfaction](https://www.nature.com/articles/s41599-025-06415-1) · 2026<br>
  出口问卷与回访记录分开。自报意愿不能充当实际复访。 · Keep exit surveys separate from return records. Intentions cannot count as repeat visits.

- [R68 活动质量维度 · Event quality](STUDIO-RESEARCH.md#r68) · [Experience Dominates and Sustainability Surprises: Predictors of Visitor Loyalty at a River-Based Sport Tourism Event](https://www.mdpi.com/2071-1050/18/17/8934) · 2026<br>
  把流程、节目和体验感分开问。目的地赛事不同于日常门店。 · Ask separately about operations, programme and experience. A destination event differs from ordinary retail.

- [R57 街道实测与感知 · Street use and perception](STUDIO-RESEARCH.md#r57) · [Pedestrian Sidewalk Choice and Perceived Walkability: A Comparative Study of 3D Streetscapes on an Asymmetric Urban Street in Biskra, Algeria](https://www.mdpi.com/2673-8945/6/4/188) · 2026<br>
  分时段记录实际路径。单一街道的观察无法分离气候、遮阴和其他差异。 · Observe paths by time. One setting cannot isolate shade, weather and other differences.

[↑ 返回索引 · Index](#start)

<a id="p83"></a>

## P83　餐饮品牌搭建 · Food-service brand

[83　餐饮品牌搭建 · Food-service brand](project-83.md)

### 院校课程对读 · Course comparison

- [康奈尔大学餐饮菜单优化 · Cornell menu optimisation](https://ecornell.cornell.edu/courses/hospitality-and-foodservice-management/optimizing-your-food-and-beverage-menu/)

- [康奈尔大学 · 烹饪科学课程 / Cornell University · Culinary science](https://ecornell.cornell.edu/courses/food-and-plant-science/culinary-science-essentials/)<br>
  用科学原理解释食谱里的材料和处理方法。 · Use scientific principles to explain ingredients and process choices in recipes.

- [康奈尔大学 · 特别活动管理课程 / Cornell University · Special events course](https://ecornell.cornell.edu/courses/hospitality-and-foodservice-management/adding-value-with-special-events/)<br>
  从特殊活动和常规餐饮经营的差异分析服务安排。 · Examine how special events differ from ordinary food and beverage operations.

结合菜单价值分析、厨房记录和到店顺序。每道菜同时记录出品耗时、每份成本、余量和顾客是否看懂描述。

Combine menu analysis, kitchen records and service sequence. Track time, portion cost, surplus and customer comprehension per item.

### 主读、实验设计与局限 · Study, application and limits

[Synergy in messaging: A multi-component approach reduces food Waste in German cafeterias](https://doi.org/10.1016/j.resconrec.2025.108599) · Resources, Conservation and Recycling · 2026

德国食堂研究将近四万次餐盘观察与问卷结合，比较不同信息干预。分开记录餐盘剩余和备料损耗，场所差异限制了外推。

A German canteen study combines nearly 40,000 tray observations with surveys of messaging interventions. Separate plate waste and prep losses. Context limits transfer.

**课堂验证 · Classroom check**　十分钟来十二单，打包台每分钟最多一单 · Twelve orders arrive in ten minutes with one packing slot per minute

平均产能只能给出下界。集中到达和上游延误都会拉长实际等待。 · Average capacity gives a bound. Bursts and upstream delays can increase waits.

### 延伸阅读 · Further reading

- [R44 家庭食物浪费 · Household food waste](STUDIO-RESEARCH.md#r44) · [Behavioral Interventions for Consumer Food Waste Reduction: A Multi-Level Governance Perspective](https://www.mdpi.com/2304-8158/15/16/2865) · 2026<br>
  区分买多、保存与未用完。综述未提供对每户都有效的固定减量。 · Separate overbuying, storage and leftovers. A review cannot promise a fixed reduction for each home.

- [R35 节庆记忆 · Festival memory](STUDIO-RESEARCH.md#r35) · [When memories generate loyalty: the perceived quality of Córdoba’s Courtyards Festival and its impact on visitors’ experiences and satisfaction](https://www.nature.com/articles/s41599-025-06415-1) · 2026<br>
  出口问卷与回访记录分开。自报意愿不能充当实际复访。 · Keep exit surveys separate from return records. Intentions cannot count as repeat visits.

- [R67 新鲜度信息 · Freshness information](STUDIO-RESEARCH.md#r67) · [Digital Traceability and Contract Coordination for Sustainable Agri-Food Supply Chains](https://www.mdpi.com/2071-1050/18/4/2066) · 2026<br>
  区分有记录和记录真实。模型结论依赖假设，无法认证具体批次。 · Distinguish logging from truth. A model cannot certify an individual lot.

[↑ 返回索引 · Index](#start)

<a id="p84"></a>

## P84　独立产品设计与量产 · Product design and manufacturing

[84　独立产品设计与量产 · Product design and manufacturing](project-84.md)

### 院校课程对读 · Course comparison

- [麻省理工学院产品设计与开发 · MIT Product Design and Development](https://live.ocw.mit.edu/courses/15-783j-product-design-and-development-spring-2006/pages/assignments/)

- [麻省理工学院 · 工程设计与快速原型作业 / MIT · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)<br>
  用手绘和初步尺寸探索构思，再用需求与接口文档连接各组件。 · Explore concepts and rough dimensions by hand and connect components through requirements and interface records.

- [麻省理工学院 · 制造过程控制大纲 / MIT · Control of manufacturing processes](https://ocw.mit.edu/courses/2-830j-control-of-manufacturing-processes-sma-6303-spring-2008/pages/syllabus/)<br>
  把统计质量控制与制造过程分析放在同一课程内。 · Study statistical quality control alongside manufacturing process analysis.

把概念提案、接口原型和过程波动放入同一次评审。单件可用只支持继续试做，转批量前还要核对样本间差异。

Review concept proposals, interface prototypes and process variation together. One working unit supports another trial. Compare units before scaling.

### 主读、实验设计与局限 · Study, application and limits

[Uncertainty in the studio: AI as a material in the design of tangible products](https://dl.designresearchsociety.org/drs-conference-papers/drs2026/researchpapers/256/) · DRS 2026 · 2026 · [DOI](https://doi.org/10.21606/drs.2026.1288)

两项设计工作室研究把 AI 的不确定性带入有形产品。为可能变化的输出制作两个可比较的模型，课堂试样不能充当量产认证。

Two studio projects investigate AI uncertainty in tangible products. Make comparable variants for uncertain outputs. Classroom samples cannot certify production.

**课堂验证 · Classroom check**　卡槽宽 2.2±0.1 毫米，插片厚 2.0±0.2 毫米 · Slot 2.2±0.1 mm and tab 2.0±0.2 mm

名义间隙为正仍可能过盈。极限组合揭示装配风险，不能据此预测实际良率。 · Positive nominal clearance can hide interference. Limits flag risk without predicting yield.

### 延伸阅读 · Further reading

- [R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73) · [Designing under uncertainty: How novices rationalize prototype choices before and after parallel testing](https://dl.designresearchsociety.org/drs-conference-papers/drs2026/researchpapers/588) · 2026<br>
  保存被放弃的版本及触发改动的证据。新手的理由不代表用户偏好。 · Keep a rejected option and evidence that prompted change. Novice reasoning cannot stand for user preference.

- [R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41) · [MATE-CAD: Mechanical Assembly Testing and Evaluation for CAD Generation](https://arxiv.org/abs/2612.24648) · 2026<br>
  核对连接表与外观图。渲染正确无法证明装配或承载合格。 · Compare connection records with renders. Appearance cannot establish fit or structural suitability.

- [R42 稀缺缺陷样本 · Scarce defect data](STUDIO-RESEARCH.md#r42) · [Trustworthy Visual Quality Inspection under Data Scarcity in Manufacturing](https://arxiv.org/abs/2608.21967) · 2026<br>
  将存疑样品单列复核。模拟缺陷的表现不能替代现场验收。 · Route uncertain items for review. Synthetic performance cannot replace field acceptance.

- [R49 材料与创作 · Material dialogue](STUDIO-RESEARCH.md#r49) · [Fostering human-material co-creative dialogical relationship: Operationalizing the Art of Making through degeneration](https://dl.designresearchsociety.org/drs-conference-papers/drs2026/researchpapers/635/) · 2026<br>
  保存改用另一种材料后的痕迹。小型工作坊无法决定普遍工艺标准。 · Keep traces after a material change. Small workshops cannot establish general craft standards.

[↑ 返回索引 · Index](#start)

<a id="p85"></a>

## P85　智能家居系统搭建 · Smart home systems

[85　智能家居系统搭建 · Smart home systems](project-85.md)

### 院校课程对读 · Course comparison

- [卡内基梅隆大学物联网设计 · CMU Designing for the Internet of Things](https://www.architecture.cmu.edu/courses/fall-2025/designing-internet-things)

- [斯坦福大学 · CS147 项目作业 / Stanford University · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)<br>
  从需求观察、构思过渡到低保真与中保真原型。 · Move from needfinding and ideation through low- and medium-fidelity prototypes.

- [哈佛大学 CS50 · 网络安全导论 / Harvard CS50 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)<br>
  从账户、数据、系统和隐私等角度讲解防护。 · Examine protection across accounts, data, systems and privacy.

将互联空间中的设备交互放进住户旅程。先在纸上走一次无网、有人反对和手动覆盖情境，再用虚拟灯具试验。

Put connected-space interaction inside a resident journey. Walk through offline use, dissent and manual override on paper before simulating a light.

### 主读、实验设计与局限 · Study, application and limits

[From Rights to Rites: Expectations Management in Smart-Home AI](https://arxiv.org/abs/2604.23635) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2604.23635)

33 次从业者访谈讨论家庭 AI 的预期如何形成。将产品承诺、实际行为与住户理解分开核对。从业者观点不能代替同住者的同意。

Thirty-three practitioner interviews examine expectations of home AI. Compare promises, behaviour and resident interpretation. Practitioner views do not substitute for household consent.

**课堂验证 · Classroom check**　读者手动关灯后网络恢复，旧事件重放 · A stale event replays after manual off and reconnection

旧消息的到达顺序可能与用户意图相反。显式优先级让住户能够预测设备反应。 · Arrival order can contradict the resident’s intent. Explicit priority makes behaviour predictable.

### 延伸阅读 · Further reading

- [R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37) · [UXCascade: Scalable Usability Testing with Simulated User Agents](https://arxiv.org/abs/2601.15777) · 2026<br>
  把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。 · Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience.

- [R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11) · [The Double Measurement Confound in Agent Benchmarks: De-Scaffolding, Ground-Truth Scoring, and Reliability Beyond the Mean](https://arxiv.org/abs/2609.09218) · 2026<br>
  分别记录工具权限、提示与完成判据。条件改变后分数不可直接比较。 · Log tools, hints and completion criteria. Scores across different setups need qualification.

- [R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56) · [ADCanvas: Accessible and Conversational Audio Description Authoring for Blind and Low Vision Creators](https://arxiv.org/abs/2602.07266) · 2026<br>
  连同修改和撤回一起走查。仅提供替代文字无法证明整个流程可操作。 · Test revision and undo as well. A text alternative cannot demonstrate full workflow access.

[↑ 返回索引 · Index](#start)

<a id="p86"></a>

## P86　家庭服务器与私人云 · Home servers and private cloud

[86　家庭服务器与私人云 · Home servers and private cloud](project-86.md)

### 院校课程对读 · Course comparison

- [斯坦福大学 CS144 网络课程 · Stanford CS144](https://cs144.github.io/)

- [哈佛大学 CS50 · 网络安全导论 / Harvard CS50 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)<br>
  从账户、数据、系统和隐私等角度讲解防护。 · Examine protection across accounts, data, systems and privacy.

- [麻省理工学院 · 数据管理工作坊 / MIT · Data management workshops](https://ocw.mit.edu/courses/res-str-002-data-management-spring-2016/pages/workshop-materials/)<br>
  把文件整理当成交接练习。交给同伴同名的两个版本，看哪项元数据能消除歧义。 · Treat file organisation as a handover. Give a peer identically named versions and see which metadata disambiguates them.

从网络分层和数据整理出发，用自己的测试资料区分连接正常、文件可读与历史版本可恢复。只在隔离样例目录操作。

Connect networking layers with data stewardship. Distinguish reachability, readability and recovery of a prior version. Practise in an isolated sample folder.

### 主读、实验设计与局限 · Study, application and limits

[DRBoost: Boosting Degraded Read Performance in MSR-Coded Storage Clusters](https://www.usenix.org/conference/fast26/presentation/niu) · USENIX FAST 2026 · 2026

FAST 论文 DRBoost 研究特定存储集群在降级时的读取表现。借用正常与降级分开测量的思路。集群加速幅度不能外推到家庭硬盘。

DRBoost studies degraded reads in a particular storage cluster. Separate normal and degraded observations. Cluster gains do not predict household disk performance.

**课堂验证 · Classroom check**　备份后修改了第三张图 · The third image changes after backup

读取当前文件无法证明能恢复旧版本。记录恢复点能说明最多丢失了哪段修改。 · Readable current files do not prove recovery. A dated recovery point identifies unprotected edits.

### 延伸阅读 · Further reading

- [R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40) · [Incident-Arena: Getting agents to the last nine of reliability](https://arxiv.org/abs/2610.00648) · 2026<br>
  仅分析脱敏复盘，区分收到告警和恢复服务。受控情境无法保证线上可用性。 · Use redacted postmortems to distinguish notification from service restoration. Controlled tasks cannot certify production availability.

- [R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10) · [GDP.pdf: Benchmarking Grounded Multimodal Reasoning over Professional PDF Documents](https://arxiv.org/abs/2607.11192) · 2026<br>
  提交答案和可定位的页内证据。难例集的错误比例不能充当日常差错率。 · Submit answers with page evidence. A challenge set cannot estimate everyday error rates.

- [R66 部门差异 · Department variation](STUDIO-RESEARCH.md#r66) · [Department-Specific Security Awareness Campaigns: A Cross-Organizational Study of HR and Accounting](https://arxiv.org/abs/2511.22189) · 2025<br>
  只使用匿名分组记录检查培训覆盖。汇总差异不支持给个人贴标签。 · Use anonymous group records to audit training coverage. Aggregates cannot label individuals.

[↑ 返回索引 · Index](#start)

<a id="p87"></a>

## P87　自动化办公系统 · Office automation

[87　自动化办公系统 · Office automation](project-87.md)

### 院校课程对读 · Course comparison

- [麻省理工斯隆管理学院 · 管理沟通作业 / MIT Sloan · Managerial communication assignments](https://ocw.mit.edu/courses/15-280-communication-for-managers-fall-2016/pages/assignments/)<br>
  从论证提纲写到配合演示的书面说明，考虑决策者还要说服哪些人。 · An argument outline develops into a written companion to a presentation for decision makers and further audiences.

- [麻省理工学院 · 数据管理工作坊 / MIT · Data management workshops](https://ocw.mit.edu/courses/res-str-002-data-management-spring-2016/pages/workshop-materials/)<br>
  把文件整理当成交接练习。交给同伴同名的两个版本，看哪项元数据能消除歧义。 · Treat file organisation as a handover. Give a peer identically named versions and see which metadata disambiguates them.

- [哈佛大学 CS50 · Python 单元测试讲义 / Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)<br>
  将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 · Turn expected function behaviour into repeatable tests, including exceptional inputs.

将管理沟通中的收件人与行动要求写入文件管理流程。每个输出都同时保留来源版本、转换记录和待确认的发送对象。

Carry the audience and action from managerial communication into file management. Preserve source version, transformation history and intended recipient per output.

### 主读、实验设计与局限 · Study, application and limits

[OfficeRL: Training Office-Editing Agents via Verified Task Synthesis](https://arxiv.org/abs/2612.13448) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2612.13448)

OfficeRL 从可验证的编辑任务研究文档、表格和演示操作。分别检查指定改动和受保护区域。通过自动核验不能代替签发人阅读。

OfficeRL uses verifiable edits in documents, spreadsheets and slides. Inspect target edits and protected areas separately. Automated checks cannot replace sign-off.

**课堂验证 · Classroom check**　月报 A01 金额 120 重复两次，B01 同为 120 · A01 for 120 appears twice and B01 also holds 120

按金额去重会误删真实业务。需要业务键和版本才能区分重复与修订。 · Deduplication by amount drops real activity. Business keys and versions separate repeats from revisions.

### 延伸阅读 · Further reading

- [R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38) · [SpreadsheetBench 2: Evaluating Agents on End-to-End Business Spreadsheet Workflows](https://arxiv.org/abs/2606.29955) · 2026<br>
  验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。 · Check values, formulas and charts separately. Offsetting errors can preserve a total.

- [R23 时间再分配 · Time reallocation](STUDIO-RESEARCH.md#r23) · [Shifting Work Patterns with Generative AI](https://www.nber.org/papers/w33795) · 2025<br>
  把省下的时间与交付质量分开记。使用者子组不等于全部获分配者。 · Track saved time and quality separately. Users form a subset of those assigned access.

- [R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11) · [The Double Measurement Confound in Agent Benchmarks: De-Scaffolding, Ground-Truth Scoring, and Reliability Beyond the Mean](https://arxiv.org/abs/2609.09218) · 2026<br>
  分别记录工具权限、提示与完成判据。条件改变后分数不可直接比较。 · Log tools, hints and completion criteria. Scores across different setups need qualification.

- [R71 线下协作 · Office contact](STUDIO-RESEARCH.md#r71) · [The Value of One Office Day a Month](https://www.nber.org/papers/w35331) · 2026<br>
  将沟通时长与问题解决率并列。接触更多不能单独证明交付更好。 · Pair time spent communicating with resolution. More contact alone cannot establish better delivery.

[↑ 返回索引 · Index](#start)

<a id="p88"></a>

## P88　数据分析平台 · Data analytics platform

[88　数据分析平台 · Data analytics platform](project-88.md)

### 院校课程对读 · Course comparison

- [华盛顿大学 CSE442 交互可视化 · University of Washington CSE442](https://courses.cs.washington.edu/courses/cse442/26wi/a3.html)

- [加州大学伯克利分校 Data 8 · 配套开放教材 / UC Berkeley Data 8 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)<br>
  把计算方法、统计推断、实验与因果问题结合起来。 · Link computation to inference, experiments and causal questions.

- [加州大学伯克利分校 · Data 8 课程大纲 / UC Berkeley · Data 8 syllabus](https://data8.org/su26/syllabus/)<br>
  对照数据科学课程的学习安排，分开提交探索过程和用于检验的材料，注明哪些选择曾看过结果。 · Use the course sequence to separate exploration from testing. Record which decisions followed a look at the outcome.

把交互可视化作业与数据推断结合。给同伴一个业务问题和一张可筛选图表，观察其复原分母和筛选条件的过程。

Combine interactive visualisation with inference. Give a peer a decision and filterable chart. Observe how they reconstruct denominator and filter state.

### 主读、实验设计与局限 · Study, application and limits

[DashboardQA: Benchmarking Multimodal Agents for Question Answering on Interactive Dashboards](https://arxiv.org/abs/2508.17398) · arXiv · 2025 · [DOI](https://doi.org/10.48550/arxiv.2508.17398)

DashboardQA 把图表交互引入问答。为同一指标记录初始视图、筛选序列和结果。答对一次不能证明刷新后仍然正确。

DashboardQA tests questions on interactive charts. Record initial view, filter sequence and result. One answer cannot establish correctness after refresh.

**课堂验证 · Classroom check**　六行借阅人为甲甲乙丙丙丁，最后一笔取消 · Borrowers A A B C C D, last loan cancelled

按笔评估流程与按人评估覆盖需要不同分母。看板应让使用者回查行级证据。 · Process volume and reach need different denominators. Row-level drill-through makes them auditable.

### 延伸阅读 · Further reading

- [R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38) · [SpreadsheetBench 2: Evaluating Agents on End-to-End Business Spreadsheet Workflows](https://arxiv.org/abs/2606.29955) · 2026<br>
  验收数值、计算过程和图表三层。正确总数也可能来自相互抵消的错误。 · Check values, formulas and charts separately. Offsetting errors can preserve a total.

- [R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39) · [Soft Contamination Means Benchmarks Test Shallow Generalization](https://arxiv.org/abs/2602.12413) · 2026<br>
  将同源变体放在同一数据划分内。换措辞并不自动构成独立测试。 · Group related variants in the same split. Rewording alone cannot ensure independence.

- [R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56) · [ADCanvas: Accessible and Conversational Audio Description Authoring for Blind and Low Vision Creators](https://arxiv.org/abs/2602.07266) · 2026<br>
  连同修改和撤回一起走查。仅提供替代文字无法证明整个流程可操作。 · Test revision and undo as well. A text alternative cannot demonstrate full workflow access.

[↑ 返回索引 · Index](#start)

<a id="p89"></a>

## P89　科研项目完整流程 · Research projects

[89　科研项目完整流程 · Research projects](project-89.md)

### 院校课程对读 · Course comparison

- [哈佛大学可复现数据科学 · Harvard reproducible data science](https://harvardonline.harvard.edu/course/principles-statistical-computational-tools-reproducible-data-science)

- [哈佛学院写作中心 · 反方论证指南 / Harvard College Writing Center · Writing guide](https://writingcenter.fas.harvard.edu/counterargument)<br>
  从合理读者可能不同意的地方出发，检验作者的论据与推理。 · Anticipate where a reasonable reader could disagree and examine the supporting argument.

- [加州大学伯克利分校 Data 8 · 配套开放教材 / UC Berkeley Data 8 · Open course text](https://inferentialthinking.com/chapters/01/1/intro/index.html)<br>
  把计算方法、统计推断、实验与因果问题结合起来。 · Link computation to inference, experiments and causal questions.

把可复现流程与反方论证合并。另一人从公开教学数据重建表格，随后换一个合理的纳入规则，分开报告复算和稳健性。

Pair reproducibility with counterargument. Ask a peer to rebuild a table from public teaching data, then vary an inclusion rule. Distinguish recomputation from robustness.

### 主读、实验设计与局限 · Study, application and limits

[Investigating the replicability of the social and behavioural sciences](https://www.nature.com/articles/s41586-025-10078-y) · Nature · 2026 · [DOI](https://doi.org/10.1038/s41586-025-10078-y)

Nature 研究复核 164 篇文章中的 274 项主张。先明确一篇文章包含几个可检验结论。跨研究统计不能裁决某一篇论文。

A Nature study examines 274 claims from 164 papers. Identify how many testable claims each paper contains. Aggregate results cannot settle an individual claim.

**课堂验证 · Classroom check**　工作日 10、14 分钟，周末 12、16、44 分钟，44 属节日 · Weekdays 10 and 14 minutes. Weekend 12, 16 and holiday 44

口径选择会改变差值。两种结果并列能暴露敏感性，五条虚构记录不能证明群体因果。 · Inclusion rules change the estimate. Report both. Five fictional observations cannot identify population effects.

### 延伸阅读 · Further reading

- [R04 即时学习 · Immediate learning](STUDIO-RESEARCH.md#r04) · [AI tutoring outperforms in-class active learning: an RCT introducing a novel research-based design in an authentic educational setting](https://www.nature.com/articles/s41598-025-97652-6) · 2025<br>
  加一道延迟迁移题。原任务的增益不能保证跨学科长期保持。 · Add a delayed transfer task. Retention across disciplines remains open.

- [R29 历史概念测量 · Historical constructs](STUDIO-RESEARCH.md#r29) · [HistCaliper: A Scholar-Calibrated LLM Framework for Quantitative Historical Analysis via Idea Graph Induction](https://arxiv.org/abs/2612.24578) · 2026<br>
  抽查两个时代的同一词。频次变化可能源于存档范围和词义漂移。 · Check the same term in two periods. Coverage and semantic drift can affect frequency.

- [R64 教师作业归因 · Teaching portfolios](STUDIO-RESEARCH.md#r64) · [Assessment of Pre-Service Teachers in Higher Education: Process-Product Evidence Under Generative AI](https://arxiv.org/abs/2612.10710) · 2026<br>
  附一份关键修改记录。小样本只能提示应查什么，不能估计普遍比例。 · Attach one consequential revision. Cases suggest what to inspect without estimating prevalence.

- [R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39) · [Soft Contamination Means Benchmarks Test Shallow Generalization](https://arxiv.org/abs/2602.12413) · 2026<br>
  将同源变体放在同一数据划分内。换措辞并不自动构成独立测试。 · Group related variants in the same split. Rewording alone cannot ensure independence.

[↑ 返回索引 · Index](#start)

<a id="p90"></a>

## P90　建筑与室内设计项目 · Architecture and interiors

[90　建筑与室内设计项目 · Architecture and interiors](project-90.md)

### 院校课程对读 · Course comparison

- [麻省理工学院新奥尔良建筑工作室 · MIT New Orleans design studio](https://ocw.mit.edu/courses/4-144-architectural-design-level-ii-new-orleans-studio-spring-2006/pages/syllabus/)

- [麻省理工学院 · 城市设计现场观察课 / MIT · Urban design field observation](https://ocw.mit.edu/courses/11-328j-urban-design-skills-observing-interpreting-and-representing-the-city-fall-2004/)<br>
  用现场观察记录、分析和评价城市环境。 · Document, analyse and assess urban space through observation.

- [伦敦艺术大学切尔西艺术学院 · 室内设计入门 / Chelsea / UAL · Introduction to Interior Design](https://www.arts.ac.uk/subjects/architecture-spatial-and-interior-design/short-courses/interior-design/introduction-to-interior-design-part-1-short-course-chelsea)<br>
  从空间设计入门转到平面表达。用同一把尺核对家具占地、开启空间和可行走区域。 · Take an introductory interiors brief into plan view. Check footprints, opening arcs and passage at the same scale.

- [麻省理工学院 · 土木与环境工程设计导论 / MIT · Introduction to Civil and Environmental Engineering Design](https://ocw.mit.edu/courses/1-101-introduction-to-civil-and-environmental-engineering-design-i-fall-2005/)<br>
  从工程设计问题转向设计验证。把使用要求、图纸假设与仍待现场确认的条件逐条连起来。 · Turn an engineering brief into a verification plan. Connect requirements and drawing assumptions to conditions awaiting site checks.

将特定场地的建筑任务与室内尺度核对结合。先陈述场地条件，再用相同比例的平面、剖面和使用路线对读两案。

Combine site-specific design with interior-scale checks. Describe constraints and compare alternatives through plans, sections and routes at matching scales.

### 主读、实验设计与局限 · Study, application and limits

[The role of participatory architecture in urban transition](https://dl.designresearchsociety.org/drs-conference-papers/drs2026/researchpapers/549) · Proceedings of DRS · 2026 · [DOI](https://doi.org/10.21606/drs.2026.2342)

参与式建筑研究讨论城市转型中的共同设计。保留居民意见如何改变图纸的记录，标明谁还没被听到。参与过程不能替代专业签认。

Research on participatory architecture explores co-design in urban transition. Trace resident input to drawing changes and identify missing voices. Participation cannot replace qualified sign-off.

**课堂验证 · Classroom check**　图纸比例为 1 比 50，书车移到入口 · A cart moves to the entrance on a 1 to 50 plan

平面面积不变，动态占用会改变可通过路径。概念图需现场测量与当地专业复核后才能用于实施。 · Area stays constant while usable passage changes. Field measurement and local professional review precede construction.

### 延伸阅读 · Further reading

- [R57 街道实测与感知 · Street use and perception](STUDIO-RESEARCH.md#r57) · [Pedestrian Sidewalk Choice and Perceived Walkability: A Comparative Study of 3D Streetscapes on an Asymmetric Urban Street in Biskra, Algeria](https://www.mdpi.com/2673-8945/6/4/188) · 2026<br>
  分时段记录实际路径。单一街道的观察无法分离气候、遮阴和其他差异。 · Observe paths by time. One setting cannot isolate shade, weather and other differences.

- [R59 碳核算不确定性 · Carbon uncertainty](STUDIO-RESEARCH.md#r59) · [Reported Uncertainty in Building Carbon Life Cycle Assessment: A Systematic Review and Quantitative Cross-Study Synthesis](https://www.mdpi.com/2075-5309/16/23/4773) · 2026<br>
  先对齐功能单位和边界再读差额。范围不同的数字不能直接排序。 · Align functional units and boundaries before ranking quantities.

- [R55 公共服务共创 · Public co-design](STUDIO-RESEARCH.md#r55) · [People-centred public innovation: A co-design model between university and state](https://dl.designresearchsociety.org/drs-conference-papers/drs2026/researchpapers/53) · 2026<br>
  让一线执行者指出中断点。异地流程、受理条件和职责都要重新核对。 · Ask front-line staff to flag handoff gaps. Local rules and responsibilities require fresh verification.

- [R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73) · [Designing under uncertainty: How novices rationalize prototype choices before and after parallel testing](https://dl.designresearchsociety.org/drs-conference-papers/drs2026/researchpapers/588) · 2026<br>
  保存被放弃的版本及触发改动的证据。新手的理由不代表用户偏好。 · Keep a rejected option and evidence that prompted change. Novice reasoning cannot stand for user preference.

[↑ 返回索引 · Index](#start)
