<a id="top"></a>

# 120–135　开发工具、开源与数字基础设施 · Developer tools and infrastructure

[全部项目 · Labs](LABS.md)　·　[课程与研究 · Seminar](LAB-RESEARCH.md#f03)　·　[图解词库 · Vocabulary](LAB-INDEX.md)

- [120　GitHub 开源项目运营 · Open-source project stewardship](labs-03.md#l120)
- [121　后端 API 服务 · API service engineering](labs-03.md#l121)
- [122　开发者工具包发布 · SDK publishing](labs-03.md#l122)
- [123　命令行工具开发 · Command-line tools](labs-03.md#l123)
- [124　跨端组件库建设 · Component library engineering](labs-03.md#l124)
- [125　自动化测试体系 · Test automation](labs-03.md#l125)
- [126　持续集成与发布平台 · Build and release automation](labs-03.md#l126)
- [127　旧系统迁移与替换 · Legacy migration](labs-03.md#l127)
- [128　数据库设计与性能改造 · Database performance project](labs-03.md#l128)
- [129　云资源与成本管理 · Cloud cost management](labs-03.md#l129)
- [130　服务可靠性与故障演练 · Service reliability drills](labs-03.md#l130)
- [131　小型办公室网络建设 · Office network planning](labs-03.md#l131)
- [132　组织账号与权限治理 · Identity and access governance](labs-03.md#l132)
- [133　业务连续性与灾备恢复 · Business continuity and recovery](labs-03.md#l133)
- [134　专业软件插件开发 · Creative software plugins](labs-03.md#l134)
- [135　编程语言与解释器入门 · Small language implementation](labs-03.md#l135)

先做项目中的小样，再从下表选需要的技能。主词直达图解与三级提示词。点击小分区可展开辨析和专题词组，原课案例用于练习方法，应用时换成本项目的材料和交付目标。

Start with the project sample. Select skills as needed. Each focus term opens its diagram and three prompts. Open a unit for comparisons and topic vocabulary. Adapt the source exercise to the materials and deliverable of your project.

只使用自有、获准或虚构材料。涉及发布、账户或批量改动时，先做可回退的样本，记录版本和授权范围。

Use original, authorized or fictional materials. For publishing, accounts or bulk changes, make a reversible sample and keep version and permission records.

**入门练习 · Warm-up**

给维护者一个可独立复现的小改动、通过记录和一个失败输入。移除提交者说明，再看他人能否验收。

Deliver a small reproducible change with passing evidence and a failing input. Ask someone to verify it without the author present.

**论文与适用范围 · Research and limits**　[An Empirical Study of Maintainer-Identified AI Slop Pull Requests in Free and Open Source Software Projects](https://arxiv.org/abs/2611.15159)

论文从维护者标记的低质量提交入手，标签反映所选社区的判断。课堂把笼统评价改写为缺失测试或无法复现的事实。

The study starts with maintainer flags in selected communities. Translate criticism into observable issues such as missing tests. A flag alone cannot establish origin.

<a id="l120"></a>

## 120　GitHub 开源项目运营 · Open-source project stewardship

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C596　开源项目分叉与补丁回流 · Open-source fork governance](prompts/cases-05.md#c596)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-05.md#c596)

> 给[分叉修改]区分应回传上游的修复与本地定制，起草维护者说明。
>
> Separate upstream fixes from local changes in [fork] and draft maintainer notes.

**[C850　开源许可证合规交付 · Open-source licensing](prompts/cases-24.md#c850)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-24.md#c850)

> 依据[许可原文]列组件、署名和分发条款出处，冲突留待审查。
>
> Index components and attribution to [license clauses]. Flag conflicts.

**交付 · Deliverable**　首个公开版本、贡献指南与问题处理流程 · Public release, contribution guide and issue process

18 个技能分区 · units　/　19 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f03)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备最小示例、运行环境、期望状态和还原点，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A minimal example, environment, expected state and restore point.

2. **试作 · Prototype**　把“首个公开版本、贡献指南与问题处理流程”缩成能单独检查的一个样本，用“拉取请求”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Public release, contribution guide and issue process). Annotate the first decision involving Pull request. Save the original.

3. **变式 · Stress test**　加入“一份修改兼有排版和行为变化”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Formatting and behaviour change together. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　拆成两次审查，便于单独撤回。按同一方法完成其余部分，交付“首个公开版本、贡献指南与问题处理流程”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Split reviews so each change can be reverted. Apply the check across the full deliverable (Public release, contribution guide and issue process). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 拉取请求 · Pull request

提交可讨论的代码改动

Propose changes for review

![拉取请求 · Pull request · 一份修改兼有排版和行为变化 · Formatting and behaviour change together → 拆成两次审查，便于单独撤回 · Split reviews so each change can be reverted](figures/lab-120.png)

**初阶 · Start**

我是第一次做「GitHub 开源项目运营」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“拉取请求”（提交可讨论的代码改动），让我指出它在哪里起作用。说明离完成“首个公开版本、贡献指南与问题处理流程”还差哪一步。

I am new to Open-source project stewardship. Ask who will use the result and what materials I have. Demonstrate Pull request (Propose changes for review) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Public release, contribution guide and issue process.

**中阶 · Compare**

为「GitHub 开源项目运营」准备两版“首个公开版本、贡献指南与问题处理流程”。先列所需材料（最小示例、运行环境、期望状态和还原点），缺项留空。A 按正常条件试作，B 只引入“一份修改兼有排版和行为变化”。对照“拉取请求”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Open-source project stewardship. Target — Public release, contribution guide and issue process. Gather the inputs (A minimal example, environment, expected state and restore point) and mark gaps. Build a baseline, then vary only this condition — Formatting and behaviour change together. Use Pull request to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「GitHub 开源项目运营」的交付评审，审查[我的样稿与原始记录]。验收对象为“首个公开版本、贡献指南与问题处理流程”。先独立判断，再处理“一份修改兼有排版和行为变化”。用“拉取请求”复核这一方案——拆成两次审查，便于单独撤回。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Open-source project stewardship. Deliverable — Public release, contribution guide and issue process. Record your judgment before testing this change — Formatting and behaviour change together. Evaluate the following proposal using Pull request — Split reviews so each change can be reverted. Repeat in a clean environment. Local settings can conceal missing dependencies. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

一份修改兼有排版和行为变化。拆成两次审查，便于单独撤回。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。

Formatting and behaviour change together. Split reviews so each change can be reverted. Repeat in a clean environment. Local settings can conceal missing dependencies.

### 120　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[读懂陌生代码库 · Codebase walkthroughs](unit-02.md#k06-01) | [入口点 · Entry point](atlas-13.md#k06-01) | [实际解析的入口路径<br>resolved entry path](studio-06.md#t06-01) |
| 02　[代码审查与重构 · Code reviews and refactoring](unit-03.md#k06-11) | [圈复杂度 · Cyclomatic complexity](atlas-13.md#k06-11) | [新增独立判断分支数<br>new independent branches](studio-06.md#t06-11) |
| 03　[测试设计与回归用例 · Test planning and regression suites](unit-03.md#k06-12) | [边界条件 · Edge case](atlas-13.md#k06-12) | [空输入的预期返回值<br>expected empty result](studio-06.md#t06-12) |
| 04　[Git 协作与版本发布 · Git workflows and releases](unit-03.md#k06-13) | [语义化版本 · Semantic versioning](atlas-13.md#k06-13) | [受影响的调用方字段<br>affected client field](studio-06.md#t06-13) |
| 05　[开发文档与接口示例 · Developer docs and API examples](unit-03.md#k06-14) | [契约测试 · Contract test](atlas-13.md#k06-14) | [空值下消费方预期<br>consumer expectation for null](studio-06.md#t06-14) |
| 06　[旧系统升级与兼容性 · Legacy modernization and compatibility](unit-03.md#k06-17) | [向后兼容 · Backward compatibility](atlas-13.md#k06-17) | [旧版载入时的默认行为<br>legacy loading defaults](studio-06.md#t06-17) |
| 07　[项目章程与范围界定 · Project charters and scope](unit-07.md#k21-01) | [范围蔓延 · Scope creep](atlas-15.md#k21-01) | [新增格式的额外工时<br>effort for the additional format](studio-21.md#t21-01) |
| 08　[工作分解与估时 · Work breakdown and estimates](unit-07.md#k21-02) | [工作包 · Work package](atlas-15.md#k21-02) | [共享人员的重叠时段<br>shared worker overlap](studio-21.md#t21-02) |
| 09　[责任分工与协作约定 · Roles and team agreements](unit-07.md#k21-06) | [RACI矩阵 · RACI matrix](atlas-15.md#k21-06) | [唯一最终批准人<br>accountable approver](studio-21.md#t21-06) |
| 10　[敏捷迭代与看板 · Sprints and Kanban](unit-07.md#k21-07) | [燃尽图 · Burndown chart](atlas-15.md#k21-07) | [新增范围与已完工作量<br>added scope versus completed work](studio-21.md#t21-07) |
| 11　[多项目优先级 · Portfolio prioritization](unit-07.md#k21-08) | [优先级排序 · Prioritization](atlas-15.md#k21-08) | [预算约束下的新排序<br>ranking under the budget constraint](studio-21.md#t21-08) |
| 12　[风险登记与应对预案 · Risk planning](unit-07.md#k21-10) | [风险触发器 · Risk trigger](atlas-15.md#k21-10) | [达到阈值时的判定规则<br>rule at threshold equality](studio-21.md#t21-10) |
| 13　[需求变更评估 · Change impact analysis](unit-07.md#k21-11) | [变更影响分析 · Change impact analysis](atlas-15.md#k21-11) | [依赖此接口的交付项<br>deliverables using the interface](studio-21.md#t21-11) |
| 14　[供应商交付与验收 · Vendor deliverables](unit-07.md#k21-12) | [验收标准 · Acceptance criteria](atlas-15.md#k21-12) | [未通过的文档验收项<br>open documentation criterion](studio-21.md#t21-12) |
| 15　[项目结项与复盘 · Closeout and retrospectives](unit-07.md#k21-13) | [经验教训库 · Lessons learned repository](atlas-15.md#k21-13) | [旧条目与新名称的共因<br>common cause across aliases](studio-21.md#t21-13) |
| 16　[开发环境与容器配置 · Environments and containers](unit-13.md#k40-02) | [镜像构建 · Image build](atlas-17.md#k40-02) | [基础版本与制品记录<br>base version and artefact record](studio-40.md#t40-02) |
| 17　[持续集成与部署流水线 · CI/CD pipelines](unit-13.md#k40-03) | [流水线门禁 · Pipeline gate](atlas-17.md#k40-03) | [尚未完成的必检项目<br>pending required check](studio-40.md#t40-03) |
| 18　[安全更新与依赖维护 · Patching and dependency hygiene](unit-13.md#k40-11) | [依赖锁定 · Dependency lock](atlas-18.md#k40-11) | [组件锁定版本差异<br>locked component version gap](studio-40.md#t40-11) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f03)　·　[哈佛大学 CS50 · Python 单元测试讲义 · Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)　·　[麻省理工学院 · 项目管理课表 · MIT · Project management calendar](https://ocw.mit.edu/courses/1-040-project-management-spring-2004/pages/calendar/)

**延伸阅读 · Companion studies**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　·　[R21 协作痕迹 · Collaboration traces](STUDIO-RESEARCH.md#r21)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-02.md#l119)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-03.md#l121)

---

<a id="l121"></a>

## 121　后端 API 服务 · API service engineering

**[加练 M046　分页时数据在变怎么办 · Trace pagination over changing data · Practice](fieldbook/practice-08.md#m046)**

> 用[有同分项的列表]模拟翻页期间插入和删除。比较页码和游标两种返回序列，逐个标漏项、重项和排序冲突。

> Insert and remove items between pages of [list with ties]. Compare offset and cursor results for missing, duplicate and unstable items.

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C597　API 版本退役与客户迁移 · API deprecation program](prompts/cases-05.md#c597)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-05.md#c597)

> 对照[两版接口]列破坏性变化、迁移样例与停用前客户核对项。
>
> Compare [API versions] for breaking changes, migration examples and retirement checks.

**交付 · Deliverable**　可调用接口、样例请求与契约测试 · Working API, sample calls and contract tests

17 个技能分区 · units　/　60 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f03)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备最小示例、运行环境、期望状态和还原点，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A minimal example, environment, expected state and restore point.

2. **试作 · Prototype**　把“可调用接口、样例请求与契约测试”缩成能单独检查的一个样本，用“游标分页”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Working API, sample calls and contract tests). Annotate the first decision involving Cursor pagination. Save the original.

3. **变式 · Stress test**　加入“翻页中途插入一条同分记录”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Insert a tied item between pages. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　排序加入唯一键，避免同分边界歧义。按同一方法完成其余部分，交付“可调用接口、样例请求与契约测试”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Use a unique tie-breaker to resolve page boundaries. Apply the check across the full deliverable (Working API, sample calls and contract tests). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 游标分页 · Cursor pagination

沿上次边界读取下一批

Continue from the last ordering key

![游标分页 · Cursor pagination · 翻页中途插入一条同分记录 · Insert a tied item between pages → 排序加入唯一键，避免同分边界歧义 · Use a unique tie-breaker to resolve page boundaries](figures/lab-121.png)

**初阶 · Start**

我是第一次做「后端 API 服务」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“游标分页”（沿上次边界读取下一批），让我指出它在哪里起作用。说明离完成“可调用接口、样例请求与契约测试”还差哪一步。

I am new to API service engineering. Ask who will use the result and what materials I have. Demonstrate Cursor pagination (Continue from the last ordering key) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Working API, sample calls and contract tests.

**中阶 · Compare**

为「后端 API 服务」准备两版“可调用接口、样例请求与契约测试”。先列所需材料（最小示例、运行环境、期望状态和还原点），缺项留空。A 按正常条件试作，B 只引入“翻页中途插入一条同分记录”。对照“游标分页”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for API service engineering. Target — Working API, sample calls and contract tests. Gather the inputs (A minimal example, environment, expected state and restore point) and mark gaps. Build a baseline, then vary only this condition — Insert a tied item between pages. Use Cursor pagination to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「后端 API 服务」的交付评审，审查[我的样稿与原始记录]。验收对象为“可调用接口、样例请求与契约测试”。先独立判断，再处理“翻页中途插入一条同分记录”。用“游标分页”复核这一方案——排序加入唯一键，避免同分边界歧义。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for API service engineering. Deliverable — Working API, sample calls and contract tests. Record your judgment before testing this change — Insert a tied item between pages. Evaluate the following proposal using Cursor pagination — Use a unique tie-breaker to resolve page boundaries. Repeat in a clean environment. Local settings can conceal missing dependencies. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

翻页中途插入一条同分记录。排序加入唯一键，避免同分边界歧义。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。

Insert a tied item between pages. Use a unique tie-breaker to resolve page boundaries. Repeat in a clean environment. Local settings can conceal missing dependencies.

### 121　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[读懂陌生代码库 · Codebase walkthroughs](unit-02.md#k06-01) | [入口点 · Entry point](atlas-13.md#k06-01) | [实际解析的入口路径<br>resolved entry path](studio-06.md#t06-01) |
| 02　[后端服务与接口设计 · Back ends and APIs](unit-02.md#k06-04) | [幂等性 · Idempotency](atlas-13.md#k06-04) | [重放后的新增记录数<br>new records after replay](studio-06.md#t06-04) |
| 03　[数据库建模与迁移 · Database modeling and migrations](unit-02.md#k06-08) | [外键约束 · Foreign key constraint](atlas-13.md#k06-08) | [缺失的父键列表<br>unmatched parent keys](studio-06.md#t06-08) |
| 04　[SQL 查询与结果核对 · SQL queries and result checks](unit-02.md#k06-09) | [关联基数 · Join cardinality](atlas-13.md#k06-09) | [订单匹配行数与按单总额<br>row counts and order-level totals](studio-06.md#t06-09) |
| 05　[代码审查与重构 · Code reviews and refactoring](unit-03.md#k06-11) | [圈复杂度 · Cyclomatic complexity](atlas-13.md#k06-11) | [新增独立判断分支数<br>new independent branches](studio-06.md#t06-11) |
| 06　[测试设计与回归用例 · Test planning and regression suites](unit-03.md#k06-12) | [边界条件 · Edge case](atlas-13.md#k06-12) | [空输入的预期返回值<br>expected empty result](studio-06.md#t06-12) |
| 07　[Git 协作与版本发布 · Git workflows and releases](unit-03.md#k06-13) | [语义化版本 · Semantic versioning](atlas-13.md#k06-13) | [受影响的调用方字段<br>affected client field](studio-06.md#t06-13) |
| 08　[开发文档与接口示例 · Developer docs and API examples](unit-03.md#k06-14) | [契约测试 · Contract test](atlas-13.md#k06-14) | [空值下消费方预期<br>consumer expectation for null](studio-06.md#t06-14) |
| 09　[旧系统升级与兼容性 · Legacy modernization and compatibility](unit-03.md#k06-17) | [向后兼容 · Backward compatibility](atlas-13.md#k06-17) | [旧版载入时的默认行为<br>legacy loading defaults](studio-06.md#t06-17) |
| 10　[后端开发 · Backend development](unit-19.md#k61-16) | [接口端点 · API endpoint](atlas-25.md#kt61-23) <br>[幂等性 · Idempotency](atlas-13.md#k06-04) <br>[契约测试 · Contract test](atlas-13.md#k06-14) <br>[参数校验 · Parameter validation](atlas-14.md#k11-05) <br>[异步任务 · Async task](atlas-07.md#ko16-59) <br>[异步结果对象 · Promise](atlas-07.md#ko16-60) <br>[异步等待 · Async/await](atlas-07.md#ko16-61) <br>[竞态条件 · Race condition](atlas-07.md#ko16-62) <br>[请求序号 · Request sequence number](atlas-07.md#ko16-63) <br>[状态机 · State machine](atlas-07.md#ko16-64) <br>[异常传播 · Error propagation](atlas-07.md#ko16-65) | [请求和返回样本<br>request and response pair](project-61.md#s16) |
| 11　[数据库与迁移 · Database and migrations](unit-19.md#k61-17) | [数据迁移 · Schema migration](atlas-25.md#kt61-24) <br>[外键约束 · Foreign key constraint](atlas-13.md#k06-08) <br>[关联基数 · Join cardinality](atlas-13.md#k06-09) <br>[乐观锁 · Optimistic locking](atlas-21.md#kx06-4a) <br>[悲观锁 · Pessimistic locking](atlas-21.md#kx06-4b) <br>[左连接 · Left join](atlas-21.md#kx06-5a) <br>[反连接 · Anti-join](atlas-21.md#kx06-5b) <br>[数据模型 · Data model](atlas-07.md#ko16-45) <br>[唯一标识符 · Unique identifier](atlas-07.md#ko16-46) <br>[数组 · Array](atlas-07.md#ko16-47) <br>[对象 · Object](atlas-07.md#ko16-48) <br>[映射表 · Map](atlas-07.md#ko16-49) <br>[集合 · Set](atlas-07.md#ko16-50) <br>[序列化 · Serialization](atlas-07.md#ko16-53) <br>[反序列化 · Deserialization](atlas-07.md#ko16-54) | [旧编号迁移对账<br>old ID reconciliation](project-61.md#s17) |
| 12　[用户系统 · Accounts and access](unit-19.md#k61-18) | [会话 · Session](atlas-25.md#kt61-25) <br>[角色访问控制 · RBAC](atlas-25.md#kt61-26) <br>[身份验证 · Authentication](atlas-24.md#kx40-2a) <br>[授权 · Authorization](atlas-24.md#kx40-2b) <br>[多因素认证 · MFA](atlas-18.md#k40-09) <br>[最小权限 · Least privilege](atlas-18.md#k40-10) <br>[数据最小化 · Data minimization](atlas-18.md#k40-12) | [匿名和编辑者权限表<br>guest and editor rights](project-61.md#s18) |
| 13　[网站部署 · Deployment](unit-19.md#k61-25) | [持续部署 · Continuous deployment](atlas-25.md#kt61-31) <br>[GitHub 静态托管 · GitHub Pages](atlas-25.md#kt61-38) <br>[构建产物 · Build artifact](atlas-25.md#kt61-39) <br>[镜像构建 · Image build](atlas-17.md#k40-02) <br>[流水线门禁 · Pipeline gate](atlas-17.md#k40-03) <br>[语义化版本 · Semantic versioning](atlas-13.md#k06-13) <br>[回滚 · Rollback](atlas-07.md#ko17-27) | [发布目录清单<br>release inventory](project-61.md#s25) |
| 14　[网站安全与隐私 · Protection and privacy](unit-19.md#k61-26) | [多因素认证 · MFA](atlas-18.md#k40-09) <br>[最小权限 · Least privilege](atlas-18.md#k40-10) <br>[依赖锁定 · Dependency lock](atlas-18.md#k40-11) <br>[数据最小化 · Data minimization](atlas-18.md#k40-12) <br>[二次确认 · Secondary verification](atlas-18.md#k40-13) <br>[敏感字段遮蔽 · Sensitive field masking](atlas-14.md#k10-08) <br>[最小权限原则 · Least privilege](atlas-13.md#k06-07) <br>[脱敏审查 · Redaction review](atlas-13.md#k08-15) | [字段保留与删除表<br>field retention plan](project-61.md#s26) |
| 15　[性能优化 · Performance](unit-19.md#k61-27) | [延迟加载 · Lazy loading](atlas-25.md#kt61-32) <br>[最大内容绘制 · LCP](atlas-25.md#kt61-33) <br>[累积布局偏移 · CLS](atlas-25.md#kt61-34) <br>[时间复杂度 · Time complexity](atlas-13.md#k06-02) <br>[防抖 · Debounce](atlas-07.md#ko16-43) <br>[节流 · Throttle](atlas-07.md#ko16-44) <br>[空间复杂度 · Space complexity](atlas-07.md#ko16-72) <br>[推理延迟 · Inference latency](atlas-17.md#k39-13) | [首屏加载记录与布局位移图<br>load trace and shift map](project-61.md#s27) |
| 16　[日志、指标与告警 · Logs, metrics and alerts](unit-13.md#k40-05) | [告警阈值 · Alert threshold](atlas-17.md#k40-05) | [越界持续时间与恢复记录<br>breach duration and recovery](studio-40.md#t40-05) |
| 17　[事故响应与复盘 · Incident response and postmortems](unit-13.md#k40-07) | [事后复盘 · Post-incident review](atlas-18.md#k40-07) | [事件发生与日志写入时间<br>event and ingestion timestamps](studio-40.md#t40-07) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f03)　·　[哈佛大学 CS50 · Python 单元测试讲义 · Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)　·　[哈佛大学 CS50 · 网络安全导论 · Harvard CS50 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)

**延伸阅读 · Companion studies**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　·　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-03.md#l120)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-03.md#l122)

---

<a id="l122"></a>

## 122　开发者工具包发布 · SDK publishing

**交付 · Deliverable**　软件包、快速入门和兼容矩阵 · Package, quickstart and support matrix

14 个技能分区 · units　/　21 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f03)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备最小示例、运行环境、期望状态和还原点，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A minimal example, environment, expected state and restore point.

2. **试作 · Prototype**　把“软件包、快速入门和兼容矩阵”缩成能单独检查的一个样本，用“弃用期”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Package, quickstart and support matrix). Annotate the first decision involving Deprecation period. Save the original.

3. **变式 · Stress test**　加入“旧示例调用已更名的函数”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Example calls a renamed function. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　并列新旧调用与截止版本，给迁移留时间。按同一方法完成其余部分，交付“软件包、快速入门和兼容矩阵”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Show both calls and a sunset version to allow migration. Apply the check across the full deliverable (Package, quickstart and support matrix). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 弃用期 · Deprecation period

旧功能退出前的过渡时间

Window before retiring a feature

![弃用期 · Deprecation period · 旧示例调用已更名的函数 · Example calls a renamed function → 并列新旧调用与截止版本，给迁移留时间 · Show both calls and a sunset version to allow migration](figures/lab-122.png)

**初阶 · Start**

我是第一次做「开发者工具包发布」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“弃用期”（旧功能退出前的过渡时间），让我指出它在哪里起作用。说明离完成“软件包、快速入门和兼容矩阵”还差哪一步。

I am new to SDK publishing. Ask who will use the result and what materials I have. Demonstrate Deprecation period (Window before retiring a feature) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Package, quickstart and support matrix.

**中阶 · Compare**

为「开发者工具包发布」准备两版“软件包、快速入门和兼容矩阵”。先列所需材料（最小示例、运行环境、期望状态和还原点），缺项留空。A 按正常条件试作，B 只引入“旧示例调用已更名的函数”。对照“弃用期”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for SDK publishing. Target — Package, quickstart and support matrix. Gather the inputs (A minimal example, environment, expected state and restore point) and mark gaps. Build a baseline, then vary only this condition — Example calls a renamed function. Use Deprecation period to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「开发者工具包发布」的交付评审，审查[我的样稿与原始记录]。验收对象为“软件包、快速入门和兼容矩阵”。先独立判断，再处理“旧示例调用已更名的函数”。用“弃用期”复核这一方案——并列新旧调用与截止版本，给迁移留时间。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for SDK publishing. Deliverable — Package, quickstart and support matrix. Record your judgment before testing this change — Example calls a renamed function. Evaluate the following proposal using Deprecation period — Show both calls and a sunset version to allow migration. Repeat in a clean environment. Local settings can conceal missing dependencies. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

旧示例调用已更名的函数。并列新旧调用与截止版本，给迁移留时间。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。

Example calls a renamed function. Show both calls and a sunset version to allow migration. Repeat in a clean environment. Local settings can conceal missing dependencies.

### 122　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[读懂陌生代码库 · Codebase walkthroughs](unit-02.md#k06-01) | [入口点 · Entry point](atlas-13.md#k06-01) | [实际解析的入口路径<br>resolved entry path](studio-06.md#t06-01) |
| 02　[后端服务与接口设计 · Back ends and APIs](unit-02.md#k06-04) | [幂等性 · Idempotency](atlas-13.md#k06-04) | [重放后的新增记录数<br>new records after replay](studio-06.md#t06-04) |
| 03　[桌面应用与跨平台打包 · Desktop apps and packaging](unit-02.md#k06-06) | [运行时依赖 · Runtime dependency](atlas-13.md#k06-06) | [不可用功能和降级提示<br>disabled feature and fallback](studio-06.md#t06-06) |
| 04　[代码审查与重构 · Code reviews and refactoring](unit-03.md#k06-11) | [圈复杂度 · Cyclomatic complexity](atlas-13.md#k06-11) | [新增独立判断分支数<br>new independent branches](studio-06.md#t06-11) |
| 05　[测试设计与回归用例 · Test planning and regression suites](unit-03.md#k06-12) | [边界条件 · Edge case](atlas-13.md#k06-12) | [空输入的预期返回值<br>expected empty result](studio-06.md#t06-12) |
| 06　[Git 协作与版本发布 · Git workflows and releases](unit-03.md#k06-13) | [语义化版本 · Semantic versioning](atlas-13.md#k06-13) | [受影响的调用方字段<br>affected client field](studio-06.md#t06-13) |
| 07　[开发文档与接口示例 · Developer docs and API examples](unit-03.md#k06-14) | [契约测试 · Contract test](atlas-13.md#k06-14) | [空值下消费方预期<br>consumer expectation for null](studio-06.md#t06-14) |
| 08　[旧系统升级与兼容性 · Legacy modernization and compatibility](unit-03.md#k06-17) | [向后兼容 · Backward compatibility](atlas-13.md#k06-17) | [旧版载入时的默认行为<br>legacy loading defaults](studio-06.md#t06-17) |
| 09　[开发环境与容器配置 · Environments and containers](unit-13.md#k40-02) | [镜像构建 · Image build](atlas-17.md#k40-02) | [基础版本与制品记录<br>base version and artefact record](studio-40.md#t40-02) |
| 10　[持续集成与部署流水线 · CI/CD pipelines](unit-13.md#k40-03) | [流水线门禁 · Pipeline gate](atlas-17.md#k40-03) | [尚未完成的必检项目<br>pending required check](studio-40.md#t40-03) |
| 11　[安全更新与依赖维护 · Patching and dependency hygiene](unit-13.md#k40-11) | [依赖锁定 · Dependency lock](atlas-18.md#k40-11) | [组件锁定版本差异<br>locked component version gap](studio-40.md#t40-11) |
| 12　[打包、签名与卸载 · Packaging and removal](unit-19.md#k64-15) | [安装包 · Installer](atlas-26.md#kt64-05) <br>[应用签名 · App signing](atlas-25.md#kt62-08) <br>[构建产物 · Build artifact](atlas-25.md#kt61-39) | [安装与卸载核对表<br>install and removal checks](project-64.md#s15) |
| 13　[兼容升级 · Updates and compatibility](unit-19.md#k64-16) | [自动更新 · Automatic update](atlas-26.md#kt64-06) <br>[语义化版本 · Semantic versioning](atlas-13.md#k06-13) <br>[向后兼容 · Backward compatibility](atlas-13.md#k06-17) <br>[变更日志 · Changelog](atlas-13.md#k05-14) | [旧版配置兼容表<br>legacy settings test](project-64.md#s16) |
| 14　[交付与故障支持 · Delivery and support](unit-19.md#k64-17) | [验收标准 · Acceptance criteria](atlas-15.md#k21-12) <br>[工单优先级 · Ticket priority](atlas-17.md#k33-11) <br>[升级路径 · Escalation path](atlas-17.md#k33-12) <br>[回滚 · Rollback](atlas-07.md#ko17-27) | [故障交接单<br>support ticket](project-64.md#s17) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f03)　·　[哈佛大学 CS50 · Python 单元测试讲义 · Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)　·　[康奈尔大学教学创新中心 · 课程设计指南 · Cornell Center for Teaching Innovation · Course design guide](https://teaching.cornell.edu/teaching-resources/preparing-teach/designing-your-course)

**延伸阅读 · Companion studies**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　·　[R04 即时学习 · Immediate learning](STUDIO-RESEARCH.md#r04)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-03.md#l121)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-03.md#l123)

---

<a id="l123"></a>

## 123　命令行工具开发 · Command-line tools

**交付 · Deliverable**　可安装命令、帮助页和批处理样例 · Installable command, help and batch examples

17 个技能分区 · units　/　56 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f03)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备最小示例、运行环境、期望状态和还原点，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A minimal example, environment, expected state and restore point.

2. **试作 · Prototype**　把“可安装命令、帮助页和批处理样例”缩成能单独检查的一个样本，用“退出码”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Installable command, help and batch examples). Annotate the first decision involving Exit status. Save the original.

3. **变式 · Stress test**　加入“十份文件有两份失败”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Two of ten files fail. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　约定部分失败码，防止下游当成全成功。按同一方法完成其余部分，交付“可安装命令、帮助页和批处理样例”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Signal partial failure so callers avoid false success. Apply the check across the full deliverable (Installable command, help and batch examples). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 退出码 · Exit status

用数字把结果传给调用者

Numeric outcome for a calling process

![退出码 · Exit status · 十份文件有两份失败 · Two of ten files fail → 约定部分失败码，防止下游当成全成功 · Signal partial failure so callers avoid false success](figures/lab-123.png)

**初阶 · Start**

我是第一次做「命令行工具开发」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“退出码”（用数字把结果传给调用者），让我指出它在哪里起作用。说明离完成“可安装命令、帮助页和批处理样例”还差哪一步。

I am new to Command-line tools. Ask who will use the result and what materials I have. Demonstrate Exit status (Numeric outcome for a calling process) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Installable command, help and batch examples.

**中阶 · Compare**

为「命令行工具开发」准备两版“可安装命令、帮助页和批处理样例”。先列所需材料（最小示例、运行环境、期望状态和还原点），缺项留空。A 按正常条件试作，B 只引入“十份文件有两份失败”。对照“退出码”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Command-line tools. Target — Installable command, help and batch examples. Gather the inputs (A minimal example, environment, expected state and restore point) and mark gaps. Build a baseline, then vary only this condition — Two of ten files fail. Use Exit status to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「命令行工具开发」的交付评审，审查[我的样稿与原始记录]。验收对象为“可安装命令、帮助页和批处理样例”。先独立判断，再处理“十份文件有两份失败”。用“退出码”复核这一方案——约定部分失败码，防止下游当成全成功。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Command-line tools. Deliverable — Installable command, help and batch examples. Record your judgment before testing this change — Two of ten files fail. Evaluate the following proposal using Exit status — Signal partial failure so callers avoid false success. Repeat in a clean environment. Local settings can conceal missing dependencies. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

十份文件有两份失败。约定部分失败码，防止下游当成全成功。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。

Two of ten files fail. Signal partial failure so callers avoid false success. Repeat in a clean environment. Local settings can conceal missing dependencies.

### 123　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[读懂陌生代码库 · Codebase walkthroughs](unit-02.md#k06-01) | [入口点 · Entry point](atlas-13.md#k06-01) | [实际解析的入口路径<br>resolved entry path](studio-06.md#t06-01) |
| 02　[算法讲解与复杂度比较 · Algorithm comparisons](unit-02.md#k06-02) | [时间复杂度 · Time complexity](atlas-13.md#k06-02) | [规模与操作次数比<br>input and operation ratios](studio-06.md#t06-02) |
| 03　[批量文件处理脚本 · Batch file scripts](unit-02.md#k06-10) | [原子写入 · Atomic write](atlas-13.md#k06-10) | [中断后保留的完整版本<br>intact version after interruption](studio-06.md#t06-10) |
| 04　[代码审查与重构 · Code reviews and refactoring](unit-03.md#k06-11) | [圈复杂度 · Cyclomatic complexity](atlas-13.md#k06-11) | [新增独立判断分支数<br>new independent branches](studio-06.md#t06-11) |
| 05　[测试设计与回归用例 · Test planning and regression suites](unit-03.md#k06-12) | [边界条件 · Edge case](atlas-13.md#k06-12) | [空输入的预期返回值<br>expected empty result](studio-06.md#t06-12) |
| 06　[Git 协作与版本发布 · Git workflows and releases](unit-03.md#k06-13) | [语义化版本 · Semantic versioning](atlas-13.md#k06-13) | [受影响的调用方字段<br>affected client field](studio-06.md#t06-13) |
| 07　[开发文档与接口示例 · Developer docs and API examples](unit-03.md#k06-14) | [契约测试 · Contract test](atlas-13.md#k06-14) | [空值下消费方预期<br>consumer expectation for null](studio-06.md#t06-14) |
| 08　[多文件数据清洗 · Cleaning data across files](unit-03.md#k06-15) | [脏数据标记 · Dirty flag](atlas-13.md#k06-15) | [原始空白和真零计数<br>original blanks and actual zeros](studio-06.md#t06-15) |
| 09　[本地目录与路径 · Local paths](unit-19.md#k64-02) | [路径解析 · Path resolution](atlas-07.md#ko17-13) <br>[文件扩展名 · File extension](atlas-07.md#ko17-14) <br>[工作目录 · Working directory](atlas-07.md#ko17-17) <br>[相对路径 · Relative path](atlas-07.md#ko17-23) <br>[绝对路径 · Absolute path](atlas-07.md#ko17-24) <br>[路径拼接 · Path joining](atlas-07.md#ko17-29) <br>[文件编码 · File encoding](atlas-07.md#ko17-30) | [路径与扩展名样例<br>path fixtures](project-64.md#s02) |
| 10　[批量预览 · Batch preview](unit-19.md#k64-06) | [空跑 · Dry run](atlas-26.md#kt87-03) <br>[只读控件 · Read-only control](atlas-07.md#ko16-26) <br>[批处理 · Batch processing](atlas-21.md#kx11-3a) | [更名前后对照表<br>rename preview](project-64.md#s06) |
| 11　[文件操作与撤销 · File changes and undo](unit-19.md#k64-07) | [操作日志 · Operation journal](atlas-26.md#kt64-04) <br>[原子写入 · Atomic write](atlas-13.md#k06-10) <br>[可撤销操作 · Undoable action](atlas-07.md#ko16-9) <br>[回滚 · Rollback](atlas-07.md#ko17-27) | [可撤回操作序列<br>reversible actions](project-64.md#s07) |
| 12　[进度、线程与取消 · Progress and cancellation](unit-19.md#k64-08) | [后台工作线程 · Worker thread](atlas-26.md#kt64-03) <br>[异步任务 · Async task](atlas-07.md#ko16-59) <br>[竞态条件 · Race condition](atlas-07.md#ko16-62) <br>[资源释放 · Resource cleanup](atlas-07.md#ko17-32) | [中途取消时序图<br>cancellation timeline](project-64.md#s08) |
| 13　[本地偏好设置 · Preferences](unit-19.md#k64-09) | [本地持久化 · Local persistence](atlas-07.md#ko16-15) <br>[数据模型 · Data model](atlas-07.md#ko16-45) <br>[序列化 · Serialization](atlas-07.md#ko16-53) <br>[反序列化 · Deserialization](atlas-07.md#ko16-54) <br>[向后兼容 · Backward compatibility](atlas-13.md#k06-17) | [重启后的选项值<br>reopened preferences](project-64.md#s09) |
| 14　[错误提示与找回 · Error recovery](unit-19.md#k64-10) | [错误消息 · Error message](atlas-07.md#ko17-21) <br>[异常处理 · Exception handling](atlas-07.md#ko17-25) <br>[文件未找到 · FileNotFoundError](atlas-07.md#ko17-44) <br>[目录误作文件 · IsADirectoryError](atlas-07.md#ko17-45) <br>[非目录错误 · NotADirectoryError](atlas-07.md#ko17-46) <br>[权限错误 · PermissionError](atlas-07.md#ko17-47) <br>[解码错误 · UnicodeDecodeError](atlas-07.md#ko17-48) <br>[编码错误 · UnicodeEncodeError](atlas-07.md#ko17-49) <br>[操作日志 · Operation journal](atlas-26.md#kt64-04) | [每类错误的恢复入口<br>recovery per error](project-64.md#s10) |
| 15　[日志和复现 · Logging and reproduction](unit-19.md#k64-13) | [实际行为 · Actual behavior](atlas-07.md#ko17-4) <br>[调用栈 · Call stack](atlas-07.md#ko17-5) <br>[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6) <br>[回归测试 · Regression testing](atlas-07.md#ko17-9) <br>[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10) <br>[日志级别 · Log level](atlas-08.md#ko17-61) <br>[结构化日志 · Structured logging](atlas-08.md#ko17-62) <br>[根因分析 · Root cause analysis](atlas-08.md#ko17-75) | [最小失败目录<br>minimal failing folder](project-64.md#s13) |
| 16　[自动化测试 · Automated tests](unit-19.md#k64-14) | [边界条件 · Edge case](atlas-13.md#k06-12) <br>[单元测试 · Unit test](atlas-07.md#ko16-66) <br>[集成测试 · Integration test](atlas-07.md#ko16-67) <br>[端到端测试 · End-to-end test](atlas-07.md#ko16-68) <br>[测试替身 · Test double](atlas-07.md#ko16-69) <br>[测试夹具 · Test fixture](atlas-07.md#ko17-26) <br>[清理阶段 · Teardown](atlas-08.md#ko17-71) | [临时目录回归测试<br>fixture test](project-64.md#s14) |
| 17　[打包、签名与卸载 · Packaging and removal](unit-19.md#k64-15) | [安装包 · Installer](atlas-26.md#kt64-05) <br>[应用签名 · App signing](atlas-25.md#kt62-08) <br>[构建产物 · Build artifact](atlas-25.md#kt61-39) | [安装与卸载核对表<br>install and removal checks](project-64.md#s15) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f03)　·　[哈佛大学 CS50 · Python 单元测试讲义 · Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)　·　[斯坦福大学图书馆 · 研究元数据教学指南 · Stanford Libraries · Metadata teaching guide](https://guides.library.stanford.edu/research-metadata)

**延伸阅读 · Companion studies**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　·　[R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-03.md#l122)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-03.md#l124)

---

<a id="l124"></a>

## 124　跨端组件库建设 · Component library engineering

**交付 · Deliverable**　可运行组件、用例与升级记录 · Working components, examples and migration notes

21 个技能分区 · units　/　104 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f03)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备最小示例、运行环境、期望状态和还原点，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A minimal example, environment, expected state and restore point.

2. **试作 · Prototype**　把“可运行组件、用例与升级记录”缩成能单独检查的一个样本，用“视觉回归测试”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Working components, examples and migration notes). Annotate the first decision involving Visual regression test. Save the original.

3. **变式 · Stress test**　加入“一端按钮文字溢出”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Button clips on one platform. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　锁定字体和宽度再比较，排除环境噪声。按同一方法完成其余部分，交付“可运行组件、用例与升级记录”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Fix fonts and width to isolate layout changes. Apply the check across the full deliverable (Working components, examples and migration notes). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 视觉回归测试 · Visual regression test

用截图差异发现外观变化

Compare screenshots for visual changes

![视觉回归测试 · Visual regression test · 一端按钮文字溢出 · Button clips on one platform → 锁定字体和宽度再比较，排除环境噪声 · Fix fonts and width to isolate layout changes](figures/lab-124.png)

**初阶 · Start**

我是第一次做「跨端组件库建设」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“视觉回归测试”（用截图差异发现外观变化），让我指出它在哪里起作用。说明离完成“可运行组件、用例与升级记录”还差哪一步。

I am new to Component library engineering. Ask who will use the result and what materials I have. Demonstrate Visual regression test (Compare screenshots for visual changes) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Working components, examples and migration notes.

**中阶 · Compare**

为「跨端组件库建设」准备两版“可运行组件、用例与升级记录”。先列所需材料（最小示例、运行环境、期望状态和还原点），缺项留空。A 按正常条件试作，B 只引入“一端按钮文字溢出”。对照“视觉回归测试”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Component library engineering. Target — Working components, examples and migration notes. Gather the inputs (A minimal example, environment, expected state and restore point) and mark gaps. Build a baseline, then vary only this condition — Button clips on one platform. Use Visual regression test to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「跨端组件库建设」的交付评审，审查[我的样稿与原始记录]。验收对象为“可运行组件、用例与升级记录”。先独立判断，再处理“一端按钮文字溢出”。用“视觉回归测试”复核这一方案——锁定字体和宽度再比较，排除环境噪声。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Component library engineering. Deliverable — Working components, examples and migration notes. Record your judgment before testing this change — Button clips on one platform. Evaluate the following proposal using Visual regression test — Fix fonts and width to isolate layout changes. Repeat in a clean environment. Local settings can conceal missing dependencies. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

一端按钮文字溢出。锁定字体和宽度再比较，排除环境噪声。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。

Button clips on one platform. Fix fonts and width to isolate layout changes. Repeat in a clean environment. Local settings can conceal missing dependencies.

### 124　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[关键任务流程与线框图 · Task flows and wireframes](unit-12.md#k37-03) | [关键用户路径 · Critical user journey](atlas-17.md#k37-03) | [首次被要求登录的位置<br>first authentication prompt](studio-37.md#t37-03) |
| 02　[移动应用页面与导航 · Mobile navigation and screens](unit-12.md#k37-05) | [底部标签栏 · Bottom tab bar](atlas-17.md#k37-05) | [末项可见与可触区域<br>last tab visibility and target](studio-37.md#t37-05) |
| 03　[登录、表单与错误提示 · Sign-in, forms and errors](unit-12.md#k37-06) | [字段级校验 · Field-level validation](atlas-17.md#k37-06) | [空格处理前后的字段值<br>field before and after trimming](studio-37.md#t37-06) |
| 04　[后台管理与仪表盘布局 · Admin and dashboard layouts](unit-12.md#k37-07) | [操作优先级 · Action priority](atlas-17.md#k37-07) | [首击位置与用户意图<br>first click and intent](studio-37.md#t37-07) |
| 05　[界面微文案与新手引导 · UX writing and onboarding](unit-12.md#k37-08) | [空状态 · Empty state](atlas-17.md#k37-08) | [加载中与无结果的不同提示<br>loading versus empty messages](studio-37.md#t37-08) |
| 06　[多端响应式布局 · Responsive layouts](unit-12.md#k37-09) | [断点策略 · Breakpoint strategy](atlas-17.md#k37-09) | [横屏后的内容重排顺序<br>landscape order](studio-37.md#t37-09) |
| 07　[组件库与设计规范 · Component libraries and design systems](unit-12.md#k37-10) | [组件变体 · Component variant](atlas-17.md#k37-10) | [禁用原因的可发现性<br>discoverability of disabled reason](studio-37.md#t37-10) |
| 08　[深色主题与配色适配 · Dark themes and color modes](unit-12.md#k37-11) | [对比度阈值 · Contrast threshold](atlas-17.md#k37-11) | [两种主题下同一文字对比度<br>text contrast under both themes](studio-37.md#t37-11) |
| 09　[交互原型与微动效 · Prototypes and microinteractions](unit-12.md#k37-12) | [过渡时长 · Transition duration](atlas-17.md#k37-12) | [减动后剩余的状态反馈<br>state cue under reduced motion](studio-37.md#t37-12) |
| 10　[可用性测试与改版 · Usability studies and redesign](unit-12.md#k37-13) | [任务完成率 · Task success rate](atlas-17.md#k37-13) | [独立完成和求助完成的人数<br>assisted and independent completions](studio-37.md#t37-13) |
| 11　[设计交付与还原验收 · Design handoff and QA](unit-12.md#k37-14) | [标注尺寸 · Dimension annotation](atlas-17.md#k37-14) | [统一单位后的实际尺寸差<br>size difference in shared units](studio-37.md#t37-14) |
| 12　[页面布局与栅格 · Layout and grids](unit-19.md#k61-07) | [流式网格 · Fluid grid](atlas-25.md#kt61-20) <br>[视觉层级 · Visual hierarchy](atlas-23.md#kx37-1b) <br>[线框图 · Wireframe](atlas-23.md#kx37-3b) <br>[网格系统 · Grid system](atlas-01.md#ko2-5) <br>[视觉动线 · Visual flow](atlas-01.md#ko2-7) <br>[留白 · White space](atlas-01.md#ko2-24) <br>[基线网格 · Baseline grid](atlas-01.md#ko2-28) <br>[行长 · Line length](atlas-01.md#ko2-38) <br>[分栏 · Columns](atlas-01.md#ko2-44) <br>[栏间距 · Gutter](atlas-01.md#ko2-45) <br>[版心 · Type area](atlas-01.md#ko2-46) <br>[模块网格 · Modular grid](atlas-01.md#ko2-47) <br>[跨栏 · Column span](atlas-01.md#ko2-48) <br>[邻近原则 · Proximity](atlas-01.md#ko2-49) | [宽窄屏栅格图<br>grid at two widths](project-61.md#s07) |
| 13　[网站配色 · Colour system](unit-19.md#k61-08) | [互补色 · Complementary colors](atlas-11.md#ko32-1) <br>[类似色 · Analogous colors](atlas-11.md#ko32-2) <br>[分裂互补 · Split complement](atlas-11.md#ko32-3) <br>[冷暖对比 · Warm–cool contrast](atlas-11.md#ko32-4) <br>[强调色 · Accent color](atlas-11.md#ko32-5) <br>[低明度配色 · Dark color palette](atlas-11.md#ko32-6) <br>[自然色系 · Earth tones](atlas-11.md#ko32-7) <br>[霓虹配色 · Neon palette](atlas-11.md#ko32-8) <br>[无彩色 · Achromatic palette](atlas-11.md#ko32-9) <br>[近中性色 · Near neutrals](atlas-11.md#ko32-11) <br>[饱和度对比 · Saturation contrast](atlas-11.md#ko32-12) <br>[色相 · Hue](atlas-11.md#ko32-15) <br>[明度 · Value](atlas-11.md#ko32-16) <br>[饱和度 · Saturation](atlas-11.md#ko32-17) <br>[单色配色 · Monochromatic scheme](atlas-11.md#ko32-18) <br>[三等分配色 · Triadic scheme](atlas-11.md#ko32-19) <br>[双互补色 · Tetradic scheme](atlas-11.md#ko32-20) <br>[色彩面积比 · Color proportion](atlas-11.md#ko32-22) <br>[同时对比 · Simultaneous contrast](atlas-11.md#ko32-23) <br>[色域 · Color gamut](atlas-11.md#ko32-24) <br>[对比度阈值 · Contrast threshold](atlas-17.md#k37-11) <br>[对比度 · Contrast ratio](atlas-20.md#k56-07) | [语义色与对比表<br>colour roles and contrast](project-61.md#s08) |
| 14　[网页字体 · Web typography](unit-19.md#k61-09) | [双语排版 · Bilingual typography](atlas-01.md#ko2-18) <br>[字距 · Tracking](atlas-01.md#ko2-21) <br>[行距 · Leading](atlas-01.md#ko2-22) <br>[孤行 · Orphan line](atlas-01.md#ko2-32) <br>[字体家族 · Typeface family](atlas-01.md#ko2-33) <br>[字重 · Font weight](atlas-01.md#ko2-34) <br>[字宽 · Type width](atlas-01.md#ko2-35) <br>[字号 · Type size](atlas-01.md#ko2-36) <br>[小写字高 · x-height](atlas-01.md#ko2-37) <br>[段前距 · Space before](atlas-01.md#ko2-39) <br>[齐左 · Flush left](atlas-01.md#ko2-40) <br>[两端对齐 · Justification](atlas-01.md#ko2-41) <br>[悬挂标点 · Hanging punctuation](atlas-01.md#ko2-42) <br>[避头尾 · Line breaking rules](atlas-01.md#ko2-43) | [中英混排字样<br>bilingual type specimen](project-61.md#s09) |
| 15　[交互动效 · Motion and feedback](unit-19.md#k61-13) | [过渡时长 · Transition duration](atlas-17.md#k37-12) <br>[缓动曲线 · Easing curve](atlas-14.md#k16-10) <br>[尾沿防抖 · Trailing debounce](atlas-21.md#kx06-3a) <br>[节流 · Throttle](atlas-21.md#kx06-3b) <br>[响应式更新 · Reactive update](atlas-07.md#ko16-13) <br>[事件冒泡 · Event bubbling](atlas-07.md#ko16-55) <br>[事件委托 · Event delegation](atlas-07.md#ko16-56) | [减少动态效果的替代帧<br>reduced-motion frame](project-61.md#s13) |
| 16　[响应式设计 · Responsive layouts](unit-19.md#k61-14) | [容器查询 · Container query](atlas-25.md#kt61-19) <br>[响应式断点 · Responsive breakpoint](atlas-13.md#k06-03) <br>[断点策略 · Breakpoint strategy](atlas-17.md#k37-09) <br>[触控目标 · Touch target](atlas-20.md#k56-10) <br>[安全区域 · Safe area](atlas-25.md#kt62-04) | [横屏与竖屏对照<br>portrait and landscape pair](project-61.md#s14) |
| 17　[前端组件 · Frontend components](unit-19.md#k61-15) | [设计令牌 · Design token](atlas-25.md#kt61-21) <br>[加载骨架 · Skeleton screen](atlas-25.md#kt61-40) <br>[组件变体 · Component variant](atlas-17.md#k37-10) <br>[字段级校验 · Field-level validation](atlas-17.md#k37-06) <br>[内联校验 · Inline validation](atlas-23.md#kx37-6a) <br>[提交后校验 · Post-submission validation](atlas-23.md#kx37-6b) <br>[微文案 · Microcopy](atlas-23.md#kx37-8a) <br>[表单重置 · Form reset](atlas-07.md#ko16-1) <br>[空值校验 · Missing input validation](atlas-07.md#ko16-19) <br>[空状态 · Empty state](atlas-07.md#ko16-23) <br>[语义化标记 · Semantic HTML](atlas-07.md#ko16-31) <br>[焦点管理 · Focus management](atlas-07.md#ko16-37) <br>[可访问名称 · Accessible name](atlas-07.md#ko16-39) <br>[动态播报区 · ARIA live region](atlas-07.md#ko16-40) <br>[内联校验 · Inline validation](atlas-07.md#ko16-41) <br>[乐观更新 · Optimistic update](atlas-07.md#ko16-42) | [卡片状态表<br>card state table](project-61.md#s15) |
| 18　[网站测试与无障碍 · Testing and accessibility](unit-19.md#k61-29) | [任务完成率 · Task success rate](atlas-17.md#k37-13) <br>[标注尺寸 · Dimension annotation](atlas-17.md#k37-14) <br>[替代文字 · Alt text](atlas-20.md#k56-01) <br>[图表转述 · Chart transcription](atlas-20.md#k56-02) <br>[声响标注 · Sound cue labeling](atlas-20.md#k56-03) <br>[口述影像 · Audio description](atlas-20.md#k56-04) <br>[焦点顺序 · Focus order](atlas-20.md#k56-05) <br>[朗读断句 · Reader phrasing](atlas-20.md#k56-06) <br>[对比度 · Contrast ratio](atlas-20.md#k56-07) <br>[标签结构 · Tagged structure](atlas-20.md#k56-08) <br>[短句改写 · Short sentence rewrite](atlas-20.md#k56-09) <br>[触控目标 · Touch target](atlas-20.md#k56-10) <br>[验收测试 · Acceptance testing](atlas-07.md#ko16-10) <br>[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18) <br>[无障碍访问 · Accessibility](atlas-07.md#ko16-20) <br>[测试用例 · Test case](atlas-07.md#ko16-27) <br>[焦点指示器 · Focus indicator](atlas-07.md#ko16-38) <br>[单元测试 · Unit test](atlas-07.md#ko16-66) <br>[集成测试 · Integration test](atlas-07.md#ko16-67) <br>[端到端测试 · End-to-end test](atlas-07.md#ko16-68) <br>[测试替身 · Test double](atlas-07.md#ko16-69) <br>[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6) <br>[回归测试 · Regression testing](atlas-07.md#ko17-9) | [纯键盘走查日志<br>keyboard walkthrough](project-61.md#s29) |
| 19　[键盘操作与焦点检查 · Keyboard and focus audits](unit-17.md#k56-05) | [焦点顺序 · Focus order](atlas-20.md#k56-05) | [关闭后实际返回的焦点<br>focus destination after dismissal](studio-56.md#t56-05) |
| 20　[色觉差异与对比度检查 · Color and contrast checks](unit-17.md#k56-07) | [对比度 · Contrast ratio](atlas-20.md#k56-07) | [去色后仍可辨认的状态<br>state recognisable without colour](studio-56.md#t56-07) |
| 21　[适老界面与大字版 · Large print and age-friendly interfaces](unit-17.md#k56-10) | [触控目标 · Touch target](atlas-20.md#k56-10) | [相邻目标的间距与误触记录<br>spacing and accidental hits](studio-56.md#t56-10) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f03)　·　[哈佛大学 CS50 · Python 单元测试讲义 · Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)　·　[斯坦福大学 · CS147 项目作业 · Stanford University · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)

**延伸阅读 · Companion studies**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　·　[R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-03.md#l123)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-03.md#l125)

---

<a id="l125"></a>

## 125　自动化测试体系 · Test automation

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C598　跨浏览器视觉回归实验室 · Visual regression lab](prompts/cases-05.md#c598)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-05.md#c598)

> 按[跨浏览器截图]排除动态时间区域，分类字体、错位和截断差异。
>
> Mask changing timestamps in [screenshots]. Classify font, layout and clipping differences.

**交付 · Deliverable**　回归套件、测试数据和失败报告 · Regression suite, fixtures and failure reports

16 个技能分区 · units　/　35 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f03)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备最小示例、运行环境、期望状态和还原点，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A minimal example, environment, expected state and restore point.

2. **试作 · Prototype**　把“回归套件、测试数据和失败报告”缩成能单独检查的一个样本，用“不稳定测试”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Regression suite, fixtures and failure reports). Annotate the first decision involving Flaky test. Save the original.

3. **变式 · Stress test**　加入“只在整套测试时失败”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Fails only in the full suite. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　打乱执行顺序找共享状态，重跑绿灯会掩盖问题。按同一方法完成其余部分，交付“回归套件、测试数据和失败报告”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Shuffle tests to expose shared state hidden by reruns. Apply the check across the full deliverable (Regression suite, fixtures and failure reports). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 不稳定测试 · Flaky test

同一版本有时通过有时失败

Intermittent outcomes on one build

![不稳定测试 · Flaky test · 只在整套测试时失败 · Fails only in the full suite → 打乱执行顺序找共享状态，重跑绿灯会掩盖问题 · Shuffle tests to expose shared state hidden by reruns](figures/lab-125.png)

**初阶 · Start**

我是第一次做「自动化测试体系」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“不稳定测试”（同一版本有时通过有时失败），让我指出它在哪里起作用。说明离完成“回归套件、测试数据和失败报告”还差哪一步。

I am new to Test automation. Ask who will use the result and what materials I have. Demonstrate Flaky test (Intermittent outcomes on one build) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Regression suite, fixtures and failure reports.

**中阶 · Compare**

为「自动化测试体系」准备两版“回归套件、测试数据和失败报告”。先列所需材料（最小示例、运行环境、期望状态和还原点），缺项留空。A 按正常条件试作，B 只引入“只在整套测试时失败”。对照“不稳定测试”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Test automation. Target — Regression suite, fixtures and failure reports. Gather the inputs (A minimal example, environment, expected state and restore point) and mark gaps. Build a baseline, then vary only this condition — Fails only in the full suite. Use Flaky test to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「自动化测试体系」的交付评审，审查[我的样稿与原始记录]。验收对象为“回归套件、测试数据和失败报告”。先独立判断，再处理“只在整套测试时失败”。用“不稳定测试”复核这一方案——打乱执行顺序找共享状态，重跑绿灯会掩盖问题。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Test automation. Deliverable — Regression suite, fixtures and failure reports. Record your judgment before testing this change — Fails only in the full suite. Evaluate the following proposal using Flaky test — Shuffle tests to expose shared state hidden by reruns. Repeat in a clean environment. Local settings can conceal missing dependencies. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

只在整套测试时失败。打乱执行顺序找共享状态，重跑绿灯会掩盖问题。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。

Fails only in the full suite. Shuffle tests to expose shared state hidden by reruns. Repeat in a clean environment. Local settings can conceal missing dependencies.

### 125　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[读懂陌生代码库 · Codebase walkthroughs](unit-02.md#k06-01) | [入口点 · Entry point](atlas-13.md#k06-01) | [实际解析的入口路径<br>resolved entry path](studio-06.md#t06-01) |
| 02　[后端服务与接口设计 · Back ends and APIs](unit-02.md#k06-04) | [幂等性 · Idempotency](atlas-13.md#k06-04) | [重放后的新增记录数<br>new records after replay](studio-06.md#t06-04) |
| 03　[代码审查与重构 · Code reviews and refactoring](unit-03.md#k06-11) | [圈复杂度 · Cyclomatic complexity](atlas-13.md#k06-11) | [新增独立判断分支数<br>new independent branches](studio-06.md#t06-11) |
| 04　[测试设计与回归用例 · Test planning and regression suites](unit-03.md#k06-12) | [边界条件 · Edge case](atlas-13.md#k06-12) | [空输入的预期返回值<br>expected empty result](studio-06.md#t06-12) |
| 05　[Git 协作与版本发布 · Git workflows and releases](unit-03.md#k06-13) | [语义化版本 · Semantic versioning](atlas-13.md#k06-13) | [受影响的调用方字段<br>affected client field](studio-06.md#t06-13) |
| 06　[开发文档与接口示例 · Developer docs and API examples](unit-03.md#k06-14) | [契约测试 · Contract test](atlas-13.md#k06-14) | [空值下消费方预期<br>consumer expectation for null](studio-06.md#t06-14) |
| 07　[开发环境与容器配置 · Environments and containers](unit-13.md#k40-02) | [镜像构建 · Image build](atlas-17.md#k40-02) | [基础版本与制品记录<br>base version and artefact record](studio-40.md#t40-02) |
| 08　[持续集成与部署流水线 · CI/CD pipelines](unit-13.md#k40-03) | [流水线门禁 · Pipeline gate](atlas-17.md#k40-03) | [尚未完成的必检项目<br>pending required check](studio-40.md#t40-03) |
| 09　[事故响应与复盘 · Incident response and postmortems](unit-13.md#k40-07) | [事后复盘 · Post-incident review](atlas-18.md#k40-07) | [事件发生与日志写入时间<br>event and ingestion timestamps](studio-40.md#t40-07) |
| 10　[安全更新与依赖维护 · Patching and dependency hygiene](unit-13.md#k40-11) | [依赖锁定 · Dependency lock](atlas-18.md#k40-11) | [组件锁定版本差异<br>locked component version gap](studio-40.md#t40-11) |
| 11　[跨平台验证 · Portability](unit-19.md#k64-11) | [运行时依赖 · Runtime dependency](atlas-13.md#k06-06) <br>[断点策略 · Breakpoint strategy](atlas-17.md#k37-09) <br>[文件编码 · File encoding](atlas-07.md#ko17-30) <br>[差分测试 · Differential testing](atlas-08.md#ko17-64) | [双系统文件名样本<br>cross-system filenames](project-64.md#s11) |
| 12　[内存与耗时 · Memory and time](unit-19.md#k64-12) | [时间复杂度 · Time complexity](atlas-13.md#k06-02) <br>[空间复杂度 · Space complexity](atlas-07.md#ko16-72) <br>[资源释放 · Resource cleanup](atlas-07.md#ko17-32) <br>[监视表达式 · Watch expression](atlas-08.md#ko17-60) | [小批与大批耗时<br>batch timings](project-64.md#s12) |
| 13　[日志和复现 · Logging and reproduction](unit-19.md#k64-13) | [实际行为 · Actual behavior](atlas-07.md#ko17-4) <br>[调用栈 · Call stack](atlas-07.md#ko17-5) <br>[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6) <br>[回归测试 · Regression testing](atlas-07.md#ko17-9) <br>[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10) <br>[日志级别 · Log level](atlas-08.md#ko17-61) <br>[结构化日志 · Structured logging](atlas-08.md#ko17-62) <br>[根因分析 · Root cause analysis](atlas-08.md#ko17-75) | [最小失败目录<br>minimal failing folder](project-64.md#s13) |
| 14　[自动化测试 · Automated tests](unit-19.md#k64-14) | [边界条件 · Edge case](atlas-13.md#k06-12) <br>[单元测试 · Unit test](atlas-07.md#ko16-66) <br>[集成测试 · Integration test](atlas-07.md#ko16-67) <br>[端到端测试 · End-to-end test](atlas-07.md#ko16-68) <br>[测试替身 · Test double](atlas-07.md#ko16-69) <br>[测试夹具 · Test fixture](atlas-07.md#ko17-26) <br>[清理阶段 · Teardown](atlas-08.md#ko17-71) | [临时目录回归测试<br>fixture test](project-64.md#s14) |
| 15　[异常重试与重复执行检查 · Retries and duplicate prevention](unit-04.md#k11-11) | [幂等性 · Idempotency](atlas-14.md#k11-11) | [重试后的唯一结果数<br>distinct outcomes after retries](studio-11.md#t11-11) |
| 16　[模型效果评测与回归 · Model evaluations and regression](unit-04.md#k11-12) | [回归测试 · Regression test](atlas-14.md#k11-12) | [修复前后同组测试记录<br>matched regression results](studio-11.md#t11-12) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f03)　·　[哈佛大学 CS50 · Python 单元测试讲义 · Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)　·　[斯坦福大学图书馆 · 研究元数据教学指南 · Stanford Libraries · Metadata teaching guide](https://guides.library.stanford.edu/research-metadata)

**延伸阅读 · Companion studies**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　·　[R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-03.md#l124)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-03.md#l126)

---

<a id="l126"></a>

## 126　持续集成与发布平台 · Build and release automation

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C602　内部开发者自助平台 · Internal developer platform](prompts/cases-06.md#c602)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-06.md#c602)

> 给[环境申请]写必填项、审批条件与过期自动回收提醒。
>
> Specify request fields, approvals and expiry for [environments].

**[C603　基础设施配置与变更审查 · Infrastructure change review](prompts/cases-06.md#c603)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-06.md#c603)

> 对照[两版配置]列影响范围、验证顺序和恢复条件。
>
> Compare [configs] for impact, checks and rollback criteria.

**交付 · Deliverable**　从提交到可回退版本的流水线 · Commit-to-release pipeline with rollback

16 个技能分区 · units　/　26 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f03)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备最小示例、运行环境、期望状态和还原点，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A minimal example, environment, expected state and restore point.

2. **试作 · Prototype**　把“从提交到可回退版本的流水线”缩成能单独检查的一个样本，用“金丝雀发布”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Commit-to-release pipeline with rollback). Annotate the first decision involving Canary release. Save the original.

3. **变式 · Stress test**　加入“整体正常但试点组错误增加”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Pilot errors rise despite stable totals. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　同类流量比错率，避免小组信号被稀释。按同一方法完成其余部分，交付“从提交到可回退版本的流水线”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Compare matched traffic to avoid dilution. Apply the check across the full deliverable (Commit-to-release pipeline with rollback). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 金丝雀发布 · Canary release

先向小范围提供新版本

Expose a small group first

![金丝雀发布 · Canary release · 整体正常但试点组错误增加 · Pilot errors rise despite stable totals → 同类流量比错率，避免小组信号被稀释 · Compare matched traffic to avoid dilution](figures/lab-126.png)

**初阶 · Start**

我是第一次做「持续集成与发布平台」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“金丝雀发布”（先向小范围提供新版本），让我指出它在哪里起作用。说明离完成“从提交到可回退版本的流水线”还差哪一步。

I am new to Build and release automation. Ask who will use the result and what materials I have. Demonstrate Canary release (Expose a small group first) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Commit-to-release pipeline with rollback.

**中阶 · Compare**

为「持续集成与发布平台」准备两版“从提交到可回退版本的流水线”。先列所需材料（最小示例、运行环境、期望状态和还原点），缺项留空。A 按正常条件试作，B 只引入“整体正常但试点组错误增加”。对照“金丝雀发布”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Build and release automation. Target — Commit-to-release pipeline with rollback. Gather the inputs (A minimal example, environment, expected state and restore point) and mark gaps. Build a baseline, then vary only this condition — Pilot errors rise despite stable totals. Use Canary release to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「持续集成与发布平台」的交付评审，审查[我的样稿与原始记录]。验收对象为“从提交到可回退版本的流水线”。先独立判断，再处理“整体正常但试点组错误增加”。用“金丝雀发布”复核这一方案——同类流量比错率，避免小组信号被稀释。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Build and release automation. Deliverable — Commit-to-release pipeline with rollback. Record your judgment before testing this change — Pilot errors rise despite stable totals. Evaluate the following proposal using Canary release — Compare matched traffic to avoid dilution. Repeat in a clean environment. Local settings can conceal missing dependencies. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

整体正常但试点组错误增加。同类流量比错率，避免小组信号被稀释。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。

Pilot errors rise despite stable totals. Compare matched traffic to avoid dilution. Repeat in a clean environment. Local settings can conceal missing dependencies.

### 126　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[桌面应用与跨平台打包 · Desktop apps and packaging](unit-02.md#k06-06) | [运行时依赖 · Runtime dependency](atlas-13.md#k06-06) | [不可用功能和降级提示<br>disabled feature and fallback](studio-06.md#t06-06) |
| 02　[代码审查与重构 · Code reviews and refactoring](unit-03.md#k06-11) | [圈复杂度 · Cyclomatic complexity](atlas-13.md#k06-11) | [新增独立判断分支数<br>new independent branches](studio-06.md#t06-11) |
| 03　[测试设计与回归用例 · Test planning and regression suites](unit-03.md#k06-12) | [边界条件 · Edge case](atlas-13.md#k06-12) | [空输入的预期返回值<br>expected empty result](studio-06.md#t06-12) |
| 04　[Git 协作与版本发布 · Git workflows and releases](unit-03.md#k06-13) | [语义化版本 · Semantic versioning](atlas-13.md#k06-13) | [受影响的调用方字段<br>affected client field](studio-06.md#t06-13) |
| 05　[开发文档与接口示例 · Developer docs and API examples](unit-03.md#k06-14) | [契约测试 · Contract test](atlas-13.md#k06-14) | [空值下消费方预期<br>consumer expectation for null](studio-06.md#t06-14) |
| 06　[旧系统升级与兼容性 · Legacy modernization and compatibility](unit-03.md#k06-17) | [向后兼容 · Backward compatibility](atlas-13.md#k06-17) | [旧版载入时的默认行为<br>legacy loading defaults](studio-06.md#t06-17) |
| 07　[系统架构图与技术选型 · Architecture diagrams and trade-offs](unit-13.md#k40-01) | [技术选型 · Technology selection](atlas-17.md#k40-01) | [旧系统必须支持的接口<br>required legacy interface](studio-40.md#t40-01) |
| 08　[开发环境与容器配置 · Environments and containers](unit-13.md#k40-02) | [镜像构建 · Image build](atlas-17.md#k40-02) | [基础版本与制品记录<br>base version and artefact record](studio-40.md#t40-02) |
| 09　[持续集成与部署流水线 · CI/CD pipelines](unit-13.md#k40-03) | [流水线门禁 · Pipeline gate](atlas-17.md#k40-03) | [尚未完成的必检项目<br>pending required check](studio-40.md#t40-03) |
| 10　[域名、证书与上线核对 · Domains, certificates and launch checks](unit-13.md#k40-04) | [证书有效期 · Certificate validity period](atlas-17.md#k40-04) | [相互矛盾的日期来源<br>sources of inconsistent dates](studio-40.md#t40-04) |
| 11　[日志、指标与告警 · Logs, metrics and alerts](unit-13.md#k40-05) | [告警阈值 · Alert threshold](atlas-17.md#k40-05) | [越界持续时间与恢复记录<br>breach duration and recovery](studio-40.md#t40-05) |
| 12　[事故响应与复盘 · Incident response and postmortems](unit-13.md#k40-07) | [事后复盘 · Post-incident review](atlas-18.md#k40-07) | [事件发生与日志写入时间<br>event and ingestion timestamps](studio-40.md#t40-07) |
| 13　[备份、恢复与容灾演练 · Backup and recovery drills](unit-13.md#k40-08) | [恢复演练 · Recovery drill](atlas-18.md#k40-08) | [缺少验收的恢复步骤<br>recovery step lacking sign-off](studio-40.md#t40-08) |
| 14　[安全更新与依赖维护 · Patching and dependency hygiene](unit-13.md#k40-11) | [依赖锁定 · Dependency lock](atlas-18.md#k40-11) | [组件锁定版本差异<br>locked component version gap](studio-40.md#t40-11) |
| 15　[网站部署 · Deployment](unit-19.md#k61-25) | [持续部署 · Continuous deployment](atlas-25.md#kt61-31) <br>[GitHub 静态托管 · GitHub Pages](atlas-25.md#kt61-38) <br>[构建产物 · Build artifact](atlas-25.md#kt61-39) <br>[镜像构建 · Image build](atlas-17.md#k40-02) <br>[流水线门禁 · Pipeline gate](atlas-17.md#k40-03) <br>[语义化版本 · Semantic versioning](atlas-13.md#k06-13) <br>[回滚 · Rollback](atlas-07.md#ko17-27) | [发布目录清单<br>release inventory](project-61.md#s25) |
| 16　[维护、备份与恢复 · Maintenance and recovery](unit-19.md#k61-31) | [告警阈值 · Alert threshold](atlas-17.md#k40-05) <br>[事后复盘 · Post-incident review](atlas-18.md#k40-07) <br>[恢复演练 · Recovery drill](atlas-18.md#k40-08) <br>[依赖锁定 · Dependency lock](atlas-18.md#k40-11) <br>[恢复点目标 · Recovery point objective](atlas-24.md#kx40-1a) <br>[恢复时间目标 · Recovery time objective](atlas-24.md#kx40-1b) <br>[快照 · Snapshot](atlas-26.md#kt86-02) <br>[增量备份 · Incremental backup](atlas-26.md#kt86-03) <br>[恢复验证 · Restore verification](atlas-26.md#kt86-04) <br>[日志级别 · Log level](atlas-08.md#ko17-61) <br>[结构化日志 · Structured logging](atlas-08.md#ko17-62) | [恢复计时单<br>timed restore](project-61.md#s31) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f03)　·　[哈佛大学 CS50 · Python 单元测试讲义 · Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)　·　[哈佛大学 CS50 · 网络安全导论 · Harvard CS50 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)

**延伸阅读 · Companion studies**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　·　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-03.md#l125)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-03.md#l127)

---

<a id="l127"></a>

## 127　旧系统迁移与替换 · Legacy migration

**交付 · Deliverable**　新旧数据对照、切换演练和撤回方案 · Parity audit, cutover drill and fallback

18 个技能分区 · units　/　39 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f03)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备最小示例、运行环境、期望状态和还原点，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A minimal example, environment, expected state and restore point.

2. **试作 · Prototype**　把“新旧数据对照、切换演练和撤回方案”缩成能单独检查的一个样本，用“绞杀者模式”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Parity audit, cutover drill and fallback). Annotate the first decision involving Strangler pattern. Save the original.

3. **变式 · Stress test**　加入“新旧订单查询结果不符”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Order lookups disagree. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　只回切查询路径，保留已验证模块。按同一方法完成其余部分，交付“新旧数据对照、切换演练和撤回方案”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Revert lookup alone to retain verified modules. Apply the check across the full deliverable (Parity audit, cutover drill and fallback). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 绞杀者模式 · Strangler pattern

分段替换旧系统功能

Replace legacy functions incrementally

![绞杀者模式 · Strangler pattern · 新旧订单查询结果不符 · Order lookups disagree → 只回切查询路径，保留已验证模块 · Revert lookup alone to retain verified modules](figures/lab-127.png)

**初阶 · Start**

我是第一次做「旧系统迁移与替换」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“绞杀者模式”（分段替换旧系统功能），让我指出它在哪里起作用。说明离完成“新旧数据对照、切换演练和撤回方案”还差哪一步。

I am new to Legacy migration. Ask who will use the result and what materials I have. Demonstrate Strangler pattern (Replace legacy functions incrementally) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Parity audit, cutover drill and fallback.

**中阶 · Compare**

为「旧系统迁移与替换」准备两版“新旧数据对照、切换演练和撤回方案”。先列所需材料（最小示例、运行环境、期望状态和还原点），缺项留空。A 按正常条件试作，B 只引入“新旧订单查询结果不符”。对照“绞杀者模式”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Legacy migration. Target — Parity audit, cutover drill and fallback. Gather the inputs (A minimal example, environment, expected state and restore point) and mark gaps. Build a baseline, then vary only this condition — Order lookups disagree. Use Strangler pattern to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「旧系统迁移与替换」的交付评审，审查[我的样稿与原始记录]。验收对象为“新旧数据对照、切换演练和撤回方案”。先独立判断，再处理“新旧订单查询结果不符”。用“绞杀者模式”复核这一方案——只回切查询路径，保留已验证模块。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Legacy migration. Deliverable — Parity audit, cutover drill and fallback. Record your judgment before testing this change — Order lookups disagree. Evaluate the following proposal using Strangler pattern — Revert lookup alone to retain verified modules. Repeat in a clean environment. Local settings can conceal missing dependencies. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

新旧订单查询结果不符。只回切查询路径，保留已验证模块。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。

Order lookups disagree. Revert lookup alone to retain verified modules. Repeat in a clean environment. Local settings can conceal missing dependencies.

### 127　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[读懂陌生代码库 · Codebase walkthroughs](unit-02.md#k06-01) | [入口点 · Entry point](atlas-13.md#k06-01) | [实际解析的入口路径<br>resolved entry path](studio-06.md#t06-01) |
| 02　[数据库建模与迁移 · Database modeling and migrations](unit-02.md#k06-08) | [外键约束 · Foreign key constraint](atlas-13.md#k06-08) | [缺失的父键列表<br>unmatched parent keys](studio-06.md#t06-08) |
| 03　[SQL 查询与结果核对 · SQL queries and result checks](unit-02.md#k06-09) | [关联基数 · Join cardinality](atlas-13.md#k06-09) | [订单匹配行数与按单总额<br>row counts and order-level totals](studio-06.md#t06-09) |
| 04　[代码审查与重构 · Code reviews and refactoring](unit-03.md#k06-11) | [圈复杂度 · Cyclomatic complexity](atlas-13.md#k06-11) | [新增独立判断分支数<br>new independent branches](studio-06.md#t06-11) |
| 05　[测试设计与回归用例 · Test planning and regression suites](unit-03.md#k06-12) | [边界条件 · Edge case](atlas-13.md#k06-12) | [空输入的预期返回值<br>expected empty result](studio-06.md#t06-12) |
| 06　[Git 协作与版本发布 · Git workflows and releases](unit-03.md#k06-13) | [语义化版本 · Semantic versioning](atlas-13.md#k06-13) | [受影响的调用方字段<br>affected client field](studio-06.md#t06-13) |
| 07　[开发文档与接口示例 · Developer docs and API examples](unit-03.md#k06-14) | [契约测试 · Contract test](atlas-13.md#k06-14) | [空值下消费方预期<br>consumer expectation for null](studio-06.md#t06-14) |
| 08　[多文件数据清洗 · Cleaning data across files](unit-03.md#k06-15) | [脏数据标记 · Dirty flag](atlas-13.md#k06-15) | [原始空白和真零计数<br>original blanks and actual zeros](studio-06.md#t06-15) |
| 09　[旧系统升级与兼容性 · Legacy modernization and compatibility](unit-03.md#k06-17) | [向后兼容 · Backward compatibility](atlas-13.md#k06-17) | [旧版载入时的默认行为<br>legacy loading defaults](studio-06.md#t06-17) |
| 10　[权限与日志 · Permissions and logs](unit-19.md#k70-10) | [角色访问控制 · RBAC](atlas-25.md#kt61-26) <br>[身份验证 · Authentication](atlas-24.md#kx40-2a) <br>[授权 · Authorization](atlas-24.md#kx40-2b) <br>[日志 · Log](atlas-24.md#kx40-3a) <br>[最小权限 · Least privilege](atlas-18.md#k40-10) <br>[二次确认 · Secondary verification](atlas-18.md#k40-13) | [审批追踪页<br>approval history](project-70.md#s10) |
| 11　[接口与重复提交 · Integration and duplicates](unit-19.md#k70-11) | [接口端点 · API endpoint](atlas-25.md#kt61-23) <br>[幂等性 · Idempotency](atlas-13.md#k06-04) <br>[契约测试 · Contract test](atlas-13.md#k06-14) <br>[幂等性 · Idempotency](atlas-14.md#k11-11) | [重放导入结果<br>import replay](project-70.md#s11) |
| 12　[历史数据迁移 · Data migration](unit-19.md#k70-12) | [数据迁移 · Schema migration](atlas-25.md#kt61-24) <br>[外键约束 · Foreign key constraint](atlas-13.md#k06-08) <br>[脏数据标记 · Dirty flag](atlas-13.md#k06-15) <br>[差异清单 · Delta list](atlas-14.md#k10-03) | [迁移差异清单<br>migration diff](project-70.md#s12) |
| 13　[运营报表 · Operations reporting](unit-19.md#k70-13) | [数据血缘 · Data lineage](atlas-26.md#kt88-01) <br>[数据粒度 · Data grain](atlas-26.md#kt88-02) <br>[下钻 · Drill-down](atlas-26.md#kt88-05) <br>[指标口径 · Metric definition](atlas-17.md#k38-01) | [未结订单报表<br>open orders](project-70.md#s13) |
| 14　[用户走查 · User walkthrough](unit-19.md#k70-14) | [用户验收测试 · UAT](atlas-26.md#kt70-04) <br>[验收标准 · Acceptance criteria](atlas-15.md#k21-12) <br>[端到端测试 · End-to-end test](atlas-07.md#ko16-68) | [岗位验收签注<br>user sign-off notes](project-70.md#s14) |
| 15　[新旧系统核对 · Dual operation](unit-19.md#k70-15) | [并行运行 · Parallel run](atlas-26.md#kt70-05) <br>[空跑 · Dry run](atlas-26.md#kt87-03) <br>[勾稽关系 · Cross-check relationship](atlas-19.md#k53-05) | [并行期差额表<br>parallel run differences](project-70.md#s15) |
| 16　[培训与切换 · Training and cutover](unit-19.md#k70-16) | [切换窗口 · Cutover window](atlas-26.md#kt70-06) <br>[迁移窗口 · Migration window](atlas-13.md#k05-17) <br>[培训记录 · Training record](atlas-19.md#k54-11) <br>[交接清单 · Handover checklist](atlas-15.md#k20-14) | [切换责任表<br>cutover owners](project-70.md#s16) |
| 17　[恢复与追踪 · Recovery and tracking](unit-19.md#k70-17) | [事后复盘 · Post-incident review](atlas-18.md#k40-07) <br>[恢复演练 · Recovery drill](atlas-18.md#k40-08) <br>[恢复验证 · Restore verification](atlas-26.md#kt86-04) <br>[经验教训库 · Lessons learned repository](atlas-15.md#k21-13) | [回退后核对表<br>post-rollback checks](project-70.md#s17) |
| 18　[备份、恢复与容灾演练 · Backup and recovery drills](unit-13.md#k40-08) | [恢复演练 · Recovery drill](atlas-18.md#k40-08) | [缺少验收的恢复步骤<br>recovery step lacking sign-off](studio-40.md#t40-08) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f03)　·　[哈佛大学 CS50 · Python 单元测试讲义 · Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)　·　[麻省理工斯隆学院 IT 与业务转型 · MIT Sloan IT and Business Transformation](https://ocw.mit.edu/courses/15-598-it-and-business-transformation-spring-2003/pages/readings/)

**延伸阅读 · Companion studies**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　·　[P70 ERPBench: A State-Grounded Evaluation Paradigm for Computer-Use Agents in Enterprise Software](PROJECT-RESEARCH.md#p70)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-03.md#l126)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-03.md#l128)

---

<a id="l128"></a>

## 128　数据库设计与性能改造 · Database performance project

**交付 · Deliverable**　可复现实验数据与查询前后对照 · Reproducible workload and query comparison

17 个技能分区 · units　/　57 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f03)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备最小示例、运行环境、期望状态和还原点，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A minimal example, environment, expected state and restore point.

2. **试作 · Prototype**　把“可复现实验数据与查询前后对照”缩成能单独检查的一个样本，用“执行计划”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Reproducible workload and query comparison). Annotate the first decision involving Query plan. Save the original.

3. **变式 · Stress test**　加入“小表快大表慢”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Fast on small data only. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　同规模比扫描行数，缓存命中可能掩盖成本。按同一方法完成其余部分，交付“可复现实验数据与查询前后对照”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Compare scanned rows at scale because caches mask work. Apply the check across the full deliverable (Reproducible workload and query comparison). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 执行计划 · Query plan

数据库选择的读取与连接路径

Chosen access and join strategy

![执行计划 · Query plan · 小表快大表慢 · Fast on small data only → 同规模比扫描行数，缓存命中可能掩盖成本 · Compare scanned rows at scale because caches mask work](figures/lab-128.png)

**初阶 · Start**

我是第一次做「数据库设计与性能改造」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“执行计划”（数据库选择的读取与连接路径），让我指出它在哪里起作用。说明离完成“可复现实验数据与查询前后对照”还差哪一步。

I am new to Database performance project. Ask who will use the result and what materials I have. Demonstrate Query plan (Chosen access and join strategy) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Reproducible workload and query comparison.

**中阶 · Compare**

为「数据库设计与性能改造」准备两版“可复现实验数据与查询前后对照”。先列所需材料（最小示例、运行环境、期望状态和还原点），缺项留空。A 按正常条件试作，B 只引入“小表快大表慢”。对照“执行计划”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Database performance project. Target — Reproducible workload and query comparison. Gather the inputs (A minimal example, environment, expected state and restore point) and mark gaps. Build a baseline, then vary only this condition — Fast on small data only. Use Query plan to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「数据库设计与性能改造」的交付评审，审查[我的样稿与原始记录]。验收对象为“可复现实验数据与查询前后对照”。先独立判断，再处理“小表快大表慢”。用“执行计划”复核这一方案——同规模比扫描行数，缓存命中可能掩盖成本。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Database performance project. Deliverable — Reproducible workload and query comparison. Record your judgment before testing this change — Fast on small data only. Evaluate the following proposal using Query plan — Compare scanned rows at scale because caches mask work. Repeat in a clean environment. Local settings can conceal missing dependencies. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

小表快大表慢。同规模比扫描行数，缓存命中可能掩盖成本。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。

Fast on small data only. Compare scanned rows at scale because caches mask work. Repeat in a clean environment. Local settings can conceal missing dependencies.

### 128　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[算法讲解与复杂度比较 · Algorithm comparisons](unit-02.md#k06-02) | [时间复杂度 · Time complexity](atlas-13.md#k06-02) | [规模与操作次数比<br>input and operation ratios](studio-06.md#t06-02) |
| 02　[后端服务与接口设计 · Back ends and APIs](unit-02.md#k06-04) | [幂等性 · Idempotency](atlas-13.md#k06-04) | [重放后的新增记录数<br>new records after replay](studio-06.md#t06-04) |
| 03　[数据库建模与迁移 · Database modeling and migrations](unit-02.md#k06-08) | [外键约束 · Foreign key constraint](atlas-13.md#k06-08) | [缺失的父键列表<br>unmatched parent keys](studio-06.md#t06-08) |
| 04　[SQL 查询与结果核对 · SQL queries and result checks](unit-02.md#k06-09) | [关联基数 · Join cardinality](atlas-13.md#k06-09) | [订单匹配行数与按单总额<br>row counts and order-level totals](studio-06.md#t06-09) |
| 05　[代码审查与重构 · Code reviews and refactoring](unit-03.md#k06-11) | [圈复杂度 · Cyclomatic complexity](atlas-13.md#k06-11) | [新增独立判断分支数<br>new independent branches](studio-06.md#t06-11) |
| 06　[测试设计与回归用例 · Test planning and regression suites](unit-03.md#k06-12) | [边界条件 · Edge case](atlas-13.md#k06-12) | [空输入的预期返回值<br>expected empty result](studio-06.md#t06-12) |
| 07　[多文件数据清洗 · Cleaning data across files](unit-03.md#k06-15) | [脏数据标记 · Dirty flag](atlas-13.md#k06-15) | [原始空白和真零计数<br>original blanks and actual zeros](studio-06.md#t06-15) |
| 08　[来源与血缘 · Lineage](unit-20.md#k88-02) | [数据血缘 · Data lineage](atlas-26.md#kt88-01) <br>[数据溯源 · Data provenance](atlas-17.md#k34-11) <br>[字段映射 · Field mapping](atlas-14.md#k10-04) <br>[统计口径 · Statistical scope](atlas-14.md#k09-06) | [原始行到图表路径<br>row-to-chart trace](project-88.md#s02) |
| 09　[事实粒度 · Fact grain](unit-20.md#k88-03) | [数据粒度 · Data grain](atlas-26.md#kt88-02) <br>[维度建模 · Dimensional modeling](atlas-17.md#k38-03) <br>[事实表 · Fact table](atlas-23.md#kx38-3a) <br>[维度表 · Dimension table](atlas-24.md#kx38-3b) <br>[唯一键 · Unique key](atlas-08.md#ko18-22) <br>[复合键 · Composite key](atlas-08.md#ko18-118) | [六笔借阅事实表<br>loan fact table](project-88.md#s03) |
| 10　[采集与埋点 · Instrumentation](unit-20.md#k88-04) | [事件埋点 · Event tracking](atlas-17.md#k38-02) <br>[埋点方案 · Tracking plan](atlas-23.md#kx38-2a) <br>[埋点实现 · Instrumentation implementation](atlas-23.md#kx38-2b) <br>[连接器 · Connector](atlas-14.md#k11-01) | [事件样本<br>event sample](project-88.md#s04) |
| 11　[更新与历史 · Refresh and history](unit-20.md#k88-05) | [数据新鲜度 · Data freshness](atlas-26.md#kt88-04) <br>[数据断流 · Data outage](atlas-17.md#k38-04) <br>[刷新频率 · Refresh cadence](atlas-17.md#k38-06) <br>[拉链表 · Type 2 slowly changing dimension](atlas-24.md#kx38-4a) <br>[快照表 · Snapshot table](atlas-24.md#kx38-4b) | [最近刷新记录<br>refresh log](project-88.md#s05) |
| 12　[缺失和异常 · Data quality](unit-20.md#k88-06) | [缺失模式 · Missingness pattern](atlas-17.md#k38-05) <br>[脏数据标记 · Dirty flag](atlas-13.md#k06-15) <br>[零分母 · Zero denominator](atlas-08.md#ko18-6) <br>[非空计数 · COUNTA](atlas-08.md#ko18-36) <br>[空白计数 · COUNTBLANK](atlas-08.md#ko18-37) <br>[缺失值填补 · Imputation](atlas-08.md#ko18-120) | [空白和零对比<br>blank vs zero](project-88.md#s06) |
| 13　[关联与重复 · Join multiplicity](unit-20.md#k88-07) | [外键约束 · Foreign key constraint](atlas-13.md#k06-08) <br>[关联基数 · Join cardinality](atlas-13.md#k06-09) <br>[内连接 · Inner join](atlas-08.md#ko18-112) <br>[左连接 · Left join](atlas-08.md#ko18-113) <br>[全外连接 · Full outer join](atlas-08.md#ko18-114) <br>[反连接 · Anti join](atlas-08.md#ko18-115) <br>[一对多 · One-to-many](atlas-08.md#ko18-116) <br>[多对多 · Many-to-many](atlas-08.md#ko18-117) | [关联前后行数<br>join counts](project-88.md#s07) |
| 14　[整形和透视 · Reshaping](unit-20.md#k88-08) | [透视表 · Pivot table](atlas-08.md#ko18-31) <br>[长表 · Long format](atlas-08.md#ko18-32) <br>[分类汇总 · SUBTOTAL](atlas-08.md#ko18-58) <br>[纵向堆叠 · VSTACK](atlas-08.md#ko18-71) <br>[横向堆叠 · HSTACK](atlas-08.md#ko18-72) <br>[宽表 · Wide format](atlas-08.md#ko18-122) <br>[逆透视 · Unpivot](atlas-08.md#ko18-123) | [周度宽长表<br>weekly tables](project-88.md#s08) |
| 15　[查询与性能 · Query performance](unit-20.md#k88-16) | [时间复杂度 · Time complexity](atlas-13.md#k06-02) <br>[倒排索引 · Inverted index](atlas-26.md#kt69-02) <br>[批处理 · Batch processing](atlas-21.md#kx11-3a) <br>[实时处理 · Real-time processing](atlas-21.md#kx11-3b) | [查询计时表<br>query timings](project-88.md#s16) |
| 16　[对账与发布 · Reconcile and release](unit-20.md#k88-17) | [勾稽关系 · Cross-check relationship](atlas-19.md#k53-05) <br>[用户验收测试 · UAT](atlas-26.md#kt70-04) <br>[并行运行 · Parallel run](atlas-26.md#kt70-05) <br>[流水线门禁 · Pipeline gate](atlas-17.md#k40-03) | [独立手算结果<br>manual audit](project-88.md#s17) |
| 17　[告警和变更 · Monitoring and change](unit-20.md#k88-18) | [告警阈值 · Alert threshold](atlas-17.md#k40-05) <br>[事后复盘 · Post-incident review](atlas-18.md#k40-07) <br>[数据漂移 · Data drift](atlas-24.md#kx38-6a) <br>[概念漂移 · Concept drift](atlas-24.md#kx38-6b) <br>[变更日志 · Changelog](atlas-13.md#k05-14) | [断流告警和处理单<br>stale data response](project-88.md#s18) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f03)　·　[哈佛大学 CS50 · Python 单元测试讲义 · Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)　·　[加州大学伯克利分校 · Data 8 课程大纲 · UC Berkeley · Data 8 syllabus](https://data8.org/su26/syllabus/)

**延伸阅读 · Companion studies**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　·　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-03.md#l127)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-03.md#l129)

---

<a id="l129"></a>

## 129　云资源与成本管理 · Cloud cost management

**交付 · Deliverable**　环境清单、成本归属与预算预警 · Inventory, cost allocation and budget alerts

18 个技能分区 · units　/　22 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f03)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备最小示例、运行环境、期望状态和还原点，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A minimal example, environment, expected state and restore point.

2. **试作 · Prototype**　把“环境清单、成本归属与预算预警”缩成能单独检查的一个样本，用“单位云成本”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Inventory, cost allocation and budget alerts). Annotate the first decision involving Cloud unit cost. Save the original.

3. **变式 · Stress test**　加入“费用翻倍且订单增至三倍”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Bill doubles as orders triple. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　每单降至原来三分之二，另列固定成本。按同一方法完成其余部分，交付“环境清单、成本归属与预算预警”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Unit cost falls to two thirds, isolate fixed spend. Apply the check across the full deliverable (Inventory, cost allocation and budget alerts). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 单位云成本 · Cloud unit cost

按完成工作量分摊开销

Cost per completed workload

![单位云成本 · Cloud unit cost · 费用翻倍且订单增至三倍 · Bill doubles as orders triple → 每单降至原来三分之二，另列固定成本 · Unit cost falls to two thirds, isolate fixed spend](figures/lab-129.png)

**初阶 · Start**

我是第一次做「云资源与成本管理」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“单位云成本”（按完成工作量分摊开销），让我指出它在哪里起作用。说明离完成“环境清单、成本归属与预算预警”还差哪一步。

I am new to Cloud cost management. Ask who will use the result and what materials I have. Demonstrate Cloud unit cost (Cost per completed workload) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Inventory, cost allocation and budget alerts.

**中阶 · Compare**

为「云资源与成本管理」准备两版“环境清单、成本归属与预算预警”。先列所需材料（最小示例、运行环境、期望状态和还原点），缺项留空。A 按正常条件试作，B 只引入“费用翻倍且订单增至三倍”。对照“单位云成本”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Cloud cost management. Target — Inventory, cost allocation and budget alerts. Gather the inputs (A minimal example, environment, expected state and restore point) and mark gaps. Build a baseline, then vary only this condition — Bill doubles as orders triple. Use Cloud unit cost to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「云资源与成本管理」的交付评审，审查[我的样稿与原始记录]。验收对象为“环境清单、成本归属与预算预警”。先独立判断，再处理“费用翻倍且订单增至三倍”。用“单位云成本”复核这一方案——每单降至原来三分之二，另列固定成本。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Cloud cost management. Deliverable — Inventory, cost allocation and budget alerts. Record your judgment before testing this change — Bill doubles as orders triple. Evaluate the following proposal using Cloud unit cost — Unit cost falls to two thirds, isolate fixed spend. Repeat in a clean environment. Local settings can conceal missing dependencies. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

费用翻倍且订单增至三倍。每单降至原来三分之二，另列固定成本。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。

Bill doubles as orders triple. Unit cost falls to two thirds, isolate fixed spend. Repeat in a clean environment. Local settings can conceal missing dependencies.

### 129　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[系统架构图与技术选型 · Architecture diagrams and trade-offs](unit-13.md#k40-01) | [技术选型 · Technology selection](atlas-17.md#k40-01) | [旧系统必须支持的接口<br>required legacy interface](studio-40.md#t40-01) |
| 02　[开发环境与容器配置 · Environments and containers](unit-13.md#k40-02) | [镜像构建 · Image build](atlas-17.md#k40-02) | [基础版本与制品记录<br>base version and artefact record](studio-40.md#t40-02) |
| 03　[持续集成与部署流水线 · CI/CD pipelines](unit-13.md#k40-03) | [流水线门禁 · Pipeline gate](atlas-17.md#k40-03) | [尚未完成的必检项目<br>pending required check](studio-40.md#t40-03) |
| 04　[域名、证书与上线核对 · Domains, certificates and launch checks](unit-13.md#k40-04) | [证书有效期 · Certificate validity period](atlas-17.md#k40-04) | [相互矛盾的日期来源<br>sources of inconsistent dates](studio-40.md#t40-04) |
| 05　[日志、指标与告警 · Logs, metrics and alerts](unit-13.md#k40-05) | [告警阈值 · Alert threshold](atlas-17.md#k40-05) | [越界持续时间与恢复记录<br>breach duration and recovery](studio-40.md#t40-05) |
| 06　[容量规划与云成本 · Capacity and cloud spending](unit-13.md#k40-06) | [预留实例 · Reserved instance](atlas-17.md#k40-06) | [承诺容量与实际用量差<br>committed versus actual usage](studio-40.md#t40-06) |
| 07　[事故响应与复盘 · Incident response and postmortems](unit-13.md#k40-07) | [事后复盘 · Post-incident review](atlas-18.md#k40-07) | [事件发生与日志写入时间<br>event and ingestion timestamps](studio-40.md#t40-07) |
| 08　[备份、恢复与容灾演练 · Backup and recovery drills](unit-13.md#k40-08) | [恢复演练 · Recovery drill](atlas-18.md#k40-08) | [缺少验收的恢复步骤<br>recovery step lacking sign-off](studio-40.md#t40-08) |
| 09　[权限清单与离职回收 · Access reviews and offboarding](unit-13.md#k40-10) | [最小权限 · Least privilege](atlas-18.md#k40-10) | [到期授权的撤销记录<br>revocation record for expired grant](studio-40.md#t40-10) |
| 10　[安全更新与依赖维护 · Patching and dependency hygiene](unit-13.md#k40-11) | [依赖锁定 · Dependency lock](atlas-18.md#k40-11) | [组件锁定版本差异<br>locked component version gap](studio-40.md#t40-11) |
| 11　[三张财务报表勾稽 · Financial statement linkages](unit-17.md#k53-05) | [勾稽关系 · Cross-check relationship](atlas-19.md#k53-05) | [统一单位后的未解释差额<br>residual after unit conversion](studio-53.md#t53-05) |
| 12　[现金流预测与资金缺口 · Cash flow forecasting](unit-17.md#k53-06) | [资金缺口 · Cash shortfall](atlas-19.md#k53-06) | [延迟期间最低现金余额<br>lowest balance during delay](studio-53.md#t53-06) |
| 13　[部门预算与实际差异 · Budget variances](unit-17.md#k53-07) | [预算差异 · Budget variance](atlas-19.md#k53-07) | [价格和数量影响分解<br>price and volume effects](studio-53.md#t53-07) |
| 14　[成本分摊与毛利分析 · Cost allocation and margins](unit-17.md#k53-08) | [分摊基础 · Allocation base](atlas-19.md#k53-08) | [两套分摊下总额勾稽<br>reconciliation under both allocations](studio-53.md#t53-08) |
| 15　[盈亏平衡与情景模型 · Break-even and scenarios](unit-17.md#k53-09) | [盈亏平衡点 · Break-even point](atlas-19.md#k53-09) | [含与不含一次性成本的情境<br>scenarios with and without one-off cost](studio-53.md#t53-09) |
| 16　[经营分析与管理层报告 · Management reporting](unit-17.md#k53-10) | [管理会计报告 · Management report](atlas-19.md#k53-10) | [缺失部门对应的汇总项目<br>total affected by omitted department](studio-53.md#t53-10) |
| 17　[可用性与响应 · Availability and response](unit-19.md#k66-14) | [服务等级目标 · SLO](atlas-26.md#kt66-07) <br>[告警阈值 · Alert threshold](atlas-17.md#k40-05) <br>[日志 · Log](atlas-24.md#kx40-3a) <br>[指标 · Metric](atlas-24.md#kx40-3b) | [服务目标与告警表<br>service targets](project-66.md#s14) |
| 18　[容量成本 · Capacity costs](unit-19.md#k66-15) | [单位经济模型 · Unit economics model](atlas-13.md#k05-04) <br>[边际贡献 · Contribution margin](atlas-13.md#k05-07) <br>[预留实例 · Reserved instance](atlas-17.md#k40-06) | [每团队资源成本<br>cost per team](project-66.md#s15) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f03)　·　[哈佛大学 CS50 · 网络安全导论 · Harvard CS50 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)　·　[加州大学伯克利分校 CS169A · UC Berkeley CS169A](https://cs169.org/fa26/)

**延伸阅读 · Companion studies**　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)　·　[P66 E2E-SWE: Benchmarking LLMs on Building Working Codebases from Scratch](PROJECT-RESEARCH.md#p66)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-03.md#l128)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-03.md#l130)

---

<a id="l130"></a>

## 130　服务可靠性与故障演练 · Service reliability drills

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C606　服务中断客户沟通中心 · Service status and incident updates](prompts/cases-06.md#c606)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-06.md#c606)

> 按[故障时间线]写首报、更新和恢复通知，不承诺未知时间。
>
> Draft phased updates from [timeline] without guessing recovery.

**交付 · Deliverable**　服务目标、告警、值班与复盘记录 · Service goals, alerts, on-call log and review

16 个技能分区 · units　/　21 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f03)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备最小示例、运行环境、期望状态和还原点，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A minimal example, environment, expected state and restore point.

2. **试作 · Prototype**　把“服务目标、告警、值班与复盘记录”缩成能单独检查的一个样本，用“错误预算”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Service goals, alerts, on-call log and review). Annotate the first decision involving Error budget. Save the original.

3. **变式 · Stress test**　加入“一千次允许百分之一失败”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — One percent allowed in 1000 calls. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　十次用尽后复核发布风险，先固定统计窗口。按同一方法完成其余部分，交付“服务目标、告警、值班与复盘记录”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Ten failures exhaust the budget within the agreed window. Apply the check across the full deliverable (Service goals, alerts, on-call log and review). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 错误预算 · Error budget

目标允许的失败额度

Failures allowed by a service target

![错误预算 · Error budget · 一千次允许百分之一失败 · One percent allowed in 1000 calls → 十次用尽后复核发布风险，先固定统计窗口 · Ten failures exhaust the budget within the agreed window](figures/lab-130.png)

**初阶 · Start**

我是第一次做「服务可靠性与故障演练」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“错误预算”（目标允许的失败额度），让我指出它在哪里起作用。说明离完成“服务目标、告警、值班与复盘记录”还差哪一步。

I am new to Service reliability drills. Ask who will use the result and what materials I have. Demonstrate Error budget (Failures allowed by a service target) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Service goals, alerts, on-call log and review.

**中阶 · Compare**

为「服务可靠性与故障演练」准备两版“服务目标、告警、值班与复盘记录”。先列所需材料（最小示例、运行环境、期望状态和还原点），缺项留空。A 按正常条件试作，B 只引入“一千次允许百分之一失败”。对照“错误预算”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Service reliability drills. Target — Service goals, alerts, on-call log and review. Gather the inputs (A minimal example, environment, expected state and restore point) and mark gaps. Build a baseline, then vary only this condition — One percent allowed in 1000 calls. Use Error budget to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「服务可靠性与故障演练」的交付评审，审查[我的样稿与原始记录]。验收对象为“服务目标、告警、值班与复盘记录”。先独立判断，再处理“一千次允许百分之一失败”。用“错误预算”复核这一方案——十次用尽后复核发布风险，先固定统计窗口。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Service reliability drills. Deliverable — Service goals, alerts, on-call log and review. Record your judgment before testing this change — One percent allowed in 1000 calls. Evaluate the following proposal using Error budget — Ten failures exhaust the budget within the agreed window. Repeat in a clean environment. Local settings can conceal missing dependencies. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

一千次允许百分之一失败。十次用尽后复核发布风险，先固定统计窗口。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。

One percent allowed in 1000 calls. Ten failures exhaust the budget within the agreed window. Repeat in a clean environment. Local settings can conceal missing dependencies.

### 130　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[系统架构图与技术选型 · Architecture diagrams and trade-offs](unit-13.md#k40-01) | [技术选型 · Technology selection](atlas-17.md#k40-01) | [旧系统必须支持的接口<br>required legacy interface](studio-40.md#t40-01) |
| 02　[开发环境与容器配置 · Environments and containers](unit-13.md#k40-02) | [镜像构建 · Image build](atlas-17.md#k40-02) | [基础版本与制品记录<br>base version and artefact record](studio-40.md#t40-02) |
| 03　[持续集成与部署流水线 · CI/CD pipelines](unit-13.md#k40-03) | [流水线门禁 · Pipeline gate](atlas-17.md#k40-03) | [尚未完成的必检项目<br>pending required check](studio-40.md#t40-03) |
| 04　[域名、证书与上线核对 · Domains, certificates and launch checks](unit-13.md#k40-04) | [证书有效期 · Certificate validity period](atlas-17.md#k40-04) | [相互矛盾的日期来源<br>sources of inconsistent dates](studio-40.md#t40-04) |
| 05　[日志、指标与告警 · Logs, metrics and alerts](unit-13.md#k40-05) | [告警阈值 · Alert threshold](atlas-17.md#k40-05) | [越界持续时间与恢复记录<br>breach duration and recovery](studio-40.md#t40-05) |
| 06　[容量规划与云成本 · Capacity and cloud spending](unit-13.md#k40-06) | [预留实例 · Reserved instance](atlas-17.md#k40-06) | [承诺容量与实际用量差<br>committed versus actual usage](studio-40.md#t40-06) |
| 07　[事故响应与复盘 · Incident response and postmortems](unit-13.md#k40-07) | [事后复盘 · Post-incident review](atlas-18.md#k40-07) | [事件发生与日志写入时间<br>event and ingestion timestamps](studio-40.md#t40-07) |
| 08　[备份、恢复与容灾演练 · Backup and recovery drills](unit-13.md#k40-08) | [恢复演练 · Recovery drill](atlas-18.md#k40-08) | [缺少验收的恢复步骤<br>recovery step lacking sign-off](studio-40.md#t40-08) |
| 09　[权限清单与离职回收 · Access reviews and offboarding](unit-13.md#k40-10) | [最小权限 · Least privilege](atlas-18.md#k40-10) | [到期授权的撤销记录<br>revocation record for expired grant](studio-40.md#t40-10) |
| 10　[安全更新与依赖维护 · Patching and dependency hygiene](unit-13.md#k40-11) | [依赖锁定 · Dependency lock](atlas-18.md#k40-11) | [组件锁定版本差异<br>locked component version gap](studio-40.md#t40-11) |
| 11　[报修受理与现象澄清 · Service intake and triage](unit-18.md#k60-01) | [故障现象描述 · Fault description](atlas-20.md#k60-01) | [两人一致与不同的现象<br>agreements and differences between reports](studio-60.md#t60-01) |
| 12　[故障时间线与复现记录 · Incident and reproduction logs](unit-18.md#k60-03) | [故障时间线 · Fault timeline](atlas-20.md#k60-03) | [未知重启时点的前后记录<br>observations bracketing unknown restart](studio-60.md#t60-03) |
| 13　[巡检路线与检查记录 · Inspection routes and logs](unit-18.md#k60-05) | [巡检记录 · Inspection log](atlas-20.md#k60-05) | [缺少巡检人的记录条目<br>inspection entry without reviewer](studio-60.md#t60-05) |
| 14　[现场派工与预约协调 · Dispatch and scheduling](unit-18.md#k60-07) | [预约窗口 · Appointment window](atlas-20.md#k60-07) | [可预约与开放时段的交集<br>overlap of appointment and opening hours](studio-60.md#t60-07) |
| 15　[可用性与响应 · Availability and response](unit-19.md#k66-14) | [服务等级目标 · SLO](atlas-26.md#kt66-07) <br>[告警阈值 · Alert threshold](atlas-17.md#k40-05) <br>[日志 · Log](atlas-24.md#kx40-3a) <br>[指标 · Metric](atlas-24.md#kx40-3b) | [服务目标与告警表<br>service targets](project-66.md#s14) |
| 16　[验收与恢复 · Acceptance and recovery](unit-19.md#k66-17) | [用户验收测试 · UAT](atlas-26.md#kt70-04) <br>[恢复点目标 · Recovery point objective](atlas-24.md#kx40-1a) <br>[恢复时间目标 · Recovery time objective](atlas-24.md#kx40-1b) <br>[事后复盘 · Post-incident review](atlas-18.md#k40-07) <br>[恢复演练 · Recovery drill](atlas-18.md#k40-08) | [故障恢复记录<br>recovery log](project-66.md#s17) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f03)　·　[哈佛大学 CS50 · 网络安全导论 · Harvard CS50 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)　·　[麻省理工学院 · 项目管理课表 · MIT · Project management calendar](https://ocw.mit.edu/courses/1-040-project-management-spring-2004/pages/calendar/)

**延伸阅读 · Companion studies**　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)　·　[R21 协作痕迹 · Collaboration traces](STUDIO-RESEARCH.md#r21)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-03.md#l129)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-03.md#l131)

---

<a id="l131"></a>

## 131　小型办公室网络建设 · Office network planning

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C612　园区无线网络体验评估 · Campus Wi-Fi experience](prompts/cases-06.md#c612)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-06.md#c612)

> 按[已授权场地实测]整理覆盖盲点、设备差异与复测路线。
>
> Map coverage gaps and retest routes from [approved site readings].

**[C922　无线链路与信号覆盖教学 · Wireless link simulation](prompts/cases-29.md#c922)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-29.md#c922)

> 用[教学场地模型]比较遮挡前后信号覆盖，标明估计值。
>
> Compare modeled coverage before and after obstructions in [toy site].

**[C923　楼宇综合布线与机柜档案 · Structured cabling records](prompts/cases-29.md#c923)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-29.md#c923)

> 将[机柜台账]改成标签、端口对应和移交核对表。
>
> Map [rack inventory] to labels, ports and handover checks.

**交付 · Deliverable**　设备拓扑、覆盖测试与交接档案 · Topology, coverage tests and handover

18 个技能分区 · units　/　19 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f03)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备最小示例、运行环境、期望状态和还原点，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A minimal example, environment, expected state and restore point.

2. **试作 · Prototype**　把“设备拓扑、覆盖测试与交接档案”缩成能单独检查的一个样本，用“漫游切换”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Topology, coverage tests and handover). Annotate the first decision involving Wi-Fi roaming. Save the original.

3. **变式 · Stress test**　加入“会议室门口通话中断”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Calls drop at the meeting room door. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　沿同一路径做通话测试，静态信号不代表连续性。按同一方法完成其余部分，交付“设备拓扑、覆盖测试与交接档案”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Walk the route because static signal misses handoff gaps. Apply the check across the full deliverable (Topology, coverage tests and handover). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 漫游切换 · Wi-Fi roaming

移动设备在接入点间切换

Device changes access points

![漫游切换 · Wi-Fi roaming · 会议室门口通话中断 · Calls drop at the meeting room door → 沿同一路径做通话测试，静态信号不代表连续性 · Walk the route because static signal misses handoff gaps](figures/lab-131.png)

**初阶 · Start**

我是第一次做「小型办公室网络建设」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“漫游切换”（移动设备在接入点间切换），让我指出它在哪里起作用。说明离完成“设备拓扑、覆盖测试与交接档案”还差哪一步。

I am new to Office network planning. Ask who will use the result and what materials I have. Demonstrate Wi-Fi roaming (Device changes access points) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Topology, coverage tests and handover.

**中阶 · Compare**

为「小型办公室网络建设」准备两版“设备拓扑、覆盖测试与交接档案”。先列所需材料（最小示例、运行环境、期望状态和还原点），缺项留空。A 按正常条件试作，B 只引入“会议室门口通话中断”。对照“漫游切换”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Office network planning. Target — Topology, coverage tests and handover. Gather the inputs (A minimal example, environment, expected state and restore point) and mark gaps. Build a baseline, then vary only this condition — Calls drop at the meeting room door. Use Wi-Fi roaming to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「小型办公室网络建设」的交付评审，审查[我的样稿与原始记录]。验收对象为“设备拓扑、覆盖测试与交接档案”。先独立判断，再处理“会议室门口通话中断”。用“漫游切换”复核这一方案——沿同一路径做通话测试，静态信号不代表连续性。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Office network planning. Deliverable — Topology, coverage tests and handover. Record your judgment before testing this change — Calls drop at the meeting room door. Evaluate the following proposal using Wi-Fi roaming — Walk the route because static signal misses handoff gaps. Repeat in a clean environment. Local settings can conceal missing dependencies. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

会议室门口通话中断。沿同一路径做通话测试，静态信号不代表连续性。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。

Calls drop at the meeting room door. Walk the route because static signal misses handoff gaps. Repeat in a clean environment. Local settings can conceal missing dependencies.

### 131　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[系统架构图与技术选型 · Architecture diagrams and trade-offs](unit-13.md#k40-01) | [技术选型 · Technology selection](atlas-17.md#k40-01) | [旧系统必须支持的接口<br>required legacy interface](studio-40.md#t40-01) |
| 02　[开发环境与容器配置 · Environments and containers](unit-13.md#k40-02) | [镜像构建 · Image build](atlas-17.md#k40-02) | [基础版本与制品记录<br>base version and artefact record](studio-40.md#t40-02) |
| 03　[日志、指标与告警 · Logs, metrics and alerts](unit-13.md#k40-05) | [告警阈值 · Alert threshold](atlas-17.md#k40-05) | [越界持续时间与恢复记录<br>breach duration and recovery](studio-40.md#t40-05) |
| 04　[容量规划与云成本 · Capacity and cloud spending](unit-13.md#k40-06) | [预留实例 · Reserved instance](atlas-17.md#k40-06) | [承诺容量与实际用量差<br>committed versus actual usage](studio-40.md#t40-06) |
| 05　[事故响应与复盘 · Incident response and postmortems](unit-13.md#k40-07) | [事后复盘 · Post-incident review](atlas-18.md#k40-07) | [事件发生与日志写入时间<br>event and ingestion timestamps](studio-40.md#t40-07) |
| 06　[备份、恢复与容灾演练 · Backup and recovery drills](unit-13.md#k40-08) | [恢复演练 · Recovery drill](atlas-18.md#k40-08) | [缺少验收的恢复步骤<br>recovery step lacking sign-off](studio-40.md#t40-08) |
| 07　[账号保护与多因素登录 · Account protection and MFA](unit-13.md#k40-09) | [多因素认证 · MFA](atlas-18.md#k40-09) | [离岗后待复核的恢复责任人<br>recovery owner requiring review](studio-40.md#t40-09) |
| 08　[权限清单与离职回收 · Access reviews and offboarding](unit-13.md#k40-10) | [最小权限 · Least privilege](atlas-18.md#k40-10) | [到期授权的撤销记录<br>revocation record for expired grant](studio-40.md#t40-10) |
| 09　[安全更新与依赖维护 · Patching and dependency hygiene](unit-13.md#k40-11) | [依赖锁定 · Dependency lock](atlas-18.md#k40-11) | [组件锁定版本差异<br>locked component version gap](studio-40.md#t40-11) |
| 10　[隐私设置与个人数据管理 · Privacy settings and personal data](unit-13.md#k40-12) | [数据最小化 · Data minimization](atlas-18.md#k40-12) | [用途未说明的字段<br>fields lacking a stated purpose](studio-40.md#t40-12) |
| 11　[家庭网络与设备排障 · Home network troubleshooting](unit-13.md#k40-14) | [连接状态 · Connection status](atlas-18.md#k40-14) | [最近刷新与观察时间之差<br>status age at observation](studio-40.md#t40-14) |
| 12　[报修受理与现象澄清 · Service intake and triage](unit-18.md#k60-01) | [故障现象描述 · Fault description](atlas-20.md#k60-01) | [两人一致与不同的现象<br>agreements and differences between reports](studio-60.md#t60-01) |
| 13　[设备档案与保修记录 · Equipment and warranty files](unit-18.md#k60-02) | [资产台账 · Asset register](atlas-20.md#k60-02) | [同号设备的地点与型号<br>location and model for duplicate IDs](studio-60.md#t60-02) |
| 14　[故障时间线与复现记录 · Incident and reproduction logs](unit-18.md#k60-03) | [故障时间线 · Fault timeline](atlas-20.md#k60-03) | [未知重启时点的前后记录<br>observations bracketing unknown restart](studio-60.md#t60-03) |
| 15　[说明书检索与型号核对 · Manual and model lookup](unit-18.md#k60-04) | [型号核对 · Model verification](atlas-20.md#k60-04) | [手册适用的完整型号<br>full model covered by manual](studio-60.md#t60-04) |
| 16　[巡检路线与检查记录 · Inspection routes and logs](unit-18.md#k60-05) | [巡检记录 · Inspection log](atlas-20.md#k60-05) | [缺少巡检人的记录条目<br>inspection entry without reviewer](studio-60.md#t60-05) |
| 17　[现场派工与预约协调 · Dispatch and scheduling](unit-18.md#k60-07) | [预约窗口 · Appointment window](atlas-20.md#k60-07) | [可预约与开放时段的交集<br>overlap of appointment and opening hours](studio-60.md#t60-07) |
| 18　[完工验收与回访 · Completion and follow-up](unit-18.md#k60-09) | [验收签字 · Acceptance sign-off](atlas-20.md#k60-09) | [签字之外的功能验收记录<br>functional evidence beyond a signature](studio-60.md#t60-09) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f03)　·　[哈佛大学 CS50 · 网络安全导论 · Harvard CS50 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)　·　[康奈尔大学 · 物业运营课程 · Cornell University · Property management operations](https://ecornell.cornell.edu/corporate-programs/courses/hospitality-and-foodservice-management/property-management-operations/)

**延伸阅读 · Companion studies**　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)　·　[R60 工单调度 · Work-order assignment](STUDIO-RESEARCH.md#r60)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-03.md#l130)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-03.md#l132)

---

<a id="l132"></a>

## 132　组织账号与权限治理 · Identity and access governance

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C607　混合办公设备集中管理 · Managed workplace devices](prompts/cases-06.md#c607)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-06.md#c607)

> 按[设备清单]列登记、授权、归还和注销凭证。
>
> List enrollment, access and return evidence for [devices].

**[C608　企业文件对外共享权限审查 · Enterprise sharing audit](prompts/cases-06.md#c608)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-06.md#c608)

> 按[共享记录]找无负责人外链，起草权限复核请求。
>
> Find ownerless links in [records] and request review.

**[C1169　Microsoft 365 团队站点治理 · Microsoft 365 team sites](prompts/cases-47.md#c1169)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-47.md#c1169)

> 对[团队站点列表]核 Microsoft 365 成员、外部共享与归档责任。
>
> Audit Microsoft 365 site members, sharing and ownership in [inventory].

**交付 · Deliverable**　入转离权限矩阵和定期复核记录 · Access lifecycle matrix and review log

14 个技能分区 · units　/　22 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f03)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备最小示例、运行环境、期望状态和还原点，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A minimal example, environment, expected state and restore point.

2. **试作 · Prototype**　把“入转离权限矩阵和定期复核记录”缩成能单独检查的一个样本，用“权限再认证”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Access lifecycle matrix and review log). Annotate the first decision involving Access recertification. Save the original.

3. **变式 · Stress test**　加入“转岗后保留旧审批权”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Former approver changes teams. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　按现职逐条复核，避免历史授权叠加。按同一方法完成其余部分，交付“入转离权限矩阵和定期复核记录”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Review by current role to prevent accumulated rights. Apply the check across the full deliverable (Access lifecycle matrix and review log). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 权限再认证 · Access recertification

定期确认访问是否仍有必要

Recheck the need for each permission

![权限再认证 · Access recertification · 转岗后保留旧审批权 · Former approver changes teams → 按现职逐条复核，避免历史授权叠加 · Review by current role to prevent accumulated rights](figures/lab-132.png)

**初阶 · Start**

我是第一次做「组织账号与权限治理」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“权限再认证”（定期确认访问是否仍有必要），让我指出它在哪里起作用。说明离完成“入转离权限矩阵和定期复核记录”还差哪一步。

I am new to Identity and access governance. Ask who will use the result and what materials I have. Demonstrate Access recertification (Recheck the need for each permission) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Access lifecycle matrix and review log.

**中阶 · Compare**

为「组织账号与权限治理」准备两版“入转离权限矩阵和定期复核记录”。先列所需材料（最小示例、运行环境、期望状态和还原点），缺项留空。A 按正常条件试作，B 只引入“转岗后保留旧审批权”。对照“权限再认证”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Identity and access governance. Target — Access lifecycle matrix and review log. Gather the inputs (A minimal example, environment, expected state and restore point) and mark gaps. Build a baseline, then vary only this condition — Former approver changes teams. Use Access recertification to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「组织账号与权限治理」的交付评审，审查[我的样稿与原始记录]。验收对象为“入转离权限矩阵和定期复核记录”。先独立判断，再处理“转岗后保留旧审批权”。用“权限再认证”复核这一方案——按现职逐条复核，避免历史授权叠加。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Identity and access governance. Deliverable — Access lifecycle matrix and review log. Record your judgment before testing this change — Former approver changes teams. Evaluate the following proposal using Access recertification — Review by current role to prevent accumulated rights. Repeat in a clean environment. Local settings can conceal missing dependencies. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

转岗后保留旧审批权。按现职逐条复核，避免历史授权叠加。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。

Former approver changes teams. Review by current role to prevent accumulated rights. Repeat in a clean environment. Local settings can conceal missing dependencies.

### 132　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[事故响应与复盘 · Incident response and postmortems](unit-13.md#k40-07) | [事后复盘 · Post-incident review](atlas-18.md#k40-07) | [事件发生与日志写入时间<br>event and ingestion timestamps](studio-40.md#t40-07) |
| 02　[备份、恢复与容灾演练 · Backup and recovery drills](unit-13.md#k40-08) | [恢复演练 · Recovery drill](atlas-18.md#k40-08) | [缺少验收的恢复步骤<br>recovery step lacking sign-off](studio-40.md#t40-08) |
| 03　[账号保护与多因素登录 · Account protection and MFA](unit-13.md#k40-09) | [多因素认证 · MFA](atlas-18.md#k40-09) | [离岗后待复核的恢复责任人<br>recovery owner requiring review](studio-40.md#t40-09) |
| 04　[权限清单与离职回收 · Access reviews and offboarding](unit-13.md#k40-10) | [最小权限 · Least privilege](atlas-18.md#k40-10) | [到期授权的撤销记录<br>revocation record for expired grant](studio-40.md#t40-10) |
| 05　[安全更新与依赖维护 · Patching and dependency hygiene](unit-13.md#k40-11) | [依赖锁定 · Dependency lock](atlas-18.md#k40-11) | [组件锁定版本差异<br>locked component version gap](studio-40.md#t40-11) |
| 06　[隐私设置与个人数据管理 · Privacy settings and personal data](unit-13.md#k40-12) | [数据最小化 · Data minimization](atlas-18.md#k40-12) | [用途未说明的字段<br>fields lacking a stated purpose](studio-40.md#t40-12) |
| 07　[岗位职责与招聘说明 · Job design and descriptions](unit-07.md#k22-01) | [任职资格 · Qualification](atlas-15.md#k22-01) | [必需与可选条件的调整<br>required versus optional criteria](studio-22.md#t22-01) |
| 08　[新人入职与带教 · Onboarding and mentoring](unit-07.md#k22-05) | [带教计划 · Mentorship plan](atlas-15.md#k22-05) | [新带教人待接手的任务<br>tasks for the new mentor](studio-22.md#t22-05) |
| 09　[团队授权与任务分配 · Delegation and ownership](unit-07.md#k22-09) | [决策权边界 · Decision authority](atlas-15.md#k22-09) | [代批权限的书面范围<br>documented limits of delegation](studio-22.md#t22-09) |
| 10　[组织调整沟通 · Change communication](unit-08.md#k22-13) | [变更影响 · Change impact](atlas-15.md#k22-13) | [两套流程各自适用的情形<br>cases governed by each process](studio-22.md#t22-13) |
| 11　[离职访谈与经验沉淀 · Exit interviews and lessons](unit-08.md#k22-14) | [离职原因归类 · Exit reason category](atlas-15.md#k22-14) | [同一回应的两个主题编码<br>two codes for one response](studio-22.md#t22-14) |
| 12　[租户边界 · Tenant boundaries](unit-19.md#k66-03) | [租户 · Tenant](atlas-26.md#kt66-01) <br>[租户隔离 · Tenant isolation](atlas-26.md#kt66-02) <br>[角色访问控制 · RBAC](atlas-25.md#kt61-26) <br>[最小权限 · Least privilege](atlas-18.md#k40-10) | [同名会议隔离证明<br>isolation check](project-66.md#s03) |
| 13　[团队、角色与邀请 · Teams and invitations](unit-19.md#k66-04) | [身份验证 · Authentication](atlas-24.md#kx40-2a) <br>[授权 · Authorization](atlas-24.md#kx40-2b) <br>[多因素认证 · MFA](atlas-18.md#k40-09) <br>[权限清单 · Access list](atlas-13.md#k03-08) <br>[接口人 · Liaison](atlas-13.md#k03-11) | [邀请撤回记录<br>revocation trace](project-66.md#s04) |
| 14　[租户导出与注销 · Export and closure](unit-19.md#k66-13) | [数据最小化 · Data minimization](atlas-18.md#k40-12) <br>[二次确认 · Secondary verification](atlas-18.md#k40-13) <br>[数据流图 · Data flow diagram](atlas-19.md#k54-09) <br>[敏感字段遮蔽 · Sensitive field masking](atlas-14.md#k10-08) | [单团队导出样本<br>one-team export](project-66.md#s13) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f03)　·　[哈佛大学 CS50 · 网络安全导论 · Harvard CS50 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)　·　[哈佛大学法学院 · 合同法公开课 · Harvard Law School / HarvardX · Contract law](https://pll.harvard.edu/course/contractsx-trust-promise-contract)

**延伸阅读 · Companion studies**　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)　·　[R54 法律引文 · Legal citations](STUDIO-RESEARCH.md#r54)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-03.md#l131)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-03.md#l133)

---

<a id="l133"></a>

## 133　业务连续性与灾备恢复 · Business continuity and recovery

**交付 · Deliverable**　模拟中断、备用流程和恢复记录 · Outage simulation, fallback and restore log

21 个技能分区 · units　/　44 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f03)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备最小示例、运行环境、期望状态和还原点，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A minimal example, environment, expected state and restore point.

2. **试作 · Prototype**　把“模拟中断、备用流程和恢复记录”缩成能单独检查的一个样本，用“业务影响分析”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Outage simulation, fallback and restore log). Annotate the first decision involving Business impact analysis. Save the original.

3. **变式 · Stress test**　加入“邮件与收款同时不可用”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Mail and checkout fail together. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　按依赖和可替代时间排恢复顺序。按同一方法完成其余部分，交付“模拟中断、备用流程和恢复记录”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Prioritise dependencies and time without alternatives. Apply the check across the full deliverable (Outage simulation, fallback and restore log). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 业务影响分析 · Business impact analysis

衡量中断对关键任务的影响

Assess interruption of essential work

![业务影响分析 · Business impact analysis · 邮件与收款同时不可用 · Mail and checkout fail together → 按依赖和可替代时间排恢复顺序 · Prioritise dependencies and time without alternatives](figures/lab-133.png)

**初阶 · Start**

我是第一次做「业务连续性与灾备恢复」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“业务影响分析”（衡量中断对关键任务的影响），让我指出它在哪里起作用。说明离完成“模拟中断、备用流程和恢复记录”还差哪一步。

I am new to Business continuity and recovery. Ask who will use the result and what materials I have. Demonstrate Business impact analysis (Assess interruption of essential work) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Outage simulation, fallback and restore log.

**中阶 · Compare**

为「业务连续性与灾备恢复」准备两版“模拟中断、备用流程和恢复记录”。先列所需材料（最小示例、运行环境、期望状态和还原点），缺项留空。A 按正常条件试作，B 只引入“邮件与收款同时不可用”。对照“业务影响分析”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Business continuity and recovery. Target — Outage simulation, fallback and restore log. Gather the inputs (A minimal example, environment, expected state and restore point) and mark gaps. Build a baseline, then vary only this condition — Mail and checkout fail together. Use Business impact analysis to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「业务连续性与灾备恢复」的交付评审，审查[我的样稿与原始记录]。验收对象为“模拟中断、备用流程和恢复记录”。先独立判断，再处理“邮件与收款同时不可用”。用“业务影响分析”复核这一方案——按依赖和可替代时间排恢复顺序。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Business continuity and recovery. Deliverable — Outage simulation, fallback and restore log. Record your judgment before testing this change — Mail and checkout fail together. Evaluate the following proposal using Business impact analysis — Prioritise dependencies and time without alternatives. Repeat in a clean environment. Local settings can conceal missing dependencies. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

邮件与收款同时不可用。按依赖和可替代时间排恢复顺序。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。

Mail and checkout fail together. Prioritise dependencies and time without alternatives. Repeat in a clean environment. Local settings can conceal missing dependencies.

### 133　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[系统架构图与技术选型 · Architecture diagrams and trade-offs](unit-13.md#k40-01) | [技术选型 · Technology selection](atlas-17.md#k40-01) | [旧系统必须支持的接口<br>required legacy interface](studio-40.md#t40-01) |
| 02　[开发环境与容器配置 · Environments and containers](unit-13.md#k40-02) | [镜像构建 · Image build](atlas-17.md#k40-02) | [基础版本与制品记录<br>base version and artefact record](studio-40.md#t40-02) |
| 03　[持续集成与部署流水线 · CI/CD pipelines](unit-13.md#k40-03) | [流水线门禁 · Pipeline gate](atlas-17.md#k40-03) | [尚未完成的必检项目<br>pending required check](studio-40.md#t40-03) |
| 04　[域名、证书与上线核对 · Domains, certificates and launch checks](unit-13.md#k40-04) | [证书有效期 · Certificate validity period](atlas-17.md#k40-04) | [相互矛盾的日期来源<br>sources of inconsistent dates](studio-40.md#t40-04) |
| 05　[日志、指标与告警 · Logs, metrics and alerts](unit-13.md#k40-05) | [告警阈值 · Alert threshold](atlas-17.md#k40-05) | [越界持续时间与恢复记录<br>breach duration and recovery](studio-40.md#t40-05) |
| 06　[容量规划与云成本 · Capacity and cloud spending](unit-13.md#k40-06) | [预留实例 · Reserved instance](atlas-17.md#k40-06) | [承诺容量与实际用量差<br>committed versus actual usage](studio-40.md#t40-06) |
| 07　[事故响应与复盘 · Incident response and postmortems](unit-13.md#k40-07) | [事后复盘 · Post-incident review](atlas-18.md#k40-07) | [事件发生与日志写入时间<br>event and ingestion timestamps](studio-40.md#t40-07) |
| 08　[备份、恢复与容灾演练 · Backup and recovery drills](unit-13.md#k40-08) | [恢复演练 · Recovery drill](atlas-18.md#k40-08) | [缺少验收的恢复步骤<br>recovery step lacking sign-off](studio-40.md#t40-08) |
| 09　[权限清单与离职回收 · Access reviews and offboarding](unit-13.md#k40-10) | [最小权限 · Least privilege](atlas-18.md#k40-10) | [到期授权的撤销记录<br>revocation record for expired grant](studio-40.md#t40-10) |
| 10　[服务与依赖 · Services](unit-20.md#k86-06) | [镜像构建 · Image build](atlas-17.md#k40-02) <br>[依赖锁定 · Dependency lock](atlas-18.md#k40-11) <br>[运行时依赖 · Runtime dependency](atlas-13.md#k06-06) <br>[语义化版本 · Semantic versioning](atlas-13.md#k06-13) | [版本清单<br>version list](project-86.md#s06) |
| 11　[导入与校验 · Ingest and checks](unit-20.md#k86-07) | [文件选择器 · File picker](atlas-26.md#kt64-01) <br>[操作日志 · Operation journal](atlas-26.md#kt64-04) <br>[差异清单 · Delta list](atlas-14.md#k10-03) <br>[内容哈希 · Content hash](atlas-14.md#k10-09) <br>[空跑 · Dry run](atlas-26.md#kt87-03) | [导入差异表<br>import diff](project-86.md#s07) |
| 12　[同步冲突 · Sync conflicts](unit-20.md#k86-08) | [离线优先 · Offline first](atlas-25.md#kt62-05) <br>[冲突解决 · Conflict resolution](atlas-25.md#kt62-06) <br>[原子写入 · Atomic write](atlas-13.md#k06-10) <br>[状态一致性 · State consistency](atlas-07.md#ko16-17) | [两端改动样本<br>edit conflict](project-86.md#s08) |
| 13　[版本和快照 · Versions and snapshots](unit-20.md#k86-09) | [快照 · Snapshot](atlas-26.md#kt86-02) <br>[版本标记 · Version tag](atlas-13.md#k03-15) <br>[回滚 · Rollback](atlas-07.md#ko17-27) | [快照时间线<br>snapshot timeline](project-86.md#s09) |
| 14　[独立副本 · Independent copies](unit-20.md#k86-10) | [增量备份 · Incremental backup](atlas-26.md#kt86-03) <br>[恢复点目标 · Recovery point objective](atlas-24.md#kx40-1a) <br>[恢复时间目标 · Recovery time objective](atlas-24.md#kx40-1b) | [独立副本清单<br>backup inventory](project-86.md#s10) |
| 15　[恢复演练 · Restore drill](unit-20.md#k86-11) | [恢复验证 · Restore verification](atlas-26.md#kt86-04) <br>[恢复演练 · Recovery drill](atlas-18.md#k40-08) <br>[验收标准 · Acceptance criteria](atlas-15.md#k21-12) | [空目录恢复记录<br>restore record](project-86.md#s11) |
| 16　[告警与诊断 · Alerts](unit-20.md#k86-12) | [日志 · Log](atlas-24.md#kx40-3a) <br>[指标 · Metric](atlas-24.md#kx40-3b) <br>[告警阈值 · Alert threshold](atlas-17.md#k40-05) <br>[事后复盘 · Post-incident review](atlas-18.md#k40-07) <br>[故障现象描述 · Fault description](atlas-20.md#k60-01) <br>[故障时间线 · Fault timeline](atlas-20.md#k60-03) | [异常告警样本<br>alert sample](project-86.md#s12) |
| 17　[维护与升级 · Maintenance](unit-20.md#k86-13) | [巡检记录 · Inspection log](atlas-20.md#k60-05) <br>[维护周期 · Maintenance interval](atlas-18.md#k44-14) <br>[向后兼容 · Backward compatibility](atlas-13.md#k06-17) <br>[变更日志 · Changelog](atlas-13.md#k05-14) | [升级回退表<br>rollback sheet](project-86.md#s13) |
| 18　[迁移和退役 · Migration and retirement](unit-20.md#k86-14) | [数据迁移 · Schema migration](atlas-25.md#kt61-24) <br>[并行运行 · Parallel run](atlas-26.md#kt70-05) <br>[切换窗口 · Cutover window](atlas-26.md#kt70-06) <br>[交接清单 · Handover checklist](atlas-15.md#k20-14) | [旧设备退役清单<br>retirement list](project-86.md#s14) |
| 19　[风险登记与应对预案 · Risk planning](unit-07.md#k21-10) | [风险触发器 · Risk trigger](atlas-15.md#k21-10) | [达到阈值时的判定规则<br>rule at threshold equality](studio-21.md#t21-10) |
| 20　[供应商交付与验收 · Vendor deliverables](unit-07.md#k21-12) | [验收标准 · Acceptance criteria](atlas-15.md#k21-12) | [未通过的文档验收项<br>open documentation criterion](studio-21.md#t21-12) |
| 21　[项目结项与复盘 · Closeout and retrospectives](unit-07.md#k21-13) | [经验教训库 · Lessons learned repository](atlas-15.md#k21-13) | [旧条目与新名称的共因<br>common cause across aliases](studio-21.md#t21-13) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f03)　·　[哈佛大学 CS50 · 网络安全导论 · Harvard CS50 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)　·　[斯坦福大学 CS144 网络课程 · Stanford CS144](https://cs144.github.io/)

**延伸阅读 · Companion studies**　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)　·　[P86 DRBoost: Boosting Degraded Read Performance in MSR-Coded Storage Clusters](PROJECT-RESEARCH.md#p86)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-03.md#l132)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-03.md#l134)

---

<a id="l134"></a>

## 134　专业软件插件开发 · Creative software plugins

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C601　插件市场与开发者生态 · Extension marketplace](prompts/cases-05.md#c601)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-05.md#c601)

> 为[插件清单]写上架标准、版本兼容矩阵、下架通知和用户迁移提示。
>
> Specify publication, compatibility, delisting and migration notices for [plugins].

**交付 · Deliverable**　编辑器插件、示例文件与兼容清单 · Editor plugin, sample files and compatibility notes

17 个技能分区 · units　/　40 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f03)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备最小示例、运行环境、期望状态和还原点，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A minimal example, environment, expected state and restore point.

2. **试作 · Prototype**　把“编辑器插件、示例文件与兼容清单”缩成能单独检查的一个样本，用“宿主接口”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Editor plugin, sample files and compatibility notes). Annotate the first decision involving Host API. Save the original.

3. **变式 · Stress test**　加入“新版编辑器调整选区返回值”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Selection format changes. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　用同一文件跨版比选区，检测隐性兼容问题。按同一方法完成其余部分，交付“编辑器插件、示例文件与兼容清单”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Compare one fixture across versions for silent changes. Apply the check across the full deliverable (Editor plugin, sample files and compatibility notes). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 宿主接口 · Host API

编辑器向插件开放的功能

Editor capabilities exposed to a plugin

![宿主接口 · Host API · 新版编辑器调整选区返回值 · Selection format changes → 用同一文件跨版比选区，检测隐性兼容问题 · Compare one fixture across versions for silent changes](figures/lab-134.png)

**初阶 · Start**

我是第一次做「专业软件插件开发」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“宿主接口”（编辑器向插件开放的功能），让我指出它在哪里起作用。说明离完成“编辑器插件、示例文件与兼容清单”还差哪一步。

I am new to Creative software plugins. Ask who will use the result and what materials I have. Demonstrate Host API (Editor capabilities exposed to a plugin) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Editor plugin, sample files and compatibility notes.

**中阶 · Compare**

为「专业软件插件开发」准备两版“编辑器插件、示例文件与兼容清单”。先列所需材料（最小示例、运行环境、期望状态和还原点），缺项留空。A 按正常条件试作，B 只引入“新版编辑器调整选区返回值”。对照“宿主接口”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Creative software plugins. Target — Editor plugin, sample files and compatibility notes. Gather the inputs (A minimal example, environment, expected state and restore point) and mark gaps. Build a baseline, then vary only this condition — Selection format changes. Use Host API to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「专业软件插件开发」的交付评审，审查[我的样稿与原始记录]。验收对象为“编辑器插件、示例文件与兼容清单”。先独立判断，再处理“新版编辑器调整选区返回值”。用“宿主接口”复核这一方案——用同一文件跨版比选区，检测隐性兼容问题。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Creative software plugins. Deliverable — Editor plugin, sample files and compatibility notes. Record your judgment before testing this change — Selection format changes. Evaluate the following proposal using Host API — Compare one fixture across versions for silent changes. Repeat in a clean environment. Local settings can conceal missing dependencies. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

新版编辑器调整选区返回值。用同一文件跨版比选区，检测隐性兼容问题。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。

Selection format changes. Compare one fixture across versions for silent changes. Repeat in a clean environment. Local settings can conceal missing dependencies.

### 134　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[读懂陌生代码库 · Codebase walkthroughs](unit-02.md#k06-01) | [入口点 · Entry point](atlas-13.md#k06-01) | [实际解析的入口路径<br>resolved entry path](studio-06.md#t06-01) |
| 02　[后端服务与接口设计 · Back ends and APIs](unit-02.md#k06-04) | [幂等性 · Idempotency](atlas-13.md#k06-04) | [重放后的新增记录数<br>new records after replay](studio-06.md#t06-04) |
| 03　[桌面应用与跨平台打包 · Desktop apps and packaging](unit-02.md#k06-06) | [运行时依赖 · Runtime dependency](atlas-13.md#k06-06) | [不可用功能和降级提示<br>disabled feature and fallback](studio-06.md#t06-06) |
| 04　[代码审查与重构 · Code reviews and refactoring](unit-03.md#k06-11) | [圈复杂度 · Cyclomatic complexity](atlas-13.md#k06-11) | [新增独立判断分支数<br>new independent branches](studio-06.md#t06-11) |
| 05　[测试设计与回归用例 · Test planning and regression suites](unit-03.md#k06-12) | [边界条件 · Edge case](atlas-13.md#k06-12) | [空输入的预期返回值<br>expected empty result](studio-06.md#t06-12) |
| 06　[Git 协作与版本发布 · Git workflows and releases](unit-03.md#k06-13) | [语义化版本 · Semantic versioning](atlas-13.md#k06-13) | [受影响的调用方字段<br>affected client field](studio-06.md#t06-13) |
| 07　[开发文档与接口示例 · Developer docs and API examples](unit-03.md#k06-14) | [契约测试 · Contract test](atlas-13.md#k06-14) | [空值下消费方预期<br>consumer expectation for null](studio-06.md#t06-14) |
| 08　[旧系统升级与兼容性 · Legacy modernization and compatibility](unit-03.md#k06-17) | [向后兼容 · Backward compatibility](atlas-13.md#k06-17) | [旧版载入时的默认行为<br>legacy loading defaults](studio-06.md#t06-17) |
| 09　[三维灯光与渲染 · Lighting and rendering](unit-06.md#k16-08) | [三点布光 · Three-point lighting](atlas-14.md#k16-08) | [主体与背景分离边缘<br>subject separation edge](studio-16.md#t16-08) |
| 10　[跨软件资产导出 · Asset interchange](unit-06.md#k16-16) | [命名规范 · Naming convention](atlas-15.md#k16-16) | [重名资产的来源编号<br>source IDs for namesakes](studio-16.md#t16-16) |
| 11　[进度、线程与取消 · Progress and cancellation](unit-19.md#k64-08) | [后台工作线程 · Worker thread](atlas-26.md#kt64-03) <br>[异步任务 · Async task](atlas-07.md#ko16-59) <br>[竞态条件 · Race condition](atlas-07.md#ko16-62) <br>[资源释放 · Resource cleanup](atlas-07.md#ko17-32) | [中途取消时序图<br>cancellation timeline](project-64.md#s08) |
| 12　[跨平台验证 · Portability](unit-19.md#k64-11) | [运行时依赖 · Runtime dependency](atlas-13.md#k06-06) <br>[断点策略 · Breakpoint strategy](atlas-17.md#k37-09) <br>[文件编码 · File encoding](atlas-07.md#ko17-30) <br>[差分测试 · Differential testing](atlas-08.md#ko17-64) | [双系统文件名样本<br>cross-system filenames](project-64.md#s11) |
| 13　[内存与耗时 · Memory and time](unit-19.md#k64-12) | [时间复杂度 · Time complexity](atlas-13.md#k06-02) <br>[空间复杂度 · Space complexity](atlas-07.md#ko16-72) <br>[资源释放 · Resource cleanup](atlas-07.md#ko17-32) <br>[监视表达式 · Watch expression](atlas-08.md#ko17-60) | [小批与大批耗时<br>batch timings](project-64.md#s12) |
| 14　[日志和复现 · Logging and reproduction](unit-19.md#k64-13) | [实际行为 · Actual behavior](atlas-07.md#ko17-4) <br>[调用栈 · Call stack](atlas-07.md#ko17-5) <br>[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6) <br>[回归测试 · Regression testing](atlas-07.md#ko17-9) <br>[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10) <br>[日志级别 · Log level](atlas-08.md#ko17-61) <br>[结构化日志 · Structured logging](atlas-08.md#ko17-62) <br>[根因分析 · Root cause analysis](atlas-08.md#ko17-75) | [最小失败目录<br>minimal failing folder](project-64.md#s13) |
| 15　[自动化测试 · Automated tests](unit-19.md#k64-14) | [边界条件 · Edge case](atlas-13.md#k06-12) <br>[单元测试 · Unit test](atlas-07.md#ko16-66) <br>[集成测试 · Integration test](atlas-07.md#ko16-67) <br>[端到端测试 · End-to-end test](atlas-07.md#ko16-68) <br>[测试替身 · Test double](atlas-07.md#ko16-69) <br>[测试夹具 · Test fixture](atlas-07.md#ko17-26) <br>[清理阶段 · Teardown](atlas-08.md#ko17-71) | [临时目录回归测试<br>fixture test](project-64.md#s14) |
| 16　[打包、签名与卸载 · Packaging and removal](unit-19.md#k64-15) | [安装包 · Installer](atlas-26.md#kt64-05) <br>[应用签名 · App signing](atlas-25.md#kt62-08) <br>[构建产物 · Build artifact](atlas-25.md#kt61-39) | [安装与卸载核对表<br>install and removal checks](project-64.md#s15) |
| 17　[兼容升级 · Updates and compatibility](unit-19.md#k64-16) | [自动更新 · Automatic update](atlas-26.md#kt64-06) <br>[语义化版本 · Semantic versioning](atlas-13.md#k06-13) <br>[向后兼容 · Backward compatibility](atlas-13.md#k06-17) <br>[变更日志 · Changelog](atlas-13.md#k05-14) | [旧版配置兼容表<br>legacy settings test](project-64.md#s16) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f03)　·　[哈佛大学 CS50 · Python 单元测试讲义 · Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)　·　[卡内基梅隆大学 · 计算机图形学 · Carnegie Mellon · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)

**延伸阅读 · Companion studies**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　·　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-03.md#l133)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-03.md#l135)

---

<a id="l135"></a>

## 135　编程语言与解释器入门 · Small language implementation

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C592　编译器与调试器开发 · Compiler and debugger](prompts/cases-05.md#c592)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-05.md#c592)

> 将[代码样例]拆成语法树、中间表示和执行轨迹，标出断点可观察值。
>
> Trace [code] through parsing and intermediate form and list values at breakpoints.

**交付 · Deliverable**　能运行绘图指令的微型解释器 · A miniature drawing-language interpreter

15 个技能分区 · units　/　36 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f03)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备最小示例、运行环境、期望状态和还原点，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A minimal example, environment, expected state and restore point.

2. **试作 · Prototype**　把“能运行绘图指令的微型解释器”缩成能单独检查的一个样本，用“抽象语法树”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (A miniature drawing-language interpreter). Annotate the first decision involving Abstract syntax tree. Save the original.

3. **变式 · Stress test**　加入“前进两次后右转一次”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Move twice then turn once. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　把转向放在重复块外，验证作用范围。按同一方法完成其余部分，交付“能运行绘图指令的微型解释器”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Keep the turn outside the loop to verify scope. Apply the check across the full deliverable (A miniature drawing-language interpreter). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 抽象语法树 · Abstract syntax tree

按含义组织指令的树

Tree of operations and operands

![抽象语法树 · Abstract syntax tree · 前进两次后右转一次 · Move twice then turn once → 把转向放在重复块外，验证作用范围 · Keep the turn outside the loop to verify scope](figures/lab-135.png)

**初阶 · Start**

我是第一次做「编程语言与解释器入门」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“抽象语法树”（按含义组织指令的树），让我指出它在哪里起作用。说明离完成“能运行绘图指令的微型解释器”还差哪一步。

I am new to Small language implementation. Ask who will use the result and what materials I have. Demonstrate Abstract syntax tree (Tree of operations and operands) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — A miniature drawing-language interpreter.

**中阶 · Compare**

为「编程语言与解释器入门」准备两版“能运行绘图指令的微型解释器”。先列所需材料（最小示例、运行环境、期望状态和还原点），缺项留空。A 按正常条件试作，B 只引入“前进两次后右转一次”。对照“抽象语法树”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Small language implementation. Target — A miniature drawing-language interpreter. Gather the inputs (A minimal example, environment, expected state and restore point) and mark gaps. Build a baseline, then vary only this condition — Move twice then turn once. Use Abstract syntax tree to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「编程语言与解释器入门」的交付评审，审查[我的样稿与原始记录]。验收对象为“能运行绘图指令的微型解释器”。先独立判断，再处理“前进两次后右转一次”。用“抽象语法树”复核这一方案——把转向放在重复块外，验证作用范围。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Small language implementation. Deliverable — A miniature drawing-language interpreter. Record your judgment before testing this change — Move twice then turn once. Evaluate the following proposal using Abstract syntax tree — Keep the turn outside the loop to verify scope. Repeat in a clean environment. Local settings can conceal missing dependencies. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

前进两次后右转一次。把转向放在重复块外，验证作用范围。在干净环境按交接说明重做一次。本机残留设置可能让缺少依赖的实现看似正常。

Move twice then turn once. Keep the turn outside the loop to verify scope. Repeat in a clean environment. Local settings can conceal missing dependencies.

### 135　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[读懂陌生代码库 · Codebase walkthroughs](unit-02.md#k06-01) | [入口点 · Entry point](atlas-13.md#k06-01) | [实际解析的入口路径<br>resolved entry path](studio-06.md#t06-01) |
| 02　[算法讲解与复杂度比较 · Algorithm comparisons](unit-02.md#k06-02) | [时间复杂度 · Time complexity](atlas-13.md#k06-02) | [规模与操作次数比<br>input and operation ratios](studio-06.md#t06-02) |
| 03　[网站前端开发 · Web front ends](unit-02.md#k06-03) | [响应式断点 · Responsive breakpoint](atlas-13.md#k06-03) | [断点两侧布局截图<br>layouts across the breakpoint](studio-06.md#t06-03) |
| 04　[后端服务与接口设计 · Back ends and APIs](unit-02.md#k06-04) | [幂等性 · Idempotency](atlas-13.md#k06-04) | [重放后的新增记录数<br>new records after replay](studio-06.md#t06-04) |
| 05　[代码审查与重构 · Code reviews and refactoring](unit-03.md#k06-11) | [圈复杂度 · Cyclomatic complexity](atlas-13.md#k06-11) | [新增独立判断分支数<br>new independent branches](studio-06.md#t06-11) |
| 06　[测试设计与回归用例 · Test planning and regression suites](unit-03.md#k06-12) | [边界条件 · Edge case](atlas-13.md#k06-12) | [空输入的预期返回值<br>expected empty result](studio-06.md#t06-12) |
| 07　[Git 协作与版本发布 · Git workflows and releases](unit-03.md#k06-13) | [语义化版本 · Semantic versioning](atlas-13.md#k06-13) | [受影响的调用方字段<br>affected client field](studio-06.md#t06-13) |
| 08　[开发文档与接口示例 · Developer docs and API examples](unit-03.md#k06-14) | [契约测试 · Contract test](atlas-13.md#k06-14) | [空值下消费方预期<br>consumer expectation for null](studio-06.md#t06-14) |
| 09　[代数与函数图像 · Algebra and function plots](unit-09.md#k28-01) | [零点 · Zero](atlas-16.md#k28-01) | [平移后零点坐标<br>translated root coordinates](studio-28.md#t28-01) |
| 10　[几何作图与空间想象 · Geometry and spatial reasoning](unit-09.md#k28-02) | [辅助线 · Construction line](atlas-16.md#k28-02) | [失去推导依据的角或边<br>angle or side losing its derivation](studio-28.md#t28-02) |
| 11　[微积分与线性代数直觉 · Calculus and linear algebra intuition](unit-09.md#k28-03) | [梯度 · Gradient](atlas-16.md#k28-03) | [缩放前后对应偏导数<br>partial derivative under rescaling](studio-28.md#t28-03) |
| 12　[虚拟科学演示与读图练习 · Virtual demonstrations and diagram reading](unit-09.md#k28-14) | [参数滑块 · Parameter slider](atlas-16.md#k28-14) | [端点与邻近值的表现<br>endpoint versus neighbouring values](studio-28.md#t28-14) |
| 13　[错误提示与找回 · Error recovery](unit-19.md#k64-10) | [错误消息 · Error message](atlas-07.md#ko17-21) <br>[异常处理 · Exception handling](atlas-07.md#ko17-25) <br>[文件未找到 · FileNotFoundError](atlas-07.md#ko17-44) <br>[目录误作文件 · IsADirectoryError](atlas-07.md#ko17-45) <br>[非目录错误 · NotADirectoryError](atlas-07.md#ko17-46) <br>[权限错误 · PermissionError](atlas-07.md#ko17-47) <br>[解码错误 · UnicodeDecodeError](atlas-07.md#ko17-48) <br>[编码错误 · UnicodeEncodeError](atlas-07.md#ko17-49) <br>[操作日志 · Operation journal](atlas-26.md#kt64-04) | [每类错误的恢复入口<br>recovery per error](project-64.md#s10) |
| 14　[日志和复现 · Logging and reproduction](unit-19.md#k64-13) | [实际行为 · Actual behavior](atlas-07.md#ko17-4) <br>[调用栈 · Call stack](atlas-07.md#ko17-5) <br>[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6) <br>[回归测试 · Regression testing](atlas-07.md#ko17-9) <br>[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10) <br>[日志级别 · Log level](atlas-08.md#ko17-61) <br>[结构化日志 · Structured logging](atlas-08.md#ko17-62) <br>[根因分析 · Root cause analysis](atlas-08.md#ko17-75) | [最小失败目录<br>minimal failing folder](project-64.md#s13) |
| 15　[自动化测试 · Automated tests](unit-19.md#k64-14) | [边界条件 · Edge case](atlas-13.md#k06-12) <br>[单元测试 · Unit test](atlas-07.md#ko16-66) <br>[集成测试 · Integration test](atlas-07.md#ko16-67) <br>[端到端测试 · End-to-end test](atlas-07.md#ko16-68) <br>[测试替身 · Test double](atlas-07.md#ko16-69) <br>[测试夹具 · Test fixture](atlas-07.md#ko17-26) <br>[清理阶段 · Teardown](atlas-08.md#ko17-71) | [临时目录回归测试<br>fixture test](project-64.md#s14) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f03)　·　[哈佛大学 CS50 · Python 单元测试讲义 · Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)　·　[麻省理工学院 · 游戏设计方法 · MIT · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)

**延伸阅读 · Companion studies**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　·　[R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-03.md#l134)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-04.md#l136)

---
