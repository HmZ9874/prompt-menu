# 62　手机 App 开发 · Mobile apps　·　1/1

[62　手机 App 开发 · Mobile apps](project-62.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p62)

**图解分册 · Illustrated volumes**　[62.01–62.21](cards-62-1.md)

做一本离线观鸟手账 · Build an offline birding log

原有图例保留原练习场景。先看图理解原理，再把自己的材料带入分级提示词。每张卡可独立练习。<br>
Earlier illustrations retain their own cases. Use them to read the principle, then bring your project to the prompts. Each card can be studied separately.

[62.01 移动用户与情境 · Mobile contexts](#62-01) · [62.02 原生与跨平台 · Native and cross-platform](#62-02) · [62.03 首版范围 · First release scope](#62-03) · [62.04 页面流程 · Screen flow](#62-04) · [62.05 移动导航 · Navigation](#62-05) · [62.06 屏幕与触控 · Screen and touch](#62-06) · [62.07 组件和设计系统 · Components](#62-07) · [62.08 开发环境与依赖 · Build environment](#62-08) · [62.09 应用生命周期 · App lifecycle](#62-09) · [62.10 记录模型 · Record model](#62-10) · [62.11 编辑与校验 · Input and validation](#62-11) · [62.12 设备能力与许可 · Device features and consent](#62-12) · [62.13 数据持久化 · Persistence](#62-13) · [62.14 网络与同步 · Network and sync](#62-14) · [62.15 登录与通知 · Sign-in and alerts](#62-15) · [62.16 本地化与无障碍 · Localization and access](#62-16) · [62.17 电量与性能 · Battery and performance](#62-17) · [62.18 单元与用户测试 · Automated and user tests](#62-18) · [62.19 故障定位 · Crash triage](#62-19) · [62.20 测试包与上架准备 · Beta and submission](#62-20) · [62.21 升级、迁移与支持 · Upgrades and support](#62-21)

<a id="62-01"></a>

## 62.01　移动用户与情境 · Mobile contexts

**本节交付 · Deliverable**　野外记录情境图 · field-use sketch

[用户故事 · User story](#05-10) · [问题访谈 · Problem interview](#o13-1) · [待办任务 · Jobs to be done](#o13-33) · [绕行方案 · Workaround](#o13-37)

<a id="05-10"></a>

### 用户故事 · User story

[62.01　移动用户与情境 · Mobile contexts](project-62.md#s01)　·　`05.10`

以角色身份描述一个具体使用场景。<br>
A specific use case told from a role’s perspective.

![用户故事 · User story](figures/05-10.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“移动用户与情境”这一步，用一个小例子说明用户故事。指出我能在成品中找到的线索。

Build an offline birding log. Show user story in a small example for mobile contexts. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出野外记录情境图，标出用户故事的依据。原练习是“写成作为仓库管理员我要扫码入库”。写出迁移到移动用户与情境时必须改动的一个假设。

Use [my inputs] to produce this evidence — field-use sketch. Mark an example of user story. Compare with the reference exercise “Write as a warehouse manager I want to scan items in”. Which assumption changes for mobile contexts?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的野外记录情境图]。按“以角色身份描述一个具体使用场景”判断用户故事是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my field-use sketch] for user story. Apply this definition — A specific use case told from a role’s perspective. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　脱离角色的需求容易变成技术自嗨。

Role-free requirements become tech self-indulgence.

[↑ 62.01](#62-01) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o13-1"></a>

### 问题访谈 · Problem interview

[62.01　移动用户与情境 · Mobile contexts](project-62.md#s01)　·　`o13.1`

追问真实经历来判断困扰是否发生。<br>
Reconstruct real incidents to check whether a problem occurs.

![问题访谈 · Problem interview](../05-生意与产品/13-需求验证/figures/13-01.png)

图例练习 · Illustration exercise<br>
共享摄影棚想法。手边只有一间空房和五个体验时段，没有付费数据。 找出谁常缺拍摄空间。问最近一次放弃拍摄的经过，记录没有发生的回答。<br>
Shared photo studio idea. One room and five trial slots. No payment history. Identify frequent space problems. Ask about the last canceled shoot and accept none.

**初阶 · Beginner**　做一本离线观鸟手账。在“移动用户与情境”这一步，用一个小例子说明问题访谈。指出我能在成品中找到的线索。

Build an offline birding log. Show problem interview in a small example for mobile contexts. Name a clue I can find in the result.

**中阶 · Intermediate**　把“追问真实经历来判断困扰是否发生”用在[我的野外记录情境图]里。给出运用问题访谈之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my field-use sketch] — Reconstruct real incidents to check whether a problem occurs. Show before and after versions for problem interview. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的野外记录情境图]。按“追问真实经历来判断困扰是否发生”判断问题访谈是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my field-use sketch] for problem interview. Apply this definition — Reconstruct real incidents to check whether a problem occurs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 真实损失比抽象兴趣具体。只找支持证据会漏掉替代解释。

In the illustrated case — Actual loss is more concrete than interest. Confirming evidence can hide alternatives.

[↑ 62.01](#62-01) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o13-33"></a>

### 待办任务 · Jobs to be done

[62.01　移动用户与情境 · Mobile contexts](project-62.md#s01)　·　`o13.33`

用户想取得的进展。<br>
Progress a user seeks.

![待办任务 · Jobs to be done](../05-生意与产品/13-需求验证/figures/13-33.png)

图例练习 · Illustration exercise<br>
社区试办共享打印。受访者说想用，但最近多去便利店，每次步行15分钟。 围绕「待办任务」，追问为何必须纸本。展示关键一步和预期结果。<br>
Residents like a shared printer idea but usually walk 15 minutes to a shop. Focus on “Jobs to be done”. Ask why paper is needed. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“移动用户与情境”这一步，用一个小例子说明待办任务。指出我能在成品中找到的线索。

Build an offline birding log. Show jobs to be done in a small example for mobile contexts. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用户想取得的进展”用在[我的野外记录情境图]里。给出运用待办任务之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my field-use sketch] — Progress a user seeks. Show before and after versions for jobs to be done. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的野外记录情境图]。按“用户想取得的进展”判断待办任务是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my field-use sketch] for jobs to be done. Apply this definition — Progress a user seeks. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 任务决定替代品。

In the illustrated case — Jobs define alternatives.

[↑ 62.01](#62-01) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o13-37"></a>

### 绕行方案 · Workaround

[62.01　移动用户与情境 · Mobile contexts](project-62.md#s01)　·　`o13.37`

临时解决方法。<br>
Improvised solution.

![绕行方案 · Workaround](../05-生意与产品/13-需求验证/figures/13-37.png)

图例练习 · Illustration exercise<br>
社区试办共享打印。受访者说想用，但最近多去便利店，每次步行15分钟。 围绕「绕行方案」，查是否托人打印。展示关键一步和预期结果。<br>
Residents like a shared printer idea but usually walk 15 minutes to a shop. Focus on “Workaround”. Ask about proxy printing. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“移动用户与情境”这一步，用一个小例子说明绕行方案。指出我能在成品中找到的线索。

Build an offline birding log. Show workaround in a small example for mobile contexts. Name a clue I can find in the result.

**中阶 · Intermediate**　把“临时解决方法”用在[我的野外记录情境图]里。给出运用绕行方案之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my field-use sketch] — Improvised solution. Show before and after versions for workaround. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的野外记录情境图]。按“临时解决方法”判断绕行方案是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my field-use sketch] for workaround. Apply this definition — Improvised solution. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 隐藏替代压低需求。

In the illustrated case — Hidden options reduce demand.

