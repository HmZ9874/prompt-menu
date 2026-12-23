# 67　浏览器扩展与插件 · Browser extensions　·　1/1

[67　浏览器扩展与插件 · Browser extensions](project-67.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p67)

**图解分册 · Illustrated volumes**　[67.01–67.16](cards-67-1.md)

给长文页面做本地阅读目录 · Build an on-device article outline

原有图例保留原练习场景。先看图理解原理，再把自己的材料带入分级提示词。每张卡可独立练习。<br>
Earlier illustrations retain their own cases. Use them to read the principle, then bring your project to the prompts. Each card can be studied separately.

[67.01 单一用途 · Single purpose](#67-01) · [67.02 扩展结构 · Extension structure](#67-02) · [67.03 访问范围 · Site access](#67-03) · [67.04 文档结构 · Document structure](#67-04) · [67.05 层级提取 · Heading extraction](#67-05) · [67.06 弹窗与侧栏 · Popup and panel](#67-06) · [67.07 键盘跳转 · Keyboard navigation](#67-07) · [67.08 动态页面 · Dynamic pages](#67-08) · [67.09 跨组件消息 · Inter-component messages](#67-09) · [67.10 后台生命周期 · Background lifecycle](#67-10) · [67.11 偏好存储 · Preferences](#67-11) · [67.12 竞态与故障 · Races and errors](#67-12) · [67.13 大文档性能 · Large documents](#67-13) · [67.14 测试页面与复现 · Fixtures and reproduction](#67-14) · [67.15 打包与审查 · Packaging and review](#67-15) · [67.16 版本与回退 · Releases and rollback](#67-16)

<a id="67-01"></a>

## 67.01　单一用途 · Single purpose

**本节交付 · Deliverable**　单句用途说明 · one-sentence purpose

[验收标准 · Acceptance criteria](#05-09) · [用户故事 · User story](#05-10) · [范围裁剪 · Scope reduction](#o16-11) · [最小可行产品 · Minimum viable product · MVP](#o16-21)

<a id="05-09"></a>

### 验收标准 · Acceptance criteria

[67.01　单一用途 · Single purpose](project-67.md#s01)　·　`05.09`

功能完成与否的可测试判定条件。<br>
Testable pass-fail conditions for a feature.

![验收标准 · Acceptance criteria](figures/05-09.png)

**初阶 · Beginner**　给长文页面做本地阅读目录。在“单一用途”这一步，用一个小例子说明验收标准。指出我能在成品中找到的线索。

Build an on-device article outline. Show acceptance criteria in a small example for single purpose. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出单句用途说明，标出验收标准的依据。原练习是“用导出订单举例，写明字段、权限、空数据时的行为与验收步骤”。写出迁移到单一用途时必须改动的一个假设。

Use [my inputs] to produce this evidence — one-sentence purpose. Mark an example of acceptance criteria. Compare with the reference exercise “Use an order export to specify fields, permissions, behavior with no data and acceptance steps”. Which assumption changes for single purpose?

**高阶 · Advanced**　请以扩展开发者的视角审查[我的单句用途说明]。按“功能完成与否的可测试判定条件”判断验收标准是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my one-sentence purpose] for acceptance criteria. Apply this definition — Testable pass-fail conditions for a feature. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　模糊描述会让开发与测试各说各话。列出字段、权限、空数据和失败时的反馈。边界条件能把一句需求变成可验收行为。

Vague wording causes dev and QA to disagree. Define fields, permissions, empty data and failure states to make a request testable.

[↑ 67.01](#67-01) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-10"></a>

### 用户故事 · User story

[67.01　单一用途 · Single purpose](project-67.md#s01)　·　`05.10`

以角色身份描述一个具体使用场景。<br>
A specific use case told from a role’s perspective.

![用户故事 · User story](figures/05-10.png)

**初阶 · Beginner**　给长文页面做本地阅读目录。在“单一用途”这一步，用一个小例子说明用户故事。指出我能在成品中找到的线索。

Build an on-device article outline. Show user story in a small example for single purpose. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出单句用途说明，标出用户故事的依据。原练习是“写成作为仓库管理员我要扫码入库”。写出迁移到单一用途时必须改动的一个假设。

Use [my inputs] to produce this evidence — one-sentence purpose. Mark an example of user story. Compare with the reference exercise “Write as a warehouse manager I want to scan items in”. Which assumption changes for single purpose?

**高阶 · Advanced**　请以扩展开发者的视角审查[我的单句用途说明]。按“以角色身份描述一个具体使用场景”判断用户故事是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my one-sentence purpose] for user story. Apply this definition — A specific use case told from a role’s perspective. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　脱离角色的需求容易变成技术自嗨。

Role-free requirements become tech self-indulgence.

[↑ 67.01](#67-01) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-11"></a>

### 范围裁剪 · Scope reduction

[67.01　单一用途 · Single purpose](project-67.md#s01)　·　`o16.11`

删掉不影响目标的功能。<br>
Remove features unnecessary for the goal.

![范围裁剪 · Scope reduction](../06-编程与数据/16-小工具开发/figures/16-11.png)

图例练习 · Illustration exercise<br>
原任务 做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号， 同名者都保留，显示总人数。不要联网。 参考片段 输入小禾、空行、小禾，最终必须有两行，编号 1 和 2。 按以下新条件处理 若只要人数，哪些操作可以删去？ 保留输入清理和重名规则，列出可删界面与回归测试。<br>
Original task — Build an offline single-file web page. Paste one name per line. Trim outer whitespace, ignore blank lines, number in order, retain identical names and show a total. No network calls. Reference — Alex, a blank line and Alex yield two numbered entries. Apply this change — What if only the count matters? Retain cleanup and duplicate rules. Identify removable controls and regression tests.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“单一用途”这一步，用一个小例子说明范围裁剪。指出我能在成品中找到的线索。

Build an on-device article outline. Show scope reduction in a small example for single purpose. Name a clue I can find in the result.

**中阶 · Intermediate**　把“删掉不影响目标的功能”用在[我的单句用途说明]里。给出运用范围裁剪之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my one-sentence purpose] — Remove features unnecessary for the goal. Show before and after versions for scope reduction. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的单句用途说明]。按“删掉不影响目标的功能”判断范围裁剪是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my one-sentence purpose] for scope reduction. Apply this definition — Remove features unnecessary for the goal. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 人数统计仍依赖逐行清理与保留重名。去掉无关操作能缩小测试范围，核心计数规则仍要覆盖。

In the illustrated case — Counts still depend on blank lines and duplicate names. Dropping unrelated features narrows testing while preserving core checks.

[↑ 67.01](#67-01) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-21"></a>

### 最小可行产品 · Minimum viable product · MVP

[67.01　单一用途 · Single purpose](project-67.md#s01)　·　`o16.21`

足以验证关键使用假设的最小可用版本。<br>
Smallest usable version that tests an important assumption.

![最小可行产品 · Minimum viable product · MVP](../06-编程与数据/16-小工具开发/figures/16-21.png)

图例练习 · Illustration exercise<br>
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。 限定第一版范围。只做输入、分组和结果区，说明为何不用账号。<br>
Build an offline web grouper. Take one name per line, skip blanks and alternate between two groups. Keep duplicates. Scope the first version. Limit it to input, grouping and results and explain skipping accounts.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“单一用途”这一步，用一个小例子说明最小可行产品。指出我能在成品中找到的线索。

Build an on-device article outline. Show minimum viable product · MVP in a small example for single purpose. Name a clue I can find in the result.

**中阶 · Intermediate**　把“足以验证关键使用假设的最小可用版本”用在[我的单句用途说明]里。给出运用最小可行产品之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my one-sentence purpose] — Smallest usable version that tests an important assumption. Show before and after versions for minimum viable product · MVP. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的单句用途说明]。按“足以验证关键使用假设的最小可用版本”判断最小可行产品是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my one-sentence purpose] for minimum viable product · MVP. Apply this definition — Smallest usable version that tests an important assumption. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 先验证核心流程可避免为未知需求增加负担。

In the illustrated case — Testing the core flow first avoids speculative features.

[↑ 67.01](#67-01) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="67-02"></a>

## 67.02　扩展结构 · Extension structure

**本节交付 · Deliverable**　文件与职责图 · file responsibilities

[扩展清单 · Extension manifest](#t67-01) · [入口点 · Entry point](#06-01) · [运行时依赖 · Runtime dependency](#06-06)

<a id="t67-01"></a>

### 扩展清单 · Extension manifest

[67.02　扩展结构 · Extension structure](project-67.md#s02)　·　`T67.01`

声明扩展组件、版本和权限。<br>
Declare components, version and permissions.

![扩展清单 · Extension manifest](figures/px-67-01.png)

清单 → 入口 → 面板 · Manifest → Action → Panel

**初阶 · Beginner**　给长文页面做本地阅读目录。用“清单 → 入口 → 面板”演示扩展清单，让我指出在哪一步可以看出效果。

Build an on-device article outline. Show extension manifest with “Manifest → Action → Panel”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对扩展结构，把“清单 → 入口 → 面板”换成[我的材料]里的例子。保留扩展清单的关键关系，做出文件与职责图并标一处可能失败的地方。

For extension structure, adapt “Manifest → Action → Panel” to [my material]. Show how extension manifest works in the new case. Produce this evidence — file responsibilities. Mark one possible failure.

**高阶 · Advanced**　作为扩展开发者，审查[我的文件与职责图]中的扩展清单。已知“声明要与实际用途逐项对应”。逐条说明哪项功能需要清单中的声明。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an extension developer, review extension manifest in [my file responsibilities]. Use this criterion — Match declarations to actual usage. Map every declaration to a visible feature. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　声明要与实际用途逐项对应。

Match declarations to actual usage.

[↑ 67.02](#67-02) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-01"></a>

### 入口点 · Entry point

[67.02　扩展结构 · Extension structure](project-67.md#s02)　·　`06.01`

程序启动时最先执行的函数或文件。<br>
The function or file executed first at startup.

![入口点 · Entry point](figures/06-01.png)

**初阶 · Beginner**　给长文页面做本地阅读目录。在“扩展结构”这一步，用一个小例子说明入口点。指出我能在成品中找到的线索。

Build an on-device article outline. Show entry point in a small example for extension structure. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出文件与职责图，标出入口点的依据。原练习是“从 main 函数或路由注册处开始读起”。写出迁移到扩展结构时必须改动的一个假设。

Use [my inputs] to produce this evidence — file responsibilities. Mark an example of entry point. Compare with the reference exercise “Start reading from the main function or route registration”. Which assumption changes for extension structure?

**高阶 · Advanced**　请以扩展开发者的视角审查[我的文件与职责图]。按“程序启动时最先执行的函数或文件”判断入口点是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my file responsibilities] for entry point. Apply this definition — The function or file executed first at startup. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　跳过入口直接看工具函数会漏掉初始化顺序。

Skipping the entry misses initialization order.

[↑ 67.02](#67-02) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-06"></a>

### 运行时依赖 · Runtime dependency

[67.02　扩展结构 · Extension structure](project-67.md#s02)　·　`06.06`

程序启动或工作时需要的外部组件。<br>
An external component required while an application runs.

![运行时依赖 · Runtime dependency](figures/06-06.png)

**初阶 · Beginner**　给长文页面做本地阅读目录。在“扩展结构”这一步，用一个小例子说明运行时依赖。指出我能在成品中找到的线索。

Build an on-device article outline. Show runtime dependency in a small example for extension structure. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出文件与职责图，标出运行时依赖的依据。原练习是“列出每个目标系统所需的运行库和资源，设计干净环境启动测试”。写出迁移到扩展结构时必须改动的一个假设。

Use [my inputs] to produce this evidence — file responsibilities. Mark an example of runtime dependency. Compare with the reference exercise “List runtimes and assets per platform and design a clean-environment launch test”. Which assumption changes for extension structure?

**高阶 · Advanced**　请以扩展开发者的视角审查[我的文件与职责图]。按“程序启动或工作时需要的外部组件”判断运行时依赖是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my file responsibilities] for runtime dependency. Apply this definition — An external component required while an application runs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　开发机上已有的组件可能让漏打包的问题暂时不出现。

Preinstalled components can hide packaging omissions.

[↑ 67.02](#67-02) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="67-03"></a>

## 67.03　访问范围 · Site access

**本节交付 · Deliverable**　授权前后功能表 · access comparison

[站点访问范围 · Host access scope](#t67-06) · [最小权限原则 · Least privilege](#06-07) · [数据最小化 · Data minimization](#40-12)

<a id="t67-06"></a>

### 站点访问范围 · Host access scope

[67.03　访问范围 · Site access](project-67.md#s03)　·　`T67.06`

说明扩展能作用于哪些站点。<br>
Identify sites where the extension may operate.

![站点访问范围 · Host access scope](figures/px-67-06.png)

当前页 → 允许 → 列标题 · Page → Consent → List

**初阶 · Beginner**　给长文页面做本地阅读目录。用“当前页 → 允许 → 列标题”演示站点访问范围，让我指出在哪一步可以看出效果。

Build an on-device article outline. Show host access scope with “Page → Consent → List”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对访问范围，把“当前页 → 允许 → 列标题”换成[我的材料]里的例子。保留站点访问范围的关键关系，做出授权前后功能表并标一处可能失败的地方。

For site access, adapt “Page → Consent → List” to [my material]. Show how host access scope works in the new case. Produce this evidence — access comparison. Mark one possible failure.

**高阶 · Advanced**　作为扩展开发者，审查[我的授权前后功能表]中的站点访问范围。已知“范围越广用户越难判断实际需要”。未得到页面许可时不读取正文并提供说明。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an extension developer, review host access scope in [my access comparison]. Use this criterion — Bound access to a recognisable use. Explain unavailability without reading unauthorised text. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　范围越广用户越难判断实际需要。

Bound access to a recognisable use.

[↑ 67.03](#67-03) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-07"></a>

### 最小权限原则 · Least privilege

[67.03　访问范围 · Site access](project-67.md#s03)　·　`06.07`

只授予当前任务必需的访问范围。<br>
Granting only the access a task needs.

![最小权限原则 · Least privilege](figures/06-07.png)

**初阶 · Beginner**　给长文页面做本地阅读目录。在“访问范围”这一步，用一个小例子说明最小权限原则。指出我能在成品中找到的线索。

Build an on-device article outline. Show least privilege in a small example for site access. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出授权前后功能表，标出最小权限原则的依据。原练习是“将每个功能与申请的权限对应，标记可移除项”。写出迁移到访问范围时必须改动的一个假设。

Use [my inputs] to produce this evidence — access comparison. Mark an example of least privilege. Compare with the reference exercise “Map each feature to requested permissions and flag unnecessary ones”. Which assumption changes for site access?

**高阶 · Advanced**　请以扩展开发者的视角审查[我的授权前后功能表]。按“只授予当前任务必需的访问范围”判断最小权限原则是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my access comparison] for least privilege. Apply this definition — Granting only the access a task needs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　无关权限会让操作失误影响更大范围。

Unneeded access widens the effects of mistakes.

[↑ 67.03](#67-03) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-12"></a>

### 数据最小化 · Data minimization

[67.03　访问范围 · Site access](project-67.md#s03)　·　`40.12`

只收集实现目的所必需的数据。<br>
Collecting only data necessary for the stated purpose.

![数据最小化 · Data minimization](figures/40-12.png)

**初阶 · Beginner**　给长文页面做本地阅读目录。在“访问范围”这一步，用一个小例子说明数据最小化。指出我能在成品中找到的线索。

Build an on-device article outline. Show data minimization in a small example for site access. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出授权前后功能表，标出数据最小化的依据。原练习是“找出注册表单中没有明确用途的字段，说明理由”。写出迁移到访问范围时必须改动的一个假设。

Use [my inputs] to produce this evidence — access comparison. Mark an example of data minimization. Compare with the reference exercise “Identify sign-up fields lacking a clear purpose and explain why”. Which assumption changes for site access?

**高阶 · Advanced**　请以扩展开发者的视角审查[我的授权前后功能表]。按“只收集实现目的所必需的数据”判断数据最小化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my access comparison] for data minimization. Apply this definition — Collecting only data necessary for the stated purpose. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　保留无关字段会增加泄露时的影响面。

Keeping irrelevant fields widens the exposure if leaked.

[↑ 67.03](#67-03) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="67-04"></a>

## 67.04　文档结构 · Document structure

**本节交付 · Deliverable**　多级标题样页 · heading fixture

[内容脚本 · Content script](#t67-02) · [语义化标记 · Semantic HTML](#o16-31) · [文档对象模型 · DOM](#o16-58) · [标签结构 · Tagged structure](#56-08)

<a id="t67-02"></a>

### 内容脚本 · Content script

[67.04　文档结构 · Document structure](project-67.md#s04)　·　`T67.02`

在获准页面中读取或调整页面结构的脚本。<br>
Work with the document of an authorised page.

![内容脚本 · Content script](figures/px-67-02.png)

页面 → 读标题 → 目录 · Page → Headings → Outline

**初阶 · Beginner**　给长文页面做本地阅读目录。用“页面 → 读标题 → 目录”演示内容脚本，让我指出在哪一步可以看出效果。

Build an on-device article outline. Show content script with “Page → Headings → Outline”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对文档结构，把“页面 → 读标题 → 目录”换成[我的材料]里的例子。保留内容脚本的关键关系，做出多级标题样页并标一处可能失败的地方。

For document structure, adapt “Page → Headings → Outline” to [my material]. Show how content script works in the new case. Produce this evidence — heading fixture. Mark one possible failure.

**高阶 · Advanced**　作为扩展开发者，审查[我的多级标题样页]中的内容脚本。已知“只读取实现功能所需部分”。读取两个同名标题并保留原页面顺序。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an extension developer, review content script in [my heading fixture]. Use this criterion — Read only what the feature requires. Read duplicate headings in document order. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　只读取实现功能所需部分。

Read only what the feature requires.

[↑ 67.04](#67-04) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-31"></a>

### 语义化标记 · Semantic HTML

[67.04　文档结构 · Document structure](project-67.md#s04)　·　`o16.31`

选择能表达内容角色的网页元素。<br>
Using elements that convey the role of content.

![语义化标记 · Semantic HTML](../06-编程与数据/16-小工具开发/figures/16-31.png)

图例练习 · Illustration exercise<br>
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。 改进表单结构。使用标签、提交按钮和两组标题。<br>
Build an offline web grouper. Take one name per line, skip blanks and alternate between two groups. Keep duplicates. Improve form structure. Use labels, a submit button and two group headings.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“文档结构”这一步，用一个小例子说明语义化标记。指出我能在成品中找到的线索。

Build an on-device article outline. Show semantic HTML in a small example for document structure. Name a clue I can find in the result.

**中阶 · Intermediate**　把“选择能表达内容角色的网页元素”用在[我的多级标题样页]里。给出运用语义化标记之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my heading fixture] — Using elements that convey the role of content. Show before and after versions for semantic HTML. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的多级标题样页]。按“选择能表达内容角色的网页元素”判断语义化标记是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my heading fixture] for semantic HTML. Apply this definition — Using elements that convey the role of content. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 清楚的元素角色帮助辅助技术识别控件。

In the illustrated case — Element roles help assistive tools identify controls.

[↑ 67.04](#67-04) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-58"></a>

### 文档对象模型 · DOM

[67.04　文档结构 · Document structure](project-67.md#s04)　·　`o16.58`

页面节点组成的树。<br>
Tree of page nodes.

![文档对象模型 · DOM](../06-编程与数据/16-小工具开发/figures/16-58.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「文档对象模型」，只更新目标行。 展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “DOM”. Update the affected node. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“文档结构”这一步，用一个小例子说明文档对象模型。指出我能在成品中找到的线索。

Build an on-device article outline. Show DOM in a small example for document structure. Name a clue I can find in the result.

**中阶 · Intermediate**　把“页面节点组成的树”用在[我的多级标题样页]里。给出运用文档对象模型之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my heading fixture] — Tree of page nodes. Show before and after versions for DOM. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的多级标题样页]。按“页面节点组成的树”判断文档对象模型是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my heading fixture] for DOM. Apply this definition — Tree of page nodes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 保留其他输入状态。

In the illustrated case — Preserves unrelated edits.

[↑ 67.04](#67-04) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-08"></a>

### 标签结构 · Tagged structure

[67.04　文档结构 · Document structure](project-67.md#s04)　·　`56.08`

PDF 里的语义层级标记。<br>
Semantic hierarchy marks inside a PDF.

![标签结构 · Tagged structure](figures/56-08.png)

**初阶 · Beginner**　给长文页面做本地阅读目录。在“文档结构”这一步，用一个小例子说明标签结构。指出我能在成品中找到的线索。

Build an on-device article outline. Show tagged structure in a small example for document structure. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出多级标题样页，标出标签结构的依据。原练习是“导出时保留标题与列表标签”。写出迁移到文档结构时必须改动的一个假设。

Use [my inputs] to produce this evidence — heading fixture. Mark an example of tagged structure. Compare with the reference exercise “Keep heading and list tags during export”. Which assumption changes for document structure?

**高阶 · Advanced**　请以扩展开发者的视角审查[我的多级标题样页]。按“PDF 里的语义层级标记”判断标签结构是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my heading fixture] for tagged structure. Apply this definition — Semantic hierarchy marks inside a PDF. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　无标签文件会被读成乱序文本。

Untagged files read as disordered text.

[↑ 67.04](#67-04) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="67-05"></a>

## 67.05　层级提取 · Heading extraction

**本节交付 · Deliverable**　重复标题索引 · duplicate heading index

[唯一标识符 · Unique identifier](#o16-46) · [数组 · Array](#o16-47) · [映射表 · Map](#o16-49) · [集合 · Set](#o16-50) · [文本锚点 · Text anchor](#10-02)

<a id="o16-46"></a>

### 唯一标识符 · Unique identifier

[67.05　层级提取 · Heading extraction](project-67.md#s05)　·　`o16.46`

区分对象的稳定编号。<br>
Stable item identity.

![唯一标识符 · Unique identifier](../06-编程与数据/16-小工具开发/figures/16-46.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「唯一标识符」，按ID更新。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Unique identifier”. Update by ID. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“层级提取”这一步，用一个小例子说明唯一标识符。指出我能在成品中找到的线索。

Build an on-device article outline. Show unique identifier in a small example for heading extraction. Name a clue I can find in the result.

**中阶 · Intermediate**　把“区分对象的稳定编号”用在[我的重复标题索引]里。给出运用唯一标识符之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duplicate heading index] — Stable item identity. Show before and after versions for unique identifier. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的重复标题索引]。按“区分对象的稳定编号”判断唯一标识符是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my duplicate heading index] for unique identifier. Apply this definition — Stable item identity. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 名称可以相同。

In the illustrated case — Names may repeat.

[↑ 67.05](#67-05) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-47"></a>

### 数组 · Array

[67.05　层级提取 · Heading extraction](project-67.md#s05)　·　`o16.47`

按顺序存放的集合。<br>
Ordered collection.

![数组 · Array](../06-编程与数据/16-小工具开发/figures/16-47.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「数组」，保留添加顺序。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Array”. Preserve insertion order. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“层级提取”这一步，用一个小例子说明数组。指出我能在成品中找到的线索。

Build an on-device article outline. Show array in a small example for heading extraction. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按顺序存放的集合”用在[我的重复标题索引]里。给出运用数组之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duplicate heading index] — Ordered collection. Show before and after versions for array. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的重复标题索引]。按“按顺序存放的集合”判断数组是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my duplicate heading index] for array. Apply this definition — Ordered collection. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 位置可变化。

In the illustrated case — Positions can change.

[↑ 67.05](#67-05) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-49"></a>

### 映射表 · Map

[67.05　层级提取 · Heading extraction](project-67.md#s05)　·　`o16.49`

用键查找值的结构。<br>
Keyed collection.

![映射表 · Map](../06-编程与数据/16-小工具开发/figures/16-49.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「映射表」，按编号取条目。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Map”. Retrieve items by ID. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“层级提取”这一步，用一个小例子说明映射表。指出我能在成品中找到的线索。

Build an on-device article outline. Show map in a small example for heading extraction. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用键查找值的结构”用在[我的重复标题索引]里。给出运用映射表之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duplicate heading index] — Keyed collection. Show before and after versions for map. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的重复标题索引]。按“用键查找值的结构”判断映射表是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my duplicate heading index] for map. Apply this definition — Keyed collection. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 无需依赖可变排序。

In the illustrated case — Independent of order.

[↑ 67.05](#67-05) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-50"></a>

### 集合 · Set

[67.05　层级提取 · Heading extraction](project-67.md#s05)　·　`o16.50`

不重复值的容器。<br>
Container of distinct values.

![集合 · Set](../06-编程与数据/16-小工具开发/figures/16-50.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「集合」，存已购编号。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Set”. Store purchased IDs. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“层级提取”这一步，用一个小例子说明集合。指出我能在成品中找到的线索。

Build an on-device article outline. Show set in a small example for heading extraction. Name a clue I can find in the result.

**中阶 · Intermediate**　把“不重复值的容器”用在[我的重复标题索引]里。给出运用集合之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my duplicate heading index] — Container of distinct values. Show before and after versions for set. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的重复标题索引]。按“不重复值的容器”判断集合是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my duplicate heading index] for set. Apply this definition — Container of distinct values. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 重复标记不叠加。

In the illustrated case — Repeated marks coalesce.

[↑ 67.05](#67-05) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="10-02"></a>

### 文本锚点 · Text anchor

[67.05　层级提取 · Heading extraction](project-67.md#s05)　·　`10.02`

能唯一指向某段内容的特征句。<br>
A distinctive phrase that pinpoints a passage.

![文本锚点 · Text anchor](figures/10-02.png)

**初阶 · Beginner**　给长文页面做本地阅读目录。在“层级提取”这一步，用一个小例子说明文本锚点。指出我能在成品中找到的线索。

Build an on-device article outline. Show text anchor in a small example for heading extraction. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出重复标题索引，标出文本锚点的依据。原练习是“用原文关键短语做书签定位段落”。写出迁移到层级提取时必须改动的一个假设。

Use [my inputs] to produce this evidence — duplicate heading index. Mark an example of text anchor. Compare with the reference exercise “Bookmark the paragraph with its exact key phrase”. Which assumption changes for heading extraction?

**高阶 · Advanced**　请以扩展开发者的视角审查[我的重复标题索引]。按“能唯一指向某段内容的特征句”判断文本锚点是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my duplicate heading index] for text anchor. Apply this definition — A distinctive phrase that pinpoints a passage. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　靠页码定位在重排后会失效。

Page numbers break after reflow or repagination.

[↑ 67.05](#67-05) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="67-06"></a>

## 67.06　弹窗与侧栏 · Popup and panel

**本节交付 · Deliverable**　面板空状态 · empty panel

[扩展弹窗 · Action popup](#t67-03) · [视觉层级 · Visual hierarchy](#x37-1b) · [空状态 · Empty state](#37-08) · [组件变体 · Component variant](#37-10)

<a id="t67-03"></a>

### 扩展弹窗 · Action popup

[67.06　弹窗与侧栏 · Popup and panel](project-67.md#s06)　·　`T67.03`

从工具栏按钮打开的临时界面。<br>
A transient interface opened by a toolbar action.

![扩展弹窗 · Action popup](figures/px-67-03.png)

点击 → 面板 → 离开 · Tap → Panel → Close

**初阶 · Beginner**　给长文页面做本地阅读目录。用“点击 → 面板 → 离开”演示扩展弹窗，让我指出在哪一步可以看出效果。

Build an on-device article outline. Show action popup with “Tap → Panel → Close”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对弹窗与侧栏，把“点击 → 面板 → 离开”换成[我的材料]里的例子。保留扩展弹窗的关键关系，做出面板空状态并标一处可能失败的地方。

For popup and panel, adapt “Tap → Panel → Close” to [my material]. Show how action popup works in the new case. Produce this evidence — empty panel. Mark one possible failure.

**高阶 · Advanced**　作为扩展开发者，审查[我的面板空状态]中的扩展弹窗。已知“关闭后仍需要的状态不能只存在弹窗里”。关闭弹窗再打开，核对选中条目。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an extension developer, review action popup in [my empty panel]. Use this criterion — Keep durable state outside the popup. Close and reopen the popup and verify selection. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　关闭后仍需要的状态不能只存在弹窗里。

Keep durable state outside the popup.

[↑ 67.06](#67-06) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-1b"></a>

### 视觉层级 · Visual hierarchy

[67.06　弹窗与侧栏 · Popup and panel](project-67.md#s06)　·　`x37-1b`

用大小颜色引导视线顺序。<br>
Ordering attention through size, color, and placement.

![视觉层级 · Visual hierarchy](figures/x37-1b.png)

**初阶 · Beginner**　给长文页面做本地阅读目录。以弹窗与侧栏为例，用两句话对比“视觉层级 / 信息架构”。哪一处体现视觉层级？

Build an on-device article outline. Contrast “Visual hierarchy / Information architecture” in popup and panel in two sentences. Point to visual hierarchy.

**中阶 · Intermediate**　为弹窗与侧栏做一份面板空状态。把[我的材料]按“视觉层级 / 信息架构”分列，标出需要同时考虑两者的地方。

Produce this evidence for popup and panel — empty panel. Sort [my material] under “Visual hierarchy / Information architecture”. Flag a decision that needs both.

**高阶 · Advanced**　作为扩展开发者复核[我的面板空状态]。如果把“视觉层级 / 信息架构”混用，哪项判断会变？用一个边界例、一项可观察证据解释视觉层级的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my empty panel]. Which decision changes if “Visual hierarchy / Information architecture” are confused? Give a borderline case, an observable test for visual hierarchy and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　视觉层级 / 信息架构。页面在哪里与进入页面后先看到什么是两个问题。

Visual hierarchy / Information architecture. Where a page lives differs from what draws attention on it.

[↑ 67.06](#67-06) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-08"></a>

### 空状态 · Empty state

[67.06　弹窗与侧栏 · Popup and panel](project-67.md#s06)　·　`37.08`

列表没有数据时告诉用户下一步做什么。<br>
Tell users what to do next when a list has no data.

![空状态 · Empty state](figures/37-08.png)

**初阶 · Beginner**　给长文页面做本地阅读目录。在“弹窗与侧栏”这一步，用一个小例子说明空状态。指出我能在成品中找到的线索。

Build an on-device article outline. Show empty state in a small example for popup and panel. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出面板空状态，标出空状态的依据。原练习是“在新建项目页给出创建按钮和示例”。写出迁移到弹窗与侧栏时必须改动的一个假设。

Use [my inputs] to produce this evidence — empty panel. Mark an example of empty state. Compare with the reference exercise “Offer a create button and sample on the new project page”. Which assumption changes for popup and panel?

**高阶 · Advanced**　请以扩展开发者的视角审查[我的面板空状态]。按“列表没有数据时告诉用户下一步做什么”判断空状态是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my empty panel] for empty state. Apply this definition — Tell users what to do next when a list has no data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　空白屏幕会让用户以为系统故障。

A blank screen looks like a system failure.

[↑ 67.06](#67-06) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-10"></a>

### 组件变体 · Component variant

[67.06　弹窗与侧栏 · Popup and panel](project-67.md#s06)　·　`37.10`

同一控件在不同状态下的外观集合。<br>
All visual states of the same control.

![组件变体 · Component variant](figures/37-10.png)

**初阶 · Beginner**　给长文页面做本地阅读目录。在“弹窗与侧栏”这一步，用一个小例子说明组件变体。指出我能在成品中找到的线索。

Build an on-device article outline. Show component variant in a small example for popup and panel. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出面板空状态，标出组件变体的依据。原练习是“为按钮定义默认悬停禁用加载四态”。写出迁移到弹窗与侧栏时必须改动的一个假设。

Use [my inputs] to produce this evidence — empty panel. Mark an example of component variant. Compare with the reference exercise “Define default hover disabled loading states for the button”. Which assumption changes for popup and panel?

**高阶 · Advanced**　请以扩展开发者的视角审查[我的面板空状态]。按“同一控件在不同状态下的外观集合”判断组件变体是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my empty panel] for component variant. Apply this definition — All visual states of the same control. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只画正常态会让开发自行猜测异常样式。

Drawing only normal state forces developers to guess error styles.

[↑ 67.06](#67-06) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="67-07"></a>

## 67.07　键盘跳转 · Keyboard navigation

**本节交付 · Deliverable**　跳转和关闭的焦点轨迹 · focus path

[焦点顺序 · Focus order](#56-05) · [对比度 · Contrast ratio](#56-07) · [焦点管理 · Focus management](#o16-37) · [焦点指示器 · Focus indicator](#o16-38) · [可访问名称 · Accessible name](#o16-39) · [动态播报区 · ARIA live region](#o16-40)

<a id="56-05"></a>

### 焦点顺序 · Focus order

[67.07　键盘跳转 · Keyboard navigation](project-67.md#s07)　·　`56.05`

键盘 Tab 键的访问次序。<br>
The sequence reached by pressing Tab.

![焦点顺序 · Focus order](figures/56-05.png)

**初阶 · Beginner**　给长文页面做本地阅读目录。在“键盘跳转”这一步，用一个小例子说明焦点顺序。指出我能在成品中找到的线索。

Build an on-device article outline. Show focus order in a small example for keyboard navigation. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出跳转和关闭的焦点轨迹，标出焦点顺序的依据。原练习是“调整按钮 DOM 顺序使 Tab 合理”。写出迁移到键盘跳转时必须改动的一个假设。

Use [my inputs] to produce this evidence — focus path. Mark an example of focus order. Compare with the reference exercise “Reorder buttons so Tab follows the layout”. Which assumption changes for keyboard navigation?

**高阶 · Advanced**　请以扩展开发者的视角审查[我的跳转和关闭的焦点轨迹]。按“键盘 Tab 键的访问次序”判断焦点顺序是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my focus path] for focus order. Apply this definition — The sequence reached by pressing Tab. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　跳错焦点会让表单难以完成。

Wrong focus jumps make forms hard to finish.

[↑ 67.07](#67-07) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-07"></a>

### 对比度 · Contrast ratio

[67.07　键盘跳转 · Keyboard navigation](project-67.md#s07)　·　`56.07`

依据两种颜色的相对亮度计算的比值。<br>
Ratio computed from the relative luminances of two colors.

![对比度 · Contrast ratio](figures/56-07.png)

**初阶 · Beginner**　给长文页面做本地阅读目录。在“键盘跳转”这一步，用一个小例子说明对比度。指出我能在成品中找到的线索。

Build an on-device article outline. Show contrast ratio in a small example for keyboard navigation. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出跳转和关闭的焦点轨迹，标出对比度的依据。原练习是“比较同一背景上两种文字颜色，记录实测比值”。写出迁移到键盘跳转时必须改动的一个假设。

Use [my inputs] to produce this evidence — focus path. Mark an example of contrast ratio. Compare with the reference exercise “Compare two text colors on one background and record measured ratios”. Which assumption changes for keyboard navigation?

**高阶 · Advanced**　请以扩展开发者的视角审查[我的跳转和关闭的焦点轨迹]。按“依据两种颜色的相对亮度计算的比值”判断对比度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my focus path] for contrast ratio. Apply this definition — Ratio computed from the relative luminances of two colors. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　低对比让弱视者费力辨认。

Low contrast strains low-vision readers.

[↑ 67.07](#67-07) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-37"></a>

### 焦点管理 · Focus management

[67.07　键盘跳转 · Keyboard navigation](project-67.md#s07)　·　`o16.37`

决定操作后键盘落点。<br>
Controlling keyboard focus.

![焦点管理 · Focus management](../06-编程与数据/16-小工具开发/figures/16-37.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「焦点管理」， 完成后移向下一项。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Focus management”. Focus the next item. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“键盘跳转”这一步，用一个小例子说明焦点管理。指出我能在成品中找到的线索。

Build an on-device article outline. Show focus management in a small example for keyboard navigation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“决定操作后键盘落点”用在[我的跳转和关闭的焦点轨迹]里。给出运用焦点管理之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my focus path] — Controlling keyboard focus. Show before and after versions for focus management. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的跳转和关闭的焦点轨迹]。按“决定操作后键盘落点”判断焦点管理是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my focus path] for focus management. Apply this definition — Controlling keyboard focus. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 避免焦点丢失。

In the illustrated case — Prevents focus loss.

[↑ 67.07](#67-07) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-38"></a>

### 焦点指示器 · Focus indicator

[67.07　键盘跳转 · Keyboard navigation](project-67.md#s07)　·　`o16.38`

显示键盘当前所在。<br>
Visible keyboard position.

![焦点指示器 · Focus indicator](../06-编程与数据/16-小工具开发/figures/16-38.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「焦点指示器」， 标出按钮外框。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Focus indicator”. Outline focused buttons. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“键盘跳转”这一步，用一个小例子说明焦点指示器。指出我能在成品中找到的线索。

Build an on-device article outline. Show focus indicator in a small example for keyboard navigation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“显示键盘当前所在”用在[我的跳转和关闭的焦点轨迹]里。给出运用焦点指示器之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my focus path] — Visible keyboard position. Show before and after versions for focus indicator. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的跳转和关闭的焦点轨迹]。按“显示键盘当前所在”判断焦点指示器是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my focus path] for focus indicator. Apply this definition — Visible keyboard position. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 方便定位。

In the illustrated case — Makes navigation visible.

[↑ 67.07](#67-07) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-39"></a>

### 可访问名称 · Accessible name

[67.07　键盘跳转 · Keyboard navigation](project-67.md#s07)　·　`o16.39`

辅助技术识别控件的名称。<br>
Control name for assistive tools.

![可访问名称 · Accessible name](../06-编程与数据/16-小工具开发/figures/16-39.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「可访问名称」， 为每个删除键带上任务名。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Accessible name”. Name delete buttons by task. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“键盘跳转”这一步，用一个小例子说明可访问名称。指出我能在成品中找到的线索。

Build an on-device article outline. Show accessible name in a small example for keyboard navigation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“辅助技术识别控件的名称”用在[我的跳转和关闭的焦点轨迹]里。给出运用可访问名称之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my focus path] — Control name for assistive tools. Show before and after versions for accessible name. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的跳转和关闭的焦点轨迹]。按“辅助技术识别控件的名称”判断可访问名称是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my focus path] for accessible name. Apply this definition — Control name for assistive tools. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 区分同名操作。

In the illustrated case — Distinguishes repeated controls.

[↑ 67.07](#67-07) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-40"></a>

### 动态播报区 · ARIA live region

[67.07　键盘跳转 · Keyboard navigation](project-67.md#s07)　·　`o16.40`

辅助技术可获知更新的区域。<br>
Region announcing updates.

![动态播报区 · ARIA live region](../06-编程与数据/16-小工具开发/figures/16-40.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「动态播报区」， 用礼貌级别提示剩余数。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “ARIA live region”. Announce remaining count politely. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“键盘跳转”这一步，用一个小例子说明动态播报区。指出我能在成品中找到的线索。

Build an on-device article outline. Show ARIA live region in a small example for keyboard navigation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“辅助技术可获知更新的区域”用在[我的跳转和关闭的焦点轨迹]里。给出运用动态播报区之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my focus path] — Region announcing updates. Show before and after versions for ARIA live region. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的跳转和关闭的焦点轨迹]。按“辅助技术可获知更新的区域”判断动态播报区是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my focus path] for ARIA live region. Apply this definition — Region announcing updates. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 不必夺取焦点。

In the illustrated case — Avoids stealing focus.

[↑ 67.07](#67-07) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="67-08"></a>

## 67.08　动态页面 · Dynamic pages

**本节交付 · Deliverable**　动态插入标题测试 · late heading test

[响应式更新 · Reactive update](#o16-13) · [防抖 · Debounce](#o16-43) · [节流 · Throttle](#o16-44) · [事件冒泡 · Event bubbling](#o16-55) · [事件委托 · Event delegation](#o16-56) · [路由 · Routing](#t61-22)

<a id="o16-13"></a>

### 响应式更新 · Reactive update

[67.08　动态页面 · Dynamic pages](project-67.md#s08)　·　`o16.13`

输入变动后自动刷新依赖它的结果。<br>
Refresh dependent output when the input changes.

![响应式更新 · Reactive update](../06-编程与数据/16-小工具开发/figures/16-13.png)

图例练习 · Illustration exercise<br>
原任务 做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号， 同名者都保留，显示总人数。不要联网。 参考片段 修改输入后显示“请重新整理”，暂时停用复制。 按以下新条件处理 若改成输入时自动更新，还需要哪个状态？ 列空输入、输入中、已更新与清空四个状态。<br>
Original task — Build an offline single-file web page. Paste one name per line. Trim outer whitespace, ignore blank lines, number in order, retain identical names and show a total. No network calls. Reference — After editing, show “Process again” and disable copy temporarily. Apply this change — What changes with live updates? Cover empty, editing, current and cleared states.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“动态页面”这一步，用一个小例子说明响应式更新。指出我能在成品中找到的线索。

Build an on-device article outline. Show reactive update in a small example for dynamic pages. Name a clue I can find in the result.

**中阶 · Intermediate**　把“输入变动后自动刷新依赖它的结果”用在[我的动态插入标题测试]里。给出运用响应式更新之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my late heading test] — Refresh dependent output when the input changes. Show before and after versions for reactive update. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的动态插入标题测试]。按“输入变动后自动刷新依赖它的结果”判断响应式更新是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my late heading test] for reactive update. Apply this definition — Refresh dependent output when the input changes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 实时计算会缩短等待过程，空值和复制失败仍会发生。要让使用者知道当前结果对应哪次输入。

In the illustrated case — Live computation shortens waiting, while empty input and copy failure remain. Show which input the current output reflects.

[↑ 67.08](#67-08) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-43"></a>

### 防抖 · Debounce

[67.08　动态页面 · Dynamic pages](project-67.md#s08)　·　`o16.43`

等输入暂停再执行。<br>
Run after activity pauses.

![防抖 · Debounce](../06-编程与数据/16-小工具开发/figures/16-43.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「防抖」， 停止输入后再筛选。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Debounce”. Filter after typing pauses. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“动态页面”这一步，用一个小例子说明防抖。指出我能在成品中找到的线索。

Build an on-device article outline. Show debounce in a small example for dynamic pages. Name a clue I can find in the result.

**中阶 · Intermediate**　把“等输入暂停再执行”用在[我的动态插入标题测试]里。给出运用防抖之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my late heading test] — Run after activity pauses. Show before and after versions for debounce. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的动态插入标题测试]。按“等输入暂停再执行”判断防抖是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my late heading test] for debounce. Apply this definition — Run after activity pauses. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 合并连续触发。

In the illustrated case — Coalesces bursts.

[↑ 67.08](#67-08) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-44"></a>

### 节流 · Throttle

[67.08　动态页面 · Dynamic pages](project-67.md#s08)　·　`o16.44`

限制单位时间调用频率。<br>
Limit invocation rate.

![节流 · Throttle](../06-编程与数据/16-小工具开发/figures/16-44.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「节流」， 限制滚动统计刷新。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Throttle”. Limit scroll updates. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“动态页面”这一步，用一个小例子说明节流。指出我能在成品中找到的线索。

Build an on-device article outline. Show throttle in a small example for dynamic pages. Name a clue I can find in the result.

**中阶 · Intermediate**　把“限制单位时间调用频率”用在[我的动态插入标题测试]里。给出运用节流之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my late heading test] — Limit invocation rate. Show before and after versions for throttle. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的动态插入标题测试]。按“限制单位时间调用频率”判断节流是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my late heading test] for throttle. Apply this definition — Limit invocation rate. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 连续滚动仍有反馈。

In the illustrated case — Maintains periodic feedback.

[↑ 67.08](#67-08) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-55"></a>

### 事件冒泡 · Event bubbling

[67.08　动态页面 · Dynamic pages](project-67.md#s08)　·　`o16.55`

事件由目标沿祖先传播。<br>
Event travels up ancestors.

![事件冒泡 · Event bubbling](../06-编程与数据/16-小工具开发/figures/16-55.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「事件冒泡」，记录点击经过的层级。 展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Event bubbling”. Trace a click path. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“动态页面”这一步，用一个小例子说明事件冒泡。指出我能在成品中找到的线索。

Build an on-device article outline. Show event bubbling in a small example for dynamic pages. Name a clue I can find in the result.

**中阶 · Intermediate**　把“事件由目标沿祖先传播”用在[我的动态插入标题测试]里。给出运用事件冒泡之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my late heading test] — Event travels up ancestors. Show before and after versions for event bubbling. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的动态插入标题测试]。按“事件由目标沿祖先传播”判断事件冒泡是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my late heading test] for event bubbling. Apply this definition — Event travels up ancestors. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 嵌套可能重复响应。

In the illustrated case — Nested handlers can repeat work.

[↑ 67.08](#67-08) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-56"></a>

### 事件委托 · Event delegation

[67.08　动态页面 · Dynamic pages](project-67.md#s08)　·　`o16.56`

父级统一处理后代事件。<br>
Ancestor handles descendant events.

![事件委托 · Event delegation](../06-编程与数据/16-小工具开发/figures/16-56.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「事件委托」，在列表监听新增行。 展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Event delegation”. Handle new rows at list level. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“动态页面”这一步，用一个小例子说明事件委托。指出我能在成品中找到的线索。

Build an on-device article outline. Show event delegation in a small example for dynamic pages. Name a clue I can find in the result.

**中阶 · Intermediate**　把“父级统一处理后代事件”用在[我的动态插入标题测试]里。给出运用事件委托之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my late heading test] — Ancestor handles descendant events. Show before and after versions for event delegation. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的动态插入标题测试]。按“父级统一处理后代事件”判断事件委托是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my late heading test] for event delegation. Apply this definition — Ancestor handles descendant events. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 动态行无需逐个绑定。

In the illustrated case — Dynamic rows share handling.

[↑ 67.08](#67-08) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-22"></a>

### 路由 · Routing

[67.08　动态页面 · Dynamic pages](project-67.md#s08)　·　`T61.22`

让地址指向正确页面或处理逻辑。<br>
Map a location to a page or handler.

![路由 · Routing](figures/px-61-22.png)

路径 → 匹配 → 指南 · guide → Match → Guide

**初阶 · Beginner**　给长文页面做本地阅读目录。用“路径 → 匹配 → 指南”演示路由，让我指出在哪一步可以看出效果。

Build an on-device article outline. Show routing with “guide → Match → Guide”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对动态页面，把“路径 → 匹配 → 指南”换成[我的材料]里的例子。保留路由的关键关系，做出动态插入标题测试并标一处可能失败的地方。

For dynamic pages, adapt “guide → Match → Guide” to [my material]. Show how routing works in the new case. Produce this evidence — late heading test. Mark one possible failure.

**高阶 · Advanced**　作为扩展开发者，审查[我的动态插入标题测试]中的路由。已知“直接打开链接也要落到正确位置”。测试直达、返回、刷新与不存在的路径，记录当前卡是否一致。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an extension developer, review routing in [my late heading test]. Use this criterion — Direct links must reach the same destination. Test direct entry, back, reload and a missing route. Check selected card identity. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　直接打开链接也要落到正确位置。

Direct links must reach the same destination.

[↑ 67.08](#67-08) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="67-09"></a>

## 67.09　跨组件消息 · Inter-component messages

**本节交付 · Deliverable**　消息样本 · message sample

[消息传递 · Message passing](#t67-04) · [参数校验 · Parameter validation](#11-05) · [序列化 · Serialization](#o16-53) · [反序列化 · Deserialization](#o16-54)

<a id="t67-04"></a>

### 消息传递 · Message passing

[67.09　跨组件消息 · Inter-component messages](project-67.md#s09)　·　`T67.04`

让扩展不同部分交换结构化信息。<br>
Exchange structured messages between components.

![消息传递 · Message passing](figures/px-67-04.png)

面板 → 请求 → 列表 · Panel → Request → Items

**初阶 · Beginner**　给长文页面做本地阅读目录。用“面板 → 请求 → 列表”演示消息传递，让我指出在哪一步可以看出效果。

Build an on-device article outline. Show message passing with “Panel → Request → Items”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对跨组件消息，把“面板 → 请求 → 列表”换成[我的材料]里的例子。保留消息传递的关键关系，做出消息样本并标一处可能失败的地方。

For inter-component messages, adapt “Panel → Request → Items” to [my material]. Show how message passing works in the new case. Produce this evidence — message sample. Mark one possible failure.

**高阶 · Advanced**　作为扩展开发者，审查[我的消息样本]中的消息传递。已知“区分发起方与接收方才能定位丢失回复”。连续发出两次读取，追到每个回复的请求号。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an extension developer, review message passing in [my message sample]. Use this criterion — Separate endpoints to trace missing replies. Trace two read requests to their matching replies. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　区分发起方与接收方才能定位丢失回复。

Separate endpoints to trace missing replies.

[↑ 67.09](#67-09) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-05"></a>

### 参数校验 · Parameter validation

[67.09　跨组件消息 · Inter-component messages](project-67.md#s09)　·　`11.05`

检查工具入参类型取值范围是否合法。<br>
Checking that tool inputs have valid types and ranges.

![参数校验 · Parameter validation](figures/11-05.png)

**初阶 · Beginner**　给长文页面做本地阅读目录。在“跨组件消息”这一步，用一个小例子说明参数校验。指出我能在成品中找到的线索。

Build an on-device article outline. Show parameter validation in a small example for inter-component messages. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出消息样本，标出参数校验的依据。原练习是“在调用前用模式校验日期格式与必填字段”。写出迁移到跨组件消息时必须改动的一个假设。

Use [my inputs] to produce this evidence — message sample. Mark an example of parameter validation. Compare with the reference exercise “Validate date formats and required fields against a schema before calling”. Which assumption changes for inter-component messages?

**高阶 · Advanced**　请以扩展开发者的视角审查[我的消息样本]。按“检查工具入参类型取值范围是否合法”判断参数校验是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my message sample] for parameter validation. Apply this definition — Checking that tool inputs have valid types and ranges. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　非法参数会让工具报错或写入脏数据。

Invalid parameters cause tool errors or dirty data writes.

[↑ 67.09](#67-09) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-53"></a>

### 序列化 · Serialization

[67.09　跨组件消息 · Inter-component messages](project-67.md#s09)　·　`o16.53`

把数据转成可保存形式。<br>
Encoding data for storage.

![序列化 · Serialization](../06-编程与数据/16-小工具开发/figures/16-53.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「序列化」，把条目转成JSON。 展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Serialization”. Encode records as JSON. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“跨组件消息”这一步，用一个小例子说明序列化。指出我能在成品中找到的线索。

Build an on-device article outline. Show serialization in a small example for inter-component messages. Name a clue I can find in the result.

**中阶 · Intermediate**　把“把数据转成可保存形式”用在[我的消息样本]里。给出运用序列化之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my message sample] — Encoding data for storage. Show before and after versions for serialization. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的消息样本]。按“把数据转成可保存形式”判断序列化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my message sample] for serialization. Apply this definition — Encoding data for storage. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 对象需跨存储边界。

In the illustrated case — Objects cross storage boundaries.

[↑ 67.09](#67-09) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-54"></a>

### 反序列化 · Deserialization

[67.09　跨组件消息 · Inter-component messages](project-67.md#s09)　·　`o16.54`

从保存形式还原数据。<br>
Rebuilding saved data.

![反序列化 · Deserialization](../06-编程与数据/16-小工具开发/figures/16-54.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「反序列化」，读取后验证字段。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Deserialization”. Check fields after parsing. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“跨组件消息”这一步，用一个小例子说明反序列化。指出我能在成品中找到的线索。

Build an on-device article outline. Show deserialization in a small example for inter-component messages. Name a clue I can find in the result.

**中阶 · Intermediate**　把“从保存形式还原数据”用在[我的消息样本]里。给出运用反序列化之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my message sample] — Rebuilding saved data. Show before and after versions for deserialization. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的消息样本]。按“从保存形式还原数据”判断反序列化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my message sample] for deserialization. Apply this definition — Rebuilding saved data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 语法正确也可能缺项。

In the illustrated case — Valid syntax can lack fields.

[↑ 67.09](#67-09) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="67-10"></a>

## 67.10　后台生命周期 · Background lifecycle

**本节交付 · Deliverable**　休眠重开记录 · wake-up trace

[扩展服务工作线程 · Extension service worker](#t67-05) · [生命周期钩子 · Lifecycle hook](#06-05) · [生命周期 · Lifecycle](#o17-18) · [事件监听器 · Event listener](#o17-19) · [资源释放 · Resource cleanup](#o17-32)

<a id="t67-05"></a>

### 扩展服务工作线程 · Extension service worker

[67.10　后台生命周期 · Background lifecycle](project-67.md#s10)　·　`T67.05`

按事件唤起的后台处理环境。<br>
An event-driven background context.

![扩展服务工作线程 · Extension service worker](figures/px-67-05.png)

唤起 → 处理 → 休眠 · Wake → Handle → Idle

**初阶 · Beginner**　给长文页面做本地阅读目录。用“唤起 → 处理 → 休眠”演示扩展服务工作线程，让我指出在哪一步可以看出效果。

Build an on-device article outline. Show extension service worker with “Wake → Handle → Idle”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对后台生命周期，把“唤起 → 处理 → 休眠”换成[我的材料]里的例子。保留扩展服务工作线程的关键关系，做出休眠重开记录并标一处可能失败的地方。

For background lifecycle, adapt “Wake → Handle → Idle” to [my material]. Show how extension service worker works in the new case. Produce this evidence — wake-up trace. Mark one possible failure.

**高阶 · Advanced**　作为扩展开发者，审查[我的休眠重开记录]中的扩展服务工作线程。已知“跨事件数据不能只靠临时变量”。后台休眠后继续跳转，检查丢失的临时状态。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an extension developer, review extension service worker in [my wake-up trace]. Use this criterion — Transient variables may not survive later events. Resume navigation after idle and check transient state. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　跨事件数据不能只靠临时变量。

Transient variables may not survive later events.

[↑ 67.10](#67-10) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-05"></a>

### 生命周期钩子 · Lifecycle hook

[67.10　后台生命周期 · Background lifecycle](project-67.md#s10)　·　`06.05`

组件创建更新销毁时的回调时机。<br>
Callback timing during component creation update and teardown.

![生命周期钩子 · Lifecycle hook](figures/06-05.png)

**初阶 · Beginner**　给长文页面做本地阅读目录。在“后台生命周期”这一步，用一个小例子说明生命周期钩子。指出我能在成品中找到的线索。

Build an on-device article outline. Show lifecycle hook in a small example for background lifecycle. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出休眠重开记录，标出生命周期钩子的依据。原练习是“标出移动应用进入后台和恢复时保存与重读草稿的位置”。写出迁移到后台生命周期时必须改动的一个假设。

Use [my inputs] to produce this evidence — wake-up trace. Mark an example of lifecycle hook. Compare with the reference exercise “Mark where the app saves and restores a draft across background and resume events”. Which assumption changes for background lifecycle?

**高阶 · Advanced**　请以扩展开发者的视角审查[我的休眠重开记录]。按“组件创建更新销毁时的回调时机”判断生命周期钩子是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my wake-up trace] for lifecycle hook. Apply this definition — Callback timing during component creation update and teardown. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　过早读取未布局元素会得到零宽高。

Reading unmounted elements returns zero dimensions.

[↑ 67.10](#67-10) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-18"></a>

### 生命周期 · Lifecycle

[67.10　后台生命周期 · Background lifecycle](project-67.md#s10)　·　`o17.18`

组件从创建、打开到关闭或销毁的过程。<br>
Stages from creation and opening to closure or disposal.

![生命周期 · Lifecycle](../06-编程与数据/17-报错排查/figures/17-18.png)

图例练习 · Illustration exercise<br>
计数器重复加一。本地练习页，首次点击加一，第二次打开面板后每点加二。 写最短重现步骤。对照只点击与先重开再点击。<br>
Double increment. Local demo. One click adds one until panel reopens, then adds two. Write minimal repro steps. Compare click only with reopen then click.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“后台生命周期”这一步，用一个小例子说明生命周期。指出我能在成品中找到的线索。

Build an on-device article outline. Show lifecycle in a small example for background lifecycle. Name a clue I can find in the result.

**中阶 · Intermediate**　把“组件从创建、打开到关闭或销毁的过程”用在[我的休眠重开记录]里。给出运用生命周期之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my wake-up trace] — Stages from creation and opening to closure or disposal. Show before and after versions for lifecycle. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的休眠重开记录]。按“组件从创建、打开到关闭或销毁的过程”判断生命周期是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my wake-up trace] for lifecycle. Apply this definition — Stages from creation and opening to closure or disposal. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 面板生命周期可能改变绑定次数。保留原行为便于对照。

In the illustrated case — Panel lifecycle may change bindings. Preserved behavior supports comparison.

[↑ 67.10](#67-10) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-19"></a>

### 事件监听器 · Event listener

[67.10　后台生命周期 · Background lifecycle](project-67.md#s10)　·　`o17.19`

事件发生时被通知执行的函数或对象。<br>
A function or object notified when an event occurs.

![事件监听器 · Event listener](../06-编程与数据/17-报错排查/figures/17-19.png)

图例练习 · Illustration exercise<br>
计数器重复加一。本地练习页，首次点击加一，第二次打开面板后每点加二。 检查监听与更新次数。分别记录一次点击进入处理器几次和写入几次。<br>
Double increment. Local demo. One click adds one until panel reopens, then adds two. Count callbacks and updates. Count handler entries and writes per click.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“后台生命周期”这一步，用一个小例子说明事件监听器。指出我能在成品中找到的线索。

Build an on-device article outline. Show event listener in a small example for background lifecycle. Name a clue I can find in the result.

**中阶 · Intermediate**　把“事件发生时被通知执行的函数或对象”用在[我的休眠重开记录]里。给出运用事件监听器之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my wake-up trace] — A function or object notified when an event occurs. Show before and after versions for event listener. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的休眠重开记录]。按“事件发生时被通知执行的函数或对象”判断事件监听器是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my wake-up trace] for event listener. Apply this definition — A function or object notified when an event occurs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 只看结果分不清重复绑定与重复计算。保留原行为便于对照。

In the illustrated case — Output alone cannot separate double binding from double calculation. Preserved behavior supports comparison.

[↑ 67.10](#67-10) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-32"></a>

### 资源释放 · Resource cleanup

[67.10　后台生命周期 · Background lifecycle](project-67.md#s10)　·　`o17.32`

用完后关闭文件等资源。<br>
Releasing resources such as open files after use.

![资源释放 · Resource cleanup](../06-编程与数据/17-报错排查/figures/17-32.png)

图例练习 · Illustration exercise<br>
本地Python练习。项目里有data/list.txt， 脚本放在项目根目录， 换目录运行时读取相对路径报FileNotFoundError。确保文件关闭。 使用with打开文件，说明读取异常时如何退出。<br>
Local Python exercise. The project contains data/list.txt and a root-level script. Reading the relative path from another directory raises FileNotFoundError. Ensure the file closes. Use a with block and explain exit on read failure.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“后台生命周期”这一步，用一个小例子说明资源释放。指出我能在成品中找到的线索。

Build an on-device article outline. Show resource cleanup in a small example for background lifecycle. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用完后关闭文件等资源”用在[我的休眠重开记录]里。给出运用资源释放之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my wake-up trace] — Releasing resources such as open files after use. Show before and after versions for resource cleanup. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的休眠重开记录]。按“用完后关闭文件等资源”判断资源释放是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my wake-up trace] for resource cleanup. Apply this definition — Releasing resources such as open files after use. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 异常路径也必须结束对文件的占用。

In the illustrated case — Failure paths also need to release files.

[↑ 67.10](#67-10) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="67-11"></a>

## 67.11　偏好存储 · Preferences

**本节交付 · Deliverable**　设置恢复记录 · restored preferences

[本地持久化 · Local persistence](#o16-15) · [内存状态 · In-memory state](#o16-25)

<a id="o16-15"></a>

### 本地持久化 · Local persistence

[67.11　偏好存储 · Preferences](project-67.md#s11)　·　`o16.15`

让数据留在设备上并跨页面刷新保存。<br>
Store data on the device across page reloads.

![本地持久化 · Local persistence](../06-编程与数据/16-小工具开发/figures/16-15.png)

图例练习 · Illustration exercise<br>
原任务 做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号， 同名者都保留，显示总人数。不要联网。 参考片段 清空后可撤销一次，选择彻底清除后同时丢弃撤销缓存。 按以下新条件处理 若需要刷新后恢复，必须重新说明哪项存储约定？ 对照仅内存和本地保存的清除入口、期限和说明。<br>
Original task — Build an offline single-file web page. Paste one name per line. Trim outer whitespace, ignore blank lines, number in order, retain identical names and show a total. No network calls. Reference — A normal clear can be undone once. A full page purge discards the undo buffer too. Apply this change — What if refreshing must restore the list? Compare memory-only and local retention with deletion controls, duration and notice.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“偏好存储”这一步，用一个小例子说明本地持久化。指出我能在成品中找到的线索。

Build an on-device article outline. Show local persistence in a small example for preferences. Name a clue I can find in the result.

**中阶 · Intermediate**　把“让数据留在设备上并跨页面刷新保存”用在[我的设置恢复记录]里。给出运用本地持久化之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my restored preferences] — Store data on the device across page reloads. Show before and after versions for local persistence. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的设置恢复记录]。按“让数据留在设备上并跨页面刷新保存”判断本地持久化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my restored preferences] for local persistence. Apply this definition — Store data on the device across page reloads. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 跨刷新恢复意味着数据比当前页面活得更久。使用者需要知道谁还能看到名单以及怎样清除。

In the illustrated case — Restoration outlives the page. Users need to know who can still see the list and how to clear it.

[↑ 67.11](#67-11) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-25"></a>

### 内存状态 · In-memory state

[67.11　偏好存储 · Preferences](project-67.md#s11)　·　`o16.25`

只在当前运行环境中保留的数据。<br>
Data retained in the current running instance.

![内存状态 · In-memory state](../06-编程与数据/16-小工具开发/figures/16-25.png)

图例练习 · Illustration exercise<br>
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。 说明名单保存在哪。仅在当前页面变量中维护结果，不写持久存储。<br>
Build an offline web grouper. Take one name per line, skip blanks and alternate between two groups. Keep duplicates. Explain where names live. Keep results in page variables without persistent storage.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“偏好存储”这一步，用一个小例子说明内存状态。指出我能在成品中找到的线索。

Build an on-device article outline. Show in-memory state in a small example for preferences. Name a clue I can find in the result.

**中阶 · Intermediate**　把“只在当前运行环境中保留的数据”用在[我的设置恢复记录]里。给出运用内存状态之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my restored preferences] — Data retained in the current running instance. Show before and after versions for in-memory state. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的设置恢复记录]。按“只在当前运行环境中保留的数据”判断内存状态是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my restored preferences] for in-memory state. Apply this definition — Data retained in the current running instance. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 短期任务无需跨会话保留名单。

In the illustrated case — A short task needs no cross-session roster.

[↑ 67.11](#67-11) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="67-12"></a>

## 67.12　竞态与故障 · Races and errors

**本节交付 · Deliverable**　旧响应丢弃证据 · stale response check

[异步任务 · Async task](#o16-59) · [异步结果对象 · Promise](#o16-60) · [异步等待 · Async/await](#o16-61) · [竞态条件 · Race condition](#o16-62) · [请求序号 · Request sequence number](#o16-63) · [状态机 · State machine](#o16-64) · [异常传播 · Error propagation](#o16-65) · [超时 · Timeout](#o17-74)

<a id="o16-59"></a>

### 异步任务 · Async task

[67.12　竞态与故障 · Races and errors](project-67.md#s12)　·　`o16.59`

结果稍后到达的工作。<br>
Work completing later.

![异步任务 · Async task](../06-编程与数据/16-小工具开发/figures/16-59.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「异步任务」，标出发起和完成顺序。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Async task”. Trace start and finish order. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“竞态与故障”这一步，用一个小例子说明异步任务。指出我能在成品中找到的线索。

Build an on-device article outline. Show async task in a small example for races and errors. Name a clue I can find in the result.

**中阶 · Intermediate**　把“结果稍后到达的工作”用在[我的旧响应丢弃证据]里。给出运用异步任务之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my stale response check] — Work completing later. Show before and after versions for async task. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的旧响应丢弃证据]。按“结果稍后到达的工作”判断异步任务是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my stale response check] for async task. Apply this definition — Work completing later. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 两种顺序可能相反。

In the illustrated case — Orders can reverse.

[↑ 67.12](#67-12) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-60"></a>

### 异步结果对象 · Promise

[67.12　竞态与故障 · Races and errors](project-67.md#s12)　·　`o16.60`

表示未来成功或失败的对象。<br>
Object representing eventual outcome.

![异步结果对象 · Promise](../06-编程与数据/16-小工具开发/figures/16-60.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「异步结果对象」，处理两种结果。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Promise”. Handle fulfillment and rejection. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“竞态与故障”这一步，用一个小例子说明异步结果对象。指出我能在成品中找到的线索。

Build an on-device article outline. Show promise in a small example for races and errors. Name a clue I can find in the result.

**中阶 · Intermediate**　把“表示未来成功或失败的对象”用在[我的旧响应丢弃证据]里。给出运用异步结果对象之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my stale response check] — Object representing eventual outcome. Show before and after versions for promise. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的旧响应丢弃证据]。按“表示未来成功或失败的对象”判断异步结果对象是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my stale response check] for promise. Apply this definition — Object representing eventual outcome. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 失败也需更新界面。

In the illustrated case — Failures need UI handling.

[↑ 67.12](#67-12) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-61"></a>

### 异步等待 · Async/await

[67.12　竞态与故障 · Races and errors](project-67.md#s12)　·　`o16.61`

顺序书写异步流程。<br>
Sequential syntax for asynchronous work.

![异步等待 · Async/await](../06-编程与数据/16-小工具开发/figures/16-61.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「异步等待」，分开两次调用。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Async/await”. Separate the invocations. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“竞态与故障”这一步，用一个小例子说明异步等待。指出我能在成品中找到的线索。

Build an on-device article outline. Show async/await in a small example for races and errors. Name a clue I can find in the result.

**中阶 · Intermediate**　把“顺序书写异步流程”用在[我的旧响应丢弃证据]里。给出运用异步等待之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my stale response check] — Sequential syntax for asynchronous work. Show before and after versions for async/await. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的旧响应丢弃证据]。按“顺序书写异步流程”判断异步等待是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my stale response check] for async/await. Apply this definition — Sequential syntax for asynchronous work. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 单次等待不排列所有调用。

In the illustrated case — Await does not order separate calls.

[↑ 67.12](#67-12) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-62"></a>

### 竞态条件 · Race condition

[67.12　竞态与故障 · Races and errors](project-67.md#s12)　·　`o16.62`

结果依赖非确定顺序。<br>
Outcome depends on timing.

![竞态条件 · Race condition](../06-编程与数据/16-小工具开发/figures/16-62.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「竞态条件」，强制首个读取较慢。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Race condition”. Delay the first read. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“竞态与故障”这一步，用一个小例子说明竞态条件。指出我能在成品中找到的线索。

Build an on-device article outline. Show race condition in a small example for races and errors. Name a clue I can find in the result.

**中阶 · Intermediate**　把“结果依赖非确定顺序”用在[我的旧响应丢弃证据]里。给出运用竞态条件之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my stale response check] — Outcome depends on timing. Show before and after versions for race condition. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的旧响应丢弃证据]。按“结果依赖非确定顺序”判断竞态条件是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my stale response check] for race condition. Apply this definition — Outcome depends on timing. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 暴露过期覆盖。

In the illustrated case — Reveals stale overwrite.

[↑ 67.12](#67-12) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-63"></a>

### 请求序号 · Request sequence number

[67.12　竞态与故障 · Races and errors](project-67.md#s12)　·　`o16.63`

给每次请求递增编号。<br>
Monotonic operation ID.

![请求序号 · Request sequence number](../06-编程与数据/16-小工具开发/figures/16-63.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「请求序号」，只接受最新编号。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Request sequence number”. Accept latest ID only. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“竞态与故障”这一步，用一个小例子说明请求序号。指出我能在成品中找到的线索。

Build an on-device article outline. Show request sequence number in a small example for races and errors. Name a clue I can find in the result.

**中阶 · Intermediate**　把“给每次请求递增编号”用在[我的旧响应丢弃证据]里。给出运用请求序号之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my stale response check] — Monotonic operation ID. Show before and after versions for request sequence number. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的旧响应丢弃证据]。按“给每次请求递增编号”判断请求序号是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my stale response check] for request sequence number. Apply this definition — Monotonic operation ID. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 完成顺序不可控。

In the illustrated case — Completion order varies.

[↑ 67.12](#67-12) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-64"></a>

### 状态机 · State machine

[67.12　竞态与故障 · Races and errors](project-67.md#s12)　·　`o16.64`

允许的状态及转换。<br>
Allowed states and transitions.

![状态机 · State machine](../06-编程与数据/16-小工具开发/figures/16-64.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「状态机」，列空闲读取成功失败。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “State machine”. List idle loading success failure. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“竞态与故障”这一步，用一个小例子说明状态机。指出我能在成品中找到的线索。

Build an on-device article outline. Show state machine in a small example for races and errors. Name a clue I can find in the result.

**中阶 · Intermediate**　把“允许的状态及转换”用在[我的旧响应丢弃证据]里。给出运用状态机之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my stale response check] — Allowed states and transitions. Show before and after versions for state machine. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的旧响应丢弃证据]。按“允许的状态及转换”判断状态机是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my stale response check] for state machine. Apply this definition — Allowed states and transitions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 防止状态冲突。

In the illustrated case — Prevents contradictions.

[↑ 67.12](#67-12) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-65"></a>

### 异常传播 · Error propagation

[67.12　竞态与故障 · Races and errors](project-67.md#s12)　·　`o16.65`

错误沿调用关系传递。<br>
Errors travel through calls.

![异常传播 · Error propagation](../06-编程与数据/16-小工具开发/figures/16-65.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「异常传播」，指定哪层显示提示。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Error propagation”. Choose error display layer. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“竞态与故障”这一步，用一个小例子说明异常传播。指出我能在成品中找到的线索。

Build an on-device article outline. Show error propagation in a small example for races and errors. Name a clue I can find in the result.

**中阶 · Intermediate**　把“错误沿调用关系传递”用在[我的旧响应丢弃证据]里。给出运用异常传播之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my stale response check] — Errors travel through calls. Show before and after versions for error propagation. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的旧响应丢弃证据]。按“错误沿调用关系传递”判断异常传播是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my stale response check] for error propagation. Apply this definition — Errors travel through calls. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 避免重复弹窗。

In the illustrated case — Avoids duplicate messages.

[↑ 67.12](#67-12) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-74"></a>

### 超时 · Timeout

[67.12　竞态与故障 · Races and errors](project-67.md#s12)　·　`o17.74`

等待超过设定期限。<br>
Wait exceeded a limit.

![超时 · Timeout](../06-编程与数据/17-报错排查/figures/17-74.png)

图例练习 · Illustration exercise<br>
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「超时」， 记录超时前最后步骤。展示关键一步和预期结果。<br>
A local export test passes alone but sometimes fails in the suite using a shared temp name. Focus on “Timeout”. Log last completed step. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“竞态与故障”这一步，用一个小例子说明超时。指出我能在成品中找到的线索。

Build an on-device article outline. Show timeout in a small example for races and errors. Name a clue I can find in the result.

**中阶 · Intermediate**　把“等待超过设定期限”用在[我的旧响应丢弃证据]里。给出运用超时之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my stale response check] — Wait exceeded a limit. Show before and after versions for timeout. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的旧响应丢弃证据]。按“等待超过设定期限”判断超时是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my stale response check] for timeout. Apply this definition — Wait exceeded a limit. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 延长等待可能遮住问题。

In the illustrated case — Longer waits can hide faults.

[↑ 67.12](#67-12) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="67-13"></a>

## 67.13　大文档性能 · Large documents

**本节交付 · Deliverable**　长文响应计时 · long article timing

[时间复杂度 · Time complexity](#06-02) · [空间复杂度 · Space complexity](#o16-72)

<a id="06-02"></a>

### 时间复杂度 · Time complexity

[67.13　大文档性能 · Large documents](project-67.md#s13)　·　`06.02`

输入规模增长时运行步数的增长趋势。<br>
How operation count grows with input size.

![时间复杂度 · Time complexity](figures/06-02.png)

**初阶 · Beginner**　给长文页面做本地阅读目录。在“大文档性能”这一步，用一个小例子说明时间复杂度。指出我能在成品中找到的线索。

Build an on-device article outline. Show time complexity in a small example for large documents. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出长文响应计时，标出时间复杂度的依据。原练习是“分别统计输入翻倍后两种实现的主要操作次数，解释增长阶”。写出迁移到大文档性能时必须改动的一个假设。

Use [my inputs] to produce this evidence — long article timing. Mark an example of time complexity. Compare with the reference exercise “Count dominant operations when input doubles in two implementations and explain the growth order”. Which assumption changes for large documents?

**高阶 · Advanced**　请以扩展开发者的视角审查[我的长文响应计时]。按“输入规模增长时运行步数的增长趋势”判断时间复杂度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my long article timing] for time complexity. Apply this definition — How operation count grows with input size. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看常数忽略阶数会在大数据量下误判性能。

Ignoring growth class misjudges performance at scale.

[↑ 67.13](#67-13) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-72"></a>

### 空间复杂度 · Space complexity

[67.13　大文档性能 · Large documents](project-67.md#s13)　·　`o16.72`

输入变大时内存需求的趋势。<br>
How memory scales with input.

![空间复杂度 · Space complexity](../06-编程与数据/16-小工具开发/figures/16-72.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「空间复杂度」，比较整文件与分块读取。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Space complexity”. Compare whole and chunked reading. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“大文档性能”这一步，用一个小例子说明空间复杂度。指出我能在成品中找到的线索。

Build an on-device article outline. Show space complexity in a small example for large documents. Name a clue I can find in the result.

**中阶 · Intermediate**　把“输入变大时内存需求的趋势”用在[我的长文响应计时]里。给出运用空间复杂度之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my long article timing] — How memory scales with input. Show before and after versions for space complexity. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的长文响应计时]。按“输入变大时内存需求的趋势”判断空间复杂度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my long article timing] for space complexity. Apply this definition — How memory scales with input. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 大文件可能挤占内存。

In the illustrated case — Large files strain memory.

[↑ 67.13](#67-13) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="67-14"></a>

## 67.14　测试页面与复现 · Fixtures and reproduction

**本节交付 · Deliverable**　无标题回归样页 · no-heading fixture

[最小可复现示例 · Minimal reproducible example · MRE](#o17-6) · [复现步骤 · Steps to reproduce](#o17-10) · [测试夹具 · Test fixture](#o17-26) · [差分测试 · Differential testing](#o17-64) · [边界条件 · Edge case](#06-12)

<a id="o17-6"></a>

### 最小可复现示例 · Minimal reproducible example · MRE

[67.14　测试页面与复现 · Fixtures and reproduction](project-67.md#s14)　·　`o17.6`

仍能稳定触发同一问题的精简样例。<br>
A reduced example that still triggers the issue.

![最小可复现示例 · Minimal reproducible example · MRE](../06-编程与数据/17-报错排查/figures/17-06.png)

图例练习 · Illustration exercise<br>
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读， 07/04/2026报格式错误。 设计两轮测试。先只换分隔符，再只换字段顺序。<br>
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026 fails. Design two test rounds. Vary delimiter then order separately.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“测试页面与复现”这一步，用一个小例子说明最小可复现示例。指出我能在成品中找到的线索。

Build an on-device article outline. Show minimal reproducible example · MRE in a small example for fixtures and reproduction. Name a clue I can find in the result.

**中阶 · Intermediate**　把“仍能稳定触发同一问题的精简样例”用在[我的无标题回归样页]里。给出运用最小可复现示例之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my no-heading fixture] — A reduced example that still triggers the issue. Show before and after versions for minimal reproducible example · MRE. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的无标题回归样页]。按“仍能稳定触发同一问题的精简样例”判断最小可复现示例是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my no-heading fixture] for minimal reproducible example · MRE. Apply this definition — A reduced example that still triggers the issue. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 原例同时改变了两个因素。日期解析成功也可能写错月份。

In the illustrated case — The original changes two variables. Parsing may silently swap month and day.

[↑ 67.14](#67-14) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-10"></a>

### 复现步骤 · Steps to reproduce

[67.14　测试页面与复现 · Fixtures and reproduction](project-67.md#s14)　·　`o17.10`

他人从初始状态重现现象的操作顺序。<br>
Actions that recreate the behavior from a known state.

![复现步骤 · Steps to reproduce](../06-编程与数据/17-报错排查/figures/17-10.png)

图例练习 · Illustration exercise<br>
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读， 07/04/2026报格式错误。 总结排查结果。分别记录已知复现、候选改动和未跑用例。<br>
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026 fails. Summarize findings. Separate known report, proposed patch and unrun tests.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“测试页面与复现”这一步，用一个小例子说明复现步骤。指出我能在成品中找到的线索。

Build an on-device article outline. Show steps to reproduce in a small example for fixtures and reproduction. Name a clue I can find in the result.

**中阶 · Intermediate**　把“他人从初始状态重现现象的操作顺序”用在[我的无标题回归样页]里。给出运用复现步骤之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my no-heading fixture] — Actions that recreate the behavior from a known state. Show before and after versions for steps to reproduce. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的无标题回归样页]。按“他人从初始状态重现现象的操作顺序”判断复现步骤是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my no-heading fixture] for steps to reproduce. Apply this definition — Actions that recreate the behavior from a known state. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 接手者要知道还不能宣告什么？日期解析成功也可能写错月份。

In the illustrated case — A maintainer needs unresolved limits. Parsing may silently swap month and day.

[↑ 67.14](#67-14) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-26"></a>

### 测试夹具 · Test fixture

[67.14　测试页面与复现 · Fixtures and reproduction](project-67.md#s14)　·　`o17.26`

复测需要的已知数据和环境。<br>
Known data and environment for repeated tests.

![测试夹具 · Test fixture](../06-编程与数据/17-报错排查/figures/17-26.png)

图例练习 · Illustration exercise<br>
本地Python练习。项目里有data/list.txt， 脚本放在项目根目录， 换目录运行时读取相对路径报FileNotFoundError。搭建临时样例。 在临时目录建立同样层级并写入一行已知内容。<br>
Local Python exercise. The project contains data/list.txt and a root-level script. Reading the relative path from another directory raises FileNotFoundError. Create a temporary fixture. Mirror the tree in a temporary directory with one known line.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“测试页面与复现”这一步，用一个小例子说明测试夹具。指出我能在成品中找到的线索。

Build an on-device article outline. Show test fixture in a small example for fixtures and reproduction. Name a clue I can find in the result.

**中阶 · Intermediate**　把“复测需要的已知数据和环境”用在[我的无标题回归样页]里。给出运用测试夹具之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my no-heading fixture] — Known data and environment for repeated tests. Show before and after versions for test fixture. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的无标题回归样页]。按“复测需要的已知数据和环境”判断测试夹具是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my no-heading fixture] for test fixture. Apply this definition — Known data and environment for repeated tests. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 可控数据便于区分路径错和内容错。

In the illustrated case — Controlled input isolates location from data problems.

[↑ 67.14](#67-14) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-64"></a>

### 差分测试 · Differential testing

[67.14　测试页面与复现 · Fixtures and reproduction](project-67.md#s14)　·　`o17.64`

比较两实现同输入输出。<br>
Compare implementations on shared input.

![差分测试 · Differential testing](../06-编程与数据/17-报错排查/figures/17-64.png)

图例练习 · Illustration exercise<br>
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 围绕「差分测试」，对比旧版结果。展示关键一步和预期结果。<br>
Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Focus on “Differential testing”. Compare older implementation. Show the key step and its result.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“测试页面与复现”这一步，用一个小例子说明差分测试。指出我能在成品中找到的线索。

Build an on-device article outline. Show differential testing in a small example for fixtures and reproduction. Name a clue I can find in the result.

**中阶 · Intermediate**　把“比较两实现同输入输出”用在[我的无标题回归样页]里。给出运用差分测试之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my no-heading fixture] — Compare implementations on shared input. Show before and after versions for differential testing. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的无标题回归样页]。按“比较两实现同输入输出”判断差分测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my no-heading fixture] for differential testing. Apply this definition — Compare implementations on shared input. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 差异仍需规格裁决。

In the illustrated case — Differences need adjudication.

[↑ 67.14](#67-14) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-12"></a>

### 边界条件 · Edge case

[67.14　测试页面与复现 · Fixtures and reproduction](project-67.md#s14)　·　`06.12`

输入处于极值或空集时的行为。<br>
Behavior when inputs hit extremes or empty sets.

![边界条件 · Edge case](figures/06-12.png)

**初阶 · Beginner**　给长文页面做本地阅读目录。在“测试页面与复现”这一步，用一个小例子说明边界条件。指出我能在成品中找到的线索。

Build an on-device article outline. Show edge case in a small example for fixtures and reproduction. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出无标题回归样页，标出边界条件的依据。原练习是“为空列表和单元素各写一条断言”。写出迁移到测试页面与复现时必须改动的一个假设。

Use [my inputs] to produce this evidence — no-heading fixture. Mark an example of edge case. Compare with the reference exercise “Write assertions for empty list and single element”. Which assumption changes for fixtures and reproduction?

**高阶 · Advanced**　请以扩展开发者的视角审查[我的无标题回归样页]。按“输入处于极值或空集时的行为”判断边界条件是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my no-heading fixture] for edge case. Apply this definition — Behavior when inputs hit extremes or empty sets. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只测正常路径上线后空数据直接报错。

Testing only normal paths breaks on empty production data.

[↑ 67.14](#67-14) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="67-15"></a>

## 67.15　打包与审查 · Packaging and review

**本节交付 · Deliverable**　发布包权限说明 · package permissions

[构建产物 · Build artifact](#t61-39) · [依赖锁定 · Dependency lock](#40-11) · [语义化版本 · Semantic versioning](#06-13) · [数据流图 · Data flow diagram](#54-09)

<a id="t61-39"></a>

### 构建产物 · Build artifact

[67.15　打包与审查 · Packaging and review](project-67.md#s15)　·　`T61.39`

构建后可交给部署环境的文件。<br>
Files produced for deployment.

![构建产物 · Build artifact](figures/px-61-39.png)

源码 → 构建 → 输出目录 · Source → Build → Output

**初阶 · Beginner**　给长文页面做本地阅读目录。用“源码 → 构建 → 输出目录”演示构建产物，让我指出在哪一步可以看出效果。

Build an on-device article outline. Show build artifact with “Source → Build → Output”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对打包与审查，把“源码 → 构建 → 输出目录”换成[我的材料]里的例子。保留构建产物的关键关系，做出发布包权限说明并标一处可能失败的地方。

For packaging and review, adapt “Source → Build → Output” to [my material]. Show how build artifact works in the new case. Produce this evidence — package permissions. Mark one possible failure.

**高阶 · Advanced**　作为扩展开发者，审查[我的发布包权限说明]中的构建产物。已知“避免错把开发目录当成发布目录”。在空目录仅用输出文件重现站点，列缺少的资源与多带的开发文件。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As an extension developer, review build artifact in [my package permissions]. Use this criterion — Distinguish deployment files from development sources. Recreate the site using only the output. List missing resources and stray development files. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　避免错把开发目录当成发布目录。

Distinguish deployment files from development sources.

[↑ 67.15](#67-15) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-11"></a>

### 依赖锁定 · Dependency lock

[67.15　打包与审查 · Packaging and review](project-67.md#s15)　·　`40.11`

固定第三方组件版本的记录文件。<br>
A record file pinning third-party component versions.

![依赖锁定 · Dependency lock](figures/40-11.png)

**初阶 · Beginner**　给长文页面做本地阅读目录。在“打包与审查”这一步，用一个小例子说明依赖锁定。指出我能在成品中找到的线索。

Build an on-device article outline. Show dependency lock in a small example for packaging and review. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出发布包权限说明，标出依赖锁定的依据。原练习是“对比示例锁文件的版本变化，列出需要重测的项目”。写出迁移到打包与审查时必须改动的一个假设。

Use [my inputs] to produce this evidence — package permissions. Mark an example of dependency lock. Compare with the reference exercise “Compare version changes in sample lockfiles and list items to retest”. Which assumption changes for packaging and review?

**高阶 · Advanced**　请以扩展开发者的视角审查[我的发布包权限说明]。按“固定第三方组件版本的记录文件”判断依赖锁定是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my package permissions] for dependency lock. Apply this definition — A record file pinning third-party component versions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　未锁版本会在某天突然引入不兼容变更。

Unlocked versions can suddenly introduce breaking changes.

[↑ 67.15](#67-15) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-13"></a>

### 语义化版本 · Semantic versioning

[67.15　打包与审查 · Packaging and review](project-67.md#s15)　·　`06.13`

主.次.补丁三段表达兼容变更级别。<br>
Major.minor.patch encoding compatibility change level.

![语义化版本 · Semantic versioning](figures/06-13.png)

**初阶 · Beginner**　给长文页面做本地阅读目录。在“打包与审查”这一步，用一个小例子说明语义化版本。指出我能在成品中找到的线索。

Build an on-device article outline. Show semantic versioning in a small example for packaging and review. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出发布包权限说明，标出语义化版本的依据。原练习是“破坏 API 时升主版本号并更新 CHANGELOG”。写出迁移到打包与审查时必须改动的一个假设。

Use [my inputs] to produce this evidence — package permissions. Mark an example of semantic versioning. Compare with the reference exercise “Bump major version and update CHANGELOG on breaking API”. Which assumption changes for packaging and review?

**高阶 · Advanced**　请以扩展开发者的视角审查[我的发布包权限说明]。按“主.次.补丁三段表达兼容变更级别”判断语义化版本是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my package permissions] for semantic versioning. Apply this definition — Major.minor.patch encoding compatibility change level. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　版本号不升会让下游误以为可以无缝升级。

Unbumped versions mislead downstream into seamless upgrade.

[↑ 67.15](#67-15) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="54-09"></a>

### 数据流图 · Data flow diagram

[67.15　打包与审查 · Packaging and review](project-67.md#s15)　·　`54.09`

说明收集哪些数据以及流向哪里。<br>
A description of collected data and its destinations.

![数据流图 · Data flow diagram](figures/54-09.png)

**初阶 · Beginner**　给长文页面做本地阅读目录。在“打包与审查”这一步，用一个小例子说明数据流图。指出我能在成品中找到的线索。

Build an on-device article outline. Show data flow diagram in a small example for packaging and review. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出发布包权限说明，标出数据流图的依据。原练习是“列出表单字段、存储位置和共享对象”。写出迁移到打包与审查时必须改动的一个假设。

Use [my inputs] to produce this evidence — package permissions. Mark an example of data flow diagram. Compare with the reference exercise “List form fields, storage locations and recipients”. Which assumption changes for packaging and review?

**高阶 · Advanced**　请以扩展开发者的视角审查[我的发布包权限说明]。按“说明收集哪些数据以及流向哪里”判断数据流图是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my package permissions] for data flow diagram. Apply this definition — A description of collected data and its destinations. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　数据流向不明会让用户无法判断同意是否充分。

Unclear flows prevent users from judging whether consent is informed.

[↑ 67.15](#67-15) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="67-16"></a>

## 67.16　版本与回退 · Releases and rollback

**本节交付 · Deliverable**　停用后的宿主页检查 · host page after disable

[变更日志 · Changelog](#05-14) · [向后兼容 · Backward compatibility](#06-17) · [回滚 · Rollback](#o17-27)

<a id="05-14"></a>

### 变更日志 · Changelog

[67.16　版本与回退 · Releases and rollback](project-67.md#s16)　·　`05.14`

每次版本更新对用户可见的改动说明。<br>
User-visible change notes for each release.

![变更日志 · Changelog](figures/05-14.png)

**初阶 · Beginner**　给长文页面做本地阅读目录。在“版本与回退”这一步，用一个小例子说明变更日志。指出我能在成品中找到的线索。

Build an on-device article outline. Show changelog in a small example for releases and rollback. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出停用后的宿主页检查，标出变更日志的依据。原练习是“在应用商店更新页列出新增与修复项”。写出迁移到版本与回退时必须改动的一个假设。

Use [my inputs] to produce this evidence — host page after disable. Mark an example of changelog. Compare with the reference exercise “List new and fixed items on the store update page”. Which assumption changes for releases and rollback?

**高阶 · Advanced**　请以扩展开发者的视角审查[我的停用后的宿主页检查]。按“每次版本更新对用户可见的改动说明”判断变更日志是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my host page after disable] for changelog. Apply this definition — User-visible change notes for each release. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　用户不知道改了什么就不会重新打开。

Users who see no changes won’t reopen the app.

[↑ 67.16](#67-16) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-17"></a>

### 向后兼容 · Backward compatibility

[67.16　版本与回退 · Releases and rollback](project-67.md#s16)　·　`06.17`

新版本仍能正确解析旧格式数据。<br>
New version still parses old-format data correctly.

![向后兼容 · Backward compatibility](figures/06-17.png)

**初阶 · Beginner**　给长文页面做本地阅读目录。在“版本与回退”这一步，用一个小例子说明向后兼容。指出我能在成品中找到的线索。

Build an on-device article outline. Show backward compatibility in a small example for releases and rollback. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出停用后的宿主页检查，标出向后兼容的依据。原练习是“升级前备份旧配置并跑一遍旧数据导入”。写出迁移到版本与回退时必须改动的一个假设。

Use [my inputs] to produce this evidence — host page after disable. Mark an example of backward compatibility. Compare with the reference exercise “Backup old config and rerun legacy data import before upgrade”. Which assumption changes for releases and rollback?

**高阶 · Advanced**　请以扩展开发者的视角审查[我的停用后的宿主页检查]。按“新版本仍能正确解析旧格式数据”判断向后兼容是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my host page after disable] for backward compatibility. Apply this definition — New version still parses old-format data correctly. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直接覆盖旧文件会让历史报表无法复现。

Overwriting old files makes historical reports unreproducible.

[↑ 67.16](#67-16) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-27"></a>

### 回滚 · Rollback

[67.16　版本与回退 · Releases and rollback](project-67.md#s16)　·　`o17.27`

把改动恢复到之前可用的版本或状态。<br>
Restore a prior working state or version.

![回滚 · Rollback](../06-编程与数据/17-报错排查/figures/17-27.png)

图例练习 · Illustration exercise<br>
本地Python练习。项目里有data/list.txt， 脚本放在项目根目录， 换目录运行时读取相对路径报FileNotFoundError。 写撤销修复方案。保留单处路径变更的差异，列恢复后预期。<br>
Local Python exercise. The project contains data/list.txt and a root-level script. Reading the relative path from another directory raises FileNotFoundError. Plan a rollback. Keep the isolated path diff and specify expected behavior on reversal.

**初阶 · Beginner**　给长文页面做本地阅读目录。在“版本与回退”这一步，用一个小例子说明回滚。指出我能在成品中找到的线索。

Build an on-device article outline. Show rollback in a small example for releases and rollback. Name a clue I can find in the result.

**中阶 · Intermediate**　把“把改动恢复到之前可用的版本或状态”用在[我的停用后的宿主页检查]里。给出运用回滚之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my host page after disable] — Restore a prior working state or version. Show before and after versions for rollback. Mark one change and explain how to check it.

**高阶 · Advanced**　请以扩展开发者的视角审查[我的停用后的宿主页检查]。按“把改动恢复到之前可用的版本或状态”判断回滚是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As an extension developer, review [my host page after disable] for rollback. Apply this definition — Restore a prior working state or version. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 只回退相关代码能保护其他修改。

In the illustrated case — A narrow reversal preserves unrelated edits.

[↑ 67.16](#67-16) · [项目 · Project](project-67.md) · [总目录 · All studios](PROJECTS.md)

[67　浏览器扩展与插件 · Browser extensions](project-67.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p67)

[67.01–67.16](cards-67-1.md)