[↑ 62.01](#62-01) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="62-02"></a>

## 62.02　原生与跨平台 · Native and cross-platform

**本节交付 · Deliverable**　设备覆盖表 · device coverage

[原生应用 · Native app](#t62-01) · [跨平台框架 · Cross-platform framework](#t62-02) · [技术选型 · Technology selection](#40-01)

<a id="t62-01"></a>

### 原生应用 · Native app

[62.02　原生与跨平台 · Native and cross-platform](project-62.md#s02)　·　`T62.01`

针对一个系统的界面与服务构建应用。<br>
Build for one platform’s UI and services.

![原生应用 · Native app](figures/px-62-01.png)

设备 → 系统接口 → 相机 · Device → API → Camera

**初阶 · Beginner**　做一本离线观鸟手账。用“设备 → 系统接口 → 相机”演示原生应用，让我指出在哪一步可以看出效果。

Build an offline birding log. Show native app with “Device → API → Camera”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对原生与跨平台，把“设备 → 系统接口 → 相机”换成[我的材料]里的例子。保留原生应用的关键关系，做出设备覆盖表并标一处可能失败的地方。

For native and cross-platform, adapt “Device → API → Camera” to [my material]. Show how native app works in the new case. Produce this evidence — device coverage. Mark one possible failure.

**高阶 · Advanced**　作为移动开发工程师，审查[我的设备覆盖表]中的原生应用。已知“实机能力需要在目标设备复核”。比较模拟器与真机拒绝相机后的文字记录入口。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mobile developer, review native app in [my device coverage]. Use this criterion — Verify device features on target hardware. Compare text entry after camera denial on simulator and device. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　实机能力需要在目标设备复核。

Verify device features on target hardware.

[↑ 62.02](#62-02) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="t62-02"></a>

### 跨平台框架 · Cross-platform framework

[62.02　原生与跨平台 · Native and cross-platform](project-62.md#s02)　·　`T62.02`

用共享工程交付多个系统。<br>
Target multiple platforms from a shared project.

![跨平台框架 · Cross-platform framework](figures/px-62-02.png)

共享逻辑 → 平台适配 → 两端 · Shared → Adapt → Two builds

**初阶 · Beginner**　做一本离线观鸟手账。用“共享逻辑 → 平台适配 → 两端”演示跨平台框架，让我指出在哪一步可以看出效果。

Build an offline birding log. Show cross-platform framework with “Shared → Adapt → Two builds”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对原生与跨平台，把“共享逻辑 → 平台适配 → 两端”换成[我的材料]里的例子。保留跨平台框架的关键关系，做出设备覆盖表并标一处可能失败的地方。

For native and cross-platform, adapt “Shared → Adapt → Two builds” to [my material]. Show how cross-platform framework works in the new case. Produce this evidence — device coverage. Mark one possible failure.

**高阶 · Advanced**　作为移动开发工程师，审查[我的设备覆盖表]中的跨平台框架。已知“同一逻辑可能有不同返回行为”。在两端保存同一条记录，分列共用逻辑和平台差异。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mobile developer, review cross-platform framework in [my device coverage]. Use this criterion — Back navigation can differ across platforms. Save one sighting on both platforms and separate shared logic from differences. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　同一逻辑可能有不同返回行为。

Back navigation can differ across platforms.

[↑ 62.02](#62-02) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-01"></a>

### 技术选型 · Technology selection

[62.02　原生与跨平台 · Native and cross-platform](project-62.md#s02)　·　`40.01`

为某项功能选定具体产品或服务。<br>
Choosing a concrete product or service for a function.

![技术选型 · Technology selection](figures/40-01.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“原生与跨平台”这一步，用一个小例子说明技术选型。指出我能在成品中找到的线索。

Build an offline birding log. Show technology selection in a small example for native and cross-platform. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出设备覆盖表，标出技术选型的依据。原练习是“在方案文档中写明所选服务及替代理由”。写出迁移到原生与跨平台时必须改动的一个假设。

Use [my inputs] to produce this evidence — device coverage. Mark an example of technology selection. Compare with the reference exercise “Record the chosen service and why alternatives were rejected”. Which assumption changes for native and cross-platform?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的设备覆盖表]。按“为某项功能选定具体产品或服务”判断技术选型是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my device coverage] for technology selection. Apply this definition — Choosing a concrete product or service for a function. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有依据的选型会在迁移时暴露隐性限制。

Unjustified choices surface hidden limits during migration.

[↑ 62.02](#62-02) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="62-03"></a>

## 62.03　首版范围 · First release scope

**本节交付 · Deliverable**　首版取舍清单 · release scope

[纵向切片 · Vertical slice](#o16-4) · [范围裁剪 · Scope reduction](#o16-11) · [最小可行产品 · Minimum viable product · MVP](#o16-21) · [验收标准 · Acceptance criteria](#05-09) · [路线图 · Roadmap](#05-12)

<a id="o16-4"></a>

### 纵向切片 · Vertical slice

[62.03　首版范围 · First release scope](project-62.md#s03)　·　`o16.4`

打通一项从输入到输出的完整小功能。<br>
Implement one thin end-to-end feature.

![纵向切片 · Vertical slice](../06-编程与数据/16-小工具开发/figures/16-04.png)

图例练习 · Illustration exercise<br>
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。 写最小功能清单。从粘贴到两组展示走通，撤掉随机和导出。<br>
Offline group maker. Names by line, alternating into two groups. Allow duplicates. Offline, no persistence. Scope a working slice. Cover paste through display. Exclude randomization and export.

**初阶 · Beginner**　做一本离线观鸟手账。在“首版范围”这一步，用一个小例子说明纵向切片。指出我能在成品中找到的线索。

Build an offline birding log. Show vertical slice in a small example for first release scope. Name a clue I can find in the result.

**中阶 · Intermediate**　把“打通一项从输入到输出的完整小功能”用在[我的首版取舍清单]里。给出运用纵向切片之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my release scope] — Implement one thin end-to-end feature. Show before and after versions for vertical slice. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的首版取舍清单]。按“打通一项从输入到输出的完整小功能”判断纵向切片是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my release scope] for vertical slice. Apply this definition — Implement one thin end-to-end feature. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 固定顺序才能复核结果。可重复的输入让回归检查有基准。

In the illustrated case — Deterministic order makes output auditable. Repeatable inputs provide a regression baseline.

[↑ 62.03](#62-03) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-11"></a>

### 范围裁剪 · Scope reduction

[62.03　首版范围 · First release scope](project-62.md#s03)　·　`o16.11`

删掉不影响目标的功能。<br>
Remove features unnecessary for the goal.

![范围裁剪 · Scope reduction](../06-编程与数据/16-小工具开发/figures/16-11.png)

图例练习 · Illustration exercise<br>
原任务 做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号， 同名者都保留，显示总人数。不要联网。 参考片段 输入小禾、空行、小禾，最终必须有两行，编号 1 和 2。 按以下新条件处理 若只要人数，哪些操作可以删去？ 保留输入清理和重名规则，列出可删界面与回归测试。<br>
Original task — Build an offline single-file web page. Paste one name per line. Trim outer whitespace, ignore blank lines, number in order, retain identical names and show a total. No network calls. Reference — Alex, a blank line and Alex yield two numbered entries. Apply this change — What if only the count matters? Retain cleanup and duplicate rules. Identify removable controls and regression tests.

**初阶 · Beginner**　做一本离线观鸟手账。在“首版范围”这一步，用一个小例子说明范围裁剪。指出我能在成品中找到的线索。

Build an offline birding log. Show scope reduction in a small example for first release scope. Name a clue I can find in the result.

**中阶 · Intermediate**　把“删掉不影响目标的功能”用在[我的首版取舍清单]里。给出运用范围裁剪之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my release scope] — Remove features unnecessary for the goal. Show before and after versions for scope reduction. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的首版取舍清单]。按“删掉不影响目标的功能”判断范围裁剪是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my release scope] for scope reduction. Apply this definition — Remove features unnecessary for the goal. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 人数统计仍依赖逐行清理与保留重名。去掉无关操作能缩小测试范围，核心计数规则仍要覆盖。

In the illustrated case — Counts still depend on blank lines and duplicate names. Dropping unrelated features narrows testing while preserving core checks.

[↑ 62.03](#62-03) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-21"></a>

### 最小可行产品 · Minimum viable product · MVP

[62.03　首版范围 · First release scope](project-62.md#s03)　·　`o16.21`

足以验证关键使用假设的最小可用版本。<br>
Smallest usable version that tests an important assumption.

![最小可行产品 · Minimum viable product · MVP](../06-编程与数据/16-小工具开发/figures/16-21.png)

图例练习 · Illustration exercise<br>
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。 限定第一版范围。只做输入、分组和结果区，说明为何不用账号。<br>
Build an offline web grouper. Take one name per line, skip blanks and alternate between two groups. Keep duplicates. Scope the first version. Limit it to input, grouping and results and explain skipping accounts.

**初阶 · Beginner**　做一本离线观鸟手账。在“首版范围”这一步，用一个小例子说明最小可行产品。指出我能在成品中找到的线索。

Build an offline birding log. Show minimum viable product · MVP in a small example for first release scope. Name a clue I can find in the result.

**中阶 · Intermediate**　把“足以验证关键使用假设的最小可用版本”用在[我的首版取舍清单]里。给出运用最小可行产品之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my release scope] — Smallest usable version that tests an important assumption. Show before and after versions for minimum viable product · MVP. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的首版取舍清单]。按“足以验证关键使用假设的最小可用版本”判断最小可行产品是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my release scope] for minimum viable product · MVP. Apply this definition — Smallest usable version that tests an important assumption. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 先验证核心流程可避免为未知需求增加负担。

In the illustrated case — Testing the core flow first avoids speculative features.

[↑ 62.03](#62-03) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-09"></a>

### 验收标准 · Acceptance criteria

[62.03　首版范围 · First release scope](project-62.md#s03)　·　`05.09`

功能完成与否的可测试判定条件。<br>
Testable pass-fail conditions for a feature.

![验收标准 · Acceptance criteria](figures/05-09.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“首版范围”这一步，用一个小例子说明验收标准。指出我能在成品中找到的线索。

Build an offline birding log. Show acceptance criteria in a small example for first release scope. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出首版取舍清单，标出验收标准的依据。原练习是“用导出订单举例，写明字段、权限、空数据时的行为与验收步骤”。写出迁移到首版范围时必须改动的一个假设。

Use [my inputs] to produce this evidence — release scope. Mark an example of acceptance criteria. Compare with the reference exercise “Use an order export to specify fields, permissions, behavior with no data and acceptance steps”. Which assumption changes for first release scope?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的首版取舍清单]。按“功能完成与否的可测试判定条件”判断验收标准是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my release scope] for acceptance criteria. Apply this definition — Testable pass-fail conditions for a feature. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　模糊描述会让开发与测试各说各话。列出字段、权限、空数据和失败时的反馈。边界条件能把一句需求变成可验收行为。

Vague wording causes dev and QA to disagree. Define fields, permissions, empty data and failure states to make a request testable.

[↑ 62.03](#62-03) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-12"></a>

### 路线图 · Roadmap

[62.03　首版范围 · First release scope](project-62.md#s03)　·　`05.12`

未来几个季度的功能方向与时间框架。<br>
Feature direction and time frame for coming quarters.

![路线图 · Roadmap](figures/05-12.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“首版范围”这一步，用一个小例子说明路线图。指出我能在成品中找到的线索。

Build an offline birding log. Show roadmap in a small example for first release scope. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出首版取舍清单，标出路线图的依据。原练习是“把已承诺的需求按季度画成泳道图”。写出迁移到首版范围时必须改动的一个假设。

Use [my inputs] to produce this evidence — release scope. Mark an example of roadmap. Compare with the reference exercise “Draw committed features as swim lanes by quarter”. Which assumption changes for first release scope?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的首版取舍清单]。按“未来几个季度的功能方向与时间框架”判断路线图是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my release scope] for roadmap. Apply this definition — Feature direction and time frame for coming quarters. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有路线图团队会陷入救火式开发。

Without a roadmap teams fall into firefighting mode.

[↑ 62.03](#62-03) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="62-04"></a>

## 62.04　页面流程 · Screen flow

**本节交付 · Deliverable**　三屏线框图 · three screens

[信息架构 · Information architecture](#x37-1a) · [用户旅程图 · User journey map](#x37-2a) · [关键用户路径 · Critical user journey](#37-03) · [线框图 · Wireframe](#x37-3b)

<a id="x37-1a"></a>

### 信息架构 · Information architecture

[62.04　页面流程 · Screen flow](project-62.md#s04)　·　`x37-1a`

组织内容的层级与逻辑关系。<br>
Structural hierarchy and logic of content organization.

![信息架构 · Information architecture](figures/x37-1a.png)

**初阶 · Beginner**　做一本离线观鸟手账。以页面流程为例，用两句话对比“信息架构 / 视觉层级”。哪一处体现信息架构？

Build an offline birding log. Contrast “Information architecture / Visual hierarchy” in screen flow in two sentences. Point to information architecture.

**中阶 · Intermediate**　为页面流程做一份三屏线框图。把[我的材料]按“信息架构 / 视觉层级”分列，标出需要同时考虑两者的地方。

Produce this evidence for screen flow — three screens. Sort [my material] under “Information architecture / Visual hierarchy”. Flag a decision that needs both.

**高阶 · Advanced**　作为移动开发工程师复核[我的三屏线框图]。如果把“信息架构 / 视觉层级”混用，哪项判断会变？用一个边界例、一项可观察证据解释信息架构的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my three screens]. Which decision changes if “Information architecture / Visual hierarchy” are confused? Give a borderline case, an observable test for information architecture and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　信息架构 / 视觉层级。页面在哪里与进入页面后先看到什么是两个问题。

Information architecture / Visual hierarchy. Where a page lives differs from what draws attention on it.

[↑ 62.04](#62-04) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-2a"></a>

### 用户旅程图 · User journey map

[62.04　页面流程 · Screen flow](project-62.md#s04)　·　`x37-2a`

记录用户全流程的体验与情绪。<br>
Mapping the full experience and emotions across stages.

![用户旅程图 · User journey map](figures/x37-2a.png)

**初阶 · Beginner**　做一本离线观鸟手账。以页面流程为例，用两句话对比“用户旅程图 / 服务蓝图”。哪一处体现用户旅程图？

Build an offline birding log. Contrast “User journey map / Service blueprint” in screen flow in two sentences. Point to user journey map.

**中阶 · Intermediate**　为页面流程做一份三屏线框图。把[我的材料]按“用户旅程图 / 服务蓝图”分列，标出需要同时考虑两者的地方。

Produce this evidence for screen flow — three screens. Sort [my material] under “User journey map / Service blueprint”. Flag a decision that needs both.

**高阶 · Advanced**　作为移动开发工程师复核[我的三屏线框图]。如果把“用户旅程图 / 服务蓝图”混用，哪项判断会变？用一个边界例、一项可观察证据解释用户旅程图的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my three screens]. Which decision changes if “User journey map / Service blueprint” are confused? Give a borderline case, an observable test for user journey map and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　用户旅程图 / 服务蓝图。加入后台步骤才能定位等待发生在哪个交接处。

User journey map / Service blueprint. Backstage steps reveal which handoff creates a delay.

[↑ 62.04](#62-04) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-03"></a>

### 关键用户路径 · Critical user journey

[62.04　页面流程 · Screen flow](project-62.md#s04)　·　`37.03`

用户最常且必须成功完成的任务路线。<br>
The most frequent task route that must succeed.

![关键用户路径 · Critical user journey](figures/37-03.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“页面流程”这一步，用一个小例子说明关键用户路径。指出我能在成品中找到的线索。

Build an offline birding log. Show critical user journey in a small example for screen flow. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出三屏线框图，标出关键用户路径的依据。原练习是“画出注册到首次下单的每一步”。写出迁移到页面流程时必须改动的一个假设。

Use [my inputs] to produce this evidence — three screens. Mark an example of critical user journey. Compare with the reference exercise “Draw every step from sign-up to first purchase”. Which assumption changes for screen flow?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的三屏线框图]。按“用户最常且必须成功完成的任务路线”判断关键用户路径是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my three screens] for critical user journey. Apply this definition — The most frequent task route that must succeed. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　优化冷门页面却忽略支付失败会损失收入。

Polishing rare pages while ignoring checkout failures loses revenue.

[↑ 62.04](#62-04) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-3b"></a>

### 线框图 · Wireframe

[62.04　页面流程 · Screen flow](project-62.md#s04)　·　`x37-3b`

低保真布局结构草图。<br>
Low-fidelity layout structure sketch.

![线框图 · Wireframe](figures/x37-3b.png)

**初阶 · Beginner**　做一本离线观鸟手账。以页面流程为例，用两句话对比“线框图 / 关键任务流”。哪一处体现线框图？

Build an offline birding log. Contrast “Wireframe / Critical task flow” in screen flow in two sentences. Point to wireframe.

**中阶 · Intermediate**　为页面流程做一份三屏线框图。把[我的材料]按“线框图 / 关键任务流”分列，标出需要同时考虑两者的地方。

Produce this evidence for screen flow — three screens. Sort [my material] under “Wireframe / Critical task flow”. Flag a decision that needs both.

**高阶 · Advanced**　作为移动开发工程师复核[我的三屏线框图]。如果把“线框图 / 关键任务流”混用，哪项判断会变？用一个边界例、一项可观察证据解释线框图的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my three screens]. Which decision changes if “Wireframe / Critical task flow” are confused? Give a borderline case, an observable test for wireframe and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　线框图 / 关键任务流。流程描述转移条件，单屏框架描述控件安排。

Wireframe / Critical task flow. Flow describes transitions while a wireframe places controls.

[↑ 62.04](#62-04) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="62-05"></a>

## 62.05　移动导航 · Navigation

**本节交付 · Deliverable**　通知直达和返回路径 · entry and back path

[深层链接 · Deep link](#t62-03) · [底部标签栏 · Bottom tab bar](#37-05) · [新手引导 · Onboarding tour](#x37-8b) · [可发现性 · Discoverability](#o16-36)

<a id="t62-03"></a>

### 深层链接 · Deep link

[62.05　移动导航 · Navigation](project-62.md#s05)　·　`T62.03`

让外部入口直达应用内特定内容。<br>
Open specific app content directly.

![深层链接 · Deep link](figures/px-62-03.png)

链接 → 记录 → 详情 · Link → ID 7 → Detail

**初阶 · Beginner**　做一本离线观鸟手账。用“链接 → 记录 → 详情”演示深层链接，让我指出在哪一步可以看出效果。

Build an offline birding log. Show deep link with “Link → ID 7 → Detail”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对移动导航，把“链接 → 记录 → 详情”换成[我的材料]里的例子。保留深层链接的关键关系，做出通知直达和返回路径并标一处可能失败的地方。

For navigation, adapt “Link → ID 7 → Detail” to [my material]. Show how deep link works in the new case. Produce this evidence — entry and back path. Mark one possible failure.

**高阶 · Advanced**　作为移动开发工程师，审查[我的通知直达和返回路径]中的深层链接。已知“冷启动时没有上一个列表可依赖”。删除目标记录后再点旧链接，给出回列表方案。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mobile developer, review deep link in [my entry and back path]. Use this criterion — Cold starts lack previous navigation state. Reopen a link to a deleted entry and restore list access. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　冷启动时没有上一个列表可依赖。

Cold starts lack previous navigation state.

[↑ 62.05](#62-05) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-05"></a>

### 底部标签栏 · Bottom tab bar

[62.05　移动导航 · Navigation](project-62.md#s05)　·　`37.05`

移动端常驻的主要入口导航。<br>
Permanent primary navigation at the bottom of mobile screens.

![底部标签栏 · Bottom tab bar](figures/37-05.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“移动导航”这一步，用一个小例子说明底部标签栏。指出我能在成品中找到的线索。

Build an offline birding log. Show bottom tab bar in a small example for navigation. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出通知直达和返回路径，标出底部标签栏的依据。原练习是“只保留高频的主目的地，把低频设置移到次级页面”。写出迁移到移动导航时必须改动的一个假设。

Use [my inputs] to produce this evidence — entry and back path. Mark an example of bottom tab bar. Compare with the reference exercise “Reserve tabs for frequent destinations and move infrequent settings to a secondary screen”. Which assumption changes for navigation?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的通知直达和返回路径]。按“移动端常驻的主要入口导航”判断底部标签栏是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my entry and back path] for bottom tab bar. Apply this definition — Permanent primary navigation at the bottom of mobile screens. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　把深层设置放主导航会挤占核心任务。

Putting deep settings in main nav crowds core tasks.

[↑ 62.05](#62-05) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-8b"></a>

### 新手引导 · Onboarding tour

[62.05　移动导航 · Navigation](project-62.md#s05)　·　`x37-8b`

分步教学帮助用户熟悉功能。<br>
Step-by-step tutorial helping users learn features.

![新手引导 · Onboarding tour](figures/x37-8b.png)

**初阶 · Beginner**　做一本离线观鸟手账。以移动导航为例，用两句话对比“新手引导 / 微文案”。哪一处体现新手引导？

Build an offline birding log. Contrast “Onboarding tour / Microcopy” in navigation in two sentences. Point to onboarding tour.

**中阶 · Intermediate**　为移动导航做一份通知直达和返回路径。把[我的材料]按“新手引导 / 微文案”分列，标出需要同时考虑两者的地方。

Produce this evidence for navigation — entry and back path. Sort [my material] under “Onboarding tour / Microcopy”. Flag a decision that needs both.

**高阶 · Advanced**　作为移动开发工程师复核[我的通知直达和返回路径]。如果把“新手引导 / 微文案”混用，哪项判断会变？用一个边界例、一项可观察证据解释新手引导的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my entry and back path]. Which decision changes if “Onboarding tour / Microcopy” are confused? Give a borderline case, an observable test for onboarding tour and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　新手引导 / 微文案。局部文字解释眼前动作，完整引导还要安排顺序。

Onboarding tour / Microcopy. Local copy explains one action while onboarding sequences several.

[↑ 62.05](#62-05) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-36"></a>

### 可发现性 · Discoverability

[62.05　移动导航 · Navigation](project-62.md#s05)　·　`o16.36`

功能能否被找到。<br>
Ease of finding a control.

![可发现性 · Discoverability](../06-编程与数据/16-小工具开发/figures/16-36.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「可发现性」， 让筛选入口可见。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Discoverability”. Expose filters. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“移动导航”这一步，用一个小例子说明可发现性。指出我能在成品中找到的线索。

Build an offline birding log. Show discoverability in a small example for navigation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“功能能否被找到”用在[我的通知直达和返回路径]里。给出运用可发现性之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my entry and back path] — Ease of finding a control. Show before and after versions for discoverability. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的通知直达和返回路径]。按“功能能否被找到”判断可发现性是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my entry and back path] for discoverability. Apply this definition — Ease of finding a control. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 隐藏功能易被忽略。

In the illustrated case — Hidden tools go unnoticed.

[↑ 62.05](#62-05) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="62-06"></a>

## 62.06　屏幕与触控 · Screen and touch

**本节交付 · Deliverable**　触控边界图 · tap boundaries

[安全区域 · Safe area](#t62-04) · [断点策略 · Breakpoint strategy](#37-09) · [对比度阈值 · Contrast threshold](#37-11) · [焦点顺序 · Focus order](#56-05) · [触控目标 · Touch target](#56-10)

<a id="t62-04"></a>

### 安全区域 · Safe area

[62.06　屏幕与触控 · Screen and touch](project-62.md#s06)　·　`T62.04`

避开遮挡与系统控件的可用区域。<br>
Usable area clear of system obstructions.

![安全区域 · Safe area](figures/px-62-04.png)

全屏 → 扣除边缘 → 内容 · Screen → Insets → Content

**初阶 · Beginner**　做一本离线观鸟手账。用“全屏 → 扣除边缘 → 内容”演示安全区域，让我指出在哪一步可以看出效果。

Build an offline birding log. Show safe area with “Screen → Insets → Content”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对屏幕与触控，把“全屏 → 扣除边缘 → 内容”换成[我的材料]里的例子。保留安全区域的关键关系，做出触控边界图并标一处可能失败的地方。

For screen and touch, adapt “Screen → Insets → Content” to [my material]. Show how safe area works in the new case. Produce this evidence — tap boundaries. Mark one possible failure.

**高阶 · Advanced**　作为移动开发工程师，审查[我的触控边界图]中的安全区域。已知“横屏与竖屏的边缘不同”。旋转屏幕并放大字号，检查保存键和系统手势区域。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mobile developer, review safe area in [my tap boundaries]. Use this criterion — Insets vary with orientation. Rotate with enlarged type and inspect Save against gesture areas. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　横屏与竖屏的边缘不同。

Insets vary with orientation.

[↑ 62.06](#62-06) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-09"></a>

### 断点策略 · Breakpoint strategy

[62.06　屏幕与触控 · Screen and touch](project-62.md#s06)　·　`37.09`

依据内容重排而非设备宽度调整布局。<br>
Rearrange content based on its needs rather than device width.

![断点策略 · Breakpoint strategy](figures/37-09.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“屏幕与触控”这一步，用一个小例子说明断点策略。指出我能在成品中找到的线索。

Build an offline birding log. Show breakpoint strategy in a small example for screen and touch. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出触控边界图，标出断点策略的依据。原练习是“测量各模块最小可读宽度再设断点”。写出迁移到屏幕与触控时必须改动的一个假设。

Use [my inputs] to produce this evidence — tap boundaries. Mark an example of breakpoint strategy. Compare with the reference exercise “Measure minimum readable width of each module before setting breakpoints”. Which assumption changes for screen and touch?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的触控边界图]。按“依据内容重排而非设备宽度调整布局”判断断点策略是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my tap boundaries] for breakpoint strategy. Apply this definition — Rearrange content based on its needs rather than device width. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　照搬手机平板桌面三档会浪费空间。

Copying phone tablet desktop tiers wastes space.

[↑ 62.06](#62-06) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-11"></a>

### 对比度阈值 · Contrast threshold

[62.06　屏幕与触控 · Screen and touch](project-62.md#s06)　·　`37.11`

文字与背景亮度差达到可辨识下限。<br>
Text and background brightness difference meets the legibility floor.

![对比度阈值 · Contrast threshold](figures/37-11.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“屏幕与触控”这一步，用一个小例子说明对比度阈值。指出我能在成品中找到的线索。

Build an offline birding log. Show contrast threshold in a small example for screen and touch. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出触控边界图，标出对比度阈值的依据。原练习是“用取色器核对正文对比度是否达标”。写出迁移到屏幕与触控时必须改动的一个假设。

Use [my inputs] to produce this evidence — tap boundaries. Mark an example of contrast threshold. Compare with the reference exercise “Use a color picker to verify body text contrast passes”. Which assumption changes for screen and touch?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的触控边界图]。按“文字与背景亮度差达到可辨识下限”判断对比度阈值是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my tap boundaries] for contrast threshold. Apply this definition — Text and background brightness difference meets the legibility floor. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　浅色灰字在白底上小字号难读。

Light gray text on white is hard to read at small sizes.

[↑ 62.06](#62-06) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-05"></a>

### 焦点顺序 · Focus order

[62.06　屏幕与触控 · Screen and touch](project-62.md#s06)　·　`56.05`

键盘 Tab 键的访问次序。<br>
The sequence reached by pressing Tab.

![焦点顺序 · Focus order](figures/56-05.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“屏幕与触控”这一步，用一个小例子说明焦点顺序。指出我能在成品中找到的线索。

Build an offline birding log. Show focus order in a small example for screen and touch. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出触控边界图，标出焦点顺序的依据。原练习是“调整按钮 DOM 顺序使 Tab 合理”。写出迁移到屏幕与触控时必须改动的一个假设。

Use [my inputs] to produce this evidence — tap boundaries. Mark an example of focus order. Compare with the reference exercise “Reorder buttons so Tab follows the layout”. Which assumption changes for screen and touch?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的触控边界图]。按“键盘 Tab 键的访问次序”判断焦点顺序是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my tap boundaries] for focus order. Apply this definition — The sequence reached by pressing Tab. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　跳错焦点会让表单难以完成。

Wrong focus jumps make forms hard to finish.

[↑ 62.06](#62-06) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-10"></a>

### 触控目标 · Touch target

[62.06　屏幕与触控 · Screen and touch](project-62.md#s06)　·　`56.10`

屏幕上响应触摸的区域。<br>
An area on screen that responds to touch.

![触控目标 · Touch target](figures/56-10.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“屏幕与触控”这一步，用一个小例子说明触控目标。指出我能在成品中找到的线索。

Build an offline birding log. Show touch target in a small example for screen and touch. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出触控边界图，标出触控目标的依据。原练习是“画出图标与可点击边界，检查相邻区域是否重叠”。写出迁移到屏幕与触控时必须改动的一个假设。

Use [my inputs] to produce this evidence — tap boundaries. Mark an example of touch target. Compare with the reference exercise “Outline icons and their hit areas and check neighboring targets for overlap”. Which assumption changes for screen and touch?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的触控边界图]。按“屏幕上响应触摸的区域”判断触控目标是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my tap boundaries] for touch target. Apply this definition — An area on screen that responds to touch. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　目标太小会误触相邻项。

Targets that are too small cause accidental taps.

[↑ 62.06](#62-06) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="62-07"></a>

## 62.07　组件和设计系统 · Components

**本节交付 · Deliverable**　保存按钮状态表 · save states

[组件变体 · Component variant](#37-10) · [过渡时长 · Transition duration](#37-12) · [设计令牌 · Design token](#t61-21) · [缓动曲线 · Easing curve](#16-10)

<a id="37-10"></a>

### 组件变体 · Component variant

[62.07　组件和设计系统 · Components](project-62.md#s07)　·　`37.10`

同一控件在不同状态下的外观集合。<br>
All visual states of the same control.

![组件变体 · Component variant](figures/37-10.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“组件和设计系统”这一步，用一个小例子说明组件变体。指出我能在成品中找到的线索。

Build an offline birding log. Show component variant in a small example for components. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出保存按钮状态表，标出组件变体的依据。原练习是“为按钮定义默认悬停禁用加载四态”。写出迁移到组件和设计系统时必须改动的一个假设。

Use [my inputs] to produce this evidence — save states. Mark an example of component variant. Compare with the reference exercise “Define default hover disabled loading states for the button”. Which assumption changes for components?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的保存按钮状态表]。按“同一控件在不同状态下的外观集合”判断组件变体是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my save states] for component variant. Apply this definition — All visual states of the same control. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只画正常态会让开发自行猜测异常样式。

Drawing only normal state forces developers to guess error styles.

[↑ 62.07](#62-07) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-12"></a>

### 过渡时长 · Transition duration

[62.07　组件和设计系统 · Components](project-62.md#s07)　·　`37.12`

界面元素状态切换所用的毫秒数。<br>
Milliseconds used when an element changes state.

![过渡时长 · Transition duration](figures/37-12.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“组件和设计系统”这一步，用一个小例子说明过渡时长。指出我能在成品中找到的线索。

Build an offline birding log. Show transition duration in a small example for components. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出保存按钮状态表，标出过渡时长的依据。原练习是“比较两种展开时长，记录能否连续操作和辨认内容来源”。写出迁移到组件和设计系统时必须改动的一个假设。

Use [my inputs] to produce this evidence — save states. Mark an example of transition duration. Compare with the reference exercise “Compare two expansion durations for ease of repeated use and clarity of spatial origin”. Which assumption changes for components?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的保存按钮状态表]。按“界面元素状态切换所用的毫秒数”判断过渡时长是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my save states] for transition duration. Apply this definition — Milliseconds used when an element changes state. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　过长会拖慢操作，过短可能让人看不出新内容从哪儿来。

Long transitions delay actions, while very fast changes can hide where new content came from.

[↑ 62.07](#62-07) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-21"></a>

### 设计令牌 · Design token

[62.07　组件和设计系统 · Components](project-62.md#s07)　·　`T61.21`

把可复用的视觉决策命名。<br>
Name a reusable design decision.

![设计令牌 · Design token](figures/px-61-21.png)

强调色 → 主按钮 → 焦点环 · Accent → Button → Focus ring

**初阶 · Beginner**　做一本离线观鸟手账。用“强调色 → 主按钮 → 焦点环”演示设计令牌，让我指出在哪一步可以看出效果。

Build an offline birding log. Show design token with “Accent → Button → Focus ring”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对组件和设计系统，把“强调色 → 主按钮 → 焦点环”换成[我的材料]里的例子。保留设计令牌的关键关系，做出保存按钮状态表并标一处可能失败的地方。

For components, adapt “Accent → Button → Focus ring” to [my material]. Show how design token works in the new case. Produce this evidence — save states. Mark one possible failure.

**高阶 · Advanced**　作为移动开发工程师，审查[我的保存按钮状态表]中的设计令牌。已知“共享值变更时要检查所有使用场景”。替换全局强调色，列出按钮和焦点环是否应共用同一角色。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mobile developer, review design token in [my save states]. Use this criterion — Check every use when a shared value changes. Change the accent and decide if buttons and focus rings need different tokens. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　共享值变更时要检查所有使用场景。

Check every use when a shared value changes.

[↑ 62.07](#62-07) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="16-10"></a>

### 缓动曲线 · Easing curve

[62.07　组件和设计系统 · Components](project-62.md#s07)　·　`16.10`

控制速度随时间变化的轨迹。<br>
The speed profile over time.

![缓动曲线 · Easing curve](figures/16-10.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“组件和设计系统”这一步，用一个小例子说明缓动曲线。指出我能在成品中找到的线索。

Build an offline birding log. Show easing curve in a small example for components. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出保存按钮状态表，标出缓动曲线的依据。原练习是“把线性位移改成先慢后快的曲线”。写出迁移到组件和设计系统时必须改动的一个假设。

Use [my inputs] to produce this evidence — save states. Mark an example of easing curve. Compare with the reference exercise “Change linear motion to slow-then-fast easing”. Which assumption changes for components?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的保存按钮状态表]。按“控制速度随时间变化的轨迹”判断缓动曲线是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my save states] for easing curve. Apply this definition — The speed profile over time. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　匀速运动看起来机械僵硬。

Constant speed looks robotic.

[↑ 62.07](#62-07) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="62-08"></a>

## 62.08　开发环境与依赖 · Build environment

**本节交付 · Deliverable**　可复现构建记录 · build record

[运行时依赖 · Runtime dependency](#06-06) · [依赖锁定 · Dependency lock](#40-11) · [运行环境 · Runtime environment](#o17-1) · [模块未找到 · ModuleNotFoundError](#o17-51)

<a id="06-06"></a>

### 运行时依赖 · Runtime dependency

[62.08　开发环境与依赖 · Build environment](project-62.md#s08)　·　`06.06`

程序启动或工作时需要的外部组件。<br>
An external component required while an application runs.

![运行时依赖 · Runtime dependency](figures/06-06.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“开发环境与依赖”这一步，用一个小例子说明运行时依赖。指出我能在成品中找到的线索。

Build an offline birding log. Show runtime dependency in a small example for build environment. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出可复现构建记录，标出运行时依赖的依据。原练习是“列出每个目标系统所需的运行库和资源，设计干净环境启动测试”。写出迁移到开发环境与依赖时必须改动的一个假设。

Use [my inputs] to produce this evidence — build record. Mark an example of runtime dependency. Compare with the reference exercise “List runtimes and assets per platform and design a clean-environment launch test”. Which assumption changes for build environment?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的可复现构建记录]。按“程序启动或工作时需要的外部组件”判断运行时依赖是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my build record] for runtime dependency. Apply this definition — An external component required while an application runs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　开发机上已有的组件可能让漏打包的问题暂时不出现。

Preinstalled components can hide packaging omissions.

[↑ 62.08](#62-08) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-11"></a>

### 依赖锁定 · Dependency lock

[62.08　开发环境与依赖 · Build environment](project-62.md#s08)　·　`40.11`

固定第三方组件版本的记录文件。<br>
A record file pinning third-party component versions.

![依赖锁定 · Dependency lock](figures/40-11.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“开发环境与依赖”这一步，用一个小例子说明依赖锁定。指出我能在成品中找到的线索。

Build an offline birding log. Show dependency lock in a small example for build environment. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出可复现构建记录，标出依赖锁定的依据。原练习是“对比示例锁文件的版本变化，列出需要重测的项目”。写出迁移到开发环境与依赖时必须改动的一个假设。

Use [my inputs] to produce this evidence — build record. Mark an example of dependency lock. Compare with the reference exercise “Compare version changes in sample lockfiles and list items to retest”. Which assumption changes for build environment?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的可复现构建记录]。按“固定第三方组件版本的记录文件”判断依赖锁定是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my build record] for dependency lock. Apply this definition — A record file pinning third-party component versions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　未锁版本会在某天突然引入不兼容变更。

Unlocked versions can suddenly introduce breaking changes.

[↑ 62.08](#62-08) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-1"></a>

### 运行环境 · Runtime environment

[62.08　开发环境与依赖 · Build environment](project-62.md#s08)　·　`o17.1`

程序实际使用的解释器、依赖和启动设置。<br>
Interpreter, dependencies and settings actually in use.

![运行环境 · Runtime environment](../06-编程与数据/17-报错排查/figures/17-01.png)

图例练习 · Illustration exercise<br>
本地记账脚本排查。练习脚本读取虚构账单，只用副本，不改原文件。 处理启动时找不到模块。先对照启动方式和解释器位置，不直接重装。<br>
Local expense script diagnosis. Practice script reading fictional expenses from copies. Leave originals alone. Investigate missing module at startup. Compare launch method and interpreter before reinstalling.

**初阶 · Beginner**　做一本离线观鸟手账。在“开发环境与依赖”这一步，用一个小例子说明运行环境。指出我能在成品中找到的线索。

Build an offline birding log. Show runtime environment in a small example for build environment. Name a clue I can find in the result.

**中阶 · Intermediate**　把“程序实际使用的解释器、依赖和启动设置”用在[我的可复现构建记录]里。给出运用运行环境之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my build record] — Interpreter, dependencies and settings actually in use. Show before and after versions for runtime environment. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的可复现构建记录]。按“程序实际使用的解释器、依赖和启动设置”判断运行环境是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my build record] for runtime environment. Apply this definition — Interpreter, dependencies and settings actually in use. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 编辑器和终端可能使用不同环境。可证伪的检查能减少盲改。

In the illustrated case — Editor and terminal may use different environments. Falsifiable checks prevent blind edits.

[↑ 62.08](#62-08) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-51"></a>

### 模块未找到 · ModuleNotFoundError

[62.08　开发环境与依赖 · Build environment](project-62.md#s08)　·　`o17.51`

无法定位指定模块。<br>
Module cannot be located.

![模块未找到 · ModuleNotFoundError](../06-编程与数据/17-报错排查/figures/17-51.png)

图例练习 · Illustration exercise<br>
在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。演示 ModuleNotFoundError（模块未找到）。 比较解释器与安装环境，标出触发位置和当时的状态。<br>
Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Illustrate ModuleNotFoundError. Compare interpreter and installation. Point out the line that triggers it.

**初阶 · Beginner**　做一本离线观鸟手账。在“开发环境与依赖”这一步，用一个小例子说明模块未找到。指出我能在成品中找到的线索。

Build an offline birding log. Show moduleNotFoundError in a small example for build environment. Name a clue I can find in the result.

**中阶 · Intermediate**　把“无法定位指定模块”用在[我的可复现构建记录]里。给出运用模块未找到之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my build record] — Module cannot be located. Show before and after versions for moduleNotFoundError. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的可复现构建记录]。按“无法定位指定模块”判断模块未找到是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my build record] for moduleNotFoundError. Apply this definition — Module cannot be located. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 环境可能不一致。

In the illustrated case — Environments may differ.

[↑ 62.08](#62-08) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="62-09"></a>

## 62.09　应用生命周期 · App lifecycle

**本节交付 · Deliverable**　中断与恢复时间线 · interruption trace

[生命周期钩子 · Lifecycle hook](#06-05) · [内存状态 · In-memory state](#o16-25) · [状态机 · State machine](#o16-64) · [生命周期 · Lifecycle](#o17-18) · [资源释放 · Resource cleanup](#o17-32)

<a id="06-05"></a>

### 生命周期钩子 · Lifecycle hook

[62.09　应用生命周期 · App lifecycle](project-62.md#s09)　·　`06.05`

组件创建更新销毁时的回调时机。<br>
Callback timing during component creation update and teardown.

![生命周期钩子 · Lifecycle hook](figures/06-05.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“应用生命周期”这一步，用一个小例子说明生命周期钩子。指出我能在成品中找到的线索。

Build an offline birding log. Show lifecycle hook in a small example for app lifecycle. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出中断与恢复时间线，标出生命周期钩子的依据。原练习是“标出移动应用进入后台和恢复时保存与重读草稿的位置”。写出迁移到应用生命周期时必须改动的一个假设。

Use [my inputs] to produce this evidence — interruption trace. Mark an example of lifecycle hook. Compare with the reference exercise “Mark where the app saves and restores a draft across background and resume events”. Which assumption changes for app lifecycle?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的中断与恢复时间线]。按“组件创建更新销毁时的回调时机”判断生命周期钩子是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my interruption trace] for lifecycle hook. Apply this definition — Callback timing during component creation update and teardown. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　过早读取未布局元素会得到零宽高。

Reading unmounted elements returns zero dimensions.

[↑ 62.09](#62-09) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-25"></a>

### 内存状态 · In-memory state

[62.09　应用生命周期 · App lifecycle](project-62.md#s09)　·　`o16.25`

只在当前运行环境中保留的数据。<br>
Data retained in the current running instance.

![内存状态 · In-memory state](../06-编程与数据/16-小工具开发/figures/16-25.png)

图例练习 · Illustration exercise<br>
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。 说明名单保存在哪。仅在当前页面变量中维护结果，不写持久存储。<br>
Build an offline web grouper. Take one name per line, skip blanks and alternate between two groups. Keep duplicates. Explain where names live. Keep results in page variables without persistent storage.

**初阶 · Beginner**　做一本离线观鸟手账。在“应用生命周期”这一步，用一个小例子说明内存状态。指出我能在成品中找到的线索。

Build an offline birding log. Show in-memory state in a small example for app lifecycle. Name a clue I can find in the result.

**中阶 · Intermediate**　把“只在当前运行环境中保留的数据”用在[我的中断与恢复时间线]里。给出运用内存状态之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my interruption trace] — Data retained in the current running instance. Show before and after versions for in-memory state. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的中断与恢复时间线]。按“只在当前运行环境中保留的数据”判断内存状态是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my interruption trace] for in-memory state. Apply this definition — Data retained in the current running instance. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 短期任务无需跨会话保留名单。

In the illustrated case — A short task needs no cross-session roster.

[↑ 62.09](#62-09) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-64"></a>

### 状态机 · State machine

[62.09　应用生命周期 · App lifecycle](project-62.md#s09)　·　`o16.64`

允许的状态及转换。<br>
Allowed states and transitions.

![状态机 · State machine](../06-编程与数据/16-小工具开发/figures/16-64.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「状态机」，列空闲读取成功失败。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “State machine”. List idle loading success failure. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“应用生命周期”这一步，用一个小例子说明状态机。指出我能在成品中找到的线索。

Build an offline birding log. Show state machine in a small example for app lifecycle. Name a clue I can find in the result.

**中阶 · Intermediate**　把“允许的状态及转换”用在[我的中断与恢复时间线]里。给出运用状态机之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my interruption trace] — Allowed states and transitions. Show before and after versions for state machine. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的中断与恢复时间线]。按“允许的状态及转换”判断状态机是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my interruption trace] for state machine. Apply this definition — Allowed states and transitions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 防止状态冲突。

In the illustrated case — Prevents contradictions.

[↑ 62.09](#62-09) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-18"></a>

### 生命周期 · Lifecycle

[62.09　应用生命周期 · App lifecycle](project-62.md#s09)　·　`o17.18`

组件从创建、打开到关闭或销毁的过程。<br>
Stages from creation and opening to closure or disposal.

![生命周期 · Lifecycle](../06-编程与数据/17-报错排查/figures/17-18.png)

图例练习 · Illustration exercise<br>
计数器重复加一。本地练习页，首次点击加一，第二次打开面板后每点加二。 写最短重现步骤。对照只点击与先重开再点击。<br>
Double increment. Local demo. One click adds one until panel reopens, then adds two. Write minimal repro steps. Compare click only with reopen then click.

**初阶 · Beginner**　做一本离线观鸟手账。在“应用生命周期”这一步，用一个小例子说明生命周期。指出我能在成品中找到的线索。

Build an offline birding log. Show lifecycle in a small example for app lifecycle. Name a clue I can find in the result.

**中阶 · Intermediate**　把“组件从创建、打开到关闭或销毁的过程”用在[我的中断与恢复时间线]里。给出运用生命周期之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my interruption trace] — Stages from creation and opening to closure or disposal. Show before and after versions for lifecycle. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的中断与恢复时间线]。按“组件从创建、打开到关闭或销毁的过程”判断生命周期是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my interruption trace] for lifecycle. Apply this definition — Stages from creation and opening to closure or disposal. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 面板生命周期可能改变绑定次数。保留原行为便于对照。

In the illustrated case — Panel lifecycle may change bindings. Preserved behavior supports comparison.

[↑ 62.09](#62-09) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-32"></a>

### 资源释放 · Resource cleanup

[62.09　应用生命周期 · App lifecycle](project-62.md#s09)　·　`o17.32`

用完后关闭文件等资源。<br>
Releasing resources such as open files after use.

![资源释放 · Resource cleanup](../06-编程与数据/17-报错排查/figures/17-32.png)

图例练习 · Illustration exercise<br>
本地Python练习。项目里有data/list.txt， 脚本放在项目根目录， 换目录运行时读取相对路径报FileNotFoundError。确保文件关闭。 使用with打开文件，说明读取异常时如何退出。<br>
Local Python exercise. The project contains data/list.txt and a root-level script. Reading the relative path from another directory raises FileNotFoundError. Ensure the file closes. Use a with block and explain exit on read failure.

**初阶 · Beginner**　做一本离线观鸟手账。在“应用生命周期”这一步，用一个小例子说明资源释放。指出我能在成品中找到的线索。

Build an offline birding log. Show resource cleanup in a small example for app lifecycle. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用完后关闭文件等资源”用在[我的中断与恢复时间线]里。给出运用资源释放之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my interruption trace] — Releasing resources such as open files after use. Show before and after versions for resource cleanup. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的中断与恢复时间线]。按“用完后关闭文件等资源”判断资源释放是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my interruption trace] for resource cleanup. Apply this definition — Releasing resources such as open files after use. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 异常路径也必须结束对文件的占用。

In the illustrated case — Failure paths also need to release files.

[↑ 62.09](#62-09) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="62-10"></a>

## 62.10　记录模型 · Record model

**本节交付 · Deliverable**　两条同名观察样本 · two same-name sightings

[数据模型 · Data model](#o16-45) · [唯一标识符 · Unique identifier](#o16-46) · [数组 · Array](#o16-47) · [对象 · Object](#o16-48) · [映射表 · Map](#o16-49) · [集合 · Set](#o16-50) · [不可变更新 · Immutable update](#o16-51) · [派生状态 · Derived state](#o16-52) · [序列化 · Serialization](#o16-53) · [反序列化 · Deserialization](#o16-54) · [外键约束 · Foreign key constraint](#06-08)

<a id="o16-45"></a>

### 数据模型 · Data model

[62.10　记录模型 · Record model](project-62.md#s10)　·　`o16.45`

字段及关系的约定。<br>
Field and relationship design.

![数据模型 · Data model](../06-编程与数据/16-小工具开发/figures/16-45.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「数据模型」，定义一条记录。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Data model”. Specify a record. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“记录模型”这一步，用一个小例子说明数据模型。指出我能在成品中找到的线索。

Build an offline birding log. Show data model in a small example for record model. Name a clue I can find in the result.

**中阶 · Intermediate**　把“字段及关系的约定”用在[我的两条同名观察样本]里。给出运用数据模型之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my two same-name sightings] — Field and relationship design. Show before and after versions for data model. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的两条同名观察样本]。按“字段及关系的约定”判断数据模型是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my two same-name sightings] for data model. Apply this definition — Field and relationship design. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 界面和存储需一致。

In the illustrated case — UI and storage need agreement.

[↑ 62.10](#62-10) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-46"></a>

### 唯一标识符 · Unique identifier

[62.10　记录模型 · Record model](project-62.md#s10)　·　`o16.46`

区分对象的稳定编号。<br>
Stable item identity.

![唯一标识符 · Unique identifier](../06-编程与数据/16-小工具开发/figures/16-46.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「唯一标识符」，按ID更新。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Unique identifier”. Update by ID. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“记录模型”这一步，用一个小例子说明唯一标识符。指出我能在成品中找到的线索。

Build an offline birding log. Show unique identifier in a small example for record model. Name a clue I can find in the result.

**中阶 · Intermediate**　把“区分对象的稳定编号”用在[我的两条同名观察样本]里。给出运用唯一标识符之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my two same-name sightings] — Stable item identity. Show before and after versions for unique identifier. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的两条同名观察样本]。按“区分对象的稳定编号”判断唯一标识符是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my two same-name sightings] for unique identifier. Apply this definition — Stable item identity. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 名称可以相同。

In the illustrated case — Names may repeat.

[↑ 62.10](#62-10) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-47"></a>

### 数组 · Array

[62.10　记录模型 · Record model](project-62.md#s10)　·　`o16.47`

按顺序存放的集合。<br>
Ordered collection.

![数组 · Array](../06-编程与数据/16-小工具开发/figures/16-47.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「数组」，保留添加顺序。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Array”. Preserve insertion order. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“记录模型”这一步，用一个小例子说明数组。指出我能在成品中找到的线索。

Build an offline birding log. Show array in a small example for record model. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按顺序存放的集合”用在[我的两条同名观察样本]里。给出运用数组之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my two same-name sightings] — Ordered collection. Show before and after versions for array. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的两条同名观察样本]。按“按顺序存放的集合”判断数组是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my two same-name sightings] for array. Apply this definition — Ordered collection. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 位置可变化。

In the illustrated case — Positions can change.

[↑ 62.10](#62-10) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-48"></a>

### 对象 · Object

[62.10　记录模型 · Record model](project-62.md#s10)　·　`o16.48`

把相关属性组合在一起。<br>
Named fields grouped together.

![对象 · Object](../06-编程与数据/16-小工具开发/figures/16-48.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「对象」，让数量跟随名称。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Object”. Keep quantity with name. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“记录模型”这一步，用一个小例子说明对象。指出我能在成品中找到的线索。

Build an offline birding log. Show object in a small example for record model. Name a clue I can find in the result.

**中阶 · Intermediate**　把“把相关属性组合在一起”用在[我的两条同名观察样本]里。给出运用对象之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my two same-name sightings] — Named fields grouped together. Show before and after versions for object. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的两条同名观察样本]。按“把相关属性组合在一起”判断对象是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my two same-name sightings] for object. Apply this definition — Named fields grouped together. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 防止平行数组错位。

In the illustrated case — Avoids parallel-array drift.

[↑ 62.10](#62-10) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-49"></a>

### 映射表 · Map

[62.10　记录模型 · Record model](project-62.md#s10)　·　`o16.49`

用键查找值的结构。<br>
Keyed collection.

![映射表 · Map](../06-编程与数据/16-小工具开发/figures/16-49.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「映射表」，按编号取条目。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Map”. Retrieve items by ID. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“记录模型”这一步，用一个小例子说明映射表。指出我能在成品中找到的线索。

Build an offline birding log. Show map in a small example for record model. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用键查找值的结构”用在[我的两条同名观察样本]里。给出运用映射表之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my two same-name sightings] — Keyed collection. Show before and after versions for map. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的两条同名观察样本]。按“用键查找值的结构”判断映射表是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my two same-name sightings] for map. Apply this definition — Keyed collection. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 无需依赖可变排序。

In the illustrated case — Independent of order.

[↑ 62.10](#62-10) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-50"></a>

### 集合 · Set

[62.10　记录模型 · Record model](project-62.md#s10)　·　`o16.50`

不重复值的容器。<br>
Container of distinct values.

![集合 · Set](../06-编程与数据/16-小工具开发/figures/16-50.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「集合」，存已购编号。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Set”. Store purchased IDs. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“记录模型”这一步，用一个小例子说明集合。指出我能在成品中找到的线索。

Build an offline birding log. Show set in a small example for record model. Name a clue I can find in the result.

**中阶 · Intermediate**　把“不重复值的容器”用在[我的两条同名观察样本]里。给出运用集合之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my two same-name sightings] — Container of distinct values. Show before and after versions for set. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的两条同名观察样本]。按“不重复值的容器”判断集合是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my two same-name sightings] for set. Apply this definition — Container of distinct values. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 重复标记不叠加。

In the illustrated case — Repeated marks coalesce.

[↑ 62.10](#62-10) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-51"></a>

### 不可变更新 · Immutable update

[62.10　记录模型 · Record model](project-62.md#s10)　·　`o16.51`

返回新值保留旧值。<br>
Returning a new state.

![不可变更新 · Immutable update](../06-编程与数据/16-小工具开发/figures/16-51.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「不可变更新」，保留修改前快照。 展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Immutable update”. Keep prior state. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“记录模型”这一步，用一个小例子说明不可变更新。指出我能在成品中找到的线索。

Build an offline birding log. Show immutable update in a small example for record model. Name a clue I can find in the result.

**中阶 · Intermediate**　把“返回新值保留旧值”用在[我的两条同名观察样本]里。给出运用不可变更新之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my two same-name sightings] — Returning a new state. Show before and after versions for immutable update. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的两条同名观察样本]。按“返回新值保留旧值”判断不可变更新是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my two same-name sightings] for immutable update. Apply this definition — Returning a new state. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 方便撤销。

In the illustrated case — Supports undo.

[↑ 62.10](#62-10) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-52"></a>

### 派生状态 · Derived state

[62.10　记录模型 · Record model](project-62.md#s10)　·　`o16.52`

从现有数据算出的值。<br>
Value computed from source data.

![派生状态 · Derived state](../06-编程与数据/16-小工具开发/figures/16-52.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「派生状态」，计算未买总数。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Derived state”. Compute outstanding count. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“记录模型”这一步，用一个小例子说明派生状态。指出我能在成品中找到的线索。

Build an offline birding log. Show derived state in a small example for record model. Name a clue I can find in the result.

**中阶 · Intermediate**　把“从现有数据算出的值”用在[我的两条同名观察样本]里。给出运用派生状态之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my two same-name sightings] — Value computed from source data. Show before and after versions for derived state. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的两条同名观察样本]。按“从现有数据算出的值”判断派生状态是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my two same-name sightings] for derived state. Apply this definition — Value computed from source data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 避免重复维护。

In the illustrated case — Avoids manual synchronization.

[↑ 62.10](#62-10) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-53"></a>

### 序列化 · Serialization

[62.10　记录模型 · Record model](project-62.md#s10)　·　`o16.53`

把数据转成可保存形式。<br>
Encoding data for storage.

![序列化 · Serialization](../06-编程与数据/16-小工具开发/figures/16-53.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「序列化」，把条目转成JSON。 展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Serialization”. Encode records as JSON. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“记录模型”这一步，用一个小例子说明序列化。指出我能在成品中找到的线索。

Build an offline birding log. Show serialization in a small example for record model. Name a clue I can find in the result.

**中阶 · Intermediate**　把“把数据转成可保存形式”用在[我的两条同名观察样本]里。给出运用序列化之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my two same-name sightings] — Encoding data for storage. Show before and after versions for serialization. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的两条同名观察样本]。按“把数据转成可保存形式”判断序列化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my two same-name sightings] for serialization. Apply this definition — Encoding data for storage. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 对象需跨存储边界。

In the illustrated case — Objects cross storage boundaries.

[↑ 62.10](#62-10) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-54"></a>

### 反序列化 · Deserialization

[62.10　记录模型 · Record model](project-62.md#s10)　·　`o16.54`

从保存形式还原数据。<br>
Rebuilding saved data.

![反序列化 · Deserialization](../06-编程与数据/16-小工具开发/figures/16-54.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「反序列化」，读取后验证字段。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Deserialization”. Check fields after parsing. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“记录模型”这一步，用一个小例子说明反序列化。指出我能在成品中找到的线索。

Build an offline birding log. Show deserialization in a small example for record model. Name a clue I can find in the result.

**中阶 · Intermediate**　把“从保存形式还原数据”用在[我的两条同名观察样本]里。给出运用反序列化之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my two same-name sightings] — Rebuilding saved data. Show before and after versions for deserialization. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的两条同名观察样本]。按“从保存形式还原数据”判断反序列化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my two same-name sightings] for deserialization. Apply this definition — Rebuilding saved data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 语法正确也可能缺项。

In the illustrated case — Valid syntax can lack fields.

[↑ 62.10](#62-10) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-08"></a>

### 外键约束 · Foreign key constraint

[62.10　记录模型 · Record model](project-62.md#s10)　·　`06.08`

强制子表引用值必须存在于父表。<br>
Enforcing child table references exist in parent table.

![外键约束 · Foreign key constraint](figures/06-08.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“记录模型”这一步，用一个小例子说明外键约束。指出我能在成品中找到的线索。

Build an offline birding log. Show foreign key constraint in a small example for record model. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出两条同名观察样本，标出外键约束的依据。原练习是“用订单和顾客的示例核对引用关系，列出找不到父记录的行，勿修改数据”。写出迁移到记录模型时必须改动的一个假设。

Use [my inputs] to produce this evidence — two same-name sightings. Mark an example of foreign key constraint. Compare with the reference exercise “Use a sample of orders and customers to find missing parent rows without changing data”. Which assumption changes for record model?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的两条同名观察样本]。按“强制子表引用值必须存在于父表”判断外键约束是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my two same-name sightings] for foreign key constraint. Apply this definition — Enforcing child table references exist in parent table. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　迁移时漏掉父记录会使订单失去可追溯的归属。

A missing parent record can make orders impossible to trace.

[↑ 62.10](#62-10) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="62-11"></a>

## 62.11　编辑与校验 · Input and validation

**本节交付 · Deliverable**　空输入反馈 · empty input feedback

[内联校验 · Inline validation](#x37-6a) · [提交后校验 · Post-submission validation](#x37-6b) · [输入规范化 · Input normalization](#o16-2) · [可撤销操作 · Undoable action](#o16-9) · [空值校验 · Missing input validation](#o16-19) · [空白字符 · Whitespace](#o16-22) · [内联校验 · Inline validation](#o16-41)

<a id="x37-6a"></a>

### 内联校验 · Inline validation

[62.11　编辑与校验 · Input and validation](project-62.md#s11)　·　`x37-6a`

输入时即时提示单个字段问题。<br>
Real-time feedback on a single field as you type.

![内联校验 · Inline validation](figures/x37-6a.png)

**初阶 · Beginner**　做一本离线观鸟手账。以编辑与校验为例，用两句话对比“内联校验 / 提交后校验”。哪一处体现内联校验？

Build an offline birding log. Contrast “Inline validation / Post-submission validation” in input and validation in two sentences. Point to inline validation.

**中阶 · Intermediate**　为编辑与校验做一份空输入反馈。把[我的材料]按“内联校验 / 提交后校验”分列，标出需要同时考虑两者的地方。

Produce this evidence for input and validation — empty input feedback. Sort [my material] under “Inline validation / Post-submission validation”. Flag a decision that needs both.

**高阶 · Advanced**　作为移动开发工程师复核[我的空输入反馈]。如果把“内联校验 / 提交后校验”混用，哪项判断会变？用一个边界例、一项可观察证据解释内联校验的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my empty input feedback]. Which decision changes if “Inline validation / Post-submission validation” are confused? Give a borderline case, an observable test for inline validation and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　内联校验 / 提交后校验。提示时机影响打断频率和返工范围。

Inline validation / Post-submission validation. Validation timing changes interruption frequency and rework.

[↑ 62.11](#62-11) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-6b"></a>

### 提交后校验 · Post-submission validation

[62.11　编辑与校验 · Input and validation](project-62.md#s11)　·　`x37-6b`

点击提交后才统一报错。<br>
Errors reported only after clicking submit.

![提交后校验 · Post-submission validation](figures/x37-6b.png)

**初阶 · Beginner**　做一本离线观鸟手账。以编辑与校验为例，用两句话对比“提交后校验 / 内联校验”。哪一处体现提交后校验？

Build an offline birding log. Contrast “Post-submission validation / Inline validation” in input and validation in two sentences. Point to post-submission validation.

**中阶 · Intermediate**　为编辑与校验做一份空输入反馈。把[我的材料]按“提交后校验 / 内联校验”分列，标出需要同时考虑两者的地方。

Produce this evidence for input and validation — empty input feedback. Sort [my material] under “Post-submission validation / Inline validation”. Flag a decision that needs both.

**高阶 · Advanced**　作为移动开发工程师复核[我的空输入反馈]。如果把“提交后校验 / 内联校验”混用，哪项判断会变？用一个边界例、一项可观察证据解释提交后校验的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my empty input feedback]. Which decision changes if “Post-submission validation / Inline validation” are confused? Give a borderline case, an observable test for post-submission validation and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　提交后校验 / 内联校验。提示时机影响打断频率和返工范围。

Post-submission validation / Inline validation. Validation timing changes interruption frequency and rework.

[↑ 62.11](#62-11) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-2"></a>

### 输入规范化 · Input normalization

[62.11　编辑与校验 · Input and validation](project-62.md#s11)　·　`o16.2`

按约定把等价输入整理成一致形式。<br>
Convert equivalent inputs into a consistent representation.

![输入规范化 · Input normalization](../06-编程与数据/16-小工具开发/figures/16-02.png)

图例练习 · Illustration exercise<br>
读书记录小工具。离线网页，输入书名和当天阅读分钟数，不保存到服务器。 按书名整理记录。明确仅去首尾空格，保留原始行顺序。<br>
Reading log utility. Offline page for title and daily reading minutes. No server storage. Group entries by title. Trim outer spaces only and retain source order.

**初阶 · Beginner**　做一本离线观鸟手账。在“编辑与校验”这一步，用一个小例子说明输入规范化。指出我能在成品中找到的线索。

Build an offline birding log. Show input normalization in a small example for input and validation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按约定把等价输入整理成一致形式”用在[我的空输入反馈]里。给出运用输入规范化之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my empty input feedback] — Convert equivalent inputs into a consistent representation. Show before and after versions for input normalization. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的空输入反馈]。按“按约定把等价输入整理成一致形式”判断输入规范化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my empty input feedback] for input normalization. Apply this definition — Convert equivalent inputs into a consistent representation. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 自动合并近似书名可能混书。代码生成不表示已通过测试。

In the illustrated case — Fuzzy matching may merge distinct books. Generated code has not necessarily been tested.

[↑ 62.11](#62-11) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-9"></a>

### 可撤销操作 · Undoable action

[62.11　编辑与校验 · Input and validation](project-62.md#s11)　·　`o16.9`

允许用户恢复到改动前的状态。<br>
Allow restoration of the prior state.

![可撤销操作 · Undoable action](../06-编程与数据/16-小工具开发/figures/16-09.png)

图例练习 · Illustration exercise<br>
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。 处理空名单与误清空。空名单显示提示，非空清除前允许取消。<br>
Offline group maker. Names by line, alternating into two groups. Allow duplicates. Offline, no persistence. Handle empty input and accidental clear. Explain empty input and let users cancel clearing.

**初阶 · Beginner**　做一本离线观鸟手账。在“编辑与校验”这一步，用一个小例子说明可撤销操作。指出我能在成品中找到的线索。

Build an offline birding log. Show undoable action in a small example for input and validation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“允许用户恢复到改动前的状态”用在[我的空输入反馈]里。给出运用可撤销操作之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my empty input feedback] — Allow restoration of the prior state. Show before and after versions for undoable action. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的空输入反馈]。按“允许用户恢复到改动前的状态”判断可撤销操作是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my empty input feedback] for undoable action. Apply this definition — Allow restoration of the prior state. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 取消比事后恢复更少依赖备份。可重复的输入让回归检查有基准。

In the illustrated case — Canceling avoids relying on backups. Repeatable inputs provide a regression baseline.

[↑ 62.11](#62-11) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-19"></a>

### 空值校验 · Missing input validation

[62.11　编辑与校验 · Input and validation](project-62.md#s11)　·　`o16.19`

区分未填写、纯空白和合法零值。<br>
Distinguish missing input, whitespace and valid zero.

![空值校验 · Missing input validation](../06-编程与数据/16-小工具开发/figures/16-19.png)

图例练习 · Illustration exercise<br>
时长换算器。将非负整数分钟转成小时和余下分钟，纯前端。 区分空白与零。先查原始输入再转数字，保留合法零。<br>
Duration converter. Convert nonnegative whole minutes into hours and remainder on device. Distinguish blank from zero. Inspect raw input before numeric conversion. Preserve zero.

**初阶 · Beginner**　做一本离线观鸟手账。在“编辑与校验”这一步，用一个小例子说明空值校验。指出我能在成品中找到的线索。

Build an offline birding log. Show missing input validation in a small example for input and validation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“区分未填写、纯空白和合法零值”用在[我的空输入反馈]里。给出运用空值校验之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my empty input feedback] — Distinguish missing input, whitespace and valid zero. Show before and after versions for missing input validation. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的空输入反馈]。按“区分未填写、纯空白和合法零值”判断空值校验是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my empty input feedback] for missing input validation. Apply this definition — Distinguish missing input, whitespace and valid zero. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 自动转换可能吞掉空值。示例是规格的一部分。

In the illustrated case — Coercion can erase missing values. Examples help define the contract.

[↑ 62.11](#62-11) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-22"></a>

### 空白字符 · Whitespace

[62.11　编辑与校验 · Input and validation](project-62.md#s11)　·　`o16.22`

包括空格、制表符和换行等字符。<br>
Characters such as spaces, tabs and line breaks.

![空白字符 · Whitespace](../06-编程与数据/16-小工具开发/figures/16-22.png)

图例练习 · Illustration exercise<br>
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。 清理多余空格。去掉行首尾空白，保留姓名内部空格。<br>
Build an offline web grouper. Take one name per line, skip blanks and alternate between two groups. Keep duplicates. Clean extra spaces. Trim line ends and retain spaces inside names.

**初阶 · Beginner**　做一本离线观鸟手账。在“编辑与校验”这一步，用一个小例子说明空白字符。指出我能在成品中找到的线索。

Build an offline birding log. Show whitespace in a small example for input and validation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“包括空格、制表符和换行等字符”用在[我的空输入反馈]里。给出运用空白字符之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my empty input feedback] — Characters such as spaces, tabs and line breaks. Show before and after versions for whitespace. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的空输入反馈]。按“包括空格、制表符和换行等字符”判断空白字符是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my empty input feedback] for whitespace. Apply this definition — Characters such as spaces, tabs and line breaks. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 按所有空格拆分会破坏复姓或多词姓名。

In the illustrated case — Splitting on all whitespace breaks multiword names.

[↑ 62.11](#62-11) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-41"></a>

### 内联校验 · Inline validation

[62.11　编辑与校验 · Input and validation](project-62.md#s11)　·　`o16.41`

在字段附近显示问题。<br>
Feedback beside a field.

![内联校验 · Inline validation](../06-编程与数据/16-小工具开发/figures/16-41.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「内联校验」， 空项就地提示。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Inline validation”. Flag blank entries beside input. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“编辑与校验”这一步，用一个小例子说明内联校验。指出我能在成品中找到的线索。

Build an offline birding log. Show inline validation in a small example for input and validation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“在字段附近显示问题”用在[我的空输入反馈]里。给出运用内联校验之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my empty input feedback] — Feedback beside a field. Show before and after versions for inline validation. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的空输入反馈]。按“在字段附近显示问题”判断内联校验是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my empty input feedback] for inline validation. Apply this definition — Feedback beside a field. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 便于定位修改。

In the illustrated case — Localizes correction.

[↑ 62.11](#62-11) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="62-12"></a>

## 62.12　设备能力与许可 · Device features and consent

**本节交付 · Deliverable**　拒绝相机后的界面 · denial fallback

[最小权限原则 · Least privilege](#06-07) · [数据最小化 · Data minimization](#40-12) · [降级方案 · Graceful degradation](#o16-16) · [替代文字 · Alt text](#56-01)

<a id="06-07"></a>

### 最小权限原则 · Least privilege

[62.12　设备能力与许可 · Device features and consent](project-62.md#s12)　·　`06.07`

只授予当前任务必需的访问范围。<br>
Granting only the access a task needs.

![最小权限原则 · Least privilege](figures/06-07.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“设备能力与许可”这一步，用一个小例子说明最小权限原则。指出我能在成品中找到的线索。

Build an offline birding log. Show least privilege in a small example for device features and consent. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出拒绝相机后的界面，标出最小权限原则的依据。原练习是“将每个功能与申请的权限对应，标记可移除项”。写出迁移到设备能力与许可时必须改动的一个假设。

Use [my inputs] to produce this evidence — denial fallback. Mark an example of least privilege. Compare with the reference exercise “Map each feature to requested permissions and flag unnecessary ones”. Which assumption changes for device features and consent?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的拒绝相机后的界面]。按“只授予当前任务必需的访问范围”判断最小权限原则是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my denial fallback] for least privilege. Apply this definition — Granting only the access a task needs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　无关权限会让操作失误影响更大范围。

Unneeded access widens the effects of mistakes.

[↑ 62.12](#62-12) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-12"></a>

### 数据最小化 · Data minimization

[62.12　设备能力与许可 · Device features and consent](project-62.md#s12)　·　`40.12`

只收集实现目的所必需的数据。<br>
Collecting only data necessary for the stated purpose.

![数据最小化 · Data minimization](figures/40-12.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“设备能力与许可”这一步，用一个小例子说明数据最小化。指出我能在成品中找到的线索。

Build an offline birding log. Show data minimization in a small example for device features and consent. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出拒绝相机后的界面，标出数据最小化的依据。原练习是“找出注册表单中没有明确用途的字段，说明理由”。写出迁移到设备能力与许可时必须改动的一个假设。

Use [my inputs] to produce this evidence — denial fallback. Mark an example of data minimization. Compare with the reference exercise “Identify sign-up fields lacking a clear purpose and explain why”. Which assumption changes for device features and consent?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的拒绝相机后的界面]。按“只收集实现目的所必需的数据”判断数据最小化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my denial fallback] for data minimization. Apply this definition — Collecting only data necessary for the stated purpose. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　保留无关字段会增加泄露时的影响面。

Keeping irrelevant fields widens the exposure if leaked.

[↑ 62.12](#62-12) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-16"></a>

### 降级方案 · Graceful degradation

[62.12　设备能力与许可 · Device features and consent](project-62.md#s12)　·　`o16.16`

主要功能不可用时保留基本操作。<br>
Keep a basic workflow when a preferred feature fails.

![降级方案 · Graceful degradation](../06-编程与数据/16-小工具开发/figures/16-16.png)

图例练习 · Illustration exercise<br>
原任务 做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号， 同名者都保留，显示总人数。不要联网。 参考片段 “未能自动复制。名单仍在下方，请选中后手动复制。” 按以下新条件处理 若结果框也不能选中，该怎样提供备用路径？ 给纯文本备用出口与键盘验证步骤，不引入网络传输。<br>
Original task — Build an offline single-file web page. Paste one name per line. Trim outer whitespace, ignore blank lines, number in order, retain identical names and show a total. No network calls. Reference — “Automatic copy failed. Select the list below and copy it manually.” Apply this change — What if the result isn't selectable? Give a plain-text fallback and keyboard check without network transfer.

**初阶 · Beginner**　做一本离线观鸟手账。在“设备能力与许可”这一步，用一个小例子说明降级方案。指出我能在成品中找到的线索。

Build an offline birding log. Show graceful degradation in a small example for device features and consent. Name a clue I can find in the result.

**中阶 · Intermediate**　把“主要功能不可用时保留基本操作”用在[我的拒绝相机后的界面]里。给出运用降级方案之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my denial fallback] — Keep a basic workflow when a preferred feature fails. Show before and after versions for graceful degradation. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的拒绝相机后的界面]。按“主要功能不可用时保留基本操作”判断降级方案是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my denial fallback] for graceful degradation. Apply this definition — Keep a basic workflow when a preferred feature fails. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 复制按钮与文本选择若依赖同一故障控件，备用操作也会失败。用可聚焦的独立文本区域复测。

In the illustrated case — If copying and selection rely on the same broken control, the fallback fails too. Test an independently focusable text area.

[↑ 62.12](#62-12) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-01"></a>

### 替代文字 · Alt text

[62.12　设备能力与许可 · Device features and consent](project-62.md#s12)　·　`56.01`

替图片写的简短文字说明。<br>
A short written description of an image.

![替代文字 · Alt text](figures/56-01.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“设备能力与许可”这一步，用一个小例子说明替代文字。指出我能在成品中找到的线索。

Build an offline birding log. Show alt text in a small example for device features and consent. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出拒绝相机后的界面，标出替代文字的依据。原练习是“为信息图写一句说明并另附长描述”。写出迁移到设备能力与许可时必须改动的一个假设。

Use [my inputs] to produce this evidence — denial fallback. Mark an example of alt text. Compare with the reference exercise “Write a concise alt label and add a long description for the infographic”. Which assumption changes for device features and consent?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的拒绝相机后的界面]。按“替图片写的简短文字说明”判断替代文字是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my denial fallback] for alt text. Apply this definition — A short written description of an image. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　关键信息要有文字等价物，复杂图表的一句话通常无法保留全部比较关系。

Key information needs a text equivalent. A single line rarely preserves every comparison in a complex chart.

[↑ 62.12](#62-12) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="62-13"></a>

## 62.13　数据持久化 · Persistence

**本节交付 · Deliverable**　断网重开记录 · offline reopen trace

[离线优先 · Offline first](#t62-05) · [本地持久化 · Local persistence](#o16-15) · [原子写入 · Atomic write](#06-10) · [向后兼容 · Backward compatibility](#06-17)

<a id="t62-05"></a>

### 离线优先 · Offline first

[62.13　数据持久化 · Persistence](project-62.md#s13)　·　`T62.05`

先在设备上完成关键操作再同步。<br>
Complete core actions locally before sync.

![离线优先 · Offline first](figures/px-62-05.png)

断网 → 写入 → 同步 · Offline → Local → Sync

**初阶 · Beginner**　做一本离线观鸟手账。用“断网 → 写入 → 同步”演示离线优先，让我指出在哪一步可以看出效果。

Build an offline birding log. Show offline first with “Offline → Local → Sync”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对数据持久化，把“断网 → 写入 → 同步”换成[我的材料]里的例子。保留离线优先的关键关系，做出断网重开记录并标一处可能失败的地方。

For persistence, adapt “Offline → Local → Sync” to [my material]. Show how offline first works in the new case. Produce this evidence — offline reopen trace. Mark one possible failure.

**高阶 · Advanced**　作为移动开发工程师，审查[我的断网重开记录]中的离线优先。已知“先保存能降低中断造成的数据损失”。飞行模式新增两条，重开后联网，核对编号与顺序。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mobile developer, review offline first in [my offline reopen trace]. Use this criterion — Local persistence limits interruption loss. Add two entries offline, reopen and reconnect. Reconcile IDs and order. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　先保存能降低中断造成的数据损失。

Local persistence limits interruption loss.

[↑ 62.13](#62-13) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-15"></a>

### 本地持久化 · Local persistence

[62.13　数据持久化 · Persistence](project-62.md#s13)　·　`o16.15`

让数据留在设备上并跨页面刷新保存。<br>
Store data on the device across page reloads.

![本地持久化 · Local persistence](../06-编程与数据/16-小工具开发/figures/16-15.png)

图例练习 · Illustration exercise<br>
原任务 做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号， 同名者都保留，显示总人数。不要联网。 参考片段 清空后可撤销一次，选择彻底清除后同时丢弃撤销缓存。 按以下新条件处理 若需要刷新后恢复，必须重新说明哪项存储约定？ 对照仅内存和本地保存的清除入口、期限和说明。<br>
Original task — Build an offline single-file web page. Paste one name per line. Trim outer whitespace, ignore blank lines, number in order, retain identical names and show a total. No network calls. Reference — A normal clear can be undone once. A full page purge discards the undo buffer too. Apply this change — What if refreshing must restore the list? Compare memory-only and local retention with deletion controls, duration and notice.

**初阶 · Beginner**　做一本离线观鸟手账。在“数据持久化”这一步，用一个小例子说明本地持久化。指出我能在成品中找到的线索。

Build an offline birding log. Show local persistence in a small example for persistence. Name a clue I can find in the result.

**中阶 · Intermediate**　把“让数据留在设备上并跨页面刷新保存”用在[我的断网重开记录]里。给出运用本地持久化之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my offline reopen trace] — Store data on the device across page reloads. Show before and after versions for local persistence. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的断网重开记录]。按“让数据留在设备上并跨页面刷新保存”判断本地持久化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my offline reopen trace] for local persistence. Apply this definition — Store data on the device across page reloads. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 跨刷新恢复意味着数据比当前页面活得更久。使用者需要知道谁还能看到名单以及怎样清除。

In the illustrated case — Restoration outlives the page. Users need to know who can still see the list and how to clear it.

[↑ 62.13](#62-13) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-10"></a>

### 原子写入 · Atomic write

[62.13　数据持久化 · Persistence](project-62.md#s13)　·　`06.10`

先写临时文件再改名覆盖目标。<br>
Write temp file then rename over target.

![原子写入 · Atomic write](figures/06-10.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“数据持久化”这一步，用一个小例子说明原子写入。指出我能在成品中找到的线索。

Build an offline birding log. Show atomic write in a small example for persistence. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出断网重开记录，标出原子写入的依据。原练习是“在同一文件系统用临时副本验证写入内容，在沙盒中演示原子替换”。写出迁移到数据持久化时必须改动的一个假设。

Use [my inputs] to produce this evidence — offline reopen trace. Mark an example of atomic write. Compare with the reference exercise “Verify a temporary copy on the same file system and demonstrate atomic replacement in a sandbox”. Which assumption changes for persistence?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的断网重开记录]。按“先写临时文件再改名覆盖目标”判断原子写入是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my offline reopen trace] for atomic write. Apply this definition — Write temp file then rename over target. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　中途崩溃留下半截文件污染下次批处理。

Crash mid-write leaves partial files corrupting next run.

[↑ 62.13](#62-13) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-17"></a>

### 向后兼容 · Backward compatibility

[62.13　数据持久化 · Persistence](project-62.md#s13)　·　`06.17`

新版本仍能正确解析旧格式数据。<br>
New version still parses old-format data correctly.

![向后兼容 · Backward compatibility](figures/06-17.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“数据持久化”这一步，用一个小例子说明向后兼容。指出我能在成品中找到的线索。

Build an offline birding log. Show backward compatibility in a small example for persistence. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出断网重开记录，标出向后兼容的依据。原练习是“升级前备份旧配置并跑一遍旧数据导入”。写出迁移到数据持久化时必须改动的一个假设。

Use [my inputs] to produce this evidence — offline reopen trace. Mark an example of backward compatibility. Compare with the reference exercise “Backup old config and rerun legacy data import before upgrade”. Which assumption changes for persistence?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的断网重开记录]。按“新版本仍能正确解析旧格式数据”判断向后兼容是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my offline reopen trace] for backward compatibility. Apply this definition — New version still parses old-format data correctly. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直接覆盖旧文件会让历史报表无法复现。

Overwriting old files makes historical reports unreproducible.

[↑ 62.13](#62-13) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="62-14"></a>

## 62.14　网络与同步 · Network and sync

**本节交付 · Deliverable**　冲突副本去向 · conflict record

[冲突解决 · Conflict resolution](#t62-06) · [幂等性 · Idempotency](#06-04) · [契约测试 · Contract test](#06-14) · [异步任务 · Async task](#o16-59) · [异步结果对象 · Promise](#o16-60) · [异步等待 · Async/await](#o16-61) · [竞态条件 · Race condition](#o16-62) · [请求序号 · Request sequence number](#o16-63) · [连接状态 · Connection status](#40-14)

<a id="t62-06"></a>

### 冲突解决 · Conflict resolution

[62.14　网络与同步 · Network and sync](project-62.md#s14)　·　`T62.06`

处理同一记录的并发修改。<br>
Reconcile concurrent changes to one record.

![冲突解决 · Conflict resolution](figures/px-62-06.png)

两稿 → 对照 → 合并 · A + B → Diff → Merge

**初阶 · Beginner**　做一本离线观鸟手账。用“两稿 → 对照 → 合并”演示冲突解决，让我指出在哪一步可以看出效果。

Build an offline birding log. Show conflict resolution with “A + B → Diff → Merge”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对网络与同步，把“两稿 → 对照 → 合并”换成[我的材料]里的例子。保留冲突解决的关键关系，做出冲突副本去向并标一处可能失败的地方。

For network and sync, adapt “A + B → Diff → Merge” to [my material]. Show how conflict resolution works in the new case. Produce this evidence — conflict record. Mark one possible failure.

**高阶 · Advanced**　作为移动开发工程师，审查[我的冲突副本去向]中的冲突解决。已知“仅凭最后时间可能丢掉一方修改”。手机改地点，平板改备注，再模拟双方同时改备注。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mobile developer, review conflict resolution in [my conflict record]. Use this criterion — Last-write wins can discard a change. Merge separate location and note edits, then compare conflicting note edits. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　仅凭最后时间可能丢掉一方修改。

Last-write wins can discard a change.

[↑ 62.14](#62-14) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-04"></a>

### 幂等性 · Idempotency

[62.14　网络与同步 · Network and sync](project-62.md#s14)　·　`06.04`

同一请求重复发送产生相同结果。<br>
Repeating a request yields the same result.

![幂等性 · Idempotency](figures/06-04.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“网络与同步”这一步，用一个小例子说明幂等性。指出我能在成品中找到的线索。

Build an offline birding log. Show idempotency in a small example for network and sync. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出冲突副本去向，标出幂等性的依据。原练习是“给写操作加唯一键防止重复提交”。写出迁移到网络与同步时必须改动的一个假设。

Use [my inputs] to produce this evidence — conflict record. Mark an example of idempotency. Compare with the reference exercise “Add unique keys to writes to prevent duplicate submissions”. Which assumption changes for network and sync?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的冲突副本去向]。按“同一请求重复发送产生相同结果”判断幂等性是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my conflict record] for idempotency. Apply this definition — Repeating a request yields the same result. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　网络重试造成重复扣款或重复记录。

Network retries cause duplicate charges or records.

[↑ 62.14](#62-14) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-14"></a>

### 契约测试 · Contract test

[62.14　网络与同步 · Network and sync](project-62.md#s14)　·　`06.14`

验证提供方与消费方约定一致的测试。<br>
Test verifying provider and consumer agree on contract.

![契约测试 · Contract test](figures/06-14.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“网络与同步”这一步，用一个小例子说明契约测试。指出我能在成品中找到的线索。

Build an offline birding log. Show contract test in a small example for network and sync. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出冲突副本去向，标出契约测试的依据。原练习是“用 OpenAPI 规范生成客户端桩做集成校验”。写出迁移到网络与同步时必须改动的一个假设。

Use [my inputs] to produce this evidence — conflict record. Mark an example of contract test. Compare with the reference exercise “Generate client stubs from OpenAPI spec for integration checks”. Which assumption changes for network and sync?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的冲突副本去向]。按“验证提供方与消费方约定一致的测试”判断契约测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my conflict record] for contract test. Apply this definition — Test verifying provider and consumer agree on contract. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　接口悄悄改字段名导致线上调用静默失败。

Silent field renames cause silent production call failures.

[↑ 62.14](#62-14) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-59"></a>

### 异步任务 · Async task

[62.14　网络与同步 · Network and sync](project-62.md#s14)　·　`o16.59`

结果稍后到达的工作。<br>
Work completing later.

![异步任务 · Async task](../06-编程与数据/16-小工具开发/figures/16-59.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「异步任务」，标出发起和完成顺序。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Async task”. Trace start and finish order. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“网络与同步”这一步，用一个小例子说明异步任务。指出我能在成品中找到的线索。

Build an offline birding log. Show async task in a small example for network and sync. Name a clue I can find in the result.

**中阶 · Intermediate**　把“结果稍后到达的工作”用在[我的冲突副本去向]里。给出运用异步任务之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my conflict record] — Work completing later. Show before and after versions for async task. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的冲突副本去向]。按“结果稍后到达的工作”判断异步任务是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my conflict record] for async task. Apply this definition — Work completing later. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 两种顺序可能相反。

In the illustrated case — Orders can reverse.

[↑ 62.14](#62-14) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-60"></a>

### 异步结果对象 · Promise

[62.14　网络与同步 · Network and sync](project-62.md#s14)　·　`o16.60`

表示未来成功或失败的对象。<br>
Object representing eventual outcome.

![异步结果对象 · Promise](../06-编程与数据/16-小工具开发/figures/16-60.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「异步结果对象」，处理两种结果。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Promise”. Handle fulfillment and rejection. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“网络与同步”这一步，用一个小例子说明异步结果对象。指出我能在成品中找到的线索。

Build an offline birding log. Show promise in a small example for network and sync. Name a clue I can find in the result.

**中阶 · Intermediate**　把“表示未来成功或失败的对象”用在[我的冲突副本去向]里。给出运用异步结果对象之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my conflict record] — Object representing eventual outcome. Show before and after versions for promise. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的冲突副本去向]。按“表示未来成功或失败的对象”判断异步结果对象是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my conflict record] for promise. Apply this definition — Object representing eventual outcome. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 失败也需更新界面。

In the illustrated case — Failures need UI handling.

[↑ 62.14](#62-14) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-61"></a>

### 异步等待 · Async/await

[62.14　网络与同步 · Network and sync](project-62.md#s14)　·　`o16.61`

顺序书写异步流程。<br>
Sequential syntax for asynchronous work.

![异步等待 · Async/await](../06-编程与数据/16-小工具开发/figures/16-61.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「异步等待」，分开两次调用。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Async/await”. Separate the invocations. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“网络与同步”这一步，用一个小例子说明异步等待。指出我能在成品中找到的线索。

Build an offline birding log. Show async/await in a small example for network and sync. Name a clue I can find in the result.

**中阶 · Intermediate**　把“顺序书写异步流程”用在[我的冲突副本去向]里。给出运用异步等待之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my conflict record] — Sequential syntax for asynchronous work. Show before and after versions for async/await. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的冲突副本去向]。按“顺序书写异步流程”判断异步等待是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my conflict record] for async/await. Apply this definition — Sequential syntax for asynchronous work. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 单次等待不排列所有调用。

In the illustrated case — Await does not order separate calls.

[↑ 62.14](#62-14) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-62"></a>

### 竞态条件 · Race condition

[62.14　网络与同步 · Network and sync](project-62.md#s14)　·　`o16.62`

结果依赖非确定顺序。<br>
Outcome depends on timing.

![竞态条件 · Race condition](../06-编程与数据/16-小工具开发/figures/16-62.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「竞态条件」，强制首个读取较慢。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Race condition”. Delay the first read. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“网络与同步”这一步，用一个小例子说明竞态条件。指出我能在成品中找到的线索。

Build an offline birding log. Show race condition in a small example for network and sync. Name a clue I can find in the result.

**中阶 · Intermediate**　把“结果依赖非确定顺序”用在[我的冲突副本去向]里。给出运用竞态条件之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my conflict record] — Outcome depends on timing. Show before and after versions for race condition. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的冲突副本去向]。按“结果依赖非确定顺序”判断竞态条件是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my conflict record] for race condition. Apply this definition — Outcome depends on timing. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 暴露过期覆盖。

In the illustrated case — Reveals stale overwrite.

[↑ 62.14](#62-14) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-63"></a>

### 请求序号 · Request sequence number

[62.14　网络与同步 · Network and sync](project-62.md#s14)　·　`o16.63`

给每次请求递增编号。<br>
Monotonic operation ID.

![请求序号 · Request sequence number](../06-编程与数据/16-小工具开发/figures/16-63.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「请求序号」，只接受最新编号。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Request sequence number”. Accept latest ID only. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“网络与同步”这一步，用一个小例子说明请求序号。指出我能在成品中找到的线索。

Build an offline birding log. Show request sequence number in a small example for network and sync. Name a clue I can find in the result.

**中阶 · Intermediate**　把“给每次请求递增编号”用在[我的冲突副本去向]里。给出运用请求序号之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my conflict record] — Monotonic operation ID. Show before and after versions for request sequence number. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的冲突副本去向]。按“给每次请求递增编号”判断请求序号是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my conflict record] for request sequence number. Apply this definition — Monotonic operation ID. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 完成顺序不可控。

In the illustrated case — Completion order varies.

[↑ 62.14](#62-14) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-14"></a>

### 连接状态 · Connection status

[62.14　网络与同步 · Network and sync](project-62.md#s14)　·　`40.14`

设备与网络各段是否可用的记录。<br>
A record of which parts of a device’s network connection are available.

![连接状态 · Connection status](figures/40-14.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“网络与同步”这一步，用一个小例子说明连接状态。指出我能在成品中找到的线索。

Build an offline birding log. Show connection status in a small example for network and sync. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出冲突副本去向，标出连接状态的依据。原练习是“把虚构设备的无线连接状态和联网状态分列”。写出迁移到网络与同步时必须改动的一个假设。

Use [my inputs] to produce this evidence — conflict record. Mark an example of connection status. Compare with the reference exercise “Separate Wi-Fi status from internet availability for fictional devices”. Which assumption changes for network and sync?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的冲突副本去向]。按“设备与网络各段是否可用的记录”判断连接状态是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my conflict record] for connection status. Apply this definition — A record of which parts of a device’s network connection are available. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　连上路由器不代表有外网，分列可以避免把两段故障混为一谈。

Joining Wi-Fi does not imply internet access. Separate fields prevent misidentifying the failing segment.

[↑ 62.14](#62-14) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="62-15"></a>

## 62.15　登录与通知 · Sign-in and alerts

**本节交付 · Deliverable**　通知撤回测试 · opt-out test

[推送通知 · Push notification](#t62-07) · [会话 · Session](#t61-25) · [身份验证 · Authentication](#x40-2a) · [授权 · Authorization](#x40-2b)

<a id="t62-07"></a>

### 推送通知 · Push notification

[62.15　登录与通知 · Sign-in and alerts](project-62.md#s15)　·　`T62.07`

由服务向获准设备递送消息。<br>
Deliver a message to an opted-in device.

![推送通知 · Push notification](figures/px-62-07.png)

提醒 → 设备 → 记录 · Alert → Device → Entry

**初阶 · Beginner**　做一本离线观鸟手账。用“提醒 → 设备 → 记录”演示推送通知，让我指出在哪一步可以看出效果。

Build an offline birding log. Show push notification with “Alert → Device → Entry”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对登录与通知，把“提醒 → 设备 → 记录”换成[我的材料]里的例子。保留推送通知的关键关系，做出通知撤回测试并标一处可能失败的地方。

For sign-in and alerts, adapt “Alert → Device → Entry” to [my material]. Show how push notification works in the new case. Produce this evidence — opt-out test. Mark one possible failure.

**高阶 · Advanced**　作为移动开发工程师，审查[我的通知撤回测试]中的推送通知。已知“拒绝通知的人仍需应用内入口”。点击过期提醒，确保不会误开同名记录。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mobile developer, review push notification in [my opt-out test]. Use this criterion — Keep an in-app path when alerts are off. Open an expired alert without jumping to a namesake. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　拒绝通知的人仍需应用内入口。

Keep an in-app path when alerts are off.

[↑ 62.15](#62-15) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-25"></a>

### 会话 · Session

[62.15　登录与通知 · Sign-in and alerts](project-62.md#s15)　·　`T61.25`

在多次请求间延续访问状态。<br>
Carry access state across requests.

![会话 · Session](figures/px-61-25.png)

登录 → 使用 → 到期 · Sign in → Use → Expire

**初阶 · Beginner**　做一本离线观鸟手账。用“登录 → 使用 → 到期”演示会话，让我指出在哪一步可以看出效果。

Build an offline birding log. Show session with “Sign in → Use → Expire”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对登录与通知，把“登录 → 使用 → 到期”换成[我的材料]里的例子。保留会话的关键关系，做出通知撤回测试并标一处可能失败的地方。

For sign-in and alerts, adapt “Sign in → Use → Expire” to [my material]. Show how session works in the new case. Produce this evidence — opt-out test. Mark one possible failure.

**高阶 · Advanced**　作为移动开发工程师，审查[我的通知撤回测试]中的会话。已知“过期时要让用户知道如何继续”。让编辑中途过期，核对草稿保留和重新登录后的操作权限。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mobile developer, review session in [my opt-out test]. Use this criterion — Users need a recovery path after expiry. Expire a session during editing. Verify draft retention and rights on return. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　过期时要让用户知道如何继续。

Users need a recovery path after expiry.

[↑ 62.15](#62-15) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="x40-2a"></a>

### 身份验证 · Authentication

[62.15　登录与通知 · Sign-in and alerts](project-62.md#s15)　·　`x40-2a`

核实访问者所声明的身份。<br>
Checking a claimed identity.

![身份验证 · Authentication](figures/x40-2a.png)

**初阶 · Beginner**　做一本离线观鸟手账。以登录与通知为例，用两句话对比“身份验证 / 授权”。哪一处体现身份验证？

Build an offline birding log. Contrast “Authentication / Authorization” in sign-in and alerts in two sentences. Point to authentication.

**中阶 · Intermediate**　为登录与通知做一份通知撤回测试。把[我的材料]按“身份验证 / 授权”分列，标出需要同时考虑两者的地方。

Produce this evidence for sign-in and alerts — opt-out test. Sort [my material] under “Authentication / Authorization”. Flag a decision that needs both.

**高阶 · Advanced**　作为移动开发工程师复核[我的通知撤回测试]。如果把“身份验证 / 授权”混用，哪项判断会变？用一个边界例、一项可观察证据解释身份验证的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my opt-out test]. Which decision changes if “Authentication / Authorization” are confused? Give a borderline case, an observable test for authentication and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　身份验证 / 授权。核实身份之后仍要检查所请求动作的权限。

Authentication / Authorization. A verified identity still needs permission for a requested action.

[↑ 62.15](#62-15) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="x40-2b"></a>

### 授权 · Authorization

[62.15　登录与通知 · Sign-in and alerts](project-62.md#s15)　·　`x40-2b`

确认该身份可以进行哪些操作。<br>
Determining which actions an identity may perform.

![授权 · Authorization](figures/x40-2b.png)

**初阶 · Beginner**　做一本离线观鸟手账。以登录与通知为例，用两句话对比“授权 / 身份验证”。哪一处体现授权？

Build an offline birding log. Contrast “Authorization / Authentication” in sign-in and alerts in two sentences. Point to authorization.

**中阶 · Intermediate**　为登录与通知做一份通知撤回测试。把[我的材料]按“授权 / 身份验证”分列，标出需要同时考虑两者的地方。

Produce this evidence for sign-in and alerts — opt-out test. Sort [my material] under “Authorization / Authentication”. Flag a decision that needs both.

**高阶 · Advanced**　作为移动开发工程师复核[我的通知撤回测试]。如果把“授权 / 身份验证”混用，哪项判断会变？用一个边界例、一项可观察证据解释授权的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my opt-out test]. Which decision changes if “Authorization / Authentication” are confused? Give a borderline case, an observable test for authorization and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　授权 / 身份验证。核实身份之后仍要检查所请求动作的权限。

Authorization / Authentication. A verified identity still needs permission for a requested action.

[↑ 62.15](#62-15) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="62-16"></a>

## 62.16　本地化与无障碍 · Localization and access

**本节交付 · Deliverable**　英文大字体截屏 · large-text screenshot

[国际化 · Internationalisation](#t61-29) · [本地化 · Localization](#25-10) · [对比度 · Contrast ratio](#56-07) · [标签结构 · Tagged structure](#56-08) · [短句改写 · Short sentence rewrite](#56-09)

<a id="t61-29"></a>

### 国际化 · Internationalisation

[62.16　本地化与无障碍 · Localization and access](project-62.md#s16)　·　`T61.29`

让同一功能能切换语言和地区格式。<br>
Design for different languages and locales.

![国际化 · Internationalisation](figures/px-61-29.png)

日期值 → 地区 → 本地格式 · Date → Locale → Display

**初阶 · Beginner**　做一本离线观鸟手账。用“日期值 → 地区 → 本地格式”演示国际化，让我指出在哪一步可以看出效果。

Build an offline birding log. Show internationalisation with “Date → Locale → Display”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对本地化与无障碍，把“日期值 → 地区 → 本地格式”换成[我的材料]里的例子。保留国际化的关键关系，做出英文大字体截屏并标一处可能失败的地方。

For localization and access, adapt “Date → Locale → Display” to [my material]. Show how internationalisation works in the new case. Produce this evidence — large-text screenshot. Mark one possible failure.

**高阶 · Advanced**　作为移动开发工程师，审查[我的英文大字体截屏]中的国际化。已知“文字和日期格式要能独立调整”。固定同一时刻，比较中英日期、时区和排序，保留原始值。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mobile developer, review internationalisation in [my large-text screenshot]. Use this criterion — Text and date formats need independent checks. Keep one instant and compare locale, zone and sorting while retaining the source value. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　文字和日期格式要能独立调整。

Text and date formats need independent checks.

[↑ 62.16](#62-16) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="25-10"></a>

### 本地化 · Localization

[62.16　本地化与无障碍 · Localization and access](project-62.md#s16)　·　`25.10`

让产品适应目标市场习惯的调整。<br>
Adapting content to local conventions.

![本地化 · Localization](figures/25-10.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“本地化与无障碍”这一步，用一个小例子说明本地化。指出我能在成品中找到的线索。

Build an offline birding log. Show localization in a small example for localization and access. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出英文大字体截屏，标出本地化的依据。原练习是“对照英美日期习惯改写邀请函，用月份全称消除歧义”。写出迁移到本地化与无障碍时必须改动的一个假设。

Use [my inputs] to produce this evidence — large-text screenshot. Mark an example of localization. Compare with the reference exercise “Adapt an invitation to UK and US date conventions and spell out the month to avoid ambiguity”. Which assumption changes for localization and access?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的英文大字体截屏]。按“让产品适应目标市场习惯的调整”判断本地化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my large-text screenshot] for localization. Apply this definition — Adapting content to local conventions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　照搬源文格式会造成误解和使用障碍。

Copying source formats causes confusion and usability issues.

[↑ 62.16](#62-16) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-07"></a>

### 对比度 · Contrast ratio

[62.16　本地化与无障碍 · Localization and access](project-62.md#s16)　·　`56.07`

依据两种颜色的相对亮度计算的比值。<br>
Ratio computed from the relative luminances of two colors.

![对比度 · Contrast ratio](figures/56-07.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“本地化与无障碍”这一步，用一个小例子说明对比度。指出我能在成品中找到的线索。

Build an offline birding log. Show contrast ratio in a small example for localization and access. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出英文大字体截屏，标出对比度的依据。原练习是“比较同一背景上两种文字颜色，记录实测比值”。写出迁移到本地化与无障碍时必须改动的一个假设。

Use [my inputs] to produce this evidence — large-text screenshot. Mark an example of contrast ratio. Compare with the reference exercise “Compare two text colors on one background and record measured ratios”. Which assumption changes for localization and access?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的英文大字体截屏]。按“依据两种颜色的相对亮度计算的比值”判断对比度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my large-text screenshot] for contrast ratio. Apply this definition — Ratio computed from the relative luminances of two colors. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　低对比让弱视者费力辨认。

Low contrast strains low-vision readers.

[↑ 62.16](#62-16) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-08"></a>

### 标签结构 · Tagged structure

[62.16　本地化与无障碍 · Localization and access](project-62.md#s16)　·　`56.08`

PDF 里的语义层级标记。<br>
Semantic hierarchy marks inside a PDF.

![标签结构 · Tagged structure](figures/56-08.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“本地化与无障碍”这一步，用一个小例子说明标签结构。指出我能在成品中找到的线索。

Build an offline birding log. Show tagged structure in a small example for localization and access. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出英文大字体截屏，标出标签结构的依据。原练习是“导出时保留标题与列表标签”。写出迁移到本地化与无障碍时必须改动的一个假设。

Use [my inputs] to produce this evidence — large-text screenshot. Mark an example of tagged structure. Compare with the reference exercise “Keep heading and list tags during export”. Which assumption changes for localization and access?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的英文大字体截屏]。按“PDF 里的语义层级标记”判断标签结构是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my large-text screenshot] for tagged structure. Apply this definition — Semantic hierarchy marks inside a PDF. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　无标签文件会被读成乱序文本。

Untagged files read as disordered text.

[↑ 62.16](#62-16) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-09"></a>

### 短句改写 · Short sentence rewrite

[62.16　本地化与无障碍 · Localization and access](project-62.md#s16)　·　`56.09`

把长句拆成简单句。<br>
Breaking long sentences into simple ones.

![短句改写 · Short sentence rewrite](figures/56-09.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“本地化与无障碍”这一步，用一个小例子说明短句改写。指出我能在成品中找到的线索。

Build an offline birding log. Show short sentence rewrite in a small example for localization and access. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出英文大字体截屏，标出短句改写的依据。原练习是“把复合从句改成两个短句”。写出迁移到本地化与无障碍时必须改动的一个假设。

Use [my inputs] to produce this evidence — large-text screenshot. Mark an example of short sentence rewrite. Compare with the reference exercise “Turn the compound clause into two short sentences”. Which assumption changes for localization and access?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的英文大字体截屏]。按“把长句拆成简单句”判断短句改写是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my large-text screenshot] for short sentence rewrite. Apply this definition — Breaking long sentences into simple ones. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　长句增加工作记忆负担。

Long sentences overload working memory.

[↑ 62.16](#62-16) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="62-17"></a>

## 62.17　电量与性能 · Battery and performance

**本节交付 · Deliverable**　待机资源记录 · idle resource log

[时间复杂度 · Time complexity](#06-02) · [节流 · Throttle](#x06-3b) · [空间复杂度 · Space complexity](#o16-72)

<a id="06-02"></a>

### 时间复杂度 · Time complexity

[62.17　电量与性能 · Battery and performance](project-62.md#s17)　·　`06.02`

输入规模增长时运行步数的增长趋势。<br>
How operation count grows with input size.

![时间复杂度 · Time complexity](figures/06-02.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“电量与性能”这一步，用一个小例子说明时间复杂度。指出我能在成品中找到的线索。

Build an offline birding log. Show time complexity in a small example for battery and performance. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出待机资源记录，标出时间复杂度的依据。原练习是“分别统计输入翻倍后两种实现的主要操作次数，解释增长阶”。写出迁移到电量与性能时必须改动的一个假设。

Use [my inputs] to produce this evidence — idle resource log. Mark an example of time complexity. Compare with the reference exercise “Count dominant operations when input doubles in two implementations and explain the growth order”. Which assumption changes for battery and performance?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的待机资源记录]。按“输入规模增长时运行步数的增长趋势”判断时间复杂度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my idle resource log] for time complexity. Apply this definition — How operation count grows with input size. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看常数忽略阶数会在大数据量下误判性能。

Ignoring growth class misjudges performance at scale.

[↑ 62.17](#62-17) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="x06-3b"></a>

### 节流 · Throttle

[62.17　电量与性能 · Battery and performance](project-62.md#s17)　·　`x06-3b`

固定时间间隔内最多执行一次。<br>
At most one execution per fixed interval.

![节流 · Throttle](figures/x06-3b.png)

**初阶 · Beginner**　做一本离线观鸟手账。以电量与性能为例，用两句话对比“节流 / 尾沿防抖”。哪一处体现节流？

Build an offline birding log. Contrast “Throttle / Trailing debounce” in battery and performance in two sentences. Point to throttle.

**中阶 · Intermediate**　为电量与性能做一份待机资源记录。把[我的材料]按“节流 / 尾沿防抖”分列，标出需要同时考虑两者的地方。

Produce this evidence for battery and performance — idle resource log. Sort [my material] under “Throttle / Trailing debounce”. Flag a decision that needs both.

**高阶 · Advanced**　作为移动开发工程师复核[我的待机资源记录]。如果把“节流 / 尾沿防抖”混用，哪项判断会变？用一个边界例、一项可观察证据解释节流的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my idle resource log]. Which decision changes if “Throttle / Trailing debounce” are confused? Give a borderline case, an observable test for throttle and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　节流 / 尾沿防抖。搜索框等待停顿，滚动反馈则可能需要持续更新。

Throttle / Trailing debounce. Search can wait for a pause while scrolling may need ongoing feedback.

[↑ 62.17](#62-17) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-72"></a>

### 空间复杂度 · Space complexity

[62.17　电量与性能 · Battery and performance](project-62.md#s17)　·　`o16.72`

输入变大时内存需求的趋势。<br>
How memory scales with input.

![空间复杂度 · Space complexity](../06-编程与数据/16-小工具开发/figures/16-72.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「空间复杂度」，比较整文件与分块读取。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Space complexity”. Compare whole and chunked reading. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“电量与性能”这一步，用一个小例子说明空间复杂度。指出我能在成品中找到的线索。

Build an offline birding log. Show space complexity in a small example for battery and performance. Name a clue I can find in the result.

**中阶 · Intermediate**　把“输入变大时内存需求的趋势”用在[我的待机资源记录]里。给出运用空间复杂度之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my idle resource log] — How memory scales with input. Show before and after versions for space complexity. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的待机资源记录]。按“输入变大时内存需求的趋势”判断空间复杂度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my idle resource log] for space complexity. Apply this definition — How memory scales with input. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 大文件可能挤占内存。

In the illustrated case — Large files strain memory.

[↑ 62.17](#62-17) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="62-18"></a>

## 62.18　单元与用户测试 · Automated and user tests

**本节交付 · Deliverable**　重复保存测试用例 · duplicate-save test

[测试用例 · Test case](#o16-27) · [单元测试 · Unit test](#o16-66) · [集成测试 · Integration test](#o16-67) · [端到端测试 · End-to-end test](#o16-68) · [测试替身 · Test double](#o16-69) · [任务完成率 · Task success rate](#37-13)

<a id="o16-27"></a>

### 测试用例 · Test case

[62.18　单元与用户测试 · Automated and user tests](project-62.md#s18)　·　`o16.27`

一组前提、操作、输入和预期结果。<br>
A set of conditions, actions, inputs and expected results.

![测试用例 · Test case](../06-编程与数据/16-小工具开发/figures/16-27.png)

图例练习 · Illustration exercise<br>
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。 列三个功能测试。覆盖全空、奇数行和同名，分别列输入输出。<br>
Build an offline web grouper. Take one name per line, skip blanks and alternate between two groups. Keep duplicates. List three functional tests. Cover all blanks, odd counts and duplicates with expected outputs.

**初阶 · Beginner**　做一本离线观鸟手账。在“单元与用户测试”这一步，用一个小例子说明测试用例。指出我能在成品中找到的线索。

Build an offline birding log. Show test case in a small example for automated and user tests. Name a clue I can find in the result.

**中阶 · Intermediate**　把“一组前提、操作、输入和预期结果”用在[我的重复保存测试用例]里。给出运用测试用例之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duplicate-save test] — A set of conditions, actions, inputs and expected results. Show before and after versions for test case. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的重复保存测试用例]。按“一组前提、操作、输入和预期结果”判断测试用例是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my duplicate-save test] for test case. Apply this definition — A set of conditions, actions, inputs and expected results. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 只有明确预期才能判断行为有没有变。

In the illustrated case — Explicit expectations expose changed behavior.

[↑ 62.18](#62-18) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-66"></a>

### 单元测试 · Unit test

[62.18　单元与用户测试 · Automated and user tests](project-62.md#s18)　·　`o16.66`

独立验证小模块。<br>
Test of one component.

![单元测试 · Unit test](../06-编程与数据/16-小工具开发/figures/16-66.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「单元测试」，单测结果选择逻辑。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Unit test”. Isolate result-selection logic. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“单元与用户测试”这一步，用一个小例子说明单元测试。指出我能在成品中找到的线索。

Build an offline birding log. Show unit test in a small example for automated and user tests. Name a clue I can find in the result.

**中阶 · Intermediate**　把“独立验证小模块”用在[我的重复保存测试用例]里。给出运用单元测试之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duplicate-save test] — Test of one component. Show before and after versions for unit test. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的重复保存测试用例]。按“独立验证小模块”判断单元测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my duplicate-save test] for unit test. Apply this definition — Test of one component. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 失败容易定位。

In the illustrated case — Localizes faults.

[↑ 62.18](#62-18) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-67"></a>

### 集成测试 · Integration test

[62.18　单元与用户测试 · Automated and user tests](project-62.md#s18)　·　`o16.67`

验证多个部件协作。<br>
Check component interaction.

![集成测试 · Integration test](../06-编程与数据/16-小工具开发/figures/16-67.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「集成测试」，联测选择与预览。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Integration test”. Test picker with preview. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“单元与用户测试”这一步，用一个小例子说明集成测试。指出我能在成品中找到的线索。

Build an offline birding log. Show integration test in a small example for automated and user tests. Name a clue I can find in the result.

**中阶 · Intermediate**　把“验证多个部件协作”用在[我的重复保存测试用例]里。给出运用集成测试之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duplicate-save test] — Check component interaction. Show before and after versions for integration test. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的重复保存测试用例]。按“验证多个部件协作”判断集成测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my duplicate-save test] for integration test. Apply this definition — Check component interaction. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 接口处容易错配。

In the illustrated case — Interfaces can disagree.

[↑ 62.18](#62-18) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-68"></a>

### 端到端测试 · End-to-end test

[62.18　单元与用户测试 · Automated and user tests](project-62.md#s18)　·　`o16.68`

从用户操作到最终结果。<br>
Full user journey test.

![端到端测试 · End-to-end test](../06-编程与数据/16-小工具开发/figures/16-68.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「端到端测试」，验证最后显示文件名。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “End-to-end test”. Check last visible filename. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“单元与用户测试”这一步，用一个小例子说明端到端测试。指出我能在成品中找到的线索。

Build an offline birding log. Show end-to-end test in a small example for automated and user tests. Name a clue I can find in the result.

**中阶 · Intermediate**　把“从用户操作到最终结果”用在[我的重复保存测试用例]里。给出运用端到端测试之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duplicate-save test] — Full user journey test. Show before and after versions for end-to-end test. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的重复保存测试用例]。按“从用户操作到最终结果”判断端到端测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my duplicate-save test] for end-to-end test. Apply this definition — Full user journey test. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 内部通过仍可能显示错。

In the illustrated case — Internal success can misrender.

[↑ 62.18](#62-18) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-69"></a>

### 测试替身 · Test double

[62.18　单元与用户测试 · Automated and user tests](project-62.md#s18)　·　`o16.69`

在测试中代替真实依赖。<br>
Substitute for a dependency.

![测试替身 · Test double](../06-编程与数据/16-小工具开发/figures/16-69.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「测试替身」，用可控读取器。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Test double”. Use a controllable reader. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“单元与用户测试”这一步，用一个小例子说明测试替身。指出我能在成品中找到的线索。

Build an offline birding log. Show test double in a small example for automated and user tests. Name a clue I can find in the result.

**中阶 · Intermediate**　把“在测试中代替真实依赖”用在[我的重复保存测试用例]里。给出运用测试替身之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duplicate-save test] — Substitute for a dependency. Show before and after versions for test double. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的重复保存测试用例]。按“在测试中代替真实依赖”判断测试替身是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my duplicate-save test] for test double. Apply this definition — Substitute for a dependency. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 稳定重现时序。

In the illustrated case — Makes timing repeatable.

[↑ 62.18](#62-18) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-13"></a>

### 任务完成率 · Task success rate

[62.18　单元与用户测试 · Automated and user tests](project-62.md#s18)　·　`37.13`

受试者在规定时间内正确完成任务的比例。<br>
Share of participants who complete the task correctly within time.

![任务完成率 · Task success rate](figures/37-13.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“单元与用户测试”这一步，用一个小例子说明任务完成率。指出我能在成品中找到的线索。

Build an offline birding log. Show task success rate in a small example for automated and user tests. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出重复保存测试用例，标出任务完成率的依据。原练习是“让十位新用户独立完成预约并记录卡点”。写出迁移到单元与用户测试时必须改动的一个假设。

Use [my inputs] to produce this evidence — duplicate-save test. Mark an example of task success rate. Compare with the reference exercise “Have ten new users book independently and log where they stall”. Which assumption changes for automated and user tests?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的重复保存测试用例]。按“受试者在规定时间内正确完成任务的比例”判断任务完成率是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my duplicate-save test] for task success rate. Apply this definition — Share of participants who complete the task correctly within time. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看美观评分会忽略真正阻碍使用的步骤。

Judging aesthetics alone ignores steps that actually block use.

[↑ 62.18](#62-18) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="62-19"></a>

## 62.19　故障定位 · Crash triage

**本节交付 · Deliverable**　崩溃复现脚本 · crash reproduction

[崩溃报告 · Crash report](#t62-09) · [实际行为 · Actual behavior](#o17-4) · [调用栈 · Call stack](#o17-5) · [最小可复现示例 · Minimal reproducible example · MRE](#o17-6) · [回归测试 · Regression testing](#o17-9) · [复现步骤 · Steps to reproduce](#o17-10) · [堆栈回溯 · Traceback](#o17-12) · [结构化日志 · Structured logging](#o17-62) · [偶发失败 · Flaky test](#o17-68)

<a id="t62-09"></a>

### 崩溃报告 · Crash report

[62.19　故障定位 · Crash triage](project-62.md#s19)　·　`T62.09`

记录异常终止时的环境和调用位置。<br>
Capture context and stack at unexpected termination.

![崩溃报告 · Crash report](figures/px-62-09.png)

版本 → 异常 → 定位 · v2 → Crash → Frame

**初阶 · Beginner**　做一本离线观鸟手账。用“版本 → 异常 → 定位”演示崩溃报告，让我指出在哪一步可以看出效果。

Build an offline birding log. Show crash report with “v2 → Crash → Frame”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对故障定位，把“版本 → 异常 → 定位”换成[我的材料]里的例子。保留崩溃报告的关键关系，做出崩溃复现脚本并标一处可能失败的地方。

For crash triage, adapt “v2 → Crash → Frame” to [my material]. Show how crash report works in the new case. Produce this evidence — crash reproduction. Mark one possible failure.

**高阶 · Advanced**　作为移动开发工程师，审查[我的崩溃复现脚本]中的崩溃报告。已知“相似症状需要按版本区分”。按版本与操作路径聚合异常，去掉位置原文。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mobile developer, review crash report in [my crash reproduction]. Use this criterion — Separate similar failures by version. Group failures by version and path while removing location text. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　相似症状需要按版本区分。

Separate similar failures by version.

[↑ 62.19](#62-19) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-4"></a>

### 实际行为 · Actual behavior

[62.19　故障定位 · Crash triage](project-62.md#s19)　·　`o17.4`

指定输入下真正观察到的结果。<br>
What was observed for a given input.

![实际行为 · Actual behavior](../06-编程与数据/17-报错排查/figures/17-04.png)

图例练习 · Illustration exercise<br>
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读， 07/04/2026报格式错误。 写一条报错工单。分列原始字符串、期望格式与失败阶段。<br>
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026 fails. Draft a bug ticket. Record raw token, expected format and failure stage.

**初阶 · Beginner**　做一本离线观鸟手账。在“故障定位”这一步，用一个小例子说明实际行为。指出我能在成品中找到的线索。

Build an offline birding log. Show actual behavior in a small example for crash triage. Name a clue I can find in the result.

**中阶 · Intermediate**　把“指定输入下真正观察到的结果”用在[我的崩溃复现脚本]里。给出运用实际行为之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my crash reproduction] — What was observed for a given input. Show before and after versions for actual behavior. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的崩溃复现脚本]。按“指定输入下真正观察到的结果”判断实际行为是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my crash reproduction] for actual behavior. Apply this definition — What was observed for a given input. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 用户看到日期不代表程序收到同样字符串。日期解析成功也可能写错月份。

In the illustrated case — Displayed dates may differ from input. Parsing may silently swap month and day.

[↑ 62.19](#62-19) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-5"></a>

### 调用栈 · Call stack

[62.19　故障定位 · Crash triage](project-62.md#s19)　·　`o17.5`

当前操作所经过的嵌套函数调用。<br>
The nested calls leading to the current operation.

![调用栈 · Call stack](../06-编程与数据/17-报错排查/figures/17-05.png)

图例练习 · Illustration exercise<br>
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读， 07/04/2026报格式错误。 说明该找哪一行。没有堆栈就要最小片段，区分调用点和抛错点。<br>
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026 fails. Explain which frame matters. Request a minimal trace if missing and distinguish caller from throw site.

**初阶 · Beginner**　做一本离线观鸟手账。在“故障定位”这一步，用一个小例子说明调用栈。指出我能在成品中找到的线索。

Build an offline birding log. Show call stack in a small example for crash triage. Name a clue I can find in the result.

**中阶 · Intermediate**　把“当前操作所经过的嵌套函数调用”用在[我的崩溃复现脚本]里。给出运用调用栈之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my crash reproduction] — The nested calls leading to the current operation. Show before and after versions for call stack. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的崩溃复现脚本]。按“当前操作所经过的嵌套函数调用”判断调用栈是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my crash reproduction] for call stack. Apply this definition — The nested calls leading to the current operation. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 库函数抛错可能源自上游格式。日期解析成功也可能写错月份。

In the illustrated case — Library failures can originate upstream. Parsing may silently swap month and day.

[↑ 62.19](#62-19) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-6"></a>

### 最小可复现示例 · Minimal reproducible example · MRE

[62.19　故障定位 · Crash triage](project-62.md#s19)　·　`o17.6`

仍能稳定触发同一问题的精简样例。<br>
A reduced example that still triggers the issue.

![最小可复现示例 · Minimal reproducible example · MRE](../06-编程与数据/17-报错排查/figures/17-06.png)

图例练习 · Illustration exercise<br>
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读， 07/04/2026报格式错误。 设计两轮测试。先只换分隔符，再只换字段顺序。<br>
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026 fails. Design two test rounds. Vary delimiter then order separately.

**初阶 · Beginner**　做一本离线观鸟手账。在“故障定位”这一步，用一个小例子说明最小可复现示例。指出我能在成品中找到的线索。

Build an offline birding log. Show minimal reproducible example · MRE in a small example for crash triage. Name a clue I can find in the result.

**中阶 · Intermediate**　把“仍能稳定触发同一问题的精简样例”用在[我的崩溃复现脚本]里。给出运用最小可复现示例之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my crash reproduction] — A reduced example that still triggers the issue. Show before and after versions for minimal reproducible example · MRE. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的崩溃复现脚本]。按“仍能稳定触发同一问题的精简样例”判断最小可复现示例是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my crash reproduction] for minimal reproducible example · MRE. Apply this definition — A reduced example that still triggers the issue. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 原例同时改变了两个因素。日期解析成功也可能写错月份。

In the illustrated case — The original changes two variables. Parsing may silently swap month and day.

[↑ 62.19](#62-19) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-9"></a>

### 回归测试 · Regression testing

[62.19　故障定位 · Crash triage](project-62.md#s19)　·　`o17.9`

改动后复查已有行为是否仍然正确。<br>
Recheck existing behavior after a change.

![回归测试 · Regression testing](../06-编程与数据/17-报错排查/figures/17-09.png)

图例练习 · Illustration exercise<br>
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读， 07/04/2026报格式错误。 覆盖闰年和非法日期。用2024与2025年2月29日区分格式和日历合法性。<br>
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026 fails. Cover leap and invalid dates. Compare February 29 in 2024 and 2025 for shape versus validity.

**初阶 · Beginner**　做一本离线观鸟手账。在“故障定位”这一步，用一个小例子说明回归测试。指出我能在成品中找到的线索。

Build an offline birding log. Show regression testing in a small example for crash triage. Name a clue I can find in the result.

**中阶 · Intermediate**　把“改动后复查已有行为是否仍然正确”用在[我的崩溃复现脚本]里。给出运用回归测试之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my crash reproduction] — Recheck existing behavior after a change. Show before and after versions for regression testing. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的崩溃复现脚本]。按“改动后复查已有行为是否仍然正确”判断回归测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my crash reproduction] for regression testing. Apply this definition — Recheck existing behavior after a change. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 格式匹配不代表日期存在。日期解析成功也可能写错月份。

In the illustrated case — A valid pattern may be an impossible date. Parsing may silently swap month and day.

[↑ 62.19](#62-19) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-10"></a>

### 复现步骤 · Steps to reproduce

[62.19　故障定位 · Crash triage](project-62.md#s19)　·　`o17.10`

他人从初始状态重现现象的操作顺序。<br>
Actions that recreate the behavior from a known state.

![复现步骤 · Steps to reproduce](../06-编程与数据/17-报错排查/figures/17-10.png)

图例练习 · Illustration exercise<br>
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读， 07/04/2026报格式错误。 总结排查结果。分别记录已知复现、候选改动和未跑用例。<br>
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026 fails. Summarize findings. Separate known report, proposed patch and unrun tests.

**初阶 · Beginner**　做一本离线观鸟手账。在“故障定位”这一步，用一个小例子说明复现步骤。指出我能在成品中找到的线索。

Build an offline birding log. Show steps to reproduce in a small example for crash triage. Name a clue I can find in the result.

**中阶 · Intermediate**　把“他人从初始状态重现现象的操作顺序”用在[我的崩溃复现脚本]里。给出运用复现步骤之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my crash reproduction] — Actions that recreate the behavior from a known state. Show before and after versions for steps to reproduce. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的崩溃复现脚本]。按“他人从初始状态重现现象的操作顺序”判断复现步骤是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my crash reproduction] for steps to reproduce. Apply this definition — Actions that recreate the behavior from a known state. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 接手者要知道还不能宣告什么？日期解析成功也可能写错月份。

In the illustrated case — A maintainer needs unresolved limits. Parsing may silently swap month and day.

[↑ 62.19](#62-19) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-12"></a>

### 堆栈回溯 · Traceback

[62.19　故障定位 · Crash triage](project-62.md#s19)　·　`o17.12`

异常发生时记录下来的调用路径。<br>
A recorded path of calls leading to an exception.

![堆栈回溯 · Traceback](../06-编程与数据/17-报错排查/figures/17-12.png)

图例练习 · Illustration exercise<br>
原任务 Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。 从脚本目录启动能运行， 从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。 参考片段 保留 run.py 中 open 的那行、异常类型和 data.csv， 用户目录可换成代称。 按以下新条件处理 若错误来自另一个配置文件，应优先检查哪条调用？ 优先找堆栈里实际失败的读操作，未知路径用别名。<br>
Original task — In Python, run.py uses open("data.csv") for a file beside the script. It works from the script folder but running python3 demo/run.py from its parent raises FileNotFoundError. Reference — Retain the call, exception and data.csv. Replace the personal folder with a placeholder. Apply this change — What if the exception names a configuration file? Prioritize the failing read and use aliases for private paths.

**初阶 · Beginner**　做一本离线观鸟手账。在“故障定位”这一步，用一个小例子说明堆栈回溯。指出我能在成品中找到的线索。

Build an offline birding log. Show traceback in a small example for crash triage. Name a clue I can find in the result.

**中阶 · Intermediate**　把“异常发生时记录下来的调用路径”用在[我的崩溃复现脚本]里。给出运用堆栈回溯之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my crash reproduction] — A recorded path of calls leading to an exception. Show before and after versions for traceback. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的崩溃复现脚本]。按“异常发生时记录下来的调用路径”判断堆栈回溯是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my crash reproduction] for traceback. Apply this definition — A recorded path of calls leading to an exception. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 一次运行可以先后读取多个文件。堆栈指向哪个读操作，第一轮检查就围绕那次调用。

In the illustrated case — A run may open several files. Follow the failing read in the traceback to focus the first check on the relevant call.

[↑ 62.19](#62-19) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-62"></a>

### 结构化日志 · Structured logging

[62.19　故障定位 · Crash triage](project-62.md#s19)　·　`o17.62`

固定字段的事件记录。<br>
Events with stable fields.

![结构化日志 · Structured logging](../06-编程与数据/17-报错排查/figures/17-62.png)

图例练习 · Illustration exercise<br>
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 围绕「结构化日志」，只记行号和状态。展示关键一步和预期结果。<br>
Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Focus on “Structured logging”. Log row ID and status only. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“故障定位”这一步，用一个小例子说明结构化日志。指出我能在成品中找到的线索。

Build an offline birding log. Show structured logging in a small example for crash triage. Name a clue I can find in the result.

**中阶 · Intermediate**　把“固定字段的事件记录”用在[我的崩溃复现脚本]里。给出运用结构化日志之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my crash reproduction] — Events with stable fields. Show before and after versions for structured logging. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的崩溃复现脚本]。按“固定字段的事件记录”判断结构化日志是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my crash reproduction] for structured logging. Apply this definition — Events with stable fields. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 可筛查且少暴露内容。

In the illustrated case — Enables filtering with less exposure.

[↑ 62.19](#62-19) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-68"></a>

### 偶发失败 · Flaky test

[62.19　故障定位 · Crash triage](project-62.md#s19)　·　`o17.68`

同一版本结果不稳定。<br>
Inconsistent outcome without code changes.

![偶发失败 · Flaky test](../06-编程与数据/17-报错排查/figures/17-68.png)

图例练习 · Illustration exercise<br>
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「偶发失败」， 记录重复运行结果。展示关键一步和预期结果。<br>
A local export test passes alone but sometimes fails in the suite using a shared temp name. Focus on “Flaky test”. Repeat and log outcomes. Show the key step and its result.

**初阶 · Beginner**　做一本离线观鸟手账。在“故障定位”这一步，用一个小例子说明偶发失败。指出我能在成品中找到的线索。

Build an offline birding log. Show flaky test in a small example for crash triage. Name a clue I can find in the result.

**中阶 · Intermediate**　把“同一版本结果不稳定”用在[我的崩溃复现脚本]里。给出运用偶发失败之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my crash reproduction] — Inconsistent outcome without code changes. Show before and after versions for flaky test. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的崩溃复现脚本]。按“同一版本结果不稳定”判断偶发失败是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my crash reproduction] for flaky test. Apply this definition — Inconsistent outcome without code changes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 一次通过不足以结案。

In the illustrated case — One pass cannot close the issue.

[↑ 62.19](#62-19) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="62-20"></a>

## 62.20　测试包与上架准备 · Beta and submission

**本节交付 · Deliverable**　测试版说明 · beta notes

[应用签名 · App signing](#t62-08) · [语义化版本 · Semantic versioning](#06-13) · [变更日志 · Changelog](#05-14) · [验收标准 · Acceptance criteria](#21-12)

<a id="t62-08"></a>

### 应用签名 · App signing

[62.20　测试包与上架准备 · Beta and submission](project-62.md#s20)　·　`T62.08`

把可安装包与发布身份关联。<br>
Bind a distributable build to a publisher identity.

![应用签名 · App signing](figures/px-62-08.png)

构建 → 签名 → 分发 · Build → Sign → Release

**初阶 · Beginner**　做一本离线观鸟手账。用“构建 → 签名 → 分发”演示应用签名，让我指出在哪一步可以看出效果。

Build an offline birding log. Show app signing with “Build → Sign → Release”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对测试包与上架准备，把“构建 → 签名 → 分发”换成[我的材料]里的例子。保留应用签名的关键关系，做出测试版说明并标一处可能失败的地方。

For beta and submission, adapt “Build → Sign → Release” to [my material]. Show how app signing works in the new case. Produce this evidence — beta notes. Mark one possible failure.

**高阶 · Advanced**　作为移动开发工程师，审查[我的测试版说明]中的应用签名。已知“交付要核实版本与发布身份匹配”。核对测试构建的应用标识、签发主体和分发渠道。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mobile developer, review app signing in [my beta notes]. Use this criterion — Match the release version and identity. Reconcile app ID, signer and distribution channel for a beta. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　交付要核实版本与发布身份匹配。

Match the release version and identity.

[↑ 62.20](#62-20) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-13"></a>

### 语义化版本 · Semantic versioning

[62.20　测试包与上架准备 · Beta and submission](project-62.md#s20)　·　`06.13`

主.次.补丁三段表达兼容变更级别。<br>
Major.minor.patch encoding compatibility change level.

![语义化版本 · Semantic versioning](figures/06-13.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“测试包与上架准备”这一步，用一个小例子说明语义化版本。指出我能在成品中找到的线索。

Build an offline birding log. Show semantic versioning in a small example for beta and submission. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出测试版说明，标出语义化版本的依据。原练习是“破坏 API 时升主版本号并更新 CHANGELOG”。写出迁移到测试包与上架准备时必须改动的一个假设。

Use [my inputs] to produce this evidence — beta notes. Mark an example of semantic versioning. Compare with the reference exercise “Bump major version and update CHANGELOG on breaking API”. Which assumption changes for beta and submission?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的测试版说明]。按“主.次.补丁三段表达兼容变更级别”判断语义化版本是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my beta notes] for semantic versioning. Apply this definition — Major.minor.patch encoding compatibility change level. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　版本号不升会让下游误以为可以无缝升级。

Unbumped versions mislead downstream into seamless upgrade.

[↑ 62.20](#62-20) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-14"></a>

### 变更日志 · Changelog

[62.20　测试包与上架准备 · Beta and submission](project-62.md#s20)　·　`05.14`

每次版本更新对用户可见的改动说明。<br>
User-visible change notes for each release.

![变更日志 · Changelog](figures/05-14.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“测试包与上架准备”这一步，用一个小例子说明变更日志。指出我能在成品中找到的线索。

Build an offline birding log. Show changelog in a small example for beta and submission. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出测试版说明，标出变更日志的依据。原练习是“在应用商店更新页列出新增与修复项”。写出迁移到测试包与上架准备时必须改动的一个假设。

Use [my inputs] to produce this evidence — beta notes. Mark an example of changelog. Compare with the reference exercise “List new and fixed items on the store update page”. Which assumption changes for beta and submission?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的测试版说明]。按“每次版本更新对用户可见的改动说明”判断变更日志是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my beta notes] for changelog. Apply this definition — User-visible change notes for each release. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　用户不知道改了什么就不会重新打开。

Users who see no changes won’t reopen the app.

[↑ 62.20](#62-20) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="21-12"></a>

### 验收标准 · Acceptance criteria

[62.20　测试包与上架准备 · Beta and submission](project-62.md#s20)　·　`21.12`

交付物必须满足的可验证条件清单。<br>
Verifiable conditions a deliverable must meet.

![验收标准 · Acceptance criteria](figures/21-12.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“测试包与上架准备”这一步，用一个小例子说明验收标准。指出我能在成品中找到的线索。

Build an offline birding log. Show acceptance criteria in a small example for beta and submission. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出测试版说明，标出验收标准的依据。原练习是“在合同附件里逐条写明可测试的指标”。写出迁移到测试包与上架准备时必须改动的一个假设。

Use [my inputs] to produce this evidence — beta notes. Mark an example of acceptance criteria. Compare with the reference exercise “Write testable metrics as contract annex items”. Which assumption changes for beta and submission?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的测试版说明]。按“交付物必须满足的可验证条件清单”判断验收标准是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my beta notes] for acceptance criteria. Apply this definition — Verifiable conditions a deliverable must meet. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　模糊的验收描述会在付款时引发争议。

Vague acceptance language invites payment disputes later.

[↑ 62.20](#62-20) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="62-21"></a>

## 62.21　升级、迁移与支持 · Upgrades and support

**本节交付 · Deliverable**　跨版本数据核对 · upgrade reconciliation

[数据迁移 · Schema migration](#t61-24) · [迁移窗口 · Migration window](#05-17) · [回滚 · Rollback](#o17-27) · [工单优先级 · Ticket priority](#33-11) · [升级路径 · Escalation path](#33-12)

<a id="t61-24"></a>

### 数据迁移 · Schema migration

[62.21　升级、迁移与支持 · Upgrades and support](project-62.md#s21)　·　`T61.24`

按版本逐步改变数据结构。<br>
Change a data structure in versioned steps.

![数据迁移 · Schema migration](figures/px-61-24.png)

旧表 → 补语言列 → 新表 · v1 → Locale → v2

**初阶 · Beginner**　做一本离线观鸟手账。用“旧表 → 补语言列 → 新表”演示数据迁移，让我指出在哪一步可以看出效果。

Build an offline birding log. Show schema migration with “v1 → Locale → v2”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对升级、迁移与支持，把“旧表 → 补语言列 → 新表”换成[我的材料]里的例子。保留数据迁移的关键关系，做出跨版本数据核对并标一处可能失败的地方。

For upgrades and support, adapt “v1 → Locale → v2” to [my material]. Show how schema migration works in the new case. Produce this evidence — upgrade reconciliation. Mark one possible failure.

**高阶 · Advanced**　作为移动开发工程师，审查[我的跨版本数据核对]中的数据迁移。已知“旧记录也要有可解释的默认值”。给旧记录补充语言字段，列出迁移前后条数与缺译处理。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mobile developer, review schema migration in [my upgrade reconciliation]. Use this criterion — Old rows need a meaningful default. Add a language field to legacy rows. Reconcile counts and handle missing translations. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　旧记录也要有可解释的默认值。

Old rows need a meaningful default.

[↑ 62.21](#62-21) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-17"></a>

### 迁移窗口 · Migration window

[62.21　升级、迁移与支持 · Upgrades and support](project-62.md#s21)　·　`05.17`

旧产品停止服务前给用户搬家的时间段。<br>
The period before sunset when users can move data.

![迁移窗口 · Migration window](figures/05-17.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“升级、迁移与支持”这一步，用一个小例子说明迁移窗口。指出我能在成品中找到的线索。

Build an offline birding log. Show migration window in a small example for upgrades and support. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出跨版本数据核对，标出迁移窗口的依据。原练习是“发邮件告知最后导出日期并提供模板”。写出迁移到升级、迁移与支持时必须改动的一个假设。

Use [my inputs] to produce this evidence — upgrade reconciliation. Mark an example of migration window. Compare with the reference exercise “Email the final export date and attach a template”. Which assumption changes for upgrades and support?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的跨版本数据核对]。按“旧产品停止服务前给用户搬家的时间段”判断迁移窗口是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my upgrade reconciliation] for migration window. Apply this definition — The period before sunset when users can move data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　窗口太短会让大客户数据丢失引发纠纷。

Too short a window risks data loss and client disputes.

[↑ 62.21](#62-21) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-27"></a>

### 回滚 · Rollback

[62.21　升级、迁移与支持 · Upgrades and support](project-62.md#s21)　·　`o17.27`

把改动恢复到之前可用的版本或状态。<br>
Restore a prior working state or version.

![回滚 · Rollback](../06-编程与数据/17-报错排查/figures/17-27.png)

图例练习 · Illustration exercise<br>
本地Python练习。项目里有data/list.txt， 脚本放在项目根目录， 换目录运行时读取相对路径报FileNotFoundError。 写撤销修复方案。保留单处路径变更的差异，列恢复后预期。<br>
Local Python exercise. The project contains data/list.txt and a root-level script. Reading the relative path from another directory raises FileNotFoundError. Plan a rollback. Keep the isolated path diff and specify expected behavior on reversal.

**初阶 · Beginner**　做一本离线观鸟手账。在“升级、迁移与支持”这一步，用一个小例子说明回滚。指出我能在成品中找到的线索。

Build an offline birding log. Show rollback in a small example for upgrades and support. Name a clue I can find in the result.

**中阶 · Intermediate**　把“把改动恢复到之前可用的版本或状态”用在[我的跨版本数据核对]里。给出运用回滚之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my upgrade reconciliation] — Restore a prior working state or version. Show before and after versions for rollback. Mark one change and explain how to check it.

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的跨版本数据核对]。按“把改动恢复到之前可用的版本或状态”判断回滚是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my upgrade reconciliation] for rollback. Apply this definition — Restore a prior working state or version. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 只回退相关代码能保护其他修改。

In the illustrated case — A narrow reversal preserves unrelated edits.

[↑ 62.21](#62-21) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="33-11"></a>

### 工单优先级 · Ticket priority

[62.21　升级、迁移与支持 · Upgrades and support](project-62.md#s21)　·　`33.11`

按影响范围和紧急度排定的处理顺序。<br>
Handling order set by impact and urgency.

![工单优先级 · Ticket priority](figures/33-11.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“升级、迁移与支持”这一步，用一个小例子说明工单优先级。指出我能在成品中找到的线索。

Build an offline birding log. Show ticket priority in a small example for upgrades and support. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出跨版本数据核对，标出工单优先级的依据。原练习是“先标出影响多用户的故障再分派”。写出迁移到升级、迁移与支持时必须改动的一个假设。

Use [my inputs] to produce this evidence — upgrade reconciliation. Mark an example of ticket priority. Compare with the reference exercise “Flag multi-user outages first before assigning agents”. Which assumption changes for upgrades and support?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的跨版本数据核对]。按“按影响范围和紧急度排定的处理顺序”判断工单优先级是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my upgrade reconciliation] for ticket priority. Apply this definition — Handling order set by impact and urgency. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　平均排队会让关键业务停摆等太久。

Even queuing leaves critical outages waiting too long.

[↑ 62.21](#62-21) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

<a id="33-12"></a>

### 升级路径 · Escalation path

[62.21　升级、迁移与支持 · Upgrades and support](project-62.md#s21)　·　`33.12`

一线无法解决时转交专家的规则。<br>
The rule for handing unresolved cases to experts.

![升级路径 · Escalation path](figures/33-12.png)

**初阶 · Beginner**　做一本离线观鸟手账。在“升级、迁移与支持”这一步，用一个小例子说明升级路径。指出我能在成品中找到的线索。

Build an offline birding log. Show escalation path in a small example for upgrades and support. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出跨版本数据核对，标出升级路径的依据。原练习是“按给定服务规则标出升级条件和接手人，附已尝试步骤”。写出迁移到升级、迁移与支持时必须改动的一个假设。

Use [my inputs] to produce this evidence — upgrade reconciliation. Mark an example of escalation path. Compare with the reference exercise “Use the service policy to mark escalation triggers, the next owner and steps already tried”. Which assumption changes for upgrades and support?

**高阶 · Advanced**　请以移动开发工程师的视角审查[我的跨版本数据核对]。按“一线无法解决时转交专家的规则”判断升级路径是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mobile developer, review [my upgrade reconciliation] for escalation path. Apply this definition — The rule for handing unresolved cases to experts. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　反复踢皮球会放大客户的不满情绪。

Repeated hand-offs amplify customer frustration.

[↑ 62.21](#62-21) · [项目 · Project](project-62.md) · [总目录 · All studios](PROJECTS.md)

[62　手机 App 开发 · Mobile apps](project-62.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p62)

[62.01–62.21](cards-62-1.md)
